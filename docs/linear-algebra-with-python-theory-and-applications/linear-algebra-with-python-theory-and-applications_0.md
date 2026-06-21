
![](img/978-981-99-2951-1_CoverFigure.jpg)

# Springer 数学与技术本科生教材系列

**丛书编辑**
Helge Holden
挪威科技大学数学科学系，特隆赫姆，挪威
Keri A. Kornelson
俄克拉荷马大学数学系，诺曼，俄克拉荷马州，美国

**编辑委员会**
Lisa Goldberg
加州大学伯克利分校统计系，伯克利，加利福尼亚州，美国
Armin Iske
汉堡大学数学系，汉堡，德国
Palle E. T. Jorgensen
爱荷华大学数学系，爱荷华城，爱荷华州，美国

Springer 数学与技术本科生教材系列（SUMAT）主要出版面向本科生的教材。每本教材主要为考虑在数学科学或基于技术的领域（如工程、金融、信息技术与计算机科学、生物科学与医学、优化或工业）发展的学生设计。教材旨在成为通往广泛核心数学学科及其实际、现实世界应用的易懂入门读物；既适用于课程教学，也适用于自主学习。

Makoto Tsukada
东邦大学信息科学系，船桥，千叶，日本
Yuji Kobayashi
数学与游戏实验室，船桥，千叶，日本
Hiroshi Kaneko
数学与游戏实验室，船桥，千叶，日本
Sin-Ei Takahasi
数学与游戏实验室，船桥，千叶，日本
Kiyoshi Shirayanagi
东邦大学信息科学系，船桥，千叶，日本
Masato Noguchi
东邦大学信息科学系，船桥，千叶，日本

ISSN 1867-5506
e-ISSN 1867-5514
Springer 数学与技术本科生教材系列
ISBN 978-981-99-2950-4
e-ISBN 978-981-99-2951-1
[`doi.org/10.1007/978-981-99-2951-1`](https://doi.org/10.1007/978-981-99-2951-1)
© 编者（如适用）和作者，根据与 Springer Nature Singapore Pte Ltd. 的独家许可，2023
本作品受版权保护。所有权利均由出版商独家许可，无论涉及材料的全部还是部分，特别是翻译、转载、插图重用、朗诵、广播、在缩微胶片或任何其他物理方式上复制，以及信息存储和检索、电子改编、计算机软件，或通过目前已知或未来开发的类似或不同方法进行的传输。
本出版物中使用的一般性描述名称、注册名称、商标、服务标志等，即使没有具体声明，也不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。
出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。出版商、作者或编辑均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的保证。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本 Springer 印记由注册公司 Springer Nature Singapore Pte Ltd. 出版。
注册公司地址为：152 Beach Road, #21-01/04 Gateway East, Singapore 189721, Singapore

![](img/524968_1_En_BookFrontmatter_Figb_HTML.png)

学者猫（作者：Ai Takahashi）

# 前言

欢迎来到线性代数的奇妙世界！线性代数的世界充满了许多优雅的理论，这些理论带来了强大的应用。让我们以编程语言 Python 为工具，探索这个激动人心的领域。

## 关于本书

本书是一本在认识其潜在应用的同时学习线性代数基础理论的教科书。通过理解支撑线性代数的数学理论，我们可以更好地掌握线性代数的具体用途和应用。

线性代数始于向量和矩阵的理论。在高中数学中，向量出现在平面或空间几何中，并应用于力学等物理领域。然而，这只是向量的一个方面。多项式和三角函数等函数也可以被视为向量。在本书中，读者将学习如何将声音和图像也视为向量。与向量和矩阵相关的计算统称为线性计算，而函数的微分和积分可以被视为线性计算的一种类型。在物理学中，系统的状态通过微分方程来表述，为了求解它，必须解决线性代数中的特征值问题。在工程学中，一种称为傅里叶分析的技术被用于语音处理、图像处理、通信理论和控制理论等领域。它与通过向量内积定义的正交性概念密切相关。概率论和统计学中使用的计算主要是积分计算，并与线性方程组和特征值问题相关联。

如今，我们经常遇到诸如 AI（人工智能）和大数据之类的术语。为了正确理解这些新领域，扎实掌握线性代数及其应用变得越来越重要。在本书中，我们将从基础到核心概念构建线性代数理论，并偶尔提及上述应用。

对于理工科的本科生来说，微积分（分析）和线性代数是必修科目。对于微分，想象速度和加速度等具体例子的实用性可能比较容易；对于积分，想象面积和体积的实用性也比较容易。然而，要理解矩阵乘法、行列式、逆矩阵和特征值等线性代数概念的用处则更为困难。学生在他们的线性代数课程中学习手动计算技巧。然而，从上面的应用例子可以很容易地想象到，我们需要大规模的计算，其中大部分超出了手动计算的规模。这就是为什么计算机在线性代数中既有效又不可或缺。

如果我们知道如何手工解决问题，我们就可以设计出有效的计算机程序来解决它。然而，如今已经有各种编码好的线性计算工具。在许多情况下，我们甚至不需要自己编写代码。识别最合适的工具并有效使用它们的能力更为重要。我们需要了解线性代数应用的各种情况，更重要的是，我们需要理解工具在每种特定情况下实用性的基本原理。

第 9 章和第 10 章涵盖了几个这样的案例。然而，在我们准备好这些章节之前，我们将在第 1 至 8 章中，逐步解释线性代数的大部分理论。在此过程中，每个数学事实都将尽可能给出原始证明，不走捷径。在具体的数值计算中，我们将解释如何使用编程语言 Python 作为计算器。

## 为什么选择 Python？



Python 是一种免费且开源的编程语言，它为进行各种计算提供了许多有用的工具。它可以将分数视为分数来处理，计算包含字符常量和变量的表达式，并将结果显示为字符表达式。此外，Python 还有许多用于特定目的的外部库，例如图像处理、数值计算、符号计算、图形绘制等等。例如，`SymPy` 是用于执行符号计算或计算机代数的库，例如求解线性或代数方程以及多项式因式分解。除了 `SymPy`，还有许多免费的计算机代数系统，如 `Maxima`、`Reduce` 和 `SageMath`，以及商业计算机代数系统，如 `Maple`、`Mathematica` 和 `Magma`。然而，其中大多数都是庞大的系统，旨在成为功能齐全的数学系统。另一方面，`SymPy` 紧凑且轻量级，但足以执行线性代数运算。

Python 具有交互模式，在这种模式下，我们可以像使用计算器一样，在检查每个计算步骤的同时进行公式转换。我们还可以在计算过程中看到二维或三维向量的显示。线性代数特有的计算问题，如求行列式、逆矩阵和特征值，也可以用一行代码解决。事实上，大学水平线性代数教科书中提出的许多练习都可以使用 Python 立即解决。我们也可以创建新的练习，并且稍加巧思，甚至可以设计出适合用纸笔手动计算的练习。事实上，其中一位作者教授线性代数多年，他经常给班级布置由 Python 随机生成的题目，以便他的学生能够学会解决不同数值但难度相似的问题。

然而，我们无法通过这种练习级别的计算来理解线性代数的真正益处。为此，最好处理大规模（高维）数据，如音频和图像。读者会发现，如果他们使用本书中描述的技术来处理自己的图像和录音，线性代数会变得更有趣。在像 `Raspberry Pi` 这样的小型微型计算机板上实现我们所学的内容来制作一个 AI 机器人，这并非一个不切实际的目标。令人惊叹的是，本书中描述的 Python 代码几乎总是以实用的速度运行。

## 关于本书的结构和阅读

本书各章之间的关系如图 1 所示。第 3 至 5 章和第 7 章包含了许多有限维线性空间特有的理论，这是线性代数的精髓。本书涵盖的一些应用要求我们在无限维线性空间中建立理论。这一理论将引导我们进入泛函分析领域；第 6 章包含了一些与该领域相关的主题。读者可以跳过第 5 章中较难的行列式和逆矩阵计算，因为这可能会引起对线性代数的反感。然后，在阅读完第 6 和 7 章之后，先阅读第 10 章关于线性代数应用的内容，跳过更具挑战性的第 8 和 9 章，可能是个好主意。不熟悉 Python 的读者应先阅读附录，其中解释了如何设置 Python 环境以及如何使用它。以下是各章概述。

*   **第 1 章 “数学与 Python”**

    我们回顾数学的最低要求，如命题、数、集合、映射等，以学习支撑线性代数的概念。我们还学习这些概念如何在 Python 中表达。

*   **第 2 章 “线性空间与线性映射”**

    我们介绍线性空间的概念，这是线性代数的舞台背景，以及在线性代数中扮演主角的线性映射。我们从用公理定义的抽象线性空间出发解释线性代数。

*   **第 3 章 “基与维数”**

    我们学习基的概念。如果一个抽象线性空间中存在大小为 `n` 的基，我们就可以将其视为由具有 `n` 个分量的向量组成的具体 `n` 维空间。基可以看作是线性空间的坐标系，而线性代数的主要主题之一就是如何选择一个方便的坐标系。

*   **第 4 章 “矩阵”**

    我们学习线性映射可以用矩阵来表示。矩阵乘法等运算的意义在此变得清晰。

*   **第 5 章 “初等变换与矩阵不变量”**

    我们学习矩阵的基本变换，并使用这种变换来计算行列式和逆矩阵，或求解线性方程组。矩阵是通过基对线性映射的表示，当基改变时，矩阵的表达式也会改变。然而，与线性映射相关联的有一些原始特征（不变量），它们在任何表示下都保持不变。我们学习如何使用初等变换来找到这种映射的特征。

*   **第 6 章 “内积与傅里叶展开”**

    我们学习内积，其中向量的乘积是标量。我们通过内积引入向量之间正交性的概念，并展示这一概念如何发展成一种称为傅里叶分析的方法。傅里叶分析在数学、工程、物理等领域发挥着重要作用，这里解释了它的一些应用。

*   **第 7 章 “特征值与特征向量”**

    我们学习矩阵的特征值和特征向量，这是线性代数中特别重要的概念。特征值是仅通过矩阵的初等变换无法获得的特征，但当矩阵对角化时，它们会清晰地显现出来。

*   **第 8 章 “Jordan 标准形与谱”**

    我们学习将不一定可对角化的矩阵变换和分析为所谓的 Jordan 标准形。Jordan 标准形是矩阵理论的最终归宿之一。作为其应用，我们证明了在应用中经常出现的 Perron-Frobenius 定理。

*   **第 9 章 “动力系统”**

    我们介绍线性微分方程解的行为分析作为 Jordan 标准形的应用，以及马尔可夫链的遍历定理作为 Perron-Frobenius 定理的应用。前者是随时间确定性变化的系统，后者是随时间随机性变化的系统。

*   **第 10 章 “线性代数的应用与发展”**

    我们讨论奇异值分解和广义逆矩阵及其一些具体应用。我们严格解释这些应用示例的核心部分，以便它们可以仅在此处完成。我们希望这将是一个垫脚石，激励读者查阅更专业的书籍来单独研究这些主题。

*   **附录**



我们展示了如何准备计算机环境，包括安装 Python，以便阅读本书。已经设置好计算机环境的读者可以直接进入第一章。

传统上，大学一年级的线性代数教材将 Jordan 标准形作为最终目标，但不会涉及奇异值分解或广义逆矩阵。然而，为了理解 Jordan 标准形，必须克服一些障碍，例如广义特征空间的分析。另一方面，奇异值分解和广义逆矩阵是线性代数两大主题——联立方程组理论和特征值问题——的共同结果。此外，它们适用于包括非方阵在内的任何矩阵，并且在当前应用中比 Jordan 标准形使用得更广泛。我们认为，这些主题不仅因其重要性，也从激发学习线性代数动机的角度，都应该被纳入讨论。我们希望本书能为当前关于线性代数课程设置的思考“抛砖引玉”^(¹)。

读者可以从以下网站下载本书中描述的所有程序代码。此外，他们还可以从同一网站获取创建插图和其他图表的代码，以及练习题的解答。该网站还提供关于 Python 的最新信息：[`​www.​math-game-labo.​com/​`](https://www.math-game-labo.com/)。

![](img/524968_1_En_BookFrontmatter_Fig1_HTML.png)

图 1

本书结构

我们要感谢 Springer Japan 的中村正幸先生帮助我们将本书分享给世界。我们还要感谢矢作浩先生提供了一个实验室作为合著者之间讨论的平台。最后，我们向所有合著者的家人表示诚挚的感谢，感谢他们允许我们专注于撰写本书。

Makoto TsukadaYuji KobayashiHiroshi KanekoSin-Ei TakahasiKiyoshi ShirayanagiMasato Noguchi 日本柏市日本船桥市日本埼玉县日本船桥市日本横滨市日本船桥市脚注 1© 作者，根据 Springer Nature Singapore Pte Ltd.的独家许可。2023M. Tsukada 等人。Python 线性代数 Springer 数学与技术本科生教材[`doi.org/10.1007/978-981-99-2951-1_1`](https://doi.org/10.1007/978-981-99-2951-1_1)

# 1. 数学与 Python

Makoto Tsukada^(1  ), Yuji Kobayashi^(2  ), Hiroshi Kaneko^(2  ), Sin-Ei Takahasi^(2  ), Kiyoshi Shirayanagi^(3  ) and Masato Noguchi^(3  )(1)日本千叶县船桥市东邦大学信息科学系(2)日本千叶县船桥市数学与游戏实验室(3)日本千叶县船桥市东邦大学信息科学系 Makoto Tsukada（通讯作者）Email: tsukada@is.sci.toho-u.ac.jpYuji KobayashiEmail: kobayasi@is.sci.toho-u.ac.jpHiroshi KanekoEmail: kaneko@is.sci.toho-u.ac.jpSin-Ei TakahasiEmail: sin_ei1@yahoo.co.jpKiyoshi ShirayanagiEmail: kiyoshi.shirayanagi@is.sci.toho-u.ac.jpMasato NoguchiEmail: masato.noguchi@is.sci.toho-u.ac.jp

在本章中，我们将概述学习线性代数所需的数学基础概念，包括命题、实数与复数、集合以及映射（函数）。我们还将学习这些概念如何在 Python 中表达。让我们通过使用 Python 来实践性地学习数学。

## 1.1 命题逻辑

在数学中，描述一个“事项”^(²)，并可以判断其*真*或*假*的陈述，称为*命题*。真/假称为命题的*真值*。命题“2 是素数”的真值为真，而“6 是素数”的真值为假。

假设*P*和*Q*是命题。那么，![$$\lnot P$$](img/524968_1_En_1_Chapter_TeX_IEq1.png)（非*P*），![$$P \wedge Q$$](img/524968_1_En_1_Chapter_TeX_IEq3.png)（*P*且*Q*），![$$P \vee Q$$](img/524968_1_En_1_Chapter_TeX_IEq5.png)（*P*或*Q*），![$$P \rightarrow Q$$](img/524968_1_En_1_Chapter_TeX_IEq7.png)（P 蕴含 Q）和![$$P \leftrightarrow Q$$](img/524968_1_En_1_Chapter_TeX_IEq9.png)（*P*当且仅当*Q*）也是命题，其真值由表 1.1 所示的*真值表*确定。

在 Python 的语境中，真值称为*布尔值*，真和假的值分别由字面量^(³) `True`和`False`表示。在 Python 中，![$$\lnot P$$](img/524968_1_En_1_Chapter_TeX_IEq11.png)、![$$P \wedge Q$$](img/524968_1_En_1_Chapter_TeX_IEq12.png)和![$$P \vee Q$$](img/524968_1_En_1_Chapter_TeX_IEq13.png)分别由`not P`、`P and Q`和`P or Q`表示。Python 没有为![$$\rightarrow $$](img/524968_1_En_1_Chapter_TeX_IEq14.png)和![$$\leftrightarrow $$](img/524968_1_En_1_Chapter_TeX_IEq15.png)提供逻辑运算符，但由于`True`/`False`在 Python 中由整数`1`/`0`表示，因此可以使用不等号`<=`和等号`==`分别表示![$$\rightarrow $$](img/524968_1_En_1_Chapter_TeX_IEq16.png)和![$$\leftrightarrow $$](img/524968_1_En_1_Chapter_TeX_IEq17.png)。Python 将布尔值表达式（以及布尔值本身）视为对象。

我们可以通过以下简单的 Python 代码来验证表 1.1 中的真值表：

**程序：** `table1.py`

![](img/524968_1_En_1_Figa_HTML.png)

在本书中，图标![](img/524968_1_En_1_Figb_HTML.gif)代表交互模式下`print`函数的输出。

表 1.1

真值表

![](img/524968_1_En_1_Tab1_HTML.png)

**程序：** `table2.py`

![](img/524968_1_En_1_Figc_HTML.png)

如果*P*和*Q*的真值表一致，我们写作![$$P \Leftrightarrow Q$$](img/524968_1_En_1_Chapter_TeX_IEq18.png)。在这种情况下，我们说*P*与*Q**等价**，或者*P*成立*当且仅当**Q*成立。例如，通过查看上面的表格，我们看到![$$P \wedge Q \Leftrightarrow Q \wedge P$$](img/524968_1_En_1_Chapter_TeX_IEq20.png)、![$$P \vee Q \Leftrightarrow Q \vee P$$](img/524968_1_En_1_Chapter_TeX_IEq21.png)以及![$$P \leftrightarrow Q \Leftrightarrow Q \leftrightarrow P$$](img/524968_1_En_1_Chapter_TeX_IEq22.png)。



### 练习 1.1

通过制作真值表来证明以下等价关系：
$$ P \rightarrow Q\ \Leftrightarrow \ \lnot \,P \vee Q\quad \text{以及}\quad P \leftrightarrow Q\ \Leftrightarrow \ \left( P\rightarrow Q\right) \wedge \left( Q\rightarrow P\right) $$
此外，使用 Python 来验证这些等价关系。

### 练习 1.2

证明结合律
$$ \left( P \wedge Q\right) \wedge R \ \Leftrightarrow \ P \wedge \left( Q \wedge R\right) \!,\qquad \left( P \vee Q\right) \vee R \ \Leftrightarrow P \vee \left( Q \vee R\right) $$
以及分配律
$$ P \wedge \left( Q \vee R\right) \ \Leftrightarrow \ \left( P \wedge Q\right) \vee \left( P \wedge R\right) \!,\qquad P\vee \left( Q \wedge R\right) \ \Leftrightarrow \left( P \vee Q\right) \wedge \left( P \vee R\right) \!. $$

一个包含变量 *x* 的命题，其真值取决于 *x* 的取值，例如“*x* 是大于 2 的整数”或“*x* 是质数”，被称为*命题函数*。令 $P\left( x\right) $ 和 $Q\left( x\right) $ 为命题函数。表达式
$$ P\left( x\right) \ \Rightarrow \ Q\left( x\right) $$
意味着无论变量 *x* 的取值如何，只要 $P\left( x\right) $ 的真值为真，$Q\left( x\right) $ 的真值就为真，我们读作 $P\left( x\right) $ *蕴含* $Q\left( x\right) $。这也意味着命题函数 $P\left( x\right) \rightarrow Q\left( x\right) $ 无论 *x* 的取值如何总是为真。例如，我们用它来表示
$$ x\text { 是 6 的倍数 }\ \Rightarrow \ x\text { 是偶数}. $$

另一方面，$P\left( x\right) \Leftrightarrow Q\left( x\right) $ 意味着对于变量 *x* 的任何取值，$P\left( x\right) $ 和 $Q\left( x\right) $ 的真值总是匹配的。这意味着对于 *x* 的任何取值，$P\left( x\right) \leftrightarrow Q\left( x\right) $ 为真，或者等价地，$P\left( x\right) \Rightarrow Q\left( x\right) $ 和 $Q\left( x\right) \Rightarrow P\left( x\right) $ 都成立。例如，
$$ x\text { 是偶数且是 3 的倍数 }\ \Leftrightarrow \ x\text { 是 6 的倍数}. $$

令 $P\left( n\right) $ 为关于自然数 *n* 的命题函数。如果 $P\left( 1\right) $ 为真且 $P\left( n\right) \Rightarrow P\left( n+1\right) $ 成立，那么我们可以得出结论：对于每个自然数 *n*，$P\left( n\right) $ 都为真。这种推理被称为*数学归纳法*。

## 1.2 数

以下实数的代数性质是众所周知的，并且对于复数也成立^(⁴)：
$$ \begin{array}{lll} \textrm{R1}. \ \ x+y=y+x,\qquad &{} \textrm{R2}. \ \ \left( x+y\right) +z=x+\left( y+z\right) \!, \qquad &{} \textrm{R3}. \ \ x+0=x, \\[6pt] \textrm{R4}. \ \ x+\left( -x\right) =0, &{} \textrm{R5}. \ \ xy=yx, &{} \textrm{R6}. \ \left( xy\right) z=x\left( yz\right) \!, \\[3pt] \textrm{R7}. \ \ 1x=x, &{} \textrm{R8}. \ \ x\not =0\ \Rightarrow \ \dfrac{1}{x}\cdot x=1, &{} \textrm{R9}. \ \ x\left( y+z\right) =xy+xz. \end{array} $$

### 练习 1.3

从性质 R1–R9 推导出等式 $0x = x0 =0$。

对于一个复数 $z=x+iy$，其中 *i* 是虚数单位 $\sqrt{-1}$，*x* 和 *y* 是实数，我们称 *x* 和 *y* 为 *z* 的*实部*和*虚部*，并分别记为 $x=\textrm{Re}\,z$ 和 $y=\textrm{Im}\,z$。*z* 的*绝对值* $| {z}| $ 和*复共轭* $\overline{z}$ 定义为
$$ \left| z\right| \ {\mathop {=}\limits ^\textrm{def}}\ \sqrt{x²+y²}\qquad \text{ 以及 }\qquad \overline{z}\ {\mathop {=}\limits ^\textrm{def}}\ x-iy, $$
其中符号 ${\mathop {=}\limits ^\textrm{def}}$ 表示左边由右边的表达式定义。使用这些符号，以下性质成立：
$$ \begin{array}{lll} Z1\. \ \ \left| z\right| ²\ =\ z\overline{z}, &{} \qquad Z2\. \ \ \left| z_1z_2\right| \ =\ \left| z_1\right| \left| z_2\right| \!, &{} \qquad Z3\. \ \ z=\overline{z}\ \Leftrightarrow \ z \text { 是实数}, \\[6pt] Z4\. \ \ \overline{z_1+z_2}\ =\ \overline{z_1}+\overline{z_2}, &{} \qquad Z5\. \ \ \overline{z_1\cdot z_2}\ =\ \overline{z_1}\cdot \overline{z_2}, &{} \qquad Z6\. \ \ \left| z_1+z_2\right| \ \leqq \ \left| z_1\right| +\left| z_2\right| \!. \end{array} $$

### 练习 1.4

从实数的性质 R1–R9 证明上述性质 Z1–Z6。



每个复数 *z* 都有一个表达式
$$ z\ =\ \left| z\right| \left( \cos \theta +i\sin \theta \right) $$
称为*极坐标表示*，其中
$$\theta $$
是一个实数，称为 *z* 的*辐角*。当
$$z=0$$
时，我们不定义其辐角。我们可以在初等分析教科书中找到函数
$$\sin x,\ \cos x$$
和
$$e^x$$
（图 1.1）的麦克劳林展开式^(⁵)：
$$\begin{aligned} \sin x&amp;\ =&amp;\dfrac{x}{1!}-\dfrac{x³}{3!}+\dfrac{x⁵}{5!}-\dfrac{x⁷}{7!}+\cdots ,\quad \\ \cos x&amp;\ =&amp;1-\dfrac{x²}{2!}+\dfrac{x⁴}{4!}-\dfrac{x⁶}{6!}+\cdots ,\ \ \ \quad \\ e^x&amp;\ =&amp;1+\dfrac{x}{1!}+\dfrac{x²}{2!}+\dfrac{x³}{3!}+\dfrac{x⁴}{4!}+\cdots \ \end{aligned}$$
将 *x* 替换为
$$i\theta $$
，将
$$i²$$
替换为
$$-1$$
，重新排列最后一个表达式中的加法顺序，并与前两个表达式进行比较；然后我们得到
$$ e^{i\theta }\ =\ \cos \theta +i\sin \theta . $$
这就是著名的*欧拉公式*，由此，*z* 的极坐标表示可以写为
$$ z\ =\ \left| z\right| e^{i\theta }. $$

**练习 1.5**
证明以下公式：

1.  (1)
    $$e^{i\left( \theta _1+\theta _2\right) }=e^{i\theta _1}e^{i\theta _2}$$
    对于任意
    $$\theta _1, \theta _2\in \mathbb {R}$$
    。（提示：使用三角加法定理。）

2.  (2)
    $$\left( e^{i\theta }\right) ^n=e^{in\theta }$$
    （**棣莫弗定理**）对于任意自然数 *n*。（提示：使用数学归纳法。）

![](img/524968_1_En_1_Fig1_HTML.png)

图 1.1

$$\sin x, \cos x, e^x$$
的麦克劳林展开式的收敛行为

**练习 1.6**

使用 Python 及其 Matplotlib 库，绘制图 1.1 中的图形。

令
$$z = a e^{i\theta }$$
，其中
$$a > 0$$
且
$$2\pi > \theta \geqq 0$$
。对于自然数 *n*，令
$$ w\ =\ \root n \of {a}\, e^\frac{i\theta }{n}\!, $$
那么根据棣莫弗定理，我们有
$$w^n = z$$
。我们称这个 *w* 为 *z* 的 *n*-*次方根*，并记作
$$\root n \of {z}$$
。

Python 可以处理整数和实数。它们在计算机内存中的存储方式不同，分别被区分为 `int` 类对象和 `float` 类对象。可处理的数字范围也有限制。目前，我们不需要对这些差异和限制过于谨慎。我们将在需要谨慎的情况下进行解释。

Python 默认也支持复数。使用 `j`，虚数单位表示为 `1j` 或 `1.0j`。^(⁶) 以下是查找
$$x=1+2i$$
的实部、虚部、绝对值和复共轭的对话。

![](img/524968_1_En_1_Figd_HTML.png)

此外，令
$$y = 3+4i$$
，让我们计算和
$$x + y$$
、积 *xy* 和商 *x*/*y*。

![](img/524968_1_En_1_Fige_HTML.png)

使用
$$e=2.718281828459045$$
和
$$\pi =3.141592653589793$$
分别作为对数常数和圆周率的近似值，让我们计算
$$e^{\pi i}$$
。我们使用 Python 中的幂运算符 `**`。

![](img/524968_1_En_1_Figf_HTML.png)

与实部相比，虚部有一个非常小的数值误差
$$1.2246467991473532\times 10^{-16}$$
，几乎为 0。在 Python 的 NumPy 库中，定义了圆周率常数 `pi` 和对数常数 `e` 的名称，但这些常数包含数值误差，并导致相同的误差。

![](img/524968_1_En_1_Figg_HTML.png)

## 1.3 集合

对象是数学中出现的“东西”，例如数字、点等。对象的集合也是一个对象，称为*集合*。每个被收集的对象称为集合的*元素*。集合必须有一个明确的元素范围。有两种标准的方式来表达范围。一种方式是列出集合的所有元素。这称为*外延定义*。例如，所有小于 10 的素数的集合表示为
$$ \left\{ 2, 3, 5, 7\right\} \!, $$
太阳系所有行星的集合是
$$ \left\{ \text {水星},\text {金星}, \text {地球}, \text {火星}, \text {木星}, \text {土星}, \text {天王星}, \text {海王星}\right\} \!. $$
另一种方式称为*内涵定义*，它使用一个精确刻画集合元素的属性。上面的两个例子用内涵方式分别表示为
$$ \left\{ x\bigm |x\text { 是一个小于 10 的素数}\right\} $$
和
$$ \left\{ x\bigm |x\text { 是太阳系的一颗行星}\right\} \!, $$
作为内涵定义的另一个例子，
$$ \left\{ \dfrac{m}{n}\Bigm |m\text { 是整数且 }n\text { 是正整数}\right\} $$
表示所有分数（有理数）的集合。



若 *x* 是集合 *A* 的一个元素，我们记作 `$$x\in A$$`，并称 *x* *属于* *A*。`$$x\in A$$` 的否定记作 `$$x\not \in A$$`。一个不含任何元素的集合也被称为*空集*，记作 `$$\emptyset $$` 或 `$$\{\}$$`。一个最多包含有限个元素（包括空集）的集合称为*有限集*，而一个不是有限的集合则称为*无限集*。上面的前两个例子都是有限集。最后一个例子（所有有理数的集合）是一个无限集。

数学中经常出现的一些集合用特殊符号标记。大于或等于 1 的整数称为*自然数*，所有自然数的集合记作 `$$\mathbb {N}$$`。一个常用但有些模糊的表达式^(⁷) `$$ \mathbb {N}\ =\ \left\{ 1,2,3,\dots , n, \dots \right\} \!. $$` 被使用。而 `$$\mathbb {R}$$` 和 `$$\mathbb {C}$$` 分别表示所有实数的集合和所有复数的集合。给 `$$\mathbb {R}$$` 下一个严格的定义并不容易。^(⁸) 一旦 `$$\mathbb {R}$$` 被定义，`$$\mathbb {C}$$` 可以通过如下定义来表示：`$$ \mathbb {C}\ =\ \left\{ x+yi\bigm |x\in \mathbb {R}\ \text { and } \ y\in \mathbb {R}\right\} \!, $$` 其中 *i* 是虚数单位。`$$\mathbb {N}$$`、`$$\mathbb {R}$$` 和 `$$\mathbb {C}$$` 都是无限集。我们可以在图 1.2 中将 `$$\mathbb {R}$$` 和 `$$\mathbb {C}$$` 分别可视化为*实数线*和*复平面*。`$$\mathbb {C}$$` 的部分 `$$\left\{ z\bigm |\left| z\right| =1\right\} $$` 和 `$$\left\{ z\bigm |\left| z\right| \leqq 1\right\} $$` 分别称为复平面的*单位圆*和*单位圆盘*。

![](img/524968_1_En_1_Fig2_HTML.png)

图 1.2

实数线（左）和复平面（右），以及单位圆和单位圆盘

设 *A* 和 *B* 是任意集合。当 `$$x\in A\,\Rightarrow \,x\in B$$`^(⁹)，即 *A* 的所有元素也是 *B* 的元素时，称 *A* 是 *B* 的*子集*。我们也说 *B* *包含* *A*，这种情况表示为 `$$A\subseteq B$$`。例如，上面的单位圆和单位圆盘是 `$$\mathbb {C}$$` 的子集。对于任何集合 *A*，`$$\emptyset \subseteq A$$` 总是成立。当 `$$x\in A\,\Leftrightarrow \,x\in B$$` 成立时，即 `$$A\subseteq B$$` 和 `$$B\subseteq A$$` 同时成立，我们写作 `$$A=B$$`，并称 *A* 和 *B* 相等。如果 `$$A\subseteq B$$` 且 `$$A\not = B$$`，则称 *A* 是 *B* 的*真子集*，并记作 `$$A\subsetneqq B$$`。

*A* 的所有子集构成的集合 `$$\left\{ X\bigm |X\subseteq A\right\} $$` 称为 *A* 的*幂集*，记作 `$$2^A$$`。例如，`$$ 2^\emptyset \ =\ \left\{ \emptyset \right\} \!,\qquad 2^{\left\{ 1\right\} }\ =\ \bigl \{\emptyset ,\left\{ 1\right\} \bigr \},\qquad 2^{\left\{ 1,\,2\right\} }\ =\ \bigl \{\emptyset ,\left\{ 1\right\} \!,\left\{ 2\right\} \!,\left\{ 1,\,2\right\} \bigr \}. $$`

练习 1.7

写出幂集 `$$2^{\left\{ 1,\,2,\, 3\right\} }$$` 的外延描述。同时，证明一个具有 *n* 个元素的集合的幂集的元素个数为 `$$2^n$$`。



我们为集合 *A* 和 *B* 定义以下*集合运算*：

$$
\begin{aligned}
A\cup B &\ {\mathop {=}\limits ^\textrm{def}}&\left\{ x\bigm |\left( x\in A\right) \vee \left( x\in B\right) \right\} \!,\\
A\cap B &\ {\mathop {=}\limits ^\textrm{def}}&\left\{ x\bigm |\left( x\in A\right) \wedge \left( x\in B\right) \right\} \!,\\
A\setminus B &\ {\mathop {=}\limits ^\textrm{def}}&\left\{ x\bigm |\left( x\in A\right) \wedge \lnot \left( x\in B\right) \right\} \!.
\end{aligned}
$$

我们分别称它们为*并集*、*交集*和*差集*。这些集合运算与命题逻辑的运算密切相关。事实上，

$$
\begin{aligned}
x\in A\cup B &\Leftrightarrow &\left( x\in A\right) \vee \left( x\in B\right) \!,\\
x\in A\cap B &\Leftrightarrow &\left( x\in A\right) \wedge \left( x\in B\right) \!, \\
x\in A\setminus B &\Leftrightarrow &\left( x\in A\right) \wedge \lnot \left( x\in B\right) \!.
\end{aligned}
$$

集合运算有许多基本性质。例如，等式

$$
A \cup B\ =\ B \cup A
$$

可证明如下：

$$
x \in A \cup B\ \Leftrightarrow \ \left( x \in A\right) \vee \left( x \in B\right) \ \Leftrightarrow \ \left( x \in B\right) \vee \left( x\in A\right) \Leftrightarrow x \in B \cup A,
$$

而等式

$$
\left( A \cup B\right) \cup C = A \cup \left( B \cup C\right)
$$

则源于命题逻辑中 $\vee$ 的结合律：

$$
\begin{aligned}
{} & {} x \in \left( A \cup B\right) \cup C\ \Leftrightarrow \ \bigl (\left( x \in A\right) \vee \left( x \in B\right) \bigr ) \vee \left( x \in C\right) \\
&\Leftrightarrow & \left( x \in A\right) \vee \bigl (\left( x \in B\right) \vee \left( x \in C\right) \bigr )\ \Leftrightarrow \ x \in A \cup \left( B \cup C\right) \!.
\end{aligned}
$$

**练习 1.8**

证明等式 $A \cap \left( B \cup C\right) = \left( A \cap B\right) \cup \left( A \cap C\right)$ 和 $A \cup \left( B \cap C\right) = \left( A \cup B\right) \cap \left( A \cup C\right)$。（提示：使用练习 1.2 中的分配律）。

当我们在数学讨论中只考虑某个（大的）集合 *U* 的元素和子集时，*U* 被称为*全集*。例如，当我们讨论与素数相关的内容时，$\mathbb {N}$ 可以是全集；当我们讨论有理数和无理数时，$\mathbb {R}$ 也可以是全集。如果 *U* 是某个上下文中的全集，且 *P*(*x*) 是一个命题函数，那么使得 *P*(*x*) 为真的 $x \in U$ 的集合表示为

$$
\left\{ x \in U\bigm |P\left( x\right) \right\} \!.
$$

对于 *U* 的一个子集 *A*，我们将 $U\setminus A$ 记为 $A^\complement$，并称之为 *A* 的*补集*。令自由变量 *x* 在 *U* 中取值，我们有

$$
x\in A^\complement \ \Leftrightarrow \ \lnot \left( x\in A\right) \!.
$$

在 Python 中，我们可以像数学中一样使用集合的外延定义。让我们在交互模式下使用它。

![](img/524968_1_En_1_Figh_HTML.png)

集合 `{3,6,9}` 也可以表示为 `set([3,6,9])`。集合 `C` 中的重复元素被移除。空集表示为 `set()`。注意，`{}` 在 Python 中有不同的含义。^(¹⁰) 在本书中，我们仅在交互模式下如上所述在变量定义后立即引用该变量时使用分号 `;`。即使元素的顺序不同，集合也被视为相同。^(¹¹)

![](img/524968_1_En_1_Figi_HTML.png)

使用 `in` 表示属于符号 $\in$。

![](img/524968_1_En_1_Figj_HTML.png)

使用 `|` 和 `&` 分别表示并集 $\cup$ 和交集 $\cap$。

![](img/524968_1_En_1_Figk_HTML.png)

集合 `X` 和 `Y` 之间的包含关系表示为 `X.issubset(Y)`。

![](img/524968_1_En_1_Figl_HTML.png)

这里，`issubset` 被称为 `set` 类的一个*方法*。^(¹²) `union` 和 `intersection` 也有 `set` 类的方法表达式。

![](img/524968_1_En_1_Figm_HTML.png)

在 Python 中，一个集合被称为 `set` 类的一个对象。`set` 类的对象仅限于具有有限数量元素的对象。在数学中，我们可以考虑所有素数的集合，但无法将其表示为 `set` 类对象。只要是有限集，Python 就有一种类似于数学中集合内涵定义的 `set` 类对象表达式。

![](img/524968_1_En_1_Fign_HTML.png)

这表示所有满足 $2\leqq x<10$ 且不被任何满足 $2\leqq n< x$ 的整数 *n* 整除的整数 *x*（即素数）的集合。在 Python 中，这种表达式被称为*内联 for 语句*。



存在 `$\mathbb {R}$` 的子集，称为*区间*：
$$
\begin{array}{rl}
\left[ a,b\right] \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ x\bigm |a\leqq x\leqq b\right\} \!,\qquad &{}\qquad \left( a,b\right) \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ x\bigm |a< x< b\right\} \!,\\[6pt]
\left( a,b\right] \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ x\bigm |a<x\leqq b\right\} \!,\qquad &{}\qquad \left[ a,b\right) \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ x\bigm |a\leqq x<b\right\} \!,
\end{array}
$$
其中 `$a,b\in \mathbb {R}$` 且 `$a < b$`。它们分别称为*闭*区间、*开*区间、*开闭*区间和*闭开*区间。所有这些都称为*有限区间*。*无限区间*是
$$
\begin{array}{ll}
\left( -\infty ,a\right) \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ x\bigm |x<a\right\} \!,\qquad &{}\qquad \left[ a,\infty \right) \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ x\bigm |a\leqq x\right\} \!,\\[6pt]
\left( -\infty ,a\right] \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ x\bigm |x\leqq a\right\} \!,\quad &{}\qquad \left( a,\infty \right) \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ x\bigm |a<x\right\} \!,\\[6pt]
\left( -\infty ,\infty \right) \ {\mathop {=}\limits ^\textrm{def}}\ \mathbb {R}&{}
\end{array}
$$
其中 `$a\in \mathbb {R}$`，这里 `$-\infty$` 和 `$\infty$` 是不表示任何数的符号。

## 1.4 有序对与元组

一个将两个对象 *x* 和 *y* 耦合在一起的对 `$\left( x, y\right)$` 称为*有序对*。一个包含 *n* 个按顺序排列的项 `$x_1,x_2,\dots ,x_n$` 的表达式 `$\left( x_1,x_2,\dots ,x_n\right)$` 称为 *n* 重*元组*。有序对是二重元组。*n* 重元组 `$\left( x_1,x_2,\dots ,x_n\right)$` 中的每个项 `$x_1,x_2,\dots , x_{n}$` 称为一个*分量*。与集合的外延定义不同，分量的顺序和重复是有意义的。例如，`$\left\{ 1,2\right\}$`、`$\left\{ 2,1\right\}$` 和 `$\left\{ 1,2,2, 1\right\}$` 都表示同一个集合，但我们认为 `$\left( 1,2\right)$`、`$\left( 2,1\right)$` 和 `$\left( 1,2,2,1\right)$` 是不同的对象，分别是两个有序对和一个四重元组。

现在设 *X* 和 *Y* 为非空集合。所有满足 `$x\in X$` 和 `$y\in Y$` 的有序对 `$\left( x,y\right)$` 的集合称为 *X* 和 *Y* 的*直积*或*笛卡尔积*，记作 `$X\times Y$`。类似地，对于非空集合 `$X_1, X_2,\dots , X_{n-1}$` 和 `$X_n$`，我们用 `$X_1\times X_2\times \cdots \times X_n$` 表示所有满足 `$x_1\in X_1$`、`$x_2\in X_2$`、...、`$x_n\in X_n$` 的 *n* 重元组 `$\left( x_1,x_2,\dots ,x_n\right)$` 的集合。当 `$X_1=X_2=\cdots =X_n=X$` 时，`$X^n$` 表示直积 `$X_1\times X_2\times \cdots \times X_n$`。如果 *X* 是一个包含 *k* 个元素的有限集，那么 `$X^n$` 有 `$k^n$` 个元素。

直积 `$\mathbb {R}\times \mathbb {R}=\mathbb {R}²$` 是 *xy* 坐标平面，即所有点 (*x*, *y*) 的集合，其中 `$x, y \in \mathbb {R}$`，而 `$\mathbb {R}\times \mathbb {R}\times \mathbb {R}=\mathbb {R}³$` 是 *xyz* 坐标空间。将 `$\left( x\right)$` 与 *x* 本身等同，`$\mathbb {R}¹$` 与 `$\mathbb {R}$` 相同。

在 Python 中，一个 *n* 重元组是一个元组类对象，它由一行排列并用括号括起来的分量表示。在数学中，我们区分“元素”和“分量”这两个术语，但在 Python 中，我们习惯于像集合一样，将元组的分量称为其*元素*。

设 `$x=\left( 1,2\right)$`、`$y=\left( 2,1\right)$` 和 `$z=\left( 1,2,1\right)$`。我们通过 Python 检查 `$x=y$`、`$x=z$` 和 `$y=z$` 是否成立。

![image](img/524968_1_En_1_Figo_HTML.png)

`In[4]` 指的是 `x == y`、`x == z` 和 `y == z` 的布尔值。在 `Out[4]` 中，返回了一个布尔值的元组。

在 Python 中，我们说一个对象具有某种*数据类型*，这意味着该对象是某个*类*的实例。数据类型名称的作用类似于一个函数，它将一个具有给定数据类型的对象的值转换为另一个指定数据类型的值。这种机制称为*类型转换*。让我们将元组 `x`、`y` 和 `z` 转换为集合类对象。

![image](img/524968_1_En_1_Figp_HTML.png)

`set(x)`、`set(y)` 和 `set(z)` 都表示同一个集合 `{1,2}`。有时，转换函数 `set` 用于通过编写 `tuple(set(t))` 来删除元组 `t` 中元素的重复项。



我们可以通过索引（下标）来访问元组的元素。索引是整数，第一个（最左边的）元素索引为 0，第二个为 1，第三个为 2，依此类推。
![](img/524968_1_En_1_Figq_HTML.png)
负整数`$$-1, -2, -3, \dots $$`也可以作为索引，它们从最后一个（最右边的）元素开始向前倒数。
![](img/524968_1_En_1_Figr_HTML.png)

如果一个元组有*n*个元素，最大索引是`$$n-1$$`，最小索引是`$$-n$$`。超出此范围的整数会导致索引错误。

我们有时需要一个只有一个元素的元组。表达式`(1)`与上面所述的整数 1 含义相同，而在 Python 中，我们必须将这样的元组表示为`(1,)`。
![](img/524968_1_En_1_Figs_HTML.png)

## 1.5 映射与函数

设*X*和*Y*为非空集合。从*X*到*Y*的*映射*将*X*的每个元素分配给*Y*的一个元素。映射也是数学中的一个对象，如果需要，我们可以将其命名为*f*、*g*、*h*等。我们用`$$f: X\rightarrow Y$$`表示从*X*到*Y*的映射*f*。*f*分配给`$$x\in X$$`的唯一元素`$$y\in Y$$`记为`f(x)`。

从*X*到*Y*的所有映射的集合记为`$$Y^X$$`，即，
`$$ Y^X{\mathop {=}\limits ^\textrm{def}}\left\{ f\bigm |f:X\rightarrow Y\right\} \!. $$`
这个符号^(¹³)可能看起来有些别扭，但它源于这样一个事实：对于有*x*个元素的*X*和有*y*个元素的*Y*，`$$Y^X$$`的元素个数恰好等于`$$y^x$$`。

**练习 1.9**

证明上述关于幂集`$$Y^X$$`大小的事实。

在数学中，*函数*一词是映射的同义词，但它通常用于目标集*Y*是`$$\mathbb {R}$$`或`$$\mathbb {C}$$`的情况。在 Python 中，数学中的映射总是被称为函数（函数类的一个对象）。数学中有一些确定的函数无法用 Python 定义。一个例子是将 1 分配给有理数、将 0 分配给无理数的函数。另一方面，Python 的*函数*包含一个*过程*（*子程序*或*子程序*），它是一个任务块，只在被调用时运行。例如，`print`函数，如果我们以`print(x)`的格式调用它，会在 shell 窗口中打印出参数`x`的值，使其对我们来说足够易读。这种函数是一种内置函数，可以在任何地方使用而无需导入其名称。我们不需要知道它是如何实现的，只需要知道决定其参数（输入）和结果（输出）之间关系的规则。这样的规则被称为函数的*规范*。类型转换函数`tuple`和`set`也是内置函数的例子。

让我们通过一些例子来比较数学和 Python 中的函数定义。

1.  **通过简单表达式定义：** `$$\ \ f\left( x\right) {\mathop {=}\limits ^\textrm{def}}x²-1\. $$`
    ![](img/524968_1_En_1_Figt_HTML.png)

2.  **通过分情况定义：** `$$\ \ g\left( x\right) {\mathop {=}\limits ^\textrm{def}}\left\{ \begin{array}{ll} 0\quad &amp;{}\text { if } x&lt;0,\\ 1\quad &amp;{}\text { otherwise}.\\ \end{array} \right. $$`
    ![](img/524968_1_En_1_Figu_HTML.png)
    这等同于使用*三元运算符*的以下描述。
    ![](img/524968_1_En_1_Figv_HTML.png)

3.  **匿名函数：** `$$\ \ x\mapsto x² - 1\. $$`
    ![](img/524968_1_En_1_Figw_HTML.png)

Python 的匿名函数称为*lambda 表达式*，其思想和名称来源于数学逻辑理论中的`$$\lambda $$`演算。当不需要为函数重用而命名时，就会出现使用 lambda 表达式的情况。在数学中，例如，由`$$f\left( x\right) {\mathop {=}\limits ^\textrm{def}}x²-1$$`定义的函数`$$f:\mathbb {R}\rightarrow \mathbb {R}$$`有时写作`$$f:x\mapsto x²-1$$`，这更能描述性地表达*x*和`$$f\left( x\right) $$`之间的关系。Python 允许 lambda 表达式用于此类用途。由`def f(x): return x**2 - 1`定义的函数`f`可以写成`f = lambda x: x**2 - 1`。



阶乘函数 `f(n) = n!` 通过数学归纳法定义如下：
```
f(n) = 
  1, 当 n = 0 时,
  n * f(n-1), 其他情况.
```
在 Python 中，这样的函数被称为*递归*函数。它在执行过程中调用自身，定义如下：
```python
def factorial(n):
    if n == 0:
        return 1
    else:
        return n * factorial(n-1)
```
对于一个映射（函数）`f: X -> Y`，直积 `X × Y` 的子集 `{(x, y) | x ∈ X 且 y = f(x)}` 被称为 `f` 的*图像*。对于两个映射 `f` 和 `g`，如果它们的图像作为集合相等，则它们是同一个映射，记作 `f = g`。

考虑一个映射 `f: X -> Y`，则 `X` 被称为 `f` 的*定义域*。对于 `X` 的一个子集 `A`，由以下定义的 `Y` 的子集 `f(A)`：
```
f(A) = {f(x) | x ∈ A} = {y | 存在 x ∈ A 使得 y = f(x)}
```
被称为 `A` 关于 `f` 的*像*。另一方面，对于 `Y` 的一个子集 `B`，由以下定义的 `X` 的子集 `f^{-1}(B)`：
```
f^{-1}(B) = {x | f(x) ∈ B}
```
被称为 `B` 关于 `f` 的*原像*。

定义域 `X` 的像 `f(X)` 被称为 `f` 的*值域*，记作 `range(f)`。如果 `range(f) = Y`，则称 `f` 是*满射*或*到上*的。如果对于 `x, x' ∈ X`，只要 `x ≠ x'` 就有 `f(x) ≠ f(x')`，则称 `f` 是*单射*或*一对一*的。一个既是单射又是满射（一对一且到上）的映射被称为*双射*映射，或简称*双射*。如果 `f` 是双射，那么对于每个 `y ∈ Y`，存在唯一的 `x ∈ X` 使得 `f(x) = y`，因此我们有映射 `h: Y -> X`，它将满足 `y = f(x)` 的 `y ∈ Y` 映射到 `x ∈ X`。这个 `h` 被称为 `f` 的*逆映射*，记作 `f^{-1}`。我们有 `f^{-1}(f(x)) = x`。

设 `f: X -> Y` 和 `g: Y -> Z` 是映射。由 `h: x ↦ g(f(x))` 定义的映射 `h: X -> Z` 被称为 `f` 和 `g` 的*复合*。这个 `h` 记作 `g ∘ f`。我们有 `(g ∘ f)(x) = g(f(x))`。

假设 `f: X -> Y` 和 `g: Y -> Z` 都是双射。令 `z = (g ∘ f)(x)`，我们有：
```
(f^{-1} ∘ g^{-1})(z) = f^{-1}(g^{-1}(g(f(x)))) = f^{-1}(f(x)) = x,
```
因此，`f^{-1} ∘ g^{-1}` 是 `g ∘ f` 的逆映射，即：
```
(g ∘ f)^{-1} = f^{-1} ∘ g^{-1}.
```
将 `x ∈ X` 映射到 `x` 的映射 `id_X: X -> X` 被称为 `X` 上的*恒等映射*。它是双射的，并且其逆映射就是它自身。如果 `f: X -> Y` 是双射，则 `f^{-1} ∘ f = id_X`，`f ∘ f^{-1} = id_Y` 和 `(f^{-1})^{-1} = f` 成立。

## 1.6 Python 中的类与对象

Python 可以处理的数据被称为*对象*。*类*是一个抽象概念，它将所有具有相同数据结构的对象归为一类。例如，字面量 `3.14` 是 `float` 类的一个对象，表示一个实数。实际对象以浮点数据的形式作为二进制数据存储在计算机内存中。`int` 类对象在内存中具有不同的形式，表示一个整数。

在 Python 中，有几种类型的对象拥有元素。拥有元素的对象分为两类：一类是元素按顺序排列的，如元组；另一类是元素顺序无关紧要的，如集合。*字符串*（`str` 类对象）和*列表*（`list` 类对象）是前一类的其他例子。这些对象的元素通过整数索引，就像元组的元素一样。

**字符串及其用法：**
表示字符串的字面量用单引号 `'` 或双引号 `"` 将整个字符串括起来。字符串的元素可以通过下标引用，方式与元组相同。
```python
s = "Hello, World!"
print(s[0])  # 输出: H
```



列表将其元素包含在 `[` 和 `]` 中。我们可以通过下标来引用其中的元素。`list` 类的 `append` 方法在 `list` 类对象的末尾添加一个新元素，从而部分地改变列表的内容。

`Dictionary`（`dict` 类对象）由键和对应的值对组成。在字面量字典中，每对由一个键和它的值夹着一个冒号组成，所有对用逗号分隔并包含在花括号中。

**字典及其用法：**![](img/524968_1_En_1_Figaa_HTML.png)

列表和元组使用整数作为索引来引用其元素的值，而字典使用键作为索引来引用与该键配对的值。通过添加新的键及其值，可以部分地改变字典的内容。

可以使用 `in` 来检查一个拥有元素的对象是否包含给定的数据。此外，使用 `in`，对象的元素可以作为 `for` 语句的循环计数器的值。

**程序：** `planet.py`![](img/524968_1_En_1_Figab_HTML.png)

**第 2 行：** 循环计数器 `x` 遍历字典 `C` 的键。

**第 3 行：** `f'{x} is the {C[x]} planet in the solar system.'` 被称为 *f-string*，它是通过将值 `x` 和 `C[x]` 的字面量分别替换到 `{ }` 括起来的位置中而获得的字符串。

**第 4 行：** 没有参数的 `print` 函数只发送一个换行符。

**第 5 行：** 字典中键的顺序由 Python 的便利性决定（参见脚注 10）。如果想按某种意图排序，请使用 `sorted` 函数。在此示例中，期望的是字典序。我们可以通过更改 `sorted` 的参数来选择另一种顺序。![](img/524968_1_En_1_Figac_HTML.png)请注意，f-string 是自 Python 3.6 以来添加的相对较新的表示法。最好也了解之前使用的其他等效表示法。![](img/524968_1_En_1_Figad_HTML.png)

`In[2]` 使用 f-string，`In[3]` 使用字符串类的 `format` 方法，`In[4]` 使用格式化运算符 `%`。

`list` 类有一个 `sort` 方法，它与 `sorted` 函数相似但不相同。![](img/524968_1_En_1_Figae_HTML.png)

专门用于操作某个类对象的函数称为该类的 *方法*。`sort` 方法被认为是 *破坏性的*，因为它重写了该方法所作用的对象。`list` 类的 `append` 方法也是破坏性的，因为它修改了列表的内容。同样，`C['Saturn'] = '6th'` 重写了字典 `C` 的内容。列表、集合和字典在创建后可以更改其部分或全部内容的意义上被称为 *可变* 对象。元组和字符串是 *不可变* 对象，其内容在对象创建后无法更改。`int`、`float` 和 `complex` 类的对象也是不可变的。不可变对象可以作为字典的键。

## 1.7 列表、数组和矩阵

通常，几种项目的序列被称为列表。项目的数量被称为列表的 *长度* 或 *大小*。

在数学中，术语元组和列表的使用可以大致描述如下。在使用元组的上下文中，其长度是恒定的，其每个分量都是某个固定特定集合的元素，即元组是某个笛卡尔积集合的元素。另一方面，长度可变的列表用于简单地列举对象，并不意识到它是任何笛卡尔积集合的元素。

Python 中元组和列表的区别很简单。元组是不可变的，列表是可变的。正如我们所看到的，元组用 `(` 和 `)` 包围其元素，而列表用 `[` 和 `]` 包围它们。![](img/524968_1_En_1_Figaf_HTML.png)

要引用元组或列表的 *第 i 个* 元素，请使用 `A ![$$i-1$$ ]` 或 `B ![$$i-1$$ ]`，因为下标从 0 开始而不是从 1 开始。尝试更改 `In[5]` 中元组的元素会引发错误。

`tuple` 类对象没有任何诸如 `append` 或 `sort` 之类的方法。正如我们考虑没有元素的空集一样，元组和列表都可能没有元素。它们的长度为 0，分别用 `()` 和 `[]` 表示。

令 ![$$k_1,k_2,\dots ,k_n\in \mathbb {N}$$](img/524968_1_En_1_Chapter_TeX_IEq270.png)  且 ![$$ I\ =\ \left\{ 1,2,\dots ,k_1\right\} \times \left\{ 1,2,\dots ,k_2\right\} \times \cdots \times \left\{ 1,2,\dots ,k_n\right\} \!. $$](img/524968_1_En_1_Chapter_TeX_Equ40.png)对于任何非空集合 *X*，我们称映射 ![$$A: I\rightarrow X$$](img/524968_1_En_1_Chapter_TeX_IEq271.png)  为 *X* 上的 *n 维数组*，并将其记为 ![$$ \bigl [\, a_{i_1 i_2 \cdots i_n}\,\bigr ]{}_{i_1=1}^{k_1},\,{}_{i_2=1}^{k_2},\,\cdots ,\,{}_{i_n=1}^{k_n}, $$](images/524968_1_En_1_Chapter/524968_1_En_1_Chapter_TeX_Equ41.png)其中对于 ![$$\left( i_1,i_2,\dots ,i_n\right) \in I$$](img/524968_1_En_1_Chapter_TeX_IEq273.png) ， ![$$a_{i_1 i_2 \cdots i_n} = A\bigl (\left( i_1,i_2,\dots ,i_n\right) \bigr )$$](img/524968_1_En_1_Chapter_TeX_IEq274.png)  是 *X* 的一个元素，称为 *A* 的 ![$$i_1i_2\cdots i_n$$](img/524968_1_En_1_Chapter_TeX_IEq275.png)  -th *分量* 或 *元素*，而 ![$$i_1i_2\cdots i_n$$](img/524968_1_En_1_Chapter_TeX_IEq276.png)  是其 *下标* 或 *索引*。一维数组 ![$$\left[ \, a_i\,\right] {}_{i=1}^k$$](images/524968_1_En_1_Chapter/524968_1_En_1_Chapter_TeX_IEq277.png)  被视为 *k* 元组 ![$$\left( a_1,\ a_2,\ \dots ,\ a_k\right) $$](img/524968_1_En_1_Chapter_TeX_IEq278.png) 。二维数组 ![$$\left[ \, a_{ij}\,\right] {}_{i=1}^k,\,{}_{j=1}^l$$](images/524968_1_En_1_Chapter/524968_1_En_1_Chapter_TeX_IEq279.png)   写成 ![$$ \left[ \begin{array}{cccc} a_{11}&amp;{}a_{12}&amp;{}\cdots &amp;{}a_{1l}\\ a_{21}&amp;{}a_{22}&amp;{}\cdots &amp;{}a_{2l}\\ \vdots &amp;{}\vdots &amp;{}&amp;{}\vdots \\ a_{k1}&amp;{}a_{k2}&amp;{}&amp;{}a_{kl}\\ \end{array} \right] $$](images/524968_1_En_1_Chapter/524968_1_En_1_Chapter_TeX_Equ42.png)被称为 *形状* 为 ![$$\left( k,l\right) $$](img/524968_1_En_1_Chapter_TeX_IEq284.png)  或 ![$$k\times l$$](img/524968_1_En_1_Chapter_TeX_IEq285.png)  的 *矩阵* ^(¹⁴)。矩阵的水平排列称为 *行*，从顶部开始计数为第一行、第二行、第三行、... 和第 *k* 行。矩阵的垂直排列称为 *列*，从左侧开始计数为第一列、第二列、... 和第 *l* 列。

许多编程语言有一种称为 *数组* 的数据结构，我们可以用它来表示矩阵。默认的 Python 中没有称为数组的特殊类。这是因为我们通常可以通过嵌套列表来表示矩阵。

**程序：** `matrix.py`![](img/524968_1_En_1_Figag_HTML.png)

**第 1 行：** 对象 `A` 是一个包含三个元素的列表，所有元素都是列表。

**第 4 行：** `print` 函数通常在末尾发送一个换行符，但如果在关键字参数 `end` 中指定了某个字符串，则换行符将被该字符串替换。![](img/524968_1_En_1_Figah_HTML.png)



典型的编程语言实现要求数组元素具有相同的数据类型。然而，在 Python 中，数组被嵌套列表所替代，因此数组元素可以具有不同的数据类型。例如，我们可以使用一个数组，其中第一列是字符串，表示学生姓名；第二列是整数，表示学号，以此类推。尽管具有这种灵活性，但使用列表作为矩阵时，随着矩阵尺寸的增大，计算速度会变慢，额外的原因是 Python 的实现是解释型的。^(¹⁵)

另一方面，NumPy 允许我们通过使用`ndarray`类（在后续描述中我们将简称为数组^(¹⁶)）来执行快速的向量和矩阵计算。该类为这些计算提供了便捷的函数和方法，使我们的代码更易于编写和阅读。

## 1.8 图像数据的准备

### 1.8.1 使用 PIL 和 NumPy 对图像数据进行二值化

准备一个灰度图像文件。如有必要，请参考附录 A.6，从你喜欢的照片或图像创建一个灰度图像文件。图像由一个矩阵表示，其元素是每个像素的灰度值。这里，假设准备好的灰度图像文件是附录 A.4 中的`mypict1.jpg`。

**程序：** `graph1.py` ![](img/524968_1_En_1_Figai_HTML.png)

**第 1 行：** 从 PIL 导入模块`PIL.Image`并命名为`Img`。

**第 2 行：** 从 NumPy 导入名称`array`和`zeros`。

**第 3 行：** 导入模块`matplotlib.pyplot`并命名为`plt`。

**第 5 行：** 从`mypict1.jpg`读取数据。

**第 6 行：** 从`im`（PIL 图像数据结构的一个对象）生成数组`A`。NumPy 中定义的函数`array`是一种比嵌套列表表示的矩阵更方便的数据结构。

**第 5-9 行：** `A`由`m` ![$$\times $$](img/524968_1_En_1_Chapter_TeX_IEq286.png) `n`个元素组成。图像灰度值的平均值`avr`是`A`所有元素之和`A.sum()`除以像素数`m*n`。

**第 11-14 行：** 构造数组`L`，其第`k`个元素是灰度值为`k`的所有像素的数量，其中`k`是从 0 到 255 的整数。

**第 16 行：** 绘制`L`的图形（图 1.3），显示图像灰度值的分布。

**第 17 行：** 在`avr`的值处绘制一条垂直线。 ![](img/524968_1_En_1_Figaj_HTML.png) ![](img/524968_1_En_1_Fig3_HTML.png)

图 1.3

像素灰度值分布图

让我们看看`A`的内容。 ![](img/524968_1_En_1_Figak_HTML.png)

由于内容太多，无法在 shell 窗口中显示`A`的所有内容，因此它们被截断了。表达式`dtype=uint8`意味着每个元素的数据类型是 8 位无符号整数（0 到 255 的整数），表示灰度值；0 是纯黑色，255 是纯白色。在数组中，其元素必须统一为相同类型。数组`A`的元素通过`A[i, j]`引用。与列表和元组一样，下标从 0 开始。

**程序：** `mypict1.py` ![](img/524968_1_En_1_Figal_HTML.png)

**第 5 行：** 表达式`A < 200`返回一个与`A`形状相同的布尔类对象数组，如果`A`的对应元素小于 200，则其元素为`True`，否则为`False`。因此，200 是灰度值的阈值。该数组被赋值给`B`。你应该参考图像灰度值的平均值和分布，为此阈值选择另一个值。如果该值小于（大于）平均值，则数组`B`中值为`True`的像素数量将大于（小于）值为`False`的数量。 ![](img/524968_1_En_1_Figam_HTML.png)

**第 7、8 行：** 对于图像的较长边，使 ![$$x_0$$](img/524968_1_En_1_Chapter_TeX_IEq287.png) 或 ![$$y_0$$](img/524968_1_En_1_Chapter_TeX_IEq288.png) 等于 1。

**第 10、11 行：** 为了使图像中第`i`行第`j`列的像素对应于`xy`坐标平面上的点 ![$$\left( x, y\right) $$](img/524968_1_En_1_Chapter_TeX_IEq289.png)，定义函数`f`为
![$$ f\ :\ \left( i,j\right) \ \mapsto \ \Biggl (x_0\left( -1+\dfrac{2j}{n-1}\right) \!,\ y_0\left( 1-\dfrac{2i}{m-1}\right) \Biggr ). $$](img/524968_1_En_1_Chapter_TeX_Equ43.png)
这个`f`将图像的四个角映射到`xy`坐标平面上一个矩形的对应角，具体为
![$$\begin{aligned} \left( 0,0\right) &amp;\ \mapsto \ {} &amp;\left( -x_0,\, \phantom {-}y_0\right) \!,\\ \left( 0,n-1\right) &amp;\ \mapsto \ {} &amp;\left( \phantom {-}x_0,\, \phantom {-}y_0\right) \!,\\ \left( m-1,0\right) &amp;\ \mapsto \ {} &amp;\left( -x_0,\, -y_0\right) \!,\\ \left( m-1,n-1\right) &amp;\ \mapsto \ {} &amp;\left( \phantom {-}x_0,\, -y_0\right) \!. \end{aligned}$$](img/524968_1_En_1_Chapter_TeX_Equ44.png)
如果图像是正方形，即 ![$$m=n$$](img/524968_1_En_1_Chapter_TeX_IEq290.png)，那么 ![$$x_0=y_0=1$$](img/524968_1_En_1_Chapter_TeX_IEq291.png)，否则较长边恰好位于 ![$$-1$$](img/524968_1_En_1_Chapter_TeX_IEq292.png) 和 1 之间。

**第 13 行：** 扫描`B`以创建坐标列表`P`，其中 ![$$\left( x,y\right) $$](img/524968_1_En_1_Chapter_TeX_IEq293.png) 满足 `B[i,j]` 等于 `True`。

**第 14、15 行：** 使用`repr`函数将`P`转换为字符串，并将其写入文本文件`mypict1.txt`。`'w'`表示以写入模式打开文件。还有一个`str`函数可以将对象转换为字符串。它给出一个可读的字符串，但该字符串可能无法作为 Python 代码求值。由`repr`函数转换的字符串可以通过`eval`函数恢复。 ![](img/524968_1_En_1_Figan_HTML.png)

以下程序读取文本文件`mypict1.txt`并显示黑白图像。

**程序：** `mypict2.py` ![](img/524968_1_En_1_Figao_HTML.png)

**第 3、4 行：** 打开文件`mypict1.txt`进行读取，`eval`将`mypict1.py`创建的文件字符串数据转换为数据列表。

**第 5 行：** `P`是元组 ![$$(x_i, y_j)$$](img/524968_1_En_1_Chapter_TeX_IEq295.png) 的列表 ![$$[\left( x_1,y_1\right) \!,\ \left( x_2,y_2\right) \!,\ \dots ,\ \left( x_n,y_n\right) ]$$](images/524968_1_En_1_Chapter/524968_1_En_1_Chapter_TeX_IEq294.png)。将其分为`x`坐标的列表 ![$$[x_1, x_2, \dots , x_n]$$](images/524968_1_En_1_Chapter/524968_1_En_1_Chapter_TeX_IEq296.png) 和`y`坐标的列表 ![$$[y_1, y_2, \dots , y_n]$$](images/524968_1_En_1_Chapter/524968_1_En_1_Chapter_TeX_IEq297.png)，并分别用`x`和`y`表示。

**第 6 行：** 使用 Matplotlib 创建散点图。方法`scatter`的关键字参数`s=3`决定了在坐标 ![$$\left( x_i,y_i\right) $$](img/524968_1_En_1_Chapter_TeX_IEq298.png) 处绘制点的大小。

**第 7 行：** `plt.axis`中的参数`'scaled'`使图形的纵横比与`x`坐标范围和`y`坐标的范围之比相匹配。这样，图像显示在图 1.4 的左侧。黑白图像的质量取决于你在`mypict1.py`中选择的阈值。图 1.4 的右侧是第 7 行中`plt.xlim(-0.25, 0.25)`、`plt.ylim(-0.25, 0.25)`指定部分的放大视图。 ![](img/524968_1_En_1_Fig4_HTML.png)

图 1.4

黑白图像（左）及其部分放大视图（右）



### 1.8.2 用于创建手写字符复数值数据的图形用户界面

在第 6 章和第 10 章中，我们将处理复数值数据。在本章中，我们制作一个图形用户界面^(¹⁷)工具，该工具可以在二维平面上创建线条图形，例如手写汉字^(¹⁸)（图 1.5），将其转换为复数值数据，并保存到文件中。这里，我们使用内置库 `Tkinter`。

我们将手写字符视为在复平面上正方形区域 ![$$-1\leqq \textrm{Re}\, z \leqq 1$$](img/524968_1_En_1_Chapter_TeX_IEq299.png) 和 ![$$-1\leqq \textrm{Im}\, z \leqq 1$$](img/524968_1_En_1_Chapter_TeX_IEq300.png)（ ![$$z\in \mathbb {C}$$](img/524968_1_En_1_Chapter_TeX_IEq301.png) ）内，按照书写顺序排列的一系列点。该序列表示为一个复数列表，其字符串表示形式存储在文本文件中。

**程序：** `tablet.py` ![](img/524968_1_En_1_Figap_HTML.png)![](img/524968_1_En_1_Fig5_HTML.png)

图 1.5

用于在复平面上创建线条图形的图形用户界面

**第 1 行：** 使用 `tkinter` 库创建图形用户界面工具。在 `tkinter` 的 `Tk` 类对象上，放置一个可通过鼠标点击操作的 `Button` 类对象，以及一个可以通过鼠标拖拽绘制线条形状的 `Canvas` 类对象。

**第 3、4 行：** 创建一个表示画布上点的对象。由于此函数只有一行，因此可以将第 4 行的返回值表达式直接写在第 6 行的 `PushButton` 函数和第 10 行的 `DragMouse` 函数中，但这样会使一行变得很长且难以阅读，因此将其定义为一个辅助函数。在编程中，编写易于阅读的代码也很重要。

**第 6–28 行：** 定义在检测到鼠标操作时执行的函数。当点击鼠标按钮时，绘制一条新的线段；当拖动鼠标时，其轨迹成为一条线段。线段存储为两个列表。一个是表示点位置坐标的元组列表。另一个是画布上的点对象（小黑圆圈）列表。我们在保存图形时使用前者，在擦除线段时使用后者。我们将一个列表视为一条线段，该列表记录了在拖动鼠标时，鼠标指针位置坐标和画布上生成的点对象这一对的变化。

**第 30 行：** `filename` 是点击保存按钮时保存数据的文件名。

**第 31 行：** `Segs` 是表示线段的列表对象的列表。

**第 32–38 行：** 在屏幕上创建一个窗口，在其中嵌入画布和按钮，并通过鼠标操作决定调用哪个函数。当按下擦除按钮时，最后绘制的线段被移除。当点击保存按钮时，`Segs` 的位置坐标数据被转换为复数，并作为列表保存在文件中。

**第 39 行：** 进入一个等待鼠标活动的无限循环。除非关闭创建的窗口，否则程序不会退出。从这个意义上说，它被称为*事件驱动编程*，即我们在程序中描述当某个事件发生时采取什么行动，并等待事件发生。

### 1.8.3 带灰度的手写字符数据

字符数据可以被视为灰度平面图形，而不是线条图形。图 1.6 展示了一些 MNIST 手写数字数据，这些数据经常被用作机器学习系统的学习和测试数据。![](img/524968_1_En_1_Fig6_HTML.png)

图 1.6

精选的 MNIST 数据

访问主页 [`​yann.​lecun.​com/​exdb/​mnist/​`](http://yann.lecun.com/exdb/mnist/)，我们会找到以下标签：

*   `train-images-idx3-ubyte.gz`：训练集图像（9912422 字节）

*   `train-labels-idx1-ubyte.gz`：训练集标签（28881 字节）

*   `t10k-images-idx3-ubyte.gz`：测试集图像（1648877 字节）

*   `t10k-labels-idx1-ubyte.gz`：测试集标签（4542 字节）。

下载这些文件，解压^(¹⁹)并按如下方式重命名这些文件：

*   `train-images.bin`

*   `train-labels.bin`

*   `test-images.bin`

*   `test-labels.bin`。

将它们放在与下面程序 `mnist.py` 相同的文件夹中。文件 `train-images.bin`（或 `test-images.bin`）总共包含 60,000（或 10,000）张图像。每张图像的标签（表示图像的数字）可以在 `train-labels.bin` 和 `test-labels.bin` 中找到。通常，`train-*` 文件用作机器学习的学习数据，`test-*` 文件用作测试数据。所有这些都是二进制文件，其数据格式在上述主页的末尾有说明。^(²⁰)

让我们查看文件内部。我们检查每个字符的图像数据数量，并计算它们的平均值。

**程序：** `mnist.py` ![](img/524968_1_En_1_Figaq_HTML.png)

**第 4 行：** `N` 是数据的数量。

**第 5、6 行：** 打开字符图像的二进制文件，并将其作为无符号 8 位整数读取到最后。我们可以将 `np.fromfile` 函数的最后一个参数 `-1` 更改为一个正整数，这表示要读取的字符图像数量。前 15 个字节由头部组成，因此只读取从第 16 个字节开始的数据，并将其设置为数组 `X`。

**第 7 行：** `X` 是一个具有 ![$$N\times 28\times 28$$](img/524968_1_En_1_Chapter_TeX_IEq302.png) 个元素的一维数组，因此将其转换为三维数组。我们将其视为 *N* 个形状为 ![$$\left( 28,28\right) $$](img/524968_1_En_1_Chapter_TeX_IEq303.png) 的矩阵，其分量是揭示灰度值的无符号 8 位整数。

**第 8、9 行：** 读取标签的二进制文件。从第 8 个字节开始的第 *n* 个字节是一个从 0 到 9 的整数值，它是 `X` 中第 *n* 个矩阵的数字（标签）。将此标签列表放入数组 `Y` 中。

**第 10 行：** 创建一个字典，其键是标签 `k`，值是一个矩阵列表，每个矩阵都是手写为数字 `k` 的模式。该列表最初为空。`set(Y)` 是数组 `Y` 中所有元素的集合，实际上它应该是 `{0,1,2,3,4,5,6,7,8,9}`。

**第 11–13 行：** `zip(X, Y)` 是通过依次从 `X` 中提取 `x` 和从 `Y` 中提取 `y` 创建的元组 `(x,y)` 的列表。矩阵 `x` 具有标签 `y`，因此将 `x` 添加到字典中标签为 `y` 的项列表中。通过这种方式，完成了按标签分类图像的字典 `D`。第 13 行检查每个标签有多少张图像。字典中的键通过 `sorted` 函数排序，并以列表形式按 0, 1, 2, ..., 9 的顺序显示图像数量。

**第 15–28 行：** 显示每个标签的前 10 个模式和图像的总平均值。第 15 行准备在一个图表中嵌入多个图形。将图表排列成 11 行 10 列。最后一行用于图像的总平均值。第 16 和 17 行调整图表的边距。在第 20 行，将黑白反转图像设置为 `A`。第 21 行以灰度绘制每个 `A`。第 22 和 23 行设置不绘制每个图表的坐标轴刻度。第 24–27 行通过取像素灰度值的简单平均值来计算平均值，并将其设置为 `A`。第 25 行绘制平均值 `A`。第 28 行实际显示图 1.6。![](img/524968_1_En_1_Figar_HTML.png)

测试数据中，每个标签分别有 980、1135、1032、1010、982、892、958、1028、974 和 1009 张图像。




# 2. 线性空间与线性映射

Makoto Tsukada^(1  ), Yuji Kobayashi^(2  ), Hiroshi Kaneko^(2  ), Sin-Ei Takahasi^(2  ), Kiyoshi Shirayanagi^(3  ) and Masato Noguchi^(3  )

(1) 日本千叶县船桥市东邦大学信息科学系
(2) 日本千叶县船桥市数学与游戏实验室
(3) 日本千叶县船桥市东邦大学信息科学系

Makoto Tsukada（通讯作者）
Email: tsukada@is.sci.toho-u.ac.jp

Yuji Kobayashi
Email: kobayasi@is.sci.toho-u.ac.jp

Hiroshi Kaneko
Email: kaneko@is.sci.toho-u.ac.jp

Sin-Ei Takahasi
Email: sin_ei1@yahoo.co.jp

Kiyoshi Shirayanagi
Email: kiyoshi.shirayanagi@is.sci.toho-u.ac.jp

Masato Noguchi
Email: masato.noguchi@is.sci.toho-u.ac.jp

基于前一章的数学准备，我们将学习线性空间——线性代数上演的舞台，以及在线性代数中扮演主角的线性映射。

线性空间就是一组向量的集合（具有某些性质）。你可能从高中数学中熟悉的平面向量和空间向量就是向量的例子。在这里，我们将了解到像多项式和三角函数这样的函数也是向量。将这种思考延伸，声音也可以被视为向量。利用 Python，我们可以看到或听到这些各种各样的向量。

在本章中，我们将使用抽象论证（抽象线性空间）。你可能认为抽象论证既繁琐又无聊，但它是科学中以统一方式处理看似不同对象的最重要方法，并能让我们获得良好的理解。如果你能习惯于从几个公理出发，通过严谨的逐步论证得出结果的过程，进展将会变得容易得多。

在后续章节中，这些抽象论证将通过我们自己的双手或计算机，实现为具体的计算方法。

## 2.1 线性空间

在本书中，![$$\mathbb {K}$$](img/524968_1_En_2_Chapter_TeX_IEq1.png) 表示所有实数的集合 ![$$\mathbb {R}$$](img/524968_1_En_2_Chapter_TeX_IEq2.png) 或所有复数的集合 ![$$\mathbb {C}$$](img/524968_1_En_2_Chapter_TeX_IEq3.png)。![$$\mathbb {K}$$](img/524968_1_En_2_Chapter_TeX_IEq4.png) 被称为*标量域*，其元素被称为*标量*。

一个集合 *V* 如果满足以下五个条件，则被称为在 ![$$\mathbb {K}$$](img/524968_1_En_2_Chapter_TeX_IEq6.png) 上的*线性空间*或*向量空间*（*V* 的元素被称为*向量*）。^(²¹)

1.  L1. 对于任意向量 ![$$\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq7.png) 和 ![$$\boldsymbol{y}$$](img/524968_1_En_2_Chapter_TeX_IEq8.png)，它们的*向量和* ![$$\boldsymbol{x} + \boldsymbol{y} \in V$$](img/524968_1_En_2_Chapter_TeX_IEq9.png) 是确定的（**对向量加法封闭**）。^(²²)

2.  L2. 对于任意向量 ![$$\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq13.png) 和任意标量 *a*，*标量倍* ![$$a \boldsymbol{x} \in V$$](img/524968_1_En_2_Chapter_TeX_IEq14.png) 是确定的（**对标量乘法封闭**）。

3.  L3. 在 *V* 中确定了一个称为*零向量*的特殊向量 ![$$\boldsymbol{0}$$](img/524968_1_En_2_Chapter_TeX_IEq15.png)（**零向量的存在性**）。

4.  L4. 对于任意向量 ![$$\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq16.png)，确定了一个称为其*逆向量*的向量 ![$$-\boldsymbol{x} \in V$$](img/524968_1_En_2_Chapter_TeX_IEq17.png)（**逆向量的存在性**）。

5.  L5. 在上述确定的向量和、标量倍、零向量和逆向量上，满足以下称为**线性空间公理**^(²³) 的条件集：

    | (a) ![$$\boldsymbol{x}+\boldsymbol{y}=\boldsymbol{y}+\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq18.png) | (b) ![$$\left( \boldsymbol{x}+\boldsymbol{y}\right) +\boldsymbol{z}=\boldsymbol{x}+\left( \boldsymbol{y}+\boldsymbol{z}\right) $$](img/524968_1_En_2_Chapter_TeX_IEq19.png) |
    | (c) ![$$\boldsymbol{x}+\boldsymbol{0}=\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq20.png) | (d) ![$$\boldsymbol{x}+\left( -\boldsymbol{x}\right) =\boldsymbol{0}$$](img/524968_1_En_2_Chapter_TeX_IEq21.png) |
    | (e) ![$$a\left( \boldsymbol{x}+\boldsymbol{y}\right) =a\boldsymbol{x}+a\boldsymbol{y}$$](img/524968_1_En_2_Chapter_TeX_IEq22.png) | (f) ![$$\left( a+b\right) \boldsymbol{x}=a\boldsymbol{x}+b\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq23.png) |
    | (g) ![$$\left( ab\right) \boldsymbol{x}=a\left( b\boldsymbol{x}\right) $$](img/524968_1_En_2_Chapter_TeX_IEq24.png) | (h) ![$$1\boldsymbol{x}=\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq25.png) . |

    这里，我们将标量 ![$$0 \in \mathbb {K}$$](img/524968_1_En_2_Chapter_TeX_IEq26.png) 与向量 ![$$\boldsymbol{0} \in V$$](img/524968_1_En_2_Chapter_TeX_IEq27.png) 区分开来，而 ![$$1 \in \mathbb {K}$$](img/524968_1_En_2_Chapter_TeX_IEq28.png) 是一个标量。




在 ![$$\mathbb {R}$$](img/524968_1_En_2_Chapter_TeX_IEq29.png) 上的线性空间有时被称为*实线性空间*，其中向量只能与实数相乘。在 ![$$\mathbb {C}$$](img/524968_1_En_2_Chapter_TeX_IEq30.png) 上的线性空间被称为*复线性空间*，允许与复数相乘。特别地，![$$\mathbb {R}$$](img/524968_1_En_2_Chapter_TeX_IEq31.png) 本身是一个实线性空间，而 ![$$\mathbb {C}$$](img/524968_1_En_2_Chapter_TeX_IEq32.png) 是一个复线性空间。通过将复数视为向量，实数视为标量，以及复数与实数的乘积视为标量乘法，![$$\mathbb {C}$$](img/524968_1_En_2_Chapter_TeX_IEq33.png) 也是一个实线性空间。这里，标量 0 和向量 ![$$\boldsymbol{0}$$](img/524968_1_En_2_Chapter_TeX_IEq34.png) 重合。另一方面，即使我们将复数视为标量，实数与复数的乘积视为标量乘法，![$$\mathbb {R}$$](img/524968_1_En_2_Chapter_TeX_IEq35.png) 也不是一个复线性空间。事实上，这种标量乘法在 ![$$\mathbb {R}$$](img/524968_1_En_2_Chapter_TeX_IEq36.png) 中不封闭。

平面上（或空间中）的有向线段被等同于通过平移得到的线段。它们具有相同的大小和相同的方向，我们将这个量表示为 ![$$\vec {x}$$](img/524968_1_En_2_Chapter_TeX_IEq37.png)。图 2.1 图形化地展示了向量和 ![$$\vec {x}+\vec {y}$$](img/524968_1_En_2_Chapter_TeX_IEq38.png) 是如何确定的，以及为什么它等于 ![$$\vec {y}+\vec {x}$$](img/524968_1_En_2_Chapter_TeX_IEq39.png)（线性空间的公理 (a)）。

![](img/524968_1_En_2_Fig1_HTML.png)

图 2.1 向量和

我们如下定义标量乘法 ![$$a\vec {x}$$](img/524968_1_En_2_Chapter_TeX_IEq40.png)。当 ![$$a &gt; 0$$](img/524968_1_En_2_Chapter_TeX_IEq41.png) 时，我们将 ![$$\,\vec {x}\,$$](img/524968_1_En_2_Chapter_TeX_IEq42.png) 的大小乘以 *a* 而不改变方向。当 ![$$a &lt; 0$$](img/524968_1_En_2_Chapter_TeX_IEq43.png) 时，我们将大小乘以 |*a*| 并将方向反向。当 ![$$a = 0$$](img/524968_1_En_2_Chapter_TeX_IEq44.png) 时，![$$a\vec {x}$$](img/524968_1_En_2_Chapter_TeX_IEq45.png) 的大小为 0，没有特定方向，是零向量 ![$$\vec {0}$$](img/524968_1_En_2_Chapter_TeX_IEq46.png)。此外，对于 ![$$a = -1$$](img/524968_1_En_2_Chapter_TeX_IEq48.png)，![$$a\vec {x}$$](img/524968_1_En_2_Chapter_TeX_IEq47.png) 是逆向量 ![$$-\vec {x}$$](img/524968_1_En_2_Chapter_TeX_IEq49.png)。这样，向量和、标量乘法、零向量和逆向量就确定了。仅考虑实数进行标量乘法，^(²⁴) 所有这些向量的集合构成一个实线性空间。

### 练习 2.1

解释图 2.1 所示线性空间中公理 (b)–(h) 的几何意义。

在 Python 中，我们可以用元组或列表表示向量，但它不支持向量运算。使用 NumPy，我们可以像处理常见数学公式一样操作向量和与标量乘法。结合 Matplotlib 库，让我们在平面上直观地验证 ![$$\vec {x}+\vec {y}=\vec {y}+\vec {x}$$](img/524968_1_En_2_Chapter_TeX_IEq50.png)。

**程序：** `vec2d.py` ![](img/524968_1_En_2_Figa_HTML.png)

**第 4 行：** 向量 ![$$\vec {0}=\left( 0, 0\right) $$](img/524968_1_En_2_Chapter_TeX_IEq51.png)、![$$\vec {x}=\left( 3, 2\right) $$](img/524968_1_En_2_Chapter_TeX_IEq52.png) 和 ![$$\vec {y}=\left( 1, 2\right) $$](img/524968_1_En_2_Chapter_TeX_IEq53.png) 分别由数组 `o`、`x` 和 `y` 表示。使用数组表示向量，向量和 ![$$\vec {x}+\vec {y}$$](img/524968_1_En_2_Chapter_TeX_IEq54.png) 表示为 `x + y`，标量乘法 ![$$2\vec {x}$$](img/524968_1_En_2_Chapter_TeX_IEq55.png) 表示为 `2 * x`。

**第 5、6 行：** 绘制为箭头的向量列表。起点、向量和颜色的三元组是确定箭头的参数。

**第 7–9 行：** 使用 Matplotlib 中的 `quiver` 函数为列表 `arrows` 中的每个三元组 `(p, v, c)` 绘制一个箭头。前四个实参称为*位置参数*。后三个参数 `color`、`units`、`scale` 称为*命名参数*，`=` 右侧是实参。位置参数的顺序很重要，但命名参数的顺序无关紧要。你可以改变顺序，因为名称传达了含义。`units='xy'` 表示如何给出箭头的大小，并用 *x* 和 *y* 坐标指定。`scale=1` 是箭头的比例，值越大尺寸越小。

**第 10 行：** 绘制框架，我们得到图 2.2 中的左侧图。

**程序：** `vec3d.py` ![](img/524968_1_En_2_Figb_HTML.png)

**第 3、4 行：** 使用 VPython 的 `vector` 类，分别用 `o`、`x`、`y` 和 `z` 表示向量 ![$$\vec {0}=\left( 0,0,0\right) $$](img/524968_1_En_2_Chapter_TeX_IEq56.png)、![$$\vec {x}=\left( 1,0,0\right) $$](img/524968_1_En_2_Chapter_TeX_IEq57.png)、![$$\vec {y}=\left( 0,1,0\right) $$](img/524968_1_En_2_Chapter_TeX_IEq58.png) 和 ![$$\vec {z}=\left( 0,0,1\right) $$](img/524968_1_En_2_Chapter_TeX_IEq59.png)。

**第 5–7 行：** 绘制为箭头的向量列表。起点和向量的二元组是确定箭头的参数。

**第 8、9 行：** 为 `arrows` 中的每个二元组 `(p, v)` 绘制一个箭头。向量的颜色和坐标轴的粗细由向量的分量和大小决定。我们可以用鼠标改变图 2.2 中右侧图的视角。

![](img/524968_1_En_2_Fig2_HTML.png)

图 2.2 平面向量（左）和空间向量（右）

### 练习 2.2

使用 `vec3d.py`，验证线性空间的其他公理。

从线性空间的公理，可以立即推导出以下断言。^(²⁵)

1.  ![$$\boldsymbol{x}+\boldsymbol{y}=\boldsymbol{z}\,\Rightarrow \,\boldsymbol{y}=\boldsymbol{z}-\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq63.png)（注：![$$\boldsymbol{z}-\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq64.png) 表示 ![$$\boldsymbol{z}+\left( -\boldsymbol{x}\right) $$](img/524968_1_En_2_Chapter_TeX_IEq65.png)）。




1.  假设 $\boldsymbol{x}+\boldsymbol{y}=\boldsymbol{z}$，则
    $$
    \begin{array}{llll}
    \boldsymbol{y}&{}={}&{}\boldsymbol{y}+\boldsymbol{0}&{}\text {(公理 (c))}\\[6pt]
    &{}={}&{}\boldsymbol{y}+\bigl (\boldsymbol{x}+\left( -\boldsymbol{x}\right) \bigr )&{}\text {(公理 (d))}\\[6pt]
    &{}={}&{}\left( \boldsymbol{y}+\boldsymbol{x}\right) +\left( -\boldsymbol{x}\right) &{}\text {(公理 (b))}\\[6pt]
    &{}={}&{}\left( \boldsymbol{x}+\boldsymbol{y}\right) +\left( -\boldsymbol{x}\right) &{}\text {(公理 (a))}\\[6pt]
    &{}={}&{}\boldsymbol{z}+\left( -\boldsymbol{x}\right) \!.&{}\text {(假设)}\\
    \end{array}
    $$

2.  $a\boldsymbol{x}=\boldsymbol{y}\,\Rightarrow \,\boldsymbol{x}=\dfrac{\boldsymbol{y}}{a}$，如果 $a\not =0$（注：$\dfrac{\boldsymbol{y}}{a}$ 表示 $\dfrac{1}{a}\,\boldsymbol{y}$）。

    假设 $a\not =0$ 且 $a\boldsymbol{x}=\boldsymbol{y}$，则
    $$
    \begin{array}{llll}
    \boldsymbol{x}&{}={}&{}1\boldsymbol{x}&{}\text {(公理 (h))}\\[6pt]
    &{}={}&{}\left( \dfrac{1}{a}\cdot a\right) \boldsymbol{x}&{}\text {(数的性质)}\\[12pt]
    &{}={}&{}\dfrac{1}{a}\left( a\boldsymbol{x}\right) &{}\text {(公理 (g))}\\[12pt]
    &{}={}&{}\dfrac{1}{a}\boldsymbol{y}.&{}\text {(假设)}\\
    \end{array}
    $$

3.  $\boldsymbol{x}+\boldsymbol{y}=\boldsymbol{x}\,\Rightarrow \,\boldsymbol{y}=\boldsymbol{0}$（**零向量的唯一性**）。

    如果 $\boldsymbol{x}+\boldsymbol{y}=\boldsymbol{x}$，则 $\boldsymbol{y}=\boldsymbol{x}+\left( -\boldsymbol{x}\right) =\boldsymbol{0}$，由 1 得。

4.  $0\boldsymbol{x}=\boldsymbol{0}$。

    因为 $\boldsymbol{x}+0\boldsymbol{x}=1\boldsymbol{x}+0\boldsymbol{x}=\left( 1+0\right) \boldsymbol{x}=1\boldsymbol{x}=\boldsymbol{x}$，所以 $0\boldsymbol{x}=\boldsymbol{0}$，由 3 得。

5.  $a\boldsymbol{0}=\boldsymbol{0}$。

    由 4，$a\boldsymbol{0}=a\left( 0\boldsymbol{0}\right) =\left( a0\right) \boldsymbol{0}=0\boldsymbol{0}=\boldsymbol{0}$。

6.  $\boldsymbol{x}+\boldsymbol{y}=\boldsymbol{0}\,\Rightarrow \,\boldsymbol{y}=-\boldsymbol{x}$（**逆向量的唯一性**）。

    由 $\boldsymbol{x}+\boldsymbol{y}=\boldsymbol{0}$，得 $\boldsymbol{y}=\boldsymbol{0}+\left( -\boldsymbol{x}\right) =\left( -\boldsymbol{x}\right) +\boldsymbol{0}=-\boldsymbol{x}$，由 1 得。

7.  $(-1)\boldsymbol{x}=-\boldsymbol{x}$。

    因为 $\boldsymbol{x}+\left( -1\right) \boldsymbol{x}=1\boldsymbol{x}+\left( -1\right) \boldsymbol{x} =\left( 1+\left( -1\right) \right) \boldsymbol{x}=0\boldsymbol{x}=\boldsymbol{0}$，所以 $-\boldsymbol{x}=\left( -1\right) \boldsymbol{x}$，由 6 得。

8.  $-\left( -\boldsymbol{x}\right) =\boldsymbol{x}$。

    因为 $\left( -\boldsymbol{x}\right) +\boldsymbol{x}=\boldsymbol{x}+\left( -\boldsymbol{x}\right) =\boldsymbol{0}$，所以 $-\left( -\boldsymbol{x}\right) =\boldsymbol{x}$，由 6 得。

9.  $a\boldsymbol{x}=\boldsymbol{0}\,\Rightarrow \,a=0\ \textrm{or}\ \boldsymbol{x}=\boldsymbol{0}$。

    假设 $a\boldsymbol{x}=\boldsymbol{0}$。如果 $a\ne 0$，则 $\boldsymbol{x}=\dfrac{1}{a}\boldsymbol{0}=\boldsymbol{0}$，由 2 和 5 得。

**练习 2.3** 证明以下命题：

1.  (1) $\overbrace{\boldsymbol{x}+\boldsymbol{x}+\cdots +\boldsymbol{x}}^{n}=n\boldsymbol{x}$（提示：使用公理 (f)、(h) 和数学归纳法）

2.  (2) $ab\not =0\ \Rightarrow \ \displaystyle {\frac{\boldsymbol{x}}{a}+\frac{\boldsymbol{y}}{b}=\frac{b\boldsymbol{x}+a\boldsymbol{y}}{ab}}$，

3.  (3) 如果 $\boldsymbol{x}\not =\boldsymbol{0}$，则 $a\boldsymbol{x}=\boldsymbol{x}\ \Rightarrow \ a=1$，

4.  (4) 如果 $\boldsymbol{x}\not =\boldsymbol{0}$，则 $a\boldsymbol{x}=b\boldsymbol{x}\ \Rightarrow \ a=b$。




*n* 个 `$\mathbb {K}$` 的直积 `$\mathbb {K}^n$` 是一个 `$\mathbb {K}$` 上的线性空间，如下所示。在本书中，我们采用以下记法。当我们将 `$\mathbb {K}^n$` 的一个元素 `$\vec {x}=\left( x_1,x_2,\dots ,x_n\right) $` 视为一个向量时，有时会将其写成列形式
$$
\vec {x}\ =\ \left[ \begin{array}{c} x_1\\ x_2\\ \vdots \\ x_n\\ \end{array} \right]
$$
即将分量垂直排列。为了节省空间，也使用行记法 `$\left( x_1,\ x_2,\ \dots ,\ x_n\right) $`。我们将根据使用场景适当选用它们。向量和由下式确定
$$
\left[ \begin{array}{c} x_1\\ x_2\\ \vdots \\ x_n\\ \end{array} \right] + \left[ \begin{array}{c} y_1\\ y_2\\ \vdots \\ y_n\\ \end{array} \right] \ {\mathop {=}\limits ^\textrm{def}}\ \left[ \begin{array}{c} x_1+y_1\\ x_2+y_2\\ \vdots \\ x_n+y_n\\ \end{array} \right] \!.
$$
在这种情况下，列记法更易于观察。我们通过以下方式确定标量倍数、零向量和逆向量
$$
a\left( x_1,\ x_2,\ \dots ,\ x_n\right) \ {\mathop {=}\limits ^\textrm{def}}\ \left( ax_1,\ ax_2,\ \dots ,\ ax_n\right) \!,
$$
$$
\boldsymbol{0}\ {\mathop {=}\limits ^\textrm{def}}\ \left( 0,\ 0,\ \dots ,\ 0\right)
$$
以及
$$
-\left( x_1,\ x_2,\ \dots ,\ x_n\right) \ {\mathop {=}\limits ^\textrm{def}}\ \left( -x_1,\ -x_2,\ \dots ,\ -x_n\right) ,
$$
这里我们使用行记法以节省空间。

现在，公理 (a) 可以如下验证：
$$
\begin{array}{llll} \left[ \begin{array}{c} x_1\\ x_2\\ \vdots \\ x_n\\ \end{array} \right] + \left[ \begin{array}{c} y_1\\ y_2\\ \vdots \\ y_n\\ \end{array} \right] &{}=&{} \left[ \begin{array}{c} x_1+y_1\\ x_2+y_2\\ \vdots \\ x_n+y_n\\ \end{array} \right] &{}\text {(向量和的定义)} \\ &{}=&{} \left[ \begin{array}{c} y_1+x_1\\ y_2+x_2\\ \vdots \\ y_n+x_n\\ \end{array} \right] &{}\text {(数的性质)} \\ &{}=&{}\left[ \begin{array}{c} y_1\\ y_2\\ \vdots \\ y_n\\ \end{array} \right] + \left[ \begin{array}{c} x_1\\ x_2\\ \vdots \\ x_n\\ \end{array} \right] \!.&{}\text {(向量和的定义)}\\ \end{array}
$$

**练习 2.4**

证明 `$\mathbb {K}^n$` 满足公理 (b)–(h)。

*xy* 坐标平面中的一个点 `$\left( x, y\right) $` 对应于 `$\mathbb {R}²$` 中的一个向量，而 *xyz* 坐标空间中的一个点 `$\left( x, y, z\right) $` 与 `$\mathbb {R}³$` 中的一个向量一一对应（图 2.3，左图和中图）。当 `$n\geqq 4$` 时，我们无法将 `$\mathbb {R}^n$` 的一个元素 `$\left( x_1, x_2, \dots , x_n\right) $` 绘制为一个点或箭头，但我们可以将其表示为从 `$\left\{ 1, \dots , n\right\} $` 到 `$\mathbb {K}$` 的函数图像，其中 *i* 对应于 `$x_i$`（图 2.3，右图）。

![](img/524968_1_En_2_Fig3_HTML.png)

图 2.3

二维、三维和 *n* 维向量（从左至右）

对于一个非空集合 *X*，所有定义在 *X* 上且取值于 `$\mathbb {K}$` 的函数构成的集合 `$\mathbb {K}^X$` 成为一个 `$\mathbb {K}$` 上的线性空间。对于函数 `$f, g\in \mathbb {K}^X$`，向量和定义为
$$
f+g\ :\ x\mapsto f\left( x\right) +g\left( x\right) \!.
$$
对于标量 `$a\in \mathbb {K}$`，标量倍数定义为
$$
f\ :\ x\mapsto af\left( x\right) \!.
$$
常值函数
$$
0\ :\ x\mapsto 0
$$
是零向量，而函数
$$
-f\ :\ x\mapsto -f\left( x\right)
$$
是 *f* 的逆向量。那么，我们可以如下验证公理 (a)。对于任意 `$x\in X$`，
$$
\begin{array}{llll} \left( f+g\right) \left( x\right) &{}=&{}f\left( x\right) +g\left( x\right) &{}\text {(向量和的定义)}\\[6pt] &{}=&{}g\left( x\right) +f\left( x\right) &{}\text {(数的性质)}\\[6pt] &{}=&{}\left( g+f\right) \left( x\right) \!.&{}\text {(向量和的定义)}\\ \end{array}
$$

**练习 2.5**

验证 `$\mathbb {K}^X$` 满足公理 (b)–(h)。

考虑两个函数 `$f, g\in \mathbb {R}^{\left[ -\pi , \pi \right] }$`，定义如下
$$
f\left( x\right) \ {\mathop {=}\limits ^\textrm{def}}\ x²-1,\qquad g\left( x\right) \ {\mathop {=}\limits ^\textrm{def}}\ 2\sin 2x.
$$
通过使用 Matplotlib 绘制图像，让我们看看它们的向量和、标量倍数和逆向量的形式（图 2.4）。

**程序：** `func.py`

![](img/524968_1_En_2_Figc_HTML.png)

**第 4–6 行：** 定义函数 `$\textrm{zero}: x\mapsto 0x$`、`$f: x \mapsto x²-1$` 和 `$g: x \mapsto 2\sin 2x$`。^(²⁶)

**第 7 行：** 创建一个用于绘图的图形，尺寸为 `figsize=(20, 5)`。

**第 8 行：** `x` 是一个包含 101 个点的数组，这些点将区间 `$\left[ -\pi , \pi \right] $` 等分。



**第 9–11 行：** 绘制函数 `zero`、`f`、`g` 和 `f+g` 的图像。第 9 行 `add_subplot` 的第一个参数指定了将图形划分为 `m×n` 个单元格时，绘制图像的单元格矩阵。3 位数字 `mni` 表示 `m×n` 个单元格中的第 `i` 个单元格。这里的数字 131 表示图像绘制在 `1×3` 个单元格的第一个单元格中（图 2.4，左）。循环变量 `y` 遍历 `zero(x)`、`f(x)`、`g(x)` 和 `f(x) + g(x)`，它们分别是通过对 `x` 中的每个元素同时应用函数 `zero`、`f`、`g` 和 `f+g` 所得到的数组。

**第 12–14 行：** 在第二个单元格（图 2.4，中）绘制函数 `zero`、`f`、`-f` 和 `f/2` 的图像。

**第 15–17 行：** 在第三个单元格（图 2.4，右）绘制函数 `zero`、`g`、`-g` 和 `3*g` 的图像。

![图 2.4](img/524968_1_En_2_Fig4_HTML.png)

图 2.4

`ℝ[-π, π]` 中的向量和、标量倍数、零向量和逆向量。

所有定义在 `[0, 2π]` 上、取值于 `ℂ` 的函数集合 `ℂ[0, 2π]` 是一个复线性空间。令 `f_n ∈ ℂ[0, 2π]`（`n=0, ±1, ±2, …`）为将 `t` 映射到 `e^{int}` 的函数。回顾由欧拉公式（见 1.2 节）给出的 `Re f_n(t) = cos nt` 和 `Im f_n(t) = sin nt`。我们将 `f_n` 绘制为函数 `t ↦ (t, Re f_n(t), Im f_n(t))`，其中 `t ∈ [0, 2π]`，取值于三维空间。

**程序：** `cfunc.py`

![图 2.5](img/524968_1_En_2_Figd_HTML.png)

**第 4 行：** 定义复函数 `f_n: t ↦ e^{int}`。

**第 5 行：** `t` 是将区间 `[0, 2π]` 等分为 1001 个点的数组。

**第 7 行：** `figsize=(7, 7)` 指定要显示的图形大小。

**第 8 行：** 参数 `111` 表示只设置一个单元格用于显示。`projection='3d'` 表示三维坐标系投影到该单元格上。

**第 9–12 行：** 绘制 `n=-2, -1, 0, 1, 2` 时 `t ↦ f_n(t)` 的图像。它们实际上是描绘这 1001 个点的折线。每个垂直于 `t` 轴（`0 ≤ t ≤ 2π`）的平面被视为复平面（图 2.5）。

![图 2.5](img/524968_1_En_2_Fig5_HTML.png)

图 2.5

`ℂ[0, 2π]` 中的向量。

**练习 2.6**

使用上述程序，观察不同 `n` 值下函数图像的形状。特别地，选择 `n` 在 500 左右和 1000 左右。

## 2.2 子空间

令 `V` 为 `𝕂` 上的线性空间。`V` 的子集 `W` 是 `V` 的一个**子空间**，如果 `W` 本身在 `V` 中定义的向量和、标量倍数、零向量和逆向量下，是 `𝕂` 上的线性空间，即：

1.  S1.

    对于任意 `x, y ∈ W`，有 `x + y ∈ W`（**对向量加法封闭**），

2.  S2.

    对于任意 `a ∈ 𝕂` 和 `x ∈ W`，有 `ax ∈ W`（**对标量乘法封闭**），

3.  S3.

    `0 ∈ W`（`W` **包含零向量**），

4.  S4.

    对于任意 `x ∈ W`，有 `-x ∈ W`（**对向量取逆封闭**）。

因为线性空间的公理 (a)–(h) 在 `V` 中已经满足，所以没有必要再确认它们在 `W` 中是否满足。如果 `W` 非空，通过在 S2 中令 `a = 0` 并选择任意 `x ∈ W`，条件 S3 可由 S2 推出。条件 S4 也可由 S2 推出，只需令 `a = -1`。根据上述观察和下面的练习 2.7，当 `W ≠ ∅` 时，条件 S1–S4 可以合并为一个条件（下面的 S5）。

1.  S5.

    对于任意 `a, b ∈ 𝕂` 和任意 `x, y ∈ W`，有 `ax + by ∈ W`。



练习 2.7

证明 `S1` 和 `S2` 等价于 `S5`。此外，使用数学归纳法证明子空间 `W` 满足
$$ a_1\boldsymbol{x}_1+a_2\boldsymbol{x}_2+\cdots +a_n\boldsymbol{x}_n\ \in \ W $$
对于任意 $$a_1,a_2,\dots ,a_n\in \mathbb {K}$$ 和 $$\boldsymbol{x}_1,\boldsymbol{x}_2,\dots ,\boldsymbol{x}_n\in W$$。

显然，`V` 本身是 `V` 的一个子空间。另一方面，单元素集 $$\left\{ \boldsymbol{0}\right\}$$ 也是一个子空间。事实上，$$\boldsymbol{0}+\boldsymbol{0}=\boldsymbol{0}$$ 且对于所有 $$a\in \mathbb {K}$$ 有 $$a\boldsymbol{0}=\boldsymbol{0}$$，因此它对向量加法和标量乘法封闭。这两个子空间被称为 `V` 的*平凡子空间*。

练习 2.8

证明 $$\left\{ (x,0)\bigm |x \in \mathbb {K}\right\}$$ 和 $$\left\{ (x,x)\bigm |x\in \mathbb {K}\right\}$$ 是 $$\mathbb {K}²$$ 的子空间。

平面的非平凡子空间是通过原点的直线，而三维空间的非平凡子空间是通过原点的直线或平面。

练习 2.9

从几何角度解释为什么平面和空间的子空间如上所述。

设 `W1` 和 `W2` 是 `V` 的子空间。那么，交集 `W1 ∩ W2` 是 `V` 的一个子空间。事实上，$$\boldsymbol{0}\in W_1\cap W_2$$，因为 $$\boldsymbol{0}\in W_1$$ 且 $$\boldsymbol{0}\in W_2$$。此外，对于任意 $$a, b\in \mathbb {K}$$ 和 $$\boldsymbol{x},\boldsymbol{y}\in W_1\cap W_2$$，我们看到 $$a\boldsymbol{x}+b\boldsymbol{y}\in W_1$$，因为 $$\boldsymbol{x},\boldsymbol{y}\in W_1$$ 且 `W1` 是一个子空间。类似地，$$a\boldsymbol{x}+b\boldsymbol{y}\in W_2$$，因此，$$a\boldsymbol{x}+b\boldsymbol{y}\in W_1\cap W_2$$。这样，练习 2.7 中的 `S5` 得到满足，所以 `W1 ∩ W2` 是一个子空间。

接下来，设 $$\left\{ W_i\bigm |i\in I\right\}$$ 是 `V` 的子空间的一个非空族^(²⁹)。我们定义交集
$$ \bigcap _{i \in I}W_i\ {\mathop {=}\limits ^\textrm{def}}\ \left\{ \boldsymbol{x}\bigm |\boldsymbol{x}\in W_i\text { for all }i\in I\right\} \!. $$
特别地，当 $$I=\left\{ 1, 2, \dots , n\right\}$$ 时，我们可以写成
$$ \bigcap _{i\in I}W_i\ =\ W_1\cap W_2\cap \cdots \cap W_n. $$
我们声称 $$\displaystyle {\bigcap _{i\in I}W_i}$$ 是 `V` 的一个子空间。

练习 2.10

证明 $$\displaystyle {\bigcap _{i\in I}W_i}$$ 是 `V` 的一个子空间。

设 `S` 是 `V` 的一个子集，并设 $$\left\{ W_i\bigm |i\in I\right\}$$ 是所有包含 `S` 的 `V` 的子空间的族。那么，$$W_0=\displaystyle {\bigcap _{i\in I}W_i}$$ 是 `V` 的一个包含 `S` 的子空间。因为 `W0` 包含在每个 $$i \in I$$ 的 `Wi` 中，所以它是包含 `S` 的最小子空间。因此，我们看到对于 `V` 的任何子集 `S`，都存在一个包含 `S` 的最小子空间（关于集合的包含关系）。

练习 2.11

证明对于 `V` 的一个子空间 `W`，其补集 $$W^\complement$$ 永远不可能是 `V` 的一个子空间。此外，对于 `V` 的子空间 `W1` 和 `W2`，`W1 ∪ W2` 或 `W1 \ W2` 会成为子空间吗？

## 2.3 线性映射

设 `V` 和 `W` 是 $$\mathbb {K}$$ 上的线性空间。一个映射 $$\boldsymbol{f}:V\rightarrow W$$ 被称为*线性映射*^(³⁰)，如果它将 `V` 的由向量加法、标量乘法、零向量和逆向量构成的结构^(³¹) 反映到 `W` 上，即它满足

1.  M1.

    对于任意 $$\boldsymbol{x},\boldsymbol{y}\in V$$，$$\boldsymbol{f}\left( \boldsymbol{x}+\boldsymbol{y}\right) =\boldsymbol{f}\left( \boldsymbol{x}\right) +\boldsymbol{f}\left( \boldsymbol{y}\right)$$（**保持向量加法**），

2.  M2.

    对于任意 $$a\in \mathbb {K}$$ 和 $$\boldsymbol{x}\in V$$，$$\boldsymbol{f}\left( a\boldsymbol{x}\right) =a\boldsymbol{f}\left( \boldsymbol{x}\right)$$（**保持标量乘法**），

3.  M3.

    $$\boldsymbol{f}\left( \boldsymbol{0}_V\right) =\boldsymbol{0}_W$$（**保持零向量**），

4.  M4.

    对于任意 $$\boldsymbol{x}\in V$$，$$\boldsymbol{f}\left( -\boldsymbol{x}\right) =-\boldsymbol{f}\left( \boldsymbol{x}\right)$$（**保持逆向量**）。

这里，$$\boldsymbol{0}_V$$ 和 $$\boldsymbol{0}_W$$ 分别表示 `V` 和 `W` 中的零向量。



图 2.6 图示了线性映射 `f` 对向量和的保持。条件 M3 可通过在 M2 中令 `a=0` 得出，条件 M4 可通过在 M2 中令 `a=-1` 得出。条件 M1–M4 可合并为以下条件：

1.  M5.

    对于任意 `a, b ∈ K` 和 `x, y ∈ V`，有 `f(ax + by) = af(x) + bf(y)`。

**练习 2.12**
证明 M1 和 M2 等价于 M5。此外，使用数学归纳法，证明线性映射 `f` 满足
`f(a₁x₁ + a₂x₂ + ⋯ + aₙxₙ) = a₁f(x₁) + a₂f(x₂) + ⋯ + aₙf(xₙ)`
对于任意 `a₁, a₂, …, aₙ ∈ K` 和 `x₁, x₂, …, xₙ ∈ V`。

![](img/524968_1_En_2_Fig6_HTML.png)

**图 2.6**
向量和的保持

对于两个线性映射 `f, g: V → W`，映射 `f + g: x ↦ f(x) + g(x)` 称为*线性映射的和*。对于 `a ∈ K` 和线性映射 `f: V → W`，映射 `af: x ↦ af(x)` 称为线性映射的*标量倍*。

接下来，令 `U` 为 `K` 上的另一个线性空间。对于线性映射 `f: V → W` 和 `g: U → V`，复合映射 `f ∘ g: x ↦ f(g(x))` 称为线性映射的*复合*。

线性映射的和、标量倍和复合都是线性映射。我们可以如下验证线性映射的和是线性映射：
```
(f + g)(ax + by) = f(ax + by) + g(ax + by)  (映射和的定义)
                 = af(x) + bf(y) + ag(x) + bg(y)  (f 和 g 的线性性)
                 = a(f(x) + g(x)) + b(f(y) + g(y))  (线性空间的公理)
                 = a(f + g)(x) + b(f + g)(y)  (映射和的定义)
```
对于 `a, b ∈ K` 和 `x, y ∈ V`。

**练习 2.13**
证明线性映射的标量倍和线性映射的复合是线性映射。

从 `V` 到 `W` 的所有线性映射的集合 `L(V, W)` 构成一个线性空间。事实上，和与标量倍已在上面定义。将每个元素 `x ∈ V` 映射到 `W` 的零向量 `0` 的零映射是 `L(V, W)` 中的零向量。对于 `f ∈ L(V, W)`，`-f` 是其逆向量。

**练习 2.14**
证明 `L(V, W)` 满足线性空间的公理 (a)–(h)。



若线性映射 $\boldsymbol{f}:V\rightarrow W$ 是双射，则称其为*线性同构*。线性同构 $\boldsymbol{f}$ 的逆映射 $\boldsymbol{f}^{-1}:W\rightarrow V$ 也是一个线性同构。$\boldsymbol{f}^{-1}$ 的线性性证明如下。假设对于 $\boldsymbol{x}, \boldsymbol{v} \in V$，有 $\boldsymbol{y} = \boldsymbol{f}\left( \boldsymbol{x}\right)$ 和 $\boldsymbol{w} = \boldsymbol{f}\left( \boldsymbol{v}\right)$，则
$$
\begin{array}{llll}
\boldsymbol{f}^{-1}\left( a\boldsymbol{y}+b\boldsymbol{w}\right) &{}=&{}\boldsymbol{f}^{-1}\bigl (a\boldsymbol{f}\left( \boldsymbol{x}\right) +b\boldsymbol{f}\left( \boldsymbol{v}\right) \bigr )&{}\text {(假设)}\\[6pt]
&{}=&{}\boldsymbol{f}^{-1}\bigl (\boldsymbol{f}\left( a\boldsymbol{x}+b\boldsymbol{v}\right) \bigr )&{}\text {（}\boldsymbol{f}\text{ 的线性性）}\\[6pt]
&{}=&{}a\boldsymbol{x}+b\boldsymbol{v}&{}\text {（}\boldsymbol{f}^{-1}\text{ 是 }\boldsymbol{f}\text{ 的逆映射）}\\[6pt]
&{}=&{}a\boldsymbol{f}^{-1}\bigl (\boldsymbol{f}\left( \boldsymbol{x}\right) \bigr )+b\boldsymbol{f}^{-1}\bigl (\boldsymbol{f}\left( \boldsymbol{v}\right) \bigr )&{}\text {（}\boldsymbol{f}^{-1}\text{ 是 }\boldsymbol{f}\text{ 的逆映射）}\\[6pt]
&{}=&{}a\boldsymbol{f}^{-1}\left( \boldsymbol{y}\right) +b\boldsymbol{f}^{-1}\left( \boldsymbol{w}\right) \!.&{}\text {(假设)}
\end{array}
$$
线性映射 $\boldsymbol{f}: V\rightarrow W$ 的值域，记作 $\textrm{range}\left( \boldsymbol{f}\right)$，是 $W$ 的一个子空间。事实上，$\textrm{range}\left( \boldsymbol{f}\right)$ 是 $W$ 的一个非空子集，因为 $\boldsymbol{f}\left( \boldsymbol{0}_V\right) =\boldsymbol{0}_W\in \textrm{range}\left( \boldsymbol{f}\right)$。对于任意 $a, b\in \mathbb {K}$ 和 $\boldsymbol{y}_1, \boldsymbol{y}_2\in \textrm{range}\left( \boldsymbol{f}\right)$，存在 $\boldsymbol{x}_1, \boldsymbol{x}_2\in V$ 使得 $\boldsymbol{y}_1=\boldsymbol{f}\left( \boldsymbol{x}_1\right) \!,\ \boldsymbol{y}_2=\boldsymbol{f}\left( \boldsymbol{x}_2\right)$，并且我们有
$$
a\boldsymbol{y}_1+b\boldsymbol{y}_2\ =\ a\boldsymbol{f}\left( \boldsymbol{x}_1\right) +b\boldsymbol{f}\left( \boldsymbol{x}_2\right) \ =\ \boldsymbol{f}\left( a\boldsymbol{x}_1+b\boldsymbol{x}_2\right) \!.
$$
因此，$a\boldsymbol{y}_1+b\boldsymbol{y}_2\in \textrm{range}\left( \boldsymbol{f}\right)$。

![images/524968_1_En_2_Chapter/524968_1_En_2_Fig7_HTML.png](img/524968_1_En_2_Fig7_HTML.png)

图 2.7 核与值域

另一方面，我们定义
$$
\textrm{kernel}\left( \boldsymbol{f}\right) \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ \boldsymbol{x}\bigm |\boldsymbol{f}\left( \boldsymbol{x}\right) =\boldsymbol{0}_W\right\} \!.
$$
这是 $\left\{ \boldsymbol{0}_W\right\}$ 在 $\boldsymbol{f}$ 下的原像，称为 $\boldsymbol{f}$ 的*核*（图 2.7）。同样，$\textrm{kernel}\left( \boldsymbol{f}\right)$ 是 $V$ 的一个子空间。这可以如下看出。首先，$\textrm{kernel}\left( \boldsymbol{f}\right)$ 是 $V$ 的一个非空子集，包含 $\boldsymbol{0}_V$，因为 $f\left( \boldsymbol{0}_V\right) =\boldsymbol{0}_W$。其次，对于任意 $a, b\in \mathbb {K}$ 和 $\boldsymbol{x}_1, \boldsymbol{x}_2\in \textrm{kernel}\left( \boldsymbol{f}\right)$，由于 $\boldsymbol{f}\left( \boldsymbol{x}_1\right) =\boldsymbol{f}\left( \boldsymbol{x}_2\right) =\boldsymbol{0}_W$，我们有
$$
\boldsymbol{f}\left( a\boldsymbol{x}_1+b\boldsymbol{x}_2\right) \ =\ a\boldsymbol{f}\left( \boldsymbol{x}_1\right) +b\boldsymbol{f}\left( \boldsymbol{x}_2\right) \ =\ a\boldsymbol{0}_W+b\boldsymbol{0}_W\ =\ \boldsymbol{0}_W.
$$
由此可得 $a\boldsymbol{x}_1+b\boldsymbol{x}_2\in \textrm{kernel}\left( \boldsymbol{f}\right)$。

关于线性映射 $\boldsymbol{f}:V\rightarrow W$ 的值域和核，以下等价关系成立：

1.  $\boldsymbol{f}\text{ 是满射}\ \Leftrightarrow \ \textrm{range}\left( \boldsymbol{f}\right) =W$。
2.  $\boldsymbol{f}\text{ 是单射}\ \Leftrightarrow \ \textrm{kernel}\left( \boldsymbol{f}\right) =\left\{ \boldsymbol{0}_V\right\}$。



1 中的等价性无非是满射的定义。我们来证明 2。首先，假设`$\boldsymbol{f}$`是单射。如果`$\boldsymbol{x}\in \textrm{kernel}\left( \boldsymbol{f}\right) $`，那么`$\boldsymbol{f}\left( \boldsymbol{x}\right) =\boldsymbol{0}_W$`。因为`$\boldsymbol{f}\left( \boldsymbol{0}_V\right) =\boldsymbol{0}_W$`，我们看到`$\boldsymbol{f}\left( \boldsymbol{x}\right) =\boldsymbol{f}\left( \boldsymbol{0}_V\right) $`，因此由`$\boldsymbol{f}$`的单射性可得`$\boldsymbol{x}=\boldsymbol{0}_V$`。反之，假设`$\textrm{kernel}\left( \boldsymbol{f}\right) =\left\{ \boldsymbol{0}_V\right\} $`。那么，对于满足`$\boldsymbol{f}\left( \boldsymbol{x}\right) =\boldsymbol{f}\left( \boldsymbol{y}\right) $`的`$\boldsymbol{x},\boldsymbol{y}\in V$`，我们有
`$$ \boldsymbol{f}\left( \boldsymbol{x}-\boldsymbol{y}\right) \,=\,\boldsymbol{f}\left( \boldsymbol{x}\right) -\boldsymbol{f}\left( \boldsymbol{y}\right) \,=\,\boldsymbol{0}_W. $$`
根据假设`$\boldsymbol{x}-\boldsymbol{y}=\boldsymbol{0}_V$`，即`$\boldsymbol{x}=\boldsymbol{y}$`。

如果存在一个线性同构`$\boldsymbol{f}: V \rightarrow W$`，则称两个线性空间*V*和*W*是*同构的*，并记为`$V \cong W$`。同构的空间被认为具有相同的线性结构，我们有时将它们等同起来。如果`$\boldsymbol{f}$`是单射，则`$\boldsymbol{f}$`诱导出从*V*到`$\textrm{range}\left( \boldsymbol{f}\right) $`的一个同构。在这种情况下，我们称`$\boldsymbol{f}$`是*V*到*W*的一个*嵌入*，并有时将*V*视为*W*的一个子空间。

**习题 2.15**
对于给定的常数`$a,b,c,d\in \mathbb {R}$`，定义映射`$\boldsymbol{f}:\mathbb {R}²\rightarrow \mathbb {R}²$`，它将`$\left( x, y\right) \in \mathbb {R}²$`映射到`$\left( u, v\right) \in \mathbb {R}²$`，其中(*u*, *v*)由下式确定：
`$$ \left\{ \begin{array}{ccl} u&{}=&{}ax+by\\ v&{}=&{}cx+dy.\\ \end{array} \right. $$`
证明`$\boldsymbol{f}$`是一个线性映射。特别地，在`$\left( a,b,c,d\right) =\left( 1,2,2,3\right) $`和`$\left( a,b,c,d\right) =\left( 1,2,2,4\right) $`这两种情况下，分别确定`$\boldsymbol{f}$`的核与值域。

**习题 2.16**
考虑所有常数函数、线性函数和二次函数的集合`$V=\left\{ ax²+bx+c\bigm |a,b,c\in \mathbb {R}\right\} $`。

1.  (1) 证明*V*是`$\mathbb {R}$`上的一个线性空间。
2.  (2) 证明`$W=\left\{ ax+b\bigm |a,b\in \mathbb {R}\right\} $`是*V*的一个子空间。
3.  (3) 对于函数`$f\in V$`，`$D\left( f\right) $`表示*f*的导数`$f'$`。例如，`$D\left( 1\right) =0,\,D\left( x\right) =1, \,D\left( x²\right) =2x$`。证明`$D:V\rightarrow V$`是一个线性映射。
4.  (4) 确定`$\textrm{range}\left( D\right) $`和`$\textrm{kernel}\left( D\right) $`。

## 2.4 应用：可视化声音

声音是空气的振动。它们被视为以气压为值的关于时间的函数。

*   向量加法意味着同时发出两种声音。
*   标量乘法意味着调高或调低音量。
*   零向量是静音。
*   逆向量是反转相位。不幸的是，我们听不出区别，但通过将一个声音与其逆向量对应的声音相加，我们必然会得到静音。(³²)

为了用 Python 处理声音，我们使用外部库 SciPy，它提供了数据科学工具，如信号处理和统计处理。声音数据有多种文件格式，这里我们使用 WAV 格式。我们可以在网络等地方找到 WAV 格式录制的声音文件。(³³) 文件扩展名为`wav`。几秒钟的文件适合本实验。在下面的程序中，请将`sample.wav`替换为你获取的文件名。

**程序：** `sound2.py`

**第 1 行：** 导入 SciPy 以处理 WAV 格式文件。

**第 5 行：** 读取`sample.wav`，(³⁴) 其中`rate`是每秒的采样数，`Data`是声音数据本身。

**第 6-10 行：** 检查`rate`和`Data`的形式（`Data.shape`）。如果显示为
```
(22050, 32768)
```
则声音是以 22050 Hz（赫兹）的采样率录制的，即声音是以 1 秒除以 22050 的时间间隔进行采样的。`Data`是一个包含 32768 个声音样本（单声道）的一维数组。录制时间为 32768/22025，大约 1.5 秒。每个声音样本的音高被记录为一个 16 位整数值。因此，它被量化为`$-32769$`到 32768 之间的整数值。如果显示为
```
(44100, 41472, 2)
```
则声音是以 44100 Hz 的采样率录制的。`Data`是一个包含 41472 对左右声道声音样本（立体声）的二维数组。录制时间为 41472/44100，大约 0.9 秒。

**第 11 行：** `x`是从 0 到`t`（不包括`t`）的时间序列，间隔为`dt`秒。使用`np.linspace(0, t, n, endpoint=False)`可以得到相同的序列。



**第 12 行：** `y` 是由介于 `$$-32769$$` 和 32768 之间的整数表示的声压级数组，这些整数被转换为 `$$-1, 1)$$` 范围内的实数。

**第 14–22 行：** 对单声道和立体声执行的过程是不同的。如果 `if` 语句未执行且 `elif` 后的条件子句满足，则执行 `elif` 语句块。

波形示例如图 [2.8 所示。通过更改 `xlim`（单声道）或 `set_xlim`（立体声），我们可以通过部分放大时间轴来查看波形。
![](img/524968_1_En_2_Fig8_HTML.png)

图 2.8

声音的波形（左：单声道，右：立体声）

下一个程序人工创建代表音符 do (C)、mi (E) 和 sol (G) 的正弦波，将它们相加形成一个 C 和弦，然后将其保存为 2 秒的 wav 文件。图 2.9 显示了从 1 秒到 1.01 秒的这些波形。

**程序：** `chord.py`
![](img/524968_1_En_2_Figh_HTML.png)

**第 5 行：** `xmax` 是声音的长度（以秒为单位），`rate` 是采样频率。

**第 6 行：** `x` 是一个等差数列的数组，该数列的首项为 0，公差为采样周期，包含所有小于 `xmax` 的元素。

**第 8–10 行：** 创建五个声源，分别位于参考声音频率（由 `hz` 给出）的上下两个八度。每个声源乘以 0.9，以使振幅小于 1。返回值是一个数组列表，代表参考声源以及高一个八度、高两个八度、低两个八度和低一个八度的声源。我们以这种方式排序数据，以便可以通过负索引引用低于参考音的声音。

**第 12–18 行：** 创建从 A (la) 到 G (sol) 的声源。例如，从 `A[0]` 到 `G[0]`、从 `A[1]` 到 `G[1]` 和从 `A[-1]` 到 `G[-1]` 分别是参考音阶、高一个八度的音阶和低一个八度的音阶。

**第 19 行：** 制作和弦。总和除以 3，以使绝对值不超过 1。

**第 20 行：** 将介于 `$$-1$$` 和小于 1 之间的实数值转换为介于 `$$-32769$$` 和 32768 之间的整数值（16 位整数）。此过程称为量化。

**第 21 行：** 生成的和弦保存为 wav 文件。

**第 22–24 行：** 从 1 秒开始，绘制和弦及其组成声音的波形图，持续 0.01 秒（图 2.9）。
![](img/524968_1_En_2_Fig9_HTML.png)

图 2.9

do-mi-sol 和弦的一部分

脚注 1234567891011121314© 作者，根据 Springer Nature Singapore Pte Ltd. 2023 的独家许可。M. Tsukada 等。《Python 线性代数》Springer 数学与技术本科生教材[`doi.org/10.1007/978-981-99-2951-1_3`](https://doi.org/10.1007/978-981-99-2951-1_3)

# 3. 基与维数

Makoto Tsukada^(1  ), Yuji Kobayashi^(2  ), Hiroshi Kaneko^(2  ), Sin-Ei Takahasi^(2  ), Kiyoshi Shirayanagi^(3  ) and Masato Noguchi^(3  )(1)东邦大学信息科学系，日本千叶县船桥市(2)数学与游戏实验室，日本千叶县船桥市(3)东邦大学信息科学系，日本千叶县船桥市 Makoto Tsukada（通讯作者）Email: tsukada@is.sci.toho-u.ac.jpYuji KobayashiEmail: kobayasi@is.sci.toho-u.ac.jpHiroshi KanekoEmail: kaneko@is.sci.toho-u.ac.jpSin-Ei TakahasiEmail: sin_ei1@yahoo.co.jpKiyoshi ShirayanagiEmail: kiyoshi.shirayanagi@is.sci.toho-u.ac.jpMasato NoguchiEmail: masato.noguchi@is.sci.toho-u.ac.jp

在本章中，我们将学习“子空间生成”和“线性无关”的概念，它们在线性代数中起着至关重要的作用。这些概念引出了“基”和“维数”的概念，并且它们被证明是分析线性空间的有用工具。一些关于它们的重要定理将会出现。线性无关的概念非常重要，鼓励读者理解其含义，以便进入下一步。

我们在本章学习的所有内容都与线性方程有关。使用 Python，我们可以数值求解方程，也可以符号求解方程（将分数和字母视为符号）。前者适用于应用，后者适用于数学思维。本章将演示 Python 在这两方面的实际应用。

## 3.1 有限维线性空间



设 *V* 是域 $\mathbb {K}$ 上的线性空间，$\boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n$ 是 *V* 中的元素。对于 $x_1, x_2, \dots , x_n\in \mathbb {K}$，表达式 $x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n$ 称为 $\boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n$ 的一个*线性组合*。设 *W* 是 $\boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n$ 的所有线性组合构成的集合，则 *W* 成为包含 $A = \left\{ \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n\right\}$ 的 *V* 的最小子空间。^(³⁵) 这一事实可证明如下。首先，由于每个 $\boldsymbol{a}_i$ 都可以表示为 $\boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n$ 的线性组合，即 $\boldsymbol{a}_i\ =\ 0\boldsymbol{a}_1+\cdots +1\boldsymbol{a}_i+\cdots +0\boldsymbol{a}_n$，因此 *W* 包含 *A*。接下来，我们将通过验证练习 2.​7 中的条件 S5 来证明 *W* 是一个子空间。如上所见，*W* 非空。对于任意 $\alpha , \beta \in \mathbb {K}$ 以及 *W* 中的任意两个元素 $x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n$ 和 $y_1\boldsymbol{a}_1+y_2\boldsymbol{a}_2+\cdots +y_n\boldsymbol{a}_n$，我们有
$$
\begin{aligned}
&\alpha \left( x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n\right) +\beta \left( y_1\boldsymbol{a}_1+y_2\boldsymbol{a}_2+\cdots +y_n\boldsymbol{a}_n\right) \\
=&\left( \alpha x_1+\beta y_1\right) \boldsymbol{a}_1+\left( \alpha x_2+\beta y_2\right) \boldsymbol{a}_2+\cdots +\left( \alpha x_n+\beta y_n\right) \boldsymbol{a}_n\ \, \in \ \,W.
\end{aligned}
$$
因此，*W* 是 *V* 的一个子空间。此外，设 $W'$ 是包含 *A* 的 *V* 的任意子空间。由于 $W'$ 是子空间，对于任意 $x_1, x_2, \dots , x_n\in \mathbb {K}$，$x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n$ 属于 $W'$，因此 $W\subseteq W'$。由此可知，*W* 在集合的包含关系下是最小的。

我们称这个 *W* 为由 *A* *生成*（或*张成*）的子空间，并记作 $\left\langle A \right\rangle \ =\ \left\langle \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n\right\rangle\!$。作为一个极端情况，我们认为平凡子空间 $\{\boldsymbol{0}\}$ 是由空集 $\{\}$ 生成的 *V* 的子空间，因为 $\{\boldsymbol{0}\}$ 是包含 $\{\}$ 的 *V* 的最小子空间。

如果 *V* 由有限个向量生成，则称其为*有限维线性空间*。本书中讨论的许多线性空间都是有限维的。找到一个生成有限维线性空间 *V* 的集合 $\left\{ \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n\right\}$ 很重要，而找到一个尽可能小的集合则更为重要。如果找到了最小的数 *n*（称为 *V* 的维数），那么 *V* 上所有与线性代数相关的计算都可以转化为 *n* 维坐标空间 $\mathbb {K}^n$ 中的问题，正如我们将在本章及后续章节中看到的。

为了观察由两个向量生成的子空间，我们随机生成这两个向量的 1000 个线性组合。

**程序：** `lincombi.py` ![](img/524968_1_En_3_Figa_HTML.png)

**第 2 行：** 要生成服从正态分布的随机数，请使用 NumPy 中名为 `random` 的模块中的 `normal` 函数，该模块定义了各种随机数。

**第 4–7 行：** `normal(0, 1, 3)` 生成一个包含三个独立随机数的数组，这些随机数服从标准正态分布（均值为 0，标准差为 1）。`vec` 需要三个参数，如果 `p` 是长度为 3 的列表（或元组、数组），并且我们以 `vec(*p)` 的方式调用它，则 `p` 的三个元素会被解包并作为三个参数传递给 `vec`。通过这种方式，随机生成三维空间中的向量 `x` 和 `y`，并将其绘制为箭头。

**第 8 行：** 生成 1000 对服从二维标准正态分布的 `(a, b)`，然后进行线性组合 `a * x + b * y`。`normal(0, 1, (1000, 2))` 是一个表示形状为 `(1000, 2)` 的矩阵的数组，将其视为长度为 1000 的数组的嵌套数组（每个数组长度为 2），使用与集合相同的*列表推导式*来生成线性组合的列表。

**第 9 行：** 将 *W* 中的向量绘制为点（图 3.1）。通过鼠标改变视角，我们可以看到所有 1000 个点都在某个平面上，向量 `x` 和 `y` 也在该平面上。

![](img/524968_1_En_3_Fig1_HTML.png)

图 3.1

三维空间中两个向量的线性组合



考虑二维坐标平面 $\mathbb {R}²$ 及其中的一个向量 $\vec {p}=\left( 1, 2\right)$。$\vec {p}$ 乘以标量 $a \in \mathbb {R}$ 得到的倍数 $a\vec {p}=\left( a, 2a\right)$ 都位于直线 $l: y=2x$ 上。因此，由 $\vec {p}$ 生成的子空间 $\left\langle \vec {p}\,\right\rangle$ 就是这条直线 `l`。取另一个不在 `l` 上的向量 $\vec {q}=\left( 2, 3\right)$。如果将 $\left( x, y\right) \in \mathbb {R}²$ 写成 $\vec {p}$ 和 $\vec {q}$ 的线性组合，即
$$ \left[ \begin{array}{cccc}x\\ y\end{array}\right] \ =\ a\left[ \begin{array}{cccc}1\\ 2\end{array}\right] +b\left[ \begin{array}{cccc}2\\ 3\end{array}\right] \!, $$
那么我们得到一个（联立）方程组
$$ \left\{ \begin{array}{rrrrr} x&{}=&{}a&{}+&{}2\,b\phantom {.}\\ y&{}=&{}2\,a&{}+&{}3\,b.\\ \end{array} \right. $$
求解 `a` 和 `b`，我们得到
$$ \left\{ \begin{array}{rrrrr} a&{}=&{}-3\,x&{}+&{}2\,y\phantom {.}\\ b&{}=&{}2\,x&{}-&{}y.\\ \end{array} \right. $$
因此，任何 $\left( x, y\right) \in \mathbb {R}²$ 都可以通过这种方式确定 `a` 和 `b`，从而写成 $\vec {p}$ 和 $\vec {q}$ 的线性组合，于是由 $\vec {p}$ 和 $\vec {q}$ 生成的子空间 $\left\langle \vec {p},\, \vec {q}\,\right\rangle$ 就是整个 $\mathbb {R}²$。让我们用 SymPy 来解这个方程。

**程序：** `eqn1.py`
![](img/524968_1_En_3_Figb_HTML.png)

**第 2 行：** 导入用于常数和未知数的符号。



**第 4 行：** 将方程转化为 ![$$ \cdots =0$$](img/524968_1_En_3_Chapter_TeX_IEq45.png) 的形式，并将其左侧表达式列表作为第一个参数传递给函数 `solve`。第二个参数列表指定了未知数。

![](img/524968_1_En_3_Figc_HTML.png)

解 `ans` 是一个以未知数为键的字典。我们可以通过键来引用它，如下所示。

![](img/524968_1_En_3_Figd_HTML.png)

让我们考虑三维坐标空间 ![$$\mathbb {R}³$$](img/524968_1_En_3_Chapter_TeX_IEq46.png) 以及其中的一个向量 ![$$\vec {p}=\left( 1, 2, 3\right) $$](img/524968_1_En_3_Chapter_TeX_IEq47.png)。对于 ![$$a \in \mathbb {R}$$](img/524968_1_En_3_Chapter_TeX_IEq50.png)，向量 ![$$\vec {p}$$](img/524968_1_En_3_Chapter_TeX_IEq49.png) 的标量倍数 ![$$a\vec {p}=\left( a, 2a, 3a\right) $$](img/524968_1_En_3_Chapter_TeX_IEq48.png) 都位于通过原点和 ![$$\vec {p}$$](img/524968_1_En_3_Chapter_TeX_IEq51.png) 的直线 *l* 上，因此 ![$$\left\langle \vec {p}\,\right\rangle $$](img/524968_1_En_3_Chapter_TeX_IEq52.png) 就是这条直线 *l*。取另一个不在 *l* 上的向量 ![$$\vec {q}=\left( 2, 3, 4\right) $$](img/524968_1_En_3_Chapter_TeX_IEq53.png)。如果 ![$$\left( x, y, z\right) \in \mathbb {R}³$$](img/524968_1_En_3_Chapter_TeX_IEq54.png) 被写成 ![$$\vec {p}$$](img/524968_1_En_3_Chapter_TeX_IEq55.png) 和 ![$$\vec {q}$$](img/524968_1_En_3_Chapter_TeX_IEq56.png) 的线性组合，那么

![$$ \left[ \begin{array}{cccc}x\\ y\\ z\end{array}\right] \ =\ a\left[ \begin{array}{cccc}1\\ 2\\ 3\end{array}\right] +b\left[ \begin{array}{cccc}2\\ 3\\ 4\end{array}\right] $$](images/524968_1_En_3_Chapter/524968_1_En_3_Chapter_TeX_Equ8.png)

其中 ![$$a, b \in \mathbb {R}$$](img/524968_1_En_3_Chapter_TeX_IEq57.png)。因此，它必须满足方程组

![$$ \left\{ \begin{array}{rrrrr} x&amp;{}=&amp;{}a&amp;{}+&amp;{}2\,b\phantom {.}\\ y&amp;{}=&amp;{}2\,a&amp;{}+&amp;{}3\,b\phantom {.}\\ z&amp;{}=&amp;{}3\,a&amp;{}+&amp;{}4\,b.\\ \end{array} \right. $$](img/524968_1_En_3_Chapter_TeX_Equ9.png)

消去 *a*，我们得到

![$$ \left\{ \begin{array}{rrrrr} 2\,x&amp;{}-&amp;{}y&amp;{}=&amp;{}b\phantom {.}\\ 3\,x&amp;{}-&amp;{}z&amp;{}=&amp;{}2\,b,\\ \end{array} \right. $$](img/524968_1_En_3_Chapter_TeX_Equ10.png)

观察右侧，我们得到 ![$$2\left( 2x-y\right) =3x-z$$](img/524968_1_En_3_Chapter_TeX_IEq58.png)，即

![$$ x-2y+z\ =\ 0\. $$](img/524968_1_En_3_Chapter_TeX_Equ11.png)

这是通过原点的平面 ![$$C: x-2y+z=0$$](img/524968_1_En_3_Chapter_TeX_IEq59.png) 的方程，我们发现 ![$$\left\langle \vec {p},\, \vec {q}\,\right\rangle $$](img/524968_1_En_3_Chapter_TeX_IEq60.png) 等于 *C*。让我们用 SymPy 来求解这个问题。

**程序：** `eqn2.py`

![](img/524968_1_En_3_Fige_HTML.png)

这意味着对于一般的 *x*、*y* 和 *z*，不存在解 (*a*, *b*)。将 *x* 作为未知数添加，并将第 4 行中的 `[a, b]` 改为 `[a, b, x]`，我们再次执行程序。那么我们应该得到

![](img/524968_1_En_3_Figf_HTML.png)

这意味着

![$$ \left\{ \begin{array}{rrrrr} x&amp;{}=&amp;{}2\,y&amp;{}-&amp;{}z\phantom {.}\\ b&amp;{}=&amp;{}3\,y&amp;{}-&amp;{}2\,z\phantom {.}\\ a&amp;{}=&amp;{}-4\,y&amp;{}+&amp;{}3\,z.\\ \end{array} \right. $$](img/524968_1_En_3_Chapter_TeX_Equ12.png)

第一行是平面 *C* 的方程。令 ![$$\vec {r}=\left( 3, 4, 5\right) $$](img/524968_1_En_3_Chapter_TeX_IEq61.png)。那么，因为它的坐标满足平面 *C* 的方程，即 ![$$3=2\cdot 4-5$$](img/524968_1_En_3_Chapter_TeX_IEq62.png)，所以它位于 *C* 上。因此，![$$\left\langle \vec {p},\, \vec {q},\, \vec {r}\right\rangle \,=\,\left\langle \vec {p},\, \vec {q}\,\right\rangle $$](img/524968_1_En_3_Chapter_TeX_IEq63.png) 成立。

接下来，令 ![$$\vec {r}=\left( 3, 1, 2\right) $$](img/524968_1_En_3_Chapter_TeX_IEq64.png)，那么 ![$$\vec {r}$$](img/524968_1_En_3_Chapter_TeX_IEq65.png) 不在 *C* 上，因为 ![$$3\not =2\cdot 1-2$$](img/524968_1_En_3_Chapter_TeX_IEq66.png)。由

![$$ \left[ \begin{array}{cccc}x\\ y\\ z\end{array}\right] \ =\ a\left[ \begin{array}{cccc}1\\ 2\\ 3\end{array}\right] +b\left[ \begin{array}{cccc}2\\ 3\\ 4\end{array}\right] +c\left[ \begin{array}{cccc}3\\ 1\\ 2\end{array}\right] \!, $$](images/524968_1_En_3_Chapter/524968_1_En_3_Chapter_TeX_Equ13.png)

我们得到方程组

![$$ \left\{ \begin{array}{rrrrrrr} x&amp;{}=&amp;{}a&amp;{}+&amp;{}2\,b&amp;{}+&amp;{}3\,c\phantom {.}\\ y&amp;{}=&amp;{}2\,a&amp;{}+&amp;{}3\,b&amp;{}+&amp;{}c\phantom {.}\\ z&amp;{}=&amp;{}3\,a&amp;{}+&amp;{}4\,b&amp;{}+&amp;{}2\,c.\\ \end{array} \right. $$](img/524968_1_En_3_Chapter_TeX_Equ14.png)

求解此方程组，我们得到

![$$ \left\{ \begin{array}{rrrrrrr} a&amp;{}=&amp;{}-\dfrac{2}{3}\,x&amp;{}-&amp;{}\dfrac{8}{3}\,y&amp;{}+&amp;{}\dfrac{7}{3}\,z\phantom {.}\\[6pt] b&amp;{}=&amp;{}\dfrac{1}{3}\,x&amp;{}+&amp;{}\dfrac{7}{3}\,y&amp;{}-&amp;{}\dfrac{5}{3}\,z\phantom {.}\\[6pt] c&amp;{}=&amp;{}\dfrac{1}{3}\,x&amp;{}-&amp;{}\dfrac{2}{3}\,y&amp;{}+&amp;{}\dfrac{1}{3}\,z.\\ \end{array} \right. $$](images/524968_1_En_3_Chapter/524968_1_En_3_Chapter_TeX_Equ15.png)

因此，通过这种方式确定 *a*、*b*、*c*，任何 ![$$\left( x, y, z\right) \in \mathbb {R}³$$](img/524968_1_En_3_Chapter_TeX_IEq67.png) 都可以写成 ![$$\vec {p}, \vec {q}, \vec {r}$$](img/524968_1_En_3_Chapter_TeX_IEq68.png) 的线性组合，因此我们看到 ![$$\left\langle \vec {p},\, \vec {q},\,\vec {r}\,\right\rangle =\mathbb {R}³$$](img/524968_1_En_3_Chapter_TeX_IEq69.png)。让我们用 SymPy 来解决这个问题。

**程序：** `eqn3.py`

![](img/524968_1_En_3_Figg_HTML.png)

*a*、*b*、*c* 的解用 *x*、*y*、*z* 表示。让我们求出代入 ![$$x = 2, y = 3, z =5$$](img/524968_1_En_3_Chapter_TeX_IEq70.png) 时的解。

![](img/524968_1_En_3_Figh_HTML.png)

解中包含分数，可以使用 `evalf` 表示为十进制数。有效数字的位数由 `evalf` 的参数指定。

![](img/524968_1_En_3_Figi_HTML.png)

### 练习 3.1

在以下每种情况下，将 ![$$\vec {x}$$](img/524968_1_En_3_Chapter_TeX_IEq71.png) 表示为 *A* 中向量的线性组合，并通过 SymPy 求解来验证你的解。此外，在情况 1 中使用 Matplotlib，在情况 2 中使用 VPython 绘制 ![$$\vec {x}$$](img/524968_1_En_3_Chapter_TeX_IEq72.png) 和 *A* 中的向量。

1.  (1)

    ![$$\vec {x}=\left( 17,-10\right) \!,\ A=\bigl \{\left( 5, -4\right) \!,\ \left( 4,-5\right) \bigr \}$$](img/524968_1_En_3_Chapter_TeX_IEq73.png).

2.  (2)

    ![$$\vec {x}=\left( -16,1,10\right) \!,\ A=\bigl \{\left( 1,0,0\right) \!,\,\left( 1,1,0\right) \!,\,\left( 1,1,1\right) \bigr \}$$](img/524968_1_En_3_Chapter_TeX_IEq74.png).

## 3.2 线性相关与线性无关



设 $A = \left\{ \boldsymbol{a}_1,\ \boldsymbol{a}_2,\ \dots ,\ \boldsymbol{a}_n\right\} \subseteq V$，则总有 $0\boldsymbol{a}_1+0\boldsymbol{a}_2+\cdots +0\boldsymbol{a}_n=\boldsymbol{0}$。

如果
$$
x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n\ =\ \boldsymbol{0} \qquad \qquad \dots \qquad (*)
$$
对于某些 $x_1, x_2, \dots , x_n \in \mathbb {K}$（其中至少有一个不为 0）成立，我们称 $A$ 是*线性相关*的。例如，对于任意向量 $\boldsymbol{a}$，集合 $\left\{ 2\boldsymbol{a}, 3\boldsymbol{a}\right\}$ 是线性相关的，因为
$$
3\cdot 2\boldsymbol{a}+\left( -2\right) \cdot 3\boldsymbol{a}\ =\ \boldsymbol{0}.
$$
另一方面，如果 $A$ 不是线性相关的，即 $(*)$ 仅在 $x_1 = x_2 = \cdots = x_n = 0$ 时成立，我们称 $A$ 是*线性无关*的。例如，若 $\boldsymbol{a} \ne \boldsymbol{0}$，则 $\left\{ \boldsymbol{a}\right\}$ 是线性无关的。

让我们检验 $A = \bigl \{\left( 1, 2\right) \!,\ \left( 2, 3\right) \bigr \}\subseteq \mathbb {R}²$ 是否线性无关。假设
$$
x\left[ \begin{array}{cccc}1\\ 2\end{array}\right] +y\left[ \begin{array}{cccc}2\\ 3\end{array}\right] \ =\ \left[ \begin{array}{cccc}0\\ 0\end{array}\right]
$$
对于 $x, y \in \mathbb {K}$ 成立，即
$$
\left\{ \begin{array}{rrrrr} x&{}+&{}2\,y&{}=&{}0\phantom {.}\\ 2\,x&{}+&{}3\,y&{}=&{}0.\\ \end{array}\right.
$$
该方程组有唯一解 $x=y=0$，如下所示。因此我们发现 $A$ 是线性无关的。

**程序：** `eqn4.py`

![](img/524968_1_En_3_Figj_HTML.png)

接下来，让我们检验 $A = \bigl \{\left( 1, 2\right) \!,\ \left( 2, 4\right) \bigr \}\subseteq \mathbb {R}²$。问题简化为求解方程组
$$
\left\{ \begin{array}{rrrrr} x&{}+&{}2\,y&{}=&{}0\phantom {.}\\ 2\,x&{}+&{}4\,y&{}=&{}0,\\ \end{array}\right.
$$
除了 $\left( x,y\right) = \left( 0,0\right)$ 外，该方程组还有解 $\left( x, y\right) = \left( 2, -1\right)$。因此，$A$ 是线性相关的。

**程序：** `eqn5.py`

![](img/524968_1_En_3_Figk_HTML.png)

这意味着 $x=-2y$ 是解，其中 $y$ 是任意的。

下一个程序在二维平面上绘制三个向量 $\vec {a}=\left( 1, 2\right)$、$\vec {b}=\left( 2, 3\right)$、$\vec {c}=\left( 2, 4\right)$（图 3.2，左）。向量 $\vec {a}$ 和 $\vec {c}$ 位于通过原点的同一条直线上。向量 $\vec {b}$ 指向不同的方向。

**程序：** `arrow2d.py`

![](img/524968_1_En_3_Figl_HTML.png)

那么 $A=\bigl \{\left( 1,2,3\right) \!,\,\left( 2,3,4\right) \!,\,\left( 3,4,5\right) \bigr \}$ 和 $B=\bigl \{\left( 1,2,3\right) \!,\,\left( 2,3,1\right) \!,\,\left( 3,1,2\right) \bigr \}$ 呢？$A$ 和 $B$ 的线性无关性分别简化为求解方程组
$$
\text {(a)} \left\{ \begin{array}{rrrrrrr} x&{}+&{}2\,y&{}+&{}3\,z&{}=&{}0\\ 2\,x&{}+&{}3\,y&{}+&{}4\,z&{}=&{}0\\ 3\,x&{}+&{}4\,y&{}+&{}5\,z&{}=&{}0\\ \end{array}\right.
$$
和
$$
\text {(b)} \left\{ \begin{array}{rrrrrrr} x&{}+&{}2\,y&{}+&{}3\,z&{}=&{}0\phantom {.}\\ 2\,x&{}+&{}3\,y&{}+&{}z&{}=&{}0\phantom {.}\\ 3\,x&{}+&{}y&{}+&{}2\,z&{}=&{}0.\\ \end{array}\right.
$$

**练习 3.2**

手动求解方程组 (a) 和 (b)，并判断它们是否线性无关。

现在，让我们用 Python 来求解它们。

**程序：** `eqn6.py`

![](img/524968_1_En_3_Figm_HTML.png)

在情况 (a) 中，解为 $\left( x, y\right) = \left( z, -2z\right)$，其中 $z$ 是任意的。例如，令 $z=1$，我们得到 $\left( x, y\right) = \left( 1, -2\right)$，这是 (a) 的一个解。因此，$A$ 是线性相关的。在情况 (b) 中，$\left( x,y,z\right) = \left( 0,0,0\right)$ 是唯一解，因此 $B$ 是线性无关的。

以下程序在三维空间中绘制四个向量 $\left( 1,2,3\right)$、$\left( 2,3,4\right)$、$\left( 3,4,5\right)$ 和 $\left( 3,1,2\right)$（图 3.2，右）。前三个向量位于同一平面上，但最后一个不在该平面上。

**程序：** `arrow3d.py`

![](img/524968_1_En_3_Fign_HTML.png)

![](img/524968_1_En_3_Fig2_HTML.png)

图 3.2

`arrow2d.py`（左）和 `arrow3d.py`（右）



假设 $A = \left\{ \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n\right\}$ 是线性无关的。如果对于 $x_1, \dots , x_n, y_1, \dots , y_n \in \mathbb {K}$，有 $x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n\ =\ y_1\boldsymbol{a}_1+y_2\boldsymbol{a}_2+\cdots +y_n\boldsymbol{a}_n$，那么 $\left( x_1-y_1\right) \boldsymbol{a}_1+\left( x_2-y_2\right) \boldsymbol{a}_2+\cdots +\left( x_n-y_n\right) \boldsymbol{a}_n\ =\ \boldsymbol{0}$，并且由于 $A$ 是线性无关的，因此 $x_1-y_1\ =\ x_2-y_2\ =\ \cdots \ =\ x_n-y_n\ =\ 0$。于是，$\left( x_1,x_2,\dots ,x_n\right) =\left( y_1,y_2,\dots ,y_n\right)$。换句话说，如果向量组是线性无关的，那么这些向量的线性组合系数是唯一的。

接下来，假设 $A$ 是线性相关的。那么，对于某些不全为零的 $x_1, \dots , x_n \in \mathbb {K}$，有 $x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n\ =\ \boldsymbol{0}$ 成立。因为 $x_1, x_2, \dots , x_n$ 中有些不为零，不失一般性，我们可以假设 $x_1 \ne 0$。那么，我们可以写出 $\boldsymbol{a}_1\ =\ \dfrac{-x_2}{x_1}\,\boldsymbol{a}_2+\cdots +\dfrac{-x_n}{x_1}\,\boldsymbol{a}_n$。

反之，如果 $\boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n$ 中存在某个向量可以表示为其他向量的线性组合，通过重新排列向量，我们可以假设它是 $\boldsymbol{a}_1$，即对于某些 $x_2, \dots , x_n \in \mathbb {K}$，有 $\boldsymbol{a}_1\ =\ x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n$。那么因为 $\left( -1\right) \boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n\ =\ \boldsymbol{0}$，所以 $A$ 是线性相关的。

简而言之，$A$ 的线性相关性等价于“$A$ 中存在一个向量是 $A$ 中其他向量的线性组合”。反过来，$A$ 的线性无关性等价于“$A$ 中的任何向量都不属于由其他向量生成的子空间”。

## 3.3 基与表示

设 $V$ 是 $\mathbb {K}$ 上的一个线性空间，且 $X=\left\{ \boldsymbol{a}_1,\,\boldsymbol{a}_2,\,\dots ,\,\boldsymbol{a}_n\right\} \subseteq V$。如果 $X$ 是线性无关的并且生成 $V$，则称 $X$ 为 $V$ 的一个*基*。

### 练习 3.3

设 $X$ 是 $V$ 的一个基。证明以下事实：

1.  (1) 通过向 $X$ 添加一个新向量或移除 $X$ 中的任意向量所得到的集合不再是 $V$ 的基。
2.  (2) 通过将 $X$ 中的任意向量替换为其非零标量倍数所得到的集合仍然是一个基。
3.  (3) 通过将 $X$ 中的任意向量替换为它与 $X$ 中另一个向量的标量倍数之和所得到的集合仍然是一个基。



由下式给出的集合 $\left\{ \vec {e}_1,\,\vec {e}_2,\,\dots ,\,\vec {e}_n\right\}$
$$
\begin{aligned}
\vec {e}_1= & {} \left( 1,\,0,\,0,\,\dots ,\,0\right) \\
\vec {e}_2= & {} \left( 0,\,1,\,0,\,\dots ,\,0\right) \\
&\vdots &\\
\vec {e}_n= & {} \left( 0,\,0,\,0,\,\dots ,\,1\right)
\end{aligned}
$$
是 $\mathbb {K}^n$ 的一个基。我们称这个基为 $\mathbb {K}^n$ 的*标准基*。

假设 *V* 有一个基 *X*。我们将 *X* 中的向量序列化为 $\boldsymbol{a}_1,\ \boldsymbol{a}_2,\ \dots ,\ \boldsymbol{a}_n$，并固定此顺序。任何 $\boldsymbol{x}\in V$ 都可以表示为
$$
\boldsymbol{x}\ =\ x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n,
$$
并且如我们在上一节所述，这个表达式是唯一的。我们称这个表达式为 $\boldsymbol{x}$ 在基 *X* 上的*展开*。由展开系数 $x_1,x_2,\dots ,x_n$ 构成的向量
$$
\vec {x}\ =\ \left( x_1,\ x_2,\ \dots ,\ x_n\right) \ \in \ \mathbb {K}^n
$$
被称为 $\boldsymbol{x}$ 在基 *X* 上的*表示*。对于 $\mathbb {K}^n$ 中的一个向量 $\vec {x} = \left( x_1, x_2, \dots , x_n\right)$，我们可以用上面的标准基 $\left\{ \vec {e}_1,\vec {e}_2,\dots ,\vec {e}_n\right\}$ 写成
$$
\vec {x}\ =\ x_1\vec {e}_1 + x_2\vec {e}_2 + \dots + x_n\vec {e}_n
$$
因此，$\vec {x}$ 在标准基上的表示就是它自身。

考虑映射 $\boldsymbol{f}_X: \boldsymbol{x}\mapsto \vec {x}$，它将 *V* 中的向量 $\boldsymbol{x}$ 映射到其在 *X* 上的表示 $\vec {x}$。那么，由于表示的唯一性，$\boldsymbol{f}_X$ 是从 *V* 到 $\mathbb {K}^n$ 的双射映射。令 $\boldsymbol{x}, \boldsymbol{y} \in V$，$\boldsymbol{f}_X\left( \boldsymbol{x}\right) =\vec {x}$ 且 $\boldsymbol{f}_X\left( \boldsymbol{y}\right) =\vec {y}$，则
$$
\begin{aligned}
s\boldsymbol{x}+t\boldsymbol{y}= & {} s\left( x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n\right) +t\left( y_1\boldsymbol{a}_1+y_2\boldsymbol{a}_2+\cdots +y_n\boldsymbol{a}_n\right) \\
= & {} \left( sx_1+ty_1\right) \boldsymbol{a}_1+\left( sx_2+ty_2\right) \boldsymbol{a}_2+\cdots +\left( sx_n+ty_n\right) \boldsymbol{a}_n,\\
\boldsymbol{f}_X\left( s\boldsymbol{x}+t\boldsymbol{y}\right) = & {} \left( sx_1+ty_1,\,sx_2+ty_2,\,\dots ,\,sx_n+ty_n\right) \\
= & {} s\vec {x}+t\vec {y}\ =\ s\boldsymbol{f}_X\left( \boldsymbol{x}\right) +t\boldsymbol{f}_X\left( \boldsymbol{y}\right) \!.
\end{aligned}
$$
因此，$\boldsymbol{f}_X$ 是一个线性映射，从而 $\boldsymbol{f}_X$ 是一个线性同构，且 *V* 与 $\mathbb {K}^n$ 同构。我们也称这个同构 $\boldsymbol{f}_X$ 为 *V* 在 *X* 上的*表示*。注意，当 $V = \mathbb {K}^n$ 且 *X* 被选为标准基时，$\boldsymbol{f}_X$ 就是 $\mathbb {K}^n$ 的恒等映射。

### 练习 3.4

设 *V* 和 *W* 是线性空间，$\boldsymbol{f}:V\rightarrow W$ 是一个线性同构。令 $X = \left\{ \boldsymbol{v}_1,\boldsymbol{v}_2,\dots ,\boldsymbol{v}_k\right\} \subset V$。证明以下事实：

1.  (1) 如果 *X* 生成 *V*，那么 $\boldsymbol{f}\left( X\right) = \left\{ \boldsymbol{f}\left( \boldsymbol{v}_1\right) \!,\,\boldsymbol{f}\left( \boldsymbol{v}_2\right) \!,\,\dots ,\,\boldsymbol{f}\left( \boldsymbol{v}_k\right) \right\}$ 生成 *W*。
2.  (2) 如果 *X* 是线性无关的，那么 $\boldsymbol{f}\left( X\right)$ 也是线性无关的。
3.  (3) 如果 *X* 是 *V* 的一个基，那么 $\boldsymbol{f}\left( X\right)$ 是 *W* 的一个基。

使用 VPython，我们在三维空间中随机选择两个向量 $\vec {a}$ 和 $\vec {b}$^(³⁸)。那么，$A=\bigl \{\vec {a},\vec {b}\bigr \}$ 以概率 1 是线性无关的。^(³⁹) 让我们导入在第 1.​8 节中通过二值化图片获得的、保存为 *xy* 坐标平面上点列表的数据。对于数据中的一个点 $\left( x,y\right)$，我们在三维空间中绘制点 $\vec {w}=x\vec {a}+ y\vec {b}$。

**程序：** `mypict4.py` ![](img/524968_1_En_3_Figo_HTML.png)

**第 4 行：** 将三维空间的背景设为白色，前景设为黑色，以便结果更易观察。

**第 5、6 行：** 绘制 *x* 轴、*y* 轴和 *z* 轴。

**第 8、9 行：** 从文件 `mypict1.txt` 中读取点列表 $\left( x,y\right)$ 到 XY 中，该文件是通过在第 1 章执行 `mypict1.py` 生成的。

**第 11 行：** 给定随机数的*种子*。如果我们给出相同的种子（本例中为 123），我们将总是得到相同的随机数序列，实验结果也将相同。^(⁴⁰)



**第 12–15 行：** 随机生成两个向量 ![$$\vec {a}$$](img/524968_1_En_3_Chapter_TeX_IEq164.png) 和 ![$$\vec {b}$$](img/524968_1_En_3_Chapter_TeX_IEq165.png)，并将它们显示为箭头。^(⁴¹)

**第 16 行：** `P` 是列表 `XY` 中点 ![$$\left( x,y\right) $$](img/524968_1_En_3_Chapter_TeX_IEq167.png) 对应的 ![$$x\vec {a}+y\vec {b}$$](img/524968_1_En_3_Chapter_TeX_IEq166.png) 的列表。

**第 17 行：** `Q` 是当点 ![$$\left( x,y\right) $$](img/524968_1_En_3_Chapter_TeX_IEq169.png) 在以原点为圆心、半径为 1 的圆上变化时（实际上是正 100 边形的顶点），对应的 ![$$x\vec {a}+y\vec {b}$$](img/524968_1_En_3_Chapter_TeX_IEq168.png) 的列表。

**第 18 行：** 将 `P` 中的向量绘制为点。

**第 19 行：** 将 `Q` 中的向量绘制为连接点的曲线。

执行结果如图 3.3 所示。通过改变随机数种子重复该实验。

![](img/524968_1_En_3_Fig3_HTML.png)

图 3.3

输出

![](img/524968_1_En_3_Fig4_HTML.png)

图 3.4

二维（左）和三维（右）标准正态分布

### 练习 3.5

设 *V* 是所有次数不超过 2 的实系数 *x* 多项式构成的线性空间。证明 ![$$ \left\{ x^{2} + 2 x + 3,\,2 x^{2} + 3 x + 1,\, 3 x^{2} + x + 2\right\} $$](img/524968_1_En_3_Chapter_TeX_IEq170.png) 构成 *V* 的一个基。此外，在此基下将 ![$$x^{2} - 2 x + 1$$](img/524968_1_En_3_Chapter_TeX_IEq171.png) 表示为 ![$$\mathbb {R}³$$](img/524968_1_En_3_Chapter_TeX_IEq172.png) 中的一个向量。

## 3.4 维数与秩

到目前为止，我们已经证明了线性空间和线性映射的各种性质。其中大部分都是从定义出发，经过少数几步推导得出的，我们还不敢称之为定理。本节将首次出现两个定理。它们如此重要，以至于我们称之为线性代数的基本定理。

### 定理 3.1

如果一个线性空间 *V* 有一个由 *m* 个向量构成的基，那么线性无关向量集合的大小总是小于或等于 *m*。特别地，*V* 的任何基的大小都等于 *m*。



证明

设 $A_0=\left\{ \boldsymbol{a}_1,\ \boldsymbol{a}_2,\ \dots ,\ \boldsymbol{a}_m\right\} \subseteq V$ 且 $B_0=\left\{ \boldsymbol{b}_1,\ \boldsymbol{b}_2,\ \dots ,\ \boldsymbol{b}_n\right\} \subseteq V$。假设 $A_0$ 是一个基，且 $B_0$ 是线性无关的。由于 $A_0$ 生成 $V$，
$$ \boldsymbol{b}_1\ =\ x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_m\boldsymbol{a}_m \qquad \qquad \dots \quad (**) $$
其中 $x_1, \dots , x_m \in \mathbb {K}$。这里，$x_1,x_2,\dots , x_m$ 中至少有一个不为零，因为 $\boldsymbol{b}_1 \ne \boldsymbol{0}$。通过必要时重新排列 $\boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_m$，我们可以假设 $x_1\not =0$。在 $A_0$ 中用 $\boldsymbol{b}_1$ 替换 $\boldsymbol{a}_1$，我们得到一个新集合 $A_1=\left\{ \boldsymbol{b}_1,\boldsymbol{a}_2,\dots ,\boldsymbol{a}_m\right\}$，并且从 $B_0$ 中移除 $\boldsymbol{b}_1$，我们得到 $B_1=\left\{ \boldsymbol{b}_2,\ \dots ,\ \boldsymbol{b}_n\right\}$。由于 $x_1\not =0$，$\boldsymbol{a}_1$ 可以通过 $(**)$ 表示为 $A_1$ 的线性组合。因此，$A_1$ 生成 $V$，因为 $A_0$ 生成 $V$。

接下来，假设
$$ y_1\boldsymbol{b}_1+y_2\boldsymbol{a}_2+\cdots +y_m\boldsymbol{a}_m\ =\ \boldsymbol{0} $$
其中 $y_1, \dots , y_m \in \mathbb {K}$。由 $(**)$ 我们有
$$ y_1\left( x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_m\boldsymbol{a}_m\right) +y_2\boldsymbol{a}_2+\cdots +y_m\boldsymbol{a}_m\ =\ \boldsymbol{0} $$
这可以简化为
$$ \left( x_1y_1\right) \boldsymbol{a}_1+\left( x_2y_1+y_2\right) \boldsymbol{a}_2+\cdots +\left( x_my_1+y_m\right) \boldsymbol{a}_m\ =\ \boldsymbol{0}. $$
由于 $A_0$ 是线性无关的，我们得到
$$ x_1y_1=x_2y_1+y_2=\cdots =x_my_1+y_m=0. $$
因此，$y_1=0$，因为 $x_1\not =0$，并且 $y_2=\cdots =y_m=0$。所以，$A_1$ 是线性无关的，并且是 $V$ 的一个基。

我们将对基 $A_1$ 和线性无关集 $B_1$ 进行类似的操作。由于 $A_1$ 生成 $V$，我们有
$$ \boldsymbol{b}_2\ =\ z_1\boldsymbol{b}_1+z_2\boldsymbol{a}_2+\cdots +z_m\boldsymbol{a}_m \qquad \qquad \dots \qquad (***) $$
其中 $z_1, \dots , z_m \in \mathbb {K}$。因为 $\boldsymbol{b}_1$ 和 $\boldsymbol{b}_2$ 是线性无关的，$z_2=z_3=\cdots =z_m=0$ 是不可能的。通过必要时重新排列 $\boldsymbol{a}_2,\ \boldsymbol{a}_3,\ \dots ,\ \boldsymbol{a}_m$，我们可以假设 $z_2\not =0$。在 $A_1$ 中用 $\boldsymbol{b}_2$ 替换 $\boldsymbol{a}_2$，我们得到 $A_2=\left\{ \boldsymbol{b}_1,\boldsymbol{b}_2,\boldsymbol{a}_3,\dots ,\boldsymbol{a}_m\right\}$，并且从 $B_1$ 中移除 $\boldsymbol{b}_2$，我们有 $B_2=\left\{ \boldsymbol{b}_3,\ \dots ,\ \boldsymbol{b}_n\right\}$。由于 $z_2\not =0$，$\boldsymbol{a}_2$ 可以表示为 $A_2$ 的线性组合。因为 $A_1$ 生成 $V$，所以 $A_2$ 也生成 $V$。

假设
$$ u_1\boldsymbol{b}_1+u_2\boldsymbol{b}_2+u_3\boldsymbol{a}_3+\cdots +u_m\boldsymbol{a}_m\ =\ \boldsymbol{0} $$
其中 $u_1, \dots , u_m \in \mathbb {K}$。由 $(***)$ 我们有
$$ u_1\boldsymbol{b}_1+u_2\left( z_1\boldsymbol{b}_1+z_2\boldsymbol{a}_2+\cdots +z_m\boldsymbol{a}_m\right) +u_3\boldsymbol{a}_3+\cdots +u_m\boldsymbol{a}_m\ =\ \boldsymbol{0}, $$
这可以简化为
$$ \left( u_1+u_2z_1\right) \boldsymbol{b}_1+\left( u_2z_2\right) \boldsymbol{a}_2+\left( u_2z_3+u_3\right) \boldsymbol{a}_3+\cdots +\left( u_2z_m+u_m\right) \boldsymbol{a}_m\ =\ \boldsymbol{0}. $$
由于 $A_1$ 是线性无关的，我们得到
$$ u_1+u_2z_1\ =\ u_2z_2\ =\ u_2z_3+u_3\ =\ \cdots \ =\ u_2z_m+u_m\ =\ 0. $$
由此可知 $u_2=0$，因为 $z_2\not =0$，并且 $u_1=u_3=\cdots =u_m=0$。因此 $A_2$ 是线性无关的，并且是 $V$ 的一个基。

重复这个论证，我们依次得到 $V$ 的基 $A_1,A_2,\dots$ 和 $B_0$ 的子集 $B_1, B_2, \dots$。这个过程必须在以下情况之一终止：



1.  1.

    在 `$m<n$` 的情况下：`$A_m=\left\{ \boldsymbol{b}_1,\ \boldsymbol{b}_2,\ \dots ,\ \boldsymbol{b}_m\right\} \!,\ B_m=\left\{ \boldsymbol{b}_{m+1},\ \dots ,\ \boldsymbol{b}_n\right\} $`。

2.  2.

    在 `$m=n$` 的情况下：`$A_m=\left\{ \boldsymbol{b}_1,\ \boldsymbol{b}_2,\ \dots ,\ \boldsymbol{b}_m\right\} \!,\ B_m=\left\{ \right\} $`。

3.  3.

    在 `$m>n$` 的情况下：`$A_n=\left\{ \boldsymbol{b}_1,\ \boldsymbol{b}_2,\ \dots ,\ \boldsymbol{b}_n,\,\boldsymbol{a}_{n+1},\ \dots ,\ \boldsymbol{a}_m\right\} \!,\ B_n=\left\{ \right\} $`。

在情况 1 中，由于 `$A_m$` 生成 *V*，`$\boldsymbol{b}_{m+1}$` 可以写成 `$A_m$` 的线性组合，但这与 `$B_0$` 的线性无关性相矛盾。因此，只能发生情况 2 或 3，从而我们得到 `$n\leqq m$`。如果 `$B_0$` 是 *V* 的一个基，由于 `$B_0$` 生成 *V*，`$\boldsymbol{a}_m$` 是 `$B_0$` 的线性组合。因此，情况 3 不可能发生，因为 `$A_n$` 是线性无关的，所以 `$m = n$`。`$\blacksquare $`

如果 *V* 有一个包含 *m* 个向量的基，那么根据定理 3.1，*V* 的任何基都由 *m* 个向量组成。我们称这个不变量 *m* 为 *V* 在 `$\mathbb {K}$` 上的*维数*，并表示为 `$m=\textrm{dim}_\mathbb {K}\, V$`。实线性空间 `$\mathbb {R}^n$` 在 `$\mathbb {R}$` 上是 *n* 维的（因为它有一个大小为 *n* 的标准基）。复线性空间 `$\mathbb {C}^n$` 在 `$\mathbb {C}$` 上是 *n* 维的，而如果将其视为实线性空间，则它是 2*n* 维的。当 `$\mathbb {K}$` 固定且没有歧义时，我们将 *V* 的维数简写为 `$\textrm{dim}\, V$`。平凡空间 `$\{\boldsymbol{0}\}$` 的维数是 0，因为空集 `$\{\}$` 是它的基。^(⁴²)

如果 *V* 是有限维的，那么它有一个有限的基。事实上，假设一个有限集 *A* 生成 *V*。^(⁴³) 如果 *A* 不是基，即线性相关，那么 *A* 中的某个向量可以写成 *A* 中其他向量的线性组合。从 *A* 中移除该向量得到的集合 `$A'$` 仍然生成 *V*。重复这个过程，最终我们会得到一个线性无关集，它就是 *V* 的一个基。

如果 *V* 是有限维的，任何线性无关集都包含在 *V* 的某个基中。事实上，假设 `$A\subseteq V$` 是线性无关的。如果 *A* 不生成 *V*，那么 *V* 中存在一个向量不能写成 *A* 中向量的线性组合。如果我们将它添加到 *A* 中，新集合仍然是线性无关的。我们重复这个过程，但不能无限重复，因为线性无关集的大小永远不会超过 *V* 的维数。因此，最终得到的集合生成 *V*，并成为 *V* 的一个基。

如果在 *V* 中可以找到任意多个线性无关的向量，则称 *V* 为*无限维线性空间*。无限维空间永远不会由有限个向量生成。作为无限维线性空间的例子，我们可以给出所有无限数列的空间和所有多项式的空间。^(⁴⁴)

由 `$A=\left\{ \boldsymbol{a}_1,\ \boldsymbol{a}_2,\ \dots ,\ \boldsymbol{a}_n\right\} $` 生成的子空间的维数称为 *A* 的*秩*，我们将其记为 `$\textrm{rank}_{\mathbb {K}}\,A$` 或简写为 `$\textrm{rank}\,A$`。根据我们上面的讨论，我们可以立即看到以下几点：

1.  1.

    `$\textrm{rank}\,A\leqq n$`。

2.  2.

    如果 *A* 是线性无关的，则 `$\textrm{rank}\,A=n$`。

3.  3.

    如果 *A* 是线性相关的，则 `$\textrm{rank}\,A<n$`。

如果 *A* 是 *m* 维线性空间 *V* 的一个子集，那么：

1.  1.

    `$\textrm{rank}\,A\leqq m$`。

2.  2.

    如果 *A* 生成 *V*，则 `$\textrm{rank}\,A=m$`。

3.  3.

    如果 *A* 不生成 *V*，则 `$\textrm{rank}\,A<m$`。

特别地，当 `$m=n$` 时，*A* 生成 *V* 当且仅当 *A* 是线性无关的当且仅当 *A* 是 *V* 的一个基。

由于上述事实，为了判断给定的向量组是否线性无关或是否生成 *V*，只需计算其秩即可。我们将在后续章节中讨论如何从数学上计算秩，但这里我们将介绍一个使用 NumPy 的计算方法。我们使用 NumPy 的 `linalg` 模块^(⁴⁵) 中定义的 `matrix_rank` 函数。

**程序：** `rank.py`![](img/524968_1_En_3_Figp_HTML.png)

**第 3 行：** `matrix_rank` 被重新定义为 `f` 以缩短名称。同时我们做了一个小技巧。^(⁴⁶)

**第 5–8 行：** 定义向量并将其传递给 `f` 以计算秩。![](img/524968_1_En_3_Figq_HTML.png)



对于 ![$$\vec {a}=\left( 1,2\right) \!,\,\vec {b}=\left( 2,3\right) \!,\,\vec {c}=\left( 2,4\right) $$](img/524968_1_En_3_Chapter_TeX_IEq277.png)，集合 ![$$\bigl \{\vec {a},\vec {b}\bigr \},\,\bigl \{\vec {b},\vec {c}\bigr \},\,\bigl \{\vec {a},\vec {c}\bigr \}$$](img/524968_1_En_3_Chapter_TeX_IEq278.png) 和 ![$$\bigl \{\vec {a}, \vec {b}, \vec {c}\bigr \}$$](img/524968_1_En_3_Chapter_TeX_IEq279.png) 的秩分别为 2、2、1 和 2。此外，对于 ![$$\vec {a}=\left( 1,2,3\right) ,\,\vec {b}=\left( 2,3,4\right) \!,\,\vec {c}=\left( 3,4,5\right) \!,\,\vec {d}=\left( 3,4,4\right) $$](img/524968_1_En_3_Chapter_TeX_IEq280.png)，集合 ![$$\bigl \{\vec {a},\vec {b}\bigr \},\,\bigl \{\vec {a},\vec {b},\vec {c}\bigr \},\,\bigl \{\vec {a},\vec {b},\vec {d}\bigr \}$$](img/524968_1_En_3_Chapter_TeX_IEq281.png) 和 ![$$\bigl \{\vec {a},\vec {b},\vec {c},\vec {d}\bigr \}$$](img/524968_1_En_3_Chapter_TeX_IEq282.png) 的秩分别为 2、2、3 和 3。

以下定理涉及线性映射的像与核的维数（参见图 2.​7 和习题 2.​15–2.​16）。在其证明中，我们学过的几乎所有线性空间的概念都会出现，但证明过程几乎是直接的，没有任何特殊技巧。这或许可以作为检验读者对目前内容理解程度的一块试金石。



## 3.5 直和

### 定理 3.2（维数定理）

若 `$\boldsymbol{f}:V\rightarrow W$` 是一个线性映射，且 *V* 是有限维的，则有
`$\textrm{dim}\,V = \textrm{dim}\,\textrm{kernel}\left( \boldsymbol{f}\right) + \textrm{dim}\,\textrm{range}\left( \boldsymbol{f}\right)$`。

**证明**

设 `$X = \left\{ \boldsymbol{v}_1, \boldsymbol{v}_2, \dots , \boldsymbol{v}_n\right\}$` 是 *V* 的一个基，则 `$\textrm{range}\left( \boldsymbol{f}\right) = \bigl \langle \boldsymbol{f}\left( X\right) \bigr \rangle$` 是有限维的。令 `$l = \textrm{dim}\,\textrm{range}\left( \boldsymbol{f}\right)$`，并设 `$Y = \left\{ \boldsymbol{y}_1, \boldsymbol{y}_2, \dots , \boldsymbol{y}_l\right\}$` 是 `$\textrm{range}\left( \boldsymbol{f}\right)$` 的一个基。我们可以找到 `$\left\{ \boldsymbol{x}_1, \boldsymbol{x}_2, \dots , \boldsymbol{x}_l\right\} \subseteq V$`，使得
`$\boldsymbol{y}_1 = \boldsymbol{f}\left( \boldsymbol{x}_1\right), \quad \boldsymbol{y}_2 = \boldsymbol{f}\left( \boldsymbol{x}_2\right), \quad \dots, \quad \boldsymbol{y}_l = \boldsymbol{f}\left( \boldsymbol{x}_l\right)$`。

令 `$k = \textrm{dim}\,\textrm{kernel}\left( \boldsymbol{f}\right)$`，并设 `$Z = \left\{ \boldsymbol{z}_1, \boldsymbol{z}_2, \dots , \boldsymbol{z}_k\right\}$` 是 `$\textrm{kernel}\left( \boldsymbol{f}\right)$` 的一个基。我们断言 `$S=\left\{ \boldsymbol{z}_1, \boldsymbol{z}_2, \dots , \boldsymbol{z}_k, \boldsymbol{x}_1, \boldsymbol{x}_2, \dots , \boldsymbol{x}_l\right\}$` 构成 *V* 的一个基。

首先，我们证明 *S* 生成 *V*。设 `$\boldsymbol{v}\in V$` 是任意向量。因为 `$\boldsymbol{f}\left( \boldsymbol{v}\right) \in \textrm{range}\left( \boldsymbol{f}\right)$` 且 *Y* 生成 `$\textrm{range}\left( \boldsymbol{f}\right)$`，所以存在 `$a_1, a_2, \dots , a_l\in \mathbb {K}$`，使得
`$\boldsymbol{f}\left( \boldsymbol{v}\right) = a_1\boldsymbol{y}_1+a_2\boldsymbol{y}_2+\cdots +a_l\boldsymbol{y}_l$`。

于是，我们有
```
\begin{aligned}
\boldsymbol{f}\left( \boldsymbol{v}-\left( a_1\boldsymbol{x}_1+a_2\boldsymbol{x}_2+\cdots +a_l\boldsymbol{x}_l\right) \right) 
&= \boldsymbol{f}\left( \boldsymbol{v}\right) -\boldsymbol{f}\left( a_1\boldsymbol{x}_1+a_2\boldsymbol{x}_2+\cdots +a_l\boldsymbol{x}_l\right) \\
&= \boldsymbol{f}\left( \boldsymbol{v}\right) -\left( a_1\boldsymbol{f}\left( \boldsymbol{x}_1\right) +a_2\boldsymbol{f}\left( \boldsymbol{x}_2\right) +\cdots +a_l\boldsymbol{f}\left( \boldsymbol{x}_l\right) \right) \\
&= \boldsymbol{f}\left( \boldsymbol{v}\right) -\left( a_1\boldsymbol{y}_1+a_2\boldsymbol{y}_2+\cdots +a_l\boldsymbol{y}_l\right) = \boldsymbol{0}_W,
\end{aligned}
```
这意味着 `$\boldsymbol{v}-\left( a_1\boldsymbol{x}_1+a_2\boldsymbol{x}_2+\cdots +a_l\boldsymbol{x}_l\right) \in \textrm{kernel}\left( \boldsymbol{f}\right)$`。由于 *Z* 生成 `$\textrm{kernel}\left( \boldsymbol{f}\right)$`，存在 `$b_1, b_2, \dots , b_k\in \mathbb {K}$`，使得
`$\boldsymbol{v}-\left( a_1\boldsymbol{x}_1+a_2\boldsymbol{x}_2+\cdots +a_l\boldsymbol{x}_l\right) = b_1\boldsymbol{z}_1+b_2\boldsymbol{z}_2+\cdots +b_k\boldsymbol{z}_k$`，
或
`$\boldsymbol{v} = a_1\boldsymbol{x}_1+a_2\boldsymbol{x}_2+\cdots +a_l\boldsymbol{x}_l+b_1\boldsymbol{z}_1+b_2\boldsymbol{z}_2+\cdots +b_k\boldsymbol{z}_k$`。

因此，*S* 生成 *V*。

接下来，我们证明 *S* 的线性无关性。假设
`$a_1\boldsymbol{x}_1+a_2\boldsymbol{x}_2+\cdots +a_l\boldsymbol{x}_l+b_1\boldsymbol{z}_1+b_2\boldsymbol{z}_2+\cdots +b_k\boldsymbol{z}_k = \boldsymbol{0}_V$`
对于 `$a_1, \dots , a_l, b_1, \dots , b_k \in \mathbb {K}$` 成立。在等式两边应用 `$\boldsymbol{f}$`，我们得到
`$a_1\boldsymbol{y}_1+a_2\boldsymbol{y}_2+\cdots +a_l\boldsymbol{y}_l = \boldsymbol{0}_W$`，
因为对于 `$i = 1, \dots , l$` 有 `$\boldsymbol{f}\left( a_i\boldsymbol{x}_i\right) = a_i\boldsymbol{y}_i$`，且对于 `$j=1, \dots , k$` 有 `$\boldsymbol{f}\left( b_j\boldsymbol{z}_j\right) = \boldsymbol{0}_W$`。根据 *Y* 的线性无关性，我们得到 `$a_1=a_2=\cdots =a_l=0$`。进一步，由此我们有
`$b_1\boldsymbol{z}_1+b_2\boldsymbol{z}_2+\cdots +b_k\boldsymbol{z}_k = \boldsymbol{0}_V$`，
而 *Z* 的线性无关性意味着 `$b_1=b_2=\cdots =b_k=0$`。

因此，*S* 是 *V* 的一个基，并且我们得到了所需的等式 `$\textrm{dim}\,V = k + l$`。`$\blacksquare$`

设 `$\boldsymbol{f}$` 是从一个线性空间 *V* 到另一个具有相同维数 *n* 的线性空间 *W* 的线性映射。那么，利用本定理的结论，我们有
```
\begin{aligned}
\boldsymbol{f}\ \text {是满射} &\Leftrightarrow \text {range}\left( \boldsymbol{f}\right) = W\\
&\Leftrightarrow \text {dim\,ker}\left( \boldsymbol{f}\right) = n - \text {dim\,range}\left( \boldsymbol{f}\right) = 0\\
&\Leftrightarrow \boldsymbol{f}\ \text {是单射}.
\end{aligned}
```
也就是说，双射性仅由满射性或单射性条件即可推出。



设 $W_1, W_2,\dots , W_k$ 是线性空间 $V$ 的子空间。定义
$$ W\ =\ \left\{ \boldsymbol{x}_1+\boldsymbol{x}_2+ \dots +\boldsymbol{x}_k \bigm |\boldsymbol{x}_1 \in W_1,\, \boldsymbol{x}_2 \in W_2,\, \dots , \boldsymbol{x}_k \in W_k \right\} \!, $$
则 $W$ 是 $V$ 的一个子空间。我们称 $W$ 为子空间 $W_1, W_2,\dots , W_k$ 的*和*，并记为 $W_1+ W_2 + \cdots + W_k$。

### 习题 3.6
证明以下命题：

1.  (1) 上述 $W$ 是 $V$ 的子空间。
2.  (2) $W$ 等于由 $W_1 \cup W_2 \cup \cdots \cup W_k$ 生成的子空间。
3.  (3) 对任意满足 $1 \leqq i < k$ 的 $i$，
    $$ W_1+ W_2 + \cdots + W_k\ =\ \left( W_1+ W_2 + \cdots + W_i\right) + \left( W_{i+1}+ W_2 + \cdots + W_k\right) \!. $$

我们称子空间族 $\mathbb {W} = \left\{ W_1, W_2, \dots , W_k\right\}$ 是*线性无关的*，如果 $W_1, W_2,\dots , W_k$ 全为非零子空间，并且对于任意非零向量 $\boldsymbol{x}_1\in W_1, \boldsymbol{x}_2 \in W_2, \dots , \boldsymbol{x}_k \in W_k$，集合 $\left\{ \boldsymbol{x}_1, \boldsymbol{x}_2, \dots , \boldsymbol{x}_k \right\}$ 是线性无关的。由于线性无关集的子集也是线性无关的，因此线性无关子空间族的子族也是线性无关的。

假设 $\mathbb {W}$ 是线性无关的，并令 $W = W_1+W_2+\cdots + W_k$。如果对于 $\boldsymbol{x}_1 \in W_1, \boldsymbol{x}_2 \in W_2, \dots , \boldsymbol{x}_k \in W_k$，等式 $\boldsymbol{x}_1+\boldsymbol{x}_2+ \dots +\boldsymbol{x}_k = 0$ 成立，那么某些 $\boldsymbol{x}_i\ (1 \leqq i \leqq k)$ 必须为零。不妨设其为 $\boldsymbol{x}_1$，则有 $\boldsymbol{x}_2+ \dots +\boldsymbol{x}_k = 0$。接着，由于子族 $\{W_2,\dots ,W_k\}$ 是线性无关的，因此某些 $\boldsymbol{x}_i\ (2 \leqq i \leqq k)$ 也必须为零。重复此过程，我们发现所有 $\boldsymbol{x}_i$ 均为零。假设 $W$ 中的一个元素 $\boldsymbol{x}$ 有两种表示方式：
$$ \boldsymbol{x}\ =\ \boldsymbol{x}_1+\boldsymbol{x}_2+ \dots +\boldsymbol{x}_k\ =\ \boldsymbol{y}_1+\boldsymbol{y}_2+ \dots +\boldsymbol{y}_k $$
其中 $\boldsymbol{x}_i, \boldsymbol{y}_i \in W_i$ ($i = 1, 2, \dots , k$)，那么
$$ \left( \boldsymbol{x}_1-\boldsymbol{y}_1\right) +\left( \boldsymbol{x}_2-\boldsymbol{y}_2\right) + \dots + \left( \boldsymbol{x}_k-\boldsymbol{y}_k\right) \ =\ 0\. $$
根据上述讨论，可得对所有 $i$ 有 $\boldsymbol{x}_i=\boldsymbol{y}_i$。这意味着 $W$ 中的每个元素 $\boldsymbol{x}$ 都可以唯一地表示为 $\boldsymbol{x} = \boldsymbol{x}_1+\boldsymbol{x}_2+ \dots +\boldsymbol{x}_k$，其中 $\boldsymbol{x}_1 \in W_1, \boldsymbol{x}_2 \in W_2, \dots , \boldsymbol{x}_k \in W_k$。我们称 $W$ 为 $W_1, W_2, \dots , W_k$（或 $\mathbb {W}$）的*直和*，并记为 $W_1\,\oplus \,W_2\,\oplus \,\cdots \,\oplus \,W_k$。

### 习题 3.7
对于 $V$ 的非零子空间 $W_1, W_2$，证明以下命题等价：

1.  (1) $\left\{ W_1, W_2\right\}$ 是线性无关的。
2.  (2) $W_1 + W_2$ 中的任意元素 $\boldsymbol{x}$ 都可以唯一地表示为 $\boldsymbol{x} = \boldsymbol{x}_1 + \boldsymbol{x}_2$，其中 $\boldsymbol{x}_1 \in W_1$ 且 $\boldsymbol{x}_2 \in W_2$。
3.  (3) $W_1\cap W_2=\left\{ \boldsymbol{0}\right\}$。

### 例 3.1
在三维空间 $\mathbb {R}³$ 中，一个一维子空间 $L$（过原点的直线）和一个二维子空间 $P$（过原点的平面）是线性无关的，当且仅当它们仅相交于原点。如果 $L$ 位于 $P$ 上，则它们是线性相关的。任意两个平面永远不可能是线性无关的，因为它们的交集至少是一维的。



设 *V* 和 *W* 是域 $\mathbb {K}$ 上的线性空间。我们在直积 $V \times W = \bigl \{\left( \boldsymbol{v}, \boldsymbol{w}\right) \bigm |\boldsymbol{v} \in V, \boldsymbol{w} \in W \bigr \}$ 上定义加法和标量乘法如下：
$$
\begin{aligned}
\left( \boldsymbol{v}_1, \boldsymbol{w}_1\right) +\left( \boldsymbol{v}_2, \boldsymbol{w}_2\right) &{\mathop {=}\limits ^\textrm{def}}\left( \boldsymbol{v}_1+\boldsymbol{v}_2, \boldsymbol{w}_1+\boldsymbol{w}_2\right) \!,\\
a\left( \boldsymbol{v}, \boldsymbol{w}\right) &{\mathop {=}\limits ^\textrm{def}}\left( a\boldsymbol{v}, a\boldsymbol{w}\right)
\end{aligned}
$$
其中 $a\in \mathbb {K}$，$\boldsymbol{v},\boldsymbol{v}_1, \boldsymbol{v}_2\in V$ 且 $\boldsymbol{w},\boldsymbol{w}_1,\boldsymbol{w}_2\in W$。这样，$V\times W$ 就成为 $\mathbb {K}$ 上的一个线性空间。容易看出，$V' = \left\{ \left( \boldsymbol{v},\boldsymbol{0}\right) \bigm |\boldsymbol{v} \in V\right\} $ 和 $W' = \left\{ \left( \boldsymbol{0},\boldsymbol{w}\right) \bigm |\boldsymbol{w} \in W\right\} $ 是 $V\times W$ 的子空间，并且 $\left\{ V', W'\right\} $ 线性无关，$V' \cup W'$ 生成 $V\times W$，因此我们有 $V\times W = V\,'\oplus \,W'$。

**练习 3.8**

证明上述陈述的结果。

映射 $f_1: \boldsymbol{v} \mapsto \left( \boldsymbol{v},\boldsymbol{0}\right) $ 和 $f_2: \boldsymbol{w} \mapsto \left( \boldsymbol{0},\boldsymbol{w}\right) $ 分别是从 *V* 和 *W* 到 $V\times W$ 的单射，使得 $\textrm{range}\left( f_1\right) = V'$ 且 $\textrm{range}\left( f_2\right) = W'$。通过这些嵌入，我们将 $V'$ 与 *V* 等同，将 $W'$ 与 *W* 等同，并称 $V\times W = V\,'\oplus \,W'$ 为 *V* 和 *W* 的*直和*，记作 $V\oplus W$。^(⁴⁷) 我们将 $V\oplus W$ 的元素 $\left( \boldsymbol{v},\boldsymbol{w}\right) $ 表示为 $\boldsymbol{v}\oplus \boldsymbol{w}$，那么上述运算可以表示为
$$
\begin{aligned}
\left( \boldsymbol{v}_1\oplus \boldsymbol{w}_1\right) +\left( \boldsymbol{v}_2\oplus \boldsymbol{w}_2\right) = & {} \left( \boldsymbol{v}_1+\boldsymbol{v}_2\right) \oplus \left( \boldsymbol{w}_1+\boldsymbol{w}_2\right) \!,\\
a\left( \boldsymbol{v}\oplus \boldsymbol{w}\right) = & {} \left( a\boldsymbol{v}\right) \oplus \left( a\boldsymbol{w}\right) ,
\end{aligned}
$$
分别对应。当 $V = \mathbb {K}^m$ 且 $W = \mathbb {K}^n$ 时，$V \oplus W$ 通过映射
$$
\left( v_1, v_2, \dots , v_m\right) \oplus \left( w_1, w_2, \dots , w_n\right) \ \mapsto \ \left( v_1, v_2, \dots , v_m, w_1, w_2, \dots , w_n\right)
$$
与 $\mathbb {K}^{m+n}$ 线性同构，其中 $\left( v_1, v_2, \dots , v_m\right) \in V$ 且 $\left( w_1, w_2, \dots , w_n\right) \in W$。因此，向量的直和可以看作是向量的连接。

直和在 NumPy 中表示如下。
![](img/524968_1_En_3_Figr_HTML.png)

当我们使用 Python 的列表表示向量时，直和通过加法给出。实际上，这是列表的连接。当我们使用 NumPy 的数组（`ndarray`）表示向量时，两个数组的加法是逐分量的加法，要表示直和，我们使用 `concatenate` 函数。

另一方面，在 SymPy 中，直和表示如下。
![](img/524968_1_En_3_Figs_HTML.png)

对于列向量的直和使用 `col_join` 方法，对于行向量使用 `row_join`。

## 3.6 关于维数的注记

一个 *n* 维排列 $\bigl [a_{i_1i_2\cdots i_n}\bigr ]{}_{i_1=1}^{k_1}{}_{i_2=1}^{k_2}\cdots {}_{i_n=1}^{k_n}$ 使得元素 $a_{i_1i_2\cdots i_n}$ 对应于 *n* 维空间中的点 $\left( i_1,i_2,\dots ,i_n\right) $，换句话说，元素被排列在 *n* 维空间中（回顾第 1.​7 节）。一维排列是排成一行的元素序列，二维排列是元素在二维平面中垂直和水平排列的矩阵，三维排列是元素在三维空间中垂直、水平和深度方向排列的布局。

我们可以用 NumPy 中的数组来表示 *n* 维排列。在以下示例中，`A` 是一个一维数组（三维向量），`B` 是一个二维数组（2 乘 3 矩阵），`C` 是一个三维数组。我们可以将 `B` 视为由两个一维数组（三维向量）并排组成的数组，将 `C` 视为由两个二维数组（2 乘 2 矩阵）并排组成的数组。`B` 也可以被视为一个六维向量，同样地，`C` 被视为一个八维向量。当我们使用“维数”这个词时，需要注意我们关注的是什么。



# 4. 矩阵

**程序：** `dim.py`![](img/524968_1_En_3_Figt_HTML.png)让我们应用多维数组来观察多维正态分布。程序 `random2d.py` 在二维平面上绘制了服从二维正态分布的 10000 个点，程序 `random3d.py` 在三维空间中绘制了服从三维正态分布的 1000 个点。^(⁴⁸)

**程序：** `random2d.py`![](img/524968_1_En_3_Figu_HTML.png)

**第 4 行：** `P` 是一个形状为 `(1000, 2)` 的二维数组，可视为 1000 个二维向量排列而成，即 ![$$\left( x_1,y_1\right) $$](img/524968_1_En_3_Chapter_TeX_IEq386.png) , ![$$\left( x_2,y_2\right) $$](img/524968_1_En_3_Chapter_TeX_IEq387.png) , ..., ![$$\left( x_{1000},y_{1000}\right) $$](img/524968_1_En_3_Chapter_TeX_IEq388.png) 。

**第 5 行：** `plt.scatter` 是一个用于绘制二维散点图的函数。与之前使用 `plt.plot` 函数绘制图形的方式类似，我们必须向该函数的第一个参数提供序列 ![$$x_1,x_2,\dots ,x_{1000}$$](img/524968_1_En_3_Chapter_TeX_IEq389.png) ，向第二个参数提供序列 ![$$y_1,y_2,\dots ,y_{1000}$$](img/524968_1_En_3_Chapter_TeX_IEq390.png) 。将 `P` 视为一个 1000 行 2 列的矩阵，`P[:, 0]` 提取出矩阵第一列的数组 ![$$x_1,x_2,\dots ,x_{1000}$$](img/524968_1_En_3_Chapter_TeX_IEq391.png) ，而 `P[:, 1]` 提取出矩阵第二列的数组 ![$$y_1,y_2,\dots ,y_{1000}$$](img/524968_1_En_3_Chapter_TeX_IEq392.png) 。这是*切片*的一个具体用法。^(⁴⁹)

**程序：** `random3d.py`![](img/524968_1_En_3_Figv_HTML.png)

**第 7 行：** `P` 是一个形状为 `(1000, 3)` 的矩阵，可视为 1000 个三维向量的序列。

最后，让我们对无限维做一个补充说明。一个无限序列 ![$$ x_1,\,x_2,\dots ,x_n,\,\dots $$](img/524968_1_En_3_Chapter_TeX_Equ62.png) 写作 ![$$\left\{ x_n\right\} _{n=1}^\infty $$](img/524968_1_En_3_Chapter_TeX_IEq393.png) 。我们在无限序列上定义线性空间的结构如下：

*   （**向量和**）    ![$$\left\{ x_n\right\} _{n=1}^\infty +\left\{ y_n\right\} _{n=1}^\infty \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ x_n+y_n\right\} _{n=1}^\infty $$](img/524968_1_En_3_Chapter_TeX_IEq395.png) 。

*   （**标量乘法**）    ![$$a\left\{ x_n\right\} _{n=1}^\infty \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ ax_n\right\} _{n=1}^\infty $$](img/524968_1_En_3_Chapter_TeX_IEq396.png) 。

*   （**零向量**）   序列 ![$$0,\,0, \dots ,\,0,\dots $$](img/524968_1_En_3_Chapter_TeX_IEq397.png) 。

*   （**逆向量**）    ![$$-\left\{ x_n\right\} _{n=1}^\infty {\mathop {=}\limits ^\textrm{def}}\left\{ -x_n\right\} _{n=1}^\infty $$](img/524968_1_En_3_Chapter_TeX_IEq398.png) 。

考虑如下二维排列的无限个数（无限矩阵）：
![$$ \begin{array}{lllllll} 1,\ {} &amp;{}0,\ {} &amp;{}0,\ {} &amp;{}\dots ,\ {} &amp;{}0,\ {} &amp;{}\cdots \\ 0,&amp;{}1,&amp;{}0,&amp;{}\dots ,&amp;{}0,&amp;{}\cdots \\ 0,&amp;{}0,&amp;{}1,&amp;{}\dots ,&amp;{}0,&amp;{}\cdots \\ \vdots &amp;{}\vdots &amp;{}\vdots &amp;{}\ddots &amp;{}\vdots &amp;{}\\ 0,&amp;{}0,&amp;{}0,&amp;{}\dots ,&amp;{}1,&amp;{}\cdots \\ \vdots &amp;{}\vdots &amp;{}\vdots &amp;{}\ddots &amp;{}\vdots &amp;{}\\ \end{array} $$](img/524968_1_En_3_Chapter_TeX_Equ63.png)。令 ![$$\boldsymbol{e}_1$$](img/524968_1_En_3_Chapter_TeX_IEq399.png) 为上述矩阵第一行的无限序列，![$$\boldsymbol{e}_2$$](img/524968_1_En_3_Chapter_TeX_IEq400.png) 为第二行的无限序列，![$$\boldsymbol{e}_3$$](img/524968_1_En_3_Chapter_TeX_IEq401.png) 为第三行的无限序列，依此类推。也就是说，![$$\boldsymbol{e}_n$$](img/524968_1_En_3_Chapter_TeX_IEq402.png) 是一个无限序列，其中只有第 *n* 项为 1，其余所有项均为 0。容易看出，![$$\boldsymbol{e}_n$$](img/524968_1_En_3_Chapter_TeX_IEq403.png) 不能表示为 ![$$\left\{ \boldsymbol{e}_1,\boldsymbol{e}_2,\dots ,\boldsymbol{e}_{n-1}\right\} $$](img/524968_1_En_3_Chapter_TeX_IEq404.png) 的线性组合。因此，对于任意 ![$$n\in \mathbb {N}$$](img/524968_1_En_3_Chapter_TeX_IEq406.png) ，![$$\left\{ \boldsymbol{e}_1,\boldsymbol{e}_2,\dots ,\boldsymbol{e}_n\right\} $$](img/524968_1_En_3_Chapter_TeX_IEq405.png) 是线性无关的。因此，所有无限序列的空间是一个无限维线性空间。

你可能认为任何无限序列 ![$$\left\{ x_n\right\} _{n=1}^\infty $$](img/524968_1_En_3_Chapter_TeX_IEq407.png) 都可以写成 ![$$x_1\boldsymbol{e}_1+x_2\boldsymbol{e}_2+x_3\boldsymbol{e}_3+\cdots +x_n\boldsymbol{e}_n+\cdots =\displaystyle {\sum _{n=1}^\infty x_n\boldsymbol{e}_n}$$](img/524968_1_En_3_Chapter_TeX_IEq408.png) ；然而，在线性空间中并未定义向量的无限求和。为了处理这样的无限和，我们需要阐明向量的极限是什么。

所有关于 *x* 的多项式集合也是一个无限维线性空间，因为对于任意 ![$$n\in \mathbb {N}$$](img/524968_1_En_3_Chapter_TeX_IEq409.png) ，![$$\left\{ 1,\, x,\, x²,\, x³,\,\dots ,\, x^n\right\} $$](img/524968_1_En_3_Chapter_TeX_IEq410.png) 是线性无关的。泰勒展开是多项式的无限和，但它并非一次性相加无限多项。我们也必须将其视为一个极限。

脚注 123456789101112131415© 作者，根据 Springer Nature Singapore Pte Ltd. 2023 的独家许可。M. Tsukada 等。《Python 线性代数》Springer 数学与技术本科教材系列[`doi.org/10.1007/978-981-99-2951-1_4`](https://doi.org/10.1007/978-981-99-2951-1_4)



Makoto Tsukada^(1  ), Yuji Kobayashi^(2  ), Hiroshi Kaneko^(2  ), Sin-Ei Takahasi^(2  ), Kiyoshi Shirayanagi^(3  ) and Masato Noguchi^(3  )

(1)东邦大学信息科学系，日本千叶县船桥市
(2)数学与游戏实验室，日本千叶县船桥市
(3)东邦大学信息科学系，日本千叶县船桥市

Makoto Tsukada（通讯作者）
Email: tsukada@is.sci.toho-u.ac.jp
Yuji Kobayashi
Email: kobayasi@is.sci.toho-u.ac.jp
Hiroshi Kaneko
Email: kaneko@is.sci.toho-u.ac.jp
Sin-Ei Takahasi
Email: sin_ei1@yahoo.co.jp
Kiyoshi Shirayanagi
Email: kiyoshi.shirayanagi@is.sci.toho-u.ac.jp
Masato Noguchi
Email: masato.noguchi@is.sci.toho-u.ac.jp

在本章中，我们将学习线性映射的矩阵表示，以及通过表示自然定义的矩阵运算。线性代数的主要主题是“为矩阵表示选择合适的基以使其简化”和“寻找不依赖于基选择的线性映射性质”。

我们介绍两个现在已成为 Python 标准的库：用于数值计算的 NumPy 和用于符号计算的 SymPy。我们需要根据问题选择性地使用它们。

## 4.1 矩阵运算

我们考虑一个`m \times n`矩阵
$$
\boldsymbol{A}\ =\ \left[ \begin{array}{cccc} a_{11}&{}a_{12}&{}\cdots &{}a_{1n}\\ a_{21}&{}a_{22}&{}\cdots &{}a_{2n}\\ \vdots &{}\vdots &{}&{}\vdots \\ a_{m1}&{}a_{m2}&{}\cdots &{}a_{mn}\\ \end{array}\right]
$$
它是`\mathbb {K}`元素的二维排列。从中依次取出列`\boldsymbol{a}_1,\,\boldsymbol{a}_2,\,\cdots ,` `\boldsymbol{a}_n`，我们将其写为`\boldsymbol{A}=\left[ \begin{array}{cccc}\boldsymbol{a}_1&\boldsymbol{a}_2&\cdots &\boldsymbol{a}_n\end{array}\right]`。位于第*i*行和第*j*列交叉处的条目`a_{ij}`称为`\boldsymbol{A}`的(*i*, *j*)-*元素*。特别地，具有相同行数和列数的`\left( n, n\right)`形状的矩阵称为*阶*为*n*的*方阵*，其`\left( i,i\right)`-元素`a_{ii}`（`i=1,2,\dots ,n`）称为*对角元素*。如果方阵中除对角元素外的所有元素都为零，则称为*对角矩阵*。两个矩阵`\boldsymbol{A}`和`\boldsymbol{B}`相等当且仅当它们具有相同的形状且对应元素相等。

对于矩阵计算，我们使用 Python 中的 NumPy 数组作为标准。

![](img/524968_1_En_4_Figa_HTML.png)
![](img/524968_1_En_4_Figb_HTML.png)

矩阵`\boldsymbol{A}=\left[ \begin{array}{cccc} \,1\,&{}\,2\,&{}\,3\,\\ 4&{}5&{}6\\ \end{array}\right]`由嵌套列表表示。请注意，列表仅表示矩阵元素的排列，因此为了将其用于本章后面描述的各种矩阵计算，我们需要自己实现它们。

![](img/524968_1_En_4_Figc_HTML.png)
![](img/524968_1_En_4_Figd_HTML.png)

将列表`A`转换^(⁵⁰)为数组，并将此数组再次命名为`A`。如果没有这个赋值，`A`仍然是一个列表。

![](img/524968_1_En_4_Fige_HTML.png)
![](img/524968_1_En_4_Figf_HTML.png)

函数`print`输出矩阵。

![](img/524968_1_En_4_Figg_HTML.png)
![](img/524968_1_En_4_Figh_HTML.png)

使用方法`tolist`从数组创建列表。

![](img/524968_1_En_4_Figi_HTML.png)
![](img/524968_1_En_4_Figj_HTML.png)

复制`A`，创建另一个具有相同内容的数组`B`。另一方面，`B = A`意味着`A`和`B`指向同一个对象，`A`的元素更改也会反映在`B`中。^(⁵¹) 这是因为数组是可变对象。

![](img/524968_1_En_4_Figk_HTML.png)
![](img/524968_1_En_4_Figl_HTML.png)
![](img/524968_1_En_4_Figm_HTML.png)
![](img/524968_1_En_4_Fign_HTML.png)
![](img/524968_1_En_4_Figo_HTML.png)
![](img/524968_1_En_4_Figp_HTML.png)

`A == B`比较数组并返回逐分量比较的布尔值数组。方法`all`判断矩阵的相等性。如果所有比较的布尔值都为`True`，则此方法返回`True`，而方法`any`如果至少有一个值为`True`则返回`True`。

### 练习 4.1

观察在上面的对话中，如果将`In[4]`中的`A.tolist`替换为`list(A)`会发生什么。此外，观察如果将`In[5]`中的`B = A.copy()`替换为`B = A`，结果会如何变化。



当我们以列形式书写向量 ![$$\vec {x} \in \mathbb {K}^n$$](img/524968_1_En_4_Chapter_TeX_IEq15.png) 时，即 ![$$\boldsymbol{x}=\left[ \begin{array}{cccc} x_1\\ x_2\\ \vdots \\ x_n\\ \end{array}\right] $$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_IEq16.png)，它是一个形状为 ![$$\left( n,1\right) $$](img/524968_1_En_4_Chapter_TeX_IEq17.png) 的矩阵，被称为*列向量*。另一方面，形状为 ![$$\left( 1,n\right) $$](img/524968_1_En_4_Chapter_TeX_IEq19.png) 的矩阵 ![$$\bigl [\,x_1\ \,x_2\ \,\cdots \ \,x_n\,\bigr ]$$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_IEq18.png) 被称为*行向量*。在 NumPy 中，它们的处理方式如下。

![](img/524968_1_En_4_Figq_HTML.png)![](img/524968_1_En_4_Figr_HTML.png)![](img/524968_1_En_4_Figs_HTML.png)![](img/524968_1_En_4_Figt_HTML.png)![](img/524968_1_En_4_Figu_HTML.png)![](img/524968_1_En_4_Figv_HTML.png)![](img/524968_1_En_4_Figw_HTML.png)![](img/524968_1_En_4_Figx_HTML.png)![](img/524968_1_En_4_Figy_HTML.png)![](img/524968_1_En_4_Figz_HTML.png)![](img/524968_1_En_4_Figaa_HTML.png)![](img/524968_1_En_4_Figab_HTML.png)

向量 `(1, 2, 3)` 表示为 `Out[1]` 中的形式。另一方面，行向量 ![$$\bigl [\,1\ \,2\ \,3\,\bigr ]$$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_IEq20.png) 表示为 `Out[2]` 中的形式，列向量 ![$$\left[ \begin{array}{cccc} \,1\,\\ 2\\ 3\\ \end{array}\right] $$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_IEq21.png) 表示为 `Out[3]` 中的形式（或表示为 `array([[1], [2], [3]])`）。这些可以通过数组的 `reshape` 方法相互转换，如 `In[2]`、`In[3]` 和 `In[4]` 所示。然而，需要注意的是，通过 `reshape` 方法转换时，每种表达式中的对应元素指向的是同一个对象。^(⁵²) 例如，如 `Out[5]` 和 `Out[6]` 所示，如果 `A` 中的某个元素被更改，则 `B`、`C` 和 `D` 中的对应元素也会受到影响。如果我们想避免这种影响，就需要将 `B`、`C` 和 `D` 创建为重塑后数组的副本。

所有形状为 (*m*, *n*) 且元素属于 ![$$\mathbb {K}$$](img/524968_1_En_4_Chapter_TeX_IEq23.png) 的矩阵的集合 ![$$M_\mathbb {K}(m,n)$$](img/524968_1_En_4_Chapter_TeX_IEq22.png) 构成一个在 ![$$\mathbb {K}$$](img/524968_1_En_4_Chapter_TeX_IEq24.png) 上的线性空间。对于两个形状为 ![$$\left( m,n\right) $$](img/524968_1_En_4_Chapter_TeX_IEq27.png) 的矩阵 ![$$\boldsymbol{A}=\bigl [\begin{array}{cccc}\boldsymbol{a}_1&\boldsymbol{a}_2&\cdots &\boldsymbol{a}_n\end{array}\bigr ]$$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_IEq25.png) 和 ![$$\boldsymbol{B}=\bigl [\begin{array}{cccc}\boldsymbol{b}_1&\boldsymbol{b}_2&\cdots &\boldsymbol{b}_n\end{array}\bigr ]$$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_IEq26.png)，以及 ![$$c\in \mathbb {K}$$](img/524968_1_En_4_Chapter_TeX_IEq28.png)，定义

![$$\begin{aligned} \boldsymbol{A}+\boldsymbol{B}&{\mathop {=}\limits ^\textrm{def}}\left[ \begin{array}{cccc}\boldsymbol{a}_1+\boldsymbol{b}_1&\boldsymbol{a}_2+\boldsymbol{b}_2&\cdots &\boldsymbol{a}_n+\boldsymbol{b}_n\end{array}\right] \\ c\boldsymbol{A}&{\mathop {=}\limits ^\textrm{def}}\left[ \begin{array}{cccc}c\boldsymbol{a}_1&c\boldsymbol{a}_2&\cdots &c\boldsymbol{a}_n\end{array}\right] \!. \end{aligned}$$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_Equ2.png)

也就是说，向量加法是通过将每对对应元素相加来定义的，标量乘法是通过将每个元素乘以相同的标量来定义的。扮演零向量角色的矩阵是一个所有元素都为 0 的矩阵。我们称这个矩阵为*零矩阵*。逆向量的矩阵是通过反转所有元素的符号得到的。^(⁵³)

在 NumPy 中，矩阵的加法和标量乘法以通常的方式表示。将 `A` 和 `B` 定义为数组。如果我们让 `A` 和 `B` 是列表，后续的计算将无法进行。

![](img/524968_1_En_4_Figac_HTML.png)![](img/524968_1_En_4_Figad_HTML.png)

计算矩阵和。

![](img/524968_1_En_4_Figae_HTML.png)![](img/524968_1_En_4_Figaf_HTML.png)

计算标量乘法。我们也可以计算 `A * 2` 和 `A / 2`。我们也可以计算 `A * B`，^(⁵⁴) 但这与我们将在第 4.3 节中考虑的矩阵乘积不同。

![](img/524968_1_En_4_Figag_HTML.png)![](img/524968_1_En_4_Figah_HTML.png)![](img/524968_1_En_4_Figai_HTML.png)![](img/524968_1_En_4_Figaj_HTML.png)

将 `A` 乘以 0 得到零矩阵。将 `A` 乘以 ![$$-1$$](img/524968_1_En_4_Chapter_TeX_IEq30.png) 得到对应于逆向量的矩阵。

### 练习 4.2

以下程序以 LaTeX 数学模式代码的形式输出一个矩阵计算问题。^(⁵⁵) 对获得的 TeX 代码进行排版，我们得到图 4.1。通过更改种子 2021 创建另一个问题并求解。

**程序：** `latex1.py`

![](img/524968_1_En_4_Figak_HTML.png)![](img/524968_1_En_4_Figal_HTML.png)![](img/524968_1_En_4_Fig1_HTML.png)

图 4.1

使用附录中的 [template.​tex](https://doi.org/10.1007/978-981-99-2951-1) 模板生成的无边距 LaTeX 输出图像

以下是答案。

![](img/524968_1_En_4_Figam_HTML.png)![](img/524968_1_En_4_Figan_HTML.png)

## 4.2 矩阵与线性映射

对于给定的线性映射 ![$$\boldsymbol{f}:V\rightarrow W$$](img/524968_1_En_4_Chapter_TeX_IEq31.png)，不可能彻底研究所有满足 ![$$\boldsymbol{y}=\boldsymbol{f}\left( \boldsymbol{x}\right) $$](img/524968_1_En_4_Chapter_TeX_IEq33.png) 的 ![$$\boldsymbol{y}\in W$$](img/524968_1_En_4_Chapter_TeX_IEq32.png)，其中 ![$$\boldsymbol{x}\in V$$](img/524968_1_En_4_Chapter_TeX_IEq34.png)。^(⁵⁶) 如果我们能像通常数字情况下的 ![$$y = ax+b$$](img/524968_1_En_4_Chapter_TeX_IEq37.png) 那样，用一个关于 ![$$\boldsymbol{x}$$](img/524968_1_En_4_Chapter_TeX_IEq36.png) 的公式来表示关系 ![$$\boldsymbol{y} = \boldsymbol{f}\left( \boldsymbol{x}\right) $$](img/524968_1_En_4_Chapter_TeX_IEq35.png)，那将是很方便的。让我们考虑这样一种方法。



设 `V` 和 `W` 是域 $\mathbb {K}$ 上的线性空间，维数分别为 `n` 和 `m`，并设 $X = \left\{ \boldsymbol{v}_1,\boldsymbol{v}_2,\dots ,\boldsymbol{v}_n\right\}$ 和 $Y = \left\{ \boldsymbol{w}_1,\boldsymbol{w}_2,\dots ,\boldsymbol{w}_m\right\}$ 分别是它们的基。由于 $\boldsymbol{f}\left( \boldsymbol{v}_1\right) \!, \boldsymbol{f}\left( \boldsymbol{v}_2\right) \!,\dots , \boldsymbol{f}\left( \boldsymbol{v}_n\right)$ 是 `W` 中的向量，而 `Y` 是 `W` 的一个基，我们可以写出
$$
\begin{aligned}
\boldsymbol{f}\left( \boldsymbol{v}_1\right) = & {} a_{11}\boldsymbol{w}_1+a_{21}\boldsymbol{w}_2+\cdots +a_{m1}\boldsymbol{w}_m\\
\boldsymbol{f}\left( \boldsymbol{v}_2\right) = & {} a_{12}\boldsymbol{w}_1+a_{22}\boldsymbol{w}_2+\cdots +a_{m2}\boldsymbol{w}_m\\
&\vdots &\\
\boldsymbol{f}\left( \boldsymbol{v}_n\right) = & {} a_{1n}\boldsymbol{w}_1+a_{2n}\boldsymbol{w}_2+\cdots +a_{mn}\boldsymbol{w}_m
\end{aligned}
$$
其中 $a_{ij} \in \mathbb {K}$。这里，
$$
\boldsymbol{a}_1\,{\mathop {=}\limits ^\textrm{def}}\,\left[ \begin{array}{cccc} a_{11}\\ a_{21}\\ \vdots \\ a_{m1}\\ \end{array}\right] \!,\quad \boldsymbol{a}_2\,{\mathop {=}\limits ^\textrm{def}}\,\left[ \begin{array}{cccc} a_{12}\\ a_{22}\\ \vdots \\ a_{m2}\\ \end{array}\right] \!,\quad \dots \quad ,\quad \boldsymbol{a}_n\,{\mathop {=}\limits ^\textrm{def}}\,\left[ \begin{array}{cccc} a_{1n}\\ a_{2n}\\ \vdots \\ a_{mn}\\ \end{array}\right]
$$
分别是 $\boldsymbol{f}\left( \boldsymbol{v}_1\right) \!,\boldsymbol{f}\left( \boldsymbol{v}_2\right) \!, \dots ,\boldsymbol{f}\left( \boldsymbol{v}_n\right)$ 在基 `Y` 下的表示。对于 $\boldsymbol{x} \in V$，令 $\boldsymbol{y}=\boldsymbol{f}\left( \boldsymbol{x}\right)$。令 $\vec {x}=\left( x_1,x_2,\dots ,x_n\right) \in \mathbb {K}^n$ 是 $\boldsymbol{x}$ 在基 `X` 下的表示，$\vec {y}=\left( y_1,y_2,\dots ,y_m\right) \in \mathbb {K}^m$ 是 $\boldsymbol{y}$ 在基 `Y` 下的表示，即，
$$
\boldsymbol{x}\,=\,x_1\boldsymbol{v}_1+x_2\boldsymbol{v}_2+\cdots +x_n\boldsymbol{v}_n,\qquad \boldsymbol{y}\,=\,y_1\boldsymbol{w}_1+y_2\boldsymbol{w}_2+\cdots +y_m\boldsymbol{w}_m.
$$
那么，我们有
$$
\begin{aligned}
y_1\boldsymbol{w}_1+y_2\boldsymbol{w}_2+\cdots +y_m\boldsymbol{w}_m=&\boldsymbol{f}\left( x_1\boldsymbol{v}_1+x_2\boldsymbol{v}_2+\cdots +x_n\boldsymbol{v}_n\right) \\
\,=\,&x_1\boldsymbol{f}\left( \boldsymbol{v}_1\right) +x_2\boldsymbol{f}\left( \boldsymbol{v}_2\right) +\cdots +x_n\boldsymbol{f}\left( \boldsymbol{x}_n\right) \\
\,=\,&\left( a_{11}x_1+a_{12}x_2+\cdots +a_{1n}x_n\right) \boldsymbol{w}_1\\
&\ +\ \left( a_{21}x_1+a_{22}x_2+\cdots +a_{2n}x_n\right) \boldsymbol{w}_2\\
&\ \vdots \\
&\ +\ \left( a_{m1}x_1+a_{m2}x_2+\cdots +a_{mn}x_n\right) \boldsymbol{w}_m.
\end{aligned}
$$
由 `Y` 的线性无关性，我们得到
$$
\left[ \begin{array}{cccc} y_1\\ y_2\\ \vdots \\ y_m\\ \end{array}\right] \ =\ \left[ \begin{array}{cccc} a_{11}x_1+a_{12}x_2+\cdots +a_{1n}x_n\\ a_{21}x_1+a_{22}x_2+\cdots +a_{2n}x_n\\ \vdots \\ a_{m1}x_1+a_{m2}x_2+\cdots +a_{mn}x_n\\ \end{array}\right] \!.
$$
因此，通过定义矩阵
$$
\begin{aligned}
\boldsymbol{A}{\mathop {=}\limits ^\textrm{def}}\left[ \begin{array}{cccc}\boldsymbol{a}_1&\boldsymbol{a}_2&\cdots &\boldsymbol{a}_n\end{array}\right]
\end{aligned}
$$
以及矩阵 $\boldsymbol{A}$ 与列向量 $\vec {x}$ 的乘积^(⁵⁷)
$$
\boldsymbol{A}\vec {x}\ {\mathop {=}\limits ^\textrm{def}}\ x_1\boldsymbol{a}_1 + x_2\boldsymbol{a}_2 + \cdots + x_n\boldsymbol{a}_n,
$$
我们可以将上述方程表示为
$$
\vec {y}\ =\ \boldsymbol{A}\vec {x}.
$$
我们称这个方程为 $\boldsymbol{y}=\boldsymbol{f}\left( \boldsymbol{x}\right)$（或线性映射 $\boldsymbol{f}$）的*矩阵表示*。此外，我们称此方程中的矩阵 $\boldsymbol{A}$ 为 $\boldsymbol{f}$ 的矩阵表示（或*表示矩阵*）。

总之，对于给定的 $\boldsymbol{x}\in V$，我们可以按如下步骤计算 $\boldsymbol{y}=\boldsymbol{f}\left( \boldsymbol{x}\right)$：

1.  分别给出 `V` 和 `W` 的基 $\left\{ \boldsymbol{v}_1,\boldsymbol{v}_2,\dots ,\boldsymbol{v}_n\right\}$ 和 $\left\{ \boldsymbol{w}_1,\boldsymbol{w}_2,\dots ,\boldsymbol{w}_m\right\}$。

2.  对于每个 $j=1,2,\dots ,n$，得到 $\boldsymbol{f}\left( \boldsymbol{v}_j\right)$ 在基 $\left\{ \boldsymbol{w}_1,\boldsymbol{w}_2,\dots ,\boldsymbol{w}_m\right\}$ 下的表示 $\boldsymbol{a}_j$。

3.  得到 $\boldsymbol{x}\in V$ 在基 $\left\{ \boldsymbol{v}_1,\boldsymbol{v}_2,\dots ,\boldsymbol{v}_n\right\}$ 下的表示 $\vec {x}\in \mathbb {K}^n$。

4.  令 $\boldsymbol{A}=\bigl [\begin{array}{cccc}\boldsymbol{a}_1&\boldsymbol{a}_2&\cdots &\boldsymbol{a}_n\end{array}\bigr ]$，计算 $\vec {y}=\boldsymbol{A}\vec {x}$。

5.  我们有 $\boldsymbol{y}=y_1\boldsymbol{w}_1+y_2\boldsymbol{w}_2+\cdots +y_m\boldsymbol{w}_m$，其中 $\vec {y}=\left( y_1,y_2,\dots ,y_m\right)$。



我们考虑 $V=\mathbb {K}^n$ 和 $W=\mathbb {K}^m$ 的标准基。设 $\boldsymbol{f}:V\rightarrow W$ 是一个线性映射，$\boldsymbol{A}$ 是其表示矩阵。设 $\boldsymbol{x} \in V$，且 $\boldsymbol{y} = \boldsymbol{f}(\boldsymbol{x})$。那么，如第 3.​3 节所述，$\boldsymbol{x}$ 和 $\boldsymbol{y}$ 的表示就是它们自身 $\boldsymbol{x}$ 和 $\boldsymbol{y}$。因此，$\boldsymbol{y} = \boldsymbol{Ax}$ 成立。反之，对于任意 $(m,n)$-矩阵 $\boldsymbol{A}$，由 $\boldsymbol{f}\left( \boldsymbol{x}\right) {\mathop {=}\limits ^\textrm{def}}\boldsymbol{Ax}$ ($\boldsymbol{x}\in V)$ 定义的映射 $\boldsymbol{f}:V\rightarrow W$ 是一个线性映射，且 $\boldsymbol{f}$ 的表示矩阵就是 $\boldsymbol{A}$ 本身。这样，形状为 $(m,n)$ 的矩阵与从 $V$ 到 $W$ 的线性映射之间就建立了一一对应关系。此外，由于
$$
\begin{aligned} \left( a\boldsymbol{A}+b\boldsymbol{B}\right) \boldsymbol{x}&=\left[ \begin{array}{cccc} a\boldsymbol{a}_1+b\boldsymbol{b}_1&a\boldsymbol{a}_2+b\boldsymbol{b}_2&\cdots &a\boldsymbol{a}_n+b\boldsymbol{b}_n \end{array}\right] \boldsymbol{x}\\ &=x_1\left( a\boldsymbol{a}_1+b\boldsymbol{b}_1\right) +x_2\left( a\boldsymbol{a}_2+b\boldsymbol{b}_2\right) +\cdots +x_n\left( a\boldsymbol{a}_n+b\boldsymbol{b}_n\right) \\ &=a\left( x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n\right) +b\left( x_1\boldsymbol{b}_1+x_2\boldsymbol{b}_2+\cdots +x_n\boldsymbol{b}_n\right) \ \ \ \ \ \ \\ &=a\left( \bigl [\begin{array}{cccc} \boldsymbol{a}_1&\boldsymbol{a}_2&\cdots &\boldsymbol{a}_n \end{array}\bigr ]\,\boldsymbol{x}\right) +b\left( \bigl [\begin{array}{cccc} \boldsymbol{b}_1&\boldsymbol{b}_2&\cdots &\boldsymbol{b}_n \end{array}\bigr ]\,\boldsymbol{x}\right) \\ &=a\left( \boldsymbol{Ax}\right) +b\left( \boldsymbol{Bx}\right) \!, \end{aligned}
$$
矩阵的线性组合恰好对应于相应线性映射的线性组合。这意味着，将线性映射 $\boldsymbol{f}$ 映射到其表示矩阵 $\boldsymbol{A}$ 的映射，是从从 $\mathbb {K}^n$ 到 $\mathbb {K}^m$ 的线性映射构成的线性空间 $L(\mathbb {K}^n, \mathbb {K}^m)$ 到形状为 $(m, n)$ 的矩阵构成的线性空间 $M_\mathbb {K}(m,n)$ 的一个线性同构。

### 习题 4.3

设 $V=\mathbb {K}^n$ 和 $W=\mathbb {K}^m$，$\boldsymbol{f}: V \rightarrow W$ 是一个线性映射，$\boldsymbol{A} = \big [ \boldsymbol{a}_1\ \boldsymbol{a}_2\ \cdots \ \boldsymbol{a}_n \big ]$ 是 $\boldsymbol{f}$ 在标准基下的表示矩阵。证明以下命题：

1.  (1) $\boldsymbol{f}$ 是满射当且仅当 $\{ \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n \}$ 生成 $W$。

2.  (2) $\boldsymbol{f}$ 是单射当且仅当 $\{ \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n \}$ 线性无关。

3.  (3) $\boldsymbol{f}$ 是双射当且仅当 $\{ \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n \}$ 是 $W$ 的一个基。



练习 4.4

生成 1000 个服从二维标准正态分布的向量，并将它们分别乘以矩阵 (1) 或 (2)，然后将这些向量作为点显示在平面上。使用矩阵 (3) 或 (4) 对三维标准正态分布进行类似的实验。

$$ (1)\ \left[ \begin{array}{cccc} 1&{}2\\ 2&{}3\\ \end{array}\right] \qquad (2)\ \left[ \begin{array}{cccc} 1&{}2\\ 2&{}4\\ \end{array}\right] \qquad (3)\ \left[ \begin{array}{cccc} 1&{}2&{}3\\ 2&{}3&{}4\\ 3&{}4&{}5\\ \end{array}\right] \qquad (4)\ \left[ \begin{array}{cccc} 1&{}2&{}3\\ 2&{}3&{}1\\ 3&{}1&{}2\\ \end{array}\right] $$

设 *V* 是由所有次数不超过 3 的实系数 *x* 多项式构成的线性空间，*W* 是由所有次数不超过 2 的多项式构成的线性空间。考虑 *V* 的基 $$\left\{ 1,x,x²,x³\right\} $$ 和 *W* 的基 $$\left\{ 1,x,x²\right\} $$。多项式 $$a_3x³+a_2x²+a_1x+a_0 \in V$$ 的表示为 $$\left( a_0,a_1,a_2,a_3\right) \in \mathbb {R}⁴$$。求导运算 $$\dfrac{d}{dx}$$ 是从 *V* 到 *W* 的一个线性映射。因为这个线性映射将 *V* 的基映射为

$$ {\left\{ \begin{array}{ll} 1&{}\ \mapsto \quad 0+0x+0x²,\\ x&{}\ \mapsto \quad 1+0x+0x²,\\ x²&{}\ \mapsto \quad 0+2x+0x²,\\ x³&{}\ \mapsto \quad 0+0x+3x², \end{array}\right. } $$

所以求导运算的矩阵表示

$$ b_2x²+b_1x+b_0\ =\ \dfrac{d}{dx}\left( a_3x³+a_2x²+a_1x+a_0\right) $$

由下式给出

$$ \left[ \begin{array}{cccc} b_0\\ b_1\\ b_2\\ \end{array}\right] \ =\ \left[ \begin{array}{cccc} 0&{}1&{}0&{}0\\ 0&{}0&{}2&{}0\\ 0&{}0&{}0&{}3\\ \end{array}\right] \left[ \begin{array}{cccc} a_0\\ a_1\\ a_2\\ a_3\\ \end{array}\right] \!. $$

练习 4.5

设 *V* 是由所有次数不超过 4 的 *x* 多项式构成的线性空间，*W* 是由所有次数不超过 2 的多项式构成的线性空间。求二阶导数 $$\dfrac{d²}{dx²}$$（它是从 *V* 到 *W* 的线性映射）在 *V* 的基 $$\{1, x, x², x³, x⁴\}$$ 和 *W* 的基 $$\{1, x, x²\}$$ 下的矩阵表示。

在 NumPy 中，我们有用于执行矩阵与向量乘积运算的 `dot` 函数或数组的 `dot` 方法。让我们学习如何使用它们。

在使用数组的 `dot` 方法时，我们不需要导入 `dot` 函数。通常，如果我们导入了一个类的名称，就可以使用该类的所有方法。此外，即使我们只导入了 `dot` 而没有导入 `array`，我们也可以执行 `dot` 运算，并且 `y` 可以被定义为一个数组。`dot` 函数计算矩阵 $$\left[ \begin{array}{cccc} \,1\,&{}\,2\,\\ 3&{}4\\ \end{array}\right] $$ 和向量 $$\left( 5,6\right) $$ 的乘积。实际参数可以是数组或列表，返回值是用数组表示的向量 $$\left( 17,39\right) $$。

将 `A` 定义为数组后，`dot` 方法执行相同的计算。

`dot` 方法计算矩阵与列向量的乘积，并返回用数组表示的列向量 $$\left[ \begin{array}{cccc} 17\\ 39\\ \end{array}\right] $$。`dot` 函数将给出相同的结果。

将平面 $$\mathbb {R}²$$ 绕原点逆时针旋转 $$\theta $$ 度的映射 $$\boldsymbol{f}$$ 是一个线性映射。让我们使用上面给出的步骤来描述这个线性映射。我们从一开始就将 $$\mathbb {R}²$$ 中的向量表示为列向量。

1.  我们选择 $$\mathbb {R}²$$ 中的标准基。
2.  我们有 $$\boldsymbol{f}\left( \left[ \begin{array}{c} 1\\ 0\\ \end{array}\right] \right) \ =\ \left[ \begin{array}{c} \cos \theta \\ \sin \theta \\ \end{array}\right] \!,\quad \boldsymbol{f}\left( \left[ \begin{array}{c} 0\\ 1\\ \end{array}\right] \right) \ =\ \left[ \begin{array}{c} -\sin \theta \\ \phantom {-}\cos \theta \\ \end{array}\right] $$。
3.  我们得到 $$\boldsymbol{f}$$ 的表示矩阵 $$\boldsymbol{A} = \left[ \begin{array}{cc} \cos \theta &{}-\sin \theta \\ \sin \theta &{}\phantom {-}\cos \theta \end{array}\right] $$。
4.  计算 $$\boldsymbol{y}=\boldsymbol{Ax}$$，其中 $$\boldsymbol{x} =\left[ \begin{array}{c}x\\ y\end{array}\right] $$。
5.  我们得到 $$\boldsymbol{y} =\left[ \begin{array}{c} x\cos \theta -y\sin \theta \\ x\sin \theta +y\cos \theta \end{array}\right] $$。

因此，点 $$\left( x,\,y\right) $$ 被映射到点 $$\left( x\cos \theta -y\sin \theta ,\,x\sin \theta +y\cos \theta \right) $$。这里得到的矩阵 $$\boldsymbol{A}$$ 被称为 $$\mathbb {R}²$$ 中绕原点旋转角度 $$\theta $$ 的*旋转矩阵*，其中逆时针方向被设为正方向。

以下程序使用旋转矩阵旋转平面上的图像。第 1.8 节中制作的文件 `mypict1.txt` 包含一个数组列表，这些数组表示以 Python 代码风格编写的二维向量。

**程序：** `mypict5.py`

**第 5 行：** `A` 是角度为 `t` 的旋转矩阵。

**第 7、8 行：** `P` 是从 `mypict1.txt` 读取的列表。



**第 10 行：** `Q` 是通过旋转 `P` 中的点得到的点列表。

**第 11、12 行：** 在坐标平面上绘制 `Q` 中的点。

**第 13 行：** 得到图 4.2。
![](img/524968_1_En_4_Fig2_HTML.png)

图 4.2

`mypict5.py` 的执行结果

### 练习 4.6

在标准基下，求下列各线性映射的表示矩阵：

1.  (1)

    从 ![$$\mathbb {K}²$$](img/524968_1_En_4_Chapter_TeX_IEq136.png) 到 ![$$\mathbb {K}³$$](img/524968_1_En_4_Chapter_TeX_IEq137.png) 的线性映射 ![$$\left( x,y\right) \mapsto \left( x+y,x,y\right) $$](img/524968_1_En_4_Chapter_TeX_IEq135.png)。

2.  (2)

    从 ![$$\mathbb {K}³$$](img/524968_1_En_4_Chapter_TeX_IEq139.png) 到 ![$$\mathbb {K}³$$](img/524968_1_En_4_Chapter_TeX_IEq140.png) 的线性映射 ![$$\left( x,y, z\right) \mapsto \left( x+y,y+z,x+z\right) $$](img/524968_1_En_4_Chapter_TeX_IEq138.png)。

## 4.3 线性映射的复合与矩阵的乘积

设 ![$$\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq141.png) 和 ![$$\boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq142.png) 分别是形状为 ![$$\left( l, m\right) $$](img/524968_1_En_4_Chapter_TeX_IEq143.png) 和 ![$$\left( m, n\right) $$](img/524968_1_En_4_Chapter_TeX_IEq144.png) 的矩阵，由下式给出：
![$$ \boldsymbol{A}\ =\ \left[ \begin{array}{cccc}\boldsymbol{a}_1&amp;\boldsymbol{a}_2&amp;\cdots &amp;\boldsymbol{a}_m\end{array}\right] \!,\qquad \boldsymbol{B}\ =\ \left[ \begin{array}{cccc}\boldsymbol{b}_1&amp;\boldsymbol{b}_2&amp;\cdots &amp;\boldsymbol{b}_n\end{array}\right] \!. $$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_Equ16.png)

设 ![$$\boldsymbol{g}$$](img/524968_1_En_4_Chapter_TeX_IEq145.png) 是将 ![$$\boldsymbol{x}\in \mathbb {K}^n$$](img/524968_1_En_4_Chapter_TeX_IEq146.png) 映射到 ![$$\boldsymbol{Bx}=\boldsymbol{y}\in \mathbb {K}^m$$](img/524968_1_En_4_Chapter_TeX_IEq147.png) 的线性映射，而 ![$$\boldsymbol{f}$$](img/524968_1_En_4_Chapter_TeX_IEq148.png) 是将 ![$$\boldsymbol{y}$$](img/524968_1_En_4_Chapter_TeX_IEq149.png) 映射到 ![$$\boldsymbol{Ay}=\boldsymbol{z}\in \mathbb {K}^l$$](img/524968_1_En_4_Chapter_TeX_IEq150.png) 的线性映射。复合映射 ![$$\boldsymbol{f}\circ \boldsymbol{g}:\boldsymbol{x}\mapsto \boldsymbol{z}$$](img/524968_1_En_4_Chapter_TeX_IEq151.png) 的矩阵表示由下式给出：
![$$\begin{aligned} \boldsymbol{z}\,=&amp;\,\,\boldsymbol{A}\left( \boldsymbol{Bx}\right) \\ =&amp;\,\,\boldsymbol{A}\left( x_1\boldsymbol{b}_1+x_2\boldsymbol{b}_2+\cdots +x_n\boldsymbol{b}_n\right) \\ =&amp;\,\,x_1\boldsymbol{Ab}_1+x_2\boldsymbol{Ab}_2+\cdots +x_n\boldsymbol{Ab}_n\\ =&amp;\,\,\bigl [\begin{array}{cccc}\boldsymbol{Ab}_1&amp;\boldsymbol{Ab}_2&amp;\cdots &amp;\boldsymbol{Ab}_n\end{array}\bigr ]\,\boldsymbol{x} \end{aligned}$$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_Equ17.png)
在 ![$$\mathbb {K}^n$$](img/524968_1_En_4_Chapter_TeX_IEq152.png) 和 ![$$\mathbb {K}^m$$](img/524968_1_En_4_Chapter_TeX_IEq153.png) 的标准基下。这里，我们定义 ![$$\boldsymbol{A}\boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq154.png) 为：
![$$ \boldsymbol{AB}\ {\mathop {=}\limits ^\textrm{def}}\ \left[ \begin{array}{cccc}\boldsymbol{Ab}_1&amp;\boldsymbol{Ab}_2&amp;\cdots &amp;\boldsymbol{Ab}_n\end{array}\right] \!, $$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_Equ18.png)
并称其为 ![$$\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq155.png) 和 ![$$\boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq156.png) 的*矩阵乘积*。于是，我们有
![$$ \left( \boldsymbol{AB}\right) \boldsymbol{x}\ =\ \boldsymbol{A}\left( \boldsymbol{Bx}\right) \!. $$](img/524968_1_En_4_Chapter_TeX_Equ19.png)
因此，![$$\boldsymbol{AB}$$](img/524968_1_En_4_Chapter_TeX_IEq157.png) 是表示矩阵分别为 ![$$\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq158.png) 和 ![$$\boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq159.png) 的线性映射的复合的表示矩阵。换言之，将矩阵视为线性映射时，矩阵的乘积就是映射的复合。

![$$\boldsymbol{AB}$$](img/524968_1_En_4_Chapter_TeX_IEq161.png) 的 ![$$\left( i,j\right) $$](img/524968_1_En_4_Chapter_TeX_IEq160.png) 元素根据定义等于
![$$ a_{i1}b_{1j}+a_{i2}b_{2j}+\cdots +a_{im}b_{mj}, $$](img/524968_1_En_4_Chapter_TeX_Equ20.png)
它是将 ![$$\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq163.png) 的第 *i* 行中的 ![$$a_{i1},a_{i2},\dots ,a_{im}$$](img/524968_1_En_4_Chapter_TeX_IEq162.png) 依次乘以 ![$$\boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq165.png) 的第 *j* 列中的 ![$$b_{1j},b_{2j},\dots ,b_{mj}$$](img/524968_1_En_4_Chapter_TeX_IEq164.png) 后所得乘积之和。^(⁵⁹) 矩阵乘积 ![$$\boldsymbol{AB}$$](img/524968_1_En_4_Chapter_TeX_IEq169.png) 仅在 ![$$\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq170.png) 的列数等于 ![$$\boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq171.png) 的行数时才有*定义*。如果 ![$$\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq172.png) 的形状为 (*l*, *m*)，![$$\boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq173.png) 的形状为 (*m*, *n*)，那么 ![$$\boldsymbol{AB}$$](img/524968_1_En_4_Chapter_TeX_IEq174.png) 的形状为 (*l*, *n*)。

矩阵乘积可以在 Numpy 中通过使用 `dot` 函数、`array` 的 `dot` 方法或 `matrix` 类来计算。

![](img/524968_1_En_4_Figav_HTML.png)
![](img/524968_1_En_4_Figaw_HTML.png)
![](img/524968_1_En_4_Figax_HTML.png)
![](img/524968_1_En_4_Figay_HTML.png)
![](img/524968_1_En_4_Figaz_HTML.png)
![](img/524968_1_En_4_Figba_HTML.png)

设 ![$$\boldsymbol{A}=\left[ \begin{array}{cccc} 1&amp;{}2&amp;{}3\\ 4&amp;{}5&amp;{}6\\ \end{array}\right] $$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_IEq175.png)，![$$\boldsymbol{B}=\left[ \begin{array}{cccc} 1&amp;{}2\\ 3&amp;{}4\\ 5&amp;{}6\\ \end{array}\right] $$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_IEq176.png)，并在 `In[1]` 中使用 `dot` 函数计算 ![$$\boldsymbol{AB}$$](img/524968_1_En_4_Chapter_TeX_IEq177.png)。在 `In[2]` 中使用 `dot` 方法计算 ![$$\boldsymbol{AB}$$](img/524968_1_En_4_Chapter_TeX_IEq178.png)。在 `In[3]` 中使用 `matrix` 类计算 ![$$\boldsymbol{AB}$$](img/524968_1_En_4_Chapter_TeX_IEq179.png)。二元运算符 `*` 可用于乘积运算。



### 练习 4.7

从下面的矩阵中选取两个（允许重复），如果乘积有定义，则计算它们的乘积：

![$$ \boldsymbol{A}\,=\,\left[ \begin{array}{cccc} 1&{}2\\ 3&{}4\\ \end{array}\right] \!,\qquad \boldsymbol{B}\,=\,\left[ \begin{array}{cccc} 1&{}2&{}3\\ 4&{}5&{}6\\ \end{array}\right] \!,\qquad \boldsymbol{C}\,=\,\left[ \begin{array}{cccc} 1&{}2\\ 3&{}4\\ 5&{}6\\ \end{array}\right] \!,\qquad \boldsymbol{D}\,=\,\left[ \begin{array}{cccc} 1&{}2&{}3\\ 4&{}5&{}6\\ 7&{}8&{}9\\ \end{array}\right] \!. $$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_Equ21.png)

以下程序输出所有解。

**程序：** `problems.py`

![](img/524968_1_En_4_Figbb_HTML.png)

**第 8–11 行：** 对于从元组 `(A, B, C, D)` 中取出的 `X` 和 `Y`，如果矩阵乘积有定义，则计算并显示结果。

NumPy 将分数转换为小数，并且不允许符号表达式。为了避免这种不便，我们使用 SymPy。

![](img/524968_1_En_4_Figbc_HTML.png)
![](img/524968_1_En_4_Figbd_HTML.png)

在 Python 中使用 `Matrix` 类表示矩阵，并导入用于符号表达式或常量的名称。定义一个元素为整数的矩阵 `A`。`A/2` 的结果以分数形式给出。如果我们写

![](img/524968_1_En_4_Figbe_HTML.png)

矩阵的元素将被视为实数，后续结果将会改变。

符号计算可以如下进行。

![](img/524968_1_En_4_Figbf_HTML.png)
![](img/524968_1_En_4_Figbg_HTML.png)
![](img/524968_1_En_4_Figbh_HTML.png)
![](img/524968_1_En_4_Figbi_HTML.png)
![](img/524968_1_En_4_Figbj_HTML.png)
![](img/524968_1_En_4_Figbk_HTML.png)

如果我们使用整数作为 `Matrix` 的元素，SymPy 会进行分数计算，但如果我们只写 `2/3`，它不会变成分数。

![](img/524968_1_En_4_Figbl_HTML.png)
![](img/524968_1_En_4_Figbm_HTML.png)
![](img/524968_1_En_4_Figbn_HTML.png)
![](img/524968_1_En_4_Figbo_HTML.png)
![](img/524968_1_En_4_Figbp_HTML.png)
![](img/524968_1_En_4_Figbq_HTML.png)

因为在 ![$$\mathbb {R}²$$](img/524968_1_En_4_Chapter_TeX_IEq181.png) 上绕原点旋转角度 ![$$\alpha +\beta $$](img/524968_1_En_4_Chapter_TeX_IEq180.png) 是旋转角度 ![$$\beta $$](img/524968_1_En_4_Chapter_TeX_IEq182.png) 和旋转角度 ![$$\alpha $$](img/524968_1_En_4_Chapter_TeX_IEq183.png) 的复合，我们有

![$$\begin{aligned} {} & {} \left[ \begin{array}{rr} \cos \left( \alpha +\beta \right) \quad &{}-\sin \left( \alpha +\beta \right) \\[3pt] \sin \left( \alpha +\beta \right) \quad &{}\phantom {-}\cos \left( \alpha +\beta \right) \\ \end{array}\right] \ =\ \left[ \begin{array}{rr} \cos \alpha \quad &{}-\sin \alpha \\[3pt] \sin \alpha \quad &{}\phantom {-}\cos \alpha \\ \end{array}\right] \left[ \begin{array}{rr} \cos \beta \quad &{}-\sin \beta \\[3pt] \sin \beta \quad &{}\phantom {-}\cos \beta \\ \end{array}\right] \\ = & {} \left[ \begin{array}{rr} \cos \alpha \cos \beta -\sin \alpha \sin \beta \quad &{}-\cos \alpha \sin \beta -\sin \alpha \cos \beta \\[3pt] \sin \alpha \cos \beta +\cos \alpha \sin \beta \quad &{}-\sin \alpha \sin \beta +\cos \alpha \cos \beta \\ \end{array}\right] \!. \end{aligned}$$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_Equ22.png)

因此，三角函数的加法定理由此矩阵计算得出。

形状为 ![$$\left( m,n\right) $$](img/524968_1_En_4_Chapter_TeX_IEq184.png) 的零矩阵记为 ![$$\boldsymbol{O}_{mn}$$](img/524968_1_En_4_Chapter_TeX_IEq185.png)，但如果不会引起混淆，则简写为 ![$$\boldsymbol{O}$$](img/524968_1_En_4_Chapter_TeX_IEq187.png)。零矩阵 ![$$\boldsymbol{O}_{mn}$$](img/524968_1_En_4_Chapter_TeX_IEq189.png) 是从 *n* 维线性空间 *V* 到 *m* 维线性空间 *W* 的零线性映射的表示矩阵。这不依赖于 *V* 和 *W* 的基的选择。对角元素全为 1 的对角矩阵称为*单位矩阵*。*n* 阶单位矩阵记为 ![$$\boldsymbol{I}_n$$](img/524968_1_En_4_Chapter_TeX_IEq190.png)，如果不引起混淆，则写为 ![$$\boldsymbol{I}$$](img/524968_1_En_4_Chapter_TeX_IEq192.png)。单位矩阵 ![$$\boldsymbol{I}_n$$](img/524968_1_En_4_Chapter_TeX_IEq194.png) 是 *V* 上恒等映射 id ![$$_V$$](img/524968_1_En_4_Chapter_TeX_IEq195.png) 在 *V* 的任意基下的表示矩阵。

NumPy 和 SymPy 表示零矩阵和单位矩阵如下：

![](img/524968_1_En_4_Figbr_HTML.png)
![](img/524968_1_En_4_Figbs_HTML.png)
![](img/524968_1_En_4_Figbt_HTML.png)
![](img/524968_1_En_4_Figbu_HTML.png)
![](img/524968_1_En_4_Figbv_HTML.png)
![](img/524968_1_En_4_Figbw_HTML.png)
![](img/524968_1_En_4_Figbx_HTML.png)
![](img/524968_1_En_4_Figby_HTML.png)

在上面的例子中，NumPy 数组的所有元素都是实数。

当所有矩阵运算都有定义时，以下关于矩阵运算的等式 1 到 6 成立：

1.  ![$$\boldsymbol{A}+\boldsymbol{B}\,=\,\boldsymbol{B} + \boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq196.png),
2.  ![$$\left( \boldsymbol{A}+\boldsymbol{B}\right) +\boldsymbol{C}\,=\,\boldsymbol{A}+\left( \boldsymbol{B}+\boldsymbol{C}\right) $$](img/524968_1_En_4_Chapter_TeX_IEq197.png),
3.  ![$$\boldsymbol{A}+\boldsymbol{O}\,=\,\boldsymbol{O}+\boldsymbol{A}\,=\,\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq198.png),
4.  ![$$\boldsymbol{A}\boldsymbol{I}\,=\,\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq199.png), ![$$\boldsymbol{I}\boldsymbol{A}\,=\,\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq200.png),
5.  ![$$\left( \boldsymbol{AB}\right) \boldsymbol{C}\,=\,\boldsymbol{A}\left( \boldsymbol{BC}\right) $$](img/524968_1_En_4_Chapter_TeX_IEq201.png),
6.  ![$$\boldsymbol{A}\left( \boldsymbol{B}+\boldsymbol{C}\right) \,=\,\boldsymbol{AB}+\boldsymbol{AC}$$](img/524968_1_En_4_Chapter_TeX_IEq202.png), ![$$\left( \boldsymbol{A}+\boldsymbol{B}\right) \boldsymbol{C}\,=\,\boldsymbol{AC}+\boldsymbol{BC}$$](img/524968_1_En_4_Chapter_TeX_IEq203.png).



1–4 的证明可以简化为标量的性质，如果我们关注矩阵的元素。我们可以用类似的方式证明 5 和 6，虽然不难，但会花费时间。将矩阵视为线性映射的证明更为优雅；利用矩阵乘积是线性映射的复合这一事实，我们有

$$ \bigl (\left( \boldsymbol{AB}\right) \boldsymbol{C}\bigr )\boldsymbol{x}\ =\ \left( \boldsymbol{AB}\right) \left( \boldsymbol{C}\boldsymbol{x}\right) \ =\ \boldsymbol{A}\bigl (\boldsymbol{B}\left( \boldsymbol{C}\boldsymbol{x}\right) \bigr )\ =\ \boldsymbol{A}\bigl (\left( \boldsymbol{BC}\right) \boldsymbol{x}\bigr )\ =\ \bigl (\boldsymbol{A}\left( \boldsymbol{BC}\right) \bigr )\boldsymbol{x} $$

对于任意向量 $$\boldsymbol{x}$$。这意味着 5 中的等式成立。类似地，6 中的等式源于上述事实以及矩阵的和是线性映射的和这一事实。事实上，

$$\begin{aligned} {} & {} \bigl (\boldsymbol{A}\left( \boldsymbol{B}+\boldsymbol{C}\right) \bigr )\boldsymbol{x}\ =\ \boldsymbol{A}\bigl (\left( \boldsymbol{B}+\boldsymbol{C}\right) \boldsymbol{x}\bigr )\ =\ \boldsymbol{A}\left( \boldsymbol{Bx}+\boldsymbol{Cx}\right) \\ = & {} \boldsymbol{A}\left( \boldsymbol{Bx}\right) +\boldsymbol{A}\left( \boldsymbol{Cx}\right) \ =\ \left( \boldsymbol{AB}\right) \boldsymbol{x}+\left( \boldsymbol{AC}\right) \boldsymbol{x}\ =\ \left( \boldsymbol{AB}+\boldsymbol{AC}\right) \boldsymbol{x} \end{aligned}$$

对于任意向量 $$\boldsymbol{x}$$ 成立。第二个等式可类似得到。

设 *l* 是 *xy* 坐标平面上通过原点且与 *x* 轴成 $$\theta$$ 角的直线。让我们找到将点 $$\left( x, y\right)$$ 映射到关于 *l* 对称的点 $$\left( x', y'\right)$$ 的线性映射的矩阵表示。

1.  找到将直线 *l* 旋转到 *x* 轴上的旋转矩阵。
2.  找到将点映射到关于 *x* 轴对称点的线性映射的表示矩阵。
3.  计算将 *x* 轴旋转到直线 *l* 上的旋转矩阵。
4.  计算上述三个矩阵的乘积。

此外，我们将找到将 $$\left( x, y\right)$$ 映射到 *l* 上与 $$\left( x, y\right)$$ 距离最短的点 $$\left( x'', y''\right)$$ 的矩阵。^(⁶⁰) 这里，我们使用关系式 $$ \left( x'', y''\right) \ =\ \dfrac{\left( x, y\right) +\left( x', y'\right) }{2}. $$

**程序：** `mat_product1.py`

**第 2 行：** `sympy.abc` 也将小写希腊字母定义为符号。`theta` 是旋转角 $$\theta$$ 的符号。

**第 4、5 行：** $$\boldsymbol{A}$$ 是将 *l* 旋转到 *x* 轴上的旋转矩阵。

**第 6、7 行：** $$\boldsymbol{B}$$ 是关于 *x* 轴对称变换平面的矩阵。

**第 8、9 行：** $$\boldsymbol{C}$$ 是将 *x* 轴旋转到 *l* 上的旋转矩阵。

**第 10 行：** $$\boldsymbol{D} = \boldsymbol{C} * \boldsymbol{B} * \boldsymbol{A}$$^(⁶¹) 是关于 *l* 对称变换点的矩阵。

**第 11 行：** 设 $$\boldsymbol{E} = \left( \boldsymbol{I}+\boldsymbol{D}\right) /2$$，其中 $$\boldsymbol{I}$$ 是单位矩阵。$$\boldsymbol{E}$$ 满足

$$ \boldsymbol{E}\biggl [\begin{array}{cccc} x\\ y\\ \end{array}\bigg ]\ =\ \dfrac{1}{2}\left( \boldsymbol{I}\biggl [\begin{array}{cccc} x\\ y\\ \end{array}\biggr ]+\boldsymbol{D}\biggl [\begin{array}{cccc} x\\ y\\ \end{array}\biggr ]\right) \ =\ \dfrac{1}{2}\left( \biggl [\begin{array}{cccc} x\\ y\\ \end{array}\biggr ]+\biggl [\begin{array}{cccc} x'\\ y'\\ \end{array}\biggr ]\right) \ =\ \biggl [\begin{array}{cccc} x''\\ y''\\ \end{array}\biggr ]\!. $$

**第 12–13 行：** `D` 和 `E` 是矩阵乘积的原始结果。

加法定理似乎使表达式更简洁。让我们使用 `simplify`，这是用于简化公式的函数。这是一个破坏性方法，会重写表达式本身。

使用 NumPy，我们数值计算相同的矩阵并在 *xy* 坐标平面上绘制它们。我们也在图中打印字母（图 4.3）。矩阵使用 `matrix` 表示。

**程序：** `mat_product2.py`

**第 10–12 行：** `x` 被定义为列向量（形状为 $$\left( 2,1\right)$$ 的矩阵）。

**第 17–19 行：** 通过指定位置（默认位置是字符的左下角）的 *x* 和 *y* 坐标、字符和字体大小来打印图中的字母。

图 4.3

使用 NumPy 和 Matplotlib 的执行结果

以下程序生成矩阵乘法的计算题，并使用 LaTeX 的 array 环境^(⁶²) 输出它们。它注意不让问题过于复杂或过于简单。

**程序：** `latex2.py`

**第 5–13 行：** 在用 *三引号*（Python 术语中的 *引号*）括起来的字符串中，换行符会原样反映。这里编写了 LaTeX array 环境的代码。反斜杠 `\` 是一个转义序列，后跟一个字符时在 Python 代码中表示特殊字符，但在引号前带有 `r` 的字符串中，它被视为普通字符。格式化运算符 `%` 将 for 循环生成的 10 个矩阵的 LaTeX 代码嵌入到第 22 行的 `%s` 部分。

**第 15 行：** 元组 `matrices` 存储了将生成的矩阵在 LaTeX 数学模式下排版后得到的字符串。



**第 17、18 行：** 从 2 或 3 中随机选择*m*、*l*、*n*，以构成形状为`$$\left( m,l\right) $$`和`$$\left( l,n\right) $$`的矩阵，使问题不至于过于复杂。矩阵的元素从`$$-3$$`到 5 的整数中选取，不包括 0。

**第 19、20 行：** 随机生成两个满足条件的矩阵。

**第 21 行：** 将`matrices`中的矩阵与新生成的两个矩阵组合成新的矩阵。这等同于编写`matrices = matrices + (latex(A), latex(B))`。^(⁶³)

**第 22 行：** 将矩阵嵌入模板。

![](img/524968_1_En_4_Figci_HTML.png)

**练习 4.8**

将程序`latex2.py`输出的 LaTeX 代码排版，得到五个计算问题（图 4.4）。解答这些问题。

![](img/524968_1_En_4_Fig4_HTML.png)

图 4.4

使用附录中的[template.​tex](https://doi.org/10.1007/978-981-99-2951-1)生成的无边距 LaTeX 输出图像

## 4.4 逆矩阵、基变换与矩阵的相似性

设`$$\boldsymbol{A}=\bigl [\boldsymbol{a}_1\ \boldsymbol{a}_2\ \cdots \ \boldsymbol{a}_n\bigr ]$$`为一个*n*阶方阵。如果`$$\boldsymbol{A}$$`作为线性映射是双射的，则称其为*正则矩阵*。如第 3.​4 节末尾所述，*A*是双射的当且仅当它是单射的。因此，根据练习 4.3，*A*是正则矩阵当且仅当`$$\left\{ \boldsymbol{a}_1,\boldsymbol{a}_2,\dots ,\boldsymbol{a}_n\right\} $$`是线性无关的。

**练习 4.9**

对于以下矩阵，通过检查其列向量的线性无关性来判断它们是否为正则矩阵：

`$$ (1)\ \left[ \begin{array}{cccc} 1&{}2\\ 2&{}3\\ \end{array}\right] \qquad (2)\ \left[ \begin{array}{cccc} 1&{}2\\ 2&{}4\\ \end{array}\right] \qquad (3)\ \left[ \begin{array}{cccc} 1&{}2&{}3\\ 2&{}3&{}4\\ 3&{}4&{}5\\ \end{array}\right] \qquad (4)\ \left[ \begin{array}{cccc} 1&{}2&{}3\\ 2&{}3&{}1\\ 3&{}1&{}2\\ \end{array}\right] $$`

设`$$\boldsymbol{A}$$`为一个正则矩阵，并设`$$\boldsymbol{f}: \mathbb {K}^n\rightarrow \mathbb {K}^n$$`为以`$$\boldsymbol{A}$$`为表示矩阵的线性映射，即`$$\boldsymbol{f}(\boldsymbol{x}) = \boldsymbol{Ax}$$`。那么，存在逆映射`$$\boldsymbol{f}^{-1}: \mathbb {K}^n\rightarrow \mathbb {K}^n$$`。因为`$$\boldsymbol{f}^{-1}\circ \boldsymbol{f}$$`和`$$\boldsymbol{f}\circ \boldsymbol{f}^{-1}$$`都等于`$$\mathbb {K}^n$$`上的恒等映射，

`$$ \boldsymbol{AA}^{-1}\ =\ \boldsymbol{A}^{-1}\boldsymbol{A}\ =\ \boldsymbol{I} $$`

成立，其中`$$\boldsymbol{A}^{-1}$$`表示`$$\boldsymbol{f}^{-1}$$`的表示矩阵。我们称`$$\boldsymbol{A}^{-1}$$`为`$$\boldsymbol{A}$$`的*逆矩阵*。特别地，当对角矩阵的所有对角元素都非零时，它是正则的，其逆矩阵通过反转所有对角元素得到。

对于一个方阵`$$\boldsymbol{A}$$`，如果存在一个矩阵`$$\boldsymbol{B}$$`满足`$$\boldsymbol{AB}=\boldsymbol{I}$$`或`$$\boldsymbol{BA}=\boldsymbol{I}$$`，那么`$$\boldsymbol{A}$$`是一个正则矩阵，并且`$$\boldsymbol{B}=\boldsymbol{A}^{-1}$$`成立。事实上，假设`$$\boldsymbol{AB}=\boldsymbol{I}$$`。将矩阵视为线性映射，因为`$$\boldsymbol{AB}$$`是满射的，所以`$$\boldsymbol{A}$$`也是满射的。因此，如上所述，`$$\boldsymbol{A}$$`是双射的。于是，`$$\boldsymbol{A}$$`是一个正则矩阵，并有其逆`$$\boldsymbol{A}^{-1}$$`。在`$$\boldsymbol{AB}=\boldsymbol{I}$$`的两边左乘`$$\boldsymbol{A}^{-1}$$`得到`$$\boldsymbol{B} = \boldsymbol{A}^{-1}\boldsymbol{AB} = \boldsymbol{A}^{-1}\boldsymbol{I} = \boldsymbol{A}^{-1}$$`。类似地，我们可以从`$$\boldsymbol{BA}=\boldsymbol{I}$$`推导出相同的结论。

对于任意正则矩阵`$$\boldsymbol{A}$$`和`$$\boldsymbol{B}$$`，我们可以根据第 1.​5 节讨论的映射性质推导出以下等式：

1.  `$$\left( \boldsymbol{A}^{-1}\right) ^{-1}\ =\ \boldsymbol{A}$$`,
2.  `$$\left( \boldsymbol{AB}\right) ^{-1}\ =\ \boldsymbol{B}^{-1}\boldsymbol{A}^{-1}$$`.



请注意，即使对于非方阵 ![$$\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq264.png) 和 ![$$ \boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq265.png)，也可能成立 ![$$\boldsymbol{AB}=\boldsymbol{I}$$](img/524968_1_En_4_Chapter_TeX_IEq263.png)。例如，让我们找出满足以下等式的 *a*, *b*, *c*, *d*, *e*, *f*：
![$$ \biggl [\begin{array}{ccc} 1&amp;{}2&amp;{}3\\ 2&amp;{}3&amp;{}4\\ \end{array}\biggr ] \left[ \begin{array}{cccc} a&amp;{}b\\ c&amp;{}d\\ e&amp;{}f\\ \end{array}\right] \ =\ \biggl [\begin{array}{ccc} 1&amp;{}0\\ 0&amp;{}1\\ \end{array}\biggr ]\!. $$](images/524968_1_En_4_Chapter/524968_1_En_4_Chapter_TeX_Equ28.png)

**程序：** `mat_product3.py`

![](img/524968_1_En_4_Figcj_HTML.png)
![](img/524968_1_En_4_Figck_HTML.png)

第 6 行求解的结果如上所示。实际上，我们可以通过将结果代入 ![$$\boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq267.png) 来验证 ![$$\boldsymbol{AB} = \boldsymbol{I}$$](img/524968_1_En_4_Chapter_TeX_IEq266.png)。

![](img/524968_1_En_4_Figcl_HTML.png)
![](img/524968_1_En_4_Figcm_HTML.png)
![](img/524968_1_En_4_Figcn_HTML.png)
![](img/524968_1_En_4_Figco_HTML.png)

### 练习 4.10

对于与上述相同的 ![$$\boldsymbol{A}$$](img/524968_1_En_4_Chapter_TeX_IEq269.png) 和 ![$$\boldsymbol{B}$$](img/524968_1_En_4_Chapter_TeX_IEq270.png)，是否可能使 ![$$\boldsymbol{BA}=\boldsymbol{I}$$](img/524968_1_En_4_Chapter_TeX_IEq268.png) 成立？



在 NumPy 中，`linalg` 模块提供了用于计算逆矩阵的函数 `inv`。此外，使用 `matrix` 类，我们可以像数学表达式一样使用 ($$-1$$) 次幂和平方运算。

以下是 SymPy 中逆矩阵和平方运算的计算示例。我们可以使用函数 `S` 来定义符号。

设 $$\left\{ \boldsymbol{v}_1,\boldsymbol{v}_2,\dots ,\boldsymbol{v}_n\right\}$$ 为 $$\mathbb {K}^n$$ 的一组基。令 $$\boldsymbol{x}=\left( x_1,x_2,\dots ,x_n\right) \in \mathbb {K}^n$$，并令 $$\boldsymbol{x'}=\left( x'_1,x'_2,\dots ,x'_n\right)$$ 为 $$\boldsymbol{x}$$ 在上述基下的表示，即，
$$ \boldsymbol{x}\ =\ x'_1\boldsymbol{v}_1+x'_2\boldsymbol{v}_2+\cdots +x'_n\boldsymbol{v}_n. $$
令 $$\boldsymbol{V}=\bigl [\begin{array}{cccc}\boldsymbol{v}_1&\boldsymbol{v}_2&\cdots &\boldsymbol{v}_n\end{array}\bigr ]$$，则由于上述方程的右侧可表示为 $$\boldsymbol{Vx'}$$，我们可以写成 $$\boldsymbol{x} = \boldsymbol{Vx'}$$。两边左乘 $$\boldsymbol{V}^{-1}$$，得到
$$ \boldsymbol{x'}\ =\ \boldsymbol{V}^{-1}\boldsymbol{x}. $$
令 $$\boldsymbol{f}: \mathbb {K}^n \rightarrow \mathbb {K}^n$$ 为一个线性映射，并令 $$\boldsymbol{A}$$ 为其在标准基下的表示矩阵。假设 $$\boldsymbol{y} = \boldsymbol{f}(\boldsymbol{x})$$，即 $$\boldsymbol{y} = \boldsymbol{Ax}$$。令 $$\boldsymbol{y}'$$ 为 $$\boldsymbol{y}$$ 在 $$\left\{ \boldsymbol{v}_1,\boldsymbol{v}_2,\dots ,\boldsymbol{v}_n\right\}$$ 下的表示，则 $$\boldsymbol{y'}\ = \boldsymbol{V}^{-1}\boldsymbol{y}$$，并且我们有
$$ \boldsymbol{y}'\ =\ \boldsymbol{V}^{-1}\boldsymbol{y}\ =\ \boldsymbol{V}^{-1}\boldsymbol{Ax}\ =\ \boldsymbol{V}^{-1}\boldsymbol{AV}\boldsymbol{V}^{-1}\boldsymbol{x} = \boldsymbol{B}\boldsymbol{x}', $$
其中 $$\boldsymbol{B} = \boldsymbol{V}^{-1}\boldsymbol{AV}$$。如果存在一个可逆矩阵 $$\boldsymbol{V}$$ 使得
$$ \boldsymbol{B}\ =\ \boldsymbol{V}^{-1}\boldsymbol{AV}, $$
则称两个方阵 $$\boldsymbol{A}$$ 和 $$\boldsymbol{B}$$ 是*相似的*。我们称矩阵 $$\boldsymbol{V}$$ 为*基变换矩阵*。通过将基从标准基变换为 $$\left\{ \boldsymbol{v}_1,\boldsymbol{v}_2,\dots ,\boldsymbol{v}_n\right\}$$，向量 $$\boldsymbol{x}$$ 的表示变为 $$\boldsymbol{V}^{-1}\boldsymbol{x}$$，线性映射 $$\boldsymbol{f}$$ 的表示矩阵从 $$\boldsymbol{A}$$ 变为 $$\boldsymbol{V}^{-1}\boldsymbol{AV}$$，后者与 $$\boldsymbol{A}$$ 相似。

对于方阵 $$\boldsymbol{A}$$，我们通过归纳法定义*矩阵幂*：
$$ \boldsymbol{A}⁰\ {\mathop {=}\limits ^\textrm{def}}\ \boldsymbol{I},\qquad \boldsymbol{A}^{p+1}\ {\mathop {=}\limits ^\textrm{def}}\ \boldsymbol{AA}^p\quad (p=0,1,2,\dots ). $$
特别地，对角矩阵的 *p* 次幂是通过将每个对角元素提升到 *p* 次幂得到的。

### 练习 4.11

对于可逆矩阵 $$\boldsymbol{A}$$ 和 $$\boldsymbol{B}$$，证明以下结论：

1.  (1) 对于非负整数 *p*，$$\left( \boldsymbol{A}^p\right) ^{-1}=\left( \boldsymbol{A}^{-1}\right) ^p$$ 成立。

2.  (2) 对于正整数 *p*，定义 $$\boldsymbol{A}^{-p}{\mathop {=}\limits ^\textrm{def}}\left( \boldsymbol{A}^p\right) ^{-1}$$。则对于任意整数 *p* 和 *q*，*指数律* $$\boldsymbol{A}^p\boldsymbol{A}^q=\boldsymbol{A}^{p+q}$$ 成立。

3.  (3) 如果 $$\boldsymbol{A}$$ 和 $$\boldsymbol{B}$$ 相似，那么对于任意整数 *p*，$$\boldsymbol{A}^p$$ 和 $$\boldsymbol{B}^p$$ 也相似。

## 4.5 伴随矩阵



对于一个形状为
$$\left( m, n\right) $$
的矩阵
$$ \boldsymbol{A}\ =\ \left[ \begin{array}{cccc} a_{11}&{}a_{12}&{}\cdots &{}a_{1n}\\ a_{21}&{}a_{22}&{}\cdots &{}a_{2n}\\ \vdots &{}\vdots &{}&{}\vdots \\ a_{m1}&{}a_{m2}&{}\cdots &{}a_{mn}\\ \end{array}\right] $$
，我们定义形状为
$$\left( n, m\right) $$
的矩阵为
$$ \boldsymbol{A}^\textrm{T}\ {\mathop {=}\limits ^\textrm{def}}\ \left[ \begin{array}{cccc} a_{11}&{}a_{21}&{}\cdots &{}a_{m1}\\ a_{12}&{}a_{22}&{}\cdots &{}a_{m2}\\ \vdots &{}\vdots &{}&{}\vdots \\ a_{1n}&{}a_{2n}&{}\cdots &{}a_{mn}\\ \end{array}\right] \!, \qquad \boldsymbol{A}^*\ {\mathop {=}\limits ^\textrm{def}}\ \left[ \begin{array}{cccc} \overline{a_{11}}&{}\overline{a_{21}}&{}\cdots &{}\overline{a_{m1}}\\ \overline{a_{12}}&{}\overline{a_{22}}&{}\cdots &{}\overline{a_{m2}}\\ \vdots &{}\vdots &{}&{}\vdots \\ \overline{a_{1n}}&{}\overline{a_{2n}}&{}\cdots &{}\overline{a_{mn}}\\ \end{array}\right] \!. $$
它们分别称为
$$\boldsymbol{A}$$
的*转置矩阵*和*伴随矩阵*。通过简单的计算，我们可以证明以下等式成立；如果左侧的矩阵运算是可定义的，那么右侧的矩阵运算也是可定义的，并且等式成立：

1.  $$\left( a\boldsymbol{A}+b\boldsymbol{B}\right) ^\textrm{T}\ =\ a\boldsymbol{A}^\textrm{T}+b\boldsymbol{B}^\textrm{T},\quad \left( a\boldsymbol{A}+b\boldsymbol{B}\right) ^*\ =\ \overline{a}\boldsymbol{A}^*+\overline{b}\boldsymbol{B}^*$$ .

2.  $$\left( \boldsymbol{AB}\right) ^\textrm{T}\ =\ \boldsymbol{B}^\textrm{T}\boldsymbol{A}^\textrm{T},\quad \left( \boldsymbol{AB}\right) ^*\ =\ \boldsymbol{B}^*\boldsymbol{A}^*$$ .

当
$$\boldsymbol{A}$$
是一个正则矩阵时，在 2 中令
$$\boldsymbol{B}=\boldsymbol{A^{-1}}$$
，我们得到：

3.  $$\left( \boldsymbol{A}^{-1}\right) ^\textrm{T}=\bigl (\boldsymbol{A}^\textrm{T}\bigr )^{-1},\quad \left( \boldsymbol{A}^{-1}\right) ^*=\left( \boldsymbol{A}^*\right) ^{-1}$$ .

**练习 4.12**

证明等式 1–3。

以下是 Python 中转置矩阵和伴随矩阵的计算示例。

除了`A.T`，我们也可以使用`A.transpose()`来获取转置矩阵。`A.conj()`和`A.conjugate()`都给出复共轭。要获得数组的伴随矩阵，我们先转置它，然后取其共轭，或者反之亦然。如果我们使用矩阵，`A.H`（H 是 Hermite 的首字母）给出伴随矩阵。

在 SymPy 中，转置矩阵和伴随矩阵的计算如下：

在 SymPy 中，`I`是表示虚数单位的符号。在 SymPy 的`Matrix`（M 是大写）中，我们可以将转置矩阵写为`A.T`，伴随矩阵写为`A.H`。

## 4.6 测量矩阵计算时间

让我们定义一个计算由列表表示的矩阵乘积的函数，并测量计算时间。

**程序：** `mat_product4.py`

**第 1–5 行：** 定义一个计算矩阵乘积的函数`matrix_multiply`。第 3 和第 4 行使用列表的迭代定义，构造一个列表`C`来表示矩阵，其
$$\left( i,j\right) $$
元素为
$$\displaystyle \sum _{k=1}^la_{ik}b_{kj}$$
。对于阶为*n*的方阵`A`和`B`，在`C`内部计算
$$\texttt {A[i][k] * B[k][j]}$$
时，乘法运算了
$$n³$$
次。因此，我们可以估计执行此函数所需的时间大约与
$$n³$$
成正比。另一方面，计算所需的内存主要由`C`占据，其大小与
$$n²$$
成正比。我们说计算阶为*n*的方阵乘积的*时间复杂度*是
$$n³$$
，*空间复杂度*是
$$n²$$
。

**第 7–21 行：** 使用从内部库`time`导入的时钟函数`time`，测量使用 Python 计算一个阶为*n*、元素服从标准正态分布的方阵`A`的平方所需的时间，其中
$$n=10,20,\dots ,200$$
。在调用`matrix_multiply`前后测量的时间差就是计算所需的时间（以秒为单位）。结果如图 4.5（左）所示。随着*n*变大，计算时间增加。如上所述，这条曲线看起来像一个三次函数。

图 4.5

使用列表（左）和数组（右）的计算时间



对于矩阵计算，NumPy 调用的是用 C 语言编写并编译为机器语言的函数，因此其执行速度远快于用 Python 解释器编写的矩阵计算代码。这里，我们对 `n=100, 200, ..., 2000`，测量了以与上述相同方式随机生成的 `n` 阶方阵 `A` 所需的时间 `f(n)`、计算 `A` 的平方所需的时间 `g(n)` 以及求 `A` 的逆矩阵^(⁶⁷)所需的时间 `h(n)`。结果如图 4.5（右）所示。预计 `f(n)` 是一个二次函数，而 `g(n)` 和 `h(n)` 是三次函数。

**程序：** `mat_product5.py`![](img/524968_1_En_4_Figds_HTML.png)练习 4.13

绘制 `g(n)/f(n)` 和 `h(n)/g(n)` 的图像并进行观察。预计前者是线性函数，后者是常数函数。这是真的吗？如有必要，尝试计算到 `n=3000`。

脚注 123456789101112131415161718© 作者，根据 Springer Nature Singapore Pte Ltd. 2023 的独家许可。M. Tsukada 等。《Python 线性代数》Springer 数学与技术本科生教材[`doi.org/10.1007/978-981-99-2951-1_5`](https://doi.org/10.1007/978-981-99-2951-1_5)

# 5. 初等运算与矩阵不变量

Makoto Tsukada^(1  ), Yuji Kobayashi^(2  ), Hiroshi Kaneko^(2  ), Sin-Ei Takahasi^(2  ), Kiyoshi Shirayanagi^(3  ) and Masato Noguchi^(3  )(1)日本千叶县船桥市东邦大学信息科学系(2)日本千叶县船桥市数学与游戏实验室(3)日本千叶县船桥市东邦大学信息科学系 Makoto Tsukada（通讯作者）邮箱：tsukada@is.sci.toho-u.ac.jpYuji Kobayashi 邮箱：kobayasi@is.sci.toho-u.ac.jpHiroshi Kaneko 邮箱：kaneko@is.sci.toho-u.ac.jpSin-Ei Takahasi 邮箱：sin_ei1@yahoo.co.jpKiyoshi Shirayanagi 邮箱：kiyoshi.shirayanagi@is.sci.toho-u.ac.jpMasato Noguchi 邮箱：masato.noguchi@is.sci.toho-u.ac.jp

在上一章中，我们学习了线性映射 `f:V->W` 的矩阵表示 `A`。`A` 的形式取决于导致 `f` 的矩阵表示的 `V` 和 `W` 的基的选择。矩阵的某些量只能由其内部元素计算得出。即使我们改变基并且 `A` 的形式发生变化，也不会改变的量称为*不变量*。秩在这个意义上就是一个不变量。对于从 `V` 到其自身的线性映射，如第 4.4 节所述，在 `V` 的不同基上表示相同线性映射的矩阵被称为相似矩阵。在本章中，我们研究在矩阵相似变换下保持不变的量，即相似矩阵之间的共同量。本章引入的行列式和迹在这个意义上就是不变量。我们学习初等运算，它提供了一种求矩阵的秩和行列式的方法。它对于求解线性方程组和计算逆矩阵也很有用。

使用初等运算进行纸笔计算既耗时又容易出错。最好借助 Python 的帮助。我们提供了一些生成练习及其答案的程序。让我们也尝试通过手算来解决这些练习。

## 5.1 初等矩阵与运算



设 $\boldsymbol{I}$ 为 $n$ 阶单位矩阵，$i$ 和 $j$ 为两个不同的、小于等于 $n$ 的正整数。将 $\boldsymbol{I}$ 的 $(i, j)$ 元素 $0$ 替换为 $c \in \mathbb{K}$ 所得到的矩阵记为 $\boldsymbol{E}_1^{(i,j,c)}$，即
$$
\boldsymbol{E}_1^{(i,j,c)} \stackrel{\text{def}}{=} \left[ \begin{array}{ccccccc} 1 & \cdots & 0 & \cdots & 0 & \cdots & 0 \\ \vdots & \ddots & \vdots & & \vdots & & \vdots \\ 0 & \cdots & 1 & \cdots & c & \cdots & 0 \\ \vdots & & \vdots & \ddots & \vdots & & \vdots \\ 0 & \cdots & 0 & \cdots & 1 & \cdots & 0 \\ \vdots & & \vdots & & \vdots & \ddots & \vdots \\ 0 & \cdots & 0 & \cdots & 0 & \cdots & 1 \end{array} \right] \quad \text{或} \quad \left[ \begin{array}{ccccccc} 1 & \cdots & 0 & \cdots & 0 & \cdots & 0 \\ \vdots & \ddots & \vdots & & \vdots & & \vdots \\ 0 & \cdots & 1 & \cdots & 0 & \cdots & 0 \\ \vdots & & \vdots & \ddots & \vdots & & \vdots \\ 0 & \cdots & c & \cdots & 1 & \cdots & 0 \\ \vdots & & \vdots & & \vdots & \ddots & \vdots \\ 0 & \cdots & 0 & \cdots & 0 & \cdots & 1 \end{array} \right] \!,
$$
其中右侧第一个矩阵对应 $i<j$ 的情况，第二个对应 $i>j$ 的情况。将 $\boldsymbol{I}$ 的第 $i$ 行与第 $j$ 行交换所得到的矩阵记为 $\boldsymbol{E}_2^{(i,j)}$，而将 $(i, i)$ 元素 $1$ 替换为 $c\,(\not =0) \in \mathbb{K}$ 所得到的矩阵记为 $\boldsymbol{E}_3^{(i,c)}$，即
$$
\boldsymbol{E}_2^{(i,j)} \stackrel{\text{def}}{=} \left[ \begin{array}{ccccccc} 1 & \cdots & 0 & \cdots & 0 & \cdots & 0 \\ \vdots & \ddots & \vdots & & \vdots & & \vdots \\ 0 & \cdots & 0 & \cdots & 1 & \cdots & 0 \\ \vdots & & \vdots & \ddots & \vdots & & \vdots \\ 0 & \cdots & 1 & \cdots & 0 & \cdots & 0 \\ \vdots & & \vdots & & \vdots & \ddots & \vdots \\ 0 & \cdots & 0 & \cdots & 0 & \cdots & 1 \end{array} \right] \!,\qquad \boldsymbol{E}_3^{(i,c)} \stackrel{\text{def}}{=} \left[ \begin{array}{ccccccc} 1 & \cdots & 0 & \cdots & \cdot & \cdots & 0 \\ \vdots & \ddots & \vdots & & \vdots & & \vdots \\ 0 & \cdots & c & \cdots & \cdot & \cdots & 0 \\ \vdots & & \vdots & \ddots & \vdots & & \vdots \\ \cdot & \cdots & \cdot & \cdots & 1 & \cdots & \cdot \\ \vdots & & \vdots & & \vdots & \ddots & \vdots \\ 0 & \cdots & 0 & \cdots & \cdot & \cdots & 1 \end{array} \right] \!.
$$
我们称这三种类型为*初等矩阵*。特别地，$\boldsymbol{E}_1^{(i,j,0)}$ 和 $\boldsymbol{E}_3^{(i,1)}$ 与单位矩阵 $\boldsymbol{I}$ 重合。初等矩阵都是可逆的，并且有其逆矩阵。事实上，
$$
\left( \boldsymbol{E}_1^{(i,j,c)} \right)^{-1} = \boldsymbol{E}_1^{(i,j,-c)}, \quad \left( \boldsymbol{E}_2^{(i,j)} \right)^{-1} = \boldsymbol{E}_2^{(i,j)}, \quad \left( \boldsymbol{E}_3^{(i,c)} \right)^{-1} = \boldsymbol{E}_3^{(i,1/c)}.
$$
因此，初等矩阵的逆矩阵也是初等矩阵。

### 练习 5.1
通过计算乘积 $\boldsymbol{E}_1^{(i,j,c)} \boldsymbol{E}_1^{(i,j,-c)}$、$\boldsymbol{E}_2^{(i,j)} \boldsymbol{E}_2^{(i,j)}$ 和 $\boldsymbol{E}_3^{(i,c)} \boldsymbol{E}_3^{(i,1/c)}$ 来验证上述结果。

### 练习 5.2
检查在 $\mathbb{R}²$ 中，将初等矩阵作为线性映射作用于向量 $(x,y)$ 时会发生什么。同时，检查矩阵 $\begin{bmatrix} a & b \\ c & d \end{bmatrix}$ 在左乘或右乘初等矩阵后如何变化。

为了理解初等矩阵在 $\mathbb{R}³$ 中的作用，考虑一个具有 8 个顶点 $(0,0,0)$、$(0,0,1)$、$(0,1,0)$、$(0,1,1)$、$(1,0,0)$、$(1,0,1)$、$(1,1,0)$ 和 $(1,1,1)$ 的单位立方体。让我们看看这个立方体如何被以下初等矩阵变换：
$$
\boldsymbol{E}_1^{(1,2,2)} = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \!,\qquad \boldsymbol{E}_2^{(1,2)} = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \!,\qquad \boldsymbol{E}_3^{(1,2)} = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \!.
$$

**程序：** `elementary_vp.py`

**第 4 行：** 设 `o` 表示零向量。



**第 5 行：** `{x, y, z}` 是标准基。

**第 6 行：** `yz`、`zx` 和 `xy` 是包含原点的单位立方体三个面的顶点列表。

**第 8 行：** 定义一个将向量 `u` 乘以矩阵 `A` 的函数。

**第 10–12 行：** `E1`、`E2` 和 `E3` 分别表示初等矩阵 ![$$\boldsymbol{E}_1^{\left( 1,2,2\right) }$$](img/524968_1_En_5_Chapter_TeX_IEq40.png)、![$$\boldsymbol{E}_2^{\left( 1,2\right) }$$](img/524968_1_En_5_Chapter_TeX_IEq41.png) 和 ![$$\boldsymbol{E}_3^{\left( 1,2\right) }$$](img/524968_1_En_5_Chapter_TeX_IEq42.png)。

**第 14 行：** 在此行下方，定义一个在 VPython 中创建并保存三维形状的函数。

**第 15 行：** 确定投影三维图像的屏幕尺寸。

**第 16 行：** 决定摄像机的位置。

**第 17 行：** 决定镜头的指向方向。

**第 18 行：** 绘制单位立方体。

**第 19、20 行：** 用不同颜色绘制三条坐标轴。

**第 21–24 行：** 用与第 20 行中平行于它的坐标轴相同的颜色绘制单位立方体的每个面，并在第 24 行绘制由 `E1` 变换得到的六面体的对应面。将第 27 行的 `E1` 更改为 `E2` 或 `E3`，即可得到图 5.1。

**第 25 行：** 将投影图像保存到文件。文件将保存在浏览器的下载文件夹中。

**第 27 行：** 使用基本矩阵 `E1` 和文件名 `E1.png` 调用上面定义的函数。

![](img/524968_1_En_5_Fig1_HTML.png)

图 5.1

单位立方体经 `E1`、`E2` 和 `E3` 变换后的变化

通过 ![$$\boldsymbol{E}_1^{\left( i,j,c\right) }$$](img/524968_1_En_5_Chapter_TeX_IEq43.png)，单位立方体被变换成一个平行六面体，但由于底面积和高度不变，体积保持不变。![$$\boldsymbol{E}_2^{\left( i, j\right) }$$](img/524968_1_En_5_Chapter_TeX_IEq44.png) 只是交换单位立方体的边。通过 ![$$\boldsymbol{E}_3^{\left( i, c\right) }$$](img/524968_1_En_5_Chapter_TeX_IEq45.png)，单位立方体被变换成一个长方体，体积乘以 *c*。

让我们探究初等矩阵更一般的含义。

**程序：** `elementary_sp.py`

![](img/524968_1_En_5_Figb_HTML.png)

**第 3 行：** 一次性创建 `Symbol` 类对象及其名称。到目前为止，符号是通过 `from sympy.abc import x, y, z` 等方式导入的，但使用 `var` 函数，我们也可以根据需要定义具有唯一名称的符号。该符号可以用 Python 中同名的变量来引用。^(⁶⁸)

**第 4–7 行：** 定义包含上述定义符号的矩阵 `E1`、`E2`、`E3` 和 `A`：

![$$ \boldsymbol{E}_1\ =\ \left[ \begin{array}{ccccccc}1&amp;{}x&amp;{}0\\ \,0\,&amp;{}\,1\,&amp;{}\,0\,\\ 0&amp;{}0&amp;{}1\\ \end{array}\right] \!,\quad \boldsymbol{E}_2\ =\ \left[ \begin{array}{ccccccc}0&amp;{}1&amp;{}0\\ \,1\,&amp;{}\,0\,&amp;{}\,0\,\\ 0&amp;{}0&amp;{}1\\ \end{array}\right] \!,\quad \boldsymbol{E}_3\ =\ \left[ \begin{array}{ccccccc}1&amp;{}0&amp;{}0\\ \,0\,&amp;{}\,y\,&amp;{}\,0\,\\ 0&amp;{}0&amp;{}1\\ \end{array}\right] \!,\quad \boldsymbol{A}=\left[ \begin{array}{ccccccc}a_{11}&amp;{}a_{12}&amp;{}a_{13}\\ a_{21}&amp;{}a_{22}&amp;{}a_{23}\\ a_{31}&amp;{}a_{32}&amp;{}a_{33}\\ \end{array}\right] \!. $$](images/524968_1_En_5_Chapter/524968_1_En_5_Chapter_TeX_Equ5.png)

运行上述程序后，我们在交互模式下将矩阵 ![$$\boldsymbol{A}$$](img/524968_1_En_5_Chapter_TeX_IEq46.png) 分别从左侧乘以 ![$$\boldsymbol{E}_1$$](img/524968_1_En_5_Chapter_TeX_IEq47.png)、![$$\boldsymbol{E}_2$$](img/524968_1_En_5_Chapter_TeX_IEq48.png) 和 ![$$\boldsymbol{E}_3$$](img/524968_1_En_5_Chapter_TeX_IEq49.png)。

![](img/524968_1_En_5_Figc_HTML.png)

接下来，从右侧相乘。

![](img/524968_1_En_5_Figd_HTML.png)

一般来说，我们可以陈述以下内容：

1.  将给定矩阵从左侧乘以初等矩阵，会对该矩阵产生如下*初等行变换*：
    1.  将另一行的标量倍数加到某一行。
    2.  交换两行的位置。
    3.  将某一行乘以一个非零标量。
2.  将给定矩阵从右侧乘以初等矩阵，会对该矩阵产生如下*初等列变换*：
    1.  将另一列的标量积加到某一列。
    2.  交换两列的位置。
    3.  将某一列乘以一个非零标量。

它们统称为*初等矩阵变换*。更准确地说，(a)、(b) 和 (c) 分别通过从左侧乘以 ![$$\boldsymbol{E}^{(i,j,c)}_1$$](img/524968_1_En_5_Chapter_TeX_IEq50.png)、![$$\boldsymbol{E}^{(i,j)}_2$$](img/524968_1_En_5_Chapter_TeX_IEq51.png) 和 ![$$\boldsymbol{E}^{(i,c)}_3$$](img/524968_1_En_5_Chapter_TeX_IEq52.png) 来实现，而 (d)、(e) 和 (f) 则通过从右侧乘以相应的初等矩阵来实现。

在 Python 中，可以通过重写可变对象矩阵 `A` 的内容来执行初等变换。

![](img/524968_1_En_5_Fige_HTML.png)

我们创建 `A` 的一个副本 `B`，并对 `B` 应用初等变换，以避免重写 `A` 本身。为了节省空间，三条命令写在一行，用分号分隔。`B[1,:]` 是从 `B` 的第二行获取的行向量。使用 `*=.` 将此行乘以 `x`。^(⁶⁹)

![](img/524968_1_En_5_Figf_HTML.png)

使用增强赋值语句将 `B` 的第三列 `B[:,2]` 乘以 `x`。

![](img/524968_1_En_5_Figg_HTML.png)

交换 `B` 的第一行和第二行。

![](img/524968_1_En_5_Figh_HTML.png)

交换 `B` 的第二列和第三列。

![](img/524968_1_En_5_Figi_HTML.png)

使用 `+=` 将第二行的标量积（乘以 `y`）加到 `B` 的第一行。

![](img/524968_1_En_5_Figj_HTML.png)

使用 `+=` 将第三列的标量积（乘以 `y`）加到 `B` 的第二列。

我们也可以使用 NumPy 执行初等变换。行（或列）交换如下进行：

![](img/524968_1_En_5_Figk_HTML.png)

`B[[0, 1], :]` 按此顺序引用 `B` 的第一行和第二行，而 `B[[1, 0], :]` 是它的第二行和第一行。这两行被交换。

![](img/524968_1_En_5_Figl_HTML.png)

`B[:, [1, 2]]` 是 `B` 的第二列和第三列（按此顺序），而 `B[:, [2, 1]]` 是第三列和第二列。这两列被交换。

## 5.2 秩



设 $\boldsymbol{A}=\bigl [\begin{array}{ccccccc}\boldsymbol{a}_1&\boldsymbol{a}_2&\cdots &\boldsymbol{a}_n\end{array}\bigr ]$ 是一个形状为 (*m*, *n*) 的矩阵，$\left\{ \boldsymbol{a}_1,\boldsymbol{a}_2,\dots ,\boldsymbol{a}_n\right\}$ 是从 $\boldsymbol{A}$ 中取出所有列向量得到的向量集合。矩阵 $\boldsymbol{A}$ 的*秩*定义为集合 $\left\{ \boldsymbol{a}_1,\boldsymbol{a}_2,\dots ,\boldsymbol{a}_n\right\}$ 的秩，记为 $\textrm{rank}\left( \boldsymbol{A}\right)$。这等于 $\textrm{range}\left( \boldsymbol{A}\right) =\left\langle \boldsymbol{a}_1,\boldsymbol{a}_2,\dots ,\boldsymbol{a}_n\right\rangle$ 的维数。特别地，对于一个 *n* 阶方阵 $\boldsymbol{A}$，*A* 是正则的当且仅当 $\textrm{rank}\left( \boldsymbol{A}\right) = n$（回顾第 4.​4 节）。

设 $\boldsymbol{B}$ 和 $\boldsymbol{C}$ 分别是 *m* 阶和 *n* 阶正则矩阵。那么，由于 $\boldsymbol{B}$ 和 $\boldsymbol{C}$ 作为线性映射是双射的，我们有 $\textrm{range}\left( \boldsymbol{BA}\right) = \textrm{range}\left( \boldsymbol{AC}\right) = \textrm{range}\left( \boldsymbol{A}\right)$。由此可得
$$ \textrm{rank}\left( \boldsymbol{BA}\right) \ =\ \textrm{rank}\left( \boldsymbol{AC}\right) \ =\ \textrm{rank}\left( \boldsymbol{A}\right) \!. $$
因此，秩是一个强意义上的不变量，正如本章开头所述。

我们应用初等运算来计算矩阵的秩。设 $\boldsymbol{E}$ 和 $\boldsymbol{E}'$ 分别是 *m* 阶和 *n* 阶初等矩阵。由于初等矩阵是正则的，我们有 $\textrm{rank}\left( \boldsymbol{EA}\right) = \textrm{rank}\left( \boldsymbol{AE}'\right) = \textrm{rank}\left( \boldsymbol{A}\right)$，也就是说，如果对 $\boldsymbol{A}$ 施加一个初等运算，其秩不会改变。



形如以下形式的矩阵 $\boldsymbol{T}$（*上三角矩阵*）的秩等于 *k*（每个 $*$ 可以是 $\mathbb{K}$ 中的任意元素），因为该矩阵的前 *k* 列构成了 $\textrm{range}\left( \boldsymbol{T}\right)$ 的一组基：

$$
\boldsymbol{T} = \left[ \begin{array}{ccccccc} \,a_{11}\,&{}\ *\ {} &{}\ *\ {} &{}\ *\ {} &{}\ \cdots \ {} &{}\ *\ \\ 0&{}\ \ddots \ {} &{}\ \ddots \ {} &{}\vdots &{}\cdots &{}*\\ 0&{}\ \ddots \ {} &{}\,a_{kk}\,&{}*&{}\cdots &{}*\\ 0&{}\cdots &{}0&{}0&{}\cdots &{}0\\ \vdots &{}\cdots &{}\vdots &{}\vdots &{}\cdots &{}\vdots \\ 0&{}\cdots &{}0&{}0&{}\cdots &{}0\\ \end{array}\right] \qquad (a_{11}a_{22}\cdots a_{kk}\not =0).
$$

我们尝试通过施加初等变换将给定的矩阵 $\boldsymbol{A}$ 转化为这种形式。由于上三角矩阵 $\boldsymbol{T}$ 的秩等于其转置矩阵的秩，我们发现

$$
\textrm{rank}\left( \boldsymbol{A}\right) \ =\ \textrm{rank}\left( \boldsymbol{T}\right) \ =\ \textrm{rank}\,\bigl (\boldsymbol{T}^\textrm{T}\bigr )\ =\ \textrm{rank}\,\bigl (\boldsymbol{A}^\textrm{T}\bigr ).
$$

这里我们给出一个具体的例子：

$$
\left[ \begin{array}{ccccccc} \,1\,&{}\,2\,&{}\,3\,\\ 2&{}3&{}4\\ 3&{}4&{}5\\ \end{array}\right] \,{\mathop {\longrightarrow }\limits ^{\text {第 2 行}-\text {第 1 行}\times 2}}\, \left[ \begin{array}{ccccccc} 1&{}\phantom {-}2&{}\phantom {-}3\\ 0&{}-1&{}-2\\ 3&{}\phantom {-}4&{}\phantom {-}5\\ \end{array}\right] \, {\mathop {\longrightarrow }\limits ^{\text {第 3 行}-\text {第 1 行}\times 3}}\, \left[ \begin{array}{ccccccc} 1&{}\phantom {-}2&{}\phantom {-}3\\ 0&{}-1&{}-2\\ 0&{}-2&{}-4\\ \end{array}\right] \!.
$$

这样，第一列对角线下方的元素 2 和 3 都变成了 0。接下来，将最后一个矩阵第二列对角线下方的 $-2$ 变为 0，如下所示：

$$
\left[ \begin{array}{ccccccc} 1&{}\phantom {-}2&{}\phantom {-}3\\ 0&{}-1&{}-2\\ 0&{}-2&{}-4\\ \end{array}\right] \ {\mathop {\longrightarrow }\limits ^{\text {第 3 行}-\text {第 2 行}\times 2}}\ \left[ \begin{array}{ccccccc} 1&{}\phantom {-}2&{}\phantom {-}3\\ 0&{}-1&{}-2\\ 0&{}\phantom {-}0&{}\phantom {-}0\\ \end{array}\right] \!.
$$

这最后一个矩阵就是我们想要的形式，因此我们发现原始矩阵的秩为 2。在初等变换的过程中，我们尝试将第 *i* 列对角线 $\left( i,i\right)$ 下方的所有元素变为 0，其中 $i = 1, 2, ...$。这个 $\left( i,i\right)$ 位置的元素称为*主元*。有时主元会变成 0。在这种情况下，我们通过与下方的行交换来替换包含主元的行，或者通过与右侧的列交换来替换包含主元的列。例如，

$$
\left[ \begin{array}{ccccccc} \,1\,&{}\,2\,&{}\,3\,\\ 0&{}0&{}4\\ 0&{}0&{}5\\ \end{array}\right] \ {\mathop {\longrightarrow }\limits ^{\text {交换第 2 列和第 3 列}}}\ \left[ \begin{array}{ccccccc} \,1\,&{}\,3\,&{}\,2\,\\ 0&{}4&{}0\\ 0&{}5&{}0\\ \end{array}\right] \ {\mathop {\longrightarrow }\limits ^{\text {第 3 行}-\text {第 2 行}\times \frac{5}{4}}}\ \left[ \begin{array}{ccccccc} \,1\,&{}\,3\,&{}\,2\,\\ 0&{}4&{}0\\ 0&{}0&{}0\\ \end{array}\right] \!.
$$

要使用 NumPy 计算秩，我们使用`linalg`模块中定义的`matrix_rank`函数，如第 3.4 节所述。

![](img/524968_1_En_5_Figm_HTML.png)

在 SymPy 中，使用`Matrix`类的`rank`方法。

![](img/524968_1_En_5_Fign_HTML.png)

### 练习 5.3

证明关于矩阵秩的以下事实：

1.  (1) 对于 $m\times n$ 矩阵 $\boldsymbol{A}$，有 $\textrm{rank}\left( \boldsymbol{A}\right) \leqq \min \left\{ m,n\right\}$。

2.  (2) 对于 $l\times m$ 矩阵 $\boldsymbol{A}$ 和 $m\times n$ 矩阵 $\boldsymbol{B}$，有 $\textrm{rank}\left( \boldsymbol{AB}\right) \leqq \min \bigl \{\textrm{rank}\left( \boldsymbol{A}\right) \!,\textrm{rank}\left( \boldsymbol{B}\right) \bigr \}$。

### 练习 5.4

以下程序生成矩阵秩的计算问题。找出此程序生成的每个矩阵的秩。

**程序：** `prob_rank.py`

![](img/524968_1_En_5_Figo_HTML.png)

**第 4–12 行：** 此函数尝试随机生成一个形状为 `(m1, m2)` 且秩为 `n` 的矩阵。如果 `n` 的值大于 `m1` 或 `m2`，则秩永远不会是 `n`。在这种情况下，返回一个元素从 P 中随机选取的 `m1`×`m2` 矩阵。否则，按如下方式创建一个秩为 `n` 的 `m1`×`m2` 矩阵。随机创建一个元素在 P 中的 `m1`×`n` 矩阵 `X` 和一个 `n`×`m2` 矩阵 `Y`，并将它们相乘得到 `A`。那么，`A` 的秩将小于或等于 `n`（根据练习 5.3）。重新生成 `A` 直到秩恰好为 `n`，然后返回得到的 `A`。为了获得相对于 `m1` 和 `m2` 秩较小的矩阵，这种方法比简单地随机生成一个形状为 `(m1, m2)` 的矩阵更有效。

**第 14 行：** 为 `m1` 和 `m2` 赋值以确定矩阵的形状。

**第 15 行：** 更改随机数的种子会创建另一个问题。

**第 16、17 行：** 生成具有不同秩的问题。`f` 的第一个参数是绝对值相对较小的数字列表，以便于手动计算，但排除了 0 以避免生成过于简单的问题。

![](img/524968_1_En_5_Figp_HTML.png)

## 5.3 行列式



从集合 $\{1,2,\dots,n\}$ 中取出所有元素并重新排列（不重复）所构成的序列，称为 *n* 阶 *置换*。$P_n$ 表示所有 *n* 阶置换的集合，其元素表示为 $(p_1,p_2,\dots,p_n)$。特别地，$(1,2,\dots,n)$ 称为 *恒等置换*。

对于 $i \neq j$，交换置换 $(p_1,\dots,p_i\dots,p_j\dots,p_n) \mapsto (p_1,\dots,\underline{p_j}\dots,\underline{p_i}\dots,p_n)$ 中第 *i* 个和第 *j* 个数的操作，称为 *对换*。例如，5 阶置换 $(5,1,2,3,4)$ 可以通过从恒等置换开始重复四次对换得到：
$$
(1,2,3,4,5) \mapsto (\underline{5},2,3,4,\underline{1}) \mapsto (5,\underline{1},3,4,\underline{2}) \mapsto (5,1,\underline{2},4,\underline{3}) \mapsto (5,1,2,\underline{3},\underline{4}).
$$
容易看出，任何置换都可以通过从恒等置换开始重复对换得到。通过偶数次（或奇数次）对换从恒等置换得到的置换称为 *偶置换*（或 *奇置换*）。让我们证明任何置换要么是偶置换，要么是奇置换。考虑一个 *n* 元函数 *f*，其变量为 $x_1,x_2,\dots,x_n$，定义为
$$
f(x_1,x_2,\dots,x_n) \stackrel{\text{def}}{=} \prod_{i<j}(x_i-x_j).
$$
交换 *f* 中的两个变量会改变其值的符号，即对于 $i \neq j$，
$$
f(\dots,x_i,\dots,x_j,\dots) = -f(\dots,x_j,\dots,x_i,\dots).
$$
因此，如果一个置换 $(p_1,p_2,\dots,p_n)$ 是通过从恒等置换开始迭代 *s* 次对换得到的，那么
$$
f(x_{p_1},x_{p_2},\dots,x_{p_n}) = (-1)^s f(x_1,x_2,\dots,x_n).
$$
如果这个 $(p_1,p_2,\dots,p_n)$ 也是通过迭代 *t* 次对换得到的，那么我们有 $(-1)^s = (-1)^t$。因此 *s* 和 *t* 要么都是偶数，要么都是奇数。我们称
$$
\sigma(p_1,p_2,\dots,p_n) \stackrel{\text{def}}{=} \begin{cases} 1, & \text{如果 } (p_1,p_2,\dots,p_n) \text{ 是偶置换} \\ -1, & \text{如果 } (p_1,p_2,\dots,p_n) \text{ 是奇置换} \end{cases}
$$
为置换 $(p_1,p_2,\dots,p_n)$ 的 *符号*。

**练习 5.5**
列举所有 2 阶和 3 阶的置换，并计算它们的符号。

现在我们定义 $\mathbb{K}$ 上 *n* 阶方阵
$$
\boldsymbol{A} = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{n1} & a_{n2} & \cdots & a_{nn} \end{bmatrix}
$$
的 *行列式* $|\boldsymbol{A}| \in \mathbb{K}$ 为
$$
|\boldsymbol{A}| = \begin{vmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{n1} & a_{n2} & \cdots & a_{nn} \end{vmatrix} \stackrel{\text{def}}{=} \sum_{(p_1,p_2,\dots,p_n) \in P_n} \sigma(p_1,p_2,\dots,p_n) a_{1p_1}a_{2p_2}\cdots a_{np_n},
$$
其中 $\sum_{(p_1,p_2,\dots,p_n) \in P_n}$ 表示求和范围覆盖所有 *n* 阶置换。$\boldsymbol{A}$ 的行列式也记作 $\det(\boldsymbol{A})$。

**练习 5.6**
证明以下 2 阶和 3 阶矩阵的行列式公式：
1.  (1)
    $$
    \begin{vmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{vmatrix} = a_{11}a_{22} - a_{21}a_{12}.
    $$
2.  (2)
    $$
    \begin{vmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{vmatrix} = \begin{aligned} & a_{11}a_{22}a_{33} + a_{12}a_{23}a_{31} + a_{13}a_{21}a_{32} \\ & - a_{11}a_{23}a_{32} - a_{12}a_{21}a_{33} - a_{13}a_{22}a_{31}. \end{aligned}
    $$

这里我们给出一个函数，用于生成给定阶数的所有置换及其符号，以及一个根据定义计算矩阵行列式的函数。

**程序：** `determinant.py`

**第 3–14 行：** 递归生成 *n* 阶置换列表，方法如下。对于一个 $n-1$ 阶置换 $(p_1,p_2,\dots,p_{n-1})$，得到一个具有相同符号的 *n* 阶置换 $(p_1,p_2,\dots,p_{n-1},n)$。此外，从这个置换出发，通过将 *n* 与 $p_1,\,p_2,\,...,\,p_{n-1}$ 中的每一个交换，得到 $n-1$ 个具有相反符号的 *n* 阶置换
$$
(n,\,p_2,\,\dots,\,p_{n-1},\,p_1),\ (p_1,\,n,\,\dots,\,p_{n-1},\,p_2),\ \dots,\ (p_1,\,p_2,\,\dots,n,\,p_{n-1}).
$$
让 $(p_1,p_2,\dots,p_{n-1})$ 遍历所有 $n-1$ 阶置换，即可得到所有 *n* 阶置换。



**第 16 行：** 定义一个函数，用于返回给定列表中所有元素的乘积。它使用了标准库`functools`中定义的函数`reduce`。这个函数接受两个参数，例如`reduce(f, L)`，其中第一个参数是一个双变量函数`x,y\mapsto f\left( x,y\right)`，第二个参数是一个列表`\left[ a_1,\,a_2,\,\dots ,\,a_n\right]`，它返回`f\Bigl (\cdots f\bigl (f\left( a_1,a_2\right) \!,a_3\bigr )\cdots ,a_n\Bigl )`。如果`f: x,y\mapsto xy`，那么它返回`a_1a_2\cdots a_n`。

**第 18–22 行：** 根据定义计算行列式。

行列式具有以下性质。

1.  (1) 交换矩阵的两行会改变其行列式的符号：
    $$ \begin{array}{c|ccc|} &\vdots &&\vdots \\ \small i \text {-th row}&\,a_{i1}\,&\ \cdots \ {} &\,a_{in}\,\\ &\vdots &&\vdots \\ \small j\text {-th row}&\,a_{j1}\,&\ \cdots \ {} &\,a_{jn}\,\\ &\vdots &&\vdots \end{array}\ =\ -\,\begin{array}{|ccc|} \vdots &&\vdots \\ \,a_{j1}\,&\ \cdots \ {} &\,a_{jn}\,\\ \vdots &&\vdots \\ \,a_{i1}\,&\ \cdots \ {} &\,a_{in}\,\\ \vdots &&\vdots \end{array}\,. $$
    $$\because$$ 假设 $$i<j$$，并令 $$\boldsymbol{A}'$$ 为通过交换矩阵 $$\boldsymbol{A}$$ 的第 *i* 行和第 *j* 行得到的矩阵。那么，注意到标量加法和乘法的结果不依赖于它们的顺序，我们有
    $$\begin{aligned} \textrm{det}\left( \boldsymbol{A}\right) & = &\sum _{\left( p_1,\dots ,p_i,\dots ,p_j,\dots ,p_n\right) \in P_n}\sigma \left( p_1,\dots ,p_i,\dots ,p_j,\dots ,p_n\right) a_{1p_1}\cdots a_{np_n}\\ & = & -\sum _{\left( p_1,\dots ,p_j,\dots ,p_i,\dots ,p_n\right) \in P_n}\sigma \left( p_1,\dots ,p_j,\dots ,p_i,\dots ,p_n\right) a_{1p_1}\cdots a_{np_n}\phantom {---}\\ & = & -\,\textrm{det}\left( \boldsymbol{A}'\right) \!. \end{aligned}$$

2.  (2) 有两行相等的矩阵的行列式为 0。
    $$\because$$ 设 $$\boldsymbol{A}$$ 是一个第 *i* 行和第 *j* 行相等的矩阵。交换这两行，我们得到相同的矩阵 $$\boldsymbol{A}$$。由(1)可知 $$\textrm{det}\left( \boldsymbol{A}\right) = -\textrm{det}\left( \boldsymbol{A}\right)$$，即 $$\textrm{det}\left( \boldsymbol{A}\right) = 0$$。

3.  (3) 将一行乘以标量 *c* 会使行列式乘以 *c*：
    $$ \begin{array}{c|ccc|} &a_{11}&\cdots &a_{1n}\\ &\vdots &&\vdots \\ \small i\text {-th row}&\,ca_{i1}\,&\ \cdots \ {} &\,ca_{in}\,\\ &\vdots &&\vdots \\ &a_{n1}&\cdots &a_{nn} \end{array}\ =\ c\,\begin{array}{|ccc|} \,a_{11}\,&\ \cdots \ {} &\,a_{1n}\,\\ \vdots &&\vdots \\ \,a_{i1}\,&\ \cdots \ {} &\,a_{in}\,\\ \vdots &&\vdots \\ \,a_{n1}\,&\ \cdots \ {} &\,a_{nn}\, \end{array}\,. $$
    $$\because$$ 设 $$\boldsymbol{A}'$$ 是通过将 $$\boldsymbol{A}$$ 的第 *i* 行乘以 *c* 得到的矩阵。那么，我们有
    $$\begin{aligned} \textrm{det}\left( \boldsymbol{A'}\right) & = &\sum _{\left( p_1,\dots ,p_i,\dots ,p_n\right) \in P_n}\sigma \left( p_1,\dots ,p_i,\dots ,p_n\right) a_{1p_1}\cdots \left( ca_{ip_i}\right) \cdots a_{np_n}\\ = & {} c\sum _{\left( p_1,\dots ,p_i,\dots ,p_n\right) \in P_n}\sigma \left( p_1,\dots ,p_i,\dots ,p_n\right) a_{1p_1}\cdots a_{ip_i}\cdots a_{np_n}\phantom {-----}\\ & = & c\,\textrm{det}\left( \boldsymbol{A}\right) \!. \end{aligned}$$



4.  (4)   若矩阵的某一行是两行之和，则该矩阵的行列式等于将该行拆分后所得两个矩阵的行列式之和：
    $$
    \begin{array}{c|ccc|} &{}a_{11}&{}\cdots &{}a_{1n}\\ &{}\vdots &{}&{}\vdots \\ \small i\text {-th row}&{}\,b_1+c_1\,&{}\ \cdots \ {} &{}\,b_n+c_n\,\\ &{}\vdots &{}&{}\vdots \\ &{}a_{n1}&{}\cdots &{}a_{nn} \end{array}\ =\ \begin{array}{|ccc|} \,a_{11}\,&{}\ \cdots \ {} &{}\,a_{1n}\,\\ \vdots &{}&{}\vdots \\ b_1&{}\cdots &{}b_n\\ \vdots &{}&{}\vdots \\ a_{n1}&{}\cdots &{}a_{1n} \end{array}\,+\,\begin{array}{|ccc|} \,a_{11}\,&{}\ \cdots \ {} &{}\,a_{1n}\,\\ \vdots &{}&{}\vdots \\ c_1&{}\cdots &{}c_n\\ \vdots &{}&{}\vdots \\ a_{n1}&{}\cdots &{}a_{nn} \end{array}\,.
    $$
    $\because$ 假设 $\boldsymbol{A}$ 的 *i* 行是两行 $\boldsymbol{b} = (b_1,\,b_2,\,\cdots ,\,b_n)$ 与 $\boldsymbol{c} = (c_1,\,c_2,\,\cdots ,\,c_n)$ 之和；即 $a_{ij}=b_j+c_j$ ($j=1,2,\dots ,n$)。令 $\boldsymbol{A}'$ 和 $\boldsymbol{A}''$ 分别为将 $\boldsymbol{A}$ 的 *i* 行替换为 $\boldsymbol{b}$ 和 $\boldsymbol{c}$ 所得的矩阵。则有
    $$
    \begin{aligned} \textrm{det}\left( \boldsymbol{A}\right) = & {} \sum _{\left( p_1,\dots ,p_i,\dots ,p_n\right) \in P_n}\sigma \left( p_1,\dots ,p_i,\dots ,p_n\right) a_{1p_1}\cdots \left( b_{p_i}+c_{p_i}\right) \cdots a_{np_i}\phantom {--}\\ = & {} \sum _{\left( p_1,\dots ,p_i,\dots ,p_n\right) \in P_n}\sigma \left( p_1,\dots ,p_i,\dots ,p_n\right) a_{1p_1}\cdots b_{p_i}\cdots a_{np_n}\\ {} & {} +\sum _{\left( p_1,\dots ,p_i,\dots ,p_n\right) \in P_n}\sigma \left( p_1,\dots ,p_i,\dots ,p_n\right) a_{1p_1}\cdots c_{p_i}\cdots a_{np_n}\\ = & {} \textrm{det}\left( \boldsymbol{A}'\right) +\textrm{det}\left( \boldsymbol{A}''\right) \!. \end{aligned}
    $$

5.  (5)   将一行的标量倍数加到另一行上，行列式的值不变；
    $$
    \begin{array}{c|ccc|} &{}\vdots &{}&{}\vdots \\ \small i\text {-th row}&{}\,a_{i1}\,&{}\ \cdots \ {} &{}\,a_{in}\,\\ &{}\vdots &{}&{}\vdots \\ \small j\text {-th row}&{}\,a_{j1}\,&{}\ \cdots \ {} &{}\,a_{jn}\,\\ &{}\vdots &{}&{}\vdots \end{array}\ =\ \begin{array}{|ccc|} \vdots &{}&{}\vdots \\ \,a_{i1}+ca_{j1}\,&{}\ \cdots \ {} &{}\,a_{in}+ca_{jn}\,\\ \vdots &{}&{}\vdots \\ a_{j1}&{}\cdots &{}a_{jn}\\ \vdots &{}&{}\vdots \end{array}\,.
    $$
    $\because$ 令 $\boldsymbol{A}'$ 为将 $\boldsymbol{A}$ 的 *j* 行乘以标量 *c* 后加到 *i* 行 ($i \ne j$) 所得的矩阵。令 $\boldsymbol{A}''$ 为将 $\boldsymbol{A}$ 的 *i* 行替换为 *j* 行所得的矩阵，则根据 (2) 有 $\det \left( \boldsymbol{A}''\right) = 0$。根据 (3) 和 (4) 可得
    $$
    \textrm{det}\left( \boldsymbol{A}'\right) \ =\ \textrm{det}\left( \boldsymbol{A}\right) + c\,\textrm{det}\left( \boldsymbol{A}''\right) \ =\ \textrm{det}\left( \boldsymbol{A}\right) \!.
    $$

类似且对称地，我们看到上述 (1)–(5) 即使将陈述中的所有行改为列也成立。我们总结行列式与矩阵初等运算之间的关系。

*   初等行运算：

    1.  (a)

        交换 $\boldsymbol{A}$ 的两行所得矩阵的行列式等于 $-\textrm{det}\left( \boldsymbol{A}\right)$。

    2.  (b)

        将矩阵 $\boldsymbol{A}$ 的一行乘以 *c* 所得矩阵的行列式等于 $c\,\textrm{det}\left( \boldsymbol{A}\right)$。

    3.  (c)

        将 $\boldsymbol{A}$ 的一行的标量倍数加到另一行所得矩阵的行列式等于 $\textrm{det}\left( \boldsymbol{A}\right)$。

*   初等列运算：

    1.  (d)

        交换 $\boldsymbol{A}$ 的两列所得矩阵的行列式等于 $-\textrm{det}\left( \boldsymbol{A}\right)$。

    2.  (e)

        将矩阵 $\boldsymbol{A}$ 的一列乘以 *c* 所得矩阵的行列式等于 $c\,\textrm{det}\left( \boldsymbol{A}\right)$。

    3.  (f)

        将 $\boldsymbol{A}$ 的一列的标量倍数加到另一列所得矩阵的行列式等于 $\textrm{det}\left( \boldsymbol{A}\right)$。



这些性质可用于计算行列式。通过初等变换，我们可以将给定的方阵化为上三角矩阵：
$$ \boldsymbol{T} = \left[ \begin{array}{cccc} a_{11}&{}*&{}\cdots &{}*\\ 0&{}a_{22}&{}\ddots &{}\vdots \\ \vdots &{}\ddots &{}\ddots &{}*\\ 0&{}\cdots &{}0&{}a_{nn}\\ \end{array}\right] \!. $$
注意，对于任何非恒等置换 $(p_1, p_2, \dots , p_n)$，都存在某个 $i$ 使得 $i > p_i$（因此在 $\boldsymbol{T}$ 中 $a_{ip_i} = 0$）。因此，
$$ \left| \boldsymbol{T} \right| \ = \ \sum _{\left( p_1,p_2,\dots ,p_n\right) \in P_n}\sigma \left( p_1,p_2,\dots ,p_n\right) a_{1p_1}a_{2p_2}\cdots a_{np_n} =\ a_{11}a_{22}\cdots a_{nn}, $$
因为求和式中除了 $a_{11}a_{22}\cdots a_{nn}$ 之外的所有项都为零。这种化简方法与我们用初等变换计算矩阵秩的方法相同，但它是一种等价变换。当交换行或列时，需要通过乘以 $-1$ 来修正值以保持等式成立。

下面是一个例子：
$$\begin{aligned} \left| \begin{array}{cccc} \,1\,&{}\,2\,&{}\,3\,\\ 2&{}3&{}1\\ 3&{}1&{}2\\ \end{array}\right| &{\mathop {=}\limits ^{\scriptstyle \text {第 2 行}-\text{第 1 行}\times 2}}& \left| \begin{array}{cccc} 1&{}\phantom {-}2&{}\phantom {-}3\\ 0&{}-1&{}-5\\ 3&{}\phantom {-}1&{}\phantom {-}2\\ \end{array}\right| \ {\mathop {=}\limits ^{\scriptstyle \text {第 3 行}-\text{第 1 行}\times 3}}\ \left| \begin{array}{cccc} 1&{}\phantom {-}2&{}\phantom {-}3\\ 0&{}-1&{}-5\\ 0&{}-5&{}-7\\ \end{array}\right| \\ &{\mathop {=}\limits ^{\scriptstyle \text {第 3 行}-\text{第 2 行}\times 5}}&\left| \begin{array}{cccc} 1&{}\phantom {-}2&{}\phantom {-}3\\ 0&{}-1&{}-5\\ 0&{}\phantom {-}0&{}\,18\\ \end{array}\right| \ =\ 1\times \left( -1\right) \times 18\ =\ -18\. \end{aligned}$$

如果在过程中主元变为零，则交换行或列：
$$\begin{aligned} \left| \begin{array}{cccc} \,0\,&{}\,2\,&{}\,2\,\\ 2&{}1&{}2\\ 3&{}2&{}3\\ \end{array}\right| &\ {\mathop {=}\limits ^{\scriptstyle \text {交换第 1 行和第 2 行}}}\ -\left| \begin{array}{cccc} \,2\,&{}\,1\,&{}\,2\,\\ 0&{}2&{}2\\ 3&{}2&{}3\\ \end{array}\right| {\mathop {=}\limits ^{\scriptstyle \text {第 3 行} - \text {第 1 行}\times \frac{3}{2}}}\ - \left| \begin{array}{ccccccc} \,2\,&{}\,1\,&{}\,2\,\\ 0&{}2&{}2\\ 0&{}\frac{1}{2}&{}0\\ \end{array}\right| \\ &{\mathop {=}\limits ^{\scriptstyle \text {第 3 行} - \text {第 2 行}\times \frac{1}{4}}}\ - \left| \begin{array}{ccccccc} \,2\,&{}\,1\,&{}\,2\,\\ 0&{}2&{}2\\ 0&{}0&{}-\frac{1}{2}\\ \end{array}\right| \ =\ -2\times 2 \times \left( -\dfrac{1}{2}\right) \ =\ 2.\phantom {aaa,} \end{aligned}$$

此外，由于初等行变换和列变换分别是由左乘和右乘初等矩阵引起的，如第 5.1 节所述，任何方阵 $\boldsymbol{A}$ 都可以通过连续应用初等行变换和列变换化为以下形式：
$$ \boldsymbol{J}_1\boldsymbol{AJ}_2\ =\ \left[ \begin{array}{ccccccc} \,1\,&{}\,0\,&{}\ \cdots \ {} &{}\ \cdots \ {} &{}\ \cdots \ {} &{}\,0\,\\ 0&{}\ \ddots \ {} &{}\ \ddots \ {} &{}&{}&{}\vdots \\ \vdots &{}\ \ddots \ {} &{}1&{}\ \ddots \ {} &{}&{}\vdots \\ \vdots &{}&{}\ \ddots \ {} &{}0&{}\ \ddots \ {} &{}\vdots \\ \vdots &{}&{}&{}\ \ddots \ {} &{}\ \ddots \ {} &{}0\\ 0&{}\cdots &{}\cdots &{}\cdots &{}0&{}0 \end{array}\right] \!, $$
其中 $\boldsymbol{J}_1$ 和 $\boldsymbol{J}_2$ 是初等矩阵的乘积。

让我们通过下面的例子看看这种变换是如何实现的。
$$\begin{aligned} {} & {} \left[ \begin{array}{ccc} \,1\,&{}\,2\,&{}\,3\,\\ 2&{}3&{}1\\ 1&{}0&{}-7\\ \end{array}\right] {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {第 2 行} - \text {第 1 行}\times 2}} \left[ \begin{array}{ccc} \,1\,&{}\,2\,&{}\,3\,\\ 0&{}-1&{}-5\\ 1&{}0&{}-7\\ \end{array}\right] {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {第 3 行} - \text {第 1 行}}} \left[ \begin{array}{ccc} \,1\,&{}\,2\,&{}\,3\,\\ 0&{}-1&{}-5\\ 0&{}-2&{}-10\\ \end{array}\right] \\ {} & {} {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {第 2 行乘以}\ -1}} \left[ \begin{array}{ccc} \,1\,&{}\,2\,&{}\,3\,\\ 0&{}1&{}5\\ 0&{}-2&{}-10\\ \end{array}\right] {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {第 3 行} + \text {第 2 行}\times 2}} \left[ \begin{array}{ccc} \,1\,&{}\,2\,&{}\,3\,\\ 0&{}1&{}5\\ 0&{}0&{}0\\ \end{array}\right] {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {第 2 列} - \text {第 1 列}\times 2}}\\ {} & {} \left[ \begin{array}{ccc} \,1\,&{}\,0\,&{}\,3\,\\ 0&{}1&{}5\\ 0&{}0&{}0\\ \end{array}\right] {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {第 3 列} - \text {第 1 列}\times 3}} \left[ \begin{array}{ccc} \,1\,&{}\,0\,&{}\,0\,\\ 0&{}1&{}5\\ 0&{}0&{}0\\ \end{array}\right] {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {第 3 列} - \text {第 2 列}\times 5}} \left[ \begin{array}{ccc} \,1\,&{}\,0\,&{}\,0\,\\ 0&{}1&{}0\\ 0&{}0&{}0\\ \end{array}\right] \!. \end{aligned}$$

令 $\boldsymbol{J}_0$ 为上述等式右边的矩阵；即 $\boldsymbol{J}_1\boldsymbol{AJ}_2 = \boldsymbol{J}_0$。$\boldsymbol{J}_0$ 的秩等于对角线上 1 的个数，并且由于 $\boldsymbol{J}_1$ 和 $\boldsymbol{J}_2$ 是可逆矩阵，它等于 $\boldsymbol{A}$ 的秩。

容易看出
$$ \det \left( \boldsymbol{E}_1^{(i,j,c)}\right) \ =\ 1,\qquad \det \left( \boldsymbol{E}_2^{(i,j)}\right) \ =\ -1,\qquad \det \left( \boldsymbol{E}_3^{(i,c)}\right) \ =\ c. $$
由此以及初等变换与行列式的关系，我们有
$$ \det \left( \boldsymbol{AE}\right) \ =\ \det \left( \boldsymbol{EA}\right) \ =\ \det \left( \boldsymbol{E})\det (\boldsymbol{A}\right) \qquad \qquad \cdots \qquad (*) $$
对于任意矩阵 $\boldsymbol{A}$ 和初等矩阵 $\boldsymbol{E}$ 成立。此外，即使 $\boldsymbol{E}$ 是初等矩阵的乘积，这些等式也成立（对 $\boldsymbol{E}$ 中包含的初等矩阵数量进行归纳）。

由 (*) 我们有
$$ \det \left( \boldsymbol{J}_0\right) \ =\ \det \left( \boldsymbol{J}_1\boldsymbol{A}\boldsymbol{J}_2\right) \ =\ \det \left( \boldsymbol{J}_1\right) \det \left( \boldsymbol{A}\boldsymbol{J}_2\right) \ =\ \det \left( \boldsymbol{J}_1)\det (\boldsymbol{A}\right) \det \left( \boldsymbol{J}_2\right) \!. $$
因此，我们发现
$$ \boldsymbol{A} \text { 是可逆的}\ \Leftrightarrow \ \boldsymbol{J}_0 \text { 是可逆的} \ \Leftrightarrow \ \det \left( \boldsymbol{J}_0\right) \ne 0\ \Leftrightarrow \det \left( \boldsymbol{A}\right) \ne 0\. $$
当 $\boldsymbol{A}$ 是 $n$ 阶矩阵时，上述条件也等价于
$$ \textrm{rank}\left( \boldsymbol{A}\right) \ =\ n. $$
因为 $\boldsymbol{J}_1$ 和 $\boldsymbol{J}_2$ 有逆矩阵，我们有 $\boldsymbol{A}\ =\ {\boldsymbol{J}_1}^{-1}\boldsymbol{J}_0{\boldsymbol{J}_2}^{-1}$。由于初等矩阵的逆矩阵也是初等矩阵，$\boldsymbol{A}$ 可以表示为初等矩阵和 $\boldsymbol{J}_0$ 的乘积。特别地，如果 $\boldsymbol{A}$ 是可逆矩阵，那么 $\boldsymbol{J}_0$ 是单位矩阵 $\boldsymbol{I}$，因此 $\boldsymbol{A}$ 可以写成初等矩阵的乘积。

这里，我们给出以下重要的行列式*乘积公式*：
$$ \textrm{det}\left( \boldsymbol{A}\boldsymbol{B}\right) \ =\ \textrm{det}\left( \boldsymbol{A}\right) \textrm{det}\left( \boldsymbol{B}\right) \!, $$
其中 $\boldsymbol{A}$ 和 $\boldsymbol{B}$ 是同阶方阵。事实上，如果 $\boldsymbol{A}$ 或 $\boldsymbol{B}$ 不可逆，那么 $\boldsymbol{AB}$ 也不可逆，公式两边都为 0。如果 $\boldsymbol{A}$ 和 $\boldsymbol{B}$ 都可逆，它们就是初等矩阵的乘积，公式由 (*) 成立。

NumPy 中实现了计算行列式的函数 `det`。
![](img/524968_1_En_5_Figs_HTML.png)



根据行列式的定义，所有分量均为整数的行列式其结果也应为整数，但`C`和`D`的计算结果存在一些误差。特别是，`C`的行列式必须为 0。这是由于在初等运算过程中，当主元设为 1 时出现了除法误差。让我们尝试用非正则的大型矩阵进行实验。

**程序：** `error.py`
**第 7 行：** 随机生成的`G`是一个 20 阶的非正则方阵，其秩为 19。

`G`的行列式必须为 0，但数值结果与之前的结果相比存在非常大的误差，而`matrix_rank`返回了正确的值。要判断一个矩阵是否正则，我们应该使用 NumPy 中的`matrix_rank`。读者可以更改上述代码中的随机种子和矩阵大小。

SymPy 不会产生上述错误。它还能计算包含符号的行列式。

### 练习 5.7

编写一个程序，随机创建 10000 个给定阶数`n`的方阵，其元素为 0 到 10 之间的整数。统计几个不同`n`值下的正则矩阵数量。

### 练习 5.8

以下程序生成两个矩阵。使用初等运算，手动计算生成矩阵的行列式。

**程序：** `prob_det.py`
**第 15、16 行：** 随机生成两个矩阵，一个行列式为零，另一个行列式非零。

最后，我们补充一些关于行列式的重要结果。对于方阵`A`，我们有
$$ \det \,\bigl (\boldsymbol{A}^\textrm{T}\bigr )\ =\ \det \left( \boldsymbol{A}\right) \!, \qquad \det \left( \boldsymbol{A}^*\right) \ =\ \overline{\det \left( \boldsymbol{A}\right) }. $$

设`A` = $$\left[ \begin{array}{cccc} a_{11}&\cdots &a_{1n}\\ \vdots &\ddots &\vdots \\ a_{n1}&\cdots &a_{nn}\\ \end{array}\right]$$，则 $$\boldsymbol{A}^\textrm{T} = \left[ \begin{array}{cccc} a_{11}&\cdots &a_{n1}\\ \vdots &\ddots &\vdots \\ a_{1n}&\cdots &a_{nn}\\ \end{array}\right]$$。`A^T`的行列式是通过将`A`的行列式定义表达式中的行下标替换为列下标得到的，即，
$$ \left| \boldsymbol{A}^\textrm{T}\right| \ =\ \left| \begin{array}{cccc} a_{11}&a_{21}&\cdots &a_{n1}\\ a_{12}&a_{22}&\cdots &a_{n2}\\ \vdots &\vdots &\ddots &\vdots \\ a_{1n}&a_{2n}&\cdots &a_{nn}\\ \end{array}\right| \ =\ \sum _{\left( p_1,p_2,\dots ,p_n\right) \in P_n}\sigma \left( p_1,p_2,\dots ,p_n\right) a_{p_11}a_{p_22}\cdots a_{p_nn}. $$

通过重新排列下表中左侧表格的数对 $$\begin{array}{|c|}\hline i\\ \hline p_i\\ \hline \end{array}$$，我们可以将其变换为右侧的表格：
$$ \begin{array}{|c|c|c|c|} \hline 1&2&\cdots &n\\ \hline p_1&p_2&\cdots &p_n\\ \hline \end{array} \quad \longrightarrow \quad \begin{array}{|c|c|c|c|} \hline q_1&q_2&\cdots &q_n\\ \hline 1&2&\cdots &n\\ \hline \end{array}\,. $$

那么，$$\left( q_1,q_2,\dots ,q_n\right) \in P_n$$ 且 $$a_{p_11}a_{p_22}\cdots a_{p_nn}=a_{1q_1}a_{2q_2}\cdots a_{nq_n}$$ 成立。这个变换可以通过一系列迭代对换完成，它将恒等置换 $$\left( 1, 2, \dots , n\right)$$ 变换为 $$\left( q_1,q_2,\dots ,q_n\right)$$，同时将 $$\left( p_1,p_2,\dots ,p_n\right)$$ 变换为 $$\left( 1, 2, \dots , n\right)$$。由此可得 $$\sigma \left( q_1,q_2, \dots ,q_n\right) =\sigma \left( p_1,p_2,\dots ,p_n\right)$$。因此，上述 $$\big |\boldsymbol{A}^\textrm{T}\big |$$ 方程的最右侧公式等于`A`的行列式定义表达式，于是我们有 $$\det \,\bigl (\boldsymbol{A}^\textrm{T}\bigr ) = \det \left( \boldsymbol{A}\right)$$。同时我们有
$$ \det \left( \boldsymbol{A}^*\right) \ =\ \overline{\det \bigl (\boldsymbol{A}^T\bigr )}\ =\ \overline{\det \left( \boldsymbol{A}\right) }. $$

对于正则矩阵`V`，我们有
$$ \big |\boldsymbol{V}^{-1}\big |\ =\ \left| \boldsymbol{V}\right| ^{-1}, $$
因为 $$\left| \boldsymbol{V}\right| \bigl |\boldsymbol{V}^{-1}\bigr | = \bigl |\boldsymbol{VV}^{-1}\bigr | = \left| \boldsymbol{I}\right| = 1$$。所以，如果`A`和`B`相似，即 $$\boldsymbol{B} = \boldsymbol{V}^{-1}\boldsymbol{AV}$$，那么
$$ \left| \boldsymbol{B}\right| \ =\ \big |\boldsymbol{V}^{-1}\boldsymbol{AV}\big |\ =\ \left| \boldsymbol{V}\right| ^{-1}\left| \boldsymbol{A}\right| \left| \boldsymbol{V}\right| \ =\ \left| \boldsymbol{A}\right| \!. $$

因此，行列式在本章开头所述的意义下是一个矩阵不变量。

## 5.4 迹



对于一个 $n$ 阶方阵 $\boldsymbol{A}$，其 *迹* 定义为 $\boldsymbol{A}$ 所有对角线元素之和，记作 $\textrm{Tr}\left( \boldsymbol{A}\right)$。对于 $n$ 阶方阵 $\boldsymbol{A}$ 和 $\boldsymbol{B}$ 以及 $c\in \mathbb {K}$，以下等式成立：

$$
\begin{aligned}
&1.\; \textrm{Tr}\left( \boldsymbol{A}+\boldsymbol{B}\right) =\textrm{Tr}\left( \boldsymbol{A}\right) +\textrm{Tr}\left( \boldsymbol{B}\right) \qquad \qquad \qquad \quad 2.\; \textrm{Tr}\left( c\boldsymbol{A}\right) =c\,\textrm{Tr}\left( \boldsymbol{A}\right) \\
&3.\; \textrm{Tr}\left( \boldsymbol{A}^*\right) =\overline{\textrm{Tr}\left( \boldsymbol{A}\right) }\qquad \qquad \qquad \qquad \qquad \qquad \qquad \, 4.\; \textrm{Tr}\left( \boldsymbol{AB}\right) =\textrm{Tr}\left( \boldsymbol{BA}\right) .
\end{aligned}
$$

等式 1–3 可直接由定义得出。让我们来证明等式 4。设 $\boldsymbol{E}$ 是一个 $n$ 阶对角矩阵或初等矩阵。通过简单计算可得 $\textrm{Tr}\left( \boldsymbol{AE}\right) =\textrm{Tr}\left( \boldsymbol{EA}\right)$。如前一节所述，任何 $n$ 阶方阵 $\boldsymbol{B}$ 都可以表示为初等矩阵与一个对角矩阵的乘积，反复利用这一事实，我们得到 $\textrm{Tr}\left( \boldsymbol{AB}\right) =\textrm{Tr}\left( \boldsymbol{BA}\right)$。

接下来，我们证明迹在某种意义上是唯一的。设 $M_n\left( \mathbb {K}\right)$ 表示 $\mathbb {K}$ 上所有 $n$ 阶方阵构成的线性空间。假设一个线性映射 $\varphi :M_n\left( \mathbb {K}\right) \rightarrow \mathbb {K}$ 满足对任意 $\boldsymbol{A}, \boldsymbol{B} \in M_n\left( \mathbb {K}\right)$ 都有 $\varphi \left( \boldsymbol{AB}\right) =\varphi \left( \boldsymbol{BA}\right)$。让我们证明存在 $\alpha \in \mathbb {K}$，使得对任意 $\boldsymbol{A} \in M_n\left( \mathbb {K}\right)$ 都有 $\varphi \left( \boldsymbol{A}\right) =\alpha \,\textrm{Tr}\left( \boldsymbol{A}\right)$。

对于 $1 \leqq i, j \leqq n$，设 $\boldsymbol{U}_{ij}\in M_n\left( \mathbb {K}\right)$ 是一个矩阵，其中仅 $\left( i,j\right)$ 元素为 1，其余元素均为 0。它们被称为 *矩阵单位*。所有矩阵单位的集合构成了线性空间 $M_n\left( \mathbb {K}\right)$ 的一组基。注意 $\textrm{Tr}\left( \boldsymbol{U}_{ij}\right) = \delta _{ij}$ 成立。因此，要证明我们的断言，只需证明存在常数 $\alpha \in \mathbb {K}$，使得 $\varphi \left( \boldsymbol{U}_{ij}\right) = \alpha \,\delta _{ij}$。

设 $i \ne j$。由于 $\boldsymbol{U}_{ij}=\boldsymbol{U}_{ij}\boldsymbol{U}_{jj}$ 且 $\boldsymbol{U}_{jj}\boldsymbol{U}_{ij}=\boldsymbol{O}$，我们有
$$
\varphi \left( \boldsymbol{U}_{ij}\right) \ =\ \varphi \left( \boldsymbol{U}_{ij}\boldsymbol{U}_{jj}\right) \ =\ \varphi \left( \boldsymbol{U}_{jj}\boldsymbol{U}_{ij}\right) \ =\ \varphi \left( \boldsymbol{O}\right) \ =\ 0.
$$

由于 $\boldsymbol{U}_{ii}=\boldsymbol{E}_2^{\left( i,j\right) }\boldsymbol{U}_{jj}\boldsymbol{E}_2^{\left( i,j\right) }$ 且 $\boldsymbol{E}_2^{\left( i,j\right) }\boldsymbol{E}_2^{\left( i,j\right) }=\boldsymbol{I}$，我们有
$$
\varphi \left( \boldsymbol{U}_{ii}\right) \ =\ \varphi \left( \boldsymbol{E}_2^{\left( i,j\right) }\boldsymbol{U}_{jj}\boldsymbol{E}_2^{\left( i,j\right) }\right) \ =\ \varphi \left( \boldsymbol{U}_{jj}\boldsymbol{E}_2^{\left( i,j\right) }\boldsymbol{E}_2^{\left( i,j\right) }\right) \ =\ \varphi \left( \boldsymbol{U}_{jj}\right)\!.
$$

令 $\alpha = \varphi (\boldsymbol{U}_{ii})$，则对任意 $i$ 和 $j$ 都有 $\varphi \left( \boldsymbol{U}_{ij}\right) = \alpha \,\delta _{ij}$。

更一般地，对于任意线性映射 $\varphi :M_n\left( \mathbb {K}\right) \rightarrow \mathbb {K}$，存在 $\boldsymbol{X}\in M_n\left( \mathbb {K}\right)$ 使得
$$
\varphi \left( \boldsymbol{A}\right) \ =\ \textrm{Tr}\left( \boldsymbol{AX}\right)
$$
对所有 $\boldsymbol{A}\in M_n\left( \mathbb {K}\right)$ 成立。实际上，$\boldsymbol{X}$ 由下式给出
$$
\boldsymbol{X}\ =\ \left[ \begin{array}{ccccccc}
\varphi \left( \boldsymbol{U}_{11}\right) &{}\varphi \left( \boldsymbol{U}_{21}\right) &{}\cdots &{}\varphi \left( \boldsymbol{U}_{n1}\right) \\[6pt]
\varphi \left( \boldsymbol{U}_{12}\right) &{}\varphi \left( \boldsymbol{U}_{22}\right) &{}\cdots &{}\varphi \left( \boldsymbol{U}_{n2}\right) \\[6pt]
\vdots &{}\vdots &{}\ddots &{}\vdots \\[6pt]
\varphi \left( \boldsymbol{U}_{1n}\right) &{}\varphi \left( \boldsymbol{U}_{2n}\right) &{}\cdots &{}\varphi \left( \boldsymbol{U}_{nn}\right) \\
\end{array}\right]\!.
$$

练习 5.9



本节上述论证中存在一些小的缺口和遗漏。第一部分我们提到“可直接得出”、“一个简单的计算”以及“反复使用此事实”，这些表述中包含一些缺口。第二部分，我们省略了`$\boldsymbol{X}$`存在性的证明。现在逐一填补这些缺口。

最后，我们证明迹也是一个矩阵不变量。事实上，对于同阶的方阵`$\boldsymbol{A}$`和`$\boldsymbol{V}$`，其中`$\boldsymbol{V}$`是可逆的，我们有
$$
\textrm{Tr}\,\bigl (\boldsymbol{V}^{-1}\boldsymbol{AV}\bigr )\ =\ \textrm{Tr}\,\bigl (\boldsymbol{A}\boldsymbol{V}\boldsymbol{V}^{-1}\bigr )\ =\ \textrm{Tr}\left( \boldsymbol{A}\right) \!.
$$

## 5.5 线性方程组

本节，我们给出求解*线性方程组*（或简称*线性系统*）的方法
$$
\left\{ \begin{matrix} a_{11}x_1+a_{12}x_2+\cdots +a_{1n}x_n&{}=&{}b_1\\ a_{21}x_1+a_{22}x_2+\cdots +a_{2n}x_n&{}=&{}b_2\\ &{}\vdots &{}\\ a_{m1}x_1+a_{m2}x_2+\cdots +a_{mn}x_n&{}=&{}b_m\\ \end{matrix} \right.
$$
其中系数`$a_{ij} \in \mathbb {K}$` `$ (1 \leqq i \leqq m, 1 \leqq j \leqq n) $`，未知变量为`$x_j\ (1 \leqq j \leqq n)$`。为了求解此方程组，我们首先制作如下表格：
$$
\begin{array}{cccc|c} x_1&{}x_2&{}\cdots &{}x_n&{}\\ \hline a_{11}&{}a_{12}&{}\cdots &{}a_{1n}&{}b_1\\ a_{21}&{}a_{22}&{}\cdots &{}a_{2n}&{}b_2\\ \vdots &{}\vdots &{}&{}\vdots \\ a_{m1}&{}a_{m2}&{}\cdots &{}a_{mn}&{}b_m\\ \hline \end{array}
$$
这里，我们称`$(a_{i1},\ a_{i2},\ \dots ,\ a_{in},\ b_i)$`为第*i*行，其中`$i=1,2,\dots , m$`。同时，第*j*列由`$x_j,\ a_{1j},\ a_{2j},\ \dots ,\ a_{mj}$`组成，其中`$j=1,2,\dots , n$`。我们将通过应用以下规则来变换此表格：

1.  所有三种类型的初等行变换。
2.  交换一对列的操作。

这些操作对应于线性方程组的以下变换：

1.  (a) 将一个方程加上另一个方程的*c*倍。
    (b) 交换两个方程的位置。
    (c) 将一个方程乘以`$c\not =0$`。
2.  对于每个方程，交换左侧`$x_i$`和`$x_j$`项的位置，其中`$(1 \leqq i < j \leqq n)$`。



多次应用这些初等运算，我们将表格变换为以下形式：
![$$ \begin{array}{ccccccc|l} x_1'&amp;{}x_2'&amp;{}\cdots &amp;{}x_k'&amp;{}x'_{k+1}&amp;{}\cdots &amp;{}x_n'&amp;{}\\ \hline a_{11}'&amp;{}a_{12}'&amp;{}\cdots &amp;{}a_{1k}'&amp;{}a'_{k+1}&amp;{}\cdots &amp;{}a_{1n}'&amp;{}\,b_1'\\ 0&amp;{}a_{22}'&amp;{}\cdots &amp;{}a_{2k}'&amp;{}a'_{2k+1}&amp;{}\cdots &amp;{}a_{2n}'&amp;{}\,b_2'\\ \vdots &amp;{}\vdots &amp;{}\ddots &amp;{}\vdots &amp;{}&amp;{}\vdots &amp;{}\vdots \\ 0&amp;{}0&amp;{}\cdots &amp;{}a_{kk}'&amp;{}a'_{kk+1}&amp;{}\cdots &amp;{}a_{kn}'&amp;{}\,b_k'\\ 0&amp;{}0&amp;{}\cdots &amp;{}0&amp;{}0&amp;{}\cdots &amp;{}0&amp;{}\,b_{k+1}'\\ \vdots &amp;{}\vdots &amp;{}\vdots &amp;{}\vdots &amp;{}\vdots &amp;{}\ddots &amp;{}\vdots \\ 0&amp;{}0&amp;{}\cdots &amp;{}0&amp;{}0&amp;{}\cdots &amp;{}0&amp;{}\,b_m'\\ \hline \ \end{array}\qquad (a_{11}'a_{22}'\cdots a_{kk}'\ \not =\ 0). $$](img/524968_1_En_5_Chapter_TeX_Equ55.png)

与此对应，原线性方程组被变换为以下等价线性方程组：
![$$ \ \left\{ \begin{array}{ccccccccccccccl} a_{11}'x_1'&amp;{}+&amp;{}a_{12}'x_2'&amp;{}+&amp;{}\cdots &amp;{}+&amp;{}a_{1k}'x_k'&amp;{}+&amp;{}a'_{1k+1}x'_{k+1}&amp;{}+&amp;{}\cdots &amp;{}+&amp;{}a_{1n}'x_n'&amp;{}=&amp;{}b_1'\\ &amp;{}&amp;{}a_{22}'x_2'&amp;{}+&amp;{}\cdots &amp;{}+&amp;{}a_{2k}'x_k'&amp;{}+&amp;{}a'_{2k+1}x'_{k+1}&amp;{}+&amp;{}\cdots &amp;{}+&amp;{}a_{2n}'x_n'&amp;{}=&amp;{}b_2'\\ &amp;{}&amp;{}&amp;{}&amp;{}\ddots &amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}\vdots &amp;{}&amp;{}\vdots \\ &amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}a_{kk}'x_k'&amp;{}+&amp;{}a'_{kk+1}x'_{k+1}&amp;{}+&amp;{}\cdots &amp;{}+&amp;{}a_{kn}'x_n'&amp;{}=&amp;{}b_k'\\ &amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}\phantom {--}0\,x'_{k+1}&amp;{}+&amp;{} \cdots &amp;{}+&amp;{}\phantom {-}0\,x'_n&amp;{}=&amp;{}b_{k+1}'\\ &amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}\ddots &amp;{}&amp;{}\vdots &amp;{}\vdots \\ &amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}&amp;{}\phantom {-}0\,x'_n&amp;{}=&amp;{}b_m'\,.\\ \end{array} \right. $$](img/524968_1_En_5_Chapter_TeX_Equ56.png)

如果 ![$$b_{k+1}',\dots ,b_m'$$](img/524968_1_En_5_Chapter_TeX_IEq288.png) 中至少有一个不为零，则此方程组无解。当所有 ![$$b_{k+1}',\dots ,b_m'$$](img/524968_1_En_5_Chapter_TeX_IEq289.png) 均为 0 时，![$$x_{k+1}',\dots ,x_n'$$](img/524968_1_En_5_Chapter_TeX_IEq290.png) 可以是任意常数。特别地，当 ![$$k=n=m$$](img/524968_1_En_5_Chapter_TeX_IEq291.png) 时，它有唯一解。

让我们通过以下例子来看。我们尝试求解
![$$ \left\{ \begin{array}{rrrrrrr} x&amp;{}+&amp;{}2y&amp;{}+&amp;{}3z&amp;{}=&amp;{}6\phantom {.}\\ 2x&amp;{}+&amp;{}3y&amp;{}+&amp;{}4z&amp;{}=&amp;{}9\phantom {.}\\ 3x&amp;{}+&amp;{}4y&amp;{}+&amp;{}5z&amp;{}=&amp;{}10.\\ \end{array} \right. $$](img/524968_1_En_5_Chapter_TeX_Equ57.png)

表格变换如下：
![$$ \begin{array}{rrr|r} \,x\,&amp;{}\,y\,&amp;{}\,z\,&amp;{}\\ \hline \,1\,&amp;{}\,2\,&amp;{}\,3\,&amp;{}6\\ \,2\,&amp;{}\,3\,&amp;{}\,4\,&amp;{}9\\ \,3\,&amp;{}\,4\,&amp;{}\,5\,&amp;{}10\\ \end{array} \ {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {2nd row}-\text {1st row}\times 2}}\ \begin{array}{rrr|r} x&amp;{}y&amp;{}z\,&amp;{}\\ \hline 1&amp;{}2&amp;{}3\,&amp;{}6\\ 0&amp;{}-1&amp;{}-2\,&amp;{}-3\\ 3&amp;{}4&amp;{}5\,&amp;{}10\\ \end{array} $$](img/524968_1_En_5_Chapter_TeX_Equ58.png)

![$$ \ {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {3rd row}-\text {1st row}\times 3}}\ \begin{array}{rrr|r} x&amp;{}y&amp;{}z\,&amp;{}\\ \hline 1&amp;{}2&amp;{}3\,&amp;{}6\\ 0&amp;{}-1&amp;{}-2\,&amp;{}-3\\ 0&amp;{}-2&amp;{}-4\,&amp;{}-8\\ \end{array} \ {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {3rd row}-\text {2nd row}\times 2}}\ \begin{array}{rrr|r} x&amp;{}y&amp;{}z\,&amp;{}\\ \hline 1&amp;{}2&amp;{}3\,&amp;{}6\\ 0&amp;{}-1&amp;{}-2\,&amp;{}-3\\ 0&amp;{}0&amp;{}0\,&amp;{}-2\\ \end{array} \!\begin{array}{l} \\ \\ \\ .\\ \end{array} $$](img/524968_1_En_5_Chapter_TeX_Equ59.png)

因此，线性方程组最终被变换为
![$$ \left\{ \begin{array}{rrrrrrr} x&amp;{}+&amp;{}2y&amp;{}+&amp;{}3z&amp;{}=&amp;{}\ 6\phantom {,}\\ &amp;{}-&amp;{}y&amp;{}-&amp;{}2z&amp;{}=&amp;{}-3\phantom {,}\\ &amp;{}&amp;{}&amp;{}&amp;{}0z&amp;{}=&amp;{}-2.\\ \end{array} \right. $$](img/524968_1_En_5_Chapter_TeX_Equ60.png)

此方程组无解。接下来，考虑以下方程组：
![$$ \left\{ \begin{array}{rrrrrrr} x&amp;{}+&amp;{}2y&amp;{}+&amp;{}3z&amp;{}=&amp;{}6\phantom {,}\\ 2x&amp;{}+&amp;{}3y&amp;{}+&amp;{}4z&amp;{}=&amp;{}9\phantom {,}\\ 3x&amp;{}+&amp;{}4y&amp;{}+&amp;{}5z&amp;{}=&amp;{}12.\\ \end{array} \right. $$](img/524968_1_En_5_Chapter_TeX_Equ61.png)

应用初等运算，表格最终变换为
![$$ \begin{array}{rrr|r} x&amp;{}y&amp;{}z\,&amp;{}\\ \hline 1&amp;{}2&amp;{}3\,&amp;{}6\\ 0&amp;{}-1&amp;{}-2\,&amp;{}-3\\ 0&amp;{}0&amp;{}0\,&amp;{}0\\ \end{array} \!\begin{array}{l} \\ \\ \\ .\\ \end{array} $$](img/524968_1_En_5_Chapter_TeX_Equ62.png)

因此，我们得到等价线性方程组
![$$ \left\{ \begin{array}{rrrrrrr} x&amp;{}+&amp;{}2y&amp;{}+&amp;{}3z&amp;{}=&amp;{}6\phantom {,}\\ &amp;{}-&amp;{}y&amp;{}-&amp;{}2z&amp;{}=&amp;{}-3\phantom {,}\\ &amp;{}&amp;{}&amp;{}&amp;{}0z&amp;{}=&amp;{}0.\\ \end{array} \right. $$](img/524968_1_En_5_Chapter_TeX_Equ63.png)

从下往上观察这些方程，`z` 可以是任意常数。中间方程给出 ![$$y=3-2z$$](img/524968_1_En_5_Chapter_TeX_IEq292.png)，将其代入最上方的方程得到 ![$$x=z$$](img/524968_1_En_5_Chapter_TeX_IEq293.png)。因此解为
![$$ \left\{ \begin{array}{rcl} x&amp;{}=&amp;{}z\\ y&amp;{}=&amp;{}3-2z\\ z&amp;{}:&amp;{}\text {arbitrary}.\\ \end{array} \right. $$](img/524968_1_En_5_Chapter_TeX_Equ64.png)

最后，考虑线性方程组
![$$ \left\{ \begin{array}{rrrrrrr} x&amp;{}+&amp;{}2y&amp;{}+&amp;{}3z&amp;{}=&amp;{}6\phantom {,} \\ 2x&amp;{}+&amp;{}3y&amp;{}+&amp;{}z&amp;{}=&amp;{}9\phantom {,} \\ 3x&amp;{}+&amp;{}y&amp;{}+&amp;{}2z&amp;{}=&amp;{}12.\\ \end{array} \right. $$](img/524968_1_En_5_Chapter_TeX_Equ65.png)

表格变换如下：
![$$ \begin{array}{rrr|r} \,x\,&amp;{}\,y\,&amp;{}\,z\,&amp;{}\\ \hline \,1\,&amp;{}\,2\,&amp;{}\,3\,&amp;{}6\\ \,2\,&amp;{}\,3\,&amp;{}\,1\,&amp;{}9\\ \,3\,&amp;{}\,1\,&amp;{}\,2\,&amp;{}12\\ \end{array} \ {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {2nd row}-\text {1st row}\times 2}}\ \begin{array}{rrr|r} x&amp;{}y&amp;{}z\,&amp;{}\\ \hline 1&amp;{}2&amp;{}3\,&amp;{}6\\ 0&amp;{}-1&amp;{}-5\,&amp;{}-3\\ 3&amp;{}1&amp;{}2\,&amp;{}12\\ \end{array} $$](img/524968_1_En_5_Chapter_TeX_Equ66.png)

![$$ \ {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {3rd row}-\text {1st row}\times 3}}\ \begin{array}{rrr|r} x&amp;{}y&amp;{}z\,&amp;{}\\ \hline 1&amp;{}2&amp;{}3\,&amp;{}6\\ 0&amp;{}-1&amp;{}-5\,&amp;{}-3\\ 0&amp;{}-5&amp;{}-7\,&amp;{}-6\\ \end{array} \ {\mathop {\longrightarrow }\limits ^{\scriptstyle \text {3rd row}-\text {2nd row}\times 5}}\ \begin{array}{rrr|r} x&amp;{}y&amp;{}z\,&amp;{}\\ \hline 1&amp;{}2&amp;{}3\,&amp;{}6\\ 0&amp;{}-1&amp;{}-5\,&amp;{}-3\\ 0&amp;{}0&amp;{}18\,&amp;{}9\\ \end{array} \!\begin{array}{l} \\ \\ \\ .\\ \end{array} $$](img/524968_1_En_5_Chapter_TeX_Equ67.png)

因此，我们得到等价方程组
![$$ \left\{ \begin{array}{rrrrrrr} x&amp;{}+&amp;{}2y&amp;{}+&amp;{}3z&amp;{}=&amp;{}6\phantom {,}\\ &amp;{}-&amp;{}y&amp;{}-&amp;{}5z&amp;{}=&amp;{}-3\phantom {,}\\ &amp;{}&amp;{}&amp;{}&amp;{}18z&amp;{}=&amp;{}9,\\ \end{array} \right. $$](img/524968_1_En_5_Chapter_TeX_Equ68.png)

求解此方程组，我们得到唯一解 ![$$\left( x, y, z\right) =\left( \dfrac{7}{2}, \dfrac{1}{2}, \dfrac{1}{2}\right) $$](img/524968_1_En_5_Chapter_TeX_IEq294.png)。



上述方法被称为*高斯消元法*。变换表格的第一个过程称为*前向消元*，而从下往上求解方程的第二个过程称为*回代*。

使用矩阵和向量，线性系统表示为
$$ \boldsymbol{A}\boldsymbol{x}\ =\ \boldsymbol{b} $$
其中
$$ \boldsymbol{A}\ =\ \left[ \begin{array}{ccccccc} a_{11}&{}a_{12}&{}\cdots &{}a_{1n}\\ a_{21}&{}a_{22}&{}\cdots &{}a_{2n}\\ \vdots &{}\vdots &{}&{}\vdots \\ a_{m1}&{}a_{m2}&{}\cdots &{}a_{mn}\\ \end{array}\right] \!,\qquad \boldsymbol{x}\ =\ \left[ \begin{array}{ccccccc} x_1\\ x_2\\ \vdots \\ x_n\\ \end{array}\right] \!,\qquad \boldsymbol{b}\ =\ \left[ \begin{array}{ccccccc} b_1\\ b_2\\ \vdots \\ b_m\\ \end{array}\right] \!. $$
如果
$$ \boldsymbol{A}=\left[ \begin{array}{ccccccc}\boldsymbol{a}_1&\boldsymbol{a}_2&\cdots &\boldsymbol{a}_n\end{array}\right] $$
，它也可以写成
$$ x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n\ =\ \boldsymbol{b}. $$
我们称
$$ \boldsymbol{A} $$
为*系数矩阵*，称
$$ \boldsymbol{A}' = \left[ \begin{array}{ccccccc}\boldsymbol{a}_1&\boldsymbol{a}_2&\cdots &\boldsymbol{a}_n&\boldsymbol{b}\end{array}\right] $$
为该方程组的*增广系数矩阵*。使用这些记号，该方程组有解，当且仅当
$$ x_1\boldsymbol{a}_1+x_2\boldsymbol{a}_2+\cdots +x_n\boldsymbol{a}_n=\boldsymbol{b} $$
有解，当且仅当
$$ \boldsymbol{b}\in \left\langle \boldsymbol{a}_1,\boldsymbol{a}_2,\cdots ,\boldsymbol{a}_n\right\rangle $$
，当且仅当秩
$$ \boldsymbol{A} = $$
秩
$$ \boldsymbol{A'} $$
。

我们可以使用 SymPy 来求解线性系统，如第 3.​1 节所述。我们使用 `linalg` 模块的 `solve` 函数，其中矩阵
$$ \boldsymbol{A} $$
和向量
$$ \boldsymbol{b} $$
作为参数给出。该方程组必须有唯一解，解以数组类对象的形式返回。

![](img/524968_1_En_5_Figy_HTML.png)

### 练习 5.10

以下程序随机生成一个包含未知变量 *x*、*y*、*z* 的线性系统问题。通过改变参数，它可以生成有解或无解的问题，或者有唯一解或有无穷多解的问题。它以 LaTeX 数学模式代码打印出创建的问题。它还输出解。请手动求解输出的问题。

**程序：** `prob_eqn.py`

![](img/524968_1_En_5_Figz_HTML.png)

**第 5–13 行：** 变量 `m` 和 `n` 分别是系数矩阵和增广矩阵的秩。增广系数矩阵的元素取自列表 `P`。函数 `f` 使用这些参数随机生成一个问题，并以 LaTeX 格式打印出来。同时，解也以 Python 字典的形式打印出来。

**第 16 行：** 赋值 `m, n = 3, 3` 给出一个有唯一解的线性系统，赋值 `m, n = 2, 2` 给出一个有无穷多解的系统，而 `m, n = 2, 3` 给出一个无解的系统。

![](img/524968_1_En_5_Figaa_HTML.png)

运行上述程序，我们得到线性系统
$$ \left[ \begin{array}{cccc} \,3\, &{}\, 2\, &{}\, 3\,\\ 8 &{} 6 &{} 2\\ 7 &{} 5 &{} 4\end{array}\right] \left[ \begin{array}{cccc} x\\ y\\ z\end{array}\right] \ =\ \left[ \begin{array}{cccc} 7\\ 2\\ 8\end{array}\right] $$
以及 Python 字典 `{x: 19 - 7*z, y: 9*z - 25}`，这意味着该系统有解
$$ \left( x, y\right) = \left( 9z-25,\ 19-7z\right) $$
，其中 *z* 是任意的。

## 5.6 逆矩阵



初等运算也可用于计算给定矩阵的逆矩阵。假设一个方阵 $\boldsymbol{A}$ 通过迭代行初等运算被变换为单位矩阵 $\boldsymbol{I}$。这意味着存在一系列初等矩阵 $\boldsymbol{J}_1,\boldsymbol{J}_2,\dots ,\boldsymbol{J}_n$，使得 $\boldsymbol{J}_n\cdots \boldsymbol{J}_2\boldsymbol{J}_1\boldsymbol{A}\ =\ \boldsymbol{I}$，即 $\boldsymbol{A}^{-1}\ =\ \boldsymbol{J}_n\cdots \boldsymbol{J}_2\boldsymbol{J}_1$。

为了利用这一性质求逆矩阵，我们记录运算过程中矩阵的序列 $\boldsymbol{J}_1,\ \boldsymbol{J}_2\boldsymbol{J}_1,\ \dots ,\ \boldsymbol{J}_n\cdots \boldsymbol{J}_2\boldsymbol{J}_1$。首先，将 $\boldsymbol{A}$ 和 $\boldsymbol{I}$ 并排放在一个表格中，并对表格两侧应用相同的初等运算序列。

我们用一个简单的例子来演示。首先写下以下表格：
$$ \left[ \begin{array}{ccc|ccc} \,1\,&{}\,2\,&{}\,3\,&{}\,1\,&{}\,0\,&{}\,0\,\\ 2&{}3&{}1&{}0&{}1&{}0\\ 3&{}1&{}2&{}0&{}0&{}1\\ \end{array} \right] \!. $$
中间的竖线只是一个标记。竖线左侧是给定矩阵 $\boldsymbol{A}$，右侧是单位矩阵 $\boldsymbol{I}$。我们可以手动计算，但让我们借助 SymPy 来进行。初始矩阵如下所示：
![](img/524968_1_En_5_Figab_HTML.png)

为了消除第一列中 $\left( 2,1\right) $ 和 $\left( 3,1\right) $ 位置的元素，应用运算“$\text {第 2 行}-\text {第 1 行}\times 2$”和“$\text {第 3 行}-\text {第 1 行}\times 3$”。
![](img/524968_1_En_5_Figac_HTML.png)

接下来，为了将主元 $\left( 2,2\right) $ 归一化（设为 1），执行运算“$\text {第 2 行}\div (-1)$”。
![](img/524968_1_En_5_Figad_HTML.png)

执行“$\text {第 1 行}-\text {第 2 行}\times 2$”和“$\text {第 3 行}+\text {第 2 行}\times 5$”以消除第二列中 $\left( 1,2\right) $ 和 $\left( 3,2\right) $ 位置的元素。
![](img/524968_1_En_5_Figae_HTML.png)

执行“$\text {第 3 行}\div 18$”将主元 $\left( 3,3\right) $ 归一化。
![](img/524968_1_En_5_Figaf_HTML.png)

最后，执行“$\text {第 1 行}+\text {第 3 行}\times 7$”和“$\text {第 2 行}-\text {第 3 行}\times 5$”，以消除 $\left( 1,3\right) $ 和 $\left( 2,3\right) $ 位置的元素。
![](img/524968_1_En_5_Figag_HTML.png)

这样我们得到矩阵
$$ \left[ \begin{array}{ccc|rrr} \,1\,&{}\,0\,&{}\,0\,&{}-\dfrac{5}{18}&{}\dfrac{1}{18}&{}\dfrac{7}{18}\\[6pt] 0&{}1&{}0&{}\dfrac{1}{18}&{}\dfrac{7}{18}&{}-\dfrac{5}{18}\\[6pt] 0&{}0&{}1&{}\dfrac{7}{18}&{}-\dfrac{5}{18}&{}\dfrac{1}{18}\\ \end{array}\right] \!, $$
其中竖线左侧是单位矩阵，右侧是 $\boldsymbol{A}$ 的逆矩阵。

与用于秩、行列式和线性方程组的初等运算不同，主元必须始终设为 1，并且竖线左侧矩阵的元素不仅对角线下方需要消除，对角线上方也必须消除。此外，只允许使用初等行运算。我们将这种求逆矩阵的算法称为*扫除法*。如果在过程中卡住，即即使通过行交换也找不到非零主元^(⁷¹)，那么给定的矩阵不是正则矩阵，逆矩阵不存在。

正如我们在第 4.​4 节中已经解释的如何使用 NumPy 进行数值计算逆矩阵以及使用 SymPy 进行符号计算，在实际应用中请使用它们。

**练习 5.11**

使用练习 6.​8 中的程序 `prob_det.py` 生成矩阵，并用扫除法计算它们的逆矩阵。

**练习 5.12**

编写一个使用 NumPy 的程序，通过扫除法计算任意阶矩阵的逆矩阵。对于随机生成的大阶矩阵，将其计算时间与 NumPy 提供的函数 `inv` 进行比较。



设 $\boldsymbol{A}$ 是一个 $n$ 阶方阵。$\boldsymbol{A}$ 的 $(i,j)$-子式 $\boldsymbol{A}_{ij}$ 是通过从 $\boldsymbol{A}$ 中移除第 $i$ 行和第 $j$ 列的所有 $2n-1$ 个元素而得到的 $n-1$ 阶矩阵。$\boldsymbol{A}$ 的 $(i,j)$-余子式定义为 $(-1)^{i+j} |\boldsymbol{A}_{ij}|$，并记为 $\Delta _{ij}$。$n$ 阶方阵
$$
\boldsymbol{A}'\ {\mathop {=}\limits ^\textrm{def}}\ \left[ \begin{array}{ccccccc} \Delta _{11}&{}\Delta _{21}&{}\cdots &{}\Delta _{n1}\\ \Delta _{12}&{}\Delta _{22}&{}\cdots &{}\Delta _{n2}\\ \vdots &{}\vdots &{}\ddots &{}\vdots \\ \Delta _{1n}&{}\Delta _{2n}&{}\cdots &{}\Delta _{nn}\\ \end{array}\right]
$$
被称为 $\boldsymbol{A}$ 的 *余子式矩阵*。那么，我们有
$$
\boldsymbol{AA}'\ =\ \boldsymbol{A}'\boldsymbol{A}\ =\ \textrm{det}\left( \boldsymbol{A}\right) \boldsymbol{I}.
$$

**练习 5.13**
证明上述关于余子式矩阵的等式。

这意味着，如果 $\boldsymbol{A}$ 是一个正则矩阵，即 $|\boldsymbol{A}| \ne 0$，那么 $\boldsymbol{A}^{-1}$ 可以通过其余子式矩阵计算为 $\boldsymbol{A}^{-1} = \displaystyle {\frac{\boldsymbol{A}'}{|\boldsymbol{A}|}}$。下面是一个数值验证此结论的程序。

**程序：** `inv.py`

通过这种方法计算逆矩阵并不现实，因为随着矩阵尺寸的增加，计算会变得更加复杂和耗时。然而，逆矩阵存在这样的公式是一个非常重要的数学性质。它也为方程组提供了一个公式。对于正则矩阵 $\boldsymbol{A}$，线性方程组 $\boldsymbol{Ax} = \boldsymbol{b}$ 的解可以表示为 $\boldsymbol{x} = \boldsymbol{A}^{-1}\boldsymbol{b} = \dfrac{1}{|\boldsymbol{A}|}\boldsymbol{A}'\boldsymbol{b}$，由此我们可以推导出著名的 **克拉默公式**。

**练习 5.14**
给出方程组 $\boldsymbol{Ax}=\boldsymbol{b}$ 的解的公式，其中
$$
\boldsymbol{A}\ =\ \left[ \begin{array}{ccc} a_{11} &{} a_{12} &{} a_{13}\\ a_{21} &{} a_{22} &{} a_{23}\\ a_{31} &{} a_{32} &{} a_{33}\\ \end{array}\right] \!,\qquad \boldsymbol{x}\ =\ \left[ \begin{array}{c} x_1\\ x_2\\ x_3\\ \end{array}\right] \!,\qquad \boldsymbol{b}\ =\ \left[ \begin{array}{c} b_1\\ b_2\\ b_3\\ \end{array}\right] \!,
$$
且 $A$ 是正则的。即，用系数 $a_{ij}$ 和 $b_i$ $(1 \leqq i, j \leqq 3)$ 显式地表示未知数 $x_1,x_2,x_3$ 的解。

# 6. 内积与傅里叶展开

Makoto Tsukada, Yuji Kobayashi, Hiroshi Kaneko, Sin-Ei Takahasi, Kiyoshi Shirayanagi and Masato Noguchi

在本章中，我们考虑线性空间上的一种称为内积的标量值二元运算。它引出了向量长度和向量间正交性的概念，从而赋予线性空间欧几里得几何的结构。同时，我们学习函数空间中函数间正交性的意义。在第 2 章中，我们考虑了声音的函数空间，并将音阶上的和弦构造为纯音的和。在本章中，利用声音空间中的内积，我们考虑相反的任务。我们利用向量的正交性从给定的声音中提取纯音，并观察它们的比率，这被称为声音的功率谱。这种技术被称为傅里叶分析，它为我们提供了信号处理、概率、统计等领域的各种有趣主题。在 Python 中，有许多工具可用于其数值和符号计算。

## 6.1 范数与内积



设 *V* 是 `$\mathbb {K}$` 上的线性空间。假设对于每个 `${\boldsymbol{x}} \in V$`，定义了一个实数值 `$\left\| {{\boldsymbol{x}}}\right\| \in \mathbb {R}$`，并满足以下被称为**范数公理**的性质：

N1.

**正定性**：`$\left\| {{\boldsymbol{x}}}\right\| \geqq 0$`，且等式成立当且仅当 `${\boldsymbol{x}}={\boldsymbol{0}}$`，

N2.

**绝对齐次性**：`$\left\| {a{\boldsymbol{x}}}\right\| =\left| a\right| \left\| {{\boldsymbol{x}}}\right\| $`，

N3.

**次可加性**或**三角不等式**：`$\left\| {{\boldsymbol{x}}+{\boldsymbol{y}}}\right\| \leqq \left\| {{\boldsymbol{x}}}\right\| +\left\| {{\boldsymbol{y}}}\right\| $`，

其中 `$a \in \mathbb {K}$` 且 `${\boldsymbol{x}}, {\boldsymbol{y}} \in V$`。我们称 `$\left\| {{\boldsymbol{x}}}\right\| $` 为 `${\boldsymbol{x}}$` 的*范数*，函数 `${\boldsymbol{x}}\mapsto \left\| {{\boldsymbol{x}}}\right\| $` 被称为 *V* 上的一个范数。装备了范数的线性空间称为*赋范空间*。

我们认为范数是向量大小（或长度）的一种度量，而量 `$\left\| {{\boldsymbol{x}}-{\boldsymbol{y}}}\right\| $` 是空间中向量 `${\boldsymbol{x}}$` 和 `${\boldsymbol{y}}$` 之间的距离。三角不等式这一名称源于这样一个事实：对于任何三角形，两边长度之和必须大于第三边的长度。

对于 `${\boldsymbol{x}}=\left( x_1,x_2,\dots ,x_n\right) \in \mathbb {K}^n$`，定义
`$ \left\| {{\boldsymbol{x}}}\right\| _1\ {\mathop {=}\limits ^\textrm{def}}\ \left| x_1\right| +\left| x_2\right| +\cdots +\left| x_n\right| $`
以及
`$ \left\| {{\boldsymbol{x}}}\right\| _\infty \ {\mathop {=}\limits ^\textrm{def}}\ \max \,\bigl \{\left| x_1\right| ,\left| x_2\right| ,\dots ,\left| x_n\right| \bigr \}. $`
那么，`$\left\| {\,\cdot \,}\right\| _1$` 和 `$\left\| {\,\cdot \,}\right\| _\infty$` 是 *n* 维向量空间 `$\mathbb {K}^n$` 上的范数，分别称为 `$l¹$`-*范数* 和 `$l^\infty$`-*范数*。

练习 6.1

证明 `$\left\| {\,\cdot \,}\right\| _1$` 和 `$\left\| {\,\cdot \,}\right\| _\infty$` 满足范数公理 N1–N3。

如果对于每一对 `${\boldsymbol{x}}, {\boldsymbol{y}}\in V$`，定义了一个值 `$\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \in \mathbb {K}$`，并满足以下被称为**内积公理**的性质，那么我们称二元函数 `$\left( {\boldsymbol{x}}, {\boldsymbol{y}}\right) \mapsto \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle $` 是 *V* 上的一个*内积*，或者说 `$\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle $` 是 `${\boldsymbol{x}}$` 和 `${\boldsymbol{y}}$` 的内积：

I1.

**正定性**：`$\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{x}}}\rangle \geqq 0$`，其中等式成立当且仅当 `${\boldsymbol{x}}={\boldsymbol{0}}$`。

I2.

**埃尔米特性质**：`$\langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{x}}}\rangle =\overline{\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle }$`。

I3.

**齐次性**：`$\langle {{\boldsymbol{x}}}\bigm |{a{\boldsymbol{y}}}\rangle =a\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle $`。

I4.

**可加性**或**分配律**：`$\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}+{\boldsymbol{z}}}\rangle =\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle +\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{z}}}\rangle $`。

装备了内积的线性空间称为*内积空间*。

`$\mathbb {K}^n$` 是一个内积空间，其二元函数定义为
`$ \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \ {\mathop {=}\limits ^\textrm{def}}\ {\boldsymbol{x}}^*{\boldsymbol{y}}\ =\ \left[ \begin{array}{cccc} \,\overline{x_1}\,&{}\,\overline{x_2}\,&{}\ \cdots \ {} &{}\,\overline{x_n}\,\\ \end{array}\right] \left[ \begin{array}{c} \,y_1\,\\ \,y_2\,\\ \vdots \\ \,y_n\,\\ \end{array}\right] \ =\ \sum _{i=1}^n\overline{x_i}y_i $`
其中 `${\boldsymbol{x}},{\boldsymbol{y}}\in \mathbb {K}^n$`，且 `$\mathbb {K}^n$` 中的向量被视为列向量。当 `$\mathbb {K}=\mathbb {R}$` 时，它简化为 `$\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle ={\boldsymbol{x}}^{\textrm{T}}{\boldsymbol{y}} = \displaystyle {\sum _{i=1}^n x_iy_i}$`。我们称 `$\mathbb {K}^n$` 上的这个内积为*标准内积*。

练习 6.2

证明标准内积满足内积公理。

练习 6.3

利用公理 I1–I4 证明以下性质：

I5.

**线性性**：`$\langle {{\boldsymbol{x}}}\bigm |{a{\boldsymbol{y}}+b{\boldsymbol{z}}}\rangle =a\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle +b\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle $`。

I6.



**共轭齐次性**：
$$\langle {a{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle =\overline{a}\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle$$

I7.

**可加性**或**分配律**：
$$\langle {{\boldsymbol{x}}+{\boldsymbol{y}}}\bigm |{{\boldsymbol{z}}}\rangle =\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{z}}}\rangle +\langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{z}}}\rangle$$

I8.

**共轭线性**：
$$\langle {a{\boldsymbol{x}}+b{\boldsymbol{y}}}\bigm |{{\boldsymbol{z}}}\rangle =\overline{a}\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{z}}}\rangle +\overline{b}\langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{z}}}\rangle$$

当 $$\mathbb {K}=\mathbb {R}$$ 时，性质 I2、I6 和 I8 可以分别改写如下：

I $$2'$$.

**对称性**：
$$\langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{x}}}\rangle =\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle$$

I $$6'$$.

**齐次性**：
$$\langle {a{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle =a\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle$$

I $$8'$$.

**线性**：
$$\langle {a{\boldsymbol{x}}+b{\boldsymbol{y}}}\bigm |{{\boldsymbol{z}}}\rangle =a\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{z}}}\rangle +b\langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{z}}}\rangle$$

设 *V* 是一个内积空间。定义
$$ \left\| {{\boldsymbol{x}}}\right\| \ {\mathop {=}\limits ^\textrm{def}}\ \sqrt{\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{x}}}\rangle } $$
对于 $${\boldsymbol{x}}\in V$$。

**练习 6.4**
证明恒等式
$$ \left\| {{\boldsymbol{x}}+{\boldsymbol{y}}}\right\| ²\ =\ \left\| {{\boldsymbol{x}}}\right\| ²+2\textrm{Re}\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle +\left\| {{\boldsymbol{y}}}\right\| ²\!. $$
当 $$\mathbb {K} = \mathbb {R}$$ 时，它变为
$$ \left\| {{\boldsymbol{x}}+{\boldsymbol{y}}}\right\| ²\ =\ \left\| {{\boldsymbol{x}}}\right\| ²+2\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle +\left\| {{\boldsymbol{y}}}\right\| ²\!. $$

**定理 6.1 (施瓦茨不等式)**
设 *V* 是一个内积空间。我们有不等式
$$ \left| \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \right| \ \leqq \ \left\| {{\boldsymbol{x}}}\right\| \left\| {{\boldsymbol{y}}}\right\| $$
对于 $${\boldsymbol{x}}, {\boldsymbol{y}}\in V$$，其中等号成立当且仅当 $${\boldsymbol{x}}$$ 或 $${\boldsymbol{y}}$$ 是另一个的标量倍数，即 $$\left\{ {\boldsymbol{x}},{\boldsymbol{y}}\right\}$$ 线性相关。

**证明**
如果 $${\boldsymbol{x}}={\boldsymbol{0}}$$，则两边都为 0，并且 $${\boldsymbol{x}}=0{\boldsymbol{y}}$$。因此定理的断言成立。假设 $${\boldsymbol{x}}\not ={\boldsymbol{0}}$$，并令 $$t = \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle /\left\| {{\boldsymbol{x}}}\right\| ²$$。利用 I1、I4、I8 和 I2，我们有
$$\begin{aligned} 0 &\leqq &\langle {{\boldsymbol{y}}-t{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}-t{\boldsymbol{x}}}\rangle \ =\ \langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{y}}}\rangle -t\langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{x}}}\rangle -\overline{t}\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle +\overline{t}t\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{x}}}\rangle \\ = & {} \left\| {{\boldsymbol{y}}}\right\| ² -\dfrac{\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{x}}}\rangle }{\left\| {{\boldsymbol{x}}}\right\| ²}\ =\ \left\| {{\boldsymbol{y}}}\right\| ² -\dfrac{\left| \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \right| ²}{\left\| {{\boldsymbol{x}}}\right\| ²}. \end{aligned}$$
所需的不等式由此得出。如果等号成立，则 $$\langle {{\boldsymbol{y}}-t{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}-t{\boldsymbol{x}}}\rangle = 0$$，因此 $${\boldsymbol{y}} = t{\boldsymbol{x}}$$。反之，如果 $${\boldsymbol{y}} = t{\boldsymbol{x}}$$ 对于某个 $$t \in \mathbb {K}$$ 成立，那么
$$ \left| \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \right| \ =\ \left| t\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{x}}}\rangle \right| \ =\ \sqrt{\overline{t}t\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{x}}}\rangle ²}\ =\ \sqrt{\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{x}}}\rangle \langle {t{\boldsymbol{x}}}\bigm |{t{\boldsymbol{x}}}\rangle }\ =\ \left\| {x}\right\| \left\| {y}\right\| \!. \qquad \blacksquare $$

由此不等式，我们可以证明内积空间是一个赋范空间，其范数 $$\left\| {\,\cdot \,}\right\|$$ 如上定义。N1 和 N2 可以从内积的公理 I1、I2 和 I3 轻松推导出来。由于
$$\begin{aligned} \begin{aligned} \left\| {{\boldsymbol{x}}+{\boldsymbol{y}}}\right\| ²&amp;\,=\,\left\| {{\boldsymbol{x}}}\right\| ²+2\textrm{Re}\left( \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \right) +\left\| {{\boldsymbol{y}}}\right\| ²&amp;\qquad &amp;(\text {练习 5.4})\\ &amp;\,\leqq \,\left\| {{\boldsymbol{x}}}\right\| ²+2\left| \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \right| +\left\| {{\boldsymbol{y}}}\right\| ²{} &amp; {} ({\left| \textrm{Re}\,z\right| \leqq \left| z\right| \text { 对于复数 } z})\\ &amp;\,\leqq \,\left\| {{\boldsymbol{x}}}\right\| ²+2\left\| {{\boldsymbol{x}}}\right\| \left\| {{\boldsymbol{y}}}\right\| +\left\| {{\boldsymbol{y}}}\right\| ²&amp;\qquad &amp;(\text {由施瓦茨不等式})\\ &amp;\,\leqq \,\left( \left\| {{\boldsymbol{x}}}\right\| +\left\| {{\boldsymbol{y}}}\right\| \right) ²\!, \end{aligned} \end{aligned}$$
通过对两边取平方根，我们可以得到 N3。



对于 $${\boldsymbol{x}}, {\boldsymbol{y}}\in V$$，如果 $$\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle =0$$，我们称 $${\boldsymbol{x}}$$ 与 $${\boldsymbol{y}}$$ *正交*，并记作 $${\boldsymbol{x}}\,\bot \,{\boldsymbol{y}}$$。由 I2 可知 $${\boldsymbol{x}}\,\bot \,{\boldsymbol{y}} \Leftrightarrow {\boldsymbol{y}}\,\bot \,{\boldsymbol{x}}$$。对于 $${\boldsymbol{x}}\in V$$ 和子集 $$S\subseteq V$$，如果 $${\boldsymbol{x}}$$ 与 *S* 中的所有向量都正交，我们称 $${\boldsymbol{x}}$$ 与 *S* 正交，并记作 $${\boldsymbol{x}}\,\bot \,S$$。

### 练习 6.5

对于 $${\boldsymbol{x}}, {\boldsymbol{y}}\in V$$，证明 $${\boldsymbol{x}}={\boldsymbol{y}}$$ 当且仅当对于每个 $${\boldsymbol{z}}\in V$$，$$\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{z}}}\rangle =\langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{z}}}\rangle$$ 成立。

### 练习 6.6

证明以下公式：

1.  (1) **勾股定理**：
    $$ {\boldsymbol{x}}\,\bot \,{\boldsymbol{y\ }}\Rightarrow \ \left\| {{\boldsymbol{x}}+{\boldsymbol{y}}}\right\| ²\,=\,\left\| {{\boldsymbol{x}}}\right\| ²+\left\| {{\boldsymbol{y}}}\right\| ²\!. $$

2.  (2) **平行四边形法则**：
    $$ \left\| {{\boldsymbol{x}}+{\boldsymbol{y}}}\right\| ²+\left\| {{\boldsymbol{x}}-{\boldsymbol{y}}}\right\| ²\ =\ 2\left\| {{\boldsymbol{x}}}\right\| ²+2\left\| {{\boldsymbol{y}}}\right\| ²\!. $$

3.  (3) **极化恒等式**：
    $$ \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \ =\ \dfrac{1}{4}\left( \left\| {{\boldsymbol{x}}+{\boldsymbol{y}}}\right\| ²-\left\| {{\boldsymbol{x}}-{\boldsymbol{y}}}\right\| ²+i\left\| {{\boldsymbol{x}}+i{\boldsymbol{y}}}\right\| ²-i\left\| {{\boldsymbol{x}}-i{\boldsymbol{y}}}\right\| ²\right) \!, $$
    且当 $$\mathbb {K}=\mathbb {R}$$ 时，
    $$ \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \ =\ \dfrac{1}{4}\left( \left\| {{\boldsymbol{x}}+{\boldsymbol{y}}}\right\| ²-\left\| {{\boldsymbol{x}}-{\boldsymbol{y}}}\right\| ²\right) \!. $$

在 $$\mathbb {K}^n$$ 上，除了由标准内积导出的 $$\left\| {\,\cdot \,}\right\| _1$$ 和 $$\left\| {\,\cdot \,}\right\| _\infty$$ 之外，我们还有另一个范数 $$\left\| {\,\cdot \,}\right\| _2$$：
$$ \left\| {{\boldsymbol{x}}}\right\| _2\ {\mathop {=}\limits ^\textrm{def}}\ \sqrt{{\boldsymbol{x}}^*{\boldsymbol{x}}}\ =\ \left( \sum _{i=1}^n\left| x_i\right| ²\right) ^{1/2} $$
其中 $${\boldsymbol{x}}=\left( x_1,x_2,\dots ,x_n\right) \in \mathbb {K}^n$$。我们称此范数为 $$l²$$-*范数* 或 *欧几里得范数*。图 6.1 展示了 $$\mathbb {R}²$$ 上关于这三种范数的单位圆盘（所有范数小于或等于 1 的向量的集合）。

![image](img/524968_1_En_6_Fig1_HTML.png)

**图 6.1**

从左至右分别为 $$l¹$$、$$l²$$ 和 $$l^\infty$$ 的单位圆盘

NumPy 提供了多个用于计算 $$\mathbb {R}^n$$ 上标准内积 $${\boldsymbol{x}}^{\textrm{T}}{\boldsymbol{y}}$$ 的函数和方法，例如 `inner` 函数、`dot` 函数以及数组类的 `dot` 方法。当我们计算 $$\mathbb {C}^n$$ 上的标准内积 $${\boldsymbol{x}}^*{\boldsymbol{y}}$$ 时，也必须使用复共轭运算，但如果使用 `vdot` 函数，则无需此操作。

![image](img/524968_1_En_6_Figa_HTML.png)

我们使用 NumPy 的 `linalg` 模块中定义的 `norm` 函数来计算范数。

![image](img/524968_1_En_6_Figb_HTML.png)

如果向此函数的关键字参数 `ord` 传入 `2` 或不传值，我们将得到 $$l²$$-范数；如果传入 `1`（或 `inf`），则得到 $$l¹$$-范数（或 $$l^\infty$$-范数）。NumPy 中的名称 `inf` 在数学中表示 $$\infty$$。

![image](img/524968_1_En_6_Figc_HTML.png)

### 练习 6.7

在 $$\mathbb {R}²$$ 的标准内积和欧几里得范数下，证明
$$ \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle \ =\ \left\| {{\boldsymbol{x}}}\right\| _2\left\| {{\boldsymbol{y}}}\right\| _2\cos \omega , $$
其中 $$\omega$$ 是 $$\mathbb {R}²$$ 中向量 $${\boldsymbol{x}}$$ 和 $${\boldsymbol{y}}$$ 之间的夹角。

## 6.2 标准正交系与傅里叶变换

设 *V* 是一个内积空间，*A* 是 *V* 的一个（不一定是有限的）子集。如果 *A* 的任何有限子集都是线性无关的，我们称 *A* 是线性无关的。如果 *A* 不包含零向量，且其中任意两个不同的向量都正交，我们称 *A* 是一个*正交系*。如果进一步地，*A* 中的每个向量范数都为 1，则我们称其为*标准正交系* 或 *规范正交系*。



设 *A* 为一个正交系，并设 ${\boldsymbol{a}}_1, {\boldsymbol{a}}_2, \dots , {\boldsymbol{a}}_n$ 为 *A* 中任意有限个不同的元素。若 $x_1{\boldsymbol{a}}_1+x_2{\boldsymbol{a}}_2+\cdots +x_n{\boldsymbol{a}}_n\ =\ {\boldsymbol{0}}$，其中 $x_1,x_2,\dots ,x_n\in \mathbb {K}$，则对等式两边与 ${\boldsymbol{a}}_i$ 取内积并展开左边，我们得到对每个 $i=1,2,\dots , n$，有 $x_1\langle {{\boldsymbol{a}}_i}\bigm |{{\boldsymbol{a}}_1}\rangle +x_2\langle {{\boldsymbol{a}}_i}\bigm |{{\boldsymbol{a}}_2}\rangle +\cdots +x_n\langle {{\boldsymbol{a}}_i}\bigm |{{\boldsymbol{a}}_n}\rangle \ =\ 0$。由于对任意 $i \ne j$，有 $\langle {{\boldsymbol{a}}_i}\bigm |{{\boldsymbol{a}}_j}\rangle = 0$，因此对每个 *i*，有 $x_i=0$。由此我们看到，正交系是线性无关的。

设 $\left\{ {\boldsymbol{e}}_1, {\boldsymbol{e}}_2, \dots , {\boldsymbol{e}}_n\right\} \subseteq V$ 是 *V* 中的一个有限标准正交系，并设 *W* 是由它生成的子空间。对于任意 ${\boldsymbol{x}}\in V$，我们定义 ${\boldsymbol{y}} \in W$ 为 ${\boldsymbol{y}}\ {\mathop {=}\limits ^\textrm{def}}\ \sum _{i=1}^n\langle {{\boldsymbol{e}}_i}\bigm |{{\boldsymbol{x}}}\rangle {\boldsymbol{e}}_i.$

由于对每个 $j=1,2,\dots ,n,$ 有 $\langle {{\boldsymbol{e}}_j}\bigm |{{\boldsymbol{x}}-{\boldsymbol{y}}}\rangle \ =\ \langle {{\boldsymbol{e}}_j}\bigm |{{\boldsymbol{x}}}\rangle -\sum _{i=1}^n\langle {{\boldsymbol{e}}_j}\bigm |{{\boldsymbol{e}}_i}\rangle \langle {{\boldsymbol{e}}_i}\bigm |{{\boldsymbol{x}}}\rangle \ =\ \langle {{\boldsymbol{e}}_j}\bigm |{{\boldsymbol{x}}}\rangle -\langle {{\boldsymbol{e}}_j}\bigm |{{\boldsymbol{x}}}\rangle \ =\ 0$，我们发现 ${\boldsymbol{x}}-{\boldsymbol{y}}$ 与 *W* 正交。另一方面，设 ${\boldsymbol{y}}'$ 是 *W* 中的任意向量。那么，由于 ${\boldsymbol{x}}-{\boldsymbol{y}}$ 与 ${\boldsymbol{y}}-{\boldsymbol{y}}' \in W$ 正交，根据勾股定理，我们有 $\left\| {{\boldsymbol{x}}-{\boldsymbol{y}}'}\right\| ²\ =\ \left\| {{\boldsymbol{x}}-{\boldsymbol{y}}+{\boldsymbol{y}}-{\boldsymbol{y}}'}\right\| ²\ =\ \left\| {{\boldsymbol{x}}-{\boldsymbol{y}}}\right\| ²+\left\| {{\boldsymbol{y}}-{\boldsymbol{y}}'}\right\| ²\ \geqq \ \left\| {{\boldsymbol{x}}-{\boldsymbol{y}}}\right\| ²\!.$

这意味着 ${\boldsymbol{y}}$ 是 *W* 中与 ${\boldsymbol{x}}$ 距离最短的向量。此外，这样的 ${\boldsymbol{y}}$ 是唯一的，因为如果上述等式成立，则必须有 $\left\| {{\boldsymbol{y}}-{\boldsymbol{y}}'}\right\| =0$，即 ${\boldsymbol{y}}'={\boldsymbol{y}}$。我们将这个唯一的 ${\boldsymbol{y}}$ 记为 $\textbf{proj}_W\left( {\boldsymbol{x}}\right)$，并称之为 ${\boldsymbol{x}}$ 在 *W* 上的*正交投影*。

现在我们考虑 *V* 的一个非零子空间 *W*。选取一个非零向量 ${\boldsymbol{x}}\in W$，并令 ${\boldsymbol{e}}_1{\mathop {=}\limits ^\textrm{def}}\dfrac{{\boldsymbol{x}}}{\left\| {{\boldsymbol{x}}}\right\| }$，则 ${\boldsymbol{e}}_1$ 的范数为 1，且与 ${\boldsymbol{x}}$ 方向相同。这个操作被称为对 ${\boldsymbol{x}}$ 进行*归一化*。单元素集 $\left\{ {\boldsymbol{e}}_1\right\}$ 是包含在 *W* 中的一个标准正交系。这是归纳的第一步。

假设在第 *k* 步之后，我们在 *W* 中得到了一个标准正交系 $\left\{ {\boldsymbol{e}}_1,{\boldsymbol{e}}_2,\dots ,{\boldsymbol{e}}_k\right\}$。如果这个系不能生成 *W*，令 $W'{\mathop {=}\limits ^\textrm{def}}\langle {\boldsymbol{e}}_1,{\boldsymbol{e}}_2,\dots ,{\boldsymbol{e}}_k\rangle$。从 $W\setminus W'$ 中选取任意 ${\boldsymbol{x}}$，则 ${\boldsymbol{y}}\ =\ {\boldsymbol{x}}-\textbf{proj}_{W'}\left( {\boldsymbol{x}}\right)$ 是一个与 $W'$ 正交的非零向量。将 ${\boldsymbol{y}}$ 归一化为 ${\boldsymbol{e}}_{k+1} = {\boldsymbol{y}}/\left\| {{\boldsymbol{y}}}\right\|$，我们就在 *W* 中得到了一个标准正交系 $\left\{ {\boldsymbol{e}}_1, {\boldsymbol{e}}_2, \dots , {\boldsymbol{e}}_k, {\boldsymbol{e}}_{k+1}\right\}$。只要 *W* 是有限维的，这个归纳过程就会终止，并且在最后阶段我们得到一个生成 *W* 的标准正交系。这个系是 *W* 的一个基，我们称之为 *W* 的一个*标准正交基*。这种方法被称为*格拉姆-施密特正交化*。

上述讨论表明，每个有限维线性空间都有一个标准正交基。此外，我们有以下重要事实：

1.  对于 *V* 的任何有限维子空间 *W*，存在正交投影 $\textbf{proj}_W: V\rightarrow V$，其值域 $\textrm{range}(\textbf{proj}_W) = W$。[⁷⁴]



存在一个算法^(⁷⁵)，可以为任意有限向量集生成的子空间求得一个标准正交基。

设 *W* 是 *V* 的一个有限维子空间。根据上述讨论，我们得到以下结论：

1.  表达式 `proj_W(x) = sum_{i=1}^n <e_i | x> e_i` 不依赖于 *W* 的标准正交基 `{e_1, e_2, ..., e_n}` 的选择。

2.  `x - proj_W(x) ⊥ W`。

3.  `||x - proj_W(x)|| = min_{y ∈ W} ||x - y||`。

**练习 6.8**

证明正交投影 `proj_W: V → V` 是一个线性映射。

**练习 6.9**

设 *a* 和 *b* 是实数，满足 `a² + b² = 1`，并考虑由 `e = [a, b]^T` 生成的 `ℝ²` 的子空间 `W = { [ax, bx]^T | x ∈ ℝ }`。证明线性映射 `proj_W` 在 `ℝ²` 的标准基下的表示矩阵由 `e e^T = [[a², ab], [ab, b²]]` 给出。

下面的程序 `proj.py` 在练习 6.9 中选取 `a = 3/5` 和 `b = 4/5`，绘制了图 6.2，该图展示了 `ℝ²` 中随机选取的点 `x` 与其在 *W* 上的正交投影 `proj_W(x)` 之间的对应关系。

![图 6.2](img/524968_1_En_6_Fig2_HTML.png)

**图 6.2** 到过原点直线的正交投影

**程序：** `proj.py`

![程序代码](img/524968_1_En_6_Figd_HTML.png)

**第 10 行：** `plt.scatter(*x)` 在 `(x[0], v[1])` 处绘制一个点。

**第 11–13 行：** 如果我们使用练习 5.9 中的表示矩阵，请注释掉第 11 行并取消注释第 12 和 13 行，那么我们应该得到相同的结果。

**第 14 行：** 函数 `zip(x, y)` 生成列表 `[[x[0], y[0]], [x[1], y[1]]]`，而 `plt.plot(*zip(x, y))` 绘制连接 `x` 和 `y` 的线段。

设 `{e_1, e_2, ..., e_n}` 是 *V* 的一个标准正交基，即它是标准正交的并且生成 *V*。因为对于任何 `x ∈ V`，其在 *V* 中最近的向量就是 `x` 本身，所以正交投影 `proj_V` 是恒等映射。因此，`x` 可以展开为

`x = sum_{i=1}^n <e_i | x> e_i`。

这被称为 `x` 的 *傅里叶展开*，每个 `x_i = <e_i | x>` 被称为 *傅里叶系数*。对于另一个具有傅里叶系数 `y_1, y_2, ..., y_n` 的向量 `y ∈ V`，我们有

`<x | y> = <sum_{i=1}^n x_i e_i | sum_{j=1}^n y_j e_j> = sum_{i=1}^n sum_{j=1}^n \overline{x_i} y_j <e_i | e_j> = sum_{i=1}^n \overline{x_i} y_i`。

特别地，令 `x = y`，我们有 `||x||² = sum_{i=1}^n |x_i|²`。我们将这些结果总结如下：

**定理 6.2**

设 `{e_1, e_2, ..., e_n}` 是 *V* 的一个标准正交基。对于任何 `x, y ∈ V`，我们有

1.  **傅里叶展开**：`x = sum_{i=1}^n <e_i | x> e_i`。

2.  **帕塞瓦尔恒等式**：`<x | y> = sum_{i=1}^n <x | e_i> <e_i | y>`。

3.  **里斯-费舍尔恒等式**：`||x||² = sum_{i=1}^n |<e_i | x>|²`。

这个定理意味着，每一个有限维内积空间不仅作为线性空间，而且作为内积空间和赋范空间，都与配备了标准内积和欧几里得范数的 `𝕂^n` 同构。

**练习 6.10**

证明对于任何向量 `x ∈ V` 和 *V* 的任何有限维子空间 *W*，不等式 `||proj_W(x)|| ≤ ||x||` 成立。

我们将在下面的程序中使用 NumPy 解释格拉姆-施密特正交化过程。



**程序：** `gram_schmidt.py` ![](img/524968_1_En_6_Fige_HTML.png)

**第 3、4 行：** 定义函数 `proj(x, E, inner=vdot)`，该函数返回向量 `x` 关于标准正交基 `E` 在内积 `inner` 下的正交投影。默认内积是标准内积函数 `vdot`。在后续章节中，我们将把此程序作为库使用，并考虑其他内积。

**第 6–14 行：** 定义函数 `gram_schmidt(A, inner=vdot)`，用于执行格拉姆-施密特正交化。参数 `A` 是一个向量列表。^(⁷⁶) 从空列表 `E` 开始，第 9–13 行重复执行以下操作：从 `A` 中移除一个向量，将其相对于 `E` 进行标准正交化，然后将其添加到 `E` 中。方法 `A.pop(0)` 移除 `A` 的第一个元素并返回它。将其赋值给数组 `a`。将 `a` 正交化并存入 `b`。如果 `b` 不为零，则将归一化后的 `b` 附加到 `E` 的末尾；否则不执行任何操作。如果 `b` 的范数 `normb` 小于 `10^{-15}`，则判定 `b` 为零。这是因为 `normb` 可能包含计算误差。当 `A` 变为空时，返回 `E`。

**第 16–21 行：** 当此程序作为主程序运行（而非作为库）时，将执行这些行。我们将正交化应用于 `R³` 中的向量集 `A = {(1,2,3), (2,3,4), (3,4,5)}`。![](img/524968_1_En_6_Figf_HTML.png)

`A` 的秩等于 2。因此，得到的标准正交系由两个向量组成。本应正交的向量的内积并非精确为零，误差约为 `10^{-16}`。

使用 VPython 和 Matplotlib 库，让我们尝试将三维图形正交投影到二维平面上（图 6.3）。

**程序：** `proj2d.py`![](img/524968_1_En_6_Figg_HTML.png)

**第 1、2 行：** VPython 具有用于归一化向量的函数 `hat` 和用于将向量正交投影到过原点的直线上的函数 `proj`。有时一行会变得太长，导致程序难以阅读。在这种情况下，可以在行尾放置一个反斜杠 ![](img/524968_1_En_6_Figh_HTML.gif) 以将其连接到下一行。

**第 4 行：** `proj2d(x,e)` 是向量 `x` 在法向量（与平面正交的范数为 1 的向量）为 `e` 的平面上的正交投影。

**第 6–12 行：** 此函数绘制由参数 `c` 指定的图形。

**第 14 行：** `o` 是原点，`e` 是投影平面的法向量，`u` 是像的位置。

**第 15 行：** 坐标轴上的三个单位向量。

**第 16–18 行：** 绘制平面及其法向量。平面被绘制为一个几乎无厚度的半透明长方体。

**第 19–23 行：** 绘制三个轴及其在平面上的投影，并标注标签和颜色。

**第 24 行：** `c1` 是由 `c` 通过 `u` 平移得到的向量列表。

**第 25 行：** `c2` 是由 `c1` 投影到平面上的向量列表。

**第 26 行：** 使用函数 `draw_fig` 绘制由 `c1` 和 `c2` 指定的图形。

接下来，我们将 VPython 在三维空间中的二维平面上绘制的图形（图 6.3，左）转换为使用 Matplotlib 在 `R²` 中的图形（图 6.3，右）。为此，我们在空间中的平面上选择一个标准正交系。

**程序：** `screen.py`![](img/524968_1_En_6_Figj_HTML.png)

**第 5–14 行：** 定义一个与 `proj2d.py` 中 `draw_fig` 规格相同的函数。

**第 16、17 行：** 定义与 `proj2d.py` 中相同的向量。但是，由于没有像 VPython 的 `hat` 那样方便的函数，因此对 `e` 使用未归一化的向量 `a`。我们将其归一化留给格拉姆-施密特正交化处理。

**第 18 行：** 对向量 `a`、`x`、`y` 和 `z` 应用格拉姆-施密特正交化方法，得到 `R³` 的一个标准正交系。第一个向量是二维平面的法向量，另外两个向量构成平面上的一个标准正交系。`E` 是一个表示 (2, 3) 矩阵的数组，其行向量是这两个向量。因此，`E.dot(v)` 是 `R²` 中的向量，它表示将 `v` 投影到平面上得到的向量。

**第 19 行：** 设置二维平面坐标轴的属性。

**第 20–25 行：** 与 `proj2d.py` 的第 18–25 行几乎相同。使用 Matplotlib 进行绘制。![](img/524968_1_En_6_Fig3_HTML.png)

图 6.3

三维图形到二维平面的正交投影

练习 6.11 使用 VPython 将第 1.​8 节中创建的图像数据无失真地粘贴到三维空间中的二维平面上（图 6.4）。![](img/524968_1_En_6_Fig4_HTML.png)

图 6.4

将图像粘贴到平面上



设 `V` 和 `W` 是域 $\mathbb{K}$ 上的内积空间，其内积分别为 $\langle \cdot | \cdot \rangle_1$ 和 $\langle \cdot | \cdot \rangle_2$。假设 `V` 是有限维的，且 $\{\boldsymbol{v}_1, \boldsymbol{v}_2, \dots, \boldsymbol{v}_n\}$ 是 `V` 的一个标准正交基。对于线性映射 $\boldsymbol{f}: V \rightarrow W$，我们定义映射 $\boldsymbol{f}^*: W \rightarrow V$ 如下：
$$
\boldsymbol{f}^*(\boldsymbol{y}) \stackrel{\text{def}}{=} \sum_{i=1}^n \langle \boldsymbol{f}(\boldsymbol{v}_i) | \boldsymbol{y} \rangle_2 \boldsymbol{v}_i
$$
其中 $\boldsymbol{y} \in W$。那么，$\boldsymbol{f}^*$ 也是一个线性映射，并且对于任意 $\boldsymbol{x} \in V$ 和 $\boldsymbol{y} \in W$，等式
$$
\langle \boldsymbol{f}^*(\boldsymbol{y}) | \boldsymbol{x} \rangle_1 = \langle \boldsymbol{y} | \boldsymbol{f}(\boldsymbol{x}) \rangle_2
$$
成立，因为
$$
\begin{array}{rcl}
\langle \boldsymbol{f}^*(\boldsymbol{y}) | \boldsymbol{x} \rangle_1 &=& \left\langle \sum_{i=1}^n \langle \boldsymbol{f}(\boldsymbol{v}_i) | \boldsymbol{y} \rangle_2 \boldsymbol{v}_i \middle| \boldsymbol{x} \right\rangle_1 = \sum_{i=1}^n \langle \boldsymbol{y} | \boldsymbol{f}(\boldsymbol{v}_i) \rangle_2 \langle \boldsymbol{v}_i | \boldsymbol{x} \rangle_1 \\
&=& \left\langle \boldsymbol{y} \middle| \boldsymbol{f}\left( \sum_{i=1}^n \langle \boldsymbol{v}_i | \boldsymbol{x} \rangle_1 \boldsymbol{v}_i \right) \right\rangle_2 = \langle \boldsymbol{y} | \boldsymbol{f}(\boldsymbol{x}) \rangle_2.
\end{array}
$$
我们称 $\boldsymbol{f}^*$ 为 $\boldsymbol{f}$ 的 *共轭线性映射*。

### 练习 6.12
证明以下断言：

1.  (1) $\boldsymbol{f}^*$ 是一个线性映射，并且不依赖于 `V` 的标准正交基的选择。
2.  (2) 假设 `W` 也是有限维的。如果 $\boldsymbol{A}$ 是 $\boldsymbol{f}$ 在 `V` 和 `W` 的标准正交基下的表示矩阵，那么 $\boldsymbol{f}^*$ 在相同基下的表示矩阵是 $\boldsymbol{A}$ 的伴随矩阵 $\boldsymbol{A}^*$，并且对于任意 $\boldsymbol{x} \in V$ 和 $\boldsymbol{y} \in W$，等式 $\langle \boldsymbol{A}^* \boldsymbol{y} | \boldsymbol{x} \rangle_1 = \langle \boldsymbol{y} | \boldsymbol{A} \boldsymbol{x} \rangle_2$ 成立。

对于内积空间 `V`（内积为 $\langle \cdot | \cdot \rangle$）的一个子集 `S`，我们定义另一个子集 $S^\bot$ 如下：
$$
S^\bot \stackrel{\text{def}}{=} \left\{ \boldsymbol{v} \in V \middle| \langle \boldsymbol{x} | \boldsymbol{v} \rangle = 0 \text{ for all } \boldsymbol{x} \in S \right\}.
$$
那么 $S^\bot$ 是 `V` 的一个子空间，我们称之为 `S` 在 `V` 中的 *正交补子空间* 或 *正交补*。事实上，$\boldsymbol{0} \in S^\bot$，因为对于任意 $\boldsymbol{x} \in S$，有 $\langle \boldsymbol{x} | \boldsymbol{0} \rangle = 0$。此外，对于 $a, b \in \mathbb{K}$ 和 $\boldsymbol{u}, \boldsymbol{v} \in S^\bot$，我们有 $a\boldsymbol{u} + b\boldsymbol{v} \in S^\bot$，因为对于任意 $\boldsymbol{x}$，
$$
\langle \boldsymbol{x} | a\boldsymbol{u} + b\boldsymbol{v} \rangle = a\langle \boldsymbol{x} | \boldsymbol{v} \rangle + b\langle \boldsymbol{x} | \boldsymbol{u} \rangle = 0.
$$
此外，如果 `W` 是 `V` 的一个有限维子空间，那么以下等式成立：

1.  1. $V = W \oplus W^\bot$,
2.  2. $W^{\bot \bot} = W$.



若 $\boldsymbol{v} \in W\cap W^\bot$，则 $\langle \boldsymbol{v} \bigm | \boldsymbol{v} \rangle = 0$，因此 $\boldsymbol{v} = \boldsymbol{0}$。于是，我们有 $W \cap W^\bot = \{\boldsymbol{0}\}$。此外，对于任意 $\boldsymbol{v} \in V$，令 $\boldsymbol{w} = \textbf{proj}_W(\boldsymbol{v})$ 且 $\boldsymbol{u} = \boldsymbol{v} - \boldsymbol{w}$。那么，$\boldsymbol{v} = \boldsymbol{w} + \boldsymbol{u}$，其中 $\boldsymbol{w} \in W$ 且 $\boldsymbol{u} \in W^\bot$。这意味着 $W \cup W^\bot$ 生成 $V$。因此，由习题 3.6 可得 $V = W \oplus W^\bot$。接下来，让我们证明 2。因为对于任意 $\boldsymbol{w} \in W$ 和 $\boldsymbol{v} \in W^\bot$，有 $\overline{\langle \boldsymbol{w} \bigm | \boldsymbol{v} \rangle} = \langle \boldsymbol{v} \bigm | \boldsymbol{w} \rangle = 0$，我们看到 $W \subset W^{\bot \bot}$。反之，任何 $\boldsymbol{v} \in W^{\bot \bot}$ 可由 1 分解为 $\boldsymbol{v} = \boldsymbol{w} + \boldsymbol{u}$，其中 $\boldsymbol{w} \in W$ 且 $\boldsymbol{u} \in W^\bot$。那么 $\boldsymbol{u} = \boldsymbol{v} - \boldsymbol{w} \in W^{\bot \bot}$，即 $\boldsymbol{u} \in W^\bot \cap W^{\bot \bot}$。因为由 1 知 $W^\bot \cap W^{\bot \bot} = \{\boldsymbol{0}\}$，我们有 $\boldsymbol{u} = \boldsymbol{0}$，从而 $\boldsymbol{v} = \boldsymbol{w} \in W$。

## 6.3 函数空间

设 $a, b \in \mathbb{R}$ 且 $a < b$。众所周知，任何连续函数 $f: [a, b] \rightarrow \mathbb{R}$ 都有定积分 $\displaystyle \int_a^b f(x) \, dx < \infty$。同样众所周知的是，该积分满足*正性性质*
$$ f \geqq 0 \ \Rightarrow \ \int_a^b f(x) \, dx \geqq 0, $$
其中等式成立当且仅当 $f = 0$，以及*线性性质*
$$ \int_a^b \bigl( \alpha f(x) + \beta g(x) \bigr) \, dx = \alpha \int_a^b f(x) \, dx + \beta \int_a^b g(x) \, dx $$
对于另一个连续函数 $g: [a, b] \rightarrow \mathbb{R}$ 和 $\alpha, \beta \in \mathbb{K}$。

令 $C([a, b], \mathbb{K})$ 表示从 $[a, b]$ 到 $\mathbb{K}$ 的所有连续函数的集合，它是定义在 $\mathbb{K}$ 上的 $[a, b]$ 上所有函数的线性空间 $\mathbb{K}^{[a, b]}$ 的一个子空间。对于复值函数 $f \in C([a, b], \mathbb{C})$，其定积分定义为
$$ \int_a^b f(x) \, dx \ {\mathop{=}\limits^{\textrm{def}}}\ \int_a^b \textrm{Re}\, f(x) \, dx + i \int_a^b \textrm{Im}\, f(x) \, dx. $$
我们在 $C([a, b], \mathbb{K})$ 上引入一个内积 $(f, g) \mapsto \langle f \bigm | g \rangle$，定义为
$$ \langle f \bigm | g \rangle \ {\mathop{=}\limits^{\textrm{def}}}\ \int_a^b \overline{f(x)} g(x) \, dx. $$
其中 $f, g \in C([a, b], \mathbb{K})$。

**习题 6.13**
证明上述二元函数 $\langle . \bigm | . \rangle$ 满足内积的公理。同时证明以下每个函数都是 $C([a, b], \mathbb{K})$ 的范数：
$$
\begin{array}{lll}
\left\| f \right\|_1 & {}{\mathop{=}\limits^{\textrm{def}}} & {}{\displaystyle \int_a^b \left| f(x) \right| \, dx}, \\
\left\| f \right\|_2 & {}{\mathop{=}\limits^{\textrm{def}}} & {}{\displaystyle \left( \int_a^b \left| f(x) \right|² \, dx \right)^{1/2}}, \\
\left\| f \right\|_\infty & {}{\mathop{=}\limits^{\textrm{def}}} & {}{\displaystyle \max_{a \leqq x \leqq b} \left| f(x) \right|}.
\end{array}
$$



我们将 `||·||_1`、`||·||_2` 和 `||·||_∞` 分别称为 `L¹`-*范数*、`L²`-*范数*和 `L^∞`-*范数*。特别地，`L²`-范数是由上述内积诱导出的范数。

### 练习 6.14

求解以下问题：

1.  (1)
    考虑由 `f_0(x) = 1`、`f_1(x) = x` 和 `f_2(x) = x²`（其中 `x ∈ [0,1]`）定义的单项式函数 `f_0, f_1, f_2 ∈ C([0,1], ℝ)`。求内积 `⟨f_m | f_n⟩`（其中 `m,n = 0,1,2`）以及范数 `||f_n||_1`、`||f_n||_2`、`||f_n||_∞`（其中 `n = 0,1,2`）。

2.  (2)
    考虑指数函数 `e_n(x) = e^{2πinx} ∈ C([0,1], ℂ)`（其中 `x ∈ [0,1]` 且 `n ∈ ℤ`，*i* 是虚数单位）。求内积 `⟨e_m | e_n⟩`（其中 `m,n = 0, ±1, ±2, ...`）。

我们使用 NumPy 计算 `⟨sin | cos⟩` 和 `||f_1||_2`。

**程序：** `integral.py`

**第 3–7 行：** `integral(f, dom)` 计算定积分 `∫_a^b f(x) dx`。其参数是函数 `f` 和包含两端点在内的 `N+1` 个点的数组 `dom`，该数组将区间 `[a,b]` 分成 *N* 个等份。我们使用*中点公式*进行数值积分。该方法通过 *N* 个矩形的面积总和来近似积分，每个矩形的面积是函数 *f* 在每个小区间中点的值乘以该区间的宽度。

**第 9、10 行：** 使用 `integral` 定义内积。

**第 12–16 行：** 根据这些范数的数学定义，定义 `L¹`-范数、`L²`-范数和 `L^∞`-范数。

**第 18–22 行：** 计算三角函数 `sin x` 和 `cos x` 在 `C([0,π], ℝ)` 上的内积，以及单项式 *x* 的 `L²`-范数，并将它们打印出来。

上述结果包含数值误差。精确值为
`⟨sin | cos⟩ = ∫_0^π sin(x) cos(x) dx = 0`，`||f_1||_2 = √(∫_0^π x² dx) = √(π³/3)`。
我们可以使用 SymPy 符号化地计算这些积分。注意，必须将被积函数作为字符串给出。

## 6.4 最小二乘、三角级数与傅里叶级数

对于 `x = (x_1, x_2, ..., x_n) ∈ ℝ^n` 和 `p = 0,1,2,...,k`，我们定义 `x^p` 为
`x^p = (x_1^p, x_2^p, ..., x_n^p)`。
对于给定的 `x = (x_1, x_2, ..., x_n)` 和 `y = (y_1, y_2, ..., y_n)`（均在 `ℝ^n` 中），寻找使值
`||a_0 x⁰ + a_1 x¹ + ... + a_k x^k - y||_2`
最小化的 `a_0, a_1, ..., a_k ∈ ℝ` 的问题，称为用多项式进行的*最小二乘逼近*。由于这不过是寻找 `y_0 = proj_W(y)`，其中 `W = ⟨x⁰, x¹, ..., x^k⟩`，因此我们可以使用格拉姆-施密特正交化方法。

**程序：** `lstsqr.py`

**第 8 行：** 随机生成 *n* 个介于 `-1` 和 1 之间的数 `x_1 < x_2 < ... < x_n`，并设置 `x = (x_1, x_2, ..., x_n)`。



**第 9–11 行：** 令 $${\boldsymbol{z}}=4{\boldsymbol{x}}³-3{\boldsymbol{x}}$$，并令 $${\boldsymbol{y}}$$ 为 $${\boldsymbol{z}}$$ 加上误差，该误差是 *n* 维向量，其分量为相互独立的随机数，服从均值为 0、标准差为 $$\sigma = 0.2$$ 的正态分布。在图 6.5 中，带有 $$1\sigma$$ 误差棒的点代表 $${\boldsymbol{z}}$$，而一条相对曲折的线（实线）代表 $${\boldsymbol{y}}$$。

**第 12、13 行：** $${\boldsymbol{y}}_0$$ 是通过用三次函数对 $${\boldsymbol{y}}$$ 进行最小二乘逼近得到的光滑曲线。这样的曲线称为*回归曲线*（如果是直线则称为*回归线*）。从图中可以看出，$${\boldsymbol{y}}_0$$ 的曲线（虚线）比 $${\boldsymbol{y}}$$ 更接近 $${\boldsymbol{z}}$$。

![图 6.5](img/524968_1_En_6_Fig5_HTML.png)

图 6.5

最小二乘逼近

我们考虑在函数空间 $$C\left( \left[ 0,1\right] \!,\mathbb {R}\right)$$ 开头引入的内积。令
$$
e_k\left( t\right) \ {\mathop {=}\limits ^\textrm{def}}\ \left\{ \begin{array}{ll} \sqrt{2}\,{\sin \left( 2\pi kt\right) }{}&{}\text { if } k<0,\\ \ 1&{}\text { if } k=0, \\ \sqrt{2}\,{\cos \left( 2\pi kt\right) }{}&{}\text { if } k>0,\\ \end{array} \right.
$$
对于 $$k=0,\pm 1,\pm 2,\dots$$，则集合 $$E{\mathop {=}\limits ^\textrm{def}}\left\{ \dots ,e_{-1},e_0,e_1,\dots \right\}$$ 成为 $$C\left( \left[ 0,1\right] \!,\mathbb {R}\right)$$ 的一个（无限）标准正交系（练习 6.15）。从其图形（图 6.6）观察，*k* 的绝对值越大，$$e_k$$ 的*频率*越高，*波长*越短。对于任意 $$f\in C\left( \left[ 0,1\right] \!,\mathbb {R}\right)$$ 和 $$K\in \mathbb {N}$$，我们定义
$$
f_K{\mathop {=}\limits ^\textrm{def}}\sum _{k=-K}^K\langle {e_k}\bigm |{f}\rangle e_k
$$
。已知收敛性^(⁸⁰)
$$
\lim _{K\rightarrow \infty }\left\| {f-f_K}\right\| _2}=0
$$
，并且我们有*三角级数展开*
$$
f\ =\ \sum _{k=-\infty }^\infty \langle {e_k}\bigm |{f}\rangle e_k
$$
，这是 *f* 在 $$L²$$-范数收敛意义下的展开。变换 $$f\mapsto f_K$$ 称为具有*截止频率* *K* 的*低通滤波器*，它是 $$C\left( \left[ 0,1\right] \!,\mathbb {R}\right)$$ 到由 $$E_K{\mathop {=}\limits ^\textrm{def}}\left\{ e_{-K},\dots ,e_0,\dots ,e_K\right\}$$ 生成的子空间的正交投影。函数 $$f_K$$ 可以看作是去除了 *f* 的高频分量。

练习 6.15

证明 *E* 是 $$C\left( \left[ 0,1\right] \!,\mathbb {R}\right)$$ 的一个标准正交系，即对于所有 $$i, j=0,\pm 1,\pm 2,\dots$$，有 $$\langle {e_i}\bigm |{e_j}\rangle = \delta _{ij}$$。

为了用计算机求解问题，我们取 *n* 个点 $$0=t_0<t_1<\cdots <t_{n-1}<1$$ 等分 *f* 的定义域 $$\left[ 0, 1\right]$$，并考虑向量 $${\boldsymbol{f}}=\bigl (f\left( t_0\right) \!, f\left( t_1\right) \!,\dots , f\left( t_{n-1}\right) \bigr )$$ 代替 *f* 本身。这个过程称为*采样*，$${\boldsymbol{f}}$$ 是 *f* 关于采样点 $$t_0, t_1, \dots , t_{n-1}$$ 的采样向量。这被视为将无限维线性空间 $$C\left( \left[ 0,1\right] \!,\mathbb {R}\right)$$ 投影到 *n* 维空间 $$\mathbb {K}^n$$，其内积是标准内积乘以 1/*n*。

**程序：** `trigonometric.py`

![图 6.6](img/524968_1_En_6_Figo_HTML.png)

**第 4–10 行：** `e(k, t)` 返回 $$e_k$$ 关于采样点数组 `t` 的采样向量。

**第 12–15 行：** `lowpass(K, t, f)` 返回 `f` 对于截止频率 `K` 的低通滤波。

**第 17–28 行：** 当作为主程序运行（而非作为库）时，绘制图 6.6。

![图 6.6](img/524968_1_En_6_Fig6_HTML.png)

图 6.6

三角函数 $$e_{-1}, e_{-2}, e_{-3}$$（左）和 $$1, e_1, e_2, e_3$$（右）

**程序：** `brown.py`

![图 6.7](img/524968_1_En_6_Figp_HTML.png)

**第 3 行：** 从上一个程序 `trigonometric.py` 导入低通滤波作为库。

**第 7–11 行：** 创建一个包含高频分量的连续函数 *f*。^(⁸¹)

**第 13–20 行：** 对于每个 $$K=0, 1, 2, 4, 8, 16, 32, 64, 128$$，绘制 $$g_K$$ 的图形，并与 *f* 的图形叠加（图 6.7）。

![图 6.7](img/524968_1_En_6_Fig7_HTML.png)

图 6.7

低通滤波器



在配备第 6.3 节引入的内积的复线性空间 `C([0,1], \mathbb{C})` 中，`E = \{ e_k | e_k(t) = e^{2\pi i kt}, k = \dots, -2, -1, 0, 1, 2, \dots \}` 构成一个标准正交系（参见习题 6.14 (2)）。对于 `f \in C([0,1], \mathbb{C})`，其傅里叶系数由 `\langle e_k | f \rangle = \int_0¹ e^{-2\pi ikt} f(t) dt` 给出，其中 `k = \dots, -2, -1, 0, 1, 2, \dots`。与三角级数的情况类似，无穷级数展开式 `f = \sum_{k=-\infty}^{\infty} \langle e_k | f \rangle e_k` 在 `L²`-范数收敛的意义下成立。这个展开式被称为*傅里叶级数展开*，而 `f_K = \sum_{k=-K}^{K} \langle e_k | f \rangle e_k` 是 *f* 的一个截止频率为 *K* 的低通滤波器。

在计算机上处理这个问题时，我们像处理三角级数一样，用 `\mathbb{C}^n` 中的采样向量来替代 `C([0,1], \mathbb{C})` 中的函数。设 *n* 为自然数，并令 `dt = 1/n` 和 `t_j = j dt`。我们将 *E* 中的 `e_k` 替换为向量 `\boldsymbol{e}_k = (e_k(t_0), e_k(t_1), \dots, e_k(t_{n-1}))`。由于 `e^{2\pi it}` 是一个周期为 1 的 *t* 的函数，即 `e^{2\pi it} = e^{2\pi i(t-1)}`，我们有 `e_{n-k}(t_j) = e^{2\pi i(n-k)j/n} = e^{2\pi i(-k)j/n} = e_{-k}(t_j)`。因此，`\boldsymbol{e}_{n-k} = \boldsymbol{e}_{-k}`。

低通滤波器的程序如下所示：

**程序：** `fourier.py`

绘制给定 *k* 值的复数值采样函数 `\boldsymbol{e}_k` 的三维图形。`k = 0, 1, 2, 100, 300, 500, 700, 900, 998, 999` 的图形如图 6.8 所示。该图绘制为折线图，但如果我们想查看散点图，可以删除第 22 行或将其注释掉（在 `ax.plot` 前插入 `#`）。我们可以观察到 `\boldsymbol{e}_{1000-k} = \boldsymbol{e}_{-k}`。

![图 6.8](img/524968_1_En_6_Fig8_HTML.png)

**习题 6.16**

在程序 `brown.py` 中，为了将此程序 `fourier.py` 作为库使用并导入这个低通滤波器，请注释掉第 3 行并取消注释第 4 行，然后执行程序。修改后的 `brown.py` 将在第 17 行显示一个警告，因为 `f_K` 取复数值。如果我们在第 17 行使用 `f_K.real` 代替 `f_K`，警告将会消失。同时显示 `f_K.imag`。

## 6.5 正交函数系

设 *X* 是 `\mathbb{R}` 的一个区间，并设 `w: X \rightarrow [0, \infty)` 是一个在 *X* 上除有限个 `x \in X` 外取正值的连续函数。我们称 *w* 为一个*权函数*。对于 `f, g \in \mathbb{C}^X`，只要右侧的有限定积分存在，就定义 `\langle f | g \rangle = \int_X \overline{f(x)} g(x) w(x) dx`。该积分存在性的问题超出了本书的范围，我们在此不深入讨论。⁸² 在本节中，我们只考虑 `f(x)` 和 `g(x)` 为多项式的情况，但如果积分区间是开区间或无穷区间，我们需要使用广义积分。

*V* 是 *X* 上所有多项式的集合，它是一个在 `\mathbb{K}` 上的内积空间，配备了上述依赖于 *w* 的内积。对 `\{1, x, x², \dots, x^n\} \subseteq V` 应用格拉姆-施密特正交化方法得到的正交系称为*正交多项式*系。正交多项式因 *X* 和 *w* 的组合不同而不同（表 6.1）。

让我们使用我们已经制作的用于格拉姆-施密特正交化的库 `gram_schmidt`。由于它适用于 `\mathbb{K}^n` 中的向量，我们必须将多项式视为采样向量。这里我们创建定义域有限的勒让德多项式和第一类及第二类切比雪夫多项式。

**表 6.1** 正交多项式与权函数

| 多项式 | *X* | `\omega` |
| --- | --- | --- |
| 勒让德— | `-1 \leqq x \leqq 1` | 1 |
| 切比雪夫—第一类 | `-1 < x < 1` | `\dfrac{1}{\sqrt{1-x²}}` |
| 切比雪夫—第二类 | `-1 \leqq x \leqq 1` | `\sqrt{1-x²}` |
| 拉盖尔— | `0 \leqq x < \infty` | `e^{-x}` |
| 埃尔米特— | `- \infty < x < \infty` | `e^{-x²}` |

**程序：** `poly_np1.py`



**第 5–7 行：** 我们将 `$$-1$$` 与 1 之间的区间等分为 10000 份，并将子区间的中点作为采样点。利用这些点，我们采用中点公式进行数值积分，并避免第一类切比雪夫多项式在区间端点处被积函数出现除以零的情况。

**第 9–13 行：** 创建一个字典，其值分别为关于勒让德多项式、第一类和第二类切比雪夫多项式的加权函数的内积的 lambda 表达式。

![图 6.9](img/524968_1_En_6_Fig9_HTML.png)

图 6.9

勒让德多项式图像（左：`$$\left\| {e_n}\right\| =1$$`，右：`$$e_n\left( 1\right) =1$$`）

**第 15 行：** 列出次数不超过 5 的向量化单项式。

**第 16 行：** 应用格拉姆-施密特正交化。通过为`name`参数赋值来获得所需的正交多项式。本例中，我们寻求勒让德多项式。

**第 17–19 行：** 绘制所得正交多项式的图像（图 6.9，左）。

在 NumPy 的`polynomial`模块中，定义了正交多项式。^(⁸³) 使用它们，让我们绘制正交多项式的图像。

**程序：** `poly_np2.py`

![poly_np2.py 输出](img/524968_1_En_6_Figs_HTML.png)

**第 2–5 行：** `polynomial`模块不仅定义了每种正交多项式，还包含一些用于数值计算的工具。这里，我们只导入绘制图像所必需的部分。

**第 8 行：** 数组`x1`是勒让德多项式的积分区间。

**第 9 行：** `x2`是从`x1`中移除两端点后的区间，是第一类切比雪夫多项式的积分区间。

**第 10 行：** 拉盖尔多项式的积分区间是从 0 到`$$ \infty $$`，但我们将区间上界设为`$$x=10$$`，忽略 10 以上的积分，因为那里的权重值不超过`$$e^{-10}$$`。

**第 11 行：** 埃尔米特多项式的积分区间是从`$$-\infty $$`到`$$\infty $$`，但我们将其视为`$$-3\leqq x\leqq 3$$`，忽略区间外的部分。

**第 13–19 行：** 取消注释其中一行并运行。我们可以选择多项式本身，或者选择多项式乘以权重函数的函数。对于埃尔米特多项式，后者可能更能体现其特性。

**第 20–23 行：** 绘制六个次数不超过 5 的勒让德多项式的图像（图 6.9，右）。这些与通过原始格拉姆-施密特正交化得到的勒让德多项式（图 6.9，左）不同。这里没有将函数的范数归一化（归一化为 1），而是将`$$x=1$$`处的值对齐为 1。这种形式通常更常被称为勒让德多项式。

**练习 6.17**

绘制其他多项式的图像并相互比较。

多项式的格拉姆-施密特正交化也可以通过符号计算来执行。手动计算很困难，因此可以借助 SymPy。

**程序：** `poly_sp1.py`

![poly_sp1.py 输出](img/524968_1_En_6_Figt_HTML.png)

**第 1 行：** 在 SymPy 中，`oo`表示`$$\infty $$`。

**第 2 行：** 使用符号`x`作为积分变量。

**第 4–10 行：** `D`是一个字典，其值为积分区间和权重的元组。

**第 11 行：** 选择勒让德多项式的积分区间和权重函数。

**第 13、14 行：** 参数`expr1`和`expr2`是`x`的多项式，通过符号定积分计算这两个多项式的内积。即使积分区间是无穷的，或者被积函数在端点发散，定积分也能通过反常积分正确处理。

**第 16–23 行：** 定义应用格拉姆-施密特正交化的函数。

**第 25–27 行：** 求次数不超过 3 的勒让德多项式。

![poly_sp1.py 输出](img/524968_1_En_6_Figu_HTML.png)

正交多项式也内置于 SymPy 中。运行以下程序，我们可以观察到与之前结果（如在 NumPy 实验中）的差异。

**程序：** `poly_sp2.py`

![poly_sp2.py 输出](img/524968_1_En_6_Figv_HTML.png)

![poly_sp2.py 输出](img/524968_1_En_6_Figw_HTML.png)

**练习 6.18**

尝试勒让德多项式以外的其他多项式。比较 NumPy 和 SymPy 的结果。

## 6.6 向量序列的收敛性

考虑一个无限向量序列 `$$ {\boldsymbol{x}}_1,\ {\boldsymbol{x}}_2,\ \dots ,\ {\boldsymbol{x}}_k,\ \dots $$`，其中 `$$ {\boldsymbol{x}}_k=\left( x_1^{(k)},x_2^{(k)},\dots ,x_n^{(k)}\right) \in \mathbb {K}^n $$`。它被称为*向量序列*，记作 `$$\left\{ {\boldsymbol{x}}_k\right\} _{k=1}^\infty $$`。对于 `$$ {\boldsymbol{x}}\in \mathbb {K}^n $$`，如果满足以下条件 1 到 4（如下所示，它们彼此等价），则称序列 `$$\left\{ {\boldsymbol{x}}_k\right\} _{k=1}^\infty $$` 当 `$$k\rightarrow \infty $$` 时*收敛*于 `$$ {\boldsymbol{x}} $$`。此时，`$$ {\boldsymbol{x}} $$` 被称为 `$$\left\{ {\boldsymbol{x}}_k\right\} _{k=1}^\infty $$` 的*极限*，并记为 `$$ {\boldsymbol{x}} = \displaystyle {\lim _{k\rightarrow \infty }{\boldsymbol{x}}_k} $$`。

1.  `$$\displaystyle {\lim _{k\rightarrow \infty }\left\| {{\boldsymbol{x}}-{\boldsymbol{x}}_k}\right\| _1=0} $$`,
2.  `$$\displaystyle {\lim _{k\rightarrow \infty }\left\| {{\boldsymbol{x}}-{\boldsymbol{x}}_k}\right\| _2=0} $$`,
3.  `$$\displaystyle {\lim _{k\rightarrow \infty }\left\| {{\boldsymbol{x}}-{\boldsymbol{x}}_k}\right\| _\infty =0} $$`,
4.  `$$\displaystyle {\lim _{k\rightarrow \infty }\left| x_i-x_i^{(k)}\right| =0} $$` 对于每个 `$$i=1,2,\dots ,n$$`。



等价性证明如下。由不等式
$$ \Bigl (\max _{1\leqq i\leqq n}\left| x_i\right| \Bigr )²\ =\ \max _{1\leqq i\leqq n}\left| x_i\right| ²\ \leqq \ \sum _{i=1}^n\left| x_i\right| ²\ \leqq \ \bigg (\sum _{i=1}^n\left| x_i\right| \bigg )²\ \leqq \ \Bigl (n\max _{1\leqq i\leqq n}\left| x_i\right| \Bigr )², $$
我们有
$$ \left\| {{\boldsymbol{x}}}\right\| _\infty \ \leqq \ \left\| {{\boldsymbol{x}}}\right\| _2\ \leqq \ \left\| {{\boldsymbol{x}}}\right\| _1\ \leqq \ n\left\| {{\boldsymbol{x}}}\right\| _\infty $$
对于 $${\boldsymbol{x}}=\left( x_1,x_2,\dots ,x_n\right) \in \mathbb {K}^n$$。由此可得 $$1\Rightarrow 2$$ 和 $$ 2 \Rightarrow 3$$，并且由于 *n* 是一个固定数，$$3 \Rightarrow 1$$ 也成立。因此，1、2 和 3 彼此等价。进一步，我们有 $$1\Rightarrow 4$$，因为对于每个 $$i=1,2,\dots ,n$$，都有 $$|x_i| \leqq \left\| {{\boldsymbol{x}}}\right\| _1$$。最后，$$4 \Rightarrow 1$$ 成立，因为
$$ \lim _{k\rightarrow \infty }\left\| {{\boldsymbol{x}}-{\boldsymbol{x}}_k}\right\| _1\ =\ \lim _{k\rightarrow \infty }\sum _{i=1}^n\left| x_i-x_i^{(k)}\right| \ =\ \sum _{i=1}^n\lim _{k\rightarrow \infty }\left| x_i-x_i^{(k)}\right| \ =\ 0\. $$

以下程序绘制了向量序列如何收敛，以及随着序列收敛，三种范数如何变化（图 6.10）。

**程序：** `limit.py`

![](img/524968_1_En_6_Figx_HTML.png)

![](img/524968_1_En_6_Fig10_HTML.png)

图 6.10

向量序列的收敛与范数的变化

当 $$\displaystyle {\lim _{k\rightarrow \infty }{\boldsymbol{x}}_k={\boldsymbol{x}}$$ 时，以下结果成立：

1.  对于任意 $${\boldsymbol{y}}\in \mathbb {K}^n$$，$$\displaystyle {\lim _{k\rightarrow \infty }\langle {{\boldsymbol{x}}_k}\bigm |{{\boldsymbol{y}}}\rangle =\langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle }$$，

2.  对于任意 (*m*, *n*)-矩阵 $${\boldsymbol{A}}$$，$$\displaystyle {\lim _{k\rightarrow \infty }{\boldsymbol{Ax}}_k={\boldsymbol{Ax}}}$$。

利用施瓦茨不等式，我们有
$$ 0\ \leqq \ \left| \langle {{\boldsymbol{x}}}\bigm |{{\boldsymbol{y}}}\rangle -\langle {{\boldsymbol{x}}_k}\bigm |{{\boldsymbol{y}}}\rangle \right| \ =\ \left| \langle {{\boldsymbol{x}}-{\boldsymbol{x}}_k}\bigm |{{\boldsymbol{y}}}\rangle \right| \ \leqq \ \left\| {{\boldsymbol{x}}-{\boldsymbol{x}}_k}\right\| \left\| {{\boldsymbol{y}}}\right\| \!, $$
由此可得 1。我们有 2，因为 $${\boldsymbol{Ax}}_k$$ 逐分量收敛到 $${\boldsymbol{Ax}}$$。

## 6.7 傅里叶分析

在数学中，通常用一个空间来表示另一个空间，或者将其投影到一个子空间上，然后分析这个被表示或被投影的空间。举一个例子，选择定义在 $$\mathbb {K}$$ 上的 *n* 维线性空间 *V* 的一个基，并用同构空间 $$\mathbb {K}^n$$ 来表示 *V*。在这种情况下，选择一个对所分析问题方便的基很重要。广义上的*傅里叶分析*，其思想是通过考虑各种内积和标准正交基，将目标空间表示为 $$\mathbb {K}^n$$ 并将其投影到其子空间上。它包含了本章涵盖的最小二乘逼近和正交函数系的主题，以及它们的应用和更深入的思想（在第 10 章中讨论）。

另一方面，狭义上的傅里叶分析指的是关于傅里叶级数 $$F(t) = \displaystyle {\sum _{k\in \mathbb {Z}}x_ke^{-2\pi ikt}}^{\phantom {F}}_{\phantom {P}}(t \in 0,1))$$ 和*傅里叶积分* $$F(\omega ) = \displaystyle {\int _{-\infty }^\infty e^{-2\pi i\omega t}x\left( t\right) dt}^{\phantom {F}}_{\phantom {P}}(\omega \in \mathbb {R})$$ 的基本理论及其应用^([⁸⁴)。将给定函数 $$x\left( t\right) $$ 表示为傅里叶级数称为*傅里叶级数展开*。这是内积空间中傅里叶展开的一个特例。此外，通过傅里叶积分将时间 *t* 的函数 $$x\left( t\right) $$ 变换为频率 $$\omega $$ 的函数 $$F(\omega )$$ 称为*傅里叶变换*。



在计算机上计算傅里叶级数时，我们必须用有限级数来近似无限级数，正如我们在第 6.4 节中所做的那样，对函数在有限个点上进行采样，并用一个有限维向量来替代它。对于给定的`f ∈ C([0,1], ℂ)`和`k ∈ ℤ`，我们用`∑_{l=0}^{n-1} e^{-2πikt_l} f(t_l) Δt`来近似定积分`∫₀¹ e^{-2πikt} f(t)`，其中`n`是一个足够大的自然数，`Δt = 1/n`，且对于`l = 0,1,…,n-1`，`t_l = lΔt`。函数`e_k(t) = e^{2πikt}`（其中`0 ≤ t < 1`，`k ∈ ℤ`）被`ℂⁿ`中的向量`e_k = (1/√n)(e^{2πikt_0}, e^{2πikt_1}, …, e^{2πikt_{n-1}})`所替代，而内积`⟨e_k | e_l⟩`则被`ℂⁿ`上的标准内积`⟨e_k | e_l⟩ = (1/n) ∑_{j=0}^{n-1} e^{2πi(l-k)t_j}`所替代，其中`k,l = 0,1,…,n-1`。上式右侧在`k = l`时为 1，否则为 0，因为其各项均匀分布在复平面单位圆上一个正`n`边形的顶点上。因此，`{e_0, e_1, …, e_{n-1}}`是`ℂⁿ`的一组标准正交基。^(⁸⁵)

设`x ∈ ℂⁿ`，则其关于该基的表示`x̂ = (⟨e_0 | x⟩, ⟨e_1 | x⟩, …, ⟨e_{n-1} | x⟩)`是一个傅里叶系数的元组，被称为`x`的*离散傅里叶变换*。傅里叶系数绝对值的平方序列`|⟨e_0 | x⟩|², |⟨e_1 | x⟩|², …, |⟨e_{n-1} | x⟩|²`被称为`x`的*功率谱*。根据定理 6.2 中的里斯-费舍尔恒等式，功率谱之和等于`‖x‖₂²`。

另一方面，对于`y = (y_0, y_1, …, y_{n-1}) ∈ ℂⁿ`，定义`ỹ`为`ỹ = y_0 e_0 + y_1 e_1 + ⋯ + y_{n-1} e_{n-1}`，并称之为`y`的*离散傅里叶逆变换*。恒等式`x = ỹ̂`不过是`x`的傅里叶展开。映射`x ↦ x̂`是`ℂⁿ`到其自身的同构，而`y ↦ ỹ`是其逆映射。根据帕塞瓦尔恒等式和里斯-费舍尔恒等式，这个同构保持范数和内积不变。

**练习 6.19**

求离散傅里叶变换的矩阵表示，即从标准基到`{e_0, e_1, …, e_{n-1}}`的基变换矩阵。

`e_0, e_1, …, e_{n-1}`的图形如第 6.4 节图 6.8 所示。恒等式`e_{-1} = e_{n-1}, e_{-2} = e_{n-2}, …`成立，并且排列好的`e_0, e_1, …, e_{n-1}`中靠近中心的那些具有更高的频率（在单位圆上的旋转次数）。低通滤波器`x ↦ ∑_{k=-K}^K ⟨e_k | x⟩ e_k`是一个投影，它投影到由`{e_{-K}, …, e_0, …, e_K}`生成的子空间上，从而去除了高频部分。



让我们用实际的语音数据进行实验。例如，如果音频数据使用 22050 的采样率，那么即使 1 秒长的声音也可能是 22050 维的。对于如此高维的向量，如果使用本章的`fourier.py`作为库，低通滤波器的计算将花费相当长的时间。让我们使用一种称为*快速傅里叶变换*^(⁸⁶)的方法来高速查找傅里叶系数。NumPy 的`fft`模块定义了实现快速傅里叶变换算法的函数`fft`和`ifft`。前者是用于查找向量的傅里叶系数（快速傅里叶变换）的函数，后者是用于将傅里叶系数转换为向量（逆快速傅里叶变换）的函数。

让我们定义一个`Sound`类，它不仅能读取 WAV 格式的音频数据文件并保存，还具有查找其功率谱和低通滤波器的方法。首先，我们解释其规格。如果我们有一个单声道 WAV 格式的文件`example.wav`，那么通过设置`S = Sound('example')`，音频数据将被读入变量`S`。音频数据的各种信息可以通过表 6.2 中列出的对象变量来引用。^(⁸⁷)此外，还定义了表 6.3 中列出的两个方法。^(⁸⁸)我们在程序`power_spectrum.py`和`lowpass.py`中展示了两个使用`Sound`类的示例。

### 表 6.2 对象变量

| 表达式 | 内容 |
| --- | --- |
| `S.len` | 采样点数（整数） |
| `S.tmax` | 以秒为单位的录制时间（实数） |
| `S.time` | 时间轴上的采样点（实数数组） |
| `S.data` | 音频数据（实数数组 *x*，其中 ![$$-1\leqq x<1$$](img/524968_1_En_6_Chapter_TeX_IEq507.png) ） |
| `S.fft` | 傅里叶系数（复数数组） |

### 表 6.3 类方法

| 表达式 | 功能 |
| --- | --- |
| `S.power_spectrum(rng)` | 返回音频数据的功率谱，以便使用 Matplotlib 在图表中显示。如果指定了名称参数`rng`为 ![$$\left( r_1,r_2\right) $$](img/524968_1_En_6_Chapter_TeX_IEq508.png) ，则谱图包含此区间，否则默认包含整个长度 |
| `S.lowpass(K)` | 返回截止频率为 *K* 的低通滤波器。同时，通过滤波器的音频数据将保存为以原始文件名加上截止频率命名的 WAV 文件 |

### 程序：power_spectrum.py

![](img/524968_1_En_6_Figy_HTML.png)

**第 4 行：** `CEG.wav`是在第 2 章实验中创建的和弦，`mono.wav`是人声的单声道声音。使用不带扩展名的文件名作为参数，创建两个`Sound`类的对象进行比较，并分别用名称`sound1`和`sound2`引用它们。

**第 7、8 行：** 绘制频率低于 1000 的`sound1`的功率谱（图 6.11，左）。峰值出现在 C、E 和 G 音符的位置。

![](img/524968_1_En_6_Fig11_HTML.png)

图 6.11 功率谱

**第 9、10 行：** 绘制人声`sound2`的功率谱（图 6.11，右）。功率谱在中心附近和两端为 0，并集中在某个频带内。

### 练习 6.20

虽然 C、E 和 G 音符的声音是以相同比例添加的，但峰值音高不同。这是因为它们的频率不是整数。将上述程序的第 8 行更改为放大频率峰值附近并观察。

### 练习 6.21

解释为什么功率谱在 0 附近对称出现。（提示：这对于实向量 ![$${\boldsymbol{x}}\in \mathbb {R}^n$$](img/524968_1_En_6_Chapter_TeX_IEq510.png) 的离散傅里叶变换 ![$$\widehat{{\boldsymbol{x}}}\in \mathbb {C}^n$$](img/524968_1_En_6_Chapter_TeX_IEq509.png) 通常是成立的，但对于复向量 ![$${\boldsymbol{x}}\in \mathbb {C}^n$$](img/524968_1_En_6_Chapter_TeX_IEq511.png) 则不成立。）

### 程序：lowpass.py

![](img/524968_1_En_6_Figz_HTML.png)

**第 6 行：** 将截止频率设置为 3000，创建低通滤波器的声音数据，并将其保存为`mono3000.wav`。

![](img/524968_1_En_6_Fig12_HTML.png)

图 6.12 音频数据的低通滤波器

**第 9、10 行：** 同时显示原始声音和通过低通滤波器的声音的波形（图 6.12，左）。

**第 11、12 行：** 放大并显示其中一部分（图 6.12，右）。通过低通滤波器的声音波形是一条相对平滑的曲线，去除了包含高频成分的尖锐峰值。

### 练习 6.22

聆听`mono3000.wav`的声音，并将其与原始声音`mono.wav`进行比较。同时，显示`mono3000.wav`声音的功率谱。此外，尝试不同的截止频率进行实验，观察会发生什么。

以下是`Sound`类的实现示例。

### 程序：sound.py

![](img/524968_1_En_6_Figaa_HTML.png)

**第 4–31 行：** 定义一个`Sound`类，它使用三个方法。

**第 5–13 行：** 第一个方法称为*类初始化方法*^(⁸⁹)，在创建对象时执行。在此定义决定对象属性的对象变量。`Self`是一个临时名称，当创建此类的对象时，它将被对象名称替换。这里也执行了快速傅里叶变换。

**第 15–22 行：** 定义`power_spectrum`方法。类的方法与普通函数相同，但调用该方法的对象名称会作为第一个参数传递。我们习惯上使用临时名称`self`作为第一个参数。当我们实际为对象调用`power_spectrum`方法时，对象名称用作方法的前缀，并且第一个参数被省略。在类定义内部，我们可以像使用对象变量一样使用临时前缀`self`。带有前缀`self`的名称在整个类定义中是通用的。不带前缀的名称是局部名称，在使用该名称的方法内有效。

**第 24–31 行：** 定义`lowpass`方法。在第 26 行进行复制，以防止原始傅里叶变换数据被低通滤波器破坏。假设`U`的元素排列为 ![$$u_0,u_1,\dots ,u_{n-1}$$](img/524968_1_En_6_Chapter_TeX_IEq512.png) 。在第 27 行，对于 ![$$k+1\leqq i<n-k$$](img/524968_1_En_6_Chapter_TeX_IEq514.png) 令 ![$$u_i=0$$](img/524968_1_En_6_Chapter_TeX_IEq513.png) ，将数组`U`更改为 ![$$ u_0,\ u_1,\ \dots ,\ u_k,\ 0,\ 0,\ \dots ,\ 0,\ u_{n-k},\ \dots ,\ u_{n-1}. $$](img/524968_1_En_6_Chapter_TeX_Equ56.png) 获取`U`的逆傅里叶变换。它成为一个元素为虚部为 0 的复数的数组，但由于它们仍然是复数类型，我们只取出实部。这就是通过低通滤波器的数据。

### 练习 6.23

通过绘制`fft.ifft(U).imag`的图形，检查第 28 行中`U`的逆傅里叶变换是否是一个虚部为 0 的复数数组。思考为什么通过傅里叶变换及其逆变换对实向量进行低通滤波后，结果仍然是实向量的数学原因。




# 7. 特征值与特征向量

本章讨论矩阵特征值问题，这是线性代数中与线性方程组理论同等重要的另一个主要主题。该问题基于*代数基本定理*，该定理指出任何具有复系数的多项式都有一个复根。我们将给出一个简短的证明。尽管证明需要一些高等分析知识，但读者稍加努力就能理解。

从应用的角度来看，矩阵特征值问题也非常重要。我们将在后续章节中研究一些具体的应用。在本章中，我们将学习在矩阵阶数为二阶或三阶的相对简单情况下，使用 Python 计算特征值和特征向量的过程。此外，我们还将解释矩阵的对角化及其方法。最后，我们介绍矩阵范数及其相关主题，这里同样需要一些高等分析知识。

## 7.1 酉矩阵与埃尔米特矩阵

我们用 `diag(λ₁, λ₂, ..., λₙ)` 表示对角元素为 `λ₁, λ₂, ..., λₙ` 的 *n* 阶对角矩阵

$$
\begin{bmatrix}
\lambda_1 & 0 & \cdots & 0 \\
0 & \lambda_2 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & \lambda_n
\end{bmatrix}
$$

在 NumPy 和 SymPy 中，对角矩阵的表示方式如下：

![NumPy 和 SymPy 中的对角矩阵](img/524968_1_En_7_Figa_HTML.png)

设 `A` 为一个方阵，`A*` 为其伴随矩阵。如果 `A* = A`，则称 `A` 为*埃尔米特矩阵*；如果 `Aᵀ = A`，则称 `A` 为*对称矩阵*。如果 `A*A = AA* = I`，即 `A⁻¹ = A*`，则称 `A` 为*酉矩阵*。*实矩阵*是指所有元素均为实数的矩阵。对于实矩阵，埃尔米特矩阵与对称矩阵是相同的。实酉矩阵 `A` 通常称为*正交矩阵*，其特征为 `A⁻¹ = Aᵀ`。




我们考虑 $\mathbb {K}^n$ 上的标准内积 $\left\langle {\cdot }\bigm |{\cdot }\right\rangle$ 和一个 $n$ 阶方阵 $\boldsymbol{A}$。对于任意 $\boldsymbol{x}, \boldsymbol{y} \in \mathbb {K}^n$，根据内积的定义和矩阵乘积的伴随性质（练习 4.12），我们有
$$ \left\langle {\boldsymbol{A}\boldsymbol{x}}\bigm |{\boldsymbol{y}}\right\rangle \ =\ \left( \boldsymbol{A}\boldsymbol{x}\right) ^*\boldsymbol{y}\ =\ \left( \boldsymbol{x}^*\boldsymbol{A}^*\right) \boldsymbol{y}\ =\ \boldsymbol{x}^*\left( \boldsymbol{A}^*\boldsymbol{y}\right) \ =\ \left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{A}^*\boldsymbol{y}}\right\rangle $$

如果 $\boldsymbol{A}$ 是埃尔米特矩阵，利用上述等式我们有
$$ \left\langle {\boldsymbol{A}\boldsymbol{x}}\bigm |{\boldsymbol{y}}\right\rangle \ =\ \left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{A^*y}}\right\rangle \ =\ \left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ay}}\right\rangle\!. $$
这个等式刻画了 $\boldsymbol{A}$ 是埃尔米特矩阵的特性。事实上，假设对于任意 $\boldsymbol{x},\boldsymbol{y}\in \mathbb {K}^n$，等式 $\left\langle {\boldsymbol{A}\boldsymbol{x}}\bigm |{\boldsymbol{y}}\right\rangle =\left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ay}}\right\rangle$ 成立。那么我们有 $\left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{A}^*\boldsymbol{y}-\boldsymbol{Ay}}\right\rangle =0$，令 $\boldsymbol{x}=\boldsymbol{A}^*\boldsymbol{y}-\boldsymbol{Ay}$，我们得到 $\left\| {\boldsymbol{A}^*\boldsymbol{y}-\boldsymbol{Ay}}\right\| ²=0$，因此对于所有 $\boldsymbol{y}\in \mathbb {K}^n$，有 $\boldsymbol{A}^*\boldsymbol{y}=\boldsymbol{Ay}$。从而，$\boldsymbol{A}^*=\boldsymbol{A}$，即 $\boldsymbol{A}$ 是埃尔米特矩阵。

酉矩阵与内积和范数密切相关。如果 $\boldsymbol{A}$ 是一个酉矩阵，那么对于任意 $\boldsymbol{x}, \boldsymbol{y} \in \mathbb {K}^n$，有
$$ \left\langle {\boldsymbol{Ax}}\bigm |{\boldsymbol{Ay}}\right\rangle \ =\ \left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{A}^*\boldsymbol{Ay}}\right\rangle \ =\ \left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{y}}\right\rangle $$
由此，令 $\boldsymbol{y} = \boldsymbol{x}$，我们同样得到对于所有 $\boldsymbol{x}\in \mathbb {K}^n$，有 $\left\| {\boldsymbol{Ax}}\right\| =\left\| {\boldsymbol{x}}\right\|$。换句话说，酉矩阵保持内积和范数不变，我们称这样的映射 $\boldsymbol{x} \mapsto \boldsymbol{Ax}$ 为 *酉变换*。$\mathbb {R}²$ 中的旋转矩阵就是酉矩阵（正交矩阵）的一个例子。

### 练习 7.1

证明：如果 $\boldsymbol{A}$ 保持内积不变，则 $\boldsymbol{A}$ 是一个酉矩阵。⁹⁰

将 $\boldsymbol{A}$ 写成列向量形式 $\boldsymbol{A}=\big [\begin{array}{cccc}\boldsymbol{a}_1&{}\boldsymbol{a}_2&{}\cdots &{}\boldsymbol{a}_n\\ \end{array}\big ]$，其中列向量为 $\boldsymbol{a}_1$, $\boldsymbol{a}_2$, ... 和 $\boldsymbol{a}_n$，那么
$$ \left\langle {\boldsymbol{a}_i}\bigm |{\boldsymbol{a}_j}\right\rangle \ =\ \boldsymbol{a}^*_i\boldsymbol{a}_j\ =\ \left( \boldsymbol{A}^*\boldsymbol{A} \right) _{ij}, $$
其中 $\left( \boldsymbol{A}^*\boldsymbol{A} \right) _{ij}$ 表示 $\boldsymbol{A}^*\boldsymbol{A}$ 的 $(i, j)$ 元素。因此，$\left\{ \boldsymbol{a}_1,\boldsymbol{a}_2,\dots ,\boldsymbol{a}_n\right\}$ 是 $\mathbb {K}^n$ 的一个标准正交基，当且仅当 $\left( \boldsymbol{A}^*\boldsymbol{A} \right) _{ij} = \delta _{ij}$，当且仅当 $\boldsymbol{A}^*\boldsymbol{A} = \boldsymbol{I}$，当且仅当 $\boldsymbol{A}$ 是酉矩阵。

一个 $n$ 阶方阵 $\boldsymbol{A}$ 被称为 *半正定*（或 *非负定*）的，如果对于所有 $\boldsymbol{x}\in \mathbb {K}^n$，有 $\left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ax}}\right\rangle \geqq 0$；被称为 *正定* 的，如果对于所有 $\boldsymbol{x} \not = \boldsymbol{0}$，有 $\left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ax}}\right\rangle >0$。

### 练习 7.2

对于对角矩阵 $\boldsymbol{A} = \textbf{diag}\left( \lambda _1,\lambda _2,\dots ,\lambda _n\right)$，证明以下等价关系：

1.  (1) $\boldsymbol{A}\text { 是埃尔米特矩阵}\ \Leftrightarrow \ \lambda _1,\dots ,\lambda _n\in \mathbb {R}$，
2.  (2) $\boldsymbol{A}\text { 是酉矩阵}\ \Leftrightarrow \ \left| \lambda _1\right| =\cdots =\left| \lambda _n\right| =1$，
3.  (3) $\boldsymbol{A}\text { 是正定矩阵}\ \Leftrightarrow \ \lambda _1,\dots ,\lambda _n>0$，
4.  (4)



![$$\boldsymbol{A}\text { 是一个半正定矩阵}\ \Leftrightarrow \ \lambda _1,\dots ,\lambda _n\geqq 0$$](img/524968_1_En_7_Chapter_TeX_IEq60.png) .

当 ![$$\mathbb {K}=\mathbb {C}$$](img/524968_1_En_7_Chapter_TeX_IEq61.png) 时，让我们证明任何半正定矩阵都是厄米矩阵。设 ![$$\boldsymbol{A}$$](img/524968_1_En_7_Chapter_TeX_IEq62.png) 是一个半正定矩阵。那么，根据内积的线性性质，对于所有 ![$$\boldsymbol{x},\boldsymbol{y}\in \mathbb {C}^n$$](img/524968_1_En_7_Chapter_TeX_IEq63.png)，我们有
![$$ \left\langle {\boldsymbol{x}+\boldsymbol{y}}\bigm |{\boldsymbol{A}\left( \boldsymbol{x}+\boldsymbol{y}\right) }\right\rangle -\left\langle {\boldsymbol{x}-\boldsymbol{y}}\bigm |{\boldsymbol{A}\left( \boldsymbol{x}-\boldsymbol{y}\right) }\right\rangle \ =\ 2\left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ay}}\right\rangle +2\left\langle {\boldsymbol{y}}\bigm |{\boldsymbol{Ax}}\right\rangle $$](img/524968_1_En_7_Chapter_TeX_Equ6.png)。
等式左边的值是一个实数。因此，右边也是一个实数，并且必须等于其复共轭
![$$ 2\,\overline{\left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ay}}\right\rangle }+2\,\overline{\left\langle {\boldsymbol{y}}\bigm |{\boldsymbol{Ax}}\right\rangle } \ =\ 2\left\langle {\boldsymbol{Ay}}\bigm |{\boldsymbol{x}}\right\rangle +2\left\langle {\boldsymbol{Ax}}\bigm |{\boldsymbol{y}}\right\rangle \ =\ 2\left\langle {\boldsymbol{y}}\bigm |{\boldsymbol{A}^*\boldsymbol{x}}\right\rangle +2\left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{A}^*\boldsymbol{y}}\right\rangle \!. $$](img/524968_1_En_7_Chapter_TeX_Equ7.png)。
因此，我们有
![$$ \left\langle {\boldsymbol{x}}\bigm |{\left( \boldsymbol{A}-\boldsymbol{A}^*\right) \boldsymbol{y}}\right\rangle +\left\langle {\boldsymbol{y}}\bigm |{\left( \boldsymbol{A}-\boldsymbol{A}^*\right) \boldsymbol{x}}\right\rangle \ =\ 0\. $$](img/524968_1_En_7_Chapter_TeX_Equ8.png)。
将 ![$$\boldsymbol{y}$$](img/524968_1_En_7_Chapter_TeX_IEq64.png) 替换为 ![$$i\boldsymbol{y}$$](img/524968_1_En_7_Chapter_TeX_IEq65.png)，我们有
![$$ i\left\langle {\boldsymbol{x}}\bigm |{\left( \boldsymbol{A}-\boldsymbol{A}^*\right) \boldsymbol{y}}\right\rangle -i\left\langle {\boldsymbol{y}}\bigm |{\left( \boldsymbol{A}-\boldsymbol{A}^*\right) \boldsymbol{x}}\right\rangle \ =\ 0\. $$](img/524968_1_En_7_Chapter_TeX_Equ9.png)。
将此式乘以 *i* 并从前面的方程中减去结果，我们得到
![$$ 2\left\langle {\boldsymbol{x}}\bigm |{\left( \boldsymbol{A}-\boldsymbol{A}^*\right) \boldsymbol{y}}\right\rangle \ =\ 0\. $$](img/524968_1_En_7_Chapter_TeX_Equ10.png)。
由于 ![$$\boldsymbol{x},\boldsymbol{y}\in \mathbb {C}^n$$](img/524968_1_En_7_Chapter_TeX_IEq66.png) 是任意的，我们得到 ![$$\boldsymbol{A}=\boldsymbol{A}^*$$](img/524968_1_En_7_Chapter_TeX_IEq67.png)。
请注意，矩阵的半正定性或正定性可能取决于 ![$$\mathbb {K}$$](img/524968_1_En_7_Chapter_TeX_IEq68.png) 是 ![$$\mathbb {R}$$](img/524968_1_En_7_Chapter_TeX_IEq69.png) 还是 ![$$\mathbb {C}$$](img/524968_1_En_7_Chapter_TeX_IEq70.png)。例如，矩阵 ![$$\left[ \begin{array}{rr} 1&amp;{}-1\\ 1&amp;{}1\\ \end{array}\right] $$](images/524968_1_En_7_Chapter/524968_1_En_7_Chapter_TeX_IEq71.png) 在 ![$$\mathbb {R}$$](img/524968_1_En_7_Chapter_TeX_IEq72.png) 上是正定的，因为
![$$ \left\langle \left[ \begin{array}{cccc} x\\ y\\ \end{array}\right] \Biggm |\left[ \begin{array}{cccc} 1&amp;{}-1\\ 1&amp;{}\phantom {-}1\\ \end{array}\right] \left[ \begin{array}{cccc} x\\ y\\ \end{array}\right] \right\rangle \ =\ \left\langle \left[ \begin{array}{cccc} x\\ y\\ \end{array}\right] \Biggm |\left[ \begin{array}{cccc} x-y\\ x+y\\ \end{array}\right] \right\rangle \ =\ x²+y²\. $$](images/524968_1_En_7_Chapter/524968_1_En_7_Chapter_TeX_Equ11.png)。
但是，它在 ![$$\mathbb {C}$$](img/524968_1_En_7_Chapter_TeX_IEq73.png) 上并非如此，因为它不是厄米矩阵（对称矩阵）。事实上，我们看到^(⁹¹)
![$$ \left\langle \left[ \begin{array}{c} 1\\ i\\ \end{array}\right] \Biggm |\left[ \begin{array}{rr} 1&amp;{}-1\\ 1&amp;{}1\\ \end{array}\right] \left[ \begin{array}{c} 1\\ i\\ \end{array}\right] \right\rangle \ =\ \left\langle \left[ \begin{array}{c} 1\\ i\\ \end{array}\right] \Biggm |\left[ \begin{array}{r} 1-i\\ 1+i\\ \end{array}\right] \right\rangle \ =\ \left( 1-i\right) -i\left( 1+i\right) \ =\ 2-2i. $$](images/524968_1_En_7_Chapter/524968_1_En_7_Chapter_TeX_Equ12.png)。
特别地，在 ![$$\mathbb {R}$$](img/524968_1_En_7_Chapter_TeX_IEq75.png) 上的正定矩阵不一定是厄米矩阵。

### 练习 7.3

设 ![$$a,b,c \in \mathbb {R}$$](img/524968_1_En_7_Chapter_TeX_IEq76.png) 并考虑对称矩阵 ![$$\boldsymbol{A} = \left[ \begin{array}{cc} a &amp;{} c\\ c &amp;{} b\\ \end{array}\right] $$](images/524968_1_En_7_Chapter/524968_1_En_7_Chapter_TeX_IEq77.png)。证明 ![$$\boldsymbol{A}$$](img/524968_1_En_7_Chapter_TeX_IEq78.png) 在 ![$$\mathbb {R}$$](img/524968_1_En_7_Chapter_TeX_IEq79.png) 上是正定的当且仅当 ![$$a &gt; 0, b &gt; 0$$](img/524968_1_En_7_Chapter_TeX_IEq80.png) 且 ![$$ab &gt; c²$$](img/524968_1_En_7_Chapter_TeX_IEq81.png)。



设 *W* 是 $\mathbb {K}^n$ 的一个子空间，则到 *W* 上的正交投影 $\textbf{proj}_W$ 是从 *V* 到 *V* 的一个线性映射（练习 6.​8），其关于 $\mathbb {K}^n$ 标准基的表示矩阵记为 $\boldsymbol{P}$。设 $A' = \left\{ \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_k\right\}$ 是 *W* 的一个标准正交基，$A = \left\{ \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n\right\}$ 是 $\mathbb {K}^n$ 的一个包含 $A'$ 的标准正交基（$k \leqq n$），则我们有

$$
\boldsymbol{Pa}_i\ =\ \textbf{proj}_W\left( \boldsymbol{a}_i\right) \ =\ \left\{ \begin{array}{ll} \boldsymbol{a}_i&{}\text {若 }i=1,2,\dots ,k\\ \boldsymbol{0}&{}\text {若 }i=k+1,\dots ,n.\\ \end{array} \right.
$$

因此，在此基 *A* 下，$\textbf{proj}_W$ 的表示矩阵为 $\boldsymbol{D} = \textbf{diag}(\,\overbrace{1, \dots ,1}^{k},0, \dots , 0)$，即 $\boldsymbol{A}^{-1}\boldsymbol{PA} = \boldsymbol{D}$，其中矩阵 $\boldsymbol{A} = \big [\ \boldsymbol{a}_1\ \boldsymbol{a}_2\ \dots \ \boldsymbol{a}_n\ \big ]$ 由 *A* 中的列向量构成。因为 *A* 是标准正交的，所以 $\boldsymbol{A}$ 是一个酉矩阵，因此 $\boldsymbol{P} = \boldsymbol{ADA}^*$。^(⁹²) 于是，由于

$$
\boldsymbol{P}^*\ =\ \left( \boldsymbol{ADA}^*\right) ^*\ =\ \boldsymbol{AD}^*\boldsymbol{A}^*\ =\ \boldsymbol{P},
$$

$\boldsymbol{P}$ 是埃尔米特矩阵。此外，我们有

$$
\boldsymbol{P}²\ =\ \boldsymbol{ADA}^*\boldsymbol{ADA}^*\ =\ \boldsymbol{AD}²\boldsymbol{A}^*\ =\ \boldsymbol{ADA}^*\ =\ \boldsymbol{P}.
$$

反之，方程 $\boldsymbol{P}=\boldsymbol{P}^*=\boldsymbol{P}²$ 刻画了 $\boldsymbol{P}$ 是一个正交投影的表示矩阵。设 $\boldsymbol{P}$ 是一个满足此性质的方阵，并令 $W=\textrm{range}\left( \boldsymbol{P}\right)$。对于 $\boldsymbol{w} \in W$，取 $\boldsymbol{w}' \in \mathbb {K}^n$ 使得 $\boldsymbol{P}\boldsymbol{w}' = \boldsymbol{w}$。那么，我们有 $\boldsymbol{Pw} = \boldsymbol{P²w}' = \boldsymbol{P}\boldsymbol{w}' = \boldsymbol{w}$。现在，对于 $\boldsymbol{x}, \boldsymbol{y} \in \mathbb {K}^n$，令 $\boldsymbol{w} = \textbf{proj}_W(\boldsymbol{x})$，我们有

$$
\begin{aligned} \left\langle {\boldsymbol{Px}-\boldsymbol{w}}\bigm |{\boldsymbol{y}}\right\rangle = & {} \left\langle {\boldsymbol{Px}}\bigm |{\boldsymbol{y}}\right\rangle -\left\langle {\boldsymbol{w}}\bigm |{\boldsymbol{y}}\right\rangle \\ = & {} \left\langle {\boldsymbol{Px}}\bigm |{\boldsymbol{y}}\right\rangle -\left\langle {\boldsymbol{Pw}}\bigm |{\boldsymbol{y}}\right\rangle \qquad \text {(}\because \, \boldsymbol{Pw} = \boldsymbol{w}\text {)}\\ = & {} \left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Py}}\right\rangle -\left\langle {\boldsymbol{w}}\bigm |{\boldsymbol{Py}}\right\rangle \qquad \text {(}\because \,\boldsymbol{P}^*=\boldsymbol{P}\text {)}\\ = & {} \left\langle {\boldsymbol{x}-\textbf{proj}_W\left( \boldsymbol{x}\right) }\bigm |{\boldsymbol{Py}}\right\rangle \\ = & {} 0.\quad \text {(}\because \, \boldsymbol{Py}\in W\text { 且 }(\boldsymbol{x}- \textbf{proj}_W(\boldsymbol{x}))\,\bot \,W\text {)} \end{aligned}
$$

由于 $\boldsymbol{y}$ 是任意的，我们有 $\boldsymbol{Px} = \boldsymbol{w} = \textbf{proj}_W\left( \boldsymbol{x}\right)$，即 $\boldsymbol{P}$ 是 $\textbf{proj}_W$ 的表示矩阵。因此，我们也将满足 $\boldsymbol{P}=\boldsymbol{P}^*=\boldsymbol{P}²$ 的矩阵 $\boldsymbol{P}$ 称为一个*正交投影*。

### 练习 7.4

设 $\boldsymbol{P}$ 是 $\mathbb {K}^n$ 中的一个正交投影，且 $\boldsymbol{x}\, (\ne \boldsymbol{0}) \in \mathbb {K}^n$。证明满足 $\boldsymbol{Px}=a\boldsymbol{x}$ 的标量 $a \in \mathbb {K}$ 只能是 0 或 1。

## 7.2 特征值



对于一个 $n$ 阶方阵 $\boldsymbol{A}$，如果存在 $\lambda \in \mathbb {K}$ 和非零向量 $\boldsymbol{x} \in \mathbb {K}^n$，使得 $\boldsymbol{Ax}\ =\ \lambda \boldsymbol{x}$ 成立，那么我们称 $\lambda$ 为 $\boldsymbol{A}$ 的一个*特征值*，而 $\boldsymbol{x}$ 称为与特征值 $\lambda$ 对应的*特征向量*。条件 $\boldsymbol{x}\not =\boldsymbol{0}$ 至关重要，因为对于任意 $\lambda$，$\boldsymbol{A0}\ =\ \lambda \boldsymbol{0}$ 总是成立的。另一方面，特征值可以是 0。例如，矩阵 $\left[ \begin{array}{cc} 1&{}0\\ 0&{}0\\ \end{array}\right]$ 有两个特征值 1 和 0，其中 $\left( 1,0\right)$ 和 $\left( 0,1\right)$ 分别是与特征值 1 和 0 对应的特征向量。由于 $\boldsymbol{Ax}\ =\ \lambda \boldsymbol{x}$ 意味着对于 $a\in \mathbb {K}$，有 $\boldsymbol{A}a\boldsymbol{x}\ =\ \lambda a\boldsymbol{x}$，因此特征向量允许进行任意非零标量乘法。



表达式 `Ax = λx` 被转换为 `(A - λI)x = 0`。因此，它可以表示为
```
[ a11-λ  a12   ...  a1n ] [ x1 ]   [ 0 ]
[ a21  a22-λ  ...  a2n ] [ x2 ] = [ 0 ]
[ ...    ...   ...  ... ] [ ... ]   [ ... ]
[ an1   an2   ... ann-λ] [ xn ]   [ 0 ]
```
其中
```
A = [ a11  a12  ...  a1n ]
    [ a21  a22  ...  a2n ]
    [ ...  ...  ...  ... ]
    [ an1  an2  ...  ann ]
```
以及
```
x = [ x1 ]
    [ x2 ]
    [ ... ]
    [ xn ]
```
值 `λ` 是 `A` 的一个特征值，当且仅当这个线性方程组有非零解。这等价于 `A - λI` 不是正则矩阵，即 `det(A - λI) = 0`。因此，`λ` 是 `A` 的一个特征值，当且仅当它满足
```
| a11-λ  a12   ...  a1n |
| a21  a22-λ  ...  a2n |
| ...    ...   ...  ... |
| an1   an2   ... ann-λ| = 0.
```
左边是一个关于 `λ` 的 *n* 次多项式，称为 *特征多项式* 或 *特征多项式*，我们称这个方程为 `A` 的 *特征方程* 或 *特征方程*。

**定理 7.1（代数基本定理）**
一个关于 `λ` 的复系数 *n* 次多项式方程
```
c_n λ^n + c_{n-1} λ^{n-1} + ... + c_1 λ + c_0 = 0 (c_n ≠ 0)
```
在 `ℂ` 中恰好有 *n* 个根 `α_1, α_2, ..., α_n`（包括重根），并且它可以分解为
```
c_n (λ - α_1)(λ - α_2)...(λ - α_n) = 0.
```

**证明**
令 `f(x) = c_n x^n + c_{n-1} x^{n-1} + ... + c_1 x + c_0`，并假设 `n ≥ 1`。我们将证明 `f(x) = 0` 在 `ℂ` 中有解。由于 `|f(x)| ≥ 0`，`|f(x)|` 在某个 `a ∈ ℂ` 处的 `x = a` 取得最小值。为了引出矛盾，假设 `|f(a)| > 0`。我们有
```
f(x + a) = c_n (x + a)^n + ... + c_1 (x + a) + c_0
         = (一个关于 x 的、次数不低于 1 的多项式) + f(a).
```
因此，令 `g(x) = f(x + a) / f(a)`，我们有
```
g(x) = c'_n x^n + ... + c'_1 x + 1
```
其中 `c'_n, ..., c'_1 ∈ ℂ (c'_n ≠ 0)`，且 `|g(x)|` 在 `x = 0` 处取得最小值 1。

令 *m* 为使得 `c'_m ≠ 0` 的最小数，并令 `α = ᵐ√(-c'_m)` 为 `-c'_m` 的 *m* 次方根。令 `h(x) = g(x / α)`，则我们有
```
h(x) = c''_n x^n + ... + c''_{m+1} x^{m+1} - x^m + 1
```
其中 `c''_n, ..., c''_{m+1} ∈ ℂ`，且 `|h(x)|` 在 `x = 0` 处取得最小值 1。

令 *x* 为一个实数，则我们有
```
|h(x)|² = \overline{h(x)} h(x) = x^{m+1} p(x) - 2x^m + 1,
```
其中 `p(x)` 是一个关于 *x* 的实系数多项式。由于当 `x → 0` 时 `x p(x) → 0`，我们可以实现对于足够小的 `x > 0`，有 `x p(x) < 2`。因此，我们得到
```
|h(x)|² = x^m (x p(x) - 2) + 1 < 1,
```
这与 `|h(x)|` 的最小值为 1 相矛盾。`■`



此定理仅保证解的存在性，但并未提供任何求解方法。另有一个重要定理指出，五次（及更高次）多项式方程的解不存在公式^(⁹⁶)。^(⁹⁷)这意味着不存在通过有限步普通代数运算求解的一般程序。另一方面，线性方程组可以通过高斯消元法，经由有限步的加法、乘法和除法求解。此外，如第 5 章末所述，我们有克拉默公式用于求解。

特征值可通过求解特征方程（一个多项式方程）来找到，因此代数基本定理保证了特征值的存在性。一旦找到特征值，就可以通过求解线性方程组来获得与该特征值相关的特征向量。在处理矩阵特征值问题时，我们通常在复线性空间中考虑，即`$$\mathbb {K} = \mathbb {C}$$`，因为即使是实矩阵也可能有虚特征值。

### 练习 7.5

证明矩阵`$$\boldsymbol{A}$$`是正则的，当且仅当`$$\boldsymbol{A}$$`没有零特征值。

现在，让我们考虑一个 2 阶方阵`$$\boldsymbol{A}$$`。如果秩`$$\boldsymbol{A}=0$$`，那么`$$\boldsymbol{A}$$`是零矩阵，其特征值仅为 0。在这种情况下，任何非零向量`$$\boldsymbol{x}$$`都是与特征值 0 相关的特征向量。如果秩`$$\boldsymbol{A}=1$$`，那么`$$\textrm{kernel}\left( \boldsymbol{A}\right)$$`中的任何非零向量都是与特征值 0 相关的特征向量，并且由于`$$\textrm{range}\left( \boldsymbol{A}\right)$$`的维数为 1，`$$\textrm{range}\left( \boldsymbol{A}\right)$$`中的任何向量，如果不在核`(\boldsymbol{A})`中，就是与另一个非零特征值相关的特征向量。典型地，到一维子空间的正交投影有两个特征值 0 和 1（练习 7.4），并且与各自特征值相关的特征向量彼此正交。

接下来，假设秩`$$\,\boldsymbol{A} = 2$$`。让我们首先考虑`$$\boldsymbol{A}$$`只有一个特征值`$$a \ne 0$$`的情况。在这种情况下，特征方程的形式为`$$\left( \lambda -a\right) ²=0$$`。具有以下形式之一的矩阵`$$\boldsymbol{A}$$`属于这种情况：
`$$ (1)\ \left[ \begin{array}{cc}\,a\,&{}0\\ 0&{}\,a\,\\ \end{array}\right] \qquad \qquad \quad (2)\ \left[ \begin{array}{cc}\,a\,&{}b\\ 0&{}\,a\,\\ \end{array}\right] \ \text {或}\ \left[ \begin{array}{cc}\,a\,&{}0\\ b&{}\,a\,\\ \end{array}\right] \ (b \not = 0). $$`
在任一情况下，*a*是`$$\boldsymbol{A}$$`的唯一特征值。在情况(1)中，任何非零向量都可以是特征向量。在情况(2)中，令`$$\boldsymbol{x}=\left[ \begin{array}{c} x\\ y\\ \end{array}\right]$$`，则`$$\boldsymbol{A}\boldsymbol{x}=a\boldsymbol{x}$$`展开为
`$$ \left\{ \begin{array}{ccc} ax+by&{}=&{}ax\\ 0x+ay&{}=&{}ay\\ \end{array}\right. \qquad \text {或}\qquad \left\{ \begin{array}{ccc} ax+0y&{}=&{}ax\\ bx+ay&{}=&{}ay,\\ \end{array}\right. $$`
我们看到，对于(2)中左侧和右侧的矩阵，`$$\left( 1,0\right)$$`和`$$\left( 0,1\right)$$`分别是唯一的特征向量（在标量乘法意义下）。如果有两个不同的非零特征值，相应的特征向量必须线性无关，因此矩阵的秩必须为 2。当`$$\boldsymbol{A}$$`是实矩阵时，有两种情况：它有两个实特征值，或者有一对共轭的复特征值。以下程序随机生成一个实矩阵，然后找到其特征值和特征向量。

**程序**：`prob1.py`

**第 4 行**：`N`是为要生成的矩阵元素选择的值列表。

**第 7-14 行**：根据特征值是两个不同的实数还是虚数，在参数中设置布尔值`True`或`False`。重复该过程直到满足给定条件。第 9 行随机生成一个元素来自`N`的方阵`A`。第 10 行使用计算`A`特征值的方法，返回一个字典，其键是特征值，值是其重数。^(⁹⁸)第 11 行检查有两个非零特征值，第 12 行检查特征值满足`f`参数指示的条件。程序打印特征值字典，最后返回矩阵。

### 练习 7.6

在不借助计算机的情况下，计算由上述程序生成的矩阵的特征值和特征向量。接下来，在计算机的帮助下解决同一问题。

对于 3 阶方阵，计算可能更复杂，因此让我们在计算机的帮助下逐步进行。令`$$\boldsymbol{A}=\left[ \begin{array}{cccc} \,3\,&{}\,-4\,&{}\,2\,\\ 2&{}-3&{}2\\ 3&{}-6&{}4\\ \end{array}\right]$$`。

我们也可以在句子中使用`var`。符号`eye(3)`表示单位矩阵`$$\boldsymbol{I} = \boldsymbol{I}_3$$`，而`f`代表`$$\textrm{det}\left( \boldsymbol{A}-\lambda \boldsymbol{I}\right)$$`。

函数`factor`给出`f`的因式分解，表明`$$\lambda =1, 2$$`是特征值。



接下来，让我们计算与各自特征值 $\lambda$ 相关的特征向量，即求解 $(\boldsymbol{A}-\lambda \boldsymbol{I}) \boldsymbol{v}=\boldsymbol{0}$ 的非零解。令 $\boldsymbol{v}=(x, y, z)$，$\boldsymbol{w}(\lambda) = (\boldsymbol{A}-\lambda \boldsymbol{I}) \boldsymbol{v}$。我们使用 SymPy 中的 `Lambda` 函数，它创建一个以符号为变量的 lambda 表达式。

求解 $\boldsymbol{w}(1)=(\boldsymbol{A}-1\cdot \boldsymbol{I}) \boldsymbol{v}=\boldsymbol{0}$ 中的 $x$, $y$, $z$，并将所得结果代入 $\boldsymbol{v}$。

平面 $x=2y-z$ 上的任何非零向量都是与特征值 1 相关的特征向量。由此，我们可以通过令 $z=0, y=1$ 得到两个线性无关的特征向量 $(2,1,0)$，以及通过令 $z=1, y=0$ 得到 $(-1,0,1)$。

对于特征值 $\lambda =2$，如下所示得到 $x = y = \dfrac{2z}{3}$。例如，令 $z=3$，我们得到一个特征向量 $(2,2,3)$。

SymPy 提供了一种直接计算特征值的方法。

解以字典形式给出，其键是特征值，值是其重数。

SymPy 中还有一种同时计算特征值和特征向量的方法。

结果返回了两个元组的列表 $\bigl (1,\ 2,\ \bigl [(2,1,0) \!,\ (-1,0,1) \bigr ]\bigr )\ \text {and}\ \bigl (2,\ 1,\ (2/3,2/3,1) \bigr )$。每个元组依次是特征值、重数和特征向量的列表。

$\boldsymbol{A}$ 的一个特征值的*重数*是指它在 $\boldsymbol{A}$ 的特征多项式的完全因式分解中出现的次数。如果特征值互不相同，则与各自特征值相关的特征向量是线性无关的（见下一节）。如果一个特征值 $\lambda$ 有多个线性无关的特征向量，那么由这些特征向量张成的子空间中的任何非零向量也是一个特征向量。我们称这个子空间 $W$ 为 $\boldsymbol{A}$ 与 $\lambda$ 相关的*特征子空间*：
$$ W\ {\mathop {=}\limits ^\textrm{def}}\ \left\{ \boldsymbol{x} \in \mathbb {K}^n\bigm |\boldsymbol{Ax} = \lambda \boldsymbol{x}\right\} \!. $$
特征子空间的维数不一定与特征向量的重数一致。更多细节将在下一章关于 Jordan 标准形的部分讨论。

NumPy 的 `linalg` 模块有两个函数 `eig` 和 `eigh` 用于计算特征值和特征向量。前者可用于任何矩阵，而后者用于 Hermitian 矩阵。这里，让我们使用 `eig`。

特征向量是归一化的。

对于一个具有重数大于 1 的特征值的矩阵，让我们比较在 SymPy 和 NumPy 中求解特征值问题得到的结果。

**程序：** `eig1.py`

**第 3 行**：$\boldsymbol{A}=\left[ \begin{array}{cccc}\,1\,&{}\,1\,\\ 0&{}1\\ \end{array}\right]$ 是待研究的矩阵。

**第 4 行**：`a` 是 SymPy 的 `Matrix` 类的 `eigenvects` 方法的结果。

**程序：** `eig2.py`

**第 4 行**：`b` 是 NumPy 的 `linalg` 模块中 `eig` 函数的结果。

矩阵 $\boldsymbol{A}$ 具有唯一的特征值 1，其重数为 2，并且在标量乘法下具有唯一的相关特征向量 $(1,0)$。SymPy 返回了正确的答案。另一方面，NumPy 返回了两个相等的特征值 1 和 1，以及与它们相关的两个特征向量；一个是 $(1,0)$，另一个几乎等于 $(-1,0)$。在使用 NumPy 确定重数时，我们必须小心。

### 练习 7.7

下面的程序随机生成一个 3 阶方阵，其特征多项式可以在 $\mathbb {Z}$ 上分解为线性因子，因此特征值都是整数。在不借助计算机的情况下，计算程序生成的矩阵的特征值和特征向量。

**程序：** `prob2.py`

**第 4 行**：如果 `seed` 的参数被更改，生成的矩阵将会改变。

**第 5 行**：从这个列表中选择矩阵的元素。

**第 10 行**：`charpoly` 是计算特征方程的方法。参数是方程中使用的符号。

**第 11 行**：`factor_list` 返回一个有序对，其第一个分量 `F[0]` 是常数因子，第二个分量 `F[1]` 是非常数不可约因子及其度数的对的列表。

**第 12 行**：由于生成的矩阵是 3 阶的，特征方程是三次的。因此，当不同不可约因子的数量 `len(F[1])` 为 3 时，特征方程有三个不同的整数根。

**第 13 行**：打印因式分解后的特征多项式。

## 7.3 对角化



设 $\lambda_1, \lambda_2, \dots, \lambda_k$ 为 $\boldsymbol{A}$ 的互异特征值，$\boldsymbol{v}_1, \boldsymbol{v}_2, \dots, \boldsymbol{v}_k$ 为对应的特征向量。我们将通过对 $k$ 进行归纳来证明这些向量是线性无关的。当 $k=1$ 时，命题成立，因为 $\boldsymbol{v}_1$ 非零。假设 $k > 1$，并假设 $\{\boldsymbol{v}_1, \boldsymbol{v}_2, \dots, \boldsymbol{v}_{k-1}\}$ 是线性无关的。我们将通过假设 $\{\boldsymbol{v}_1, \boldsymbol{v}_2, \dots, \boldsymbol{v}_k\}$ 是线性相关的来引出矛盾。那么 $\boldsymbol{v}_k$ 是 $\boldsymbol{v}_1, \boldsymbol{v}_2, \dots, \boldsymbol{v}_{k-1}$ 的线性组合，即
$$ \boldsymbol{v}_{k}\ =\ a_1\boldsymbol{v}_1+\cdots +a_{k-1}\boldsymbol{v}_{k-1}\qquad \cdots \quad (*) $$
其中 $a_1, \dots, a_{k-1} \in \mathbb{K}$。在等式两边作用 $\boldsymbol{A}$，我们得到
$$ \lambda _{k}\boldsymbol{v}_{k}\ =\ a_1\lambda _1\boldsymbol{v}_1+\cdots +a_{k-1}\lambda _{k-1}\boldsymbol{v}_{k-1}, $$
并利用 $(*)$ 消去 $\boldsymbol{v}_{k}$，我们得到
$$ a_1\left( \lambda _{k}-\lambda _1\right) \boldsymbol{v}_1+\cdots +a_{k-1}\left( \lambda _k-\lambda _{k-1}\right) \boldsymbol{v}_{k-1}\ =\ \boldsymbol{0}. $$
由于 $\left\{ \boldsymbol{v}_1, \dots, \boldsymbol{v}_{k-1}\right\}$ 是线性无关的，所有系数必须为零。然而，根据假设 $\lambda _{k}$ 不等于 $\lambda _1, \lambda _2, \dots, \lambda _{k-1}$ 中的任何一个，我们有 $a_1=\cdots =a_{k-1}=0$，这通过 $(*)$ 得出 $\boldsymbol{v}_{k}=\boldsymbol{0}$，产生矛盾。因此，$\left\{ \boldsymbol{v}_1, \boldsymbol{v}_2, \dots, \boldsymbol{v}_k\right\}$ 是线性无关的。

如果存在一个可逆矩阵 $\boldsymbol{V}$ 使得 $\boldsymbol{V}^{-1}\boldsymbol{AV}$ 是对角矩阵，则称方阵 $\boldsymbol{A}$ 是*可对角化的*。我们将证明 $\boldsymbol{A}$ 可对角化的充要条件是 $\boldsymbol{A}$ 的特征向量集合构成 $\mathbb{K}^n$ 的一个基。

为了证明必要性，假设存在一个可逆矩阵 $\boldsymbol{V}$ 使得 $\boldsymbol{V}^{-1}\boldsymbol{AV}=\textbf{diag}\left( \lambda _1,\lambda _2,\dots ,\lambda _n\right)$。那么，对于标准基 $\left\{ \boldsymbol{e}_1, \boldsymbol{e}_2, \dots, \boldsymbol{e}_n\right\}$，我们有 $\boldsymbol{V}^{-1}\boldsymbol{AVe}_i=\lambda _i\boldsymbol{e}_i$，其中 $i=1,2,\dots ,n$。在等式两边左乘 $\boldsymbol{V}$，我们得到 $\boldsymbol{AVe}_i=\lambda _i\boldsymbol{Ve}_i$，因此 $\left\{ \boldsymbol{Ve}_1, \boldsymbol{Ve}_2, \dots, \boldsymbol{Ve}_n\right\}$ 是一个由 $\boldsymbol{A}$ 的特征向量组成的基。



为证明充分性，假设 $\{\boldsymbol{v}_1, \boldsymbol{v}_2, \dots, \boldsymbol{v}_n\}$ 是由 $\boldsymbol{A}$ 的特征向量 $\boldsymbol{v}_i$ 构成的基；对于 $i = 1, \dots, n$，有 $\boldsymbol{Av}_i = \lambda_i\boldsymbol{v}_i$。将这些向量排列为列向量，构成矩阵 $\boldsymbol{V} = [\boldsymbol{v}_1\ \boldsymbol{v}_2\ \cdots\ \boldsymbol{v}_n]$。那么，$\boldsymbol{V}$ 是一个正则矩阵，并且对于 $i = 1, \dots, n$，我们有 $\boldsymbol{V}^{-1}\boldsymbol{v}_i = \boldsymbol{e}_i$。因此，我们有
$$ \boldsymbol{V}^{-1}\boldsymbol{AV} = \boldsymbol{V}^{-1}\big[\lambda_1\boldsymbol{v}_1\ \ \lambda_2\boldsymbol{v}_2\ \ \cdots\ \ \lambda_n\boldsymbol{v}_n\big] = \big[\lambda_1\boldsymbol{e}_1\ \ \lambda_2\boldsymbol{e}_2\ \ \cdots\ \ \lambda_n\boldsymbol{e}_n\big]. $$
因此，$\boldsymbol{A}$ 被 $\boldsymbol{V}$ 对角化。

如第 3.4 节所述，$\boldsymbol{V}$ 是一个基变换矩阵。一般地，如果 $\boldsymbol{B} = \boldsymbol{V}^{-1}\boldsymbol{AV}$，其中 $\boldsymbol{V}$ 是正则矩阵，即 $\boldsymbol{A}$ 和 $\boldsymbol{B}$ 相似，那么
$$ |\boldsymbol{B} - \lambda\boldsymbol{I}| = |\boldsymbol{V}^{-1}\boldsymbol{AV} - \lambda\boldsymbol{I}| = |\boldsymbol{V}^{-1}| |\boldsymbol{A} - \lambda\boldsymbol{I}| |\boldsymbol{V}| = |\boldsymbol{A} - \lambda\boldsymbol{I}|, $$
因此 $\boldsymbol{A}$ 和 $\boldsymbol{B}$ 的特征多项式相同。所以，它们的特征值（包括重数）也相同。从这个意义上说，特征值是矩阵的不变量。

当 $\boldsymbol{A}$ 被对角化为 $\textbf{diag}(\lambda_1, \lambda_2, \dots, \lambda_n)$ 时，$\lambda_1, \lambda_2, \dots, \lambda_n$ 就是 $\boldsymbol{A}$ 的特征值，并且相同的特征值出现的次数等于其重数。此外，我们看到特征值的重数等于特征空间的维数。特别地，如果 $\boldsymbol{A}$ 有 *n* 个不同的特征值，那么与各特征值对应的特征向量是线性无关的，并构成一个基。因此，$\boldsymbol{A}$ 是可对角化的。

执行练习 7.7 中使用的 `prob2.py`，我们得到一个具有三个不同特征值的矩阵。
![](img/524968_1_En_7_Figs_HTML.png)
要对角化这个矩阵，我们首先计算其特征向量，然后将它们排列为列向量构成矩阵 `V`。
![](img/524968_1_En_7_Figt_HTML.png)
`A` 可以被 `V` 对角化。
![](img/524968_1_En_7_Figu_HTML.png)

这里对角线上的元素就是 $\boldsymbol{A}$ 的特征值。随着特征向量顺序的改变，特征值的顺序也相应改变。

### 练习 7.8
使用 `prob2.py` 生成另一个矩阵，并用与上述相同的方法将其对角化。

### 练习 7.9
假设矩阵 $\boldsymbol{A}$ 被一个正则矩阵 $\boldsymbol{V}$ 对角化为 $\boldsymbol{V}^{-1}\boldsymbol{AV}=\textbf{diag}(\lambda_1, \lambda_2, \dots, \lambda_n)$。证明以下 (1) 到 (4) 的结果：

1.  (1) $\textrm{rank}(\boldsymbol{A})$ 等于 $\lambda_1, \lambda_2, \dots, \lambda_n$ 中非零元素的个数，
2.  (2) $\textrm{det}(\boldsymbol{A}) = \lambda_1\lambda_2\cdots\lambda_n$，
3.  (3) $\textrm{Tr}(\boldsymbol{A}) = \lambda_1+\lambda_2+ \dots +\lambda_n$，
4.  (4) 如果 $\boldsymbol{A}$ 是正则的，则 $\boldsymbol{A}^{-1}=\boldsymbol{V}\,\textbf{diag}(\lambda_1^{-1}, \lambda_2^{-1}, \dots, \lambda_n^{-1}) \boldsymbol{V}^{-1}$。

如果一个矩阵 $\boldsymbol{A}$ 满足 $\boldsymbol{A}^*\boldsymbol{A}=\boldsymbol{AA}^*$，则称其为 *正规矩阵*。厄米矩阵和酉矩阵是正规矩阵的例子。如果 $\boldsymbol{A}$ 是实矩阵，那么 $\boldsymbol{A}$ 是正规矩阵当且仅当 $\boldsymbol{A}^{\textrm{T}}\boldsymbol{A}=\boldsymbol{AA}^{\textrm{T}}$。实对称矩阵和正交矩阵都是正规矩阵。

当 $\boldsymbol{A}$ 是 2 阶实矩阵时，是否存在其他正规矩阵？令 $\boldsymbol{A}=\left[ \begin{array}{cccc}\,a\,&{}\,b\,\\ c&{}d\\ \end{array}\right]$，让我们求解关于 *a*, *b*, *c* 和 *d* 的方程 $\boldsymbol{A}^{\textrm{T}}\boldsymbol{A}=\boldsymbol{AA}^{\textrm{T}}$。
![](img/524968_1_En_7_Figv_HTML.png)



它告诉我们存在三种情况。第一种情况是`b=c`，这意味着`A`是对称矩阵。第二种情况是`b=-c`且`a=d`，此时`A`的列向量（以及行向量）构成一个正交系，如果进一步它们构成一个标准正交系，那么`A`就是一个正交矩阵。最后一种情况是`b=c=0`，此时`A`是一个对角矩阵。

练习 7.10

请在不使用 SymPy 的情况下验证上述结果。



现在让我们来研究复数域 $\mathbb {K} = \mathbb {C}$ 上正规矩阵 $\boldsymbol{A}$ 的性质。首先，对于任意向量 $\boldsymbol{x}, \boldsymbol{y} \in \mathbb {K}^n$，我们有
$$ \left\langle {\boldsymbol{Ax}}\bigm |{\boldsymbol{Ay}}\right\rangle \ =\ \left\langle {\boldsymbol{A}^*\boldsymbol{A}\boldsymbol{x}}\bigm |{\boldsymbol{y}}\right\rangle \ =\ \left\langle {\boldsymbol{A}\boldsymbol{A}^*\boldsymbol{x}}\bigm |{\boldsymbol{y}}\right\rangle \ =\ \left\langle {\boldsymbol{A}^*\boldsymbol{x}}\bigm |{\boldsymbol{A}^*\boldsymbol{y}}\right\rangle \!. $$
设 $\lambda$ 是 $\boldsymbol{A}$ 的一个特征值，$\boldsymbol{v}$ 是与之对应的特征向量。由于 $\boldsymbol{Av}-\lambda \boldsymbol{v}=\boldsymbol{0}$，我们有
$$ \begin{aligned} 0= & {} \left\| {\boldsymbol{Av}-\lambda \boldsymbol{v}}\right\| ²\ =\ \left\langle {\boldsymbol{Av}-\lambda \boldsymbol{v}}\bigm |{\boldsymbol{Av}-\lambda \boldsymbol{v}}\right\rangle \\ & =&\left\langle {\boldsymbol{Av}}\bigm |{\boldsymbol{Av}}\right\rangle -\left\langle {\boldsymbol{Av}}\bigm |{\lambda \boldsymbol{v}}\right\rangle -\left\langle {\lambda \boldsymbol{v}}\bigm |{\boldsymbol{Av}}\right\rangle +\left\langle {\lambda \boldsymbol{v}}\bigm |{\lambda \boldsymbol{v}}\right\rangle \\ = & {} \left\langle {\boldsymbol{A}^*\boldsymbol{v}}\bigm |{\boldsymbol{A}^*\boldsymbol{v}}\right\rangle -\bigl \langle {\overline{\lambda }\boldsymbol{v}}\bigm |{\boldsymbol{A}^*\boldsymbol{v}}\bigr \rangle -\bigl \langle {\boldsymbol{A}^*\boldsymbol{v}}\bigm |{\overline{\lambda }\boldsymbol{v}}\bigr \rangle +\bigl \langle {\overline{\lambda }\boldsymbol{v}}\bigm |{\overline{\lambda }\boldsymbol{v}}\bigr \rangle \\ = & {} \bigl \langle {\boldsymbol{A}^*\boldsymbol{v}-\overline{\lambda }\boldsymbol{v}}\bigm |{\boldsymbol{A}^*\boldsymbol{v}-\overline{\lambda }\boldsymbol{v}}\bigr \rangle \ =\ \bigl \Vert {\boldsymbol{A}^*\boldsymbol{v}-\overline{\lambda }\boldsymbol{v}}\bigr \Vert ², \end{aligned} $$
因此我们得到 $\boldsymbol{A}^*\boldsymbol{v}-\overline{\lambda }\boldsymbol{v}=\boldsymbol{0}$。由此可得
$$ \begin{aligned} {} & {} \lambda \text { 是 }\boldsymbol{A}\text { 的特征值且 }\boldsymbol{v}\text { 是与之对应的特征向量}\\ &\Rightarrow &\overline{\lambda }\text { 是 }\boldsymbol{A}^*\text { 的特征值且 }\boldsymbol{v}\text { 是与之对应的特征向量。} \end{aligned} $$
设 $\lambda$ 和 $\mu$ 是 $\boldsymbol{A}$ 的两个不同特征值，$\boldsymbol{v}$ 和 $\boldsymbol{w}$ 分别是与之对应的特征向量。那么，由于
$$ \lambda \left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle \ =\ \bigl \langle \overline{\lambda }\boldsymbol{v}\bigm |\boldsymbol{w}\bigr \rangle \ =\ \left\langle {\boldsymbol{A}^*\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle \ =\ \left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{Aw}}\right\rangle \ =\ \left\langle {\boldsymbol{v}}\bigm |{\mu \boldsymbol{w}}\right\rangle \ =\ \mu \left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle $$
且 $\lambda \not =\mu$，我们得到 $\left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle =0$。也就是说，我们看到以下结论：
$$ \boldsymbol{A}\text { 的不同特征值对应的特征向量彼此正交。} $$
设 $\lambda _1,\dots ,\lambda _k$ 是 $\boldsymbol{A}$ 的所有不同特征值，$W_1,\dots , W_k$ 分别是与之对应的特征子空间。我们为每个 $i = 1, \dots k$ 构造 $W_i$ 的一个标准正交基，并将它们全部汇集在一起，那么所得集合就构成了 $\mathbb {K}^n$ 的一个由 $\boldsymbol{A}$ 的特征向量组成的标准正交系。我们声称这构成了 $\mathbb {K}^n$ 的一个基。设 $W$ 是由这个集合张成的子空间，我们将通过反证法证明 $W=\mathbb {K}^n$。假设 $W\not =\mathbb {K}^n$，那么我们有 $W^\bot \not =\left\{ \boldsymbol{0}\right\}$。对于任意 $\boldsymbol{v}\in W^\bot$ 和 $\boldsymbol{w}\in W_i$，我们有
$$ \left\langle {\boldsymbol{w}}\bigm |{\boldsymbol{Av}}\right\rangle \ =\ \left\langle {\boldsymbol{A}^*\boldsymbol{w}}\bigm |{\boldsymbol{v}}\right\rangle \ =\ \bigl \langle {\overline{\lambda }_i\boldsymbol{w}}\bigm |{\boldsymbol{v}}\bigr \rangle \ =\ \lambda _i\left\langle {\boldsymbol{w}}\bigm |{\boldsymbol{v}}\right\rangle \ =\ 0\. $$
因此，对于 $i = 1, \dots , k$，有 $\boldsymbol{Av}\in W_i^\bot$，从而 $\boldsymbol{Av}\in W^\bot$。于是，映射 $\boldsymbol{v}\mapsto \boldsymbol{Av}$ 诱导了一个从 $W^\bot$ 到其自身的线性映射。设 $\left\{ \boldsymbol{v}_1,\dots ,\boldsymbol{v}_l\right\}$ 是 $W^\bot$ 的一个基，并设 $\boldsymbol{B}$ 是基于此基表示该线性映射的矩阵。根据代数基本定理，$\boldsymbol{B}$ 有一个特征值 $\mu$ 和一个特征向量 $\boldsymbol{x} \in W^\bot$，即 $\boldsymbol{Bx} = \mu \boldsymbol{x}$。那么，$\boldsymbol{A}$ 也将 $\boldsymbol{x}$ 映射为 $\mu \boldsymbol{x}$。因此，$\boldsymbol{x}$ 也是 $\boldsymbol{A}$ 的特征值 $\mu$ 对应的特征向量。然而，$\boldsymbol{x} \notin W$，这与 $W$ 的构造方式相矛盾。因此，我们看到以下结论：
$$ \begin{aligned} \mathbb {K}^n\text { 存在一个由 }\boldsymbol{A}\text { 的特征向量组成的标准正交基 }\left\{ \boldsymbol{u}_1, \boldsymbol{u}_2, \dots , \boldsymbol{u}_n\right\}\text {。} \end{aligned} $$
于是，我们有一个酉矩阵 $\boldsymbol{U}{\mathop {=}\limits ^\textrm{def}}\big [\begin{array}{cccc}\boldsymbol{u}_1&\boldsymbol{u}_2&\cdots &\boldsymbol{u}_n\end{array}\big ]$，其列向量由这些向量排列而成，并且 $\boldsymbol{U}^*\boldsymbol{AU}$ 成为一个对角矩阵。反之，如果 $\boldsymbol{A}$ 可以通过酉矩阵 $\boldsymbol{U}$ 对角化为 $\boldsymbol{U}^*\boldsymbol{AU} = \textbf{diag}\left( \lambda _1, \dots , \lambda _n\right)$，那么 $\boldsymbol{A}$ 是正规的。事实上，如果 $\boldsymbol{A}$ 如此对角化，那么 $\boldsymbol{A} = \boldsymbol{UDU}^*$ 且 $\boldsymbol{A}^* = \boldsymbol{U}\overline{\boldsymbol{D}}\boldsymbol{U}^*$，其中 $\boldsymbol{D} = \textbf{diag}\left( \lambda _1, \dots , \lambda _n\right)$ 且 $\overline{\boldsymbol{D}} =\textbf{diag}\left( \overline{\lambda }_1, \dots , \overline{\lambda }_n\right)$，并且我们有
$$ \boldsymbol{A}^*\boldsymbol{A}\ =\ \boldsymbol{U}\overline{\boldsymbol{D}}\boldsymbol{U}^*\boldsymbol{UDU}^*\ =\ \boldsymbol{U}\overline{\boldsymbol{D}}\boldsymbol{D}\boldsymbol{U}^*\ =\ \boldsymbol{U}\boldsymbol{D}\overline{\boldsymbol{D}}\boldsymbol{U}^* \ =\ \boldsymbol{UDU}^*\boldsymbol{U}\overline{\boldsymbol{D}}\boldsymbol{U}^*\ =\ \boldsymbol{AA}^*\!. $$
因此，我们得出以下结论：
$$ \boldsymbol{A}\text { 在 }\mathbb {C}\text { 上可被酉矩阵对角化当且仅当它是正规的。} $$
让我们对正规但非实数也非厄米的矩阵 $\boldsymbol{A}=\left[ \begin{array}{cccc}\,\phantom {-}i\,&{}\,i\,\\ -i&{}i\\ \end{array}\right]$ 进行对角化。首先，我们验证它确实是一个正规矩阵。
![](img/524968_1_En_7_Figw_HTML.png)
接下来，我们计算它的特征值和特征向量。
![](img/524968_1_En_7_Figx_HTML.png)
最后，我们通过归一化每个特征向量来构造基变换矩阵 $\boldsymbol{U}$，并得到对角化结果 $\boldsymbol{U}^*\boldsymbol{AU}$，其中特征值出现在对角线上。
![](img/524968_1_En_7_Figy_HTML.png)
SymPy 的 `Matrix` 类提供了一种通过可逆矩阵对角化正规矩阵的方法。
![](img/524968_1_En_7_Figz_HTML.png)
如第 4 章所定义，如果存在一个可逆矩阵 $\boldsymbol{V}$ 使得 $\boldsymbol{V}^{-1}\boldsymbol{AV}=\boldsymbol{B}$，则矩阵 $\boldsymbol{A}$ 和 $\boldsymbol{B}$ 是相似的。如果 $\boldsymbol{V}$ 可以取为酉矩阵，那么 $\boldsymbol{A}$ 和 $\boldsymbol{B}$ 被称为 *酉等价* 的。我们可以将最后一个结果重新表述为
$$ \begin{aligned} \boldsymbol{A}\text { 酉等价于一个对角矩阵当且仅当它是正规的。} \end{aligned} $$
相似矩阵之间的一个共同性质被称为 *不变量*，例如，行列式的值或秩，以及可逆性或可对角化的性质都是不变量。在酉等价下保持不变的性质被称为 *酉不变量*。

练习 7.11



证明以下性质在 $\mathbb {C}$ 上都是酉不变量：(1) 正规性，(2) 厄米性，(3) 酉性，(4) 正（半）定性，以及 (5) 正交投影性。

设 $\boldsymbol{A}$ 为正规矩阵。假设 $\lambda _1,\lambda _2,\dots ,\lambda _n$ 是 $\boldsymbol{A}$ 的特征值（计入重数），即相同的特征值出现的次数等于其重数。那么，根据习题 7.2、7.3 和 7.11 以及特征值的不变性，我们在 $\mathbb {C}$ 上有以下等价关系：

1.  $\boldsymbol{A}\text { 是厄米矩阵}\ \Leftrightarrow \ \lambda _1,\dots ,\lambda _n\in \mathbb {R}$，
2.  $\boldsymbol{A}\text { 是酉矩阵}\ \Leftrightarrow \ \left| \lambda _1\right| =\cdots =\left| \lambda _n\right| =1$，
3.  $\boldsymbol{A}\text { 是正定矩阵}\ \Leftrightarrow \ \lambda _1,\dots ,\lambda _n>0$，
4.  $\boldsymbol{A}\text { 是半正定矩阵}\ \Leftrightarrow \ \lambda _1,\dots ,\lambda _n\geqq 0$，
5.  $\boldsymbol{A}\text { 是正交投影}\ \Leftrightarrow \ \lambda _1,\dots ,\lambda _n \in \{0, 1\}$。

设 $\boldsymbol{A}$ 是 $\mathbb {K} = \mathbb {C}$ 上的半正定矩阵，或是 $\mathbb {K} = \mathbb {R}$ 上的半正定对称矩阵。那么，$\boldsymbol{A}$ 可被一个酉矩阵 $\boldsymbol{U}$ 对角化，即 $\boldsymbol{U}^*\boldsymbol{AU} = \textbf{diag}\left( \lambda _1, \lambda _2, \dots , \lambda _n\right)$。由于最后一个矩阵也是半正定的，我们看到 $\lambda _1, \dots , \lambda _n \geqq 0$。对于 $k \in \mathbb {N}$，令 $\boldsymbol{B} {\mathop {=}\limits ^\textrm{def}}\boldsymbol{U}\,\textbf{diag}\left( \root k \of {\lambda _1}, \root k \of {\lambda _2}, \dots , \root k \of {\lambda _n}\right) \boldsymbol{U}^*$。那么，$\boldsymbol{B}$ 是 $\mathbb {K}$ 上的半正定矩阵，并且

$$
\boldsymbol{B}^k\ =\ \boldsymbol{U}\Bigl (\textbf{diag}\bigl (\root k \of {\lambda _1}, \root k \of {\lambda _2}, \dots , \root k \of {\lambda _n}\bigl )\Bigr )^k\boldsymbol{U}^*\ =\ \boldsymbol{U}\,\textbf{diag}\left( \lambda _1, \lambda _2, \dots , \lambda _n\right) \boldsymbol{U}^*\ =\ \boldsymbol{A}.
$$

我们称这个 $\boldsymbol{B}$ 为 $\boldsymbol{A}$ 的 *k 次方根*，并记作 $\root k \of {\boldsymbol{A}}$（*平方根* $\root 2 \of {\boldsymbol{A}}$ 简写为 $\sqrt{\boldsymbol{A}}$）。假设 $\boldsymbol{A}$ 满足对所有 $\boldsymbol{x}\in \mathbb {K}^n$ 有 $\left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ax}}\right\rangle =0$。那么，我们有

$$
\bigl \langle {\sqrt{\boldsymbol{A}}\boldsymbol{x}}\bigm |{\sqrt{\boldsymbol{A}}\boldsymbol{x}}\bigr \rangle \ =\ \left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ax}}\right\rangle \ =\ 0.
$$

由此可知，对所有 $\boldsymbol{x}\in \mathbb {K}^n$，有 $\boldsymbol{Ax} = \sqrt{\boldsymbol{A}}\bigl (\sqrt{\boldsymbol{A}}\boldsymbol{x}\bigr ) = \boldsymbol{0}$，因此 $\boldsymbol{A} = \boldsymbol{O}$。所以，零矩阵是 $\mathbb {C}$ 上唯一满足对所有 $\boldsymbol{x}\in \mathbb {K}^n$ 有 $\boldsymbol{x}\, \bot \, \boldsymbol{Ax}$ 的半正定矩阵 $\boldsymbol{A}$（或是 $\mathbb {R}$ 上唯一满足此条件的半正定对称矩阵 $\boldsymbol{A}$）。在 $\mathbb {R}$ 上，对称性的假设是必需的。例如，$\boldsymbol{A}=\left[ \begin{array}{cccc} \,0\,&{}\,-1\,\\ 1&{}\phantom {-}0\\ \end{array}\right]$ 是 $\mathbb {R}$ 上一个非零的半正定矩阵，满足对所有 $\boldsymbol{x}\in \mathbb {R}²$ 有 $\boldsymbol{x}\, \bot \,\boldsymbol{Ax}$。

任何实对称矩阵 $\boldsymbol{A}$ 都可以被一个正交矩阵对角化。这是因为 $\boldsymbol{A}$ 是正规的，并且由于 $\boldsymbol{A}$ 是厄米的，其任何特征值都是实数，并且可以在 $\mathbb {R}^n$ 中找到一个特征向量。对角化 $\boldsymbol{A}$ 的酉矩阵 $\boldsymbol{U}$ 也是实的，因此它是一个正交矩阵。



由于正交矩阵是正规矩阵，因此它是可对角化的，但其特征值不一定为实数。例如，旋转矩阵
$$
\left[ \begin{array}{rr} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{array}\right]
$$
是正交矩阵，但除非 $\theta = n\pi$（其中 $n$ 为整数），否则它在 $\mathbb{R}²$ 中没有特征向量。因此，通常需要（复）酉矩阵来对角化正交矩阵。

让我们对对称矩阵
$$
\boldsymbol{A} = \left[ \begin{array}{cccc} 0 & 1 & 2 \\ 1 & 2 & 0 \\ 2 & 0 & 1 \\ \end{array}\right]
$$
进行对角化。

我们得到三个特征值：3 和 $\pm \sqrt{3}$。我们通过归一化每个特征向量来构造正交矩阵 $\boldsymbol{U}$。

矩阵 $\boldsymbol{A}$ 可以通过 $\boldsymbol{U}$ 进行对角化。

我们使用 `linalg` 模块的 `eig` 函数来计算特征值和特征向量，这可用于通过正则矩阵进行对角化。此外，对于埃尔米特矩阵，存在用于计算标准正交基特征值和特征向量的 `eigh` 函数，这可用于通过酉矩阵进行对角化。

### 练习 7.12

以下程序随机生成一个 2 阶实正规矩阵。使用酉矩阵对由该程序生成的矩阵进行对角化。

**程序**：`prob3.py`

如果 `g` 的参数为 `True`（默认值），则程序生成对称矩阵，否则生成非对称矩阵。

## 7.4 矩阵范数与矩阵函数

在下文中，我们仅考虑 $\mathbb{K}^n$ 中的 $l²$-范数（欧几里得范数）$\left\| {\,\cdot \,}\right\| _2$，并简记为 $\left\| {\,\cdot \,}\right\|$。



设 $\boldsymbol{A}$ 为 $n$ 阶方阵。我们定义 $\boldsymbol{A}$ 的*矩阵范数* $\left\| {\boldsymbol{A}}\right\|$ 为
$$ \left\| {\boldsymbol{A}}\right\| \ {\mathop {=}\limits ^\textrm{def}}\sup _{\left\| {\boldsymbol{x}}\right\| =1} \left\| {\boldsymbol{Ax}}\right\| \!, $$
即当 $\boldsymbol{x}\in \mathbb {K}^n$ 在单位球面^(¹⁰⁰) $\left\| {\boldsymbol{x}}\right\| =1$ 上变动时，$\left\| {\boldsymbol{Ax}}\right\|$ 的上确界^(⁹⁹)。一般地，我们有不等式
$$ \left\| {\boldsymbol{Ax}}\right\| \ \leqq \ \left\| {\boldsymbol{A}}\right\| \left\| {\boldsymbol{x}}\right\| $$
对所有 $\boldsymbol{x}\in \mathbb {K}^n$ 成立。当 $\boldsymbol{x}=\boldsymbol{0}$ 时，这是显然的。当 $\boldsymbol{x}\not =\boldsymbol{0}$ 时，由于 $\left\| {\dfrac{\boldsymbol{x}}{\left\| {\boldsymbol{x}}\right\| }}\right\| =1$，根据 $\left\| {\boldsymbol{A}}\right\|$ 的定义，我们有 $\left\| {\boldsymbol{A}\dfrac{\boldsymbol{x}}{\left\| {\boldsymbol{x}}\right\| }}\right\| \leqq \left\| {\boldsymbol{A}}\right\|$，由此可得上述不等式。

对于实矩阵 $\boldsymbol{A}$，矩阵范数定义中的范围 $\left\| {\boldsymbol{x}}\right\| =1$ 取决于我们是在 $\mathbb {R}^n$ 还是在 $\mathbb {C}^n$ 中考虑它。注意 $\boldsymbol{z}\in \mathbb {C}^n$ 可分解为 $\boldsymbol{z}=\boldsymbol{x}+i\boldsymbol{y}$，其中 $\boldsymbol{x}, \boldsymbol{y}\in \mathbb {R}^n$，且满足 $\left\| {\boldsymbol{z}}\right\| ²=\left\| {\boldsymbol{x}}\right\| ²+\left\| {\boldsymbol{y}}\right\| ²$。因此，我们有 $\boldsymbol{Az}$ 分解为实部和虚部的形式 $\boldsymbol{Az}=\boldsymbol{Ax}+i\boldsymbol{Ay}$。设 $\left\| {\boldsymbol{A}}\right\| _{\mathbb {R}}$ 表示在 $\mathbb {R}^n$ 中定义的 $\boldsymbol{A}$ 的矩阵范数，$\left\| {\boldsymbol{A}}\right\| _{\mathbb {C}}$ 表示在 $\mathbb {C}^n$ 中定义的矩阵范数。不等式 $\left\| {\boldsymbol{A}}\right\| _{\mathbb {R}}\leqq \left\| {\boldsymbol{A}}\right\| _{\mathbb {C}}$ 是显然的。反之亦然，因为
$$\begin{aligned} \left\| {\boldsymbol{A}}\right\| _{\mathbb {C}}²= & {} \displaystyle \max _{\left\| {\boldsymbol{z}}\right\| ²=1}\left\| {\boldsymbol{Az}}\right\| ²\ =\ \max _{\left\| {\boldsymbol{x}}\right\| ²+\left\| {\boldsymbol{y}}\right\| ²=1}\left( \left\| {\boldsymbol{Ax}}\right\| ²+\left\| {\boldsymbol{Ay}}\right\| ²\right) \\ &\leqq &\displaystyle \max _{\left\| {\boldsymbol{x}}\right\| ²+\left\| {\boldsymbol{y}}\right\| ²=1}\left( \left\| {\boldsymbol{A}}\right\| _{\mathbb {R}}²\left\| {\boldsymbol{x}}\right\| ²+\left\| {\boldsymbol{A}}\right\| _{\mathbb {R}}²\left\| {\boldsymbol{y}}\right\| ²\right) \ =\ \left\| {\boldsymbol{A}}\right\| _{\mathbb {R}}²\. \end{aligned}$$
因此，在 $\mathbb {R}^n$ 和 $\mathbb {C}^n$ 上的矩阵范数是相同的。

对于一些 2 阶实方阵 $\boldsymbol{A}$，让我们说明当 $\boldsymbol{x}\in \mathbb {R}²$ 在单位圆 $\left\| {\boldsymbol{x}}\right\| =1$ 上变动时，$\boldsymbol{Ax}$ 在二维坐标平面中的移动情况。我们绘制连接单位圆上若干点 $\boldsymbol{x}$ 及其像点 $\boldsymbol{Ax}$ 的线段，以及当 $\boldsymbol{A}$ 具有实特征值时，表示归一化特征向量乘以相应特征值的箭头。

**程序：** `unitcircle.py`![](img/524968_1_En_7_Figag_HTML.png)
**第 9–13 行**：对于每个 `n = 0,1,2,3`，`A[n]` 表示下面的矩阵 $\boldsymbol{A}_n$：
$$ \boldsymbol{A}_0=\left[ \begin{array}{cccc}\,1\,&{}\,-2\,\\ 2&{}\phantom {-}2\end{array}\right] \!,\ \boldsymbol{A}_1=\left[ \begin{array}{cccc}\,3\,&{}\,1\,\\ 1&{}3\end{array}\right] \!,\ \boldsymbol{A}_2=\left[ \begin{array}{cccc}\,2\,&{}\,1\,\\ 0&{}2\end{array}\right] \!,\ \boldsymbol{A}_3=\left[ \begin{array}{cccc}\,2\,&{}\,1\,\\ 0&{}3\end{array}\right] \!. $$
**第 15–17 行**：`U` 是单位圆上 1000 个点的数组。绘制这些点。

**第 18, 19 行**：`V` 是由 `U` 中的点通过 $\boldsymbol{A}$ 变换得到的点的数组。绘制这些点。

**第 20, 21 行**：用箭头说明 `U` 和 `V` 中点之间的对应关系。为了便于观察，每 20 个箭头显示一次。

**第 24–27 行**：当矩阵具有实特征值时，用箭头说明归一化特征向量乘以特征值。



$n=0,1,2,3$ 时 $\boldsymbol{A}_n$ 的结果如图 7.1 所示。矩阵 $\boldsymbol{A}_0$ 没有实特征值，且 $\boldsymbol{A}_0\boldsymbol{x}$ 在单位圆上不是 $\boldsymbol{x}$ 的实数标量倍数。$\boldsymbol{A}_1$ 是一个对称矩阵，它有两个实特征值，且对应的实特征向量彼此正交。$\boldsymbol{A}_2$ 的特征方程有一个重根，因此它只有一个特征值，其特征空间是一维的。矩阵 $\boldsymbol{A}_3$ 有两个实特征值，但由于该矩阵不是正规矩阵，其对应的特征向量彼此不正交。对于这些矩阵中的每一个，其矩阵范数都等于图中所得椭圆的最长半径。

![图 7.1](img/524968_1_En_7_Fig1_HTML.png)

**图 7.1**

$\boldsymbol{A}_0, \boldsymbol{A}_1, \boldsymbol{A}_2, \boldsymbol{A}_3$（从左到右）对单位圆的变换

假设 $\mathbb {K} = \mathbb {C}$。以下关于矩阵范数的（不）等式 1 到 6 成立：

1.  $\left\| {\boldsymbol{A}}\right\| \geqq 0$，且等式成立当且仅当 $\boldsymbol{A}=\boldsymbol{O}$，
2.  $\left\| {c\boldsymbol{A}}\right\| =\left| c\right| \left\| {\boldsymbol{A}}\right\|$，
3.  $\left\| {\boldsymbol{A}+\boldsymbol{B}}\right\| \leqq \left\| {\boldsymbol{A}}\right\| +\left\| {\boldsymbol{B}}\right\|$，
4.  $\left\| {\boldsymbol{AB}}\right\| \leqq \left\| {\boldsymbol{A}}\right\| \left\| {\boldsymbol{B}}\right\|$，
5.  $\left\| {\boldsymbol{A}^*}\right\| =\left\| {\boldsymbol{A}}\right\|$，
6.  $\left\| {\boldsymbol{A}^*\boldsymbol{A}}\right\| =\left\| {\boldsymbol{A}}\right\| ²$。



1–4 的证明留作读者的练习。这里我们证明 5 和 6。对于所有 $\boldsymbol{x}\in \mathbb {K}^n$，我们有
$$
\left\| {\boldsymbol{Ax}}\right\| ²\ =\ \left\langle {\boldsymbol{Ax}}\bigm |{\boldsymbol{Ax}}\right\rangle \ =\ \left\langle {\boldsymbol{A}^*\boldsymbol{Ax}}\bigm |{\boldsymbol{x}}\right\rangle \ \leqq \ \left\| {\boldsymbol{A}^*\boldsymbol{Ax}}\right\| \left\| {\boldsymbol{x}}\right\| \ \leqq \ \left\| {\boldsymbol{A}^*}\right\| \left\| {\boldsymbol{A}}\right\| \left\| {\boldsymbol{x}}\right\| ²\!.
$$
因此，通过在 $\left\| {\boldsymbol{x}}\right\| =1$ 的范围内变动 $\boldsymbol{x}$，我们得到 $\left\| {\boldsymbol{A}}\right\| ²\leqq \left\| {\boldsymbol{A}^*}\right\| \left\| {\boldsymbol{A}}\right\|$，从而有 $\left\| {\boldsymbol{A}}\right\| \leqq \left\| {\boldsymbol{A}^*}\right\|$。将 $\boldsymbol{A}$ 替换为 $\boldsymbol{A}^*$，我们有 $\left\| {\boldsymbol{A}^*}\right\| \leqq \left\| {\boldsymbol{A}^{**}}\right\| = \left\| {\boldsymbol{A}}\right\|$，因此 5 得证。最后，6 可以通过以下方式证明
$$
\begin{aligned}
\left\| {\boldsymbol{A}}\right\| ²= & {} \displaystyle \Big (\max _{\left\| {\boldsymbol{x}}\right\| =1}\left\| {\boldsymbol{Ax}}\right\| \Big )²\ =\ \max _{\left\| {\boldsymbol{x}}\right\| =1}\left\| {\boldsymbol{Ax}}\right\| ²\ =\ \max _{\left\| {\boldsymbol{x}}\right\| =1}\left\langle {\boldsymbol{Ax}}\bigm |{\boldsymbol{Ax}}\right\rangle \ =\ \max _{\left\| {\boldsymbol{x}}\right\| =1}\left\langle {\boldsymbol{A}^*\boldsymbol{Ax}}\bigm |{\boldsymbol{x}}\right\rangle \\
 &\leqq &\displaystyle \max _{\left\| {\boldsymbol{x}}\right\| =1}\left\| {\boldsymbol{A}^*\boldsymbol{Ax}}\right\| \left\| {\boldsymbol{x}}\right\| \ \leqq \ \left\| {\boldsymbol{A}^*\boldsymbol{A}}\right\| \ \leqq \ \left\| {\boldsymbol{A}^*}\right\| \left\| {\boldsymbol{A}}\right\| \ =\ \left\| {\boldsymbol{A}}\right\| ²\!.
\end{aligned}
$$
设 $\lambda$ 是 $\boldsymbol{A}$ 的一个特征值，$\boldsymbol{x}$ 是相应的归一化特征向量。那么我们有 $\left| \lambda \right| ²=\left\| {\lambda \boldsymbol{x}}\right\| ² =\left\| {\boldsymbol{Ax}}\right\| ²\leqq \left\| {\boldsymbol{A}}\right\| ²$。因此，令 $\rho \left( \boldsymbol{A}\right)$ 表示 $\boldsymbol{A}$ 的特征值的最大绝对值，我们有 $\rho \left( \boldsymbol{A}\right) \leqq \left\| {\boldsymbol{A}}\right\|$。我们称 $\rho \left( \boldsymbol{A}\right)$ 为 $\boldsymbol{A}$ 的*谱半径*。

当 $\boldsymbol{A}$ 是正规矩阵时，$\left\| {\boldsymbol{A}}\right\| =\rho \left( \boldsymbol{A}\right)$ 成立。事实上，由 $\boldsymbol{A}$ 的正规性，我们可以取 $\mathbb {K}^n$ 的一个由 $\boldsymbol{A}$ 的特征向量组成的正交归一基 $\left\{ \boldsymbol{x}_1,\,\boldsymbol{x}_2,\,\dots ,\,\boldsymbol{x}_n\right\}$。设 $\lambda _i$ 是对应于特征向量 $\boldsymbol{x}_i$ ($i=1,2,\dots ,n$) 的特征值。设 $\boldsymbol{x}=a_1\boldsymbol{x}_1+a_2\boldsymbol{x}_2+\cdots +a_n\boldsymbol{x}_n$，其中 $a_1, \dots , a_n \in \mathbb {K}$，是一个范数为 1 的向量，即，
$$
\left| a_1\right| ²+\left| a_2\right| ²+\cdots +\left| a_n\right| ²\ =\ 1.
$$
我们有
$$
\begin{aligned}
\left\| {\boldsymbol{A}}\right\| ²= & {} \displaystyle \max _{\left\| {\boldsymbol{x}}\right\| =1}\left\| {\boldsymbol{Ax}}\right\| ² = \max _{|a_1|²+\cdots +|a_n|²=1} \left\| {{a_1}\lambda _1\boldsymbol{x}_1+a_2\lambda _2\boldsymbol{x}_2+\cdots +a_n\lambda _n\boldsymbol{x}_n}\right\| ² \\
 = & {} \displaystyle \max _{|a_1|²+\cdots +|a_n|²=1}\left( \left| a_1\right| ²\left| \lambda _1\right| ²+\left| a_2\right| ²\left| \lambda _2\right| ²+\cdots +\left| a_n\right| ²\left| \lambda _n\right| ²\right) \!.
\end{aligned}
$$
设 $\lambda _i$ 是一个具有最大绝对值的特征值，那么当 $\boldsymbol{x} = \boldsymbol{x}_i$，即 $a_i = 1$ 且对所有 $j \ne i$ 有 $a_j = 0$ 时，$\left| a_1\right| ²\left| \lambda _1\right| ²+\left| a_2\right| ²\left| \lambda _2\right| ²+\cdots +\left| a_n\right| ²\left| \lambda _n\right| ²$ 达到最大值 $|a_i|²|\lambda _i|² = |\lambda _i|²$。由此可得
$$
\left\| {\boldsymbol{A}}\right\| \ =\ \left| \lambda _i\right| \ =\ \rho \left( \boldsymbol{A}\right) \!.
$$
当 $\boldsymbol{A}$ 是埃尔米特矩阵时，所有特征值都是实数且 $\left\| {\boldsymbol{A}}\right\| = \rho (\boldsymbol{A})$，因此 $\left\| {\boldsymbol{A}}\right\|$ 或 $-\left\| {\boldsymbol{A}}\right\|$ 是 $\boldsymbol{A}$ 的一个特征值，并且对于与之相关的归一化特征向量 $\boldsymbol{x}$，有 $\left\| {\boldsymbol{A}}\right\| =\left\| {\boldsymbol{Ax}}\right\|$。

我们定义 $\boldsymbol{A}$ 的*数值半径* $N\left( \boldsymbol{A}\right)$ 为
$$
N\left( \boldsymbol{A}\right) \ {\mathop {=}\limits ^\textrm{def}}\ \max _{\left\| {\boldsymbol{x}}\right\| =1}\left| \left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ax}}\right\rangle \right| \!.
$$
对于所有 $\boldsymbol{x}\in \mathbb {K}^n$，我们有
$$
\bigl |\left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ax}}\right\rangle \bigr |\ \leqq \ \left\| {\boldsymbol{x}}\right\| \left\| {\boldsymbol{Ax}}\right\| \ \leqq \ \left\| {\boldsymbol{A}}\right\| \left\| {\boldsymbol{x}}\right\| ²\!,
$$
这意味着 $N\left( \boldsymbol{A}\right) \leqq \left\| {\boldsymbol{A}}\right\|$。

如果 $\boldsymbol{A}$ 是埃尔米特矩阵，那么等式 $N\left( \boldsymbol{A}\right) = \left\| {\boldsymbol{A}}\right\|$ 成立。事实上，因为 $\boldsymbol{A}$ 有一个特征值 $\lambda$ 满足 $|\lambda | = \left\| {\boldsymbol{A}}\right\|$，且对应的归一化特征向量为 $\boldsymbol{x}$，我们有
$$
N(\boldsymbol{A})\ \geqq \ \left| \left\langle {\boldsymbol{x}}\bigm |{\boldsymbol{Ax}}\right\rangle \right| \ =\ \left| \left\langle {\boldsymbol{x}}\bigm |{\lambda \boldsymbol{x}}\right\rangle \right| \ =\ \left\| {\boldsymbol{A}}\right\| \!.
$$

以下程序比较了数值半径、谱半径和矩阵范数。

**程序：** `matrixnorm.py`
![](img/524968_1_En_7_Figah_HTML.png)



**第 4–6 行**：列出一个厄米矩阵、一个正规但非厄米矩阵以及一个非正规矩阵。

**第 9–13 行**：列出每个矩阵的数值半径、谱半径和矩阵范数，计算结果保留两位小数。
![](img/524968_1_En_7_Figai_HTML.png)

对于第一个厄米矩阵，这三个值重合。对于第二个正规但非厄米矩阵，只有谱半径和矩阵范数重合。对于最后一个非正规矩阵，这三个值各不相同。

设 `a_{ij}` 为 `\boldsymbol{A}` 的 (*i*, *j*) 元素。矩阵范数与矩阵元素之间满足以下不等式：
$$ \dfrac{1}{n²}\sum _{i=1}^n\sum _{j=1}^n\left| a_{ij}\right| \ \leqq \ \left\| {\boldsymbol{A}}\right\| \ \leqq \ \sum _{i=1}^n\sum _{j=1}^n\left| a_{ij}\right| \!. $$
设 `\left\{ \boldsymbol{e}_1,\boldsymbol{e}_2,\dots ,\boldsymbol{e}_n\right\}` 为 `\mathbb {K}^n` 的标准基。第一个不等式可由下式得出：
$$ \left| a_{ij}\right| \ =\ \left| \left\langle {\boldsymbol{Ae}_i}\bigm |{\boldsymbol{e}_j}\right\rangle \right| \ \leqq \ \left\| {\boldsymbol{Ae}_i}\right\| \left\| {\boldsymbol{e}_j}\right\| \ \leqq \ \left\| {\boldsymbol{A}}\right\| $$
其中 `i, j = 1,2,\dots ,n`。另一方面，对于任意满足 `\left\| {\boldsymbol{x}}\right\| =1` 的 `\boldsymbol{x} =(x_1,x_2,\dots ,x_n)`，我们有
$$ \left\| {\boldsymbol{Ax}}\right\| ² = \sum _{i=1}^n\,\Bigl |\sum _{j=1}^na_{ij}x_j\Bigr |²\leqq \ \biggl (\sum _{i=1}^n\,\Bigl |\sum _{j=1}^na_{ij}x_j\Bigr |\biggr )² \leqq \ \biggl (\sum _{i=1}^n\sum _{j=1}^n\left| a_{ij}\right| \left| x_j\right| \biggr )²\leqq \ \biggl (\sum _{i=1}^m\sum _{j=1}^n\left| a_{ij}\right| \biggr )²\. $$
因此，在 `\left\| {\boldsymbol{x}}\right\| =1` 的范围内取最左侧的上确界，我们得到第二个不等式。

一个矩阵的无穷序列 `\left\{ \boldsymbol{A}_k\right\} _{k=1}^\infty` 被称为*收敛*到矩阵 `\boldsymbol{A}_\infty`，如果
$$ \lim _{k\rightarrow \infty }\left\| {\boldsymbol{A}_\infty -\boldsymbol{A}_k}\right\| \ =\ 0\. $$
这种收敛成立当且仅当逐分量收敛成立，即对于每个 `i, j = 1,\dots ,n`，序列 `\left\{ a_{ij}^{(k)}\right\} _{k=1}^\infty` 在 `\mathbb {K}` 中收敛到 `a_{ij}^{(\infty )}`，其中 `a_{ij}^{(k)}` 和 `a_{ij}^{(\infty )}` 分别是 `\boldsymbol{A}_k` 和 `\boldsymbol{A}_\infty` 的 `\left( i,j\right)` 元素，即
$$ \lim _{k\rightarrow \infty }\left| a_{ij}^{(\infty )}-a_{ij}^{(k)}\right| \ =\ 0 $$
成立。这可以通过上面证明的不等式来展示。(101)

一个序列 `\left\{ \boldsymbol{A}_k\right\} _{k=1}^\infty` 被称为*柯西序列*，如果它满足 `\displaystyle {\lim _{k,k'\rightarrow \infty }\left\| {\boldsymbol{A}_{k'}-\boldsymbol{A}_k}\right\| =0}`。类似于上述情况，成立 `\left\{ \boldsymbol{A}_k\right\} _{k=1}^\infty` 是柯西序列当且仅当对于每个 `i,j=1,2,\dots ,n`，序列 `\left\{ a_{ij}^{(k)}\right\} _{k=1}^\infty` 是 `\mathbb {K}` 中的柯西序列，即 `\displaystyle {\lim _{k,k'\rightarrow \infty }\left| a_{ij}^{(k')}-a_{ij}^{(k)}\right| \ =\ 0}`。那么，由 `\mathbb {K}` 的完备性(102)，对于每个 `i,j=1,2,\dots ,n`，`\left\{ a_{ij}^{(k)}\right\} _{k=1}^{\infty }` 收敛到某个 `a_{ij}^{(\infty )}\in \mathbb {K}`。因此，令 `\boldsymbol{A}_\infty` 为以 `a_{ij}^{(\infty )}` 为其 `\left( i,j\right)` 元素的矩阵，我们看到 `\displaystyle {\lim _{k\rightarrow \infty }\left\| {\boldsymbol{A}_\infty -\boldsymbol{A}_k}\right\| }` `=\ 0`。根据这个性质，我们说所有 *n* 阶方阵的空间也是*完备的*。



对于一个变量为 $x$、系数在 $\mathbb {K}$ 中的多项式 $p\left( x\right) =c_kx^k+c_{k-1}x^{k-1}+\cdots +c_1x+c_0$ 和一个方阵 $\boldsymbol{A}$，关于 $\boldsymbol{A}$ 的*矩阵多项式* $p(\boldsymbol{A})$ 由以下表达式定义
$$ p\left( \boldsymbol{A}\right) \ {\mathop {=}\limits ^\textrm{def}}\ c_k\boldsymbol{A}^k+c_{k-1}\boldsymbol{A}^{k-1}+\cdots +c_1\boldsymbol{A}+c_0\boldsymbol{I} $$
即将 $x$ 替换为 $\boldsymbol{A}$。特别地，对于对角矩阵 $\boldsymbol{\Lambda }=\textbf{diag}\left( \lambda _1,\lambda _2,\dots ,\lambda _n\right)$，我们有
$$ p\left( \boldsymbol{\Lambda }\right) \ =\ \textbf{diag}\,\bigl (p\left( \lambda _1\right) \!,\ p\left( \lambda _2\right) \!,\ \dots ,\ p\left( \lambda _n\right) \bigr ). $$
此外，如果 $\boldsymbol{A}$ 可以通过一个可逆矩阵 $\boldsymbol{V}$ 对角化为 $\boldsymbol{\Lambda }=\boldsymbol{V}^{-1}\boldsymbol{AV}$，那么我们有
$$ p\left( \boldsymbol{A}\right) \ =\ \boldsymbol{V}p\left( \boldsymbol{\Lambda }\right) \boldsymbol{V}^{-1}. $$

假设序列 $\left\{ \boldsymbol{A}_k\right\} _{k=1}^\infty$ 满足 $\displaystyle {\sum _{k=1}^\infty \left\| {\boldsymbol{A}_k}\right\| <\infty }$。在这种情况下，如果 $K<K'$，那么我们有
$$ \left\| {\sum _{k=1}^{K'}\boldsymbol{A}_k-\sum _{k=1}^K\boldsymbol{A}_k}\right\| \ =\ \left\| {\sum _{k=K+1}^{K'}\boldsymbol{A}_k}\right\| \ \leqq \ \sum _{k=K+1}^{K'}\left\| {\boldsymbol{A}_k}\right\| \ \rightarrow \ 0\quad (K,K'\rightarrow \infty ). $$
因此，有限部分和的序列 $\displaystyle {\bigg \{\sum _{k=1}^K\boldsymbol{A}_k\bigg \}_{K=1}^\infty }$ 是一个柯西序列，因此存在极限。我们将此极限记为 $\displaystyle {\sum _{k=1}^\infty \boldsymbol{A}_k}$。

由于对于任意 $k\geqq 0$，有 $\left\| {\boldsymbol{A}^k}\right\| \leqq \left\| {\boldsymbol{A}}\right\| ^k$，我们有
$$ \sum _{k=0}^K\left\| {\dfrac{\boldsymbol{A}^k}{k!}}\right\| \ \leqq \ \sum _{k=0}^{K}\dfrac{\left\| {\boldsymbol{A}}\right\| ^k}{k!}, $$
令 $K \rightarrow \infty$，我们得到
$$ \sum _{k=0}^\infty \left\| {\dfrac{\boldsymbol{A}^k}{k!}}\right\| \ \leqq \ \sum _{k=0}^\infty \dfrac{\left\| {\boldsymbol{A}}\right\| ^k}{k!}\ =\ e^{\left\| {\boldsymbol{A}}\right\| }\ <\ \infty . $$
这里的中间等式是第 1.​2 节给出的指数函数的麦克劳林展开。因此，极限 $\displaystyle {\sum _{k=0}^\infty \dfrac{\boldsymbol{A}^k}{k!}}$ 存在，我们称之为 $\boldsymbol{A}$ 的*矩阵指数*，记作 $e^{\boldsymbol{A}}$ 或 $\exp \left( \boldsymbol{A}\right)$。

我们将证明对于*可交换*（即 $\boldsymbol{AB}=\boldsymbol{BA}$）的同阶方阵 $\boldsymbol{A}$ 和 $\boldsymbol{B}$，以下等式成立
$$ {e^{\displaystyle \boldsymbol{A}+\boldsymbol{B}}\ =\ e^{\displaystyle \boldsymbol{A}}e^{\displaystyle \boldsymbol{B}}} $$

令 $\boldsymbol{A}_K = \displaystyle {\sum _{k=0}^{K}}\dfrac{\boldsymbol{A}^k}{k!}$，$\boldsymbol{B}_K = \displaystyle {\sum _{k=0}^{K}}\dfrac{\boldsymbol{B}^k}{k!}$ 和 $\boldsymbol{C}_K = \displaystyle {\sum _{k=0}^{K}}\dfrac{(\boldsymbol{A}+\boldsymbol{B})^k}{k!}$ 分别为 $e^{\boldsymbol{A}}$，$e^{\boldsymbol{B}}$ 和 $e^{\boldsymbol{A}+\boldsymbol{B}}$ 的有限部分和。我们有
$$ \begin{aligned} \left\| {e^{\boldsymbol{A}}e^{\boldsymbol{B}}-e^{\boldsymbol{A}+\boldsymbol{B}}}\right\| = & {} \left\| {e^{\boldsymbol{A}}e^{\boldsymbol{B}}-\boldsymbol{A}_K\boldsymbol{B}_K+\boldsymbol{A}_K\boldsymbol{B}_K-\boldsymbol{C}_K+\boldsymbol{C}_K-e^{\boldsymbol{A}+\boldsymbol{B}}}\right\| \\ &\leqq &\left\| {e^{\boldsymbol{A}}e^{\boldsymbol{B}}-\boldsymbol{A}_K\boldsymbol{B}_K}\right\| +\left\| {\boldsymbol{A}_K\boldsymbol{B}_K-\boldsymbol{C}_K}\right\| +\left\| {\boldsymbol{C}_K-e^{\boldsymbol{A}+\boldsymbol{B}}}\right\| \!. \end{aligned} $$
当 $K\rightarrow \infty$ 时，最右边的第三项将收敛于 0。同时，第一项也随着 $K\rightarrow \infty$ 收敛于 0，因为
$$ \begin{aligned} \left\| {e^{\boldsymbol{A}}e^{\boldsymbol{B}}-\boldsymbol{A}_K\boldsymbol{B}_K}\right\| &\leqq &\left\| {e^{\boldsymbol{A}}e^{\boldsymbol{B}}-e^{\boldsymbol{A}}\boldsymbol{B}_K}\right\| +\left\| {e^{\boldsymbol{A}}\boldsymbol{B}_K-\boldsymbol{A}_K\boldsymbol{B}_K}\right\| \\ = & {} \left\| {e^{\boldsymbol{A}}\left( e^{\boldsymbol{B}}-\boldsymbol{B}_K\right) }\right\| +\left\| {\left( e^{\boldsymbol{A}}-\boldsymbol{A}_K\right) \boldsymbol{B}_K}\right\| \\ &\leqq &\left\| {e^{\boldsymbol{A}}}\right\| \left\| {e^{\boldsymbol{B}}-\boldsymbol{B}_K}\right\| +\left\| {e^{\boldsymbol{A}}-\boldsymbol{A}_K}\right\| \left\| {\boldsymbol{B}_K}\right\| \!. \end{aligned} $$
根据假设 $\boldsymbol{AB}=\boldsymbol{BA}$，我们有
$$ \sum _{k=0}^K\dfrac{\boldsymbol{A}^k}{k!}\cdot \sum _{m=0}^K\dfrac{\boldsymbol{B}^m}{m!}\ -\ \sum _{k=0}^K\dfrac{\left( \boldsymbol{A}+\boldsymbol{B}\right) ^k}{k!}\ =\ \sum _{(k, m) \in I(K)}\dfrac{\boldsymbol{A}^k\boldsymbol{B}^m}{k!m!}, $$
其中 $I(K) = \left\{ (k,m) \in \mathbb {N}²\bigm | k \leqq K,\, m\leqq K,\, k+m > K \right\}$。因此，我们有
$$ \begin{array}{cl} &{}\displaystyle \left\| {\sum _{k=0}^K\dfrac{\boldsymbol{A}^k}{k!}\cdot \sum _{m=0}^K\dfrac{\boldsymbol{B}^m}{m!}-\sum _{k=0}^K\dfrac{\left( \boldsymbol{A}+\boldsymbol{B}\right) ^k}{k!}}\right\| \ \leqq \ \sum _{(k,m)\in I(K)}\left\| {\dfrac{\boldsymbol{A}^k\boldsymbol{B}^m}{k!m!}}\right\| \\ \leqq &{}\displaystyle \sum _{(k,m)\in I(K)}\dfrac{\left\| {\boldsymbol{A}}\right\| ^k\left\| {\boldsymbol{B}}\right\| ^m}{k!m!}\ =\ \sum _{k=0}^K\dfrac{\left\| {\boldsymbol{A}}\right\| ^k}{k!}\cdot \sum _{m=0}^K\dfrac{\left\| {\boldsymbol{B}}\right\| ^m}{m!}-\sum _{k=0}^K\dfrac{\big (\left\| {\boldsymbol{A}}\right\| +\left\| {\boldsymbol{B}}\right\| \big )^k}{k!}. \end{array} $$
最后一项随着 $K \rightarrow \infty$ 收敛于 0，因为对于普通指数函数，有 $e^{\left\| {\boldsymbol{A}}\right\| }e^{\left\| {\boldsymbol{B}}\right\| }=e^{\left\| {\boldsymbol{A}}\right\| +\left\| {\boldsymbol{B}}\right\| }$ 成立。因此，上面的第二项 $\left\| {\boldsymbol{A}_K\boldsymbol{B}_K-\boldsymbol{C}_K}\right\|$ 也收敛于 0，从而我们有 $\left\| {e^{\boldsymbol{A}+\boldsymbol{B}}-e^{\boldsymbol{A}}e^{\boldsymbol{B}}}\right\| =0$，即 $e^{\boldsymbol{A}+\boldsymbol{B}} = e^{\boldsymbol{A}}e^{\boldsymbol{B}}$。

### 练习 7.13
令 $\boldsymbol{A}$ 和 $\boldsymbol{V}$ 为 $n$ 阶方阵，其中 $\boldsymbol{V}$ 可逆。证明等式
$$ e^{\boldsymbol{V}^{-1}\boldsymbol{AV}}\ =\ \boldsymbol{V}^{-1}e^{\boldsymbol{A}}\boldsymbol{V}. $$
如果 $\boldsymbol{A}$ 可以对角化为 $\boldsymbol{V}^{-1}\boldsymbol{AV}=\textbf{diag}\left( \lambda _1,\lambda _2,\dots ,\lambda _n\right)$，那么根据练习 7.13，我们有
$$ e^{\boldsymbol{A}}\ =\ \exp \left( \boldsymbol{A}\right) \ =\ \boldsymbol{V}\,\textbf{diag}\,\bigl (e^{\lambda _1},e^{\lambda _2},\dots ,e^{\lambda _n}\bigr )\,\boldsymbol{V}^{-1}. $$
这表明，为了计算 $e^{\boldsymbol{A}}$，最好先将 $\boldsymbol{A}$ 对角化。



让我们在 NumPy 中，通过幂级数和对角化两种方法，为给定的厄米矩阵 $\boldsymbol{A}$ 计算 $e^{\boldsymbol{A}}$。

**程序**：`exp_np.py`

**第 4 行**：使用矩阵类而非数组，以便于表达矩阵运算。

**第 5–9 行**：使用幂级数进行计算。无穷级数在第 9 项处截断。如果改变 `n` 的上界，截断误差将会改变。

**第 11–13 行**：通过对角化厄米矩阵进行计算。

**第 15 行**：研究 NumPy 是否支持矩阵指数。

当 $n=9$ 为上界时，会产生约 0.01 的截断误差。在 NumPy 中，`exp(A)` 并不给出矩阵指数，而是给出逐元素的指数。这里补充说明，`e**A` 会导致程序错误。

### 练习 7.14

首先对角化 $\boldsymbol{A}=\left[ \begin{array}{cccc} \,1\,&{}\,2\,\\ 2&{}1\\ \end{array}\right]$，然后计算 $\boldsymbol{A}^n$ 和 $\exp \left( \boldsymbol{A}\right)$ 的通项。

以下是 SymPy 给出的结果。

### 练习 7.15

对于满足 $\left\| {\boldsymbol{A}}\right\| < 1$ 的方阵 $\boldsymbol{A}$，证明 $\boldsymbol{I}-\boldsymbol{A}$ 是可逆的，并且 $\left( \boldsymbol{I}-\boldsymbol{A}\right) ^{-1}\ =\ \sum _{n=0}^\infty \boldsymbol{A}^n$ 成立。（提示：首先证明 $\displaystyle \sum _{n=0}^\infty \boldsymbol{A}^n$ 收敛，然后证明等式 $\displaystyle {\left( \boldsymbol{I}-\boldsymbol{A}\right) \sum _{n=0}^\infty \boldsymbol{A}^n}=\boldsymbol{I}$。）

# 8. Jordan 标准形与谱

我们已经看到，一个矩阵可对角化的充要条件是其一组特征向量构成底层线性空间的基。在本章前半部分，我们将研究 Jordan 标准形和 Jordan 分解，它们将上述事实推广到不一定可对角化的任意矩阵。我们将解释如何在 Python 中计算它们，这对于大型矩阵而言，仅用纸笔计算可能既困难又繁琐。我们还将编写一个程序来生成课堂或考试题目。

在本章后半部分，我们将观察矩阵所有特征值的集合——谱，在复平面上的形状。最终目标是证明 Perron-Frobenius 定理，这是一个关于所有元素均为正的实矩阵谱的重要事实。该证明需要用到矩阵的解析性质，比本书中处理的其他定理的证明要困难得多。Perron-Frobenius 定理有多种应用，下一章将给出一个例子。

## 8.1 直和分解

设 $V$ 是域 $\mathbb {K}$ 上的线性空间，$\boldsymbol{f}:V\rightarrow V$ 是一个线性映射。如果 $\boldsymbol{f}\left( W\right) \subseteq W$，则子空间 $W\subseteq V$ 称为 $\boldsymbol{f}$ 的一个*不变子空间*。那么，将定义域限制在 $W$ 上，我们得到一个线性映射 $\boldsymbol{f}\!\upharpoonright _W: W \rightarrow W$，其定义为对于 $\boldsymbol{x}\in W$，有 $\boldsymbol{f}\!\upharpoonright _W\!\left( \boldsymbol{x}\right) =\boldsymbol{f}\left( \boldsymbol{x}\right)$。



设 $\mathbb{X} = \{X_1, X_2, \dots, X_k\}$ 是 $V$ 的一个线性无关子空间族，并令 $W = X_1 \oplus X_2 \oplus \cdots \oplus X_k$ 为它们的直和。如第 3.5 节所述，任何 $\boldsymbol{x} \in W$ 都可唯一地表示为 $\boldsymbol{x} = \boldsymbol{x}_1 + \boldsymbol{x}_2 + \cdots + \boldsymbol{x}_n$，其中 $\boldsymbol{x}_1 \in X_1, \boldsymbol{x}_2 \in X_2, \dots, \boldsymbol{x}_n \in X_n$。对于给定的 $\boldsymbol{x}$，对于线性映射 $\boldsymbol{f}_i: X_i \rightarrow X_i$ ($i = 1, 2, \dots, k$)，我们定义线性映射 $\boldsymbol{f}_1 \oplus \boldsymbol{f}_2 \oplus \cdots \oplus \boldsymbol{f}_k: W \rightarrow W$ 如下：
$$
\left( \boldsymbol{f}_1 \oplus \boldsymbol{f}_2 \oplus \cdots \oplus \boldsymbol{f}_k \right) \left( \boldsymbol{x} \right) \stackrel{\text{def}}{=} \boldsymbol{f}_1 \left( \boldsymbol{x}_1 \right) + \boldsymbol{f}_2 \left( \boldsymbol{x}_2 \right) + \cdots + \boldsymbol{f}_k \left( \boldsymbol{x}_k \right).
$$
我们称此为*线性映射的直和*。假设每个子空间 $X_i$ 都是有限维的，具有基 $E_i$，并且对于 $i = 1, 2, \dots, k$，线性映射 $\boldsymbol{f}_i$ 在基 $E_i$ 下由矩阵 $\boldsymbol{A}_i$ 表示。那么，$E = E_1 \cup E_2 \cup \cdots \cup E_k$ 是 $W$ 的一个基，并且在此基下，线性映射 $\boldsymbol{f}_1 \oplus \boldsymbol{f}_2 \oplus \cdots \oplus \boldsymbol{f}_k$ 由矩阵
$$
\left[ \begin{array}{c|c|c|c} \boldsymbol{A}_1 & \boldsymbol{O} & \cdots & \boldsymbol{O} \\ \hline \boldsymbol{O} & \boldsymbol{A}_2 & \ddots & \vdots \\ \hline \vdots & \ddots & \ddots & \boldsymbol{O} \\ \hline \boldsymbol{O} & \dots & \boldsymbol{O} & \boldsymbol{A}_k \\ \end{array} \right].
$$
表示。我们称此矩阵为*矩阵的直和*，记作 $\boldsymbol{A}_1 \oplus \boldsymbol{A}_2 \oplus \cdots \oplus \boldsymbol{A}_k$。

设 $\boldsymbol{f}: W \rightarrow W$ 是一个线性映射，使得对于 $i = 1, 2, \dots, k$，每个 $X_i$ 都是 $\boldsymbol{f}$ 的不变子空间。在这种情况下，我们说 $\mathbb{X}$ *分解*了 $\boldsymbol{f}$。那么，我们有
$$
\boldsymbol{f} = \boldsymbol{f}\!\upharpoonright_{X_1} \oplus \boldsymbol{f}\!\upharpoonright_{X_2} \oplus \cdots \oplus \boldsymbol{f}\!\upharpoonright_{X_k},
$$
我们称此为 $\boldsymbol{f}$ 的*直和分解*。

对于线性映射 $\boldsymbol{f}: V \rightarrow V$，我们通过以下方式归纳定义 $\boldsymbol{f}^k: V \rightarrow V$：
$$
\boldsymbol{f}^k \stackrel{\text{def}}{=} \left\{ \begin{array}{ll} \boldsymbol{I} & (k=0) \\ \boldsymbol{f} \circ \boldsymbol{f}^{k-1} & (k=1,2,\dots), \end{array} \right.
$$
其中 $\boldsymbol{I}$ 是 $V$ 上的恒等映射。如果 $V$ 是有限维的，具有基 $E$，并且 $\boldsymbol{A}$ 是 $\boldsymbol{f}$ 在 $E$ 上的表示矩阵，那么 $\boldsymbol{A}^k$ 是 $\boldsymbol{f}^k$ 在 $E$ 上的一个表示矩阵。

我们定义 $V$ 的子空间 $K^{(k)}$ 和 $R^{(k)}$ 如下：
$$
K^{(k)} \stackrel{\text{def}}{=} \textrm{kernel}\,\bigl(\boldsymbol{f}^k\bigr) \quad \text{and} \quad R^{(k)} \stackrel{\text{def}}{=} \textrm{range}\,\bigl(\boldsymbol{f}^k\bigr),
$$
其中 $k = 0, 1, 2, \dots$。我们有如下包含关系：
$$
\begin{array}{cccccccccccccccccc}
\left\{ \boldsymbol{0} \right\} & = & K^{(0)} & \subseteq & K^{(1)} & \subseteq & K^{(2)} & \subseteq & \cdots & \subseteq & K^{(k)} & \subseteq & \cdots, \\
V & = & R^{(0)} & \supseteq & R^{(1)} & \supseteq & R^{(2)} & \supseteq & \cdots & \supseteq & R^{(k)} & \supseteq & \cdots.
\end{array}
$$
令
$$
K \stackrel{\text{def}}{=} \bigcup_{k=0}^\infty K^{(k)} \quad \text{and} \quad R \stackrel{\text{def}}{=} \bigcap_{k=0}^\infty R^{(k)}.
$$

**习题 8.1**

证明 $K$ 和 $R$ 是 $\boldsymbol{f}$ 的不变子空间。



假设 *V* 是一个有限维空间。那么存在 $k_1$ 和 $k_2$ 使得
$$
\begin{array}{ccccccccc}
K^{(k_1)}&=&K^{(k_1+1)}&=&K^{(k_1+2)}&=&\cdots &=&K,\\
R^{(k_2)}&=&R^{(k_2+1)}&=&R^{(k_2+2)}&=&\cdots &=&R.
\end{array}
$$
我们将证明 $V=K\oplus R$。令 $k_0{\mathop {=}\limits ^\textrm{def}}\max \left\{ k_1, k_2\right\}$，则 $K = \textrm{kernel}\,\bigl (\boldsymbol{f}^{k_0}\bigr )$ 且 $R = \textrm{range}\,\bigl (\boldsymbol{f}^{k_0}\bigr )$。那么线性映射 $\boldsymbol{f}\!\upharpoonright _R: R\rightarrow R$ 是满射，并且实际上如第 3.4 节所述，它是双射。因此，$\left( \boldsymbol{f}\!\upharpoonright _R\right) ^{k_0}:R\rightarrow R$ 也是双射。特别地，我们看到 $K\cap R = \textrm{kernel}\,\Bigl (\bigl (\boldsymbol{f}\upharpoonright _R\bigr )^{k_0}\Bigr )=\left\{ \boldsymbol{0}\right\}$，所以 $\{K, R\}$ 是线性无关的。对于任意 $\boldsymbol{u}\in V$，令 $\boldsymbol{v}=\boldsymbol{f}^{k_0}\left( \boldsymbol{u}\right)$。由于 $\boldsymbol{v}\in R$，存在 $\boldsymbol{w}\in R$ 使得 $\boldsymbol{v}=\boldsymbol{f}^{k_0}\left( \boldsymbol{w}\right)$。我们有 $\boldsymbol{u}-\boldsymbol{w}\in \textrm{kernel}\,\bigl (\boldsymbol{f}^{k_0}\bigr )=K$，因为 $\boldsymbol{f}^{k_0}\left( \boldsymbol{u}-\boldsymbol{w}\right) =\boldsymbol{0}$。因此，任何 $\boldsymbol{u}\in V$ 都可以写成 *K* 中的一个向量与 *R* 中的一个向量之和，即 $\boldsymbol{u}=\left( \boldsymbol{u}-\boldsymbol{w}\right) +\boldsymbol{w}$。因此我们有直和分解 $V=K\oplus R$。此外，$\boldsymbol{f}$ 也可以分解为 $\boldsymbol{f}=\boldsymbol{f}\!\upharpoonright _K\oplus \,\boldsymbol{f}\!\upharpoonright _R$，因为 $\left\{ K,\, R\right\}$ 根据习题 8.1 分解了 $\boldsymbol{f}$。

对于 $k < k_1$，假设 $K^{(k-1)}\subsetneqq K^{(k)}$。取一个线性无关集 $\left\{ \boldsymbol{x}_1,\,\dots ,\boldsymbol{x}_i\right\} \subseteq K^{(k)} \setminus K^{(k-1)}$，使得子空间 $\left\langle \boldsymbol{x}_1,\,\dots ,\boldsymbol{x}_i\right\rangle$ 和 $K^{(k-1)}$ 线性无关。我们将证明
$$
\left\{ \boldsymbol{x}_1,\,\dots ,\,\boldsymbol{x}_i,\,\boldsymbol{f}\left( \boldsymbol{x}_1\right) \!,\,\dots ,\,\boldsymbol{f}\left( \boldsymbol{x}_i\right) \!,\,\dots ,\,\boldsymbol{f}^{k-1}\left( \boldsymbol{x}_1\right) \!,\,\dots ,\,\boldsymbol{f}^{k-1}\left( \boldsymbol{x}_i\right) \right\} \ \subseteq \ K^{(k)}
$$
是线性无关的。假设
$$
a_1\boldsymbol{x}_1+\cdots +a_i\boldsymbol{x}_i+b_1\boldsymbol{f}\left( \boldsymbol{x}_1\right) +\cdots +b_i\boldsymbol{f}\left( \boldsymbol{x}_i\right) +c_1\boldsymbol{f}²\left( \boldsymbol{x}_1\right) +\cdots \ = \ 0\quad \qquad \cdots \quad (*)
$$
其中 $a_1, \dots , a_i, b_1, \dots , b_i, c_1, \dots \in \mathbb {K}$。那么，对两边作用 $\boldsymbol{f}^{k-1}$，我们有
$$
\boldsymbol{f}^{k-1}\left( a_1\boldsymbol{x}_1+\cdots +a_i\boldsymbol{x}_i\right) \ =\ \boldsymbol{0}
$$
因为对于 $k' \geqq k$，有 $\boldsymbol{f}^{k'}(\boldsymbol{x}_1) = \dots = \boldsymbol{f}^{k'}(\boldsymbol{x}_i) = 0$，因此 $a_1\boldsymbol{x}_1+\cdots +a_i\boldsymbol{x}_i\in K^{(k-1)}$。由于 $\left\langle \boldsymbol{x}_1,\,\dots ,\boldsymbol{x}_i\right\rangle \cap K^{(k-1)} = \{0\}$，我们有 $a_1\boldsymbol{x}_1+\cdots +a_i\boldsymbol{x}_i=\boldsymbol{0}$，从而 $a_1=\cdots =a_i=0$。接下来，对 ($*$) 的两边作用 $\boldsymbol{f}^{k-2}$，我们有
$$
\boldsymbol{f}^{k-1}\left( b_1\boldsymbol{x}_1+\cdots +b_i\boldsymbol{x}_i\right) \ =\ \boldsymbol{0}
$$
从而以类似方式得到 $b_1=\cdots =b_i=0$。重复此论证，我们得到所需结果。

## 8.2 Jordan 标准形



从本章开始，我们设 $\mathbb {K} = \mathbb {C}$，且 $\boldsymbol{A}$ 是一个 $n$ 阶方阵。我们将 $\boldsymbol{A}$ 视为 $\mathbb {K}^n$ 上的线性映射。假设 $\boldsymbol{A}$ 有 $m$ 个不同的特征值 $\lambda _1,\lambda _2,\dots ,\lambda _m$，其重数分别为 $n_1,n_2,\dots ,n_m$，即 $\boldsymbol{A}$ 的特征方程为
$$ \left( \lambda _1-\lambda \right) ^{n_1}\left( \lambda _2-\lambda \right) ^{n_2}\cdots \left( \lambda _m-\lambda \right) ^{n_m}\ =\ 0, $$
其中 $n_1+n_2+\cdots +n_m=n$。对于 $k=0,1,2,\dots$，令
$$ K_i^{(k)}\ {\mathop {=}\limits ^\textrm{def}}\ \textrm{kernel}\,\bigl (\left( \boldsymbol{A}-\lambda _i\boldsymbol{I}\right) ^k\bigr )\quad \text {and}\quad R_i^{(k)}\ {\mathop {=}\limits ^\textrm{def}}\ \textrm{range}\,\bigl (\left( \boldsymbol{A}-\lambda _i\boldsymbol{I}\right) ^k\bigr )\!, $$
并定义
$$ K_i\ {\mathop {=}\limits ^\textrm{def}}\ \bigcup _{k=0}^\infty K_i^{(k)}\quad \text {and}\quad R_i{\mathop {=}\limits ^\textrm{def}}\bigcap _{k=0}^\infty R_i^{(k)}\!. $$
正如我们在上一节所见，$\left\{ K_i,\,R_i\right\}$ 分解了 $\boldsymbol{A}-\lambda _i\boldsymbol{I}$，因此 $\left\{ K_i,\,R_i\right\}$ 也分解了 $\boldsymbol{A}$。

由于 $K_i$ 包含了 $\lambda _i$ 的所有特征向量，$R_i$ 不包含 $\lambda _i$ 的任何特征向量。此外，$K_i$ 不包含除 $\lambda _i$ 以外其他特征值的任何特征向量。事实上，如果存在一个非零向量 $\boldsymbol{x}\in K_i$ 使得 $\boldsymbol{Ax}=\lambda _j\boldsymbol{x}$ 且 $j\not =i$，那么由于
$$ \left( \boldsymbol{A}-\lambda _i\boldsymbol{I}\right) \boldsymbol{x}\ =\ \lambda _j\boldsymbol{x}-\lambda _i\boldsymbol{x}\ =\ \left( \lambda _j-\lambda _i\right) \boldsymbol{x}, $$
我们有
$$ \left( \boldsymbol{A}-\lambda _i\boldsymbol{I}\right) ^k\boldsymbol{x}\ =\ \left( \lambda _j-\lambda _i\right) ^k\boldsymbol{x}\ \not =\ \boldsymbol{0} $$
对所有 $k=1,2,\dots$ 成立。这意味着 $\boldsymbol{x}\not \in K_i$，这与假设矛盾。

由于 $\left\{ K_1,\,R_1\right\}$ 分解了 $\boldsymbol{A}$，线性映射 $\boldsymbol{A}$ 被分解为直和^(¹⁰³)
$$ \boldsymbol{A}\ =\ \boldsymbol{A}\!\upharpoonright _{K_1}\oplus \,\boldsymbol{A}\!\upharpoonright _{R_1}\!\!. $$
假设 $n' = \textrm{dim}\,K_1$，并令 $\left\{ \boldsymbol{e}_1,\boldsymbol{e}_2,\dots ,\boldsymbol{e}_{n'}\right\}$ 为 $K_1$ 的一组基。令 $\boldsymbol{A}_1$ 表示 $\boldsymbol{A}\upharpoonright _{K_1}$ 在此基下的矩阵表示。同时，令 $\left\{ \boldsymbol{e}_{n'+1},\boldsymbol{e}_{n'+2},\dots ,\boldsymbol{e}_n\right\}$ 为 $R_1$ 的一组基，$\boldsymbol{R}_1$ 为 $\boldsymbol{A}\!\upharpoonright _{R_1}$ 在此基下的矩阵表示。我们定义将这两组基作为列向量排列的可逆矩阵 $\boldsymbol{V}_1$ 为
$$ \boldsymbol{V}_1\ {\mathop {=}\limits ^\textrm{def}}\ \left[ \begin{array}{cccccccc}\boldsymbol{e}_1&\boldsymbol{e}_2&\cdots &\boldsymbol{e}_{n'}&\boldsymbol{e}_{n'+1}&\boldsymbol{e}_{n'+2}&\cdots &\boldsymbol{e}_n\end{array}\right] \!, $$
那么我们可以将 $\boldsymbol{A}$ 的直和分解表示为
$$ {\boldsymbol{V}_1}^{-1}\boldsymbol{AV}_1\ =\ \boldsymbol{A}_1\oplus \boldsymbol{R}_1, $$
这就是矩阵的直和。



此处，$\boldsymbol{A}_1$ 具有唯一特征值 $\lambda_1$，而 $\boldsymbol{R}_1$ 包含所有其他特征值 $\lambda_2,\dots,\lambda_m$。$\boldsymbol{A}$ 的特征多项式是 $\boldsymbol{A}_1$ 和 $\boldsymbol{R}_1$ 特征多项式的乘积，因此 $\boldsymbol{A}_1$ 的特征方程应为 $(\lambda - \lambda_1)^{n_1}=0$，且 $\boldsymbol{A}_1$ 是一个 $n_1$ 阶方阵。于是，$n' = \dim K_1 = n_1$。

通过将 $\boldsymbol{A}$ 替换为 $\boldsymbol{R}_1$ 并进行与上述类似的论证，我们得到直和分解
$$ \boldsymbol{V}_2^{-1}\boldsymbol{R}_1\boldsymbol{V}_2 = \boldsymbol{A}_2\oplus \boldsymbol{R}_2, $$
其中 $\boldsymbol{A}_2$ 是一个特征方程为 $(\lambda - \lambda_2)^{n_2}=0$ 的矩阵，$\boldsymbol{R}_2$ 是一个特征方程为 $(\lambda_3-\lambda)^{n_3}\cdots(\lambda_m-\lambda)^{n_m}=0$ 的矩阵，而 $\boldsymbol{V}_2$ 是一个可逆矩阵。我们通过归纳重复此论证，得到阶数分别为 $n_1, \dots, n_m$ 的方阵 $\boldsymbol{A}_1, \boldsymbol{A}_2, \dots, \boldsymbol{A}_m$。令 $\boldsymbol{V}$ 为将 $K_1,\,K_2\,\dots,\,K_m$ 的基按顺序排列为列向量构成的矩阵，则有
$$ \boldsymbol{V}^{-1}\boldsymbol{AV} = \boldsymbol{A}_1\oplus \boldsymbol{A}_2\oplus \cdots \oplus \boldsymbol{A}_m. $$
令 $k_i$ 为使得 $K_i^{(k)}=K_i$ 成立的最小整数 $k$。由于 $K_i^{(k_i-1)}$ 是 $K_i^{(k_i)}$ 的真子空间，存在 $\boldsymbol{x}\in K_i^{(k_i)}\setminus K_i^{(k_i-1)}$。如前一节末尾所示，
$$ \left\{ \boldsymbol{x},\,\left( \boldsymbol{A}-\lambda_i\boldsymbol{I}\right) \boldsymbol{x},\,\dots,\,\left( \boldsymbol{A}-\lambda_i\boldsymbol{I}\right) ^{k_i-1}\boldsymbol{x}\right\} \subseteq K_i^{(k_i)} $$
是线性无关的。这意味着 $n_i = \dim K_i \geqq k_i$，因此 $K_i = K_i^{(k_i)} = K_i^{(n_i)}$。

我们称 $K_i$ 为 $\boldsymbol{A}$ 对应于特征值 $\lambda_i$ 的*广义特征空间*。我们有
$$ K_i = K_i^{(n_i)} = \operatorname{kernel}\bigl((\boldsymbol{A}-\lambda_i\boldsymbol{I})^{n_i}\bigr). $$
$K_i$ 的子空间 $K_i^{(1)}$ 正是与特征值 $\lambda_i$ 相关联的特征空间。因为对所有 $\boldsymbol{x}\in K_i$ 有 $(\boldsymbol{A}-\lambda_i\boldsymbol{I})^{n_i}\boldsymbol{x}=\boldsymbol{0}$，所以我们有 $(\boldsymbol{A}_i-\lambda_i\boldsymbol{I}_i)^{n_i}=\boldsymbol{O}$，其中 $\boldsymbol{I}_i$ 是 $n_i$ 阶单位矩阵。

以下是我们上述讨论的总结：

1.  $\mathbb{K}^n$ 被分解为 $\boldsymbol{A}$ 的特征值 $\lambda_i$ 对应的广义特征空间 $K_i$ 的直和
    $$ \mathbb{K}^n = K_1\oplus K_2\oplus \cdots \oplus K_m $$
    其中 $K_i$ 的维数等于相应的重数 $n_i$，$i = 1, \dots, m$。



2.  2.族 $\left\{ K_1,K_2,\dots ,K_m\right\}$ 分解 $\boldsymbol{A}$，并且存在一个可逆矩阵 $\boldsymbol{V}$，使得 $\boldsymbol{A}$ 被变换为
$$ \boldsymbol{V}^{-1}\boldsymbol{AV}\ =\ \boldsymbol{A}_1\oplus \boldsymbol{A}_2\oplus \cdots \oplus \boldsymbol{A}_m, $$
其中 $\boldsymbol{A}_i$ 是一个 $n_i$ 阶方阵，具有唯一特征值 $\lambda _i$，并且满足 $\left( \boldsymbol{A}_i-\lambda _i\boldsymbol{I}_i\right) ^{n_i} = \boldsymbol{O}$，其中 $i=1,2,\dots ,m$。我们称 $\boldsymbol{V}^{-1}\boldsymbol{AV}$ 为 $\boldsymbol{A}$ 的 *Jordan 标准形*。

我们将使用一个由以下程序生成的矩阵 $\boldsymbol{A}$，来解释如何计算广义特征空间和 $\boldsymbol{A}$ 的 Jordan 标准形。

**程序：** `jordan.py` ![](img/524968_1_En_8_Figa_HTML.png)

**第 5–13 行：** 生成一个 10 阶方阵 $\boldsymbol{A}$，从第 5 和第 6 行的 Jordan 标准形开始，并在第 8–13 行随机应用初等变换。

**第 15–18 行：** 定义如下：
$$\begin{aligned} \boldsymbol{B}\left( \lambda \right) {} & {} {\mathop {=}\limits ^\textrm{def}}\boldsymbol{A}-\lambda \boldsymbol{I},\\ \boldsymbol{x}{} & {} {\mathop {=}\limits ^\textrm{def}}\left( x_0,x_1,x_2,x_3,x_4,x_5,x_6,x_7,x_8,x_9\right) \!,\\ \boldsymbol{y}{} & {} {\mathop {=}\limits ^\textrm{def}}\left( y_0,y_1,y_2,y_3,y_4,y_5,y_6,y_7,y_8,y_9\right) \!,\\ \boldsymbol{z}{} & {} {\mathop {=}\limits ^\textrm{def}}\left( z_0,z_1,z_2,z_3,z_4,z_5,z_6,z_7,z_8,z_9\right) \!. \end{aligned}$$
执行此程序后，我们将在交互模式下继续计算。我们首先显示生成的矩阵 $\boldsymbol{A}$ 并计算其特征值。
![](img/524968_1_En_8_Figb_HTML.png)

特征值为 $\lambda _1=1,\,\lambda _2=2,\,\lambda _3=3$，对应的重数分别为 $n_1=1,\,n_2=4,\,n_3=5$。

首先，我们计算 $\lambda _1=1$ 的广义特征空间 $K_1$。求解 $\boldsymbol{B}\left( 1\right) \boldsymbol{x}=\boldsymbol{0}$，我们得到一个解 $\boldsymbol{x}=\boldsymbol{a}_1$，它是与特征值 1 相关的一个特征向量。
![](img/524968_1_En_8_Figc_HTML.png)

这个 $\boldsymbol{a}_1$ 是特征值 1 的特征空间 $K_1^{(1)}$ 中向量的一般形式。因为 $\boldsymbol{a}_1$ 包含一个任意常数 $x_9$，所以 $K_1^{(1)}$ 是一维的。由于 $n_1=1$，我们看到 $K_1=K_1^{(1)}$，因此 $\boldsymbol{a}_1$ 也是 $K_1$ 中向量的一般形式。

接下来，我们计算 $\lambda _2=2$ 的广义特征空间 $K_2$。$\boldsymbol{B}\left( 2\right) \boldsymbol{x}=\boldsymbol{0}$ 的解 $\boldsymbol{x}=\boldsymbol{a}_2$ 是与特征值 2 相关的一个特征向量。
![](img/524968_1_En_8_Figd_HTML.png)

同样，$\boldsymbol{a}_2$ 是特征值 2 的特征空间 $K_2^{(1)}$ 中向量的一般形式。因为 $\boldsymbol{a}_2$ 包含两个任意常数 $x_8$ 和 $x_9$，所以 $K_2^{(1)}$ 是二维的。由于 $n_2=4$，$K_2^{(1)}$ 是 $K_2$ 的一个真子集。

求解 $\boldsymbol{B}\left( 2\right) \boldsymbol{y}=\boldsymbol{a_2}$，我们得到一个解 $\boldsymbol{y}=\boldsymbol{b}_2$。也就是说，$\left( \boldsymbol{A}-2\boldsymbol{I}\right) ²\boldsymbol{b}_2=\boldsymbol{0}$。
![](img/524968_1_En_8_Fige_HTML.png)

因为 $\boldsymbol{b}_2$ 是 $K_2^{(2)}$ 中向量的一般形式，并且包含四个任意常数 $y_6$ 到 $y_9$，所以 $K_2^{(2)}$ 是四维的。由于 $n_2=4$，我们有 $K_2^{(2)}=K_2$，因此 $\boldsymbol{b}_2$ 也是 $K_2$ 中向量的一般形式。



最后，我们计算特征值 `\lambda _3=3` 对应的广义特征空间 `K_3`。求解 `\boldsymbol{B}\left( 3\right) \boldsymbol{x}=\boldsymbol{0}`，我们得到一个解 `\boldsymbol{x}=\boldsymbol{a}_3`。

由于 `\boldsymbol{a}_3` 是 `K_3^{(1)}` 中向量的一般形式，并且包含两个任意常数 `x_8` 和 `x_9`，因此 `K_3^{(1)}` 的维数为 2，小于其重数 `n_3=5`。

现在我们求解 `\boldsymbol{B}\left( 3\right) \boldsymbol{y}=\boldsymbol{a_3}`，得到一个解 `\boldsymbol{y}=\boldsymbol{b}_3`，即 `\left( \boldsymbol{A}-3\boldsymbol{I}\right) ²\boldsymbol{b}_3=\boldsymbol{0}`。

由于向量 `\boldsymbol{b}_3` 是 `K_3^{(2)}` 中向量的一般形式，并且包含四个任意常数 `y_6` 到 `y_9`，因此 `K_3^{(2)}` 的维数为 4，仍然小于重数 `n_3=5`。

进一步，我们求解 `\boldsymbol{B}\left( 3\right) \boldsymbol{z}=\boldsymbol{b_3}` 并得到一个解 `\boldsymbol{z}=\boldsymbol{c}_3`。我们有 `\left( \boldsymbol{A}-3\boldsymbol{I}\right) ³\boldsymbol{c}_3=\boldsymbol{0}`。

因为 `\boldsymbol{c}_3` 是 `K_3^{(3)}` 中向量的一般形式，并且包含五个任意常数 `z_5` 到 `z_9`，所以 `K_3^{(3)}` 现在是五维的。由于 `n_3=5`，我们有 `K_3^{(2)}=K_3`，因此 `\boldsymbol{c}_3` 也是 `K_3` 中向量的一般形式。

回到 `K_1`，正如我们观察到的，`K_1=K_1^{(1)}` 是一维的，由形式为 `\boldsymbol{a}_1` 的向量组成，其中包含任意常数 `x_9`。令 `\boldsymbol{v}_0` 为在 `\boldsymbol{a}_1` 中将 `x_9` 替换为 1 所得到的向量，我们得到 `K_1` 的一个基 `\left\{ \boldsymbol{v}_0\right\}`（见图 8.1）。

图 8.1

特征值 1 的特征空间与广义特征空间之间的关系



接下来，子空间 $K_2^{(1)}$ 是二维的，而 $K_2^{(2)}=K_2$ 是四维的。因此，我们应该能够从 $K_2^{(2)}\setminus K_2^{(1)}$ 中找到两个线性无关的向量。$K_2^{(1)}$ 中的向量由 $\boldsymbol{a}_2$ 表示，其中包含任意常数 $x_8$ 和 $x_9$，而 $K_2^{(2)}$ 中的向量由 $\boldsymbol{b}_2$ 表示，其中包含任意常数 $y_6,\,y_7,\,y_8$ 和 $y_9$。任何由 $\boldsymbol{b}_2$ 表示且 $y_8 = y_9 = 0$ 的 $K_2^{(2)}$ 中的向量，其最后两个坐标为 0。而 $K_2^{(1)}$ 中最后两个坐标为 0 的向量是零向量，因为当 $\boldsymbol{a}_2$ 中的 $x_8 = x_9 = 0$ 时，表示的向量是 $\boldsymbol{0}$。因此，如果我们选择一个非零的 $\boldsymbol{b}_2$ 且 $y_8=y_9=0$，那么它就不属于 $K_2^{(1)}$。令 $\boldsymbol{v}_1$ 为在 $\boldsymbol{b}_2$ 中代入 $y_6=1$ 和 $y_7=y_8=y_9=0$ 得到的向量，并令 $\boldsymbol{v}_2=\boldsymbol{B}\left( 2\right) \boldsymbol{v}_1$。

![](img/524968_1_En_8_Figj_HTML.png)

为了在 $K_2^{(2)}\setminus K_2^{(1)}$ 中再找一个与 $\boldsymbol{v}_2$ 线性无关的向量，选择在 $\boldsymbol{b}_2$ 中代入 $y_6=0, y_7=1, y_8=y_9=0$ 得到的向量 $\boldsymbol{v}_3$。令 $\boldsymbol{v}_4=\boldsymbol{B}\left( 2\right) \boldsymbol{v}_3$。

![](img/524968_1_En_8_Figk_HTML.png)

集合 $\left\{ \boldsymbol{v}_1,\,\boldsymbol{v}_2,\,\boldsymbol{v}_3,\,\boldsymbol{v}_4\right\}$ 是线性无关的，并构成了 $K_2$ 的一个基（参见图 8.2）。

![](img/524968_1_En_8_Fig2_HTML.png)

**图 8.2**

特征值 2 的特征空间与广义特征空间之间的关系

![](img/524968_1_En_8_Fig3_HTML.png)

**图 8.3**

特征值 3 的特征空间与广义特征空间之间的关系

最后，让我们观察 $K_3$。$K_3^{(1)}$、$K_3^{(2)}$ 和 $K_3^{(3)}=K_3$ 的维数分别为 2、4 和 5。由于 $K_3^{(3)}$ 和 $K_3^{(2)}$ 的维数之差为 1，我们从 $K_3^{(3)}\setminus K_3^{(2)}$ 中选择一个向量。比较 $\boldsymbol{c}_3$ 和 $\boldsymbol{b}_3$ 的内部形式，令 $\boldsymbol{v}_5$ 为在 $\boldsymbol{c}_3$ 中代入 $z_5=1, z_6=z_7=z_8=z_9=0$ 得到的向量。令 $\boldsymbol{v}_6=\boldsymbol{B}\left( 3\right) \boldsymbol{v}_5$ 和 $\boldsymbol{v}_7=\boldsymbol{B}\left( 3\right) \boldsymbol{v}_6$。

![](img/524968_1_En_8_Figl_HTML.png)

我们有 $\boldsymbol{v}_6\in K_3^{(2)}\setminus K_3^{(1)}$ 和 $\boldsymbol{v}_7\in K_3^{(1)}$。由于 $K_3^{(1)}$ 是二维的，$K_3^{(2)}$ 是四维的，我们从 $K_3^{(2)}\setminus K_3^{(1)}$ 中再找一个与 $\boldsymbol{v}_6$ 线性无关的向量。令 $\boldsymbol{v}_8$ 为在 $\boldsymbol{b}_3$ 中代入 $y_6=1, y_7=y_8=y_9=0$ 得到的向量，并令 $\boldsymbol{v}_9=\boldsymbol{B}\left( 3\right) \boldsymbol{v}_8$。

![](img/524968_1_En_8_Figm_HTML.png)

那么，$\left\{ \boldsymbol{v}_5,\,\boldsymbol{v}_6,\,\boldsymbol{v}_7,\,\boldsymbol{v}_8,\, \boldsymbol{v}_9\right\}$ 是线性无关的，并构成了 $K_3$ 的一个基（参见图 8.3）。



现在，令
$$ \boldsymbol{V}\ {\mathop {=}\limits ^\textrm{def}}\ \left[ \begin{array}{cccccccccccc}\boldsymbol{v}_0&{}\boldsymbol{v}_1&{}\boldsymbol{v}_2&{}\boldsymbol{v}_3&{}\boldsymbol{v}_4&{}\boldsymbol{v}_5&{}\boldsymbol{v}_6&{}\boldsymbol{v}_7&{}\boldsymbol{v}_8&{}\boldsymbol{v}_9\\ \end{array}\right] \!, $$
我们计算
$$\boldsymbol{V}^{-1}\boldsymbol{AV}$$
。

![](img/524968_1_En_8_Fign_HTML.png)

我们得到一个矩阵，其特征值位于对角线上，且在次对角线上有一些 1。

由以下十个关系式
$$\begin{aligned} \boldsymbol{Av}_0\,-\ \boldsymbol{v}_0 = & {} \boldsymbol{B}\left( 1\right) \boldsymbol{v}_ 0\ \ =\ \ 0\boldsymbol{v}_0, \\ \boldsymbol{Av}_1-2\boldsymbol{v}_1= & {} \boldsymbol{B}\left( 2\right) \boldsymbol{v}_1\ \ =\ \ 0\boldsymbol{v}_0+1\boldsymbol{v}_2+0\boldsymbol{v}_3+0\boldsymbol{v}_4,\\ \boldsymbol{Av}_2-2\boldsymbol{v}_2= & {} \boldsymbol{B}\left( 2\right) \boldsymbol{v}_2\ \ =\ \ 0\boldsymbol{v}_1+0\boldsymbol{v}_2+0\boldsymbol{v}_3+0\boldsymbol{v}_4,\\ \boldsymbol{Av}_3-2\boldsymbol{v}_3= & {} \boldsymbol{B}\left( 2\right) \boldsymbol{v}_3\ \ =\ \ 0\boldsymbol{v}_1+0\boldsymbol{v}_2+0\boldsymbol{v}_3+1\boldsymbol{v}_4,\\ \boldsymbol{Av}_4-2\boldsymbol{v}_4= & {} \boldsymbol{B}\left( 2\right) \boldsymbol{v}_4\ \ =\ \ 0\boldsymbol{v}_1+0\boldsymbol{v}_2+0\boldsymbol{v}_3+0\boldsymbol{v}_4, \\ \boldsymbol{Av}_5-3\boldsymbol{v}_5= & {} \boldsymbol{B}\left( 3\right) \boldsymbol{v}_5\ \ =\ \ 0\boldsymbol{v}_5+1\boldsymbol{v}_6+0\boldsymbol{v}_7+0\boldsymbol{v}_8+0\boldsymbol{v}_9,\\ \boldsymbol{Av}_6-3\boldsymbol{v}_6= & {} \boldsymbol{B}\left( 3\right) \boldsymbol{v}_6\ \ =\ \ 0\boldsymbol{v}_5+0\boldsymbol{v}_6+1\boldsymbol{v}_7+0\boldsymbol{v}_8+0\boldsymbol{v}_9,\\ \boldsymbol{Av}_7-3\boldsymbol{v}_7= & {} \boldsymbol{B}\left( 3\right) \boldsymbol{v}_7\ \ =\ \ 0\boldsymbol{v}_5+0\boldsymbol{v}_6+0\boldsymbol{v}_7+0\boldsymbol{v}_8+0\boldsymbol{v}_9,\\ \boldsymbol{Av}_8-3\boldsymbol{v}_8= & {} \boldsymbol{B}\left( 3\right) \boldsymbol{v}_8\ \ =\ \ 0\boldsymbol{v}_5+0\boldsymbol{v}_6+0\boldsymbol{v}_7+0\boldsymbol{v}_8+1\boldsymbol{v}_9,\\ \boldsymbol{Av}_9-3\boldsymbol{v}_9= & {} \boldsymbol{B}\left( 3\right) \boldsymbol{v}_9\ \ =\ \ 0\boldsymbol{v}_5+0\boldsymbol{v}_6+0\boldsymbol{v}_7+0\boldsymbol{v}_8+0\boldsymbol{v}_9, \end{aligned}$$
我们有
$$ \boldsymbol{V}^{-1}\boldsymbol{AV}\ =\ \left[ \begin{array}{c|c|c} \boldsymbol{A}_1&{}\boldsymbol{O}&{}\boldsymbol{O}\\ \hline \boldsymbol{O}&{}\boldsymbol{A}_2&{}\boldsymbol{O}\\ \hline \boldsymbol{O}&{}\boldsymbol{O}&{}\boldsymbol{A}_3\\ \end{array}\right] \ =\ \left[ \begin{array}{c|cccc|ccccc} \,1\,&{}0&{}0&{}0&{}0&{}0&{}0&{}0&{}0&{}0\\ \hline 0&{}\,2\,&{}0&{}0&{}0&{}0&{}0&{}0&{}0&{}0\\ 0&{}1&{}\,2\,&{}0&{}0&{}0&{}0&{}0&{}0&{}0\\ 0&{}0&{}0&{}\,2\,&{}0&{}0&{}0&{}0&{}0&{}0\\ 0&{}0&{}0&{}1&{}\,2\,&{}0&{}0&{}0&{}0&{}0\\ \hline 0&{}0&{}0&{}0&{}0&{}\,3\,&{}0&{}0&{}0&{}0\\ 0&{}0&{}0&{}0&{}0&{}1&{}\,3\,&{}0&{}0&{}0\\ 0&{}0&{}0&{}0&{}0&{}0&{}1&{}\,3\,&{}0&{}0\\ 0&{}0&{}0&{}0&{}0&{}0&{}0&{}0&{}\,3\,&{}0\\ 0&{}0&{}0&{}0&{}0&{}0&{}0&{}0&{}1&{}\,3\,\\ \end{array}\right] \!. $$
聚焦于
$$\boldsymbol{A}_2$$
和
$$\boldsymbol{A}_3$$
，它们被进一步划分为
$$ \boldsymbol{A}_2\ =\ \left[ \begin{array}{cc|cc} \,2\,&{}0&{}0&{}0\\ 1&{}\,2\,&{}0&{}0\\ \hline 0&{}0&{}\,2\,&{}0\\ 0&{}0&{}1&{}\,2\,\\ \end{array}\right] \text{ 和 } \ \boldsymbol{A}_3\ =\ \left[ \begin{array}{ccc|cc} \,3\,&{}0&{}0&{}0&{}0\\ 1&{}\,3\,&{}0&{}0&{}0\\ 0&{}1&{}\,3\,&{}0&{}0\\ \hline 0&{}0&{}0&{}\,3\,&{}0\\ 0&{}0&{}0&{}1&{}\,3\,\\ \end{array}\right] \!. $$
形如
$$ \left[ \begin{array}{ccccc} \ \lambda \ {} &{}\ 0\ {} &{}\ \cdots \ {} &{}\ \cdots \ {} &{}\ 0\ \\ 1&{}\ddots &{}\ddots &{}&{}\vdots \\ 0&{}\ddots &{}\ddots &{}\ddots &{}\vdots \\ \vdots &{}\ddots &{}\ddots &{}\ddots &{}0\\ 0&{}\cdots &{}0&{}1&{}\lambda \\ \end{array}\right] $$
的方阵被称为*Jordan 块*。任何方阵都可以通过基变换转化为 Jordan 标准形，其中 Jordan 块排列在对角线上。Jordan 标准形可能因在构造基变换矩阵时列出向量
$$\boldsymbol{v}_0$$
到
$$\boldsymbol{v}_9$$
的顺序不同而有所变化。例如，如果我们取
$$ \boldsymbol{U}\ =\ \left[ \begin{array}{cccccccccccc}\boldsymbol{v}_9&{}\boldsymbol{v}_8&{}\boldsymbol{v}_7&{}\boldsymbol{v}_6&{}\boldsymbol{v}_5&{}\boldsymbol{v}_4&{}\boldsymbol{v}_3&{}\boldsymbol{v}_2&{}\boldsymbol{v}_1&{}\boldsymbol{v}_0\\ \end{array}\right] $$
作为基变换矩阵，那么
$$\boldsymbol{U}^{-1}\boldsymbol{AU}$$
将变成如下形式的 Jordan 标准形。

![](img/524968_1_En_8_Figo_HTML.png)

在这种情况下，数字 1 出现在每个 Jordan 块的超对角线上。此外，Jordan 块出现的顺序是相反的。

### 练习 8.2

以下程序生成一个关于 Jordan 标准形和 Jordan 分解（见下一节）的练习。请手动解决此程序生成的问题。

**程序：** `jordan2.py`

![](img/524968_1_En_8_Figp_HTML.png)

**第 4-6 行：** 准备三个互不相似的 3 阶 Jordan 标准形。

**第 8-18 行：** 随机生成一个与每个 Jordan 标准形相似的矩阵。将第*i*列向量加到第*j*列上，以及从第*i*行向量减去第*j*行，这些操作保持矩阵的相似性。这些变换被随机执行多次。如果生成的矩阵的每个元素都非零且其绝对值小于 10，我们就将其作为问题。如果将第 10 行的 X 替换为 Y 或 Z，我们可以得到具有不同 Jordan 标准形的问题。

**第 20 行：** 通过`Matrix`类的`jordan_form`方法计算 Jordan 标准形。

**第 24-27 行：** 计算 Jordan 分解，这将在下一节中解释。

![](img/524968_1_En_8_Figq_HTML.png)

## 8.3 Jordan 分解与矩阵幂



一个方阵 $\boldsymbol{B}$ 如果存在某个 $k \geqq 1$ 使得 $\boldsymbol{B}^k = \boldsymbol{O}$，则称为*幂零矩阵*。上一节给出的 $n_i$ 阶矩阵 $\boldsymbol{A}_i-\lambda _i\boldsymbol{I}_i$ 就是一个幂零矩阵，因为 $\left( \boldsymbol{A}_i-\lambda _i\boldsymbol{I}_i\right) ^{n_i} = \boldsymbol{O}$。根据那里给出的方阵 $\boldsymbol{A}$ 的分解，我们有
$$
\begin{aligned}
\boldsymbol{A}= & {} \boldsymbol{V}\left( \boldsymbol{A}_1\oplus \boldsymbol{A}_2\oplus \cdots \oplus \boldsymbol{A}_m\right) \boldsymbol{V}^{-1}\\
= & {} \boldsymbol{V}\bigl (\left( \boldsymbol{A}_1-\lambda _1\boldsymbol{I}_1\right) \oplus \left( \boldsymbol{A}_2-\lambda _2\boldsymbol{I}_2\right) \oplus \cdots \oplus \left( \boldsymbol{A}_m-\lambda _m\boldsymbol{I}_m\right) \bigr )\boldsymbol{V}^{-1}\\
{} & {} +\ \boldsymbol{V}\left( \lambda _1\boldsymbol{I}_1\oplus \lambda _2\boldsymbol{I}_2\oplus \cdots \oplus \lambda _m\boldsymbol{I}_m\right) \boldsymbol{V}^{-1}.
\end{aligned}
$$
因此，$\boldsymbol{A}$ 被分解为 $\boldsymbol{A} = \boldsymbol{B}+\boldsymbol{C}$，其中 $\boldsymbol{B} = \boldsymbol{V}\,\bigl (\left( \boldsymbol{A}_1-\lambda _1\boldsymbol{I}_1\right) \oplus \left( \boldsymbol{A}_2-\lambda _2\boldsymbol{I}_2\right) \oplus \cdots \oplus \left( \boldsymbol{A}_m-\lambda _m\boldsymbol{I}_m\right) \bigr )\,\boldsymbol{V}^{-1}$ 是幂零的，而 $\boldsymbol{C} = \boldsymbol{V}\left( \lambda _1\boldsymbol{I}_1\oplus \lambda _2\boldsymbol{I}_2\oplus \cdots \oplus \lambda _m\boldsymbol{I}_m\right) \boldsymbol{V}^{-1}$ 是可对角化的。此外，$\boldsymbol{B}$ 和 $\boldsymbol{C}$ 可交换，即 $\boldsymbol{BC} = \boldsymbol{CB}$，因为 $\boldsymbol{A}_i$ 和 $\lambda _i\boldsymbol{I}_i$ 可交换。

我们将证明 $\boldsymbol{A}$ 的这种分解是唯一的。假设 $\boldsymbol{A}=\boldsymbol{B}'+\boldsymbol{C}'$，其中 $\boldsymbol{B}'$ 是幂零矩阵，$\boldsymbol{C}'$ 是可对角化矩阵，且两者可交换。那么，$\boldsymbol{A}-\lambda _i\boldsymbol{I}$ 与 $\boldsymbol{B}'$ 可交换，因为 $\boldsymbol{A}=\boldsymbol{B}'+\boldsymbol{C}'$ 且 $\boldsymbol{I}$ 与 $\boldsymbol{B}'$ 可交换。因此，对于所有 $\boldsymbol{x}\in K_i$，我们有
$$
\left( \boldsymbol{A}-\lambda _i\boldsymbol{I}\right) ^{n_i}\boldsymbol{B}'\boldsymbol{x}\ =\ \boldsymbol{B}'\left( \boldsymbol{A}-\lambda _i\boldsymbol{I}\right) ^{n_i}\boldsymbol{x}\ =\ \boldsymbol{0},
$$
从而对于所有 $i = 1, 2, \dots , m$，有 $\boldsymbol{B}'\boldsymbol{x}\in K_i$。因此，广义特征空间族 $\{K_1, K_2, \dots , K_m\}$ 分解了 $\boldsymbol{B}'$，我们有分解 $\boldsymbol{V}^{-1}\boldsymbol{B}'\boldsymbol{V}=\boldsymbol{B}_1\oplus \boldsymbol{B}_2\oplus \cdots \oplus \boldsymbol{B}_m$。由于它也分解了 $\boldsymbol{C}' = \boldsymbol{A} - \boldsymbol{B}'$，我们有 $\boldsymbol{V}^{-1}\boldsymbol{C}'\boldsymbol{V}=\boldsymbol{C}_1\oplus \boldsymbol{C}_2\oplus \cdots \oplus \boldsymbol{C}_m$。由
$$
\begin{aligned}
\boldsymbol{A}_1\oplus \boldsymbol{A}_2\oplus \cdots \oplus \boldsymbol{A}_m = & {} \boldsymbol{V}^{-1}\boldsymbol{A}\boldsymbol{V} = \boldsymbol{V}^{-1}(\boldsymbol{B}' + \boldsymbol{C}')\boldsymbol{V}\\
= & {} \left( \boldsymbol{B}_1+\boldsymbol{C}_1\right) \oplus \left( \boldsymbol{B}_2+\boldsymbol{C}_2\right) \oplus \cdots \oplus \left( \boldsymbol{B}_k+\boldsymbol{C}_k\right) \!,
\end{aligned}
$$
我们有 $\boldsymbol{A}_i=\boldsymbol{B}_i + \boldsymbol{C}_i$，因此对于每个 *i*，
$$
\left( \boldsymbol{A}_i-\lambda _i\boldsymbol{I}_i\right) -\boldsymbol{B}_i\ =\ \boldsymbol{C}_i-\lambda _i\boldsymbol{I}_i
$$
此等式左边的矩阵是幂零的，因为 $\boldsymbol{A}_i-\lambda _i\boldsymbol{I}_i$ 和 $\boldsymbol{B}_i$ 都是幂零的且可交换。另一方面，右边的矩阵是可对角化的。它们相等当且仅当两者都为零。因此，我们发现对于每个 *i*，有 $\boldsymbol{B}_i=\boldsymbol{A}_i-\lambda _i\boldsymbol{I}_i$ 且 $\boldsymbol{C}_i=\lambda _i\boldsymbol{I}_i$，即 $\boldsymbol{B}' = \boldsymbol{B}$ 且 $\boldsymbol{C}' = \boldsymbol{C}$。

我们将 $\boldsymbol{A}$ 分解为一个幂零矩阵 $\boldsymbol{B}$ 和一个可对角化矩阵 $\boldsymbol{C}$ 之和，且两者可交换，这种分解称为*Jordan 分解*。



对于对角矩阵 $\boldsymbol{C}=\textbf{diag}\left( \lambda _1,\lambda _2,\dots ,\lambda _n\right)$，当 $k\in \mathbb {N}$ 时，我们有 $\boldsymbol{C}^k\ =\ \textbf{diag}\,\bigl ({\lambda _1}^k,{\lambda _2}^k,\dots ,{\lambda _n}^k\bigr)$。另一方面，对于一个*阶*为 *n* 的幂零矩阵
$$
\boldsymbol{B}\ =\ \left[ \begin{array}{ccccc} \ 0\ {} &{}\ 0\ {} &{}\ \cdots \ {} &{}\ \cdots \ {} &{}\ 0\ \\ 1&{}0&{}\ddots &{}&{}\vdots \\ 0&{}\ddots &{}\ddots &{}\ddots &{}\vdots \\ \vdots &{}\ddots &{}\ddots &{}\ddots &{}0\\ 0&{}\cdots &{}0&{}1&{}0\\ \end{array}\right]
$$
我们有
$$
\boldsymbol{B}²\ =\ \left[ \begin{array}{ccccc} \ 0\ {} &{}\ 0\ {} &{}\ \cdots \ {} &{}\ \cdots \ {} &{}\ 0\ \\ 0&{}0&{}\ddots &{}&{}\vdots \\ 1&{}\ddots &{}\ddots &{}\ddots &{}\vdots \\ \vdots &{}\ddots &{}\ddots &{}\ddots &{}0\\ 0&{}\cdots &{}1&{}0&{}0\\ \end{array}\right] \!,\quad \dots ,\quad \boldsymbol{B}^{n-1}\ =\ \left[ \begin{array}{ccccc} \ 0\ {} &{}\ 0\ {} &{}\ \cdots \ {} &{}\ \cdots \ {} &{}\ 0\ \\ 0&{}0&{}\ddots &{}&{}\vdots \\ 0&{}\ddots &{}\ddots &{}\ddots &{}\vdots \\ \vdots &{}\ddots &{}\ddots &{}\ddots &{}0\\ 1&{}\cdots &{}0&{}0&{}0\\ \end{array}\right]
$$
最终 $\boldsymbol{B}^n=\boldsymbol{O}$。如果 $\boldsymbol{J}$ 是 Jordan 块
$$
\boldsymbol{J}\ =\ \left[ \begin{array}{ccccc} \ a\ {} &{}\ 0\ {} &{}\ \cdots \ {} &{}\ \cdots \ {} &{}\ 0\ \\ 1&{}a&{}\ddots &{}&{}\vdots \\ 0&{}\ddots &{}\ddots &{}\ddots &{}\vdots \\ \vdots &{}\ddots &{}\ddots &{}\ddots &{}0\\ 0&{}\cdots &{}0&{}1&{}a\\ \end{array}\right]
$$
其中 $a \in \mathbb {K}$，那么我们有 $\boldsymbol{J}$ 的 Jordan 分解 $\boldsymbol{J}=a\boldsymbol{I}+\boldsymbol{B}$，其中 $\boldsymbol{B}$ 是上述的幂零矩阵。根据二项式展开公式，我们有
$$
\boldsymbol{J}^k\ =\ \left( a\boldsymbol{I}+\boldsymbol{B}\right) ^k\ =\ \sum _{i=0}^{k}{}_k\textrm{C}_ia^{k-i}\boldsymbol{B}^i,
$$
其中 ${}_k\textrm{C}_i = \dfrac{k!}{i!(k-i)!}$ 是二项式系数。对于 $k\geqq n$，我们有
$$
\boldsymbol{J}^k\ =\ \sum _{i=0}^{n-1}{}_k\textrm{C}_ia^{k-i}\boldsymbol{B}^i,
$$
因为当 $i \geqq n$ 时 $\boldsymbol{B}^i=\boldsymbol{O}$。因此
$$
\boldsymbol{J}^k\ =\ \left[ \begin{array}{ccccc} a^k&{}0&{}\cdots &{}\cdots &{}0\\ {}_k\textrm{C}_1a^{k-1}&{}a^k&{}\ddots &{}&{}\vdots \\ {}_k\textrm{C}_2a^{k-2}&{}{}_k\textrm{C}_1a^{k-1}&{}\ddots &{}\ddots &{}\vdots \\ \vdots &{}\ddots &{}\ddots &{}\ddots &{}0\\ \vdots &{}\ddots &{}\ddots &{}\ddots &{}0\\ \ {}_k\textrm{C}_{n-1}a^{k-n+1}\ {} &{}\ \cdots \ {} &{}{}_k\textrm{C}_2a^{k-2}\ {} &{}\ {}_k\textrm{C}_1a^{k-1}\ {} &{}\ a^k\ \\ \end{array} \right] \!.
$$
为了验证这一点，我们在 SymPy 中计算了一个 3 阶 Jordan 块 $\boldsymbol{J}$ 的 $\boldsymbol{J}³$。

![](img/524968_1_En_8_Figr_HTML.png)

对于一个具有 Jordan 分解 $\boldsymbol{A}=\boldsymbol{B}+\boldsymbol{C}$ 的 *n* 阶一般方阵 $\boldsymbol{A}$，当 $k \geqq n$ 时，我们有
$$
\boldsymbol{A}^k\ =\ \left( \boldsymbol{B}+\boldsymbol{C}\right) ^k\ =\ \sum _{i=0}^k{}_k\textrm{C}_i\boldsymbol{B}^i\boldsymbol{C}^{k-i}\ =\ \sum _{i=0}^{n-1}{}_k\textrm{C}_i\boldsymbol{B}^i\boldsymbol{C}^{k-i}
$$

## 8.4 矩阵的谱

一个 *n* 阶方阵 $\boldsymbol{A}$ 在复平面上恰好有 *n* 个特征值（计入重数）。我们称 $\boldsymbol{A}$ 的所有特征值的集合为 $\boldsymbol{A}$ 的*谱*。

让我们随机生成一个 100 阶的方阵，并观察被谱半径圆包围的矩阵的谱。$\boldsymbol{A}$ 是一个矩阵，其 $100\times 100$ 个元素的实部和虚部分别服从标准正态分布生成。$\boldsymbol{A}$ 的谱如图 8.4（左）所示。右图显示了实矩阵 $\boldsymbol{A}+\overline{\boldsymbol{A}}$ 的谱。实矩阵的谱关于实轴对称。

![](img/524968_1_En_8_Fig4_HTML.png)

**图 8.4** 复矩阵（左）和实矩阵（右）的谱

![](img/524968_1_En_8_Fig5_HTML.png)

**图 8.5** 埃尔米特矩阵（左）和正定矩阵（右）的谱

![](img/524968_1_En_8_Fig6_HTML.png)

**图 8.6** 酉矩阵（左）和正矩阵（右）的谱

图 8.5 的左半部分显示了埃尔米特矩阵 $\boldsymbol{A}+\boldsymbol{A}^*$ 的谱，它位于实轴上。右半部分显示了半正定矩阵 $\boldsymbol{A}^*\boldsymbol{A}$ 的谱，它位于实轴的非负半线上。(104)

酉矩阵的谱如图 8.6（左）所示。该矩阵是通过归一化埃尔米特矩阵的特征向量得到的。其特征值是绝对值为 1 的复数。



一个实方阵被称为*正矩阵*^(¹⁰⁵)（或*非负矩阵*），如果它的所有元素都是正数（或非负数）。图 8.6（右）展示了矩阵^(¹⁰⁶)的谱，该矩阵的元素是`$\boldsymbol{A}$`对应元素的绝对值。对于正矩阵，只有一个正特征值出现在谱半径的圆周上。这一现象由 Perron-Frobenius 定理解释，该定理将在后文陈述。

以下是生成图 8.4、8.5 和 8.6 的程序。

**程序：** `spectrum.py`![](img/524968_1_En_8_Figs_HTML.png)

**第 9-13 行：** 创建并定义实矩阵、Hermitian 矩阵、正定矩阵、正矩阵和酉矩阵。

**第 15 行：** 如果`X`的定义改变，显示的谱图也会改变。

设`$\boldsymbol{A}$`为一个*n*阶方阵。对于`$\lambda \in \mathbb {K}$`且`$|\lambda | > \rho (\boldsymbol{A})$`，我们将证明
```
$ \dfrac{\boldsymbol{A}^k}{\lambda ^k}\ \rightarrow \ \boldsymbol{O}\quad (k\rightarrow \infty ). $
```
如上一节末尾所讨论的，我们有 Jordan 分解`$\boldsymbol{A}=\boldsymbol{B}+\boldsymbol{C}$`，其中`$\boldsymbol{B}$`是幂零矩阵，`$\boldsymbol{C}$`是可对角化矩阵，且两者可交换。通过对`$\left( \dfrac{\boldsymbol{B}+\boldsymbol{C}}{\lambda }\right) ^k$`进行二项式展开（其中`$k \geqq n$`），我们得到
```
$ \dfrac{\boldsymbol{A}^k}{\lambda ^k}\ =\ \sum _{i=0}^{n-1}\dfrac{{}_k\textrm{C}_i\boldsymbol{B}^i\boldsymbol{C}^{k-i}}{\lambda ^k}. $
```
由于`$\left\| {\boldsymbol{C}}\right\| =\rho \left( \boldsymbol{A}\right) $`，我们有
```
$ \left\| {\dfrac{\boldsymbol{A}^k}{\lambda ^k}}\right\| \ \leqq \ \sum _{i=0}^{n-1}\dfrac{{}_k\textrm{C}_i\left\| {\boldsymbol{B}}\right\| ^i\rho \left( \boldsymbol{A}\right) ^{k-i}}{\left| \lambda \right| ^k}. $
```
这里，令`$\alpha \ =\ \dfrac{\rho (\boldsymbol{A})}{|\lambda |}$`和`$\beta = \displaystyle {\max _{0\leqq i<n}}$` `$\left( \dfrac{\left\| {B}\right\| }{\rho (A)}\right) ^i$`，则根据假设`$\alpha < 1$`，`$\beta$`和*n*是常数，且对于`$i < n$`有`${}_k\textrm{C}_i \leqq k^i < k^n$`。因此，上式右边被`$n\beta k^n\alpha ^k$`所界定，当`$k \rightarrow \infty $`时，该式收敛于 0。因此，当`$k \rightarrow \infty $`时，`$\left\| {\dfrac{\boldsymbol{A}^k}{\lambda ^k}}\right\| \rightarrow 0$`，从而我们得到所需结果。

以下程序随机生成一个 3 阶方阵`$\boldsymbol{A}$`，并观察`$\left( \boldsymbol{A}/\lambda \right) ^k$`的每个元素和矩阵范数的收敛性，其中`$\lambda$`略大于`$\boldsymbol{A}$`的谱半径（见图 8.7）。![](img/524968_1_En_8_Fig7_HTML.png)

图 8.7

`$\left( \boldsymbol{A}/\lambda \right) ^k$`的收敛性

**程序：** `norm.py`![](img/524968_1_En_8_Figt_HTML.png)

利用上述收敛性，我们展示一个公式，该公式表明了谱半径与矩阵范数之间的关系，这将在 Perron-Frobenius 定理的证明中使用。



### 定理 8.1 (盖尔范德公式)

$$ \rho \left( \boldsymbol{A}\right) \ =\ \lim _{k\rightarrow \infty }\left\| {\boldsymbol{A}^k}\right\| ^{1/k}\!. $$

**证明**

设 $\lambda$ 是 $\boldsymbol{A}$ 的一个特征值，$\boldsymbol{x}$ 是与之对应的归一化特征向量。对于所有 $k\in \mathbb {N}$，我们有

$$ \left| \lambda \right| ^k\ =\ \left\| {\lambda ^k\boldsymbol{x}}\right\| \ =\ \left\| {\boldsymbol{A}^k\boldsymbol{x}}\right\| \ \leqq \ \left\| {\boldsymbol{A}^k}\right\| \!, $$

因此 $\left| \lambda \right| \leqq \left\| {\boldsymbol{A}^k}\right\| ^{1/k}$，从而得到 $\rho \left( \boldsymbol{A}\right) \leqq \left\| {\boldsymbol{A}^k}\right\| ^{1/k}$。

设 $\varepsilon >0$ 为任意正数。根据我们刚刚证明的收敛性，取 $\lambda =\varepsilon +\rho (\boldsymbol{A})$，我们有

$$ \lim _{k\rightarrow \infty }\dfrac{\left\| {\boldsymbol{A}^k}\right\| }{\bigl (\varepsilon +\rho \left( \boldsymbol{A}\right) \bigr )^k}\ =\ \lim _{k\rightarrow \infty }\left\| {\dfrac{\boldsymbol{A}^k}{\bigl (\varepsilon +\rho \left( \boldsymbol{A}\right) \bigr )^k}}\right\| \ =\ 0\ <\ 1\. $$

因此，存在一个整数 $k_0$，使得对于所有 $k\geqq k_0$

$$ \left\| {\boldsymbol{A}^k}\right\| \ <\ \bigl (\varepsilon +\rho \left( \boldsymbol{A}\right) \bigr )^k\!, $$

从而我们有

$$ \rho \left( \boldsymbol{A}\right) \ \leqq \ \left\| {\boldsymbol{A}^k}\right\| ^{1/k}\ <\ \varepsilon +\rho \left( \boldsymbol{A}\right) \!. $$

由于 $\varepsilon >0$ 是任意的，因此可得 $\displaystyle {\lim _{k\rightarrow \infty }\left\| {\boldsymbol{A}^k}\right\| ^{1/k}\ =\ \rho \left( \boldsymbol{A}\right) }$。^(¹⁰⁷)        $\blacksquare$

以下程序随机生成一个 3 阶方阵，并观察盖尔范德公式的收敛性（图 8.8）。

**程序：** `gelfand.py`

![](img/524968_1_En_8_Figu_HTML.png)
![](img/524968_1_En_8_Fig8_HTML.png)

**图 8.8** 盖尔范德公式

图 8.7 和图 8.8 中收敛性的表现形式因所选种子的不同而有所差异。

**练习 8.3**

尝试更改程序 `norm.py` 和 `gelfand.py` 中的种子，并观察收敛性。

## 8.5 佩龙-弗罗贝尼乌斯定理

对于实向量 $\boldsymbol{x}=\left( x_1,\,x_2,\,\dots ,\, x_n\right) \!,\, \boldsymbol{y}=\left( y_1,\,y_2,\,\dots ,\, y_n\right) \in \mathbb {R}^n$，我们定义以下不等式：

$$
\begin{array}{rcl}
\boldsymbol{x}\ \geqq \ \boldsymbol{y}&{}{\mathop {\Leftrightarrow }\limits ^\textrm{def}}&{}x_i\geqq y_i\ \text {对所有}\ i,\\
\boldsymbol{x}\ \ge \ \boldsymbol{y}&{}{\mathop {\Leftrightarrow }\limits ^\textrm{def}}&{}x_i\geqq y_i\ \text {对所有}\ i\ \text {且}\ x_i>y_i\ \text {对某个}\ i \ \ \Leftrightarrow \ \ \boldsymbol{x}\geqq \boldsymbol{y}\ \text {且}\ \boldsymbol{x}\not =\boldsymbol{y},\\
\boldsymbol{x}\ &>\ \boldsymbol{y}&{}{\mathop {\Leftrightarrow }\limits ^\textrm{def}}&{}x_i>y_i\ \text {对所有}\ i.
\end{array}
$$

**引理 8.1**

若 $\boldsymbol{x}>\boldsymbol{y}\ge \boldsymbol{0}$，则存在 $\varepsilon >0$ 使得 $\boldsymbol{x}>\left( 1+\varepsilon \right) \boldsymbol{y}$。

**证明**

对于每个 $i$，因为 $x_i>y_i = \displaystyle {\lim _{\varepsilon \rightarrow 0}(1+\varepsilon )y_i}$，所以存在 $\varepsilon _i > 0$ 使得 $x_i>(1+\varepsilon _i)y_i$。令 $\displaystyle {\varepsilon = \min _{1\leqq i\leqq n}\varepsilon _i}$，我们得到所需的不等式。        $\blacksquare$

对于 $\boldsymbol{x}=\left( x_1,\,x_2,\,\dots ,\, x_n\right) \in \mathbb {C}^n$，我们定义 $\left| \boldsymbol{x}\right|$ 为 $\bigl (\left| x_1\right| ,\,\left| x_2\right| ,\,\dots ,\, \left| x_n\right| \bigr )$。

**引理 8.2**

对于一个非零复向量 $\boldsymbol{x} \ne \boldsymbol{0}$ 和一个正实向量 $\boldsymbol{y}>\boldsymbol{0}$，如果 $\left\langle {\boldsymbol{y}}\bigm |{\left| \boldsymbol{x}\right| }\right\rangle \ =\ \bigl |\left\langle {\boldsymbol{y}}\bigm |{\boldsymbol{x}}\right\rangle \bigr |$，则存在 $c\in \mathbb {C}\setminus \{0\}$ 使得 $c\boldsymbol{x}\ge \boldsymbol{0}$。



证明：设 $\boldsymbol{x}=\left( x_1,x_2,\dots ,x_n\right)$ 和 $\boldsymbol{y}=\left( y_1,y_2,\dots ,y_n\right)$。根据假设，$y_1, y_2, \dots y_n$ 均为正数，且 $\sum _{i=1}^ny_i\left| x_i\right| \ =\ \bigg |\sum _{i=1}^ny_ix_i\bigg |$。
两边平方，得到 $\sum _{i=1}^n\sum _{j=1}^ny_iy_j\left| x_i\right| \left| x_j\right| \ =\ \sum _{i=1}^n\sum _{j=1}^ny_iy_jx_i\overline{x_j}$，即 $\sum _{i=1}^n\sum _{j=1}^ny_iy_j\left( \left| x_i\overline{x_j}\right| -x_i\overline{x_j}\right) \ =\ 0$。
由于 $y_iy_j>0$ 且 $\textrm{Re}\left( \left| x_i\overline{x_j}\right| -x_i\overline{x_j}\right) \geqq 0$，我们发现对于每个 $i$, $j$，有 $\textrm{Re}\left( \left| x_i\overline{x_j}\right| -x_i\overline{x_j}\right) = 0$。一般而言，对于 $z\in \mathbb {C}$，$\textrm{Re}\left( \left| z\right| -z\right) =0$ 当且仅当 $z$ 是一个非负实数。因此，对于所有 $i$, $j$，我们有 $x_i\overline{x_j}\geqq 0$。选取一个非零的 $x_j$ 并令 $c=\overline{x_j}$，则我们得到 $c\boldsymbol{x}\ge \boldsymbol{0}$。$\blacksquare$

定理 8.2（Perron–Frobenius 定理）对于一个正矩阵 $\boldsymbol{A}$，以下断言成立：

1.  $\boldsymbol{A}$ 的谱半径 $\rho \left( \boldsymbol{A}\right)$ 为正数，并且是 $\boldsymbol{A}$ 的一个特征值，同时可以取到与之关联的正特征向量 $\boldsymbol{x} > 0$。
2.  $\boldsymbol{A}$ 的所有特征值中，除 $\rho \left( \boldsymbol{A}\right)$ 外，其余特征值的绝对值均小于 $\rho \left( \boldsymbol{A}\right)$。
3.  特征值 $\rho \left( \boldsymbol{A}\right)$ 的重数为 1。

证明：设 $\lambda$ 是 $\boldsymbol{A}$ 的一个特征值，满足 $\left| \lambda \right| =\rho \left( \boldsymbol{A}\right)$，且 $\boldsymbol{x}=\left( x_1,\,x_2,\,\dots ,\,x_n\right)$ 是与之关联的特征向量。设 $a_{ij}$ 为 $A$ 的 ($i$, $j$) 元素。对于每个 $i$，我们有
$$
\begin{aligned} \text {the }i\text {-th element of }\boldsymbol{A}\left| \boldsymbol{x}\right| = & {} \sum _{j=1}^na_{ij}\left| x_j\right| \ =\ \sum _{j=1}^n\left| a_{ij}x_j\right| \ \geqq \ \bigg |\sum _{j=1}^na_{ij}x_j\bigg |\\ = & {} \left| \text {the }i\text {-th element of }\boldsymbol{Ax}\right| \ =\ \left| \lambda x_i\right| \ =\ \rho \left( \boldsymbol{A}\right) \left| x_i\right| \\ = & {} \text {the }i\text {-th element of }\rho \left( \boldsymbol{A}\right) \left| \boldsymbol{x}\right| . \qquad \cdots \qquad (**) \end{aligned}
$$
因此我们有不等式 $\boldsymbol{A}\left| \boldsymbol{x}\right| \ \geqq \ \rho \left( \boldsymbol{A}\right) \left| \boldsymbol{x}\right|$。为了导出矛盾，假设等式不成立，即 $\boldsymbol{A}\left| \boldsymbol{x}\right| \ \ge \ \rho \left( \boldsymbol{A}\right) \left| \boldsymbol{x}\right| \!$。
在两边作用正矩阵 $\boldsymbol{A}$，我们得到 $\boldsymbol{A}²\left| \boldsymbol{x}\right| \ >\ \rho \left( \boldsymbol{A}\right) \boldsymbol{A}\left| \boldsymbol{x}\right| \!$。
因此，根据引理 8.1，存在 $\varepsilon >0$ 使得 $\boldsymbol{A}²\left| \boldsymbol{x}\right| \ >\ \left( 1+\varepsilon \right) \rho \left( \boldsymbol{A}\right) \boldsymbol{A}\left| \boldsymbol{x}\right| \!$。
再次在两边作用 $\boldsymbol{A}$，我们得到 $\boldsymbol{A}³\left| \boldsymbol{x}\right| \ >\ \left( 1+\varepsilon \right) \rho \left( \boldsymbol{A}\right) \boldsymbol{A}²\left| \boldsymbol{x}\right| \ >\ \bigl (\left( 1+\varepsilon \right) \rho \left( \boldsymbol{A}\right) \bigr )²\boldsymbol{A}\left| \boldsymbol{x}\right| \!$。
重复此操作，对于所有 $k \geqq 2$，得到 $\boldsymbol{A}^{k+1}\left| \boldsymbol{x}\right| \ >\ \bigl (\left( 1+\varepsilon \right) \rho \left( \boldsymbol{A}\right) \bigr )^k\boldsymbol{A}\left| \boldsymbol{x}\right|$。在 $\mathbb {R}^n$ 上取范数，我们有
![](img/524968_1_En_8_Equ71_HTML.png)
由于 $\boldsymbol{A}\left| \boldsymbol{x}\right| \not =\boldsymbol{0}$，我们得到 $\left\| {\boldsymbol{A}^k}\right\| ^{1/k}\ >\ \left( 1+\varepsilon \right) \rho \left( \boldsymbol{A}\right) \!$。
当 $k\rightarrow \infty$ 时，根据盖尔范德公式，左边收敛到 $\rho \left( \boldsymbol{A}\right)$。这导致矛盾。



因此，我们得到 ![$$\boldsymbol{A}\left| \boldsymbol{x}\right| =\rho \left( \boldsymbol{A}\right) \left| \boldsymbol{x}\right| $$](img/524968_1_En_8_Chapter_TeX_IEq506.png)，并且 ![$$\rho (\boldsymbol{A})$$](img/524968_1_En_8_Chapter_TeX_IEq507.png) 是 ![$$\boldsymbol{A}$$](img/524968_1_En_8_Chapter_TeX_IEq508.png) 的一个特征值，其对应的特征向量为 ![$$|\boldsymbol{x}|$$](img/524968_1_En_8_Chapter_TeX_IEq509.png)。此外，由于 ![$$\boldsymbol{A}$$](img/524968_1_En_8_Chapter_TeX_IEq510.png) 是正的且 ![$$\left| \boldsymbol{x}\right| \ge \boldsymbol{0}$$](img/524968_1_En_8_Chapter_TeX_IEq511.png)，我们看到 ![$$\boldsymbol{A}\left| \boldsymbol{x}\right| &gt;\boldsymbol{0}$$](img/524968_1_En_8_Chapter_TeX_IEq512.png)。由此可得 ![$$\rho \left( \boldsymbol{A}\right) &gt;0$$](img/524968_1_En_8_Chapter_TeX_IEq513.png) 且 ![$$\left| \boldsymbol{x}\right| &gt;\boldsymbol{0}$$](img/524968_1_En_8_Chapter_TeX_IEq514.png)。因此，断言 1 得证。



由于 `$$` 两边相等，所有项都由等号连接，我们有
$$ \left\langle {\boldsymbol{a}_i}\bigm |{|\boldsymbol{x}|}\right\rangle \ =\ \sum _{j=1}^na_{ij}\left| x_j\right| \ =\ \bigg |\sum _{j=1}^na_{ij}x_j\bigg |\ =\ \left| \left\langle {\boldsymbol{a}_i}\bigm |{\boldsymbol{x}}\right\rangle \right| \!, $$
其中 `$$\boldsymbol{a}_i$$` 是 *A* 的第 *i* 个行向量。因此，根据引理 8.2，存在 `$$c\in \mathbb {C}\setminus \{0\}$$` 使得 `$$c\boldsymbol{x}\ge \boldsymbol{0}$$`。由 `$$\boldsymbol{A}$$` 的正性，我们有
$$ \lambda \left( c\boldsymbol{x}\right) \ =\ \boldsymbol{A}\left( c\boldsymbol{x}\right) \ &gt;\ 0, $$
因此 `$$\lambda &gt;0$$`。由于 `$$\left| \lambda \right| =\rho \left( \boldsymbol{A}\right) $$`，可得 `$$\lambda =\rho \left( \boldsymbol{A}\right) $$`。也就是说，`$$\rho (\boldsymbol{A})$$` 是 `$$\boldsymbol{A}$$` 的唯一一个绝对值等于 `$$\rho (\boldsymbol{A})$$` 的特征值，断言 2 得证。

最后，我们来证明断言 3。首先，我们证明特征值 `$$\lambda =\rho \left( \boldsymbol{A}\right) $$` 对应的特征空间 `$$W_\lambda $$` 是一维的。由 1 我们有 `$$\boldsymbol{x} \in W_\lambda $$` 且 `$$\boldsymbol{x}&gt;\boldsymbol{0}$$`。假设存在另一个 `$$\boldsymbol{y} \in W_\lambda $$`，它与 `$$\boldsymbol{x}$$` 线性无关。那么，与 2 中相同的讨论，存在 `$$c\in \mathbb {C}\setminus \{0\}$$` 使得 `$$c\boldsymbol{y}\ge \boldsymbol{0}$$`。对于实数 `$$t\geqq 0$$`，令 `$$\boldsymbol{z}(t) = \boldsymbol{x}-tc\boldsymbol{y}$$`。由于 `$$\boldsymbol{z}(0) = \boldsymbol{x} &gt; 0$$` 且 `$$\boldsymbol{x}$$` 不是 `$$c\boldsymbol{y}$$` 的标量倍数，我们可以选择 *t* 使得 `$$\boldsymbol{z}(t) \ge \boldsymbol{0}$$` 且 `$$\boldsymbol{z}(t)$$` 至少有一个分量为 0。因为 `$$\boldsymbol{z}(t) \in W_\lambda $$` 且 `$$\boldsymbol{A}$$` 是正的，我们有
$$ \lambda \boldsymbol{z}(t) = \boldsymbol{Az}(t) &gt; 0\. $$
于是，我们得到 `$$\boldsymbol{z}(t) &gt; \boldsymbol{0}$$`，但这与 *t* 的选择矛盾，因此我们证明了特征空间是一维的。

接下来，假设广义特征空间的维数大于 1，那么我们将有
$$ \left\{ \boldsymbol{0}\right\} \ \subsetneqq \ W_\lambda \ =\ \textrm{kernel}\left( \boldsymbol{A}-\lambda \boldsymbol{I}\right) \ \subsetneqq \ \textrm{kernel}\left( \left( \boldsymbol{A}-\lambda \boldsymbol{I}\right) ²\right) \!. $$
因此，存在 `$$\boldsymbol{v}$$` 满足 `$$\boldsymbol{0}\not =\boldsymbol{v} \in W_\lambda $$` 和 `$$\boldsymbol{u} \in \textrm{kernel}\big (\left( \boldsymbol{A}-\lambda \boldsymbol{I}\right) ²\big )$$` 使得 `$$\left( \boldsymbol{A}-\lambda \boldsymbol{I}\right) \boldsymbol{u}=\boldsymbol{v}$$`。我们可以假设 `$$\boldsymbol{v}&gt;\boldsymbol{0}$$`，因为 `$$W_\lambda $$` 是一维的。另一方面，由于 `$$\boldsymbol{A}^\textrm{T}$$` 也是一个正矩阵，它有特征值 `$$\mu =\rho \left( \boldsymbol{A}^\textrm{T}\right) $$` 和一个与之关联的特征向量 `$$\boldsymbol{w}&gt;0$$`。我们有
$$ \lambda \left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle \ =\ \left\langle {\lambda \boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle \ =\ \left\langle {\boldsymbol{Av}}\bigm |{\boldsymbol{w}}\right\rangle \ =\ \left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{A}^\textrm{T}\boldsymbol{w}}\right\rangle \ =\ \left\langle {\boldsymbol{v}}\bigm |{\mu \boldsymbol{w}}\right\rangle \ =\ \mu \left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle \!. $$
这里 `$$\left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle &gt;0$$`，因为 `$$\boldsymbol{v} &gt; 0$$` 且 `$$\boldsymbol{w} &gt; 0$$`，所以我们得到 `$$\mu =\lambda $$`。由于 `$$\boldsymbol{Au}=\lambda \boldsymbol{u}+\boldsymbol{v}$$`，两边与 `$$\boldsymbol{w}$$` 取内积，我们有
$$ \left\langle {\boldsymbol{Au}}\bigm |{\boldsymbol{w}}\right\rangle \ =\ \left\langle {\lambda \boldsymbol{u}+\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle \ = \ \lambda \left\langle {\boldsymbol{u}}\bigm |{\boldsymbol{w}}\right\rangle + \left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle \!. $$
进一步，由于
$$ \left\langle {\boldsymbol{Au}}\bigm |{\boldsymbol{w}}\right\rangle = \left\langle {\boldsymbol{u}}\bigm |{\boldsymbol{A}^\textrm{T}\boldsymbol{w}}\right\rangle = \left\langle {\boldsymbol{u}}\bigm |{\lambda \boldsymbol{w}}\right\rangle = \lambda \left\langle {\boldsymbol{u}}\bigm |{\boldsymbol{w}}\right\rangle \!, $$
我们得到 `$$\left\langle {\boldsymbol{v}}\bigm |{\boldsymbol{w}}\right\rangle =0$$`，这是一个矛盾。



![$$\blacksquare $$](img/524968_1_En_8_Chapter_TeX_IEq561.png)

我们称定理中的 ![$$\lambda = \rho (\boldsymbol{A})$$](img/524968_1_En_8_Chapter_TeX_IEq562.png) 为矩阵 ![$$\boldsymbol{A}$$](img/524968_1_En_8_Chapter_TeX_IEq563.png) 的 *Perron–Frobenius 特征值*。

### 练习 8.4

设 ![$$\boldsymbol{A}$$](img/524968_1_En_8_Chapter_TeX_IEq564.png) 是一个所有元素均为 1 的 *n* 阶方阵。求 ![$$\boldsymbol{A}$$](img/524968_1_En_8_Chapter_TeX_IEq565.png) 的 Perron–Frobenius 特征值及其对应的一个正特征向量。

脚注 12345© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可。2023M. Tsukada 等。《Python 线性代数》Springer 数学与技术本科生教材[`doi.org/10.1007/978-981-99-2951-1_9`](https://doi.org/10.1007/978-981-99-2951-1_9)

# 9. 动力系统

Makoto Tsukada^(1  ), Yuji Kobayashi^(2  ), Hiroshi Kaneko^(2  ), Sin-Ei Takahasi^(2  ), Kiyoshi Shirayanagi^(3  ) and Masato Noguchi^(3  )(1)东邦大学信息科学系，日本千叶县船桥市(2)数学与游戏实验室，日本千叶县船桥市(3)东邦大学信息科学系，日本千叶县船桥市 Makoto Tsukada（通讯作者）Email: tsukada@is.sci.toho-u.ac.jpYuji KobayashiEmail: kobayasi@is.sci.toho-u.ac.jpHiroshi KanekoEmail: kaneko@is.sci.toho-u.ac.jpSin-Ei TakahasiEmail: sin_ei1@yahoo.co.jpKiyoshi ShirayanagiEmail: kiyoshi.shirayanagi@is.sci.toho-u.ac.jpMasato NoguchiEmail: masato.noguchi@is.sci.toho-u.ac.jp

## 摘要

动力系统是关于随时间变化的变量的数学模型。在本章中，我们考虑由线性微分方程表示的系统，其中变量在连续变化的时间上确定性地变化，以及马尔可夫链，其中变量在离散变化的时间上随机变化。在研究这些系统时，我们迄今所学的线性代数理论将发挥重要作用。

通过计算机模拟进行可视化是阐明动力系统行为的重要工具。有许多有趣的例子作为 Python 问题被处理，我们将在本章中介绍其中一些。

第 9 章和第 10 章侧重于应用。建议读者尝试通过改变本书中提供的 Python 代码的参数，观察执行结果如何变化。此外，尝试改进代码并重新编写程序，以模拟更复杂的模型或分析自己的数据。

让我们开始线性代数的应用实践。

## 9.1 向量（矩阵）值函数的微分



设 $I \subseteq \mathbb {R}$ 为一个区间，并令 $\boldsymbol{x}\left( t\right) =\bigl (x_1\left( t\right) \!,x_2\left( t\right) \!,\dots ,x_n\left( t\right) \bigr )$ 为一个 *n* 元组，其分量是定义在 $t \in I$ 上、取值于 $\mathbb {K}$ 的函数，即对每个 $t \in I$，$\boldsymbol{x}\left( t\right) $ 是 $\mathbb {K}^n$ 中的一个向量。向量值函数 $\boldsymbol{x}\left( t\right) $ 在 $t = t_0$ 处被称为 *可微的*，如果存在 $\boldsymbol{y} = (y_1,y_2,\dots ,y_n) \in \mathbb {K}^n$ 使得
$$ \lim _{\Delta t\rightarrow 0}\left\| {\dfrac{\boldsymbol{x}\left( t_0+\Delta t\right) -\boldsymbol{x}\left( t_0\right) }{\Delta t}-\boldsymbol{y}}\right\| \ =\ 0\. \qquad \qquad \cdots \qquad (*) $$
该极限 $\boldsymbol{y}$ 被称为 $\boldsymbol{x}\left( t\right) $ 在 $t_0$ 处的 *微分*，并记作 $\dfrac{d}{dt}\boldsymbol{x}\left( t_0\right) $。如果 $\boldsymbol{x}\left( t\right) $ 在每个 $t \in I$ 处都可微，则称其在 *I* 上可微，且 $\dfrac{d}{dt}\boldsymbol{x}\left( t\right) $ 也是一个向量值函数。它被称为 $\boldsymbol{x}\left( t\right) $ 的 *导数*（*导函数*），并记作 $\dfrac{d}{dt}\boldsymbol{x}$ 或简写为 $\boldsymbol{x}'$。

根据第 5.​6 节的讨论，$(*)$ 成立当且仅当
$$ \lim _{\Delta t\rightarrow 0}\Big |\dfrac{x_i\left( t_0+\Delta t\right) -x_i\left( t_0\right) }{\Delta t}-y_{i}\Big |\ =\ 0 $$
对每个 $i = 1, 2, \dots , n$ 成立。因此，$\boldsymbol{x}$ 在 $t_0$ 处（在 *I* 上）可微当且仅当每个 $x_i(t)$ 在 $t_0$ 处（在 *I* 上）可微，且导数 $\boldsymbol{x}'$ 由下式给出
$$ \boldsymbol{x}'\left( t\right) \ =\ \bigl (x'_1\left( t\right) \!,\, x'_2\left( t\right) \!,\, \dots ,\, x'_n\left( t\right) \bigr ), $$
其中 $x'_i$ 是 $x_i$（$i = 1,2,\dots ,n$）的普通导数。

将 $\boldsymbol{x}$ 映射到 $\boldsymbol{x}'$ 的映射是从 *I* 上所有可微向量值函数的空间到 *I* 上所有向量值函数的空间的一个线性映射。事实上，对于 *I* 上的可微函数 $\boldsymbol{x}, \boldsymbol{y}$ 和 $a, b\in \mathbb {K}$，有
$$ \dfrac{d}{dt}\left( a\boldsymbol{x}+b\boldsymbol{y}\right) \ =\ a\dfrac{d}{dt}\boldsymbol{x}+b\dfrac{d}{dt}\boldsymbol{y} $$
成立。我们称此映射为 *微分算子*，并记作 $\dfrac{d}{dt}$。此外，$\dfrac{d}{dt}$ 与一个 $m\times n$ 实矩阵 $\boldsymbol{A}$ 可交换，即对于 *I* 上的任何可微向量值函数 $\boldsymbol{x}$ ^(¹⁰⁸)，有
$$ \dfrac{d}{dt}\boldsymbol{Ax}\ =\ \boldsymbol{A}\dfrac{d}{dt}\boldsymbol{x} $$
成立。特别地，对于任何向量 $\boldsymbol{a}\in \mathbb {K}^n$，我们有
$$ \dfrac{d}{dt}\left\langle {\boldsymbol{a}}\bigm |{\boldsymbol{x}\left( t\right) }\right\rangle \ =\ \bigl \langle {\boldsymbol{a}}\bigm |{\boldsymbol{x}'\left( t\right) }\bigr \rangle \quad \text {且}\quad \dfrac{d}{dt}\left\langle {\boldsymbol{x}\left( t\right) }\bigm |{\boldsymbol{a}}\right\rangle \ =\ \bigl \langle {\boldsymbol{x}'\left( t\right) }\bigm |{\boldsymbol{a}}\bigr \rangle . $$

同样，对于一个矩阵值函数
$$ \boldsymbol{X}\left( t\right) \ =\ \left[ \begin{array}{cccc} x_{11}\left( t\right) &{}x_{12}\left( t\right) &{}\cdots &{}x_{1n}\left( t\right) \\ x_{21}\left( t\right) &{}x_{22}\left( t\right) &{}\cdots &{}x_{2n}\left( t\right) \\ \vdots &{}\vdots &{}&{}\vdots \\ x_{m1}\left( t\right) &{}x_{m2}\left( t\right) &{}\cdots &{}x_{mn}\left( t\right) \\ \end{array} \right] $$
在 *I* 上，我们可以通过矩阵范数的极限以与上述相同的方式定义微分，并且我们有
$$ \dfrac{d}{dt}\boldsymbol{X}\left( t\right) \ =\ \boldsymbol{X}'\left( t\right) \ =\ \left[ \begin{array}{cccc} {x'_{11}}\left( t\right) &{}{x'_{12}}\left( t\right) &{}\cdots &{}{x'_{1n}}\left( t\right) \\ {x'_{21}}\left( t\right) &{}{x'_{22}}\left( t\right) &{}\cdots &{}{x'_{2n}}\left( t\right) \\ \vdots &{}\vdots &{}&{}\vdots \\[6pt] {x'_{m1}}\left( t\right) &{}{x'_{m2}}\left( t\right) &{}\cdots &{}{x'_{mn}}\left( t\right) \\ \end{array} \right] \!. $$

对于形状分别为 (*m*, *n*) 和 (*n*, *l*) 的可微矩阵值函数 $\boldsymbol{X}\left( t\right) $ 和 $\boldsymbol{Y}\left( t\right) $，我们有微分的乘积公式：
$$ \dfrac{d}{dt}\bigl (\boldsymbol{X}\left( t\right) \boldsymbol{Y}\left( t\right) \bigr )\ =\ \boldsymbol{X}'\left( t\right) \boldsymbol{Y}\left( t\right) +\boldsymbol{X}\left( t\right) \boldsymbol{Y}'\left( t\right) \!. $$

作为一个特例，对于可微向量值函数 $\boldsymbol{x}$ 和 $\boldsymbol{y}$，我们有
$$ \dfrac{d}{dt}\left\langle {\boldsymbol{x}\left( t\right) }\bigm |{\boldsymbol{y}\left( t\right) }\right\rangle \ =\ \left\langle {\boldsymbol{x}'\left( t\right) }\bigm |{\boldsymbol{y}\left( t\right) }\right\rangle +\left\langle {\boldsymbol{x}\left( t\right) }\bigm |{\boldsymbol{y}'\left( t\right) }\right\rangle . $$



## 9.2 牛顿运动方程

牛顿运动方程表达为“力 = 质量 × 加速度”。在此，我们考虑一个连接在弹簧一端的物体的运动（*简谐运动*）。如果弹簧被压缩，会产生指向伸长方向的力；如果被拉伸，则会产生指向压缩方向的力。将平衡位置设为原点，质量为 *m* 的物体在时间 *t* 位于 `x(t) ∈ ℝ` 时，受到的力为 `-kx(t)`（*k* 是弹簧常数）。时间 *t* 的速度 `v(t)` 由 `x(t)` 的导数 `x'(t)` 给出，加速度是 `v(t)` 的导数，因此运动方程变为 `-kx(t) = mv'(t)`。为简化起见，令 `k = m = 1`。于是我们得到联立微分方程：

```
x'(t) = v(t)
v'(t) = -x(t)
```

首先，让我们借助计算机进行数值求解。我们将使用一种称为 *欧拉方法* 的方法，它能给出微分方程的数值解。根据定义，

```
x'(t) = lim(Δt→0) [x(t+Δt) - x(t)] / Δt
v'(t) = lim(Δt→0) [v(t+Δt) - v(t)] / Δt
```

如果 `Δt` 足够小，我们可以认为即使没有表达式右侧的 `lim(Δt→0)`，等式也近似成立。因此，消去分母，我们得到

```
x(t+Δt) ≈ x(t) + v(t)Δt
v(t+Δt) ≈ v(t) - x(t)Δt
```

这被认为是泰勒展开的一阶近似。时间 0 的位置和速度给定为

```
x(0) = x₀
v(0) = v₀
```

它们是微分方程的 *初始值*。由递推公式确定的序列 `{xₖ}` 和 `{vₖ}`

```
xₖ = xₖ₋₁ + vₖ₋₁Δt
vₖ = vₖ₋₁ - xₖ₋₁Δt
```

近似于在 `t = 0, Δt, 2Δt, ...` 处采样的 `x(t)` 和 `v(t)`。

让我们用 VPython 制作一个三维动画。

**程序**：`newton.py`

**第 6 行**：设置代表 `Δt` 的 `dt` 值，并给出 `x` 和 `v` 的初始值。

**第 7–11 行**：执行动画的无限循环。在第 8 行，`rate(1 / dt)` 调整速度，使循环每秒执行 `1/Δt` 次。

图 9.1 简谐运动模拟

如果我们仔细观察动画（图 9.1），振幅随时间逐渐增大，这违反了物理学中的能量守恒定律。图 9.2（左、中、右）是通过在时间 *t* 上绘制点 `(x(t), v(t))` 制作的，`Δt` 分别为 0.1、0.01 和 0.001。当 `Δt` 的值趋近于 0 时，这些点描绘出接近圆形的轨迹。

图 9.2 位置与速度的轨迹（一阶近似）

如果我们使用二阶近似

```
x(t+Δt) ≈ x(t) + x'(t)/1! Δt + x''(t)/2! Δt²
        = x(t) + v(t)Δt - x(t)/2 Δt²
v(t+Δt) ≈ v(t) + v'(t)/1! Δt + v''(t)/2! Δt²
        = v(t) - x(t)Δt - v(t)/2 Δt²
```

我们得到图 9.3（`Δt = 0.1, 0.01, 0.001`，从左到右）。

图 9.3 位置与速度的轨迹（二阶近似）

以下程序绘制图 9.2 和图 9.3。

**程序**：`newton2.py`

**第 4–7 行**：使用泰勒展开的一阶近似更新位置 `x` 和速度 `v`。

**第 9–12 行**：使用泰勒展开的二阶近似更新 `x` 和 `v`。

**第 14 行**：选择一阶近似或二阶近似进行更新。

**第 15 行**：在 `dt` 中设置代表 `Δt` 的值。

**第 16 行**：将位置和速度的变化记录在列表 `path` 中。`(2.0, 0.0)` 是位置和速度初始值的配对。

**第 17–19 行**：对于从 0 到小于 500 的 `t`，以 `d` 为增量，将更新后的 `(x, v)` 追加到 `path`。



理论上，点 `$$\bigl (x\left( t\right) \!, v\left( t\right) \bigr )$$` 会描绘出一个精确的圆。让我们通过数学求解方程来验证这一点。我们的方程写作 `$$ \dfrac{d}{dt}\left[ \begin{array}{cccc} x\left( t\right) \\ v\left( t\right) \\ \end{array}\right] \ =\ A \left[ \begin{array}{cccc} x\left( t\right) \\ v\left( t\right) \\ \end{array}\right] $$`，其中矩阵 `$$A=\left[ \begin{array}{cccc} \,\phantom {-}0\,&{}\,1\,\\ -1&{}0 \end{array}\right] $$`。将 `A` 对角化为 ![](img/524968_1_En_9_Figc_HTML.png)，我们得到 `$$ V\ =\ \left[ \begin{array}{cccc} i&{}-i\\ 1&{}\phantom {-}1\\ \end{array}\right] \!,\qquad A\ =\ V\left[ \begin{array}{cccc} \,-i\,&{}\,0\,\\ \phantom {-}0&{}i\\ \end{array}\right] V^{-1}\!. $$`

因此，`$$ \dfrac{d}{dt}\left[ \begin{array}{cccc} x\left( t\right) \\ v\left( t\right) \\ \end{array}\right] \ =\ V\left[ \begin{array}{cccc} \,-i\,&{}\,0\,\\ \phantom {-}0&{}i\\ \end{array}\right] V^{-1}\left[ \begin{array}{cccc} x\left( t\right) \\ v\left( t\right) \end{array}\right] \!. $$`

从左边作用 `$$V^{-1}$$`，我们得到 `$$ \dfrac{d}{dt}V^{-1}\left[ \begin{array}{cccc} x\left( t\right) \\ v\left( t\right) \\ \end{array}\right] \ =\ \left[ \begin{array}{cccc} \,-i\,&{}\,0\,\\ \phantom {-}0&{}i\\ \end{array}\right] V^{-1}\left[ \begin{array}{cccc} x\left( t\right) \\ v\left( t\right) \\ \end{array}\right] $$`，这是因为 `$$V^{-1}$$` 和 `$$\dfrac{d}{dt}$$` 可交换。

令 `$$ \left[ \begin{array}{cccc} y\left( t\right) \\ w\left( t\right) \\ \end{array}\right] \ {\mathop {=}\limits ^\textrm{def}}\ V^{-1}\left[ \begin{array}{cccc} x\left( t\right) \\ v\left( t\right) \\ \end{array}\right] \!, $$`，则我们得到 `$$ \dfrac{d}{dt}\left[ \begin{array}{cccc} y\left( t\right) \\ w\left( t\right) \\ \end{array}\right] \ =\ \left[ \begin{array}{cccc} \,-i\,&{}\,0\,\\ \phantom {-}0&{}i\\ \end{array}\right] \left[ \begin{array}{cccc} y\left( t\right) \\ w\left( t\right) \\ \end{array}\right] \!, $$`，即 `$$ \left\{ \begin{array}{ccc} \dfrac{d}{dt}y\left( t\right) &{}=&{}-iy\left( t\right) \\[6pt] \dfrac{d}{dt}w\left( t\right) &{}=&{}\phantom {-}iw\left( t\right) \!. \end{array} \right. $$`

于是，我们得到两个独立的微分方程，其解为 `$$ \left\{ \begin{array}{ccc} y\left( t\right) &{}=&{}C_1e^{-it}\\ w\left( t\right) &{}=&{}C_2e^{it}, \end{array} \right. $$`，其中 `$$C_1$$` 和 `$$C_2$$` 是积分常数。

因为 `$$ V\left[ \begin{array}{cccc} y\left( t\right) \\ w\left( t\right) \\ \end{array}\right] \ =\ \left[ \begin{array}{cccc} x\left( t\right) \\ v\left( t\right) \\ \end{array}\right] \!, $$`，我们有 `$$ \left[ \begin{array}{cccc} x\left( t\right) \\ v\left( t\right) \\ \end{array}\right] \ =\ V\left[ \begin{array}{cccc} C_1e^{-it}\\ C_2e^{it\phantom {-}}\\ \end{array}\right] \ =\ \left[ \begin{array}{cccc} \,i\,&{}\,-i\,\\ 1&{}\phantom {-}1\\ \end{array}\right] \left[ \begin{array}{cccc} C_1e^{-it}\\ C_2e^{it\phantom {-}}\\ \end{array}\right] \ =\ \left[ \begin{array}{cccc} C_1ie^{-it}-C_2ie^{it}\\ C_1e^{-it}+C_2e^{it}\\ \end{array}\right] \!. $$`

让我们为初始值 `$$\left( x_0, v_0\right) = \left( 2,0\right) $$` 求积分常数。由 `$$ \left\{ \begin{array}{lcrcl} x\left( 0\right) &{}=&{}iC_1-iC_2&{}=&{}2\\ v\left( 0\right) &{}=&{}\phantom {i}C_1+\phantom {i}C_2&{}=&{}0, \end{array} \right. $$`，我们得到 `$$ \left\{ \begin{array}{ccc} C_1&{}=&{}-i\\ C_2&{}=&{}\phantom {-}i. \end{array} \right. $$`

因此，我们得到 `$$ \left\{ \begin{array}{lcrcl} x\left( t\right) &{}=&{}\phantom {-i}e^{-it}+\phantom {i}e^{it}&{}=&{}\phantom {-}2\cos t\\ v\left( t\right) &{}=&{}-ie^{-it}+ie^{it}&{}=&{}-2\sin t. \end{array} \right. $$` 这就是半径为 2 的圆的方程。

## 9.3 线性微分方程

在上一节中，我们考虑了一个特殊的微分方程，其解的轨迹随初始值的变化而变化。让我们用一个稍微更一般的微分方程来观察这个现象。



设 $\boldsymbol{A}$ 为 $n$ 阶方阵。我们考虑向量值函数 $\boldsymbol{x}:\mathbb {R}\rightarrow \mathbb {R}^n$ 的微分方程
$$ \boldsymbol{x}'\left( t\right) \ =\ \boldsymbol{Ax}\left( t\right) $$
这可以简写为 $\boldsymbol{x}'=\boldsymbol{Ax}$，并被称为*线性微分方程*。上一节中的微分方程是通过令 $\boldsymbol{x}:\mathbb {R} \rightarrow \mathbb {R}²$ 和 $\boldsymbol{A}=\left[ \begin{array}{cccc}\,\phantom {-}0\,&{}\,1\,\\ -1&{}0\\ \end{array}\right]$ 得到的。

与通常的指数函数类似，对于矩阵指数，我们有公式
$$ \dfrac{d}{dt}e^{t\boldsymbol{A}}\ =\ \boldsymbol{A}e^{t\boldsymbol{A}}. $$
事实上，我们看到
$$
\begin{aligned}
{} & {} \left\| {\dfrac{e^{\left( t+h\right) \boldsymbol{A}}-e^{t\boldsymbol{A}}}{h} - \boldsymbol{A}e^{t\boldsymbol{A}}}\right\| \ \leqq \ \left\| {e^{t\boldsymbol{A}}}\right\| \left\| {\dfrac{e^{h\boldsymbol{A}}-\boldsymbol{I}}{h}-\boldsymbol{A}}\right\| \ =\ \left\| {e^{t\boldsymbol{A}}}\right\| \dfrac{1}{\left| h\right| }\left\| {\sum _{k=2}^\infty \dfrac{\left( h\boldsymbol{A}\right) ^{k}}{k!}}\right\| \\
&\leqq &\left\| {e^{t\boldsymbol{A}}}\right\| \dfrac{1}{\left| h\right| }\sum _{k=2}^\infty \dfrac{\left| h\right| ^k\left\| {\boldsymbol{A}}\right\| ^{k}}{k!} \ = \ \left\| {e^{t\boldsymbol{A}}}\right\| \left( \dfrac{e^{\left| h\right| \left\| {\boldsymbol{A}}\right\| }-1}{\left| h\right| }-\left\| {\boldsymbol{A}}\right\| \right) \ \rightarrow \ 0\qquad (h\rightarrow 0).
\end{aligned}
$$

令 $\boldsymbol{y}\left( t\right) {\mathop {=}\limits ^\textrm{def}}e^{-t\boldsymbol{A}}\boldsymbol{x}\left( t\right)$，则根据乘积法则，我们有
$$ \boldsymbol{y}'\left( t\right) \ =\ \left( \dfrac{d}{dt}e^{-t\boldsymbol{A}}\right) \boldsymbol{x}\left( t\right) +e^{-t\boldsymbol{A}}\dfrac{d}{dt}\boldsymbol{x}\left( t\right) \ =\ -\boldsymbol{A}e^{-t\boldsymbol{A}}\boldsymbol{x}\left( t\right) +e^{-t\boldsymbol{A}}\boldsymbol{Ax}\left( t\right) \ =\ \boldsymbol{0}. $$
因此，$\boldsymbol{y}\left( t\right)$ 是一个常函数；$\boldsymbol{y}\left( t\right) =\boldsymbol{C}$，从而 $\boldsymbol{x}\left( t\right) = e^{t\boldsymbol{A}}\boldsymbol{C}.$ 如果 $\boldsymbol{x}\left( t\right)$ 的初值为 $\boldsymbol{x}_0$，那么 $\boldsymbol{x}_0 = \boldsymbol{x}\left( 0\right) = e^{0\boldsymbol{A}}\boldsymbol{C} = \boldsymbol{C}$。因此，微分方程的解由下式给出
$$ \boldsymbol{x}\left( t\right) \ =\ e^{t\boldsymbol{A}}\boldsymbol{x}_0\. $$

对于初值 $\boldsymbol{x}_0\in \mathbb {R}^n$，$\mathbb {R}^n$ 的子集 $\left\{ e^{t\boldsymbol{A}}\boldsymbol{x}_0\bigm |t\in \mathbb {R}\right\}$ 被称为微分方程 $\boldsymbol{x}'=\boldsymbol{Ax}$ 在*相空间* $\mathbb {R}^n$ 中解的*轨迹*或*轨道*。我们将观察一个 2 阶实矩阵 $\boldsymbol{A}$ 对应的微分方程 $\boldsymbol{x}'=\boldsymbol{Ax}$ 在 $\mathbb {R}²$ 中的解的轨迹。具有实系数的 $\boldsymbol{A}$ 的特征方程有两个不同的实根、一个实重根或两个共轭复根。相应地，$\boldsymbol{A}$ 的若尔当标准形属于以下形式之一：
$$ \boldsymbol{J}_1 = \left[ \begin{array}{cc} \lambda _1&{}0\\ 0&{}\lambda _2\\ \end{array}\right] \text {(}\lambda _1,\lambda _2\text {: 实数)},\quad \boldsymbol{J}_2 = \left[ \begin{array}{cc} \,\lambda \,&{}0\\ 1&{}\,\lambda \,\\ \end{array}\right] \text {(}\lambda \text {: 实数)},\quad \boldsymbol{J}_3 = \left[ \begin{array}{cc} \,\lambda \,&{}0\\ 0&{}\,\overline{\lambda }\,\\ \end{array}\right] \text {(}\lambda \text {: 复数)}. $$

当 $\boldsymbol{A}$ 等于或相似于这些矩阵之一时，我们使用均匀随机数 $x, y \in \left[ -1, 1\right]$ 生成 100 个初值 $\boldsymbol{x} _0 = \left( x, y\right)$。

(1) 情形 $\boldsymbol{A}=\boldsymbol{J}_1$：我们有
$$ e^{t\boldsymbol{A}}\ =\ \left[ \begin{array}{cc} e^{\lambda _1t}&{}0\\ 0&e^{\lambda _2t} \end{array}\right] \!. $$
图 9.4 显示了当 $\left( \lambda _1,\lambda _2\right) \ =\ \left( 1, 0\right)$、$\left( 1, 1\right)$、$\left( 1, 2\right)$ 和 $\left( 1,-1\right)$ 时（从左上到右下）的轨迹。

![图 9.4](img/524968_1_En_9_Fig4_HTML.png)

**图 9.4**

具有两个实特征值的 $\boldsymbol{A}$ 的轨迹



(2) 情形 `$\boldsymbol{A}=\boldsymbol{J}_2$`：对于一个若尔当块 `$\boldsymbol{X} = \left[ \begin{array}{cc} \,x\,&{}\,0\,\\ 1&{}x \end{array}\right] $`，其中 `$x \in \mathbb {R}$`，我们有 `$\boldsymbol{X}^n = \left[ \begin{array}{cc} x^n&{}0\\ nx^{n-1}&{}x^n \end{array}\right] $`。因此，我们看到 `$ e^{\boldsymbol{X}}\ =\ \sum _{n=0}^\infty \dfrac{X^n}{n!}\ =\ \sum _{n=0}^\infty \dfrac{1}{n!}\left[ \begin{array}{cc}x^n&{}0\\ nx^{n-1}&{}x^n\\ \end{array}\right] \ =\ \left[ \begin{array}{cc}\displaystyle {\sum _{n=0}^\infty \dfrac{x^n}{n!}}&{}0\\ \displaystyle {\sum _{n=1}^\infty \dfrac{x^{\left( n-1\right) }}{\left( n-1\right) !}}&{}\displaystyle {\sum _{n=0}^\infty \dfrac{x^n}{n!}}\\ \end{array}\right] \ =\ \left[ \begin{array}{cc}e^x&{}0\\ e^x&{}e^x\\ \end{array}\right] \!. $` `$t\boldsymbol{A}$` 的若尔当标准形是 `$\left[ \begin{array}{cc} \,t\lambda \,&{}0\\ 1&{}\,t\lambda \,\\ \end{array}\right] $`，因为 `$ \left[ \begin{array}{cc} \,t\lambda \,&{}0\\ t&{}\,t\lambda \,\\ \end{array}\right] \ =\ \dfrac{1}{t}\left[ \begin{array}{cc} \,1\,&{}\,0\,\\ 0&{}t\\ \end{array}\right] \left[ \begin{array}{cc} \,t\lambda \,&{}0\\ 1&{}\,t\lambda \,\\ \end{array}\right] \left[ \begin{array}{cc} \,t\,&{}\,0\,\\ 0&{}1\\ \end{array}\right] \!. $` 因此，利用练习 7.​13 中的等式，我们有 `$ e^{t\boldsymbol{A}}\ =\ \dfrac{1}{t}\left[ \begin{array}{cc} \,1\,&{}\,0\,\\ 0&{}t\\ \end{array}\right] \left[ \begin{array}{cc} \,e^{t\lambda }\,&{}0\\ e^{t\lambda }&{}\,e^{t\lambda }\,\\ \end{array}\right] \left[ \begin{array}{cc} \,t\,&{}\,0\,\\ 0&{}1\\ \end{array}\right] \ =\ \left[ \begin{array}{cc} \,e^{t\lambda }\,&{}0\\ te^{t\lambda }&{}\,e^{t\lambda }\,\\ \end{array}\right] \!. $` 图 9.5 展示了 `$\lambda =0$`（左）和 `$\lambda =1$`（右）时的轨迹。

![](img/524968_1_En_9_Fig5_HTML.png)

图 9.5

`$\boldsymbol{A}$` 不可对角化以及 `$\boldsymbol{A}$` 具有复特征值时的轨迹

(3) `$\boldsymbol{A}$` 相似于 `$\boldsymbol{J}_3$` 的情形：设 `$\boldsymbol{A} = \left[ \begin{array}{cc} a&{}b\\ \,-b\,&{}\,a\,\\ \end{array}\right] $` `$ (a,b\in \mathbb {R}, b\not =0) $`。那么，`$\boldsymbol{A} = \boldsymbol{V}^{-1}\boldsymbol{J}_3\boldsymbol{V}$`，其中 `$\boldsymbol{V}=\left[ \begin{array}{cc} \,1\,&{}\,-i\,\\ 1\,&{}i\\ \end{array}\right] $`，且 `$\lambda =a+bi$`。我们有 `$ \begin{array}{rcl} &{}&{}e^{t\boldsymbol{A}}\ =\ \boldsymbol{V}^{-1}e^{t\boldsymbol{J}_3}\boldsymbol{V}\ =\ \boldsymbol{V}^{-1}\left[ \begin{array}{cc} \,e^{t\lambda }\,&{}0\\ 0&{}\,e^{\overline{t\lambda }}\,\\ \end{array}\right] \boldsymbol{V}\\ &{}=&{}e^{at}\boldsymbol{V}^{-1}\left[ \begin{array}{cc} e^{ibt}&{}0\\ 0&{}e^{-ibt}\\ \end{array}\right] \boldsymbol{V}\ =\ e^{at}\left[ \begin{array}{rr} \cos \left( bt\right) \,&{}\,\sin \left( bt\right) \,\\ \,-\sin \left( bt\right) \,&{}\cos \left( bt\right) \\ \end{array}\right] \!. \end{array} $` 图 9.6 展示了 `$a=0,\,b=1$`（左）和 `$a=b=1$`（右）时的轨迹。

![](img/524968_1_En_9_Fig6_HTML.png)

图 9.6

`$\boldsymbol{A}$` 可对角化以及 `$\boldsymbol{A}$` 具有复特征值时的轨迹

下一个程序绘制相空间中的轨迹。

**程序**：`phasesp.py`

![](img/524968_1_En_9_Figd_HTML.png)

**第 5–7 行**：定义一个以 `$\lambda _1,\lambda _2$` 为参数的函数，返回矩阵值函数 `$t\mapsto e^{t\boldsymbol{J}_1}$`。

**第 9, 10 行**：定义一个以 `$\lambda $` 为参数的函数，返回矩阵值函数 `$t\mapsto e^{t\boldsymbol{J}_2}$`。

**第 12–14 行**：定义一个以 `a`, `b` 为参数的函数，返回矩阵值函数 `$t\mapsto e^{t\boldsymbol{A}}$`。

**第 16 行**：选择矩阵 `$\boldsymbol{B}\left( t\right) $`。

**第 17 行**：在 `$\left -1,1\right) \times \left[ -1,1\right) $` 中随机选择 100 个点。

**第 18 行**：`T` 是从 `$-10$` 开始，公差为 0.01，且各项小于 10 的等差数列的项列表。

**第 20 行**：对于每个 `$\boldsymbol{v} \in V$`，绘制 `$\boldsymbol{B}\left( t\right) \boldsymbol{v}$` 在 `t` 遍历 `T` 时的轨迹。

如第 [7.​4 节所述，SymPy 可以按我们的意愿计算矩阵的指数，但 NumPy 不能，因为如果我们将函数应用于矩阵，它执行的是逐元素计算。NumPy 中矩阵类的幂是通过矩阵乘积计算的，而数组的幂是逐元素计算的。

![](img/524968_1_En_9_Fige_HTML.png)

练习 9.1

设 `$\boldsymbol{A} = \begin{bmatrix} \,1\,&{}\,-2\,\\ 3 &{} \phantom {-}1 \end{bmatrix}$`。求解微分方程 `$x'(t) = \boldsymbol{A}\,x(t)$`，并绘制几个初始值下解的轨迹。



让我们考虑一个质量为 1 的物体在 $V = \mathbb {R}²$ 中的运动，该物体连接在两根弹簧 $S_1$ 和 $S_2$ 的末端，而弹簧的另一端是固定的。假设 $S_1$ 固定在 $\boldsymbol{p} = \left( 0,0\right) $，$S_2$ 固定在 $\boldsymbol{q} = \left( 2,0\right) $。位于 $\boldsymbol{x}\left( t\right) = \bigl (x_1\left( t\right) \!, x_2\left( t\right) \bigr ) \in V$ 的物体在时间 $t$ 时，从 $S_1$ 获得力 $-\boldsymbol{x}\left( t\right) $，从 $S_2$ 获得力 $\boldsymbol{q} -\boldsymbol{x}\left( t\right) $，这里假设两根弹簧的劲度系数均为 1。因此，总受力为 $\boldsymbol{q}-2\boldsymbol{x}\left( t\right) $，我们有
$$
\left\{ \begin{array}{ccl} \boldsymbol{x}'\left( t\right) &{}=&{}\boldsymbol{v}\left( t\right) \\ \boldsymbol{v}'\left( t\right) &{}=&{}\boldsymbol{q}-2\boldsymbol{x}\left( t\right) \!. \end{array}\right.
$$
令 $\boldsymbol{y}\left( t\right) {\mathop {=}\limits ^\textrm{def}}\boldsymbol{q}-2\boldsymbol{x}\left( t\right) $，则
$$
\left\{ \begin{array}{ccl} \boldsymbol{y}'\left( t\right) &{}=&{} -2\boldsymbol{x}'\left( t\right) \ =\ -2\boldsymbol{v}\left( t\right) \\ \boldsymbol{v}'\left( t\right) &{}=&{}\boldsymbol{y}\left( t\right) \!. \end{array}\right.
$$
这可以表示为
$$
\begin{bmatrix} \boldsymbol{y}'\left( t\right) \\ \boldsymbol{v}'\left( t\right) \end{bmatrix} \ =\ \boldsymbol{A} \begin{bmatrix} \boldsymbol{y}\left( t\right) \\ \boldsymbol{v}\left( t\right) \end{bmatrix} \quad \text {其中}\quad \boldsymbol{A}\ =\ \begin{bmatrix} \,0\, &{}\,-2\,\\ 1 &{} \phantom {-}0 \end{bmatrix}\!,
$$
这是一个 4 维的线性微分方程，因为 $\boldsymbol{y}\left( t\right) $ 和 $\boldsymbol{v}\left( t\right) $ 是二维向量。$\boldsymbol{A}$ 有两个特征值 $i\sqrt{2}$ 和 $-i\sqrt{2}$，对应的特征向量分别为 $\bigl (i\sqrt{2}, 1\bigr )$ 和 $\bigl (-i\sqrt{2}, 1\bigr )$。因此，$\boldsymbol{A}$ 可以对角化为
$$
\boldsymbol{V}^{-1}\boldsymbol{AV}\ =\ \textbf{diag}\,\bigl (i\sqrt{2},\,- i\sqrt{2}\bigr )
$$
其中变换矩阵为
$$
\boldsymbol{V}\ =\ \left[ \begin{array}{cc} i\sqrt{2}\,&{}\,-i\sqrt{2}\\ 1&{}1\\ \end{array}\right] \!.
$$
令
$$
\left[ \begin{array}{r} \boldsymbol{z}\left( t\right) \\ \boldsymbol{w}\left( t\right) \\ \end{array}\right] \ =\ \boldsymbol{V}^{-1} \left[ \begin{array}{rr} \boldsymbol{y}\left( t\right) \\ \boldsymbol{v}\left( t\right) \\ \end{array}\right] \ =\ \frac{1}{2i\sqrt{2}} \left[ \begin{array} {cc}\,\phantom {-}1\,&{}\,i\sqrt{2}\,\\ -1&{}i\sqrt{2}\\ \end{array}\right] \left[ \begin{array}{r} \boldsymbol{y}\left( t\right) \\ \boldsymbol{v}\left( t\right) \\ \end{array}\right] \ =\ \frac{1}{2i\sqrt{2}}\left[ \begin{array}{r} \boldsymbol{y}\left( t\right) +i\sqrt{2}\boldsymbol{v}\left( t\right) \\ -\boldsymbol{y}\left( t\right) +i\sqrt{2}\boldsymbol{v}\left( t\right) \\ \end{array}\right] \!,
$$
则
$$
\left[ \begin{array}{r} \boldsymbol{z}'\left( t\right) \\ \boldsymbol{w}'\left( t\right) \\ \end{array}\right] \,=\,\boldsymbol{V}^{-1}\left[ \begin{array}{r} \boldsymbol{y}'\left( t\right) \\ \boldsymbol{v}'\left( t\right) \\ \end{array}\right] \,=\,\boldsymbol{V}^{-1}\boldsymbol{AVV}^{-1} \left[ \begin{array}{r} \boldsymbol{y}\left( t\right) \\ \boldsymbol{v}\left( t\right) \\ \end{array}\right] \,=\,\left[ \begin{array}{rr} i\sqrt{2}&{} 0\\ 0 &{}-i\sqrt{2}\\ \end{array}\right] \left[ \begin{array}{r} \boldsymbol{z}\left( t\right) \\ \boldsymbol{w}\left( t\right) \\ \end{array}\right] \,=\,\left[ \begin{array}{r} i\sqrt{2}\boldsymbol{z}\left( t\right) \\ -i\sqrt{2}\boldsymbol{w}\left( t\right) \\ \end{array}\right] \!.
$$
其解为
$$
\left\{ \begin{array}{ccc} \boldsymbol{z}\left( t\right) &{}=&{} e^{i\sqrt{2}t}\boldsymbol{z}\left( 0\right) \\ \boldsymbol{w}\left( t\right) &{}=&{} e^{-i\sqrt{2}t}\boldsymbol{w}\left( 0\right) \!. \end{array}\right.
$$
因此，
$$
\left[ \begin{array}{r} \boldsymbol{y}\left( t\right) \\ \boldsymbol{v}\left( t\right) \\ \end{array}\right] \ =\ \boldsymbol{V}\left[ \begin{array}{r} \boldsymbol{z}\left( t\right) \\ \boldsymbol{w}\left( t\right) \\ \end{array}\right] \ =\ \left[ \begin{array}{c} i\sqrt{2}\left( e^{i\sqrt{2} t}\boldsymbol{z}\left( 0\right) - e^{-i\sqrt{2} t}\boldsymbol{w}\left( 0\right) \right) \\ e^{i\sqrt{2} t}\boldsymbol{z}\left( 0\right) + e^{-i\sqrt{2} t}\boldsymbol{w}\left( 0\right) \\ \end{array}\right] \!.
$$
例如，选择初始值 $\boldsymbol{x}\left( 0\right) = \left( 1,\, \dfrac{1}{2}\right) $ 和 $\boldsymbol{v}\left( 0\right) = \left( 1,\, \dfrac{1}{2}\right) $，则我们有
$$
\left\{ \begin{array}{ccccc} \boldsymbol{y}\left( 0\right) &{}=&{}\boldsymbol{q}-2\boldsymbol{x}\left( 0\right) &{}=&{}\left( 0, -1\right) \!, \\[6pt] \boldsymbol{z}\left( 0\right) &{}=&{}\dfrac{1}{2i\sqrt{2}}\left( \boldsymbol{y}\left( 0\right) +i\sqrt{2}\boldsymbol{v}\left( 0\right) \right) &{}=&{} \dfrac{1}{4}\left( 2, 1+i\sqrt{2}\right) \!,\\[12pt] \boldsymbol{w}\left( 0\right) &{}=&{}\dfrac{1}{2i\sqrt{2}}\left( -\boldsymbol{y}\left( 0\right) +i\sqrt{2}\boldsymbol{v}\left( 0\right) \right) &{}=&{}\dfrac{1}{4}\left( 2, 1-i\sqrt{2}\right) \!. \end{array} \right.
$$
于是，我们得到
$$
\begin{aligned} \boldsymbol{x}\left( t\right) = & {} \dfrac{\boldsymbol{q} - \boldsymbol{y}\left( t\right) }{2}\ \ =\ \ \left( 1 + \dfrac{i e^{-i\sqrt{2} t}- i e^{i\sqrt{2} t}}{2\sqrt{2}},\, \dfrac{\left( i + \sqrt{2}\right) e^{-i\sqrt{2} t} + \left( -i + \sqrt{2}\right) e^{i\sqrt{2} t}}{4 \sqrt{2}}\right) \\ = & {} \left( 1 + \dfrac{\sin {\sqrt{2}t}}{\sqrt{2}},\,\dfrac{\sqrt{2}\cos {\sqrt{2}t} + \sin {\sqrt{2}t}}{2\sqrt{2}}\right) \!. \end{aligned}
$$
最后一个等式是利用欧拉公式（第 1.​2 节）推导出来的。$\boldsymbol{x}(t)$ 的轨迹形成一个椭圆（图 9.7）。

![](img/524968_1_En_9_Fig7_HTML.png)



图 9.7

连接两个弹簧的物体的轨迹

### 练习 9.2

1.  (1)

    使用欧拉法求解上述相同问题，并将近似解与上述精确解进行比较。

2.  (2)

    研究在 `$\mathbb {R}³$` 中连接三个或更多弹簧的物体的运动。

## 9.4 马尔可夫链的平稳状态

天体的运动可以被精确地预知其过去和未来，因为它受微分方程支配。另一方面，台风的路径只能被不准确地预测。我们只能从概率上知道它可能的位置。让我们考虑一个由这种概率主导的系统的最简单模型。设 `$\Omega =\left\{ \omega _1,\,\omega _2,\,\dots ,\,\omega _n\right\} $` 是一个有限集，其元素称为*状态*。我们考虑一个系统，其中状态 `$\omega _i$` 随时间 `$t = 0,1,2, ... $` 随机地变化为 `$\omega _{i_0},\,\omega _{i_1},\,\omega _{i_2},\,\dots $`。在时间 *t* 的状态 `$\omega _j$` 在下一个时间 `$t + 1$` 以概率 `$P\left( \omega _i\bigm |\omega _j\right) $` 变化为 `$\omega _i$`，该概率仅由当前状态 `$\omega _j $` 和下一个状态 `$\omega _i$` 决定，与时间 *t* 无关，也与 *t* 之前发生了什么状态变化无关。这里，*P* 是一个满足以下条件的*状态转移概率*：

1.  M1.

    `$0\leqq P\left( \omega _i\bigm |\omega _j\right) \leqq 1\ \ \ (i, j=1,2,\dots ,n)$`,

2.  M2.

    `$\displaystyle {\sum _{i=1}^nP\left( \omega _i\bigm |\omega _j\right) \ =\ 1\ \ \ (j=1,2,\dots ,n).}$`

我们将这样的随机系统称为*平稳马尔可夫链*。

图 9.8 中的图示是*状态转移图*的一个例子。如果 `$P\left( \omega _i\bigm | \omega _j\right) >0$`，则 `$\omega _j$` 通过一个箭头连接到 `$\omega _i$`，该箭头被赋予值 `$P\left( \omega _i\bigm |\omega _j\right) $`。我们将每个圈起来的 `$\omega _i$` 称为*节点*（或*顶点*），将箭头称为*边*（或*分支*）。在状态转移图中，从每个节点发出的箭头值的总和为 1，而进入箭头的值的总和并不总是 1。

![状态转移图](img/524968_1_En_9_Fig8_HTML.png)

图 9.8

状态转移图



一个满足 `∑_{i=1}^n x(ω_i) = 1` 的函数 `x:Ω → [0,1]` 被称为 `Ω` 上的*概率分布*。特别地，对于 `i = 1,2,…,n`，由 `x_i(ω_j) = δ_{ij} (j = 1,2,…,n)` 定义的函数 `x_i: Ω → [0,1]` 是 `Ω` 上的一个概率分布。这个 `x_i` 对应于状态 `ω_i ∈ Ω`，也就是说，我们认为 `ω_i ∈ Ω` 是以概率 1 处于 `ω_i` 的状态 `x_i`。从现在起，我们将 `Ω` 上的概率分布称为一个状态。对于一个状态 `x`，定义
```
(Px)(ω_i) =^def ∑_{j=1}^n P(ω_i | ω_j) x(ω_j)   (i=1,2,…,n),
```
那么 `Px` 也是一个状态，因为
```
∑_{i=1}^n (Px)(ω_i) = ∑_{i=1}^n (∑_{j=1}^n P(ω_i | ω_j) x(ω_j))
                    = ∑_{j=1}^n (∑_{i=1}^n P(ω_i | ω_j)) x(ω_j)
                    = ∑_{j=1}^n x(ω_j) = 1.
```
对于两个状态转移概率 `P` 和 `Q`，定义
```
(PQ)(ω_i | ω_j) =^def ∑_{k=1}^n P(ω_i | ω_k) Q(ω_k | ω_j)   (i,j=1,2,…,n),
```
那么 `PQ` 是一个状态转移概率。一个状态 `x` 和一个状态转移概率 `P` 可以分别用一个 `n` 维向量和一个方阵表示为
```
x = [x(ω_1), x(ω_2), …, x(ω_n)]^T,   P = [P(ω_i | ω_j)]_{i,j=1}^n,
```
我们称 `x` 为*状态*（或*概率*）*向量*，`P` 为*状态转移矩阵*。一般来说，一个每列元素之和为 1 的非负矩阵被称为*随机矩阵*。状态转移矩阵是一个随机矩阵。通过上述矩阵表示，状态转移概率 `PQ` 对应于矩阵乘积 `PQ`，状态 `Px` 对应于 `Px`。

对于一个状态转移矩阵 `P` 和 `k ∈ ℕ`，幂 `P^k` 是一个状态转移矩阵。如果对于任意 `i,j=1,2,…,n`，存在 `k_{ij} ∈ ℕ` 使得 `P^{k_{ij}}` 的 `(i, j)` 元素为正，则称 `P` 是*不可约的*。此外，如果对于任意 `i = 1,2,…,n`，存在 `k_i` 使得 `P^{k_i}` 的 `(i, i)` 分量为正，且 `k_1,k_2,…,k_n` 的最大公约数为 1，则称 `P` 是*非周期的*。从状态转移图的角度来看，如果任意两个（或相同）节点之间存在一条路径^(¹¹⁰)，则它是不可约的。如果每个节点都有一个环^(¹¹¹)，且这些环的长度的最大公约数为 1，则它是非周期的。

`ℕ` 的一个非空子集 `X` 如果对加法封闭，即 `x, y ∈ X ⇒ x+y ∈ X`，则被称为*数值半群*。

### 引理 9.1

设 `X` 是一个数值半群。如果 `X` 的最大公约数为 1，那么所有足够大的自然数都是 `X` 的元素。



证明

令 `$$X = \{x_1,x_2, \dots \}$$`，其中 `$$x_1 < x_2 < \cdots $$`，并设 `$$ k\ {\mathop {=}\limits ^\textrm{def}}\ \min \left\{ x_{i+1} - x_i\bigm | i = 1,2 \dots \right\} . $$`

取 `$$x \in X$$` 使得 `$$x+k \in X$$`。假设 `$$k > 1$$`，那么，由于 `k` 不是 `X` 的公因数，存在 `$$y \in X$$` 不是 `k` 的倍数。我们可以将 `y` 写成 `$$y=mk+n$$`，其中 `$$m, n \in \mathbb {Z}$$`，且 `$$m \geqq 0$$`，`$$0<n<k$$`。由于 `X` 对加法封闭，我们看到 `$$z = \left( m+1\right) \left( x+k\right) $$` 和 `$$ w = \left( m+1\right) x+y$$` 都包含在 `X` 中。然而，`$$ 0\; <\; z - w\ =\ \left( m+1\right) k-y\ =\ k-n < k. $$`

这与 `k` 的最小性矛盾，因此我们得出 `$$k=1$$`。于是，`$$x, x+1 \in X$$`。由于 `X` 对加法封闭，我们看到 `$$2x, 2x+1, 2x+2\in X$$`。类似地，我们看到 `$$3x, 3x+1, 3x+2, 3x+3\in X$$`，并且通过归纳法，我们有 `$$ xx,\ xx+1,\ xx+2,\ \dots ,\ xx+x\ \in \ X. $$`

进一步，将 `$$x,\,2x,\,3x,\,\dots \in X$$` 加到 `X` 中的这些连续数上，我们可以得出结论：所有大于或等于 `xx` 的数都属于 `X`。`$$\blacksquare $$`

### 练习 9.3

设 `X` 是一个包含 `p` 和 `q` 的数值半群，且 `p` 和 `q` 的最大公约数为 1。证明所有大于或等于 `$$ (p-1)(q-1)$$` 的数都属于 `X`。^(¹¹²) （提示：证明 `$$\sigma q$$`（其中 `$$\sigma = 0, 1, \dots , p-1$$`）除以 `p` 的余数都不同，并且对于任意 `$$m \geqq (p-1)(q-1)$$`，存在某个 `$$\sigma $$` 使得 `$$m - \sigma q$$` 是 `p` 的倍数。）

如果 `$$\boldsymbol{P}$$` 是一个正矩阵，即 `$$\boldsymbol{P}$$` 的每个元素都是正数，那么它是不可约且非周期的。反之，如果 `$$\boldsymbol{P}$$` 是不可约且非周期的，那么对于足够大的 `m`，`$$\boldsymbol{P}^m$$` 会变成一个正矩阵。

### 练习 9.4

证明上述结果。（提示：使用引理 9.1。）

对于一个状态转移矩阵 `$$\boldsymbol{P}$$`，一个满足 `$$\boldsymbol{Px} = \boldsymbol{x}$$` 的状态向量 `$$\boldsymbol{x}$$` 被称为 `$$\boldsymbol{P}$$` 的一个*平稳状态*。

### 定理 9.1

一个不可约非周期的状态转移矩阵 `$$\boldsymbol{P}$$` 有一个平稳状态 `$$\boldsymbol{x}_1$$`。此外，对于任意状态向量 `$$\boldsymbol{x}$$`，以下关系成立：
`$$ \boldsymbol{P}^m\boldsymbol{x}\ \rightarrow \ \boldsymbol{x}_1\quad (m\rightarrow \infty ). $$`

证明



设 $\lambda_1, \lambda_2, \dots, \lambda_n$ 为 $\boldsymbol{P}$ 的特征值（包含重数）。取 $m$ 使得 $\boldsymbol{Q} = \boldsymbol{P}^m$ 为正矩阵。则 $\lambda_1^m, \lambda_2^m, \dots, \lambda_n^m$ 是 $\boldsymbol{Q}$ 的特征值，且 $\rho(\boldsymbol{Q}) = \rho(\boldsymbol{P})^m$ 成立。我们可以假设 $\lambda_1^m = \rho(\boldsymbol{P})^m$。设 $\boldsymbol{x}_1$ 是 $\boldsymbol{P}$ 对应于 $\lambda_1$ 的特征向量。那么，$\boldsymbol{x}_1$ 也是 $\boldsymbol{Q}$ 对应于 $\lambda_1^m$ 的特征向量。根据 Perron–Frobenius 定理，该特征值对应的特征空间是一维的，并且包含一个正向量，因此，必要时通过取 $\boldsymbol{x}_1$ 的标量倍数，我们可以假设 $\boldsymbol{x}_1$ 是一个状态向量。那么，由于 $\lambda_1\boldsymbol{x}_1=\boldsymbol{Px}_1$ 也是一个状态向量，我们看到 $\lambda_1=1$。因此，$x_1$ 是 $\boldsymbol{P}$ 的一个平稳状态。此外，我们有 $\rho(\boldsymbol{P}) = \lambda_1 = 1$，所以根据 Perron–Frobenius 定理，$\boldsymbol{Q}$ 的所有其他特征值的绝对值都小于 $\rho(\boldsymbol{Q})$，即对于 $i \geqq 2$，有 $|\lambda_i|^m=|\lambda_i^m| < \rho(\boldsymbol{P})^m = 1$。由此可得，对于 $i \geqq 2$，有 $|\lambda_i| < 1$。

现在，设 $\boldsymbol{J}=\boldsymbol{V}^{-1}\boldsymbol{PV}$ 为 $\boldsymbol{P}$ 的 Jordan 标准形。那么，对应于特征值 1 的 Jordan 块是一个 (1,1) 形状的矩阵，且所有其他特征值的绝对值都小于 1。因此，
$$
\lim _{m\rightarrow \infty } \boldsymbol{J}^m\ =\ \boldsymbol{J}_\infty = \left[ \begin{array}{cccc}\ 1\ {} &{}\ 0\ {} &{}\ \cdots \ {} &{}\ 0\ \\ 0&{}0&{} \cdots &{}0\\ \vdots &{}\vdots &{}\ddots &{}\vdots \\ 0&{}0&{}\cdots &{}0 \end{array}\right] \!,
$$
从而，$\boldsymbol{P}^m=\boldsymbol{VJ}^m\boldsymbol{V}^{-1}$ 在 $m \rightarrow \infty$ 时收敛到 $\boldsymbol{P}_\infty =\boldsymbol{VJ}_\infty \boldsymbol{V}^{-1}$。我们有
$$
\boldsymbol{PP}_\infty \ =\ \boldsymbol{P}\left( \lim _{m\rightarrow \infty }\boldsymbol{P}^m\right) \ =\ \lim _{m\rightarrow \infty }\boldsymbol{P}^{m+1}\ =\ \boldsymbol{P}_\infty ,
$$
因此，对于任意状态向量 $\boldsymbol{x}$，我们有 $\boldsymbol{P}_\infty \boldsymbol{x}=\boldsymbol{P}\left( \boldsymbol{P}_\infty \boldsymbol{x}\right)$。所以，$\boldsymbol{P}_\infty \boldsymbol{x}$ 是一个在 $\boldsymbol{P}$ 作用下不变的状态向量。由于 $\boldsymbol{P}$ 的特征值 1 对应的特征空间是一维的，$\boldsymbol{x}_1$ 是其中唯一的状态向量，因此我们有
$$
\lim _{m\rightarrow \infty }\boldsymbol{P}^m\boldsymbol{x}\ =\ \boldsymbol{P}_\infty \boldsymbol{x}\ =\ \boldsymbol{x}_1.\quad \blacksquare
$$

我们可以将一个不可约且非周期的平稳马尔可夫链的状态转移图想象成一个双六棋游戏。^¹¹³ 首先将一个棋子放在任意一个节点上，然后根据状态转移概率掷骰子，并根据骰子的点数改变棋子的位置，如此重复游戏。定理 9.1 被称为平稳马尔可夫链的*遍历定理*。当我们进行足够多次游戏时，棋子所在节点的频率与游戏次数之比（*时间平均*）接近于马尔可夫链平稳状态下的概率（*相平均*）。通过长时间模拟系统以实现同一系统的许多独立实现是可行的。在物理学中，这个定律被称为*遍历假说*。

## 9.5 马尔可夫随机场

在马尔可夫链中，下一个事件发生的概率仅取决于当前状态。*马尔可夫随机场*是一种类似的随机模型，其中平面上（或空间中）一个点的概率状态由其相邻点的状态决定，即它满足*空间马尔可夫性质*。这里讨论马尔可夫随机场有两个原因。一是马尔可夫随机场是可视化马尔可夫链平稳状态的一个有趣例子。另一个原因是，马尔可夫随机场的状态转移概率由一个非常大的矩阵表示，但由于空间马尔可夫性质，矩阵的大部分分量为零，我们实际上无需进行大矩阵计算就能解决问题。



设 `X` 为一个非空有限集。我们称 `X` 为一个*屏幕*，并称 `X` 中的元素为一个*像素*。我们将 `X` 的一个子集 `A` 视为屏幕上的一个二值（黑或白）*图像*，其中对于每个 `x ∈ X`，若 `x ∈ A` 则着黑色，若 `x ∉ A` 则着白色。图 9.9 展示了 `X = {x₁, x₂, x₃}` 上的所有图像。

![图 9.9](img/524968_1_En_9_Fig9_HTML.png)

**图 9.9** 具有 3 个像素的屏幕上的所有图像

我们考虑一个随机模型，其中 `X` 的幂集 `Ω = 2^X` 是状态集。我们假设每个图像 `A ∈ Ω` 都以正概率 `p(A)` 出现，即 `p` 是 `Ω` 上的一个概率，满足 `∑_{A∈Ω} p(A) = 1` 且对每个 `A ∈ Ω` 有 `p(A) > 0`。

一个满足 `f(1/t) = (1/t) * f(t)` 的函数 `f: (0, ∞) → (0, 1]` 被称为一个*接受函数*。作为接受函数的例子（图 9.10），我们有 `f(t) = t / (1 + t)` 和 `f(t) = min{t, 1}`。

![图 9.10](img/524968_1_En_9_Fig10_HTML.png)

**图 9.10** 接受函数的例子



让我们用计算机来模拟给定正概率 `p` 的这样一种模式。我们选择一个接受函数 `f`。对于每个图像 `A ⊆ X`，我们用 `A_x` 表示在 `x ∈ X` 处颜色被反转的图像，也就是说，如果 `x ∈ A`，则 `A_x = A \ {x}`，否则 `A_x = A ∪ {x}`。对于给定的像素 `x`，从图像 `A` 到图像 `B` 的状态转移概率 `P_x` 定义为：

$$
P_x(B \mid A) \stackrel{\text{def}}{=} \begin{cases}
f\left( \dfrac{p(A_x)}{p(A)} \right) & \text{if } B = A_x, \\[12pt]
1 - f\left( \dfrac{p(A_x)}{p(A)} \right) & \text{if } B = A, \\[12pt]
0 & \text{otherwise}.
\end{cases}
$$

我们称 `P_x` 为像素 `x` 颜色的*反转概率*。由于

$$
\begin{aligned}
(P_x p)(A) &= \sum_{B \in \Omega} P_x(A \mid B) p(B) \\
&= P_x(A \mid A_x) p(A_x) + P_x(A \mid A) p(A) \\
&= f\left( \dfrac{p(A)}{p(A_x)} \right) p(A_x) + \left( 1 - f\left( \dfrac{p(A_x)}{p(A)} \right) \right) p(A) \\
&= \dfrac{p(A)}{p(A_x)} f\left( \dfrac{p(A_x)}{p(A)} \right) p(A_x) + \left( 1 - f\left( \dfrac{p(A_x)}{p(A)} \right) \right) p(A) \\
&= p(A),
\end{aligned}
$$

`p` 是状态转移概率 `P_x` 的一个平稳状态。这意味着，如果一个以概率 `p(B)` 出现的图像 `B`，以状态转移概率 `P_x(A \mid B)` 转移到图像 `A`，那么 `A` 也可以被视为一个以概率 `p(A)` 出现的图像。这里，转移概率 `P_x` 的平稳状态 `p` 不依赖于 `x ∈ X`。

设 `X = {x_1, x_2, ..., x_n}` 为一个屏幕。我们在此提出两种获得具有平稳状态 `p` 的图像的方法。第一种方法按顺序扫描 `X` 的像素，并以反转概率 `P_{x_i}` 反转 `x_i` 的颜色。我们需要假设接受函数满足 `f < 1`。对整个屏幕的一次扫描会导致根据由矩阵乘积定义的随机矩阵 `Q` 所对应的状态转移概率 `Q` 进行转移：

$$
\boldsymbol{Q} \stackrel{\text{def}}{=} \boldsymbol{P}_{x_1} \boldsymbol{P}_{x_2} \cdots \boldsymbol{P}_{x_n},
$$

其中 `P_{x_1}, P_{x_2}, ..., P_{x_n}` 分别是与状态转移概率 `P_{x_1}, P_{x_2}, ..., P_{x_n}` 对应的状态转移矩阵。通过反转像素 `x_i ∈ A △ B` 的颜色并保持像素 `x_i ∈ A ∩ B` 或 `x_i ∈ (A ∪ B)^c` 的颜色，可以在一次扫描中以正概率从任何图像 `A` 转移到任何图像 `B`（包括 `A` 本身）。也就是说，我们有 `Q > 0`。为此，我们需要条件 `f < 1`。事实上，例如，如果我们采用接受函数 `f(x) = min{1, x}`，并考虑 `X = {x_1, x_2}` 的系统，其中我们为 `X` 上的四个图像分配相同的概率 `1/4`。那么对于任何像素 `x = x_1, x_2` 和任何图像 `A = ∅, {x_1}, {x_2}, X`，都有 `P_x(A_x \mid A) = 1`，并且 `A` 以概率 1 通过状态转移概率 `Q` 转移到 `A^c`，其他转移的概率为 0，因此 `Q > 0` 不成立。让我们给出一种对此类接受函数有效的不同方法。在第二种方法中，我们随机扫描屏幕，而不是按顺序扫描。我们以概率 `1/(n+1)` 选择屏幕上的 `n` 个像素之一或不选择任何像素。当选择 `x_i` 时，我们根据反转概率 `P_{x_i}` 转换其颜色，否则不执行任何操作。将此操作应用于图像会导致图像以与随机矩阵对应的转移概率 `Q` 进行转移：

$$
\boldsymbol{Q} \stackrel{\text{def}}{=} \dfrac{1}{n+1} \left( \boldsymbol{I} + \boldsymbol{P}_{x_1} + \boldsymbol{P}_{x_2} + \cdots + \boldsymbol{P}_{x_n} \right),
$$

其中 `I` 是单位矩阵。由于 `Q` 的所有对角线分量都是正的，`Q` 是一个非周期随机矩阵。此外，通过与第一种方法中证明 `Q > 0` 相同的讨论，我们可以得出 `Q^n > 0`。因此 `Q` 是不可约的。



对于第一种和第二种方法，当 ![$$k\rightarrow \infty $$](img/524968_1_En_9_Chapter_TeX_IEq343.png) 时，对于任意状态向量 ![$$\boldsymbol{q}$$](img/524968_1_En_9_Chapter_TeX_IEq344.png)，我们都能得到 ![$$\boldsymbol{Q}^k\boldsymbol{q}\rightarrow \boldsymbol{p}$$](img/524968_1_En_9_Chapter_TeX_IEq342.png)，因为 `p` 是 `Q` 的一个平稳状态。因此，如果对给定图像反复应用状态转移概率 `Q`，那么经过足够多次的重复后，图像将趋近于由概率分布 `p` 生成的图像。




考虑一个定义在集合 `X` 上的无向图结构，其中屏幕上的像素作为顶点。我们不允许存在多重边或自环。当对于 `x,y\in X`，`x` 和 `y` 之间存在一条边时，称 `x` 和 `y` 是*相邻的*。对于 `x\in X`，所有与 `x` 相邻的像素的集合称为 `x` 的*邻域*，记作 `\partial x`。对于 `Y\subseteq X`，`Y^\complement` 中所有至少与 `Y` 中一个像素相邻的像素的集合称为 `Y` 的*边界*，记作 `\partial Y`。一个非空子集 `S\subseteq X` 被称为一个*单纯形*，如果它仅包含一个像素，或者其中任意两个不同的像素彼此相邻。对于子集 `A\subseteq X`，我们定义 `\mathcal {S}_A\ {\mathop {=}\limits ^\textrm{def}}\ \left\{ S\bigm |S\subseteq A\text { and }S\text { is a simplex}\right\}`。我们考虑一个函数 `J:\mathcal {S}_X\rightarrow \mathbb {R}`，称为 `X` 上的一个*相互作用*。我们定义图像 `A \subseteq X` 的*势* `V\left( A\right)` 为

```
V\left( A\right) \ {\mathop {=}\limits ^\textrm{def}}\ \sum _{B\in \mathcal {S}_A}J\left( B\right)
```

当 `A\not =\emptyset` 时，且定义 `V\left( \emptyset \right) {\mathop {=}\limits ^\textrm{def}}0`。对于 `\beta \in \mathbb {R}`，定义一个概率密度 `p` 为

```
p\left( A\right) \ {\mathop {=}\limits ^\textrm{def}}\ \dfrac{e^{\beta V\left( A\right) }}{\displaystyle {\sum _{A\subseteq X}e^{\beta V\left( A\right) }}}
```

其中 `A\subseteq X`。我们称 `p` 是一个具有相互作用 `J` 和 `\beta` 的*吉布斯态*或*平衡态*。让我们看看参数 `\beta` 的作用。如果 `\beta =0`，屏幕 `X` 上的所有图像都以相等的概率 `\dfrac{1}{2^n}` 出现。将 `p` 的定义表达式的分母和分子除以 `e^{\beta v_1}`，其中 `v_1 = \displaystyle \max _{A\subseteq X} V(A)`。那么，对于任何 `\beta`，如果 `A` 达到 `V\left( A\right) =v_1`，分子变为 `e^{\beta \left( V\left( A\right) -v_1\right) } = 1`，否则当 `\beta \rightarrow \infty` 时它收敛于 0。这意味着参数 `\beta >0` 越大，具有最大势的图像出现的概率就越接近 1。将分母和分子除以 `e^{\beta v_0}`，其中 `v_0 = \displaystyle \min _{A\subseteq X} V(A)`，我们也可以得出结论：参数 `\beta <0` 越小，具有最小势的图像出现的概率就越接近 1。*模拟退火*是一种方法，它通过逐渐增加或减少参数 `\beta`，同时将 `p` 实现为马尔可夫链的平稳状态，并使图像的势按照概率 `p` 出现，从而使其更接近最大值或最小值。[¹¹⁵]

令 `Y\subseteq X`，这里我们将 `Y` 视为屏幕上的一个区域，而非图像。令 `A \subseteq Y` 且 `B \subseteq Y^\complement`。我们用 `p_Y\left( A\bigm |B\right)` 表示在 `Y` 外部出现 `B` 的条件下，`Y` 内部出现 `A` 的条件概率。`B` 在 `Y` 外部出现意味着出现了一个属于族 `\left\{ A'\cup B\bigm |A'\subseteq Y\right\}` 的图像，其概率为 `\displaystyle {\sum _{A'\subseteq Y}p\left( A'\cup B\right)}`。因此，我们有

```
p_Y\left( A\bigm |B\right) \ =\ \dfrac{p\left( A\cup B\right) }{\displaystyle {\sum _{A'\subseteq Y}p\left( A'\cup B\right) }}.
```

我们将证明对于任何 `A\subseteq Y` 以及满足 `B\cap \partial Y=B'\cap \partial Y` 的 `B, B'\subseteq Y^\complement`，以下等式成立

```
p_Y\left( A\bigm |B\right) \ =\ p_Y\left( A\bigm |B'\right)
```

由此性质，称 `p` 具有空间马尔可夫性。只需证明当 `B'=B\cap \partial Y` 时等式成立即可。由于任何单纯形都不会同时与 `Y` 和 `\left( Y\cup \partial Y\right) ^\complement` 相交，因此对于任何 `A'\subseteq Y` 和 `B\subseteq Y^\complement`，单纯形集合 `\mathcal {S}_{A'\cup B}` 可以分解为 5 个互不相交的单纯形集合

```
\mathcal {S}_{A'\cup B}\ =\ \mathcal {S}_1\cup \mathcal {S}_2\cup \mathcal {S}_3\cup \mathcal {S}_4\cup \mathcal {S}_5,
```

其中 `S_1\in \mathcal {S}_1` 包含在 `Y` 中，`S_2\in \mathcal {S}_2` 同时与 `Y` 和 `\partial Y` 相交，`S_3\in \mathcal {S}_3` 包含在 `\partial Y` 中，`S_4\in \mathcal {S}_4` 同时与 `\partial Y` 和 `\left( Y\cup \partial Y\right) ^\complement` 相交，而 `S_5\in \mathcal {S}_5` 包含在 `\left( Y\cup \partial Y\right) ^\complement` 中（见图 9.11）。

![](img/524968_1_En_9_Fig11_HTML.png)




## 9.5 空间马尔可夫性质

空间马尔可夫性质成立，并且 $\mathcal{S}_4 \cup \mathcal{S}_5$ 中的单纯形与 $A' \subseteq Y$ 不相交。因此，由于
$$
V(A' \cup B) = \sum_{C \in \mathcal{S}_{A' \cup B}} J(C) = V(A' \cup (B \cap \partial Y)) + \sum_{C \in \mathcal{S}_4 \cup \mathcal{S}_5} J(C),
$$
我们有
$$
p_Y(A \mid B) = \frac{e^{\beta V(A \cup B)}}{\sum_{A' \subseteq Y} e^{\beta V(A' \cup B)}} = \frac{e^{\beta V(A \cup (B \cap \partial Y))}}{\sum_{A' \subseteq Y} e^{\beta V(A' \cup (B \cap \partial Y))}} = p_Y(A \mid B \cap \partial Y).
$$
这样的随机模型是典型的马尔可夫随场，其中利用接受函数相对容易地构造马尔可夫链的状态转移概率，因为计算逆概率所需的值
$$
\frac{p(A_x)}{p(A)} = \frac{e^{\beta V(A_x)}}{e^{\beta V(A)}} = e^{\beta (V(A_x) - V(A))},
$$
仅依赖于 $A \cap \partial x$。

让我们根据吉布斯态生成一幅图像。考虑一个具有 $N \times N$ 像素的网格图 $X$ 作为屏幕。在下面的程序中，屏幕的宽度和高度都设置为 $N=100$。为了避免对边缘像素进行特殊处理，上（或左）侧和下（或右）侧的像素是相邻的，使得每个像素在环面形式下都有 8 个邻居（图 9.12）。

![图 9.12：八邻域网格图](img/524968_1_En_9_Fig12_HTML.png)

如图 9.13 所示，有 10 种类型的单纯形。我们将它们分为五组如下：一种由 1 个像素组成的单纯形，两种由垂直或水平排列的 2 个像素组成的单纯形，两种由对角线排列的 2 个像素组成的单纯形，四种由 3 个像素组成的单纯形，以及一种由 4 个像素组成的单纯形。我们给同一组中的单纯形赋予相同的相互作用。

![图 9.13：十种类型的单纯形](img/524968_1_En_9_Fig13_HTML.png)

让我们在 Python 程序中使用本节研究的方法，看看通过改变相互作用 $J$ 和参数 $\beta$ 的值，稳态下图像的形状如何变化。

**程序**：`gibbs.py`

![图 9.11](img/524968_1_En_9_Figf_HTML.png)

**第 2 行**：使用 `tkinter` 模块作为 GUI 工具。

**第 4–28 行**：定义类 `Screen` 来表示 $X$ 在计算机显示器上的状态。使用 `tkinter` 的 `Canvas` 类对象，其上绘制了 $X$ 的像素作为填充黑色或白色的小方块。第 15–19 行定义的方法 `pixel` 在 `Canvas` 上绘制这样的小方块。第 12 和 13 行定义的类变量 `matrix` 是一个嵌套列表，其元素是 `pixel` 绘制的 $N \times N$ 个小方块的对象。方法 `update` 引用 $X$ 并将 $X$ 的像素状态反映到 `Canvas`（第 21–28 行）。

**第 30–46 行**：定义一个函数，用于计算当 `X[i, j]`（$X$ 在 $(i, j)$ 处像素的颜色）反转时，影响势能增减的单个元素数量的增减。为简单起见，`X[i, j]`（黑色为 1，白色为 0）用 `a` 表示，并将通过变量名视为 `north`、`south`、`east` 或 `west` 来引用邻域中的状态（图 9.14）。

![图 9.14：像素 *a* 及其 8 个邻居](img/524968_1_En_9_Fig14_HTML.png)

**第 48 行**：定义屏幕的宽度和高度为 `N`。

**第 49 行**：定义参数 `beta` 和相互作用 `J`。

**第 50 行**：生成 `Screen` 类的对象 `scrn`。

**第 51 行**：屏幕 $X$ 上每个像素的初始颜色是随机确定的。

**第 52–59 行**：程序的主循环。在数组 `X` 上执行计算，并且为了正确地将屏幕上的像素作为环面进行扫描，`X[i, j]` 在 `range(-1, N - 1)` 上对 `i` 和 `j` 运行。量 `dot(J, S)` 是由于 `X[i, j]` 反转引起的势能 $V$ 的差值。我们采用接受函数 $f(t) = t / (1 + t)$（第 57 行）。每次屏幕扫描后，使用方法 `scrn.update(X)` 更新计算机显示器上的图像。

我们对具有以下四组参数和相互作用的吉布斯态进行实验：
$$
\begin{array}{rl}
\texttt{beta, J = 1.0,} & \texttt{[-4.0, 1.0, 1.0, 0.0, 0.0]}, \\
\texttt{beta, J = 2.0,} & \texttt{[0.0, 1.0, -1.0, 0.0, 0.0]}, \\
\texttt{beta, J = 4.0,} & \texttt{[-2.0, 2.0, 0.0, -1.0, 2.0]}, \\
\texttt{beta, J = 1.5,} & \texttt{[-2.0, -1.0, 1.0, 1.0, -2.0]}.
\end{array}
$$
在重复主循环足够多次后，我们得到图 9.15 中的图像。我们可以认为这些图像以接近状态转移概率稳态的概率变化，并且它们接近于给定参数 $\beta$ 和相互作用 $J$ 下平衡态生成的图像。

![图 9.15：平衡态下的图像](img/524968_1_En_9_Fig15_HTML.png)

## 9.6 单参数半群

机器在正常运行和故障之间来回切换的情况，或者柜台排队人数的变化，是随着时间连续推进而取离散状态的随机系统的例子。让我们考虑一个理想化此类系统的模型。

令 $\boldsymbol{G}$ 为一个 $n$ 阶方阵，其中 $\boldsymbol{G}(i,j)$ 表示其 $(i, j)$ 元素。假设对于任意 $i \not= j$，有 $\boldsymbol{G}(i,j) \geqq 0$，并且对于任意固定的 $j$，有 $\sum_{i=1}^{n} \boldsymbol{G}(i,j) = 0$。因此，对于每个 $i$，有 $\boldsymbol{G}(i,i) \leqq 0$。定义
$$
\boldsymbol{P}_t \stackrel{\text{def}}{=} e^{t\boldsymbol{G}} \qquad (t \geqq 0),
$$
则以下 (1)–(4) 成立：

1.  (1) $\boldsymbol{P}_t$ 是一个随机矩阵。

2.  (2)




![$$\boldsymbol{P}_{s+t}=\boldsymbol{P}_s\boldsymbol{P}_t.$$](img/524968_1_En_9_Chapter_TeX_IEq417.png)

3.  (3)

    ![$$\boldsymbol{P}_t\rightarrow \boldsymbol{P}_0=\boldsymbol{I}\quad (t\downarrow 0).$$](img/524968_1_En_9_Chapter_TeX_IEq418.png)

4.  (4)

    ![$$\dfrac{\boldsymbol{P}_t-\boldsymbol{I}}{t}\rightarrow \boldsymbol{G}\quad (t\downarrow 0).$$](img/524968_1_En_9_Chapter_TeX_IEq419.png)

为了证明(1)，我们首先证明在条件![$$\boldsymbol{G}\left( i,j\right) >0$$](img/524968_1_En_9_Chapter_TeX_IEq421.png)（对于![$$i\not = j$$](img/524968_1_En_9_Chapter_TeX_IEq422.png)）下，![$$\boldsymbol{P}_t$$](img/524968_1_En_9_Chapter_TeX_IEq420.png)是一个正矩阵。对于足够小的![$$\Delta t>0$$](img/524968_1_En_9_Chapter_TeX_IEq423.png)，我们可以写成

![$$ \boldsymbol{P}_{\Delta t}\ =\ \boldsymbol{I}+\boldsymbol{G}\cdot \Delta t+\boldsymbol{O}\bigl (\Delta t²\bigr ), $$](img/524968_1_En_9_Chapter_TeX_Equ83.png)

其中![$$\boldsymbol{O}\bigl (\Delta t²\bigr )$$](img/524968_1_En_9_Chapter_TeX_IEq424.png)是一个矩阵，其所有元素都以![$$\Delta t²$$](img/524968_1_En_9_Chapter_TeX_IEq425.png)的常数倍为界。^(¹¹⁶) 这里，![$$\boldsymbol{O}\bigl (\Delta t²\bigr )$$](img/524968_1_En_9_Chapter_TeX_IEq430.png)与![$$\boldsymbol{I}$$](img/524968_1_En_9_Chapter_TeX_IEq431.png)和![$$\boldsymbol{G}\cdot \Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq432.png)相比可以忽略不计。因为![$$\boldsymbol{G}\cdot \Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq433.png)的对角线元素可以足够小，所以![$$\boldsymbol{I}+\boldsymbol{G}\cdot \Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq434.png)的对角线元素变为正数。此外，![$$\boldsymbol{I}+\boldsymbol{G}\cdot \Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq435.png)的所有非对角线元素都是正数。因此，![$$\boldsymbol{I}+\boldsymbol{G}\cdot \Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq436.png)以及![$$\boldsymbol{P}_{\Delta t}$$](img/524968_1_En_9_Chapter_TeX_IEq437.png)都成为一个正矩阵。现在，对于任何![$$t > 0$$](img/524968_1_En_9_Chapter_TeX_IEq438.png)，取*k*足够大，使得当![$$\Delta t = t/k$$](img/524968_1_En_9_Chapter_TeX_IEq440.png)时，![$$\boldsymbol{P}_{\Delta t}$$](img/524968_1_En_9_Chapter_TeX_IEq439.png)变为正矩阵，那么我们看到![$$\boldsymbol{P}_t=\left( \boldsymbol{P}_{\Delta t}\right) ^k$$](img/524968_1_En_9_Chapter_TeX_IEq441.png)是一个正矩阵。当![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq442.png)不满足上述条件时，令![$$\boldsymbol{G}_\epsilon $$](img/524968_1_En_9_Chapter_TeX_IEq443.png)为通过向![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq444.png)的每个元素添加![$$\epsilon > 0$$](img/524968_1_En_9_Chapter_TeX_IEq445.png)而得到的矩阵。那么，![$$\boldsymbol{P}_{t,\epsilon }{\mathop {=}\limits ^\textrm{def}}e^{t\boldsymbol{G}_\epsilon }$$](img/524968_1_En_9_Chapter_TeX_IEq447.png)是正矩阵，并且![$$\displaystyle \lim _{\epsilon \rightarrow 0} \boldsymbol{P}_{t,\epsilon } = \boldsymbol{P}_t$$](img/524968_1_En_9_Chapter_TeX_IEq448.png)。由此可知![$$\boldsymbol{P}_t$$](img/524968_1_En_9_Chapter_TeX_IEq449.png)是非负的。令![$$\boldsymbol{1}=\left[ \begin{array}{cccc}1&1&\cdots &1\end{array}\right] $$](images/524968_1_En_9_Chapter/524968_1_En_9_Chapter_TeX_IEq450.png)为形状为![$$\left( 1,n\right) $$](img/524968_1_En_9_Chapter_TeX_IEq451.png)且所有元素均为 1 的矩阵。因为![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq452.png)的每一列元素之和为 0，所以我们有![$$\boldsymbol{1G}=\boldsymbol{0}$$](img/524968_1_En_9_Chapter_TeX_IEq453.png)，因此对于任何![$$k > 0$$](img/524968_1_En_9_Chapter_TeX_IEq455.png)，有![$$\boldsymbol{1G}^k=\boldsymbol{0}$$](img/524968_1_En_9_Chapter_TeX_IEq454.png)。因此，我们有

![$$ \boldsymbol{1P}_t\ =\ \boldsymbol{1}e^{t\boldsymbol{G}}\ =\ \sum _{k=0}^\infty \dfrac{t^k}{k!}\boldsymbol{1G}^k\ =\ \boldsymbol{1I}+\sum _{k=1}^\infty \dfrac{t^k}{k!}\boldsymbol{1G}^k\ =\ \boldsymbol{1}. $$](img/524968_1_En_9_Chapter_TeX_Equ84.png)

因此，![$$\boldsymbol{P}_t$$](img/524968_1_En_9_Chapter_TeX_IEq456.png)是一个非负矩阵，其每一列元素之和为 1，即![$$\boldsymbol{P}_t$$](img/524968_1_En_9_Chapter_TeX_IEq457.png)是一个随机矩阵。

练习 9.5

证明上述性质(2)–(4)。

我们称![$$\left\{ \boldsymbol{P}_t\right\} _{t\geqq 0}$$](img/524968_1_En_9_Chapter_TeX_IEq458.png)为*单参数半群*，![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq459.png)为其*生成元矩阵*。令![$$\boldsymbol{P}_t\left( i, j\right) $$](img/524968_1_En_9_Chapter_TeX_IEq460.png)表示![$$\boldsymbol{P}_t$$](img/524968_1_En_9_Chapter_TeX_IEq461.png)的(*i*, *j*)元素。我们考虑状态集![$$\{0,1,\dots ,n-1\}$$](img/524968_1_En_9_Chapter_TeX_IEq462.png)上的以下随机系统。状态*j*在*t*秒后变为状态*i*的概率由![$$\boldsymbol{P}_t\left( i, j\right) $$](img/524968_1_En_9_Chapter_TeX_IEq463.png)给出。我们可以认为，对于无穷小时间![$$\Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq464.png)，它是当![$$\Delta t\rightarrow 0$$](img/524968_1_En_9_Chapter_TeX_IEq467.png)时，由![$$\boldsymbol{I}+\boldsymbol{G}\cdot \Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq466.png)近似的![$$\boldsymbol{P}_{\Delta t}$$](img/524968_1_En_9_Chapter_TeX_IEq465.png)的平稳马尔可夫链的极限。




![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq468.png) 被称为 *不可约* ^(¹¹⁷)，如果对于任意 ![$$i \ne j$$](img/524968_1_En_9_Chapter_TeX_IEq471.png)，存在序列 ![$$i = i_0,i_1,\dots ,i_k = j$$](img/524968_1_En_9_Chapter_TeX_IEq472.png) 使得 ![$$ \boldsymbol{G}\left( i_k,i_{k-1}\right) \cdots \boldsymbol{G}\left( i_2,i_1\right) \boldsymbol{G}\left( i_1,i_0\right) &gt;0\. $$](img/524968_1_En_9_Chapter_TeX_Equ85.png)。那么，对于足够小的 ![$$\Delta t&gt;0$$](img/524968_1_En_9_Chapter_TeX_IEq473.png)，我们有 ![$$ \boldsymbol{P}_{\frac{\Delta t}{k}}\ =\ \boldsymbol{I}+\boldsymbol{G}\cdot \dfrac{\Delta t}{k}+\boldsymbol{O}\left( \dfrac{\Delta t²}{k²}\right) \!, $$](img/524968_1_En_9_Chapter_TeX_Equ86.png)，因此对于 ![$$i\not =j$$](img/524968_1_En_9_Chapter_TeX_IEq474.png)，两边的 (*i*, *j*) 元素满足 ![$$ \boldsymbol{P}_{\frac{\Delta t}{k}}\left( i,j\right) \ =\ \boldsymbol{G}\left( i,j\right) \cdot \dfrac{\Delta t}{k}+O\left( \dfrac{\Delta t²}{k²}\right) \!. $$](img/524968_1_En_9_Chapter_TeX_Equ87.png)。因此，

$$
\begin{array}{rcl} \boldsymbol{P}_{\Delta t}\left( i,j\right) &amp;{}\geqq &amp;{}\boldsymbol{P}_{\frac{\Delta t}{k}}\left( i_k,i_{k-1}\right) \cdots \boldsymbol{P}_{\frac{\Delta t}{k}}\left( i_2,i_1\right) \boldsymbol{P}_{\frac{\Delta t}{k}}\left( i_1,i_0\right) \\ &amp;{}=&amp;{}\boldsymbol{G}\left( i_k,i_{k-1}\right) \cdots \boldsymbol{G}\left( i_2,i_1\right) \boldsymbol{G}\left( i_1,i_0\right) \cdot \dfrac{\Delta t^k}{k^k}+O\left( \dfrac{\Delta t^{k+1}}{k^{k+1}}\right) \!. \end{array}
$$

因为与第一项相比，上式最右边的第二项可以忽略不计，我们可以得出结论：最左边的 ![$$\boldsymbol{P}_{\Delta t}\left( i,j\right) $$](img/524968_1_En_9_Chapter_TeX_IEq475.png) 是正的。此外，对于任意 *i*，我们有 ![$$\boldsymbol{P}_{\Delta t}\left( i,i\right) \geqq \boldsymbol{P}_{\Delta t/2}\left( i,j\right) \boldsymbol{P}_{\Delta t/2}\left( j,i\right) &gt;0$$](img/524968_1_En_9_Chapter_TeX_IEq476.png)。这样，我们发现如果 ![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq479.png) 是不可约的，那么对于足够小的 ![$$\Delta t&gt;0$$](img/524968_1_En_9_Chapter_TeX_IEq478.png)，![$$\boldsymbol{P}_{\Delta t}$$](img/524968_1_En_9_Chapter_TeX_IEq477.png) 是一个正矩阵。对于任意 ![$$t&gt;0$$](img/524968_1_En_9_Chapter_TeX_IEq480.png)，令 ![$$k = t/\Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq481.png)，则 ![$$\boldsymbol{P}_t={\boldsymbol{P}_{\Delta t}}^k$$](img/524968_1_En_9_Chapter_TeX_IEq482.png) 也是正的。根据 Perron–Frobenius 定理，![$$\boldsymbol{P}_t$$](img/524968_1_En_9_Chapter_TeX_IEq483.png) 具有特征值 1 和唯一对应的状态向量特征向量 ![$$\boldsymbol{x}_1$$](img/524968_1_En_9_Chapter_TeX_IEq484.png)。根据定理 9.1，这个 ![$$\boldsymbol{x}_1$$](img/524968_1_En_9_Chapter_TeX_IEq485.png) 是唯一的，并且是状态转移矩阵 ![$$\boldsymbol{P}_t$$](img/524968_1_En_9_Chapter_TeX_IEq486.png) 的唯一平稳状态。这也对应于 ![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq487.png) 的（最大）特征值 0。

以下程序模拟了状态集为 ![$$\left\{ 0,1,2\right\} $$](img/524968_1_En_9_Chapter_TeX_IEq488.png) 且生成元矩阵为

$$
\boldsymbol{G}=\left[ \begin{array}{cccc}\,-3\,&amp;{}\phantom {-}4&amp;{}\phantom {-}0\\ \phantom {-}1&amp;{}\,-4\,&amp;{}\phantom {-}5\\ \phantom {-}2&amp;{}\phantom {-}0&amp;{}\,-5\,\\ \end{array}\right] \!.
$$

的一参数半群。图 9.16 是状态转移矩阵 ![$$\boldsymbol{P}_{\Delta t}\fallingdotseq \boldsymbol{I}+\boldsymbol{G}\cdot \Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq489.png) 的状态转移图，显示了经过小时间 ![$$\Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq490.png) 后的转移。

**程序**: `semigroup.py`

![](img/524968_1_En_9_Figg_HTML.png)

![](img/524968_1_En_9_Fig16_HTML.png)

图 9.16

状态转移图

**第 7, 8 行**: `dt` 代表 ![$$\Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq491.png)。

**第 9 行**: 定义生成元矩阵 ![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq492.png)。

**第 10, 11 行**: 获取 ![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq493.png) 的最大特征值 0 对应的特征向量 `v`，并打印归一化的 `v`。

**第 12 行**: `dP` 是近似 ![$$\boldsymbol{P}_{\Delta t}$$](img/524968_1_En_9_Chapter_TeX_IEq496.png) 的表达式 ![$$\boldsymbol{I}+\boldsymbol{G}\Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq495.png)。

**第 14 行**: `X` 是一个列表，用于记录初始状态为 0 的状态变化。

**第 15 行**: 计数器，用于测量在每个状态停留的时间。

**第 16–23 行**: 当当前状态为 *x* 时，通过以概率 ![$$\boldsymbol{P}_{\Delta t}\left( y,x\right) $$](img/524968_1_En_9_Chapter_TeX_IEq498.png) 生成 *y* 来找到 ![$$\Delta t$$](img/524968_1_En_9_Chapter_TeX_IEq497.png) 秒后的状态。

**第 25–27 行**: 绘制前 2000 步（20 秒）的状态变化图（图 9.17）。这被称为 ![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq499.png) 的 *采样函数*。

**第 28–36 行**: 绘制停留时间（采样函数的水平长度）的频率分布直方图（图 9.18）。这些遵循所谓的 *指数分布*。同时，找出每个状态的停留时间比率。

![](img/524968_1_En_9_Figh_HTML.png)

输出的第一行是 ![$$\boldsymbol{G}$$](img/524968_1_En_9_Chapter_TeX_IEq500.png) 的特征值 0 的特征向量（表示为一个实部为正、虚部为 0 的复数），即平稳状态。接下来的三个数字分别是状态 0、1 和 2 的停留时间比率（从上到下），并且接近平稳状态的值。根据采样函数的不同，可能会出现一些差异。

![](img/524968_1_En_9_Fig17_HTML.png)

图 9.17

状态变化

![](img/524968_1_En_9_Fig18_HTML.png)

图 9.18

从左到右状态 0、1 和 2 的停留时间分布




# 10. 线性代数的应用与发展

Makoto Tsukada^(1  ), Yuji Kobayashi^(2  ), Hiroshi Kaneko^(2  ), Sin-Ei Takahasi^(2  ), Kiyoshi Shirayanagi^(3  ) and Masato Noguchi^(3  )

(1) 东邦大学信息科学系，日本千叶县船桥市
(2) 数学与游戏实验室，日本千叶县船桥市
(3) 东邦大学信息科学系，日本千叶县船桥市

Makoto Tsukada（通讯作者）
Email: tsukada@is.sci.toho-u.ac.jp

Yuji Kobayashi
Email: kobayasi@is.sci.toho-u.ac.jp

Hiroshi Kaneko
Email: kaneko@is.sci.toho-u.ac.jp

Sin-Ei Takahasi
Email: sin_ei1@yahoo.co.jp

Kiyoshi Shirayanagi
Email: kiyoshi.shirayanagi@is.sci.toho-u.ac.jp

Masato Noguchi
Email: masato.noguchi@is.sci.toho-u.ac.jp

在本章中，我们将迄今为止所学的内容整合到**奇异值分解**和**广义逆矩阵**的理论中，并讨论相关主题。这些理论可以被视为正交系统傅里叶分析的推广，以及非正则矩阵线性方程组的理论。它们与特征值问题密切相关，并且由于只涉及厄米矩阵（或实对称矩阵），因此在理论和计算上都相对容易处理。

首先，我们从求解线性方程的角度重新审视第 6 章讨论的**最小二乘法**。我们引入广义逆矩阵和奇异值分解作为解决这些问题的通用方法。此外，我们引入**张量积**的概念，并看到傅里叶展开、矩阵对角化和奇异值分解都具有张量分解的表达形式。

这也与量子力学中可观测量和状态的数学模型有关。随机向量值变量的张量分解在应用中实现为称为**主成分分析**和**KL 展开**的数据分析和数据压缩方法，这些是应用中常用的工具。通过线性变换从受噪声等干扰或缺失的观测值时间序列数据中估计或预测真实值，称为**线性回归**。它被用于天气预报、股价预测、机器人技术等各个领域。基于数学理论，我们将学习使用 Python 编程来解决这些问题。

## 10.1 线性方程与最小二乘

如前所述，`M_{\mathbb {K}}\left( m,n\right) ` 表示所有形状为 `\left( m,n\right) ` 的矩阵构成的线性空间。对于矩阵 `{\boldsymbol{A}}\in M_{\mathbb {K}}\left( m,n\right) `，以下等式成立：

```
\begin{aligned} \begin{array}{ll} 1.\ {\text {kernel}}\left( {\boldsymbol{A}}\right) \ =\ {\text {range}} \left( {\boldsymbol{A}}^*\right) ^\bot {\phantom {+++++}}&{} 2.\ {\text {kernel}}\left( {\boldsymbol{A}}\right) ^\bot \ =\ {\text {range}}\left( {\boldsymbol{A}}^*\right) \\ 3.\ {\text {range}}\left( {\boldsymbol{A}}\right) \ =\ {\text {kernel}}\left( {\boldsymbol{A}}^*\right) ^\bot &{} 4.\ {\text {range}} \left( {\boldsymbol{A}}\right) ^\bot \ =\ {\text {kernel}}\left( {\boldsymbol{A}}^*\right) . \end{array} \end{aligned}
```

我们可以如下证明 1：

```
\begin{aligned} {\boldsymbol{x}}\in \textrm{kernel}\left( {\boldsymbol{A}}\right) &\Leftrightarrow &{\boldsymbol{Ax}}={\boldsymbol{0}}\\ &\Leftrightarrow &\left\langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{Ax}}}\right\rangle =0\ \ {\text {for any }} {\boldsymbol{y}}\in \mathbb {K}^m \\ &\Leftrightarrow &\left\langle {{\boldsymbol{A}}^*{\boldsymbol{y}}}\bigm |{{\boldsymbol{x}}}\right\rangle =0\ \ {\text {for any }} {\boldsymbol{y}}\in \mathbb {K}^m \\ &\Leftrightarrow &{\boldsymbol{x}}\in \textrm{range}\left( {\boldsymbol{A}}^*\right) ^\bot \!. \end{aligned}
```

等式 2-4 可以从 1 推导出来，利用了运算 `{}^*` 和 `{}^\bot` 是对合运算（即重复两次后恢复原状）的事实。

从 1（或 2）可以看出，`\mathbb {K}^n = \textrm{kernel}\left( {\boldsymbol{A}}\right) \oplus \, \textrm{range}\left( {\boldsymbol{A}}^*\right) `，并且任何 `{\boldsymbol{x}} \in \mathbb {K}^n` 都可以唯一地写成 `{\boldsymbol{x}} = {\boldsymbol{x}}_1 + {\boldsymbol{x}}_2`，其中 `{\boldsymbol{x}}_1 \in \textrm{kernel}\left( {\boldsymbol{A}}\right) ` 且 `{\boldsymbol{x}}_2 \in \textrm{range}\left( {\boldsymbol{A}}^*\right) `。因此，我们有 `{\boldsymbol{A}}x = {\boldsymbol{Ax}}_2`，并且映射 `{\boldsymbol{x}}\mapsto {\boldsymbol{Ax}}` 是从 `\textrm{range}\left( {\boldsymbol{A}}^*\right) ` 到 `\textrm{range}\left( {\boldsymbol{A}}\right) ` 的线性同构。特别地，`\textrm{rank}\left( {\boldsymbol{A}}\right) =\textrm{rank}\left( {\boldsymbol{A}}^*\right) `。




让我们考虑以下问题：对于给定的向量，
$$
{\boldsymbol{a}}_1\ =\ \left[ \begin{array}{cccc} a_{11}\\ a_{21}\\ \vdots \\ a_{m1}\\ \end{array}\right] \!,\quad {\boldsymbol{a}}_2\ =\ \left[ \begin{array}{cccc} a_{12}\\ a_{22}\\ \vdots \\ a_{m2}\\ \end{array}\right] \!,\quad \dots ,\quad {\boldsymbol{a}}_n\ =\ \left[ \begin{array}{cccc} a_{1n}\\ a_{2n}\\ \vdots \\ a_{mn}\\ \end{array}\right] \!,\quad {\boldsymbol{b}}\ =\ \left[ \begin{array}{cccc} b_1\\ b_2\\ \vdots \\ b_m\\ \end{array}\right]
$$
在 $\mathbb {K}^m$ 中，将 ${\boldsymbol{b}}$ 表示为 $A = \left\{ {\boldsymbol{a}}_1,{\boldsymbol{a}}_2,\dots ,{\boldsymbol{a}}_n\right\}$ 的线性组合。

该问题有解的必要且充分条件是 ${\boldsymbol{b}}$ 属于由 *A* 生成的子空间 *W*。此外，当解存在时，解是唯一的当且仅当 *A* 线性无关。当无解时，我们的目标是在 *W* 中找到一个在某种意义上是 ${\boldsymbol{b}}$ 的最佳近似的元素；当解不唯一时，目标是找到一个在某种意义上是标准的解。如果 *A* 是 $\mathbb {K}^m$ 的一个标准正交基（因此 $m = n$），那么这个问题不过是获得 ${\boldsymbol{b}}$ 的傅里叶展开。如果 *A* 是一个标准正交系（$n \leqq m$），解就是 ${\boldsymbol{b}}$ 在 *W* 上的正交投影
$$
\left\langle {{\boldsymbol{a}}_1}\bigm |{{\boldsymbol{b}}}\right\rangle {\boldsymbol{a}}_1+\left\langle {{\boldsymbol{a}}_2}\bigm |{{\boldsymbol{b}}}\right\rangle {\boldsymbol{a}}_2+\cdots +\left\langle {{\boldsymbol{a}}_n}\bigm |{{\boldsymbol{b}}}\right\rangle {\boldsymbol{a}}_n
$$

在一般情况下，令
$$
{\boldsymbol{A}} = \Big [ {\boldsymbol{a}}_1 \ {\boldsymbol{a}}_2\ \cdots \ {\boldsymbol{a}}_n \Big ] = \left[ \begin{array}{cccc} a_{11}&{}a_{12}&{}\cdots &{}a_{1n}\\ a_{21}&{}a_{22}&{}\cdots &{}a_{2n}\\ \vdots &{}\vdots &{}&{}\vdots \\ a_{m1}&{}a_{m2}&{}\cdots &{}a_{mn}\\ \end{array}\right] \!,\qquad {\boldsymbol{x}}=\left[ \begin{array}{cccc} x_1\\ x_2\\ \vdots \\ x_n\\ \end{array}\right] \!,
$$
该问题是寻找 ${\boldsymbol{Ax}}={\boldsymbol{b}}$ 的精确解或近似解，并可归结为以下相互等价的问题：

1.  P1. 寻找 ${\boldsymbol{x}}\in \mathbb {K}^n$ 使得 $\left\| {\boldsymbol{b}}-{\boldsymbol{Ax}}\right\|$ 最小化，
2.  P2. 寻找 ${\boldsymbol{x}}\in \mathbb {K}^n$ 满足 ${\boldsymbol{A}}^*{\boldsymbol{Ax}}={\boldsymbol{A}}^*{\boldsymbol{b}}$。

P1 和 P2 的等价性证明如下。令 ${\boldsymbol{y}}_0=\textbf{proj}_{\textrm{range}\left( {\boldsymbol{A}}\right) }\left( {\boldsymbol{b}}\right)$，则
$$
\left\| {\boldsymbol{b}}-{\boldsymbol{y}}_0\right\| \ =\ \min _{{\boldsymbol{y}}\in \textrm{range}\left( {\boldsymbol{A}}\right) }\left\| {\boldsymbol{b}}-{\boldsymbol{y}}\right\| \!.
$$
选择 ${\boldsymbol{x}}_0\in \mathbb {K}^n$ 使得 ${\boldsymbol{y}}_0={\boldsymbol{Ax}}_0$，那么 ${\boldsymbol{x}}_0$ 是 P1 的一个解，并且 ${\boldsymbol{b}} - {\boldsymbol{Ax}}_0$ 与 $\textrm{range}\left( {\boldsymbol{A}}\right)$ 正交。因此，对于任意 ${\boldsymbol{x}}\in \mathbb {K}^n$，我们有
$$
0\ =\ \left\langle {\boldsymbol{b}}-{\boldsymbol{Ax}}_0\bigm |{\boldsymbol{Ax}}\right\rangle \ =\ \bigl \langle {\boldsymbol{A}}^*\left( {\boldsymbol{b}}-{\boldsymbol{Ax}}_0\right) \bigm |{\boldsymbol{x}}\bigr \rangle \!.
$$
由此可得 ${\boldsymbol{A}}^*{\boldsymbol{b}}-{\boldsymbol{A}}^*{\boldsymbol{Ax}}_0={\boldsymbol{0}}$，且 ${\boldsymbol{x}}_0$ 是 P2 的一个解。如果我们反向遵循此论证，可以证明 P2 的解也是 P1 的解。

通常，我们将线性方程 ${\boldsymbol{Ax}}={\boldsymbol{b}}$ 的所有解的集合称为*解集*或*解空间*。解集可能为空。如果非空，任何解 ${\boldsymbol{x_0}}$ 都可以唯一地写成 ${\boldsymbol{x}}_0={\boldsymbol{x}}_1+{\boldsymbol{x}}_2$，其中 ${\boldsymbol{x}}_1\in \textrm{kernel}\left( {\boldsymbol{A}}\right)$ 且 ${\boldsymbol{x}}_2\in \textrm{kernel}\left( {\boldsymbol{A}}\right) ^\bot$。因此，我们看到 ${\boldsymbol{Ax}}_0={\boldsymbol{Ax}}_2={\boldsymbol{b}}$ 且 $\left\| {{\boldsymbol{x}}_0}\right\| \geqq \left\| {{\boldsymbol{x}}_2}\right\|$，即 ${\boldsymbol{x}}_2$ 是具有最小范数的解。因此，我们可以得出结论：线性方程 ${\boldsymbol{Ax}}={\boldsymbol{b}}$ 在 $\textrm{kernel}\left( {\boldsymbol{A}}\right) ^\bot =\textrm{range}\,\bigl ({\boldsymbol{A}}^*\bigr )$ 中有唯一解 ${\boldsymbol{x}}_2$，并且解集表示为 ${\boldsymbol{x}}_2+\textrm{kernel}\left( {\boldsymbol{A}}\right)$。^(¹¹⁸)



对于定义在集合 $X$ 上、取值于 $\mathbb {K}$ 的一组函数 $\left\{ \varphi _1,\varphi _2,\dots ,\varphi _n\right\}$ 和另一个函数 $f$，考虑表达式
$$ f\left( x\right) \ =\ a_1\varphi _1\left( x\right) +a_2\varphi _2\left( x\right) +\dots +a_n\varphi _n\left( x\right) \qquad \quad \cdots \quad (\mathrm {*}) $$
其中 $a_1, a_2, \dots , a_n \in \mathbb {K}$。对于*采样点* $x_1,x_2,\dots ,x_m\in X$，我们称 $f\left( x_1\right) \!, f\left( x_2\right) \!, \dots , f\left( x_m\right)$ 为*采样值*。我们考虑寻找满足 $(*)$ 式在每个采样点都成立的解 $a_1,a_2,\dots ,a_n$ 的问题。这等价于求解线性方程
$$ \left[ \begin{array}{cccc} \varphi _1\left( x_1\right) &{}\varphi _2\left( x_1\right) &{}\cdots &{}\varphi _n\left( x_1\right) \\ \varphi _1\left( x_2\right) &{}\varphi _2\left( x_2\right) &{}\cdots &{}\varphi _n\left( x_2\right) \\ \vdots &{}\vdots &{}&{}\vdots \\ \varphi _1\left( x_m\right) &{}\varphi _2\left( x_m\right) &{}\cdots &{}\varphi _n\left( x_m\right) \\ \end{array}\right] \left[ \begin{array}{cccc} a_1\\ a_2\\ \vdots \\ a_n\\ \end{array}\right] \ =\ \left[ \begin{array}{cccc} f\left( x_1\right) \\ f\left( x_2\right) \\ \vdots \\ f\left( x_m\right) \\ \end{array}\right] \!.\qquad \quad \cdots \quad (\mathrm {**}) $$
这进一步等价于求解方程
$$ \sum _{i=1}^m\,\biggl |f\left( x_i\right) -\sum _{j=1}^na_j\varphi _j\left( x_i\right) \biggr |²\ =\ 0.\qquad \qquad \cdots \quad (***) $$
当 $(**)$ 无解时，我们尝试寻找使 $(***)$ 式左边*平方误差*最小的解。为了找到这个近似解，我们使用第 6.4 节讨论的最小二乘法。NumPy 提供了最小二乘法的函数，因此我们通过求解线性方程和使用该函数来比较结果。

**程序**：`lstsqr2.py`

**第 4–9 行**：一维布朗运动的样本函数将使用 1000 个采样点（通过等分区间 $\left[ 0,1\right]$ 获得），用 30 次多项式函数进行最小二乘法近似。

**第 11 行**：使用 `linalg.solve` 求解方程 ${\boldsymbol{A}}^*{\boldsymbol{Ax}}={\boldsymbol{A}}^*{\boldsymbol{y}}$。

**第 12 行**：使用 `linalg.lstsq` 寻找最小二乘近似。高阶幂运算很可能因信息丢失而导致误差。由于 `linalg.lstsq` 考虑了这一点，它给出了稍好的近似精度（图 10.1）。为了进一步提高近似精度，我们需要使用正交多项式，如切比雪夫多项式和勒让德多项式。¹¹⁹

![图 10.1](img/524968_1_En_10_Fig1_HTML.png)

图 10.1

使用多项式的最小二乘近似

在二维平面中运动的点可以视为函数 $f: [a, b] \rightarrow \mathbb {R}²$。将 $\mathbb {R}²$ 与 $\mathbb {C}$ 等同，我们将 $f$ 视为复值函数，并对其进行最小二乘近似。这里，我们使用第 1.8 节中程序 `tablet.py` 获得的数据文件 `tablet.txt`，并尝试用 $f:\left[ 0,1\right] \rightarrow \mathbb {C}$ 来近似 $\mathbb {C}$ 上的手写字符。函数 $f$ 表示笔画顺序（图 10.2），从 $f\left( 0\right)$ 开始，到 $f\left( 1\right)$ 结束。我们尝试通过改变函数系和改变函数数量 $n$ 来寻找近似。采样点将 $\left[ 0,1\right]$ 分成 $\texttt {m}$ 等份。

![图 10.2](img/524968_1_En_10_Fig2_HTML.png)

图 10.2

将复平面上运动的点视为取值于 $\mathbb {C}$ 的函数

**程序**：`moji.py`

**第 5–8 行**：从 `tablet.txt` 读取复数序列作为采样值。将对应的采样点 $x_1, x_2, \dots , x_m$ 均匀放置在 [0, 1] 上，其中 $m$ 是序列中的项数。

**第 10–20 行**：定义以下三个函数系：

*   **二值函数**：由下式定义的函数系 $\left\{ 1_{x_0},\,1_{x_1},\,\dots ,\,1_{x_n}\right\}$
    $$ 1_{x_k}\left( x\right) \ =\ \left\{ \begin{array}{ll} 0\quad &{}\text {if} \quad x<x_k \\ \quad &{} \text {if}\quad x_k\leqq x \\ \end{array} \right. $$
    其中点 $0=x_0<x_1<\dots <x_{n-1}<x_n=1$ 将 [0, 1] 等分。

*   **傅里叶级数**：函数系 $\left\{ e_{-n/2},\,\dots ,\ e_{-1},\,e_0,\ e_1,\,\dots ,\,e_{n/2}\right\}$，其中 $e_k\left( x\right) =e^{2\pi ikx}$。

*   **多项式**：由 $k$ 次勒让德多项式 $p_k\left( x\right)$ 组成的函数系 $\left\{ p_0,\,p_1\,\dots ,\,p_n\right\}$。¹²⁰

![图 10.3](img/524968_1_En_10_Fig3_HTML.png)

图 10.3

最小二乘近似



函数 `phi1`、`phi2` 和 `phi3` 分别返回三种系统 $\left\{ \varphi _1,\varphi _2,\dots ,\varphi _n\right\}$ 的矩阵
$$
\left[ \begin{array}{cccc}
\varphi _0\left( x_1\right) &{}\varphi _1\left( x_1\right) &{}\cdots &{}\varphi _n\left( x_1\right) \\
\varphi _0\left( x_2\right) &{}\varphi _1\left( x_2\right) &{}\cdots &{}\varphi _n\left( x_2\right) \\
\vdots &{}\vdots &{}&{}\vdots \\
\varphi _0\left( x_m\right) &{}\varphi _1\left( x_m\right) &{}\cdots &{}\varphi _n\left( x_m\right) \\
\end{array}\right]
$$
其形状为 $(m,n+1)$。

**第 22–32 行**：绘制了由二元函数（上）、傅里叶级数（中）和多项式（下）估计的函数图像，其中 $n=8, 16, 32, 64, 128$（图 10.3）。

## 10.2 广义逆与奇异值分解

设 ${\boldsymbol{A}}$ 是 $\mathbb {K}$ 上形状为 $(m, n)$ 的矩阵，${\boldsymbol{P}}$ 和 ${\boldsymbol{Q}}$ 分别是 $\textrm{range}\left( {\boldsymbol{A}}^*\right)$ 和 $\textrm{range}\left( {\boldsymbol{A}}\right)$ 上的正交投影（图 10.4）。如上一节开头所述，我们有 $\mathbb {K}^n = \textrm{kernel}\left( {\boldsymbol{A}}\right) \oplus \,\textrm{range}\left( {\boldsymbol{A}}^*\right)$，且由 ${\boldsymbol{A}}$ 表示的线性映射在 $\textrm{range}\left( {\boldsymbol{A}}^*\right)$ 上的限制 ${\boldsymbol{f}}$ 是从 $\textrm{range}\left( {\boldsymbol{A}}^*\right)$ 到 $\textrm{range}\left( {\boldsymbol{A}}\right)$ 的同构映射。由于对于任意 ${\boldsymbol{x}} \in \mathbb {K}^n$，有 ${\boldsymbol{x}} - {\boldsymbol{Px}} \in \textrm{range}\left( {\boldsymbol{A}}^*\right) ^\bot = \textrm{kernel}\left( {\boldsymbol{A}}\right)$，因此
$$
{\boldsymbol{0}}\ =\ {\boldsymbol{A}}\left( {\boldsymbol{x}} - {\boldsymbol{Px}}\right) \ =\ {\boldsymbol{Ax}} - {\boldsymbol{APx}}.
$$
由此可得 ${\boldsymbol{A}} = {\boldsymbol{AP}}$。类似地，我们有 ${\boldsymbol{A}} = {\boldsymbol{QA}}$ 和 ${\boldsymbol{A}}^* = {\boldsymbol{A}}^*{\boldsymbol{Q}} = {\boldsymbol{PA}}^*$。

利用逆线性映射 ${\boldsymbol{f}}^{-1}: \textrm{range}\left( {\boldsymbol{A}}\right) \rightarrow \textrm{range}\left( {\boldsymbol{A}}^*\right)$，我们定义线性映射 ${\boldsymbol{g}}: \mathbb {K}^m \rightarrow \mathbb {K}^n$ 如下：
$$
{\boldsymbol{g}}\left( {\boldsymbol{y}}\right) \ {\mathop {=}\limits ^\textrm{def}}\ {\boldsymbol{f}}^{-1}\left( {\boldsymbol{Qy}}\right) \qquad ({\boldsymbol{y}}\in \mathbb {K}^m).
$$
${\boldsymbol{g}}$ 的表示矩阵记为 ${\boldsymbol{A}}^\dagger$，称为 ${\boldsymbol{A}}$ 的 *Moore-Penrose 广义逆矩阵*。它满足以下性质 1–5：
$$
\begin{aligned}
\begin{array}{lll}
1\. {\boldsymbol{A}}^\dagger \ =\ {\boldsymbol{A}}^\dagger {\boldsymbol{Q}}\ =\ {\boldsymbol{P}}{\boldsymbol{A}}^\dagger , {\phantom {+}}&{} 2\. {\boldsymbol{A}}^\dagger {\boldsymbol{A}}\ =\ {\boldsymbol{P}}, {\phantom {+++}} &{} 3\. {\boldsymbol{A}}{\boldsymbol{A}}^\dagger \ =\ {\boldsymbol{Q}},\\
4\. {\boldsymbol{A}}^{\dagger \dagger }\ =\ {\boldsymbol{A}},&{} 5\. \bigl ({\boldsymbol{A}}^\dagger \bigr )^*\ =\ \left( {\boldsymbol{A}}^*\right) ^\dagger . \\
\end{array}
\end{aligned}
$$

![图 10.4](img/524968_1_En_10_Fig4_HTML.png)

图 10.4

${\boldsymbol{P}}$ 与 ${\boldsymbol{Q}}$ 之间的关系



由于 $\textrm{range}\,\bigl ({\boldsymbol{A}}^\dagger \bigr )=\textrm{range}\left( {\boldsymbol{A}}^*\right)$，因此有 ${\boldsymbol{P}}{\boldsymbol{A}}^\dagger ={\boldsymbol{A}}^\dagger$。进一步，对于任意 ${\boldsymbol{y}}\in \mathbb {K}^m$，我们有
$$ {\boldsymbol{A}}^\dagger {\boldsymbol{Qy}}\ =\ {\boldsymbol{f}}^{-1}\left( {\boldsymbol{QQy}}\right) \ =\ {\boldsymbol{f}}^{-1}\left( {\boldsymbol{Qy}}\right) \ =\ {\boldsymbol{A}}^\dagger {\boldsymbol{y}}, $$
因此 ${\boldsymbol{A}}^\dagger {\boldsymbol{Q}}={\boldsymbol{A}}^\dagger$。因为
$$ {\boldsymbol{A}}^\dagger {\boldsymbol{Ax}}\ =\ {\boldsymbol{f}}^{-1}\left( {\boldsymbol{QAx}}\right) =\ {\boldsymbol{f}}^{-1}\left( {\boldsymbol{Ax}}\right) \ =\ {\boldsymbol{f}}^{-1}\left( {\boldsymbol{APx}}\right) \ =\ {\boldsymbol{f}}^{-1}\,\bigl ({\boldsymbol{f}}\left( {\boldsymbol{Px}}\right) \bigr )\ =\ {\boldsymbol{Px}} $$
对任意 ${\boldsymbol{x}}\in \mathbb {K}^n$ 成立，我们有 ${\boldsymbol{A}}^\dagger {\boldsymbol{A}}={\boldsymbol{P}}$。因为
$$ {\boldsymbol{A}}{\boldsymbol{A}}^\dagger {\boldsymbol{y}}\ =\ {\boldsymbol{f}}\,\bigl ({\boldsymbol{f}}^{-1}\left( {\boldsymbol{Qy}}\right) \bigr )\ =\ {\boldsymbol{Qy}} $$
对任意 ${\boldsymbol{y}}\in \mathbb {K}^m$ 成立，我们有 ${\boldsymbol{AA}}^\dagger ={\boldsymbol{Q}}$。

反之，性质 ${\boldsymbol{A}}^\dagger {\boldsymbol{Q}}={\boldsymbol{A}}^\dagger$ 和 ${\boldsymbol{A}}^\dagger {\boldsymbol{A}}={\boldsymbol{P}}$ 刻画了广义逆 ${\boldsymbol{A}}^\dagger$。事实上，设 ${\boldsymbol{A}}'$ 是一个形状为 (*n*, *m*) 的矩阵，满足 ${\boldsymbol{A}}'{\boldsymbol{Q}}={\boldsymbol{A}}'$ 和 ${\boldsymbol{A}}'{\boldsymbol{A}}={\boldsymbol{P}}$。对于任意 ${\boldsymbol{y}}\in \mathbb {K}^m$，选择 ${\boldsymbol{x}} \in \mathbb {K}^n$ 使得 ${\boldsymbol{Qy}}={\boldsymbol{Ax}}$。那么，我们有
$$ {\boldsymbol{A}}'{\boldsymbol{y}}\ =\ {\boldsymbol{A}}'{\boldsymbol{Qy}}\ =\ {\boldsymbol{A}}'{\boldsymbol{Ax}}\ =\ {\boldsymbol{Px}}. $$
如果将 ${\boldsymbol{A}}'$ 替换为 ${\boldsymbol{A}}^\dagger$，此式同样成立，即 ${\boldsymbol{A}}^\dagger {\boldsymbol{y}}={\boldsymbol{Px}}$。因此，对于任意 ${\boldsymbol{y}}$，我们有 ${\boldsymbol{A}}'{\boldsymbol{y}}={\boldsymbol{A}}^\dagger {\boldsymbol{y}}$。由此可得 ${\boldsymbol{A}}'={\boldsymbol{A}}^\dagger$。

现在，由于 ${\boldsymbol{AP}}={\boldsymbol{A}}$ 和 ${\boldsymbol{AA}}^\dagger ={\boldsymbol{Q}}$，我们刚刚证明的广义逆矩阵的唯一性意味着 ${\boldsymbol{A}}^\dagger$ 的广义逆必须是 ${\boldsymbol{A}}$，即 ${\boldsymbol{A}}^{\dagger \dagger } = {\boldsymbol{A}}$。

最后，我们来证明性质 5。对 1 和 3 中的等式 ${\boldsymbol{A}}^\dagger \ =\ {\boldsymbol{P}}{\boldsymbol{A}}^\dagger$ 和 ${\boldsymbol{AA}}^\dagger = {\boldsymbol{Q}}$ 两边取伴随矩阵，我们有
$$ \bigl ({\boldsymbol{A}}^\dagger \bigr )^*\ =\ \bigl ({\boldsymbol{A}}^\dagger \bigr )^*{\boldsymbol{P}}^* = \bigl ({\boldsymbol{A}}^\dagger \bigr )^*{\boldsymbol{P}} $$
以及
$$ \bigl ({\boldsymbol{A}}^\dagger \bigr )^*{\boldsymbol{A}}^*={\boldsymbol{Q}}^* = {\boldsymbol{Q}}. $$
因此，根据其唯一性，${\boldsymbol{A}}^*$ 的广义逆是 $\bigl ({\boldsymbol{A}}^\dagger \bigr )^*$，即 $\bigl ({\boldsymbol{A}}^*\bigr )^\dagger = \bigl ({\boldsymbol{A}}^\dagger \bigr )^*$。



广义逆矩阵在某种意义上给出了上一节中问题 P2 的唯一解。事实上，由于 $${\boldsymbol{A}}^*{\boldsymbol{AA}}^\dagger {\boldsymbol{b}}\ =\ {\boldsymbol{A}}^*{\boldsymbol{Qb}}\ =\ {\boldsymbol{A}}^*{\boldsymbol{b}}, $$ $${\boldsymbol{x}}={\boldsymbol{A}}^\dagger {\boldsymbol{b}}$$ 是方程 $${\boldsymbol{A}}^*{\boldsymbol{Ax}}={\boldsymbol{A}}^*{\boldsymbol{b}}$$ 对于 $${\boldsymbol{v}}\in \mathbb {K}^m$$ 的一个解。此外，它是 $$\textrm{range}\,\bigl ({\boldsymbol{A}}^*\bigr )$$ 中的唯一解。方程 $${\boldsymbol{A}}^*{\boldsymbol{Ax}}={\boldsymbol{A}}^*{\boldsymbol{b}}$$ 的解空间表示为 $${\boldsymbol{A}}^\dagger {\boldsymbol{b}}+\textrm{kernel}\left( {\boldsymbol{A}}\right) $$，而 $${\boldsymbol{A}}^\dagger {\boldsymbol{b}}$$ 是解空间中范数最小的解。

由于 $${\boldsymbol{A}}^*{\boldsymbol{A}}$$ 是一个非负厄米特矩阵，其特征值均为非负。假设其非零特征值（计入重数）为 $${\sigma _1}²,{\sigma _2}²,\dots ,{\sigma _k}²$$，其中 $$\sigma _i$$ 是正实数。我们可以选取相应的特征向量 $${\boldsymbol{v}}_1,{\boldsymbol{v}}_2,\dots ,{\boldsymbol{v}}_k$$，使其构成 $$\textrm{range}\left( {\boldsymbol{A}}^*\right) =\textrm{kernel}\left( {\boldsymbol{A}}\right) ^\bot $$ 的一个标准正交基。令

$$ {\boldsymbol{w}}_i\ {\mathop {=}\limits ^\textrm{def}}\ \frac{{\boldsymbol{Av}}_i}{\sigma _i}\qquad (i=1,2,\dots ,k), $$

则 $$\left\{ {\boldsymbol{w}}_1,{\boldsymbol{w}}_2,\dots ,{\boldsymbol{w}}_k\right\}$$ 构成 $$\textrm{range}\left( {\boldsymbol{A}}\right) =\textrm{kernel}\left( {\boldsymbol{A}}^*\right) ^\bot $$ 的一个标准正交基，因为

$$ \left\langle {{\boldsymbol{w}}_i}\bigm |{{\boldsymbol{w}}_j}\right\rangle \ =\ \Bigl \langle {\frac{{\boldsymbol{Av}}_i}{\sigma _i}}\Bigm |{\frac{{\boldsymbol{Av}}_j}{\sigma _j}}\Bigr \rangle \ =\ \frac{\left\langle {{\boldsymbol{A}}^*{\boldsymbol{Av}}_i}\bigm |{{\boldsymbol{v}}_j}\right\rangle }{\sigma _i\sigma _j} \ =\ \frac{\left\langle {{\sigma _i}²{\boldsymbol{v}}_i}\bigm |{{\boldsymbol{v}}_j}\right\rangle }{\sigma _i\sigma _j} \ =\ \frac{\sigma _i}{\sigma _j}\left\langle {{\boldsymbol{v}}_i}\bigm |{{\boldsymbol{v}}_j}\right\rangle \ =\ \delta _{ij}. $$

由于对于 $$i=1,2,\dots ,k$$ 有 $${\boldsymbol{Av}}_i\ =\ \sigma _i{\boldsymbol{w}}_i$$，线性映射 $${\boldsymbol{f}}:\textrm{range}\left( {\boldsymbol{A}}^*\right) \rightarrow \textrm{range}\left( {\boldsymbol{A}}\right)$$ 及其逆映射 $${\boldsymbol{f}}^{-1}:\textrm{range}\left( {\boldsymbol{A}}\right) \rightarrow \textrm{range}\left( {\boldsymbol{A}}^*\right)$$ 分别由以下矩阵表示

$$ \left[ \begin{array}{cccc} \,\sigma _1\,&{}0&{}\cdots &{}0\\ 0&{}\,\sigma _2\,&{}\cdots &{}0\\ \vdots &{}\vdots &{}\,\ddots \,&{}\vdots \\ 0&{}0&{}\cdots &{}\,\sigma _k\,\\ \end{array}\right] \quad \text {和}\quad \left[ \begin{array}{cccc} \,\frac{1}{\sigma _1}\,&{}0&{}\cdots &{}0\\ 0&{}\,\frac{1}{\sigma _2}\,&{}\cdots &{}0\\ \vdots &{}\vdots &{}\,\ddots \,&{}\vdots \\ 0&{}0&{}\cdots &{}\,\frac{1}{\sigma _k}\,\\ \end{array}\right] $$

令

$$ {\boldsymbol{V}}\ {\mathop {=}\limits ^\textrm{def}}\ \left[ \begin{array}{cccc} {\boldsymbol{v}}_1&{}{\boldsymbol{v}}_2&{}\cdots &{}{\boldsymbol{v}}_k\\ \end{array}\right] \quad \text {和}\quad {\boldsymbol{W}}\ {\mathop {=}\limits ^\textrm{def}}\ \left[ \begin{array}{cccc} {\boldsymbol{w}}_1&{}{\boldsymbol{w}}_2&{}\cdots &{}{\boldsymbol{w}}_k\\ \end{array}\right] $$

分别为由列向量 $$\left\{ {\boldsymbol{v}}_1,{\boldsymbol{v}}_2,\dots ,{\boldsymbol{v}}_k\right\}$$ 和 $$\left\{ {\boldsymbol{w}}_1,{\boldsymbol{w}}_2,\dots ,{\boldsymbol{w}}_k\right\}$$ 构成的 $$n\times k$$ 矩阵 $${\boldsymbol{V}}$$ 和 $$m\times k$$ 矩阵 $${\boldsymbol{W}}$$。令 $$\left\{ {\boldsymbol{e}}_1,{\boldsymbol{e}}_2,\dots ,{\boldsymbol{e}}_n\right\}$$ 为 $$\mathbb {K}^n$$ 的标准基。由于

$$ {\boldsymbol{Pe}}_j\ =\ \sum _{i=1}^k\left\langle {{\boldsymbol{v}}_i}\bigm |{{\boldsymbol{e}}_j}\right\rangle {\boldsymbol{v}}_i\ =\ \sum _{i=1}^k\overline{v_{ji}}{\boldsymbol{v}}_i, $$

$${\boldsymbol{V}}^*$$ 是在 $$\mathbb {K}^n$$ 的标准基和 $$\textrm{range}\left( {\boldsymbol{A}}^*\right)$$ 的基 $$\left\{ {\boldsymbol{v}}_1,{\boldsymbol{v}}_2,\dots ,{\boldsymbol{v}}_k\right\}$$ 下，到 $$\textrm{range}\left( {\boldsymbol{A}}^*\right)$$ 的正交投影的表示矩阵。另一方面，$$\textrm{range}\left( {\boldsymbol{A}}\right)$$ 嵌入到 $$\mathbb {K}^m$$ 的映射在 range( $${\boldsymbol{A}}$$ ) 的基 $$\left\{ {\boldsymbol{w}}_1,{\boldsymbol{w}}_2,\dots ,{\boldsymbol{w}}_k\right\}$$ 和 $$\mathbb {K}^m$$ 的标准基 $$\left\{ {\boldsymbol{f}}_1,{\boldsymbol{f}}_2,\dots ,{\boldsymbol{f}}_m\right\}$$ 下由 $${\boldsymbol{W}}$$ 表示，因为

$$ {\boldsymbol{w}}_j\ =\ \sum _{i=1}^m\left\langle {{\boldsymbol{f}}_i}\bigm |{{\boldsymbol{w}}_j}\right\rangle {\boldsymbol{f}}_i\ =\ \sum _{i=1}^mw_{ij}{\boldsymbol{f}}_i. $$

根据这些结果，我们有

$$ {\boldsymbol{A}}\,=\,{\boldsymbol{W}}\left[ \begin{array}{cccc} \,\sigma _1\,&{}0&{}\cdots &{}0\\ 0&{}\,\sigma _2\,&{}\cdots &{}0\\ \vdots &{}\vdots &{}\,\ddots \,&{}\vdots \\ 0&{}0&{}\cdots &{}\,\sigma _k\,\\ \end{array}\right] {\boldsymbol{V}}^*\!. $$

类似地，我们有

$$ {\boldsymbol{A}}^\dagger \,=\,{\boldsymbol{V}}\left[ \begin{array}{cccc} \frac{1}{\sigma _1}&{}0&{}\cdots &{}0\\[4pt] 0&{}\frac{1}{\sigma _2}&{}\cdots &{}0\\[4pt] \vdots &{}\vdots &{}\,\ddots \,&{}\vdots \\[4pt] 0&{}0&{}\cdots &{}\frac{1}{\sigma _k}\\ \end{array}\right] {\boldsymbol{W}}^*\!. $$

**定理 10.1（奇异值分解）**

设 $${\boldsymbol{A}}$$ 是一个形状为 (*m*, *n*) 的矩阵，并设

$$ {\sigma _1}²\ \geqq \ {\sigma _2}²\ \geqq \ \cdots \ \geqq {\sigma _k}²\ >\ 0\quad (\sigma _i \text { 是正实数}) $$

为 $${\boldsymbol{A}}^*{\boldsymbol{A}}$$ 的非零特征值。那么，存在一个 *m* 阶酉矩阵 $${\boldsymbol{U}}_1$$，一个 *n* 阶酉矩阵 $${\boldsymbol{U}}_2$$ 和一个形状为 $$\left( m,n\right)$$ 的矩阵 $${\boldsymbol{\Sigma }}$$，使得

$$ {\boldsymbol{A}}\ =\ {\boldsymbol{U}}_1{\boldsymbol{\Sigma }}{\boldsymbol{U}}_2,\quad {\boldsymbol{\Sigma }}\ =\ \left[ \begin{array}{ccc|ccc} \,\sigma _1\,&{}\cdots &{}0&{}\,0\,&{}\,\cdots \,&{}\,0\,\\ \vdots &{}\,\ddots \,&{}\vdots &{}\vdots &{}&{}\vdots \\ 0&{}\cdots &{}\,\sigma _k\,&{}0&{}\cdots &{}0\\ \hline 0&{}\cdots &{}0&{}0&{}\cdots &{}0\\ \vdots &{}\cdots &{}\vdots &{}\vdots &{}&{}\vdots \\ 0&{}\cdots &{}0&{}0&{}\cdots &{}0\\ \end{array} \right] \!. $$

我们称 $$\sigma _1,\,\sigma _2,\,\dots ,\,\sigma _k$$ 为 $${\boldsymbol{A}}$$ 的*奇异值*。

**证明**

设 $$\left\{ {\boldsymbol{w}}_{k+1},{\boldsymbol{w}}_{k+2},\dots ,{\boldsymbol{w}}_m\right\}$$ 为 $$\textrm{kernel}\left( {\boldsymbol{A}}^*\right)$$ 的一个标准正交基。由此，连同 range( $${\boldsymbol{A}}$$ ) 的标准正交基 $$\left\{ {\boldsymbol{w}}_1,{\boldsymbol{w}}_2,\dots ,{\boldsymbol{w}}_k\right\}$$，我们得到 $$\mathbb {K}^m$$ 的一个标准正交基和一个酉矩阵

$$ {\boldsymbol{U}}_1\ =\ \left[ \begin{array}{cccccccc} {\boldsymbol{w}}_1&{\boldsymbol{w}}_2&\cdots &{\boldsymbol{w}}_k&{\boldsymbol{w}}_{k+1}&\cdots &{\boldsymbol{w}}_m \end{array}\right] \!\!. $$

另一方面，通过连接 range( $${\boldsymbol{A}}^*)$$ 的标准正交基 $$\left\{ {\boldsymbol{v}}_1,{\boldsymbol{v}}_2,\dots ,{\boldsymbol{v}}_k\right\}$$ 和 $$\textrm{kernel}\left( {\boldsymbol{A}}\right)$$ 的一个标准正交基 $$\left\{ {\boldsymbol{v}}_{k+1},{\boldsymbol{v}}_{k+2},\dots ,{\boldsymbol{v}}_n\right\}$$，我们得到 $$\mathbb {K}^n$$ 的一个标准正交基和酉矩阵

$$ {{\boldsymbol{U}}_2}^*\ =\ \left[ \begin{array}{cccccccc} {\boldsymbol{v}}_1&{\boldsymbol{v}}_2&\cdots &{\boldsymbol{v}}_k&{\boldsymbol{v}}_{k+1}&\cdots &{\boldsymbol{v}}_n \end{array}\right] \!\!. $$

利用这些 $${\boldsymbol{U}}_1$$ 和 $${\boldsymbol{U}}_2$$，我们得到上述所需的等式。$$\blacksquare$$

由 $${\boldsymbol{A}}$$ 的奇异值分解 $${\boldsymbol{A}}={\boldsymbol{U}}_1{\boldsymbol{\Sigma }}{\boldsymbol{U}}_2$$，我们得到 $${\boldsymbol{A}}^*$$ 的奇异值分解 $${\boldsymbol{A}}^*\ =\ {{\boldsymbol{U}}_2}^*{\boldsymbol{\Sigma }}^*{{\boldsymbol{U}}_1}^*$$。因此，我们有

$$ {\boldsymbol{A}}^*{\boldsymbol{A}}\ =\ {{\boldsymbol{U}}_2}^*\left( {\boldsymbol{\Sigma }}^*{\boldsymbol{\Sigma }}\right) {\boldsymbol{U}}_2,\qquad {\boldsymbol{AA}}^*\ =\ {\boldsymbol{U}}_1\left( {\boldsymbol{\Sigma \Sigma }}^*\right) {{\boldsymbol{U}}_1}^*\!. $$

由于 $${\boldsymbol{\Sigma }}^*{\boldsymbol{\Sigma }}$$ 和 $${\boldsymbol{\Sigma \Sigma }}^*$$ 的正对角元素相同，因此 $${\boldsymbol{A}}$$ 和 $${\boldsymbol{A}}^*$$ 的奇异值也相同。将 $${\boldsymbol{\Sigma }}$$ 中的每个奇异值 $$\sigma _i$$ 替换为 $$\sigma ^{-1}_i$$ 后所得矩阵的转置是 $${\boldsymbol{\Sigma }}$$ 的广义逆 $${\boldsymbol{\Sigma }}^\dagger$$，并且我们有 $${\boldsymbol{A}}^\dagger$$ 的奇异值分解

$$\begin{aligned} {\boldsymbol{A}}^\dagger \ =\ {{\boldsymbol{U}}_2}^*{\boldsymbol{\Sigma }}^\dagger {\boldsymbol{U}}_1^* \end{aligned}$$

假设 $${\boldsymbol{A}}$$ 是一个方阵。利用 $${\boldsymbol{A}}$$ 的奇异值分解 $${\boldsymbol{A}}={\boldsymbol{U}}_1{\boldsymbol{\Sigma }}{\boldsymbol{U}}_2$$，定义

$$ \llbracket {{\boldsymbol{A}}}\rrbracket \ {\mathop {=}\limits ^\textrm{def}}\ {\boldsymbol{U}}^*_2{\boldsymbol{\Sigma U}}_2\. $$

则 $$\llbracket {{\boldsymbol{A}}}\rrbracket$$（绝对值矩阵）是一个半正定矩阵，并且由于 $${\boldsymbol{\Sigma }}^* = {\boldsymbol{\Sigma }}$$，我们有

$$ \llbracket {{\boldsymbol{A}}}\rrbracket ²\ =\ \left( {\boldsymbol{U}}^*_2{\boldsymbol{\Sigma U}}_2\right) ²\ =\ {\boldsymbol{U}}^*_2{\boldsymbol{\Sigma }}²{\boldsymbol{U}}_2\ =\ {\boldsymbol{A}}^*{\boldsymbol{A}}. $$

因此，$$\llbracket {{\boldsymbol{A}}}\rrbracket = \sqrt{{\boldsymbol{A}}^*{\boldsymbol{A}}}$$。令 $${\boldsymbol{V}}{\mathop {=}\limits ^\textrm{def}}{\boldsymbol{U}}_1{\boldsymbol{U}}_2$$，我们有以下等式：

$$ 1.\ {\boldsymbol{A}}\ =\ {\boldsymbol{V}}\llbracket {{\boldsymbol{A}}}\rrbracket \!,\qquad 2.\ \llbracket {{\boldsymbol{A}}}\rrbracket \ =\ {\boldsymbol{V}}^*{\boldsymbol{A}},\qquad 3.\ \llbracket {\boldsymbol{A}}^*\rrbracket \ =\ {\boldsymbol{V}}\llbracket {{\boldsymbol{A}}}\rrbracket {\boldsymbol{V}}^*\!,\qquad 4.\ {\boldsymbol{A}}^*\ =\ {\boldsymbol{V}}^*\llbracket {{\boldsymbol{A}}}^*\rrbracket \!. $$

公式 1 被认为是将复数 *z* 的极坐标表示 $$z=e^{i\theta }\left| z\right|$$ 推广到矩阵 $${\boldsymbol{A}}$$。

**练习 10.1**



证明上述等式 1–4。（提示：使用奇异值分解 `A* = U2* Σ U1*`。）

NumPy 提供了用于计算 Moore–Penrose 广义逆和奇异值分解的函数。

**程序**：`svd1.py`

**第 1 行**：给定一个一维数组，函数`diag`返回一个对角矩阵，其对角线元素是该数组的分量。

**第 2 行**：Moore–Penrose 广义逆`pinv`和奇异值分解`svd`定义在`linalg`模块中。

**第 4 行**：考虑一个矩阵 `A`，属于 `M_R(4,2)`。

**第 5 行**：计算 `A†`。

**第 6 行**：`svd(A)` 返回一个包含三个数组的元组：酉矩阵 `U1` 的数组、奇异值的一维数组以及酉矩阵 `U2` 的数组。

**第 7、8 行**：构造一个对角线上为奇异值的矩阵，对应于 `Σ`。

**第 9 行**：计算 `U1 Σ U2` 以确认其等于 `A`。

对于方阵 `A`，我们定义
`‖A‖_Tr =def Tr(⟦A⟧)`。
`‖A‖_Tr` 称为 `A` 的 *迹范数*。

### 练习 10.2
证明以下性质：

1.  `‖A‖_Tr = Σ_{i=1}^k σ_i`，其中 `σ_1, σ_2, …, σ_k` 是 `A` 的所有奇异值。

2.  `‖A‖_Tr ≥ 0`，且等式成立当且仅当 `A = O`。

3.  `‖cA‖_Tr = |c| ‖A‖_Tr`。

4.  `‖A + B‖_Tr ≤ ‖A‖_Tr + ‖B‖_Tr`。

对于阶为 *n* 的方阵 `A` 和 `B`，我们定义
`⟨A | B⟩_HS =def Tr(A* B)`
以及
`‖A‖_HS =def √(Tr(A* A))`。

### 练习 10.3
证明以下性质：

1.  `⟨· | ·⟩_HS` 是所有阶为 *n* 的方阵空间上的一个内积。

2.  `‖A‖_HS = (Σ_{i=1}^n Σ_{j=1}^n |a_{ij}|²)^{1/2}`，其中 `a_{ij}` 是 `A` 的 `(i,j)` 元素。

3.  `‖A‖_HS = (Σ_{i=1}^k |σ_i|²)^{1/2}`，其中 `σ_1, σ_2, …, σ_k` 是 `A` 的所有奇异值。`‖A‖_HS` 称为 `A` 的 *Hilbert–Schmidt 范数*。

### 练习 10.4
证明方阵 `A` 的最大奇异值等于 `A` 的谱半径（矩阵范数）。（提示：使用第 7.4 节所示的 `‖A* A‖ = ‖A‖²`。）

NumPy 的`linalg`模块有一个函数可以计算各种类型的矩阵范数，包括上述提到的范数，因此让我们使用它们。

**程序：** `svd2.py`

**第 5 行**：计算 `⟦A⟧`。

**第 7–9 行**：以三种不同方式计算 `A` 的迹范数。该范数也称为 *核范数*。

**第 11–13 行**：以三种不同方式计算 `A` 的 Hilbert–Schmidt 范数。该范数也称为 *Frobenius 范数*。

**第 15–18 行**：以三种不同方式计算 `A` 的 *条件数* ^(¹²¹)。条件数在数值分析中用作表示矩阵计算难度的参数之一。`linalg.norm(A, ord=2)` 计算 `A` 的最大奇异值。

## 10.3 张量积



在本节中，我们将介绍向量和线性空间的张量积概念。为此，我们需要做一些准备工作。

设 *V* 是域 $\mathbb {K}$ 上的一个线性空间，*W* 是 *V* 的一个子空间。对于 *V* 中的向量 $\boldsymbol{x}$ 和 $\boldsymbol{y}$，如果差 $\boldsymbol{x}-\boldsymbol{y}$ 属于 *W*，则记作 $\boldsymbol{x}\simeq _W\boldsymbol{y}$。那么，$\simeq _W$ 是 *V* 上的一个*等价关系*，即它满足以下性质：

1.  **自反性**：对所有 $\boldsymbol{x}\in V$，有 $\boldsymbol{x}\simeq _W\boldsymbol{x}$，
2.  **对称性**：对所有 $\boldsymbol{x}, \boldsymbol{y} \in V$，若 $\boldsymbol{x}\simeq _W\boldsymbol{y}$，则 $\boldsymbol{y}\simeq _W\boldsymbol{x}$，
3.  **传递性**：对所有 $\boldsymbol{x}, \boldsymbol{y}, \boldsymbol{z} \in V$，若 $\boldsymbol{x}\simeq _W\boldsymbol{y}$ 且 $\boldsymbol{y}\simeq _W\boldsymbol{z}$，则 $\boldsymbol{x}\simeq _W\boldsymbol{z}$。

**练习 10.5**

证明上述 $\simeq _W$ 的性质 1–3。

对于 $\boldsymbol{x} \in V$，我们定义
$$
\left[ \boldsymbol{x}\right] _W\ {\mathop {=}\limits ^\textrm{def}}\ \left\{ \boldsymbol{y}\in V\bigm |\boldsymbol{x}\simeq _W\boldsymbol{y}\right\} \!,
$$
并称 *V* 的这个子集为 $\boldsymbol{x}$ 关于等价关系 $\simeq _W$ 的*等价类*。注意，$\left[ \boldsymbol{x}\right] _W = \left[ \boldsymbol{y}\right] _W$ 当且仅当 $\boldsymbol{x}\simeq _W\boldsymbol{y}$，当且仅当 $\boldsymbol{y} \in \left[ \boldsymbol{x}\right] _W$。元素 $\boldsymbol{x}$ 称为类 $\left[ \boldsymbol{x}\right] _W$ 的一个*代表元*。$\left[ \boldsymbol{x}\right] _W$ 中的任何向量都可以作为代表元。所有不同等价类的族
$$
V/W\ {\mathop {=}\limits ^\textrm{def}}\ \left\{ \left[ \boldsymbol{x}\right] _W\bigm |\boldsymbol{x}\in V\right\} \!.
$$
称为 *V* 关于 *W* 和 $\simeq _W$ 的*商集*。

商集 *V*/*W* 以一种自然的方式具有线性空间结构，即加法定义为
$$
\left[ \boldsymbol{x}\right] _W+\left[ \boldsymbol{y}\right] _W\ {\mathop {=}\limits ^\textrm{def}}\ \left[ \boldsymbol{x}+\boldsymbol{y}\right] _W\qquad (\boldsymbol{x},\boldsymbol{y}\in V)
$$
标量乘法定义为
$$
a\left[ \boldsymbol{x}\right] _W\ {\mathop {=}\limits ^\textrm{def}}\ \left[ a\boldsymbol{x}\right] _W\qquad (a\in \mathbb {K}, \boldsymbol{x}\in V).
$$
我们称 *V*/*W* 为线性空间 *V* 关于其线性子空间 *W* 的*商线性空间*。

**练习 10.6**

证明上述加法和标量乘法是良定义的，即它们不依赖于类代表元 $\boldsymbol{x}$ 和 $\boldsymbol{y}$ 的选择。



现在，我们将介绍线性空间的张量积。设 `V` 和 `W` 是 `$\mathbb {K}$` 上的线性空间，并设 `$\mathcal {L}$` 是 `$V\times W$` 中元素的所有纯符号线性组合的集合：
$$
\sum _{i=1}^ka_i\left( {\boldsymbol{x}}_i, {\boldsymbol{y}}_i\right) \ =\ a_1\left( {\boldsymbol{x}}_1, {\boldsymbol{y}}_1\right) +a_2\left( {\boldsymbol{x}}_2, {\boldsymbol{y}}_2\right) +\cdots +a_k\left( {\boldsymbol{x}}_k, {\boldsymbol{y}}_k\right) \!,
$$
其中 `$a_1,a_2,\dots ,a_k\in \mathbb {K}$` 且 `$\left( {\boldsymbol{x}}_1, {\boldsymbol{y}}_1\right) $`, `$\left( {\boldsymbol{x}}_2, {\boldsymbol{y}}_2\right) $`, `$\dots , \left( {\boldsymbol{x}}_k, {\boldsymbol{y}}_k\right) \in V\times W$`。`$\mathcal {L}$` 是一个非常大的 `$\mathbb {K}$` 上的无限维线性空间。事实上，`$V\times W$` 中任何不同的元素 `$({\boldsymbol{x}}_1,{\boldsymbol{y}}_1)$`, `$({\boldsymbol{x}}_2,{\boldsymbol{y}}_2)$`, `$\dots , ({\boldsymbol{x}}_k,{\boldsymbol{y}}_k)$` 都是线性无关的。接下来，设 `$\mathcal {K}$` 是由所有向量
$$
\begin{array}{rcl}
\left( {\boldsymbol{x}}_1, {\boldsymbol{y}}\right) +\left( {\boldsymbol{x}}_2, {\boldsymbol{y}}\right) &{}-&{}\left( {\boldsymbol{x}}_1+{\boldsymbol{x}}_2, {\boldsymbol{y}}\right) \!,\\
\left( {\boldsymbol{x}}, {\boldsymbol{y}}_1\right) +\left( {\boldsymbol{x}}, {\boldsymbol{y}}_2\right) &{}-&{}\left( {\boldsymbol{x}}, {\boldsymbol{y}}_1+{\boldsymbol{y}}_2\right) \!,\\
a\left( {\boldsymbol{x}}, {\boldsymbol{y}}\right) &{}-&{}\left( a{\boldsymbol{x}}, {\boldsymbol{y}}\right) \!,\\
a\left( {\boldsymbol{x}}, {\boldsymbol{y}}\right) &{}-&{}\left( {\boldsymbol{x}}, a{\boldsymbol{y}}\right)
\end{array}
$$
（其中 `$a \in \mathbb {K}$`, `${\boldsymbol{x}}, {\boldsymbol{x}}_1, {\boldsymbol{x}}_2 \in V$` 且 `${\boldsymbol{y}}, {\boldsymbol{y}}_1, {\boldsymbol{y}}_2 \in W$`）生成的 `$\mathcal {L}$` 的线性子空间。我们将 `V` 和 `W` 的 *张量积线性空间* `$V \otimes _\mathbb {K} W$`（或简写为 `$V \otimes W$`）定义为 `$\mathcal {L}$` 模 `$\mathcal {K}$` 的商空间 `$\mathcal {L}/\mathcal {K}$`。`$({\boldsymbol{x}}, {\boldsymbol{y}}) \in V\times W$` 的等价类是 `$V \otimes W$` 的一个元素，记作 `${\boldsymbol{x}}\otimes {\boldsymbol{y}}$`。根据构造方式，以下等式在 `$V\otimes W$` 中成立：
$$
\begin{array}{rcl}
\left( {\boldsymbol{x}}_1\otimes {\boldsymbol{y}}\right) +\left( {\boldsymbol{x}}_2\otimes {\boldsymbol{y}}\right) &{}=&{}\left( {\boldsymbol{x}}_1+{\boldsymbol{x}}_2\right) \otimes {\boldsymbol{y}},\\
\left( {\boldsymbol{x}}\otimes {\boldsymbol{y}}_1\right) +\left( {\boldsymbol{x}}\otimes {\boldsymbol{y}}_2\right) &{}=&{}{\boldsymbol{x}}\otimes \left( {\boldsymbol{y}}_1+{\boldsymbol{y}}_2\right) \!,\\
a\left( {\boldsymbol{x}}\otimes {\boldsymbol{y}}\right) &{}=&{}\left( a{\boldsymbol{x}}\right) \otimes {\boldsymbol{y}},\\
a\left( {\boldsymbol{x}}\otimes {\boldsymbol{y}}\right) &{}=&{}{\boldsymbol{x}}\otimes \left( a{\boldsymbol{y}}\right) \!.
\end{array}
$$
假设 `V` 和 `W` 分别是维数为 `m` 和 `n` 的有限维空间，其基分别为 `$X = \{{\boldsymbol{v}}_1,{\boldsymbol{v}}_2,\dots ,{\boldsymbol{v}}_m\}$` 和 `$Y = \{{\boldsymbol{w}}_1,{\boldsymbol{w}}_2,\dots ,{\boldsymbol{w}}_n\}$`。那么，利用上述等式，对于任意元素 `${\boldsymbol{x}} = \displaystyle \sum _{i=1}^m{a_i{\boldsymbol{v}}_i} \in V \ (a_i \in \mathbb {K})$` 和 `${\boldsymbol{y}} = \displaystyle \sum _{j=1}^n{b_j{\boldsymbol{w}}_j} \in W$`（`$b_j \in \mathbb {K}$`），我们有
$$
{\boldsymbol{x}} \otimes {\boldsymbol{y}} = \sum _{ij}a_ib_j\left( {\boldsymbol{v}}_i\otimes {\boldsymbol{w}}_j\right) \!.
$$
因此，`$Z = \{{\boldsymbol{v}}_i\otimes {\boldsymbol{w}}_j|i=1,2,\dots ,m, j=1,2,\dots ,n\}$` 生成 `$V\otimes W$`。假设 `V` 和 `W` 分别配备了内积 `${\left\langle {\cdot }\bigm |{\cdot }\right\rangle }_V$` 和 `${\left\langle {\cdot }\bigm |{\cdot }\right\rangle }_W$`，并且 `X` 和 `Y` 是关于这些内积的标准正交基。我们定义一个函数 `$\varphi :\mathcal {L}\times \mathcal {L}\rightarrow \mathbb {K}$` 如下：
$$
\varphi \left( {\boldsymbol{\xi }}, {\boldsymbol{\eta }}\right) \ =\ \sum _{i=1}^k\sum _{j=1}^l\overline{a_i}b_j\bigl \langle {{\boldsymbol{x}}_i}\bigm |{{\boldsymbol{x}}'_j}\bigr \rangle _V\bigl \langle {{\boldsymbol{y}}_i}\bigm |{{\boldsymbol{y}}'_j}\bigr \rangle _W
$$
其中 `$\displaystyle {\boldsymbol{\xi }}=\sum _{i=1}^k{a_i\left( {\boldsymbol{x}}_i, {\boldsymbol{y}}_i\right) }, \displaystyle {\boldsymbol{\eta }}=\sum _{j=1}^l{b_j\bigl ({\boldsymbol{x}}'_j, {\boldsymbol{y}}'_j\bigr )} \in \mathcal {L}\ (a_i, b_j \in \mathbb {K}, {\boldsymbol{x}}_i, {\boldsymbol{x}}'_j \in V, {\boldsymbol{y}}_i, {\boldsymbol{y}}'_j \in W)$`。那么我们可以很容易地验证它是一个埃尔米特齐次线性形式，即
$$
\varphi \left( {\boldsymbol{\xi }},a{\boldsymbol{\eta }}+b{\boldsymbol{\zeta }}\right) \ =\ a\varphi \left( {\boldsymbol{\xi }},{\boldsymbol{\eta }}\right) + b\varphi \left( {\boldsymbol{\xi }},{\boldsymbol{\zeta }}\right) \quad \text {且}\quad \varphi \left( {\boldsymbol{\eta }},{\boldsymbol{\xi }}\right) \ =\ \overline{\varphi \left( {\boldsymbol{\xi }},{\boldsymbol{\eta }}\right) }
$$
对于所有 `$a, b \in \mathbb {K}$` 和 `${\boldsymbol{\xi }},{\boldsymbol{\eta }},{\boldsymbol{\zeta }} \in \mathcal {L}$`。此外，对于 `$\mathcal {K}$` 的任何生成元 `${\boldsymbol{\xi }}$` 和任何 `${\boldsymbol{\eta }} \in \mathcal {L}$`，我们看到 `$\varphi \left( {\boldsymbol{\xi }}, {\boldsymbol{\eta }}\right) = \varphi \left( {\boldsymbol{\eta }}, {\boldsymbol{\xi }}\right) = 0.$` 例如，对于 `${\boldsymbol{\xi }} = \left( {\boldsymbol{x}}_1, {\boldsymbol{y}}\right) +\left( {\boldsymbol{x}}_2, {\boldsymbol{y}}\right) -\left( {\boldsymbol{x}}_1+{\boldsymbol{x}}_2, {\boldsymbol{y}}\right) $`，我们看到
$$
\varphi \left( {\boldsymbol{\xi }},{\boldsymbol{\eta }}\right) \ =\ \varphi \,\bigl (\left( {\boldsymbol{x}}_1, {\boldsymbol{y}}\right) \!,{\boldsymbol{\eta }}\bigr ) +\varphi \,\bigl (\left( {\boldsymbol{x}}_2, {\boldsymbol{y}}\right) \!,{\boldsymbol{\eta }}\bigr ) - \varphi \,\bigl (\left( {\boldsymbol{x}}_1, {\boldsymbol{y}}\right) +\left( {\boldsymbol{x}}_2, {\boldsymbol{y}}\right) \!,{\boldsymbol{\eta }}\bigr )\ =\ 0\.
$$
由此可知 `$\varphi \left( \mathcal {K}\times \mathcal {L}\right) = \varphi \left( \mathcal {L}\times \mathcal {K}\right) = \{{\boldsymbol{0}}\}$`。因此，`$\varphi$` 诱导出一个在 `$V\otimes W$` 上定义的函数 `$\left\langle {\cdot }\bigm |{\cdot }\right\rangle $`，定义为
$$
\left\langle {\boldsymbol{\xi }}\bigm |{\boldsymbol{\eta }}\right\rangle \ =\ \sum _{i=1}^k\sum _{j=1}^l\overline{a_i}b_j\bigl \langle {{\boldsymbol{x}}_i}\bigm |{{\boldsymbol{x}}'_j}\bigr \rangle _V\bigl \langle {{\boldsymbol{y}}_i}\bigm |{{\boldsymbol{y}}'_j}\bigr \rangle _W
$$
其中 `$\displaystyle {\boldsymbol{\xi }}=\sum _{i=1}^k{a_i\left( {\boldsymbol{x}}_i \otimes {\boldsymbol{y}}_i\right) }, \displaystyle {\boldsymbol{\eta }}=\sum _{j=1}^l{b_j\bigl ({\boldsymbol{x}}'_j \otimes {\boldsymbol{y}}'_j\bigr )} \in V \otimes W$`。

练习 10.7



详细证明上述讨论的结果。



我们将证明 $\langle \cdot | \cdot \rangle$ 实际上是正定的。对于 $V \otimes W$ 中的任意元素 $\boldsymbol{\zeta} = \sum_{i=1}^m \sum_{j=1}^n c_{ij} (\boldsymbol{v}_i \otimes \boldsymbol{w}_j)$，我们有
$$
\begin{aligned}
\langle \boldsymbol{\zeta} | \boldsymbol{\zeta} \rangle &= \sum_{i=1}^m \sum_{j=1}^n \sum_{i'=1}^m \sum_{j'=1}^n \overline{c_{ij}} c_{i'j'} \langle \boldsymbol{v}_i | \boldsymbol{v}_{i'} \rangle_V \langle \boldsymbol{w}_j | \boldsymbol{w}_{j'} \rangle_W \\
&= \sum_{i=1}^m \sum_{j=1}^n \overline{c_{ij}} c_{ij} \langle \boldsymbol{v}_i | \boldsymbol{v}_i \rangle_V \langle \boldsymbol{w}_j | \boldsymbol{w}_j \rangle_W \\
&= \sum_{i=1}^m \sum_{j=1}^n |c_{ij}|² \geqq 0.
\end{aligned}
$$
这里，$\langle \boldsymbol{\zeta} | \boldsymbol{\zeta} \rangle = 0$ 当且仅当对所有 $i, j$ 有 $c_{ij} = 0$，当且仅当 $\boldsymbol{\zeta} = \boldsymbol{0}$。因此，我们发现 $\langle \cdot | \cdot \rangle$ 是正定的，并且它成为 $V \otimes W$ 上的一个内积。因为
$$
\langle \boldsymbol{v}_i \otimes \boldsymbol{w}_j | \boldsymbol{v}_k \otimes \boldsymbol{w}_l \rangle = \langle \boldsymbol{v}_i | \boldsymbol{v}_k \rangle_V \langle \boldsymbol{w}_j | \boldsymbol{w}_l \rangle_W = \delta_{ik} \delta_{jl},
$$
$Z = \{\boldsymbol{v}_i \otimes \boldsymbol{w}_j\}_{ij}$ 构成 $V \otimes W$ 的一个标准正交基。因此，$V \otimes W$ 是一个 $mn$ 维空间，并且与 $\mathbb{K}^{mn}$ 线性同构。令 $\boldsymbol{\zeta} = \sum_{i=1}^m \sum_{j=1}^n c_{ij} (\boldsymbol{v}_i \otimes \boldsymbol{w}_j) \subseteq V \otimes W$ 对应于矩阵
$$
\begin{bmatrix}
c_{11} & c_{12} & \cdots & c_{1n} \\
c_{21} & c_{22} & \cdots & c_{2n} \\
\vdots & \vdots & \ddots & \vdots \\
c_{m1} & c_{m2} & \cdots & c_{mn}
\end{bmatrix},
$$
那么这个对应关系给出了 $V \otimes W$ 到所有 $\mathbb{K}$ 上 $m \times n$ 矩阵的空间 $M_{\mathbb{K}}(m, n)$ 的一个线性同构。因此，$V \otimes_{\mathbb{K}} W \cong M_{\mathbb{K}}(m, n) \cong \mathbb{K}^{mn}$。这些同构保持内积不变，所以 $V \otimes W$ 与 $\mathbb{K}^{mn}$（带有标准内积）是酉同构的。

设 $U$ 是 $\mathbb{K}$ 上的另一个线性空间。一个映射 $f: V \times W \rightarrow U$ 被称为*双线性*的，如果它满足
$$
\begin{aligned}
f(\boldsymbol{x} + \boldsymbol{x}', \boldsymbol{y}) &= f(\boldsymbol{x}, \boldsymbol{y}) + f(\boldsymbol{x}', \boldsymbol{y}), \\
f(\boldsymbol{x}, \boldsymbol{y} + \boldsymbol{y}') &= f(\boldsymbol{x}, \boldsymbol{y}) + f(\boldsymbol{x}, \boldsymbol{y}'), \\
f(a\boldsymbol{x}, \boldsymbol{y}) &= f(\boldsymbol{x}, a\boldsymbol{y}) = a f(\boldsymbol{x}, \boldsymbol{y})
\end{aligned}
$$
对于任意 $\boldsymbol{x}, \boldsymbol{x}' \in V$，$\boldsymbol{y}, \boldsymbol{y}' \in W$ 和 $a \in \mathbb{K}$。定义一个线性映射 $\overline{f}: V \otimes W \rightarrow U$，使得对于 $i = 1, 2, \dots, m$ 和 $j = 1, 2, \dots, n$，有 $\overline{f}(\boldsymbol{v}_i \otimes \boldsymbol{w}_j) = f(\boldsymbol{v}_i, \boldsymbol{w}_j)$。那么，对于任意 $\boldsymbol{x} = \sum_{i=1}^m a_i \boldsymbol{v}_i \in V$（$a_i \in \mathbb{K}$）和 $\boldsymbol{y} = \sum_{j=1}^n b_j \boldsymbol{w}_j \in W$，我们有
$$
\overline{f}(\boldsymbol{x} \otimes \boldsymbol{y}) = \overline{f} \left( \sum_{ij} a_i b_j (\boldsymbol{v}_i \otimes \boldsymbol{w}_j) \right) = \sum_{ij} a_i b_j f(\boldsymbol{v}_i, \boldsymbol{w}_j) = f(\boldsymbol{x}, \boldsymbol{y}).
$$
这样，从一个双线性映射 $f$，我们诱导出了 $V \otimes W$ 上的一个线性映射 $\overline{f}$，满足 $\overline{f}(\boldsymbol{x} \otimes \boldsymbol{y}) = f(\boldsymbol{x}, \boldsymbol{y})$。

在本节的剩余部分，我们只讨论张量积 $\mathbb{K}^m \otimes \mathbb{K}^n$。我们考虑 $\mathbb{K}^m \otimes \mathbb{K}^n$ 上定义的内积，其中 $\mathbb{R}^m$ 和 $\mathbb{R}^n$ 上使用标准内积。那么，$\{e_i \otimes f_j \mid i = 1, 2, \dots, m, j = 1, 2, \dots, n\}$ 是 $\mathbb{K}^m \otimes \mathbb{K}^n$ 的一个标准正交基，其中 $\{e_i \mid i = 1, 2, \dots, m\}$ 和 $\{f_j \mid j = 1, 2, \dots, n\}$ 分别是 $\mathbb{K}^m$ 和 $\mathbb{K}^n$ 的标准基。我们称之为 $\mathbb{K}^m \otimes \mathbb{K}^n$ 的*标准基*。在这种情况下，从 $\mathbb{K}^m \otimes \mathbb{K}^n$ 到 $M_{\mathbb{K}}(m, n)$ 的酉同构由下式给出
$$
\boldsymbol{x} \otimes \boldsymbol{y} \mapsto \boldsymbol{xy}^{\text{T}} = \begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_m \end{bmatrix} \begin{bmatrix} y_1 & y_2 & \cdots & y_n \end{bmatrix} = \begin{bmatrix} x_1 y_1 & x_1 y_2 & \cdots & x_1 y_n \\ x_2 y_1 & x_2 y_2 & \cdots & x_2 y_n \\ \vdots & \vdots & \ddots & \vdots \\ x_m y_1 & x_m y_2 & \cdots & x_m y_n \end{bmatrix},
$$
其中 $\boldsymbol{x} \in \mathbb{K}^m$ 和 $\boldsymbol{y} \in \mathbb{K}^n$ 是列向量。我们通常将张量积 $\boldsymbol{x} \otimes \boldsymbol{y}$ 与上式左边的矩阵等同起来，并记作 $\boldsymbol{x} \otimes \boldsymbol{y} = \boldsymbol{xy}^{\text{T}}$。



以下对话展示了如何在 Python 中处理向量的张量积。

![](img/524968_1_En_10_Figg_HTML.png)![](img/524968_1_En_10_Figh_HTML.png)![](img/524968_1_En_10_Figi_HTML.png)![](img/524968_1_En_10_Figj_HTML.png)![](img/524968_1_En_10_Figk_HTML.png)![](img/524968_1_En_10_Figl_HTML.png)![](img/524968_1_En_10_Figm_HTML.png)![](img/524968_1_En_10_Fign_HTML.png)

`In[1]`是使用列表推导式的一个例子。在 NumPy 中，我们有几种方法。一种是使用`dot`函数。在这种情况下，为了将向量的张量积视为矩阵乘法，我们必须将`x`表示为列向量，将`y`表示为行向量。或者，NumPy 提供了函数`outer` ^(¹²²)和`tensordot` ^(¹²³)来计算向量的张量积。



在 SymPy 中，它可以被字面地表示为 `![\boldsymbol{xy}^\textrm{T}](img/524968_1_En_10_Chapter_TeX_IEq407.png)`。设 `![\boldsymbol{A}](img/524968_1_En_10_Chapter_TeX_IEq408.png)` 和 `![\boldsymbol{B}](img/524968_1_En_10_Chapter_TeX_IEq409.png)` 分别是 *m* 阶和 *n* 阶方阵。那么，对于 `![({\boldsymbol{x}}, {\boldsymbol{y}})\in \mathbb {K}^m\times \mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq411.png)`，由 `![f\left( {\boldsymbol{x}},{\boldsymbol{y}}\right) \ =\ \left( {\boldsymbol{Ax}}\right) \otimes \left( {\boldsymbol{By}}\right)](img/524968_1_En_10_Chapter_TeX_Equ57.png)` 定义的映射 `![f: \mathbb {K}^m\times \mathbb {K}^n \rightarrow \mathbb {K}^m\otimes \mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq410.png)` 显然是双线性的。因此，*f* 诱导出线性映射 `![\overline{f}: \mathbb {K}^m\otimes \mathbb {K}^n \rightarrow \mathbb {K}^m\otimes \mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq412.png)`，满足 `![\overline{f}\left( {\boldsymbol{x}}\otimes {\boldsymbol{y}}\right) = {\boldsymbol{Ax}}\otimes {\boldsymbol{By}}](img/524968_1_En_10_Chapter_TeX_IEq413.png)`。它在标准基下的表示矩阵是 *mn* 阶方阵
```
![ \left[ \begin{array}{cccc} a_{11}{\boldsymbol{B}}&{}a_{12}{\boldsymbol{B}}&{}\cdots &{}a_{1m}{\boldsymbol{B}}\\ a_{21}{\boldsymbol{B}}&{}a_{22}{\boldsymbol{B}}&{}\cdots &{}a_{2m}{\boldsymbol{B}}\\ \vdots &{}\vdots &{}\ddots &{}\vdots \\ a_{m1}{\boldsymbol{B}}&{}a_{m2}{\boldsymbol{B}}&{}\cdots &{}a_{mm}{\boldsymbol{B}}\\ \end{array}\right] ](images/524968_1_En_10_Chapter/524968_1_En_10_Chapter_TeX_Equ58.png)
```
我们将此矩阵记为 `![\boldsymbol{A}\otimes \boldsymbol{B}](img/524968_1_En_10_Chapter_TeX_IEq414.png)`，并称之为 `![\boldsymbol{A}](img/524968_1_En_10_Chapter_TeX_IEq415.png)` 和 `![\boldsymbol{B}](img/524968_1_En_10_Chapter_TeX_IEq416.png)` 的 *Kronecker 积*。对于任意 `![\boldsymbol{x} \in \mathbb {K}^m](img/524968_1_En_10_Chapter_TeX_IEq417.png)` 和 `![\boldsymbol{y} \in \mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq418.png)`，我们有
```
![ \left( {\boldsymbol{A}}\otimes {\boldsymbol{B}}\right) \left( {\boldsymbol{x}}\otimes {\boldsymbol{y}}\right) \ =\ {\boldsymbol{Ax}}\otimes {\boldsymbol{By}}\ =\ {\boldsymbol{Axy}}^\textrm{T}{\boldsymbol{B}}^\textrm{T} ](img/524968_1_En_10_Chapter_TeX_Equ59.png)
```

对于列向量 `![\boldsymbol{x}\in \mathbb {K}^m](img/524968_1_En_10_Chapter_TeX_IEq419.png)` 和 `![\boldsymbol{y}\in \mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq420.png)`，我们考虑 `![m\times n](img/524968_1_En_10_Chapter_TeX_IEq421.png)` 矩阵
```
![ {\boldsymbol{x}}\otimes \overline{{\boldsymbol{y}}}\ =\ {\boldsymbol{x}}{\boldsymbol{y}}^*\ =\ \left[ \begin{array}{cccc} x_1\\ x_2\\ \vdots \\ x_m\\ \end{array}\right] \left[ \begin{array}{cccc} \overline{y_1}&\overline{y_2}&\cdots &\overline{y_n} \end{array}\right] \ =\ \left[ \begin{array}{cccc} x_1\overline{y_1}&{}x_1\overline{y_2}&{}\cdots &{}x_1\overline{y_n}\\ x_2\overline{y_1}&{}x_2\overline{y_2}&{}\cdots &{}x_2\overline{y_n}\\ \vdots &{}\vdots &{}&{}\vdots \\ x_m\overline{y_1}&{}x_m\overline{y_2}&{}\cdots &{}x_m\overline{y_n}\\ \end{array}\right] \!. ](images/524968_1_En_10_Chapter/524968_1_En_10_Chapter_TeX_Equ60.png)
```
我们称 `![\boldsymbol{x}\otimes \overline{{\boldsymbol{y}}}](img/524968_1_En_10_Chapter_TeX_IEq422.png)` 为 `![\boldsymbol{x}](img/524968_1_En_10_Chapter_TeX_IEq423.png)` 和 `![\boldsymbol{y}](img/524968_1_En_10_Chapter_TeX_IEq424.png)` 的 *Schatten 积*。对于任意 `![\boldsymbol{v} \in \mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq425.png)`，我们有
```
![ \left( {\boldsymbol{x}}\otimes \overline{{\boldsymbol{y}}}\right) {\boldsymbol{v}}\ =\ {\boldsymbol{xy}}^*{\boldsymbol{v}}\ =\ \left\langle {{\boldsymbol{y}}}\bigm |{{\boldsymbol{v}}}\right\rangle {\boldsymbol{x}}. ](img/524968_1_En_10_Chapter_TeX_Equ61.png)
```
特别地，如果 `![m=n](img/524968_1_En_10_Chapter_TeX_IEq426.png)` 且 `![\boldsymbol{e} \in \mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq427.png)` 是一个范数为 1 的向量，那么对于任意 `![\boldsymbol{v}\in \mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq428.png)`，有
```
![ \left( {\boldsymbol{e}}\otimes \overline{{\boldsymbol{e}}}\right) {\boldsymbol{v}}\ =\ \left\langle {{\boldsymbol{e}}}\bigm |{{\boldsymbol{v}}}\right\rangle {\boldsymbol{e}} ](img/524968_1_En_10_Chapter_TeX_Equ62.png)
```
因此，`![\boldsymbol{e}\otimes \overline{{\boldsymbol{e}}}](img/524968_1_En_10_Chapter_TeX_IEq429.png)` 正是到一维子空间 `![\langle {\boldsymbol{e}}\rangle ](img/524968_1_En_10_Chapter_TeX_IEq430.png)` 上的正交投影。更一般地，`![\boldsymbol{v}\in \mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq431.png)` 的傅里叶展开可以表示为
```
![ {\boldsymbol{v}}\ =\ \sum _{i=1}^n\left( {\boldsymbol{e}}_i\otimes \overline{{\boldsymbol{e}}_i}\right) {\boldsymbol{v}} ](img/524968_1_En_10_Chapter_TeX_Equ63.png)
```
其中 `![\left\{ {\boldsymbol{e}}_1,{\boldsymbol{e}}_2,\dots ,{\boldsymbol{e}}_n\right\} ](img/524968_1_En_10_Chapter_TeX_IEq432.png)` 是 `![\mathbb {K}^n](img/524968_1_En_10_Chapter_TeX_IEq433.png)` 的一个标准正交基。

设 `![\boldsymbol{A}](img/524968_1_En_10_Chapter_TeX_IEq434.png)` 是一个 *n* 阶正规矩阵。正如我们在第 7.​3 节所证明的，存在一个标准正交基 `![{{\boldsymbol{e}}_1, {\boldsymbol{e}}_2, \dots , {\boldsymbol{e}}_n}](img/524968_1_En_10_Chapter_TeX_IEq435.png)`，使得 `![\boldsymbol{A}](img/524968_1_En_10_Chapter_TeX_IEq436.png)` 可以通过酉矩阵 `![{\boldsymbol{U}} = \begin{bmatrix} {\boldsymbol{e}}_1&{}{\boldsymbol{e}}_2&{}\cdots &{}{\boldsymbol{e}}_n\\ \end{bmatrix}](img/524968_1_En_10_Chapter_TeX_IEq438.png)` 对角化为 `![{\boldsymbol{U}}^*{\boldsymbol{AU}} = \textbf{diag}\,(\lambda _1, \lambda _2,\dots \lambda _n)](img/524968_1_En_10_Chapter_TeX_IEq437.png)`。因此，`![\boldsymbol{A}](img/524968_1_En_10_Chapter_TeX_IEq439.png)` 可以表示为
```
![ {\boldsymbol{A}}\ =\ \sum _{i=1}^n\lambda _i{\boldsymbol{e}}_i\otimes \overline{{\boldsymbol{e}}_i}, ](img/524968_1_En_10_Chapter_TeX_Equ64.png)
```
这被称为 `![\boldsymbol{A}](img/524968_1_En_10_Chapter_TeX_IEq440.png)` 的 *谱分解*。

对于一般的 `![m\times n](img/524968_1_En_10_Chapter_TeX_IEq441.png)` 矩阵 `![\boldsymbol{A}](img/524968_1_En_10_Chapter_TeX_IEq442.png)`，我们也有定理 10.1 中奇异值分解的一个等价表达式如下：
```
![ {\boldsymbol{A}}\ =\ \sum _{i=1}^k\sigma _i{\boldsymbol{w}}_i\otimes \overline{{\boldsymbol{v}}_i}, ](img/524968_1_En_10_Chapter_TeX_Equ65.png)
```
其中 `![\{{\boldsymbol{w}}_1,{\boldsymbol{w}}_2,\dots ,{\boldsymbol{w}}_k\}](img/524968_1_En_10_Chapter_TeX_IEq443.png)` 和 `![\{{\boldsymbol{v}}_1,{\boldsymbol{v}}_2,\dots ,{\boldsymbol{v}}_k\}](img/524968_1_En_10_Chapter_TeX_IEq444.png)` 分别是 `![\textrm{range}\left( {\boldsymbol{A}}\right) ](img/524968_1_En_10_Chapter_TeX_IEq445.png)` 和 `![\textrm{range}\left( {\boldsymbol{A}}^*\right) ](img/524968_1_En_10_Chapter_TeX_IEq446.png)` 的标准正交基。

练习 10.8




求矩阵`A`的谱分解和矩阵`B`的奇异值分解。必要时可使用 NumPy 或 SymPy。

`A`的谱分解：
`A` = `[[1, 2], [2, 1]]`

`B`的奇异值分解：
`B` = `[[1, 2, 3], [2, 3, 4]]`




对于域 $\mathbb {K }$ 上的三个线性空间 *U*、*V* 和 *W*，我们可以用与张量积 $U\otimes V$ 相同的方式构造*三重张量积* $U\otimes V\otimes W$（细节从略）。$U\times V\times W$ 中的一个元素 (*u*, *v*, *w*) 对应于 $U\otimes V\otimes W$ 中的一个元素，表示为 ${\boldsymbol{u}}\otimes {\boldsymbol{v}}\otimes {\boldsymbol{w}}$。如果 $\{{\boldsymbol{u}}_i\}, \{{\boldsymbol{v}}_j\}$ 和 $\{{\boldsymbol{w}}_k\}$ 分别是 *U*、*V* 和 *W* 的基，那么 $\{{\boldsymbol{u}}_i\otimes {\boldsymbol{v}}_j\otimes {\boldsymbol{w}}_k\}$ 就是 $U\otimes V\otimes W$ 的一个基。对于任意元素 ${\boldsymbol{x}} = \displaystyle \sum _i x_i{\boldsymbol{u}}_i \in U$、${\boldsymbol{y}} = \displaystyle \sum _j y_j{\boldsymbol{v}}_j \in V$ 和 ${\boldsymbol{z}} = \displaystyle \sum _k z_k{\boldsymbol{w}}_k \in W$，我们有
$$ {\boldsymbol{x}}\otimes {\boldsymbol{y}}\otimes {\boldsymbol{z}}\ =\ \sum _{i,j,k}x_iy_jz_k\left( {\boldsymbol{u}}_i\otimes {\boldsymbol{v}}_j\otimes {\boldsymbol{w}}_k\right) \!\!. $$
存在自然同构
$$ U\otimes V\otimes W\ \cong \ \left( U\otimes V\right) \otimes W\ \cong \ U\otimes \left( V\otimes W\right) \!. $$

在量子力学的语境中，我们将一对互为伴随的行向量和列向量表示为
$$ \left\langle {i}\right| \ =\ \begin{bmatrix} \overline{x_1}&{}\overline{x_2}&{}\cdots &{}\overline{x_n}\\ \end{bmatrix}\quad \text {和}\quad \left| {i}\right\rangle \ =\ \begin{bmatrix} x_1\\ x_2\\ \vdots \\ x_n\\ \end{bmatrix}\!, $$
并分别称它们为*左矢向量*和*右矢向量*。^¹²⁴

我们考虑一个有限量子系统，其中给定了一个 *n* 阶厄米矩阵 ${\boldsymbol{A}}$，称为*可观测量*。令 $\left\{ \left| 1\right\rangle ,\left| 2\right\rangle ,\dots ,\left| n\right\rangle \right\}$ 为 $\mathbb {K}^n$ 的一个标准正交基。${\boldsymbol{A}}$ 的谱分解可以表示为
$$ {\boldsymbol{A}}\ =\ \sum _{i=1}^n\lambda _i\left| i\right\rangle \!\left\langle i\right| $$
其中 $\lambda _1,\lambda _2,\dots ,\lambda _n\in \mathbb {R}$，这里 $\left| i\right\rangle \!\left\langle i\right| = \left| i\right\rangle \otimes \overline{\left| i\right\rangle }$ 是 Schatten 积。当 $\lambda _i$ 是可观测量 ${\boldsymbol{A}}$ 的测量结果时，我们知道系统处于状态 $\left| i\right\rangle$，该状态称为 ${\boldsymbol{A}}$ 的一个*纯态*。

一个范数为一的向量 $\left| \rho \right\rangle \in \mathbb {C}^n$ 称为一个*混合态*。它的傅里叶展开
$$ \left| \rho \right\rangle \ =\ \rho _1\left| 1\right\rangle +\rho _2\left| 2\right\rangle +\cdots +\rho _n\left| n\right\rangle \!, $$
称为 ${\boldsymbol{A}}$ 的纯态的一个*量子叠加*。根据 Riesz–Fischer 恒等式，我们有 $\sum _{i=1}^n\left| \rho _i\right| ²=1$，因此 $\left| \rho \right\rangle$ 的功率谱 $\bigl (\left| \rho _1\right| ²,\left| \rho _2\right| ²,\dots ,\left| \rho _n\right| ²\bigr )$ 是一个概率分布。当系统处于混合态时，我们认为结果 $\lambda _i$ 以概率 $\left| \rho _i\right| ²$ 被获得。傅里叶系数的元组 $\left( \rho _1,\rho _2,\dots ,\rho _n\right)$ 称为*概率幅*，以区别于概率分布。

当系统处于混合态 $\left| \rho \right\rangle$ 时，通过观测 ${\boldsymbol{A}}$ 所得结果的期望值计算如下
$$ \left\langle \rho \right| {\boldsymbol{A}}\left| \rho \right\rangle \ =\ \left\langle \rho \right| \,\biggl (\sum _{i=1}^n\lambda _i\left| i\right\rangle \left\langle i\right| \biggr )\,\left| \rho \right\rangle \ =\ \sum _{i=1}^n\lambda _i\left\langle \rho \right| \left| i\right\rangle \left\langle i\right| \left| \rho \right\rangle \ =\ \sum _{i=1}^n\lambda _i\left| \rho _i\right| ²\!. $$

令 $\bigl \{\left| 1\right\rangle ,\left| 2\right\rangle ,\dots ,\left| n\right\rangle \bigr \}$ 为 $\mathbb {C}^n$ 的标准基，$\bigl \{\left| 1'\right\rangle ,\left| 2'\right\rangle ,\dots ,\left| n'\right\rangle \bigr \}$ 为由下式定义的 $\mathbb {C}^n$ 的标准正交基
$$ \left| 1'\right\rangle \ =\ \left[ \begin{array}{cccc} u_{11}\\ u_{21}\\ \vdots \\ u_{n1}\\ \end{array}\right] \!,\quad \left| 2'\right\rangle \ =\ \left[ \begin{array}{cccc} u_{12}\\ u_{22}\\ \vdots \\ u_{n2}\\ \end{array}\right] \!,\quad \dots ,\quad \left| n'\right\rangle \ =\ \left[ \begin{array}{cccc} u_{1n}\\ u_{2n}\\ \vdots \\ u_{nn}\\ \end{array}\right] \!, $$
其中
$$ u_{ij}\ =\ \dfrac{1}{\sqrt{n}}e^{2\pi \sqrt{-1}\left( i-1\right) \left( j-1\right) /n}\quad (i, j = 1,2,\dots ,n). $$

我们考虑两个由下式定义的可观测量 ${\boldsymbol{P}}$ 和 ${\boldsymbol{Q}}$
$$ {\boldsymbol{P}}\ {\mathop {=}\limits ^\textrm{def}}\ \sum _{i=1}^n\lambda _i\left| i\right\rangle \!\left\langle i\right| \quad \text {和}\quad {\boldsymbol{Q}}\ {\mathop {=}\limits ^\textrm{def}}\ \sum _{j=1}^n\mu _j\left| j'\right\rangle \!\left\langle j'\right| $$
其中 $\lambda _1,\lambda _2,\dots ,\lambda _n,\mu _1,\mu _2,\dots ,\mu _n\in \mathbb {R}$。可观测量 ${\boldsymbol{P}}$ 的一个纯态是可观测量 ${\boldsymbol{Q}}$ 的一个混合态，因为
$$ \left| i\right\rangle \ =\ \sum _{j=1}^n\left\langle j'\right| \left| i\right\rangle \left| j'\right\rangle \ =\ \sum _{j=1}^n\overline{u_{ij}}\left| j'\right\rangle \!. $$

当我们观测 ${\boldsymbol{P}}$ 且结果为 $\lambda _i$ 时，系统处于状态 $\left| i\right\rangle$，在此状态下，通过观测 ${\boldsymbol{Q}}$ 所得的期望值计算如下
$$ \left\langle i\right| {\boldsymbol{Q}}\left| i\right\rangle \ =\ \sum _{j=1}^n\mu _j\left| \overline{u_{ij}}\right| ²\ =\ \dfrac{1}{n}\sum _{j=1}^n\mu _j. $$
因此，所有 $\mu _i$ 被观测到的概率相同。这意味着，即使我们通过观测 ${\boldsymbol{P}}$ 精确知道系统处于状态 $\left| i\right\rangle$，我们也无法通过观测 ${\boldsymbol{Q}}$ 精确知道系统处于哪个 $\left| j'\right\rangle$ 状态，反之亦然。这一事实被称为量子力学中的*不确定性原理*。更精确的量子测量理论基于希尔伯特空间及其上的算子代数理论，而概率论则基于测度论和勒贝格积分，但这两者都超出了本书的范围。



两个可观测量 `P` 和 `Q` 不一定对易，这与下一节讨论的随机变量不同。

**练习 10.9**

在 `n=2, λ₁=μ₁, λ₂=μ₂` 的情况下，计算 `PQ - QP`。

## 10.4 向量值随机变量的张量积表示

为了以柯尔莫哥洛夫风格在数学上严格地构建概率论，我们需要在测度论的框架内进行讨论。例如，在一般的测度空间上，我们需要勒贝格积分来计算随机变量 `X` 的期望 `E(X)`。由于我们在此没有做相关准备，因此只在有限概率空间 `{ω₁, ω₂, ..., ωₙ}` 中进行解释，其中期望是有限求和 `∑ᵢ₌₁ⁿ X(ωᵢ) p(ωᵢ)`。然而，在这两种设定下，随机变量的代数结构基本没有区别。

让我们考虑一个*有限*（*离散*）*概率空间* `(Ω, p)`，其中 `Ω` 是一个非空有限集，`p` 是 `Ω` 上取值于 `[0, 1]` 的函数，满足 `∑ω∈Ω p(ω) = 1`。我们称 `Ω` 为*样本空间*，`p` 为*概率分布*。`Ω` 的一个子集 `A` 称为一个*事件*，`A` 的*发生概率*定义为 `P(A) =def ∑ω∈A p(ω)`。那么，`P` 是一个从 `2^Ω` 到 `[0, 1]` 的函数，称为 `(Ω, p)` 上的*概率测度*。`Ω` 上的一个实函数 `X` 称为 `(Ω, p)` 上的一个*随机变量*。对于 `ω ∈ Ω`，值 `X(ω)` 称为当 `ω` 发生时 `X` 的*观测值*。`X` 的*期望*（*期望值*）`E(X)` 通过 `E(X) =def ∑ω∈Ω X(ω) p(ω)` 计算。我们用 `L(Ω, p)` 表示 `(Ω, p)` 上所有随机变量的集合。那么，`L(Ω, p) = ℝ^Ω` 按通常方式（第 2.1 节）构成一个实线性空间，期望 `E` 是 `L(Ω, p)` 到 `ℝ` 的一个线性映射。

我们考虑随机变量 `X` 和 `Y` 的乘积 `XY`，定义为逐点乘积 `ω ↦ X(ω) Y(ω)`。此外，我们为 `L(Ω, p)` 配备一个内积，定义为 `⟨X | Y⟩ =def E(XY)`（对于 `X, Y ∈ L(Ω, p)`），以及一个范数，定义为 `‖X‖ = √⟨X | X⟩ = √E(X²)`（对于 `X ∈ L(Ω, p)`）。

对于一个实数域 `ℝ` 上的线性空间 `V`，一个映射 `X: Ω → V` 称为一个*向量值*（*V 值*）*随机变量*，其期望定义为 `E(X) =def ∑ω∈Ω X(ω) p(ω)`，与实值随机变量的方式相同。

我们考虑一个掷两个骰子的实验。考虑样本空间 `Ω = {1, ..., 6} × {1, ..., 6}` 和概率分布 `p`，对于 `(ω₁, ω₂) ∈ Ω`，由 `p((ω₁, ω₂)) = 1/36` 给出。令 `X` 为一个 `ℝ²` 值随机变量，对于 `(ω₁, ω₂) ∈ Ω`，定义为 `X((ω₁, ω₂)) = [ω₁+ω₂; ω₁-ω₂]`。这个 `X` 表示骰子顶面出现的数字之和与之差的配对。

我们在下面的程序中尽可能忠实地用 Python 表达这个随机模型。



**程序：** `probab1.py`

![](img/524968_1_En_10_Figq_HTML.png)
![](img/524968_1_En_10_Figr_HTML.png)

随机变量 $${\boldsymbol{X}}$$ 的期望理论值计算如下：
$$\begin{aligned} E\left( {\boldsymbol{X}}\right) = & {} \dfrac{1}{36}\displaystyle {\sum _{i=1}⁶\sum _{j=1}⁶}\left[ \begin{array}{cccc} i+j\\ i-j\\ \end{array}\right] \ =\ \dfrac{1}{36}\left[ \begin{array}{cccc} \displaystyle {\sum _{i=1}⁶i\sum _{j=1}⁶¹+\sum _{i=1}⁶¹\sum _{j=1}⁶j}\\ \displaystyle {\sum _{i=1}⁶i\sum _{j=1}⁶¹-\sum _{i=1}⁶¹\sum _{j=1}⁶j}\\ \end{array}\right] \\ = & {} \dfrac{1}{36}\left[ \begin{array}{cccc} 21\times 6+6\times 21\\ 21\times 6-6\times 21\\ \end{array}\right] \ =\ \left[ \begin{array}{cccc} 7\\ 0\\ \end{array}\right] \!. \end{aligned}$$

如果我们考虑更复杂的问题，例如多次投掷或使用更多骰子，$$\Omega $$ 必须是一个大得多的集合。^(¹²⁶)

令 $$L\left( \Omega , p; V\right) $$ 表示概率空间 $$\left( \Omega , p\right) $$ 上所有 *V* 值随机变量的集合。那么，$$L\left( \Omega , p; V\right) $$ 是一个实线性空间，其结构与 $$L\left( \Omega ,p\right) $$ 类似。对于 $$X\in L\left( \Omega ,p\right) $$ 和 $${\boldsymbol{v}}\in V$$，考虑映射 $$X{\boldsymbol{v}}:\omega \mapsto X\left( \omega \right) {\boldsymbol{v}}$$。那么，$$X{\boldsymbol{v}}$$ 是 $$L\left( \Omega , p; V\right) $$ 中的一个元素，并且我们有映射 $$f: L\left( \Omega ,p\right) \times V \rightarrow L\left( \Omega , p; V\right) $$，其定义为 $$f\left( X, {\boldsymbol{v}}\right) = X{\boldsymbol{v}}$$。容易看出 *f* 是双线性的。因此，它诱导了一个线性映射 $$\overline{f}: L\left( \Omega ,p\right) \otimes V \rightarrow L\left( \Omega ,p; V\right) $$，满足 $$\overline{f}\left( X\otimes {\boldsymbol{v}}\right) = X{\boldsymbol{v}}$$。实际上，$$\overline{f}$$ 是一个同构映射，因此 $$L\left( \Omega ,p; V\right) \cong L\left( \Omega ,p\right) \otimes V$$。

**练习 10.10**

证明上述映射 $$\overline{f}$$ 是双射。

对于两个概率空间 $$\left( \Omega _1,p_1\right) $$ 和 $$\left( \Omega _2,p_2\right) $$，我们定义一个概率空间 $$\left( \Omega _1\times \Omega _2, p\right) $$，其概率分布 *p* 定义为
$$ p\bigl (\left( \omega _1,\omega _2\right) \bigr )\ {\mathop {=}\limits ^\textrm{def}}\ p_1\left( \omega _1\right) p_2\left( \omega _2\right) $$
其中 $$\left( \omega _1,\omega _2\right) \in \Omega _1\times \Omega _2$$。令 *X* 为 $$\left( \Omega _1\times \Omega _2, p\right) $$ 上的一个随机变量。对于固定的 $$\omega _1\in \Omega _1$$，令 $$X_1\left( \omega _1\right) $$ 为 $$\left( \Omega _2,p_2\right) $$ 上的一个随机变量，其定义为
$$ X_1\left( \omega _1\right) :\omega _2\mapsto X\bigl (\left( \omega _1,\omega _2\right) \bigr ) $$
其中 $$\omega _2 \in \Omega _2$$。因此，$$X_1$$ 是一个定义在 $$\left( \Omega _1,p_1\right) $$ 上、取值于 $$L\left( \Omega _2,p_2\right) $$ 的随机变量，并且映射 $$X \mapsto X_1$$ 是从 $$L\left( \Omega _1\times \Omega _2,p\right) $$ 到 $$L\left( \Omega _1,p_1; L\left( \Omega _2,p_2\right) \right) $$ 的一个线性同构。因此，我们有线性同构
$$ L\left( \Omega _1\times \Omega _2,p_1\otimes p_2\right) \ \cong \ L\left( \Omega _1,p_1\right) \otimes L\left( \Omega _2,p_2\right) \!, $$
其中我们将 *p* 记为 $$p_1\otimes p_2$$。

以下程序是上述 *X* 与 $$X_1$$ 对应关系的 Python 表达示例。

**程序：** `probab2.py`

![](img/524968_1_En_10_Figs_HTML.png)
![](img/524968_1_En_10_Figt_HTML.png)

我们从相同的种子 s = 2021 得到了相同的随机数序列 X 和 X1。

更一般地，对于一个向量空间 *V*，$$L\left( \Omega _1\times \Omega _2,p_1\otimes p_2;V\right) $$ 与 $$L\left( \Omega _1,p_1\right) \otimes L\left( \Omega _2,p_2\right) \otimes V$$ 线性同构。在上面提到的投掷两个骰子的例子中，所有 $$\mathbb {R}²$$ 值随机变量的集合与三重张量空间 $$\mathbb {R}⁶\otimes \mathbb {R}⁶\otimes \mathbb {R}² \cong \mathbb {R}^{72}$$ 线性同构，因为投掷一个骰子的所有实值随机变量的空间与 $$\mathbb {R}⁶$$ 线性同构。



设 `V` 是实数域 $\mathbb{R}$ 上的有限维线性空间，其基为 $\{\boldsymbol{v}_1, \boldsymbol{v}_2, \dots, \boldsymbol{v}_m\}$。设 $\boldsymbol{X}$ 是概率空间 $(\Omega, p)$ 上的一个 `V` 值随机变量。对于任意 $\omega \in \Omega$，$\boldsymbol{X}(\omega)$ 在此基下的表示为
$$
\bigl (X_1(\omega) \!,X_2(\omega) \!,\dots ,X_m(\omega) \bigr )\ \in \ \mathbb {R}^m
$$
其中 $X_1, X_2, \dots, X_{m}$ 是实值随机变量。那么，期望 $E(\boldsymbol{X})$ 表示为
$$
\bigl (E(X_1) \!,\,E(X_2) \!,\,\dots ,\,E(X_m) \bigr )\ \in \ \mathbb {R}^m\!.
$$
当 $V = M_{\mathbb{R}}(m,n)$ 时，对于一个 `V` 值随机变量
$$
\boldsymbol{X}(\omega) \ =\ \left[ \begin{array}{cccc} X_{11}(\omega) &{}X_{12}(\omega) &{}\cdots &{}X_{1n}(\omega) \\ X_{21}(\omega) &{}X_{22}(\omega) &{}\cdots &{}X_{2n}(\omega) \\ \vdots &{}\vdots &{}&{}\vdots \\ X_{m1}(\omega) &{}X_{m2}(\omega) &{}\cdots &{}X_{mn}(\omega) \\ \end{array}\right] \!,
$$
我们有期望
$$
E(\boldsymbol{X}) \ =\ \left[ \begin{array}{cccc} E(X_{11}) &{}E(X_{12}) &{}\cdots &{}E(X_{1n}) \\ E(X_{21}) &{}E(X_{22}) &{}\cdots &{}E(X_{2n}) \\ \vdots &{}\vdots &{}&{}\vdots \\ E(X_{m1}) &{}E(X_{m2}) &{}\cdots &{}E(X_{mn}) \\ \end{array}\right] \!.
$$
对于任意矩阵 $\boldsymbol{A} \in M_{\mathbb{R}}(l,m)$ 和 $\boldsymbol{B} \in M_{\mathbb{R}}(n,k)$，我们有一个有用的公式
$$
E(\boldsymbol{AXB}) \ =\ \boldsymbol{A}E(\boldsymbol{X})\boldsymbol{B}
$$
称为*期望的线性性*。

**练习 10.11**

证明上述期望的线性性。（提示：首先证明 $\boldsymbol{A}$ 和 $\boldsymbol{B}$ 都是矩阵单位的情况。）

## 10.5 主成分分析与 KL 展开

对于一个 $\mathbb{R}^n$ 值随机变量 $\boldsymbol{X}$，令
$$
\boldsymbol{X}(\omega) \ =\ \left[ \begin{array}{cccc} X_1(\omega) \\ X_2(\omega) \\ \vdots \\ X_n(\omega) \\ \end{array}\right] \quad (\omega \in \Omega ),\qquad E(\boldsymbol{X}) \ =\ \boldsymbol{m} \ =\ \left[ \begin{array}{cccc} m_1\\ m_2\\ \vdots \\ m_n\\ \end{array}\right] \!.
$$
我们考虑随机变量
$$
\left( \boldsymbol{X}-\boldsymbol{m}\right) \left( \boldsymbol{X}-\boldsymbol{m}\right) ^{\textrm{T}}(\omega) \ {\mathop {=}\limits ^\textrm{def}}\ \left( \boldsymbol{X}(\omega) -\boldsymbol{m}\right) \left( \boldsymbol{X}(\omega) -\boldsymbol{m}\right) ^{\textrm{T}}\qquad (\omega \in \Omega )
$$
其取值为 `n` 阶方阵。我们称其期望
$$
E\bigl (\left( \boldsymbol{X}-\boldsymbol{m}\right) \left( \boldsymbol{X}-\boldsymbol{m}\right) ^{\textrm{T}}\bigr )
$$
为*方差-协方差*（或简称*方差*或*协方差*）*矩阵*。对于 $1 \leqq i,j \leqq n$，令 $s_{ij}$ 为此矩阵的（`i`, `j`）元素 $E\left( \left( X_i-m_i\right) \left( X_j-m_j\right) \right)$。对角线元素 $s_{ii}$ 称为随机变量 $X_i$ 的*方差*，非对角线元素 $s_{ij}\ (i \ne j)$ 称为 $X_i$ 和 $X_j$ 的协方差。令
$$
r_{ij}\ =\ \dfrac{s_{ij}}{\sqrt{s_{ii}}\sqrt{s_{jj}}},
$$
那么，由于根据施瓦茨不等式有 $\left| s_{ij}\right| \ \leqq \ \sqrt{s_{ii}}\sqrt{s_{jj}}$，我们看到 $-1\leqq r_{ij}\leqq 1$。我们称这个值 $r_{ij}$ 为 $X_i$ 和 $X_j$ 的*相关系数*。如果 $r_{ij}>0$，我们说 $X_i$ 和 $X_j$ 具有*正相关*；如果 $r_{ij}<0$，我们说 $X_i$ 和 $X_j$ 具有*负相关*。在 $r_{ij}=0$ 的情况下，我们说 $X_i$ 和 $X_j$ 是*不相关的*。

在本节的第一部分，我们讨论 $\mathbb{R}^n$ 中的基变换问题，使得 $\boldsymbol{X}$ 的不同分量对应的随机变量变得不相关。(¹²⁷)



方差-协方差矩阵是对称且半正定的。此外，我们有
$$
\begin{aligned}
E\,\bigl (\left( {\boldsymbol{X}}-{\boldsymbol{m}}\right) \left( {\boldsymbol{X}}-{\boldsymbol{m}}\right) ^{\textrm{T}}\bigr ) = & {} E\,\bigl ({\boldsymbol{XX}}^\textrm{T}\bigr ) - E\left( {\boldsymbol{X}}\right) {\boldsymbol{m}}^\textrm{T} - {\boldsymbol{m}}E\left( {\boldsymbol{X}}\right) ^\textrm{T} + {\boldsymbol{mm}}^\textrm{T}\\
= & {} E\,\bigl ({\boldsymbol{XX}}^{\textrm{T}}\bigr ) -{\boldsymbol{mm}}^\textrm{T}\!.
\end{aligned}
$$
因此，它可以被对角化为
$$
{\boldsymbol{U}}^{\textrm{T}}\,\Bigl (E\,\bigl ({\boldsymbol{XX}}^{\textrm{T}}\bigr )-{\boldsymbol{mm}}^{\textrm{T}}\Bigr )\,{\boldsymbol{U}}\ =\ \textbf{diag}\,\bigl ({\sigma _1}²,{\sigma _2}²,\dots ,{\sigma _n}²\bigr )
$$
其中 ${\boldsymbol{U}}$ 是正交矩阵，如第 7.​3 节所述。根据期望的线性性质，等式左边可以转换为
$$
E\,\bigl ({\boldsymbol{U}}^{\textrm{T}}{\boldsymbol{X}}{\boldsymbol{X}}^{\textrm{T}}U\bigr )-{\boldsymbol{U^{\textrm{T}}m}}\,\bigl ({\boldsymbol{m}}^{\textrm{T}}{\boldsymbol{U}}\bigr ).
$$
基变换矩阵 ${\boldsymbol{U}}$ 可以写成
$$
{\boldsymbol{U}}\ =\ \left[ \begin{array}{cccc}{\boldsymbol{v}}_1&amp;{\boldsymbol{v}}_2&amp;\cdots &amp;{\boldsymbol{v}}_n\end{array}\right]
$$
其中 $\left\{ {\boldsymbol{v}}_1,{\boldsymbol{v}}_2,\dots ,{\boldsymbol{v}}_n\right\}$ 是 $\mathbb {R}^n$ 的一组标准正交基，而 ${\boldsymbol{U}}^{\textrm{T}}{\boldsymbol{X}}$ 和 ${\boldsymbol{U}}^{\textrm{T}}{\boldsymbol{m}}$ 分别是 ${\boldsymbol{X}}$ 和 ${\boldsymbol{m}}$ 在这组基下的表示。向量值随机变量 ${\boldsymbol{U}}^{\textrm{T}}{\boldsymbol{X}}$ 的期望为 ${\boldsymbol{U}}^{\textrm{T}}{\boldsymbol{m}}$，其方差-协方差矩阵是对角矩阵 $\textbf{diag}\left( {\sigma _1}²,{\sigma _2}²,\dots ,{\sigma _n}²\right)$。也就是说，${\boldsymbol{U}}^{\textrm{T}}{\boldsymbol{X}}$ 的不同分量是不相关的。这种对协方差矩阵进行对角化，并从较大特征值对应的特征向量方向中提取更重要信息的思想，被称为*主成分分析*。

### 表 10.1 成绩数据

| 英语 | 数学 A | 数学 B |
| --- | --- | --- |
| 95 | 92 | 81 |
| 94.5 | 98 | 56 |
| 84 | 87 | 84 |
| $\vdots$ | $\vdots$ | $\vdots$ |

假设某次测试的成绩数据（表 10.1）以 csv 文件形式给出。让我们使用这些数据来执行主成分分析。

**程序**：`scatter.py`

![scatter.py 输出](img/524968_1_En_10_Figu_HTML.png)

**第 5–7 行**：将一个 csv 格式的文件作为文本文件读取。除标题行外，每一行都有三个用逗号分隔的数字，因此数据被转换为一个由三维向量组成的矩阵，这些向量按学生人数排列。

**第 9–14 行**：定义一个在三维空间中绘制散点图的函数。

**第 16–24 行**：定义一个显示两门学科之间相关系数以及二维散点图（相关图）的函数。

**第 26–28 行**：绘制三维散点图（图 10.5，左）和二维散点图（图 10.6）。这里使用的数据显示，数学 A 和数学 B 之间的相关系数最高，为 0.972（图 10.6，右），其次是英语和数学 A，为 0.966（图 10.6，左），最后是英语和数学 B，为 0.954（图 10.6，中）。

![图 10.5 三维空间中的散点图](img/524968_1_En_10_Fig5_HTML.png)

**图 10.5** 三维空间中的散点图

![图 10.6 平面上的散点图](img/524968_1_En_10_Fig6_HTML.png)

**图 10.6** 平面上的散点图



假设有 *n* 名学生，`$(x_i, y_i, z_i)$` 表示第 *i* 名学生的成绩。令 `$(\Omega, p)$` 为一个概率空间，其中 `$\Omega = \{1, 2, \dots, n\}$` 且 `$p(i) = \frac{1}{n} \ (i=1, 2, \dots, n)$`。我们将 `$\boldsymbol{X}(i) = (x_i, y_i, z_i)$` 视为 `$(\Omega, p)$` 上的一个随机变量。那么，我们有
$$
E(\boldsymbol{X}) = \frac{1}{n} \sum_{i=1}^n \begin{bmatrix} x_i \\ y_i \\ z_i \end{bmatrix} = \begin{bmatrix} \frac{1}{n} \sum_{i=1}^n x_i \\ \frac{1}{n} \sum_{i=1}^n y_i \\ \frac{1}{n} \sum_{i=1}^n z_i \end{bmatrix}.
$$
令 `$m_x = \frac{1}{n} \sum_{i=1}^n x_i$`, `$m_y = \frac{1}{n} \sum_{i=1}^n y_i$` 和 `$m_z = \frac{1}{n} \sum_{i=1}^n z_i$`，以及 `$\boldsymbol{m} = \begin{bmatrix} m_x \\ m_y \\ m_z \end{bmatrix}$`。由于
$$
\begin{aligned}
& (\boldsymbol{X} - \boldsymbol{m})(\boldsymbol{X} - \boldsymbol{m})^{\textrm{T}}(i) = (\boldsymbol{X}(i) - \boldsymbol{m})(\boldsymbol{X}(i) - \boldsymbol{m})^{\textrm{T}} \\
= & \begin{bmatrix}
(x_i - m_x)(x_i - m_x) & (x_i - m_x)(y_i - m_y) & (x_i - m_x)(z_i - m_z) \\
(y_i - m_y)(x_i - m_x) & (y_i - m_y)(y_i - m_y) & (y_i - m_y)(z_i - m_z) \\
(z_i - m_z)(x_i - m_x) & (z_i - m_z)(y_i - m_y) & (z_i - m_z)(z_i - m_z)
\end{bmatrix},
\end{aligned}
$$
因此 `$\boldsymbol{X}$` 的方差-协方差矩阵由下式给出
$$
E\left( (\boldsymbol{X} - \boldsymbol{m})(\boldsymbol{X} - \boldsymbol{m})^{\textrm{T}} \right) = \begin{bmatrix} s_{xx} & s_{xy} & s_{xz} \\ s_{yx} & s_{yy} & s_{yz} \\ s_{zx} & s_{zy} & s_{zz} \end{bmatrix},
$$
其中
$$
\begin{aligned}
s_{xx} &= \frac{1}{n} \sum_{i=1}^n (x_i - m_x)², \\
s_{xy} &= \frac{1}{n} \sum_{i=1}^n (x_i - m_x)(y_i - m_y),
\end{aligned}
$$
而 `$s_{xz}, s_{yx}, s_{yy}, s_{yz}, s_{zx}, s_{zy}, s_{zz}$` 的定义类似。¹²⁸

**程序**：`principal.py`

**第 1 行**：使用函数 `eigh` 来获取特征值和特征向量。使用它而不是 `eig`，以便特征向量构成一个标准正交基。

**第 5 行**：`mean` 代表均值 `$\boldsymbol{m}$`。

**第 6–9 行**：计算方差-协方差矩阵。

**第 10 行**：打印方差-协方差矩阵的特征值。

**第 11、12 行**：通过酉矩阵 `U` 进行坐标变换后，绘制三维散点图（图 10.5，右）和相关图（图 10.7）。

图 10.7
主成分分析后的相关图

令 `$\boldsymbol{a}_1, \boldsymbol{a}_2, \dots, \boldsymbol{a}_n \in \mathbb{R}^m$` 为随时间 `$t = 1, \dots, n$` 变化的 *m* 维数据。令 `$\boldsymbol{A} = [\boldsymbol{a}_1 \ \boldsymbol{a}_2 \ \dots \ \boldsymbol{a}_n] \in M_{\mathbb{R}}(m, n)$`，并考虑其奇异值分解
$$
\boldsymbol{A} = \boldsymbol{U\Sigma V},
$$
其中 `$\boldsymbol{\Sigma}$` 在 `$(i, i)$` (`$i = 1, 2, \dots, k$`) 处具有奇异值 `$s_1 \geqq s_2 \geqq \cdots \geqq s_k > 0$`。假设 `$\boldsymbol{U} = [\boldsymbol{e}_1 \ \boldsymbol{e}_2 \ \dots \ \boldsymbol{e}_m]$`，其列向量为 `$\boldsymbol{e}_i \in \mathbb{R}^m$` (`$i = 1, 2, \dots, m$`)，且 `$\boldsymbol{V}$` 由 (*i*, *j*) 元素 `$\varphi_{ij} \ (i, j = 1, 2, \dots, n)$` 构成。那么，我们有
$$
\boldsymbol{a}_j = \sum_{i=1}^k s_i \boldsymbol{e}_i \varphi_{ij} \ \ (j = 1, 2, \dots, n),
$$
我们称之为 *KL* (*Karhunen–Loève*) *展开*。这意味着随时间 *t* 变化的运动 `$t \mapsto \boldsymbol{a}_t$` 可以表示为在 `$\mathbb{R}^m$` 的某个子空间的正交轴上独立运动的运动 `$t \mapsto s_i \boldsymbol{e}_i \varphi_{it}$` (`$i = 1, 2, \dots, k$`) 之和。奇异值代表了这些独立运动的贡献大小。

我们人为地创建一个模型，其中有四个随时间变化的变量，以及两个对运动有显著贡献的隐藏变量。让我们通过一个 Python 实验来找出它们。



**程序：** `KL2.py`

**第 7–13 行**：创建独立的布朗运动 $b_1(t)$ 和 $b_2(t)$，并令
$$
\begin{array}{rrrrrrl}
a_1(t) &=& b_1(t) &+& 2b_2(t) \!,\\
a_2(t) &=& b_1(t) &-& 2b_2(t) \!,\\
a_3(t) &=& 2b_1(t) &+& b_2(t) \!,\\
a_4(t) &=& -2b_1(t) &+& b_2(t) \\
\end{array}
$$
其中 $t = 0.0,\, 0.1,\, ...,\,999.9$。然后，向它们添加噪声以生成 *A*。隐藏变量是 $b_1(t)$ 和 $b_2(t)$，我们可以观测到四个变量 $a_i(t)$ ($i=1,2,3,4$)。

**第 14 行**：对 $\boldsymbol{A}$ 进行奇异值分解。得到的奇异值约为 235.1、155.2、8.1 和 7.8，其中两个较大，两个较小。

**第 17 行**：计算 $\boldsymbol{U\Sigma}'\boldsymbol{V}$，其中 $\boldsymbol{\Sigma}'$ 是通过将 $\boldsymbol{\Sigma}$ 中的两个较小奇异值替换为 0 得到的。

**第 18–28 行**：绘制观测数据的运动轨迹（图 10.8 左）、通过 KL 展开得到的主成分（隐藏变量）的运动轨迹，以及由主成分重构的数据（图 10.8 中）。

**第 29、30 行**：计算原始数据（无噪声）与观测数据之间，以及原始数据与重构数据之间的平方误差（图 10.8 右）。

图 10.8

观测数据、两个主成分和重构数据

设 *d* 为满足 $0 \leqq d \leqq k$ 的整数。对于 $\boldsymbol{A}$ 的奇异值分解 $\boldsymbol{A} = \boldsymbol{U\Sigma V}$，令 $\boldsymbol{\Sigma}_d$ 为通过将 $\boldsymbol{\Sigma}$ 中除最大的 *d* 个元素外的所有对角元素替换为 0 而得到的矩阵。我们可以将 $\boldsymbol{\Sigma}_d$ 写为 $\boldsymbol{P\Sigma Q}$，其中 $\boldsymbol{P}$ 和 $\boldsymbol{Q}$ 分别是阶数为 *m* 和 *n* 的方阵，使得仅从 (1, 1) 到 (*d*, *d*) 的对角元素为 1，所有其他分量为 0。那么，我们有
$$
\boldsymbol{U}\boldsymbol{\Sigma}_d\boldsymbol{V}=\boldsymbol{U}\boldsymbol{P\Sigma Q}\boldsymbol{V}=\left( \boldsymbol{U}\boldsymbol{P}\boldsymbol{U}^*\right) \boldsymbol{A}\left( \boldsymbol{V}^*\boldsymbol{Q}\boldsymbol{V}\right) \!.
$$
这里，$\boldsymbol{U}\boldsymbol{P}\boldsymbol{U}^*$ 和 $\boldsymbol{V}^*\boldsymbol{Q}\boldsymbol{V}$ 分别是定义在 $\mathbb {K}^m$ 和 $\mathbb {K}^n$ 上的正交投影。

对于 $m\times n$ 矩阵 $\boldsymbol{X}$ 和 $\boldsymbol{Y}$，定义
$$
\left\langle {{\boldsymbol{X}}}\bigm |{{\boldsymbol{Y}}}\right\rangle {\mathop {=}\limits ^\textrm{def}}\textrm{Tr}\left( {\boldsymbol{X}}^*{\boldsymbol{Y}}\right) \!,
$$
那么 $\left\langle {\cdot }\bigm |{\cdot }\right\rangle$ 是 $M_{\mathbb {K}}\left( m,n\right)$ 上的一个内积，并且 $M_\mathbb {K}(m,n)$ 成为一个内积空间。

**练习 10.12**

证明上述 $\left\langle {\cdot }\bigm |{\cdot }\right\rangle$ 满足内积的公理。此外，将矩阵 $\boldsymbol{A} \in M_{\mathbb {K}}(m,n)$ 映射到由 $\boldsymbol{A}$ 的元素组成的向量 $\boldsymbol{v} \in \mathbb {K}^{mn}$ 的映射是一个保持内积的线性同构。



定义
$$
\mathfrak {P}_d({\boldsymbol{X}}) {\mathop {=}\limits ^\textrm{def}}\left( {\boldsymbol{U}}{\boldsymbol{P}}{\boldsymbol{U}}^*\right) {\boldsymbol{X}}\left( {\boldsymbol{V}}^*{\boldsymbol{Q}}{\boldsymbol{V}}\right) \!,
$$
那么由于
$$
\left( {\boldsymbol{U}}{\boldsymbol{P}}{\boldsymbol{U}}^*\right) ² = {\boldsymbol{U}}{\boldsymbol{P}}{\boldsymbol{U}}^*
$$
和
$$
\left( {\boldsymbol{V}}^*{\boldsymbol{Q}}{\boldsymbol{V}}\right) ² = {\boldsymbol{V}}^*{\boldsymbol{Q}}{\boldsymbol{V}}
$$
，我们看到
$$
\mathfrak {P}_d^{\,2}=\mathfrak {P}_d
$$
。此外，由于
$$
\begin{aligned} \left\langle {\mathfrak {P}_d({\boldsymbol{X}})}\bigm |{{\boldsymbol{Y}}}\right\rangle = & {} \textrm{Tr}\left( \left( \left( {\boldsymbol{U}}{\boldsymbol{P}}{\boldsymbol{U}}^*\right) {\boldsymbol{X}}\left( {\boldsymbol{V}}^*{\boldsymbol{Q}}{\boldsymbol{V}}\right) \right) ^*{\boldsymbol{Y}}\right) \ =\ \textrm{Tr}\left( {\boldsymbol{X}}^*\left( {\boldsymbol{U}}{\boldsymbol{P}}{\boldsymbol{U}}^*\right) {\boldsymbol{Y}}\left( {\boldsymbol{V}}^*{\boldsymbol{Q}}{\boldsymbol{V}}\right) \right) \\ {} = & {} \left\langle {{\boldsymbol{X}}}\bigm |{\mathfrak {P}_d({\boldsymbol{Y}})}\right\rangle \!, \end{aligned}
$$
我们有
$$
\mathfrak {P}_d^{\,*}=\mathfrak {P}_d
$$
。因此，
$$
\mathfrak {P}_d
$$
是定义在*mn*维空间
$$
M_{\mathbb {K}}\left( m,n\right)
$$
上的一个正交投影，投影到一个
$$
d²
$$
维子空间上。

在第 1.​8 节讨论的 MNIST 字符数据中，每个图像模式对应一个
$$
28\times 28
$$
矩阵
$$
{\boldsymbol{A}}_i
$$
（
$$
i = 1, 2, \dots , N
$$
）。将所有
$$
{\boldsymbol{A}}_i
$$
视为维度为
$$
28 \times 28 = 784
$$
的向量并计算其平均值
$$
{\boldsymbol{A}}
$$
，我们得到图 10.9 中的图像。让我们用 Python 进行实验，看看如果从这个平均值
$$
{\boldsymbol{A}}
$$
计算
$$
\mathfrak {P}_d
$$
并改变 *d* 将其应用于每个模式会发生什么。

![所有模式的平均值](img/524968_1_En_10_Fig9_HTML.png)

图 10.9

所有模式的平均值

**程序**：`mnist_KL2.py`

**第 4 行**：`cutoff` 是 *d*，在 MNIST 的情况下最大值为 28。

**第 5–13 行**：读取 MNIST 训练数据的所有 60000 个模式。

**第 15–17 行**：对所有模式的平均值应用奇异值分解。平均值是在将
$$
28\times 28
$$
位整数数组转换为实数类型后计算的。

**第 19–22 行**：定义一个函数，用于计算给定 *d* 的
$$
\mathfrak {P}_{d}
$$
。

**第 24–33 行**：从每个字符中选取 10 个模式，将
$$
\mathfrak {P}_{d}
$$
应用于它们，并显示获得的图像（图 10.10）。由于
$$
\mathfrak {P}_{28}
$$
是
$$
M_{\mathbb {K}}\left( m,n\right)
$$
上的恒等映射，右下角的图像与原始图像相同。

MNIST 的字符数据将一个字符表示为 784 维空间中的一个点。本实验的目的是观察当正交投影到一个
$$
d²
$$
维子空间上时，*d* 可以小到什么程度字符仍然可读。可以说，对应于特别大的奇异值的特征向量方向是字符可读性的重要方向。这为信息压缩和字符识别技术提供了思路。

![由 $\mathcal {P}_d$ 投影的模式（$d=1, 2, 4, 7, 14, 28$）](img/524968_1_En_10_Fig10_HTML.png)

图 10.10

由
$$
\mathcal {P}_d
$$
投影的模式（
$$
d=1, 2, 4, 7, 14, 28
$$
）

## 10.6 通过线性回归模型估计随机变量



对于一个随机变量序列 `$X_1,X_2,\dots , X_n$`，其真实值我们无法直接获知，我们希望通过另一组随机变量 `$Y_1,Y_2,\dots ,Y_m$` 的实现值来估计它们，而 `$Y_1,Y_2,\dots ,Y_m$` 是 `$X_1,X_2,\dots , X_n$` 的线性组合。我们假设 `$X_1,X_2,\dots , X_n$` 满足
$$ E\left( X_iX_j\right) \ =\ \delta _{ij}\ (i=1,2,\dots ,n, j=1,2,\dots ,m), $$
并且 `$Y_1,Y_2,\dots ,Y_m$` 通过以下线性关系由 `$X_1,X_2,\dots , X_n$` 确定
$$ {\boldsymbol{Y}}\ =\ {\boldsymbol{AX}}, $$
其中
$$ {\boldsymbol{X}} = \left[ \begin{array}{c} X_1\\ X_2\\ \vdots \\ X_n\\ \end{array} \right] \!,\quad {\boldsymbol{Y}} = \left[ \begin{array}{c} Y_1\\ Y_2\\ \vdots \\ Y_m\\ \end{array} \right] \quad \text {且}\quad {\boldsymbol{A}} = \left[ \begin{array}{cccc} a_{11}&{}a_{12}&{}\cdots &{}a_{1n}\\ a_{21}&{}a_{22}&{}\cdots &{}a_{2n}\\ \vdots &{}\vdots &{}&{}\vdots \\ a_{m1}&{}a_{m2}&{}\cdots &{}a_{mn} \end{array} \right] $$
是一个已知矩阵。如果 `${\boldsymbol{A}}$` 是一个正则矩阵，可以通过在上述等式两边乘以 `${\boldsymbol{A}}$` 的逆矩阵来求得 `${\boldsymbol{X}}$`。因此，我们假设 `${\boldsymbol{A}}$` 不一定是正则的。令 `H` 和 `K` 分别为由 `$X_1,X_2,\dots , X_n$` 和 `$Y_1,Y_2,\dots ,Y_m$` 生成的空间，则 `K` 是 `H` 的子空间。我们在 `H` 上定义一个内积
$$ \left\langle {U}\bigm |{V}\right\rangle \ {\mathop {=}\limits ^\textrm{def}}\ E\left( UV\right) $$
其中 `$U, V \in H$`。根据假设，`$\left\{ X_1,X_2,\dots , X_n\right\}$` 是 `H` 的一个标准正交基。令 `$Z_1,Z_2,\dots ,Z_n$` 分别为 `$X_1,X_2,\dots , X_n$` 在 `K` 上的正交投影，则对于每个 `i`，
$$ \left\| {X_i-Z_i}\right\| \ =\ E\bigl (\left( X_i-Z_i\right) ²\bigr )^{1/2}\qquad (i=1,2,\dots ,n) $$
是 `$X_i$` 到 `K` 的最短距离。因为 `$Z_i$` 是 `$Y_1,Y_2,\dots ,Y_m$` 的线性组合，我们可以说 `$Z_i$` 是在 `${\boldsymbol{Y}}$` 条件下 `$X_i$` 的最佳估计。

我们使用标准正交基 `$\left\{ X_1,X_2,\dots , X_n\right\}$` 来表示 `H` 中的随机变量。那么，`$X_1,X_2,\dots ,X_n$` 由构成 `$\mathbb {R}^n$` 标准基的向量 `${\boldsymbol{e}}_1,{\boldsymbol{e}}_2,\dots ,{\boldsymbol{e}}_n$` 表示。另一方面，`$Y_1,Y_2,\dots ,Y_m$` 的表示 `${\boldsymbol{y}}_1, {\boldsymbol{y}}_2, \dots , {\boldsymbol{y}}_m$` 由下式确定
$$ \left[ {\boldsymbol{y}}_1\ {\boldsymbol{y}}_2\ \dots \ {\boldsymbol{y}}_m\right] ^\textrm{T}\ =\ {\boldsymbol{A}}\left[ {\boldsymbol{e}}_1\ {\boldsymbol{e}}_2\ \dots \ {\boldsymbol{e}}_n\right] ^\textrm{T}\ = \ {\boldsymbol{A}}. $$
因此，`$\left[ {\boldsymbol{y}}_1\ {\boldsymbol{y}}_2\ \dots \ {\boldsymbol{y}}_m\right] = {\boldsymbol{A}}^\textrm{T}$`，我们看到
$$ K\ =\ \left\langle {\boldsymbol{y}}_1,{\boldsymbol{y}}_2,\dots ,{\boldsymbol{y}}_m\right\rangle \ =\ \textrm{range}\,\bigl ({\boldsymbol{A}}^\textrm{T}\bigr ). $$
因为 `${\boldsymbol{A}}^\dagger {\boldsymbol{A}}$` 是到 `$\textrm{range}\,\bigl ({\boldsymbol{A}}^\textrm{T}\bigr )$` 的正交投影，我们得到 `$Z_1,Z_2,\dots ,Z_n$` 的表示
$$ {\boldsymbol{z}}_1\ =\ \big ({\boldsymbol{A}}^\dagger {\boldsymbol{A}}\big ){\boldsymbol{e}}_1,\quad {\boldsymbol{z}}_2\ =\ \big ({\boldsymbol{A}}^\dagger {\boldsymbol{A}}\big ){\boldsymbol{e}}_2,\quad \dots ,\quad {\boldsymbol{z}}_{n}\ =\ \big ({\boldsymbol{A}}^\dagger {\boldsymbol{A}}\big ){\boldsymbol{e}}_{n} $$
分别对应。因此，我们得到
$$ \left[ \begin{array}{c} Z_1\\ Z_2\\ \vdots \\ Z_n\\ \end{array} \right] \ =\ {\boldsymbol{A}}^\dagger {\boldsymbol{A}}\left[ \begin{array}{c} X_1\\ X_2\\ \vdots \\ X_n\\ \end{array} \right] \ =\ {\boldsymbol{A}}^\dagger \left[ \begin{array}{c} Y_1\\ Y_2\\ \vdots \\ Y_m\\ \end{array} \right] \!. $$

### 示例 10.1

令 `$U_1$` 和 `$U_2$` 为均值为 `$\mu$`、标准差为 `$\sigma > 0$` 的随机变量。令 `Error_1` 和 `Error_2` 为均值为 0、标准差为 `$\tau > 0$` 的随机变量。我们假设 `$U_1, U_2$`、`Error_1` 和 `Error_2` 相互独立。定义
$$ X_1\ {\mathop {=}\limits ^\textrm{def}}\dfrac{U_1-\mu }{\sigma },\quad X_2\ {\mathop {=}\limits ^\textrm{def}}\dfrac{U_2-\mu }{\sigma },\quad X_3\ {\mathop {=}\limits ^\textrm{def}}\dfrac{\textrm{Error}_1}{\tau },\quad X_4\ {\mathop {=}\limits ^\textrm{def}}\dfrac{\textrm{Error}_2}{\tau }, $$
则
$$ E\left( X_iX_j\right) \ =\ \delta _{ij} $$
成立。令 `$Y_1 = \sigma X_1 + \tau X_3$` 和 `$Y_2 = \sigma X_2 + \tau X_4$`，即
$$ \left[ \begin{array}{c} Y_1\\ Y_2\\ \end{array} \right] \ =\ \left[ \begin{array}{cccc} \,\sigma \,&{}0&{}\,\tau \,&{}0\\ 0&{}\,\sigma \,&{}0&{}\,\tau \,\\ \end{array} \right] \left[ \begin{array}{c} X_1\\ X_2\\ X_3\\ X_4\\ \end{array} \right] \!. $$
我们希望通过观测 `$V_1{\mathop {=}\limits ^\textrm{def}}U_1+\textrm{Error}_1 = Y_1 + \mu$` 和 `$V_2{\mathop {=}\limits ^\textrm{def}}U_2+\textrm{Error}_2 = Y_2 + \mu$` 来估计 `$U_1 = \sigma X_1 + \mu$` 和 `$U_2 = \sigma X_2 + \mu$`。我们有
$$ \left[ \begin{array}{cccc} \,\sigma \,&{}0&{}\,\tau \,&{}0\\ 0&{}\,\sigma \,&{}0&{}\,\tau \,\\ \end{array} \right] ^\dagger \ =\ \frac{1}{\sigma ²+\tau ²}\left[ \begin{array}{cc} \,\sigma \,&{}0\\ 0&{}\,\sigma \,\\ \,\tau \,&{}0\\ 0&{}\,\tau \,\\ \end{array} \right] \!. $$
我们可以通过以下程序来验证这一点。

**程序：** `ginv.py`

![](img/524968_1_En_10_Figz_HTML.png)
![](img/524968_1_En_10_Figaa_HTML.png)

因此，令 `$\rho = \dfrac{\sigma }{\sigma ²+\tau ²}$`，我们得到 `$Z_1= \rho Y_1$` 和 `$Z_2=\rho Y_2$` 分别作为 `$X_1$` 和 `$X_2$` 的最佳估计。因此，
$$ W_i\ =\ \sigma Z_i+\mu \ =\ \sigma \rho Y_i + \mu \ =\ \sigma \rho \left( V_i-\mu \right) +\mu \ =\ \frac{\sigma ²V_i + \tau ²\mu }{\sigma ²+\tau ²} $$
是 `$U_i$`（`$i = 1,2$`）的最佳估计。

当变量 `$U_1, U_2$`、`Error_1` 和 `Error_2` 服从正态分布时，我们使用 NumPy 根据上述结果进行计算，并说明真实值、观测值和估计值之间的关系。我们可以观察到，估计值通常比观测值更接近真实值（图 10.11）。

![](img/524968_1_En_10_Fig11_HTML.png)



图 10.11

示例 1 中的估计

**程序：** `estimate1.py`![](img/524968_1_En_10_Figab_HTML.png)

**第 8、9 行**：`U1`（同理 `U2`、`Error1` 和 `Error2`）是一个数组，由随机变量 `U_1`（同理 `U_2`、`Error_1` 和 `Error_2`）的 `n = 50` 个采样组成。虽然这里假设每个随机变量都服从正态分布，但我们也可以采用任何具有已知均值和方差的分布。

**第 10 行**：数组 `V1`（同理 `V2`）由随机变量 `V_1`（同理 `V_2`）的 *n* 个采样组成。

**第 11、12 行**：使用上述公式，通过观测值 `V1` 和 `V2` 分别计算 `U1` 和 `U2` 的最佳估计值 `W1` 和 `W2`。

**第 16–18 行**：用 `•` 标记由 `U1` 和 `U2` 的分量依次配对形成的 *n* 个点（平面向量）。同时，用 `×` 标记 `V1` 和 `V2`，用 `■` 标记 `W1` 和 `W2`。

**第 22、23 行**：用线段连接每个 `•`（真实值）和 `×`（观测值），以及 `•` 和 `■`（估计值）。

**第 24、25 行**：计算这两条线段各自的平均长度（= 平均误差）。![](img/524968_1_En_10_Figac_HTML.png)

### 示例 10.2

设 `U_1, U_2, \dots, U_n, V_1, V_2, \dots, V_n` 是服从标准正态分布的独立概率变量。对于 `\tau, \rho, \sigma > 0`，令
`X_1 = \sigma U_1, \quad X_i = \rho X_{i-1} + \sigma U_i \quad (i=2,3,\dots, n)`
以及
`Y_i = X_i + \tau V_i \quad (i=1,2,\dots, n).`
我们希望通过观测 `Y_1, Y_2, \dots, Y_n` 来估计 `X_1, X_2, \dots, X_n`。消去 `X_i`，上述情况可表示为
` \left[ \begin{array}{c} Y_1\\ Y_2\\ Y_3\\ \vdots \\ Y_n\\ \end{array} \right] \ =\ \left[ \begin{array}{cccccccccc} \sigma &{}0&{}0&{}\cdots &{}0&{}\tau &{}0&{}0&{}\cdots &{}0\\ \rho \sigma &{}\sigma &{}0&{}\cdots &{}0&{}0&{}\tau &{}0&{}\cdots &{}0\\ \rho ²\sigma &{}\rho \sigma &{}\sigma &{}\cdots &{}0&{}0&{}0&{}\tau &{}\cdots &{}0\\ \vdots &{}\vdots &{}\vdots &{}\ddots &{}\vdots &{}\vdots &{}\vdots &{}\vdots &{}\ddots &{}\vdots \\ \,\rho ^{n-1}\sigma \,&{}\,\rho ^{n-2}\sigma \,&{}\,\rho ^{n-3}\sigma \,&{}\,\cdots \,&{}\,\sigma \,&{}\,0\,&{}\,0\,&{}\,0\,&{}\,\cdots \,&{}\,\tau \,\\ \end{array} \right] \left[ \begin{array}{c} U_1\\ \vdots \\ U_n\\ V_1\\ \vdots \\ V_n\\ \end{array} \right] \!. `
我们可以通过计算右侧矩阵的广义逆，从 `Y_1, Y_2, \dots, Y_n` 中估计 `U_1, U_2, \dots, U_n`。设这些估计值为 `W_1, W_2, \dots, W_n`，那么通过以下公式得到的 `Z_1, Z_2, \dots, Z_n`
` Z_1 = \sigma W_1, \quad Z_i = \rho Z_{i-1} + \sigma W_i \qquad (i=2,3,...,n) `
被认为是 `X_1, X_2, \dots, X_n` 的最佳估计值。

在 NumPy 中进行此计算，我们绘制出真实值、观测值和估计值随时间变化的图形。我们可以观察到，估计值的变化比观测值的变化更接近真实值的变化（图 10.12）。

**程序：** `estimate2.py`![](img/524968_1_En_10_Figad_HTML.png)

**第 4 行**：设置参数。

**第 5 行**：显式设置随机数的种子，以便与下一节描述的卡尔曼滤波器的估计进行比较。

**第 7–10 行**：生成 `X_1, X_2, \dots, X_n` 和 `Y_1, Y_2, \dots, Y_n` 的实现值。

**第 12–17 行**：求用于估计的广义逆。

**第 19–31 行**：获取估计值并计算平方误差。绘制显示真实值、观测值和估计值的图形。![](img/524968_1_En_10_Figae_HTML.png)

真实值与观测值之间的平方误差约为 0.9，真实值与估计值之间的平方误差约为 0.5。![](img/524968_1_En_10_Fig12_HTML.png)

图 10.12

示例 2 中的估计

## 10.7 卡尔曼滤波器

考虑一个在崎岖路面上自动行驶的机器人。该机器人使用传感器跟踪其位置，并在路面影响下偏离预定方向时进行修正。然而，传感器（例如摄像头）也会在路面影响下振动，并不总是能给出正确的状态信息。在这种情况下，需要实时去除传感器中附加的误差分量。

在上一节的示例 10.2 的估计问题中，我们已知 `Y_1, Y_2, \dots, Y_n` 的实现值，并估计 `X_1, X_2, \dots, X_n` 的实现值。这里，对于相同的概率模型，随着时间 `k = 1,2, \dots, n` 的推移，我们根据观测值 `Y_k` 和紧接其前估计 `X_{k-1}` 的值 `Z_{k-1}` 来估计 `X_k`。设随机变量 `U_1, U_2, \dots, U_n, V_1, V_2, \dots, V_n` 与之前相同，并设 *H* 为由它们所有生成的线性空间。



所有 `X_1,X_2,\dots ,X_n,Y_1,Y_2,\dots ,Y_n` 都属于 `H`，因为它们是 `U_1,U_2,\dots ,U_n` 和 `V_1,V_2,\dots ,V_n` 的线性组合。对于 `X,Y\in H`，我们定义内积 `\left\langle {X}\bigm |{Y}\right\rangle =E\left( XY\right)`，其相关的范数被称为*均方根范数*。由于 `H` 中的所有随机变量平均值为 0，因此属于 `H` 的两个独立随机变量是正交的。^(¹²⁹)



对于 $k \geqq 0$，令 $\boldsymbol{P}_k$ 为到由 $Y_1, Y_2, \dots, Y_k$ 生成的子空间 $H_k$ 上的正交投影。特别地，$H_0 = \{\boldsymbol{0}\}$ 且 $\boldsymbol{P}_0$ 是零映射。我们想要的是对每个 $k$ 定义 $Z_k \stackrel{\text{def}}{=} \boldsymbol{P}_k(X_k)$，这是 $H_k$ 中使 $E\bigl((X_k - Z)²\bigr)$ 最小化的元素 $Z$。令 $Z_k' \stackrel{\text{def}}{=} \boldsymbol{P}_{k-1}(X_k)$。那么，$Z_k$ 是 $X_k$ 由 $Y_1, Y_2, \dots, Y_k$ 得到的最佳估计，而 $Z_k'$ 是 $X_k$ 由 $Y_1, Y_2, \dots, Y_{k-1}$ 得到的最佳估计。令
$$
F_k \stackrel{\text{def}}{=} Y_k - Z_k', \quad a_k \stackrel{\text{def}}{=} \|X_k - Z_k'\|² \qquad (k = 1, 2, \dots).
$$
注意 $a_1 = \sigma²$，因为 $Z_1' = \boldsymbol{0}$。根据勾股定理，我们有
$$
\|F_k\|² = \|X_k - Z_k' + \tau V_k\|² = \|X_k - Z_k'\|² + \|\tau V_k\|² = a_k + \tau².
$$
我们看到 $Z_k - Z_k'$ 属于 $H_k$ 且与 $H_{k-1}$ 正交。另一方面，因为
$$
\boldsymbol{P}_{k-1}(Y_k) = \boldsymbol{P}_{k-1}(X_k + \tau V_k) = \boldsymbol{P}_{k-1}(X_k) + \tau \boldsymbol{P}_{k-1}(V_k) = Z_k',
$$
$F_k = Y_k - Z_k' = Y_k - \boldsymbol{P}_{k-1}(Y_k) \in H_k$ 也与 $H_{k-1}$ 正交。由于 $F_k$ 和 $H_{k-1}$ 生成 $H_k$，我们看到 $Z_k - Z_k' = b_k F_k$，其中 $b_k \in \mathbb{R}$。因为
$$
\begin{aligned}
b_k \|F_k\|² &= \langle Z_k - Z_k' \mid F_k \rangle = \langle Z_k \mid F_k \rangle = \langle X_k \mid F_k \rangle = \langle X_k - Z_k' \mid F_k \rangle \\
&= \langle X_k - Z_k' \mid Y_k - Z_k' \rangle = \langle X_k - Z_k' \mid X_k - Z_k' \rangle = \|X_k - Z_k'\|² = a_k,
\end{aligned}
$$
我们得到
$$
b_k = \frac{a_k}{\|F_k\|²} = \frac{a_k}{\tau² + a_k}.
$$
因此，我们得到
$$
Z_k = Z_k' + b_k F_k = Z_k' + \frac{a_k}{\tau² + a_k} (Y_k - Z_k').
$$
这样，如果我们能找到 $a_k$ 和 $Z_k'$，就可以计算 $Z_k$。对
$$
X_k = \rho X_{k-1} + \sigma U_k, \qquad \cdots (\dagger)
$$
两边应用 $\boldsymbol{P}_{k-1}$，我们有
$$
Z_k' = \boldsymbol{P}_{k-1}(X_k) = \rho \boldsymbol{P}_{k-1}(X_{k-1}) = \rho Z_{k-1}, \qquad \cdots (\dagger\dagger)
$$
注意到 $\boldsymbol{P}_{k-1}(U_k) = 0$。这样，我们得到差分方程
$$
Z_k = \rho Z_{k-1} + \frac{a_k}{\tau² + a_k} (Y_k - \rho Z_{k-1}).
$$
由 $(\dagger)$ 和 $(\dagger\dagger)$，我们有
$$
X_k - Z_k' = \rho (X_{k-1} - Z_{k-1}) + \sigma U_k,
$$
且上式右边的两项彼此正交。因此，根据勾股定理，我们有
$$
\|X_k - Z_k'\|² = \rho² \|X_{k-1} - Z_{k-1}\|² + \sigma².
$$
令 $c_k \stackrel{\text{def}}{=} \|X_k - Z_k\|²$ 对于 $k > 0$，且 $c_0 = 0$。那么上述等式变为
$$
a_k = \rho² c_{k-1} + \sigma².
$$
另一方面，由
$$
\langle X_k - Z_k \mid Z_k - Z_k' \rangle = \langle \boldsymbol{P}_k(X_k - Z_k) \mid Z_k - Z_k' \rangle = \langle Z_k - Z_k \mid Z_k - Z_k' \rangle = 0,
$$
$X_k - Z_k$ 和 $Z_k - Z_k'$ 正交，所以再次根据勾股定理，我们有
$$
\|X_k - Z_k'\|² = \|X_k - Z_k\|² + \|Z_k - Z_k'\|²,
$$
即，
$$
a_k = c_k + \|b_k F_k\|² = c_k + b_k² (\tau² + a_k) = c_k + \frac{a_k²}{\tau² + a_k}
$$
成立。总结一下，从 $Z_0 = 0$ 和 $a_1 = \sigma²$ 开始，我们可以通过以下公式依次计算 $Z_k$：
$$
\begin{aligned}
Z_k &= \rho Z_{k-1} + \frac{a_k}{\tau² + a_k} (Y_k - \rho Z_{k-1}), \\
c_k &= a_k - \frac{a_k²}{\tau² + a_k}, \\
a_{k+1} &= \rho² c_k + \sigma².
\end{aligned}
$$
我们称这个 $Z_k$ 为 $X_k$ 由观测值 $Y_1, Y_2, \dots, Y_k$ 得到的 *卡尔曼滤波器*。



请注意，根据 `(\dagger \dagger )` 中的关系，要通过 `Y_1, Y_2, \dots , Y_k` 获得 `X_{k+1}` 的预测（外推），我们只需将 `Y_1,Y_2,\dots ,Y_k` 的滤波器 `Z_k` 乘以 `\rho` 即可。

此处，`\sigma`、`\tau` 和 `\rho` 是与时间无关的常数（稳态），但即使它们随时间变化（非稳态），例如变为 `\sigma _k`、`\tau _k` 和 `\rho _k`，差分方程依然有效，只需分别将 `\sigma`、`\tau` 和 `\rho` 替换为 `\sigma _k`、`\tau _k` 和 `\rho _k` 即可。然而，这些值必须始终已知。

让我们使用卡尔曼滤波器，针对与程序 `estimate2.py` 中相同的真实值和观测值数据，来求取估计值。

**程序**：`kalman.py`![](img/524968_1_En_10_Figaf_HTML.png)

**第 4 行**：使用与 `estimate2.py` 相同的随机种子，我们得到相同的 `x` 和 `y` 图形（图 10.13）。

**第 8–15 行**：在更新真实值 `x` 和观测值 `y` 的同时，每次使用卡尔曼方法计算估计值 `z`。![](img/524968_1_En_10_Figag_HTML.png)![](img/524968_1_En_10_Fig13_HTML.png)

图 10.13

卡尔曼滤波器估计

真实值与估计值之间的平方误差约为 0.7。这大于 `estimate2.py` 中计算整个区间观测值估计值时产生的误差。这是因为卡尔曼滤波器仅使用截至每个当前时刻的观测值（无法使用未来信息）。



脚注 123456789101112

## 符号

- `$$2^A $$` (幂集)
- `$$= $$` (集合相等)
- `$$C\left(\left[a,b\right],\mathbb K \right) $$` (连续函数空间)
- `$$N\left({\boldsymbol{A}}\right) $$` (数值半径)
- `$$P(x) $$` (命题函数)
- `$$Y^X $$` (从 `$$X $$` 到 `$$Y $$` 的所有映射的集合)
- `$$\boldsymbol{A}^{\prime } $$` (余子式矩阵)
- `$${\boldsymbol{A}}^\dagger $$` (广义逆矩阵)
- `$$\boldsymbol{A}^p $$` (`$$p $$` 次幂矩阵)
- `$$\boldsymbol{A}^{-1} $$` (逆矩阵)
- `$$\boldsymbol{E}_1^{\left(i,j,c\right)} $$` (初等矩阵)
- `$$\boldsymbol{E}_2^{\left(i,j\right)} $$` (初等矩阵)
- `$$\boldsymbol{E}_3^{\left(i,c\right)} $$` (初等矩阵)
- `$$\boldsymbol{I} $$` (单位矩阵)
- `$$\boldsymbol{I}_n $$` (`$$n $$` 阶单位矩阵)
- `$$\boldsymbol{O} $$` (零矩阵)
- `$$\boldsymbol{O}_{mn} $$` (`$$(m,n) $$` 形状的零矩阵)
- `$${\boldsymbol{x}}\ &gt;\ {\boldsymbol{y}} $$` (向量不等式)
- `$${\boldsymbol{x}}\ \ge \ {\boldsymbol{y}} $$` (向量不等式)
- `$${\boldsymbol{x}}\ \geqq \ {\boldsymbol{y}} $$` (向量不等式)
- `$$\left|{x}\right|$$` (向量的绝对值)
- `$\left|z\right|$` (绝对值)
- `$$\bot $$` (正交)
- `$$\left\langle {i}\right| $$` (左矢向量)
- `$$\cap $$` (交集)
- `$$\complement $$` (补集)
- `$$\cup $$` (并集)
- `$$\mathop {=}\limits ^\mathrm{def} $$` (定义)
- `$$\displaystyle {\bigcap _{i\in I}W_i} $$` (子空间的交)
- `$$\displaystyle {\int _a^bf\left(x\right)dx} $$` (定积分)
- `$$\displaystyle {\lim _{k\rightarrow \infty }{\boldsymbol{x}}_k} $$` (向量序列的极限)
- `$$\displaystyle {\sum _{k=1}^\infty {\boldsymbol{A}}_k} $$` (矩阵的无穷求和)
- `$$\emptyset $$` (空集)
- `$$\boldsymbol{A}^\mathrm * $$` (伴随矩阵)
- `$$\boldsymbol{A}^\mathrm T $$` (转置矩阵)
- `$$\Leftrightarrow $$` (命题等价)
- `$$\exp \left({\boldsymbol{A}}\right) $$` (矩阵指数)
- `$$\Rightarrow $$` (蕴含)
- `$$\in $$` (属于)
- `$${\langle {\,\cdot \,}\bigm |{\,\cdot \,}\rangle }$$` (内积)
- `$$\left\langle {{\boldsymbol{A}}{\boldsymbol{B}}_{\textrm{HS}}}\right\rangle $$` (希尔伯特-施密特范数)
- `$$\left|{i}\right\rangle $$` (右矢向量)
- `$$\left(-\infty ,\infty \right) $$` (所有实数)
- `$$\left(-\infty ,a\right) $$` (所有小于 `$$a $$` 的实数)
- `$$\left(-\infty ,a\right] $$` (所有小于或等于 `$$a $$` 的实数)
- `$$\left(a,\infty \right) $$` (所有大于 `$$a $$` 的实数)
- `$$\left(a,b\right) $$` (开区间)
- `$$\left(a,b\right] $$` (左开右闭区间)
- `$$\left[a,\infty \right) $$` (所有大于或等于 `$$a $$` 的实数)
- `$$\left[a,b\right) $$` (左闭右开区间)
- `$$\left[a,b\right] $$` (闭区间)
- `$$\left[a_{i_{1} i_{2} \cdots i_{n}}\right]{}_{i_1=1}^{k_1},{}_{i_2=1}^{k_2},\cdots ,{}_{i_n=1}^{k_n} $$` (`$$n $$` 维数组)
- `$$\left[a_{ij}\right]{}_{i=1}^k,{}_{j=1}^l $$` (矩阵)
- `$$\left\langle A \right\rangle $$` (张成空间)
- `$$\left\langle \boldsymbol{a}_1, \boldsymbol{a}_2, \dots , \boldsymbol{a}_n\right\rangle $$` (张成空间)
- `$$\llbracket \boldsymbol{A}\rrbracket $$` (绝对值矩阵)
- `$$\left.\{{\boldsymbol{A}}_k\right.\}_{k=1}^\infty $$` (矩阵序列)
- `$$\left.\{{\boldsymbol{x}}_k\right.\}_{k=1}^\infty $$` (向量序列)
- `$$\left.\{x_n\right.\}_{n=1}^\infty $$` (序列)
- `$$\leftrightarrow $$` (当且仅当)
- `$$\mapsto $$` (映射到)
- `$$\mathbb C $$` (复数)
- `$$\mathbb K $$` (标量域)
- `$$\mathbb N $$` (自然数)
- `$$\mathbb R $$` (实数)
- `$$\mathbf diag $$` (对角矩阵)
- `$$\mathbf proj _W $$` (正交投影)
- `$$\mathrm Im $$` (虚部)
- `$$\mathrm Re $$` (实部)
- `$$\mathrm Tr $$` (迹)
- `$$\mathrm det $$` (行列式)
- `$$\mathrm id _X $$` (恒等映射)
- `$$\mathrm kernel $$` (核)
- `$$\mathrm range $$` (值域)
- `$$\mathrm rank $$` (秩)
- `$$\left\| {\,\cdot \,}\right\| $$` 范数
- `$${\left\| {\,\cdot \,}\right\| }_1 $$` `$$L¹$$`-范数
- `$${\left\| {\,\cdot \,}\right\| }_1 $$` `$$l¹$$`-范数
- `$${\left\| {\,\cdot \,}\right\| }_2 $$` `$$L²$$`-范数
- `$${\left\| {\,\cdot \,}\right\| }_2 $$` `$$l²$$`-范数，欧几里得范数
- `$${\left\| {\,\cdot \,}\right\| }_\infty $$` `$$L^\infty$$`-范数
- `$${\left\| {\,\cdot \,}\right\| }_\infty $$` `$$l^\infty$$`-范数
- `$$\left\| {\boldsymbol{A}}\right\| $$` (矩阵范数)
- `$$\left\| {\boldsymbol{A}}\right\|_{\text{HS}}$$`
- `$$\left\| {\boldsymbol{A}}\right\|_{\text{Tr}}$$` (迹范数)
- `$$\not = $$` (集合不等)
- `$$\not \in $$` (不属于)
- `$$\not \in $$` (不属于)
- `$$\oplus$$` (线性映射的直和)
- `$$\oplus$$` (线性矩阵的直和)
- `$$\oplus$$` (直和)
- `$$\otimes$$` (张量积)
- `$$\overline{z} $$` (复共轭)
- `$$\rho \left({\boldsymbol{A}}\right) $$` (谱半径)
- `$$\rightarrow $$` (蕴含)
- `$$\setminus $$` (集合差)
- `$$\sigma \left(p_1,p_2,\dots ,p_n\right) $$` (置换的符号)
- `$$\root 2 \of {\boldsymbol{A}} $$` (矩阵的平方根)
- `$$\root k \of {\boldsymbol{A}} $$` (矩阵的 `$$k $$` 次方根)
- `$$\sqrt{\boldsymbol{A}} $$` (矩阵的平方根)
- `$$\subseteq $$` (子集)
- `$$ \mathop {\subset}\limits_{\not =}$$` (真子集)
- `$$\vee $$` (或)
- `$$\wedge $$` (与)
- `$$e^{{\boldsymbol{A}}} $$` (矩阵指数)
- `$$f: X\rightarrow Y $$` (映射)
- `$$f\left(A\right) $$` (像)
- `$$f^{-1} $$` (逆映射)
- `$$f^{-1}\left(B\right) $$` (原像)
- `$$g\circ f $$` (复合)
- `$$p\left({\boldsymbol{A}}\right) $$` (矩阵多项式)
- `$$\{\} $$` (空集)

## Python 符号

- `=`
- `+=`
- `-=`
- `/=`
- `.`
- `;`
- `$$< $$`
- `===`
- `$$\texttt {&gt;&gt;&gt;} $$`
- `#`
- `%%`
- `s`
- `&`
- `___init__`
- `'__main__'`
- `'__name__'`
- `|`
- `A`
- `abs`
- `all`
- `and`
- `B`
- `\break`
- `C`
- `class`
- `complex`
- `1.0j`
- `1j`
- `.conjugate`
- `.imag`
- `.real`
- `D`
- `def`
- `dict`
- `{}`
- `divmod`
- `E`
- `elif`
- `else`
- `enumerate`
- `eval`
- `F`
- `False`
- `float`
- `for ... in ...`
- `from ... import ...`
- `functools`
- `reduce`
- `G`
- `gram_schmidt`
- `graphviz`
- `I`
- `if ... if ... else ...`
- `import ... as`
- `in`
- `int`
- `J`
- `jpg`
- `L`
- `lambda`
- `len`
- `list`
- `[]`
- `.append`
- `.pop`
- `.sort`
- `M`
- `map`
- `math`
- `matplotlib.pyplot`
- `axis`
- `hist`
- `imshow`
- `plot`
- `quiver`
- `scatter`
- `show`
- `subplot`
- `subplots`
- `subplots_adjust`
- `text`
- `tick_params`
- `xlim`
- `ylim`
- `yticks`
- `matplotlib.pyplot.figure`
- `add_subplot`
- `set_xlim`
- `set_ylim`
- `set_zlim`
- `max`
- `min`
- `mpl_toolkits.mplot3d.Axes3D`
- `N`
- `None`
- `not`
- `numpy`
- `arange`
- `array`
- `.all`
- `.any`
- `.astype`
- `.conj`
- `.conjugate`
- `.copy`
- `.cumsum`
- `.dot`
- `.max`
- `.reshape`
- `.shape`
- `.sum`
- `.T`
- `.tolist`
- `.transpose`
- `concatenate`
- `conj`
- `cos`
- `cumsum`
- `diag`
- `dot`
- `dtype`
- `e`
- `exp`
- `eye`
- `fromfile`
- `identity`
- `inf`
- `inner`
- `isreal`
- `matrix`
- `.H`
- `ones`
- `outer`
- `linspace`
- `pi`
- `sin`
- `sort`
- `sqrt`
- `tan`
- `tensordot`
- `trace`
- `uint`
- `vdot`
- `zeros`
- `numpy.fft`
- `fft`
- `ifft`
- `numpy.linalg`
- `cond`
- `det`
- `eig`
- `eigh`
- `inv`
- `matrix_rank`
- `norm`
- `pinv`
- `solve`
- `svd`
- `numpy.polynomial.legendre`
- `numpy.random`
- `choice`
- `normal`
- `permutation`
- `randint`
- `seed`
- `shuffle`
- `uniform`
- `O`
- `or`
- `P`
- `pdf`
- `PIL.Image`
- `png`
- `prime`
- `print`
- `pyx`
- `R`
- `range`
- `repr`
- `return`
- `S`
- `scipy.io.wavread`
- `write`
- `scipy.io.wavfile`
- `wav`
- `self`
- `set`
- `.intersection`
- `.issubset`
- `.union`
- `set()`
- `sorted`
- `sound`
- `Sound`
- `str`
- `"'".format`
- `split`
- `sum`
- `sympy`
- `cos`
- `det`
- `diag`
- `E`
- `eye`
- `factor`
- `factor_list`
- `I`
- `Integer`
- `integrate`
- `Lambda`
- `latex`
- `Matrix`
- `.C`
- `.charpoly`
- `.col_join`
- `.copy`
- `.det`
- `.diagonalize`
- `.eigenvals`
- `.eigenvects`
- `.evalf`
- `.H`
- `.jordan_form`
- `.norm`
- `.rank`
- `.row_join`
- `.simplify`
- `.subs`
- `.T`
- `oo`
- `pi`
- `Rational`
- `.evalf`
- `simplify`
- `sin`
- `solve`
- `sqrt`
- `Symbols`
- `symbols`
- `var`
- `eye`
- `zeros`
- `sympy.abc`
- `a,b,c`
- `theta`
- `x,y`
- `sympy.polys.orthopolys`
- `T`
- `time`
- `timeit`
- `tkinter`
- `True`
- `tuple()`
- `V`
- `vpython`
- `arrow`
- `box`
- `canvas`
- `camera`
- `capture`
- `color`
- `curve`
- `helix`
- `label`
- `mag`
- `points`
- `proj`
- `rate`
- `sphere`
- `vec`
- `vector`
- `W`
- `wav`
- `while`
- `with open(...) as`
- `.readlines`
- `.read`
- `.write`
- `Z`
- `zip`

## 索引

### A

- 绝对值
- 接受函数
- 可加性
- 仿射空间
- 算法
- 非周期
- 参数
  - 实参 —
  - 形参 —
  - 名称 —
  - 位置 —
- 数组
- Audacity
- 增强赋值
  - — 运算符
  - — 语句
- 公理
  - — 内积的
  - — 范数的

### B

- 回代
- 基
- 属于
- 双射
- 双射的
- 双线性
- 二元函数
- 块
- 布尔值
- 边界
- 广播

### C

- 笛卡尔积
- 柯西序列
- 单元格
- 特征
  - — 方程
  - — 多项式
- 类
- 类初始化方法
- 对...封闭
  - — 标量乘法
  - — 向量求逆
  - — 向量求和
- 余子式
- 列
- 交换
- 编译器
- 补集
- 完备
- 复平面
- 分量
- 复合
- 条件数
- 条件子句
- 共轭
  - 复 —
- 构造函数
- 包含
- 收敛
- 相关系数
- 克拉默公式
- CSV 格式
- 截止频率

### D

- 数据类型
- 分解
- 可定义
- 导数
- 导函数
- 破坏性
- 行列式
- 对角元素
- 字典
- 差集
- 可微
- 微分
- 微分算子
- 维数
- 直积
- 直和
  - — 分解
  - — 线性映射的
  - — 矩阵的
- 分配律
- 定义域

### E

- 边
- 编辑窗口
- 特征方程
  - -多项式
  - -空间
  - -值
  - -向量
- 元素
- 初等
  - — 列变换
  - — 矩阵
  - — 矩阵运算
  - — 行变换
- 嵌入
- 空集
- 等价
  - — 类
  - — 关系
- 等价的
- 遍历
  - — 假设
  - — 定理
- 欧拉公式
- 事件
- 事件驱动编程
- 存在
  - — 逆
  - — 零
- 展开
- 期望
- 期望值
- 指数定律
- 指数分布
- 外延定义
- 外部

### F

- F-字符串
- 假
- 族
- 滤波器
  - 卡尔曼 —
  - 低通 —
- 有限集
- 浮点二进制数
- 前向消元
- 傅里叶
  - — 分析
  - — 系数
  - — 展开
  - — 积分
  - — 级数
  - — 级数展开
  - — 变换
    - 离散 — 变换
    - 离散逆 — 变换
    - 快速 — 变换
- 自由变量
- 频率
- 弗罗贝尼乌斯数
- 函数

### G

- 伽罗瓦理论
- 高斯消元法
- 广义特征空间
- 由...生成
- GIMP
- 格拉姆-施密特正交化
- 图

### H

- 哈达玛积
- 具有零向量
- 厄米性质
- 齐次性
  - 绝对—
  - 共轭—

### I

- 当且仅当
- 像
  - 逆 —
- 虚部
- 不可变
- 蕴含
- 导入
- 缩进
- 索引
- 无穷
- 集成开发环境 (IDE)
- 初值
- 单射
- 内联 for 语句
- 内积
  - — 空间
  - 标准—
- 实例
- 内涵定义
  - — (数学中的集合)
  - — 列表的 (Python)
- 交互
- 交互模式
- 内部
- 解释器
- 交集
- 区间
  - 闭 —
  - 左闭右开 —
  - 有限 —
  - 无限 —
  - 开 —
  - 左开右闭 —
- 不变
- 不可约
- 同构

### J

- 约当
  - — 块
  - — 分解
  - — 标准形

### K

- 卡洛宁-洛伊夫展开
- 核
- KL 展开
- 克罗内克积
- 克罗内克δ
- `$$k $$` 次方根

### L

- Lambda 表达式
- LaTeX
- 最小二乘逼近
- 长度
- 库
- 极限
- 线性
  - — 同构
  - — 映射
  - — 映射
  - — 空间
  - — 变换
  - — 组合
  - — 系统
  - 复 — 空间
  - 共轭 — 映射
  - 微分方程
  - 有限维—空间
  - 无限维—空间
  - 商 — 空间
  - 实 — 空间
  - — 映射的和
  - — 方程组
- 线性性
  - — 期望的
  - — 性质
  - 共轭—
- 线性地
  - — 相关
  - — 无关
- 列表
- 循环计数器

### M

- MacOS
- 映射
  - 恒等 —
  - 逆 —
- 马尔可夫
  - — 随机场
  - 空间 — 性质
  - 平稳 — 链
- 数学归纳法
- 矩阵
  - — 指数
  - — 多项式
  - — 幂
  - — 积
  - — 表示
  - — 单位
  - 伴随—
  - 基变换—
  - 系数—
  - 余子式—
  - 协方差 —
  - 对角—
  - 可对角化—
  - 扩展系数—
  - 生成 —
  - 厄米—
  - 逆—
  - `$$k $$` 次方根—
  - 摩尔-彭罗斯广义逆 —
  - 幂零—
  - 非负定—
  - 非负—
  - 正规—
  - 正交—
  - 正定—
  - 半正定—
  - 正—
  - 实—
  - 正则—
  - 表示—
  - 旋转—
  - 平方根—
  - 方—
  - 状态转移 —
  - 随机 —
  - 对称—
  - 转置—
  - 单位—
  - 酉—
  - 上三角—
  - 方差 —
  - 方差-协方差 —
  - 零—
- 方法
- 中点公式
- 子式
- 模块
- 重数
- 可变

### N

- 自然数
- Ndarray
- `$$n $$` 维数组
- 负相关
- 节点
- 范数
  - `$$L¹ $$`- —
  - `$$L² $$`- —
  - `$$L^\infty $$`- —
  - `$$l¹ $$`- —
  - `$$l² $$`- —
  - `$$l^\infty $$`- —
  - 欧几里得 —
  - 弗罗贝尼乌斯 —
  - 希尔伯特-施密特 —
  - 矩阵—
  - 核—
  - 均方根 —
  - 迹 —
- 归一化
- 赋范空间
- 数值半群

### O

- 对象
- 可观测量
- 观测值
- 单参数半群
- 单射
- 满射
- 轨道
- 阶
- 有序对
- 正交
  - — 补
  - — 多项式
  - — 投影
  - — 系
  - 规范正交 — 系
- 规范正交
  - — 基
  - — 系
- 外积

### P

- 参数
- 置换
  - 偶—
  - 恒等—
  - 奇—
- 佩龙-弗罗贝尼乌斯特征值
- 相平均
- 相空间
- 主元
- 像素
- 极坐标表示
- 多项式
  - 切比雪夫 —
    - 第一类
    - 第二类
  - 埃尔米特 —
  - 拉盖尔 —
  - 勒让德 —
- 正相关
- 正性
  - — 性质
- 势
- 幂集
- 功率谱
- 保持
  - — 逆向量
  - — 线性结构
  - — 标量倍数
  - — 向量和
  - — 零向量
- 主成分分析
- 概率
  - — 幅度
  - — 分布
  - — 测度
  - — 发生
  - 离散 — 空间
  - 有限 — 空间
- 过程
- 乘积公式
- 投影
  - 正交—
  - 正交投影—
- 真子集
- 命题
- 命题函数
- PyX

### Q

- QR 分解
- 量子退火
- 量子叠加
- 引号
- 商集

### R

- 半径
  - 数值—
  - 谱—
- 随机变量
- 值域
- 秩
  - — 向量组的
  - — 矩阵的
- 树莓派
- 实数轴
- 实部
- 递归
- 自反
- 回归
- 表示
- 代表元
- 返回值
- 根
- 行
- 龙格-库塔法

### S

- 样本空间
- 采样
  - — 函数
  - — 点
  - — 值
- 标量
  - – 域
  - — 倍数
- 沙滕积
- 舒尔分解
- 舒尔积
- 屏幕
- 种子
- 集合
- 集合运算
- 形状
- Shell 窗口
- 筛法理论
- 符号
- 相似
- 简谐运动
- 单纯形
- 辛普森法则
- 模拟退火
- 奇异值
- 大小
- 切片
- 解集
- 解空间
- 空间复杂度
- 由...张成
- 规范
- 谱分解
- 谱
- 平方误差
- 标准基
  - — `$$\mathbb{K}^{m}\otimes \mathbb{K}^{n} $$` 的
  - — `$$\mathbb{K}^{n} $$` 的
- 状态
  - — 转移图
  - — 转移概率
  - 平衡 —
  - 吉布斯 —
  - 混合 —
  - 纯 —
  - 平稳 —
- 字符串
- 次可加性
- 子程序
- 子程序
- 下标
- 子集
- 子空间
  - 不变—
  - 正交补 —
  - — 的和
  - 平凡 —
- 满射
- 扫描法
- 符号
- 对称
- 对称差
- 对称性

### T

- 张量积
  - — 线性空间
  - 3 重 —
- 三元运算符
- 定理
  - 基与维数
  - 维数—
  - 傅里叶展开
  - 基本—
  - 代数
  - 盖尔范德公式
  - 平行四边形法则
  - 帕塞瓦尔恒等式
  - 佩龙-弗罗贝尼乌斯—
  - 极化恒等式
  - 勾股—
  - 里斯-费舍尔恒等式
  - 施瓦茨不等式
  - 奇异值分解
  - 马尔可夫链的平稳状态
- 时间平均
- 时间复杂度
- Tkinter
- 迹
- 轨迹
- 传递
- 置换
- 梯形法则
- 三角不等式
- 三角级数展开
- 三引号
- 真
- 真值
  - — 表
  - — 值
- 元组
- 类型转换

### U

- 不确定性原理
- 不相关
- 并集
- 唯一性
  - — 逆向量
  - — 零向量
- 单位
  - — 圆
  - — 圆盘
- 酉等价
  - — 等价
- 酉
  - — 不变
  - — 变换
- 全集

### V

- 方差
- 向量
  - — 值随机变量
  - — 序列
  - — 空间
  - — 和
  - 左矢—
  - 列—
  - 逆 —
  - 右矢—
  - 行—
  - 零 —
- 顶点

### W

- 波长
- 权函数
- Windows

### Z

- 零判断

脚注 12345




1.  这是一个日语成语，意思是“引入一个新话题进行讨论”。↩︎

2.  一个“事项”区别于第 1.3 节中所述集合的元素“事物”。↩︎

3.  字面量是写在 Python 代码中的常量值。除了`True`和`False`，实数`3.14`和字符串`'Python'`也是字面量。↩︎

4.  我们可以从自然数的皮亚诺公理推导出这些性质。这是一个漫长的过程，从证明自然数的性质开始，然后扩展到整数、有理数、实数和复数的情况。此处我们省略了这一过程。↩︎

5.  建议读者参阅分析学教材，以了解这些级数的收敛性讨论。↩︎

6.  使用字母`j`表示虚数单位源于电气工程师的实践，他们使用字母`i`表示电流。将`int`类对象或`float`类对象的字面量放在符号`j`之前，它就变成了表示纯虚数的`complex`类对象的字面量。↩︎

7.  使用了未定义的符号“ ![$$\dots $$](img/524968_1_En_1_Chapter_TeX_IEq88.png) ”和变量`n`。↩︎

8.  读者应查阅关于实数理论的书籍。↩︎

9.  之前未提及的变量`x`被称为*自由变量*，包含“任意`x`”的含义。↩︎

10. 由于历史原因，`{}`表示条目为空的字典。字典将在第 1.6 节中解释。↩︎

11. 数据通过哈希函数分配到计算机内存中，因此集合中元素的分配顺序取决于它们。↩︎

12. 我们将在第 1.6 节解释什么是方法。↩︎

13. 这是一种综合性的表示法，因为幂集 ![$$2^A$$](img/524968_1_En_1_Chapter_TeX_IEq205.png) 被视为从`A`到 ![$$\{0, 1\}$$](img/524968_1_En_1_Chapter_TeX_IEq206.png) 的所有映射的集合，而直积 ![$$X^n$$](img/524968_1_En_1_Chapter_TeX_IEq207.png) 被视为从 ![$$\{1,2,\dots n\}$$](img/524968_1_En_1_Chapter_TeX_IEq208.png) 到`X`的所有映射的集合。↩︎

14. 由于 ![$$a_{11}$$](img/524968_1_En_1_Chapter_TeX_IEq281.png) 可以被读作一维数组的第 11 个分量，因此 ![$$a_{ij}$$](img/524968_1_En_1_Chapter_TeX_IEq282.png) 原本应写作 ![$$a_{i,j}$$](img/524968_1_En_1_Chapter_TeX_IEq283.png) ，但除非引起误解，我们按照惯例这样书写。↩︎

15. 解释代码并在计算机上执行的系统称为语言处理系统。*解释器*是语言处理器驻留在内存中，逐行解释和执行代码的系统。另一方面，*编译器*将整个代码转换为无需语言处理系统干预即可执行的机器语言。将前者视为解释器，后者视为翻译器，我们可以理解各自的优缺点。↩︎

16. 由于内置库中已经使用了名称`array`，因此添加了`nd`以示区分。前缀`nd`表示*n*维。本书中不会使用内置库`array`。↩︎

17. 图形用户界面的缩写，一种可以通过鼠标操作屏幕与计算机交互的程序。↩︎

18. 汉字“空间”。↩︎

19. 扩展名为`.gz`的压缩文件在 macOS 和 Raspberry Pi 上可以通过双击解压。对于 Windows，我们需要安装 7-Zip 或 Lhaplus 等免费软件。↩︎

20. MNIST 手写数据也可以通过与机器学习相关的 Python 库`scikit-learn`和`TensorFlow`获取。↩︎

21. 为避免标量和向量之间的混淆，向量使用粗体。↩︎

22. ![$$+$$](img/524968_1_En_2_Chapter_TeX_IEq10.png) 是一个二元运算，是从 ![$$V \times V$$](img/524968_1_En_2_Chapter_TeX_IEq11.png) 到`V`的映射。重要的是 ![$$\boldsymbol{x}+\boldsymbol{y}$$](img/524968_1_En_2_Chapter_TeX_IEq12.png) 在`V`内确定，这种情况被称为“封闭”。↩︎

23. 这组性质是线性代数理论的起点，因此我们称之为公理。要证明某个空间是线性空间，你需要确定向量和、标量积、零向量和逆向量，然后证明这些公理。↩︎

24. 想象平面（或空间）向量与复数的乘法可能有些困难。但后来，在第 7 章和第 8 章中，我们将发现通过扩展标量乘法，将实线性空间视为复线性空间是有益的。↩︎

25. 在命题“当`P`时，`Q`蕴含`R`”中，`P`、`Q`和`R`分别被称为前提、假设和结论。这种断言形式意味着在假设`P`和`Q`为真的情况下，通过证明推导出`R`。有时前提不出现或被省略。此处每个命题中， ![$$\boldsymbol{x}$$](img/524968_1_En_2_Chapter_TeX_IEq60.png) 、 ![$$\boldsymbol{y}$$](img/524968_1_En_2_Chapter_TeX_IEq61.png) 和 ![$$\boldsymbol{z}$$](img/524968_1_En_2_Chapter_TeX_IEq62.png) 是线性空间中的向量且`a`是标量的前提被省略了。↩︎

26. 我们经常使用这种使用 lambda 公式定义函数的方法，尽管在给出 Python 标准编码风格的文档 PEP8 中不推荐这样做。↩︎

27. `m`、`n`和`i`必须是小于 10 的自然数，但如果其中任何一个大于或等于 10，我们可以用逗号分隔书写它们，它们成为`fig.add_subplot`的前三个参数。↩︎

28. 将函数应用于数组时，该函数会一次性应用于数组的每个元素。这称为*广播*。要将函数应用于列表的每个元素，我们需要使用列表推导式或内置函数`map`。通过使用数组和广播，代码变得更容易阅读，并且当元素数量很大时运行时间更快。它也可以应用于多维数组。↩︎

29. 集合的集合称为*族*。如果你对子空间族的理解有困难，可以想象在 ![$$V=\mathbb {R}²$$](img/524968_1_En_2_Chapter_TeX_IEq214.png) 中通过原点的几条直线的集合，或在 ![$$\mathbb {R}³$$](img/524968_1_En_2_Chapter_TeX_IEq215.png) 中平面的集合。↩︎

30. 有时缩写为*线性映射*。术语*线性变换*也在一些文献中使用。↩︎

31. 我们说 ![$$\boldsymbol{f}$$](img/524968_1_En_2_Chapter_TeX_IEq232.png) *保持线性结构*。↩︎

32. 降噪耳机采用了这一原理，即通过添加其逆信号来抵消来自外部的噪声。↩︎

33. 我们可以使用名为 Audacity 的应用程序将声音录制为 WAV 格式的文件。（参见附录 A.6。）↩︎

34. 执行此操作时，请使用你准备的 WAV 文件的名称。↩︎

35. 这样的子空间的存在性在第 2.​2 节末尾已经证明。↩︎




36. 我们在第 2.1 节中证明了，对于 $\boldsymbol{a}\not =\boldsymbol{0}$，有 $x\boldsymbol{a}=\boldsymbol{0}\Rightarrow x=0$。

37. 线性无关和线性相关不依赖于向量的排列顺序，因此通过重新排列向量，我们可以假设 $x_1\not =0$。

38. 这里的“随机”是指我们根据三维标准正态分布独立地选取两个向量（这里的“独立”是概率论意义上的，而非“线性无关”）。我们可以想象从第 3.6 节图 3.4（右）的点中任意选取了两个点。

39. 首先随机选择 $\vec {a}$，则它不是原点的概率为 1。接下来随机选择 $\vec {b}$，则它不在通过 $\vec {a}$ 和原点的直线上的概率为 1。

40. 如果我们不调用函数 `seed`，则种子取自我们计算机的内部时钟。每次运行时，我们都会得到不同的结果。

41. 根据种子的不同，一个向量可能看起来接近零向量，或者两个向量可能看起来重叠。

42. 如第 3.1 节所述，$\{\}$ 是生成 $\{\boldsymbol{0}\}$ 的最小集合。

43. 如我们在第 3.1 节所定义，如果 `V` 由有限个向量生成，则它是有限维的。

44. 关于无限维的补充说明，请参见第 3.6 节。

45. 本模块定义了用于矩阵各种计算的函数。我们将在第 5 章学习它们。

46. 与内置函数 `print` 类似，函数 `f` 可以有任意数量的参数。例如，如果我们以 `f(a, b, c)` 的格式调用它（三个参数），则函数 `matrix_rank` 会以 `matrix_rank([a, b, c])` 的格式被调用（一个由 `a`、`b` 和 `c` 组成的列表作为参数）。如果我们在 `f` 的定义中省略了形式参数 `x` 前的 `*`，则需要以 `f([a, b, c])` 的格式调用它。

47. 我们有时将子空间的直和区分为*内部*直和，将空间的直和区分为*外部*直和。然而，它们本质上是相同的。

48. VPython 绘制的图像实际上是投影在计算机屏幕这个二维平面上的。当我们用鼠标改变视点时，我们感觉它是在三维空间中绘制的。本书第 6 章之后的一个重要主题就是将高维空间（不仅是三维）投影到更小的空间（平面、直线）中。

49. 对于元素可以通过下标指定的类的对象（如列表、元组和字符串），`slice` 是一种引用其元素的机制。

50. 关于 `cast`，请参见第 1.4 节。

51. 可以说，这就像指着笔记本上某处写的一个矩阵，然后用铅笔在另一处重写同一个矩阵的区别。

52. `reshape` 方法只是通过数组的下标改变了对同一内存的引用方式。

53. 我们不称这个矩阵为逆矩阵。这个名称稍后将用于另一个含义。回想一下，对于一个数 `x`，`x` 的逆是 `1/x` 而不是 $-x$。

54. 与矩阵加法类似，这是逐元素乘积。这种乘积称为 *Schur 积* 或 *Hadamard 积*。除了这种乘积，矩阵还有各种其他乘积。

55. LaTeX 的用法在附录 A.6 节中说明。

56. 即使 `V` 是有限维的，它也有无限多个向量。

57. 这实际上是将在下一节定义的矩阵乘积。

58. `dot` 函数以 `dot(A, B)` 的格式使用，而 `dot` 方法以 `A.dot(B)` 的格式使用。

59. 记作“行 $\times$ 列”，即“将 $\boldsymbol{A}$ 的行与 $\boldsymbol{B}$ 的列逐元素相乘”。

60. $(x'', y'')$ 称为 $(x, y)$ 在 `l` 上的*正交投影*（或*直角投影*）。在第 6 章，我们将学习在一般维度下寻找正交投影及其矩阵表示的不同方法。

61. 注意矩阵乘积的顺序。

62. 一种以给定形式排列输出多个表达式的环境。

63. 我们可以像连接列表一样使用运算符 `+` 连接元组。这并不意味着矩阵的改变，而是将连接后的元组重新设置为矩阵。

64. 对于实矩阵 $\boldsymbol{A}$，$\boldsymbol{A}^\textrm{T}$ 和 $\boldsymbol{A}^*$ 是相同的。

65. 我们需要从 SymPy 导入 `I` 才能在 Python 代码中使用。在默认的 Python 中我们可以使用 `1j`，但它的类型与 `I` 不同。

66. 计算机进行乘法运算比加法运算花费的时间多得多，因此我们忽略加法的计算时间。

67. 存在逆矩阵的概率为 1。

68. 注意，使用 `var('x')` 会覆盖变量 `x`，即使它之前已被定义用于其他用途。

69. 在 NumPy 中，增强赋值运算符可用于数组的任何切片。

70. 这个 $\delta _{ij}$ 称为 *Kronecker delta*，定义为：当 $i=j$ 时 $\delta _{ij} = 1$，否则 $\delta _{ij} = 0$。

71. 由于浮点计算无法避免数值误差，主元的零判断至关重要。如果判断错误，矩阵求逆的计算也会出错。

72. 对此公式感兴趣的读者，建议查阅本书后记中提到的线性代数教科书。

73. 与 `vdot` 函数对应的方法没有被定义为数组类的方法。



74. `W` 必须是有限维的，但 `V` 通常可以是无限维的。如果 `W` 是无限维的，它可能没有正交投影。↩︎

75. 一个能在有限个操作步骤内实现特定目的的过程被称为*算法*。↩︎

76. 向量的顺序可能会影响标准正交系的结果。↩︎

77. ![$$f\geqq 0$$](img/524968_1_En_6_Chapter_TeX_IEq272.png)（或 ![$$f=0$$](img/524968_1_En_6_Chapter_TeX_IEq273.png)）意味着对于所有 ![$$x\in \left[ a,b\right] $$](images/524968_1_En_6_Chapter/524968_1_En_6_Chapter_TeX_IEq276.png)，都有 ![$$f\left( x\right) \geqq 0$$](img/524968_1_En_6_Chapter_TeX_IEq274.png)（或 ![$$f\left( x\right) =0$$](img/524968_1_En_6_Chapter_TeX_IEq275.png)）。↩︎

78. 参见微积分教材。为了用更精细的理论分析函数空间，需要勒贝格积分这一更通用的积分方法，而不是微积分中定积分的黎曼积分。↩︎

79. 其他数值积分方法包括*梯形法则*和*辛普森法则*。参见参考文献中的数值分析教材 [15]。↩︎

80. 参见参考文献中的泛函分析教材。↩︎

81. 我们在此使用了一个通过 `NumPy` 的 `random` 模块模拟生成的一维布朗运动样本函数。↩︎

82. 这是一个与积分定义密切相关的问题。↩︎

83. 这些也在 `SciPy` 中定义。↩︎

84. 基本理论主要是数学家的工作。应用是工程师的工作，典型应用包括电子工程和声学中消除噪声的滤波器设计。物理学家介于数学家和工程师之间。物理学的思想常常对数学理论和工程应用都有贡献。傅里叶分析就是一个典型的例子。↩︎

85. 定义在 ![$$\left( -\infty , \infty \right) $$](img/524968_1_En_6_Chapter_TeX_IEq487.png) 上的函数的傅里叶变换，同样可以通过将其定义域视为一个足够大的有限区间上足够多的采样点集合来计算。↩︎

86. 离散傅里叶变换是通过将一个 `n` 维向量乘以基变换矩阵得到的，因此如果正常计算，它所需的时间与 `n` 阶矩阵的元素数量 ![$$n²$$](img/524968_1_En_6_Chapter_TeX_IEq505.png) 成正比。相比之下，快速傅里叶变换已知所需时间与 ![$$n\log n$$](img/524968_1_En_6_Chapter_TeX_IEq506.png) 成正比。这种方法利用了基变换矩阵具有特殊形式这一事实。参见参考文献中的数值分析教材 [15]。↩︎

87. 这些是对象特有的变量，通过以对象名为前缀来引用，例如 `S.something`。↩︎

88. 方法是在对象类中定义的函数。用对象名作为前缀来标记它，例如 `S.doing`。↩︎

89. 在面向对象编程的上下文中，这被称为*构造函数*，在类中创建的对象被称为其*实例*。↩︎

90. 此外，可以证明，如果 ![$$\boldsymbol{A}$$](img/524968_1_En_7_Chapter_TeX_IEq38.png) 保持范数不变，则 ![$$\boldsymbol{A}$$](img/524968_1_En_7_Chapter_TeX_IEq39.png) 是一个酉矩阵，这使用了第 6.​1 节给出的极化恒等式。↩︎

91. 记住在 ![$$\mathbb {C}²$$](img/524968_1_En_7_Chapter_TeX_IEq74.png) 中计算内积时，要对第一个向量的分量取复共轭。↩︎

92. 这是使用酉矩阵进行对角化的一个例子。我们将在第 7.3 节更一般地讨论它。↩︎

93. 这个最小值的存在性并非平凡。这是从以下结果证明的：任何定义在 ![$$\mathbb {C}$$](img/524968_1_En_7_Chapter_TeX_IEq159.png) 的有界闭子集上的实值连续函数都能达到最小值。↩︎

94. 熟悉复变函数理论的读者可能立即得出矛盾。令 ![$$g(x) = 1/f\left( x\right) $$](img/524968_1_En_7_Chapter_TeX_IEq163.png)，则根据假设，有 ![$$\left| g\left( x\right) \right| \leqq 1/\left| f\left( a\right) \right| $$](img/524968_1_En_7_Chapter_TeX_IEq164.png)，因此 ![$$g\left( x\right) $$](img/524968_1_En_7_Chapter_TeX_IEq165.png) 将是一个定义在整个复平面上的有界全纯函数。根据刘维尔定理，它必须是常数函数，因此 ![$$f\left( x\right) $$](img/524968_1_En_7_Chapter_TeX_IEq166.png) 也必须是常数，这导致矛盾。↩︎

95. 如果 ![$$n = m$$](img/524968_1_En_7_Chapter_TeX_IEq178.png)，则 ![$$c''_n = \cdots = c''_{m+1} = 0$$](img/524968_1_En_7_Chapter_TeX_IEq179.png) 且 ![$$h\left( x\right) = -x^m+1$$](img/524968_1_En_7_Chapter_TeX_IEq180.png)。↩︎

96. 二次方程的求根公式是众所周知的。也存在三次和四次方程的求根公式，但它们不那么常用。↩︎

97. 更准确地说，一般来说，一个根不能通过给定方程系数的有限次算术运算和根式（指数幂的逆运算）组合来表示。它的证明需要一个被称为*伽罗瓦理论*的深刻而优美的理论。↩︎

98. 重数将在本节后面解释。↩︎

99. 它实际上成为最大值，因为存在达到上确界的 ![$$\boldsymbol{x}$$](img/524968_1_En_7_Chapter_TeX_IEq465.png)。为了数值上找到这样的 ![$$\boldsymbol{x}$$](img/524968_1_En_7_Chapter_TeX_IEq466.png)，我们在二次方程 ![$$\left\| {\boldsymbol{x}}\right\| ²=1$$](img/524968_1_En_7_Chapter_TeX_IEq468.png) 的约束下，求解二次多项式 ![$$\left\| {\boldsymbol{Ax}}\right\| ²$$](img/524968_1_En_7_Chapter_TeX_IEq467.png) 的最大值问题。为了优雅地证明其存在性，我们使用了有限维赋范空间中的单位球是紧致的，以及紧致集上的任何实值连续函数都能达到最大值这两个事实。↩︎

100. 这个范围可以替换为单位球 ![$$\left\| {x}\right\| \leqq 1$$](img/524968_1_En_7_Chapter_TeX_IEq471.png)。↩︎

101. 因此，矩阵的收敛性与第 6.​6 节讨论的向量的收敛性相同。↩︎

102. 完备性是度量空间的一个性质，其中空间中的每个柯西序列都收敛到空间内的一点。参见拓扑学教材。↩︎

103. 这个等式意味着两边作为线性映射是相等的，因为右边不是一个矩阵，而是一个线性映射。↩︎




104.  通常，`$\boldsymbol{A}^*\boldsymbol{A}$` 是一个半正定矩阵，但在几乎所有情况下，由于 `$\boldsymbol{A}$` 是随机生成的，它都是一个正定矩阵。正定矩阵的谱不包含原点。↩︎

105.  请注意，正矩阵与名称相似的正定矩阵完全不同。正性在矩阵的相似变换或酉等价变换下不是不变的。从这个意义上说，它是矩阵的一个特殊性质。正矩阵在应用中非常重要。↩︎

106.  在几乎所有情况下，这是一个正矩阵。↩︎

107.  这个论证基于所谓的 `$\varepsilon$`-`$\delta$` 极限定义。↩︎

108.  函数 `$\boldsymbol{x}$` 被视为一个列向量。↩︎

109.  还有一种称为 *龙格-库塔法* 的方法，它给出的解比欧拉法具有更好的近似精度。请参阅参考文献中的数值分析教科书 [15]。↩︎

110.  从起始节点到结束节点的连续边。↩︎

111.  返回起始节点的路径。↩︎

112.  数 `$f(p,q) = pq-p-q = (p-1)(q-1)-1$` 称为 *X* 的 *弗罗贝尼乌斯数*。实际上，*f*(*p*, *q*) 是 *X* 中不包含的最大数。↩︎

113.  一种使用骰子的日本传统棋盘游戏，类似于西洋双陆棋。↩︎

114.  由 `$A\triangle B {\mathop {=}\limits ^\textrm{def}}(A\setminus B)\cup (B\setminus A) = (A\cup B)\setminus (A\cap B)$` 定义的 *对称差*。↩︎

115.  这个名字源于通过逐渐降低液态或气态物质的温度以形成有序晶体状态的方法。为了以概率 1 脱离局部最小值（最大值）并达到全局最小值（最大值），需要对温度参数 `$\beta$` 进行适当控制。另一方面，*量子退火* 的思想最近也被提出，它利用量子计算机，在叠加态的同时利用量子涨落进行退火。↩︎

116.  这称为朗道记号。确切地说，对于函数 *f* 和 *g*，当 `$t \rightarrow 0$` 时，`$f\left( t\right) = O\bigl (g\left( t\right) \bigr )$` 意味着存在一个常数 `$C > 0$`，使得对于所有足够小的 *t*，`$\bigl |f\left( t\right) \bigr | \leqq C\bigl |g\left( t\right) \bigr |$` 成立。↩︎

117.  如果 `$\boldsymbol{G}$` 是不可约的，那么如下所示，`$e^{t\boldsymbol{G}}$` 是一个不可约的状态转移矩阵。↩︎

118.  通过将子空间 *W* 用 `${\boldsymbol{x}} \in V$` 平移得到的线性空间 *V* 的子集 `${\boldsymbol{x}} + W = \{{\boldsymbol{x}} + {\boldsymbol{w}}|{\boldsymbol{w}} \in W\}$` 称为 *仿射空间*。↩︎

119.  对于大的 *n*，单项式 `$x^n$` 在 `$-1<x<1$` 上接近于 0。另一方面，切比雪夫多项式和勒让德多项式像三角函数一样，在 `$-1$` 和 1 之间适度振动。↩︎

120.  我们也可以利用勒让德多项式的正交性，通过傅里叶展开来计算它，就像我们在第 6 章中使用傅里叶级数或三角级数处理低通滤波器那样。因为本程序中没有使用正交性，所以如果我们使用其他正交多项式（如具有不同内积的切比雪夫多项式），我们可以得到相同的结果。如果我们使用单项式系统 `$\left\{ 1,x,x²,\dots ,x^n,\dots \right\}$`，正如我们在 `Program lstsqr2.py` 中提到的，随着 *n* 的增加，计算误差可能会变大。↩︎

121.  关于条件数，请参阅参考文献中的 [15] 或 [30]。↩︎

122.  请注意，向量的张量积运算也称为 *外积*。↩︎

123.  对于向量的张量积，我们将名称参数设置为 `axes=0`。↩︎

124.  这些是物理学家发明的，用于表示内积和沙腾积。↩︎

125.  这个内积本质上与第 6.​5 节中讨论的与权重 *p* 相关的函数内积相同。↩︎

126.  计算机生成的随机数也被视为某个随机变量 *X* 的值，并且样本空间 `$\Omega$` 非常大，大到与计算机内存所有可能状态的数量一样大。我们无法知道哪个 `$\omega \in \Omega$` 发生，我们也不需要知道随机数是如何定义的。我们所知道的只是随机数的实现值 `$X\left( \omega \right)$` 以及 *X* 具有什么概率性质。↩︎

127.  还有一种使不同分量的随机变量独立的思想，称为 *独立成分分析*。它需要不同的数学技术。↩︎

128.  如果我们想从从某个总体中抽取的样本数据中估计总体的方差或协方差，我们除以 `$n-1$` 而不是 *n* 以获得无偏估计量。然而，由于我们只关心协方差矩阵的特征值排列（特征向量的方向和大小），我们不需要关心除以哪一个。↩︎

129.  我们需要讨论随机变量独立性的定义，但这里我们只关注内积、正交性和均方根范数。↩︎

130.  IDLE 一直是 Python IDE 的标准，但最近出现了其他更复杂的 IDE，IDLE 正逐渐被取代。在本书中，我们介绍了一些不同的 Python 环境，但我们找不到一个共同的新 IDE 来推荐。虽然它们的性能比 IDLE 更高，但我们需要逐一解释其功能，这对初学者来说可能门槛很高。从 python.org 安装的 Python 附带 IDLE，它仍然有其优点。↩︎





131. `x=x+a` 可以简写为 `x+=a`，这被称为增强赋值语句。还有其他增强赋值运算符，如 `*=`、`-=` 和 `/=`。↩︎

132. 在 macOS 系统中，请激活终端窗口，并从屏幕顶部显示的菜单栏中进行选择。↩︎

133. 在 macOS 系统中，请激活编辑窗口，并从屏幕顶部显示的菜单栏中进行选择。↩︎

134. Python 的类和对象将在第 1.​6 节中讨论。↩︎

