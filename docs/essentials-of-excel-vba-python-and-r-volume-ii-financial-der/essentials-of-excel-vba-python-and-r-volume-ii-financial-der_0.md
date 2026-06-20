
![](img/978-3-031-14283-3_CoverFigure.jpg)

John Lee，美国新泽西州莫里斯普莱恩斯 PBBEF 研究中心
Jow-Ran Chang，台湾新竹国立清华大学
Lie-Jane Kao，台湾台北市德明财经科技大学财务金融学院
Cheng-Few Lee，美国新泽西州立罗格斯大学商学院，新泽西州北不伦瑞克

ISBN 978-3-031-14282-6
电子书 ISBN 978-3-031-14283-3
[`doi.org/10.1007/978-3-031-14283-3`](https://doi.org/10.1007/978-3-031-14283-3)

© 编者（如适用）和作者，根据与 Springer Nature Switzerland AG 的独家许可协议，2023 年

本作品受版权保护。所有权利均由出版商独家和完全授权，无论涉及材料的全部还是部分，特别是翻译、转载、插图重用、朗诵、广播、在微缩胶片或任何其他物理方式上复制，以及信息存储和检索、电子改编、计算机软件，或通过目前已知或未来开发的类似或不同方法进行传输的权利。

本出版物中使用的一般性描述名称、注册名称、商标、服务标志等，即使没有具体声明，也不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。

出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。无论是出版商还是作者或编辑，都不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的保证。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本 Springer 印记由注册公司 Springer Nature Switzerland AG 出版

注册公司地址为：Gewerbestrasse 11, 6330 Cham, Switzerland

# 前言

在本新版中，共有 49 章，分为两卷。第一卷题为“用于金融统计与投资组合分析的 Microsoft Excel VBA、Python 和 R”，包含 26 章。第二卷题为“用于金融衍生品、财务管理和机器学习的 Microsoft Excel VBA、Python 和 R”，包含 23 章。第一卷分为两部分。第一部分“金融统计”包含 21 章。第二部分“投资组合分析”包含 5 章。第二卷分为五部分。第一部分“Excel VBA”包含 3 章。第二部分“金融衍生品”包含 6 章。第三部分“Python 在金融衍生品和风险管理中的应用，以及机器学习”包含 6 章。第四部分“财务管理”包含 4 章，第五部分“R 程序在金融分析和衍生品中的应用”包含 3 章。

本卷第一部分讨论了 Microsoft Excel 程序的高级应用。第 2 章介绍了 Excel 编程，第 3 章介绍了 VBA 编程，第 4 章讨论了 Excel 和 Excel VBA 中使用的专业技术。第二部分有六章。第 5 章讨论了用于二项式期权定价模型的决策树方法，第 6 章讨论了使用 Microsoft Excel 方法估计替代期权定价模型，第 7 章讨论了如何使用 Excel 估计隐含方差，第 8 章讨论了希腊字母和投资组合保险，第 9 章讨论了投资组合分析和期权策略，第 10 章讨论了模拟及其应用。

第三部分有六章，描述了 Python、机器学习在金融分析和风险管理中的应用。这六章分别是：回归线性模型（第 11 章）、核线性模型（第 12 章）、神经网络与深度学习（第 13 章）、替代机器学习方法在信用卡违约预测中的应用（第 14 章）、深度神经网络在预测信用卡逾期中的应用（第 15 章），以及使用 Python 进行二项式/三项式树期权定价（第 16 章）。

第四部分展示了如何使用 Excel 进行财务管理。第 17 章展示了如何使用 Excel 进行财务比率分析，第 18 章展示了如何使用 Excel 进行货币时间价值分析，第 19 章展示了如何在确定性和不确定性下使用 Excel 进行资本预算，第 20 章展示了如何使用 Excel 进行财务规划和预测。最后，第五部分讨论了 R 程序在金融分析和衍生品中的应用。第 21 章讨论了对冲比率的理论和应用。在本章中，我们展示了如何使用 R 程序通过三种计量经济学方法来计算对冲比率。第 22 章讨论了联立方程在金融研究中的应用，使用 R 程序进行。最后，第 23 章讨论了如何使用 R 程序估计二项式期权定价模型和 Black-Scholes 期权定价模型。

在本卷中，第 14 章由 Huei-Wen Teng 和 Michael Lee 撰写。第 15 章由 Ting Sun 撰写，第 22 章由 Fu-Lai Lin 撰写。

本卷有两个可能的应用：
A. 作为金融衍生品和风险管理课程的补充教材。
B. 教导学生如何使用 Excel VBA、Python 和 R 来分析金融衍生品并进行风险管理。

总而言之，本书可用于学术课程，也可供金融行业的从业者使用。最后，我们感谢我们的助理 Xiaoyi Huang 和 Natalie Krawczyk 的大力帮助。

John Lee, Jow-Ran Chang, Lie-Jane Kao, Cheng-Few Lee
美国莫里斯普莱恩斯，台湾新竹，台湾台北市，美国北不伦瑞克
2021

© 作者，根据与 Springer Nature Switzerland AG 的独家许可协议，2023 年
J. Lee 等
Excel VBA、Python 和 R 精要
[`doi.org/10.1007/978-3-031-14283-3_1`](https://doi.org/10.1007/978-3-031-14283-3_1)

# 1. 引言

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) 美国新泽西州莫里斯普莱恩斯 PBBEF 研究中心
(2) 台湾新竹国立清华大学
(3) 台湾台北市德明财经科技大学财务金融学院
(4) 美国新泽西州立罗格斯大学商学院，新泽西州北不伦瑞克

John Lee（通讯作者）
电子邮件：johnleeexcelvba@gmail.com

Jow-Ran Chang
电子邮件：jrchang@mx.nthu.edu.tw

Lie-Jane Kao
电子邮件：ljkao@gs.takming.edu.tw

Cheng-Few Lee
电子邮件：cflee@business.rutgers.edu

## 1.1 引言



在本书第一卷中，我们已经展示了如何将 Excel VBA、Python 和 R 应用于金融统计分析和投资组合分析。在本卷中，我们将进一步演示如何利用这些工具进行金融衍生品、机器学习、风险管理、财务管理和金融分析。在第 1.2 节中，我们简要介绍了第一卷第 1 章的内容。在第 1.3 节中，我们将讨论本卷的结构。最后，在第 1.4 节中，我们将对本章进行总结。

## 1.2 第一卷第 1 章简述

本书第一卷包含 26 章。该卷的导论章节讨论了：(a) Microsoft Excel 365 的统计环境；(b) Python 编程语言；(c) R 编程语言；(d) 用于获取市场和金融数据的网络爬虫；(e) 案例研究以及 Google 研究和主动学习方法；(f) 本书结构。在阅读第二卷之前，需要先阅读 a、b、c、d 和 e 部分。A 部分包含 20 章，讨论了不同的统计方法及其在金融、经济学、会计和其他商业应用中的应用。在本部分中，使用了 Microsoft Excel VBA、Python 和 R 来研究金融统计。B 部分包含六章，讨论了如何使用 Microsoft Excel VBA 进行投资组合分析和投资组合管理。

## 1.3 本卷结构

本书第二卷包含 23 章。除导论章节外，第二卷分为五个部分。A 部分包含三章，讨论 Microsoft Excel VBA。B 部分包含六章，讨论如何将 Excel VBA 应用于金融衍生品。C 部分包含六章，讨论 Python 的应用、用于金融衍生品的机器学习以及风险管理。D 部分包含四章，讨论如何将 Excel VBA 用于财务管理。E 部分包含三章，讨论 R 程序在金融分析和衍生品中的应用。

### 1.3.1 Excel VBA

在本卷的 B 部分，有三章描述了如何将 Excel VBA 用于 Beta 分析。在本部分的第 2 章中，我们详细讨论了 Excel 编程的入门知识。我们介绍了如何使用 Excel 的许多功能，包括 Excel 的宏录制器；Visual Basic 编辑器；如何运行 Excel 宏；如何向工作簿添加宏代码；如何通过按钮应用 Excel 程序；子过程；以及消息框和编程帮助。

在第 3 章中，我们讨论了 VBA 编程入门。我们介绍了 Excel 的对象模型；自动列表成员；对象浏览器；变量；Option Explicit 语句；对象变量；函数；如何添加函数描述；指定函数类别；使用 IF 语句进行条件编程；For 循环；While 循环；数组；Option Base 1 语句；集合；以及循环。

在第 4 章中，我们讨论了 Excel 和 Excel VBA 中使用的专业技巧。我们介绍了如何查找表格的范围；Range 对象的 Offset 属性；Range 对象的 Resize 属性；Range 对象的 UsedRange 属性；Excel 中的特殊对话框；如何将列数据导入数组；如何将行数据导入数组；如何将数据从数组传输到范围；工作簿名称；动态范围；全局与局部工作簿名称；动态图表；以及如何搜索目录中的所有文件。

### 1.3.2 金融衍生品

在金融衍生品部分，包含六章，我们试图展示如何使用 Excel，通过决策树方法和 Black-Scholes 模型来评估期权定价模型。此外，我们还展示了如何基于 Black-Scholes 模型和 CEV 模型来估计隐含波动率。同时，也讨论了如何使用 Excel 进行模拟。

在本部分的第 5 章中，我们讨论了用于二叉树期权定价模型的决策树方法。我们介绍了看涨期权和看跌期权；期权定价：单期；看跌期权定价：单期；期权定价：两期；期权定价：四期；如何使用 Excel 创建二叉树期权看涨树；美式期权；替代树方法，包括二叉树和三叉树期权定价模型；以及如何从雅虎财经获取期权价格。总体而言，本章广泛展示了如何使用 Excel VBA 来估计二叉树和三叉树欧式期权定价模型。此外，还演示了如何将二叉树期权定价模型应用于美式期权。

在第 6 章中，我们讨论了使用 Microsoft Excel 方法估计替代期权定价模型。我们介绍了个股期权定价模型；股票指数期权定价模型；货币期权定价模型；期货期权；如何使用双变量正态分布方法计算美式看涨期权；Black 对支付一次股息的美式期权的近似方法；以及已知股息收益率时的美式看涨期权。

在第 7 章中，我们讨论了估计隐含波动率的替代方法。我们介绍了如何使用 Excel 通过 Black-Scholes 期权定价模型估计隐含波动率、波动率微笑，以及如何使用 Excel 通过 CEV 模型估计隐含波动率、WEBSERVICE Excel 函数、如何获取特定日期的股票价格、计算节假日列表，以及如何计算历史波动率。

在第 8 章中，我们讨论了希腊字母和投资组合保险。我们具体讨论了 Delta、Theta、Gamma、Vega、Rho、股票期权对执行价格的敏感性公式、Delta、Theta 和 Gamma 之间的关系，以及投资组合保险。

在第 9 章中，我们讨论了投资组合分析和期权策略。我们介绍了求解联立方程的三种替代方法，以及如何使用马科维茨模型进行投资组合选择。同时，也详细讨论了用于期权投资决策的替代期权策略。

在第 10 章中，我们讨论了替代模拟方法及其应用。我们介绍了蒙特卡洛模拟；对偶变量法；准蒙特卡洛模拟；及其应用。

### 1.3.3 Python 的应用、用于金融衍生品的机器学习以及风险管理

在本部分的第 11 章中，我们讨论了用于回归的线性模型。我们介绍了损失函数和最小二乘法；正则化最小二乘法——Ridge 和 Lasso 回归；用于分类的逻辑回归：判别模型；K 折交叉验证；基函数的类型；分类中的准确性度量；以及一个 Python 编程示例。

在第 12 章中，我们讨论了核线性模型。我们介绍了构建核函数、核回归——Nadaraya-Watson 模型、相关向量机和用于回归的高斯过程；支持向量机；以及 Python 编程。

在第 13 章中，我们讨论了神经网络和深度学习。我们介绍了前馈网络函数、网络训练、梯度下降优化、误差反向传播、神经网络中的正则化、早停法、切线传播、深度神经网络、循环神经网络、使用转换数据进行训练——卷积神经网络，以及 Python 编程。



在第 14 章中，我们讨论了五种用于信用卡违约预测的替代机器学习方法的应用。我们介绍了数据描述、机器学习以及研究计划。

第 15 章讨论了深度神经网络在预测信用卡逾期方面的应用。我们回顾了相关文献、人工神经网络的方法论，并分析了数据和实验结果。

第 16 章讨论了使用 Python 进行二叉树和三叉树期权定价。在本章中，我们首先使用 Excel 重现了第 6 章的内容。然后在附录 16.​1 中，我们给出了二叉树期权定价的 Python 编程代码，在附录 16.​2 中，我们展示了二叉树期权定价的 Python 编程代码。

### 1.3.4 财务管理

本部分的第 17 章讨论了财务比率及其应用。我们介绍了财务报表；如何使用 Excel 计算静态财务比率；如何使用 Excel 计算`DOL`、`DSL`和`DCL`；并详细讨论了财务比率在投资决策中的应用。

第 18 章讨论了货币时间价值分析。我们介绍了现值的基本概念；净现值规则的基础；复利和贴现过程；Excel 在计算货币时间价值中的应用；以及货币时间价值在投资决策中抵押贷款还款的应用。

第 19 章讨论了确定性和不确定性下的资本预算。更具体地说，我们讨论了资本预算流程；备选投资项目的现金流评估；`NPV`和`IRR`方法；使用 Excel 进行资本配给决策；使用 Excel 进行统计分布方法；使用 Excel 进行投资决策的决策树方法；以及使用 Excel 进行模拟方法。

第 20 章讨论了财务规划和预测。我们介绍了财务规划和分析的流程；财务规划和分析的代数联立方程方法；以及使用 Excel 进行财务规划和预测的流程。

### 1.3.5 R 程序在金融分析和衍生品中的应用

最后，E 部分包含三章，展示了 R 编程如何用于金融分析和衍生品。在本部分的第 21 章中，我们讨论了套期保值比率的理论和应用。我们介绍了推导最优套期保值比率的替代理论；估计最优套期保值比率的替代方法；使用`OLS`、`GARCH`和`CECM`模型估计最优套期保值比率；以及套期保值期限、期货合约到期日、数据频率和套期保值有效性。

第 22 章中，我们首先讨论了投资、融资和股利决策的联立方程模型。然后我们展示了如何使用 R 程序，通过两阶段最小二乘法、三阶段最小二乘法和广义矩方法来估计投资、融资和股利决策的实证结果。

第 23 章中，我们回顾了之前在第 5 和 6 章讨论过的二叉树、三叉树和美式期权定价模型。然后我们展示了如何使用 R 程序来估计二叉树期权定价模型和 Black-Scholes 期权定价模型。

## 1.4 总结

在本卷中，我们展示了如何使用 Excel VBA 来评估二叉树、三叉树和美式期权模型。此外，我们还展示了如何估计 Black-Scholes 和 CEV 模型的隐含方差。期权策略和投资组合分析也进行了详细探讨。我们还展示了如何使用 Excel 执行不同的模拟模型。

在本卷中，我们还展示了如何使用 Python 进行回归分析和信用分析。此外，Python 在估计二叉树和三叉树期权定价模型中的应用也进行了详细讨论。

本卷还讨论了 R 语言在估计套期保值比率以及研究投资、融资和股利政策之间关系方面的应用。我们还展示了如何使用 R 语言来估计二叉树期权树。最后，在 E 部分，我们还展示了如何使用 R 语言来估计个股、股票指数和货币期权的期权定价。

# 第一部分 Excel VBA

© 作者，经 Springer Nature Switzerland AG 2023 独家许可 J. Lee 等著 《Excel VBA、Python 和 R 精要》 [`doi.org/10.1007/978-3-031-14283-3_2`](https://doi.org/10.1007/978-3-031-14283-3_2)

# 2. Excel 编程与 Excel 365 独有功能简介

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) Center for PBBEF Research, Morris Plains, NJ, USA
(2) National Tsing Hua University, Hsinchu, Taiwan
(3) College of Finance, Takming University of Science and Technology, Taipei City, Taiwan
(4) Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USA

John Lee (通讯作者) Email: johnleeexcelvba@gmail.com
Jow-Ran Chang Email: jrchang@mx.nthu.edu.tw
Lie-Jane Kao Email: ljkao@gs.takming.edu.tw
Cheng-Few Lee Email: cflee@business.rutgers.edu

## 2.1 引言

Excel 用户所做的许多工作都是重复且耗时的。幸运的是，Excel 为用户提供了一种强大而专业的编程语言和一个强大而专业的编程环境来自动化他们的工作。本书将阐述使用 Excel 的编程语言（称为 Visual Basic for Applications，或更常见的名称 VBA）可以完成的一些任务。

> 我们还将探讨一些仅在 Excel 365 中可用的功能。

本章将分为以下几个部分。在 2.2 节中，我们将讨论 Excel 的宏录制器；在 2.3 节中，我们将讨论 Excel 的 Visual Basic 编辑器。在 2.4 节中，我们将了解如何运行 Excel 宏。2.5 节讨论了如何向工作簿添加宏代码。2.6 节讨论了宏按钮，2.7 节讨论了子过程。在 2.8 节中，我们将了解消息框和编程帮助。在 2.9 节中，我们将讨论 Excel 365 的独有功能。最后，在 2.10 节中，我们将对本章进行总结。

## 2.2 Excel 的宏录制器



# Excel VBA 编程入门

## 1. 使用宏录制器

无论是 Excel VBA 新手还是经验丰富的程序员，都会问同一个问题：“如何用 Excel VBA 编程？”新手问这个问题是因为缺乏经验。而经验丰富的程序员之所以也会问，是因为 Excel 功能极其庞大，几乎不可能有人记住所有功能的编程方法。有趣的是，两者的答案是相同的：使用 Excel 的宏录制器。宏录制器会记录用户的任何操作，并将其转换为 Excel VBA 代码。生成的 VBA 代码对新手和资深程序员都很有价值，因为他们都可以通过研究这些代码来学习。

假设我们需要对选中的单元格执行以下操作：

1.  将选中单元格中的文字加粗。
2.  将选中单元格中的文字设为斜体。
3.  为选中单元格中的文字添加下划线。
4.  将选中单元格中的文字居中。

如何用 Excel VBA 代码实现上述列表？无论新手还是资深程序员，都应该使用 Excel 的宏录制器手动录制实现这些效果所需的操作。过程如下。

首先，在工作表“Sheet1”中输入如下文字。![](img/505482_2_En_2_Figa_HTML.png)接下来，在开始使用宏录制器生成 VBA 代码之前，先选中这些文字。要选中列表，首先选中单词“John”，然后按住键盘上的 *Shift* 键，同时按三次键盘上的 ↓ 键。结果如下所示。![](img/505482_2_En_2_Figb_HTML.png)现在，我们打开 Excel 的宏录制器。为此，我们选择“开发工具” → “录制宏”。步骤如下所示。![](img/505482_2_En_2_Figc_HTML.png)选择 *录制宏* 菜单项将弹出如下所示的 *录制宏* 对话框。![](img/505482_2_En_2_Figd_HTML.png)

接下来，在 *宏名* 选项中输入“FormatWords”以指定宏的名称。完成后，按 *确定* 按钮。

首先，通过按键盘上的 *Ctrl* + *B* 组合键或按 *开始* 选项卡下的 *B* 按钮来加粗文字。此操作的结果如下所示。![](img/505482_2_En_2_Fige_HTML.png)接下来，通过按键盘上的 *Ctrl* + *I* 组合键或按 *开始* 选项卡下的 *I* 按钮将文字设为斜体。此操作的结果如下所示。![](img/505482_2_En_2_Figf_HTML.png)接下来，通过按键盘上的 *Ctrl* + *U* 组合键或按 *开始* 选项卡下的 *U* 按钮为文字添加下划线。此操作的结果如下所示。![](img/505482_2_En_2_Figg_HTML.png)接下来，通过按 *开始* 选项卡下的 *居中* 按钮将文字居中。此操作的结果如下所示。![](img/505482_2_En_2_Figh_HTML.png)下一步是通过点击 *开发工具* 选项卡下的 *停止录制* 按钮来停止 Excel 的宏录制器。此操作的结果如下所示。![](img/505482_2_En_2_Figi_HTML.png)让我们通过按键盘上的 *Alt* + *F8* 组合键或点击 *开发工具* 选项卡上的 *宏* 按钮来查看 Excel 创建的 VBA 代码。![](img/505482_2_En_2_Figj_HTML.png)点击 *宏* 按钮将弹出如下所示的 *宏* 对话框。![](img/505482_2_En_2_Figk_HTML.png)*宏* 对话框显示了工作簿中所有可用的宏。它显示了一个宏，即我们创建的宏。现在让我们查看创建的“FormatWords”宏。要查看此宏，请选中宏名，然后按 *宏* 对话框上的 *编辑* 按钮。按下 *编辑* 按钮将打开 *Microsoft Visual Basic 编辑器* (VBE)。下图显示了由 Excel 宏录制器创建的 VBA 代码。![](img/505482_2_En_2_Figl_HTML.png)

## 2. Excel 的 Visual Basic 编辑器

*Visual Basic 编辑器* (VBE) 是 Excel 的编程环境。这个编程环境与 Visual Basic 的编程环境非常相似。Visual Basic 是专业程序员使用的语言。VBE 环境的左上角是 *项目窗口*。项目窗口显示了 Excel 中所有打开的工作簿和加载项。在 VBE 环境中，工作簿和加载项被称为 *项目*。

*模块* 组件是我们的“FormatWords”宏所在的位置。

VBE 环境在一个与 Excel 不同的窗口中呈现给用户。要从 VBE 窗口切换到 Excel 窗口，请按键盘上的 *Alt* 键和 *F11* 键。按 *Alt* + *F11* 键也会将用户从 Excel 窗口导航到 VBE 窗口。

需要注意的是，Excel 生成的 VBA 代码质量不高。但即使如此，它对经验丰富的 VBA 程序员仍然很有价值。如上所述，我们应该认识到 Excel 是一个功能丰富的应用程序。即使是专家级的 VBA 程序员也几乎不可能记住如何用 VBA 编程实现每个功能。上面录制的宏对于那些从未或已经忘记如何编程实现 Excel 的“加粗”、“斜体”、“下划线”或“居中”功能的经验丰富的程序员来说非常有价值。这就是 Excel 宏录制器发挥作用的地方。最终结果有助于指导经验丰富的 VBA 程序员如何用 VBA 编程实现 Excel 功能。经验丰富的 VBA 程序员编写宏“FormatWords”的方式如下所示。我们将其命名为“FormatWords2”以区别于录制的宏。![](img/505482_2_En_2_Figm_HTML.png)

注意“FormatWords2”比“FormatWords”高效得多。

## 3. 运行 Excel 宏

上一节录制了宏“FormatWords”。本节将展示如何运行该宏。在此之前，我们需要设置工作表“Sheet2”。“Sheet2”的格式如下所示。![](img/505482_2_En_2_Fign_HTML.png)我们将使用“FormatWords”宏来格式化工作表“Sheet2”中的姓名。为此，我们需要选中如上所示的姓名，然后选择“开发工具” → “宏”或按 *Alt* + *F8* 组合键。![](img/505482_2_En_2_Figo_HTML.png)选择 *宏* 菜单项将显示如下所示的 *宏* 对话框。![](img/505482_2_En_2_Figp_HTML.png)*宏* 对话框显示了所有可用的宏。目前，它只显示我们创建的宏。要运行我们创建的宏，请选中该宏，然后按如上所示的“运行”按钮。下图显示了按下 *运行* 按钮后的最终结果。![](img/505482_2_En_2_Figq_HTML.png)

## 4. 向工作簿添加宏代码



现在，让我们在上面展示的工作簿中添加另一个名为 `FormatWords2` 的宏。我们需要做的第一件事是通过按键组合 `Alt` + `F11` 进入 VBE 编辑器。我们将把这个宏放在另一个模块中。点击菜单 `Insert` 中的菜单项 `Module`。

![](img/505482_2_En_2_Figr_HTML.png)

在 `Module2` 中，输入宏 `FormatWords2`。上图显示了 VBE 中的两个模块以及宏 `FormatWords2`。下图也表明 `Module2` 是项目中的活动组件。

![](img/505482_2_En_2_Figs_HTML.png)

当 VBA 程序变得更大时，将模块命名为更有意义的名称可能是有意义的。在 VBE 窗口的左下角，有一个 `Module2` 的属性窗口。在属性窗口（左下角）中显示的是 `Module2` 的名称属性。让我们将其名称更改为 `Format`。下图显示了最终结果。注意在项目窗口中，它现在显示了一个 `Format` 模块。

![](img/505482_2_En_2_Figt_HTML.png)

现在让我们回过头来看看 `Macro` 对话框。下图显示了在 VBE 编辑器中输入宏 `FormatWords2` 后的 `Macro` 对话框。

![](img/505482_2_En_2_Figu_HTML.png)

`Macro` 对话框现在显示了已创建的两个宏。

## 2.6 宏按钮

在上面的章节中，我们使用菜单项来运行宏。在本节中，我们将使用 `宏` 按钮来执行特定的宏。当特定宏被频繁使用时，会使用 `宏` 按钮。在我们说明 `宏` 按钮之前，让我们设置工作表 `Sheet3`，如下所示。

![](img/505482_2_En_2_Figv_HTML.png)

要创建宏按钮，请转到 `Developer` 选项卡，然后在 `Insert` 菜单项中点击 `Form Controls` 按钮，如下所示。

![](img/505482_2_En_2_Figw_HTML.png)

之后，点击我们希望按钮所在的单元格，`Assign Macro` 对话框将会显示。

![](img/505482_2_En_2_Figx_HTML.png)

`Assign Macro` 对话框显示了所有可分配给按钮的可用宏。选择如上所示的宏 `FormatWord2`，然后点击 `OK` 按钮。点击 `OK` 按钮将把宏 `FormatWord2` 分配给按钮。最终结果如下所示。

![](img/505482_2_En_2_Figy_HTML.png)

接下来，选择单元格 A1，将鼠标光标移动到按钮 `Button 1` 上，然后点击鼠标左键。此操作将格式化单元格 A1。最终结果如下所示。

![](img/505482_2_En_2_Figz_HTML.png)

按钮的名称 `Button 1` 可能不是一个好名字。要更改名称，请将鼠标指针移动到按钮上。执行此操作后，点击鼠标右键以显示按钮的快捷菜单。从快捷菜单中选择 `Edit Text`。将名称更改为 `Format`。最终结果如下所示。

![](img/505482_2_En_2_Figaa_HTML.png)

## 2.7 子过程

在前面的章节中，我们处理了 Excel VBA 代码的两个逻辑组。一组称为 `FormatWords`，另一组 VBA 代码称为 `FormatWords2`。在这两组中，单词 `sub` 用于表示 VBA 代码组的开始，而单词 `end sub` 用于表示 VBA 代码组的结束。`sub` 和 `end sub` 都称为 `关键字`。关键字是 VBA 编程语言的一部分。从基本意义上说，程序是 VBA 代码组的累积。

我们在前面的章节中看到，模块中的子过程都列在 `宏` 对话框中。模块不是子过程的唯一位置。子过程都可以放在类模块和窗体中。这些子过程不会显示在 `宏` 对话框中。

## 2.8 消息框和编程帮助

在 Excel 编程中，通常需要与用户进行通信。一个简单但非常流行的用于与用户通信的 VBA 命令是 `msgbox` 命令。此命令用于向用户显示消息。下图显示了 VBA 中非常流行的 "Hello World" 子过程。

![](img/505482_2_En_2_Figab_HTML.png)

如上一节所述，无需转到 `Macro` 对话框来运行上面显示的 `Hello` 子过程。要运行此宏，请将光标放在过程内，然后按键盘上的 `F5` 键。按 `F5` 键将导致以下结果。

![](img/505482_2_En_2_Figac_HTML.png)

请注意，在上面的消息框中，消息框的标题是 "Microsoft Excel"。假设我们希望消息框的标题是 "Hello"。下图显示了实现此目的的 VBA 代码。

![](img/505482_2_En_2_Figad_HTML.png)

下图显示了运行上述代码的结果。请注意，消息框的标题是 "Hello"。

![](img/505482_2_En_2_Figae_HTML.png)

`msgbox` 命令可以做很多事情。但一个问题是如何记住如何编程所有功能。VBE 编辑器非常擅长处理这个特定问题。请注意，在上面的代码中，逗号分隔了设置 `msgbox` 命令的参数。这就引出了一个问题：VBA `msgbox` 有多少个参数？下图显示了 VBE 编辑器如何帮助程序员编程 `msgbox` 命令。

![](img/505482_2_En_2_Figaf_HTML.png)

我们看到，在输入第一个逗号后，VBE 编辑器显示了两件事。第一件事是一个水平列表，显示并命名了 `msgbox` 命令的所有参数。在该列表中，它加粗了正在更新的参数。VBE 编辑器显示的第二件事是一个垂直列表，列出了我们当前正在处理的参数的所有可能值。仅当参数具有一组预定义值时才显示列表。

如果上述两个功能不足以帮助如何编程 `msgbox` 命令，我们可以将光标放在 `msgbox` 命令上，如下所示，然后按键盘上的 `F1` 键。

![](img/505482_2_En_2_Figag_HTML.png)

`F1` 键启动网络浏览器并导航到 URL [`​docs.​microsoft.​com/​en-us/​office/​vba/​language/​reference/​user-interface-help/​msgbox-function`](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/msgbox-function)

![](img/505482_2_En_2_Figah_HTML.png)

## 2.9 仅限 Excel 365 的功能

### 2.9.1 动态数组

动态数组是仅在 Excel 365 中可用的强大新功能。动态数组将数组值返回到相邻单元格。URL [`​www.​ablebits.​com/​office-addins-blog/​2020/​07/​08/​excel-dynamic-arrays-functions-formulas/​`](https://www.ablebits.com/office-addins-blog/2020/07/08/excel-dynamic-arrays-functions-formulas/) 将动态数组定义为。

> 可调整大小的数组，可自动计算并根据在单个单元格中输入的公式将值返回到多个单元格。

我们将在一个显示标普 500 每个成分股表现的表格上演示动态数组。我们将首先演示如何检索标普 500 的每个成分股表现。

#### 2.9.1.1 标普 500 成分股的年初至今表现

我们将使用 `Power Query` 从 URL [`​www.​slickcharts.​com/​sp500/​performance`](https://www.slickcharts.com/sp500/performance) 检索标普 500 每个成分股的年初至今表现。




## 2.9.1.1 从网页获取

第一步是在*数据*选项卡中点击*从网页*按钮。
![](img/505482_2_En_2_Figai_HTML.png)

第二步是输入网址 [`​www.​slickcharts.​com/​sp500/​performance`](https://www.slickcharts.com/sp500/performance)，然后点击*确定*按钮。
![](img/505482_2_En_2_Figaj_HTML.png)

第三步是点击*表 0*，然后点击*转换数据*按钮。
![](img/505482_2_En_2_Figak_HTML.png)

第四步是右键点击*表 0*，然后点击*重命名*菜单项。
![](img/505482_2_En_2_Figal_HTML.png)

第四步是将查询*表 0*重命名为 `SP500YTD`。
![](img/505482_2_En_2_Figam_HTML.png)

第五步是点击*关闭并上载*，将标普 500 指数年初至今回报率加载到 Microsoft Excel 中。
![](img/505482_2_En_2_Figan_HTML.png)

*Power Query* 结果保存在一个 Excel 表格中，该表格与查询 `SP500YTD` 同名。当单元格位于 Excel 表格内时，*表设计*菜单会出现。
![](img/505482_2_En_2_Figao_HTML.png)

#### 2.9.1.2 SORT 函数

`SORT` 函数是 Excel 365 的一个新函数，用于处理和排序动态数组。

以下动态数组返回 `SP500YTD` 表中的“公司”列。
![](img/505482_2_En_2_Figap_HTML.png)

G 列中的轮廓表示单元格 `G2` 中的公式。动态数组将数组值返回到相邻单元格——单元格 `G2` 中的公式将其下方的单元格填充了值。

`G2` 下方的单元格包含与 `G2` 相同的公式，但该公式在编辑栏中显示为灰色。
![](img/505482_2_En_2_Figaq_HTML.png)

以下是使用 `SORT` 函数对“公司”名称进行排序。
![](img/505482_2_En_2_Figar_HTML.png)

#### 2.9.1.3 FILTER 函数

`FILTER` 函数是 Excel 365 的一个新函数，用于处理和筛选动态数组。

以下 `FILTER` 函数显示所有以字母“G”开头的标普 500 公司。
![](img/505482_2_En_2_Figas_HTML.png)

### 2.9.2 富数据类型

*富数据类型*连接到 Microsoft Excel 之外的数据源。来自*富数据类型*的数据可以刷新。

*富数据类型*位于*数据*选项卡中。
![](img/505482_2_En_2_Figat_HTML.png)

Refinitiv，[`​www.​refinitiv.​com/​en`](https://www.refinitiv.com/en)，是*股票数据*和*货币*类型的数据源。

Wolfram，[`​www.​wolfram.​com/​`](https://www.wolfram.com/)，是超过 100 种数据类型的数据源。使用*自动*数据类型，让 Excel 检测应使用哪种数据类型。

网址 [`​www.​wolfram.​com/​microsoft-integration/​excel/​#datatype-list`](https://www.wolfram.com/microsoft-integration/excel/#datatype-list) 列出了 Wolfram 提供的可用数据类型。
![](img/505482_2_En_2_Figau_HTML.png)

#### 2.9.2.1 股票数据类型

##### 2.9.2.1.1 股票

以下步骤演示了如何检索股票属性。

第一步。选择股票代码，然后点击*股票*按钮。
![](img/505482_2_En_2_Figav_HTML.png)

第二步。点击*插入数据*图标以添加股票代码属性。
![](img/505482_2_En_2_Figaw_HTML.png)

第三步。从列表中选择感兴趣的属性。
![](img/505482_2_En_2_Figax_HTML.png)

下图显示了*股票*数据类型的一些可用属性。
![](img/505482_2_En_2_Figay_HTML.png)

##### 2.9.2.1.2 证券类型

以下是*股票*数据类型可用的*证券类型*。
![](img/505482_2_En_2_Figaz_HTML.png)

### 2.9.3 STOCKHISTORY 函数

*股票*数据类型仅返回证券的当前价格。使用 `STOCKHISTORY` 函数可以返回证券的一系列价格。历史数据作为动态数组返回。这由历史数据周围的蓝色边框表示。
![](img/505482_2_En_2_Figba_HTML.png)

要了解更多关于 `STOCKHISTORY` 函数的信息，请点击*插入函数*图标以获取*函数参数*对话框。
![](img/505482_2_En_2_Figbb_HTML.png)

默认情况下，`STOCKHISTORY` 函数显示的历史数据按日期升序排列。通常需要按日期降序显示。为此，请使用 `SORT` 函数按日期降序显示历史数据。
![](img/505482_2_En_2_Figbc_HTML.png)

## 2.10 总结

在本章中，我们讨论了 Excel 的宏阅读器和 Excel 的 Visual Basic 编辑器。我们了解了如何运行 Excel 宏，并讨论了如何向工作簿添加宏代码。我们讨论了宏按钮和子过程。我们还了解了消息框和编程帮助，最后我们讨论了仅在 Excel 365 中可用的功能。在本节中，我们讨论了动态数组、富数据类型和 `STOCKHISTORY` 函数。

© 作者，经 Springer Nature Switzerland AG 2023 独家许可 J. Lee 等《Excel VBA、Python 和 R 精要》[`doi.org/10.1007/978-3-031-14283-3_3`](https://doi.org/10.1007/978-3-031-14283-3_3)

# 3. VBA 编程简介

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )(1)Center for PBBEF Research, Morris Plains, NJ, USA(2)National Tsing Hua University, Hsinchu, Taiwan(3)College of Finance, Takming University of Science and Technology, Taipei City, Taiwan(4)Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USAJohn Lee (Corresponding author)Email: johnleeexcelvba@gmail.comJow-Ran ChangEmail: jrchang@mx.nthu.edu.twLie-Jane KaoEmail: ljkao@gs.takming.edu.twCheng-Few LeeEmail: cflee@business.rutgers.edu

## 3.1 简介

在上一章中，我们提到 VBA 是 Excel 的编程语言。事实证明，VBA 是所有 Microsoft Office 应用程序的编程语言。在本章中，我们将学习 VBA 以及特定的 Excel VBA 问题。




本章分为以下几个部分。第 3.2 节讨论 Excel 的对象模型，第 3.3 节讨论智能感知菜单，第 3.4 节讨论对象浏览器。在第 3.5 节，我们探讨变量；在第 3.6 节，我们讨论`option explicit`。第 3.7 节讨论对象变量，第 3.8 节讨论函数。在第 3.9 节，我们添加函数描述；在第 3.10 节，我们指定函数类别。第 3.11 节讨论使用 IF 语句进行条件编程，第 3.12 节讨论`for`循环。第 3.13 节讨论`while`循环，第 3.14 节讨论数组。在第 3.15 节，我们讨论`option base 1`；在第 3.16 节，我们讨论集合。最后，在第 3.17 节，我们对本章进行总结。

## 3.2 Excel 的对象模型

在 Excel VBA 程序中，有一项操作非常常见：为单元格或单元格区域设置值。例如，假设我们希望将工作表“Sheet1”中的单元格 A5 设置为值 100。下面是一个初学者编写 VBA 程序将单元格 A5 设置为 100 的常见方式。

![](img/505482_2_En_3_Figa_HTML.png)

上面的`range`命令用于引用工作表的特定单元格。因此，如果工作表“Sheet1”是活动工作表，那么工作表“Sheet1”的单元格 A5 将被填充为值 100。如下所示。

![](img/505482_2_En_3_Figb_HTML.png)

通常，重要的是工作表“Sheet1”中的单元格 A5 具有值 100，而不是工作簿中其他工作表的单元格 A5。但是，如果我们在工作表“Sheet2”处于活动状态时运行上述宏，那么工作表“Sheet2”中的单元格 A5 将被填充为值 100。为了解决这个问题，有经验的程序员会将上述 VBA 过程重写为如下所示。

![](img/505482_2_En_3_Figc_HTML.png)

请注意，过程“Example2”中的 VBA 代码行比过程“Example1”中的更长。要理解原因，我们需要了解 Excel 的对象模型。我们可以将 Excel 对象想象成一棵倒置的树。大量的 Excel VBA 编程本质上就是遍历这棵树。在 VBA 编程中，从树的一层移动到另一层是通过一个点号来表示的。过程“Example2”中的 VBA 代码通过三个层次遍历了 Excel 的对象模型。

在所有 Microsoft Office 产品中，Excel 拥有最详细的对象模型。当我们谈论对象模型时，我们谈论的是专业程序员会讨论的概念。当我们谈论对象模型时，有三个词是即使初学者也必须知道的。这三个词是`objects`（对象）、`properties`（属性）和`methods`（方法）。这些词可能需要占用章节甚至整本书来解释。一个非常粗略但有些有效的方式来理解这些词的含义，可以类比英语语法。我们可以粗略地将`objects`等同于名词。我们可以粗略地将`properties`等同于形容词。我们可以粗略地将`methods`等同于副词。在 Excel 中，对象的一些例子包括工作表、工作簿和图表。这些对象具有描述它们的属性，或者具有作用于它们的方法。

在 Excel 对象模型中，对象之间存在父子关系。最顶层的对象是 Excel 对象。一个常用的对象，也是 Excel 对象的子对象，是`workbook`（工作簿）对象。另一个常用的对象，也是`workbook`对象的子对象，是`worksheet`（工作表）。另一个常用的对象，也是`worksheet`对象的子对象，是`range`（区域）对象。如果我们查看 Excel 对象模型，我们将能够看到 Excel 对象、工作簿对象、工作表对象和区域对象之间的关系。

我们可以使用 VB 编辑器（VBE）中的帮助来查看 Excel 对象模型。为此，我们需要选择“帮助” → “Microsoft Visual Basic for Application 帮助”。

![](img/505482_2_En_3_Figd_HTML.png)

在 Excel 中，没有离线帮助。在线帮助位于[`​docs.​microsoft.​com/​en-us/​office/​client-developer/​excel/​excel-home`](https://docs.microsoft.com/en-us/office/client-developer/excel/excel-home)。

![](img/505482_2_En_3_Fige_HTML.png)

## 3.3 智能感知菜单

Excel VBA 程序员应该始终思考 Excel 的对象模型。由于 Excel 对象模型的重要性，VBE 提供了工具来帮助 VBA 程序员处理 Excel 的对象模型。第一个工具是 Visual Basic 编辑器的`Intellisense`（智能感知）菜单。此功能将为对象显示一个列表，该列表包含在当前插入点逻辑上完成语句所需的信息。例如，下面显示了将完成`Application`对象的列表。此列表包含`Application`对象的属性、方法和子对象。

![](img/505482_2_En_3_Figf_HTML.png)

`Intellisense`在帮助 VBA 程序员处理每个对象的方法、属性和子对象方面是一个极大的辅助。

## 3.4 对象浏览器

另一个帮助 VBA 程序员处理 Excel 对象模型的工具是`Object Browser`（对象浏览器）。要查看`Object Browser`，请选择“视图” → “对象浏览器”。如下所示。

![](img/505482_2_En_3_Figg_HTML.png)

`Object Browser`的默认显示如下所示。

![](img/505482_2_En_3_Figh_HTML.png)

下面展示了如何从`Object Browser`查看 Excel 对象模型。

![](img/505482_2_En_3_Figi_HTML.png)

下面展示了`Worksheet`对象的对象、属性和方法。

![](img/505482_2_En_3_Figj_HTML.png)

在上面的`Object Browser`中，左侧选择了对象`worksheet`，右侧显示了`worksheet`对象的所有属性、方法和子对象。



需要指出的是，Excel 对象模型并非 VBE 处理的唯一对象模型。这一点在上文已有所提及。*对象浏览器*的默认显示为“<所有库>”。这表明还有其他可用的对象模型。上文我们也看到了对象浏览器中的以下列表：

![](img/505482_2_En_3_Figk_HTML.png)

上述列表显示了 Visual Basic 编辑器使用的对象模型。在上图所示的所有对象模型中，VBA 对象模型是继 Excel 对象模型之后使用最广泛的。下图展示了*对象浏览器*中的 VBA 对象模型。

![](img/505482_2_En_3_Figl_HTML.png)

Excel VBA 程序员使用 VBA 对象模型的主要原因是它提供了许多有用的功能。专业程序员会说，对象模型的功能就是对象模型的属性。例如，对于上图所示的 *Left* 函数，我们可以说 *Left* 函数是 VBA 对象模型的一个属性。下图展示了使用 VBA 对象模型 *Left* 属性的示例。

![](img/505482_2_En_3_Figm_HTML.png)

下图展示了执行“Example4”宏的结果。

![](img/505482_2_En_3_Fign_HTML.png)

很多时候，Excel VBA 程序员会编写同时使用 Microsoft Excel 和 Microsoft Access 的宏。为此，我们需要设置 VBE，使其也能使用 Access 的对象模型。要实现这一点，我们首先需要在 VBE 中选择 `工具 → 引用`。如下图所示。

![](img/505482_2_En_3_Figo_HTML.png)

弹出的*引用*对话框如下图所示。

![](img/505482_2_En_3_Figp_HTML.png)

在上述*引用*对话框中，已选中 Excel 对象模型。对话框底部显示了包含 Excel 对象模型的文件位置。包含对象模型的文件称为*类型库*。

要在编程 Excel 的同时编程 Microsoft Access，我们需要找到 Microsoft Access 的类型库。下图展示了选中 Microsoft Access 对象模型的情况。

![](img/505482_2_En_3_Figq_HTML.png)

如果我们点击*确定*按钮并返回*引用*对话框，将会看到以下内容。

![](img/505482_2_En_3_Figr_HTML.png)

请注意，*引用*对话框现在在顶部显示了所有选定的对象库。我们现在应该能够在对象浏览器中看到 Microsoft Access 的对象模型。下图显示 Microsoft Access 的对象模型已包含在对象浏览器的列表中。

![](img/505482_2_En_3_Figs_HTML.png)

下图展示了对象浏览器中的 Microsoft Access 对象模型。

![](img/505482_2_En_3_Figt_HTML.png)

Excel 对象模型没有让 PC 发出蜂鸣声的方法。幸运的是，Access 对象确实有一个让 PC 发出蜂鸣声的方法。下图是一个让 PC 发出蜂鸣声的宏。*Access* 关键字表明我们正在使用 Access 对象模型。关键字 *Docmd* 是 *Access* 对象的子对象。关键字 *Beep* 是 *DoCmd* 对象的一个方法。

![](img/505482_2_En_3_Figu_HTML.png)

事实上，在 VBA 对象模型中，也有一个 *beep* 方法。下图展示了使用 VBA 对象模型让 PC 发出蜂鸣声的宏。

![](img/505482_2_En_3_Figv_HTML.png)

## 3.5 变量

在 VBA 中，编程*变量*用于在宏执行期间存储和操作数据。在处理数据时，通常只处理特定类型的数据会很有用。在 VBA 中，可以为特定变量定义特定类型。以下是 VBA 中可用不同类型的摘要。此列表来源于 URL [`​docs.​microsoft.​com/​en-us/​office/​vba/​language/​reference/​user-interface-help/​data-type-summary`](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/data-type-summary)。

![](img/505482_2_En_3_Figw_HTML.png)

下图展示了如何在 VBA 中定义和使用变量。

![](img/505482_2_En_3_Figx_HTML.png)

运行上述代码将得到以下结果。

![](img/505482_2_En_3_Figy_HTML.png)
![](img/505482_2_En_3_Figz_HTML.png)
![](img/505482_2_En_3_Figaa_HTML.png)

宏“Example7”中发生了许多事情：

1.  在此宏中，我们使用关键字 *Dim* 定义了一个用于保存*整数*数据类型的变量，一个用于保存*字符串*数据类型的变量，以及一个用于保存长整型数据类型的变量。
2.  在此宏中，我们使用关键字 *inputbox* 提示用户输入数据。
3.  我们使用单引号告诉 VBE 忽略其右侧的所有内容。程序员使用单引号对 VBA 代码进行注释。
4.  双引号用于包含字符串值。
5.  “&”用于连接两个字符串。
6.  字符“_”用于表示 VBA 命令行在下一行继续。
7.  我们计算接收到的数据，并将计算结果放入单元格区域 A1–A3。

我们现在将展示为什么对变量进行数据类型定义很重要。第一个输入框要求输入一个整数。输入的数字将加上数字四。假设我们意外地输入了一个单词。下图展示了当我们这样做时会发生什么。

![](img/505482_2_En_3_Figab_HTML.png)
![](img/505482_2_En_3_Figac_HTML.png)

上图显示 VBE 会抱怨变量“iNum”的数据类型错误。有 VBA 技术可以处理这种情况，这样用户就不必看到上述 VBA 错误消息。

从数据类型列表中，需要注意 *variant* 数据类型是一种可以是任何类型的数据类型。变量的类型在运行时（宏运行时）确定。宏“Example7”可以重写如下。

![](img/505482_2_En_3_Figad_HTML.png)

有经验的 VBA 程序员更喜欢宏“Example7”而不是宏“Example8”。

## 3.6 Option Explicit

在 VBA 编程中，实际上可以在未先定义的情况下使用变量，但良好的编程实践规定每个变量都应该被定义。Excel VBA 有两个关键字 *Option Explicit* 来指示每个变量都必须声明。下图展示了使用 *Option Explicit* 以及在尝试运行宏时未定义变量会发生什么。

![](img/505482_2_En_3_Figae_HTML.png)

请注意，使用 *Option Explicit* 关键字会导致以下结果：

1.  未定义的变量被高亮显示。
2.  显示一条指示变量未定义的消息。

当向项目中插入新模块时，默认情况下 *Option Explicit* 关键字不会插入到新模块中。这可能会导致问题，尤其是在较大的宏中。VBE 有一个功能，可以自动将 *Option Explicit* 关键字包含在新模块中。要实现这一点，请选择 `工具 → 选项`。如下图所示。

![](img/505482_2_En_3_Figaf_HTML.png)

这将弹出以下*选项*对话框。

![](img/505482_2_En_3_Figag_HTML.png)

在*选项*对话框的*编辑器*选项卡中，选择*要求变量声明*选项，以设置为每个新模块都包含 *Options Explicit* 关键字。需要注意的是，默认情况下*要求变量声明*选项未被选中。

## 3.7 对象变量



数据类型 `Object` 用于定义一个变量，使其“指向”Excel 对象模型中的对象。与数据类型 `Variant` 类似，`Object` 数据类型的具体对象数据类型是在运行时确定的。下面的宏会将工作表“Sheet2”中的单元格 `A5` 设置为值“VBA Programming”。此宏不依赖于哪个工作表处于活动状态。

![](img/505482_2_En_3_Figah_HTML.png)

下面通过将变量“ws”定义为 `Worksheet` 数据类型，将变量“rRange”定义为 `Range` 数据类型，重写了宏“Example9”。

![](img/505482_2_En_3_Figai_HTML.png)

有经验的 VBA 程序员更倾向于使用宏“Example10”而非宏“Example9”。

使用特定数据对象类型而非通用 `Object` 数据类型的一个原因是，自动列表成员功能对定义为 `Object` 数据类型的变量不起作用。自动列表成员功能对定义为特定数据类型的变量有效。如下所示。

![](img/505482_2_En_3_Figaj_HTML.png)

## 3.8 函数

VBA 中的函数与数学中的函数非常相似。例如，下面是一个将每个数字乘以 0.10 的函数。

![$$f\left(x\right)=x* .1$$](img/505482_2_En_3_Chapter_TeX_Equa.png)

因此，在上面的函数中，如果 `x` 是 1,000，那么 `f(x)` 就是 100。上述函数可用于一家提供 10% 利率的定期存款或 CD 的银行。因此，如果客户开设一个 1,000 美元的 CD，银行家可以使用上述函数计算利息。该函数表明利息为 100 美元。下面是一个创建上述数学函数的 VBA 函数。

![](img/505482_2_En_3_Figak_HTML.png)

在 Excel VBA 中创建的函数可以在包含该函数的工作簿中使用。为了演示这一点，请转到 `公式` 选项卡并单击 `插入函数`。

![](img/505482_2_En_3_Figal_HTML.png)

接下来，在 `插入函数` 对话框中，在 `类别` 下拉框中选择 `用户定义`。

![](img/505482_2_En_3_Figam_HTML.png)

请注意，函数 `TenPercentInterest` 列在 `插入函数` 对话框中。要使用我们创建的函数，请如上所示突出显示我们创建的函数，然后按 `确定` 按钮。按 `确定` 按钮将得到以下结果。

![](img/505482_2_En_3_Figan_HTML.png)

请注意，上面的对话框显示了函数的参数。上面的对话框显示，为参数 `x` 输入值 1000 将得到值 100。在 Excel 自带的函数中，此对话框将描述相关函数的功能。我们也可以为我们的 `TenPercentInterest` 函数执行此操作。

> 以下是在上面的对话框中按 `确定` 按钮后的结果。

![](img/505482_2_En_3_Figao_HTML.png)

## 3.9 添加函数描述

我们现在将展示如何使我们的 `TenPercentInterest` 函数在 `插入函数` 对话框中有一个描述。我们需要做的第一件事是选择“开发工具” → “宏”，如下所示。

![](img/505482_2_En_3_Figap_HTML.png)

生成的 `宏` 对话框如下所示。

![](img/505482_2_En_3_Figaq_HTML.png)

请注意，在上面的 `宏` 对话框中没有显示宏名称，并且唯一激活的按钮是 `取消` 按钮。原因是 `宏` 对话框仅显示子过程。我们没有在工作簿中包含任何子过程。要为函数编写描述，我们需要在 `宏` 对话框的 `宏名称:` 选项中输入我们的函数名称，如下所示。

![](img/505482_2_En_3_Figar_HTML.png)

接下来要做的是按 `宏` 对话框的 `选项` 按钮，以获取下面所示的 `宏选项` 对话框。

![](img/505482_2_En_3_Figas_HTML.png)

接下来要做的是在 `宏选项` 对话框的 `说明` 选项中输入函数的描述。输入完描述后，按 `确定` 按钮。

如果我们现在返回到 `插入函数` 对话框，我们现在应该看到我们为函数输入的描述。如下所示。

![](img/505482_2_En_3_Figat_HTML.png)

函数 `TenPercentInterest` 有一些限制。这些限制是：

1.  此函数仅适用于利率为 10% 的 CD。
2.  参数 `x` 的描述性不强。

函数 `CDInterest` 解决了这些问题。

![](img/505482_2_En_3_Figau_HTML.png)

## 3.10 指定函数类别

当您在 VBA 中创建自定义函数时，Excel 默认将该函数放在 `插入函数` 对话框的 `用户定义` 类别中。在本节中，我们将展示如何通过 VBA 设置，使函数 `CDInterest` 出现在 `插入函数` 对话框的“财务”类别中。

下面是将 `CDInterest` 函数归类到“财务”类别的 VBA 过程。

![](img/505482_2_En_3_Figav_HTML.png)

`Application` 对象的 `MacroOptions` 方法将函数 `CDInterest` 放入 `插入函数` 对话框的“财务”类别中。每次打开包含函数 `CDInterest` 的工作簿时，都必须执行 `MacroOptions` 方法。

此任务由过程 `Auto_Open` 完成，因为当工作簿打开时，VBA 将执行名为“Auto_Open”的过程。

下面显示了 `插入函数` 对话框中“财务”类别中的函数 `CDInterest`。

![](img/505482_2_En_3_Figaw_HTML.png)

下面是一个表格，显示了 `插入函数` 对话框中其他类别的类别编号。

| 类别编号 | 类别名称 |
| --- | --- |
| 0 | 全部 |
| 1 | 财务 |
| 2 | 日期和时间 |
| 3 | 数学和三角函数 |
| 4 | 统计 |
| 5 | 查找与引用 |
| 6 | 数据库 |
| 7 | 文本 |
| 8 | 逻辑 |
| 9 | 信息 |
| 14 | 用户定义 |
| 15 | 工程 |

## 3.11 使用 IF 语句进行条件编程

VBA `If` 语句用于进行条件编程。下面显示了过程“InterestAmount”。此过程将根据 CD 余额的金额分配利率，然后计算 CD 的利息。过程“InterestAmount”使用我们在上一节中创建的函数“CDInterest”来计算利息金额。

可以在 VBA 编程中使用大多数内置的工作表函数。过程“CDInterest”使用工作表函数 `Isnumber` 来检查输入的本金金额是否为数字。工作表函数属于 Excel 对象模型的 `WorksheetFunction` 对象。

我们可以说工作簿中的模块“module1”是一个程序。它是一个程序，因为“module1”有两个过程和一个函数。VBA 程序基本上是过程和函数的分组。

![](img/505482_2_En_3_Figax_HTML.png)

下面演示了过程“InterestAmount”。

![](img/505482_2_En_3_Figay_HTML.png)

![](img/505482_2_En_3_Figaz_HTML.png)

## 3.12 For 循环



到目前为止，我们编写的 VBA 代码都是从上到下顺序执行的。当 VBA 代码执行到底部时，它就会停止。现在，我们将探讨循环的概念，即 VBA 代码被执行多次的情况。我们将要研究的第一个循环代码是`For`循环。`For`循环用于可以确定循环应执行多少次的情况。为了演示`For`循环，我们将扩展上一节中的 CD 程序。我们将添加下面的过程来询问我们想要计算多少张 CD。

![](img/505482_2_En_3_Figba_HTML.png)

下面演示了`MultiplyLoopFor`过程。

![](img/505482_2_En_3_Figbb_HTML.png)
![](img/505482_2_En_3_Figbc_HTML.png)
![](img/505482_2_En_3_Figbd_HTML.png)
![](img/505482_2_En_3_Figbe_HTML.png)
![](img/505482_2_En_3_Figbf_HTML.png)

## 3.13 While 循环

很多时候，我们事先不知道需要多少次循环。在这种情况下，我们使用`While`循环。`While`循环在每次循环期间进行条件测试，以确定是否应继续循环。为了演示`While`循环，我们将重写上面的程序，使用`While`循环代替`For`循环。

![](img/505482_2_En_3_Figbg_HTML.png)

下面说明了`While`循环。

![](img/505482_2_En_3_Figbh_HTML.png)
![](img/505482_2_En_3_Figbi_HTML.png)
![](img/505482_2_En_3_Figbj_HTML.png)
![](img/505482_2_En_3_Figbk_HTML.png)
![](img/505482_2_En_3_Figbl_HTML.png)
![](img/505482_2_En_3_Figbm_HTML.png)

## 3.14 数组

大多数时候，当我们分析数据集时，数据集包含相同数据类型的数据。例如，我们可能有一个会计工资数据集、一个通用汽车股票价格数据集、一个应收账款数据集或一个定期存单数据集。如果我们处理一个包含 50 个数据项的工资数据集，我们可能会定义 50 个变量。我们可能会将这些变量定义为"Salary1"、"Salary2"、"Salary3"、... "Salary50"。另一种选择是定义一个工资`Array`。`Array`是一组或一个类似数据项的集合。我们将通过索引来引用特定的工资。以下是定义包含 50 个元素的工资数组变量的方法：

```
Dim Salary (1 to 50) As Double
```

以下显示了如何将 15,000 赋值给第 20 个工资项：

```
Salary(20) = 15000
```

假设我们需要每两周计算一次 30 名员工应扣缴的所得税。这种情况与我们计算定期存单利息的示例非常相似。当我们计算定期存单时，我们提示用户输入本金金额。这个过程非常耗时且非常繁琐。在商业世界中，利息信息通常已经存在于某个应用程序中。然后，该过程将是将信息提取到文件中进行处理。对于我们的工资示例，我们将工资数据提取到`csv`文件格式中。CSV 文件格式基本上是一个用逗号分隔的文本文件。读取 CSV 文件的一个常见应用程序是 Microsoft Windows 记事本。下面显示了我们感兴趣的要处理的"salary.csv"。

![](img/505482_2_En_3_Figbn_HTML.png)

关于`csv`文件需要注意的一点是，第一行通常是标题行。第一行是描述数据集列的行。在上面的工资文件中，我们可以说标题包含两个字段。一个字段是日期字段，另一个字段是工资字段。

![](img/505482_2_En_3_Figbo_HTML.png)

下面说明了`SalaryTax`过程。

![](img/505482_2_En_3_Figbp_HTML.png)

按下`Calculate Tax`按钮将生成以下工作簿。

![](img/505482_2_En_3_Figbq_HTML.png)

## 3.15 Option Base 1

当普通人想到列表时，他们通常从数字 1 开始。很多时候，程序员从数字 0 开始列表。在 VBA 编程中，数组索引的起始值是 0。要将其设置为数组索引从 1 开始，我们将使用语句`Option Base 1`。这在上一个过程的`SalaryTax`过程中已经完成。

## 3.16 集合

在 VBA 编程中，有很多编程涉及一组类似的项目。一组类似的项目称为`Collections`。示例包括工作簿、工作表、单元格、图表和名称的集合。有两种方法可以引用集合。第一种是通过索引。第二种是通过名称。例如，假设我们有以下包含三个工作表的工作簿。

![](img/505482_2_En_3_Figbr_HTML.png)
![](img/505482_2_En_3_Figbs_HTML.png)

下面演示了`PeterIndex`过程。

![](img/505482_2_En_3_Figbt_HTML.png)

下面是一个通过名称引用第二个工作表的过程。

![](img/505482_2_En_3_Figbu_HTML.png)

需要注意从集合中移除一个项目对 VBA 代码的影响。下面显示了没有工作表"John"的工作簿。

![](img/505482_2_En_3_Figbv_HTML.png)

下面是执行`PeterIndex`过程的结果。

![](img/505482_2_En_3_Figbw_HTML.png)

下面是执行`PeterName`过程的结果。

![](img/505482_2_En_3_Figbx_HTML.png)

以上演示了当集合有添加或删除时，通过名称引用集合中的项目更可取。

## 3.17 总结

在本章中，我们讨论了 Excel 的对象模型、Intellisense 菜单和对象浏览器。我们还研究了变量并讨论了 option explicit。我们讨论了对象变量和函数。我们讨论了添加函数描述，然后讨论了指定函数类别。我们讨论了使用 IF 语句、for 循环和 while 循环进行条件编程。我们还讨论了数组。我们讨论了 option base 1 和集合。

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2023 J. Lee et al. Essentials of Excel VBA, Python, and R [`doi.org/10.1007/978-3-031-14283-3_4`](https://doi.org/10.1007/978-3-031-14283-3_4)

# 4. Excel 和 VBA 中使用的专业技术

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) Center for PBBEF Research, Morris Plains, NJ, USA
(2) National Tsing Hua University, Hsinchu, Taiwan
(3) College of Finance, Takming University of Science and Technology, Taipei City, Taiwan
(4) Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USA

John Lee (Corresponding author)
Email: johnleeexcelvba@gmail.com

Jow-Ran Chang
Email: jrchang@mx.nthu.edu.tw

Lie-Jane Kao
Email: ljkao@gs.takming.edu.tw

Cheng-Few Lee
Email: cflee@business.rutgers.edu

## 4.1 引言

在本章中，我们将讨论在 Excel 和 Excel VBA 书籍中通常未讨论或未指出的、有用且实用的 Excel 和 Excel VBA 技术。



本章分为以下几个部分。在第 4.2 节中，我们将使用 `CurrentRegion` 属性来查找表格的范围；在第 4.3 节中，我们将讨论区域对象的 `offset` 属性。在第 4.4 节中，我们将讨论调整区域对象的属性；在第 4.5 节中，我们将讨论区域对象的 `UsedRange` 属性。在第 4.6 节中，我们将查看 Excel 中的一个特殊对话框。在第 4.7 节中，我们将列数据导入数组；在第 4.8 节中，我们将行数据导入数组。在第 4.9 节中，我们将数据从数组传输到区域。在第 4.10 节中，我们将讨论工作簿名称；在第 4.11 节中，我们将查看动态区域名称。第 4.12 节将探讨全局与局部工作簿名称。在第 4.13 节中，我们将列出目录中的所有文件。最后，在第 4.14 节中，我们将对本章进行总结。

## 4.2 查找表格的范围：CurrentRegion 属性

很多时候，我们感兴趣的是查找表格的范围或地址。一种方法是使用区域对象的 `CurrentRegion` 属性。一个需要这样做的常见情况是当我们导入数据文件时。通常，Excel 会将数据放在第一个工作表的左上角。

![](img/505482_2_En_4_Figa_HTML.png)

```vba
'/*********************************************************************************
'/Purpose: To find the data range of an imported file
'*******************************************************************************/
Sub FindCurrentRegion()
    Dim rCD As Range
    Dim wbCD As Workbook
    On Error Resume Next
    'Open CD file. It is assumed in same location as this workbook
    Set wbCD = Workbooks.Open(ThisWorkbook.Path & "\" & "CD.csv")
    If wbCD Is Nothing Then
        MsgBox "Could not find the file CD.csv in the path " _
            & ThisWorkbook.Path, vbCritical
        End
    End If
    'Figure out salary range
    'CurrentRegion Method will find row and columns that are completely
    'surronded by blank cells
    Set rCD = ActiveSheet.Cells(1).CurrentRegion
    rCD.Select
    MsgBox "The address of the data is " & rCD.Address
    wbCD.Close False
End Sub
```

上述过程将打开 "CD.csv" 文件，然后使用区域对象的 `CurrentRegion` 属性选择数据范围，并显示数据范围的地址。下面演示了 `FindCurrentRegion` 过程。

![](img/505482_2_En_4_Figb_HTML.png)

请注意，当前区域包含标题行或第 1 行。很多时候，当导入数据时，我们希望排除标题行。为了解决这个问题，我们将在下一节中查看区域对象的 `offset` 属性。

## 4.3 区域对象的 Offset 属性

`offset` 属性是大多数书籍中通常一笔带过的属性和方法之一。`offset` 属性有两个参数。第一个参数用于行偏移。第二个参数用于列偏移。下面是一个说明 `offset` 属性的过程。

```vba
'/*********************************************************************************
'/Purpose: To find the data range of an imported file
'*******************************************************************************/
Sub CurrentRegionOffset()
    Dim rCD As Range
    Dim wbCD As Workbook
    On Error Resume Next
    'Open CD file. It is assumed in same location as this workbook
    Set wbCD = Workbooks.Open(ThisWorkbook.Path & "\" & "CD.csv")
    If wbCD Is Nothing Then
        MsgBox "Could not find the file CD.csv in the path " _
            & ThisWorkbook.Path, vbCritical
        End
    End If
    'Figure out salary range
    'CurrentRegion Method will find row and columns that are completely
    'surronded by blank cells
    Set rCD = ActiveSheet.Cells(1).CurrentRegion
    'Offset the current region by one row.
    'The offset property has row offset argument and column offset argument
    Set rCD = rCD.Offset(rowoffset:=1, columnoffset:=0)
    rCD.Select
    MsgBox "The address of the data is " & rCD.Address
    wbCD.Close False
End Sub
```

![](img/505482_2_En_4_Figc_HTML.png)

请注意，当我们使用 `offset` 属性时，我们将整个当前区域向下移动了一行。如上所示，将当前区域偏移一行会导致包含空白的第 16 行。为了解决这个问题，我们将使用区域对象的 `resize` 属性。`resize` 属性将在下一节中讨论。

## 4.4 区域对象的 Resize 属性

与 `offset` 属性类似，`resize` 属性也是大多数书籍中通常一笔带过的属性和方法之一。

`resize` 属性有两个参数。第一个参数用于将行调整为特定大小。第二个参数用于将列调整为特定大小。下面是一个说明 `resize` 属性的过程。

```vba
'/*********************************************************************************
'/Purpose: To find the data range of an imported file
'*******************************************************************************/
Sub CurrentRegionOffsetResize()
    Dim rCD As Range
    Dim wbCD As Workbook
    On Error Resume Next
    'Open CD file. It is assumed in same location as this workbook
    Set wbCD = Workbooks.Open(ThisWorkbook.Path & "\" & "CD.csv")
    If wbCD Is Nothing Then
        MsgBox "Could not find the file CD.csv in the path " _
            & ThisWorkbook.Path, vbCritical
        End
    End If
    'Figure out salary range
    'CurrentRegion Method will find row and columns that are completely
    'surronded by blank cells
    Set rCD = ActiveSheet.Cells(1).CurrentRegion
    'Offset the current region by one row.
    'The offset property has row offset argument and column offset argument
    Set rCD = rCD.Offset(rowoffset:=1, columnoffset:=0)
    'resize the range by the amount previous rows -1
    'resize the columns to same number columns as previously
    Set rCD = rCD.Resize(rowsize:=rCD.Rows.Count—1, columnsize:=rCD.Columns.Count)
    rCD.Select
    MsgBox "The address of the data is " & rCD.Address
    wbCD.Close False
End Sub
```

![](img/505482_2_En_4_Figd_HTML.png)

请注意，表格的当前区域现在只包含数据行。它不包含标题行和空白行。

## 4.5 区域对象的 UsedRange 属性

另一个需要了解的有用属性是区域对象的 `UsedRange` 属性。VBA 帮助文件将 usedrange 定义为特定工作表的已使用区域。下面演示了 `usedrange` 和 `currentregion` 之间的区别。为了演示这两个概念，让我们首先选择单元格 E11，如下所示。

![](img/505482_2_En_4_Fige_HTML.png)

下面显示了按下 *Select UsedRange* 按钮后发生的情况。

![](img/505482_2_En_4_Figf_HTML.png)

下面显示了按下 *Select CurrentRegion* 按钮后发生的情况。

![](img/505482_2_En_4_Figg_HTML.png)

要理解 `usedrange` 和 `currntregion` 之间的区别，了解帮助文件如何定义 `currentregion` 非常重要。VBA 帮助文件将 `currentregion` 定义为“由任意组合的空白行和空白列界定的区域。”

以下是查找已使用区域和当前区域范围的过程。

```vba
Sub FindUsedRange()
    ActiveCell.Parent.UsedRange.Select
End Sub

Sub FindCurrentRegion()
    ActiveCell.CurrentRegion.Select
End Sub
```

## 4.6 Excel 的“定位条件”对话框



正如我们目前所看到的，在 Excel 工作表中导航非常重要。一个帮助在 Excel 工作表中导航的工具是*定位条件*对话框。要打开*定位条件*对话框，我们首先需要选择“开始” ➔ “查找和选择” ➔ “定位”，如下所示，或者按键盘上的*F5*键。

![](img/505482_2_En_4_Figh_HTML.png)

执行此操作将显示如下所示的*定位*对话框。

![](img/505482_2_En_4_Figi_HTML.png)

接下来，按上图所示的*条件*按钮，以获得如下所示的*定位条件*按钮。

![](img/505482_2_En_4_Figj_HTML.png)

下图说明了*定位条件*对话框。假设我们有兴趣在下面所示的选定范围内查找空白单元格。

![](img/505482_2_En_4_Figk_HTML.png)

要查找空白单元格，我们需要转到*定位条件*对话框，然后选择*空值*选项，如下所示。

![](img/505482_2_En_4_Figl_HTML.png)

以下是在*定位条件*对话框上按*确定*按钮后的结果。

![](img/505482_2_En_4_Figm_HTML.png)

## 4.7 将列数据导入数组

很多时候，我们有兴趣将数据导入数组。这样做的主要原因是速度。当数据集很大时，在数组中操作数据与在工作表中操作数组之间存在显著差异。将数据放入数组的一种方法是遍历每个单元格，并将每个数据元素单独放入数组中。将数据放入数组的另一种方法如下所示。

![](img/505482_2_En_4_Fign_HTML.png)

```vba
Sub IntoArrayColumnNoTransPose()
    Dim vNum As Variant
    vNum = Worksheets("Column").Range("a1").CurrentRegion
End Sub
```

请注意，在上述过程中，只需一行 VBA 代码即可将数据从工作表带入数组。需要注意的是，要使上述技术正常工作，数组变量`vNum`必须定义为变体类型。

为了说明上述技术有效，我们将需要使用 Excel 提供的专业编程工具。这些工具位于 Visual Basic 编辑器中。Visual Basic 编辑器如下所示。

![](img/505482_2_En_4_Figo_HTML.png)

为了说明本节讨论的技术，我们需要在过程`IntoArrayColumnNoTranspose`中逐行运行 VBA 代码，并查看每行之后变量的值。为此，我们首先需要将光标放在过程的第一行，如上所示。然后我们需要按键盘上的*F8*键。执行此操作将导致以下结果：

![](img/505482_2_En_4_Figp_HTML.png)

首先要注意的是，过程的第一行在代码窗口中以黄色突出显示。黄色突出显示的行如上所示。另一件需要注意的事情是*本地*窗口。它显示所有变量的值。此时，它表明变量`vNum`具有空值，这意味着没有值。

我们现在需要做的下一件事是按键盘上的*F8*键以移动到下一个 VBA 行。下图显示了按*F8*键后发生的情况。

![](img/505482_2_En_4_Figq_HTML.png)

请注意，此时变量`vNum`仍然没有值。让我们再按一次*F8*键。

![](img/505482_2_En_4_Figr_HTML.png)

请注意，此时变量`vNum`不再显示为空。变量旁边还有一个符号。此符号表示数组有值。我们需要单击该符号以查看数组的值。以下显示了单击符号的结果：

![](img/505482_2_En_4_Figs_HTML.png)

请注意，此时变量`vNum`不再显示为空。变量旁边还有一个符号。此符号表示数组有值。我们需要单击`vNum`旁边的加号以查看数组的值。以下显示了单击加号的结果：

![](img/505482_2_En_4_Figt_HTML.png)

*本地*窗口现在显示数组`vNum`中有七个元素。现在让我们单击数组的每个元素。最终结果如下所示。

![](img/505482_2_En_4_Figu_HTML.png)

*本地*窗口显示数组的第一个元素是 3。其余元素的值与工作表中的值一致。请注意，在*本地*窗口中，第三个元素的引用是`vNum(3,1)`。此引用表明 VBA 已自动将变量`vNum`设置为二维数组。因此，要引用第三个元素，我们需要指定`vNum(3,1)`而不是`vNum(3)`。此引用可以通过 Visual Basic 编辑器的*立即*窗口来说明。下图在*立即*窗口中显示了数组元素`vNum(3,1)`的值。

![](img/505482_2_En_4_Figv_HTML.png)

下图显示了当我们尝试将第三个元素引用为`vNum(3)`时发生的情况。当我们尝试将第三个元素引用为`vNum(3)`时，Visual Basic 编辑器会报错。

![](img/505482_2_En_4_Figw_HTML.png)

很多时候，我们希望变量是一维数组。为此，我们将使用`WorksheetFunction`对象的`Transpose`方法来创建一维数组。下面所示的过程`IntoArrayColumnTranspose`实现了这一点。

```vba
Sub IntoArrayColumnTransepose()
    Dim vNum As Variant
    vNum = WorksheetFunction.Transpose(Worksheets("Column") _
        .Range("a1").CurrentRegion)
End Sub
```

我们可以不逐行单步执行代码，而是告诉 VBE 运行 VBA 代码并在某个点停止。要指定停止位置，请将光标放在如下所示的`End Sub` VBA 行上。然后，按如下所示的*切换断点*按钮或按键盘上的*F9*键。

![](img/505482_2_En_4_Figx_HTML.png)

下图显示了按*F9*键后发生的情况。

![](img/505482_2_En_4_Figy_HTML.png)

按*F5*键将运行 VBA 代码直到断点。下图显示了按*F5*键后 VBE 的状态。

![](img/505482_2_En_4_Figz_HTML.png)

现在让我们在*本地*窗口中展开变量`vNum`。下图显示了展开`vNum`变量后*本地*窗口的状态。

![](img/505482_2_En_4_Figaa_HTML.png)

上面的*本地*窗口显示变量`vNum`是一维的。下图显示了*立即*窗格将变量`vNum`的第三个元素作为一维变量进行引用。

![](img/505482_2_En_4_Figab_HTML.png)

当您完成对上述过程的分析后，选择“调试” ➔ “清除所有断点”，如下所示。这将清除所有断点。

![](img/505482_2_En_4_Figac_HTML.png)

不清除断点将导致在您重新打开工作簿并重新运行宏后，宏在此点停止。

## 4.8 将行数据导入数组

在上一节中，我们使用了`Transpose`属性（函数）来转置列数据。对于行数据，我们需要使用`Transpose`属性两次。让我们将下面所示的行数据导入数组。

![](img/505482_2_En_4_Figad_HTML.png)

```vba
Sub IntoArrayRow()
    Dim vNum As Variant
    vNum = WorksheetFunction.Transpose(WorksheetFunction. _
        Transpose(Worksheets("Row"). _
        Range("a1").CurrentRegion.Value))
End Sub
```

下图演示了上述过程。

![](img/505482_2_En_4_Figae_HTML.png)

## 4.9 将数据从数组传输到区域



在本节中，我们将演示如何将数组转换为区域。首先，我们将演示如何将数组转换为行区域，然后我们将演示如何将数组转换为列区域。以下过程将数组转换为行区域：

```vba
Sub TransferToRow()
    Dim v As Variant
    v = Array(1, 2, 3, 4)
    With ActiveSheet.Range("a1").CurrentRegion
        .ClearContents
        .Resize(1, 4) = (v)
    End With
End Sub
```

![](img/505482_2_En_4_Figaf_HTML.png)

以下过程将数组转换为列区域：

```vba
Sub TransferToColumn()
    Dim v As Variant
    v = Array(1, 2, 3, 4)
    With ActiveSheet.Range("a1").CurrentRegion
        .ClearContents
        .Resize(4, 1) = WorksheetFunction.Transpose(v)
    End With
End Sub
```

![](img/505482_2_En_4_Figag_HTML.png)

## 4.10 工作簿名称

我们可以利用工作簿名称做很多事情。首先要做的是为工作表区域分配名称。通常，设置区域名称的方法是先选择该区域，然后在*名称框*中输入一个名称。如下所示：

![](img/505482_2_En_4_Figah_HTML.png)

请注意，如上所示，Excel 会自动对任何选定的区域进行求和。

利用工作簿名称可以做的一件事是区域导航。举例来说，让我们选择单元格 E5，如下所示，然后按 *F5* 键。

![](img/505482_2_En_4_Figai_HTML.png)

请注意，*定位*对话框显示了所有工作簿名称。接下来我们应该做的是高亮显示 *Salary* 区域，然后按 *确定* 按钮，如上所示。按 *确定* 按钮后，Excel 会选择 *Salary* 区域，如下所示。

![](img/505482_2_En_4_Figaj_HTML.png)

## 4.11 动态区域名称

在本节中，我们将演示如何创建动态区域名称。动态区域名称使用工作表函数 `counta` 和工作表函数 `offset`。

函数 `counta` 计算非空单元格的数量。此概念如下所示。

![](img/505482_2_En_4_Figak_HTML.png)

现在我们来看工作表函数 `offset`。工作表函数 `offset` 接受五个参数。第一个参数是锚点位置。第二个参数表示行偏移量。第三个参数表示列偏移量。

![](img/505482_2_En_4_Figal_HTML.png)

`offset` 函数要求至少使用前三个参数。下面显示的 `offset` 函数表示从单元格 C3 开始，然后偏移三行和两列。这将使我们到达单元格 E6。下面的 `offset` 函数返回值 6，这与单元格 E6 的值一致。

![](img/505482_2_En_4_Figam_HTML.png)

下图显示了使用所有五个参数的 `offset` 函数。

![](img/505482_2_En_4_Figan_HTML.png)

第四个参数表示要调整大小的行数，在本例中为 2。第五个参数表示要调整大小的列数，在本例中为 2。`offset` 函数返回区域 D5 到 E6 中的四个值。

![](img/505482_2_En_4_Figao_HTML.png)

上面的工作表显示了单元格 C9 中带有 `offset` 函数的 `sum` 工作表函数。上面显示的值为 22，这是从单元格 D4 到 E5 的区域之和。

接下来，我们将演示如何对上述工作簿中的 E 列进行动态求和。我们通过将 `counta` 函数插入 `offset` 函数的第四个参数来实现这一点。由于我们要求和的是 E 列，我们将 `offset` 的第三个参数更改为 2，这意味着向右偏移两列。如下所示。

![](img/505482_2_En_4_Figap_HTML.png)

单元格 C9 显示的值为 30，这与从单元格 E3 到 E7 的区域之和一致。

我们将函数 `counta` 放在 `offset` 函数的第四个参数中。这使得单元格 C9 中的 Excel 公式成为动态的。我们可以通过在单元格 E8 中输入值 6 来演示这个动态概念。在单元格 E8 中输入值 6 将导致 B9 的值为 36。如下所示。

![](img/505482_2_En_4_Figaq_HTML.png)

## 4.12 全局与局部工作簿名称

对于工作簿名称，“全局”名称和“局部”名称之间存在区别。不了解这些区别可能会导致很多问题和混淆。在本节中，我们将探讨“全局”名称和“局部”名称的多种情况。默认情况下，所有工作簿名称都创建为“全局”名称。下面演示了名称为“全局”名称的后果。我们要做的第一件事是通过*名称框*将工作表“Sheet1”中的单元格 A1 定义为“Salary”。如下所示。

![](img/505482_2_En_4_Figar_HTML.png)

现在假设我们还想将工作表“Sheet2”中的单元格 A5 也定义为“Salary”。我们会发现，当我们尝试通过*名称框*将工作表“Sheet2”中的单元格 A5 定义为“Salary”时，Excel 会跳转到工作表“Sheet1”中的单元格 A5，即我们第一次定义“Salary”的位置。这个概念说明了只能有一个唯一的“全局”工作簿名称。

也可以通过选择 `公式` ➔ `定义名称` ➔ `定义名称` 来定义名称，如下所示。

![](img/505482_2_En_4_Figas_HTML.png)

如果我们首先选择工作表“Sheet2”中的单元格 A5，然后选择 `公式` ➔ `定义名称` ➔ `定义名称`，我们将得到以下*新建名称*对话框。

![](img/505482_2_En_4_Figat_HTML.png)

*新建名称*对话框在*引用位置*：文本框中显示活动单元格的地址。现在让我们在*名称*：文本框中输入“Salary”，然后按 *确定* 按钮。如下所示。

![](img/505482_2_En_4_Figau_HTML.png)

按 *确定* 按钮后显示以下错误消息：

![](img/505482_2_En_4_Figav_HTML.png)

现在让我们演示如何使工作表“Sheet1”中的单元格 A5 和工作表“Sheet2”中的单元格 A5 都被定义为“Salary”。为此，让我们按 `Ctrl` + `F3` 进入*名称管理器*。

![](img/505482_2_En_4_Figaw_HTML.png)

在*名称管理器*中，选择“salary”，然后单击 *删除* 按钮以删除“salary”名称。

![](img/505482_2_En_4_Figax_HTML.png)

接下来，单击 *新建* 按钮以创建新的“Salary”名称。

![](img/505482_2_En_4_Figay_HTML.png)

在*新建名称*对话框中，在*名称*文本框中输入“Salary”，并将*范围*更改为“Sheet1”。

![](img/505482_2_En_4_Figaz_HTML.png)

下图显示了在*新建名称*对话框中单击 *确定* 按钮后的*名称管理器*。

![](img/505482_2_En_4_Figba_HTML.png)

请注意，名称 `Salary` 被高亮显示，并且在同一行中，指定了工作表名称“Sheet1”。这表明为工作表“Sheet1”定义了一个局部“Salary”区域名称。

接下来，按 *新建* 按钮为“Sheet2”创建名称 `Salary`。

![](img/505482_2_En_4_Figbb_HTML.png)

在*名称*文本框中输入“Salary”，并将范围更改为“Sheet2”。

![](img/505482_2_En_4_Figbc_HTML.png)

*名称管理器*现在显示两个 `Salary` 名称。我们能够有两个 salary 名称，因为每个 salary 名称都有不同的范围。

## 4.13 目录中所有文件的列表



一种非常有用的库类型是 *Microsoft Scripting Runtime 类型库*。该库使您可以访问 *FileSystemObject* 数据类型。我们将使用此数据类型来列出目录中的所有文件。下面是一个列出目录中所有文件的 VBA 宏。*FileSystemObject* 对象是实现此功能的关键。*FileSystemObject* 需要 *Microsoft Scripting Runtime* 类型库。在 *引用* 对话框中，默认情况下并未选中此类型的库。

![](img/505482_2_En_4_Figbd_HTML.png)

```vba
Sub Listfiles()
    Dim FSO As New FileSystemObject
    Dim objFolder As Folder
    Dim objFile As File
    Dim strPath As String
    Dim NextRow As Long
    Dim wb As Workbook
    Dim ws As Worksheet
    Dim wsMain As Worksheet
    
    Set wsMain = ThisWorkbook.Worksheets("Main")
    
    'Specify the path of the folder
    strPath = wsMain.Range("Directory")
    
    If Not FSO.FolderExists(strPath) Then
        MsgBox "The folder " & strPath & " does not exits."
        Exit Sub
    End If
    
    'Create the object of this folder
    Set objFolder = FSO.GetFolder(strPath)
    
    'Check if the folder is empty or not
    If objFolder.Files.Count = 0 Then
        MsgBox "No files were found ...", vbExclamation
        Exit Sub
    End If
    
    Set wb = Workbooks.Add
    Set ws = wb.Worksheets(1)
    ws.Cells(2, 1).Select
    ActiveWindow.FreezePanes = True
    
    'Adding Column names
    ws.Cells(1, "A").Value = "File Name"
    ws.Cells(1, "B").Value = "Size"
    ws.Cells(1, "C").Value = "Modified Date/Time"
    ws.Cells(1, "D").Value = "User Name"
    ws.Cells(1, 1).Resize(1, 4).Font.Bold = True
    
    'Find the next available row
    NextRow = ws.Cells(2, 1).Row
    
    'Loop through each file in the folder
    For Each objFile In objFolder.Files
        'List the name of the current file
        ws.Cells(NextRow, 1).Value = objFile.Name
        ws.Cells(NextRow, 2).Value = Format(objFile.Size, "#,##0")
        ws.Cells(NextRow, 3).Value = Format(objFile.DateLastModified, "mmm-dd-yyyy")
        ws.Cells(NextRow, 4).Value = Application.UserName
        
        'find the next row
        NextRow = NextRow + 1
    Next objFile
    
    With ws.Cells.EntireColumn
        .AutoFit
    End With
End Sub
```

下面演示了上述过程：

![](img/505482_2_En_4_Figbe_HTML.png)

下面列出了目录 “c:\SeleniumBasic” 中的所有文件：

![](img/505482_2_En_4_Figbf_HTML.png)

## 4.14 总结

在本章中，我们使用 CurrentRegion 属性找到了表格的区域，并讨论了 Range 对象的 Offset 属性。我们还讨论了 Range 对象的 Resize 属性，以及 Range 对象的 UsedRange 属性。我们查看了 Excel 中的一个特殊对话框。我们将列数据导入到数组中，将行数据导入到数组中，然后将数据从数组传输到区域。我们讨论了工作簿名称，然后查看了动态区域名称。我们还比较了全局工作簿名称和本地工作簿名称。最后，我们列出了目录中的所有文件。

# 第二部分 金融衍生品

© 作者，经 Springer Nature Switzerland AG 2023 独家许可 J. Lee 等著《Excel VBA、Python 和 R 精要》[`doi.org/10.1007/978-3-031-14283-3_5`](https://doi.org/10.1007/978-3-031-14283-3_5)

# 5. 二项式期权定价模型决策树方法

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) Center for PBBEF Research, Morris Plains, NJ, USA
(2) National Tsing Hua University, Hsinchu, Taiwan
(3) College of Finance, Takming University of Science and Technology, Taipei City, Taiwan
(4) Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USA

John Lee (通讯作者) Email: johnleeexcelvba@gmail.com
Jow-Ran Chang Email: jrchang@mx.nthu.edu.tw
Lie-Jane Kao Email: ljkao@gs.takming.edu.tw
Cheng-Few Lee Email: cflee@business.rutgers.edu

## 5.1 引言

Microsoft Excel 是商业用户可用的最强大和最有价值的工具之一。纽约市的金融行业已经认识到了这一价值。我们可以通过访问互联网上的众多招聘网站之一来了解这一点。两个展示精通 Microsoft Excel 价值的网站是 [www.​dice.​com](http://www.dice.com) 和 [www.​indeed.​com](http://www.indeed.com)。对于这两个网站，搜索纽约市和 VBA（Microsoft Excel 的编程语言），您会看到许多要求 VBA 的职位。

学术界已经开始认识到 Microsoft Excel 的价值。现在有许多书籍使用 Microsoft Excel 进行统计分析和金融建模。这可以通过访问网站 [www.​amazon.​com](http://www.amazon.com) 并搜索 “Data Analysis Microsoft Excel” 和 “Financial Modeling Microsoft Excel” 相关书籍来证明。

二项式期权定价模型是用于期权定价的最著名模型之一。只有 Black 和 Scholes 模型更为著名。学习二项式期权定价模型的一个问题是它计算密集。这导致了一个非常复杂的期权定价公式。

二项式期权定价模型的复杂性使其学习起来具有挑战性。大多数书籍通过描述公式来教授二项式期权模型。这不是很有效，因为它通常要求学习者在头脑中跟踪许多细节，很多时候会导致信息过载。心理学中有一个众所周知的原则，即一个人一次能记住的平均事物数量是七个。

作为教学辅助，许多书籍包含决策树。由于该模型的计算强度，大多数书籍不会展示超过三个时期的决策树。这里的一个问题是，当时期数较大时，二项式期权模型效果最佳。

本章将做两件事。它将首先展示 Microsoft Excel 的强大功能。它将通过展示使用 Microsoft Excel 为二项式定价模型创建大型决策树是可能的来实现这一点。一个十期的决策树将需要 2047 次看涨期权计算和 2047 次看跌期权计算。本文还将展示股票价格和债券价格的决策树，每个都需要 2047 次计算。因此，一套完整的十期决策树将需要 2,047 * 4 = 8,188 次计算。

本文将做的第二件事是以一种不那么数学化的方式呈现二项式期权模型。它将努力使读者不必一次跟踪许多事情。它将通过使用决策树来为看涨和看跌期权定价来实现这一点。

在本章中，我们展示了如何将二项式分布与一些基本的金融概念相结合，以生成确定股票期权价格的模型。



本章分为以下几个部分。在第 5.2 节，我们讨论看涨期权和看跌期权；在第 5.3 节，我们讨论单期期权定价；在第 5.4 节，我们讨论单期看跌期权定价。在第 5.5 节，我们探讨两期期权定价；在第 5.6 节，我们探讨四期期权定价。在第 5.7 节，我们使用 Microsoft Excel 创建二叉树期权看涨期权树。第 5.8 节讨论美式期权，第 5.9 节探讨其他树方法。最后，在第 5.10 节，我们从雅虎财经获取期权价格。

## 5.2 看涨期权与看跌期权

*看涨期权*赋予其所有者以特定价格购买标的证券的权利，但没有义务。所有者可以购买标的资产的价格称为*行权价*。当行权价低于标的股票的当前价格时，看涨期权就变得有价值。

例如，当 IBM 股票价格为 110 美元时，行权价为 100 美元的 IBM 股票看涨期权价值 10 美元。它价值 10 美元的原因是，看涨期权的持有者可以以 100 美元的价格购买 IBM 股票，然后以 110 美元的市场价格出售 IBM 股票，从而获利 10 美元。同样，当 IBM 股票价格为 90 美元时，行权价为 100 美元的 IBM 股票看涨期权价值 0 美元。

*看跌期权*赋予其所有者以特定价格出售标的证券的权利，但没有义务。当行权价高于标的股票的当前价格时，看跌期权就变得有价值。

例如，当 IBM 股票价格为 90 美元时，行权价为 100 美元的 IBM 股票看跌期权价值 10 美元。它价值 10 美元的原因是，看跌期权的持有者可以以 90 美元的市场价格购买 IBM 股票，然后以 100 美元的看跌价格出售 IBM 股票，从而获利 10 美元。同样，当 IBM 股票价格为 110 美元时，行权价为 100 美元的 IBM 股票看跌期权价值 0 美元。

下图显示了上述 IBM 股票在不同价格下的看涨期权和看跌期权价值：
![](img/505482_2_En_5_Figa_HTML.png)
![](img/505482_2_En_5_Figb_HTML.png)

## 5.3 期权定价——单期

这些期权的价值应该是多少？让我们来看一个只关注单期期权价值的情况。在下一期，股票价格可能上涨也可能下跌。让我们来看一个我们确切知道的情况：一只价格为 100 美元的股票在下一期要么上涨 10%，要么下跌 10%，并且一期后的行权价为 100 美元。下图显示了股票价格、看涨期权价格和看跌期权价格的决策树。
![](img/505482_2_En_5_Figc_HTML.png)

让我们首先考虑看涨期权的定价问题。使用单期决策树，我们可以说明股票上涨时的价格和股票下跌时的价格。由于我们知道股票可能的期末价值，我们可以推导出看涨期权可能的期末价值。如果股票价格上涨到 110 美元，那么看涨期权的价格将是 10 美元（110−100）。如果股票价格下跌到 90 美元，看涨期权的价值将为 0 美元，因为它将低于 100 美元的行权价。我们刚刚讨论了第 1 期看涨期权的可能期末价值。但是，我们真正感兴趣的是，在知道看涨期权的两个结果价值的情况下，看涨期权现在的价值是多少。

为了帮助确定单期看涨期权的价值，了解通过购买股票和债券的组合来复制看涨期权价值的两种可能状态是有用的。以下是复制价格上涨到 110 美元情况的公式。我们将假设债券的利率为 7%。

![$$ \begin{array}{*{20}c} {110{\text{S}} + 1.07{\text{B}} = 10,} \\ {90{\text{S}} + 1.07{\text{B}} = 0.} \\ \end{array} $$](img/505482_2_En_5_Chapter_TeX_Equa.png)

我们可以使用简单的代数来求解`S`和`B`。我们需要做的第一件事是重新排列第二个方程如下：

![$$ 1.07{\text{B}} = - 90{\text{S}}. $$](img/505482_2_En_5_Chapter_TeX_Equb.png)

利用上述方程，我们可以将第一个方程重写为

![$$ \begin{aligned} & \begin{array}{*{20}c} {110{\text{S}} + ( - 90{\text{S}}) = 10,} \\ {20{\text{S}} = 10,} \\ \end{array} \\ & \quad \quad \quad \quad \quad {\text{S}} = .5 \\ \end{aligned} $$](img/505482_2_En_5_Chapter_TeX_Equc.png)

我们可以通过将 0.5 的值代入第一个方程来求解`B`，如下所示：

![$$ \begin{aligned} 110(.5) + 1.07{\text{B}} & = 10, \\ 55 + 1.07{\text{B}} & = 10, \\ 1.07{\text{B}} & = - 45, \\ {\text{B}} & = - 42.05607. \\ \end{aligned} $$](img/505482_2_En_5_Chapter_TeX_Equd.png)

因此，从上述简单的代数运算中，我们应该在第 0 期购买 0.5 股 IBM 股票，并以 7%的利率借入 42.05607，以复制看涨期权的收益。这意味着看涨期权的价值应该是`0.5*100−42.05607 = 7.94393`。

如果情况并非如此，就会产生套利利润。例如，如果看涨期权以 8 美元的价格出售，就会产生 0.056607 的利润。这将导致看涨期权的出售增加。看跌期权供应的增加将压低看涨期权的价格。如果看涨期权以 7 美元的价格出售，就会节省 0.94393。这种节省将导致对看涨期权的需求增加。这种需求的增加将导致看涨期权的价格上涨。均衡点将是 7.94393。

使用上述概念和程序，Benninga (2000)推导出单期看涨期权模型为

![$$ C = q_u {\text{Max}}[{\text{S}}(1 + {\text{u}}) - {\text{X}},0] + q_d {\text{Max}}[{\text{S}}(1 + {\text{d}}) - {\text{X}},0], $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equ1.png) (5.1)

其中

![$$ q_u = \frac{i - d}{{(1 + i)(u - d)}}, $$](img/505482_2_En_5_Chapter_TeX_Eque.png)

![$$ q_d = \frac{u - i}{{(1 + i)(u - d)}}, $$](img/505482_2_En_5_Chapter_TeX_Equf.png)

`u` = 上涨因子，
`d` = 下跌因子，
`i` = 利率。

如果我们令`i = r`，`p = (r-d)/(u-d)`，`1—p = (u-r)/(u-d)`，`R = 1/(1 + r)`，`C[u] = Max[S(1 + u)—X, 0]`和`C[d] = Max[S(1 + d)—X, 0]`，那么我们有

![$$ C = \left[ {pC_u + (1 - p)C_d } \right]/R, $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equ2.png) (5.2)

其中

`C[u]` = 上涨后的看涨期权价格，
`C[d]` = 下跌后的看涨期权价格。

公式 (5.2) 代表单期看涨期权价值。

下面计算上述单期看涨期权的价值，其中行权价`X`为 100 美元，无风险利率为 7%。我们将假设任何给定期间的股票价格要么上涨 10%，要么下跌 10%。

![$$ \begin{aligned} & X = \$ 100, \\ & {\text{S}} = \$ 100, \\ & u = 1.10, \\ & {\text{d}} = .9, \\ & {\text{R}} = 1 + {\text{r}} = 1 + .07, \\ & {\text{p}} = (1.07 - .90)/(1.10 - .90), \\ & C = [.85(10) + .15(0)]/1.07 = \$ 7.94. \\ \end{aligned} $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equg.png)



因此，根据上述计算，看涨期权的价值为 7.94 美元。

根据上述计算，看涨期权定价决策树应如下所示：
![](img/505482_2_En_5_Figd_HTML.png)

## 5.4 看跌期权定价——单期

与看涨期权类似，可以通过购买股票和债券的组合来复制看跌期权价值的两种可能状态。以下是复制价格下跌至 90 美元情况的公式：
![$$ \begin{aligned} 110{\text{S}} + 1.07{\text{B}} &amp; = 0, \\ 90 {\text{S}} + 1.07{\text{B}} &amp; = 10\. \\ \end{aligned} $$](img/505482_2_En_5_Chapter_TeX_Equh.png)

我们将使用简单的代数方法来求解`S`和`B`。首先，我们将第二个方程改写如下：
![$$ 1.07{\text{B}} = 10 - 90{\text{S}}. $$](img/505482_2_En_5_Chapter_TeX_Equi.png)

接下来，将上述方程代入第一个看跌期权方程。这样做将得到以下结果：
![$$ 110{\text{S}} + 10 - 90{\text{S}} = 0\. $$](img/505482_2_En_5_Chapter_TeX_Equj.png)

下面求解`S`：
![$$ \begin{aligned} 20{\text{S}} &amp; = - 10, \\ {\text{S}} &amp; = - .5\. \\ \end{aligned} $$](img/505482_2_En_5_Chapter_TeX_Equk.png)

现在，我们将`S`的值代入第一个方程来求解`B`。如下所示：
![$$ \begin{aligned} 110( - .5) + 1.07{\text{B}} &amp; = 0, \\ 1.07{\text{B}} &amp; = 55, \\ {\text{B}} &amp; = 51.04\. \\ \end{aligned} $$](img/505482_2_En_5_Chapter_TeX_Equl.png)

通过上述简单的代数运算，我们得到`S` = -0.5，`B` = 51.04。这告诉我们，在第 0 期，我们应该以 7%的利率借出 51.04 美元，并卖出 0.5 股股票，以复制第 1 期的看跌期权收益。并且，看跌期权的价值应为 100*(-0.5) + 51.40 = -50 + 51.40 = 1.40。

使用我们在讨论看涨期权时使用的相同套利论证，1.40 必须是看跌期权的均衡价格。

与看涨期权一样，Benninga (2000) 推导出了一个单期看跌期权模型：
![$$ P = q_u {\text{Max}}[{\text{X}} - {\text{S}}(1 + {\text{u}}),0] + q_d {\text{Max}}[{\text{X}} - {\text{S}}(1 + {\text{d}}),0], $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equ3.png)
(5.3)
其中
![$$ q_u = \frac{i - d}{{(1 + i)(u - d)}}, $$](img/505482_2_En_5_Chapter_TeX_Equm.png)
![$$ q_d = \frac{u - i}{{(1 + i)(u - d)}}, $$](img/505482_2_En_5_Chapter_TeX_Equn.png)

`u` = 上涨因子，
`d` = 下跌因子，
`i` = 利率。

如果我们令`i` = `r`，`p` = (`r-d`)/(`u-d`)，1−`p` = (`u-r`)/(`u-d`)，`R` = 1/(1 + `r`)，`P[u]` = Max[X−S(1 + u), 0]，`P[d]` = Max[X−S(1 + d), 0]，那么我们有：
![$$ P = \left[ {pP_u + (1 - p)P_d } \right]/{\text{R}}, $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equ4.png)
(5.4)
其中
`P[u]` = 上涨后的看跌期权价格，
`P[d]` = 下跌后的看跌期权价格。

下面计算上述单期看跌期权的价值，其中执行价格`X`为 100 美元，无风险利率为 7%。
![$$ P = [.85(0) + .15(10)]/1.07 = \$ 1.40 $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equo.png)

根据上述计算，看跌期权定价决策树应如下所示：
![](img/505482_2_En_5_Fige_HTML.png)

## 5.5 期权定价——两期

我们现在来看两期期权的定价。下图显示了基于上一节所述参数的股票价格决策树。
![](img/505482_2_En_5_Figf_HTML.png)

该决策树是基于股票价格要么上涨 10%要么下跌 10%的假设创建的。

我们如何为期权定价两期的看涨和看跌期权？

根据我们的假设，股票的最高可能价值为 121 美元。我们首先将第 0 期的股票价格乘以 110%，得到第 1 期的结果价值 110 美元。然后，我们再次将第 1 期的股票价格乘以 110%，得到结果价值 121 美元。在第二期，当股票价格为 121 美元时，看涨期权的价值是股票价格减去执行价格，即 121−100 = 21 美元。在第二期，当股票价格为 121 美元时，看跌期权的价值是执行价格减去股票价格，即 100−121 = -21 美元。负值对投资者没有价值，因此看跌期权的价值将为 0 美元。

根据我们的假设，股票的最低可能价值为 81 美元。我们首先将第 0 期的股票价格乘以 90%（使股票价值下跌 10%），得到第 1 期的结果价值 90 美元，然后将第 1 期的股票价格乘以 90%，得到结果价值 81 美元。在第二期，当股票价格为 81 美元时，看涨期权的价值是股票价格减去执行价格，即 81−100 = -19 美元。负值对投资者没有价值，因此看涨期权的价值将为 0 美元。在第二期，当股票价格为 81 美元时，看跌期权的价值是执行价格减去股票价格，即 100−81 = 19 美元。我们可以用同样的方法推导出第 2 期股票其他可能价值对应的看涨和看跌期权价值。

下图显示了第 2 期可能的看涨和看跌期权价值。
![](img/505482_2_En_5_Figg_HTML.png)

我们不能像计算第 2 期那样计算第 1 期的看涨和看跌期权价值，因为第 1 期不是股票的最终价值。在第 1 期，有两个可能的看涨期权价值。一个是股票价格上涨时的价值，另一个是股票价格下跌时的价值。上图所示的看涨期权决策树显示了第 1 期看涨期权的两个可能价值。如果我们只关注股票价格从第 1 期上涨时的看涨期权价值，我们会注意到它类似于单期看涨期权的决策树。如下所示。
![](img/505482_2_En_5_Figh_HTML.png)

使用与单期看涨期权定价相同的方法，当股票价格从第 0 期上涨时，看涨期权的价格将为 16.68 美元。结果决策树如下所示。
![](img/505482_2_En_5_Figi_HTML.png)

同样，我们可以为股票价格下跌时的看跌期权价值定价。当股票价格从第 0 期下跌时，看跌期权的价格为 0 美元。结果决策树如下所示。
![](img/505482_2_En_5_Figj_HTML.png)

同样，我们可以为期权定价第 0 期的看涨期权价值。结果决策树如下所示。
![](img/505482_2_En_5_Figk_HTML.png)

我们可以用与计算看涨期权价值相同的方法来计算看跌期权的价值。看跌期权的决策树如下所示。
![](img/505482_2_En_5_Figl_HTML.png)

## 5.6 期权定价——四期

我们现在来看三期期权的定价。下图显示了基于上一节所述参数的股票价格决策树。
![](img/505482_2_En_5_Figm_HTML.png)

根据上述股票价格决策树，我们可以计算出第 3 期看涨和看跌期权的价值。看涨和看跌期权的价值如下所示。
![](img/505482_2_En_5_Fign_HTML.png)

最上方的看涨期权价值为 33.10 美元，因为股票价格为 133.1 美元，执行价格为 100 美元。换句话说，133.1−100 = 33.10 美元。



为了获得第 0 期的看涨期权和看跌期权价格，我们需要从第 3 期倒推至第 0 期进行定价，如下所示。下图中每个带圈的计算基本上都是上一节所示的单期计算。
![](img/505482_2_En_5_Figo_HTML.png)

## 5.7 使用 Microsoft Excel 创建二叉期权看涨树

在上一节中，我们通过从最后一期倒推至第一期，对看涨期权和看跌期权的价值进行了定价。这种对看涨和看跌期权的定价方法适用于任何*n*期。为两期看涨期权定价需要七组计算。随着*n*的增加，计算数量急剧增长。表 1 列出了特定周期数所需的计算次数。
![$$ \begin{array}{*{20}c} {{\text{Periods}}} &amp; {{\text{Calculations}}} \\ 1 &amp; 3 \\ 2 &amp; 7 \\ 3 &amp; {15} \\ 4 &amp; {31} \\ 5 &amp; {63} \\ 6 &amp; {127} \\ 7 &amp; {255} \\ 8 &amp; {511} \\ 9 &amp; {1023} \\ {10} &amp; {2047} \\ {11} &amp; {4065} \\ {12} &amp; {8191} \\ \end{array} $$](img/505482_2_En_5_Chapter_TeX_Equp.png)

两期之后，计算和创建看涨与看跌期权的决策树变得非常繁琐。在上一节中，我们看到计算过程非常重复且机械。为了解决这个问题，本文将使用 Microsoft Excel 进行计算，并创建看涨和看跌期权的决策树。我们还将使用 Microsoft Excel 计算并绘制相关标的股票和债券的决策树。

为了解决二叉期权定价模型中这种重复且机械的计算问题，我们将查看一个名为`binomialoptionpricingmodel.xlsm`的 Microsoft Excel 文件。

我们将使用这个 Excel 文件为前面章节讨论的 IBM 股票生成四个决策树。这四个决策树如下：

1.  (1)

    股票价格，

2.  (2)

    看涨期权价格，

3.  (3)

    看跌期权价格，以及

4.  (4)

    债券价格。

本节将演示如何使用`binomialoptionpricingmodel.xlsm` Excel 文件创建这四个决策树。

下图显示了打开`binomialoptionpricingmodel.xlsm` Excel 文件后的界面。
![](img/505482_2_En_5_Figp_HTML.png)
点击上图所示的二叉期权按钮，将弹出如下对话框。
![](img/505482_2_En_5_Figq_HTML.png)

上述对话框显示了*二叉期权定价模型*的参数。这些参数是可更改的。对话框显示的是默认值。

点击*欧式期权*按钮，将生成四个二叉期权决策树。
![](img/505482_2_En_5_Figr_HTML.png)
![](img/505482_2_En_5_Figs_HTML.png)

本节开头的表格指出，创建一个具有四期的决策树需要 31 次计算。本节展示了四个决策树。因此，Excel 文件执行了 31 * 4 = 121 次计算来创建这四个决策树。

Benninga (2000, p260) 将具有*n*期的二叉期权定价模型中看涨期权的价格定义为
![$$ C = \sum_{i = 0}^n {\left( {\begin{array}{*{20}c} n \\ i \\ \end{array} } \right)q_u^i q_d^{n - i} \max [} S(1 + u)^i (1 + d)^{n - i} - X,0] $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equ5.png)
(5.5)
而具有*n*期的二叉期权定价模型中看跌期权的价格定义为
![$$ P = \sum_{i = 0}^n {\left( {\begin{array}{*{20}c} n \\ i \\ \end{array} } \right)q_u^i q_d^{n - i} \max [} X - S(1 + u)^i (1 + d)^{n - i} ,0]. $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equ6.png)
(5.6)
Lee 等人 (2000,p237) 将具有*n*期的二叉期权定价模型中看涨期权的定价定义为
![$$ C = \frac{1}{R^n }\sum_{k = 0}^n {\frac{n!}{{k!(n - k!)}}p^k (1 - p)^{n - k} \max [} 0,(1 + u)^k (1 + d)^{n - k} S - X]. $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equ7.png)
(5.7)
那么，具有*n*期的二叉期权定价模型中看跌期权的定价则定义为
![$$ P = \frac{1}{R^n }\sum_{k = 0}^n {\frac{n!}{{k!(n - k!)}}p^k (1 - p)^{n - k} \max [} 0,X - (1 + u)^k (1 + d)^{n - k} S]. $$](images/505482_2_En_5_Chapter/505482_2_En_5_Chapter_TeX_Equ8.png)
(5.8)

## 5.8 美式期权

美式期权是指持有人可以在起始日和到期日之间的任何时间行权的期权。因此，美式期权的持有人面临着何时行权的困境。二叉树估值可以调整以包含在中间日期行权的可能性，而不仅仅是到期日。这一特性需要纳入美式期权的定价中。

美式期权定价的第一步与欧式期权相同。对于美式看跌期权，第二步是取该节点 N 处股票的行权价与股票价格之差，以及节点 N 处欧式看跌期权价值两者中的最大值。欧式看跌期权的价值如公式 5.4 所示。

下图显示了美式看跌期权的二叉树。该美式看跌期权与欧式看跌期权具有相同的参数。
![](img/505482_2_En_5_Figt_HTML.png)

在相同的输入参数下，我们可以看到欧式看跌期权的价值和美式看跌期权的价值是不同的。欧式看跌期权的价值为 2.391341，而美式看跌期权的价值为 5.418627。

美式看跌期权二叉树中的红圈是原因之一。在该节点，美式看跌期权的价值为 15.10625，而在同一节点，欧式看跌期权的价值为 8.564195。在该节点，看跌期权的价值是该节点处股票行权价与股票价格之差，以及该节点处欧式看跌期权价值两者中的最大值。在该节点，股票价格为 84.09375，股票行权价为 100。

从数学上讲，该节点处美式看跌期权的价格为
![$$ {\text{Max}}({\text{X}} - {\text{St}},8.564195) = {\text{Max}}(100 - 84.09375,8.56195) = 15.10625\. $$](img/505482_2_En_5_Chapter_TeX_Equq.png)

## 5.9 替代树方法

在本节中，我们将介绍三种二叉树方法和一种三叉树方法来为期权定价。三种二叉树方法包括 Cox, Ross, and Rubinstein (1979)、Jarrow and Rudd (1983) 以及 Leisen and Reimer (1996)。这些方法将生成不同类型的标的资产树，以代表资产运动的不同趋势。Kamrad and Ritchken (1991) 将二叉树方法扩展到多项式近似模型。三叉树方法是多项式模型的一种。

### 5.9.1 Cox, Ross, and Rubinstein



Cox、Ross 和 Rubinstein（1979）（以下简称 CRR）提出了一种替代的参数选择方案，该方案同样能创建一个风险中性估值环境。价格乘数`u`和`d`仅取决于波动率`σ`和`δt`，而与漂移率无关，如下所示：

$$ {\text{u}} = e^{\sigma \sqrt {\delta t} } $$

$$ {\text{d}} = \frac{1}{u} $$

为了弥补`u`和`d`中漂移分量的缺失，CRR 树中价格上涨的概率通常大于 0.5，以确保每一步的预期价格增长因子为`exp[(r-q)δt]`。`p`的计算公式为：

$$ {\text{p}} = \frac{{e^{\left( {r - q} \right)\delta t} - d}}{u - d} $$

以下是基于 CRR 二叉树模型的资产价格树。

![](img/505482_2_En_5_Figu_HTML.png)

我们可以看到，CRR 树关于其初始资产价格（本例中为 50）是对称的。接下来，我们希望在工作表中创建期权树。例如，一个看涨期权的价值基于此资产价格。令`f_{i,j}`表示节点`(i,j)`处的期权价值，其中`j`指第`j`期（`j = 0,1,2,…,N`），`i`表示第`j`期的第`i`个节点（在二叉树模型中，节点编号在格子中向上递增，因此`i = 0,…,j`）。基于这些假设，节点`(i,j)`处的标的资产价格为`Su^jd^(i−j)`。在到期时，我们有：

$$ f_{i,N} = \max \left[ {Su^i d^{N - i} - X,0} \right]\quad \quad i = 0,1, \ldots ,N $$

沿时间反向递推（减小`j`），我们得到：

$$ f_{i,j} = e^{ - r\delta t} \left[ {pf_{i + 1,j + 1} + \left( {1 - p} \right)f_{i,j + 1} } \right] $$

CRR 期权价值树如下所示。

![](img/505482_2_En_5_Figv_HTML.png)

我们可以看到，单元格`C12`中时间零点的看涨期权价值等于 3.244077。我们也可以编写一个 VBA 函数来为看涨期权定价。以下是该函数：

```vba
'   Returns CRR Binomial Option Value
Function CRRBinCall(S, X, r, q, T, sigma, Nstep)
    Dim dt, erdt, ermqdt, u, d, p
    Dim i As Integer, j As Integer
    Dim vvec() As Variant
    ReDim vvec(Nstep)
    dt = T / Nstep
    erdt = Exp(r * dt)
    ermqdt = Exp((r - q) * dt)
    u = Exp(sigma * Sqr(dt))
    d = 1 / u
    p = (ermqdt - d) / (u - d)
    For i = 0 To Nstep
      vvec(i) = Application.Max(S * (u ^ i) * (d ^ (Nstep - i)) - X, 0)
    Next i
    
    For j = Nstep - 1 To 0 Step -1
        For i = 0 To j
            vvec(i) = (p * vvec(i + 1) + (1 - p) * vvec(i)) / erdt
        Next i
    Next j
    CRRBinCall = vvec(0)
End Function
```

使用此函数并输入参数，我们可以得到不同步数下的看涨期权价值。结果如下所示。

![](img/505482_2_En_5_Figw_HTML.png)

单元格`B12`中的函数为：

$$ = {\text{CRRBinCall}}\left( {{\text{B}}3,{\text{B}}4,{\text{B}}5,{\text{B}}6,{\text{B}}8,{\text{B}}7,{\text{B}}10} \right) $$

我们可以看到`B12`中的结果等于`C12`。

### 5.9.2 三叉树

由于二叉树方法计算成本高昂，Kamrad 和 Ritchken（1991）提出了多项式模型。新的多项式模型将现有模型作为特例包含在内。更通用的模型被证明在计算上更高效。

![](img/505482_2_En_5_Figx_HTML.png)

用代数式表示，三叉树参数为：

$$ {\text{u}} = e^{\lambda \sigma \sqrt {\delta t} } $$

$$ {\text{d}} = \frac{1}{u} $$

概率`p`的计算公式如下：

$$ p_u = \frac{1}{2\lambda² } + \frac{{\left( {r - \sigma² /2} \right)\sqrt {\delta t} }}{2\lambda \sigma } $$

$$ p_m = 1 - \frac{1}{\lambda² } $$

$$ p_d = 1 - p_u - p_m $$

如果参数`λ`等于 1，则三叉树模型简化为二叉树模型。以下是基于三叉树模型的标的资产价格模式。

![](img/505482_2_En_5_Figy_HTML.png)

我们可以看到，这个三叉树模型也是一个对称树。每一期的中间价格与初始资产价格 50 相同。

通过类似的规则，我们可以使用此树为期权定价。首先，我们可以基于三叉树标的资产价格树绘制期权树。结果如下所示。

![](img/505482_2_En_5_Figz_HTML.png)

单元格`C12`中时间零点的看涨期权价值为 3.269028。此外，我们也可以编写一个函数，基于三叉树模型为看涨期权定价。该函数如下所示。

```vba
'   Returns Trinomial Option Value
Function TriCall(S, X, r, q, T, sigma, Nstep, lamda)
    Dim dt, erdt, ermqdt, u, d, pu, pm, pd
    Dim i As Integer, j As Integer
    Dim vvec() As Variant
    ReDim vvec(2 * Nstep)
    dt = T / Nstep
    erdt = Exp(r * dt)
    ermqdt = Exp((r - q) * dt)
    u = Exp(lamda * sigma * Sqr(dt))
    d = 1 / u
    pu = 1 / (2 * lamda ^ 2) + (r - sigma ^ 2 / 2) * Sqr(dt) / (2 * lamda * sigma)
    pm = 1 - 1 / (lamda ^ 2)
    pd = 1 - pu - pm
    For i = 0 To 2 * Nstep
      vvec(i) = Application.Max(S * (d ^ Nstep) * (u ^ i) - X, 0)
    Next i
    
    For j = Nstep - 1 To 0 Step -1
        For i = 0 To 2 * j
            vvec(i) = (pu * vvec(i + 2) + pm * vvec(i + 1) + pd * vvec(i)) / erdt
        Next i
    Next j
    TriCall = vvec(0)
End Function
```

类似的数据可以用于此函数，并得到相同的今日看涨期权价格。

![](img/505482_2_En_5_Figaa_HTML.png)

单元格`B12`中的函数等于：

$$ = {\text{TriCall}}\left( {{\text{B}}3,{\text{B}}4,{\text{B}}5,{\text{B}}6,{\text{B}}8,{\text{B}}7,{\text{B}}10,{\text{B}}9} \right) $$

### 5.9.3 比较期权定价效率

在本节中，我们希望比较这两种方法之间的效率。在下表中，我们列出了不同的步数 1,2,…,50。同时，我们列出了 Black-Scholes、CRR 二叉树和三叉树方法的结果。下图是结果。

![](img/505482_2_En_5_Figab_HTML.png)

为了更深入地观察结果，我们将结果绘制在图中。该图如下所示。

![](img/505482_2_En_5_Figac_HTML.png)

在我们增加步数之后，我们可以看到三叉树方法比 CRR 二叉树方法更快地收敛到 Black-Scholes 结果。

## 5.10 从雅虎财经获取期权价格

以下是获取可口可乐期权价格的 URL：

[`finance.yahoo.com/q/op?s=KO+Options`](http://finance.yahoo.com/q/op?s=KO+Options)

以下是获取家得宝期权价格的 URL：

[`finance.yahoo.com/q/op?s=HD+Options`](http://finance.yahoo.com/q/op?s=HD+Options)

以下是获取微软期权价格的 URL：

[`finance.yahoo.com/q/op?s=MSFT+Options`](http://finance.yahoo.com/q/op?s=MSFT+Options)。

## 5.11 总结



本文论证了为何 Microsoft Excel 是一款功能强大的应用程序，以及为何纽约市的金融行业非常重视精通 Microsoft Excel 的人才。Microsoft Excel 使业务用户能够快速创建强大的应用程序，而无需依赖信息技术部门。在 Microsoft Excel 出现之前，业务用户不得不严重依赖信息技术部门。依赖信息技术部门存在两个问题。第一个问题是，信息技术部门使用的工具导致开发时间较长。第二个问题是，信息技术部门不如业务用户熟悉业务流程。

同时，本文借助 Microsoft Excel 和决策树，以一种数学性较弱的方式演示了二项式期权模型。本文让读者通过研究由 Microsoft Excel 创建的关联决策树，更专注于概念本身。本文还证明了使用 Microsoft Excel 将读者从二项式期权模型的计算负担中解放出来。

本文还发布了创建二项式期权决策树的 Microsoft Excel VBA 代码。这使得有兴趣的人可以研究用于创建决策树的许多高级 Microsoft Excel VBA 编程概念。Microsoft Excel VBA 使用的一个主要计算机科学编程概念是递归编程。递归编程是指一个过程多次调用自身的思想。在过程内部，有语句来决定何时不再调用自身。

© 作者，经 Springer Nature Switzerland AG 独家许可，2023 年。J. Lee 等，《Excel VBA、Python 和 R 精要》[`doi.org/10.1007/978-3-031-14283-3_6`](https://doi.org/10.1007/978-3-031-14283-3_6)

# 6. 使用 Microsoft Excel 估算替代期权定价模型

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )(1)Center for PBBEF Research, Morris Plains, NJ, USA(2)National Tsing Hua University, Hsinchu, Taiwan(3)College of Finance, Takming University of Science and Technology, Taipei City, Taiwan(4)Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USAJohn Lee (Corresponding author)Email: johnleeexcelvba@gmail.comJow-Ran ChangEmail: jrchang@mx.nthu.edu.twLie-Jane KaoEmail: ljkao@gs.takming.edu.twCheng-Few LeeEmail: cflee@business.rutgers.edu

## 6.1 引言

本章展示了如何使用 Microsoft Excel 来估算(a)个股的 Black-Scholes 模型、(b)股票指数的 Black-Scholes 模型以及(c)货币的 Black-Scholes 模型的看涨期权和看跌期权。此外，我们将介绍如何使用 Excel 程序来估算美式期权。第 6.2 节介绍了个股的期权定价模型，第 6.3 节介绍了股票指数的期权定价模型，第 6.4 节介绍了货币的期权定价模型，第 6.5 节介绍了计算美式看涨期权的二元正态分布方法，第 6.6 节介绍了计算美式看涨期权的 Black 近似法，第 6.6 节介绍了当股息收益率已知时如何评估美式看涨期权，第 6.9 节总结了本章。附录 6.1 定义了二元正态概率密度函数，附录 6.2 提供了当股息支付已知时计算美式看涨期权的 Excel 程序。

## 6.2 个股的期权定价模型

个股的看涨期权公式可定义为

$$ C = SN(d_1 ) - Xe^{ - r(T)} N(d_2 ), $$

(6.1)其中

$$ d_1 = \frac{{\ln \left( \frac{S}{X} \right) + \left( {r + \frac{1}{2}\sigma² } \right)T}}{\sigma \sqrt T } $$

$$ d_2 = \frac{{\ln \left( \frac{S}{X} \right) + \left( {r - \frac{1}{2}\sigma² } \right)T}}{\sigma \sqrt T } = d_1 - \sigma \sqrt T $$

*C* =

看涨期权的价格。

*S* =

股票的当前价格。

*X* =

期权的执行价格。

*e* =

2.71828…

*r* =

短期利率（国库券利率）= R[*f*]*.*

*T* =

期权到期时间，以年为单位

*N(d*[*i*]*)* =

累积标准正态分布的值（i = 1,2）

σ² =

股票回报率的方差。

看跌期权公式可定义为

$$ P = Xe^{ - r(T)} N( - d_2 ) - SN( - d_1 ), $$

(6.2)其中

*P* =

看跌期权的价格。

其他符号已在公式(6.1)中定义。

假设 S = 42, X = 40, r = 0.1, σ = 0.2, T = 0.5。以下展示了如何设置 Microsoft Excel 来解决此问题：

![](img/505482_2_En_6_Fig1_HTML.png)

图 6.1

欧式看涨和看跌期权的输入参数和 Excel 函数

以下展示了 Microsoft Excel 中的问题答案：（图 6.2）

![](img/505482_2_En_6_Fig2_HTML.png)

图 6.2

图 6.1 中函数的计算结果。

从 Excel 输出中，我们发现看涨期权和看跌期权的价格分别为 4.76 美元和 0.81 美元。

## 6.3 股票指数的期权定价模型

股票指数的看涨期权公式可定义为

$$ C = Se^{ - q(T)} N(d_1 ) - Xe^{ - r(T)} N(d_2 ), $$

(6.3)其中

$$ d_1 = \frac{{\ln (S/X) + \left( {r - q + \frac{\sigma² }{2}} \right)(T)}}{\sigma \sqrt T } $$

$$ d_2 = \frac{{\ln (S/X) + \left( {r - q - \frac{\sigma² }{2}} \right)(T)}}{\sigma \sqrt T } = d_1 - \sigma \sqrt T $$

*q* =

股息收益率；

*S* =

指数的值；

*X* =

执行价格；

*r* =

短期利率（国库券利率）= R[f]；

*T* =

期权到期时间，以年为单位；

*N(d*[*i*]*)* =

累积标准正态分布的值（i = 1,2）；

σ² =

股票回报率的方差。

股票指数的看跌期权公式可定义为

$$ P = Xe^{ - r(T)} N( - d_2 ) - Se^{ - q(T)} N( - d_1 ), $$

(6.4)其中

*P* =

看跌期权的价格。

其他符号已在公式(6.3)中定义。

假设 S = 950, X = 900, r = 0.06, σ = 0.15, q = 0.03, T = 2/12。以下展示了如何设置 Microsoft Excel 来解决此问题：

![](img/505482_2_En_6_Fig3_HTML.png)

图 6.3

欧式看涨和看跌期权的输入参数和 Excel 函数

以下展示了 Microsoft Excel 中的问题答案：（图 6.4）。

![](img/505482_2_En_6_Fig4_HTML.png)

图 6.4



图 6.3 中函数的计算结果

从 Excel 输出中，我们发现看涨期权和看跌期权的价格分别为 $59.26 和 $5.01。

## 6.4 货币期权定价模型

货币看涨期权的公式可定义为
$$ C = Se^{ - r_f (T)} N(d_1 ) - Xe^{ - r(T)} N(d_2 ), $$
其中
$$ d_1 = \frac{{\ln (S/X) + \left( {r - r_f + \frac{\sigma² }{2}} \right)(T)}}{\sigma \sqrt T } $$
$$ d_2 = \frac{{\ln (S/X) + \left( {r - r_f - \frac{\sigma² }{2}} \right)(T)}}{\sigma \sqrt T } = d_1 - \sigma \sqrt T $$

`S` = 即期汇率；
`r` = 本国无风险利率；
`X` = 执行价格；
`T` = 期权到期时间，以年为单位；
`N(d[i])` = 累积标准正态分布值（i = 1,2）；
`σ` = 即期汇率的标准差。

货币看跌期权的公式可定义为
$$ P = Xe^{ - r(T)} N( - d_2 ) - Se^{ - r_f (T)} N( - d_1 ), $$
(6.5) 其中
`P` = 看跌期权的价格。

其他符号已在公式 (6.5) 中定义。

假设 `S` = 130，`X` = 125，`r` = 0.06，`r[f]` = 0.02，`σ` = 0.15，`T` = 4/12。以下展示了如何在 Microsoft Excel 中设置以解决此问题：
![图 6.5 欧式看涨和看跌期权的输入参数与 Excel 函数](img/505482_2_En_6_Fig5_HTML.png)

以下展示了在 Microsoft Excel 中的计算结果：（图 6.6）。
![图 6.6 图 6.5 中函数的计算结果](img/505482_2_En_6_Fig6_HTML.png)

从 Excel 输出中，我们发现看涨期权和看跌期权的价格分别为 $8.43 和 $1.82。

## 6.5 期货期权

Black (1976) 指出，股票的原始看涨期权公式可以很容易地修改用于期货看涨期权的定价。该公式为
$$ C\left( {T,F,\sigma² ,X,r} \right) = {\text{e}}^{ - rT} \left[ {FN\left( {d_1 } \right) - XN\left( {d_2 } \right)} \right], $$
(6.6)
$$ d_1 = \frac{{\ln \left( {F / X} \right) + \tfrac{1}{2}\sigma² T}}{\sigma \sqrt T }, $$
(6.7)
$$ d_2 = \frac{{\ln \left( {F / X} \right) - \tfrac{1}{2}\sigma² T}}{\sigma \sqrt T }. $$
(6.8)
在公式 (6.7) 中，`F` 现在表示当前期货价格。其他四个变量与之前相同——到期时间、标的期货价格的波动率、执行价格和无风险利率。请注意，公式 (6.7) 与公式 (6.1) 仅在一个方面不同：通过在原始公式 (6.1) 中用 ${\text{e}}^{ - rT} F$ 替换 `S`，即可得到公式 (6.7)。这成立是因为期货合约的投资为零，这导致公式 (6.8) 和 (6.9) 中的利率项消失。将 `F` = 42，`X` = 40，`r` = 0.1，`σ` = 0.2，`T-t` = 0.5，`d1` = 0.4157，`d2` = 0.2743 代入公式 (6.7)、(6.8) 和 (6.9)，得到以下 Excel 结果。
![图 6.7](img/505482_2_En_6_Figa_HTML.png)

## 6.6 使用二元正态分布方法计算美式看涨期权

参照 Lee 等人 (2013) 的第 19 章，对于支付股息且至少有一个已知股息的股票，其美式看涨期权的公式可定义为
$$ \begin{aligned} C(S,T,X) & = S^x [N_1 (b_1 ) + N_2 (a_1 , - b_1 ; - \sqrt {t/T} )] \\ & \quad - Xe^{ - rt} [N_1 (b_2 )e^{r(T - t)} + N_2 (a_2 , - b_2 ; - \sqrt {t/T} )] \\ & \quad + De^{ - rt} N_1 (b_2 ), \\ \end{aligned} $$
(6.9) 其中
$$ a1 = \frac{{\ln \left( {\frac{S^x }{X}} \right) + \left( {r + \frac{1}{2}\sigma² } \right)T}}{\sigma \sqrt T },a2 = a1 - \sigma \sqrt T $$
(6.10)
$$ b1 = \frac{{\ln \left( {\frac{S^x }{{S_t^* }}} \right) + \left( {r + \frac{1}{2}\sigma² } \right)t}}{\sigma \sqrt t },b2 = b1 - \sigma \sqrt t $$
(6.11)
$$ S^x = S - De^{ - rT} , $$
(6.12)

`S^x` 代表经调整的股票净价，即当前股价减去承诺股息（`D`）的现值；`t` 代表股息支付的时间。

${S}_{t}^{*}$ 是除息后的股票价格，满足
$$ C(S_t^* ,T - t) = S_t^* + D - X. $$

`N1` 和 `N2` 均表示累积一元正态密度函数。`N2` 是累积二元正态密度函数，其积分上限为 `a` 和 `b`，相关系数为 $\rho = - \sqrt {t/T}$。

如果我们想计算美式期权的看涨期权价值，我们需要首先计算 `a[1]` 和 `b[1]`。为了计算 `a[1]` 和 `b[1]`，我们需要先计算 `S^x` 和 ${S}_{t}^{*}$。`S^x` 的计算可在公式 6.9 中找到。以下将通过 Lee 等人 (2013) 第 19 章的示例来解释该计算。

一个执行价格为 $48 的美式看涨期权，到期时间为 90 天。假设年无风险利率为 8%，标的资产价格为 $50，股票回报率的标准差为 20%，且股票恰好在 50 天后支付 $2 的股息。(a) 欧式看涨期权的价值是多少？(b) 能否预测提前执行价格？(c) 美式看涨期权的价值是多少？

1.  (a) 承诺股息现值的当前股票净价为
$$ S^x = 50 - 2e^{ - 0.08({\raise0.7ex\hbox{${50}$} \!\mathord{\left/ {\vphantom {{50} {365}}}\right.\kern-0pt}\!\lower0.7ex\hbox{${365}$}})} = 48.0218. $$



欧式看涨期权的价值可以计算为
$$ C = (48.0218)N(d_1 ) - 48e^{ - 0.08({\raise0.7ex\hbox{${90}$} \!\mathord{\left/ {\vphantom {{90} {365}}}\right.\kern-0pt}\!\lower0.7ex\hbox{${365}$}})} N(d_2 ), $$
其中
$$ \begin{aligned} & d_1 = \frac{[\ln (48.208/48) + (0.08 + 0.5(0.20)² )(90/365)]}{{.20\sqrt {90/365} }} = 0.25285 \\ & d_2 = 0.292 - 0.0993 = 0.15354\. \\ \end{aligned} $$
根据标准正态分布表，我们得到
$$ \begin{aligned} & N(0.25285) = 0.5 + .3438 = 0.599809 \\ & N(0.15354) = 0.5 + .3186 = 0.561014\. \\ \end{aligned} $$
因此，欧式看涨期权的价值为
$$ C = (48.516)(0.599809) - 48(0.980)(0.561014) = 2.40123\. $$

1.  (b) 将行权推迟至到期日所能获得的利息收入的现值为
$$ X(1 - e^{ - r(T - t)} ) = 48(1 - e^{ - 0.08(90 - 50)/365} ) = 48(1 - 0.991) = 0.432\. $$

由于 `d` = 2 > 0.432，因此，提前行权并未被排除。

1.  (c) 美式看涨期权的价值现在计算为
$$ \begin{aligned} & C = 48.208[N_1 (b_1 ) + N_2 (a_1 , - b_1 ;\sqrt {{{50} / {90}}} )] \\ & \quad - 48e^{ - 0.08(90/365)} [N_1 (b_2 )e^{ - 0.08(40/365)} + N_2 (a_2 , - b_2 ; - \sqrt {50/90} )] \\ & \quad + 2e^{ - 0.08(50/365)} N_1 (b_2 ) \\ \end{aligned} $$
(6.13)

由于 `b_1` 和 `b_2` 都取决于临界除息股票价格 `S_t^*`，该价格可通过以下公式确定
$$ C(S_t^* ,40/365;48) = S_t^* + 2 - 48\. $$
通过试错法，我们发现 `S_t^*` = 46.9641。用于计算此值的 Excel 程序见图 6.7。

![S_t^*（临界除息股票价格）的计算](img/505482_2_En_6_Fig7a_HTML.png)
![S_t^*（临界除息股票价格）的计算](img/505482_2_En_6_Fig7b_HTML.png)

图 6.7

`S_t^*`（临界除息股票价格）的计算

将 `S^(*x)` = 48.208、`X` = $48 和 `S[t]^*` 代入公式 (6.8) 和 (6.9)，我们可以计算 `a[1]`、`a[2]`、`b[1]` 和 `b[2]`：
$$ \begin{aligned} & a_1 = d_1 = 0.25285\. \\ & a_2 = d_2 = 0.15354\. \\ \end{aligned} $$
$$ \begin{aligned} & b_1 = \frac{{\ln \left( {\frac{48.208}{{46.9641}}} \right) + \left( {0.08 + \frac{0.2² }{2}} \right)\left( {\frac{50}{{365}}} \right)}}{{(.20)\sqrt {{{50} / {365}}} }} = 0.4859\. \\ & b_2 = 0.485931 - 0.074023 = 0.4119\. \\ \end{aligned} $$

此外，我们还知道 `\rho = - \sqrt {{{50} / {90}}}` = -0.7454。

根据上述信息，我们现在计算相关的正态概率如下：
$$ \begin{aligned} & N_1 \left( {b_1 } \right) = N_1 (0.4859) = 0.6865 \\ & N_1 \left( {b_2 } \right) = N_1 (0.7454) = 0.6598\. \\ \end{aligned} $$

根据公式 (6.A2)，我们现在计算 `N2` 和 `N[2] (0.15354, −0.4119; −0.7454)` 的值如下：

由于两个累积二元正态密度函数的 `abρ` > 0，我们可以使用公式 `N2 (a, b;ρ) = N[2] (a,0;ρ[ab]) + N2 -δ` 来计算两个 `N2` 的值如下：
$$ \rho_{ab} = \frac{( - 0.7454)(0.25285) + 0.4859}{{\sqrt {(0.25285)² - 2(0.7454)(0.25285)( - 0.4859) + (0.4859)² } }} = 0.87002 $$
$$ \rho_{ba} = \frac{( - 0.7454)( - 0.4859) - 0.25285}{{\sqrt {(0.25285)² - 2(0.7454)(0.25285)( - 0.4859) + (0.4859)² } }} = - 0.31979 $$
$$ \delta = (1 - (1)( - 1))/4 = 1/2 $$
$$ \begin{aligned} & {\text{N}}_2 (0.292, - 0.4859 - 0.7454) = {\text{N}}_2 (0.292,0.0844) + {\text{N}}_2 ( - 0.5377,0.0656) - 0.5 = {\text{N}}_1 (0) + \\ & {\text{N}}_1 ( - 0.5377) - \Phi ( - 0.292,0; - 0.0844) - \Phi ( - 0.5377,0; - 0.0656) - 0.5 = 0.07525 \\ \end{aligned} $$
使用附录 6.2 中提供的 Microsoft Excel 程序，我们得到
$$ {\text{N}}_2 (0.1927, - 0.4119; - 0.7454) = 0.06862\. $$

然后将相关信息代入公式 (6.11)，我们得到 `C`=$3.08238，所有相关结果见附录 6.2。

以下是 Microsoft Excel 运行二元正态分布方法计算美式看涨期权所需的 VBA 代码：
![VBA 代码 第 1 部分](img/505482_2_En_6_Figb_HTML.png)
![VBA 代码 第 2 部分](img/505482_2_En_6_Figc_HTML.png)

## 6.7 用于单次股息支付的美式期权的布莱克近似法

使用与二元正态分布（来自第 6.4 节）相同的数据，我们将展示如何使用布莱克近似法来计算美式期权的价值。第一步是计算股票价格减去股息的现值，然后计算 `d[1]` 和 `d[2]` 以计算到期时间 `T`（到期时间）的看涨期权价格。
$$ 2e^{ - 0.13699\left( {0.08} \right)} + 2e^{ - 0.24658\left( {0.08} \right)} = 0 = 1.9782\. $$

*   因此，期权价格可以使用布莱克-斯科尔斯公式计算，其中 `S[0]`=48.0218、`K` = 48、`r` = 0.08、`σ` = 0.2 和 `T` = 0.24658。我们有
$$ \begin{aligned} & {\text{d}}_1 = \frac{{\ln \left( {\frac{48.0218}{{48}}} \right) + \left( {0.08 + \frac{0.2² }{2}} \right)\left( {0.24658} \right)}}{{0.8\sqrt {0.24658} }} = 0.2529 \\ & d_1 = \frac{{\ln \left( {\frac{48.0218}{{48}}} \right) + \left( {0.08 - \frac{0.2² }{2}} \right)\left( {0.24658} \right)}}{{0.8\sqrt {0.24658} }} = 0.1535\. \\ \end{aligned} $$

*   我们可以从正态分布表中得到
$$ {\text{N}}\left( {d_1 } \right) = 0.5998, N\left( {d_2 } \right) = 0.5610\. $$

*   看涨期权价格为
$$ 48.0218\left( {0.5998} \right) - 48e^{ - 0.08\left( {0.24658} \right)} \left( {0.5610} \right) = \$ 2.40\. $$



然后，你使用当前股价计算在时间 `t`（股息支付时）的看涨期权价格。

$$
\begin{aligned}
& {\text{d}}_1 = \frac{{\ln \left( {\frac{50}{{48}}} \right) + \left( {0.08 + \frac{0.2² }{2}} \right)\left( {0.13699} \right)}}{{0.8\sqrt {0.13699} }} = 0.7365 \\
& d_1 = \frac{{\ln \left( {\frac{50}{{48}}} \right) + \left( {0.08 - \frac{0.2² }{2}} \right)\left( {0.13699} \right)}}{{0.8\sqrt {0.13699} }} = 0.6625.
\end{aligned}
$$

*   我们可以从正态分布表中得到：
    $$
    {\text{N}}\left( {d_1 } \right) = 0.7693, N\left( {d_2 } \right) = 0.7462.
    $$

*   看涨期权价格为：
    $$
    50\left( {0.7693} \right) - 48e^{ - 0.08\left( {0.24658} \right)} \left( {0.7462} \right) = \$ 3.04.
    $$

比较两个看涨期权价值中较大的一个，将显示是等待至到期日还是在股息支付时行权更值得。
$$
\$ 3.04 > \$ 2.40.
$$

![](img/505482_2_En_6_Figd_HTML.png)
![](img/505482_2_En_6_Fige_HTML.png)
![](img/505482_2_En_6_Figf_HTML.png)

## 6.8 已知股息收益率的美式看涨期权

第 6.5 节和第 6.6 节讨论了当股息支付金额已知时的美式期权估值过程。在本节中，我们将讨论当已知股息收益率而非股息支付金额时的美式期权估值。

遵循约翰·赫尔（John Hull）所著《期权、期货及其他衍生品（第九版）》中的技术说明第 8 号*，我们使用以下程序来计算美式看涨期权的价值。赫尔方法源自巴罗内-阿德西和惠利（Barone-Adesi and Whaley, 1987）。用我们的话说，赫尔用股票期权模型替代了巴罗内-阿德西和惠利的商品期权模型。他们使用二次近似法来获得美式期权的解析近似解。

### 6.8.1 理论与方法

考虑一个基于提供等于 `q` 的股息收益率的股票的期权。时间 `t` 的欧式看涨期权价格将表示为 `c(S, t)`，其中 `S` 是股票价格，相应的美式看涨期权将表示为 `C(S, t)`。美式期权与欧式期权之间的关系可以表示为：

$$
{\text{C}}\left( {{\text{S}},{\text{t}}} \right) = \left\{ {\begin{array}{*{20}c} {{\text{c}}\left( {{\text{S}},{\text{t}}} \right) + {\text{A}}_2 \left( {\frac{{\text{S}}}{{{\text{S}}^{*} }}} \right)^{{\upgamma }_2 } } & {{\text{当}}\;{\text{S}} < {\text{S}}^{*} } \\ {{\text{S}} - {\text{K}}} & {{\text{当}}\;{\text{S}} \ge {\text{S}}^{*} } \\ \end{array} } \right.,
$$

其中

$$
{\text{A}}_2 = \frac{{{\text{S}}^{*} }}{{\rm{\gamma }_2 }}\left\{ {1 - {\text{e}}^{ - {\text{q}}\left( {{\text{T}} - {\text{t}}} \right)} {\text{N}}\left[ {{\text{d}}_1 \left( {{\text{S}}^{*} } \right)} \right]} \right\}
$$

$$
\rm{\gamma }_2 = \left[ { - \left( {\rm{\beta } - 1} \right) + \sqrt {\left( {\rm{\beta } - 1} \right)² + \frac{{4\rm{\alpha }}}{{\text{h}}}} } \right]/2
$$

$$
{\text{d}}_1 = \frac{{\ln \left( {\frac{{\text{S}}}{{\text{K}}}} \right) + \left( {{\text{r}} - {\text{q}} + \frac{{\rm{\sigma }² }}{2}} \right)\left( {{\text{T}} - {\text{t}}} \right)}}{{\rm{\sigma }\sqrt {{\text{T}} - {\text{t}}} }}
$$

$$
\rm{\alpha } = \frac{{2{\text{r}}}}{{\rm{\sigma }² }}
$$

$$
\rm{\beta } = \frac{{2\left( {{\text{r}} - {\text{q}}} \right)}}{{\rm{\sigma }² }}
$$

$$
{\text{h}} = 1 - {\text{e}}^{ - {\text{r}}\left( {{\text{T}} - {\text{t}}} \right)}
$$

为了找到临界股票价格 `S*`，需要求解：

$$
{\text{S}}^{*} - {\text{K}} = {\text{c}}\left( {{\text{S}}^{*} ,{\text{t}}} \right) + \frac{{{\text{S}}^{*} }}{{\rm{\gamma }_2 }}\left\{ {1 - {\text{e}}^{ - {\text{q}}\left( {{\text{T}} - {\text{t}}} \right)} {\text{N}}\left[ {{\text{d}}_1 \left( {{\text{S}}^{*} } \right)} \right]} \right\}.
$$

由于这无法直接求解，必须开发一个迭代过程。

### 6.8.2 已知股息收益率时计算美式期权的 VBA 程序

我们可以使用 Excel 的单变量求解工具来开发迭代过程。我们将单元格 `F7` 设置为零，通过改变单元格 `B3` 来找到 `S*`。单元格 `F7` 中的函数是：

$$
= {\text{B}}12 + \left( {1 - {\text{EXP}}\left( { - {\text{B}}6{\text{*B}}8} \right){\text{*NORMSDIST}}\left( {{\text{B}}9} \right)} \right){*}\frac{{{\text{B}}3}}{{{\text{F}}6}} - {\text{B}}3 + {\text{B}}4.
$$

完成迭代过程后，结果显示 `S*` 等于 44.82072。

![](img/505482_2_En_6_Figg_HTML.png)

在得到 `S*` 之后，我们可以计算当 `S` 等于 42 时（在单元格 `B15` 中）的美式看涨期权价值。在单元格 `H9` 中计算美式看涨期权的函数是：

$$
= {\text{IF}}\left( {{\text{B}}15 < {\text{B}}3,{\text{ B}}24 + {\text{F}}8{*}\left( {\frac{{{\text{B}}15}}{{{\text{B}}3}}} \right)^{{\text{F}}6} ,{\text{B}}15 - {\text{B}}4} \right).
$$

![](img/505482_2_En_6_Figh_HTML.png)

除了单变量求解工具，我们也可以编写一个用户自定义函数来计算这个美式看涨期权的价值。VBA 函数如下：




`Function AmericanCall(S, X, r, q, T, sigma, a, b)`
`' 通过二分法估算隐含波动率`
`' 使用 BSCall 函数`
`Dim yb, ya, c, yc, alpha, beta, h, gamma2, d1, A2, Sa`
`alpha = 2 * r / sigma ^ 2`
`beta = 2 * (r - q) / sigma ^ 2`
`h = 1 - Exp(-r * T)`
`gamma2 = (-(beta - 1) + Sqr((beta - 1) ^ 2 + 4 * alpha / h)) / 2`
`d1 = (Log(b / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))`
`yb = BSCall(b, X, r, q, T, sigma) + (1 - Exp(-q * T) * Application.NormSDist(d1)) * b / gamma2 - b + X`
`d1 = (Log(a / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))`
`ya = BSCall(a, X, r, q, T, sigma) + (1 - Exp(-q * T) * Application.NormSDist(d1)) * a / gamma2 - a + X`
`If yb * ya > 0 Then`
`  BSIVBisection = CVErr(xlErrValue)`
`Else`
`   Do While Abs(a - b) > 0.000000001`
`     c = (a + b) / 2`
`     d1 = (Log(c / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))`
`     yc = BSCall(c, X, r, q, T, sigma) + (1 - Exp(-q * T) * Application.NormSDist(d1)) * c / gamma2 - c + X`
`     d1 = (Log(a / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))`
`     ya = BSCall(a, X, r, q, T, sigma) + (1 - Exp(-q * T) * Application.NormSDist(d1)) * a / gamma2 - a + X`
`     If ya * yc < 0 Then`
`        b = c`
`     Else`
`        a = c`
`     End If`
`   Loop`
`   Sa = (a + b) / 2`
`End If`
`d1 = (Log(Sa / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))`
`A2 = (Sa / gamma2) * (1 - Exp(-q * T) * Application.NormSDist(d1))`
`If S < Sa Then`
`   AmericanCall = BSCall(S, X, r, q, T, sigma) + A2 * (S / Sa) ^ gamma2`
`Else`
`   AmericanCall = S - X`
`End If`
`End Function`

单元格 I9 中的函数为
![$$ = {\text{AmericanCall}}\left( {{\text{B}}15,{\text{ B}}4,{\text{B}}5,{\text{ B}}6,{\text{B}}8,{\text{B}}7,{ }0.0001,{ }1000} \right). $$](img/505482_2_En_6_Chapter_TeX_Equap.png)

将参数代入单元格 I9 的函数后，其结果与单元格 H9 中通过单变量求解计算的美式看涨期权价值相似。
![](img/505482_2_En_6_Figi_HTML.png)

## 6.9 总结

本章展示了如何使用 Microsoft Excel 来估算 (a) 个股的 Black–Scholes 模型、(b) 股票指数的 Black–Scholes 模型以及 (c) 货币的 Black–Scholes 模型下的欧式看涨和看跌期权。此外，我们还讨论了在已知股息支付或股息收益率的情况下，评估美式看涨期权的替代方法。

© 作者，经 Springer Nature Switzerland AG 2023 独家许可。J. Lee 等。《Excel VBA、Python 和 R 精要》[`doi.org/10.1007/978-3-031-14283-3_7`](https://doi.org/10.1007/978-3-031-14283-3_7)

# 7. 估算隐含方差的替代方法

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) 和 Cheng-Few Lee^(4  )

(1)Center for PBBEF Research, Morris Plains, NJ, USA
(2)National Tsing Hua University, Hsinchu, Taiwan
(3)College of Finance, Takming University of Science and Technology, Taipei City, Taiwan
(4)Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USA

John Lee (通讯作者)
Email: johnleeexcelvba@gmail.com
Jow-Ran Chang
Email: jrchang@mx.nthu.edu.tw
Lie-Jane Kao
Email: ljkao@gs.takming.edu.tw
Cheng-Few Lee
Email: cflee@business.rutgers.edu

## 7.1 引言

在本章中，我们将介绍如何使用 Excel 估算隐含波动率。首先，我们使用近似线性函数来推导 Black–Merton–Scholes 模型所隐含的波动率。其次，我们使用非线性方法，包括单变量求解和二分法，来计算隐含波动率。第三，我们演示如何使用 IBM 数据获得波动率微笑。第四，我们介绍常弹性波动率（CEV）模型，并使用二分法计算 CEV 模型的隐含波动率。最后，我们计算一只股票的 52 周历史波动率。我们使用了 Excel 函数 `webserivce` 来获取 52 周的历史股价。

本章分为以下几个部分。在第 7.2 节中，我们使用 Excel 通过 Black–Scholes 期权定价模型估算隐含方差。在第 7.3 节中，我们讨论波动率微笑，在第 7.4 节中，我们使用 Excel 通过 CEV 模型估算隐含方差。第 7.5 节探讨了 web service Excel 函数。在第 7.6 节中，我们探讨了获取特定日期的股票价格。在第 7.7 节中，我们探讨了计算的节假日列表，在第 7.8 节中，我们计算历史波动率。最后，在第 7.9 节中，我们对本章进行总结。

## 7.2 使用 Black–Scholes 期权定价模型估算隐含方差的 Excel 程序

### 7.2.1 Black、Scholes 和 Merton 模型

在 Black 和 Scholes (1973) 以及 d’Merton 和 Robert (1973) 开发的经典期权定价中，股票欧式看涨期权的价值表述为

![$$\mathrm{c}=\mathrm{S}{e}^{-qT}N\left(d\right)+X{e}^{-rT}N(d-\sigma \sqrt{T})$$](img/505482_2_En_7_Chapter_TeX_Equa.png)

![$$\mathrm{d}=\frac{\mathrm{ln}\left(\frac{S}{X}\right)+\left(r-q+\frac{{\sigma }^{2}}{2}\right)T}{\sigma \sqrt{T}}$$](img/505482_2_En_7_Chapter_TeX_Equb.png)

其中，股票价格、执行价格、利率、股息收益率和期权到期时间分别用 `S`、`K`、`r`、`q` 和 `T` 表示。股票对数价格的瞬时标准差由 ![$$\upsigma $$](img/505482_2_En_7_Chapter_TeX_IEq1.png) 表示，`N(.)` 是标准正态分布函数。如果我们能获得模型中的参数，就可以计算期权价格。电子表格中的 Black–Scholes 公式如下所示：
![](img/505482_2_En_7_Figa_HTML.png)

对于股票的看涨期权，单元格 `B12` 中的 Black–Scholes 公式为

![$$=\mathrm{B}3\,*\,\mathrm{EXP}\left(-\mathrm{B}6\,*\,\mathrm{B}8\right)\,*\,\mathrm{NORMSDIST}\left(\mathrm{B}9\right)-\mathrm{B}4\,*\,\mathrm{EXP}\left(-\mathrm{B}5\,*\,\mathrm{B}8\right)\,*\,\mathrm{NORMSDIST}\left(\mathrm{B}10\right),$$](img/505482_2_En_7_Chapter_TeX_Equc.png)

其中 `NORMSDIST` 处理标准正态分布的累积分布函数。

使用 Black 和 Scholes 公式编写一个函数来为看涨期权定价很容易。VBA 函数程序如下：
![](img/505482_2_En_7_Figb_HTML.png)

如果我们使用此函数进行计算，只需将参数放入函数中即可。我们就能得到结果。无需再次编写 Black 和 Scholes 公式。如下所示：
![](img/505482_2_En_7_Figc_HTML.png)

单元格 `C12` 中的用户自定义 VBA 函数为

![$$=\mathrm{BSCall}\left(\mathrm{B}3,\mathrm{B}4,\mathrm{B}5,\mathrm{B}6,\mathrm{B}8,\mathrm{B}7\right).$$](img/505482_2_En_7_Chapter_TeX_Equd.png)

单元格 `C12` 中的看涨期权价值为 `5.00`，这与电子表格计算的 `B12` 相等。

### 7.2.2 用于隐含波动率的近似线性函数




除对数股票价格标准差外，所有模型参数均可直接从市场数据中观测获得。这使得我们可以通过对公式 (7.1) 进行反向求解，获得基于市场的股票未来价格波动率估计，从而得出隐含波动率。

遗憾的是，公式 (7.1) 没有封闭形式的解来直接求得隐含标准差。我们必须求解一个非线性方程。Corrado 和 Miller (1996) 提出了一个解析公式，用于近似计算隐含波动率。他们首先将 `N(z)` 近似为一个线性函数：

$$
\mathrm{N}\left(\mathrm{z}\right)=\frac{1}{2}+\frac{1}{\sqrt{2\pi }}\left(z-\frac{{z}^{3}}{6}+\frac{{z}^{5}}{40}+\dots \right).
$$

将正态累积概率 `N(d)` 和 `N(d-σ√T)` 的展开式代入 Black–Scholes 看涨期权定价公式：

$$
\mathrm{c}=\mathrm{S}{e}^{-qT}\left(\frac{1}{2}+\frac{d}{\sqrt{2\pi }}\right)+X{e}^{-rT}\left(\frac{1}{2}+\frac{d-\sigma \sqrt{T}}{\sqrt{2\pi }}\right).
$$

在求解二次方程并进行一些近似处理后，我们可以得到：

$$
\upsigma = \frac{{\sqrt {2\pi /T} }}{M + K}\left( {c - \frac{M - K}{2} + \sqrt {\left( {c - \frac{M - K}{2}} \right)² - \frac{{\left( {M - K} \right)² }}{\pi }} } \right),
$$

其中 `M = Se^{-qT}` 且 `K = Xe^{-rT}`。

将 Corrado 和 Miller 的公式输入 Excel 工作表后，我们可以轻松获得隐含波动率的近似值。如下所示：

![](img/505482_2_En_7_Figd_HTML.png)

如果看涨期权的市场价格为 E12，则使用 Carrodo 和 Miller 公式（如 E6 所示）计算的隐含波动率近似值为：

$$
= ({\text{SQRT}}(2^{*} {\text{PI}}()/{\text{B}}8)/\left( {{\text{F}}3 + {\text{F}}4} \right))^{*} ({\text{F}}5 + {\text{SQRT}}({\text{F}}5^{ \wedge } 2 - \left( {{\text{F}}3 - {\text{F}}4} \right)^{ \wedge } 2/{\text{PI}}())).
$$

如果我们想编写一个函数来计算 Corrado 和 Miller 的隐含波动率，以下是 VBA 函数：

![](img/505482_2_En_7_Fige_HTML.png)

使用此函数，可以轻松计算隐含波动率的近似值。输出结果如下：

![](img/505482_2_En_7_Figf_HTML.png)

G6 中的 Corrado 和 Miller 隐含波动率公式为：

$$
= {\text{BSIVCM}}\left( {{\text{B}}3,{\text{B}}4,{\text{B}}5,{\text{B}}6,{\text{B}}8,{\text{F}}12} \right).
$$

G6 中的近似值为 0.3614，与 F6 相等。

### 7.2.3 隐含波动率的非线性方法

有两种非线性方法可用于计算隐含波动率。第一种是牛顿-拉弗森法。第二种是二分法。利用斜率来提高后续猜测的精度，这种方法被称为牛顿-拉弗森法。

#### 7.2.3.1 牛顿-拉弗森法

牛顿-拉弗森法是一种用于寻找非线性函数根的逐次逼近方法：

$$
\mathrm{x}:\mathrm{f}\left(\mathrm{x}\right)=0.
$$

单变量的牛顿-拉弗森法实现如下：

给定一个函数 `f(x)` 及其导数 `f’(x)`，我们从函数 `f` 的根的一个初始猜测值 `x[0]` 开始。该过程迭代进行：

$$
x_{n + 1} = x_n - \frac{{f\left( {x_n } \right)}}{{f^{\prime} \left( {x_n } \right)}}
$$

直到达到足够精确的值。为了使用牛顿-拉弗森法估计隐含波动率，我们需要 `f’(.)`，在期权定价模型中即为 Vega：

$$
{\text{v}} = \frac{{\partial {\text{C}}}}{\partial \upsigma } = {\text{Se}}^{ - {\text{qT}}} \sqrt T N^{\prime} \left( {d_1 } \right).
$$

单变量求解是 Excel 中的一个过程。它使用牛顿-拉弗森法来求解非线性方程的根。在下图中，我们将展示如何使用单变量求解过程来寻找隐含波动率。我们的普通期权的详细参数已列出（单元格 B3–B8）。假设观察到的看涨期权市场价值为 5.00。我们的工作是在单元格 B6 中选择一系列波动率估计值，直到单元格 B11 中的 BSM 看涨期权价值等于观察到的价格 5.00。这可以通过应用 Excel 菜单中数据部分的单变量求解命令来完成。

`[数据]` → `[模拟分析]` → `[单变量求解]`

![](img/505482_2_En_7_Figg_HTML.png)

在 `[单变量求解]` 对话框中输入以下数据：

设置单元格：`B12`

目标值：5.00

通过更改单元格：`$B$7`

![](img/505482_2_En_7_Figh_HTML.png)

按下确定按钮后，我们应该发现真实的隐含波动率为 36.3%。

![](img/505482_2_En_7_Figi_HTML.png)

我们可以发现 Corrado 和 Miller (1996) 的解析解 0.361，接近单变量求解的解 0.363。

![](img/505482_2_En_7_Figj_HTML.png)

#### 7.2.3.2 二分法

除了牛顿-拉弗森法，我们还有另一种方法来求解非线性方程的根。这就是二分法。从两个数 `a` 和 `b` 开始，其中 `a < b` 且 `f(a) * f(b) < 0`。如果我们计算 `f` 和中点 `c = (a + b)/2`，那么

1.  `f(c) = 0`，
2.  `f(a) * f(c) < 0`，或
3.  `f(c) * f(b) < 0`。

在看涨期权的例子中，`f(.) = BSCall(.)`——看涨期权的市场价格，而 `a`、`b` 和 `c` 是隐含波动率的候选值。

尽管这种方法比牛顿-拉弗森法稍慢，但当我们给出一个不好的初始值时，它不会像牛顿-拉弗森法那样失效。我们也可以创建一个函数，使用二分法来估计隐含波动率。VBA 函数如下所示：

![](img/505482_2_En_7_Figk_HTML.png)

当我们使用此函数估计隐含波动率时，结果如下所示：

![](img/505482_2_En_7_Figl_HTML.png)

H6 中的二分法隐含波动率公式为：

$$
=\mathrm{BSIVBisection}\left(\mathrm{B}3,\mathrm{B}4,\mathrm{B}5,\mathrm{B}6,\mathrm{B}8,\mathrm{F12,0.001,100}\right).
$$

使用二分法估计的隐含波动率 0.3625，比 Corrado 和 Miller 的近似值 0.3614 更接近牛顿-拉弗森法（单变量求解）的结果 0.3625。

#### 7.2.3.3 牛顿-拉弗森法与二分法的比较



在我们为牛顿-拉弗森方法编写用户自定义函数之前，我们需要一个用于普通看涨期权的 Vega 函数。以下是 Vega 的函数。

![](img/505482_2_En_7_Figm_HTML.png)

在下面的图中，我们可以在单元格 B15 中看到计算 Vega 的函数。

![$$ = {\text{BSCallVega}}\left( {{\text{B}}3,{\text{B}}4,{\text{B}}5,{\text{B}}6,{\text{B}}8,{\text{B}}7} \right). $$](img/505482_2_En_7_Chapter_TeX_Equn.png)

![](img/505482_2_En_7_Fign_HTML.png)

为了比较牛顿-拉弗森方法和二分法，我们必须编写一个牛顿-拉弗森的用户自定义函数。根据第 7.2.3.1 节的方法论，VBA 函数如下所示：

![](img/505482_2_En_7_Figo_HTML.png)

使用此函数，我们可以通过牛顿-拉弗森方法计算隐含波动率。

![](img/505482_2_En_7_Figp_HTML.png)

在单元格 E9 中，我们可以看到该函数是

![$$=\mathrm{BSIVNewton}\left(\mathrm{B}3,\mathrm{B}4,\mathrm{B}5,\mathrm{B}6,\mathrm{B}8,\mathrm{E12,0.5}\right).$$](img/505482_2_En_7_Chapter_TeX_Equo.png)

输出结果为 0.3625，与二分法的输出相等。最后一个输入值 0.5 是初始值。牛顿-拉弗森方法中最重要的输入是初始值。如果我们把初始值改为 0.01 或 5，会发现输出结果是#VALUE!。这是牛顿-拉弗森方法最大的问题。如果初始值不合适，我们将无法找到正确的结果。然而，如果我们使用一个合适的初始值，那么无论初始值是大是小，我们都能得到一个正确的解。下面的图展示了 F(σ) = Cbs-Cmarket。我们可以发现，在 F(σ) = 0 处存在一个单位解。

![](img/505482_2_En_7_Figq_HTML.png)

尽管二分法的初始值问题较少，但它仍然存在迭代次数过多的问题。我们计算了这两种方法的迭代次数和误差，并绘制了下面的图表：

![](img/505482_2_En_7_Figr_HTML.png)

![](img/505482_2_En_7_Figs_HTML.png)

我们可以发现，二分法需要 20 次迭代才能将误差降低到约 10^(–6)。然而，牛顿-拉弗森方法仅需四次迭代就能产生约 10^(–13)的误差。这个问题在过去可能发生，但如今的计算机效率更高。所以，我们现在不必太在意这个问题。

## 7.3 波动率微笑

波动率微笑的存在是由于 Black–Scholes 公式无法精确评估看涨或看跌期权的价值。主要原因是 Black–Scholes 公式假设每股股票价格服从对数正态分布。如果我们在期权定价公式中引入额外的分布参数，就可以得到恒定弹性波动率期权定价公式。该公式可以在本章的第 7.4 节中找到。Lee 等人（2004）表明，CEV 模型在评估看涨或看跌期权价值方面优于 Black–Scholes 模型。

期权的隐含波动率与其执行价格的关系图被称为*波动率微笑*。现在我们使用 IBM 的数据来展示波动率微笑。下表中列出的看涨期权数据可以在雅虎财经找到：[`​finance.​yahoo.​com/​q/​op?​s=​IBM&​date=​1450396800`](http://finance.yahoo.com/q/op?s=IBM&date=1450396800)。

我们使用到期日为 7 月 30 日的 IBM 期权合约。

![](img/505482_2_En_7_Figt_HTML.png)

然后我们使用上一节中的隐含波动率 Excel 程序，根据上表中列出的特定执行价格列表计算隐含波动率。

![](img/505482_2_En_7_Figu_HTML.png)

在此表中，有许多输入项，包括股息支付、当前每股股票价格、每股执行价格、无风险利率、股票波动率和到期时间。股息收益率是通过股息支付除以当前股票价格计算得出的。通过使用第 7.2 节讨论的不同方法，给定看涨期权的市场价格，我们可以使用 Corrado 和 Miller 公式以及二分法计算隐含波动率。在此示例中，我们使用$135 作为看涨期权的执行价格，对应的市场卖价为$4.85。这两种方法计算出的隐含波动率分别为 0.3399 和 0.3410。

现在我们使用不同的执行价格和对应的不同市场价格来计算隐含波动率。

![](img/505482_2_En_7_Figv_HTML.png)

在上面的 Excel 表中，我们使用二分法计算了对应不同执行价格的隐含波动率。然后通过绘制隐含波动率，我们可以得到上面给出的波动率微笑。

## 7.4 使用 CEV 模型估计隐含方差的 Excel 程序

为了在 CEV 模型下为欧式期权定价，我们需要一个非中心卡方分布。下图显示了非中心参数δ = 0, 2, 4, 6 时，自由度为 5 的非中心卡方分布的图表。

![](img/505482_2_En_7_Figw_HTML.png)

根据本章的理论，我们可以写出 CEV 模型下的看涨期权价格。下图展示了如何实现：

![](img/505482_2_En_7_Figx_HTML.png)

因此，B14 中的 CEV 看涨期权公式为

![$$ \begin{array}{*{20}l} { = {\text{IF}}({\text{B}}9 &lt; 1,B3\,*\,EXP\left( { - B6*B8} \right)\,*\,\left( {1 - ncdchi\left( {B11,B12 + 2,B13} \right)} \right)} \hfill \\ {\quad \quad \quad \quad - {\text{B}}4\,*\,{\text{EXP}}\left( { - {\text{B}}5\,*\,{\text{B}}8} \right){\text{*ncdchi}}\left( {{\text{B}}13,{\text{B}}12,{\text{B}}11} \right),} \hfill \\ {\quad \quad {\text{B}}3\,*\,{\text{EXP}}\left( { - {\text{B}}6\,*\,{\text{B}}8} \right)\,{*}\,\left( {1 - {\text{ncdchi}}\left( {{\text{B}}13, - {\text{B}}12,{\text{B}}11} \right)} \right)} \hfill \\ {\quad \quad - {\text{B}}4\,*\,{\text{EXP}}\left( { - {\text{B}}5\,*\,{\text{B}}8} \right){\text{*ncdchi}}\left( {{\text{B}}11,2 - {\text{B}}12,{\text{B}}13} \right)).} \hfill \\ \end{array} $$](img/505482_2_En_7_Chapter_TeX_Equp.png)

`ncdchi`是非中心卡方累积分布函数。函数`IF`用于区分此公式的两个条件：0 < α < 1 和 α > 1。

我们可以编写一个函数来为 CEV 模型下的看涨期权定价。实现此功能的代码如下所示：

![](img/505482_2_En_7_Figy_HTML.png)

使用此函数来评估下面所示的看涨期权：

![](img/505482_2_En_7_Figz_HTML.png)

C14 中的 CEV 看涨期权公式为

![$$=\mathrm{CEVCall}\left(\mathrm{B}3,\mathrm{B}4,\mathrm{B}5,\mathrm{ B}6,\mathrm{ B}8,\mathrm{ B}7,\mathrm{ B}9\right).$$](img/505482_2_En_7_Chapter_TeX_Equq.png)

C14 中的 CEV 看涨期权价值等于 B14。

接下来，我们想使用单变量求解过程来计算隐含波动率。为此，我们可以参考下面的图：

设置单元格：B14

目标值：4

通过更改单元格：`$B$7`



按下“确定”按钮后，我们可以在`B7`单元格中获得 sigma 值。

![](img/505482_2_En_7_Figaa_HTML.png)

如果我们想计算股票收益率的隐含波动率，我们可以在下图的`B16`单元格中显示此结果。`B16`单元格中股票收益率隐含波动率的公式为

![$$ = {\text{B}}7\,*\, {\text{B}}3^{ \wedge } \left( {{\text{B}}9 - 1} \right). $$](img/505482_2_En_7_Chapter_TeX_Equr.png)

![](img/505482_2_En_7_Figab_HTML.png)

我们使用二分法编写一个函数来计算 CEV 模型的隐含波动率。以下代码可以完成此任务：

![](img/505482_2_En_7_Figac_HTML.png)

![](img/505482_2_En_7_Figacc_HTML.png)

在上述函数中输入参数后，我们可以得到 sigma 和股票收益率的隐含波动率。结果如下所示：

![](img/505482_2_En_7_Figad_HTML.png)

`C15`单元格中 CEV 模型 sigma 的公式为

![$$=\mathrm{CEVIVBisection}\left(\mathrm{B}3,\mathrm{ B}4,\mathrm{ B}5,\mathrm{ B}6,\mathrm{ B}8,\mathrm{ B}9,\mathrm{ F14,0.01,100}\right).$$](img/505482_2_En_7_Chapter_TeX_Equs.png)

`C15`单元格中的 sigma 值与通过单变量求解过程计算的`B7`单元格值相似。同样，我们可以计算`C16`单元格中的股票收益率波动率。`C16`单元格中的股票收益率波动率值也接近`B16`单元格的值。

## 7.5 WEBSERVICE 函数

URL 是两台计算机之间的请求和响应互联网协议。用户通过在互联网浏览器中输入 URL 来请求一个 URL，浏览器将响应该请求。例如，用户可以通过在浏览器中输入[`​www.​usatoday.​com/​`](http://www.usatoday.com/)来请求《今日美国》网站，浏览器将返回《今日美国》网站。大量信息会返回给用户。浏览器将返回大量文本和图形信息，并且浏览器会格式化文本和图形信息。

有些 URL 被构造为只返回数据。一个常见的做法是从 Yahoo.com 获取股票价格。以下 URL 将返回微软公司 2021 年 7 月 27 日的股票价格，

[`​query1.​finance.​yahoo.​com/​v7/​finance/​download/​MSFT?​period1=​1627344000&​period2=​1627430400&​interval=​1d&​events=​history&​includeAdjustedC​lose=​true`](https://query1.finance.yahoo.com/v7/finance/download/MSFT?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true)

以下 URL 将返回 IBM 的最新股票价格：

[`​query1.​finance.​yahoo.​com/​v7/​finance/​download/​IBM?​period1=​1627344000&​period2=​1627430400&​interval=​1d&​events=​history&​includeAdjustedC​lose=​true`](https://query1.finance.yahoo.com/v7/finance/download/IBM?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true)

以下 URL 将返回通用汽车的最新股票价格：

[`​query1.​finance.​yahoo.​com/​v7/​finance/​download/​GM?​period1=​1627344000&​period2=​1627430400&​interval=​1d&​events=​history&​includeAdjustedC​lose=​true`](https://query1.finance.yahoo.com/v7/finance/download/GM?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true)

以下 URL 将返回福特汽车的最新股票价格：

[`​query1.​finance.​yahoo.​com/​v7/​finance/​download/​F?​period1=​1627344000&​period2=​1627430400&​interval=​1d&​events=​history&​includeAdjustedC​lose=​true`](https://query1.finance.yahoo.com/v7/finance/download/F?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true)

对于时间段，URL 使用 EPOCH 时间。URL [`​www.​epochconverter.​com/​`](https://www.epochconverter.com/) 将 EPOCH 时间定义为

> 自 1970 年 1 月 1 日（UTC/GMT 午夜）以来经过的秒数，不包括闰秒（在 ISO 8601 中：1970-01-01T00:00:00Z）。从字面上讲，epoch 是 Unix 时间 0（1970 年 1 月 1 日午夜），但'epoch'通常用作 Unix 时间的同义词

URL [`​www.​epochconverter.​com/​`](https://www.epochconverter.com/) 有一个转换器，可以将 EPOCH 时间转换为常规时间。

![](img/505482_2_En_7_Figae_HTML.png)

需要注意的是，GMT 是伦敦时间。如上所示，要获得纽约市时间，您需要在夏令时期间将 GMT 减去 4 小时。在标准时间期间，您需要将 GMT 减去 5 小时。

URL [`​worldtimeapi.​org/​api/​timezone/​America/​New_​York.​txt`](http://worldtimeapi.org/api/timezone/America/New_York.txt) 指示偏移量应该是 4 小时还是 5 小时。

![](img/505482_2_En_7_Figaf_HTML.png)

用户可以使用 Excel 的`WEBSERVICE`函数来检索或使用此 URL 或 API。

![](img/505482_2_En_7_Figag_HTML.png)

使用`WEBSERVICE`函数检索结果后，需要执行单元格`D8`到`D11`中的步骤来获取 GMT 偏移量数字。单元格`D4`显示了偏移量数字。

将日期转换为`Epoch Time`的 Excel 公式如下所示：

![](img/505482_2_En_7_Figah_HTML.png)

## 7.6 检索特定日期的股票价格

MSFT 的雅虎财经 URL 以逗号分隔的列表形式返回数据。MSFT 在 2021 年 7 月 27 日的价格是倒数第二个数字，即 286.540009。

![](img/505482_2_En_7_Figai_HTML.png)

要检索这个数字需要复杂的 Excel 公式。相反，我们将创建一个自定义的 Excel VBA 函数来检索该数字。下面是一个自定义的 VBA 函数，用于从雅虎财经列表中返回特定的数据项。使此函数工作的最重要的事情之一是`SPLIT`命令。此命令将分隔列表转换为数组。在 VBA 中，数组是基于 0 的，这意味着第一个元素被视为 0 而不是 1。

![](img/505482_2_En_7_Figaj_HTML.png)

自定义函数的使用如下所示：

![](img/505482_2_En_7_Figak_HTML.png)

下面给出了`webservice`和`fun_YahoFinance`函数更复杂的用法。用户可以更改单元格`C3`和`C4`中的开始和结束日期，以获取不同日期的价格。

![](img/505482_2_En_7_Figal_HTML.png)

## 7.7 计算的节假日列表

![](img/505482_2_En_7_Figam_HTML.png)

金融计算通常需要考虑节假日。上图给出了 2021 年的节假日列表，该列表是使用 Excel 函数动态计算的。每个节假日的计算方法如下所示：

![](img/505482_2_En_7_Figan_HTML.png)

## 7.8 计算历史波动率

获取波动率值的另一种方法是计算历史波动率。这需要付出很多努力，因为获取特定每一天的股票历史价格非常费力。我们将使用我们的自定义 Excel 函数`fun_YahooFinance`以及上面讨论的概念来解决这个问题。

![](img/505482_2_En_7_Figao_HTML.png)

上图是一个计算任何股票 52 周历史方差的电子表格。该电子表格有三个输入值。这三个输入值是“股票代码”、“年份”和“开始日期”。在计算历史方差时，我们必须考虑节假日，因为节假日没有股票价格。“年份”输入由`P`到`S`列中的计算日历使用。



电子表格的公式如下所示：
![](img/505482_2_En_7_Figap_HTML.png)
日期列中的每一行都比前一行早 7 天。在单元格`H13`中，日期应为 2015 年 9 月 7 日。在 2021 年，`S`列的假日日历显示 2021 年 7 月 4 日是一个周日的假日。交易的假日规则是，如果假日落在周日，则假日向前推 1 天；这使得 2021 年 7 月 5 日成为一个交易假日。因此，没有股票价格。因此，我们必须将日期向前推 1 天至 2021 年 7 月 6 日。日期的向前推移在`K`列中完成。
![](img/505482_2_En_7_Figaq_HTML.png)

## 7.9 总结

在布莱克-斯科尔斯公式的输入变量中，只有波动率无法直接测量。如果我们使用期权的市场价格，我们可以估算出期权市场价格所隐含的波动率。在本章中，我们介绍了科拉多和米勒的近似方法来估算隐含波动率。接下来，我们使用 Excel 的单变量求解功能，基于牛顿-拉夫森方法来求解非线性方程的根。我们应用了一个 VBA 函数，通过二分法来计算隐含波动率。

我们还计算了一只股票的 52 周波动率。这是一项非常困难的任务，因为获取所有 52 周的股票价格非常耗费人力。更困难的是，我们必须考虑假日因素。我们演示了如何使用 Excel 的`webservice`函数从雅虎财经获取股票价格。

我们还展示了用于动态计算任何特定年份假日的 Excel 公式。

脚注 123© 作者，根据 Springer Nature Switzerland AG 2023 的独家许可 J. Lee 等著《Excel VBA、Python 和 R 精要》[`doi.org/10.1007/978-3-031-14283-3_8`](https://doi.org/10.1007/978-3-031-14283-3_8)

# 8. 希腊字母与投资组合保险

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )(1)Center for PBBEF Research, Morris Plains, NJ, USA(2)National Tsing Hua University, Hsinchu, Taiwan(3)College of Finance, Takming University of Science and Technology, Taipei City, Taiwan(4)Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USAJohn Lee (Corresponding author)Email: johnleeexcelvba@gmail.comJow-Ran ChangEmail: jrchang@mx.nthu.edu.twLie-Jane KaoEmail: ljkao@gs.takming.edu.twCheng-Few LeeEmail: cflee@business.rutgers.edu

## 8.1 引言

在第 26 章中，我们讨论了看涨期权价值如何受每股股价、每股行权价、期权合同期限、无风险利率以及股票收益率波动率的影响。在本章中，我们将从数学上分析这些关系。这些数学关系的一部分被金融专业人士称为“希腊字母”。在此，我们专门推导了无股息股票和支付股息股票的看涨（看跌）期权的希腊字母。我们将提供一些例子来解释这些希腊字母的应用。第 8.1 节至 8.5 节分别讨论了 Delta、Theta、Gamma、Vega 和 Rho 的公式、Excel 函数及其应用。第 8.6 节推导了股票期权对其行权价的偏导数。第 8.7 节描述了 Delta、Theta 和 Gamma 之间的关系，以及它们在 Delta 中性投资组合中的含义。第 8.8 节介绍了一个投资组合保险的例子。最后，在第 8.9 节，我们对本章进行了总结和结论。

## 8.2 Delta

期权的 Delta，`Δ`，定义为期权价格相对于标的资产价格变化率的变化率：
```
Δ = ∂Π / ∂S
```
其中`Π`是期权价格，`S`是标的资产价格。接下来，我们展示不同类型股票期权的 Delta 推导过程。

### 8.2.1 不同类型股票期权的 Delta 公式



根据布莱克-斯科尔斯期权定价模型，我们知道无股息股票的看涨期权价格可以表示为
$$ C_{t} = S_{t} N\left( {d_{1} } \right) - Xe^{ - r\tau } N\left( {d_{2} } \right), $$
无股息股票的看跌期权价格可以表示为
$$ {\text{P}}_{{\text{t}}} = {\text{Xe}}^{{ - {\text{r}}\uptau }} {\text{N}}\left( { - {\text{d}}_{2} } \right) - {\text{S}}_{{\text{t}}} {\text{N}}\left( { - {\text{d}}_{1} } \right), $$
其中
$$ d_{1} = \frac{{\ln \left( {\frac{{S_{t} }}{X}} \right) + \left( {r + \frac{{\sigma_{s}^{2} }}{2}} \right)\tau }}{{\sigma_{s} \sqrt \tau }}, $$
$$ {\text{d}}_{2} = \frac{{{\text{ln}}\left( {\frac{{{\text{S}}_{{\text{t}}} }}{{\text{X}}}} \right) + \left( {{\text{r}} - \frac{{\upsigma _{{\text{s}}}^{2} }}{2}} \right)\uptau }}{{\upsigma _{{\text{s}}} \sqrt\uptau }} = {\text{d}}_{1} -\upsigma _{{\text{s}}} \sqrt\uptau , $$
$$ \tau = T - t, $$
$$N\left( \cdot \right)$$ 是标准正态分布的累积密度函数。
$$ N\left( {d_{1} } \right) = \int_{ - \infty }^{{d_{1} }} {f\left( u \right)du} = \int_{ - \infty }^{{d_{1} }} {\frac{1}{{\sqrt {2\pi } }}e^{{ - \frac{{u^{2} }}{2}}} du} $$
对于无股息股票的欧式看涨期权，Delta 可以表示为
$$ \Delta = {\text{N}}({\text{d}}_{1} ) $$
对于无股息股票的欧式看跌期权，Delta 可以表示为
$$ \Delta = {\text{N}}({\text{d}}_{1} ) - 1 $$
如果标的资产是支付股息的股票，其股息率为`q`，那么支付股息股票的欧式看涨期权和欧式看跌期权的布莱克-斯科尔斯定价公式分别为
$$ {\text{C}}_{{\text{t}}} = {\text{S}}_{{\text{t}}} {\text{e}}^{{ - {\text{q}}\uptau }} {\text{N}}\left( {{\text{d}}_{1} } \right) - {\text{Xe}}^{{ - {\text{r}}\uptau }} {\text{N}}\left( {{\text{d}}_{2} } \right), $$
和
$$ {\text{P}}_{{\text{t}}} = {\text{Xe}}^{{ - {\text{r}}\uptau }} {\text{N}}\left( { - {\text{d}}_{2} } \right) - {\text{S}}_{{\text{t}}} {\text{e}}^{{ - {\text{q}}\uptau }} {\text{N}}\left( { - {\text{d}}_{1} } \right), $$
其中
$$ {\text{d}}_{1} = \frac{{\ln \left( {\frac{{{\text{S}}_{{\text{t}}} }}{{\text{X}}}} \right) + \left( {{\text{r}} - {\text{q}} + \frac{{\upsigma _{{\text{s}}}^{2} }}{2}} \right)\uptau }}{{\upsigma _{{\text{s}}} \sqrt\uptau }}, $$
$$ {\text{d}}_{2} = \frac{{\ln \left( {\frac{{{\text{S}}_{{\text{t}}} }}{{\text{X}}}} \right) + \left( {{\text{r}} - {\text{q}} - \frac{{\upsigma _{{\text{s}}}^{2} }}{2}} \right)\uptau }}{{\upsigma _{{\text{s}}} \sqrt\uptau }} = {\text{d}}_{1} -\upsigma _{{\text{s}}} \sqrt\uptau , $$
对于支付股息股票的欧式看涨期权，Delta 可以表示为
$$ \Delta = {\text{e}}^{{ - {\text{q}}\uptau }} {\text{N}}({\text{d}}_{1} ). $$
对于支付股息股票的欧式看跌期权，Delta 可以表示为
$$ \Delta = {\text{e}}^{{ - {\text{q}}\uptau }} \left[ {{\text{N}}({\text{d}}_{1} ) - 1} \right]. $$

### 8.2.2 欧式看涨期权 Delta 的 Excel 函数

我们可以编写一个函数来计算看涨期权的 Delta。下面是 VBA 函数。
![](img/505482_2_En_8_Figa_HTML.png)
使用这个函数，我们可以在 Excel 中计算 Delta。
![](img/505482_2_En_8_Figb_HTML.png)
单元格 E3 中看涨期权 Delta 的公式为
$$ = {\text{BSCallDelta}}\left( {{\text{B}}3,{\text{B}}4,{\text{B}}5,{\text{B}}6,{\text{B}}8,{\text{B}}7} \right) $$

### 8.2.3 Delta 的应用

图 8.1 展示了看涨期权价格与其标的资产价格之间的关系。该看涨期权的 Delta 是对应于当前标的资产价格的 A 点处直线的斜率。
![](img/505482_2_En_8_Fig1_HTML.png)

图 8.1

看涨期权价格与其标的资产价格之间的关系

通过计算 Delta 比率，向客户出售期权的金融机构可以构建 Delta 中性头寸，以对冲标的资产价格变动的风险。假设当前股票价格为 100 美元，该股票的看涨期权价格为 10 美元，该看涨期权的当前 Delta 为 0.4。一家金融机构向其客户出售了 10 份看涨期权，因此客户有权在到期时购买 1,000 股股票。为了构建 Delta 对冲头寸，该金融机构应购买 0.4 × 1,000 = 400 股股票。如果股票价格上涨 1 美元，期权价格将上涨 0.40 美元。在这种情况下，该金融机构的股票头寸获利 400 美元（1 美元 × 400 股），而其期权头寸损失 400 美元（0.40 美元 × 1,000 股）。该金融机构的总收益为零。另一方面，如果股票价格下跌 1 美元，期权价格将下跌 0.40 美元。该金融机构的总收益也为零。

然而，期权价格与股票价格之间的关系并非线性的，因此 Delta 会随着股票价格的不同而变化。如果投资者希望保持其投资组合的 Delta 中性，他应该定期调整其对冲比率。他调整的频率越高，Delta 对冲的效果就越好。

图 8.2 展示了 Delta 变化对 Delta 对冲的影响。如果标的股票的价格等于 20 美元，那么仅使用 Delta 作为风险度量的投资者会认为其投资组合没有风险。然而，随着标的股票价格的变化（无论是上涨还是下跌），Delta 也会随之变化，因此他将不得不使用不同的 Delta 对冲。Delta 度量可以与其他风险度量相结合，以产生更好的风险度量。我们将在后续章节中进一步讨论。
![](img/505482_2_En_8_Fig2_HTML.png)

图 8.2

Delta 对冲的变化

## 8.3 Theta



期权的希腊字母 Theta，$\Theta$，定义为期权价格相对于时间流逝的变化率：
$$ \Theta = \frac{\partial \Pi }{{\partial {\text{t}}}}, $$
其中 $\Pi$ 是期权价格，$t$ 是时间流逝。

如果 $\uptau = {\text{T}} - {\text{t}}$，那么 Theta ($\Theta$) 也可以定义为负一乘以期权价格相对于到期时间的变化率。这种转换的推导简单直接：
$$ \Theta = \frac{\partial \Pi }{{\partial {\text{t}}}} = \frac{\partial \Pi }{{\partial\uptau }}\frac{{\partial\uptau }}{{\partial {\text{t}}}} = ( - 1)\frac{\partial \Pi }{{\partial\uptau }}, $$
其中 $\uptau = {\text{T}} - {\text{t}}$ 是到期时间。对于各类股票期权的 Theta 推导，我们使用关于到期时间的负微分定义。

### 8.3.1 不同种类股票期权的 Theta 公式

对于不支付股息股票的欧式看涨期权，Theta 可以写为
$$ \Theta = - \frac{{{\text{S}}_{{\text{t}}}\upsigma _{{\text{s}}} }}{{2\sqrt\uptau }} \cdot {\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right) - {\text{rX}} \cdot {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}\left( {{\text{d}}_{2} } \right). $$

对于不支付股息股票的欧式看跌期权，Theta 可以表示为
$$ \Theta = - \frac{{{\text{S}}_{{\text{t}}}\upsigma _{{\text{s}}} }}{{2\sqrt\uptau }} \cdot {\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right) + {\text{rX}} \cdot {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}\left( { - {\text{d}}_{2} } \right). $$

对于支付股息股票的欧式看涨期权，Theta 可以表示为
$$ \Theta = {\text{q}} \cdot {\text{S}}_{{\text{t}}} {\text{e}}^{{ - {\text{q}}\uptau }} {\text{N}}\left( {{\text{d}}_{1} } \right) - \frac{{{\text{S}}_{{\text{t}}} {\text{e}}^{{ - q\uptau }}\upsigma _{{\text{s}}} }}{{2\sqrt\uptau }} \cdot {\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right) - {\text{rX}} \cdot {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}\left( {{\text{d}}_{2} } \right). $$

对于支付股息股票的欧式看跌期权，Theta 可以表示为
$$ \Theta = rX \cdot e^{{ - r\uptau }} N\left( { - d_{2} } \right) - {\text{qS}}_{{\text{t}}} {\text{e}}^{{ - {\text{q}}\uptau }} {\text{N}}\left( { - {\text{d}}_{1} } \right) - \frac{{{\text{S}}_{{\text{t}}} {\text{e}}^{{ - {\text{q}}\uptau }}\upsigma _{{\text{s}}} }}{{2\sqrt\uptau }} \cdot {\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right). $$

### 8.3.2 欧式看涨期权 Theta 的 Excel 函数

我们也可以编写一个函数来计算 Theta。VBA 函数可以写成如下形式。
![](img/505482_2_En_8_Figc_HTML.png)

使用此函数，我们可以计算看涨期权的 Theta 值。
![](img/505482_2_En_8_Figd_HTML.png)

单元格 E4 中欧式看涨期权的 Theta 函数为
$$ = {\text{BSCallTheta}}\left( {{\text{B}}3,{\text{B}}4,{\text{B}}5,{\text{B}}6,{\text{B}}8,{\text{B}}7} \right) $$

### 8.3.3 Theta 的应用

期权的价值是时间价值和股票价值的组合。随着时间流逝，期权的时间价值会减少。因此，期权价格相对于时间流逝的变化率，即 Theta，通常为负值。

由于时间流逝对期权的影响是确定的，我们不需要构建一个 Theta 对冲组合来对冲时间流逝的影响。然而，我们仍然将 Theta 视为一个有用的参数，因为它是 Delta 中性组合中 Gamma 的代理指标。具体细节，我们将在后续章节中讨论。

## 8.4 Gamma

期权的希腊字母 Gamma，$\Gamma$，定义为 Delta 相对于标的资产价格变化率的变化率：
$$ \Gamma = \frac{\partial \Delta }{{\partial {\text{S}}}} = \frac{{\partial^{2} \Pi }}{{\partial {\text{S}}^{2} }}, $$
其中 $\Pi$ 是期权价格，S 是标的资产价格。

由于期权与其标的资产之间不是线性依赖关系，Delta 中性对冲策略仅在标的资产价格变动较小时有效。一旦标的资产价格变动幅度增大，Gamma 中性对冲就变得必要。接下来，我们将展示各类股票期权 Gamma 的推导。

### 8.4.1 不同种类股票期权的 Gamma 公式

对于不支付股息股票的欧式看涨期权，Gamma 可以表示为
$$ \Gamma = \frac{1}{{ {\text{S}}_{{\text{t}}}\upsigma _{{\text{s}}} \sqrt\uptau }}{\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right). $$

对于不支付股息股票的欧式看跌期权，Gamma 可以表示为
$$ \Gamma = \frac{1}{{ {\text{S}}_{{\text{t}}}\upsigma _{{\text{s}}} \sqrt\uptau }}{\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right). $$

对于支付股息股票的欧式看涨期权，Gamma 可以表示为
$$ \Gamma = \frac{{{\text{e}}^{{{\text{q}}\uptau }} }}{{{\text{S}}_{{\text{t}}}\upsigma _{{\text{s}}} \sqrt\uptau }}{\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right). $$

对于支付股息股票的欧式看跌期权，Gamma 可以表示为
$$ \Gamma = \frac{{{\text{e}}^{{ - q\uptau }} }}{{{\text{S}}_{{\text{t}}}\upsigma _{{\text{s}}} \sqrt\uptau }}{\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right). $$

### 8.4.2 欧式看涨期权 Gamma 的 Excel 函数

此外，我们可以编写代码来计算看涨期权的 Gamma。以下是计算 Gamma 的 VBA 函数。
![](img/505482_2_En_8_Fige_HTML.png)

我们可以在 Excel 电子表格中使用该函数来计算 Gamma。
![](img/505482_2_En_8_Figf_HTML.png)

单元格 E5 中欧式看涨期权的 Gamma 函数为
$$ = {\text{BSCallGamma}}\left( {{\text{B}}3,{\text{B}}4,{\text{B}}5,{\text{B}}6,{\text{B}}8,{\text{B}}7} \right). $$

### 8.4.3 Gamma 的应用



可以将 `delta` 和 `gamma` 结合使用，以计算期权价值因标的股票价格变动而产生的变化。此变化可通过以下关系式近似计算：
$$ {\text{期权价值变化}} \approx \Delta \times {\text{股票价格变化}} + \frac{1}{2} \times \Gamma \times ({\text{股票价格变化}})^{2} . $$

从上述关系式中可以观察到，`gamma` 对期权价值并非标的股票价格的线性函数这一事实进行了修正。该近似源自初始股票价格附近的泰勒级数展开。若令 `V` 为期权价值，`S` 为股票价格，`S[0]` 为初始股票价格，则围绕 `S[0]` 的泰勒级数展开如下：
$$ \begin{aligned} V(S) & \approx V(S_{0} ) + \frac{{\partial V(S_{0} )}}{\partial S}(S - S_{0} ) + \frac{1}{2!}\frac{{\partial^{2} V(S_{0} )}}{{\partial S^{2} }}(S - S_{0} )^{2} + \cdots + \frac{1}{2!}\frac{{\partial^{n} V(S_{0} )}}{{\partial S^{n} }}(S - S_{0} )^{n} \\ & \approx V(S_{0} ) + \frac{{\partial V(S_{0} )}}{\partial S}(S - S_{0} ) + \frac{1}{2!}\frac{{\partial^{2} V(S_{0} )}}{{\partial S^{2} }}(S - S_{0} )^{2} + o(S) \\ \end{aligned} $$

若仅考虑前三项，则近似为：
$$ \begin{gathered} V(S) - V(S_{0} ) \approx \frac{{\partial V(S_{0} )}}{\partial S}(S - S_{0} ) + \frac{1}{2!}\frac{{\partial^{2} V(S_{0} )}}{{\partial S^{2} }}(S - S_{0} )^{2} \hfill \\ \, \approx \Delta (S - S_{0} ) + \frac{1}{2}\Gamma (S - S_{0} )^{2} \hfill \\ \end{gathered} $$

例如，若一个期权组合的 `delta` 等于 $10,000，`gamma` 等于 $5,000，当股票价格从 $35 下跌至 $34 时，该组合价值的变化约为：
$$ \begin{aligned} {{\text{组合价值变化}}} & \approx (\$ 10000) \times {{(\$ 34}} - {{\$ 35)}} + \frac{1}{2} \times (\$ 5000) \times ({{\$ 34}} - {{\$ 35}})^{2} \\ & \approx - \$ 7500 \\ \end{aligned} $$

上述分析也可用于衡量利率相关资产或组合对利率变化的价格敏感性。在此，我们引入 `修正久期` 和 `凸性` 作为与上述 `delta` 和 `gamma` 对应的风险度量。修正久期衡量资产或组合价值因利率百分比变化而产生的百分比变化。
$$ \begin{aligned} {\text{修正久期}} & = {{\left( {\frac{{{\text{价格变化}}}}{{{\text{利率变化}}}}} \right)} \mathord{\left/ {\vphantom {{\left( {\frac{{{\text{价格变化}}}}{{{\text{利率变化}}}}} \right)} {{\text{价格}}}}} \right. \kern-0pt} {{\text{价格}}}} \\ & = - \Delta /P \\ \end{aligned} $$

使用修正久期：
$$ \begin{aligned} {\text{组合价值变化}} & = \Delta \times {\text{利率变化}} \\ & = ( - Duration \times {\text{P)}} \times {\text{利率变化,}} \\ \end{aligned} $$

我们可以计算组合的价值变化。上述关系对应于之前对 `delta` 度量的讨论。我们想知道在给定利率变化的情况下，组合的价格如何变化。与 `delta` 类似，修正久期仅显示了价值变化的一阶近似。为了考虑利率与组合价值之间的非线性关系，我们需要一个类似于之前 `gamma` 度量的二阶近似，这就是凸性度量。凸性是利率 `gamma` 除以价格，如下所示：
$$ Convexity = \Gamma /{\text{P,}} $$

该度量捕捉了因利率变化引起的价格变化的非线性部分。结合使用修正久期和凸性，使我们能够像之前讨论的那样，建立价格变化的一阶和二阶近似。
$$ \begin{aligned} {\text{组合价值变化}} & \approx - Duration \times {\text{P}} \times ({\text{利率变化}}) \\ & \quad + \frac{1}{2} \times Convexity \times {\text{P}} \times ({\text{利率变化}})^{2} \\ \end{aligned} $$

因此，`(-Duration × P)` 和 `(Convexity × P)` 分别类似于之前讨论中的 `delta` 和 `gamma` 度量。这表明这些希腊字母也可以应用于衡量利率相关资产或组合的风险。

接下来，我们讨论如何使一个组合实现 `gamma` 中性。假设一个 `delta` 中性组合的 `gamma` 为 $\Gamma$，该组合中期权的 `gamma` 为 $\Gamma_{{\text{o}}}$，而 $\upomega _{{\text{o}}}$ 是添加到 `delta` 中性组合中的期权数量。那么，这个新组合的 `gamma` 为：
$$\upomega _{{\text{o}}} \Gamma_{{\text{o}}} + \Gamma . $$

为了使组合实现 `gamma` 中性，我们应该交易 $\upomega _{{\text{o}}}^{*} = - \Gamma /\Gamma_{{\text{o}}}$ 份期权。由于期权头寸发生变化，新组合将不再是 `delta` 中性的。我们应该调整标的资产的头寸以维持 `delta` 中性。

例如，某特定看涨期权的 `delta` 和 `gamma` 分别为 0.7 和 1.2。一个 `delta` 中性组合的 `gamma` 为 − 2,400。为了使该组合同时实现 `delta` 中性和 `gamma` 中性，我们应该在原组合中增加 2,400/1.2 = 2,000 股的多头头寸，并增加 2,000 × 0.7 = 1,400 股的空头头寸。

## 8.5 Vega

期权的 `vega`，${\text{v}}$，定义为期权价格相对于标的资产波动率的变化率：
$$ {\text{v}} = \frac{\partial \Pi }{{\partial\upsigma }} $$

其中 $\Pi$ 是期权价格，$\upsigma$ 是股票价格的波动率。接下来，我们将展示各类股票期权 `vega` 的推导过程。

### 8.5.1 不同类型股票期权的 Vega 公式



对于不支付股息的股票欧式看涨期权，vega 可以表示为
![$$ {\text{v}} = {\text{S}}_{{\text{t}}} \sqrt\uptau \cdot {\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right). $$](img/505482_2_En_8_Chapter_TeX_Equan.png)

对于不支付股息的股票欧式看跌期权，vega 可以表示为
![$$ {\text{v}} = {\text{S}}_{{\text{t}}} \sqrt\uptau \cdot {\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right). $$](img/505482_2_En_8_Chapter_TeX_Equao.png)

对于支付股息的股票欧式看涨期权，vega 可以表示为
![$$ {\text{v}} = {\text{S}}_{{\text{t}}} {\text{e}}^{{ - {\text{q}}\uptau }} \sqrt\uptau \cdot {\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right). $$](img/505482_2_En_8_Chapter_TeX_Equap.png)

对于支付股息的股票欧式看跌期权，vega 可以表示为
![$$ {\text{v}} = {\text{S}}_{{\text{t}}} {\text{e}}^{{ - {\text{q}}\uptau }} \sqrt\uptau \cdot {\text{N}}^{\prime } \left( {{\text{d}}_{1} } \right). $$](img/505482_2_En_8_Chapter_TeX_Equaq.png)

### 8.5.2 欧式看涨期权 Vega 的 Excel 函数

我们可以编写一个函数来计算 vega。以下是欧式看涨期权 vega 的 VBA 函数。
![](img/505482_2_En_8_Figg_HTML.png)

使用此函数，我们可以在 Excel 电子表格中计算欧式看涨期权的 vega。
![](img/505482_2_En_8_Figh_HTML.png)

单元格 E5 中欧式看涨期权 vega 的函数为
![$$=\mathrm{BSCallVega}(\mathrm{B}3,\mathrm{B}4,\mathrm{B}5,\mathrm{B}6,\mathrm{B}8,\mathrm{B}7)$$](img/505482_2_En_8_Chapter_TeX_Equar.png)

### 8.5.3 Vega 的应用

假设一个 delta 中性和 gamma 中性的投资组合的 vega 等于![$${\text{v}}$$](img/505482_2_En_8_Chapter_TeX_IEq19.png)，而某个特定期权的 vega 为![$${\text{v}}_{{\text{o}}}$$](img/505482_2_En_8_Chapter_TeX_IEq20.png)。类似于 gamma，我们可以通过增加![$$- {\text{v}}/{\text{v}}_{{\text{o}}}$$](img/505482_2_En_8_Chapter_TeX_IEq21.png)份期权头寸来构建一个 vega 中性的投资组合。为了维持 delta 中性，我们需要调整标的资产头寸。然而，当我们调整期权头寸时，新的投资组合将不再是 gamma 中性的。通常，仅包含一种期权的投资组合无法同时保持 gamma 中性和 vega 中性。如果我们希望一个投资组合同时满足 gamma 中性和 vega 中性，那么我们的投资组合中应至少包含同一标的资产的两种不同期权。

例如，一个 delta 中性和 gamma 中性的投资组合包含期权 A、期权 B 和标的资产。该投资组合的 gamma 和 vega 分别为−3,200 和−2,500。期权 A 的 delta 为 0.3，gamma 为 1.2，vega 为 1.5。期权 B 的 delta 为 0.4，gamma 为 1.6，vega 为 0.8。当在原投资组合中加入![$$\upomega _{{\text{A}}}$$](img/505482_2_En_8_Chapter_TeX_IEq22.png)份期权 A 和![$$\upomega _{{\text{B}}}$$](img/505482_2_En_8_Chapter_TeX_IEq23.png)份期权 B 时，新投资组合将同时满足 gamma 中性和 vega 中性。

![$$ Gamma\,{\text{Neutral: }} - 3200 + 1.2\upomega _{{\text{A}}} + 1.6\upomega _{{\text{B}}} = 0\. $$](img/505482_2_En_8_Chapter_TeX_Equas.png)

![$$ Vega\,{\text{Neutral:}} - 2500 + 1.5\,\upomega _{{\text{A}}} + 0.8\upomega _{{\text{B}}} = 0\. $$](img/505482_2_En_8_Chapter_TeX_Equat.png)

由上述两个方程，我们可以解得![$$\upomega _{{\text{A}}}$$](img/505482_2_En_8_Chapter_TeX_IEq24.png) = 1000，![$$\upomega _{{\text{B}}}$$](img/505482_2_En_8_Chapter_TeX_IEq25.png) = 1250。新投资组合的 delta 为 1000 × 0.3 + 1250 × 0.4 = 800。为了维持 delta 中性，我们需要卖空 800 股标的资产。

我们可以使用 Excel 的矩阵函数来求解这些线性方程。
![](img/505482_2_En_8_Figi_HTML.png)

单元格 B4:B5 中的函数为
![$$ = {\text{MMULT}}\left( {{\text{MINVERSE}}\left( {{\text{A}}2:{\text{B}}3} \right),{\text{C}}2:{\text{C}}3} \right) $$](img/505482_2_En_8_Chapter_TeX_Equau.png)

由于这是一个矩阵函数，我们需要使用`[ctrl] + [shift] + [enter]`来获得结果。

## 8.6 Rho

期权的 rho 定义为期权价格相对于利率的变化率：
![$$ {\text{rho}} = \frac{\partial \Pi }{{\partial {\text{r}}}}, $$](img/505482_2_En_8_Chapter_TeX_Equav.png)

其中![$$\Pi$$](img/505482_2_En_8_Chapter_TeX_IEq26.png)是期权价格，`r`是利率。普通股票看涨期权的 rho 应为正值，因为更高的利率会降低执行价格的现值，从而增加看涨期权的价值。同理，普通看跌期权的 rho 应为负值。接下来，我们将展示各类股票期权 rho 的推导过程。

### 8.6.1 不同类型股票期权的 Rho 公式

对于不支付股息的股票欧式看涨期权，rho 可以表示为
![$$ {\text{rho}} = {\text{X}}\uptau \cdot {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}({\text{d}}_{2} ). $$](img/505482_2_En_8_Chapter_TeX_Equaw.png)

对于不支付股息的股票欧式看跌期权，rho 可以表示为
![$$ {\text{rho}} = - {\text{X}}\uptau \cdot {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}( - {\text{d}}_{2} ). $$](img/505482_2_En_8_Chapter_TeX_Equax.png)

对于支付股息的股票欧式看涨期权，rho 可以表示为
![$$ {\text{rho}} = {\text{X}}\uptau \cdot {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}({\text{d}}_{2} ). $$](img/505482_2_En_8_Chapter_TeX_Equay.png)

对于支付股息的股票欧式看跌期权，rho 可以表示为
![$$ {\text{rho}} = - {\text{X}}\uptau \cdot {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}( - {\text{d}}_{2} ). $$](img/505482_2_En_8_Chapter_TeX_Equaz.png)

### 8.6.2 欧式看涨期权 Rho 的 Excel 函数

我们可以编写一个函数来计算 rho。以下是计算欧式看涨期权 rho 的 VBA 函数。
![](img/505482_2_En_8_Figj_HTML.png)

然后我们可以在 Excel 工作表中使用此函数来计算 rho。
![](img/505482_2_En_8_Figk_HTML.png)

单元格 E7 中的 rho 函数为
![$$ = {\text{BSCallRho}}\left( {{\text{B}}3,{\text{B}}4,{\text{B}}5,{\text{B}}6,{\text{B}}8,{\text{B}}7} \right) $$](img/505482_2_En_8_Chapter_TeX_Equba.png)

### 8.6.3 Rho 的应用

假设一位投资者希望了解利率变化如何影响她持有的一个 3 个月欧式看涨期权的价值，相关信息如下。当前股票价格为 65 美元，执行价格为 58 美元。利率和股票的年化波动率分别为 5%和 30%。该欧式看涨期权的 rho 可计算如下：
![$$ Rho_{put} = X\tau e^{ - r\tau } N\left( {d_{2} } \right) = 11.1515 $$](img/505482_2_En_8_Chapter_TeX_Equbb.png)

此计算表明，假设利率增加 1%，例如从 5%升至 6%，该欧式看涨期权的价值将减少 0.111515（0.01 × 11.1515）。这个简单的例子可以进一步应用于支付股息的股票，使用前面展示的推导结果。

## 8.7 股票期权对执行价格的敏感性公式




对于无股息股票的欧式看涨期权，其敏感性可表示为：
$$ \frac{{\partial {\text{C}}_{{\text{t}}} }}{{\partial {\text{X}}}} = - {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}({\text{d}}_{2} ). $$

对于无股息股票的欧式看跌期权，其敏感性可表示为：
$$ \frac{{\partial {\text{P}}_{{\text{t}}} }}{{\partial {\text{X}}}} = {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}( - {\text{d}}_{2} ) $$

对于支付股息股票的欧式看涨期权，其敏感性可表示为：
$$ \frac{{\partial {\text{C}}_{{\text{t}}} }}{{\partial {\text{X}}}} = - {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}({\text{d}}_{2} ). $$

对于支付股息股票的欧式看跌期权，其敏感性可表示为：
$$ \frac{{\partial {\text{P}}_{t} }}{{\partial {\text{X}}}} = {\text{e}}^{{ - {\text{r}}\uptau }} {\text{N}}( - {\text{d}}_{2} ). $$

## 8.8 Delta、Theta 与 Gamma 之间的关系

到目前为止，讨论已经介绍了单个希腊字母的推导和应用，以及它们如何应用于投资组合管理。在实践中，这些参数之间的相互作用或权衡同样值得关注。例如，回顾无股息股票的 Black–Scholes–Merton 微分方程，可以写为：
$$ \frac{\partial \Pi }{{\partial t}} + rS\frac{\partial \Pi }{{\partial S}} + \frac{1}{2}\sigma^{2} S^{2} \frac{{\partial^{2} \Pi }}{{\partial S^{2} }} = r\Pi , $$
其中 $$\Pi$$ 是依赖于股票价格的衍生证券的价值，*S* 是股票价格，*r* 是无风险利率，$$\sigma$$ 是股票价格的波动率，*t* 是衍生品的到期时间。根据前面的推导，我们可以将 Black–Scholes 偏微分方程（PDE）重写为：
$$ \Theta + rS\Delta + \frac{1}{2}\sigma^{2} S^{2} \Gamma = r\Pi . $$
这个关系给出了 Delta、Gamma 和 Theta 之间的权衡。例如，假设有两个 Delta 中性（$$(\Delta = 0)$$）的投资组合，一个具有正 Gamma（$$(\Gamma > 0)$$），另一个具有负 Gamma（$$(\Gamma < 0),$$），并且它们的价值都是 1 美元（$$(\Pi = 1)$$）。权衡可以写为：
$$ \Theta + \frac{1}{2}\sigma^{2} S^{2} \Gamma = r. $$
对于第一个投资组合，如果 Gamma 为正且很大，那么 Theta 为负且很大。当 Gamma 为正时，股票价格的变化会导致期权价值更高。这意味着当股票价格没有变化时，随着到期日的临近，期权价值会下降。因此，Theta 为负。另一方面，当 Gamma 为负且很大时，股票价格的变化会导致期权价值降低。这意味着当股票价格没有变化时，随着到期日的临近，期权价值会增加，Theta 为正。这给出了 Gamma 和 Theta 之间的权衡，它们可以在 Delta 中性投资组合中作为彼此的代理。

## 8.9 投资组合保险

投资组合保险是一种通过使用合成看跌期权来对冲股票投资组合市场风险的策略。什么是合成看跌期权？合成看跌期权类似于购买看跌期权来对冲投资组合。这是一种保护性看跌策略。尽管该策略使用卖空股票或期货来构建一个类似于购买看跌期权的 Delta，但该策略的风险与购买看跌期权并不相同。

考虑两种策略。第一种是持有 1 份指数投资组合并持有 1 份看跌期权，那么该策略的 Delta 为 1 + Δp，其中Δp 是看跌期权的 Delta，其值为负。第二种是持有 1 份指数投资组合，卖空–Δp 数量的指数，并将卖空指数所得资金投资于无风险资产，那么该策略的 Delta 为 1−(−Δp*1) = 1 + Δp，这与第一种策略相等。

第二种策略就是所谓的投资组合保险。该策略中的动态调整如下：随着指数投资组合价值的增加，Δp 变得不那么负，部分指数投资组合被回购。随着指数投资组合价值的减少，Δp 变得更负，必须卖出更多的指数投资组合。

然而，投资组合保险策略在 1987 年 10 月 19 日表现不佳。那天股市下跌非常迅速。使用投资组合保险策略的经理们应该卖空指数投资组合。这一行动加剧了股市的下跌速度。因此，合成看跌期权无法产生与购买看跌期权相同的收益。在市场崩盘中，保险效果不存在。

## 8.10 总结

在本章中，我们展示了股票期权相对于五个变量的偏导数。首先推导了 Delta（$$\Delta$$），即期权价格相对于标的资产价格变化的变动率。得到 Delta 后，可以推导出 Gamma（$$\Gamma$$），即 Delta 相对于标的资产价格的变动率。另外两个风险度量是 Theta（$$\Theta$$）和 Rho（$$\rho$$）；它们分别衡量期权价值相对于时间流逝和利率的变化。最后，还可以衡量期权价值相对于标的资产波动率的变化，这给出了 Vega（$$v$$）。我们还讨论了这些希腊字母在投资组合管理中的应用。此外，我们使用 Black 和 Scholes PDE 来展示这些风险度量之间的关系。总之，风险管理是金融领域对学术界和从业者都至关重要的一个主题。鉴于最近的信贷危机，人们可以观察到，正确衡量与日益复杂的金融资产相关的风险至关重要。期权定价模型的比较静态分析为投资组合风险管理提供了入门介绍。

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2023J. Lee et al.Essentials of Excel VBA, Python, and R[`doi.org/10.1007/978-3-031-14283-3_9`](https://doi.org/10.1007/978-3-031-14283-3_9)

# 9. 投资组合分析与期权策略




John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) Center for PBBEF Research, Morris Plains, NJ, USA
(2) National Tsing Hua University, Hsinchu, Taiwan
(3) College of Finance, Takming University of Science and Technology, Taipei City, Taiwan
(4) Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USA

John Lee (通讯作者)
Email: johnleeexcelvba@gmail.com

Jow-Ran Chang
Email: jrchang@mx.nthu.edu.tw

Lie-Jane Kao
Email: ljkao@gs.takming.edu.tw

Cheng-Few Lee
Email: cflee@business.rutgers.edu

## 9.1 引言

本章的主要目的是展示如何使用 Excel 程序来执行投资组合选择决策和构建期权策略。在第 9.2 节中，我们演示了如何使用 Microsoft Excel 进行矩阵求逆。在第 9.3 节中，我们讨论了如何使用 Excel 程序来估计马科维茨投资组合模型。在第 9.4 节中，我们讨论了期权策略。最后，在第 9.5 节中，我们对本章进行了总结。

## 9.2 求解联立方程的三种替代方法

在本节中，我们讨论四种求解线性方程组的替代方法，包括 9.2.1 代入法、9.2.2 克拉默法则、9.2.3 矩阵法以及 9.2.4 Excel 矩阵求逆与乘法。

### 9.2.1 代入法（参考：维基百科）

求解线性方程组最简单的方法是反复消去变量。此方法可描述如下：

1.  在第一个方程中，用其他变量表示求解其中一个变量。
2.  将此表达式代入其余方程。这将得到一个方程数和未知数都减少一个的方程组。
3.  继续此过程，直到将方程组简化为单个线性方程。
4.  求解此方程，然后回代，直到找到整个解。

例如，考虑以下方程组：
![$$ \begin{array}{*{20}r} \hfill {x + 3y - 2z = 5} \\ \hfill {3x + 5y + 6z = 7} \\ \hfill {2x + 4y + 3z = 8} \\ \end{array} $$](img/505482_2_En_9_Chapter_TeX_Equa.png)

从第一个方程解出 x 得到 x = 5 + 2z − 3y，将其代入第二个和第三个方程得到
![$$ \begin{array}{*{20}r} \hfill { - 4y + 12z = - 8} \\ \hfill { - 2y + 7z = - 2} \\ \end{array} $$](img/505482_2_En_9_Chapter_TeX_Equb.png)

从这些方程中的第一个解出 y 得到 y = 2 + 3z，将其代入第二个方程得到 z = 2。我们现在有
![$$ \begin{aligned} x & = 5 + 2z - 3y \\ y & = 2 + 3z \\ z & = 2 \\ \end{aligned} $$](img/505482_2_En_9_Chapter_TeX_Equc.png)

将 z = 2 代入第二个方程得到 y = 8，将 z = 2 和 y = 8 代入第一个方程得到 x = −15。因此，解集是单点 (x, y, z) = (−15, 8, 2)。

### 9.2.2 克拉默法则

小型方程组的显式公式（参考：维基百科）。

考虑线性方程组
![$$\left\{ {\begin{array}{*{20}l} {a_{1} x + b_{1} y = c_{1} } \hfill \\ {a_{2} x + b_{2} y = c_{2} } \hfill \\ \end{array} } \right.$$](img/505482_2_En_9_Chapter_TeX_IEq1.png)
其矩阵形式为
![$$\left[ {\begin{array}{*{20}l} {a_{1} } \hfill & {b_{1} } \hfill \\ {a_{2} } \hfill & {b_{2} } \hfill \\ \end{array} } \right]\left[ {\begin{array}{*{20}l} x \hfill \\ y \hfill \\ \end{array} } \right] = \left[ {\begin{array}{*{20}l} {c_{1} } \hfill \\ {c_{2} } \hfill \\ \end{array} } \right]$$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_IEq2.png)。

假设
![$${a}_{1}{b}_{2}-{b}_{1}{a}_{2}$$](img/505482_2_En_9_Chapter_TeX_IEq3.png)
不为零。那么，可以使用克拉默法则求得 x 和 y 为
![$$ x = \left| {\begin{array}{*{20}l} {c_{1} } \hfill & {b_{1} } \hfill \\ {c_{2} } \hfill & {b_{2} } \hfill \\ \end{array} } \right|/\left| {\begin{array}{*{20}l} {a_{1} } \hfill & {b_{1} } \hfill \\ {a_{2} } \hfill & {b_{2} } \hfill \\ \end{array} } \right| = \frac{{c_{1} b_{2} - b_{1} c_{2} }}{{a_{1} b_{2} - b_{1} a_{2} }} $$](img/505482_2_En_9_Chapter_TeX_Equd.png)
以及
![$$ y = \left| {\begin{array}{*{20}l} {a_{1} } \hfill & {c_{1} } \hfill \\ {a_{2} } \hfill & {c_{2} } \hfill \\ \end{array} } \right|/\left| {\begin{array}{*{20}l} {a_{1} } \hfill & {b_{1} } \hfill \\ {a_{2} } \hfill & {b_{2} } \hfill \\ \end{array} } \right| = \frac{{a_{1} c_{2} - c_{1} a_{2} }}{{a_{1} b_{2} - b_{1} a_{2} }}. $$](img/505482_2_En_9_Chapter_TeX_Eque.png)

3 × 3 矩阵的规则类似。给定
![$$\left\{ {\begin{array}{*{20}l} {a_{1} x + b_{1} y + c_{1} z = d_{1} } \hfill \\ {a_{2} x + b_{2} y + c_{2} z = d_{2} } \hfill \\ {a_{3} x + b_{3} y + c_{3} z = d_{3} } \hfill \\ \end{array} } \right.$$](img/505482_2_En_9_Chapter_TeX_IEq4.png)
其矩阵形式为
![$$\left[ {\begin{array}{*{20}l} {a_{1} } \hfill & {b_{1} } \hfill & {c_{1} } \hfill \\ {a_{2} } \hfill & {b_{2} } \hfill & {c_{2} } \hfill \\ {a_{3} } \hfill & {b_{3} } \hfill & {c_{3} } \hfill \\ \end{array} } \right]\left[ {\begin{array}{*{20}l} x \hfill \\ y \hfill \\ z \hfill \\ \end{array} } \right] = \left[ {\begin{array}{*{20}l} {d_{1} } \hfill \\ {d_{2} } \hfill \\ {d_{3} } \hfill \\ \end{array} } \right]$$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_IEq5.png)。

那么 x、y 和 z 的值可以如下求得：
![$$ x = \frac{{\left| {\begin{array}{*{20}l} {d_{1} } \hfill & {b_{1} } \hfill & {c_{1} } \hfill \\ {d_{2} } \hfill & {b_{2} } \hfill & {c_{2} } \hfill \\ {d_{3} } \hfill & {b_{3} } \hfill & {c_{3} } \hfill \\ \end{array} } \right|}}{{\left| {\begin{array}{*{20}l} {a_{1} } \hfill & {b_{1} } \hfill & {c_{1} } \hfill \\ {a_{2} } \hfill & {b_{2} } \hfill & {c_{2} } \hfill \\ {a_{3} } \hfill & {b_{3} } \hfill & {c_{3} } \hfill \\ \end{array} } \right|}},\quad y = \frac{{\left| {\begin{array}{*{20}l} {a_{1} } \hfill & {d_{1} } \hfill & {c_{1} } \hfill \\ {a_{2} } \hfill & {d_{2} } \hfill & {c_{2} } \hfill \\ {a_{3} } \hfill & {d_{3} } \hfill & {c_{3} } \hfill \\ \end{array} } \right|}}{{\left| {\begin{array}{*{20}l} {a_{1} } \hfill & {b_{1} } \hfill & {c_{1} } \hfill \\ {a_{2} } \hfill & {b_{2} } \hfill & {c_{2} } \hfill \\ {a_{3} } \hfill & {b_{3} } \hfill & {c_{3} } \hfill \\ \end{array} } \right|}},\;{\text{and}}\quad z = \frac{{\left| {\begin{array}{*{20}l} {a_{1} } \hfill & {b_{1} } \hfill & {d_{1} } \hfill \\ {a_{2} } \hfill & {b_{2} } \hfill & {d_{2} } \hfill \\ {a_{3} } \hfill & {b_{3} } \hfill & {d_{3} } \hfill \\ \end{array} } \right|}}{{\left| {\begin{array}{*{20}l} {a_{1} } \hfill & {b_{1} } \hfill & {c_{1} } \hfill \\ {a_{2} } \hfill & {b_{2} } \hfill & {c_{2} } \hfill \\ {a_{3} } \hfill & {b_{3} } \hfill & {c_{3} } \hfill \\ \end{array} } \right|}}. $$](img/505482_2_En_9_Chapter_TeX_Equf.png)

然后你需要使用行列式计算，行列式的计算如下：



例如，对于 3 × 3 矩阵，一个 3 × 3 矩阵的行列式定义为
![$$\begin{aligned} \left| {\begin{array}{*{20}l} a \hfill &amp; b \hfill &amp; c \hfill \\ d \hfill &amp; e \hfill &amp; f \hfill \\ g \hfill &amp; h \hfill &amp; i \hfill \\ \end{array} } \right| &amp; = a\left| {\begin{array}{*{20}l} e \hfill &amp; f \hfill \\ h \hfill &amp; i \hfill \\ \end{array} } \right| - b\left| {\begin{array}{*{20}l} d \hfill &amp; f \hfill \\ g \hfill &amp; i \hfill \\ \end{array} } \right| + c\left| {\begin{array}{*{20}l} d \hfill &amp; e \hfill \\ g \hfill &amp; h \hfill \\ \end{array} } \right| \\ &amp; = a(ei - fh) - b(di - fg) + c(dh - eg) \\ &amp; = aei + bfg + cdh - ceg - bdi - afh. \\ \end{aligned}$$](img/505482_2_En_9_Chapter_TeX_IEq6.png)

我们使用与第一种方法中相同的例子：
![$$ {\text{x}} = \frac{{\left[ {\begin{array}{*{20}c} 5 &amp; 3 &amp; { - 2} \\ 7 &amp; 5 &amp; 6 \\ 8 &amp; 4 &amp; 3 \\ \end{array} } \right]}}{{\left[ {\begin{array}{*{20}c} 1 &amp; 3 &amp; { - 2} \\ 3 &amp; 5 &amp; 6 \\ 2 &amp; 4 &amp; 3 \\ \end{array} } \right]}}{ },{ }y = \frac{{\left[ {\begin{array}{*{20}c} 1 &amp; 5 &amp; { - 2} \\ 3 &amp; 7 &amp; 6 \\ 2 &amp; 8 &amp; 3 \\ \end{array} } \right]}}{{\left[ {\begin{array}{*{20}c} 1 &amp; 3 &amp; { - 2} \\ 3 &amp; 5 &amp; 6 \\ 2 &amp; 4 &amp; 3 \\ \end{array} } \right]}}{ },{ }z = \frac{{\left[ {\begin{array}{*{20}c} 1 &amp; 3 &amp; 5 \\ 3 &amp; 5 &amp; 7 \\ 2 &amp; 4 &amp; 8 \\ \end{array} } \right]}}{{\left[ {\begin{array}{*{20}c} 1 &amp; 3 &amp; { - 2} \\ 3 &amp; 5 &amp; 6 \\ 2 &amp; 4 &amp; 3 \\ \end{array} } \right]}} $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equg.png)

![$$ \begin{aligned} {\text{x}} &amp; = \frac{{5\,{*}\,5\,{*}\,3 + 3\,{*}\,6\,{*}\,8 + \left( { - 2} \right)\,{*}\,7\,{*}\,4 - \left( { - 2} \right)\,{*}\,5\,{*}\,8 - 3\,{*}\,7\,{*}\,3 - 5\,{*}\,6\,{*}\,4}}{{1\,{*}\,5\,{*}\,3 + 3\,{*}\,6\,{*}\,2 + \left( { - 2} \right)\,{*}\,3\,{*}\,4 - \left( { - 2} \right)\,{*}\,5\,{*}\,2 - 3\,{*}\,3\,{*}\,3 - 1\,{*}\,6\,{*}\,4}} \\ &amp; = \frac{75 + 144 - 28 + 80 - 63 - 120}{{15 + 36 - 24 + 20 - 27 - 24}} = \frac{60}{{ - 4}} = - 15 \\ \end{aligned} $$](img/505482_2_En_9_Chapter_TeX_Equh.png)

![$$ \begin{aligned} {\text{y}} &amp; = \frac{{1\,{*}\,7\,{*}\,3 + 5\,{*}\,6\,{*}\,2 + \left( { - 2} \right)\,{*}\,3\,{*}\,8 - \left( { - 2} \right)\,{*}\,7\,{*}\,2 - 5\,{*}\,3\,{*}\,3 - 1\,{*}\,6\,{*}\,8}}{{1\,{*}\,5\,{*}\,3 + 3\,{*}\,6\,{*}\,2 + \left( { - 2} \right)\,{*}\,3\,{*}\,4 - \left( { - 2} \right)\,{*}\,5\,{*}\,2 - 3\,{*}\,3\,{*}\,3 - 1\,{*}\,6\,{*}\,4}} \\ &amp; = \frac{21 + 60 - 48 + 28 - 45 - 48}{{15 + 36 - 24 + 20 - 27 - 24}} = \frac{ - 32}{{ - 4}} = 8 \\ \end{aligned} $$](img/505482_2_En_9_Chapter_TeX_Equi.png)

![$$\begin{aligned} {\text{z}} &amp; = \frac{{1\,*\,5\,*\,8\, + \,3\,*\,7\,*\,2\, + \,5\,*\,3\,*\,4\, - \,5\,*\,5\,*\,2 - 3\,*\,3\,*\,8 - 1\,*\,7\,*\,4}}{{1\,*\,5\,*\,3 + 3\,*\,6\,*\,2 + ( - 2)\,*\,3\,*\,4 - ( - 2)\,*\,5\,*\,2 - 3\,*\,3\,*\,3 - 1\,*\,6\,*\,4}} \\ &amp; = \frac{{40 + 42 + 60 - 50 - 72 - 28}}{{15 + 36 - 24 + 20 - 27 - 24}} = \frac{{ - 8}}{{ - 4}} = 2 \\ \end{aligned}$$](img/505482_2_En_9_Chapter_TeX_Equz.png)

### 9.2.3 矩阵法

使用上面最后两节中的例子，我们可以推导出以下矩阵方程：
![$$ \left[ {\begin{array}{*{20}c} x \\ y \\ z \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} 1 &amp; 3 &amp; { - 2} \\ 3 &amp; 5 &amp; 6 \\ 2 &amp; 4 &amp; 3 \\ \end{array} } \right]^{ - 1} {*}\left[ {\begin{array}{*{20}c} 5 \\ 7 \\ 8 \\ \end{array} } \right] $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equj.png)

矩阵`A`的逆矩阵根据定义为
![$$ A^{ - 1} = \frac{1}{\det A}*(AdjA); $$](img/505482_2_En_9_Chapter_TeX_Equk.png)

伴随矩阵`A`定义为余子式矩阵的转置。首先，我们需要计算`A`的余子式矩阵。假设余子式矩阵为：
![$$ {\text{cofactor}}\,{\text{matrix}} = { }\left[ {\begin{array}{*{20}c} {A_{11} } &amp; {A_{12} } &amp; {A_{13} } \\ {A_{21} } &amp; {A_{22} } &amp; {A_{23} } \\ {A_{31} } &amp; {A_{32} } &amp; {A_{33} } \\ \end{array} } \right], $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equl.png)

![$$ A_{11} = \left[ {\begin{array}{*{20}c} 5 &amp; 6 \\ 4 &amp; 3 \\ \end{array} } \right] = - 9,{ }A_{12} = - \left[ {\begin{array}{*{20}c} 3 &amp; 6 \\ 2 &amp; 3 \\ \end{array} } \right] = 3,{ }A_{13} = \left[ {\begin{array}{*{20}c} 3 &amp; 5 \\ 2 &amp; 4 \\ \end{array} } \right] = 2, $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equm.png)

![$$ A_{21} = - \left[ {\begin{array}{*{20}c} 3 &amp; { - 2} \\ 4 &amp; 3 \\ \end{array} } \right] = - 17,{ }A_{22} = \left[ {\begin{array}{*{20}c} 1 &amp; { - 2} \\ 2 &amp; 3 \\ \end{array} } \right] = 7,{ }A_{23} = - \left[ {\begin{array}{*{20}c} 1 &amp; 3 \\ 2 &amp; 4 \\ \end{array} } \right] = 2, $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equn.png)

![$$ A_{31} = \left[ {\begin{array}{*{20}c} 3 &amp; { - 2} \\ 5 &amp; 6 \\ \end{array} } \right] = 28,{ }A_{32} = - \left[ {\begin{array}{*{20}c} 1 &amp; { - 2} \\ 3 &amp; 6 \\ \end{array} } \right] = - 12,{ }A_{33} = \left[ {\begin{array}{*{20}c} 1 &amp; 3 \\ 3 &amp; 5 \\ \end{array} } \right] = - 4, $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equo.png)

因此，
![$$ {\text{Cofactor}}\,{\text{matrix}} = { }\left[ {\begin{array}{*{20}c} { - 9} &amp; 3 &amp; 2 \\ { - 17} &amp; 7 &amp; 2 \\ {28} &amp; { - 12} &amp; { - 4} \\ \end{array} } \right], $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equp.png)

然后，我们可以得到伴随矩阵`A`：
![$$ {\text{Adj}}\;{\text{A}} = { }\left[ {\begin{array}{*{20}c} { - 9} &amp; { - 17} &amp; {28} \\ 3 &amp; 7 &amp; { - 12} \\ 2 &amp; 2 &amp; { - 4} \\ \end{array} } \right], $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equq.png)

我们在克拉默法则中已经计算出`A`的行列式：
![$$ {\text{Det}}\,{\text{A }} = { }\left[ {\begin{array}{*{20}c} 1 &amp; 3 &amp; { - 2} \\ 3 &amp; 5 &amp; 6 \\ 2 &amp; 4 &amp; 3 \\ \end{array} } \right] = - 4, $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equr.png)

![$$ A^{ - 1} = \frac{1}{{\left( { - 4} \right)}}{*}\left[ {\begin{array}{*{20}c} { - 9} &amp; { - 17} &amp; {28} \\ 3 &amp; 7 &amp; { - 12} \\ 2 &amp; 2 &amp; { - 4} \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} \frac{9}{4} &amp; \frac{17}{4} &amp; { - \frac{28}{4}} \\ { - \frac{3}{4}} &amp; { - \frac{7}{4}} &amp; 3 \\ { - \frac{1}{2}} &amp; { - \frac{1}{2}} &amp; 1 \\ \end{array} } \right], $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equs.png)

因此，
![$$ \left[ {\begin{array}{*{20}c} x \\ y \\ z \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} \frac{9}{4} &amp; \frac{17}{4} &amp; { - \frac{28}{4}} \\ { - \frac{3}{4}} &amp; { - \frac{7}{4}} &amp; 3 \\ { - \frac{1}{2}} &amp; { - \frac{1}{2}} &amp; 1 \\ \end{array} } \right]\,{*}\,\left[ {\begin{array}{*{20}c} 5 \\ 7 \\ 8 \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} {\frac{9}{4}\,{*}\,5 + \frac{17}{4}\,{*}\,7 + \left( { - \frac{28}{4}} \right)\,{*}\,8} \\ {\left( { - \frac{3}{4}} \right)\,{*}\,5 + \left( { - \frac{7}{4}} \right)\,{*}\,7 + 3\,{*}\,8} \\ {\left( { - \frac{1}{2}} \right)\,{*}\,5 + \left( { - \frac{1}{2}} \right)\,{*}\,7 + 1\,{*}\,8} \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} { - 15} \\ 8 \\ 2 \\ \end{array} } \right]. $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equt.png)

### 9.2.4 Excel 矩阵求逆与乘法

1.  使用`minverse()`函数获取`A`的逆矩阵。同时按下`Ctrl + Shift + Enter`，你将得到`A`的逆矩阵。
    ![](img/505482_2_En_9_Figa_HTML.png)



2. 使用 `mmult()` 函数进行矩阵乘法，并同时按下 `Ctrl + Shift + Enter`，你将得到 `x`、`y` 和 `z` 的答案。![](img/505482_2_En_9_Figb_HTML.png)

本节讨论的 Excel 矩阵求逆和乘法方法与前面章节讨论的方法相同。

## 9.3 用于投资组合选择的马科维茨模型

马科维茨投资组合选择模型是一种推导最优投资组合的数学方法。有两种方法可以获得投资组合选择的最优权重：(a) 在给定预期收益水平下风险最小化，以及 (b) 在给定风险水平下预期收益最大化。

投资组合经理如何在现实世界中应用这些技术？

该过程通常从基金经理可用的证券池开始。这些证券将由共同基金的目标和宗旨决定。例如，管理专注于医疗保健股票的共同基金的投资组合经理将需要从医疗保健股票池中选择证券。这将通过限制可用证券的数量来大大减少基金经理的分析工作。

该过程的下一步是确定投资组合中每种证券的比例。为此，基金经理将首先为投资组合设定一个目标回报率。确定目标回报率后，基金经理可以确定每种证券的不同比例，以使投资组合达到此目标回报率。

该过程的最后一步是基金经理在给定目标回报率的情况下，找到方差最小的投资组合。

最优投资组合可以通过使用拉格朗日乘数法在数学上获得。拉格朗日方法允许在目标函数受到某些约束时对其进行最小化或最大化。投资组合分析的目标之一是在投资组合达到某个目标预期回报率，并且投资组合权重之和为一的约束下，最小化投资组合的风险或方差。该问题可以用数学方式表述如下：![$$ {\text{Min }}\sigma_{p}^{2} = \sum\limits_{i = 1}^{n} {\sum\limits_{j = 1}^{n} {W_{i} W_{j} \sigma_{ij} } } $$](img/505482_2_En_9_Chapter_TeX_Equ1.png)(9.1)约束条件为

1.  (i)

    ![$$\sum\limits_{i = 1}^{n} {W_{i} E\left( {R_{i} } \right)} = E^{*} ,$$](img/505482_2_En_9_Chapter_TeX_IEq7.png)

其中 ![$$E^{*}$$](img/505482_2_En_9_Chapter_TeX_IEq8.png) 是目标预期回报，以及

1.  (ii)

    ![$$\sum\limits_{i = 1}^{n} {W_{i} } = 1.0.$$](img/505482_2_En_9_Chapter_TeX_IEq9.png)

第一个约束条件简单地表明，投资组合的预期回报应等于投资组合经理确定的目标回报。第二个约束条件表明，投资于投资组合的证券权重之和必须为一。

拉格朗日目标函数可以写成如下形式：![$$ C = \sum\limits_{i = 1}^{n} {\sum\limits_{j = 1}^{n} {W_{i} } W_{j} {\text{Cov}}} \left( {R_{i} R_{j} } \right) + \lambda_{1} \left( {1 - \sum\limits_{i = 1}^{n} {W_{i} } } \right) + \lambda_{2} \left[ {E^{*} - \sum\limits_{i = 1}^{n} {W_{i} E\left( {R_{i} } \right)} } \right]. $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equ2.png)(9.2)对于三种证券的情况，拉格朗日目标函数如下：![$$ \begin{aligned} C &amp; = W_{1}^{2} \sigma_{1}^{2} + W_{2}^{2} \sigma_{2}^{2} + W_{3}^{2} \sigma_{3}^{2} + 2W_{1} W_{2} \sigma_{12} + 2W_{1} W_{3} \sigma_{13} + 2W_{2} W_{3} \sigma_{23} \\ &amp; \quad + \lambda_{1} \left( {1 - W_{1} - W_{2} - W_{3} } \right) + \lambda_{2} E^{*} - W_{1} E(R_{1} ) - W_{2} E(R_{2} ) - W_{3} E(R_{3} ). \\ \end{aligned} $$](img/505482_2_En_9_Chapter_TeX_Equu.png)对每个变量 ![$$W_{1}$$](img/505482_2_En_9_Chapter_TeX_IEq10.png)、![$$W_{2} ,\;W_{3} ,\;\lambda_{1} ,\;\lambda_{2}$$](img/505482_2_En_9_Chapter_TeX_IEq11.png) 求偏导数，并将得到的五个方程设为零，即可得到在拉格朗日约束下风险最小化的解。我们可以得到以下方程。![$$ \begin{aligned} \frac{\partial C}{{\partial W_{1} }} &amp; = 2W_{1} \sigma_{1}^{2} + 2W_{2} \sigma_{12} + 2W_{3} \sigma_{13} - \lambda_{1} - \lambda_{2} E(R_{1} ) = 0 \\ \frac{\partial C}{{\partial W_{2} }} &amp; = 2W_{2} \sigma_{2}^{2} + 2W_{1} \sigma_{12} + 2W_{3} \sigma_{23} - \lambda_{1} - \lambda_{2} E(R_{2} ) = 0 \\ \frac{\partial C}{{\partial W_{3} }} &amp; = 2W_{3} \sigma_{3}^{2} + 2W_{1} \sigma_{13} + 2W_{2} \sigma_{23} - \lambda_{1} - \lambda_{2} E(R_{3} ) = 0 \\ \end{aligned} $$](img/505482_2_En_9_Chapter_TeX_Equ3.png)(9.3)![$$ \frac{\partial C}{{\partial \lambda_{1} }} = 1 - W_{1} - W_{2} - W_{3} = 0 $$](img/505482_2_En_9_Chapter_TeX_Equv.png)![$$ \frac{\partial C}{{\partial \lambda_{2} }} = E^{*} - W_{1} E(R_{1} ) - W_{2} E(R_{2} ) - W_{3} E(R_{3} ) = 0 $$](img/505482_2_En_9_Chapter_TeX_Equw.png)这个包含五个方程和五个未知数的方程组可以通过矩阵代数求解。简而言之，这些方程的雅可比矩阵为![$$ \left[ {\begin{array}{*{20}c} {2\sigma_{11} } &amp; {2\sigma_{12} } &amp; {2\sigma_{13} } &amp; { - 1} &amp; { - E\left( {R_{1} } \right)} \\ {2\sigma_{21} } &amp; {2\sigma_{22} } &amp; {2\sigma_{23} } &amp; { - 1} &amp; { - E\left( {R_{2} } \right)} \\ {2\sigma_{31} } &amp; {2\sigma_{32} } &amp; {2\sigma_{33} } &amp; { - 1} &amp; { - E\left( {R_{3} } \right)} \\ 1 &amp; 1 &amp; 1 &amp; 0 &amp; 0 \\ {E\left( {R_{1} } \right)} &amp; {E\left( {R_{2} } \right)} &amp; {E\left( {R_{3} } \right)} &amp; 0 &amp; 0 \\ \end{array} } \right] \, \times \, \left[ {\begin{array}{*{20}c} {W_{1} } \\ {W_{2} } \\ {W_{3} } \\ {\lambda_{1} } \\ {\lambda_{2} } \\ \end{array} } \right] \, = \, \left[ {\begin{array}{*{20}c} 0 \\ 0 \\ 0 \\ 1 \\ {E^{*} } \\ \end{array} } \right] $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equ4.png)(9.4)方程 9.4 可以重新定义为![$$ {\text{AW}} = {\text{K}} $$](img/505482_2_En_9_Chapter_TeX_Equ5.png)(9.4a)

为了求解方程 (9.4a) 中的未知数 `W`，我们可以在方程 (9.4a) 两边同时左乘 `A` 的逆矩阵（记为 ![$$ \, A^{ - 1}$$](img/505482_2_En_9_Chapter_TeX_IEq12.png)）来求解 `W` 列。此过程可在第 9.2.3 节中找到。

遵循 Lee 等人 (2013) 的示例，本示例使用强生公司 (JNJ)、国际商业机器公司 (IBM) 和波音公司 (BA) 在 2001 年 4 月至 2010 年 4 月期间的回报和风险信息。所使用的数据列于表 9.1 中。表 9.1

三种证券的数据

| 公司 | ![$$\mathrm{E}({R}_{i})$$](img/505482_2_En_9_Chapter_TeX_IEq13.png) | ![$${\sigma }_{i}^{2}$$](img/505482_2_En_9_Chapter_TeX_IEq14.png) | ![$$\mathrm{Cov}({R}_{i},{R}_{j})$$](img/505482_2_En_9_Chapter_TeX_IEq15.png) |

| --- | --- | --- | --- |

| JNJ | 0.0080 | 0.0025 | ![$${\sigma }_{12}=0.0007$$](img/505482_2_En_9_Chapter_TeX_IEq16.png) |

| IBM | 0.0050 | 0.0071 | ![$${\sigma }_{23}=0.0006$$](img/505482_2_En_9_Chapter_TeX_IEq17.png) |



| BA | 0.0113 | 0.0083 | ![$${\sigma }_{13}=0.0007$$](img/505482_2_En_9_Chapter_TeX_IEq18.png) |

将表 9.1 中列出的数据和 ![$$E^{*}$$](img/505482_2_En_9_Chapter_TeX_IEq19.png) = 0.00106 代入上述矩阵定义的方程 9.4，得到：
![$$ \left[ {\begin{array}{*{20}c} {0.0910} &amp; {0.0018} &amp; {0.0008} &amp; { - 1} &amp; { - 0.0053} \\ {0.0036} &amp; {0.1228} &amp; {0.0020} &amp; { - 1} &amp; { - 0.0055} \\ {0.0008} &amp; {0.0020} &amp; {0.1050} &amp; { - 1} &amp; { - 0.0126} \\ 1 &amp; 1 &amp; 1 &amp; 0 &amp; 0 \\ {0.0053} &amp; {0.0055} &amp; {0.0126} &amp; 0 &amp; 0 \\ \end{array} } \right] \, \times \, \left[ {\begin{array}{*{20}c} {W_{1} } \\ {W_{2} } \\ {W_{3} } \\ {\lambda_{1} } \\ {\lambda_{2} } \\ \end{array} } \right] \, = \, \left[ {\begin{array}{*{20}c} 0 \\ 0 \\ 0 \\ 1 \\ {0.00106} \\ \end{array} } \right] $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equ6.png)(9.5)

当矩阵 A 被正确求逆并与 K 后乘时，得到解向量 ![$${\text{A}}^{ - 1} {\text{K}}$$](img/505482_2_En_9_Chapter_TeX_IEq20.png)：
![$$ \begin{gathered} \, W\quad \quad \quad \quad {\text{A}}^{ - 1} {\text{K}} \hfill \\ \left[ {\begin{array}{*{20}c} {W_{1} } \\ {W_{2} } \\ {W_{3} } \\ {\lambda_{1} } \\ {\lambda_{2} } \\ \end{array} } \right] \, = \, \left[ {\begin{array}{*{20}c} {0.9442} \\ {0.6546} \\ { - 0.5988} \\ {0.1937} \\ { - 20.1953} \\ \end{array} } \right] \hfill \\ \end{gathered} $$](images/505482_2_En_9_Chapter/505482_2_En_9_Chapter_TeX_Equ7.png)(9.6)

已知有效投资组合权重，且 ![$$\mathrm{E}({R}_{p})$$](img/505482_2_En_9_Chapter_TeX_IEq21.png) 分别等于 0.00106、0.00212 和 0.00318。

现在我们以 IBM、微软和标普 500 的数据为例，计算马科维茨模型的最优权重。这三家公司 2016 年至 2020 年的月度回报率可在附录 9.1 中找到。这三家公司的均值、方差和方差-协方差矩阵如图 9.1 所示。通过使用 Excel 程序，我们可以计算出最优的马科维茨投资组合模型，其结果如图 9.2 所示。

![](img/505482_2_En_9_Fig1_HTML.png)

图 9.1

标普 500、IBM 和 MSFT 公司的均值、标准差和方差-协方差矩阵

![](img/505482_2_En_9_Fig2_HTML.png)

图 9.2

马科维茨模型的 Excel 应用

在图 9.2 中，顶部是用于计算最优权重的方程组，这在前面已经讨论过。然后我们使用输入数据并计算方程组的相关信息，如步骤 1 所示。步骤 2 展示了计算最优权重的过程。最后，在该图的底部，我们展示了该最优投资组合的预期回报率和方差。

马科维茨模型有一个特例。这个特例是最小方差模型。这两个模型之间的唯一区别是我们排除了预期回报约束，即
![$$ \sum\limits_{i = 1}^{n} {W_{i} E\left( {R_{i} } \right)} = E^{*} $$](img/505482_2_En_9_Chapter_TeX_Equx.png)

为了计算特定投资组合的最优预期回报，我们需要首先计算公司的均值、标准差和方差-协方差矩阵。在本章中，我们使用图 9.1 来计算这些信息。

![](img/505482_2_En_9_Fig3_HTML.png)

图 9.3

最小方差模型的 Excel 应用

## 9.4 期权策略

在本节中，我们将讨论如何使用 Excel 计算七种不同的期权策略。这七种策略包括多头跨式组合、空头跨式组合、多头垂直价差、空头垂直价差、保护性看跌期权、备兑看涨期权和领口策略。以下七种期权策略使用的是附录 9.2 中所示的 2021 年 7 月 23 日的 IBM 期权数据。

### 9.4.1 多头跨式组合

假设一位投资者预计 IBM 股票的波动性将在未来增加，那么他可以使用多头跨式组合来获利。该投资者可以购买一份执行价格同为 $150 的看涨期权和一份看跌期权。只要标的资产的价格上涨或下跌的幅度足以覆盖期权费的原始成本，投资者就能从这种头寸中获利。设 *S*[*T*] 和 *X* 分别表示股票购买价格、到期时间 *T* 的未来股票价格和执行价格。给定 *X*(E) = $140，*S*[*T*]（你可以在图 9.4 表格的第一列中找到 *S*[*T*] 的值），以及看涨期权费 $2.04 和看跌期权费 $0.68，图 9.4 显示了在时间 *T* 不同股票价格下多头跨式组合的价值。有关详细信息，你可以在图 9.5 中找到用于计算图 9.4 中数字的 Excel 函数。多头跨式组合头寸的利润剖面图如图 9.6 所示。盈亏平衡点意味着利润等于零。计算上方盈亏平衡点的公式是（多头看涨期权的执行价格 + 净支付的期权费），下方盈亏平衡点可以计算为（多头看跌期权的执行价格 − 净支付的期权费）。对于本例，上方盈亏平衡点为 $142.72，下方盈亏平衡点为 $137.28。

![](img/505482_2_En_9_Fig4_HTML.png)

图 9.4

期权到期时多头跨式组合头寸的价值

![](img/505482_2_En_9_Fig5_HTML.png)

图 9.5

用于计算期权到期时多头跨式组合头寸价值的 Excel 公式

![](img/505482_2_En_9_Fig6_HTML.png)

图 9.6

多头跨式组合的利润剖面图

### 9.4.2 空头跨式组合

与多头跨式组合策略相反，当投资者预计 IBM 股票价格将几乎没有变动或没有变动时，他或她将通过卖出 IBM 股票的看涨期权和看跌期权（执行价格同为 $150）来使用空头跨式组合。给定 *X*(*E*) = $150，*S*[*T*]（你可以在图 9.7 表格的第一列中找到 *S*[*T*] 的值），以及看涨期权费 $4.35 和看跌期权费 $4.15，图 9.7 显示了在时间 *T* 不同股票价格下空头跨式组合的价值。有关详细信息，你可以在图 9.8 中找到用于计算图 9.7 中数字的 Excel 函数。空头跨式组合头寸的利润剖面图如图 9.9 所示。盈亏平衡点意味着利润等于零。空头跨式组合的上方盈亏平衡点可以计算为（空头看涨期权的执行价格 + 净收取的期权费），下方盈亏平衡点可以计算为（空头看跌期权的执行价格 − 净收取的期权费）。对于本例，上方盈亏平衡点为 $158.50，下方盈亏平衡点为 $141.50。

![](img/505482_2_En_9_Fig7_HTML.png)

图 9.7

期权到期时空头跨式组合头寸的价值

![](img/505482_2_En_9_Fig8_HTML.png)

图 9.8

用于计算期权到期时空头跨式组合头寸价值的 Excel 公式

![](img/505482_2_En_9_Fig9_HTML.png)

图 9.9

空头跨式组合的利润剖面图



### 9.4.3 多头垂直价差

该策略结合了买入一份低执行价格的看涨期权（或看跌期权）和卖出一份高执行价格的看涨期权（或看跌期权）。例如，一位投资者购买一份执行价格为 155 美元的看涨期权，并卖出一份执行价格为 150 美元的看涨期权。已知 `X[1]` (E1) = 155 美元，`X[2]` (E2) = 150 美元，`S[T]`（`S[T]`的值可在图 9.10 表格的第一列中找到），且多头看涨期权的权利金为 1.97 美元，空头看涨期权的权利金为 4.60 美元，图 9.10 展示了在到期日 T 时，不同股票价格下多头垂直价差的价值。详细信息可参考图 9.11 中的 Excel 函数，用于计算图 9.10 中的数值。多头垂直价差的盈利结构图见图 9.12。盈亏平衡点是指利润等于零时的点。多头垂直价差的盈亏平衡点可计算为（多头看涨期权的执行价格 + 净支付的权利金）。

![Fig. 9.10](img/505482_2_En_9_Fig10_HTML.png)
*图 9.10：期权到期时多头垂直价差头寸的价值*

![Fig. 9.11](img/505482_2_En_9_Fig11_HTML.png)
*图 9.11：计算期权到期时多头垂直价差头寸价值的 Excel 公式*

![Fig. 9.12](img/505482_2_En_9_Fig12_HTML.png)
*图 9.12：多头垂直价差的盈利结构图*

对于本例，盈亏平衡点为 152.63 美元。

### 9.4.4 空头垂直价差

与多头垂直价差相反，该策略结合了买入一份高执行价格的看涨期权（或看跌期权）和卖出一份低执行价格的看涨期权（或看跌期权）。例如，一位投资者购买一份执行价格为 150 美元的看涨期权，并卖出一份执行价格为 155 美元的看涨期权。已知 `X[1]` (E1) = 150 美元，`X[2]` (E2) = 155 美元，`S[T]`（`S[T]`的值可在图 9.13 表格的第一列中找到），且多头看涨期权的权利金为 4.35 美元，空头看涨期权的权利金为 2.13 美元，图 9.13 展示了在到期日`T`时，不同股票价格下空头垂直价差的价值。详细信息可参考图 9.14 中的 Excel 函数，用于计算图 9.13 中的数值。空头垂直价差的盈利结构图见图 9.15。盈亏平衡点是指利润等于零时的点。空头垂直价差的盈亏平衡点可计算为（空头看涨期权的执行价格 + 净收到的权利金）。对于本例，盈亏平衡点为 152.22 美元。

![Fig. 9.13](img/505482_2_En_9_Fig13_HTML.png)
*图 9.13：期权到期时空头垂直价差头寸的价值*

![Fig. 9.14](img/505482_2_En_9_Fig14_HTML.png)
*图 9.14：计算期权到期时空头垂直价差头寸价值的 Excel 公式*

![Fig. 9.15](img/505482_2_En_9_Fig15_HTML.png)
*图 9.15：空头垂直价差的盈利结构图*

### 9.4.5 保护性看跌期权

假设一位投资者希望在 2011 年 3 月 9 日投资 IBM 股票，但不愿承担价格低于 150 美元的任何潜在损失。该投资者可以购买 IBM 股票，同时买入一份执行价格为 150 美元的看跌期权。已知当前股票价格 `S[0]` = 155.54 美元，执行价格 `X`(E) = 150 美元，`S[T]`（`S[T]`的值可在图 9.16 表格的第一列中找到），且看跌期权的权利金为 4.40 美元（卖出价），图 9.16 展示了在到期日`T`时，不同股票价格下保护性看跌期权的价值。详细信息可参考图 9.17 中的 Excel 函数，用于计算图 9.16 中的数值。保护性看跌期权头寸的盈利结构图见图 9.18。盈亏平衡点是指利润等于零时的点。保护性看跌期权的盈亏平衡点可计算为（标的资产购买价格 + 支付的权利金）。对于本例，盈亏平衡点为 155.54 美元。

![Fig. 9.16](img/505482_2_En_9_Fig16_HTML.png)
*图 9.16：期权到期时保护性看跌期权头寸的价值*

![Fig. 9.17](img/505482_2_En_9_Fig17_HTML.png)
*图 9.17：计算期权到期时保护性看跌期权头寸价值的 Excel 公式*

![Fig. 9.18](img/505482_2_En_9_Fig18_HTML.png)
*图 9.18：保护性看跌期权的盈利结构图*

### 9.4.6 备兑看涨期权

该策略涉及投资于一只股票并同时卖出该股票的看涨期权。期权到期时的价值将是股票价值减去看涨期权的价值。该看涨期权是“备兑的”，因为交付股票的潜在义务由投资组合中持有的股票所覆盖。本质上，卖出看涨期权相当于放弃了任何高于执行价格的股票价值的索取权，以换取初始权利金。假设一位股票基金经理在 2015 年 10 月 12 日持有一股 IBM 股票，并计划在 IBM 股价达到 155 美元时卖出。那么她可以卖出一份执行价格为 155 美元的看涨期权来建立头寸。她卖出看涨期权并收取权利金。已知当前股票价格 `S[0]` = 151.14 美元，`X`(E) = 155 美元，`S[T]`（`S[T]`的值可在图 9.19 表格的第一列中找到），且看涨期权的权利金为 1.97 美元（买入价），图 9.19 展示了在到期日`T`时，不同股票价格下备兑看涨期权的价值。详细信息可参考图 9.20 中的 Excel 函数，用于计算图 9.19 中的数值。备兑看涨期权头寸的盈利结构图见图 9.21。可以看出，备兑看涨期权的收益模式与卖出看跌期权完全相同。因此，在动态对冲实践中，备兑看涨期权常被用来替代卖出看跌期权。盈亏平衡点是指利润等于零时的点。备兑看涨期权的盈亏平衡点可计算为（标的资产购买价格 + 收到的权利金）。对于本例，盈亏平衡点为 149.17 美元。

![Fig. 9.19](img/505482_2_En_9_Fig19_HTML.png)
*图 9.19：期权到期时备兑看涨期权头寸的价值*

![Fig. 9.20](img/505482_2_En_9_Fig20_HTML.png)
*图 9.20：计算期权到期时备兑看涨期权头寸价值的 Excel 公式*

![Fig. 9.21](img/505482_2_En_9_Fig21_HTML.png)
*图 9.21：备兑看涨期权的盈利结构图*

### 9.4.7 领口策略



领口期权策略结合了保护性看跌期权和卖出看涨期权，将投资组合的价值限定在两个边界之间。例如，一位投资者持有售价为 151.10 美元的 IBM 股票。通过买入执行价格为 150 美元的看跌期权作为保护性看跌期权，为投资组合的价值设定了 150 美元的下限。同时，投资者可以卖出一份执行价格为 155 美元的看涨期权。你可以在图 9.22 表格的第一列中找到`S[T]`，即`S[T]`的值。看涨期权和看跌期权的售价分别为 1.97 美元（买入价）和 4.40 美元（卖出价），因此这两份期权的净支出仅为 2.43 美元。图 9.22 展示了在到期日`T`时，不同股票价格下领口期权头寸的价值。如需详细信息，你可以参考图 9.23 中的 Excel 函数来计算图 9.22 中的数字。领口期权头寸的利润状况如图 9.24 所示。盈亏平衡点是指利润等于零时的点。领口期权的盈亏平衡点可以计算为（标的资产购买价格 + 支付的净期权费）。在本例中，盈亏平衡点为 153.57 美元。

![图 9.22](img/505482_2_En_9_Fig22_HTML.png)

**图 9.22**

期权到期时领口期权头寸的价值

![图 9.23](img/505482_2_En_9_Fig23_HTML.png)

**图 9.23**

计算期权到期时领口期权头寸价值的 Excel 公式

![图 9.24](img/505482_2_En_9_Fig24_HTML.png)

**图 9.24**

领口期权的利润状况

## 9.5 总结

在本章中，我们展示了如何使用 Excel 程序根据马科维茨投资组合模型计算最优权重。此外，我们还展示了如何使用 Excel 程序执行不同的期权策略。

© 作者，经 Springer Nature Switzerland AG 2023 独家许可 J. Lee 等著 《Excel VBA、Python 和 R 精要》 [`doi.org/10.1007/978-3-031-14283-3_10`](https://doi.org/10.1007/978-3-031-14283-3_10)

# 10. 模拟及其应用

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) 美国新泽西州莫里斯平原 PBBEF 研究中心
(2) 台湾新竹国立清华大学
(3) 台湾台北市德明财经科技大学金融学院
(4) 美国新泽西州北不伦瑞克罗格斯商学院，新泽西州立大学

John Lee（通讯作者）
邮箱：johnleeexcelvba@gmail.com

Jow-Ran Chang
邮箱：jrchang@mx.nthu.edu.tw

Lie-Jane Kao
邮箱：ljkao@gs.takming.edu.tw

Cheng-Few Lee
邮箱：cflee@business.rutgers.edu

## 10.1 引言

在本章中，我们将介绍蒙特卡洛模拟，这是一种问题解决技术。该技术可以通过使用随机变量（称为模拟）来近似某些结果的概率。蒙特卡洛模拟以摩纳哥的一个城市命名。该地的主要吸引力是拥有赌博游戏的赌场，如骰子、轮盘赌和老虎机。这些机会游戏存在随机行为。

在期权定价方法中，我们可以使用蒙特卡洛模拟来生成标的资产价格过程，然后对今天的期权价格进行估值。首先，我们将介绍如何使用 Excel 模拟股票价格并获得期权价格。接下来，我们还将介绍不同的方法来提高模拟效率。这些方法包括对偶变量法和拟蒙特卡洛模拟。最后，我们将蒙特卡洛模拟应用于路径依赖期权。

本章可分为以下几个部分。在 10.2 节中，我们讨论蒙特卡洛模拟；在 10.3 节中，我们讨论对偶变量法；在 10.4 节中，我们讨论拟蒙特卡洛模拟。在 10.5 节中，我们讨论应用，最后在 10.6 节中，我们对本章进行总结。

## 10.2 蒙特卡洛模拟

蒙特卡洛模拟的优点是其通用性和相对易于使用。例如，它可以考虑奇异期权的许多复杂特征，并且适用于处理高维问题。然而，将模拟应用于美式期权是困难的。模拟是向前进行的，但建立最优行权策略需要向后进行。

首先，我们通过蒙特卡洛模拟生成资产价格路径。为方便起见，我们回顾一下资产价格的几何布朗运动。几何布朗运动是股票价格过程的标准假设。这个股票过程在 John Hull 的教科书中有合理的解释。从数学上讲，具有漂移`μ`和波动率`σ`的资产价格`S(t)`：

![dS = μSdt + σSdz](img/505482_2_En_10_Chapter_TeX_Equa.png)

其中`dz`是布朗运动，`ε`是标准正态随机变量，`dt`是一个非常短的时间，`δt`可以是任何时间段。

使用伊藤引理，我们可以得到对数股票价格下的随机过程：

![dlnS = (μ - 0.5σ²)dt + σdz](img/505482_2_En_10_Chapter_TeX_Equb.png)

因为漂移项和扩散项中没有股票价格，我们可以对时间段进行离散化，得到如下的股票价格过程：

![lnS(t + δt) - lnS(t) = (μ - 0.5σ²)δt + σ√(δt)ε](img/505482_2_En_10_Chapter_TeX_Equc.png)

我们也可以使用另一种形式来表示股票价格过程：

![S(t + δt) = S(t)exp[(μ - 0.5σ²)δt + σ√(δt)ε]](images/505482_2_En_10_Chapter/505482_2_En_10_Chapter_TeX_Equd.png)

为了生成股票价格过程，我们可以使用下面的子程序：

![子程序](img/505482_2_En_10_Figa_HTML.png)

用于期权估值的蒙特卡洛模拟的核心是生成股票价格的随机过程。当期权到期时，标的股票在时间`T`的随机方程如下所示：

![S_T = S_0 exp[(μ - 0.5σ²)T + σ√T ε]](images/505482_2_En_10_Chapter/505482_2_En_10_Chapter_TeX_Eque.png)

相关的欧式期权收益取决于风险中性世界中`S[T]`的期望值。因此，用于风险中性估值的`S[T]`的随机方程采用以下形式：

![S_T = S_0 exp[(r - q - 0.5σ²)T + σ√T ε]](images/505482_2_En_10_Chapter/505482_2_En_10_Chapter_TeX_Equf.png)

上面概述的股票价格过程与二叉树估值所假设的过程相同。`RAND`给出在[0, 1]范围内均匀分布的随机数。将其输出视为累积概率，`NORMSINV`函数将其转换为标准正态变量值，主要在-3 和 3 之间。然后使用随机正态样本（`ε`的值）来生成股票价格和相应的期权收益。



在欧式期权定价中，我们需要估计期权折现收益的期望值：
$$ \begin{gathered} f = {\text{e}}^{{ - {\text{rT}}}} {\text{E}}\left( {f_{T} } \right){\mkern 1mu} \hfill \\ \,\,\,\,\,\, = {\text{e}}^{{ - {\text{rT}}}} {\text{E}}\left[ {\max \left( {S_{T} - X,0} \right)} \right]{\mkern 1mu} \hfill \\ \,\,\,\,\,\, = {\text{e}}^{{ - {\text{rT}}}} {\text{E}}[\max (S_{0} \exp [(r - q - 0.5\sigma ^{2} )T + \sigma \sqrt T \varepsilon ] - X,0)]. \hfill \\ \end{gathered} $$

模拟收益的标准差除以试验次数的平方根相对较大。为了提高蒙特卡洛价值估计的精度，必须增加模拟试验的次数。

我们可以在 Excel 工作表中复制期权到期日的许多股票价格。

使用 Excel 的`RAND()`函数，我们可以生成一个均匀随机数，例如单元格`E8`。我们在工作表中模拟 100 个随机数。接下来，我们使用`NORMSINV`函数将均匀随机数转换为标准正态随机数，存放在单元格`F8`中。然后，使用随机正态样本通过公式生成股票价格，例如`G8`。`G8`中的股票价格公式为
$$=\${\mathrm{B}}\$3\,*\,{\text{EXP}}\left(\left(\${\mathrm{B}}\$5-\${\text{B}}\$6-0.5\,*\,\${\mathrm{B}}\${7}^{2}\right)\,*\,\${\mathrm{B}}\$8+\${\mathrm{B}}\$7\,*\,{\text{SQRT}}\left(\${\mathrm{B}}\$8\right)\,*\,{\text{F}}8\right).$$
最后，单元格`H8`中对应的看涨期权收益为
$$=\mathrm{MAX}(\text{G}8-\$\mathrm{B}\$4,0).$$
100 个模拟期权收益平均值的折现值就是蒙特卡洛模拟估计的看涨期权价值。在 Excel 中按下`F9`，我们可以生成另外 100 次试验和另一次蒙特卡洛模拟。`H3`中由蒙特卡洛模拟估计的看涨期权公式为
$$=\mathrm{EXP}(-\$\text{B}\$5\,*\,\$\text{B}\$8)\,*\,\text{AVERAGE}(\mathrm{H}8:\text{H}107).$$

`H3`中的值为 5.49。与真实的布莱克-斯科尔斯看涨期权价值相比，存在一些差异。为了提高蒙特卡洛估计的精度，必须增加模拟试验的次数。

我们可以编写一个用于基础蒙特卡洛模拟的函数。

使用此函数，我们可以获得通过蒙特卡洛模拟计算的期权价格。我们还可以改变不同的复制次数以获得更有效的期权价格。如下所示。

`K3`中欧式看涨期权的蒙特卡洛模拟为
$$=\mathrm{MCCall}\left(\text{B}3,\text{ B}4,\text{ B}5,\mathrm{ B}6,\text{ B}8,\text{ B}7, 1000\right).$$

在这种情况下，我们复制 1000 次以获得看涨期权价值。`K3`中的值等于 5.2581，这比布莱克-斯科尔斯值 5.34 更接近一些。

## 10.3 对偶变量法

除了增加试验次数外，我们还有另一种提高蒙特卡洛估计精度的方法：对偶变量法。对偶变量法是蒙特卡洛方法中使用的一种方差缩减技术。蒙特卡洛估计（使用对偶变量）的标准误差显著低于未控制抽样方法的标准误差。因此，对偶变量法降低了模拟结果的方差，提高了模拟效率。

对偶变量技术包括，对于获得的每条样本路径，取其对偶路径。假设我们有两个随机样本`X[1]`和`X[2]`：
$${X}_{1}\left(1\right), {X}_{1}\left(2\right), \dots , {X}_{1}\left(n\right)$$
$${X}_{2}\left(1\right), {X}_{2}\left(2\right), \dots , {X}_{2}\left(n\right).$$
我们希望估计
$$\uptheta =\mathrm{E}\left[\text{h}\left(\mathrm{X}\right)\right].$$
一个无偏估计量由下式给出
$$\mathrm{X}\left(\text{i}\right)=\frac{{X}_{1}\left(i\right)+{X}_{2}(i)}{2}.$$
因此，
$$\mathrm{var}\left[\frac{\sum X\left(i\right)}{n}\right]$$
$$=\frac{var[X\left(i\right)]}{n}$$
$$=\frac{var\left[{X}_{1}\left(i\right)\right]+var[{X}_{2}\left(i\right)+2cov[{X}_{1}\left(i\right),{X}_{2}\left(i\right)]}{4n}<\frac{var[{X}_{1}\left(i\right)]}{n}.$$

为了减少样本均值的方差，我们应该取
$$\mathrm{cov}\left[{X}_{1}\left(i\right), {X}_{2}\left(i\right)\right]<var[{X}_{i}\left(i\right)]$$。
在对偶变量法中，我们将选择第二个样本，使得`X[1]`和`X[2]`不是独立同分布的，但`cov(X[1], X[2])`为负。因此，方差得以减少。

对偶变量法有两个优点。首先，它减少了生成 N 条路径所需的正态样本数量。其次，它降低了样本路径的方差，提高了准确性。需要记住的一个重要点是，当某些单调性条件不满足时，对偶抽样可能不会产生方差缩减。

我们使用电子表格来实现对偶变量法，如下所示。`G8`中的股票价格为
$$=\$\mathrm{B}\$3\,*\,\text{EXP}\left(\left(\$\mathrm{B}\$5-\$\text{B}\$6-0.5\,*\,\$\mathrm{B}\${7}^{2}\right)\,*\,\$\text{B}\$8+\$\mathrm{B}\$7\,*\,\text{SQRT}\left(\$\mathrm{B}\$8\right)\,*\,\text{F}8\right).$$
对偶变量法在`J8`中生成的另一个股票价格等于
$$=\$\mathrm{B}\$3\,*\,\text{EXP}\left(\left(\$\mathrm{B}\$5-\$\text{B}\$6-0.5\,*\,\$\mathrm{B}\${7}^{2}\right)\,*\,\$\text{B}\$8+\$\mathrm{B}\$7\,*\,\text{SQRT}\left(\$\mathrm{B}\$8\right)\,*\,\left(-\text{F}8\right)\right).$$
这两个公式中最重要的部分是随机变量。第一个使用`F8`，另一个使用–`F8`。

`H4`中由对偶变量法估计的看涨期权价值为
$$=\mathrm{EXP}\left(-\$\text{B}\$5\,*\,\$\mathrm{B}\$8\right)\,*\,\text{AVERAGE}\left(\mathrm{M}8:\text{M}107\right).$$

我们还在`I3`和`I4`中计算了蒙特卡洛模拟和对偶变量法的标准差。对偶变量法的标准差小于蒙特卡洛模拟的标准差。



此外，我们可以为对偶方法编写一个函数，以提高蒙特卡洛估计的精度。以下是代码：
![](img/505482_2_En_10_Figf_HTML.png)
我们可以在工作表中直接使用此函数来获得对偶方法的估计值。改变复制次数后，我们可以得到不同复制次数下的期权价格。
![](img/505482_2_En_10_Figg_HTML.png)
`K4`中对偶变量法的看涨期权价值公式为
![$$=\mathrm{MCCallAnti}(\text{B}3,\mathrm{ B}4,\text{ B}5,\mathrm{ B}6,\text{ B}8,\mathrm{ B}7, 1000).$$](img/505482_2_En_10_Chapter_TeX_Equu.png)

`K4`中的值比通过 100 次复制蒙特卡洛估计的`K3`更接近布莱克-斯科尔斯模型的值`K5`。

## 10.4 准蒙特卡洛模拟

准蒙特卡洛模拟是提高蒙特卡洛效率的另一种方法。这种模拟方法是使用低差异序列（也称为准随机序列或亚随机序列）来解决其他一些问题的方法。这与基于伪随机数序列的常规蒙特卡洛模拟形成对比。要生成`U(0,1)`变量，标准方法基于线性同余生成器。LCG 是一个过程，它给出一个初始值![$${z}_{0}$$](img/505482_2_En_10_Chapter_TeX_IEq2.png)，并通过一个公式生成下一个数字。公式为
![$${z}_{i}=\left(a\,*\,{z}_{i-1}+c\right) \left(mod m\right).$$](img/505482_2_En_10_Chapter_TeX_Equv.png)
例如，`15 mod 6 = 3`（整数除法的余数）。那么均匀随机数为
![$${U}_{i}=\frac{{z}_{i}}{m}.$$](img/505482_2_En_10_Chapter_TeX_Equw.png)

这个序列中没有任何随机性。首先，它必须从一个初始数字![$${z}_{0}$$](img/505482_2_En_10_Chapter_TeX_IEq3.png)（种子）开始。其次，生成器是周期性的。

逆变换法是将均匀变量转换为正态变量的一种通用方法。由于不知道其解析形式，我们无法有效地反转正态分布函数。一种过时的可能性（在一些教科书中仍然建议）是利用中心极限定理，通过对足够数量的均匀变量求和来生成正态随机数。计算效率会限制均匀变量的数量。另一种方法是 Box-Muller 方法。考虑两个独立变量`X,Y ~ N(0,1)`，并令`(R,θ)`为笛卡尔坐标`(X,Y)`在平面上的极坐标，使得
![$$\mathrm{d}={R}^{2}={X}^{2}+{Y}^{2}$$](img/505482_2_En_10_Chapter_TeX_Equx.png)
![$$\uptheta ={\mathrm{tan}}^{-1}\frac{Y}{X}$$](img/505482_2_En_10_Chapter_TeX_Equy.png)
Box-Muller 算法可以表示如下：

1.  生成两个独立的均匀随机变量`U1`和`U2 ~ U(0,1)`。
2.  设置`R² = -2 * log(U1)`和`θ = 2π * U2`。
3.  设置`X = R * cosθ`和`Y = R * sinθ`，则`X ~ N(0,1)`和`Y ~ N(0,1)`是独立的标准正态变量。

以下是生成 Box-Muller 正态随机数的 VBA 函数：
![](img/505482_2_En_10_Figh_HTML.png)
![](img/505482_2_En_10_Figi_HTML.png)

由 LCG 或更复杂算法产生的随机数根本不是随机的。因此，人们可以尝试设计替代的确定性数字序列，这些序列在某种意义上是均匀分布的。这个想法可以通过定义数字序列的差异性来更精确地表述。选择过程中的唯一技巧是，在选择每个新数字时，记住所有先前选择的数字的值。使用准随机抽样意味着基于样本的任何估计中的误差与`1/n`成正比，而不是与`1/sqrt(n)`成正比。

有许多准随机序列（低差异序列），如 Halton 序列、Sobol 序列、Faure 序列和 Niederreiter 序列。例如，Halton 序列是根据一种使用素数作为基数的确定性方法构建的。这里有一个简单的例子来创建以 2 为基数的 Halton 序列：

1.  将整数`n`表示为以`b`为基数的形式，其中`b`是素数：
    ![$$ \begin{aligned} {\text{n}} & = ( \ldots \; d_{4\;} d_{3} \;d_{2} \;d_{1} d_{0} )_{b} \\ & = \sum\nolimits_{k = 0}^{m} {d_{k} b^{k}.} \\ \end{aligned} $$](img/505482_2_En_10_Chapter_TeX_Equz.png)
    例如，![$$4={(1 0 0)}_{2}=1\,*\,{2}^{2}+0\,*\,{2}^{1}+0\,*\,{2}^{0}.$$](img/505482_2_En_10_Chapter_TeX_IEq4.png)

2.  反转数字并添加小数点以获得单位区间内的数字：
    ![$$ \begin{aligned} {\text{h}}({\text{n}},{\text{b}}) & = (0.d_{0\;} d_{1} \;d_{2} \;d_{3} d_{4}\; \ldots )_{b} \\ & = \sum\nolimits_{k = 0}^{m} {d_{k} b^{ - k + 1 } } . \\ \end{aligned} $$](img/505482_2_En_10_Chapter_TeX_Equaa.png)
    例如，![$${(0.001)}_{2}=1\,*\,\frac{1}{{2}^{3}}+0\,*\,\frac{1}{{2}^{2}}+0\,*\,\frac{1}{2}=\frac{1}{8}.$$](img/505482_2_En_10_Chapter_TeX_IEq5.png)

因此，我们得到 Halton 序列：
![$$ \begin{array}{*{20}c} {{\text{n}}:} & 1 & 2 & 3 & 4 & 5 & 6 & 7 & \ldots \\ {{\text{h}}({\text{n}},{2}):} & {{1}/{2}} & {{1}/{4}} & {{3}/{4}} & {{1}/{8}} & {{5}/{8}} & {{3}/{8}} & {{7}/{8}} & \ldots \\ \end{array} $$](img/505482_2_En_10_Chapter_TeX_Equab.png)
以下是生成 Halton 序列的函数：
![](img/505482_2_En_10_Figj_HTML.png)
在工作表中使用此函数，我们可以获得由 Halton 函数生成的序列号。此外，我们可以更改素数以从不同的基数获得 Halton 数。
![](img/505482_2_En_10_Figk_HTML.png)
`B4`中 Halton 数的公式为
![$$=\mathrm{halton}(\mathrm{A}4,2)$$](img/505482_2_En_10_Chapter_TeX_Equac.png)
这是基数为 2 时的第 16 个数字。我们可以将基数更改为 7，如`C4`所示。由 Halton 或随机生成器生成的两个独立数字可以构建一个联合分布。结果如下图所示。我们可以看到，从 Halton 序列生成的数字比从 Excel 中的随机生成器生成的数字更具差异性。
![](img/505482_2_En_10_Figl_HTML.png)
我们可以使用 Halton 序列和 Box-Muller 方法生成正态随机数。并创建期权到期时的股票价格。然后我们可以估计今天的期权价格。这个估计过程称为准蒙特卡洛模拟。以下函数可以完成此任务：
![](img/505482_2_En_10_Figm_HTML.png)
Halton 序列具有理想的特性。基于样本的任何估计中的误差与`1/M`成正比，而不是与![$$1/\sqrt{M}$$](img/505482_2_En_10_Chapter_TeX_IEq6.png)成正比，其中`M`是样本数量。我们比较了不同模拟次数下的蒙特卡洛估计、对偶变量法和准蒙特卡洛估计。在下表中，我们使用不同的复制次数（100、200、… 2000）为期权定价。下图是结果。
![](img/505482_2_En_10_Fign_HTML.png)



在 E 列，我们使用布莱克-斯科尔斯函数 `BSCall(S, X, r, q, T, sigma)` 作为基准。蒙特卡洛模拟函数 `MCCall(S, X, r, q, T, sigma, NRepl)` 用于 F 列。在 G 列，看涨期权价值通过反向变量函数 `MCCallAnti(S, X, r, q, T, sigma, NRepl)` 进行评估。准蒙特卡洛模拟函数 `QMCCallBM(S, X, r, q, T, sigma, NRepl)` 用于 H 列。

可以比较不同蒙特卡洛模拟的相对收敛性。E3:H22 范围内的数据可用于绘图。结果如下所示。
![](img/505482_2_En_10_Figo_HTML.png)

在上图中，我们可以看到蒙特卡洛估计比反向变量和准蒙特卡洛估计的波动性更大。

## 10.5 应用

二叉树方法非常适合为美式期权定价。然而，蒙特卡洛模拟适用于为路径依赖期权估值。在本节中，我们介绍蒙特卡洛模拟在路径依赖期权中的应用。

障碍期权是一种路径依赖期权，其收益取决于标的资产价格在特定时间段内是否达到某个价格水平。障碍期权有多种不同类型。它们可以分为敲出或敲入期权。这里我们以向下敲出看跌期权为例。

向下敲出看跌期权是一种看跌期权，如果资产价格跌破障碍 `S[b]`（`S[b] < S[0]` 且 `S[b] < X`），该期权即告失效。

$$\mathrm{P}={P}_{di}+{P}_{do}.$$

原则上，障碍可以连续监控；实际上，可能会采用定期监控。如果障碍可以连续监控，则某些障碍期权有可用的解析定价公式。

$${\mathrm{P}}_{do}=X{e}^{-rT}\left\{N\left({d}_{4}\right)-N\left({d}_{2}\right)-a\left[N\left({d}_{7}\right)-N\left({d}_{5}\right)\right]\right\}$$

$$-{\mathrm{S}}_{0}{e}^{-qT}\left\{N\left({d}_{3}\right)-N\left({d}_{1}\right)-b\left[N\left({d}_{8}\right)-N\left({d}_{6}\right)\right]\right\}$$

$$\mathrm{a}={({S}_{b}/{S}_{0})}^{-1+2r/{\sigma }^{2}}$$

$$\mathrm{b}={({S}_{b}/{S}_{0})}^{1+2r/{\sigma }^{2}}$$

$${\mathrm{d}}_{1}=\left[\mathrm{ln}\left({S}_{0}/X\right)+\left(r-q+{\sigma }^{2}/2\right)T\right]/(\sigma \sqrt{T})$$

$${d}_{2}={d}_{1}-\sigma \sqrt{T}$$

$${\mathrm{d}}_{3}=\left[\mathrm{ln}\left({S}_{0}/{S}_{b}\right)+\left(r-q+{\sigma }^{2}/2\right)T\right]/(\sigma \sqrt{T})$$

$${d}_{4}={d}_{3}-\sigma \sqrt{T}$$

$${\mathrm{d}}_{5}=\left[\mathrm{ln}\left({S}_{0}/{S}_{b}\right)-\left(r-q-{\sigma }^{2}/2\right)T\right]/(\sigma \sqrt{T})$$

$${d}_{6}={d}_{5}-\sigma \sqrt{T}$$

$${\mathrm{d}}_{7}=\left[\mathrm{ln}\left({S}_{0}X/{S}_{b}^{2}\right)-\left(r-q-{\sigma }^{2}/2\right)T\right]/(\sigma \sqrt{T})$$

$${d}_{8}={d}_{7}-\sigma \sqrt{T}$$

例如，一个执行价格为 `X`、在 `T` 时间单位后到期、障碍设置为 `S[b]` 的向下敲出看跌期权。`S[0]`、`r`、`q`、`σ` 具有通常的含义。

为了实现这一点，我们可以使用以下代码生成一个函数：
![](img/505482_2_En_10_Figp_HTML.png)

障碍期权通常与普通香草期权具有非常不同的特性。例如，有时希腊字母 vega 是负数。下面是显示此现象的电子表格。
![](img/505482_2_En_10_Figq_HTML.png)

单元格 E5 中向下敲出看跌期权的公式为

$$=\mathrm{DOPut}\left(\$\text{B}\$3, \$\mathrm{B} \$4, \$\text{B} \$5, \$\mathrm{B} \$6, \$\text{B} \$8,\mathrm{E}4, \$\text{E} \$2\right)$$

随着波动性增加，向下敲出看跌期权的价格可能会下降，因为股票更容易跌破障碍。我们可以在下图中看到这种影响。当波动性从 0.1 增加到 0.2 时，障碍期权价格上升。然而，当波动性从 0.2 增加到 0.3 时，障碍期权价格下降。

然而，连续监控的障碍期权是理论上的。在实践中，我们只能考虑定期监控的向下敲出看跌期权，假设在每个交易日结束时检查障碍。为了给障碍期权定价，我们必须生成一个股票价格过程，而不仅仅是到期价格。以下是根据随机数和霍尔顿序列生成两种资产价格过程的函数：
![](img/505482_2_En_10_Figr_HTML.png)
![](img/505482_2_En_10_Figs_HTML.png)

其中 `NSteps` 是从现在到期权到期的时间间隔数，`NRepl` 是要模拟的重复次数。输入参数后，我们就可以得到股票价格过程。下面我们为每种方法复制三个股票价格过程。每个过程有 20 个时间间隔。
![](img/505482_2_En_10_Figt_HTML.png)

因为此函数的输出是一个矩阵，我们应该按照以下步骤生成结果。首先，选择要输入数组公式的单元格范围，在本例中为 D1:F21。其次，输入要使用的公式，在本例中为 `AssetPaths(B3,B5,B6,B8,B7,20,3)`。最后，按 `Ctrl + Shift + Enter`。

现在，我们可以使用蒙特卡洛模拟来计算向下敲出看跌期权的价格。以下函数可以帮助我们完成此任务：
![](img/505482_2_En_10_Figu_HTML.png)

使用此函数，我们可以在工作表中将参数输入到函数中。或者我们可以直接在工作表中生成股票价格过程。下图显示了这两种结果。
![](img/505482_2_En_10_Figv_HTML.png)

单元格 H3 中由工作表估计的公式为

$$=\mathrm{AVERAGE}\left(\text{D}13:\mathrm{D}1012\right)\,*\,\text{EXP}\left(- \$\mathrm{B} \$5\,*\, \$\text{B} \$8\right).$$

单元格 H4 中由用户定义的 VBA 函数估计的公式为

$$=\mathrm{DOPutMC}\left(\text{B}3,\mathrm{B}4,\text{B}5,\mathrm{B}6,\text{B}8,\mathrm{ B}7,\text{ B}17,\mathrm{ B}15,\text{ B}16\right).$$

如果您想知道股票价格有多少次跨越障碍，以下是完成此工作的函数：
![](img/505482_2_En_10_Figw_HTML.png)

使用上述函数，我们可以在单元格 H5:I5 中得到两个结果。H5 是向下敲出看跌期权的价值，I5 是价格跨越障碍的次数。单元格 H5:I5 中期权价格和跨越次数的公式为

$$={\mathrm{DOPutMC}}\_2({\text{B}}3,{\mathrm{B}}4,{\text{B}}5,{\mathrm{B}}6,{\text{B}}8,{\mathrm{B}}7,{\text{B}}17,{\mathrm{B}}15,{\text{B}}16).$$

我们应该选中 H5:I5 范围，然后输入公式。最后，按 `[ctrl] + [shift] + [enter]`。然后我们就可以得到结果。



为了观察不同的穿越次数，我们设置了两个障碍值`Sb`。在第一种情况下，`Sb`等于 5。由于此情况下的障碍值`Sb`为 5，远低于执行价和股票价格，因此没有任何价格穿越该障碍。

![](img/505482_2_En_10_Figx_HTML.png)

在第二种情况下，`Sb`等于 35。我们可以看到，在这种情况下，`Sb = 35`接近执行价 40。因此，股票价格有 95 次穿越了该障碍。

![](img/505482_2_En_10_Figy_HTML.png)

## 10.6 总结

蒙特卡洛模拟包括使用随机数来生成随机股票价格。传统上，我们使用 Excel 中的随机数生成器`rand()`。然而，运行一次蒙特卡洛模拟需要大量时间。在本章中，我们介绍了对偶变量法以提高模拟效率。此外，由于随机数生成器产生的随机数并非均匀分布，我们生成了霍尔顿序列（一种非随机数），并使用 Box-Muller 方法生成正态样本。然后我们可以运行拟蒙特卡洛模拟，这能产生更小的估计误差。在应用中，我们将蒙特卡洛模拟应用于路径依赖期权。我们模拟了所有标的资产价格过程，以定价障碍期权——这是路径依赖期权的一种。

# 第三部分 Python、机器学习在金融衍生品与风险管理中的应用

© 作者，经 Springer Nature Switzerland AG 2023 独家许可 J. Lee 等著《Excel VBA、Python 与 R 精要》[`doi.org/10.1007/978-3-031-14283-3_11`](https://doi.org/10.1007/978-3-031-14283-3_11)

# 11. 回归的线性模型

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) Center for PBBEF Research, Morris Plains, NJ, USA
(2) National Tsing Hua University, Hsinchu, Taiwan
(3) College of Finance, Takming University of Science and Technology, Taipei City, Taiwan
(4) Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USA

John Lee (通讯作者) Email: johnleeexcelvba@gmail.com
Jow-Ran Chang Email: jrchang@mx.nthu.edu.tw
Lie-Jane Kao Email: ljkao@gs.takming.edu.tw
Cheng-Few Lee Email: cflee@business.rutgers.edu

## 11.1 引言

回归的目标是将目标值`y`预测为`d`维输入变量`x`的函数`f(x)`，其中底层函数`f`是未知的（Altman and Krzywinski 2015）。回归的例子包括使用通货膨胀`x`预测 GDP，以及使用患者的 X 光图像`x`预测是否患有癌症（`y = 0,1`）。前一个例子是目标变量`y`连续的回归问题，而后一个例子是分类问题。无论哪种情况，我们的目标都是为每个输入`x`选择一个特定的函数`f(x)`。多项式是用于近似底层函数`f`的广泛函数类中的一个具体例子。一个更有用的函数类被称为一组基函数的线性组合，这些基函数在参数上是线性的，但在输入变量上是非线性的，这为估计和预测目的提供了简单的解析性质。

为了选择底层函数的`f(x)`，我们引入损失`L[y, f(x)]`，最优函数`f(x)`是使损失函数最小化的那个。然而，损失函数`L`取决于问题是具有连续目标变量的回归还是分类（Altman and Krzywinski 2015）。在下一节中，我们从前者开始。接下来，我们将从一个具有连续目标变量`y`的回归问题开始，其中底层函数`f`被建模为一组基函数的线性组合。

本章分为以下几个部分。第 11.2 节讨论损失函数和最小二乘法，第 11.3 节讨论正则化最小二乘法——岭回归和 Lasso 回归，第 11.4 节讨论用于分类的逻辑回归：一个判别模型。第 11.5 节讨论 K 折交叉验证，第 11.6 节讨论基函数的类型。第 11.7 节考察分类中的准确性度量，第 11.8 节是一个 Python 编程示例。最后，第 11.9 节对本章进行总结。

## 11.2 损失函数与最小二乘法

考虑一个包含`N`个样本的训练数据集，输入为`{x[i] | i = 1, …, N} ⊂ R^(D)`，目标是模型函数`f(x[i])`与噪声`ε[i]`之和，即

$$ y_{i} = f({\varvec{x}}_{i} ) + \varepsilon_{i} $$

(11.1)

其中`1 ≤ i ≤ N`，`ε[1], …, ε[N]`是独立同分布的高斯噪声，均值为零，方差为`γ^(−1)`。在许多实际应用中，`d`维的`x`经过预处理，得到用一组基函数`ϕ(x) = ϕ[0, …, ϕM]'`表示的特征，模型输出为

$$ f({\varvec{x}}_{i} ) \, = \sum\nolimits_{j = 0}^{M} {\phi_{j} \left( {{\varvec{x}}_{i} } \right)w_{j} = \phi \left( {{\varvec{x}}_{i} } \right)^{^{\prime}} {\varvec{w}}} $$

(11.2)

其中`ϕ(x[i]) = ϕ[0, …, ϕM]'`是一组`M`个基函数`{ϕj | j = 0, …, M}`，`w = [w[0], …, w[M]]'`是相应的权重参数。通常，`ϕ0 = 1`，因此`w[0]`充当偏置项。常用的基函数在第 31–3 节给出。为了找到目标变量`y`的估计量`ŷ`，通常考虑平方误差损失函数

$$ L[y,\hat{y}\left( {\varvec{x}} \right)] = (y - \hat{y}({\varvec{x}}))^{2}. $$

假设估计量`ŷ`是使以下期望损失函数最小化的那个

$$ E\left( L \right) = \iint {L\left[ {y,\widehat{y}\left( {\varvec{x}} \right)} \right]p\left( {{\varvec{x}},y} \right)d{\varvec{x}}dy}, $$

(11.3)

其中`p(x, y)`是`x`和`y`的联合概率函数。由于(11.1)中的噪声`ε[1], …, ε[N]`是独立同分布的高斯噪声，均值为零，方差为`γ^(−1)`，可以证明，使(11.3)中的期望平方误差损失函数`E(L)`最小化的估计量`ŷ(x)`就是条件均值

$$ \hat{y}\left( {\varvec{x}} \right) = E\left( {y|{\varvec{x}}} \right) = f\left( {\varvec{x}} \right). $$



因此，与所有形式的回归分析一样，重点在于条件概率分布 `p(y|x)`，而非联合概率分布 `p(x, y)`。在下一节中，如果模型函数 `f(x)` 以 (11.2) 的形式给出，我们将讨论获取权重参数 `w` 估计值的过程，从而得到 `f(x)` 的模型估计。

## 11.3 正则化最小二乘——岭回归与 Lasso 回归

假设我们希望根据训练数据集 `(x[1], y[1]), …, (x[N], y[N])` 来估计 (11.1) 中的模型函数 `f(x)`。回顾 (11.1)，噪声 `ε₁`, …, `ε_N` 是 *独立同分布* 的高斯噪声，均值为零，方差为 `γ⁻¹`，因此条件概率分布 `p(y[i]|x[i])`，其中 1 `≤` *i* `≤` *N*，是均值为 `f(x[i])`、方差为 `γ⁻¹` 的高斯分布。假设模型函数 `f(x[i])` 由 (11.2) 给出，则联合似然函数为

```
exp{ϑ - (√γ / 2) * Σᵢ₌₁ᴺ (yᵢ - ϕ(xᵢ)w)²}
```

使期望损失函数 (11.3) 最小化的 `w` 估计值，就是使对数似然函数最大化的估计值

```
l = ϑ - (√β / 2) * Σᵢ₌₁ᴺ (yᵢ - ϕ(xᵢ)w)²
```

最大化对数似然函数 `l` 等价于最小化平方误差函数

```
Er₀(w) = Σᵢ₌₁ᴺ (yᵢ - ϕ(xᵢ)w)²
```

(11.4)

使平方误差函数最小化的权重参数 `w` 的估计值 `ŵ` 被称为最小二乘估计。

一个粗略的经验法则是，增加特征 `ϕ(x)` 的维度 *M* 会减小平方误差 `Er₀`，从而提高模型的拟合度。然而，这会增加模型复杂度并导致过拟合问题。当训练数据点数量有限时，过拟合问题变得更加普遍（Gruber 1998; Kaufman and Rosset 2014）。控制过拟合现象的一个解决方案是在误差函数中添加一个惩罚项，以阻止权重参数 `w` 取得过大的值。这种解决过拟合现象的技术称为正则化（Friedman et al. 2010）。通常使用两种类型的惩罚项，从而引出两种不同的回归情况（Coad and Srhoj 2020; Tibshirani 1997）：

1.  **岭回归**：修正后的平方误差函数为

    ```
    Er₁(w) = Σᵢ₌₁ᴺ (yᵢ - ϕ(xᵢ)w)² + λ Σⱼ₌₀ᴹ wⱼ²
    ```

    (11.5a)

2.  **Lasso 回归**：修正后的平方误差函数为

    ```
    Er₂(w) = Σᵢ₌₁ᴺ (yᵢ - ϕ(xᵢ)w)² + λ Σⱼ₌₀ᴹ |wⱼ²|
    ```

    (11.5b)

其中系数 `λ` 控制正则化项相对于平方误差项的重要性。

## 11.4 用于分类的逻辑回归：判别模型




首先考虑两个类别 `C[1]` 和 `C[2]` 的情况，我们希望基于模型函数 `f(x)` 对类别 `C[1]` 和 `C[2]` 进行分类（即目标 `y = 0,1`）。选择模型函数 `f(x)` 有两种方法（Hosmer 1997）。第一种方法，即生成模型方法，直接对联合概率密度函数 `p(x, y)` 进行建模。第二种方法，即判别模型方法，对后验类别概率进行建模。

$$ p\left( {C_{k} |{\varvec{x}}} \right) = \frac{{p\left( {{\varvec{x}}|C_{k} } \right)p\left( {C_{k} } \right)}}{{p\left( {{\varvec{x}}|C_{1} } \right)p\left( {C_{1} } \right) + p\left( {{\varvec{x}}|C_{2} } \right)p\left( {C_{2} } \right)}} $$

其中 `p(x|C[k])` 和 `p(C[k])` 分别是类别条件密度函数和先验概率，`k = 1,2`。逻辑回归方法是一种判别模型方法，其中后验概率 `p(C[1]|x)` 通过一个 `S` 形的 *逻辑 sigmoid* 函数 `σ(·)` 对特征或一组基函数 `ϕ(x) = [ϕ₀(x), …, ϕₘ(x)]'` 的线性函数进行建模，即

$$ p(C_{{1}} |{\varvec{x}}) = \sigma (f({\varvec{x}})), $$

(11.6) 其中 `f(x) = ϕ(xᵢ)w`，`σ` 是 *逻辑 sigmoid* 函数

$$ \sigma (a) = \frac{1}{{1 + e^{ - a} }}. $$

由于逻辑 sigmoid 的逆函数是 *logit* 函数，其表达式为

$$ a = {\text{ln}}\left( {\frac{\sigma }{1 - \sigma }} \right). $$

因此，对于 `1 ≤ i ≤ N`，我们有 `f(x[i]) = ϕ(xᵢ)w` 作为优势比

$$ \phi \left( {{\varvec{x}}_{i} } \right){\varvec{w}} = {\text{ln}}\left( {\frac{{\pi_{i} }}{{1 - \pi_{i} }}} \right), $$

其中 `π[i] = p(C[1]|x[i])`，`1 ≤ i ≤ N`。因此，(11.6) 被称为逻辑回归。对于训练数据集 `(x[1], y[1]), …, (x[N], y[N])`，似然函数为

$$ l = \prod\nolimits_{i = 1}^{N} {\pi_{i}^{{y_{i} }} \left( {1 - \pi_{i} } \right)^{{N - y_{i} }} } $$

通过对似然 `l` 取负对数，我们得到以交叉熵形式表示的误差函数

$$ E(l) = - \mathop \sum \limits_{i = 1}^{N} \left\{ {y_{i} ln\left( {\pi_{i} } \right) + \left( {N - y_{i} } \right)ln\left( {1 - \pi_{i} } \right)} \right\}. $$

(11.7)

由于 (11.6) 中逻辑 sigmoid 函数 `σ` 的非线性，交叉熵误差函数 (11.7) 没有闭式解。然而，由于交叉熵误差函数 (11.7) 是凹函数，因此存在唯一的最小值，并且可以应用一种高效的迭代技术，该技术基于牛顿-拉夫森迭代优化方案，通过计算误差函数 (11.7) 关于 `w` 的梯度来实现。

将二分类器扩展到 `K > 2` 个类别的分类，我们可以使用以下任一算法：

1.  一对多分类器：使用 `(K − 1)` 个二分类器，每个二分类器解决一个二分类问题，将类别 `C[k]` 与其他类别分开，`1 ≤ k ≤ K`。

2.  一对一分类器：使用 `K(K − 1)/2` 个二分类器，每对可能的类别对应一个分类器。

## 11.5 `K` 折交叉验证

交叉验证是一种重采样程序，用于在有限的数据样本上评估机器学习模型，以估计模型在用于对训练期间未使用的数据进行预测时的一般性能（Kohavi 1995）。该方法涉及将观测值集合随机划分为 `K` 个大小大致相等的组或折。第一折被视为验证集，该方法在剩余的 `K − 1` 折上进行拟合。因此，该过程通常被称为 `K` 折交叉验证。当选择一个特定的 `K` 值时，它可以在引用模型时替代 `K`，例如 `K = 10` 变为十折交叉验证。

交叉验证是一种流行的方法，因为它易于理解，并且通常比其他方法（如简单的训练/测试划分）产生更小的偏差。一般程序如下：

1.  随机打乱数据集；
2.  将数据集划分为 `K` 组；
3.  对于每一组
    1.  将该组作为留出集或测试集，其余组作为训练集；
    2.  在训练集上拟合模型，并在测试集上评估它；
    3.  保留评估分数并丢弃模型；
    4.  使用模型评估分数样本总结模型结果。

必须为你的数据样本仔细选择 `K` 值。选择不当的 `K` 值可能导致对模型的错误理解，例如具有高方差或高偏差的分数。选择 `K` 值的三种常见策略如下：

*   **代表性**：选择 `K` 值，使得每个训练/测试组的数据样本足够大，能够对更广泛的数据集具有统计代表性。

*   `K = 10`：将 `K` 值固定为 10，通过实验发现，这个值通常能产生具有低偏差和适度方差的模型估计。

*   `K = n`：将 `K` 值固定为数据集的大小 `n`，使每个测试样本都有机会被用作留出集。这种方法称为留一法交叉验证。

`K` 折交叉验证运行的结果通常用模型技能分数的平均值来总结。同时，包含分数方差的度量（如标准差或标准误差）也是一个好习惯。

## 11.6 基函数的类型

世界是复杂的，大多数回归问题并不真正线性映射到 `d` 维向量空间中的实值向量。为了克服这个问题，引入了将各种输入转换为数值向量的特征或基函数。三种类型的基函数如下：

1.  多项式基函数：`ϕⱼ(x) = xʲ`。
    全局性：`x` 的微小变化会影响所有基函数。

2.  高斯基函数：`ϕⱼ(x) = exp{ (x − μⱼ)² / (2s²) }`。
    局部性：`x` 的微小变化只影响附近的基函数。
    `μ[j]` 和 `s` 控制位置和尺度（宽度）。




3.  3.Logistic sigmoidal basis function:![$$ \phi_{j} \left( x \right) = \sigma \left\{ {\frac{{x - \mu_{j} }}{s}} \right\}, $$](img/505482_2_En_11_Chapter_TeX_Equl.png)

    其中 ![$$ \sigma \left( a \right) = \frac{1}{{1 + e^{ - a} }} $$](img/505482_2_En_11_Chapter_TeX_IEq16.png)

## 11.7 分类中的准确度度量

为简化起见，我们假设这是一个二分类问题，其中一项诊断测试用于区分患病个体（患者）和健康个体（对照组）。二元分类的准确度度量可以用以下四个值来描述：

*   TP 或真阳性，正确分类的患者数量；

*   TN 或真阴性，正确分类的对照组数量；

*   FP 或假阳性，被错误分类为患者的对照组数量；

*   FN 或假阴性，被错误分类为对照组的患者数量。

请注意，TP + TN + FP + FN = n，其中 *n* 是数据集中的样本数量。这些值可以排列成一个 2 × 2 的矩阵，称为列联表，如下所示：

![](img/505482_2_En_11_Figa_HTML.png)与列联表相关的四个误差度量如下：

1.  1.

    灵敏度（也称为召回率）定义为真阳性在所有阳性样本总数中的比例：

    灵敏度 = TP/(TP + FN)。

2.  2.

    特异度（也称为精确率）定义为真阳性在所有被分类为阳性的样本总数中的比例：

    特异度 = TP/(TP + FP)。

3.  3.

    正确分类的阳性实例的百分比：

    准确率 =(TP + TN)/*n.*

4.  4.

    F 分数旨在平衡灵敏度和特异度。它被定义为灵敏度和特异度的调和平均值，再乘以 2。

由于选择用于优化的准确度度量会极大地影响最佳模型的选择，因此应根据分析目标来确定合适的评分标准。在执行二分类问题的模型选择时，例如，为具有连续输出的分类器选择最佳阈值时，一个合理的标准是在假阳性和假阴性的数量之间找到一个折衷。受试者工作特征（ROC）曲线是真阳性率（即灵敏度）作为假阳性率（即所谓的误报率，计算为 FP/(FP + TN)）的函数的图形表示。一个好的分类器将由图中靠近左上角且远离对角线的点表示。与 ROC 曲线相关的一个指标是曲线下面积（AUC），对于完美分类器，其值等于 1，对于随机猜测，其值等于 0.5。

## 11.8 Python 编程示例

考虑来自台湾一家银行（现金和信用卡发行商）的信用卡持卡人 2005 年 10 月的支付数据集。在总共 25,000 个观测值中，有 5529 个观测值（22.12%）是违约支付的持卡人。因此，目标变量 *y* 是违约支付（是 = 1，否 = 0），解释变量是以下 23 个变量：

*   *X*[1]：给定信用额度（新台币）：包括个人消费信贷及其家庭（附属）信贷。

*   *X*[2]：性别（1 = 男性；2 = 女性）。

*   *X*[3]：教育程度（1 = 研究生院；2 = 大学；3 = 高中；4 = 其他）。

*   *X*[4]：婚姻状况（1 = 已婚；2 = 单身；3 = 其他）。

*   *X*[5]：年龄（年）。

*   *X*[6]-*X*[11]：2005 年 9 月至 4 月的过往付款历史；

    （还款状态的测量尺度如下：−1 = 按时还款；1 = 延迟一个月付款；2 = 延迟两个月付款；...；8 = 延迟八个月付款；9 = 延迟九个月及以上付款）。

*   *X*[12]–*X*[17]：2005 年 9 月至 4 月的账单金额。

*   *X*[18]–*X*[23]：2005 年 9 月至 4 月的先前付款金额（新台币）。

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2023J. Lee et al.Essentials of Excel VBA, Python, and R[`doi.org/10.1007/978-3-031-14283-3_12`](https://doi.org/10.1007/978-3-031-14283-3_12)

# 12. 核线性模型

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )(1)Center for PBBEF Research, Morris Plains, NJ, USA(2)National Tsing Hua University, Hsinchu, Taiwan(3)College of Finance, Takming University of Science and Technology, Taipei City, Taiwan(4)Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USAJohn Lee (Corresponding author)Email: johnleeexcelvba@gmail.comJow-Ran ChangEmail: jrchang@mx.nthu.edu.twLie-Jane KaoEmail: ljkao@gs.takming.edu.twCheng-Few LeeEmail: cflee@business.rutgers.edu

## 12.1 引言

核的概念由 Aizerman 等人（1964）引入模式识别领域。它由 Boser 等人（1992）在大间隔分类器的背景下重新引入机器学习。核的概念使我们能够构建许多著名算法的有趣扩展。这些著名算法要求原始数据通过用户指定的特征映射显式地转换为表示。相反，核方法只需要一个用户指定的相似性函数，该函数作用于原始表示中的数据点对。原始数据的这种对偶表示引出了核技巧，它使它们能够在高维、隐式的特征空间中操作，而无需计算数据在该空间中的坐标，而是通过简单地计算特征空间中所有数据对图像之间的内积来实现。任何线性模型都可以通过应用核技巧转换为非线性模型：用核函数替换其特征（预测变量）。

能够使用核操作的算法包括核回归、高斯过程回归、支持向量机、主成分分析（PCA）、谱聚类、线性自适应滤波器等。下面将介绍核方法的思想及其应用。

本章的结构如下。第 12.2 节讨论构建核。第 12.3 节讨论核回归的 Nadaraya-Watson 模型，第 12.4 节讨论相关向量机，第 12.5 节讨论用于回归的高斯过程。第 12.6 节讨论支持向量机，第 12.7 节讨论 Python 编程。

## 12.2 构建核



一个核函数对应于某个特征空间中的标量积。对于基于固定非线性特征空间映射 $\phi ({\varvec{x}})$ 的模型，其对应的核函数是内积 $k\left( {{\varvec{x}},{\varvec{x}}^{\prime } } \right) = \phi ({\varvec{x}})^{{\text{T}}} \cdot \phi \left( {{\varvec{x}}^{\prime } } \right)$。显然，核函数关于其自变量是对称的，即 $k\left( {{\varvec{x}},{\varvec{x}}^{\prime } } \right) = k\left( {{\varvec{x}}^{\prime } ,{\varvec{x}}} \right)$。一些例子包括：

1.  **线性核**—$k\left( {{\varvec{x}},{\varvec{x}}^{\prime } } \right) = {\varvec{x}}^{{\text{T}}} \cdot {\varvec{x}}^{\prime }$。

2.  **多项式核**—$k\left( {{\varvec{x}},{\varvec{x}}^{\prime } } \right) = \left( {{\varvec{x}}^{{\text{T}}} \cdot {\varvec{x}}^{\prime } + 1} \right)^{d}$，其中 *d* 是多项式的次数。

还有许多其他常用形式的核函数。一类核函数被称为平稳核，它们满足 $k\left( {{\varvec{x}}, \cdot {\varvec{x}}^{\prime } } \right) = \phi \left( {{\varvec{x}} - {\varvec{x}}^{\prime } } \right)$。换句话说，平稳核仅仅是自变量之差的函数，因此对输入空间的平移具有不变性。另一类涉及径向基函数，它们仅依赖于自变量之间距离（通常是欧几里得距离）的大小，因此 $k\left( {{\varvec{x}},{\varvec{x}}^{\prime } } \right) = \varphi \left( {\left\| {{\varvec{x}} - {\varvec{x}}^{\prime } } \right\|} \right)$。最著名的例子是高斯核：

3.  **高斯核**—$k\left( {{\varvec{x}},{\varvec{x}}^{\prime } } \right) = \exp \left( { - \gamma \left\| {{\varvec{x}} - {\varvec{x}}^{\prime } } \right\|^{2} } \right)$。

## 12.3 核回归（Nadaraya–Watson 模型）

径向基函数仅依赖于到中心点的径向距离（通常是欧几里得距离），其引入是为了实现精确的函数插值（Powell 1987）。考虑一个包含 *N* 个样本的训练数据集，{***x***[*i*]|*i* = 1, …, *N*} 是输入；{*y*[*i*]|*i* = 1, …, *N*} 是对应的目标值。目标是找到一个平滑函数 *f*(***x***)，使其尽可能接近地拟合每个目标值，这可以通过将 *f*(***x***) 表示为径向基函数的线性组合来实现，每个基函数以一个数据点为中心：$f({\varvec{x}}) = \sum\limits_{j = 1}^{N} \phi \left( {{\varvec{x}} - {\varvec{x}}_{i} } \right)y_{j}$ (12.1)，其中 *ϕ* 是径向基函数。由于输入 {***x***[*i*]|*i* = 1, …, *N*} 含有噪声，核回归模型 (12.1) 可以从不同的角度来处理：从核密度估计开始，其中联合密度函数由 $p({\varvec{x}},y) = \frac{1}{N}\sum\limits_{j = 1}^{N} h \left( {{\varvec{x}} - {\varvec{x}}_{i} ,y - y_{j} } \right)$ 给出，*h* 是分量密度函数。假设对于所有 ***x***，有 $\int h ({\varvec{x}},y)ydy = 0$。回归函数 *f*(***x***) 现在是目标变量 *y* 在给定输入变量 ***x*** 下的条件均值，即 $f({\varvec{x}}) = E[y\left| {\varvec{x}} \right.] = \frac{{\int p ({\varvec{x}},y)ydy}}{{\int h ({\varvec{x}},y)dy}} = \sum\limits_{j = 1}^{N} k \left( {{\varvec{x}},{\varvec{x}}_{i} } \right)y_{j}$ (12.2)，其中核函数 $k\left( {{\varvec{x}},{\varvec{x}}_{i} } \right) = \frac{{g\left( {{\varvec{x}} - {\varvec{x}}_{i} } \right)}}{{\mathop \sum \nolimits_{j = 1}^{N} g\left( {{\varvec{x}} - {\varvec{x}}_{j} } \right)}}$ (12.3)，且 $g\left( {\varvec{x}} \right) = \smallint h\left( {{\varvec{x}},y} \right)dy$。式 (12.2) 被称为 Nadaraya–Watson 模型，或核回归（Nadaraya 1964; Watson 1964）。对于局部核函数，它具有给靠近 ***x*** 的数据点赋予更大权重的特性。

分量密度 *h*(***x***, *y*) 的一个例子是标准正态密度。更一般的联合密度 *p*(***x***, *y*) 涉及高斯混合模型，其中混合模型的分量数量可以少于训练集点的数量，从而得到一个对测试数据点评估更快的模型。

## 12.4 相关向量机



相关向量机（Relevance Vector Machine, RVM）是一种用于回归和分类的贝叶斯稀疏核技术，由 Tipping 于 2001 年提出。作为一种贝叶斯方法，它通过使用非正常分层先验并优化超参数来产生稀疏解。更具体地说，给定一个包含*N*个样本的训练数据集，其输入为![$$\left\{ {{\varvec{x}}_{i} \left| {i = 1_{{z_{{\text{mimi }}} }} N} \right.} \right\} \subset R^{D} ,$$](img/505482_2_En_12_Chapter_TeX_IEq9.png)，目标是模型输出*f*(***x***[*i*])与噪声*ε*[*i*]之和，即![$$ y_{i} = f\left( {{\varvec{x}}_{i} } \right) + \varepsilon_{i} $$](img/505482_2_En_12_Chapter_TeX_Equd.png)，其中 1 ≤ *i* ≤ *N*，模型输出为![$$ f\left( {{\varvec{x}}_{i} } \right) = \sum\limits_{j = 1}^{N} {\phi_{j} } \left( {{\varvec{x}}_{i} } \right)w_{j} = \phi \left( {{\varvec{x}}_{i} } \right){\varvec{w}} $$](img/505482_2_En_12_Chapter_TeX_Equ4.png) (12.4)。这里![$$\phi \left( {{\varvec{x}}_{i} } \right)^{\prime } = \left[ {\phi_{1} \left( {{\varvec{x}}_{i} } \right), \ldots ,\phi_{N} \left( {{\varvec{x}}_{i} } \right)} \right]$$](images/505482_2_En_12_Chapter/505482_2_En_12_Chapter_TeX_IEq10.png)是一组*N*个基函数![$$\left\{ {\phi_{j} \left( {{\varvec{x}}_{i} } \right)\left| {j = 1, \ldots ,N} \right.} \right\}$$](img/505482_2_En_12_Chapter_TeX_IEq11.png)，而![$${\varvec{w}} = \left[ {w_{1} , \ldots ,w_{N} } \right]^{\prime }$$](images/505482_2_En_12_Chapter/505482_2_En_12_Chapter_TeX_IEq12.png)是对应的权重，*ε*[1], …, *ε*[*N*]是独立同分布的高斯噪声，均值为零，方差为![$$\beta^{ - 1}$$](img/505482_2_En_12_Chapter_TeX_IEq13.png)。这里的基函数由核函数给出，每个核函数与训练集中的一个数据点相关联。假设权重***w***的先验分布为高斯分布![$$ p({\varvec{w}}\left| A \right.)\sim N\left( {{\mathbf{0}},A^{ - 1} } \right) $$](img/505482_2_En_12_Chapter_TeX_Equ5.png) (12.5)，其中*A* = *diag*[*α*[1], …, *α*[*N*]]是一个对角矩阵，其精度超参数为*α*[1], …, *α*[*N*]。*N*个模型输出可以表示为![$$\left[ {f\left( {{\varvec{x}}_{1} } \right), \ldots ,f\left( {{\varvec{x}}_{N} } \right)} \right]^{\prime } = \Phi {\varvec{w}}$$](images/505482_2_En_12_Chapter/505482_2_En_12_Chapter_TeX_IEq14.png)，其中Φ是*N* × *N*矩阵，其第(*i*, *j*)个元素为![$$\Phi_{ij} = \phi_{j} \left( {{\varvec{x}}_{i} } \right),1 \le i,j \le N$$](img/505482_2_En_12_Chapter_TeX_IEq15.png)。似然函数为![$$ p({\varvec{y}}\left| {\varvec{w}} \right.)\sim N\left( {\Phi {\varvec{w}},\beta^{1} I_{N} } \right) $$](img/505482_2_En_12_Chapter_TeX_Equ6.png) (12.6)，其中![$${\varvec{y}} = \left[ {y_{1} , \ldots ,y_{N} } \right]^{\prime }$$](images/505482_2_En_12_Chapter/505482_2_En_12_Chapter_TeX_IEq16.png)是目标值。*α*[1], …, *α*[*N*]和*β*的值通过证据近似来估计，即最大化边缘似然函数![$$ \smallint p\left( {{\varvec{w}}{|}A} \right)p\left( {{\varvec{y}}{|}{\varvec{w}}} \right)d{\varvec{w}}. $$](img/505482_2_En_12_Chapter_TeX_Equ7.png) (12.7)。后验分布*p*(***w***|***y***)与先验*p*(***w***|*A*)和似然(12.6)的乘积成正比，其表达式为![$$ p({\varvec{w}}\left| {\mathbf{y}} \right.)\sim N\left( {{\varvec{m}},S_{N} } \right) $$](img/505482_2_En_12_Chapter_TeX_Equ8.png) (12.8)，其中![$${\varvec{m}} = \beta S_{N} {{\varvec{\Phi}}}^{\prime } {\varvec{y}}$$](img/505482_2_En_12_Chapter_TeX_IEq17.png)和![$$S_{N} = \left[ {A + \beta \Phi^{\prime } \Phi } \right]^{ - 1}$$](images/505482_2_En_12_Chapter/505482_2_En_12_Chapter_TeX_IEq18.png)分别是***m***的后验均值和协方差。

在估计*α*[1], …, *α*[*N*]和*β*的过程中，一部分超参数{*α*[*i*]}会被驱动到较大的值，因此对应于较大*α*[*i*]的权重参数*w*[*i*]（1 ≤ *i* ≤ *N*）的后验分布均值和方差均为零。因此，参数*w*[*i*]和对应的基函数![$$\phi_{i} ({\mathbf{x}}),1 \le i \le N$$](img/505482_2_En_12_Chapter_TeX_IEq19.png)被从模型中移除，在对新输入进行预测时不起作用，这最终导致了稀疏性。另一方面，与非零权重*w*[*i*]相关联的样本***x***[*i*]被称为“相关”向量。换句话说，RVM 通过超参数*α*[*i*]（1 ≤ *i* ≤ *N*）满足了*自动相关性确定*（ARD）原则（Tipping 2001）。

给定后验分布![$$p({\varvec{w}}\left| {\varvec{y}} \right.)$$](img/505482_2_En_12_Chapter_TeX_IEq20.png)，在新测试输入![$${\varvec{x}}_{*}$$](img/505482_2_En_12_Chapter_TeX_IEq23.png)处![$$y_{*}$$](img/505482_2_En_12_Chapter_TeX_IEq22.png)的预测分布![$$p\left( {y_{*} \left| {\varvec{x}} \right._{*} ,{\varvec{y}}} \right)$$](img/505482_2_En_12_Chapter_TeX_IEq21.png)，是通过将似然![$$p\left( {y_{*} \left| {{\varvec{x}}_{*} } \right.} \right)$$](img/505482_2_En_12_Chapter_TeX_IEq24.png)在后验分布![$$p({\varvec{w}}\left| {\varvec{y}} \right.)$$](img/505482_2_En_12_Chapter_TeX_IEq25.png)上积分得到的，可以表示为![$$ p\left( {y_{*} \left| {\varvec{x}} \right._{*} ,{\varvec{y}}} \right)\sim N\left( {{\varvec{m}}^{\prime } \phi \left( {{\mathbf{x}}_{*} } \right),\sigma_{*}^{2} } \right) $$](img/505482_2_En_12_Chapter_TeX_Equ9.png) (12.9)，其中预测分布的方差为![$$ \sigma_{*}^{2} = \frac{1}{\beta } + \phi^{\prime}\left( {{\varvec{x}}_{*} } \right)S_{N} \phi \left( {{\varvec{x}}_{*} } \right). $$](img/505482_2_En_12_Chapter_TeX_Equ10.png) (12.10)。这里*S*[*N*]是(12.7)中给出的后验协方差。

如果*N*个基函数![$$\phi ({\varvec{x}}) = \left[ {\phi_{1} ({\varvec{x}}), \ldots ,\phi_{N} ({\varvec{x}})} \right]$$](images/505482_2_En_12_Chapter/505482_2_En_12_Chapter_TeX_IEq26.png)以训练数据集*N*个样本的输入{***x***[*i*]|*i* = 1, …, *N*}为中心局部化，那么当测试输入![$${\varvec{x}}_{*}$$](img/505482_2_En_12_Chapter_TeX_IEq27.png)位于远离这*N*个中心的区域时，(12.10)中第二项的贡献会变小，只剩下噪声贡献 1/*β*。换句话说，当模型在训练数据集*N*个中心所占据的区域之外进行外推时，它对自己的预测会变得非常自信，这通常是一种不理想的行为。因此，在下一节中，我们将考虑一个更合适的模型，即高斯过程回归，以避免 RVM 的这种不良行为。

## 12.5 用于回归的高斯过程



基于非退化核函数的高斯过程回归是一种非参数方法，因此无需使用参数化模型 `f({\varvec{x}}) = w^{\prime } {\mathbf{\varvecphi }}({\varvec{x}})`（见公式 12.4）。我们不再对 `w` 施加先验分布，而是直接对模型输出 `{\varvec{f}} = \left[ {f\left( {{\varvec{x}}_{1} } \right), \ldots ,f\left( {{\varvec{x}}_{N} } \right)} \right]^{\prime }` 施加先验分布，即：
`p({\varvec{f}})\sim N\left( {{\mathbf{0}}_{N} ,K} \right)` (12.11)
其中协方差矩阵 `K` 是一个格拉姆矩阵，其元素为 `K_{ij} = k\left[ {f\left( {{\varvec{x}}_{i} } \right),f\left( {{\varvec{x}}_{j} } \right)} \right]`，`1 \le i \le j \le N`，`k` 是一个核函数。回顾目标值 `y_{i} = f\left( {{\varvec{x}}_{i} } \right) + \varepsilon_{i} ,1 \le i \le N`，其中 `\varepsilon_{1}`, …, `\varepsilon_{N}` 是独立同分布的高斯噪声，均值为零，方差为 `\beta^{ - 1}`。因此，预测分布可以表示为 `p\left( {y_{*} \left| {{\varvec{x}}_{*} } \right.,{\varvec{y}}} \right)\sim N\left( {m_{G} ,\quad \sigma_{**}^{2} } \right)`，其中
`m_{G} = {\varvec{k}}^{*} \left[ {K + \beta I_{N} } \right]^{ - 1} {\varvec{y}}` (12.12)
`\sigma_{**}^{2} = k\left[ {{\varvec{x}}_{*} ,{\varvec{x}}_{*} } \right] - {\varvec{k}}^{*\prime } \left[ {K + \beta I_{N} } \right]^{ - 1} {\varvec{k}}^{*}` (12.13)
这里 `{\varvec{k}}^{*\prime}` 是行向量 `{\varvec{k}}^{*\prime } = \left( {k\left[ {{\varvec{x}}_{1} ,{\varvec{x}}_{*} } \right], \ldots ,k\left[ {{\varvec{x}}_{N} ,{\varvec{x}}_{*} } \right]} \right)`。`I_{N}` 是 `N \times N` 的单位矩阵。如果 `N \times N` 的协方差矩阵 `K` 是退化的，即 `K` 可以由一组有限的基函数展开，即：
`K = \Phi \Sigma \Phi^{\prime }`
其中 `\Phi` 是 `N \times M` 矩阵，其第 `(i, j)^{th}` 个元素为 `\Phi_{ij} = \phi_{j} \left( {{\varvec{x}}_{i} } \right),1 \le i \le N,1 \le j \le M;\left\{ {\phi_{1} ({\varvec{x}}),\phi_{M} ({\varvec{x}})} \right\}` 是一组 `M` 个基函数；`\Sigma` 是一个 `M \times M` 的对角矩阵。可以证明，当 `{\varvec{k}}^{*\prime}` 处于协方差矩阵 `K` 的零特征值对应的特征向量方向时，预测方差（公式 12.13）会更小，即当 `\Phi^{\prime}{\varvec{k}}^{*} = 0` 时，预测方差（公式 12.13）更小。如果 `\Phi` 中的基函数是局部基函数，那么会遇到与 RVM 相同的问题，即当模型在基函数所占区域之外进行外推时，会变得对其预测非常自信。基于上述原因，在采用高斯过程回归时，通常考虑使用基于非退化核函数的协方差矩阵 `K`。

然而，由于缺乏*自动相关性确定*（ARD）机制，高斯过程回归的主要局限性在于其内存需求和计算需求分别随着训练样本数量 `N` 的平方和立方增长。为了克服这些计算限制，近年来许多学者提出了大量的稀疏近似方法（Csat´o and Opper 2002; Seeger et al. 2003; Qui˜nonero-Candela and Rasmussen 2005; Snelson and Ghahramani 2006）。

## 12.6 支持向量机

支持向量机（SVMs）是由 Vapnik（1997）开发的、在工业应用中使用最广泛的分类算法之一，是一种监督机器学习模型，用于分析数据以进行分类和回归分析。作为一种非概率二元线性分类器，给定一组训练样本，每个样本被标记为属于两个类别之一。SVM 学习算法将训练样本映射到空间中的点，以最大化两个类别之间间隔的宽度。然后，新的样本被映射到同一空间，并根据它们落在间隔的哪一侧来预测其所属类别。



更具体地说，一个数据点 `x` 被视为一个 `p` 维向量，并假设我们有 `N` 个数据点 `x[1]`, …, `x[N]`，其中 `f(x_i) = ϕ(x_i)w + b`，这里 `ϕ(x)` 表示一个固定的特征空间变换，`b` 是偏置参数。这 `N` 个数据点 `x[1]`, …, `x[N]` 被标记了它们的类别 `y[i]`，其中 `y[i] ∈ {-1, 1}`，`1 ≤ i ≤ N`。我们希望找到一个 (`p`-1) 维超平面，根据这些数据点的类别将它们分开。存在许多可能将这 `N` 个数据点的两个类别分开的超平面。最佳的是那个能代表两个类别数据点之间最大间隔或间隔的超平面。如果这样的超平面存在，它被称为*最大间隔超平面*，其定义的线性分类器被称为*最大间隔分类器*；或者等价地，*最优稳定性感知器*。直观上，一个好的分离是由与任何类别最近的训练数据点（即所谓的函数间隔）具有最大距离的超平面实现的。

更正式地说，假设分离两个类别数据点的超平面由 `f(x) = 0` 给出，那么数据点 `x` 到超平面 `f(x) = 0` 的垂直距离形式为 `|f(x)| / ||w|| = y[ϕ(x)w + b] / ||w||` (12.14)，其中 `y` 是数据点 `x` 的标签。现在，间隔被定义为到数据集中最近数据点（比如 `x[n]`，`1 ≤ n ≤ N`）的垂直距离。参数 `w` 和 `b` 是使 (12.14) 中间隔最大化的那些参数。优化问题等价于最小化 `||w||²`，约束条件是对于所有 `1 ≤ i ≤ N`，`y_i [ϕ(x_i)'w + b] ≥ 1` (12.15)。在等式成立的情况下，约束被称为活跃的，而对于其余情况则被称为不活跃的。任何等式成立的数据点被称为支持向量，其余数据点在对新数据点进行预测时不发挥作用。根据定义，总会至少有一个活跃约束，因为总会有一个最近点，并且一旦间隔被最大化，将至少有两个活跃约束。

(12.15) 中最大间隔问题的对偶表示是最大化 `∑_{i=1}^{N} a_i - ∑_{i=1}^{N} ∑_{j=1}^{N} a_i a_j y_i y_j k(x_i, x_j)` (12.16)，约束条件为对于所有 `1 ≤ i ≤ N`，`a[i] ≥ 0`，且 `∑_{i=1}^{N} a_i y_i = 0` (12.17)，其中核函数 `k(x_i, x_j) = ϕ(x_i)ϕ(x_j)`。要解决最大化问题 (12.16)–(12.17)，需要二次规划技术。

一旦解决了最大化问题 (12.16)–(12.17)，权重参数为 `w = ∑_{i=1}^{N} a_i y_i ϕ(x_i)`。

为了使用训练好的模型对新数据点 `x` 进行分类，我们评估 `wϕ(x) + b` 的符号。由于 `ŷ[wϕ(x) + b] > 0`，因此如果 `[wϕ(x) + b] > 0`，则 `ŷ ≥ 0`，否则 `ŷ ≤ 0`。

虽然上述我们考虑的是线性超平面，但经常发生的情况是，要区分的集合在该空间中不是线性可分的。除了线性分类之外，目标函数 (12.16) 的公式允许支持向量机使用所谓的核技巧有效地执行非线性分类，隐式地将它们的输入映射到高维特征空间。有人提出将原始有限维空间映射到一个高得多的空间，大概是为了使在该空间中的分离更容易。为了保持计算负载合理，映射被设计成使得输入数据点对的点积由适合问题的核函数定义。

## 12.7 Python 编程

考虑来自台湾一家银行（现金和信用卡发行商）的信用卡持卡人 2005 年 10 月的支付数据集。在总共 25,000 个观测值中，5529 个观测值（22.12%）是违约支付的持卡人。因此，目标变量 `y` 是违约支付（是 = 1，否 = 0），解释变量是以下 23 个变量：

*   `X[1]`：给定信用额度（新台币）：包括个人消费信贷及其家庭（附属）信用。
*   `X[2]`：性别（1 = 男性；2 = 女性）。
*   `X[3]`：教育程度（1 = 研究生院；2 = 大学；3 = 高中；4 = 其他）。
*   `X[4]`：婚姻状况（1 = 已婚；2 = 单身；3 = 其他）。
*   `X[5]`：年龄（年）。
*   `X[6]`-`X[11]`：2005 年 9 月至 4 月的过去支付历史。（还款状态的测量尺度为：−1 = 按时还款；1 = 逾期一个月；2 = 逾期两个月；...；8 = 逾期八个月；9 = 逾期九个月及以上）。
*   `X[12]`-`X[17]`：2005 年 9 月至 4 月的账单金额。
*   `X[18]`-`X[23]`：2005 年 9 月至 4 月的先前支付金额（新台币）。

## 12.8 核线性模型与支持向量机

我们将使用 `DefaultCard.csv` 数据集。该数据集包含 23 个特征。它还包含一个二元类别 `y`（"Default"）（是 = 1 或 否 = 0）。

**问题 1**

*   为该数据集创建一个配对图。
*   创建一个条形图，显示每列与 `y` 之间的相关性。
*   选择相关性最高的 2 个字段（使用相关性的绝对值）并创建 `X`。
*   使用 `MinMaxScaler` 对 `X` 进行缩放。注意这将输出一个 `np.array`。
*   再次将其转换为 DataFrame 并适当地重命名列。
*   为 `X8`–`X9` 创建一个按 "Default" 着色的配对图。



![](img/505482_2_En_12_Figb_HTML.png)![](img/505482_2_En_12_Figc_HTML.png)**问题 2a. 获取 X1–X11 与 y 之间的“相关性”；并绘制条形图**![](img/505482_2_En_12_Figd_HTML.png)![](img/505482_2_En_12_Fige_HTML.png)**问题 2b. 对“相关性”进行排序（考虑/不考虑绝对值）**![](img/505482_2_En_12_Figf_HTML.png)**问题 2c. 找出与 y 的绝对相关性最大的两个 x 特征；并获取特征矩阵 X**![](img/505482_2_En_12_Figg_HTML.png)**问题 2D. 使用 MinMaxScaler 对这两个特征进行重新缩放。将 X 更改为 DataFrame，并将这两个特征的标题更改为 “xxx_scaled”**![](img/505482_2_En_12_Figh_HTML.png)**问题 3. 找出线性 SVC 分类器在此数据集上的决策边界。**

*   将线性支持向量机分类器拟合到 `X`、`y`。

*   从 `X` 中选取 900 个样本。获取对应的 `y` 值。将它们存储在变量 `X_default` 和 `y_default` 中。这是因为原始数据集太大，会导致绘图过于拥挤。

*   修改 `y_default` 并获取新的 `y_color`，使其值为 “red” 代替 1，以及 ‘yellow’ 代替 0。

*   绘制 `X_default` 列的散点图。使用关键字参数 “color = y_default” 对样本进行颜色编码。

![](img/505482_2_En_12_Figi_HTML.png)![](img/505482_2_En_12_Figj_HTML.png)**问题 4. 拟合高斯核 SVC 并查看决策边界如何变化**

*   将问题 3 中的代码片段整合到一个函数中，该函数接收一个估计器、`X` 和 `y`，并生成带有决策边界的最终图表。步骤如下

    1.  拟合模型

    2.  从 `X` 和对应的 `y` 中获取 900 条记录的样本

    3.  创建网格，预测，使用 `ax.contourf` 绘图

    4.  添加散点图

*   复制粘贴代码后，请确保完成的函数使用你输入的 `estimator`，而不是你构建的 `LinearSVC` 模型。

*   对于以下 `gamma` 值，创建高斯核 SVC 并绘制决策边界。

*   `gammas = [10, 20, 100, 200]`

*   保持 `gamma` 不变，对于不同的 `C` 值，绘制决策边界。你可以尝试

*   `Cs = [0.1, 1, 10, 50]`

![](img/505482_2_En_12_Figk_HTML.png)![](img/505482_2_En_12_Figl_HTML.png)![](img/505482_2_En_12_Figm_HTML.png)![](img/505482_2_En_12_Fign_HTML.png)![](img/505482_2_En_12_Figo_HTML.png)**问题 5 拟合度为 5 的多项式核 SVC 并查看决策边界如何变化**

*   使用上一题中的绘制决策边界函数，并尝试多项式核 SVC

*   对于不同的 `C` 值，绘制决策边界。你可以尝试 `Cs = [0.1, 1, 10, 50]`

*   尝试找出一个能给出最佳决策边界的 `C` 值

![](img/505482_2_En_12_Figp_HTML.png)![](img/505482_2_En_12_Figq_HTML.png)![](img/505482_2_En_12_Figr_HTML.png)**问题 6a. 尝试调整 svm 核的超参数**

*   获取完整数据集。进行测试集和训练集划分。对于不同的 `Cs = [0.1, 1, 10, 100]` 值，比较精确率、召回率、F1 分数、准确率和混淆矩阵。对于不同的 `gammas = [10, 20, 100, 200]` 值，比较精确率、召回率、F1 分数、准确率和混淆矩阵。

**问题 6b. 进行 5 折交叉验证**

**问题 6c. 使用 gridsearchcv 遍历各种参数值运行数据**

*   获取 `gammas = [10, 20, 100, 200]` 和 `Cs = [0.1, 1, 10, 100]` 各种组合在数据集上的均值和标准差

*   打印训练集中的最佳参数

![](img/505482_2_En_12_Figs_HTML.png)![](img/505482_2_En_12_Figt_HTML.png)![](img/505482_2_En_12_Figu_HTML.png)![](img/505482_2_En_12_Figv_HTML.png)![](img/505482_2_En_12_Figw_HTML.png)![](img/505482_2_En_12_Figx_HTML.png)![](img/505482_2_En_12_Figy_HTML.png)![](img/505482_2_En_12_Figz_HTML.png)![](img/505482_2_En_12_Figaa_HTML.png)![](img/505482_2_En_12_Figab_HTML.png)© 作者，根据 Springer Nature Switzerland AG 2023 的独家许可 J. Lee 等。Excel VBA、Python 和 R 精要[`doi.org/10.1007/978-3-031-14283-3_13`](https://doi.org/10.1007/978-3-031-14283-3_13)

# 13. 神经网络与深度学习算法

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )(1)Center for PBBEF Research, Morris Plains, NJ, USA(2)National Tsing Hua University, Hsinchu, Taiwan(3)College of Finance, Takming University of Science and Technology, Taipei City, Taiwan(4)Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USAJohn Lee (Corresponding author)Email: johnleeexcelvba@gmail.comJow-Ran ChangEmail: jrchang@mx.nthu.edu.twLie-Jane KaoEmail: ljkao@gs.takming.edu.twCheng-Few LeeEmail: cflee@business.rutgers.edu

## 13.1 引言

在第 11 章中，我们考虑了模型 *f*(***x***) = ![$${\varvec{\phi}}\left({{\varvec{x}}}_{i}\right){\varvec{w}}$$](img/505482_2_En_13_Chapter_TeX_IEq2.png)，其中初始输入向量 ***x*** 被特征向量 ***ϕ***(***x***) = *ϕ*[0, …, *ϕ**M*]′ 所替代。由于理想的基函数 ***ϕ***(***x***) 应该是局部化的或自适应于 ***x*** 的，我们将输入数据集 {***x***[*i*]|1 ≤ *i* ≤ *N*} ⊂ *R*^(*D*) 聚类成 *M* 个簇，并让 {*μ*[*j*], 0 ≤ *j* ≤ *M*-1} 成为这些簇的中心。或者，不对输入数据集 {***x***[*i*]|1 ≤ *i* ≤ *N*} 进行聚类，而是选择与训练数据集数量一样多的基函数，即对于某个径向基函数 *h* 和 1 ≤ *i* ≤ *N*，我们有.![$$ \phi_i(\varvec x)=h(\vert \vert {\varvec x}-{\varvec x}_i \vert \vert ) $$](img/505482_2_En_13_Chapter_TeX_Equa.png)

使用径向基函数的非线性模型是非常灵活的模型；然而，它们受到很大限制，因为特征向量 ***ϕ*** 需要首先以一种临时的方式确定。在实践中，我们对特征向量 ***ϕ*** 的形式一无所知。神经网络模型提供了一种以灵活的、依赖问题的方式学习特征向量 ***ϕ*** 的方法。



“神经网络”这一术语最初是为了寻找生物系统中信息处理的数学表示而提出的（McCulloch 和 Pitts 1943；Rosenblatt 1962；Rumelhart 等人 1986）。神经网络基于一组相互连接的节点，这些节点松散地模拟了生物大脑中的神经元。每个连接或边，就像生物大脑中的突触一样，可以将信号传递给其他神经元。一旦神经元接收到信号，它就会处理该信号，并将其传递给与之相连的神经元。连接处的“信号”是一个实数，每个神经元的输出是通过其输入总和的某个非线性函数计算得出的。对于每条边，都有一个与之关联的权重，该权重在学习过程中调整信号的强度。神经元可能有一个阈值，只有当总信号超过该阈值时，才会发送信号。通常，神经元被聚合成层。不同的层可能对其输入执行不同的变换。信号从第一层（输入层）传输到最后一层（输出层），可能在多次遍历各层之后。

近年来，基于神经网络架构的深度学习，包括前馈神经网络、循环神经网络（Dupond 2019；Tealab 2018；Graves 等人 2009）和卷积神经网络（Valueva 等人 2020；Zhang 1990；Coenraad 等人 2020；Collobert 等人 2008）已被应用于计算机视觉、自然语言处理、音频识别、社交网络过滤、医学图像分析和棋类游戏程序等领域。这些应用产生的结果与人类专家的表现相当，在某些情况下甚至超越了人类专家。下文将首先介绍神经网络，然后介绍两种类型的深度学习，即深度前馈网络和深度卷积神经网络。

本章分为以下几个部分。第 13.2 节介绍前馈网络函数。第 13.3 节讨论网络训练，第 13.4 节讨论梯度下降优化，第 13.5 节探讨神经网络中的正则化和早停法。第 13.6 节比较深度前馈网络和深度卷积神经网络。第 13.7 节讨论 Python 编程。

## 13.2 前馈网络函数

最早的神经网络类型是前馈神经网络，其中信息仅沿一个方向——向前——从输入节点，经过隐藏节点（如果有），到达输出节点，网络中没有循环或回路。

考虑一个模型 `y = f(x)`，其中初始输入向量 `x` 与目标 `y` 相关，目标 `y` 在二分类问题中是连续值或 0–1 值。假设模型函数为 `f(x) = h(a)` (13.1)，量 `a = w'ϕ(x)` 称为激活值，`ϕ(x) = (ϕ_0(x), …, ϕ_{M-1}(x))'` 是 `M` 维基函数，`h` 是一个可微的非线性激活函数。激活函数的例子包括逻辑 sigmoid 函数和“tanh”函数。式 (13.1) 是一个单神经元模型。

图 13.1 展示了一个单神经元模型。一个具有两层的基本神经网络通过添加一个包含 `H[1]` 个隐藏单元的隐藏层来扩展单神经元模型，如下所示。假设初始输入向量 `x` 与 `K` 个目标 `y = (y[1], …, y[K])'` 相关，其中 `y[k]` 在 `K` 类分类问题中是连续变量或 1-of-`K` 编码形式。第一隐藏层的输入和输出分别是 `ϕ(x) = (ϕ_0(x), …, ϕ_{M-1}(x))'` 和

![Fig. 13.1](img/505482_2_En_13_Fig1_HTML.png)

**图 13.1** 单神经元模型

`z_k^{(1)} = h(∑_{j=0}^{M-1} w_{k,j}^{(1)} ϕ_j(x))` (13.2)，其中 `1 ≤ k ≤ H[1]`。如果只有一个隐藏层，`z_1^{(1)}`, …, `z_{H_1}^{(1)}` 是输出层的输入，输出为 `z_k^{(2)} = h(∑_{j=0}^{H_1} w_{k,j}^{(2)} z_j^{(1)})` (13.3)。通过扩展单隐藏层神经网络并添加更多隐藏层，可以构建更通用的神经网络。图 13.2 展示了一个具有两个隐藏层的前馈神经网络。对于一个具有 `L−1` 个隐藏层的通用前馈神经网络，第 `l` 个隐藏层的输出为

![Fig. 13.2](img/505482_2_En_13_Fig2_HTML.png)

**图 13.2** 具有两个隐藏层的前馈神经网络。[`​mc.​ai/​a-to-z-about-artificial-neural-networks-ann-theory-n-hands-on/​`](https://mc.ai/a-to-z-about-artificial-neural-networks-ann-theory-n-hands-on/)

`z_k^{(l)} = h(∑_{j=0}^{H_{l-1}} w_j^{(l)} z_j^{(l-1)})` (13.4)，其中 `1 ≤ k ≤ H[l]`，`H[l]` 是第 `l` 个隐藏层的隐藏节点数，`1 ≤ l ≤ L−1`。在没有闭合有向环的前馈架构中，数学函数 `f` 与相应的神经网络 (13.4) 之间存在直接映射。可以开发更复杂的神经网络，但架构必须限制为前馈，以确保以下特性：

*   符号翻转对称性
    *   如果我们改变馈入特定隐藏单元的所有权重和偏置的符号，那么对于给定的输入模式，该隐藏单元激活值的符号将被反转。
    *   通过改变从该隐藏单元引出的所有权重的符号来补偿。
    *   对于 `M` 个隐藏节点，由于 `tanh(−a) = −tanh(a)`，将存在 `M` 个符号翻转对称性。
    *   任何给定的权重向量将是 `2^M` 个等效权重向量集合中的一个。

*   互换对称性。
    *   我们可以将馈入特定隐藏单元的所有权重（和偏置）的值与馈入不同隐藏单元的相应权重（和偏置）的值进行互换。
    *   这显然不会改变网络的输入-输出映射函数。
    *   对于 `M` 个隐藏单元，任何给定的权重向量将属于 `M!` 个等效权重向量的集合。

## 13.3 网络训练：误差反向传播



误差反向传播通过将梯度下降应用于最小化平方和误差函数来训练多层神经网络。这是一个迭代过程，通过一系列步骤调整权重，在此过程中，局部信息在网络中交替地向前和向后传递。在每个这样的步骤中，涉及两个不同的阶段：(1) 在此阶段，当误差通过网络向后传播时，计算误差函数相对于权重的导数；(2) 然后使用这些导数来计算需要对权重进行的调整。

假设神经网络（13.4）有 *L* 层，并映射到模型函数 *f*(***x***, `w`)，其中 `w` 包含所有未知的权重参数。给定一个包含 *N* 个样本的训练数据集，输入为 {***x***[*n*]| *n* = 1, …, *N*} ⊂ *R*^(*D*)，对应的目标为 {***y***[*n*]|*n* = 1, …, *N*} ⊂ *R*^(*K*)，我们希望最小化平方和误差函数

$$Error\left({\varvec{w}}\right)=\sum_{n=1}^{N}{\Vert {{\varvec{y}}}_{n}-{\varvec{f}}\left({{\varvec{x}}}_{n},{\varvec{w}}\right)\Vert }^{2}$$

(13.5)

下面我们从一个具有连续输出的回归问题开始。对于训练数据集中的第 *n* 个样本，1 ≤ *n* ≤ *N*，令 ***x***[*n*] 和 ***y***[*n*] = (*y*[*n*,1],…, *y*[*n,K*])′ 为输入向量和 *K* 个输出。假设通过连续应用 (13.4) 计算出的网络中所有隐藏层和输出层单元的激活值，是通过信息的前向流动或通过网络的前向传播来完成的。更具体地说，在第 *l* 层，1 ≤ *l* ≤ *L*，第 *n* 个样本（1 ≤ *n* ≤ *N*）的第 *k* 个节点的输入和输出为

$${a}_{n,k}^{(l)}=\sum_{j=0}^{{H}_{l-1}}{w}_{k,j}^{(l)}{z}_{n,j}^{(l-1)}$$

(13.6a)

$${z}_{n,k}^{(l)}=h\left({a}_{n,k}^{(l)}\right)$$

(13.6b)

注意第 *L* 层的激活函数是恒等函数，因此

$${z}_{n,k}^{(L)}=\sum_{j=0}^{{H}_{L-1}}{w}_{k,j}^{(L)}{z}_{n,j}^{(L-1)}$$

考虑第 *n* 个样本的 *K* 个输出 ***y***[*n*] = (*y*[*n*,1],…, *y*[*n,K*])′ 的平方误差之和：

$${Error}_{n}\left({\varvec{w}}\right)=\frac{1}{2}{\sum }_{k=1}^{K}{\left({\delta }_{n,k}^{(L)}\right)}^{2} \mathrm{for }1\le n\le N$$

其中 ${\delta }_{n,k}^{(L)}=\left({y}_{n,k}-{z}_{n,k}^{(L)}\right)$，1 ≤ *k* ≤ *K*。

我们感兴趣的是 ${Error}_{n}\left({\varvec{w}}\right)$ 相对于 ${w}_{k,j}^{(l)}$ 的导数，其中 1 ≤ *k* ≤ *H*[*l*]，1 ≤ *j* ≤ *H*[*l*−1]，且 1 ≤ *l* ≤ *L*。为了计算这些导数，我们需要计算网络中每个隐藏层和输出层节点的 *δ* 值，其中第 *l* 层（1 ≤ *l* ≤ *L−*1）的第 *k* 个隐藏节点的 *δ* 定义为

$${\delta }_{n,k}^{(l)}=\frac{\partial {Error}_{n}\left({\varvec{w}}\right)}{\partial {a}_{n,k}^{(l)}}=\sum_{j=0}^{{H}_{l+1}}\left(\frac{\partial {Error}_{n}\left({\varvec{w}}\right)}{\partial {a}_{n,j}^{(l+1)}}\right)\left(\frac{\partial {a}_{n,j}^{(l+1)}}{\partial {a}_{n,k}^{(l)}}\right)$$

(13.7)

在 (13.7) 中，${a}_{n,j}^{(l+1)}$ 是第 (*l* + 1) 层第 *j* 个隐藏节点的输入，由下式给出

$${a}_{n,j}^{(l+1)}=\sum_{k=0}^{{H}_{l}}{w}_{j,k}^{(l+1)}{z}_{n,k}^{(l)}=\sum_{k=0}^{{H}_{l}}{w}_{j,k}^{(l+1)}h\left({a}_{n,k}^{(l)}\right) \mathrm{for }1\le j\le Hl+1$$

由于

$$\frac{\partial {a}_{n,j}^{(l+1)}}{\partial {a}_{n,k}^{(l)}}={w}_{j,k}^{(l+1)}{h}^{^{\prime}}\left({a}_{n,k}^{(l)}\right) \mathrm{for }1\le k\le Hl$$

根据 (13.7) 中的定义，

$$\frac{\partial {Error}_{n}\left({\varvec{w}}\right)}{\partial {a}_{n,j}^{(l+1)}}={\delta }_{n,j}^{(l+1)} \mathrm{for }1\le j\le Hl+1$$

方程 (13.7) 变为

$${\delta }_{n,k}^{(l)}=\sum_{j=0}^{{H}_{l+1}}{\delta }_{n,j}^{(l+1)}{w}_{j,k}^{(l+1)}{h}^{^{\prime}}\left({a}_{n,k}^{(l)}\right)={h}^{^{\prime}}\left({a}_{n,k}^{(l)}\right)\sum_{j=0}^{{H}_{l+1}}{\delta }_{n,j}^{(l+1)}{w}_{j,k}^{(l+1)}$$

(13.8)

方程 (13.8) 表明，特定隐藏节点的 *δ* 值可以通过从网络下一层的节点向后传播 *δ* 值来获得。因此，反向传播过程可以实现如下：

1.  通过 (13.6a) 和 (13.6b) 计算网络中所有隐藏层和输出层节点的输入和激活值，
2.  在输出层，即第 *L* 层，计算导数

    $${\frac{\partial {Error}_{n}\left({\varvec{w}}\right)}{\partial {w}_{k,j}^{(L)}}=\delta }_{n,k}^{(L)}{z}_{n,j}^{(L-1)} \mathrm{for }1\le k\le HL, 0\le j\le HL-1$$

    (13.9)
3.  对于具有 *H*[*l*] 个隐藏单元的第 *l* 个隐藏层，1 ≤ *l* ≤ *L*−1，${Error}_{n}\left({\varvec{w}}\right)$ 相对于 ${w}_{k,j}^{(l)}$ 的导数，其中 1 ≤ *k* ≤ *H*[*l*]，1 ≤ *j* ≤ *H*[*l−*1]，为

    $$\frac{\partial {Error}_{n}\left({\varvec{w}}\right)}{\partial {w}_{k,j}^{(l)}}=\left(\frac{\partial {Error}_{n}\left({\varvec{w}}\right)}{\partial {a}_{n,k}^{(l)}}\right)\left(\frac{\partial {a}_{n,k}^{(l)}}{\partial {w}_{k,j}^{(l)}}\right)={\delta }_{n,k}^{(l)}{z}_{n,j}^{(l-1)}.$$

## 13.4 梯度下降优化

平方和误差函数 (13.5)，即目标函数，需要被最小化以训练神经网络。由于梯度可以解析计算，它用于估计参数值的小幅变化对目标函数的影响，因此可以设计出高效的基于梯度的学习算法来最小化目标函数。



需要注意的是，目标函数 *F*: *R*^(*d*) → *R* 可以简化为沿−∇[*w*]*F*方向进行更新，因为
$$\underset{h\to 0}{\mathrm{lim}}\frac{f\left({\varvec{w}}+h{\varvec{u}}\right)-f\left({\varvec{w}}\right)}{h}={\nabla }_{w}F\bullet {\varvec{u}}$$
是方向 ***u*** 上的方向导数，其中 ***u*** 是单位范数向量，而
$${\nabla {\varvec{w}}F=\left[\frac{\partial F}{\partial {w}_{1}},\dots ,\frac{\partial F}{\partial {w}_{d}}\right]}^{^{\prime}}$$
是梯度。梯度下降学习算法的基础是通过以下更新迭代地减小目标函数的值
$$ {\varvec w}_{new}={\varvec w}_{old}-\eta \nabla_wF $$
(13.10) 其中 ***w*** 是实值参数向量，*η* 是学习率。目标函数 *F* 通常具有 *N* 个函数之和的形式。
$$F\left({\varvec{w}}\right)= \sum_{j=1}^{N}f\left({{\varvec{w}}|{\varvec{x}}}_{i}\right)$$
基于 *N* 个独立同分布的训练数据点 ***x***[1],…, ***x***[*N*]。在这种情况下，计算目标函数 *F* 的梯度需要计算所有求和项函数的梯度。当训练集非常大且没有简单的公式时，计算梯度之和变得非常昂贵。为了在每次迭代中节省计算成本，设计了随机梯度下降算法，该算法在每一步采样一部分求和项函数。求和最小化问题通常出现在最小二乘和最大似然估计中。由于训练集巨大，随机梯度下降算法非常有效。当随机梯度下降算法应用于最小化平方和误差函数（13.5）时，有：

*   选择参数向量 ***w*** 和学习率 *η* 的初始值，其中 ***w*** 包含神经网络（13.4）中的所有未知权重参数。

*   重复直到获得近似最小值：

    *   随机打乱训练集中的样本。

    *   对于 *i* = 1,…, *N*，执行
        $$ {\varvec w}_{new}={\varvec w}_{old}-\eta \nabla_wf(w \vert x_1) $$

随机梯度下降算法的收敛性归功于 Robbins 和 Siegmund（1971）的引理，如下所示：

**Robbins–Siegmund 引理** 当学习率 *η* 以适当的速率递减，并且在相对温和的假设下，当目标函数 *f* 是凸函数时，随机梯度下降几乎必然收敛到全局最小值。

## 13.5 神经网络中的正则化与早停法

由于神经网络中输入和输出节点的数量通常由数据集的维度决定，隐藏层及其节点的数量是可调整的自由参数，以提供不同的预测性能。由于隐藏层和/或其节点的数量越大，网络中的未知权重和偏差参数就越多，因此我们可能预期在最大似然设置中，欠拟合和过拟合之间存在权衡，以达到最佳平衡性能。

为了控制神经网络模型的复杂度以避免过拟合问题，一个解决方案是选择相对较大的隐藏层和/或隐藏节点数量，然后通过向误差函数添加正则化项来控制复杂度。最简单的正则化器是二次型，也称为权重衰减，给出如下形式的正则化误差
$$\tilde{Error }\left({\varvec{w}}\right)=Error\left({\varvec{w}}\right)+\frac{\lambda }{2}{\varvec{w}}\boldsymbol{^{\prime}}{\varvec{w}}$$
(13.11) 其中 *λ* 是正则化系数，控制模型复杂度，因为二次正则化器
$$\frac{\lambda }{2}{\varvec{w}}\boldsymbol{^{\prime}}{\varvec{w}}$$
可以被视为权重向量 ***w*** 上零均值高斯先验分布的负对数。

控制神经网络复杂度的另一种方法是早停法。由于前馈神经网络的训练对应于误差函数的迭代减小。对于许多优化算法，如梯度下降，误差相对于训练数据集是非递增函数。因此，网络中的有效参数数量在训练过程中增长。然而，当训练好的神经网络模型的误差相对于独立数据集（通常称为验证集）进行测量时，通常先减小，然后随着网络开始过拟合而增加。因此，可以在验证数据集误差最小的点停止训练，以获得具有良好泛化性能的网络模型。早停法类似于通过二次正则化器（13.11）进行的权重衰减。

## 13.6 深度前馈网络与深度卷积神经网络

具有非常大量隐藏层和/或节点且没有反馈连接的神经网络称为深度前馈网络。由于其在隐藏层和节点数量上的高度自由度，深度前馈神经网络可以被训练来学习高维和非线性映射，这使其成为复杂任务的候选者。然而，对于图像识别等复杂任务，深度前馈神经网络仍然存在问题，因为图像很大，通常有数百个变量（像素）。一个深度前馈网络，例如第一层有一百个隐藏单元，就已经包含数万个权重。如此大量的参数增加了系统的容量，因此需要更大的训练数据集。此外，图像具有很强的二维局部结构：空间或时间上相邻的变量（或像素）高度相关。局部相关性是在识别空间或时间对象之前提取和组合局部特征的众所周知优势的原因，因为相邻变量的配置可以分为少数几类（例如，边缘、角点……）。前馈网络的另一个缺陷是缺乏对输入平移或局部失变的内置不变性。

卷积神经网络（CNN）是基于局部连接和共享权重的思想发展起来的，因此通过强制权重配置在空间上的复制，自动获得平移不变性。在卷积神经网络的每一层中，输入与权重矩阵（也称为滤波器）进行卷积以创建特征图。换句话说，权重矩阵在输入上滑动，并计算输入与权重矩阵之间的点积。请注意，与常规神经网络不同，输出特征图中的所有值共享相同的权重。这意味着输出中的所有节点检测完全相同的模式。CNN 的局部连接和共享权重方面减少了可学习参数的总数，从而实现了更高效的训练。因此，卷积神经网络背后的直觉是在每一层学习一个权重矩阵，该矩阵能够从输入中提取必要的、平移不变的特征。



考虑输入 `x[0]`, …, `x[N−1]`。在第一层，输入与一组 `H[1]` 个滤波器（权重）`w_h¹`（1 `≤ h ≤ H_1`）进行卷积，输出为 `z_h¹(i) = h(∑_{j=-∞}^{∞} w_h¹(j) x_{i-j})` (13.12)，其中 `w_h¹` 是 `k` 维的，这里 `k` 是控制每个输出节点感受野的滤波器大小，且 1 ≤ `i` ≤ `N−1`。在卷积神经网络中，节点 `a` 的感受野定义为前一层中输出作为节点 `a` 输入的节点集合。

现在输出特征图 `z^((1))` 的尺寸为 `(N−k + 1) × H[1]`，它与一组 `H[2]` 个滤波器（权重）`w_h²`（1 `≤ h ≤ H_2`）进行卷积，并成为第二层的输入。与第一层类似，对输入应用非线性变换以产生输出特征图。重复相同的过程，第 `l` 层（2 ≤ `l` ≤ `L`）的输出特征图为 `z_h^(l)(i) = h(∑_{j=-∞}^{∞} ∑_{m=1}^{H_{l-1}} w_h^(l)(j, m) × z_m^((l-1))(i-j))` (13.13)，其中 `w_h^(l)` 是 `k × H[l]` 维的，输出特征图 `z^((l))` 的尺寸为 `N[l] × H[l]`，`N[l] = N[l−1] - k + 1`。通过将神经网络中的加权和替换为对 CNN 中每个节点局部区域的卷积，实现了局部连接性。节点的局部连接区域被称为该节点的感受野。

对于时间序列输入 `x[0]`, …, `x[N−1]`，为了学习时间序列中的长期依赖关系，使用了堆叠的空洞卷积层：`z_h^(l)(i) = h(∑_{j=-∞}^{∞} ∑_{m=1}^{H_{l-1}} w_h^(l)(j, m) × z_m^((l-1))(i - d × j))`。 (13.14)

这样，滤波器应用于输入向量中每隔 `d` 个元素，使模型能够学习远距离数据元素之间的连接。除了空洞卷积，对于时间序列输入 `x[0]`, …, `x[N−1]`，在边界周围用零填充输入是很方便的。这种零填充的大小取决于感受野的大小。

## 13.7 Python 编程

考虑来自台湾一家银行（现金和信用卡发行商）的信用卡持卡人 2005 年 10 月的支付数据集。在总共 25,000 个观测值中，有 5529 个观测值（22.12%）是违约支付的持卡人。因此，目标变量 `y` 是违约支付（是 = 1，否 = 0），解释变量是以下 23 个变量：

*   `X[1]`：给予的信用额度（新台币）：包括个人消费信贷及其家庭（附属）信贷。

*   `X[2]`：性别（1 = 男性；2 = 女性）。

*   `X[3]`：教育程度（1 = 研究生院；2 = 大学；3 = 高中；4 = 其他）。

*   `X[4]`：婚姻状况（1 = 已婚；2 = 单身；3 = 其他）。

*   `X[5]`：年龄（岁）。

*   `X[6]`–`X[11]`：2005 年 9 月至 4 月的过去支付历史。

    （还款状态的测量尺度为：1 = 按时还款；1 = 延迟一个月；2 = 延迟两个月；...；8 = 延迟八个月；9 = 延迟九个月及以上）。

*   `X[12]`–`X[17]`：2005 年 9 月至 4 月的账单金额。

*   `X[18]`–`X[23]`：2005 年 9 月至 4 月的先前支付金额（新台币）。

© 作者，根据 Springer Nature Switzerland AG 2023 的独家许可 J. Lee 等。Excel VBA、Python 和 R 精要 [`doi.org/10.1007/978-3-031-14283-3_14`](https://doi.org/10.1007/978-3-031-14283-3_14)

# 14. 信用卡违约预测的替代机器学习方法

作者：邓慧文，台湾国立阳明交通大学；John Lee^(1  )，张久然^(2  )，高丽娟^(3  ) 和 李正富^(4  )
(1) 美国新泽西州莫里斯平原 PBBEF 研究中心
(2) 台湾新竹国立清华大学
(3) 台湾台北市德明财经科技大学财政学院
(4) 美国新泽西州立大学罗格斯商学院，北不伦瑞克，新泽西州，美国
John Lee（通讯作者）邮箱：johnleeexcelvba@gmail.com
张久然邮箱：jrchang@mx.nthu.edu.tw
高丽娟邮箱：ljkao@gs.takming.edu.tw
李正富邮箱：cflee@business.rutgers.edu

本章是论文的修订和扩展版本：Huei-Wen Teng and Michael Lee. 使用五种替代机器学习方法预测信用卡违约的估计程序。太平洋盆地金融市场与政策评论，22(03):1950021, 2019。doi: [`​doi.​org/​10.​1142/​S021909151950021​8`](https://doi.org/10.1142/S0219091519500218)

## 14.1 引言

继 de Mello 和 Ponti (2018)、Bzdok 等人 (2018) 等之后，我们可以将机器学习定义为一种自动化分析模型构建的数据分析方法。它是人工智能的一个分支，基于系统可以从数据中学习、识别模式并在最少人工干预下做出决策的理念。机器学习是金融科技最重要的工具之一。当数据通常的线性假设不成立时，机器学习特别有用。在均衡条件下，当正态性和线性的标准假设成立时，机器学习和参数方法（如 OLS）往往产生相似的结果。由于机器学习方法本质上是搜索算法，因此存在寻找最小化某个函数的全局最小值的常见问题。

机器学习通常可分为 (i) 监督学习，(ii) 无监督学习，和 (iii) 其他（强化学习、半监督学习和主动学习）。监督学习包括 (i) 回归（lasso、ridge、logistic、loess、KNN 和样条）和 (ii) 分类（SVM、随机森林和深度学习）。无监督学习包括 (i) 聚类（K-means、层次树聚类）和 (ii) 因子分析（主成分分析等）。K 近邻（KNN）是一种简单的算法，它存储所有可用案例，并基于相似性度量（例如距离函数）对新案例进行分类。KNN 已经在统计估计和模式识别中得到应用。



基于第 12 章和第 13 章讨论的机器学习与深度学习的概念和方法论，本章展示了如何运用五种替代机器学习方法来预测信用卡违约。本章结构如下：第 14.1 节为引言，第 14.2 节为文献综述。第 14.3 节介绍信用卡数据集。第 14.4 节回顾五种监督学习方法。第 14.5 节给出了寻找最优参数的研究方案，并比较了五种方法的学习曲线。总结和结论性评述见第 14.6 节。Python 代码见附录 14.1。

## 14.2 文献综述

机器学习是人工智能的一个子集，它通常使用通用且直观的方法，使计算机（机器）能够从数据中学习，从而在不进行显式编程的情况下提高特定任务的性能（Samuel 1959）。由于其灵活性和通用性，机器学习已成功应用于多个领域，包括电子邮件过滤、网络入侵者或旨在数据泄露的恶意入侵者检测、光学字符识别、排序学习、信息学和计算机视觉（Mitchell 1997；Mohri 等 2012；De Mello 和 Ponti 2018）。近年来，机器学习在金融科技领域取得了丰硕的应用成果，例如欺诈预防、风险管理、投资组合管理、投资预测、客户服务、数字助理、营销、情感分析和网络安全。

机器学习与统计学密切相关（Bzdok 等 2018）。事实上，统计学是数学的一个子领域，而机器学习是计算机科学的一个子领域。为了探索数据，统计学从概率模型开始，将模型拟合到数据，并使用残差分析验证该模型是否足够。如果模型不足，可以使用残差分析来改进模型。一旦模型被证明足够，就可以进一步使用关于模型参数的统计推断来确定感兴趣的因子是否显著。这种解释因子是否真正重要的能力使得统计学在几乎所有学科中都得到了广泛应用。

相比之下，机器学习更注重预测准确性，而非模型的可解释性。事实上，机器学习使用通用算法，旨在以对数据生成系统的最小假设来发现模式。经典统计方法与机器学习技术相结合，形成了一个称为统计学习的交叉领域（James 等 2013）。

机器学习的应用领域大致可分为无监督学习和监督学习（Hastie 等 2008）。无监督学习指的是只有预测变量的情况，旨在提取代表数据中最独特和最显著特征的特征。监督学习指的是同时拥有预测变量（也称为输入、解释变量或自变量）和响应变量（也称为输出或因变量）的情况，旨在提取预测变量中能最好预测响应变量的重要特征。监督学习使用输入-输出对，从数据集中学习一个函数，利用样本将输入映射到输出（Russell 和 Norvig 2010）。

在金融科技领域，机器学习近年来受到了广泛关注。例如，Heaton 等（2017）将深度学习应用于投资组合优化。随着高频交易的快速发展，日内算法交易成为一种流行的交易工具，而机器学习是预测基础资产收益的基本分析工具：Putra 和 Kosala（2011）使用神经网络并验证了相关交易策略在印度尼西亚股票市场的有效性；Borovykh 等（2018）提出了一种卷积神经网络来预测标普 500 指数的时间序列。Lee（2020）以及 Lee 和 Lee（2020）讨论了机器学习与金融计量经济学、数学和统计学之间的关系。

除了上述应用，机器学习还应用于金融领域的其他经典问题。例如，Solea 等（2018）使用统计学习技术识别下一个新兴国家。为了在实证资产定价中衡量资产风险溢价，Gu 等（2018）对使用机器学习的方法进行了比较分析，包括广义线性模型、降维、提升回归树、随机森林和神经网络。

为了预测信用卡持卡人的违约情况，信用评分模型提供了基于模型的信用卡客户违约概率估计。针对二元结果的违约概率预测模型已使用机器学习分类算法开发出来（Hand 和 Henley 1997）。已有大量研究考察了替代机器学习算法或分类器的准确性。最近，Lessmann 等（2015）提供了迄今为止最全面的分类器比较，并将机器学习算法分为三类：单个分类器、同质集成和异质集成。

单个分类器是指使用单一机器学习算法的分类器，例如 `k` 近邻、决策树、支持向量机和神经网络。Butaru 等（2016）使用来自六家大型银行的独特大型数据集测试了决策树、正则化逻辑回归和随机森林模型。研究发现，没有单一模型适用于所有银行，并建议需要一种更定制化的方法来监督和监管金融机构，其中应根据每家银行的信用风险模型敞口和预测来指定资本比率和损失准备金等参数。Sun 和 Vasarhelyi（2018）基于客户个人特征和消费行为，证明了深度神经网络在预测性能上优于逻辑回归、朴素贝叶斯、传统神经网络和决策树，所用数据集是在巴西收集的，规模为 711,397 条记录。



同时，也提出了能够整合数据复杂特征的新型机器学习方法。例如，Fernandes 和 Artes（2016）将空间依赖性作为输入纳入逻辑回归，而 Maldonado 等人（2017）提出了支持向量机，用于同时进行分类和特征选择，并明确纳入了属性获取成本。Addo 等人（2018）基于机器学习和深度学习模型，在真实数据上提供了用于预测贷款违约概率的二元分类器。研究观察到，基于树的模型比基于神经网络的方法更稳定。

另一方面，集成方法包含两个步骤：模型开发和预测组合。它可以分为同质集成分类器和异质集成分类器。前者使用相同的分类算法，而后者使用不同的分类算法。Finlay（2011）和 Paleologo 等人（2010）已经证明，同质集成分类器可以提高预测准确性。同质集成分类器有两种类型：bagging 和 boosting。Bagging 从原始数据的自助样本中生成独立的基模型（Breiman 1996），而 boosting 则迭代地添加基模型以避免当前集成模型的错误（Freund 和 Schapire 1996）。

异质集成方法使用不同的分类算法创建这些模型，这些算法对相同的数据有不同的视角，可能相互补充。除了基模型的开发和预测组合外，异质集成还需要第三个步骤来搜索可用基模型的空间。静态方法只搜索一次基模型，而动态方法则对每个案例重复选择步骤（Ko 等人 2008; Woloszynski 和 Kurzynski 2011）。对于静态方法，直接方法最大化预测准确性（Caruana 等人 2006），而间接方法则优化基模型之间的多样性（Partalas 等人 2010）。

## 14.3 数据描述

我们将机器学习技术应用于信用卡客户违约数据集。该信用卡数据集包含 29,999 个实例。信用卡客户违约数据集可在 [`​archive.​ics.​uci.​edu/​ml/​datasets/​default+of+credi​t+card+clients`](http://archive.ics.uci.edu/ml/datasets/default+of+credit+card+clients) 找到，最初由 Yeh 和 Lien（2009）进行分析。该数据集是台湾一家主要现金和信用卡发卡机构在 2005 年 10 月的持卡人支付数据。该数据集包含 23 个不同的属性，用于确定一个人是否会违约其下一次信用卡付款。它包含信用额度、性别、教育程度、婚姻状况、年龄以及过去的付款历史，包括某人支付账单所需的时间、账单金额以及他们在过去六个月实际支付的金额。

响应变量是

*   `Y`：下个月是否违约（1 = 违约；0 = 未违约）。我们使用以下 23 个变量作为解释变量：

*   `X[1]`：信用额度（新台币），

*   `X[2]`：性别（1 = 男性，2 = 女性），

*   `X[3]`：教育程度（1 = 研究生院；2 = 大学；3 = 高中；4 = 其他），

*   `X[4]`：婚姻状况（1 = 已婚；2 = 单身；3 = 其他），

*   `X[5]`：年龄（岁），

*   `X[6]`–`X[11]`：从 2005 年 9 月追溯到 2005 年 4 月的过去每月付款历史（*−*1 = 按时付款；1 = 延迟一个月付款；2 = 延迟两个月付款；*...*；8 = 延迟八个月付款；9 = 延迟九个月及以上付款），

*   `X[12]`–`X[17]`：从 2005 年 9 月追溯到 2005 年 4 月的过去每月账单金额（新台币）。

*   `X[18]`–`X[23]`：从 2005 年 9 月追溯到 2005 年 4 月的过去付款金额（新台币）。

这个数据集很有趣，因为它包含两种“类型”的属性。第一种是关于分类属性，如教育程度、婚姻状况和年龄。这些属性的可能取值范围非常小，如果这些分类属性之间存在高度相关性，那么分类算法就能够轻松识别它们并产生高准确率。第二种属性是过去的付款信息。这些属性只是整数，没有明确的类别区分，并且付款金额的可能范围要大得多。特别是，如果教育程度、婚姻状况、年龄等与付款违约之间没有强相关性，那么除了那些从不付款或总是付款的极端情况外，从过去的付款细节中通过算法预测结果可能会更加困难。图 14.1 绘制了热力图以显示属性之间的成对相关性。结果表明，大多数相关性接近于零，但在过去的每月付款特征 ![$$\left( {X_6 , \ldots ,X_{11} } \right)$$](img/505482_2_En_14_Chapter_TeX_IEq1.png) 和过去的每月账单特征 ![$$\left( {X_{12} , \ldots ,X_{17} } \right)$$](img/505482_2_En_14_Chapter_TeX_IEq2.png) 中存在高度相关性。![](img/505482_2_En_14_Fig1_HTML.png)

图 14.1

信用卡数据集中响应变量与所有预测变量之间的相关性热力图

## 14.4 替代机器学习方法

令 ![$$X = \left( {X_1 , \ldots ,X_p } \right)$$](img/505482_2_En_14_Chapter_TeX_IEq3.png) 表示 *p* 维输入向量，令 ![$$Y = \left( {Y_1 , \ldots ,Y_d } \right)$$](img/505482_2_En_14_Chapter_TeX_IEq4.png) 表示 *d* 维输出向量。在其最简单的形式中，学习机是一个输入-输出映射，![$$Y = F(X)$$](img/505482_2_En_14_Chapter_TeX_IEq5.png)。在统计学中，*F* (*·*) 通常是一个简单的函数，例如线性或多项式函数。相比之下，机器学习中 *F* (*·*) 的形式可能无法用简单的函数表示。

下面，我们将通过示例介绍五种机器学习方法的精神：*k* 近邻、决策树、提升、支持向量机和神经网络。每种机器学习方法的严格公式化推导将不在本章讨论范围内。

### 14.4.1 *k* 近邻

*k* 近邻（KNN）方法直观且易于实现。首先，需要选择一个距离度量（如欧几里得距离）来识别未知类别样本的 KNN。其次，需要决定一个加权方案（均匀加权或距离加权）来汇总每个类别的得分。均匀加权方案对所有邻居赋予相同的权重，无论其与未知类别样本的距离如何，而距离加权方案则对距离较远的邻居赋予较小的权重。第三，每个类别的得分在这些 KNN 上求和。最后，该样本的预测类别是得分最高的类别。



图 14.2 展示了一个示例。假设输出有两个类别（类别 A 和类别 B），并且有两个特征（`x[1]`和`x[2]`）。一个未知类别的样本被绘制为实心圆。KNN 预测该样本类别的过程如下：首先，我们选择欧几里得距离和均匀距离权重。如果`K` = 3，在未知样本的三个最近邻中，有一个类别 A 的样本和两个类别 B 的样本。由于类别 B 的样本更多，KNN 预测该未知样本属于类别 B。如果`K` = 6，在未知类别样本的六个最近邻中，有四个类别 A 的样本和两个类别 B 的样本。由于类别 A 出现的频率高于类别 B，KNN 预测该样本属于类别 A。

![](img/505482_2_En_14_Fig2_HTML.png)

图 14.2

*k*近邻示意图

除了距离度量和加权方案外，还需要确定邻居数量`K`。实际上，KNN 的性能对`K`的大小高度敏感。选择`l`没有严格的规则。在实践中，可以通过观察不同`K`值的预测准确率来选择`K`，并选择达到最高训练分数和交叉验证分数的`K`值。关于如何计算这些分数的详细描述见第 14.4 节。

### 14.4.2 决策树

当目标输出变量是类别型时，决策树也称为分类树。对于决策树，叶子节点代表类别标签，分支代表导致这些类别标签的特征的合取。决策树通常是自顶向下构建的，在每一步选择一个能最好地分割项目集的特征变量映射。不同的算法选择不同的度量标准来衡量子集内目标变量的同质性。这些度量标准应用于每个候选子集，其结果值被组合起来以提供分割的质量。常见的度量标准包括基于熵概念的基尼指数或信息增益。

图 14.3 描绘了决策树的结构：决策树从一个根节点开始，由内部决策节点和叶节点组成。决策节点和叶节点从根节点分出，并通过分支连接。每个决策节点代表一个具有离散结果的测试函数，这些结果标记了分支。决策树沿着这些分支增长到不同深度的内部决策节点。在每一步，数据通过一个不同的属性测试函数进行分类，该函数将数据引导到更深层次的内部决策节点，或者最终到达一个叶节点。

![](img/505482_2_En_14_Fig3_HTML.png)

图 14.3

决策树示意图

图 14.3 说明了一个简单的例子。假设一个面试者被分类为“拒绝录用”或“接受录用”。该树从一个根节点开始。根节点是一个测试函数，用于检查薪资是否至少为 50,000 美元。如果数据答案为“否”并拒绝录用，则该分支以拒绝录用结束，因此被表示为一个指示“拒绝”的叶节点。如果答案为是，则数据仍包含拒绝和接受录用的样本。因此，该分支导致第二个决策节点，用于检查面试者是否需要超过 1 小时的通勤时间，输出可以是“是”和“否”。如果数据答案为“是”并拒绝录用，则该分支以一个指示“拒绝”的叶节点结束。答案为否的数据同时包含拒绝和接受录用，因此该分支以另一个决策节点结束，用于检查是否提供育儿假。同样，结果是是或否。对于输出为否的数据，所有数据都拒绝录用，因此该分支以一个指示“拒绝”的叶节点结束。答案为“是”的数据接受录用，因此该分支以一个指示“接受”的叶节点结束。

要应用决策树算法，我们使用训练数据集来构建决策树。对于一个未知类别的样本，我们只需使用决策树来找出该未知类别的样本最终会落在哪个叶节点。

不同的算法选择不同的度量标准来衡量子集内目标变量的同质性。这些度量标准应用于每个候选子集，其结果值被组合起来以提供分割的质量。常见的度量标准包括基尼指数和信息增益。信息增益和基尼指数的主要区别在于，前者产生多个节点，而后者只产生两个节点（真和假，或二元分类）。

使用基尼指数（也称为基尼分裂和基尼不纯度）来生成下一个较低节点的代表性决策树是分类与回归树（CART），它确实允许分类和回归。由于 CART 不限于响应变量和自变量的类型，因此它非常受欢迎。

假设我们想要构建下一个较低节点，可能的分类标签是`i`，其中`i` = 1, ..., c。令`p[i]`表示在较低节点中被分类为`i`的样本数量的比例。基尼指数定义为

$$ {\text{GiniIndex}} = 1 - \sum_{i=1}^c (p_i)² $$

(14.1)

用于构建下一个节点的属性是使基尼指数最大化的那个。

信息增益正是决策树 ID3 和 C4.5 在构建下一个较低节点时用于选择最佳属性或特征的度量标准（Mitchell 1997）。令`f`表示一个候选特征，`D`表示当前节点的数据，`D[i]`表示在较低节点中被分类为标签`i`的数据，其中`i = 1, ..., c. N = |D|`是当前节点的样本数量，`N[i] = |D[i]|`是在较低节点中被分类为标签`i`的样本数量。那么，信息增益定义为

$$ IG(D,f) = I(D) - \sum_{i = 1}^c {\frac{N_i }{N}} I(D), $$

(14.2)

其中`I`是不纯度度量，可以是公式(14.1)中定义的基尼指数，也可以是熵。熵定义为

$$ I_e = - \sum_{i = 1} {p_i } \log_2 p_i $$

(14.3)

公式(14.2)可以看作是当前节点的原始信息减去使用属性`f`划分数据`D`后的不纯度的期望值。因此，选择`f`以最大化信息增益。熵和基尼不纯度通常表现相似，因此我们可以专注于调整其他参数。

### 14.4.3 提升

在计算机科学领域，弱学习器是准确率较低的分类规则，而强学习器是准确率较高的分类规则。“提升”一词指的是将弱学习器转化为强学习器的一族算法。有许多提升算法，如 AdaBoost（自适应提升）、梯度树提升和 XGBoost。这里，我们重点关注 AdaBoost。

在迭代过程中，提升通过假设样本的不同分布来生成一系列弱学习器。为了选择分布，提升过程如下：

*   步骤 1：基础学习器（或第一个学习算法）为每个观测值分配相等的权重。




*   步骤 2：错误预测的观测值的权重被增加，以修改观测值的分布，从而获得第二个学习器。

*   步骤 3：重复步骤 2，直到达到基础学习算法的限制，或达到更高的准确率。

通过上述步骤，可以获得一系列弱学习器。对新样本的预测基于每个弱学习器的平均值（或加权平均值），或基于所有这些弱学习器中得票最高的那个。

### 14.4.4 支持向量机

支持向量机（SVM）是一种最近发展起来的技术，最初用于模式分类。SVM 的思想是找到一个最大间隔超平面来分离不同类别的数据点。图 14.4 展示了 SVM 如何用超平面将数据分为两类。

![图 14.4 支持向量机示意图](img/505482_2_En_14_Fig4_HTML.png)

如果分类问题无法通过线性超平面分离，则必须通过映射函数将输入特征映射到更高维的特征空间，该映射通过预先选择的核函数计算。核函数包括线性核、多项式核、Sigmoid 核和径向基函数（RBF）核。Yang (2007) 以及 Kim 和 Sohn (2010) 将 SVM 应用于信用评分问题，并表明 SVM 在准确率方面优于其他技术。

### 14.4.5 神经网络

神经网络（NN），或称人工神经网络，具有强大的学习能力，无需对输入和输出变量之间的关系做任何假设。最近使用 NN 或其变体进行信用风险分析的研究可以在 Desai 等人 (1996)、Malhotra 和 Malhotra (2002) 以及 Abdou 等人 (2008) 的文献中找到。

NN 使用称为激活函数的简单函数来连接输入-输出配对变量。一个简单的标准 NN 结构包括一个输入层、一个隐藏层和一个输出层。如果一个 NN 包含多个隐藏层，它也被称为深度神经网络（或深度学习神经网络）。

假设一个 NN 中有未知的 *L* 层。原始的输入层和输出层也分别称为第零层和第 (*L* + 1) 层。隐藏层的名称意味着它们最初在数据中是不可见的，是人工构建的。层数 *L* 称为架构的*深度*。有关神经网络结构的说明，请参见图 14.5。

![图 14.5 四层神经网络示意图](img/505482_2_En_14_Fig5_HTML.png)

每一层由节点（也称为神经元）组成，代表来自前一层信息的非线性变换。输入层中的节点接收每个训练样本的输入特征 *X* = (*X*[1]*, …,* *X*[*p*])，并将加权输出传输到隐藏层。输出层中的 *d* 个节点代表输出特征 ![$$Y = \left( {Y_1 ,\ldots, Y_{d}} \right)$$](img/505482_2_En_14_Chapter_TeX_IEq7.png)。

令 ![$$l \in \{ 1,2, \ldots ,L\}$$](img/505482_2_En_14_Chapter_TeX_IEq8.png) 表示从 1 到 *L* 的层索引。NN 通过将数据的学习特征通过应用于输入特征的 *L* 个非线性变换在不同层之间传递，从而在数据上训练模型以进行预测。我们明确描述一个深度学习架构如下。对于隐藏层，可以应用各种激活函数，例如 logistic、sigmoid 和径向基函数（RBF）。我们在表 14.1 中总结了一些激活函数及其定义。

表 14.1 激活函数列表

| 激活函数 | 定义 |
| --- | --- |
| 恒等函数 | *f* (*x*) = *x* |
| Logistic 函数 | *f* (*x*) = 1*/*(1 + exp(*−x*)) |
| 双曲正切函数 | *f* (*x*) = tanh(*x*) |
| 修正线性单元（ReLU）函数 | *f*(*x*) = max*{x,* 0*}* |




设 $f^{(0)}, f^{(1)} , \ldots ,f^{(L)}$ 为这些层给定的单变量激活函数。为简化符号，令 $f$ 为给定的激活函数。假设 $U = \left( {U_1 , \ldots ,U_k } \right)^{\text{X}}$ 是一个 $k$ 维输入。我们将 $f(U)$ 简记为 $f(U) = \left( {f\left( {U_1 } \right), \ldots ,f\left( {U_k } \right)} \right)^{\text{X}}$。

令 $N[l]$ 表示第 $l$ 层的节点数，其中 $l = 1, \ldots, L$。为保持符号一致性，令 $N_0 = p$，且 $N_{(L + 1)} = d$。为构建第 $l$ 层，令 $W^{(l - 1)} \in R^{N_l \times N_{l - 1} }$ 为权重矩阵，$b^{(l-1)} \in R^{N_l }$ 为阈值或激活水平，其中 $l = 1, \ldots ,L + 1$。那么，第 $l$ 层的这 $N[l]$ 个节点 $Z^{(l)} \in R^{N_l }$ 由下式形成：
$$ Z^{(I)} = f^{(l - 1)} \left( {W^{(l - 1)} Z^{(l - 1)} + b^{(l - 1)} } \right), $$
其中 $l = 1, \ldots ,L + 1$。具体来说，深度学习神经网络通过以下迭代构建：
$$ \begin{aligned} Z^{(1)} & = f^{(0)} \left( {W^{(0)} X + b^{(0)} } \right) \\ Z^{(2)} & = f^{(1)} \left( {W^{(1)} Z^{(1)} + b^{(1)} } \right)\\ Z^{(3)} & = f^{(2)} \left( {W^{(2)} Z^{(2)} + b^{(2)} } \right) \\ & \vdots \\ Z^{(I)} & = f^{(I - 1)} \left( {W^{(I - 1)} Z^{(I - 1)} + b^{(I - 1)} } \right) \\ & \vdots \\ Z^{(L)} & = f^{(L - 1)} \left( {W^{(L - 1)} Z^{(L - 1)} + b^{(L - 1)} } \right) \\ \hat{Y} & = f^{(L)} \left( {W^{(L)} Z^{(L)} + b^{(L)} } \right) \end{aligned}$$

最后，深度学习神经网络使用输入 $W$ 和学习参数 $W = \left\{ {W^{(0)} ,W^{(1)} , \ldots ,W^{(L)} } \right\}$ 以及 $b = \left\{ {b^{(0)} ,b^{(1)} , \ldots ,b^{(L)} } \right\}$ 通过 $\hat{Y}$ 来预测 $Y$。因此，深度学习神经网络通过下式预测 $Y$：
$$ F^{W,b} (X): = f^{(L)} \left( {W^{(L)} Z^{(L)} + b^{(L)} } \right). $$

一旦深度神经网络的架构（即 $L$ 和 $N_l$，其中 $i = 1, \ldots ,L$）以及激活函数 $f^{(l)}$（其中 $l = 1, \ldots, L$）被确定，我们就需要解决训练问题以找到学习参数 $W = \left\{ {W^{(0)} ,W^{(1)} , \ldots ,W^{(L)} } \right\}$ 和 $b = \left\{ {b^{(0)} , \ldots, b^{(L)} } \right\}$，使得解 $\hat{W}$ 和 $\hat{b}$ 满足
$$ \hat{W},\hat{b} = \mathop {\arg \min }\limits_{W,b} \;_{\text{n}}^{\underline{1}} \sum_{i = 0}^{\text{n}} {L\left( {Y^{(i)} ,F^{W,b} \left( {X^{(i)} } \right)} \right)} $$
这里，$L$ 是损失函数。

构建神经网络的一些缺点总结如下。首先，输入和输出变量之间的关系是神秘的，因为神经网络的结构可能非常复杂。其次，如何设计和优化神经网络结构是通过一个复杂的实验过程来确定的。例如，隐藏层数、每个隐藏层中的节点数以及每层激活函数的不同组合，会产生不同的分类准确率。因此，学习一个神经网络通常很耗时。

## 14.5 学习计划

在第 14.4.1 节中，我们描述了如何预处理数据，并介绍了 Python 编程。我们将 Python 脚本推迟到附录中。第 14.4.2 节详细描述了调整过程以确定最佳调整参数，因为在每种方法中选择最佳调整参数没有快速途径。这五种机器学习方法的性能通过学习曲线进行比较。

### 14.5.1 数据预处理与 Python 编程

首先，我们按如下方式预处理数据。由于数据集相当完整，不存在缺失数据问题。我们对连续变量（如 $X[12]$ 到 $X[17]$ 和 $X[18]$ 到 $X[23]$）进行对数变换，因为它们高度偏斜。

Python 由 Guido van Rossum 创建，于 1991 年首次发布，是一种用于通用编程的高级编程语言。Python 已成功应用于机器学习技术，并具有广泛的应用。有关使用 Python 进行机器学习，请参阅 Raschka (2015)。为简单起见，我们在附录中提供 Python 代码，用于预处理数据并将机器学习方法应用于数据集。

### 14.5.2 调整最佳参数

参数的最佳组合基于测试分数和交叉验证分数等标准来确定。为了计算测试分数，我们将数据集随机分为 70% 的训练集和 30% 的测试集。在拟合算法时，我们只使用训练集。然后，我们使用剩余的 30% 测试集来计算该方法的正确分类百分比，这也称为预测准确率或测试分数。

此外，为了研究算法是否稳定以及是否存在过拟合问题，我们计算交叉验证分数。我们将 70% 的训练集进一步分为十个子集，并使用其中九个子集作为训练数据，一个子集作为测试数据来拟合算法。通过轮换哪个子集作为测试集，这十个预测准确率的平均值就是交叉验证分数。

我们选择最佳调整参数的规则如下。我们首先绘制不同调整参数组合的测试分数和交叉验证分数。最佳调整参数是最简单的，以达到最高的测试分数，而交叉验证分数则用于后续检查是否存在过拟合问题。

上述过程提供了一个选择最佳调整参数的简单规则。我们注意到，还有其他替代方法来选择最佳调整参数。例如，选择调整参数的最佳组合以最大化性能度量（如 F1 分数或 AUC）。



图 14.6 比较了在不同调优参数组合下的测试分数和交叉验证分数：*k* 取值为 1*,* 21*,* 41, ..., 81，以及两种加权方案（均匀权重和距离权重）。均匀加权和距离加权的测试分数大致相同，也与两个交叉验证分数接近。因此，我们选择更简单的均匀加权，并将 *k* 设为 50，因为当 *k* 大于 50 时，所有四个分数似乎都趋于稳定。

![](img/505482_2_En_14_Fig6_HTML.png)

图 14.6

使用信用卡数据集的训练数据和交叉验证，*k*-近邻算法在均匀权重和距离权重下关于 *k* 的验证曲线

图 14.7 比较了决策树的测试分数和交叉验证分数。我们测试了基尼指数和信息增益的熵作为分裂标准。同时，我们调整了节点分裂所需的最小样本数，因为这实际上改变了对决策树的剪枝程度。较低的要求允许决策树将数据分裂成小组，增加了树的复杂度，对应于较低的剪枝。较高的要求阻止了更多节点的创建，降低了树的复杂度，对应于更高的剪枝。

![](img/505482_2_En_14_Fig7_HTML.png)

图 14.7

使用信用卡数据集的训练数据和交叉验证，决策树在基尼指数和信息增益下关于最小分裂样本数的验证曲线

由于使用基尼指数和熵的测试分数接近，我们选择基尼指数，因为它是默认的分裂标准。另一方面，训练分数和交叉验证分数都不受剪枝程度的影响。因此，我们选择 80% 的样本作为最小分裂要求，以构建一个最大深度较小的决策树。

图 14.8 显示该算法收敛得相当快。这表明，与决策树类似，数据具有良好的聚类特性。就提升法而言，这意味着不存在许多困难实例（即异常实例，算法无法将其与其他相似实例进行比较）。我们决定使用最大树深度为 1，因为它更具普适性，且性能不逊于最大深度为 2 的情况；同时使用 10 个估计器，因为它能提供更好的性能，且该数据集并未从更多估计器中获益。

![](img/505482_2_En_14_Fig8_HTML.png)

图 14.8

使用信用卡数据集的训练数据和交叉验证，提升法在树最大深度为 1 和 2 时关于估计器数量的验证曲线

图 14.9 比较了使用多项式核和 RBF 核的支持向量机在最大迭代次数分别为 1100、1600、2100 和 2600 时的测试分数和交叉验证分数。我们的实验建议使用 RBF 核，因为它比多项式核性能好得多，且运行速度也更快。此外，我们使用最大迭代次数为 2100，因为更大的最大迭代次数值并未带来测试分数的进一步提升。

![](img/505482_2_En_14_Fig9_HTML.png)

图 14.9

使用信用卡数据集的训练数据和交叉验证，支持向量机在多项式和 RBF 函数下关于最大迭代次数的验证曲线

我们使用 ReLU 函数作为激活函数。对于神经网络，我们决定测试隐藏层数和每层隐藏神经元的数量。图 14.10 比较了神经网络的测试分数和交叉验证分数。上图调整了隐藏层数，建议我们选择三个隐藏层。在三个隐藏层的基础上，下图调整了每层的隐藏神经元数，建议我们每层使用 15 个神经元作为合适的大小。

![](img/505482_2_En_14_Fig10_HTML.png)

图 14.10

使用信用卡数据集的训练数据和交叉验证，神经网络分别在上图和下图中关于隐藏层数和每层神经元数的验证曲线

### 14.5.3 学习曲线

图 14.11 比较了这五种机器学习方法在使用第 14.4.2 节获得的最优调优参数时，准确率随样本数量（训练集大小）的变化情况，以观察准确率是否随样本数量增加而趋于稳定。结果表明，KNN、决策树和提升法的性能随样本数量增加保持稳定。但是，支持向量机的性能随样本数量增加而变差。结论是，对于信用卡数据集，决策树算法表现最佳。它不仅产生最高的准确率，而且运行速度最快。

![](img/505482_2_En_14_Fig11_HTML.png)

图 14.11

针对信用卡数据集，决策树、神经网络、提升法、支持向量机和 *k*-近邻关于样本数量的学习曲线

## 14.6 总结与结论

在本章中，我们介绍了五种机器学习方法：*k*-近邻、决策树、提升法、支持向量机和神经网络，用于预测信用卡持卡人违约。为进行说明，我们使用一个包含 29,999 个实例和 23 个特征的数据集进行数据分析，并提供了实现的 Python 脚本。我们的研究表明，在预测信用卡持卡人违约方面，决策树在学习曲线上表现最佳。

由于个人债务风险管理至关重要，值得在未来研究中探讨以下方向。本文的一个局限性是我们只使用了一个数据集。根据 Butaru 等人 (2016) 的观点，应使用多个数据集来展示机器学习算法的稳健性，并应进行成对比较以验证哪种机器学习算法优于其他算法 (Demšar 2006; García and Herrera 2008)。

本章仅使用准确率作为衡量标准来比较不同的机器学习方法。实际上，除了标准度量（如精确率、召回率、F1 分数和 AUC）之外，考虑成本敏感框架或利润度量来比较不同的机器学习算法也很有意义，如 Verbraken 等人 (2014)、Bahnsen 等人 (2015) 和 Garrido 等人 (2018) 所做的研究。

随着近期海量数据的可用性，Moeyersoms 和 Martens (2015) 解决了能源行业客户流失预测中的高基数属性问题。此外，预测更长期的违约或违约时间（使用生存分析）也很有意义。最后但同样重要的是，开发针对极罕见事件的方法至关重要。所有上述问题都值得未来研究。在下一章中，我们将讨论如何使用深度神经网络预测信用卡逾期。

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2023J. Lee et al.Essentials of Excel VBA, Python, and R[`doi.org/10.1007/978-3-031-14283-3_15`](https://doi.org/10.1007/978-3-031-14283-3_15)

# 15. 深度学习及其在信用卡逾期预测中的应用



作者：孙婷，新泽西学院；李约翰^(1  )，张九然^(2  )，高丽娟^(3  ) 和 李正辉^(4  )
(1)PBBEF 研究中心，新泽西州莫里斯普莱恩斯，美国
(2)国立清华大学，新竹，台湾
(3)德明财经科技大学金融学院，台北市，台湾
(4)罗格斯商学院，新泽西州立大学，新泽西州北布伦瑞克，美国

李约翰（通讯作者）
邮箱：johnleeexcelvba@gmail.com
张九然
邮箱：jrchang@mx.nthu.edu.tw
高丽娟
邮箱：ljkao@gs.takming.edu.tw
李正辉
邮箱：cflee@business.rutgers.edu

## 15.1 引言

本章旨在介绍深度学习（也称为深度神经网络，DNN）的理论，并提供其应用于信用卡违约预测的示例。它解释了 DNN 的内部工作原理，将其与传统机器学习算法区分开来，描述了其结构和超参数优化，并讨论了深度学习和其他机器学习算法中常用的技术（例如，正则化、交叉验证和欠采样/过采样）。它展示了该算法如何用于解决现实世界的问题。本章部分采用了孙和瓦萨赫利（2018）研究中的数据分析部分，以说明深度学习算法的理论如何付诸实践。

全球范围内，信用卡违约的高风险正在增加。在美国，根据 NerdWallet 的统计数据，“从一个月结转到下一个月的信用卡余额在 2020 年 3 月达到了 4388 亿美元”，并且“信用卡债务在过去一年增长了 6%以上，在过去五年增长了 31%以上”（Issa 2019）。

许多机器学习技术已被提出用于评估信用卡相关风险，并表现出色，例如判别分析、逻辑回归、决策树和支持向量机（Marqués 等人 2012），以及传统的人工神经网络（Koh 和 Chan 2002；Thomas 2000）。作为一种新兴的人工智能（AI）技术，深度学习已被应用于医疗保健、计算机游戏以及其他数据复杂且庞大的领域，并取得了“最先进的”性能（Hamet 和 Tremblay 2017）。这项技术在许多人类决策不足的其他领域展现出巨大的应用潜力（Ohlsson 2017）。

孙和瓦萨赫利（2018）撰写了一篇题为“*预测信用卡违约：深度神经网络的应用*”的论文。他们论文中使用的数据来自巴西一家主要银行，包含信用卡持有人的人口统计特征（例如，职业、年龄和居住地区）以及历史交易信息（例如，现金提取总额）。其目标是使用深度学习方法评估信用卡违约风险。这项研究证明了 DNN 在协助金融机构量化和管理信用风险，以支持信用卡发放和贷款审批决策方面的有效性。所提出的深度学习模型与其他机器学习算法进行了比较，发现其在整体预测准确性的度量指标——更好的 ![$${F}_{1}$$](img/505482_2_En_15_Chapter_TeX_IEq1.png) 和 AUC 方面优于其他算法。结果表明，对于具有大规模、严重不平衡问题和复杂结构的现实数据集，深度学习将是帮助检测异常值的有效工具。

本章其余部分组织如下。第二节回顾了除孙和瓦萨赫利（2018）之外，使用深度学习预测违约风险的先前文献。第三节概述了深度学习方法，并介绍了深度学习的结构及其超参数。第四节描述了数据集和属性。建模过程和结果分别在第五节和第六节中呈现和报告。第七节对本章进行总结。

## 15.2 文献综述

评估信用卡违约风险是信用风险管理中的一个具有挑战性的问题。先前的研究认为这是一个复杂且非线性的问题，需要复杂的方法（Albanesi 和 Domonkos 2019）。使用深度学习技术预测信用卡违约的研究流包含的论文数量有限。Hamori 等人（2018）使用来自 UCI 机器学习库^(⁴)的数据集，开发了一系列机器学习模型来预测信用卡违约支付。该数据集共有 30,000 个观测值，其中 6,636 个观测值为违约支付。有 23 个预测变量，包括信用卡持有人的基本人口统计数据、历史支付记录、账单金额以及先前支付金额等信息。他们比较了具有不同激活函数的深度学习模型与集成学习技术、装袋法、随机森林和提升法的性能。结果表明，提升法具有最强的预测能力，而深度学习模型的性能依赖于激活函数（即 Tanh 和 ReLu）的选择、隐藏层数量以及正则化方法（即 Dropout）。

作为深度学习的一个简单应用，张等人（2017）也分析了来自 UCI 机器学习库的数据集，并开发了一个信用卡违约预测模型。他们的数据代表了台湾 2005 年的信用卡违约情况，包含 22 个预测变量，包括年龄、教育程度、婚姻状况和财务账户特征。所开发的深度学习模型的结果与线性回归和支持向量机的结果进行了比较。研究发现，深度学习在处理能力方面优于其他模型，这使其适用于大型、复杂的金融数据。

滕和李（2019）使用来自台湾一家主要银行（通过 UCI 机器学习库获得）的 29,999 个观测值和 23 个预测变量的数据集，检验了五种技术（最近邻、决策树、提升法、支持向量机和神经网络）对信用卡违约的预测能力。他们的工作显示了与先前研究不一致的结果：在验证曲线方面，决策树在其他方法中表现最佳。



Albanesi 和 Domonkos（2019）声称，深度学习方法是“专门为在具有高维数据和影响感兴趣结果的因素之间复杂非线性交互模式的环境中进行预测而设计的，而标准回归方法在此类环境中表现不佳。”他们利用 Experian 信用局的匿名信用档案数据，提出了一种基于深度学习的消费者违约预测模型。该数据包含 100 万户家庭的 200 多个变量，描述了信用卡、银行卡、其他循环信贷、汽车贷款、分期贷款、商业贷款等信息。对于所提出的模型，他们在每一层应用了 dropout，并在所有神经元上使用了 ReLu。他们的结果表明，所提出的模型始终优于传统的信用评分模型。

## 15.3 方法论

### 15.3.1 深度学习概述

深度学习也称为深度神经网络（DNN）。由于技术限制，尽管人工神经网络（ANN）的概念已有数十年历史，但直到 2000 年代初 Hinton 等人（2006）在一篇题为“深度信念网络的快速学习算法”的论文中首次引入深度学习后，ANN 才取得了实质性进展。在他们的论文中，Hinton 及其同事开发了一种能够高精度分类手写数字的深度神经网络。此后，学者们探索了这项技术，并证明深度学习能够在自动驾驶汽车、围棋游戏和自然语言处理（NLP）等多个领域取得最先进的成果。

DNN 由多层人工神经元组成，这些神经元彼此全连接。DNN 的核心思想是，这些神经元层从海量观测数据中自动学习，识别潜在模式，并将数据分类到不同的类别中。如图 15.1 所示，一个简单的 DNN 由相互连接的神经元层（如图 15.1 中的圆圈所示）组成。它包含一个输入层、两个隐藏层^(⁵)和一个输出层。输入层接收原始数据，识别数据中最基本的元素，并将其传递给隐藏层。隐藏层进一步分析、提取数据表示，并将输出发送到下一层。输出层在接收到前一层的数据表示后，将数据分类到预定义的类别中（例如，学生的 A、B、C 等级）。在每一层内，神经元执行复杂的非线性计算，输出将被赋予一个权重。加权输出随后通过一个变换进行组合，并传输到下一层。随着数据从一层处理并传输到另一层，DNN 提取更高层次的数据表示，这些表示是根据其他更低层次的表示定义的（Bengio 2012a, b; Goodfellow et al. 2016; Sun and Vasarhelyi 2017）。![](img/505482_2_En_15_Fig1_HTML.png)

图 15.1

简化深度神经网络的架构。

引自 Marcus (2018)

### 15.3.2 深度学习与传统机器学习方法^(⁶)

DNN 是传统人工神经网络的一种特例，具有更深的神经元层次结构。当今大量的可用数据和计算能力的巨大增长，使得训练具有深层层次结构的神经网络成为可能。凭借巨大的层数深度和海量的神经元，DNN 比只有一两个隐藏层的传统神经网络具有更强的表示能力。在 DNN 中，随着模型训练的每次迭代，输出层提供的最终分类结果将与实际观测值进行比较以计算误差，DNN 通过在下一轮训练中更新权重和其他参数，逐渐从数据中“学习”。经过多轮模型训练后，算法会遍历数据，直到误差无法进一步降低（Sun and Vasarhelyi 2017）。然后，使用验证数据来检查数据过拟合情况，并使用所选模型来预测保留数据，即样本外测试。本文将在下一节讨论权重、迭代、过拟合和样本外测试的概念。

深度学习的一个关键特征是它在特征工程方面表现出色。传统机器学习通常依赖人类专家的知识来识别关键数据特征，以降低数据复杂性并消除无关属性产生的噪声，而深度学习则无需人工干预，自动从数据本身学习高度抽象的特征（Sun and Vasarhelyi 2017）。例如，一个用于人脸识别的卷积神经网络（CNN）可以在第一层和第二层识别像素和边缘等基本元素，然后在后续层识别面部的部分，最后输出面部的高级表示。DNN 的这一特性被视为“*比传统机器学习向前迈出了一大步*”（Shaikh 2017）。深度学习与其他机器学习技术的另一个重要区别在于其性能随数据规模增长的表现。深度学习算法从过去的例子中学习。因此，它们需要足够大量的数据来理解潜在的复杂模式。当数据集较小或较简单时，DNN 的性能可能不会优于决策树等传统机器学习算法。但随着数据规模的增加，它们的性能将显著提高（Shaikh 2017）。

因此，深度学习在非结构化数据分析方面表现出色，并取得了显著突破。它现在可以实时地自动检测图像中的物体（Szegedy 2014）、翻译语音（Levy 2016）、理解文本（Abdulkader et al. 2016）以及下围棋（Silver et al. 2016），其性能优于人类水平（Heaton et al. 2016）。领先会计师事务所的专业人士深入研究这项技术。毕马威的 Clara 可以审查全部数据以检测异常；普华永道的 Halo 能够进行风险评估；德勤的 Argus 可以审查发票和电子邮件等文本文件；安永开发了语音识别系统 Goldie。

### 15.3.3 DNN 的结构与超参数

1.  (1)

    层与神经元

    如前所述，DNN 由包含神经元的层组成。要构建一个 DNN，首先需要确定层数和神经元数。DNN 有许多类型。例如，多层感知机（MLP）、卷积神经网络（CNN）、递归神经网络（RNN）和循环神经网络（RNN）。DNN 的架构如下：

    1.  a.

        输入层

        只有一个输入层，其目标是接收数据。该层包含的神经元数量通常等于数据中的变量数量（有时，会包含一个额外的神经元作为偏置神经元）。

    2.  b.

        输出层




与输入层类似，深度神经网络恰好有一个输出层。输出层中的神经元数量由模型的目标决定。如果模型是回归器，输出层只有一个神经元；而分类器的神经元数量则取决于因变量的类别标签数量。

### 3. c. 隐藏层

选择隐藏层数量和每层神经元数量没有“经验法则”。这取决于问题的复杂性和数据的性质。对于许多问题，可以从单个隐藏层开始，并检查预测准确度。然后不断添加更多层，直到测试误差不再改善为止（Bengio 2012a, b）。同样，神经元数量的选择也基于“试错法”。本文从最少的神经元开始，逐步增加数量，直到模型达到最佳性能。换句话说，当模型开始对训练集过拟合时，就停止增加神经元。

### 1. (2) 其他超参数

#### 2. a. 权重和偏置

根据之前的讨论，我们了解到在神经网络中，输入由输入层的神经元接收，然后在彼此全连接的神经元层之间传输。前一层的输入必须足够强才能传递到后一层。为了使输入数据能够在层间传输，会对输入数据应用一个权重和一个偏置项，以控制层间连接的强度。也就是说，权重会影响输入对输出的影响程度。在训练开始之前，神经网络会被赋予随机的权重和偏置。随着训练的继续，权重和偏置会根据“试错法”进行调整，直到模型达到最佳预测性能，即期望值与模型输出之间的差异（由后面将讨论的代价函数表示）最小化。^(⁷)

偏置是一个常数项，加到输入和权重的乘积上，目的是将输出向正方向或负方向偏移，以减少其方差。假设你希望一个深度神经网络在所有输入为 0 时返回 2。如果激活函数（即输入和权重的乘积）的结果是 0，你可以添加一个值为 1 的偏置来确保输出为 1。如果不包含偏置会发生什么？深度神经网络只是对输入和权重执行矩阵乘法。这很容易引入过拟合问题（Malik 2019）。

#### 3. b. 代价函数

代价函数是衡量神经网络性能的指标，它基于给定的训练样本和期望输出。代价函数的一个例子是均方误差（MSE），它简单地计算每个输出与真实值之间的平方差并取平均值。其他更复杂的例子包括交叉熵代价、指数代价、Hellinger 距离、Kullback–Leibler 散度等。

#### 4. c. 激活函数

激活函数是应用于当前神经元接收到的输入和传输到下一层神经元的输出之间的数学函数。^(⁸) 具体来说，激活函数用于为深度神经网络引入非线性。它是对输入数据执行的非线性变换，变换后的输出将作为输入数据传递到下一层（Radhakrishnan 2017）。激活函数帮助神经网络学习复杂数据并提供准确的预测。没有激活函数，神经网络的权重只会执行线性变换，即使堆叠多层也等同于单层，这过于简单，无法学习复杂数据（Gupta 2017）。相比之下，“*一个足够大的、具有非线性激活函数的深度神经网络理论上可以逼近任何连续函数*”（Géron 2019）。一些常用的非线性激活函数包括 Sigmoid（也称为 Logistic）、Tanh（双曲正切）、ReLU（修正线性单元）、Leaky ReLU、参数化 ReLU、Softmax、Swish 等。每种函数都有其优缺点，激活函数的选择依赖于试错法。分类多层感知机通常在其隐藏层使用 ReLU，在输出层使用 Softmax 或 Sigmoid（Géron 2019）。

如图 15.2 所示，该图描述了神经网络的内部工作原理。在神经网络中，神经元是一个基本的处理单元，执行两个功能：收集输入和产生输出。一旦神经元接收到输入，每个输入都会乘以一个权重，乘积被求和并加上偏置，然后应用激活函数产生输出，如图 15.2 所示（Mohamed 2019）。

![图 15.2 神经网络的内部工作原理。引自 Mohamed (2019)](img/505482_2_En_15_Fig2_HTML.png)

#### 5. d. 学习率、批大小、迭代次数和训练轮数

由于机器学习项目通常使用有限规模的数据，为了优化学习过程，本研究采用了一种迭代过程，持续调整模型权重或偏置的值。这种策略称为梯度下降（Rumelhart et al. 1986; Brownlee 2016b）。显而易见，仅更新参数一次是不够的，因为这会导致欠拟合（Sharma 2017）。因此，整个训练数据需要被算法多次通过（前向和反向传播）并学习，直到达到代价函数的全局最小值。每次整个数据通过算法称为一个训练轮数。随着训练轮数的增加，神经网络中的参数更新次数增多，训练准确度和验证准确度都会提高。^(⁹) 因为不可能一次将整个数据集输入算法，所以数据集被分成若干部分，称为批次。完成一个训练轮数所需的批次数称为迭代次数。学习率是学习过程中参数更新的幅度。较低的学习率需要更多的训练轮数，因为每次更新对参数的调整较小，反之亦然（Ding et al. 2020）。

#### 6. e. 过拟合与正则化

一个非常复杂的模型可能会导致过拟合问题，这意味着模型在训练集上表现优异，但在测试集上预测准确度较低。这是因为像深度神经网络这样的复杂模型可以检测到训练集中的特殊模式。如果数据包含大量噪声（或者数据量太小），模型实际上检测到的是噪声本身的模式，而不是泛化到测试集（Geron 2019）。为了避免过拟合，可以采用正则化约束来简化模型，以减少泛化误差。需要调整正则化参数来控制学习过程中应用的正则化强度。




有几种正则化技术，例如 L1 和 L2 正则化、Dropout 以及早停法。L1 或 L2 正则化通过向损失函数添加惩罚项来限制模型容量。正则化的强度由其参数值（例如`lambda`）控制。通过添加正则化项，权重矩阵的值会减小，从而降低模型的复杂度（Kumar 2019）。Dropout 是深度神经网络中最常用的正则化技术之一。在每次学习迭代中，它会随机移除一些神经元及其所有传入和传出连接。Dropout 可以应用于输入层和隐藏层。这种方法可以被视为一种集成技术，因为它允许每次迭代使用不同的神经元集合，从而产生不同的输出集合。一个参数（概率）用于控制将被删除的神经元数量（Jain 2018）。早停技术是一种交叉验证策略，我们将训练集的一部分划分为验证集。我们使用训练集学习数据模式来构建模型，并在验证集上评估模型的性能。具体来说，该研究监控模型在验证集上的预测误差。如果模型在验证集上的性能没有改善，而训练误差在下降，则立即停止进一步训练模型。需要配置两个参数：一个是需要监控的量（例如验证误差）；另一个是在训练停止前，性能没有进一步改善的轮数（Jain 2018）。

## 15.4 数据

数据分析部分使用的信用卡数据来自巴西一家大型银行。最终数据集包含三个子集，包括：(1) 描述信用卡持卡人个人特征的数据集（例如，性别、年龄、年收入、居住地、职业、账户年龄和信用评分）；(2) 提供银行在 2013 年 9 月记录的账户级累积交易信息的数据集（例如，账户被计费的频率、付款次数和国内现金取款次数）；以及 (3) 包含 2013 年 6 月账户级交易的数据集（例如，已进行的信用卡循环付款、授权交易金额超过信用卡付款循环限额的金额，以及逾期天数）。

原始交易集包含基于 2013 年 6 月交易的 6,516,045 条账户级记录，其中 45,017 条是使用逾期信用卡进行的，6,471,028 条是合法的。对于每位信用卡持卡人，原始交易集与个人特征集和累积交易集相匹配。本研究的目标是调查信用卡持卡人的特征和消费行为，并利用它们开发一个用于信用卡逾期的智能预测模型。一些交易数据在信用卡持卡人级别进行了汇总。例如，客户进行的所有交易在其拥有的所有信用卡上进行汇总，并生成一个新变量`TRANS_ALL`。另一个派生变量`TRANS_OVERLMT`是客户在其拥有的所有信用卡上进行的授权交易超过信用额度的平均金额。

经过汇总、标准化、剔除具有缺失变量的观测值以及丢弃零方差变量后，共有 44 个输入数据字段（其中，15 个字段与信用卡持卡人特征相关，6 个变量提供基于银行截至 2013 年 9 月记录的信用卡持卡人所有历史交易的累积信息，23 个属性总结了 2013 年 6 月的账户级记录），这些字段与 711,397 名信用卡持卡人相关联。换句话说，对于每位信用卡持卡人，有 15 个变量描述其个人特征，6 个变量总结其过去的消费行为，23 个变量报告客户在 2013 年 6 月使用其拥有的所有信用卡进行的交易。最终数据是不平衡的，因为只有 6,537 名客户逾期。在本研究中，当信用卡客户的任何信用卡账户在 2013 年 9 月因信用卡逾期而被银行永久冻结时，该客户被定义为逾期。表 15.1 总结了输入数据。输入数据字段在附录 15.1 中列出并解释。

表 15.1 数据结构

| 面板 A：逾期与合法观测值 |
| --- |
| 数据集 | 逾期观测值（百分比） | 合法观测值（百分比） | 总计（百分比） |
| --- | --- | --- | --- |
| 信用卡数据 | 6,537 (0.92%) | 704,860 (99.08%) | 711,397 (100%) |

| 面板 B：数据内容 |
| --- |
| 数据类别^(¹⁰) | 数据字段数 | 时间段 |
| 客户特征 | 15 | 截至 2013 年 9 月 |
| 累积交易信息 | 6 | 截至 2013 年 9 月 |
| 交易信息 | 23 | 2013 年 6 月 |
| 总计 | 44 |   |

## 15.5 实验分析

数据分析过程在配备 64 GB RAM、64 位操作系统的英特尔®至强®处理器上执行。本分析使用的软件是`H2O`，一个开源的机器学习和预测分析平台。`H2O`提供深度学习算法，帮助用户根据不同的问题训练深度神经网络（Candel 等 2020）。本研究使用`H2O Flow`，这是`H2O`的笔记本风格用户界面。它是一个基于浏览器的交互式环境，允许用户导入文件、拆分数据、开发模型、迭代改进模型并进行预测。`H2O Flow`将命令行计算与图形用户界面相结合，为每个操作（例如选择超参数）提供点击式界面。^(¹¹) 这一特性使得编程技能有限的用户（如审计员）比使用其他工具更容易构建自己的机器学习模型。

### 15.5.1 数据拆分

机器学习中数据拆分的目标是在将模型投入生产之前，评估模型对新数据的泛化能力。整个数据被分为两个集合：训练集和测试集。数据分析师通常使用训练集训练模型，并使用测试集进行测试。通过评估测试集上的错误率，数据分析师可以评估未来新数据上的错误率。但如何选择最佳模型？更具体地说，如何确定使模型优于其他模型的最佳超参数集？一个解决方案是通过将部分训练集保留为验证集，并监控所有候选模型在验证集上的性能来调整这些超参数。通过这种方法，多个具有不同超参数的模型在缩减后的训练集（即完整训练集减去验证集）上进行训练，并将选择在验证集上表现最佳的模型。当前分析使用交叉验证技术。交叉验证^(¹²)是一种流行的方法，尤其是在数据量有限时。它充分利用训练集中的所有数据实例，通常比其他方法产生偏差更小的估计（Brownlee 2018）。



首先，将 20%的数据保留为测试集，^(¹³) 该测试集将用于对最终调优模型的性能进行可靠评估。采用分层抽样方法，以确保测试集与整体数据集具有相同的类别分布（违约类与合法类）。对于剩余的 80%数据（以下简称“剩余集”），采用五折交叉验证。在`H[2]O`中，五折交叉验证的工作方式如下：总共构建六个模型。前五个模型称为交叉验证模型，最后一个模型称为主模型。为了构建这五个交叉验证模型，使用分层抽样将剩余集分为五组，以确保每组具有相同的类别分布。构建第一个交叉验证模型时，使用第 2、3、4、5 组作为训练数据，并用构建的模型对第 1 组进行预测；构建第二个交叉验证模型时，使用第 1、3、4、5 组作为训练数据，并用构建的模型对第 2 组进行预测，依此类推。这样就得到了五个留出预测结果。接下来，使用整个剩余集训练构建主模型，其训练指标和交叉验证指标将在后文报告。交叉验证指标的计算方式如下：将五个留出预测结果合并为一个针对完整训练数据集的预测。然后，将这个“留出预测”与真实标签进行比较评分，计算出整体的交叉验证指标。这种方法是对留出预测进行全新评分，而不是取五个交叉验证模型指标的平均值（`H[2]O.ai 2018`）。

### 15.5.2 超参数调优

在拟合模型之前需要配置超参数（Tartakovsky et al. 2017）。超参数的选择至关重要，因为它决定了网络的结构以及控制训练过程的变量（例如学习率和权重）（Radhakrishnan 2017），这反过来会导致预测性能的优劣差异（Tartakovsky et al. 2017）。为了选择最佳的超参数值，通常使用两种流行的超参数优化技术：网格搜索和随机搜索。

网格搜索的基本思想是，用户为每个超参数选择几个网格点（例如，隐藏层数量选择 2、3 和 4），并使用这些超参数值的每一种组合来训练模型。将选择表现最佳的组合。与网格搜索不同，随机搜索评估给定数量的随机组合。在每次迭代中，它为每个超参数使用一个随机值。假设用户控制进行 500 次迭代，随机搜索将为每个超参数使用 500 个随机值。

相比之下，网格搜索仅尝试用户为每个超参数选择的几个值的所有组合。当我们探索的组合相对较少时，这种方法效果很好，但当超参数搜索空间很大时，随机搜索更可取，因为您可以通过控制迭代次数来更好地控制超参数搜索的计算成本。

在本分析中，采用网格搜索来选择 DNN 中的一些关键超参数和其他设置，例如隐藏层数量、神经元数量以及激活函数。采用最简单的 DNN 形式——多层感知机（MLP）作为神经网络的基本结构。由于模型本身非常简单，因此未应用正则化。通过网格搜索，选择产生最低验证误差的超参数组合。这导致选择了三个隐藏层。换句话说，DNN 由五个全连接层组成（一个输入层、三个隐藏层和一个输出层）。输入层包含 322 个神经元。^(¹⁴) 第一个隐藏层包含 175 个神经元，第二个隐藏层包含 350 个神经元，第三个隐藏层包含 150 个神经元。最后，输出层有 2 个输出神经元，^(¹⁵) 这是本研究的分类结果（信用卡持卡人是否违约）。隐藏层数量和神经元数量决定了神经网络结构的复杂性。构建一个具有适当结构、适合数据复杂性的神经网络至关重要。虽然较少的层数或神经元可能导致欠拟合，但极其复杂的 DNN 会导致过拟合（Radhakrishnan 2017）。

它使用`均匀分布初始化`方法将网络权重初始化为从均匀分布生成的 0 到 0.05 之间的小随机数，然后在整个网络中前向传播权重。在每个神经元处，权重与输入数据相乘、聚合，并通过激活函数传输。

模型在三个隐藏层上使用`ReLu`激活函数，以解决由 Bengio、Simard 和 Frasconi（1994）引入的梯度爆炸/消失问题（Jin et al. 2016; Baydin et al. 2016）。由于是二元预测，输出层应用了`Sigmoid`激活函数。表 15.2 描述了神经网络的结构。

表 15.2

DNN 的结构

| 层 | 神经元数量 | 类型 | 初始权重分布/激活函数 |
| --- | --- | --- | --- |
| 1 | 322 | 输入 | 均匀分布 |
| 2 | 175 | 隐藏层 1 | ReLu |
| 3 | 350 | 隐藏层 2 | ReLu |
| 4 | 150 | 隐藏层 3 | ReLu |
| 5 | 2 | 输出 | Sigmoid |

DNN 模型的训练轮数为 10。学习率定义了网络更新其参数的速度。它没有使用恒定的学习率来更新每个训练轮次的参数（例如网络权重），而是采用自适应学习率，允许为每层指定不同的学习率（Brownlee 2016a; Lau 2017）。需要指定两个参数`Rho`和`Epsilon`来实现自适应学习率算法。`Rho`类似于动量，与先前权重更新的记忆有关。典型值在 0.9 到 0.999 之间。本研究使用 0.99。`Epsilon`类似于初始训练期间的学习率退火和后期阶段的动量，它允许向前推进。它防止学习过程陷入局部最优。典型值在 1e-10 到 1e-4 之间。本研究中 epsilon 的值为 1e-8。批大小是单个批次中存在的训练观测总数。这里使用的批大小为 32。

### 15.5.3 处理数据不平衡的技术



整个数据集存在类别不平衡问题。绝大多数信用卡持卡人没有逾期行为。共有 6,537 个实例被标记为“逾期”类别，而其余 704,860 个实例被标记为“正常”类别。为避免数据不平衡，过采样和欠采样是两种常用的重采样技术。过采样通过复制少数类（在我们的案例中是逾期类）的实例来增加其数量，而欠采样则通过删除多数类（在我们的案例中是正常类）的实例来减少其数量。我们再次应用`网格搜索`来尝试这两种方法，结果发现过采样对我们的数据效果更好。表 15.3 总结了训练集、5 折交叉验证集和测试集中的类别分布。^(¹⁶)

表 15.3

类别分布

|   | 训练集（过平衡） | 5 折交叉验证集 | 测试集 |
| --- | --- | --- | --- |
| 逾期观测值 | 563,744 | 5,260 | 1,277 |
| 正常观测值 | 563,766 | 563,786 | 141,074 |
| 总计 | 1,127,530 | 569,046 | 142,351 |

为了比较深度神经网络（DNN）与传统神经网络、逻辑回归、朴素贝叶斯和决策树的预测性能，我们使用了相同的数据集、数据划分和预处理方法来构建预测模型。交叉验证的结果将在下一节中报告。

## 15.6 结果

### 15.6.1 预测变量重要性

本分析评估了每个预测变量在解释目标变量方差方面的独立贡献。图 15.3 列出了前 10 个重要指标及其相对于最重要变量的重要性得分。

![](img/505482_2_En_15_Fig3_HTML.png)

图 15.3

前十个预测变量的重要性

最强大的预测变量是`TRANS_ALL`，即客户在 6 月份所有信用卡上授权交易的总金额，这表明客户消费越多，其在 9 月份出现严重逾期问题的风险就越高。第二重要的预测变量是`LOCATION`，表明居住在某些地区的客户更有可能拖欠信用卡债务。与相对重要性为 1（作为最重要指标）的`TRANS_ALL`相比，`LOCATION`的相对重要性为 0.9622。紧随其后的是现金提取额度（`CASH_LIM`）和给予客户在无需支付财务费用的情况下付清新余额的天数（`GRACE_PERIOD`）。这一结果表明，银行为客户提供便利的灵活性促进了逾期行为的发生。其他重要的数据字段包括`BALANCE_CSH`（现金提取的当前余额）、`PROFESSION`（客户的职业）、`BALANCE_ROT`（信用卡循环付款的当前余额）、`FREQUENCY`（截至 2013 年 9 月客户被计费的次数）以及`TRANS_OVERLMT`（客户所有信用卡账户上授权交易超过限额的平均金额）。最后一个预测变量是客户在 2013 年 6 月所有信用卡付款超过到期日的平均天数。

### 15.6.2 交叉验证集的预测结果

我们应用了一系列指标来评估所构建的 DNN 在交叉验证中的预测性能。当前分析还使用了一个具有单个隐藏层和相当数量神经元的传统神经网络算法来构建类似的预测模型。逻辑回归、朴素贝叶斯和决策树技术也被用于执行相同的任务。接下来，我们使用这些指标来比较 DNN 和其他模型的预测结果。

如表 15.4 所示，DNN 的总体准确率为 99.54%，略低于传统神经网络和决策树，但高于其他两种方法。由于验证数据中存在严重的类别不平衡，仅凭分类准确率无法为模型选择提供有用信息，因为一个模型可能对所有预测都预测多数类的值，从而获得很高的分类准确率。因此，我考虑了一组额外的指标。

表 15.4

预测性能^(¹⁷)

| 指标 | DNN | 传统神经网络 | 决策树 (J48) | 朴素贝叶斯 | 逻辑回归 |
| --- | --- | --- | --- | --- | --- |
| 总体准确率 | 0.9954 | 0.9955 | 0.9956 | 0.5940 | 0.9938 |
| 召回率 | 0.6042 | 0.5975 | 0.5268 | 0.8774 | 0.4773 |
| 精确率 | 0.8502 | 0.8739 | 0.9922 | 0.0196 | 0.7633 |
| 特异性 | 0.9990 | 0.9980 | 0.9999 | 0.5913 | 0.9986 |
| ![$${F}_{1}$$](img/505482_2_En_15_Chapter_TeX_IEq2.png) | 0.7064 | 0.6585 | 0.6882 | 0.0383 | 0.5874 |
| ![$${F}_{2}$$](img/505482_2_En_15_Chapter_TeX_IEq3.png) | 0.6413 | 0.6204 | 0.5813 | 0.0898 | 0.5166 |
| ![$${F}_{0.5}$$](img/505482_2_En_15_Chapter_TeX_IEq4.png) | 0.7862 | 0.7016 | 0.8432 | 0.0243 | 0.6816 |
| *假阴性率* | *0.3958* | *0.4027* | *0.4732* | *0.1226* | *0.5227* |
| *假阳性率* | *0.0010* | *0.0020* | *0.0001* | *0.4087* | *0.0014* |
| *AUC* | *0.9547* | *0.9485* | *0.881* | *0.7394* | *0.8889* |
| 模型构建时间 | 8 小时 3 分 13 秒 | 13 分 56 秒 | 0.88 秒 | 9 秒 | 34 秒 |

特异性（也称为真阴性率）衡量的是被正确识别为阴性的比例。在本案例中，它是指被正确识别为非逾期的正常持卡人的百分比。DNN 的真阴性率为 0.9990，是所有算法中第二高的分数。这一结果表明，DNN 分类器在正确识别正常客户方面表现卓越。决策树的特异性略高，为 0.9999。传统神经网络和逻辑回归的特异性得分也很高。然而，朴素贝叶斯的真阴性率较低，为 0.5913。这意味着许多正常观测值被朴素贝叶斯模型错误地识别为逾期观测值。假阴性率是第二类错误率。它是被错误识别为阴性的阳性比例。DNN 的假阴性率为 0.3958，表明有 39.58%的逾期客户未被分类器检测到。这是第二低的分数。最低的是朴素贝叶斯生成的 0.1226。到目前为止，似乎朴素贝叶斯模型由于较低的真阴性率和假阴性率，倾向于将所有观测值都视为违约观测值。假阳性率被称为第一类错误率。它是被错误分类为阳性的阴性比例。表格显示，决策树的第一类错误率为 0.01%，高于 DNN 的 0.1%。这一结果表明，正常客户不太可能被决策树和 DNN 识别为问题客户。



精确率和召回率是衡量逾期检测分类器能力的两个重要指标，其中精确率^(¹⁸)衡量的是所有被识别为逾期的样本中，实际逾期样本所占的比例。DNN 的精确率为 0.8502，低于决策树和传统神经网络的 0.9922 和 0.8739，但高于其他两种算法。具体来说，朴素贝叶斯模型的得分极低，仅为 0.0196。这个数字表明，几乎所有被识别为逾期的样本实际上都是合法的观测值。另一方面，召回率^(¹⁹)则表示，对于所有实际逾期的样本，分类器成功识别出了多少。它也被称为敏感度或真正例率（TPR），可以看作是衡量分类器完整性的指标。DNN 的召回率为 0.6042，是除朴素贝叶斯外所有模型中的最高分。这个数字也意味着 39.58%的逾期观测未被我们的模型识别出来，这与假阴性率（FNR）的结果一致。

虽然决策树和传统神经网络模型在精确率方面优于 DNN，但 DNN 在召回率方面表现更优。因此，有必要同时考虑精确率和召回率来评估模型的性能。现有的数据挖掘研究经常使用三种 F 分数，即$${F}_{1}$$、$${F}_{2}$$和$${F}_{0.5}$$来完成这项工作（Powers 2011）。$${F}_{1}$$分数^(²⁰)是精确率和召回率的调和平均数，对两者同等看待。而$${F}_{2}$$^(²¹)通过赋予召回率比精确率更高的权重，认为召回率比精确率更重要；$${F}_{0.5}$$^(²²)则赋予召回率比精确率更低的权重。DNN 的$${F}_{1}$$、$${F}_{2}$$和$${F}_{0.5}$$分数分别为 0.7064、0.6413 和 0.7862。结果表明，除$${F}_{0.5}$$外，DNN 展现出比其他模型更高的整体性能。

分类器的整体能力也可以通过受试者工作特征（ROC）曲线下面积（AUC）来衡量。ROC 曲线（见图 15.4）绘制了当判别阈值在 0 和 1 之间变化时，召回率与假阳性率的关系。同样，与其他模型相比，DNN 提供了最高的 AUC 值 0.9547，显示出其强大的两类区分能力。最后，模型构建时间表明，由于计算的复杂性，开发一个 DNN 是一个耗时的过程（超过 8 小时）。

![ROC 曲线——交叉验证指标](img/505482_2_En_15_Fig4_HTML.png)

图 15.4

ROC 曲线——交叉验证指标

### 15.6.3 测试集上的预测

交叉验证的结果展示了具有最优超参数的模型性能。模型的实际预测能力通过测试集上的样本外测试来衡量。表 15.5 是测试集的混淆矩阵。DNN 将 85 名合法信用卡持卡人错误分类为逾期客户。此外，在 1277 名逾期客户中，有 773 名被成功检测出来。

表 15.5

DNN 的混淆矩阵（测试集）

| 实际/预测 | 合法观测 | 逾期观测 | 总计 |
| --- | --- | --- | --- |
| 合法观测 | 140,989 | 85 | 141,074 |
| 逾期观测 | 504 | 773 | 1277 |
| 总计 | 141,493 | 858 | 142,351 |

表 15.6 中的样本外测试结果和图 15.5 中的 ROC 曲线均表明，DNN 模型在检测逾期方面总体表现有效，这反映在其最高的 AUC 值 0.9246 上。召回率为 0.6053，是第二高的值。召回率的最高值是朴素贝叶斯模型的 0.8677。DNN 的精确率也是第二高，为 0.9009。综合考虑精确率和召回率，DNN 以最高的$${F}_{1}$$分数 0.7241 优于其他模型。这一结果与所有模型在交叉验证集上的结果一致。具体来说，测试集的$${F}_{1}$$分数高于交叉验证集的分数。其余指标也支持，与其他模型相比，DNN 在识别信用卡逾期方面表现更有效。

表 15.6

样本外测试结果

| 指标 | DNN | 传统神经网络 | 朴素贝叶斯 | 逻辑回归 | 决策树 (J48) |
| --- | --- | --- | --- | --- | --- |
| 总体准确率 | 0.9959 | 0.9941 | 0.6428 | 0.9949 | 0.9944 |
| 召回率 | 0.6053 | 0.5521 | 0.8677 | 0.5770 | 0.4527 |
| 精确率 | 0.9009 | 0.7291 | 0.0217 | 0.8047 | 0.9080 |
| 特异性 | 0.9994 | 0.9981 | 0.6407 | 0.9987 | 0.9996 |
| $${F}_{1}$$ | 0.7241 | 0.6283 | 0.0424 | 0.6721 | 0.6042 |
| $${F}_{2}$$ | 0.6478 | 0.5802 | 0.0987 | 0.6116 | 0.5032 |
| $${F}_{0.5}$$ | 0.8208 | 0.6851 | 0.0270 | 0.7459 | 0.7559 |
| 假阴性率 | 0.3947 | 0.4479 | 0.1323 | 0.4230 | 0.5473 |
| 假阳性率 | 0.0006 | 0.0019 | 0.3593 | 0.0013 | 0.0004 |
| AUC | 0.9246 | 0.9202 | 0.7581 | 0.8850 | 0.8630 |

![ROC 曲线——测试指标](img/505482_2_En_15_Fig5_HTML.png)

图 15.5

ROC 曲线——测试指标

## 15.7 结论

本章介绍了深度学习及其在信用卡逾期预测中的应用。它描述了 DNN 训练和验证的过程、超参数调优，以及如何处理数据过拟合和不平衡问题等。利用巴西一家大型银行的真实数据，我们构建了一个 DNN，基于客户的基本人口统计信息和历史交易记录来预测严重的信用卡逾期。与传统的神经网络、逻辑回归、朴素贝叶斯和决策树模型相比，样本外测试的结果表明，深度学习在预测准确性方面具有优势。



# 16. 使用 Python 进行二叉树/三叉树期权定价

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) Center for PBBEF Research, Morris Plains, NJ, USA
(2) National Tsing Hua University, Hsinchu, Taiwan
(3) College of Finance, Takming University of Science and Technology, Taipei City, Taiwan
(4) Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USA

John Lee (通讯作者)
Email: johnleeexcelvba@gmail.com

Jow-Ran Chang
Email: jrchang@mx.nthu.edu.tw

Lie-Jane Kao
Email: ljkao@gs.takming.edu.tw

Cheng-Few Lee
Email: cflee@business.rutgers.edu

## 16.1 引言

二叉树期权定价模型是用于期权定价的最著名模型之一。当期权期限被划分为多个二叉树周期时，二叉树定价过程会产生更精确的结果。学习二叉树期权定价模型的一个问题是，当二叉树的周期数很大时，其计算量非常大。一个十期的二叉树将需要为看涨期权和看跌期权分别进行 2047 次计算。因此，大多数书籍不会展示超过三期的二叉树。

为了解决二叉树期权定价模型计算量大的问题，我们将使用 Python 编程。本章将尽力以较少的数学方式来呈现二叉树期权模型。在第 16.2 节中，给出了使用二叉树模型为欧式看涨期权和看跌期权定价的方法。同时也会包含一些基本的金融概念。在第 16.3 节中，给出了使用二叉树模型为美式期权定价的方法。除了二叉树期权模型外，第 16.4 节还介绍了三叉树期权定价模型。第 16.5 节为结论。

## 16.2 使用二叉树模型进行欧式期权定价

欧式期权是一种将行权限制在其到期日的合约。换句话说，如果标的证券（如股票）的价格发生了变动，投资者不能提前行权并交割或卖出股票。相反，看涨或看跌操作只能在期权到期日进行。在竞争性市场中，为了避免套利机会，具有相同收益结构的资产必须具有相同的价格。期权的估值一直是一项具有挑战性的任务，而定价差异会导致套利机会。布莱克-斯科尔斯模型仍然是用于期权定价的最受欢迎的模型之一，但它存在局限性。二叉树期权定价模型是另一种用于期权定价的流行方法。

接下来，我们使用二叉树期权定价模型来考虑一个周期的欧式期权价值。股票价格可能上涨也可能下跌。让我们看一个例子，我们确切知道一只价格为 100 美元的股票在下一个周期内要么上涨 10%，要么下跌 10%，并且一个周期后的行权价为 100 美元。下图展示了股票价格、看涨期权价格和看跌期权价格的决策树。

![](img/505482_2_En_16_Figa_HTML.png)

让我们首先考虑看涨期权的定价问题。使用单期二叉树，我们可以说明股票上涨时的价格和下跌时的价格。由于我们知道股票可能的期末价值，我们可以推导出看涨期权可能的期末价值。如果股票价格上涨到 110 美元，那么看涨期权的价格将是 10 美元（110 美元 - 100 美元）。如果股票价格下跌到 90 美元，看涨期权的价值将为 0 美元，因为它将低于 100 美元的行权价。我们刚刚讨论了第 1 期看涨期权的可能期末价值。但是，我们真正感兴趣的是，在已知看涨期权两个可能结果价值的情况下，其当前的价值。

为了帮助确定单期看涨期权的价值，了解以下情况很有用：通过购买股票和债券的组合，可以复制看涨期权价值的两种可能状态。下面是复制价格上涨到 110 美元这种情况的公式。我们将假设债券的利率为 7%。

$$
\begin{aligned}
110S + 1.07B & = 10 \\
90S + 1.07B & = 0 \\
\end{aligned}
$$

我们可以使用简单的代数来求解*S*和*B*。我们需要做的第一件事是重新排列第二个方程，如下所示：

$$
1.07B = - 90S
$$

利用上述方程，我们可以将第一个方程重写为

$$
\begin{array}{*{20}c}
{110S + ( - 90S) = 10} \\
{20S = 10} \\
{S = .5} \\
\end{array}
$$

我们可以通过将*S*的值 0.5 代入第一个方程来求解*B*。

$$
\begin{aligned}
& 110(.5) + 1.07B = 10 \\
& \quad \quad 55 + 1.07B = 10 \\
& \quad \quad \quad 1.07B = - 45 \\
\end{aligned}
$$

$$
B = - 42.05607
$$

因此，从上述简单的代数运算中，我们应该在第 0 期购买 0.5 股 IBM 股票，并以 7%的利率借入 42.05607 美元，以复制看涨期权的收益。这意味着看涨期权的价值应为 0.5 × 100 − 42.05607 = 7.94393 美元。如果情况并非如此，就会产生套利利润。例如，如果看涨期权以 8 美元的价格出售，将产生 0.056607 美元的利润。这将导致看涨期权的卖出增加。看涨期权供应的增加将压低其价格。如果看涨期权以 7 美元的价格出售，将节省 0.94393 美元。这种节省将导致对看涨期权的需求增加。均衡点将是 7.94393 美元。



利用上述概念和流程，Benninga (2000) 推导出一个单期看涨期权模型：
$$ C = q_{u} \times {\text{Max}}[S(1 + u) - X,0] + q_{d} \times {\text{Max}}[S(1 + d) - X,0] $$
(16.1)
其中
$$ q_{u} = \frac{i - d}{{(1 + i)(u - d)}} $$
$$ q_{d} = \frac{u - i}{{(1 + i)(u - d)}} $$
$$ \begin{aligned} u & = {\text{上涨因子}} \\ d & = {\text{下跌因子}} \\ i & = {\text{利率}} \\ \end{aligned} $$
令 `i` = `r`，`p` = (`r` − `d`)/(`u` − `d`)，1 − `p` = (`u` − `r`)/(`u` − `d`)，`R` = 1/(1 + `r`)。则
$$ C_{u} = {\text{Max}} [S(1 + u) - X,0] $$
$$ C_{d} = {\text{Max}} [S(1 + d) - X,0] $$
其中 `C[u]` = 上涨后的看涨期权价格，`C[d]` = 下跌后的看涨期权价格。那么，看涨期权的价值为：
$$ C = \left[ {pC_{u} + (1 - p)C_{d} } \right]/R $$
(16.2)
下面计算上述单期看涨期权的价值，其中执行价格 `X` 为 $100，无风险利率为 7%。我们假设股票在任何给定时期的价格要么上涨 10%，要么下跌 10%。
$$ \begin{aligned} X & = \$ 100 \\ S & = \$ 100 \\ u & = 1.10 \\ d & = .9 \\ R & = 1 + r = 1 + .07 \\ p & = (1.07 - .90)/(1.10 - .90) \\ C & = [.85(10) + .15(0)]/1.07 = \$ 7.94 \\ \end{aligned} $$
因此，根据上述计算，看涨期权的价值为 $7.94。根据上述计算，看涨期权定价二叉树应如下所示：
![](img/505482_2_En_16_Figb_HTML.png)
对于看跌期权，当股票价格下跌至 $90 时，有
$$ \begin{aligned} 110S + 1.07B & = 0 \\ 90S + 1.07B & = 10 \\ \end{aligned} $$
`S` 和 `B` 将被解为
$$ \begin{aligned} S & = - .5 \\ B & = 51.04 \\ \end{aligned} $$
这告诉我们，在第 0 期，我们应该以 7% 的利率借出 $51.04，并卖出 .5 股股票，以复制第 1 期的看跌期权收益。并且，看跌期权的价值应为 100*(−.5) + 51.40 = −50 + 51.40 = 1.40。使用我们在讨论看涨期权时使用的相同套利论证，1.40 必须是看跌期权的均衡价格。与看涨期权类似，Benninga (2000) 推导出一个单期看跌期权模型：
$$ P = q_{u} {\text{Max}} [X - S(1 + u),\;0] + q_{d} {\text{Max}} [X - S(1 + d),\;0] $$
(16.3)
其中
$$ q_{u} = \frac{i - d}{{(1 + i)(u - d)}} $$
$$ q_{d} = \frac{u - i}{{(1 + i)(u - d)}} $$
$$ u = {\text{上涨因子}} $$
$$ d = {\text{下跌因子}} $$
$$ i = {\text{利率}} $$
令 `i` = `r`，`p` = (`r` − `d`)/(`u` − `d`)，1 − `p` = (`u` − `r`)/(`u` − `d`)，`R` = 1/(1 + `r`)。则上涨和下跌后的看跌期权价格分别为：
$$ P_{u} = {\text{Max}} [X - S(1 + u),\;0] $$
$$ P_{d} = {\text{Max}} [X - S(1 + d),\;0] $$
那么我们有
$$ P = \left[ {pP_{u} + (1 - p)P_{d} } \right]/R $$
(16.4)
例如，假设执行价格 `X` 为 $100，无风险利率为 7%。则
$$ P = [.85(0) + .15(10)]/1.07 = \$ 1.40 $$

### 16.2.1 欧式期权定价——两期

我们现在来看两期期权的定价。下图显示了基于上一节所述参数的股票价格二叉树。
![](img/505482_2_En_16_Figc_HTML.png)
我们可以假设股票价格要么上涨 10%，要么下跌 10%。根据我们的假设，股票可能达到的最高价值是 $121。根据我们的假设，股票可能达到的最低价值是 $81。在第二期，当股票价格为 $121 时，看涨期权的价值是股票价格减去执行价格，即 $121 − 100，或 $21。在第二期，当股票价格为 $121 时，看跌期权的价值是执行价格减去股票价格，即 $100 − $121，或 −$21。负值对投资者没有价值，因此看跌期权的价值将为 $0。在第二期，当股票价格为 $81 时，看涨期权的价值是股票价格减去执行价格，即 $81 − $100，或 −$19。负值对投资者没有价值，因此看涨期权的价值将为 $0。在第二期，当股票价格为 $81 时，看跌期权的价值是执行价格减去股票价格，即 $100 − $81，或 $19。我们可以用同样的方法推导出第二期股票其他可能价值对应的看涨和看跌期权价值。下图显示了第二期可能的看涨和看跌期权价值。
![](img/505482_2_En_16_Figd_HTML.png)
![](img/505482_2_En_16_Fige_HTML.png)
我们不能像计算第二期那样计算第一期的看涨和看跌期权价值，因为这不是股票的最终价值。在第一期，有两个可能的看涨期权价值。一个是股票价格上涨时的价值，另一个是股票价格下跌时的价值。上图所示的看涨期权决策树显示了第一期看涨期权的两个可能价值。如果我们只关注股票价格从第一期上涨时的看涨期权价值，我们会注意到它类似于单期看涨期权的决策树。如下所示。
![](img/505482_2_En_16_Figf_HTML.png)
与单期看涨期权的定价一样，当股票价格从第 0 期上涨时，看涨期权的价格将为 $16.68。由此产生的二叉树如下所示。
![](img/505482_2_En_16_Figg_HTML.png)
同样，我们可以为股票价格下跌时的看涨期权定价。当股票价格从第 0 期下跌时，看涨期权的价格为 $0。由此产生的决策树如下所示。
![](img/505482_2_En_16_Figh_HTML.png)
同样，我们可以为第 0 期的看涨期权定价。由此产生的二叉树如下所示。
![](img/505482_2_En_16_Figi_HTML.png)
我们可以用与计算看涨期权价值相同的方法计算看跌期权的价值。看跌期权的二叉树如下所示。
![](img/505482_2_En_16_Figj_HTML.png)

### 16.2.2 欧式期权定价——*N* 期



Benninga (2000, 第 260 页) 通过一个具有 *n* 期的二项式期权定价模型，分别推导出了看涨期权和看跌期权的价格，如下所示：

![$$ C = \sum\limits_{i = 0}^{n} {\left( {\begin{array}{*{20}c} n \\ i \\ \end{array} } \right)q_{u}^{i} q_{d}^{n - i} \max [} S(1 + u)^{i} (1 + d)^{n - i} - X,0] $$](images/505482_2_En_16_Chapter/505482_2_En_16_Chapter_TeX_Equ5.png)(16.5)

![$$ P = \sum\limits_{i = 0}^{n} {\left( {\begin{array}{*{20}c} n \\ i \\ \end{array} } \right)q_{u}^{i} q_{d}^{n - i} \max [} X - S(1 + u)^{i} (1 + d)^{n - i} ,0] $$](images/505482_2_En_16_Chapter/505482_2_En_16_Chapter_TeX_Equ6.png)(16.6)

第 5 章展示了如何使用 Excel VBA 来估计二项式期权定价模型。附录 16.1 展示了如何使用 Python 程序来估计二项式期权定价模型。通过使用附录 16.1 中的 Python 程序，图 16.1、16.2 和 16.3 展示了使用初始股价 *S*[0] = 100、执行价格 *X* = 100、*n* = 4 期、利率 r = 0.07、上涨因子 *u* = 1.175 和下跌因子 *d* = 0.85 的二叉树期权定价模拟结果。图 16.1 展示了模拟的股价，图 16.2 和 16.3 分别展示了相应的欧式看涨和看跌期权价格。可以看出，例如，当第 4 期的股价 *S* = 190.61 时，欧式看涨和看跌期权价格分别为 90.61 和 0。当第 4 期的股价 *S* = 52.2 时，欧式看涨和看跌期权价格分别为 0 和 47.8。

![](img/505482_2_En_16_Fig1_HTML.png)

图 16.1 股价模拟

![](img/505482_2_En_16_Fig2_HTML.png)

图 16.2 通过二叉树计算的欧式看涨期权价格

![](img/505482_2_En_16_Fig3_HTML.png)

图 16.3 通过二叉树计算的欧式看跌期权价格

## 16.3 使用二叉树模型进行美式期权定价

美式期权是一种持有人可以在起始日和到期日之间的任何时间行权的期权。因此，美式期权的持有人面临着何时行权的困境。二叉树估值法可以进行调整，以包含在中间日期（而不仅仅是到期日）行权的可能性。这一特性需要纳入美式期权的定价中。与 Black–Scholes 模型相比，二项式期权定价模型对期权卖方有两个优势。首先是其简单性，这使得在商业应用中出错更少。其次是其迭代操作，可以及时调整价格，从而减少买方执行套利策略的机会。例如，由于它为一段时间内的每个节点提供了一系列衍生品估值，因此对于评估美式期权等衍生品非常有用——这类期权可以在购买日和到期日之间的任何时间行权。它也比 Black–Scholes 模型等其他定价模型简单得多。

美式期权定价的第一步与欧式期权相同。对于美式期权，第二步涉及期权的执行价格与股票价格之间的差异。下面给出一个简化的例子。假设有一只股票，其价格为每股 *S* = 100 美元。一个月后，这只股票的价格将上涨 10 美元或下跌 10 美元，形成以下情况：

![$$ \begin{aligned} &amp; S = \$ 100 \\ &amp; {\text{Stock price in one month (up state)}} = \$ 110 \\ &amp; {\text{Stock price in one month (down state)}} = \$ 90 \\ \end{aligned} $$](img/505482_2_En_16_Chapter_TeX_Equv.png)

假设存在一个基于该股票的看涨期权，一个月后到期，执行价格为 100 美元。在上涨状态下，该看涨期权价值 10 美元；在下跌状态下，其价值为 0 美元。假设一位投资者购买了半股股票，并卖出或出售了一份看涨期权。今天的总投资是半股股票的价格减去期权的价格，而月底可能的收益为：

![$$ \begin{aligned} &amp; {\text{Cost}}\;{\text{today}} = \$ 50 - {\text{option}}\;{\text{price}} \\ &amp; {\text{Portfolio}}\;{\text{value (up}}\;{\text{state)}} = \$ 55 - max(\$ 110 - \$ 100,\;0) = \$ 45 \\ &amp; {\text{Portfolio}}\;{\text{value (down}}\;{\text{state)}} = \$ 45 - max(\$ 90 - \$ 100,\;0) = \$ 45 \\ \end{aligned} $$](img/505482_2_En_16_Chapter_TeX_Equw.png)

无论股价如何变动，投资组合的收益都是相等的。鉴于这一结果，假设没有套利机会，投资者在一个月内应获得无风险利率的回报。今天的成本必须等于按无风险利率折现一个月的收益。因此，需要求解的方程为：

![$$ {\text{Option}}\;{\text{price}} = \$ {5}0 - \$ {45} \times e^{ - rT} ,\;{\text{where}}\;e\;{\text{is}}\;{\text{the}}\;{\text{mathematical}}\;{\text{constant}}\;{2}.{7183} $$](img/505482_2_En_16_Chapter_TeX_Equx.png)

假设无风险利率为每年 3%，*T* 等于 0.0833（1 除以 12），那么今天该看涨期权的价格为 5.11 美元。

## 16.4 替代树模型

在本节中，我们将介绍三种二叉树方法和一种三叉树方法来为期权定价。三种二叉树方法包括 Cox 等人 (1979)、Jarrow 和 Rudd (1983) 以及 Leisen 和 Reimer (1996)。这些方法将生成不同类型的标的资产树，以表示资产运动的不同趋势。Kamrad 和 Ritchken (1991) 将二叉树方法扩展到多项式近似模型。三叉树方法是多项式模型的一种。

### 16.4.1 Cox、Ross 和 Rubinstein 模型



Cox 等人（1979）（以下简称 CRR）提出了一种替代的参数选择，同样能创建一个风险中性估值环境。价格乘数 `u` 和 `d` 仅取决于波动率 `σ` 和 `δt`，而与漂移率无关！

$$u={e}^{\sigma \sqrt{\delta t}}$$

$$d=\frac{1}{u}$$

为了补偿 `u` 和 `d` 中漂移分量的缺失，CRR 树中价格上涨的概率通常大于 0.5，以确保价格的期望值在每一步都以 exp[(`r` − `q`)`δt`] 的因子增长。`p` 的计算公式为

$$p=\frac{{e}^{(r-q)\delta t}-d}{u-d}$$

令 `f[i,j]` 表示节点 (`i`, `j`) 处的期权价值，其中 `i` 表示第 `j` 期（`j` = 0,1,2,…, `n`）中的第 `i` 个节点。注意在二叉树模型中，`i` = 0, …, `j`。因此，节点 (`i`, `j`) 处的标的资产价格为 `Su^(j)d^(i−j)`。在到期日，我们有

$$ f_{i,N} = \max \left[ {Su^{i} d^{n - i} - X,0} \right]\quad i = 0,1, \ldots ,n $$

沿时间反向推导（减小 `j`），我们得到

$${f}_{i,j}={e}^{-r\delta t}[p{f}_{i+1,j+1}+\left(1-p\right){f}_{i,j+1}]$$

Lee 等人（2000, p 237）推导出了一个 `N` 期二项式期权定价模型中期权和看跌期权的定价公式，分别为

$$ C = \frac{1}{{R^{n} }}\sum\limits_{k = 0}^{n} {\frac{n!}{{k!(n - k!)}}p^{k} (1 - p)^{n - k} \max [} 0,(1 + u)^{k} (1 + d)^{n - k} S - X] $$

(16.7)

$$ P = \frac{1}{{R^{n} }}\sum\limits_{k = 0}^{n} {\frac{n!}{{k!(n - k!)}}p^{k} (1 - p)^{n - k} \max [} 0,X - (1 + u)^{k} (1 + d)^{n - k} S] $$

(16.8)

### 16.4.2 三叉树

由于二叉树方法的计算成本较高，Kamrad 和 Ritchken（1991）提出了多项式模型。新的多项式模型将现有模型作为特例包含在内。更通用的模型在计算上被证明更高效。

![](img/505482_2_En_16_Figk_HTML.png)

用代数式表示，三叉树的参数为

$$u={e}^{\lambda \sigma \sqrt{\delta t}}$$

$$d=\frac{1}{u}$$

概率 `p` 的公式为

$${p}_{u}=\frac{1}{2{\lambda }^{2}}+\frac{(r-{\sigma }^{2}/2)\sqrt{\delta t}}{2\lambda \sigma }$$

$${p}_{m}=1-\frac{1}{{\lambda }^{2}}$$

$${p}_{d}=1-{p}_{u}-{p}_{m}$$

如果参数 `λ` 等于 1，则三叉树模型简化为二叉树模型。以下是基于三叉树模型的标的资产价格模式。

附录 16.2 展示了如何使用 Python 程序来估计三叉树期权定价模型。图 16.4、16.5 和 16.6 展示了使用初始股价 `S[0]` = 50、执行价格 `X` = 50、`n` = 6 期、利率 `r` = 0.04 和 `λ` = 1.5 的三叉树期权定价模拟结果。图 16.4 展示了模拟的股票价格，图 16.5 和 16.6 分别展示了相应的欧式看涨期权和看跌期权价格。例如，如图所示，当第 6 期的股价 `S` = 84.07 时，欧式看涨期权和看跌期权的价格分别为 34.07 和 0。当第 6 期的股价 `S` = 29.74 时，欧式看涨期权和看跌期权的价格分别为 0 和 20.25。

![](img/505482_2_En_16_Fig4_HTML.png)

图 16.4 三叉树模拟的股票价格

![](img/505482_2_En_16_Fig5_HTML.png)

图 16.5 三叉树计算的欧式看涨期权价格

![](img/505482_2_En_16_Fig6_HTML.png)

图 16.6 三叉树计算的欧式看跌期权价格

## 16.5 总结

尽管使用计算机程序可以使这些密集的计算变得容易，但对未来价格的预测仍然是二项式期权定价模型的一个主要局限性。时间间隔越精细，以高精度预测每期末的收益就越困难。然而，能够纳入不同期间预期变化的灵活性是一个优点，这使其适用于定价美式期权，包括提前行权估值。使用二项式模型计算的值与使用其他常用模型（如 Black–Scholes）计算的值非常接近，这表明了二项式模型在期权定价方面的实用性和准确性。二项式定价模型可以根据交易者的偏好进行开发，并可以作为 Black–Scholes 模型的替代方案。

# 第四部分 财务管理

© 作者，经 Springer Nature Switzerland AG 2023 独家许可 J. Lee 等. Excel VBA、Python 和 R 精要 [`doi.org/10.1007/978-3-031-14283-3_17`](https://doi.org/10.1007/978-3-031-14283-3_17)

# 17. 财务比率分析及其应用

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) PBBEF 研究中心，新泽西州莫里斯普莱恩斯，美国

(2) 国立清华大学，新竹，台湾

(3) 铭传大学财务金融学院，台北市，台湾

(4) 罗格斯大学商学院，新泽西州立大学，新泽西州北布伦瑞克，美国

John Lee（通讯作者）邮箱：johnleeexcelvba@gmail.com

Jow-Ran Chang 邮箱：jrchang@mx.nthu.edu.tw

Lie-Jane Kao 邮箱：ljkao@gs.takming.edu.tw

Cheng-Few Lee 邮箱：cflee@business.rutgers.edu

## 17.1 引言

在本章中，我们将简要回顾强生公司的四张财务报表。利用这些数据，我们试图演示如何计算财务比率。此外，还将详细讨论可持续增长率、经营杠杆系数（DOL）、财务杠杆系数（DFL）和总杠杆系数（DCL）。还将演示如何使用 Excel 程序计算上述信息。



在第 17.2 节中，对财务报表进行了简要回顾。在第 17.3 节中，提供了静态比率分析。在第 17.4 节中，讨论了两种估算可持续增长率的可能方法。在第 17.5 节中，讨论了`DFL`、`DOL`和`DCL`。第 17.6 节提供了章节摘要。附录 17.1 使用 Excel 计算财务比率，附录 17.2 展示了如何使用 Excel 计算可持续增长率，最后附录 17.3 展示了如何使用 Excel 计算`DOL`、`DFL`和`DCL`。

## 17.2 财务报表：简要回顾

公司的年度和季度报告通常包含四张基本财务报表：资产负债表、收益表、留存收益表和财务状况变动表。我们以强生公司（JNJ）的年度合并财务报表为例，讨论这些报表在财务分析和规划中的用途及相关问题。最后，讨论了使用年度财务数据与季度财务数据的问题。

### 17.2.1 资产负债表

资产负债表描述了公司在某一特定时间点的财务状况。它是公司资产和负债财务构成的静态呈现，如同某一时间点的快照。表 17.1 所示的 JNJ 资产负债表分为两个基本分类领域——总资产（借方）和总负债与股东权益（贷方）。

表 17.1 JNJ 公司及其子公司的合并资产负债表

| 合并资产负债表——百万美元（$） | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **资产** | | | | | | | | |
| **流动资产** | | | | | | | | |
| 现金及现金等价物 | 14,911 | 20,927 | 14,523 | 13,732 | 18,972 | 17,842 | 18,107 | 17,305 |
| 有价证券 | 6,178 | 8,279 | 18,566 | 24,644 | 22,935 | 472 | 1,580 | 1,982 |
| 应收账款净额（扣除坏账准备） | 11,309 | 11,713 | 10,985 | 10,734 | 11,699 | 13,490 | 14,098 | 14,481 |
| 存货 | 7,495 | 7,878 | 8,184 | 8,053 | 8,144 | 8,765 | 8,599 | 9,020 |
| 递延所得税 | 3,139 | 3,607 | – | – | – | – | – | – |
| 预付费用及其他应收款 | 3,084 | 4,003 | 3,486 | 3,047 | 3,282 | 2,537 | 2,699 | 2,392 |
| **流动资产合计** | **46,116** | **56,407** | **55,744** | **60,210** | **65,032** | **43,088** | **46,033** | **45,274** |
| 固定资产净值 | 16,097 | 16,710 | 16,126 | 15,905 | 15,912 | 17,005 | 17,053 | 17,658 |
| 无形资产净值 | 28,752 | 27,947 | 27,222 | 25,764 | 26,876 | 53,228 | 47,611 | 47,643 |
| 商誉 | 22,424 | 22,798 | 21,832 | 21,629 | 22,805 | 31,906 | 30,453 | 33,639 |
| 递延所得税 | 4,541 | 3,872 | 6,202 | 5,490 | 6,148 | 7,105 | 7,640 | 7,819 |
| 其他资产 | 3,417 | 4,949 | 3,232 | 4,413 | 4,435 | 4,971 | 4,182 | 5,695 |
| **资产总计** | **121,347** | **132,683** | **130,358** | **133,411** | **141,208** | **157,303** | **152,954** | **157,728** |
| **负债与股东权益** | | | | | | | | |
| **流动负债** | | | | | | | | |
| 短期借款及应付票据 | 4,676 | 4,852 | 3,638 | 7,004 | 4,684 | 3,906 | 2,769 | 1,202 |
| 应付账款 | 5,831 | 6,266 | 7,633 | 6,668 | 6,918 | 7,310 | 7,537 | 8,544 |
| 应计负债 | 7,299 | 7,685 | 6,553 | 5,411 | 5,635 | 7,304 | 7,610 | 9,715 |
| 应计返利、退货及促销费用 | 2,969 | 3,308 | 4,010 | 5,440 | 5,403 | 7,201 | 9,380 | 10,883 |
| 应计薪酬及员工相关义务 | 2,423 | 2,794 | 2,751 | 2,474 | 2,676 | 2,953 | 3,098 | 3,354 |
| 应计所得税 | 1,064 | 770 | 446 | 750 | 971 | 1854 | 818 | 2,266 |
| **流动负债合计** | **24,262** | **25,675** | **25,031** | **27,747** | **26,287** | **30,537** | **31,230** | **35,964** |
| 长期债务 | 11,489 | 13,328 | 15,122 | 12,857 | 22,442 | 30,675 | 27,684 | 26,494 |
| 递延所得税 | 3,136 | 3,989 | 2,447 | 2,562 | 2,910 | 8,368 | 7,506 | 5,958 |
| 员工相关义务 | 9,082 | 7,784 | 9,972 | 8,854 | 9,615 | 10,074 | 9,951 | 10,663 |
| 其他负债 | 8,552 | 7,854 | 8,034 | 10,241 | 9,536 | 9,017 | 8,589 | 11,734 |
| **负债合计** | **56,521** | **58,630** | **60,606** | **62,261** | **70,790** | **97,143** | **93,202** | **98,257** |
| **股东权益** | | | | | | | | |
| 优先股——无面值 | – | – | – | – | – | – | – | – |
| 普通股——每股面值$1.00 | 3,120 | 3,120 | 3,120 | 3,120 | 3,120 | 3,120 | 3,120 | 3,120 |
| 累计其他综合收益 | (5,810) | (2,860) | (10,722) | (13,165) | (14,901) | (13,199) | (15,222) | (15,891) |
| 留存收益 | 85,992 | 89,493 | 97,245 | 103,879 | 110,551 | 101,793 | 106,216 | 110,659 |
| 库存股前股东权益 | 83,302 | 89,753 | 89,643 | 93,834 | 98,770 | 91,714 | 94,144 | 97,888 |
| 减：库存股（按成本计） | 18,476 | 15,700 | 19,891 | 22,684 | 28,352 | 31,554 | 34,632 | 38,417 |
| **股东权益合计** | **64,826** | **74,053** | **69,752** | **71,150** | **70,418** | **60,160** | **59,752** | **59,471** |
| **负债与股东权益总计** | **121,347** | **132,683** | **130,358** | **133,411** | **141,208** | **157,303** | **152,954** | **157,728** |

在借方，账户分为六组：流动资产、非流动有价证券、固定资产（`PP&E`）、无形资产、递延所得税和其他资产。流动资产代表短期账户，如现金及现金等价物、有价证券和应收账款、存货、递延所得税和预付费用。应注意，该组中的递延所得税是流动递延所得税，将在一年内转化为所得税。

资产包括所有固定资产或资本资产，如房地产、厂房和设备、专用工具以及折旧和摊销准备金。无形资产指研发（`R&D`）资产。

表 17.1 中资产负债表的贷方分为流动负债、长期负债和股东权益。流动负债下包括以下账户：应付账款、应付贷款和票据；应计负债；应计薪酬和所得税。长期负债包括各种形式的长期债务、递延所得税负债、员工相关义务和其他负债。资产负债表的股东权益部分代表公司对投资者的净资产。例如，截至 2012 年 12 月 31 日，JNJ 有 0 百万美元的优先股流通在外，3,120 百万美元的普通股流通在外，以及 85,992 百万美元的留存收益。有时资产负债表的贷方会有优先股和混合证券（例如，可转换债券和可转换优先股）。

资产负债表之所以有用，是因为它描绘了公司的融资和投资政策。使用比较资产负债表（即提供多年数据的报表）可以用来检测趋势和可能的未来问题。JNJ 在其资产负债表上提供了八个期间的信息：2012 年 12 月 31 日、2013 年 12 月 31 日、2014 年 12 月 31 日、2015 年 12 月 31 日、2016 年 12 月 31 日、2017 年 12 月 31 日、2018 年 12 月 31 日和 2019 年 12 月 31 日。然而，资产负债表是静态的，因此在财务分析和规划中应谨慎分析。



### 17.2.2 收益表

强生公司的收益表见表 17.2，描述了截至 12 月 31 日的 12 个月期间的经营成果。通常的利润表期间是年度、季度和月度。强生公司选择了年度报告方式。年度和季度报告均用于外部和内部报告。月度报表主要用于内部目的，例如估算销售和利润目标、判断费用控制情况以及监控长期目标的进展。收益表比资产负债表更具动态性，因为它反映了期间的变化。它为分析师提供了公司在毛利、营业利润和净利润基础上的经营和盈利能力概览。强生公司的收入包括销售收入、利息收入和其他收入/费用。强生公司的成本和费用包括销售成本、销售、营销和管理费用、折旧、损耗和摊销。收入与成本费用之间的差额构成了公司的净利润。比较收益表在财务分析和规划中非常有用，因为它可以洞察公司随时间推移的经营、盈利和融资决策。因此，强生公司列示了连续六年的收益表：2012 年、2013 年、2014 年、2015 年、2016 年、2017 年、2018 年和 2019 年。有了这些信息，评估公司的未来就更容易了。

表 17.2

强生公司及其子公司的合并收益表

| (除每股数据外，单位为百万美元) | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **对客户的销售额 ($)** | 67,224 | 71,312 | 74,331 | 70,074 | 71,890 | 76,450 | 81,581 | 82,059 |
| 产品销售成本 | 21,658 | 22,342 | 22,746 | 21,536 | 21,685 | 25,354 | 27,091 | 27,556 |
| 毛利润 | 45,566 | 48,970 | 51,585 | 48,538 | 50,101 | 51,011 | 54,490 | 54,503 |
| 销售、营销和管理费用 | 20,869 | 21,830 | 21,954 | 21,203 | 20,067 | 21,520 | 22,540 | 22,178 |
| 研发费用 | 7,665 | 8,183 | 8,494 | 9,046 | 9,143 | 10,594 | 10,775 | 11,355 |
| 购入的在研项目 | 1,163 | 580 | 178 | 224 | 29 | 408 | 1,126 | 890 |
| 利息收入 | (64) | (74) | (67) | (128) | (368) | (385) | (611) | (357) |
| 利息费用，扣除资本化部分 | 532 | 482 | 533 | 552 | 726 | 934 | 1,005 | 318 |
| 其他（收入）费用，净额 | 1,626 | 2,498 | (70) | (2,064) | 210 | (42) | 1,405 | 2,525 |
| 重组费用 | – | – | – | 509 | 491 | 509 | 251 | 266 |
| 税前收益 | 13,775 | 15,471 | 20,563 | 19,196 | 19,803 | 17,673 | 17,999 | 17,328 |
| 所得税准备金 | 3,261 | 1,640 | 4,240 | 3,787 | 3,263 | 16,373 | 2,702 | 2,209 |
| **净利润** | **10,514** | **13,831** | **16,323** | **15,409** | **16,540** | **1,300** | **15,297** | **15,119** |
| **基本每股收益 ($)** | **3.50** | **3.76** | **3.67** | **4.62** | **6.04** | **0.48** | **5.70** | **5.72** |
| **稀释每股收益 ($)** | **3.46** | **3.73** | **3.63** | **4.57** | **5.93** | **0.47** | **5.61** | **5.63** |

### 17.2.3 权益表

强生公司的权益表见表 17.3。这些是公司为再投资而保留的收益，而不是以股息形式支付给股东。如果将权益表视为资产负债表和收益表之间的桥梁，就很容易理解。权益表概述了影响留存收益水平的类别：净利润以及宣告的优先股和普通股股息。它也代表了公司股息政策的摘要，并显示了净利润如何分配给股息和再投资。强生公司的权益是投资的资金来源之一，这种内部资金来源对公司非常重要。资产负债表、收益表和权益表使我们能够分析公司在资本结构、资本成本、资本预算和股息政策方面的重要决策。

表 17.3

强生公司及其子公司的合并权益表（2012–2019）（单位：百万美元）

| 合并权益表——百万美元（$） | 总计 | 留存收益 | 累计其他综合收益 | 已发行普通股金额 | 库存股金额 |
| --- | --- | --- | --- | --- | --- |
| **2012 年 12 月 30 日余额** | **$ 64,826** | **85,992** | **(5,810)** | **3,120** | **(18,476)** |
| 净利润 | 13,831 | 13,831 | – | – | – |
| 已付现金股息 | (7,286) | (7,286) | – | – | – |
| 员工薪酬和股票期权计划 | 3,285 | (82) | – | – | 3,367 |
| 回购普通股 | (3,538) | (2,947) | – | – | (591) |
| 回购普通股的付款 | 3,538 | – | – | – | – |
| 其他 | (15) | (15) | – | – | – |
| 其他综合收益（损失），税后净额 | 2,950 | – | 2,950 | – | – |
| **2013 年 12 月 29 日余额** | **$ 74,053** | **89,493** | **(2,860)** | **3,120** | **(15,700)** |
| 净利润 | 16,323 | 16,323 | – | – | – |
| 已付现金股息 | (7,768) | (7,768) | – | – | – |
| 员工薪酬和股票期权计划 | 2,164 | (769) | – | – | 2,933 |
| 回购普通股 | (7,124) | – | – | – | (7,124) |
| 其他 | (34) | (34) | – | – | – |
| 其他综合收益（损失），税后净额 | (7,862) | – | (7,862) | – | – |
| **2014 年 12 月 28 日余额** | **$ 69,752** | **97,245** | **(10,722)** | **3,120** | **(19,891)** |
| 净利润 | 15,409 | 15,409 | – | – | – |
| 已付现金股息 | (8,173) | (8,173) | – | – | – |
| 员工薪酬和股票期权计划 | 1,920 | (577) | – | – | 2,497 |
| 回购普通股 | (5,290) | – | – | – | (5,290) |
| 其他 | (25) | (25) | – | – | – |
| 其他综合收益（损失），税后净额 | (2,443) | – | (2,443) | – | – |
| **2016 年 1 月 3 日余额** | **$ 71,150** | **103,879** | **(13,165)** | **3,120** | **(22,684)** |
| 净利润 | 16,540 | 16,540 | – | – | – |
| 已付现金股息 | (8,621) | (8,621) | – | – | – |
| 员工薪酬和股票期权计划 | 2,130 | (1,181) | – | – | 3,311 |
| 回购普通股 | (8,979) | – | – | – | (8,979) |
| 其他 | (66) | (66) | – | – | – |
| 其他综合收益（损失），税后净额 | (1,736) | – | (1,736) | – | – |
| **2017 年 1 月 1 日余额** | **$ 70,418** | **110,551** | **(14,901)** | **3,120** | **(28,352)** |
| 净利润 | 1,300 | 1,300 | – | – | – |
| 已付现金股息 | (8,943) | (8,943) | – | – | – |
| 员工薪酬和股票期权计划 | 2,077 | (1,079) | – | – | 3,156 |
| 回购普通股 | (6,358) | – | – | – | (6,358) |
| 其他 | (36) | (36) | – | – | – |
| 其他综合收益（损失），税后净额 | 1,702 | – | 1,702 | – | – |
| **2017 年 12 月 31 日余额** | **$ 60,160** | **101,793** | **(13,199)** | **3,120** | **(31,554)** |
| 净利润 | 15,297 | 15,297 | – | – | – |
| 已付现金股息 | (9,494) | (9,494) | – | – | – |
| 员工薪酬和股票期权计划 | 1,949 | (1,111) | – | – | 3,606 |
| 回购普通股 | (5,868) | – | – | – | (5,868) |
| 其他 | (15) | (15) | – | – | – |
| 其他综合收益（损失），税后净额 | (1,791) | – | (1,791) | – | – |
| **2018 年 12 月 30 日余额** | **$ 59,752** | **106,216** | **(15,222)** | **3,120** | **(34,362)** |
| 净利润 | 15,119 | 15,119 | – | – | – |
| 已付现金股息 | (9,917) | (9,917) | – | – | – |
| 员工薪酬和股票期权计划 | 1,933 | (758) | – | – | 2,691 |



### 17.2.4 现金流量表

年度和季度报告中另一个极其重要的部分是现金流量表。该报表在评估公司资金使用情况以及确定这些资金如何筹集方面非常有帮助。强生公司的现金流量表如表 17.4 所示。这些现金流量表由三个部分组成：经营活动产生的现金流量、投资活动产生的现金流量和筹资活动产生的现金流量。现金流量表可以通过直接法或间接法编制。大多数公司，如强生公司，使用间接法编制其现金流量表。对于强生公司而言，现金来源主要由经营活动提供。这些资金的用途包括向股东支付的股息以及用于财产、厂房、设备等的支出。因此，该报表揭示了公司投资、融资和股息政策的一些重要方面；使其成为财务规划和分析的重要工具。

表 17.4

比较现金流量表（**2012–2019**）

| (百万美元) | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **经营活动产生的现金流量** | | | | | | | | |
| 净利润 | 10,514 | 13,831 | 16,323 | 15,409 | 16,540 | 1,300 | 15,297 | 15,119 |
| 将净利润调节为现金流量的调整项 | | | | | | | | |
|   财产和无形资产的折旧和摊销 | 3,666 | 4,104 | 3,895 | 3,746 | 3,754 | 5,642 | 6,929 | 7,009 |
|   基于股票的薪酬 | 662 | 728 | 792 | 874 | 878 | 962 | 978 | 977 |
|   非控股权益 | 339 | – | 87 | 122 | – | – | – | – |
|   委内瑞拉调整 | – | 108 | – | – | – | – | – | – |
|   资产减值 | 2,131 | 739 | 410 | 624 | 283 | 795 | 1,258 | 1,096 |
|   出售资产/业务或权益投资的净收益 |   | −417 | −2,383 | −2,583 | −563 | −1,307 | −1,217 | −2,154 |
|   递延税项准备 | −39 | −607 | 441 | −270 | −341 | 2,406 | −1,016 | −2,476 |
|   应收账款准备金 | 92 | −131 | −28 | 18 | −11 | 17 | −31 | −20 |
| 资产和负债的变化，扣除收购影响 | | | | | | | | |
|   应收账款增加 | −9 | −632 | −247 | −433 | −1,065 | −633 | −1,185 | −289 |
|   存货（增加）/减少 | −1 | −622 | −1,120 | −449 | −249 | 581 | −644 | −277 |
|   应付账款和应计负债（减少）/增加 | 2,768 | 1,821 | 1,194 | 287 | 656 | 1,725 | 3,951 | 4,060 |
|   其他流动和非流动资产减少/(增加) | −2,172 | −1,806 | 442 | 65 | −529 | −411 | −275 | −1,054 |
|   其他流动和非流动负债增加 | −2,555 | 298 | −1,096 | 2,159 | −586 | 8,979 | −1,844 | 1,425 |
| **经营活动产生的净现金流量** | **15,396** | **17,414** | **18,710** | **19,569** | **18,767** | **21,056** | **22,201** | **23,416** |
| **投资活动产生的现金流量** | | | | | | | | |
| 增加财产、厂房和设备 | −2,934 | −3,595 | −3,714 | −3,463 | −3,226 | −3,279 | −3,670 | −3,498 |
| 处置资产所得款项 | 1,509 | 458 | 4,631 | 3,464 | 1,267 | 1,832 | 3,302 | 3,265 |
| *收购，扣除已收购现金* | −4,486 | −835 | −2,129 | −954 | −4,509 | −35,151 | −899 | −5,810 |
| 购买投资 | −13,434 | −18,923 | −34,913 | −40,828 | −33,950 | −6,153 | −5,626 | −3,920 |
| 出售投资 | 14,797 | 18,058 | 24,119 | 34,149 | 35,780 | 28,117 | 4,289 | 3,387 |
| 其他（主要是无形资产） | 38 | −266 | −299 | −103 | −123 | −234 | −464 | 44 |
| **投资活动使用的净现金** | **−4,510** | **−5,103** | **−12,305** | **−7,735** | **−4,761** | **−14,868** | **−3,176** | **−6,194** |
| **筹资活动产生的现金流量** | | | | | | | | |
| 向股东支付的股息 | −6,614 | −7,286 | −7,768 | −8,173 | −8,621 | −8,943 | −9,494 | −9,917 |
| 回购普通股 | −12,919 | −3,538 | −7,124 | −5,290 | −8,979 | −6,358 | −5,868 | −6,746 |
| 短期借款所得款项 | 3,268 | 1,411 | 1,863 | 2,416 | 111 | 869 | 80 | 39 |
| 偿还短期借款 | −6,175 | −1,397 | −1,267 | −1,044 | −2,017 | −1,330 | −2,479 | −100 |
| 长期借款所得款项 | 45 | 3,607 | 2,098 | 75 | 12,004 | 8,992 | 5 | 3 |
| 偿还长期借款 | −804 | −1,593 | −1,844 | −68 | −2,223 | −1,777 | −1,555 | −2,823 |
| 行使股票期权所得款项 | 2,720 | 2,649 | 1,543 | 1,005 | 1,189 | 1,062 | 949 | 954 |
| 其他 | −83 | 56 | − | −57 | −15 | −188 | −148 | 575 |
| **筹资活动使用的净现金** | **−20,562** | **−6,091** | **−12,499** | **−11,136** | **−8,551** | **−7,673** | **−18,510** | **−18,015** |
| 汇率变动对现金及现金等价物的影响 | 45 | −204 | 310 | 1,489 | −215 | 337 | −241 | −9 |
| 现金及现金等价物增加/(减少) | −9,631 | 6,016 | 6,404 | 791 | 5240 | −1,148 | 283 | −802 |
| 年初现金及现金等价物 | 24,542 | 14,911 | 20,927 | 14,523 | 13,732 | 18,972 | 17,824 | 18,107 |
| **年末现金及现金等价物** | **14,911** | **20,927** | **14,523** | **13,732** | **18,972** | **17,824** | **18,107** | **17,305** |
| 补充现金流量数据 | | | | | | | | |
| 年内支付的现金用于 | | | | | | | | |
| 利息 | 616 | 596 | 603 | 617 | 730 | 960 | 1,049 | 576 |
| 利息，扣除资本化金额 | 501 | 491 | 488 | 515 | 628 | 866 | 963 | 492 |
| 所得税 | 2,507 | 3,155 | 3,536 | 2,865 | 2,843 | 3,312 | 4,570 | 2,970 |
| 非现金投资和筹资活动补充明细表 | | | | | | | | |
| 为员工薪酬和股票期权计划发行的库存股，扣除现金收益 | 615 | 743 | 1,409 | 1,486 | 2,043 | 2,062 | 2,095 | 995 |
| 债务转换 | – | 22 | 17 | 16 | 35 | 16 | 6 | 1 |
| 收购 | | | | | | | | |
| 收购资产的公允价值 | 19,025 | 1,028 | 2,167 | 1,174 | 4,586 | 36,937 | 1,047 | 7,228 |
| 承担负债的公允价值 | −1,204 | −193 | −38 | −220 | −77 | −1,786 | −148 | −1,418 |
| 收购支付的净现金 | 4,486 | 835 | 2,129 | 954 | 4,509 | 35,151 | 899 | 5,810 |

现金流量表显示了现金的净增加或减少如何反映在流动资产和流动负债的构成变化中。它突出了短期财务政策的变化。需要注意的是，现金流量表的余额应等于资产负债表的第一项（即现金及现金等价物）。此外，众所周知，投资政策、财务政策、股息政策和生产政策是财务管理和决策过程中的四个重要政策。这四个政策的大部分信息都可以从现金流量表中获得。例如，与经营活动相关的现金流量提供了关于经营和生产政策的信息。与投资活动相关的现金流量提供了关于投资政策的信息。最后，与筹资活动相关的现金流量提供了关于股息和融资政策的信息。

现金流量表可用于帮助解决财务理论和会计理论之间的分歧。分析师查看一段时间内的现金流量表是有价值的，特别是用于检测可能导致未来技术性或法律性破产的趋势。总的来说，资产负债表、留存收益表、权益表和现金流量表共同呈现了公司历史和当前状况的相当清晰的图景。

### 17.2.5 四张财务报表之间的相互关系



需要注意的是，资产负债表、收益表、权益变动表和现金流量表是相互关联的。这些关系简要描述如下：

1.  (1)

    权益变动表中计算出的当期留存收益，应替换资产负债表上期的留存收益项目。因此，权益变动表被视为连接资产负债表和收益表的桥梁。

2.  (2)

    我们需要资产负债表、收益表和权益变动表的信息来编制现金流量表。

3.  (3)

    现金及现金等价物项目可以在现金流量表中找到。换言之，现金流量表描述了该期间现金及现金等价物的变动情况。众所周知，资产负债表的第一个项目就是现金及现金等价物。

### 17.2.6 年度与季度财务数据

年度和季度财务数据对财务分析师都很重要；哪一种更重要取决于分析的时间范围。根据历史数据中的模式变化，年度或季度数据可能被证明更有用。众所周知，理解使用季度数据与年度数据的含义对于正确的财务分析和规划至关重要。

季度数据包含三个组成部分：趋势周期、季节性和不规则或随机成分。它包含了关于季节性波动的重要信息，这些波动“反映了一种年内变动模式，这种模式每年以恒定或演变的方式重复出现”。季度数据的缺点是具有较大的不规则或随机成分，这会给分析引入噪声。

年度数据包含趋势周期成分和不规则成分，但不包含季节性成分。年度数据中的不规则成分远小于季度数据。虽然年度数据似乎对长期财务规划和分析更有用，但季节性数据揭示了财务分析和规划中短期序列背后重要的永久性模式。换言之，季度数据可用于中期财务规划，以改善财务管理。

使用季度或年度数据对回归预测的均方误差（由方差和偏差组成）具有一致的影响。从季度数据改为年度数据通常会减少方差，同时增加偏差。由于使用不同数据而导致的任何回归结果差异，都必须结合原始时间序列数据的历史波动模式进行分析。

## 17.3 静态比率分析

为了利用财务报表，分析师需要某种形式的分析度量。通常，使用比率将一项财务数据与另一项数据联系起来。比率将两项数据置于一个等效的基础上，从而提高了数据的有用性。例如，净利润作为一个绝对数字，对于比较不同规模的公司是没有意义的。然而，如果创建一个净利润率（`NI/Sales`），比较就变得更容易了。对一系列比率的分析将使我们清晰地了解公司的财务状况和业绩。

比率分析可以采取两种形式之一。首先，分析师可以将一家公司的比率与类似公司或特定时间点的行业平均水平进行比较。这是一种横截面分析技术，可能表明一家公司的相对财务状况和业绩。然而，必须注意在分析比率时，要考虑到公司生产函数和运营之间的固有差异。此外，分析师应避免在不同行业间使用“经验法则”，因为行业和单个公司的构成差异很大。此外，公司会计程序的不一致可能导致会计数据在公司之间显示出显著差异，从而阻碍比率的可比性。这种会计程序的差异也可能导致确定“目标比率”（稍后讨论）时出现问题。

比率比较的第二种方法涉及将公司当前的比率与其过去和预期的比率进行比较。这种时间序列分析形式将表明公司的财务状况是改善还是恶化。两种类型的比率分析都可以采取以下两种形式之一：静态确定及其分析，或动态调整及其分析。在本节中，我们仅讨论了财务比率的静态确定。动态调整及其分析可以在 Lee 和 Lee (2017) 中找到。

### 17.3.1 财务比率的静态确定

财务比率的静态确定涉及对一家公司多个期间的比率进行计算和分析，或分析一个行业内各公司之间的比率差异。分析师必须注意两个方向的极端值，因为比率之间存在相互关系。例如，非常高的流动性比率维持成本很高，会导致盈利能力比率低于其应有的水平。此外，比率必须结合其计算所依据的原始数据进行解释，特别是对于那些需要汇总账户以获得计算所需数据的比率。尽管这种分析必须极其谨慎地进行，但它可以为特定公司的分析得出重要结论。表 17.5 展示了强生公司的六种替代比率类型。这六种比率是短期偿债能力、长期偿债能力、资产管理、盈利能力比率、市场价值比率和政策比率。我们现在详细讨论这六种比率。

表 17.5 强生公司的替代财务比率 (2016–2019)

| 比率分类 | 公式 | JNJ |
| --- | --- | --- |
| | | 2019 | 2018 | 2017 | 2016 |
| **I. 短期偿债能力或流动性比率（倍数）** | | | | | |
| (1) 流动比率 | (流动资产)/(流动负债) | 1.26 | 1.47 | 1.41 | 2.47 |
| (2) 速动比率 | (现金 + 有价证券 + 应收账款)/(流动负债) | 0.94 | 1.08 | 1.04 | 2.04 |
| (3) 现金比率 | (现金 + 有价证券)/(流动负债) | 0.54 | 0.63 | 0.60 | 1.59 |
| (4) 净营运资本占总资产比率 | (净营运资本)/(总资产) | 0.06 | 0.10 | 0.08 | 0.27 |
| **II. 长期偿债能力或财务杠杆比率（倍数）** | | | | | |
| (5) 资产负债率 | (总负债)/(总资产) | 0.62 | 0.61 | 0.62 | 0.50 |
| (6) 产权比率 | (总负债)/(总权益) | 1.65 | 1.56 | 1.61 | 1.01 |
| (7) 权益乘数 | (总资产)/(总权益) | 2.65 | 2.56 | 2.61 | 2.01 |
| (8) 利息保障倍数 | (息税前利润)/(利息费用) | 54.49 | 17.91 | 18.92 | 28.28 |
| (9) 长期负债比率 | (长期负债)/(长期负债 + 总权益) | 0.31 | 0.32 | 0.34 | 0.24 |
| (10) 现金覆盖比率 | (息税前利润 + 折旧)/(利息费用) | 76.53 | 24.80 | 24.96 | 33.45 |
| **III. 资产管理或周转（活动）比率（倍数）** | | | | | |
| (11) 应收账款周转天数（平均收现期） | (应收账款) /(销售收入/365) | 64.41 | 63.08 | 64.41 | 59.40 |
| (12) 应收账款周转率 | (销售收入)/(应收账款) | 5.67 | 5.79 | 5.67 | 6.14 |
| (13) 存货周转天数 | (存货)/(销售成本/365) | 119.48 | 115.86 | 126.18 | 137.08 |
| (14) 存货周转率 | (销售成本) (存货) | 3.05 | 3.15 | 2.89 | 2.66 |
| (15) 固定资产周转率 | (销售收入)/(固定资产) | 4.65 | 4.78 | 4.50 | 4.52 |




| (16) 总资产周转率 | (销售收入)/(总资产) | 0.52 | 0.53 | 0.49 | 0.51 |
| (17) 净营运资本周转率 | (销售收入)/(净营运资本) | 8.81 | 5.51 | 6.09 | 1.86 |

### IV. 盈利能力比率（百分比）

| (18) 销售利润率 | (净利润)/(销售收入) | 18.42 | 18.75 | 1.70 | 23.01 |
| (19) 资产回报率 (ROA) | (净利润)/(总资产) | 9.59 | 10.00 | 0.83 | 11.71 |
| (20) 权益回报率 (ROE) | (净利润)/(总权益) | 25.42 | 25.60 | 2.16 | 23.49 |

### V. 市场价值比率（倍数）

| (21) 市盈率 | (每股市场价格)/(每股收益) | 30.08 | 25.96 | 289.33 | 18.70 |
| (22) 市净率 | (每股市场价格)/(每股账面价值) | 2.88 | 2.60 | 2.39 | 2.19 |
| (23) 盈利收益率 | (每股收益)/(每股市场价格) | 0.03 | 0.04 | 0.00 | 0.05 |
| (24) 股息收益率 | (每股股息)/(每股市场价格) | 0.02 | 0.02 | 0.02 | 0.03 |
| (25) 市盈率相对盈利增长比率 (PEG) | (市盈率)/(盈利增长率) | 343.85 | 267.28 | –2277.37 | 166.27 |
| (26) 企业价值-EBITDA 比率 | (企业价值)/(EBITDA) | 18.97 | 17.68 | 18.81 | 14.46 |
| (27) 股息支付率 | (股息支付)/(净利润) | 0.66 | 0.62 | 6.88 | 0.52 |

### VI. 政策比率（百分比）

| (5) 资产负债率 | (总负债)/(总资产) | 62.30 | 60.93 | 61.76 | 50.13 |
| (27) 股息支付率 | (股息支付)/(净利润) | 65.59 | 62.06 | 687.92 | 52.12 |
| (28) 可持续增长率 | [(1 − 支付率) * ROE]/[1 − (1 − 支付率) * ROE] | 9.59 | 10.76 | –11.27 | 12.67 |

## 短期偿债能力或流动性比率

流动性比率根据资产负债表信息计算；它们衡量公司财务状况的相对实力。粗略地解释，这些是表明公司偿还短期债务能力的保障比率。流动比率（表 17.5 中的比率 1）是最流行的流动性比率，因为它易于计算，并且具有直观的吸引力。它也是定义最宽泛的流动性比率，因为它没有考虑流动资产各组成部分之间相对流动性的差异。一个定义更具体的流动性比率是速动比率或酸性测试比率（比率 2），它排除了流动性最差的流动资产部分，即存货。换句话说，该比率的分子包括现金、有价证券（MS）和应收账款。现金比率（比率 3）是公司现金及现金等价物（有价证券，MS）总额与其流动负债的比率。它最常被用作衡量公司流动性的指标。强大的现金比率在债权人决定向申请方提供多少债务时非常有用（Investopedia.com）。

净营运资本与总资产比率（比率 4）是净营运资本（NWC）除以公司总资产。相对较低的值可能表明流动性水平相对较低。

## 长期偿债能力或财务杠杆比率

如果分析师希望衡量公司债务融资的程度，杠杆比率是合适的工具。这组比率反映了公司的财务风险状况。计算这些比率的两个数据来源是资产负债表和损益表。

资产负债表杠杆比率衡量资本结构中债务所占的比例。债务权益比率衡量与权益相匹配的债务比例；因此，该比率反映了资本结构的构成。另一方面，债务资产比率（比率 5）衡量公司当前使用的债务融资资产所占的比例。其他常用的杠杆比率包括权益乘数比率（7）和利息保障倍数（8）。

债务权益比（6）是总债务比率的一个变体。其总债务除以总权益。

长期债务比率（9）是长期债务除以长期债务与总权益之和。

现金覆盖比率（10）定义为息税折旧摊销前利润（EBITDA）除以利息费用。分子通常缩写为 EBITDA。

损益表杠杆比率衡量公司履行某种形式固定债务的能力。利息保障倍数，即息税前利润（EBIT）除以利息费用，衡量公司支付其未偿还债务利息费用的能力。一个定义更宽泛的此类比率是固定费用保障比率，它不仅包括利息费用，还包括公司根据合同有义务支付的所有其他费用（此比率未包含在表 17.5 中，因为没有足够的关于这些公司固定费用的信息来计算此比率）。

## 资产管理或周转（活动）比率

这组比率衡量公司利用其资产的效率。使用活动比率时，必须特别注意对任一方向极端结果的解释；非常高的值可能预示着长期可能存在的问题，而非常低的值可能表明当前存在销售低迷或未对过时资产计提损失的问题。高活动性在长期可能并非好事的原因是，公司可能无法适应更高水平的活动，从而可能错失市场机会。更好的分析和规划可以帮助公司解决这个问题。

应收账款周转天数或平均收现期比率（11）表明公司收回其赊销账款的效率。其他活动比率衡量公司在其当前资产水平下产生销售额的效率，恰当地称为周转比率。虽然可以计算许多周转比率，但有三个基本比率：存货周转率（14）、固定资产周转率（15）和总资产周转率（16）。这些比率中的每一个都衡量公司在管理其资产效率的不同方面。

应收账款周转率（12）计算为赊销额除以应收账款。通常，较高的应收账款周转率表明客户更频繁地支付账款。

通常，分析师寻求较高的应收账款周转率和较短的收现期，*但这种组合可能意味着公司的信贷政策过于严格，*只允许风险最低的客户赊购。尽管这种策略可以最大限度地减少信贷损失，但它可能会损害整体销售、利润和股东财富。

存货周转天数比率（13）估计产品在售出前平均在库存中停留多少天。

净营运资本周转率（17）衡量每美元净营运资本可以产生多少美元的销售额。例如，如果该比率为 3，则意味着每美元净营运资本可以产生 3 美元的销售额。

## 盈利能力比率

这组比率表明公司经营的盈利能力。这里需要注意的是，这些衡量标准是基于过去的业绩。盈利能力比率通常是最不稳定的，因为影响它们的许多变量超出了公司的控制范围。盈利能力比率有三组：衡量利润率的、衡量回报率的，以及衡量市场价值与账面或会计价值之间关系的。

利润率比率显示公司能够将销售美元转化为利润的百分比。可以计算许多此类比率以得出有见地的结果，即销售利润率（18）、资产回报率（19）和权益回报率（20）。




回报率通常以资产回报率或权益回报率的形式计算。资产回报率（19）衡量公司资产利用的盈利能力。权益回报率（20）表示所有者权益账面价值的回报率。市场价值分析包括（i）市场价值/账面价值比率和（ii）每股价格/每股收益（市盈率）比率，以及其他如表 17.5 所示的比率。

总体而言，所有四种不同类型的比率（如表 17.5 所示）具有源于公司本身和整个行业的不同特征。例如，收款期比率（即应收账款乘以 365 除以净销售额）显然是制药行业账单、付款和收款政策的函数。此外，这些公司的固定资产周转率也不同，这可能意味着不同公司的产能利用率不同。

## 市场价值比率

公司的盈利能力、风险、管理质量以及许多其他因素都反映在其股票和证券价格中。因此，市场价值比率表明市场对公司证券价值的评估。

市盈率（PE）比率（21）就是公司普通股的市场价格除以其年度每股收益。有时也称为盈利倍数，市盈率显示投资者愿意为公司每股收益的每一美元支付多少。每股收益来自利润表。因此，每股收益对影响利润表构建的许多因素很敏感，例如公认会计准则的选择以及管理层关于使用债务为资产融资的决策。虽然每股收益无法反映专利或资产的价值、公司的管理质量或其风险，但股票价格可以反映所有这些因素。将公司的市盈率与整个股票市场或其竞争对手的市盈率进行比较，可以表明市场对公司真实价值的看法。

市净率（22）衡量市场相对于资产负债表权益的估值。权益的账面价值就是资产负债表上资产和负债账面价值之间的差额。市净率是每股市场价格除以每股权益账面价值。较高的比率表明投资者对公司资产的市场价值、其无形资产及其管理层的能力更为乐观。

盈利收益率（23）定义为每股收益除以每股市场价格，用于衡量投资回报。股息收益率（24）定义为每股股息除以每股市场价格，用于确定该公司的股票是收入型股票还是增长型股票。增长型股票的股息收益率非常小，甚至为零。例如，公用事业行业的股票股息收益率非常高。

市盈率相对盈利增长比率（PEG）（25）定义为市盈率除以盈利增长率。市盈率相对盈利增长（PEG）比率用于在考虑公司盈利增长的同时确定股票的价值，被认为比市盈率提供了更全面的图景。虽然高市盈率可能使股票看起来值得买入，但将公司的增长率纳入计算以获得股票的 PEG 比率可能会得出不同的结论。PEG 比率越低，考虑到其盈利表现，股票可能越被低估。表明股票高估或低估的 PEG 比率因行业和公司类型而异，但一个广泛的经验法则是 PEG 比率低于一是理想的。此外，PEG 比率的准确性取决于所使用的输入数据。可持续增长率通常用于估计盈利增长率。在附录 17.2 中，我们介绍了两种可能的计算方法。然而，例如，如果预期未来增长率与历史增长率不同，使用历史增长率可能会提供不准确的 PEG 比率。为了区分使用未来增长和历史增长的计算方法，有时会使用“前瞻 PEG”和“滞后 PEG”这两个术语。

企业价值是对公司经营资产市场价值的估计，这意味着公司除现金外的所有资产。由于市场价值通常不可用，我们使用资产负债表的右侧，并将企业价值计算为

$$
\begin{aligned}
{\text{企业价值}} & = {\text{权益总市值}} \\
& \quad + {\text{负债总账面价值}} - {\text{现金}} \\
\end{aligned}
$$

请注意，股票市值和所有负债价值的总和等于资产负债表恒等式中公司资产的价值。权益总市值 = 每股市场价格乘以基本流通股数。

企业价值通常用于计算企业价值-EBITDA 比率（26）：

$$
{\text{EBITDA 比率}} = {\text{企业价值}}/{\text{EBITDA}}
$$

其中 EBITDA 定义为利息、税项、折旧和摊销前的收益。

该比率与市盈率相似，但它将所有经营资产的价值与这些资产产生的经营现金流的度量联系起来。

## 政策比率

政策比率包括资产负债率、股息支付率和可持续增长率。资产负债率已在表 17.5 的第 2 组中讨论过。股息支付率定义为（股息支付）/（净利润）。股息支付率是支付给股东的股息总额相对于公司净利润的比率。它是以股息形式支付给股东的收益百分比。未支付给股东的部分由公司保留用于偿还债务或再投资于核心业务。它有时简称为“支付率”。

可持续增长率定义为 `[(1 − 支付率) * 净资产收益率]/[1 − (1 − 支付率) * 净资产收益率]`。附录 2B 将更详细地讨论可持续增长率。

表 17.5 总结了强生公司在 2016 年、2017 年、2018 年和 2019 年的所有 28 个比率。附录 2A 展示了如何使用 Excel 根据 JNJ 财务报表中 2018 年和 2019 年的数据计算前 26 个比率。

## 比率目标的估计

此时必须解决的一个问题是确定比率目标的合适代理值。对于分析师来说，如果公司业务极其多元化，并且没有一两个主要产品线处于有行业平均数据的行业中，这可能是一个难以克服的问题。一个可能的解决方案是确定每个部门或主要产品线的相对行业份额，然后将这些百分比应用于相关的行业平均值。最后，为整个公司推导出一个目标比率，以便与其比率进行比较。在任何此类分析中都必须非常小心，因为代理值可能被极度高估或低估。分析师也可以使用标准行业分类（SIC）代码来正确定义多元化公司的行业。然后分析师可以使用 3 位或 4 位代码并计算他们自己的加权行业平均值。



通常，行业平均值被用作目标比率的代理指标。这可能导致另一个问题，即行业平均值的计算不当，即使行业和公司都已相当明确界定。这里的问题在于，为了得出一个行业平均值，需要采用适当的加权方案来合并各个公司的比率。个别比率可以根据等权重、资产权重或销售权重进行加权。分析师必须确定公司规模（以资产基础或市场份额衡量）在多大程度上影响公司比率的相对水平，以及行业内其他公司向该比率目标水平调整的趋势。一种可行的方法是计算在每种加权方案下多个比率的变异系数，并进行比较，以确定哪种方案始终具有最低的变异系数。这似乎是最合适的加权方案。当然，也可以为每个比率使用不同的加权方案，但如果要分析许多比率，这将非常繁琐。请注意，可以使用中位数而非平均值或均值，以避免因可能扭曲平均值计算的极端值而产生不必要的复杂性。动态财务比率分析是将个别公司比率与行业平均值随时间进行比较。一般来说，这种分析需要依赖回归分析。Lee 和 Lee (2017, 第 2 章) 已详细讨论了这种分析。

## 17.4 估算可持续增长率的两种可能方法

可持续增长率 (SGR) 可以通过 (i) 同时使用外部和内部资金来源，或 (ii) 仅使用内部资金来源来估算。

我们详细介绍这两种方法如下：

**方法 1：同时使用外部和内部资金来源的可持续增长率可定义为 (Lee 2017)**

$$ SGR = \frac{{\text{留存率\,*\,净资产收益率}}}{{1 - \left( {\text{留存率\,*\,净资产收益率}} \right)}} = \frac{{\left( {1 - {\text{股利支付率}}} \right)\,*\,{\text{净资产收益率}}}}{{1 - \left[ {\left( {1 - {\text{股利支付率}}} \right)\,*\,ROE} \right]}} $$

(17.1)

$$ {\text{股利支付率}} = {\text{股利}}/{\text{净利润}} $$

**方法 2：可持续增长率：仅考虑内部资金来源**

$$ \begin{aligned} {\text{净资产收益率}} & = {\text{净利润}}/{\text{股东权益总额}} \\ {\text{净资产收益率}} & = ({\text{净利润}}/{\text{资产总额}}) \times ({\text{资产总额}}/{\text{股东权益}}) \\ {\text{净资产收益率}} & = ({\text{净利润}}/{\text{销售额}}) \times ({\text{销售额}}/{\text{资产总额}}) \times ({\text{资产总额}}/{\text{股东权益}}) \\ {\text{可持续增长率}} & = ROE \times (1 - 股利\;支付\;率) \\ \end{aligned} $$

(17.2)

**示例**

根据 JNJ 2019 财年的财务报表数据，我们估算得出

$$ {\text{净资产收益率}}\, = \,{\text{净利润}}/{\text{股东权益总额}}\, = \,{15},{119}/{59},{471}\, = \,0.{2542} $$

$$ {\text{股利支付率}}\, = \,{\text{股利}}/{\text{净利润}}\, = \,{9},{917}/{15},{119}\, = \,0.{6559} $$

$$ {\text{根据}}\;{\text{方法}}\;{1},\;{\text{可持续增长率}}\, = \,\left( {{1} {-} 0.{6559}} \right)\,*\,0.{2542}/{1} {-} \left[ {\left( {{1} {-} 0.{6559}} \right)\,*\,0.{2542}} \right]\, = \,0.0{959} $$

$$ {\text{根据}}\;{\text{方法}}\;{2},\;{\text{可持续增长率}}\, = \,0.{2542}\,*\,\left( {{1} {-} 0.{6559}} \right)\, = \,0.0{875}. $$

**方法 1 和方法 2 之间的差异**

从技术上讲，由于

$$ROE \times \left( {1 - D} \right)$$

是

$$\frac{{ROE \times \left( {1 - D} \right)}}{{1 - ROE \times \left( {1 - D} \right)}}$$

的分子，并且

$$1 > \left[ {1 - ROE \times \left( {1 - D} \right)} \right] \ge 0,$$

很容易证明

$$\frac{{ROE \times \left( {1 - D} \right)}}{{1 - ROE \times \left( {1 - D} \right)}} \ge { }ROE \times \left( {1 - D} \right).$$

此外，我们可以将

$$\frac{{ROE \times \left( {1 - D} \right)}}{{1 - ROE \times \left( {1 - D} \right)}}\;{\text{转换为}}\;\frac{{\text{留存收益}}}{{{\text{股东权益}} - {\text{留存收益}}}}$$

并将

$$ROE \times \left( {1 - D} \right){\text{ 转换为}}\frac{{\text{留存收益}}}{{{\text{股东权益}}}}.$$

显而易见

$$\frac{{\text{留存收益}}}{{{\text{股东权益}} - {\text{留存收益}}}} \ge \frac{{\text{留存收益}}}{{{\text{股东权益}}}}$$

因为

$${\text{股东权益}} - {\text{留存收益}} \le {\text{股东权益}}.$$

如果我们使用本年末的股东权益价值，那么

$$\left( {{\text{股东权益}} - {\text{留存收益}}} \right)$$

可以解释为在无外部融资条件下本年初的股东权益价值。

因此，方法 1 得出的可持续增长率通常大于方法 2 得出的结果。数值结果 0.0959 > 0.0875 证实了这一点。在附录 17.2 中，我们使用 Excel 展示了如何用两种方法计算可持续增长率。

## 17.5 财务杠杆系数、经营杠杆系数和总杠杆系数

众所周知，财务杠杆可以为公司股东带来更高的预期收益。利用借入资金产生更高收益被称为*财务杠杆*。但这并不是提高公司收益的唯一杠杆形式。另一种形式是*经营杠杆*，它与公司固定经营成本的比例有关。在本节中，我们将讨论财务杠杆系数 (DFL)、经营杠杆系数 (DOL) 和总杠杆系数 (DCL)。

### 17.5.1 财务杠杆系数

假设一家有杠杆的公司通过将其营业收入提高 1% 来改善其上一年的业绩。这对每股收益有何影响？如果你回答“增加 1%”，那么你就忽略了杠杆的影响。为了说明这一点，请考虑表 17.6 中的公司。在本年度，正如我们之前所看到的，该公司每股收益为 2.49 美元。



该公司的经营业绩在明年有所改善，息税前利润增长了 1%，从 2.7 亿美元增至 2.727 亿美元。其他相关因素保持不变。利息支付为 1.04 亿美元，公司税率为 40%，因此税后利润的 60%可用于向股东分配。因此，股东可获得的收益 = 0.60(272.7 − 104) = 1.0122 亿美元。因此，假设流通股为 4000 万股，明年的每股收益将是

$$ EPS = \frac{\$ 101.22}{{40}} = \$ 2.5305 $$

因此，每股收益的增长百分比为

$$ \% change\,in\,EPS = \frac{2.5305 - 2.49}{{2.49}} \times 100 = 1.6265\% $$

我们看到，息税前利润增长 1%会导致每股收益增长更大的百分比。原因是，增长的收益无需支付给债权人。所有这些增长都归股权持有人所有，因此他们获得了不成比例的收益。这个论点是对称的。如果息税前利润下降 1%，那么每股收益将下降 1.6265%。

经营收入的一定百分比增长能带来每股收益更大百分比增长的程度，提供了衡量杠杆对股东收益影响的指标。这被称为*财务杠杆系数*（DFL），其定义为

$$ DFL = \frac{\% change\;in\;EPS}{{\% change\;in\;EBIT}} $$

我们现在来推导财务杠杆系数的表达式。假设一家公司的息税前利润为 EBIT，债务为*B*，利率为*i*。如果公司税率为$\tau_{c}$，那么

$$ earnings\;available\;to\;stockholders = \left( {1 - \tau_{c} } \right)\left( {EBIT - iB} \right) $$

(17.3)

如果公司将经营收入增加 1%至 1.01 EBIT，其他条件不变，我们有

$$ earnings\;available\;to\;stockholders = \left( {1 - \tau_{c} } \right)\left( {1.01 \times EBIT - iB} \right) $$

(17.4)

比较公式 (17.3) 和 (17.4)，股东可获得收益的增加额为

$$ \left( {1 - \tau_{c} } \right)\left( {1.01EBIT - iB} \right) - \left( {1 - \tau_{c} } \right)\left( {EBIT - iB} \right) = .01\left( {1 - \tau_{c} } \right)EBIT $$

由此可得，股东收益的百分比变化，即每股收益的百分比变化为

$$ \% change\,in\,EPS = \frac{{\left( {.01} \right)\left( {1 - \tau_{c} } \right)EBIT}}{{\left( {1 - \tau_{c} } \right)\left( {EBIT - iB} \right)}} \times 100 = \frac{{\left( {.01} \right)EBIT}}{EBIT - iB} \times 100 $$

由于息税前利润增长了 1%，根据我们的定义，财务杠杆系数为

$$ DFL = \frac{{\left( {.01} \right)EBIT}}{{\left( {EBIT - iB} \right).01)}} = \frac{EBIT}{{EBIT - iB}} = 1.6265 $$

(17.5)

因此，财务杠杆系数可以表示为净经营收入与支付债务利息后剩余收入的比率。这在图 17.1 中得到了说明，该图绘制了在给定净经营收入水平下，财务杠杆系数与利息支付的关系。如果没有利息支付，即公司无杠杆，则 DFL 为 1。也就是说，息税前利润每增长 1%，每股收益就增长 1%。随着利息支付的增加，财务杠杆系数也随之增加，直到利息支付等于净经营收入时，DFL 趋于无穷大。这并不奇怪，因为在这种情况下，将没有可供股东分配的收益。因此，净经营收入的任何增长，按比例来看，都会带来无限大的改善。DFL 与利息支付之间的关系如图 17.1 所示。

![财务杠杆系数与利息支付之间的关系](img/505482_2_En_17_Fig1_HTML.png)

图 17.1

财务杠杆系数与利息支付之间的关系

### 17.5.2 经营杠杆与综合效应

净收益是总销售额与总经营成本之间的差额。我们现在详细研究经营成本，将其分为两个组成部分：固定成本和可变成本。*固定成本*是无论生产水平如何，公司都必须承担的成本。此类成本包括租金和设备折旧。*可变成本*是随生产增加而增加的成本，如工资。公司总经营成本结构中固定成本和可变成本的组合提供了经营杠杆。让我们考虑一家生产单一产品的公司，并满足以下条件：

*   公司发生固定成本*F*，无论产出水平如何都必须支付。

*   每单位产出额外产生成本*V*。

*   每单位产出可以按价格*P*出售。

*   总共产出并销售了*Q*单位产品。

XYZ 公司为汽车行业生产零部件。该公司的信息可在表 17.6 中找到。其当前的净经营收入来自销售 1000 万单位产品，单价为 150 美元。经营成本包括 3.1 亿美元的固定成本和每单位 92 美元的可变成本。

假设该公司明年将其销售量增加 1%至 1010 万单位，其他因素不变。你是否猜测息税前利润也会增加 1%？事实上，净经营收入的增长将超过 1%。原因是，虽然销售额和可变经营成本按比例增加，但固定经营成本保持不变。因此，这些成本构成了经营杠杆的来源。固定成本在总成本中所占的比例越大，这种杠杆效应就越大。

经营收入的一定百分比增长能带来息税前利润更大百分比增长的程度，被用来衡量经营杠杆系数。

经营杠杆系数（DOL）由下式给出

$$ DOL = \frac{\% change\;in\;EBIT}{{\% change\;in\;sales\;volume}} $$

现在让我们来求经营杠杆系数的度量。如果以价格*P*销售*Q*单位产品，那么

$$ value\,of\,sales = QP $$

总经营成本包括固定成本*F*和总可变成本*QV*，因此

$$ total\,operating\,costs = fixed\,costs + variable\,costs = F + QV $$

因此，我们可以写出

$$ \begin{aligned} & earnings\,before\,interest\,and\,taxes \\ & = value\,of\,sales - total\,operating\,costs \\ \end{aligned} $$

所以

$$ EBIT = QP - \left( {F + QV} \right) = Q\left( {P - V} \right) - F $$

(17.6)

表 17.6

J&J 公司及其子公司的合并资产负债表

| XYZ 公司信息 |

| --- |

| 资产价值 = 24 亿美元 |

| 债务价值 = 13 亿美元 |

| 债务利息支付 = 1.04 亿美元 |

| 公司税率 = 40% |

| 流通股 = 4000 万股 |




| 息税前利润 = 2.7 亿美元 |

| 销售额 |   | 15 亿美元 |

| --- | --- | --- |

| 固定运营成本 | 3.1 亿美元 |   |

| 可变运营成本 | 9.2 亿美元 |   |

| 总运营成本 |   | 12.3 亿美元 |

| 息税前利润 |   | 2.7 亿美元 |

| 销量：1000 万单位 |   |   |

| 单价：150 美元 |   |   |

假设销量从 `Q` 增加 1%至 `1.01*Q`。在这种情况下，我们有

$$ EBIT = 1.01\left( {Q\left( {P - V} \right) - F} \right) $$

因此，与 (11.14) 相比，息税前利润的增加量为 `.01Q(P − V)`。由此可得

$$ 息税前利润的百分比变化 = \frac{{.01Q\left( {P - V} \right)}}{{Q\left( {P - V} \right) - F}} \times 100 = \frac{{Q\left( {P - V} \right)}}{{Q\left( {P - V} \right) - F}} $$

由于销量增加了 1%，根据我们对经营杠杆系数的定义，可得

$$ DOL = \frac{{Q\left( {P - V} \right)}}{{Q\left( {P - V} \right) - F}} $$

(17.7)

因此，

$$ DOL = \frac{{销售额 - 可变成本}}{{销售额 - 可变成本 - 固定成本}} $$

让我们计算表 17.6 中公司的经营杠杆系数：

$$ DOL = \frac{1,500 - 920}{{1,500 - 920 - 310}} = 2.1481 $$

对于这家公司，销量每增加 1%，息税前利润将增加 2.1481%。

经营杠杆的来源如图 17.2 所示，该图绘制了经营杠杆系数与总固定成本占比的关系。如果没有固定成本，那么，从公式 17.7 可以清楚地看出，经营杠杆系数为 1。换句话说，没有经营杠杆，销量增加 1%将导致息税前利润增加 1%。随着固定成本比例的增加，经营杠杆系数也随之增加。

![](img/505482_2_En_17_Fig2_HTML.png)

图 17.2

经营杠杆系数与固定成本比例之间的关系

经营杠杆和财务杠杆可能共同作用，使得公司业绩的变化（以销量衡量）对每股收益的影响被放大。我们可以将这种综合杠杆效应视为通过两个阶段产生：

1.  在公司总成本结构中存在固定成本的情况下，通过经营杠杆的作用，销量的增加（减少）会导致息税前利润产生更大百分比的增加（减少）。

2.  在必须向债权人支付利息的情况下，息税前利润的增加（减少）会导致每股收益产生更大百分比的增加（减少）。

综合杠杆效应衡量的是销量给定百分比的增长导致每股收益更大百分比增长的程度。

*综合杠杆效应* (`CLE`) 由下式给出

$$ CLE = \frac{{每股收益的百分比变化}}{{销量的百分比变化}} $$

我们可以将综合杠杆效应表示为

$$ \begin{aligned} CLE & = \frac{{每股收益的百分比变化}}{{息税前利润的百分比变化}} \times \frac{{息税前利润的百分比变化}}{{销量的百分比变化}} \\ & = DFL \times DOL \\ \end{aligned} $$

(17.8)

因此，我们看到综合杠杆是财务杠杆系数和经营杠杆系数的乘积。对于表 17.6 中的公司，根据我们之前的计算，我们发现

$$ CLE = \left( {1.625} \right)\left( {2.1481} \right) = 3.49 $$

对于这家公司，销量每增加 1%，每股收益将增加 3.49%。因此，经营杠杆和财务杠杆的综合效应为股东放大了经营业绩的波动，即销量的百分比变化几乎以三倍半的规模反映在每股收益的百分比变化中。

我们通过给出一个允许直接评估综合杠杆效应的代数表达式来结束本讨论。将息税前利润写为

$$ EBIT = Q\left( {P - V} \right) - F $$

并使用公式 17.5，财务杠杆系数为

$$ DFL = \frac{{Q\left( {P - V} \right) - F}}{{Q\left( {P - V} \right) - F - iB}} $$

因此，使用公式 17.8，我们可以求得综合杠杆效应：

$$ \begin{aligned} CLE & = DFL \times DOL \\ & = \frac{{Q\left( {P - V} \right) - F}}{{Q\left( {P - V} \right) - F - iB}} \times \frac{{Q\left( {P - V} \right)}}{{Q\left( {P - V} \right) - F}} \\ & = \frac{{Q\left( {P - V} \right)}}{{Q\left( {P - V} \right) - F - iB}} \\ \end{aligned} $$

因此，综合杠杆可以按如下方式求得：

$$ CLE = \frac{{Q\left( {P - V} \right)}}{{Q\left( {P - V} \right) - F - iB}} $$

(17.9)

正是公式 17.9 分母中的最后两项共同作用产生了杠杆。如果没有固定运营成本和债务利息支付，那么就不会有杠杆。在其他条件不变的情况下，这两项中任何一项增加一美元，产生的杠杆效应与另一项增加一美元相同。此外，我们看到，如果利息支付的增加与固定运营成本的等额减少相匹配，那么杠杆将保持不变。

我们现在验证表 17.6 中公司的公式 17.9。对于这家公司，销售额 = 15 亿美元；可变运营成本 = 9.2 亿美元；固定运营成本 = 3.1 亿美元；债务利息支付 = 1.04 亿美元（所有数字均以百万美元计）。因此，

$$ CLE = \frac{1,500 - 920}{{1,500 - 920 - 310 - 104}} = \frac{580}{{166}} = 3.49 $$

这证实了我们之前的发现。

在附录 17.3 中，我们使用强生公司的数据计算了本节定义的 `DOL`、`DFL` 和 `CLE`。

## 经营风险与财务风险的权衡




杠杆是一把双刃剑。如果股东知道一家公司能够改善其经营业绩，他们会倾向于高杠杆。正如我们刚刚看到的，通过经营杠杆和财务杠杆的共同作用，相对较小的销售增长率就能带来每股收益更大幅度的增长。然而，公司运营的经济环境过于复杂且难以预测，无法让判断如此确定。销售额可能达不到预期，甚至可能低于之前的水平。在这种情况下，杠杆会对股东产生不利影响，销售额的小幅下降会导致杠杆化公司的每股收益出现更大幅度的下跌。因此，在考虑杠杆的同时，也有必要考虑不确定性或风险。

正如存在两种类型的杠杆，我们也必须审视两种类型的风险。正如本书前面所讨论的，经营风险描述了对息税前未来收益的不确定性。这种不确定性可能源于多种原因。首先，不可能完全精确地预测销售需求，因此对未来销售量会存在一些不确定性。一个相关的问题涉及公司能够销售其产品的价格。在企业间竞争激烈的市场中，竞争对手可能会通过降价、提供临时折扣、提供宽松的贷款条款以及其他对潜在客户的激励措施来应对需求疲软。为了成功竞争，我们的公司可能不得不采取与竞争对手相同的举措，这会侵蚀利润。另一个不确定性的来源是生产成本无法被准确预测。制造商使用的原材料价格会随时间剧烈波动。

这些关于经营状况的不确定性来源必须在经营杠杆的背景下加以考虑。我们已经看到，如果经营环境对公司有利，经营杠杆程度越高，预期的净营业收入就越高。另一方面，在其他条件相同的情况下，经营杠杆程度越高，对息税前收益的不确定性就越大。典型情况如图 17.3 所示，该图显示了代表两家公司可能息税前收益的概率分布。这两家公司除了其中一家具有更高的经营杠杆程度外，其他方面完全相同。从该图中可以得出以下几点：

![Fig. 17.3](img/505482_2_En_17_Fig3_HTML.png)

**图 17.3** 具有低和高经营杠杆程度的公司的息税前收益概率密度函数

1.  经营杠杆程度较高的公司的息税前收益分布的均值大于另一家公司。这反映了经营杠杆可能带来的预期息税前收益的增加。
2.  经营杠杆程度较高的公司的息税前收益分布的方差大于经营杠杆较低的公司；也就是说，前者的分布比后者的分布更广泛地分散在其均值周围。这反映了与高经营杠杆程度相关的经营风险的增加。

接下来，我们考虑财务风险。在本章的第一节中，我们看到公司资本结构中高比例的债务可能导致更高的预期每股收益，但也会导致对此类收益更大的不确定性。这种不确定性被称为财务风险。图 17.4 显示了两家公司每股收益的概率分布。这两家公司的息税前收益概率分布相同，但其中一家公司的财务杠杆程度高于另一家。从该图中，我们看到以下几点：

![Fig. 17.4](img/505482_2_En_17_Fig4_HTML.png)

**图 17.4** 具有低和高财务杠杆程度的公司的每股收益概率密度函数

1.  财务杠杆程度较高的公司的每股收益分布的均值超过另一家公司的均值。这反映了财务杠杆可能带来的更高预期每股收益的潜力。
2.  财务杠杆程度较高的公司的每股收益分布的方差更高。这反映了财务杠杆导致的财务风险的增加。

因此，公司股东面临的总体风险是经营风险和财务风险的组合。我们可以考虑在这两种风险之间进行权衡的可能性。假设一家公司在有风险的商业环境中运营。也许它在波动的市场中交易，并且是资本密集型的，因此其成本中有很大一部分是固定的。如果该公司还有大量债务，从而具有相当大的财务风险，这种风险性将会加剧。另一方面，较低的财务杠杆程度，从而较低的财务风险，可以缓解高经营风险对股东权益整体风险性的影响。经营风险较低的公司的管理层可能会对承担额外债务从而增加财务风险感到更有信心。

## 17.6 总结

本章回顾了经济、金融、市场和会计信息，为理解和应用健全的财务管理提供了一些环境背景。还涵盖了财务比率、本量利分析、盈亏平衡分析和杠杆程度分析。财务比率是管理者和投资者评估公司市场价值以及理解公司市场价值波动原因的重要工具。应调查影响整个行业和特定公司的因素。理解共同因素的最佳方法是研究与波动相关的经济信息或查看领先指标。会计信息、市场信息和经济信息是财务决策过程中使用的三个基本数据来源。除了分析某一时间点和随时间变化的各种类型信息外，财务分析师还对信息随时间的变化方式感兴趣。这一研究领域被称为*动态分析，详细讨论可参见 Lee 和* Lee (2017)*。*

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2023J. Lee et al.Essentials of Excel VBA, Python, and R[`doi.org/10.1007/978-3-031-14283-3_18`](https://doi.org/10.1007/978-3-031-14283-3_18)

# 18. 货币时间价值的确定及其应用



John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) 美国新泽西州莫里斯普莱恩斯，PBBEF 研究中心
(2) 中国台湾新竹，国立清华大学
(3) 中国台湾台北市，德明财经科技大学财务金融学院
(4) 美国新泽西州北不伦瑞克，罗格斯大学商学院

John Lee（通讯作者）
Email: johnleeexcelvba@gmail.com

Jow-Ran Chang
Email: jrchang@mx.nthu.edu.tw

Lie-Jane Kao
Email: ljkao@gs.takming.edu.tw

Cheng-Few Lee
Email: cflee@business.rutgers.edu

## 18.1 引言

现值、折现和复利的概念在大多数类型的财务分析中被频繁使用。本章讨论货币时间价值的概念以及使用各种形式现值模型的机制。这些思想为贯穿全书的内容奠定了基础。

本章的前两节介绍了现值模型的基本概念。第 18.2 节讨论现值的基本概念，第 18.3 节讨论净现值规则的基础。第 18.4 节涵盖复利和折现过程。第 18.5 节涵盖现值表和终值表的使用，第 18.6 节讨论现值是财务管理决策的基本工具，第 18.7 节讨论净现值和内部收益率。最后，第 18.8 节提供了本章摘要。附录 18A 给出了关于通货膨胀与公司价值的三个假设，附录 18B 讨论了账面价值、重置成本和托宾的 q，附录 18C 讨论了连续复利，附录 18D 讨论了使用 Excel 计算货币时间价值的应用，附录 18E 提供了四张货币时间价值表。

## 18.2 现值的基本概念

假设我们提出给你 1000 美元，你可以选择今天拿到，或者一年后拿到；你会选择哪一个？你肯定会选择前者！即使你处于一种没有迫切未满足需求的幸福状态，你也可以今天投资 1000 美元，并在一年后无风险地获得超过 1000 美元的金额。例如，你可以购买一年后到期的政府证券。假设此类证券的年利率为 8%，那么今天的 1000 美元在一年后将价值 1080 美元。

这个简单的例子说明了一个推动本章分析的重要事实。简而言之，今天的一美元比未来某个时间的一美元更值钱。这有两个基本原因：（1）人性如此，即时满足比未来某个时间的满足具有更高的价值；（2）通货膨胀会侵蚀个人美元的购买力，持有现金的时间越长，侵蚀越严重。因此，我们说货币具有*时间价值*。时间价值反映在人们为在不同时间点使用货币的权利而赚取或支付的利率上。即使没有通货膨胀，只要货币有支付正利率的替代用途，它就具有时间价值。当作者与出版商签订合同时，合同的一个重要部分涉及向作者支付预付版税。当书籍出版且版税到期时，预付款的金额会从版税中扣除。然而，由于偏好尽早拿到钱而不是晚拿，在其他条件相同的情况下，作者会争取尽可能大的预付款。当然，出版商则相反，他们希望尽可能降低预付给作者的款项。

我们更愿意今天拿到 1000 美元而不是未来拿到，是因为利率为正。为什么贷款要支付利息？即使没有通货膨胀，也有两个相关的理论依据。它们是*流动性偏好*理论和*时间偏好*理论。流动性偏好理论认为，理性的人更喜欢流动性高的资产而不是流动性低的资产。由于现金是所有资产中流动性最强的，我们可以将利息支付视为对贷款人牺牲部分流动性的补偿。时间偏好理论认为，人们偏好当前消费而不是未来相同实际水平的消费，只有期望通过利息支付实现更高的未来消费水平时，才会牺牲当前消费。贷款人将利息视为诱导消费者在一定时期内放弃使用其资金的支付。借款人则将利息视为一种支付或租金，以换取能够立即使用现金的特权，否则他们需要随时间慢慢储蓄才能拥有这些现金。

我们通过指出如果无风险年利率为 8%，那么今天的 1000 美元在一年后将价值 1080 美元，来回答本节开头提出的问题。计算如下：

$$ \left( {1 + .08} \right)1{,}000 = \$ 1{,}080 $$

我们可以反过来确定一年后收到的 1000 美元在今天的价值；即这笔未来收入的现值。为此，我们需要确定今天必须以 8%的年利率投资多少钱，才能在一年后获得 1000 美元。计算如下：

$$ \frac{{1{,}000}}{1.08} = \$ 925.93 $$

因此，精确到分，在利率为 8%的情况下，一年后的 1000 美元的现值是 925.93 美元。

现值的概念在公司金融中至关重要。投资者现在投入资源，期望获得未来的收益流。为了正确评估投资回报，有必要考虑回报是在未来获得的。这些未来的货币金额必须以现值表示，以便在与成本或当前市场价值比较时评估投资的价值。此外，不同时点收到的现金流量如果不采用现值（PV）法，是无法直接比较的。

## 18.3 净现值规则的基础



我们从一个简单的例子开始研究确定现值的程序。假设个人或公司有机会今天投资`C[0]`美元于一个项目，该项目将在一年后产生`C[1]`美元的回报。进一步假设无风险年利率（以百分比表示）为`r`。为了评估这项投资，我们需要知道未来`C[1]`美元回报的现值。通常，今天以利率`r`投资的每一美元，一年后我们将获得的金额为

$$
future\,value\,per\,dollar = \left( {1 + r} \right)
$$

术语`(1 + r)`在金融中是一个足够重要的变量，值得拥有自己的名称。它被称为*财富相对值*，是所有现值公式的一部分。回到我们的讨论，一年后收到的一美元的现值为

$$
present\, value \,per\, dollar = \frac{1}{1 + r}
$$

因此，未来将收到的`C[1]`美元的现值为

$$
PV = \frac{{C_{1} }}{1 + r}
$$

在评估我们提议的投资时，必须将回报的现值与投资金额进行比较。这两个数量之间的差额称为投资的*净现值*。为了方便符号表示，我们将写为

$$
C_{0} = - cost
$$

这样，`C[0]`（为负数）代表今天的“成本”。那么，净现值就是今天的“成本”与未来回报现值之和；即

$$
NPV = C_{0} + \frac{{C_{1} }}{1 + r}
$$

只要这个值为正，这项投资就值得进行。

再举一个例子，假设你今天有机会投资 1,000 美元，一年后可确保获得 1,100 美元的回报，无风险利率为 8%。那么，用我们的符号表示，`C[0] = −1,000`；`C[1] = 1,100`；`r = .08`。1,000 美元回报的现值为

$$
\frac{{C_{1} }}{1 + r} = \frac{{1{,}100}}{1.08} = \$ 1{,}018.52
$$

这里我们再次四舍五入到最近的分。因此，需要以 8%的利率投资 1,018.52 美元才能在一年后获得 1,000 美元。因此，我们投资机会的净现值为

$$
\begin{aligned}
NPV & = C_{0} + \frac{{C_{1} }}{1 + r} \\
& = - 1{,}000 + 1{,}018.52 = \$ 18.52
\end{aligned}
$$

那么，向你提供这个投资机会就相当于你的当前财富增加了 18.52 美元。

这个例子相当受限，因为它假设所有投资回报都恰好在一年内实现。在下一节中，我们将看到如何将这种情况推广，以允许回报在一段时间内分散的可能性。

## 18.4 复利与贴现过程

在本节中，我们将现值分析扩展到考虑一系列现金流的估值。我们考虑两种情况。第一种情况是在未来某个指定时间收到一笔付款；第二种情况是收到一系列年度付款。对于每种情况，我们都将考虑未来值和现值。

### 18.4.1 单笔付款情况——未来值

假设今天投资 1 美元，期限为`t`年，无风险年利率为`r[t]`，利息按年复利计算。在`t`年末将收回多少钱？我们通过按年步骤来找到答案。在第一年末，增加利息金额`r[1]`，总额为$(1 + r[1])。由于利息是复利的，第二年的利息是基于这个总额计算的，因此在第二年末支付的利息为$`r2`。因此，第二年末的总金额为

$$
\begin{aligned}
future \,value\, per \,dollar\, after\, 2 \,years & = \left( {1 + r_{1} } \right) + r_{2} \left( {1 + r_{1} } \right) \\
& = 1 + r_{1} + r_{2} + r_{1} r_{2}
\end{aligned}
$$

换句话说，两年后的未来值包含四个数量：你开始时的价值 1 美元；第一年本金产生的利息`r[1]`；第二年本金产生的利息`r[1]r[2]`。如果利率是恒定的——即`r[1] = r[2] = r[t]`——那么复利项`r[1]r[2]`可以写成`r[t]²`。这假设利率的期限结构是平坦的。继续这种方式，第三年末支付的利息为$`r3²`，因此

$$
\begin{aligned}
future \,values\, per\, dollar\, after \,3 \,years & = \left( {1 + r_{t} } \right)^{2} + r_{3} \left( {1 + r_{t} } \right)^{2} \\
& = 1 + r_{1} + r_{2} + r_{3} + r_{1} r_{2} + r_{1} r_{3} + r_{2} r_{3} + r_{1} r_{2} r_{3} \\
& = \left( {1 + r_{t} } \right)^{3} \\
\end{aligned}
$$

换句话说，三年后的未来值包含八项：你开始时的本金；三项每年的本金利息`r[1], r[2], r[3]`；三项利息的利息`r[1]r[2], r[1]r[3], r[2]r[3]`；以及一项第三年对第一年和第二年复利的利息`r[1]r[2]r[3]`。同样，如果`r[1] = r[2] = r[3] = r[t]`，这都可以简化为`(1 + r[t])³`。有趣的是，随着`t`增加，`r[t]`项线性增加，而复利项则呈几何级数增长。也就是说，每年只有一笔年度利息支付，但对于复利项，当`t = 4`时有 16 个复利项，当`t = 5`时有 32 个复利项。这种利息的复利对任何投资者来说都是一个重要概念。价值的大幅增长不是由年度利息引起的，而是由利息的再投资引起的。一般的推理思路应该很清楚。在`t`年后（其中`t`是任何正整数），我们有

$$
future\, value\, per\, dollar = \left( {1 + r_{t} } \right)^{t}
$$

(18.1)

为了说明，假设 1,000 美元以 8%的年利率投资，利息按年复利计算，期限为五年。在该期限结束时，收到的总金额（以美元计）将为

$$
1{,}000\left( {1 + .08} \right)^{5} = 1{,}000\left( {1.08} \right)^{5} = 1{,}469.33
$$

总利息 469.33 美元包括 400 美元的年度利息（每年 80 美元 × 5 年）和 69.33 美元的复利。如果`t = 64`年，未来值为 137,759.11 美元，其中包括 5,120 美元的年度利息（每年 80 美元 × 64）和 131,639.11 美元的复利。

### 18.4.2 连续复利



将公式 (4.1) 应用于利息复利周期短于一年的情况并无困难。只需在上述讨论中将 *年* 这个词替换为 *复利周期*（即时间间隔）即可。例如，假设利息每半年复利一次，年利率为 8%。这意味着每半年结束时，余额将增加 4%。再假设投资 1,000 美元，期限为五年。由于这相当于十个半年期，因此将收到的总金额（以美元计）为

$$ 1{,}000\left( {1 + .04} \right)^{10} = 1{,}000\left( {1.04} \right)^{10} = 1{,}480.24 $$

额外的 10.91 美元（$480.24–$469.33）源于复利效应在发生十次时比发生五次时更大。

极端情况是利息连续复利。（这在附录 3C 中有更详细的讨论。）如果利息以年利率 *r*[*t*] 连续复利，则 *t* 年后每美元将收到的总金额为

$$ future\, value \,per\, dollar = e^{{tr_{t} }} $$

(18.2) 其中 *e* = 2.71828 … 是一个常数。如果以 8% 的年利率投资 1,000 美元五年，利息连续复利，则期末回报为

$$ 1{,}000 e^{{5\left( {.08} \right)}} = 1{,}000 e^{.4} = \$ 1{,}491.80 $$

许多投资机会提供每日复利。我们提出的连续复利公式为每日复利提供了一个很好的近似。

### 18.4.3 单笔支付情形——现值

由于许多投资在未来不同年份产生回报，因此评估未来支付的现值非常重要。假设一笔款项将在 *t* 年后收到，且 *t* 年期的无风险年利率为 *r*[*t*]。在公式 (18.1) 中，我们看到 *t* 年后的未来价值为

$$ \left( {1 + r_{t} } \right)^{t} $$

每美元。反之，可得在 *t* 年末收到的一美元的现值为

$$ present \,value\, per \,dollar = \frac{1}{{\left( {1 + r_{t} } \right)^{t} }} $$

(18.3) 例如，假设四年后将收到 1,000 美元。在 8% 的年利率下，这笔未来收款的现值为

$$ 1{,}000 \times \frac{1}{{\left( {1 + .08} \right)^{4} }} = \frac{{1{,}000}}{{\left( {1.08} \right)^{4} }} = \$ 735.03 $$

更一般地，我们可以考虑一系列年度收款，这些收款可能为正或负。假设我们现在（以美元计）收到 C[0]，一年后收到 C[1]，两年后收到 C[2]，依此类推，最后在第 *N* 年收到 C[N]。同样，令 *r*[*t*] 表示 *t* 年期的年利率。为了找到这一系列收款的净现值，我们只需将各个现值相加，得到

$$ NPV = C_{0} + \frac{{C_{1} }}{{\left( {1 + r_{1} } \right)^{1} }} + \frac{{C_{2} }}{{\left( {1 + r_{2} } \right)^{2} }} + \ldots + \frac{{C_{N} }}{{\left( {1 + r_{2} } \right)^{N} }} $$

(18.4)

$$ NPV = \mathop \sum \limits_{t = 0}^{N} \frac{{C_{t} }}{{\left( {1 + r_{t} } \right)^{t} }} $$

通常，利率 *r*[*t*] 取决于期限 *t*。当假设每个期限的利率 *r* 为常数时，净现值公式（公式 18.4）简化为

$$ NPV = \mathop \sum \limits_{t = 0}^{N} \frac{{C_{t} }}{{\left( {1 + r} \right)^{t} }} $$

(18.5)

#### 示例 18.1

一家公司必须在两个项目之间做出选择。每个项目都需要立即投资，并且下一年将产生进一步成本。这些项目的回报将在四年期间内实现。下表显示了涉及的美元金额。

| | | 第 0 年 | 第 1 年 | 第 2 年 | 第 3 年 | 第 4 年 |
| --- | --- | --- | --- | --- | --- | --- |
| 项目 A | 成本 | 80,000 | 20,000 | 0 | 0 | 0 |
| 回报 | 0 | 20,000 | 30,000 | 50,000 | 50,000 |
| 项目 B | 成本 | 50,000 | 50,000 | 0 | 0 | 0 |
| 回报 | 0 | 40,000 | 60,000 | 30,000 | 10,000 |

乍一看，这些数据可能表明，对于项目 A，总回报超过总成本 50,000 美元，而项目 B 的同一数字仅为 40,000 美元，这表明更倾向于项目 A。然而，这忽略了回报的时间安排。假设四年期间的年利率为 8%，我们可以计算每个项目的净收款现值如下：

| | | 第 0 年 | 第 1 年 | 第 2 年 | 第 3 年 | 第 4 年 |
| --- | --- | --- | --- | --- | --- | --- |
| 项目 A | 净回报 | −80,000 | 0 | 30,000 | 50,000 | 50,000 |
| 现值 | −80,000 | 0 | 25,720 | 39,692 | 36,751 |
| 项目 B | 净回报 | −50,000 | −10,000 | 60,000 | 30,000 | 10,000 |
| 现值 | −50,000 | −9,259 | 51,440 | 23,815 | 7,350 |

在评估项目时，必须比较的是现值之和。对于项目 A，将 *r* = .08 代入公式 18.5

$$ \begin{aligned} NPV & = - 80{,}000 + \frac{0}{{\left( {1.08} \right)^{1} }} + \frac{30{,}000}{{\left( {1.08} \right)^{2} }} + \frac{50{,}000}{{\left( {1.08} \right)^{3} }} + \frac{50,000}{{\left( {1.08} \right)^{4} }} \\ & = - 80{,}000 + 0 + 25{,}720 + 39{,}692 + 36{,}751 \\ & = \$ 22{,}163 \\ \end{aligned} $$

类似地，对于项目 B

$$ \begin{aligned} NPV & = - 50{,}000 - \frac{10,000}{{\left( {1.08} \right)^{1} }} + \frac{{60{,}000}}{{\left( {1.08} \right)^{2} }} + \frac{{30{,}000}}{{\left( {1.08} \right)^{3} }} + \frac{{10{,}000}}{{\left( {1.08} \right)^{4} }} \\ & = - 50{,}000 - 9{,}259 + 51{,}440 + 23{,}815 + 7{,}350 \\ & = \$ 23{,}346 \\ \end{aligned} $$

结果表明，如果未来回报以 8% 的年利率折现，则项目 B 的净现值高于项目 A。因此，更倾向于项目 B，因为它在早期年份提供了更大的现金流，这使公司有更多机会再投资资金，从而为公司增加更多价值。

### 18.4.4 年金情形——现值

*年金* 是一种特殊形式的收入流，在一段时间内定期收到等额付款。年金的常见例子是住房抵押贷款和分期信贷贷款的还款。



假设在接下来的*n*个时间段（例如，可以是月、季度或年）的每个期末将收到一笔金额为`C`美元的款项。进一步假设，无论期限如何，每个时间段的利率固定为*r*。那么，第一期末收到款项的现值为`C/(1 + r)`，下一笔款项的现值为`C/(1 + r)²`，依此类推。因此，*N*期年金的现值为

$$ PV = \frac{C}{{\left( {1 + r} \right)^{1} }} + \frac{C}{{\left( {1 + r} \right)^{2} }} + \ldots + \frac{C}{{\left( {1 + r} \right)^{n} }} = \mathop \sum \limits_{t = 1}^{N} \frac{{C_{t} }}{{\left( {1 + r} \right)^{t} }} $$

事实上，可以证明^(²⁵)，该表达式可简化为

$$ PV = C\left[ {\frac{1}{r} - \frac{1}{{r\left( {1 + r} \right)^{N} }}} \right] $$

(18.6)

假设未来十年每年将收到 1,000 美元的年金。总金额为 10,000 美元，但由于收款期延伸至未来较长时间，我们预计其现值会低得多。假设年利率为 8%，我们可以使用公式 18.6 计算该年金的现值

$$ \$ 1{,}000\left[ {\frac{1}{{,08} - \frac{1}{{.08\left( {1.08} \right)^{10} }}} \right] = \$ 6{,}710 $$

因此，该年金的价值等同于一笔 6,710 美元的即时现金支付。

#### 永续年金

年金的一种极端类型是*永续年金*，即款项将永远支付。某些英国政府债券，称为“统一公债”，就是永续年金。本金无需偿还，但每年向债券持有人支付固定的利息。要计算永续年金的现值，我们只需让期限——在年金情况下的*N*——趋于无穷大。因此，公式 18.6 右侧括号中的第二项变为零，所以当每个时间段的利率为*r*时，每期支付 C 美元的永续年金的现值为

$$ PV = \frac{C}{r} $$

例如，给定 8%的年利率，每年 1,000 美元永续年金的现值为

$$ \frac{{\$ 1{,}000}}{.08} = \$ 12{,}500 $$

请注意，这为年金的可能价值设定了上限。因此，如果年利率为 8%，无论期限多长，每年 1,000 美元的年金支付其现值必须低于 12,500 美元。

### 18.4.5 年金案例——未来值

对于每年*C*美元的年金，我们也可以使用公式 18.7 计算未来值（FV）

$$ FV = C\left( {1 + r} \right)^{N} + C\left( {1 + r} \right)^{N - 1} + \ldots + C\left( {1 + r} \right)^{1} $$

(18.7)

这与前面讨论的单笔款项情况非常相似；公式 18.7 右侧的每一项都与公式 18.1 所示的值相同。

### 18.4.6 年百分率

年百分率（APR）是借款人实际支付的利率。通常，贷款的声明利率或名义利率与贷款人实际支付的利息或成本不同。这是由于使用不同的复利期所产生的差异。计算 APR 的主要好处在于，它使我们能够比较具有不同复利期的贷款或投资的利率。

1968 年颁布的《消费者信贷保护法》（《诚实借贷法》）规定了信贷条款的披露，以便借款人能够对替代信贷来源进行有意义的比较。该法案是美联储 Z 条例的基石。必须向借款人明确说明*融资费用*和年百分率。*融资费用*是借款人获得贷款时必须支付的实际美元金额。APR 也必须向个人借款人解释，并且必须给出实际数字。

图表 18.1 显示了一笔 1,000 美元、利率 10%、期限 1 年、分 12 期等额月供偿还的贷款所支付的利息和 APR。

**图表 18.1：支付的利息和 APR**

借款金额 = $1,000。

名义利率 = 每年 10% 或 每月 0.83%。

$$ 年金\,或\,月供 = \frac{借款金额}{{\mathop \sum \nolimits_{t = 1}^{N} \frac{1}{{\left( {1 + \frac{r}{12}} \right)^{t} }}}} = \frac{{1{,}000}}{11.3745} = \$ 87.92 $$

| 月份 | 还款额 | 利息 | 已还本金 | 剩余未还本金 |
| --- | --- | --- | --- | --- |
| 0 | – | – | – | $1,000 |
| 1 | $87.92 | $8.33 | $79.58 | $920.42 |
| 2 | 87.92 | 7.67 | 80.25 | 840.17 |
| 3 | 87.92 | 7.00 | 80.91 | 759.26 |
| 4 | 87.92 | 6.33 | 81.59 | 677.67 |
| 5 | 87.92 | 5.65 | 82.27 | 595.40 |
| 6 | 87.92 | 4.96 | 82.95 | 512.45 |
| 7 | 87.92 | 4.27 | 83.65 | 428.80 |
| 8 | 87.92 | 3.57 | 84.34 | 344.46 |
| 9 | 87.92 | 2.87 | 85.05 | 259.41 |
| 10 | 87.92 | 2.16 | 85.75 | 173.66 |
| 11 | 87.92 | 1.45 | 86.47 | 87.19 |
| 12 | 87.92 | 0.73 | 87.19 | 0.00 |
| 合计 | $1,054.99 | $54.99 | $1,000.00 |   |

$$ 平均\,贷款\,余额 = \frac{期初\,余额 - 期末\,余额}{2} = \frac{{1{,}000 - 0}}{2} = 500 $$

$$ APR = \frac{利息}{{平均\,未还\,贷款}} = \frac{54.99}{{500}} = 10.9981\% $$

从图表 18.1 中，我们看到支付的总利息为 54.99 美元，APR 为 10.9981%。对于所有年金安排，名义利率和 APR 都会不同，因为还款频率越高，APR 就越大。此计算对于个人评估住房抵押贷款以及公司通过定期贷款融资资产非常有用。

## 18.5 现值和未来值表

在上一节中，我们介绍了各种现值和未来值计算的公式。然而，所涉及的算术运算可能相当繁琐且耗时。由于经常需要现值和未来值，因此已编制了表格以简化计算任务。使用现值表时，请记住以下几点：(1) 它们不能用于*r* < 0 的情况，(2) 使用年金表时，利率或折现率必须随时间保持不变，(3) 这些表格是通过假设所有现金流都以折现率或利率进行再投资而构建的。

### 18.5.1 t 期期末一美元的未来值

假设现在以每期*r*的利率投资一美元，利息在每期末复利。公式 18.1 给出了*t*期期末一美元的未来值。该表达式在不同利率*r*和期数*t*下的值列于表 1 中，该表展示了年金的未来值。附录 18C 中的表 18.3 展示了使用 Excel 计算此未来值的方法。



举例来说，假设现在投资 1 美元，年利率为 10%，按年复利，投资期限为 20 年。表 1 显示，终值——即在该期限结束时将收到的金额——为 6.728 美元。（当然，这意味着 1,000 美元投资的终值为 6,728 美元。）

#### 示例 18.2

假设你以 12%的年利率存入 1,000 美元，存期两年。如果利息按月复利而非按年复利，在期限结束时你会额外获得多少利息？

按年复利计算很简单。表 18.20 显示，在年利率 12%、期限两年的情况下，每美元的终值为 1.254 美元。

如果利息按月复利，则期数为 4，月利率为 6%。根据表 18.20，4 期、利率 6%的终值系数为 1.2625。因此，1,000 美元的终值为 1,270 美元。

因此，通过按月复利我们获得的额外利息（终值的增加额）为![$$ \$ 1{,}270 - \$ 1{,}254 = \$ 16 $$](img/505482_2_En_18_Chapter_TeX_Equz.png)利用附录表 18.20 中的信息，我们可以构建图表来展示复利随时间变化的效果。图 18.1 显示了在 0%、4%、8%和 12%利率下，1 美元投资的终值随时间的变化。在 0%利率下，终值始终为 1 美元。其他三条曲线是根据表 18.20 中 4%、8%和 12%利率列的终值绘制的。请注意，这些曲线呈现指数增长；也就是说，由于复利效应，终值的年度变化呈非线性增长。当然，利率越高，增长率越大；或者时间越长，复利效应越显著。![](img/505482_2_En_18_Fig1_HTML.png)

**图 18.1**

在不同利率下，1 美元投资的终值随时间的变化

在图 18.2 中，我们比较了在 10%年利率下，单利和按年复利情况下 1 美元终值随时间的变化。单利通常指通过利率乘以本金来计算特定期间的利息。复利的终值列在附录的表 1 中。在单利下，每年累积 10 美分，因此*t*年后的终值为$(1 + .10*t*)。请注意，虽然复利下的终值呈指数增长，但单利下的终值仅呈线性增长，因此两条曲线随时间推移而发散。![](img/505482_2_En_18_Fig2_HTML.png)

**图 18.2**

在 10%年利率下，单利和复利投资的 1 美元终值随时间的变化

### 18.5.2 连续复利下 1 美元的终值

本书附录中的表 18.21 显示了在每期利率为*r*、连续复利的情况下，投资*t*期的 1 美元终值。该表中的条目根据公式 18.2 计算得出，该公式表明终值为*e*^(*rt*)。表 18.21 显示了*rt*特定值对应的终值。

举例来说，假设现在投资 1 美元，年利率 10%，连续复利，投资期限 20 年。期限结束时的终值可以从表 2 中读取，使用*r* = 0.10，*t* = 20，*rt* = 2。从表中，我们找到对应*rt*值为 2 的终值为 7.389 美元。

图 18.3 比较了在 10%年利率下，按年复利和连续复利投资的 1 美元终值随时间的变化。这两条曲线是根据附录表 1 和表 2 中的信息绘制的。请注意，随着时间的推移，曲线发散，反映出随着复利间隔的缩短，终值增长更快。![](img/505482_2_En_18_Fig3_HTML.png)

**图 18.3**

在 10%年利率下，按年复利和连续复利投资的 1 美元终值随时间的变化

### 18.5.3 t 期后收到 1 美元的现值

假设*t*期后将收到 1 美元，利率为*r*，每期期末复利。这笔未来收款的现值可以根据公式 18.3 计算。*r*和*t*不同组合的结果列在本卷末尾的附录表 3 中。例如，该表显示，在年利率 10%、按年复利的情况下，20 年后收到的 1 美元的现值为 0.149 美元。（这意味着在这些条件下，1,000 美元的现值为 149 美元。）

利用表 3 中的信息，我们可以构建图表来展示现值计算中贴现过程随时间变化的效果。图 18.4 显示了在未来不同时点收到的 1 美元，以 0%、4%、8%和 12%利率贴现后的现值。请注意，收款时间越远，现值越低；利率越高，下降越陡峭。比较图 18.1、18.2、18.3 和 18.4 揭示了复利与现值之间的联系。从公式 18.1 和 18.4 也可以清楚地看出这一点。如果今天投资 1 美元，年利率为*r*，*t*年后的终值为 K，那么使用相同的利率，*t*年后收到 K 的现值就是 1 美元。![](img/505482_2_En_18_Fig4_HTML.png)

**图 18.4**

在未来不同贴现率下，1 美元的现值

#### 示例 18.3

一家公司正在考虑一个项目，其成本和收益都延伸到未来，如下表所示（单位：美元）。

| 年份 | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| 成本 | 130,000 | 70,000 | 50,000 | 0 | 0 | 0 |
| 收益 | 0 | 20,000 | 25,000 | 50,000 | 60,000 | 75,000 |
| 年份 | 6 | 7 | 8 | 9 | 10 |   |
| 成本 | 0 | 0 | 0 | 0 | 0 |   |
| 收益 | 75,000 | 60,000 | 50,000 | 25,000 | 20,000 |   |

假设未来收益以 8%的年利率贴现，求该项目的净现值。



正如示例 18.1 所示，我们可以通过使用方程来解决这个问题；本例中使用的是方程 18.5。然而，我们可以直接从本书附录的表 18.22 中获取每美元的现值系数，从而节省时间和精力。将这些系数乘以相应的净收益，然后求和，即可得到净现值！

$$
\begin{aligned}
{\text{NPV}} & = - 130{,}000 - \left( {50{,}000} \right)\left( {.9259} \right) - \left( {25{,}000} \right)\left( {.8573} \right) \\
& \quad + \left( {50{,}000} \right)\left( {.7938} \right) + \left( {60{,}000} \right)\left( {.7350} \right) + \left( {75,000} \right)\left( {.6806} \right) \\
& \quad + \left( {75{,}000} \right)\left( {.6302} \right) + \left( {60{,}000} \right)\left( {.5835} \right) + \left( {50{,}000} \right)\left( {.5403} \right) \\
& \quad + \left( {25{,}000} \right)\left( {.5002} \right) + \left( {2000} \right)\left( {0.4632} \right) \\
& = \$68{,}163.06 \\
\end{aligned}
$$

### 18.5.4 每期一美元年金的现值

假设在接下来的 *N* 期中的每一期末都将收到一美元。如果每期的利率为 *r*，则该年金的现值可通过在方程 18.6 中使用 `C = 1` 来获得。这些现值已根据不同的利率列于本书附录的表 18.23 中。例如，在年利率为 6% 的情况下，每年 1 美元、持续 20 年的现值为 11,470 美元。（由此可知，每年 1,000 美元的年金现值为 11,470 美元。）

## 18.6 为什么现值是财务管理决策的基本工具

我们关于现值的讨论中一个不切实际的特点是，假设投资未来收益的货币金额是确定已知的。然而，在大多数管理决策问题中，虽然可以估计未来收益，但这些估计值不会与实际结果完全相等。因此，在实践中，有必要考虑一定的风险因素。为此，我们使用 `r[t]` 对未来收益进行折现，这里的 `r[t]` 不是无风险利率，而是某种具有同等风险的证券或投资的利率。原则上，经过这种修正，财务经理可以计算任何风险项目的净现值。本节的目标是展示此类现值计算是财务管理决策过程中重要的基本工具。

将风险纳入分析的另一种方法是通过*确定性等价*。假设一个项目预计明年将产生 10,000 美元的收益，但存在一定的风险，因此这个结果并非确定。通常，投资者会厌恶风险，因此会更倾向于另一个能确定实现 10,000 美元的替代项目。然而，其他投资者可能更喜欢有风险的项目，只要其确定回报略低于 10,000 美元，他们愿意承担一定的风险以期望获得更高的回报。例如，原始项目可能被视为等同于一个确定回报为 9,000 美元的项目。然后，我们可以通过以无风险利率折现确定性等价回报来评估该项目。

### 18.6.1 以股东利益为导向进行管理

考虑一位代表公司股东做出投资决策的公司经理所面临的困境。由于股东并非同质群体，经理面临着满足各种品味和偏好的问题。具体而言：

*   股东在消费的时间偏好上并不一致。有些人偏好当前消费水平相对较高，而另一些人则偏好当前消费较少，以期在未来获得更高的消费水平。

*   股东对风险回报权衡的态度不同。有些人比其他人更愿意在预期更高潜在回报的情况下接受一定的风险。

即使经理能够获得关于个别股东各种品味和偏好的准确信息，为所有人的利益做出决策的问题似乎仍然艰巨。幸运的是，欧文·费雪在 1930 年提出了一个简单的解决方案。本质上，费雪证明了，在给定某些假设的情况下，无论股东的品味和偏好如何，最优的管理策略都是*最大化公司的净现值*。

举例说明，假设某位特定股东当前现金流为 50,000 美元，明年现金流为 64,800 美元。这位股东可以计划今年消费 50,000 美元，明年消费 64,800 美元。然而，这并非利用这些资源所能实现的唯一消费模式。

我们分析的核心假设是，可以进入资本市场，在那里可以借出现金，或者投资者可以凭借未来的现金收入进行借贷。这使得我们的股东今年可以消费多于或少于 50,000 美元，从而影响明年的消费水平。此外，投资者并不局限于无风险的市场工具，而是可以自由选择风险更高、预期回报也更高的证券。为了使我们的结论成立，我们需要假设资本市场是完全竞争的；即：

1.  市场准入是开放和自由的，证券可以自由交易。

2.  没有任何个人或协同行动的群体拥有足够的市场力量，以至于其行为能显著影响市场价格。

3.  所有关于证券价格和风险的相关信息都易于获取，且对所有人免费。

当然，这些假设是对现实的理想化。尽管如此，它们与现实足够接近，使得我们的分析是恰当的。

现在，在考虑我们个人投资者可用的消费模式时，我们将假设以无风险利率进行借贷，为便于说明，该利率为 8%。投资者可能更倾向于承担一定水平的风险，资本市场交易允许这样做，对于这样的投资者，本例可以通过确定性等价金额来推演。

让我们首先计算该投资者现金流的现值和终值。在 8% 的利率下，现值为

$$
\begin{aligned}
PV & = 50{,}000 + \frac{{64{,}800}}{1.08} \\
& = 50{,}000 + 60{,}000 \\
& = \$ 110{,}000 \\
\end{aligned}
$$

这位投资者可以通过以 8% 的利率借款 60,000 美元，今年消费 110,000 美元，明年则不消费。明年所有的收入都将用于偿还这笔贷款。

该现金流的明年终值为

$$
\begin{aligned}
FV & = \left( {50{,}000} \right)\left( {1.08} \right) + 64{,}800 \\
& = 54{,}000 + 64{,}800 \\
& = \$ 118{,}800 \\
\end{aligned}
$$

由此可见，我们的投资者另一个可用的选择是今年不消费，明年消费 118,800 美元。这可以通过将今年所有的现金流以 8% 的利率进行投资来实现。



我们的结果如图 18.5 所示，该图展示了可能的两期消费水平。这些水平是通过将当期消费绘制在横轴、未来消费绘制在纵轴上得出的；曲线上的一个点代表当期与未来消费水平的一个特定组合。因此，我们的两个极端情况是 (0; 118,800) 和 (110,000; 0)。

![](img/505482_2_En_18_Fig5_HTML.png)

**图 18.5**

两期消费水平的权衡

在这两个极端之间，存在许多可能的组合。如果投资者希望只消费当年现金流中的 $30,000，那么剩余的 $20,000 可以按 8% 的利率进行投资，从而在明年产生 $21,600 的收益。将此收益加到明年的现金流中，未来的消费总额将达到 $86,400。

反之，如果今年消费 $70,000，则需要以 8% 的利率借入 $20,000。这要求明年偿还 $21,600，届时将剩下 $43,200 可用于消费（表 18.1）。

**表 18.1**

如图 18.5 所绘制的消费可能性（单位：美元）

| 当年 | 0 | 30,000 | 50,000 | 70,000 | 110,000 |
| --- | --- | --- | --- | --- | --- |
| 明年 | 118,800 | 86,400 | 64,800 | 43,200 | 0 |

迄今为止讨论的消费可能性列于表 18.1 并绘制在图 18.5 中。但这些并非唯一可能。请注意，这五个点都位于同一条直线上。原因在于，在 8% 的年利率下，每 $1 的当期消费可以交换为明年 $1.08 的消费，反之亦然；因此，图 18.5 中直线上的任何一对消费水平都是可能的。图 18.5 中消费权衡线的斜率为 ![$$- \left( {1 + r} \right)$$](img/505482_2_En_18_Chapter_TeX_IEq5.png)，即 −1.08。

除了本节讨论的时间偏好外，正利率也表明部分投资者存在流动性偏好。凯恩斯（1936）给出了个人需要现金的三个原因：（1）支付账单（交易性余额），（2）防范不确定的不利未来事件（预防性余额），以及（3）出于投机原因（例如，如果预期未来利率上升，那么今天保持流动性以利用未来更高的利率可能是最佳选择）。持有现金的每一种理由都使个人更倾向于保持流动性。必须以正利率的形式提供激励，才能诱导这些个人放弃部分流动性。

对于公司而言，现金和营运资金的管理是一项重要的财务职能，需要考虑这些因素。

### 18.6.2 生产性投资

到目前为止，我们假设投资者的唯一机会存在于资本市场。假设存在生产性投资机会，这些机会在确定性等价条件下可能产生超过每年 8% 的回报率。现在投资的每一美元，如果在一年后产生超过 $1.08 的回报，都将增加投资者的净现值。

举例说明，假设投资者发现价值 $80,000 的此类机会，将在明年产生 $97,200 的收益。（请注意，投资金额可以超过当年的现金流，因为任何超出部分都可以在资本市场借入。）这些投资机会的净现值为

![$$ NPV = - 80{,}000 + \frac{{97{,}200}}{1.08} = \$ 10{,}000 $$](img/505482_2_En_18_Chapter_TeX_Equad.png)

这些生产性投资将使我们投资者的现金流现值从 $110,000 提高到 $120,000。同样，未来价值也增加了 (1.08) (10,000) = $10,800，从 $118,800 提高到 $129,600。

利用此类生产性机会并不影响投资者进入资本市场的能力。因此，我们的投资者可以现在消费 $120,000 而明年不消费，或者现在不消费而明年消费 $129,600。通过将 $1 的当期消费交换为 $1.08 的未来消费，也可以实现中间消费水平的组合。

这一情况如图 18.6 所示，该图展示了生产性投资导致的消费可能性线的移动。与之前的情况相比，现在和未来都可能消费更多。因此，我们发现，无论消费的时间偏好如何，投资者都会因提高净现值的生产性投资而受益。也不必担心投资者对风险的态度，因为这也可以通过资本市场投资来适应。

![](img/505482_2_En_18_Fig6_HTML.png)

**图 18.6**

有无生产性资产时的两期消费水平权衡

我们现在确立了欧文·费雪的概念。将这位个人股东的现金流视为公司现金流的一部分，那么，为了符合股东的利益，管理层的目标应该是寻求那些能尽可能提高公司净现值的生产性投资。

由此讨论可知，净现值的概念远不止提供一种解释未来收入的便捷合理方式。正如我们刚刚看到的，净现值为财务经理提供了一个判断拟议的生产性投资是否符合公司股东最佳利益的基础。管理者的任务是确定该项目是否比其他竞争项目更能提高公司的净现值，而无需关注股东的个人品味和偏好。

## 18.7 净现值与内部收益率

净现值（NPV）法和内部收益率（IRR）法均可用于资本预算决策。例如，对于项目 A 和项目 B，第 0 年至第 4 年的初始支出和净现金流入如表 18.2 所示。在表 18.2 中，我们知道项目 A 和 B 在第 0 年的初始支出分别为 $80,000 和 $50,000。在第 1 年，项目 A 和 B 的追加投资分别为 $20,000 和 $50,000。项目 A 未来四年的净现金流入分别为 $20,000、$30,000、$50,000 和 $50,000。项目 B 未来四年的净现金流入分别为 $40,000、$60,000、$30,000 和 $10,000。

**表 18.2**

NPV 法和 IRR 法的部分输入信息

|   |   | 第 0 年 | 第 1 年 | 第 2 年 | 第 3 年 | 第 4 年 |
| --- | --- | --- | --- | --- | --- | --- |
| 项目 A | 成本 | −$80,000 | −$20,000 | 0 | 0 | 0 |
| 回报 | 0 | $20,000 | $30,000 | $50,000 | $50,000 |
| 项目 B | 成本 | −$50,000 | −$50,000 | 0 | 0 | 0 |
| 回报 | 0 | $40,000 | $60,000 | $30,000 | $10,000 |

项目的净现值是通过将项目的现金流以适当的资本成本折现到当前来计算的。用于计算 NPV 的公式定义如下：

![$$ NPV = \mathop \sum \limits_{t = 1}^{N} {\frac{{C\mathop F\nolimits_{t} }}{{(1 + k\mathop )\nolimits^{t} }}} - I $$](img/505482_2_En_18_Chapter_TeX_Equ8.png) (18.8)

其中

`k` = 适当的折现率。

`CFt` = 第 `t` 期的净现金流（正或负），

`I` = 初始支出，

`N` = 项目寿命期。



使用 Excel 函数，我们可以计算项目 A 和项目 B 的净现值。我们也可以使用 Excel 的 NPV 函数来计算上述示例。NPV 是一个通过使用折现率以及一系列未来支出（负值）和收入（正值）来计算投资净现值的函数。单元格 H10 中的 NPV 函数为`=NPV(C2,D10:G10)+C10`。基于图 18.7 中的 NPV 函数，NPV 计算结果如图 18.8 所示。

![NPV 方法的 Excel 计算函数](img/505482_2_En_18_Fig7_HTML.png)

图 18.7

NPV 方法的 Excel 计算函数

![NPV 方法的 Excel 计算结果](img/505482_2_En_18_Fig8_HTML.png)

图 18.8

NPV 方法的 Excel 计算结果

内部收益率（IRR，r）是使项目未来现金流的折现值等于其投资额的折现率。因此，必须通过迭代求解公式（18.9）中的 r：

$$ \sum_{t=1}^{N} \frac{CF_t}{(1+r)^t} = I $$

(18.9)

其中

`CFt` = 第 t 期的净现金流（正值或负值），

`I` = 初始投资，

`N` = 项目寿命期。

`r` = 内部收益率。

此外，我们可以使用 Excel 函数`IRR`来计算内部收益率。IRR 是一个用于计算内部收益率的函数，该收益率是指由定期发生的支出（负值）和收入（正值）组成的投资所获得的回报率。单元格 I10 中的 IRR 函数为`=IRR(C10:G10)`。基于图 18.7 中的 IRR 函数，IRR 的 Excel 计算结果如图 18.9 所示。

![IRR 的 Excel 计算结果](img/505482_2_En_18_Fig9_HTML.png)

图 18.9

IRR 的 Excel 计算结果

## 18.8 总结

在本章中，我们介绍了未来收款的现值概念。对于在*t*年后以年利率*r*[*t*]收到的每一美元，其现值为：

$$ PV = \frac{1}{(1 + r_t)^t} $$

其原理是，在利率*r*[*t*]下，现值是现在需要存入的金额，以便在*t*年后收到一美元。

利用现值的概念，我们可以评估一项未来将获得回报的投资。将`C[0]`、`C[1]`、`C[2]`、… `C[n]`表示为当前及未来各年的美元回报，*r*[*t*]表示*t*年期的年利率，则净现值计算如下：

$$ NPV = \sum_{t=0}^{N} \frac{C_t}{(1 + r_t)^t} $$

我们已经看到，净现值是财务管理决策的基本工具。在相当合理的假设下，由于股东可以进入资本市场，因此，为了维护现有股东的利益，管理层的目标应该是最大化公司的净现值。

脚注 123© 作者，经 Springer Nature Switzerland AG 2023 独家许可 J. Lee 等著《Excel VBA、Python 和 R 精要》[`doi.org/10.1007/978-3-031-14283-3_19`](https://doi.org/10.1007/978-3-031-14283-3_19)

# 19. 确定性与不确定性下的资本预算方法

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )(1)Center for PBBEF Research, Morris Plains, NJ, USA(2)National Tsing Hua University, Hsinchu, Taiwan(3)College of Finance, Takming University of Science and Technology, Taipei City, Taiwan(4)Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USAJohn Lee (通讯作者)Email: johnleeexcelvba@gmail.comJow-Ran ChangEmail: jrchang@mx.nthu.edu.twLie-Jane KaoEmail: ljkao@gs.takming.edu.twCheng-Few LeeEmail: cflee@business.rutgers.edu

## 19.1 引言

在探讨了公司资本成本的一些相关问题之后，现在是时候讨论一个密切相关的话题：公司投资项目的筛选。

为了开始探讨资本预算中的问题，我们将假设现金流和资金成本都是确定的。随后，这些假设将被放宽，以处理估算中的不确定性以及通货膨胀带来的问题。

首先，我们将在第 19.2 节简要概述资本预算流程。第 19.3 节将讨论与使用现金流评估备选项目相关的问题。第 19.4 节将研究不同的资本预算方法。第 19.5 节将详细讨论用于资本配给的线性规划方法。第 19.6 节将讨论不确定性下资本预算的统计分布方法。第 19.7 节将讨论不确定性下资本预算的模拟方法。最后，第 19.8 节将总结本章的结果。附录 19A 将使用线性规划方法解决资本配给问题。附录 19B 将讨论用于投资决策的决策树方法。附录 19C 将讨论 Hillier 的不确定性下资本预算的统计分布方法。

## 19.2 资本预算流程

在其文章《短视、资本预算与决策制定》中，Pinches（1982）从学术界和实践者的角度评估了资本预算。他提出了一个讨论资本预算流程的框架，我们在本章中采用该框架。

资本预算技术可用于非常简单的“运营”决策，例如是否更换现有设备；也可用于更大、更“战略”的决策，例如收购或剥离公司或部门、拓展新产品线或增加产能。



运营决策与战略决策之间的界限因组织及其所处环境的不同而差异巨大。相同的分析技术可以应用于这两种情况，但所需的信息量以及对分析结果的信心程度，则取决于所做的是运营决策还是战略决策。许多公司对于小额、常规或“生产性”决策，并不要求进行资本预算论证。即使在运营决策中使用资本预算技术，其倾向也是：除非高层管理层已准备好批准，否则不会推荐项目。因此，尽管运营决策很重要，并且可以借助资本预算分析来辅助，但对于大多数组织而言，更重要的议题是资本预算技术在战略规划中的应用和适用性。

从广义上讲，资本预算分析框架可用于多种类型的决策，涵盖诸如收购、扩张、置换、债券再融资、租赁与购买以及营运资本管理等领域。这些决策中的每一项都可以从两种视角之一来处理：*自上而下*的方法，或*自下而上*的方法。所谓*自上而下*，我们指的是在最高管理层级提出一个想法或概念，然后逐级向下渗透到组织的较低层级。而*自下而上*，则恰恰相反。

为便于阐述，我们将使用一个简单的四步流程来概述资本预算。这些步骤是：（1）识别机会领域，（2）为这些机会的决策开发信息和数据，（3）选择要实施的最佳替代方案或行动方案，（4）对项目本身以及决策过程的成功或失败程度进行控制或反馈。虽然我们预期这些步骤会按顺序发生，但在许多情况下，顺序可能被调换，或者这些步骤可能同时发生。

### 19.2.1 识别阶段

潜在资本支出的识别与公司的整体战略目标、公司在其服务的各个市场中的地位、政府的财政、货币和税收政策以及公司管理层的领导力直接相关。一种广泛使用的战略规划方法基于将公司视为资产集合或投资组合（按战略业务单元分组）的概念。这种方法被称为**商业战略矩阵**，由波士顿咨询集团开发并成功应用。它强调市场份额和市场增长率，将业务分为明星、现金牛、问题业务和瘦狗，如图表 19.1 所示。

图表 19.1：波士顿咨询集团，商业战略矩阵![](img/505482_2_En_19_Figa_HTML.png)对于一个遵循某种与商业战略矩阵相关的战略规划的组织，最常见的问题是：资本预算如何融入这个框架？以及，资本预算决策的基本因素是否与公司管理市场份额的目标一致？

有多种方法可以将商业战略矩阵与资本预算联系起来。其中一种更具吸引力的方法如图表 19.3 所示。

图表 19.2：资本预算与商业战略矩阵![](img/505482_2_En_19_Figb_HTML.png)这种方法突出了资本预算和商业战略的风险与回报特性。如图所示，在分析中纳入风险，重点在于识别像项目 A 这样的项目，它们能为组织增加足够的价值（回报），以证明公司必须承担的风险是合理的。由于其高风险和低回报，项目 F 通常不会被追求，也不会投入大量精力去评估其效用。像项目 B、C、D 和 E 这样的边际项目则需要仔细审查。对于像项目 B 这样风险低但回报也低的项目，基于资本预算的考虑可能有理由接受，但此类项目可能不符合公司的战略计划。另一方面，像项目 E 这样对组织具有战略意义的项目，可能无法提供足够的回报来证明更高风险的合理性，因此可能被资本预算决策者拒绝。

为了恰当地识别适合管理层考虑的项目，必须同时考虑公司的长期战略目标和财务目标。当今财务决策者面临的主要问题之一，是如何将长期战略目标与产生短期收益的财务决策技术相结合。处理这个问题的最佳方法或许是在项目识别阶段，考虑该投资是否符合公司的长期目标。如果答案是否定的，就寻找更兼容的项目。如果答案是肯定的，则进入下一步，即开发阶段。

### 19.2.2 开发阶段

资本预算过程中的开发或信息生成步骤，可能是最困难且成本最高的。整个开发阶段在很大程度上取决于关于所考虑投资的信息类型和可用性。如果数据有限，且信息系统无法提供准确、及时和相关的数据，那么资本预算过程的效用将受到限制。如果公司没有一个能提供进行资本预算分析所需信息类型的有效管理信息系统（`MIS`），那么进行此类分析的必要性就不大。原因是`GIGO`（垃圾进，垃圾出）问题；分析中使用的垃圾（坏数据）将导致分析输出垃圾（坏的或无用的信息）。因此，建立和使用有效的`MIS`对于资本预算过程至关重要。这可能是一项昂贵的任务，无论是资金还是人力资源方面，但决策过程效率的提高通常足以证明其成本是合理的。

资本预算分析需要四种类型的信息：（1）公司内部数据，（2）外部经济数据，（3）财务数据，以及（4）非财务数据。项目的实际分析最终将依赖于公司特定的财务数据，因为重点是现金流。然而，在开发阶段，需要不同类型的信息，特别是在制定和考虑各种备选方案时。因此，公司外部的经济数据，如总体经济状况、产品市场条件、政府监管或放松管制、通货膨胀、劳动力供应和技术变革——在制定备选方案方面发挥着重要作用。大部分初步筛选数据是非财务的。但即使是诸如劳动力质量和数量、政治活动、竞争反应、监管和环境问题等非财务考虑因素，也必须整合到选择备选方案的过程中。

根据公司业务的性质，还有另外两个考虑因素。首先，公司不同管理层级需要不同类型的信息。其次，正如阿科夫（1970）指出的，“大多数使用管理信息系统的管理者，因无关信息过多而遭受的痛苦，远大于因缺乏相关信息而遭受的痛苦。”



在一个所有信息和分析都免费的世界里，我们可以设想管理层会分析每一个可能的投资想法。然而，考虑到收集和分析信息所需的金钱和时间成本，管理层被迫基于战略考量来排除许多备选方案。这种对可行备选方案数量的精简，对于整个资本预算计划的成功至关重要。在整个过程中，管理者面临着关键问题，例如：优秀的提案是否因信息不足而被排除在考虑之外？以及，是否在那些仅勉强可接受的项目上花费了过多的时间和金钱来生成信息？这些问题必须在每家公司具体分析。从公司成功的全局背景来看，这些问题是在资本预算过程中最重要的考量因素。

在开发阶段确定了适当的备选方案后，我们就可以进行详细的经济分析，这发生在选择阶段。

### 19.2.3 选择阶段

由于管理者希望为股东最大化公司价值，他们需要一些关于投资项目潜在价值的指导。选择阶段涉及衡量项目的价值或回报，以及估计风险并权衡每个备选方案的成本和收益，以便在给定风险目标的情况下，选择能够增加公司价值的一个或多个项目。

在大多数情况下，投资的成本和收益发生在一段较长的时期内，通常成本发生在项目生命周期的早期，而收益则在整个项目生命周期内实现。在我们的选择程序中，我们通过纳入货币的时间价值来考虑这一点。我们将在资本预算选择过程中使用的基本估值框架或规范模型基于现值，如公式 19.1 所示：

![$$ PV = \sum\limits_{t = 1}^{N} {\frac{{CF_{t} }}{{(1 + k)^{t} }}} , $$](img/505482_2_En_19_Chapter_TeX_Equ1.png)

(19.1) 其中 `PV` = 投资的现值或当前价格；`CF[t]` = 在时间 `t` 发生的未来价值或现金流；`N` = 投资者获得收益的年数；`k` = 货币的时间价值或公司的资本成本。

通过使用这个选择过程框架，我们明确地关注公司随时间推移的价值。我们不强调短期或长期利润或收益，而是认识到无论收益何时发生都是可取的。然而，近期的收益比遥远未来的收益更受重视。

基本的规范模型（公式 19.1）将被扩展，以适应管理者在评估投资提案并确定哪些提案最佳时遇到的各种情况。

### 19.2.4 控制阶段

控制阶段是资本预算过程的最后一步。此阶段涉及将已批准的项目纳入拨款预算，并在项目进行过程中控制支出的规模和时间安排。此阶段的一个主要部分是项目的*事后审计*，通过它来评估过去的决策，以便为未来的资本支出提供参考。

公司的评估和控制系统不仅对事后审计程序很重要，对整个资本预算过程也很重要。需要理解的是，投资决策基于现金流和相关成本，而事后审计则基于应计会计和分配的间接费用。此外，公司通常基于会计净利润来评估公司内部利润中心的绩效，这可能是不准确的，因为折旧和税收效应的指定可能不准确。结果是，虽然管理者基于现金流做出决策，但他们却由一个基于会计的系统来评估。

除了数据和测量问题，控制阶段在实践中甚至更加复杂，因为人们越来越担心评估、奖励和高管激励系统强调的是短期的、基于会计的回报，而不是长期现金流价值的最大化。因此，季度每股收益或收入增长会以牺牲长期盈利能力为代价而获得奖励。这种对短期结果的强调可能会鼓励管理层放弃那些具有长期利益的资本存量或研发投资，转而选择那些能提高每股收益的短期项目。

在此简要讨论一下基于会计的信息和现金流之间的差异是合适的。使用现金流的财务决策者和使用会计信息的会计师之间的第一个主要区别是时间视角。图表 6.4 显示了财务决策者和会计师在时间视角上的差异。

图表 19.3：相关时间视角

![](img/505482_2_En_19_Figc_HTML.png)

如图表 19.3 所示，财务决策者关注未来的现金流和价值，而会计师关注历史成本和收入。财务决策者面临的问题是“我将做什么？”，而会计师则问“我做得怎么样？”。

第二个问题是定义问题。财务决策者关注经济收入或财富的变化。例如，如果你以 10 美元购买一股股票，后来以 30 美元卖出，从财务角度来看，你获得了 20 美元的价值增值。在这种情况下，经济收入很容易衡量。然而，当我们观察公司的实际运营时，经济收入的测量就变得相当复杂。

会计师关注的是会计收入，它是通过应用公认会计原则来衡量的。会计收入是在特定期间内对收入和费用进行匹配的基本但武断判断的结果。例如，收入可能在商品售出、发货或开票时确认，或在收到客户支票时确认。财务分析师和会计师在收入确认时间上可能会有分歧。

显然，在长期内，经济价值和会计收入会趋同并相等，因为分配到特定时期的问题消失了。然而，在短期内，这两种衡量标准之间可能存在显著差异。财务决策者应该关注项目整个生命周期内增加的价值，即使事后审计报告是基于项目生命周期中仅一个季度或一年的会计报告。为了纳入长期价值创造的观点，公司必须在其评估系统、其奖励或管理激励系统以及资本预算系统的规范目标之间建立联系。

控制或事后审计阶段的另一个重要领域是，一旦项目被接受，就决定终止或放弃该项目。我们常常将资本预算仅仅视为在其整个经济生命周期内获取投资。在估计的有用或经济寿命结束前放弃投资的可能性，对资本预算决策具有重要影响。放弃的可能性扩大了管理层可用的选项，并降低了与持有资产至其经济寿命结束相关的决策风险。这种应急计划形式为财务决策者和管理者提供了第二次机会，以应对未来的经济和政治不确定性。



在任何时点，要证明一个项目的持续合理性，其未来运营价值必须大于当前的清算价值。鉴于近期资产剥离的数量和频率有所增加，许多公司在资本预算决策中现在更加重视清算问题。重新评估持续投资价值的理想时机是在事后审计期间定期进行。

## 19.3 备选投资项目的现金流评估

公司只有在投资能增加股东财富时才应进行投资。理论上，法玛和米勒（1972）以及科普兰等人（2004）表明，在完善的资本市场中，公司的投资决策可以与个人投资者的消费-投资决策相分离。这被称为费雪（1930）分离定理。在完善的资本市场中，只要管理者选择回报率高于市场决定的回报率（资金成本）的项目，无论个人股东的无差异曲线形状如何，他或她都将增加股东财富。在完善的资本市场中借贷的能力，使投资者能够达到比没有资本市场时更高的财富水平。这种能力还导致了不依赖于个人投资者资源和偏好的最优生产决策。因此，公司的投资决策与个人关于当前消费和投资的决策相分离。因此，投资决策将仅取决于使生产可能性的回报率与市场回报率相等。

这一分离原则意味着股东财富最大化等同于其终身消费现值的最大化。在这种情况下，同一家公司的不同股东在偏好上将是一致的。这被称为一致性原则。它意味着公司的管理者，作为股东的代理人，无需担心做出调和股东之间意见分歧的决策：所有股东的利益将是一致的。事实上，衡量利润的价格体系将股东一致偏好的生产决策传达给公司。

换一个角度看，使用投资决策规则或资本预算，实际上是公司试图实现边际成本等于边际收入以最大化股东财富这一经济原理的一个例子。就投资决策而言，“边际收入”是投资项目的回报率，必须与边际成本或市场决定的资金成本相等。

投资决策规则或资本预算涉及根据确保项目成本（即项目的初始和持续支出）与收益（即投资随时间产生的预期现金流）进行适当比较的程序，评估公司可能的资本投资。为了比较这两种现金流，未来的现金金额必须按公司的资金成本折现到现值。只有这样，公司的资金成本才能与投资项目带来的收益相等。

公司通常从债权人和股东那里获得资金。资金提供者都期望获得能补偿其承担风险水平的回报率。因此，用于折现现金流的折现率应是债务和股权的加权平均成本。在第 10 章，我们将详细讨论考虑税收影响的加权资本成本。

加权平均资本成本与提供给公司的市场决定的资金机会成本相同。重要的是要理解，公司承担的项目必须赚取足够的现金，以补偿债权人和股东预期的风险调整后回报率。如果从加权平均资本成本获得的现金流年金现值大于初始投资，那么使用这种概念就能增加股东财富。科普兰等人（2004）证明了最大化投资项目提供的折现现金流。

在考察任何资本预算技术之前，必须对项目给公司带来的现金流进行严格定义。首先，决策者必须只考虑那些对项目而言是增量的未来现金流；即，只有那些由特定项目引起的、归属于公司的现金流。此外，还必须考虑该项目导致的公司现金流的任何减少（例如，由新机器替换旧机器所带来的税收折旧收益）。

在资本预算决策中使用现金流程序的主要优点是，它避免了与会计应计制相关的公司收入计量中的难题，例如折旧方法和存货计价方法的选择。

众所周知，对于一家全权益公司，在时期`t`的资金来源和运用之间的等式可以定义为

```
R_t + N_t P_t = N_t d_t + WSMS_t + I_t
```

(19.2) 其中

`R_t` = 时期`t`的收入，
`N_t P_t` = 时期`t`的新股权，
`N_t d_t` = 时期`t`的总股息支付，
`WSMS_t` = 时期`t`的工资、薪金、材料和服务支付，以及
`I_t` = 时期`t`的投资。

方程式（19.2）是用于确定资本预算现金流的基本方程式。

其次，与财务决策相关的现金流定义涉及的是财务而非会计收入。会计准则试图将现金流调整到多个期间（例如，一项资产的费用在多个期间折旧）；财务现金流则在发生时按其实际发生额计算。因此，购买机器的现金支出（`I_t`）在发生时被视为财务意义上的现金流出。

为了说明定义归属于公司的投资项目现金流所涉及的实际计算，我们考虑以下情况。一家公司面临是否用新的、更高效的型号替换旧机器的决策。如果进行替换，公司每年将增加足够的产量，在机器的使用寿命内为公司产生额外的$10,000 现金流。因此，归属于公司的税前现金流为$10,000。

现金流必须根据公司因新机器净折旧增加而必须支付的所得税净增加额进行调整。新机器在其 5 年使用寿命内的年直线折旧额为$2,000，我们假设没有期末残值。旧机器的当前账面价值为$5,000，剩余折旧年限为 5 年，没有期末残值。因此，增量年折旧额将是新机器的年折旧额$2,000 减去旧机器的年折旧额$1,000。新机器带来的公司额外收入是$10,000 现金流减去增量折旧$1,000。收购带来的增加税收支出将是（假设公司所得税税率为 50%）0.50 × $9,000，即$4,500。




将年度总现金流 10,000 美元调整为 4,500 美元的增量税后支出，得出新机器为公司带来的净现金流为 5,500 美元。需要注意的是，公司税是实际的现金流出，在评估项目可行性时必须予以考虑。然而，折旧津贴（`dep`）并非现金流出，因此不应从年度现金流中扣除。

上述税后现金流的计算可总结为公式（19.3）：

$$
\begin{aligned}
{\text{年度}}\,{\text{税后}}\,{\text{现金流}} & = {\text{ICFBT}} - ({\text{ICFBT}} - \Delta \,{\text{dep}})\uptau \\
& = {\text{ICFBT}} (1 -\uptau ) + ({\text{dep}} )\uptau \\
\end{aligned}
$$

其中

`ICFBT` = 年度增量经营现金流，

$\uptau$ = 公司税率，以及

$\Delta {\text{dep}}$ = 年度增量折旧费用，即新机器的年度折旧费用减去旧机器的年度折旧。

根据公式（19.3），`ICFBT`可在公式（19.4）中定义为

$$
{\text{ICFBT}} = \Delta R_{t} - \Delta {\text{WSMS}}_{t} .
$$

请注意，`ICFBT`是扣除利息和折旧之前的金额，$\Delta$表示相关变量的变化。原因在于，当以加权资本成本进行贴现时，我们隐含地假设该项目将向债权人支付预期的利息，并向股东支付预期的股息。

不同的折旧方法会改变折旧津贴的时间分布模式，但不会改变其总额。因此，选择最优的折旧方法至关重要。为此，可将因折旧津贴的税前扣除性而产生的税收利益的净现值（`NPV`）定义为

$$
NPV({\text{税收利益}}) = \tau \mathop \sum \limits_{t = 1}^{N} {\frac{{\mathop {dep}\nolimits_{t} }}{{(1 + k\mathop )\nolimits^{t} }}},
$$

其中 `dep[t]` = `t` 期的折旧津贴，`N` = 项目寿命；它将取决于使用的是直线法、双倍余额递减法还是年数总和法。

用于资本预算决策的 `t` 期净现金流入（$C_{t}$）可定义为

$$
C_{t} = CF_{t} - \tau_{c} \left( {CF_{t} - dep_{t} - I_{t} } \right),
$$

其中 $CF_{t} = \left[ {Q_{t} \left( {P_{t} - V_{t} } \right)} \right]$；`Q[t]` = 生产和销售的数量；`P[t]` = 单价；`V[t]` = 单位变动成本；`dep[t]` = 折旧；$\tau_{c}$ = 税率；以及 `I[t]` = 利息费用。

## 19.4 其他资本预算方法

管理者可以使用多种方法来评估投资决策。一些最简单的方法，如会计收益率或净回收期，因其易于快速计算而具有实用价值。然而，其他方法——净现值法、获利指数法和内部收益率法——则更为优越，因为它们明确考虑了资本成本和货币的时间价值。

为了说明这些方法，我们将使用表 19.1 中的数据，该表显示了四个投资项目的现金流估计。每个项目的初始支出均为 100 美元，四个项目的寿命均为 4 年。由于它们是互斥的投资项目，根据以下资本预算方法，只能接受其中一个项目。

**表 19.1** 四个项目的初始成本和净现金流入

| 年份 | A | B | C | D |
| --- | --- | --- | --- | --- |
| 0 | −100 | −100 | −100 | −100 |
| 1 | 20 | 0 | 30 | 25 |
| 2 | 80 | 20 | 50 | 40 |
| 3 | 10 | 60 | 60 | 50 |
| 4 | −20 | 160 | 80 | 115 |

### 19.4.1 会计收益率

在此方法中，使用平均净收入和平均投资支出来计算项目的收益率。此方法未考虑货币的时间价值和现金流。`ARR` 取投资的平均年度税后净收入与总支出或平均支出的比率。会计收益率法将投资的每期税后利润平均分摊到初始支出上：

$$
ARR = {\frac{{{\mathop \sum \nolimits_{t = 0}^{N} } {\frac{{A\mathop P\nolimits_{t} }}{N}}}}{I}},
$$

其中

`AP[t]` = `t` 期的税后利润，

`I` = 初始投资，以及

`N` = 项目寿命。

假设表 19.1 中的数据为会计利润，且折旧为 25 美元，则四个项目的会计收益率为

*   项目 A：−2.5%，
*   项目 B：35%，
*   项目 C：30%，以及
*   项目 D：32.5%。

项目 B 显示出最高的会计收益率；因此，我们将选择项目 B 作为最佳项目。

`ARR` 与本节稍后将探讨的回收期法类似，由于未能将现金流贴现回现值，因此忽略了现金流的时间点。此外，使用会计现金流而非财务现金流，会通过对某些现金流在多个期间的人为调整而扭曲计算结果。

### 19.4.2 内部收益率法

内部收益率（`IRR`，`r`）是使项目现金流的贴现值等于其投资的贴现率。因此，必须迭代求解公式（19.7）中的 `r`：

$$
\mathop \sum \limits_{t = 1}^{N} {\frac{{CF_{t} }}{{(1 + r\mathop )\nolimits^{t} }}} = I,
$$

其中

`CF[t]` = `t` 期的现金流（正或负），

`I` = 初始投资，以及

`N` = 项目寿命。

表 19.1 中四个项目的 `IRR` 为

*   项目 A：`IRR` 不存在（因为现金流小于初始投资），
*   项目 B：28.158%，
*   项目 C：33.991%，以及
*   项目 D：32.722%。

由于四个项目是互斥的，且项目 C 的 `IRR` 最高，我们将选择项目 C。

然后，将 `IRR` 与公司的资本成本进行比较，以确定该项目的回报是否大于其成本。在将 `IRR` 与净现值法进行比较时，将讨论其优缺点。

### 19.4.3 回收期法

回收期法计算公司收回其投资成本所需的时间段。它是指项目累计新现金流等于初始投资的时间点。

表 19.1 中四个项目的回收期为

*   项目 A：2.0 年，
*   项目 B：3.125 年，
*   项目 C：2.33 年，以及
*   项目 D：2.70 年。

如果我们使用回收期法，我们将选择项目 A。




如果决策者使用回收期法，可能会出现几个问题。首先，回收期之后产生的任何公司现金流都会被忽略。其次，也是最重要的一点，该方法忽略了货币的时间价值。也就是说，项目生命周期后期产生的现金流与近期产生的现金流被赋予了相同的权重。

尽管使用回收期法作为资本预算方法存在几个问题，但当项目寿命非常长时，回收期的倒数或回收期与项目的内部收益率是相关的。例如，假设一个投资项目的初始支出为`I`，年现金流为`R`。回收期为`I/R`，其倒数为`R/I`。另一方面，项目的内部收益率（`r`）可以写成如下形式：

$$ r = {\frac{R}{I} - } {(\frac{R}{I})} {[\frac{1}{{(1 + r\mathop )\nolimits^{N} }}]}{ ,} $$

(19.8) 其中`r`是内部收益率，`N`是项目的寿命（年）。显然，当`N`趋近于无穷大时，回收期的倒数`R/I`将近似于年金收益率。回收期法提供了一种流动性衡量标准，即越早越好。

公式 (19.8) 是公式 (19.7) 中定义的内部收益率公式的特例。通过假设年净收入相等且半年期价值为零，公式 (19.7) 可以改写为：

$$ I = {\frac{R}{1 + r}} {[1 + {\frac{1}{(1 + r)}} + {\frac{1}{{(1 + r\mathop )\nolimits^{2} }}} + ... + {\frac{1}{{(1 + r\mathop )\nolimits^{N - 1} }}}]} , $$

(19.7′) 其中 `R = CF_1 = CF_2 = ... = CF_n`。对括号内的几何级数求和并重新整理各项，我们得到公式 (19.8)。

### 19.4.4 净现值法

项目的净现值是通过将项目的现金流以适当的资本成本折现到当前来计算的。公司的净现值为：

$$ NPV = \mathop \sum \limits_{t = 1}^{N} {\frac{{C\mathop F\nolimits_{t} }}{{(1 + k\mathop )\nolimits^{t} }}} - I, $$

(19.9) 其中 `k` = 适当的折现率，所有其他术语的定义如上。

NPV 法可以应用于表 19.1 中四个项目的现金流。假设折现率为 12%，四个项目的 NPV 如下：

*   项目 A：−23.95991，
*   项目 B：60.33358，
*   项目 C：60.19367，以及
*   项目 D：62.88278。

由于项目 D 的 NPV 最高，我们将选择项目 D 作为最佳项目。

显然，NPV 法明确考虑了货币的时间价值和经济现金流。需要注意的是，这一结论是基于 12%的折现率得出的。然而，如果折现率高于或低于 12%，这一结论可能不完全正确。这个问题可以通过交叉率分析来解决，相关内容可在附录 19B 中找到。在附录 19B 中，我们分析了项目 A 和 B 在不同现金流和不同折现率下的情况。附录 19B 的主要结论可以总结如下。

`NPV(B)`在低折现率时更高，而`NPV(A)`在高折现率时更高。这是因为项目 A 的现金流发生较早，而项目 B 的现金流发生较晚。如果我们假设折现率较高，我们会倾向于项目 A；如果预期折现率较低，则会选择项目 B。为了做出正确的选择，我们可以计算交叉率。如果折现率高于交叉率，我们应该选择项目 A；否则，我们应该选择项目 B。

基于第 2 章公式 (2.6) 中讨论的盈亏平衡分析概念，我们可以确定为使 NPV 为零必须生产的产品数量。如果 `CF[1] = CF[2] = … = CF[N] = CF` 且 `NPV = 0`，那么公式 (19.9) 可以改写为：

$$ {{CF} } {[{\mathop \sum \limits_{t = 1}^{N} } {\frac{1}{{(1 + k\mathop )\nolimits^{t} }}}]} = I. $$

(19.9′) 通过将公式 (19.5) 中给出的 `CF` 定义代入公式 (19.9′)，我们可以得到资本预算的盈亏平衡点（`Q*`）为：

$$ \mathop Q\nolimits^{*} = {\{ {\frac{[I - (dep)\tau ]/(1 - \tau )}{{{\mathop \sum \nolimits_{t = 1}^{N} } 1/[(1 + k\mathop )\nolimits^{t} ]}}} \}} {( {\frac{1}{p - v}} )} . $$

(19.10)

NPV 法应用于盈亏平衡分析的实际案例可参见 Reinhardt (1973) 以及 Lee and Lee (2017) 的第 13 章。

### 19.4.5 盈利指数

盈利指数与 NPV 法非常相似。PI 是通过将折现现金流除以初始投资来计算的，以得出每美元支出的现值：

$$ {\text{PI}} = {\frac{{\mathop \sum \nolimits_{t = 1}^{N} [\mathop {CF}\nolimits_{t} /((1 + k\mathop )\nolimits^{t} )]}}{I}}. $$

(19.11)

如果 PI 大于 1，则应接受该项目；如果 PI 等于 1，公司应对其是否接受持中立态度。应首先接受 PI 大于 1 且最高的项目。显然，PI 与 NPV 法一样，考虑了货币的时间价值和正确的财务现金流。此外，除非对互斥项目进行排序和/或存在资本配额，否则 PI 和 NPV 法将导致相同的决策。在考虑互斥项目时，PI 可能导致与 NPV 法不同的决策。

例如：

| 项目 | 初始支出 | 现金流入现值 | NPV | PI |
| --- | --- | --- | --- | --- |
| A | 100 | 200 | 100 | 2 |
| B | 1000 | 1300 | 300 | 1.3 |

项目 A 和 B 是互斥项目。与项目 B 相比，项目 A 的 NPV 较低但 PI 较高。这将导致使用 PI 法选择项目 A，而使用 NPV 法选择项目 B。在此示例中，NPV 和 PI 的排序不同是由于投资规模不同：NPV 减去初始支出，而 PI 法除以原始成本。因此，不同的初始投资可能导致两种方法之间的排序差异。

希望最大化其绝对现值而非百分比回报的公司会倾向于项目 B，因为项目 B 的 NPV（$300）大于项目 A 的 NPV（$100）。因此，在必须做出互斥选择且项目规模不同的情况下，PI 法不应用于衡量投资价值。换句话说，如果不存在其他投资机会，那么在这种情况下 NPV 将是更优的方法，因为在 NPV 下，排名最高的投资项目（即 NPV 最大的项目）将为股东财富增加最多的价值。由于这是公司所有者的目标，NPV 将导致更准确的决策。

管理者对替代资本预算方法及相关实际问题的看法将在附录 19A 中介绍。



## 19.5 资本配给决策

本节将讨论一个资本预算问题，该问题涉及在多个经济上可行的项目之间分配稀缺的资本资源，但由于资本（或其他）限制，并非所有项目都能实施。这类问题通常被称为“资本配给”。本节将展示如何运用线性规划来制定资本配给决策。

### 19.5.1 线性规划的基本概念

线性规划是一种数学技术，用于寻找企业在稀缺资源分配于竞争性活动中的最优解。从数学角度看，线性规划能够解决的问题类型是：企业要最大化（或最小化）的目标以及限制企业行动的约束条件，都是所涉及决策变量的线性函数。因此，使用线性规划作为财务决策工具的第一步，是以线性规划形式对面临的问题进行建模。构建线性规划模型，必须遵循以下步骤。

首先，确定企业问题中涉及的可控决策变量。其次，定义要最大化或最小化的目标或标准，并将其表示为可控决策变量的线性函数。在金融领域，目标通常是最大化利润贡献或企业市场价值，或最小化生产成本。

第三，定义约束条件，并将其表示为决策变量的线性方程或不等式。这通常涉及：(a) 确定约束中涉及的稀缺资源的容量；(b) 推导这些容量与决策变量之间的线性关系。

用符号表示，如果 `X[1]`、`X[2]`、…、`X[n]` 代表产出数量，则线性规划模型的一般形式为：

$$
{\text{ 最大化（或最小化） Z}} = {\text{c}}_{1} {\text{X}}_{1} + {\text{c}}_{2} {\text{X}}_{2} + \cdots + {\text{c}}_{{\text{n}}} {\text{X}}_{{\text{n}}} {, }
$$

(19.12)

$$
\begin{array}{*{20}l} {{\text{约束条件}}{:}} & {{\text{a}}_{{11}} {\text{X}}_{1} + {\text{a}}_{{12}} {\text{X}}_{2} + \cdots + {\text{a}}_{{1{\text{n}}}} {\text{X}}_{{\text{n}}} \le {\text{b}}_{1} } \\ {} & {{\text{a}}_{{21}} {\text{X}}_{1} + {\text{a}}_{{22}} {\text{X}}_{2} + \cdots + {\text{a}}_{{2{\text{n}}}} {\text{X}}_{{\text{n}}} \le {\text{b}}_{2} } \\ {} & {{\text{a}}_{{{\text{m}}1}} {\text{X}}_{1} + {\text{a}}_{{{\text{m}}2}} {\text{X}}_{2} + \cdots + {\text{a}}_{{{\text{mn}}}} {\text{X}}_{{\text{n}}} \le {\text{b}}_{{\text{m}}} } \\ {} & {\begin{array}{*{20}c} \vdots & {} & {} & {} & \vdots & {} & {} & {} \\ \end{array} } \\ {} & {{\text{X}}_{{\text{j}}} \ge 0,{\kern 1pt} ({\text{j}} = 1,2, \ldots ,{\text{n}}).} \\ \end{array}
$$

此处，`Z` 代表要最大化（或最小化）的目标，即利润或市场价值（或成本），`c[1]`、`c[2]`、…、`c[n]` 和 `a[11]`、`a[12]`、…、`a[mn]` 分别是与利润贡献和投入相关的常数系数；`b[1]`、`b[2]`、…、`b[m]` 是企业约束资源的容量。最后一个约束确保待确定的决策变量为非负数。

关于线性规划模型，有几点需要注意。首先，根据问题的不同，约束条件也可以用等号（`=`）或大于等于号来表示。其次，决策变量的解值是可分的，即解允许 `x(j) = 1/2`、`1/4` 等。如果此类分数值不可能，则可以应用相关的整数规划技术，该技术仅产生整数解。第三，假定常数系数是已知且确定的（固定的）。如果系数具有概率分布，则必须使用各种随机规划方法之一。下面将给出线性规划应用于资本配给和资本预算领域的示例。

### 19.5.2 资本配给

XYZ 公司在同一产品线内生产 A、B、C 三种产品，去年总销售额为 3700 万美元。最高管理层已采纳股东财富最大化的目标，对他们而言，这体现为股东价格的上涨。Wickwire 计划使用内部或外部股权为所有未来项目融资；从股权市场获得的资金取决于该期间股票市场的股价。

财务委员会收到了三个新项目的提案，其预测的税后年度净资金流量如下：

| 项目 | 年份 |
| --- | --- |
| 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| X | −100 | 30 | 30 | 60 | 60 | 60 |
| Y | −200 | 70 | 70 | 70 | 70 | 70 |
| Z | −100 | −240 | −200 | 400 | 300 | 300 |

这三个项目都涉及为成熟产品线的节能设备融资；采用任何一个项目并不妨碍采用其他项目。使用 12% 的贴现率，已编制出以下净现值计算结果：

| 投资项目 | 净现值 |
| --- | --- |
| X | 65.585 |
| Y | 52.334 |
| Z | 171.871 |

此外，财务部门计算了当年及未来两年可获得的最大内部生成资金，不包括当前考虑的项目所产生的任何现金。

| 第 0 年 | 第 1 年 | 第 2 年 |
| --- | --- | --- |
| $300 | $70 | $50 |

假设股市严重低迷，因此无法进行外部融资，问题是应选择这三个项目中的哪一个，假设允许项目分数化。

该问题本质上涉及在三个竞争项目之间配给公司可用资本，以使股价最大化。因此，假设风险调整后的贴现率为 12%，目标函数变为：

$$
{\text{最大化 V}} = 65.585{\text{X}} + 52.334{\text{Y}} + 171.871{\text{Z}} + 0{\text{C}} + 0{\text{D}} + 0{\text{E,}}
$$

其中 `V` 代表从项目中实现的总现值，`C`、`D` 和 `E` 分别代表第 0、1、2 期的闲置资金。第 0 期的约束必须确保用于资助项目的资金不超过可用资金。因此，

$$
100{\text{X}} + 200{\text{Y}} + 100{\text{Z}} + {\text{C}} + 0{\text{D}} + 0{\text{E}} = 300\.
$$

在此约束中，`C` 代表第 0 期项目支付后未使用的任何闲置资金。类似地，对于第 1 期和第 2 期，

$$
\begin{aligned} & - 30{\text{X}} - 70{\text{Y}} + 240{\text{Z}} - {\text{C}} + {\text{D}} + 0{\text{E}} = 70, \\ & - 30{\text{X}} - 70{\text{Y}} + 200{\text{Z}} + 0{\text{C}} - {\text{D}} + {\text{E}} = 50\. \\ \end{aligned}
$$

此处，第二和第三个约束中包含 `−D` 和 `−E`，确保一个时期未使用的闲置资金结转到下一个时期。此外，为防止程序反复仅选择一个项目（“最佳”项目）直到资金耗尽，需要三个额外的约束：

$$
{\text{X}} \le 1,\;\;\;{\kern 1pt} {\text{Y}} \le 1,\;\;\;{\kern 1pt} {\text{Z}} \le 1\.
$$

该模型的解为 `V = $208.424`。

使用 Excel 求解此线性规划的过程在附录 19A 中进行了说明。



为了说明在任何时期放松资金约束的价值（公司愿意为额外融资支付的最高金额），资金约束的影子价格如下所示：

| 资金约束 | 影子价格 |
| --- | --- |
| 第一期 | 0.4517 |
| 第二期 | 0.4517 |
| 第三期 | 0.0914 |

应当注意，求解资本配给问题时需要 `X ≤ 1`、`Y ≤ 1` 和 `Z ≤ 1` 这些约束条件。如果移除这些约束，我们将得到 `X = 2.4074`、`Y = 0` 和 `Z = 0.5926`。Copeland 等人（2004）和 Weingartner（1963、1977）已经讨论过这个问题。

因此，线性规划是一种有价值的数学工具，可用于在需要资金配给时解决资本预算问题。此外，银行业已使用对偶性来确定资金的资本成本。线性规划方法与其他用于确定资本成本的方法之间的相对优劣，仍然是一个有待进一步研究的课题。附录 19A 展示了如何使用 Excel 程序来解决这类用于资本配给的线性规划模型。

我们已经讨论了在确定性条件下进行资本预算决策的另一种方法；此外，我们还展示了如何使用线性规划模型来执行资本配给。通过使用净现值法，我们将在接下来的两节中讨论不确定性条件下的两种替代资本预算方法。

## 19.6 统计分布法

资本预算经常结合概率理论的概念。为了说明，考虑两个项目——项目 `x` 和项目 `y`——以及在任何给定时间的三种经济状态——繁荣、正常和衰退。对于每种状态，我们可以计算其发生的概率并估计各自的回报，如表 19.2 所示。

表 19.2 均值与标准差

| 经济状态 | 状态概率 (`p[i]`) | 回报 (`k[i]`) | `k[i]p[i]` |
| --- | --- | --- | --- |
| **项目 X** | | | |
| 繁荣 | .25 | 25% | 6.25% |
| 正常 | .50 | 15% | 7.50% |
| 衰退 | .25 | 5% | 1.25% |
| **合计** | **1.00** | | **15.00%** |
| 标准差 = `σ_x = 7.07%` | | | |
| **项目 Y** | | | |
| 繁荣 | .25 | 40% | 10.00% |
| 正常 | .50 | 15% | 7.5% |
| 衰退 | .25 | −10% | −2.5% |
| **合计** | **1.00** | | **15.00%** |
| 标准差 = `σ_y = 17.68%` | | | |

项目 `x` 和 `y` 的预期回报可以通过公式 19.13 计算：

$$ \overline{k} = \sum k_{i} p_{i} $$ (19.13)

$$ \begin{aligned} & \overline{k}_{x} = 6.25\% + 7.50\% + 1.25\% = 15.00\% \\ & \overline{k}_{y} = 10\% + 7.50\% - 2.50\% = 15.00\% \\ \end{aligned} $$

这些回报的标准差可以通过公式 19.14 求得：

$$ \sigma = \sqrt {\mathop \sum \limits_{i = 1}^{n} (k_{i} - \overline{k})^{2} p_{i} } $$ (19.14)

$$ \begin{aligned} & \sigma_{x} = \left[ {\left( {.25 - .15} \right)^{2} \left( {.25} \right) + \left( {.15 - .15} \right)^{2} \left( {.50} \right) + \left( {.05 - .15} \right)^{2} \left( {.25} \right)} \right]^{\frac{1}{2}} = 7.07\% \\ & \sigma_{y} = \left[ {\left( {.40 - .15} \right)^{2} \left( {.25} \right) + \left( {.15 - .15} \right)^{2} \left( {.50} \right) + \left( { - .10 - .15} \right)^{2} \left( {.25} \right)} \right]^{\frac{1}{2}} = 17.68\% \\ \end{aligned} $$

表 19.2 中的数据可用于绘制项目 `x` 和 `y` 的直方图，如图 19.1 所示。如果我们假设回报率 (`k`) 是连续且正态分布的，那么图 19.1a 可以绘制为图 19.1b。

![项目 X 和 Y 的统计分布](img/505482_2_En_19_Fig1_HTML.png)

图 19.1 项目 X 和 Y 的统计分布

统计概率分布的概念可以与资本预算相结合，从而推导出用于选择风险投资项目的统计分布法。

两个项目的预期回报都是 15%，但由于项目 `y` 的分布更平坦，数值范围更广，因此它是风险更高的项目。项目 `x` 呈正态分布，其数值更多地集中在 15% 的预期回报率附近，因此更为稳定。

### 19.6.1 现金流的统计分布

根据本章的公式 (19.2)，净现金流入的方程可以明确定义为：

$$ C_{t} = CF_{t} - \tau_{c} \left( {CF_{t} - dep_{t} - I_{t} } \right) $$

其中 `CF_t = [Q_t (P_t - V_t)]`；`C[t]` = 第 `t` 期的净现金流；`Q[t]` = 生产和销售的数量；`P[t]` = 价格；`V[t]` = 可变成本；`dep[t]` = 折旧；`τ_c` = 税率；`I[t]` = 利息费用。对于这个方程，净现金流是一个随机数，因为 `Q`、`P` 和 `V` 并非确定已知。我们可以假设净 `C[t]` 服从正态分布。

如果两个项目具有相同的预期现金流或回报（由期望值公式 19.9 确定），那么仅基于回报来选择，我们可能对任一项目都无所谓。然而，如果我们同时考虑风险，我们就能更准确地了解预期的分布类型，如图 19.1 所示。



引入风险因素后，企业在两个净现值（NPV）相等的投资方案之间未必会无差异。在不确定性条件下进行资本预算分析时，应同时估算 NPV 及其标准差（`σ_NPV`）。不确定性条件下的 NPV 定义为：

$$
NPV = \mathop \sum \limits_{t = 1}^{N} \frac{{\tilde{C}_{t} }}{{\left( {1 + k} \right)^{t} }} + \frac{S}{{\left( {1 + k} \right)^{N} }} - I_{o}
$$

(19.15)

其中 `C̃_t` = 第 *t* 期的不确定净现金流；*k* = 风险调整折现率；*S*[*t*] = 残值；*I*[*o*] = 初始投资额。

NPV 分布的均值及其标准差定义为：

$$
NPV = \mathop \sum \limits_{t = 1}^{N} \frac{{\overline{C}_{t} }}{{\left( {1 + k} \right)^{t} }} + \frac{S}{{\left( {1 + k} \right)^{N} }} - I_{o}
$$

(19.16)

$$
\sigma_{NPV} = \left[ {\mathop \sum \limits_{t = 1}^{N} \frac{{\sigma^{2}_{t} }}{{\left( {1 + k} \right)^{2t} }}} \right]^{\frac{1}{2}}
$$

(19.17)

适用于现金流相互独立（ρ = 0）的情况。公式 19.16 和 19.17 的一般化情形在附录 19B 中探讨。

#### 示例 19.1

一家公司正在考虑两条新产品线，项目 A 和项目 B，它们具有相同的寿命、平均回报和残值，如表 19.3 所示。在确定性方法（本章）下，两个项目的 NPV 相同：

$$
NPV_{A} = NPV_{B} = \mathop \sum \limits_{t = 1}^{5} \frac{{\overline{C}_{t} }}{{\left( {1 + k} \right)^{t} }}
$$

$$
\begin{aligned}
NPV & = 20\left( {PVIF_{10\% ,1} } \right) + 20\left( {PVIF_{10\% ,2} } \right) + 20\left( {PVIF_{10\% ,3} } \right) \\
& \quad + 20\left( {PVIF_{10\% ,4} } \right) + 20\left( {PVIF_{10\% ,5} } \right) - 60 + 5\left( {PVIF_{10\% ,5} } \right) \\
& = 20\left( {.9091} \right) + 20\left( {.8264} \right) + 20\left( {.6830} \right) + 20\left( {.6209} \right) - 60 + 5\left( {.6209} \right) \\
& = 19.90 \\
\end{aligned}
$$

**表 19.3**

现金流以千美元为单位显示

| 年份 | 项目 A | 项目 B |
| --- | --- | --- |
| 现金流 | 标准差 | 现金流 | 标准差 |
| 0 | ($60) |   | ($60) |   |
| 1 | $20 | 4 | $20 | 2 |
| 2 | 20 | 4 | 20 | 2 |
| 3 | 20 | 4 | 20 | 2 |
| 4 | 20 | 4 | 20 | 2 |
| 残值 | $5 | $5 |
| 假设折现率为 10% | | | | |

然而，由于项目 A 现金流的标准差大于项目 B，项目 A 的风险高于项目 B。这种差异只能通过统计分布方法来明确评估。为了考察两个项目之间的风险，我们可以计算其 NPV 的标准差。如果现金流在时间上完全正相关，则 NPV 的标准差（`σ_NPV`）可简化为^(²⁸)：

$$
\sigma_{NPV} = \mathop \sum \limits_{t = 1}^{N} \frac{{\sigma_{t} }}{{\left( {1 + k} \right)^{t} }}
$$

(19.17a)

$$
\begin{aligned}
\sigma_{NPV\left( A \right)} & = \left( {\$ 4} \right)\left( {PVIF_{10\% ,1} } \right) + \left( {\$ 4} \right)\left( {PVIF_{10\% ,2} } \right) + \ldots + \left( {\$ 4} \right)\left( {PVIF_{10\% ,5} } \right) \\
& = \left( 4 \right)\left( {.9091} \right) + \left( 4 \right)\left( {.8264} \right) + \left( 4 \right)\left( {.7513} \right) + \left( 4 \right)\left( {.6830} \right) + \left( 4 \right)\left( {.6209} \right) \\
& = 15.16 \,或\, \$ 15{,}160 \\
\end{aligned}
$$

$$
\begin{aligned}
\sigma_{NPV\left( B \right)} & = \left( {\$ 2} \right)\left( {PVIF_{10\% ,1} } \right) + \left( {\$ 2} \right)\left( {PVIF_{10\% ,2} } \right) + \ldots + \left( {\$ 2} \right)\left( {PVIF_{10\% ,5} } \right) \\
& = \left( 2 \right)\left( {.9091} \right) + \left( 2 \right)\left( {.8264} \right) + \left( 2 \right)\left( {.7513} \right) + \left( 2 \right)\left( {.6830} \right) + \left( 2 \right)\left( {.6209} \right) \\
& = 7.58\, 或\, \$ 7{,}580 \\
\end{aligned}
$$

在 NPV 相同的情况下，项目 B 的现金流每年波动$7,580，而项目 A 的现金流每年波动$15,160。因此，在回报相同的情况下，项目 B 因其风险较低而更受青睐。

Lee 和 Wang (2010) 提出了模糊实物期权估值方法，以解决不确定性环境下的资本预算决策问题。在 Wang 和 Lee 的模型框架中，概率概念被用于描述基于模糊数的估计现金流下的模糊事件，这能更好地反映项目中的不确定性。通过使用模糊实物期权估值，管理者可以在有限资本预算的假设下选择模糊项目并确定放弃项目的最佳时机。Lee 和 Lee (2017) 在第 14 章中对此进行了详细讨论。

## 19.7 模拟方法

*模拟*是不确定性条件下资本预算决策的另一种方法。在不确定性情况下，与资本预算决策相关的每个变量都可被视为随机变量。面对如此多的随机变量，使用经济或财务模型可能难以或无法获得最优解。

任何商业决策问题的模型，只要它能复制或模拟商业问题和条件，都可用作模拟模型。然而，真正的模拟模型旨在生成备选方案，而非寻找最优解。然后通过检查这些备选结果来做出决策。模拟模型的另一个方面是，它关注公司运营的细节，无论是实物还是财务方面，并研究该系统随时间推移的运作情况。模拟也是观察实际系统如何运作以及展示重要变量影响的有用工具。

当不确定或随机变量在系统运作中起关键作用时，不确定性将被纳入模拟，该模型被称为*概率模拟*。其对应物*确定性模拟*则不包含不确定性。

解释模拟最简单的方法是展示一个简单的模拟问题并讨论其使用方法。

#### 示例 19.2

一家小型机械制造公司的生产经理想要评估公司每周的机器零件订购政策。目前的方法是订购与上周相同的需求量。然而，经理认为这不是最有效或最高效的方法。组装某一特定产品的零件成本为每台机器 20 美元，每台机器售价为 60 美元。零件在周五早上订购，周一早上收到。

根据经验，经理知道其分销商每周大约销售 300 至 750 台机器，并已将此需求整理在表 19.4 中。

**表 19.4**

每周需求信息

| 每周需求量 | 相对频率 |
| --- | --- |
| 350 台机器 | 0.10 |
| 450 | 0.30 |
| 550 | 0.20 |
| 650 | 0.30 |
| 750 | 0.10 |
|   | 1.0 |



经理正在考虑两种行动方案：(1) 订购过去的需求量，或 (2) 根据该产品过去的每周需求量订购期望值，在本例中为：

$$ \left( {350} \right)\left( {.10} \right) + \left( {450} \right)\left( {.30} \right) + \left( {550} \right)\left( {.20} \right) + \left( {680} \right)\left( {.30} \right) + \left( {750} \right)\left( {.10} \right) = 550\, 台 $$

经理希望比较这两种方案的结果。当前程序——订购上周的需求量——将被指定为方案 A，第二个程序为方案 B。它们定义如下：

$$ 方案 \, A{: }\,Q_{n} = D_{n - 1} $$

$$ 方案 \, B{:}\, \, Q_{n} = 550 $$

其中 `Q[n]` = 第 `n` 天的订购量，`D[n-1]` = 上周的需求量。这些方案可以与该特定机器的公司每周利润进行比较，如下所示：

$$ P_{n} = \left( {S_{n} \times P_{n} } \right) - \left( {Q_{n} \times C} \right) $$

(19.14)

其中 `P[n]` = 第 `n` 周的利润；`S[n]` = 第 `n` 周的销售量；`P` = 每台机器的售价；`Q[n]` = 第 `n` 周结束时的订购量；`C` = 每台机器的成本。

为了进一步为模拟准备此问题，必须有一种方法来生成每周需求，以比较这两种方案。为此，我们将使用概率分布和随机数表。相对频率值必须与概率相关联。然后，将一个或多个特定数字附加到每个概率值，以反映从 00 到 99 的数字中对应于每个概率条目的比例。在我们的示例中，数字 00 到 09 代表 10% 的数字，10–30 代表 30%，40–59 代表 20%，依此类推。表 19.5 描绘了此问题的相对频率、对应概率和相关随机数。

#### 表 19.5
每周需求量及其概率

| 每周需求量 | 相对频率 | 概率 | 随机区间 |
| --- | --- | --- | --- |
| 350 | .10 | .10 | 00–09 |
| 450 | .30 | .30 | 10–39 |
| 550 | .20 | .20 | 40–59 |
| 650 | .30 | .30 | 60–89 |
| 750 | .10 | .10 | 90–99 |

表 19.6 是一个均匀分布的随机数表。

#### 表 19.6
均匀分布的随机数

| 06,43339,20889,88461,51299,653 | 80,67447,82959,05132,15547,635 | 24,52072,64867,53351,90612,506 | 18,22237,41408,12361,66288,535 | 10,61075,75517,73064,13036,553 | 05,79401,71795,86216,68823,757 | 37,51529,89908,03437,27534,209 | 48,61978,81719,47351,26255,803 | 02,86603,50003,07111,56996,275 |
| 95,91355,80435,33459,72957,383 | 11,04544,00482,41088,64689,317 | 13,77213,11291,60176,48763,677 | 76,63844,11540,61711,62270,119 | 48,42301,69172,87696,29794,739 | 25,01850,54133,96724,16025,875 | 99,04100,14773,83009,90338,829 | 77,52977,68515,40514,04168,377 | 81,36058,78896,55422,91743,918 |
| 30,57481,30702,41018,96987,803 | 06,03913,31496,38587,44480,514 | 07,96783,58079,00752,23366,800 | 32,42279,97454,03962,31962,297 | 76,79145,92921,41008,59880,198 | 39,72585,11386,98009,06619,347 | 53,71172,20891,77295,28873,234 | 93,38509,85893,30704,79486,265 | 13,42152,10434,11601,53449,096 |
| 68,39728,52044,28580,29984,842 | 10,53854,24709,45222,51005,748 | 15,43858,72915,86733,51790,894 | 62,31110,85470,41823,30961,658 | 72,84499,05857,01257,04015,001 | 60,20318,26072,12229,28594,055 | 46,41238,76536,63407,87036,308 | 05,94390,03897,28321,91341,161 | 79,23294,20095,94372,95837,341 |

我们可以轻松地进行手动模拟，以确定方案 A 或 B 哪个最适合公司的规划和生产需求。基本步骤如下：

1.  从表 19.6 中抽取一个随机数。从表中抽取数字的具体位置并不重要，只要抽取数字的模式保持一致且不变即可；例如，先取第 1 行的前两个数字，然后是第 2 行，接着是第 3 行，依此类推。
2.  在表 19.5 中，找到与从表 19.6 中选择的随机数相关的随机数区间。
3.  在表 19.5 中找到与随机数 (`RN`) 对应的每周需求量 (`D[n]`)。
4.  计算销售量 (`S[n]`)。如果 `D[n] > Q[n]`，则 `S[n] = Q[n]`；如果 `D[n] < Q[n]`，则 `S[n] = D[n]`。
5.  计算每周利润 `P[n] = (S[n] * P) - (Q[n] * C)`。
6.  重复步骤 1 到 5，直到模拟了 20 天。

上述程序的结果总结在表 19.7 中。表 19.7 有九列。a 列代表周，b 列代表随机数，c 列代表每周需求量，d 列代表方案 A 第 n 周的订购量，e 列代表方案 A 的销售量，f 列代表方案 A 第 n 周的利润，g 列代表方案 B 第 n 周的订购量，h 列代表方案 B 的销售量，i 列代表方案 B 第 n 周的利润。

#### 表 19.7
方案 A 和方案 B 的模拟结果

|   |   |   | 方案 A | 方案 B |
| --- | --- | --- | --- | --- |
| 周 | RN | D[n] | Q[n] | S[n] | P[n] (A) | Q[n] | S[n] | P[n] (B) |
| (a) | (b) | (c) | (d) | (e) | (f) | (g) | (h) | (i) |
| 0 |   | 550 | – | – | – | – | – | – |
| 1 | 06 | 350 | 550 | 350 | $10,000 | 550 | 350 | $10,000 |
| 2 | 80 | 650 | 350 | 350 | 14,000 | 550 | 550 | 22,000 |
| 3 | 24 | 450 | 650 | 450 | 14,000 | 550 | 450 | 16,000 |
| 4 | 18 | 450 | 450 | 450 | 18,000 | 550 | 450 | 16,000 |
| 5 | 10 | 450 | 450 | 450 | 18,000 | 550 | 450 | 16,000 |
| 6 | 05 | 350 | 450 | 350 | 12,000 | 550 | 350 | 10,000 |
| 7 | 37 | 450 | 350 | 350 | 14,000 | 550 | 450 | 16,000 |
| 8 | 48 | 550 | 450 | 450 | 18,000 | 550 | 550 | 22,000 |
| 9 | 02 | 350 | 550 | 350 | 10,000 | 550 | 350 | 10,000 |
| 10 | 95 | 750 | 350 | 350 | 14,000 | 550 | 550 | 22,000 |
| 11 | 11 | 450 | 750 | 450 | 12,000 | 550 | 450 | 16,000 |
| 12 | 13 | 450 | 450 | 450 | 18,000 | 550 | 450 | 16,000 |
| 13 | 76 | 650 | 450 | 450 | 18,000 | 550 | 550 | 22,000 |
| 14 | 48 | 550 | 650 | 550 | 20,000 | 550 | 550 | 22,000 |
| 15 | 25 | 450 | 550 | 450 | 16,000 | 550 | 450 | 16,000 |
| 16 | 99 | 750 | 450 | 450 | 18,000 | 550 | 550 | 22,000 |
| 17 | 77 | 650 | 750 | 650 | 24,000 | 550 | 550 | 22,000 |
| 18 | 81 | 650 | 650 | 650 | 26,000 | 550 | 550 | 22,000 |
| 19 | 30 | 550 | 550 | 550 | 22,000 | 550 | 550 | 22,000 |
| 20 | 06 | 350 | 550 | 350 | 10,000 | 550 | 350 | 10,000 |
| 21 | 07 | 350 | 550 | 350 | 10,000 | 550 | 350 | 10,000 |
| 总计 | 11,200 | 11,050 | 9,250 | $336,000 | 11,550 | 9,550 | $350,000 |
| 每周平均 | 533.3 | 526.2 | 440.5 | $16,000 | 550 | 469 | $16,667 |



我们现在将解释`b`列中的随机数是如何获得的。前九个随机数取自表 19.6 第 1 行随机数的前两位数字。接下来的九个数字取自表 19.6 第 6 行随机数的前两位数字。最后三个随机数来自第 11 行前三个随机数的前两位数字。`c`列是第 n 周的需求量。第 0 周的需求量第一个数字是 550，这是表 19.5 的平均值。第一个随机数 06 位于表 19.5 的第一个随机区间内；因此，需求量为 350。第二个随机数 80 位于表 19.5 的第四个随机区间内；因此，需求量为 650。类似地，我们可以获得`c`列中的其他随机数。`d`列代表方案 A 的订货量，它表示前一周的需求量。`e`列和`h`列分别代表方案 A 和方案 B 在第*n*周的销售量。这个销售数字是根据上面提到的程序 4 确定的。`g`列代表方案 B 的每周订货量，它是表 19.5 的平均值（550）。`f`列和`i`列分别代表方案 A 和方案 B 的每周利润，这是使用公式 19.14 计算得出的。

通过模拟，我们可以看到，由于库存中的机器零件会更少，使用方案 B 而非方案 A，公司平均每周可额外赚取 667 美元。这是因为平均每周多销售约 29 台机器。通过对这两种订货技术的模拟，我们发现方案 B 优于方案 A，但不一定是最佳选择。我们可以对其他类型的决策方案进行模拟，并从中选择。

模拟模型是真实系统的表示，其中系统的元素通过算术或逻辑过程来描述。然后，这些过程要么手动执行，如示例 19.2 所示，要么对于更复杂的模型，使用计算机来执行，以检查系统的动态特性。对系统实际运行的模拟测试了特定系统的性能。因此，模拟模型必须针对每种情况量身定制。

示例 19.2 是一个具体的生产管理问题，并作为手动模拟的学习工具。已经为资本预算决策开发了模拟模型，通过示例 19.2，我们可以看到这些模型如何在财务分析和规划层面得到应用。

### 19.7.1 模拟分析与资本预算

以下示例展示了 Hertz（1964，1979）开发的模拟模型如何用于资本预算。这里我们考虑一家打算推出新产品的公司；被认为决定项目价值的 11 个输入变量如表 19.7 所示。在这些输入中，变量 1-9 被指定为随机变量（即，它们的出现没有预定的顺序或序列），其范围如表中所列。我们本可以为变量 10 和 11 添加随机元素，但计算复杂性和所获得的见解不足以证明这种努力是合理的。此外，为了便于建模，我们使用均匀分布来描述在指定范围内任何特定结果的概率。通过对九个随机变量中的每一个使用固定的范围，我们实际上并没有允许每个可能结果的概率发生变化，但概率变化的精神已融入模拟方法中。我们模型的另一个限定条件是，设施的使用寿命被限制为整数值，范围如表 19.8 底部所示。

表 19.8 模拟变量

| 变量 | 范围 |
| --- | --- |
| 1. 市场规模（单位） | 2,500,000–3,000,000 |
| 2. 销售价格（美元/单位） | 40–60 |
| 3. 市场增长率 | 0–5% |
| 4. 市场份额 | 10–15% |
| 5. 所需总投资（美元） | 8,000,000–10,000,000 |
| 6. 设施使用寿命（年） | 5–9 |
| 7. 投资残值（美元） | 1,000,000–2,000,000 |
| 8. 运营成本（美元/单位） | 30–045 |
| 9. 固定成本（美元） | 400,000–500,000 |
| 10. 税率 | 40% |
| 11. 折现率 | 12% |

*来源* 转载自 Lee 和 Lee（2017，第 359 页）

*注* (a) 使用 Wonnacott 和 Wonacott (1977)的随机数来确定模拟变量的值

均匀分布密度函数^(²⁹)可以写为

$$ f_{x} = \left\{ {\frac{1}{\beta - \alpha }} \right. $$

(19.18) 其中$$\beta$$是变量值的上限，$$\alpha$$是下限。在范围$$\alpha < x < \beta$$内，函数$$f_{x} = 1/\beta - \alpha$$；在范围$$\beta < x < \alpha$$内，$$f_{x} = 0$$。考虑到这一点，请注意值的分配方式。对于每个连续的输入变量，随机数生成器从 01 到 00（其中 00 是使用 2 位随机数生成器时 100 的代理）中选择一个值，然后通过考虑相关变量的指定范围和分布，将该值转换为变量值。

对于每次模拟，选择九个随机数。从这些随机数中，为九个关键因素创建一组值。例如，如表 19.9 所示的第一组随机数是 39、73、72、75、37、02、87、98 和 10。选择这些数字的过程类似于示例 9.2；然而，这些随机数并非基于表 19.6 中所示的均匀分布随机数。如果我们使用表 19.6 中的随机数，我们可以使用该随机表第一行的前两位数字，那么随机数就是 06、80、24、18、10、05、37、48 和 02。

表 19.9 模拟

| 变量 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| VMARK 1 | (39)2,695,000 | (47)2,735,000 | (67)2,835,000 | (12)2,580,000 | (78)2,890,000 | (89)2,945,000 |
| PRICE 2 | (73)$54.6 | (93)$58.6 | (59)$51.8 | (78)$55.6 | (61)$52.2 | (18)$43.6 |
| GROW 3 | (72)3.6% | (21)1.05% | (63).0315 | (03).0015 | (42).021 | (83).0415 |
| SMARK 4 | (75)13.75% | (95)14.75% | (78).139 | (04).102 | (77).1385 | (08).104 |
| TOINV 5 | (37)8,740,000 | (97)9,940,000 | (87)9,740,000 | (61)9,220,000 | (65)9,300,000 | (90)9,800,000 |
| KUSE 6 | (02)5 years | (68)8 years | (47)7 years | (23)6 years | (71)8 years | (05)5 years |
| RES 7 | (87)1,870,000 | (41)1,410,000 | (56)1,560,000 | (15)1,150,000 | (20)1,200,000 | (89)1,890,000 |
| VAR 8 | (98)$44.7 | (91)$43.65 | (22)$33.3 | (58)$38.7 | (17)$32.55 | (18)$32.7 |




| 固定成本 9 | (10)$410,000 | (80)$480,000 | (19)$419,000 | (93)$493,000 | (48)$448,000 | (08)$408,000 |
| 税率 10 | .4 | .4 | .4 | .4 | .4 | .4 |
| 折现率 11 | .12 | .12 | .12 | .12 | .12 | .12 |
| 净现值 | $197,847.561 | $7,929,874.287 | $12,146,989.579 | $1,169,846.55 | $15,306,345 | $−1,513,820.475 |

| 变量 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- |
| 市场规模 1 | (26)2,630,000 | (60)2,800,000 | (68)2,840,000 | (23)2,615,000 |
| 销售价格 2 | (47)$49.4 | (88)$57.6 | (39)$47.8 | (47)$49.4 |
| 增长率 3 | (94).047 | (17).0085 | (71).0355 | (25).0125 |
| 市场份额 4 | (06).103 | (36).118 | (22).111 | (79).1395 |
| 总投资 5 | (72)9,440,000 | (77)9,540,000 | (76)9,520,000 | (08)8,160,000 |
| 使用年限 6 | (40)7 years | (43) 7 years | (81) 9 years | (71)1,710,000 |
| 残值 7 | (62)1,620,000 | (28)1,280,000 | (88)1,880,000 | (71)1,710,000 |
| 运营成本 8 | (47)$37.05 | (31)$34.65 | (94)$44.1 | (58)$38.7 |
| 固定成本 9 | (68)$468,000 | (06)$406,000 | (76)$476,000 | (56)$456,000 |
| 税率 10 | .4 | .4 | .4 | .4 |
| 折现率 11 | .12 | .12 | .12 | .12 |
| 净现值 | $11,327,171.67 | $839,650.211 | $−6,021,018.052 | $563,687.461 |

*来源* 转载自 Lee and Lee (2017, p. 685)

*注* 变量的定义可在表 19.8 中找到。

第一次模拟的市场规模因子值可按如下方式计算：
$$ 2{,}500{,}000 + \frac{39}{{100}}\left( {3{,}000{,}000 - 2{,}500{,}000} \right) = 2{,}695{,}000 $$

第一次模拟的销售价格因子值可按如下方式计算：
$$ 40 + \frac{73}{{100}}\left( {60 - 40} \right) = 54.6 $$

第一次模拟的运营成本可按如下方式计算：
$$ 30 + \frac{98}{{100}}\left( {45 - 30} \right) = 44.7 $$

类似的计算可用于计算除设施使用年限外的所有变量值。由于设施使用年限限制为整数值，我们使用以下随机数与设施使用年限的对应关系：

| 随机数 | 01–19 | 20–39 | 40–59 | 60–79 | 90–99 | 00 |
| --- | --- | --- | --- | --- | --- | --- |
| 使用年限 | 5 | 6 | 7 | 8 | 9 | 10 |

由于使用年限的随机数为 02，它在 01–19 的范围内；因此，使用年限为 5 年。

对于每次模拟，可以使用以下公式计算一系列现金流及其净现值：
$$ \begin{aligned} & \left( {销售量} \right)_{t} = \left[ {\left( {市场规模} \right) \times \left( {1 + 市场增长率} \right)^{t} } \right] \times \left( {市场份额} \right) \\ & 息税前利润 = \left( {销售量} \right)_{t} \times \left( {销售价格 - 运营成本} \right) - \left( {固定成本} \right) \\ \end{aligned} $$

$$ \begin{aligned} & \left( {现金流} \right)_{t} = 息税前利润 _{t} \times \left( {1 - 税率} \right) \\ & 净现值 = \mathop \sum \limits_{t = 1}^{N} \frac{{\left( {现金流} \right)_{t} }}{{\left( {1 + 折现率} \right)^{t} }} - I_{0} \\ \end{aligned} $$

其中 *t* 代表第 *t* 年，*N* 代表使用年限。

每次模拟的现金流结果列于表 19.10 中，每期的现金流单独显示。现在，我们将讨论第一次模拟的现金流是如何计算的。例如，前三期的现金流分别为 2,034,382.33、2,116,529.56 和 2,201,525.23。2,034,382.335 可按如下方式计算：

$$ \begin{aligned} \left( {销售量} \right)_{1} & = \left[ {\left( {市场规模} \right) \times \left( {1 + 市场增长率} \right)^{t} } \right] \times \left( {市场份额} \right) \\ & = \left[ {\left( {2{,}695{,}000} \right) \times \left( {1 + 0.036} \right)} \right] \times \left( {13.75\% } \right) = 383{,}902.75 \\ \end{aligned} $$

$$ 息税前利润 _{1} = \left( {383{,}902.75} \right) \times \left( {54.6 - 44.7} \right) - \left( {410{,}000} \right) = 3{,}390{,}637.22 $$

$$ \left( {现金流} \right)_{1} = 3{,}390{,}637.22 \times \left( {1 - 40\% } \right) = 2{,}034{,}382.33 $$

$$ \begin{aligned} \left( {销售量} \right)_{2} & = \left[ {\left( {市场规模} \right) \times \left( {1 + 市场增长率} \right)^{t} } \right] \times \left( {市场份额} \right) \\ & = \left[ {\left( {2{,}695{,}000} \right) \times \left( {1 + 0.036} \right)^{2} } \right] \times \left( {13.75\% } \right) = 397{,}732.249 \\ 息税前利润 _{2} & = \left( {397{,}732.249} \right) \times \left( {54.6 - 44.7} \right) - \left( {410{,}000} \right) = 3{,}527{,}549.27 \\ \end{aligned} $$

$$ \left( {现金流} \right)_{2} = 3{,}527{,}549.27 \times \left( {1 - 40\% } \right) = 2{,}116{,}529.56 $$

$$ \begin{aligned} \left( {销售量} \right)_{3} & = \left[ {\left( {市场规模} \right) \times \left( {1 + 市场增长率} \right)^{t} } \right] \times \left( {市场份额} \right) \\ & = \left[ {\left( {2{,}695{,}000} \right) \times \left( {1 + 0.036} \right)^{3} } \right] \times \left( {13.75\% } \right) = 412{,}041.285 \\ \end{aligned} $$

$$ 息税前利润 _{3} = \left( {412{,}041.285} \right) \times \left( {54.6 - 44.7} \right) - \left( {410{,}000} \right) = 3{,}669{,}208.72 $$

$$ \left( {现金流} \right)_{3} = 3{,}669{,}208.72 \times \left( {1 - 40\% } \right) = 2{,}201{,}525.23 $$

表 19.10

每次模拟的现金流估算

| 期数 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2,034,382.335 | 3,368,605.531 | 4,260,506.327 | 2,376,645.064 | 4,549,425.961 | 1,841,398.655 |
| 2 | 2,116,529.563 | 3,406,999.889 | 4,402,631.377 | 2,380,653.731 | 4,650,608.707 | 1,927,975.899 |
| 3 | 2,201,525.239 | 3,445,797.388 | 4,549,233.365 | 2,384,668.412 | 4,753,916.289 | 2,018,146.099 |
| 4 | 2,289,636.147 | 3,485,002.261 | 4,700,453.316 | 2,388,689.114 | 4,859,393.331 | 2,112,058.362 |
| 5 | 2,380,919.049 | 3,524,618.785 | 4,856,436.695 | 2,392,715.848 | 4,967,085.391 | 2,209,867.984 |
| 6 |   | 3,564,651.282 | 5,017,333.551 | 2,396,748.622 | 5,077,038.985 |   |
| 7 |   | 3,605,104.120 | 5,183,298.658 |   | 5,189,301.603 |   |
| 8 |   | 3,645,981.714 |   |   | 5,303,921,737 |   |
| 9 |   |   |   |   |   |   |

| 期数 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- |
| 1 | 1,820,837.760 | 4,344,679.668 | 439,076.864 | 2,097,642.448 |
| 2 | 1,919,614.735 | 4,383,680.045 | 464,802.893 | 2,127,282.979 |
| 3 | 2,023,034.228 | 4,423,011.926 | 491,442.196 | 2,157,294.016 |
| 4 | 2,131,314.436 | 4,502,681.491 | 519,027.194 | 2,187,680.191 |
| 5 | 2,244.683.815 | 4,502,681.491 | 547,591.459 | 2,218,446.194 |
| 6 | 2,363,381.554 | 4,543,024.884 | 577,169.756 |   |
| 7 | 2,487,658.087 | 4,583,711.195 | 607,798.082 |   |
| 8 |   |   | 639,513.714 |   |
| 9 |   |   | 672,355.251 |   |

*来源* 转载自 Lee and Lee (2017, p. 686)

*注* 净现值列于表 19.8 中




在表 19.10 中，对于第一、第六和第十次模拟，我们计算了五个时期的现金流。对于第二和第五次模拟，我们计算了八个时期的现金流。对于第三、第七和第八次模拟，我们计算了七个时期的现金流。对于第四次模拟，我们计算了六个时期的现金流。最后，对于第九次模拟，我们计算了九个时期的现金流。

每次模拟的净现值（NPV）均基于表 19.9 中列出的输入值给出。根据这些净现值数据，我们可以计算出平均净现值和标准差，进而分析该项目的风险与回报特征。如我们所见，该项目的净现值范围可从负 600 万美元到正 1500 万美元不等，具体取决于可能发生的随机事件组合。平均净现值为 4,194,647.409 美元，标准差为 6,618,476.469 美元。这表明净现值大于 0 的概率为 70%。此外，我们可以利用该平均净现值及其标准差来计算净现值的区间估计。换言之，通过模拟分析，我们可以获得净现值的区间估计，这在统计分布法和决策树法中均有应用。

此外，如果我们改变随机变量的范围或分布，就可以进行敏感性分析，以研究输入因素变化对投资项目风险和回报的影响。

同时，通过敏感性分析，我们本质上分解了项目实施过程中涉及的不确定性，从而明确决策者在预测时应主要关注哪些对分析至关重要的变量。从模拟分析中获得的信息，有助于决策者更准确地评估高风险资本投资。

## 19.8 总结

第 19.3、19.4 和 19.5 节探讨了与确定性条件下资本预算决策相关的重要概念和方法。在探讨替代性资本预算方法之前，我们讨论了现金流估算方法。本章还讨论了基于线性规划的资本配给决策。

在本章中，我们还讨论了不确定性以及如何在不确定条件下进行资本预算决策。介绍了两种处理不确定性的方法：统计分布法和模拟法。每种方法都基于净现值法，因此理论上使用任何一种方法都应得出相似的结果。然而，在实践中，所采用的方法将取决于信息的可获得性及其可靠性。

脚注 12© 作者，经 Springer Nature Switzerland AG 2023 独家许可。J. Lee 等著。《Excel VBA、Python 与 R 精要》[`doi.org/10.1007/978-3-031-14283-3_20`](https://doi.org/10.1007/978-3-031-14283-3_20)

# 20. 财务分析、规划与预测

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )(1)Center for PBBEF Research, Morris Plains, NJ, USA(2)National Tsing Hua University, Hsinchu, Taiwan(3)College of Finance, Takming University of Science and Technology, Taipei City, Taiwan(4)Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USAJohn Lee (Corresponding author)Email: johnleeexcelvba@gmail.comJow-Ran ChangEmail: jrchang@mx.nthu.edu.twLie-Jane KaoEmail: ljkao@gs.takming.edu.twCheng-Few LeeEmail: cflee@business.rutgers.edu

## 20.1 引言

本章涵盖替代性财务规划模型及其在财务分析和决策中的应用。本章采用的方法为学生提供了一个将信息（会计、市场和经济学）、理论（经典理论、M&M 理论、CAPM 和 OPM）以及方法论（回归分析和线性规划）相结合的机会。

我们首先在第 20.2 节介绍财务规划与分析的流程。随后在第 20.3 节讨论 Warren 和 Shelton 的代数联立方程规划模型。第 20.4 节涵盖线性规划（LP）在财务规划与分析中的应用，第 20.5 节讨论计量经济学方法在财务规划与分析中的应用，第 20.6 节则阐述敏感性分析的重要性及其在 Warren 和 Shelton 财务规划模型中的应用。最后，第 20.7 节对本章进行总结。附录 20.1 展示了单纯形法在资本配给决策中的应用。附录 20.2 描述了用于预测强生公司财务报表和股价的参数输入。附录 20.3 展示了如何使用 Excel 实施 FinPlan 程序的流程。

## 20.2 财务规划与分析流程

在讨论各种财务规划模型之前，我们必须首先确保理解财务规划流程的全部内容。否则，我们可能会将财务规划狭隘地定义为仅仅是数据收集和运行计算机程序。实际上，财务规划涉及一个*过程*，即分析替代性的股利、融资和投资策略，预测其在各种经济环境下的结果和影响，然后决定承担多少风险以及追求哪些项目。因此，财务规划模型仅仅是改进预测以及帮助管理者更好地理解股利、融资和投资决策之间相互作用的工具。

更正式地，我们可以将财务规划流程概述如下：

1.  *利用*现有的经济、法律、会计、市场营销和公司政策信息。
2.  *分析*公司可选择的股利、融资和投资方案之间的相互作用。
3.  *预测*当前决策的未来后果，以避免意外事件，并有助于理解当前与未来决策之间的相互作用。
4.  *决定*公司应实施哪些方案，其明确纲要包含在财务计划中。
5.  *评估*这些决策实施后，对照财务计划中设定的目标所产生的后续结果。



那么，财务规划模型在其中扮演什么角色呢？要阐明其在此过程中的作用，请参阅图 20.1，该图展示了财务规划模型的流程图。模型的输入是经济和会计信息（在第 2 章讨论）以及市场和政策信息（在第 3、4、5、6、7、8、9、10、11、12、13、14、15、16、17、18、19 和 20 章讨论）。三种可选的财务规划、分析和预测模型是：(1) 代数联立方程模型，(2) 线性规划模型，以及 (3) 计量经济学模型。财务规划和预测模型的输出是预计财务报表、预测的每股收益（PPS）、每股收益（EPS）和每股股息（DPS）、新发行的股权以及新发行的债务。本质上，该模型的好处在于能够高效且有效地处理信息分析及其与规划过程中未来结果预测的相互作用。

![图 20.1](img/505482_2_En_20_Fig1_HTML.png)

**图 20.1**

财务规划和预测模型的输入、模型和输出

因此，财务规划模型有效地提高了财务经理在决策过程中所使用信息的深度和广度。此外，在最终计划实施之前，评估后续业绩与财务计划的吻合程度，可为未来的规划行动提供额外的输入。

任何财务规划模型价值的关键在于其如何被构建和设计。也就是说，模型输出的可信度取决于其基础假设和所依据的特定财务理论，以及其对财务规划者的易用性。由于其对财务规划过程以及进而对公司未来的潜在重大影响，必须谨慎选择要使用的特定财务规划模型。具体来说，我们可以指出，一个有用的财务规划模型应具备以下特征：

1.  模型的结果和假设应具有可信度。
2.  模型应具有灵活性，以便能够适应和扩展以满足各种情况。
3.  模型应在技术或性能意义上改进当前实践。
4.  模型的输入和输出应易于用户理解，无需大量额外的知识或培训。
5.  模型应考虑相互关联的投资、融资、股息和生产决策及其对公司市场价值的影响。
6.  模型应对用户来说相当简单，无需非财务人员的广泛干预和繁琐的输入公式化。

基于这些指导原则，我们现在介绍并讨论联立方程、线性规划和计量经济学财务规划模型，这些模型可用于财务规划和分析。

## 20.3 用于财务规划和分析的代数联立方程方法

在本节中，我们将介绍 Warren 和 Shelton（1971）的财务规划方法，该方法基于*联立方程*概念。该模型名为`FINPLAN`，处理的是整体公司财务规划，而不仅仅是规划的某些方面，例如资本预算。`FINPLAN`模型的目标不是优化任何事物，而是作为向决策者提供相关信息的工具。该规划模型的优势之一，除了其构建方式外，还在于它允许用户模拟改变关于销售、运营比率、市盈率、留存率和债务权益比等变量的假设所产生的财务影响。

利用联立方程结构来表示公司的投资、融资、生产和股息政策的优势在于，增强了这些决策领域之间相互作用的能力。Warren 和 Shelton（WS）模型是一个包含 20 个方程的系统，列于表 20.1 中。这些方程被划分为与销售、投资、融资和每股（投资者回报）数据相对应的不同子组。描述这些方程相互关系的流程图如图 20.2 所示。

**表 20.1**

WS 模型

| 第 1 部分——生成第 *t* 期的销售额和息税前利润。 |
| :--- |
| (1) ![$${\text{ SALES }}_{t} = {\text{ SALES }}_{t - l} \left( {1 + {\text{ GSALS }}_{t} } \right)$$](img/505482_2_En_20_Chapter_TeX_IEq1.png) |
| (2) ![$$EBIT_{t} = REBIT_{t} SALES_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq2.png) |
| **第 2 部分——生成第 *t* 期所需的总资产** |
| (3) ![$$CA_{t} = RCA_{t} SALES_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq3.png) |
| (4) ![$$FA_{t} = RFA_{t} SALES_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq4.png) |
| (5) ![$$A_{t} = CA_{t} + FA_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq5.png) |
| **第 3 部分——为期望的资产水平融资** |
| (6) ![$$CL_{t} = RCL_{t} SALES_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq6.png) |
| (7) ![$$NF_{t} = \left( {A_{t} - CL_{t} - PFDSK_{t} } \right) - \left( {L_{t - 1} - LR_{t} } \right)$$](img/505482_2_En_20_Chapter_TeX_IEq7.png) ![$$- S_{t - 1} - R_{t - 1} - b_{r}$$](img/505482_2_En_20_Chapter_TeX_IEq8.png) ![$$\left\{ {(1 - T_{t} )\left[ {EBIT_{t} - i_{t - 1} \left( {L_{t - 1} - LR_{t} } \right)} \right] - PFDIV_{t} } \right\}$$](images/505482_2_En_20_Chapter/505482_2_En_20_Chapter_TeX_IEq9.png) |
| (8) ![$$NF_{t} + b_{t} \left( {1 - T_{t} } \right)\left[ {l^{e}_{t} NL_{t} + U^{l}_{t} NL_{t} } \right] = NL_{t} + NS_{t}$$](images/505482_2_En_20_Chapter/505482_2_En_20_Chapter_TeX_IEq10.png) |
| (9) ![$$L_{t} = L_{t - 1} - LR_{t} + NL_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq11.png) |
| (10) ![$$S_{t} = S_{t - 1} + NS_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq12.png) |
| (11) ![$$R_{t} = R_{t - 1} + b_{t} \left\{ {\left( {1 - T_{t} } \right)\left[ {EBIT_{t} - i_{t} L_{t} - U^{l}_{t} NL_{t} } \right] - PFDIV_{t} } \right\}$$](images/505482_2_En_20_Chapter/505482_2_En_20_Chapter_TeX_IEq13.png) |
| (12) ![$$i_{t} = i_{t - 1} \left( {\frac{{L_{t - 1} - LR_{t} }}{{L_{t} }}} \right) + i^{e} \frac{{NL_{t} }}{{L_{t} }}$$](img/505482_2_En_20_Chapter_TeX_IEq14.png) |
| (13) ![$$\frac{{L_{t} }}{{S_{t} + R_{t} }} = K_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq15.png) |
| **第 4 部分——生成第 *t* 期的每股数据** |
| (14) ![$$EAFCD_{t} = \left( {1 - T_{t} } \right)\left[ {EBIT_{t} - i_{t} L_{t} - U^{l}_{t} NL_{t} } \right] - PFDIV_{t}$$](images/505482_2_En_20_Chapter/505482_2_En_20_Chapter_TeX_IEq16.png) |
| (15) ![$$CMDIV_{t} = \left( {1 - b_{t} } \right)EAFCD_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq17.png) |
| (16) ![$$NUMCS^{t} = NUMCS_{t - 1} + NEWCS_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq18.png) |
| (17) ![$$NEWCS_{t} = \frac{{NS_{t} }}{{\left( {1 - U_{t}^{s} } \right)P_{t} }}$$](img/505482_2_En_20_Chapter_TeX_IEq19.png) |
| (18) ![$$P_{t} = m_{t} EPS_{t}$$](img/505482_2_En_20_Chapter_TeX_IEq20.png) |
| (19) ![$$EPS_{t} = \frac{{EAFCD_{t} }}{{NUMCS_{t} }}$$](img/505482_2_En_20_Chapter_TeX_IEq21.png) |
| (20) ![$$DPS_{t} = \frac{{CMDIV_{t} }}{{NUMCS_{t} }}$$](img/505482_2_En_20_Chapter_TeX_IEq22.png) |

*来源* 改编自 Warren 和 Shelton (1971)



上述系统由 20 个方程和 20 个未知数组成，是“完整的”。未知数及其定义，连同管理层需要提供的参数（输入），均列于下表中。

![](img/505482_2_En_20_Fig2_HTML.png)

图 20.2

简化财务规划模型流程图

投资、融资和股利相互作用的关键概念，如第 13 章所述，是`FINPLAN`模型的基础，我们现在将详细探讨该模型。首先，我们讨论模型的输入；其次，我们深入研究模型中各方程的相互作用；第三，我们查看`FINPLAN`模型的输出。

模型的输入如表 20.2B 所示。`WS`模型的驱动力是销售增长估计值（`GSALS`^(`t`)）。表 20.1 中的方程(20.1)表明，`t`期的销售额是上一期销售额乘以`t`期销售增长率的乘积。然后，如表 20.1 中的方程(2)所示，通过将`EBIT`表示为销售额的百分比来推导`EBIT`。接着，通过使用`CA/SALES`和`FA/SALES`比率，在表中的方程 3 和 4 中推导出流动资产和固定资产。`CA`和`FA`之和即为该期的总资产。

表 20.2

未知数列表及管理层提供的参数列表

| *A. 未知数* |
| --- |
| 1. `SALES[t]` | 销售额 |
| 2. `CA[t]` | 流动资产 |
| 3. `FA[t]` | 固定资产 |
| 4. `A[t]` | 总资产 |
| 5. `CL[t]` | 流动负债 |
| 6. `NF[t]` | 所需资金 |
| 7. `EBIT[t]` | 息税前利润 |
| 8. `NL[t]` | 新增债务 |
| 9. `NS[t]` | 新增股票 |
| 10. `L[t]` | 总债务 |
| 11. `S[t]` | 普通股 |
| 12. `R[t]` | 留存收益 |
| 13. `I[t]` | 债务利率 |
| 14. `EAFCD[t]` | 可用于普通股股利的收益 |
| 15. `CMDIV[t]` | 普通股股利 |
| 16. `NUMCS[t]` | 流通在外普通股股数 |
| 17. `NEWCS[t]` | 新发行普通股 |
| 18. `P[t]` | 每股价格 |
| 19. `EPS[t]` | 每股收益 |
| 20. `DPS[t]` | 每股股利 |
| *B. 管理层提供* |
| 21. `SALES[t-1]` | 上期销售额 |
| 22. `GSALS[t]` | 可持续增长率 |
| 23. `RCA[t]` | 流动资产占销售额百分比 |
| 24. `RFA[t]` | 固定资产占销售额百分比 |
| 25. `RCL[t]` | 流动负债占销售额百分比 |
| 26. `PFDSK[t]` | 优先股 |
| 27. `PFDIV[t]` | 优先股股利 |
| 28. `L[t-1]` | 上期债务 |
| 29. `LR[t]` | 债务偿还 |
| 30. `S[t-1]` | 上期普通股 |
| 31. `R[t-1]` | 上期留存收益 |
| 32. `b[t]` | 留存比率 |
| 33. `T[t]` | 平均税率 |
| 34. `i[t-1]` | 上期平均利率 |
| 35. `i^(e)[t]` | 新债务的预期利率 |
| 36. `REBIT[t]` | 营业收入占销售额百分比 |
| 37. `U¹[t]` | 债务承销成本 |
| 38. `U^(s)[t]` | 股权承销成本 |
| 39. `K[t]` | 债务与权益比率 |
| 40. `NUMSCS[t-1]` | 上期流通在外普通股股数 |
| 41. `m[t]` | 市盈率 |

*来源* 改编自 Warren 和 Shelton (1971)

资产所需资金的融资在表的第 3 节中进行。在方程 6 中，`t`期的流动负债由`CL/SALES`比率乘以`SALES`得出。方程 20.7 表示所需资金（`NF`^(`t`)）。`FINPLAN`假设优先股金额在规划期内保持不变。在确定所需资金及其来源时，`FINPLAN`使用资金来源与运用的会计恒等式。例如，方程 20.7 表明，`t`期的资产是公司融资需求的基础。如前一方程所确定的流动负债是资金来源之一，因此从资产水平中减去。如上所述，优先股是常数，因此也必须减去。在方程 20.7 的第一项（`A[t] – CL[t] – PFDSK[t]`）之后，我们得到必须来自内部来源（留存收益和运营）和长期外部来源（债务和股票发行）的融资。第二括号中的项（`L[t – 1] – LR[t]`）考虑了`t`期偿还后剩余的未偿旧债务。然后减去现有股票和留存收益提供的资金。最后一项是`t`期运营提供的资金。

一旦确定了运营所需资金，方程 8 规定，在考虑承销成本和新债务的额外利息成本后，新资金将来自长期债务和新股票发行。方程 20.9 和 20.10 只是更新了新发行的债务和权益账户。方程 20.11 更新了留存收益账户，以反映`t`期运营中可供普通股股东使用的收益部分。具体来说，`b^t`是`t`期的留存比率，`(1 – T ^t)`是税后百分比，乘以该期扣除新旧债务利息成本后的收益。由于必须先支付优先股股东，因此必须从可供普通股股东使用的资金中减去优先股股利。方程 20.12 计算公司债务的新加权平均利率。方程 20.13 是`t`期的新债务与权益比率。

表 20.1 的第 4 节适用于普通股股东；特别是股利和市场价值。方程 14 代表可用于普通股股利的收益，即公司的税后收益。相应地，方程 15 计算应支付给普通股股东的收益。方程 16 更新了新发行的普通股股数。

如方程 17 所示，新普通股股数由新股票发行总额除以扣除发行成本后的股票价格决定。方程 18 通过使用股票购买的市盈率（`m`^(`t`)）确定股票价格。方程 19 通过将可供普通股股东使用的收益除以流通在外普通股股数来确定`EPS`。方程 20 以类似方式确定股利。

表 20.3、20.4 和 20.5 说明了埃克森公司必要的输入变量设置以及预计资产负债表和损益表的输出结果。如前所述，`WS`方程组需要参数输入值，本例中列于表 20.3。第一列代表输入值，第二列对应变量编号。第三列和第四列涉及所需规划期的起始期和结束期。

表 20.3

`FINPLAN` 输入

| | 数据值 | 变量编号 | 起始期 | 结束期 |
| --- | --- | --- | --- | --- |
| 要模拟的年数 | 4 | 1 | 0 | 0 |
| t-1 = 2016 年的净销售额 | 71,890 | 2 | 0 | 0 |
| `SALES`增长率 | 0.1267 | 3 | 1 | 4 |




## 财务预测模型输入参数

| 流动资产占销售额百分比 | 0.9046 | 4 | 1 | 4 |
| --- | --- | --- | --- | --- |
| 固定资产占销售额百分比 | 1.0596 | 5 | 1 | 4 |
| 流动负债占销售额百分比 | 0.3656 | 6 | 1 | 4 |
| 优先股 | 0 | 7 | 1 | 4 |
| 优先股股息 | 0 | 8 | 1 | 4 |
| 2016 年长期债务 | 22,442 | 9 | 0 | 0 |
| 长期债务偿还（减少） | 2223 | 10 | 1 | 4 |
| 2016 年普通股 | 3120 | 11 | 0 | 0 |
| 2016 年留存收益 | 110,551 | 12 | 0 | 0 |
| 留存收益率 | 0.4788 | 13 | 1 | 4 |
| 平均税率（所得税/税前收入） | 0.18 | 14 | 1 | 4 |
| 2016 年平均利率 | 0.0332 | 15 | 0 | 0 |
| 新债务的预期利率 | 0.0368 | 16 | 1 | 4 |
| 营业收入占销售额百分比 | 0.2872 | 17 | 1 | 4 |
| 债务承销成本 | 0.02 | 18 | 1 | 4 |
| 股权承销成本 | 0.01 | 19 | 1 | 4 |
| 长期债务与股权比率 | 0.3187 | 20 | 1 | 4 |
| 流通在外普通股股数 | 2737.3 | 21 | 0 | 0 |
| 市盈率 | 19.075 | 22 | 1 | 4 |

#### 表 20.4：预计资产负债表（2016–2020）

|   | 2016 | 2017 | 2018 | 2019 | 2020 |
| --- | --- | --- | --- | --- | --- |
| *资产* | | | | | |
| 流动资产 | 0.00 | 73,271.6 | 82,555.56 | 93,015.84 | 104,801.5 |
| 固定资产 | 0.00 | 85,826.43 | 96,701.16 | 108,953.8 | 122,758.9 |
| 总资产 | 0.00 | 159,098 | 179,256.7 | 201,969.6 | 227,560.4 |
| *负债与净资产* | | | | | |
| 流动负债 | 0.00 | 29,613.2 | 33,365.37 | 37,592.96 | 42,356.21 |
| 长期债务 | 22,442.00 | 31,293.56 | 35,258.64 | 39,726.12 | 44,759.66 |
| 优先股 | 0.00 | 0 | 0 | 0 | 0 |
| 普通股 | 3120.00 | −21,298.1 | −18,972.8 | −16,350.1 | −13,392.6 |
| 留存收益 | 110,551.00 | 119,489.3 | 129,605.5 | 141,000.6 | 153,837.1 |
| 总负债与净资产 | 0.00 | 159,098 | 179,256.7 | 201,969.6 | 227,560.4 |
| 计算的债务/股权比 | 0.0000 | 0.3187 | 0.3187 | 0.3187 | 0.3187 |
| 总债务利率 | 0.0332 | 0.034474 | 0.034882 | 0.035205 | 0.035464 |
| *每股数据* | | | | | |
| 收益 | 0.0000 | 7.292306 | 8.205176 | 9.188508 | 10.29033 |
| 股息 | 0.0000 | 3.80075 | 4.276538 | 4.78905 | 5.363322 |
| 股价 | 0.0000 | 139.1007 | 156.5137 | 175.2708 | 196.2881 |

#### 表 20.5：预计利润表（2016–2020）

|   | 2016 | 2017 | 2018 | 2019 | 2020 |
| --- | --- | --- | --- | --- | --- |
| 销售额 | 71,890.00 | 80,998.90 | 91,261.94 | 102,825.38 | 115,853.98 |
| 营业收入 | 0.00 | 23,262.88 | 26,210.43 | 29,531.45 | 33,273.26 |
| 利息费用 | 0.00 | 1078.81 | 1229.90 | 1398.57 | 1587.35 |
| 债务承销佣金 | 0.00 | 221.49 | 123.76 | 133.81 | 145.13 |
| 税前收入 | 0.00 | 21,962.58 | 24,856.77 | 27,999.07 | 31,540.79 |
| 税金 | 0.00 | 3953.26 | 4474.22 | 5039.83 | 5677.34 |
| 净利润 | 0.00 | 18,009.31 | 20,382.55 | 22,959.24 | 25,863.44 |
| 优先股股息 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 可用于普通股股息 | 0.00 | 18,009.31 | 20,382.55 | 22,959.24 | 25,863.44 |
| 普通股股息 | 0.00 | 9386.45 | 10,623.39 | 11,966.36 | 13,480.03 |
| 债务偿还 | 0.00 | 2223.00 | 2223.00 | 2223.00 | 2223.00 |
| 投资所需实际资金 | 0.00 | −13,028.02 | 8870.34 | 9715.43 | 10,667.10 |

从表 20.4 和 20.5 中，你可以看到 FINPLAN 模型生成的信息类型。以 2016 年为基准年，模型为公司在 2017–2020 年期间预测了规划信息。基于模型的构建、其基本假设和输入数据，WS 模型揭示了以下内容：

1.  需要进行的投资金额
2.  如何为这项投资融资
3.  需要支付的股息金额
4.  替代政策如何影响公司的市场价值

更重要的是，正如我们将在本章后面探讨的，这个模型的最大价值（特别是对于 FINPLAN）来自于可以进行的敏感性分析。也就是说，通过改变一个或多个输入参数，财务经理可以更好地理解他或她的决策如何相互作用，以及它们将如何影响公司的未来。（敏感性分析将在本章后面更详细地讨论。）

我们已经展示了如何使用 Excel 来求解表 20.1 中呈现的 20 个联立方程组，结果展示在表 20.4 和表 20.5 中。现在，我们将讨论如何使用表 20.3 中的数据来计算 2017 年第 1、2、3 和 4 部分的未知变量。

### 第 1 部分：计算时期 *t* 的销售额和息税前利润

1.  销售额计算：
    ```
    Sales_t = Sales_{t-1} * (1 + GSALS_t)
            = 71,890 * 1.1267
            = 80,998.46
    ```

2.  息税前利润计算：
    ```
    EBIT_t = REBIT_{t-1} * Sales_t
           = 0.2872 * 80998.463
           = 23,262.76
    ```

### 第 2 部分：计算时期 *t* 所需的总资产

3.  流动资产计算：
    ```
    CA_t = RCA_{t-1} * Sales_t
         = 0.9046 * 80998.463
         = 73,271.21
    ```

4.  固定资产计算：
    ```
    FA_t = RFA_{t-1} * Sales_t
         = 1.0596 * 80998.463
         = 85,825.97
    ```

5.  总资产计算：
    ```
    A_t = CA_t + FA_t
        = 73271.21 + 85825.97
        = 159,097.18
    ```

### 第 3 部分：为期望的资产水平融资

6.  流动负债计算：
    ```
    CL_t = RCL_{t-1} * Sales_t
         = 0.3656 * 80998.463
         = 29,613.00
    ```

7.  净融资需求计算：
    ```
    NF_t = (A_t - CL_t - PFDSK_t) - (L_{t-1} - LR_t) - S_{t-1} - R_{t-1} - b_t * {(1 - T_t) * [EBIT_t - i_{t-1} * (L_{t-1} - LR_t) - PFDIV_t]}
         = (159097.181 - 29,613.00 - 0) - (22,442 - 2,223) - 3,120.0 - 110,551 - 0.4788 * {(1 - 0.18) * [23262.76 - 0.0332 * (22,442 - 2,223)] - 0}
         = -13,275.64
    ```

12. 总债务利息计算：
    ```
    i_t * L_t = i_{t-1} * (L_{t-1} - LR_t) + i_{t-1}^{e_t} * NL_t
              = 0.0332 * (22,442 - 2,223) + 0.0368 * NL_t
              = 671.2708 + 0.0368 * NL_t
    ```

8.  融资平衡方程：
    ```
    NF_t + b_t * (1 - T) * [i_{t-1} * NL_t + U_t^{L_t} * NL_t] = NL_t + NS_t
    -13275.64 + 0.4788 * (1 - 0.18) * (0.0332 * NL_t + 0.02 * NL_t) = NL_t + NS_t
    -13275.64 + 0.02089 * NL_t = NL_t + NS_t
    ```

    (a) 整理得：
    ```
    NS_t + 0.97911 * NL_t = -24,337.4104
    ```





## 5. 9.

$$L_{t} = L_{t - 1} - LR_{t} + NL_{t}$$

### (b)

$$\begin{gathered} L_{t} = 22,442 - 2223 + NL_{t} \hfill \\ L_{t} - NL_{t} = 20,219 \hfill \\ \end{gathered}$$

## 6. 10.

$$S_{t} = S_{t - 1} + NS_{t}$$

### (c)

$$- NS_{t} + S_{t} = 3,120.0$$

## 7. 11.

$$\begin{aligned} R_{t} & = R_{t - 1} + b_{t} \left\{ {\left( {1 - T_{t} } \right)\left[ {EBIT_{t} - i_{t} L_{t} - U^{L}_{t} NL_{t} } \right] - PFDIV_{t} } \right\} \\ & = 110,551 + 0.4778 \times \left\{ {(1 - 0.18) \times \left[ {23,262.76 - i_{t} L_{t} - 0.02 \times NL_{t} } \right] - 0} \right\} \\ \end{aligned}$$

将 (12) 代入 (11)

$$ \begin{aligned} R_{t} & = 110,551 + 0.4778 \times \left\{ {0.82\left[ {23,262.76 - \left( {671.2708 + 0.0368 \times NL_{t} } \right) - 0.02 \times NL_{t} } \right]} \right\} \\ & = 119,420.7796 - 0.0223NL_{t} \\ \end{aligned} $$

### (d)

$$119,420.7796 = R_{t} + 0.0223NL_{t}$$

## 8. 13.

$$\begin{gathered} L_{t} = \left( {S_{t} + R_{t} } \right)K_{t} \hfill \\ L_{t} = 0.3187S_{t} + 0.3187R_{t} \hfill \\ \end{gathered}$$

### (e)

$$L_{t} - 0.3187S_{t} - 0.3187R_{t} = 0$$

$$ \begin{gathered} ({\text{b}}) - ({\text{e}}) = ({\text{f}}) \hfill \\ \quad 20,219 = 0.3187S_{t} + 0.3187R_{t} - NL_{t} \hfill \\ \end{gathered} $$

$$ \begin{gathered} ({\text{f}}) - 0.3187({\text{c}}) = ({\text{g}}) \hfill \\ \quad 19,224.656 = 0.3187NS_{t} - NL_{t} + 0.3187R_{t} \hfill \\ \end{gathered} $$

$$ \begin{gathered} ({\text{g}}) - 0.3187( {\text{d}}) = ({\text{h}}) \hfill \\ - {\text{NL}}_{{\text{t}}} + 0.3187{\text{NS}}_{{\text{t}}} - 0.0071{\text{NL}}_{{\text{t}}} = - 18834.74646 \hfill \\ - 18834.74646 = 0.3187NS_{t} - 1.0071NL_{t} \hfill \\ \end{gathered} $$

$$ \begin{gathered} ({\text{h}}) - 0.3187({\text{a}}) = ({\text{i}}) \hfill \\ - 1.0071N_{t} - 0.3120NL_{t} = - 14603.81 \hfill \\ NL_{t} = - 14603.81/1.31915 = 11070.62 \hfill \\ \end{gathered} $$

将 `NL[t]` 代入 (a)

`NS[t]` = −24114.98745

将 `NL[t]` 代入 (b)

`L[t]` = 31289.62094

将 `NS[t]` 代入 (c)

`S[t]` = −20994.98745

将 `NL[t]` 代入 (d)

`R[t]` = 119173.9047

将 `NL[t]L[t]` 代入 (12)…

`i[t]` = 0.03447

## 第 4 节：生成时期 *t* 的每股数据

## 9. 14.

$$\begin{aligned} EAFCD_{t} & = \left( {1 - T_{t} } \right)\left( {EBIT_{t} - i_{t} L_{t} - U^{L} tNL_{t} } \right) - PFDIV_{t} \\ & = (1 - 0.18) \times [23,262.75857 - 0.03447 \times 31289.62 - 0.02 \times (11070.62)] - 0 \\ & = 18009.49019 \\ \end{aligned}$$

## 10. 15.

$$\begin{aligned} CMDIV_{t} & = \left( {1 - b_{t} } \right)EAFCD_{t} \\ & = (1 - 0.4788)(18009.49019) \\ & = 9386.546287 \\ \end{aligned}$$

## 11. 16.

$$\begin{aligned} {\text{ NUMCS }}_{t} & = X_{1} = NUMCS_{t - 1} + NEWCS_{t} \\ & \quad X_{1} = 2737.3 + NEWCS_{t} \\ \end{aligned}$$

## 12. 17.

$$\begin{aligned} NEWCS_{t} & = X_{2} = NS_{t} /\left( {1 - U^{E} } \right)P_{t} \\ & \quad X_{1} = 2737.3 + {\text{ NEWCS }}_{t} \\ \end{aligned}$$

## 13. 18.

$$\begin{aligned} P_{t} & = X_{3} = m_{t} EPS_{t} \\ & \quad X_{3} = 19.075\left( {EPS_{t} } \right) \\ \end{aligned}$$

## 14. 19.

$$\begin{aligned} EPS_{t} & = X_{4} = EAFCD_{t} /NUMCS_{t} \\ & \quad X_{4} = 18009.49019/{\text{ NUMCS }}_{t} \\ \end{aligned}$$

## 15. 20.

$$\begin{aligned} DPS_{t} & = X_{5} = CMDIV_{t} /{\text{ NUMCS }}_{t} \\ & \quad X_{5} = 9386.546287/{\text{ NUMCS }}_{t} \\ \end{aligned}$$

(A) = 对于 (18) 和 (19)，我们得到 `X[3]` = 19.075(18009.49019)/`NUMCS[t]` = 343,531.0254/`X[1]`

将 (A) 代入方程 (17) 以计算 (B)

$$ \begin{gathered} ({\text{B}}) = X_{2} = - 24114.98745/\left[ {(1 - 0.01) \times 343,531.0254/X_{1} } \right] \hfill \\ ({\text{B}}) = X_{2} = - 0.0709X_{1} \hfill \\ \end{gathered} $$

将 (B) 代入方程 (16) 以计算 (C)

$$ \begin{gathered} {\text{ (C) }} = X_{1} = 2,737.3 - 0.0709X_{1} \hfill \\ {\text{ (C) }} = X_{1} = 2556.058882 = {\text{NUMCS}}_{{\text{t}}} \hfill \\ \end{gathered} $$

将 (C) 代入 (B)…

(B) = `X[2]` = −181.2411175=`NEWCS[t]`

根据方程 (19) 和 (20)，我们得到 `X[4]`、`X[5]`

$$ \begin{gathered} X_{4} = 7.04 = {\text{EPS}}_{{\text{t}}} \hfill \\ X_{5} = 3.67 = {\text{DPS}}_{{\text{t}}} \hfill \\ \end{gathered} $$

根据方程 (18)，我们得到 `X[3]`

`X[3]` = 134.40 = `P[t]`

现在我们总结 2017 年的预测变量如下：

*   销售额 = $80,998.46
*   流动资产 = $73,271.21
*   固定资产 = $85,825.97
*   总资产 = $159,097.18
*   应付账款 = $29,613.00
*   所需资金 = ($13,275.64)
*   息税前利润 = $23,262.76
*   新增债务 = $8393.78
*   新增股票 = ($24,114.99)
*   总债务 = $31,289.62094
*   普通股 = ($20,994.98745)
*   留存收益 = $119,173.9047
*   债务利率 = 3.43%
*   可用于普通股股利的收益 = $18,009.49019
*   普通股股利 = $9386.546287
*   流通在外普通股股数 = 2556.058882
*   新发行普通股 = (181.2411175)
*   每股价格 = $134.40
*   每股收益 = $7.04
*   每股股利 = $3.67

上述预测变量与表 20.4 和 20.5 中呈现的 2017 年数字几乎完全相同。

## 20.4 线性规划在财务规划与分析中的应用

在本节中，我们将讨论如何运用线性规划技术来 (i) 解决利润最大化问题，(ii) 执行资本配给问题，以及 (iii) 进行财务规划和预测。

财务规划的另一种方法是基于使用线性规划这一优化技术。使用线性规划进行财务规划时，决策者会建立一个目标函数，例如基于某种财务理论来最大化公司价值。因此，该模型在特定约束条件下（如最大允许的债务/权益比和股利支付率）优化此目标函数。

要将线性规划方法用于财务决策，必须按照以下三个步骤来构建问题：

1.  确定问题的可控决策变量。
2.  (内容在此结束)




定义需要最大化或最小化的目标，并用可控决策变量来表示该函数。通常，目标是最大化利润或最小化成本。

3.  3.

    定义约束条件，可以是决策变量的线性方程或不等式。

关于线性规划模型，有几点需要注意。代表决策变量的变量是可分的；也就是说，一个可行的解允许变量取值为½、¾等。如果这样的分数值不现实（即，你不能生产½个产品），那么可以使用一种称为*整数规划*的相关技术。^(³¹)

在本节中，我们将线性规划应用于利润最大化、资本配给以及财务规划和预测。

### 20.4.1 利润最大化

XYZ 是一家玩具制造商，生产三种类型的玩具：King Kobra (KK)、Pistol Pete (PP)和 Rock Coolies (RC)。要生产每种玩具，塑料部件必须先由机器成型，然后进行组装。每种玩具的机器加工时间和组装时间如表 20.6 所示。表 20.6

XYZ 玩具的生产信息

| 玩具 | 机器时间（小时） | 组装时间（小时） |

| --- | --- | --- |

| KK | 5 | 5 |

| PP | 4 | 3 |

| RC | 5 | 4 |

| 可用总小时数 | 150 | 100 |

每种玩具的可变成本、销售价格和利润贡献如表 20.7 所示。表 20.7

XYZ 玩具的财务信息

| 玩具 | 销售价格（美元/单位） | 可变成本（美元/单位） | 利润贡献（美元/单位） |

| --- | --- | --- | --- |

| KK | 11 | 10 | 1 |

| PP | 8 | 4 | 4 |

| RC | 8 | 5 | 3 |

XYZ 通过银行贷款为其运营提供资金。贷款契约要求 XYZ 维持 1 或更高的流动比率；否则，必须立即偿还全部贷款。XYZ 的资产负债表如表 20.8 所示。表 20.8

XYZ 玩具的资产负债表

| 资产 |   | 负债和权益 |   |

| --- | --- | --- | --- |

| 现金 | $100 | 银行贷款 | $130 |

| 有价证券 | 100 | 长期债务 | 300 |

| 应收账款 | 50 | 权益 | 70 |

| 厂房和设备 | 250$500 |   | $500 |

对于这个案例，目标函数是最大化每种产品的利润贡献。从表 20.7 中，我们看到每种产品的利润贡献为 KK = $1，PP = $4，RC = $3。我们可以将每单位的贡献乘以销售数量来确定公司的总营业收入。因此，目标函数是![$$ MAX P = X_{1} + 4X_{2} + 3X_{3} $$](img/505482_2_En_20_Chapter_TeX_Equ1.png)(20.1)其中 *X*[*1*]*, X*[*2*]*, X*[*3*] 分别是 KK、PP 和 RC 的生产数量。我们现在可以确定线性规划问题的约束条件。公司生产 KK、PP 和 RC 的能力取决于可用的机器时间和组装时间。使用表 20.6 中的信息，我们可以确定以下产能约束：![$$ 5X_{1} + 4X_{2} + 5X_{3} \le 150\,hours \left( {machine\,time\,constraint} \right) $$](img/505482_2_En_20_Chapter_TeX_Equ2.png)(20.2)![$$ 5X_{1} + 3X_{2} + 4X_{3} \le 100\,hours \left( {assembly\,time\,constraints} \right) $$](img/505482_2_En_20_Chapter_TeX_Equ3.png)(20.3)对 Pistol Petes (PP)和 Rock Coolies (RC)的生产数量也存在约束。公司的营销部门确定，PP 和 RC 的最大销售量为 10 单位；因此![$$ X_{2} + X_{3} \le 10\quad \quad \left( {marketing\,constraint} \right)\user2{ } $$](img/505482_2_En_20_Chapter_TeX_Equ4.png)(20.4)最后，必须满足要求流动比率大于 1 的银行契约。因此，![$$ \begin{gathered} \frac{{cash\,+\,marketable\,securities\,+ \frac{A}{R} - cost\,of\,production}}{bank loan} \ge 1 \hfill \\ \frac{{100 + 100 + 50 - 10X_{1} - 4X_{2} - 5X_{2} }}{130} \ge 1 \hfill \\ 10X_{1} + 4X_{2} + 5X_{3} \le 120 \left( {current\,ratio\,constraint} \right) \hfill \\ \end{gathered} $$](img/505482_2_En_20_Chapter_TeX_Equ5.png)(20.5)由于每种玩具的生产数量至少为 0，三个非负约束完成了问题的表述：![$$ X_{1} , X_{2} , X_{3} \ge 0 \quad \quad \left( {nonnegative\,constraint} \right) $$](img/505482_2_En_20_Chapter_TeX_Equ6.png)(20.6)结合目标函数和约束条件，得到![$$ MAX X_{1} + 4X_{2} + 3X_{3} $$](img/505482_2_En_20_Chapter_TeX_Equ7.png)(20.7)约束条件为 5*X*[*t*] + 4*X*[*2*] + 5*X*[*3*] ![$$\le$$](img/505482_2_En_20_Chapter_TeX_IEq48.png) 150; 5*X*[*1*] + 3*X*[*2*] + 4*X*[*3*] ![$$\le$$](img/505482_2_En_20_Chapter_TeX_IEq49.png) 100; *X*[*2*] + *X*[*3*] ![$$\le$$](img/505482_2_En_20_Chapter_TeX_IEq50.png) 10; 10*X*[*1*] + 4*X*[*2*] + 5*X*[*3*] ![$$\le$$](img/505482_2_En_20_Chapter_TeX_IEq51.png) 120; 以及 *X*[*1*] ![$$\ge$$](img/505482_2_En_20_Chapter_TeX_IEq52.png) 0, *X*[*2*] ![$$\ge$$](img/505482_2_En_20_Chapter_TeX_IEq53.png) 0, *X*[*3*] ![$$\ge$$](img/505482_2_En_20_Chapter_TeX_IEq54.png) 0。使用单纯形法求解这个线性规划问题，我们得到了表 20.9 中的三个单纯形表。表 1 展示了根据公式 20.7 推导出的目标函数和约束条件信息。由于有四种资源的约束，因此有四个松弛变量：*S*[*1*]*, S*[*2*]*, S*[*3*]*,* 和 *S*[*4*]。初始表意味着我们既不生产 KK，也不生产 PP 或 RC。因此，总利润为 0，这个结果不是最优的，因为所有目标系数都是正数。在第二个表中，公司生产了 10 单位的 PP，获得了 40 美元的利润。但这个结果也不是最优的，因为目标函数系数中有一个是正数。表 3 展示了最优情况，因为目标函数系数中没有一个是正数。（附录 20.1 以资本配给为例，介绍了确定表 1 以及求解表 2 和表 3 的方法和步骤。）表 20.9

求解公式 20.7 的单纯形法表格

| 表 1 |

| --- |

|   | 实际变量 | 松弛变量 |

|   | X[1] | X[2] | X[3] | S[1] | S[2] | S[3] | S[4] |   |

| S[1] | 5 | 4 | 5 | 1 | 0 | 0 | 0 | 150 |

| S[2] | 5 | 3 | 4 | 0 | 1 | 0 | 0 | 100 |

| S[3] | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 10 |

| S[4] | 10 | 4 | 5 | 0 | 0 | 0 | 1 | 120 |

| 目标函数系数 |

| 利润 | 1 | 4 | 3 | 0 | 0 | 0 | 0 | 0 |

| 总利润：0 |

| 表 2 |

|   | 实际变量 | 松弛变量 |

|   | X[1] | X[2] | X[3] | S[1] | S[2] | S[3] | S[4] |   |

| S[1] | 5 | 0 | 1 | 1 | 0 | −4 | 0 | 110 |

| S[2] | 5 | 0 | 1 | 0 | 1 | −3 | 0 | 70 |

| X[2] | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 10 |

| S[4] | 10 | 0 | 1 | 0 | 0 | −4 | 1 | 80 |

| 目标函数系数 |

| 利润 | 1 | 0 | −1 | 0 | 0 | −4 | 0 | −40 |

| 总利润：40 |

| 表 3 |

|   | 实际变量 | 松弛变量 |

|   | X[1] | X[2] | X[3] | S[1] | S[2] | S[3] | S[4] |   |

| S[1] | 0 | 0 | .5 | 1 | 0 | −2 | .5 | 70 |

| S[2] | 0 | 0 | .5 | 0 | 1 | −1 | .5 | 30 |

| X[2] | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 10 |

| X[1] | 1 | 0 | .1 | 0 | 0 | −0.4 | .1 | 8 |

| 目标函数系数 |

| 利润 | 0 | 0 | −1.1 | 0 | 0 | −3.6 | −.1 | −48 |

| 总利润：48 |



在表 3 中，变量`X[1]`和`X[2]`的解值位于最右侧一列。因此，`X[1]` = 8 单位，`X[2]` = 10 单位。由于`X[3]`未出现在最终解中，其值为 0。松弛变量表示 XYZ 公司未使用的资源量。例如，`S[1]` = 70 表示公司有 70 小时的闲置机器时间。生产 8 单位`X[1]`需要 40 小时，生产 10 单位`X[2]`需要 40 小时，因此我们总共使用了 80 小时的机器时间。这比公司可用的机器总时间少了 70 小时。`S[2]` = 30 表示还有额外的装配工时可用。`S[3]` = 0（未出现在解中）意味着生产 10 单位`X[2]` + `X[3]`的约束条件已得到满足。`S[4]` = 0 意味着当前的比例约束也已满足，并且融资，或者更准确地说，融资不足，正在限制生产量。如果公司能够改变银行贷款契约或增加可用资金，它将能够生产更多。在当前生产水平下，最大总利润贡献为 48 美元。

### 20.4.2 线性规划与资本配给

线性规划是一种数学技术，可用于在竞争性活动之间分配稀缺资源的问题中找到最优解。从数学上讲，线性规划最适合解决公司目标需最大化且限制公司行动的约束条件是所涉及决策变量的线性函数的问题。因此，使用线性规划作为财务决策工具的第一步，是将公司面临的问题建模为线性规划形式。构建规划模型涉及以下步骤。

首先，确定可控的决策变量。其次，定义要最大化或最小化的目标，并将该目标表述为可控决策变量的线性函数。在金融中，目标通常是最大化利润和市场价值或最小化生产成本。第三，必须定义约束条件，并将其表示为决策变量的线性方程（等式或不等式）。这通常涉及确定约束中涉及的稀缺资源的容量，然后推导出这些容量与决策变量之间的线性关系。

例如，假设`X[1]`、`X[2]`、…、`X[N]`代表产出数量。那么线性规划模型的一般形式为：

最大化（或最小化）
$$ Z = c_{1} X_{1} + c_{2} X_{2} + \ldots + c_{N} X_{N} $$
约束条件
$$ \begin{gathered} a_{11} X_{1} + a_{12} X_{2} + \cdots + a_{1N} X_{N} \le b_{1} \hfill \\ a_{21} X_{1} + a_{22} X_{2} + \cdots + a_{2N} X_{N} \le b_{2} \hfill \\ .\quad \quad \quad . \quad \quad \quad \quad \quad . \quad \quad .\quad \hfill \\ .\quad \quad \quad . \quad \quad \quad \quad \quad . \quad \quad .\quad \hfill \\ .\quad \quad \quad . \quad \quad \quad \quad \quad . \quad \quad .\quad \hfill \\ a_{M} X_{1} + a_{N2} X_{2} + \cdots + a_{MN} X_{N} \le b_{M} \hfill \\ X_{j} \ge 0,(j = 1,2, \ldots ,N) \hfill \\ \end{gathered} $$

`Z`代表要最大化或最小化的目标（即利润、市场价值或（成本））；`c[1]`、`c[2]`、…、`c[N]`和`a[1]`、`a[2]`、…、`a[MN]`分别是与利润贡献和投入相关的常数系数；`b[1]`、`b[2]`、…、`b[N]`是公司约束资源的容量。最后一个约束确保要确定的决策变量为正数或零。

关于线性规划模型，有几点需要注意。首先，根据问题的不同，约束条件也可以用等号（`=`）、大于等于（`>=`）或小于等于（`<=`）符号表示。其次，决策变量的解值是可分的，例如解可能允许`X(1)` = ½, ¼等。如果此类分数值不可能，则可以应用相关的整数规划技术（仅产生整数解）。第三，假定常数系数是已知且确定的（固定的）。如果系数具有概率分布，则必须使用随机规划方法之一。

作为线性规划应用于资本配给和资本预算领域的一个例子，假设一家公司的资本成本为 12%，有 1500 万美元用于投资机会的资源。管理层正在考虑四个投资项目，财务信息如表 20.10 所示。

**表 20.10**

| 项目 | C[0] | C[1] | C[2] | C[3] | 12%时的净现值（百万美元） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| A | −15 | +45 | +7.5 | +5 | +34.72 |
| B | −7.5 | +7.5 | +35 | +20 | +41.34 |
| C | −7.5 | +7.5 | +22.5 | +15 | +27.81 |
| D | 0 | −60 | +90 | +60 | +60.88 |

用线性规划方程重新表述问题，目标是选择能产生最大总净现值的项目；即，以最优金额投资于备选项目，使得
$$ NPV = 34.72X_{A} + 41.34X_{B} + 27.81X_{C} + 60.88X_{D} $$
最大化，其中`X[A]`、`X[B]`、`X[C]`和`X[D]`分别代表投资于项目 A、项目 B、项目 C 和项目 D 的金额。

这些项目受到几个约束。首先，第 0 期的总现金流出不能超过 1500 万美元的上限。即
$$ 15X_{A} + 7.5X_{B} + 7.5X_{C} + 0X_{D} < 15 $$
另一个约束是每个项目最多只能购买一个，或者不能购买负数金额：
$$ \begin{gathered} 0 \le X_{A} \le 1 \hfill \\ 0 \le X_{B} \le 1 \hfill \\ 0 \le X_{C} \le 1 \hfill \\ 0 \le X_{D} \le 1 \hfill \\ \end{gathered} $$

将所有这些方程组合在一起，形成线性规划：

*最大化*
$$ 34.72X_{A} + 41.34X_{B} + 27.81X_{C} + 60.88X_{D} $$
(20.8)

约束条件
$$ \begin{gathered} 15X_{A} + 7.5X_{B} + 7.5X_{C} + 0X_{D} \le 15 \hfill \\ 0 \le X_{A} \le 1 0 \le X_{B} \le 1 0 \le X_{C} \le 1 0 \le X_{D} \le 1 \hfill \\ \end{gathered} $$

为了获得解，我们可以使用线性规划或整数（0-1）规划。整数规划是一种将`X`限制为整数的线性规划。这在商业决策中尤其重要，因为我们可能不会接受一个项目的一部分，而这正是约束`0 <= X <= 1`可能产生的结果。

最佳整数解是接受项目 B 和项目 C（`X[B]` = 1 且`X[C]` = 1），这产生了 6915 万美元的最大`NPV`。³²

### 20.4.3 线性规划在财务规划中的应用



Carleton (1970) 以及 Carleton、Dick 和 Downes (CDD 1973) 在一个线性规划框架内构建了一个财务规划模型。他们的目标函数基于公式 20.9 所表达的股利流模型：
$$ \frac{{P_{0} }}{{N_{0} }} = \mathop \sum \limits_{t = 0}^{T - 1} \frac{{D_{t} }}{{N_{t} \left( {1 + k} \right)^{t} }} + \frac{{P_{T} }}{{N_{T} \left( {1 + k} \right)^{T} }} $$
(20.9)
其中 `N[0]` = 第 0 期的普通股总数；`P[0]` = 第 0 期的总权益价值；`P[T]` = 第 T 期末公司权益的总市场价值；`N[t]` = 第`t`期初流通在外的普通股数量；`D[t]` = 公司在第`t`期支付的总股利；`k` = 权益资本成本，假设风险恒定且 `k` 恒定；`N[T]` = 第 T 期流通在外的普通股数量。

该目标函数试图最大化所有者权益的现值，其中包括所有未来的股利和长期增长机会。（此模型公式仅仅是第 5 章讨论的戈登理论的一个重新排列版本。）

公式 20.9 是关于 `N[t]` 的非线性函数。为了将线性规划方法应用于此目标函数，该函数应被线性化。参照 Lee (1985)，公式 20.9 的一个三期线性化目标函数可定义为
$$ \frac{{D_{0} }}{{P_{0} }} = \frac{{D_{0} }}{{N_{0} }} + \frac{{D_{1} }}{{N_{0} \left( {1 + k} \right)}} - \frac{{\Delta E_{1}^{n} }}{{N_{0} \left( {1 + k} \right)\left( {1 - c} \right)}} + \frac{{D_{2} }}{{N_{0} \left( {1 + k} \right)^{2} }} - \frac{{\Delta E_{2}^{n} }}{{N_{0} \left( {1 + k} \right)^{2} \left( {1 - c} \right)}} - \frac{{\Delta E_{3}^{n} }}{{N_{0} \left( {1 + k} \right)^{3} \left( {1 - c} \right)}} + \frac{{P_{3} }}{{N_{0} \left( {1 + k} \right)^{3} }} $$
(20.10)
其中 `D[0]`、`P[0]`、`N[0]` 和 `k` 的定义与公式 20.9 相同；`ΔE[1]^n`、`ΔE[2]^n`、`ΔE[3]^n` 代表第 1、2、3 期发行的新权益；`D[1]` 和 `D[2]` 代表第 1 和第 2 期的股利支付；`c` 是对因发行价低估和交易成本而损失的权益部分的估计；`P[3]` 是第三期权益的总市场价值。要使用此模型，应首先预测 `P[3]`。由于 `D[0]/N[0]` 和 `P[3]` 都是预先确定的，它们可以从目标函数中省略而不影响优化结果。如果 `N[0]` = 49.69，`c` = .10，且 `k` = 16.5%，那么不包含 `D[0]/N[0]` 和 `P[3]` 的目标函数可以写为
$$ MAX .018D_{1} - .020\Delta E_{1}^{n} + .015D_{2} - .017\Delta E_{2}^{n} - .014\Delta E_{3}^{n} $$
使用此目标函数和表 21.​11 中列出的约束条件，该模型可用于预测与关键预计财务报表相关的重要变量。在表 20.11 中，普通股股东可用收益的约束涉及普通股股东可获得的净收入金额。资金来源与运用的约束涉及投资、股利支付、新发行权益和新发行债务之间的关系。

**表 20.11**
线性规划模型中涉及的约束

| 定义约束 | 普通股股东可用收益 | 资金来源与运用 | 政策约束 | 杠杆比率相关 | 股利支付相关 |

政策约束涉及第 3、9、12 和 13 章所述的融资政策和股利政策。融资政策可分为利息保障和最大杠杆限制。与股利相关的约束可分为避免积累超额现金的融资前限制、最低股利增长和支付限制。（关于这些约束的更详细讨论可在 Lee (1985, 第 16 章) 中找到）。

线性规划规划模型中 Carleton 或 CDD 目标函数的最大化受到法律、经济和政策约束。因此，线性规划方法将金融理论与市场不完善和公司偏好的特殊性相结合。目标函数和约束是规划模型的输入。CDD 财务规划模型的其余输入信息包括基础信息和经济环境预测。*基础信息* 就是最近一个财政年度的结果。

图 20.3 是 Carleton 长期财务规划模型的流程图。该流程图意味着财务计划的结果在实施前应经过仔细评估。如果输出结果不令人满意，则应重新考虑和修改输入和模型。
![Fig. 20.3](img/505482_2_En_20_Fig3_HTML.png)
**图 20.3**
Carleton 长期规划与预测模型的流程图

线性规划模型的输出包括公司的主要财务规划决策（股利、营运资本、融资）。使用线性规划技术可以同时确定这些决策。

Carleton 和 CDD 强调其模型预测的资产负债表、损益表和资金流量表中所包含的详细程度的重要性。也就是说，这些报表被分解为与做出有意义的财务决策（资本投资、营运资本、资本结构和股利）相一致的最少数目的账户。用无数细节来复杂化对结果的解释，会降低任何财务规划模型的有效性。

在比较线性规划和联立方程组这两种财务规划方法时，两者的主要区别在于线性规划方法基于经典金融理论优化计划，而联立方程组方法则不然。然而，在易用性方面，特别是进行敏感性分析时，联立方程组模型具有优势。

## 20.5 财务规划与分析的计量经济学方法

财务规划与分析的计量经济学方法将联立方程组技术与回归分析相结合。该方法通过一系列预测性回归方程对公司进行建模，然后同时估计模型参数，从而考虑各种政策和决策之间的相互作用。

为了研究投资、融资和股利决策之间的相互关系，Spies (1974) 开发了五个多元回归方程来描述五种替代性财务管理决策的行为。Spies 使用联立方程组技术一次性估计所有方程。^(³³) 他随后使用该模型证明，投资、融资和股利政策通常在单个行业内是共同决定的。




通过部分调整模型，五个内生变量（股利支付、净短期投资、长期总投资、新发行债务和新发行股权），如表 20.12 所定义，通过使用“支出等于来源”的会计恒等式同时确定。该恒等式确保预算流程的每个组成部分（内生变量）的调整不仅取决于该组成部分与其目标的距离，还取决于其他四个决策变量的同时调整。^(³⁴)

表 20.12

内生变量与外生变量

| 内生变量(a) `X[1,t]` = `D/V`[*t*] = *t*期支付的现金股利(b) `X[2,t]` = `IST`[*t*] = *t*期短期资产净投资(c) `X[3,t]` = `ILT`[*t*] = *t*期长期资产总投资(d) `X[4,t]` = −`DF`[*t*] = 减去*t*期新发行债务的净收益(e) `X[5,t]` = −`EQF`[*t*] = 减去*t*期新发行股权的净收益外生变量![$${Y}_{t}=\sum_{i=1}^{5}{X}_{i, t}=\sum_{i=1}^{5}{{X}^{*}}_{i,t}$$](img/505482_2_En_20_Chapter_TeX_IEq61.png)其中 *Y* = 净利润 + 折旧准备金（支出 = 来源恒等式的另一种表述）(b) `RCB` = 公司债券利率(c) `RDP`[*t*] = 平均股利-价格比率（或股息率）(d) `DEL`[*t*] = 债务-权益比率(e) `R`[*t*] = 公司预期能从其未来长期投资中获得的回报率（或内部收益率）(f) `CU`[*t*] = 产能利用率（Francis 和 Rowell (1978) 用其将资本需求滞后于销售百分比的变化；此处用于定义预期的 `R`[*t*]） |

*来源* 改编自 Spies (1974)

### 20.5.1 资本预算模型的动态调整

资本预算决策影响公司的整体结构。就其本质而言，资本预算决策决定了公司的根本性质，因此在一般的金融文献和本书中都得到了详尽的讨论。在第 13 章中，我们认识到资本预算的组成部分是共同决定的。投资、股利和融资决策通过“支出等于来源”的恒等式联系在一起，这是一个简单的会计恒等式，要求所有投资于公司或分配给股东的资本都得到核算。^(³⁵) 然而，尽管这种关系显而易见，但很少有尝试将其纳入计量经济学模型。在本节中，我们将描述 Spies (1974) 的计量经济学资本预算模型，该模型明确承认了“支出等于来源”的恒等式。

在他的实证工作中，Spies 将资本预算决策分为五个基本组成部分：股利、净短期投资、长期总投资、新债务融资和新股权融资。前三个组成部分是资金的使用，而后两个组成部分是资金的来源。股利组成部分包括向股东支付的所有现金，且必须为非负数。净短期投资是公司持有的短期金融资产（如现金、政府证券和应收账款）的净变化。资本预算的这一组成部分可以是正数或负数。长期总投资是该期间长期资产总额的变化。例如，旧设备的更换被视为正的长期投资。长期投资可以是负数，但前提是长期资产的出售超过更换加上新投资。

至于资金来源，债务融资组成部分仅仅是公司负债（如公司债券、银行贷款、应缴税款和其他应付账款）的净变化。由于公司可以增加其负债或偿还现有负债，该变量可以是正数或负数。最后，新股权融资是股东权益的变化减去留存收益的金额。这应该代表通过出售普通股新股份筹集的资本。尽管公司经常回购已售出的股票，但当汇总时，该变量几乎总是正数。

第一步是建立一个理论模型，将最优资本预算描述为一组预定的经济和财务变量。这些变量中的第一个是现金流的衡量：净利润加折旧准备金。该变量用 *Y* 表示，只要决定生产、定价、广告、税收等的政策无法足够快地改变以影响当前期间的收益，它就是外生的。由于本研究使用季度数据，这似乎是一个合理的假设。还应注意，“支出等于来源”的恒等式确保了以下等式：![$$ \mathop \sum \limits_{i = 1}^{5} X_{i,t} = \mathop \sum \limits_{i = 1}^{5} X^{*}_{i,t} = Y_{t} $$](img/505482_2_En_20_Chapter_TeX_Equ11.png)(20.11)其中 `X[1,t]`、`X[2,t]`、`X[3,t]`、`X[4,t]`、`X[5,t]`、`X*[1,t]` 和 *Y*[*t*] 的定义见表 20.12。^(³⁶)

模型中的第二个外生变量是公司债券利率 `RCD`[*t*]，它被用作公司借款利率的衡量标准。此外，期初的债务-权益比率 `DEL`[*t*] 被纳入，以考虑杠杆导致的融资成本增加。所有股票的平均股利-价格比率 `RDP`[*t*] 被用作投资者对无增长、无杠杆的平均风险类别公司所要求的回报率的衡量。最后两个外生变量 *R* 和 `CU`[*t*] 描述了公司预期能从其未来长期投资中获得的回报率。上一季度收益变化与投资的比率应能粗略衡量该投资的回报率。Spies 使用该比率的四季度平均值 `R`[*t*] 来平滑收益的正常波动。产能利用率 `CU`[*t*] 也被纳入以改进这一预期回报率的衡量。最后，纳入了一个常数和三个季节性虚拟变量。外生变量总结在表 20.12 中。

### 20.5.2 简化的 Spies 模型

简化的 Spies 模型^(³⁷) 用于股利支付（`X`[*1, t*]）、净短期投资（`X`[*2, t*]）、长期总投资（`X`[*3, t*]）、新发行债务（`X`[*4, t*]）和新发行股权（`X`[*5, t*]），定义为![$$ X_{i,t} = a_{0i} + a_{1t} Y_{t} + a_{2i} RCB_{t} + a_{3i} RDP_{t} + a_{4i} DEL_{t} + a_{5i} R_{t} + a_{6i} CU_{t} + a_{7i} X_{i,t - 1} $$](img/505482_2_En_20_Chapter_TeX_Equ12.png)(20.12)其中 *i* = 1, 2, 3, 4, 5 等。方程 20.12 意味着股利支付、净短期投资、长期总投资、新发行债务和新发行股权都可能受到新现金流入（`Y`[*t*]）、公司债券利率（`RCB`[*t*]）、平均股息率（`RDP`[*t*]*)*、债务-权益比率（`DEL`[*t*]）、长期投资回报率（`R`[*t*]）、产能利用率（`CU`[*t*]）和 `X`[*i, t-1*]（上一期的股利支付、净短期投资等）的影响。这些实证模型同时考虑了理论、信息和方法论，可用于预测现金支付、净短期投资、长期总投资、新发行债务和新发行股权。

## 20.6 敏感性分析




到目前为止，我们已经介绍了三种类型的财务规划模型，并讨论了它们的优势、劣势和功能流程。这些模型的效率将完全取决于它们的使用方式。本节将探讨财务规划模型的其他用途，以改善其信息传播。使用这些财务规划模型最有利的方式之一是进行`sensitivity analysis`（敏感性分析）。敏感性分析的目的是保持除一个或少数几个变量外的所有变量不变，然后分析这些变量的变化对预测结果的影响。

如前所述，财务规划模型仅仅是预测工具，旨在帮助财务经理分析公司重要决策与不确定经济因素之间的相互作用。由于我们永远无法确切知道未来会怎样，敏感性分析就成为了一种检验意外和预期影响的理想方式。

在本章介绍的三种财务规划模型中，以 Warren 和 Shelton 的`FINPLAN`为代表的联立方程法，为进行敏感性分析提供了最佳方法。通过改变参数值，我们可以将财务报表的新输出结果与表 20.4 和 20.5 中的结果进行比较。新报表与表 20.4 和 20.5 中报表之间的差异，反映了`economic conditions`（经济状况，体现在利率、税率和销售增长率估计值中）和`company policy decisions`（公司政策决策，体现在为债务期限和金额设定的最高和最低限额以及股息政策中，如指定的派息率）等领域潜在变化的影响。

为了进行敏感性分析，我们改变了销售增长率（变量 3）、营业利润占销售额的百分比（变量 17）、市盈率（变量 22）、新债务的预期利率（变量 16）以及长期债务权益比（变量 20）。新的参数列于表 20.13 中。替代敏感性分析对每股收益（EPS）、每股股息（DPS）和每股价格（`PPS`）的汇总结果列于表 20.14 中。结果表明，关键财务决策变量的变化通常会影响`EPS`、`DPS`和`PPS`。

表 20.13
敏感性分析参数

| 模型变量编号 | 参数 | 替代值 | 敏感性分析编号 |
| --- | --- | --- | --- |
| 3 | 销售增长率 | .20−.15 | 12 |
| 20 | 长期债务权益比 | .10.5 | 34 |
| 17 | 营业利润占销售额的百分比 | .20.50 | 56 |
| 22 | 市盈率 | 530 | 78 |
| 16 | 新债务的预期利率 | .005.05 | 910 |

表 20.14
`EPS`、`DPS`和`PPS`敏感性分析汇总结果（2017–2020）

| 原始分析 | 2017 | 2018 | 2019 | 2020 |
| --- | --- | --- | --- | --- |
| `EPS` | 6.73 | 7.18 | 7.63 | 8.10 |
| `DPS` | 3.51 | 3.74 | 3.97 | 4.22 |
| `PPS` | 128.29 | 136.96 | 145.45 | 154.48 |
| 敏感性分析 #1 | | | | |
| `EPS` | 7.35 | 8.66 | 10.15 | 11.91 |
| `DPS` | 3.83 | 4.51 | 5.29 | 6.21 |
| `PPS` | 140.23 | 165.17 | 193.68 | 227.12 |
| 敏感性分析 #2 | | | | |
| `EPS` | 5.89 | 5.40 | 4.94 | 4.52 |
| `DPS` | 3.07 | 2.81 | 2.58 | 2.36 |
| `PPS` | 112.38 | 103.00 | 94.25 | 86.23 |
| 敏感性分析 #3 | | | | |
| `EPS` | 6.90 | 7.71 | 8.58 | 9.55 |
| `DPS` | 3.60 | 4.02 | 4.47 | 4.98 |
| `PPS` | 131.58 | 147.03 | 163.62 | 182.10 |
| 敏感性分析 #4 | | | | |
| `EPS` | 7.07 | 8.05 | 9.03 | 10.14 |
| `DPS` | 3.68 | 4.20 | 4.71 | 5.29 |
| `PPS` | 134.82 | 153.56 | 172.34 | 193.42 |
| 敏感性分析 #5 | | | | |
| `EPS` | 4.88 | 5.41 | 5.96 | 6.56 |
| `DPS` | 2.54 | 2.82 | 3.10 | 3.42 |
| `PPS` | 93.01 | 103.17 | 113.62 | 125.14 |
| 敏感性分析 #6 | | | | |
| `EPS` | 12.34 | 14.04 | 15.93 | 18.08 |
| `DPS` | 6.43 | 7.32 | 8.30 | 9.42 |
| `PPS` | 235.39 | 267.81 | 303.88 | 344.82 |
| 敏感性分析 #7 | | | | |
| `EPS` | 8.36 | 9.22 | 10.11 | 8.36 |
| `DPS` | 4.36 | 4.80 | 5.27 | 4.36 |
| `PPS` | 41.82 | 46.08 | 50.53 | 41.82 |
| 敏感性分析 #8 | | | | |
| `EPS` | 6.88 | 7.75 | 8.69 | 9.74 |
| `DPS` | 3.58 | 4.04 | 4.53 | 5.08 |
| `PPS` | 206.26 | 232.42 | 260.65 | 292.32 |
| 敏感性分析 #9 | | | | |
| `EPS` | 7.15 | 8.09 | 9.09 | 10.21 |
| `DPS` | 3.73 | 4.22 | 4.74 | 5.32 |
| `PPS` | 136.48 | 154.27 | 173.38 | 194.74 |
| 敏感性分析 #10 | | | | |
| `EPS` | 7.00 | 7.85 | 8.76 | 9.79 |
| `DPS` | 3.65 | 4.09 | 4.57 | 5.10 |
| `PPS` | 133.53 | 149.73 | 167.15 | 186.65 |

`EPS` 每股收益；`DPS` 每股股息；`PPS` 每股价格

## 20.7 总结

本章探讨了财务经理可用于分析公司决策相互作用的三种财务规划模型：代数联立方程模型、线性规划模型和计量经济学模型。我们还讨论了敏感性分析对于确定经济状况变化（预期和意外）对公司影响的好处。

学生应理解所有三种模型的基本运作方式及其背后的财务理论。此外，必须理解财务规划模型是决策过程中使用的辅助工具或手段，其本身并非最终目的。

本章讨论的基于计算机的财务建模可以在大型计算机或个人计算机上进行。另一个维度是电子表格的发展。这些程序模拟了会计和财务报表中使用的矩阵或表格格式。它们日益普及和受欢迎，是因为用户可以轻松地在电子表格中进行更改。这种灵活性极大地便利了这些程序在敏感性分析中的应用。

脚注 12345678

# 第五部分 R 程序在金融分析和衍生品中的应用

© 作者，根据 Springer Nature Switzerland AG 2023 的独家许可 J. Lee 等. Excel VBA、Python 和 R 精要 [`doi.org/10.1007/978-3-031-14283-3_21`](https://doi.org/10.1007/978-3-031-14283-3_21)

# 21. 对冲比率估计方法及其应用

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )

(1) PBBEF 研究中心，新泽西州莫里斯平原，美国
(2) 国立清华大学，新竹，台湾
(3) 台北市大同科技大学财务学院，台湾
(4) 罗格斯商学院，新泽西州立大学，新泽西州北不伦瑞克，美国

John Lee（通讯作者）邮箱：johnleeexcelvba@gmail.com
Jow-Ran Chang 邮箱：jrchang@mx.nthu.edu.tw
Lie-Jane Kao 邮箱：ljkao@gs.takming.edu.tw
Cheng-Few Lee 邮箱：cflee@business.rutgers.edu

## 21.1 引言




衍生证券（如期货合约）的最佳用途之一是对冲。过去，学者和从业者都对利用期货进行对冲的问题表现出浓厚兴趣，这一点从该领域大量发表的文章中可见一斑。

对冲的一个主要理论问题涉及最优对冲比率的确定。然而，最优对冲比率取决于待优化的特定目标函数。目前使用着许多不同的目标函数。例如，最广泛使用的对冲策略之一是基于最小化对冲组合的方差（例如，参见 Johnson 1960；Ederington 1979；Myers 和 Thompson 1989）。这种所谓的最小方差（MV）对冲比率易于理解和估计。然而，MV 对冲比率完全忽略了对冲组合的预期收益。因此，除非个体是无限风险厌恶的，或者期货价格遵循纯鞅过程（即预期期货价格变化为零），否则该策略通常与均值-方差框架不一致。

最近有人提出了其他同时考虑对冲组合预期收益和风险（方差）的策略（例如，参见 Howard 和 D’Antonio 1984；Cecchetti 等人 1988；Hsin 等人 1994）。这些策略与均值-方差框架一致。然而，可以证明，如果期货价格遵循纯鞅过程，那么最优均值-方差对冲比率将与 MV 对冲比率相同。

基于均值-方差策略的另一个方面是，尽管它们是对 MV 策略的改进，但要使它们与预期效用最大化原则一致，要么效用函数需要是二次的，要么收益率应为联合正态分布。如果这两个假设都不成立，那么相对于预期效用最大化原则，该对冲比率可能不是最优的。一些研究人员通过基于预期效用最大化推导最优对冲比率来解决这个问题（例如，参见 Cecchetti 等人 1988；Lence 1995，1996）。然而，这种方法需要使用特定的效用函数和特定的收益率分布。

人们已经尝试消除关于效用函数和收益率分布的这些特定假设。其中一些方法涉及最小化均值扩展基尼（MEG）系数，这与随机占优的概念一致（例如，参见 Cheung 等人 1990；Kolb 和 Okunev 1992，1993；Lien 和 Luo 1993a；Shalit 1995；Lien 和 Shaffer 1999）。Shalit（1995）表明，如果价格服从正态分布，那么基于 MEG 的对冲比率将与 MV 对冲比率相同。

最近，有人提出了基于广义半方差（GSV）或低阶矩的对冲比率（例如，参见 De Jong 等人 1997；Lien 和 Tse 1998，2000；Chen 等人 2001）。这些对冲比率也与随机占优的概念一致。此外，这些基于 GSV 的对冲比率还有另一个吸引人的特点，即它们通过 GSV 来衡量组合风险，这与管理者感知的风险一致，因为它强调低于目标收益率的收益（参见 Crum 等人 1981；Lien 和 Tse 2000）。Lien 和 Tse（1998）表明，如果期货和现货收益率服从联合正态分布，并且期货价格遵循纯鞅过程，那么最小 GSV 对冲比率将等于 MV 对冲比率。最后，Hung 等人（2006）提出了一种相关的对冲比率，该比率在选择对冲比率时最小化与对冲组合相关的风险价值。如果期货价格遵循纯鞅过程，该对冲比率也将等于 MV 对冲比率。

上述大多数研究（除了 Lence 1995，1996）都忽略了交易成本以及对其他证券的投资。Lence（1995，1996）推导了在模型中纳入交易成本和对其他证券投资的最优对冲比率。使用 CARA 效用函数，Lence 发现，在某些情况下，最优对冲比率为零；即最优对冲策略是根本不进行对冲。

除了在推导最优对冲比率时使用不同的目标函数外，先前的研究在对冲比率的动态性质方面也存在差异。例如，一些研究假设对冲比率随时间保持不变。因此，这些静态对冲比率是使用无条件概率分布估计的（例如，参见 Ederington 1979；Howard 和 D’Antonio 1984；Benet 1992；Kolb 和 Okunev 1992，1993；Ghosh 1993）。另一方面，一些研究允许对冲比率随时间变化。在某些情况下，这些动态对冲比率是使用与 `ARCH`（自回归条件异方差）和 `GARCH`（广义自回归条件异方差）等模型相关的条件分布来估计的（例如，参见 Cecchetti 等人 1988；Baillie 和 Myers 1991；Kroner 和 Sultan 1993；Sephton 1993a）。基于 `GARCH` 的方法最近被 Lee 和 Yoder（2007）扩展，他们使用了体制转换模型。或者，可以通过考虑多期模型使对冲比率动态化，其中允许对冲比率在不同时期变化。这是 Lien 和 Luo（1993b）使用的方法。




在估算对冲比率时，目前采用了多种不同的技术，从简单到复杂不等。例如，其中一些使用像普通最小二乘法（OLS）这样简单的方法（例如，参见 Ederington 1979；Malliaris 和 Urrutia 1991；以及 Benet 1992）。然而，其他方法则更为复杂，例如条件异方差（ARCH 或 GARCH）方法（例如，参见 Cecchetti 等人 1988；Baillie 和 Myers 1991；Sephton 1993a）、随机系数方法（例如，参见 Grammatikos 和 Saunders 1983）、协整方法（例如，参见 Ghosh 1993；Lien 和 Luo 1993b；以及 Chou 等人 1996），或协整-异方差方法（例如，参见 Kroner 和 Sultan 1993）。最近，Lien 和 Shrestha (2007) 建议使用小波分析来匹配数据频率与对冲期限。最后，Lien 和 Shrestha (2010) 还建议在估算最小方差对冲比率时使用多元偏正态分布。

很明显，推导和估算对冲比率有几种不同的方法。在本章中，我们将回顾这些不同的技术和方法，并考察它们之间的关系。

本章分为六个部分。第 21.2 节讨论了推导最优对冲比率的替代理论。第 21.3 节介绍了各种估算方法。第 21.4 节展示了 OLS、GARCH、CECM 模型在估算最优对冲比率中的应用。第 21.5 节讨论了对冲期限长度、期货合约到期日、数据频率和对冲有效性之间的关系。最后，在第 21.6 节，我们提供了总结和结论。

## 21.2 推导最优对冲比率的替代理论

对冲的基本概念是将现货市场和期货市场的投资结合起来，形成一个投资组合，以消除（或减少）其价值的波动。具体来说，考虑一个由 `C_s` 单位的多头现货头寸和 `C_f` 单位的空头期货头寸组成的投资组合。^(³⁸) 令 `S_t` 和 `F_t` 分别表示时间 *t* 的现货和期货价格。由于期货合约用于减少现货头寸的波动，因此形成的投资组合被称为对冲组合。对冲组合的回报率 `R_h` 由下式给出：

```
R_h = (C_s S_t R_s - C_f F_t R_f) / (C_s S_t) = R_s - hR_f, (21.1a)
```

其中 `h = (C_f F_t) / (C_s S_t)` 是所谓的对冲比率，`R_s = (S_{t + 1} - S_t) / S_t` 和 `R_f = (F_{t + 1} - F_t) / F_t` 分别是现货和期货头寸的所谓单期回报率。有时，对冲比率是根据价格变动（利润）而非回报率来讨论的。在这种情况下，对冲组合的利润 `ΔV_H` 和对冲比率 `H` 分别由下式给出：

```
ΔV_H = C_s ΔS_t - C_f ΔF_t and H = C_f / C_s, (21.1b)
```

其中 `ΔS_t = S_{t + 1} - S_t` 和 `ΔF_t = F_{t + 1} - F_t`。

对冲的主要目标是选择最优对冲比率（无论是 *h* 还是 *H*）。如上所述，最优对冲比率将取决于要优化的特定目标函数。此外，对冲比率可以是静态的或动态的。在 A 和 B 小节中，我们将讨论静态对冲比率，然后讨论动态对冲比率。

需要注意的是，在上述设定中，假设现金头寸是固定的，我们只寻求最优的期货头寸。大多数对冲文献假设现金头寸是固定的，这种设定适用于金融期货。然而，当我们处理商品期货时，初始现金头寸成为一个与生产决策相关的重要决策变量。Lence (1995, 1996) 考虑的其中一种设定将在 *C* 小节中讨论。

### 21.2.1 静态情况

我们在此考虑，如果对冲比率随时间保持不变，则它是静态的。本章回顾的静态对冲比率可分为八类，如表 21.1 所示。我们将在本章中讨论每一种。

表 21.1

不同静态对冲比率列表

| 对冲比率 | 目标函数 |
| --- | --- |
| 最小方差（MV）对冲比率 | 最小化 `R_h` 的方差 |
| 最优均值-方差对冲比率 | 最大化 `E(R_h) - (A/2)Var(R_h)` |
| 夏普对冲比率 | 最大化 `(E(R_h) - R_F) / sqrt(Var(R_h))` |
| 最大期望效用对冲比率 | 最大化 `E[U(W_1)]` |
| 最小均值扩展基尼（MEG）系数对冲比率 | 最小化 `Γ_v(R_h v)` |
| 最优均值-MEG 对冲比率 | 最大化 `E[R_h] - Γ_v(R_h v)` |
| 最小广义半方差（GSV）对冲比率 | 最小化 `V_{δ,α}(R_h)` |
| 最大均值-GSV 对冲比率 | 最大化 `E[R_h] - V_{δ,α}(R_h)` |
| 在给定时间段 `τ` 内的最小 VaR 对冲比率 | 最小化 `Z_α σ_h sqrt(τ) - E[R_h]τ` |

*注释*

1. `R_h` = 对冲组合的回报率



![$$E\left( {R_h } \right)$$](img/505482_2_En_21_Chapter_TeX_IEq24.png) = 对冲组合的预期收益率

![$$Var\left( {R_h } \right)$$](img/505482_2_En_21_Chapter_TeX_IEq25.png) = 对冲组合收益率的方差

![$$\sigma_h$$](img/505482_2_En_21_Chapter_TeX_IEq26.png) = 对冲组合收益率的标准差

![$$Z_\alpha$$](img/505482_2_En_21_Chapter_TeX_IEq27.png) = 标准正态分布在![$$\alpha$$](img/505482_2_En_21_Chapter_TeX_IEq28.png)处左侧百分位数的负值

`A` = 风险厌恶参数

![$$R_F$$](img/505482_2_En_21_Chapter_TeX_IEq29.png) = 无风险证券的收益率

![$$E\left( {U\left( {W_1 } \right)} \right)$$](img/505482_2_En_21_Chapter_TeX_IEq30.png) = 期末财富的预期效用

![$$\Gamma_v \left( {R_h v} \right)$$](img/505482_2_En_21_Chapter_TeX_IEq31.png) = ![$$R_h$$](img/505482_2_En_21_Chapter_TeX_IEq32.png)的均值扩展基尼系数

![$$V_{\delta ,\alpha } \left( {R_h } \right)$$](img/505482_2_En_21_Chapter_TeX_IEq33.png) = ![$$R_h$$](img/505482_2_En_21_Chapter_TeX_IEq34.png)的广义半方差

2\. 给定![$$W_1$$](img/505482_2_En_21_Chapter_TeX_IEq35.png)由公式 (21.17) 给出，最大预期效用对冲比率包含了 Lence (1995, 1996) 所考虑的对冲比率。

#### 21.2.1.1 最小方差对冲比率

最广泛使用的静态对冲比率是最小方差（MV）对冲比率。Johnson (1960) 通过最小化组合风险推导出该对冲比率，其中风险由对冲组合价值变化的方差给出，如下所示：

![$$ Var\left( {\Delta V_H } \right) = C_s² Var\left( {\Delta S} \right) + C_f² Var\left( {\Delta F} \right) - 2C_s C_f Cov\left( {\Delta S,\Delta F} \right). $$](img/505482_2_En_21_Chapter_TeX_Equa.png)

在这种情况下，MV 对冲比率为：

![$$ H_J^* = \frac{C_f }{{C_s }} = \frac{{Cov\left( {\Delta S,\Delta F} \right)}}{{Var\left( {\Delta F} \right)}}. $$](img/505482_2_En_21_Chapter_TeX_Equ3.png) (21.2a)

或者，如果我们使用定义 (21.1a) 并用![$$Var\left( {R_h } \right)$$](img/505482_2_En_21_Chapter_TeX_IEq36.png)表示组合风险，那么 MV 对冲比率通过最小化![$$Var\left( {R_h } \right)$$](img/505482_2_En_21_Chapter_TeX_IEq37.png)得到，其表达式为：

![$$ Var\left( {R_h } \right) = Var\left( {R_s } \right) + h² Var\left( {R_f } \right) - 2hCov\left( {R_s ,R_f } \right). $$](img/505482_2_En_21_Chapter_TeX_Equb.png)

在这种情况下，MV 对冲比率为：

![$$ h_J^* = \frac{{Cov\left( {R_s ,R_f } \right)}}{{Var\left( {R_f } \right)}} = \rho \frac{\sigma_s }{{\sigma_f }}, $$](img/505482_2_En_21_Chapter_TeX_Equ4.png) (21.2b)

其中![$$\rho$$](img/505482_2_En_21_Chapter_TeX_IEq38.png)是![$$R_s$$](img/505482_2_En_21_Chapter_TeX_IEq39.png)与![$$R_f$$](img/505482_2_En_21_Chapter_TeX_IEq40.png)之间的相关系数，而![$$\sigma_s$$](img/505482_2_En_21_Chapter_TeX_IEq41.png)和![$$\sigma_f$$](img/505482_2_En_21_Chapter_TeX_IEq42.png)分别是![$$R_s$$](img/505482_2_En_21_Chapter_TeX_IEq43.png)和![$$R_f$$](img/505482_2_En_21_Chapter_TeX_IEq44.png)的标准差。

MV 对冲比率的优点在于它易于理解且计算简单。然而，通常 MV 对冲比率与均值-方差框架不一致，因为它忽略了对冲组合的预期收益率。要使 MV 对冲比率与均值-方差框架一致，要么投资者需要是无限风险厌恶的，要么期货合约的预期收益率需要为零。

#### 21.2.1.2 最优均值-方差对冲比率

各种研究在推导对冲比率时同时考虑了风险和收益。例如，Hsin 等人 (1994) 推导出最大化以下效用函数的最优对冲比率：

![$$ \mathop {Max}\limits_{C_f } {\mkern 1mu} \;V\left( {E\left( {R_h } \right),\sigma ;A} \right) = E\left( {R_h } \right) - 0.5A\sigma _h² , $$](img/505482_2_En_21_Chapter_TeX_Equ5.png) (21.3)

其中`A`代表风险厌恶参数。很明显，这个效用函数同时包含了风险和收益。因此，基于此效用函数的对冲比率将与均值-方差框架一致。最优期货合约数量和最优对冲比率分别由下式给出：

![$$ h_2 = - \frac{C_f^* F}{{C_s S}} = - \left[ {\frac{{E\left( {R_f } \right)}}{A\sigma_f² } - \rho \frac{\sigma_s }{{\sigma_f }}} \right]. $$](images/505482_2_En_21_Chapter/505482_2_En_21_Chapter_TeX_Equ6.png) (21.4)

与此类对冲比率相关的一个问题是，为了推导出最优对冲比率，我们需要知道个人的风险厌恶参数。此外，不同的个体将根据其风险厌恶参数的值选择不同的最优对冲比率。

由于 MV 对冲比率易于理解且计算简单，了解在什么条件下上述对冲比率与 MV 对冲比率相同将是有趣且有用的。从公式 (21.2b) 和 (21.4) 可以看出，如果![$$A \to \infty$$](img/505482_2_En_21_Chapter_TeX_IEq45.png)或![$$E\left( {R_f } \right) = 0$$](img/505482_2_En_21_Chapter_TeX_IEq46.png)，那么![$$h_2$$](img/505482_2_En_21_Chapter_TeX_IEq47.png)将等于 MV 对冲比率![$$h_J^*$$](img/505482_2_En_21_Chapter_TeX_IEq48.png)。第一个条件只是对无限风险厌恶个体的重述。然而，第二个条件并未对风险厌恶程度施加任何限制，这一点很重要。它意味着，即使个体不是无限风险厌恶的，如果期货合约的预期收益率为零（即期货价格遵循简单的鞅过程），那么 MV 对冲比率将与最优均值-方差对冲比率相同。因此，如果期货价格遵循简单的鞅过程，那么我们不需要知道投资者的风险厌恶参数就能找到最优对冲比率。

#### 21.2.1.3 夏普对冲比率



将投资组合收益纳入对冲策略的另一种方法是使用风险-回报权衡（夏普比率）标准。Howard 和 D’Antonio（1984）通过最大化投资组合超额收益与其波动率的比率来考虑期货合约的最优水平：

$$ \mathop {Max}\limits_{C_f } \;\,\theta = \frac{{E\left( {R_h } \right) - R_F }}{\sigma_h }, $$

(21.5) 其中 $$\sigma_h² = Var\left( {R_h } \right)$$ 且 $$R_F$$ 代表无风险利率。在这种情况下，最优期货头寸数量 $$C_f^*$$ 由下式给出：

$$ C_f^* = - C_s \frac{{\left( \frac{S}{F} \right)\left( {\frac{\sigma_s }{{\sigma_f }}} \right)\left[ {\frac{\sigma_s }{{\sigma_f }}\left( {\frac{{E\left( {R_f } \right)}}{{E\left( {R_s } \right) - R_F }}} \right) - \rho } \right]}}{{\left[ {1 - \frac{\sigma_s }{{\sigma_f }}\left( {\frac{{E\left( {R_f } \right)\rho }}{{E\left( {R_s } \right) - R_F }}} \right)} \right]}}. $$

(21.6) 根据最优期货头寸，我们可以得到以下最优对冲比率：

$$ h_3 = - \frac{{\left( {\frac{\sigma_s }{{\sigma_f }}} \right)\left[ {\frac{\sigma_s }{{\sigma_f }}\left( {\frac{{E\left( {R_f } \right)}}{{E\left( {R_s } \right) - R_F }}} \right) - \rho } \right]}}{{\left[ {1 - \frac{\sigma_s }{{\sigma_f }}\left( {\frac{{E\left( {R_f } \right)\rho }}{{E\left( {R_s } \right) - R_F }}} \right)} \right]}}. $$

(21.7) 同样，如果 $$E\left( {R_f } \right) = 0$$，那么 $$h_3$$ 简化为：

$$ h_3 = \left( {\frac{\sigma_s }{{\sigma_f }}} \right)\rho , $$

(21.8) 这与 MV 对冲比率 $$h_J^*$$ 相同。

正如 Chen 等人（2001）所指出的，夏普比率是对冲比率的高度非线性函数。因此，通过令一阶导数为零推导出的公式 (21.7) 可能导致最小化而非最大化夏普比率的对冲比率。如果夏普比率相对于对冲比率的二阶导数为正而非负，就会出现这种情况。此外，最优对冲比率可能未定义，正如 Chen 等人（2001）遇到的情况，其中夏普比率随对冲比率单调递增。

#### 21.2.1.4 最大期望效用对冲比率

到目前为止，我们讨论了仅包含风险的对冲比率，以及同时包含风险和回报的对冲比率。在推导最优对冲比率时同时考虑期望回报和风险的方法，与均值-方差框架是一致的。然而，除非效用函数是二次的或收益是联合正态分布的，否则这些方法可能与期望效用最大化原则不一致。因此，为了使对冲比率与期望效用最大化原则一致，我们需要推导出使期望效用最大化的对冲比率。然而，为了最大化期望效用，我们需要假设一个特定的效用函数。例如，Cecchetti 等人（1988）推导出了使期望效用最大化的对冲比率，其中假设效用函数是期末财富的对数。具体来说，他们推导出了使以下期望效用函数最大化的最优对冲比率：

$$ \int_{R_s } {\int_{R_f } {\log \left[ {1 + R_s - hR_f } \right]f\left( {R_s ,R_f } \right)dR_s dR_f } } , $$

其中密度函数 $$f\left( {R_s ,R_f } \right)$$ 被假设为二元正态分布。使用三阶线性二元 ARCH 模型来获取条件方差和协方差矩阵，并使用数值程序来最大化关于对冲比率的目标函数。²

#### 21.2.1.5 最小均值扩展基尼系数对冲比率

这种推导最优对冲比率的方法与随机占优的概念一致，并涉及使用均值扩展基尼（MEG）系数。Cheung 等人（1990）、Kolb 和 Okunev（1992）、Lien 和 Luo（1993a）、Shalit（1995）以及 Lien 和 Shaffer（1999）都考虑了这种方法。它最小化了定义如下的 MEG 系数 $$\Gamma_\nu \left( {R_h } \right)$$：

$$ \Gamma_\nu \left( {R_h } \right) = - \nu Cov\left( {R_h ,\left( {1 - G\left( {R_h } \right)} \right)^{\nu - 1} } \right), $$

(21.9) 其中 $$G$$ 是累积概率分布，$$\nu$$ 是风险厌恶参数。注意，$$0 \le \nu < 1$$ 意味着风险偏好者，$$\nu = 1$$ 意味着风险中性投资者，$$\nu > 1$$ 意味着风险厌恶投资者。Shalit（1995）已经证明，如果期货和现货收益是联合正态分布的，那么最小 MEG 对冲比率将与 MV 对冲比率相同。

#### 21.2.1.6 最优均值-MEG 对冲比率

Kolb 和 Okunev（1993）没有最小化 MEG 系数，而是考虑了最大化定义如下的效用函数：

$$ U\left( {R_h } \right) = E\left( {R_h } \right) - \Gamma_v \left( {R_h } \right). $$

(21.10) 基于公式 (21.10) 定义的效用函数的对冲比率被称为 M-MEG 对冲比率。MEG 和 M-MEG 对冲比率之间的区别在于，MEG 对冲比率忽略了对冲投资组合的期望回报。同样，如果期货价格遵循鞅过程（即 $$E\left( {R_f } \right) = 0$$），那么 MEG 对冲比率将与 M-MEG 对冲比率相同。

#### 21.2.1.7 最小广义半方差对冲比率



近年来，一种确定套期保值比率的新方法已被提出（参见 De Jong 等人 1997；Lien 和 Tse 1998，2000；Chen 等人 2001）。这种新方法基于 Fishburn（1977）和 Bawa（1978）所讨论的广义半方差（GSV）与期望效用之间的关系。在这种情况下，最优套期保值比率是通过最小化以下给出的 GSV 来获得的：

$$ V_{\delta ,\alpha } \left( {R_h } \right) = \int_{ - \infty }^\delta {\left( {\delta - R_h } \right)^\alpha dG\left( {R_h } \right)} ,\,\,\,\alpha > 0, $$

(21.11) 其中 `G(R_h)` 是套期保值组合收益率 `R_h` 的概率分布函数。参数 `\delta` 和 `\alpha`（均为实数）分别代表目标收益率和风险厌恶程度。风险的定义方式使得投资者仅将低于目标收益率（`\delta`）的收益率视为有风险。可以证明（参见 Fishburn 1977），`\alpha < 1` 代表风险偏好型投资者，而 `\alpha > 1` 代表风险厌恶型投资者。

由于 GSV 强调低于目标收益率的收益率，它与管理者所感知的风险一致（参见 Crum 等人 1981；Lien 和 Tse 2000）。此外，正如 Fishburn（1977）和 Bawa（1978）所示，GSV 与随机占优的概念一致。Lien 和 Tse（1998）表明，如果期货和现货收益率服从联合正态分布，并且期货价格遵循纯鞅过程，那么通过最小化 GSV 得到的 GSV 套期保值比率将与 MV 套期保值比率相同。

#### 21.2.1.8 最优均值-广义半方差套期保值比率

Chen 等人（2001）通过在推导最优套期保值比率时纳入平均收益率，将 GSV 套期保值比率扩展为均值-GSV（M-GSV）套期保值比率。M-GSV 套期保值比率是通过最大化以下均值-风险效用函数获得的，该函数类似于传统的基于均值-方差的效用函数（参见公式 (21.3)）：

$$ U\left( {R_h } \right) = E\left[ {R_h } \right] - V_{\delta ,\alpha } \left( {R_h } \right). $$

(21.12)

这种套期保值比率的方法不像传统的均值-风险模型那样使用风险厌恶参数乘以 GSV（参见 Hsin 等人 1994 和公式 (21.3)）。这是因为风险厌恶参数已经包含在 GSV 的定义 `V_{\delta ,\alpha } \left( {R_h } \right)` 中。与之前一样，如果期货价格遵循纯鞅过程，M-GSV 套期保值比率将与 GSV 套期保值比率相同。

#### 21.2.1.9 最小风险价值套期保值比率

Hung 等人（2006）提出了一种新的套期保值比率，该比率最小化套期保值组合的风险价值。具体而言，套期保值比率 `h` 是通过最小化套期保值组合在给定时间段 `\tau` 内的以下风险价值来推导的：

$$ VaR\left( {R_h } \right) = Z_\alpha \sigma_h \sqrt \tau - E\left[ {R_h } \right]\tau . $$

(21.13) 由此得到的最优套期保值比率，Hung 等人（2006）称之为零风险价值套期保值比率，由下式给出：

$$ h^{VaR} = \rho \frac{\sigma_s }{{\sigma_f }} - E\left[ {R_f } \right]\frac{\sigma_s }{{\sigma_f }}\sqrt {\frac{1 - \rho² }{{Z_\alpha² \sigma_f² - E\left[ {R_f } \right]² }}} $$

(21.14)

很明显，如果期货价格遵循鞅过程，零风险价值套期保值比率将与 MV 套期保值比率相同。

### 21.2.2 动态情况

到目前为止，我们考察的是套期保值比率固定在最优水平且在套期保值期间不进行调整的情况。然而，随着时间的推移改变套期保值比率可能是有益的。允许套期保值比率变化的一种方法是根据协方差 `(\sigma_{sf})` 和方差 `(\sigma_f²)` 的当前（或条件）信息重新计算套期保值比率。这涉及基于条件信息（即 `\sigma_{sf} | \Omega_{t - 1}` 和 `\sigma_f² | \Omega_{t - 1}`）而非无条件信息来计算套期保值比率。在这种情况下，MV 套期保值比率由下式给出：

$$ h_1 \left| {\Omega_{t - 1} } \right. = - \frac{{\sigma_{sf} \left| {\Omega_{t - 1} } \right.}}{{\sigma_f² \left| {\Omega_{t - 1} } \right.}}. $$

基于新信息对套期保值比率的调整可以使用诸如 ARCH 和 GARCH（稍后讨论）之类的条件模型来实现，或者使用移动窗口估计方法。

使套期保值比率动态化的另一种方法是使用 Lee 和 Yoder（2007）提出的机制转换 GARCH 模型（稍后讨论）。该模型假设存在两种不同的机制，每种机制与不同的参数集相关联，并且在实施此类方法时还必须估计机制转换的概率。或者，我们可以通过考虑多期模型来允许套期保值比率在套期保值期间发生变化，这是 Lien 和 Luo（1993b）所采用的方法。



Lien 和 Luo (1993b) 考虑了具有 *T* 期规划期的套期保值，并最小化规划期末财富 `$$W_T$$` 的方差。考虑 `$$C_{s,t}$$` 是第 *t* 期初的现货头寸，相应的期货头寸由 `$$C_{f,t} = - b_t C_{s,t}$$` 给出。规划期末的财富 `$$W_T$$` 由下式给出：
`$$ \begin{aligned} W_T & = W_0 + \sum_{t = 0}^{T - 1} {C_{s,t} \left[ {S_{t + 1} - S_t - b_t \left( {F_{t + 1} - F_t } \right)} \right]} \\ & = W_0 + \sum_{t = 0}^{T - 1} {C_{s,t} \left[ {\Delta S_{t + 1} - b_t \Delta F_{t + 1} } \right]} . \\ \end{aligned} $$` (21.15)

最优的 `$$b_t$$` 由以下递归公式给出：
`$$ b_t = \frac{{Cov\left( {\Delta S_{t + 1} ,\Delta F_{t + 1} } \right)}}{{Var\left( {\Delta F_{t + 1} } \right)}} + \sum_{i = t + 1}^{T - 1} {\left( {\frac{{C_{s,i} }}{{C_{s,t} }}} \right)\frac{{Cov\left( {\Delta F_{t + 1} ,\Delta S_{i + 1} + b_i \Delta F_{t + i} } \right)}}{{Var\left( {\Delta F_{t + 1} } \right)}}} . $$` (21.16)

从公式 (21.16) 可以清楚地看出，最优套期保值比率 `$$b_t$$` 会随时间变化。由于公式 (21.16) 右侧的第二项，多期套期保值比率将不同于单期套期保值比率。然而，有趣的是，如果当前期货价格的变化与未来期货价格的变化或未来现货价格的变化相关，那么多期套期保值比率将不同于单期套期保值比率。

### 21.2.3 考虑生产与替代投资机会的情况

小节 *A* 和 *B* 中考虑的所有模型都假设现货头寸是固定或预先确定的，因此忽略了生产。如前所述，这种假设对于金融期货可能是合适的。然而，当我们考虑商品期货时，应该考虑生产，此时现货头寸成为决策变量之一。在一个重要的章节中，Lence (1995) 将具有固定或预先确定现货头寸的模型扩展到包含生产的模型。在他的模型中，Lence (1995) 还纳入了投资于无风险资产和其他风险资产、借款以及交易成本的可能性。我们将在下文中简要讨论 Lence (1995) 考虑的模型。

Lence (1995) 考虑了一个决策者，其效用是期末财富 `$$U\left( {W_1 } \right)$$` 的函数，满足 `$$U^{\prime} > 0$$` 和 `$$U^{{\prime}{\prime} } < 0$$`。在决策日期 `$$\left( {t = 0} \right)$$`，决策者将生产 *Q* 单位商品，并在期末日期 `$$\left( {t = 1} \right)$$` 以随机的现金价格 `$$P_1$$` 出售。在决策日期，决策者可以以无风险借出利率 `$$\left( {R_L - 1} \right)$$` 借出 *L* 美元，以借款利率 `$$\left( {R_B - 1} \right)$$` 借入 *B* 美元，投资 *I* 美元于产生随机回报率 `$$\left( {R_I - 1} \right)$$` 的不同活动，并以期货价格 `$$F_0$$` 卖出 *X* 份期货合约。期货交易的交易成本为每单位商品交易 *f* 美元，在期末日期支付。因此，期末财富 `$$\left( {W_1 } \right)$$` 由下式给出：
`$$ W_1 = W_0 R = P_1 Q + \left( {F_0 - F_1 } \right)X - f\left| X \right| - R_B B + R_L L + R_I I, $$` (21.17)
其中 *R* 是多元化投资组合的回报。决策者将在以下限制条件下最大化期望效用：
`$$ \begin{array}{*{20}c} {W_0 + B \ge v\left( Q \right)Q + L + I,0 \le B \le k_B v\left( Q \right)Q,\,\,k_B \ge 0,} \\ {L \ge k_L F_0 \left| X \right|,\,\,k_L \ge 0,I \ge 0,} \\ \end{array} $$`
其中 `$$v\left( Q \right)$$` 是平均成本函数，`$$k_B$$` 是代理人可以借入的最大金额（以其初始财富的比例表示），`$$k_L$$` 是期货合约的安全边际。

利用这个框架，Lence (1995) 引入了两种机会成本：替代（次优）投资的机会成本 `$$\left( {c_{alt} } \right)$$` 和估计风险的机会成本 `$$\left( {e^{Bayes} } \right)$$`。³ 令 `$$R_{opt}$$` 为期望效用最大化策略的回报，令 `$$R_{alt}$$` 为特定替代（次优）投资策略的回报。替代投资策略的机会成本 `$$c_{alt}$$` 由下式给出：
`$$ E\left[ {U\left( {W_0 R_{opt} } \right)} \right] = E\left[ {U\left( {W_0 R_{alt} + c_{alt} } \right)} \right]. $$` (21.18)

换句话说，`$$c_{alt}$$` 是代理人投资于替代（次优套期保值）策略而非最优策略所需的最低确定净回报。使用 CARA 效用函数和一些模拟结果，Lence (1995) 发现期望效用最大化的套期保值比率与最小方差套期保值比率有显著差异。他还表明，在某些条件下，最优套期保值比率为零；即最优策略是根本不进行套期保值。



同样，估计风险`$e^{Bayes}$`的机会成本定义如下：
$$ E_\rho \left[ {E\left( {U\left\{ {W_0 \left[ {R_{opt} \left( \rho \right) - e_\rho^{Bayes} } \right]} \right\}} \right)} \right] = E_\rho \left[ {E\left( {U\left( {W_0 R_{opt}^{Bayes} } \right)} \right)} \right], $$ (21.19)
其中`$R_{opt} \left( \rho \right)$`是当代理人确切知道期货与现货价格相关性`$(\rho )$`的值时期望效用最大化的回报，`$R_{opt}^{Bayes}$`是当代理人仅知道相关性`$\rho$`的分布时期望效用最大化的回报，`$E_\rho \left[ . \right]$`是关于`$\rho$`的期望。利用模拟结果，Lence (1995)发现估计风险的机会成本可以忽略不计，因此使用复杂估计方法的价值也可以忽略不计。

## 21.3 估计最优套期保值比率的替代方法

在第 21.2 节中，我们讨论了推导最优套期保值比率的不同方法。然而，为了在实践中应用这些最优套期保值比率，我们需要估计这些比率。估计它们的方法有多种。本节我们将简要讨论这些估计方法。

### 21.3.1 最小方差（MV）套期保值比率的估计

#### 21.3.1.1 OLS 方法

估计 MV 套期保值比率的传统方法涉及使用 OLS 技术将现货价格的变化对期货价格的变化进行回归（例如，参见 Junkus 和 Lee 1985）。具体来说，回归方程可以写为：
$$ \Delta S_t = a_0 + a_1 \Delta F_t + e_t , $$ (21.20)
其中 MV 套期保值比率`$H_j$`的估计值由`$a_1$`给出。OLS 技术相当稳健且易于使用。然而，为了使 OLS 技术有效且高效，必须满足与 OLS 回归相关的假设。假设未完全满足的一种情况是回归中的误差项存在异方差性。这种情况将在后面讨论。

OLS 方法的另一个问题，正如 Myers 和 Thompson (1989)所指出的，在于它使用了无条件样本矩，而不是使用当前可用信息的条件样本矩。他们建议在方程（21.2a）中使用条件协方差和条件方差。在这种情况下，最优套期保值比率的条件版本（方程（21.2a））将采取以下形式：
$$ H_J^* = \frac{C_f }{{C_s }} = \frac{{Cov\left( {\Delta S,\Delta F} \right)|\Omega_{t - 1} }}{{Var\left( {\Delta F} \right)|\Omega_{t - 1} }}. $$ (21.2a*)
假设当前信息`$(\Omega_{t - 1} )$`包含一个变量向量`$(X_{t - 1} )$`，且现货和期货价格变化由以下均衡模型生成：
$$ \Delta S_t = X_{t - 1} \alpha + u_t , $$
$$ \Delta F_t = X_{t - 1} \beta + v_t . $$
在这种情况下，MV 套期保值比率的最大似然估计量由下式给出（参见 Myers 和 Thompson 1989）：
$$ \hat{h}|X_{t - 1} = \frac{{\hat{\sigma }_{uv} }}{{\hat{\sigma }_v² }}, $$ (21.21)
其中`$\hat{\sigma }_{uv}$`是残差`$u_t$`和`$v_t$`之间的样本协方差，`$\hat{\sigma }_v²$`是残差`$v_t$`的样本方差。通常，从方程（21.20）获得的 OLS 估计量将与方程（21.21）给出的估计量不同。为了使两个估计量相同，现货和期货价格必须由以下模型生成：
$$ \Delta S_t = \alpha_0 + u_t ,\quad \Delta F_t = \beta_0 + v_t . $$

换句话说，如果现货和期货价格遵循随机游走，那么无论是否有漂移，两个估计量将是相同的。否则，从 OLS 回归（21.18）估计的套期保值比率将不是最优的。现在我们展示如何使用 SAS 通过 OLS 方法估计套期保值比率。

#### 21.3.1.2 多元偏正态分布方法

估计 MV 套期保值比率的另一种方法涉及假设现货价格和期货价格遵循多元偏正态分布，如 Lien 和 Shrestha (2010)所建议。偏正态分布下的协方差矩阵估计可能与通常正态分布下的协方差矩阵估计不同，从而导致 MV 套期保值比率的不同估计。设`$Y$`是一个 k 维随机向量。如果其概率密度函数如下所示，则称`$Y$`具有偏正态分布：
$$ f_Y (y) = 2\phi_k \left( {y,\Omega_Y } \right)\Phi \left( {\alpha^t y} \right) $$
其中`$\alpha$`是一个 k 维列向量，`$\phi_k \left( {y,\Omega_Y } \right)$`是具有零均值和相关矩阵`$\Omega_Y$`的 k 维标准正态随机变量的概率密度函数，`$\Phi \left( {\alpha^t y} \right)$`是在`$\alpha^t y$`处评估的一维标准正态随机变量的概率分布函数。

#### 21.3.1.3 ARCH 和 GARCH 方法



自 ARCH 和 GARCH 模型发展以来，用于估计套期保值比率的 OLS 方法已被推广，以考虑式（21.20）中误差项的异方差特性。在这种情况下，估计套期保值比率时，使用的是来自 GARCH 模型的条件方差和协方差，而非无条件样本方差和协方差。如上所述，这种技术允许在套期保值期间更新套期保值比率。

考虑以下双变量 GARCH 模型（参见 Cecchetti 等人 1988；Baillie 和 Myers1991）：
$$ \left[ {\begin{array}{*{20}c} {\Delta S_t } \\ {\Delta F_t } \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} {\mu_1 } \\ {\mu_2 } \\ \end{array} } \right] + \left[ {\begin{array}{*{20}c} {e_{1t} } \\ {e_{2t} } \\ \end{array} } \right]\quad \Leftrightarrow \quad \Delta Y_t = \mu + e_t , $$
$$ e_t |\Omega_{t - 1} \ N\left( {0,H_t } \right),\quad H_t = \left[ {\begin{array}{*{20}c} {H_{11,t} } &amp; {H_{12,t} } \\ {H_{12,t} } &amp; {H_{22,t} } \\ \end{array} } \right], $$
$$ vec\left( {H_t } \right) = C + A\,vec\left( {e_{t - 1} e_{t - 1}^{\prime} } \right) + B\,\,vec\left( {H_{t - 1} } \right). $$ (21.22)

时间$t$的条件 MV 套期保值比率为$h_{t - 1} = H_{12,t} /H_{22,t}$。该模型允许套期保值比率随时间变化，从而产生一系列套期保值比率，而非整个套期保值期限内的单一比率。式（21.22）代表一个 GARCH 模型。如果`B`等于零，该 GARCH 模型将退化为 ARCH 模型。

该模型可以扩展以包含多种类型的现货和期货合约（参见 Sephton 1993a）。例如，考虑一个由现货小麦$(S_{1,t} )$、现货油菜籽$(S_{2t} )$、小麦期货$(F_{1t} )$和油菜籽期货$(F_{2t} )$组成的投资组合。那么我们有以下多变量 GARCH 模型：
$$ \left[ {\begin{array}{*{20}c} {\Delta S_{1t} } \\ {\Delta S_{2t} } \\ {\Delta F_{1t} } \\ {\Delta F_{2t} } \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} {\mu_1 } \\ {\mu_2 } \\ {\mu_3 } \\ {\mu_4 } \\ \end{array} } \right] + \left[ {\begin{array}{*{20}c} {e_{1t} } \\ {e_{2t} } \\ {e_{3t} } \\ {e_{4t} } \\ \end{array} } \right]\quad \Leftrightarrow \quad \Delta Y_t = \mu + e_t ,\quad e_t |\Omega_{t - 1} \ N\left( {0,H_t } \right). $$

MV 套期保值比率可以使用与上述类似的技术进行估计。例如，条件 MV 套期保值比率由现货和期货价格变化的条件协方差除以期货价格变化的条件方差给出。现在我们展示如何使用 SAS 来估计 ARCH 和 GARCH 模型下的比率。

#### 21.3.1.4 状态转换 GARCH 模型

上述讨论的 GARCH 模型可以通过允许状态转换进一步扩展，如 Lee 和 Yoder（2007）所建议。在该模型下，数据生成过程可以处于由状态变量$s_t = \left\{ {1,\,2} \right\}$表示的两种状态或状态之一，该变量被假定遵循一阶马尔可夫过程。状态转移概率被假定遵循逻辑分布，其中转移概率由下式给出
$$ {\text{Pr}}\left( {s_t = 1|s_{t - 1} = 1} \right) = \frac{{e^{p_0 } }}{{1 + e^{p_0 } }}\quad \&amp; \quad {\text{Pr}}\left( {s_t = 2|s_{t - 1} = 2} \right) = \frac{{e^{q_0 } }}{{1 + e^{q_0 } }}. $$
条件协方差矩阵由下式给出
$$ H_{t,s_t } = \left[ {\begin{array}{*{20}c} {h_{1,t,s_t } } &amp; 0 \\ 0 &amp; {h_{2,t,s_t } } \\ \end{array} } \right]\left[ {\begin{array}{*{20}c} 1 &amp; {\rho_{t,s_t } } \\ {\rho_{t,s_t } } &amp; 1 \\ \end{array} } \right]\left[ {\begin{array}{*{20}c} {h_{1,t,s_t } } &amp; 0 \\ 0 &amp; {h_{2,t,s_t } } \\ \end{array} } \right] $$
其中
$$ \begin{aligned} &amp; h_{1,t,s_t }² = \gamma_{1,s_t } + \alpha_{1,s_t } e_{1.t - 1}² + \beta_{1,s_t } h_{1,t - 1}² \\ &amp; h_{2,t,s_t }² = \gamma_{2,s_t } + \alpha_{2,s_t } e_{2.t - 1}² + \beta_{2,s_t } h_{2,t - 1}² \\ &amp; \rho_{t,s_t } = \left( {1 - \theta_{1,s_t } - \theta_{2,s_t } } \right)\rho + \theta_{1,s_t } \rho_{t - 1} + \theta_{2,s_t } \phi_{t - 1} \\ &amp; \phi_{t - 1} = \frac{{\sum_{j = 1}² {\varepsilon_{1,t - j} \varepsilon_{2,t - j} } }}{{\sqrt {\left( {\sum_{j = 1}² {\varepsilon_{1,t - j}² } } \right)\left( {\sum_{j = 1}² {\varepsilon_{2,t - j}² } } \right)} }},\quad \varepsilon_{i,t} = \frac{{e_{i,t} }}{{h_{it} }},\quad \theta_1 ,\theta_2 \ge 0\quad \&amp; \quad \theta_1 + \theta_2 \le 1 \\ \end{aligned} $$

一旦估计出条件协方差矩阵，时变条件 MV 套期保值比率即由现货和期货收益率之间的协方差除以期货收益率的方差给出。

#### 21.3.1.5 随机系数方法

处理异方差还有另一种方法。这涉及使用 Grammatikos 和 Saunders（1983）建议的随机系数模型。该模型采用式（21.20）的以下变体：
$$ \Delta S_t = \beta_0 + \beta_t \Delta F_t + e_t , $$ (21.23)
其中套期保值比率$\beta_t = \overline{\beta } + v_t$被假定为随机的。在某些情况下，这种随机系数模型可以提高套期保值策略的有效性。然而，即使可以在套期保值比率的估计中对随机性进行修正，该技术也不允许套期保值比率随时间更新。

#### 21.3.1.6 协整与误差修正方法

迄今为止描述的技术没有考虑现货价格和期货价格序列可能是非平稳的可能性。如果这些序列具有单位根，那么这将引发一个不同的问题。如果这两个序列如 Engle 和 Granger（1987）所定义的那样是协整的，那么回归式（21.20）将是误设的，必须在方程中包含一个误差修正项。由于套利条件将现货和期货价格联系在一起，它们在长期内不可能偏离太远。因此，如果两个序列都遵循随机游走，那么我们预期这两个序列是协整的，在这种情况下，我们需要估计误差修正模型。这就需要使用协整分析。



协整分析包含两个步骤。首先，必须对每个序列进行单位根检验（例如，参见 Dickey 和 Fuller 1981；Phillips 和 Perron 1988）。其次，如果发现两个序列都具有单个单位根，则必须进行协整检验（例如，参见 Engle 和 Granger 1987；Johansen 和 Juselius 1990；以及 Osterwald-Lenum 1992）。

如果发现现货价格和期货价格序列是协整的，那么套期保值比率可以通过两个步骤来估计（参见 Ghosh 1993；Chou 等人 1996）。第一步涉及估计以下协整回归：

$$ S_t = a + bF_t + u_t . $$ (21.24)

第二步涉及估计以下误差修正模型：

$$ \Delta S_t = \rho u_{t - 1} + \beta \Delta F_t + \sum_{i = 1}^m {\delta_i \Delta F_{t - i} } + \sum_{j = 1}^n {\theta_i \Delta S_{t - j} } + e_j , $$ (21.25)

其中 `u_t` 是来自协整回归的残差序列。套期保值比率的估计值由 `\beta` 的估计值给出。一些研究人员（例如，参见 Lien 和 Luo 1993b）假设长期协整关系为 `(S_t - F_t )`，并估计以下误差修正模型：

$$ \Delta S_t = \rho \left( {S_{t - 1} - F_{t - 1} } \right) + \beta \Delta F_t + \sum_{i = 1}^m {\delta_i \Delta F_{t - i} } + \sum_{j = 1}^n {\theta_i \Delta S_{t - j} } + e_j . $$ (21.26)

或者，Chou 等人 (1996) 建议按如下方式估计误差修正模型：

$$ \Delta S_t = \alpha \hat{u}_{t - 1} + \beta \Delta F_t + \sum_{i = 1}^m {\delta_i \Delta F_{t - i} } + \sum_{j = 1}^n {\theta_i \Delta S_{t - j} } + e_j , $$ (21.27)

其中 `\hat{u}_{t - 1} = S_{t - 1} - \left( {a + bF_{t - 1} } \right)`；即，序列 `\hat{u}_t` 是来自公式 (21.24) 的估计残差序列。套期保值比率由公式 (21.26) 中的 `\beta` 给出。

Kroner 和 Sultan (1993) 将误差修正模型与 Cecchetti 等人 (1988) 以及 Baillie 和 Myers (1991) 考虑的 GARCH 模型相结合，以估计最优套期保值比率。具体来说，他们使用以下模型：

$$ \left[ {\begin{array}{*{20}c} {\Delta \log_e \left( {S_t } \right)} \\ {\Delta \log_e \left( {F_t } \right)} \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} {\mu_1 } \\ {\mu_2 } \\ \end{array} } \right] + \left[ {\begin{array}{*{20}c} {\alpha_s \left( {\log_e \left( {S_{t - 1} } \right) - \log_e \left( {F_{t - 1} } \right)} \right)} \\ {\alpha_f \left( {\log_e \left( {S_{t - 1} } \right) - \log_e \left( {F_{t - 1} } \right)} \right)} \\ \end{array} } \right] + \left[ {\begin{array}{*{20}c} {e_{1t} } \\ {e_{2t} } \\ \end{array} } \right], $$ (21.28)

其中误差过程遵循 GARCH 过程。如前所述，时间 `(t - 1)` 的套期保值比率由 `h_{t - 1} = H_{12,t} /H_{22,t}` 给出。

### 21.3.2 最优均值-方差和夏普套期保值比率的估计

最优均值-方差和夏普套期保值比率分别由公式 (21.4) 和 (21.7) 给出。这些套期保值比率可以通过简单地用样本矩替换理论矩来估计。例如，预期收益可以用样本平均收益替换，标准差可以用样本标准差替换，相关性可以用样本相关性替换。

### 21.3.3 最大期望效用套期保值比率的估计

最大期望效用套期保值比率涉及期望效用的最大化。这需要估计现货和期货价格变化的分布。一旦估计出分布，就需要使用数值技术来获得最优套期保值比率。Cecchetti 等人 (1988) 描述了这样一种方法，其中使用 ARCH 模型来估计所需的分布。

### 21.3.4 基于均值扩展基尼系数的套期保值比率的估计

MEG 套期保值比率涉及最小化以下 MEG 系数：

$$ \Gamma_v \left( {R_h } \right) = - vCov\left( {R_h ,\left( {1 - G\left( {R_h } \right)} \right)^{v - 1} } \right). $$

为了估计 MEG 系数，我们需要估计累积概率密度函数 `G\left( {R_h } \right)`。累积概率密度函数通常通过对套期保值组合的观测收益率进行排序来估计。该过程的详细描述可以在 Kolb 和 Okunev (1992) 中找到，我们在此简要描述该过程。

累积概率分布使用排名估计如下：

$$ G\left( {R_{h,i} } \right) = \frac{{Rank\left( {R_{h,i} } \right)}}{N}, $$

其中 `N` 是样本量。一旦我们有了概率分布函数的序列，MEG 就可以通过用样本协方差替换理论协方差来估计，如下所示：

$$ \varGamma_{v}^{sample} \left( {R_{h} } \right) = - \frac{v}{N}\sum\limits_{i = 1}^{N} {\left( {R_{h,i} - \overline{R}_{h} } \right)\left( {\left( {1 - G\left( {R_{h,i} } \right)} \right)^{v - 1} - \varTheta } \right)} , $$ (21.29)

其中

$$ \overline{R}_{h} = \frac{1}{N}\sum\limits_{i = 1}^{N} {R_{h,i} } \quad {\text{and}}\quad \varTheta = \frac{1}{N}\sum\limits_{i = 1}^{N} {\left( {1 - G\left( {R_{h,i} } \right)} \right)^{v - 1} } . $$

最优套期保值比率现在由最小化估计 MEG 的套期保值比率给出。由于没有解析解，需要应用数值方法来获得最优套期保值比率。这种方法有时被称为经验分布法。



或者，可以使用 Shalit (1995)提出的工具变量法来求解 MEG 套期保值比率。Shalit 的方法为 MEG 套期保值比率提供了以下解析解：
$$ h^{IV} = \frac{{Cov\left( {S_{t + 1} ,\left[ {1 - G\left( {F_{t + 1} } \right)} \right]^{\upsilon - 1} } \right)}}{{Cov\left( {F_{t + 1} ,\left[ {1 - G\left( {F_{t + 1} } \right)} \right]^{\upsilon - 1} } \right)}}. $$

需要注意的是，为使工具变量法有效，终端财富$$(W_{t + 1} )$$的累积分布函数应与期货价格$$(F_{t + 1} )$$的累积分布相似；即$$G\left( {W_{t + 1} } \right) = G\left( {F_{t + 1} } \right)$$。Lien 和 Shaffer (1999)发现，基于工具变量的套期保值比率$$(h^{IV} )$$与最小 MEG 套期保值比率存在显著差异。

Lien 和 Luo (1993a)提出了一种估计 MEG 套期保值比率的替代方法。该方法涉及使用非参数核函数估计累积分布函数，而非使用上述的秩函数。

关于 M-MEG 套期保值比率的估计，可以遵循经验分布方法或非参数核方法来估计 MEG 系数。然后，可以使用数值方法来估计使公式 (21.10) 给出的目标函数最大化的套期保值比率。

### 21.3.5 基于广义半方差的套期保值比率估计

广义半方差可以从样本中使用以下样本对应公式进行估计：
$$ V_{\delta ,\alpha }^{sample} \left( {R_h } \right) = \frac{1}{N}\sum_{i = 1}^N {\left( {\delta - R_{h,i} } \right)^\alpha } U\left( {\delta - R_{h,i} } \right), $$ (21.30)
其中
$$ U\left( {\delta - R_{h,i} } \right) = \left\{ {\begin{array}{*{20}c} {1\,\,{\text{当}}\,\,\delta \ge R_{h,i} } \\ {0\,\,{\text{当}}\,\,\delta < R_{h,i} } \\ \end{array} } \right.. $$

与 MEG 技术类似，最优 GSV 套期保值比率可以通过选择使样本 GSV $$V_{\delta ,\alpha }^{sample} \left( {R_h } \right)$$ 最小化的套期保值比率来估计。可以使用数值方法来搜索最优套期保值比率。类似地，M-GSV 套期保值比率可以通过最小化公式 (21.12) 给出的均值-风险函数来获得，其中套期保值组合的预期收益由样本平均收益替代，GSV 由样本 GSV 替代。

或者，可以使用 Lien 和 Tse (2000)提出的核密度估计方法来估计 GSV，并可以使用数值技术来寻找最优 GSV 套期保值比率。除了使用核方法，也可以采用条件异方差模型来估计密度函数。这就是 Lien 和 Tse (1998)所使用的方法。

## 21.4 OLS、GARCH 和 CECM 模型在估计最优套期保值比率中的应用^(³⁹)

在本节中，我们应用 OLS、GARCH 和 CECM 模型，通过 R 语言来估计最优套期保值比率。从 Datastream 数据库收集了标普 500 指数及其期货的月度数据，样本包含从 2005 年 1 月 31 日至 2020 年 8 月 31 日的 188 个观测值。首先，我们使用 OLS 方法，通过将现货价格的变化对期货价格的变化进行回归来估计最优套期保值比率。从 OLS 技术获得的套期保值比率估计值报告在表 21.2 中。如表 21.2 所示，我们可以看到标普 500 指数的套期保值比率在 1%的显著性水平上显著不等于零。此外，估计的套期保值比率（由$$\varDelta F_{t} $$的系数表示）通常小于 1。

**表 21.2** 使用传统回归模型的套期保值比率系数

| 变量 | 估计值 | 标准误 | t 值 | p 值 |
| --- | --- | --- | --- | --- |
| 截距 | 0.1984 | 0.2729 | 0.73 | 0.4680 |
| $$\varDelta F_{t} $$ | 0.9851 | 0.0034 | 292.53 | <0.0001 |

其次，我们应用带有异方差误差项的传统回归模型来估计套期保值比率。这里，将现货价格的变化对期货价格的变化进行回归的 AR(2)-GARCH(1, 1)模型设定如下，
$$ \varDelta S_{t} = a_{0} + a_{1} \varDelta F_{t} + e_{t} , e_{t} = \varepsilon_{t} - \varphi_{1} e_{t - 1} - \varphi_{2} e_{t - 2} $$
$$ \varepsilon_{t} = \sqrt {h_{t} } \epsilon_{t} ,h_{t} = \omega + \alpha_{1} \varepsilon_{t - 1}^{2} + \beta_{1} h_{t - 1} $$
其中$$\epsilon_{t} \sim N\left( {0,1} \right). $$ AR(2)-GARCH(1, 1)模型的估计结果如表 21.3 所示。如表 21.3 所示，AR(2)-GARCH(1, 1)模型的系数估计值在 1%的显著性水平上均显著不等于零。这一发现表明了在传统回归模型中捕捉异方差误差结构的重要性。此外，使用 AR(2)-GARCH(1, 1)模型的传统回归的套期保值比率高于标普 500 期货合约的 OLS 套期保值比率。

**表 21.3** 使用带有异方差误差的传统回归模型的套期保值比率系数

| 变量 | 估计值 | 标准误 | t 值 | p 值 |
| --- | --- | --- | --- | --- |
| 截距 | 0.0490 | 0.0144 | 3.41 | 0.0007 |
| $$\varDelta F_{t} $$ | 0.9994 | 0.0008 | 1179.59 | <0.0001 |
| $$e_{t - 1}$$ | −0.9873 | 0.0109 | −90.29 | <0.0001 |
| $$e_{t - 2}$$ | −0.9959 | 0.0145 | −68.83 | <0.0001 |
| $$\omega$$ | 0.0167 | 0.0098 | 1.71 | 0.0866 |
| $$\varepsilon_{t - 1}²$$ | 0.3135 | 0.0543 | 5.78 | <0.0001 |
| $$h_{t - 1}$$ | 0.6855 | 0.0530 | 12.94 | <0.0001 |



接下来，我们将应用 CECM 模型来估计最优对冲比率。在此，我们将进行标准的增广迪基-富勒（ADF）单位根检验以及菲利普斯和乌利亚里斯（1990）残差协整检验，并展示通过误差修正模型（ECM）估计的最优对冲比率。我们应用增广迪基-富勒（ADF）回归来检验单位根的存在。如表 21.4 的 A 部分所示，ADF 检验统计量表明，对于变量的水平值，不能拒绝存在单位根的原假设。使用差分数据，表 21.4 的 B 部分所示的计算 ADF 检验统计量表明，在 1%的显著性水平下，可以拒绝原假设。由于一阶差分产生了平稳性，我们可以得出结论，每个序列都是单整 I(1)过程，这是检验协整关系存在的必要条件。然后，我们应用菲利普斯和乌利亚里斯（1990）残差协整检验来检验协整关系的存在。表 21.4 的 C 部分报告了菲利普斯-乌利亚里斯协整检验的结果。菲利普斯-乌利亚里斯协整检验的原假设是不存在协整关系。检验结果表明，在 1%的显著性水平下，拒绝了不存在协整关系的原假设。这表明现货标普 500 指数与标普 500 指数期货存在协整关系。

表 21.4
单位根和残差协整检验结果

| 变量 | ADF 统计量 | 滞后参数 | p 值 |
| --- | --- | --- | --- |
| *A 部分. 水平数据* | | | |
| 现货 | −1.3353 | 1 | 0.8542 |
| 期货 | −1.3458 | 1 | 0.8498 |
| *B 部分. 一阶差分数据* | | | |
| 现货 | −10.104 | 1 | <0.01 |
| 期货 | −10.150 | 1 | <0.01 |
| *C 部分. 菲利普斯-乌利亚里斯协整检验* | | | |
| 菲利普斯-乌利亚里斯去均值 | −60.783 | 1 | <0.01 |

最后，我们应用公式（21.17）形式的 ECM 模型来估计最优对冲比率。表 21.5 显示，误差修正项`$\hat{u}_{t - 1}$`的系数在 1%的显著性水平下显著不为零。这表明估计误差修正模型的重要性，特别是传统回归模型中不能忽略长期均衡误差项。此外，对于标普 500 期货合约，ECM 对冲比率高于传统的 OLS 对冲比率。这一发现与 Lien（1996, 2004）的结果一致，他们认为如果不考虑协整关系，最小方差（MV）对冲比率会更小。

表 21.5
对冲比率系数的误差修正估计

| 变量 | 估计值 | 标准误 | t 比率 | p 值 |
| --- | --- | --- | --- | --- |
| `$\varDelta F_{t} $` | 0.9892 | 0.0031 | 316.60 | <0.001 |
| `$\hat{u}_{t - 1}$` | −0.3423 | 0.0571 | −5.99 | <0.001 |

## 21.5 对冲期限、期货合约到期日、数据频率与对冲有效性

在本节中，我们将讨论对冲期限（对冲期）长度、期货合约到期日、数据频率（例如，每日、每周、每月或每季度）与对冲有效性之间的关系。

由于有许多期货合约（具有不同的到期日）可用于对冲，问题在于最小方差（MV）对冲比率是否取决于用于对冲的期货合约的到期时间。Lee 等人（1987）发现，MV 对冲比率随着到期日的临近而增加。这意味着，如果我们使用最接近到期的期货合约进行对冲，那么与使用到期日更长的期货合约相比，MV 对冲比率会更大。

除了使用不同到期日的期货合约外，我们还可以使用不同频率的数据来估计 MV 对冲比率。例如，用于估计最优对冲比率的数据可以是每日、每周、每月或每季度的。同时，对冲期限可以从几个小时到一个多月不等。问题在于所使用的数据频率与对冲期限长度之间是否存在关系。

Malliaris 和 Urrutia（1991）以及 Benet（1992）利用公式（21.20）和每周数据来估计最优对冲比率。根据 Malliaris 和 Urrutia（1991）的研究，当对冲期限为一周时，事前对冲比对冲期限为四周时更有效。Benet（1992）发现，较短的对冲期限（四周）比较长的对冲期限（八周和十二周）更有效（在事前检验中）。这些实证结果似乎与以下观点一致：在估计 MV 对冲比率时，对冲期限的长度必须与所使用的数据频率相匹配。

将对冲期限长度与数据频率相匹配存在一个潜在问题。例如，考虑对冲期限为三个月（一个季度）的情况。在这种情况下，我们需要使用季度数据来匹配对冲期限的长度。换句话说，在估计公式（21.20）时，我们必须使用现货和期货价格的季度变化。因此，如果我们有五年的数据，那么我们将有 19 个不重叠的价格变化，导致样本量为 19。然而，如果对冲期限是一周而不是三个月，那么对于同样的五年数据，我们将得到大约 260 个不重叠的价格变化（样本量为 260）。因此，匹配方法会导致较长对冲期限的样本量减少。

解决这个问题的一种方法是使用重叠的价格变化。例如，Geppert（1995）在估计基于回归的 MV 对冲比率时，对*k*期对冲期限使用了*k*期差分。由于 Geppert（1995）使用了大约 13 个月的数据来估计对冲比率，他采用了重叠差分以消除差分导致的样本量减少。然而，这将导致观测值相关而非独立，并且需要在估计对冲比率时使用具有自相关误差的回归。



为了消除自相关误差问题，Geppert (1995) 提出了一种基于协整和单位根过程的方法。我们将简要描述他的方法。假设现货和期货价格（两者都是单位根过程）是协整的。在这种情况下，期货和现货价格可以由以下过程描述（参见 Stock 和 Watson 1988；Hylleberg 和 Mizon 1989）：

$$ S_t = A_1 P_t + A_2 \tau_t , $$ (21.31a)

$$ F_t = B_1 P_t + B_2 \tau_t , $$ (21.31b)

$$ P_t = P_{t - 1} + w_t , $$ (21.31c)

$$ \tau_t = \alpha_1 \tau_{t - 1} + v_t ,\quad 0 \le \left| {\alpha_1 } \right| < 1, $$ (21.31d)

其中 `P_t` 和 `\tau_t` 是驱动现货和期货价格的永久性和暂时性因素，`w_t` 和 `v_t` 是白噪声过程。注意，`P_t` 遵循纯随机游走过程，而 `\tau_t` 遵循平稳过程。那么，对于 *k* 期对冲期限的 MV 对冲比率由下式给出（参见 Geppert 1995）：

$$ H_J^* = \frac{{A_1 B_1 k\sigma_w² + 2A_2 B_2 \left( {\frac{{\left( {1 - \alpha^k } \right)}}{1 - \alpha² }} \right)\sigma_v² }}{{B_1² k\sigma_w² + 2B_2² \left( {\frac{{\left( {1 - \alpha^k } \right)}}{1 - \alpha² }} \right)\sigma_v² }}. $$ (21.32)

使用公式 (21.32) 而非使用非重叠价格变化进行回归的一个优点是，它避免了与非重叠差分相关的样本量减少问题。

另一种将数据频率与对冲期限匹配的方法是使用小波将时间序列分解为不同频率，正如 Lien 和 Shrestha (2007) 所建议的那样。这种分解可以在不损失样本量的情况下完成（详情参见 Lien 和 Shrestha (2007)）。例如，每日现货和期货收益率序列可以使用最大重叠离散小波变换 (MODWT) 分解如下：

$$ R_{s,t} = B_{J,t}^s + D_{J,t}^s + D_{J - 1,t}^s + \cdots + D_{1,t}^s $$

$$ R_{f,t} = B_{J,t}^f + D_{J,t}^f + D_{J - 1,t}^f + \cdots + D_{1,t}^f $$

其中 `D_{j,t}^s` 和 `D_{j,t}^f` 分别是时间尺度长度为 `2^{j - 1}` 天的现货和期货收益率序列。⁴ 类似地，`B_{J,t}^s` 和 `B_{J,t}²` 代表对应于 `2^J` 天及更长时间尺度的现货和期货收益率序列。现在，我们可以运行以下回归来找到对冲期限等于 `2^{j - 1}` 天的对冲比率：

$$ D_{j,t}^s = \theta_{j,0} + \theta_{j,1} D_{j,t}^f + e_j $$ (21.33)

其中对冲比率的估计值由 `\theta_{j,1}` 的估计值给出。

## 21.6 总结与结论

在本章中，我们回顾了推导最优对冲比率的各种方法，这些方法总结在附录 21.1 中。这些方法可以分为基于均值-方差的方法、期望效用最大化方法、基于均值扩展基尼系数的方法和基于广义半方差的方法。如果期货价格遵循纯鞅过程，并且期货和现货价格是联合正态分布的，那么所有这些方法都将得出与传统最小方差 (MV) 对冲比率相同的对冲比率。然而，如果这些条件不成立，那么基于各种方法的对冲比率将会不同。

MV 对冲比率是理解最深入、使用最广泛的对冲比率。由于 MV 对冲比率的统计特性是众所周知的，因此可以对 MV 对冲比率进行统计假设检验。例如，我们可以检验最优 MV 对冲比率是否与朴素对冲比率相同。由于 MV 对冲比率忽略了期望收益，除非期货价格遵循纯鞅过程，否则它将与均值-方差分析不一致。此外，如果鞅和正态性条件不成立，那么 MV 对冲比率将与期望效用最大化原则不一致。紧随 MV 对冲比率之后的是均值-方差对冲比率。即使这种对冲比率在推导最优对冲比率时包含了期望收益，除非正态性条件成立或效用函数是二次的，否则它将与期望最大化原则不一致。

为了使对冲比率与期望效用最大化原则一致，我们可以通过最大化期望效用来推导最优对冲比率。然而，要实施这种方法，我们需要假设一个特定的效用函数，并且需要对收益分布做出假设。因此，不同的效用函数将导致不同的最优对冲比率。此外，此类对冲比率的解析解是未知的，需要应用数值方法。



近期，推导最优套期保值比率的新方法已被提出。这些方法包括基于均值-基尼系数的套期保值比率、基于半方差的套期保值比率以及基于风险价值的套期保值比率。这些套期保值比率与二阶随机占优原则一致。因此，这类套期保值比率具有很强的普适性，因为它们与期望效用最大化原则相符，并且对效用函数的假设非常少。唯一的要求是边际效用为正，且效用函数的二阶导数为负。然而，这两种套期保值比率都无法导出唯一的套期保值比率。例如，基于均值-基尼系数的套期保值比率取决于风险厌恶参数（`$$\nu$$`），而基于半方差的套期保值比率则取决于风险厌恶参数（`$$\alpha$$`）和目标收益率（`$$\delta$$`）。但需要注意的是，基于半方差的套期保值比率在某种程度上具有吸引力，因为半方差作为风险度量方式，与个人感知的风险是一致的。同样的论点也适用于基于风险价值的套期保值比率。

就最优套期保值比率的推导而言，几乎所有推导都未纳入交易成本。此外，这些推导不允许投资于现货和相应期货合约之外的证券。正如 Lence (1995) 所示，一旦我们放宽这些传统假设，由此得到的最优套期保值比率可能与传统假设下得到的结果大相径庭。Lence (1995) 的结果基于特定的效用函数以及关于收益分布的其他一些假设。这些结果是否同样适用于基于均值扩展基尼系数和基于半方差的套期保值比率，仍有待观察。

在本章中，我们还回顾了估计最优套期保值比率的各种方法，总结见附录 21.2。就传统均值-方差套期保值比率的估计而言，文献中已提出大量方法。这些方法从简单的回归方法到复杂的协整异方差方法（包含状态转换），其中一些估计方法还包括核密度函数法和经验分布法。除了许多基于均值-方差的套期保值比率外，估计过程都涉及数值技术的使用。这与大多数最优套期保值比率公式没有封闭解析表达式这一事实有关。同样需要提及的是，基于其特定模型，Lence (1995) 发现复杂精密的估计方法的价值微乎其微。此类结果是否同样适用于基于均值扩展基尼系数和基于半方差的套期保值比率，仍有待观察。

在本章中，我们还讨论了最优均值-方差套期保值比率与套期保值期限之间的关系。我们认为这种关系尚未得到充分探讨，未来可以进一步发展。例如，我们想知道当套期保值期限变长时，最优套期保值比率是否会趋近于朴素套期保值比率。

从本次综述中我们学到的主要一点是：如果期货价格遵循纯鞅过程，且收益率服从联合正态分布，那么所有不同的套期保值比率都与传统的均值-方差套期保值比率相同，后者计算简单且易于理解。然而，如果这两个条件不成立，那么就会存在许多最优套期保值比率（取决于试图优化哪个目标函数），并且没有单一的最优套期保值比率明显优于其他比率。因此，需要进一步研究来统一这些不同的套期保值比率方法。

对于那些对该领域研究感兴趣的人，我们最后想指出，需要深入理解金融经济理论和计量经济学方法。此外，良好的数据分析和计算机编程背景也会有所帮助。

脚注 12© 作者，经 Springer Nature Switzerland AG 2023 独家许可 J. Lee 等。Excel VBA、Python 和 R 精要[`doi.org/10.1007/978-3-031-14283-3_22`](https://doi.org/10.1007/978-3-031-14283-3_22)

# 22. 联立方程在金融研究中的应用：方法与实证结果

作者：傅来·林，台湾大叶大学；约翰·李^(1  )；周然·张^(2  )；丽珍·高^(3  )；成飞·李^(4  )
(1)PBBEF 研究中心，美国新泽西州莫里斯普莱恩斯
(2)国立清华大学，台湾新竹
(3)德明科技大学财务金融学院，台湾台北市
(4)罗格斯商学院，新泽西州立大学，美国新泽西州北布伦瑞克
约翰·李（通讯作者）邮箱：johnleeexcelvba@gmail.com
周然·张邮箱：jrchang@mx.nthu.edu.tw
丽珍·高邮箱：ljkao@gs.takming.edu.tw
成飞·李邮箱：cflee@business.rutgers.edu

## 22.1 引言



联立方程模型在金融文献中已被广泛采用。有观点认为，公司决策、公司特征与公司绩效之间的关系，尤其是其相互作用，应当被同时确定。Lee 等人（2019）在第 4 章中讨论了联立方程组的概念，包括基本定义、设定、识别和估计方法，并提供了该系统在金融研究中的应用实例。一些论文研究了公司资本结构、投资与股利政策之间的相互关系（例如，Grabowski and Mueller 1972; Higgins 1972; Fama 1974; McCabe 1979; Peterson and Benesh 1983; Switzer 1984; Fama and French 2002; Gugler 2003; MacKay and Phillips 2005; Aggarwal and Kyaw 2010; Harford et al. 2014），鉴于这些决策是同时确定的。此外，董事会构成（或所有权）与公司绩效之间的相互关系也常通过联立方程进行研究（例如，Loderer and Martin 1997; Demsetz and Villalonga 2001; Bhagat and Black 2002; Prevost et al. 2002; Woidtke 2002; Boone et al. 2007; Fich and Shivdasani 2007; Ferreira and Matos 2008; Ye 2012）。除了上述研究，许多其他研究问题也在其论文中应用了联立方程模型，因为公司决策、特征和绩效可能是共同决定的。

从实证角度看，对联立方程使用普通最小二乘法（`OLS`）估计会产生有偏且不一致的估计量，因为其违反了回归项与扰动项不相关的假设。工具变量（`IV`）类估计量，如两阶段最小二乘法（`2SLS`）和三阶段最小二乘法（`3SLS`）估计，通常用于处理这种内生性问题。Wang（2015）回顾了金融研究中用于纠正内生性的工具变量方法。Hansen（1982）提出的`GMM`估计量也基于正交条件，并提供了另一种解决方案。与传统的`IV`类估计量相比，`GMM`估计量使用了一个考虑时间依赖性、异方差性或自相关的权重矩阵。尽管许多金融研究承认由遗漏变量、测量误差和/或联立性引起的内生性问题的存在，但很少有研究提供所选估计方法（例如，`2SLS`、`3SLS`和/或`GMM`）的理由。Lee and Lee（2020）的几章内容讨论了如何将不同的方法论应用于金融和会计研究主题。事实上，在不同的假设下，联立方程的不同估计方法并非完美的替代品。因此，我们需要通过一些相关的统计检验来详细审查哪种方法最适合模型选择。此外，金融研究中的工具变量通常是任意选择的。因此，我们比较了在不同条件下`2SLS`、`3SLS`和`GMM`方法之间的差异，并给出了工具变量有效性的相关检验。

本章结构如下。第 22.2 节回顾了联立方程模型在资本结构决策中的应用文献。第 22.3 节讨论了应用于估计联立方程模型的`2SLS`、`3SLS`和`GMM`方法。第 22.4 节阐述了应用联立方程研究投资、融资和股利决策之间相互作用的实例。结论见第 22.5 节。

## 22.2 文献综述

联立方程模型被应用于资本结构决策。Harvey 等人（2004）通过估计一个`3SLS`回归模型，探讨了债务、所有权结构和公司价值之间潜在的内生性关系。他们发现，债务可以缓解新兴市场公司的代理问题和信息问题。Billett 等人（2007）认为，公司财务政策（包括杠杆选择、债务期限和契约）是共同决定的，因此在联立方程估计中应用了`GMM`。他们发现，契约可以缓解高增长公司的债务代理成本。Berger and Bonaccorsi di Patti（2006）认为，代理成本假说预测杠杆会影响公司绩效，但公司绩效也会影响资本结构的选择。为了解决公司绩效与资本结构之间的这种反向因果关系问题，他们使用`2SLS`来估计联立方程模型。他们还使用`3SLS`进行了估计，主要发现并未改变，即更高的杠杆与更高的利润效率相关。出于类似的原因，Ruland and Zhou（2005）考虑了公司超额价值与杠杆之间的潜在内生性，并使用`2SLS`发现，与专业化公司相比，多元化公司的价值随着杠杆的增加而增加。Aggarwal and Kyaw（2010）通过使用`2SLS`认识到资本结构与股利支付政策之间的相互依存关系，并发现跨国公司的债务比率显著低于国内公司，且支付更高的股利。MacKay and Phillips（2005）使用`GMM`发现，金融结构、技术和风险在行业内是共同决定的。



此外，联立方程模型被应用于研究企业主要政策之间相互关系的文献中。Higgins (1972)、Fama (1974) 以及 Morgan 和 Saint-Pierre (1978) 研究了投资决策与股利决策之间的关系。Grabowski 和 Mueller (1972) 考察了投资、股利和研发（R&D）之间的相互关系。Fama 和 French (2002) 考虑了股利与融资决策之间的相互作用。Dhrymes 和 Kurz (1967)、McDonald 等人 (1975)、McCabe (1979)、Peterson 和 Benesh (1983) 以及 Switzer (1984) 认为投资决策与融资决策和股利决策相关。Lee 等人 (2016) 使用 GMM 方法实证研究了投资、融资和股利决策之间的相互关系。Harford 等人 (2014) 使用联立方程框架并进行 2SLS 估计，考察了企业现金持有量与其债务期限之间的相互依赖性。此外，Lee 和 Lin (2020) 从理论上研究了如何通过联立方程系统中的过度识别信息来识别股利和投资决策中误差估计的未知方差。

上述金融文献综述表明，许多研究承认存在由遗漏变量、测量误差和/或联立性引起的内生性问题，然而，很少有研究提供所选估计方法（例如，2SLS、3SLS 和/或 GMM）的理由。事实上，不同的联立方程估计方法具有不同的假设，因此它们并非完美的替代品。例如，3SLS 作为一种完全信息估计方法，其估计的参数在渐近意义上比有限信息方法（例如，2SLS）更有效，尽管 3SLS 容易受到模型设定误差的影响。因此，要全面分析哪种方法最适合模型选择，需要进行一些思考和相关的统计检验。此外，金融研究中使用的工具变量通常是任意选择的。因此，在第 22.3 节中，我们将讨论 2SLS、3SLS 和 GMM 方法之间的差异，介绍不同条件下的适用方法，并介绍工具变量有效性的相关检验。

## 22.3 方法论

在本节中，我们回顾并讨论了应用于估计联立方程模型的 2SLS、3SLS 和 GMM 方法。假设变量 `y` 的一组观测值独立地从依赖于未知参数向量 `β` 的概率分布中抽取。估计参数 `β` 的一种通用方法是基于最大似然（ML）估计。ML 估计背后的直觉是为其指定一个概率分布，然后找到一个估计值 `β̂`，使得数据最有可能被观测到。最大似然方法的缺点是我们必须为数据指定一个完整的概率分布。在这里，我们介绍一种称为广义矩方法（GMM）的替代参数估计方法。GMM 估计由 Hansen (1982) 形式化，是经济学和金融学中最广泛使用的估计方法之一。与 ML 估计相比，GMM 估计仅需要指定某些矩条件，而不需要指定似然函数的形式。

GMM 估计背后的思想是根据欧几里得距离的度量，选择一个参数估计值，使得样本矩条件尽可能接近总体矩零。GMM 估计提出了一个权重矩阵，反映了对匹配每个矩的重视程度。不同的权重矩阵与不同的估计量相关联。许多标准估计量，包括普通最小二乘法（OLS）、矩方法（MM）、ML、工具变量（IV）、两阶段最小二乘法（2SLS）和三阶段最小二乘法（3SLS），都可以看作是 GMM 估计量的特例。例如，当矩条件的数量与未知参数的数量相同时，求解二次准则得到的 GMM 估计量与将样本矩条件精确设为零的 MM 估计量相同。在这种情况下，权重矩阵无关紧要。特别是，在矩条件数量多于模型参数数量的模型中，GMM 估计提供了一种直接的方法来检验所提模型的设定。这是 GMM 估计独有的一个重要特征。

近年来，内生性问题在实证公司金融研究中受到了广泛关注。内生性至少有三个公认来源：遗漏解释变量、联立性偏差和变量误差。只要存在内生性，应用 OLS 估计就会产生有偏且不一致的估计。在文献中，IV 方法通常用于处理这种内生性问题。IV 方法的基本动机是处理同时存在联立性和外生变量测量误差的方程。IV 估计背后的思想是选择与扰动项正交且与回归变量充分相关的合适工具。IV 估计量使样本正交条件的线性组合接近于零。Hansen (1982) 提出的 GMM 估计量也基于正交条件，并提供了一种替代解决方案。Hansen (1982) 的 GMM 估计量推广了 Sargan (1958, 1959) 基于矩条件最优权重矩阵的线性和非线性 IV 估计量。与传统的 IV 类估计量（如 2SLS 和 3SLS 估计量）相比，GMM 估计量使用了一个考虑时间依赖性、异方差性或自相关的权重矩阵。

在此，我们回顾 GMM 估计在线性回归模型中的应用，并进一步调查应用于估计联立方程模型的 GMM 估计。

### 22.3.1 GMM 估计在线性回归模型中的应用



考虑以下线性回归模型：
$$ y_{t} = {\mathbf{x}}_{t} {{\varvec{\upbeta}}} + \varepsilon_{t} ,\quad t = 1, \ldots ,T $$ (22.1)
其中 $y$ 是内生变量，${\mathbf{x}}_{t}$ 是一个 $1 \times K$ 的回归向量，包含常数项，$\varepsilon_{t}$ 是误差项。这里，${{\varvec{\upbeta}}}$ 表示一个 $K \times 1$ 的待估参数向量。普通最小二乘法（OLS）估计的关键假设是扰动项 $\varepsilon_{t}$ 与回归变量 ${\mathbf{x}}_{t}$ 不相关，即 $E({\mathbf{x}}_{t}^{\prime } \varepsilon_{t} ) = {\mathbf{0}}$。模型 (22.1) 中的 *T* 个观测值可以用矩阵形式表示为
$$ {\mathbf{Y}} = {\mathbf{X}}\,{{\varvec{\upbeta}}}{ + }{{\varvec{\upvarepsilon}}} $$ (22.2)
这里 ${\mathbf{Y}}$ 表示内生变量的 $T \times 1$ 数据向量，${\mathbf{X}}$ 是所有回归变量的 $T \times K$ 数据矩阵。在这种矩阵表示法中，${{\varvec{\upbeta}}}$ 的 OLS 估计量如下：
$$ \widehat{{{\varvec{\upbeta}}}}_{{{\text{OLS}}}} = ({\mathbf{X}}^{\prime } {\mathbf{X}})^{ - 1} {\mathbf{X}}^{\prime } {\mathbf{Y}} $$ (22.3)
如果扰动项与至少部分回归变量分量相关，我们称这些回归变量是内生的。只要存在内生性，将普通最小二乘法（OLS）估计应用于方程 (22.2) 就会产生有偏且不一致的估计。工具变量（IV）方法通常用于处理这种内生性问题。在典型的 IV 应用中，研究者首先选择一组外生变量作为工具变量，并应用两阶段最小二乘法（2SLS）来估计参数 ${{\varvec{\upbeta}}}$。一个好的工具变量应与内生回归变量高度相关，同时与结构方程中的扰动项不相关。${{\varvec{\upbeta}}}$ 的 IV 估计量可以视为以下矩条件的解：
$$ E[{\mathbf{z}}_{t}^{\prime } \varepsilon_{t} ] = E[{\mathbf{z}}_{t}^{\prime } (y_{t} - {\mathbf{x}}_{t}^{\prime } {{\varvec{\upbeta}}})] = {\mathbf{0}} $$ (22.4)
其中 ${\mathbf{z}}_{t}$ 是一个 $1 \times L$ 的工具变量向量，它与扰动项不相关但与 ${\mathbf{x}}_{t}$ 相关，样本矩条件为
$$ \frac{1}{T}\sum\limits_{t = 1}^{T} {{\mathbf{z}}_{t}^{\prime } } (y_{t} - {\mathbf{x}}_{t} \widehat{{{\varvec{\upbeta}}}}) = {\mathbf{0}} $$ (22.5)
假设 **Z** 表示一个 $T \times L$ 的工具变量矩阵。如果系统是恰好识别（$L = K$）的且 ${\mathbf{Z}}^{\prime } {\mathbf{X}}$ 可逆，则样本矩条件方程组 (22.5) 有唯一解。我们得到如下 IV 估计量 $\widehat{{{\varvec{\upbeta}}}}_{IV}$：
$$ \widehat{{{\varvec{\upbeta}}}}_{{{\text{IV}}}} = ({\mathbf{Z}}^{\prime } {\mathbf{X)}}^{{{\mathbf{ - 1}}}} {\mathbf{Z}}^{\prime } {\mathbf{Y}} $$ (22.6)
假设工具变量的数量超过解释变量的数量（$L > K$），则方程组 (22.5) 是过度识别的。那么问题就出现了：如何选择或组合超过所需数量的矩条件以得到 *K* 个方程。在这种情况下，采用两阶段最小二乘法（2SLS）估计量，它是在同方差性下所有有效工具变量线性组合中最有效的 IV 估计量。2SLS 估计量的第一阶段是将每个内生回归变量对所有工具变量进行回归，以得到其 OLS 预测值，用矩阵表示为 $\hat{\user2{X}} = {\varvec{Z}}\left( {{\varvec{Z}}^{\prime } {\varvec{Z}}} \right)^{ - 1} {\varvec{Z}}$。第二阶段是将因变量对 $\hat{\user2{X}}$ 进行回归，以获得 ${{\varvec{\upbeta}}}$ 的 2SLS 估计量，$\hat{\user2{\beta }}_{2SLS} = \left( {\hat{\user2{X}}^{^{\prime}} \hat{\user2{X}}} \right)^{ - 1} \hat{\user2{X}}^{\prime } {\varvec{Y}}$。将 ${\mathbf{Z}}({\mathbf{Z}}^{\prime } {\mathbf{Z}})^{ - 1} {\mathbf{Z}}^{\prime } {\mathbf{X}}$ 代入 $\hat{\user2{X}}$，2SLS 估计量 $\widehat{{{\varvec{\upbeta}}}}_{{{\text{2SLS}}}}$ 可以写为
$$ \widehat{{{\varvec{\upbeta}}}}_{{{\text{2SLS}}}} = \left[ {({\mathbf{X}}^{\prime } {\mathbf{Z}})\left( {{\mathbf{Z}}^{\prime } {\mathbf{Z}}} \right)^{ - 1} {\mathbf{Z}}^{\prime } {\mathbf{X}}} \right]^{ - 1} ({\mathbf{X}}^{\prime } {\mathbf{Z}})\left( {{\mathbf{Z}}^{\prime } {\mathbf{Z}}} \right)^{ - 1} {\mathbf{Z}}^{\prime } {\mathbf{Y}} $$ (22.7)
Hansen (1982) 的广义矩估计（GMM）为这种过度识别模型中的参数估计提供了一种替代方法。GMM 估计背后的思想是选择一个参数估计值，使得样本矩条件 (22.5) 尽可能接近总体矩为零的情况。GMM 估计量基于矩条件 (22.5) 构建，并最小化以下二次函数：
$$ \left[ {\sum\limits_{t = 1}^{T} {{\mathbf{z}}_{t}^{\prime } } (y_{t} - {\mathbf{x}}_{t} {{\varvec{\upbeta}}})} \right]^{\prime } {\mathbf{W}}_{T}^{ - 1} \left[ {\sum\limits_{t = 1}^{T} {{\mathbf{z}}_{t}^{\prime } } (y_{t} - {\mathbf{x}}_{t} {{\varvec{\upbeta}}})} \right] $$ (22.8)
其中 ${\mathbf{W}}_{T}^{ - 1}$ 是某个 $L \times L$ 的正定加权矩阵。如果系统是恰好识别的且 ${\mathbf{Z}}^{\prime } {\mathbf{X}}$ 可逆，我们可以求解使样本矩条件 (22.5) 为零的参数向量。在这种情况下，加权矩阵无关紧要。相应的 GMM 估计量就是 (22.6) 中的 IV 估计量 $\widehat{{{\varvec{\upbeta}}}}_{IV}$。如果模型是过度识别的，我们无法使样本矩条件 (22.5) 精确等于零。${{\varvec{\upbeta}}}$ 的 GMM 估计量可以通过最小化 (22.8) 中的二次函数得到：
$$ \widehat{{{\varvec{\upbeta}}}}_{{{\mathbf{GMM}}}} = \left[ {({\mathbf{X}}^{\prime } {\mathbf{Z}}){\mathbf{W}}_{T}^{ - 1} {\mathbf{Z}}^{\prime } {\mathbf{X}}} \right]^{ - 1} ({\mathbf{X}}^{\prime } {\mathbf{Z}}){\mathbf{W}}_{T}^{ - 1} {\mathbf{Z}}^{\prime } {\mathbf{Y}} $$ (22.9)
不同的加权矩阵 ${\mathbf{W}}_{T}^{{}}$ 对应不同的估计量。GMM 估计中的问题是在 (22.8) 中使用哪个 ${\mathbf{W}}_{T}^{{}}$。Hansen (1982) 表明，所得估计量的最优加权矩阵为
$$ {\mathbf{W}}_{T}^{{}} = {\text{Var}}[{\mathbf{z}}^{\prime } \varepsilon ] \equiv E[{\mathbf{zz}}^{\prime } \varepsilon^{2} ] = E_{{\mathbf{z}}} \left\{ {{\mathbf{zz}}^{\prime } [E(\varepsilon^{2} |{\mathbf{z}})]} \right\} $$ (22.10)
在条件同方差性 $E(\varepsilon^{2} |{\mathbf{z}}) = \sigma^{2}$ 下，此时的最优加权矩阵为
$$ {\mathbf{W}}_{T}^{{}} = \left( {\frac{{{\mathbf{Z}}^{\prime } {\mathbf{Z}}}}{T}} \right)\sigma^{2} $$ (22.11)
因此，在这种情况下，${\mathbf{W}}_{N}^{{}}$ 中的任何标量都会被约掉，得到
$$ \widehat{{{\varvec{\upbeta}}}}_{{{\mathbf{GMM}}}} = \left[ {({\mathbf{X}}^{\prime } {\mathbf{Z}})({\mathbf{Z}}^{\prime } {\mathbf{Z}})^{ - 1} {\mathbf{Z}}^{\prime } {\mathbf{X}}} \right]^{ - 1} ({\mathbf{X}}^{\prime } {\mathbf{Z}})({\mathbf{Z}}^{\prime } {\mathbf{Z}})^{ - 1} {\mathbf{Z}}^{\prime } {\mathbf{Y}} $$ (22.12)
因此，在条件同方差性下，GMM 估计量就是 2SLS 估计量。然而，如果 $\varepsilon_{t}$ 在给定 ${\mathbf{z}}_{t}$ 下的条件方差依赖于 ${\mathbf{z}}_{t}$，则最优加权矩阵 ${\mathbf{W}}_{T}^{{}}$ 应通过以下方式估计：
$$ {\mathbf{W}}_{T}^{{}} = \frac{1}{T}\sum\limits_{t = 1}^{T} {{\mathbf{z}}_{t}^{\prime } {\mathbf{z}}_{t} \hat{\varepsilon }_{t}^{2} } = \frac{1}{T}{\mathbf{Z}}^{\prime } {\mathbf{DZ}} $$ (22.13)
其中 $\hat{\varepsilon }_{t}^{{}}$ 是样本残差，${\mathbf{D}} = {\text{diag}}(\hat{\varepsilon }_{1}^{2} ,\; \ldots ,\;\hat{\varepsilon }_{T}^{2} )$。这里，我们可以应用方程 (22.7) 中的两阶段最小二乘法（2SLS）估计量，通过 $\hat{\varepsilon }_{t}^{{}} = y_{t} - {\mathbf{x}}_{t} \widehat{{{\varvec{\upbeta}}}}_{{{\text{2SLS}}}}$ 获得样本残差，然后 GMM 估计量 $\widehat{{{\varvec{\upbeta}}}}_{{{\text{GMM}}}}$ 为
$$ \widehat{{{\varvec{\upbeta}}}}_{{{\mathbf{GMM}}}} = \left[ {({\mathbf{X}}^{\prime } {\mathbf{Z}})({\mathbf{Z}}^{\prime } {\mathbf{DZ}})^{ - 1} {\mathbf{Z}}^{\prime } {\mathbf{X}}} \right]^{ - 1} ({\mathbf{X}}^{\prime } {\mathbf{Z}})({\mathbf{Z}}^{\prime } {\mathbf{DZ}})^{ - 1} {\mathbf{Z}}^{\prime } {\mathbf{Y}} $$ (22.14)



请注意，GMM 估计量是在异方差条件下通过两步法获得的。首先，使用 2SLS 估计量作为初始估计量，因为它是相合的，由此得到残差 ![$$\hat{\varepsilon }_{t}^{{}} = y_{t} - {\mathbf{x}}_{t} \widehat{{{\varvec{\upbeta}}}}_{{{\text{2SLS}}}}$$](img/505482_2_En_22_Chapter_TeX_IEq53.png)。然后，将 ![$$\sum\nolimits_{t = 1}^{T} {{\mathbf{z}}_{t}^{\prime } {\mathbf{z}}_{t} \hat{\varepsilon }_{t}^{2} }$$](img/505482_2_En_22_Chapter_TeX_IEq54.png) 代入 ![$${\mathbf{W}}_{T}^{{}}$$](img/505482_2_En_22_Chapter_TeX_IEq55.png) 作为权重矩阵，以获得 GMM 估计量。因此，GMM 估计量有时也被称为两阶段工具变量估计量。

### 22.3.2 GMM 估计在联立方程模型中的应用




考虑以下线性联立方程组模型：

$$
\begin{array}{*{20}c}
{{\text{y}}_{{{\text{1t}}}} { = }\updelta _{{{12}}} {\text{y}}_{{{\text{2t}}}} { + }\updelta _{{{13}}} {\text{y}}_{{{\text{3t}}}} { + } \cdots { + }\updelta _{{{\text{1J}}}} {\text{y}}_{{{\text{Jt}}}} {\text{ + x}}_{{{\text{1t}}}}\upgamma _{{1}} { + }\upvarepsilon _{{{\text{1t}}}} } \\
{{\text{y}}_{{{\text{2t}}}} { = }\updelta _{{{21}}} {\text{y}}_{{{\text{1t}}}} { + }\updelta _{{{23}}} {\text{y}}_{{{\text{3t}}}} { + } \cdots { + }\updelta _{{{\text{2J}}}} {\text{y}}_{{{\text{Jt}}}} {\text{ + x}}_{{{\text{2t}}}}\upgamma _{{2}} { + }\upvarepsilon _{{{\text{2t}}}} } \\
\vdots \\
{{\text{y}}_{{{\text{Jt}}}} { = }\updelta _{{{\text{J1}}}} {\text{y}}_{{{\text{1t}}}} { + }\updelta _{{{\text{J2}}}} {\text{y}}_{{{\text{2t}}}} { + } \cdots { + }\updelta _{{{\text{J}}({\text{J}} - {1})}} {\text{y}}_{{({\text{J}} - {1}){\text{t}}}} + {\text{x}}_{{{\text{Jt}}}}\upgamma _{{\text{J}}} { + }\upvarepsilon _{{{\text{Jt}}}} } \\
\end{array}
$$

(22.15)

这里 $t=1,2,\dots,T$。定义 ${\text{y}}_{{\text{t}}} = \left[ {{\text{y}}_{{{\text{1t}}}} {\text{ y}}_{{{\text{2t}}}} { } \cdots {\text{ y}}_{{{\text{Jt}}}} } \right]^{\prime}$ 是一个 $J \times 1$ 的内生变量向量，${\text{x}}_{{\text{t}}} = \left[ {{\text{x}}_{{{\text{1t}}}} {\text{ x}}_{{{\text{2t}}}} { } \cdots {\text{ x}}_{{{\text{Jt}}}} } \right]$ 是一个包含常数项的系统中所有外生变量的向量。$\upvarepsilon _{{\text{t}}} = \left[ {\upvarepsilon _{{{\text{1t}}}} \quad\upvarepsilon _{{{\text{2t}}}} \cdots\upvarepsilon _{{{\text{Jt}}}} } \right]^{\prime}$ 是一个 $J \times 1$ 的扰动项向量。这里，**δ** 和 **γ** 是感兴趣的参数矩阵，定义如下：

$$
\updelta { = }\left[ {\begin{array}{*{20}c}
{\updelta _{{{12}}} } & {\updelta _{{{13}}} } & \cdots & {\updelta _{{{\text{1J}}}} } \\
{\updelta _{{{21}}} } & {\updelta _{{{23}}} } & \cdots & {\updelta _{{{\text{2J}}}} } \\
\vdots & \vdots & \vdots & \vdots \\
{\updelta _{{{\text{J1}}}} } & {\updelta _{{{\text{J2}}}} } & \cdots & {\updelta _{{{\text{J}}({\text{J}} - {1})}} } \\
\end{array} } \right]{ = }\left[ {\begin{array}{*{20}c}
{\begin{array}{*{20}c}
{\updelta _{{1}} } \\
{\updelta _{{2}} } \\
\end{array} } \\
\vdots \\
{\updelta _{{\text{J}}} } \\
\end{array} } \right]
\quad {\text{and}}\quad
\upgamma { = }\left[ {\begin{array}{*{20}c}
{\begin{array}{*{20}c}
{\upgamma _{{1}} } \\
{\upgamma _{{2}} } \\
\end{array} } \\
\vdots \\
{\upgamma _{{\text{J}}} } \\
\end{array} } \right].
$$

(22.16)

估计系统结构参数 **δ** 和 **γ** 有两种方法：一种是单方程估计，另一种是系统估计。首先，我们介绍下面所示的单方程估计。我们可以将联立方程模型中的第 $j$ 个方程改写为基于全部 $T$ 个观测值的形式：

$$
{\mathbf{y}}_{j} = {\mathbf{Y}}_{j} {{\varvec{\updelta}}}_{j} + {\mathbf{X}}_{j} {{\varvec{\upgamma}}}_{j} + {{\varvec{\upvarepsilon}}}_{j} = {\mathbf{Z}}_{j} {{\varvec{\upbeta}}}_{j} + {{\varvec{\upvarepsilon}}}_{j} ,\quad j = 1,2, \ldots ,J,
$$

(22.17)

其中 ${\mathbf{y}}_{j}$ 表示第 $j$ 个方程左侧内生变量的 $T \times 1$ 观测向量。${\mathbf{Y}}_{j}$ 表示该方程右侧内生变量的 $T \times (J-1)$ 数据矩阵。${\mathbf{X}}_{j}$ 是该方程中所有外生变量的数据矩阵。由于这些联合决定的变量 ${\mathbf{y}}_{j}$ 和 ${\mathbf{Y}}_{j}$ 是在系统内决定的，它们与扰动项相关。这种相关性通常会造成估计困难，因为 OLS 估计量将是有偏且不一致的（例如，Johnston and DiNardo 1997; Greene 2011）。

如上所述，将 OLS 估计应用于方程 (22.17) 会由于 ${\mathbf{Z}}_{j}$ 和 ${\mathbf{\varepsilon}}_{j}$ 的相关性而产生有偏且不一致的估计。2SLS 方法是处理由 ${\mathbf{Z}}_{j}$ 和 ${\mathbf{\varepsilon}}_{j}$ 相关性引起的内生性问题最常用的方法。2SLS 估计使用系统中的所有外生变量作为工具变量来获得 ${\mathbf{Y}}_{j}$ 的预测值。在第一阶段，我们将 ${\mathbf{Y}}_{j}$ 对系统中的所有外生变量进行回归，以获得该方程右侧内生变量的预测值 ${\hat{\text{Y}}}_{{\text{j}}}$。在第二阶段，我们将 ${\mathbf{y}}_{j}$ 对 ${\hat{\text{Y}}}_{{\text{j}}}$ 和 ${\mathbf{X}}_{j}$ 进行回归，以获得方程 (22.17) 中 ${\mathbf{\beta}}_{j}$ 的估计量。因此，方程 (22.17) 中 ${\mathbf{\beta}}_{j}$ 的 2SLS 估计量为：

$$
{\hat{\mathbf{\beta }}}_{j,2SLS} = \left[ {{(}{\mathbf{Z}}^{\prime }_{j} {\mathbf{X}}{)(}{\mathbf{X}}^{\prime } {\mathbf{X}}{)}^{{ - 1}} {\mathbf{X}}^{\prime } {\mathbf{Z}}_{j} } \right]^{{ - 1}} {(}{\mathbf{Z}}^{\prime }_{j} {\mathbf{X}}{)(}{\mathbf{X}}^{\prime } {\mathbf{X}}{)}^{{ - 1}} {\mathbf{X}}^{\prime } {\mathbf{y}}_{j} ,
$$

(22.18)

其中 ${\mathbf{X}} = \left[ {{\mathbf{X}}_{{1}} \,{\mathbf{X}}_{{2}} \cdots {\mathbf{X}}_{J} } \right]$ 是系统中所有外生变量的矩阵。

GMM 估计提供了一种处理这种联立性偏差问题的替代方法。对于使用工具变量 **X** 的 GMM 估计量，方程 (22.17) 中的矩条件为：

$$
{\text{E}}_{t} {(}{\mathbf{x}}^{\prime }_{t}\upvarepsilon _{jt} {)} = {\text{E}}_{t} \left[ {{\mathbf{x}}^{\prime }_{t} {\text{(y}}_{jt} - {\mathbf{Z}}_{jt} {{\varvec{\upbeta}}}_{j} {)}} \right] = {0}{\text{.}}
$$

(22.19)

我们可以使用工具变量 **X** 将方程 (22.18) 中的 2SLS 估计量应用于估计 ${\mathbf{\beta}}_{j}$，并获得样本残差 ${\hat{\mathbf{\varepsilon }}}_{j} = {\mathbf{y}}_{j} - {\mathbf{Z}}_{j} {\hat{\mathbf{\beta }}}_{j,2SLS}$。然后，基于这些残差计算 GMM 估计量的权重矩阵 ${\mathbf{W}}_{j}$，如下所示：

$$
{\mathbf{W}}_{j} = \left[ {\frac{{1}}{{{\text{T}}^{{2}} }}\left( {\mathop \sum \limits_{t = 1}^{{\text{T}}} {\mathbf{x}}^{\prime }_{t} {\hat{\upvarepsilon }}_{jt} {\hat{\upvarepsilon }}_{jt} {\mathbf{x}}_{t} } \right)} \right].
$$

(22.20)

基于矩条件 (22.19) 的 GMM 估计量最小化以下二次函数：

$$
\left[ {\mathop \sum \limits_{t = 1}^{{\text{T}}} {\mathbf{x}}^{\prime }_{t} ({\text{y}}_{jt} - {\mathbf{Z}}_{jt} {{\varvec{\upbeta}}}_{j} )} \right]{\mathbf{W}}_{j}^{{ - {1}}} \left[ {\mathop \sum \limits_{t = 1}^{{\text{T}}} {\mathbf{x}}^{\prime }_{t} ({\text{y}}_{jt} - {\mathbf{Z}}_{jt} {{\varvec{\upbeta}}}_{j} )} \right].
$$

(22.21)

最小化此二次函数 (22.21) 的 GMM 估计量为：

$$
{\hat{\mathbf{\beta }}}_{GMM} = \left[ {({\mathbf{Z}}^{\prime }_{j} {\mathbf{X}})\widehat{{\mathbf{W}}}_{j}^{{ - {1}}} ({\mathbf{X}}^{\prime } {\mathbf{Z}}_{j} )} \right]^{{ - 1}} \left[ {({\mathbf{Z}}^{\prime }_{j} {\mathbf{X}})\widehat{{\mathbf{W}}}_{j}^{{ - 1}} ({\mathbf{X}}^{\prime } {\mathbf{y}}_{j} )} \right].
$$

(22.22)

在同方差和序列无关的情况下，权重矩阵 $\widehat{{\mathbf{W}}}_{j}$ 的一个良好估计量为：

$$
\widehat{{\mathbf{W}}}{ = }\left[ {\frac{{{\hat{\upsigma }}^{{2}} }}{{\text{T}}}\left( {{\mathbf{X}}^{\prime } {\mathbf{X}}} \right)} \right].
$$

(22.23)

给定 ${\hat{\upsigma }}^{2}$ 的估计量已获得，然后重新整理方程 (22.22) 中的项，得到：

$$
{\hat{\mathbf{\beta }}}_{GMM} = \left[ {{(}{\mathbf{Z}}^{\prime }_{j} {\mathbf{X}}{)(}{\mathbf{X}}^{\prime } {\mathbf{X}}{)}^{{ - 1}} {\mathbf{X}}^{\prime } {\mathbf{Z}}_{j} {)}} \right]^{{ - 1}} {(}{\mathbf{Z}}^{\prime }_{j} {\mathbf{X}}{)(}{\mathbf{X}}^{\prime } {\mathbf{X}}{)}^{{ - 1}} {(}{\mathbf{X}}^{\prime } {\mathbf{y}}_{j} {)}{\text{.}}
$$

(22.24)




因此，`2SLS` 估计量是 `GMM` 估计量的一个特例。



正如陈和李（2010）所指出的，2SLS 估计是一种有限信息方法。而 3SLS 估计则是一种完全信息方法。3SLS 估计考虑了整个方程组的信息。因此，它比 2SLS 估计更有效率。3SLS 方法联合估计该系统的所有结构参数。这使得不同结构方程的扰动项之间可能存在同期相关性。下面我们介绍 3SLS 估计。

我们将方程组（22.17）重写为
$$ {\mathbf{Y}} = {\mathbf{Z\beta }} + {{\varvec{\upvarepsilon}}}, $$
(22.25)
其中 **Y** 是一个定义为
$$\left[ {{\mathbf{y}}_{1} \,{\mathbf{y}}_{2} \cdots {\mathbf{y}}_{J} } \right]^{\prime }$$
的向量。
$${\mathbf{Z}} = {\text{diag}}\left[ {{\mathbf{Z}}_{1} \,{\mathbf{Z}}_{2} \cdots {\mathbf{Z}}_{J} } \right] $$
是一个分块对角数据矩阵，包含该系统右侧所有变量，其形式为
$${\mathbf{Z}}_{j} = [{\mathbf{Y}}_{j} \quad {\mathbf{X}}_{j} ]$$
如方程（22.17）所定义。**β** 是一个感兴趣的参数向量，定义为
$$[{{\varvec{\upbeta}}}_{1} \quad {{\varvec{\upbeta}}}_{2} \cdots {{\varvec{\upbeta}}}_{J} {]}^{\prime }$$。
**ε** 是一个扰动项向量，定义为
$$[{{\varvec{\upvarepsilon}}}_{1} \quad {{\varvec{\upvarepsilon}}}_{2} \cdots {{\varvec{\upvarepsilon}}}_{J} ]^{\prime }$$
其中 E(**ε**)=**0** 且
$${\text{E}}({\mathbf{\varepsilon \varepsilon }}^{\prime } ) = {{\varvec{\Sigma}}} \otimes {\mathbf{I}}_{T}$$
这里
$$\otimes$$
表示克罗内克积。此处，
$${{\varvec{\Sigma}}}$$
定义为
$$ {{\varvec{\Sigma}}} = \left[ {\begin{array}{*{20}l} {\upsigma _{11} } \hfill & {\upsigma _{12} } \hfill & \cdots \hfill & {\upsigma _{1J} } \hfill \\ {\upsigma _{21} } \hfill & {\upsigma _{22} } \hfill & \cdots \hfill & {\upsigma _{2J} } \hfill \\ \vdots \hfill & \vdots \hfill & \ddots \hfill & \vdots \hfill \\ {\upsigma _{J1} } \hfill & {\upsigma _{J2} } \hfill & \cdots \hfill & {\upsigma _{JJ} } \hfill \\ \end{array} } \right]. $$
(22.26)

3SLS 方法是用于同时估计该系统结构参数的最常用方法。基本上，3SLS 估计量是考虑了方程（22.26）中协方差矩阵的整个系统的广义最小二乘（GLS）估计量。3SLS 估计量等价于使用所有外生变量作为工具变量，并使用 GLS 估计来估计整个系统（Intriligator 等人 1996）。3SLS 估计使用所有外生变量
$${\mathbf{X}} = \left[ {{\mathbf{X}}_{1} \quad {\mathbf{X}}_{2} \cdots {\mathbf{X}}_{J} } \right]$$
作为该系统中每个方程的工具变量，用
$${\mathbf{X}}_{I}^{\prime } = {\text{diag}}\left[ {{\mathbf{X}}^{\prime } \cdots {\mathbf{X}}^{\prime } } \right] = {\mathbf{X}} \otimes {\mathbf{I}}_{J}$$
左乘模型（22.25）得到模型
$$ {\mathbf{X}}_{I}^{\prime } {\mathbf{Y}} = {\mathbf{X}}_{I}^{\prime } {\mathbf{Z\beta }} + {\mathbf{X}}_{I}^{\prime } {{\varvec{\upvarepsilon}}}. $$
(22.27)

来自 (22.26) 的协方差矩阵为
$$ {\text{Cov}}({\mathbf{X}}_{I}^{\prime } {{\varvec{\upvarepsilon}}}) = {\mathbf{X}}_{I}^{\prime } {\text{Cov(}}{{\varvec{\upvarepsilon}}}{)}{\mathbf{X}}_{I} = {\mathbf{X}}_{I}^{\prime } (\Sigma \otimes {\mathbf{I}}_{T} ){\mathbf{X}}_{I} . $$
(22.28)

方程（22.27）的 GLS 估计量就是 3SLS 估计量。因此，3SLS 估计量如下所示：
$$ {\hat{\mathbf{\beta }}}_{3SLS} = \{ {\mathbf{Z}}^{\prime } {\mathbf{X}}_{I} \left[ {{\mathbf{X}}_{I}^{\prime } ({{\varvec{\Sigma}}} \otimes {\mathbf{I}}_{T} {)}{\mathbf{X}}_{I} } \right]^{{ - 1}} {\mathbf{X}}_{I}^{\prime } {\mathbf{Z}}{\text{\} }}^{{ - 1}} {\mathbf{Z}}^{\prime } {\mathbf{X}}_{I} \left[ {{\mathbf{X}}_{I}^{\prime } ({{\varvec{\Sigma}}} \otimes {\mathbf{I}}_{T} {)}{\mathbf{X}}_{I} } \right]^{{ - 1}} {\mathbf{X}}_{I}^{\prime } {\mathbf{Y}}. $$
(22.29)

在这种情况下，
$${{\varvec{\Sigma}}}$$
是一个对角矩阵，3SLS 估计量等价于 2SLS 估计量。如上所述，使用所有外生变量
$${\mathbf{X}} = \left[ {{\mathbf{X}}_{1} \quad {\mathbf{X}}_{2} \cdots {\mathbf{X}}_{J} } \right]$$
作为工具变量的 GMM 估计量，该系统（22.25）的矩条件为，
$$ \begin{aligned} {\text{E}}\left( {{\mathbf{X}}_{I}^{^{\prime}} {{\varvec{\upvarepsilon}}}} \right) & = {\text{E}}\left[ {{\mathbf{X}}_{I}^{^{\prime}} \left( {{\mathbf{Y}} - {\mathbf{Z\beta }}} \right)} \right] \\ & = \left( {{\text{E}}\left[ {{\mathbf{X}}_{I}^{^{\prime}} \left( {{\mathbf{y}}_{1} - {\mathbf{Z}}_{1} {{\varvec{\upbeta}}}_{1} } \right)\left] {\text{E}} \right[{\mathbf{X}}_{I}^{^{\prime}} \left( {{\mathbf{y}}_{2} - {\mathbf{Z}}_{2} {{\varvec{\upbeta}}}_{2} } \right)\left] { \cdots {\text{E}}} \right[{\mathbf{X}}_{I}^{^{\prime}} \left( {{\mathbf{y}}_{J} - {\mathbf{Z}}_{J} {{\varvec{\upbeta}}}_{J} } \right)} \right]} \right)^{\prime } = 0 \\ \end{aligned} $$
(22.30)

我们可以应用以 **X** 为工具变量的 2SLS 估计量来估计 **β**[*j*]，并获得样本残差
$${\hat{\mathbf{\varepsilon }}}_{j} = {\mathbf{y}}_{j} - {\mathbf{Z}}_{j} {\hat{\mathbf{\beta }}}_{{j{,}2SLS}}$$。
然后，基于这些残差计算 GMM 估计量的权重矩阵
$$\widehat{{\mathbf{W}}}_{jl}$$
如下：
$$ \widehat{{\mathbf{W}}}_{jl} { = }\left[ {\frac{{1}}{{{\text{T}}^{{2}} }}\left( {\mathop \sum \limits_{t = 1}^{{\text{T}}} {\mathbf{x}}_{t}^{\prime } {\hat{\varepsilon }}_{jt} {\hat{\varepsilon }}_{lt} {\mathbf{x}}_{t} } \right)} \right]{.} $$
(22.31)

基于矩条件（22.30）的系统 GMM 估计量最小化二次函数：
$$ \left[ {\begin{array}{*{20}c} {\begin{array}{*{20}c} {{\mathbf{X}}^{\prime } {(}{\mathbf{y}}_{{1}} - {\mathbf{Z}}_{{1}} {{\varvec{\upbeta}}}_{{1}} {)}} \\ {{\mathbf{X}}^{\prime } {(}{\mathbf{y}}_{{2}} - {\mathbf{Z}}_{{2}} {{\varvec{\upbeta}}}_{{2}} {)}} \\ \end{array} } \\ \vdots \\ {{\mathbf{X}}^{\prime } {(}{\mathbf{y}}_{{\text{J}}} - {\mathbf{Z}}_{{\text{J}}} {{\varvec{\upbeta}}}_{{\text{J}}} {)}} \\ \end{array} } \right]^{\prime } \left[ {\begin{array}{*{20}l} {\widehat{{\mathbf{W}}}_{{{11}}} } \hfill & {\widehat{{\mathbf{W}}}_{{{12}}} } \hfill & \cdots \hfill & {\widehat{{\mathbf{W}}}_{{{\text{1J}}}} } \hfill \\ {\widehat{{\mathbf{W}}}_{{{21}}} } \hfill & {\widehat{{\mathbf{W}}}_{{{22}}} } \hfill & \cdots \hfill & {\widehat{{\mathbf{W}}}_{{{\text{2J}}}} } \hfill \\ \vdots \hfill & \vdots \hfill & \ddots \hfill & \vdots \hfill \\ {\widehat{{\mathbf{W}}}_{{{\text{J1}}}} } \hfill & {\widehat{{\mathbf{W}}}_{{{\text{J2}}}} } \hfill & \cdots \hfill & {\widehat{{\mathbf{W}}}_{{{\text{JJ}}}} } \hfill \\ \end{array} } \right]^{{ - {1}}} \left[ {\begin{array}{*{20}c} {\begin{array}{*{20}c} {{\mathbf{X}}^{\prime } {(}{\mathbf{y}}_{{1}} - {\mathbf{Z}}_{{1}} {{\varvec{\upbeta}}}_{{1}} {)}} \\ {{\mathbf{X}}^{\prime } {(}{\mathbf{y}}_{{2}} - {\mathbf{Z}}_{{2}} {{\varvec{\upbeta}}}_{{2}} {)}} \\ \end{array} } \\ \vdots \\ {{\mathbf{X}}^{\prime } {(}{\mathbf{y}}_{{\text{J}}} - {\mathbf{Z}}_{{\text{J}}} {{\varvec{\upbeta}}}_{{\text{J}}} {)}} \\ \end{array} } \right]. $$
(22.32)

最小化该二次函数（22.32）的 GMM 估计量为
$$ \left[ {\begin{array}{*{20}c} {\widehat{{{\varvec{\upbeta}}}}_{1,GMM} } \\ {\widehat{{{\varvec{\upbeta}}}}_{2,GMM} } \\ \vdots \\ {\widehat{{{\varvec{\upbeta}}}}_{J,GMM} } \\ \end{array} } \right] = = \left[ {\begin{array}{*{20}c} {{\mathbf{Z}}_{1} {\mathbf{X}}\widehat{{\mathbf{W}}}_{11}^{ - 1} {\mathbf{XZ}}_{1} } & \cdots & {{\mathbf{Z}}_{l}^{\prime } {\mathbf{X}}\widehat{{\mathbf{W}}}_{1J}^{ - 1} {\mathbf{X}}^{\prime } {\mathbf{Z}}_{J} } \\ {{\mathbf{Z}}_{2}^{\prime } {\mathbf{X}}\widehat{{\mathbf{W}}}_{21}^{ - 1} {\mathbf{XZ}}_{1} } & \cdots & {{\mathbf{Z}}_{2}^{\prime } {\mathbf{X}}\widehat{{\mathbf{W}}}_{2J}^{ - 1} {\mathbf{X}}^{\prime } {\mathbf{Z}}_{J} } \\ \vdots & \cdots & \vdots \\ {{\mathbf{Z}}_{J}^{\prime } {\mathbf{X}}\widehat{{\mathbf{W}}}_{J1}^{ - 1} {\mathbf{X}}^{\prime } {\mathbf{Z}}_{l} } & \cdots & {{\mathbf{Z}}_{J}^{\prime } {\mathbf{X}}\widehat{{\mathbf{W}}}_{JJ}^{ - 1} {\mathbf{X}}^{\prime } {\mathbf{Z}}_{J} } \\ \end{array} } \right]^{ - 1} \left[ {\begin{array}{*{20}c} {\sum\limits_{l = 1}^{J} {{\mathbf{Z}}_{l}^{\prime } } {\mathbf{X}}\widehat{{\mathbf{W}}}_{1l}^{ - 1} {\mathbf{y}}_{l} } \\ {\sum\limits_{l = 1}^{J} {{\mathbf{Z}}_{2}^{\prime } } {\mathbf{X}}\widehat{{\mathbf{W}}}_{2l}^{ - 1} {\mathbf{y}}_{l} } \\ \vdots \\ {\sum\limits_{l = 1}^{J} {{\mathbf{Z}}_{J}^{\prime } } {\mathbf{X}}\widehat{{\mathbf{W}}}_{Jl}^{ - 1} {\mathbf{y}}_{l} } \\ \end{array} } \right]. $$
(22.33)



2SLS 和 3SLS 估计量是系统 GMM 估计量的特例。如果`$$\widehat{{\mathbf{W}}}_{jj} = \left[ {\frac{{\hat{\sigma }_{jj} }}{{ {\text{T}}}}\left( {\sum\limits_{t = 1}^{{\text{T}}} {{\mathbf{x}}_{t}^{\prime } } {\mathbf{x}}_{t} } \right)} \right]$$`且`$$\widehat{{\mathbf{W}}}_{jl} = 0$$`（当 *j* ≠ *l* 时），则系统 GMM 估计量等价于 2SLS 估计量。在`$$\widehat{{\mathbf{W}}}_{jl} = \left[ {\frac{{\widehat{{\text{o}}}_{jl} }}{{ {\text{T}}}}\left( {\sum\limits_{t = 1}^{{\text{T}}} {{\mathbf{x}}_{t}^{\prime } } {\mathbf{x}}_{t} } \right)} \right]$$`的情况下，系统 GMM 估计量等价于 3SLS 估计量。

### 22.3.3 弱工具变量

如上所述，我们介绍了三种替代方法——2SLS、3SLS 和 GMM 估计——来估计联立方程组。无论在第二阶段使用 2SLS、3SLS 还是 GMM 估计进行估计，第一阶段用于内生回归变量的工具变量回归都是通过 OLS 估计的。工具变量的选择对于工具变量方法的一致估计至关重要。先前的研究表明，如果工具变量是弱的，工具变量估计量将不具备其理想特性，并且会产生误导（例如，Bound 等人 1995；Staiger 和 Stock，1997；Stock 和 Yogo，2005）。

检测弱工具变量存在的一个简单方法是查看第一阶段回归的 R²或 F 统计量，该回归检验工具变量系数联合等于零的假设（Wang 2015）。直观地说，第一阶段 F 统计量必须很大，通常超过 10，2SLS 估计的推断才是可靠的（Staiger 和 Stock 1997；Stock 等人 2002）。此外，Hahn 和 Hausman（2005）表明，2SLS 估计的相对偏差随着工具变量与内生回归变量之间相关性的增强而减小，但随着工具变量数量的增加而增大。Stock 和 Yogo（2005）列出了用于检验工具变量是否为弱的第一阶段 F 统计量的临界值。例如，他们报告说，当存在一个内生回归变量时，2SLS 回归的第一阶段 F 统计量在有三个工具变量时应高于 9.08，在有五个工具变量时应高于 10.83。

总而言之，工具变量的选择对于工具变量方法的一致估计至关重要。工具变量在解释内生回归变量方面的弱度可以通过第一阶段回归的 F 统计量来衡量，并与 Stock 和 Yogo（2005）中的临界值进行比较。此外，传统的工具变量模型，如 2SLS 和 3SLS，通过对内生变量进行工具化来克服内生性问题。

## 22.4 在投资、融资和股利政策中的应用

### 22.4.1 模型与数据

投资、股利和债务融资是公司的主要决策。过去的研究认为投资、股利和债务融资之间存在某些关系。为了控制这三项决策之间可能存在的内生性问题，我们应用 2SLS、3SLS 和 GMM 方法来估计考虑这三项政策相互作用的联立方程模型。

我们的联立方程组包含三个方程；每个方程都包含其余两个内生变量以及其他外生变量作为解释变量。三个内生变量是公司 *i* 在 *t* 年的投资（`$$Inv_{it}$$`）、股利（`$$Div_{it}$$`）和债务融资（`$$Leverage_{it}$$`）。投资通过固定资产、厂房和设备净值来衡量。遵循 Fama（1974），投资和股利均以每股为基础衡量。我们遵循 Fama 和 French（2002）使用账面杠杆率作为债务融资的代理变量。账面杠杆率衡量为总负债与总资产的比率。

我们还在模型中使用以下外生变量。除了三项政策的滞后项外，我们遵循 Fama（1974）分别将销售额加存货变动（`$$Q_{it}$$`）和净利润减优先股股利（`$$P_{it}$$`）纳入投资和股利决策。此外，我们遵循 Fama 和 French（2002）添加滞后总资产的自然对数（`$$\ln A_{i,t - 1}$$`）和滞后息税前利润除以总资产（`$$E_{i,t - 1} /A_{i,t - 1}$$`）作为杠杆率的决定因素。

结构方程估计如下：

`$$ Inv_{it} = \alpha_{1i} + \alpha_{2i} Div_{it} + \alpha_{3i} Leverage_{it} + \alpha_{4i} Inv_{i,t - 1} + \alpha_{5i} Q_{it} + \epsilon_{it} , $$` (22.34)

`$$ Div_{it} = \beta_{1i} + \beta_{2i} Inv_{it} + \beta_{3i} Leverage_{it} + \beta_{4i} Div_{i,t - 1} + \beta_{5i} P_{it} + \eta_{it} , $$` (22.35)

`$$ \begin{aligned} Leverage_{it} & = \gamma_{1i} + \gamma_{2i} Inv_{it} + \gamma_{3i} Div_{it} + \gamma_{4i} Leverage_{i,t - 1} + \gamma_{5i} ln A_{i,t - 1} \\ & \quad + \gamma_{6i} \left( {E_{i,t - 1} /A_{i,t - 1} } \right) + \xi_{it} . \\ \end{aligned} $$` (22.36)

我们的样本包括强生公司和 IBM 公司 1966 年至 2019 年的年度数据。表 22.1 展示了两家公司（即 IBM 和强生）投资、股利和债务融资的描述性统计。

表 22.1 描述性统计

| | 均值 | 中位数 | Q1 | Q3 | 标准差 |
| --- | --- | --- | --- | --- | --- |
| *面板 A. 强生公司案例* |
| `$$Inv$$` | 7.7107 | 6.3985 | 5.0117 | 9.4102 | 3.8303 |
| `$$Div$$` | 1.4714 | 1.2752 | 0.8478 | 1.9341 | 0.8242 |
| `$$Leverage$$` | 0.3996 | 0.4419 | 0.2844 | 0.4815 | 0.1176 |
| *面板 B. IBM 案例* |
| `$$Inv$$` | 27.5106 | 27.5306 | 11.4498 | 39.7225 | 16.1379 |
| `$$Div$$` | 3.7218 | 3.7672 | 1.5499 | 4.8527 | 2.5784 |
| `$$Leverage$$` | 0.5821 | 0.6842 | 0.3766 | 0.7666 | 0.2231 |



本表展示了 1966 年至 2019 年共 54 个观测值的汇总统计量，包括每个变量的均值、中位数、第一四分位数、第三四分位数和标准差。`$$Inv$$`表示净财产、厂房和设备。`$$Div$$`表示股息。`$$Inv$$`和`$$Div$$`均以每股为基础计量。`$$Leverage$$`指账面杠杆率，定义为总负债与总资产的比率。

#### 表 22.2
工具变量相关性与异方差性检验结果

| 工具变量 | *Inv* | *Div* | *Leverage* |
| --- | --- | --- | --- |
| *面板 A. 强生公司案例* | | | |
| 第一阶段 R² | 0.9798 | 0.9847 | 0.8966 |
| F 统计量 | 319.3 | 423.7 | 56.9 |
| *面板 B. IBM 案例* | | | |
| 第一阶段 R² | 0.9448 | 0.8688 | 0.9807 |
| F 统计量 | 112.5 | 43.53 | 334.6 |

我们将每个内生变量对系统中的所有外生变量进行回归，以获得内生变量的预测值，并计算每家公司的*R*²和 F 统计量。F 检验的原假设是工具变量联合等于零。三个内生变量分别是`$$Inv_{it}$$`、`$$Div_{it}$$`和`$$Leverage_{it}$$`，分别代表净厂房和设备、股息和账面杠杆率。

### 22.4.2 弱工具变量检验结果

我们进行第一阶段 F 统计量检验以判断工具变量是否为弱工具变量。表 22.2 展示了工具变量相关性的检验结果。我们将每个内生变量对系统中的所有外生变量进行回归，以获得内生变量的预测值，并计算每家公司的*R*²和 F 统计量。在强生公司的案例中，投资、股息和账面杠杆方程的*R*²值分别为 0.9798、0.9847 和 0.8966，这显示了工具变量的强度。同样，在 IBM 案例中，投资、股息和融资决策方程的*R*²值分别为 0.9448、0.8688 和 0.9807。此外，在强生公司和 IBM 案例中，三个内生变量的 F 统计量比率均大于 10。所有结果都支持工具变量足够强的结论。

### 22.4.3 实证结果

#### 1. A. 强生公司案例

表 22.3、22.4 和 22.5 分别展示了强生公司案例联立方程模型的 2SLS、3SLS 和 GMM 估计结果。总体而言，我们通过 2SLS、3SLS 和 GMM 方法得出的这三个财务决策之间关系的研究发现是相似的。强生公司三个财务决策的结果总结如下。

##### 表 22.3
2SLS 结果：强生公司案例

| | *因变量* | | |
| --- | --- | --- | --- |
| | `$$Inv_{it}$$` | `$$Div_{it}$$` | `$$Leverage_{it}$$` |
| `$$Div_{it}$$` | −0.9507^(***) | | 0.0054 |
| | (0.1664) | | (0.0198) |
| `$$Leverage_{it}$$` | 7.8215^(***) | 1.0104^(**) | |
| | (1.2650) | (0.4489) | |
| `$$Inv_{it}$$` | | −0.0276^* | 0.0006 |
| | | (0.0148) | (0.0030) |
| `$$Inv_{i,t - 1}$$` | 0.0581^* | | |
| | (0.0323) | | |
| `$$Q_{it}$$` | 0.2496^(***) | | |
| | (0.0097) | | |
| `$$Leverage_{i,t - 1}$$` | | | 0.7835^(***) |
| | | | (0.0989) |
| `$$ln A_{i,t - 1}$$` | | | 0.0097 |
| | | | (0.0105) |
| `$$E_{i,t - 1} /A_{i,t - 1}$$` | | | −0.0653 |
| | | | (0.3502) |
| `$$Div_{i,t - 1}$$` | | 0.6196^(***) | |
| | | (0.0766) | |
| `$$P_{it}$$` | | 0.2055^(***) | |
| | | (0.0356) | |
| *常数项* | −2.3771^(***) | −0.5971^(***) | 0.0029 |
| | (0.5196) | (0.1893) | (0.0778) |
| 观测值 | 54 | 54 | 54 |
| 调整后 R² | 0.9701 | 0.9002 | 0.8549 |

本表展示了投资、股息和债务融资联立方程系统模型的 2SLS 回归结果：

`$$Inv_{it} = \alpha_{1i} + \alpha_{2i} Div_{it} + \alpha_{3i} Leverage_{it} + \alpha_{4i} Inv_{i,t - 1} + \alpha_{5i} Q_{it} + \epsilon_{it}, $$`

`$$Div_{it} = \beta_{1i} + \beta_{2i} Inv_{it} + \beta_{3i} Leverage_{it} + \beta_{4i} Div_{i,t - 1} + \beta_{5i} P_{it} + \eta_{it}, $$`

`$$Leverage_{it} = \gamma_{1i} + \gamma_{2i} Inv_{it} + \gamma_{3i} Div_{it} + \gamma_{4i} Leverage_{i,t - 1} + \gamma_{5i} ln A_{i,t - 1} + \gamma_{6i} \left( {E_{i,t - 1} /A_{i,t - 1} } \right) + \xi_{it}, $$`

其中`$$Inv_{it} ,\,Div_{it}$$`和`$$Leverage_{it}$$`分别代表净厂房和设备、股息和账面杠杆率。投资回归中的自变量是滞后投资（`$$Inv_{i,t - 1}$$`）和销售额加存货变动（`$$Q_{it}$$`）。股息回归中的自变量是滞后股息（`$$Div_{i,t - 1}$$`）和净收入减优先股股息（`$$P_{it}$$`）。投资和股息方程中的所有变量均以每股为基础计量。债务融资回归中的自变量是滞后账面杠杆率（`$$Leverage_{i,t - 1}$$`）、滞后总资产的自然对数（`$$ln A_{i,t - 1}$$`）和滞后息税前利润除以总资产（`$$E_{i,t - 1} /A_{i,t - 1}$$`）。括号中的数字是系数的标准误。^* *p* < 0.10, ^(**) *p* < 0.05, ^(***) *p* < 0.01。

##### 表 22.4
3SLS 结果：强生公司案例

| | *因变量* | | |
| --- | --- | --- | --- |
| | `$$Inv_{it}$$` | `$$Div_{it}$$` | `$$Leverage_{it}$$` |
| `$$Div_{it}$$` | −0.9507^(***) | | 0.0054 |
| | (0.1664) | | (0.0198) |
| `$$Leverage_{it}$$` | 7.8215^(***) | 1.0104^(**) | |
| | (1.2650) | (0.4489) | |
| `$$Inv_{it}$$` | | −0.0276^* | 0.0006 |
| | | (0.0148) | (0.0030) |
| `$$Inv_{i,t - 1}$$` | 0.0581^* | | |
| | (0.0323) | | |
| `$$Q_{it}$$` | 0.2496^(***) | | |
| | (0.0097) | | |
| `$$Leverage_{i,t - 1}$$` | | | 0.7835^(***) |
| | | | (0.0989) |
| `$$ln A_{i,t - 1}$$` | | | 0.0097 |
| | | | (0.0105) |
| `$$E_{i,t - 1} /A_{i,t - 1}$$` | | | −0.0653 |
| | | | (0.3502) |
| `$$Div_{i,t - 1}$$` | | 0.6196^(***) | |
| | | (0.0766) | |
| `$$P_{it}$$` | | 0.2055^(***) | |
| | | (0.0356) | |
| *常数项* | −2.3771^(***) | −0.5971^(***) | 0.0029 |
| | (0.5196) | (0.1893) | (0.0778) |
| 观测值 | 54 | 54 | 54 |
| 调整后 R² | 0.9701 | 0.9002 | 0.8549 |




|   | `Inv_{it}` | `Div_{it}` | `Leverage_{it}` |
| --- | --- | --- | --- |
| `Div_{it}` | −0.9827^(***) |   | -0.0035 |
| (0.0931) |   | (0.0103) |
| `Leverage_{it}` | 8.1380^(***) | 0.9683^(***) |   |
| (0.7077) | (0.2466) |   |
| `Inv_{it}` |   | −0.0293^(***) | 0.0010 |
|   | (0.0079) | (0.0016) |
| `Inv_{i,t - 1}` | 0.0953^(***) |   |   |
| (0.0168) |   |   |
| `Q_{it}` | 0.2436^(***) |   |   |
| (0.0053) |   |   |
| `Leverage_{i,t - 1}` |   |   | 0.8220^(***) |
|   |   | (0.0518) |
| `ln A_{i,t - 1}` |   |   | 0.0097^* |
|   |   | (0.0054) |
| `E_{i,t - 1} /A_{i,t - 1}` |   |   | −0.2657 |
|   |   | (0.1790) |
| `Div_{i,t - 1}` |   | 0.6193^(***) |   |
|   | (0.0408) |   |
| `P_{it}` |   | 0.2080^(***) |   |
|   | (0.0183) |   |
| *常数项* | −2.5608^(***) | −0.5792^(***) | 0.0360 |
|   | (0.2906) | (0.1040) | (0.0406) |
| 观测值 | 54 | 54 | 54 |
| 调整后 R² | 0.9681 | 0.8980 | 0.8486 |

本表展示了投资、股利和债务融资联立方程系统模型的三阶段最小二乘法回归结果：

`Inv_{it} = \alpha_{1i} + \alpha_{2i} Div_{it} + \alpha_{3i} Leverage_{it} + \alpha_{4i} Inv_{i,t - 1} + \alpha_{5i} Q_{it} + \epsilon_{it},`

`Div_{it} = \beta_{1i} + \beta_{2i} Inv_{it} + \beta_{3i} Leverage_{it} + \beta_{4i} Div_{i,t - 1} + \beta_{5i} P_{it} + \eta_{it},`

`Leverage_{it} = \gamma_{1i} + \gamma_{2i} Inv_{it} + \gamma_{3i} Div_{it} + \gamma_{4i} Leverage_{i,t - 1} + \gamma_{5i} ln A_{i,t - 1} + \gamma_{6i} \left( {E_{i,t - 1} /A_{i,t - 1} } \right) + \xi_{it},`

三个内生变量分别是 `Inv_{it}`、`Div_{it}` 和 `Leverage_{it}`，分别代表净厂房和设备、股利以及账面杠杆率。其他变量与表 22.4 相同。括号内的数字是系数的标准误。方括号中的符号是回归中每个变量的预期符号。^* *p* < 0.10, ^(**) *p* < 0.05, ^(***) *p* < 0.01

##### 表 22.5

GMM 结果：强生公司案例

|   | *因变量* |
| --- | --- |
|   | `Inv_{it}` | `Div_{it}` | `Leverage_{it}` |
| --- | --- | --- | --- |
| `Div_{it}` | −0.9014^(***) |   | −0.0045 |
| (0.0693) |   | (0.0070) |
| `Leverage_{it}` | 7.8582^(***) | 0.5768^(***) |   |
| (0.4749) | (0.1737) |   |
| `Inv_{it}` |   | −0.0461^(***) | 0.0016 |
|   | (0.0053) | (0.0011) |
| `Inv_{i,t - 1}` | 0.0790^(***) |   |   |
| (0.0084) |   |   |
| `Q_{it}` | 0.2456^(***) |   |   |
| (0.0041) |   |   |
| `Leverage_{i,t - 1}` |   |   | 0.7838^(***) |
|   |   | (0.0445) |
| `ln A_{i,t - 1}` |   |   | 0.0098^* |
|   |   | (0.0043) |
| `E_{i,t - 1} /A_{i,t - 1}` |   |   | −0.1738 |
|   |   | (0.1219) |
| `Div_{i,t - 1}` |   | 0.5280^(***) |   |
|   | (0.0478) |   |
| `P_{it}` |   | 0.2585^(***) |   |
|   | (0.0210) |   |
| *常数项* | −2.5196^(***) | −0.4035^(***) | 0.0206 |
|   | (0.1751) | (0.0708) | (0.0295) |
| 观测值 | 54 | 54 | 54 |
| 调整后 R² | 0.9693 | 0.8871 | 0.8491 |

本表展示了投资、股利和债务融资联立方程系统模型的广义矩量法回归结果：

`Inv_{it} = \alpha_{1i} + \alpha_{2i} Div_{it} + \alpha_{3i} Leverage_{it} + \alpha_{4i} Inv_{i,t - 1} + \alpha_{5i} Q_{it} + \epsilon_{it},`

`Div_{it} = \beta_{1i} + \beta_{2i} Inv_{it} + \beta_{3i} Leverage_{it} + \beta_{4i} Div_{i,t - 1} + \beta_{5i} P_{it} + \eta_{it},`

`Leverage_{it} = \gamma_{1i} + \gamma_{2i} Inv_{it} + \gamma_{3i} Div_{it} + \gamma_{4i} Leverage_{i,t - 1} + \gamma_{5i} ln A_{i,t - 1} + \gamma_{6i} \left( {E_{i,t - 1} /A_{i,t - 1} } \right) + \xi_{it},`

三个内生变量分别是 `Inv_{it}`、`Div_{it}` 和 `Leverage_{it}`，分别代表净厂房和设备、股利以及账面杠杆率。其他变量与表 22.4 相同。括号内的数字是系数的标准误。^* *p* < 0.10, ^(**) *p* < 0.05, ^(***) *p* < 0.01




首先，观察投资方程（例如，表 22.3），股利`Div_{it}`对投资支出水平`Inv_{it}`有负向影响。投资与股利之间的这种负相关关系与 McCabe (1979)以及 Peterson 和 Benesh (1983)的研究一致。他们认为，股利是资金的竞争性用途，公司必须选择将资金用于投资还是股利。此外，融资决策（`Leverage_{it}`）对投资（`Inv_{it}`）有正向影响。我们的发现，即债务融资的增加增强了可用于投资支出的资金，这与 McDonald 等人 (1975)、McCabe (1979)、Peterson 和 Benesh (1983)、John 和 Nachman (1985)以及 Froot 等人 (1993)的研究一致。

其次，关于股利决策（例如，表 22.3），债务融资对股利的影响显著为正，表明外部融资的增加应对股利产生正向影响。杠杆与股利之间的正相关关系与 McCabe (1979)、Peterson 和 Benesh (1983)以及 Switzer (1984)的研究一致。此外，投资支出水平的增加对股利有负向影响，因为投资和股利是资金的竞争性用途。

第三，转向融资决策（例如，表 22.3），只有滞后期的杠杆对杠杆水平有显著的正向影响。然而，投资和股利决策对杠杆水平没有显著影响。这一发现支持了强生公司可能有一个理想的最优杠杆水平的观点。

此外，强生公司控制变量的结果如下所示。首先，产出`Q_{it}`对投资的影响显著为正，这与 Fama (1974)的研究一致。其次，股利模型中`P_{it}`的系数显著为正，意味着净利润较高的公司倾向于增加股利支付。第三，在债务融资方程中，只有`ln A_{i,t - 1}`的系数显著为正，表明大公司比小公司使用更多的杠杆。这一发现源于大公司往往比小公司拥有更高的声誉和更少的信息不对称，因此大公司能以更低的成本融资。规模与杠杆之间的正相关关系与 Fama 和 French (2002)、Flannery 和 Rangan (2006)以及 Frank 和 Goyal (2009)的研究一致。

## B. IBM 案例

表 22.6、22.7 和 22.8 分别展示了 IBM 案例联立方程模型的 2SLS、3SLS 和 GMM 估计结果。总体而言，我们通过 2SLS、3SLS 和 GMM 方法得出的关于这三个财务决策之间关系的发现是相似的。IBM 公司三个财务决策的结果总结如下。

##### 表 22.6 2SLS 结果：IBM 案例

|   | *因变量* |
| --- | --- |
|   | `Inv_{it}` | `Div_{it}` | `Leverage_{it}` |
| --- | --- | --- | --- |
| `Div_{it}` | −0.2382 |   | −0.0012 |
| (0.3815) |   | (0.0034) |
| `Leverage_{it}` | −45.4795^(***) | 1.0228 |   |
| (5.6080) | (1.3274) |   |
| `Inv_{it}` |   | 0.0149 | 0.0012 |
|   | (0.0214) | (0.0009) |
| `Inv_{i,t - 1}` |   |   |   |
| 0.2404^(***) |   |   |
|   | (0.0684) |   |   |
| `Q_{it}` |   |   |   |
| 0.2964^(***) |   |   |
|   | (0.0366) |   |   |
| `Leverage_{i,t - 1}` |   |   |   |
|   |   | 0.9306^(***) |
|   |   |   | (0.0640) |
| `ln A_{i,t - 1}` |   |   |   |
|   |   | 0.0284^(**) |
|   |   |   | (0.0112) |
| `E_{i,t - 1} /A_{i,t - 1}` |   |   |   |
|   |   | −0.0224 |
|   |   | (0.1599) |
| `Div_{i,t - 1}` |   | 0.5499^(***) |   |
|   | (0.0835) |   |
| `P_{it}` |   | 0.1640^(***) |   |
|   | (0.0309) |   |
| *常数项* | 23.2712^(***) | −1.8168 | −0.2790^* |
|   | (4.2838) | (1.2531) | (0.1502) |
| 观测值 | 54 | 54 | 54 |
| 调整后 R² | 0.9221 | 0.7734 | 0.9759 |

本表展示了投资、股利和债务融资联立方程系统模型的 2SLS 回归结果：

```
Inv_{it} = \alpha_{1i} + \alpha_{2i} Div_{it} + \alpha_{3i} Leverage_{it} + \alpha_{4i} Inv_{i,t - 1} + \alpha_{5i} Q_{it} + \epsilon_{it}, 
```

```
Div_{it} = \beta_{1i} + \beta_{2i} Inv_{it} + \beta_{3i} Leverage_{it} + \beta_{4i} Div_{i,t - 1} + \beta_{5i} P_{it} + \eta_{it}, 
```

```
Leverage_{it} = \gamma_{1i} + \gamma_{2i} Inv_{it} + \gamma_{3i} Div_{it} + \gamma_{4i} Leverage_{i,t - 1} + \gamma_{5i} ln A_{i,t - 1} + \gamma_{6i} \left( {E_{i,t - 1} /A_{i,t - 1} } \right) + \xi_{it}, 
```



三个内生变量分别是 `Inv_{it}`、`Div_{it}` 和 `Leverage_{it}`，分别代表净厂房与设备、股息和账面杠杆率。投资回归中的自变量是滞后投资（`Inv_{i,t - 1}`）以及销售额加存货变动（`Q_{it}`）。股息回归中的自变量是滞后股息（`Div_{i,t - 1}`）以及净收入减去优先股股息（`P_{it}`）。投资和股息方程中的所有变量均以每股为基础衡量。债务融资回归中的自变量是滞后账面杠杆（`Leverage_{i,t - 1}`）、滞后总资产的自然对数（`ln A_{i,t - 1}`）以及滞后息税前利润除以总资产（`E_{i,t - 1} /A_{i,t - 1}`）。括号内的数字是系数的标准误。^* *p* < 0.10, ^(**) *p* < 0.05, ^(***) *p* < 0.01

##### 表 22.7

**3SLS 结果：IBM 案例**

|   | *因变量* |
| --- | --- |
|   | `Inv_{it}` | `Div_{it}` | `Leverage_{it}` |
| --- | --- | --- | --- |
| `Div_{it}` | −0.3028 |   | −0.0015 |
| (0.2107) |   | (0.0018) |
| `Leverage_{it}` | −42.5825^(***) | 0.8453 |   |
| (3.0531) | (0.7312) |   |
| `Inv_{it}` |   | 0.0112 | 0.0012^(**) |
|   | (0.0118) | (0.0005) |
| `Inv_{i,t - 1}` | 0.2958^(***) |   |   |
| (0.0364) |   |   |
| `Q_{it}` | 0.2809^(***) |   |   |
| (0.0200) |   |   |
| `Leverage_{i,t - 1}` |   |   | 0.9285^(***) |
|   |   | (0.0349) |
| `ln A_{i,t - 1}` |   |   | 0.0304^(***) |
|   |   | (0.0061) |
| `E_{i,t - 1} /A_{i,t - 1}` |   |   | −0.0012 |
|   |   | (0.0872) |
| `Div_{i,t - 1}` |   | 0.5713^(***) |   |
|   | (0.0454) |   |
| `P_{it}` |   | 0.1590^(***) |   |
|   | (0.0163) |   |
| *常数项* | 21.5511^(***) | −1.6140^(**) | −0.3031^(***) |
|   | (2.3508) | (0.6898) | (0.0819) |
| 观测值 | 54 | 54 | 54 |
| 调整后 R² | 0.9190 | 0.7669 | 0.9753 |

本表展示了投资、股息和债务融资联立方程组模型的 3SLS 回归结果：

```
Inv_{it} = \alpha_{1i} + \alpha_{2i} Div_{it} + \alpha_{3i} Leverage_{it} + \alpha_{4i} Inv_{i,t - 1} + \alpha_{5i} Q_{it} + \epsilon_{it}, 
```

```
Div_{it} = \beta_{1i} + \beta_{2i} Inv_{it} + \beta_{3i} Leverage_{it} + \beta_{4i} Div_{i,t - 1} + \beta_{5i} P_{it} + \eta_{it}, 
```

```
Leverage_{it} = \gamma_{1i} + \gamma_{2i} Inv_{it} + \gamma_{3i} Div_{it} + \gamma_{4i} Leverage_{i,t - 1} + \gamma_{5i} \ln A_{i,t - 1} + \gamma_{6i} (E_{i,t - 1} /A_{i,t - 1} ) + \xi_{it}, 
```

三个内生变量分别是 `Inv_{it}`、`Div_{it}` 和 `Leverage_{it}`，分别代表净厂房与设备、股息和账面杠杆率。其他变量与表 22.4 相同。括号内的数字是系数的标准误。方括号中的符号是每个回归变量的预期符号。^* *p* < 0.10, ^(**) *p* < 0.05, ^(***) *p* < 0.01

##### 表 22.8

**GMM 结果：IBM 案例**

|   | *因变量* |
| --- | --- |
|   | `Inv_{it}` | `Div_{it}` | `Leverage_{it}` |
| --- | --- | --- | --- |
| `Div_{it}` | −0.0309 |   | −0.0017^* |
| (0.1634) |   | (0.0010) |
| `Leverage_{it}` | −35.8505^(***) | −0.9110^(**) |   |
| (2.1937) | (0.3846) |   |
| `Inv_{it}` |   | −0.0120 | 0.0016^(***) |
|   | (0.0088) | (0.0003) |
| `Inv_{i,t - 1}` | 0.4382^(***) |   |   |
| (0.0300) |   |   |
| `Q_{it}` | 0.2016^(***) |   |   |
| (0.0160) |   |   |
| `Leverage_{i,t - 1}` |   |   | 0.9434^(***) |
|   |   | (0.0299) |
| `ln A_{i,t - 1}` |   |   | 0.0437^(***) |
|   |   | (0.0043) |
| `E_{i,t - 1} /A_{i,t - 1}` |   |   | 0.1056 |
|   |   | (0.0710) |
| `Div_{i,t - 1}` |   | 0.8039^(***) |   |
|   | (0.0520) |   |
| `P_{it}` |   | 0.0921^(***) |   |
|   | (0.0156) |   |
| *常数项* | 19.9544^(***) | 0.3580 | −0.4845^(***) |
|   | (1.4990) | (0.4224) | (0.0534) |
| 观测值 | 54 | 54 | 54 |
| 调整后 R² | 0.9063 | 0.7013 | 0.9190 |

本表展示了投资、股息和债务融资联立方程组模型的 GMM 回归结果：

```
Inv_{it} = \alpha_{1i} + \alpha_{2i} Div_{it} + \alpha_{3i} Leverage_{it} + \alpha_{4i} Inv_{i,t - 1} + \alpha_{5i} Q_{it} + \epsilon_{it}, 
```

```
Div_{it} = \beta_{1i} + \beta_{2i} Inv_{it} + \beta_{3i} Leverage_{it} + \beta_{4i} Div_{i,t - 1} + \beta_{5i} P_{it} + \eta_{it}, 
```

```
Leverage_{it} = \gamma_{1i} + \gamma_{2i} Inv_{it} + \gamma_{3i} Div_{it} + \gamma_{4i} Leverage_{i,t - 1} + \gamma_{5i} ln A_{i,t - 1} + \gamma_{6i} \left( {E_{i,t - 1} /A_{i,t - 1} } \right) + \xi_{it}, 
```



三个内生变量分别是 `Inv_{it}`、`Div_{it}` 和 `Leverage_{it}`，分别代表净厂房与设备、股息和账面杠杆率。其他变量与表 22.4 相同。括号内的数字是系数的标准误差。^* *p* < 0.10, ^(**) *p* < 0.05, ^(***) *p* < 0.01

首先，关于投资决策，只有融资决策对投资支出水平有显著的负面影响。其次，关于股息决策，投资和融资决策对股息支付均无显著影响。第三，关于融资决策，只有投资决策对杠杆水平有显著的正面影响。最后，IBM 公司的控制变量结果与强生公司的研究发现相似。总体而言，我们的研究结果支持 IBM 公司的投资和融资决策是同时做出的。也就是说，应在联立方程组框架内考虑投资与融资决策之间的相互作用。

## 22.5 结论

在本章中，我们探讨了与联立方程组相关的内生性问题，并介绍了 2SLS、3SLS 和 GMM 估计方法如何处理内生性问题。除了回顾联立方程在资本结构决策中的应用外，我们还使用强生公司和 IBM 公司 1966 年至 2019 年的年度数据，通过运用 2SLS、3SLS 和 GMM 方法，在联立方程组中检验了公司投资、杠杆和股息支付政策之间的相互关系。我们从 2SLS、3SLS 和 GMM 方法得出的这三项财务决策之间关系的研究结果是相似的。总体而言，我们的研究表明，这三项公司决策是共同决定的，并且应在联立方程框架内考虑它们之间的相互作用。

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2023J. Lee et al.Essentials of Excel VBA, Python, and R[`doi.org/10.1007/978-3-031-14283-3_23`](https://doi.org/10.1007/978-3-031-14283-3_23)

# 23. 三种用于估计二项式期权定价模型和布莱克-斯科尔斯期权定价模型的替代程序

John Lee^(1  ), Jow-Ran Chang^(2  ), Lie-Jane Kao^(3  ) and Cheng-Few Lee^(4  )(1)Center for PBBEF Research, Morris Plains, NJ, USA(2)National Tsing Hua University, Hsinchu, Taiwan(3)College of Finance, Takming University of Science and Technology, Taipei City, Taiwan(4)Rutgers School of Business, The State University of New Jersey, North Brunswick, NJ, USAJohn Lee (Corresponding author)Email: johnleeexcelvba@gmail.comJow-Ran ChangEmail: jrchang@mx.nthu.edu.twLie-Jane KaoEmail: ljkao@gs.takming.edu.twCheng-Few LeeEmail: cflee@business.rutgers.edu

## 23.1 引言

在第 5 章中，我们使用 Microsoft Excel 程序为二项式定价模型创建大型决策树，以计算看涨期权和看跌期权的价格。在本章中，我们将展示 Microsoft Excel 程序以及用于以下情况的看涨和看跌期权价格的 R 代码：(a) 个股的布莱克-斯科尔斯模型，(b) 股票指数的布莱克-斯科尔斯模型，以及 (c) 货币的布莱克-斯科尔斯模型。第 23.2 节介绍了使用 Microsoft Excel 程序的期权定价模型，第 23.3–23.5 节分别介绍了用于计算个股、股票指数和货币期权价格的 Microsoft Excel 程序。第 23.6 节介绍了使用二叉树模型计算期权价格的 R 代码。第 23.7 节介绍了使用布莱克-斯科尔斯模型计算期权价格的 R 代码。第 23.8 节总结了本章。附录 23.1 介绍了使用二叉树模型计算期权价格的 SAS 程序。附录 23.2 介绍了使用布莱克-斯科尔斯模型计算期权价格的 SAS 程序。

## 23.2 用于二叉树期权定价模型的 Microsoft Excel 程序

在第 5 章中，我们通过从最后一期向前一期进行反向定价来为看涨和看跌期权定价。这种为看涨和看跌期权定价的方法适用于任何 *n* 期。为两期的看涨期权定价需要七组计算。随着 *n* 的增加，计算数量急剧增加。表 23.1 列出了特定时期数的计算次数。

表 23.1

特定时期数的计算次数

| 时期 | 计算次数 |
| --- | --- |
| 1 | 3 |
| 2 | 7 |
| 3 | 15 |
| 4 | 31 |
| 5 | 63 |
| 6 | 127 |
| 7 | 255 |
| 8 | 511 |
| 9 | 1023 |
| 10 | 2047 |
| 11 | 4065 |
| 12 | 8191 |

表 23.2

欧式看涨和看跌期权的输入

![](img/505482_2_En_23_Tab2_HTML.png)

表 23.3

欧式看涨和看跌期权的输出



![](img/505482_2_En_23_Tab3_HTML.png)

经过两个时期后，计算和创建看涨期权与看跌期权的决策树变得非常繁琐。为了解决这个问题，开发了 Microsoft Excel 程序`binomialoptionpricingmodel.xlsm`来进行计算并创建决策树：(1) 股票价格；(2) 看涨期权价格；以及 (3) 看跌期权价格，如下所示：

![](img/505482_2_En_23_Figa_HTML.png)
![](img/505482_2_En_23_Figb_HTML.png)
![](img/505482_2_En_23_Figc_HTML.png)

Benninga (2000, p 260) 将具有`n`个时期的二叉树期权定价模型中的看涨期权价格定义为

![$$ C = \sum\limits_{i = 0}^{n} {\left( {\begin{array}{*{20}c} n \\ i \\ \end{array} } \right)q_{u}^{i} q_{d}^{n - i} \max [} S(1 + u)^{i} (1 + d)^{n - i} - X,0] $$](images/505482_2_En_23_Chapter/505482_2_En_23_Chapter_TeX_Equ1.png)

(23.1)

而具有`n`个时期的二叉树期权定价模型中的看跌期权价格定义为

![$$ P = \sum\limits_{i = 0}^{n} {\left( {\begin{array}{*{20}c} n \\ i \\ \end{array} } \right)q_{u}^{i} q_{d}^{n - i} \max [} X - S(1 + u)^{i} (1 + d)^{n - i} ,0]. $$](images/505482_2_En_23_Chapter/505482_2_En_23_Chapter_TeX_Equ2.png)

(23.2)

Lee 等人 (2000, p 237) 将具有`n`个时期的二叉树期权定价模型中的看涨期权定价定义为

![$$ C = \frac{1}{{R^{n} }}\sum\limits_{k = 0}^{n} {\frac{n!}{{k!(n - k!)}}p^{k} (1 - p)^{n - k} \max [} 0,(1 + u)^{k} (1 + d)^{n - k} S - X]. $$](images/505482_2_En_23_Chapter/505482_2_En_23_Chapter_TeX_Equ3.png)

(23.3)

那么，具有`n`个时期的二叉树期权定价模型中的看跌期权定价则定义为

![$$ P = \frac{1}{{R^{n} }}\sum\limits_{k = 0}^{n} {\frac{n!}{{k!(n - k!)}}p^{k} (1 - p)^{n - k} \max [} 0,X - (1 + u)^{k} (1 + d)^{n - k} S]. $$](images/505482_2_En_23_Chapter/505482_2_En_23_Chapter_TeX_Equ4.png)

(23.4)

## 23.3 个股的布莱克-斯科尔斯期权定价模型

个股的看涨期权公式可定义为

![$$ C = SN(d_{1} ) - Xe^{ - r(T)} N(d_{2} ), $$](img/505482_2_En_23_Chapter_TeX_Equ5.png)

(23.5)

其中

![$$ d_{1} = \frac{{\ln \left( \frac{S}{X} \right) + \left( {r + \frac{1}{2}\sigma_{{}}^{2} } \right)T}}{{\sigma_{{}} \sqrt T }}, $$](img/505482_2_En_23_Chapter_TeX_Equa.png)

![$$ d_{2} = \frac{{\ln \left( \frac{S}{X} \right) + \left( {r - \frac{1}{2}\sigma_{{}}^{2} } \right)T}}{{\sigma_{{}} \sqrt T }} = d_{1} - \sigma_{{}} \sqrt T , $$](img/505482_2_En_23_Chapter_TeX_Equb.png)

`C` = 看涨期权价格，
`S` = 股票当前价格，
`X` = 期权执行价格，
`e` = 2.71828，
`r` = 短期利率（国库券利率）= `R[f]`，
`T` = 期权到期时间（以年为单位），
`N(d[i])` = 累积标准正态分布值（`i` = 1,2），以及
`σ²` = 股票收益率的方差。

看跌期权公式可定义为

![$$ P = Xe^{ - r(T)} N( - d_{2} ) - SN( - d_{1} ), $$](img/505482_2_En_23_Chapter_TeX_Equ6.png)

(23.6)

其中 `P` = 看跌期权价格。下文展示了如何设置 Microsoft Excel 来解决该问题，假设 `S` = 42，`X` = 40，`r` = 0.1，`σ` = 0.2，`T` = 0.5。

下文展示了输出结果：

从 Excel 输出中，我们发现看涨期权和看跌期权的价格分别为 4.76 美元和 0.81 美元。

## 23.4 股票指数的布莱克-斯科尔斯期权定价模型

股票指数的看涨期权公式可定义为

![$$ C = Se^{ - q(T)} N(d_{1} ) - Xe^{ - r(T)} N(d_{2} ), $$](img/505482_2_En_23_Chapter_TeX_Equ7.png)

(23.7)

其中

![$$ d_{1} = \frac{{\ln (S/X) + (r - q + \frac{{\sigma^{2} }}{2})(T)}}{\sigma \sqrt T }, $$](img/505482_2_En_23_Chapter_TeX_Equc.png)

![$$ d_{2} = \frac{{\ln (S/X) + (r - q - \frac{{\sigma^{2} }}{2})(T)}}{\sigma \sqrt T } = d_{1} - \sigma \sqrt T , $$](img/505482_2_En_23_Chapter_TeX_Equd.png)

`q` = 股息收益率，
`S` = 指数值，
`X` = 执行价格，
`r` = 短期利率（国库券利率）= `R[f]`，
`T` = 期权到期时间（以年为单位），
`N(d[i])` = 累积标准正态分布值（`i` = 1, 2），以及
`σ²` = 股票收益率的方差。

股票指数的看跌期权公式可定义为

![$$ P = Xe^{ - r(T)} N( - d_{2} ) - Se^{ - q(T)} N( - d_{1} ), $$](img/505482_2_En_23_Chapter_TeX_Equ8.png)

(23.8)

其中 `P` = 看跌期权价格。下文展示了如何设置 Microsoft Excel 来解决该问题，假设 `S` = 950，`X` = 900，`r` = 0.06，`σ` = 0.15，`q` = 0.03，`T` = 2/12。

表 23.4

欧式看涨和看跌期权的输入参数

![](img/505482_2_En_23_Tab4_HTML.png)

下文展示了输出结果：

表 23.5

表 23.5 中函数的计算结果

![](img/505482_2_En_23_Tab5_HTML.png)

从 Excel 输出中，我们发现看涨期权和看跌期权的价格分别为 59.26 美元和 5.01 美元。

## 23.5 货币的布莱克-斯科尔斯期权定价模型

货币的看涨期权公式可定义为

![$$ C = Se^{{ - r_{f} (T)}} N(d_{1} ) - Xe^{ - r(T)} N(d_{2} ), $$](img/505482_2_En_23_Chapter_TeX_Eque.png)

其中

![$$ d_{1} = \frac{{\ln (S/X) + (r - r_{f} + \frac{{\sigma^{2} }}{2})(T)}}{\sigma \sqrt T }, $$](img/505482_2_En_23_Chapter_TeX_Equf.png)

![$$ d_{2} = \frac{{\ln (S/X) + (r - r_{f} - \frac{{\sigma^{2} }}{2})(T)}}{\sigma \sqrt T } = d_{1} - \sigma \sqrt T , $$](img/505482_2_En_23_Chapter_TeX_Equg.png)

`S` = 即期汇率，
`r` = 本国无风险利率，
`X` = 执行价格，
`T` = 期权到期时间（以年为单位），
`N(d[i])` = 累积标准正态分布值（`i` = 1, 2），以及
`σ` = 即期汇率的标准差。

货币的看跌期权公式可定义为

![$$ P = Xe^{ - r(T)} N( - d_{2} ) - Se^{{ - r_{f} (T)}} N( - d_{1} ), $$](img/505482_2_En_23_Chapter_TeX_Equ9.png)

(23.9)

其中 `P` = 看跌期权价格。假设 `S` = 130，`X` = 125，`r` = 0.06，`r[f]` = 0.02，`σ` = 0.15，`T` = 4/12。下文展示了如何设置 Microsoft Excel 来解决该问题。

表 23.6

欧式看涨和看跌期权的输入参数及 Excel 函数

![](img/505482_2_En_23_Tab6_HTML.png)

下文展示了 Microsoft Excel 程序的输出结果：

表 23.7

表 23.6 中函数的计算结果

![](img/505482_2_En_23_Tab7_HTML.png)

从 Excel 输出中，我们发现看涨期权和看跌期权的价格分别为 8.43 美元和 1.82 美元。

## 23.6 实现二叉树期权定价模型的 R 代码

当前股票价格为 `S` = 100 美元，执行价格为 `X` = 100 美元。上涨和下跌因子分别为 `u` = 1.175 和 `d` = 0.85。利率为 `r` = 7%。`n` = 5 个时期的二叉树可以通过以下`R`代码创建：

![](img/505482_2_En_23_Figd_HTML.png)

输出结果如下所示：

1.  (i)

    欧式看涨期权：

![](img/505482_2_En_23_Fige_HTML.png)

1.  (ii)

    欧式看跌期权：

![](img/505482_2_En_23_Figf_HTML.png)

## 23.7 使用布莱克-斯科尔斯模型计算期权价格的 R 代码

在本节中，我们编写 R 代码来为期权定价，包括个股、股票指数和货币期权。我们使用与前面章节相同的例子来展示 R 中的结果。

![](img/505482_2_En_23_Figg_HTML.png)

1.  (i)



# 个股期权模型

当前股价 `S` = $42，执行价格 `X` = $40。利率 `r` = 10%，波动率 `sig` = 0.2，到期时间 = 0.5 年，欧式看涨期权和看跌期权价格如下。

| 观测值 | d1 | d2 | C（欧式看涨期权价格） | P（欧式看跌期权价格） |
| --- | --- | --- | --- | --- |
| 1 | 0.7693 | 0.6278 | 4.7594 | 0.8086 |

## (ii) 股票指数期权模型

当前股票指数 `S` = $950，执行价格 `X` = $900。利率 `r` = 6%，波动率 `sig` = 0.15，股息率 = 3%，到期时间 = 1/6 年，欧式看涨期权和看跌期权价格如下。

| 观测值 | d1 | d2 | C（欧式看涨期权价格） | P（欧式看跌期权价格） |
| --- | --- | --- | --- | --- |
| 1 | 0.9952 | 0.9339 | 59.2225 | 5.0055 |

## (iii) 货币期权

当前汇率 `S` = $130，执行价格 `X` = $125。利率 `r` = 6%，波动率 `sig` = 0.15，外币利率 = 2%，到期时间 = 1/3 年，欧式看涨期权和看跌期权价格如下：

| 观测值 | d1 | d2 | C（欧式看涨期权价格） | P（欧式看跌期权价格） |
| --- | --- | --- | --- | --- |
| 1 | 0.6501 | 0.5635 | 8.4275 | 1.8162 |

## 23.8 总结

本章介绍了二叉树期权定价模型和布莱克-斯科尔斯期权定价模型，然后展示了如何使用 Excel 估算个股期权、指数期权和货币期权的二叉树模型和布莱克-斯科尔斯模型。我们还展示了如何使用 R 语言估算二叉树和布莱克-斯科尔斯期权定价模型。最后，在附录中，我们展示了如何使用 SAS 语言编程来估算二叉树期权定价模型和布莱克-斯科尔斯期权定价模型。

---

1.  当将 `q = r` 代入 `υ = (δ² / (2(r - q)(α - 1))) * [e^(2(r - q)(α - 1)τ) - 1]` 时，我们可以使用洛必达法则来求得 `υ`。令 `x = r - q`，则 `lim(x→0) (δ² [e^(2x(α - 1)τ) - 1]) / (2x(α - 1)) = lim(x→0) (∂δ² [e^(2x(α - 1)τ) - 1] / ∂x) / (∂2x(α - 1) / ∂x) = lim(x→0) ((2(α - 1)τ)δ² [e^(2x(α - 1)τ)]) / (2(α - 1)) = lim(x→0) (τδ² [e^(2x(α - 1)τ)]) / 1 = τδ²`。 ↩︎
2.  如今，芝加哥商品交易所（CME）、芝加哥期货交易所（CBOT）、纽约商品交易所（NYMEX）和商品交易所（COMEX）已合并，并作为 CME 集团的指定合约市场（DCM）运营，该集团是全球领先且最多元化的衍生品市场。CME 集团网站：[`www.cmegroup.com/`](http://www.cmegroup.com/)。 ↩︎
3.  圣路易斯联邦储备银行网站：[`research.stlouisfed.org/`](http://research.stlouisfed.org/)。 ↩︎
4.  UCI 机器学习库可通过 [`archive.ics.uci.edu/ml/index.php`](https://archive.ics.uci.edu/ml/index.php) 访问。 ↩︎
5.  深度神经网络（DNN）通常具有两个以上的隐藏层。为简单起见，我使用了两个隐藏层。 ↩︎
6.  本小节部分内容改编自 Sun 和 Vasarhelyi（2018）。 ↩︎
7.  有关权重和偏差的更多信息，请阅读 [`deepai.org/machine-learning-glossary-and-terms/weight-artificial-neural-network`](https://deepai.org/machine-learning-glossary-and-terms/weight-artificial-neural-network) 和 [`docs.paperspace.com/machine-learning/wiki/weights-and-biases`](https://docs.paperspace.com/machine-learning/wiki/weights-and-biases)。 ↩︎
8.  有关激活函数的更多信息，请阅读 [`missinglink.ai/guides/neural-network-concepts/7-types-neural-network-activation-functions-right/`](https://missinglink.ai/guides/neural-network-concepts/7-types-neural-network-activation-functions-right/)。 ↩︎
9.  然而，当训练轮数达到某个点时，验证准确率开始下降，而训练准确率仍在上升。这意味着模型出现了过拟合。因此，最优训练轮数是验证准确率达到最高值的点。 ↩︎
10. 每个数据类别中属性的描述见附录 15.1。 ↩︎
11. [`www.h2o.ai/h2o-old/h2o-flow/`](https://www.h2o.ai/h2o-old/h2o-flow/)。 ↩︎
12. 有关交叉验证的更多信息，请阅读 [`towardsdatascience.com/5-reasons-why-you-should-use-cross-validation-in-your-data-science-project-8163311a1e79`](https://towardsdatascience.com/5-reasons-why-you-should-use-cross-validation-in-your-data-science-project-8163311a1e79)。 ↩︎
13. 采用 80:20 的数据分割比例，因为这是一个常见的经验法则（Guller 2015; Giacomelli 2013; Nisbet et al. 2009; Kloo 2015）。 ↩︎
14. 原始输入有 41 个属性。为所有类别的分类属性创建虚拟变量后，最终有 322 个属性。 ↩︎
15. 对于二元分类问题，只需使用逻辑激活函数的单个输出神经元：输出将是 0 到 1 之间的数字，可解释为正类的估计概率。负类的估计概率等于 1 减去该数字（Géron 2019）。这里，数字 2 用于表示有两个类别。 ↩︎
16. 在分割数据框时，H[2]O 不会给出精确的分割。它被设计为在大数据上使用概率分割方法而非精确分割以提高效率。例如，当指定 0.75/0.25 的分割时，H[2]O 将产生一个测试/训练分割，其期望值为 0.75/0.25，而非精确的 0.75/0.25。在小数据集上，生成的分割大小与期望值的偏差会比在大数据上更大，在大数据上它们将非常接近精确值。[`h2o-release.s3.amazonaws.com/h2o/master/3552/docs-website/h2o-docs/datamunge/splitdatasets.html`](http://h2o-release.s3.amazonaws.com/h2o/master/3552/docs-website/h2o-docs/datamunge/splitdatasets.html)。 ↩︎
17. 我们选择能给出最高 F1 分数的阈值，报告的指标值基于所选阈值。 ↩︎
18. 精确率 = 真阳性 / (真阳性 + 假阳性)。 ↩︎
19. 召回率 = 真阳性 / (真阳性 + 假阴性)。 ↩︎




20.  ![$${F}_{1}$$](img/505482_2_En_15_Chapter_TeX_IEq9.png)= 2 × (精确率 × 召回率)/(精确率 + 召回率)。↩︎

21.  ![$${F}_{2}$$](img/505482_2_En_15_Chapter_TeX_IEq11.png)= 5 × (精确率 × 召回率)/(4 × 精确率 + 召回率)。↩︎

22.  ![$${F}_{0.5} $$](img/505482_2_En_15_Chapter_TeX_IEq12.png)= ![$$\frac{5}{4}$$](img/505482_2_En_15_Chapter_TeX_IEq13.png) × (精确率 × 召回率)/(![$$ \frac{1}{4} $$](img/505482_2_En_15_Chapter_TeX_IEq14.png)×精确率 + 召回率)。↩︎

23.  金额的单位是巴西雷亚尔。↩︎

24.  分期付款限额的实际金额可能会超过银行为该客户提供的分期付款限额。当客户进行了一些还款后，这些资金会再次变得可供借用，从而发生这种情况。↩︎

25.  令 `x = 1/(1 + r)`。则
    ![$$PV = C\left( x \right)\left( {1 + x + \ldots + x^{N - 1} } \right) = C\left( x \right)\left( {\frac{{1 - x^{N} }}{1 - x}} \right) = C*\frac{1}{1 + r}*\frac{1 + r}{r}\left[ {1 - \frac{1}{{\left( {1 + r} \right)^{N} }}} \right]$$](images/505482_2_En_18_Chapter/505482_2_En_18_Chapter_TeX_Equaaa.png)
    由此可得公式 (18.6)。↩︎

26.  2 我们的分析仅限于两个时期，这便于图形化阐述。然而，即使放宽此限制，也会得出相同的结论。↩︎

27.  在下一章中，我们将讨论金融工具的估值。↩︎

28.  公式 19.17a 是公式 19.19 的一个特例。↩︎

29.  关于均匀密度函数性质的更详细讨论，请参阅 Hamburg (1983, pp. 100–101)。其他更现实的分布，如对数正态分布和正态分布，可用于改进此类模拟的实证结果。↩︎

30.  本章讨论了三种备选的财务规划模型。联立方程模型可在 Lee 和 Lee (2017) 的第 24 章中找到。线性规划模型可在第 22 和 23 章中找到。最后，计量经济学类型的财务规划模型可在第 26 章中找到。本章详细讨论了联立方程模型；然而，另外两个模型仅进行了简要讨论。有关这两个模型的更多信息，请参阅 Lee 和 Lee (2017)。↩︎

31.  线性规划和整数规划通常在 MBA 或本科运筹学课程中教授。关于这些方法的讨论，请参阅 Hillier 和 Lieberman 的《运筹学导论》。↩︎

32.  该问题的最佳线性规划解是仅接受项目 B (`X[B] = 2`)，这将产生最大 *NPV*，为 $82.68。解决此问题的过程可在第 21 章的附录 21.1 中找到。↩︎

33.  该技术考虑了投资、融资和股利政策之间的相互作用关系（在第 13 章中讨论）。↩︎

34.  假设所有五个决策变量都有目标值。在表 21–11 中，`X*[1,t]`、`X*[2,t]`、`X*[3,t]`、`X*[4,t]`、`X*[5,t]` 分别代表 `X[1,t]`、`X[2,t]`、`X[3,t]`、`X[4,t]`、`X[5,t]` 的目标值。↩︎

35.  如前所述，此约束在 Warren 和 Shelton 的模型以及 Carleton 的模型中也起着重要作用。↩︎

36.  展开公式 21.​11，我们得到。

    ```
    X[1,t] + X[2,t] + X[3,t] + X[4,t] + X[5,t] = X*[1,t] + X*[2,t] + X*[3,t] + X*[4,t] + X*[5,t] = Y[t.]
    ```
    ↩︎

37.  原始的 Spies 模型及其应用可在 Lee 和 Lee (2017) 中找到。此外，Tagart (1977) 提出了一种用于财务规划和分析的替代计量经济学模型。对此模型感兴趣的读者，请参阅 Lee 和 Lee (2017) 第 26 章以获取更多细节。↩︎

38.  不失一般性，我们假设期货合约的规模为 1。↩︎

39.  用于估计本节实证结果的 `R` 程序可在附录 21.4 中找到。↩︎

