

# Excel VBA、Python 与 R 精要：第二卷：金融衍生品、风险管理与机器学习（第2版）


## 前言

在本书的新版中，共有 49 章，分为两卷。第一卷题为“面向金融统计与投资组合分析的 Microsoft Excel VBA、Python 和 R”，包含 26 章。第二卷题为“面向金融衍生品、财务管理和机器学习的 Microsoft Excel VBA、Python 和 R”，包含 23 章。第一卷分为两部分。第一部分“金融统计”包含 21 章。第二部分“投资组合分析”包含 5 章。第二卷分为五部分。第一部分“Excel VBA”包含 3 章。第二部分“金融衍生品”包含 6 章。第三部分“Python 应用、面向金融衍生品和风险管理的机器学习”包含 6 章。第四部分“财务管理”包含 4 章，第五部分“面向金融分析和衍生品的 R 程序应用”包含 3 章。

本卷第一部分讨论 Microsoft Excel 程序的高级应用。第 2 章介绍 Excel 编程，第 3 章介绍 VBA 编程，第 4 章讨论 Excel 和 Excel VBA 中使用的专业技术。第二部分包含六章。第 5 章讨论用于二元期权定价模型的决策树方法，第 6 章讨论用于估算备选期权定价模型的 Microsoft Excel 方法，第 7 章讨论如何使用 Excel 估算隐含方差，第 8 章讨论希腊字母和投资组合保险，第 9 章讨论投资组合分析和期权策略，第 10 章讨论模拟及其应用。

第三部分包含六章，描述了 Python 应用、面向金融分析和风险管理的机器学习。这六章分别是：回归的线性模型（第 11 章）、核线性模型（第 12 章）、神经网络与深度学习（第 13 章）、备选机器学习方法在信用卡违约预测中的应用（第 14 章）、深度神经网络在预测信用卡违约中的应用（第 15 章），以及使用 Python 进行二元/三叉树期权定价（第 16 章）。

第四部分展示了如何使用 Excel 执行财务管理。第 17 章展示了如何使用 Excel 进行财务比率分析，第 18 章展示了如何使用 Excel 进行货币时间价值分析，第 19 章展示了如何在确定性和不确定性下使用 Excel 进行资本预算，第 20 章展示了如何将 Excel 用于财务规划和预测。最后，第五部分讨论 R 程序在金融分析和衍生品方面的应用。第 21 章讨论了套期保值比率的理论和应用。在本章中，我们展示了如何使用 R 程序，通过三种计量经济学方法来计算套期保值比率。第 22 章讨论了联立方程在金融研究中的应用，并使用了 R 程序。最后，第 23 章讨论了如何使用 R 程序来估算二元期权定价模型和 Black-Scholes 期权定价模型。

本卷中，第 14 章由 Huei-Wen Teng 和 Michael Lee 贡献。第 15 章由 Ting Sun 贡献，第 22 章由 Fu-Lai Lin 贡献。

本卷的两种可能应用：
- 补充金融衍生品和风险管理课程。
- 教导学生如何使用 Excel VBA、Python 和 R 分析金融衍生品并执行风险管理。

总之，本书可用于学术课程，也可供金融行业从业者使用。最后，我们感谢助手黄晓艺和 Natalie Krawczyk 的大力帮助。

美国新泽西州莫里斯普莱恩斯
台湾新竹
台湾台北市
美国新泽西州北不伦瑞克
2021

John Lee
Jow-Ran Chang
Lie-Jane Kao
Cheng-Few Lee


## 引言

### 1.1 引言

在本套书的**第一卷**中，我们已经展示了如何将Excel VBA、Python和R用于金融统计分析与投资组合分析。在本卷中，我们将进一步演示如何利用这些工具进行金融衍生品、机器学习、风险管理、财务管理和财务分析。在1.2节，我们简要描述了第一卷第1章的内容。在1.3节，我们将讨论本卷的结构。最后，在1.4节，我们将总结本章内容。

### 1.2 第一卷第1章简介

本套书的**第一卷**共有26章。该卷的导论章节讨论了：(a) Microsoft Excel 365的统计环境；(b) Python编程语言；(c) R编程语言；(d) 市场与金融数据的网页抓取；(e) 案例研究以及Google学习法与主动学习法；以及 (f) 本书的结构。在阅读第二卷之前，需要先阅读a、b、c、d和e项。A部分包含20章，讨论了不同的统计方法及其在金融、经济学、会计及其他商业领域的应用。在这一部分，使用了Microsoft Excel VBA、Python和R来研究金融统计。B部分包含六章，讨论了如何使用Microsoft Excel VBA进行投资组合分析与投资组合管理。

### 1.3 本卷结构

本书的**第二卷**共有23章。除导论章节外，第二卷分为五个部分。A部分包含三章，讨论Microsoft Excel VBA。B部分包含六章，讨论如何在金融衍生品中使用Excel VBA。C部分包含六章，讨论Python的应用、用于金融衍生品的机器学习以及风险管理。D部分包含四章，讨论如何使用Excel VBA进行财务管理。E部分包含三章，讨论R程序在财务分析与衍生品中的应用。

#### 1.3.1 Excel VBA

在本卷的B部分，有三章描述了如何使用Excel VBA进行Beta分析。在该部分的第2章，我们详细讨论了Excel编程入门。我们回顾了如何使用Excel的许多功能，包括Excel的宏录制器；Visual Basic编辑器；如何运行Excel宏；如何向工作簿添加宏代码；如何通过按钮应用Excel程序；子过程；以及消息框和编程帮助。

在第3章，我们讨论了VBA编程入门。我们讲解了Excel的对象模型；自动列出成员；对象浏览器；变量；Option Explicit语句；对象变量；函数；如何添加函数描述；指定函数类别；使用IF语句进行条件编程；For循环；While循环；数组；Option Base 1语句；集合；以及循环操作。

在第4章，我们讨论了Excel和Excel VBA中使用的一些专业技巧。我们讲解了如何查找表格的范围；Range对象的Offset属性；Range对象的Resize属性；Range对象的UsedRange属性；Excel中的特殊对话框；如何将列数据导入数组；如何将行数据导入数组；如何将数组数据传输到单元格区域；工作簿名称；动态范围；全局与局部工作簿名称；动态图表；以及如何搜索目录中的所有文件。

#### 1.3.2 金融衍生品

在金融衍生品部分（包含六章），我们试图展示如何使用Excel，通过决策树方法和布莱克-斯科尔斯模型来评估期权定价模型。此外，我们还展示了如何基于布莱克-斯科尔斯模型和CEV模型估计隐含波动率。同时也讨论了如何使用Excel进行模拟。

在该部分的第5章，我们讨论了用于二项式期权定价模型的决策树方法。我们讲解了看涨期权和看跌期权；期权定价：单期；看跌期权定价：单期；期权定价：两期；期权定价：四期；如何使用Excel构建二项式期权看涨树；美式期权；替代树方法（包括二项式和三项式期权定价模型）；以及如何从雅虎财经获取期权价格。总体而言，本章广泛展示了如何使用Excel VBA估计二项式和三项式欧式期权定价模型。此外，还演示了如何将二项式期权定价模型应用于美式期权。

在第6章，我们讨论了使用Microsoft Excel方法估计替代期权定价模型。我们讲解了个股的期权定价模型；股票指数的期权定价模型；货币的期权定价模型；期货期权；如何使用二元正态分布方法计算美式看涨期权；用于有一次股利支付的美式期权的布莱克近似法；以及股利收益率已知时的美式看涨期权。

在第7章，我们讨论了估计隐含波动率的替代方法。我们讲解了如何使用Excel，通过布莱克-斯科尔斯期权定价模型估计隐含波动率、波动率微笑；如何使用Excel，通过CEV模型估计波动率；WEBSERVICE Excel函数；如何获取特定日期的股票价格；计算节假日列表；以及如何计算历史波动率。

在第8章，我们讨论了希腊字母与投资组合保险。我们具体讨论了Delta、Theta、Gamma、Vega、Rho，股票期权对执行价格的敏感性公式，Delta、Theta和Gamma之间的关系，以及投资组合保险。

在第9章，我们讨论了投资组合分析与期权策略。我们讲解了求解联立方程的三种替代方法，以及如何使用马科维茨模型进行投资组合选择。同时，还详细讨论了用于期权投资决策的替代期权策略。

在第10章，我们讨论了替代模拟方法及其应用。我们讲解了蒙特卡洛模拟；对偶变量法；准蒙特卡洛模拟；以及它们的应用。

#### 1.3.3 Python的应用、用于金融衍生品的机器学习以及风险管理

在该部分的第11章，我们讨论了用于回归的线性模型。我们讲解了损失函数与最小二乘法；正则化最小二乘法——岭回归与Lasso回归；用于分类的逻辑回归：判别模型；K折交叉验证；基函数的类型；分类中的准确度度量；以及一个Python编程示例。

在第12章，我们讨论了核线性模型。我们讲解了核的构建、核回归——Nadaraya-Watson模型、相关向量机、用于回归的高斯过程；支持向量机；以及Python编程。

在第13章，我们讨论了神经网络与深度学习。我们讲解了前馈网络函数、网络训练、梯度下降优化、误差反向传播、神经网络中的正则化、早停法、切线传播、深度神经网络、循环神经网络、使用转换数据的训练——卷积神经网络，以及Python编程。

在第14章，我们讨论了五种替代机器学习方法在信用卡违约预测中的应用。我们讲解了数据描述、机器学习，以及一项研究计划。

在第15章，我们讨论了使用深度神经网络预测信用卡逾期的应用。我们回顾了相关文献、人工神经网络的方法论，并查看了数据与实验分析。

在第16章，我们讨论了使用Python进行二项式和三项式树期权定价。在本章，我们首先使用Excel重现了第6章的内容。然后，在附录16.1中，我们给出了用于二项式树期权定价的Python编程代码；在附录16.2中，我们展示了用于三项式树期权定价的Python编程代码。

#### 1.3.4 财务管理

在该部分的第17章，我们讨论了财务比率及其应用。我们讲解了财务报表；如何使用Excel计算静态财务比率；如何使用Excel计算DOL、DSL和DCL；并详细讨论了财务比率在投资决策中的应用。

在第18章，我们讨论了货币的时间价值分析。我们讲解了现值的基本概念；净现值法则的基础；复利与贴现过程；Excel在计算货币时间价值中的应用；以及## 1.3.5 R程序在金融分析与衍生品中的应用

E部分包含三章，展示了R编程如何有助于金融分析和衍生品研究。在本部分的第21章中，我们探讨了套期保值率的理论和应用。我们将讨论用于推导最优套期保值率的各种理论、用于估计最优套期保值率的不同方法、使用普通最小二乘法（OLS）、广义自回归条件异方差模型（GARCH）和误差修正模型（CECM）来估计最优套期保值率，以及套期保值期限、期货合约到期日、数据频率和套期保值效果。

在第22章中，我们首先讨论投资、融资和股利决策的联立方程模型。
随后，我们展示了如何使用R程序，通过两阶段最小二乘法、三阶段最小二乘法和广义矩方法来估计投资、融资和股利决策的经验结果。

在第23章中，我们回顾了先前在第5章和第6章讨论过的二项式、三项式和美式期权定价模型。然后，我们展示了如何使用R程序来估计二项式期权定价模型和Black–Scholes期权定价模型。

## 1.4 总结

在本卷中，我们展示了如何使用Excel VBA来评估二项式、三项式和美式期权模型。此外，我们还展示了如何估计基于Black–Scholes模型和恒定弹性方差模型的隐含波动率。期权策略和投资组合分析也在一定程度上进行了探讨。我们还展示了如何使用Excel来执行不同的模拟模型。

在本卷中，我们还展示了如何使用Python进行回归分析和信用分析。此外，Python在估计二项式和三项式期权定价模型方面的应用也进行了相当详细的讨论。

R语言在估计套期保值率以及研究投资、融资和股利政策之间关系方面的应用也在本卷中进行了讨论。我们还展示了如何使用R语言来估计二项式期权树。最后，在E部分中，我们还展示了如何使用R语言来为个股、股票指数和货币期权估计期权定价。

# 第一部分
Excel VBA

## Excel编程与Excel 365独有功能介绍

### 2.1 引言

Excel用户完成的很多工作是重复且耗时的。幸运的是，Excel为用户提供了一种强大而专业的编程语言以及一个强大而专业的编程环境来实现工作的自动化。本书将阐述一些通过Excel被称为Visual Basic for Applications或更常见的VBA编程语言可以完成的任务。

我们还将了解一些仅在Excel 365中可用的功能。

本章将分为以下几个部分。在2.2节中，我们将讨论Excel的宏录制器；在2.3节中，我们将讨论Excel的Visual Basic编辑器。在2.4节中，我们将了解如何运行Excel宏。2.5节讨论如何将宏代码添加到工作簿中。2.6节讨论宏按钮，2.7节讨论子过程。在2.8节中，我们了解消息框和编程帮助。在2.9节中，我们将讨论Excel 365的独有功能。最后，在2.10节中，我们对本章进行总结。

### 2.2 Excel的宏录制器

无论是Excel VBA新手还是有经验的程序员，都会问一个关于Excel VBA编程的常见问题：“我该如何在Excel VBA中编程实现这个功能？”新手VBA程序员问这个问题的原因是他们缺乏经验。而要理解为什么有经验的VBA程序员也会问这个问题，我们需要认识到Excel拥有海量的功能。实际上，任何人都不可能记住如何编程实现Excel的每一个功能。有趣的是，对于新手和有经验的程序员，这个问题的答案是相同的。答案就是Excel的宏录制器。Excel的宏录制器会记录用户执行的任何操作。录制的结果就是Excel VBA代码。生成的VBA代码很重要，因为无论是新手还是有经验的VBA程序员都可以研究生成的Excel VBA代码。

假设我们非常需要对所选单元格执行以下操作：

- 将所选单元格中的文字加粗。
- 将所选单元格中的文字设为斜体。
- 为所选单元格中的文字添加下划线。
- 将所选单元格中的文字居中。

要完成上述列表，相应的Excel VBA代码是什么？对于新手和有经验的VBA程序员来说，要做的事情就是使用Excel的宏录制器来手动录制获得所需结果所需的操作。此过程如下所示。

在进行任何操作之前，让我们在下面所示的“Sheet1”工作表中输入所示文字。

接下来，在开始使用Excel的宏录制器生成VBA代码之前，请先突出显示上述文字。要突出显示列表，首先选择单词“John”，然后按键盘上的Shift键，并在按住Shift键的同时按三次键盘上的↓键。结果如下所示。

现在让我们打开Excel的宏录制器。为此，我们将选择“开发工具”->“录制宏”。操作步骤如下所示。

选择“录制宏”菜单项将导致出现下面所示的“录制宏”对话框。

接下来，在“宏名称：”选项中输入“FormatWords”，以指示我们宏的名称。完成此操作后，按“确定”按钮。我们首先通过按键盘上的Ctrl + B组合键或按“开始”选项卡下的B按钮来将文字加粗。此操作的结果如下所示。

接下来，通过按键盘上的Ctrl + I组合键或按“开始”选项卡下的I按钮将文字设为斜体。此操作的结果如下所示。

接下来，通过按键盘上的Ctrl + U组合键或按“开始”选项卡下的U按钮为文字添加下划线。此操作的结果如下所示。

接下来，通过按“开始”选项卡下的居中按钮将文字居中。此操作的结果如下所示。

下一步是通过点击“开发工具”选项卡下的“停止录制”按钮来停止Excel的宏录制器。此操作的结果如下所示。

让我们通过按键盘上的Alt + F8组合键或点击“开发工具”选项卡上的“宏”按钮来查看Excel创建的VBA代码。

点击“宏”按钮将导致出现下面所示的“宏”对话框。

“宏”对话框显示工作簿中所有可用的宏。该对话框显示了一个宏，即我们创建的宏。现在，让我们查看我们创建的“FormatWords”宏。要查看此宏，请突出显示宏名称，然后点击“宏”对话框上的“编辑”按钮。按下“编辑”按钮将进入Microsoft Visual Basic编辑器（VBE）。下面显示了由Excel的宏录制器创建的VBA代码。

## 2.3 Excel 的 Visual Basic 编辑器

Visual Basic 编辑器（VBE）是 Excel 的编程环境。这个编程环境与 Visual Basic 的编程环境非常相似。Visual Basic 是专业程序员使用的语言。VBE 环境的左上角是项目窗口。项目窗口显示了 Excel 中所有打开的工作簿和加载项。在 VBE 环境中，工作簿和加载项被称为项目。

模块组件是我们的“FormatWords”宏所在的位置。

VBE 环境以与 Excel 不同的窗口呈现给用户。要从 VBE 窗口切换到 Excel 窗口，请按键盘上的 Alt 键和 F11 键。按 Alt + F11 键也会将用户从 Excel 窗口导航到 VBE 窗口。

需要注意的是，Excel 生成的 VBA 代码质量不高。但即使 Excel 生成的 VBA 代码质量不高，它对经验丰富的 VBA 程序员来说仍然很有价值。如上所述，我们应该认识到 Excel 是一个功能丰富的应用程序。即使是专家级的 VBA 程序员也几乎不可能记住如何用 VBA 编程实现每一个功能。上面录制的宏对于那些从未或已经忘记如何编程实现 Excel 的“加粗”、“斜体”、“下划线”或“居中”功能的经验丰富的程序员来说非常有价值。这就是 Excel 宏录制器发挥作用的地方。最终结果有助于指导经验丰富的 VBA 程序员如何用 VBA 编程实现 Excel 功能。经验丰富的 VBA 程序员编写宏“FormatWords”的方式如下所示。我们将其命名为“FormatWords2”以区别于录制的宏。

```
Sub FormatWords2()
    With Selection
        With .Font
            .Bold = True
            .Italic = True
            .Underline = xlUnderlineStyleSingle
        End With
        .HorizontalAlignment = xlCenter
    End With
End Sub
```

注意“FormatWords2”比“FormatWords”高效得多。

## 2.4 运行 Excel 宏

上一节录制了宏“FormatWords”。本节将展示如何运行该宏。在运行之前，我们需要设置工作表“Sheet2”。“Sheet2”的格式如下所示。

我们将使用“FormatWords”宏来格式化工作表“Sheet2”中的名称。为此，我们需要如上所示选择这些名称，然后选择“开发工具”→“宏”或按 Alt + F8 组合键。

选择*宏*菜单项将显示如下所示的*宏*对话框。

*宏*对话框显示了所有可用的宏。目前，*宏*对话框只显示我们创建的宏。要运行我们创建的宏，请选择该宏，然后如上所示按“运行”按钮。下图显示了按“运行”按钮后的最终结果。

## 2.5 向工作簿添加宏代码

现在让我们向上面显示的工作簿添加另一个名为“FormatWords2”的宏。我们需要做的第一件事是通过按组合键 *Alt + F11* 进入 VBE 编辑器。让我们将这个宏放在另一个模块中。点击菜单 *插入* 中的菜单项 *模块*。

在“Module2”中，输入宏“FormatWords2”。上图显示了 VBE 中的两个模块以及宏“FormatWords2”。下图也表明“Module2”是项目中的活动组件。

当 VBA 程序变得更大时，将模块命名为更有意义的名称可能是有意义的。在 VBE 窗口的左下角，有一个“Module2”的属性窗口。属性窗口（左下角）中显示的是“Module2”的名称属性。让我们将其名称更改为“Format”。下图显示了最终结果。注意项目窗口中现在显示了一个“Format”模块。

现在让我们回去看看*宏*对话框。下图显示了在 VBE 编辑器中输入宏“FormatWords2”后的*宏*对话框。

*宏*对话框现在显示了创建的两个宏。

## 2.6 宏按钮

在上面的章节中，我们使用菜单项来运行宏。在本节中，我们将使用*宏*按钮来执行特定的宏。当特定宏被频繁使用时，会使用*宏*按钮。在说明*宏*按钮之前，让我们设置工作表“Sheet3”，如下所示。

要创建宏按钮，请转到“开发工具”选项卡，然后在“插入”菜单项中点击“表单控件”按钮，如下所示。

之后，点击我们希望按钮所在的单元格，将显示“指定宏”对话框。

“指定宏”对话框显示了所有可分配给按钮的可用宏。如上所示选择宏“Format-Word2”，然后按“确定”按钮。按“确定”按钮将把宏“FormatWord2”分配给按钮。最终结果如下所示。

接下来，选择单元格 A1，将鼠标光标移动到按钮“按钮 1”上，然后单击鼠标左键。此操作将格式化单元格 A1。最终结果如下所示。

按钮的名称“按钮 1”可能不是一个好名称。要更改名称，请将鼠标指针移动到按钮上。执行此操作后，单击鼠标右键以显示按钮的快捷菜单。从快捷菜单中选择“编辑文字”。将名称更改为“Format”。最终结果如下所示。

## 2.7 子过程

在前面的章节中，我们处理了两组 Excel VBA 代码逻辑。一组称为“FormatWords”，另一组 VBA 代码称为“FormatWords2”。在这两组中，单词 sub 用于表示 VBA 代码组的开始，单词 end sub 用于表示 VBA 代码组的结束。sub 和 end sub 都称为关键字。关键字是 VBA 编程语言的一部分。从基本意义上说，程序是 VBA 代码组的累积。我们在前面的章节中看到，模块中的子过程都列在宏对话框中。模块不是子过程的唯一位置。子过程都可以放在类模块和窗体中。这些子过程不会显示在宏对话框中。

## 2.8 消息框和编程帮助

在 Excel 编程中，通常需要与用户进行通信。一个简单但非常流行的用于与用户通信的 VBA 命令是 msgbox 命令。此命令用于向用户显示消息。下图显示了 VBA 中非常流行的“Hello World”子过程。

如上一节所述，无需转到*宏*对话框即可运行上面显示的“Hello”子过程。要运行此宏，请将光标放在过程内，然后按键盘上的 F5 键。按 *F5* 键将导致以下结果。

注意上面消息框中的标题是“Microsoft Excel”。假设我们希望消息框的标题是“Hello”。下图显示了实现此目的的 VBA 代码。

下图显示了运行上述代码的结果。注意消息框的标题是“Hello”。

*msgbox* 命令可以做很多事情。但一个问题是如何记住如何编程实现所有功能。VBE 编辑器非常擅长处理这个特定问题。注意上面代码中，逗号分隔了设置 *msgbox* 命令的参数。这就引出了一个问题：VBA *msgbox* 有多少个参数？下图显示了 VBE 编辑器如何协助程序员编程 *msgbox* 命令。

## 2.8 消息框与编程帮助

我们看到，在输入第一个逗号后，VBE编辑器会显示两项内容。第一项是一个水平列表，它显示并命名了 `msgbox` 命令的所有参数。在此列表中，正在编辑的参数会以粗体显示。VBE编辑器显示的第二项是一个垂直列表，它列出了我们当前正在处理的参数的所有可能值。只有当某个参数有一组预定义值时，才会显示该列表。

如果上述两项功能不足以帮助你编写 `msgbox` 命令程序，我们可以将光标置于 `msgbox` 命令上（如下所示），然后按键盘上的 *F1* 键。

![](img/2631152e20bb00adcf47c6dc0a608814_36_0.png)

*F1* 键会启动网络浏览器并导航到 URL [https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/msgbox-function](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/msgbox-function)。

![](img/2631152e20bb00adcf47c6dc0a608814_37_0.png)

## 2.9 Excel 365 专属功能

### 2.9.1 动态数组

动态数组是一项强大的新功能，仅在 Excel 365 中可用。动态数组将数组值返回到相邻单元格。URL https://www.ablebits.com/office-addins-blog/2020/07/08/excel-dynamic-arrays-functions-formulas/ 将动态数组定义为：

可自动调整大小的数组，它们根据在单个单元格中输入的公式自动计算并将值返回到多个单元格。

我们将在一个显示标普500指数所有成分股表现的表格上演示动态数组。我们将首先演示如何获取标普500指数所有成分股的表现数据。

#### 2.9.1.1 标普500成分股的年初至今表现

我们将使用 *Power Query* 从 URL https://www.slickcharts.com/sp500/performance 检索标普500指数所有成分股的年初至今表现。

步骤1是从 *数据* 选项卡中单击 *自网站* 按钮。

![](img/2631152e20bb00adcf47c6dc0a608814_38_0.png)

步骤2是输入 URL https://www.slickcharts.com/sp500/performance，然后单击 *确定* 按钮。

![](img/2631152e20bb00adcf47c6dc0a608814_38_1.png)

步骤3是单击 表 0，然后单击 *转换数据* 按钮。

![](img/2631152e20bb00adcf47c6dc0a608814_39_0.png)

步骤4是在 表 0 上单击鼠标右键，然后单击 *重命名* 菜单项。

![](img/2631152e20bb00adcf47c6dc0a608814_39_1.png)

步骤5是将查询 表 0 重命名为 SP500YTD。

![](img/2631152e20bb00adcf47c6dc0a608814_39_2.png)

步骤6是单击 *关闭并上载*，将标普500指数年初至今回报率加载到 Microsoft Excel。

![](img/2631152e20bb00adcf47c6dc0a608814_40_0.png)

*Power Query* 的结果保存在一个 Excel 表中，该 Excel 表与查询 *SP500YTD* 同名。当单元格位于 Excel 表内时，*表设计* 菜单会出现。

![](img/2631152e20bb00adcf47c6dc0a608814_40_1.png)

#### 2.9.1.2 SORT 函数

*SORT* 函数是 Excel 365 中用于处理和排序动态数组的新函数。

以下动态数组返回 SP500YTD 表中的“公司”列。

![](img/2631152e20bb00adcf47c6dc0a608814_41_0.png)

G 列中的轮廓线指示了单元格 G2 中的公式。

动态数组将数组值返回到相邻单元格——单元格 G2 中的公式将其下方的单元格也填充了值。

G2 下方的单元格包含与 G2 相同的公式，但该公式在编辑栏中显示为灰色。

![](img/2631152e20bb00adcf47c6dc0a608814_41_1.png)

以下是使用 *SORT* 函数对“公司”名称进行排序。

![](img/2631152e20bb00adcf47c6dc0a608814_42_0.png)

#### 2.9.1.3 FILTER 函数

*FILTER* 函数是 Excel 365 中用于处理和筛选动态数组的新函数。

以下 *FILTER* 函数显示所有以字母“G”开头的标普500公司。

![](img/2631152e20bb00adcf47c6dc0a608814_42_1.png)

### 2.9.2 富数据类型

*富数据类型* 连接到 Microsoft Excel 外部的数据源。*富数据类型* 的数据可以刷新。

*富数据类型* 位于 *数据* 选项卡中。

![](img/2631152e20bb00adcf47c6dc0a608814_43_0.png)

Refinitiv ([https://www.refinitiv.com/en](https://www.refinitiv.com/en)) 是 *股票数据* 和 *货币* 类型的数据源。

Wolfram ([https://www.wolfram.com/](https://www.wolfram.com/)) 是100多种数据类型的数据源。使用 *自动* 数据类型，让 Excel 检测应使用哪种数据类型。

URL [https://www.wolfram.com/microsoft-integration/excel/#datatype-list](https://www.wolfram.com/microsoft-integration/excel/#datatype-list) 列出了 Wolfram 提供的可用数据类型。

## 2 Excel编程与 Excel 365 专属功能简介

![](img/2631152e20bb00adcf47c6dc0a608814_44_0.png)

#### 2.9.2.1 股票数据类型

##### 2.9.2.1.1 股票

以下步骤演示如何检索股票属性。

步骤1：选择代码，然后单击 *股票* 按钮。

![](img/2631152e20bb00adcf47c6dc0a608814_45_0.png)

步骤2：单击 *插入数据* 图标以添加代码属性。

![](img/2631152e20bb00adcf47c6dc0a608814_45_1.png)

步骤3：从列表中选择感兴趣的属性。

![](img/2631152e20bb00adcf47c6dc0a608814_46_0.png)

下图显示了 *股票* 数据类型的一些可用属性。

![](img/2631152e20bb00adcf47c6dc0a608814_46_1.png)

##### 2.9.2.1.2 金融工具类型

以下是股票数据类型可用的金融工具类型。

| 名称 | 金融工具类型 | 价格 | 最后交易时间 | 代码 |
|------|------------------|-------|-----------------|--------|
| APPLE INC. (XNAS:AAPL) | 股票 | $133.77 | 6/23/2021 16:54 | AAPL |
| GBP/USD | 货币对 | $1.40 | 6/23/2021 17:22 | GBPUSD |
| Vanguard 500 Index Fund;Admiral | 共同基金 | $393.19 | 6/22/2021 22:45 | VFIAX |
| Vanguard 500 Idx;ETF (ARCX:VOO) | ETF | $390.70 | 6/23/2021 17:23 | VOO |
| 棉花 | 期货 | $0.84 | 6/22/2021 22:54 | @TT0Y |
| US Treasury 5Y | 债券 | $99.37 | 6/23/2021 17:34 | US5Y |
| DOW JONES INDU AVERAGE NDX | 指数 | 33,934.15 | | DJI |
| NASDAQ Composite Index | 指数 | 14,286.23 | | COMP |
| S&P 500 INDEX | 指数 | 4,247.77 | | INX |

### 2.9.3 STOCKHISTORY 函数

股票数据类型仅返回金融工具的当前价格。使用 STOCKHISTORY 函数可以返回金融工具的一系列价格范围。历史数据以动态数组的形式返回。这由历史数据周围的蓝色边框表示。

![](img/2631152e20bb00adcf47c6dc0a608814_48_0.png)

要了解更多关于 *STOCKHISTORY* 函数的信息，请单击 *插入函数* 图标以获取 *函数参数* 对话框。

![](img/2631152e20bb00adcf47c6dc0a608814_48_1.png)

默认情况下，STOCKHISTORY 函数显示的历史数据按日期升序排列。通常需要按日期降序显示。要实现此目的，请使用 SORT 函数按日期降序显示历史数据。

![](img/2631152e20bb00adcf47c6dc0a608814_49_0.png)

## 2.10 总结

在本章中，我们讨论了 Excel 的宏录制器和 Excel 的 Visual Basic 编辑器。我们研究了如何运行 Excel 宏，并讨论了如何向工作簿添加宏代码。我们讨论了宏按钮和过程。我们还了解了消息框和编程帮助，最后我们讨论了仅在 Excel 365 中找到的功能。在本节中，我们讨论了动态数组、富数据类型和 STOCKHISTORY 函数。

## 参考文献

- https://www.ablebits.com/office-addins-blog/2020/07/08/excel-dynamic-arrays-functions-formulas/
- https://exceljet.net/dynamic-array-formulas-in-excel
- https://support.microsoft.com/en-us/office/dynamic-array-formulas-and-spilled-array-behavior-205c6b06-03ba-4151-89a1-87a7eb36e531
- https://exceljet.net/formula/filter-text-contains
- https://www.howtoexcel.org/general/data-types/
- https://theexcelclub.com/rich-data-types-in-excel/
- https://sfmagazine.com/post-entry/september-2020-excel-historical-weather-data-arrives-in-excel/
- https://www.wolfram.com/microsoft-excel/#datatype-list

## VBA 编程简介

### 3.1 介绍

在上一章中，我们提到 VBA 是 Excel 的编程语言。事实上，VBA 是所有 Microsoft Office 应用程序的编程语言。在本章中，我们将学习 VBA 以及特定的 Excel VBA 问题。

本章分为以下几个部分。3.2 节讨论 Excel 的对象模型，3.3 节讨论智能感知菜单，3.4 节讨论对象浏览器。在 3.5 节中，我们研究变量，3.6 节讨论 Option Explicit。3.7 节讨论对象变量，3.8 节讨论函数。在 3.9 节中，我们添加函数描述，3.10 节指定函数类别。3.11 节讨论使用 IF 语句的条件编程，3.12 节讨论 For 循环。3.13 节讨论 While 循环，3.14 节讨论数组。在 3.15 节中，我们讨论 Option Base 1，3.16 节讨论集合。最后，在 3.17 节中，我们对本章进行总结。

### 3.2 Excel 的对象模型

Excel VBA 程序中经常做的一件事是：将一个值赋给一个单元格或一个单元格区域。例如，假设我们想要将工作表“Sheet1”中的单元格 A5 设置为值 100。下面是新手编写 VBA 程序将单元格 A5 设置为 100 的一种常见方式。

上面的 *range* 命令用于引用工作表的特定单元格。因此，如果工作表“Sheet1”是活动工作表，工作表“Sheet1”的单元格 A5 将被填充值 100。这如下所示。

“Sheet1”被赋值为 100，而不是工作簿中其他工作表的单元格 A5。但是，如果我们在工作表“Sheet2”处于活动状态时运行上面的宏，工作表“Sheet2”的单元格 A5 将被填充值 100。为了解决这个问题，有经验的程序员会将上面的 VBA 过程重写为下面所示。

请注意，过程“Example2”中的 VBA 代码行比过程“Example1”中的更长。要理解原因，我们需要查看 Excel 的对象模型。我们可以将 Excel 的对象想象成一棵倒置的树。许多 Excel VBA 编程本质上是遍历这棵树。在 VBA 编程中，从树的一级移动到另一级用一个点表示。过程“Example2”中的 VBA 代码通过三个层级遍历了 Excel 的对象模型。

在所有 Microsoft Office 产品中，Excel 拥有最详细的对象模型。当我们谈论对象模型时，我们谈论的是专业程序员会谈论的概念。当我们谈论对象模型时，有三个词即使是新手也必须知道。这三个词是 *objects*（对象）、*properties*（属性）和 *methods*（方法）。这些词可能需要占用多个章节甚至整本书来解释。一个非常粗略但有些有效的方式来理解这些词的含义，可以联想英语语法。我们可以粗略地将 *objects* 等同于名词。我们可以粗略地将 *properties* 等同于形容词。我们可以粗略地将 *methods* 等同于副词。在 Excel 中，对象的一些例子是工作表、工作簿和图表。这些对象拥有描述它们的属性，或拥有作用于它们的方法。

在 Excel 对象模型中，对象之间存在父子关系。最顶层的对象是 Excel 对象。一个常用对象和 Excel 对象的子对象是 *workbook*（工作簿）对象。另一个常用对象和 *workbook* 对象的子对象是 *worksheet*（工作表）。另一个常用对象和 *worksheet* 对象的子对象是 *range*（区域）对象。如果我们查看 Excel 对象模型，我们将能够看到 Excel 对象、工作簿对象、工作表对象和区域对象之间的关系。

我们可以使用 VB 编辑器（VBE）中的帮助来查看 Excel 对象模型。为此，我们需要选择“帮助”→“Microsoft Visual Basic for Application 帮助”。

在 Excel 中，没有离线帮助。在线帮助位于 https://docs.microsoft.com/en-us/office/client-developer/excel/excel-home。

### 3.3 智能感知菜单

Excel VBA 程序员应当时时思考 Excel 的对象模型。由于 Excel 对象模型的重要性，VBE 提供了工具来帮助 VBA 程序员处理 Excel 的对象模型。第一个工具是 Visual Basic 编辑器的智能感知菜单。此功能将为对象显示一个列表，该列表包含在当前插入点逻辑上完成该语句所需的信息。例如，下面显示了将完成 Application 对象的列表。该列表包含 Application 对象的属性、方法和子对象。

### 3.4 对象浏览器

*Intellisense*（智能感知）在帮助 VBA 程序员处理每个对象的方法、属性和子对象方面是一个极好的辅助工具。

另一个帮助 VBA 程序员处理 Excel 对象模型的工具是 *Object Browser*（对象浏览器）。要查看 *Object Browser*，请选择“视图”→“对象浏览器”。如下所示。

*Object Browser* 的默认显示如下所示。

下图展示了如何从对象浏览器查看 Excel 对象模型。

下图展示了 Worksheet 对象的对象、属性和方法。

在上面的 *Object Browser* 中，左侧选择了对象 *worksheet*，右侧显示了 *worksheet* 对象的所有属性、方法和子对象。

需要注意的是，Excel 对象模型并不是 VBE 处理的唯一对象模型。上面已经提到了这个问题。*Object Browser* 的默认显示为“<所有库>”。这表明还有其他可用的对象模型。上面我们也在对象浏览器中看到了以下列表：

上面的列表表明了 Visual Basic 编辑器使用的对象模型。在上述所有对象模型中，除了 Excel 对象模型之外，VBA 对象模型使用最多。下图在 *object browser* 中显示了 VBA 对象模型。

Excel VBA 程序员使用 VBA 对象模型的主要原因是它提供了许多有用的功能。专业程序员会说对象模型的功能是对象模型的属性。例如，对于上面显示的 Left 函数，我们可以说 Left 函数是 VBA 对象模型的一个属性。下面展示了使用 VBA 对象模型的 Left 属性的示例。

下图展示了执行“Example4”宏的结果。

很多时候，Excel VBA 程序员会编写同时使用 Microsoft Excel 和 Microsoft Access 的宏。为此，我们需要设置 VBE，使其也能使用 Access 的对象模型。为此，我们首先需要在 VBE 中选择“工具”→“引用”。如下所示。

出现的“引用”对话框如下所示。

在上面的“引用”对话框中，已选中 Excel 对象模型。对话框底部显示了包含 Excel 对象模型的文件的位置。包含对象模型的文件称为类型库。要在编程 Excel 的同时编程 Microsoft Access，我们需要找到 Microsoft Access 的类型库。下图展示了正在选择 Microsoft Access 对象模型。

如果我们按下 *确定* 按钮并返回 *引用* 对话框，我们将看到以下内容。

![](img/2631152e20bb00adcf47c6dc0a608814_59_0.png)

请注意，*引用* 对话框现在在顶部显示了所有选中的对象库。我们现在应该能够在对象浏览器中看到 Microsoft Access 的对象模型。下图显示 Microsoft Access 的对象模型已包含在对象浏览器的列表中。

![](img/2631152e20bb00adcf47c6dc0a608814_59_1.png)

下图显示了对象浏览器中的 Microsoft Access 对象模型。

![](img/2631152e20bb00adcf47c6dc0a608814_60_0.png)

Excel 对象模型没有让电脑发出蜂鸣声的方法。幸运的是，事实证明 Access 对象确实有一个让电脑发出蜂鸣声的方法。下面是一个将使电脑发出蜂鸣声的宏。*Access* 关键字表明我们正在使用 Access 对象模型。关键字 *DoCmd* 是 *Access* 对象的子对象。关键字 *Beep* 是 *DoCmd* 对象的方法。

```vba
Option Explicit

Sub Example5()

    Access.DoCmd.Beep

End Sub
```

事实证明，在 VBA 对象模型中，也有一个 *beep* 方法。下图显示了使用 VBA 对象模型使电脑发出蜂鸣声的宏。

```vba
Option Explicit

Sub Example6()

    VBA.Interaction.Beep

End Sub
```

## 3.5 变量

在 VBA 中，编程变量用于在宏执行期间存储和操作数据。在处理数据时，通常在处理过程中只处理特定类型的数据会很有用。在 VBA 中，可以为特定变量定义特定类型。以下是 VBA 中可用类型的摘要。此列表来源于 URL https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/data-type-summary。

| 数据类型 | 存储大小 | 范围 |
|-----------|--------------|-------|
| 布尔型 | 2 字节 | 真或假 |
| 字节型 | 1 字节 | 0 到 255 |
| 集合 | 未知 | 未知 |
| 货币型（缩放整数） | 8 字节 | -922,337,203,685,477.5808 到 922,337,203,685,477.5807 |
| 日期型 | 8 字节 | 公元 100 年 1 月 1 日 到 公元 9999 年 12 月 31 日 |
| 小数型 | 14 字节 | 不带小数点时为 +/- 79,228,162,514,264,337,593,543,950,335；小数点后带 28 位时为 +/- 7.9228162514264337593543950335 |
| 字典 | 未知 | 未知 |
| 双精度型（双精度浮点数） | 8 字节 | 负值范围：-1.79769313486231E308 到 -4.94065645841247E-324；正值范围：1.79769313486231E308 到 4.94065645841247E-324 |
| 整型 | 2 字节 | -32,768 到 32,767 |
| 长整型 | 4 字节 | -2,147,483,648 到 2,147,483,647 |
| 超长整型 | 8 字节 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| 指针型长整型（32 位系统上为长整型，64 位系统上为超长整型） | 32 位系统上为 4 字节；64 位系统上为 8 字节 | 仅在 64 位平台上有效。32 位系统上为 -2,147,483,648 到 2,147,483,647；64 位系统上为 -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| 对象型 | 4 字节 | 任何对象引用 |
| 单精度型（单精度浮点数） | 4 字节 | 负值范围：-3.402823E38 到 -1.401298E-45；正值范围：1.401298E-45 到 3.402823E38 |
| 字符串型（可变长度） | 10 字节 + 字符串长度 | 0 到大约 20 亿 |
| 字符串型（固定长度） | 字符串长度 | 1 到大约 65,400 |
| 变体型（包含数字） | 16 字节 | 任何数值，范围可达双精度型 |
| 变体型（包含字符） | 22 字节 + 字符串长度（64 位系统上为 24 字节） | 范围与可变长度字符串型相同 |
| 用户定义型（使用 Type） | 元素所需的空间 | 每个元素的范围与其数据类型的范围相同 |

下图展示了如何在 VBA 中定义和使用变量。

```vba
Option Explicit

Sub Example7()

    Dim iNum As Integer
    Dim sString As String
    Dim lLength As Long

    'Inputbox 用于提示用户输入数据
    iNum = 4 + InputBox("请输入一个将要加四的整数。")
    sString = InputBox("请输入一个单词。  " & _
                        "将计算该单词的长度。")
    lLength = VBA.Strings.Len(sString)

    ThisWorkbook.Sheets("Sheet1").Range("a1") = iNum
    ThisWorkbook.Sheets("Sheet1").Range("a2") = sString
    ThisWorkbook.Sheets("Sheet1").Range("a3") = "单词 " & _
                                                sString & " 的长度为 " & lLength

End Sub
```

运行上述代码将得到以下结果。

![](img/2631152e20bb00adcf47c6dc0a608814_62_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_62_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_63_0.png)

宏 “Example7” 中发生了许多事情：

- 1. 在这个宏中，我们使用了关键字 *Dim* 来定义一个存放 *整数* 数据类型的变量，一个存放 *字符串* 数据类型的变量，以及一个存放长整数数据类型的变量。
- 2. 在这个宏中，我们使用了关键字 *inputbox* 来提示用户输入数据。
- 3. 我们使用了单引号来告诉 VBE 忽略右边的所有内容。程序员使用单引号为 VBA 代码添加注释。
- 4. 双引号用于存放字符串值。
- 5. “&” 用于连接两个字符串。
- 6. 字符 “_” 用于表示 VBA 命令行在下一行继续。
- 7. 我们计算了收到的数据，并将计算结果放入 A1–A3 单元格。

我们现在将展示为什么为变量进行数据类型定义很重要。第一个输入框请求的是整数。输入的数字将加上四。假设不小心输入了一个单词。下图展示了这样做的结果。

![](img/2631152e20bb00adcf47c6dc0a608814_63_1.png)

```vba
Sub Example7()
    Dim iNum As Integer
    Dim sString As String
    Dim lLength As Long

    'Inputbox 用于提示用户输入数据
    iNum = 4 + InputBox("请输入一个将要加四的整数。")
    sString = InputBox("请输入一个单词。  " & _
                       "将计算该单词的长度。")
    lLength = VBA.Strings.Len(sString)

    ThisWorkbook.Sheets("Sheet1").Range("a1") = iNum
    ThisWorkbook.Sheets("Sheet1").Range("a2") = sString
    ThisWorkbook.Sheets("Sheet1").Range("a3") = "单词 " & _
                                                sString & " 的长度为 " & lLength

End Sub
```

上图显示 VBE 会因为变量 “iNum” 的数据类型错误而报错。有 VBA 技术可以处理这种情况，这样用户就不必看到上述的 VBA 错误消息。

从数据类型列表中，重要的是要注意变体数据类型是一种可以是任何类型的数据类型。变量的类型是在运行时（宏运行时）确定的。宏 “Example7” 可以改写如下。

```vba
Sub Example8()
    Dim iNum As Integer
    Dim sString As String
    Dim lLength As Long

    'Inputbox 用于提示用户输入数据
    iNum = 4 + InputBox("请输入一个将要加四的整数。")
    sString = InputBox("请输入一个单词。  " & _
                       "将计算该单词的长度。")
    lLength = VBA.Strings.Len(sString)

    ThisWorkbook.Sheets("Sheet1").Range("a1") = iNum
    ThisWorkbook.Sheets("Sheet1").Range("a2") = sString
    ThisWorkbook.Sheets("Sheet1").Range("a3") = "单词 " & _
                                                sString & " 的长度为 " & lLength

End Sub
```

有经验的 VBA 程序员更倾向于宏 “Example7” 而非宏 “Example8”。

## 3.6 Option Explicit

在 VBA 编程中，实际上可以在未事先定义的情况下使用变量，但良好的编程实践规定每个变量都应该被定义。Excel VBA 有两个关键字 *Option Explicit*，用于指示必须声明每个变量。下图展示了当使用 *Option Explicit* 以及尝试运行未定义变量的宏时会发生什么。

![](img/2631152e20bb00adcf47c6dc0a608814_65_0.png)

请注意，使用 *Option Explicit* 关键字会导致以下结果：

- 1. 未定义的变量被高亮显示。
- 2. 显示一条指示变量未定义的消息。

当向项目插入一个新模块时，关键字 *Option Explicit* 默认不会插入到新模块中。这可能导致问题，尤其是在较大的宏中。VBE 有一个功能，可以将关键字 *Option Explicit* 自动包含在新模块中。要执行此操作，请选择 工具 → 选项。如下图所示。

![](img/2631152e20bb00adcf47c6dc0a608814_65_1.png)

这将导致出现以下*选项*对话框。

![](img/2631152e20bb00adcf47c6dc0a608814_66_0.png)

在*选项*对话框的*编辑器*选项卡中，选择*要求变量声明*选项，将其设置为每个新模块都包含关键字*Option Explicit*。需要注意的是，默认情况下*要求变量声明*选项并未被选中。

## 3.7 对象变量

数据类型*Object*用于定义一个变量，使其“指向”Excel对象模型中的对象。与数据类型*Variant*类似，数据类型*Object*的具体对象数据类型在运行时确定。下面的宏将把工作表“Sheet2”中的单元格A5设置为值“VBA Programming”。此宏对哪个工作表处于活动状态不敏感。

```vba
Option Explicit

Sub Example9()

    Dim ws As Object
    Dim rRange As Object

    Set ws = ThisWorkbook.Worksheets("Sheet2")
    Set rRange = ws.Range("A5")

    rRange.Value = "VBA Programming"

End Sub
```

下面的代码通过将变量“ws”定义为*Worksheet*数据类型，将变量“rRange”定义为*Range*数据类型，重写了宏“Example9”。

```vba
Sub Example10()
    Dim ws As Worksheet
    Dim rRange As Range

    Set ws = ThisWorkbook.Worksheets("Sheet2")
    Set rRange = ws.Range("A5")

    rRange.Value = "VBA Programming"
End Sub
```

有经验的VBA程序员更倾向于使用宏“Example10”而非宏“Example9”。使用特定数据对象类型而非通用*object*数据类型的一个原因是，自动列表成员功能对定义为*object*数据类型的变量不起作用。自动列表成员功能对定义为特定数据类型的变量有效。如下所示。

```vba
Sub Example11()
    Dim ws As Worksheet
    Dim rRange As Object

    Set ws = ThisWorkbook.Worksheets("Sheet2")
    Set rRange = ws.
End Sub

Sub Example10()
    Dim ws As Wor...
    Dim rRange As ...
```

## 3.8 函数

VBA中的函数与数学中的函数非常相似。例如，下面是一个将每个数字乘以0.10的函数。

$$f(x) = x * .1$$

因此，在上面的函数中，如果 $x$ 是1,000，那么 $f(x)$ 就是100。上述函数可用于一家提供10%利率的定期存款或CD的银行。因此，如果客户开设一个1,000美元的CD，银行家可以使用上述函数计算利息。该函数表明利息为100美元。下面是创建上述数学函数的VBA函数。

```vba
Option Explicit

Function TenPercentInterest(x As Double)
    TenPercentInterest = x * 0.1
End Function
```

在Excel VBA中创建的函数可以在包含该函数的工作簿中使用。为了演示这一点，请转到*公式*选项卡并点击*插入函数*。

![](img/2631152e20bb00adcf47c6dc0a608814_68_0.png)

接下来，在*插入函数*对话框中，在*类别*下拉框中选择*用户定义*，然后按*确定*按钮。按下*确定*按钮将出现以下内容。

![](img/2631152e20bb00adcf47c6dc0a608814_68_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_68_2.png)

请注意，函数*TenPercentInterest*列在*插入函数*对话框中。要使用我们创建的函数，请如上所示高亮显示我们创建的函数。

请注意，上面的对话框显示了函数的参数。上面的对话框显示，为参数x输入值1000将得到值100。在Excel自带的函数中，此对话框将描述感兴趣的函数。我们也可以为我们的*TenPercentInterest*函数这样做。

按下上面对话框中的*确定*按钮后的结果如下。

![](img/2631152e20bb00adcf47c6dc0a608814_69_0.png)

## 3.9 添加函数描述

我们现在将展示如何使我们的TenPercentInterest函数在插入函数对话框中有一个描述。我们需要做的第一件事是选择“开发工具”→“宏”，如下所示。

![](img/2631152e20bb00adcf47c6dc0a608814_69_1.png)

出现的*宏*对话框如下所示。

![](img/2631152e20bb00adcf47c6dc0a608814_70_0.png)

请注意，在上面的*宏*对话框中没有显示宏名称，并且唯一激活的按钮是*取消*按钮。原因是*宏*对话框只显示子过程。我们没有在工作簿中包含任何子过程。要为函数编写描述，我们需要在*宏*对话框的*宏名称:*选项中输入我们的函数名称，如下所示。

![](img/2631152e20bb00adcf47c6dc0a608814_70_1.png)

接下来要做的是按下*宏*对话框的*选项*按钮，以获得下面所示的*宏选项*对话框。

![](img/2631152e20bb00adcf47c6dc0a608814_70_2.png)

接下来要做的是在*宏选项*对话框的*说明*选项中输入函数的描述。输入完描述后，按*确定*按钮。

如果我们现在回到*插入函数*对话框，我们应该能看到我们为函数输入的描述。如下所示。

![](img/2631152e20bb00adcf47c6dc0a608814_70_3.png)

函数*TenPercentInterest*有一些限制。这些限制是：
- 1. 此函数仅适用于利率为10%的CD。
- 2. 参数x的描述性不强。

函数*CDInterest*解决了这些问题。

```vba
Option Explicit

'/*****************************************************
'/Purpose: Calculates the interest for a given CD
'/Parameters: Principal is the principal amount of CD
'/            Interest is the interest percent of CD
'/****************************************************
Function CDInterest(Principal As Double, Interest As Double)

    CDInterest = Principal & Interest

End Function
```

## 3.10 指定函数类别

当您在VBA中创建自定义函数时，Excel默认将该函数放在*插入函数*对话框的*用户定义*类别中。在本节中，我们将展示如何通过VBA设置，使函数*CDInterest*出现在*插入函数*对话框的“财务”类别中。下面是将*CDInterest*函数归类到“财务”类别的VBA过程。

```vba
Option Explicit

Sub Auto_Open()

    '将函数'CDInterest'放入类别'财务'
    Application.MacroOptions Macro:="CDInterest", Category:=1

End Sub
```

*Application*对象的*MacroOptions*方法将函数*CDInterest*放入*插入函数*对话框的“财务”类别中。每次打开包含函数*CDInterest*的工作簿时，都必须执行*MacroOptions*方法。

此任务由过程*Auto_Open*完成，因为当工作簿打开时，VBA将执行名为“*Auto_Open*”的过程。下面显示了*插入函数*对话框中“财务”类别中的函数*CDInterest*。

![](img/2631152e20bb00adcf47c6dc0a608814_72_0.png)

下面是一个表格，显示了*插入函数*对话框其他类别的类别编号。

| 类别编号 | 类别名称 |
| :--- | :--- |
| 0 | 全部 |
| 1 | 财务 |
| 2 | 日期和时间 |
| 3 | 数学和三角函数 |
| 4 | 统计 |
| 5 | 查找和引用 |
| 6 | 数据库 |
| 7 | 文本 |
| 8 | 逻辑 |
| 9 | 信息 |
| 14 | 用户定义 |
| 15 | 工程 |

## 3.11 使用IF语句进行条件编程

VBA的*If*语句用于进行条件编程。下面显示了过程“InterestAmount”。此过程将根据CD余额的金额分配利率，然后计算CD的利息。过程“InterestAmount”使用我们在上一节中创建的函数“CDInterest”来计算利息金额。

在VBA编程中可以使用大多数内置的工作表函数。过程“CDInterest”使用工作表函数“Isnumber”来检查输入的本金金额是否为数字。工作表函数属于Excel对象模型的*worksheetfunction*对象。

我们可以说工作簿中的模块“module1”是一个程序。它是一个程序，因为“module1”有两个过程和一个函数。VBA程序基本上是过程和函数的集合。

Option Explicit
Sub Auto_Open()
    Application.MacroOptions macro:="CDInterest", Category:=1
End Sub
'/*************************************************
'/Purpose: 计算给定定期存款的利息
'/Parameters: Principal 为定期存款的本金
'/            Interest 为定期存款的利率
'/Returns:  返回利息金额
'/*************************************************
Function CDInterest(Principal As Double, Interest As Double)
    CDInterest = Principal * Interest
End Function
Sub InterestAmount()
    Dim dblPrincipal As Double
    Dim vQuestion As Variant

    vQuestion = InputBox("What is the principal of the CD?", "CD Interest", 1000)
    On Error Resume Next
    dblPrincipal = CDbl(vQuestion)
    Err = 0
    On Error GoTo 0

    If WorksheetFunction.IsNumber(vQuestion) Then
        dblPrincipal = vQuestion
        If dblPrincipal < 10 Then
            MsgBox "The interest for the CD is 0.", vbOKOnly, "CD Interest"
        ElseIf dblPrincipal >= 10 And dblPrincipal < 1000 Then
            MsgBox "The interest for the CD is " & CDInterest(dblPrincipal, 0.05), vbOKOnly, "CD Interest"
        Else
            MsgBox "The interest for the CD is " & CDInterest(dblPrincipal, 0.075), vbOKOnly, "CD Interest"
        End If
    Else
        MsgBox "Please enter a number"
    End If
End Sub

![Excel输入框：CD利息](Excel_Screenshot.png)

## 3.12 For 循环

到目前为止，我们编写的VBA代码都是从上到下顺序执行的。当代码执行到底部时，就会停止。现在，我们将探讨循环，即VBA代码多次执行的概念。我们要介绍的第一种循环结构是For循环。当能够确定循环应该执行多少次时，可以使用For循环。为了演示For循环，我们将在上一节的CD程序基础上进行扩展。我们将添加下面的过程来询问需要计算多少张CD。

[图片：标题为“Microsoft Visual Basic for Applications”的VBA编辑器窗口截图，显示了“Sub MultiplyLoopFor()”的代码。代码包含“Option Explicit”、“vQuestion”和“i”的变量声明、“InputBox”函数以及一个“For...Next”循环结构。]

以下演示了MultiplyLoopFor过程。

![](img/2631152e20bb00adcf47c6dc0a608814_75_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_75_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_75_2.png)

![](img/2631152e20bb00adcf47c6dc0a608814_76_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_76_1.png)

## 3.13 While 循环

很多时候，我们事先并不知道需要循环多少次。在这种情况下，可以使用While循环来代替。While循环在每次循环期间进行条件测试，以确定是否应该继续循环。为了演示While循环，我们将重写上面的程序，使用While循环替代For循环。

```vba
Option Explicit
Sub MultiplyLoopWhile()

    InterestAmount
    While MsgBox("Do you want to calculate another CD?", _
        vbYesNo, "CDInterest") = vbYes
        InterestAmount
    Wend
End Sub
```

以下图示了While循环。

![](img/2631152e20bb00adcf47c6dc0a608814_77_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_77_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_78_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_78_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_79_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_79_1.png)

## 3.14 数组

大多数时候，当我们分析一个数据集时，该数据集包含的数据类型是相同的。例如，我们可能有一个会计工资数据集、一个通用汽车股票价格数据集、一个应收账款数据集或一个定期存款数据集。如果处理一个包含50个数据项的工资数据集，我们可能会定义50个变量。

我们可能会将这些变量定义为“Salary1”、“Salary2”、“Salary3”、...、“Salary50”。另一个选择是定义一个工资*数组*。*数组*是一组或一系列相同类型的数据项。我们将通过索引来引用特定的工资项。以下是定义一个包含50个元素的工资数组变量的方法：

```
Dim Salary (1 to 50) As Double
```

以下展示了如何将15,000赋值给第20个工资项：

```
Salary(20) = 15000
```

假设我们需要每两周计算一次应从30名员工工资中预扣的个人所得税。这种情况与我们之前计算定期存款利息的例子非常相似。当我们计算定期存款时，我们提示用户输入本金。这个过程非常耗时且繁琐。在商业世界中，相关信息通常已经存在于某个应用程序中。接下来的步骤就是将信息提取到文件中进行处理。在我们的工资示例中，我们将把工资数据提取为CSV文件格式。CSV文件格式基本上是用逗号分隔的文本文件。一个常用的读取CSV文件的应用程序是Microsoft Windows记事本。以下展示了我们感兴趣的要处理的“salary.csv”文件。

![](img/2631152e20bb00adcf47c6dc0a608814_80_0.png)

关于CSV文件需要注意的一点是，第一行通常是标题行。标题行是描述数据集各列的那一行。在上面的工资文件中，我们可以说标题行包含两个字段。一个是日期字段，另一个是工资字段。

```vba
'Option Explicit 表示所有变量都必须声明。
Option Explicit
'Option Base 1 表示数组的下界索引为 1
Option Base 1
'Purpose: 计算每周应预扣的税款
'          税率表将如下询问：
'              1% < 500
'              2% < 1000
'              3% < 1750
'              4% > 1749
Sub SalaryTax()
    '为了动态调整数组大小，我们需要使用变体变量
    Dim vSalary As Variant
    Dim vTax As Variant
    Dim rSalary As Excel.Range
    Dim wbSalary As Excel.Workbook
    Dim wbTax As Excel.Workbook
    Dim lCount As Long
    Dim lTax As Long
    
    '打开工资文件。假设该文件与本工作簿位于同一位置。
    Set wbSalary = Workbooks.Open(ThisWorkbook.Path & "\" & "salary.csv")
    
    '确定工资区域
    'CurrentRegion 方法将找到完全被空白单元格包围的行和列。
    Set rSalary = ActiveSheet.Cells(1).CurrentRegion
    Set rSalary = rSalary.Resize(rSalary.Rows.Count - 1, rSalary.Columns.Count)
    Set rSalary = rSalary.Offset(1, 0)
    
    '将信息导入数组
    vSalary = WorksheetFunction.Transpose(rSalary.Columns(2))
    'Ubound 函数将找到数组的上界索引
    lTax = UBound(vSalary)
    '将 vTax 的大小调整为与 vSalary 相同
    'Redim 语句将重新定义数组到特定的大小
    ReDim vTax(lTax)
    
    wbSalary.Close False
    
    '遍历工资数组以计算应预扣的税款
    For lCount = 1 To lTax
        If vSalary(lCount) < 500 Then
            vTax(lCount) = vSalary(lCount) * 1.01
        ElseIf vSalary(lCount) < 1000 Then
            vTax(lCount) = vSalary(lCount) * 1.02
        ElseIf vSalary(lCount) < 1750 Then
            vTax(lCount) = vSalary(lCount) * 1.03
        ElseIf vSalary(lCount) > 1749 Then
            vTax(lCount) = vSalary(lCount) & 1.04
        End If
    Next
    
    '创建一个结果工作簿，并让变量 wbTax 指向它
    Set wbTax = Workbooks.Add
    With wbTax.Worksheets(1)
        .Cells(1, 1) = "Salary"
        .Cells(1, 2) = "Tax"
        '将结果数组放入工作表区域
        .Cells(2, 1).Resize(lTax, 1) = WorksheetFunction.Transpose(vSalary)
        .Cells(2, 2).Resize(lTax, 1) = WorksheetFunction.Transpose(vTax)
        .Name = "Tax Withholding"
    End With
End Sub
```

下图展示了 *SalaryTax* 过程。

![](img/2631152e20bb00adcf47c6dc0a608814_82_0.png)

点击 *Calculate Tax* 按钮将生成以下工作簿。

![](img/2631152e20bb00adcf47c6dc0a608814_82_1.png)

## 3.15 Option Base 1

普通人思考列表时，通常从数字1开始。很多时候，程序员却从数字0开始一个列表。在VBA编程中，数组索引的起始值是0。要设置数组索引从1开始，我们需要使用语句 "Option Base 1"。这在上一个过程的 "SalaryTax" 过程中已经使用过。

## 3.16 集合

在VBA编程中，经常需要处理一组相似的项目。这些相似项目的组被称为集合。例如，工作簿集合、工作表集合、单元格集合、图表集合和名称集合。引用集合有两种方式。第一种是通过索引。第二种是通过名称。例如，假设我们有以下包含三个工作表的工作簿。

![](img/2631152e20bb00adcf47c6dc0a608814_83_0.png)

```
Option Explicit

Sub PeterIndex()
    MsgBox ThisWorkbook.Worksheets(2).name
End Sub
```

下图演示了 "PeterIndex" 过程。

![](img/2631152e20bb00adcf47c6dc0a608814_84_0.png)

下面是一个通过名称引用第二个工作表的过程。

![](img/2631152e20bb00adcf47c6dc0a608814_84_1.png)

需要注意的是，从集合中移除一个项目对VBA代码的影响。下图显示了移除名为 "John" 的工作表后的工作簿。

![](img/2631152e20bb00adcf47c6dc0a608814_84_2.png)

下图是执行 "PeterIndex" 过程的结果。

![](img/2631152e20bb00adcf47c6dc0a608814_85_0.png)

下图是执行 "PeterName" 过程的结果。

![](img/2631152e20bb00adcf47c6dc0a608814_85_1.png)

以上演示表明，当集合有增删操作时，通过名称引用集合中的项目更为可取。

## 3.17 总结

在本章中，我们讨论了Excel的对象模型、Intellisense菜单和对象浏览器。我们还研究了变量并讨论了Option Explicit。我们讨论了对象变量和函数。我们讨论了添加函数描述，然后讨论了指定函数类别。我们讨论了使用IF语句、For循环和While循环进行条件编程。我们还讨论了数组。我们讨论了Option Base 1和集合。

# 参考资料

- https://www.excelcampus.com/vba/intellisense-keyboard-shortcuts/
- https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/data-type-summary

## 4.1 引言

在本章中，我们将讨论在Excel和Excel VBA书籍中通常未被讨论或指出的、实用的Excel和Excel VBA技巧。本章分为以下几个部分。在第4.2节中，我们使用CurrentRegion属性查找表格的范围；在第4.3节中，我们讨论Range对象的offset属性。在第4.4节中，我们讨论Range对象的resize属性；在第4.5节中，我们讨论Range对象的UsedRange属性。在第4.6节中，我们查看Excel中的一个特殊对话框。在第4.7节中，我们将列数据导入数组；在第4.8节中，我们将行数据导入数组。在第4.9节中，我们将数据从数组传输到范围。在第4.10节中，我们讨论工作簿名称；在第4.11节中，我们查看动态范围名称。第4.12节探讨全局与局部工作簿名称。在第4.13节中，我们列出目录中的所有文件。最后，在第4.14节中，我们总结本章。

![](img/2631152e20bb00adcf47c6dc0a608814_86_0.png)

### 4.2 查找表格的范围：CurrentRegion属性

很多时候，我们感兴趣的是查找表格的范围或地址。一种方法是使用Range对象的CurrentRegion属性。一个常见的需要这样做的情况是当我们导入数据文件时。通常，Excel将数据放在第一个工作表的左上角。

```
'
***************************
***************************
' Purpose: To find the data range of an imported file
'
***************************
***************************
Sub FindCurrentRegion()
    Dim rCD As Range
    Dim wbCD As Workbook
    On Error Resume Next
    'Open CD file. It is assumed in same location as this workbook
    Set wbCD = Workbooks.Open(ThisWorkbook.Path & "" & "CD.csv")
    If wbCD Is Nothing Then
        MsgBox "Could not find the file CD.csv in the path " & ThisWorkbook.Path, vbCritical
        End
    End If
    'Figure out salary range
    'CurrentRegion Method will find row and columns that are completely
    'surrounded by blank cells
    Set rCD = ActiveSheet.Cells(1).CurrentRegion
    rCD.Select
    MsgBox "The address of the data is " & rCD.Address
    wbCD.Close False
End Sub
```

上述过程将打开 "CD.csv" 文件，然后使用Range对象的 *CurrentRegion* 属性选择数据范围，并显示数据范围的地址。下图演示了 *FindCurrentRegion* 过程。

![](img/2631152e20bb00adcf47c6dc0a608814_87_0.png)

请注意，当前区域包含标题行或第1行。很多时候，当导入数据时，我们希望排除标题行。为了解决这个问题，我们将在下一节中查看Range对象的 *offset* 属性。

### 4.3 Range对象的Offset属性

*offset* 属性是大多数书籍中通常一笔带过的属性和方法之一。*offset* 属性有两个参数。第一个参数是行偏移量。第二个参数是列偏移量。下面是一个说明 *offset* 属性的过程。

```
'/
'**********************************************
'Purpose: To find the data range of an imported file
'/
'**********************************************
Sub CurrentRegionOffset()
    Dim rCD As Range
    Dim wbCD As Workbook
    On Error Resume Next
    'Open CD file. It is assumed in same location as this workbook
    Set wbCD = Workbooks.Open(ThisWorkbook.Path & "" & "CD.csv")
    If wbCD Is Nothing Then
        MsgBox "Could not find the file CD.csv in the path " & ThisWorkbook.Path, vbCritical
        End
    End If
    'Figure out salary range
    'CurrentRegion Method will find row and columns that are completely
    'surrounded by blank cells
    Set rCD = ActiveSheet.Cells(1).CurrentRegion
    'Offset the current region by one row.
    'The offset property has row offset argument and column offset argument
    Set rCD = rCD.Offset(rowoffset:=1, columnoffset:=0)
    rCD.Select
    MsgBox "The address of the data is " & rCD.Address
    wbCD.Close False
End Sub
```

![](img/2631152e20bb00adcf47c6dc0a608814_88_0.png)

请注意，当我们使用 *offset* 属性时，我们将整个当前区域向下移动了一行。如上所示，将当前区域偏移一行会导致包含空白的第16行。为了解决这个问题，我们将使用Range对象的 *resize* 属性。*resize* 属性将在下一节中讨论。

### 4.4 Range对象的Resize属性

与 *offset* 属性类似，*resize* 属性也是大多数书籍中通常一笔带过的属性和方法之一。

*resize* 属性有两个参数。第一个参数是将行调整为特定大小。第二个参数是将列调整为特定大小。下面是一个说明 *resize* 属性的过程。

```
'/Purpose: To find the data range of an imported file
'
Sub CurrentRegionOffsetResize()
    Dim rCD As Range
    Dim wbCD As Workbook
    On Error Resume Next
    'Open CD file. It is assumed in same location as this workbook
    Set wbCD = Workbooks.Open(ThisWorkbook.Path & "" & "CD.csv")
    If wbCD Is Nothing Then
        MsgBox "Could not find the file CD.csv in the path " & ThisWorkbook.Path, vbCritical
        End
    End If
    'Figure out salary range
    'CurrentRegion Method will find row and columns that are completely surrounded by blank cells
    Set rCD = ActiveSheet.Cells(1).CurrentRegion
    'Offset the current region by one row.
    'The offset property has row offset argument and column offset argument
    Set rCD = rCD.Offset(rowoffset:=1, columnoffset:=0)
    'resize the range by the amount previous rows -1
    'resize the columns to same number columns as previously
    Set rCD = rCD.Resize(rowsize:=rCD.Rows.Count - 1, columnsize:=rCD.Columns.Count)
    rCD.Select
    MsgBox "The address of the data is " & rCD.Address
    wbCD.Close False
End Sub
```

![](img/2631152e20bb00adcf47c6dc0a608814_89_0.png)请注意，表格的当前区域现在只包含数据行。它不包含表头和空白行。

## 4.5 Range 对象的 UsedRange 属性

另一个需要了解的有用属性是 Range 对象的 UsedRange 属性。VBA 帮助文件将 UsedRange 定义为特定工作表的已使用区域。下图展示了 UsedRange 与 CurrentRegion 之间的区别。为了演示这两个概念，让我们先选择单元格 E11，如下所示。

![](img/2631152e20bb00adcf47c6dc0a608814_90_0.png)

下图展示了按下 "Select UsedRange"（选择 UsedRange）按钮后发生的情况。

![](img/2631152e20bb00adcf47c6dc0a608814_91_0.png)

下图展示了按下 *Select CurrentRegion*（选择 CurrentRegion）按钮后发生的情况。

![](img/2631152e20bb00adcf47c6dc0a608814_92_0.png)

要理解 *usedrange* 和 *currentRegion* 之间的区别，必须知道帮助文件如何定义 *currentregion*。VBA 帮助文件将 *currentregion* 定义为“由任意组合的空白行和空白列界定的区域”。

## 4.6 Excel 的“定位条件”对话框

以下是查找已使用区域和当前区域的步骤。

正如我们目前所看到的，在 Excel 工作表中导航非常重要。一个帮助在 Excel 工作表中导航的工具是 *定位条件* 对话框。要进入 *定位条件* 对话框，我们首先需要选择 "开始" ➔ "查找与选择" ➔ "转到"，如下图所示，或在键盘上按 *F5* 键。

```vba
Sub FindUsedRange()
    ActiveCell.Parent.UsedRange.Select
End Sub

Sub FindCurrentRegion()
    ActiveCell.CurrentRegion.Select
End Sub
```

![](img/2631152e20bb00adcf47c6dc0a608814_93_0.png)

这样操作将显示如下所示的 *定位* 对话框。

接下来，按下上图所示的 *定位条件* 按钮，以获得下图所示的 *定位条件* 对话框。

![](img/2631152e20bb00adcf47c6dc0a608814_93_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_93_2.png)

下图说明了 *定位条件* 对话框。假设我们想查找下图所示选区内的空白单元格。

![](img/2631152e20bb00adcf47c6dc0a608814_94_0.png)

要查找空白单元格，我们需要转到 *定位条件* 对话框，然后选择 *空值* 选项，如下图所示。

![](img/2631152e20bb00adcf47c6dc0a608814_94_1.png)

以下是在 *定位条件* 对话框上按下 *确定* 按钮后的结果。

![](img/2631152e20bb00adcf47c6dc0a608814_95_0.png)

## 4.7 将列数据导入数组

很多时候，我们有兴趣将数据导入数组。这样做的主要原因是速度。当数据集很大时，在数组中操作数据与在工作表中操作数据存在显著差异。将数据导入数组的一种方法是遍历每个单元格，并将每个数据元素单独放入数组中。另一种将数据导入数组的方法如下图所示。

![](img/2631152e20bb00adcf47c6dc0a608814_95_1.png)

```vba
Sub IntoArrayColumnNoTranspose()
    Dim vNum As Variant
    vNum = Worksheets("Column").Range("a1").CurrentRegion
End Sub
```

请注意，在上述过程中，只需一行 VBA 代码即可将数据从工作表导入数组。需要指出的是，要使上述技术有效工作，数组变量“vNum”必须定义为 Variant 类型。

为了说明上述技术有效，我们将需要使用 Excel 提供的专业编程工具。这些工具位于 Visual Basic 编辑器中。Visual Basic 编辑器如下图所示。

![](img/2631152e20bb00adcf47c6dc0a608814_96_0.png)

为了说明本节讨论的技术，我们需要逐行运行过程 “IntoArrayColumnNoTranspose” 中的 VBA 代码，并查看每行之后变量的值。为此，我们首先需要将光标放在过程的第一行，如上图所示。然后我们需要在键盘上按下 F8 键。这样操作将产生以下结果：

![](img/2631152e20bb00adcf47c6dc0a608814_97_0.png)

首先需要注意的是，过程的第一行在代码窗口中以黄色高亮显示。黄色高亮行如上图所示。另一件需要注意的事情是“本地窗口”。它显示所有变量的值。此时，它表明变量“vNum”具有空值，即没有值。我们现在需要做的下一件事是在键盘上按下 F8 键以移动到下一行 VBA。下图展示了按下 F8 键后发生的情况。

![](img/2631152e20bb00adcf47c6dc0a608814_98_0.png)

注意此时变量“vNum”仍然没有值。让我们再按一次 F8 键。

![](img/2631152e20bb00adcf47c6dc0a608814_98_1.png)

注意此时变量“vNum”不再显示为空值。变量旁边还有一个符号。此符号表示数组有值。我们需要单击该符号以查看数组的值。以下显示了单击该符号的结果：

![](img/2631152e20bb00adcf47c6dc0a608814_99_0.png)

注意此时变量“vNum”不再显示为空值。变量旁边还有一个符号。此符号表示数组有值。我们需要单击 vNum 旁边的加号以查看数组的值。以下显示了单击加号后的结果：

![](img/2631152e20bb00adcf47c6dc0a608814_99_1.png)

本地窗口现在显示数组“vNum”中有七个元素。现在让我们单击数组的每个元素。最终结果如下图所示。

![](img/2631152e20bb00adcf47c6dc0a608814_100_0.png)

本地窗口显示数组的第一个元素是 3。其余元素的值与工作表中的值一致。请注意，在本地窗口中，第三个元素的引用是“vNum(3,1)”。此引用表明 VBA 已自动将变量“vNum”设置为二维数组。因此，要引用第三个元素，我们需要指定“vNum(3,1)”而不是“vNum(3)”。此引用可以通过 Visual Basic 编辑器的立即窗口来说明。下图显示了立即窗口中数组元素“vNum(3,1)”的值。

![](img/2631152e20bb00adcf47c6dc0a608814_101_0.png)

下图展示了我们尝试将第三个元素引用为“vNum(3)”时发生的情况。当我们尝试将第三个元素引用为“vNum(3)”时，Visual Basic 编辑器会报错。

![](img/2631152e20bb00adcf47c6dc0a608814_101_1.png)

很多时候，我们希望变量是一维数组。为此，我们将使用 WorksheetFunction 对象的 Transpose 方法来创建一维数组。下图所示的过程 “IntoArrayColumnTranspose” 实现了这一点。

```vba
Sub IntoArrayColumnTranspose()
    Dim vNum As Variant
    vNum = WorksheetFunction.Transpose(Worksheets("Column").Range("a1").CurrentRegion)
End Sub
```

我们可以不逐行单步执行代码，而是告诉 VBE 运行 VBA 代码并在特定点停止。要指定停止的位置，请将光标放在如下图所示的“End Sub” VBA 行上。然后，按下下图所示的 *切换断点* 按钮或在键盘上按 *F9* 键。

![](img/2631152e20bb00adcf47c6dc0a608814_102_0.png)

下图展示了按下 *F9* 键后发生的情况。

![](img/2631152e20bb00adcf47c6dc0a608814_102_1.png)

按下 *F5* 键将运行 VBA 代码直到断点。下图展示了按下 *F5* 键后 VBE 的状态。

![](img/2631152e20bb00adcf47c6dc0a608814_103_0.png)

现在让我们在本地窗口中展开变量“vNum”。下图展示了展开“vNum”变量后本地窗口的状态。

![](img/2631152e20bb00adcf47c6dc0a608814_103_1.png)

上述本地窗口显示变量“vNum”是一维的。下图显示了立即窗口将变量“vNum”作为一维变量引用其第三个元素。

当完成上述过程的分析后，请选择 **调试 → 清除所有断点**，如下图所示。这将清除所有断点。

若不清除断点，将在你重新打开工作簿并再次运行宏时，导致宏在此处停止。

## 4.8 将行数据导入数组

在上一节中，我们使用了 `Transpose` 属性（函数）来转置列数据。对于行数据，我们需要使用两次 `Transpose` 属性。让我们将下面显示的行数据导入一个数组。

```
Sub IntoArrayRow()
    Dim vNum As Variant
    vNum = WorksheetFunction.Transpose(WorksheetFunction._
        Transpose(Worksheets("Row")._
            Range("a1").CurrentRegion.Value))
End Sub
```

下面演示了上述过程。

### 4.9 将数据从数组传递到区域

在本节中，我们将说明如何将数组传递到区域。我们将首先说明如何将数组传递到行区域，然后说明如何将数组传递到列区域。以下过程将数组传递到行区域：

```
Sub TransferToRow()
    Dim v As Variant
    v = Array(1, 2, 3, 4)
    With ActiveSheet.Range("a1")
        .Resize(UBound(v) - LBound(v) + 1).Value = Application.Transpose(v)
    End With
End Sub
```

```
.CurrentRegion.ClearContents
.Resize(1, 4) = (v)
End With
End Sub
```

以下过程将数组传递到列区域：

```
Sub TransferToColumn()
Dim v As Variant
v = Array(1, 2, 3, 4)
With ActiveSheet.Range("a1")
.CurrentRegion.ClearContents
.Resize(4, 1) = WorksheetFunction.Transpose(v)
End With
End Sub
```

## 4.10 工作簿名称

我们可以利用工作簿名称做很多事情。第一件要做的事是给工作表区域分配名称。通常，我们通过先选择区域，然后在 *名称框* 中输入一个名称来设置区域名称。如下图所示：

请注意，如上所示，Excel 会自动对所选区域求和。

可以利用工作簿名称做的一件事是区域导航。举例说明，让我们如下图所示选择单元格 E5，然后按 *F5* 键。

请注意，*定位* 对话框显示了所有工作簿名称。接下来我们应该做的是高亮选择 *Salary* 区域，然后如上图所示按 *确定* 按钮。按下 *确定* 按钮后，Excel 会选择 *Salary* 区域，如下图所示。

## 4.11 动态区域名称

在本节中，我们将说明如何创建动态区域名称。动态区域名称使用工作表函数 `counta` 和工作表函数 `offset`。函数 `counta` 计算非空单元格的数量。此概念如下图所示。

现在我们来看工作表函数 *offset*。工作表函数 *offset* 需要五个参数。第一个参数是锚定位置。第二个参数表示行偏移量。第三个参数表示列偏移量。

*offset* 函数要求至少使用前三个参数。下面显示的 *offset* 函数表示从单元格 C3 开始，然后向下偏移三行，向右偏移两列。这将使我们到达单元格 E6。下面的 *offset* 函数返回值 6，与单元格 E6 的值一致。

下图显示了使用所有五个参数的 *offset* 函数。

第四个参数表示调整多少行，在本例中是 2。第五个参数表示调整多少列，在本例中是 2。*offset* 函数返回 D5 到 E6 区域中的四个值。

上述工作表在单元格 C9 中显示了带有 *offset* 函数的 *sum* 工作表函数。上图显示的值为 22，这是从单元格 D4 到 E5 区域的和。
接下来，我们将说明如何在上述工作簿中对 E 列进行动态求和。我们通过将 *counta* 函数插入 *offset* 函数的第四个参数来实现。由于我们要求和的是 E 列，我们将 *offset* 的第三个参数更改为 2，表示向右偏移两列。如下图所示。

单元格 C9 显示的值为 30，与从单元格 E3 到 E7 区域的和一致。
我们将函数 *counta* 放在 *offset* 函数的第四个参数中。这导致单元格 C9 中的 Excel 公式成为动态的。我们可以通过在单元格 E8 中输入值 6 来演示这个动态概念。在单元格 E8 中输入值 6 将导致 B9 的值为 36。如下图所示。

## 4.12 全局与局部工作簿名称

对于工作簿名称，“全局”名称和“局部”名称之间存在区别。不了解这些区别会导致很多问题和混淆。在本节中，我们将查看关于“全局”名称和“局部”名称的多种场景。默认情况下，所有工作簿名称都被创建为“全局”名称。下图演示了名称为“全局”名称的结果。我们要做的第一件事是通过 *名称框* 将工作表“Sheet1”中的单元格 A1 定义为“Salary”。如下图所示。

现在假设我们还想将工作表“Sheet2”中的单元格 A5 也定义为“Salary”。我们将发现的是，当我们尝试通过 *名称框* 将工作表“Sheet2”中的单元格 A5 定义为“Salary”时，Excel 会跳转到工作表“Sheet1”中的单元格 A5，这是我们第一次定义的“Salary”。此概念说明了只能有一个唯一的“全局”工作簿名称的概念。

也可以通过选择 **公式 → 定义名称 → 定义名称** 来定义名称，如下图所示。

## 4.12 全局与局部工作簿名称

如果我们首先选择工作表“Sheet2”中的单元格 A5，然后选择 **公式 → 定义名称 → 定义名称**，我们将得到以下 *新建名称* 对话框。

*新建名称* 对话框在 *引用位置：* 文本框中显示活动单元格的地址。现在让我们在 *名称：* 文本框中输入“Salary”，然后按 *确定* 按钮。如下图所示。

按下确定按钮后，会显示以下错误消息：

现在让我们说明如何使工作表“Sheet1”中的单元格 A5 和工作表“Sheet2”中的单元格 A5 都被定义为“Salary”。为此，让我们按 Ctrl + F3 进入名称管理器。

在名称管理器中，选择“salary”，然后单击删除按钮以删除“salary”名称。

接下来，单击新建按钮以创建一个新的“Salary”名称。

在新建名称对话框中，在名称文本框中输入“Salary”，并将范围更改为“Sheet1”。

下图显示了在新建名称对话框中单击确定按钮后的名称管理器。

请注意，名称 *Salary* 被高亮显示，并且在同一行中，工作表名称“Sheet1”被标出。这表明为工作表“Sheet1”定义了一个局部的“Salary”区域名称。

接下来，按 *新建* 按钮为“Sheet2”创建名称 *Salary*。

## 4.13 目录中的所有文件列表

在 *名称* 文本框中输入“Salary”，并将范围更改为“Sheet2”。

![](img/2631152e20bb00adcf47c6dc0a608814_119_0.png)

| 名称 | 值 | 引用位置 | 范围 | 注释 |
| :--- | :--- | :--- | :--- | :--- |
| Salary | | =Sheet1!$A$5 | Sheet1 | |
| Salary | | =Sheet1!$A$5 | Sheet2 | |

*名称管理器* 现在显示两个 *Salary* 名称。我们之所以能有两个薪资名称，是因为每个薪资名称的范围不同。

一种非常有用的库类型是 *Microsoft Scripting Runtime* 类型库。此库允许你访问 *FileSystemObject* 数据类型。我们将使用此数据类型来列出目录中的所有文件。下面是一个列出目录中所有文件的 VBA 宏。*FileSystemObject* 对象是完成此任务的关键。*FileSystemObject* 需要 *Microsoft Scripting Runtime* 类型库。在 *引用* 对话框中，此类型库默认未被选中。

![](img/2631152e20bb00adcf47c6dc0a608814_120_0.png)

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
    With ws
        .Cells.EntireColumn.AutoFit
    End With
End Sub
```

下文演示了上述过程：

![](img/2631152e20bb00adcf47c6dc0a608814_121_0.png)

下图列出了目录“c:\SeleniumBasic”中的所有文件：

![](img/2631152e20bb00adcf47c6dc0a608814_122_0.png)

## 4.14 总结

在本章中，我们使用 `CurrentRegion` 属性找到了表格的区域，讨论了 `Range` 对象的 `Offset` 属性，还讨论了 `Range` 对象的 `Resize` 属性以及 `UsedRange` 属性。我们查看了 Excel 中一个特殊的对话框。我们将列数据导入数组，将行数据导入数组，然后将数据从数组传输到区域。我们讨论了工作簿名称，然后了解了动态区域名称。我们还比较了全局工作簿名称和局部工作簿名称。最后，我们列出了目录中的所有文件。

## 参考文献

- https://www.ablebits.com/office-addins-blog/2017/07/11/excel-name-named-range-define-use/
- https://www.automateexcel.com/vba/current-region/
- https://vbaf1.com/tutorial/arrays/read-values-from-range-to-an-array/

# 二项式期权定价模型决策树方法

## 5.1 引言

Microsoft Excel 是商业用户可用的最强大且最有价值的工具之一。纽约市的金融行业已经认识到了这一价值。我们可以通过访问互联网上的众多求职网站看到这一点。两个能体现精通 Microsoft Excel 的人价值的网站是 www.dice.com 和 www.indeed.com。在这两个网站上，以“New York City”和“VBA”（Microsoft Excel 的编程语言）进行搜索，你会看到许多要求 VBA 技能的工作岗位。

学术界也开始认识到 Microsoft Excel 的价值。现在有许多书籍使用 Microsoft Excel 进行统计分析和金融建模。这可以通过访问 www.amazon.com 并搜索“Data Analysis Microsoft Excel”和“Financial Modeling Microsoft Excel”的书籍来证明。

二项式期权定价模型是最著名的期权定价模型之一。只有布莱克-斯科尔斯模型比它更著名。学习二项式期权定价模型的一个问题是它计算强度大，导致期权定价公式非常复杂。

二项式期权定价模型的复杂性使其学习成为一个挑战。大多数书籍通过描述公式来教授二项式期权模型。这不是很有效，因为它通常要求学习者在头脑中同时跟踪许多细节，多次达到信息过载的程度。心理学中有一个著名的原则，即一个人一次能记住的事物的平均数量是七个。

作为教学辅助工具，许多书籍都包含决策树。由于模型的计算强度大，大多数书籍只展示不超过三个时期的决策树。这里的一个问题是，当期数较多时，二项式期权模型才是最佳的。

本章将做两件事。首先，它将展示 Microsoft Excel 的强大功能。它将通过演示使用 Microsoft Excel 为二项式定价模型创建大型决策树是可能的来证明这一点。一个十期的决策树将需要 2047 次看涨期权计算和 2047 次看跌期权计算。本文还将展示股票价格和债券价格的决策树，每个都需要 2047 次计算。因此，一套完整的十期决策树将需要 2,047 * 4 = 8,188 次计算。

本文将做的第二件事是以一种数学程度较低的方式介绍二项式期权模型。它将努力使读者无需同时跟踪许多事情。它将通过使用决策树来为看涨期权和看跌期权定价来实现这一点。

在本章中，我们展示了如何将二项式分布与一些基本的金融概念结合起来，生成用于确定股票期权价格的模型。

本章分为以下几个部分：在第 5.2 节，我们讨论看涨期权和看跌期权；在第 5.3 节，我们讨论单期期权定价；在第 5.4 节，我们讨论单期看跌期权定价。在第 5.5 节，我们研究两期期权定价；在第 5.6 节，我们研究四期期权定价。在第 5.7 节，我们使用 Microsoft Excel 创建二项式期权看涨树。第 5.8 节讨论美式期权，第 5.9 节探讨替代树方法。最后，在第 5.10 节，我们从 Yahoo Finance 获取期权价格。

## 5.2 看涨期权与看跌期权

看涨期权赋予所有者在指定价格购买标的证券的权利，而非义务。所有者可以购买标的资产的价格称为执行价格。当执行价格低于标的股票的当前价格时，看涨期权就变得有价值。

© 作者，经 Springer Nature Switzerland AG 独家许可 2023
J. Lee 等，《Excel VBA、Python 和 R 要义》,
https://doi.org/10.1007/978-3-031-14283-3_5

115

例如，当IBM股票价格为110美元时，一份行权价格为100美元的IBM股票看涨期权价值为10美元。其价值为10美元的原因是，该看涨期权的持有者可以以100美元的价格买入IBM股票，然后以当时110美元的市场价格卖出，从而获利10美元。同样，当IBM股票价格为90美元时，一份行权价格为100美元的IBM股票看涨期权价值为0美元。

当行权价格高于标的股票的当前价格时，看跌期权就具有价值。

例如，当IBM股票价格为90美元时，一份行权价格为100美元的IBM股票看跌期权价值为10美元。其价值为10美元的原因是，该看跌期权的持有者可以以当时90美元的市场价格买入IBM股票，然后以100美元的行权价格卖出IBM股票，从而获利10美元。同样，当IBM股票价格为110美元时，一份行权价格为100美元的IBM股票看跌期权价值为0美元。

## **看涨期权的价值**

![](img/2631152e20bb00adcf47c6dc0a608814_125_0.png)

## **看跌期权的价值**

![](img/2631152e20bb00adcf47c6dc0a608814_125_1.png)

下图展示了上述IBM股票在不同价格下的看涨期权和看跌期权的价值：

## 5.3 期权定价——单期模型

这些期权的价值应该是多少？让我们来看一个只关注期权在单一期间价值的情况。在接下来的一个期间，股票价格可能上涨也可能下跌。让我们考察一个已知的情况：一只价格为100美元的股票在下一期间要么上涨10%，要么下跌10%，并且在一期之后的行权价格为100美元。下图展示了股票价格、看涨期权价格和看跌期权价格的决策树。

![](img/2631152e20bb00adcf47c6dc0a608814_126_0.png)

我们首先考虑看涨期权的定价问题。使用单期决策树，我们可以说明股票上涨时的价格和下跌时的价格。既然我们知道了股票的可能最终价值，就可以推导出看涨期权的可能最终价值。如果股票价格上涨至110美元，看涨期权的价格将为10美元（$110–$100）。如果股票价格下跌至90美元，看涨期权的价值将为0美元，因为此时股价低于100美元的行权价格。我们刚刚讨论了看涨期权在第一期结束时的可能价值。但是，我们真正感兴趣的是，在已知看涨期权的两种可能结果价值的情况下，它当前的价值是多少。

为了帮助确定单期看涨期权的价值，需要了解的是，通过购买股票和债券的组合，有可能复制看涨期权价值的两种结果状态。以下是复制股票价格上涨至110美元这种情况的公式。我们将假设债券的利率为7%。

```
110S + 1.07B = 10,
90S + 1.07B = 0.
```

我们可以使用简单的代数方法求解S和B。我们需要做的第一件事是重新整理第二个方程如下：

```
1.07B = –90S.
```

利用上述方程，我们可以将第一个方程重写为：

```
110S + (–90S) = 10,
20S = 10,
S = .5
```

我们可以通过将S = 0.5代入第一个方程来求解B，如下所示：

```
110(.5) + 1.07B = 10,
55 + 1.07B = 10,
1.07B = –45,
B = –42.05607.
```

因此，通过上述简单的代数运算，我们应该在第0期以7%的利率购买0.5股IBM股票并借入42.05607美元，以复制看涨期权的收益。这意味着一份看涨期权的价值应为0.5*100–42.05607 = 7.94393美元。

如果情况并非如此，就会存在套利利润。例如，如果看涨期权以8美元的价格出售，就会产生0.056607美元的利润。这将导致看涨期权的出售增加。看涨期权供应的增加将推动看涨期权价格下跌。如果看涨期权以7美元的价格出售，就会节省0.94393美元。这种节省将导致对看涨期权的需求增加。这种需求的增加将导致看涨期权价格上涨。均衡点将是7.94393美元。

使用上述概念和程序，Benninga（2000）推导出了单期看涨期权模型：

```
$C = q_u Max[S(1+u) - X, 0] + q_d Max[S(1+d) - X, 0]$ (5.1)
```

其中

```
$q_u = \frac{i - d}{(1+i)(u-d)},$
$q_d = \frac{u - i}{(1+i)(u-d)},$
```

- $u =$ 上涨因子,
- $d =$ 下跌因子,
- $i =$ 利率.

如果我们令 $i = r, p = (r-d)/(u-d), 1-p = (u-r)/(u-d), R = 1/(1+r), C_u = Max[S(1+u)-X, 0]$ 以及 $C_d = Max[S(1+d)-X, 0]$, 那么我们有：

```
$C = [pC_u + (1-p)C_d]/R,$ (5.2)
```

其中

- $C_u =$ 上涨后的看涨期权价格,
- $C_d =$ 下跌后的看涨期权价格.

等式（5.2）表示单期看涨期权的价值。下面计算上述单期看涨期权的价值，其中执行价格 $X$ 为100美元，无风险利率为7%。我们将假设任何给定期间的股票价格将上涨或下跌10%。

```
$X = \$100,$
$S = \$100,$
$u = 1.10,$
$d = .9,$
$R = 1+r = 1+.07,$
$p = (1.07 - .90)/(1.10 - .90),$
$C = [.85(10) + .15(0)]/1.07 = \$7.94.$
```

因此，根据上述计算，该看涨期权的价值为7.94美元。

根据上述计算，看涨期权定价决策树应如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_127_0.png)

## 5.4 看跌期权定价——单期模型

与看涨期权一样，可以通过购买股票和债券的组合来复制看跌期权价值的两种结果状态。以下是复制股票价格下跌至90美元这种情况的公式：

```
$110S + 1.07B = 0,$
$90S + 1.07B = 10.$
```

我们将使用简单的代数方法求解 $S$ 和 $B$。我们将做的第一件事是重新整理第二个方程如下：

```
$1.07B = 10 - 90S.$
```

接下来要做的就是将上述方程代入第一个看跌期权方程。这样做将得到如下结果：

```
$110S + 10 - 90S = 0.$
```

下面求解 $S$：

```
$20S = -10,$
$S = -0.5.$
```

现在让我们将 $S$ 的值代入第一个方程来求解 $B$。如下所示：

```
$110(-0.5) + 1.07B = 0,$
$1.07B = 55,$
$B = 51.04.$
```

根据上述简单的代数运算，我们得到 $S = -0.5$ 且 $B = 51.04$。这告诉我们，在第0期，我们应该以7%的利率借出51.04美元，并卖出0.5股股票，以复制看跌期权在第一期的收益。并且，该看跌期权的价值应为 $100*(-0.5) + 51.40 = -50 + 51.40 = 1.40$ 美元。

使用我们在讨论看涨期权时所用的相同套利论证，1.40美元必须是该看跌期权的均衡价格。

与看涨期权一样，Benninga（2000）推导出了单期看跌期权模型：

```
$P = q_u Max[X - S(1+u), 0] + q_d Max[X - S(1+d), 0],$ (5.3)
```

其中

```
$q_u = \frac{i - d}{(1+i)(u-d)},$
$q_d = \frac{u - i}{(1 + i)(u - d)}$
```

- $u =$ 上涨因子,
- $d =$ 下跌因子,
- $i =$ 利率.

如果我们令 $i = r$, $p = (r-d)/(u-d)$, $1-p = (u-r)/(u-d)$, $R = 1/(1 + r)$, $P_u = \text{Max}[X-S(1 + u), 0]$ 以及 $P_d = \text{Max}[X-S(1 + d), 0]$, 那么我们有：

$$P = [pP_u + (1 - p)P_d]/R, \quad (5.4)$$

其中
- $P_u =$ 上涨后的看跌期权价格,
- $P_d =$ 下跌后的看跌期权价格.

下面计算上述单期看涨期权的价值，其中执行价格 $X$ 为100美元，无风险利率为7%。

$$P = [.85(0) + .15(10)]/1.07 = \$1.40$$

根据上述计算，看跌期权定价决策树将如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_128_0.png)

## 5.5 期权定价——两期模型

我们现在将考察两期期权的定价。下图展示了基于上一节所述参数的股票价格决策树。

![](img/2631152e20bb00adcf47c6dc0a608814_128_1.png)

此决策树是基于股票价格将上涨10%或下跌10%的假设创建的。

我们如何为期两期的看涨和看跌期权定价？

根据我们的假设，我们股票的最高可能价值为121美元。我们首先将第0期的股票价格乘以110%，得到第1期的结果价值110美元。然后，我们再次将第1期的股票价格乘以110%，得到结果价值121美元。在第二期，当股票价格为121美元时，看涨期权的价值是股票价格减去行权价格，即$121–100，等于21美元。在第二期，当股票价格为121美元时，看跌期权的价值是行权价格减去股票价格，即$100–$121，等于-21美元。负值对投资者没有价值，因此看跌期权的价值将为0美元。

根据我们的假设，我们股票的最低可能价值为81美元。我们首先将第0期的股票价格乘以90%（使股票价值下跌10%），得到第1期的结果价值90美元，然后将第1期的股票价格乘以90%，得到结果价值81美元。在第二期，当股票价格为81美元时，看涨期权的价值是股票价格减去行权价格，即$81–$100，等于-19美元。负值对投资者没有价值，因此看涨期权的价值将为0美元。在第二期，当股票价格为81美元时，看跌期权的价值是行权价格减去股票价格，即$100–$ 81，等于19美元。我们可以用同样的方式推导出股票在第二期其他可能价值下的看涨和看跌期权价值。

下图展示了第二期可能的看涨和看跌期权价值。

![](img/2631152e20bb00adcf47c6dc0a608814_128_2.png)

我们无法像计算第二期价值那样计算第一期看涨和看跌期权的价值，因为这并非股票的最终价值。在第一期，有两个可能的看涨期权价值。一个是股票价格上涨时的价值，另一个是股票价格下跌时的价值。上图所示的看涨期权决策树显示了第一期看涨期权的两个可能价值。如果我们只关注股票从第0期上涨至第1期时的看涨期权价值，我们会注意到这类似于单期看涨期权的决策树。如下所示。

![](img/2631152e20bb00adcf47c6dc0a608814_128_3.png)

使用与单期看涨期权定价相同的方法，当股票价格从第0期上涨时，看涨期权的价格将为16.68美元。所得的决策树如下所示。

同样的方法，我们可以计算当股票价格下跌时看涨期权的价值。当股票价格从第0期开始下跌时，看涨期权的价格为0。由此产生的决策树如下所示。

同样的方法，我们可以计算第0期看涨期权的价值。由此产生的决策树如下所示。

我们可以用与计算看涨期权价值相同的方式计算看跌期权的价值。看跌期权的决策树如下所示。

## 5.6 期权定价——四期

我们现在将研究三期期权的定价。下图展示了基于上一节所述参数的股票价格决策树。

从上述股票价格决策树中，我们可以计算出第3期看涨期权和看跌期权的价值。看涨期权和看跌期权的价值如下所示。

最上方的看涨期权价值为33.10美元，因为股票价格为133.1美元，行权价为100美元。换句话说，133.1美元 - 100美元 = 33.10美元。
要计算第0期看涨期权和看跌期权的价格，我们需要从第3期反向折现到第0期，如下所示。下面每个带圈的计算本质上都是上一节所示的单期计算。

## 5.7 使用 Microsoft Excel 创建二项式看涨期权树

在上一节中，我们通过从最后一期反向折现到第一期来计算看涨期权和看跌期权的价值。这种计算看涨期权和看跌期权价格的方法适用于任意 n 期。计算两期看涨期权的价值需要七组计算。随着 n 增加，计算次数急剧增加。表1列出了特定期数所需的计算次数。

| 期数 | 计算次数 |
|---|---|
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

超过两期后，计算和创建看涨期权与看跌期权的决策树变得非常繁琐。在上一节中，我们看到计算过程非常重复和机械。为了解决这个问题，本文将使用Microsoft Excel进行计算并创建看涨期权和看跌期权的决策树。我们还将使用Microsoft Excel计算并绘制标的股票和债券的相关决策树。
为了解决二项式期权定价模型这种重复和机械的计算，我们将使用一个名为 *binomialoptionpricingmodel.xlsm* 的Microsoft Excel文件。
我们将使用这个Excel文件来生成前文讨论的IBM股票的四个决策树。这四个决策树如下所示：

- (1) 股票价格，
- (2) 看涨期权价格，
- (3) 看跌期权价格，以及
- (4) 债券价格。

本节将演示如何使用 *binomialoptionpricingmodel.xlsm* Excel文件创建这四个决策树。
下图显示了打开 *binomialoptionpricingmodel.xlsm* 文件后的Excel界面。

按下上图所示的“二项式期权”按钮，将得到下图所示的对话框。

上图所示的对话框显示了*二项式期权定价模型*的参数。这些参数是可更改的。对话框中显示的是默认值。
按下 *欧式期权* 按钮会生成四个二项式期权决策树。

### 股票价格

决策树
价格 = 100, 行权价 = 100, U = 1.175, D = 0.85, N = 4
计算次数: 31

### 欧式看涨期权定价

决策树
价格 = 100, 行权价 = 100, U = 1.175, D = 0.85, N = 4
计算次数: 31

### 欧式看跌期权定价

决策树
价格 = 100, 行权价 = 100, U = 1.175, D = 0.85, N = 4
计算次数: 31

### 债券定价

决策树
价格 = 100, 行权价 = 100, U = 1.175, D = 0.85, N = 4
计算次数: 31

本节开头的表格表明，创建一个包含四期的决策树需要31次计算。本节展示了四个决策树。因此，Excel文件执行了31 * 4 = 121次计算来创建这四个决策树。

Benninga (2000, p260) 将n期二项式期权定价模型中的看涨期权价格定义为

$$C = \sum_{i=0}^{n} \binom{n}{i} q_u^i q_d^{n-i} \max[S(1+u)^i(1+d)^{n-i} - X, 0]$$

而n期二项式期权定价模型中的看跌期权价格定义为

$$P = \sum_{i=0}^{n} \binom{n}{i} q_u^i q_d^{n-i} \max[X - S(1+u)^i(1+d)^{n-i}, 0].$$

(5.6)

Lee等人 (2000, p237) 将n期二项式期权定价模型中的看涨期权定价定义为

$$C = \frac{1}{R^n} \sum_{k=0}^{n} \frac{n!}{k!(n-k)!} p^k(1-p)^{n-k} \max[0, (1+u)^k(1+d)^{n-k}S - X].$$

(5.7)

因此，n期二项式期权定价模型中的看跌期权定价定义应为

$$P = \frac{1}{R^n} \sum_{k=0}^{n} \frac{n!}{k!(n-k)!} p^k(1-p)^{n-k} \max[0, X - (1+u)^k(1+d)^{n-k}S].$$

(5.8)

## 5.8 美式期权

美式期权是指持有者可以在到期日之前的任何时间行权的期权。因此，美式期权的持有者面临着何时行权的困境。二叉树估值方法可以扩展到包含在中间日期行权的可能性，而不仅仅是到期日行权。这一特性需要纳入美式期权的定价中。

美式期权定价的第一步与欧式期权相同。对于美式看跌期权，第二步取该节点N处的股票行权价与股票价格之差，以及该节点N处欧式看跌期权的价值，两者中的最大值。欧式看跌期权的价值如公式5.4所示。

下图展示了美式看跌期权的二叉树。此美式看跌期权与欧式看跌期权具有相同的参数。

### 美式看跌期权定价

决策树

价格 = 100, 行权价 = 100, U = 1.175, D = 0.85, N = 4

计算次数: 31

在相同的输入参数下，我们可以看到欧式看跌期权和美式看跌期权的价值是不同的。欧式看跌期权的价值为2.391341，而美式看跌期权的价值为5.418627。

美式看跌期权二叉树中的红圈是其中一个原因。在该节点，美式看跌期权的价值为15.10625，而同一节点处欧式看跌期权的价值为8.564195。在该节点，看跌期权的价值是该节点股票行权价与股票价格之差，以及该节点处欧式看跌期权的价值，两者中的最大值。在该节点，股票价格为84.09375，股票行权价为100。

用数学公式表示，该节点处美式看跌期权的价格为

$$\text{Max}(X - S_t, 8.564195) = \text{Max}(100 - 84.09375, 8.56195) = 15.10625.$$

## 5.9 替代树方法

在本节中，我们将介绍三种二叉树方法和一种三叉树方法来为期权价值定价。三种二叉树方法包括Cox, Ross, and Rubinstein (1979), Jarrow and Rudd (1983), 以及Leisen and Reimer (1996)。这些方法将生成不同类型的标的资产树，以表示资产运动的不同趋势。Kamrad and Ritchken (1991) 将二叉树方法扩展到多项式近似模型。三叉树方法是其中一种多项式模型。

### 5.9.1 Cox, Ross, and Rubinstein

Cox, Ross, and Rubinstein (1979)（以下简称CRR）提出了一种替代的参数选择方案，同样创建了风险中性估值环境。价格乘数 u 和 d 仅取决于波动率 σ 和 δt，而与漂移无关，如下所示：

$$u = e^{\sigma\sqrt{\delta t}}$$

$$d = \frac{1}{u}$$

为了补偿 u 和 d 中缺失的漂移分量，CRR树中价格上涨的概率通常大于0.5，以确保每一步价格的期望值按 exp[(r-q)δt] 的因子增长。p 的计算公式为

$$p = \frac{e^{(r-q)\delta t} - d}{u - d}$$

下图是基于CRR二项式树模型的资产价格树。

我们可以看到 CRR 树关于其初始资产价格（本例中为 50）对称。接下来，我们需要在工作表中创建期权树。例如，基于该资产价格计算看涨期权价值。令 $f_{i,j}$ 表示节点 $(i,j)$ 处的期权价值，其中 $j$ 指第 $j$ 期（$j = 0,1,2,...,N$），$i$ 表示第 $j$ 期的第 $i$ 个节点（在二叉树模型中，节点编号随上升的格子递增，因此 $i = 0,...,j$）。基于这些假设，节点 $(i,j)$ 处的标的资产价格为 $S u^i d^{j-i}$。在到期时，我们有

$$f_{i,N} = \max[S u^i d^{N-i} - X, 0] \quad i = 0,1,...,N$$

随着时间倒推（减小 $j$），我们得到

$$f_{i,j} = e^{-r \delta t} [p f_{i+1,j+1} + (1-p) f_{i,j+1}]$$

![CRR 二叉树](img/2631152e20bb00adcf47c6dc0a608814_135_0.png)

我们可以看到，零时刻的看涨期权价值等于单元格 C12 中的 3.244077。我们也可以编写一个 VBA 函数来为期权定价。下面是该函数：

```vba
'  Returns CRR Binomial Option Value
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

使用此函数并在函数中输入参数，我们可以得到不同步数下的看涨期权价值。结果显示如下。

![CRR 二叉看涨期权结果](img/2631152e20bb00adcf47c6dc0a608814_136_0.png)

单元格 B12 中的函数是

`= CRRBinCall(B3, B4, B5, B6, B8, B7, B10)`

我们可以看到 B12 中的结果与 C12 相等。

用代数式表示，三叉树的参数为

$$u = e^{\lambda \sigma \sqrt{\delta t}}$$

$$d = \frac{1}{u}$$

### 5.9.2 三叉树

由于二叉树方法计算成本较高，Kamrad 和 Ritchken (1991) 提出了多项式模型。新的多项式模型将现有模型作为特例包含在内。更一般的模型被证明在计算上更有效率。

概率 p 的计算公式如下：

$$p_u = \frac{1}{2\lambda^2} + \frac{(r - \sigma^2/2)\sqrt{\delta t}}{2\lambda\sigma}$$

$$p_m = 1 - \frac{1}{\lambda^2}$$

$$p_d = 1 - p_u - p_m$$

![三叉树参数](img/2631152e20bb00adcf47c6dc0a608814_136_1.png)

如果参数 $\lambda$ 等于 1，那么三叉树模型就简化为二叉树模型。下面是基于三叉树模型的标的资产价格模式。

![三叉树标的资产价格树](img/2631152e20bb00adcf47c6dc0a608814_137_0.png)

我们可以看到这个三叉树模型也是一个对称树。每期的中间价格与初始资产价格 50 相同。通过类似的规则，我们可以使用这棵树为期权定价。首先，我们可以基于三叉树标的资产价格树绘制期权树。结果显示如下。

![三叉树看涨期权树](img/2631152e20bb00adcf47c6dc0a608814_137_1.png)

零时刻的看涨期权价值在单元格 C12 中是 3.269028。此外，我们也可以编写一个函数，基于三叉树模型为期权定价。该函数如下所示。

```vba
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

可以使用类似的数据代入此函数，得到相同的今日看涨期权价格。

![三叉树看涨期权结果](img/2631152e20bb00adcf47c6dc0a608814_138_0.png)

单元格 B12 中的函数等于

`= TriCall(B3, B4, B5, B6, B8, B7, B10, B9)`

### 5.9.3 比较期权定价效率

在本节中，我们想比较这两种方法的效率。在下表中，我们展示了不同的步数 1,2,…,50。同时，我们展示了 Black-Scholes、CRR 二叉树和三叉树方法的结果。下图是结果。

| 步数 | Black-Scholes | CRR 二叉树 | 三叉树 |
|------|---------------|------------|--------|
| 1    | ...           | ...        | ...    |
| 2    | ...           | ...        | ...    |
| ...  | ...           | ...        | ...    |
| 50   | ...           | ...        | ...    |

![比较表格](img/2631152e20bb00adcf47c6dc0a608814_139_0.png)

为了更深入地查看结果，我们将其绘制在图中。下图所示。

![收敛性比较图](img/2631152e20bb00adcf47c6dc0a608814_139_1.png)

在我们增加步数后，可以看到三叉树方法比 CRR 二叉树方法更快地收敛到 Black-Scholes 的值。

## 5.10 从 Yahoo Finance 获取期权价格

- 以下是获取可口可乐期权价格的网址： [http://finance.yahoo.com/q/op?s=KO+Options](http://finance.yahoo.com/q/op?s=KO+Options)
- 以下是获取家得宝期权价格的网址： [http://finance.yahoo.com/q/op?s=HD+Options](http://finance.yahoo.com/q/op?s=HD+Options)
- 以下是获取微软期权价格的网址： [http://finance.yahoo.com/q/op?s=MSFT+Options](http://finance.yahoo.com/q/op?s=MSFT+Options)。

## 5.11 总结

在本文中，我们展示了为什么 Microsoft Excel 是一个功能非常强大的应用程序，以及为什么纽约市的金融业如此看重精通 Microsoft Excel 的人才。Microsoft Excel 使业务用户能够快速创建功能强大的应用程序，而无需依赖信息技术（IT）部门。在 Microsoft Excel 出现之前，业务用户不得不严重依赖 IT 部门。依赖 IT 部门存在两个问题。第一个问题是 IT 部门使用的工具导致开发时间较长。第二个问题是 IT 部门不如业务用户那样熟悉业务流程。

同时，本文借助 Microsoft Excel 和决策树，以较少的数学方式展示了二叉树期权模型。本文通过让读者研究由 Microsoft Excel 创建的相关决策树，使其能更专注于理解概念。本文还表明，使用 Microsoft Excel 可以让读者摆脱二叉树期权模型的计算负担。

本文还发布了创建二叉树期权决策树的 Microsoft Excel VBA 代码。这使得感兴趣的人可以研究用于创建决策树的许多高级 Microsoft Excel VBA 编程概念。Microsoft Excel VBA 使用的一个主要计算机科学编程概念是递归编程。递归编程是一个过程多次调用自身的思想。在过程内部，有语句来决定何时不再调用自身。

## 附录 5.1：EXCEL 代码——二叉树期权定价模型

```vba
'/
'***************************************************
'*********************************
'/Essentials of Microsoft Excel 2013 VBA, SAS
'/                   and MINITAB 17
'/  for Statistical and Financial Analysis
'/
'/
'***************************************************
'*********************************
Option Explicit
Dim mwbTreeWorkbook As Workbook
Dim mwsTreeWorksheet As Worksheet
Dim mwsCallTree As Worksheet
Dim mwsPutTree As Worksheet
Dim mwsBondTree As Worksheet
Dim mdblpFactor As Double
Dim mBinomialCalc As Long
Dim mOptionType As String
'/
'***************************************************
'*/Purpose:  Keep track the numbers of binomial calc
'*/******************************************************
Property Let OptionType(t As String)
    mOptionType = t
End Property

Property Get OptionType() As String
    OptionType = mOptionType
End Property

Property Let BinomialCalc(l As Long)
    mBinomialCalc = l
End Property

Property Get BinomialCalc() As Long
    BinomialCalc = mBinomialCalc
End Property

Property Set TreeWorkbook(wb As Workbook)
    Set mwbTreeWorkbook = wb
End Property

Property Get TreeWorkbook() As Workbook
    Set TreeWorkbook = mwbTreeWorkbook
End Property

Property Set TreeWorksheet(ws As Worksheet)
    Set mwsTreeWorksheet = ws
End Property

Property Get TreeWorksheet() As Worksheet
    Set TreeWorksheet = mwsTreeWorksheet
End Property

Property Set CallTree(ws As Worksheet)
    Set mwsCallTree = ws
End Property

Property Get CallTree() As Worksheet
    Set CallTree = mwsCallTree
End Property

Property Set PutTree(ws As Worksheet)
    Set mwsPutTree = ws
End Property

Property Get PutTree() As Worksheet
    Set PutTree = mwsPutTree
End Property

Property Set BondTree(ws As Worksheet)
    Set mwsBondTree = ws
End Property

Property Get BondTree() As Worksheet
    Set BondTree = mwsBondTree
End Property

Property Let PFactor(r As Double)
    Dim dRate As Double
    dRate = ((1 + r) - Me.txtBinomialD) / (Me.txtBinomialU - Me.txtBinomialD)
    Let mdblpFactor = dRate
End Property

Property Get PFactor() As Double
    Let PFactor = mdblpFactor
End Property

Private Sub cmdCalculate_Click()
    Me.Hide
    BinomialOption
    Unload Me
End Sub

Private Sub cmdCalculateAmerican_Click()
    Me.Hide
    Me.OptionType = "American"
    BinomialOption
    Unload Me
End Sub
```## 附录 5.1：EXCEL 代码——二叉树期权定价模型

```vb
Private Sub cmdCalculateEuropean_Click()
    Me.Hide
    Me.OptionType = "European"
    BinomialOption
    Unload Me
End Sub

Private Sub cmdCancel_Click()
    Unload Me
End Sub

Private Sub UserForm_Initialize()
    With Me
        .txtBinomialS = 100
        .txtBinomialX = 100
        .txtBinomialD = 0.85
        .txtBinomialU = 1.175
        .txtBinomialN = 4
        .txtBinomialr = 0.07
    End With
    Me.Hide
End Sub

Sub BinomialOption()
    Dim wbTree As Workbook
    Dim wsTree As Worksheet
    Dim rColumn As Range
    Dim ws As Worksheet
    Set Me.TreeWorkbook = Workbooks.Add
    Set Me.BondTree = Me.TreeWorkbook.Worksheets.Add
    Set Me.PutTree = Me.TreeWorkbook.Worksheets.Add
    Set Me.CallTree = Me.TreeWorkbook.Worksheets.Add
    Set Me.TreeWorksheet = Me.TreeWorkbook.Worksheets.Add
    Set rColumn = Me.TreeWorksheet.Range("a1")
    With Me
        .BinomialCalc = 0
        .PFactor = Me.txtBinomialr
        .CallTree.Name = "美式看涨期权价格"
        .PutTree.Name = "美式看跌期权价格"
        .TreeWorksheet.Name = "股票价格"
        .BondTree.Name = "债券"
    End With
    DecitionTree rCell:=rColumn, nPeriod:=Me.txtBinomialN + 1, _
                 dblPrice:=Me.txtBinomialS, sngU:=Me.txtBinomialU, _
                 sngD:=Me.txtBinomialD
    DecitionTreeFormat
    TreeTitle wsTree:=Me.TreeWorksheet, sTitle:="股票价格"
    TreeTitle wsTree:=Me.CallTree, sTitle:=Me.OptionType & " 看涨期权定价"
    TreeTitle wsTree:=Me.PutTree, sTitle:=Me.OptionType & " 看跌期权定价"
    TreeTitle wsTree:=Me.BondTree, sTitle:="债券定价"
    Application.DisplayAlerts = False
    For Each ws In Me.TreeWorkbook.Worksheets
        If Left(ws.Name, 5) = "Sheet" Then
            ws.Delete
        Else
            ws.Activate
            ActiveWindow.DisplayGridlines = False
        End If
    Next
    Application.DisplayAlerts = True
    Me.TreeWorksheet.Activate
End Sub

Sub TreeTitle(wsTree As Worksheet, sTitle As String)
    wsTree.Range("A1:a5").EntireRow.Insert(xlShiftDown)
    With wsTree
        With .Cells(1)
            .Value = sTitle
            .Font.Size = 20
            .Font.Italic = True
        End With
        With .Cells(2, 1)
            .Value = "决策树"
            .Font.Size = 16
            .Font.Italic = True
        End With
        With .Cells(3, 1)
            .Value = "价格 = " & Me.txtBinomialS & _
                     ", 行权价 = " & Me.txtBinomialX & _
                     ", U = " & Me.txtBinomialU & _
                     ", D = " & Me.txtBinomialD & _
                     ", N = " & Me.txtBinomialN
            .Font.Size = 14
        End With
        With .Cells(4, 1)
            .Value = "计算次数：" & Me.BinomialCalc
            .Font.Size = 14
        End With
    End With
End Sub

Sub BondDecisionTree(rPrice As Range, arCell As Variant, iCount As Long)
    Dim rBond As Range
    Dim rPup As Range
    Dim rPDown As Range
    Set rBond = Me.BondTree.Cells(rPrice.Row, rPrice.Column)
    Set rPup = Me.BondTree.Cells(arCell(iCount - 1).Row, arCell(iCount - 1).Column)
    Set rPDown = Me.BondTree.Cells(arCell(iCount).Row, arCell(iCount).Column)

    If rPup.Column = Me.TreeWorksheet.UsedRange.Columns.Count Then
        rPup.Value = (1 + Me.txtBinomialr) ^ (rPup.Column - 1)
        rPDown.Value = rPup.Value
    End If

    rBond.Value = (1 + Me.txtBinomialr) ^ (rBond.Column - 1)

    rPDown.Borders(xlBottom).LineStyle = xlContinuous

    With rPup
        .Borders(xlBottom).LineStyle = xlContinuous
        .Offset(1, 0).Resize((rPDown.Row - rPup.Row), 1). _
            Borders(xlEdgeLeft).LineStyle = xlContinuous
    End With
End Sub

Sub PutDecisionTree(rPrice As Range, arCell As Variant, iCount As Long)
    Dim rCall As Range
    Dim rPup As Range
    Dim rPDown As Range

    Set rCall = Me.PutTree.Cells(rPrice.Row, rPrice.Column)
    Set rPup = Me.PutTree.Cells(arCell(iCount - 1).Row, arCell(iCount - 1).Column)
    Set rPDown = Me.PutTree.Cells(arCell(iCount).Row, arCell(iCount).Column)

    If rPup.Column = Me.TreeWorksheet.UsedRange.Columns.Count Then
        rPup.Value = WorksheetFunction.Max(Me.txtBinomialX - arCell(iCount - 1), 0)
        rPDown.Value = WorksheetFunction.Max(Me.txtBinomialX - arCell(iCount), 0)
    End If

    If Me.OptionType = "American" Then
        '美式期权
        '第 N 期的行权价减去看跌期权价格
        rCall.Value = WorksheetFunction.Max(Me.txtBinomialX - arCell(iCount - 1) / Me.txtBinomialU, _
                    (Me.PFactor * rPup + (1 - Me.PFactor) * rPDown) / (1 + Me.txtBinomialr))
    Else
        '欧式期权
        rCall.Value = (Me.PFactor * rPup + (1 - Me.PFactor) * rPDown) / (1 + Me.txtBinomialr)
    End If

    rPDown.Borders(xlBottom).LineStyle = xlContinuous

    With rPup
        .Borders(xlBottom).LineStyle = xlContinuous
        .Offset(1, 0).Resize((rPDown.Row - rPup.Row), 1). _
            Borders(xlEdgeLeft).LineStyle = xlContinuous
    End With
End Sub

Sub CallDecisionTree(rPrice As Range, arCell As Variant, iCount As Long)
    Dim rCall As Range
    Dim rCup As Range
    Dim rCDown As Range

    Set rCall = Me.CallTree.Cells(rPrice.Row, rPrice.Column)
    Set rCup = Me.CallTree.Cells(arCell(iCount - 1).Row, arCell(iCount - 1).Column)
    Set rCDown = Me.CallTree.Cells(arCell(iCount).Row, arCell(iCount).Column)

    If rCup.Column = Me.TreeWorksheet.UsedRange.Columns.Count Then
        rCup.Value = WorksheetFunction.Max(arCell(iCount - 1) - Me.txtBinomialX, 0)
        rCDown.Value = WorksheetFunction.Max(arCell(iCount) - Me.txtBinomialX, 0)
    End If

    If Me.OptionType = "American" Then
        '第 N 期的看涨期权价格减去行权价
        rCall.Value = WorksheetFunction.Max(arCell(iCount - 1) / Me.txtBinomialU - Me.txtBinomialX, _
                    (Me.PFactor * rCup + (1 - Me.PFactor) * rCDown) / (1 + Me.txtBinomialr))
    Else
        '欧式
        rCall.Value = (Me.PFactor * rCup + (1 - Me.PFactor) * rCDown) / (1 + Me.txtBinomialr)
    End If

    rCDown.Borders(xlBottom).LineStyle = xlContinuous

    With rCup
        .Borders(xlBottom).LineStyle = xlContinuous
        .Offset(1, 0).Resize((rCDown.Row - rCup.Row), 1). _
            Borders(xlEdgeLeft).LineStyle = xlContinuous
    End With
End Sub

Sub DecitionTreeFormat()
    Dim rTree As Range
    Dim nColumns As Integer
    Dim rLast As Range
    Dim rCell As Range
    Dim lCount As Long
    Dim lCellSize As Long
    Dim vntColumn As Variant
    Dim iCount As Long
    Dim lTimes As Long
    Dim arCell() As Range
    Dim sFormatColumn As String
    Dim rPrice As Range
    Application.StatusBar = "正在格式化树... "
    Set rTree = Me.TreeWorksheet.UsedRange
    nColumns = rTree.Columns.Count
    Set rLast = rTree.Columns(nColumns).EntireColumn.SpecialCells(xlCellTypeConstants, 23)
    lCellSize = rLast.Cells.Count
    For lCount = nColumns To 2 Step -1
        sFormatColumn = rLast.Parent.Columns(lCount).EntireColumn.Address
        Application.StatusBar = "正在格式化列 " & sFormatColumn
        ReDim vntColumn(1 To (rLast.Cells.Count / 2), 1)
        Application.StatusBar = "正在为列 " & _
            rLast.Parent.Columns(lCount).EntireColumn.Address & " 赋值到数组"
        vntColumn = rLast.Offset(0, -1).EntireColumn.Cells(1).Resize(rLast.Cells.Count / 2, 1)
        rLast.Offset(0, -1).EntireColumn.ClearContents
        ReDim arCell(1 To rLast.Cells.Count)
        lTimes = 1
        Application.StatusBar = "正在将单元格赋值到数组。单元格总数：" & lCellSize
        For Each rCell In rLast.Cells
            Application.StatusBar = "数组赋值到列 " & sFormatColumn & " 单元格 " & rCell.Row
            Set arCell(lTimes) = rCell
            lTimes = lTimes + 1
        Next
        lTimes = 1
        Application.StatusBar = "正在格式化列 " & sFormatColumn & " 的叶子节点"
        For iCount = 2 To lCellSize Step 2
            Application.StatusBar = "正在格式化单元格 " & arCell(iCount).Row & " 的叶子节点"
            If rLast.Cells.Count <> 2 Then
                Set rPrice = arCell(iCount).Offset(-1 * ((arCell(iCount).Row - arCell(iCount - 1).Row) / 2), -1)
                rPrice.Value = vntColumn(lTimes, 1)
            Else
                Set rPrice = arCell(iCount).Offset(-1 * ((arCell(iCount).Row - arCell(iCount - 1).Row) / 2), -1)
                rPrice.Value = vntColumn
            End If
            arCell(iCount).Borders(xlBottom).LineStyle = xlContinuous
            With arCell(iCount - 1)
                .Borders(xlBottom).LineStyle = xlContinuous
                .Offset(1, 0).Resize((arCell(iCount).Row - arCell(iCount - 1).Row), 1).Borders(xlEdgeLeft).LineStyle = xlContinuous
            End With
            lTimes = 1 + lTimes
            CallDecisionTree rPrice:=rPrice, arCell:=arCell, iCount:=iCount
            PutDecisionTree rPrice:=rPrice, arCell:=arCell, iCount:=iCount
            BondDecisionTree rPrice:=rPrice, arCell:=arCell, iCount:=iCount
        Next
        Set rLast = rTree.Columns(lCount - 1).EntireColumn.SpecialCells(xlCellTypeConstants, 23)
        lCellSize = rLast.Cells.Count
    Next ' 外部循环结束
    rLast.Borders(xlBottom).LineStyle = xlContinuous
    Application.StatusBar = False
End Sub

'/
'***************************************************
'***************************************************
'/目的：计算二叉树决策树中每个状态的价格值
'/
'***************************************************
'***************************************************

Sub DecitionTree(rCell As Range, nPeriod As Integer, _
                 dblPrice As Double, sngU As Single, sngD As Single)
    Dim lItemInColumn As Long
```## 使用Microsoft Excel估算备择期权定价模型的方法

## 6.1 引言

本章将展示如何使用Microsoft Excel估算以下三种情况的看涨期权和看跌期权：(a) 个股的布莱克-斯科尔斯模型，(b) 股票指数的布莱克-斯科尔斯模型，以及 (c) 货币的布莱克-斯科尔斯模型。此外，我们还将介绍如何使用Excel程序估算美式期权。第6.2节介绍个股的期权定价模型，第6.3节介绍股票指数的期权定价模型，第6.4节介绍货币的期权定价模型，第6.5节介绍计算美式看涨期权的二元正态分布方法，第6.6节介绍计算美式看涨期权的布莱克近似法，第6.7节介绍当已知股息收益率时如何评估美式看涨期权，第6.9节对本章进行总结。附录6.1定义了二元正态概率密度函数，附录6.2提供了在已知股息支付情况下计算美式看涨期权的Excel程序。

其中

$$d_1 = \frac{\ln\left(\frac{S}{X}\right) + \left(r + \frac{1}{2}\sigma^2\right)T}{\sigma\sqrt{T}}$$
$$d_2 = \frac{\ln\left(\frac{S}{X}\right) + \left(r - \frac{1}{2}\sigma^2\right)T}{\sigma\sqrt{T}} = d_1 - \sigma\sqrt{T}$$

- $C =$ 看涨期权的价格。
- $S =$ 股票的当前价格。
- $X =$ 期权的执行价格。
- $e =$ 2.71828...
- $r =$ 短期利率（国库券利率）= $R_f$。
- $T =$ 期权到期时间，以年为单位
- $N(d_i) =$ 累积标准正态分布的值 (i = 1,2)
- $\sigma^2 =$ 股票收益率的方差。

看跌期权的公式可以定义为

$$P = Xe^{-r(T)}N(-d_2) - SN(-d_1),$$

其中

- $P =$ 看跌期权的价格。

## 6.2 个股的期权定价模型

其他符号已在式 (6.1) 中定义。假设 S = 42，X = 40，r = 0.1，$\sigma$ = 0.2，T = 0.5。以下展示了如何在 Microsoft Excel 中设置以解决该问题：

个股的看涨期权公式可以定义为

$$C = SN(d_1) - Xe^{-r(T)}N(d_2),$$

| A列 | B列 |
|----------|----------|
| 布莱克-斯科尔斯定价公式计算 | |
| S（当前股票价格）= | 42 |
| X（期权执行价格）= | 40 |
| r（无风险利率）= | 0.1 |
| σ（股票波动率）= | 0.2 |
| T-t（期权到期日 - 当前时间）= | 0.5 |
| d1= | =(LN(B3/B4)+(B5+B6^2/2)*(B7))/(B6*SQRT(B7)) |
| d2= | =(LN(B3/B4)+(B5-B6^2/2)*(B7))/(B6*SQRT(B7)) |
| c（买入一股的欧式看涨期权价值）= | =B3*NORMSDIST(B8)-B4*EXP(-B5*B7)*NORMSDIST(B9) |
| p（卖出一股的欧式看跌期权价值）= | =B4*EXP(-B5*B7)*NORMSDIST(-B9)-B3*NORMSDIST(-B8) |

图 6.1 欧式看涨期权和看跌期权的输入参数及Excel函数

以下是在 Microsoft Excel 中的计算结果：(图 6.2)

从 Excel 输出中，我们发现看涨期权和看跌期权的价格分别为 4.76 美元和 0.81 美元。

## 6.3 股票指数的期权定价模型

- q = 股息收益率；
- S = 指数值；
- X = 执行价格；
- r = 短期利率（国库券利率）= R_f；
- T = 期权到期时间，以年为单位；
- N(d_i) = 累积标准正态分布的值 (i = 1,2)；
- σ² = 股票收益率的方差。

股票指数的看涨期权公式可以定义为

> C = Se^{-qT}N(d_1) - Xe^{-rT}N(d_2), \quad (6.3)

其中

> d_1 = \frac{\ln(S/X) + \left(r - q + \frac{\sigma^2}{2}\right)(T)}{\sigma\sqrt{T}}

> d_2 = \frac{\ln(S/X) + \left(r - q - \frac{\sigma^2}{2}\right)(T)}{\sigma\sqrt{T}} = d_1 - \sigma\sqrt{T}

股票指数的看跌期权公式可以定义为

> P = Xe^{-rT}N(-d_2) - Se^{-qT}N(-d_1), \quad (6.4)

其中

P = 看跌期权的价格。

其他符号已在式 (6.3) 中定义。

假设 S = 950，X = 900，r = 0.06，σ = 0.15，q = 0.03，T = 2/12。以下展示了如何在 Microsoft Excel 中设置以解决该问题：

图 6.2 图 6.1 中所包含函数的计算结果

![](img/2631152e20bb00adcf47c6dc0a608814_147_0.png)

以下是在 Microsoft Excel 中的计算结果：(图 6.4)。从 Excel 输出中，我们发现看涨期权和看跌期权的价格分别为 59.26 美元和 5.01 美元。

## 6.4 货币的期权定价模型

货币的看涨期权公式可以定义为

$$C = Se^{-r_f(T)}N(d_1) - Xe^{-r(T)}N(d_2),$$

其中

$$d_1 = \frac{\ln(S/X) + \left(r - r_f + \frac{\sigma^2}{2}\right)(T)}{\sigma \sqrt{T}}$$

$$d_2 = \frac{\ln(S/X) + \left(r - r_f - \frac{\sigma^2}{2}\right)(T)}{\sigma \sqrt{T}} = d_1 - \sigma\sqrt{T}$$

- $S =$ 即期汇率；
- $r =$ 本国的无风险利率；
- $X =$ 执行价格；
- $T =$ 期权到期时间，以年为单位；
- $N(d_i)$ 累积标准正态分布的值 $(i = 1,2)$；
- $\sigma =$ 即期汇率的标准差。

货币的看跌期权公式可以定义为

$$P = Xe^{-r(T)}N(-d_2) - Se^{-r_f(T)}N(-d_1), \quad (6.5)$$

## 参考文献

Benninga, S. *Financial Modeling*. Cambridge, MA: MIT Press, 2000.

Benninga, S. *Financial Modeling*. Cambridge, MA: MIT Press, 2008.

Black, F. and M. Scholes. “The Pricing of Options and Corporate Liabilities.” *Journal of Political Economy*, v. 31 (May–June 1973), pp. 637–659.

Cox, J. S. A. Ross and M. Rubinstein. “Option Pricing: A Simplified Approach.” *Journal of Financial Economics*, v. 7 (1979), pp. 229–263.

Daigler, R. T. *Financial Futures and Options Markets Concepts and Strategies*. New York: Harper Collins, 1994.

Jarrow, R. and S. TurnBull. *Derivative Securities*. Cincinnati: South-Western College Publishing, 1996.

Lee, C. F., AC Lee and John Lee. *Handbook of Quantitative Finance and Risk management*. New York, NY: Springer, 2010.

Lee, C. F. and A. C. Lee. *Encyclopedia of Finance*. 2nd edition. New York, NY: Springer, 2013.

Lee, C. F., J. C. Lee and A. C. Lee (2000). *Statistics for Business and Financial Economics*. 3rd edition. Springer, New York, 2000.

Lee, J. C., C. F. Lee, R. S. Wang and T. I. Lin. “On the Limit Properties of Binomial and Multinomial Option Pricing Models: Review and Integration,” in *Advances in Quantitative Analysis of Finance and Accounting New Series*, Vol. 1. Singapore: World Scientific, 2004.

Lee, C. F., C. M. Tsai and A. C. Lee, “Asset pricing with disequilibrium price adjustment: theory and empirical evidence.” *Quantitative Finance*. Volume 13, Number 2, Pages 227–240.

Lee, J. C., “Using Microsoft Excel and Decision trees to Demonstrate the Binomial Option Pricing Model.” *Advances in Investment Analysis and Portfolio Management*, v. 8 (2001), pp. 303–329.

Lo, A. W. and J. Wang. “Trading Volume: Definition, Data Analysis, and Implications of Portfolio Theory.” *Review of Financial Studies*, v. 13 (2000), pp. 257–300.

Rendleman, R. J., Jr. and B. J. Barter. “Two-State Option Pricing.” *Journal of Finance*, v. 34(5) (December 1979), pp. 1093–1110.

Wells, E. and S. Harshbarger. *Microsoft Excel 97 Developer’s Handbook*. Redmond, WA: Microsoft Press, 1997.

Walkenbach, J. *Excel 2003 Power Programming with VBA*. Indianapolis, IN: Wiley Publishing, Inc., 2003.

## 6.5 期货期权

布莱克（1976）指出，股票原始看涨期权公式可以很容易地修改用于定价期货看涨期权。该公式为

$$C(T, F, \sigma^2, X, r) = e^{-rT}[FN(d_1) - XN(d_2)], \quad (6.6)$$

$$d_1 = \frac{\ln(F/X) + \frac{1}{2}\sigma^2 T}{\sigma\sqrt{T}}, \quad (6.7)$$

$$d_2 = \frac{\ln(F/X) - \frac{1}{2}\sigma^2 T}{\sigma \sqrt{T}} \quad (6.8)$$

在式(6.7)中，F 现在表示当前的期货价格。其他四个变量保持不变——到期时间、标的期货价格的波动率、行权价和无风险利率。请注意，式(6.7)与式(6.1)仅在一个方面不同：通过在原始式(6.1)中用 $e^{-rT}F$ 替换 $S$，即可得到式(6.7)。这是因为期货合约的投资为零，这导致式(6.8)和(6.9)中的利率项消失。将 F = 42, X = 40, r = 0.1, σ = 0.2, T-t = 0.5, d1 = 0.4157, 和 d2 = 0.2743 代入式(6.7)、(6.8)和(6.9)，可以得到以下 Excel 计算结果。

![](img/2631152e20bb00adcf47c6dc0a608814_148_0.png)

**图 6.3** 欧式看涨期权和看跌期权的输入参数和 Excel 函数

其中
$P =$ 看跌期权的价格。

其他符号已在式(6.5)中定义。
假设 $S = 130$, $X = 125$, $r = 0.06$, $r_f = 0.02$, $\sigma = 0.15$, 且 $T = 4/12$。以下展示了如何在 Microsoft Excel 中设置以解决该问题：

以下展示了 Microsoft Excel 中该问题的答案（图6.6）。

从 Excel 输出中，我们发现看涨期权和看跌期权的价格分别为 8.43 美元和 1.82 美元。

# 图 6.4 图 6.3 中函数的计算结果

| 行   | 标签                                             | 值          |
|------|--------------------------------------------------|-------------|
| 2    | 指数期权估值                                     |             |
| 3    | S（当前股票价格）=                               | 950         |
| 4    | X（期权行权价）=                                 | 900         |
| 5    | r（无风险利率）=                                 | 0.06        |
| 6    | q（股息收益率）=                                 | 0.15        |
| 7    | σ（股票波动率）=                                 | 0.03        |
| 8    | T-t（期权到期日 - 当前时间）=                    | 1/6         |
| 9    | d1=                                              | 3.195948984 |
| 10   | d2=                                              | 3.183701535 |
| 12   | c（购买一股的欧式看涨期权价值）=                 | 35.50170669 |
| 13   | p（出售一股的欧式看跌期权价值）=                 | 0.002140637 |

## 6.6 使用二元正态分布方法计算美式看涨期权

参照 Lee 等人 (2013) 的第19章，对于支付股息且至少有一个已知股息的股票，其美式看涨期权公式可定义为

$$C(S, T, X) = S^x[N_1(b_1) + N_2(a_1, -b_1; -\sqrt{t/T})] - Xe^{-rt}[N_1(b_2)e^{r(T-t)} + N_2(a_2, -b_2; -\sqrt{t/T})] + De^{-rt}N_1(b_2),$$ (6.9)

其中

$$a1 = \frac{\ln(\frac{S^x}{X}) + (r + \frac{1}{2}\sigma^2)T}{\sigma\sqrt{T}}, a2 = a1 - \sigma\sqrt{T}$$ (6.10)

$$b1 = \frac{\ln(\frac{S^x}{S^*_t}) + (r + \frac{1}{2}\sigma^2)t}{\sigma\sqrt{t}}, b2 = b1 - \sigma\sqrt{t}$$ (6.11)

$$S^x = S - De^{-rT},$$ (6.12)

$S^x$ 表示修正后的股票净价，即每股承诺股息（$D$）的现值；$t$ 表示股息支付前的时间。
$S^*_t$ 是除息后的股票价格，满足

$$C(S^*_t, T - t) = S^*_t + D - X.$$

$N_1(b_1)$ 和 $N_1(b_2)$ 均表示累积单元正态密度函数。$N_2(a, b; \rho)$ 是累积二元正态密度函数，其上积分为 a 和 b，相关系数 $\rho = -\sqrt{t/T}$。

如果我们想计算美式期权的看涨期权价值，需要首先计算 $a_1$ 和 $b_1$。为了计算 $a_1$ 和 $b_1$，需要先计算 $S^x$ 和 $S^*_t$。$S^x$ 的计算公式见式(6.12)。该计算将在 Lee 等人 (2013) 第19章的以下示例中进行解释。

一个行权价为 48 美元的美式看涨期权，到期时间为 90 天。假设年无风险利率为 8%，标的资产价格为 50 美元，股票收益率的标准差为 20%，且股票将在 50 天后支付 2 美元的股息。(a) 欧式看涨期权的价值是多少？(b) 是否可以预测提前行权？(c) 美式看涨期权的价值是多少？

![](img/2631152e20bb00adcf47c6dc0a608814_150_0.png)

图 6.5 欧式看涨期权和看跌期权的输入参数和 Excel 函数

(a) 承诺股息现值对应的当前股票净价为

$$S^x = 50 - 2e^{-0.08(50/365)} = 48.0218.$$

欧式看涨期权价值可计算为

$$C = (48.0218)N(d_1) - 48e^{-0.08(90/365)}N(d_2),$$

其中

$$d_1 = \frac{[\ln(48.208/48) + (0.08 + 0.5(0.20)^2)(90/365)]}{.20\sqrt{90/365}} = 0.25285$$

$$d_2 = 0.292 - 0.0993 = 0.15354.$$

根据标准正态分布表，我们得到

$$N(0.25285) = 0.5 + .3438 = 0.599809$$

$$N(0.15354) = 0.5 + .3186 = 0.561014.$$

因此，欧式看涨期权价值为

$$C = (48.516)(0.599809) - 48(0.980)(0.561014)$$

$$= 2.40123.$$

(b) 推迟行权至到期日可获得的利息收入现值为

$$X(1 - e^{-r(T-t)}) = 48(1 - e^{-0.08(90-50)/365})$$

$$= 48(1 - 0.991) = 0.432.$$

图 6.6 图 6.5 中函数的计算结果

![](img/2631152e20bb00adcf47c6dc0a608814_152_0.png)

由于 $d = 2 > 0.432$，因此，不排除提前行权的可能性。

由于 $b_1$ 和 $b_2$ 都取决于临界除息股票价格 $S_t^*$，该价格可通过以下等式确定

(c) 美式看涨期权的价值现在计算如下

$C(S_t^*, 40/365; 48) = S_t^* + 2 - 48$。

$C = 48.208[N_1(b_1) + N_2(a_1, -b_1; \sqrt{50/90})]$
$- 48e^{-0.08(90/365)}[N_1(b_2)e^{-0.08(40/365)} + N_2(a_2, -b_2; -\sqrt{50/90})]$
$+ 2e^{-0.08(50/365)}N_1(b_2)$

通过试错法，我们发现 $S_t^* = 46.9641$。用于计算该值的 Excel 程序见图 6.7。

(6.13)

将 $S^x = 48.208$, $X = \$48$ 和 $S_t^*$ 代入式(6.8)和(6.9)，我们可以计算 $a_1$, $a_2$, $b_1$, 和 $b_2$：

$a_1 = d_1 = 0.25285$。
$a_2 = d_2 = 0.15354$。

![](img/2631152e20bb00adcf47c6dc0a608814_153_0.png)

图 6.7 S*_i（临界除息股票价格）的计算

```
b_1 = \frac{\ln\left(\frac{48.208}{46.9641}\right) + \left(0.08 + \frac{0.2^2}{2}\right)\frac{50}{365}}{0.20\sqrt{50/365}} = 0.4859
```

```
b_2 = 0.485931 - 0.074023 = 0.4119
```

此外，我们还知道 ρ = -√(50/90) = -0.7454。根据上述信息，我们现在计算相关的正态概率如下：

```
N_1(b_1) = N_1(0.4859) = 0.6865
N_1(b_2) = N_1(0.7454) = 0.6598
```

根据式(6.A2)，我们现在计算 N_2(0.25285,-0.4859; -0.7454) 和 N_2 (0.15354, -0.4119; -0.7454) 的值如下：

由于两个累积二元正态密度函数的 abρ > 0，我们可以使用公式 N2 (a, b; ρ) = N2 (a, 0; ρ_ab)

```
\rho_{ab} = \frac{[(-0.7454)(0.25285) + 0.4859](1)}{\sqrt{(0.25285)^2 - 2(0.7454)(0.25285)(-0.4859) + (0.4859)^2}} = 0.87002
```

```
\rho_{ba} = \frac{[(-0.7454)(-0.4859) - 0.25285](1)}{\sqrt{(0.25285)^2 - 2(0.7454)(0.25285)(-0.4859) + (0.4859)^2}} = -0.31979
```

```
\delta = (1 - (1)(-1))/4 = 1/2
```

```
N_2(0.292, -0.4859 - 0.7454) = N_2(0.292, 0.0844) + N_2(-0.5377, 0.0656) - 0.5 = N_1(0) + N_1(-0.5377) - \Phi(-0.292, 0; -0.0844) - \Phi(-0.5377, 0; -0.0656) - 0.5 = 0.07525
```

# S_t^*（临界除息股票价格）的计算

C*列
S^*（临界除息股票价格）
46
X（期权行权价）
48
r（无风险利率）
0.08
股票波动率
0.2
T-t（到期日-行权日）
```
= (90-50)/365
```

```
= 
\frac{\left(\frac{\text{LN}\left(\frac{C3}{C4}\right) + C5 + \frac{(C6)^{2}}{2}\right) * (C7)}{\left(C6 * \sqrt{C7}\right)}
```

```
= 
\frac{\left(\frac{\text{LN}\left(\frac{C3}{C4}\right) + C5 - \frac{(C6)^{2}}{2}\right) * (C7)}{\left(C6 * \sqrt{C7}\right)}
```

D（股息）
2
```
= C3 * \text{NORMSDIST}(C8) - C4 * e^{-C5*C7} * \text{NORMSDIST}(C9)
```

c（购买一股的欧式看涨期权价值）
```
= C4 * e^{-C5*C7} * \text{NORMSDIST}(-C9) - C3 * \text{NORMSDIST}(-C8)
```

p（出售一股的欧式看跌期权价值）
```
= C12 - C3 - C10 + C4
```

C(S_t^*, T-t; X) = S_t^* - D + X

利用附录 6.2 中展示的 Microsoft Excel 程序，我们得到

N₂(0.1927, -0.4119; -0.7454) = 0.06862.

然后，将相关信息代入公式 (6.11)，我们得到 C=$3.08238，所有相关结果均在附录 6.2 中呈现。

以下是 Microsoft Excel 运行二元正态分布方法以计算美式看涨期权所需的 VBA 代码：

```
Option Explicit

Public Function Bivarnormcdf(a As Double, b As Double, rho As Double) As Double
    Dim rho_ab As Double, rho_ba As Double
    Dim delta As Double
    If (a * b * rho) <= 0 Then
        If (a <= 0 And b <= 0 And rho <= 0) Then
            Bivarnormcdf = Phi(a, b, rho)
        End If
        If (a <= 0 And b >= 0 And rho > 0) Then
            Bivarnormcdf = Application.WorksheetFunction.NormSDist(a) - Phi(a, -b, -rho)
        End If
        If (a >= 0 And b <= 0 And rho > 0) Then
            Bivarnormcdf = Application.WorksheetFunction.NormSDist(b) - Phi(-a, b, -rho)
        End If
        If (a >= 0 And b >= 0 And rho <= 0) Then
            Bivarnormcdf = Application.WorksheetFunction.NormSDist(a) + Application.WorksheetFunction.NormSDist(b) - 1 + Phi(-a, -b, rho)
        End If
    Else
        rho_ab = ((rho * a - b) * IIf(a >= 0, 1, -1)) / Sqr(a ^ 2 - 2 * rho * a * b + b ^ 2)
        rho_ba = ((rho * b - a) * IIf(b >= 0, 1, -1)) / Sqr(a ^ 2 - 2 * rho * a * b + b ^ 2)
        delta = (1 - IIf(a >= 0, 1, -1) * IIf(b >= 0, 1, -1)) / 4
        Bivarnormcdf = Bivarnormcdf(a, 0, rho_ab) + Bivarnormcdf(b, 0, rho_ba) - delta
    End If
End Function

Public Function Phi(a As Double, b As Double, rho As Double) As Double
    Dim a1 As Double, b1 As Double
    Dim w(5) As Double, x(5) As Double
    Dim i As Integer, j As Integer
    Dim doublesum As Double
    a1 = a / Sqr(2 * (1 - rho ^ 2))
    b1 = b / Sqr(2 * (1 - rho ^ 2))
    w(1) = 0.24840615
    w(2) = 0.39233107
    w(3) = 0.21123443
    w(4) = 0.03324668
    w(5) = 0.00082485334
    x(1) = 0.10024215
    x(2) = 0.48281397
    x(3) = 1.0609498
    x(4) = 1.7797294
    x(5) = 2.6697604
    doublesum = 0
    For i = 1 To 5
        For j = 1 To 5
            doublesum = doublesum + w(i) * w(j) * Exp(a1 * (2 * x(i) - a1) + b1 * (2 * x(j) - b1) + 2 * rho * (x(i) - a1) * (x(j) - b1))
        Next j
    Next i
    Phi = 0.31830989 * Sqr(1 - rho ^ 2) * doublesum
End Function
```

## 6.7 针对支付一次股息的美式期权的布莱克近似法

使用与二元正态分布（来自第 6.4 节）相同的数据，我们将展示如何使用布莱克近似法来计算美式期权的价值。第一步是计算股票价格减去股息的现值，然后计算 \( d_1 \) 和 \( d_2 \) 以计算到期时间 \( T \) 时的看涨期权价格。

\( 2e^{-0.13699(0.08)} + 2e^{-0.24658(0.08)} = 1.9782 \)

-   因此，可以使用布莱克-斯科尔斯公式计算期权价格，其中 \( S_0=48.0218 \), \( K = 48 \), \( r = 0.08 \), \( \sigma = 0.2 \), 且 \( T = 0.24658 \)。我们有

\( d_1 = \frac{\ln\left(\frac{48.0218}{48}\right) + \left(0.08 + \frac{0.2^2}{2}\right)(0.24658)}{0.2\sqrt{0.24658}} = 0.2529 \)

\( d_2 = \frac{\ln\left(\frac{48.0218}{48}\right) + \left(0.08 - \frac{0.2^2}{2}\right)(0.24658)}{0.2\sqrt{0.24658}} = 0.1535 \)

-   从正态分布表可得

\( N(d_1) = 0.5998, N(d_2) = 0.5610 \)

然后，你使用当前股票价格计算股息支付时间 \( t \) 的看涨期权价格。

\( d_1 = \frac{\ln\left(\frac{50}{48}\right) + \left(0.08 + \frac{0.2^2}{2}\right)(0.13699)}{0.2\sqrt{0.13699}} = 0.7365 \)

\( d_2 = \frac{\ln\left(\frac{50}{48}\right) + \left(0.08 - \frac{0.2^2}{2}\right)(0.13699)}{0.2\sqrt{0.13699}} = 0.6625 \)

-   从正态分布表可得

\( N(d_1) = 0.7693, N(d_2) = 0.7462 \)

-   看涨期权价格为

\( 50(0.7693) - 48e^{-0.08(0.24658)}(0.7462) = \$3.04 \)

比较这两个看涨期权价值中的较大者，将显示是等待到期日更值，还是在股息支付日行权更值。

\( \$3.04 > \$2.40 \)

![](img/2631152e20bb00adcf47c6dc0a608814_156_0.png)

| 当前股票价格 | 50 |
| --- | --- |
| 执行价格 | 48 |
| σ | 0.2 |
| 无风险利率 | 0.08 |
| T | 0.24658 |
| t | 0.13699 |
| 股息 | 2 |
| 股息现值 | =B9*EXP(-B8*B6) |
| S₀ | =B3-B11 |
| d₁ | =(LN(B12/B4)+(B6+((B5^2)/2))*(B7))/(B5*SQRT(B7)) |
| d₂ | =(LN(B12/B4)+(B6-((B5^2)/2))*(B7))/(B5*SQRT(B7)) |
| N(d₁) | =NORMSDIST(B13) |
| N(d₂) | =NORMSDIST(B14) |
| T 时刻的看涨期权价格 | =B12*(B15)-(B4*(EXP(-B6*B7))*B16) |

| 当前股票价格 | 50 |
| --- | --- |
| 执行价格 | 48 |
| σ | 0.2 |
| 无风险利率 | 0.08 |
| T | 0.24658 |
| t | 0.13699 |
| 无风险回报 | =$B$4*(1-EXP(-$B$6*($B$7-$B$8))) |

| 当前股票价格 | =B3 |
| --- | --- |
| d₁ | =(LN(D12/D4)+(D6+((D5^2)/2))*(D8))/(D5*SQRT(D8)) |
| d₂ | =(LN(D12/D4)+(D6-((D5^2)/2))*(D8))/(D5*SQRT(D8)) |
| N(d₁) | =NORMSDIST(D13) |
| N(d₂) | =NORMSDIST(D14) |
| t 时刻的看涨期权价格 | =D12*(D15)-(D4*(EXP(-D6*D8))*D16) |

## 6.8 已知股息收益率时的美式看涨期权

第 6.5 节和第 6.6 节讨论了当股息支付金额已知时的美式期权估值过程。本节，我们将讨论当已知股息收益率而非股息支付金额时的美式期权估值。

遵循约翰·赫尔（John Hull）所著《期权、期货及其他衍生品（第九版）》中的技术说明第 8 号*，我们使用以下程序计算美式看涨期权的价值。赫尔的方法源自巴罗内-阿德西和惠利（Barone-Adesi and Whaley, 1987）。用我们的话说，赫尔用股票期权模型替代了巴罗内-阿德西和惠利的商品期权模型。他们使用二次近似来获得美式期权的解析近似。

### 6.8.1 理论与方法

考虑一个基于提供等于 q 的股息收益率的股票的期权。时间 t 的欧式看涨期权价格将表示为 c(S, t)，其中 S 是股票价格，相应的美式看涨期权将表示为 C(S, t)。美式期权与欧式期权之间的关系可以表示为

C(S, t) = \begin{cases} c(S, t) + A_2 \left( \frac{S}{S^*} \right)^{\gamma_2} & \text{当 } S < S^* \\ S - K & \text{当 } S \ge S^* \end{cases}

为了找到临界股票价格 \(S^*\)，需要求解

S^* - K = c(S^*, t) + \frac{S^*}{\gamma_2} \left\{ 1 - e^{-q(T-t)} N[d_1(S^*)] \right\}.

其中

A_2 = \frac{S^*}{\gamma_2} \left\{ 1 - e^{-q(T-t)} N[d_1(S^*)] \right\}

\gamma_2 = \left[ -(\beta - 1) + \sqrt{(\beta - 1)^2 + \frac{4\alpha}{h}} \right] / 2

d_1 = \frac{\ln\left(\frac{S}{K}\right) + \left(r - q + \frac{\sigma^2}{2}\right)(T - t)}{\sigma\sqrt{T - t}}

\alpha = \frac{2r}{\sigma^2}

\beta = \frac{2(r - q)}{\sigma^2}

h = 1 - e^{-r(T-t)}

由于这无法直接完成，必须开发一个迭代过程。

### 6.8.2 已知股息收益率时计算美式期权的 VBA 程序

我们可以使用 Excel 的单变量求解工具来开发迭代过程。我们通过改变单元格 B3 将单元格 F7 设置为等于零，以找到 \(S^*\)。单元格 F7 中的函数是

= B12 + (1 - EXP(-B6*B8)*NORMSDIST(B9))*B3/F6 - B3 + B4.

完成迭代过程后，结果显示 \(S^*\) 等于 44.82072。

![](img/2631152e20bb00adcf47c6dc0a608814_158_0.png)

得到 S* 后，我们可以计算当 S 等于 42 时（单元格 B15）美式看涨期权的价值。单元格 H9 中用于计算美式看涨期权的公式是

```
= IF ( B15 < B3, B24 + F8 * ( B15 / B3 )^{F6}, B15 - B4 )
```

![](img/2631152e20bb00adcf47c6dc0a608814_159_0.png)

除了单变量求解工具，我们也可以编写用户定义函数来计算美式看涨期权的这个价值。VBA 函数如下所示：

```
Function AmericanCall(S, X, r, q, T, sigma, a, b)
' Estimate implied volatility by Bisection
' Uses BSCall fn
Dim yb, ya, c, yc, alpha, beta, h, gamma2, d1, A2, Sa
alpha = 2 * r / sigma ^ 2
beta = 2 * (r - q) / sigma ^ 2
h = 1 - Exp(-r * T)
gamma2 = (-(beta - 1) + Sqr((beta - 1) ^ 2 + 4 * alpha / h)) / 2
d1 = (Log(b / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
yb = BSCall(b, X, r, q, T, sigma) + (1 - Exp(-q * T) * Application.NormSDist(d1)) * b / gamma2 - b + X

d1 = (Log(a / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
ya = BSCall(a, X, r, q, T, sigma) + (1 - Exp(-q * T) * Application.NormSDist(d1)) * a / gamma2 - a + X

If yb * ya > 0 Then
    BSIVBisection = CVErr(xlErrValue)
Else
    Do While Abs(a - b) > 0.000000001
        c = (a + b) / 2
        d1 = (Log(c / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
        yc = BSCall(c, X, r, q, T, sigma) + (1 - Exp(-q * T) * Application.NormSDist(d1)) * c / gamma2 - c + X
        d1 = (Log(a / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
        ya = BSCall(a, X, r, q, T, sigma) + (1 - Exp(-q * T) * Application.NormSDist(d1)) * a / gamma2 - a + X
    Loop
End If

End Function
```

## 6.9 总结

本章展示了如何使用微软Excel估算以下情形的欧式看涨期权和看跌期权：(a) 单只股票的布莱克-斯科尔斯模型，(b) 股票指数的布莱克-斯科尔斯模型，以及 (c) 货币的布莱克-斯科尔斯模型。此外，当股息支付或股息率为已知时，我们还讨论了评估美式看涨期权的替代方法。

## 附录 6.1：双变量正态分布

在本章的前几节中，我们已经展示了如何使用累积单变量正态密度函数来评估欧式看涨期权。如果一只普通股在期权存续期内支付了离散股息，美式看涨期权的估值就需要评估累积双变量正态密度函数。尽管存在许多可用的累积双变量正态分布近似方法，但此处提供的近似依赖于高斯求积法。这种方法直接且高效，其最大绝对误差为0.00000055。

对于标准化累积双变量正态分布，$x’$ 小于 $a$ 且 $y’$ 小于 $b$ 的概率可定义为：

$P(X’<a, Y’<b) = \frac{1}{2\pi\sqrt{1-\rho^2}} \int_{-\infty}^a \int_{-\infty}^b \exp\left[ \frac{-x’^2 - 2\rho x’y’ + y’^2}{2(1-\rho^2)} \right] dx’ dy’$，

其中 $x’ = \frac{x-\mu_x}{\sigma_x}$，$y’ = \frac{y-\mu_y}{\sigma_y}$，且 $\rho$ 是随机变量 $x’$ 和 $y’$ 之间的相关系数。

近似双变量正态概率 $N_2(a, b; \rho)$ 的第一步如下所示：

$$\phi(a, b; \rho) \approx.31830989\sqrt{1-\rho^2} \sum_{i=1}^5 \sum_{j=1}^5 w_i w_j f(x’_i, x’_j),$$

(6.A1)

其中

$f(x’_i, x’_j) = \exp[a_1(2x’_i - a_1) + b_1(2x’_j - b_1) + 2\rho(x’_i - a_1)(x’_j - b_1)].$

权重（$w$）和对应的横坐标值（$x’$）的配对如下：

| $i,j$ | $w$        | $x’$       |
|-------|------------|------------|
| 1     | 0.24840615 | 0.10024215 |
| 2     | 0.39233107 | 0.48281397 |
| 3     | 0.21141819 | 1.0609498  |
| 4     | 0.033246660| 1.7797294  |
| 5     | 0.00082485334| 2.6697604 |

（此部分基于 Stoll H. R. 和 R. E Whaley 的《期货与期权》附录13.1。辛辛那提，俄亥俄州：西南出版社，1993年。）

系数 $a_1$ 和 $b_1$ 的计算公式为：

$a_1 = \frac{a}{\sqrt{2(1-\rho^2)}}$ 且 $b_1 = \frac{b}{\sqrt{2(1-\rho^2)}}$。

近似的第二步涉及计算乘积 $ab\rho$；如果 $ab\rho \leq 0$，则使用以下规则计算双变量正态概率 $N_2(a, b; \rho)$：

- (1) 如果 $a \leq 0, b \leq 0$ 且 $\rho \leq 0$，则 $N_2(a,b; \rho) = \phi(a,b; \rho)$；
- (2) 如果 $a \leq 0, b \geq 0$ 且 $\rho > 0$，则 $N_2(a,b; \rho) = N_1(a) - \phi(a,b; -\rho)$；
- (3) 如果 $a \geq 0, b \leq 0$ 且 $\rho > 0$，则 $N_2(a,b; \rho) = N_1(b) - \phi(-a,b; -\rho)$；
- (4) 如果 $a \geq 0, b \geq 0$ 且 $\rho \leq 0$，则 $N_2(a,b; \rho) = N_1(a) + N_1(b) - 1 + \phi(-a,-b; \rho)$。

(6.A2)

如果 $ab\rho > 0$，则按以下方式计算双变量正态概率 $N_2(a, b; \rho)$：

$N_2(a,b; \rho) = N_2(a,0; \rho_{ab}) + N_2(b,0; \rho_{ab}) - \delta,$

(6.A3)

其中等式右侧的 $N_2(\bullet)$ 值是根据 $ab\rho \leq 0$ 的规则计算的。

$\rho_{ab} = \frac{(\rho a - b)Sgn(a)}{\sqrt{a^2 - 2\rho ab + b^2}}, \quad \rho_{ba} = \frac{(\rho b - a)Sgn(b)}{\sqrt{a^2 - 2\rho ab + b^2}}, \quad \delta = \frac{1 - Sgn(a) \times Sgn(b)}{4},$

$Sgn(x) = \begin{cases} 1 & x \geq 0 \\ -1 & x < 0 \end{cases}$

$N_1(d)$ 是累积单变量正态概率。

## 附录 6.2：已知股息支付时计算美式看涨期权的 Excel 程序

以下是可用于使用双变量正态分布法计算美式看涨期权价格的微软Excel程序：

### 表 6.1 用于计算美式看涨期权的微软 Excel 程序

| | A | B | C* |
|---|---|---|---|
| 1 | A | B | C* |
| 2 | | | |
| 3 | 期权定价计算 | | |
| 4 | | | |
| 5 | S (当前股价) = | 50 | 50 |
| 6 | S_t* (临界除息股价) = | 46.9641 | 46.9641 |
| 7 | S (承诺股息现值调整后的当前股价) = | x=B5-B13*EXP(-B9*B12) | 48.0218 |
| 8 | X (期权行权价) = | 48 | 48 |
| 9 | r (无风险利率) = | 0.08 | 0.08 |
| 10 | σ (股票波动率) = | 0.2 | 0.2 |
| 11 | T (到期日) = | 0.24658 | 0.24658 |
| 12 | t (行权日) = | 0.13699 | 0.13699 |
| 13 | D (股息) = | 2 | 2 |
| 14 | d_1 (无股息支付)= | x=(LN(B5/B8)+(B9+0.5*B10^2)*B11)/(B10*SQRT(B11)) | 0.659325 |
| 15 | d_2 (无股息支付)= | x=B14-B10*SQRT(B11) | 0.560012 |
| 16 | d_1* (临界除息股价) = | x=(LN(B6/B8)+(B9+0.5*B10^2)*(B11-B12))/(B10*SQRT(B11-B12)) | -0.164 |
| 17 | d_2* (临界除息股价) = | x=B16 - B10*SQRT(B11-B12) | -0.23021 |
| 18 | d_1 (有股息支付) = | x=(LN(B7/B8)+(B9+0.5*B10^2)*(B11))/(B10*SQRT(B11)) | 0.252856 |
| 19 | d_2 (有股息支付)= | x=B18-B10*SQRT(B11) | 0.153542 |
| 20 | a_1 = | x=(LN((B5-B13*EXP(-B9*B12))/B8)+(B9+0.5*B10^2)*(B11))/(B10*SQRT((B11))) | 0.252856 |
| 21 | a_2 = | x=B20-B10*SQRT(B11) | 0.153542 |
| 22 | b_1 = | x=(LN((B5-B13*EXP(-B9*B12))/B6)+(B9+0.5*B10^2)*(B12))/(B10*SQRT(B12)) | 0.485929 |
| 23 | b_2 = | x=B22-B10*SQRT(B12) | 0.411905 |
| 24 | C(S_t*, T - t; X) | | |
| 25 | | x=B6*NORMSDIST(B16)-B8*EXP(-B9*(B11-B12))*NORMSDIST(B17) | 0.964112 |
| 26 | $C(S_t^*, T - t; X)$ | | |
| 27 | $-S_t^* - D + X =$ | x=B25 - B6 - B13 + B8 | 1.15E-05 |
| 28 | | | |
| 29 | $N_1(a_1) =$ | x=NORMSDIST(B20) | 0.59981 |
| 30 | $N_1(a_2) =$ | x=NORMSDIST(B21) | 0.561015 |
| 31 | $N_1(b_1) =$ | x=NORMSDIST(B22) | 0.686491 |
| 32 | $N_1(b_2) =$ | x=NORMSDIST(B23) | 0.659795 |
| 33 | $N_1(-b_1) =$ | x=NORMSDIST(-B22) | 0.313509 |
| 34 | $N_1(-b_2) =$ | x=NORMSDIST(-B23) | 0.340205 |
| 35 | $\rho =$ | x=-SQRT(B12/B11) | -0.74536 |
| 36 | $a = a_1; b = -b_1$ | | |
| 37 | $\phi(a, -b; -\rho) =$ | x=phi(-B22, 0, -B39) | 0.202591 |
| 38 | $\phi(-a, b; -\rho) =$ | x=phi(-B20, 0, -B38) | 0.040844 |
| 39 | $\rho ab =$ | x=((B34*B20-(-B22))*IF(B20 >= 0, 1, -1))/SQRT(B20^2 - 2*B34*B20*-B22+(-B22)^2) | 0.870011 |
| 40 | $\rho ba =$ | x=((B34*-B22-(B20))*IF(-B22 >= 0, 1, -1))/SQRT(B20^2 - 2*B34*B20*-B22+(-B22)^2) | -0.31978 |
| 41 | $N_2(a, 0; \rho ab) =$ | x=bivarnccdf(B20,-B22,B34) | 0.070074 |
| 42 | $N_2(b, 0; \rho ba) =$ | x=bivarnccdf(-B22, 0, B39) | 0.110918 |
| 43 | $\delta =$ | x=(1 - IF(B20 >= 0, 1, -1)* IF(-B22 >= 0, 1, -1))/4 | 0.5 |
| 44 | $a = a_2; b = b_2$ | | |
| 45 | $\phi(a, -b; -\rho) =$ | x=phi(-B23, 0, -B47) | 0.244011 |
| 46 | $\phi(-a, b; -\rho) =$ | x=phi(-B21, 0, -B46) | 0.027572 |
| 47 | $\rho ab =$ | x=((B34*B21-(-B23))*IF(B21 >= 0, 1, -1))/SQRT(B21^2 - 2*B34*B21*-B23+(-B23)^2) | 0.94558 |
| 48 | $\rho ba =$ | x=((B34*-B23-(B21))*IF(-B23 >= 0, 1, -1))/SQRT(B21^2 - 2*B34*B21*-B23 + (-B23)^2) | -0.48787 |
| 49 | $N_2(a, 0; \rho ab) =$ | x=bivarnccdf(B21,0,B46) | 0.472428 |
| 50 | $N_2(b, 0; \rho ba) =$ | x=bivarnccdf(-B23,0,B47) | 0.096192 |
| 51 | $\delta =$ | x=(1 - IF(B21 >= 0,1,-1)*IF(-B23 >= 0, 1, -1))/4 | 0.5 |
| 52 | | | |
| 53 | $N_2(a_1, -b_1; \rho) =$ | x=bivarnccdf(B20,-B22,B34) | 0.070074 |

```vba
T) * Application.NormSDist(d1)) * a / gamma2 - a + X
    If ya * yc < 0 Then
        b = c
    Else
        a = c
    End If
    Loop
    Sa = (a + b) / 2
    End If
    d1 = (Log(Sa / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    A2 = (Sa / gamma2) * (1 - Exp(-q * T) * Application.NormSDist(d1))
    If S < Sa Then
        AmericanCall = BSCall(S, X, r, q, T, sigma) + A2 * (S / Sa) ^ gamma2
    Else
        AmericanCall = S - X
    End If
End Function
```

单元格 I9 中的函数是：

`= AmericanCall(B15, B4, B5, B6, B8, B7, 0.0001, 1000).`

将参数输入单元格 I9 的函数后，其结果与单元格 H9 中使用单变量求解计算出的美式看涨期权值相似。

## 6 利用 Microsoft Excel 方法估算备择期权定价模型

| $N_2(a_2, -b_2; \rho)=$ | x=bivarn_cdf(B21, -B23, B34) | 0.06862 |
| --- | --- | --- |
| c (买入一股欧式看涨期权的价值) | x=B7*NORMSDIST(B18) - B8*EXP(-B9*B11)*NORMSDIST(B19) | 2.401263 |
| p (卖出一股欧式看跌期权的价值) | x= -B7*NORMSDIST(-B18)+B8*EXP(-B9*B11)*NORMSDIST(-B19) | 1.441875 |
| c (买入一股美式看涨期权的价值) | x=(B5-B13*EXP(-B9*B12))*(NORMSDIST(B22)+bivarn_cdf(B20,-B22,-SQRT(B12/B11)))-B8*EXP(-B9*B11)*(NORMSDIST(B23)*EXP(B9*(B11-B12))+bivarn_cdf(B21, -B23,-SQRT(B12/B11)))+B13*EXP(-B9*B12)*NORMSDIST(B23) | 3.082405 |

## 参考文献

- Anderson, T. W. *《多元统计分析导论》*，第三版。纽约：Wiley-Interscience, 2003。
- Black, F. “商品合约的定价。” *《金融经济学杂志》*，第3卷（1976年1-3月），第167–178页。
- Cox, J. C. and S. A. Ross. “备择随机过程的期权估值。” *《金融经济学杂志》*，第3卷（1976年1-3月），第145–166页。
- Cox, J., S. Ross and M. Rubinstein. “期权定价：一种简化方法。” *《金融经济学杂志》*，第7卷（1979年），第229–263页。
- Johnson, N. L. and S. Kotz. *《统计中的分布：连续多元分布》*。纽约：Wiley, 1972。
- Johnson, N. L. and S. Kotz. *《统计中的分布：连续单元分布 2》*。纽约：Wiley, 1970。
- Rubinstein, M. “不确定收入流的估值与期权定价。” *《贝尔经济学与管理科学杂志》*，第7卷（1976年），第407–425页。
- Stoll, H. R. “看跌期权与看涨期权价格之间的关系。” *《金融杂志》*，第24卷（1969年12月），第801–824页。
- Whaley, R. E. “论已知股息的股票美式看涨期权估值，” *《金融经济学杂志》*，第9卷（1981年），第207–211页。

## 估算隐含方差的备择方法

### 7.1 引言

在本章中，我们将介绍如何使用 Excel 来估算隐含波动率。首先，我们使用近似线性函数来推导 Black-Merton-Scholes 模型所隐含的波动率。其次，我们使用非线性方法，包括单变量求解（Goal Seek）和二分法，来计算隐含波动率。第三，我们演示如何使用 IBM 数据来获得波动率微笑。第四，我们介绍常弹性波动率（CEV）模型，并使用二分法计算 CEV 模型的隐含波动率。最后，我们计算一只股票的 52 周历史波动率。我们使用了 Excel 的 webservice 函数来获取 52 周的历史股价。

```
d = \frac{\ln\left(\frac{S}{K}\right) + \left(r - q + \frac{\sigma^2}{2}\right)T}{\sigma \sqrt{T}}
```

其中，股票价格、行权价格、利率、股息收益率和期权到期时间分别用 S、K、r、q 和 T 表示。对数股票价格的瞬时标准差用 σ 表示，N(.) 是标准正态分布函数。如果我们能获得模型中的参数，就可以计算出期权价格。电子表格中的 Black-Scholes 公式如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_165_0.png)

对于股票的看涨期权，单元格 B12 中的 Black-Scholes 公式为

```
= B3 * EXP(-B6 * B8) * NORMSDIST(B9) - B4 * EXP(-B5 * B8) * NORMSDIST(B10),
```

其中 NORMSDIST 处理标准正态分布的累积分布函数。编写一个使用 Black 和 Scholes 公式为看涨期权定价的函数很容易。VBA 函数程序如下所示：

### 7.2 使用 Black-Scholes 期权定价模型估算隐含方差的 Excel 程序

#### 7.2.1 Black、Scholes 和 Merton 模型

在由 Black 和 Scholes（1973）以及 Merton（1973）提出的经典期权定价中，股票的欧式看涨期权价值被表述为

```
c = Se^{-qT}N(d) + Xe^{-rT}N(d - \sigma \sqrt{T})
```

```
' BS Call Option Value

Function BSCall(S, X, r, q, T, sigma)
    Dim d1, d2, Nd1, Nd2
    d1 = (Log(S / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    d2 = d1 - sigma * Sqr(T)
    Nd1 = Application.NormSDist(d1)
    Nd2 = Application.NormSDist(d2)
    BSCall = Exp(-q * T) * S * Nd1 - Exp(-r * T) * X * Nd2
End Function
```

如果我们使用此函数进行计算，只需将参数放入函数中即可得到结果，而无需再次编写 Black 和 Scholes 公式。如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_166_0.png)

单元格 C12 中的用户自定义 VBA 函数为

= BSCall(B3, B4, B5, B6, B8, B7)。

单元格 C12 中的看涨期权价值为 5.00，这与通过电子表格计算的 B12 值相等。

一个非线性方程。Corrado 和 Miller（1996）提出了一种解析公式，可为隐含波动率产生一个近似值。他们首先将 N(z) 近似为线性函数：

$$N(z) = \frac{1}{2} + \frac{1}{\sqrt{2\pi}} \left( z - \frac{z^3}{6} + \frac{z^5}{40} + \dots \right).$$

#### 7.2.2 估算隐含波动率的近似线性函数

除了对数股票价格标准差之外的所有模型参数都可以直接从市场数据中观察到。这允许通过反转公式（7.1）来获得基于市场的股票未来价格波动率的估计，从而得出隐含波动率。

不幸的是，从公式（7.1）中无法得到隐含标准差的封闭解。我们必须求解

将正态累积概率 N(d) 和 N(d - σ√T) 的展开式代入 Black-Scholes 看涨期权价格

$$c = Se^{-qT} \left( \frac{1}{2} + \frac{d}{\sqrt{2\pi}} \right) + Xe^{-rT} \left( \frac{1}{2} + \frac{d - \sigma\sqrt{T}}{\sqrt{2\pi}} \right).$$

在求解二次方程并进行一些近似后，我们可以得到

$$\sigma = \frac{\sqrt{2\pi/T}}{M+K} \left( c - \frac{M-K}{2} + \sqrt{\left(c - \frac{M-K}{2}\right)^2 - \frac{(M-K)^2}{\pi}} \right),$$

其中 $M = Se^{-qT}$ 且 $K = Xe^{-rT}$。

在电子表格中输入 Corrado 和 Miller 的公式后，我们可以轻松地得到隐含波动率的近似值。如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_167_0.png)

如果看涨期权的市场价格是 E12，则使用 Carrodo 和 Miller 公式计算的隐含波动率近似值（显示在 E6 中）为

= (SQRT(2*PI()/B8)/(F3 + F4))*(F5 + SQRT(F5^2 - (F3 - F4)^2/PI()))。

如果我们想编写一个函数来计算 Corrado 和 Miller 的隐含波动率，以下是 VBA 函数：

```
' Estimate implied volatility by Corrando and Miller

Function BSIVCM(S, X, r, q, T, callprice)

    Dim M, K, p, diff, sqrttest

    M = S * Exp(-q * T)

    K = X * Exp(-r * T)

    p = Application.Pi()

    diff = callprice - 0.5 * (M - K)

    sqrttest = (diff ^ 2) - ((M - K) ^ 2) / p

    If sqrttest < 0 Then

        BSIVCM = -1

    Else

        BSIVCM = (Sqr(2 * p / T) / (M + K)) * (diff + Sqr(sqrttest))

    End If

End Function
```

使用此函数，可以轻松计算隐含波动率的近似值。输出如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_168_0.png)

G6 中的 Corrado 和 Miller 隐含波动率公式为

= BSIVCM(B3, B4, B5, B6, B8, F12)。

G6 中的近似值为 0.3614，与 F6 相等。

给定函数 $f(x)$ 及其导数 $f'(x)$，我们从函数 $f$ 的一个根 $x_0$ 的初始猜测开始。该过程迭代进行

$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$$

直到获得足够精确的值。

#### 7.2.3 估算隐含波动率的非线性方法

估算隐含波动率有两种非线性方法。第一种是牛顿-拉弗森法（Newton–Raphson method）。第二种是二分法（bisection）。利用斜率来提高后续猜测的准确性被称为牛顿-拉弗森法。

为了使用牛顿-拉弗森法估算隐含波动率，我们需要 $f'(\cdot)$，在期权定价模型中即是 Vega。

$$v = \frac{\partial C}{\partial \sigma} = Se^{-qT} \sqrt{T} N'(d_1).$$

##### 7.2.3.1 牛顿-拉弗森法

牛顿-拉弗森法是一种用于寻找非线性函数根的连续逼近方法。

$$x : f(x) = 0.$$

单变量的牛顿-拉弗森法实现如下：

单变量求解（Goal Seek）是 Excel 中的一个过程。它使用牛顿-拉弗森法来求解非线性方程的根。在下图中，我们将展示如何使用单变量求解过程来找到隐含波动率。我们普通期权的细节已设定（单元格 B3–B8）。假设观察到的看涨期权市场价值为 5.00。我们的工作是在单元格 B6 中选择一系列波动率估计值，直到单元格 B11 中的 BSM 看涨期权价值等于观察到的价格 5.00。这可以通过应用 Excel 菜单中[数据]部分的[单变量求解]命令来完成。

[数据] → [模拟分析] → [单变量求解]

## 7.2 估计隐含方差的 Excel 程序

将以下数据输入 [单变量求解] 对话框：
目标单元格：B12
目标值：5.00
可变单元格：$B$7

点击确定按钮后，我们会发现真实的隐含波动率为 36.3%。

我们可以发现，Corrado 和 Miller (1996) 的解析值 0.361，与单变量求解的 0.363 结果相近。

### 7.2.3.2 二分法

除了牛顿–拉弗森方法，我们还有另一种方法来求解非线性方程的根。这就是二分法。从两个数 a 和 b 开始，其中 a < b 且 f(a) * f(b) < 0。如果我们在中点 c = (a + b)/2 处计算 f 值，那么：

- (1) f(c) = 0，
- (2) f(a) * f(c) < 0，或
- (3) f(c) * f(b) < 0。

在看涨期权示例中，f(.) = BSCall(.) — 看涨期权的市场价格，而 a、b 和 c 是隐含波动率的候选值。
虽然该方法比牛顿–拉弗森方法稍慢，但当给定像牛顿–拉弗森方法那样的不良初始值时，它不会崩溃。我们也可以创建一个使用二分法来估计隐含波动率的函数。VBA 函数如下所示：

```
' 通过二分法估计隐含波动率
' 使用 BSCall 函数
Function BSIVBisection(S, X, r, q, T, callprice, a, b)
    Dim yb, ya, c, yc
    yb = BSCall(S, X, r, q, T, b) - callprice
    ya = BSCall(S, X, r, q, T, a) - callprice
    If yb * ya > 0 Then
        BSIVBisection = CVErr(xlErrValue)
    Else
        Do While Abs(a - b) > 0.000000001
            c = (a + b) / 2
            yc = BSCall(S, X, r, q, T, c) - callprice
            ya = BSCall(S, X, r, q, T, a) - callprice
            If ya * yc < 0 Then
                b = c
            Else
                a = c
            End If
        Loop
        BSIVBisection = (a + b) / 2
    End If
End Function
```

当我们使用此函数估计隐含波动率时，结果显示如下：

H6 中的二分法隐含波动率公式为 = BSIVBisection(B3, B4, B5, B6, B8, F12, 0.001, 100)。

通过二分法估计的隐含波动率 0.3625，比 Corrado 和 Miller 的近似值 0.3614，更接近牛顿–拉弗森法单变量求解的 0.3625。

### 7.2.3.3 牛顿–拉弗森方法与二分法的比较

在为牛顿–拉弗森方法编写用户自定义函数之前，我们需要一个用于普通看涨期权的 Vega 函数。以下是 Vega 函数。

```
' BS 看涨期权 Vega
Function BSCallVega(S, X, r, q, T, sigma)
    Dim d1, Ndash1
    d1 = (Log(S / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    Ndash1 = (1 / Sqr(2 * Application.Pi)) * Exp(-d1 ^ 2 / 2)
    BSCallVega = Exp(-q * T) * S * Sqr(T) * Ndash1
End Function
```

在下面给出的图中，我们可以在单元格 B15 看到计算 Vega 的函数。= BSCallVega(B3, B4, B5, B6, B8, B7)。

为了比较牛顿–拉弗森方法和二分法，我们必须编写牛顿–拉弗森的用户自定义函数。根据第 7.2.3.1 节的方法论，VBA 函数如下：

```
' 通过牛顿法估计隐含波动率
' 使用 BSCall 函数和 BSCallVega 函数
Function BSIVNewton(S, X, r, q, T, callprice, initial)
    Dim bias, iv, ya, ydasha
    bias = 0.0001
    iv = initial
    Do
        ya = BSCall(S, X, r, q, T, iv) - callprice
        ydasha = BSCallVega(S, X, r, q, T, iv)
        iv = iv - ya / ydasha
    Loop While Abs(ya / ydasha) > bias
    BSIVNewton = iv
End Function
```

使用此函数，我们可以通过牛顿–拉弗森方法计算隐含波动率。

在单元格 E9 中，我们可以看到函数是

```
= BSIVNewton(B3, B4, B5, B6, B8, E12, 0.5)。
```

输出为 0.3625，与二分法的输出相等。最后一个输入 0.5 是初始值。牛顿–拉弗森方法中最重要的输入是初始值。如果我们将初始值更改为 0.01 或 5，我们会发现输出是 #VALUE!。这是牛顿–拉弗森方法最大的问题。如果初始值不合适，我们将找不到正确的结果。然而，如果我们使用合适的初始值，无论初始值是大还是小，我们都能得到正确的解。下面给出的图显示了 F(σ) = Cbs - Cmarket。我们可以发现，在 F(σ) = 0 处存在一个解。

虽然二分法的初始值问题较少，但它存在迭代次数较多的问题。我们计算了这两种方法的迭代次数和误差，并绘制了下面给出的图表：

我们可以发现，二分法需要 20 次迭代才能将误差减少到大约 $10^{-6}$。然而，牛顿–拉弗森方法仅需四次迭代就能产生大约 $10^{-13}$ 的误差。这个问题在过去可能会发生，但今天的计算机效率更高。所以，我们现在不需要太在意这个问题。

## 7.3 波动率微笑

波动率微笑的存在是由于 Black–Scholes 公式无法精确评估看涨或看跌期权的价值。主要原因是 Black–Scholes 公式假设每股股票价格服从对数正态分布。如果我们引入额外的分布参数到期权定价公式中，我们可以得到常弹性波动率期权定价公式。该公式可以在本章的第 7.4 节中找到。Lee 等人 (2004) 表明，在评估看涨或看跌期权价值时，CEV 模型的表现优于 Black–Scholes 模型。

期权隐含波动率与其执行价格关系的图被称为 *波动率微笑*。现在我们使用 IBM 的数据来展示波动率微笑。下面表格中列出的看涨期权数据可在 Yahoo Finance 找到 [http://finance.yahoo.com/q/op?s=IBM&date=1450396800](http://finance.yahoo.com/q/op?s=IBM&date=1450396800)。我们使用到期日为 7 月 30 日的 IBM 期权合约。

## 7 估计隐含方差的其他方法

然后，我们使用上一节中的隐含波动率 Excel 程序，根据上表中列出的特定执行价格计算隐含波动率。

在此表格中，有许多输入项，包括股息支付、当前每股股价、每股执行价格、无风险利率、股票波动率和到期时间。股息率是通过股息支付除以当前股价计算得出的。通过使用第 7.2 节讨论的不同方法，给定看涨期权的市场价格，我们可以使用 Corrado 和 Miller 的公式以及二分法计算隐含波动率。在此示例中，我们使用 $135 作为看涨期权的执行价格，相应的市场卖价为 $4.85。通过这两种方法计算的隐含波动率分别为 0.3399 和 0.3410。

现在，我们使用不同的执行价格和相应的不同市场价格来计算隐含波动率。

在上面给出的 Excel 表格中，我们使用二分法计算了对应不同执行价格的隐含波动率。然后，通过绘制隐含波动率，我们可以得到上面给出的波动率微笑。

## 7.4 使用 CEV 模型估计隐含方差的 Excel 程序

为了在 CEV 模型下为欧式期权定价，我们需要非中心卡方分布。下图显示了自由度为 5，非中心参数 δ = 0, 2, 4, 6 的非中心卡方分布图表。

根据本章的理论，我们可以写出CEV模型下的看涨期权价格。下图展示了如何进行此操作：

![](img/2631152e20bb00adcf47c6dc0a608814_178_0.png)

因此，B14单元格中的CEV看涨期权公式为 = IF(B9<1, B3 * EXP(-B6 * B8) * (1 - ncdchi(B11, B12 + 2, B13)) - B4 * EXP(-B5 * B8) * ncdchi(B13, B12, B11), B3 * EXP(-B6 * B8) * (1 - ncdchi(B13, B12, B11)) - B4 * EXP(-B5 * B8) * ncdchi(B11, 2 - B12, B13))。

其中，`ncdchi`是非中心卡方累积分布函数。`IF`函数用于区分该公式的两个条件：0 < α < 1 和 α > 1。

我们可以编写一个函数来计算CEV模型下的看涨期权价格。实现此功能的代码如下：

```
' CEV Call Option Value
Function CEVCall(S, X, r, q, T, sigma, alpha)
    Dim v As Double
    Dim aa As Double
    Dim bb As Double
    Dim cc As Double
    v = (Exp(2 * (r - q) * (alpha - 1) * T) - 1) * (sigma ^ 2) / (2 * (r - q) * (alpha - 1))
    aa = ((X * Exp(-(r - q) * T)) ^ (2 * (1 - alpha))) / (((1 - alpha) ^ 2) * v)
    bb = 1 / (1 - alpha)
    cc = (S ^ (2 * (1 - alpha))) / (((1 - alpha) ^ 2) * v)
    If alpha < 1 Then
        CEVCall = Exp(-q * T) * S * (1 - ncdchi(aa, bb + 2, cc)) - Exp(-r * T) * X * ncdchi(cc, bb, aa)
    Else
        CEVCall = Exp(-q * T) * S * (1 - ncdchi(cc, -bb, aa)) - Exp(-r * T) * X * ncdchi(aa, 2 - bb, cc)
    End If
End Function
```

## 7.4 使用CEV模型估算隐含方差的Excel程序

使用此函数来评估下图所示的看涨期权：

![](img/2631152e20bb00adcf47c6dc0a608814_179_0.png)

C14单元格中的CEV看涨期权公式为 = CEVCall(B3, B4, B5, B6, B8, B7, B9)。C14单元格中的CEV看涨期权值等于B14。

接下来，我们想使用单变量求解过程来计算隐含波动率。为此，我们可以参考下图：

-   设置单元格：B14
-   目标值：4
-   通过更改单元格：$B$7

按下确定按钮后，我们可以在B7单元格中得到sigma值。

![](img/2631152e20bb00adcf47c6dc0a608814_179_1.png)

如果我们想计算股票收益率的隐含波动率，我们可以在下图的B16单元格中显示此结果。B16单元格中股票收益率隐含波动率的公式为

### $$ = B7 * B3^(B9 - 1). $$

![](img/2631152e20bb00adcf47c6dc0a608814_180_0.png)

我们使用二分法编写一个函数来计算CEV模型的隐含波动率。以下代码可以完成此任务：

```
' Estimate implied volatility by Bisection
' Uses BSCall fn

Function CEVIVBisection(S, X, r, q, T, alpha, callprice, a, b)
    Dim yb, ya, c, yc
    yb = CEVCall(S, X, r, q, T, b, alpha) - callprice
    ya = CEVCall(S, X, r, q, T, a, alpha) - callprice
    If yb * ya > 0 Then
        CEVIVBisection = CVErr(xlErrValue)
    Else
        Do While Abs(a - b) > 0.000000001
            c = (a + b) / 2
            yc = CEVCall(S, X, r, q, T, c, alpha) - callprice
            ya = CEVCall(S, X, r, q, T, a, alpha) - callprice
            If ya * yc < 0 Then
                b = c
            Else
                a = c
            End If
        Loop
        CEVIVBisection = (a + b) / 2
    End If
End Function
```

在上述函数中输入参数后，我们可以得到sigma和股票收益率的隐含波动率。结果如下图所示：

![](img/2631152e20bb00adcf47c6dc0a608814_181_0.png)

C15单元格中CEV模型的sigma公式为 = CEVIVBisection(B3, B4, B5, B6, B8, B9, F14, 0.01, 100)。C15单元格中的sigma值与通过单变量求解过程计算出的B7值相似。同样，我们可以计算C16单元格中的股票收益率波动率。C16单元格中的股票收益率波动率值也接近B16。

## 7.5 WEBSERVICE函数

URL是两台计算机之间的请求和响应互联网协议。用户通过在互联网浏览器中输入URL来请求一个URL，浏览器将响应此请求。例如，用户通过在浏览器中输入 [http://www.usatoday.com/](http://www.usatoday.com/) 来请求《今日美国》网站，浏览器将返回《今日美国》网站。大量信息被返回给用户。浏览器将返回大量文本和图形信息，并且浏览器会格式化文本和图形信息。

有些URL被构造为只返回数据。一个常见的用途是从Yahoo.com获取股票价格。以下URL将返回微软公司2021年7月27日的股票价格：[https://query1.finance.yahoo.com/v7/finance/download/MSFT?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true](https://query1.finance.yahoo.com/v7/finance/download/MSFT?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true)

以下URL将返回IBM的最新股票价格：[https://query1.finance.yahoo.com/v7/finance/download/IBM?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true](https://query1.finance.yahoo.com/v7/finance/download/IBM?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true)

以下URL将返回通用汽车的最新股票价格：[https://query1.finance.yahoo.com/v7/finance/download/GM?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true](https://query1.finance.yahoo.com/v7/finance/download/GM?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true)

以下URL将返回福特汽车的最新股票价格：[https://query1.finance.yahoo.com/v7/finance/download/F?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true](https://query1.finance.yahoo.com/v7/finance/download/F?period1=1627344000&period2=1627430400&interval=1d&events=history&includeAdjustedClose=true)

对于时间段，URL使用EPOCH时间。URL [https://www.epochconverter.com/](https://www.epochconverter.com/) 将EPOCH时间定义为自1970年1月1日（UTC/GMT午夜）以来经过的秒数，不包括闰秒（ISO 8601格式：1970-01-01T00:00:00Z）。从字面上讲，epoch是Unix时间0（1970年1月1日午夜），但'epoch'通常用作Unix时间的同义词。URL [https://www.epochconverter.com/](https://www.epochconverter.com/) 有一个转换器，可以将EPOCH转换为常规时间。

![](img/2631152e20bb00adcf47c6dc0a608814_182_0.png)

需要注意的是，GMT是伦敦时间。如上所述，要获得纽约市时间，您需要在夏令时期间将GMT减去4小时。在标准时间期间，您需要将GMT减去5小时。URL http://worldtimeapi.org/api/timezone/America/New_York.txt 指示偏移量应该是4小时还是5小时。

![](img/2631152e20bb00adcf47c6dc0a608814_183_0.png)

一个人可以使用Excel的 *WEBSERVICE* 函数来检索或使用此URL或API。

![](img/2631152e20bb00adcf47c6dc0a608814_183_1.png)

使用 *WEBSERVICE* 函数检索结果后，需要执行D8到D11单元格中的步骤来获取GMT偏移量数字。D4单元格显示了偏移量数字。

将日期转换为 *Epoch Time* 的Excel公式如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_183_2.png)

## 7.6 检索特定日期的股票价格

MSFT的雅虎财经URL以逗号分隔的列表形式返回数据。MSFT在2021年7月27日的价格是倒数第二个数字，即286.540009。

![](img/2631152e20bb00adcf47c6dc0a608814_184_0.png)

要检索这个数字需要复杂的Excel公式。相反，我们将创建一个自定义的Excel VBA函数来检索该数字。下面是一个自定义的VBA函数，用于从雅虎财经列表中返回特定的数据项。使此函数工作的最重要的事情之一是SPLIT命令。此命令将分隔列表转换为数组。在VBA中，数组是基于0的，这意味着第一个元素被认为是0而不是1。

![](img/2631152e20bb00adcf47c6dc0a608814_184_1.png)

```
Option Explicit
'Date:Aug-07-2019
'ItemofInterest:Which item in Yahoo!Finance list. List is 0 based
Function fun_YahooFinance(sList As String, iItemofInterest As Integer) As Double
    Dim vList As Variant
    'put list into an array. Item is based on comma
    vList = VBA.Split(sList, ",")
    'Arrays are zero based. Counting starts at 0 instead of 1
    fun_YahooFinance = vList(iItemofInterest)
End Function
```

自定义函数的使用如下图所示：

![](img/2631152e20bb00adcf47c6dc0a608814_184_2.png)

## 7.7 计算节假日列表

以下展示了*webservice*和*fun_YahooFinance*函数的一个更复杂的用法。用户可以更改单元格C3和C4中的起始和结束日期，以获取不同日期的价格。

![](img/2631152e20bb00adcf47c6dc0a608814_185_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_185_1.png)

金融计算通常需要考虑节假日。上图展示了一个使用Excel函数动态计算的2021年节假日列表。每个节假日的计算方法如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_186_0.png)

## 7.8 计算历史波动率

获取波动率值的另一种方法是计算历史波动率。这样做非常费力，因为需要获取每只股票在特定历史日期的价格。我们将使用我们自定义的Excel函数*fun_YahooFinance*以及上述讨论的概念来解决这个问题。

![](img/2631152e20bb00adcf47c6dc0a608814_186_1.png)

上图是一个为任意股票计算52周历史方差的电子表格。该表格有三个输入值，分别是“代码”、“年份”和“开始日期”。在计算历史方差时，我们必须考虑节假日，因为节假日期间没有股票价格。“年份”输入值被用于P到S列的日历计算。

该电子表格的公式如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_187_0.png)

日期列中的每一行都比前一行早7天。在单元格H13中，日期本应是2015年9月7日。在2021年，S列的节假日日历显示，2021年7月4日是星期日的节假日。交易的节假日规则是，如果节假日落在星期日，则该节假日向前顺延1天；这使得2021年7月5日成为一个交易节假日，因此没有股票价格。因此，我们需要将日期向前推1天至2021年7月6日。日期前推在K列中完成。

![](img/2631152e20bb00adcf47c6dc0a608814_187_1.png)

## 7.9 总结

在布莱克-斯科尔斯公式的输入变量中，只有波动率无法直接测量。如果我们使用期权的市场价格，就可以估算出由期权市场价格所隐含的波动率。在本章中，我们介绍了科拉多和米勒用于估算隐含波动率的近似方法。接下来，我们使用Excel的“单变量求解”功能来求解非线性方程的根，该功能基于牛顿-拉弗森方法。我们应用了一个VBA函数，通过二分法来计算隐含波动率。

我们还计算了股票的52周波动率。这是一项非常困难的任务，因为获取所有52周的股票价格需要大量劳动。更困难的是，我们必须考虑节假日的影响。我们演示了如何使用Excel的webservice从雅虎财经获取股票价格。

我们还展示了用于动态计算任何特定年份节假日的Excel公式。

当α > 1时，波动率随股票价格上涨而增加，产生具有厚右尾和薄左尾的概率分布。这对应于波动率微笑现象，其中隐含波动率是行权价的增函数。这种波动率微笑有时见于期货期权。

在CEV模型中，计算欧式看涨期权价格的公式为：

$$C_t = \begin{cases} S_t e^{-q\tau}[1 - \chi^2(a, b+2, c)] - K e^{-r\tau}\chi^2(c, b, a) & \text{当 } z < 1 \ S_t e^{-q\tau}[1 - \chi^2(c, -b, a)] - K e^{-r\tau}\chi^2(a, 2-b, c) & \text{当 } z > 1 \end{cases}$$

其中 $$a = \frac{[K e^{-(r-q)\tau}]^{2(1-\alpha)}}{(1-\alpha)^2 v}, \quad b = \frac{1}{1-\alpha}, \quad c = \frac{S_t^{2(1-\alpha)}}{(1-\alpha)^2 v}, \quad v = \frac{\delta^2}{2(r-q)(\alpha-1)} [e^{2(r-q)(\alpha-1)\tau} - 1]$$, 且 $\chi^2(z, k, v)$ 是非中心 $\chi^2$ 分布（非中心参数为v，自由度为k）的随机变量小于z的累积概率。

## 附录7.1：CEV模型在预测指数期货期权隐含波动率中的应用

在本附录中，我们使用CEV模型来预测指数期货期权的隐含波动率（以下简称IV）。Cox (1975) 和 Cox and Ross (1976) 发展了“常弹性方差（CEV）模型”，该模型融入了观察到的市场现象，即标的资产的方差往往随资产价格上升而下降（反之亦然）。CEV模型的优势在于它可以描述股票价格与其波动率之间的相互关系。股票价格 S 的常弹性方差（CEV）模型可表示如下：

$$dS = (r - q)Sdt + \delta S^\alpha dZ$$

其中 r 是无风险利率，q 是股息率，dZ 是维纳过程，δ 是波动率参数，α 是一个正常数。资产收益率的瞬时波动率 σ(S, t) 与CEV模型中参数之间的关系可表示为：

$$\sigma(S, t) = \delta S^{\alpha-1}$$

当 α = 1 时，CEV模型就是我们到目前为止一直在使用的几何布朗运动模型。当 α < 1 时，波动率随股票价格下降而增加。这会产生类似股票所观察到的概率分布，具有厚左尾和薄右尾。

Hsu等人 (2008) 提供了CEV模型近似公式的详细推导。基于该近似公式，CEV模型相比跳跃扩散随机波动率模型等复杂模型，可以降低计算和实现成本。因此，相比布莱克-斯科尔斯-默顿期权定价模型（BSM）多一个参数的CEV模型，可能是提高指数期权隐含波动率预测性能的一个更好选择 (Singh and Ahmad 2011)。

Beckers (1980) 使用基于常弹性类别两个特例（α = 1 或 0）的CEV模型近似封闭形式公式，研究了股票价格与其收益率方差之间的关系。基于实证结果中股票价格与其波动率之间的显著关系，Beckers (1980) 声称，就描述股票价格行为而言，基于非中心卡方分布的CEV模型优于基于对数正态分布的BC模型。MacBeth and Merville (1980) 是首篇实证检验CEV模型性能的论文。他们的实证结果显示，股票价格与其收益率波动率之间存在负相关关系，即弹性类别小于2（即α < 2）。Jackwerth and Rubinstein (2001) 和 Lee et al. (2004) 使用标普500指数期权进行实证研究，发现CEV模型表现良好，因为它考虑了指数水平与波动率之间的负相关性，并将其纳入了模型假设。Pun and Wong (2013) 将渐近方法与CEV模型结合，为美式期权定价。Larguinho et al. (2013) 在CEV模型下计算希腊字母，以衡量期权头寸风险的不同维度，并研究期权市场中的杠杆效应。

由于在风险中性度量下，未来价格等于预期的未来现货价格，标普500指数期货价格与标普500指数价格具有相同的分布特性。因此，指数期货的看涨期权价格可以由公式（7.3）给出，其中将 $S_t$ 替换为 $F_t$，且 $q = r$，得到公式（7.4）$^1$：

$$ C_t^F = \begin{cases} e^{-r\tau}(F_t[1 - \chi^2(a, b+2, c)] - K\chi^2(c, b, a)) & \text{当 } z < 1 \ e^{-r\tau}(F_t[1 - \chi^2(c, -b, a)] - K\chi^2(a, 2-b, c)) & \text{当 } z > 1 \end{cases} $$
(7.4)

其中 $a = \frac{K^{2(1-\alpha)}}{(1-\alpha)^2\nu}$, $b = \frac{1}{1-\alpha}$, $c = \frac{F_t^{2(1-\alpha)}}{(1-\alpha)^2\nu}$, $\nu = \delta^2\tau$。

使用CEV模型为基于期货价格的欧式看涨期权定价的MATLAB代码如下：

```
function [ call ] = CevFCall(F,K,T,r,sigma,alpha)
% Compute European Call option on future price using CEV Model
% F is future price
% K is vector for options with different strike price on the same day
% Scaling S & K in the next tree line to enable
% APE=@(x) sum(abs(data(:,4)-CevFCall(data(:,7), data(:,1), data(:, 10)/360, data(:,11), x(1),x(2))))
% PPE=@(x) sum(abs(data(:,4)-CevFCall(data(:,7), data(:,1), data(:, 10)/360, data(:,11), x(1),x(2)))./data(:,4))
% SSE=@(x) sum(abs(data(:,4)-CevFCall(data(:,7), data(:,1), data(:, 10)/360, data(:,11), x(1),x(2))).^2)
% [x,fval,exitflag, output] = fminsearch(SSE,[0.27,-1])
% Volatility = blsimpv(Price, Strike, Rate, Time, Value, Limit, Tolerance, Class)
% ctrl+c to stop Matlab when it is busy
KK = K;
F = F./K;
K = ones(size(K));

if (alpha ~= 1)

    v = (sigma^2)*T;
    
    a = K.^(2*(1-alpha))./(v*(1-alpha)^2);
    
    b = ones(size(K)).*(1/(1-alpha));
    
    c = (F.^ (2 *(1-alpha)))./(v*(1-alpha)^2);
    % Multiplying the call price by KK enable us to scale back
    % if (0 < alpha && alpha < 1)
    if (alpha < 1)
        call = KK.*( F.*( ones(size(K)) - ncx2cdf( a,b + 2,c)) - 
        K.*(ncx2cdf(c,b,a))).*exp(-r.*T);
        elseif (alpha > 1)
        call = KK.*( F.*ncx2cdf(c,-b,a) - K.*ncx2cdf(a,2-b,c)).*exp(-r.*T);
        end
    else
        call = 0; % function not defined for alpha < 0 or = 1
    end

end
```

获取CEV模型估计参数的步骤如下：

+   (1) 令 $C_{i,n,t}^F$ 为类别 $i$ 中第 $n$ 个期权合约的市场价格，$\widehat{C_{i,n,t}^F}(\delta_0, \alpha_0)$ 是由CEV模型公式（7.4）使用参数初始值 $\delta = \delta_0$ 和 $\alpha = \alpha_0$ 确定的模型期权价格。对于第 $n$ 个期权：

> $^1$ 当将 $q = r$ 代入 $\nu = \frac{\delta^2}{2(r-q)(\alpha-1)} [e^{2(r-q)(\alpha-1)\tau} - 1]$ 时，
我们可以使用洛必达法则来求得 $\nu$。令 $x = r - q$，
则 $\lim_{x \to 0} \frac{\delta^2 \left[ e^{2x(\alpha-1)\tau} - 1 \right]}{2x(\alpha-1)} = \lim_{x \to 0} \frac{\frac{\partial}{\partial x} \delta^2 \left[ e^{2x(\alpha-1)\tau} - 1 \right]}{\frac{\partial}{\partial x} 2x(\alpha-1)} = \lim_{x \to 0} \frac{(2(\alpha-1)\tau)\delta^2 e^{2x(\alpha-1)\tau}}{2(\alpha-1)} =$
$\lim_{x \to 0} \frac{\tau\delta^2 e^{2x(\alpha-1)\tau}}{1} = \tau\delta^2$。

## 7.3.2 参数估计

对于日期 t 的第 i 类合约，市场价格与模型期权价格之间的差异可以表示为：

$$\varepsilon_{i,n,t}^{\mathrm{F}}=C_{i,n,t}^{\mathrm{F}}-\widehat{C}_{i,n,t}^{\mathrm{F}}\left(\delta_{0}, \alpha_{0}\right)$$

用于寻找CEV模型参数初始值的Matlab代码如下：

```matlab
function STradingTM=cevslpine(TradingTM,TM)
sigma=[0.1:0.05:0.7];
alpha=[-0.5; -0.3; -0.1; 0.1; 0.3; 0.5; 0.7; 0.9];
LA=length(alpha);
LB=length(sigma);

L=length(TradingTM);
Tn=ones(L,1);
Tr=ones(L,1);
y=ones(L,length(alpha),length(sigma));

a=ones(L,1);
b=ones(L,1);
iniError=ones(L,1);
inisigmaplace=ones(L,1);
iniaplhaplace=ones(L,1);
inisigma=ones(L,1);
inialpha=ones(L,1);

for i=1:L
    Tn(i)=Tr(i)+TradingTM(i,1)-1;
    if(i<L) Tr(i+1)=Tn(i)+1; end
end

for k=1:L
    for i=1:LA
        for j=1:LB
            y(k,i,j)= sum(abs(TM(Tr(k):Tn(k),2)-CevFCall(TM(Tr(k):Tn(k),3), TM(Tr(k):Tn(k),1), TM(Tr(k):Tn(k),4)/360.0, TM(Tr(k):Tn(k),5), sigma(j), alpha(i))));
        end
    end
    [~,b]=min(y(k,:,:));
    [iniError(k),inisigmaplace(k)]=min(min(y(k,:,:)));
    inialphaplace(k)=b(inisigmaplace(k));
    inisigma(k)=sigma(inisigmaplace(k));
    inialpha(k)=alpha(inialphaplace(k));
    disp(sprintf('iteration %d contract %d alpha and %d sigma', k, i,j));
end

STradingTM=[TradingTM Tr Tn inisigma inialpha];
end
```

(2) 对于每个日期 t，我们可以通过求解绝对定价误差最小值（minAPE）来获得每组的最优参数：

$$\operatorname{minAPE}_{i, t}=\min _{\delta_{0}, \alpha_{0}} \sum_{n=1}^{N}\left|\varepsilon_{i, n, t}^{\mathrm{F}}\right|$$

其中 N 是时间 t 时第 i 组中期权合约的总数。

(3) 我们使用MATLAB中的优化函数来寻找无约束多变量函数的最小值。函数代码如下：

$$[x, \text { fval }] = fminunc \left(\text { fun }, x_{0}\right)$$

其中 x 是CEV模型的最优参数，fval 是minAPE的局部最小值，fun 是公式(7.4)指定的MATLAB函数，x₀ 是步骤(1)中获得的参数初始点。fminunc函数的算法基于拟牛顿法。MATLAB代码如下：

```matlab
function [ call ] = CevFCalltr(F,K,T,r,sigma,alpha)
% Compute European Call option on future price using CEV Model
% F is future price
% K is vector for options with different strike price on the same day
% Scaling S & K in the next tree line to enable
% APE=@(x) sum(abs(data(:,4)-CevFCall(data(:,7), data(:,1), data(:, 10)/360, data(:,11), x(1),x(2))))
% PPE=@(x) sum(abs(data(:,4)-CevFCall(data(:,7), data(:,1), data(:, 10)/360, data(:,11), x(1),x(2)))./data(:,4))
% SSE=@(x) sum(abs(data(:,4)-CevFCall(data(:,7), data(:,1), data(:, 10)/360, data(:,11), x(1),x(2))).^2)
% [x,fval,exitflag, output] = fminsearch(SSE,[0.27,-1])
% Volatility = blsimpv(Price, Strike, Rate, Time, Value, Limit, Tolerance,
% Class)
% ctrl+c to stop Matlab when it is busy

if (alpha ~= 1)

    v = (sigma^2)*T;

    a = K.^(2*(1-alpha))./(v*(1-alpha)^2);

    b = ones(size(K)).*(1/(1-alpha));

    c = (F.^(2*(1-alpha)))./(v*(1-alpha)^2);
    % Multiplying the call price by KK enable us to scale back
    % if (0 < alpha && alpha < 1)
    if (alpha < 1)
        call = ( F.*(ones(size(K)) - ncx2cdf( a,b + 2,c)) - ...
K.*(ncx2cdf(c,b,a))).*exp(-r.*T);
    elseif (alpha > 1)
        call = ( F.*ncx2cdf(c,-b,a) - K.*ncx2cdf(a,2-b,c)).*exp(-r.*T);
    end
else
    call = 0; % function not defined for alpa < 0 or = 1
end

end

function EstCev=CevIVIA(Ini_id, Ini_ed, STradingTM,TM)

L=Ini_ed-Ini_id+1;
Tr=STradingTM(:,3);
Tn=STradingTM(:,4);
x_1=STradingTM(:,5);
x_2=STradingTM(:,6);

EstCev=ones(L,9);
CIVAPE=ones(L,1);
CIAAPE=ones(L,1);
CErrorAPE=ones(L,1);
CIVPPE=ones(L,1);
CIAPPE=ones(L,1);
CErrorPPE=ones(L,1);
CIVSSE=ones(L,1);
CIASSE=ones(L,1);
CErrorSSE=ones(L,1);

%countforloop=0;

fileID=fopen('EstCev.txt', 'w');
%parfor i=1:L
parfor i=1:L

    Id_global=Ini_id+i-1;
        APE=@(x) sum(abs(TM(Tr(i):Tn(i),2)-CevFCall(TM(Tr(i):Tn(i),3), TM(Tr(i):Tn(i),1), TM(Tr(i):Tn(i),4)/360.0, TM(Tr(i):Tn(i),5), x(1), x(2))));
% [x,fval] =fminsearch(APE, [x0(i), 0.5], options);
% using fmincon will cause error because the warning :Warning: Large-scale (trust region) method does not currently solve this type of problem,
% switching to medium-scale (line search).
% disp(sprintf('fminunc doing %d contract with initial sigma %d and alpha %d sigma', i, x_1(i), x_2(i)));
options = optimset('UseParallel', 'always', 'CompletePoll', 'on', 'Vectorized', 'off', 'TimeLimit', 3600, 'TolFun', 1e-2, 'TolX', 1e-4);
[x,fval] =fminunc(APE, [x_1(i), x_2(i)],options);
disp(sprintf('%d Id_global contract, %d contract local minimum IV is %d and aplha is %d, minAPE is %d with initial sigma %d and alpha %d',Id_global, i, x(1), x(2), fval, x_1(i), x_2(i)));

fprintf(fileID, '%d Id_global contract, %d contract local minimum IV is %d and aplha is %d, minAPE is %d where initial sigma %d and alpha %d',Id_global, i, x(1), x(2), fval, x_1(i), x_2(i));

CIVAPE(i)=x(1);
CIAAPE(i)=x(2);
CErrorAPE(i)=fval;
CErrorPPE(i)=abs(sum((TM(Tr(i):Tn(i),2)-CevFCall(TM(Tr(i):Tn(i),3), TM(Tr(i):Tn(i),1), TM(Tr(i):Tn(i),4)/360.0,TM(Tr(i):Tn(i),5), x(1), x(2)))./TM(Tr(i):Tn(i),2)));
CErrorSSE(i)=sum(abs(TM(Tr(i):Tn(i),2)-CevFCall(TM(Tr(i):Tn(i),3), TM(Tr(i):Tn(i),1), TM(Tr(i):Tn(i),4)/360.0,TM(Tr(i):Tn(i),5), x(1), x(2))).^2);

end
disp(sprintf('farloop is over'));
fclose(fileID);
EstCev=[CIVAPE CIAAPE CErrorAPE CIVPPE CIAPPE CErrorPPE CIVSSE CIASSE CErrorSSE];

%matlabpool close
end
```

数据是2010年1月1日至2013年12月31日期间到期的标普500指数期货期权，在芝加哥商品交易所（CME）交易。$^2$ 使用标普500指数期货期权而非标普500指数期权的原因是为了消除期权与其标的资产之间非同步价格效应（Harvey and Whaley 1991）。期权和期货市场于中部时间（CT）下午3:15收盘，而股票市场于CT下午3点收盘。因此，即使使用正确的期权定价模型，使用收盘期权价格来估计标的股票收益率的波动率也存在问题。除了没有非同步价格问题外，标的资产——标普500指数期货——不需要进行离散股息调整。因此，我们可以减少因不必要的股息调整而产生的定价误差。根据Harvey and Whaley (1991, 1992a, 1992b)的建议，我们选择同步的指数期权价格和指数期货价格进行实证分析。

选择2010年和2011年3月、6月和9月到期的期货期权，是因为它们有超过1年的交易日（超过252个观测值），而其他期权只有大约100个观测值。研究2010年和2011年相同到期月份的期货期权合约，将允许检查隐含波动率特征和随时间的变化，以及不同市场环境的影响。

为了确保隐含波动率的可靠估计，我们使用多个期权交易而非单一合约来估计市场波动率。为了比较Black模型和CEV模型的预测能力，我们使用2010年和2013年到期的所有期货期权来生成隐含波动率曲面。我们根据以下标准排除数据：

- (1) Black模型无法计算隐含波动率。
- (2) 交易量低于10，以排除零星交易。
- (3) 到期时间少于10天，以避免流动性相关偏差。
- (4) 不满足套利限制的报价：如果期权价格大于标普500指数期货与执行价格之差，则排除该期权合约。
- (5) 深度实值/虚值合约，其中标普500指数期货价格与执行价格的比率高于1.2或低于0.8。

无风险利率基于圣路易斯联邦储备银行的1年期国库券。$^3$ 标普500指数期货期权及其标的资产的每日收盘价和交易量可从Datastream获得。

根据这些标准整理数据后，我们仍然有30,364个在2010-2013年期间到期的期货期权观测值。期权价格的时间段是从2009年3月19日到2013年11月5日。

$^2$ 如今，芝加哥商品交易所（CME）、芝加哥期货交易所（CBOT）、纽约商品交易所（NYMEX）和商品交易所（COMEX）已合并，并作为CME集团的指定合约市场（DCM）运营，CME集团是全球领先且最多元化的衍生品市场。CME集团网站：http://www.cmegroup.com/。
$^3$ 圣路易斯联邦储备银行网站：http://research.stlouisfed.org/。

为处理与价内程度（moneyness）和到期时间相关的偏差，我们使用“隐含波动率矩阵”来寻找CEV模型中的合适参数。期权合约根据价内程度和到期时间被分为九类。期权合约根据价内程度水平，基于标的资产价格 S 与执行价格 K 的比率，被分为平值（ATM）、虚值（OTM）或实值（ITM）。如果期权合约的S/K比率在0.95和1.01之间，则属于ATM类别。如果其S/K比率高于1.01（低于0.95），则该期权合约属于ITM（OTM）类别。

根据对ATM和OTM的大量观察，我们将价内程度水平组分为五个等级：比率高于1.01、比率在0.98至1.01之间、比率在0.95至0.98之间、比率在0.90至0.95之间、以及比率低于0.90。按到期日，我们将期权合约分为短期（少于30个交易日）、中期（30至60个交易日之间）和长期（超过60个交易日）。

在图7.1中，我们发现使用Black模型估计的指数期货合约期权的隐含波动率（IV）随价内程度和到期时间的不同而变化。该图显示了标普500指数期货期权的波动率偏斜（或微笑），即隐含波动率随着执行价格（价内程度水平）的增加而下降。

尽管每日隐含波动率表面都在变化，这一特征仍然存在。因此，当我们在CEV模型框架内估计期货期权的隐含波动率时，根据这一特征，我们将未来期权合约基于价内程度和到期时间水平划分成了一个六乘四的矩阵。整个期权样本于2010–2013年到期，包含30,364个观察值。整个期权价格的时间段为2009年3月19日至2013年11月5日。各组的观察值见表7.1。

整个期权价格的时间段为2009年3月19日至2013年11月5日。总观察值为30,364个。各组的时间长度各不相同。长度范围从260（比率低于0.90且到期时间在30天内的组）到1,100（全部样本）。

由于大多数交易集中在到期时间较短的期货期权中，2009年的期权样本估计隐含波动率可能存在显著偏差，因为我们没有收集2009年到期的期货期权。因此，我们仅使用2010年1月1日至2013年11月5日期间的期权价格来估计CEV模型的参数。为了找到全局优化而非局部最小绝对定价误差，适合搜索$\delta_0$和$\alpha_0$的范围分别设置为$\delta_0 \in [0.01, 0.81]$，间隔0.05，以及$\alpha_0 \in [-0.81, 1.39]$，间隔0.1。我们在这些范围内寻找参数值$(\hat{\delta_0}, \hat{\alpha_0})$，使公式(7.5)中的绝对定价误差值最小。然后，我们将这对参数$(\hat{\delta_0}, \hat{\alpha_0})$作为在基于步骤(1)–(3)的估计局部最小minAPE过程中的最优初始估计。CEV模型的初始参数设置见表7.2。

期权价格的样本期为2010年1月1日至2013年11月5日。在估计CEV模型初始参数的过程中，标普500指数期货的波动率等于$\delta_0S^{2\alpha_0-1}$。

![图 7.1 Black模型中的隐含波动率](img/2631152e20bb00adcf47c6dc0a608814_193_0.png)

## 表 7.1 各组总观察值和每日观察值

| 到期时间 (TM) | TM < 30 |  | 30 ≤ TM ≤ 60 |  | TM > 60 |  | 所有TM |  |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 价内程度 (S/K比率) | 每日观察值 | 总观察值 | 每日观察值 | 总观察值 | 每日观察值 | 总观察值 | 每日观察值 | 总观察值 |
| S/K比率 > 1.01 | 1.91 | 844 | 1.64 | 499 | 1.53 | 462 | 2.61 | 1,805 |
| 0.98 ≤ S/K比率 ≤ 1.01 | 4.26 | 3,217 | 2.58 | 1,963 | 2.04 | 1,282 | 6.53 | 6,462 |
| 0.95 ≤ S/K比率 < 0.98 | 5.37 | 4,031 | 3.97 | 3,440 | 2.58 | 1,957 | 9.32 | 9,428 |
| 0.9 ≤ S/K比率 < 0.95 | 4.26 | 3,194 | 4.37 | 3,825 | 3.27 | 2,843 | 9.71 | 9,862 |
| S/K比率 < 0.9 | 2.84 | 764 | 2.68 | 798 | 2.37 | 1,244 | 4.42 | 2,806 |
| 所有比率 | 12.59 | 12,050 | 10.78 | 10,526 | 7.45 | 7,788 | 27.62 | 30,364 |

## 表 7.2 CEV模型的初始参数设置

| 到期时间 (TM) | TM < 30 |  | 30 ≤ TM ≤ 60 |  | TM > 60 |  | 所有TM |  |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 价内程度 (S/K比率) | α₀ | δ₀ | α₀ | δ₀ | α₀ | δ₀ | α₀ | δ₀ |
| S/K比率 > 1.01 | 0.677 | 0.400 | 0.690 | 0.433 | 0.814 | 0.448 | 0.692 | 0.429 |
| 0.98 ≤ S/K比率 ≤ 1.01 | 0.602 | 0.333 | 0.659 | 0.373 | 0.567 | 0.361 | 0.647 | 0.345 |
| 0.95 ≤ S/K比率 < 0.98 | 0.513 | 0.331 | 0.555 | 0.321 | 0.545 | 0.349 | 0.586 | 0.343 |
| 0.9 ≤ S/K比率 < 0.95 | 0.502 | 0.344 | 0.538 | 0.332 | 0.547 | 0.318 | 0.578 | 0.321 |
| S/K比率 < 0.9 | 0.777 | 0.457 | 0.526 | 0.468 | 0.726 | 0.423 | 0.709 | 0.423 |
| 所有比率 | 0.854 | 0.517 | 0.846 | 0.512 | 0.847 | 0.534 | 0.835 | 0.504 |

在表7.2中，平均sigma几乎相同，而每个组或整个样本的平均alpha值都小于一。这一证据表明，CEV模型的alpha可以捕捉图7.1所示的标普500指数期货价格与其波动率之间的负相关关系。标普500指数期货价格的瞬时波动率等于$\delta_0S^{\alpha_0-1}$，其中S是标普500指数期货价格，$\delta_0$和$\alpha_0$是CEV模型中的参数。表7.2中的估计参数在不同到期时间水平上相似，但在不同价内程度水平上波动较大。

由于实施和计算成本，我们选取2012年1月至2013年11月的子期间来分析CEV模型的表现。表7.3中展示了各组的总观察值数量和交易日长度。表7.2中的估计参数在不同到期时间水平上相似，但在不同价内程度水平上波动较大。因此，我们研究了除表7.3底部行以外的所有组的表现。模型的表现可以通过隐含波动率图表或平均绝对定价误差（AveAPE）来衡量。隐含波动率图表应在不同价内程度水平和到期时间上保持平坦。我们使用类似Bakshi等人（1997）和Chen等人（2009）使用的子样本来检验隐含波动率在不同价内程度-到期时间类别间的一致性。使用2012年1月至2013年5月的子样本数据检验样本内拟合度，表7.4计算了CEV模型和Black模型的平均每日隐含波动率以及CEV模型的平均alpha。拟合性能见表7.5。两个模型的隐含波动率图表见图7.2。在表7.4中，我们通过一个更高效的程序估计了CEV模型的最优参数。在这个高效程序中，我们对执行价格和期货价格进行了缩放以加速程序，其中CEV模型的隐含波动率等于$\delta(\text{ratio}^{\alpha-1})$，ratio是价内程度水平，$\delta$和$\alpha$是程序的最优参数，而非公式(7.4)中CEV模型的参数。在表7.5中，我们发现CEV模型在实值组表现良好。

期权价格的子样本期为2012年1月1日至2013年11月5日。总观察值为13,434个。各组的时间长度各不相同。长度范围从47（比率低于0.90且到期时间在30天内的组）到1,100（全部样本）。每日观察值范围从1到30。

图7.2显示了由CEV和Black模型计算的隐含波动率。尽管它们在每组的隐含波动率图表相似，但导致波动率微笑的原因完全不同。在Black模型中，常数波动率设定是错误指定的。图7.2b中Black模型的波动率参数随价内程度和到期时间水平而变化，而CEV模型中的隐含波动率是标的价格和方差弹性（alpha参数）的函数。因此，我们可以想象，由于CEV模型中隐含波动率的显式函数，其预测能力将优于Black模型。我们可以使用alpha来衡量期权价格与其标的资产之间关系的敏感性。例如，在图7.2c中，临近到期日的实值期货期权，其期货价格与波动率之间存在显著的负相关关系。

期权价格的样本内期间为2012年1月1日至2013年5月30日。在样本内估计过程中，标普500指数期货的CEV隐含波动率

## 表 7.3 各组总观察数和交易日数

| 到期时间 (TM) | TM < 30 | | 30 ≤ TM ≤ 60 | | TM > 60 | | 所有TM | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 价内程度 (S/K比率) | 天数 | 总观察值 | 天数 | 总观察值 | 天数 | 总观察值 | 天数 | 总观察值 |
| S/K比率 > 1.01 | 172 | 272 | 104 | 163 | 81 | 122 | 249 | 557 |
| 0.98 ≤ S/K比率 ≤ 1.01 | 377 | 1,695 | 354 | 984 | 268 | 592 | 448 | 3,271 |
| 0.95 ≤ S/K比率 < 0.98 | 362 | 1,958 | 405 | 1,828 | 349 | 1,074 | 457 | 4,860 |
| 0.9 ≤ S/K比率 < 0.95 | 315 | 919 | 380 | 1,399 | 375 | 1,318 | 440 | 3,636 |
| S/K比率 < 0.9 | 32 | 35 | 40 | 73 | 105 | 173 | 134 | 281 |
| 所有比率 | 441 | 4,879 | 440 | 4,447 | 418 | 3,279 | 461 | 12,605 |

## 表 7.4 样本内平均每日参数

| 到期时间 (TM) | TM < 30 | | | | 30 ≤ TM ≤ 60 | | | | TM > 60 | | | | 所有TM | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 价内程度 (S/K比率) | CEV | | | Black | CEV | | | Black | CEV | | | Black | CEV | | | Black |
| 参数 | α | δ | IV | IV | α | δ | IV | IV | α | δ | IV | IV | α | δ | IV | IV |
| S/K比率 > 1.01 | 0.29 | 0.19 | 0.188 | 0.200 | 0.14 | 0.18 | 0.183 | 0.181 | 0.29 | 0.21 | 0.204 | 0.196 | 0.25 | 0.19 | 0.1890 | 0.1882 |
| 0.98 ≤ S/K比率 ≤ 1.01 | 0.34 | 0.16 | 0.162 | 0.1556 | 0.30 | 0.16 | 0.154 | 0.147 | 0.14 | 0.16 | 0.155 | 0.155 | 0.39 | 0.17 | 0.151 | 0.150 |
| 0.95 ≤ S/K比率 < 0.98 | 0.22 | 0.13 | 0.137 | 0.135 | 0.30 | 0.13 | 0.134 | 0.131 | 0.24 | 0.14 | 0.141 | 0.139 | 0.37 | 0.14 | 0.136 | 0.132 |
| 0.9 ≤ S/K比率 < 0.95 | 0.05 | 0.15 | 0.159 | 0.152 | 0.25 | 0.13 | 0.133 | 0.128 | 0.26 | 0.14 | 0.136 | 0.131 | 0.38 | 0.14 | 0.135 | 0.129 |
| S/K比率 < 0.9 | −0.23 | 0.22 | 0.252 | 0.243 | −1.67 | 0.14 | 0.193 | 0.159 | 0.25 | 0.15 | 0.145 | 0.142 | 0.23 | 0.15 | 0.157 | 0.152 |

## 表 7.5 样本内拟合的AveAPE表现

| 到期时间 (TM) | TM < 30 | | | 30 ≤ TM ≤ 60 | | | TM > 60 | | | 所有TM | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 价内程度 (S/K比率) | CEV | Black | 观察值 | CEV | Black | 观察值 | CEV | Black | 观察值 | CEV | Black | 观察值 |
| S/K比率 > 1.01 | 1.65 | 1.88 | 202 | 1.81 | 1.77 | 142 | 5.10 | 5.08 | 115 | 5.80 | 6.51 | 459 |
| 0.98 ≤ S/K比率 ≤ 1.01 | 6.63 | 7.02 | 1,290 | 4.00 | 4.28 | 801 | 4.59 | 4.53 | 529 | 18.54 | 18.90 | 2,620 |
| 0.95 ≤ S/K比率 < 0.98 | 2.38 | 2.34 | 1,560 | 4.25 | 4.14 | 1,469 | 3.96 | 3.89 | 913 | 14.25 | 14.15 | 3,942 |
| 0.9 ≤ S/K比率 < 0.95 | 0.69 | 0.68 | 710 | 1.44 | 1.43 | 1,094 | 3.68 | 3.62 | 1,131 | 7.08 | 7.10 | 2,935 |
| S/K比率 < 0.9 | 0.01 | 0.01 | 33 | 0.13 | 0.18 | 72 | 0.61 | 0.60 | 171 | 0.69 | 0.68 | 276 |

## 7 估算隐含方差的七种替代方法

图 7.2 隐含波动率与CEV alpha关系图

![](img/2631152e20bb00adcf47c6dc0a608814_196_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_196_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_196_2.png)

(CEV IV) 根据公式 δ(S /K ratio )α−1 来计算，以降低计算成本。寻找 CEV IV 和 Black IV 的优化设置基于相同标准。

期权价格的样本内区间为2012年1月1日至2013年5月30日。我们使用前一日的估计参数作为当日模型的输入变量。然后，通过Black或CEV模型计算的理论期权价格可以计算理论价格与市场价格的偏差。因此，我们可以计算两个模型的平均绝对定价误差（AveAPE）。模型的AveAPE值越低，其定价预测能力越强。

CEV模型表现更好可能是由过拟合问题导致的，这会损害CEV模型的预测能力。因此，我们使用2013年6月至2013年11月的样本外数据来比较Black和CEV模型的预测能力。样本外数据的定价误差见表7.6。

| 到期时间(TM) | TM < 30 |  | 30 ≤ TM ≤ 60 |  | TM > 60 |  | 所有TM |  |
|----------------------|---------|---------|--------------|---------|---------|---------|---------|---------|
| 价内程度 (S/K 比率)| CEV     | Black   | CEV          | Black   | CEV     | Black   | CEV     | Black   |
| S/K ratio > 1.01     | 3.22    | 3.62    | 3.38         | 4.94    | 8.96    | 13.86   | 4.25    | 5.47    |
| 0.98 ≤ S/K ratio ≤ 1.01 | 2.21 | 2.35 | 2.63 | 2.53 | 3.47 | 3.56 | 2.72 | 2.75 |
| 0.95 ≤ S/K ratio < 0.98 | 0.88 | 1.04 | 1.42 | 1.46 | 1.97 | 1.95 | 1.44 | 1.45 |
| 0.9 ≤ S/K ratio < 0.95 | 0.34 | 0.53 | 0.61 | 0.62 | 1.40 | 1.40 | 0.88 | 0.90 |
| S/K ratio < 0.9      | 0.23    | 0.79    | 0.25         | 0.30    | 1.28    | 1.27    | 1.03    | 1.66    |

我们在此发现，CEV模型可以比Black模型更精确地预测标普500指数期货期权。基于其在样本内和样本外数据上均表现更优，我们主张CEV模型比Black模型能更精确地描述标普500指数期货期权。

关于生成隐含波动率曲面以捕捉对未来期权市场的整体预测，CEV模型比Black模型是更好的选择，因为它不仅捕捉了指数期货期权的偏度和峰度效应，而且比其他跳跃-扩散随机波动率模型的计算成本更低。

总而言之，我们证明了CEV模型在样本内拟合度或样本外预测方面均优于Black模型。CEV模型的设置更合理地刻画了标普500指数期货价格与其波动率之间的负相关关系。CEV模型中的方差弹性参数捕捉了这一特征的水平。我们实证结果中的CEV模型的稳定波动率参数表明，指数期货的瞬时波动率主要由当前期货价格和方差弹性参数的水平决定。

## 参考文献

Bakshi, G, C Cao and Z Chen. 1997. “Empirical performance of alternative optionpricing models.” Journal of Finance, 52, 2003–2049.
Beckers, S. 1980. “The constant elasticity of variance model and its implicationsfor option pricing.” Journal of Finance, 35, 661–673.
Black, Fischer, and Myron Scholes. “The pricing of options and corporate liabilities.” Journal of political economy 81.3 (1973): 637–654.
Chen, R.,C.F. Lee. and H. Lee. 2009. “Empirical performance of the constant elasticity variance option pricing model.” Review of Pacific Basin Financial Markets and Policies, 12(2), 177–217.
Cox, J. C. 1975. “Notes on option pricing I: constant elasticity of variance diffusions.” Working paper, Stanford University.
Cox, J. C. and S. A. Ross. 1976. “The valuation of options for alternative stochastic processes.” Journal of Financial Economics 3, 145–166.
Corrado, Charles J., and Thomas W. Miller Jr. “A note on a simple, accurate formula to compute implied standard deviations.” Journal of Banking & Finance 20.3 (1996): 595–603.
Merton, Robert C. “Theory of rational option pricing.” The Bell Journal of economics and management science (1973): 141–183.
Harvey, C. R. and R. E. Whaley. 1991. “S&P 100 index option volatility,” Journal of Finance, 46, 1551–1561.
Harvey, C. R. and R. E. Whaley. 1992a. “Market volatility prediction and the efficiency of the S&P 100 index option market.” Journal of Financial Economics, 31, 43–73.
Harvey, C. R. and R. E. Whaley. 1992b. “Dividends and S&P 100 index option valuation.” Journal of Futures Market, 12, 123–137.
Jackwerth, JC and M Rubinstein. 2001. “Recovering stochastic processes fromoption prices.” Working paper, London Business School.
Larguinho M., J.C.Dias, and C.A. Braumann. 2013. “On the computation of option prices and Greeks under the CEV model.” Quantitative Finance, 13(6), 907–917.
Lee, C.F., T. Wu and R. Chen. 2004. “The constant elasticity of variance models:New evidence from S&P 500 index options.” Review of Pacific Basin Financial Markets and Policies, 7(2), 173–190.
Lee, Cheng Few, and John C. Lee, eds. Handbook Of Financial Econometrics, Mathematics, Statistics, And Machine Learning (In 4 Volumes). World Scientific, 2020.
MacBeth, JD and LJ Merville. 1980. “Tests of the Black-Scholes and Cox Calloption valuation models.” Journal of Finance, 35, 285–301.
Pun C. S. and H.Y. Wong. 2013. “CEV asymptotics of American options.” Journal of Mathematical Analysis and Applications, 403 (2), 451–463.
Singh, V.K. and N. Ahmad. 2011. “Forecasting performance of constant elasticity of variance model: empirical evidence from India.” International Journal of Applied Economics and Finance, 5, 87–96.

## 希腊字母与投资组合保险

## 8

### 8.1 引言

在第26章中，我们讨论了看涨期权价值如何受每股股价、每股执行价格、期权合同期、无风险利率以及股票收益率波动性的影响。本章，我们将从数学上分析这些关系。其中部分数学关系被金融专业人士称为“希腊字母”。这里，我们专门推导非付息股票和付息股票的看涨（看跌）期权的希腊字母。将提供一些例子来解释这些希腊字母的应用。第8.1至8.5节分别讨论了delta、theta、gamma、vega和rho的公式、Excel函数及应用。第8.6节推导了股票期权价格对其执行价格的偏导数。第8.7节描述了delta、theta和gamma之间的关系及其在delta中性投资组合中的含义。第8.8节展示了一个投资组合保险的例子。最后，在第8.9节，我们对本章进行总结。

### 8.2 Delta

期权的delta（Δ）定义为期权价格相对于标的资产价格变化的比率：

$$\Delta = \frac{\partial \Pi}{\partial S}$$

其中 Π 是期权价格，S 是标的资产价格。接下来我们展示各类股票期权的delta推导过程。

#### 8.2.1 不同种类股票期权的Delta公式

根据Black和Scholes期权定价模型，我们知道非付息股票看涨期权的价格可以写为

$$C_t = S_t N(d_1) - X e^{-r\tau} N(d_2)$$

而非付息股票看跌期权的价格可以写为

$$P_t = X e^{-r\tau} N(-d_2) - S_t N(-d_1)$$

其中

$$d_1 = \frac{\ln\left(\frac{S_t}{X}\right) + \left(r + \frac{\sigma^2}{2}\right)\tau}{\sigma_s \sqrt{\tau}}$$

$$d_2 = \frac{\ln\left(\frac{S_t}{X}\right) + \left(r - \frac{\sigma^2}{2}\right)\tau}{\sigma_s \sqrt{\tau}} = d_1 - \sigma_s \sqrt{\tau}$$

$$\tau = T - t$$

$N(\cdot)$ 是标准正态分布的累积密度函数。

对于一个不支付股息的欧式看涨期权，delta可以表示为

$$ \Delta = N(d_1) $$

对于一个不支付股息的欧式看跌期权，delta可以表示为

$$ \Delta = N(d_1) - 1 $$

如果标的资产是支付股息的股票，股息率为q，Black和Scholes用于计算支付股息股票的欧式看涨期权和看跌期权价格的公式为

$$ C_t = S_t e^{-q\tau}N(d_1) - Xe^{-r\tau}N(d_2), $$

和

$$ P_t = Xe^{-r\tau}N(-d_2) - S_t e^{-q\tau}N(-d_1), $$

其中

$$ d_1 = \frac{\ln\left(\frac{S}{X}\right) + \left(r - q + \frac{\sigma_s^2}{2}\right)\tau}{\sigma_s \sqrt{\tau}} $$

$$ d_2 = \frac{\ln\left(\frac{S}{X}\right) + \left(r - q - \frac{\sigma_s^2}{2}\right)\tau}{\sigma_s \sqrt{\tau}} = d_1 - \sigma_s \sqrt{\tau}, $$

对于一个支付股息股票的欧式看涨期权，delta可以表示为

$$ \Delta = e^{-q\tau}N(d_1). $$

对于一个支付股息股票的欧式看跌期权，delta可以表示为

$$ \Delta = e^{-q\tau}[N(d_1) - 1]. $$

### 8.2.2 欧式看涨期权Delta的Excel函数

我们可以编写一个函数来计算看涨期权的delta。下面是VBA函数。

```
' BS 看涨期权 Delta
Function BSCallDelta(S, X, r, q, T, sigma)
    Dim d1, Nd1
    d1 = (Log(S / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    Nd1 = Application.NormSDist(d1)
    BSCallDelta = Exp(-q * T) * Nd1
End Function
```

有了这个函数，我们可以在Excel中使用它来计算delta。

![](img/2631152e20bb00adcf47c6dc0a608814_200_0.png)

单元格E3中看涨期权delta的公式是

= BSCallDelta(B3, B4, B5, B6, B8, B7)

通过计算delta比率，向客户出售期权的金融机构可以建立一个delta中性头寸来对冲标的资产价格变化的风险。假设当前股价为100美元，股票的看涨期权价格为10美元，当前看涨期权的delta为0.4。一家金融机构向其客户出售了10份看涨期权，因此客户有权在到期时购买1,000股。为了构建一个delta对冲头寸，该金融机构应购买0.4 × 1,000 = 400股股票。如果股价上涨1美元，期权价格将上涨0.40美元。在这种情况下，该金融机构拥有

### 8.2.3 Delta的应用

图8.1显示了看涨期权价格与其标的资产价格之间的关系。该看涨期权的delta是A点处对应于标的资产当前价格的直线的斜率。

![](img/2631152e20bb00adcf47c6dc0a608814_200_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_201_0.png)

图 8.2 Delta对冲的变化

在股票头寸上获得400美元（1美元 × 400股）的收益，并在期权头寸上损失400美元（0.40美元 × 1,000股）。该金融机构的总收益为零。另一方面，如果股价下跌1美元，期权价格将下跌0.40美元。该金融机构的总收益也为零。

然而，期权价格与股票价格之间的关系不是线性的，因此delta随不同的股票价格而变化。如果投资者希望保持其投资组合delta中性，他应该定期调整其对冲比率。他调整得越频繁，delta对冲效果越好。

图8.2展示了delta变化对delta对冲的影响。如果标的股票的价格等于20美元，那么仅使用delta作为风险度量的投资者会认为其投资组合没有风险。但是，随着标的股票价格的上涨或下跌，delta也会变化，因此他必须使用不同的delta对冲。Delta度量可以与其他风险度量相结合以产生更好的风险度量。我们将在接下来的章节中进一步讨论。

### 8.3 Theta

期权的Theta，Θ，定义为期权价格相对于时间流逝的变化率：

$$\Theta = \frac{\partial \Pi}{\partial t}$$

其中Π是期权价格，t是时间流逝。

如果τ = T - t，Theta (Θ) 也可以定义为负一期权价格相对于到期时间的变化率的乘积。这种转换的推导是简单直接的：

$$\Theta = \frac{\partial \Pi}{\partial t} = \frac{\partial \Pi}{\partial \tau} \frac{\partial \tau}{\partial t} = (-1) \frac{\partial \Pi}{\partial \tau},$$

其中τ = T - t是到期时间。对于各种股票期权的theta推导，我们使用到期时间的负偏微分定义。

### 8.3.1 不同种类股票期权Theta的公式

对于一个不支付股息的欧式看涨期权，theta可以写成

$$\Theta = -\frac{S_t \sigma_s}{2 \sqrt{\tau}} \cdot N'(d_1) - rX \cdot e^{-r \tau} N(d_2).$$

对于一个不支付股息的欧式看跌期权，theta可以表示为

$$\Theta = -\frac{S_t \sigma_s}{2 \sqrt{\tau}} \cdot N'(d_1) + rX \cdot e^{-r \tau} N(-d_2).$$

对于一个支付股息股票的欧式看涨期权，theta可以表示为

$$\Theta = q \cdot S_t e^{-q \tau} N(d_1) - \frac{S_t e^{-q \tau} \sigma_s}{2 \sqrt{\tau}} \cdot N'(d_1) - rX \cdot e^{-r \tau} N(d_2).$$

对于一个支付股息股票的欧式看跌期权，theta可以表示为

$$\Theta = rX \cdot e^{-r \tau} N(-d_2) - q S_t e^{-q \tau} N(-d_1) - \frac{S_t e^{-q \tau} \sigma_s}{2 \sqrt{\tau}} \cdot N'(d_1).$$

### 8.3.2 欧式看涨期权Theta的Excel函数

我们也可以编写一个函数来计算theta。VBA函数可以写成如下形式。

```
' BS 看涨期权 Theta
Function BSCallTheta(S, X, r, q, T, sigma)
    Dim d1, d2, Nd1, Ndash1
    d1 = (Log(S / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    d2 = d1 - sigma * Sqr(T)
    Nd1 = Application.NormSDist(d1)
    Ndash1 = (1 / Sqr(2 * Application.Pi)) * Exp(-d1 ^ 2 / 2)
    BSCallTheta = q * Exp(-q * T) * S * Ndash1 - S * Ndash1 * sigma * Exp(-q * T) / (2 * Sqr(T)) - r * Exp(-r * T) * X * Nd2
End Function
```

使用这个函数，我们可以计算看涨期权的theta值。

![](img/2631152e20bb00adcf47c6dc0a608814_202_0.png)

单元格E4中期权看涨期权的theta函数是 = BSCallTheta(B3,B4,B5,B6,B8,B7)

### 8.3.3 Theta的应用

期权的价值是时间价值和股票价值的组合。随着时间的流逝，期权的时间价值会减少。因此，期权价格相对于时间流逝的变化率，即theta，通常为负。

因为期权的时间流逝是确定的，所以我们不需要建立一个theta对冲组合来对抗时间流逝的影响。然而，我们仍然将theta视为一个有用的参数，因为它是delta中性组合中gamma的代理。具体细节，我们将在后续章节中讨论。

### 8.4 Gamma

期权的Gamma，Γ，定义为delta相对于标的资产价格变化率的变化率：

$$\Gamma = \frac{\partial \Delta}{\partial S} = \frac{\partial^2 \Pi}{\partial S^2},$$

其中Π是期权价格，S是标的资产价格。

对于一个不支付股息的欧式看跌期权，gamma可以表示为

$$\Gamma = \frac{1}{S_t \sigma_s \sqrt{\tau}} N'(d_1).$$

因为期权与标的资产的关系不是线性的，delta对冲策略仅在标的资产价格变动较小时有用。一旦标的资产价格变动范围变大，gamma对冲就是必要的。接下来我们展示各种股票期权的gamma推导。

对于一个支付股息股票的欧式看涨期权，gamma可以表示为

$$\Gamma = \frac{e^{q\tau}}{S_t \sigma_s \sqrt{\tau}} N'(d_1).$$

### 8.4.1 不同种类股票期权Gamma的公式

对于一个支付股息股票的欧式看跌期权，gamma可以表示为

$$\Gamma = \frac{e^{-q\tau}}{S_t \sigma_s \sqrt{\tau}} N'(d_1).$$

对于一个不支付股息的欧式看涨期权，gamma可以表示为

$$\Gamma = \frac{1}{S_t \sigma_s \sqrt{\tau}} N'(d_1).$$

### 8.4.2 欧式看涨期权Gamma的Excel函数

此外，我们可以编写代码来计算看涨期权的gamma。以下是计算gamma的VBA函数。

```
' BS 看涨期权 Gamma
Function BSCallGamma(S, X, r, q, T, sigma)
    Dim d1, Ndash1
    d1 = (Log(S / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    Ndash1 = (1 / Sqr(2 * Application.Pi)) * Exp(-d1 ^ 2 / 2)
    BSCallGamma = Exp(-q * T) * Ndash1 / (S * sigma * Sqr(T))
End Function
```我们可以使用Excel电子表格中的函数来计算伽马。

| A | B | C | D | E |
|---|---|---|---|---|
| 1 | 布莱克-斯科尔斯定价公式计算：希腊字母 | | | |
| 2 | | | 看涨期权的希腊字母 | |
| 3 | S（当前股票价格）= | 65 | Delta（德尔塔）= | 0.8207 |
| 4 | X（期权执行价格）= | 58 | Theta（西塔）= | -7.3349 |
| 5 | r（无风险利率）= | 0.05 | Gamma（伽马）= | 0.0268 |
| 6 | q（股息收益率）= | 0 | Vega（维伽）= | 8.5077 |
| 7 | σ（股票波动率）= | 0.3 | Rho（罗）= | 11.1515 |
| 8 | T-t（期权到期日 - 当前时间）= | 0.25 | | |
| 9 | d1= | 0.9180 | | |
| 10 | d2= | 0.7680 | | |
| 11 | | | BS函数值 | |
| 12 | c（购买一股的欧式看涨期权价值）= | 8.74 | 8.74 | |
| 13 | p（出售一股的欧式看跌期权价值）= | 1.02 | | |
| 14 | | | | |

单元格E5中计算欧式看涨期权伽马的函数是

`= BSCallGamma(B3, B4, B5, B6, B8, B7).`

如果只考虑前三项，其近似表达式为

$$V(S) - V(S_0) \approx \frac{\partial V(S_0)}{\partial S} (S - S_0) + \frac{1}{2!} \frac{\partial^2 V(S_0)}{\partial S^2} (S - S_0)^2$$
$$\approx \Delta(S - S_0) + \frac{1}{2}\Gamma(S - S_0)^2$$

## 8.4.3 伽马的应用

人们可以结合使用德尔塔和伽马，来计算由于标的股票价格变化而引起的期权价值变化。这个变化可以通过以下关系式进行近似：

$$\text{期权价值变化} \approx \Delta \times \text{股票价格变化} + \frac{1}{2} \times \Gamma \times (\text{股票价格变化})^2.$$

从上述关系可以看出，伽马修正了期权价值不是标的股票价格线性函数这一事实。这个近似值源于在初始股票价格附近的泰勒级数展开。如果令 \(V\) 表示期权价值，\(S\) 表示股票价格，\(S_0\) 表示初始股票价格，那么围绕 \(S_0\) 的泰勒级数展开如下：

$$V(S) \approx V(S_0) + \frac{\partial V(S_0)}{\partial S} (S - S_0) + \frac{1}{2!} \frac{\partial^2 V(S_0)}{\partial S^2} (S - S_0)^2$$
$$+ \cdots + \frac{1}{n!} \frac{\partial^n V(S_0)}{\partial S^n} (S - S_0)^n$$
$$\approx V(S_0) + \frac{\partial V(S_0)}{\partial S} (S - S_0) + \frac{1}{2!} \frac{\partial^2 V(S_0)}{\partial S^2} (S - S_0)^2 + o(S)$$

例如，如果一个期权组合的德尔塔为10,000，伽马为5,000，当股票价格从35美元跌至34美元时，组合价值的变化大约为

$$\text{组合价值变化} \approx (\$10000) \times (\$34 - \$35) + \frac{1}{2}$$
$$\times (\$5000) \times (\$34 - \$35)^2$$
$$\approx -\$7500$$

上述分析也可用于衡量利率相关资产或投资组合对利率变化的价格敏感度。在此，我们引入 *修正久期* 和 *凸度* 作为对应于上述德尔塔和伽马的风险度量。修正久期衡量资产或投资组合价值因利率百分比变化而产生的百分比变化。

$$\text{修正久期} = \left( \frac{\text{价格变化}}{\text{利率变化}} \right) / \text{价格}$$
$$= -\Delta / P$$

使用修正久期。
投资组合价值变化 = Δ × 利率变化
= (−久期 × P)
× 利率变化,
为 −2,400。为了使投资组合实现德尔塔中性和伽马中性，我们应在原始组合中增加一个2,400/1.2 = 2,000股的多头头寸和一个2,000 × 0.7 = 1,400股的空头头寸。

我们可以计算投资组合的价值变化。上述关系对应于之前对德尔塔度量的讨论。我们想知道在给定利率变化的情况下，投资组合的价格如何变化。与德尔塔类似，修正久期只显示了价值变化的一阶近似。为了考虑利率与投资组合价值之间的非线性关系，我们需要一个类似于之前伽马度量的二阶近似，这就是凸度度量。凸度是利率伽马除以价格，如下所示：

## 8.5 维伽

期权的维伽，v，被定义为期权价格相对于标的资产波动率的变化率：

凸度 = Γ/P,

v = ∂Π / ∂σ

该度量捕捉了因利率变化而引起的价格变化中的非线性部分。结合使用修正久期和凸度，使我们能够像之前的讨论一样，对价格变化进行一阶和二阶近似。

其中 Π 是期权价格，σ 是股票价格的波动率。接下来，我们展示不同种类股票期权的维伽推导过程。

投资组合价值变化 ≈ −久期 × P × (利率变化)
+ 1/2 × 凸度 × P × (利率变化)²

### 8.5.1 不同种类股票期权的维伽公式

因此，(−久期 × P) 和 (凸度 × P) 分别类似于之前讨论中的德尔塔和伽马度量。这表明这些希腊字母也可用于衡量利率相关资产或投资组合中的风险。

对于非付息股票的欧式看涨期权，维伽可以表示为

v = S_t √τ · N'(d_1).

接下来，我们讨论如何使投资组合实现伽马中性。假设一个德尔塔中性投资组合的伽马为 Γ，该组合中期权的伽马为 Γ_o，ω_o 是添加到德尔塔中性组合中的期权数量。那么，这个新组合的伽马为

对于非付息股票的欧式看跌期权，维伽可以表示为

v = S_t √τ · N'(d_1).

ω_o Γ_o + Γ.

对于付息股票的欧式看涨期权，维伽可以表示为

v = S_t e^{-qτ} √τ · N'(d_1).

为了实现伽马中性组合，我们应该交易 ω_o* = −Γ/Γ_o 份期权。由于期权头寸发生了变化，新组合将不再是德尔塔中性的。我们需要调整标的资产头寸以维持德尔塔中性。

对于付息股票的欧式看跌期权，维伽可以表示为

v = S_t e^{-qτ} √τ · N'(d_1).

例如，某个特定看涨期权的德尔塔和伽马分别为0.7和1.2。一个德尔塔中性组合的伽马为

### 8.5.2 欧式看涨期权的维伽Excel函数

我们可以编写一个函数来计算维伽。下面是欧式看涨期权维伽的VBA函数。

```vba
' BS看涨期权维伽
Function BSCallVega(S, X, r, q, T, sigma)
    Dim d1, Ndash1
    d1 = (Log(S / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    Ndash1 = (1 / Sqr(2 * Application.Pi)) * Exp(-d1 ^ 2 / 2)
    BSCallVega = Exp(-q * T) * S * Sqr(T) * Ndash1
End Function
```

使用这个函数，我们可以计算Excel电子表格中期权的维伽。

![](img/2631152e20bb00adcf47c6dc0a608814_206_0.png)

单元格E5中计算欧式看涨期权维伽的函数是

$$= \text{BSCallVega}(B3,B4,B5,B6,B8,B7)$$

### 8.5.3 维伽的应用

假设一个德尔塔中性和伽马中性组合的维伽为 v，某个特定期权的维伽为 v_o。与伽马类似，我们可以通过持有 -v/v_o 份期权头寸来创建一个维伽中性组合。为了维持德尔塔中性，我们应该调整标的资产头寸。然而，当我们调整期权头寸时，新组合将不再是伽马中性的。通常，只包含一种期权的投资组合无法同时保持伽马中性和维伽中性。如果我们希望一个组合同时实现伽马中性和维伽中性，我们的投资组合中应至少包含两种基于相同标的资产的期权。

例如，一个德尔塔中性和伽马中性的组合包含期权A、期权B和标的资产。该组合的伽马和维伽分别为 −3,200 和 −2,500。期权A的德尔塔为0.3，伽马为1.2，维伽为1.5。期权B的德尔塔为0.4，伽马为1.6，维伽为0.8。当向原始组合添加 ω_A 份期权A和 ω_B 份期权B时，新组合将同时实现伽马中性和维伽中性。

$$\text{伽马中性： } -3200 + 1.2\omega_{\text{A}} + 1.6\omega_{\text{B}} = 0.$$

$$\text{维伽中性： } -2500 + 1.5 \omega_{\text{A}} + 0.8\omega_{\text{B}} = 0.$$

从上述两个方程，我们可以得到解 ω_A = 1000 和 ω_B = 1250。新组合的德尔塔为 1000 × 0.3 + 1250 × 0.4 = 800。为了维持## 8.6 Rho

期权的rho定义为期权价格相对于利率的变化率：

$$\rho = \frac{\partial \Pi}{\partial r}$$

其中$\Pi$为期权价格，$r$为利率。普通股票看涨期权的rho应为正值，因为更高的利率会降低执行价格的现值，进而增加看涨期权的价值。同理，根据相同推理，普通看跌期权的rho应为负值。下面我们展示各类股票期权rho的推导过程。

### 8.6.1 不同类型股票期权的Rho公式

对于不支付股息的股票欧式看涨期权，rho可表示为

$$\rho = X\tau \cdot e^{-r\tau}N(d_2)$$

对于不支付股息的股票欧式看跌期权，rho可表示为

$$\rho = -X\tau \cdot e^{-r\tau}N(-d_2)$$

对于支付股息的股票欧式看涨期权，rho可表示为

$$\rho = X\tau \cdot e^{-r\tau}N(d_2)$$

对于支付股息的股票欧式看跌期权，rho可表示为

$$\rho = -X\tau \cdot e^{-r\tau}N(-d_2)$$

### 8.6.2 欧式看涨期权Rho的Excel函数

我们可以编写一个函数来计算rho。以下是用于计算欧式看涨期权rho的VBA函数。

```
'    BS看涨期权Rho
Function BSCallRho(S, X, r, q, T, sigma)
    Dim d1, d2, Nd2
    d1 = (Log(S / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    d2 = d1 - sigma * Sqr(T)
    Nd2 = Application.NormSDist(d2)
    BSCallRho = T * Exp(-r * T) * X * Nd2
End Function
```

然后我们可以在Excel工作表中使用此函数来计算rho。

E7单元格中的rho函数为
= BSCallRho(B3, B4, B5, B6, B8, B7)

该股票的年化波动率分别为5%和30%。该欧式看涨期权的rho计算如下：

> $Rho_{put} = X\tau e^{-r\tau}N(d_2) = 11.1515$

此计算表明，给定利率上升1%（例如从5%升至6%），该欧式看跌期权的价值将减少0.111515（0.01 × 11.1515）。这个简单的例子可以进一步应用于支付股息的股票，使用前面展示的推导结果。

## 8.7 股票期权相对于执行价格的敏感性公式

对于不支付股息的股票欧式看涨期权，敏感性可表示为

$$\frac{\partial C_t}{\partial X} = -e^{-r\tau}N(d_2).$$

对于不支付股息的股票欧式看跌期权，敏感性可表示为

$$\frac{\partial P_t}{\partial X} = e^{-r\tau}N(-d_2)$$

对于支付股息的股票欧式看涨期权，敏感性可表示为

$$\frac{\partial C_t}{\partial X} = -e^{-r\tau}N(d_2).$$

对于支付股息的股票欧式看跌期权，敏感性可表示为

$$\frac{\partial P_t}{\partial X} = e^{-r\tau}N(-d_2).$$

## 8.8 Delta、Theta与Gamma之间的关系

迄今为止，讨论介绍了单个希腊字母的推导及其在投资组合管理中的应用。实际上，这些参数之间的相互作用或权衡也备受关注。例如，回顾适用于不支付股息股票的布莱克-斯科尔斯-默顿微分方程，可写为

$$\frac{\partial \Pi}{\partial t} + rS\frac{\partial \Pi}{\partial S} + \frac{1}{2}\sigma^2 S^2 \frac{\partial^2 \Pi}{\partial S^2} = r\Pi,$$

其中$\Pi$是依赖于股票价格的衍生品价值，$S$是股票价格，$r$是无风险利率，$\sigma$是股票价格波动率，$t$是衍生品到期时间。根据前述推导，我们可以将布莱克-斯科尔斯偏微分方程重写为

$$\Theta + rS\Delta + \frac{1}{2}\sigma^2 S^2 \Gamma = r\Pi.$$

此关系式给出了delta、gamma和theta之间的权衡。例如，假设有两个delta中性（$\Delta = 0$）的投资组合，一个具有正gamma（$\Gamma > 0$），另一个具有负gamma（$\Gamma < 0$），且两者价值均为$\$1$（$\Pi = 1$）。其权衡可写为

$$\Theta + \frac{1}{2}\sigma^2 S^2 \Gamma = r.$$

对于第一个投资组合，如果gamma为正且大，则theta为负且大。当gamma为正时，股票价格的变化会导致期权价值更高。这意味着当股票价格没有变化时，期权价值随着临近到期日而下降，因此theta为负。另一方面，当gamma为负且大时，股票价格的变化会导致期权价值更低。这意味着当股票价格没有变化时，期权价值随着临近到期日而增加，且theta为正。这给出了gamma与theta之间的权衡，它们可以在delta中性投资组合中作为彼此的替代指标。

## 8.9 投资组合保险

投资组合保险是一种使用合成看跌期权对冲股票投资组合以应对市场风险的策略。什么是合成看跌期权？合成看跌期权类似于买入看跌期权来对冲投资组合，即保护性看跌期权策略。尽管该策略使用卖空股票或期货来构建类似于买入看跌期权的delta，但该策略的风险与买入看跌期权并不相同。

考虑两种策略。第一种是做多1份指数投资组合和做多1份看跌期权，那么该策略的delta为$1 + \Delta p$，其中$\Delta p$是看跌期权的delta，其值为负数。第二种是做多1份指数投资组合，做空$-\Delta p$数量的指数，并将卖空指数所得资金投资于无风险资产，那么该策略的delta为$1 - (-\Delta p * 1) = 1 + \Delta p$，这与第一种策略相等。第二种策略即为所谓的投资组合保险。该策略的动态调整如下：随着指数投资组合价值上升，$\Delta p$变得不那么负，部分指数投资组合将被回购。随着指数投资组合价值下降，$\Delta p$变得更负，必须卖出更多的指数投资组合。

然而，投资组合保险策略在1987年10月19日未能有效运作。那天股市暴跌。使用投资组合保险策略的经理们应该卖空指数投资组合。这一行动加速了股市的下跌。因此，合成看跌期权无法产生与买入看跌期权相同的支付。在崩盘市场中没有保险效果。

## 8.10 总结

本章展示了股票期权相对于五个变量的偏导数。首先推导了delta（Δ），即期权价格相对于标的资产价格变化的变化率。在获得delta之后，可以推导出gamma（Γ），即delta相对于标的资产价格的变化率。另外两个风险度量是theta（Θ）和rho（ρ）；它们分别衡量期权价值相对于时间流逝和利率的变化。最后，也可以衡量期权价值相对于标的资产波动率的变化，即vega（ν）。我们也讨论了这些希腊字母在投资组合管理中的应用。此外，我们使用布莱克-斯科尔斯偏微分方程展示了这些风险度量之间的关系。总而言之，风险管理是学术界和从业者共同关注的重要金融课题。鉴于近期的信贷危机，人们可以观察到，恰当地度量与更复杂金融资产相关的风险至关重要。期权定价模型的比较静态分析为投资组合风险管理提供了引论。

## 参考文献

Bjork, T. Arbitrage Theory in Continuous Time. New York: Oxford University Press, 1998.

Boyle, P. P. and D. Emanuel. “Discretely Adjusted Option Hedges.” Journal of Financial Economics, v. 8(3) (1980), pp. 259–282.

Duffie, D. Dynamic Asset Pricing Theory. Princeton, NJ: Princeton University Press, 2001.

Fabozzi, F. J. Fixed Income Analysis, 2nd Edn. New York: Wiley, 2007.

Figlewski, S. “Options Arbitrage in Imperfect Markets.” Journal of Finance, v. 44(5) (1989), pp. 1289–1311.

Galai, D. “The Components of the Return from Hedging Options against Stocks.” Journal of Business, v. 56(1) (1983), pp. 45–54.

Hull, J. Options, Futures, and Other Derivatives, 8th Edn. Upper Saddle River, NJ: Pearson, 2011.

Hull, J. and A. White. “Hedging the Risks from Writing Foreign Currency Options.” Journal of International Money and Finance, v. 6(2) (1987), pp. 131–152.

Karatzas, I. and S. E. Shreve. Brownian Motion and Stochastic Calculus. Berlin: Springer, 2000.

Klebaner, F. C. Introduction to Stochastic Calculus with Applications. London: Imperial College Press, 2005.

McDonald, R. L. Derivatives Markets, 2nd Edn. Boston, MA: Addison-Wesley, 2005.

Shreve, S. E. Stochastic Calculus for Finance II: Continuous Time Model. New York: Springer, 2004.

Tuckman, B. Fixed Income Securities: Tools for Today’s Markets, 2nd Edn. New York: Wiley, 2002.

## 投资组合分析与期权策略

9

### 9.1 引言

本章的主要目的是展示如何使用 Excel 程序来进行投资组合选择决策和构建期权策略。在第 9.2 节中，我们将演示如何使用 Microsoft Excel 进行矩阵求逆。在第 9.3 节中，我们将讨论如何使用 Excel 程序来估计马科维茨投资组合模型。在第 9.4 节中，我们将讨论期权策略。最后，在第 9.5 节中，我们将对本章进行总结。

例如，考虑以下方程组：

```
x + 3y - 2z = 5
3x + 5y + 6z = 7
2x + 4y + 3z = 8
```

解第一个方程求 x，得到 x = 5 + 2z - 3y，将其代入第二个和第三个方程，得到

```
-4y + 12z = -8
-2y + 7z = -2
```

### 9.2 求解联立方程的三种替代方法

在本节中，我们将讨论四种求解线性方程组的替代方法，包括 9.2.1 代入法、9.2.2 克莱姆法则、9.2.3 矩阵法以及 9.2.4 Excel 矩阵求逆与乘法。

解这些方程中的第一个求 y，得到 y = 2 + 3z，将其代入第二个方程，得到 z = 2。我们现在有

```
x = 5 + 2z - 3y
y = 2 + 3z
z = 2
```

将 z = 2 代入第二个方程得到 y = 8，将 z = 2 和 y = 8 代入第一个方程得到 x = -15。因此，解集是单个点 (x, y, z) = (-15, 8, 2)。

#### 9.2.1 代入法（参考：维基百科）

求解线性方程组最简单的方法是反复消去变量。此方法可描述如下：

#### 9.2.2 克莱姆法则

- 1. 在第一个方程中，用其他变量表示求解其中一个变量。
- 2. 将此表达式代入剩余的方程。这将得到一个方程数和未知数都减少一个的方程组。
- 3. 继续此过程，直到将方程组简化为单个线性方程。
- 4. 解此方程，然后回代，直到找到整个解。

小型方程组的显式公式（参考：维基百科）。

```
考虑线性方程组 { a_1x + b_1y = c_1
                { a_2x + b_2y = c_2
其矩阵形式为 [a_1 b_1][x] = [c_1]
             [a_2 b_2][y]   [c_2].
```

假设 a_1b_2 - b_1a_2 不为零。那么，x 和 y 可以用克莱姆法则求得为

```
x = |c_1 b_1| / |a_1 b_1| = (c_1b_2 - b_1c_2) / (a_1b_2 - b_1a_2)
    |c_2 b_2|   |a_2 b_2|
```

以及

$$ y = \frac{\begin{vmatrix} a_1 & c_1 \\ a_2 & c_2 \end{vmatrix}}{\begin{vmatrix} a_1 & b_1 \\ a_2 & b_2 \end{vmatrix}} = \frac{a_1c_2 - c_1a_2}{a_1b_2 - b_1a_2} $$

$3 \times 3$ 矩阵的规则类似。给定

$$ \begin{cases} a_1x + b_1y + c_1z = d_1 \\ a_2x + b_2y + c_2z = d_2 \\ a_3x + b_3y + c_3z = d_3 \end{cases} \text{ 其矩阵形式为 } \begin{bmatrix} a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \\ a_3 & b_3 & c_3 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} d_1 \\ d_2 \\ d_3 \end{bmatrix}. $$

那么 x、y 和 z 的值可以如下求得：

$$ x = \frac{\begin{vmatrix} d_1 & b_1 & c_1 \\ d_2 & b_2 & c_2 \\ d_3 & b_3 & c_3 \end{vmatrix}}{\begin{vmatrix} a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \\ a_3 & b_3 & c_3 \end{vmatrix}}, \quad y = \frac{\begin{vmatrix} a_1 & d_1 & c_1 \\ a_2 & d_2 & c_2 \\ a_3 & d_3 & c_3 \end{vmatrix}}{\begin{vmatrix} a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \\ a_3 & b_3 & c_3 \end{vmatrix}}, \quad \text{以及} \quad z = \frac{\begin{vmatrix} a_1 & b_1 & d_1 \\ a_2 & b_2 & d_2 \\ a_3 & b_3 & d_3 \end{vmatrix}}{\begin{vmatrix} a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \\ a_3 & b_3 & c_3 \end{vmatrix}}. $$

然后你需要使用行列式计算，行列式的计算如下：

例如，对于 $3 \times 3$ 矩阵，一个 $3 \times 3$ 矩阵的行列式定义为

$$ \begin{vmatrix} a & b & c \\ d & e & f \\ g & h & i \end{vmatrix} = a \begin{vmatrix} e & f \\ h & i \end{vmatrix} - b \begin{vmatrix} d & f \\ g & i \end{vmatrix} + c \begin{vmatrix} d & e \\ g & h \end{vmatrix} $$

$$ = a(ei - fh) - b(di - fg) + c(dh - eg) $$

$$ = aei + bfg + cdh - ceg - bdi - afh. $$

我们使用与第一种方法中相同的例子：

$$ x = \frac{\begin{vmatrix} 5 & 3 & -2 \\ 7 & 5 & 6 \\ 8 & 4 & 3 \end{vmatrix}}{\begin{vmatrix} 1 & 3 & -2 \\ 3 & 5 & 6 \\ 2 & 4 & 3 \end{vmatrix}}, \quad y = \frac{\begin{vmatrix} 1 & 5 & -2 \\ 3 & 7 & 6 \\ 2 & 8 & 3 \end{vmatrix}}{\begin{vmatrix} 1 & 3 & -2 \\ 3 & 5 & 6 \\ 2 & 4 & 3 \end{vmatrix}}, \quad z = \frac{\begin{vmatrix} 1 & 3 & 5 \\ 3 & 5 & 7 \\ 2 & 4 & 8 \end{vmatrix}}{\begin{vmatrix} 1 & 3 & -2 \\ 3 & 5 & 6 \\ 2 & 4 & 3 \end{vmatrix}} $$

$$ x = \frac{5 \cdot 5 \cdot 3 + 3 \cdot 6 \cdot 8 + (-2) \cdot 7 \cdot 4 - (-2) \cdot 5 \cdot 8 - 3 \cdot 7 \cdot 3 - 5 \cdot 6 \cdot 4}{1 \cdot 5 \cdot 3 + 3 \cdot 6 \cdot 2 + (-2) \cdot 3 \cdot 4 - (-2) \cdot 5 \cdot 2 - 3 \cdot 3 \cdot 3 - 1 \cdot 6 \cdot 4} $$

$$ = \frac{75 + 144 - 28 + 80 - 63 - 120}{15 + 36 - 24 + 20 - 27 - 24} = \frac{60}{-4} = -15 $$

$$ y = \frac{1 \cdot 7 \cdot 3 + 5 \cdot 6 \cdot 2 + (-2) \cdot 3 \cdot 8 - (-2) \cdot 7 \cdot 2 - 5 \cdot 3 \cdot 3 - 1 \cdot 6 \cdot 8}{1 \cdot 5 \cdot 3 + 3 \cdot 6 \cdot 2 + (-2) \cdot 3 \cdot 4 - (-2) \cdot 5 \cdot 2 - 3 \cdot 3 \cdot 3 - 1 \cdot 6 \cdot 4} $$

$$ = \frac{21 + 60 - 48 + 28 - 45 - 48}{15 + 36 - 24 + 20 - 27 - 24} = \frac{-32}{-4} = 8 $$

$$ z = \frac{1 \cdot 5 \cdot 8 + 3 \cdot 7 \cdot 2 + 5 \cdot 3 \cdot 4 - 5 \cdot 5 \cdot 2 - 3 \cdot 3 \cdot 8 - 1 \cdot 7 \cdot 4}{1 \cdot 5 \cdot 3 + 3 \cdot 6 \cdot 2 + (-2) \cdot 3 \cdot 4 - (-2) \cdot 5 \cdot 2 - 3 \cdot 3 \cdot 3 - 1 \cdot 6 \cdot 4} $$

$$ = \frac{40 + 42 + 60 - 50 - 72 - 28}{15 + 36 - 24 + 20 - 27 - 24} = \frac{-8}{-4} = 2 $$

#### 9.2.3 矩阵法

使用上面最后两节中的例子，我们可以推导出以下矩阵方程：

$$ \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} 1 & 3 & -2 \\ 3 & 5 & 6 \\ 2 & 4 & 3 \end{bmatrix}^{-1} * \begin{bmatrix} 5 \\ 7 \\ 8 \end{bmatrix} $$

矩阵 A 的逆矩阵根据定义为

$$ A^{-1} = \frac{1}{\det A} * (\text{Adj} A); $$

伴随矩阵 A 定义为余子式矩阵的转置。首先我们需要计算 A 的余子式矩阵。假设余子式矩阵为：

$$ \text{余子式矩阵} = \begin{bmatrix} A_{11} & A_{12} & A_{13} \\ A_{21} & A_{22} & A_{23} \\ A_{31} & A_{32} & A_{33} \end{bmatrix}, $$

$$ A_{11} = \begin{vmatrix} 5 & 6 \\ 4 & 3 \end{vmatrix} = -9, A_{12} = -\begin{vmatrix} 3 & 6 \\ 2 & 3 \end{vmatrix} = 3, A_{13} = \begin{vmatrix} 3 & 5 \\ 2 & 4 \end{vmatrix} = 2, $$

$$ A_{21} = -\begin{vmatrix} 3 & -2 \\ 4 & 3 \end{vmatrix} = -17, A_{22} = \begin{vmatrix} 1 & -2 \\ 2 & 3 \end{vmatrix} = 7, $$

$$ A_{23} = -\begin{vmatrix} 1 & 3 \\ 2 & 4 \end{vmatrix} = 2, $$

$$ A_{31} = \begin{vmatrix} 3 & -2 \\ 5 & 6 \end{vmatrix} = 28, A_{32} = -\begin{vmatrix} 1 & -2 \\ 3 & 6 \end{vmatrix} = -12, $$

$$ A_{33} = \begin{vmatrix} 1 & 3 \\ 3 & 5 \end{vmatrix} = -4, $$

因此，

$$ \text{余子式矩阵} = \begin{bmatrix} -9 & 3 & 2 \\ -17 & 7 & 2 \\ 28 & -12 & -4 \end{bmatrix}, $$

然后，我们可以得到伴随矩阵 A：

$$ \text{伴随矩阵 A} = \begin{bmatrix} -9 & -17 & 28 \\ 3 & 7 & -12 \\ 2 & 2 & -4 \end{bmatrix} $$

我们在克莱姆法则中已经计算了 A 的行列式：

$$ \det A = \begin{vmatrix} 1 & 3 & -2 \\ 3 & 5 & 6 \\ 2 & 4 & 3 \end{vmatrix} = -4, $$

$$ A^{-1} = \frac{1}{(-4)} * \begin{bmatrix} -9 & -17 & 28 \\ 3 & 7 & -12 \\ 2 & 2 & -4 \end{bmatrix} = \begin{bmatrix} \frac{9}{4} & \frac{17}{4} & -\frac{28}{4} \\ -\frac{3}{4} & -\frac{7}{4} & 3 \\ -\frac{1}{2} & -\frac{1}{2} & 1 \end{bmatrix}, $$

因此，

$$ \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} \frac{9}{4} & \frac{17}{4} & -\frac{28}{4} \\ -\frac{3}{4} & -\frac{7}{4} & 3 \\ -\frac{1}{2} & -\frac{1}{2} & 1 \end{bmatrix} * \begin{bmatrix} 5 \\ 7 \\ 8 \end{bmatrix} $$

$$ = \begin{bmatrix} \frac{9}{4} * 5 + \frac{17}{4} * 7 + (-\frac{28}{4}) * 8 \\ (-\frac{3}{4}) * 5 + (-\frac{7}{4}) * 7 + 3 * 8 \\ (-\frac{1}{2}) * 5 + (-\frac{1}{2}) * 7 + 1 * 8 \end{bmatrix} = \begin{bmatrix} -15 \\ 8 \\ 2 \end{bmatrix}. $$

#### 9.2.4 Excel 矩阵求逆与乘法

- 1. 使用 minverse () 函数获取 A 的逆矩阵。同时按下“Ctrl + Shift + Enter”键，你将得到 A 的逆矩阵。
- 2. 使用 mmult () 函数进行矩阵乘法，并同时按下“Ctrl + Shift + Enter”键，你将得到 x、y 和 z 的答案。

本节讨论的 Excel 矩阵求逆与乘法方法与前面一节讨论的方法相同。

### 9.3 用于投资组合选择的马科维茨模型

马科维茨投资组合选择模型是一种推导最优投资组合的数学方法。有两种方法可以获得投资组合选择的最优权重，这两种方法如下：(a) 在给定预期收益水平下风险最小，以及 (b) 在给定风险水平下预期收益最大。

投资组合经理如何在现实世界中应用这些技术？

该过程通常从基金经理可用的证券池开始。这些证券将由共同基金的目标和宗旨决定。例如，管理专注于医疗保健股票的共同基金的投资组合经理，将需要从医疗保健股票池中选择证券。这将通过限制可用证券的数量，大大减少基金经理的分析工作。

该过程的下一步是确定投资组合中每种证券的比例。为此，基金经理将首先为投资组合设定目标回报率。确定目标回报率后，基金经理可以确定每种证券的不同比例，以使投资组合达到此目标回报率。

该过程的最后一步是基金经理在给定目标回报率的情况下，找到方差最小的投资组合。

最优投资组合可以通过数学方法，利用拉格朗日乘数法获得。拉格朗日方法允许在目标函数受到某些约束的情况下，对其进行最小化或最大化。投资组合分析的目标之一是在投资组合达到某个目标预期收益率，并且投资组合权重之和为一的约束下，最小化投资组合的风险或方差。该问题可以用数学表述如下：

$$\text{Min } \sigma_p^2 = \sum_{i=1}^n \sum_{j=1}^n W_i W_j \sigma_{ij} \quad (9.1)$$

约束条件为

(i) $$\sum_{i=1}^n W_i E(R_i) = E^*,$$

其中 $E^*$ 是目标预期收益率，且

(ii) $$\sum_{i=1}^n W_i = 1.0.$$

第一个约束条件意味着投资组合的预期收益率应等于投资组合经理确定的目标收益率。第二个约束条件意味着投资于投资组合的证券权重之和必须为一。

拉格朗日目标函数可以写成如下形式：

$$C = \sum_{i=1}^n \sum_{j=1}^n W_i W_j \text{Cov}(R_i R_j) + \lambda_1 \left( 1 - \sum_{i=1}^n W_i \right) + \lambda_2 \left[ E^* - \sum_{i=1}^n W_i E(R_i) \right]. \quad (9.2)$$

对于三种证券的情况，拉格朗日目标函数如下：

$$C = W_1^2 \sigma_1^2 + W_2^2 \sigma_2^2 + W_3^2 \sigma_3^2 + 2W_1 W_2 \sigma_{12} + 2W_1 W_3 \sigma_{13} + 2W_2 W_3 \sigma_{23} + \lambda_1(1 - W_1 - W_2 - W_3) + \lambda_2 E^* - W_1 E(R_1) - W_2 E(R_2) - W_3 E(R_3).$$

对 (9.3) 式中的每个变量 $W_1$, $W_2$, $W_3$, $\lambda_1$, $\lambda_2$ 求偏导数，并令所得的五个方程等于零，即可在拉格朗日约束下实现风险最小化。我们可以得到以下方程。

$$\frac{\partial C}{\partial W_1} = 2W_1 \sigma_1^2 + 2W_2 \sigma_{12} + 2W_3 \sigma_{13} - \lambda_1 - \lambda_2 E(R_1) = 0$$
$$\frac{\partial C}{\partial W_2} = 2W_2 \sigma_2^2 + 2W_1 \sigma_{12} + 2W_3 \sigma_{23} - \lambda_1 - \lambda_2 E(R_2) = 0$$
$$\frac{\partial C}{\partial W_3} = 2W_3 \sigma_3^2 + 2W_1 \sigma_{13} + 2W_2 \sigma_{23} - \lambda_1 - \lambda_2 E(R_3) = 0$$
$$(9.3)$$

$$\frac{\partial C}{\partial \lambda_1} = 1 - W_1 - W_2 - W_3 = 0$$

$$\frac{\partial C}{\partial \lambda_2} = E^* - W_1 E(R_1) - W_2 E(R_2) - W_3 E(R_3) = 0$$

这个包含五个方程和五个未知数的方程组可以通过矩阵代数求解。简而言之，这些方程的雅可比矩阵为

$$\begin{bmatrix} 2\sigma_{11} & 2\sigma_{12} & 2\sigma_{13} & -1 & -E(R_1) \\ 2\sigma_{21} & 2\sigma_{22} & 2\sigma_{23} & -1 & -E(R_2) \\ 2\sigma_{31} & 2\sigma_{32} & 2\sigma_{33} & -1 & -E(R_3) \\ 1 & 1 & 1 & 0 & 0 \\ E(R_1) & E(R_2) & E(R_3) & 0 & 0 \end{bmatrix} \times \begin{bmatrix} W_1 \\ W_2 \\ W_3 \\ \lambda_1 \\ \lambda_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 1 \\ E^* \end{bmatrix}$$
$$(9.4)$$

方程 9.4 可以重新定义为

$$\mathbf{AW} = \mathbf{K} \quad (9.4a)$$

为了求解方程 (9.4a) 中的未知数 W，我们可以在方程 (9.4a) 两边左乘 A 的逆矩阵（记为 $A^{-1}$），然后求解 W 列向量。此过程可在第 9.2.3 节中找到。

参照 Lee 等人 (2013) 的例子，本例使用了强生公司 (JNJ)、国际商业机器公司 (IBM) 和波音公司 (BA) 在 2001 年 4 月至 2010 年 4 月期间的收益率和风险信息。所使用的数据列于表 9.1 中。

将表 9.1 中列出的数据和 $E^* = 0.00106$ 代入上述矩阵定义的方程 9.4，得到：

**表 9.1** 三种证券的数据

| 公司 | $E(R_i)$ | $\sigma_i^2$ | $\text{Cov}(R_i, R_j)$ |
| :--- | :--- | :--- | :--- |
| JNJ | 0.0080 | 0.0025 | $\sigma_{12} = 0.0007$ |
| IBM | 0.0050 | 0.0071 | $\sigma_{23} = 0.0006$ |
| BA | 0.0113 | 0.0083 | $\sigma_{13} = 0.0007$ |

$$
\begin{bmatrix}
0.0910 & 0.0018 & 0.0008 & -1 & -0.0053 \\
0.0036 & 0.1228 & 0.0020 & -1 & -0.0055 \\
0.0008 & 0.0020 & 0.1050 & -1 & -0.0126 \\
1 & 1 & 1 & 0 & 0 \\
0.0053 & 0.0055 & 0.0126 & 0 & 0
\end{bmatrix}
\times
\begin{bmatrix}
W_1 \\
W_2 \\
W_3 \\
\lambda_1 \\
\lambda_2
\end{bmatrix}
=
\begin{bmatrix}
0 \\
0 \\
0 \\
1 \\
0.00106
\end{bmatrix}
$$
(9.5)

当矩阵 A 被正确求逆并与 K 后乘时，得到解向量 A⁻¹K：

$$
\begin{bmatrix}
W_1 \\
W_2 \\
W_3 \\
\lambda_1 \\
\lambda_2
\end{bmatrix}
=
\begin{bmatrix}
0.9442 \\
0.6546 \\
-0.5988 \\
0.1937 \\
-20.1953
\end{bmatrix}
$$
(9.6)

已知有效投资组合的权重，且 E(Rₚ) 分别等于 0.00106、0.00212 和 0.00318。

现在我们使用 IBM、微软和标普500的数据作为例子来计算马科维茨模型的最优权重。这三家公司从 2016 年到 2020 年的月度收益率可在附录 9.1 中找到。这三家公司的均值、方差和方差-协方差矩阵如图 9.1 所示。通过使用 Excel 程序，我们可以计算出最优的马科维茨投资组合模型，其结果如图 9.2 所示。

在图 9.2 中，顶部是用于计算最优权重的方程组，这在前面已经讨论过。然后我们使用输入数据并计算方程组的相关信息，如步骤 1 所示。步骤 2 展示了计算最优权重的过程。最后，在该图的底部，我们展示了该最优投资组合的预期收益率和方差。

马科维茨模型有一个特例。这个特例是最小方差模型。这两个模型之间唯一的区别是我们排除了预期收益率约束，即

$$
\sum_{i=1}^{n} W_i E(R_i) = E^*
$$

为了计算特定投资组合的最优预期收益率，我们需要首先计算公司的均值、标准差和方差-协方差矩阵。在本章中，我们使用图 9.1 来计算这些信息。

## 图 9.1 标普500、IBM 和 MSFT 公司的均值、标准差和方差-协方差矩阵

![](img/2631152e20bb00adcf47c6dc0a608814_215_0.png)

|                | B           | C           | D           |
|----------------|-------------|-------------|-------------|
| 均值           | 0.0122032   | 0.0065842   | 0.0268827   |
| 标准差         | 0.0436777   | 0.0716304   | 0.0529668   |
| 方差协方差矩阵 | S&P500 | IBM | MSFT |
| S&P500         | 0.001875410 |             |             |
| IBM            | 0.002291611 | 0.005043944 |             |
| MSFT           | 0.001561380 | 0.001887863 | 0.002757932 |

![](img/2631152e20bb00adcf47c6dc0a608814_216_0.png)

图 9.2 马科维茨模型的 Excel 应用

## 9.4 期权策略

在本节中，我们将讨论如何使用 Excel 计算七种不同的期权策略。这七种策略包括多头跨式组合、空头跨式组合、多头垂直价差、空头垂直价差、保护性看跌期权、备兑看涨期权和领口策略。以下七种期权策略使用的是附录 9.2 中所示的 2021 年 7 月 23 日的 IBM 期权数据。

### 9.4.1 多头跨式组合

假设一位投资者预期 IBM 股票的波动性将在未来增加，那么他可以使用多头跨式组合来获利。该投资者可以购买一份执行价格同为 $150 的看涨期权和一份看跌期权。只要标的资产的价格上涨或下跌的幅度足以覆盖期权费的原始成本，投资者就能从这种头寸中获利。令 $S_T$ 和 $X$ 分别表示股票购买价格、到期时间 $T$ 的未来股票价格和执行价格。给定 $X(E) = \$140$，$S_T$（你可以在图 9.4 表格的第一列中找到 $S_T$ 的值），以及看涨期权费 $\$2.04$ 和看跌期权费 $\$0.68$，图 9.4 显示了在时间 $T$ 不同股票价格下多头跨式组合的值。有关详细信息，你可以在图 9.5 中找到用于计算图 9.4 中数字的 Excel 函数。多头跨式组合头寸的损益图如图 9.6 所示。盈亏平衡点意味着利润等于零的时候。计算上方盈亏平衡点的公式是（多头看涨期权的执行价格 + 净支付的期权费），下方盈亏平衡点可以计算为（多头看跌期权的执行价格 – 净支付的期权费）。对于本例，上方盈亏平衡点为 $\$142.72$，下方盈亏平衡点为 $\$137.28$。

### 9.4.2 空头跨式组合

与多头跨式组合策略相反，当投资者预期212

## 9 组合分析与期权策略

![](img/2631152e20bb00adcf47c6dc0a608814_218_0.png)

图 9.4 长跨式组合头寸在期权到期时的价值

![](img/2631152e20bb00adcf47c6dc0a608814_218_1.png)

图 9.5 计算长跨式组合头寸在期权到期时价值的 Excel 公式

![](img/2631152e20bb00adcf47c6dc0a608814_219_0.png)

IBM 股票价格几乎没有波动。给定 X(E) = $150，S_T（你可以在图 9.7 的表格第一列中找到 S_T 的值），以及看涨期权权利金 $4.35 和看跌期权权利金 $4.15，图 9.7 显示了在到期日不同股票价格下，短跨式组合的价值。如需详细信息，你可以在图 9.8 中找到用于计算图 9.7 中数字的 Excel 函数。短跨式组合头寸的盈利概况在图 9.9 中构建。盈亏平衡点意味着利润等于零。短跨式组合的上盈亏平衡点可计算为（空头看涨期权的行权价 + 收取的净权利金），下盈亏平衡点可计算为（空头看跌期权的行权价 - 收取的净权利金）。在本例中，上盈亏平衡点为 $158.50，下盈亏平衡点为 $141.50。

### 9.4.3 多头垂直价差

该策略结合了一个低行权价的多头看涨（或看跌）期权和一个高行权价的空头看涨（或看跌）期权。例如，投资者购买行权价为 $155 的看涨期权，并卖出一份行权价为 $150 的看涨期权。给定 X₁(E1) = $155，X₂(E2) = $150，S_T（你可以在图 9.10 的表格第一列中找到 S_T 的值），以及多头看涨期权的权利金为 $1.97，空头看涨期权的权利金为 $4.60，图 9.10 显示了在到期日不同股票价格下，多头垂直价差的价值。如需详细信息，你可以在图 9.11 中找到用于计算图 9.10 中数字的 Excel 函数。多头垂直价差的盈利概况在图 9.12 中构建。盈亏平衡点意味着利润等于零。多头垂直价差的盈亏平衡点可计算为（多头看涨期权的行权价 + 支付的净权利金）。在本例中，盈亏平衡点为 $152.63。

### 9.4.4 空头垂直价差

与多头垂直价差相反，该策略结合了一个高行权价的多头看涨（或看跌）期权和一个低行权价的空头看涨（或看跌）期权。例如，投资者购买行权价为 $150 的看涨期权，并卖出一份行权价为 $155 的看涨期权。给定 X₁(E1) = $150，X₂(E2) = $155，S_T（你可以在图 9.13 的表格第一列中找到 S_T 的值），以及多头看涨期权的权利金为 $4.35，空头看涨期权的权利金为 $2.13，图 9.13 显示了在到期日不同股票价格下，空头垂直价差的价值。如需详细信息，你可以在图 9.14 中找到用于计算图 9.13 中数字的 Excel 函数。空头垂直价差的盈利概况在图 9.15 中构建。盈亏平衡点意味着利润等于零。空头垂直价差的盈亏平衡点可计算为（空头看涨期权的行权价 + 收取的净权利金）。在本例中，盈亏平衡点为 $152.22。

### 9.4.5 保护性看跌期权

假设一位投资者希望在 2011 年 3 月 9 日投资 IBM 股票，但不想承担价格低于 $150 的任何潜在损失。该投资者可以购买 IBM 股票，同时买入一份行权价为

![](img/2631152e20bb00adcf47c6dc0a608814_220_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_220_1.png)

$150 的看跌期权。给定当前股票价格 $S_0 = $155.54，行权价 X(E) = $150，S_T（你可以在图 9.16 的表格第一列中找到 S_T 的值），以及看跌期权的权利金 $4.40（买入价），图 9.16 显示了在到期日不同股票价格下，保护性看跌期权的价值。如需详细信息，你可以在图 9.17 中找到用于计算图 9.16 中数字的 Excel 函数。保护性看跌期权头寸的盈利概况在图 9.18 中构建。盈亏平衡点意味着利润等于零。保护性看跌期权的盈亏平衡点可计算为（标的资产的购买价格 + 支付的权利金）。在本例中，盈亏平衡点为 $155.54。

![](img/2631152e20bb00adcf47c6dc0a608814_221_0.png)

图 9.9 空头跨式组合的盈利概况

![](img/2631152e20bb00adcf47c6dc0a608814_221_1.png)

图 9.10 多头垂直价差头寸在期权到期时的价值

交付股票的义务由组合中持有的股票覆盖。本质上，卖出看涨期权意味着以初始权利金为回报，卖出了对行权价以上任何股票价值的索取权。假设一位股票基金的经理在 2015 年 10 月 12 日持有一股 IBM 股票，并且她计划在 IBM 股票价格达到 $155 时卖出。那么她可以卖出一份行权价为 $155 的看涨期权来建立头寸。她卖空看涨期权并收取权利金。给定当前股票价格 $S_0 = $151.14，X(E) = $155，S_T（你可以在图 9.X 的表格第一列中找到 S_T 的值），以及看涨期权的权利金，图 9.X 显示了在到期日不同股票价格下，备兑看涨期权的价值。

### 9.4.6 备兑看涨期权

该策略涉及投资于一只股票并同时卖出该股票的看涨期权。期权到期时，其价值将是股票价值减去看涨期权的价值。看涨期权是“备兑”的，因为潜在的交付股票的义务由组合中持有的股票覆盖。本质上，卖出看涨期权意味着以初始权利金为回报，卖出了对行权价以上任何股票价值的索取权。假设一位股票基金的经理在 2015 年 10 月 12 日持有一股 IBM 股票，并且她计划在 IBM 股票价格达到 $155 时卖出。那么她可以卖出一份行权价为 $155 的看涨期权来建立头寸。她卖空看涨期权并收取权利金。给定当前股票价格 $S_0 = $151.14，X(E) = $155，S_T（你可以在图 9.X 的表格第一列中找到 S_T 的值），以及看涨期权的权利金，图 9.X 显示了在到期日不同股票价格下，备兑看涨期权的价值。

| 股票 (P) | 价格 | 卖出看涨期权收益 | 利润 | 多头看涨期权收益 | 利润 | 空头价差收益 | 利润 |
|-----------|-------|-------------------|--------|------------------|--------|---------------------|--------|
|           | 115   | 0                 | 2.04   | 0                | -0.2   | 0                   | 1.84   |
|           | 120   | 0                 | 2.04   | 0                | -0.2   | 0                   | 1.84   |
|           | 125   | 0                 | 2.04   | 0                | -0.2   | 0                   | 1.84   |
|           | 130   | 0                 | 2.04   | 0                | -0.2   | 0                   | 1.84   |
|           | 135   | 0                 | 2.04   | 0                | -0.2   | 0                   | 1.84   |
|           | 140   | 0                 | 2.04   | 0                | -0.2   | 0                   | 1.84   |
|           | 145   | -5                | -2.96  | 0                | -0.2   | -5                  | -3.16  |
|           | 150   | -10               | -7.96  | 5                | 4.8    | -5                  | -3.16  |
|           | 155   | -15               | -12.96 | 10               | 9.8    | -5                  | -3.16  |
|           | 160   | -20               | -17.96 | 15               | 14.8   | -5                  | -3.16  |
|           | 165   | -25               | -22.96 | 20               | 19.8   | -5                  | -3.16  |

图 9.13 空头垂直价差头寸在期权到期时的价值

```
Row 96: =B97-5
Row 97: =B98-5
Row 98: =B99-5
Row 99: =B100-5
Row 100: =B101-5
Row 101: =B102-5
Row 102: =B103-5
Row 103: =B104-5
Row 104: =B105-5
Row 105: =B106-5
Row 106: =B107-5

Row 96 C: =IF(B96-$E$90>0,-(B96-$E$90),0)
Row 97 C: =IF(B97-$E$90>0,-(B97-$E$90),0)
Row 98 C: =IF(B98-$E$90>0,-(B98-$E$90),0)
Row 99 C: =IF(B99-$E$90>0,-(B99-$E$90),0)
Row 100 C: =IF(B100-$E$90>0,-(B100-$E$90),0)
Row 101 C: =IF(B101-$E$90>0,-(B101-$E$90),0)
Row 102 C: =IF(B102-$E$90>0,-(B102-$E$90),0)
Row 103 C: =IF(B103-$E$90>0,-(B103-$E$90),0)
Row 104 C: =IF(B104-$E$90>0,-(B104-$E$90),0)
Row 105 C: =IF(B105-$E$90>0,-(B105-$E$90),0)
Row 106 C: =IF(B106-$E$90>0,-(B106-$E$90),0)

Row 96 D: =C96+$H$90
Row 97 D: =C97+$H$90
Row 98 D: =C98+$H$90
Row 99 D: =C99+$H$90
Row 100 D: =C100+$H$90
Row 101 D: =C101+$H$90
Row 102 D: =C102+$H$90
Row 103 D: =C103+$H$90
Row 104 D: =C104+$H$90
Row 105 D: =C105+$H$90
Row 106 D: =C106+$H$90

Row 96 E: =IF(B96-$E$91>0,(B96-$E$91),0)
Row 97 E: =IF(B97-$E$91>0,(B97-$E$91),0)
Row 98 E: =IF(B98-$E$91>0,(B98-$E$91),0)
Row 99 E: =IF(B99-$E$91>0,(B99-$E$91),0)
Row 100 E: =IF(B100-$E$91>0,(B100-$E$91),0)
Row 101 E: =IF(B101-$E$91>0,(B101-$E$91),0)
Row 102 E: =IF(B102-$E$91>0,(B102-$E$91),0)
Row 103 E: =IF(B103-$E$91>0,(B103-$E$91),0)
Row 104 E: =IF(B104-$E$91>0,(B104-$E$91),0)
Row 105 E: =IF(B105-$E$91>0,(B105-$E$91),0)
Row 106 E: =IF(B106-$E$91>0,(B106-$E$91),0)

Row 96 F: =E96-$H$91
Row 97 F: =E97-$H$91
Row 98 F: =E98-$H$91
Row 99 F: =E99-$H$91
Row 100 F: =E100-$H$91
Row 101 F: =E101-$H$91
Row 102 F: =E102-$H$91
Row 103 F: =E103-$H$91
Row 104 F: =E104-$H$91
Row 105 F: =E105-$H$91
Row 106 F: =E106-$H$91

Row 96 G: =C96-E96
Row 97 G: =C97-E97
Row 98 G: =C98-E98
Row 99 G: =C99-E99
Row 100 G: =C100-E100
Row 101 G: =C101-E101
Row 102 G: =C102-E102
Row 103 G: =C103-E103
Row 104 G: =C104-E104
Row 105 G: =C105-E105
Row 106 G: =C106-E106

Row 96 H: =D96+F96
Row 97 H: =D97+F97
Row 98 H: =D98+F98
Row 99 H: =D99+F99
Row 100 H: =D100+F100
Row 101 H: =D101+F101
Row 102 H: =D102+F102
Row 103 H: =D103+F103
Row 104 H: =D104+F104
Row 105 H: =D105+F105
Row 106 H: =D106+F106
```

图 9.14 计算空头垂直价差头寸在期权到期时价值的 Excel 公式# 空头垂直价差策略

![](img/2631152e20bb00adcf47c6dc0a608814_224_0.png)

图 9.15 空头垂直价差策略的收益图

![](img/2631152e20bb00adcf47c6dc0a608814_224_1.png)

图 9.16 保护性看跌期权持仓在期权到期时的价值

表格的第一列），以及看涨期权的期权金 $1.97（买入价），图 9.19 展示了备兑看涨期权在时间 T 时不同股票价格下的价值。有关详细信息，您可以在图 9.20 中找到用于计算图 9.19 中数字的 Excel 函数。备兑看涨期权持仓的收益图如图 9.21 所示。可以证明，备兑看涨期权的损益模式与卖出看跌期权完全相同。因此，在动态对冲实践中，经常使用备兑看涨期权来替代卖出看跌期权。盈亏平衡点意味着利润等于零时的点。备兑看涨期权的盈亏平衡点可以计算为（标的资产购买价格 + 收到的期权金）。在本例中，盈亏平衡点为 $149.17。

| | 股票 (P) | 一股股票 (P) | | 行权价 E 的多头看跌期权 | | 保护性看跌期权 | | |
|---|---|---|---|---|---|---|---|---|
| | 价格 | 收益 | 利润 | 收益 | 利润 | 收益 | 利润 | |
| 123 | =B124-5 | =B123 | =C123-$H$119 | =IF($E$118-C123>0,$E$118-C123,0) | =E123-$H$118 | =C123+E123 | =D123+F123 | |
| 124 | =B125-5 | =B124 | =C124-$H$119 | =IF($E$118-C124>0,$E$118-C124,0) | =E124-$H$118 | =C124+E124 | =D124+F124 | |
| 125 | =B126-5 | =B125 | =C125-$H$119 | =IF($E$118-C125>0,$E$118-C125,0) | =E125-$H$118 | =C125+E125 | =D125+F125 | |
| 126 | =B127-5 | =B126 | =C126-$H$119 | =IF($E$118-C126>0,$E$118-C126,0) | =E126-$H$118 | =C126+E126 | =D126+F126 | |
| 127 | =B128-5 | =B127 | =C127-$H$119 | =IF($E$118-C127>0,$E$118-C127,0) | =E127-$H$118 | =C127+E127 | =D127+F127 | |
| 128 | =E118 | =B128 | =C128-$H$119 | =IF($E$118-C128>0,$E$118-C128,0) | =E128-$H$118 | =C128+E128 | =D128+F128 | |
| 129 | =B128+5 | =B129 | =C129-$H$119 | =IF($E$118-C129>0,$E$118-C129,0) | =E129-$H$118 | =C129+E129 | =D129+F129 | |
| 130 | =B129+5 | =B130 | =C130-$H$119 | =IF($E$118-C130>0,$E$118-C130,0) | =E130-$H$118 | =C130+E130 | =D130+F130 | |
| 131 | =B130+5 | =B131 | =C131-$H$119 | =IF($E$118-C131>0,$E$118-C131,0) | =E131-$H$118 | =C131+E131 | =D131+F131 | |
| 132 | =B131+5 | =B132 | =C132-$H$119 | =IF($E$118-C132>0,$E$118-C132,0) | =E132-$H$118 | =C132+E132 | =D132+F132 | |
| 133 | =B132+5 | =B133 | =C133-$H$119 | =IF($E$118-C133>0,$E$118-C133,0) | =E133-$H$118 | =C133+E133 | =D133+F133 | |

![](img/2631152e20bb00adcf47c6dc0a608814_225_0.png)

### 9.4.7 领口期权

领口期权策略结合了保护性看跌期权和卖出看涨期权，将投资组合的价值限定在两个边界之内。例如，一位投资者持有售价为 $151.10 的 IBM 股票。买入一份执行价格为 $150 的看跌期权作为保护性看跌期权，为投资组合的价值设定了 $150 的下限。同时，该投资者可以卖出一份执行价格为 $155 的看涨期权。您可以找到 $S_T$，它是图 9.22 表格第一列中 $S_T$ 的值。看涨期权和看跌期权的卖出价分别为 $1.97（买入价）和 $4.40（卖出价），因此这两份期权的净成本仅为 $2.43。图 9.22 展示了领口期权持仓在时间 T 时不同股票价格下的价值。有关详细信息，您可以在图 9.23 中找到用于计算图 9.22 中数字的 Excel 函数。领口期权持仓的收益图如图 9.24 所示。盈亏平衡点意味着利润等于零时的点。领口期权的盈亏平衡点可以计算为（标的资产购买价格 + 净支付的期权金）。在本例中，盈亏平衡点为 $153.57。

![](img/2631152e20bb00adcf47c6dc0a608814_226_0.png)

图 9.19 备兑看涨期权持仓在期权到期时的价值

![](img/2631152e20bb00adcf47c6dc0a608814_226_1.png)

图 9.20 用于计算备兑看涨期权持仓在期权到期时价值的 Excel 公式

### 备兑看涨期权

![](img/2631152e20bb00adcf47c6dc0a608814_227_0.png)

图 9.21 备兑看涨期权的收益图

![](img/2631152e20bb00adcf47c6dc0a608814_227_1.png)

图 9.22 领口期权持仓在期权到期时的价值

222

9 组合分析与期权策略

![](img/2631152e20bb00adcf47c6dc0a608814_228_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_228_1.png)

### 9.5 总结

在本章中，我们展示了如何使用 Excel 程序根据 Markowitz 组合模型计算最优权重。此外，我们还展示了如何使用 Excel 程序执行其他期权策略。

### **附录 9.1：标普500、IBM 和 MSFT 的月度回报率**

（续表）

| 日期 | S&P500 (%) | IBM (%) | MSFT (%) |
| :--- | :--- | :--- | :--- |
| 2018/7/31 | 3.03 | 1.07 | 5.89 |
| 2018/8/31 | 0.43 | 4.34 | 2.21 |
| 2018/9/30 | -6.94 | -23.66 | -6.61 |
| 2018/10/31 | 1.79 | 7.66 | 3.82 |
| 2018/12/1 | -9.18 | -7.36 | -8.01 |
| 2019/1/1 | 7.87 | 18.25 | 2.82 |
| 2019/2/1 | 2.97 | 2.76 | 7.28 |
| 2019/3/1 | 1.79 | 3.34 | 5.72 |
| 2019/3/31 | 3.93 | -0.59 | 10.73 |
| 2019/4/30 | -6.58 | -9.47 | -5.30 |
| 2019/5/31 | 6.89 | 9.88 | 8.71 |
| 2019/6/30 | 1.31 | 7.50 | 1.72 |
| 2019/7/31 | -1.81 | -8.57 | 1.17 |
| 2019/8/31 | 1.72 | 8.56 | 1.18 |
| 2019/9/30 | 2.04 | -8.04 | 3.12 |
| 2019/10/31 | 3.40 | 0.54 | 5.59 |
| 2019/12/1 | 2.86 | 0.87 | 4.53 |
| 2020/1/1 | -0.16 | 7.23 | 7.95 |
| 2020/2/1 | -8.41 | -9.45 | -4.83 |
| 2020/3/1 | -12.51 | -13.88 | -2.39 |
| 2020/3/31 | 12.68 | 13.19 | 13.63 |
| 2020/4/30 | 4.53 | -0.53 | 2.25 |
| 2020/5/31 | 1.84 | -2.01 | 11.37 |
| 2020/6/30 | 5.51 | 1.80 | 0.74 |
| 2020/7/31 | 7.01 | 0.30 | 10.01 |
| 2020/8/31 | -3.92 | -0.04 | -6.51 |
| 2020/9/30 | -2.77 | -8.23 | -3.74 |
| 2020/10/31 | 10.75 | 10.62 | 5.73 |
| 2020/12/1 | 3.71 | 3.39 | 4.17 |

| 日期 | S&P500 (%) | IBM (%) | MSFT (%) |
| :--- | :--- | :--- | :--- |
| 2016/2/1 | -0.41 | 5.00 | -7.64 |
| 2016/3/1 | 6.60 | 16.76 | 9.33 |
| 2016/3/31 | 0.27 | -3.64 | -9.70 |
| 2016/4/30 | 1.53 | 5.34 | 6.28 |
| 2016/5/31 | 0.09 | 0.63 | -2.78 |
| 2016/6/30 | 3.56 | 5.82 | 10.77 |
| 2016/7/31 | -0.12 | -1.08 | 1.38 |
| 2016/8/31 | -0.12 | 0.84 | 0.87 |
| 2016/9/30 | -1.94 | -3.25 | 4.03 |
| 2016/10/31 | 3.42 | 5.55 | 0.57 |
| 2016/12/1 | 1.82 | 3.25 | 3.82 |
| 2017/1/1 | 1.79 | 5.14 | 4.04 |
| 2017/2/1 | 3.72 | 3.04 | -1.04 |
| 2017/3/1 | -0.04 | -2.39 | 3.56 |
| 2017/3/31 | 0.91 | -7.95 | 3.95 |
| 2017/4/30 | 1.16 | -4.78 | 2.02 |
| 2017/5/31 | 0.48 | 1.77 | -0.74 |
| 2017/6/30 | 1.93 | -5.95 | 5.47 |
| 2017/7/31 | 0.05 | -1.13 | 2.85 |
| 2017/8/31 | 1.93 | 2.50 | 0.16 |
| 2017/9/30 | 2.22 | 6.19 | 11.67 |
| 2017/10/31 | 0.37 | -3.21 | 1.19 |
| 2017/12/1 | 3.43 | 3.91 | 2.14 |
| 2018/1/1 | 5.62 | 6.70 | 11.07 |
| 2018/2/1 | -3.89 | -4.81 | -1.31 |
| 2018/3/1 | -2.69 | -0.57 | -2.21 |
| 2018/3/31 | 0.27 | -5.52 | 2.47 |
| 2018/4/30 | 2.16 | -2.52 | 5.69 |
| 2018/5/31 | 0.48 | -0.04 | 0.20 |
| 2018/6/30 | 3.60 | 3.74 | 7.58 |

（续表）

### 附录 9.2：IBM 在 2021 年 7 月 23 日的期权数据（股票价格 = 141.34）

| 合约名称 | 行权价 | 最新价 | 买入价 | 卖出价 | 变动 | 百分比变化 (%) | 成交量 | 持仓量 | 隐含波动率 |
|---|---|---|---|---|---|---|---|---|---|
| IBM210730C00139000 | 139 | 2.79 | 2.64 | 2.94 | 0.06 | +2.20 | 10 | 242 | 0.2073 |
| IBM210730C00140000 | 140 | 2.04 | 1.98 | 2.16 | 0.39 | +23.64 | 601 | 777 | 0.1929 |
| IBM210730C00141000 | 141 | 1.44 | 1.39 | 1.47 | 0.26 | +22.03 | 1,199 | 477 | 0.179 |
| IBM210730C00142000 | 142 | 0.94 | 0.89 | 1.07 | 0.14 | +17.50 | 997 | 601 | 0.1897 |
| IBM210730C00143000 | 143 | 0.61 | 0.54 | 0.59 | 0.13 | +27.08 | 291 | 437 | 0.1716 |
| IBM210730C00144000 | 144 | 0.32 | 0.32 | 0.37 | 0.05 | +18.52 | 437 | 739 | 0.1763 |
| IBM210730C00145000 | 145 | 0.2 | 0.17 | 0.2 | 0.03 | +17.65 | 616 | 1066 | 0.1738 |
| IBM210730C00146000 | 146 | 0.11 | 0.1 | 0.12 | 0.02 | +22.22 | 254 | 585 | 0.1797 |
| IBM210730C00147000 | 147 | 0.07 | 0.06 | 0.08 | −0.02 | −22.22 | 65 | 252 | 0.1904 |
| IBM210730C00148000 | 148 | 0.05 | 0.04 | 0.06 | 0 | – | 40 | 515 | 0.2041 |
| IBM210730C00149000 | 149 | 0.05 | 0.03 | 0.05 | 0 | – | 9 | 132 | 0.2207 |
| IBM210730C00150000 | 150 | 0.04 | 0.03 | 0.04 | 0.01 | +33.33 | 82 | 1161 | 0.2344 |
| IBM210730C00152500 | 152.5 | 0.03 | 0.02 | 0.03 | −0.01 | −25.00 | 34 | 690 | 0.2774 |
| IBM210730C00155000 | 155 | 0.02 | 0.02 | 0.03 | 0 | – | 25 | 328 | 0.3262 |
| IBM210730C00157500 | 157.5 | 0.02 | 0.02 | 0.03 | −0.01 | −33.33 | 2 | 961 | 0.375 |
| IBM210730C00160000 | 160 | 0.02 | 0.01 | 0.03 | 0 | – | 66 | 138 | 0.4219 |
| IBM210730C00162500 | 162.5 | 0.01 | 0.01 | 0.16 | −0.04 | −80.00 | 3 | 75 | 0.5391 |
| IBM210730C00165000 | 165 | 0.01 | 0 | 0.02 | −0.02 | −66.67 | 6 | 50 | 0.4844 |
| IBM210730P00125000 | 125 | 0.02 | 0 | 0 | 0 | – | 18 | 0 | 0.25 |
| IBM210730P00128000 | 128 | 0.02 | 0 | 0 | 0 | – | 39 | 0 | 0.25 |
| IBM210730P00129000 | 129 | 0.06 | 0 | 0 | 0 | – | 6 | 0 | 0.25 |
| IBM210730P00130000 | 130 | 0.03 | 0 | 0 | 0 | – | 74 | 0 | 0.125 |
| IBM210730P00131000 | 131 | 0.04 | 0 | 0 | 0 | – | 17 | 0 | 0.125 |
| IBM210730P00132000 | 132 | 0.05 | 0 | 0 | 0 | – | 17 | 0 | 0.125 |
| IBM210730P00133000 | 133 | 0.06 | 0 | 0 | 0 | – | 88 | 0 | 0.125 |
| IBM210730P00134000 | 134 | 0.07 | 0 | 0 | 0 | – | 11 | 0 | 0.125 |
| IBM210730P00135000 | 135 | 0.09 | 0 | 0 | 0 | – | 95 | 0 | 0.125 |
| IBM210730P00136000 | 136 | 0.12 | 0 | 0 | 0 | – | 89 | 0 | 0.0625 |
| IBM210730P00137000 | 137 | 0.14 | 0 | 0 | 0 | – | 70 | 0 | 0.0625 |
| IBM210730P00138000 | 138 | 0.25 | 0 | 0 | 0 | – | 390 | 0 | 0.0625 |
| IBM210730P00139000 | 139 | 0.41 | 0 | 0 | 0 | – | 193 | 0 | 0.0313 |
| IBM210730P00140000 | 140 | 0.68 | 0 | 0 | 0 | – | 431 | 0 | 0.0313 |
| IBM210730P00141000 | 141 | 0.97 | 0 | 0 | 0 | – | 284 | 0 | 0.0078 |
| IBM210730P00142000 | 142 | 1.64 | 0 | 0 | 0 | – | 85 | 0 | 0 |
| IBM210730P00143000 | 143 | 2.12 | 0 | 0 | 0 | – | 37 | 0 | 0 |
| IBM210730P00144000 | 144 | 2.87 | 0 | 0 | 0 | – | 207 | 0 | 0 |
| IBM210730P00145000 | 145 | 3.87 | 0 | 0 | 0 | – | 17 | 0 | 0 |
| IBM210730P00146000 | 146 | 4.73 | 0 | 0 | 0 | – | 33 | 0 | 0 |
| IBM210730P00147000 | 147 | 6.13 | 0 | 0 | 0 | – | 2 | 0 | 0 |
| IBM210730P00148000 | 148 | 6.75 | 0 | 0 | 0 | – | 2 | 0 | 0 |

（续表）

## 参考文献

| 合约名称 | 行权价 | 最新价格 | 买入价 | 卖出价 | 变动 | 变动百分比 (%) | 成交量 | 未平仓合约数 | 隐含波动率 |
|---|---|---|---|---|---|---|---|---|---|
| IBM210730P00149000 | 149 | 8.14 | 0 | 0 | 0 | – | 1 | 0 | 0 |
| IBM210730P00150000 | 150 | 8.68 | 0 | 0 | 0 | – | 10 | 0 | 0 |
| IBM210730P00152500 | 152.5 | 11.25 | 0 | 0 | 0 | – | 10 | 0 | 0 |

Alexander, G. J. and J. C. Francis. *投资组合分析*. New York: Prentice-Hall, Inc., 1986.

Amram, M. and N. Kulatilaka. *实物期权*. New York: Oxford University Press, 2001.

Ball, C. and W. Torous. “债券价格动态与期权.” *《金融与定量分析杂志》*, v. 18 (December 1983), pp. 517–532.

Baumol, W. J. “投资组合选择的期望收益-置信度界限准则.” *《管理科学》*, v. 10 (October 1963), pp. 171–182.

Bertsekas, D. “最优投资组合存在的必要和充分条件.” *《经济理论杂志》*, v. 8 (June 1974), pp. 235–247.

Bhattacharya, M. “理想条件下 Black–Scholes 公式的实证特性.” *《金融与定量分析杂志》*, v. 15 (December 1980), pp. 1081–1106.

Black, F. “借贷受限下的资本市场均衡.” *《商业杂志》*, v. 45 (July 1972a), pp. 444–455.

Black, F. “借贷受限下的资本市场均衡.” *《商业杂志》*, v. 45 (July 1972b), pp. 444–445.

Black, F. “期权使用中的事实与幻想.” *《金融分析师杂志》*, v. 31 (July/August 1985), pp. 36–72.

Black, F. and M. Scholes. “期权与公司负债的定价.” *《政治经济学杂志》*, v. 81 (May/June 1973), pp. 637–654.

Blume, M. “投资组合理论：迈向实际应用的一步.” *《商业杂志》*, v. 43 (April 1970), pp. 152–173.

Bodurtha, J. and G. Courtadon. “外汇期权市场效率检验.” *《金融杂志》*, v. 41 (March 1986), pp. 151–162.

Bodie, Z., A. Kane and A. Marcus. *投资学*, 9th ed. New York: McGraw-Hill Book Company, 2010.

Bookstaber, R. M. *期权定价与投资策略*. Reading, MA: Addison-Wesley Publishing Company, 1981.

Bookstaber, R. M., and R. Clarke. *机构投资管理的期权策略*. Reading, MA: Addison-Wesley Publishing Company, 1983.

Brealey, R. A. and S. D. Hodges. “玩转投资组合.” *《金融杂志》*, v. 30 (March 1975), pp. 125–134.

Breen, W. and R. Jackson. “求解大规模投资组合问题的高效算法.” *《金融与定量分析杂志》*, v. 6 (January 1971), pp. 627–637.

Brennan, M. and E. Schwartz. “美式看跌期权的估值.” *《金融杂志》*, v. 32 (May 1977), pp. 449–462.

Brennan, M. J. “在存在固定交易成本的风险资产组合中，最优证券数量：理论与一些实证结果.” *《金融与定量分析杂志》*, v. 10 (September 1975), pp. 483–496.

Cohen, K. and J. Pogue. “替代投资组合选择模型的实证评估.” *《商业杂志》*, v. 46 (April 1967), pp. 166–193.

Cox, J. C. “期权定价：一种简化方法.” *《金融经济学杂志》*, v. 8 (September 1979), pp. 229–263.

Cox, J. C. and M. Rubinstein. *期权市场*. Englewood Cliffs, NJ: Prentice-Hall, 1985.

Dyl, E. A. “负贝塔：卖空的吸引力.” *《投资组合管理杂志》*, v. 1 (Spring 1975), pp. 74–76.

Eckardt, W. and S. Williams. “完整期权指数.” *《金融分析师杂志》*, v. 40 (July/August 1984), pp. 48–57.

Elton, E. J. and M. E. Padberg. “最优投资组合选择的简单准则.” *《金融杂志》*, v. 31 (December 1976), pp. 1341–1357.

Elton, E. J. and M. E. Padberg. “最优投资组合选择的简单准则：追踪有效前沿.” *《金融杂志》*, v. 33 (March 1978), pp. 296–302.

Elton, E. J. and Martin Gruber. “当投资相对收益率服从对数正态分布时的投资组合理论.” *《金融杂志》*, v. 29 (September 1974), pp. 1265–1273.

Elton, E. J., M. J. Gruber, S. J. Brown and W. N. Goetzmann. *现代投资组合理论与投资分析*, 7th ed. New York: John Wiley & Sons, 2006.

Ervine, J. and A. Rudd. “指数期权：早期证据.” *《金融杂志》*, v. 40 (June 1985), pp. 743–756.

Evans, J. and S. Archer. “分散化与波动性降低：一项实证分析.” *《金融杂志》*, v. 23 (December 1968), pp. 761–767.

Fama, E. F. “有效资本市场：理论与实证工作回顾.” *《金融杂志》*, v. 25 (May 1970), pp. 383–417.

Feller, W. *概率论及其应用导论*, Vol. 1. New York: John Wiley and Sons, Inc., 1968.

Finnerty, J. “芝加哥期权交易所与市场效率.” *《金融与定量分析杂志》*, v. 13 (March 1978), pp. 28–38.

Francis, J. C. and S. H. Archer. *投资组合分析*. New York: Prentice-Hall, Inc., 1979.

Galai, D. and R. W. Masulis. “期权定价模型与股票风险因子.” *《金融经济学杂志》*, v. 3 (March 1976), pp. 53–81.

Galai, D., R. Geske and S. Givots. *期权市场*. Reading, MA: Addison-Wesley Publishing Company, 1988.

Gastineau, G. *股票期权手册*. New York: McGraw-Hill, 1979.

Geske, R. and K. Shastri. “近似估值法：替代期权估值技术的比较.” *《金融与定量分析杂志》*, v. 20 (March 1985), pp. 45–72.

Gressis, N., G. Philippatos and J. Hayya. “多期投资组合分析与市场组合的低效性.” *《金融杂志》*, v. 31 (September 1976), pp. 1115–1126.

Guerard, J. B. *投资组合构建手册：Markowitz 技术的现代应用*. New York: Springer, 2010.

Henderson, J. and R. Quandt. *微观经济理论：数学方法*, 3rd ed. New York: McGraw-Hill, 1980.

Hull, J. *期权、期货及其他衍生产品*, 6th ed. Upper Saddle River, New Jersey: Prentice Hall, 2005.

Jarrow, R. and S. Turnbull. *衍生证券*, 2nd ed. Cincinnati, OH: South-Western College Pub, 1999.

Jarrow, R. A. and A. Rudd. *期权定价*. Homewood, IL: Richard D. Irwin, 1983.

Lee, C. F. and A. C. Lee. *金融百科全书*. New York: Springer, 2006.

Lee, C. F. and Alice C. Lee. *金融百科全书*. New York, NY: Springer, 2006.

Lee, C. F. *定量金融与风险管理手册*. New York, NY: Springer, 2009.

Lee, C. F., A. C. Lee and J. C. Lee. *定量金融与风险管理手册*. New York: Springer, 2010.

Lee, C. F., J. C. Lee and A. C. Lee. *商业与金融经济统计学*. Singapore: World Scientific Publishing Co., 2013.

Levy, H. and M. Sarnat. “关于投资组合选择与投资者财富的注释.” *《金融与定量分析杂志》*, v. 6 (January 1971), pp. 639–642.

Lewis, A. L. “投资组合选择问题的简单算法.” *《金融杂志》*, v. 43 (March 1988), pp. 71–82.

Liaw, K. T. and R. L. Moy. *股票、债券、期货与期权 Irwin 指南*. New York: McGraw-Hill Co., 2000.

Lintner, J. “风险资产估值与股票投资组合及资本预算中风险投资的选择.” *《经济学与统计学评论》*, v. 47 (February 1965), pp. 13–27.

Macbeth, J. and L. Merville. “Black–Scholes 看涨期权定价模型的实证检验.” *《金融杂志》*, v. 34 (December 1979), pp. 1173–1186.

Maginn, J. L., D. L. Tuttle, J. E. Pinto and D. W. McLeavey. *管理投资组合：动态过程*, CFA Institute Investment Series, 3rd ed. New York: John Wiley & Sons, 2007.

Mao, J. C. F. *财务决策的定量分析*. New York: Macmillan, 1969.

Markowitz, H. M. “Markowitz 再探.” *《金融分析师杂志》*, v. 32 (September/October 1976), pp. 47–52.

Markowitz, H. M. “投资组合选择.” *《金融杂志》*, v. 7 (December 1952), pp. 77–91.

Markowitz, H. M. *投资组合选择与资本市场中的均值-方差分析*. New York: Blackwell, 1987.

Markowitz, H. M. *投资组合选择*. Cowles Foundation Monograph 16. New York: John Wiley and Sons, Inc., 1959.

Martin, A. D., Jr. “投资组合选择的数学规划.” *《管理科学》*, v. 1 (1955), pp. 152–166.

McDonald, R. L. *衍生产品市场*, 2nd ed. Boston, MA: Addison Wesley, 2005.

Merton, R. “有效投资组合前沿的解析推导.” *《金融与定量分析杂志》*, v. 7 (September 1972), pp. 1851–1872.

Merton, R. “理性期权定价理论.” *《贝尔经济学与管理科学杂志》*, v. 4 (Spring 1973), pp. 141–183.

Mossin, J. “最优多期投资组合策略.” *《商业杂志》*, v. 41 (April 1968), pp. 215–229.

Rendleman, R. J. Jr. and B. J. Barter. “两状态期权定价.” *《金融杂志》*, v. 34 (September 1979), pp. 1093–1110.

Ritchken, P. *期权：理论、策略与应用*. Glenview, IL: Scott, Foresman, 1987.

Ross, S. A. “论均值-方差方法在大型市场中的普遍有效性”，载于 W. F. Sharpe and C. M. Cootner, *金融经济学：纪念 Paul Cootner 论文集*, pp. 52–84. New York: Prentice-Hall, Inc., 1982.

Rubinstein, M. and H. Leland. “利用股票和现金头寸复制期权.” *《金融分析师杂志》*, v. 37 (July/August 1981), pp. 63–72.

Rubinstein, M. and J. Cox. *期权市场*. Englewood Cliffs, NJ: Prentice-Hall, 1985.

Sears, S. and G. Trenepohl. “期权中的投资组合风险度量.” *《金融与定量分析杂志》*, v. 17 (September 1982), pp. 391–410.

Sharpe, W. F. *投资组合理论与资本市场*. New York: McGraw-Hill, 1970.

Simkowitz, M. A. and W. L. Beedles. “三阶矩世界中的分散化.” *《金融与定量分析杂志》*, v. 13 (1978), pp. 927–941.

Smith, C. “期权定价：综述.” *《金融经济学杂志》*, v. 3 (January 1976), pp. 3–51.

Stoll, H. “看跌期权与看涨期权价格之间的关系.” *《金融杂志》*, v. 24 (December 1969), pp. 801–824.

Summa, J. F. and J. W. Lubow. *期货期权*. New York: John Wiley & Sons, 2001.

Trenepohl, G. “上市期权权利金与 Black–Scholes 模型价格的比较：1973–1979.” *《金融研究杂志》*, v. 4 (Spring 1981), pp. 11–20.

Von Neumann, J. and O. Morgenstern. *博弈论与经济行为*, 2nd ed. Princeton, NJ: Princeton University Press, 1947.

Wackerly, D., W. Mendenhall and R. L. Scheaffer. *应用数理统计*, 7th ed. California: Duxbury Press, 2007.

Weinstein, M. “债券系统性风险与期权定价模型.” *《金融杂志》*, v. 38 (December 1983), pp. 1415–1430.

Welch, W. *看跌与看涨期权交易策略*. Cambridge, MA: Winthrop, 1982.

Whaley, R. “支付股息股票的美式看涨期权估值：实证检验.” *《金融经济学杂志》*, v. 10 (March 1982), pp. 29–58.

Zhang, P. G. *奇异期权：第二代期权指南*, 2nd ed. Singapore: World Scientific, 1998.

## 10.1 引言

本章将介绍蒙特卡洛模拟，这是一种问题解决技术。该技术可以通过使用随机变量（称为模拟）来近似特定结果的概率。蒙特卡洛模拟以摩纳哥的城市命名。该地区的主要吸引力在于拥有赌场，提供如骰子、轮盘赌和老虎机等博彩游戏。这些机会游戏存在随机行为。

在期权定价方法中，我们可以使用蒙特卡洛模拟来生成标的资产价格路径，从而确定今日的期权价格。首先，我们将介绍如何使用Excel模拟股票价格并获得期权价格。其次，我们还将介绍提高模拟效率的不同方法，包括对偶变量和拟蒙特卡洛模拟。最后，我们将蒙特卡洛模拟应用于路径依赖期权。

本章可分为以下几个部分。在第10.2节中，我们讨论蒙特卡洛模拟；在第10.3节中，我们讨论对偶变量；在第10.4节中，我们讨论拟蒙特卡洛模拟。在第10.5节中，我们讨论应用；最后，在第10.6节中，我们对本章进行总结。

## 10.2 蒙特卡洛模拟

蒙特卡洛模拟的优点在于其通用性和相对易于使用。例如，它可以考虑奇异期权的许多复杂特征，并且适合处理高维问题。然而，将模拟应用于美式期权是困难的。模拟是随时间向前推进的，但建立最优行权策略需要随时间向后回溯。

首先，我们通过蒙特卡洛模拟生成资产价格路径。为方便起见，我们回顾一下资产价格的几何布朗运动。几何布朗运动是股票价格过程的标准假设。这一股票过程在约翰·赫尔的教材中得到了合理的解释。从数学上讲，资产价格 $S(t)$，具有漂移 $\mu$ 和波动率 $\sigma$：

$dS = \mu Sdt + \sigma Sdz,$

其中 $dz$ 是布朗运动，$\varepsilon$ 是标准正态随机变量，$dt$ 是非常短的时间，$\delta t$ 可以是任何时间段。

利用伊藤引理，我们可以得到对数股票价格下的随机过程：

$d\ln S = (\mu - 0.5\sigma^2)dt + \sigma dz.$

由于漂移项和扩散项中没有股票价格，我们可以离散化时间段，得到如下股票价格过程：

$\ln S(t + \delta t) - \ln S(t) = (\mu - 0.5\sigma^2)\delta t + \sigma \sqrt{\delta t}\varepsilon.$

我们也可以用另一种形式表示股票价格过程：

$S(t + \delta t) = S(t)\exp\left[(\mu - 0.5\sigma^2)\delta t + \sigma \sqrt{\delta t}\varepsilon\right].$

为了生成股票价格过程，我们可以使用下面的子程序：

### 蒙特卡洛模拟

### 模拟资产价格动态

| 参数 | 值 |
|-----------|-------|
| S(当前股价)= | 42 |
| X(期权行权价)= | 40 |
| r(无风险利率)= | 0.1 |
| q(股息收益率)= | 0.05 |
| σ(股票波动率)= | 0.2 |
| T-t(期权到期日 - 当前时间)= | 0.5 |
| NSteps | 100 |

| NSteps | 股票价格 | 股票价格 2 | 股票价格 3 |
|--------|-------------|---------------|---------------|
| 1 | 42 | 42 | 42 |
| 2 | 41.6089 | 42.3015 | 42.27209 |
| 3 | 41.63565 | 42.39721 | 43.0486 |
| 4 | 42.36773 | 42.52205 | 43.01095 |
| 5 | 41.61122 | 42.8999 | 44.23278 |
| 6 | 42.04026 | 41.72341 | 44.7916 |
| 7 | 41.94178 | 41.84066 | 44.49106 |
| 8 | 40.71659 | 42.41629 | 44.58056 |
| 9 | 39.9679 | 42.9074 | 44.48236 |

蒙特卡洛期权估价的核心是生成股票价格的随机过程。期权到期时（时间T）标的股票价格的随机方程如下：

$S_T = S_0 \exp\left[(\mu - 0.5\sigma^2)T + \sigma \sqrt{T}\epsilon\right]$

相关的欧式期权收益取决于风险中性世界中 $S_T$ 的期望值。因此，用于风险中性估价的 $S_T$ 随机方程采取以下形式：

$S_T = S_0 \exp\left[(r - q - 0.5\sigma^2)T + \sigma \sqrt{T}\epsilon\right]$

上面概述的股票价格过程与二叉树估价所假设的过程相同。RAND 函数生成在 [0, 1] 范围内均匀分布的随机数。将其输出视为累积概率，NORMSINV 函数将其转换为标准正态变量值，主要介于 -3 和 3 之间。然后使用随机正态样本（$\epsilon$ 的值）来生成股票价格和相应的期权收益。

在欧式期权定价中，我们需要估计期权折现收益的期望值：

$f = e^{-rT}\mathbb{E}(f_T)$
$= e^{-rT}\mathbb{E}\left[\max(S_T - X, 0)\right]$
$= e^{-rT}\mathbb{E}\left[\max\left(S_0 \exp\left[(r - q - 0.5\sigma^2)T + \sigma\sqrt{T}\epsilon\right] - X, 0\right)\right]$

模拟收益的标准差除以试验次数的平方根相对较大。为了提高蒙特卡洛估值估计的精度，必须增加模拟试验次数。
我们可以在 Excel 工作表中复制期权到期日的许多股票价格。

使用 Excel 的 RAND() 函数，我们可以生成一个均匀随机数，例如单元格 E8。我们在工作表中模拟 100 个随机数。接下来，我们使用 NORMSINV 函数将均匀随机数转换为标准正态随机数，放入单元格 F8。然后，使用随机正态样本根据公式生成股票价格，例如 G8。G8 中的股票价格公式为：

$= \$B\$3 * EXP((\$B\$5 - \$B\$6 - 0.5 * \$B\$7^2) * \$B\$8 + \$B\$7 * SQRT(\$B\$8) * F8)$

最后，单元格 H8 中相应的看涨期权收益为：

$= MAX(G8 - \$B\$4, 0)$

100 个模拟期权收益平均值的折现值就是蒙特卡洛模拟估计的看涨期权价值。在 Excel 中按下 F9，我们可以生成另外 100 次试验和另一次蒙特卡洛模拟。H3 中由蒙特卡洛模拟估计的看涨期权公式为：

$= EXP(-\$B\$5 * \$B\$8) * AVERAGE(H8 : H107)$

H3 中的值为 5.49。与真实的布莱克-斯科尔斯看涨期权价值相比，存在一些差异。为了提高蒙特卡洛估计的精度，必须增加模拟试验次数。
我们可以编写一个基础蒙特卡洛模拟的函数。

```vba
' 用于看涨期权的蒙特卡洛模拟
Function MCCall(S, X, r, q, T, sigma, NRepl)
    Dim nuT, siT, Sum, randns, ST, payoff
    Dim i As Integer
    Randomize
    nuT = (r - q - 0.5 * sigma ^ 2) * T
    siT = sigma * Sqr(T)
    Sum = 0
    For i = 1 To NRepl
        randns = Application.NormSInv(Rnd)
        ST = S * Exp(nuT + randns * siT)
        payoff = Application.Max((ST - X), 0)
        Sum = Sum + payoff
    Next i
    MCCall = Exp(-r * T) * Sum / NRepl
End Function
```

使用此函数，我们可以获得由蒙特卡洛模拟计算出的期权价格。我们也可以改变不同的重复次数以获得更高效的期权价格。如下所示。

K3 中用于欧式看涨期权的蒙特卡洛模拟为：

= MCCall(B3, B4, B5, B6, B8, B7, 1000)。

在这种情况下，我们重复 1000 次以获得看涨期权价值。K3 中的值为 5.2581，比布莱克-斯科尔斯的值 5.34 更接近。

## 10.3 对偶变量

除了增加试验次数外，我们还有另一种提高蒙特卡洛估计精度的方法：对偶变量。对偶变量法是蒙特卡洛方法中使用的一种方差缩减技术。蒙特卡洛估计（使用对偶变量）的标准误差显著低于未控制抽样方法的标准误差。因此，对偶变量法降低了模拟结果的方差，提高了模拟效率。

对偶变量技术包括对于获得的每一个样本路径，取其对偶路径。假设我们有两个随机样本 X₁ 和 X₂：

$X_1(1), X_1(2), ..., X_1(n)$
$X_2(1), X_2(2), ..., X_2(n).$

我们想要估计

$\theta = E[h(X)].$

一个无偏估计量为

$X(i) = (X_1(i) + X_2(i)) / 2.$

因此，

$var\left[\sum X(i)/n\right]$

$= var[X(i)] / n$

$= \left(var[X_1(i)] + var[X_2(i)] + 2cov[X_1(i), X_2(i)]\right) / 4n < var[X_1(i)] / n.$

为了减少样本均值的方差，我们应该取 $cov[X_1(i), X_2(i)] < var[X_i(i)]$。在对偶方法中，我们将选择第二个样本的方式使得 X₁ 和 X₂ 不是独立同分布的，但 $cov(X_1, X_2)$ 为负。结果，方差得以减小。

对偶方法有两个优点。首先，它减少了生成 N 条路径所需的正态样本数量。其次，它减少了样本路径的方差，提高了精度。需要记住的一个重要点是，当某些单调性条件不满足时，对偶抽样可能无法带来方差缩减。

我们使用电子表格实现对偶方法，如下所示。G8 中的股票价格为：

$= \$B\$3 * EXP((\$B\$5 - \$B\$6 - 0.5 * \$B\$7^2) * \$B\$8 + \$B\$7 * SQRT(\$B\$8) * F8).$

对偶变量法在 J8 中生成另一个股票价格，其值为：

$= \$B\$3 * EXP((\$B\$5 - \$B\$6 - 0.5 * \$B\$7^2) * \$B\$8 + \$B\$7 * SQRT(\$B\$8) * (-F8)).$

这两个公式中最重要的部分是随机变量。第一个使用 F8，另一个使用 -F8。

H4中利用对偶变量法估计的看涨期权价值为

= EXP(-$B$5 * $B$8) * AVERAGE(M8:M107)。

我们还在I3和I4中计算了蒙特卡洛模拟与对偶变量法的标准差。对偶变量法的标准差小于蒙特卡洛模拟的标准差。

此外，我们可以为对偶变量法编写一个函数，以提高蒙特卡洛估计的精度。以下是代码：

```
' 蒙特卡洛模拟与看涨期权的对偶变量法
Function MCCallAnti(S, X, r, q, T, sigma, NRepl)
    Dim nuT, siT, Sum, randns, ST1, ST2, payoff1, payoff2
    Dim i As Integer
    Randomize
    nuT = (r - q - 0.5 * sigma ^ 2) * T
    siT = sigma * Sqr(T)
    Sum = 0
    For i = 1 To NRepl
        randns = Application.NormSInv(Rnd)
        ST1 = S * Exp(nuT + randns * siT)
        ST2 = S * Exp(nuT - randns * siT)
        payoff1 = Application.Max((ST1 - X), 0)
        payoff2 = Application.Max((ST2 - X), 0)
        Sum = Sum + 0.5 * (payoff1 + payoff2)
    Next i
    MCCallAnti = Exp(-r * T) * Sum / NRepl
End Function
```
我们可以在工作表中直接使用此函数来获取对偶变量法的估计值。更改模拟次数后，我们可以得到不同模拟次数下的期权价格。

![](img/2631152e20bb00adcf47c6dc0a608814_238_0.png)

K4中对偶变量法的看涨期权价值公式为 $= MCCallAnti(B3, B4, B5, B6, B8, B7, 1000)$。
K4中的值比通过100次蒙特卡洛模拟（K3）估计的值更接近Black–Scholes模型（K5）的结果。

## 10.4 准蒙特卡洛模拟

准蒙特卡洛模拟是另一种提高蒙特卡洛效率的方法。这种模拟方法是一种利用低差异序列（也称为拟随机序列或亚随机序列）来解决某些其他问题的方法。这与常规的基于伪随机数序列的蒙特卡洛模拟形成对比。为了生成U(0,1)变量，标准方法基于线性同余生成器（LCGs）。LCG是一个给定初始值 $z_0$ 并通过公式生成下一个数的过程。公式为 $z_i = (a * z_{i-1} + c)(modm)$。
例如，15 mod 6 = 3（整数除法的余数）。然后均匀随机数为 $U_i = \frac{z_i}{m}$。
这个序列没有任何随机性。首先，它必须从一个初始数字 $z_0$（种子）开始。其次，生成器是周期性的。

逆变换是将均匀变量转换为正态变量的一种通用方法。由于没有已知的解析形式，我们无法高效地反演正态分布函数。一种在一些教科书中仍被建议的旧式方法是利用中心极限定理，通过将适当数量的均匀变量求和来生成正态随机数。计算效率将限制均匀变量的数量。另一种方法是Box–Muller方法。考虑两个独立变量 X,Y $\sim$ N(0,1)，并令 (R,$\theta$) 为笛卡尔坐标 (X,Y) 在平面上的极坐标，使得

$d = R^2 = X^2 + Y^2$
$\theta = \tan^{-1} \frac{Y}{X}$

Box–Muller算法可以表示如下：

1.  生成两个独立的均匀随机变量 U1 和 U2 $\sim$ U(0,1)。
2.  设置 R$^2$ = -2*log(U1) 和 $\theta$ = 2$\pi$*U2。
3.  设置 X = R*cos$\theta$ 和 Y = R*sin$\theta$，则 X $\sim$ N(0,1) 且 Y $\sim$ N(0,1) 是独立的标准正态变量。

以下是生成Box–Muller正态随机数的VBA函数：

```
' Box Muller 变换 1
Function BMNormSInv1(x1 As Double, x2 As Double) As Double
    Dim vlog, norm1
    vlog = Sqr(-2 * Log(x1))
    norm1 = vlog * Cos(2 * Application.Pi() * x2)
    BMNormSInv1 = norm1
End Function
```
由LCG或更复杂算法生成的随机数根本不随机。因此，可以尝试设计在某种意义上均匀分布的替代性确定性数字序列。通过定义数字序列的差异度，可以使这个想法更加精确。选择过程中的唯一技巧是记住所有先前选择的数值，以便选择每个新数字。使用拟随机抽样意味着任何基于样本的估计的误差与1/n成正比，而不是与1/√n成正比。

有许多拟随机序列（低差异序列），如Halton序列、Sobol序列、Faure序列和Niederreiter序列。例如，Halton序列是根据一种使用素数作为基数的确定性方法构造的。以下是一个创建基数为2的Halton序列的简单示例：

1.  将整数 n 表示为基数为 b 的数，其中 b 是一个素数：

$$n = (...d_4 d_3 d_2 d_1 d_0)_b = \sum_{k=0}^{m} d_k b^k.$$

例如，$4 = (100)_2 = 1 * 2^2 + 0 * 2^1 + 0 * 2^0$。

2.  反转数字顺序并添加一个小数点以获得单位区间内的数字：

$$h(n, b) = (0.d_0 d_1 d_2 d_3 d_4 ...)_b = \sum_{k=0}^{m} d_k b^{-k+1}.$$

例如，$(0.001)_2 = 1 * \frac{1}{2^3} + 0 * \frac{1}{2^2} + 0 * \frac{1}{2} = \frac{1}{8}$。

因此，我们得到Halton序列：

| n : | 1 | 2 | 3 | 4 | 5 | 6 | 7 | ... |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| h(n, 2) : | 1/2 | 1/4 | 3/4 | 1/8 | 5/8 | 3/8 | 7/8 | ... |

以下是生成Halton序列的函数：

```
' Halton序列
Function Halton(n, b) As Double
    Dim h As Double, f As Double
    Dim n1 As Integer, n0 As Integer, r As Integer
    n0 = n
    h = 0
    f = 1 / b
    Do While n0 > 0
        n1 = Int(n0 / b)
        r = n0 - n1 * b
        h = h + f * r
        f = f / b
        n0 = n1
    Loop
    Halton = h
End Function
```
在工作表中使用此函数，我们可以获得由Halton函数生成的序列号。此外，我们可以更改素数以获得不同基数的Halton数。

B4中Halton数的公式为

$$= \text{halton}(A4, 2)$$

这是基数为2时的第16个数字。我们可以将基数更改为7，如C4所示。

由Halton或随机生成器生成的两个独立数字可以构造一个联合分布。结果如下图所示。我们可以看到，从Halton序列生成的数字比从Excel随机生成器生成的数字具有更大的差异性。

![](img/2631152e20bb00adcf47c6dc0a608814_241_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_241_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_241_2.png)

我们可以使用Halton序列和Box-Muller方法生成正态随机数，并创建期权到期时的股票价格。然后我们可以估计今天的期权价格。这个估计过程被称为准蒙特卡洛模拟。以下函数可以完成此任务：

```
' 看涨期权的准蒙特卡洛模拟
Function QMCCallBM(S, X, r, q, T, sigma, NRepl)
    Dim nuT, siT, sum, ST1, qrandns1, ST2, qrandns2, NRepl1
    Dim i As Integer, iskip As Integer
    nuT = (r - q - 0.5 * sigma ^ 2) * T
    siT = sigma * Sqr(T)
    iskip = (2 ^ 4) - 1
    sum = 0
    NRepl1 = Application.Ceiling(NRepl / 2, 1)
    For i = 1 To NRepl1
        qrandns1 = BMNormSInv1(Halton(i + iskip, 2), Halton(i + iskip, 3))
        ST1 = S * Exp(nuT + qrandns1 * siT)
        qrandns2 = BMNormSInv2(Halton(i + iskip, 2), Halton(i + iskip, 3))
        ST2 = S * Exp(nuT + qrandns2 * siT)
        sum = sum + 0.5 * (Application.Max((ST1 - X), 0) + Application.Max((ST2 - X), 0))
    Next i
    QMCCallBM = Exp(-r * T) * sum / NRepl1
End Function
```
Halton序列具有所需的特性。任何基于样本的估计的误差与1/M成正比，而不是与1/√M成正比，其中M是样本数量。我们在不同的模拟次数下比较了蒙特卡洛估计、对偶变量法和准蒙特卡洛估计。在下表中，我们使用了不同的模拟次数（100，200，... 2000）为期权定价。下图是结果。

| Nrepl | BS MC | MCAnti | QMC | (H) |
|-------|-------|--------|-----|-----|
| 100 | 5.34 | 5.478248 | 5.2816729 | 5.1949247 |
| 200 | 5.34 | 5.212543 | 5.2906935 | 5.2841663 |
| 300 | 5.34 | 5.037492 | 5.2282194 | 5.3234967 |
| 400 | 5.34 | 5.26393 | 5.3835976 | 5.3129156 |
| 500 | 5.34 | 4.978865 | 5.4134237 | 5.3424665 |
| 600 | 5.34 | 5.167096 | 5.2862442 | 5.3326006 |
| 700 | 5.34 | 5.471944 | 5.3132393 | 5.3298884 |
| 800 | 5.34 | 5.544105 | 5.4307476 | 5.350069 |
| 900 | 5.34 | 4.762352 | 5.3402797 | 5.341659 |
| 1000 | 5.34 | 5.4609 | 5.3118403 | 5.3427756 |
| 1100 | 5.34 | 5.169199 | 5.2628964 | 5.3340014 |
| 1200 | 5.34 | 5.243488 | 5.3207109 | 5.3478211 |
| 1300 | 5.34 | 5.357539 | 5.4009354 | 5.3423465 |
| 1400 | 5.34 | 5.427147 | 5.3715679 | 5.3373951 |
| 1500 | 5.34 | 5.17381 | 5.3342846 | 5.3340216 |
| 1600 | 5.34 | 5.274869 | 5.3494965 | 5.3410359 |
| 1700 | 5.34 | 5.446571 | 5.3303825 | 5.3453024 |
| 1800 | 5.34 | 5.447715 | 5.3858262 | 5.3435234 |
| 1900 | 5.34 | 5.242625 | 5.3338975 | 5.338621 |
| 2000 | 5.34 | 5.232659 | 5.3553638 | 5.3339748 |

![](img/2631152e20bb00adcf47c6dc0a608814_243_0.png)

## 10.5 应用

在E列中，我们使用了布莱克-舒尔斯函数 `BSCall (S, X, r, q, T, sigma)`，该函数被用作基准。F列使用了蒙特卡洛模拟函数 `MCCall(S, X, r, q, T, sigma, NRepl)`。G列的看涨期权价值是通过**对偶变量法**函数 `MCCallAnti(S, X, r, q, T, sigma, NRepl)` 评估的。H列使用了**拟蒙特卡洛模拟**函数 `QMCCallBM(S, X, r, q, T, sigma, NRepl)`。

可以对不同蒙特卡洛模拟的相对收敛性进行比较。E3:H22范围内的数据可用于制图。结果如下图所示。

在上图中，我们可以看到蒙特卡洛估计值比对偶变量法和拟蒙特卡洛估计值波动更大。

二叉树方法非常适合为美式期权定价。然而，蒙特卡洛模拟适合为**路径依赖型期权**估值。在本节中，我们介绍蒙特卡洛模拟在路径依赖型期权中的应用。

**障碍期权**是路径依赖型期权的一种，其收益取决于标的资产价格在特定时间段内是否达到某个特定水平。障碍期权有多种不同类型。它们可以分为敲出期权或敲入期权。这里我们以**向下敲出看跌期权**为例。

向下敲出看跌期权是一种如果资产价格跌破障碍价 $S_b$（$S_b < S_0$ 且 $S_b < X$）即失效的看跌期权。

> $P = P_{di} + P_{do}.$

原则上，障碍价可以连续监控；实际上，可能会采用定期监控。如果障碍价可以连续监控，对于某些障碍期权，存在解析定价公式：

> $P_{do} = Xe^{-rT} \{ N(d_4) - N(d_2) - a[N(d_7) - N(d_5)] \} - S_0 e^{-qT} \{ N(d_3) - N(d_1) - b[N(d_8) - N(d_6)] \}$

$$a = (S_b/S_0)^{-1+2r/\sigma^2}$$
$$b = (S_b/S_0)^{1+2r/\sigma^2}$$
$$d_1 = [\ln(S_0/X) + (r - q + \sigma^2/2)T]/(\sigma\sqrt{T})$$
$$d_2 = d_1 - \sigma\sqrt{T}$$
$$d_3 = [\ln(S_0/S_b) + (r - q + \sigma^2/2)T]/(\sigma\sqrt{T})$$
$$d_4 = d_3 - \sigma\sqrt{T}$$
$$d_5 = [\ln(S_0/S_b) - (r - q - \sigma^2/2)T]/(\sigma\sqrt{T})$$
$$d_6 = d_5 - \sigma\sqrt{T}$$
$$d_7 = [\ln(S_0X/S_b^2) - (r - q - \sigma^2/2)T]/(\sigma\sqrt{T})$$
$$d_8 = d_7 - \sigma\sqrt{T}$$

例如，一个行权价为 X、在 T 时间单位后到期、障碍价设为 $S_b$ 的向下敲出看跌期权，其中 $S_0$、r、q、$\sigma$ 具有常规含义。
为此，我们可以使用下面的代码生成一个函数：

```
'向下敲出看跌期权
Function DOPut(S, X, r, q, T, sigma, Sb)
    Dim NDOne, NDTwo, NDThree, NDFour, NDFive, NDSix, NDSeven, NDEight,
    a, b, DOne, DTwo, DThree, DFour, DFive, DSix, DSeven, DEight
    a = (Sb / S) ^ (-1 + (2 * r / sigma ^ 2))
    b = (Sb / S) ^ (1 + (2 * r / sigma ^ 2))
    DOne = (Log(S / X) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    DTwo = (Log(S / X) + (r - q - 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    DThree = (Log(S / Sb) + (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    DFour = (Log(S / Sb) + (r - q - 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    DFive = (Log(S / Sb) - (r - q - 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    DSix = (Log(S / Sb) - (r - q + 0.5 * sigma ^ 2) * T) / (sigma * Sqr(T))
    DSeven = (Log(S * X / Sb ^ 2) - (r - q - 0.5 * sigma ^ 2) *T) / (sigma * Sqr(T))
    DEight = (Log(S * X / Sb ^ 2) - (r - q + 0.5 * sigma ^ 2) *T) / (sigma * Sqr(T))
    NDOne = Application.NormSDist(DOne)
    NDTwo = Application.NormSDist(DTwo)
    NDThree = Application.NormSDist(DThree)
    NDFour = Application.NormSDist(DFour)
    NDFive = Application.NormSDist(DFive)
    NDSix = Application.NormSDist(DSix)
    NDSeven = Application.NormSDist(DSeven)
    NDEight = Application.NormSDist(DEight)
    DOPut = X * Exp(-r * T) * (NDFour - NDTwo - a * (NDSeven - NDFive))
    - S * Exp(-q * T) * (NDThree - NDOne - b * (NDEight - NDSix))
End Function
```

## 10.5 应用

239

障碍期权的性质通常与普通香草期权有很大不同。例如，有时希腊字母 **vega**（波动率敏感度）为负。下表展示了这种现象。

![](img/2631152e20bb00adcf47c6dc0a608814_245_0.png)

单元格 E5 中向下敲出看跌期权的公式为：
`= DOPut($B$3, $B$4, $B$5, $B$6, $B$8, E4, $E$2)`

随着波动率增加，向下敲出看跌期权的价格可能会下降，因为股票更容易跌破障碍价。我们可以在下图中看到这种效应。当波动率从 0.1 增加到 0.2 时，障碍期权价格上升。然而，当波动率从 0.2 增加到 0.3 时，障碍期权价格下降。

然而，连续监控的障碍期权是理论性的。实际上，我们只能考虑定期监控的向下敲出看跌期权，假设在每个交易日结束时检查障碍价。为了给障碍期权定价，我们必须生成股票价格路径，而不仅仅是到期价格。以下是用于在随机数和**哈尔顿序列（Halton's sequence）**下生成两种资产价格路径的函数：

```
vba
`随机资产路径
Function AssetPaths(S, r, q, T, sigma, NSteps, NRepl)
    Dim dt, nut, sit
    Dim i, j As Integer
    Dim spath()
    Randomize
    dt = T / NSteps
    nut = (r - q - 0.5 * sigma ^ 2) * dt
    sit = sigma * Sqr(dt)
    ReDim spath(NSteps, 1 To NRepl)
    For j = 1 To NRepl
        spath(0, j) = S
        For i = 1 To NSteps
            randns = Application.NormSInv(Rnd)
            spath(i, j) = spath(i - 1, j) * Exp(nut + randns * sit)
        Next i
    Next j
    AssetPaths = spath
End Function
```

```
vba
` 哈尔顿资产路径
Function AssetPathsHalton(S, r, q, T, sigma, NSteps, NRepl)
    Dim dt, nut, sit
    Dim i, j As Integer
    Dim spath()
    Randomize
    dt = T / NSteps
    nut = (r - q - 0.5 * sigma ^ 2) * dt
    sit = sigma * Sqr(dt)
    ReDim spath(NSteps, 1 To NRepl)
    For j = 1 To NRepl
        spath(0, j) = S
        For i = 1 To NSteps
            randns = Application.NormSInv(Halton((j - 1) * NSteps + i + 16, 13))
            spath(i, j) = spath(i - 1, j) * Exp(nut + randns * sit)
        Next i
    Next j
    AssetPathsHalton = spath
End Function
```

其中，`NSteps` 是从现在到期权到期的时间间隔数，`NRepl` 是要模拟的重复次数。输入参数后，我们就可以得到股票价格路径。下面我们为每种方法复制三条股票价格路径。每条路径有 20 个时间间隔。

![](img/2631152e20bb00adcf47c6dc0a608814_247_0.png)

因为该函数的输出是一个矩阵，我们应该按照以下步骤生成结果。首先，选择您希望输入数组公式的单元格范围，在此示例中为 D1:F21。其次，输入要使用的公式，在此示例中为 `AssetPaths(B3,B5,B6,B8,B7,20,3)`。最后，按 `Ctrl + Shift + Enter`。

现在，我们可以使用蒙特卡洛模拟来计算向下敲出看跌期权的价格。以下函数可以帮助我们完成此任务：

```
vba
'向下敲出看跌期权蒙特卡洛模拟
Function DOPutMC(S, X, r, q, T, sigma, Sb, NSteps, NRepl)
    Dim payoff, sum
    Dim spath()
    ReDim spath(NSteps, 1 To NRepl)
    sum = 0
    spath = AssetPaths(S, r, q, T, sigma, NSteps, NRepl)
    For j = 1 To NRepl
        payoff = Application.Max(X - spath(NSteps, j), 0)
        For i = 1 To NSteps
            If spath(i, j) <= Sb Then
                payoff = 0
                i = NSteps
            End If
        Next i
        sum = sum + payoff
    Next j
    DOPutMC = Exp(-r * T) * sum / NRepl
End Function
```

使用此函数，我们可以在工作表中向函数输入参数。或者，我们也可以直接在工作表中生成股票价格过程。下图展示了这两种结果。

![](img/2631152e20bb00adcf47c6dc0a608814_248_0.png)

工作表中单元格 H3 估算的公式为：
`= AVERAGE(D13 : D1012) * EXP(-$B$5 * $B$8)`
用户自定义 VBA 函数在单元格 H4 中的估算公式为：
`= DOPutMC(B3, B4, B5, B6, B8, B7, B17, B15, B16)`
如果你想知道股票价格跨越障碍的次数，下面的函数可以完成这项工作：

## 下敲障碍期权蒙特卡洛模拟与穿越次数

```
Function DOPutMC_2(S, X, r, q, T, sigma, Sb, NSteps, NRepl)
    Dim payoff, Sum, cross
    Dim temp(1)
    Dim spath()
    ReDim spath(NSteps, 1 To NRepl)
    Sum = 0
    cross = 0
    spath = AssetPaths(S, r, q, T, sigma, NSteps, NRepl)
    For j = 1 To NRepl
        payoff = Application.Max(X - spath(NSteps, j), 0)
        For i = 1 To NSteps
            If spath(i, j) <= Sb Then
                payoff = 0
                i = NSteps
                cross = cross + 1
            End If
        Next i
        Sum = Sum + payoff
    Next j
    temp(0) = Exp(-r * T) * Sum / NRepl
    temp(1) = cross
    DOPutMC_2 = temp
End Function
```

使用上述函数，我们可以在单元格 H5:I5 中得到两个结果。H5 是下敲障碍期权的价值，I5 是价格穿越障碍的次数。单元格 H5:I5 中期权价格和穿越次数的公式为：`= DOPutMC_2(B3,B4,B5,B6,B8,B7, B17,B15,B16)`。

我们应该先选中区域 H5:I5，然后输入公式。最后，按下 [ctrl] + [shift] + [enter]。这样我们就能得到结果。为了看到不同的穿越次数，我们设置了两个障碍值 Sb。第一种情况，Sb 等于 5。因为在此情况下障碍 Sb 为 5，远低于行权价和股票价格，所以没有价格穿越障碍。

![](img/2631152e20bb00adcf47c6dc0a608814_250_0.png)

在第二种情况下，Sb 等于 35。我们可以看到，在这种情况下，Sb = 35 接近行权价 40。因此，股票价格穿越障碍 95 次。

![](img/2631152e20bb00adcf47c6dc0a608814_250_1.png)

## 10.6 总结

蒙特卡洛模拟包含使用随机数来生成随机股票价格。传统上，我们使用 Excel 中的随机生成器 `rand()`。然而，运行蒙特卡洛模拟需要花费大量时间。在本章中，我们引入了对偶变量以提高模拟效率。此外，由于随机生成器产生的随机数不具有低差异性，我们生成了霍尔顿序列，这是一种非随机数，并使用 Box-Muller 变换生成正态样本。然后我们可以运行拟蒙特卡洛模拟，这能产生更小的估计误差。在应用部分，我们将蒙特卡洛模拟应用于路径依赖期权。我们模拟所有基础资产的价格过程来定价障碍期权，这是路径依赖期权的一种。

## 附录 10.1：EXCEL 代码——股票价格路径

```
vba
'通过蒙特卡洛模拟生成股票价格路径的原生代码
Sub shareprice()
    Dim nudt, sidt, Sum, randns
    Dim i As Integer
    Randomize
    Range("A15:d200").Select
    Selection.ClearContents
    S = Cells(4, 2)
    X = Cells(5, 2)
    r = Cells(6, 2)
    q = Cells(7, 2)
    T = Cells(9, 2)
    sigma = Cells(8, 2)
    NSteps = Cells(11, 2)
    nudt = (r - q - 0.5 * sigma ^ 2) * (T / NSteps)
    sidt = sigma * Sqr(T / NSteps)
    Sum = 0
    Cells(14, 1) = Cells(11, 1)
    Cells(14, 2) = "stock price 1"
    Cells(14, 3) = "stock price 2"
    Cells(14, 4) = "stock price 3"
    Cells(15, 1) = 1
    Cells(15, 2) = Cells(4, 2)
    Cells(15, 3) = Cells(4, 2)
    Cells(15, 4) = Cells(4, 2)
    For i = 2 To NSteps
        randns = Application.NormSInv(Rnd)
        Cells(14 + i, 2) = Cells(14 + i - 1, 2) * Exp(nudt + randns * sidt)
        randns = Application.NormSInv(Rnd)
        Cells(14 + i, 3) = Cells(14 + i - 1, 3) * Exp(nudt + randns * sidt)
        randns = Application.NormSInv(Rnd)
        Cells(14 + i, 4) = Cells(14 + i - 1, 4) * Exp(nudt + randns * sidt)
        Cells(14 + i, 1) = i
    Next i
End Sub
```

## 参考文献

Boyle, Phelim P. "Options: A monte carlo approach." Journal of financial economics 4.3 (1977): 323-338

Boyle, Phelim, Mark Broadie, and Paul Glasserman. "Monte Carlo methods for security pricing." Journal of economic dynamics and control 21.8 (1997): 1267-1321.

Joy, Corwin, Phelim P. Boyle, and Ken Seng Tan. "Quasi-Monte Carlo methods in numerical finance." Management Science 42.6 (1996): 926–938.

Wilmott, Paul. Paul Wilmott on quantitative finance. John Wiley & Sons, 2013.

Hull, John C. Options, Futures, and Other Derivatives. Prentice Hall, 2015

## 网上资源

http://roth.cs.kuleuven.be/wiki/Main_Page

## 第三部分

## Python、机器学习在金融衍生品与风险管理中的应用

## 11.1 引言

回归的目标是将目标值 $y$ 预测为 $d$ 维输入变量 $\boldsymbol{x}$ 的函数 $f(\boldsymbol{x})$，其中底层函数 $f$ 未知 (Altman and Krzywinski 2015)。回归的例子包括使用通货膨胀 $\boldsymbol{x}$ 预测 GDP，或者使用患者的 X 光图像 $\boldsymbol{x}$ 预测是否患癌 ($y=0,1$)。前者是目标变量 $y$ 连续的回归问题示例，而第二个例子是分类问题。无论哪种情况，我们的目标都是为每个输入 $\boldsymbol{x}$ 选择一个特定的函数 $f(\boldsymbol{x})$。多项式是代理底层函数 $f$ 的一大类函数的特定例子。一个更有用的函数类被称为一组基函数的线性组合，这些函数在参数上是线性的，但在输入变量上是非线性的，这为估计和预测提供了简单的解析性质。

为了选择底层函数的 $f(\boldsymbol{x})$，我们会产生一个损失 $L[y, f(\boldsymbol{x})]$，最优函数 $f(\boldsymbol{x})$ 是使损失函数最小化的那个。然而，损失函数 $L$ 取决于问题是具有连续目标变量的回归还是分类 (Altman and Krzywinski 2015)。在下一节中，我们从前者开始。在下文中，我们将从具有连续目标变量 $y$ 的回归问题开始，其中底层函数 $f$ 被建模为一组基函数的线性组合。

本章分为以下部分。第 11.2 节讨论损失函数和最小二乘，第 11.3 节讨论正则化最小二乘——岭回归和 Lasso 回归，第 11.4 节讨论用于分类的逻辑回归：一种判别模型。第 11.5 节讨论 K 折交叉验证，第 11.6 节讨论基函数的类型。第 11.7 节考察分类中的准确度度量，第 11.8 节是一个 Python 编程示例。最后，第 11.9 节对本章进行总结。

## 11.2 损失函数与最小二乘

考虑一个包含 $N$ 个样本的训练数据集，其输入为 $\{\boldsymbol{x}_i | i=1, \ldots, N\} \subset R^D$，目标是模型函数 $f(\boldsymbol{x}_i)$ 与噪声 $\varepsilon_i$ 之和，即：

$$y_i = f(\boldsymbol{x}_i) + \varepsilon_i \qquad (11.1)$$

其中 $1 \le i \le N$，$\varepsilon_1, \ldots, \varepsilon_N$ 是独立同分布的、均值为零、方差为 $\gamma^{-1}$ 的高斯噪声。在许多实际应用中，$d$ 维的 $\boldsymbol{x}$ 会经过预处理，以一组基函数 $\boldsymbol{\phi}(\boldsymbol{x}) = [\phi_0(\boldsymbol{x}), \ldots, \phi_M(\boldsymbol{x})]'$ 来表示特征，模型输出为：

$$f(\boldsymbol{x}_i) = \sum_{j=0}^M \phi_j(\boldsymbol{x}_i)w_j = \boldsymbol{\phi}(\boldsymbol{x}_i)'\boldsymbol{w} \qquad (11.2)$$

其中 $\boldsymbol{\phi}(\boldsymbol{x}_i) = [\phi_0(\boldsymbol{x}_i), \ldots, \phi_M(\boldsymbol{x}_i)]'$ 是一组 $M$ 个基函数 $\{\phi_j(\boldsymbol{x}_i) | j=0, \ldots, M\}$，$\boldsymbol{w} = [w_0, \ldots, w_M]'$ 是相应的权重参数。通常 $\phi_0(\boldsymbol{x})=1$，因此 $w_0$ 作为偏置项。常见的基函数在第 31–3 节中给出。为了找到目标变量 $y$ 的一个估计量 $\hat{\boldsymbol{y}}$，我们通常考虑平方误差损失函数：

$$L[y, \hat{y}(\boldsymbol{x})] = (y - \hat{y}(\boldsymbol{x}))^2$$

假设估计量 $\hat{\boldsymbol{y}}$ 是使以下期望损失函数最小化的那个：

$$E(L) = \iint L[y, \hat{y}(\boldsymbol{x})]p(\boldsymbol{x}, y)d\boldsymbol{x}dy \qquad (11.3)$$

其中 $p(\boldsymbol{x}, y)$ 是 $\boldsymbol{x}$ 和 $y$ 的联合概率函数。由于 (11.1) 中的噪声 $\varepsilon_1, \ldots, \varepsilon_N$ 是独立同分布的、均值为零、方差为 $\gamma^{-1}$ 的高斯噪声，可以证明，使 (11.3) 中期望平方误差损失函数 $E(L)$ 最小化的估计量 $\hat{y}(\boldsymbol{x})$ 就是条件均值：

$$\hat{y}(\boldsymbol{x}) = E(y|\boldsymbol{x}) = f(\boldsymbol{x}).$$

因此，与所有形式的回归分析一样，重点在于条件概率分布 $p(y|\boldsymbol{x})$ 而

## 11.3 正则化最小二乘——岭回归与套索回归

假设我们希望根据训练数据集 $(\mathbf{x}_1, y_1), \dots, (\mathbf{x}_N, y_N)$ 来估计公式 (11.1) 中的模型函数 $f(\mathbf{x})$。回顾公式 (11.1)，噪声 $\varepsilon_1, \dots, \varepsilon_N$ 是独立同分布的高斯噪声，均值为零，方差为 $\gamma^{-1}$，因此条件概率分布 $p(y_i|\mathbf{x}_i)$，$1 \le i \le N$，是均值为 $f(\mathbf{x}_i)$、方差为 $\gamma^{-1}$ 的高斯分布。假设模型函数 $f(\mathbf{x}_i)$ 由公式 (11.2) 给出，则联合似然为

$$\exp\left\{\vartheta - \frac{\sqrt{\gamma}}{2} \sum_{i=1}^N (y_i - \phi(\mathbf{x}_i)\mathbf{w})^2\right\}$$

使期望损失函数 (11.3) 最小化的 $\mathbf{w}$ 估计值，是最大化对数似然函数的值

$$l = \vartheta - \frac{\sqrt{\beta}}{2} \sum_{i=1}^N (y_i - \phi(\mathbf{x}_i)\mathbf{w})^2$$

最大化对数似然函数 $l$ 等价于最小化平方和误差函数

$$Er_0(\mathbf{w}) = \sum_{i=1}^N (y_i - \phi(\mathbf{x}_i)\mathbf{w})^2 \quad (11.4)$$

使平方和误差函数最小化的权重参数 $\mathbf{w}$ 的估计值 $\widehat{\mathbf{w}}$ 被称为最小二乘估计。

一个粗略的经验法则是，增加特征 $\phi(\mathbf{x})$ 的维度 $M$ 会减小平方和误差 $Er_0$，从而增加模型的拟合度。然而，这也会增加模型复杂度并导致过拟合问题。当训练数据点数量有限时，过拟合问题会变得更加普遍（Gruber 1998；Kaufman and Rosset 2014）。控制过拟合现象的一个解决方案是向误差函数添加一个惩罚项，以防止权重参数 $\mathbf{w}$ 达到过大的值。这种解决过拟合现象的技术称为正则化（Friedman et al. 2010）。通常使用两种惩罚项，对应两种不同的回归情形（Coad and Srhoj 2020；Tibshirani 1997）：

(1) **岭回归**：修正后的平方和误差函数为

$$Er_1(\mathbf{w}) = \sum_{i=1}^N (y_i - \phi(\mathbf{x}_i)\mathbf{w})^2 + \lambda \sum_{j=0}^M w_j^2 \quad (11.5a)$$

(2) **套索回归**：修正后的平方和误差函数为

$$Er_2(\mathbf{w}) = \sum_{i=1}^N (y_i - \phi(\mathbf{x}_i)\mathbf{w})^2 + \lambda \sum_{j=0}^M |w_j^2| \quad (11.5b)$$

其中系数 $\lambda$ 控制正则化项相对于平方和误差项的相对重要性。

## 11.4 用于分类的逻辑回归：一种判别式模型

首先考虑二分类问题，类别为 $C_1$ 和 $C_2$，我们希望根据模型函数 $f(\mathbf{x})$ 将样本分类到 $C_1$ 或 $C_2$ 中（即目标值 $y = 0,1$）。选择模型函数 $f(\mathbf{x})$ 有两种方法（Hosmer 1997）。第一种方法，或称为生成式模型方法，直接建模联合概率密度函数 $p(\mathbf{x}, y)$。第二种方法，或称为判别式模型方法，建模后验类别概率。

$$p(C_k|\mathbf{x}) = \frac{p(\mathbf{x}|C_k)p(C_k)}{p(\mathbf{x}|C_1)p(C_1) + p(\mathbf{x}|C_2)p(C_2)}$$

其中 $p(\mathbf{x}|C_k)$ 和 $p(C_k)$ 分别是类别条件密度函数和先验概率，$k = 1,2$。逻辑回归方法是一种判别式模型方法，其中后验概率 $p(C_1|\mathbf{x})$ 通过一个基于特征或一组基函数 $\phi(\mathbf{x}) = [\phi_0(\mathbf{x}), \dots, \phi_M(\mathbf{x})]'$ 的线性函数的 S 形 *逻辑S形函数* $\sigma(\cdot)$ 来建模，即

$$p(C_1|\mathbf{x}) = \sigma(f(\mathbf{x})) \quad (11.6)$$

其中 $f(\mathbf{x}) = \phi(\mathbf{x}_i)\mathbf{w}$，且 $\sigma$ 是 *逻辑S形函数*

$$\sigma(a) = \frac{1}{1 + e^{-a}}$$

由于逻辑S形函数的反函数是 *logit函数*，由下式给出

$$a = \ln\left(\frac{\sigma}{1 - \sigma}\right)$$

因此，我们有 $f(\boldsymbol{x}_i) = \boldsymbol{\phi}(\boldsymbol{x}_i)\boldsymbol{w}$，$1 \le i \le N$，作为优势比

$$\boldsymbol{\phi}(\boldsymbol{x}_i)\boldsymbol{w} = \ln\left(\frac{\pi_i}{1 - \pi_i}\right)$$

其中 $\pi_i = p(C_1|\boldsymbol{x}_i)$，$1 \le i \le N$。出于这个原因，(11.6) 被称为逻辑回归。对于训练数据集 $(\boldsymbol{x}_1, y_1), \dots, (\boldsymbol{x}_N, y_N)$，似然函数为

$$l = \prod_{i=1}^N \pi_i^{y_i} (1 - \pi_i)^{N - y_i}$$

通过对似然 $l$ 取负对数，我们得到以交叉熵形式表示的误差函数

$$E(l) = -\sum_{i=1}^N \{y_i \ln(\pi_i) + (N - y_i) \ln(1 - \pi_i)\} \quad (11.7)$$

由于公式 (11.6) 中的逻辑S形函数 $\sigma$ 的非线性，公式 (11.7) 中的交叉熵误差函数没有闭式解。然而，由于交叉熵误差函数 (11.7) 是凹函数，因此存在唯一最小值，并且可以应用基于牛顿-拉弗森迭代优化方案的高效迭代技术，该技术通过计算误差函数 (11.7) 关于 $\boldsymbol{w}$ 的梯度来实现。

将二分类器扩展到 $K > 2$ 个类别的分类问题，我们可以使用以下任一算法：

- (1) 一对多分类器：使用 $(K - 1)$ 个二分类器，每个二分类器解决一个二分类问题，将类别 $C_k$ 与其他类别分开，$1 \le k \le K$。
- (2) 一对一分类器：使用 $K(K - 1)/2$ 个二分类器，每一对可能的类别使用一个。

交叉验证是一种流行的方法，因为它易于理解，并且通常比其他方法（如简单的训练/测试划分）产生更少偏差。一般过程如下：

1. 随机打乱数据集；
2. 将数据集分成 $K$ 组；
3. 对于每一组
    (a) 将该组作为留出集或测试集，其余组作为训练集；
    (b) 在训练集上拟合一个模型，并在测试集上评估它；
    (c) 保留评估分数，丢弃模型；
    (d) 使用模型评估分数样本总结模型结果。

必须为你的数据样本仔细选择 $K$ 值。选择不当的 $K$ 值可能导致对模型的代表性判断错误，例如分数具有高方差或高偏差。选择 $K$ 值的三种常用策略如下：

- **代表性**：选择的 $K$ 值应使每个训练/测试数据组都足够大，能够具有统计代表性，反映更广泛的数据集。
- **$K = 10$**：将 $K$ 值固定为 10，通过实验发现这个值通常能产生偏差较低且方差适中的模型估计。
- **$K = n$**：将 $K$ 值固定为数据集大小 $n$，使每个测试样本都有机会被用作留出集。这种方法称为留一交叉验证。

$K$ 折交叉验证运行的结果通常用模型技能分数的均值来总结。同时，最好也包含分数的方差度量，例如标准差或标准误差。

## 11.5 $K$ 折交叉验证

交叉验证是一种重采样过程，用于在有限数据样本上评估机器学习模型，以估计模型在用于预测模型训练期间未使用的数据时的预期性能（Kohavi 1995）。这种方法涉及将观测值集合随机分成大小大致相等的 $K$ 组或折（folds）。第一折被视为验证集，方法在其余 $K - 1$ 折上进行拟合。因此，该过程通常被称为 $K$ 折交叉验证。当选择特定的 $K$ 值时，它可以在模型引用中代替 $K$，例如 $K = 10$ 变为十折交叉验证。

## 11.6 基函数的类型

世界是复杂的，大多数回归问题并不能真正线性地映射到 $d$ 维向量空间中的实数值向量。为了克服这个问题，引入了将各种输入转换为数值向量的特征或基函数。三种类型的基函数如下：

1. 多项式基函数：
$$\phi_j(x) = x^j$$

## 11.7 分类的准确度度量

全局性：x 的微小变化会影响所有基函数。

2.  高斯基函数：

    $$\phi_j(x) = \exp\left\{\frac{(x - \mu_j)^2}{2s^2}\right\}$$

    局部性：x 的微小变化仅影响邻近的基函数。$\mu_j$ 和 $s$ 控制位置和尺度（宽度）。

3.  Logistic S型基函数：

    $$\phi_j(x) = \sigma\left\{\frac{x - \mu_j}{s}\right\}$$

    其中 $\sigma(a) = \frac{1}{1 + e^{-a}}$

为简化起见，我们假设这是一个二分类问题，其中一项诊断测试将受疾病影响的受试者（患者）与健康受试者（对照）区分开来。二元分类的准确度度量可以通过以下四个值来描述：

-   TP（真阳性），正确分类的患者数量；
-   TN（真阴性），正确分类的对照数量；
-   FP（假阳性），被分类为患者的对照数量；
-   FN（假阴性），被分类为对照的患者数量。

注意 TP + TN + FP + FN = n，其中 $n$ 是数据集中的样本数量。这些值可以排列成一个 $2 \times 2$ 的矩阵，称为列联矩阵，如下所示：

|                 | 预测为阳性 | 预测为阴性 |
|-----------------|------------|------------|
| 实际为阳性      | TP         | FN         |
| 实际为阴性      | FP         | TN         |

与列联矩阵相关联的有四个误差度量，如下所述：

1.  敏感度（也称为召回率）定义为真阳性在全部正样本中的比例：
    敏感度 = TP/(TP + FN)。

2.  特异度（也称为精确率）定义为真阳性在全部被分类为正样本中的比例：
    特异度 = TP/(TP + FP)。

3.  正确分类的正实例的百分比：
    准确率 = (TP + TN)/n。

4.  F分数被引入以平衡敏感度和特异度。它定义为敏感度和特异度的调和平均数，再乘以2。

由于优化所选的准确度度量会极大地影响最佳模型的选择，因此应根据分析目标来确定合适的评分标准。在进行二分类问题的模型选择时（例如，为具有连续输出的分类器选择最佳阈值），一个合理的标准是找到假阳性和假阴性数量之间的折衷。受试者工作特征（ROC）曲线是真阳性率（敏感度）作为假阳性率（即误报率，计算公式为 FP/(FP + TN)）的函数的图形表示。一个良好的分类器应由图中靠近左上角且远离对角线的点表示。与ROC曲线相关的一个指标是曲线下面积（AUC），对于完美分类器其值为1，对于随机猜测则为0.5。

## 11.8 Python 编程示例

考虑来自台湾一家银行（现金及信用卡发行机构）的信用卡持卡人2005年10月的支付数据集。在总共25,000个观察值中，有5,529个观察值（22.12%）是发生违约支付的持卡人。因此，目标变量 $y$ 是违约支付（是=1，否=0），解释变量是以下23个变量：

-   $X_1$：给定信用额度（新台币）：包括个人消费信贷及其家庭（附属）信贷。
-   $X_2$：性别（1=男性；2=女性）。
-   $X_3$：教育水平（1=研究生院；2=大学；3=高中；4=其他）。
-   $X_4$：婚姻状况（1=已婚；2=单身；3=其他）。
-   $X_5$：年龄（年）。
-   $X_6$-$X_{11}$：2005年9月至4月的过去付款历史；
    （还款状态的测量尺度如下：-1=按时还款；1=逾期一个月；2=逾期两个月；...；8=逾期八个月；9=逾期九个月及以上）。
-   $X_{12}$-$X_{17}$：2005年9月至4月的账单金额。
-   $X_{18}$-$X_{23}$：2005年9月至4月的先前支付金额（新台币）。

### 编码问题与练习

```python
from __future__ import print_function
import os
#Data Path has to be set as per the file location in your system
#data_path = ['..', 'data']
data_path = ['data']
```

```python
import pandas as pd
import numpy as np
```

### 问题1

**导入数据，描述数据，列出前5个实例，并完成以下任务：**

1.  检查数据类型——列很多，因此使用 value counts 可能是明智的。
2.  描述浮点值特征。

```python
#The filepath is dependent on the data_path set in the previous cell
filepath = os.sep.join(data_path + ['DefaultCard.csv'])
data = pd.read_csv(filepath, sep=',')
```

```python
type(data)
```

```
pandas.core.frame.DataFrame
```

```python
# print out the first 5 rows of dataset
data.head()
```

|    |      X1 | X2 | X3 | X4 | X5 | X6 | X7 | X8 | X9 | X10 | ... |   X15 |   X16 |   X17 |   X18 |    X19 |   X20 |   X21 |   X22 |   X23 | Y |
|----|---------|----|----|----|----|----|----|----|----|-----|-----|-------|-------|-------|-------|--------|-------|-------|-------|-------|---|
| 0  |   20000 |  2 |  2 |  1 | 24 |  2 |  2 | -1 | -1 | -2  | ... |     0 |     0 |     0 |     0 |    689 |     0 |     0 |     0 |     0 | 1 |
| 1  |  120000 |  2 |  2 |  2 | 26 | -1 |  2 |  0 |  0 |  0  | ... |  3272 |  3455 |  3261 |     0 |   1000 |  1000 |  1000 |     0 |  2000 | 1 |
| 2  |   90000 |  2 |  2 |  2 | 34 |  0 |  0 |  0 |  0 |  0  | ... | 14331 | 14948 | 15549 |  1518 |   1500 |  1000 |  1000 |  1000 |  5000 | 0 |
| 3  |   50000 |  2 |  2 |  1 | 37 |  0 |  0 |  0 |  0 |  0  | ... | 28314 | 28959 | 29547 |  2000 |   2019 |  1200 |  1100 |  1069 |  1000 | 0 |
| 4  |   50000 |  1 |  2 |  1 | 57 | -1 |  0 | -1 |  0 |  0  | ... | 20940 | 19146 | 19131 |  2000 |  36681 | 10000 |  9000 |   689 |   679 | 0 |

5 行 × 24 列

```python
In [39]: print(data.shape)
        print(data.shape[0])  # print Number of rows
        print(data.shape[1])  # print Number of columns
```

```
(30000, 24)
30000
24
```

```python
In [21]: data.describe()
```

|       |            X1 |       X2 |       X3 |       X4 |       X5 |       X6 |       X7 |       X8 |       X9 |      X10 | ... |
|-------|---------------|----------|----------|----------|----------|----------|----------|----------|----------|----------|-----|
| count |  30000.000000 | 30000.00 | 30000.00 | 30000.00 | 30000.00 | 30000.00 | 30000.00 | 30000.00 | 30000.00 | 30000.00 | ... |
| mean  | 187484.322867 |     1.60 |     1.85 |     1.55 |     35.49 |     -0.02 |     -0.13 |     -0.17 |     -0.22 |     -0.29 |     43. |
| std   | 129747.681567 |     0.49 |     0.79 |     0.52 |      9.22 |      1.12 |      1.20 |      1.20 |      1.20 |      1.13 |     64. |
| min   |  10000.000000 |     1.00 |     0.00 |     0.00 |     21.00 |     -2.00 |     -2.00 |     -2.00 |     -2.00 |     -2.00 |   -170. |
| 25%   |  50000.000000 |     1.00 |     1.00 |     1.00 |     28.00 |     -1.00 |     -1.00 |     -1.00 |     -1.00 |     -1.00 |      2. |
| 50%   | 140000.000000 |     2.00 |     2.00 |     2.00 |     34.00 |      0.00 |      0.00 |      0.00 |      0.00 |      0.00 |     19. |
| 75%   | 240000.000000 |     2.00 |     2.00 |     2.00 |     41.00 |      0.00 |      0.00 |      0.00 |      0.00 |      0.00 |     54. |
| max   | 1000000.000000 |     2.00 |     6.00 |     3.00 |     79.00 |      8.00 |      8.00 |      8.00 |      8.00 |      8.00 |     89. |

8 行 × 24 列

```python
In [22]: print(data.columns.tolist())    # print Column (feature) names
```

```
['X1', 'X2', 'X3', 'X4', 'X5', 'X6', 'X7', 'X8', 'X9', 'X10', 'X11', 'X12', 'X13', 'X14', 'X15', 'X16', 'X17', 'X18', 'X19', 'X20', 'X21', 'X22', 'X23', 'Y']
```

```python
In [24]: data.dtypes.value_counts()    # summary of Data types of the 23 columns
```

```
int64    24
dtype: int64
```

```python
In [26]: ## Frequency of the feature y: the default payment (Yes = 1, No = 0),
data["Y"].value_counts()
```

```
0    23364
1     6636
Name: Y, dtype: int64
```

```python
In [29]: # print the first 20 rows of columns 1:5
    print(data.iloc[1:20, :5])
```

```
       X1  X2  X3  X4  X5
1  120000   2   2   2  26
2   90000   2   2   2  34
3   50000   2   2   1  37
4   50000   1   2   1  57
5   50000   1   1   2  37
6  500000   1   1   2  29
7  100000   2   2   2  23
8  140000   2   3   1  28
9   20000   1   3   2  35
10 200000   2   3   2  34
11 260000   2   1   2  51
12 630000   2   2   2  41
13  70000   1   2   2  30
14 250000   1   1   2  29
15 100000   2   3   3  23
16  20000   1   1   2  24
17 320000   1   1   1  49
18 360000   2   1   1  49
19 180000   2   1   2  29
```

### 问题3

1.  将数据拆分为训练集和测试集。

    使用 Scikit-learn 的 `StratifiedShuffleSplit` 以保持预测变量类别比例相同。

2.  比较训练集和测试集拆分中的类别比例。

```python
In [61]: from sklearn.model_selection import StratifiedShuffleSplit

# StratifiedShuffleSplit uses stratified sampling to choose training and test dataset according to 'Y'

# Get the split indexes
strat_shuf_split = StratifiedShuffleSplit(n_splits=1, test_size=0.3, random_state=42)
train_idx, test_idx = next(strat_shuf_split.split(data[feature_cols], data.Y)) # Recall "feature_cols" has the names of all the features

# Create the training dataframes
X_train = data.loc[train_idx, feature_cols]
y_train = data.loc[train_idx, 'Y']

# Create the testing dataframes
X_test = data.loc[test_idx, feature_cols]
y_test = data.loc[test_idx, 'Y']
```

In [62]: y_train.value_counts(normalize=True)
Out[62]:
0    0.77881
1    0.22119
Name: Y, dtype: float64

In [63]: y_test.value_counts(normalize=True)
Out[63]:
0    0.778778
1    0.221222
Name: Y, dtype: float64

## 问题 4

1.  使用全部特征，拟合一个不带任何正则化的逻辑回归模型。
2.  使用交叉验证来确定超参数。
3.  使用L1和L2正则化拟合模型。同样存储每个模型。
4.  注意多分类模型、求解器和正则化的限制。正则化模型，特别是L1模型，可能需要一些时间来拟合。

In [65]: from sklearn.linear_model import LogisticRegression

In [77]: # 不带正则化的标准逻辑回归

lr = LogisticRegression().fit(X_train, y_train)  # 使用全部特征的、不带正则化的二分类逻辑回归
print(lr.coef_)  # lr.coef_ : 1x23，包含线性逻辑回归模型的估计系数

C:\Users\USER\Anaconda3\lib\site-packages\sklearn\linear_model\logistic.py:432: FutureWarning: Default solver will be changed to 'lbfgs' in 0.22. Specify a solver to silence this warning.
  FutureWarning)

[[-1.22981110e-06 -1.33732146e-03 -1.69979811e-03 -1.45479663e-03
  -1.63484987e-02  3.16886549e-03  2.48869450e-03  2.15974595e-03
   2.01791206e-03  1.88709418e-03  1.70818626e-03  7.23917410e-06
   2.61712397e-06  2.37540428e-06  1.55531177e-06  2.59979022e-06
   2.61746483e-06 -2.25317492e-05 -2.37187436e-05 -6.94151228e-06
  -7.57835620e-06 -4.03149788e-06 -2.19894724e-06]]

In [78]: from sklearn.linear_model import LogisticRegressionCV

In [79]: # L1正则化的逻辑回归
# Cs 是正则化强度的倒数

lr_l1 = LogisticRegressionCV(Cs=10, cv=4, penalty='l1', solver='liblinear').fit(X_train, y_train)

print(lr_l1.coef_)  # lr_l1.coef_ : 1x23，包含线性逻辑回归模型的估计系数

[[-8.99341776e-07 -1.05927859e-01 -1.21467728e-01 -1.51363801e-01
   6.32776003e-03  5.82118947e-01  8.65953610e-02  7.17824731e-02
   5.01064988e-02  1.30068620e-02  2.02303565e-02 -4.36167997e-06
   2.43344924e-07  1.44589414e-06  6.26410658e-07 -1.95515099e-08
   7.65885549e-07 -9.36189977e-06 -1.23018023e-05 -1.38215954e-06
  -2.93152636e-06 -1.71257243e-06 -2.16107336e-06]]

尝试使用不同的求解器：'newton-cg', 'lbfgs', 'sag', 'saga'

附注：'newton-cg'：用于无约束非线性优化的共轭梯度法。

附注：'lbfgs'：拟牛顿法家族中的有限内存BFGS算法。

In [80]: # L2正则化的逻辑回归
lr_l2 = LogisticRegressionCV(Cs=10, cv=4, penalty='l2', solver='lbfgs').fit(X_train, y_train)
print(lr_l2.coef_)    # lr_l2.coef_: 1x23，包含线性逻辑回归模型的估计系数

## 问题 5

1.  比较三个模型下每组系数的大小，可以分别绘制每组系数的图表。

In [128]: # 将三个模型 lr, l1 和 l2 的所有系数合并到一个数据框中

coefficients = list()

coeff_labels = ['lr', 'l1', 'l2']
coeff_models = [lr, lr_l1, lr_l2]

for lab,mod in zip(coeff_labels, coeff_models):
    coeffs = mod.coef_
    coeff_label = pd.MultiIndex(levels=[[lab],['coef']],labels=[[0],[0]])
    coefficients.append(pd.DataFrame(coeffs.T, columns=coeff_label))

coefficients = pd.concat(coefficients, axis=1)
print(coefficients)

| | lr coef | l1 coef | l2 coef |
|---|---|---|---|
| 0 | -0.000003 | -8.993418e-07 | -4.655806e-06 |
| 1 | -0.001337 | -1.053279e-01 | -3.311126e-04 |
| 2 | -0.001030 | -1.214677e-01 | -4.159627e-04 |
| 3 | -0.001457 | -1.517746e-01 | -3.415682e-04 |
| 4 | -0.0016348 | -2.831760e-03 | 5.846043e-03 |
| 5 | 0.003161 | 5.821189e-01 | 4.996547e-04 |
| 6 | 0.002489 | 8.659536e-02 | 3.913155e-04 |
| 7 | 0.002160 | 7.178247e-02 | 3.316393e-04 |
| 8 | 0.002018 | 5.010650e-02 | 3.226453e-04 |
| 9 | 0.001807 | 1.300686e-02 | 2.935676e-04 |
| 10 | 0.001708 | 2.023036e-02 | 2.817792e-04 |
| 11 | -0.000007 | -4.361680e-06 | -8.056214e-06 |
| 12 | 0.000003 | 2.433449e-07 | 2.341164e-06 |
| 13 | 0.000002 | 1.445894e-06 | 9.979900e-07 |
| 14 | 0.000001 | 6.264107e-07 | 2.445751e-06 |
| 15 | 0.000003 | -1.955151e-08 | 3.836797e-06 |
| 16 | 0.000003 | 7.658855e-07 | 2.540217e-06 |
| 17 | -0.000023 | -9.361900e-06 | -2.445904e-05 |
| 18 | -0.000027 | -1.230184e-06 | -2.709497e-05 |
| 19 | -0.000007 | -2.593160e-06 | -1.299803e-06 |
| 20 | -0.000008 | -2.931866e-06 | -1.011589e-05 |
| 21 | -0.000004 | -1.712572e-06 | -3.948574e-06 |
| 22 | -0.000002 | -2.161073e-06 | -1.730953e-06 |

C:\Users\USER\anaconda3\lib\site-packages\ipykernel_launcher.py:10: FutureWarning: ... # 从 sys.path 中移除当前工作目录，同时加载内容。

## 问题 6

1.  预测并存储每个模型的类别。
2.  同时存储每个模型预测类别的概率。

In [146]: # 预测每个模型的类别和概率

y_pred = list()
y_prob = list()

coeff_labels = ['lr', 'l1', 'l2']
coeff_models = [lr, lr_l1, lr_l2]

for lab,mod in zip(coeff_labels, coeff_models):
    
    pd.Series(mod.predict(X_test), name=lab)
    
    y_pred.append(pd.Series(mod.predict(X_test), name=lab))   # 将预测结果存储在列数组中
    y_prob.append(pd.Series(mod.predict_proba(X_test)[:,axis=1], name=lab))

y_pred = pd.concat(y_pred, axis=1)
y_prob = pd.concat(y_prob, axis=1)

In [144]: y_pred.head()

| | lr | l1 | l2 |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 |
| 2 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 |
| 4 | 0 | 0 | 0 |

In [145]: print(y_prob)

| | lr | l1 | l2 |
|---|---|---|---|
| 0 | 0.814773 | 0.834836 | 0.837927 |
| 1 | 0.691520 | 0.769400 | 0.647028 |
| 2 | 0.952052 | 0.918416 | 0.958365 |
| 3 | 0.650627 | 0.700208 | 0.566158 |
| 4 | 0.712751 | 0.764933 | 0.674664 |
| ... | ... | ... | ... |
| 8995 | 0.703503 | 0.860681 | 0.732891 |
| 8996 | 0.646134 | 0.767643 | 0.603840 |
| 8997 | 0.711908 | 0.823060 | 0.695245 |
| 8998 | 0.889412 | 0.812139 | 0.910230 |
| 8999 | 0.711367 | 0.740820 | 0.655438 |

[9000 行 x 3 列]

## 问题 7

对于每个模型，计算以下误差指标：
- 准确率
- 精确率
- 召回率
- F1分数
- 混淆矩阵

决定如何将多分类指标合并为每个模型的单个数值。

In [148]: from sklearn.metrics import precision_recall_fscore_support as score
from sklearn.metrics import confusion_matrix, accuracy_score, roc_auc_score
from sklearn.preprocessing import label_binarize  # 以一对多方式对标签进行二值化

metrics = list()
cm = dict()

for lab in coeff_labels:
    # 来自多分类支持函数的精确率、召回率、F1分数
    precision, recall, fscore, _ = score(y_test, y_pred[lab], average='weighted')

    # 计算准确率的常规方法
    accuracy = accuracy_score(y_test, y_pred[lab])

    # ROC-AUC分数可以通过对数据进行二值化来计算

## 参考文献

Altman, Naomi; Krzywinski, Martin (2015). Simple linear regression. *Nature Methods*. **12** (11): 999–1000.
Coad, Alex; Srhoj, Stjepan (2020). Catching Gazelles with a Lasso: Big data techniques for the prediction of high-growth firms. *Small Business Economics*. **55** (1): 541–565.
Fu, Wenjiang J. 1998. The Bridge versus the Lasso. *Journal of Computational and Graphical Statistics* **7** (3). Taylor & Francis: 397–416.
Gruber, Marvin (1998). Improving Efficiency by Shrinkage: The James–Stein and Ridge Regression Estimators, CRC Press.
Hosmer, D.W. (1997). A comparison of goodness-of-fit tests for the logistic regression model. *Stat Med.* **16** (9): 965–980.
Jerome Friedman, Trevor Hastie, and Robert Tibshirani. (2010). Regularization Paths for Generalized Linear Models via Coordinate Descent. *Journal of Statistical Software* **33** (1): 1–21.
Kaufman, S.; Rosset, S. (2014). When does more regularization imply fewer degrees of freedom? Sufficient conditions and counterexamples. *Biometrika*. **101** (4): 771–784.
Kohavi, Ron (1995). A study of cross-validation and bootstrap for accuracy estimation and model selection. *Proceedings of the Fourteenth International Joint Conference on Artificial Intelligence*. **2** (12): 1137–1143.
Tibshirani, Robert (1997). The lasso Method for Variable Selection in the Cox Model. *Statistics in Medicine*. **16** (4): 385–395.

## 12.1 引言

核概念由 Aizerman 等人（1964）引入模式识别领域。Boser 等人（1992）在大间隔分类器的背景下，将其重新引入机器学习。核概念使我们能够构建许多知名算法的有趣扩展。这些知名算法需要通过用户指定的特征映射将原始数据显式转换为表示。相反，核方法仅需用户在原始表示的数据点对上指定一个相似度函数。这种原始数据的双重表示引出了核技巧，使其能够在高维、隐式的特征空间中进行运算，而无需计算数据在该空间中的坐标，只需简单计算所有数据点对在特征空间中像的内积即可。通过将核技巧应用于模型——用核函数替换其特征（预测器），任何线性模型都可以转化为非线性模型。

能够与核一起使用的算法包括核回归、高斯过程回归、支持向量机、主成分分析（PCA）、谱聚类、线性自适应滤波器等。接下来，将给出核方法的思想及其应用。

本章各节安排如下。第12.2节讨论构建核。第12.3节讨论核回归的 Nadaraya–Watson 模型，第12.4节讨论相关向量机，第12.5节讨论回归的高斯过程。第12.6节讨论支持向量机，第12.7节讨论 Python 编程。

## 12.2 构建核

核函数对应于某个特征空间中的标量积。对于基于固定非线性特征空间映射 $\phi(x)$ 的模型，相应的核函数是内积

$$k(\mathbf{x}, \mathbf{x}') = \phi(\mathbf{x})^{\mathsf{T}} \cdot \phi(\mathbf{x}')$$

显然，核函数关于其参数是对称的，即 $k(\mathbf{x}, \mathbf{x}') = k(\mathbf{x}', \mathbf{x})$。一些例子包括：

1.  **线性核**—$k(\mathbf{x}, \mathbf{x}') = \mathbf{x}^{\mathsf{T}} \cdot \mathbf{x}'$。
2.  **多项式核**—$k(\mathbf{x}, \mathbf{x}') = (\mathbf{x}^{\mathsf{T}} \cdot \mathbf{x}' + 1)^d$，其中 $d$ 是多项式的度。

还有许多其他常用形式的核函数。一类核函数被称为平稳核，满足 $k(\mathbf{x}, \mathbf{x}') = \phi(\mathbf{x} - \mathbf{x}')$。换句话说，平稳核仅是参数之差的函数，因此对输入空间中的平移不变。另一类涉及径向基函数，仅依赖于参数之间距离（通常是欧几里得距离）的大小，即 $k(\mathbf{x}, \mathbf{x}') = \varphi(\|\mathbf{x} - \mathbf{x}'\|)$。最著名的例子是高斯核：

$$k(\mathbf{x}, \mathbf{x}') = \exp(-\gamma \|\mathbf{x} - \mathbf{x}'\|^2)$$

## 12.3 核回归（Nadaraya–Watson 模型）

径向基函数仅依赖于到中心点的径向距离（通常是欧几里得距离），其引入是为了精确函数插值（Powell 1987）。考虑一个包含 $N$ 个样本的训练数据集，$\{x_i | i = 1, \dots, N\}$ 为输入；$\{y_i | i = 1, \dots, N\}$ 为对应的目标值。目标是找到一个平滑函数 $f(x)$，使其尽可能接近每个目标值，这可以通过将 $f(x)$ 表示为以每个数据点为中心的径向基函数的线性组合来实现：

$$f(x) = \sum_{j=1}^{N} \phi(x - x_j)y_j \tag{12.1}$$

其中 $\phi$ 是一个径向基函数。

由于输入 $\{x_i | i = 1, \dots, N\}$ 含有噪声，核回归模型 (12.1) 可以从不同角度处理：从核密度估计出发，其联合密度函数为：

$$p(x, y) = \frac{1}{N} \sum_{j=1}^{N} h(x - x_j, y - y_j)$$

其中 $h$ 是分量密度函数。假设对于所有 $x$，有

$$\int h(x, y)ydy = 0$$

则回归函数 $f(x)$ 现在是目标变量 $y$ 在输入变量 $x$ 上的条件均值：

$$f(x) = E[y|x] = \frac{\int p(x, y)ydy}{\int h(x, y)dy} = \sum_{j=1}^{N} k(x, x_j)y_j \tag{12.2}$$

其中核函数

$$k(x, x_i) = \frac{g(x - x_i)}{\sum_{j=1}^{N} g(x - x_j)} \tag{12.3}$$

且 $g(x) = \int h(x, y)dy$。(12.2) 式被称为 Nadaraya-Watson 模型，或核回归（Nadaraya 1964；Watson 1964）。对于局部核函数，它具有给更接近 $x$ 的数据点赋予更大权重的性质。

分量密度 $h(x, y)$ 的一个例子是标准正态密度。更一般的联合密度 $p(x, y)$ 涉及高斯混合模型，其中混合模型中的分量数量可以少于训练集点的数量，从而产生一个对测试数据点评估更快的模型。

使用不合适的层次先验并在超参数上进行优化，可以产生稀疏解。更具体地说，给定一个包含 $N$ 个样本的训练数据集，输入为 $\{x_i | i = 1, \dots, N\} \subset \mathbb{R}^D$，目标是模型输出 $f(x_i)$ 与噪声 $\varepsilon_i$ 之和，即：

$$y_i = f(x_i) + \varepsilon_i$$

其中 $1 \le i \le N$，模型输出为：

$$f(x_i) = \sum_{j=1}^{N} \phi_j(x_i)w_j = \phi(x_i)w \tag{12.4}$$

其中 $\phi(x_i)' = [\phi_1(x_i), \dots, \phi_N(x_i)]$ 是一组 $N$ 个基函数 $\{\phi_j(x_i) | j = 1, \dots, N\}$，$w = [w_1, \dots, w_N]'$ 是对应的权重，$\varepsilon_1, \dots, \varepsilon_N$ 是独立同分布的高斯噪声，均值为零，方差为 $\beta^{-1}$。这里基函数由核给出，每个核与训练集中的一个数据点相关联。假设权重 $w$ 的先验为高斯分布：

$$p(w|A) \sim \mathcal{N}(0, A^{-1}) \tag{12.5}$$

其中 $A = \text{diag}[\alpha_1, \dots, \alpha_N]$ 是一个对角矩阵，其精度超参数为 $\alpha_1, \dots, \alpha_N$。$N$ 个模型输出可以表示为 $[f(x_1), \dots, f(x_N)]' = \Phi w$，其中 $\Phi$ 是 $N \times N$ 矩阵，其第 $(i, j)$ 项为 $\Phi_{ij} = \phi_j(x_i)$，$1 \le i, j \le N$。似然函数为：

$$p(y|w) \sim \mathcal{N}(\Phi w, \beta^{-1}I_N) \tag{12.6}$$

其中 $y = [y_1, \dots, y_N]'$ 是目标值。$\alpha_1, \dots, \alpha_N$ 和 $\beta$ 的值使用证据近似进行估计，其中我们最大化边缘似然函数：

$$\int p(w|A)p(y|w)dw. \tag{12.7}$$

后验分布 $p(w|y)$ 正比于先验 $p(w|A)$ 与似然 (12.6) 的乘积，由下式给出：

$$p(w|y) \sim \mathcal{N}(m, S_N) \tag{12.8}$$

## 12.4 相关向量机

被称为“相关”向量。换句话说，RVM 通过超参数 $\alpha_i$（$1 \le i \le N$）满足了*自动相关性确定*（ARD）的原则（Tipping 2001）。

有了后验分布 $p(\mathbf{w}|\mathbf{y})$，在新的测试输入 $\mathbf{x}_*$ 处 $y_*$ 的预测分布 $p(y_*|\mathbf{x}_*, \mathbf{y})$ 可以通过对似然 $p(y_*|\mathbf{x}_*)$ 在后验分布 $p(\mathbf{w}|\mathbf{y})$ 上积分得到，其形式为：

$$p(y_*|\mathbf{x}_*, \mathbf{y}) \sim \mathcal{N}(\mathbf{m}'\phi(\mathbf{x}_*), \sigma_*^2) \tag{12.9}$$

其中预测分布的方差为：

$$\sigma_*^2 = \frac{1}{\beta} + \phi'(\mathbf{x}_*) S_N \phi(\mathbf{x}_*). \tag{12.10}$$

这里的 $S_N$ 是 (12.7) 中给出的后验协方差。

如果 $N$ 个基函数 $\phi(\mathbf{x}) = [\phi_1(\mathbf{x}), \dots, \phi_N(\mathbf{x})]$ 是局部的，其中心为训练数据集的输入 $\{\mathbf{x}_i | i = 1, \dots, N\}$，那么当测试输入 $\mathbf{x}_*$ 位于远离这 $N$ 个中心的区域时，(12.10) 中第二项的贡献会变小，仅留下噪声贡献 $1/\beta$。换句话说，当在训练数据集的 $N$ 个中心所占据的区域之外进行外推时，模型对其预测变得非常确信，这通常是一种不良行为。因此，在下一节中，我们考虑一个更合适的模型，即高斯过程回归，以避免 RVM 的这种不良行为。

## 12.5 回归的高斯过程

基于非退化核函数的高斯过程回归是一种非参数方法，因此无需 (12.4) 中的参数模型 $f(\mathbf{x}) = \mathbf{w}'\phi(\mathbf{x})$。不是对 $\mathbf{w}$ 施加先验分布，而是直接对模型输出 $f = [f(\mathbf{x}_1), \dots, f(\mathbf{x}_N)]'$ 施加先验分布，即：

$$p(f) \sim \mathcal{N}(\mathbf{0}_N, K) \tag{12.11}$$

其中协方差矩阵 $K$ 是一个 Gram 矩阵，其元素 $K_{ij} = k[f(\mathbf{x}_i), f(\mathbf{x}_j)]$，$1 \le i \le j \le N$，其中 $k$ 是一个核函数。回顾目标 $y_i = f(\mathbf{x}_i) + \varepsilon_i$，$1 \le i \le N$，其中 $\varepsilon_1, \dots, \varepsilon_N$ 是独立同分布的高斯噪声，均值为零，方差为 $\beta^{-1}$。因此，预测分布可以表示为 $p(y_*|\mathbf{x}_*, \mathbf{y}) \sim \mathcal{N}(m_G, \sigma_{**}^2)$，其中

$$m_G = \mathbf{k}'[K + \beta I_N]^{-1}\mathbf{y} \tag{12.12}$$

$$\sigma_{**}^2 = k[\mathbf{x}_*, \mathbf{x}_*] - \mathbf{k}'[K + \beta I_N]^{-1}\mathbf{k}^* \tag{12.13}$$

这里 $\mathbf{k}^{*'}$ 是行向量 $\mathbf{k}^{*'} = (k[\mathbf{x}_1, \mathbf{x}_*], \dots, k[\mathbf{x}_N, \mathbf{x}_*])$，$I_N$ 是 $N \times N$ 单位矩阵。如果 $N \times N$ 协方差矩阵 $K$ 是退化的，即 $K$ 可以由一组有限的基函数展开，即：

$$K = \Phi \Sigma \Phi'$$

其中 $\Phi$ 是 $N \times M$ 矩阵，其第 $(i, j)^{\text{th}}$ 项为 $\Phi_{ij} = \phi_j(\mathbf{x}_i)$，$1 \le i \le N$，$1 \le j \le M$；$\{\phi_1(\mathbf{x}), \dots, \phi_M(\mathbf{x})\}$ 是一组 $M$ 个基函数；$\Sigma$ 是 $M \times M$ 对角矩阵。可以证明，当 $\mathbf{k}^{*'}$ 的方向与协方差矩阵 $K$ 的零特征值对应的特征向量方向一致时，预测方差 (12.13) 会变小，即当 $\Phi'\mathbf{k}^* = 0$ 时，预测方差 (12.13) 变小。如果 $\Phi$ 中的基函数是局部基函数，那么会遇到与 RVM 相同的问题：当在基函数所占据的区域之外进行外推时，模型对其预测变得非常确信。出于上述原因，在采用高斯过程回归时，考虑基于非退化核函数的协方差矩阵 $K$。

然而，由于缺乏*自动相关性确定*（ARD）机制，高斯过程回归的主要局限在于内存需求和计算需求分别随着训练样本数量 $N$ 的平方和立方增长。为了克服这些计算限制，最近许多作者提出了大量的稀疏近似方法（Csató and Opper 2002; Seeger et al. 2003; Quiñonero-Candela and Rasmussen 2005; Snelson and Ghahramani 2006）。

## 12.6 支持向量机

支持向量机（SVMs）是由 Vapnik（1997）开发的工业应用中使用最广泛的分类算法之一，是用于分析数据以进行分类和回归分析的监督机器学习模型。作为一种非概率二元线性分类器，给定一组训练样本，每个样本被标记为属于两个类别之一。SVM 学习算法将训练样本映射到空间中的点，以最大化两个类别之间间隔的宽度。然后将新样本映射到同一空间，并根据它们落在间隔的哪一侧来预测其所属类别。

更具体地说，一个数据点 $\mathbf{x}$ 被视为 $p$ 维向量，并假设有 $N$ 个数据点 $\mathbf{x}_1, \dots, \mathbf{x}_N$，

$$f(\mathbf{x}_i) = \phi(\mathbf{x}_i)\mathbf{w} + b$$

其中 $\phi(\mathbf{x})$ 表示固定的特征空间变换，$b$ 是偏置参数。这 $N$ 个数据点 $\mathbf{x}_1, \dots, \mathbf{x}_N$ 被标记## 12.6 支持向量机

我们用数据点的类别 $y_i$ 表示数据点，其中 $y_i \in \{-1, 1\}$，$1 \le i \le N$。我们想找到一个 $(p-1)$ 维的超平面来将这 $N$ 个数据点按类别分开。有许多超平面可能将这两类 $N$ 个数据点分开。最好的是那个能代表两类数据点之间最大间隔或间距的超平面。如果这样的超平面存在，它被称为*最大间隔超平面*，它所定义的线性分类器被称为*最大间隔分类器*；或者等价地，*最优稳定性感知器*。直观地说，通过使超平面到最近任何一类的训练数据点（即所谓的函数间隔）的距离最大化，可以实现良好的分离。

更形式化地，假设将两类数据点分开的超平面由 $f(x) = 0$ 给出，那么数据点 $x$ 到超平面 $f(x) = 0$ 的垂直距离形式为
$$|f(x)|/\|\mathbf{w}\| = y[\phi(x)\mathbf{w}+b]/\|\mathbf{w}\| \qquad (12.14)$$
其中 $y$ 是数据点 $x$ 的标签。现在，间隔定义为到数据集中最近数据点（比如 $x_n, \; 1 \le n \le N$）的垂直距离。

参数 $\mathbf{w}$ 和 $b$ 是那些使 (12.14) 中的间隔最大化的参数。优化问题等价于在约束条件下最小化 $\|\mathbf{w}\|^2$，约束条件为
$$y_i[\phi(\mathbf{x}_i)'\mathbf{w}+b] \ge 1 \qquad (12.15)$$
对于所有 $1 \le i \le N$。

在等式成立的情况下，约束被称为激活的，而对于其余的约束，则被称为未激活的。任何等式成立的数据点被称为支持向量，而其余的数据点在预测新数据点时不起作用。根据定义，总会至少有一个激活的约束，因为总会有一个最近的点，而且一旦间隔被最大化，就会至少有两个激活的约束。

最大间隔问题 (12.15) 的对偶表示是最大化
$$\sum_{i=1}^{N} a_i - \sum_{i=1}^{N} \sum_{j=1}^{N} a_i a_j y_i y_j k(\mathbf{x}_i, \mathbf{x}_j). \qquad (12.16)$$
受约束于对所有 $1 \le i \le N$ 有 $a_i \ge 0$，且
$$\sum_{i=1}^{N} a_i y_i = 0 \qquad (12.17)$$

其中核函数 $k(\mathbf{x}_i, \mathbf{x}_j) = \phi(\mathbf{x}_i)\phi(\mathbf{x}_j)$。为了求解最大化问题 (12.16)–(12.17)，需要二次规划技术。

一旦最大化问题 (12.16)–(12.17) 被求解，权重参数为
$$\mathbf{w} = \sum_{i=1}^{N} a_i y_i \phi(\mathbf{x}_i).$$

为了使用训练好的模型对新数据点 $x$ 进行分类，我们评估 $\mathbf{w}\phi(x) + b$ 的符号。由于 $\hat{y}[\mathbf{w}\phi(x) + b] \ge 0$，因此如果 $[\mathbf{w}\phi(x) + b] \ge 0$ 则 $\hat{y} \ge 0$，否则 $\hat{y} \le 0$。

以上我们考虑了线性超平面，但通常要区分的集合在该空间中并非线性可分。除了线性分类之外，目标函数 (12.16) 的公式使得支持向量机能够使用所谓的核技巧高效地执行非线性分类，隐式地将它们的输入映射到高维特征空间。人们提出将原始有限维空间映射到一个高得多的空间，这可能使得在那个空间中的分离更容易。为了保持合理的计算负载，这些映射被设计成使得输入数据点对的点积由一个适合问题的核函数定义。

## 12.7 Python 编程

考虑来自台湾一家银行（现金和信用卡发行商）的信用卡持卡人 2005 年 10 月的支付数据集。在总共 25,000 个观测值中，有 5529 个观测值（22.12%）是违约支付的持卡人。因此，目标变量 $y$ 是违约支付（Yes = 1, No = 0），解释变量是以下 23 个变量：

- $X_1$：给定信用额度（新台币）：包括个人消费信用及其家庭（附属）信用。
- $X_2$：性别（1 = 男；2 = 女）。
- $X_3$：教育（1 = 研究生院；2 = 大学；3 = 高中；4 = 其他）。
- $X_4$：婚姻状况（1 = 已婚；2 = 单身；3 = 其他）。
- $X_5$：年龄（年）。
- $X_6$-$X_{11}$：2005 年 9 月至 4 月的历史还款情况。（还款状态的测量尺度是：$-1$ = 按时还款；1 = 逾期一个月；2 = 逾期两个月；...；8 = 逾期八个月；9 = 逾期九个月及以上）。
- $X_{12}$-$X_{17}$：2005 年 9 月至 4 月的账单金额。
- $X_{18}$-$X_{23}$：2005 年 9 月至 4 月的上期还款金额（新台币）。

## 12.8 核线性模型与支持向量机

我们将使用 “DefaultCard.csv” 数据集。该数据集包含 23 个特征。它还包含一个二元类别 y (“Default”) (yes = 1 或 no = 0)。

```python
from __future__ import print_function
import os
#Please set the path below as per your system data folder location
#data_path = ['.', 'data']
data_path = ['data']
import pandas as pd
import numpy as np
filepath = os.sep.join(data_path + ['DefaultCard.csv'])
data = pd.read_csv(filepath, sep=',')
```

### Question 1

- 为该数据集创建一对图。
- 创建一个条形图，显示每列与 y 的相关性。
- 选择最相关的 2 个字段（使用相关性的绝对值）并创建 X。
- 使用 MinMaxScaler 对 X 进行缩放。注意这将输出一个 np.array。
- 将其再次转换为 DataFrame 并适当重命名列。
- 为 X8–X9 创建按 “Default” 上色的一对图。

![](img/2631152e20bb00adcf47c6dc0a608814_269_0.png)

```python
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline

sns.set_context('talk')
sns.set_palette('dark')
sns.set_style('white')

fields = list(data.columns[7:9])

X=data[fields]

X['Default']=data['Y']  # Add the last column "Default"

sns.pairplot(X, hue='Default')
```

### Question 2a. 获取 X1–X11 与 y 的 “相关性”；并绘制条形图

```python
fields = list(data.columns[0:11])
y=data.Y
correlations = data[fields].corrwith(y)
ax = correlations.plot(kind='bar')
ax.set(ylim=[-1, 1],  ylabel='pearson correlation');
```

![](img/2631152e20bb00adcf47c6dc0a608814_270_0.png)

### Question 3. 找到线性 SVC 分类器在此数据集上的决策边界。

- 将线性支持向量机分类器拟合到 X，y。
- 从 X 中挑选 900 个样本。获取相应的 y 值。将它们存储在变量 X_default 和 y_default 中。这是因为原始数据集太大，会导致绘图拥挤。
- 修改 y_default 并获得新的 y_color，使其值为 “red” 代替 1，'yellow' 代替 0。
- 散点图绘制 X_default 列。使用关键字参数 "color = y_default" 对样本进行颜色编码。

### Question 2b. 对 “相关性” 按/不按绝对值排序

```python
correlations.sort_values(inplace=True)

correlationsAbs = correlations.map(abs).sort_values()
```

### Question 2c. 找到与 y 绝对相关性最大的两个 x 特征；并获取特征矩阵 X

```python
fields = correlationsAbs.iloc[-2:].index

X = data[fields]
```

### Question 2D. 使用 MinMaxScaler 重新缩放这两个特征。将 X 更改为 DataFrame，并将两个特征的标题更改为 "xxx_scaled"

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()

X = scaler.fit_transform(X)

X = pd.DataFrame(X, columns=['%s_scaled' % fld for fld in fields])
```

```python
from sklearn.svm import LinearSVC

LSVC = LinearSVC()

LSVC.fit(X, y)

X_default = X.sample(900, random_state=45)

y_default = y.loc[X_default.index]

y_color = y_default.map(lambda r: 'red' if r == 1 else 'blue')

ax = plt.axes()

ax.scatter(
    X_default.iloc[:, 0], X_default.iloc[:, 1],
    color=y_color, alpha=1)

# --------------------------------------------------

x_axis, y_axis = np.arange(0, 1.00, .005), np.arange(0, 1.00, .005)

xx, yy = np.meshgrid(x_axis, y_axis)

xx_ravel = xx.ravel()

yy_ravel = yy.ravel()

X_grid = pd.DataFrame([xx_ravel, yy_ravel]).T

y_grid_predictions = LSVC.predict(X_grid)

y_grid_predictions = y_grid_predictions.reshape(xx.shape)

ax.contourf(xx, yy, y_grid_predictions, cmap=plt.cm.autumn_r, alpha=.3)

# --------------------------------------------------

ax.set(
    xlabel=fields[0],
    ylabel=fields[1],
```

# 问题4. 拟合高斯核SVC并观察决策边界的变化

```python
xlim=[0, 1],
ylim=[0, 1],
title='decision boundary for LinearSVC');
```

![](img/2631152e20bb00adcf47c6dc0a608814_272_0.png)

## 将问题3中的代码片段整合成一个函数，该函数接收一个估计器、X和y，并绘制带有决策边界的最终图表。步骤如下
-   拟合模型
-   从X中采样900条记录及对应的y值
-   创建网格，进行预测，使用`ax.contourf`绘图
-   添加散点图

## 复制粘贴代码后，请确保最终函数使用你输入的估计器，而不是你构建的`LinearSVC`模型。

## 对于以下`gamma`值，创建一个高斯核SVC并绘制决策边界。
-   gammas = [10, 20, 100, 200]

## 固定`gamma`，对于不同的`C`值，绘制决策边界。你可以尝试
-   Cs = [0.1, 1, 10, 50]

```python
def plot_decision_boundary(estimator, X, y):
    estimator.fit(X, y)

    X_default = X.sample(900, random_state=45)
    y_default = y.loc[X_default.index]

    y_color = y_default.map(lambda r: 'red' if r == 1 else 'blue')

    x_axis, y_axis = np.arange(0, 1, .005), np.arange(0, 1, .005)
    xx, yy = np.meshgrid(x_axis, y_axis)
    xx_ravel = xx.ravel()
    yy_ravel = yy.ravel()
    X_grid = pd.DataFrame([xx_ravel, yy_ravel]).T
    y_grid_predictions = estimator.predict(X_grid)
    y_grid_predictions = y_grid_predictions.reshape(xx.shape)

    fig, ax = plt.subplots(figsize=(5, 5))

    ax.contourf(xx, yy, y_grid_predictions, cmap=plt.cm.autumn_r, alpha=.3)

    ax.scatter(X_default.iloc[:, 0], X_default.iloc[:, 1], color=y_color, alpha=1)

    ax.set(
        xlabel=fields[0],
        ylabel=fields[1],
        title=str(estimator))
```

```python
from sklearn.svm import SVC

gammas = [10, 20, 100, 200]

for gamma in gammas:
    SVC_Gaussian = SVC(kernel='rbf', C=0.5, gamma=gamma)
    plot_decision_boundary(SVC_Gaussian, X, y)
```

![](img/2631152e20bb00adcf47c6dc0a608814_273_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_273_1.png)

![](img/2631152e20bb00adcf47c6dc0a608814_274_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_274_1.png)

# 问题5 拟合5阶多项式核SVC并观察决策边界的变化

## 使用上一题中的`plot decision_boundary`函数，尝试多项式核SVC

## 对于不同的`C`值，绘制决策边界。你可以尝试`Cs = [0.1, 1, 10, 50]`

## 尝试找出一个`C`值，以获得最佳的决策边界

```python
from sklearn.svm import SVC

Cs = [.1, 1, 10, 100]

for C in Cs:

    SVC_Polynomial = SVC(kernel='poly', degree=5, coef0=1, C=C)

    plot_decision_boundary(SVC_Polynomial, X, y)
```

```
SVC(C=0.1, cache_size=200, class_weight=None, coef0=1,
    decision_function_shape='ovr', degree=5, gamma='auto', kernel='poly',
    max_iter=-1, probability=False, random_state=None, shrinking=True,
    tol=0.001, verbose=False)
```

![](img/2631152e20bb00adcf47c6dc0a608814_275_0.png)

```
SVC(C=1, cache_size=200, class_weight=None, coef0=1,
    decision_function_shape='ovr', degree=5, gamma='auto', kernel='poly',
    max_iter=-1, probability=False, random_state=None, shrinking=True,
    tol=0.001, verbose=False)
```

![](img/2631152e20bb00adcf47c6dc0a608814_275_1.png)

```
SVC(C=10, cache_size=200, class_weight=None, coef0=1,
    decision_function_shape='ovr', degree=5, gamma='auto', kernel='poly',
    max_iter=-1, probability=False, random_state=None, shrinking=True,
    tol=0.001, verbose=False)
```

![](img/2631152e20bb00adcf47c6dc0a608814_275_2.png)

```
SVC(C=100, cache_size=200, class_weight=None, coef0=1,
    decision_function_shape='ovr', degree=5, gamma='auto', kernel='poly',
    max_iter=-1, probability=False, random_state=None, shrinking=True,
    tol=0.001, verbose=False)
```

![](img/2631152e20bb00adcf47c6dc0a608814_275_3.png)

# 问题6a. 尝试调整SVM核的超参数

## 取完整数据集。进行训练集和测试集的划分。对于`Cs = [0.1, 1, 10, 100]`的不同值，比较精确率、召回率、F1分数、准确率和混淆矩阵。对于`gammas = [10, 20, 100, 200]`的不同值，比较精确率、召回率、F1分数、准确率和混淆矩阵。

# 问题6b. 进行5折交叉验证

# 问题6c. 使用`gridsearchcv`遍历数据，使用各种参数值

## 对于`gammas = [10, 20, 100, 200]`和`Cs = [0.1, 1, 10, 100]`的各种组合，获取训练集上的均值和标准差。

## 打印训练集中的最佳参数

```python
from sklearn import svm
from sklearn.svm import SVC
from sklearn.model_selection import GridSearchCV
from sklearn.model_selection import cross_val_score
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y,
                                                    test_size=0.3, random_state=42)

gammas = [10, 20, 100, 200]
coeff_labels_gamma = ['gamma=10','gamma=20','gamma=100','gamma=200']
y_pred = list()

for gam,lab in zip(gammas,coeff_labels_gamma):
    clf = svm.SVC(kernel='rbf', C=1, gamma=gam)
    lr=clf.fit(X_train,y_train)
    y_pred.append(pd.Series(lr.predict(X_test), name=lab))
```

```python
y_pred = pd.concat(y_pred, axis=1)

from sklearn.metrics import precision_recall_fscore_support as score
from sklearn.metrics import confusion_matrix, accuracy_score, roc_auc_score
from sklearn.preprocessing import label_binarize  #Binarize labels in a one-vs-all

metrics = list()
cm = dict()

for lab in coeff_labels_gamma:

    # 精确率、召回率、F1分数（来自多类支持函数）
    precision, recall, fscore, _ = score(y_test, y_pred[lab], average='weighted')

    # 计算准确率的常用方法
    accuracy = accuracy_score(y_test, y_pred[lab])

    metrics.append(pd.Series({'precision':precision, 'recall':recall,
                               'fscore':fscore, 'accuracy':accuracy},
                              name=lab))

    # 最后，混淆矩阵
    cm[lab] = confusion_matrix(y_test, y_pred[lab])

metrics = pd.concat(metrics, axis=1)
metrics
```

|            | gamma=10  | gamma=20  | gamma=100 | gamma=200 |
|------------|-----------|-----------|-----------|-----------|
| **精确率** | 0.803608  | 0.803208  | 0.803985  | 0.804443  |
| **召回率**    | 0.820222  | 0.820222  | 0.820778  | 0.821222  |
| **F1分数**    | 0.792136  | 0.793125  | 0.793951  | 0.795055  |
| **准确率**  | 0.820222  | 0.820222  | 0.820778  | 0.821222  |

```python
fig, axList = plt.subplots(nrows=2, ncols=2)
axList = axList.flatten()
fig.set_size_inches(10, 10)
axList[-1].axis('on')

# axList[:] 将列出所有4个混淆矩阵表；axList[:-1] 列出前三个混淆矩阵表
for ax,lab in zip(axList[:], coeff_labels_gamma):
    sns.heatmap(cm[lab], ax=ax, annot=True, fmt='d');
    ax.set(title=lab);
```

![](img/2631152e20bb00adcf47c6dc0a608814_278_0.png)

```python
Cs = [.1, 1, 10, 100]
coeff_labels = ['C=0.1', 'C=1.0', 'C=10', 'C=100']
y_pred = list()

for C,lab in zip(Cs,coeff_labels):
    clf = svm.SVC(kernel='rbf', C=C)
    lr=clf.fit(X_train,y_train)
    y_pred.append(pd.Series(lr.predict(X_test), name=lab))

y_pred = pd.concat(y_pred, axis=1)

from sklearn.metrics import precision_recall_fscore_support as score
from sklearn.metrics import confusion_matrix, accuracy_score, roc_auc_score
from sklearn.preprocessing import label_binarize  # 将标签二值化为 one-vs-all 形式

metrics = list()
cm = dict()

for lab in coeff_labels:
    # 精确率、召回率、F1分数（来自多类支持函数）
    precision, recall, fscore, _ = score(y_test, y_pred[lab], average='weighted')

    # 计算准确率的常用方法
    accuracy = accuracy_score(y_test, y_pred[lab])

    metrics.append(pd.Series({'precision':precision, 'recall':recall,
                               'fscore':fscore, 'accuracy':accuracy}, name=lab))

    # 最后，混淆矩阵
    cm[lab] = confusion_matrix(y_test, y_pred[lab])

metrics = pd.concat(metrics, axis=1)
metrics
```

|            | C=0.1    | C=1.0    | C=10     | C=100    |
|------------|----------|----------|----------|----------|
| **精确率** | 0.754896 | 0.793024 | 0.803319 | 0.802714 |
| **召回率**    | 0.786889 | 0.808667 | 0.820667 | 0.820000 |
| **F1分数**    | 0.708669 | 0.797338 | 0.795403 | 0.793319 |
| **准确率**  | 0.786889 | 0.808667 | 0.820667 | 0.820000 |

```python
fig, axList = plt.subplots(nrows=2, ncols=2)
axList = axList.flatten()
fig.set_size_inches(10, 10)
axList[-1].axis('on')
```

```python
# axList[:] 将列出所有4个混淆矩阵表；axList[:-1] 列出前三个混淆矩阵表
for ax,lab in zip(axList[:], coeff_labels):
    sns.heatmap(cm[lab], ax=ax, annot=True, fmt='d');
    ax.set(title=lab);
```

![](img/2631152e20bb00adcf47c6dc0a608814_280_0.png)

## 参考文献

Aizerman, M. A., E. M. Braverman, and L. I. Rozonoer (1964). The probability problem of pattern recognition learning and the method of potential functions. Automation and Remote Control 25, 1175–1190.

Boser, B. E., I. M. Guyon, and V. N. Vapnik (1992). A training algorithm for optimal margin classifiers. In D. Haussler (Ed.), Proceedings Fifth Annual Workshop on Computational Learning Theory (COLT), pp. 144–152. ACM.

Csató, L. and Opper, M. (2002) Sparse online Gaussian processes. *Neural Computation*, 14(3): 641–669, 2002.

Nadaraya, E. A. (1964). On estimating regression. Theory of Probability and its Applications 9(1), 141–142.

Powell, M. J. D. (1987). Radial basis functions for multivariable interpolation: a review. In J. Quinonero-Candela, J., and C.E. Rasmussen (2005) A Unifying View of Sparse Approximate Gaussian Process Regression, *Journal of Machine Learning Research* 6 1939–1959.

Rasmussen, C.E. and Quinonero-Candela, J. (2005) Healing the Relevance Vector Machine through Augmentation, Proceedings of the 22nd International Conference on Machine Learning, Bonn, Germany.

Seeger, M., C. K. I. Williams, and N. Lawrence (2003) Fast forward selection to speed up sparse Gaussian process regression. In Christopher M. Bishop and Brendan J. Frey, editors, Ninth International Workshop on Artificial Intelligence and Statistics. Society for Artificial Intelligence and Statistics.

Snelson, E., and Ghahramani, Z. (2006) Sparse Gaussian processes using pseudo-inputs. In Y. Weiss, B. Scholkopf, and J. Platt, editors, Advances in Neural Information Processing Systems 18, Cambridge, Massachusetts. The MIT Press.

Tipping, M.E. (2001) Sparse Bayesian learning and the Relevance Vector Machine. *Journal of Machine Learning Research*, 1:211–244.

Watson, G. S. (1964). Smooth regression analysis. Sankhya: The Indian Journal of Statistics. Series A 26, 359–372.

## 13.1 引言

在第11章中，我们考虑了模型 $f(x) = \phi(x_i)w$，其中初始输入向量 $x$ 被特征向量 $\phi(x) = [\phi_0(x), \dots, \phi_M(x)]^T$ 所替代。由于理想的基函数 $\phi(x)$ 应该是关于 $x$ 的局部化或自适应的，我们将输入数据集 $\{x_i | 1 \le i \le N\} \subset \mathbb{R}^D$ 聚成 $M$ 个簇，并让 $\{\mu_j, 0 \le j \le M-1\}$ 成为这些簇的中心。或者，不对输入数据集 $\{x_i | 1 \le i \le N\}$ 进行聚类，而是选择与训练集数量相同的基函数，即对于某个径向基函数 $h$ 且 $1 \le i \le N$，我们有 $\phi_i(x) = h(\|x - x_i\|)$。

使用径向基函数的非线性模型是非常灵活的模型；然而，由于特征向量 $\phi$ 需要先验地以特定方式确定，它们又受到很大限制。实际上，我们对特征向量 $\phi$ 的形式毫无头绪。神经网络模型提供了一种以灵活、问题相关的方式学习特征向量 $\phi$ 的方法。

“神经网络”一词最初是为了寻找生物系统中信息处理的数学表示（McCulloch and Pitts 1943; Rosenblatt 1962; Rumelhart et al. 1986）。神经网络基于一组相互连接的节点，这些节点粗略地模拟了生物大脑中的神经元。每个连接或边，就像生物大脑中的突触一样，可以将信号传递给其他神经元。一旦神经元接收到信号，它将处理该信号并将其传递给与它相连的神经元。连接处的“信号”是一个实数，每个神经元的输出是通过其输入之和的某个非线性函数计算得出的。对于每条边，都有一个与之相关的权重，它在学习过程中调整信号的强度。神经元可能有一个阈值，只有当总信号超过该阈值时才会发送信号。通常，神经元被组合成层。不同的层可能对其输入执行不同的变换。信号从第一层（输入层）传输到最后一层（输出层），可能需要多次遍历各层。

## 13.2 前馈网络函数

近年来，基于神经网络架构的深度学习，包括前馈神经网络、循环神经网络（Dupond 2019; Tealab 2018; Graves et al. 2009）和卷积神经网络（Valueva et al. 2020; Zhang 1990; Coenraad et al. 2020; Collobert et al. 2008），已被应用于计算机视觉、自然语言处理、音频识别、社交网络过滤、医学图像分析和棋类游戏程序等领域。这些应用产生的结果与人类专家的表现相当，在某些情况下甚至超越了人类专家。下文将首先介绍神经网络，然后介绍两种类型的深度学习，即深度前馈网络和深度卷积神经网络。

本章分为以下几个部分。第13.2节介绍前馈网络函数。第13.3节讨论网络训练，第13.4节讨论梯度下降优化，第13.5节讨论神经网络中的正则化和早停法。第13.6节比较深度前馈网络和深度卷积神经网络。第13.7节讨论Python编程。

最早的神经网络类型是前馈神经网络，其中信息仅沿一个方向——向前——从输入节点，经过隐藏节点（如果有），到达输出节点，网络中没有循环或回路。

考虑一个模型 $y = f(x)$，其中初始输入向量 $x$ 与目标 $y$ 相关，目标 $y$ 在两类分类问题中是连续值或0-1值。假设模型函数为：

```
f(x) = h(a) \quad (13.1)
```

量 $a = \mathbf{w}' \phi(\mathbf{x})$ 称为激活值，$\phi(\mathbf{x}) = (\phi_0(\mathbf{x}), \dots, \phi_{M-1}(\mathbf{x}))'$ 是 $M$ 维基函数，$h$ 是一个可微的非线性激活函数。激活函数的例子包括逻辑Sigmoid函数和“tanh”函数。(13.1) 是一个单神经元模型。

图13.1展示了一个单神经元模型。一个具有两层的基本神经网络通过增加一个包含 $H_1$ 个隐藏单元的隐藏层来扩展单神经元模型，如下所示。假设初始输入向量 $\mathbf{x}$ 与 $K$ 个目标 $\mathbf{y} = (y_1, \dots, y_K)'$ 相关，其中 $y_k$ 在 $K$ 类分类问题中是连续变量或采用1-of-$K$ 编码形式。第一隐藏层的输入和输出分别为 $\boldsymbol{\phi}(\mathbf{x}) = (\phi_0(\mathbf{x}), \dots, \phi_{M-1}(\mathbf{x}))'$ 和

$$ z_k^{(1)} = h \left( \sum_{j=0}^{M-1} w_{k,j}^{(1)} \phi_j(\mathbf{x}) \right) \quad (13.2) $$

其中 $1 \le k \le H_1$。如果只有一个隐藏层，$z_1^{(1)}, \dots, z_{H_1}^{(1)}$ 是输出层的输入，其输出为：

$$ z_k^{(2)} = h \left( \sum_{j=0}^{H_1} w_{k,j}^{(2)} z_j^{(1)} \right) \quad (13.3) $$

更通用的神经网络可以通过扩展单隐藏层神经网络，增加更多隐藏层来构建。图13.2展示了一个具有两个隐藏层的前馈神经网络。对于一个具有 $L-1$ 个隐藏层的通用前馈神经网络，第 $l$ 个隐藏层的输出为：

$$ z_k^{(l)} = h \left( \sum_{j=0}^{H_{l-1}} w_{k,j}^{(l)} z_j^{(l-1)} \right) \quad (13.4) $$

其中 $1 \le k \le H_l$，$H_l$ 是第 $l$ 个隐藏层的隐藏节点数，$1 \le l \le L-1$。

数学函数 $f$ 与相应的前馈架构（无封闭有向环）神经网络 (13.4) 之间存在直接映射。可以开发更复杂的神经网络，但架构必须限制为前馈，以确保以下特性：

*   **符号翻转对称性**
    - 如果我们改变馈入特定隐藏单元的所有权重和偏置的符号，那么对于给定的输入模式，该隐藏单元激活值的符号将被反转。
    - 这可以通过改变离开该隐藏单元的所有权重的符号来补偿。
    - 对于 $M$ 个隐藏节点，由于 $\tanh(-a) = -\tanh(a)$，将存在 $M$ 个符号翻转对称性。
    - 任何给定的权重向量将是 $2^M$ 个等价权重向量集合中的一个。
*   **互换对称性。**
    - 我们可以将馈入和馈出特定隐藏单元的所有权重（和偏置）的值，与关联到另一个不同隐藏单元的权重（和偏置）的相应值进行互换。
    - 这显然使网络的输入-输出映射函数保持不变。
    - 对于 $M$ 个隐藏单元，任何给定的权重向量将属于一个包含 $M!$ 个等价权重向量的集合。

## 13.3 网络训练：误差反向传播

误差反向传播用于通过应用梯度下降法最小化误差平方和函数来训练多层神经网络。它是一个迭代过程，通过一系列步骤调整权重，其中局部信息交替地在网络中向前和向后传播。在每个这样的步骤中，涉及两个不同的阶段：(1) 在此阶段，当误差通过网络向后传播时，评估误差函数关于权重的导数；(2) 然后使用这些导数来计算需要对权重进行的调整。

## 13.3 网络训练：误差反向传播

假设神经网络 (13.4) 有 $L$ 层，被映射为模型函数 $f(\boldsymbol{x}, \boldsymbol{w})$，其中 $\boldsymbol{w}$ 包含所有未知的权重参数。给定一个包含 $N$ 个样本的训练数据集，输入为 $\{\boldsymbol{x}_n | n = 1, ..., N\} \subset R^D$，对应的目标输出为 $\{\boldsymbol{y}_n | n = 1, ..., N\} \subset R^K$，我们希望最小化平方和误差函数：

$Error(\boldsymbol{w}) = \sum_{n=1}^{N} \|\boldsymbol{y}_n - f(\boldsymbol{x}_n, \boldsymbol{w})\|^2 \quad (13.5)$

下文我们将从连续输出的回归问题开始讨论。对于训练数据集中的第 $n$ 个样本（$1 \leq n \leq N$），设 $\boldsymbol{x}_n$ 和 $\boldsymbol{y}_n = (y_{n,1}, ..., y_{n,K})'$ 分别为输入向量和 $K$ 个输出。假设通过连续应用 (13.4) 式计算出的所有隐藏层和输出层神经元的激活值，是通过信息的正向流动或网络的前向传播获得的。更具体地说，在第 $l$ 层（$1 \leq l \leq L$），第 $n$ 个样本（$1 \leq n \leq N$）的第 $k$ 个节点的输入和输出为：

$a_{n,k}^{(l)} = \sum_{j=0}^{H_{l-1}} w_{k,j}^{(l)} z_{n,j}^{(l-1)} \quad (13.6a)$

$z_{n,k}^{(l)} = h\left(a_{n,k}^{(l)}\right) \quad (13.6b)$

注意第 $L$ 层的激活函数是恒等函数，因此

$z_{n,k}^{(L)} = \sum_{j=0}^{H_{L-1}} w_{k,j}^{(L)} z_{n,j}^{(L-1)}$

考虑第 $n$ 个样本的 $K$ 个输出 $\boldsymbol{y}_n = (y_{n,1}, ..., y_{n,K})'$ 的平方和误差：

$Error_n(\boldsymbol{w}) = \frac{1}{2} \sum_{k=1}^{K} \left(\delta_{n,k}^{(L)}\right)^2 \text{ for } 1 \leq n \leq N$

其中 $\delta_{n,k}^{(L)} = \left(y_{n,k} - z_{n,k}^{(L)}\right), \quad 1 \leq k \leq K$。

我们感兴趣的是 $Error_n(\boldsymbol{w})$ 对 $w_{k,j}^{(l)}$（$1 \leq k \leq H_l, 1 \leq j \leq H_{l-1}, 1 \leq l \leq L$）的导数。为了计算这些导数，我们需要计算网络中每个隐藏层和输出层节点的 $\delta$ 值，其中第 $l$ 层（$1 \leq l \leq L-1$）第 $k$ 个隐藏节点的 $\delta$ 定义为：

$\delta_{n,k}^{(l)} = \frac{\partial Error_n(\boldsymbol{w})}{\partial a_{n,k}^{(l)}} = \sum_{j=0}^{H_{l+1}} \left( \frac{\partial Error_n(\boldsymbol{w})}{\partial a_{n,j}^{(l+1)}} \right) \left( \frac{\partial a_{n,j}^{(l+1)}}{\partial a_{n,k}^{(l)}} \right) \quad (13.7)$

在 (13.7) 式中，$a_{n,j}^{(l+1)}$ 是第 $(l + 1)$ 层第 $j$ 个隐藏节点的输入，由下式给出：

$a_{n,j}^{(l+1)} = \sum_{k=0}^{H_l} w_{j,k}^{(l+1)} z_{n,k}^{(l)} = \sum_{k=0}^{H_l} w_{j,k}^{(l+1)} h\left(a_{n,k}^{(l)}\right) \text{ for } 1 \leq j \leq H_l + 1$

由于

$\frac{\partial a_{n,j}^{(l+1)}}{\partial a_{n,k}^{(l)}} = w_{j,k}^{(l+1)} h'\left(a_{n,k}^{(l)}\right) \text{ for } 1 \leq k \leq H_l$

根据 (13.7) 式的定义，

$\frac{\partial Error_n(\boldsymbol{w})}{\partial a_{n,j}^{(l+1)}} = \delta_{n,j}^{(l+1)} \text{ for } 1 \leq j \leq H_l + 1$

因此，方程 (13.7) 变为：

$\delta_{n,k}^{(l)} = \sum_{j=0}^{H_{l+1}} \delta_{n,j}^{(l+1)} w_{j,k}^{(l+1)} h'\left(a_{n,k}^{(l)}\right) = h'\left(a_{n,k}^{(l)}\right) \sum_{j=0}^{H_{l+1}} \delta_{n,j}^{(l+1)} w_{j,k}^{(l+1)} \quad (13.8)$

方程 (13.8) 表明，特定隐藏节点的 $\delta$ 值可以通过从网络下一层节点反向传播 $\delta$ 值获得。因此，反向传播过程可以按以下步骤实现：

1.  通过 (13.6a) 和 (13.6b) 式计算网络中所有隐藏层和输出层节点的输入和激活值。
2.  在输出层，即第 $L$ 层，计算导数：
    $\frac{\partial Error_n(\boldsymbol{w})}{\partial w_{k,j}^{(L)}} = \delta_{n,k}^{(L)} z_{n,j}^{(L-1)} \text{ for } 1 \leq k \leq H_L, 0 \leq j \leq H_L - 1 \quad (13.9)$
3.  对于有 $H_l$ 个隐藏单元的第 $l$ 个隐藏层（$1 \leq l \leq L-1$），$Error_n(\boldsymbol{w})$ 对 $w_{k,j}^{(l)}$（$1 \leq k \leq H_l, 1 \leq j \leq H_{l-1}$）的导数为：
    $\frac{\partial Error_n(\boldsymbol{w})}{\partial w_{k,j}^{(l)}} = \left( \frac{\partial Error_n(\boldsymbol{w})}{\partial a_{n,k}^{(l)}} \right) \left( \frac{\partial a_{n,k}^{(l)}}{\partial w_{k,j}^{(l)}} \right) = \delta_{n,k}^{(l)} z_{n,j}^{(l-1)}.$

## 13.4 梯度下降优化

平方和误差函数 (13.5)，即目标函数，需要最小化以训练神经网络。由于梯度可以通过解析方式计算（用于估计参数值微小变化对目标函数的影响），因此可以设计出高效的基于梯度的学习算法来最小化目标函数。

应注意，一个目标函数 $F: R^d \rightarrow R$ 在更新方向为 $-\nabla_w F$ 时可以被减小，因为

$$\lim_{h \to 0} \frac{f(\boldsymbol{w} + h\boldsymbol{u}) - f(\boldsymbol{w})}{h} = \nabla_w F \bullet \boldsymbol{u}$$

是方向 $\boldsymbol{u}$ 上的方向导数，其中 $\boldsymbol{u}$ 是单位向量，而

$$\nabla_w F = \left[ \frac{\partial F}{\partial w_1}, \cdots, \frac{\partial F}{\partial w_d} \right]'$$

是梯度。梯度下降学习算法的基础是通过以下更新迭代地减小目标函数值：

$$\boldsymbol{w}_{new} = \boldsymbol{w}_{old} - \eta \nabla_w F \quad (13.10)$$

其中 $\boldsymbol{w}$ 是实值参数向量，$\eta$ 是学习率。

目标函数 $F$ 很常见地具有 $N$ 个函数之和的形式：

$$F(\boldsymbol{w}) = \sum_{j=1}^N f(\boldsymbol{w}|\boldsymbol{x}_j)$$

基于 $N$ 个独立同分布的训练数据点 $\boldsymbol{x}_1, \dots, \boldsymbol{x}_N$。在这种情况下，计算目标函数 $F$ 的梯度需要计算所有求和函数的梯度。当训练集巨大且没有简单公式时，计算梯度之和的成本变得非常高。为了在每次迭代中节省计算成本，设计了随机梯度下降算法，该算法在每一步采样一部分求和函数。

求和最小化问题经常出现在最小二乘和最大似然估计中。由于训练集巨大，随机梯度下降算法非常有效。当随机梯度下降算法应用于最小化平方和误差函数 (13.5) 时，有以下步骤：

- 选择参数向量 $\boldsymbol{w}$ 和学习率 $\eta$ 的初始值，其中 $\boldsymbol{w}$ 包含神经网络 (13.4) 中所有未知的权重参数。
- 重复直至获得近似最小值：
  - 随机打乱训练集中的样本。
  - 对于 $i = 1, \dots, N$，执行
    $$\boldsymbol{w}_{new} = \boldsymbol{w}_{old} - \eta \nabla_w f(\boldsymbol{w}|\boldsymbol{x}_1)$$

随机梯度下降算法的收敛性源于 Robbins 和 Siegmund (1971) 的引理，如下所示：

> **Robbins–Siegmund 引理** 当学习率 $\eta$ 以适当的速率下降，并且在相对温和的假设下，当目标函数 $f$ 是凸函数时，随机梯度下降几乎必然收敛到全局最小值。

## 13.5 神经网络中的正则化与早停

由于神经网络中输入和输出节点的数量通常由数据集的维度决定，隐藏层的数量及其节点数是可调整的自由参数，可以给出不同的预测性能。由于隐藏层和/或其节点的数量越大，网络中未知的权重和偏置参数就越多，因此我们可能预期在最大似然设置下，欠拟合和过拟合之间存在一个折衷，以达到最佳平衡性能。

为了控制神经网络模型的复杂度以避免过拟合问题，一种解决方案是选择相对较多的隐藏层和/或隐藏节点，然后通过在误差函数中添加正则化项来控制复杂度。最简单的正则化器是二次型，也称为权重衰减，其正则化误差形式为：

$$\widetilde{Error}(\boldsymbol{w}) = Error(\boldsymbol{w}) + \frac{\lambda}{2} \boldsymbol{w}'\boldsymbol{w} \quad (13.11)$$

其中 $\lambda$ 是正则化系数，用于控制模型复杂度，因为二次正则化项 $\frac{1}{2} \boldsymbol{w}'\boldsymbol{w}$ 可以视为权重向量 $\boldsymbol{w}$ 上的零均值高斯先验分布的负对数。

另一种控制神经网络复杂度的方法是早停。前馈神经网络的训练对应于误差函数的迭代减小。对于许多优化算法（如梯度下降），误差是关于训练数据集的非增函数。因此，网络中的有效参数数量在训练过程中是增长的。然而，当用训练好的神经网络模型的误差在

## 13.6 深度前馈网络与深度卷积神经网络

具有非常大量隐藏层和/或节点且没有反馈连接的神经网络被称为深度前馈网络。由于其在隐藏层数量和节点数量上具有高度的自由度，深度前馈神经网络可以被训练来学习高维非线性映射，这使其成为复杂任务的候选模型。然而，在图像识别等复杂任务上，深度前馈神经网络仍存在问题，因为图像尺寸较大，通常包含数百个变量（像素）。一个第一层具有一百个隐藏单元的深度前馈网络，就可能包含数万个权重。如此大量的参数增加了系统的容量，因此需要更大的训练数据集。此外，图像具有很强的二维局部结构：在空间或时间上邻近的变量（或像素）高度相关。这种局部相关性是在识别空间或时间对象之前，提取和组合局部特征这一众所周知的优势的原因，因为相邻变量的构型可以被归为少数几种类别（例如，边缘、角点...）。前馈网络的另一个缺陷是缺乏对平移或输入局部失变的内置不变性。

卷积神经网络（CNN）是基于局部连接和权重共享的思想发展起来的，因此通过强制权重配置在空间上的复制，平移不变性得以自动获得。在卷积神经网络的每一层中，输入与权重矩阵（也称为滤波器）进行卷积以创建特征图。换句话说，权重矩阵在输入上滑动，并计算输入与权重矩阵之间的点积。请注意，与常规神经网络不同，输出特征图中的所有值共享相同的权重。这意味着输出中的所有节点检测的正是完全相同的模式。CNN的局部连接和权重共享特性减少了可学习参数的总数，从而实现了更高效的训练。因此，卷积神经网络背后的直觉是，在每一层学习一个能够从输入中提取必要的、平移不变特征的权重矩阵。

考虑输入 $x_0, \dots, x_{N-1}$。在第一层，输入与一组 $H_1$ 个滤波器（权重） $\{w_h^{(1)}, 1 \le h \le H_1\}$ 进行卷积，输出为

$$z_h^{(1)}(i) = h\left(\sum_{j=-\infty}^{\infty} w_h^{(1)}(j)x_{i-j}\right) \quad (13.12)$$

其中 $w_h^{(1)}$ 是 $k$ 维的，这里 $k$ 是滤波器大小，控制着每个输出节点的感受野，并且 $1 \le i \le N-1$。在卷积神经网络中，节点 $a$ 的感受野被定义为前一层中输出作为节点 $a$ 输入的一组节点。

现在，输出特征图 $z^{(1)}$ 的维度是 $(N-k+1) \times H_1$，它与一组 $H_2$ 个滤波器（权重） $\{w_h^{(2)}, 1 \le h \le H_2\}$ 进行卷积，成为第2层的输入。类似于第一层，对输入应用非线性变换以产生输出特征图。重复相同的过程，第 $l$ 层（$2 \le l \le L$）的输出特征图为

$$z_h^{(l)}(i) = h\left(\sum_{j=-\infty}^{\infty} \sum_{m=1}^{H_{l-1}} w_h^{(l)}(j,m) \times z_m^{(l-1)}(i-j)\right) \quad (13.13)$$

其中 $w_h^{(l)}$ 的维度是 $k \times H_l$，输出特征图 $z^{(l)}$ 的维度是 $N_l \times H_l$，$N_l = N_{l-1}-k+1$。局部连接性是通过将神经网络中的加权和替换为对CNN中每个节点局部区域的卷积来实现的。节点的局部连接区域被称为该节点的感受野。

对于时间序列输入 $x_0, \dots, x_{N-1}$，为了学习时间序列内的长期依赖关系，使用了堆叠的空洞卷积层：

$$z_h^{(l)}(i) = h\left(\sum_{j=-\infty}^{\infty} \sum_{m=1}^{H_{l-1}} w_h^{(l)}(j,m) \times z_m^{(l-1)}(i-d \times j)\right). \quad (13.14)$$

通过这种方式，滤波器应用于输入向量中的每第 $d$ 个元素，使得模型能够学习远距离数据元素之间的连接。除了空洞卷积，对于时间序列输入 $x_0, \dots, x_{N-1}$，在边界周围用零填充输入是很方便的。这种零填充的大小取决于感受野的大小。

## 13.7 Python 编程

## 参考文献

考虑来自台湾一家银行（现金及信用卡发行方）的信用卡持卡人2005年10月的支付数据集。在总共25,000个观测值中，有5529个观测值（22.12%）是违约支付的持卡人。因此，目标变量 $y$ 是是否违约支付（是 = 1，否 = 0），解释变量是以下23个变量：

- $X_1$：给予的信用额度（新台币）：包括个人消费信用及其家庭（附属）信用。
- $X_2$：性别（1 = 男性；2 = 女性）。
- $X_3$：教育程度（1 = 研究生院；2 = 大学；3 = 高中；4 = 其他）。
- $X_4$：婚姻状况（1 = 已婚；2 = 单身；3 = 其他）。
- $X_5$：年龄（年）。
- $X_6$–$X_{11}$：2005年9月至4月的还款历史。（还款状态的度量尺度是：1 = 按时还款；1 = 还款延迟一个月；2 = 还款延迟两个月；...；8 = 还款延迟八个月；9 = 还款延迟九个月及以上）。
- $X_{12}$–$X_{17}$：2005年9月至4月的账单金额。
- $X_{18}$–$X_{23}$：2005年9月至4月的先前支付金额（新台币）。

Coenraad, M; Myburgh, Johannes C.; Davel, Marelie H. (2020). Gerber, Aurona (ed.). “CNN中的平移不变性与翻译不变性”. Artificial Intelligence Research. Communications in Computer and Information Science. Cham: Springer International Publishing. **1342**: 267–281.

Collobert, Ronan, Weston, Jason (2008-01-01). A Unified Architecture for Natural Language Processing: Deep Neural Networks with Multitask Learning. Proceedings of the 25th International Conference on Machine Learning. ICML’08. New York, NY, USA: ACM. pp. 160–167.

Dupond, Samuel (2019). “神经网络结构当前进展的全面综述”. *Annual Reviews in Control*. **14**: 200–230.

Graves, Alex; Liwicki, Marcus; Fernandez, Santiago; Bertolami, Roman; Bunke, Horst; Schmidhuber, Jürgen (2009). “一种用于改进无约束手写识别的新型连接主义系统” (PDF). *IEEE Transactions on Pattern Analysis and Machine Intelligence*. **31** (5): 855-868.

McCulloch, W. S. and W. Pitts (1943). A logical calculus of the ideas imminent in nervous activity. *Bulletin of Mathematical Biophysics* 5, 115–133.

Rosenblatt, F. (1962). Principles of Neurodynamics: Perceptrons and the Theory of Brain Mechanisms. Spartan.

Rumelhart, D. E., J. L. McClelland, and the PDP Research Group (Eds.) (1986). Parallel Distributed Processing: Explorations in the Microstructure of Cognition, Volume 1: Foundations. MIT Press.

Tealab, Ahmed (2018-12-01). “使用人工神经网络方法进行时间序列预测：系统综述”. *Future Computing and Informatics Journal*. **3** (2): 334–340.

Valueva, M.V.; Nagornov, N.N.; Lyakhov, P.A.; Valuev, G.V.; Chervyakov, N.I. (2020). “应用剩余数系统以降低卷积神经网络实现的硬件成本”. *Mathematics and Computers in Simulation*. Elsevier BV. **177**: 232–243.

Zhang, Wei (1990). “具有局部空间不变互连的并行分布式处理模型及其光学架构”. *Applied Optics*. **29** (32): 4790–7.

## 信用卡违约预测的替代机器学习方法*

作者：邓慧文，台湾阳明交通大学

本章是以下论文的修订扩展版：Huei-Wen Teng and Michael Lee. Estimation procedures of using five alternative machine learning methods for predicting credit card default. Review of Pacific Basin Financial Markets and Policies, 22(03):1950021, 2019. doi: https://doi.org/10.1142/S0219091519500218

## 14.1 引言

遵循 de Mello 和 Ponti (2018)、Bzdok 等 (2018) 等学者的研究，我们可以将机器学习定义为一种自动化构建分析模型的数据分析方法。它是人工智能的一个分支，基于系统可以从数据中学习、识别模式并在最小化人工干预下做出决策的理念。机器学习是金融科技最重要的工具之一。当通常的数据线性假设不成立时，机器学习尤其有用。在平衡条件下，以及当正态性和线性假设成立时，机器学习与参数方法（如普通最小二乘法）往往会产生相似的结果。由于机器学习本质上是搜索算法，因此面临着寻找使某个函数最小化的全局最小值的常见问题。机器学习通常可分为：(i) 监督学习，(ii) 非监督学习，以及 (iii) 其他（强化学习、半监督学习和主动学习）。监督学习包括：(i) 回归（lasso、ridge、logistic、loess、KNN 和样条回归）和 (ii) 分类（SVM、随机森林和深度学习）。非监督学习包括：(i) 聚类（K-means、层次树聚类）和 (ii) 因子分析（主成分分析等）。K 近邻（KNN）是一种简单的算法，它存储所有可用案例，并根据相似度度量（例如，距离函数）对新案例进行分类。KNN 已被应用于统计估计和模式识别等领域。

基于第 12 章和第 13 章讨论过的机器学习和深度学习的概念及方法论，本章展示了如何使用五种替代机器学习方法来预测信用卡违约。本章的组织结构如下：第 14.1 节是引言，第 14.2 节回顾文献。第 14.3 节介绍信用卡数据集。第 14.4 节回顾五种监督学习方法。第 14.5 节给出了寻找最优参数的研究计划，并比较了五种方法的学习曲线。第 14.6 节提供了总结和结论性评述。Python 代码见附录 14.1。

## 14.2 文献综述

机器学习是人工智能的一个子集，它通常使用通用且直观的方法赋予计算机（机器）从数据中学习的能力，从而无需显式编程即可改进在特定任务上的表现 (Samuel 1959)。由于其灵活性和通用性，机器学习已成功应用于多个领域，包括电子邮件过滤、网络入侵者或旨在数据泄露的恶意入侵者检测、光学字符识别、学习排序、信息学和计算机视觉 (Mitchell 1997; Mohri et al. 2012; De Mello and Ponti 2018)。近年来，机器学习在金融科技领域取得了丰硕的应用成果，例如欺诈预防、风险管理、投资组合管理、投资预测、客户服务、数字助理、营销、情绪分析和网络安全。

机器学习与统计学密切相关 (Bzdok et al. 2018)。事实上，统计学是数学的一个子领域，而机器学习是计算机科学的一个子领域。为了探索数据，统计学从一个概率模型开始，将模型拟合到数据，并使用残差分析验证该模型是否合适。如果模型不合适，可以使用残差分析来改进模型。一旦模型被证明合适，进一步可以使用关于模型参数的统计推断来确定感兴趣的因子是否显著。统计学能够解释某个因素是否真正重要，这使得它几乎在所有学科中都得到了广泛应用。

相反，机器学习更关注预测准确性，而非模型的可解释性。实际上，机器学习使用通用算法，旨在以对数据生成系统的最小假设来寻找模式。经典统计方法与机器学习技术的结合催生了一个融合领域，称为统计学习 (James et al. 2013)。

机器学习的应用领域大致可分为非监督学习和监督学习 (Hastie et al. 2008)。非监督学习指的是只有预测变量的情况，其试图提取代表数据中最独特和显著特征的特征。监督学习指的是同时拥有预测变量（也称为输入、解释或自变量）和响应变量（也称为输出或因变量）的情况，其试图从预测变量中提取能够最好地预测响应变量的重要特征。使用输入-输出对，监督学习通过样本从数据集中学习一个将输入映射到输出的函数 (Russell and Norvig 2010)。

在金融科技领域，机器学习近年来受到了广泛关注。例如，Heaton 等 (2017) 将深度学习应用于投资组合优化。随着高频交易的快速发展，日内算法交易成为一种流行的交易工具，而机器学习是预测基础资产收益的基本分析工具：Putra 和 Kosala (2011) 使用神经网络并在印尼股市验证了相关交易策略的有效性；Borovykh 等 (2018) 提出了一种卷积神经网络来预测标普 500 指数的时间序列。Lee (2020) 和 Lee 与 Lee (2020) 讨论了机器学习与金融计量经济学、数学和统计学之间的关系。

除了上述应用，机器学习还应用于金融领域的其他典型问题。例如，Solea 等 (2018) 使用统计学习技术识别下一个新兴国家。为了在经验资产定价中衡量资产风险溢价，Gu 等 (2018) 对使用机器学习的方法进行了比较分析，包括广义线性模型、降维、提升回归树、随机森林和神经网络。

为了预测信用卡持卡人的违约情况，信用评分模型提供了基于模型的信用卡客户违约概率估计。违约概率的预测模型已经使用针对二元结果的机器学习分类算法开发出来 (Hand and Henley 1997)。已有大量研究检验了替代机器学习算法或分类器的准确性。最近，Lessmann 等 (2015) 提供了迄今为止最全面的分类器比较，并将机器学习算法分为三类：个体分类器、同质集成和异质集成。

个体分类器使用单一的机器学习算法，例如 k 近邻、决策树、支持向量机和神经网络。Butaru 等 (2016) 使用来自六家大型银行的独特大型数据集测试了决策树、正则化逻辑回归和随机森林模型。研究发现没有单一模型适用于所有银行，并建议需要一种更定制化的方法来监督和监管金融机构，其中资本充足率和损失准备金等参数应根据每家银行的信用风险模型敞口和预测来具体规定。Sun 和 Vasarhelyi (2018) 在一个收集于巴西的规模为 711,397 的数据集上，证明了基于客户个人特征和消费行为的深度神经网络在预测性能上优于逻辑回归、朴素贝叶斯、传统神经网络和决策树。

也有研究提出了纳入数据复杂特征的新型机器学习方法。例如，Fernandes 和 Artes (2016) 将空间依赖性作为输入纳入逻辑回归，Maldonado 等 (2017) 提出了支持向量机用于同时进行分类和特征选择，并显式地纳入了属性获取成本。Addo 等 (2018) 基于机器学习和深度学习模型，在真实数据上提供了用于预测贷款违约概率的二元分类器。观察发现，基于树的模型比基于神经网络的方法更稳定。

另一方面，集成方法包含两个步骤：模型构建和预测组合。它可分为同质集成分类器和异质集成分类器。前者使用相同的分类算法，而后者使用不同的分类算法。Finlay (2011) 和 Paleologo 等 (2010) 已经证明同质集成分类器可以提高预测准确性。两种同质集成分类器是 bagging 和 boosting。Bagging 通过从原始数据的 bootstrap 样本中推导出独立的基础模型 (Breiman 1996)，而 boosting 迭代地添加基础模型以避免当前集成模型的错误 (Freund and Schapire 1996)。

异质集成方法使用不同的分类算法创建这些模型，这些模型对相同的数据有不同的视角，可能相互补充。除了基础模型的构建和预测组合外，异质集成还需要第三步来## 14.4 替代机器学习方法

搜索可用基础模型的空间。静态方法仅搜索一次基础模型，而动态方法则对每个案例重复选择步骤（Ko 等人，2008；Woloszynski 和 Kurzynski，2011）。对于静态方法，直接方法旨在最大化预测准确性（Caruana 等人，2006），而间接方法则优化基础模型之间的多样性（Partalas 等人，2010）。

## 14.3 数据描述

我们将机器学习技术应用于信用卡客户违约数据集。该信用卡数据集包含 29,999 个实例。信用卡客户违约数据集可在 http://archive.ics.uci.edu/ml/datasets/default+of+credit+card+clients 找到，最初由 Yeh 和 Lien（2009）进行分析。该数据集是台湾一家主要现金和信用卡发行商 2005 年 10 月的持卡人支付数据。该数据集包含 23 个不同的属性，用于判断一个人是否会拖欠其下一次信用卡还款。它包含信用额度、性别、教育程度、婚姻状况、年龄以及过去的付款历史，包括过去六个月的账单支付时长、账单金额以及实际支付金额。

响应变量为

- Y：下个月是否违约（1 = 违约；0 = 未违约）。我们使用以下 23 个变量作为解释变量：
- X₁：信用额度（新台币），
- X₂：性别（1 = 男性，2 = 女性），
- X₃：教育程度（1 = 研究生院；2 = 大学；3 = 高中；4 = 其他），
- X₄：婚姻状况（1 = 已婚；2 = 单身；3 = 其他），
- X₅：年龄（岁），
- X₆–X₁₁：从 2005 年 9 月追溯至 2005 年 4 月的过去每月付款历史（−1 = 按时付款；1 = 逾期一个月；2 = 逾期两个月；...；8 = 逾期八个月；9 = 逾期九个月及以上），
- X₁₂–X₁₇：从 2005 年 9 月追溯至 2005 年 4 月的过去每月账单金额（新台币），
- X₁₈–X₂₃：从 2005 年 9 月追溯至 2005 年 4 月的过去付款金额（新台币）。

该数据集很有趣，因为它包含两类属性。第一类是分类属性，如教育程度、婚姻状况和年龄。这些属性的可能取值范围非常小，如果这些分类属性之间存在高度相关性，那么分类算法将能够轻松识别它们并产生高准确率。第二类属性是过去的付款信息。这些属性只是整数，没有明确的类别划分，并且付款金额的可能范围要大得多。特别是，如果教育程度、婚姻状况、年龄等与付款违约之间没有强相关性，那么除了那些从不付款或总是付款的极端情况外，从过去的付款细节中通过算法预测结果可能会更加困难。图 14.1 绘制了热力图以显示属性之间的成对相关性。结果表明，大多数相关性接近于零，但在过去的每月付款（X₆,…,X₁₁）和过去的每月账单（X₁₂,…,X₁₇）特征中存在高度相关性。

## 14.4 替代机器学习方法

令 X = (X₁, …, Xₚ) 表示 p 维输入向量，令 Y = (Y₁, …, Yₐ) 表示 d 维输出向量。在其最简单的形式中，学习机是一个输入-输出映射，Y = F(X)。在统计学中，F(·) 通常是一个简单的函数，例如线性或多项式函数。相比之下，机器学习中 F(·) 的形式可能无法用简单函数表示。

下面，我们将通过示例介绍五种机器学习方法的核心思想：k-近邻、决策树、提升法、支持向量机和神经网络。每种机器学习方法的严格公式化推导将不在本章讨论范围内。

### 14.4.1 k-近邻

k-近邻（KNN）方法直观且易于实现。首先，需要选择一个距离度量（如欧几里得距离）来识别未知类别样本的 K 个近邻。其次，需要决定一个加权方案（均匀加权或距离加权）来汇总每个类别的得分。均匀加权方案对所有邻居赋予相同的权重，无论其与未知类别样本的距离如何，而距离加权方案则对距离较远的邻居赋予较低的权重。第三，对这些 K 个近邻的每个类别得分进行求和。最后，该样本的预测类别是得分最高的类别。

图 14.2 展示了一个示例。假设输出有两个类别（类别 A 和类别 B），有两个特征（x₁ 和 x₂）。一个未知类别的样本绘制为实心圆。KNN 预测该样本类别的过程如下：首先，我们选择欧几里得距离和均匀距离权重。如果 K = 3，在未知样本的三个最近邻中，有一个类别 A 的样本和两个类别 B 的样本。由于类别 B 的样本更多，KNN 预测该未知样本属于类别 B。如果 K = 6，在未知样本的六个最近邻中，有四个类别 A 的样本和两个类别 B 的样本。由于类别 A 出现的频率高于类别 B，KNN 预测该样本属于类别 A。

除了距离度量和加权方案外，还需要确定邻居数量 K。实际上，KNN 的性能对 K 的大小高度敏感。选择 K 没有严格的规则。在实践中，可以通过观察不同 K 值的预测准确率来选择 K，并选择达到最高训练分数和交叉验证分数的 K 值。关于如何计算这些分数的详细描述见第 14.4 节。

### 14.4.2 决策树

当目标输出变量是分类变量时，决策树也称为分类树。对于决策树，叶子节点代表类别标签，分支代表导致这些类别标签的特征的合取。决策树通常是自顶向下构建的，在每一步选择一个特征变量的映射，该映射能最好地分割项目集合。不同的算法选择不同的度量标准来衡量子集内目标变量的同质性。这些度量标准应用于每个候选子集，其结果值被组合起来以提供分割的质量。常见的度量标准包括基于熵概念的基尼指数或信息增益。

图 14.3 描绘了决策树的结构：决策树从一个根节点开始，由内部决策节点和叶节点组成。决策节点和叶节点从根节点分出，并通过分支连接。每个决策节点代表一个测试函数，其离散结果标记分支。决策树沿着这些分支增长到不同深度的内部决策节点。在每一步，数据通过一个不同的属性测试函数进行分类，该函数将数据引导至更深层次的内部决策节点，或者最终到达叶节点。

图 14.3 展示了一个简单的例子。假设一个面试者被分类为“拒绝录用”或“接受录用”。树从一个根节点开始。根节点是一个测试函数，检查薪资是否至少为 50,000 美元。如果数据答案为“否”并拒绝录用，则该分支以拒绝录用结束，因此表示为一个指示“拒绝”的叶节点。如果答案为是，则数据仍包含拒绝和接受录用的样本。因此，该分支导致第二个决策节点，检查面试者是否需要超过 1 小时的通勤时间，输出可以是“是”和“否”。如果数据答案为“是”并拒绝录用，则该分支以一个指示“拒绝”的叶节点结束。答案为否的数据包含拒绝和接受录用，因此该分支以另一个决策节点结束，检查是否提供育儿假。

同样，结果是是或否。对于输出为否的数据，所有数据都拒绝录用，因此该分支以一个指示“拒绝”的叶节点结束。答案为“是”的数据接受录用，因此该分支以一个指示“接受”的叶节点结束。

要应用决策树算法，我们使用训练数据集来构建决策树。对于未知类别的样本，我们只需使用决策树来找出该未知类别样本最终会落在哪个叶节点。

不同的算法选择不同的度量标准来衡量子集内目标变量的同质性。这些度量标准应用于每个候选子集，其结果值被组合起来以提供分割的质量。常见的度量标准包括基尼指数和## 信息增益。信息增益与基尼指数的主要区别在于，前者产生多个节点，而后者仅产生两个节点（真与假，即二分类）。

使用基尼指数（也称为基尼分裂和基尼不纯度）来生成下一个较低层节点的代表性决策树是分类与回归树（CART），它确实允许同时进行分类和回归。由于CART不受响应变量和自变量类型的限制，因而广受欢迎。

假设我们想要构建一个下一个较低层节点，可能的分类标签为 $i$，其中 $i = 1, \dots, c$。令 $p_i$ 代表在较低层节点中被分类为 $i$ 的样本数量比例。基尼指数定义为
$$\text{GiniIndex} = 1 - \sum_{i=1}^{c} (p_i)^2 \qquad (14.1)$$
用于构建下一个节点的属性是最大化基尼指数的那个属性。

信息增益正是决策树ID3和C4.5在构建下一个较低层节点时用来选择最佳属性或特征的度量标准（Mitchell 1997）。令 $f$ 表示一个候选特征，$D$ 表示当前节点的数据，$D_i$ 表示在较低层节点中被分类为标签 $i$ 的数据，其中 $i = 1, \dots, c$。$N = |D|$ 是当前节点的样本数量，$N_i = |D_i|$ 是在较低层节点中被分类为标签 $i$ 的样本数量。那么，信息增益定义为
$$IG(D,f) = I(D) - \sum_{i=1}^{c} \frac{N_i}{N} I(D), \qquad (14.2)$$
其中 $I$ 是一种不纯度度量，可以是公式（14.1）中定义的基尼指数或熵。熵定义为
$$I_e = - \sum_{i=1}^{c} p_i \log_2 p_i \qquad (14.3)$$
公式（14.2）可以看作是当前节点的原始信息减去使用属性 $f$ 划分数据 $D$ 后的预期不纯度。因此，选择 $f$ 是为了最大化 IG。熵和基尼不纯度在一般情况下表现相似，所以我们可以专注于其他参数的调整。

## 14.4.3 提升方法

在计算机科学领域，弱学习器是准确率较低的分类规则，而强学习器是准确率较高的分类规则。“提升”一词指的是将弱学习器转化为强学习器的一族算法。

有许多提升算法，例如 AdaBoost（自适应提升）、梯度提升树和 XGBoost。这里，我们重点关注 AdaBoost。

在一个迭代过程中，提升方法通过假设样本具有不同的分布来产生一系列弱学习器。为了选择分布，提升方法按如下步骤进行：
- 第一步：基础学习器（或第一个学习算法）为每个观测值分配相等的权重。
- 第二步：错误预测的观测值的权重被增加，以修改观测值的分布，从而获得第二个学习器。
- 第三步：重复第二步，直到达到基础学习算法的极限，或达到更高的准确率。

通过上述过程，获得一系列弱学习器。对新样本的预测基于每个弱学习器的平均值（或加权平均值），或基于所有这些弱学习器中获得更高投票的那个。

## 14.4.4 支持向量机

支持向量机（SVM）是最近发展起来的一种技术，最初用于模式分类。SVM 的思想是找到一个最大间隔超平面来分隔不同类别的数据点。图 14.4 展示了 SVM 如何用超平面将数据分成两类。

![](img/2631152e20bb00adcf47c6dc0a608814_293_0.png)

如果分类问题无法被线性超平面分隔，则必须通过一个映射函数将输入特征映射到更高维度的特征空间，该映射函数通过预先选择的核函数计算得出。核函数包括线性核、多项式核、Sigmoid 核和径向基函数（RBF）核。Yang (2007) 以及 Kim 和 Sohn (2010) 将 SVM 应用于信用评分问题，并表明 SVM 在准确率方面优于其他技术。

隐藏层意味着它们最初在数据中是不可见的，是人工构建的。层数 $L$ 称为架构的深度。神经网络结构的示意图见图 14.5。

## 14.4.5 神经网络

神经网络（NN），或称人工神经网络，其优势在于具有强大的学习能力，且无需对输入和输出变量之间的关系做任何假设。近期在信用风险分析中使用 NN 或其变体的研究可参见 Desai et al. (1996)，Malhotra 和 Malhotra (2002)，以及 Abdou et al. (2008)。

每一层由节点（也称为神经元）组成，表示来自前一层的信息的非线性变换。输入层中的节点接收每个训练样本的输入特征 $X = (X_1, ..., X_p)$，并将加权输出传递到隐藏层。输出层中的 $d$ 个节点表示输出特征 $Y = (Y_1, ..., Y_d)$。

NN 使用称为激活函数的简单函数连接输入-输出配对变量。一个简单的标准 NN 结构包括一个输入层、一个隐藏层和一个输出层。如果一个 NN 包含多于一个隐藏层，则也称为深度神经网络（或深度学习神经网络）。

令 $l \in \{1, 2, ..., L\}$ 表示从 1 到 $L$ 的层索引。NN 通过对输入特征施加 $L$ 次非线性变换，将数据学习到的特征在不同层之间传递，从而在数据上训练模型以进行预测。我们如下明确描述一个深度学习架构。对于隐藏层，可以应用各种激活函数，例如逻辑函数、Sigmoid 函数和径向基函数（RBF）。我们在表 14.1 中总结了一些激活函数及其定义。

假设 NN 中存在未知的 $L$ 层。原始的输入层和输出层也分别称为

令 $f^{(0)}, f^{(1)}, ..., f^{(L)}$ 为这些层给定的单变量激活函数。为简化符号，令 $f$ 为一个给定的激活函数。假设 $U = (U_1, ..., U_k)^\top$ 是一个 $k$ 维输入。我们简记 $f(U)$ 为

```
f(U) = (f(U1), ..., f(Uk))ᵀ
```

![](img/2631152e20bb00adcf47c6dc0a608814_294_0.png)

表 14.1：激活函数及其定义。

| 激活函数 | 定义 |
|---------------------|------------|
| 恒等函数 | $f(x) = x$ |
| 逻辑函数 | $f(x) = 1/(1 + \exp(-x))$ |
| 双曲正切函数 | $f(x) = \tanh(x)$ |
| 线性整流单元（ReLU）函数 | $f(x) = \max\{x, 0\}$ |

令 $N_l$ 表示第 $l$ 层的节点数，其中 $l = 1, \dots, L$。为符号一致，令 $N_0 = p$，$N_{(L+1)} = d$。为构建第 $l$ 层，令 $W^{(l-1)} \in \mathbb{R}^{N_l \times N_{l-1}}$ 为权重矩阵，$b^{(l-1)} \in \mathbb{R}^{N_l}$ 为阈值或激活水平，其中 $l = 1, \dots, L+1$。那么，第 $l$ 层的 $N_l$ 个节点 $Z^{(l)} \in \mathbb{R}^{N_l}$ 形成方式为
$Z^{(l)} = f^{(l-1)}\left(W^{(l-1)}Z^{(l-1)} + b^{(l-1)}\right),$
其中 $l = 1, \dots, L+1$。具体来说，深度学习神经网络通过以下迭代构建：
$Z^{(1)} = f^{(0)}\left(W^{(0)}X + b^{(0)}\right)$
$Z^{(2)} = f^{(1)}\left(W^{(1)}Z^{(1)} + b^{(1)}\right)$
$Z^{(3)} = f^{(2)}\left(W^{(2)}Z^{(2)} + b^{(2)}\right)$
$\vdots$
$Z^{(l)} = f^{(l-1)}\left(W^{(l-1)}Z^{(l-1)} + b^{(l-1)}\right)$
$\vdots$
$Z^{(L)} = f^{(L-1)}\left(W^{(L-1)}Z^{(L-1)} + b^{(L-1)}\right)$
$\hat{Y} = f^{(L)}\left(W^{(L)}Z^{(L)} + b^{(L)}\right)$

最后，深度学习神经网络通过 $\hat{Y}$ 进行预测，这基于输入 $W$ 和学习参数 $W = \{W^{(0)}, W^{(1)}, \dots, W^{(L)}\}$ 与 $b = \{b^{(0)}, b^{(1)}, \dots, b^{(L)}\}$。因此，深度学习神经网络通过以下方式预测 $Y$：
$F^{W,b}(X) := f^{(L)}\left(W^{(L)}Z^{(L)} + b^{(L)}\right).$

一旦深度神经网络的架构（即 $L$，以及 $i = 1, \dots, L$ 的 $N_l$）和激活函数 $f^{(l)}$（其中 $l = 1, \dots, L$）确定，我们需要解决训练问题以找到学习参数 $W = \{W^{(0)}, W^{(1)}, \dots, W^{(L)}\}$ 和 $b = \{b^{(0)}, \dots, b^{(L)}\}$，使得解 $\hat{W}$ 和 $\hat{b}$ 满足
$\hat{W}, \hat{b} = \arg\min_{W,b} \frac{1}{n} \sum_{i=0}^n L\left(Y^{(i)}, F^{W,b}(X^{(i)})\right)$
这里，$L$ 是损失函数。

构建 NN 的一些缺点总结如下。首先，输入和输出变量之间的关系是神秘的，因为 NN 的结构可能非常复杂。其次，如何设计和优化 NN 结构是通过复杂的实验过程确定的。例如，隐藏层数、每个隐藏层中的节点数以及每层的激活函数的不同组合会产生不同的分类准确率。因此，学习一个 NN 通常很耗时。

## 14.5 学习计划

在第 14.4.1 节中，我们描述了如何预处理数据，并介绍了 Python 编程。我们将 Python 脚本推迟到附录中。第 14.4.2 节详细描述了调优过程以决定最佳调优参数，因为在每种方法中选择最佳调优参数都没有快捷方式。这五种机器学习方法的性能使用学习曲线进行比较。

### 14.5.1 数据预处理与 Python 编程

首先，我们如下预处理数据。由于数据集相当完整，没有缺失数据问题。我们对连续变量（例如 $X_{12}$ 到 $X_{17}$ 以及 $X_{18}$ 到 $X_{23}$）取对数变换，因为它们是高度偏态的。

Python 由 Guido van Rossum 创建，于 1991 年首次发布，是一种用于通用编程的高级编程语言。Python 已成功应用于机器学习技术，应用广泛。有关使用 Python 进行机器学习，请参见 Raschka (2015)。为简单起见，我们在附录中提供 Python 代码，用于预处理数据并将机器学习方法应用于数据集。

### 14.5.2 调优最佳参数

参数的最佳组合基于测试分数和交叉验证分数等标准决定。为计算测试分数，我们将数据集随机分为 70% 的训练集和 30% 的测试集。在拟合算法时，我们只使用训练集。然后，我们使用剩余的 30% 测试集计算该方法的正确分类百分比，这也是预测准确率或测试分数。

此外，为了检验算法是否稳定以及是否存在过拟合问题，我们计算了交叉验证分数。我们进一步将70%的训练集划分为十个子集，使用其中九个子集作为训练数据来拟合算法，一个子集作为测试数据。通过轮换测试集，这十次预测准确率的平均值即为交叉验证分数。

我们选择最优调优参数的规则如下。我们首先绘制不同调优参数组合下的测试分数和交叉验证分数。最优调优参数是能够以最简单的方式达到最高测试分数的参数，而交叉验证分数则用于后续检查是否存在过拟合问题。

上述过程提供了一个选择最优调优参数的简单规则。我们注意到，还有其他选择最优调优参数的替代方法。例如，可以选择使性能度量（如F1分数或AUC）最大化的调优参数组合。

图14.6比较了不同调优参数组合下的测试分数和交叉验证分数：$k$的取值范围为1, 21, 41, ..., 81，以及两种加权方案（均匀加权和距离加权）。均匀加权和距离加权的测试分数大致相同，也与两个交叉验证分数接近。因此，我们选择更简单的均匀加权，并选择$k$为50，因为当$k$大于50时，所有四个分数似乎都趋于稳定。

![](img/2631152e20bb00adcf47c6dc0a608814_296_0.png)

图14.6 使用信用卡数据集的训练数据和交叉验证，$k$-近邻算法在均匀权重和距离权重下关于$k$的验证曲线

![](img/2631152e20bb00adcf47c6dc0a608814_296_1.png)

图14.7 使用信用卡数据集的训练数据和交叉验证，决策树在基尼指数和信息增益下关于最小样本分割数的验证曲线

图14.7比较了决策树的测试分数和交叉验证分数。我们测试了基尼指数和用于信息增益的熵作为分裂标准。我们改变了节点分裂所需的最小样本数，因为这有效地改变了对决策树的剪枝程度。较低的要求允许决策树将数据分割成小组，增加了树的复杂度，对应于较低的剪枝。较高的要求阻止了更多节点的创建，降低了树的复杂度，对应于较高的剪枝。

由于使用基尼指数和熵的测试分数接近，我们选择基尼指数作为默认的分裂标准。另一方面，训练分数和交叉验证分数都不受剪枝程度的影响。因此，我们选择80%的样本作为最小分割要求，以构建一个最大深度较小的决策树。

图14.8显示该算法收敛得相当快。这表明，与决策树类似，数据具有良好的聚类特性。就提升法而言，这意味着不存在许多困难实例，即异常实例，算法无法将其与其他相似实例进行比较。我们决定使用最大树深度为1，因为它更具通用性，且性能不逊于最大深度为2；同时使用10个估计器，因为它能提供更好的性能，且该数据集并未从更多估计器中获益。

![](img/2631152e20bb00adcf47c6dc0a608814_296_2.png)

图14.8 使用信用卡数据集的训练数据和交叉验证，提升法在树最大深度为一和二时关于估计器数量的验证曲线

![](img/2631152e20bb00adcf47c6dc0a608814_297_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_297_1.png)

图14.9 使用信用卡数据集的训练数据和交叉验证，支持向量机在多项式和RBF函数下关于最大迭代次数的验证曲线

图14.9比较了使用多项式核和RBF核的支持向量机在最大迭代次数分别为1100、1600、2100和2600时的测试分数和交叉验证分数。我们的实验建议使用RBF核，因为它的性能远优于多项式核，并且运行速度也比多项式核快。此外，我们使用最大迭代次数值为2100，因为更大的最大迭代次数值并未带来测试分数的进一步提升。

我们使用ReLU函数作为激活函数。对于神经网络，我们决定测试隐藏层数量和每个隐藏层中的神经元数量。图14.10比较了神经网络的测试分数和交叉验证分数。上图改变了隐藏层数量，建议我们选择三个隐藏层。在三个隐藏层的情况下，下图改变了每层中的隐藏神经元数量，建议我们每层使用15个神经元作为合适的大小。

![](img/2631152e20bb00adcf47c6dc0a608814_297_2.png)

图14.10 使用信用卡数据集的训练数据和交叉验证，神经网络分别在上图和下图中关于隐藏层数量和每层神经元数量的验证曲线

## 14.5.3 学习曲线

图14.11比较了这五种机器学习方法在使用第14.4.2节获得的最优调优参数时，准确率随样本数量（训练集大小）的变化情况，以观察准确率是否随样本数量增加而趋于稳定。结果表明，KNN、决策树和提升法的性能随样本数量增加而保持一致。但是，支持向量机的性能随样本数量增加而变差。结论是，对于信用卡数据集，决策树算法表现最佳。它不仅产生了最高的准确率，而且运行速度最快。

![](img/2631152e20bb00adcf47c6dc0a608814_297_3.png)

图14.11 信用卡数据集上，决策树、神经网络、提升法、支持向量机和k-近邻关于样本数量的学习曲线

## 14.6 总结与结论

在本章中，我们介绍了五种机器学习方法：k-近邻、决策树、提升法、支持向量机和神经网络，用于预测信用卡持卡人违约。为进行说明，我们使用一个包含29,999个实例和23个特征的数据集进行数据分析，并提供了实现的Python脚本。我们的研究表明，在预测信用卡持卡人违约方面，决策树在学习曲线方面表现最佳。

由于个人债务风险管理具有相当重要的意义，值得研究以下未来方向。本文的一个局限性是我们只使用了一个数据集。根据Butaru等人（2016）的研究，应使用多个数据集来展示机器学习算法的稳健性，并应进行成对比较以验证哪种机器学习算法优于其他算法（Demšar 2006; García and Herrera 2008）。

本章仅使用准确率作为衡量标准来比较不同的机器学习方法。实际上，除了标准度量（如精确率、召回率、F1分数和AUC）之外，考虑成本敏感框架或利润度量来比较不同的机器学习算法也很有趣，如Verbraken等人（2014）、Bahnsen等人（2015）和Garrido等人（2018）所做。

随着近年来海量数据的可用性，Moeyersoms和Martens（2015）解决了能源行业客户流失预测中的高基数属性问题。此外，预测更长期的违约或违约时间（使用生存分析）也很有趣。最后但同样重要的是，开发针对极罕见事件的方法具有相当重要的意义。所有上述问题都值得未来研究。在下一章中，我们将讨论如何使用深度神经网络预测信用卡逾期。

## 附录14.1：Python代码

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

dataset = pd.read_csv('C:\default_of_credit_card_clients.csv')
dataset.shape
dataset.head()
dataset = dataset.iloc[0:29999,:]
colForLog = ["X1",
            "X12","X13","X14","X15","X16","X17",
            "X18", "X19", "X20", "X21", "X22", "X23"]
for col in colForLog:
    dataset.loc[:, col] = ( dataset.loc[:, col] - dataset.loc[:,col].min()
    + dataset.loc[:,col].median()).apply(np.log)

dataset = dataset.drop(['Unnamed: 0'], axis = 1)

X = dataset.drop(['Y'],axis=1)
y = dataset['Y']

# Get 70-30 split to get the training-testing data
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y,
test_size=0.30, random_state = 42)


from sklearn import metrics # to get the accuracy
def calc_testing_score(X_train, y_train, X_test, y_test, clf):
    clf = clf.fit(X_train, y_train)
    y_pred = clf.predict(X_test)
    accuracy = metrics.accuracy_score(y_test, y_pred)
    return accuracy

from sklearn.neighbors import KNeighborsClassifier
```

```python
param_range = range(1, 100, 20)
# (a) 获取距离为均匀分布时的测试分数
for i in range(1, 100, 20):
    clf = KNeighborsClassifier(n_neighbors = i)
    clf2 = KNeighborsClassifier(n_neighbors = i, weights = "distance")
    accuracyTest = calc_testing_score(X_train, y_train, X_test, y_test, clf)
    accuracyTest2 = calc_testing_score(X_train, y_train, X_test, y_test, clf2)

### II. 决策树
from sklearn.tree import DecisionTreeClassifier
param_range = np.arange(.1, .9, .1)
for i in np.arange(.1, .9, .1):
    clf = DecisionTreeClassifier(min_samples_split = i)
    clf2 = DecisionTreeClassifier(criterion = "entropy", min_samples_split = i)
    accuracyTest = calc_testing_score(X_train, y_train, X_test, y_test, clf)
    accuracyTest2 = calc_testing_score(X_train, y_train, X_test, y_test, clf2)

### III. 提升法
from sklearn.ensemble import AdaBoostClassifier
param_range = range(10, 109, 10)
for i in range(10, 109, 10):
    clf = AdaBoostClassifier(
    base_estimator = DecisionTreeClassifier(max_depth = 1),
    n_estimators = i)
    clf2 = AdaBoostClassifier(
    base_estimator = DecisionTreeClassifier(max_depth = 2),
    n_estimators = i)
    accuracyTest = calc_testing_score(X_train, y_train, X_test, y_test, clf)
    accuracyTest2 = calc_testing_score(X_train, y_train, X_test, y_test, clf2)

### IV. 支持向量机
from sklearn.svm import SVC
param_range = range(1000, 5003, 500)
for i in range(1000, 10003, 500):
    clf = SVC(kernel = "poly", max_iter = i)
    clf2 = SVC(kernel = "rbf", max_iter = i)
    accuracyTest = calc_testing_score(X_train, y_train, X_test, y_test, clf)
    accuracyTest2 = calc_testing_score(X_train, y_train, X_test, y_test, clf2)

### V. 神经网络
from sklearn.neural_network import MLPClassifier
# (a) 隐藏层数量
param_range = range(1, 8, 1)
tup = (100,)
for i in range(1, 8, 1):
    tup2 = (i, 10)
    clf = MLPClassifier(activation = 'relu', hidden_layer_sizes = tup2)
    accuracyTest = calc_testing_score(X_train, y_train, X_test, y_test, clf)

# (b) 神经元数量的大小
param_range = range(1, 36, 5)
for i in range (1, 36, 5):
    clf = MLPClassifier(hidden_layer_sizes = (i, i, i))
    accuracyTest = calc_testing_score(X_train, y_train, X_test, y_test, clf)

## 参考文献

Abdou, H., Pointon, J. and Masry, A.E. (2008). Neural Nets Versus Conventional Techniques in Credit Scoring in Egyptian Banking. *Expert Systems with Applications* 35(2), 1275–1292.

Addo, P.M., Guegan, D. and Hassani, B. (2018). Credit Risk Analysis Using Machine and Deep Learning Models. *Risks* 6(2), 38.

Bahnsen, A.C., Aouada, D. and Ottersten, B. (2015). A Novel Cost-sensitive Framework for Customer Churn Predictive Modeling. *Decision Analytics* 2(5), 1–15.

Borovykh, A., Bohte, S. and Oosterlee, C. (2018). Conditional Time Series Forecasting with Convolutional Neural Networks. https://arxiv.org/abs/1703.04691v4 (retrieved June 15, 2018).

Breiman, L. (1996). Bagging predictors. Machine Learning, 24, 123–140.

Butaru, F., Chen, Q., Clark, B., Das, S., Lo, A.W. and Siddique, A. (2016). Risk and Risk Management in the Credit Card Industry. *Journal of Banking and Finance* 72, 218–239.

Bzdok, D., Altman, N. and Krzywinski, M. (2018). Statistics Versus Machine Learning. *Nature Methods* 15(4), 233–234.

Caruana, R., Munson, A., & Niculescu-Mizil, A. (2006). Getting the most out of ensemble selection. Proceedings of the 6th international conference on data mining (pp. 828–833). Hong Kong, China: IEEE Computer Society.

De Mello, R.F. and Ponti, M.A. (2018). *Machine Learning: A Practical Approach on the Statistical Learning Theory*. Springer.

Demsar, J. (2006). Statistical Comparisons of Classifiers Over Multiple Data Sets. *Journal of Machine Learning Research* 7, 1–30.

Desai, V.S., Crook, J.N. and Overstreet, G.A. (1996). A Comparison of Neural Networks and Linear Scoring Models in the Credit Union Environment. *European Journal of Operational Research* 95(1), 24–47.

Fernandes, G.B. and Artes, R. (2016). Spatial Dependence in Credit Risk and its Improvement in Credit Scoring. *European Journal of Operational Research* 249, 517–524.

Finlay, S. (2011). Multiple classifier architectures and their application to credit risk assessment. European Journal of Operational Research, 210, 368–378.

Freund, Y., & Schapire, R. E. (1996). Experiments with a new boosting algorithm. In L. Saitta (Ed.), Proceedings of the 13th international conference on machine learning (pp. 148–156). Bari, Italy: Morgan Kaufmann.

García, S. and Herrera, F. (2008). An Extension on “Statistical Comparisons of Classifiers over Multiple Data Sets” for all Pairwise Comparisons. *Journal of Machine Learning Research* **9**, 2677–2694.

Garrido, F., Verbeke, W. and Bravo, C. (2018). A Robust Profit Measure for Binary Classification Model Evaluation. *Expert Systems with Applications* **92**, 154–160.

Gu, S., Kelly, B. and Xiu, D. (2018). Empirical Asset Pricing via Machine Learning. Technical Report No. 18–04, Chicago Booth Research Paper.

Hand, D. J., & Henley, W. E. (1997). Statistical classification models in consumer credit scoring: A review. *Journal of the Royal Statistical Society: Series A (General)*, **160**, 523–541.

Hastie, T., Tibshirani, R. and Friedman, J. (2008). *The Elements of Statistical Learning: Data Mining, Inference, and Prediction*. Springer, New York.

Heaton, J.B., Polson, N.G. and White, J.H. (2017). Deep Learning for Finance: Deep Portfolios. *Applied Stochastic Models in Business and Industry* **33**(3), 3–12.

James, G., Witten, D. Hastie, T. and Tibshirani, R. (2013). *An Introduction to Statistical Learning: With Applications in R*. Springer.

Kim, H.S. and Sohn, S.Y. (2010). Support Vector Machines for Default Prediction of SMEs Based on Technology Credit. *European Journal of Operational Research* **201**(3), 838–846.

Ko, A. H. R., Sabourin, R., & Britto, J. A. S. (2008). From dynamic classifier selection to dynamic ensemble selection. *Pattern Recognition*, **41**, 1735–1748.

Kumar, P. R., & Ravi, V. (2007). Bankruptcy prediction in banks and firms via statistical and intelligent techniques—A review. *European Journal of Operational Research*, **180**, 1–28.

Lee, C.F. (2020). Financial Econometrics, Mathematics, Statistics, and Financial Technology: An Overall View. *Review of Quantitative Finance and Accounting*. Forthcoming.

Lee, C.F. and Lee, J. (2020). *Handbook of Financial Econometrics, Mathematics, Statistics, and Machine Learning*. World Scientific, Singapore. Forthcoming.

Lessmann, S., Baesens, B., Seow, H.-V. and Thomas, L.C. (2015). Benchmarking State-of-the-Art Classification Algorithms for Credit Scoring: An Update of Research. *European Journal of Operational Research* **247**, 124–136.

Maldonado, S., Pérez, J. and Bravo, C. (2017). Cost-Based Feature Selection for Support Vector Machines: An Application in Credit Scoring. *European Journal of Operational Research* **261**, 656–665.

Malhotra, R. and Malhotra, D.K. (2002). Differentiating Between Good Credits and Bad Credits Using Neuro-Fuzzy Systems. *European Journal of Operational Research* **136**(1), 190–211.

Mitchell, T. (1997). *Machine Learning*. McGraw-Hill.

Moeyersoms, J. and Martens, D. (2015). Including High-cardinality Attributes in Predictive Models: A Case Study in Churn Prediction in the Energy Sector. *Decision Support Systems* **72**, 72–81.

Mohri, M., Rostamizadeh, A. and Talwalkar, A. (2012). *Foundations of Machine Learning*. MIT Press.

Paleologo, G., Elisseef, A., & Antonini, G. (2010). Subbagging for credit scoring models. *European Journal of Operational Research*, **201**, 490–499.

Partalas, I., Tsoumakas, G., & Vlahavas, I. (2010). An ensemble uncertainty aware measure for directed hill climbing ensemble pruning. *Machine Learning*, **81**, 257–282.

Putra, E.F. and Kosala, R. (2011). Application of Artificial Neural Networks to Predict Intraday Trading Signals. In *Proceedings of 10th WSEAS international conference on e-activity*, Jakatar, Island of Java, pp. 174–179.

Raschka, S. (2015). *Python Machine Learning*. Packt, Birmingham, UK.

Russell, S. and Norvig, P. (2010). *Artificial Intelligence: a Modern Approach*, 3rd Edition. Prentice-Hall.

Samuel, A.L. (1959). Some Studies in Machine Learning Using the Game of Checkers. *IBM Journal of Research and Development* **3**(3), 210–229.

Solea, E., Li, B. and Slavković, A. (2018). Statistical Learning on Emerging Economies. *Journal of Applied Statistics* **45**(3), 487–507.

Sun, T. and Vasarhelyi, M. A. (2018). Predicting Credit Card Delinquencies: An Application of Deep Neural Network. *Intelligent Systems in Accounting, Finance and Management* **25**, 174–189.

Woloszynski, T., & Kurzynski, M. (2011). A probabilistic model of classifier competence for dynamic ensemble selection. *Pattern Recognition*, **44**, 2656–2668.

Yang, Y.X. (2007). Adaptive Credit Scoring with Kernel Learning Methods. *European Journal of Operational Research* **183**(3), 1521–1536.

Verbraken, T., Bravo, C., Weber, R. and Baesens, B. (2014). Development and Application of Consumer Credit Scoring Models Using Profit-based Classification Measures. *European Journal of Operational Research* **238**(2), 505–513.

Yeh, I.-C. and Lien, C.-H. (2009). The Comparisons of Data Mining Techniques for the Predictive Accuracy of Probability of Default of Credit Card Clients. *Expert Systems with Applications* **36**, 2473–2480.
```## 深度学习及其在信用卡逾期预测中的应用

作者：孙婷，新泽西学院

## 15.1 引言

本章旨在介绍深度学习（亦称为深度神经网络（DNNs））的理论，并提供其应用于信用卡逾期预测的实例。它阐述了DNN的内部工作原理，将其与传统机器学习算法进行区分，描述了其结构和超参数优化，并讨论了深度学习和其他机器学习算法（例如，正则化、交叉验证和欠/过采样）中常用的技术。它演示了该算法如何用于解决现实问题。本章部分采用了孙与瓦萨雷利（Sun and Vasarhelyi, 2018）研究中的数据分析部分，以说明如何将深度学习算法的理论付诸实践。

全球范围内，信用卡逾期风险正日益增高。在美国，根据NerdWallet的统计数据，“2020年3月，信用卡循环余额达到了4388亿美元”，并且“过去一年信用卡债务增长了6%以上，过去五年增长了31%以上”（Issa 2019）。

已有多种机器学习技术被提议用于评估信用卡相关风险并表现出色，例如判别分析、逻辑回归、决策树和支持向量机（Marqués et al. 2012），以及传统的人工神经网络（Koh and Chan 2002; Thomas 2000）。作为一项新兴的人工智能技术，深度学习已在医疗保健、计算机游戏以及其他数据复杂且庞大的领域得到应用并取得了“最先进的”性能（Hamet and Tremblay 2017）。这项技术在人类决策能力不足的许多其他领域展现出巨大潜力（Ohlsson 2017）。

孙与瓦萨雷利（Sun and Vasarhelyi, 2018）撰写了一篇题为“预测信用卡逾期：深度神经网络的应用”的论文。他们论文中使用的数据来自巴西一家大型银行，包含持卡人的人口统计特征（例如职业、年龄、居住地区）和历史交易信息（例如现金提取总额）。其目标是使用深度学习方法评估信用卡逾期风险。该研究证明了DNN在协助金融机构量化和管理信用风险，以支持信用卡发放和贷款审批决策方面的有效性。所提出的深度学习模型与其他机器学习算法进行了比较，发现在F1分数和AUC（两者均为整体预测准确性的度量指标）方面优于其他算法。结果表明，对于具有大规模数据量、严重不平衡问题和复杂结构的数据集，深度学习可成为帮助检测异常值的有效工具。

本章其余部分组织如下。第二节回顾了除孙与瓦萨雷利（Sun and Vasarhelyi, 2018）之外，其他使用深度学习预测违约风险的先前文献。第三节概述了深度学习方法并介绍了深度学习的结构及其超参数。第四节描述了数据集和属性。第五节和第六节分别呈现和报告了建模过程和结果。第七节总结本章。

## 15.2 文献综述

评估信用卡逾期风险是信用风险管理中的一个挑战性问题。先前的研究认为这是一个复杂且非线性的问题，需要复杂的方法（Albanesi and Domonkos 2019）。使用深度学习技术预测信用卡逾期的研究流包含的论文数量有限。哈莫里等人（Hamori et al. 2018）使用来自UCI机器学习库的数据集，开发了一系列机器学习模型来预测信用卡违约付款。该数据集共有30,000个观测值，其中6,636个观测值为违约付款。共有23个预测变量，包括持卡人的基本人口统计数据、历史付款记录、账单金额以及先前付款金额等信息。他们比较了具有不同激活函数的深度学习模型与集成学习技术、袋装法、随机森林和提升法的性能。结果显示，提升法具有最强的预测能力，而深度学习模型的性能依赖于激活函数（即Tanh和ReLu）、隐藏层数量以及正则化方法（即Dropout）的选择。

作为深度学习的简单应用，张等人（Zhang et al. 2017）也分析了来自UCI机器学习库的数据集，并开发了一个信用卡违约预测模型。他们的数据代表了2005年台湾的信用卡违约情况，包含22个预测变量，如年龄、教育程度、婚姻状况和金融账户特征。开发的深度学习模型的结果与线性回归和支持向量机的结果进行了比较。研究发现，深度学习在处理能力方面优于其他模型，适合处理大型、复杂的金融数据。

滕与李（Teng and Lee 2019）使用从台湾一家大型银行获得的、包含23个预测变量的29,999个观测值的数据集（来自UCI机器学习库），研究了五种技术（最近邻、决策树、提升法、支持向量机和神经网络）对信用卡违约的预测能力。他们的工作显示了与先前研究不一致的结果：在验证曲线方面，决策树在所有其他方法中表现最佳。

阿尔巴内西与多莫诺斯（Albanesi and Domonkos 2019）声称，深度学习方法“专门为预测具有高维数据和影响感兴趣结果的因素之间复杂非线性交互模式的环境而设计，在这种环境中，标准回归方法表现不佳”。他们利用来自Experian信用局的匿名化信用文件数据，提出了一种基于深度学习的消费者违约预测模型。数据包含超过100万户家庭的200多个变量，描述了信用卡、银行卡、其他循环信贷、汽车贷款、分期贷款、商业贷款等信息。对于所提出的模型，他们在每一层应用了Dropout，并在所有神经元上使用了ReLu。他们的结果表明，所提出的模型始终优于传统信用评分模型。

## 15.3 方法论

### 15.3.1 深度学习概述

深度学习也称为深度神经网络（DNN）。由于技术限制，尽管人工神经网络的概念已有数十年历史，但直到2000年代初期，随着辛顿等人（Hinton et al. 2006）在名为“深度信念网络的快速学习算法”的论文中首次引入深度学习，ANN才取得了坚实进展。在他们的论文中，辛顿及其同事开发了一个能够高精度分类手写数字的深度神经网络。此后，学者们探索了这项技术，并证明深度学习能够在各个领域（如自动驾驶汽车、围棋游戏和自然语言处理（NLP））取得最先进的成就。

DNN由多个相互全连接的人工神经元层组成。DNN的核心思想是，这些神经元层从海量观测数据中自动学习，识别潜在模式，并将数据分类到不同类别。如图15.1所示，一个简单的DNN由相互连接的神经元层（在图15.1中用圆圈表示）组成。它包含一个输入层、两个隐藏层和一个输出层。输入层接收原始数据，识别数据的最基本元素，并将其传递给隐藏层。隐藏层进一步分析、提取数据表征，并将输出发送到下一层。输出层在接收到来自其前一层的数据表征后，将数据分类到预定义的类别中（例如，学生的成绩A、B和C）。在每一层中，神经元执行复杂的非线性计算，并为输出分配一个权重。然后，加权输出通过一个变换组合起来，并传递到下一层。随着数据在从一层到另一层的过程中被处理和传输，DNN提取出相对于其他、更低级别的表征所定义的更高级别的数据表征（Bengio 2012a, b; Goodfellow et al. 2016; Sun and Vasarhelyi 2017）。

### 15.3.2 深度学习与传统机器学习方法

DNN是传统人工神经网络的一个特例，具有更深层次级的神经元层。当今海量可用数据和计算能力的巨大增长，使得训练具有深层级结构的神经网络成为可能。由于其巨大的深度和海量的神经元，DNN具有远超过只有一两个隐藏层的传统网络的表示能力。在DNN中，随着模型训练的每次迭代，输出层提供的最终分类结果将与实际观测值进行比较。

## 15.3.3 深度神经网络的结构与超参数

深度学习的一个关键特征是在特征工程方面表现卓越。传统的机器学习通常依赖人类专家的知识来识别关键数据特征，以降低数据复杂性并消除无关属性造成的噪声，而深度学习则能够**无需人工干预**，自动从数据本身学习高度抽象的特征（Sun and Vasarhelyi 2017）。例如，一个训练用于人脸识别的卷积神经网络（CNN）可以在第一层和第二层识别出像素和边缘等基本元素，在后续层中识别出面部的各个部分，最终输出作为面部的高层表征。深度神经网络的这一特点被认为是“*相比传统机器学习的重大进步*”（Shaikh 2017）。深度学习与其他机器学习技术的另一个重要区别在于其性能随数据规模的增加而提升。深度学习算法从历史样本中学习，因此需要足够大量的数据来理解其背后的复杂模式。当数据集较小或较简单时，深度神经网络的性能可能不优于决策树等传统机器学习算法，但其性能会随数据规模的增加而显著提升（Shaikh 2017）。

### （1）层与神经元

如前所述，深度神经网络由包含神经元的层构成。构建深度神经网络时，首先需要确定层数和每层的神经元数。深度神经网络有多种类型，例如多层感知机（MLP）、卷积神经网络（CNN）、递归神经网络（RNN）以及循环神经网络（RNN）。其结构如下：

a. **输入层**  
输入层只有一个，其目标是接收数据。该层包含的神经元数量通常等于数据中的变量数量（有时会包含一个额外的偏置神经元）。

b. **输出层**  
与输入层类似，深度神经网络只有一个输出层。输出层的神经元数量取决于模型的目标。如果模型是回归器，输出层只有一个神经元；如果是分类器，神经元数量则取决于因变量的类别标签数。

c. **隐藏层**  
选择隐藏层数量和每层神经元数并无“经验法则”，它取决于问题的复杂性和数据的特性。对于许多问题，可以从单个隐藏层开始，检查预测准确率，然后逐渐增加层数，直到测试误差不再改善为止（Bengio 2012a, b）。同样，神经元数量的选择也基于“试错法”。本文从最小神经元数开始，逐渐增加规模，直到模型达到最佳性能。换言之，当模型开始过拟合训练集时，便停止增加神经元。

因此，深度学习在非结构化数据分析方面表现出色，并取得了显著突破。它现在可以实时自动检测图像中的物体（Szegedy 2014）、翻译语音（Levy 2016）、理解文本（Abdulkader et al. 2016），并以超越人类水平的性能（Heaton et al. 2016）进行围棋对弈（Silver et al. 2016）。领先会计师事务所的专业人员正深入研究这项技术。毕马威的Clara可以审查全量数据以检测异常；普华永道的Halo能够进行风险评估；德勤的Argus可以审查发票和电子邮件等文本文件；安永开发了语音识别系统Goldie。

深度神经网络通过计算误差，并在后续训练轮次中更新权重和其他参数，从而逐渐从数据中“学习”。经过多轮模型训练，算法不断迭代数据，直到误差无法进一步降低（Sun and Vasarhelyi 2017）。然后使用验证数据检查模型是否过拟合，并使用所选模型对保留数据进行预测，即样本外测试。本文将在下一节讨论权重、迭代、过拟合和样本外测试的概念。

### （2）其他超参数

#### a. 权重与偏置

根据前面的讨论，我们了解到在神经网络中，输入由输入层的神经元接收，然后在相互全连接的神经元层之间传递。前一层的输入必须足够强，才能传递到后续层。为了使输入数据能够在层间传递，会对输入数据应用权重和偏置项，以控制层间连接的强度。也就是说，权重会影响输入对输出的影响程度。在训练开始前，神经网络会被赋予随机的权重和偏置。随着训练的持续，基于“试错法”调整权重和偏置，直到模型达到最佳预测性能，即期望值与模型输出之间的差异（由后面将讨论的代价函数表示）最小化。$^{4}$偏置是一个常数项，被添加到输入与权重的乘积中，旨在将输出向正方向或负方向偏移，以减少其方差。假设你希望一个深度神经网络在所有输入为0时返回2。如果激活函数（即输入与权重的乘积）的结果是0，你可以添加一个值为1的偏置来确保输出为1。如果不包含偏置会怎样？深度神经网络只是对输入和权重执行矩阵乘法，这很容易引入过拟合问题（Malik 2019）。

#### b. 代价函数

代价函数是衡量神经网络针对给定训练样本和期望输出的性能的一种度量。代价函数的一个例子是均方误差（MSE），它简单地计算每个输出与真实值之间的平方差并取平均值。其他更复杂的例子包括交叉熵代价、指数代价、Hellinger距离、Kullback–Leibler散度等。

#### c. 激活函数

激活函数是在当前神经元接收到的输入与传递给下一层神经元的输出之间应用的一种数学函数。$^{5}$具体而言，激活函数用于为深度神经网络引入非线性。它是对输入数据执行的非线性变换，变换后的输出将作为输入数据传递到下一层（Radhakrishnan 2017）。激活函数帮助神经网络学习复杂数据并提供准确预测。如果没有激活函数，神经网络的权重只会执行线性变换，即使层堆叠得很深也等效于单层网络，过于简单而无法学习复杂数据（Gupta 2017）。相反，“*具有足够规模和非线性激活函数的深度神经网络理论上可以逼近任何连续函数*”（Géron 2019）。

一些常用的非线性激活函数包括Sigmoid（也称为Logistic）、TanH（双曲正切）、ReLU（线性整流单元）、Leaky ReLU、参数化ReLU、Softmax、Swish等。每种函数都有其优缺点，激活函数的选择依赖于试错。分类MLP通常在隐藏层使用ReLU，在输出层使用Softmax或Sigmoid（Géron 2019）。

如图15.2所示，该图描述了神经网络的内部工作原理。在神经网络中，神经元是基本的处理单元，执行两项功能：收集输入并产生输出。神经元一旦接收到每个输入，就会将其乘以一个权重，将乘积求和并加上偏置，然后应用激活函数产生输出，如图15.2所示（Mohamed 2019）。

#### d. 学习率、批大小、迭代次数和周期

由于机器学习项目通常使用有限规模的数据，为了优化学习过程，本研究采用迭代过程，不断调整模型权重或偏置的值。这种策略称为梯度下降（Rumelhart et al. 1986; Brownlee 2016b）。明确地说，仅更新一次参数是不够的，因为这会导致欠拟合（Sharma 2017）。因此，需要将整个训练数据通过（前向和后向）传递并进行学习。

## e. 过拟合与正则化

一个非常复杂的模型可能会导致过拟合问题，这意味着模型在训练集上表现优异，但在测试集上的预测准确率却很低。这是因为像深度神经网络这样的复杂模型能够检测到训练集中的特殊模式。如果数据包含大量噪声（或者数据量太小），模型实际上检测到的是噪声本身的模式，而不是泛化到测试集（Geron 2019）。

为了避免过拟合，可以采用正则化约束来简化模型，从而减少泛化误差。需要调整正则化参数，以控制学习过程中应用的正则化强度。

有几种正则化技术，如L1和L2正则化、Dropout和早停法。L1或L2正则化通过向损失函数添加惩罚项来限制模型的容量。正则化强度由其参数值（例如，lambda）控制。通过添加正则化项，权重矩阵的值会减小，从而降低模型的复杂度（Kumar 2019）。Dropout是深度神经网络中最常用的正则化技术之一。在每次学习迭代中，它会随机移除一些神经元及其所有传入和传出的连接。Dropout可以应用于输入层和隐藏层。这种方法可以被视为一种集成技术，因为它允许每次迭代使用不同的神经元集合，从而产生不同的输出集合。一个参数（概率）用于控制将被删除的神经元数量（Jain 2018）。

早停技术是一种交叉验证策略，我们将一部分训练集划分为验证集。我们使用训练集学习数据模式来构建模型，并在验证集上评估模型的性能。具体来说，研究会监控模型在验证集上的预测误差。如果模型在验证集上的性能没有改善，而训练误差在下降，则会立即停止进一步训练模型。需要配置两个参数：一个是需要监控的量（例如，验证误差）；另一个是在训练停止前，性能没有进一步改善的轮数（Jain 2018）。

## 15.4 数据

数据分析部分使用的信用卡数据来自巴西一家大型银行。最终数据集由三个子集组成，包括：
- (1) 描述信用卡持有人个人特征的数据集（例如，性别、年龄、年收入、居住地、职业、账户年龄和信用评分）；
- (2) 提供银行在2013年9月记录的账户级累积交易信息的数据集（例如，账户被计费的频率、付款次数和国内现金取款次数）；
- (3) 包含2013年6月账户级交易的数据集（例如，进行的信用卡循环付款、授权交易金额超过信用卡付款额度的金额，以及逾期天数）。

原始交易集包含基于2013年6月交易的6,516,045条账户级记录，其中45,017条是使用逾期信用卡进行的，6,471,028条是合法的。对于每个信用卡持有人，原始交易集与个人特征集和累积交易集相匹配。这项工作的目标是研究信用卡持有人的特征和消费行为，并利用它们开发一个用于信用卡逾期的智能预测模型。一些交易数据在信用卡持有人级别进行了汇总。例如，客户进行的所有交易在其拥有的所有信用卡上进行汇总，并生成一个新变量TRANS_ALL。另一个派生变量TRANS_OVERLMT是客户在其拥有的所有信用卡上进行的授权交易超过信用额度的平均金额。

表15.1 数据结构

面板A：逾期与合法观测值

| 数据集 | 逾期观测值（百分比） | 合法观测值（百分比） | 总计（百分比） |
| :--- | :--- | :--- | :--- |
| 信用卡数据 | 6,537 (0.92%) | 704,860 (99.08%) | 711,397 (100%) |

面板B：数据内容

| 数据类别⁷ | 数据字段数量 | 时间段 |
| :--- | :--- | :--- |
| 客户特征 | 15 | 截至2013年9月 |
| 累积交易信息 | 6 | 截至2013年9月 |
| 交易信息 | 23 | 2013年6月 |
| 总计 | 44 | |

经过汇总、标准化、剔除具有缺失变量的观测值以及丢弃零方差变量后，共有44个输入数据字段（其中，15个字段与信用卡持有人特征相关，6个变量提供基于银行截至2013年9月记录的信用卡持有人所有历史交易的累积信息，23个属性总结了2013年6月的账户级记录），这些字段与711,397名信用卡持有人相关联。换句话说，对于每个信用卡持有人，有15个变量描述其个人特征，6个变量总结其过去的消费行为，23个变量报告客户在2013年6月使用其拥有的所有信用卡进行的交易。最终数据是不平衡的，因为只有6,537名客户逾期。在本研究中，当信用卡客户的任何信用卡账户在2013年9月因信用卡逾期而被银行永久冻结时，该客户被定义为逾期。表15.1总结了输入数据。输入数据字段在附录15.1中列出并解释。

图形用户界面，为每个操作（例如，选择超参数）提供点击式界面。⁸ 此功能使编程技能有限的用户（如审计员）能够比使用其他工具更容易地构建自己的机器学习模型。

## 15.5 实验分析

数据分析过程在英特尔（R）至强（R）CPU（64 GB RAM，64位操作系统）上执行。本分析中使用的软件是H₂O，一个开源的机器学习和预测分析平台。H₂O提供深度学习算法，帮助用户根据不同的问题训练深度神经网络（Candel et al. 2020）。本研究使用H₂O Flow，这是H₂O的笔记本式用户界面。它是一个基于浏览器的交互式环境，允许用户导入文件、拆分数据、开发模型、迭代改进模型并进行预测。H₂O Flow将命令行计算与

## 15.5.1 数据拆分

机器学习中数据拆分的目标是在将模型投入生产之前，评估模型对新数据的泛化能力。整个数据被分为两个集合：训练集和测试集。数据分析师通常使用训练集训练模型，并使用测试集进行测试。通过评估测试集上的错误率，数据分析师可以评估未来新数据上的错误率。但如何选择最佳模型？更具体地说，如何确定使模型优于其他模型的最佳超参数集？一个解决方案是通过将部分训练集保留为验证集，并监控所有候选模型在验证集上的性能来调整这些超参数。通过这种方法，多个具有不同超参数的模型在缩减后的训练集（即完整训练集减去验证集）上进行训练，并将选择在验证集上表现最佳的模型。当前分析使用交叉验证技术。交叉验证⁹是一种流行的方法，尤其是在数据量有限时。它充分利用训练集中的所有数据实例，通常比其他方法产生偏差更小的估计（Brownlee 2018）。

通过算法多次运行，直到达到损失函数的全局最小值。每次整个数据通过算法称为一个轮次。随着轮次数量的增加，神经网络中的参数更新次数增多，训练准确率和验证准确率都会提高。⁶ 因为不可能一次将整个数据集输入算法，所以数据集被分成若干部分，称为批次。完成一个轮次所需的批次数称为迭代次数。学习率是学习过程中参数更新的程度。较低的学习率需要更多的轮次，因为每次更新对参数的调整较小，反之亦然（Ding et al. 2020）。

> ⁷ 每个数据类别中属性的描述见附录15.1。

> ⁸ https://www.h2o.ai/h2o-old/h2o-flow/.

⁹ 有关交叉验证的更多信息，请阅读 https://towardsdatascience.com/5-reasons-why-you-should-use-cross-validation-in-your-data-science-project-8163311a1e79。

首先，20%的数据被保留作为测试集，将用于对最终调优模型的性能给出可靠的评估。采用分层抽样方法，以确保测试集中两个类别（违约类与正常类）的分布与整体数据集一致。对于剩余的80%数据（以下简称“剩余集”），采用五折交叉验证。在H2O中，五折交叉验证的工作方式如下。总共构建六个模型。前五个模型称为交叉验证模型。最后一个模型称为主模型。为了构建这五个交叉验证模型，剩余集通过分层抽样被划分为五个组，以确保每个组具有相同的类别分布。构建第一个交叉验证模型时，使用第2、3、4和5组作为训练数据，构建的模型用于对第1组进行预测；构建第二个交叉验证模型时，使用第1、3、4和5组作为训练数据，构建的模型用于对第2组进行预测，以此类推。这样就有了五组留出预测。接下来，使用整个剩余集训练以构建主模型，并将在后续报告训练指标和交叉验证指标。交叉验证指标的计算方式如下。五组留出预测被合并为针对完整训练数据集的单一预测。然后，将这个“留出预测”与真实标签进行对比评分，并计算总体的交叉验证指标。这种方法对留出预测进行全新评分，而不是取五个交叉验证模型指标的平均值（H2O.ai 2018）。

## 15.5.2 超参数调优

超参数需要在模型拟合前进行配置（Tartakovsky et al. 2017）。超参数的选择至关重要，因为它决定了网络的结构以及控制训练方式的变量（例如，学习率和权重）（Radhakrishnan 2017），而这反过来又将导致预测性能的优劣差异（Tartakovsky et al. 2017）。为了选择超参数的最佳值，两种常用的超参数优化技术经常被使用：网格搜索和随机搜索。

网格搜索的基本思想是，用户为每个超参数选择若干网格点（例如，对于隐藏层数量选择2、3和4），并使用这些超参数值的每种组合来训练模型。将选择表现最佳的组合。与网格搜索不同，随机搜索评估给定数量的随机组合。在每次迭代中，它为每个超参数使用一个随机值。假设用户控制有500次迭代，随机搜索则对每个超参数使用500个随机值。

相比之下，网格搜索尝试用户为每个超参数选择的仅几个值的所有组合。当我们探索的组合相对较少时，这种方法效果很好，但当超参数搜索空间很大时，通过控制迭代次数来控制超参数搜索的计算成本，随机搜索更为可取。

在本分析中，采用网格搜索来选择深度神经网络中的一些关键超参数和其他设置，例如隐藏层数量、神经元数量以及激活函数。采用最简单的深度神经网络形式——多层感知机——作为神经网络的基本结构。由于模型本身非常简单，未应用正则化。通过网格搜索，选择产生最低验证误差的超参数组合。这导致选择了三个隐藏层。换句话说，该深度神经网络由五个全连接层组成（一个输入层、三个隐藏层和一个输出层）。输入层包含322个神经元。第一个隐藏层包含175个神经元，第二个隐藏层包含350个神经元，第三个隐藏层包含150个神经元。最后，输出层有2个输出神经元，这是本研究的分类结果（信用卡持卡人是否违约）。隐藏层数量和神经元数量决定了神经网络结构的复杂度。构建一个具有与数据复杂度相匹配的适当结构的神经网络至关重要。虽然少量的层或神经元可能导致欠拟合，但极其复杂的深度神经网络则会导致过拟合（Radhakrishnan 2017）。

它使用均匀分布初始化方法，将网络权重初始化为从均匀分布生成的介于0和0.05之间的小随机数，然后在整个网络中前向传播权重。在每个神经元处，权重和输入数据被相乘、聚合，并通过激活函数传递。

该模型在三个隐藏层上使用ReLU激活函数，以解决由Bengio、Simard和Frasconi（1994）提出的梯度爆炸/消失问题（Jin et al. 2016; Baydin et al. 2016）。输出层应用Sigmoid激活函数，因为这是一个二元预测。表15.2描述了神经网络的结构。

| 层 | 神经元数量 | 类型 | 初始权重分布/激活函数 |
|-------|-------------------|------|------------------------------------------------|
| 1     | 322               | 输入 | 均匀分布 |
| 2     | 175               | 隐藏层1 | ReLU |
| 3     | 350               | 隐藏层2 | ReLU |
| 4     | 150               | 隐藏层3 | ReLU |
| 5     | 2                 | 输出 | Sigmoid |

过采样和欠采样是两种流行的重采样技术。过采样从代表性不足的类别（本例中为违约类）中添加实例副本，而欠采样则从代表性过多的类别（本例中为正常类）中删除实例。它再次应用网格搜索以尝试两种方法，并发现过采样对我们的数据更有效。表15.3总结了训练集、5折交叉验证集和测试集中的类别分布。<sup>13</sup>

深度神经网络模型中的训练周期数（epochs）为10。学习率定义了网络更新其参数的速度。它没有使用恒定学习率在每个训练周期更新参数（例如，网络权重），而是采用了自适应学习率，允许为每层指定不同的学习率（Brownlee 2016a; Lau 2017）。实现自适应学习率算法需要指定两个参数：Rho和Epsilon。Rho类似于动量，与先前权重更新的记忆有关。典型值在0.9到0.999之间。本研究使用的值为0.99。Epsilon类似于初始训练期间的学习率退火和后期阶段的动量，允许向前推进。它防止学习过程陷入局部最优。典型值在1e−10到1e−4之间。本研究中epsilon的值为1e−8。批量大小是单个批次中存在的训练观测值的总数。这里使用的批量大小为32。

为了比较深度神经网络与传统神经网络、逻辑回归、朴素贝叶斯和决策树的预测性能，使用相同的数据集以及相同的数据划分和预处理方法来构建预测模型。交叉验证的结果将在下一节报告。

## 15.5.3 处理数据不平衡的技术

整个数据集存在类别不平衡问题。绝大多数信用卡持卡人没有违约行为。共有6,537个实例被标记为“违约”类，而剩余的704,860个被标记为“正常”类。为了避免数据不平衡，过采样和欠采样是两种流行的重采样技术。过采样从代表性不足的类别（本例中为违约类）中添加实例副本，而欠采样则从代表性过多的类别（本例中为正常类）中删除实例。它再次应用网格搜索以尝试两种方法，并发现过采样对我们的数据更有效。表15.3总结了训练集、5折交叉验证集和测试集中的类别分布。<sup>13</sup>

| | 训练集（过平衡后） | 5折交叉验证集 | 测试集 |
|-------------------------------|--------------------------|-------------------------|-------|
| 违约观测值     | 563,744                  | 5,260                   | 1,277 |
| 正常观测值       | 563,766                  | 563,786                 | 141,074 |
| 总计                       | 1,127,530                 | 569,046                 | 142,351 |

## 15.6 结果

## 15.6.1 预测变量重要性

本分析评估了每个预测变量在解释目标变量方差方面的独立贡献。图15.3列出了前10个重要指标及其相对重要性得分，该得分是相对于最重要变量的相对重要性来衡量的。

最强大的预测变量是TRANS_ALL，即客户名下所有信用卡在六月份的总授权交易金额，这表明客户消费越多，其在九月发生严重违约问题的风险越高。第二个重要预测变量是LOCATION，表明生活在某些地区的客户

<sup>13</sup> 在划分数据框时，H2O不会给出精确的划分。它被设计为使用概率划分方法（而非精确划分）以在大数据上高效运行。例如，当指定0.75/0.25的划分时，H2O将产生一个期望值为0.75/0.25的测试/训练划分，而不是精确的0.75/0.25。在小型数据集上，生成划分的大小相对于大数据会更偏离期望值（在大数据上会非常接近精确值）。 http://h2o-release.s3.amazonaws.com/h2o/master/3552/docs-website/h2o-docs/datamunge/splitdatasets.html。

更有可能发生信用卡债务违约。与相对重要性为1（作为最重要的指标）的`TRANS_ALL`相比，`LOCATION`的相对重要性为0.9622。其次是现金提取限额（`CASH_LIM`）和给予客户在无需支付财务费用的情况下还清新余额的天数（`GRACE_PERIOD`）。这一结果表明，银行提供给客户的灵活性促进了逾期情况的发生。其他重要的数据字段包括`BALANCE_CSH`（现金提取的当前余额）、`PROFESSION`（客户的职业）、`BALANCE_ROT`（信用卡循环支付的当前余额）、`FREQUENCY`（截至2013年9月客户被计费的次数）以及`TRANS_OVERLMT`（客户所有信用卡账户上授权交易超出限额的平均金额）。最后一个预测变量是客户在2013年6月所有信用卡的付款超过到期日的平均天数。

使用这些指标来比较DNN与其他模型的预测结果。

如表15.4所示，DNN的总体准确率为99.54%，略低于传统神经网络和决策树，但高于其他两种方法。由于验证数据中存在严重的类别不平衡，仅凭分类准确率无法为模型选择提供有用信息，因为一个模型可能对所有预测都预测多数类的值，从而获得很高的分类准确率。因此，我考虑了一组额外的指标。

特异性（也称为真阴性率（TNR））衡量被正确识别为阴性的比例。在这种情况下，它是指被正确识别为非逾期的合法持卡人的百分比。DNN的TNR为0.9990，是所有算法中第二高的分数。这一结果表明，DNN分类器在正确识别合法客户方面表现优异。决策树的特异性略高，为0.9999。传统神经网络和逻辑回归的特异性得分也很高。然而，朴素贝叶斯的TNR较低，为0.5913。这意味着许多合法的观察结果被朴素贝叶斯模型错误地识别为逾期。假阴性率（FNR）是第二类错误率。它是被错误识别为阴性的阳性比例。DNN的FNR为0.3958，表明39.58%的逾期客户未被分类器检测到。这是第二低的分数。最低的是由朴素贝叶斯生成的0.1226。到目前为止，似乎朴素贝叶斯模型由于TNR和FNR水平较低，倾向于将所有观察结果都视为违约。

## 15.6.2 交叉验证集的预测结果

应用一系列指标来评估所构建的DNN在交叉验证中的预测性能。当前分析还使用具有单个隐藏层和相当数量神经元的传统神经网络算法来构建类似的预测模型。逻辑回归、朴素贝叶斯和决策树技术也被用于执行相同的任务。接下来，它

**表15.4** 预测性能<sup>14</sup>

| 指标 | DNN | 传统神经网络 | 决策树 (J48) | 朴素贝叶斯 | 逻辑回归 |
|---|---|---|---|---|---|
| 总体准确率 | 0.9954 | 0.9955 | 0.9956 | 0.5940 | 0.9938 |
| 召回率 | 0.6042 | 0.5975 | 0.5268 | 0.8774 | 0.4773 |
| 精确率 | 0.8502 | 0.8739 | 0.9922 | 0.0196 | 0.7633 |
| 特异性 | 0.9990 | 0.9980 | 0.9999 | 0.5913 | 0.9986 |
| $F_1$ | 0.7064 | 0.6585 | 0.6882 | 0.0383 | 0.5874 |
| $F_2$ | 0.6413 | 0.6204 | 0.5813 | 0.0898 | 0.5166 |
| $F_{0.5}$ | 0.7862 | 0.7016 | 0.8432 | 0.0243 | 0.6816 |
| FNR | 0.3958 | 0.4027 | 0.4732 | 0.1226 | 0.5227 |
| FPR | 0.0010 | 0.0020 | 0.0001 | 0.4087 | 0.0014 |
| AUC | 0.9547 | 0.9485 | 0.881 | 0.7394 | 0.8889 |
| 模型构建时间 | 8小时3分13秒 | 13分56秒 | 0.88秒 | 9秒 | 34秒 |

TNR和FNR。假阳性率（FPR）称为第一类错误率。它是被错误分类为阳性的阴性比例。表格显示，决策树的第一类错误率为0.01%，高于DNN的0.1%。这一结果表明，正常客户不太可能被决策树和DNN识别为问题客户。

精确率和召回率是衡量分类器逾期检测能力的两个重要指标，其中精确率<sup>15</sup>衡量所有被感知的逾期中实际逾期的百分比。DNN的精确率得分为0.8502，低于决策树和传统神经网络（分别为0.9922和0.8739），但高于其他两种算法。具体来说，朴素贝叶斯模型得分极低，为0.0196。这个数字表明，几乎所有被感知的逾期实际上都是合法的观察结果。另一方面，召回率<sup>16</sup>表明，对于所有实际逾期，有多少被分类器成功识别。它也称为灵敏度或真阳性率（TPR），可以被视为衡量分类器完整性的指标。DNN的召回率为0.6042，是除朴素贝叶斯外所有模型中最高的分数。这个数字也意味着39.58%的逾期观察未被我们的模型识别，这与FNR的结果一致。

虽然决策树和传统神经网络模型在精确率方面优于DNN，

同时考虑精确率和召回率。现有的数据挖掘研究经常使用三个F分数，$F_1$、$F_2$和$F_{0.5}$来完成这项工作（Powers 2011）。$F_1$分数<sup>17</sup>是精确率和召回率的调和平均值，对精确率和召回率同等看待。而$F_2^{18}$通过给召回率更高的权重来赋予召回率比精确率更高的重要性，$F_{0.5}^{19}$则赋予召回率比精确率更低的权重。DNN的$F_1$、$F_2$和$F_{0.5}$分数分别为0.7064、0.6413和0.7862。结果表明，除了$F_{0.5}$外，DNN表现出比其他模型更高的整体性能。

分类器的整体能力也可以通过受试者工作特征（ROC）曲线下面积（AUC）来衡量。ROC曲线（见图15.4）在判别阈值在0和1之间变化时，绘制召回率与假阳性率的关系。同样，与其他模型相比，DNN提供了最高的AUC值0.9547，显示了其区分两类的强能力。最后，模型构建时间表明，由于计算的复杂性，开发DNN是一个耗时的过程（超过8小时）。

### 15.6.3 测试集上的预测

交叉验证的结果显示了具有最优超参数的模型的性能。模型的实际预测能力通过测试集上的样本外测试来衡量。表15.5是测试集的混淆矩阵。DNN将85名合法信用卡持卡人分类为逾期。此外，1277名逾期客户中有773名被成功检测到。

表15.6中的样本外测试结果和图15.5中的ROC曲线都表明，DNN模型在检测逾期方面总体表现有效，这反映在最高的AUC值0.9246上。召回率为0.6053，是第二高的值。朴素贝叶斯模型的召回率最高，为0.8677。DNN的精确率也是第二高，为0.9009。同时考虑精确率和召回率，DNN以最高的$F_1$分数0.7241优于其他模型。这一结果与所有模型在交叉验证集上的结果一致。具体来说，测试集的$F_1$分数高于交叉验证集。其余指标支持，与其他模型相比，DNN在识别信用卡逾期方面表现更有效。

**图15.4** ROC曲线——交叉验证指标

**表15.5** DNN的混淆矩阵（测试集）

| 实际/预测 | 合法观察 | 逾期观察 | 总计 |
|---|---|---|---|
| 合法观察 | 140,989 | 85 | 141,074 |
| 逾期观察 | 504 | 773 | 1277 |
| 总计 | 141,493 | 858 | 142,351 |

**表15.6** 样本外测试结果

| 指标 | DNN | 传统神经网络 | 朴素贝叶斯 | 逻辑回归 | 决策树 (J48) |
|---|---|---|---|---|---|
| 总体准确率 | 0.9959 | 0.9941 | 0.6428 | 0.9949 | 0.9944 |
| 召回率 | 0.6053 | 0.5521 | 0.8677 | 0.5770 | 0.4527 |
| 精确率 | 0.9009 | 0.7291 | 0.0217 | 0.8047 | 0.9080 |
| 特异性 | 0.9994 | 0.9981 | 0.6407 | 0.9987 | 0.9996 |
| $F_1$ | 0.7241 | 0.6283 | 0.0424 | 0.6721 | 0.6042 |
| $F_2$ | 0.6478 | 0.5802 | 0.0987 | 0.6116 | 0.5032 |
| $F_{0.5}$ | 0.8208 | 0.6851 | 0.0270 | 0.7459 | 0.7559 |
| 假阴性率 | 0.3947 | 0.4479 | 0.1323 | 0.4230 | 0.5473 |
| 假阳性率 | 0.0006 | 0.0019 | 0.3593 | 0.0013 | 0.0004 |
| AUC | 0.9246 | 0.9202 | 0.7581 | 0.8850 | 0.8630 |

## 15.7 结论

本章介绍了深度学习及其在信用卡逾期预测中的应用。它描述了DNN训练和验证、超参数调整以及如何处理数据过拟合和不平衡问题等过程。使用巴西一家大型银行的真实数据，构建了一个DNN来预测严重的信用卡逾期，基于

<sup>14</sup> 我们选择给出最高F1分数的阈值，报告的指标值基于所选阈值。
<sup>15</sup> 精确率 = 真阳性/(真阳性 + 假阳性)。
<sup>16</sup> 召回率 = 真阳性/(真阳性 + 假阴性)。
<sup>17</sup> $F_1 = 2 \times (\text{精确率} \times \text{召回率})/(\text{精确率} + \text{召回率})$。
<sup>18</sup> $F_2 = 5 \times (\text{精确率} \times \text{召回率})/(4 \times \text{精确率} + \text{召回率})$。
<sup>19</sup> $F_{0.5} = \frac{5}{4} \times (\text{精确率} \times \text{召回率})/(\frac{1}{4}\times\text{精确率} + \text{召回率})$。

![](img/2631152e20bb00adcf47c6dc0a608814_313_0.png)

| 目标变量 | 描述<sup>20</sup> |
|---|---|
| LOCATION | 持卡人居住地区的代码 |
| PROFESSION | 持卡人职业的代码 |
| ACCOUNT_AGE | 客户所持信用卡账户的最长账龄（以月计） |
| CREDIT_SCORE | 持卡人的信用评分 |
| SHOPPING_CRD | 购物卡中的产品数量 |
| VIP | 持卡人的VIP代码 |
| CALL | 若客户曾申请提高信用额度则等于1；否则为0 |
| PRODUCT | 购买产品的数量 |
| CARDS | 客户持有的信用卡数量（由同一银行发行） |

客户的基本人口统计信息和历史交易记录。与传统神经网络、逻辑回归、朴素贝叶斯和决策树模型相比，深度学习在预测准确性上表现更优，这已通过样本外测试的结果得到证实。

## 附录 15.1：变量定义

| 目标变量 | 描述<sup>20</sup> |
|---|---|
| INDICATOR | 指示客户的任何一张信用卡是否因违约而在2013年9月被永久冻结 |
| 输入变量 | 描述 |
| 1. 个人特征 | |
| SEX | 信用卡持卡人的性别 |
| Individual | 持卡人是个人还是企业的代码 |
| AGE | 信用卡持卡人的年龄 |
| INCOME_CL | 持卡人申报的年收入 |
| INCOME_CF | 银行确认的持卡人年收入 |
| ADD_ASSET | 持卡人拥有的额外资产数量 |
| 2. 累计交易活动信息（截至2013年9月） | |
| FREQUENCY | 客户收到账单的频率 |
| PAYMENT_ACC | 客户还款的频率 |
| WITHDRAWAL | 累计现金提取额（国内） |
| BEHAVIOR | 银行确定的客户行为代码 |
| BEHAVIOR_SIMPLE | 银行提供的简化行为评分 |
| CREDIT_LMT_PRVS | 上一期的最高信用额度 |
| 3. 2013年6月的交易 | |
| CREDIT_LMT_CRT | 最高信用额度 |
| LATEDAYS | 客户信用卡还款逾期的平均天数 |
| UNPAID_DAYS | 此前交易未付款的平均天数 |
| BALANCE_ROT | 信用卡循环支付的当前余额 |
| BALANCE_CSH | 现金提取的当前余额 |
| GRACE_PERIOD | 银行给予信用卡持卡人的剩余免息天数，用于结清新余额而不产生利息费用。时间窗口从2013年6月底至下一个还款到期日。 |
| INSTALL_LIM_ACT | 可用分期付款额度。它等于分期付款额度加上已付分期款<sup>21</sup> |
| CASH_LIM | 现金提取额度 |
| INSTALL_LIM | 分期付款额度 |
| ROT_LIM | 信用卡支付的循环额度 |
| DAILY_TRANS | 每日授权交易的最大笔数 |
| TRANS_ALL | 客户所有信用卡账户上所有授权交易（包括所有信用卡循环支付、分期付款和现金提取）的总金额 |
| TRANS_OVERLMT | 客户所有信用卡账户上超出额度的授权交易平均金额 |
| BALANCE_ALL | 客户所有信用卡账户上所有授权未付交易（包括所有循环信用卡支付、分期付款和现金提取）的平均余额 |
| BALANCE_PROCESSING | 所有处于授权处理过程中的信用卡交易的平均余额 |
| ROT_PAID | 已支付的信用卡循环支付总金额 |
| CASH_OVERLMT_PCT | 客户所有信用卡账户上现金提取超出额度的平均百分比 |
| PAYMENT_PROCESSING | 处理中的平均还款额 |
| INSTALLMENT_PAID | 已支付的分期付款总金额 |
| INSTALLMENT | 分期付款总期数，包括已付和未付期数 |
| ROT_OVERLMT | 信用卡循环支付超出循环额度的平均金额 |
| INSTALLMENT_OVERLMT_PCT | 分期付款超出额度的平均百分比 |

<sup>20</sup> 金额单位为巴西雷亚尔。

## 参考文献

Abdulkader, A., Lakshmiratan, A., & Zhang, J. (2016). Introducing DeepText: Facebook's text understanding engine. https://backchannel.com/an-exclusive-look-at-how-ai-and-machine-learning-work-at-apple-8dbfb131932b

Albanesi, S., & Vamossey, D. F. (2019). Predicting consumer default: A deep learning approach (No. w26165). National Bureau of Economic Research

Baydin, A.G., Pearlmutter, B.A. & Siskind, J.M. (2016). Tricks from Deep Learning. arXiv preprint arXiv:1611.03777

Bengio, Y., Simard, P. & Frasconi, P. (1994). Learning long-term dependencies with gradient descent is difficult. IEEE transactions on neural networks, 5,157-166.

Bengio, Y. (2012a). Deep learning of representations for unsupervised and transfer learning. In Proceedings of ICML Workshop on Unsupervised and Transfer Learning, June, 17–36

Bengio, Y. (2012b). Practical recommendations for gradient-based training of deep architectures. arXiv:1206.5533v2

Brownlee, J. (2016a). Using Learning Rate Schedules for Deep Learning Models in Python with Keras. Machine Learning Mastery. https://machinelearningmastery.com/using-learning-rate-schedules-deep-learning-models-python-keras/

Brownlee, J. (2016b). Gradient Descent for Machine Learning. Machine Learning Mastery. https://machinelearningmastery.com/gradient-descent-for-machine-learning/

Brownlee, J. (2018). A gentle introduction to K-fold cross-validation. https://machinelearningmastery.com/k-fold-cross-validation/

Candel, A., Parmar, V., LeDell, E., & Arora, A. (2020). Deep Learning with H2O. Working paper. http://h2o-release.s3.amazonaws.com/h2o/master/5288/docs-website/h2o-docs/booklets/DeepLearningBooklet.pdf

Ding, K., Lev, B., Peng, X., Sun, T., & Vasarhelyi, M. A. (2020). Machine learning improves accounting estimates: evidence from insurance payments. Review of Accounting Studies, 1–37

Géron, A. (2019). Hands-on machine learning with Scikit-Learn, Keras, and TensorFlow: Concepts, tools, and techniques to build intelligent systems. O'Reilly Media

Giacomelli, P., (2013). Apache mahout cookbook. Packt Publishing Ltd

Goodfellow, I., Bengio, Y., & Courville, A. (2016). Deep Learning. MIT Press. http://www.deeplearningbook.org

Guller, M. (2015). Big Data Analytics with Spark: A Practitioner’s Guide to Using Spark for Large Scale Data Analysis. Apress, 155

Gupta, D. (2017). Fundamentals of Deep Learning - Activation Functions and When to Use Them? Analytics Vidhya. https://www.analyticsvidhya.com/blog/2017/10/fundamentals-deep-learning-activation-functions-when-to-use-them/

Hinton, G. E., Osindero, S., & Teh, Y. W. (2006). A fast learning algorithm for deep belief nets. Neural computation, 18(7), 1527–1554.

H2O.ai. (2018). Cross-Validation. H2O Documents. http://docs.h2o.ai/h2o/latest-stable/h2o-docs/cross-validation.html

Hamet, P., & Tremblay, J. (2017). Artificial intelligence in medicine. Metabolism, 1–5

Hamori, S., Kawai, M., Kume, T., Murakami, Y., & Watanabe, C. (2018). Ensemble learning or deep learning? Application to default risk analysis. Journal of Risk and Financial Management, 11(1), 12.

Heaton, J.B., Polson, N.G. & Witte, J.H. (2016). Deep learning in finance. arXiv preprint arXiv:1602.06561

Issa, E. (2019). Nerdwallet's 2019 American Household Credit Card Debt Study. https://www.nerdwallet.com/blog/average-credit-card-debt-household/

Jain, S. (2018). An Overview of Regularization Techniques in Deep Learning (with Python code). https://www.analyticsvidhya.com/blog/2018/04/fundamentals-deep-learning-regularization-techniques/

Jin, X., Xu, C., Feng, J., Wei, Y., Xiong, J. & Yan, S. (2016). Deep Learning with S-Shaped Rectified Linear Activation Units. In AAAI, 2, 1737-1743.

Kloo, I. (2015). Textmining: Clustering, Topic Modeling, and Classification. http://data-analytics.net/cep/Schedule_files/Textmining%20Clustering,%20Topic%20Modeling,%20and%20Classification.htm

Koh, H. C., & Chan, K. L. G. (2002). Data mining and customer relationship marketing in the banking industry. Singapore Management Review, 24, 1–27.

Kumar, N. (2019). Deep Learning Best Practices: Regularization Techniques for Better Neural Network Performance. https://heartbeat.fritz.ai/deep-learning-best-practices-regularization-techniques-for-better-performance-of-neural-network-94f978a4e51b

Lau, S. (2017). Learning Rate Schedules and Adaptive Learning Rate Methods for Deep Learning. Towards Data Science. https://towardsdatascience.com/learning-rate-schedules-and-adaptive-learning-rate-methods-for-deep-learning-2c8f433990d1

Levy, S. (Aug 24, 2016). An exclusive inside look at how artificial intelligence and machine learning work at Apple. Backchannel. https://backchannel.com/an-exclusive-look-at-how-ai-and-machine-learning-work-at-apple-8dbfb131932b

Malik, F. (2019). Neural networks bias and weights. https://medium.com/fintechexplained/neural-networks-bias-and-weights-10b53e6285da

Marcus, G. (2018). Deep learning: a critical appraisal. https://arxiv.org/abs/1801.00631

Marqués, A.I., García, V. & Sánchez, J.S. (2012). Exploring the behavior of base classifiers in credit scoring ensembles. Expert Systems with Applications, 39, 10244-10250.

Mohamed, Z. (2019). Using the artificial neural networks for prediction and validating solar radiation. Journal of the Egyptian Mathematical Society, 27(47). https://doi.org/10.1186/s42787-019-0043-8

Nisbet, R., Elder, J. & Miner, G. (2009). Handbook of statistical analysis and data mining applications. Academic Press.

Ohlsson, C. (2017). Exploring the potential of machine learning: How machine learning can support financial risk management. Master’s Thesis. Uppsala University

Powers, D.M. (2011). Evaluation: from precision, recall and F-measure to ROC, informedness, markedness and correlation

Radhakrishnan, P. (2017). What are Hyperparameters and How to tune the Hyperparameters in a Deep Neural Network? Towards Data Science. https://towardsdatascience.com/what-are-hyperparameters-and-how-to-tune-the-hyperparameters-in-a-deep-neural-network-d0604917584a

Rumelhart, D. E., Hinton, G. E., & Williams, R. J. (1986). Learning representations by back-propagating errors. nature, 323(6088), 533-536

Silver, D., et al. (2016). Mastering the game of Go with deep neural networks and tree search. Nature, 529, 484-489

Sun, T. & Vasarhelyi, M.A. (2017). Deep learning and the future of auditing: how an evolving technology could transform analysis and improve judgment. The CPA Journal, 6, 24-29

Sun, T., & Vasarhelyi, M. A. (2018). Predicting credit card delinquencies: An application of deep neural networks. Intelligent Systems in Accounting, Finance and Management, 25(4), 174-189

Shaikh, F. (2017). Deep learning vs. machine learning-the essential differences you need to know. Analytics Vidhya. https://www.analyticsvidhya.com/blog/2017/04/comparison-between-deep-learning-machine-learning/

Sharma, S. (2017). Epoch vs Batch Size vs Iterations. Towards Data Science. https://towardsdatascience.com/epoch-vs-iterations-vs-batch-size-4dfb9c7ce9c9

Szegedy, C. (2014). Building a deeper understanding of images. Google Research Blog (September 5, 2014). https://research.googleblog.com/2014/09/building-deeper-understanding-of-images.html

Tartakovsky, S., Clark, S., & McCourt, M (2017) Deep Learning Hyperparameter Optimization with Competing Objectives. NVIDIA Developer Blog. https://devblogs.nvidia.com/parallelforall/sigopt-deep-learning-hyperparameter-optimization/

Teng, H. W., & Lee, M. (2019). Estimation procedures of using five alternative machine learning methods for predicting credit card default. Review of Pacific Basin Financial Markets and Policies, 22 (03), 1950021

Thomas, L. C. (2000). A survey of credit and behavioral scoring: Forecasting financial risk of lending to consumers. International Journal of Forecasting, 16, 149–172

Zhang, B. Y., Li, S. W., & Yin, C. T. (2017). A Classification Approach of Neural Networks for Credit Card Default Detection. DEStech Transactions on Computer Science and Engineering, (AMEIT 2017). DOI https://doi.org/10.12783/dtcse/ameit2017/12303

## 使用Python进行二项式/三项式树期权定价

## 16

### 16.1 引言

二项式树期权定价模型是用于期权定价的最著名模型之一。当期权期限被划分为多个二项式周期时，二项式树定价过程会产生更精确的结果。学习二项式树期权定价模型的一个问题是，当二项式树的周期数很大时，其计算量非常大。一个十期的二项式树需要为看涨期权和看跌期权分别进行2047次计算。因此，大多数书籍中展示的二项式树都不超过三期。

为了解决二项式期权定价模型计算量大的问题，我们将使用Python编程。本章将尽力以较少的数学方式来介绍二项式树期权模型。在第16.2节中，将给出使用二项式树模型为欧式看涨期权和看跌期权定价的方法，并包含一些基本的金融概念。在第16.3节中，将给出使用二项式树模型为美式期权定价的方法。此外，在第16.4节中，除了二项式树期权模型，还将介绍三项式树期权定价模型。第16.5节为结论。

### 16.2 使用二项式树模型进行欧式期权定价

欧式期权是一种将行权限制在到期日的合约。换句话说，如果标的证券（如股票）的价格发生了变动，投资者不能提前行权并交割或卖出股票。相反，看涨或看跌操作只能在期权到期日进行。在竞争性市场中，为了避免套利机会，具有相同收益结构的资产必须具有相同的价格。期权的估值一直是一项具有挑战性的任务，定价差异会导致套利机会。布莱克-斯科尔斯模型仍然是用于期权定价最受欢迎的模型之一，但存在局限性。二项式树期权定价模型是另一种用于期权定价的流行方法。

接下来，我们将使用二项式树期权定价模型来考虑一个周期的欧式期权价值。股票价格可能上涨也可能下跌。让我们看一个例子，我们确切知道一只价格为100美元的股票在下一个周期内要么上涨10%，要么下跌10%，并且一个周期后的行权价为100美元。下图展示了股票价格、看涨期权价格和看跌期权价格的决策树。

我们首先考虑看涨期权的定价问题。使用单期二项式树，我们可以说明股票上涨时的价格和下跌时的价格。由于我们知道股票可能的期末价值，我们可以推导出看涨期权可能的期末价值。如果股票价格上涨到110美元，那么看涨期权的价格将是10美元（110美元 – 100美元）。如果股票价格下跌到90美元，看涨期权的价值将为0美元，因为它将低于100美元的行权价。我们刚刚讨论了第1期看涨期权的可能期末价值。但是，我们真正感兴趣的是，在知道看涨期权的两个可能结果价值的情况下，其当前的价值。

为了帮助确定单期看涨期权的价值，了解通过购买股票和债券的组合来复制看涨期权价值的两种可能状态是有用的。以下是复制价格上涨到110美元情况的公式。我们将假设债券的利率为7%。

$$110S + 1.07B = 10$$
$$90S + 1.07B = 0$$

我们可以使用简单的代数方法来求解S和B。我们需要做的第一件事是重新排列第二个方程如下：

$$1.07B = -90S$$

利用上述方程，我们可以将第一个方程重写为

$$110S + (-90S) = 10$$
$$20S = 10$$
$$S = .5$$

我们可以通过将S的值.5代入第一个方程来求解B。

$$110(.5) + 1.07B = 10$$
$$55 + 1.07B = 10$$
$$1.07B = -45$$
$$B = -42.05607$$

因此，从上述简单的代数运算中，我们应该在第0期购买0.5股IBM股票，并以7%的利率借入42.05607美元，以复制看涨期权的收益。这意味着看涨期权的价值应为0.5 × 100 – 42.05607 = 7.94393美元。如果不是这样，就会存在套利利润。例如，如果看涨期权以8美元的价格出售，将产生0.056607美元的利润。这将导致看涨期权的卖出增加。看涨期权供应的增加将压低其价格。如果看涨期权以7美元的价格出售，将节省0.94393美元。这种节省将导致对看涨期权的需求增加。均衡点将是7.94393美元。

使用上述概念和程序，Benninga (2000) 推导出了一个单期看涨期权模型：

$$C = q_u \times \text{Max}[S(1 + u) – X, 0] + q_d \times \text{Max}[S(1 + d) – X, 0]$$  (16.1)

其中

$$q_u = \frac{i – d}{(1 + i)(u – d)}$$
$$q_d = \frac{u – i}{(1 + i)(u – d)}$$

$$u = \text{上涨因子}$$
$$d = \text{下跌因子}$$
$$i = \text{利率}$$

令 i = r, p = (r – d)/(u – d), 1 – p = (u – r)/(u – d), R = 1/(1 + r)。则

$$C_u = \text{Max}[S(1 + u) – X, 0]$$
$$C_d = \text{Max}[S(1 + d) – X, 0]$$

其中 C_u = 上涨后的看涨期权价格，C_d = 下跌后的看涨期权价格。那么，看涨期权的价值为

$$C = \frac{pC_u + (1 – p)C_d}{R}$$  (16.2)

下面计算上述单期看涨期权的价值，其中行权价 X 为100美元，无风险利率为7%。我们将假设任何给定周期的股票价格要么上涨10%，要么下跌10%。

```
X = $100
S = $100
u = 1.10
d = .9
R = 1 + r = 1 + .07
p = (1.07 – .90)/(1.10 – .90)
C = [.85(10) + .15(0)]/1.07 = $7.94
```

因此，从上述计算中，看涨期权的价值为7.94美元。根据上述计算，看涨期权定价二项式树应如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_318_0.png)

对于看跌期权，当股票价格下跌到90美元时，我们有

```
110S + 1.07B = 0
90S + 1.07B = 10
```

S 和 B 将被求解为

```
S = –.5
B = 51.04
```

这告诉我们，我们应该在第0期以7%的利率贷出51.04美元，并卖出0.5股股票，以复制第1期的看跌期权收益。并且，看跌期权的价值应为100*(–.5) + 51.40 = –50 + 51.40 = 1.40美元。使用我们在讨论看涨期权时使用的相同套利论证，1.40美元必须是看跌期权的均衡价格。与看涨期权一样，Benninga (2000) 推导出了一个单期看跌期权模型：

```
q_d = \frac{u - i}{(1 + i)(u - d)}
u = 上涨因子
d = 下跌因子
i = 利率
```

令 i = r, p = (r – d)/(u – d), 1 – p = (u – r)/(u – d), R = 1/(1 + r)。那么上涨和下跌后的看跌期权价格分别为

```
P_u = Max[X – S(1 + u), 0]
P_d = Max[X – S(1 + d), 0]
```

那么我们有

```
P = [pP_u + (1 – p)P_d]/R \quad (16.4)
```

例如，假设行权价 X 为100美元，无风险利率为7%。那么

```
P = [.85(0) + .15(10)]/1.07 = $1.40
```

### 16.2.1 欧式期权定价——两期

我们现在来看两期期权的定价。下图展示了基于上一节所述参数的股票价格二项式树。

![](img/2631152e20bb00adcf47c6dc0a608814_318_1.png)

我们可以假设股票价格要么上涨10%，要么下跌10%。根据我们的假设，股票可能的最高价值是121美元。根据我们的假设，股票可能的最低价值是81美元。在第二期，当股票价格为121美元时，看涨期权的价值是股票价格减去行权价，即121 – 100，或21美元。在第二期，当股票价格为121美元时，看跌期权的价值是行权价减去股票价格，即100 – 121，或–21美元。负值对投资者没有价值，因此看跌期权的价值将为0美元。在第二期，当股票价格为81美元时，看涨期权的价值是股票价格减去执行价格，即 $81 - $100，或 -$19。负值对投资者没有价值，因此看涨期权的价值为 $0。在第二期，当股票价格为 $81 时，看跌期权的价值是执行价格减去股票价格，即 $100 - $81，或 $19。我们可以用同样的方法推导出第二期股票其他可能价格下的看涨和看跌期权价值。下表显示了第二期可能的看涨和看跌期权价值。

正如单期看涨期权的定价，当股票价格从第0期上涨时，看涨期权的价格将是 $16.68。由此产生的二叉树如下所示。

## 看涨期权

第0期 第1期 第2期

![](img/2631152e20bb00adcf47c6dc0a608814_319_0.png)

## 看涨期权

第0期 第1期 第2期

![](img/2631152e20bb00adcf47c6dc0a608814_319_1.png)

## 看跌期权

第0期 第1期 第2期

![](img/2631152e20bb00adcf47c6dc0a608814_319_2.png)

同样地，我们可以为股票价格下跌时的看涨期权定价。当股票价格从第0期下跌时，看涨期权的价格为 $0。由此产生的决策树如下所示。

我们不能像计算第2期那样计算第1期的看涨和看跌期权价值，因为第1期不是股票的最终价值。在第1期，有两个可能的看涨期权价值。一个价值是当股票价格上涨时，另一个价值是当股票价格下跌时。上面显示的看涨期权决策树展示了第1期看涨期权的两个可能价值。如果我们只关注股票价格从第1期上涨时的看涨期权价值，我们会注意到它类似于单期看涨期权的决策树。如下所示。

## 看涨期权

第0期 第1期 第2期

![](img/2631152e20bb00adcf47c6dc0a608814_319_3.png)

同样地，我们可以为第0期的看涨期权定价。由此产生的二叉树如下所示。

## 看涨期权

第0期 第1期 第2期

![](img/2631152e20bb00adcf47c6dc0a608814_319_4.png)

## 看涨期权

第0期 第1期 第2期

![](img/2631152e20bb00adcf47c6dc0a608814_319_5.png)

我们可以用与计算看涨期权价值相同的方法来计算看跌期权的价值。看跌期权的二叉树如下所示。

![](img/2631152e20bb00adcf47c6dc0a608814_320_0.png)

### 16.2.2 欧式期权定价——N期

Benninga (2000, p 260) 通过一个具有 $n$ 期的二叉树期权定价模型，分别推导出了看涨期权和看跌期权的价格：

$$C = \sum_{i=0}^{n} \binom{n}{i} q_u^i q_d^{n-i} \max[S(1+u)^i (1+d)^{n-i} - X, 0]$$ (16.5)

$$P = \sum_{i=0}^{n} \binom{n}{i} q_u^i q_d^{n-i} \max[X - S(1+u)^i (1+d)^{n-i}, 0]$$ (16.6)

第5章已经展示了如何使用Excel VBA来估计二叉树期权定价模型。附录16.1展示了如何使用Python程序来估计二叉树期权定价模型。通过使用附录16.1中的Python程序，图16.1、16.2和16.3展示了使用初始股票价格 $S_0 = 100$、执行价格 $X = 100$、$n = 4$ 期、利率 $r = 0.07$、上涨因子 $u = 1.175$ 和下跌因子 $d = 0.85$ 的二叉树期权定价模拟结果。图16.1展示了模拟的股票价格，图16.2和16.3分别展示了相应的欧式看涨和看跌期权价格。例如，

![](img/2631152e20bb00adcf47c6dc0a608814_320_1.png)

## 欧式看涨期权

![](img/2631152e20bb00adcf47c6dc0a608814_321_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_321_1.png)

### 图 16.2 通过二叉树计算的欧式看涨期权价格

可以看到，例如，当第4期的股票价格为 $S = 190.61$ 时，欧式看涨和看跌期权价格分别为 90.61 和 0。当第4期的股票价格为 $S = 52.2$ 时，欧式看涨和看跌期权价格分别为 0 和 47.8。

二叉树期权定价模型相对于布莱克-斯科尔斯模型，为期权卖方提供了两个优势。首先是其简单性，这在商业应用中可以减少错误。其次是其迭代操作，可以及时调整价格，从而减少买方执行套利策略的机会。例如，由于它为一段时间内的每个节点提供了一系列衍生品估值，因此对于评估美式期权等衍生品非常有用——美式期权可以在购买日和到期日之间的任何时间执行。它也比布莱克-斯科尔斯模型等其他定价模型简单得多。

## 16.3 使用二叉树模型进行美式期权定价

美式期权是持有人可以在开始日期和到期日之间的任何时间行权的期权。因此，美式期权的持有人面临着何时行权的困境。二叉树估值可以调整以包括在中间日期行权的可能性，而不仅仅是到期日。这一特性需要纳入美式期权的定价中。

美式期权定价的第一步与欧式期权相同。对于美式期权，第二步涉及期权的执行价格与股票价格之间的差异。下面给出一个简化的例子。假设有一只股票，其价格为每股 $S = \$100$。一个月后，这只股票的价格将上涨 $\$10$ 或下跌 $\$10$，形成以下情况：

- $S = \$100$
- 一个月后的股票价格（上涨状态）= $\$110$
- 一个月后的股票价格（下跌状态）= $\$90$

假设存在一个基于该股票的看涨期权，一个月后到期，执行价格为 $\$100$。在上涨状态下，该看涨期权价值 $\$10$，在下跌状态下，其价值为 $\$0$。假设一位投资者购买半股股票并卖出一份看涨期权。今天的总投资是半股股票的价格减去期权的价格，月底可能的收益为：

```
今日成本 = $50 – 期权价格
投资组合价值（上涨状态）= $55 – max($110 – $100, 0) = $45
投资组合价值（下跌状态）= $45 – max($90 – $100, 0) = $45
```

无论股票价格如何变动，投资组合的收益都是相等的。鉴于这一结果，假设没有套利机会，投资者在一个月内应获得无风险利率。因此，今天的成本必须等于按无风险利率折现一个月的收益。因此，需要求解的方程是：

期权价格 = $50 - $45 × e^{-rT}，其中 e 是数学常数 2.7183

假设无风险利率为每年 3%，T 等于 0.0833（1 除以 12），那么今天的看涨期权价格为 $5.11。

![](img/2631152e20bb00adcf47c6dc0a608814_323_0.png)

### 图 16.3 通过二叉树计算的欧式看跌期权价格

## 16.4 替代树模型

在本节中，我们将介绍三种二叉树方法和一种三叉树方法来为期权定价。三种二叉树方法包括 Cox 等人 (1979)、Jarrow 和 Rudd (1983) 以及 Leisen 和 Reimer (1996)。这些方法将生成不同类型的标的资产树，以代表资产运动的不同趋势。Kamrad 和 Ritchken (1991) 将二叉树方法扩展到多项式近似模型。三叉树方法是多项式模型之一。

### 16.4.1 Cox, Ross 和 Rubinstein 模型

Cox 等人 (1979)（以下简称 CRR）提出了一种替代的参数选择，同样创建了风险中性估值环境。价格乘数 u 和 d 仅取决于波动率 σ 和 δt，而与漂移无关：

u = e^{σ√δt}

d = 1/u

为了弥补 u 和 d 中缺少漂移分量，CRR 树中上涨的概率通常大于 0.5，以确保价格的期望值在每一步都按 exp[(r - q)δt] 的因子增加。p 的公式为：

p = (e^{(r - q)δt} - d) / (u - d)

令 f_{i,j} 表示节点 (i, j) 处的期权价值，其中 i 表示第 j 期（j = 0,1,2,..., n）的第 i 个节点。注意在

## 16.4.2 三叉树

二叉树模型，$i = 0, \dots, j$。因此，节点 $(i, j)$ 处的标的资产价格为 $Su^jd^{i-j}$。在到期日，我们有

$f_{i,N} = \max [Su^jd^{n-i} - X, 0] \quad i = 0, 1, \dots, n$

沿时间倒推（减小 $j$），我们得到

$f_{i,j} = e^{-r\delta t}[p f_{i+1,j+1} + (1-p)f_{i,j+1}]$

Lee 等人 (2000, p 237) 分别推导出了 $N$ 期二叉树期权定价模型下的看涨期权和看跌期权定价公式：

$C = \frac{1}{R^n} \sum_{k=0}^{n} \frac{n!}{k!(n-k)!} p^k (1-p)^{n-k} \max[0, (1+u)^k(1+d)^{n-k}S - X]$

(16.7)

$P = \frac{1}{R^n} \sum_{k=0}^{n} \frac{n!}{k!(n-k)!} p^k (1-p)^{n-k} \max[0, X - (1+u)^k(1+d)^{n-k}S]$

(16.8)

由于二叉树方法计算成本高昂，Kamrad 和 Ritchken (1991) 提出了多项式模型。新的多项式模型将现有模型作为特例包含在内。更通用的模型被证明在计算上更高效。

![](img/2631152e20bb00adcf47c6dc0a608814_324_0.png)

用代数式表示，三叉树的参数为

$u = e^{\lambda \sigma \sqrt{\delta t}}$

$d = \frac{1}{u}$

概率 $p$ 的公式为

$p_u = \frac{1}{2\lambda^2} + \frac{(r - \sigma^2/2)\sqrt{\delta t}}{2\lambda\sigma}$

$p_m = 1 - \frac{1}{\lambda^2}$

$p_d = 1 - p_u - p_m$

如果参数 $\lambda$ 等于 1，则三叉树模型简化为二叉树模型。以下是基于三叉树模型的标的资产价格模式。

附录 16.2 展示了如何使用 Python 程序来估计三叉树期权定价模型。图 16.4、16.5 和 16.6 展示了使用初始股价 $S_0 = 50$、执行价格 $X = 50$、$n = 6$ 期、利率 $r = 0.04$ 和 $\lambda = 1.5$ 的三叉树期权定价模拟结果。图 16.4 展示了模拟的股票价格，图 16.5 和 16.6 分别展示了相应的欧式看涨和看跌期权价格。例如，如图所示，当第 6 期的股票价格为 $S = 84.07$ 时，欧式看涨和看跌期权价格分别为 34.07 和 0。当第 6 期的股票价格为 $S = 29.74$ 时，欧式看涨和看跌期权价格分别为 0 和 20.25。

## 16.5 总结

尽管使用计算机程序可以使这些密集计算变得容易，但对未来价格的预测仍然是二叉树期权定价模型的一个主要局限性。时间间隔越精细，以高精度预测每个期末的收益就越困难。然而，能够纳入不同时期预期变化的灵活性是一个优点，这使其适用于定价美式期权，包括提前行权估值。使用二叉树模型计算的值与使用其他常用模型（如 Black–Scholes）计算的值非常接近，这表明了二叉树模型在期权定价中的实用性和准确性。二叉树定价模型可以根据交易者的偏好进行开发，并可以作为 Black–Scholes 的替代方案。

![](img/2631152e20bb00adcf47c6dc0a608814_325_0.png)

**图 16.5** 三叉树欧式看涨期权价格

欧式看跌期权

![](img/2631152e20bb00adcf47c6dc0a608814_326_0.png)

图 16.6 三叉树欧式看跌期权价格

## 附录 16.1：二叉树期权定价的 Python 编程代码

## 输入二叉树所需的参数：

- S... 股票价格
- K... 执行价格
- N... 二叉树的时间步数
- r... 利率
- sigma... 波动率
- deltaT ... 一步的时间长度

```python
import networkx as nx
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
define a balanced binary tree

class Binode(object):

    def __init__(self,element=None,down=None,up=None):
        self.element = element
        self.up = up
        self.down = down

    def dict_form(self):
        dict_data = {'up':self.up,'down':self.down,'element':self.element}
        return dict_data

class Tree(object):

    def __init__(self,root=None):
        self.root = root

#add node from bottom up
    def add_node(self,element):
        new_node = Binode(element)
        if self.root == None:
            self.root = new_node
        else:
            node_queue = list()
            node_queue.append(self.root)
            while len(node_queue):
                cur_node = node_queue.pop(0)
                if cur_node.down == None:
                    cur_node.down = new_node
                elif cur_node.up == None:
                    cur_node.up = new_node
                else:
                    node_queue.append(cur_node.down)
                    node_queue.append(cur_node.up)
Find position for each node(prepare for doubling node)
def hierarchy_pos(G, root=None, width=1., vert_gap = 0.2, vert_loc = 0, leaf_vs_root_factor = 0.5):

    if not nx.is_tree(G):
        raise TypeError('Need to define a tree')

    if root is None:
        if isinstance(G, nx.DiGraph):
            root = next(iter(nx.topological_sort(G)))
        else:
            root = random.choice(list(G.nodes))
```

```python
def _hierarchy_pos(G, root, leftmost, width, leafdx = 0.2, vert_gap = 0.2, vert_loc = 0,
                   xcenter = 0.5, rootpos = None,
                   leafpos = None, parent = None):
    if rootpos is None:
        rootpos = {root:(xcenter,vert_loc)}
    else:
        rootpos[root] = (xcenter, vert_loc)
    if leafpos is None:
        leafpos = {}
    children = list(G.neighbors(root))
    leaf_count = 0
    if not isinstance(G, nx.DiGraph) and parent is not None:
        children.remove(parent)
    if len(children) != 0:
        rootdx = width/len(children)
        nextx = xcenter - width/2 - rootdx/2
        for child in children:
            nextx += rootdx
            rootpos, leafpos, newleaves = _hierarchy_pos(G, child, leftmost+leaf_count*leafdx,
                                                        width=rootdx, leafdx=leafdx,
                                                        vert_gap=vert_gap, vert_loc = vert_loc-vert_gap,
                                                        xcenter=nextx, rootpos=rootpos, leafpos=leafpos, parent = root)
            leaf_count += newleaves
            leftmostchild = min((x for x,y in [leafpos[child] for child in children]))
            rightmostchild = max((x for x,y in [leafpos[child] for child in children]))
            leafpos[root] = ((leftmostchild+rightmostchild)/2, vert_loc)
    else:
        leaf_count = 1
        leafpos[root] = (leftmost, vert_loc)
# pos[root] = (leftmost + (leaf_count-1)*dx/2 , vert_loc)
# print(leaf_count)
    return rootpos, leafpos, leaf_count

xcenter = width/2.
if isinstance(G, nx.DiGraph):
    leafcount = len([node for node in nx.descendants(G, root) if G.out_degree(node)==0])
elif isinstance(G, nx.Graph):
    leafcount = len([node for node in nx.node_connected_component(G, root) if G.degree(node)==1 and node != root])
rootpos, leafpos, leaf_count = _hierarchy_pos(G, root, 0, width,
                                              leafdx=width*1./leafcount,
                                              vert_gap=vert_gap,
                                              vert_loc = vert_loc,
                                              xcenter = xcenter)

pos = {}
for node in rootpos:
    pos[node] = (leaf_vs_root_factor*leafpos[node][0] + (1-leaf_vs_root_factor)*rootpos[node][0], leafpos[node][1])
# pos = {node:(leaf_vs_root_factor*x1+(1-leaf_vs_root_factor)*x2, y1) for ((x1,y1), (x2,y2)) in (leafpos[node], rootpos[node]) for node in rootpos}
xmax = max(x for x,y in pos.values())
for node in pos:
    pos[node]= (pos[node][0]*width/xmax, pos[node][1])
return pos
```

最终阶段

### 构建图表的标签

```python
def construct_labels(initial_price,N,u,d):
```

```python
#define a dict contains first layer [layer0:initial price]
list_node = {'layer0':[initial_price]}
#set a for loop to from 1 to N-1
for layer in range(1,N+1):
    #construct a layer in each loop
    cur_layer = list()
    prev_layer = list_node['layer'+str(layer-1)]
    for ele in range(len(prev_layer)):
        cur_layer.append(round(d*prev_layer[ele],10))
        cur_layer.append(round(u*prev_layer[ele],10))
    #cur_layer = np.unique(cur_layer)
    dict_data = {'layer'+str(layer):cur_layer}
    list_node.update(dict_data)

return list_node
#store cur-1 layer
#for each ele in cur-1 layer, update value in cur layer
```

```python
def construct_Ecallput_node(list_node,K,N,u,d,r,call_put):
    p_tel = (1+r-d)/(u-d)
    q_tel = 1-p_tel
    #store the last layer of the list node to a new dict
    last_layer = list_node['layer'+str(N)]
    #use max(x-k,0) to recalculate the value of that layer
    if call_put=='call':
        last_layer = np.subtract(last_layer,K)
    else:
        last_layer = np.subtract(K,last_layer)
    last_layer = [max(ele,0) for ele in last_layer]
    #construct a new dict to store next layer's value
    call_node = {'layer'+str(N):last_layer}
    #construct for loop from layer end-1 to 0
    for layer in reversed(range(N)):
        cur_layer = list()
        propagate_layer = call_node['layer'+str(layer+1)]
        #instide the for loop,construct another for loop from the first element to end-1
        for ele in range(len(propagate_layer)-1):
            #calculate the value for the next layer and add to it
            val = (propagate_layer[ele]*q_tel+propagate_layer[ele+1]*p_tel)/(1+r)
            cur_layer.append(round(val,10))
        dict_data = {'layer'+str(layer):cur_layer}
        call_node.update(dict_data)

return call_node

#need to reconstruct plot, can't use netwroxx
```

```python
def construct_Acallput_node(list_node,K,N,u,d,r,call_put):
    p_tel = (1+r-d)/(u-d)
    q_tel = 1-p_tel
    #store the last layer of the list node to a new dict
    last_layer = list_node['layer'+str(N)]
    #use max(x-k,0) to recalculate the value of that layer
    if call_put=='call':
        last_layer = np.subtract(last_layer,K)
    else:
        last_layer = np.subtract(K,last_layer)
    last_layer = [max(ele,0) for ele in last_layer]
    #construct a new dict to store next layer's value
```

## 附录 16.1：二叉树期权定价的 Python 编程代码

```python
call_node = {'layer'+str(N):last_layer}
#construct for loop from layer end-1 to 0
for layer in reversed(range(N)):
    cur_layer = list()
    propagate_layer = call_node['layer'+str(layer+1)]
    #instide the for loop,construct another for loop from the first element to end-1
    for ele in range(len(propagate_layer)-1):
        #calculate the value for the next layer and add to it
        val = (propagate_layer[ele]*q_tel+propagate_layer[ele+1]*p_tel)/(1+r)

        ## the main difference between european and american option is the following##
        ##need to calculate all the pre-exercise value
        if call_put=='call':
            pre_exercise = max(list_node['layer'+str(layer)][ele]-K,0)# the difference between call and put
        else:
            pre_exercise = max(K-list_node['layer'+str(layer)][ele],0)

        val = max(val,pre_exercise)#compare new val with pre-exercised one
        cur_layer.append(round(val,10))
    dict_data = {'layer'+str(layer):cur_layer}
    call_node.update(dict_data)

return call_node

#need to reconstruct plot, can't use netwrokx

#input price variation and Put option for American
def color_map(list_node_o,list_node_a,N,K):
    #construct a dictionary to store labels
    color_map = []
    #define a for loop from 0 to N
    for layer in range(N+1):
        #define a for loop from 0 to len(list_node['layer'])
        for ele in range(len(list_node_o['layer'+str(layer)])):
            pre_exercise = max(K-list_node_o['layer'+str(layer)][ele],0)
            val = list_node_a['layer'+str(layer)][ele]

            if val<pre_exercise:
                color_map.append('red')
            else:
                color_map.append('skyblue')
    #dict.append(counter:list_node['layer'][]) 
    #counter++
    return color_map

def construct_nodelabel(list_node,N):
    #construct a dictionary to store labels
    nodelabel = {}
    #define a for loop from 0 to N
    for layer in range(N+1):
        #define a for loop from 0 to len(list_node['layer'])
        for ele in range(len(list_node['layer'+str(layer)])):
            dict_data = {str(layer)+str(ele):round(list_node['layer'+str(layer)][ele],2)}
            nodelabel.update(dict_data)
    #dict.append(counter:list_node['layer'][]) 
    #counter++
    return nodelabel
```

```python
def construct_node(node_list,N):
    #set a for loop from 0 to n-1
    G = nx.Graph()
    for layer in range(N):
        #store layer current and layer next
        cur_layer = node_list['layer'+str(layer)]
        #for each ele in current layer, add_edge to ele on next layer and next ele on next layer
        for ele in range(len(cur_layer)):
            G.add_edge(str(layer)+str(ele),str(layer+1)+str(ele))
            G.add_edge(str(layer)+str(ele),str(layer+1)+str(ele+1))
    return G
```

```python
def construct_nodepos(node_list):
    position = {}
    for layer in range(len(node_list)):
        cur_layer = node_list['layer'+str(layer)]
        for element in range(len(cur_layer)):
            ele_tuple = (layer, -1*layer+2*element) #ele*2 for the gap between up and down is 2
            dict_data = {str(layer)+str(element):ele_tuple}
            position.update(dict_data)
    return position
```

## 输入二叉树所需的参数：

- S... 股票价格
- K... 执行价格
- N... 二叉树的时间步数
- r... 利率
- sigma... 波动率
- deltaT ... 每步的时间间隔

```python
def usr_input():
    initial_price = input('Stock Price - S (Defult : 100) --> ') or 100
    K = input('Strike price - K (Default 100) --> ') or 100
    u = input('Increase Factor - u (Default 1.175) --> ') or 1.175
    d = input('Decrease Factor - d (Default 0.85) --> ') or .85
    N = input('Periods (less than 9) (Default 4) --> ') or 4
    r = input('Interest Rate - r (Default 0.07) --> ') or .07
    A_E = input('American or European (Default European) --> ') or 'European'
    return int(N),float(initial_price),float(u),float(d),float(r),float(K), A_E
```

```python
N,initial_price,u,d,r,K,A_E = usr_input()
number_of_calculation = 0
for i in range(N+2):
    number_of_calculation = number_of_calculation+i
Stock Price - S (Defult : 100) -->
Strike price - K (Default 100) -->
Increase Factor - u (Default 1.175) -->
Decrease Factor - d (Default 0.85) -->
Periods (less than 9) (Default 4) -->
Interest Rate - r (Default 0.07) -->
American or European (Default European) -->
```

## 价格波动树状图

```python
##customize node size and fontsize here
size_of_nodes = 1500
size_of_font = 12
```

```python
plt.figure(figsize=(20,10))
vals = construct_labels(initial_price,N,u,d)
labels = construct_nodelabel(vals,N)
nodepos = construct_nodepos(vals)
G = construct_node(vals,N)
nx.set_node_attributes(G, labels, 'label')
nx.draw(G,pos=nodepos,node_color='skyblue',node_size=size_of_nodes,node_shape='o',alpha=1
,font_weight="bold",font_color='darkblue',font_size=size_of_font)
plt.title('Stock price simulation')
plt.suptitle('Price = {}, Exercise ={}, U = {}, D = {}, N = {}, Rate = {},Number of calculation={}'.format(initial_price,K,u,d,N,r,number_of_calculation))
nx.draw_networkx_labels(G, nodepos, labels)
plt.show()
```

```python
if A_E =='European':

    plt.figure(figsize=(20,10))
    call_vals = construct_Ecallput_node(vals,K,N,u,d,r,'call')
    labels = construct_nodelabel(call_vals,N)
    nodepos = construct_nodepos(call_vals)
    G = construct_node(call_vals,N)
    nx.set_node_attributes(G, labels, 'label')

    nx.draw(G,pos=nodepos,node_color='skyblue',node_size=size_of_nodes,node_shape='o',alpha=1
    ,font_weight="bold",font_color='darkblue',font_size=size_of_font)
    plt.title('European call option')
    plt.suptitle('Price = {}, Exercise ={}, U = {}, D = {}, N = {}, Rate = {},Number of calculation={}'.format(initial_price,K,u,d,N,r,number_of_calculation))
    nx.draw_networkx_labels(G, nodepos, labels)
    plt.show()

    plt.figure(figsize=(20,10))
    put_vals = construct_Ecallput_node(vals,K,N,u,d,r,'put')
    labels = construct_nodelabel(put_vals,N)
    nodepos = construct_nodepos(put_vals)
    G = construct_node(put_vals,N)
    nx.set_node_attributes(G, labels, 'label')

    nx.draw(G,pos=nodepos,node_color='skyblue',node_size=size_of_nodes,node_shape='o',alpha=1
    ,font_weight="bold",font_color='darkblue',font_size=size_of_font)
    plt.title('European put option')
    plt.suptitle('Price = {}, Exercise ={}, U = {}, D = {}, N = {}, Rate = {},Number of calculation={}'.format(initial_price,K,u,d,N,r,number_of_calculation))
    nx.draw_networkx_labels(G, nodepos, labels)
    plt.show()

else:

    plt.figure(figsize=(20,10))
    call_vals_A= construct_Acallput_node(vals,K,N,u,d,r,'call')
    labels = construct_nodelabel(call_vals_A,N)
    nodepos = construct_nodepos(call_vals_A)
    G = construct_node(call_vals_A,N)
    nx.set_node_attributes(G, labels, 'label')
    nx.draw(G,pos=nodepos,node_color='skyblue',node_size=size_of_nodes,node_shape='o',alpha=1
    ,font_weight="bold",font_color='darkblue',font_size=size_of_font)
    plt.title('American call option')
    plt.suptitle('Price = {}, Exercise ={}, U = {}, D = {}, N = {}, Rate = {},Number of calculation={}'.format(initial_price,K,u,d,N,r,number_of_calculation))
    nx.draw_networkx_labels(G, nodepos, labels)
    plt.show()

    plt.figure(figsize=(20,10))
    put_vals = construct_Ecallput_node(vals,K,N,u,d,r,'put')
    put_vals_A = construct_Acallput_node(vals,K,N,u,d,r,'put')
    Color_map = color_map(vals,put_vals,N,K)#should use put_vals instead of put_vals_A
    labels = construct_nodelabel(put_vals_A,N)
    nodepos = construct_nodepos(put_vals_A)
    G = construct_node(put_vals_A,N)
    nx.set_node_attributes(G, labels, 'label')

    nx.draw(G,pos=nodepos,node_color=Color_map,node_size=size_of_nodes,node_shape='o',alpha=1,font_weight="bold",font_color='darkblue',font_size=size_of_font)
    plt.title('American put option')
    plt.suptitle('Price = {}, Exercise ={}, U = {}, D = {}, N = {}, Rate = {},Number of calculation={}'.format(initial_price,K,u,d,N,r,number_of_calculation))
    nx.draw_networkx_labels(G, nodepos, labels)
    plt.show()
```

## 附录 16.2：三叉树期权定价的 Python 编程代码# 输入三项式树所需的参数：

S... 股票价格
K... 行权价格
T ... 到期时间
N... 二叉树的时间步数
r... 利率
sigma... 波动率
lambdA ... 可调参数

```python
import networkx as nx
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
```

```python
###construct labels for the graph
def construct_labels(initial_price,N,T,sigma,lambdA):
    u = np.exp(lambdA*sigma*np.sqrt(T/N))
    d = 1/u
    #define a dict contains first layer [layer0:initial price]
    list_node = {'layer0':[initial_price]}
    #set a for loop to from 1 to N+1
    for layer in range(1,N+1):
        #construct a layer in each loop
        cur_layer = list()
        #add the last node to the layer
        cur_layer.append(initial_price*d**layer)
        #every up node is u times the down node
        for i in range(layer*2):
            cur_layer.append(cur_layer[i]*u)
        dict_data = {'layer'+str(layer):cur_layer}
        list_node.update(dict_data)

    return list_node
    #store cur-1 layer
    #for each ele in cur-1 layer, update value in cur layer
```

```python
def construct_Ecallput_node(list_node,K,N,r,T,lambdA,sigma,call_put):
    dt = T/N
    erdt = np.exp(r*dt)
    pu = 1/(2*lambdA**2)+(r-sigma**2/2)*np.sqrt(dt)/(2*lambdA*sigma)
    pm = 1-1/lambdA**2
    pd = 1-pu-pm
    #store the last layer of the list node to a new dict
    last_layer = list_node['layer'+str(N)]
    #use max(x-k,0) to recalculate the value of that layer
    if call_put=='call':
        last_layer = np.subtract(last_layer,K)
    else:
        last_layer = np.subtract(K,last_layer)
    last_layer = [max(ele,0) for ele in last_layer]
    #construct a new dict to store next layer's value
    call_node = {'layer'+str(N):last_layer}
    #construct for loop from layer end-1 to 0
    for layer in reversed(range(N)):
        cur_layer = list()
        propagate_layer = call_node['layer'+str(layer+1)]
        #inside the for loop.construct another for loop from the first element to end-2
        for ele in range(len(propagate_layer)-2):
            #calculate the value for the next layer and add to it
            val = (propagate_layer[ele]*pd+propagate_layer[ele+1]*pm+propagate_layer[ele+2]*pu)/erdt
            cur_layer.append(np.round(val,10))
        dict_data = {'layer'+str(layer):cur_layer}
        call_node.update(dict_data)

    return call_node
    #need to reconstruct plot, can't use networkx
```

```python
def construct_nodelabel(list_node,N):
    #construct a dictionary to store labels
    nodelabel = {}
    #define a for loop from 0 to N
    for layer in range(N+1):
        #define a for loop from 0 to len(list_node['layer'])
        for ele in range(len(list_node['layer'+str(layer)])):
            dict_data = {str(layer)+str(ele):round(list_node['layer'+str(layer)][ele],2)}
            nodelabel.update(dict_data)
    #dict.append(counter:list_node['layer'][])
    #counter++
    return nodelabel
```

```python
def construct_node(node_list,N):
    #set a for loop from 0 to n-1
    G = nx.Graph()
    for layer in range(N):
        #store layer current and layer next
        cur_layer = node_list['layer'+str(layer)]
        #for each ele in current layer, add_edge to ele on next layer and next ele on next layer
        for ele in range(len(cur_layer)):
            G.add_edge(str(layer)+str(ele),str(layer+1)+str(ele))
            G.add_edge(str(layer)+str(ele),str(layer+1)+str(ele+1))
            G.add_edge(str(layer)+str(ele),str(layer+1)+str(ele+2))
    return G
```

```python
def construct_nodepos(node_list):
    position = {}
    for layer in range(len(node_list)):
        cur_layer = node_list['layer'+str(layer)]
        for element in range(len(cur_layer)):
            ele_tuple = (layer, -1*layer+element) #ele*2 for the gap between up and down is 2
            dict_data = {str(layer)+str(element):ele_tuple}
            position.update(dict_data)
    return position
```

```python
def usr_input():
    initial_price = float(input('Stock Price - S (Default : 50) --> ') or 50)
    K = float(input('Strike price - K (Default 50) --> ') or 50)
    sigma = float(input('Volatility - sigma (Default 0.2) --> ') or 0.2)
    T = float(input('Time to mature - T (Default 0.5) --> ') or .5)
    N = int(input('Periods  (Default 6) --> ') or 6)
    r = float(input('Interest Rate - r (Default 0.04) --> ') or .04)
    lambdA = float(input('Lambda (Default 1.5)-->') or 1.5)
    return initial_price,K,sigma,T,N,r,lambdA
```

```python
initial_price,K,sigma,T,N,r,lambdA = usr_input()
number_of_calculation = 0
for i in range(N+2):
    number_of_calculation = number_of_calculation+i
Stock Price - S (Default : 50) -->
Strike price - K (Default 50) -->
Volatility - sigma (Default 0.2) -->
Time to mature - T (Default 0.5) -->
Periods  (Default 6)  -->
Interest Rate - r (Default 0.04) -->
Lambda (Default 1.5)-->

size_of_nodes = 1500
size_of_font = 12

plt.figure(figsize=(20,10))
vals = construct_labels(initial_price,N,T,sigma,lambdA)
labels = construct_nodelabel(vals,N)
nodepos = construct_nodepos(vals)
G = construct_node(vals,N)
nx.set_node_attributes(G, labels, 'label')
nx.draw(G,pos=nodepos,node_color='skyblue',node_size=size_of_nodes,node_shape='o', alpha=1,font_weight="bold",font_color='darkblue',font_size=size_of_font)
plt.title('Stock price simulation')
#plt.suptitle('Price = {}, Exercise ={}, U = {}, D = {}, N = {}, Rate = {},Number of calculation={}'.format(initial_price,K,u,d,N,r,number_of_calculation))
nx.draw_networkx_labels(G, nodepos, labels)
plt.show()

plt.figure(figsize=(20,10))
call_vals = construct_Ecallput_node(vals,K,N,r,T,lambdA,sigma,'call')
labels = construct_nodelabel(call_vals,N)
nodepos = construct_nodepos(call_vals)
G = construct_node(call_vals,N)
nx.set_node_attributes(G, labels, 'label')
nx.draw(G,pos=nodepos,node_color='skyblue',node_size=size_of_nodes,node_shape='o', alpha=1,font_weight="bold",font_color='darkblue',font_size=size_of_font)
plt.title('European call option')
#plt.suptitle('Price = {}, Exercise ={}, U = {}, D = {}, N = {}, Rate = {},Number of calculation={}'.format(initial_price,K,u,d,N,r,number_of_calculation))
nx.draw_networkx_labels(G, nodepos, labels)
plt.show()

plt.figure(figsize=(20,10))
call_vals = construct_Ecallput_node(vals,K,N,r,T,lambdA,sigma,'put')
labels = construct_nodelabel(call_vals,N)
nodepos = construct_nodepos(call_vals)
G = construct_node(call_vals,N)
nx.set_node_attributes(G, labels, 'label')
nx.draw(G,pos=nodepos,node_color='skyblue',node_size=size_of_nodes,node_shape='o', alpha=1,font_weight="bold",font_color='darkblue',font_size=size_of_font)
plt.title('European put option')
#plt.suptitle('Price = {}, Exercise ={}, U = {}, D = {}, N = {}, Rate = {},Number of calculation={}'.format(initial_price,K,u,d,N,r,number_of_calculation))
nx.draw_networkx_labels(G, nodepos, labels)
plt.show()
```

## 参考文献

Benninga, S. 财务建模. 剑桥，马萨诸塞州: 麻省理工学院出版社, 2000.
Cox, J., S. A. Ross 和 M. Rubinstein. “期权定价：一种简化方法.” 金融经济学杂志，第 7 卷 (1979)，第 229–263 页。

Jarrow, Robert, 和 Andrew Rudd. “APT与CAPM的比较：一个注释.” 银行与金融杂志 7.2 (1983): 295–303.

Kamrad, Bardia, 和 Peter Ritchken. “具有k个状态变量的期权的多项式近似模型.” 管理科学 37.12 (1991): 1640–1652.

Lee, C. F., J. C. Lee 和 A. C. Lee (2000). 商业与金融统计学. 第三版. 施普林格，纽约, 2000.

Leisen, Dietmar PJ, 和 Matthias Reimer. “期权估价的二项式模型——考察与改进收敛性.” 应用金融数学 3.4 (1996): 319–346.

# 第四部分 财务管理

# 17.1 引言

在本章中，我们将简要回顾强生公司的四份财务报表。通过使用这些数据，我们试图演示如何计算财务比率。此外，还将详细讨论可持续增长率、DOL、DFL和DCL。还将演示使用Excel程序计算上述信息的方法。

在第17.2节，对财务报表进行简要回顾。在第17.3节，提供静态比率分析。在第17.4节，讨论了两种估算可持续增长率的可能方法。在第17.5节，讨论了DFL、DOL和DCL。第17.6节提供章节摘要。附录17.1使用Excel计算财务比率，附录17.2展示如何使用Excel计算可持续增长率，最后附录17.3展示如何使用Excel计算DOL、DFL和DCL。

# 17.2 财务报表：简要回顾

公司的年度和季度报告通常包含四份基本财务报表：资产负债表、收益表、留存收益表和财务状况变动表。以强生公司（JNJ）的年度合并财务报表为例，我们讨论了这些报表在财务分析和规划中的有用性和相关问题。最后，讨论了年度与季度财务数据的使用。

# 17.2.1 资产负债表

资产负债表描述了公司在特定时间点的财务状况。它是公司资产和负债财务构成在某一时间点的静态表示，如同快照。表17.1所示的JNJ资产负债表分为两个基本类别——总资产（借方）和总负债及股东权益（贷方）。

在借方，账户分为六组：流动资产、有价证券（非流动）、物业、厂房及设备（PP&E）、无形资产、所得税递延项及其他资产。流动资产代表短期账户，如现金及现金等价物、有价证券及应收账款、存货、所得税递延项及预付费用。应注意，该组中的所得税递延项是流动递延税项，将在一年内转化为所得税。

物业包括所有固定资产或资本资产，如房地产、厂房和设备、专用工具以及折旧和摊销备抵。无形资产指研发（R&D）资产。

表17.1资产负债表的贷方分为流动负债、长期负债和股东权益。流动负债包括以下账户：应付账款、贷款及票据；应计负债；应计薪酬及所得税。长期负债包括各种形式的长期债务、递延税项负债、员工相关义务及其他负债。资产负债表中的股东权益部分代表公司对其投资者的净资产。例如，截至2012年12月31日，JNJ有0百万美元流通优先股，3,120百万美元流通普通股，以及85,992百万美元留存收益。有时资产负债表的贷方会有优先股和混合证券（例如，可转换债券和可转换优先股）。

资产负债表之所以有用，是因为它描绘了公司的融资和投资政策。使用比较资产负债表（即呈现多年数据的资产负债表）可以检测趋势和潜在的未来问题。JNJ在其资产负债表上呈现了八个期间的信息：2012年12月31日、2013年12月31日、

## 17.1 资产负债表

### 合并资产负债表 — 强生公司及其子公司（美元，百万）

| 项目 | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **资产** | | | | | | | | |
| **流动资产** | | | | | | | | |
| 现金及现金等价物 | 14,911 | 20,927 | 14,523 | 13,732 | 18,972 | 17,842 | 18,107 | 17,305 |
| 有价证券 | 6,178 | 8,279 | 18,566 | 24,644 | 22,935 | 472 | 1,580 | 1,982 |
| 应收账款净额 | 11,309 | 11,713 | 10,985 | 10,734 | 11,699 | 13,490 | 14,098 | 14,481 |
| 存货 | 7,495 | 7,878 | 8,184 | 8,053 | 8,144 | 8,765 | 8,599 | 9,020 |
| 递延所得税资产 | 3,139 | 3,607 | – | – | – | – | – | – |
| 预付费用及其他应收款 | 3,084 | 4,003 | 3,486 | 3,047 | 3,282 | 2,537 | 2,699 | 2,392 |
| **流动资产合计** | **46,116** | **56,407** | **55,744** | **60,210** | **65,032** | **43,088** | **46,033** | **45,274** |
| 固定资产净值 | 16,097 | 16,710 | 16,126 | 15,905 | 15,912 | 17,005 | 17,053 | 17,658 |
| 无形资产净值 | 28,752 | 27,947 | 27,222 | 25,764 | 26,876 | 53,228 | 47,611 | 47,643 |
| 商誉 | 22,424 | 22,798 | 21,832 | 21,629 | 22,805 | 31,906 | 30,453 | 33,639 |
| 递延所得税资产 | 4,541 | 3,872 | 6,202 | 5,490 | 6,148 | 7,105 | 7,640 | 7,819 |
| 其他资产 | 3,417 | 4,949 | 3,232 | 4,413 | 4,435 | 4,971 | 4,182 | 5,695 |
| **资产总计** | **121,347** | **132,683** | **130,358** | **133,411** | **141,208** | **157,303** | **152,954** | **157,728** |
| **负债和股东权益** | | | | | | | | |
| **流动负债** | | | | | | | | |
| 短期借款 | 4,676 | 4,852 | 3,638 | 7,004 | 4,684 | 3,906 | 2,769 | 1,202 |
| 应付账款 | 5,831 | 6,266 | 7,633 | 6,668 | 6,918 | 7,310 | 7,537 | 8,544 |
| 应计负债 | 7,299 | 7,685 | 6,553 | 5,411 | 5,635 | 7,304 | 7,610 | 9,715 |
| 应计返利、退货及促销费用 | 2,969 | 3,308 | 4,010 | 5,440 | 5,403 | 7,201 | 9,380 | 10,883 |
| 应计薪酬及员工相关负债 | 2,423 | 2,794 | 2,751 | 2,474 | 2,676 | 2,953 | 3,098 | 3,354 |
| 应付所得税 | 1,064 | 770 | 446 | 750 | 971 | 1,854 | 818 | 2,266 |
| **流动负债合计** | **24,262** | **25,675** | **25,031** | **27,747** | **26,287** | **30,537** | **31,230** | **35,964** |
| 长期债务 | 11,489 | 13,328 | 15,122 | 12,857 | 22,442 | 30,675 | 27,684 | 26,494 |
| 递延所得税负债 | 3,136 | 3,989 | 2,447 | 2,562 | 2,910 | 8,368 | 7,506 | 5,958 |
| 员工相关负债 | 9,082 | 7,784 | 9,972 | 8,854 | 9,615 | 10,074 | 9,951 | 10,663 |
| 其他负债 | 8,552 | 7,854 | 8,034 | 10,241 | 9,536 | 9,017 | 8,589 | 11,734 |
| **负债合计** | **56,521** | **58,630** | **60,606** | **62,261** | **70,790** | **97,143** | **93,202** | **98,257** |
| **股东权益** | | | | | | | | |
| 优先股（无面值） | – | – | – | – | – | – | – | – |
| 普通股（每股面值$1.00） | 3,120 | 3,120 | 3,120 | 3,120 | 3,120 | 3,120 | 3,120 | 3,120 |
| 其他综合收益累计额 | (5,810) | (2,860) | (10,722) | (13,165) | (14,901) | (13,199) | (15,222) | (15,891) |
| 留存收益 | 85,992 | 89,493 | 97,245 | 103,879 | 110,551 | 101,793 | 106,216 | 110,659 |
| 库存股前股东权益 | 83,302 | 89,753 | 89,643 | 93,834 | 98,770 | 91,714 | 94,144 | 97,888 |
| 减：库存普通股（按成本计） | 18,476 | 15,700 | 19,891 | 22,684 | 28,352 | 31,554 | 34,632 | 38,417 |
| **股东权益合计** | **64,826** | **74,053** | **69,752** | **71,150** | **70,418** | **60,160** | **59,752** | **59,471** |
| **负债和股东权益总计** | **121,347** | **132,683** | **130,358** | **133,411** | **141,208** | **157,303** | **152,954** | **157,728** |

资产负债表分别列示了截至2012年12月31日、2013年12月31日、2014年12月31日、2015年12月31日、2016年12月31日、2017年12月31日、2018年12月31日和2019年12月31日的数据。然而，资产负债表是静态的，因此在财务分析和规划中应谨慎使用。

## 17.2.2 利润表

强生公司的利润表见表17.2，描述了截至12月31日的12个月期间的经营成果。常见的利润表期间有年度、季度和月度。强生公司选择了年度方法。年度和季度报告都用于外部和内部报告。月度报表主要用于内部目的，例如估算销售和利润目标、判断费用控制情况以及监控长期目标的进展。利润表比资产负债表更具动态性，因为它反映了期间内的变化。它为分析师提供了公司经营和盈利能力（毛利、营业利润和净利润）的概况。强生公司的收入包括销售收入、利息收入和其他收入/费用。强生公司的成本和费用包括销售成本、销售、营销和管理费用、折旧、摊销和耗竭。收入与成本和费用的差额构成公司的净利润。比较利润表在财务分析和规划中非常有用。

### 表17.2 强生公司及其子公司合并利润表

| 项目 | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| （除每股数据外，单位：百万美元） | | | | | | | | |
| 对客户销售收入（美元） | 67,224 | 71,312 | 74,331 | 70,074 | 71,890 | 76,450 | 81,581 | 82,059 |
| 销售成本 | 21,658 | 22,342 | 22,746 | 21,536 | 21,685 | 25,354 | 27,091 | 27,556 |
| 毛利润 | 45,566 | 48,970 | 51,585 | 48,538 | 50,101 | 51,011 | 54,490 | 54,503 |
| 销售、营销及管理费用 | 20,869 | 21,830 | 21,954 | 21,203 | 20,067 | 21,520 | 22,540 | 22,178 |
| 研发费用 | 7,665 | 8,183 | 8,494 | 9,046 | 9,143 | 10,594 | 10,775 | 11,355 |
| 收购在研项目支出 | 1,163 | 580 | 178 | 224 | 29 | 408 | 1,126 | 890 |
| 利息收入 | (64) | (74) | (67) | (128) | (368) | (385) | (611) | (357) |
| 利息支出（扣除资本化部分） | 532 | 482 | 533 | 552 | 726 | 934 | 1,005 | 318 |
| 其他收入（费用）净额 | 1,626 | 2,498 | (70) | (2,064) | 210 | (42) | 1,405 | 2,525 |
| 重组费用 | – | – | – | 509 | 491 | 509 | 251 | 266 |
| 税前利润 | 13,775 | 15,471 | 20,563 | 19,196 | 19,803 | 17,673 | 17,999 | 17,328 |
| 所得税费用 | 3,261 | 1,640 | 4,240 | 3,787 | 3,263 | 16,373 | 2,702 | 2,209 |
| 净利润 | 10,514 | 13,831 | 16,323 | 15,409 | 16,540 | 1,300 | 15,297 | 15,119 |
| 基本每股收益（美元） | 3.50 | 3.76 | 3.67 | 4.62 | 6.04 | 0.48 | 5.70 | 5.72 |
| 摊薄每股收益（美元） | 3.46 | 3.73 | 3.63 | 4.57 | 5.93 | 0.47 | 5.61 | 5.63 |

因为利润表提供了对公司经营、盈利能力和融资决策的洞察，所以强生公司连续六年的利润表（2012年至2019年）非常有用。有了这些信息，评估公司的未来会更加容易。

## 17.2.3 所有者权益变动表

强生公司的所有者权益变动表见表17.3。这些是公司为再投资而保留的收益，而不是以股息形式支付给股东。如果将其视为资产负债表和利润表之间的桥梁，所有者权益变动表就很容易理解。所有者权益变动表总结了影响留存收益水平的各项分类：净利润以及已宣告的优先股和普通股股息。它也代表了公司股息政策的摘要，并显示了净收入如何分配给股息和再投资。强生公司的权益是投资的一个资金来源，这种内部资金来源对公司非常重要。资产负债表、利润表和所有者权益变动表使我们能够分析公司的重要决策，包括资本结构、资本成本、资本预算和股息政策。

### 表17.3 合并所有者权益变动表（美元，百万）

| 项目 | 总额 | 留存收益 | 其他综合收益累计额 | 发行普通股金额 | 库存股金额 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2012年12月30日余额 | 64,826 | 85,992 | (5,810) | 3,120 | (18,476) |
| 净利润 | 13,831 | 13,831 | – | – | – |
| 支付现金股利 | (7,286) | (7,286) | – | – | – |
| 员工薪酬及股票期权计划 | 3,285 | (82) | – | – | 3,367 |
| 回购普通股 | (3,538) | (2,947) | – | – | (591) |
| 回购普通股付款 | 3,538 | – | – | – | – |
| 其他 | (15) | (15) | – | – | – |
| 其他综合收益（亏损），税后净额 | 2,950 | – | 2,950 | – | – |
| 2013年12月29日余额 | 74,053 | 89,493 | (2,860) | 3,120 | (15,700) |
| 净利润 | 16,323 | 16,323 | – | – | – |
| 支付现金股利 | (7,768) | (7,768) | – | – | – |
| 员工薪酬及股票期权计划 | 2,164 | (769) | – | – | 2,933 |
| 回购普通股 | (7,124) | – | – | – | (7,124) |
| 其他 | (34) | (34) | – | – | – |
| 其他综合收益（亏损），税后净额 | (7,862) | – | (7,862) | – | – |
| 2014年12月28日余额 | 69,752 | 97,245 | (10,722) | 3,120 | (19,891) |
| 净利润 | 15,409 | 15,409 | – | – | – |
| 支付现金股利 | (8,173) | (8,173) | – | – | – |
| 员工薪酬及股票期权计划 | 1,920 | (577) | – | – | 2,497 |
| 回购普通股 | (5,290) | – | – | – | (5,290) |

## 17.2.4 现金流量表

年度和季度报告中另一个极其重要的部分是现金流量表。该报表在评估公司资金使用情况以及确定这些资金如何筹集方面非常有帮助。强生公司的现金流量表见表17.4。这些现金流量表由三个部分组成：经营活动产生的现金流量、投资活动产生的现金流量和筹资活动产生的现金流量。

## 综合权益变动表 — 美元（$）单位：百万

| 总计 | 留存收益 | 累计其他综合收益 | 已发行普通股金额 | 库存股金额 |
|-------|-------------------|----------------------------------------|----------------------------|-----------------------|
| 其他 | (25) | (25) | – | – | – |
| 其他综合收益（损失），税后净额 | (2,443) | – | (2,443) | – | – |
| **2016年1月3日余额** | $ 71,150 | 103,879 | (13,165) | 3,120 | (22,684) |
| 净收益 | 16,540 | 16,540 | – | – | – |
| 已支付现金股利 | (8,621) | (8,621) | – | – | – |
| 员工薪酬与股票期权计划 | 2,130 | (1,181) | – | – | 3,311 |
| 回购普通股 | (8,979) | – | – | – | (8,979) |
| 其他 | (66) | (66) | – | – | – |
| 其他综合收益（损失），税后净额 | (1,736) | – | (1,736) | – | – |
| **2017年1月1日余额** | $ 70,418 | 110,551 | (14,901) | 3,120 | (28,352) |
| 净收益 | 1,300 | 1,300 | – | – | – |
| 已支付现金股利 | (8,943) | (8,943) | – | – | – |
| 员工薪酬与股票期权计划 | 2,077 | (1,079) | – | – | 3,156 |
| 回购普通股 | (6,358) | – | – | – | (6,358) |
| 其他 | (36) | (36) | – | – | – |
| 其他综合收益（损失），税后净额 | 1,702 | – | 1,702 | – | – |
| **2017年12月31日余额** | $ 60,160 | 101,793 | (13,199) | 3,120 | (31,554) |
| 净收益 | 15,297 | 15,297 | – | – | – |
| 已支付现金股利 | (9,494) | (9,494) | – | – | – |
| 员工薪酬与股票期权计划 | 1,949 | (1,111) | – | – | 3,606 |
| 回购普通股 | (5,868) | – | – | – | (5,868) |
| 其他 | (15) | (15) | – | – | – |
| 其他综合收益（损失），税后净额 | (1,791) | – | (1,791) | – | – |
| **2018年12月30日余额** | $ 59,752 | 106,216 | (15,222) | 3,120 | (34,362) |
| 净收益 | 15,119 | 15,119 | – | – | – |
| 已支付现金股利 | (9,917) | (9,917) | – | – | – |
| 员工薪酬与股票期权计划 | 1,933 | (758) | – | – | 2,691 |
| 回购普通股 | (6,746) | – | – | – | (6,746) |
| 其他 | (1) | (1) | – | – | – |
| 其他综合收益（损失），税后净额 | (669) | – | (669) | – | – |
| **2019年12月29日余额** | $ 59,471 | 110,659 | (15,891) | 3,120 | (38,417) |

## 表17.4 比较现金流量表（2012–2019）

（单位：百万美元）

| | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **经营活动产生的现金流量** | | | | | | | | |
| 净收益 | 10,514 | 13,831 | 16,323 | 15,409 | 16,540 | 1,300 | 15,297 | 15,119 |
| 将净收益调节为现金流量的调整项目 | | | | | | | | |
| &nbsp;&nbsp;财产和无形资产的折旧与摊销 | 3,666 | 4,104 | 3,895 | 3,746 | 3,754 | 5,642 | 6,929 | 7,009 |
| &nbsp;&nbsp;以股份为基础的薪酬 | 662 | 728 | 792 | 874 | 878 | 962 | 978 | 977 |
| &nbsp;&nbsp;非控制性权益 | 339 | – | 87 | 122 | – | – | – | – |
| &nbsp;&nbsp;委内瑞拉相关调整 | – | 108 | – | – | – | – | – | – |
| &nbsp;&nbsp;资产减记 | 2,131 | 739 | 410 | 624 | 283 | 795 | 1,258 | 1,096 |
| &nbsp;&nbsp;出售资产/业务或权益性投资的净收益 | –417 | –2,383 | –2,583 | –563 | –1,307 | –1,217 | –2,154 | –2,154 |
| &nbsp;&nbsp;递延税项计提 | –39 | –607 | 441 | –270 | –341 | 2,406 | –1,016 | –2,476 |
| &nbsp;&nbsp;应收账款准备金 | 92 | –131 | –28 | 18 | –11 | 17 | –31 | –20 |
| 资产和负债变动，已扣除收购影响 | | | | | | | | |
| &nbsp;&nbsp;应收账款增加 | –9 | –632 | –247 | –433 | –1,065 | –633 | –1,185 | –289 |
| &nbsp;&nbsp;存货（增加）/减少 | –1 | –622 | –1,120 | –449 | –249 | 581 | –644 | –277 |
| &nbsp;&nbsp;应付账款和应计负债（减少）/增加 | 2,768 | 1,821 | 1,194 | 287 | 656 | 1,725 | 3,951 | 4,060 |
| &nbsp;&nbsp;其他流动和非流动资产（减少）/增加 | –2,172 | –1,806 | 442 | 65 | –529 | –411 | –275 | –1,054 |
| &nbsp;&nbsp;其他流动和非流动负债增加 | –2,555 | 298 | –1,096 | 2,159 | –586 | 8,979 | –1,844 | 1,425 |
| **经营活动产生的净现金流量** | **15,396** | **17,414** | **18,710** | **19,569** | **18,767** | **21,056** | **22,201** | **23,416** |
| **投资活动产生的现金流量** | | | | | | | | |
| 购置物业、厂房和设备 | –2,934 | –3,595 | –3,714 | –3,463 | –3,226 | –3,279 | –3,670 | –3,498 |
| 处置资产所得款项 | 1,509 | 458 | 4,631 | 3,464 | 1,267 | 1,832 | 3,302 | 3,265 |
| 收购，已扣除收购的现金 | –4,486 | –835 | –2,129 | –954 | –4,509 | –35,151 | –899 | –5,810 |
| 购买投资 | –13,434 | –18,923 | –34,913 | –40,828 | –33,950 | –6,153 | –5,626 | –3,920 |
| 出售投资所得款项 | 14,797 | 18,058 | 24,119 | 34,149 | 35,780 | 28,117 | 4,289 | 3,387 |
| 其他（主要为无形资产） | 38 | –266 | –299 | –103 | –123 | –234 | –464 | 44 |
| **投资活动使用的净现金流量** | **–4,510** | **–5,103** | **–12,305** | **–7,735** | **–4,761** | **–14,868** | **–3,176** | **–6,194** |
| **筹资活动产生的现金流量** | | | | | | | | |
| 向股东支付的股利 | –6,614 | –7,286 | –7,768 | –8,173 | –8,621 | –8,943 | –9,494 | –9,917 |
| 回购普通股 | –12,919 | –3,538 | –7,124 | –5,290 | –8,979 | –6,358 | –5,868 | –6,746 |
| 短期借款所得款项 | 3,268 | 1,411 | 1,863 | 2,416 | 111 | 869 | 80 | 39 |
| 偿还短期借款 | –6,175 | –1,397 | –1,267 | –1,044 | –2,017 | –1,330 | –2,479 | –100 |
| 长期借款所得款项 | 45 | 3,607 | 2,098 | 75 | 12,004 | 8,992 | 5 | 3 |
| 偿还长期借款 | –804 | –1,593 | –1,844 | –68 | –2,223 | –1,777 | –1,555 | –2,823 |
| 行使股票期权所得款项 | 2,720 | 2,649 | 1,543 | 1,005 | 1,189 | 1,062 | 949 | 954 |
| 其他 | –83 | 56 | – | –57 | –15 | –188 | –148 | 575 |
| **筹资活动使用的净现金流量** | **–20,562** | **–6,091** | **–12,499** | **–11,136** | **–8,551** | **–7,673** | **–18,510** | **–18,015** |
| **汇率变动对现金及现金等价物的影响** | **45** | **–204** | **310** | **1,489** | **–215** | **337** | **–241** | **–9** |

# 表17.4（续表）

| （单位：百万美元） | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 现金及现金等价物增加/（减少） | -9,631 | 6,016 | 6,404 | 791 | 5,240 | -1,148 | 283 | -802 |
| 年初现金及现金等价物 | 24,542 | 14,911 | 20,927 | 14,523 | 13,732 | 18,972 | 17,824 | 18,107 |
| **年末现金及现金等价物** | **14,911** | **20,927** | **14,523** | **13,732** | **18,972** | **17,824** | **18,107** | **17,305** |
| 补充现金流信息 | | | | | | | | |
| 当年支付的现金用于 | | | | | | | | |
| 利息 | 616 | 596 | 603 | 617 | 730 | 960 | 1,049 | 576 |
| 扣除资本化金额后的利息 | 501 | 491 | 488 | 515 | 628 | 866 | 963 | 492 |
| 所得税 | 2,507 | 3,155 | 3,536 | 2,865 | 2,843 | 3,312 | 4,570 | 2,970 |
| 补充非现金投资和融资活动明细表 | | | | | | | | |
| 用于员工薪酬和股票期权计划的库存股发行，扣除现金收益后净额 | 615 | 743 | 1,409 | 1,486 | 2,043 | 2,062 | 2,095 | 995 |
| 债务转换 | - | 22 | 17 | 16 | 35 | 16 | 6 | 1 |
| 收购 | | | | | | | | |
| 收购资产的公允价值 | 19,025 | 1,028 | 2,167 | 1,174 | 4,586 | 36,937 | 1,047 | 7,228 |
| 承担负债的公允价值 | -1,204 | -193 | -38 | -220 | -77 | -1,786 | -148 | -1,418 |
| 收购支付的净现金 | 4,486 | 835 | 2,129 | 954 | 4,509 | 35,151 | 899 | 5,810 |

融资活动的现金流量。现金流量表可以通过直接法或间接法编制。大多数公司，如强生公司，使用间接法编制其现金流量表。对于强生公司，现金来源主要由经营活动提供。这些资金的用途包括向股东支付的股息以及用于财产、厂房、设备等的支出。因此，该报表揭示了公司投资、融资和股息政策的一些重要方面；使其成为财务规划和分析的重要工具。

现金流量表显示了现金净增加或减少如何反映在流动资产和流动负债构成的变化中。它突出了短期财务政策的变化。需要注意的是，现金流量表的余额应等于资产负债表的第一项（即现金及现金等价物）。此外，众所周知，投资政策、财务、股息和生产政策是财务管理和决策过程中的四项重要政策。这四项政策的大部分信息可以从现金流量表中获得。例如，与经营活动相关的现金流提供了关于运营和生产政策的信息。与投资活动相关的现金流提供了关于投资政策的信息。最后，与融资活动相关的现金流提供了关于股息和融资政策的信息。

现金流量表可用于帮助解决财务理论与会计理论之间的差异。从分析师角度来看，随时间推移查看现金流量表具有价值，尤其是在发现可能导致未来技术性或法律破产的趋势方面。总体而言，资产负债表、留存收益表、权益变动表和现金流量表共同呈现了公司历史和现状的相当清晰的画面。

# 17.2.5 四张财务报表之间的相互关系

需要注意的是，资产负债表、收益表、权益变动表和现金流量表是相互关联的。这些关系简要描述如下：

- (1) 根据当期权益变动表计算的留存收益应用于替换上期资产负债表中的留存收益项目。因此，权益变动表被视为连接资产负债表和收益表的桥梁。
- (2) 我们需要来自资产负债表、收益表和权益变动表的信息来编制现金流量表。
- (3) 现金及现金等价物项目可以在现金流量表中找到。换句话说，现金流量表描述了该期间现金及现金等价物是如何变化的。众所周知，资产负债表的第一项是现金及现金等价物。

在不同规模的公司之间。但是，如果计算净利润率（净利润/销售收入），则更容易进行比较。分析一系列比率将使我们清楚地了解公司的财务状况和业绩。

比率分析可以采取两种形式之一。首先，分析师可以将一家公司的比率与类似公司的比率或特定时间点的行业平均水平进行比较。这是一种横截面分析技术，可能表明公司的相对财务状况和业绩。但是，必须小心在分析比率时牢记公司生产函数及其运营之间固有的差异。此外，分析师应避免跨行业使用“经验法则”，因为行业和单个公司的构成差异很大。此外，公司会计程序的不一致可能导致会计数据显示公司之间的显著差异，从而阻碍比率的可比性。这种会计程序上的差异也可能导致确定“目标比率”（稍后讨论）的问题。

# 17.2.6 年度与季度财务数据

年度和季度财务数据对财务分析师都很重要；哪一种最重要取决于分析的时间范围。根据历史数据中的模式变化，使用年度或季度数据可能更有用。众所周知，理解使用季度数据与年度数据的影响对于正确的财务分析和规划非常重要。

季度数据包含三个组成部分：趋势周期成分、季节性成分和不规则或随机成分。它包含了有关季节性波动的重要信息，这些波动“反映了年内变动的模式，该模式每年不断重复或以演变的方式重复。”季度数据的缺点是其不规则或随机成分较大，这会给分析引入噪声。

年度数据包含趋势周期成分和不规则成分，但没有季节性成分。年度数据中的不规则成分远小于季度数据。虽然年度数据似乎对长期财务规划和分析更有用，但季节性数据揭示了财务分析和规划中短期序列所依据的重要永久性模式。换句话说，季度数据可用于中期财务规划，以改善财务管理。

使用季度或年度数据都会对回归预测的均方误差产生一致影响，均方误差由方差和偏差组成。从季度数据改为年度数据通常会减少方差，同时增加偏差。由于使用不同数据而导致的任何回归结果差异，必须根据原始时间序列数据的历史波动模式进行分析。

比率比较的第二种方法涉及将公司当前比率与其过去和预期的比率进行比较。这种时间序列分析形式将表明公司的财务状况是改善还是恶化。这两种类型的比率分析都可以采取以下两种形式之一：静态测定及其分析，或动态调整及其分析。在本节中，我们仅讨论了财务比率的静态测定。动态调整及其分析可在Lee and Lee (2017)中找到。

# 17.3 静态比率分析

## 17.3.1 财务比率的静态测定

为了利用财务报表，分析师需要某种形式的测量工具进行分析。通常使用比率将一项财务数据与另一项数据联系起来。比率将这两项数据置于一个等效的基础上，从而提高了数据的有用性。例如，作为绝对数字的净利润在比较时

财务比率的静态测定涉及对公司多个期间的比率进行计算和分析，或者分析单个行业内公司之间的比率差异。分析师必须注意两个方向的极端值，因为比率之间存在相互关系。例如，非常高的流动性比率维持成本很高，会导致盈利能力比率低于其应有的水平。此外，必须结合计算比率的原始数据来解释比率，特别是对于那些需要将账户求和以获得计算所需数据的比率。尽管这种分析必须极其谨慎地进行，但它可以对特定公司的分析得出重要结论。表17.5展示了强生公司的六种替代比率类型。这六种比率分别是短期偿债能力、长期偿债能力、资产管理、盈利能力、市场价值和政策比率。我们现在详细讨论这六种比率。

## 表 17.5 强生公司（2016–2019）的备选财务比率

| 比率分类 | 公式 | 2019 | 2018 | 2017 | 2016 |
|----------------------|---------|------|------|------|------|
| **I. 短期偿债能力或流动性比率（倍数）** | | | | | |
| (1) 流动比率 | (流动资产)/(流动负债) | 1.26 | 1.47 | 1.41 | 2.47 |
| (2) 速动比率 | (现金 + 有价证券 + 应收账款)/(流动负债) | 0.94 | 1.08 | 1.04 | 2.04 |
| (3) 现金比率 | (现金 + 有价证券)/(流动负债) | 0.54 | 0.63 | 0.60 | 1.59 |
| (4) 营运资本与总资产比率 | (营运资本)/(总资产) | 0.06 | 0.10 | 0.08 | 0.27 |
| **II. 长期偿债能力或财务杠杆比率（倍数）** | | | | | |
| (5) 资产负债率 | (总负债)/(总资产) | 0.62 | 0.61 | 0.62 | 0.50 |
| (6) 产权比率 | (总负债)/(总权益) | 1.65 | 1.56 | 1.61 | 1.01 |
| (7) 权益乘数 | (总资产)/(总权益) | 2.65 | 2.56 | 2.61 | 2.01 |
| (8) 利息保障倍数 | (息税前利润)/(利息费用) | 54.49 | 17.91 | 18.92 | 28.28 |
| (9) 长期负债比率 | (长期负债)/(长期负债 + 总权益) | 0.31 | 0.32 | 0.34 | 0.24 |
| (10) 现金覆盖比率 | (息税前利润 + 折旧)/(利息费用) | 76.53 | 24.80 | 24.96 | 33.45 |
| **III. 资产管理或周转（活动）比率（倍数）** | | | | | |
| (11) 应收账款周转天数（平均收账期） | (应收账款)/(销售收入/365) | 64.41 | 63.08 | 64.41 | 59.40 |
| (12) 应收账款周转率 | (销售收入)/(应收账款) | 5.67 | 5.79 | 5.67 | 6.14 |
| (13) 存货周转天数 | (存货)/(销售成本/365) | 119.48 | 115.86 | 126.18 | 137.08 |
| (14) 存货周转率 | (销售成本)/(存货) | 3.05 | 3.15 | 2.89 | 2.66 |
| (15) 固定资产周转率 | (销售收入)/(固定资产) | 4.65 | 4.78 | 4.50 | 4.52 |
| (16) 总资产周转率 | (销售收入)/(总资产) | 0.52 | 0.53 | 0.49 | 0.51 |
| (17) 营运资本周转率 | (销售收入)/(营运资本) | 8.81 | 5.51 | 6.09 | 1.86 |
| **IV. 盈利能力比率（百分比）** | | | | | |
| (18) 销售利润率 | (净利润)/(销售收入) | 18.42 | 18.75 | 1.70 | 23.01 |
| (19) 资产收益率 (ROA) | (净利润)/(总资产) | 9.59 | 10.00 | 0.83 | 11.71 |
| (20) 净资产收益率 (ROE) | (净利润)/(总权益) | 25.42 | 25.60 | 2.16 | 23.49 |
| **V. 市场价值比率（倍数）** | | | | | |
| (21) 市盈率 | (每股市场价格)/(每股收益) | 30.08 | 25.96 | 289.33 | 18.70 |
| (22) 市净率 | (每股市场价格)/(每股账面价值) | 2.88 | 2.60 | 2.39 | 2.19 |
| (23) 盈利收益率 | (每股收益)/(每股市场价格) | 0.03 | 0.04 | 0.00 | 0.05 |
| (24) 股息收益率 | (每股股息)/(每股市场价格) | 0.02 | 0.02 | 0.02 | 0.03 |
| (25) PEG 比率 | (市盈率)/(盈利增长率) | 343.85 | 267.28 | –2277.37 | 166.27 |
| (26) 企业价值与 EBITDA 比率 | (企业价值)/(EBITDA) | 18.97 | 17.68 | 18.81 | 14.46 |
| (27) 股利支付率 | (股利支付)/(净利润) | 0.66 | 0.62 | 6.88 | 0.52 |
| **VI. 政策比率（百分比）** | | | | | |
| (5) 资产负债率 | (总负债)/(总资产) | 62.30 | 60.93 | 61.76 | 50.13 |
| (27) 股利支付率 | (股利支付)/(净利润) | 65.59 | 62.06 | 687.92 | 52.12 |
| (28) 可持续增长率 | [(1 – 支付率) * ROE]/[1 – (1 – 支付率) * ROE] | 9.59 | 10.76 | –11.27 | 12.67 |

## 短期偿债能力或流动性比率

流动性比率根据资产负债表上的信息计算；它们衡量一家公司财务状况的相对强度。粗略地解释，这些是偿债能力比率，表明公司满足短期义务的能力。流动比率（表 17.5 中的比率 1）是最受欢迎的流动性比率，因为它易于计算，并且具有直观的吸引力。

它也是定义最宽泛的流动性比率，因为它没有考虑流动资产各个组成部分在相对流动性方面的差异。

一个定义更具体的流动性比率是速动比率或酸性测试比率（比率 2），它排除了流动资产中流动性最差的部分和存货。

换句话说，该比率的分子包括现金、有价证券（MS）和应收账款。

现金比率（比率 3）是公司总现金和现金等价物（有价证券，MS）与其流动负债的比率。

它最常被用作衡量公司流动性的指标。

强健的现金比率在债权人决定愿意向申请方提供多少债务时很有用（Investopedia.com）。

营运资本与总资产比率（比率 4）是净营运资本（NWC）除以公司的总资产。相对较低的数值可能表明流动性水平相对较低。

## 长期偿债能力或财务杠杆比率

如果分析师希望衡量公司债务融资的程度，杠杆比率是合适的工具。这组比率反映了公司的财务风险状况。计算这些比率的数据来源有两个：资产负债表和利润表。

资产负债表杠杆比率衡量资本结构中债务所占的比例。债务与权益比率（产权比率）衡量与权益相匹配的债务比例；因此该比率反映了资本结构的组成。另一方面，债务与资产比率（资产负债率，比率 5）衡量公司当前使用的债务融资资产的比例。其他常用的杠杆比率包括权益乘数比率（7）和利息保障倍数（8）。

债务权益比（6）是总负债比率的一种变体。其总负债除以总权益。

长期负债比率（9）是长期负债除以长期负债和总权益之和。

现金覆盖比率（10）定义为息税前利润和折旧之和除以利息。分子通常简称为 EBITDA。

## 资产管理或周转（活动）比率

利润表杠杆比率衡量公司以某种形式满足固定义务的能力。利息保障倍数，即息税前利润除以利息费用，衡量公司支付其未偿债务利息费用的能力。这类比率中定义更广泛的是固定费用保障比率，它不仅包括利息费用，还包括公司有合同义务支付的所有其他费用（此比率未包含在表 17.5 中，因为没有足够的固定费用信息来计算这些公司的该比率）。

这组比率衡量公司利用其资产的效率如何。使用活动比率时，必须特别注意解释任一方向的极端结果；非常高的数值可能表明长期来看存在潜在问题，而非常低的数值可能表明当前存在销售低迷或未将过时资产计入损失的问题。高活动性在长期来看可能不是好事的原因是，公司可能无法调整到更高的活动水平，从而可能错过市场机会。更好的分析和规划可以帮助公司解决这个问题。

应收账款周转天数或平均收账期比率（11）表明公司在收回其赊销账款方面的效率。其他活动比率衡量公司在其当前资产水平下产生销售额的效率，恰当地称为周转比率。虽然可以计算许多周转比率，但有三个基本的：存货周转率（14）、固定资产周转率（15）和总资产周转率（16）。这些比率中的每一个都衡量公司管理其资产效率的不同方面。

应收账款周转率（12）的计算方法是赊销额除以应收账款。通常，较高的应收账款周转率表明客户更频繁地支付应收账款。

通常，分析师寻求较高的应收账款周转率和较短的收账期，但这种组合可能意味着公司的信贷政策过于严格，只允许风险最低的客户赊购。尽管这种策略可以最大限度地减少信贷损失，但它可能会损害整体销售、利润和股东财富。

存货周转天数比率（13）估计一种产品在售出前平均在仓库中存放的天数。

营运资本周转率（17）衡量每美元营运资本可以产生多少美元的销售额。例如，如果该比率为 3，则意味着每美元的营运资本可以产生 3 美元的销售额。

## 盈利能力比率

这组比率反映了公司经营的盈利能力。需要注意的是，这些指标基于过去的业绩。盈利能力比率通常波动性最大，因为影响它们的许多变量超出了公司的控制范围。盈利能力比率分为三组：衡量利润率的比率、衡量回报率的比率，以及衡量市场价值与账面或会计价值关系的比率。

利润率比率显示了公司能够将销售额的百分比转化为利润。可以计算出许多此类比率以得出有洞察力的结果，即利润率 (18)、资产回报率 (19) 和权益回报率 (20)。

回报率比率通常计算为资产回报率或权益回报率。资产回报率比率 (19) 衡量公司资产利用的盈利能力。权益回报率比率 (20) 表示所有者权益账面价值的回报率。市场价值分析包括 (i) 市场价值/账面价值比率和 (ii) 每股市价/每股收益 (P/E) 比率，以及表 17.5 中所示的其他比率。

总体而言，所有四种不同类型的比率（如表 17.5 所示）具有不同的特征，这些特征源于公司本身和整个行业。例如，收款期比率（即应收账款乘以 365 除以净销售额）显然是制药行业开票、付款和收款政策的函数。此外，这些公司的固定资产周转率也不同，这可能意味着不同公司的产能利用率不同。

## 市场价值比率

公司的盈利能力、风险、管理质量以及许多其他因素都反映在其股票和证券价格中。因此，市场价值比率反映了市场对公司证券价值的评估。

市盈率 (PE) 比率 (21) 就是公司普通股的市场价格除以其年度每股收益。有时也称为盈利倍数，市盈率显示了投资者愿意为公司每股收益的每一美元支付多少价格。每股收益来自利润表。因此，每股收益对影响利润表构建的许多因素很敏感，例如公认会计准则的选择，以及管理层关于使用债务为资产融资的决策。虽然每股收益无法反映专利或资产的价值、公司的管理质量或其风险，但股票价格可以反映所有这些因素。将公司的市盈率与整个股票市场或其竞争对手的市盈率进行比较，可以表明市场对公司真实价值的看法。

市净率 (22) 衡量市场相对于资产负债表权益的估值。权益的账面价值就是资产负债表上资产和负债账面价值之间的差额。市净率是每股市价除以每股账面价值。较高的比率表明投资者对公司资产的市场价值、其无形资产及其管理层的能力更为乐观。

盈利收益率 (23) 定义为每股收益除以每股市价，用于衡量投资回报。股息收益率 (24) 定义为每股股息除以每股市价，用于确定该公司股票是收入型股票还是成长型股票。成长型股票的股息收益率非常小，甚至为零。例如，公用事业行业的股票股息收益率非常高。

PEG 比率 (25) 定义为市盈率除以盈利增长率。市盈率相对盈利增长比率 (PEG) 用于在考虑公司盈利增长的同时确定股票的价值，与市盈率相比，它被认为能提供更全面的图景。虽然高市盈率可能使股票看起来值得买入，但将公司的增长率纳入计算以获得股票的 PEG 比率可能会得出不同的结论。PEG 比率越低，考虑到其盈利表现，股票可能越被低估。表示股票高估或低估的 PEG 比率因行业和公司类型而异，但一个广泛的经验法则是 PEG 比率低于 1 是理想的。此外，PEG 比率的准确性取决于所使用的输入数据。可持续增长率通常用于估计盈利增长率。在附录 17.2 中，我们介绍了两种可能的计算方法。然而，例如，如果预期未来的增长率将偏离历史增长率，那么使用历史增长率可能会提供不准确的 PEG 比率。为了区分使用未来增长和历史增长的计算方法，有时会使用“远期 PEG”和“滚动 PEG”这两个术语。

企业价值是对公司经营资产市场价值的估计，这意味着公司除现金外的所有资产。由于市场价值通常不可获得，我们使用资产负债表的右侧，并将企业价值计算为

```
企业价值 = 权益总市值
+ 总负债账面价值 – 现金
```

请注意，股票市场价值与所有负债价值之和等于资产负债表恒等式中的公司资产价值。权益总市值 = 每股市价乘以流通股基本数量。

企业价值通常用于计算企业价值-EBITDA 比率 (26)：

EBITDA 比率 = 企业价值/EBITDA

其中 EBITDA 定义为利息、税项、折旧和摊销前的收益。

该比率类似于市盈率，但它将所有经营资产的价值与这些资产产生的经营现金流的衡量指标联系起来。

## 政策比率

政策比率包括资产负债率、股息支付率和可持续增长率。资产负债率已在表 17.5 的第 2 组中讨论过。股息支付率定义为（股息支付）/（净利润）。股息支付率是支付给股东的股息总额相对于公司净利润的比率。它是以股息形式支付给股东的收益百分比。未支付给股东的部分由公司保留用于偿还债务或再投资于核心业务。它有时简称为“支付率”。

可持续增长率定义为 [(1 – 支付率) *ROE]/[1 – (1 – 支付率)*ROE]。附录 2B 将更详细地讨论可持续增长率。

表 17.5 总结了强生公司在 2016、2017、2018 和 2019 年的所有 28 个比率。附录 2A 展示了如何使用 Excel 根据 JNJ 财务报表中的 2018 和 2019 年数据计算前 26 个比率。

## 比率目标的估计

此时必须解决的一个问题是确定比率目标的合适代理值。对于分析师来说，如果公司业务极其多元化，并且没有一两个主要产品线处于有行业平均数据的行业中，这可能是一个难以逾越的问题。一个可能的解决方案是确定每个部门或主要产品线的相对行业份额，然后将这些百分比应用于相关行业平均值。最后，为整个公司推导出一个目标比率，以便与其比率进行比较。在任何此类分析中都必须非常小心，因为代理值可能被极度高估或低估。分析师还可以使用标准行业分类 (SIC) 代码来正确定义多元化公司的行业。然后分析师可以使用 3 位或 4 位代码并计算他们自己的加权行业平均值。

通常使用行业平均值作为目标比率的代理值。这可能导致另一个问题，即行业平均值的计算不当，即使行业和公司定义得相当清楚。这里的问题是用于合并各个公司比率以得出一个行业平均值的适当加权方案。个别比率可以根据等权重、资产权重或销售额权重进行加权。分析师必须确定公司规模（以资产基础或市场份额衡量）在多大程度上影响公司比率的相对水平，以及行业中其他公司调整至该比率目标水平的趋势。一种方法是计算每种加权方案下多个比率的变异系数，并进行比较，看哪种方案始终具有最低的变异系数。这似乎是最合适的加权方案。当然，也可以对每个比率使用不同的加权方案，但如果要分析许多比率，这将非常繁琐。请注意，可以使用中位数而不是平均值或均值，以避免因可能扭曲平均值计算的极端值而产生不必要的复杂性。动态财务比率分析是将个别公司比率与行业平均值随时间进行比较。通常，这种分析需要依赖回归分析。Lee 和 Lee (2017, Chap. 2) 详细讨论了这种分析。

## 17.4 估计可持续增长率的两种可能方法

可持续增长率 (SGR) 可以通过 (i) 使用外部和内部资金来源，或 (ii) 仅使用内部资金来源来估计。

我们详细介绍这两种方法如下：

方法 1：使用外部和内部资金来源的可持续增长率可以定义为 (Lee 2017)

$SGR = \frac{留存率*ROE}{1 - (留存率*ROE)} = \frac{(1 - 股息支付率)*ROE}{1 - [(1 - 股息支付率) * ROE]}$ (17.1)

股息支付率 = 股息/净利润

## 方法二：可持续增长率：考虑内部资金来源

ROE = 净利润 / 股东权益
ROE = (净利润 / 总资产) × (总资产 / 股东权益)
ROE = (净利润 / 销售收入) × (销售收入 / 总资产) × (总资产 / 股东权益) (17.2)
SGR = ROE × (1 – 股利支付率)

## 示例

利用JNJ公司2019财年的财务报表数据，我们估算得出

ROE = 净利润 / 股东权益 = 15, 119 / 59, 471 = 0.2542

股利支付率 = 股利 / 净利润 = 9, 917 / 15, 119 = 0.6559

根据方法一，SGR = (1–0.6559) × 0.2542 / (1–[(1–0.6559) × 0.2542]) = 0.0959

根据方法二，SGR = 0.2542 × (1–0.6559) = 0.0875。

## 方法一与方法二的区别

从技术上讲，由于 $ROE × (1 - D)$ 是 $\frac{ROE×(1-D)}{1-ROE×(1-D)}$ 的分子，且 $1 > [1 - ROE × (1 - D)] ≥ 0$，因此很容易证明 $\frac{ROE×(1-D)}{1-ROE×(1-D)} ≥ ROE × (1 - D)$。

此外，我们可以将 $\frac{ROE×(1-D)}{1-ROE×(1-D)}$ 转换为 $\frac{留存收益}{股东权益–留存收益}$，并将 $ROE × (1 - D)$ 转换为 $\frac{留存收益}{股东权益}$。由于股东权益 – 留存收益 ≤ 股东权益，显然有 $\frac{留存收益}{股东权益–留存收益} ≥ \frac{留存收益}{股东权益}$。如果我们使用年末的股东权益值，那么（股东权益 – 留存收益）可以解释为在没有外部融资条件下年初的股东权益值。

因此，方法一计算得出的SGR通常大于方法二的结果。数值结果0.0959 > 0.0875证实了这一点。在附录17.2中，我们使用Excel展示了如何用这两种方法计算SGR。

## 17.5 财务杠杆、经营杠杆与综合杠杆

众所周知，财务杠杆可以为公司股东带来更高的预期收益。利用借入资金产生更高收益的做法被称为*财务杠杆*。但这并非增加公司收益的唯一杠杆形式。另一种形式是*经营杠杆*，它涉及公司固定经营成本的比例。本节我们将讨论财务杠杆系数、经营杠杆系数和综合杠杆系数。

### 17.5.1 财务杠杆系数

假设一家有杠杆的公司通过将其营业利润提高1%来改善其上一年的业绩。这对每股收益有何影响？如果你回答“增加1%”，那么你就忽略了杠杆的影响。为说明这一点，请看表17.6中的公司。如前所述，该公司本年度的每股收益为2.49美元。该公司明年的经营业绩将有所改善，其息税前利润将增加1%，从2.7亿美元增至2.727亿美元。其他相关因素保持不变。利息支付为1.04亿美元，在公司税率为40%的情况下，税后利润的60%可供分配给股东。因此，股东可获得的收益 = 0.60 (272.7 – 104) = 1.0122亿美元。因此，假设流通股为4000万股，明年的每股收益将为：

$$每股收益 = \frac{\$101.22}{40} = \$2.5305$$

因此，每股收益的百分比增长为：

$$每股收益的百分比变化 = \frac{2.5305 - 2.49}{2.49} × 100 = 1.6265\%$$

我们看到，息税前利润1%的增长导致了每股收益更大比例的增长。原因是增加的收益无需支付给债权人。所有增长都归股东所有，因此他们获得了不成比例的收益。这个论点是对称的。如果息税前利润下降1%，那么每股收益将下降1.6265%。营业利润一定比例的增长能带来每股收益更大比例增长的程度，提供了杠杆对股东收益影响的度量标准。这被称为*财务杠杆系数*，其定义为：

$$财务杠杆系数 = \frac{每股收益的百分比变化}{息税前利润的百分比变化}$$

我们现在推导财务杠杆系数的表达式。假设一家公司息税前利润为EBIT，债务为B，利率为i，利息支付为iB。公司税率为τ_c，则：

$$股东可获得的收益 = (1 - \tau_c)(EBIT - iB)$$

如果公司将营业利润提高1%至1.01 × EBIT，其他条件不变，我们有：

$$股东可获得的收益 = (1 - \tau_c)(1.01 \times EBIT - iB)$$

比较公式 (17.3) 和 (17.4)，股东可获得收益的增加额为：

$$(1 - \tau_c)(1.01EBIT - iB) - (1 - \tau_c)(EBIT - iB) = .01(1 - \tau_c)EBIT$$

由此可得，股东收益的百分比变化，从而每股收益的百分比变化为：

$$每股收益的百分比变化 = \frac{(.01)(1 - \tau_c)EBIT}{(1 - \tau_c)(EBIT - iB)} \times 100 = \frac{(.01)EBIT}{EBIT - iB} \times 100$$

由于息税前利润的增加是1%，根据我们的定义，财务杠杆系数为：

$$财务杠杆系数 = \frac{(.01)EBIT}{(EBIT - iB).01} = \frac{EBIT}{EBIT - iB} = 1.6265$$

因此，财务杠杆系数可以表示为净营业利润与支付债务利息后剩余收益的比率。这在图17.1中得以说明，该图描绘了在给定净营业利润水平下，财务杠杆系数与利息支付的关系。如果没有利息支付，即公司无杠杆，则DFL为1。也就是说，息税前利润每增加1%，每股收益就增加1%。随着利息支付的增加，财务杠杆系数也随之增大，直至利息支付等于净营业利润时，DFL趋近于无穷大。这并不奇怪，因为在这种情况下，股东将没有任何可获得的收益。因此，净营业利润的任何增加，其比例上都会带来无限大的改善。图17.1展示了财务杠杆系数与利息支付之间的关系。

![](img/2631152e20bb00adcf47c6dc0a608814_352_0.png)

图 17.1 财务杠杆系数与利息支付的关系

### 17.5.2 经营杠杆与综合效应

净收益是总销售收入与总经营成本之间的差额。我们现在详细研究经营成本，将其分解为两个组成部分：固定成本和可变成本。固定成本是无论生产水平如何，公司都必须发生的成本。此类成本包括租金和设备折旧。可变成本是随着生产增加而增加的成本，如工资。公司总经营成本结构中固定成本与可变成本的比例构成了经营杠杆。让我们考虑一家生产单一产品的公司，条件如下：

- 该公司发生固定成本F，无论产量水平如何，都必须支付。
- 每单位产出的额外成本为V。
- 每单位产出可以以价格P出售。
- 生产并销售了Q单位的总产出。

XYZ公司生产汽车零部件。该公司的信息可以在表17.6中找到。其当前的净营业利润源于销售1000万单位产品，单价为150美元。经营成本包括3.1亿美元的固定成本和每单位92美元的可变成本。

假设该公司明年将其销售量增加1%至1010万单位，其他因素不变。你是否会猜测息税前利润也增加1%？事实上，净营业利润的增长将超过1%。原因是，虽然销售额和可变经营成本按比例增加，但固定经营成本保持不变。因此，这些成本构成了经营杠杆的来源。固定成本在总成本中所占的比例越大，这种杠杆效应就越大。

营业利润一定比例的增长能带来息税前利润更大比例增长的程度，被用来衡量经营杠杆的程度。

经营杠杆系数由下式给出：
$$经营杠杆系数 = \frac{\text{息税前利润的百分比变化}}{\text{销售量的百分比变化}}$$

现在，让我们找出经营杠杆系数的度量方法。如果以单价P销售了Q单位，则：
$$销售收入 = QP$$
总经营成本包括固定成本F和总可变成本QV，因此：
$$总经营成本 = 固定成本 + 可变成本$$
$$= F + QV$$
因此，我们可以写出：
$$息税前利润$$
$$= 销售收入 - 总经营成本$$
所以：
$$EBIT = QP - (F + QV) = Q(P - V) - F \quad \quad (17.6)$$
假设销售量从Q增加1%至1.01Q。在这种情况下，我们有：
$$EBIT = 1.01(Q(P - V) - F)$$

因此，与公式(11.14)相比，息税前利润的增加额为$.01Q(P - V)$。由此可得：
$$息税前利润的百分比变化 = \frac{.01Q(P - V)}{Q(P - V) - F} \times 100$$
$$= \frac{Q(P - V)}{Q(P - V) - F}$$
由于销售量增长了1%，根据我们对经营杠杆系数的定义：
$$经营杠杆系数 = \frac{Q(P - V)}{Q(P - V) - F} \quad \quad (17.7)$$

因此：
$$经营杠杆系数 = \frac{销售收入 - 可变成本}{销售收入 - 可变成本 - 固定成本}$$
让我们计算表17.6中公司的经营杠杆系数：
$$经营杠杆系数 = \frac{1,500 - 920}{1,500 - 920 - 310} = 2.1481$$
对于这家公司，销售量每增加1%，息税前利润将增加2.1481%。

经营杠杆的来源在图17.2中得以说明，该图描绘了经营杠杆系数与总固定成本比例的关系。如果没有固定成本，那么，从公式17.7可以清楚地看出，经营杠杆系数为1。换句话说，没有经营杠杆效应，销售量每增加1%，息税前利润就增加1%。

表 17.6 J&J公司及其子公司的合并资产负债表

| XYZ公司相关信息 | |
| :--- | :--- |
| 资产价值 = 24亿美元 | |
| 债务价值 = 13亿美元 | |
| 债务利息支付 = 1.04亿美元 | |
| 公司税率 = 40% | |
| 流通股 = 4000万股 | |
| 息税前利润 = 2.7亿美元 | |
| 销售收入 | 15亿美元 |
| 固定经营成本 | 3.1亿美元 |
| 可变经营成本 | 9.2亿美元 |
| 总经营成本 | 12.3亿美元 |
| 息税前利润 | 2.7亿美元 |
| 销售量：1000万单位 | |
| 单价：150美元 | |

## 17.5 复合杠杆效应

经营杠杆和财务杠杆可能共同作用，使得以销售额衡量的企业经营变动对每股收益的影响被放大。我们可以将这种复合杠杆效应理解为通过两个阶段产生的：

1.  在企业总成本结构中，存在固定成本的范围内，通过经营杠杆的作用，销售量的增加（减少）会导致息税前利润产生更大百分比的增加（减少）。
2.  在必须向债权人支付利息的范围内，息税前利润的增加（减少）会导致每股收益产生更大百分比的增加（减少）。

复合杠杆效应衡量的是销售量每增加一个给定的百分比，会导致每股收益增加更大百分比的程度。

*复合杠杆效应*（CLE）由下式给出

$$CLE = \frac{\% \text{ change of } EPS}{\% \text{ change in sales volume}}$$

我们可以将复合杠杆效应表示为

$$CLE = \frac{\% \text{ change in } EPS}{\% \text{ change in } EBIT} \times \frac{\% \text{ change in } EBIT}{\% \text{ change in sales volume}} = DFL \times DOL$$

因此，我们看到复合杠杆是财务杠杆系数和经营杠杆系数的乘积。对于表 17.6 中的公司，我们根据之前的计算发现

$$CLE = (1.625)(2.1481) = 3.49$$

对于这家公司，销售量每增加1%，每股收益增加3.49%。因此，经营杠杆和财务杠杆的结合效应为股东放大了经营业绩的波动，即销售额的百分比变动在每股收益中反映为几乎三倍半的百分比变动。

我们通过给出一个代数表达式来结束本节讨论，该表达式允许直接评估复合杠杆效应。将息税前利润写为

$$EBIT = Q(P - V) - F$$

并利用式17.5，财务杠杆系数为

$$DFL = \frac{Q(P - V) - F}{Q(P - V) - F - iB}$$

因此，利用式17.8，我们可以求得复合杠杆效应：

$$CLE = DFL \times DOL = \frac{Q(P - V) - F}{Q(P - V) - F - iB} \times \frac{Q(P - V)}{Q(P - V) - F} = \frac{Q(P - V)}{Q(P - V) - F - iB}$$

因此，复合杠杆可按如下方式求得：

$$CLE = \frac{Q(P - V)}{Q(P - V) - F - iB} \quad (17.9)$$

正是式17.9分母中的最后两项共同作用产生了杠杆。如果不存在固定经营成本和债务利息支付，那么就不会存在杠杆。在其他条件不变的情况下，这两项中任意一项每增加一美元，所产生的杠杆效应与另一项增加一美元相同。此外，我们看到，如果利息支付增加的金额恰好等于固定经营成本减少的相同金额，那么杠杆将保持不变。

我们现在为表 17.6 中的公司验证式17.9。对于该公司，销售额 = 15亿美元；变动经营成本 = 9.2亿美元；固定经营成本 = 3.1亿美元；债务利息支付 = 1.04亿美元（所有数字均以百万美元计）。因此，

$$CLE = \frac{1,500 - 920}{1,500 - 920 - 310 - 104} = \frac{580}{166} = 3.49$$

这证实了我们早先的发现。

在附录 17.3 中，我们使用强生公司的数据计算了本节定义的 DOL、DFL 和 CLE。

## 17.6 经营风险与财务风险的权衡

杠杆是一把双刃剑。如果股东知道公司能够改善其经营业绩，他们会偏好高杠杆。正如我们刚才看到的，相对较小的增长率，通过经营杠杆和财务杠杆的共同作用，可能导致每股收益产生比例大得多的增长。然而，公司经营所处的经济环境过于复杂和不可预测，无法允许做出如此确定的判断。销售额可能低于预期，并且很可能低于此前水平。在这种情况下，杠杆对股东不利，销售额的小幅下降会导致杠杆化公司的每股收益按比例下降更多。因此，与杠杆一同考虑的，还有必要考虑不确定性或风险。

正如存在两种类型的杠杆，我们也必须考察两种类型的风险。正如本书前面所讨论的，经营风险描述了对未来的息税前利润的不确定性。这种不确定性可能由多种原因引起。首先，不可能完全精确地预测销售需求，因此对未来销售量存在一些不确定性。一个相关的问题涉及公司能够销售其产品的价格。在企业间竞争激烈的市场中，竞争对手可能会通过降价、提供临时折扣、提供宽松的贷款条件以及其他诱因来应对需求疲软。为了成功竞争，我们的公司很可能不得不匹配竞争对手的举措，这会侵蚀利润。另一个不确定性的来源是因为生产成本无法被确切预测。制造商使用的原材料价格可能随时间剧烈波动。这些关于经营状况的不确定性来源必须在经营杠杆的背景下加以考虑。我们已经看到，如果经营环境对我们公司有利，经营杠杆程度越高，预期净营业收入就越高。另一方面，在其他条件不变的情况下，经营杠杆程度越高，息税前利润的不确定性就越大。典型的情况如图17.3所示，该图显示了代表两家公司可能息税前利润的概率分布。这两家公司是相同的，除了其中一家的经营杠杆程度更高。从该图中可以看出以下几点：

1.  经营杠杆程度较高的公司的EBIT分布均值高于另一家公司。这反映了经营杠杆可能带来的预期EBIT的增加。
2.  经营杠杆程度较高的公司的EBIT分布方差大于经营杠杆较低的公司；即，前者的分布比后者的分布更广泛地分散在其均值周围。这反映了与高经营杠杆相关的经营风险的增加。

接下来，我们考虑财务风险。在本章的第一节中，我们看到公司资本结构中高比例的债务可能导致更高的预期每股收益，但也导致这种收益的更大不确定性。这种不确定性被称为财务风险。图17.4显示了两家公司的每股收益概率分布。这两家公司的EBIT概率分布是相同的，但其中一家公司的财务杠杆程度高于另一家。从该图中，我们看到以下几点：

1.  财务杠杆程度较高的公司的EPS分布均值高于另一家公司。这反映了财务杠杆可能带来的更高预期EPS。
2.  财务杠杆程度较高的公司的EPS分布方差更高。这反映了财务杠杆导致的财务风险的增加。

因此，公司股东面临的总体风险是经营风险和财务风险的组合。我们或许可以认为这两种风险之间存在权衡的可能性。假设一家公司处于高风险的经营环境中。也许它在波动剧烈的市场中交易，并且资本密集度很高，因此其成本中有很大比例是固定的。如果该公司还有大量债务，那么这种风险性将会加剧，从而使公司面临相当大的财务风险。另一方面，低财务杠杆程度，从而低财务风险，可以缓解高经营风险对股东权益总体风险性的影响。面临低经营风险的公司管理层可能对于承担额外债务从而增加财务风险更为乐观。

## 17.7 本章小结

本章回顾了经济、财务、市场和会计信息，为理解和应用健全的财务管理提供了一些环境背景。

本章还涵盖了财务比率、本量利（CVP）分析、盈亏平衡分析和杠杆度（DOL）分析。财务比率是管理者和投资者评估公司市场价值以及理解公司市场价值波动原因的重要工具。应当研究影响整个行业特别是该公司的因素。理解这些共同因素的最佳方法是研究与波动相关的经济信息或查看先行指标。会计信息、市场信息和经济信息是财务决策过程中使用的三个基本数据来源。除了分析某一时间点以及随时间变化的各种类型信息外，财务分析师还关注这些信息如何随时间变化。这一研究领域被称为*动态分析*，详细讨论可参见李和李（2017）。

## 附录 17.1：使用 Excel 计算 26 个财务比率

在本附录中，我们以强生公司2018和2019财年年报数据为例，展示如何计算五大类共26个基本财务比率。下图列出了2019和2018财年财务报表中的21个基本输入变量。A列是输入变量的名称。B列显示了2019年各变量的数值，C列显示了2018年的数值。

![](img/2631152e20bb00adcf47c6dc0a608814_356_0.png)

## 流动性比率

首先，我们关注流动性比率，它用于衡量公司财务状况的相对强度。通常包括流动比率、速动比率、现金比率以及营运净资本与总资产比率。各比率的公式定义如下：

流动比率（CR） = $\frac{\text{流动资产}}{\text{流动负债}}$

速动比率 = $\frac{\text{现金 + 有价证券 + 应收账款}}{\text{流动负债}}$

现金比率 = $\frac{\text{现金 + 有价证券}}{\text{流动负债}}$

营运净资本与总资产比率 = $\frac{\text{营运净资本}}{\text{流动资产}}$

下图展示了如何根据公式用Excel计算这些比率。
要计算流动比率，我们只需找到流动资产数值所在的单元格（B3）和流动负债数值所在的单元格（B4），然后找一个空单元格输入“= B3/B4”，即将流动资产除以流动负债。Excel会显示结果“1.25887”。

![](img/2631152e20bb00adcf47c6dc0a608814_357_0.png)

同样，我们可以按照以下两张图的指示来计算速动比率和现金比率。与计算流动比率相比，计算速动比率或现金比率的唯一区别是使用了不同的分子。为了计算现金比率，我们必须使用现金及现金等价物与有价证券之和 [= (B5 + B6)] 作为分子；为了计算速动比率，则必须使用现金及现金等价物、有价证券与应收账款之和 [= (B5 + B6 + B7)] 作为分子。

![](img/2631152e20bb00adcf47c6dc0a608814_358_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_358_1.png)

对于营运净资本与总资产比率，我们首先需要计算“营运净资本”，然后将其除以流动资产。由于营运净资本定义为“流动资产减去流动负债”，我们通过输入“= (B3 – B4)/B8”来计算此比率，如下图所示，结果为0.06。

![](img/2631152e20bb00adcf47c6dc0a608814_358_2.png)

## 财务杠杆比率

在本节中，我们使用Excel计算财务杠杆比率，这些比率反映了公司的财务风险状况。财务分析中常用六种比率。

```
资产负债率 = 总负债 / 总资产
```

```
负债权益比 = 总负债 / 股东权益总额
```

```
权益乘数 = 总资产 / 股东权益总额
```

```
利息保障倍数 = 息税前利润 / 利息费用
```

```
长期负债比率 = 长期负债 / (长期负债 + 股东权益总额)
```

```
现金覆盖率 = (息税前利润 + 折旧) / 利息费用
```

前四个比率的计算相当简单。我们输入“= B9/B8”得到资产负债率为0.6230，输入“= B9/B10”得到负债权益比为1.6522，输入“= B8/B10”得到权益乘数为2.6522，输入“= B11/B13”得到利息保障倍数为54.4906。

![](img/2631152e20bb00adcf47c6dc0a608814_359_0.png)

类似地，现金覆盖率可以根据公式通过输入“= (B11 + B15)/B13”计算得出。然后我们得到该比率的值为76.5314。

## 资产效率比率

这些比率主要反映公司如何利用其资产。我们列出了财务分析中常用的7个比率。它们是应收账款周转天数、应收账款周转率、存货周转天数、存货周转率、固定资产周转率、总资产周转率和营运净资本周转率。

应收账款周转天数 = $\frac{\text{应收账款}}{\text{销售收入}/365}$

应收账款周转率 = $\frac{\text{销售收入}}{\text{应收账款}}$

存货周转天数 = $\frac{\text{存货}}{\text{销售成本}/365}$

存货周转率 = $\frac{\text{销售成本}}{\text{存货}}$

固定资产周转率 = $\frac{\text{销售收入}}{\text{固定资产}}$

总资产周转率 = $\frac{\text{销售收入}}{\text{总资产}}$

营运净资本周转率 = $\frac{\text{销售收入}}{\text{营运净资本}}$

通过输入“B16/B7”计算应收账款周转率非常简单，通过输入“= B17/B18”计算存货周转率，通过输入“= B16/B19”计算固定资产周转率，以及通过输入“= B16/B8”计算总资产周转率。Excel将显示所有这些值。

以下两张图展示了我们如何通过输入“= B7/(B16/365)”来计算应收账款周转天数，以及如何通过输入“= B18/(B17/365)”来计算存货周转天数。这里的要点是在计算“销售收入/365”时，要在分母上加上括号。

![](img/2631152e20bb00adcf47c6dc0a608814_360_0.png)

![](img/2631152e20bb00adcf47c6dc0a608814_360_1.png)

## 附录17.1：使用Excel计算26个财务比率

为了计算营运净资本周转率，我们输入“= B16/(B3 - B4)”，因为“B3 - B4”等于强生公司2019年的营运净资本。Excel显示最终值为8.81。

![](img/2631152e20bb00adcf47c6dc0a608814_361_0.png)

## 盈利能力比率

这些比率反映了公司经营的盈利能力。销售利润率、资产回报率和净资产收益率在实证研究中被广泛使用。

销售利润率 = \(\frac{\text{净利润}}{\text{销售收入}}\)

净资产收益率 = \(\frac{\text{净利润}}{\text{股东权益总额}}\)

资产回报率 = \(\frac{\text{净利润}}{\text{总资产}}\)

与之前使用的技巧类似，我们只需输入“= X1/X2”将一个变量（X1）除以另一个变量（X2）即可获得比率。下图给出了如何计算销售利润率（0.18）的例子。资产回报率和净资产收益率可以用类似的方法获得。

![](img/2631152e20bb00adcf47c6dc0a608814_361_1.png)

## 市场价值比率

最后一组包括市场价值比率，它们表示对公司股票价值的评估。我们在本节中计算六个比率。

市盈率（PE） = $\frac{\text{每股市价}}{\text{每股收益}}$

市净率（MB） = $\frac{\text{每股市价}}{\text{每股净资产}}$

收益率 = $\frac{\text{每股收益}}{\text{每股市价}}$

股息收益率 = $\frac{\text{每股股息}}{\text{每股市价}}$

PEG比率 = $\frac{\text{市盈率}}{\text{盈利增长率}}$

企业价值/EBITDA比率 = $\frac{\text{企业价值}}{\text{EBITDA}}$

以下两张图展示了如何计算市盈率和市净率。由于每股市价输入在单元格B23中，我们只需找到每股收益或每股净资产。根据每股收益的定义，它是通过净利润除以总股数计算的（= B20/B22）。类似地，每股净资产可以通过输入“= B8/B22”获得。为了一步计算市盈率或市净率，我们分别直接输入“= B23/(B20/B22)”或“= B23/(B8/B22)”。它们的值分别为30.0774和2.8831。

![](img/2631152e20bb00adcf47c6dc0a608814_362_0.png)

## 附录17.1：使用Excel计算26个财务比率

![](img/2631152e20bb00adcf47c6dc0a608814_363_0.png)

此外，收益率简单来说就是市盈率的倒数，所以我们得到它（1/30.0774 = 0.03325），股息收益率可以通过输入“= (B21/B22)/B23”计算得出，等于0.0218。下图显示了结果。

![](img/2631152e20bb00adcf47c6dc0a608814_363_1.png)

对于企业价值/EBITDA比率，我们首先根据定义“权益总市值 + 总负债账面价值 - 现金”计算分子的企业价值，然后在一个空单元格中输入“= B22*B23 + B9 – B5”。接下来，我们将企业价值除以EBITDA。因此，一步公式是“= (B22*B23 + B9 – B5)/B12”。Excel给出的值是18.9793。

![](img/2631152e20bb00adcf47c6dc0a608814_364_0.png)

最后一个比率是PEG比率，它等于市盈率除以可持续增长率。由于我们已经有了市盈率，我们只需要找到可持续增长率的值。根据公式：可持续增长率 = 净资产收益率 * (1 – 股利支付率)，我们在单元格B35中输入可持续增长率 = H28*(1 – B21/B20)，得到可持续增长率的值（0.0875）。下图显示了结果。

![](img/2631152e20bb00adcf47c6dc0a608814_364_1.png)

## 附录 17.2：使用 Excel 计算可持续增长率

可持续增长率（SGR）可以通过两种方式估算：(i) 同时使用外部和内部资金来源，或 (ii) 仅使用内部资金来源。

我们详细展示这两种方法如下：

### 方法 1：同时考虑外部和内部资金来源的可持续增长率可定义为（Lee 2017）：

$$SGR = \frac{留存收益率 * ROE}{1 - (留存收益率 * ROE)}$$

$$= \frac{(1 - 股利支付率) * ROE}{1 - [(1 - 股利支付率) * ROE]}$$

(17A.1)

股利支付率 = 股利/净利润

### 方法 2：可持续增长率：仅考虑内部资金来源

ROE = 净利润/总权益

ROE = (净利润/资产) × (资产/权益)

ROE = (净利润/销售额) × (销售额/资产) × (资产/权益)

SGR = (净利润/销售额) × (留存收益率) × (销售额/资产) × (资产/权益)

$$= ROE \times (1 - 股利支付率)$$

(17A.2)

### 示例：

根据强生公司（JNJ）2019 财年的财务报表数据，我们估算得出

ROE = 净利润/总权益 = 15,119/59,471 = 0.2542

股利支付率 = 股利/净利润 = 9,917/15,119 = 0.6559

根据方法 1，SGR = (1 − 0.6559) * 0.2542 / 1 − [(1 − 0.6559) * 0.2542] = 0.0959

根据方法 2，SGR = 0.2542 * (1–0.6559) = 0.0875

### 方法 1 与方法 2 的区别

从技术上讲，由于 $ROE \times (1-D)$ 是 $\frac{ROE \times (1-D)}{1-ROE \times (1-D)}$ 的分子，且 $1 > [1-ROE \times (1-D)] \geq 0$，很容易证明 $\frac{ROE \times (1-D)}{1-ROE \times (1-D)} \geq ROE \times (1-D)$。

此外，我们可以将 $\frac{ROE \times (1-D)}{1-ROE \times (1-D)}$ 转换为 $\frac{留存收益}{权益-留存收益}$，并将 $ROE \times (1-D)$ 转换为 $\frac{留存收益}{权益}$。

显而易见，由于 $权益 - 留存收益 \leq 权益$，因此 $\frac{留存收益}{权益-留存收益} \geq \frac{留存收益}{权益}$。

如果我们使用年末的权益价值，那么在无外部融资的条件下，（权益 – 留存收益）可以解释为年初的权益价值。

因此，方法 1 得出的 SGR 通常大于方法 2 得出的 SGR。数值结果 0.0959 > 0.0875 证实了这一点。

## 如何使用 Excel 通过两种方法计算 SGR

首先，我们通过输入“= B21/B20”来计算股利支付率。我们通过输入“= ((1 – B26)*H28)/(1 – ((1 – B26)*H28))”来计算方法 1 的 SGR，得到 0.0958558；通过输入“= H28* (1 – B26)”来计算方法 2 的 SGR，得到 0.087471204。下图展示了计算过程。

## 附录 17.3：如何使用 Excel 计算 DOL、DFL 和 DCL

在本附录中，我们首先根据弹性定义来定义 DOL、DFL 和 DCL，然后展示如何使用 Excel 程序根据财务报表数据计算这三个变量。在第 11 章中，我们将从理论和实证角度更详细地讨论这三个变量。

如何使用 Excel 程序根据财务报表数据计算这三个变量。

1.  经营杠杆系数的定义是：

> $$DOL = \frac{EBIT\ 的\ 变化\ 百分比}{销售额\ 的\ 变化\ 百分比}$$ (17.12)

要计算经营杠杆系数，我们首先通过输入“(B4 – C4)/C4”来计算 EBIT 的变化百分比。然后，通过输入“(B3 – C3)/C3”来计算销售额的变化百分比。将它们组合起来，我们输入“= ((B4 – C4)/C4)/((B3 – C3)/C3)”得到 DOL = –6.3626。

3.  综合杠杆系数的定义是

$DCL = \frac{EPS\ 的\ 变化\ 百分比}{EBIT\ 的\ 变化\ 百分比} * \frac{EBIT\ 的\ 变化\ 百分比}{销售额\ 的\ 变化\ 百分比} = \frac{EPS\ 的\ 变化\ 百分比}{销售额\ 的\ 变化\ 百分比}$ (17.14)

2.  财务杠杆系数的定义是：

$DFL = \frac{EPS\ 的\ 变化\ 百分比}{EBIT\ 的\ 变化\ 百分比}$ (17.13)

要计算综合杠杆系数，我们首先通过输入“(B7 – C7)/C7”来计算 EPS 的变化百分比。然后，通过输入“(B3 – C3)/C3”来计算销售额的变化百分比。将它们组合起来，我们输入“= ((B7 – C7)/C7)/((B3 – C3)/C3)”得到 DFL = –1.986。或者，我们也可以输入“= B10*B11”得到相同的结果，因为 DCL = DFL*DOL = –1.986。

要计算经营杠杆系数，我们首先通过输入“= B5/B6”来计算 EPS（净利润/总股数）。然后，我们通过输入“(B7 – C7)/C7”来计算 EPS 的变化百分比。接着，通过输入“(B4 – C4)/C4”来计算 EBIT 的变化百分比。将它们组合起来，我们输入“= ((B7 – C7)/C7)/((B4 – C4)/C4)”得到 DFL = 0.312132932。

## 问题与习题

- 1. 定义以下术语：
  - a. 实际市场与金融市场
  - b. M₁ 和 M₂
  - c. 领先经济指标
  - d. NYSE、AMEX 和 OTC
  - e. 一级股票市场与二级股票市场
  - f. 债券市场
  - g. 期权和期货市场
- 2. 简要讨论流动性、资产管理、资本结构、盈利能力和市场价值比率的定义。通过分析表 17.6 中列出的通用汽车公司 1984 年和 1985 年的财务比率信息，我们可以了解到什么？
- 3. 讨论线性与非线性盈亏平衡分析的主要区别。
- 4. ABC 公司的财务记录如下：
  - 销售商品数量 = 10,000
  - 单位销售价格 = $20
  - 单位销售变动成本 = $10
  - 固定成本总额 = $50,000
  - 公司税率 = 50%
    - a. 计算税后净营业利润（EAIT）。
    - b. 盈亏平衡数量是多少？
    - c. 经营杠杆系数（DOL）是多少？
    - d. ABC 公司是否应该生产更多以获得更大利润？
- 5. ABC 公司对明年的预测如下：

|             | 概率 | 数量 | 价格 | 单位变动成本 | 公司税率 |
|-------------|-------------|----------|-------|--------------------|--------------------|
| 状态 1     | 0.3         | 1,000    | $10   | $5                 | .5                 |
| 状态 2     | 0.4         | 2,000    | $20   | $10                | .5                 |
| 状态 3     | 0.3         | 3,000    | $30   | $15                | .5                 |

此外，我们还知道固定成本为 $15,000。明年的预期税后净营业利润（EAIT）是多少？

- 6. 用一个例子讨论四种备选的折旧方法。
- 7. XYX 公司目前生产一种产品，售价为每单位 $330。该公司的固定成本为每年 $80,000；变动成本为每单位 $210。一位销售员提出向公司出售一台新设备，这将使固定成本增加到 $100,000。销售员声称，如果公司购买设备并提高价格（假设变动成本保持不变），公司的盈亏平衡销售数量将不会改变。
  - a. 找出公司当前的盈亏平衡销售数量水平。
  - b. 如果购买设备，找出公司的新价格，并证明盈亏平衡水平没有改变。
- 8. 考虑以下公司的财务数据：
  - 销售额 = $500,000
  - 数量 = 25,000
  - 变动成本 = $300,000
  - 固定成本 = $50,000
    - a. 计算上述产出数量下的经营杠杆系数（DOL）。
    - b. 找出盈亏平衡数量和销售水平。
- 9. 根据以下公司和行业标准比率，找出该公司存在的问题：

| 比率                   | 公司 | 行业 |
|-------------------------|------|----------|
| 总资产利用率 | 2.0  | 3.5      |
| 平均收账期| 45 天 | 46 天 |
| 存货周转率      | 6 次 | 6 次 |
| 固定资产利用率 | 4.5  | 7.0      |

- 10. 消费家居产品制造商 Wallace 公司的财务比率及其行业标准如下：

| 比率                   | 公司      | 公司      | 公司      | 行业 |
|-------------------------|-----------|-----------|-----------|----------|
|                         | 1986      | 1987      | 1988      |          |
| 流动比率           | 1.44      | 1.31      | 1.47      | 1.2      |
| 速动比率             | .66       | .62       | .65       | .63      |
| 平均收账期| 33 天  | 37 天   | 32 天   | 34 天  |
| 存货周转率      | 7.86      | 7.62      | 7.72      | 7.6      |
| 固定资产周转率    | 2.60      | 2.44      | 2.56      | 2.8      |
| 总资产利用率 | 1.24      | 1.18      | 1.40      | 1.20     |
| 债务与总权益比    | 1.24      | 1.14      | .84       | 1.00     |
| 债务与总资产比    | .56       | .54       | .46       | .50      |
| 利息保障倍数   | 2.75      | 5.57      | 7.08      | 5.00     |
| 总资产回报率  | .02       | .06       | .07       | .06      |
| 权益回报率        | .06       | .12       | .12       | .13      |
| 销售净利率       | .02       | .05       | .05       | .05      |

分析 Wallace 公司三年期间在以下每个类别的比率：

  - a. 流动性
  - b. 资产利用率
  - c. 财务杠杆
  - d. 盈利能力
- 11. 以下是 Nelson Manufacturing 的资产负债表和损益表：# Nelson 公司 1988年12月31日 资产负债表

## 资产

| 现金及有价证券 | $125,000 |
|----------------|----------|
| 应收账款       | 239,000  |
| 存货           | 225,000  |
| 预付费用       | 11,000   |
| **流动资产合计** | **$600,000** |
| 固定资产（净值） | 40,000   |
| **资产总计**   | **$1,000,000** |

## 负债与股东权益

| 应付账款                     | $62,000  |
|------------------------------|----------|
| 应计费用                     | 188,000  |
| 一年内到期的长期债务         | 8,000    |
| **流动负债合计**             | **$258,000** |
| 长期债务                     | 221,000  |
| **负债合计**                 | **$479,000** |
| **股东权益**                 |          |
| 优先股                       | 5,000    |
| 普通股（面值）               | 175,000  |
| 留存收益                     | 341,000  |
| **股东权益合计**             | **$521,000** |
| **负债与股东权益总计**       | **$1,000,000** |

## Nelson 公司 1988年度利润表

| 净销售额                     | $800,000 |
|------------------------------|----------|
| 减：销售成本                 | 381,600  |
| 销售、一般及管理费用         | 216,800  |
| 利息费用                     | 20,000   |
| **税前利润**                 | **$181,200** |
| 减：所得税（40%）            | 72,480   |
| **净利润**                   | **$108,720** |

a. 计算 Nelson 公司的以下比率。

| 比率                         | Nelson | 行业平均 |
|------------------------------|--------|----------|
| (1) 流动比率                 |        | 3.40     |
| (2) 速动比率                 |        | 2.43     |
| (3) 平均收账期               |        | 88.65    |
| (4) 存货周转率               |        | 6.46     |
| (5) 固定资产周转率           |        | 4.41     |
| (6) 总资产周转率             |        | 1.12     |
| (7) 负债与权益比率           |        | 0.34     |
| (8) 负债与资产比率           |        | 0.525    |
| (9) 利息保障倍数             |        | 12.00    |
| (10) 总资产收益率            |        | 0.12     |
| (11) 权益收益率              |        | 0.18     |
| (12) 销售净利率              |        | 0.12     |

b. 相对于行业标准，指出 Nelson 公司的优势和劣势。

## 参考文献

- 强生公司 2016、2017、2018 和 2019 年年度报告。
- Lee, C. F. & John Lee. *Financial Analysis and Planning: Theory and Application* (Singapore: World Scientific, 2017).

## 货币时间价值的确定及其应用

### 18.1 引言

现值、折现和复利的概念在大多数类型的财务分析中被频繁使用。本章讨论货币时间价值的概念以及使用各种形式现值模型的机制。这些思想为贯穿全书的内容奠定了基础。

本章的前两节介绍了现值模型的基本概念。第 18.2 节讨论现值的基本概念，第 18.3 节讨论净现值规则的基础。第 18.4 节涵盖复利和折现过程。第 18.5 节涵盖现值表和终值表的使用，第 18.6 节讨论现值作为财务管理决策的基本工具，第 18.7 节讨论净现值和内部收益率。最后，第 18.8 节提供了本章摘要。附录 18A 给出了关于通货膨胀与公司价值的三个假设，附录 18B 讨论了账面价值、重置成本和托宾 q 值，附录 18C 讨论了连续复利，附录 18D 讨论了 Excel 在计算货币时间价值中的应用，附录 18E 提供了四张货币时间价值表。

### 18.2 现值的基本概念

假设我们提出给你两个选择：今天给你 1,000 美元，或者一年后给你 1,000 美元；你会选择哪一个？你肯定会选择前者！即使你处于没有迫切未满足需求的幸福状态，你也可以今天投资 1,000 美元，并在一年后无风险地获得超过 1,000 美元的金额。例如，你可以购买一年后到期的政府证券。假设此类证券的年利率为 8%，那么今天的 1,000 美元在一年后将价值 1,080 美元。

这个简单的例子说明了一个推动我们本章分析的重要事实。简而言之，今天的一美元比未来某个时间的一美元更值钱。这有两个基本原因：（1）人性如此，即时满足比未来某个时间的满足价值更高；（2）通货膨胀会侵蚀个人美元的购买力，持有现金的时间越长，侵蚀越严重。因此，我们说货币具有*时间价值*。时间价值反映在人们为在不同时间点使用货币的权利而赚取或支付的利率上。即使没有通货膨胀，只要货币有支付正利率的替代用途，它就具有时间价值。当作者与出版商签订合同时，合同的一个重要部分涉及向作者支付预付版税。当书出版且版税到期时，预付款金额会从版税中扣除。然而，由于偏好尽早拿到钱而不是晚拿，在其他条件相同的情况下，作者会争取尽可能大的预付款。当然，出版商则相反，他们倾向于将预付给作者的款项保持在尽可能低的水平。

我们更愿意今天拿到 1,000 美元而不是未来拿到，是因为利率为正。为什么贷款要支付利息？即使没有通货膨胀，也有两个相关的理论依据。它们是*流动性偏好*理论和*时间偏好*理论。流动性偏好理论认为，理性的人更偏好流动性较高的资产，而不是流动性较低的资产。由于现金是所有资产中流动性最强的，我们可以将利息支付视为对贷款人牺牲部分流动性的补偿。时间偏好理论认为，人们偏好当前消费，而不是未来相同实际水平的消费，只有期望通过利息支付实现更高的未来消费水平时，才会牺牲当前消费。贷款人将利息视为一种支付，用以诱导消费者在一定时期内放弃对其资金的当前使用权。

### 18.3 净现值规则的基础

我们从一个简单的例子开始研究确定现值的程序。假设一个人或一家公司有机会今天投资 C₀ 美元于一个项目，该项目将在一年后产生 C₁ 美元的回报。进一步假设无风险年利率（以百分比表示）为 *r*。为了评估这项投资，我们需要知道未来 C₁ 美元回报的现值。通常，今天以利率 *r* 投资每一美元，我们将在一年后收到一笔金额：

*每美元的终值* = (1 + *r*)

项 (1 + *r*) 在金融学中是一个足够重要的变量，值得拥有自己的名称。它被称为*财富相对数*，是所有现值公式的一部分。回到我们的讨论，一年后收到的一美元的现值如下：

*每美元的现值* = $\frac{1}{1+r}$

因此，未来收到的 C₁ 美元的现值为：

$PV = \frac{C_1}{1+r}$

在评估我们提议的投资时，必须将回报的现值与投资金额进行比较。这两个量之间的差额称为投资的*净现值*。为了符号方便，我们将写为：

$C_0 = -cost$

因此，C₀ 为负数，代表今天的“成本”。那么，净现值就是今天的“成本”与未来回报现值之和；即：

$NPV = C_0 + \frac{C_1}{1+r}$

只要这个值为正，这项投资就值得进行。

再举一个例子，假设今天有人给你一个机会投资 1,000 美元，保证一年后回报 1,100 美元，无风险利率为 8%。那么，在我们的符号中，C₀ = -1,000；C₁ = 1,100；*r* = .08。1,100 美元回报的现值为：

$\frac{C_1}{1+r} = \frac{1,100}{1.08} = \$1,018.52$

这里我们再次四舍五入到最近的分。因此，需要以 8% 的利率投资 1,018.52 美元才能在一年后获得 1,100 美元。因此，我们投资机会的净现值为：

$NPV = C_0 + \frac{C_1}{1+r}$
$= -1,000 + 1,018.52 = \$18.52$

那么，向你提供这个投资机会就相当于你的当前财富增加了 18.52 美元。

这个例子相当局限，因为它假设所有投资回报都恰好在一年内实现。在下一节中，我们将看到如何将这种情况推广，以允许回报在一段时间内分散实现的可能性。

## 18.4 复利与贴现过程

本节我们将对现值的分析进行扩展，以考虑对一系列现金流的估值。我们将讨论两种情况。第一种情况是在未来某个指定时间收到一笔款项；第二种情况是收到一系列年度付款。针对每种情况，我们都会探讨未来值和现值。

### 18.4.1 单笔付款情形——未来值

假设今天投资1美元，投资期限为$t$年，年无风险利率为$r_t$，利息按年复利计算。在$t$年末，将收回多少钱？我们可以通过逐年计算来找到答案。第一年末，增加利息$r_1$，总额达到$\$(1 + r_1)$。由于利息是复利计算的，第二年的利息是基于整个金额计算的，因此第二年末支付的利息为$r_2(1 + r_1)$。因此，第二年末的总金额为：

$$\text{两年后每美元的未来值} = (1 + r_1) + r_2(1 + r_1) = 1 + r_1 + r_2 + r_1r_2$$

换言之，两年的未来值包含四个部分：初始本金$1；第一年的本金利息$r_1$；第二年的本金利息$r_2$；以及复利利息$r_1r_2$。如果利率是恒定的——即$r_1 = r_2 = r_t$——那么复利项$r_1r_2$可以写为$r_t^2$。这假设了利率的期限结构是平坦的。按此方式继续，第三年末支付的利息为$r_3(1 + r_t)^2$，因此：

$$\text{三年后每美元的未来值} = (1 + r_t)^2 + r_3(1 + r_t)^2 = 1 + r_1 + r_2 + r_3 + r_1r_2 + r_1r_3 + r_2r_3 + r_1r_2r_3 = (1 + r_t)^3$$

换言之，三年的未来值包含八项：初始本金；三年每年的本金利息，共三项：$r_1, r_2, r_3$；利息的利息，共三项：$r_1r_2, r_1r_3, r_2r_3$；以及第一年和第二年复利利息在第三年产生的利息一项：$r_1r_2r_3$。同样，如果$r_1 = r_2 = r_3 = r_t$，所有这些都可以简化为$(1 + r_t)^3$。有趣的是，随着$t$增加，$r_t$项线性增长，而复利项呈几何级数增长。也就是说，每年只有一项年度利息支付，但对于复利项，当$t = 4$时有16个复利项，当$t = 5$时则有32个复利项。这种利息上的利息复利是投资者需要理解的一个重要概念。价值的巨大增长并非源于年度利息，而是源于利息的再投资。一般推理过程应当是清晰的。经过$t$年后（其中$t$是任意正整数），我们有：

$$\text{每美元的未来值} = (1 + r_t)^t \quad (18.1)$$

举例说明，假设投资1,000美元，年利率为8%，利息按年复利计算，投资期限为五年。在该期限结束时，将收到的总金额（美元）为：

$$1,000(1 + .08)^5 = 1,000(1.08)^5 = 1,469.33$$

总计469.33美元的利息由400美元的年度利息（每年80美元 $\times$ 5年）和69.33美元的复利组成。如果$t = 64$年，未来值为137,759.11美元，由5,120美元的年度利息（每年80美元 $\times$ 64）和131,639.11美元的复利组成。

### 18.4.2 连续复利

将公式(18.1)调整为复利间隔小于一年的情况并不困难。只需在上述讨论中，将单词 *year*（年）替换为单词 *period*（期间）以及复利间隔即可。例如，假设利息每半年复利一次，年利率为8%。这意味着每半年结束时，需在余额中增加4%。同样假设投资1,000美元，期限为五年。由于这相当于十个半年期，将收到的总金额（美元）为：

$$1,000(1 + .04)^{10} = 1,000(1.04)^{10} = 1,480.24$$

额外的10.91美元（$480.24–$469.33）源于复利效应在发生十次时比发生五次时更强。

极端情况是利息连续复利。（这在附录3C中有更详细的讨论。）如果利息以年利率$r_t$连续复利，则$t$年后每美元将收到的总金额为：

$$\text{每美元的未来值} = e^{r_t} \quad (18.2)$$

其中$e = 2.71828 \dots$是一个常数。如果投资1,000美元，年利率8%，利息连续复利五年，期末回报将是：

$$1,000e^{5(.08)} = 1,000e^{.4} = \$1,491.80$$

许多投资机会提供每日复利。我们提出的连续复利公式为每日复利提供了一个良好的近似。

### 18.4.3 单笔付款情形——现值

由于许多投资在未来多年产生回报，评估未来付款的现值很重要。假设一笔付款将在\(t\)年后收到，且期限为\(t\)年的年无风险利率为\(r_t\)。在公式(18.1)中，我们看到\(t\)年末的未来值是每美元\((1 + r_t)^t\)。相反地，可以得出，在\(t\)年末收到的一美元的现值为：

\[\text{每美元的现值} = \frac{1}{(1+r_t)^t} \tag{18.3}\]

例如，假设将在四年后收到1,000美元。在年利率8%的情况下，这笔未来收款的现值为：

\[1,000 \times \frac{1}{(1+.08)^4} = \frac{1,000}{(1.08)^4} = \$735.03\]

更一般地，我们可以考虑一系列年度收款，这些收款可能为正或负。假设我们将（以美元计）现在收到\(C_0\)，一年后收到\(C_1\)，两年后收到\(C_2\)，依此类推，最后在第\(N\)年收到\(C_N\)。同样，令\(r_t\)表示期限为\(t\)年的年利率。为找到这一系列收款的净现值，只需将各项现值相加，得到：

\[NPV = C_0 + \frac{C_1}{(1+r_1)^1} + \frac{C_2}{(1+r_2)^2} + \dots + \frac{C_N}{(1+r_N)^N} \tag{18.4}\]

\[NPV = \sum_{t=0}^{N} \frac{C_t}{(1+r_t)^t}\]

通常，利率\(r_t\)取决于期限\(t\)。当假设每个期限利率恒定为\(r\)时，净现值公式（公式18.4）简化为：

\[NPV = \sum_{t=0}^{N} \frac{C_t}{(1+r)^t} \tag{18.5}\]

**示例 18.1** 一家公司必须在两个项目之间做出选择。每个项目都需要立即投资，并且下一年将产生进一步成本。这些项目的回报将分散在四年期间。下表显示了涉及的金额（美元）。

|           |             | 第0年 | 第1年 | 第2年 | 第3年 | 第4年 |
|-----------|-------------|--------|--------|--------|--------|--------|
| 项目A | 成本       | 80,000 | 20,000 | 0      | 0      | 0      |
|           | 回报     | 0      | 20,000 | 30,000 | 50,000 | 50,000 |
| 项目B | 成本       | 50,000 | 50,000 | 0      | 0      | 0      |
|           | 回报     | 0      | 40,000 | 60,000 | 30,000 | 10,000 |

乍看之下，这些数据可能暗示项目A的总回报比总成本高出50,000美元，而项目B的这一数字仅为40,000美元，从而倾向于项目A。然而，这忽略了回报的时间点。假设四年的年利率为8%，我们可以计算每个项目净收款的现值如下：

|           |             | 第0年  | 第1年  | 第2年 | 第3年 | 第4年 |
|-----------|-------------|---------|---------|--------|--------|--------|
| 项目A | 净回报 | -80,000 | 0       | 30,000 | 50,000 | 50,000 |
|           | 现值 | -80,000 | 0       | 25,720 | 39,692 | 36,751 |
| 项目B | 净回报 | -50,000 | -10,000 | 60,000 | 30,000 | 10,000 |
|           | 现值 | -50,000 | -9,259  | 51,440 | 23,815 | 7,350  |

在评估项目时，必须比较的是现值总和。对于项目A，将\(r = .08\)代入公式18.5：

\[NPV = -80,000 + \frac{0}{(1.08)^1} + \frac{30,000}{(1.08)^2} + \frac{50,000}{(1.08)^3} + \frac{50,000}{(1.08)^4}\]
\[= -80,000 + 0 + 25,720 + 39,692 + 36,751\]
\[= \$22,163\]

类似地，对于项目B：

\[NPV = -50,000 - \frac{10,000}{(1.08)^1} + \frac{60,000}{(1.08)^2} + \frac{30,000}{(1.08)^3} + \frac{10,000}{(1.08)^4}\]
\[= -50,000 - 9,259 + 51,440 + 23,815 + 7,350\]
\[= \$23,346\]

结果发现，如果未来回报以8%的年利率贴现，项目B的净现值高于项目A。因此，项目B更优，因为它在早期年份提供了更大的现金流，这使得公司有更多机会对资金进行再投资，从而为公司增加更大的价值。

## 18.4.4 年金案例——现值

*年金*是一种特殊的收入流形式，指在一段时期内定期收到等额付款。年金的常见例子是房屋抵押贷款和分期信用贷款的付款。

假设在接下来的$n$个时间段（例如，月份、季度或年份）的期末，将收到$C$美元。进一步假设，无论期限如何，每个时间段的利率固定为$r$。那么，在第一个期末收到的付款的现值是$C/(1+r)$，下一笔付款的现值是$C/(1+r)^2$，依此类推。因此，$N$期年金的现值为

$$PV = \frac{C}{(1+r)^1} + \frac{C}{(1+r)^2} + \dots + \frac{C}{(1+r)^n} = \sum_{t=1}^{N} \frac{C_t}{(1+r)^t}$$

事实上，可以证明$^1$该表达式简化为

$$PV = C \left[ \frac{1}{r} - \frac{1}{r(1+r)^N} \right] \quad (18.6)$$

假设在接下来的十年中，每年将收到1,000美元的年金。总金额为10,000美元，但由于收款期限很长，我们会预期其现值要小得多。假设年利率为8%，我们可以通过使用公式4.6来计算该年金的现值

$$\$1,000 \left[ \frac{1}{.08} - \frac{1}{.08(1.08)^{10}} \right] = \$6,710$$

因此，该年金的价值与立即支付6,710美元现金相同。

## 永续年金

年金的一种极端类型是*永续年金*，其付款将永远持续。某些英国政府债券，称为“consol”，就是永续年金。本金无需偿还，但每年向债券持有人支付固定利息。为了找到永续年金的现值，我们只需要让期限——年金情况下的$N$——无限增长。因此，公式18.6右边方括号中的第二项变为零，所以当每个时期的利率为$r$时，每期支付$C$美元的永续年金的现值为

$$PV = \frac{C}{r}$$

例如，给定8%的年利率，每年1,000美元永续年金的现值为

$$\frac{\$1,000}{.08} = \$12,500$$

注意，这为年金可能的价值设定了上限。因此，如果年利率为8%，无论期限如何，每年1,000美元的年金付款的现值必须小于12,500美元。

## 18.4.5 年金案例——终值

对于每年$C$美元的年金，我们也可以使用公式18.7计算终值（FV）

$$FV = C(1+r)^N + C(1+r)^{N-1} + \dots + C(1+r)^1 \quad (18.7)$$

这与前面讨论的单期值案例非常相似；公式18.7右边的每一项都与公式18.1所示的值相同。

## 18.4.6 年百分率

年百分率（APR）是借款人实际支付的有效利率。通常，贷款的名义利率与贷款人支付的实际利息金额或成本不同。这是由于使用不同的复利期所产生的差异。计算APR的主要好处是，它允许我们比较具有不同复利期的贷款或投资的利率。

《消费者信贷保护法案》（《诚实借贷法案》）于1968年颁布，旨在披露信贷条款，以便借款人能够对替代信贷来源进行有意义的比较。该法案是美联储Z条例的基石。财务费用和年百分率必须明确告知借款人。*财务费用*是借款人获得贷款时必须支付的实际美元金额。APR也必须向个人借款人解释，并且必须给出实际数字。

$^1$ 设$x = 1/(1+r)$。则
$$PV = C(x)(1+x+\dots+x^{N-1}) = C(x)\left(\frac{1-x^N}{1-x}\right)$$
$$= C * \frac{1}{1+r} * \frac{1+r}{r} \left[ 1 - \frac{1}{(1+r)^N} \right]$$
由此可得公式 (18.6)。

## 图表 18.1：利息与APR

图表18.1显示了在10%利率下，一笔为期1年、1,000美元贷款所支付的利息金额和APR，该贷款分12次等额月度偿还。

借款金额 = $1,000。
名义利率 = 每年10% 或 每月0.83%。

$$年金或每月付款额 = \frac{借款金额}{\sum_{t=1}^{N} \frac{1}{(1+\frac{r}{12})^t}} = \frac{1,000}{11.3745} = \$87.92$$

| 月份 | 付款 | 利息 | 已付本金 | 剩余未付本金 |
| :--- | :--- | :--- | :--- | :--- |
| 0 | - | - | - | $1,000 |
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
| 总计 | $1,054.99 | $54.99 | $1,000.00 | |

$$平均贷款余额 = \frac{期初余额 - 期末余额}{2} = \frac{1,000 - 0}{2} = 500$$

$$APR = \frac{利息}{平均未偿贷款} = \frac{54.99}{500} = 10.9981\%$$

从图表18.1中，我们看到支付的总利息为54.99美元，APR为10.9981%。对于所有年金安排，名义利率和APR都会不同，因为还款频率越高，APR就越高。这个计算对于评估房屋抵押贷款的个人以及通过定期贷款为资产融资的企业都很有用。

## 18.5 现值与终值表

在上一节中，我们介绍了各种现值和终值计算的公式。然而，所涉及的算术可能相当繁琐和耗时。由于经常需要现值和终值，因此已经编制了表格来简化计算任务。在使用现值表时，请注意以下几点：（1）它们不能用于$r < 0$的情况，（2）为了使用年金表，利率或折现率在一段时间内必须保持恒定，（3）表格是通过假设所有现金流都以折现率或利率进行再投资来构建的。

## 18.5.1 t期期末一美元的终值

假设现在以每期$r$的利率投资一美元，利息在每期结束时复利。公式18.1给出了t期期末一美元的终值。对于不同的利率$r$和期数$t$，该表达式的值在表1中列出，表1给出了年金的终值。附录18C中的表18.3展示了计算该终值的Excel方法。

例如，假设现在投资一美元，为期20年，年利率为10%，每年复利。表1显示，该期末的终值——即到期时将收到的金额——为6,728美元。（当然，由此可知，投资1,000美元的终值为6,728美元。）

**示例18.2** 假设你以12%的年利率存入1,000美元，为期两年。如果利息按月复利而不是按年复利，到期时你会多收到多少额外利息？

按年复利计算很简单。表18.20显示，在两年期限、12%年利率下，每美元的终值因子为$1.254。

如果利息按月复利，那么期数将是24，月利率为1%。根据表18.20，24期、月利率1%的终值因子为1.2697。因此，1,000美元的终值为$1,269.7。

因此，按月复利我们将获得的额外利息（终值的增加）为

$$\$1,269.7 - \$1,254 = \$15.7$$

## 18.5.2 连续复利下的一美元终值

利用附录表18.20中的信息，我们可以构建图表来展示复利随时间变化的效果。图18.1显示了以0%、4%、8%和12%利率投资一美元的终值随时间的变化。在0%利率下，终值始终为1美元。其他三条曲线是根据表18.20中4%、8%和12%利率列的终值绘制的。请注意，这些曲线呈现指数增长；也就是说，由于复利效应，终值的年度变化呈非线性增长。当然，利率越高，增长率越大；或者时间越长，复利效应越显著。

在图18.2中，我们比较了在10%年利率下，单利和年复利下一美元终值随时间的变化。单利通常指通过利率乘以本金来计算给定期间的利息。复利的终值列在附录表1中。在单利下，每年累积10美分，因此t年后的终值为$(1 + .10t)。请注意，虽然复利下的终值呈指数增长，但单利下的终值仅呈线性增长，因此两条曲线随时间推移而发散。

本书附录中的表18.21显示了以每期r的利率投资t期、连续复利下一美元的终值。该表中的条目根据公式18.2计算得出，该公式表明终值为e^{rt}。表18.21显示了rt特定值对应的终值。

举例说明，假设现在投资一美元，年利率为10%，连续复利，投资期限为20年。期末的终值可以从表2中读取，使用r = 0.10，t = 20，rt = 2。从表中我们发现，对应rt值为2，终值为$7.389。

利用表3中的信息，我们可以构建图表来展示现值计算中贴现过程随时间变化的效果。图18.4显示了在未来不同时间点收到的一美元的现值，贴现率为0%、4%、8%和12%。请注意，收到付款的时间越远，现值越低；利率越高，下降越陡峭。比较图18.1、18.2、18.3和18.4揭示了复利与现值之间的联系。从公式18.1和18.4中也可以清楚地看出这一点。如果今天投资的一美元在t年后的终值为K（年利率为r），那么使用相同的利率，t年后收到的K的现值为1美元。

图18.3比较了在10%年利率下，按年复利和连续复利投资一美元的终值随时间的变化。这两条曲线是根据附录表1和表2中的信息绘制的。请注意，随着时间的推移，曲线发散，反映出随着复利间隔的缩短，终值增长更快。

## 18.5.3 t期后收到的一美元的现值

假设t期后将收到一美元，利率为r，每期末复利。这笔未来收款的现值可以根据公式18.3计算。r和t不同组合的结果列在本卷末尾的附录表3中。例如，该表显示，在年利率10%、年复利条件下，20年后收到的一美元的现值为$0.149。（由此可知，在这些条件下，1,000美元的现值为149美元。）

## 示例 18.3

一家公司正在考虑一个项目，其成本和收益都延伸到未来，如下表所示（单位：美元）。

| 年份 | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 成本 | 130,000 | 70,000 | 50,000 | 0 | 0 | 0 |
| 收益 | 0 | 20,000 | 25,000 | 50,000 | 60,000 | 75,000 |
| 年份 | 6 | 7 | 8 | 9 | 10 | |
| 成本 | 0 | 0 | 0 | 0 | 0 | |
| 收益 | 75,000 | 60,000 | 50,000 | 25,000 | 20,000 | |

假设未来收益以8%的年利率贴现，求该项目的净现值。

与示例18.1一样，我们可以使用方程来解决这个问题；本例中是公式18.5。然而，我们可以直接从本书附录的表18.22中获取每美元现值数据，从而节省时间和精力。将这些数据乘以相应的净收益，然后求和，即可得到净现值

```
NPV = -130,000 - (50,000)(.9259) - (25,000)(.8573)
    + (50,000)(.7938) + (60,000)(.7350) + (75,000)(.6806)
    + (75,000)(.6302) + (60,000)(.5835) + (50,000)(.5403)
    + (25,000)(.5002) + (20,000)(0.4632)
    = $68,163.06
```

## 18.5.4 每期一美元年金的现值

假设在接下来的N期期末每期将收到一美元。如果每期利率为r，则该年金的现值通过在公式18.6中令C = 1获得。这些现值在本书附录的表18.23中针对不同利率进行了列表。例如，在6%的年利率下，每年1美元、持续20年的现值为$11.470。（由此可知，每年1,000美元年金的现值为11,470美元。）

## 18.6 为什么现值是财务管理决策的基本工具

我们关于现值的讨论中一个不切实际的特点是假设投资未来收益的货币金额是确定已知的。然而，在大多数管理决策问题中，虽然可以估计未来收益，但这些估计不会与实际结果完全相等。因此，在实践中，有必要考虑一些风险因素。为此，我们使用r来贴现未来收益，这里的r不是无风险利率，而是某种同等风险的证券或投资的利率。原则上，经过这种修正，财务经理可以计算任何风险项目的净现值。本节的目的是说明此类现值计算是财务管理决策过程中的重要基本工具。

将风险纳入分析的另一种方法是通过确定性等价。假设一个项目明年将产生估计10,000美元的收益，但存在一些风险，因此这个结果不是确定的。通常，投资者会厌恶风险，因此会更喜欢另一个确定能实现10,000美元的替代项目。然而，其他投资者可能更喜欢风险项目，其确定回报略低于10,000美元，他们愿意承担一些风险以期望获得更高的回报。例如，原始项目可能被视为等同于一个确定回报为9,000美元的项目。然后，我们可以通过以无风险利率贴现确定性等价回报来评估该项目。

### 18.6.1 以股东利益为导向进行管理

考虑一位代表公司股东做出投资决策的公司经理所面临的困境。由于股东并非同质群体，经理面临着满足各种品味和偏好的问题。具体来说：

- 股东的消费时间偏好并不统一。有些人偏好相对较高的当前消费水平，而另一些人则偏好较少的当前消费，以在未来获得更高的消费水平。
- 股东对风险回报权衡的态度不同。有些人比其他人更愿意接受一定的风险，以期获得更高的潜在回报。

即使经理能够获得关于个别股东各种品味和偏好的准确信息，为所有人的利益做出决策的问题似乎也很艰巨。幸运的是，欧文·费雪在1930年提出了一个简单的解决方案。本质上，费雪证明，在某些假设下，无论股东的品味和偏好如何，最优的管理策略都是最大化公司的净现值。

举例说明，假设某位特定股东当前现金流为50,000美元，明年未来现金流为64,800美元。² 这位股东可以计划今年消费50,000美元，明年消费64,800美元。然而，这不是利用这些资源可以实现的唯一消费模式。

我们分析的核心假设是能够进入资本市场，在那里可以借出现金，或者投资者可以凭借未来现金收入借款。这使我们的股东今年可以消费多于或少于50,000美元，这会影响明年的消费水平。此外，投资者不受无风险市场工具的限制，可以自由选择风险更高、预期回报更高的证券。为了使我们的结论成立，我们需要假设资本市场是完全竞争的；即：

1. 市场准入是开放和自由的，证券易于交易。
2. 没有任何个人或团体通过串通行动拥有足够的市场力量，以至于其行为能显著影响市场价格。
3. 所有关于证券价格和风险的相关信息都易于获取，且对所有人免费。

当然，这些假设是对现实的理想化。然而，它们与现实足够接近，使得我们的分析是恰当的。

现在，在考虑我们个人投资者可用的消费模式时，我们将假设以无风险利率借款或贷款，为说明起见，该利率为8%。投资者可能更愿意承担一定水平的风险，资本市场交易允许这样做，对于这样的投资者，本例可以用确定性等价金额来推演。

让我们首先计算该投资者现金流的现值和终值。在8%的利率下，现值为

```
PV = 50,000 + \frac{64,800}{1.08}
= 50,000 + 60,000
= $110,000
```

这位投资者可以通过以8%的利率借款60,000美元，今年消费110,000美元，明年不消费。明年所有的收入都将用于偿还这笔贷款。现金流的明年终值为

```
FV = (50,000)(1.08) + 64,800
= 54,000 + 64,800
= $118,800
```

由此可知，我们投资者的另一个选择是今年不消费，明年消费118,800美元。这可以通过将今年的所有现金流以8%的利率投资来实现。

我们的结果如图18.5所示，该图代表了可能的两期消费水平。这些水平是通过将当前消费绘制在横轴上，未来消费绘制在纵轴上找到的；曲线上的一个点代表当前和未来消费水平的特定组合。因此，我们的两个极端情况是(0; 118,800)和(110,000; 0)。

在这两个极端之间，存在许多可能的组合。如果投资者只想消费30,000美元的

---
² 将我们的分析限制在两期是为了便于图形说明。然而，即使去掉这个限制，也会得出相同的结论。

当前年份的现金流量，剩余的$20,000可以按8%的利率投资，明年产生$21,600的收益。将其加到明年的现金流量中，未来消费总额将达到$86,400。

相反，可以通过以8%的利率借贷$20,000，从而在今年消费$70,000。这需要明年偿还$21,600，届时将剩下$43,200可用于消费（表18.1）。

到目前为止讨论的消费可能性列于表18.1中，并绘制在图18.5中。但这些并不是全部的可能性。请注意，这五个点都位于同一条直线上。原因是，在8%的年利率下，每$1的当前消费可以换取明年$1.08的消费，反之亦然；因此，图18.5中直线上的任何一对消费水平组合都是可能的。图18.5中消费权衡线的斜率为$-(1 + r)$，即$-1.08$。

除了本节讨论的时间偏好外，正利率也表明了部分投资者的流动性偏好。凯恩斯（1936）给出了个人需要现金的三个理由：（1）支付账款（交易余额），（2）防范不确定的不利未来事件（预防性余额），以及（3）出于投机原因（例如，如果预期未来利率上升，最好今天保持流动性以利用未来更高的利率）。持有现金的每一种理由都使个人更倾向于保持流动性。必须提供正利率形式的激励，才能诱导这些个人放弃部分流动性。

对于公司而言，现金和营运资本的管理是一项重要的财务职能，需要考虑这些因素。

## 18.6.2 生产性投资

到目前为止，我们假设投资者的唯一机会存在于资本市场。假设存在生产性投资机会，以确定性等价术语计，其回报率可能超过每年8%。现在投资的每一美元，如果一年后产生的回报超过$1.08，都将增加投资者的净现值。

**表18.1 图18.5中绘制的消费可能性（单位：美元）**

| 当前年份 | 0 | 30,000 | 50,000 | 70,000 | 110,000 |
|---|---|---|---|---|---|
| 明年 | 118,800 | 86,400 | 64,800 | 43,200 | 0 |

举例说明，假设投资者发现价值$80,000的此类机会，明年将产生$97,200的收益。（请注意，投资金额可以超过当年的现金流量，因为任何超额部分都可以在资本市场借入。）这些投资机会的净现值为

$$NPV = -80,000 + \frac{97,200}{1.08} = \$10,000$$

这些生产性投资将我们投资者的现金流现值从$110,000提高到$120,000。类似地，未来价值提高了 (1.08) (10,000) = $10,800，从$118,800增加到$129,600。

利用此类生产性机会并不影响投资者进入资本市场的能力。因此，我们的投资者可以现在消费$120,000，明年不消费；或者现在不消费，明年消费$129,600。通过将$1的当前消费交换为$1.08的未来消费，也可能实现中间消费水平的组合。

这种情况如图18.6所示，该图展示了生产性投资导致的消费可能性线的位移。与之前的位置相比，现在和未来都可能消费更多。因此，我们发现，无论消费的时间偏好如何，由于生产性投资提高了净现值，投资者的处境变得更好。也不必担心投资者对风险的态度，因为这也可以通过资本市场投资来调整。

我们现在建立了欧文·费雪的概念。将这个个人股东的现金流量视为公司现金流量的一部分，那么为了股东的利益行事，管理层的目标应该是寻求那些能最大程度提高公司净现值的生产性投资。

由此讨论可知，净现值的概念远不止提供了一种解释未来收益的便捷且合理的方式。正如我们刚刚看到的，净现值为财务经理判断一项拟议的生产性投资是否符合公司股东的最佳利益提供了基础。管理者的任务是确定该项目是否比其他竞争项目更能提高公司的净现值，而不必关注股东的个人品味和偏好。

**表18.2 NPV法和IRR法的部分输入信息**

| | | 第0年 | 第1年 | 第2年 | 第3年 | 第4年 |
|---|---|---|---|---|---|---|
| 项目A | 成本 | -$80,000 | -$20,000 | 0 | 0 | 0 |
| | 收益 | 0 | $20,000 | $30,000 | $50,000 | $50,000 |
| 项目B | 成本 | -$50,000 | -$50,000 | 0 | 0 | 0 |
| | 收益 | 0 | $40,000 | $60,000 | $30,000 | $10,000 |

## 18.7 净现值与内部收益率

> $$NPV = \sum_{t=1}^{N} \frac{CF_t}{(1+k)^t} - I \quad (18.8)$$

净现值（NPV）法和内部收益率（IRR）法都可用于进行资本预算决策。例如，对于项目A和项目B，第0年至第4年的初始支出和净现金流入如表18.2所示。在表18.2中，我们已知项目A和项目B在第0年的初始支出分别为$80,000和$50,000。在第1年，项目A和B的追加投资分别为$20,000和$50,000。项目A未来四年的净现金流入分别为$20,000、$30,000、$50,000和$50,000。项目B未来四年的净现金流入分别为$40,000、$60,000、$30,000和$10,000。

其中
- k = 适当的折现率。
- CFt = t时期的净现金流量（正或负），
- I = 初始支出，
- N = 项目寿命。

使用Excel函数，我们可以计算项目A和项目B的NPV。我们也可以使用上面的示例使用Excel NPV函数进行计算。NPV是一个函数，用于使用折现率和一系列未来支出（负值）及收入（正值）来计算投资的净现值。单元格H10中的NPV函数等于

项目的净现值是通过将项目的现金流以适当的资本成本折现至现值来计算的。用于计算NPV的公式定义如下：

```
= NPV(C2, D10 : G10) + C10
```

根据图18.7中的NPV函数，NPV计算结果显示在图18.8中。

图18.7 NPV法的Excel计算函数

图18.8 NPV法的Excel计算结果

内部收益率（IRR，r）是使项目折现现金流与投资相等的折现率。因此，必须通过迭代求解方程（18.9）中的r

$$ \sum_{t=1}^{N} \frac{CF_t}{(1+r)^t} = I \quad (18.9) $$

其中
- **CFt** = t时期的净现金流量（正或负），
- **I** = 初始投资，
- **N** = 项目寿命。
- **r** = 内部收益率。

此外，我们可以使用Excel函数IRR来计算内部收益率。IRR是一个函数，用于计算内部收益率，即由定期发生的支出（负值）和收入（正值）组成的投资所获得的收益率。单元格I10中的IRR函数为

```
= IRR(C10 : G10)
```

根据图18.7中的IRR函数，以Excel计算形式表示的IRR结果显示在图18.9中。

## 18.8 总结

在本章中，我们介绍了未来收益现值的概念。对于在t年后以年利率rt收到的每一美元，其现值为

$$ PV = \frac{1}{(1+r_t)^t} $$

原理是在利率$r_t$下，现值是现在需要存入的金额，以便在t年后收到一美元。

利用现值的概念，我们可以评估一项将在未来获得回报的投资。将$C_0$、$C_1$、$C_2$、... $C_n$表示为当前及未来年份的美元回报，$r_t$表示t年期年利率，则净现值为

$$ NPV = \sum_{t=0}^{N} \frac{C_t}{(1+r_t)^t} $$

我们已经看到，净现值是财务管理决策的基本工具。在相当合理的假设下，由于股东可以进入资本市场，那么为了现有股东的利益，管理层的目标应该是最大化公司的净现值。

## 附录 18A

### 关于通货膨胀与公司价值的三个假设

本章开头我们提出了一个问题：你是更愿意今天收到$1,000，还是一年后收到$1,000。选择第一个选项的原因之一是，由于## 附录 18B

## 账面价值、重置成本与托宾 q 值

财务管理的目标之一应是提升公司的净现值。然而，我们尚未讨论构成公司价值的因素。

价值的会计衡量标准是公司所有资产（包括厂房、设备和存货）的总价值。通常，在公司账目中报告的是资产的账面价值。然而，这种衡量方式并不恰当，原因有二：首先，它未考虑自资产购置以来资本品价格的增长率；其次，它未考虑这些资产的经济折旧。因此，在考量公司价值时，最好采用考虑了通货膨胀和折旧的现行会计计量方法。那么，相关的会计价值衡量标准就是重置成本，即今天购买与公司当前持有资产相同年限的资产所需的成本。

然而，这种会计概念上的价值并非财务管理中所使用的概念，因为它未纳入通过利用生产性投资机会获取未来收益的潜力。如果考虑这一更广泛的定义，公司的价值不仅取决于其资产的会计价值，还取决于管理层有效利用这些资产的能力。在金融理论中，普通股、优先股和债务的相关价值概念均由金融市场决定。³

公司市场价值与其资产重置成本的比率被称为托宾 q 值，如托宾和布雷纳德（1977）所示。考察这一关系的一个原因是，如果获取新资本为公司带来的价值增加超过获取该资本的成本——即具有正的净现值——那么股东将立即从收购中受益。另一方面，如果新增资本带来的市场价值增加低于其成本，那么将资金作为股息分配给股东对股东更为有利。因此，市场价值与重置成本之间的关系在财务管理决策中至关重要。

## 附录 18C

## 连续复利与连续贴现

在本附录中，我们将展示如何从理论上推导连续复利和连续贴现。此外，我们还将给出一些例子，说明这两个过程如何应用于现实世界。

### 连续复利

在利息的一般计算中，赚取的利息加上本金为：

$$P_0 + I = P_0 \times \left(1 + \frac{r}{m}\right)^T \tag{18.10}$$

其中 $r$ = 年利率，$m$ = 每年复利期数，$T$ = 复利期数 ($m$) 乘以年数 $N$。

这里有三个变量：初始投资本金、周期利率和投资期限。如果我们假设你以 10% 的利率投资 $100，为期 1 年，你将获得：

$$P_0 + I = \$100\left(1 + \frac{.10}{1}\right)^1 = \$110$$

对于给定的利率，利息复利的频率越高，会影响上述方程中的利息和时间变量；每期利息减少，但复利期数增加。利息复利的频率越高，赚取的利息总额就越大。对于按年、半年、季度、月、周、日、小时或连续复利的利息，我们可以看到赚取的利息总额增加如下：

| 年复利 | $110 | = | $100(1 + \frac{10}{1})^1$ |
| 半年复利 | 110.25 | = | $100(1 + \frac{10}{2})^2$ |
| 季度复利 | 110.38 | = | $100(1 + \frac{10}{4})^4$ |
| 月复利 | 110.47 | = | $100(1 + \frac{10}{12})^{12}$ |
| 周复利 | 110.51 | = | $100(1 + \frac{10}{52})^{52}$ |
| 日复利 | 110.52 | = | $100(1 + \frac{10}{365})^{365}$ |
| 小时复利 | 110.52 | = | $100(1 + \frac{10}{8760})^{8760}$ |
| 连续复利 | 110.52 | = | $100(e^{1(.1)}) = 100(2.7183)^{.1}$ |

在连续复利的情况下，当 $m$ 趋于无穷大时，项 $\left(1 + \frac{r}{m}\right)^T$ 趋近于 $e^{rN}$。为了理解这一点，我们从

$$P_0 + I = P_0\left(1 + \frac{r}{m}\right)^T$$

开始，其中 $T = m(N)$，$N =$ 年数。
如果我们将 $T$ 乘以 $r/r$，我们可以将公式 18.10 重新整理如下：

$$P_0 + I = P_0 \left[1 + \frac{r}{m}\right]^{\frac{mNr}{r}} = P_0 \left[\left(1 + \frac{r}{m}\right)^{\frac{m}{r}}\right]^{Nr} \quad (18.11)$$

令 $x = m/r$，并将此值代入公式 (18.11)

$$P_0 + I = P_0 \left[\left(1 + \frac{1}{x}\right)^x\right]^{Nr} \quad (18.12)$$

项 $(1 + 1/x)^x$ 等于 $e$，因为

$$\lim_{x \to \infty} \left(1 + \frac{1}{x}\right)^x = e$$

这意味着当复利频率变为瞬时或连续时，公式 18.10 可以写为

$$P_N = P_0 + I = P_0 e^{rN} \quad (18.13)$$

图 18.10 提供了 $P = I$ 的值作为复利频率和年数函数的图表。我们可以看到，对于低利率和较短期限，各种复利方法之间的差异非常小。然而，随着 $r$ 或 $N$ 变大，差异变得显著。通常，随着 $r$ 或 $N$ 或两个变量都变大，复利频率对赚取的利息总额的影响会更大。

### 连续贴现

正如我们在本章中所看到的，计算未来值和现值之间存在关系。从计算未来值的公式 18.10 开始，我们可以重新整理以求得现值

$$P_0 = \frac{P_0 + I}{\left(1 + \frac{r}{m}\right)^T} \quad (18.14)$$

正如我们之前提到的，当 $m \to \infty$ 时，我们看到项 $(1 + r/m)^T$ 趋近于 $e^{Nr}$。重写公式 18.14

$$P_0 = \frac{P + I}{e^{Nr}} = (P_0 + I)(e^{-Nr}) \quad (18.15)$$

公式 18.15 告诉我们，未来金额 ($P + I$) 的现值 ($P_0$) 通过连续贴现因子 $e^{-Nr}$ 相关联。类似地，未来现金流年金的现值可以视为公式 18.15 在相关时间段上的积分

$$P_0 = \int_{0}^{N} F_t e^{-Nr} dt \quad (18.16)$$

其中 $F_t$ 是在 $t$ 期收到的未来现金流。实际上，$F_t$ 可以被视为连续现金流。对于大多数商业组织，更现实的假设是现金流入和流出在给定时间段内或多或少连续发生，而不是像现值离散公式那样发生在期末或期初。

![](img/2631152e20bb00adcf47c6dc0a608814_387_0.png)

³ 在下一章，我们将讨论金融工具的估值。

---

通货膨胀，$1,000 在一年后能买到的东西将比今天少。在本附录中，我们探讨通货膨胀对公司价值的可能影响。根据范霍恩和格拉斯迈尔（1972）的研究，未预期的通货膨胀通过以下三种假设影响公司：

- 1. 债务人-债权人假设。
- 2. 税收效应假设。
- 3. 营业收入假设。

*债务人-债权人假设*认为，未预期通货膨胀的影响取决于公司的净借款头寸。在高通胀时期，今天借入的固定金额将在未来以购买力较低的货币偿还。因此，虽然贷款利率反映了贷款期限内的预期通胀率，但高于预期的通胀率应导致财富从债权人向债务人转移。相反，如果通胀率低于预期，财富则从债务人向债权人转移。因此，根据债务人-债权人假设，在其他条件相同的情况下，高于预期的通胀率应提高负债较重的公司的价值。

*税收效应假设*关注通货膨胀对那些拥有折旧和存货税收屏蔽的公司的影响。由于这些屏蔽基于历史成本，其实际价值随通货膨胀而下降。因此，未预期的通货膨胀应降低拥有此类屏蔽的公司的价值。这些税收效应的规模可能确实非常高。例如，费尔德斯坦和萨默斯（1979）估计，1977年基于历史成本的折旧和存货会计的使用使公司税收负债增加了260亿美元。

原则上，一般通货膨胀的影响只有在各方被迫遵守未能预见通胀的名义合同时才会显现。因此，理论上，一般通货膨胀引起的财富转移应主要归因于上述债务人-债权人或税收效应假设。除此之外，如果所有价格同步变动，实际利润不应受到影响。然而，有强有力的经验证据表明公司盈利能力与一般通胀率之间存在负相关。一种可能的解释被称为*营业收入假设*，即高通胀率导致政府采取紧缩的财政和货币政策，进而抑制商业活动水平，从而影响利润。此外，如果投入品（如劳动力和材料）的价格比产出品的价格更快地对通胀趋势做出反应，营业收入可能会受到不利影响。从这个角度来看，我们可能会预期公司对通货膨胀的反应会有所不同，这取决于公司运营所在市场的反应速度。

范霍恩和格拉斯迈尔认为，在未预期通货膨胀对公司价值的这三种影响中，营业收入效应可能占主导地位。弗伦奇等人（1983）的研究为这一论点提供了一些支持，他们发现债务人-债权人效应和税收效应相当小。

![](img/2631152e20bb00adcf47c6dc0a608814_385_0.png)## 附录 18D：使用 Excel 计算货币时间价值

本附录中，我们将展示如何使用 Excel 计算：（i）单笔金额的终值，（ii）单笔金额的现值，（iii）普通年金的终值，以及（iv）普通年金的现值。

Pmt：每期付款额；如果省略“pmt”，则需包含下面的“pv”参数。
Pv：现值。如果省略“pv”，则假定为 0。此时应包含上面的“pmt”参数。
Type：数字 0 或 1 表示付款时间。如果付款在期末到期，Excel 将其设为 0；如果付款在期初到期，Excel 将其设为 1。

## 单笔金额的终值

假设本金为今天的 $1000，年利率为 5%。
本金的终值可按公式 $FV = PV(1+r)^n$ 计算，其中 n 是年数。
情形 1：假设只有一个周期，即 n = 1。一年后的终值将是 $1000(1 + 5\%)^1 = 1050$。
我们可以直接通过输入“=B1*(1+B2)”使用 Excel 进行计算，如表 18.3 所示。
或者，我们也可以使用 Excel 中的函数，通过输入“=FV(B2,1, ,B1,0)”来计算终值。
此函数包含五个选项。
Rate：每期利率。
Nper：付款期数。

FV 函数给出的金额与我们根据公式计算的结果相同，只是符号为负。实际上，Excel 中的 FV 函数用于计算一方应偿还给另一方的本金终值。因此，Excel 添加负号以表示需要偿还的金额，如表 18.4 所示。
情形 2：现在假设有 4 个周期。$1,000 在第 4 年末的终值将是 $1000(1+5\%)^4 = 1215.51$。
我们使用两种方法计算终值，结果相同。
首先，我们根据公式直接计算，如表 18.5 所示。
其次，我们使用 Excel 中的 FV 函数进行计算，如表 18.6 所示。

表 18.3 单期终值

![](img/2631152e20bb00adcf47c6dc0a608814_388_0.png)

## 表 18.4 使用 Excel 公式表示的单期终值

![](img/2631152e20bb00adcf47c6dc0a608814_389_0.png)

FV 函数给出的金额与我们根据公式计算的结果相同，只是符号为负。实际上，Excel 中的 FV 函数用于计算一方应偿还给另一方的本金终值。因此，Excel 添加负号以表示需要偿还的金额。

或者，我们可以使用与之前所用 FV 函数非常相似的 FV 函数。结果如表 18.8 所示。情形 2：假设一个项目将在四年后结束，并且只在最后一年末支付 $1000。年利率为 5%。现值将是 1000/(1 + 5%)^4 = 952.38。我们可以通过输入“=B1/(1+B2)^4”使用 Excel 直接计算，如表 18.9 所示。或者我们使用 Excel 中的 PV 公式，输入“=PV(B2,4,,B1,0)”，如表 18.10 所示。

## 单笔金额的现值

未来款项的现值可按 PV = FV/(1 + r)^n 计算，其中 n 是年数。情形 1：假设一个项目将在一年后结束，并在那年末支付 $1000。年利率为 5%。现值将是 1000/(1 + 5%)^1 = 952.38。我们可以通过输入“=B1/(1+B2)”使用 Excel 直接计算，如表 18.7 所示。

## 普通年金的终值

年金是在 n 个等长期间内发生的一系列固定金额的现金流。它可分为普通年金（第一次付款发生在期末）和先付年金（第一次付款发生在期初）。

## 表 18.5 多期复利值

![](img/2631152e20bb00adcf47c6dc0a608814_390_0.png)

**情形 1：普通年金的终值。**

公式为 $FV = \sum_{k=1}^{n} PMT(1+r)^{k-1}$，其中 $PMT$ 是每期付款额。

假设一个项目将在 4 年内每年年末支付你 $1,000，年利率为 5%，下图展示了该过程：

![](img/2631152e20bb00adcf47c6dc0a608814_390_1.png)

我们仍然使用两种方法来计算该普通年金的终值。首先，我们直接使用公式计算，得到终值 4310.125。结果如表 18.11 所示。

然后我们使用 Excel 中的 FV 函数计算终值，得到 4310.125。因此，两种方法给出的结果相同，如表 18.12 所示。

**情形 2：先付年金的终值。**

公式为 $FV = \sum_{k=1}^{n} PMT(1+r)^{k}$，其中 $PMT$ 是每期付款额。

假设一个项目将在 4 年内每年年初支付你 $1,000，年利率为 5%，下图展示了该过程：

![](img/2631152e20bb00adcf47c6dc0a608814_390_2.png)

首先，我们直接使用公式计算，得到终值 4525.631。结果如表 18.13 所示。

然后我们使用 Excel 中的 FV 函数计算终值，得到 4525.63。计算先付年金与计算普通年金的唯一区别在于，是在 FV 函数的“type”参数中选择“1”而不是选择“0”。两种方法给出的结果相同，如表 18.14 所示。

| A | B | C | D | E | F | G | H | I | J | K | L |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **本金** | 1000 | | | | | | | | | | |
| **利率** | 5% | | | | | | | | | | |
| | | | | | | | | | | | |
| `=FV(B2,4,,B1,0)` | | | | | | | | | | | |
| **-1215.5063** | | | | | | | | | | | |

## 普通年金的现值

### 情形 1：普通年金的现值。

公式为 $PV = \sum_{k=1}^{n} PMT/(1+r)^k$，其中 $PMT$ 是每期付款额。

假设一个项目将在 4 年内每年年末支付你 $1500，年利率为 5%。

根据该公式，我们直接输入“=B1/(1+B5)^4+B2/(1+B5)^3+B3/(1+B5)^2+B4/(1+B5)^1”得到现值 5318.93，如 **表 18.15** 所示。

此外，我们可以直接使用 Excel 中的 PV 函数，得到与上面相同的金额，如 **表 18.16** 所示。

### 情形 2：先付年金的现值。

公式为 $PV = \sum_{k=0}^{n-1} PMT/(1+r)^k$，其中 $PMT$ 是每期付款额。

假设一个项目将在 4 年内每年年末支付你 $1500，年利率为 5%。

根据该公式，我们直接输入“=B1/(1+B5)^3+B2/(1+B5)^2+B3/(1+B5)^1+B4/(1+B5)^0”得到现值 5584.87，如 **表 18.17** 所示。

同样，PV 函数给出的结果相同，如 **表 18.18** 所示。

### 情形 3：永续年金（永久支付）。

$$PV = \frac{PMT}{r}$$

在 Excel 中，我们直接输入“=B1/B2”得到 PV = 30,000，如 **表 18.19** 所示。

## 表 18.7 单期现值

![](img/2631152e20bb00adcf47c6dc0a608814_392_0.png)

## 附录 18E：货币时间价值表

请参阅表 18.20、18.21、18.22 和 18.23。

## 问题与练习

- 1. 定义以下术语：
   a. 现值与终值。
   b. 复利与折现过程。
   c. 离散复利与连续复利。
   d. 流动性偏好。
   e. 债权人-债务人假说。
   f. 经营收入假说。
- 2. 讨论书末所列的四张表格是如何编制的。
   a. 现值表。
   b. 终值表。
   c. 年金现值表。
   d. 年金复利值表。
- 3. 假设今天以 12% 的年利率投资 $100，为期 10 年。按以下方式计算在该期限结束时收到的总金额：
   a. 按年复利。
   b. 按半年复利。
   c. 按月复利。
   d. 连续复利。
- 4. 如果适当的利率是 15%，那么一年后支付的 $1,000 的现值是多少？
- 5. CF0 是投资的初始支出，CF1 和 CF2 是未来两年的现金流。符号 r 是适当的利率。回答以下问题：
   a. 净现值的公式是什么？

## 表 18.8 单期现值的 Excel 公式表示

![](img/2631152e20bb00adcf47c6dc0a608814_393_0.png)

b. 当 CF₀ = -$1,000，CF₁ = $600，CF₂ = $700，且 r = 10% 时，求 NPV。
c. 如果投资是无风险的，什么利率可以作为 r 的代理？

6. ABC 公司正在考虑两个新投资项目，如下表所示（单位：美元）。如果 ABC 使用 NPV 法则来选择项目，哪个更好？假设利率为 12%。

|           |      | 第 0 年 | 第 1 年 | 第 2 年 | 第 3 年 | 第 4 年 |
|-----------|------|--------|--------|--------|--------|--------|
| 项目 A | 成本    | 10,000 | 0      | 0      | 0      | 0      |
|           | 收益  | 0      | 0      | 0      | 1,000  | 20,000 |
| 项目 B | 成本    | 5,000  | 5,000  | 0      | 0      | 0      |
|           | 收益  | 0      | 10,000 | 5,000  | 3,000  | 2,000  |

7. 假设在未来 N 年的每年年末收到 C 美元，并且 N 年内的年利率为 r。
- a. 这些付款的现值公式是什么？
- b. 当 C = $1,000，r = 10%，且 N = 50 时，计算这些付款的现值。
- c. 你会现在（t = 0）支付 $10,000 来换取未来 50 年每年收到 $1,000 的年金吗？
- d. 如果每年收到 $1,000 永远持续下去，这些现金流的现值是多少？

8. 史密斯先生今年 50 岁，他明年的薪水将是 $40,000。他认为他的薪水将以每年 10% 的速度增长，直到他 60 岁退休。

## 表 18.9 多期现值

![](img/2631152e20bb00adcf47c6dc0a608814_394_0.png)

a. 如果适当的利率是 8%，这些未来付款的现值是多少？
b. 如果史密斯先生每年将薪水的 50% 存起来，并以 12% 的年利率投资这些储蓄，到 60 岁时他将存下多少钱？

9. 假设有人在每年年初支付你 $10，持续 10 年，期望你从第 11 年年初开始，每年支付固定金额的钱，永远持续下去。当年利率为 10% 时，为了达成公平交易，每年的固定金额应该是多少？

10. ZZZ 银行同意今天借给 ABC 公司 $10,000，作为回报，公司承诺在五年后的今天偿还 $25,000。银行向公司收取的年利率是多少？

11. 如果当前利率是 10%，你会选择以下哪一项？
- a. 现在获得 $100。
- b. 未来十年每年年末获得 $12。
- c. 每年年末获得 $10，永远持续。
- d. 第七年年末获得 $200。
- e. 现在获得 $50，之后每年支付额减少 50%，永远持续。
- f. 现在获得 $5，之后每年支付额增加 5%，永远持续。

12. 你有机会购买一项投资，该投资在第 0 至 5 年不支付现金，但从第 6 年开始每年支付 $150，并永远持续下去。你对此投资要求的回报率为 10%。假设所有现金流都发生在每年年末。

## 表 18.10 多期现值的 Excel 公式表示

![](img/2631152e20bb00adcf47c6dc0a608814_395_0.png)

a. 展示在第 5 年年末，你愿意为这项投资支付多少钱。
b. 你现在愿意为这项投资支付多少钱？

13. 如果你在未来五年每年年末存入 $100，如果银行支付 5% 的年复利，五年后你的账户里会有多少钱？

14. 如果你在未来五年每年年初存入 $100，如果银行支付 5% 的年复利，五年后你的账户里会有多少钱？

15. 如果你在未来 10 年每年年末存入 $200，利息以 5% 的年报价利率连续复利，10 年后你的账户里会有多少钱？

16. 你的母亲即将退休。她的公司给了她两个选择：现在一次性领取 $50,000，或者每年领取 $5,200 的年金，持续 20 年。如果你的母亲在其他类似投资上能获得 6% 的年利率，哪个选择更值钱？

17. 你现在借款 $6145，并同意在未来十年内分十次等额年度付款偿还贷款，其中包括本金和 10% 的年复利利息（基于未偿还余额）。你的年度付款额将是多少？

## 表 18.11 年金终值

![](img/2631152e20bb00adcf47c6dc0a608814_396_0.png)

18. 米拉·琼斯女士计划在每月末存入固定金额，以便一年后能有 $1000。如果年利率为 12%，她每月需要存多少钱？

19. 你计划在五年后购买一份年金。该年金在你购买后（第 6 至 9 年）的未来四年内每季度支付 $1500。如果年利率为 8%，你在第 5 年需要为这份年金支付多少钱？

20. 空气控制公司希望借款 $22,500。该贷款分 12 期等额月供偿还，每期 $2,000。公司政策是年利率不超过 10%。空气控制公司应该接受这笔贷款吗？

## 表 18.12 年金终值的 Excel 公式表示

![](img/2631152e20bb00adcf47c6dc0a608814_397_0.png)

## 表 18.13 期初年金终值

![](img/2631152e20bb00adcf47c6dc0a608814_397_1.png)

## 表 18.14 期初年金终值的 Excel 公式表示

![](img/2631152e20bb00adcf47c6dc0a608814_398_0.png)

## 表 18.15 年金现值

![](img/2631152e20bb00adcf47c6dc0a608814_398_1.png)

## 附录 18E：货币时间价值表

## 表 18.16 年金现值的 Excel 公式表示

![](img/2631152e20bb00adcf47c6dc0a608814_399_0.png)

| 行 | A         | B     |
|-----|-----------|-------|
| 1   | 第 1 年    | 1500  |
| 2   | 第 2 年    | 1500  |
| 3   | 第 3 年    | 1500  |
| 4   | 第 4 年    | 1500  |
| 5   | 利率  | 5%    |
| 6   | =PV(B5,4,B4,0) | |
| 8   | -5318.9258 | |

## 表 18.17 期初年金现值

![](img/2631152e20bb00adcf47c6dc0a608814_399_1.png)

| 行 | A         | B     |
|-----|-----------|-------|
| 1   | 第 1 年    | 1500  |
| 2   | 第 2 年    | 1500  |
| 3   | 第 3 年    | 1500  |
| 4   | 第 4 年    | 1500  |
| 5   | 利率  | 5%    |
| 7   | 5584.872  |       |
| 8   | 5584.872  |       |

## 表 18.18 期初年金现值的 Excel 公式表示

![](img/2631152e20bb00adcf47c6dc0a608814_400_0.png)

## 表 18.19 永续年金现值

![](img/2631152e20bb00adcf47c6dc0a608814_400_1.png)

## 表 18.20 终值表（离散年复利）

| t / r | 2% | 4% | 6% | 8% | 10% | 12% | 14% | 16% | 18% | 20% |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1.0200 | 1.0400 | 1.0600 | 1.0800 | 1.1000 | 1.1200 | 1.1400 | 1.1600 | 1.1800 | 1.2000 |
| 2 | 1.0404 | 1.0816 | 1.1236 | 1.1664 | 1.2100 | 1.2544 | 1.2996 | 1.3456 | 1.3924 | 1.4400 |
| 3 | 1.0612 | 1.1249 | 1.1910 | 1.2597 | 1.3310 | 1.4049 | 1.4815 | 1.5609 | 1.6430 | 1.7280 |
| 4 | 1.0824 | 1.1699 | 1.2625 | 1.3605 | 1.4641 | 1.5735 | 1.6890 | 1.8106 | 1.9388 | 2.0736 |
| 5 | 1.1041 | 1.2167 | 1.3382 | 1.4693 | 1.6105 | 1.7623 | 1.9254 | 2.1003 | 2.2878 | 2.4883 |
| 6 | 1.1262 | 1.2653 | 1.4185 | 1.5869 | 1.7716 | 1.9738 | 2.1950 | 2.4364 | 2.6996 | 2.9860 |
| 7 | 1.1487 | 1.3159 | 1.5036 | 1.7138 | 1.9487 | 2.2107 | 2.5023 | 2.8262 | 3.1855 | 3.5832 |
| 8 | 1.1717 | 1.3686 | 1.5938 | 1.8509 | 2.1436 | 2.4760 | 2.8526 | 3.2784 | 3.7589 | 4.2998 |
| 9 | 1.1951 | 1.4233 | 1.6895 | 1.9990 | 2.3579 | 2.7731 | 3.2519 | 3.8030 | 4.4355 | 5.1598 |
| 10 | 1.2190 | 1.4802 | 1.7908 | 2.1589 | 2.5937 | 3.1058 | 3.7072 | 4.4114 | 5.2338 | 6.1917 |
| 11 | 1.2434 | 1.5395 | 1.8983 | 2.3316 | 2.8531 | 3.4785 | 4.2262 | 5.1173 | 6.1759 | 7.4301 |
| 12 | 1.2682 | 1.6010 | 2.0122 | 2.5182 | 3.1384 | 3.8960 | 4.8179 | 5.9360 | 7.2876 | 8.9161 |
| 13 | 1.2936 | 1.6651 | 2.1329 | 2.7196 | 3.4523 | 4.3635 | 5.4924 | 6.8858 | 8.5994 | 10.6993 |
| 14 | 1.3195 | 1.7317 | 2.2609 | 2.9372 | 3.7975 | 4.8871 | 6.2613 | 7.9875 | 10.1472 | 12.8392 |
| 15 | 1.3459 | 1.8009 | 2.3966 | 3.1722 | 4.1772 | 5.4736 | 7.1379 | 9.2655 | 11.9737 | 15.4070 |
| 16 | 1.3728 | 1.8730 | 2.5404 | 3.4259 | 4.5950 | 6.1304 | 8.1372 | 10.7480 | 14.1290 | 18.4884 |
| 17 | 1.4002 | 1.9479 | 2.6928 | 3.7000 | 5.0545 | 6.8660 | 9.2765 | 12.4677 | 16.6722 | 22.1861 |
| 18 | 1.4282 | 2.0258 | 2.8543 | 3.9960 | 5.5599 | 7.6900 | 10.5752 | 14.4625 | 19.6733 | 26.6233 |
| 19 | 1.4568 | 2.1068 | 3.0256 | 4.3157 | 6.1159 | 8.6128 | 12.0557 | 16.7765 | 23.2144 | 31.9480 |
| 20 | 1.4859 | 2.1911 | 3.2071 | 4.6610 | 6.7275 | 9.6463 | 13.7435 | 19.4608 | 27.3930 | 38.3376 |

假设现在投资 k 美元，每期利率为 r，利息在每期末复利。
本表给出了在不同利率 r 和期数 t 下，k 美元在 t 期末的终值。
假设金额为 1 美元。

## 表 18.21 终值表（连续复利）

| t / r | 2% | 4% | 6% | 8% | 10% | 12% | 14% | 16% | 18% | 20% |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1.0202 | 1.0408 | 1.0618 | 1.0833 | 1.1052 | 1.1275 | 1.1503 | 1.1735 | 1.1972 | 1.2214 |
| 2 | 1.0408 | 1.0833 | 1.1275 | 1.1735 | 1.2214 | 1.2712 | 1.3231 | 1.3771 | 1.4333 | 1.4918 |
| 3 | 1.0618 | 1.1275 | 1.1972 | 1.2712 | 1.3499 | 1.4333 | 1.5220 | 1.6161 | 1.7160 | 1.8221 |
| 4 | 1.0833 | 1.1735 | 1.2712 | 1.3771 | 1.4918 | 1.6161 | 1.7507 | 1.8965 | 2.0544 | 2.2255 |
| 5 | 1.1052 | 1.2214 | 1.3499 | 1.4918 | 1.6487 | 1.8221 | 2.0138 | 2.2255 | 2.4596 | 2.7183 |
| 6 | 1.1275 | 1.2712 | 1.4333 | 1.6161 | 1.8221 | 2.0544 | 2.3164 | 2.6117 | 2.9447 | 3.3201 |
| 7 | 1.1503 | 1.3231 | 1.5220 | 1.7507 | 2.0138 | 2.3164 | 2.6645 | 3.0649 | 3.5254 | 4.0552 |
| 8 | 1.1735 | 1.3771 | 1.6161 | 1.8965 | 2.2255 | 2.6117 | 3.0649 | 3.5966 | 4.2207 | 4.9530 |
| 9 | 1.1972 | 1.4333 | 1.7160 | 2.0544 | 2.4596 | 2.9447 | 3.5254 | 4.2207 | 5.0531 | 6.0496 |
| 10 | 1.2214 | 1.4918 | 1.8221 | 2.2255 | 2.7183 | 3.3201 | 4.0552 | 4.9530 | 6.0496 | 7.3891 |
| 11 | 1.2461 | 1.5527 | 1.9348 | 2.4109 | 3.0042 | 3.7434 | 4.6646 | 5.8124 | 7.2427 | 9.0250 |
| 12 | 1.2712 | 1.6161 | 2.0544 | 2.6117 | 3.3201 | 4.2207 | 5.3656 | 6.8210 | 8.6711 | 11.0232 |
| 13 | 1.2969 | 1.6820 | 2.1815 | 2.8292 | 3.6693 | 4.7588 | 6.1719 | 8.0045 | 10.3812 | 13.4637 |
| 14 | 1.3231 | 1.7507 | 2.3164 | 3.0649 | 4.0552 | 5.3656 | 7.0993 | 9.3933 | 12.4286 | 16.4446 |
| 15 | 1.3499 | 1.8221 | 2.4596 | 3.3201 | 4.4817 | 6.0496 | 8.1662 | 11.0232 | 14.8797 | 20.0855 |
| 16 | 1.3771 | 1.8965 | 2.6117 | 3.5966 | 4.9530 | 6.8210 | 9.3933 | 12.9358 | 17.8143 | 24.5325 |
| 17 | 1.4049 | 1.9739 | 2.7732 | 3.8962 | 5.4739 | 7.6906 | 10.8049 | 15.1803 | 21.3276 | 29.9641 |
| 18 | 1.4333 | 2.0544 | 2.9447 | 4.2207 | 6.0496 | 8.6711 | 12.4286 | 17.8143 | 25.5337 | 36.5982 |
| 19 | 1.4623 | 2.1383 | 3.1268 | 4.5722 | 6.6859 | 9.7767 | 14.2963 | 20.9052 | 30.5694 | 44.7012 |
| 20 | 1.4918 | 2.2255 | 3.3201 | 4.9530 | 7.3891 | 11.0232 | 16.4446 | 24.5325 | 36.5982 | 54.5982 |

假设现在投资 k 美元，每期利率为 r，利息连续复利。
本表显示了在利率 r 下，投资 t 期并连续复利的 k 美元终值。
假设金额为 1 美元。

## 表 18.22 现值表——未来 t 期后收到 1 美元的现值

| t / r | 2% | 4% | 6% | 8% | 10% | 12% | 14% | 16% | 18% | 20% |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0.9804 | 0.9615 | 0.9434 | 0.9259 | 0.9091 | 0.8929 | 0.8772 | 0.8621 | 0.8475 | 0.8333 |
| 2 | 0.9612 | 0.9246 | 0.8900 | 0.8573 | 0.8264 | 0.7972 | 0.7695 | 0.7432 | 0.7182 | 0.6944 |
| 3 | 0.9423 | 0.8890 | 0.8396 | 0.7938 | 0.7513 | 0.7118 | 0.6750 | 0.6407 | 0.6086 | 0.5787 |
| 4 | 0.9238 | 0.8548 | 0.7921 | 0.7350 | 0.6830 | 0.6355 | 0.5921 | 0.5523 | 0.5158 | 0.4823 |
| 5 | 0.9057 | 0.8219 | 0.7473 | 0.6806 | 0.6209 | 0.5674 | 0.5194 | 0.4761 | 0.4371 | 0.4019 |
| 6 | 0.8880 | 0.7903 | 0.7050 | 0.6302 | 0.5645 | 0.5066 | 0.4556 | 0.4104 | 0.3704 | 0.3349 |
| 7 | 0.8706 | 0.7599 | 0.6651 | 0.5835 | 0.5132 | 0.4523 | 0.3996 | 0.3538 | 0.3139 | 0.2791 |
| 8 | 0.8535 | 0.7307 | 0.6274 | 0.5403 | 0.4665 | 0.4039 | 0.3506 | 0.3050 | 0.2660 | 0.2326 |
| 9 | 0.8368 | 0.7026 | 0.5919 | 0.5002 | 0.4241 | 0.3606 | 0.3075 | 0.2630 | 0.2255 | 0.1938 |
| 10 | 0.8203 | 0.6756 | 0.5584 | 0.4632 | 0.3855 | 0.3220 | 0.2697 | 0.2267 | 0.1911 | 0.1615 |
| 11 | 0.8043 | 0.6496 | 0.5268 | 0.4289 | 0.3505 | 0.2875 | 0.2366 | 0.1954 | 0.1619 | 0.1346 |
| 12 | 0.7885 | 0.6246 | 0.4970 | 0.3971 | 0.3186 | 0.2567 | 0.2076 | 0.1685 | 0.1372 | 0.1122 |
| 13 | 0.7730 | 0.6006 | 0.4688 | 0.3677 | 0.2897 | 0.2292 | 0.1821 | 0.1452 | 0.1163 | 0.0935 |
| 14 | 0.7579 | 0.5775 | 0.4423 | 0.3405 | 0.2633 | 0.2046 | 0.1597 | 0.1252 | 0.0985 | 0.0779 |
| 15 | 0.7430 | 0.5553 | 0.4173 | 0.3152 | 0.2394 | 0.1827 | 0.1401 | 0.1079 | 0.0835 | 0.0649 |
| 16 | 0.7284 | 0.5339 | 0.3936 | 0.2919 | 0.2176 | 0.1631 | 0.1229 | 0.0930 | 0.0708 | 0.0541 |
| 17 | 0.7142 | 0.5134 | 0.3714 | 0.2703 | 0.1978 | 0.1456 | 0.1078 | 0.0802 | 0.0600 | 0.0451 |
| 18 | 0.7002 | 0.4936 | 0.3503 | 0.2502 | 0.1799 | 0.1300 | 0.0946 | 0.0691 | 0.0508 | 0.0376 |
| 19 | 0.6864 | 0.4746 | 0.3305 | 0.2317 | 0.1635 | 0.1161 | 0.0829 | 0.0596 | 0.0431 | 0.0313 |
| 20 | 0.6730 | 0.4564 | 0.3118 | 0.2145 | 0.1486 | 0.1037 | 0.0728 | 0.0514 | 0.0365 | 0.0261 |

假设 k 美元将在未来 t 期后收到，利率为 r，每期期末复利。本表给出了在不同利率 r 和期数 t 下，t 期末收到的 k 美元的现值。假设金额为 1 美元。

## 表 18.23 现值表——每期 1 美元年金的现值

| t / r | 2% | 4% | 6% | 8% | 10% | 12% | 14% | 16% | 18% | 20% |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0.9804 | 0.9615 | 0.9434 | 0.9259 | 0.9091 | 0.8929 | 0.8772 | 0.8621 | 0.8475 | 0.8333 |
| 2 | 1.9416 | 1.8861 | 1.8334 | 1.7833 | 1.7355 | 1.6901 | 1.6467 | 1.6052 | 1.5656 | 1.5278 |
| 3 | 2.8839 | 2.7751 | 2.6730 | 2.5771 | 2.4869 | 2.4018 | 2.3216 | 2.2459 | 2.1743 | 2.1065 |
| 4 | 3.8077 | 3.6299 | 3.4651 | 3.3121 | 3.1699 | 3.0373 | 2.9137 | 2.7982 | 2.6901 | 2.5887 |
| 5 | 4.7135 | 4.4518 | 4.2124 | 3.9927 | 3.7908 | 3.6048 | 3.4331 | 3.2743 | 3.1272 | 2.9906 |
| 6 | 5.6014 | 5.2421 | 4.9173 | 4.6229 | 4.3553 | 4.1114 | 3.8887 | 3.6847 | 3.4976 | 3.3255 |
| 7 | 6.4720 | 6.0021 | 5.5824 | 5.2064 | 4.8684 | 4.5638 | 4.2883 | 4.0386 | 3.8115 | 3.6046 |
| 8 | 7.3255 | 6.7327 | 6.2098 | 5.7466 | 5.3349 | 4.9676 | 4.6389 | 4.3436 | 4.0776 | 3.8372 |
| 9 | 8.1622 | 7.4353 | 6.8017 | 6.2469 | 5.7590 | 5.3282 | 4.9464 | 4.6065 | 4.3030 | 4.0310 |
| 10 | 8.9826 | 8.1109 | 7.3601 | 6.7101 | 6.1446 | 5.6502 | 5.2161 | 4.8332 | 4.4941 | 4.1925 |
| 11 | 9.7868 | 8.7605 | 7.8869 | 7.1390 | 6.4951 | 5.9377 | 5.4527 | 5.0286 | 4.6560 | 4.3271 |
| 12 | 10.5753 | 9.3851 | 8.3838 | 7.5361 | 6.8137 | 6.1944 | 5.6603 | 5.1971 | 4.7932 | 4.4392 |
| 13 | 11.3484 | 9.9856 | 8.8527 | 7.9038 | 7.1034 | 6.4235 | 5.8424 | 5.3423 | 4.9095 | 4.5327 |
| 14 | 12.1062 | 10.5631 | 9.2950 | 8.2442 | 7.3667 | 6.6282 | 6.0021 | 5.4675 | 5.0081 | 4.6106 |
| 15 | 12.8493 | 11.1184 | 9.7122 | 8.5595 | 7.6061 | 6.8109 | 6.1422 | 5.5755 | 5.0916 | 4.6755 |
| 16 | 13.5777 | 11.6523 | 10.1059 | 8.8514 | 7.8237 | 6.9740 | 6.2651 | 5.6685 | 5.1624 | 4.7296 |
| 17 | 14.2919 | 12.1657 | 10.4773 | 9.1216 | 8.0216 | 7.1196 | 6.3729 | 5.7487 | 5.2223 | 4.7746 |
| 18 | 14.9920 | 12.6593 | 10.8276 | 9.3719 | 8.2014 | 7.2497 | 6.4674 | 5.8178 | 5.2732 | 4.8122 |
| 19 | 15.6785 | 13.1339 | 11.1581 | 9.6036 | 8.3649 | 7.3658 | 6.5504 | 5.8775 | 5.3162 | 4.8435 |
| 20 | 16.3514 | 13.5903 | 11.4699 | 9.8181 | 8.5136 | 7.4694 | 6.6231 | 5.9288 | 5.3527 | 4.8696 |

假设 k 美元被收集，利息在每期期末复利。本表给出了在不同利率 r 和期数 t 下，t 期末收到的 k 美元的价值。假设金额为 1 美元。

## 参考文献

Feldstein, M. and L. Summers. “Inflation and the Taxation of Capital Income in the Corporate Sector,” *National Tax Journal* (December 1979, pp. 445–47).

French, K., R. Ruback, and W. Schwert. “Effects of Nominal Contracting on Stock Returns,” *Journal of Political Economy* 91 (February 1983, pp. 70–96).

Tobin, J. and W. C. Brainard. “Asset Markets and the Cost of Capital,” *Economic Progress, Private Values, and Public Policy: Essays in Honor of William Fellner*, B. Balassa and R. Nelson, eds. (Amsterdam: North-Holland, 1977).

Van Horne, J. and W. Glassmire. “The Impact of Unanticipated Changes in Inflation on the Value of Common Stocks,” *Journal of Finance* (December 1972, pp. 1083–92).

## 确定性与不确定性下的资本预算方法 19

### 19.1 引言

在探讨了公司资本成本的一些相关问题之后，现在是时候讨论一个密切相关的话题：公司投资项目的筛选。

为了开始探讨资本预算中的问题，我们将假设现金流和资金成本都是确定的。稍后，我们将放宽这些假设，以处理估算中的不确定性以及通货膨胀带来的问题。

首先，我们将在第 19.2 节简要概述资本预算流程。第 19.3 节将讨论与使用现金流评估备选项目相关的问题。第 19.4 节将研究不同的资本预算方法。第 19.5 节将详细讨论用于资本配给的线性规划方法。第 19.6 节将讨论不确定性下的资本预算统计分布方法。第 19.7 节将讨论不确定性下的资本预算模拟方法。最后，第 19.8 节将总结本章的结果。附录 19A 将使用线性规划方法解决资本配给问题。附录 19B 将讨论用于投资决策的决策树方法。附录 19C 将讨论希尔里（Hillier）的不确定性下资本预算统计分布方法。

### 19.2 资本预算流程

在文章《短视、资本预算与决策制定》中，Pinches（1982）从学术界和实践者的角度评估了资本预算。他提出了一个讨论资本预算流程的框架，我们在本章中采用该框架。

资本预算技术可用于非常简单的“运营”决策，例如是否更换现有设备，也可用于更大、更“战略”的决策，例如收购或剥离公司或部门、扩展到新产品线或增加产能。

运营决策和战略决策之间的界限因组织及其情况而异。相同的分析技术可用于任一情况，但所需的信息量以及对分析结果的信心程度取决于所做的是运营决策还是战略决策。许多公司不要求对小型、常规或“生产”决策进行资本预算论证。即使将资本预算技术用于运营决策，除非高层管理层准备批准，否则通常不会推荐项目。因此，虽然运营决策很重要，并且可以借助资本预算分析，但对大多数组织而言，更重要的议题是资本预算技术在战略规划中的应用和适用性。

从广义上讲，资本预算分析框架可用于多种类型的决策，包括收购、扩张、更换、债券再融资、租赁与购买以及营运资本管理等领域。这些决策中的每一个都可以从两种视角之一来处理：*自上而下*的方法或*自下而上*的方法。*自上而下*是指在最高管理层提出一个想法或概念，然后向下渗透到组织的较低层级。*自下而上*则恰恰相反。

为了便于说明，我们将使用一个简单的四步流程来概述资本预算。这些步骤是：（1）识别机会领域，（2）为有关这些机会的决策开发信息和数据，（3）选择要实施的最佳替代方案或行动方案，（4）对项目和决策过程本身的成功或失败程度进行控制或反馈。虽然我们期望这些步骤按顺序发生，但在许多情况下，顺序可能会被调换，或者这些步骤可能会同时发生。

# 19.2.1 识别阶段

潜在资本支出的识别与公司的整体战略目标、公司在其服务的各个市场中的地位、政府的财政、货币和税收政策以及公司管理层的领导力直接相关。一种广泛使用的战略规划方法基于将公司视为资产集合或投资组合的概念，这些资产被划分为战略业务单元。这种方法被称为**商业战略矩阵**，由波士顿咨询集团开发并成功应用。它强调市场份额和市场增长率，将业务划分为明星、现金牛、问题和瘦狗，如图表19.1所示。

## 图表19.1：波士顿咨询集团，商业战略矩阵

| 相对市场份额 | 强 | 弱 |
|---|---|---|
| 市场增长率 | 高 | 明星 | 问题 |
| | 低 | 现金牛 | 瘦狗 |

对于遵循某种基于商业战略矩阵的战略规划的组织，最常见的问题是：资本预算如何融入这个框架？以及，资本预算决策的基本因素是否与公司管理市场份额的目标一致？

有多种方法可以将商业战略矩阵与资本预算联系起来。其中一种更具吸引力的方法如图表19.3所示。

## 图表19.2：资本预算与商业战略矩阵

| 风险 | 低 | 高 |
|---|---|---|
| 回报 | 高 | 明星 | 问题 |
| | 低 | 现金牛 | 瘦狗 |
| | | • A | • D |
| | | • B | • E |
| | | • C | • F |

这种方法突出了资本预算和商业战略的风险与回报特性。如图所示，在分析中纳入风险，重点在于识别像A这样的项目，它们能为组织增加足够的价值（回报），以证明公司必须承担的风险是合理的。由于其高风险和低回报，项目F通常不会被追求，也不会投入大量精力来评估其效用。像B、C、D和E这样的边际项目需要仔细审查。对于像B这样风险低但回报也低的项目，基于资本预算考虑可能有理由接受，但这些项目可能不符合公司的战略计划。

另一方面，像E这样对组织具有战略意义的项目，可能无法提供足够的回报来证明更高的风险是合理的，因此可能被资本预算决策者拒绝。为了正确识别适合管理层考虑的项目，必须同时考虑公司的长期战略目标和财务目标。当今财务决策者面临的主要问题之一，是将长期战略目标与产生短期收益的财务决策技术相结合。也许处理这个问题的最佳方法是在项目识别阶段，考虑该投资是否符合公司的长期目标。如果答案是否定的，就寻找更兼容的项目。如果答案是肯定的，则进入下一步，即开发阶段。

# ## 19.2.2 开发阶段

资本预算过程的开发或信息生成步骤可能是最困难和最昂贵的。整个开发阶段主要依赖于关于所考虑投资的信息类型和可用性。如果数据有限，且信息系统无法提供准确、及时和相关的数据，那么资本预算过程的效用将受到限制。如果公司没有一个能够提供进行资本预算分析所需信息类型的有效管理信息系统（MIS），那么进行这种分析的必要性就不大。原因是GIGO（垃圾进，垃圾出）问题；分析中使用的垃圾（坏数据）将导致分析输出垃圾（坏的或无用的信息）。因此，建立和使用有效的MIS对于资本预算过程至关重要。这可能是一项昂贵的任务，无论是资金还是人力资源方面，但决策过程效率的提高通常能证明其成本是合理的。

资本预算分析需要四种类型的信息：（1）公司内部数据，（2）外部经济数据，（3）财务数据，和（4）非财务数据。项目的实际分析最终将依赖于公司特定的财务数据，因为重点是现金流。然而，在开发阶段，需要不同类型的信息，特别是在制定和考虑各种备选方案时。因此，公司外部的经济数据，如总体经济状况、产品市场条件、政府监管或放松监管、通货膨胀、劳动力供应和技术变革——在制定备选方案方面发挥着重要作用。大部分初步筛选数据是非财务的。但即使是劳动力质量和数量、政治活动、竞争反应、监管和环境问题等非财务考虑因素，也必须整合到选择备选方案的过程中。

根据公司业务的性质，还有两个其他考虑因素。首先，公司不同管理层级需要不同类型的信息。其次，正如阿科夫（1970）指出的，“大多数使用管理信息系统的管理者，因信息过多而遭受的痛苦，远大于因缺乏相关信息而遭受的痛苦。”

在一个所有信息和分析都是免费的世界里，我们可以设想管理者分析每一个可能的投资想法。然而，考虑到收集和分析信息的成本（包括资金和时间），管理者被迫根据战略考虑来淘汰许多备选方案。这种对可行备选方案数量的削减对于整个资本预算计划的成功至关重要。在整个过程中，管理者面临着关键问题，例如：优秀的提案是否因信息不足而被排除在考虑之外？以及，是否花费了过多的时间和金钱来生成仅勉强可接受的项目信息？这些问题必须根据每个公司的具体情况来解决。从公司成功的全局背景来看，这些问题是在资本预算过程中最重要的考虑因素。

在开发阶段确定了适当的备选方案后，我们就可以进行详细的经济分析，这发生在选择阶段。

# ## 19.2.3 选择阶段

由于管理者希望为股东最大化公司价值，他们需要一些关于投资项目潜在价值的指导。选择阶段涉及衡量项目的价值或回报，以及估计风险并权衡每个备选方案的成本和收益，以便在给定风险目标的情况下，选择能够增加公司价值的项目。在大多数情况下，投资的成本和收益发生在一段较长的时间内，通常成本发生在项目生命周期的早期，而收益则在整个项目生命周期内实现。在我们的选择程序中，我们通过纳入货币的时间价值来考虑这一点。我们将在资本预算选择过程中使用的基本估值框架或规范模型基于现值，如公式19.1所示：

```
$$PV = \sum_{t=1}^{N} \frac{CF_t}{(1+k)^t}$$
```

其中 $PV$ = 投资的现值或当前价格；$CF_t$ = 在时间 $t$ 发生的未来价值或现金流；$N$ = 投资者获得收益的年数；$k$ = 货币的时间价值或公司的资本成本。

通过使用这个框架进行选择过程，我们明确地关注公司随时间变化的价值。我们不强调短期或长期利润或收益，而是认识到无论收益何时发生都是可取的。然而，近期的收益比遥远未来的收益更有价值。

基本的规范模型（公式19.1）将被扩展，以适应管理者在评估投资提案并确定哪些提案最佳时遇到的各种情况。

# 19.2.4 控制阶段

控制阶段是资本预算过程的最后一步。此阶段涉及将已批准的项目纳入拨款预算，并在项目进行过程中控制支出的规模和时间。此阶段的一个主要部分是项目的*事后审计*，通过它来评估过去的决策，以便为未来的资本支出提供参考。

公司的评估和控制系统不仅对事后审计程序很重要，对整个资本预算过程也很重要。重要的是要理解，投资决策基于现金流和相关成本，而事后审计则基于应计会计和分配的间接费用。此外，公司通常基于公司内利润中心的会计净收入来评估绩效，这可能由于折旧和税收效应的错误指定而不准确。结果是，虽然管理者基于现金流做出决策，但他们却由基于会计的系统进行评估。

除了数据和测量问题，控制阶段在实践中更加复杂，因为人们越来越关注评估、奖励和高管激励系统强调短期、基于会计的回报，而不是长期现金流价值的最大化。因此，季度每股收益或收入增长会得到奖励，而牺牲了长期盈利能力。这种对短期结果的强调可能鼓励管理者放弃对具有长期收益的资本存量或研发的投资，转而投资于能提高每股收益的短期项目。

在此简要讨论基于会计的信息和现金流之间的差异是合适的。使用现金流的财务决策者和使用会计信息的会计师之间的第一个主要差异是时间视角。图表6.4显示了财务决策者和会计师在时间视角上的差异。

## 图表19.3：相关时间视角

![](img/2631152e20bb00adcf47c6dc0a608814_407_0.png)

如图19.3所示，财务决策者关注的是未来的现金流和价值，而会计师关注的是历史成本和收入。财务决策者面对的问题是“我该怎么做？”，而会计师则问“我过去做得如何？”

第二个问题是定义问题。财务决策者关注的是经济收入，或财富的变化。例如，如果你以10美元购买一股股票，之后以30美元卖出，从财务角度看，你获得了20美元的价值增值。在这种情况下，经济收入很容易衡量。然而，当我们考察公司的实际运营时，经济收入的衡量就变得相当复杂。

会计师关注的是会计收入，它通过应用公认会计准则来衡量。会计收入是在特定期间内，对收入与费用配比进行必要但带有些武断判断的结果。例如，收入可能在商品售出、发货、开具发票时确认，或在收到客户支票时确认。财务分析师和会计师对于何时确认收入可能会有分歧。

显然，在长期内，经济价值和会计收入会趋同并相等，因为分配到特定时间段的问题会消失。然而，在短期内，这两种度量之间可能存在显著差异。财务决策者应关注项目在整个生命周期内增加的价值，即使事后审计报告只是基于项目生命周期中一个季度或一年的数据。为了纳入创造价值的长期视角，公司必须在其评估系统、奖励或管理激励系统以及资本预算系统的规范目标之间建立联系。

控制或事后审计阶段的另一个重要方面是，一旦项目被接受，决定何时终止或放弃。我们常常将资本预算仅仅视为在投资的整个经济寿命期内获取投资。在投资的估计使用寿命或经济寿命结束前放弃投资的可能性，对资本预算决策具有重要意义。放弃的可能性扩大了管理层可选择的范围，并降低了基于将资产持有至其经济寿命结束而产生的决策风险。这种应急计划形式为财务决策者和管理者提供了应对未来经济和政治不确定性的第二次机会。

在任何时候，为了证明继续项目的合理性，该项目未来运营所带来的价值必须大于其当前的清算价值。鉴于近年来资产剥离的数量和频率有所增加，许多公司现在在资本预算决策中更加重视放弃问题。在事后审计期间定期重新评估正在进行的投资价值，是一个理想的时间点。

## 19.3 备选投资项目的现金流评估

只有能够增加股东财富，公司才应进行投资。从理论上讲，法玛和米勒（1972）以及科普兰等人（2004）表明，在完美的资本市场中，公司的投资决策可以与个人投资者的消费—投资决策相分离。这就是费雪（1930）的分离定理。在完美的资本市场中，如果管理者选择的项目回报率高于市场决定的回报率（资金成本），那么无论个别股东无差异曲线的形状如何，他或她都将增加股东财富。在完美资本市场中借贷的能力使得投资者能够达到比没有资本市场时更高的财富水平。这种能力也导致了不依赖于个别投资者资源和偏好的最优生产决策。因此，公司的投资决策与个人关于当前消费和投资的决策是分离的。投资决策因此只取决于将生产可能性的回报率与市场回报率相等。

这一分离原则意味着股东财富最大化等同于最大化其终生消费的现值。在这种情况下，同一家公司的不同股东在他们的偏好上将是一致的。这就是一致性原则。它意味着公司的管理者，作为股东的代理人，无需担心做出调和股东之间意见分歧的决策：所有股东将拥有相同的利益。事实上，衡量利润的价格系统将股东一致偏好的生产决策传达给公司。

换一个角度看，使用投资决策规则或资本预算，实际上是公司试图实现边际成本等于边际收入这一经济原则以最大化股东财富的一个例子。就投资决策而言，“边际收入”是投资项目的回报率，必须与边际成本或市场决定的资本成本相等。

投资决策规则或资本预算，涉及根据确保适当现金流确定的程序，评估公司可能的资本投资。首先，现金流必须被定义为现金概念而非会计概念。例如，考虑公司的基本现金流恒等式：

$$ R_t + N_t P_t = N_t d_t + WSMS_t + I_t \tag{19.2} $$

其中

$R_t$ = 第$t$期的收入，

$N_t P_t$ = 第$t$期的新股权，

$N_t d_t$ = 第$t$期的总股息支付，

$WSMS_t$ = 第$t$期的工资、薪金、材料和服务支付，

$I_t$ = 第$t$期的投资。

方程（19.2）是用于确定资本预算现金流的基本方程。

其次，与财务决策相关的现金流定义涉及的是财务而非会计收入。会计准则试图在几个期间内调整现金流（例如，一项资产的费用在几个时间段内折旧）；财务现金流则是在发生时计算给公司的。因此，购买机器的现金支出（$I_t$）在购置时发生，从财务意义上被视为现金流出。

为了说明定义投资项目的现金流给公司带来的实际计算，我们考虑以下情况。公司面临是否用一种新的更高效的型号替换旧机器的决策。如果进行更换，公司将每年增加足够的产量，在机器的使用寿命期内为公司带来每年$10,000的额外现金流。因此，公司获得的税前现金流为$10,000。

现金流必须根据由于新机器净折旧增加而导致公司现在必须支付的所得税净增加额进行调整。新机器在其5年使用寿命内的年直线折旧额为$2,000，我们假设没有最终残值。旧机器当前的账面价值为$5,000，剩余可折旧年限为5年，也没有最终残值。因此，增量年折旧额将是新机器的年折旧费用$2,000减去旧机器的年折旧$1,000。来自新机器的额外收入然后就是$10,000的现金流减去增量折旧$1,000。购置带来的税收增加额将是（假设公司所得税税率为50%）$0.50 \times 9,000$，即$4,500。

将$10,000的年总现金流调整$4,500的增量税费用后，得到$5,500作为新机器给公司带来的净现金流。应注意，公司税是实际的现金流，在评估项目可取性时必须考虑在内。然而，折旧津贴（dep）不是现金流出，因此不应从年现金流中减去。

上述税后现金流的计算可以总结在方程（19.3）中：

$$ \text{年税后现金流} = \text{税前增量经营现金流} - (\text{税前增量经营现金流} - \Delta \text{折旧}) \tau $$
$$ = \text{税前增量经营现金流}(1 - \tau) + (\text{折旧}) \tau \tag{19.3} $$

其中

税前增量经营现金流 = 年增量经营现金流，
$\tau$ = 公司税率，Δdep = 增量年折旧额，或新机器年折旧额减去旧机器年折旧额。

根据公式 (19.3)，ICFBT 可定义为公式 (19.4)：

$$ICFBT = \Delta R_t - \Delta WSMS_t. \quad (19.4)$$

请注意，ICFBT 是一个在利息和折旧扣除之前的金额，而 Δ 表示相关变量的变化。其原因在于，当我们使用加权资本成本进行贴现时，我们隐含地假设项目将向债权人支付预期的利息，并向股东支付预期的股利。

不同的折旧方法会改变折旧额的时间模式，但不会改变其总额。因此，选择最优折旧方法很重要。为此，由于折旧额的税前扣除特性，其带来的税盾净现值可定义为：

$$NPV(\text{税盾收益}) = \tau \sum_{t=1}^{N} \frac{dep_t}{(1+k)^t},$$

其中 $dep_t$ = t 期的折旧额，N = 项目寿命期；具体数值将取决于采用直线法、双倍余额递减法还是年数总和法。

用于资本预算决策的 t 期净现金流入 ($C_t$) 可定义为：

$$C_t = CF_t - \tau_c(CF_t - dep_t - I_t), \quad (19.5)$$

其中 $CF_t = [Q_t(P_t - V_t)]$；$Q_t$ = 生产和销售的数量；$P_t$ = 单价；$V_t$ = 单位变动成本；$dep_t$ = 折旧额；$\tau_c$ = 税率；$I_t$ = 利息费用。

## 19.4 替代性资本预算方法

管理者可以使用多种方法来评估一项投资决策。其中一些较简单的方法，如会计收益率法或净回收期法，其优点在于计算简便快捷。然而，其他方法——净现值法、获利指数法和内部收益率法——则更为优越，因为它们明确考虑了资本成本和货币的时间价值。

为说明这些方法，我们将使用表 19.1 中的数据，该表显示了四个投资项目的现金流估算。每个项目的初始支出均为 100 美元，项目寿命期均为 4 年。

**表 19.1 四个项目的初始成本与净现金流入**

| 年份 | A | B | C | D |
|---|---|---|---|---|
| 0 | -100 | -100 | -100 | -100 |
| 1 | 20 | 0 | 30 | 25 |
| 2 | 80 | 20 | 50 | 40 |
| 3 | 10 | 60 | 60 | 50 |
| 4 | -20 | 160 | 80 | 115 |

由于它们是互斥投资项目，根据以下资本预算方法，只能接受其中一个项目。

### 19.4.1 会计收益率法

在此方法中，通过使用平均净收益和平均投资支出计算项目的收益率。该方法未考虑货币的时间价值和现金流。$ARR$ 取投资平均年税后净收益与总投资或平均投资之比。会计收益率法将投资各期的税后利润进行平均后除以初始投资额：

$$ARR = \frac{\sum_{t=0}^{N} \frac{AP_t}{N}}{I}, \quad (19.6)$$

其中
$AP_t$ = t 期的税后利润，
I = 初始投资额，以及
N = 项目寿命期。

假设表 19.1 中的数据为会计利润，折旧额为 25 美元，则四个项目的会计收益率分别为：

项目 A：-2.5%，
项目 B：35%，
项目 C：30%，以及
项目 D：32.5%。

项目 B 的会计收益率最高；因此，我们将选择项目 B 作为最佳项目。

与本节后面将要讨论的回收期法类似，ARR 也忽略了现金流的时间分布，因为它未能将现金流贴现回当前时点。此外，使用会计现金流而非财务现金流，会对某些现金流在多期之间进行人为调整，从而扭曲计算结果。

### 19.4.2 内部收益率法

内部收益率（IRR，r）是使项目未来现金流的贴现值等于其投资额的贴现率。因此，必须迭代求解公式 (19.7) 中的 r：

$\sum_{t=1}^{N} \frac{CF_t}{(1+r)^t} = I, \quad \text{(19.7)}$

其中
- $CF_t$ = t 期的现金流（正或负），
- $I$ = 初始投资额，以及
- $N$ = 项目寿命期。

表 19.1 中四个项目的 IRR 分别为：

- 项目 A：IRR 不存在（因为现金流小于初始投资额），
- 项目 B：28.158%，
- 项目 C：33.991%，以及
- 项目 D：32.722%。

由于四个项目互斥且项目 C 的 IRR 最高，我们将选择项目 C。

然后，将 IRR 与公司的资本成本进行比较，以确定该项目是否能带来高于其成本的收益。关于 IRR 方法的优缺点，将在其与净现值法比较时进行讨论。

### 19.4.3 回收期法

回收期法计算公司收回其投资成本所需的时间周期。该时间点是指项目累计新增现金流等于初始投资额的时刻。

表 19.1 中四个项目的回收期分别为：

- 项目 A：2.0 年，
- 项目 B：3.125 年，
- 项目 C：2.33 年，以及
- 项目 D：2.70 年。

如果我们使用回收期法，我们将选择项目 A。如果决策者使用回收期法，可能会出现几个问题。首先，回收期后发生的任何公司现金流都被忽略了。其次，也是最重要的一点，该方法忽视了货币的时间价值。也就是说，项目寿命期后期产生的现金流与近期产生的现金流被赋予了相同的权重。

尽管使用回收期法作为资本预算方法存在一些问题，但当项目寿命期非常长时，回收期的倒数或回收期本身与项目的内部收益率相关。例如，假设一个投资项目初始支出为 I，年现金流为 R。回收期为 I/R，其倒数为 R/I。另一方面，项目的内部收益率（r）可以写成如下形式：

$r = \frac{R}{I} - (\frac{R}{I}) [\frac{1}{(1+r)^N}], \quad \text{(19.8)}$

其中 r 是内部收益率，N 是以年为单位的项目寿命期。显然，当 N 趋近于无穷大时，回收期的倒数 R/I 将近似于年金收益率。回收期法提供了一个流动性衡量标准，即越快越好。

公式 (19.8) 是公式 (19.7) 所定义的内部收益率公式的特例。假设每年净收入相等且半年期价值为零，公式 (19.7) 可改写为

$I = \frac{R}{1+r} [1 + \frac{1}{(1+r)} + \frac{1}{(1+r)^2} + \dots + \frac{1}{(1+r)^{N-1}}], \quad \text{(19.7')}$

其中 $R = CF_1 = CF_2 = \dots = CF_n$。对方括号内的几何级数求和并重新整理各项，即可得到公式 (19.8)。

### 19.4.4 净现值法

项目的净现值是通过将项目的现金流按照适当的资本成本贴现到当前时点来计算的。公司的净现值为：

$NPV = \sum_{t=1}^{N} \frac{CF_t}{(1+k)^t} - I, \quad \text{(19.9)}$

其中 k = 适当的贴现率，其他所有项定义同上。

NPV 法可应用于表 19.1 中四个项目的现金流。假设贴现率为 12%，四个项目的 NPV 如下：

- 项目 A：-23.95991，
- 项目 B：60.33358，
- 项目 C：60.19367，以及
- 项目 D：62.88278。

由于项目 D 的 NPV 最高，我们将选择项目 D 作为最佳项目。

显然，NPV 法明确地考虑了货币的时间价值和经济现金流。需要注意的是，这一结论基于 12% 的贴现率。然而，如果贴现率高于或低于 12%，这个结论可能不完全正确。这个问题可以通过交叉率分析来解决，相关内容可在附录 19.2 中找到。在附录 19.2 中，我们针对不同的现金流和贴现率分析了项目 A 和 B。附录 19.2 的主要结论可总结如下。

在贴现率较低时，NPV(B) 较高；在贴现率较高时，NPV(A) 较高。这是因为项目 A 的现金流发生较早，而项目 B 的现金流发生较晚。如果我们假设贴现率较高，我们会倾向于项目 A；如果预期贴现率较低，则会选择项目 B。为了做出正确选择，我们可以计算交叉率。如果贴现率高于交叉率，应选择项目 A；否则，应选择项目 B。

基于第 2 章公式 (2.6) 讨论的盈亏平衡分析概念，我们可以确定为使 NPV 为零所需生产的产品数量。如果 $CF_1 = CF_2 = ... = CF_N = CF$ 且 $NPV = 0$，则公式 (19.9) 可改写为：

$$CF\left[\sum_{t=1}^{N} \frac{1}{(1+k)^t}\right] = I. \quad (19.9')$$

将公式 (19.5) 中定义的 CF 代入公式 (19.9')，我们可以得到资本预算的盈亏平衡点（$Q^*$）为：

$$Q^* = \left\{ \frac{[I - (dep)\tau] / (1 - \tau)}{\sum_{t=1}^{N} 1/[(1+k)^t]} \right\} \left( \frac{1}{p - v} \right). \quad (19.10)$$

NPV 法应用于盈亏平衡分析的实际案例可参考 Reinhardt (1973) 以及 Lee and Lee (2017) 的第 13 章。

### 19.4.5 获利指数法

获利指数与净现值法非常相似。PI 通过将现金流的贴现值除以初始投资额来计算，得出每美元支出的现值：

$$PI = \frac{\sum_{t=1}^{N} [CF_t / ((1+k)^t)]}{I}. \quad (19.11)$$

如果 PI 大于 1，则项目应被接受；如果 PI 等于 1，公司应对其接受与否无差异。应首先接受 PI 大于 1 中最高的项目。显然，PI 与 NPV 法一样，考虑了货币的时间价值和正确的财务现金流。此外，除非是为互斥项目排序和/或存在资本配给限制，PI 法和 NPV 法将得出相同的决策。在考虑互斥项目时，PI 法可能导致与 NPV 法不同的决策。

例如：

| 项目 | 初始支出 | 现金流入现值 | NPV | PI |
| :--- | :--- | :--- | :--- | :--- |
| A | 100 | 200 | 100 | 2 |
| B | 1000 | 1300 | 300 | 1.3 |

项目 A 和 B 是互斥项目。与项目 B 相比，项目 A 具有较低的 NPV 和较高的 PI。这将导致使用 PI 法选择项目 A，而使用 NPV 法选择项目 B。在此示例中，由于投资规模不同，NPV 和 PI 的排序不同：NPV 扣除了初始支出，而 PI 法是除以原始成本。因此，不同的初始投资可能导致两种方法排序出现差异。

希望最大化其绝对现值而非百分比回报的公司会更倾向于项目 B，因为项目 B 的 NPV（300 美元）大于项目 A 的 NPV（100 美元）。因此，在必须做出互斥选择且项目规模不同的情况下，PI 法不应被用作投资价值的衡量标准。换句话说，如果不存在其他投资机会，那么在这种情况下，NPV 将是更优的方法，因为在 NPV 标准下，排名最高的投资项目（NPV 最大的那个）将为股东财富增加最多的价值。由于这是公司所有者的目标，NPV 将导致更准确的决策。

管理者对替代性资本预算方法及相关实务问题的看法将在附录 19.1 中介绍。

## 19.5 资本配给决策

本节我们将讨论一个资本预算问题，即在相互竞争的经济上可行的项目之间分配稀缺的资本资源，由于资本（或其他）限制，并非所有项目都能实施。这类问题通常被称为“资本配给”。在本节中，我们将展示如何使用线性规划来做出资本配给决策。

## 19.5.1 线性规划的基本概念

线性规划是一种数学技术，用于寻找企业在稀缺资源分配给相互竞争的活动时，问题的最优解。从数学上讲，线性规划能够解决的问题类型是：企业要最大化（或最小化）的目标以及限制企业行动的约束条件，都是所涉及决策变量的线性函数。因此，使用线性规划作为财务决策工具的第一步，是以线性规划的形式对面临的问题进行建模。构建线性规划模型，必须遵循以下步骤。

首先，确定企业问题中涉及的可控决策变量。其次，定义要最大化或最小化的目标或标准，并将其表示为可控决策变量的线性函数。在金融领域，目标通常是最大化利润贡献或企业市场价值，或最小化生产成本。

第三，定义约束条件，并将其表示为决策变量的线性方程或不等式。这通常涉及：(a) 确定约束中涉及的稀缺资源的容量；(b) 推导这些容量与决策变量之间的线性关系。

用符号表示，如果 X₁, X₂, ..., Xₙ 代表产出数量，则线性规划模型的一般形式为：

```
最大化（或最小化） Z = c₁X₁ + c₂X₂ + ··· + cₙXₙ, (19.12)

约束条件：a₁₁X₁ + a₁₂X₂ + ··· + a₁ₙXₙ ≤ b₁
          a₂₁X₁ + a₂₂X₂ + ··· + a₂ₙXₙ ≤ b₂
          ...
          aₘ₁X₁ + aₘ₂X₂ + ··· + aₘₙXₙ ≤ bₘ

          Xⱼ ≥ 0, (j = 1,2,...,n).
```

这里，Z 代表要最大化（或最小化）的目标，即利润或市场价值（或成本）；c₁, c₂, ..., cₙ 和 a₁₁, a₁₂, ..., aₘₙ 分别是与利润贡献和投入相关的常数系数；b₁, b₂, ..., bₘ 是企业约束资源的容量。最后一个约束确保待确定的决策变量为非负数。

关于线性规划模型，有几点需要注意。首先，根据问题的不同，约束条件也可以用等号（=）或大于等于号（≥）表示。其次，决策变量的解值是可分的，即解允许 x(j) = 1/2, 1/4 等。如果此类分数值不可能，则可以应用相关的整数规划技术，该技术仅产生整数解。第三，假定常数系数是已知且确定的（固定的）。如果系数具有概率分布，则必须使用各种随机规划方法之一。下面将给出线性规划应用于资本配给和资本预算领域的示例。

## 19.5.2 资本配给

XYZ 公司在同一产品线内生产产品 A、B 和 C，去年总销售额为 3700 万美元。最高管理层采纳了股东财富最大化的目标，对他们而言，这体现为股东价格的上涨。Wickwire 计划用内部或外部股权为所有未来项目融资；从股权市场获得的资金取决于该时期股票市场的股价。

向财务委员会提出了三个新项目，其预测的税后年净资金流量如下：

| 项目 | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| X | -100 | 30 | 30 | 60 | 60 | 60 |
| Y | -200 | 70 | 70 | 70 | 70 | 70 |
| Z | -100 | -240 | -200 | 400 | 300 | 300 |

这三个项目都涉及为成熟产品线的节能设备融资；采用任何一个项目并不妨碍采用其他项目。使用 12% 的贴现率，已准备了以下净现值计算：

| 投资 | 净现值 |
| --- | --- |
| X | 65.585 |
| Y | 52.334 |
| Z | 171.871 |

此外，财务人员计算了当年及未来两年可用的最大内部生成资金，不包括当前考虑的项目所产生的任何现金。

| 第 0 年 | 第 1 年 | 第 2 年 |
|---|---|---|
| $300 | $70 | $50 |

假设股市严重低迷，因此无法进行外部融资，问题是在允许项目分数化的情况下，应选择这三个项目中的哪一个。

问题本质上涉及将公司可用资本配给给三个相互竞争的项目，以使股价最大化。因此，假设风险调整后的贴现率为 12%，目标函数变为

最大化 V = 65.585X + 52.334Y + 171.871Z + 0C + 0D + 0E,

其中 V 代表从项目中实现的总现值，C、D 和 E 分别代表第 0、1 和 2 期的闲置资金。第 0 期的约束必须确保用于资助项目的资金不超过可用资金。因此，

100X + 200Y + 100Z + C + 0D + 0E = 300.

在此约束中，C 代表第 0 期项目支付后未使用的任何闲置资金。类似地，对于第 1 期和第 2 期，

-30X - 70Y + 240Z - C + D + 0E = 70,
-30X - 70Y + 200Z + 0C - D + E = 50.

这里，-D 和 -E 包含在第二个和第三个约束中，确保一个时期未使用的闲置资金结转到下一个时期。此外，为了防止程序反复只选择一个项目（“最佳”项目）直到资金耗尽，需要三个额外的约束：

X ≤ 1, Y ≤ 1, Z ≤ 1.

该模型的解为 V = $208,424。使用 Excel 求解此线性规划的过程在附录 19A 中说明。

为了说明在任何时期放宽资金约束的价值（公司愿意为额外融资支付的最高金额），下面给出了资金约束的影子价格：

| 资金约束 | 影子价格 |
|---|---|
| 第 1 期 | 0.4517 |
| 第 2 期 | 0.4517 |
| 第 3 期 | 0.0914 |

应当注意，在解决资本配给问题时，需要与 X ≤ 1、Y ≤ 1 和 Z ≤ 1 相关的约束。如果移除这些约束，我们将得到 X = 2.4074, Y = 0, 和 Z = 0.5926。Copeland 等人 (2004) 和 Weingartner (1963, 1977) 讨论了这个问题。

因此，线性规划是一种有价值的数学工具，可用于在需要资金配给时解决资本预算问题。此外，银行业已使用对偶性来确定资金的资本成本。线性规划方法与其他用于资金成本计算的方法之间的相对优缺点仍然是进一步研究的主题。附录 19.1 展示了如何使用 Excel 程序来解决此类用于资本配给的线性规划模型。

我们讨论了一种在确定性条件下进行资本预算决策的替代方法；此外，我们展示了如何使用线性规划模型执行资本配给。通过使用净现值法，我们将在接下来的两节中讨论不确定性下的两种替代资本预算方法。

## 19.6 统计分布法

资本预算经常结合概率论的概念。为了说明，考虑两个项目——项目 x 和项目 y——以及任何给定时间的三种经济状态——繁荣、正常和衰退。对于每种状态，我们可以计算其发生概率并估计各自的回报，如表 19.2 所示。

项目 x 和 y 的预期回报可以通过公式 19.13 计算：

k̄ = Σ kᵢpᵢ (19.13)
k̄ₓ = 6.25% + 7.50% + 1.25% = 15.00%
k̄ᵧ = 10% + 7.50% - 2.50% = 15.00%

这些回报的标准差可以通过公式 19.14 求得

σ = √[Σᵢ₌₁ⁿ (kᵢ - k̄)²pᵢ] (19.14)
σₓ = [(.25 - .15)²(.25) + (.15 - .15)²(.50) + (.05 - .15)²(.25)]¹/² = 7.07%
σᵧ = [(.40 - .15)²(.25) + (.15 - .15)²(.50) + (-.10 - .15)²(.25)]¹/² = 17.68%

## 19.6.1 现金流量的统计分布

根据本章的公式（19.2），净现金流入量的公式可以明确地定义为 $C_t = CF_t - \tau_c(CF_t - dep_t - I_t)$，其中 $CF_t = [Q_t(P_t - V_t)]$；$C_t$ = 第 $t$ 期的净现金流量；$Q_t$ = 生产和销售数量；$P_t$ = 价格；$V_t$ = 可变成本；$dep_t$ = 折旧；$\tau_c$ = 税率；$I_t$ = 利息费用。对于这个公式，净现金流量是一个随机数，因为 $Q$、$P$ 和 $V$ 并非确切已知。我们可以假设净现金流量 $C_t$ 服从正态分布。如果两个项目的预期现金流或回报（由预期值确定，见公式19.9）相同，那么仅基于回报来选择时，我们可能对任一项目都无差异。然而，如果我们也考虑风险，就能更准确地了解预期的分布类型，如图19.1所示。引入风险后，公司不一定对两个具有相同净现值的投资方案无差异。在不确定条件下进行资本预算分析时，应同时估算净现值及其标准差（$\sigma_{NPV}$）。不确定条件下的净现值定义为：

$$NPV = \sum_{t=1}^{N} \frac{\tilde{C}_t}{(1+k)^t} + \frac{S}{(1+k)^N} - I_o$$ (19.15)

其中 $\tilde{C}_t$ = 第 $t$ 期不确定的净现金流量；$k$ = 风险调整折现率；$S_t$ = 残值；$I_o$ = 初始支出。

净现值分布的均值及其标准差定义为：

$$NPV = \sum_{t=1}^{N} \frac{\bar{C}_t}{(1+k)^t} + \frac{S}{(1+k)^N} - I_o$$ (19.16)

$$\sigma_{NPV} = \left[ \sum_{t=1}^{N} \frac{\sigma_t^2}{(1+k)^{2t}} \right]^{\frac{1}{2}}$$ (19.17)

这适用于相互独立（$\rho = 0$）的现金流量。公式19.16和19.17的一般化情况在附录19.2中探讨。

**示例 19.1** 一家公司正在考虑两条新产品线，项目A和项目B，它们具有相同的寿命、平均回报和残值，如表19.3所示。在确定性方法下（本章），两个项目将具有相同的净现值：

$$NPV_A = NPV_B = \sum_{t=1}^{5} \frac{\bar{C}_t}{(1+k)^t}$$

$$NPV = 20(PVIF_{10\%,1}) + 20(PVIF_{10\%,2}) + 20(PVIF_{10\%,3}) + 20(PVIF_{10\%,4}) + 20(PVIF_{10\%,5}) - 60 + 5(PVIF_{10\%,5})$$
$$= 20(.9091) + 20(.8264) + 20(.6830) + 20(.6209) - 60 + 5(.6209)$$
$$= 19.90$$

然而，由于项目A现金流量的标准差大于项目B，因此项目A的风险高于项目B。这种差异只能通过使用统计分布方法来明确评估。为了考察两个项目之间的风险，我们可以计算它们净现值的标准差。如果现金流量在时间上完全正相关，则净现值的标准差（$\sigma_{NPV}$）可以简化为$^1$

$$\sigma_{NPV} = \sum_{t=1}^{N} \frac{\sigma_t}{(1+k)^t}$$ (19.17a)

$$\sigma_{NPV(A)} = (\$4)(PVIF_{10\%,1}) + (\$4)(PVIF_{10\%,2}) + \dots + (\$4)(PVIF_{10\%,5})$$
$$= (4)(.9091) + (4)(.8264) + (4)(.7513) + (4)(.6830) + (4)(.6209)$$
$$= 15.16 \text{ or } \$15,160$$

$$\sigma_{NPV(B)} = (\$2)(PVIF_{10\%,1}) + (\$2)(PVIF_{10\%,2}) + \dots + (\$2)(PVIF_{10\%,5})$$
$$= (2)(.9091) + (2)(.8264) + (2)(.7513) + (2)(.6830) + (2)(.6209)$$
$$= 7.58 \text{ or } \$7,580$$

在净现值相同的情况下，项目B的现金流量每年将波动7,580美元，而项目A的将波动15,160美元。因此，在回报相同的情况下，项目B将更受青睐，因为它的风险较小。

Lee and Wang (2010) 提供了模糊实物期权估值方法，以解决不确定环境下的资本预算决策。在Wang and Lee的模型框架中，概率的概念被用于描述基于模糊数的估计现金流下的模糊事件，这能更好地反映项目中的不确定性。通过使用模糊实物期权估值，管理者可以选择模糊项目，并在资本预算有限的假设下确定放弃项目的最佳时机。Lee and Lee (2017) 在第14章对此进行了详细讨论。

$^1$ 公式19.17a是公式19.19的特殊情况。

## 19.7 模拟方法

模拟是进行不确定条件下资本预算决策的另一种方法。在不确定的情况下，与资本预算决策相关的每个变量都可以被视为随机变量。面对如此多的随机变量，使用经济或财务模型可能难以或无法获得最优解。

任何商业决策问题的模型，如果它能够复制或模拟商业问题及环境，就可以用作模拟模型。然而，真正的模拟模型旨在生成替代方案，而不是寻找最优解决方案。然后通过审查这些替代方案的结果来做出决策。模拟模型的另一个方面是，它关注于公司运营的细节，无论是实物还是财务方面，并研究此类系统随时间推移的运作情况。模拟也是观察实际系统如何运作并展示重要变量影响的有用工具。

当不确定或随机变量在系统运行中扮演关键角色时，不确定性将被包含在模拟中，这种模型被称为*概率模拟*。其对应物*确定性模拟*则不包含不确定性。

解释模拟最简单的方法是展示一个简单的模拟问题并讨论其如何应用。

**示例 19.2** 一家小型机械制造公司的生产经理想要评估公司机器零件的每周订购策略。当前方法是订购与上周相同的需求量。然而，经理认为这不是最有效或最具生产力的方法。组装某特定产品的零件成本为每台机器20美元，每台机器售价为60美元。零件在周五早上订购，并在周一早上收到。

根据经验，经理知道其分销商每周大约售出300到750台机器，并已在表19.4中将此需求制表。

经理正在考虑两种行动方案：(1) 订购过去的需求量，或 (2) 基于产品过去每周需求量的预期值进行订购，在本例中为

```
(350)(.10) + (450)(.30) + (550)(.20) + (680)(.30) + (750)(.10) = 550台
```

经理希望比较这些方案的结果。当前程序——订购上周的需求量——将被指定为方案A，第二个程序为方案B。定义如下：

### 表 19.4 每周需求信息

| 每周需求 | 相对频率 |
|---|---|
| 350台 | 0.10 |
| 450 | 0.30 |
| 550 | 0.20 |
| 650 | 0.30 |
| 750 | 0.10 |
| | 1.0 |

```
方案A: $Q_n = D_{n-1}$

方案B: $Q_n = 550$
```

其中 $Q_n$ = 第 $n$ 天的订购量，$D_{n-1}$ = 上周的需求量。可以如下方式将这些方案与该特定机器的公司每周利润进行比较：

```
$P_n = (S_n \times P_n) - (Q_n \times C)$          (19.14)
```

其中 $P_n$ = 第 $n$ 周的利润；$S_n$ = 第 $n$ 周的销售量；$P$ = 每台机器的售价；$Q_n$ = 第 $n$ 周末订购的数量；$C$ = 每台机器的成本。

为了进一步为模拟准备此问题，必须有一种方法生成每周需求以比较这两个方案。为此，我们将使用概率分布和随机数表。相对频率值必须与概率相关联。然后，特定的数字或数字组被附加到每个概率值，以反映从00到99的数字中对应于每个概率条目的比例。在我们的示例中，数字00到09代表10%的数字，10-30代表其中的30%，40-59代表20%，以此类推。表19.5描述了本问题的相对频率、对应概率和相关随机数。

表19.6是一个均匀分布的随机数表。

我们可以轻松地进行手动模拟，以确定方案A或B哪个最适合公司的规划和生产需求。基本程序如下：

### 表 19.5 每周需求及其概率

| 每周需求 | 相对频率 | 概率 | 随机区间 |
|---|---|---|---|
| 350 | .10 | .10 | 00-09 |
| 450 | .30 | .30 | 10-39 |
| 550 | .20 | .20 | 40-59 |
| 650 | .30 | .30 | 60-89 |
| 750 | .10 | .10 | 90-99 |

表 19.2 均值和标准差

| 经济状态 | 状态概率 (p_i) | 回报 (k_i) | k_ip_i |
| :--- | :--- | :--- | :--- |
| **项目 X** | | | |
| 繁荣 | .25 | 25% | 6.25% |
| 正常 | .50 | 15% | 7.50% |
| 衰退 | .25 | 5% | 1.25% |
| | 1.00 | | 15.00% |
| 标准差 = σ_x = 7.07% | | | |
| **项目 Y** | | | |
| 繁荣 | .25 | 40% | 10.00% |
| 正常 | .50 | 15% | 7.5% |
| 衰退 | .25 | -10% | -2.5% |
| | 1.00 | | 15.00% |
| 标准差 = σ_y = 17.68% | | | |

图 19.1 项目 X 和 Y 的统计分布

表19.2中的数据可用于绘制项目X和Y的直方图，如图19.1所示。如果我们假设收益率（k）是连续且正态分布的，那么图19.1a可以绘制为图19.1b。统计概率分布的概念可以与资本预算相结合，推导出用于选择风险投资项目的统计分布方法。两个项目的预期回报均为15%，但由于项目Y的分布更平坦，数值范围更广，因此它是风险更高的项目。项目X具有正态分布，其值更集中在15%的预期回报率附近，因此更稳定。

表 19.3 现金流量以千美元显示

| 年份 | 项目 A | | 项目 B | |
| :--- | :--- | :--- | :--- | :--- |
| | 现金流量 | 标准差 | 现金流量 | 标准差 |
| 0 | ($60) | | ($60) | |
| 1 | $20 | 4 | $20 | 2 |
| 2 | 20 | 4 | 20 | 2 |
| 3 | 20 | 4 | 20 | 2 |
| 4 | 20 | 4 | 20 | 2 |
| 残值 | $5 | | $5 | |
| 假设折现率为 10% | | | | |## 19.6 均匀分布随机数表

表19.6 均匀分布随机数

| 06,433 | 80,674 | 24,520 | 18,222 | 10,610 | 05,794 | 37,515 | 48,619 | 02,866 |
| 39,208 | 47,829 | 72,648 | 37,414 | 75,755 | 01,717 | 29,899 | 78,817 | 03,500 |
| 89,884 | 59,051 | 67,533 | 08,123 | 17,730 | 95,862 | 08,034 | 19,473 | 03,071 |
| 61,512 | 32,155 | 51,906 | 61,662 | 64,130 | 16,688 | 37,275 | 51,262 | 11,569 |
| 99,653 | 47,635 | 12,506 | 88,535 | 36,553 | 23,757 | 34,209 | 55,803 | 96,275 |
| 95,913 | 11,045 | 13,772 | 76,638 | 48,423 | 25,018 | 99,041 | 77,529 | 81,360 |
| 55,804 | 44,004 | 13,112 | 44,115 | 01,691 | 50,541 | 00,147 | 77,685 | 58,788 |
| 35,334 | 82,410 | 91,601 | 40,617 | 72,876 | 33,967 | 73,830 | 15,405 | 96,554 |
| 59,729 | 88,646 | 76,487 | 11,622 | 96,297 | 24,160 | 09,903 | 14,041 | 22,917 |
| 57,383 | 89,317 | 63,677 | 70,119 | 94,739 | 25,875 | 38,829 | 68,377 | 43,918 |
| 30,574 | 06,039 | 07,967 | 32,422 | 76,791 | 39,725 | 53,711 | 93,385 | 13,421 |
| 81,307 | 13,314 | 83,580 | 79,974 | 45,929 | 85,113 | 72,208 | 09,858 | 52,104 |
| 02,410 | 96,385 | 79,007 | 54,039 | 21,410 | 86,980 | 91,772 | 93,307 | 34,116 |
| 18,969 | 87,444 | 52,233 | 62,319 | 08,598 | 09,066 | 95,288 | 04,794 | 01,534 |
| 87,803 | 80,514 | 66,800 | 62,297 | 80,198 | 19,347 | 73,234 | 86,265 | 49,096 |
| 68,397 | 10,538 | 15,438 | 62,311 | 72,844 | 60,203 | 46,412 | 05,943 | 79,232 |
| 28,520 | 54,247 | 58,729 | 10,854 | 99,058 | 18,260 | 38,765 | 90,038 | 94,200 |
| 44,285 | 09,452 | 15,867 | 70,418 | 57,012 | 72,122 | 36,634 | 97,283 | 95,943 |
| 80,299 | 22,510 | 33,517 | 23,309 | 57,040 | 29,285 | 07,870 | 21,913 | 72,958 |
| 84,842 | 05,748 | 90,894 | 61,658 | 15,001 | 94,055 | 36,308 | 41,161 | 37,341 |

1.  从表19.6中抽取一个随机数。具体从表中的什么位置抽取并不重要，只要抽取模式是一致且不变的即可；例如，抽取第1行的前两个数，然后是第2行，第3行，依此类推。
2.  在表19.5中，找到与从表19.6中选定的随机数相关联的随机数区间。
3.  找到对应于该随机数（RN）的每周需求量（$D_n$）。
4.  计算销售量（$S_n$）。如果 $D_n > Q_n$，则 $S_n = Q_n$；如果 $D_n < Q_n$，则 $S_n = D_n$。
5.  计算每周利润 [$P_n = (S_n P) - (Q_n C)$]。
6.  重复步骤1至5，直到模拟了20周。

上述过程的结果总结于表19.7中。表19.7有九列。a列代表周，b列代表随机数，c列代表每周需求量，d列代表备选方案A在第n周的订购量，e列代表备选方案A的销售量，f列代表备选方案A在第n周的利润，g列代表备选方案B在第n周的订购量，h列代表备选方案B的销售量，i列代表备选方案B在第n周的利润。

我们现在解释b列中的随机数是如何获得的。前9个随机数取自表19.6第1行随机数的前两位。接下来的9个数字取自表19.6第6行随机数的前两位。最后3个随机数来自表19.6第11行前三个随机数的前两位。c列是第n周的需求量。第0周的需求量为550，这是表19.5中的平均值。第一个随机数06位于表19.5的第一个随机数区间内，因此需求量为350。第二个随机数80位于表19.5的第四个随机数区间内，因此需求量为650。类似地，我们可以得到c列中的其他需求量。d列代表备选方案A的订购量，它代表前一周的需求量。e列和h列分别代表备选方案A和B在第n周的销售量。这个销售数字是根据上面提到的程序4确定的。g列代表备选方案B的每周订购量，它是表19.5中的平均值（550）。f列和i列分别代表备选方案A和B的每周利润，是使用公式（19.14）计算得出的。

通过模拟，我们可以看到，由于库存中会有更少的零件，该公司每周平均多赚667美元，这使得备选方案B优于备选方案A。这是因为每周大约多销售了29台机器。通过对这两种订货技术的模拟，我们发现备选方案B是两者中更好的选择，但不一定是最佳选择。我们还可以对其他类型的决策方案进行模拟，并从中选择。

模拟模型是对真实系统的表示，其中系统的元素通过算术或逻辑过程来描述。然后，这些过程要么如例19.2所示手动执行，要么（对于更复杂的模型）使用计算机来执行，以检验系统的动态特性。对系统实际运行的模拟测试了特定系统的性能。因此，模拟模型必须为每种情况量身定制。

表19.7 备选方案A和B的模拟结果

| 周 | RN | Dₙ | 备选方案A | | | 备选方案B | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | | | Qₙ | Sₙ | Pₙ (A) | Qₙ | Sₙ | Pₙ (B) |
| (a) | (b) | (c) | (d) | (e) | (f) | (g) | (h) | (i) |
| 0 | | 550 | – | – | – | – | – | – |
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
| 总计 | | 11,200 | 11,050 | 9,250 | $336,000 | 11,550 | 9,550 | $350,000 |
| 周平均 | | 533.3 | 526.2 | 440.5 | $16,000 | 550 | 469 | $16,667 |

例19.2是一个具体的生产管理问题，并作为手动模拟的学习工具。模拟模型已开发用于资本预算决策，通过例19.2，我们可以看到此类模型如何在财务分析和规划层面得到利用。

复杂性和所获得的见解不足以证明付出努力是值得的。此外，为了便于建模，我们使用均匀分布来描述指定范围内任何特定结果的概率。通过为9个随机变量中的每一个设定固定的范围，我们实际上并未允许每个可能结果的概率发生变化，但变化概率的精神已融入模拟方法中。我们模型的一个进一步限定是，设施的寿命被限制为一个整数值，其范围在表19.8的底部指定。

## 19.7.1 模拟分析与资本预算

下面的例子展示了如何将Hertz（1964, 1979）开发的模拟模型用于资本预算。这里我们考虑一家打算推出新产品的公司；认为决定项目价值的11个输入变量如表19.7所示。在这些输入中，变量1-9被指定为随机变量（即它们的发生没有预设的顺序或序列），范围如表中所列。我们本可以为变量10和11添加随机因素，但计算的复杂性和所获得的见解不足以证明付出努力是值得的。

均匀分布密度函数²可以写为

> ² 关于均匀密度函数性质的更详细讨论，参见Hamburg (1983, pp. 100–101)。其他更现实的分布，如对数正态分布和正态分布，可用于改进此类模拟的经验结果。

# 表 19.8 模拟变量

| 变量 | 范围 |
|---|---|
| 1. 市场规模（单位） | 2,500,000–3,000,000 |
| 2. 销售价格（美元/单位） | 40–60 |
| 3. 市场增长率 | 0–5% |
| 4. 市场份额 | 10–15% |
| 5. 总投资需求（美元） | 8,000,000–10,000,000 |
| 6. 设施使用寿命（年） | 5–9 |
| 7. 投资残值（美元） | 1,000,000–2,000,000 |
| 8. 运营成本（美元/单位） | 30–45 |
| 9. 固定成本（美元） | 400,000–500,000 |
| 10. 税率 | 40% |
| 11. 折现率 | 12% |

来源 转引自 Lee (1985, p. 359)
注释 (a) 使用了 Wonnacott 和 Wonacott (1977) 的随机数来确定模拟中变量的值。

首次模拟的运营成本可按如下方式获得：
$$30 + \frac{98}{100}(45 - 30) = 44.7$$

类似的计算方法可用于计算除设施使用寿命之外所有变量的值。由于设施使用寿命限制为整数值，我们使用以下随机数与设施使用寿命之间的对应关系：

| 随机数 | 使用寿命 |
|---|---|
| 01–19 | 5 |
| 20–39 | 6 |
| 40–59 | 7 |
| 60–79 | 8 |
| 90–99 | 9 |
| 00 | 10 |

由于使用寿命的随机数是 02，它在 01–19 的范围内；因此，使用寿命为 5 年。

对于每次模拟，可以使用以下公式计算一系列现金流及其净现值：
$$(sales\ volume)_t = [(market\ size) \times (1 + market\ growth\ rate)^t] \times (market\ share)$$
$$EBIT = (sales\ volume)_t \times (selling\ price - operating\ cost) - (fixed\ cost)$$
$$(cash\ flow)_t = EBIT_t \times (1 - tax\ rate)$$
$$NPV = \sum_{t=1}^{N} \frac{(cash\ flow)_t}{(1 + discount\ rate)^t} - I_0$$
其中 $t$ 代表第 $t$ 年，$N$ 代表使用寿命。

其中 $\beta$ 是变量值的上界，$\alpha$ 是下界。在范围 $\alpha < x < \beta$ 内，函数 $f_x = 1/\beta - \alpha$；在范围 $\beta < x < \alpha$ 内，$f_x = 0$。考虑到这一点，请注意赋值的方式。对于每个连续的输入变量，随机数生成器从 01 到 00（其中 00 是使用 2 位随机数生成器时对 100 的代理）中选择一个值，然后通过考虑相关变量的指定范围和分布，将该值转换为变量值。

对于每次模拟，选择九个随机数。从这些随机数中，为九个关键因素创建一组值。例如，如表 19.9 所示的第一组随机数是 39、73、72、75、37、02、87、98 和 10。选择这些数字的过程与示例 9.2 类似；然而，这些随机数并非基于表 19.6 中呈现的均匀分布随机数。如果我们使用表 19.6 中的随机数，我们可以使用该随机数表第一行的前两位数字，那么随机数就是 06、80、24、18、10、05、37、48 和 02。

首次模拟的市场规模因子值可按如下方式获得：
$$2,500,000 + \frac{39}{100}(3,000,000 - 2,500,000) = 2,695,000$$
首次模拟的销售价格因子值可按如下方式获得：
$$40 + \frac{73}{100}(60 - 40) = 54.6$$

每次模拟的现金流结果列于表 19.10，其中单独显示了每个时期的现金流。现在，我们将讨论首次模拟的现金流是如何计算的。例如，前三个时期的现金流分别为 2,034,382.33、2,116,529.56 和 2,201,525.23。2,034,382.335 可按如下方式计算：
$$(sales\ volume)_1 = [(market\ size) \times (1 + market\ growth\ rate)^t] \times (market\ share)$$
$$= [(2,695,000) \times (1 + 0.036)] \times (13.75\%)$$
$$= 383,902.75$$
$$EBIT_1 = (383,902.75) \times (54.6 - 44.7) - (410,000)$$
$$= 3,390,637.22$$
$$(cash\ flow)_1 = 3,390,637.22 \times (1 - 40\%) = 2,034,382.33$$

表 19.9 模拟

| 变量 | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| VMARK 1 | (39)2,695,000 | (47)2,735,000 | (67)2,835,000 | (12)2,580,000 | (78)2,890,000 | (89)2,945,000 |
| PRICE 2 | (73)$54.6 | (93)$58.6 | (59)$51.8 | (78)$55.6 | (61)$52.2 | (18)$43.6 |
| GROW 3 | (72)3.6% | (21)1.05% | (63).0315 | (03).0015 | (42).021 | (83).0415 |
| SMARK 4 | (75)13.75% | (95)14.75% | (78).139 | (04).102 | (77).1385 | (08).104 |
| TOINV 5 | (37)8,740,000 | (97)9,940,000 | (87)9,740,000 | (61)9,220,000 | (65)9,300,000 | (90)9,800,000 |
| KUSE 6 | (02)5 years | (68)8 years | (47)7 years | (23)6 years | (71)8 years | (05)5 years |
| RES 7 | (87)1,870,000 | (41)1,410,000 | (56)1,560,000 | (15)1,150,000 | (20)1,200,000 | (89)1,890,000 |
| VAR 8 | (98)$44.7 | (91)$43.65 | (22)$33.3 | (58)$38.7 | (17)$32.55 | (18)$32.7 |
| FIX 9 | (10)$410,000 | (80)$480,000 | (19)$419,000 | (93)$493,000 | (48)$448,000 | (08)$408,000 |
| TAX 10 | .4 | .4 | .4 | .4 | .4 | .4 |
| DIS 11 | .12 | .12 | .12 | .12 | .12 | .12 |
| NPV | $197,847.561 | $7,929,874.287 | $12,146,989.579 | $1,169,846.55 | $15,306,345 | $-1,513,820.475 |
| 变量 | 7 | 8 | 9 | 10 | | |
| VMARK 1 | (26)2,630,000 | (60)2,800,000 | (68)2,840,000 | (23)2,615,000 | | |
| PRICE 2 | (47)$49.4 | (88)$57.6 | (39)$47.8 | (47)$49.4 | | |
| GROW 3 | (94).047 | (17).0085 | (71).0355 | (25).0125 | | |
| SMARK 4 | (06).103 | (36).118 | (22).111 | (79).1395 | | |
| TOINV 5 | (72)9,440,000 | (77)9,540,000 | (76)9,520,000 | (08)8,160,000 | | |
| KUSE 6 | (40)7 years | (43) 7 years | (81) 9 years | | | |
| RES 7 | (62)1,620,000 | (28)1,280,000 | (88)1,880,000 | (71)1,710,000 | | |
| VAR 8 | (47)$37.05 | (31)$34.65 | (94)$44.1 | (58)$38.7 | | |
| FIX 9 | (68)$468,000 | (06)$406,000 | (76)$476,000 | (56)$456,000 | | |
| TAX 10 | .4 | .4 | .4 | .4 | | |
| DIS 11 | .12 | .12 | .12 | .12 | | |
| NPV | $11,327,171.67 | $839,650.211 | $-6,021,018.052 | $563,687.461 | | |

来源 转引自 Lee and Lee (2017, p. 685)
注释 变量的定义可在表 19.8 中找到。

$$(sales\ volume)_2 = [(market\ size) \times (1 + market\ growth\ rate)^t] \times (market\ share)$$
$$= [(2,695,000) \times (1 + 0.036)^2] \times (13.75\%)$$
$$= 397,732.249$$
$$EBIT_2 = (397,732.249) \times (54.6 - 44.7) - (410,000)$$
$$= 3,527,549.27$$
$$(cash\ flow)_2 = 3,527,549.27 \times (1 - 40\%) = 2,116,529.56$$

$$(sales\ volume)_3 = [(market\ size) \times (1 + market\ growth\ rate)^t] \times (market\ share)$$
$$= [(2,695,000) \times (1 + 0.036)^3] \times (13.75\%)$$
$$= 412,041.285$$
$$EBIT_3 = (412,041.285) \times (54.6 - 44.7) - (410,000)$$
$$= 3,669,208.72$$
$$(cash\ flow)_3 = 3,669,208.72 \times (1 - 40\%) = 2,201,525.23$$

在表 19.10 中，对于第一次、第六次和第十次模拟，我们计算了五个时期的现金流。对于第二次和第五次模拟，我们计算了八个时期的现金流。对于第三次、第七次和第八次模拟，我们计算了七个时期的现金流。对于第四次模拟，我们计算了六个时期的现金流。最后，对于第九次模拟，我们计算了九个时期的现金流。

每次模拟的净现值在表 19.9 所列的输入值下给出。根据这些净现值数据，我们可以计算出平均净现值和标准差，从而分析该项目的风险和回报状况。

表 19.10

| 时期 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|--------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| 1 | 2,034,382.335 | 3,368,605.531 | 4,260,506.327 | 2,376,645.064 | 4,549,425.961 | 1,841,398.655 | 1,820,837.760 | 4,344,679.668 | 439,076.864 | 2,097,642.448 |
| 2 | 2,116,529.563 | 3,406,999.889 | 4,402,631.377 | 2,380,653.731 | 4,650,608.707 | 1,927,975.899 | 1,919,614.735 | 4,383,680.045 | 464,802.893 | 2,127,282.979 |
| 3 | 2,201,525.239 | 3,445,797.388 | 4,549,233.365 | 2,384,668.412 | 4,753,916.289 | 2,018,146.099 | 2,023,034.228 | 4,423,011.926 | 491,442.196 | 2,157,294.016 |
| 4 | 2,289,636.147 | 3,485,002.261 | 4,700,453.316 | 2,388,689.114 | 4,859,393.331 | 2,112,058.362 | 2,131,314.436 | 4,502,681.491 | 519,027.194 | 2,187,680.191 |
| 5 | 2,380,919.049 | 3,524,618.785 | 4,856,436.695 | 2,392,715.848 | 4,967,085.391 | 2,209,867.984 | 2,244,683.815 | 4,502,681.491 | 547,591.459 | 2,218,446.194 |
| 6 |  |  | 3,564,651.282 | 5,017,333.551 | 2,396,748.622 | 5,077,038.985 | 2,363,381.554 | 4,543,024.884 | 577,169.756 |  |
| 7 |  |  | 3,605,104.120 | 5,183,298.658 |  | 5,189,301.603 | 2,487,658.087 | 4,583,711.195 | 607,798.082 |  |
| 8 |  |  | 3,645,981.714 |  |  | 5,303,921.737 |  |  | 639,513.714 |  |
| 9 |  |  |  |  |  |  |  |  | 672,355.251 |  |

如我们所见，该项目的净现值可能从 -600 万美元到 +1500 万美元不等，具体取决于可能发生的随机事件组合。平均净现值为 4,194,647.409 美元，标准差为 6,618,476.469 美元。这表明有 70% 的概率净现值将大于 0。此外，我们可以利用这个平均净现值及其标准差来计算净现值的区间估计。换句话说，通过模拟，我们可以得到净现值的区间估计，这在统计分布法和决策树法中都曾使用过。

此外，如果我们改变随机变量的范围或分布，我们就可以进行敏感性分析，以研究某个输入因素的变化对投资项目风险和回报的影响。

同时，通过使用敏感性分析，我们本质上分解了任何项目所涉及的不确定性，从而突出了决策者在预测中应主要关注哪些对分析至关重要的变量。从模拟分析中获得的信息对于帮助决策者更准确地评估高风险资本投资非常有价值。

# 19.8 总结

第 19.3、19.4 和 19.5 节探讨了与确定性条件下的资本预算决策相关的重要概念和方法。在探讨不同的资本预算方法之前，讨论了现金流估算方法。本章还讨论了基于线性规划的资本配给决策。在本章中，我们也讨论了不确定性以及如何在不确定条件下进行资本预算决策。介绍了处理不确定性的两种方法：统计分布法和模拟法。每种方法都基于净现值法，因此，从理论上讲，使用任何一种方法都应该得到类似的结果。

结果。然而在实际操作中，所用方法将取决于信息的可获得性及其可靠性。

## 附录 19.1：资本配给线性规划模型求解

第一步是选择代表未知数的单元格：X、Y、Z、C、D 和 E。

我使用单元格 B15 代表 X，D15 代表 Y，F15 代表 Z，H15 代表 C，J15 代表 D，L15 代表 E。实际上，你可以根据自己的偏好选择任何单元格来代理这些未知数。

第二步是表达目标函数。

由于我们的目标是最大化 V = 65.585X + 52.334Y + 171.871Z + 0C + 0D + 0E，V 是我们的目标函数。随后我在单元格 B5 中输入了目标函数的表达式："= 65.585*B15 + 52.334 * D15 + 171.871 * F15 + 0 * H15 + 0 * J15 + 0 * L15"。

第三步是输入约束条件的表达式。

我们的第一个约束是 100X + 200Y + 100Z + C + 0D + 0E = 300，因此我在单元格 E6 中输入了等式的左侧表达式 "= 100 * B15 + 200 * D15 + 100 * F15 + 1 * H15 + 0 * J15 + 0 * L15"。

![](img/2631152e20bb00adcf47c6dc0a608814_423_0.png)

我们的第二个约束是 -30X - 70Y + 240Z - C + D + 0E = 70，所以我在单元格 E7 中输入了等式的左侧表达式 "= -30 * B15 + (-70) * D15 + 240 * F15 + (-1) * H15 + 1 * J15 + 0 * L15"。

![](img/2631152e20bb00adcf47c6dc0a608814_424_0.png)

我们的第三个约束是 -30X - 70Y + 200Z + 0C - D + E = 50。因此，我在单元格 E8 中输入了等式的左侧表达式 "= -30 * B15 + (-70) * D15 + 200 * F15 + 0 * H15 + (-1) * J15 + 1 * L15"。

![](img/2631152e20bb00adcf47c6dc0a608814_425_0.png)

此外，我们对 X、Y 和 Z 也有约束：X ≤ 1、Y ≤ 1、Z ≤ 1 且为非负数。我们将在稍后处理它们。第四步是单击"数据"选项卡，然后打开"规划求解"。

![](img/2631152e20bb00adcf47c6dc0a608814_425_1.png)

由于我们的目标函数在单元格 B5 中表达，我们需在"设置目标"处选择"B5"。然后我们选择"最大值"，因为我们希望最大化该函数。

接下来，我们在"通过更改可变单元格"处选择 B15、D15、F15、H15、J15 和 L15，因为我们使用这些单元格来表示未知数 X、Y、Z、C、D 和 E。

![](img/2631152e20bb00adcf47c6dc0a608814_426_0.png)

接下来，我们通过单击"添加"来添加约束条件。

我们的第一个约束在 E6 中表达，因此我们在单元格引用中选择 E6。然后我们让 E6 "=300" 并单击"添加"。

![](img/2631152e20bb00adcf47c6dc0a608814_427_0.png)

我们的第二个约束在 E7 中表达，因此我们在单元格引用中选择 E7。然后我们让 E7 "=70" 并单击"添加"。

![](img/2631152e20bb00adcf47c6dc0a608814_427_1.png)

我们的第三个约束在 E8 中表达，因此我们在单元格引用中选择 E8。然后我们让 E8 "=50" 并单击"添加"。

![](img/2631152e20bb00adcf47c6dc0a608814_427_2.png)

在我们添加完这三个约束条件后，将显示如下界面：

![](img/2631152e20bb00adcf47c6dc0a608814_428_0.png)

对于额外的约束条件（X ≤ 1、Y ≤ 1、Z ≤ 1 且非负），我们继续单击"添加"并如下设置：

添加所有约束条件后，我们应该选择"使无约束变量非负"，因为我们的 X、Y、Z、C、D 和 E 都是非负数。模型设置的最终显示如下：

![](img/2631152e20bb00adcf47c6dc0a608814_428_1.png)

### 添加约束
单元格引用：$D$15
约束：<= 1

### 添加约束
单元格引用：$F$15
约束：<= 1

### 规划求解参数
设置目标：$B$5
目标：最大值
通过更改可变单元格：$B$15, $D$15, $F$15, $H$15, $J$15, $L$15

约束条件：
- $B$15 <= 1
- $E$6 = 300
- $E$7 = 70
- $E$8 = 50
- $F$15 <= 1

使无约束变量非负

选择求解方法：单纯线性规划

求解方法：对于平滑非线性规划求解问题，请选择 GRG 非线性引擎；对于线性规划求解问题，请选择 LP 单纯线性规划引擎；对于非平滑规划求解问题，请选择 Evolutionary 演化引擎。

现在，我们可以单击"求解"以获得最终结果。Excel 将分别在单元格 B15、D15、F15、H15、J15 和 L15 中给出最优权重 X、Y、Z、C、D 和 E，并在单元格 B5 中给出 V 的最大值。结果与示例中所示的解一致。

|   | A   | B          | C | D   | E          | F          | G   | H          | I   | J   | K   | L   |
|---|-----|------------|---|-----|------------|------------|-----|------------|-----|-----|-----|-----|
| 5 | max | 208.4224   |   |     |            |            |     |            |     |     |     |     |
| 6 |     |            |   |     | 300 =      |            | 300 |            |     |     |     |     |
| 7 |     |            |   |     | 70 =       |            | 70  |            |     |     |     |     |
| 8 |     |            |   |     | 50 =       |            | 50  |            |     |     |     |     |
|14 | x   |            |   |     |            |            |     |            |     |     |     |     |
|15 |     |            |   | 1 y | 0.658635 z | 0.630522 c |     | 5.220884 d |     | 0 e |     | 0   |
|16 |     |            |   |     |            |            |     |            |     |     |     |     |

## 附录 19.2：投资决策的决策树方法

决策树是一种构建复杂决策的通用方法，有助于引导用户找到解决方案。它是一种图形工具，描述了决策者可用的行动类型及其后果。

- (1) 决策者应尝试只纳入重要的决策或事件，以防止决策树变得过于"繁茂"；
- (2) 决策树在评估概率时需要决策者进行主观估计；
- (3) 决策树必须按时间顺序构建，以确保事件和决策的正确顺序。

一个决策点由方框或决策节点表示。可用的替代方案由从该节点延伸出的分支表示。圆圈表示事件节点，从该类型节点延伸出的分支代表可能发生的事件类型。

期望货币值通过对每个事件节点，将概率乘以条件利润，然后求和来计算。然后将 EMV 置于事件节点中，代表从该节点产生的所有分支的期望值。

## 示例 19.3

图 19.2 展示了一家向客户销售用于包装罐子和瓶子等物品的纸张和纸板材料的包装公司的决策树。该公司预测，随着收缩包装的出现，其产品可能在十年内过时。公司必须首先决定四种短期计划之一：(1) 不作为，(2) 与一家生产塑料包装的公司建立联系，(3) 收购这样一家公司，或 (4) 开发自己的塑料包装。这四个选项是图 19.2 中从事件节点延伸出的前四个分支。如果公司不作为，其短期利润将与往年大致相同。如果公司决定与另一家公司建立联系，它预计其新塑料生产线有 90% 的成功推出可能性，或有 10% 的失败可能性。如果公司决定收购，它预计有 10% 的可能性遇到法律障碍，例如反垄断法问题；有 30% 的可能性塑料生产线推出不成功；有 60% 的成功机会。如果公司决定自己生产塑料生产线，它预计会遇到更多问题。公司预期有 10% 的可能性在为客户开发完整包装系统时遇到供应商问题，有 30% 的可能性客户不购买新材料，以及在塑料生产线的开发和推出方面有 50% 的成功机会。

图 19.2 的第三列是条件利润，即公司在每组先前的选项和随之发生的事件中预计能获得的利润金额。

**图 19.2** 资本预算决策的决策树

![](img/2631152e20bb00adcf47c6dc0a608814_431_0.png)

在图 19.2 中，事件节点中显示了期望货币值。财务规划者通过选择最高的 EMV（本例中为 76.5 美元）来决定采取何种行动，这在树开头的决策节点中有所指示。绘制在非最优决策分支上的平行线表示从考虑中剔除这些选项。

决策树方法用于资本预算决策的详细说明可在 Lee 和 Lee (2017) 的第 14 章中找到。

## 附录 19.3：Hillier 的不确定性下资本预算统计分布方法

在本章中，我们讨论了 NPV 标准差的计算，(1) 如公式 19.17 所示，当现金流彼此独立时；(2) 如公式 19.17a 所示，当现金流完全正相关时。在任一情况下，协方差项都会从 NPV 的方差方程中消失。现在，我们推导一个通用的 NPV 标准差公式，该公式可用于所有现金流关系。

净现值（NPV）标准差（$\sigma_{NPV}$）的一般方程，其均值为
$$NPV = \sum_{t=1}^{N} \frac{\overline{C}_t}{(1+k)^t} + \frac{\overline{S}_t}{(1+k)^N} - I_0$$
是
$$\sigma_{NPV} = \left[ \sum_{t=1}^{N} \frac{\sigma_t^2}{(1+k)^{2t}} + \sum_{t=1}^{N} \sum_{\tau=1}^{N} W_t W_\tau COV(C_\tau C_t) \right]^{\frac{1}{2}} (\tau \neq t) \quad (19.19)$$
其中 $\sigma_t^2$ = 第 $t$ 期现金流的方差；$W_t$ 和 $W_\tau$ = 第 $t$ 期和第 $\tau$ 期的折现因子（即 $W_t = 1/(1+K)^t$ 和 $W_\tau = 1/(1+K)^\tau$；以及 $COV(C_t, C_\tau) =$ 第 $t$ 期和第 $\tau$ 期现金流之间的协方差（即 $COV(C_t, C_\tau) = \rho_{t\tau}\sigma_\tau\sigma_t$，其中 $\rho_{t\tau}$ = 第 $t$ 期和第 $\tau$ 期现金流之间的相关系数）。

不同时期 $t$ 和 $\tau$ 之间的现金流通常是相关的。因此，$COV(C_t, C_\tau)$ 是估计 $\sigma_{NPV}$ 的一个重要因素。这些现金流关系的大小、符号和程度取决于经济运营状况以及所生产产品或服务的性质。

利用投资组合理论计算一组证券的标准差，我们推导出了公式 19.19，这可以通过一个例子来解释。假设我们有一个三年期的现金流 $C_1, C_2, C_3$，其折现因子为 $W_1, W_2, W_3$。表 19.11 展示了 $\sigma_{NPV}$ 的计算过程。

对角线之和（$W_1^2 \sigma_1^2, W_2^2 \sigma_2^2, W_3^2 \sigma_3^2$）构成了公式 19.19 的第一部分，即
$$\sum_{t=1}^{N} \sum_{\tau=1}^{N} W_t W_\tau COV(C_\tau C_t) \quad t \neq \tau$$

这个计算类似于第 19 章讨论的投资组合方差计算。然而，在投资组合分析中，$W_t$ 代表投资于第 $t$ 种证券的资金百分比，且 $W_t$ 之和等于 1。在 $\sigma_{NPV}$ 的计算中，$W_t$ 代表折现因子。因此，$W_t$ 之和不一定等于 1。

表 19.11 方差-协方差矩阵

|        | W1C1 | W2C2 | W3C3 |
|--------|------|------|------|
| W1C1   | $W_1^2 \sigma_1^2$ | $W_1W_2COV(C_1, C_2)$ | $W_1W_3COV(C_1, C_3)$ |
| W2C2   | $W_1W_2COV(C_2, C_1)$ | $W_2^2 \sigma_2^2$ | $W_2W_3COV(C_2, C_3)$ |
| W3C3   | $W_1W_3COV(C_3, C_1)$ | $W_2W_3COV(C_3, C_2)$ | $W_3^2 \sigma_3^2$ |

公式 19.19 是 $\sigma_{NPV}$ 的一般方程。因此，用于完全相关现金流或独立现金流下 $\sigma_{NPV}$ 的公式 19.17 是从一般公式 19.19 推导出的特例。

Hillier (1963) 结合了相互独立和完全相关的假设，建立了一个 $\sigma_{NPV}$ 模型来处理混合情况。该模型见公式 19.20，它分析了预期现金流是相关现金流和独立现金流组合的投资方案。

$$\sigma = \left[ \sum_{t=1}^{N} \frac{\sigma_{yt}^2}{(1+k)^{2t}} + \sum_{h=1}^{m} \left( \sum_{t=0}^{N} \frac{\sigma_{zt}^h}{(1+k)^t} \right)^2 \right]^{\frac{1}{2}} \quad (19.20)$$
其中 $\sigma_{yt}^2$ = 第 $t$ 期独立净现金流的方差，$\sigma_{zt}^h$ = 第 $t$ 期完全相关现金流流中第 $h$ 条流的标准差。如果 $h = 1$，则公式 19.20 是公式 19.17 和 19.17a 的组合。

## 参考文献

- Ackoff, Russell. “A concept of corporate planning.” Long Range Planning 3.1 (1970): 2–8.
- Copeland, Thomas E., J. Fred Weston, Kuldeep Shastri, Financial Theory and Corporate Policy (4th Edition) Pearson, 2004
- Fama, E.F. and Miller, M.H. (1972) The Theory of Finance. Holt, Rinehart and Winston, New York.
- Fisher, I., **The Theory of Interest**, MacMillan, New York, 1930.
- Hamburg, Morris. “Statistical Analysis for Decision Making. NY: Harcourt Brace Jovanovich.” (1983).
- Hertz, D. B. “Risk Analysis in Capital Investments,” *Harvard Business Review*, 42 (1964, pp. 95–106).
- Hertz, D. B. “Risk Analysis in Capital Investments,” *Harvard Business Review*, 57 (1979, pp. 169–81).
- Hillier, F. S. “The Derivation of Probabilistic Information for the Evaluation of Risky Investments,” *Management Science*, 9 (1963, pp. 443–57).
- Lee, C. F. and J. Lee *Financial Analysis, Planning & Forecasting: Theory Application* (Singapore: World Scientific, 2017).
- Lee, C. F. and S. Y. Wang “A Fuzzy Real Option Valuation Approach to Capital Budgeting Under Uncertainty Environment,” *International Journal of Information Technology & Decision Making*, Volume: 9, Issue: 5, pp. 695–713, 2010.
- Pinches, G. E. “Myopic, Capital Budgeting and Decision Making,” *Financial Management*, 11 (Autumn 1982, pp. 6–19).
- Reinhardt, Uwe E. “BREAK-EVEN ANALYSIS FOR LOCKHEED'S TRI STAR: AN APPLICATION OF FINANCIAL THEORY.” *The Journal of Finance* 28.4 (1973): 821–838.
- Weingartner, H. Martin. “The excess present value index-A theoretical basis and critique.” *Journal of Accounting Research* (1963): 213–224.
- Weingartner, H. Martin. “Capital rationing: n authors in search of a plot,” *The Journal of Finance* 32.5 (1977): 1403–1431.

## 20.1 引言

本章涵盖替代性财务规划模型及其在财务分析和决策中的应用。本章采用的方法让学生有机会将信息（会计、市场和经济学）、理论（经典理论、M & M、CAPM 和 OPM）以及方法论（回归和线性规划）结合起来。

我们首先在第 20.2 节介绍财务规划和分析的流程。接着在第 20.3 节讨论 Warren 和 Shelton 的代数联立方程规划模型。第 20.4 节涵盖线性规划（LP）在财务规划和分析中的应用，第 20.5 节讨论计量经济学方法在财务规划和分析中的应用，第 20.6 节谈论敏感性分析的重要性及其在 Warren 和 Shelton 财务规划模型中的应用。最后，第 20.7 节对本章进行总结。附录 20.1 展示了单纯形法如何在资本配给决策中使用。附录 20.2 描述了用于预测强生公司财务报表和股价的参数输入。附录 20.3 展示了如何使用 Excel 实施 FinPlan 程序的流程。

## 20.2 财务规划和分析的流程

在讨论各种财务规划模型之前，我们必须首先确保理解财务规划过程的全部内容。否则，我们就有将财务规划狭隘地定义为仅仅是数据收集和运行计算机程序的风险。实际上，财务规划涉及一个分析替代性股利、融资和投资策略的过程，预测它们在各种经济环境中的结果和影响，然后决定承担多少风险以及追求哪些项目。因此，财务规划模型仅仅是改进预测以及帮助管理者更好地理解股利、融资和投资决策之间相互作用的工具。

更正式地，我们可以将财务规划过程概述如下：

1.  利用现有的经济、法律、会计、营销和公司政策信息集。
2.  分析公司可选择的股利、融资和投资方案之间的相互作用。
3.  预测当前决策的未来后果，以避免意外事件，并有助于理解当前和未来决策之间的相互作用。
4.  决定公司应采取哪些替代方案，其明确纲要包含在财务计划中。
5.  在这些决策实施后，根据财务计划中设定的目标评估其后续结果。

那么财务规划模型在何处发挥作用呢？为了阐明其在此过程中的作用，请看图 20.1，它展示了一个财务规划模型的流程图。模型的输入是经济和会计信息（在第 2 章讨论）以及市场和政策信息（在第 3、4、5、6、7、8、9、10、11、12、13、14、15、16、17、18、19 和 20 章讨论）。三种替代性的财务规划、分析和预测模型是：(1) 代数联立方程模型，(2) 线性规划模型，和 (3) 计量经济学模型。1 财务规划和预测模型的输出是预计财务报表、预测的每股价格（PPS）、每股收益（EPS）和每股股利（DPS）、新发行的股权和新发行的债务。本质上，其益处在于

> 1 本章讨论了三种替代性的财务规划模型。联立方程模型可以在 Lee 和 Lee (2017) 的第 24 章找到。线性规划模型可以在第 22 和 23 章找到。最后，计量经济学类型的财务规划模型可以在第 26 章找到。本章详细讨论了联立方程模型；然而，另外两个模型仅被简要讨论。有关这两个模型的更多信息，请参见 Lee 和 Lee (2017)。

## 图 20.1 财务规划与预测模型的输入、模型与输出

![](img/2631152e20bb00adcf47c6dc0a608814_434_0.png)

该模型旨在高效、有效地处理信息分析及其与规划过程中未来结果预测的交互。

因此，财务规划模型能够有效提升财务经理在决策过程中所使用信息的深度和广度。此外，在最终计划实施之前，评估后续业绩与财务计划的契合度，能为未来的规划行动提供额外的输入。

任何财务规划模型价值的关键在于其如何构建和设计。也就是说，模型输出的可信度取决于其基础假设和所依据的特定金融理论，以及其对财务规划师的易用性。由于其对财务规划过程，进而对公司未来可能产生重大影响，必须谨慎选择所使用的特定财务规划模型。具体而言，我们可以明确指出，一个有用的财务规划模型应具备以下特征：

1.  模型结果和假设应当具有可信度。
2.  模型应当具有灵活性，以便能够适应和扩展以应对各种情况。
3.  模型应当在技术或性能层面改进当前实践。
4.  模型的输入和输出应当易于用户理解，无需大量额外的知识或培训。
5.  模型应当考虑相互关联的投资、融资、股利和生产决策及其对公司市场价值的影响。
6.  模型应当相对简单，便于用户操作，无需财务以外人员的大量干预和繁琐的输入处理。

基于这些准则，我们现在介绍并讨论联立方程、线性规划和计量经济学财务规划模型，这些模型可用于财务规划和分析。

## 20.3 用于财务规划与分析的代数联立方程方法

在本节中，我们介绍 Warren 和 Shelton (1971) 的财务规划方法，该方法基于*联立方程*概念。该模型名为 FINPLAN，处理的是整体的公司财务规划，而非仅涉及某个规划领域（如资本预算）。FINPLAN 模型的目标并非优化任何事物，而是作为向决策者提供相关信息的工具。该规划模型的优势之一（除其构建方式外）在于，它允许用户模拟改变关于销售、运营比率、市盈率、留存率以及债务权益比等变量的假设所产生的财务影响。

利用联立方程结构来表示公司的投资、融资、生产和股利政策的优势在于，能够增强这些决策领域之间交互作用的分析能力。Warren 和 Shelton (WS) 模型是一个由 20 个方程组成的系统，列示在表 20.1 中。这些方程被划分为对应于销售、投资、融资和每股（对投资者回报）数据的不同子组。描述这些方程相互关系的流程图如图 20.2 所示。

第 13 章阐述的投资、融资和股利相互作用的关键概念是 FINPLAN 模型的基础，我们现在对其进行一些详细探讨。首先，我们讨论模型的输入；其次，我们深入探讨模型中方程的相互作用；第三，我们查看 FINPLAN 模型的输出。

模型的输入如表 20.2B 所示。WS 模型的驱动因素是销售增长估计值 (*GSALS*)。表 20.1 中的方程 (20.1) 显示，*t* 期的销售额是前期销售额乘以 *t* 期销售额增长率的乘积。然后，通过将 *EBIT* 表示为销售额的百分比（如表 20.1 中的等式 (2) 所示），推导出 *EBIT*。然后，通过使用 *CA/SALES* 和 *FA/SALES* 比率，在表中的等式 3 和 4 中推导出流动资产和固定资产。*CA* 和 *FA* 的总和即为该期的总资产。

表中的第 3 部分处理所需资产水平的融资。在等式 6 中，*t* 期的流动负债 (*CL*) 由 *CL/SALES* 比率乘以 *SALES* 得出。等式 20.7 代表所需资金 (*NF*)。FINPLAN 假定在整个规划期内，优先股的数量保持不变。在确定需要什么资金及其来源时，FINPLAN 使用资金来源与运用的会计恒等式。例如，等式 20.7 显示，*t* 期的资产是公司融资需求的基础。如前所述，流动负债是资金来源之一，因此从资产水平中减去。同样，如上所述，优先股是常数，因此也必须减去。在等式 20.7 的第一项 $(A_t - CL_t - PFDSK_t)$ 之后，我们得到必须来自内部来源（留存收益和运营）和长期外部来源（债务和股票发行）的融资。第二项 $(L_{t-1} - LR_t)$ 考虑了在 *t* 期偿还旧债后剩余的未偿还旧债。然后，减去由现有股票和留存收益提供的资金。最后的数量是 *t* 期运营所提供的资金。

一旦确定了运营所需资金，等式 8 指定，在考虑承销成本和新债务产生的额外利息成本后，新资金应来自长期债务和新股票发行。等式 20.9 和 20.10 只是更新债务和权益账户以反映新发行。等式 20.11 更新了留存收益账户。

## 图 20.2 简化财务规划模型流程图

![](img/2631152e20bb00adcf47c6dc0a608814_436_0.png)

(a) 扣除 $\Delta CL_t$ 和 $\Delta PFDSK_t$ 以确定融资需求
(b) 忽略承销费用

## 表 20.1 WS 模型

**第1部分——生成* t* 期的销售额和息税前利润。**
(1) $SALES_t = SALES_{t-1}(1 + GSALS_t)$
(2) $EBIT_t = REBIT_t SALES_t$

**第2部分——生成* t* 期所需总资产**
(3) $CA_t = RCA_t SALES_t$
(4) $FA_t = RFA_t SALES_t$
(5) $A_t = CA_t + FA_t$

**第3部分——为所需资产水平融资**
(6) $CL_t = RCL_t SALES_t$
(7) $NF_t = (A_t - CL_t - PFDSK_t) - (L_{t-1} - LR_t) - S_{t-1} - R_{t-1} - b_t \{(1 - T_t)[EBIT_t - i_{t-1}(L_{t-1} - LR_t)] - PFDIV_t\}$
(8) $NF_t + b_t(1 - T_t)[i'_t NL_t + U'_t NL_t] = NL_t + NS_t$
(9) $L_t = L_{t-1} - LR_t + NL_t$
(10) $S_t = S_{t-1} + NS_t$
(11) $R_t = R_{t-1} + b_t \{(1 - T_t)[EBIT_t - i_t L_t - U'_t NL_t] - PFDIV_t\}$
(12) $i_t = i_{t-1} \left( \frac{L_{t-1} - LR_t}{L_t} \right) + i^{ne} \frac{NL_t}{L_t}$
(13) $\frac{L_t}{S_t + R_t} = K_t$

**第4部分——生成* t* 期每股数据**
(14) $EAFCD_t = (1 - T_t)[EBIT_t - i_t L_t - U'_t NL_t] - PFDIV_t$
(15) $CMDIV_t = (1 - b_t)EAFCD_t$
(16) $NUMCS_t = NUMCS_{t-1} + NEWCS_t$
(17) $NEWCS_t = \frac{NS_t}{(1 - U'_t)P_t}$
(18) $P_t = m_t EPS_t$
(19) $EPS_t = \frac{EAFCD_t}{NUMCS_t}$
(20) $DPS_t = \frac{CMDIV_t}{NUMCS_t}$

*来源* 改编自 Warren and Shelton (1971)

上述系统由 20 个方程和 20 个未知数组成，是“完备的”。该表列出了这些未知数并进行了定义，同时列出了管理层需要提供的参数（输入）。

## 表 20.2 未知数列表和管理层提供的参数列表

| | |
|---|---|
| **A. 未知数** | |
| 1. $SALES_t$ | 销售额 |
| 2. $CA_t$ | 流动资产 |
| 3. $FA_t$ | 固定资产 |
| 4. $A_t$ | 总资产 |
| 5. $CL_t$ | 流动负债 |
| 6. $NF_t$ | 所需资金 |
| 7. $EBIT_t$ | 息税前利润 |
| 8. $NL_t$ | 新债务 |
| 9. $NS_t$ | 新股票 |
| 10. $L_t$ | 总债务 |
| 11. $S_t$ | 普通股 |
| 12. $R_t$ | 留存收益 |
| 13. $I_t$ | 债务利率 |
| 14. $EAFCD_t$ | 可用于普通股股利的收益 |
| 15. $CMDIV_t$ | 普通股股利 |
| 16. $NUMCS_t$ | 流通在外普通股股数 |
| 17. $NEWCS_t$ | 新发行普通股股数 |
| 18. $P_t$ | 每股价格 |
| 19. $EPS_t$ | 每股收益 |
| 20. $DPS_t$ | 每股股利 |
| **B. 由管理层提供** | |
| 21. $SALES_{t-1}$ | 前期销售额 |
| 22. $GSALS_t$ | 可持续增长率 |
| 23. $RCA_t$ | 流动资产占销售额的百分比 |
| 24. $RFA_t$ | 固定资产占销售额的百分比 |
| 25. $RCL_t$ | 流动负债占销售额的百分比 |
| 26. $PFDSK_t$ | 优先股 |
| 27. $PFDIV_t$ | 优先股股利 |
| 28. $L_{t-1}$ | 前期债务 |
| 29. $LR_t$ | 债务偿还 |
| 30. $S_{t-1}$ | 前期普通股 |
| 31. $R_{t-1}$ | 前期留存收益 |
| 32. $b_t$ | 留存率 |
| 33. $T_t$ | 平均税率 |
| 34. $i_{t-1}$ | 前期平均利率 |
| 35. $i^*_t$ | 新债务的预期利率 |
| 36. $REBIT_t$ | 营业收入占销售额的百分比 |
| 37. $U^d_t$ | 债务承销成本 |
| 38. $U^s_t$ | 股权承销成本 |
| 39. $K_t$ | 债务与权益比率 |
| 40. $NUMSCS_{t-1}$ | 前期流通在外普通股股数 |
| 41. $m_t$ | 市盈率 |
| *来源* | 改编自 Warren and Shelton (1971) |

## 第1节：生成第 $t$ 期的销售额和息税前利润

1. $Sales_t = Sales_{t-1} \times (1 + GSALS_t)$
   $= 71,890 \times 1.1267$
   $= 80,998.46$

2. $EBIT_t = REBIT_{t-1} \times Sales_t$
   $= 0.2872 \times 80998.463$
   $= 23,262.76$

## 第2节：生成第 $t$ 期所需总资产

3. $CA_t = RCA_{t-1} \times Sales_t$
   $= 0.9046 \times 80998.463$
   $= 73,271.21$

4. $FA_t = RFA_{t-1} \times Sales_t$
   $= 1.0596 \times 80998.463$
   $= 85,825.97$

5. $A_t = CA_t + FA_t$
   $= 73271.21 + 85825.97$
   $= 159,097.18$

## 第3节：为所需资产水平融资

6. $CL_t = RCL_{t-1} \times Sales_t$
   $= 0.3656 \times 80998.463$
   $= 29,613.00$

7. $NF_t = (A_t - CL_t - PFDSK_t) - (L_{t-1} - LR_t) - S_{t-1} - R_{t-1} - b_t \times \{(1 - T_t)[EBIT_t - i_t(L_{t-1} - LR_t) - PFDIV_t]\} = (159097.181 - 29,613.00 - 0) - (22,442 - 2,223) - 3,120.0 - 110,551 - 0.4788 \times \{(1 - 0.18) \times [23262.76 - 0.0332 \times (22,442 - 2,223)] - 0\} = -13,275.64$

8. $NF_t + b_t(1 - T)[i_{t-1} \times NL_t + U_t^L \times NL_t] = NL_t + NS_t$
   $-13275.64 + 0.4788 \times (1 - 0.18) \times (0.0332NL_t + 0.02 \times NL_t) = NL_t + NS_t$
   $-13275.64 + 0.02089 \times NL_t = NL_t + NS_t$
   (a) $NS_t + 0.97911NL_t = -24,337.4104$

9. $L_t = L_{t-1} - LR_t + NL_t$
   $L_t = 22,442 - 2223 + NL_t$
   (b) $L_t - NL_t = 20,219$

10. $S_t = S_{t-1} + NS_t$
    (c) $-NS_t + S_t = 3,120.0$

11. $R_t = R_{t-1} + b_t\{(1 - T_t)[EBIT_t - i_tL_t - U_t^LNL_t] - PFDIV_t\} = 110,551 + 0.4778 \times \{(1 - 0.18) \times [23,262.76 - i_tL_t - 0.02 \times NL_t] - 0\}$

    将 (12) 代入 (11)
    $R_t = 110,551 + 0.4778 \times \{0.82[23,262.76 - (671.2708 + 0.0368 \times NL_t) - 0.02 \times NL_t]\}$
    $= 119,420.7796 - 0.0223NL_t$
    (d) $119,420.7796 = R_t + 0.0223NL_t$

12. $i_tL_t = i_{t-1}(L_{t-1} - LR_t) + i_{t-1}^{e_t} \times NL_t$
    $= 0.0332 \times (22,442 - 2,223) + 0.0368 \times NL_t$
    $= 671.2708 + 0.0368 \times NL_t$

13. $L_t = (S_t + R_t)K_t$
    $L_t = 0.3187S_t + 0.3187R_t$
    (e) $L_t - 0.3187S_t - 0.3187R_t = 0$

14. $EAFCD_t = (1 - T_t)(EBIT_t - i_tL_t - U^LtNL_t) - PFDIV_t = (1 - 0.18) \times [23,262.75857 - 0.03447 \times 31289.62 - 0.02 \times (11070.62)] - 0 = 18009.49019$

## 第4节：生成第 $t$ 期每股数据

留存收益账户代表了第 $t$ 期运营中可供普通股股东使用的收益部分。具体来说，$b^t$ 是第 $t$ 期的留存率，$(1 - T^t)$ 是税后百分比，它乘以该期间扣除新旧债务利息成本后的收益。由于必须先向优先股股东支付股息，因此必须从可供普通股股东使用的资金中减去优先股股息。等式 20.12 计算公司债务的新加权平均利率。等式 20.13 是第 $t$ 期的新债务权益比。

表 20.1 的第 4 节适用于普通股股东；特别是股息和市场价值。等式 14 代表可供普通股股息使用的收益，它就是公司的税后收益。相应地，等式 15 计算应付给普通股股东的收益。等式 16 更新新发行普通股的数量。

如等式 17 所示，新股数量由新发行股票总额除以扣除发行成本后的股价决定。等式 18 通过股票购买的市盈率 ($m^t$) 确定股价。等式 19 像往常一样，通过将可供普通股股东使用的收益除以流通普通股数量来计算每股收益 (EPS)。等式 20 以类似方式确定股息。

表 20.3、20.4 和 20.5 说明了埃克森公司必要的输入变量设置以及由此产生的预计资产负债表和损益表。如前所述，WS 方程组需要参数输入值，本示例中列于表 20.3。第一列代表输入值，第二列对应变量编号。第三列和第四列涉及所需规划期的开始和结束期。

从表 20.4 和 20.5 中，你可以看到 FINPLAN 模型生成的信息类型。以 2016 年为基年，该模型预测了公司在 2017 至 2020 年期间的规划信息。根据模型的构建、基本假设和输入数据，WS 模型揭示了以下内容：
- 1. 需要进行的投资金额
- 2. 如何为这项投资融资
- 3. 需要支付的股息金额
- 4. 不同政策如何影响公司的市场价值

更重要的是，正如我们将在本章后面探讨的，该模型最大的价值（尤其是对于 FINPLAN）来自于可以进行的敏感性分析。也就是说，通过改变一个或几个输入参数，财务经理可以更好地理解他或她的决策如何相互作用，以及它们将如何影响公司的未来。（敏感性分析将在本章后面更详细地讨论。）

我们已经展示了如何使用 Excel 求解表 20.1 中呈现的 20 个联立方程组，结果如表 20.4 和表 20.5 所示。现在，我们将讨论如何使用表 20.3 中的数据来计算 2017 年第 1 节、第 2 节、第 3 节和第 4 节中的未知变量。

## 表 20.3 FINPLAN 输入参数

| | 数据值 | 变量编号 | 起始期 | 结束期 |
| :--- | :--- | :--- | :--- | :--- |
| 要模拟的年数 | 4 | 1 | 0 | 0 |
| t-1（即 2016 年）的净销售额 | 71,890 | 2 | 0 | 0 |
| 销售额增长率 | 0.1267 | 3 | 1 | 4 |
| 流动资产占销售额的百分比 | 0.9046 | 4 | 1 | 4 |
| 固定资产占销售额的百分比 | 1.0596 | 5 | 1 | 4 |
| 流动负债占销售额的百分比 | 0.3656 | 6 | 1 | 4 |
| 优先股 | 0 | 7 | 1 | 4 |
| 优先股股息 | 0 | 8 | 1 | 4 |
| 2016 年的长期债务 | 22,442 | 9 | 0 | 0 |
| 长期债务偿还（减少额） | 2223 | 10 | 1 | 4 |
| 2016 年的普通股 | 3120 | 11 | 0 | 0 |
| 2016 年的留存收益 | 110,551 | 12 | 0 | 0 |
| 留存率 | 0.4788 | 13 | 1 | 4 |
| 平均税率（所得税/税前利润） | 0.18 | 14 | 1 | 4 |
| 2016 年的平均利率 | 0.0332 | 15 | 0 | 0 |
| 新债务的预期利率 | 0.0368 | 16 | 1 | 4 |
| 营业收入占销售额的百分比 | 0.2872 | 17 | 1 | 4 |
| 债务承销成本 | 0.02 | 18 | 1 | 4 |
| 股本承销成本 | 0.01 | 19 | 1 | 4 |
| 长期债务与权益的比率 | 0.3187 | 20 | 1 | 4 |
| 流通普通股数量 | 2737.3 | 21 | 0 | 0 |
| 市盈率 | 19.075 | 22 | 1 | 4 |

## 表 20.4 预计资产负债表 (2016–2020)

| | 2016 | 2017 | 2018 | 2019 | 2020 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 资产 | | | | | |
| 流动资产 | 0.00 | 73,271.6 | 82,555.56 | 93,015.84 | 104,801.5 |
| 固定资产 | 0.00 | 85,826.43 | 96,701.16 | 108,953.8 | 122,758.9 |
| 总资产 | 0.00 | 159,098 | 179,256.7 | 201,969.6 | 227,560.4 |
| 负债和净资产 | | | | | |
| 流动负债 | 0.00 | 29,613.2 | 33,365.37 | 37,592.96 | 42,356.21 |
| 长期债务 | 22,442.00 | 31,293.56 | 35,258.64 | 39,726.12 | 44,759.66 |
| 优先股 | 0.00 | 0 | 0 | 0 | 0 |
| 普通股 | 3120.00 | -21,298.1 | -18,972.8 | -16,350.1 | -13,392.6 |
| 留存收益 | 110,551.00 | 119,489.3 | 129,605.5 | 141,000.6 | 153,837.1 |
| 负债和净资产总计 | 0.00 | 159,098 | 179,256.7 | 201,969.6 | 227,560.4 |
| 计算的债务/权益比 | 0.0000 | 0.3187 | 0.3187 | 0.3187 | 0.3187 |
| 总债务利率 | 0.0332 | 0.034474 | 0.034882 | 0.035205 | 0.035464 |
| 每股数据 | | | | | |
| 每股收益 | 0.0000 | 7.292306 | 8.205176 | 9.188508 | 10.29033 |
| 每股股息 | 0.0000 | 3.80075 | 4.276538 | 4.78905 | 5.363322 |
| 股价 | 0.0000 | 139.1007 | 156.5137 | 175.2708 | 196.2881 |

## 表 20.5 预计损益表 (2016–2020)

| | 2016 | 2017 | 2018 | 2019 | 2020 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 销售额 | 71,890.00 | 80,998.90 | 91,261.94 | 102,825.38 | 115,853.98 |
| 营业收入 | 0.00 | 23,262.88 | 26,210.43 | 29,531.45 | 33,273.26 |
| 利息支出 | 0.00 | 1078.81 | 1229.90 | 1398.57 | 1587.35 |
| 债务承销佣金 | 0.00 | 221.49 | 123.76 | 133.81 | 145.13 |
| 税前利润 | 0.00 | 21,962.58 | 24,856.77 | 27,999.07 | 31,540.79 |
| 所得税 | 0.00 | 3953.26 | 4474.22 | 5039.83 | 5677.34 |
| 净利润 | 0.00 | 18,009.31 | 20,382.55 | 22,959.24 | 25,863.44 |
| 优先股股息 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 可供普通股股息分配的利润 | 0.00 | 18,009.31 | 20,382.55 | 22,959.24 | 25,863.44 |
| 普通股股息 | 0.00 | 9386.45 | 10,623.39 | 11,966.36 | 13,480.03 |
| 债务偿还 | 0.00 | 2223.00 | 2223.00 | 2223.00 | 2223.00 |
| 实际所需投资资金 | 0.00 | -13,028.02 | 8870.34 | 9715.43 | 10,667.10 |

(b) $-(e)=(f)$
$20,219 = 0.3187S_t + 0.3187R_t - NL_t$

(f) $-0.3187(c)=(g)$
$19,224.656 = 0.3187NS_t - NL_t + 0.3187R_t$

(g) $-0.3187(d)$
$-NL_t + 0.3187NS_t - 0.0071NL_t = -18834.74646$
$-18834.74646 = 0.3187NS_t - 1.0071NL_t$

(h) $-0.3187(a)=(i)$
$-1.0071N_t - 0.3120NL_t = -14603.81$
$NL_t = -14603.81 / 1.31915 = 11070.62$

将 $NL_t$ 代入 (a)
$NS_t = -24114.98745$
将 $NL_t$ 代入 (b)
$L_t = 31289.62094$
将 $NS_t$ 代入 (c)
$S_t = -20994.98745$
将 $NL_t$ 代入 (d)
$R_t = 119173.9047$
将 $NL_t, L_t$ 代入 (12)...
$i_t = 0.03447$15. CMDIV_t = (1 - b_t)EAFCF_t
= (1 - 0.4788)(18009.49019)
= 9386.546287
16. NUMCS_t = X_1 = NUMCS_{t-1} + NEWCS_t
X_1 = 2737.3 + NEWCS_t
17. NEWCS_t = X_2 = NS_t/(1 - U^E)P_t
X_1 = 2737.3 + NEWCS_t
18. P_t = X_3 = m_tEPS_t
X_3 = 19.075(EPS_t)
19. EPS_t = X_4 = EAFCF_t/NUMCS_t
X_4 = 18009.49019/ NUMCS_t
20. DPS_t = X_5 = CMDIV_t/ NUMCS_t
X_5 = 9386.546287/ NUMCS_t

(A) = 对于公式(18)和(19)，我们得到 X₃ = 19.075 (18009.49019)/NUMCSₜ = 343,531.0254/X₁

将(A)代入公式(17)计算(B)

(B) = X₂ = -24114.98745/[(1 - 0.01) × 343,531.0254/X₁]
(B) = X₂ = -0.0709X₁

将(B)代入公式(16)计算(C)

(C) = X₁ = 2,737.3 - 0.0709X₁
(C) = X₁ = 2556.058882 = NUMCS_t

将(C)代入(B)...

(B) = X₂ = -181.2411175 = NEWCS_t

由公式(19)和(20)我们得到 X₄，X₅

X₄ = 7.04 = EPS_t
X₅ = 3.67 = DPS_t

由公式(18)我们得到 X₃

X₃ = 134.40 = P_t

现在我们总结2017年的预测变量如下：

-   销售额 = $80,998.46
-   流动资产 = $73,271.21
-   固定资产 = $85,825.97
-   总资产 = $159,097.18
-   应付账款 = $29,613.00
-   所需资金 = ($13,275.64)
-   息税前利润 = $23,262.76
-   新增债务 = $8393.78
-   新增股票 = ($24,114.99)
-   总债务 = $31,289.62094
-   普通股 = ($20,994.98745)
-   留存收益 = $119,173.9047
-   债务利率 = 3.43%
-   可用于普通股股息的收益 = $18,009.49019
-   普通股股息 = $9386.546287
-   流通在外普通股股数 = 2556.058882
-   新发行普通股 = (181.2411175)
-   每股价格 = $134.40
-   每股收益 = $7.04
-   每股股息 = $3.67

上述预测变量与表20.4和表20.5中呈现的2017年数字几乎完全一致。

## 20.4 财务规划与分析的线性规划方法

在本节中，我们将讨论如何使用线性规划技术来(i)解决利润最大化问题，(ii)执行资本配给问题，以及(iii)进行财务规划和预测。

财务规划的另一种方法是基于使用线性规划的优化技术。使用线性规划进行财务规划时，决策者建立一个目标函数，例如基于某种财务理论使公司价值最大化。因此，该模型在特定约束条件下（如最大允许的债务/权益比和股利支付率）优化此目标函数。

要使用线性规划方法进行财务决策，问题必须通过以下三个步骤进行表述：

1.  确定问题的可控决策变量。
2.  定义要最大化或最小化的目标，并用可控决策变量来定义此函数。一般来说，目标通常是最大化利润或最小化成本。
3.  定义约束条件，可以是决策变量的线性方程或不等式。

关于线性规划模型，需要注意几点。代表决策变量的变量是可分的；也就是说，一个可行的解决方案允许变量的值为½，¾等。如果这样的分数值不切实际（即，你不能生产½个产品），则可以使用一种称为*整数规划*的相关技术。²

在本节中，我们将线性规划应用于利润最大化、资本配给以及财务规划和预测。

### 20.4.1 利润最大化

XYZ是一家玩具制造商，生产三种类型的玩具：King Kobra (KK)，Pistol Pete (PP)和Rock Coolies (RC)。生产每种玩具时，塑料部件必须先由机器塑形，然后组装。每种玩具的机器加工和组装时间如表20.6所示。

每种玩具的可变成本、销售价格和单位利润贡献如表20.7所示。

XYZ通过银行贷款为其运营提供资金。贷款的契约要求XYZ保持1或更高的流动比率；否则，必须立即偿还全部贷款。XYZ的资产负债表如表20.8所示。

对于本案例，目标函数是最大化每种产品的利润贡献。从表20.7中，我们看到每种产品的利润贡献为KK = $1，PP = $4，RC = $3。我们可以将此单位贡献乘以销售数量来确定公司的总营业收入。因此，目标函数是

$MAXP = X_1 + 4X_2 + 3X_3$ (20.1)

其中$X_1, X_2, X_3$分别是KK，PP和RC的生产数量。

我们现在可以确定线性规划问题的约束条件。公司生产KK，PP和RC的能力取决于可用机器时间和组装时间的小时数。使用表20.6的信息，我们可以确定以下能力约束：

$5X_1 + 4X_2 + 5X_3 \le 150$ 小时（机器时间约束）(20.2)

$5X_1 + 3X_2 + 4X_3 \le 100$ 小时（组装时间约束）(20.3)

对Pistol Petes (PP)和Rock Coolies (RC)的可生产数量也有约束。公司的营销部门确定PP和RC的最大销售量为10单位；因此

$X_2 + X_3 \le 10$（营销约束）(20.4)

最后，必须满足银行要求流动比率大于1的契约。因此，

$\frac{现金 + 有价证券 + \frac{A}{R} - 生产成本}{银行贷款} \ge 1$

$\frac{100 + 100 + 50 - 10X_1 - 4X_2 - 5X_2}{130} \ge 1$

$10X_1 + 4X_2 + 5X_3 \le 120$（流动比率约束）(20.5)

由于每种玩具的最低产量必须为0，三个非负约束完成了问题的表述：

$X_1, X_2, X_3 \ge 0$（非负约束）(20.6)

综合目标函数和约束条件得到

$MAXX_1 + 4X_2 + 3X_3$ (20.7)

约束条件为 $5X_1 + 4X_2 + 5X_3 \le 150$; $5X_1 + 3X_2 + 4X_3 \le 100$; $X_2 + X_3 \le 10$; $10X_1 + 4X_2 + 5X_3 \le 120$; 以及 $X_1 \ge 0, X_2 \ge 0, X_3 \ge 0$。

使用单纯形法求解此线性规划问题，我们得到表20.9中的三个单纯形表。表1呈现了由公式20.7推导出的目标函数和约束条件信息。由于有四个资源的约束条件，因此有四个松弛变量：S1，S2，S3和S4。初始表意味着我们既不生产KK，PP，也不生产RC。因此，总利润为0，这个结果不是最优的，因为所有目标系数均为正。在第二个表中，公司生产10单位PP并产生40美元利润。但这个结果也不是最优的，因为目标函数系数之一为正。表3呈现了最优情况，因为目标函数系数无一为正。（附录20.1以一个资本配给示例说明了制定表1以及求解表2和表3的方法和步骤。）

表20.6 XYZ玩具的生产信息

| 玩具 | 机器时间（小时） | 组装时间（小时） |
|---|---|---|
| KK | 5 | 5 |
| PP | 4 | 3 |
| RC | 5 | 4 |
| 可用总小时数 | 150 | 100 |

表20.7 XYZ玩具的财务信息

| 玩具 | 销售价格（美元/单位） | 可变成本（美元/单位） | 利润贡献（美元/单位） |
|---|---|---|---|
| KK | 11 | 10 | 1 |
| PP | 8 | 4 | 4 |
| RC | 8 | 5 | 3 |

表20.8 XYZ玩具的资产负债表

| 资产 | | 负债与权益 | |
|---|---|---|---|
| 现金 | $100 | 银行贷款 | $130 |
| 有价证券 | 100 | 长期债务 | 300 |
| 应收账款 | 50 | 权益 | 70 |
| 厂房与设备 | 250 | | |
| | $500 | | $500 |

表20.9 求解公式20.7的单纯形表

表1

| | 实际变量 | | | 松弛变量 | | | | |
|---|---|---|---|---|---|---|---|---|
| | X1 | X2 | X3 | S1 | S2 | S3 | S4 | |
| S1 | 5 | 4 | 5 | 1 | 0 | 0 | 0 | 150 |
| S2 | 5 | 3 | 4 | 0 | 1 | 0 | 0 | 100 |
| S3 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 10 |
| S4 | 10 | 4 | 5 | 0 | 0 | 0 | 1 | 120 |
| 目标函数系数 | | | | | | | | |
| 利润 | 1 | 4 | 3 | 0 | 0 | 0 | 0 | 0 |
| 总利润: 0 | | | | | | | | |

表2

| | 实际变量 | | | 松弛变量 | | | | |
|---|---|---|---|---|---|---|---|---|
| | X1 | X2 | X3 | S1 | S2 | S3 | S4 | |
| S1 | 5 | 0 | 1 | 1 | 0 | -4 | 0 | 110 |
| S2 | 5 | 0 | 1 | 0 | 1 | -3 | 0 | 70 |
| X2 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 10 |
| S4 | 10 | 0 | 1 | 0 | 0 | -4 | 1 | 80 |
| 目标函数系数 | | | | | | | | |
| 利润 | 1 | 0 | -1 | 0 | 0 | -4 | 0 | -40 |
| 总利润: 40 | | | | | | | | |

表3

| | 实际变量 | | | 松弛变量 | | | | |
|---|---|---|---|---|---|---|---|---|
| | X1 | X2 | X3 | S1 | S2 | S3 | S4 | |
| S1 | 0 | 0 | .5 | 1 | 0 | -2 | .5 | 70 |
| S2 | 0 | 0 | .5 | 0 | 1 | -1 | .5 | 30 |
| X2 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 10 |
| X1 | 1 | 0 | .1 | 0 | 0 | -0.4 | .1 | 8 |
| 目标函数系数 | | | | | | | | |
| 利润 | 0 | 0 | -1.1 | 0 | 0 | -3.6 | -.1 | -48 |
| 总利润: 48 | | | | | | | | |

在表3中，变量X1和X2的解值位于最右列。因此，X1 = 8单位，X2 = 10单位。由于X3未出现在最终解中，其值为0。松弛变量表示XYZ未使用资源的数量。例如，S1 = 70表示公司有70小时未使用的机器时间。生产8单位X1需要40小时，生产10单位X2需要40小时，因此我们总共使用了80小时机器时间。这比公司可用的机器总小时数少70小时。S2 = 30表示有额外的组装工时可用。S3 = 0（不在解中）意味着生产10单位X2 + X3的约束条件已得到满足。S4 = 0意味着流动比率约束也已满足，并且融资，或者更准确地说，融资不足，正在限制生产量。如果公司能够更改银行贷款契约或增加可用资金额，它将能够生产更多。在当前生产水平下，最大总利润贡献为48美元。

### 20.4.2 线性规划与资本配给

线性规划是一种数学技术，可用于找到在相互竞争的活动之间分配稀缺资源的问题的最优解。从数学上讲，线性规划最擅长解决目标最大化以及限制公司行动的约束条件是所涉及决策变量的线性函数的问题。因此，使用线性规划作为财务决策工具的第一步是将公司面临的问题建模为线性规划形式。构建规划模型涉及以下步骤。

首先，确定可控的决策变量。其次，定义要最大化或最小化的目标，并将该目标表述为关于可控决策变量的线性函数。在金融学中，目标通常是最大化利润和市场价值，或最小化生产成本。第三，必须定义约束条件，并将其表示为决策变量的线性方程（等式或不等式）。这通常涉及确定约束中涉及的稀缺资源的能力，然后推导出这些能力与决策变量之间的线性关系。

例如，假设X1，X2，...，XN代表产出数量。那么线性规划模型采用一般形式：

² 线性规划和整数规划通常在MBA或本科运筹学课程中教授。关于这些方法的讨论，请参见Hillier和Lieberman的《运筹学导论》。

## 线性规划模型与应用

最大化（或最小化）
\[ Z = c_1X_1 + c_2X_2 + \dots + c_NX_N \]
约束条件为
\[ a_{11}X_1 + a_{12}X_2 + \dots + a_{1N}X_N \le b_1 \]
\[ a_{21}X_1 + a_{22}X_2 + \dots + a_{2N}X_N \le b_2 \]
\[ \vdots \]
\[ a_{M1}X_1 + a_{M2}X_2 + \dots + a_{MN}X_N \le b_M \]
\[ X_j \ge 0, \, (j = 1, 2, \dots, N) \]

Z 代表需要最大化或最小化的目标（即利润、市场价值或（成本））；c1, c2, ..., cN 和 a1, a2, ..., aMN 分别是与利润贡献和投入相关的常数系数；b1, b2, ..., bN 是企业约束资源的产能。最后一个约束确保待确定的决策变量为正数或零。

关于线性规划模型，有几点需要注意。首先，根据问题的不同，约束条件也可以用等号（=）、大于等于号（≥）或小于等于号（≤）来表示。其次，决策变量的解值是可分的，因此解可能允许 X(1) = ½, ¼ 等。如果此类分数值不可行，则可以应用相关的整数规划技术（仅产生整数解）。第三，假设常数系数是已知且确定的（固定的）。如果系数具有概率分布，则必须使用随机规划方法之一。

作为线性规划在资本配置和资本预算领域应用的一个例子，假设一家公司的资本成本为 12%，并有 1500 万美元用于投资机会的资源。管理层正在考虑四个投资项目，其财务信息如表 20.10 所列。

用线性规划方程重新表述该问题，目标是选择能产生最大总净现值的项目；即，以最优金额投资于备选项目，使得

\[ NPV = 34.72X_A + 41.34X_B + 27.81X_C + 60.88X_D \]

最大化，其中 XA, XB, XC 和 XD 分别代表投资于项目 A、项目 B、项目 C 和项目 D 的金额。

这些项目受到若干约束。首先，第 0 期的总现金流出不能超过 1500 万美元的上限。即

\[ 15X_A + 7.5X_B + 7.5X_C + 0X_D \le 15 \]

### 表 20.10

| 项目 | C0 | C1 | C2 | C3 | 12% 折现率下的净现值（百万美元） |
|---------|----|----|----|----|--------------------------|
| A       | -15| +45| +7.5| +5 | +34.72                  |
| B       | -7.5| +7.5| +35| +20| +41.34                  |
| C       | -7.5| +7.5| +22.5| +15| +27.81                  |
| D       | 0  | -60| +90| +60| +60.88                  |

另一个约束是，购买的项目不能超过一个，也不能购买负数金额：

- \(0 \le X_A \le 1\)
- \(0 \le X_B \le 1\)
- \(0 \le X_C \le 1\)
- \(0 \le X_D \le 1\)

将所有这些方程汇集在一起，形成线性规划：

\[ \text{最大化} \quad 34.72X_A + 41.34X_B + 27.81X_C + 60.88X_D \quad (20.8) \]

约束条件为

\[ 15X_A + 7.5X_B + 7.5X_C + 0X_D \le 15 \]

\[ 0 \le X_A \le 1, \, 0 \le X_B \le 1, \, 0 \le X_C \le 1, \, 0 \le X_D \le 1 \]

为了获得解，我们可以使用线性规划或整数（0-1）规划。整数规划是一种将 X 限制为整数的线性规划。这在该类商业决策中尤其重要，因为我们可能不会接受一个项目的部分，而这正是约束 0 ≤ X ≤ 1 可能产生的结果。

最佳整数解是接受项目 B 和 C（XB = 1 且 XC = 1），这产生了 6915 万美元的最大净现值。³

### 20.4.3 财务规划的线性规划方法

Carleton (1970) 以及 Carleton, Dick, 和 Downes (CDD 1973) 在线性规划框架内构建了一个财务规划模型。他们的目标函数基于公式 20.9 所表示的股利流模型：

³该问题的最佳线性规划解是仅接受项目 B（XB = 2），这产生了 8268 万美元的最大净现值。解决此问题的步骤可在第 21 章的附录 21.1 中找到。

$$\frac{P_0}{N_0} = \sum_{t=0}^{T-1} \frac{D_t}{N_t(1+k)^t} + \frac{P_T}{N_T(1+k)^T} \quad (20.9)$$

其中 $N_0$ = 第 0 期的普通股总数；$P_0$ = 第 0 期的总权益价值；$P_T$ = 第 T 期末公司权益的总市场价值；$N_t$ = 第 $t$ 期初流通在外的普通股数量；$D_t$ = 公司在第 $t$ 期支付的总股利；$k$ = 权益资本成本，假设风险恒定且 $k$ 恒定；$N_T$ = 第 T 期流通在外的普通股数量。

### 表 20.11 线性规划模型中涉及的约束

| 约束类型 | 定义 |
| :--- | :--- |
| 定义约束 | 普通股股东可用收益；资金来源与运用 |
| 政策约束 | 与杠杆比率相关；与股利支付相关 |

政策约束涉及第 3、9、12 和 13 章所述的融资政策和股利政策。融资政策可分为利息保障和最大杠杆限制。与股利相关的约束可分为避免积累超额现金的融资前限制、最低股利增长和支付限制。（关于这些约束的更详细讨论可在 Lee (1985, 第 16 章) 中找到。）

使用此目标函数和表 20.11 中列出的约束，该模型可用于预测与关键预计财务报表相关的重要变量。在表 20.11 中，普通股股东可用收益的约束涉及可供普通股股东使用的净收入金额。资金来源与运用的约束涉及投资、股利支付、新发行股票和新发行债务之间的关系。

公式 20.9 是关于 $N_t$ 的非线性函数。为了将线性规划方法应用于此目标函数，应对该函数进行线性化。遵循 Lee (1985)，公式 20.9 的三期线性化目标函数可定义为

$$\frac{D_0}{P_0} = \frac{D_0}{N_0} + \frac{D_1}{N_0(1+k)} - \frac{\Delta E_1^n}{N_0(1+k)(1-c)} + \frac{D_2}{N_0(1+k)^2} - \frac{\Delta E_2^n}{N_0(1+k)^2(1-c)} - \frac{\Delta E_3^n}{N_0(1+k)^3(1-c)} + \frac{P_3}{N_0(1+k)^3} \quad (20.10)$$

其中 $D_0$, $P_0$, $N_0$, 和 $k$ 的定义与公式 20.9 相同；$\Delta E_1^n$, $\Delta E_2^n$, $\Delta E_3^n$ 代表第 1、2 和 3 期发行的新股；$D_1$ 和 $D_2$ 代表第 1 和 2 期的股利支付；$c$ 是因发行价偏低和交易成本而损失的权益部分的估计值；$P_3$ 是第三期的权益总市场价值。要使用此模型，应首先预测 $P_3$。由于 $D_0/N_0$ 和 $P_3$ 都是预先确定的，它们可以从目标函数中省略而不影响优化结果。如果 $N_0 = 49.69$, $c = .10$, 且 $k = 16.5$%，则不含 $D_0/N_0$ 和 $P_3$ 的目标函数可写为

$$MAX .018D_1 - .020\Delta E_1^n + .015D_2 - .017\Delta E_2^n - .014\Delta E_3^n$$

此目标函数试图最大化所有者权益的现值，包括所有未来股利和长期增长机会。（此模型公式只是第 5 章讨论的戈登理论的重新排列版本。）

线性规划规划模型的 Carleton 或 CDD 目标函数的最大化受到法律、经济和政策约束。因此，线性规划方法将金融理论与市场不完善和公司偏好的特殊性相结合。目标函数和约束是规划模型的输入。CDD 财务规划模型的其余输入信息包括基础信息和经济环境预测。基础信息就是最近一个财政年度的结果。

图 20.3 是 Carleton 长期财务规划模型的流程图。该流程图意味着财务计划的结果应在被

## 20.5 财务规划与分析的计量经济学方法

财务规划与分析的计量经济学方法将联立方程技术与回归分析相结合。该方法通过一系列预测性回归方程对公司进行建模，然后同时估计模型参数，从而考虑各种政策和决策之间的相互作用。

为了研究投资、融资和股利决策之间的相互关系，Spies（1974）开发了五个多元回归方程来描述五种不同财务管理决策的行为。Spies 使用联立方程技术一次性估计所有方程。⁴ 他随后利用该模型证明，投资、股利和融资政策通常在单个行业内是共同决定的。

通过部分调整模型，表 20.12 中定义的五个内生变量（股利支付、净短期投资、长期总投资、新发行债务和新发行股票）通过使用“使用等于来源”会计恒等式同时确定。该恒等式确保预算过程的每个组成部分（内生变量）的调整不仅取决于该组成部分与其目标的距离，还取决于其他四个决策变量的同步调整。⁵

> ⁴ 该技术考虑了投资、融资和股利政策之间的相互作用关系（在第 13 章中讨论）。

> ⁵ 假设所有五个决策变量都有目标值。在表 21–11 中，X<sup>*</sup><sub>1,t</sub>、X<sup>*</sup><sub>2,t</sub>、X<sup>*</sup><sub>3,t</sub>、X<sup>*</sup><sub>4,t</sub>、X<sup>*</sup><sub>5,t</sub> 分别代表 X<sub>1,t</sub>、X<sub>2,t</sub>、X<sub>3,t</sub>、X<sub>4,t</sub>、X<sub>5,t</sub> 的目标值。

表 20.12 内生变量与外生变量

| 内生变量 | 描述 |
|----------------------|-------------|
| (a) X<sub>1,t</sub> = DV<sub>t</sub> | t 期支付的现金股利 |
| (b) X<sub>2,t</sub> = IST<sub>t</sub> | t 期短期资产的净投资 |
| (c) X<sub>3,t</sub> = ILT<sub>t</sub> | t 期长期资产的总投资 |
| (d) X<sub>4,t</sub> = –DF<sub>t</sub> | 减去 t 期新发行债务的净收益 |
| (e) X<sub>5,t</sub> = –EQF<sub>t</sub> | 减去 t 期新发行股票的净收益 |

| 外生变量 | 描述 |
|----------------------|-------------|
| Y<sub>t</sub> = Σ<sub>i=1</sub><sup>5</sup> X<sub>i,t</sub><sup>*</sup> = Σ<sub>i=1</sub><sup>5</sup> X<sub>i,t</sub><sup>*</sup> | 其中 Y = 净利润 + 折旧准备金（“来源 = 使用”恒等式的重新表述） |
| (b) RCB | 公司债券利率 |
| (c) RDP<sub>t</sub> | 平均股利价格比（或股息率） |
| (d) DEL<sub>t</sub> | 债务权益比 |
| (e) R<sub>t</sub> | 公司预期从其未来长期投资中获得的回报率（或内部收益率） |
| (f) CU<sub>t</sub> | 产能利用率（Francis 和 Rowell（1978）用于将资本需求滞后于销售百分比的变化；此处用于定义预期的 R<sub>t</sub>） |

来源：改编自 Spies（1974）

### 20.5.1 资本预算模型的动态调整

资本预算决策影响公司的整体结构。就其本质而言，资本预算决策决定了公司的核心，因此在一般金融文献和本书中都进行了详尽的讨论。在第 13 章中，我们认识到资本预算的组成部分是共同决定的。投资、股利和融资决策通过“使用等于来源”恒等式联系在一起，这是一个简单的会计恒等式，要求所有投资或分配给股东的资本都必须得到核算。⁶ 然而，尽管这种关系显而易见，但很少有人尝试将其纳入计量经济学模型。在本节中，我们将描述 Spies（1974）的计量经济学资本预算模型，该模型明确承认了“使用等于来源”恒等式。

> ⁶ 此约束在 Warren 和 Shelton 的模型以及 Carleton 的模型中也起着重要作用，如前所述。

在他的实证工作中，Spies 将资本预算决策分为五个基本组成部分：股利、净短期投资、长期总投资、新债务融资和新股票融资。前三个组成部分是资金的使用，而后两个组成部分是资金的来源。股利组成部分包括向股东支付的所有现金，且必须为非负数。净短期投资是公司持有的短期金融资产（如现金、政府证券和应收账款）的净变化。资本预算的这一组成部分可以是正数或负数。长期总投资是期间内长期资产总额的变化。例如，旧设备的更换被视为正的长期投资。长期投资可以是负数，但前提是长期资产的出售超过更换加上新投资。

至于资金来源，债务融资组成部分仅仅是公司负债的净变化，例如公司债券、银行贷款、应缴税款和其他应付账款。由于公司可以增加其负债或偿还现有负债，因此该变量可以是正数或负数。最后，新股票融资是股东权益的变化减去留存收益的金额。这应代表通过出售新普通股筹集的资金。尽管公司经常回购已售出的股票，但当汇总时，该变量几乎总是正数。

第一步是开发一个理论模型，将最优资本预算描述为一组预定的经济和财务变量。这些变量中的第一个是现金流的衡量指标：净利润加上折旧准备金。该变量用 $Y$ 表示，只要决定生产、定价、广告、税收等的政策无法足够快地改变以影响当前期间的收益，它就是外生的。由于本研究使用季度数据，这似乎是一个合理的假设。还应注意，“使用等于来源”恒等式确保以下等式成立：

```
$\sum_{i=1}^{5} X_{i,t} = \sum_{i=1}^{5} X_{i,t}^* = Y_t$
```

其中 $X_{1,t}, X_{2,t}, X_{3,t}, X_{4,t}, X_{5,t}, X_{1,t}^*$ 和 $Y_t$ 的定义见表 20.12。⁷

模型中的第二个外生变量是公司债券利率 $RCB_t$，用作公司借款利率的衡量指标。此外，还包括期初的债务权益比 $DEL_t$，以考虑杠杆导致的融资成本增加。所有股票的平均股利价格比 $RDP_t$ 被用作投资者对无增长、无杠杆的平均风险类别公司所要求的回报率的衡量指标。

最后两个外生变量 $R_t$ 和 $CU_t$ 描述了公司预期从其未来长期投资中获得的回报率。上一季度投资的收益变化与投资之比应能粗略衡量该投资的回报率。Spies 使用该比率的四季度平均值 $R_t$ 来平滑收益的正常波动。产能利用率 $CU_t$ 也被纳入以改进这一预期回报率的衡量指标。最后，还包括一个常数和三个季节性虚拟变量。外生变量汇总于表 20.12。

> ⁷ 展开等式 21.11，我们得到 $X_{1,t} + X_{2,t} + X_{3,t} + X_{4,t} + X_{5,t} = X_{1,t}^* + X_{2,t}^* + X_{3,t}^* + X_{4,t}^* + X_{5,t}^* = Y_t$

### 20.5.2 简化的 Spies 模型

用于股利支付（$X_{1,t}$）、净短期投资（$X_{2,t}$）、长期总投资（$X_{3,t}$）、新发行债务（$X_{4,t}$）和新发行股票（$X_{5,t}$）的简化 Spies 模型$^8$ 定义为

```
$X_{i,t} = a_{0i} + a_{1i}Y_t + a_{2i}RCB_t + a_{3i}RDP_t + a_{4i}DEL_t + a_{5i}R_t + a_{6i}CU_t + a_{7i}X_{i,t-1}$
```

其中 $i = 1, 2, 3, 4, 5$ 等。等式 20.12 意味着股利支付、净短期投资、长期总投资、新发行债务和新发行股票都可能受到新现金流入（$Y_t$）、公司债券利率（$RCB_t$）、平均股息率（$RDP_t$）、债务权益比（$DEL_t$）、长期投资回报率（$R_t$）、产能利用率（$CU_t$）以及 $X_{i,t-1}$（上一期的股利支付、净短期投资等）的影响。这些实证模型同时考虑了理论、信息和方法论，可用于预测现金支付、净短期投资、长期总投资、新发行债务和新发行股票。

> $^8$ 原始的 Spies 模型及其应用可在 Lee 和 Lee（2017）中找到。此外，Tagart（1977）提出了一种用于财务规划和分析的替代计量经济学模型。对此模型感兴趣的读者，请参阅 Lee 和 Lee（2017）第 26 章以获取更多细节。

## 20.6 敏感性分析

到目前为止，我们已经介绍了三种类型的财务规划模型，并讨论了它们的优缺点和功能程序。这些模型的效率将完全取决于它们的使用方式。本节探讨财务规划模型的替代用途，以改善其信息传播。最使用这些财务规划模型的优势在于进行敏感性分析。敏感性分析的目的在于保持所有变量不变，只改变一个或少数几个变量，然后分析它们的变化对预测结果的影响。

如前所述，财务规划模型仅仅是预测工具，旨在帮助财务经理分析公司重要决策与不确定经济因素之间的相互作用。由于我们永远无法精确预知未来，因此敏感性分析成为检验预期和意外事件影响的合宜方法。

在本章介绍的三种财务规划模型中，以Warren和Shelton的FINPLAN为代表的联立方程组法，为执行敏感性分析提供了最佳方法。通过改变参数值，我们可以将新的财务报表输出与表20.4和20.5中的输出进行比较。新报表与表20.4和20.5中报表之间的差异，反映了潜在变化的影响领域，如经济状况（体现在利率、税率和销售增长估计中）以及公司政策决策（体现在对债务期限和金额规定的最高最低限额中，以及体现在规定的股利支付率中）。

为了进行敏感性分析，我们改变销售增长率（变量3）、营业利润占销售的百分比（变量17）、市盈率（变量22）、新债务的预期利率（变量16）以及长期债务权益比（变量20）。新的参数列于表20.13中。替代敏感性分析对每股收益(EPS)、每股股利(DPS)和每股价格(PPS)的汇总结果列于表20.14中。结果表明，关键财务决策变量的变化通常会影响EPS、DPS和PPS。

## 表20.13 敏感性分析参数

| 模型变量编号 | 参数 | 替代值 | 敏感性分析编号 |
| :--- | :--- | :--- | :--- |
| 3 | 销售增长率 | .20 | 1 |
| | | -.15 | 2 |
| 20 | 长期债务权益比 | .10 | 3 |
| | | .5 | 4 |
| 17 | 营业利润占销售百分比 | .20 | 5 |
| | | .50 | 6 |
| 22 | 市盈率 | 5 | 7 |
| | | 30 | 8 |
| 16 | 新债务预期利率 | .005 | 9 |
| | | .05 | 10 |

## 表20.14 EPS、DPS和PPS敏感性分析汇总结果（2017–2020）

| | 2017 | 2018 | 2019 | 2020 |
| :--- | :--- | :--- | :--- | :--- |
| **原始分析** | | | | |
| EPS | 6.73 | 7.18 | 7.63 | 8.10 |
| DPS | 3.51 | 3.74 | 3.97 | 4.22 |
| PPS | 128.29 | 136.96 | 145.45 | 154.48 |
| **敏感性分析 #1** | | | | |
| EPS | 7.35 | 8.66 | 10.15 | 11.91 |
| DPS | 3.83 | 4.51 | 5.29 | 6.21 |
| PPS | 140.23 | 165.17 | 193.68 | 227.12 |
| **敏感性分析 #2** | | | | |
| EPS | 5.89 | 5.40 | 4.94 | 4.52 |
| DPS | 3.07 | 2.81 | 2.58 | 2.36 |
| PPS | 112.38 | 103.00 | 94.25 | 86.23 |
| **敏感性分析 #3** | | | | |
| EPS | 6.90 | 7.71 | 8.58 | 9.55 |
| DPS | 3.60 | 4.02 | 4.47 | 4.98 |
| PPS | 131.58 | 147.03 | 163.62 | 182.10 |
| **敏感性分析 #4** | | | | |
| EPS | 7.07 | 8.05 | 9.03 | 10.14 |
| DPS | 3.68 | 4.20 | 4.71 | 5.29 |
| PPS | 134.82 | 153.56 | 172.34 | 193.42 |
| **敏感性分析 #5** | | | | |
| EPS | 4.88 | 5.41 | 5.96 | 6.56 |
| DPS | 2.54 | 2.82 | 3.10 | 3.42 |
| PPS | 93.01 | 103.17 | 113.62 | 125.14 |
| **敏感性分析 #6** | | | | |
| EPS | 12.34 | 14.04 | 15.93 | 18.08 |
| DPS | 6.43 | 7.32 | 8.30 | 9.42 |
| PPS | 235.39 | 267.81 | 303.88 | 344.82 |
| **敏感性分析 #7** | | | | |
| EPS | 8.36 | 9.22 | 10.11 | 8.36 |
| DPS | 4.36 | 4.80 | 5.27 | 4.36 |
| PPS | 41.82 | 46.08 | 50.53 | 41.82 |
| **敏感性分析 #8** | | | | |
| EPS | 6.88 | 7.75 | 8.69 | 9.74 |
| DPS | 3.58 | 4.04 | 4.53 | 5.08 |
| PPS | 206.26 | 232.42 | 260.65 | 292.32 |
| **敏感性分析 #9** | | | | |
| EPS | 7.15 | 8.09 | 9.09 | 10.21 |
| DPS | 3.73 | 4.22 | 4.74 | 5.32 |
| PPS | 136.48 | 154.27 | 173.38 | 194.74 |
| **敏感性分析 #10** | | | | |
| EPS | 7.00 | 7.85 | 8.76 | 9.79 |
| DPS | 3.65 | 4.09 | 4.57 | 5.10 |
| PPS | 133.53 | 149.73 | 167.15 | 186.65 |
| *EPS* 每股收益；*DPS* 每股股利；*PPS* 每股价格

## 20.7 总结

本章考察了财务经理可用于分析公司决策相互作用的三种财务规划模型：代数联立方程组模型、线性规划模型和计量经济学模型。我们还讨论了敏感性分析在确定预期和意外经济条件变化对公司影响方面的好处。

学生应该理解这三种模型的基本运作原理以及其背后的财务理论。此外，必须理解财务规划模型是决策过程中的一种辅助工具，而非终点。

本章讨论的基于计算机的财务建模可以在大型计算机或PC上进行。另一个维度是电子表格的开发。这些程序模拟了会计和财务报表中使用的矩阵或表格格式。它们日益被接受和流行，是因为用户可以在电子表格中轻松进行更改。这种灵活性极大地促进了这些程序在敏感性分析中的应用。

## 附录20.1：用于资本配给的单纯形算法

使用单纯形法解决公式20.8中资本配给问题的步骤如下：
*步骤1：* 通过引入松弛变量$S_1$和$S_2$，将等式约束转换为等式系统，如下所示：

$$15X_1 + 7.5X_2 + 7.5X_3 + S_1 = 15$$
$$-45X_1 - 7.5X_2 - 7.5X_3 + 60X_4 + S_2 = 20 \quad (20.13)$$

其中$X_1 = X_A; X_2 = X_B; X_3 = X_C;$以及$X_4 = X_D$（每个都是单独的投资项目）

*步骤2：* 构造用于表示目标函数和等式约束的表或表组。这在表20.A1中通过四个表进行了说明。在表1中，第2列到第6列是公式20.13中两个等式所指定的$X_1, X_2, X_3, X_4, S_1,$和$S_2$的系数。这些数字下方是目标函数系数。请注意，表1的第一列中只列出了$S_1$和$S_2$。这表明$S_1$和$S_2$是表1中的基变量，而剩余的变量$X_1, X_2, X_3,$和$X_4$已被任意设定为0。

当$X_1, X_2, X_3,$和$X_4$都等于0时，剩余变量取表中最后一列的值；即$S_1 = 15$，$S_2 = 20$。最后一列的数字代表特定基本可行解中基变量的值。

*步骤3：* 获得新的可行解。表1的基本可行解表明公司利润为零。显然，这个基本可行解可以改进，因为它显示没有利润，而采纳任何项目都应预期会带来利润。

$X_4$具有最大的增量净现值(NPV)这一事实表明，应将$X_4$的值从当前的0水平提高。如果我们将$X_4$列下的数字除以最后一列对应的数字，我们会得到商为$\infty$和1/3。由于最小的正商与$S_2$相关，因此应在表2中用$X_4$替换$S_2$。

表2中的数字是通过将$S_1$的值设为0，$S_2$的值设为1，以及$NPV$设为0来计算的。推导步骤如下：为了消除非零项，我们首先将表1中的第二行除以60，从而得到表2第二行中所示的系数。然后，我们将此行乘以-60.88，并与第三行合并，如下所示：

$$[34.72 + (-60.88) \times (-0.75)]X_1$$
$$+ [41.34 + (-60.88) \times (-.125)]X_2$$
$$+ [27.81 + (-60.88) \times (-.125)]X_3$$
$$+ [60.88 - (60.88) \times 1]X_4 + [0 + (-60.88)(0)]S_1$$
$$+ [0 + (-60.88)(.017)]S_2$$
$$= (-60.88)\left(\frac{1}{3}\right)(20A - 2)$$

公式20A-2中的目标函数系数列在表2的第三行中。表2意味着公司将承担1/3单位的项目4($X_4$)，并且$X_4$的总NPV为$20.2933。与目标函数相关的所有系数均为正，这意味着可以通过用$X_1, X_2, X_3, X_4$中的任何一个替换$S_1$来改进NPV。

使用上述相同的程序，我们现在可以获得表3。在表3中，唯一正的目标函数系数是$X_2$。因此，$X_2$可以替换$X_1$或$X_4$中的任何一个以增加NPV。

## 表 20.15 单纯形法表格

| 实变量 | | | | | 松弛变量 | |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| | X₁ | X₂ | X₃ | X₄ | S₁ | S₂ | |
| S₁ | 15 | 7.5 | 7.5 | 0 | 1 | 0 | 15 |
| S₂ | -45 | -7.5 | -7.5 | 60 | 0 | 1 | 20 |
| 目标函数系数 | | | | | | | |
| NPV | 34.72 | 41.34 | 27.81 | 60.88 | 0 | 0 | |
| 总NPV：0 | | | | | | | |

| 实变量 | | | | | 松弛变量 | |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| | X₁ | X₂ | X₃ | X₄ | S₁ | S₂ | |
| S₁ | 15 | 7.5 | 7.5 | 0 | 1 | 0 | 15 |
| X₄ | -.75 | -.125 | -.125 | 1 | 0 | .017 | .333 |
| 目标函数系数 | | | | | | | |
| NPV | 80.38 | 48.95 | 35.42 | 0 | 0 | -1.015 | -20.2933 |
| 总NPV：20.2933 | | | | | | | |

| 实变量 | | | | | 松弛变量 | |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| | X₁ | X₂ | X₃ | X₄ | S₁ | S₂ | |
| X₁ | 1 | .5 | .5 | 0 | .067 | 0 | 1 |
| X₄ | 0 | .25 | .25 | 1 | .05 | .017 | 1.083 |
| 目标函数系数 | | | | | | | |
| NPV | 0 | 8.76 | -4.77 | 0 | -5.359 | -1.015 | -100.673 |
| 总NPV：100.673 | | | | | | | |

| 实变量 | | | | | 松弛变量 | |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| | X₁ | X₂ | X₃ | X₄ | S₁ | S₂ | |
| X₂ | 2 | 1 | 1 | 0 | .133 | 0 | 2 |
| X₄ | -.5 | 0 | 0 | 1 | .017 | .017 | .583 |
| 目标函数系数 | | | | | | | |
| NPV | -17.52 | 0 | -13.53 | 0 | -6.527 | -1.015 | -118.193 |
| 总NPV：118.193 | | | | | | | |

再次运用上述讨论的步骤，我们现在得到了表格 4。在表格 4 中，与目标函数相关的系数没有一个是正数。因此，该表格中的解是最优解。表格 4 表明，为使总 NPV 最大化，该公司将实施 2 个单位的项目 2 (X₂) 和 0.583 个单位的项目 4 (X₄)。

从表格 4，我们得到最优可行解：
X₁ = 0, X₂ = 2, X₃ = 0, X₄ = 0.583
总 NPV 现在等于 (2)(41.34) + (60.88)(.583) = $118.193。

虽然有可用的计算机软件包来进行线性规划，但我们仍然可以使用单纯形法手工计算最优的项目数量和最大化的总 NPV。

## 附录 20.2：用于预测强生公司财务报表和股价的参数输入描述

在我们的财务规划程序（FinPlan）中，包含 20 个方程和 20 个未知数。要使用此程序，我们需要输入 21 个参数。这 20 个未知数和 21 个参数可以在表 20.2 中找到。

我们以 2016 年为初始参考年，并输入这 21 个参数，其中大部分可以从 JNJ 的历史财务报表中获取或推导得出。第一个输入是 SALES_{t-1}（$71,890），定义为 2016 财年的净销售额，可从 JNJ 的利润表中获得。第二个输入是 GCALS_{t-1}。该参数可以通过百分比变化法计算：(Sales_{t-1} – Sales_{t-2}) / Sales_{t-2} = 2.59%，或者通过可持续增长率计算：ROE_{t-1} * b_{t-1} / (1 – ROE_{t-1} * b_{t-1}) = 12.7%。

## 附录 20.3：使用 Excel 实施 FinPlan 程序的步骤

本附录详细描述了使用 Excel 实施 FinPlan 程序的步骤。使用 FinPlan 程序有四个步骤。

- 1. 第一步。打开 FinPlan 示例的 Excel 文件。

![](img/2631152e20bb00adcf47c6dc0a608814_451_0.png)

- 2. 第二步。点击“工具”并查看“宏”。

![](img/2631152e20bb00adcf47c6dc0a608814_451_1.png)

第三个输入是 RCA_{t-1} (90.46%)，定义为流动资产除以总销售额。第四个输入是 RLA_{t-1} (1.0596)，定义为总资产减去流动资产再除以净销售额。下一个参数是 RCL_{t-1} (36.57%)，定义为流动负债占净销售额的百分比。第六个参数是已发行优先股 (PKV)，其值为 0，因为 JNJ 目前没有任何流通在外的优先股。

上述三个参数的输入均来源于 JNJ 2016 财年的资产负债表。第七个输入是 JNJ 的优先股股息，由于没有流通在外的优先股，相应地为 0。第八个输入是 LR_{t-1} ($22,442)，定义为长期债务，来自 JNJ 2016 财年的资产负债表。第九个输入是 LR_{t-1} ($-2,223)，定义为长期债务偿还额，来自 2016 年的现金流量表。

第十个输入是 S_{t-1} ($3,120)，代表已发行普通股。第十一个是留存收益 (R_{t-1} = $110,551)。这两个变量都可以在 JNJ 2016 财年的资产负债表中找到。第十二个输入是留存收益率 (b_{t-1} = 47.88%)，定义为 1 – 股利支付率_{t-1} / 净利润_{t-1}。第十三个输入，平均税率 (T_{t-1})，假设为 15%。

第十四个输入是加权平均实际利率 (I_{t-1} = 3.33%)，这是 JNJ 在其年报（相关 10-K 文件的第 53 页）中提供的。第十五个输入是预期新债务利息 (ie_{t-1} = 3.68%)，计算方法为前两期加权平均利率的平均值。

下一个输入是 REBIT_{t-1} (28.71%)，定义为营业利润占销售额的百分比。然而，JNJ 并未在利润表中明确列出营业利润。因此，我们将营业利润定义为 JNJ 的税前利润，加上利息费用并减去利息收入。我们还对非经常性费用进行了调整，并加回了其他收入/损失（主要与套期保值活动、减记和重组费用相关），以得到一个经过调整和标准化的营业利润数据。

第十七个输入是假设为 2% 的债务承销成本 (UL)。第十八个参数是假设为 1% 的股权承销成本 (UE)。第十九个输入是长期债务与权益的比率 (K_{t-1} = 31.87%)，定义为长期债务除以总权益。第二十个输入是 JNJ 2016 财年资产负债表中列出的流通在外普通股数量 (NUMCS_{t-1} = 2,737.3)。最后一个输入是……

第三步。选择“宏”，然后点击“运行”。

![](img/2631152e20bb00adcf47c6dc0a608814_452_0.png)

第四步。Excel 将显示联立方程组的解。

![](img/2631152e20bb00adcf47c6dc0a608814_452_1.png)

从模型中获得预测值后，我们通过计算误差的绝对百分比变化，将其与 JNJ 2018 年的实际数据进行比较。下表显示了结果。

| | 预测值 | 实际值 | 误差 |
|---|---|---|---|
| 销售额 | 81,299.24 | 81,581.00 | 0.35% |
| 营业利润 | 18,794.00 | 17,999.00 | 4.42% |
| 利息费用 | 2086.06 | 394.00 | 429.46% |
（续表）

| | 预测值 | 实际值 | 误差 |
|---|---|---|---|
| 税前利润 | 15,857.29 | 17,999.00 | 11.90% |
| 税金 | 2854.31 | 2702.00 | 5.64% |
| 净利润 | 13,002.98 | 15,297.00 | 15.00% |
| 优先股股息 | 0 | 0 | 0.00% |
| 普通股股息 | −89,450.47 | −9494.00 | −842.18% |
| 债务偿还 | 6754.00 | −3949.00 | −271.03% |
| *资产* | | | |
| 流动资产 | 45,821.08 | 46,033.00 | 0.46% |
| 固定资产 | 121,459.68 | 106,921.00 | 13.60% |
| 总资产 | 167,280.77 | 152,954.00 | 9.37% |
| *负债与净资产* | | | |
| 流动负债 | 7773.68 | 31,230.00 | 75.11% |
| 长期债务 | 58,220.99 | 27,684.00 | 110.31% |
| 优先股 | 0 | 0 | 0.00% |
| 普通股 | −111,718.34 | 3120 | 3680.72% |
| 留存收益 | 213,004.44 | 106,216.00 | 100.54% |
| 负债与净资产合计 | 167,280.77 | 152,954.00 | 9.37% |
| 计算的 DBT/EQ | 0.57 | 0.51 | 11.76% |
| 总债务利率 | 0.04 | 0.03 | 33.33% |
| *每股数据* | | | |
| 收益 | 4.96 | 6.92 | 28.32% |
| 股息 | −34.13 | 3.54 | 1064.12% |
| 股价 | 1354.44 | 125.51 | 979.15% |

## 问题与习题

- 1. 根据 Warren 和 Shelton (1971)，一个好的财务规划模型有哪些特征？
- 2. 简要讨论 Warren 和 Shelton 使用联立方程方法进行财务规划的模型。该模型与 Carleton 模型相比如何？
- 3. 讨论联立计量经济模型的基本概念。会计信息如何用于计量经济学方法进行财务规划和预测？
- 4. 简要讨论使用计量经济模型来处理动态资本预算决策。这类资本预算决策对财务经理有何用处？
- 5. 简要比较规划模型、联立模型和计量经济模型。哪种类型的模型似乎更适合用于财务规划？
- 6. 论证并说明 WS 模型。
- 7. 讨论如何将线性规划用于财务规划和预测。

## 8. 投资、融资和股利政策如何在（线性规划或计量经济学）财务计划与预测方面整合？

## 9. 使用教师手册中所附的 FINPLAN 程序，利用表 21.3 和 21.12 中的信息，求解如表 21.4、21.5 和 21.14 所列的经验结果。

## 10.
a. 识别 Warren and Shelton 模型中哪些输入变量需要预测值，哪些可以直接从当前财务报表中获得。
b. 讨论分析师如何获取预测值。
c. 为什么敏感性分析在该模型中如此重要且有益？

## 11.
a. 列出并定义 Spies 模型中资本预算决策的五个基本组成部分。
b. 识别这些组成部分中哪些是资金来源，哪些是资金运用。
c. 识别该模型中的外生变量。

## 12.
a. 请使用表 20.16 中指出的 21 个输入值来求解本章介绍的 Warren and Shelton 模型。
b. 请解释你从 12a 中获得的结果。

### 12a 的解答：

1.  $SALES_t = 47348(1 + 0.0687) = 50600.81$
2.  $EBIT_t = 50600.81(0.2754) = 13935.46$
3.  $CA_t = 0.577(50600.81) = 29196.67$
4.  $FA_t = 0.2204(50600.81) = 11152.42$
5.  $A_t = 29196.67 + 11152.42 = 40349.08$
6.  $CL_t = 0.2941(50600.81) = 14881.7$
7.  $NF_t = (40349.08 - 14881.7) - (2565 - 395) - 3120 - 35223$
    $-0.6179\{0.6628[13935.46 - 0.0729(2565 - 395)]\}$
    $= -20688.02$
8.  $-20688.02 + 0.6179\{0.6628[0.0729(NL_t) + 0.05(NL_t)]\} = NL_t + NS_t$ (a)
    $0.9497NL_t + NS_t = -20688.02$
9.  $L_t = 2565 - 395 + NL_t = 2170 + NL_t$ (b)
10. $S_t = 3120 + NS_t$ (c)
11. $R_t = 35223 + 0.6179\{0.6628[13935.46 - i_tL_t - 0.05NL_t]\}$
12. $i_tL_t = 0.0729(2565 - 395) + 0.0729NL_t = 158.193 + 0.0729NL_t$

将 (12) 代入 (11) 得：
$$R_t = 40865.4 - 0.05NL_t \quad (d)$$

13. $L_t = (S_t + R_t)0.6464$ (e)

(b)–(e) 得：
$$(S_t + R_t)0.6464 - NL_t = 2170 \quad (f)$$
(f)-0.6464(c) 得：
$$0.6464R_t + 0.6464NS_t - NL_t = 153.232 \quad (g)$$
将 (g) 减去 0.6464 倍的 (d) 得：
$$0.6464NS_t - 1.0323NL_t = -26262.16 \quad (h)$$
最后，将 (h) 减去 0.6464 倍的 (a) 得：
$$NL_t = 7829.756$$
将 $NL_t$ 代入 (a) 得：
$$NS_t = -28123.94$$
将 $NL_t$ 代入 (b) 得：
$$L_t = 9999.756$$
将 $NS_t$ 代入 (c) 得：
$$S_t = -25003.94$$
将 $NL_t$ 代入 (d) 得：
$$R_t = 40473.91$$
将 $NL_t$ 代入 (12) 得：
$$i_tL_t = 158.193 + 0.0729NL_t = 211.39$$

14. $EAFCD_t = 0.6628[13935.46 - 211.39 - 0.05(7829.756)] = 8836.84$
15. $CMDIV_t = 0.3821(8836.84) = 3376.56$
16. $NUMCS_t = 2971 + NEWCS_t$
17. $NEWCS_t = \frac{-28123.94}{(1-0.05)P_t} = \frac{-29604.15}{P_t}$
18. $P_t = 19.9(EPS_t)$
19. $EPS_t = EAFCD_t / NUMCS_t = 8836.84/ NUMCS_t$

由 (18) 和 (19) 可知：
$$P_t = 175853.12/NUMCS_t$$
将 $P_t$ 代入 (17) 得：
$$NEWCS_t = \frac{-29604.15}{P_t} = -0.1684NUMCS_t$$
将 $NEWCS_t$ 代入 (16) 得：
$$NUMCS_t = 2971 - 0.1684NUMCS_t$$
$$\Rightarrow NUMCS_t = 2542.79$$
由此可知：
$$NEWCS_t = -0.1684(NUMCS_t) = -428.21$$
且
$EPS_t = 8836.84/ 2542.79=3.475$
(20) $DPS_t = CMDIV_t/ NUMCS_t= 3376.56/ 2542.79=1.328$
最后，每股价格等于：
$$P_t = 175853.12/NUMCS_t = 69.158$$

### 13b 的解答待完成

## 替代政策分析与股价预测：以 XYZ 公司为例

### A. 引言
本文的主要目的是以 XYZ 公司为例，分析替代政策。在 B 部分，我们使用 XYZ 公司的现金流量表来分析替代政策。在 C 部分，我们从四个方面讨论 Warren and Shelton 模型，特别是我们将讨论 20 个未知数和 21 个参数。在 D 部分，我们计算 21 个输入参数。在 E 部分，我们分别以手动方法和 Excel 方法对该方程组进行计算。对于手动方法，我们使用 2017 年的数据预测 2018 年。对于 Excel 方法，我们将预测 2018、2019 和 2020 年。在 F 部分，我们将通过改变增长率、债务权益比和市盈率进行敏感性分析。

### B. XYZ 公司的投资、融资、股利和生产政策
在本节中，学生应使用包含所有四项政策信息的现金流量表中的信息。此外，学生应使用课堂上学习过的政策，包括第 7、13、14、17 和 18 章，进行有意义的分析。

### C. Warren and Shelton 模型
Warren and Shelton 模型是一个包含 20 个未知数和 21 个输入参数的 20 方程模型。该模型包含以下四个部分：

-   1. 生成第 t 期的销售额和息税前利润
-   2. 生成第 t 期所需的总资产
-   3. 为所需资产水平融资
-   4. 生成第 t 期的每股数据

### D. 计算 21 个输入参数（这些变量的定义可在教材第 1168 页找到）
需要注意的是，大多数参数已在第一个项目中计算过。此外，要计算这些参数，学生应从四份财务报表中广泛搜索信息。

### E. 计算 20 个未知变量
-   1. 手动方法。
-   2. Excel 方法。

### F. 每股股价和重要财务报表项目的敏感性分析
在本节中，你应改变增长率、债务权益比和市盈率。

### G. 总结与结论

## 参考文献

Carleton, W. T. “An Analytical Model for Long-range Planning,” *Journal of Finance*, 25 (1970, pp. 291–315).

Carleton, W. T., C. L. Dick, Jr., and David H. Downes. “Financial Policy Models: Theory and Practice,” *Journal of Financial and Quantitative Analysis*, 8 (1973, pp. 691–709).

Francis, J. C. and D. R. Rowell. “A Simultaneous Equation Model of the Firm for Financial Analysis and Planning,” *Financial Management* 7 (Spring 1978, pp. 29–44).

Harrington, D. R. *Case Studies in Financial Decision-Making* (Chicago, IL: the Dryden Press, 1985).

Hillier, F. S. and G. J. Lieberman. *Introduction to Operation Research* (Oakland, CA: Holden-Day, 1986).

Lee, C. F. and J. Lee. *Financial Analysis and Planning: Theory and Application* 3rd Ed. (Singapore, World Scientific, 2017).

McLaughlin, H. S. and J. R. Boulding. *Financial Management with Lotus 1-2-3* (Englewood Cliffs, NJ: Prentice-Hall, 1986).

Myers, S. C. “Interaction of Corporate Financing and Investment Decisions,” *Journal of Finance*, 29 (March 1974, pp. 1–25).

Myers, S. C. and G. A. Pogue. “A Programming Approach to Corporate Financial Management,” *Journal of Finance*, 29 (May 1974, pp. 579–99).

Spies, R. “The Dynamics of Corporate Capital Budgeting,” *Journal of Finance*, 29 (June 1974, pp. 829–45).

Stern, J. M. “The Dynamics of Financial Planning,” *Analytical Methods in Financial Planning*, (1980, pp. 29–41).

Taggart, R. A., Jr. “A Model of Corporate Financing Decisions,” *Journal of Finance*, 32 (December 1977, pp. 1467–84).

Warren, J. and J. Shelton. “A Simultaneous Equations Approach to Financial Planning,” *Journal of Finance*, 26 (September 1971, pp. 1123–42).

| 数据 | 变量 | 描述 |
| :--- | :--- | :--- |
| 47,348.0 | $SALE_{t-1}$ | 模拟开始时公司的净销售额（收入）。$t-1 = 2004$ |
| 0.0687 | $GCALS_t$ | t 期间销售额增长率。 |
| 0.5770 | $RCA_{t-1}$ | 预期 t 期流动资产（CA）与销售额的比率。 |
| 0.2204 | $RFA_{t-1}$ | 预期 t 期固定资产（FA）与销售额的比率。 |
| 0.2941 | $RCL_{t-1}$ | 应付账款占销售额的百分比 |
| 0.0 | $PFDSK_{t-1}$ | 优先股 |
| 0.0 | $PFDIV_{t-1}$ | 优先股股利 |
| 2,565.0 | $L_{t-1}$ | 前期债务 |
| 395.0 | $LR_{t-1}$ | 债务偿还 |
| 3,120.0 | $S_{t-1}$ | 前期普通股 |
| 35,223.0 | $R_{t-1}$ | 前期留存收益 |
| 0.6179 | $b_{t-1}$ | 留存率 |
| 0.3372 | $T_{t-1}$ | 平均税率 |
| 0.0729 | $i_{t-1}$ | 前期平均利率 |
| 0.0729 | $i^N_{t-1}$ | 新债务的预期利率 |
| 0.2754 | $REBIT_{t-1}$ | 营业收入占销售额的百分比 |
| 0.05 | $U^L$ | 债务承销成本 |
| 0.05 | $U^E$ | 股权承销成本 |
| 0.6464 | $K_t$ | 债务与权益比率 |
| 2,971.0 | $NUMCS_{t-1}$ | 前期在外流通普通股数量 |
| 19.9 | $m_{t-1}$ | 市盈率 |

## 第五部分

## R程序在金融分析与衍生品中的应用

### 21.1 引言

衍生证券（如期货合约）的最佳用途之一是对冲。过去，学术界和实务界都对利用期货进行对冲的问题表现出极大兴趣。这一点从该领域大量发表的文章中可见一斑。

对冲的一个主要理论问题涉及最优对冲比率的确定。然而，最优对冲比率取决于待优化的特定目标函数。目前使用着许多不同的目标函数。例如，最广泛使用的对冲策略之一是基于最小化对冲组合的方差（例如，参见 Johnson 1960; Ederington 1979; Myers and Thompson 1989）。这种所谓的最小方差（MV）对冲比率易于理解和估计。然而，MV对冲比率完全忽略了对冲组合的预期收益。因此，除非个体是无限风险厌恶的，或者期货价格遵循纯鞅过程（即预期期货价格变化为零），否则该策略通常与均值-方差框架不一致。

最近有人提出了其他同时考虑对冲组合预期收益和风险（方差）的策略（例如，参见 Howard and D’Antonio 1984; Cecchetti et al. 1988; Hsin et al. 1994）。这些策略与均值-方差框架一致。然而，可以证明，如果期货价格遵循纯鞅过程，那么最优均值-方差对冲比率将与MV对冲比率相同。

基于均值-方差策略的另一个方面是，尽管它们是对MV策略的改进，但要使它们与预期效用最大化原则一致，要么效用函数需要是二次的，要么收益率应为联合正态分布。如果这两个假设都不成立，那么对冲比率可能相对于预期效用最大化原则不是最优的。一些研究人员通过基于预期效用最大化推导最优对冲比率来解决这个问题（例如，参见 Cecchetti et al. 1988; Lence 1995, 1996）。然而，这种方法需要使用特定的效用函数和特定的收益率分布。

人们尝试消除这些关于效用函数和收益率分布的特定假设。其中一些方法涉及最小化均值扩展基尼（MEG）系数，这与随机占优的概念一致（例如，参见 Cheung et al. 1990; Kolb and Okunev 1992, 1993; Lien and Luo 1993a; Shalit 1995; Lien and Shaffer 1999）。Shalit (1995) 表明，如果价格服从正态分布，那么基于MEG的对冲比率将与MV对冲比率相同。

最近，有人提出了基于广义半方差（GSV）或下偏矩的对冲比率（例如，参见 De Jong et al. 1997; Lien and Tse 1998, 2000; Chen et al. 2001）。这些对冲比率也与随机占优的概念一致。此外，这些基于GSV的对冲比率还有另一个吸引人的特点，即它们通过GSV来衡量组合风险，这与管理者感知的风险一致，因为它强调低于目标收益率的收益（参见 Crum et al. 1981; Lien and Tse 2000）。Lien and Tse (1998) 表明，如果期货和现货收益率服从联合正态分布，并且期货价格遵循纯鞅过程，那么最小GSV对冲比率将等于MV对冲比率。最后，Hung et al. (2006) 提出了一种相关的对冲比率，该比率在选择对冲比率时最小化与对冲组合相关的风险价值。如果期货价格遵循纯鞅过程，该对冲比率也将等于MV对冲比率。

上述大多数研究（Lence 1995, 1996 除外）忽略了交易成本以及对其他证券的投资。Lence (1995, 1996) 推导了将交易成本和对其他证券投资纳入模型的最优对冲比率。使用CARA效用函数，Lence发现，在某些情况下，最优对冲比率为零；即最优对冲策略是完全不对冲。

除了在推导最优对冲比率时使用不同的目标函数外，先前的研究在对冲比率的动态性质方面也存在差异。例如，一些研究假设对冲比率随时间保持不变。因此，这些静态对冲比率是使用无条件概率分布估计的（例如，参见 Ederington 1979; Howard and D'Antonio 1984; Benet 1992; Kolb and Okunev 1992, 1993; Ghosh 1993）。另一方面，一些研究允许对冲比率随时间变化。在某些情况下，这些动态对冲比率是使用与ARCH（自回归条件异方差）和GARCH（广义自回归条件异方差）等模型相关的条件分布来估计的（例如，参见 Cecchetti et al. 1988; Baillie and Myers 1991; Kroner and Sultan 1993; Sephton 1993a）。基于GARCH的方法最近被Lee and Yoder (2007) 扩展，他们使用了体制转换模型。或者，可以通过考虑多期模型使对冲比率动态化，其中允许对冲比率在不同期间变化。这是Lien and Luo (1993b) 使用的方法。

在估计对冲比率时，目前采用着许多不同的技术，从简单到复杂。例如，其中一些使用简单的方法，如普通最小二乘（OLS）技术（例如，参见 Ederington 1979; Malliaris and Urrutia 1991; and Benet 1992）。然而，其他方法使用更复杂的方法，如条件异方差（ARCH或GARCH）方法（例如，参见 Cecchetti et al. 1988; Baillie and Myers 1991; Sephton 1993a）、随机系数方法（例如，参见 Grammatikos and Saunders 1983）、协整方法（例如，参见 Ghosh 1993; Lien and Luo 1993b; and Chou et al. 1996）或协整-异方差方法（例如，参见 Kroner and Sultan 1993）。最近，Lien and Shrestha (2007) 建议使用小波分析来匹配数据频率与对冲期限。最后，Lien and Shrestha (2010) 还建议在估计最小方差对冲比率时使用多元偏正态分布。

很明显，推导和估计对冲比率有几种不同的方法。在本章中，我们将回顾这些不同的技术和方法，并考察它们之间的关系。

本章分为六个部分。在第21.2节中，讨论了推导最优对冲比率的替代理论。第21.3节介绍了各种估计方法。第21.4节介绍了应用OLS、GARCH、CECM模型估计最优对冲比率。第21.5节讨论了对冲期限长度、期货合约到期日、数据频率和对冲有效性之间的关系。最后，在第21.6节中，我们提供了总结和结论。

### 21.2 推导最优对冲比率的替代理论

对冲的基本概念是结合现货市场和期货市场的投资，形成一个将消除（或减少）其价值波动的组合。具体来说，考虑一个由$C_s$单位的多头现货头寸和$C_f$单位的空头期货头寸组成的组合。$^1$ 令$S_t$和$F_t$分别表示时间$t$的现货和期货价格。由于期货合约用于减少现货头寸的波动，因此形成的组合被称为对冲组合。对冲组合的收益率$R_h$由下式给出：

$$R_h = \frac{C_s S_t R_s - C_f F_t R_f}{C_s S_t} = R_s - h R_f, \quad (21.1a)$$

其中$h = \frac{C_f F_t}{C_s S_t}$是所谓的对冲比率，$R_s = \frac{S_{t+1} - S_t}{S_t}$和$R_f = \frac{F_{t+1} - F_t}{F_t}$分别是现货和期货头寸的所谓单期收益率。有时，对冲比率是根据价格变化（利润）而非收益率来讨论的。在这种情况下，对冲组合的利润$\Delta V_H$和对冲比率$H$分别由下式给出：

$$\Delta V_H = C_s \Delta S_t - C_f \Delta F_t \quad \text{and} \quad H = \frac{C_f}{C_s}, \quad (21.1b)$$

其中$\Delta S_t = S_{t+1} - S_t$和$\Delta F_t = F_{t+1} - F_t$。

对冲的主要目标是选择最优对冲比率（$h$或$H$）。如上所述，最优对冲比率将取决于待优化的特定目标函数。此外，对冲比率可以是静态的或动态的。在A和B小节中，我们将先讨论静态对冲比率，然后讨论动态对冲比率。

需要注意的是，在上述设定中，假设现金头寸是固定的，我们只寻找最优的期货头寸。大多数对冲文献假设现金头寸是固定的，这种设定适用于金融期货。然而，当我们处理

$^1$ 不失一般性，我们假设期货合约的规模为1。

## 21.2.1 静态情形

我们在此考虑，如果套期保值比率随时间保持不变，则称其为静态的。本章回顾的静态套期保值比率可分为八类，如表21.1所示。我们将在本章中逐一讨论。

### 21.2.1.1 最小方差套期保值比率

应用最广泛的静态套期保值比率是最小方差（MV）套期保值比率。Johnson (1960) 通过最小化投资组合风险推导出该比率，其中风险由套期保值组合价值变化的方差给出，如下所示：

$$Var(\Delta V_H) = C_s^2 Var(\Delta S) + C_f^2 Var(\Delta F) - 2 C_s C_f Cov(\Delta S, \Delta F)$$

在此情况下，MV套期保值比率为：

$$H_f^* = \frac{C_f}{C_s} = \frac{Cov(\Delta S, \Delta F)}{Var(\Delta F)} \tag{21.2a}$$

或者，如果我们使用定义 (21.1a) 并用 $Var(R_h)$ 表示投资组合风险，那么MV套期保值比率是通过最小化 $Var(R_h)$ 得到的，其表达式为：

$$Var(R_h) = Var(R_s) + h^2 Var(R_f) - 2h Cov(R_s, R_f).$$

在这种情况下，MV套期保值比率为：

$$h_f^* = \frac{Cov(R_s, R_f)}{Var(R_f)} = \rho \frac{\sigma_s}{\sigma_f}, \tag{21.2b}$$

其中 $\rho$ 是 $R_s$ 和 $R_f$ 之间的相关系数，$\sigma_s$ 和 $\sigma_f$ 分别是 $R_s$ 和 $R_f$ 的标准差。

MV套期保值比率的优点在于其易于理解且计算简单。然而，通常MV套期保值比率与均值-方差框架不一致，因为它忽略了套期保值组合的预期回报。要使MV套期保值比率与均值-方差框架一致，要么投资者需要是无限风险厌恶的，要么期货合约的预期回报需要为零。

### 21.2.1.2 最优均值-方差套期保值比率

各种研究在推导套期保值比率时同时考虑了风险和回报。例如，Hsin等人 (1994) 推导出最大化以下效用函数的最优套期保值比率：

$$Max_{C_f} V(E(R_h), \sigma; A) = E(R_h) - 0.5A\sigma_h^2, \tag{21.3}$$

其中 A 代表风险厌恶参数。显然，该效用函数同时包含了风险和回报。因此，基于此效用函数的套期保值比率将与均值-方差框架一致。最优期货合约数量和最优套期保值比率分别由下式给出：

$$h_2 = -\frac{C_f^* F}{C_s S} = -\left[ \frac{E(R_f)}{A\sigma_f^2} - \rho \frac{\sigma_s}{\sigma_f} \right] \tag{21.4}$$

与此类套期保值比率相关的一个问题是，为了推导出最优套期保值比率，我们需要知道个体的风险厌恶参数。此外，不同的个体将根据其风险厌恶参数的值选择不同的最优套期保值比率。

由于MV套期保值比率易于理解且计算简单，了解在什么条件下上述套期保值比率与MV套期保值比率相同将是有趣且有用的。从公式 (21.2b) 和 (21.4) 可以看出，如果 $A \rightarrow \infty$ 或 $E(R_f) = 0$，那么 $h_2$ 将等于MV套期保值比率 $h_f^*$。第一个条件只是对无限风险厌恶个体的重述。然而，第二个条件并未对风险厌恶程度施加任何限制，这一点很重要。它意味着，即使个体不是无限风险厌恶的，如果期货合约的预期回报为零（即期货价格遵循简单的鞅过程），那么MV套期保值比率将与最优均值-方差套期保值比率相同。因此，如果期货价格遵循简单的鞅过程，那么我们不需要知道投资者的风险厌恶参数就能找到最优套期保值比率。

### 21.2.1.3 夏普套期保值比率

在套期保值策略中纳入投资组合回报的另一种方法是使用风险-回报权衡（夏普比率）标准。Howard 和 D'Antonio (1984) 通过最大化投资组合超额回报与其波动率的比率来考虑最优期货合约水平：

$$\underset{C_f}{\text{Max}} \ \theta = \frac{E(R_h) - R_F}{\sigma_h} \tag{21.5}$$

其中 $\sigma_h^2 = Var(R_h)$，$R_F$ 代表无风险利率。在这种情况下，最优期货头寸数量 $C_f^*$ 由下式给出：

$$C_f^* = -C_s \frac{(S/F)(\sigma_s/\sigma_f)\left[\frac{\sigma_s}{\sigma_f}\left(\frac{E(R_f)}{E(R_s)-R_F}\right) - \rho\right]}{\left[1 - \frac{\sigma_s}{\sigma_f}\left(\frac{E(R_f)\rho}{E(R_s)-R_F}\right)\right]} \tag{21.6}$$

从最优期货头寸，我们可以得到以下最优套期保值比率：

$$h_3 = -\frac{(\sigma_s/\sigma_f)\left[\frac{\sigma_s}{\sigma_f}\left(\frac{E(R_f)}{E(R_s)-R_F}\right) - \rho\right]}{\left[1 - \frac{\sigma_s}{\sigma_f}\left(\frac{E(R_f)\rho}{E(R_s)-R_F}\right)\right]} \tag{21.7}$$

同样，如果 $E(R_f) = 0$，那么 $h_3$ 简化为：

$$h_3 = \left(\frac{\sigma_s}{\sigma_f}\right)\rho \tag{21.8}$$

这与MV套期保值比率 $h_f^*$ 相同。

正如 Chen 等人 (2001) 指出的，夏普比率是套期保值比率的高度非线性函数。因此，通过令一阶导数为零推导出的公式 (21.7) 可能导致最小化而非最大化夏普比率的套期保值比率。如果夏普比率相对于套期保值比率的二阶导数为正而非负，就会出现这种情况。此外，最优套期保值比率可能未定义，就像 Chen 等人 (2001) 遇到的情况一样，其中夏普比率随套期保值比率单调递增。

### 21.2.1.4 最大期望效用套期保值比率

到目前为止，我们讨论了仅包含风险的套期保值比率，以及同时包含风险和回报的套期保值比率。在推导最优套期保值比率时同时考虑预期回报和风险的方法与均值-方差框架一致。然而，除非效用函数是二次的或回报是联合正态分布的，否则这些方法可能与期望效用最大化原则不一致。因此，为了使套期保值比率与期望效用最大化原则一致，我们需要推导出最大化期望效用的套期保值比率。然而，为了最大化期望效用，我们需要假设一个特定的效用函数。例如，Cecchetti 等人 (1988) 推导出最大化期望效用的套期保值比率，其中效用函数被假设为期末财富的对数。具体来说，他们推导出最大化以下期望效用函数的最优套期保值比率：

$$\int_{R_s} \int_{R_f} \log[1 + R_s - hR_f] f(R_s, R_f) dR_s dR_f,$$

其中密度函数 $f(R_s, R_f)$ 被假设为二元正态分布。使用三阶线性二元ARCH模型来获取条件方差和协方差矩阵，并使用数值程序来最大化关于套期保值比率的目标函数。²

## 表21.1 不同静态套期保值比率列表

| 套期保值比率 | 目标函数 |
| :--- | :--- |
| 最小方差（MV）套期保值比率 | 最小化 $R_h$ 的方差 |
| 最优均值-方差套期保值比率 | 最大化 $E(R_h) - \frac{A}{2} Var(R_h)$ |
| 夏普套期保值比率 | 最大化 $\frac{E(R_h) - R_F}{\sqrt{Var(R_h)}}$ |
| 最大期望效用套期保值比率 | 最大化 $E[U(W_1)]$ |
| 最小均值扩展基尼（MEG）系数套期保值比率 | 最小化 $\Gamma_v(R_h v)$ |
| 最优均值-MEG套期保值比率 | 最大化 $E[R_h] - \Gamma_v(R_h v)$ |
| 最小广义半方差（GSV）套期保值比率 | 最小化 $V_{\delta, \alpha}(R_h)$ |
| 最大均值-GSV套期保值比率 | 最大化 $E[R_h] - V_{\delta, \alpha}(R_h)$ |
| 在给定时间段 $\tau$ 内的最小VaR套期保值比率 | 最小化 $Z_\alpha \sigma_h \sqrt{\tau} - E[R_h]\tau$ |

注释
1. $R_h$ = 套期保值组合的回报
$E(R_h)$ = 套期保值组合的预期回报
$Var(R_h)$ = 套期保值组合回报的方差
$\sigma_h$ = 套期保值组合回报的标准差
$Z_\alpha$ = 标准正态分布在 $\alpha$ 处的左百分位数的负值
$A$ = 风险厌恶参数
$R_F$ = 无风险证券的回报
$E(U(W_1))$ = 期末财富的期望效用
$\Gamma_v(R_h v)$ = $R_h$ 的均值扩展基尼系数
$V_{\delta, \alpha}(R_h)$ = $R_h$ 的广义半方差
2. 当 $W_1$ 由公式 (21.17) 给出时，最大期望效用套期保值比率包括了 Lence (1995, 1996) 考虑的套期保值比率## 21.2.1.5 最小均值扩展基尼系数对冲比率

推导最优对冲比率的这种方法与随机优势的概念一致，并使用了均值扩展基尼系数。Cheung 等人 (1990)、Kolb 和 Okunev (1992)、Lien 和 Luo (1993a)、Shalit (1995) 以及 Lien 和 Shaffer (1999) 都考虑了这种方法。它最小化如下定义的 MEG 系数 $\Gamma_v(R_h)$：

$$ \Gamma_v(R_h) = -vCov\left(R_h, (1 - G(R_h))^{v-1}\right), \quad (21.9) $$

其中 $G$ 是累积概率分布，$v$ 是风险厌恶参数。注意，$0 \le v < 1$ 意味着风险偏好者，$v = 1$ 意味着风险中性投资者，而 $v > 1$ 意味着风险厌恶型投资者。Shalit (1995) 已经证明，如果期货和现货收益率服从联合正态分布，那么最小 MEG 对冲比率将与 MV 对冲比率相同。

## 21.2.1.6 最优均值-MEG 对冲比率

Kolb 和 Okunev (1993) 并未最小化 MEG 系数，而是考虑最大化如下定义的效用函数：

$$ U(R_h) = E(R_h) - \Gamma_v(R_h). \quad (21.10) $$

基于式 (21.10) 定义的效用函数的对冲比率被称为 M-MEG 对冲比率。MEG 与 M-MEG 对冲比率的区别在于，MEG 对冲比率忽略了套期保值组合的预期回报。同样，如果期货价格遵循鞅过程（即 $E(R_f) = 0$），那么 MEG 对冲比率将与 M-MEG 对冲比率相同。

## 21.2.1.7 最小广义半方差对冲比率

近年来，有人提出了一种确定对冲比率的新方法（参见 De Jong 等人 1997；Lien 和 Tse 1998, 2000；Chen 等人 2001）。这种新方法基于广义半方差与预期效用之间的关系，该关系由 Fishburn (1977) 和 Bawa (1978) 讨论过。在这种情况下，最优对冲比率通过最小化下面给出的 GSV 获得：

$$ V_{\delta,\alpha}(R_h) = \int_{-\infty}^{\delta} (\delta - R_h)^{\alpha} dG(R_h), \quad \alpha > 0, \quad (21.11) $$

其中 $G(R_h)$ 是套期保值组合收益率 $R_h$ 的概率分布函数。参数 $\delta$ 和 $\alpha$（均为实数）分别代表目标收益率和风险厌恶程度。这种风险的定义方式使得投资者只将低于目标收益率 ($\delta$) 的回报视为风险。可以证明（参见 Fishburn 1977）$\alpha < 1$ 代表风险偏好型投资者，而 $\alpha > 1$ 代表风险厌恶型投资者。

GSV 由于强调低于目标收益率的回报，与管理者所感知的风险一致（参见 Crum 等人 1981；Lien 和 Tse 2000）。此外，正如 Fishburn (1977) 和 Bawa (1978) 所示，GSV 与随机优势的概念一致。Lien 和 Tse (1998) 表明，如果期货和现货收益率服从联合正态分布，并且期货价格遵循纯鞅过程，那么通过最小化 GSV 获得的 GSV 对冲比率将与 MV 对冲比率相同。

## 21.2.1.8 最优均值-广义半方差对冲比率

Chen 等人 (2001) 通过在推导最优对冲比率时纳入平均收益率，将 GSV 对冲比率扩展为均值-GSV 对冲比率。M-GSV 对冲比率通过最大化以下均值-风险效用函数获得，该函数类似于传统的基于均值-方差的效用函数（见式 (21.3)）：

$$ U(R_h) = E[R_h] - V_{\delta,\alpha}(R_h). \quad (21.12) $$

这种对冲比率方法没有使用风险厌恶参数来乘以 GSV，不像传统的均值-风险模型那样（参见 Hsin 等人 1994 和式 (21.3)）。这是因为风险厌恶参数已经包含在 GSV $V_{\delta,\alpha}(R_h)$ 的定义中。同样，如果期货价格遵循纯鞅过程，M-GSV 对冲比率将与 GSV 对冲比率相同。

## 21.2.1.9 最小在险价值对冲比率

Hung 等人 (2006) 提出了一种新的对冲比率，它最小化套期保值组合的在险价值。具体而言，对冲比率 $h$ 通过最小化套期保值组合在给定时间段 $\tau$ 内的以下在险价值导出：

$$ VaR(R_h) = Z_{\alpha}\sigma_h\sqrt{\tau} - E[R_h]\tau. \quad (21.13) $$

由此得到的最优对冲比率，被 Hung 等人 (2006) 称为零 VaR 对冲比率，由下式给出

$$ h^{VaR} = \rho\frac{\sigma_s}{\sigma_f} - E[R_f]\frac{\sigma_s}{\sigma_f}\sqrt{\frac{1 - \rho^2}{Z_{\alpha}^2\sigma_f^2 - E[R_f]^2}} \quad (21.14) $$

很明显，如果期货价格遵循鞅过程，零 VaR 对冲比率将与 MV 对冲比率相同。

## 21.2.2 动态情形

到目前为止，我们考察的是对冲比率固定在最优水平，并在套期保值期间不进行修正的情况。然而，随着时间推移改变对冲比率可能是有益的。允许对冲比率变化的一种方法是根据当前（或条件）的协方差 ($\sigma_{sf}$) 和方差 ($\sigma_{f}^{2}$) 信息重新计算对冲比率。这涉及基于条件信息（即 $\sigma_{sf}|\Omega_{t-1}$ 和 $\sigma_{f}^{2}|\Omega_{t-1}$）而不是非条件信息来计算对冲比率。在这种情况下，MV 对冲比率为：

$$ h_1 | \Omega_{t-1} = - \frac{\sigma_{sf} | \Omega_{t-1}}{\sigma_{f}^{2} | \Omega_{t-1}} $$

基于新信息对对冲比率的调整可以使用诸如 ARCH 和 GARCH（稍后讨论）等条件模型来实现，或者使用移动窗口估计方法。

使对冲比率动态化的另一种方法是使用体制转换 GARCH 模型（稍后讨论），如 Lee 和 Yoder (2007) 所建议的那样。该模型假设存在两种不同的体制，每种体制与不同的参数集相关联，并且在实施此类方法时还必须估计体制转换的概率。或者，我们可以通过考虑多期模型来允许对冲比率在套期保值期间变化，这就是 Lien 和 Luo (1993b) 使用的方法。

Lien 和 Luo (1993b) 考虑了具有 T 个计划期的对冲，并最小化计划期末财富 $W_T$ 的方差。考虑以下情形：$C_{s,t}$ 是 t 期期初的现货头寸，相应的期货头寸由 $C_{f,t} = -b_t C_{s,t}$ 给出。计划期末的财富 $W_T$ 由下式给出：

$$
\begin{aligned}
W_T &= W_0 + \sum_{t=0}^{T-1} C_{s,t}[S_{t+1} - S_t - b_t(F_{t+1} - F_t)] \quad (21.15) \\
&= W_0 + \sum_{t=0}^{T-1} C_{s,t}[\Delta S_{t+1} - b_t \Delta F_{t+1}].
\end{aligned}
$$

最优的 $b_t$ 由以下递归公式给出：

$$ b_t = \frac{Cov(\Delta S_{t+1}, \Delta F_{t+1})}{Var(\Delta F_{t+1})} + \sum_{i=t+1}^{T-1} \left( \frac{C_{s,i}}{C_{s,t}} \right) \frac{Cov(\Delta F_{t+1}, \Delta S_{t+1} + b_t \Delta F_{t+1})}{Var(\Delta F_{t+1})} \quad (21.16) $$

从式 (21.16) 可以清楚地看出，最优对冲比率 $b_t$ 将随时间变化。由于式 (21.16) 右侧的第二项，多期对冲比率将不同于单期对冲比率。然而，有趣的是，如果当前期货价格的变化与未来期货价格的变化或未来现货价格的变化相关，那么多期对冲比率将不同于单期对冲比率。

## 21.2.3 存在生产和替代投资机会的情形

A 和 B 小节中考虑的所有模型都假设现货头寸是固定或预先确定的，因此忽略了生产。如前所述，这种假设对于金融期货可能是合适的。然而，当我们考虑商品期货时，应当考虑生产，在这种情况下，现货头寸就成为决策变量之一。在一个重要的章节中，Lence (1995) 将具有固定或预先确定现货头寸的模型扩展到包含生产的模型。在他的模型中，Lence (1995) 还纳入了投资于无风险资产和其他风险资产、借款以及交易成本的可能性。我们将简要讨论 Lence (1995) 考虑的模型。

Lence (1995) 考虑一个决策者，其效用是期末财富 $U(W_1)$ 的函数，满足 $U' > 0$ 和 $U'' < 0$。在决策日期（$t = 0$），决策者将生产 Q 单位商品，以便在期末日期（$t = 1$）以随机的现金价格 $P_1$ 出售。在决策日期，决策者可以以无风险借出利率 ($R_L - 1$) 借出 L 美元，以借款利率 ($R_B - 1$) 借入 B 美元，投资 I 美元于产生随机收益率 ($R_I - 1$) 的不同活动，并以期货价格 $F_0$ 卖出 X 期货。期货交易的交易成本为每交易单位商品 f 美元，在期末日期支付。因此，期末财富 ($W_1$) 由下式给出：

$$ W_1 = W_0 R = P_1 Q + (F_0 - F_1) X - f |X| - R_B B + R_L L + R_I I, \quad (21.17) $$

其中 R 是多元化投资组合的回报率。决策者将在满足以下约束条件下最大化预期效用：

$$ W_0 + B \geq v(Q) Q + L + I, \quad 0 \leq B \leq k_B v(Q) Q, \quad k_B \geq 0, \quad L \geq k_L F_0 |X|, \quad k_L \geq 0, \quad I \geq 0, $$

其中 $v(Q)$ 是平均成本函数，$k_B$ 是代理人可借入的最大金额（以他初始财富的比例表示），$k_L$ 是期货合约的安全边际。

利用这个框架，Lence (1995) 引入了两种机会成本：替代投资机会成本## 21.3 估算最优对冲比率的其他方法

在第 21.2 节中，我们讨论了推导最优对冲比率的不同方法。然而，为了在实践中应用这些最优对冲比率，我们需要对这些对冲比率进行估算。估算的方法多种多样。本节我们将简要讨论这些估算方法。

### 21.3.1 最小方差 (MV) 对冲比率的估算

#### 21.3.1.1 OLS 方法

估算 MV 对冲比率的传统方法涉及使用 OLS 技术将现货价格的变化对期货价格的变化进行回归（例如，参见 Junkus and Lee 1985）。具体来说，回归方程可以写为：

$$\Delta S_t = a_0 + a_1 \Delta F_t + e_t, \quad (21.20)$$

其中，MV 对冲比率 $H_j$ 的估计值为 $a_1$。OLS 技术相当稳健且易于使用。但是，为了使 OLS 技术有效且高效，必须满足与 OLS 回归相关的假设。一个假设未完全满足的情况是回归中的误差项存在异方差性。这种情况稍后将进行讨论。

OLS 方法的另一个问题，正如 Myers and Thompson (1989) 所指出的，在于它使用的是无条件样本矩，而不是使用当前可用信息的条件样本矩。他们建议在方程 (21.2a) 中使用条件协方差和条件方差。在这种情况下，最优对冲比率的条件版本（方程 (21.2a)）将采取以下形式：

$$H_j^* = \frac{C_f}{C_s} = \frac{Cov(\Delta S, \Delta F)|\Omega_{t-1}}{Var(\Delta F)|\Omega_{t-1}}. \quad (21.2a^*)$$

假设当前信息（$\Omega_{t-1}$）包含一个变量向量（$X_{t-1}$），且现货和期货价格变化由以下均衡模型生成：

$$\Delta S_t = X_{t-1}\alpha + u_t,$$

$$\Delta F_t = X_{t-1}\beta + v_t.$$

在这种情况下，MV 对冲比率的极大似然估计量由下式给出（参见 Myers and Thompson 1989）：

$$\hat{h}|X_{t-1} = \frac{\hat{\sigma}_{uv}}{\hat{\sigma}_v^2}, \quad (21.21)$$

其中 $\hat{\sigma}_{uv}$ 是残差 $u_t$ 和 $v_t$ 之间的样本协方差，$\hat{\sigma}_v^2$ 是残差 $v_t$ 的样本方差。通常，从方程 (21.20) 得到的 OLS 估计量将与方程 (21.21) 给出的不同。要使这两个估计量相同，现货和期货价格必须由以下模型生成：

$$\Delta S_t = \alpha_0 + u_t, \quad \Delta F_t = \beta_0 + v_t.$$

换句话说，如果现货和期货价格遵循随机游走，那么无论是否存在漂移，这两个估计量将是相同的。否则，从 OLS 回归 (21.20) 估计出的对冲比率将不是最优的。现在我们展示如何使用 SAS 通过 OLS 方法估算对冲比率。

#### 21.3.1.2 多元偏正态分布方法

估算 MV 对冲比率的另一种方法基于假设现货价格和期货价格遵循多元偏正态分布，如 Lien and Shrestha (2010) 所建议。在偏正态分布下，协方差矩阵的估计可能不同于通常正态分布下的协方差矩阵估计，从而导致 MV 对冲比率的估计不同。令 $Y$ 为一个 k 维随机向量。如果 $Y$ 的概率密度函数由下式给出，则称 $Y$ 具有偏正态分布：

$f_Y(y) = 2\phi_k(y, \Omega_Y)\Phi(\alpha'y)$

其中 $\alpha$ 是一个 k 维列向量，$\phi_k(y, \Omega_Y)$ 是均值为零且相关矩阵为 $\Omega_Y$ 的 k 维标准正态随机变量的概率密度函数，$\Phi(\alpha'y)$ 是在 $\alpha'y$ 处取值的一维标准正态随机变量的概率分布函数。

#### 21.3.1.3 ARCH 和 GARCH 方法

自 ARCH 和 GARCH 模型发展以来，估算对冲比率的 OLS 方法已得到推广，以考虑方程 (21.20) 中误差项的异方差性质。在这种情况下，在估算对冲比率时，不再使用无条件样本方差和协方差，而是使用来自 GARCH 模型的条件方差和协方差。如上所述，这种技术允许在对冲期间更新对冲比率。

考虑以下双变量 GARCH 模型（参见 Cecchetti et al. 1988; Baillie and Myers 1991）：

$\begin{bmatrix} \Delta S_t \\ \Delta F_t \end{bmatrix} = \begin{bmatrix} \mu_1 \\ \mu_2 \end{bmatrix} + \begin{bmatrix} e_{1t} \\ e_{2t} \end{bmatrix} \Leftrightarrow \Delta Y_t = \mu + e_t,$

$e_t | \Omega_{t-1} \sim N(0, H_t), \quad H_t = \begin{bmatrix} H_{11,t} & H_{12,t} \\ H_{12,t} & H_{22,t} \end{bmatrix},$

$vec(H_t) = C + A \, vec(e_{t-1}e'_{t-1}) + B \, vec(H_{t-1}). \quad (21.22)$

在时间 $t$ 的条件 MV 对冲比率为 $h_{t-1} = H_{12,t}/H_{22,t}$。该模型允许对冲比率随时间变化，从而产生一系列对冲比率，而不是整个对冲期的一个单一比率。方程 (21.22) 代表一个 GARCH 模型。如果 $B$ 等于零，则此 GARCH 模型将简化为 ARCH 模型。

该模型可以扩展，以包含多于一种类型的现货和期货合约（参见 Sephton 1993a）。例如，考虑一个由现货小麦（$S_{1,t}$）、现货油菜籽（$S_{2,t}$）、小麦期货（$F_{1,t}$）和油菜籽期货（$F_{2,t}$）组成的投资组合。那么我们有以下多元 GARCH 模型：

$\begin{bmatrix} \Delta S_{1t} \\ \Delta S_{2t} \\ \Delta F_{1t} \\ \Delta F_{2t} \end{bmatrix} = \begin{bmatrix} \mu_1 \\ \mu_2 \\ \mu_3 \\ \mu_4 \end{bmatrix} + \begin{bmatrix} e_{1t} \\ e_{2t} \\ e_{3t} \\ e_{4t} \end{bmatrix} \Leftrightarrow \Delta Y_t = \mu + e_t,$

$e_t | \Omega_{t-1} \sim N(0, H_t).$

MV 对冲比率可以使用与上述类似的技术进行估算。例如，条件 MV 对冲比率由现货和期货价格变化之间的条件协方差除以期货价格变化的条件方差给出。现在我们展示如何使用 SAS 通过 ARCH 和 GARCH 模型估算比率。

#### 21.3.1.4 体制转换 GARCH 模型

上述讨论的 GARCH 模型可以进一步扩展，允许体制转换，如 Lee and Yoder (2007) 所建议。在此模型下，数据生成过程可以处于两个状态或体制之一，由状态变量 $s_t = \{1, 2\}$ 表示，该变量被假设遵循一阶马尔科夫过程。状态转移概率被假设遵循逻辑分布，其转移概率由下式给出

$\text{Pr}(s_t = 1 | s_{t-1} = 1) = \frac{e^{p_0}}{1 + e^{p_0}} \quad \& \quad \text{Pr}(s_t = 2 | s_{t-1} = 2) = \frac{e^{q_0}}{1 + e^{q_0}}.$

条件协方差矩阵由下式给出

$H_{t,s_t} = \begin{bmatrix} h_{1,t,s_t} & 0 \\ 0 & h_{2,t,s_t} \end{bmatrix} \begin{bmatrix} 1 & \rho_{t,s_t} \\ \rho_{t,s_t} & 1 \end{bmatrix} \begin{bmatrix} h_{1,t,s_t} & 0 \\ 0 & h_{2,t,s_t} \end{bmatrix}$

其中

$h_{1,t,s_t}^2 = \gamma_{1,s_t} + \alpha_{1,s_t}e_{1,t-1}^2 + \beta_{1,s_t}h_{1,t-1}^2$

$h_{2,t,s_t}^2 = \gamma_{2,s_t} + \alpha_{2,s_t}e_{2,t-1}^2 + \beta_{2,s_t}h_{2,t-1}^2$

$\rho_{t,s_t} = (1 - \theta_{1,s_t} - \theta_{2,s_t})\rho + \theta_{1,s_t}\rho_{t-1} + \theta_{2,s_t}\phi_{t-1}$

$\phi_{t-1} = \frac{\sum_{j=1}^2 \hat{\varepsilon}_{1,t-j}\hat{\varepsilon}_{2,t-j}}{\sqrt{(\sum_{j=1}^2 \hat{\varepsilon}_{1,t-j}^2)(\sum_{j=1}^2 \hat{\varepsilon}_{2,t-j}^2)}}$

$\hat{\varepsilon}_{i,t} = \frac{e_{i,t}}{h_{it}}, \quad \theta_1, \theta_2 \ge 0 \quad \& \quad \theta_1 + \theta_2 \le 1$

一旦估计出条件协方差矩阵，时变的条件 MV 对冲比率即由现货和期货收益率之间的协方差除以期货收益率的方差给出。

## 21.3.1.5 随机系数法

处理异方差性还有另一种方法。该方法涉及使用Grammatikos和Saunders（1983）提出的随机系数模型。该模型采用了公式（21.20）的如下变化形式：

ΔS_t = β₀ + β_t ΔF_t + e_t, (21.23)

其中对冲比率β_t = β̄ + v_t 被假定为随机变量。这种随机系数模型在某些情况下可以提高对冲策略的有效性。然而，这种技术不允许对冲比率随时间更新，尽管在估计对冲比率时可以对随机性进行校正。

## 21.3.1.6 协整与误差修正法

迄今为止描述的技术都未考虑现货价格和期货价格序列可能是非平稳的这一可能性。如果这些序列具有单位根，那么这将引发一个不同的问题。如果两个序列如Engle和Granger（1987）所定义的那样是协整的，那么回归方程（21.20）将是误设的，并且必须在方程中包含一个误差修正项。由于套利条件将现货和期货价格联系在一起，从长期来看它们不可能偏离太远。因此，如果两个序列都遵循随机游走，那么我们预期这两个序列是协整的，在这种情况下，我们需要估计误差修正模型。这就需要使用协整分析。

协整分析涉及两个步骤。首先，每个序列必须进行单位根检验（例如，参见Dickey和Fuller 1981；Phillips和Perron 1988）。其次，如果发现两个序列都具有单个单位根，则必须进行协整检验（例如，参见Engle和Granger 1987；Johansen和Juselius 1990；以及Osterwald-Lenum 1992）。

如果发现现货价格和期货价格序列是协整的，那么对冲比率可以通过两个步骤进行估计（参见Ghosh 1993；Chou等人1996）。第一步涉及估计以下协整回归：

S_t = a + bF_t + u_t. (21.24)

第二步涉及估计以下误差修正模型：

ΔS_t = ρu_{t-1} + βΔF_t + Σδ_iΔF_{t-i} + Σθ_jΔS_{t-j} + e_j, (21.25)

其中u_t是来自协整回归的残差序列。对冲比率的估计值由β的估计值给出。一些研究人员（例如，参见Lien和Luo 1993b）假设长期协整关系是(S_t − F_t)，并估计以下误差修正模型：

ΔS_t = ρ(S_{t-1} - F_{t-1}) + βΔF_t + Σδ_iΔF_{t-i} + Σθ_jΔS_{t-j} + e_j. (21.26)

或者，Chou等人（1996）建议如下估计误差修正模型：

ΔS_t = α̂u_{t-1} + βΔF_t + Σδ_iΔF_{t-i} + Σθ_jΔS_{t-j} + e_j, (21.27)

其中û_{t-1} = S_{t-1} - (a + bF_{t-1})；即序列û_t是来自方程（21.24）的估计残差序列。对冲比率由方程（21.26）中的β给出。

Kroner和Sultan（1993）将误差修正模型与Cecchetti等人（1988）以及Baillie和Myers（1991）考虑的GARCH模型相结合，以估计最优对冲比率。具体来说，他们使用以下模型：

[Δlog_e(S_t) Δlog_e(F_t)] = [μ₁ μ₂] + [α_s(log_e(S_{t-1}) - log_e(F_{t-1})) α_f(log_e(S_{t-1}) - log_e(F_{t-1}))] + [e_{1t} e_{2t}], (21.28)

其中误差过程遵循GARCH过程。与之前一样，时间(t − 1)的对冲比率由h_{t−1} = H_{12,t}/H_{22,t}给出。

## 21.3.2 最优均值-方差与夏普对冲比率的估计

最优均值-方差和夏普对冲比率分别由公式（21.4）和（21.7）给出。这些对冲比率可以通过简单地将理论矩替换为样本矩来估计。例如，预期收益可以用样本平均收益替代，标准差可以用样本标准差替代，相关性可以用样本相关性替代。

## 21.3.3 最大期望效用对冲比率的估计

最大期望效用对冲比率涉及期望效用的最大化。这需要估计现货和期货价格变化的分布。一旦估计出分布，就需要使用数值技术来获得最优对冲比率。Cecchetti等人（1988）描述了这样一种方法，其中使用ARCH模型来估计所需的分布。

## 21.3.4 基于平均扩展吉尼系数的对冲比率估计

MEG对冲比率涉及最小化以下MEG系数：

$$\Gamma_{\nu}(R_h) = -\nu Cov\left(R_h, (1 - G(R_h))^{\nu-1}\right).$$

为了估计MEG系数，我们需要估计累积概率密度函数$G(R_h)$。累积概率密度函数通常通过对冲组合的观测收益率进行排序来估计。该过程的详细描述可以在Kolb和Okunev（1992）中找到，我们在此简要描述该过程。

累积概率分布使用排名估计如下：

$$G(R_{h,i}) = \frac{Rank(R_{h,i})}{N},$$

其中$N$是样本量。一旦我们有了概率分布函数的序列，就可以通过用样本协方差替换理论协方差来估计MEG，如下所示：

$$\Gamma_{\nu}^{sample}(R_h) = -\frac{\nu}{N} \sum_{i=1}^{N} (R_{h,i} - \bar{R}_h) \left( (1 - G(R_{h,i}))^{\nu-1} - \Theta \right), \quad (21.29)$$

其中

$$\bar{R}_h = \frac{1}{N} \sum_{i=1}^{N} R_{h,i} \quad \text{且} \quad \Theta = \frac{1}{N} \sum_{i=1}^{N} (1 - G(R_{h,i}))^{\nu-1}.$$

最优对冲比率现在由最小化估计MEG的对冲比率给出。由于没有解析解，需要应用数值方法来获得最优对冲比率。这种方法有时被称为经验分布法。

或者，可以使用Shalit（1995）提出的工具变量法来寻找MEG对冲比率。Shalit的方法为MEG对冲比率提供了以下解析解：

$$h^{IV} = \frac{Cov\left(S_{t+1}, [1 - G(F_{t+1})]^{\nu-1}\right)}{Cov\left(F_{t+1}, [1 - G(F_{t+1})]^{\nu-1}\right)}.$$

需要注意的是，为了使IV方法有效，期末财富($W_{t+1}$)的累积分布函数应与期货价格($F_{t+1}$)的累积分布相似；即$G(W_{t+1}) = G(F_{t+1})$。Lien和Shaffer（1999）发现基于IV的对冲比率($h^{IV}$)与最小MEG对冲比率有显著差异。

Lien和Luo（1993a）建议了一种估计MEG对冲比率的替代方法。该方法涉及使用非参数核函数估计累积分布函数，而不是使用上述建议的排序函数。

关于M-MEG对冲比率的估计，可以遵循经验分布法或非参数核方法来估计MEG系数。然后可以使用数值方法来估计最大化由公式（21.10）给出的目标函数的对冲比率。

## 21.3.5 基于广义半方差的对冲比率估计

GSV可以使用以下样本对应项从样本中估计：

$$V_{\delta, \alpha}^{sample}(R_h) = \frac{1}{N} \sum_{i=1}^{N} (\delta - R_{h,i})^{\alpha} U(\delta - R_{h,i}), \quad (21.30)$$

其中

$$U(\delta - R_{h,i}) = \begin{cases} 1 & \text{对于 } \delta \geq R_{h,i} \\ 0 & \text{对于 } \delta < R_{h,i}. \end{cases}$$

与MEG技术类似，最优GSV对冲比率可以通过选择最小化样本GSV ($V_{\delta, \alpha}^{sample}(R_h)$)的对冲比率来估计。数值方法可用于搜索最优对冲比率。类似地，M-GSV对冲比率可以通过最小化由公式（21.12）给出的均值-风险函数来获得，其中对冲组合的预期收益替换为样本平均收益，GSV替换为样本GSV。

可以使用Lien和Tse（2000）建议的核密度估计方法来估计GSV，数值技术可用于寻找最优GSV对冲比率。除了使用核方法，也可以采用条件异方差模型来估计密度函数。这是Lien和Tse（1998）使用的方法。

## 21.4 应用OLS、GARCH和CECM模型估计最优对冲比率²

在本节中，我们通过R语言应用OLS、GARCH和CECM模型来估计最优对冲比率。使用标普500指数及其期货的月度数据

² 用于估计本节中实证结果的R程序可以在附录21.4中找到。

## 21.5 对冲期限、期货合约到期日、数据频率与对冲有效性

本节我们将讨论对冲期限（对冲周期）长度、期货合约到期日、数据频率（例如，日度、周度、月度或季度）以及对冲有效性之间的关系。由于存在许多（不同到期日的）期货合约可用于对冲，问题在于最小方差（MV）对冲比率是否取决于用于对冲的期货合约的到期时间。Lee等人（1987）发现，MV对冲比率随着到期日的临近而增加。这意味着，如果我们使用临近到期的期货合约进行对冲，那么与使用到期日更长的期货合约相比，MV对冲比率将会更大。除了使用不同到期日的期货合约外，我们还可以使用不同频率的数据来估计MV对冲比率。例如，用于估计最优对冲比率的数据可以是日度、周度、月度或季度数据。同时，对冲期限可以从几个小时到一个多月不等。问题在于，所使用的数据频率与对冲期限长度之间是否存在关系。Malliaris和Urrutia（1991）以及Benet（1992）利用公式（21.20）和周度数据来估计最优对冲比率。根据Malliaris和Urrutia（1991）的研究，当对冲期限为一周时，事前对冲比对冲期限为四周时更有效。Benet（1992）发现，较短的对冲期限（四周）比较长的对冲期限（八周和十二周）更有效（在事前检验中）。这些实证结果似乎与以下论点一致：在估计MV对冲比率时，对冲期限的长度必须与所使用的数据频率相匹配。

假设现货价格和期货价格都是单位根过程，并且它们是协整的。在这种情况下，期货价格和现货价格可以由以下过程描述（参见Stock和Watson 1988；Hylleberg和Mizon 1989）：

```
$S_t = A_1 P_t + A_2 \tau_t, \quad (21.31a)$
$F_t = B_1 P_t + B_2 \tau_t, \quad (21.31b)$
$P_t = P_{t-1} + w_t, \quad (21.31c)$
$\tau_t = \alpha_1 \tau_{t-1} + v_t, \quad 0 \le |\alpha_1| < 1, \quad (21.31d)$
```

其中，$P_t$ 和 $\tau_t$ 是驱动现货和期货价格的永久性因素和暂时性因素，$w_t$ 和 $v_t$ 是白噪声过程。注意，$P_t$ 遵循纯随机游走过程，而 $\tau_t$ 遵循平稳过程。那么，对于 $k$ 期对冲期限的MV对冲比率由下式给出（参见Geppert 1995）：

```
$H_j^* = \frac{A_1 B_1 k \sigma_w^2 + 2 A_2 B_2 \left( \frac{1 - \alpha_1^k}{1 - \alpha_1^2} \right) \sigma_v^2}{B_1^2 k \sigma_w^2 + 2 B_2^2 \left( \frac{1 - \alpha_1^k}{1 - \alpha_1^2} \right) \sigma_v^2}. \quad (21.32)$
```

使用公式（21.32）而不是使用非重叠价格变化进行回归的一个优点是，它避免了与非重叠差分相关的样本量减少问题。

另一种将数据频率与对冲期限相匹配的方法是使用小波将时间序列分解为不同频率，正如Lien和Shrestha（2007）所建议的。这种分解可以在不损失样本量的情况下完成（详见Lien和Shrestha (2007)）。例如，日度现货和期货收益率序列可以使用最大重叠离散小波变换（MODWT）分解如下：

```
$R_{s,t} = B_{J,t}^s + D_{J,t}^s + D_{J-1,t}^s + \cdots + D_{1,t}^s$
$R_{f,t} = B_{J,t}^f + D_{J,t}^f + D_{J-1,t}^f + \cdots + D_{1,t}^f$
```

其中，$D_{j,t}^s$ 和 $D_{j,t}^f$ 分别是时间尺度长度为 $2^{j-1}$ 天的现货和期货收益率序列。$^4$ 类似地，$B_{J,t}^s$ 和 $B_{J,t}^f$ 代表对应于 $2^J$ 天及更长时间尺度的现货和期货收益率序列。

现在，我们可以运行以下回归来找到对冲期限等于 $2^{j-1}$ 天的对冲比率：

```
$D_{j,t}^s = \theta_{j,0} + \theta_{j,1} D_{j,t}^f + e_j \quad (21.33)$
```

其中，对冲比率的估计值由 $\theta_{j,1}$ 的估计值给出。

## 21.6 总结与结论

在本章中，我们回顾了推导最优对冲比率的各种方法，这些方法总结在附录21.1中。这些方法可以分为基于均值-方差的方法、期望效用最大化方法、基于均值-扩展基尼系数的方法以及基于广义半方差的方法。如果期货价格遵循纯鞅过程，并且期货价格和现货价格是联合正态分布的，那么所有这些方法都将得出与传统最小方差（MV）对冲比率相同的对冲比率。然而，如果这些条件不成立，那么基于各种方法的对冲比率将会不同。

MV对冲比率是理解最深入、应用最广泛的对冲比率。由于MV对冲比率的统计特性已广为人知，因此可以对MV对冲比率进行统计假设检验。例如，我们可以检验最优MV对冲比率是否与朴素对冲比率相同。由于MV对冲比率忽略了预期收益，除非期货价格遵循纯鞅过程，否则它将与均值-方差分析不一致。此外，如果鞅条件和正态性条件不成立，那么MV对冲比率将与期望效用最大化原则不一致。紧随MV对冲比率之后的是均值-方差对冲比率。即使这种对冲比率在推导最优对冲比率时纳入了预期收益，除非正态性条件成立或效用函数是二次型的，否则它将与期望效用最大化原则不一致。

为了使对冲比率与期望效用最大化原则保持一致，我们可以通过最大化期望效用来推导最优对冲比率。然而，要实施这种方法，我们需要假设一个特定的效用函数，并且我们需要对收益分布做出假设。因此，不同的效用函数将导致不同的最优套期保值比率。此外，此类套期保值比率的解析解尚不可知，需要应用数值方法。

最近有人提出了推导最优套期保值比率的新方法。这些方法包括基于均值-基尼系数的套期保值比率、基于半方差的套期保值比率和基于风险价值的套期保值比率。这些套期保值比率与二阶随机占优原则一致。因此，这类套期保值比率非常通用，因为它们与期望效用最大化原则一致，并且对效用函数的假设非常少。唯一的要求是边际效用为正，且效用函数的二阶导数为负。然而，这两种套期保值比率都不会产生唯一的套期保值比率。例如，基于均值-基尼系数的套期保值比率取决于风险厌恶参数（\nu），而基于半方差的套期保值比率取决于风险厌恶参数（z）和目标收益（\delta）。然而，值得注意的是，基于半方差的套期保值比率具有一定的吸引力，因为半方差作为风险度量与个人感知的风险是一致的。同样的论点也适用于基于风险价值的套期保值比率。

就最优套期保值比率的推导而言，几乎所有的推导都没有考虑交易成本。此外，这些推导不允许投资于现货和相应期货合约以外的证券。正如 Lence (1995) 所示，一旦我们放宽这些传统假设，由此产生的最优套期保值比率可能与传统假设下获得的比率大相径庭。Lence (1995) 的结果基于特定的效用函数和关于收益分布的其他一些假设。这些结果是否适用于基于均值扩展基尼系数以及基于半方差的套期保值比率，仍有待观察。

在本章中，我们还回顾了估计最优套期保值比率的各种方法，总结见附录 21.2。就传统 MV 套期保值比率的估计而言，文献中已提出了大量方法。这些方法从简单的回归方法到复杂的具有机制转换的协整异方差方法不等，其中一些估计方法还包括核密度函数方法和经验分布方法。除了许多基于均值-方差的套期保值比率外，估计都涉及数值技术的使用。这与大多数最优套期保值比率公式没有闭式解析表达式这一事实有关。同样需要提及的是，基于其特定模型，Lence (1995) 发现复杂而精密的估计方法的价值可以忽略不计。这些结果是否适用于基于均值扩展基尼系数以及基于半方差的套期保值比率，仍有待观察。

在本章中，我们还讨论了最优 MV 套期保值比率与套期保值期限之间的关系。我们认为这种关系尚未得到充分探讨，未来可以进一步发展。例如，我们想知道当套期保值期限变长时，最优套期保值比率是否会趋近于朴素套期保值比率。

我们从这次回顾中学到的主要内容是，如果期货价格遵循纯鞅过程，并且收益是联合正态分布的，那么所有不同的套期保值比率都与传统的 MV 套期保值比率相同，后者计算简单且易于理解。然而，如果这两个条件不成立，那么就存在许多最优套期保值比率（取决于试图优化哪个目标函数），并且没有单一的最优套期保值比率明显优于其他比率。因此，需要进一步研究来统一这些不同的套期保值比率方法。

对于那些对该领域研究感兴趣的人，我们最后想指出，需要对金融经济理论和计量经济学方法有很好的理解。此外，良好的数据分析和计算机编程背景也会有所帮助。

## 附录 21.1：理论模型

| 参考文献 | 收益定义与目标函数 | 摘要 |
| :--- | :--- | :--- |
| Johnson (1960) | Ret₁<br>O₁ | 本章推导了最小方差套期保值比率。套期保值有效性定义为 E₁，但未进行实证分析 |
| Hsin et al. (1994) | Ret₂<br>O₂ | 本章推导了基于效用函数的套期保值比率。提出了一种基于确定性等价的新套期保值有效性度量 E₂。新的套期保值有效性度量用于比较期货和期权作为套期保值工具的有效性 |
| Howard and D'Antonio (1984) | Ret₂<br>O₃ | 本章推导了基于最大化夏普比率的最优套期保值比率。提出的套期保值有效性 E₃ 基于夏普比率 |
| Cecchetti et al. (1988) | Ret₂<br>O₄ | 本章推导了最大化期望效用函数的最优套期保值比率：∫Rs ∫Rf log[1 + Rs(t) − h(t)Rf(t)]f(Rs, Rf)dRs dRf，其中假设密度函数为二元正态分布。使用三阶线性二元 ARCH 模型来获取条件方差和协方差矩阵。使用数值程序来最大化关于套期保值比率的目标函数。由于 ARCH 的存在，套期保值比率随时间变化。本章使用确定性等价（E₂）来衡量套期保值有效性 |
| Cheung et al. (1990) | Ret₂<br>O₅ | 本章使用均值-基尼（ν = 2，非均值扩展基尼系数）和均值-方差方法来分析期权和期货作为套期保值工具的有效性 |
| Kolb and Okunev (1992) | Ret₂<br>O₅ | 本章在推导最优套期保值比率时使用了均值扩展基尼系数。因此，它可以被视为 Cheung et al. (1990) 所用均值-基尼系数方法的推广 |
| Kolb and Okunev (1993) | Ret₂<br>O₆ | 本章将目标函数定义为 O₆，但以财富（W）表示 U(W) = E[W] − Γᵥ(W)，并与二次效用函数 U(W) = E[W] − mσ² 进行比较。本章在 W 和 Γᵥ(W) 空间中绘制了不同风险厌恶参数（ν）值下的 EMG 有效前沿 |
| Lien and Luo (1993b) | Ret₁<br>O₉ | 本章推导了多期套期保值比率，其中套期保值比率被允许在套期保值期间内变化。本章提出的方法仍属于最小方差套期保值比率范畴 |
| Lence (1995) | O₄ | 本章推导了期望效用最大化的套期保值比率，其中期末财富取决于由现货商品生产、无风险资产投资、风险资产投资以及借款组成的多元化投资组合的收益。它还纳入了交易成本 |
| De Jong et al. (1997) | Ret₂<br>O₇（也使用 O₁ 和 O₃） | 本章推导了最小化广义半方差（GSV）的最优套期保值比率。本章将 GSV 套期保值比率与最小方差（MV）套期保值比率以及夏普套期保值比率进行了比较。本章使用 E₁（用于 MV 套期保值比率）、E₃（用于夏普套期保值比率）和 E₄（用于 GSV 套期保值比率）作为套期保值有效性的度量 |
| Chen et al. (2001) | Ret₁<br>O₈ | 本章推导了最大化由 U(Rh) = E[Rh] − Vδ,z(Rh) 给出的风险-收益函数的最优套期保值比率。该方法可视为 De Jong et al. (1997) 所用 GSV 方法的扩展 |
| Hung et al. (2006) | Ret₂<br>O₁₀ | 本章推导了最小化给定期限 τ 的套期保值的风险价值的最优套期保值比率，该风险价值由 Zασh√τ − E[Rh]τ 给出 |

## A. 收益模型

| (Ret₁) | $\Delta V_H = C_s \Delta P_s + C_f \Delta P_f \quad \Rightarrow \quad \text{对冲比率} = H = \frac{C_f}{C_s}, \quad C_s = \text{现货商品数量} \quad C_f = \text{期货合约数量}$ |
| (Ret₂) | $R_h = R_s + hR_f, \quad R_s = \frac{S_t - S_{t-1}}{S_{t-1}}$ | (a) $R_f = \frac{F_t - F_{t-1}}{F_{t-1}} \Rightarrow \text{对冲比率} : h = \frac{C_f F_{t-1}}{C_s S_{t-1}}$ \n (b) $R_f = \frac{F_t - F_{t-1}}{S_{t-1}} \Rightarrow \text{对冲比率} : h = \frac{C_f}{C_s}$ |

## B. 目标函数：

| (O₁) | 最小化 | $Var(R_h) = C_s^2 \sigma_s^2 + C_f^2 \sigma_f^2 + 2C_s C_f \sigma_{sf}$ 或 $Var(R_h) = \sigma_s^2 + h^2 \sigma_f^2 + 2h \sigma_{sf}$ |
| (O₂) | 最大化 | $E(R_h) - \frac{\lambda}{2} Var(R_h)$ |
| (O₃) | 最大化 | $\frac{E(R_h) - R_F}{\sqrt{Var(R_h)}}$ (夏普比率), $R_F = \text{无风险利率}$ |
| (O₄) | 最大化 | $E[U(W)]$, $U(.) = \text{效用函数}$, $W = \text{终值财富}$ |
| (O₅) | 最小化 | $\Gamma_v(R_h)$, $\Gamma_v(R_h) = -vCov(R_h, (1 - F(R_h))^{v-1})$ |
| (O₆) | 最大化 | $E[R_h] - \Gamma_v(R_h)$ |
| (O₇) | 最小化 | $V_{\delta, \alpha}(R_h) = \int_{-\infty}^{\delta} (\delta - R_h)^\alpha dG(R_h)$, $\alpha > 0$ |
| (O₈) | 最大化 | $U(R_h) = E[R_h] - V_{\delta, \alpha}(R_h)$ |
| (O₉) | 最小化 | $Var(W_t) = Var(\sum_{t=1}^T C_{st} \Delta S_t + C_{ft} \Delta F_t)$ |
| (O₁₀) | 最小化 | $Z_s \sigma_h \sqrt{\tau} - E[R_h] \tau$ |

## C. 对冲有效性

| (E₁) | $e = \left(1 - \frac{Var(R_h)}{Var(R_s)}\right)$ |
| (E₂) | $e = R_h^{ce} - R_s^{ce}$, $R_h^{ce} (R_s^{ce}) = \text{对冲（未对冲）组合的确定性等价收益}$ |
| (E₃) | $e = \frac{\frac{(E[R_h] - R_F)}{Var(R_h)}}{\frac{(E[R_s] - R_F)}{Var(R_s)}}$ 或 $e = \frac{(E[R_h] - R_F)}{Var(R_h)} - \frac{(E[R_s] - R_F)}{Var(R_s)}$ |
| (E₄) | $e = 1 - \frac{V_{\delta, \alpha}(R_h)}{V_{\delta, \alpha}(R_s)}$ |

## 附录 21.2： 实证模型

| 参考文献 | 商品 | 摘要 |
|---|---|---|
| Ederington (1979) | GNMA 期货 (1/1976–12/1977)，小麦 (1/1976–12/1977)，玉米 (1/1976–12/17)，短期国库券期货 (3/1976–12/1977) [周数据] | 本章使用 Ret₁ 的收益定义，并估计了最小方差对冲比率 (Θ₁)。E₁ 被用作对冲有效性的衡量指标。本章使用临近合约（3-6个月、6-9个月和9-12个月）以及 2 周和 4 周的对冲期限。使用 OLS (M₁) 估计参数。发现部分对冲比率不显著区别于零，且对冲有效性随对冲期限延长而增加。对冲比率也随期限延长而增加（更接近于 1）。 |
| Grammatikos 和 Saunders (1983) | 瑞士法郎、加拿大元、英镑、德国马克、日元 (1/1974–6/1980) [周数据] | 本章对整个时期和滚动窗口（2年数据）估计对冲比率。发现对冲比率随时间变化。使用了不同子期间的虚拟变量，并发现了结构性变化。本章使用随机系数 (M₃) 模型估计对冲比率。发现瑞士法郎的对冲比率遵循随机系数模型。然而，通过修正随机性来计算对冲比率并未提高有效性。 |
| Junkus 和 Lee (1985) | 堪萨斯城期货交易所、纽约期货交易所和芝加哥商品交易所的三种股指期货 (5/82–3/83) [日数据] | 本章检验了四种期货对冲模型的适用性：Johnson (1960) 提出的方差最小化模型、传统的一对一对冲、Rutledge (1972) 发展的效用最大化模型，以及 Working (1953) 提出的基差套利模型。为每个模型估计了最优比率或决策规则，并设计了衡量每种对冲有效性的指标。每种对冲策略都依据其自身的标准表现最佳。Working 决策规则似乎易于使用，并且在大多数情况下令人满意。尽管所使用的期货合约到期日会影响最优对冲比率的大小，但到期日对绩效没有持续影响。使用特定比率取决于模型假设接近对冲者真实情况的程度。 |
| Lee 等人 (1987) | S&P 500、NYSE、价值线指数 (1983) [日数据] | 本章检验了最小方差对冲比率的时间稳定性。发现随着期货合约到期日临近，对冲比率增加。本章还进行了函数形式检验，发现支持对离散和连续价格变化率进行回归。 |
| Cecchetti 等人 (1988) | 国债、国债期货 (1/1978–5/1986) [月数据] | 本章通过最大化期望效用来推导对冲比率。使用三阶线性双变量 ARCH 模型来获得条件方差和协方差矩阵。使用数值程序最大化相对于对冲比率的目标函数。由于 ARCH 效应，对冲比率随时间变化。发现对冲比率随时间变化，并且显著低于（续） |
| Cheung 等人 (1990) | 瑞士法郎、加拿大元、英镑、德国马克、日元 (9/1983–12/1984) [日数据] | 本章使用均值-基尼系数 (ν = 2) 和均值-方差方法分析期权和期货作为对冲工具的有效性。它同时考虑了均值-方差和期望收益均值-基尼系数前沿。它还考虑了最小方差 (MV) 和最小均值-基尼系数对冲比率。MV 和最小均值-基尼方法表明期货是更好的对冲工具。然而，均值-方差前沿表明期货是更好的对冲工具，而均值-基尼前沿则表明期权是更好的对冲工具。 |
| Baillie 和 Myers (1991) | 牛肉、咖啡、玉米、棉花、黄金、大豆（1982 年和 1986 年到期合约）[日数据] | 本章使用双变量 GARCH 模型 (M2) 估计最小方差 (MV) 对冲比率。由于使用的是条件模型，因此估计了对冲比率的时间序列。发现 MV 对冲比率遵循单位根过程。牛肉的对冲比率围绕零波动。E₁ 被用作对冲有效性的衡量指标。将基于 GARCH 的对冲比率的样本内和样本外有效性与恒定对冲比率进行比较。发现基于 GARCH 的对冲比率显著优于恒定对冲比率。 |
| Malliaris 和 Urrutia (1991) | 英镑、德国马克、日元、瑞士法郎、加拿大元 (3/1980–12/1988) [周数据] | 本章使用回归自相关误差模型估计这五种货币的最小方差 (MV) 对冲比率。使用重叠移动窗口，估计了 MV 对冲比率和对冲有效性的事后（样本内）和事前（样本外）时间序列。对于事后情况，使用 E₁ 来衡量对冲有效性；而对于事前情况，则使用平均收益来衡量。具体而言，接近零的平均收益被用来表示表现更好的对冲策略。在事后情况下，四周的对冲期限比一周的对冲期限更有效。然而，在事前情况下，情况则相反。 |
| Benet (1992) | 澳大利亚元、巴西克鲁赛罗、墨西哥比索、南非兰特、人民币、芬兰马克、爱尔兰镑、日元 (8/1973–12/1985) [周数据] | 本章考虑使用多个期货合约进行直接对冲和交叉对冲。对于小币种，交叉对冲的表现从事后到事前显著下降。发现最小方差对冲比率在不同期间会发生变化，日元的直接对冲除外。对于事前情况，对冲有效性似乎与估计期长度无关。然而，有效性随对冲期限延长而降低。 |

| 参考文献 | 商品 | 摘要 |
| --- | --- | --- |
| Kolb and Okunev (1992) | 玉米、铜、黄金、德国马克、标普500指数（1989年）[日数据] | 本章估计了风险参数ν在2到200之间时的平均扩展基尼（MEG）对冲比率（M9）。研究发现，当风险参数ν较低（从2到5）时，MEG对冲比率接近最小方差对冲比率。对于较高的ν值，两种对冲比率差异显著。标普500、玉米和黄金的对冲比率随风险厌恶参数增加而上升，但铜和德国马克的对冲比率则随风险厌恶参数增加而下降。对冲比率在风险水平较高时倾向于更加稳定。 |
| Kolb and Okunev (1993) | 可可（四个可可生产国：加纳、尼日利亚、科特迪瓦和巴西，1952年3月至1976年）[三月与九月数据] | 本章估计了平均MEG（M-MEG）对冲比率（M12），并在不同风险厌恶参数值下比较了M-MEG对冲比率、最小方差对冲比率和最优均值-方差对冲比率。研究发现，当ν小于1.24（加纳案例）时，M-MEG对冲比率会导致反向套期保值（买入期货而非卖出）。在高风险厌恶参数值（高ν）下，所有对冲比率趋于收敛至相同值。 |
| Lien and Luo (1993a) | 标普500指数（1984年1月至1988年12月）[周数据] | 本章指出，平均扩展基尼（MEG）对冲比率可通过数值优化MEG系数或数值求解一阶条件来计算。当ν=9时，对冲比率-0.8182接近最小方差（MV）对冲比率-0.8171。通过一阶条件分析表明，当ν很大时，MEG对冲比率趋近于常数。实证结果显示对冲比率随风险厌恶参数ν增大而下降。研究发现，MV和低ν值下的MEG对冲比率（通过移动窗口计算）比高ν值下的MEG对冲比率更稳定。本章还使用非参数核估计法估计累积密度函数，但核估计法并未显著改变结果。 |
| Lien and Luo (1993b) | 英镑、加拿大元、德国马克、日元、瑞士法郎（1980年3月至1988年12月），MMI、NYSE、标普指数（1984年1月至1988年12月）[周数据] | 本章提出一个多期模型来估计最优对冲比率，并使用误差修正模型进行估计。研究发现现货与期货价格存在协整关系，最优多期对冲比率呈现周期性模式且振幅趋于减小。最后分析了不同市场合约间套利的可能性，表明单一市场对冲的效果可能远低于最优跨市场策略。 |
| Ghosh (1993) | 标普期货、标普指数、道琼斯工业平均指数、纽约证交所综合指数（1990年1月至1991年12月）[日数据] | 所有变量均存在单位根。三个指数均使用相同的标普500期货合约（交叉套期）。通过Engle-Granger两步检验发现，标普500期货价格分别与三种现货价格（标普500、道琼斯工业平均指数、纽约证交所综合指数）存在协整关系。使用误差修正模型（ECM）（M4）估计对冲比率，其样本外表现优于Ederington模型的对冲比率。 |
| Sephton (1993a) | 饲料小麦、油菜籽期货（1981-82作物年度）[日数据] | 本章发现现金与期货（对数）价格均存在单位根，但期货与现货（对数）价格之间不存在协整关系。使用四变量GARCH(1,1)模型计算对冲比率，其时间序列平稳。以投资组合方差缩减作为套期保值有效性的度量指标，发现基于GARCH的对冲比率表现优于传统最小方差对冲比率。 |
| Sephton (1993b) | 饲料小麦、饲料大麦、油菜籽期货（1988/89年度）[日数据] | 本章发现现金与期货（对数）价格均存在单位根，但期货与现货（对数）价格之间不存在协整关系。单变量GARCH模型显示期货平均收益率与零无显著差异，但双变量GARCH模型显示油菜籽具有显著的平均收益率。对油菜籽采用均值方差效用函数计算不同风险厌恶参数下的最优对冲比率，基于双变量GARCH模型的对冲比率时间序列平稳。使用多元GARCH模型带来的效用收益随风险厌恶程度增加而降低。 |
| Kroner and Sultan (1993) | 英镑、加拿大元、德国马克、日元、瑞士法郎（1985年2月至1990年2月）[周数据] | 本章使用带GARCH误差的误差修正模型（M5）估计五种货币的最小方差（MV）对冲比率。得益于条件模型的运用，成功估计了MV对冲比率的时间序列。样本内与样本外证据均表明，本章提出的套期保值策略可能优于传统策略。 |
| Hsin et al. (1994) | 英镑、德国马克、日元、瑞士法郎（1986年1月至1989年12月）[日数据] | 本章通过最大化目标函数O2推导最优均值-方差对冲比率，考虑14、30、60、90和120个日历日的套期保值期限，比较期权与期货合约的套期保值效果。研究发现期货合约的表现优于期权合约。 |
| Shalit (1995) | 黄金、白银、铜、铝（1977年1月至1990年12月）[日数据] | 本章证明当价格服从联合正态分布时，平均扩展基尼（MEG）对冲比率与最小方差（MV）对冲比率相等。使用工具变量法估计MEG对冲比率，并进行正态性检验及MEG与MV对冲比率差异检验。研究发现多数期货合约价格不满足正态分布，且MEG对冲比率与MV对冲比率存在差异。 |
| Geppert (1995) | 德国马克、瑞士法郎、日元、标普500、市政债券指数（1990年1月至1993年1月）[周数据] | 本章使用OLS和协整方法估计不同套期保值期限下的最小方差对冲比率。样本内结果表明两种方法的套期保值有效性均随期限延长而提高。样本外结果（基于Malliaris and Urrutia (1991)提出的方法）显示有效性总体随期限缩短而下降，该结论对回归方法和本章提出的分解方法均成立。但分解方法在均值和方差方面表现均优于回归方法。 |
| De Jong et al. (1997) | 英镑（1976年12月至1993年10月）、德国马克（1976年12月至1993年10月）、日元（1977年4月至1993年10月）[日数据] | 本章比较三种货币的最小方差、广义半方差和夏普对冲比率。采用非重叠90日周期计算样本外套期保值有效性（前60日估计对冲比率，后30日计算有效性）。研究发现朴素套期保值比率的表现优于基于模型的对冲比率。 |
| Lien and Tse (1998) | 日经股票平均指数（1989年1月至1996年8月）[日数据] | 本章证明当现货与期货价格变化率服从二元正态分布且期货价格遵循鞅过程时，广义半方差（GSV，亦称低阶矩）对冲比率与最小方差（MV）对冲比率相等。采用二元非对称幂ARCH模型的变体估计条件联合分布，进而估计时变GSV对冲比率。研究发现GSV对冲比率随时间显著变化，且与MV对冲比率存在差异。 |
| Lien and Shaffer (1999) | 日经（1986年9月–1989年9月）、标普（1982年4月–1985年4月）、TOPIX（1990年4月–1993年12月）、KOSPI（1996年5月–1996年12月）、恒生指数（1987年1月–1989年12月）、IBEX（1993年4月–1995年3月）[日数据] | 本章实证检验了Shalit (1995)使用的排序假设。该假设认为期货价格排序与财富排序一致。基于Shalit (1995)使用的工具变量（IV）方法估计平均扩展基尼（MEG）对冲比率，并通过核方法估计累积概率分布计算真实MEG对冲比率。研究发现IV方法得到的MEG对冲比率与真实值存在差异，且真实MEG对冲比率产生的MEG系数显著小于IV方法的估计值。 |
| Lien and Tse (2000) | 日经股票平均指数（1988年1月至1996年8月）[日数据] | 本章使用非参数核估计方法估计不同参数值下的广义半方差（GSV）对冲比率，并与经验分布法进行比较。研究发现两种方法得到的对冲比率无显著差异。Jarque-Bera (1987) 检验表明现货与期货价格变化不服从正态分布。 |
| Chen et al. (2001) | 标普500指数（1982年4月至1991年12月）[周数据] | 本章提出使用M-GSV对冲比率，并估计了最小方差（MV）、最优均值-方差、夏普、平均扩展基尼（MEG）、广义半方差（GSV）、平均MEG（M-MEG）和平均GSV（M-GSV）对冲比率。Jarque-Bera (1987) 检验和D'Agostino (1971) D统计量表明价格变化不服从正态分布。此外，期货价格的期望值 |## A. 最小方差套期保值比率

| 参考文献 | 商品 | 摘要 |
| --- | --- | --- |
| Hung 等人 (2006) | 标普500指数 (1997年1月–1999年12月) [日度数据] | 发现其变化显著不等于零。同时还发现，对于高水平的风险厌恶，M-MEG套期保值比率收敛于MV套期保值比率，而M-GSV套期保值比率则收敛于一个较低的值。本章提出通过最小化风险价值来推导最优套期保值比率。本章发现现货与期货收益率之间存在协整关系，并使用带有误差修正项的双变量常相关GARCH(1, 1)模型。本章将所提出的套期保值比率与MV套期保值比率以及Hsin等人 (1994) 提出的套期保值比率（HKL套期保值比率）进行了比较。本章发现所提出套期保值比率的表现与HKL套期保值比率相似。最后，所提出的套期保值比率在高风险厌恶水平下收敛于MV套期保值比率 |
| Lee 和 Yoder (2007) | 日经225指数和恒生指数期货 (1989年1月–2003年12月) [周度数据] | 本章提出了一个区制转换时变相关GARCH模型，并将由此产生的套期保值比率与常相关GARCH和时变相关GARCH进行了比较。研究发现，所提出的模型在样本内和样本外对于两种合约的表现均优于另外两种套期保值比率 |
| Lien 和 Shrestha (2007) | 23种不同的期货合约 (样本期取决于合约) [日度数据] | 本章提出了基于小波的套期保值比率，用于计算不同套期保值期限（1天、2天、4天、8天、16天、32天、64天、128天；以及256天及更长）的套期保值比率。研究发现，基于小波的套期保值比率和基于误差修正的套期保值比率均大于MV套期保值比率。基于小波的套期保值比率的表现随套期保值期限的延长而改善 |
| Lien 和 Shrestha (2010) | 22种不同的期货合约 (样本期取决于合约) [日度数据] | 本章提出了基于偏正态分布的套期保值比率（SKN套期保值比率）。本章还估计了半方差（下偏矩 (LPM)）套期保值比率和MV套期保值比率等其他套期保值比率。研究发现，SKN套期保值比率与基于正态分布的MV套期保值比率不同。对于多头套期保值者，SKN套期保值比率的表现优于LPM套期保值比率，尤其是在样本外情况下 |

### A.1. 普通最小二乘法

| | 公式 | 套期保值比率 |
| --- | --- | --- |
| (M1): | $\Delta S_t = a_0 + a_1\Delta F_t + e_t$; | $a_1$ |
| | $R_s = a_0 + a_1R_f + e_t$; | $a_1$ |

### A.2. 多元偏正态分布

**(M2):** 假设收益率向量 $Y = \begin{bmatrix} R_s \\ R_f \end{bmatrix}$ 服从协方差矩阵为V的偏正态分布：套期保值比率 $= H_{skn} = \frac{V(1,2)}{V(2,2)}$

### A.3. ARCH/GARCH

**(M3):** $\begin{bmatrix} \Delta S_t \\ \Delta F_t \end{bmatrix} = \begin{bmatrix} \mu_1 \\ \mu_2 \end{bmatrix} + \begin{bmatrix} e_{1t} \\ e_{2t} \end{bmatrix}$, $e_t | \Omega_{t-1} \sim N(0, H_t)$, $H_t = \begin{bmatrix} H_{11,t} & H_{12,t} \\ H_{12,t} & H_{22,t} \end{bmatrix}$, 套期保值比率 $= H_{12,t}/H_{22,t}$

### A.4. 区制转换GARCH

**(M4):** 转移概率由下式给出：$Pr(s_t = 1 | s_{t-1} = 1) = \frac{e^{\phi_0}}{1+e^{\phi_0}}$ & $Pr(s_t = 2 | s_{t-1} = 2) = \frac{e^{\phi_0}}{1+e^{\phi_0}}$

GARCH模型：双序列GARCH模型，第一序列为期货收益率。
$H_{t,s_t} = \begin{bmatrix} h_{1,t,s_t} & 0 \\ 0 & h_{2,t,s_t} \end{bmatrix} \begin{bmatrix} 1 & \rho_{t,s_t} \\ \rho_{t,s_t} & 1 \end{bmatrix} \begin{bmatrix} h_{1,t,s_t} & 0 \\ 0 & h_{2,t,s_t} \end{bmatrix}$

$h_{1,t,s_t}^2 = \gamma_{1,s_t} + \alpha_{1,s_t} e_{1,t-1}^2 + \beta_{1,s_t} h_{1,t-1}^2$, $h_{2,t,s_t}^2 = \gamma_{2,s_t} + \alpha_{2,s_t} e_{2,t-1}^2 + \beta_{2,s_t} h_{2,t-1}^2$

$\rho_{t,s_t} = (1 - \theta_{1,s_t} - \theta_{2,s_t}) \rho + \theta_{1,s_t} \rho_{t-1} + \theta_{2,s_t} \phi_{t-1}$

$\phi_{t-1} = \frac{\sum_{j=1}^2 e_{1,t-j} e_{2,t-j}}{\sqrt{(\sum_{j=1}^2 e_{1,t-j}^2) (\sum_{j=1}^2 e_{2,t-j}^2)}}$, $e_{i,t} = \frac{e_{i,t}}{h_{i,t}}$, $\theta_1, \theta_2 \ge 0$ & $\theta_1 + \theta_2 \le 1$, 套期保值比率 $= \frac{H_{t,s_t}(1,2)}{H_{t,s_t}(2,2)}$

### A.5. 随机系数

**(M5):** $\Delta S_t = \beta_0 + \beta_t \Delta F_t + e_t$ $\beta_t = \bar{\beta} + v_t$, 套期保值比率 $= \bar{\beta}$

### A.6. 协整与误差修正

**(M6):** $S_t = a + b F_t + u_t$ $\Delta S_t = \rho u_{t-1} + \beta \Delta F_t + \sum_{i=1}^m \delta_i \Delta F_{t-i} + \sum_{j=1}^n \theta_j \Delta S_{t-j} + e_t$, EC套期保值比率 $= \beta$

### A.7. 带GARCH的误差修正

**(M7):** $\begin{bmatrix} \Delta \log_e(S_t) \\ \Delta \log_e(F_t) \end{bmatrix} = \begin{bmatrix} \mu_1 \\ \mu_2 \end{bmatrix} + \begin{bmatrix} \alpha_s (\log_e(S_{t-1}) - \log_e(F_{t-1})) \\ \alpha_f (\log_e(S_{t-1}) - \log_e(F_{t-1})) \end{bmatrix} + \begin{bmatrix} e_{1t} \\ e_{2t} \end{bmatrix}$, $e_t | \Omega_{t-1} \sim N(0, H_t)$, $H_t = \begin{bmatrix} H_{11,t} & H_{12,t} \\ H_{12,t} & H_{22,t} \end{bmatrix}$ 套期保值比率 $= h_{t-1} = H_{12,t}/H_{22,t}$

### A.8. 共同随机趋势

**(M8):**

$$
\begin{aligned}
S_t &= A_1P_t + A_2\tau_t, \quad F_t = B_1P_t + B_2\tau_t, \quad P_t = P_{t-1} + w_t, \quad \tau_t = \alpha_1\tau_{t-1} + v_t, \quad 0 \leq |\alpha_1| < 1, \\
\text{对于 } k \text{ 期投资期限的套期保值比率} &= H_j = \frac{A_1B_1k\sigma_w^2 + 2A_2B_2\left( \frac{1-\alpha_1^k}{1-\alpha_1} \right)\sigma_v^2}{B_1^2k\sigma_w^2 + 2B_2^2\left( \frac{1-\alpha_1^k}{1-\alpha_1} \right)\sigma_v^2}.
\end{aligned}
$$

## B. 最优均值-方差套期保值比率

**(M9):**

$$
\text{套期保值比率} = h_2 = -\frac{C_i'F}{C_i'S} = -\left[ \frac{E(R_i)}{A\sigma_j^2} - \rho \frac{\sigma_i}{\sigma_j} \right]
$$

其中矩 $E[R_f]$、$\sigma_i$ 和 $\sigma_j$ 通过样本矩进行估计。

## C. 夏普套期保值比率

**(M10):**

$$
\text{套期保值比率} = h_3 = -\frac{\left( \frac{\sigma_i}{\sigma_j} \right)\left[ \frac{E(e_j)}{E(R_j)-1} \right] - \rho}{\left[ 1 - \frac{\sigma_i}{\sigma_j}\left( \frac{E(R_i)}{E(R_j)-1} \right) \right]}
$$

其中矩和相关系数通过其样本对应值进行估计。

## D. 基于均值-基尼系数的套期保值比率

**(M11):** 通过数值最小化以下均值扩展基尼系数来估计套期保值比率，其中累积概率分布函数使用秩函数进行估计：
$$
\Gamma_v(R_h) = -\frac{v}{N}\sum_{i=1}^{N}\left(R_{h,i} - \bar{R}_h\right)\left((1-G(R_{h,i}))^{v-1}-\Theta\right)
$$

**(M12):** 通过数值求解一阶条件来估计套期保值比率，其中累积概率分布函数使用秩函数进行估计。

**(M13):** 通过数值求解一阶条件来估计套期保值比率，其中累积概率分布函数使用基于核的估计进行估计。

**(M14):** 通过数值最大化以下函数来估计套期保值比率：
$$
U(R_h) = E(R_h) - \Gamma_v(R_h)
$$

其中期望值和均值扩展基尼系数被其样本对应值替代，累积概率分布函数使用秩函数进行估计。

## E. 基于广义半方差的套期保值比率

**(M15):** 通过数值最小化以下样本广义套期保值比率来估计套期保值比率：
$$
V_{\delta,\alpha}^{sample}(R_h) = \frac{1}{N}\sum_{i=1}^{N}\left(\delta - R_{h,i}\right)^2 U(\delta - R_{h,i})
$$

其中 $U(\delta - R_{h,i}) = \begin{cases} 1 & \text{当 } \delta \geq R_{h,i} \\ 0 & \text{当 } \delta < R_{h,i} \end{cases}$

**(M16):** 通过数值最大化以下函数来估计套期保值比率：
$$
U(R_h) = R_h - V_{\delta,\alpha}^{sample}(R_h)
$$

## F. 最小风险价值套期保值比率

**(M17):** 通过最小化以下风险价值来估计套期保值比率：
$$
VaR(R_h) = Z_{\alpha}\sigma_h\sqrt{\tau} - E[R_h]\tau
$$

由此得到的套期保值比率为
$$
h^{VaR} = \rho\frac{\sigma_h}{\sigma_f} - E[R_f]\frac{\sigma_h}{\sigma_f}\sqrt{\frac{1-\rho^2}{Z_{\alpha}^2\sigma_f^2 - E[R_f]^2}}
$$

## 附录21.3：标普500指数及其期货月度数据（2005年1月–2020年8月）

| 日期 | 现货 | 期货 | 现货变化 | 期货变化 |
|---|---|---|---|---|
| 2005年1月31日 | 1181.27 | 1181.7 | -30.65 | -32 |
| 2005年2月28日 | 1203.6 | 1204.1 | 22.33 | 22.4 |
| 2005年3月31日 | 1180.59 | 1183.9 | -23.01 | -20.2 |
| 2005年4月29日 | 1156.85 | 1158.5 | -23.74 | -25.4 |
| 2005年5月31日 | 1191.5 | 1192.3 | 34.65 | 33.8 |
| 2005年6月30日 | 1191.33 | 1195.5 | -0.17 | 3.2 |
| 2005年7月29日 | 1234.18 | 1236.8 | 42.85 | 41.3 |
| 2005年8月31日 | 1220.33 | 1221.4 | -13.85 | -15.4 |
| 2005年9月30日 | 1228.81 | 1234.3 | 8.48 | 12.9 |
| 2005年10月31日 | 1207.01 | 1209.8 | -21.8 | -24.5 |
| 2005年11月30日 | 1249.48 | 1251.1 | 42.47 | 41.3 |
| 2005年12月30日 | 1248.29 | 1254.8 | -1.19 | 3.7 |
| 2006年1月31日 | 1280.08 | 1283.6 | 31.79 | 28.8 |
| 2006年2月28日 | 1280.66 | 1282.4 | 0.58 | -1.2 |
| 2006年3月31日 | 1294.83 | 1303.3 | 14.17 | 20.9 |
| 2006年4月28日 | 1310.61 | 1315.9 | 15.78 | 12.6 |
| 2006年5月31日 | 1270.09 | 1272.1 | -40.52 | -43.8 |
| 2006年6月30日 | 1270.2 | 1279.4 | 0.11 | 7.3 |
| 2006年7月31日 | 1276.66 | 1281.8 | 6.46 | 2.4 |
| 2006年8月31日 | 1303.82 | 1305.6 | 27.16 | 23.8 |
| 2006年9月29日 | 1335.85 | 1345.4 | 32.03 | 39.8 |
| 2006年10月31日 | 1377.94 | 1383.2 | 42.09 | 37.8 |
| 2006年11月30日 | 1400.63 | 1402.9 | 22.69 | 19.7 |
| 2006年12月29日 | 1418.3 | 1428.4 | 17.67 | 25.5 |
| 2007年1月31日 | 1438.24 | 1443 | 19.94 | 14.6 |
| 2007年2月28日 | 1406.82 | 1408.9 | -31.42 | -34.1 |
| 2007年3月30日 | 1420.86 | 1431.2 | 14.04 | 22.3 |
| 2007年4月30日 | 1482.37 | 1488.4 | 61.51 | 57.2 |
| 2007年5月31日 | 1530.62 | 1532.9 | 48.25 | 44.5 |
| 2007年6月29日 | 1503.35 | 1515.4 | -27.27 | -17.5 |
| 2007年7月31日 | 1455.27 | 1461.9 | -48.08 | -53.5 |
| 2007年8月31日 | 1473.99 | 1476.7 | 18.72 | 14.8 |
| 2007年9月28日 | 1526.75 | 1538.1 | 52.76 | 61.4 |
| 2007年10月31日 | 1549.38 | 1554.9 | 22.63 | 16.8 |
| 2007年11月30日 | 1481.14 | 1483.7 | -68.24 | -71.2 |
| 2007年12月31日 | 1468.35 | 1477.2 | -12.79 | -6.5 |
| 2008年1月31日 | 1378.55 | 1379.6 | -89.8 | -97.6 |
| 2008年2月29日 | 1330.63 | 1331.3 | -47.92 | -48.3 |
| 2008年3月31日 | 1322.7 | 1324 | -7.93 | -7.3 |
| 2008年4月30日 | 1385.59 | 1386 | 62.89 | 62 |
| 2008年5月30日 | 1400.38 | 1400.6 | 14.79 | 14.6 |
| 2008年6月30日 | 1280 | 1281.1 | -120.38 | -119.5 |
| 2008年7月31日 | 1267.38 | 1267.1 | -12.62 | -14 |
| 2008年8月29日 | 1282.83 | 1282.6 | 15.45 | 15.5 |
| 2008年9月30日 | 1166.36 | 1169 | -116.47 | -113.6 |
| 2008年10月31日 | 968.75 | 967.3 | -197.61 | -201.7 |
| 2008年11月28日 | 896.24 | 895.3 | -72.51 | -72 |
| 2008年12月31日 | 903.25 | 900.1 | 7.01 | 4.8 |
| 2009年1月30日 | 825.88 | 822.5 | -77.37 | -77.6 |
| 2009年2月27日 | 735.09 | 734.2 | -90.79 | -88.3 |
| 2009年3月31日 | 797.87 | 794.8 | 62.78 | 60.6 |
| 2009年4月30日 | 872.81 | 870 | 74.94 | 75.2 |
| 2009年5月29日 | 919.14 | 918.1 | 46.33 | 48.1 |
| 2009年6月30日 | 919.32 | 915.5 | 0.18 | -2.6 |
| 2009年7月31日 | 987.48 | 984.4 | 68.16 | 68.9 |
| 2009年8月31日 | 1020.62 | 1019.7 | 33.14 | 35.3 |
| 2009年9月30日 | 1057.08 | 1052.9 | 36.46 | 33.2 |
| 2009年10月30日 | 1036.19 | 1033 | -20.89 | -19.9 |
| 2009年11月30日 | 1095.63 | 1094.8 | 59.44 | 61.8 |
| 2009年12月31日 | 1115.1 | 1110.7 | 19.47 | 15.9 |
| 2010年1月29日 | 1073.87 | 1070.4 | -41.23 | -40.3 |
| 2010年2月26日 | 1104.49 | 1103.4 | 30.62 | 33 |
| 2010年3月31日 | 1169.43 | 1165.2 | 64.94 | 61.8 |
| 2010年4月30日 | 1186.69 | 1183.4 | 17.26 | 18.2 |
| 2010年5月31日 | 1089.41 | 1088.5 | -97.28 | -94.9 |
| 2010年6月30日 | 1030.71 | 1026.6 | -58.7 | -61.9 |
| 2010年7月30日 | 1101.6 | 1098.3 | 70.89 | 71.7 |
| 2010年8月31日 | 1049.33 | 1048.3 | -52.27 | -50 |
| 2010年9月30日 | 1141.2 | 1136.7 | 91.87 | 88.4 |
| 2010年10月29日 | 1183.26 | 1179.7 | 42.06 | 43 |
| 2010年11月30日 | 1180.55 | 1179.6 | -2.71 | -0.1 |
| 2010年12月31日 | 1257.64 | 1253 | 77.09 | 73.4 |
| 2011年1月31日 | 1286.12 | 1282.4 | 28.48 | 29.4 |
| 2011年2月28日 | 1327.22 | 1326.1 | 41.1 | 43.7 |
| 2011年3月31日 | 1325.83 | 1321 | -1.39 | -5.1 |
| 2011年4月29日 | 1363.61 | 1359.7 | 37.78 | 38.7 |
| 2011年5月31日 | 1345.2 | 1343.9 | -18.41 | -15.8 |
| 2011年6月30日 | 1320.64 | 1315.5 | -24.56 | -28.4 |
| 2011年7月29日 | 1292.28 | 1288.4 | -28.36 | -27.1 |
| 2011年8月31日 | 1218.89 | 1217.7 | -73.39 | -70.7 |
| 2011年9月30日 | 1131.42 | 1126 | -87.47 | -91.7 |
| 2011年10月31日 | 1253.3 | 1249.3 | 121.88 | 123.3 |
| 2011年11月30日 | 1246.96 | 1246 | -6.34 | -3.3 |
| 2011年12月30日 | 1257.6 | 1252.6 | 10.64 | 6.6 |
| 2012年1月31日 | 1312.41 | 1308.2 | 54.81 | 55.6 |
| 2012年2月29日 | 1365.68 | 1364.4 | 53.27 | 56.2 |
| 2012年3月30日 | 1408.47 | 1403.2 | 42.79 | 38.8 |
| 2012年4月30日 | 1397.91 | 1393.6 | -10.56 | -9.6 |
| 2012年5月31日 | 1310.33 | 1309.2 | -87.58 | -84.4 |
| 2012年6月29日 | 1362.16 | 1356.4 | 51.83 | 47.2 |
| 2012年7月31日 | 1379.32 | 1374.6 | 17.16 | 18.2 |
| 2012年8月31日 | 1406.58 | 1405.1 | 27.26 | 30.5 |
| 2012年9月28日 | 1440.67 | 1434.2 | 34.09 | 29.1 |
| 2012年10月31日 | 1412.16 | 1406.8 | -28.51 | -27.4 |
| 2012年11月30日 | 1416.18 | 1414.4 | 4.02 | 7.6 |
| 2012年12月31日 | 1426.19 | 1420.1 | 10.01 | 5.7 |
| 2013年1月31日 | 1498.11 | 1493.3 | 71.92 | 73.2 |
| 2013年2月28日 | 1514.68 | 1513.3 | 16.57 | 20 |
| 2013年3月29日 | 1569.19 | 1562.7 | 54.51 | 49.4 |
| 2013年4月30日 | 1597.57 | 1592.2 | 28.38 | 29.5 |
| 2013年5月31日 | 1630.74 | 1629 | 33.17 | 36.8 |
| 2013年6月28日 | 1606.28 | 1599.3 | -24.46 | -29.7 |
| 2013年7月31日 | 1685.73 | 1680.5 | 79.45 | 81.2 |
| 2013年8月30日 | 1632.97 | 1631.3 | -52.76 | -49.2 |
| 2013年9月30日 | 1681.55 | 1674.3 | 48.58 | 43 |
| 2013年10月31日 | 1756.54 | 1751 | 74.99 | 76.7 |
| 2013年11月29日 | 1805.81 | 1804.1 | 49.27 | 53.1 |
| 2013年12月31日 | 1848.36 | 1841.1 | 42.55 | 37 |
| 2014年1月31日 | 1782.59 | 1776.6 | -65.77 | -64.5 |
| 2014年2月28日 | 1859.45 | 1857.6 | 76.86 | 81 |
| 2014年3月31日 | 1872.34 | 1864.6 | 12.89 | 7 |
| 2014年4月30日 | 1883.95 | 1877.9 | 11.61 | 13.3 |
| 2014年5月30日 | 1923.57 | 1921.5 | 39.62 | 43.6 |
| 2014年6月30日 | 1960.23 | 1952.4 | 36.66 | 30.9 |
| 2014年7月31日 | 1930.67 | 1924.8 | -29.56 | -27.6 |
| 2014年8月29日 | 2003.37 | 2001.4 | 72.7 | 76.6 |
| 2014年9月30日 | 1972.29 | 1965.5 | -31.08 | -35.9 |
| 2014年10月31日 | 2018.05 | 2011.4 | 45.76 | 45.9 |
| 2014年11月28日 | 2067.56 | 2066.3 | 49.51 | 54.9 |
| 2014年12月31日 | 2058.9 | 2052.4 | -8.66 | -13.9 |
| 2015年1月30日 | 1994.99 | 1988.4 | -63.91 | -64 |
| 2015年2月27日 | 2104.5 | 2102.8 | 109.51 | 114.4 |
| 2015年3月31日 | 2067.89 | 2060.8 | -36.61 | -42 |
| 2015年4月30日 | 2085.51 | 2078.9 | 17.62 | 18.1 |
| 2015年5月29日 | 2107.39 | 2106 | 21.88 | 27.1 |
| 2015年6月30日 | 2063.11 | 2054.4 | -44.28 | -51.6 |
| 2015年7月31日 | 2103.84 | 2098.4 | 40.73 | 44 |
| 2015年8月31日 | 1972.18 | 1969.2 | -131.66 | -129.2 |
| 2015年9月30日 | 1920.03 | 1908.7 | -52.15 | -60.5 |
| 2015年10月30日 | 2079.36 | 2073.7 | 159.33 | 165 |
| 2015年11月30日 | 2080.41 | 2079.8 | 1.05 | 6.1 |
| 2015年12月31日 | 2043.94 | 2035.4 | -36.47 | -44.4 |
| 2016年1月29日 | 1940.24 | 1930.1 | -103.7 | -105.3 |
| 2016年2月29日 | 1932.23 | 1929.5 | -8.01 | -0.6 |
| 2016年3月31日 | 2059.74 | 2051.5 | 127.51 | 122 |
| 2016年4月29日 | 2065.3 | 2059.1 | 5.56 | 7.6 |
| 2016年5月31日 | 2096.96 | 2094.9 | 31.66 | 35.8 |
| 2016年6月30日 | 2098.86 | 2090.2 | 1.9 | -4.7 |
| 2016年7月29日 | 2173.6 | 2168.2 | 74.74 | 78 |
| 2016年8月31日 | 2170.95 | 2169.5 | -2.65 | 1.3 |
| 2016年9月30日 | 2168.27 | 2160.4 | -2.68 | -9.1 |
| 2016年10月31日 | 2126.15 | 2120.1 | -42.12 | -40.3 |
| 2016年11月30日 | 2198.81 | 2198.8 | 72.66 | 78.7 |
| 2016年12月30日 | 2238.83 | 2236.2 | 40.02 | 37.4 |
| 2017年1月31日 | 2278.87 | 2274.5 | 40.04 | 38.3 |
| 2017年2月28日 | 2363.64 | 2362.8 | 84.77 | 88.3 |
| 2017年3月31日 | 2362.72 | 2359.2 | -0.92 | -3.6 |
| 2017年4月28日 | 2384.2 | 2380.5 | 21.48 | 21.3 |
| 2017年5月31日 | 2411.8 | 2411.1 | 27.6 | 30.6 |
| 2017年6月30日 | 2423.41 | 2420.9 | 11.61 | 9.8 |
| 2017年7月31日 | 2470.3 | 2468 | 46.89 | 47.1 |
| 2017年8月31日 | 2471.65 | 2470.1 | 1.35 | 2.1 |
| 2017年9月29日 | 2519.36 | 2516.1 | 47.71 | 46 |
| 2017年10月31日 | 2575.26 | 2572.7 | 55.9 | 56.6 |
| 2017年11月30日 | 2647.58 | 2647.9 | 72.32 | 75.2 |
| 2017年12月29日 | 2673.61 | 2676 | 26.03 | 28.1 |
| 2018年1月31日 | 2823.81 | 2825.8 | 150.2 | 149.8 |
| 2018年2月28日 | 2713.83 | 2714.4 | -109.98 | -111.4 |
| 2018年3月30日 | 2640.87 | 2643 | -72.96 | -71.4 |
| 2018年4月30日 | 2648.05 | 2647 | 7.18 | 4 |
| 2018年5月31日 | 2705.27 | 2705.5 | 57.22 | 58.5 |
| 2018年6月29日 | 2718.37 | 2721.6 | 13.1 | 16.1 |
| 2018年7月31日 | 2816.29 | 2817.1 | 97.92 | 95.5 |
| 2018年8月31日 | 2901.52 | 2902.1 | 85.23 | 85 |
| 2018年9月28日 | 2913.98 | 2919 | 12.46 | 16.9 |
| 2018年10月31日 | 2711.74 | 2711.1 | -202.24 | -207.9 |
| 2018年11月30日 | 2760.17 | 2758.3 | 48.43 | 47.2 |
| 2018年12月31日 | 2506.85 | 2505.2 | -253.32 | -253.1 |
| 2019年1月31日 | 2704.1 | 2704.5 | 197.25 | 199.3 |
| 2019年2月28日 | 2784.49 | 2784.7 | 80.39 | 80.2 |
| 2019年3月29日 | 2834.4 | 2837.8 | 49.91 | 53.1 |
| 2019年4月30日 | 2945.83 | 2948.5 | 111.43 | 110.7 |
| 2019年5月31日 | 2752.06 | 2752.6 | -193.77 | -195.9 || 日期       | 现货价格  | 期货价格 | 现货价差  | 期货价差 |
|------------|----------|---------|---------|-----------|
| 6/28/2019  | 2941.76  | 2944.2  | 189.7   | 191.6     |
| 7/31/2019  | 2980.38  | 2982.3  | 38.62   | 38.1      |
| 8/30/2019  | 2926.46  | 2924.8  | -53.92  | -57.5     |
| 9/30/2019  | 2976.74  | 2978.5  | 50.28   | 53.7      |
| 10/31/2019 | 3037.56  | 3035.8  | 60.82   | 57.3      |
| 11/29/2019 | 3140.98  | 3143.7  | 103.42  | 107.9     |
| 12/31/2019 | 3230.78  | 3231.1  | 89.8    | 87.4      |
| 1/31/2020  | 3225.52  | 3224    | -5.26   | -7.1      |
| 2/28/2020  | 2954.22  | 2951.1  | -271.3  | -272.9    |
| 3/31/2020  | 2584.59  | 2569.7  | -369.63 | -381.4    |
| 4/30/2020  | 2912.43  | 2902.4  | 327.84  | 332.7     |
| 5/29/2020  | 3044.31  | 3042    | 131.88  | 139.6     |
| 6/30/2020  | 3100.29  | 3090.2  | 55.98   | 48.2      |
| 7/31/2020  | 3271.12  | 3263.5  | 170.83  | 173.3     |
| 8/31/2020  | 3500.31  | 3498.9  | 229.19  | 235.4     |

## 附录 21.4：R语言在估计最优套期保值比率中的应用

在本附录中，我们展示如何运用R语言，通过OLS、GARCH和CECM模型来估计最优套期保值比率的流程。R语言是一种专为统计和图形设计的高级计算机语言。相较于SAS、Matlab或Stata等替代方案，R完全免费。另一个好处是它是开源的。用户可以访问 http://cran.r-project.org/ 下载并安装R语言。基于附录21.1中展示的标普500指数及其期货的月度数据，应用R语言估计套期保值比率的步骤如下。

首先，我们根据公式 (74.11) 使用OLS方法估计最小方差套期保值比率。通过使用R语言中的线性模型 (`lm`) 函数，我们得到以下程序代码。

```
SP500 = read.csv(file="SP500.csv")
OLS.fit <- lm(C_spot~C_futures, data=SP500)
summary(OLS.fit)
```

接下来，我们应用一个带有AR(2)-GARCH(1, 1)误差项的传统回归模型来估计最小方差套期保值比率。通过使用R语言中的 `rugarch` 包，我们得到以下程序。

第三，我们应用ECM模型来估计最小方差套期保值比率。我们首先应用增广迪基-富勒 (ADF) 检验来判断是否存在单位根。然后应用Phillips和Ouliaris (1990) 残差协整检验来检验协整关系的存在。最后，通过误差修正模型估计最小方差套期保值比率。通过使用R语言中的 `tseries` 包，我们得到以下程序。

```
library(rugarch)
fit.spec <- ugarchspec(
  variance.model = list(model = "sGARCH",
                        garchOrder = c(1, 1)),
  mean.model = list(armaOrder = c(2, 0), include.mean = TRUE,
                    external.regressors = cbind(SP500$C_futures),
                    distribution.model = "norm"))

GARCH.fit <- ugarchfit(data = cbind(SP500$C_spot),
                       spec = fit.spec)
GARCH.fit
```

```
library(tseries)
# Augmented Dickey-Fuller Test
# Level data
adf.test(SP500$SPOT, k = 1)
adf.test(SP500$FUTURES, k = 1)
# First-order differenced data
adf.test(diff(SP500$SPOT), k = 1)
adf.test(diff(SP500$FUTURES), k = 1)

# Phillips and Ouliaris (1990) residual cointegration test
po.test(cbind(SP500$FUTURES,SP500$SPOT))

# Engle-Granger two-step procedure
## 1.Estimate cointegrating relationship
reg <- lm(SPOT~FUTURES, data=SP500)
## 2. Compute error term
Resid <- reg$resid
# Estimate optimal hedge ratio using the error correction model
ECM.fit <- lm(diff(SPOT) ~ -1 + diff(FUTURES) + Resid[-1], data=SP500)
summary(ECM.fit)
```

## 参考文献

1.  Baillie, R.T., & Myers, R.J. (1991). 双变量GARCH在商品期货最优套期保值中的估计。*Journal of Applied Econometrics*, 6, 109–124.
2.  Bawa, V.S. (1978). 安全第一、随机占优与最优投资组合选择。*Journal of Financial and Quantitative Analysis*, 13, 255–271.
3.  Benet, B.A. (1992). 套期保值期限与事前期货套期保值有效性：外汇风险交叉套期保值的案例。*Journal of Futures Markets*, 12, 163–175.
4.  Cecchetti, S.G., Cumby, R.E., & Figlewski, S. (1988). 最优期货套期保值的估计。*Review of Economics and Statistics*, 70, 623–630.
5.  Chen, S.S., Lee, C.F., & Shrestha, K. (2001). 关于确定套期保值比率的均值广义半方差方法。*Journal of Futures Markets*, 21, 581–598.
6.  Cheung, C.S., Kwan, C.C.Y., & Yip, P.C.Y. (1990). 期权与期货的套期保值有效性：一种均值-基尼方法。*Journal of Futures Markets*, 10, 61–74.
7.  Chou, W.L., Fan, K.K., & Lee, C.F. (1996). 使用日经指数期货进行套期保值：传统模型与误差修正模型。*Quarterly Review of Economics and Finance*, 36, 495–505.
8.  Crum, R.L., Laughhunn, D.L., & Payne, J.W. (1981). 风险寻求行为及其对金融模型的启示。*Financial Management*, 10, 20–27.
9.  D’Agostino, R.B. (1971). 针对中等及大样本的正态性综合检验。*Biometrika*, 58, 341–348.
10. De Jong, A., De Roon, F., & Veld, C. (1997). 替代模型和套期策略下货币期货的样本外套期有效性。*Journal of Futures Markets*, 17, 817–837.
11. Dickey, D.A., & Fuller, W.A. (1981). 具有单位根的自回归时间序列的似然比统计量。*Econometrica*, 49, 1057–1072.
12. Ederington, L.H. (1979). 新期货市场的套期保值表现。*Journal of Finance*, 34, 157–170.
13. Engle, R.F., & Granger, C.W. (1987). 协整与误差修正：表示、估计与检验。*Econometrica*, 55, 251–276.
14. Fishburn, P.C. (1977). 基于低于目标收益的风险的均值-风险分析。*American Economic Review*, 67, 116–126.
15. Geppert, J.M. (1995). 期货合约套期保值有效性与投资期限长度关系的统计模型。*Journal of Futures Markets*, 15, 507–536.
16. Ghosh, A. (1993). 使用股票指数期货进行套期保值：基于误差修正模型的估计与预测。*Journal of Futures Markets*, 13, 743–752.
17. Grammatikos, T., & Saunders, A. (1983). 稳定性与外汇期货的套期保值表现。*Journal of Futures Markets*, 3, 295–305.
18. Howard, C.T., & D’Antonio, L.J. (1984). 衡量套期保值有效性的风险收益指标。*Journal of Financial and Quantitative Analysis*, 19, 101–112.
19. Hsin, C.W., Kuo, J., & Lee, C.F. (1994). 比较外汇期货与期权套期保值有效性的新度量。*Journal of Futures Markets*, 14, 685–707.
20. Hung, J.C., Chiu, C.L. & Lee, M.C. (2006). 使用零风险价值套期保值比率进行套期保值，*Applied Financial Economics*, 16, 259–269.
21. Hylleberg, S., & Mizon, G.E. (1989). 协整与误差修正机制。*Economic Journal*, 99, 113–125.
22. Jarque, C.M., & Bera, A.K. (1987). 观测值与回归残差正态性检验。*International Statistical Review*, 55, 163–172.
23. Johansen, S., & Juselius, K. (1990). 协整的最大似然估计与推断——兼论货币需求。*Oxford Bulletin of Economics and Statistics*, 52, 169–210.
24. Johnson, L.L. (1960). 商品期货中的套期保值与投机理论。*Review of Economic Studies*, 27, 139–151.
25. Junkus, J.C., & Lee, C.F. (1985). 三种指数期货在套期决策中的应用。*Journal of Futures Markets*, 5, 201–222.
26. Kolb, R.W., & Okunev, J. (1992). 扩展均值-基尼系数用于期货套期保值的实证评估。*Journal of Futures Markets*, 12, 177–186.
27. Kolb, R.W., & Okunev, J. (1993). 扩展均值基尼框架下的效用最大化套期保值比率。*Journal of Futures Markets*, 13, 597–609.
28. Kroner, K.F., & Sultan, J. (1993). 时变分布与使用外汇期货的动态套期保值。*Journal of Financial and Quantitative Analysis*, 28, 535–551.

## 参考文献

Lee, H.T. & Yoder J. (2007). 使用具有体制转换时变相关性GARCH模型的最优套期保值。 *期货市场期刊*, 27, 495–516.

Lee, C.F., Bubnys, E.L., & Lin, Y. (1987). 股票指数期货套期保值比率：关于期限效应和函数形式的检验。 *期货与期权研究进展*, 2, 291–311.

Lence, S. H. (1995). 最小方差套期保值的经济价值。 *美国农业经济学杂志*, 77, 353–364.

Lence, S. H. (1996). 放松最小方差套期保值的假设。 *农业与资源经济学杂志*, 21, 39–55.

Lien, D. (1996). 协整关系对期货套期保值的影响：一则笔记。 *期货市场期刊*, 16, 773–780.

Lien, Donald. "协整与最优套期保值比率：一般情况。" *经济学与金融季刊* 44.5 (2004): 654–658.

Lien, D., & Luo, X. (1993a). 期货套期保值中扩展均值-基尼系数的估计。 *期货市场期刊*, 13, 665–676.

Lien, D., & Luo, X. (1993b). 在协整市场中估计多期套期保值比率。 *期货市场期刊*, 13, 909–920.

Lien, D., & Shaffer, D.R. (1999). 关于估计最小扩展基尼套期保值比率的说明。 *期货市场期刊*, 19, 101–113.

Lien, D. & Shrestha, K. (2007). 使用小波分析对套期保值比率与套期保值期限关系的实证分析。 *期货市场期刊*, 27, 127–150.

Lien, D. & Shrestha, K. (2010). 估计最优套期保值比率：一种多元偏正态分布。 *应用金融经济学*, 20, 627–636.

Lien, D., & Tse, Y.K. (1998). 对时变下行风险进行套期保值。 *期货市场期刊*, 18, 705–722.

Lien, D., & Tse, Y.K. (2000). 使用期货合约对冲下行风险。 *应用金融经济学*, 10, 163–170.

Malliaris, A.G., & Urrutia, J.L. (1991). 估计期长度和套期保值期限对套期保值有效性的影响：来自外汇期货市场的证据。 *期货市场期刊*, 3, 271–289.

Myers, R.J., & Thompson, S.R. (1989). 广义最优套期保值比率估计。 *美国农业经济学杂志*, 71, 858–868.

Osterwald-Lenum, M. (1992). 关于最大似然协整秩检验统计量渐近分布分位数的说明。 *牛津经济学与统计学通报*, 54, 461–471.

Phillips, P.C.B., & Perron, P. (1988). 时间序列回归中的单位根检验。 *生物计量学*, 75, 335–46.

Phillips, Peter C.B., and Sam Ouliaris. "基于残差的协整检验的渐近性质。" *计量经济学：计量经济学学会杂志* (1990): 165–193.

Rutledge, D.J.S. (1972). 套期保值者对期货合约的需求：一个理论框架及其在美国大豆复合体中的应用。 *食品研究所研究*, 11, 237–256.

Sephton, P.S. (1993a). 在温尼伯商品交易所对小麦和油菜籽进行套期保值。 *应用金融经济学*, 3, 67–72.

Sephton, P. S. (1993b). 温尼伯商品交易所的最优套期保值比率。 *加拿大经济学杂志*, 26, 175–193.

Shalit, H. (1995). 期货市场中的均值-基尼套期保值。 *期货市场期刊*, 15, 617–635.

Stock, J.H., & Watson, M.W. (1988). 共同趋势检验。 *美国统计协会杂志*, 83, 1097–1107.

Working, H. (1953). 重新思考套期保值。 *农业经济学杂志*, 35, 544–561.

## 联立方程在金融研究中的应用：方法与实证结果

作者：林福来，台湾大叶大学

### 22.1 引言

联立方程模型在金融文献中得到了广泛应用。有观点认为，公司决策、公司特征与公司绩效之间的关系，尤其是其相互作用，应当被同时确定。在Lee等人（2019）的著作第4章中，他们讨论了联立方程系统的概念，包括基本定义、设定、识别和估计方法。该章也提供了这种系统在金融研究中的应用实例。一些论文研究了公司资本结构、投资与股利支付政策之间的相互关系（例如，Grabowski and Mueller 1972；Higgins 1972；Fama 1974；McCabe 1979；Peterson and Benesh 1983；Switzer 1984；Fama and French 2002；Gugler 2003；MacKay and Phillips 2005；Aggarwal and Kyaw 2010；Harford et al. 2014），因为这些决策是同时决定的。此外，董事会构成（或所有权）与公司绩效之间的相互关系也经常通过联立方程进行研究（例如，Loderer and Martin 1997；Demsetz and Villalonga 2001；Bhagat and Black 2002；Prevost et al. 2002；Woidtke 2002；Boone et al. 2007；Fich and Shivdasani 2007；Ferreira and Matos 2008；Ye 2012）。除了上述研究之外，许多其他研究课题也因其决策、特征和绩效可能被联合确定，而在其论文中应用了联立方程模型。

从实证角度看，对联立方程使用普通最小二乘法（OLS）估计会导致有偏且不一致的估计量，因为其违反了回归项与扰动项不相关的假设。工具变量（IV）类估计量，如两阶段最小二乘法（2SLS）和三阶段最小二乘法（3SLS）估计，常被用来处理这种内生性问题。Wang（2015）回顾了金融研究中用于纠正内生性的工具变量方法。Hansen（1982）提出的广义矩估计（GMM）也基于正交条件，并提供了另一种解决方案。与传统IV类估计量相比，GMM估计量使用了一个考虑了时间依赖性、异方差或自相关的权重矩阵。尽管许多金融研究承认由遗漏变量、测量误差和/或同时性导致的内生性问题的存在，但很少有研究提供其选择估计方法（例如，2SLS、3SLS和/或GMM）的理由。Lee and Lee（2020）有若干章节讨论了如何将不同的方法论应用于金融和会计研究主题。事实上，不同估计方法在不同假设下并非完美的替代选择。因此，我们需要通过一些相关的统计检验，详细考察哪种方法最适合模型选择。此外，金融研究中的工具变量通常选择较为随意。因此，我们比较了2SLS、3SLS和GMM方法在不同条件下的差异，并给出了相关的工具变量有效性检验。

本章内容安排如下。第22.2节回顾了联立方程模型在资本结构决策中的应用文献。第22.3节讨论了应用于估计联立方程模型的2SLS、3SLS和GMM方法。第22.4节展示了联立方程在研究投资、融资和股利决策之间相互作用中的应用。结论见第22.5节。

### 22.2 文献回顾

联立方程模型被应用于资本结构决策的研究。Harvey等人（2004）通过估计一个3SLS回归模型，探讨了债务、所有权结构与公司价值之间潜在的内生关系。他们发现，债务可以缓解新兴市场公司的代理和信息问题。Billett等人（2007）认为，公司财务政策，包括杠杆、债务期限和契约条款的选择是联合确定的，因此他们在联立方程估计中应用了GMM。他们发现，契约条款可以缓解高增长公司的债务代理成本。Berger and Bonaccorsi di Patti（2006）认为，代理成本假说预测杠杆会影响公司绩效，但公司绩效也会影响资本结构的选择。为了解决公司绩效与资本结构之间的这种反向因果关系问题，他们使用2SLS估计了联立方程模型。他们也使用3SLS进行了估计，发现主要结论并未改变，即更高的杠杆与更高的利润效率相关。基于类似的原因，Ruland and Zhou（2005）考虑了公司超额价值与杠杆之间的潜在内生性，发现与专业化公司相比，多元化公司的价值随杠杆增加而上升，这是使用2SLS得出的结论。Aggarwal and Kyaw（2010）使用2SLS认识到了资本结构与股利支付政策之间的相互依赖性，并发现跨国公司的债务比率显著低于国内公司，且支付更高的股利。MacKay and Phillips（2005）使用GMM发现，财务结构、技术和风险在行业内是联合确定的。

此外，联立方程模型也被应用于研究公司主要政策之间相互关系的文献中。Higgins（1972）、Fama（1974）以及Morgan and Saint-Pierre（1978）研究了投资决策与股利决策之间的关系。Grabowski and Mueller（1972）考察了投资、股利与研发（R&D）之间的相互关系。Fama and French（2002）考虑了股利与融资决策之间的相互作用。Dhrymes and Kurz（1967）、McCabe（1979）、Peterson and Benesh（1983）以及Switzer（1984）认为投资决策与融资决策和股利决策有关。Lee等人（2016）使用GMM方法实证研究了投资、融资与股利决策之间的相互关系。Harford等人（2014）使用联立方程框架并进行2SLS估计，考察了公司现金持有量与债务期限之间的相互依赖性。此外，Lee and Lin（2020）从理论角度研究了如何通过联立方程系统中的过度识别信息，来识别股利与投资决策中测量误差估计的未知方差。

上述金融领域的文献回顾表明，许多研究承认了由遗漏变量、测量误差和/或同时性导致的内生性问题的存在，然而很少有研究提供其选择估计方法（例如，2SLS、3SLS和/或GMM）的理由。事实上，不同的联立方程估计方法有不同的假设，因此它们并非完美的替代选择。例如，3SLS作为一种完全信息估计方法，其估计的参数渐近比有限信息方法（例如，2SLS）更有效率，尽管3SLS容易受到模型设定误差的影响。因此，综合分析哪种方法最适合模型选择，需要一些思考和相关的统计检验。此外，金融研究中使用的工具变量通常是任意选择的。因此，在第22.3节中，我们将讨论2SLS、3SLS和GMM方法之间的差异，给出不同条件下适用的方法，并介绍工具变量有效性的相关检验。

### 22.3 方法论

在本节中，我们回顾并讨论了应用于估计联立方程模型的2SLS、3SLS和GMM方法。假设一组对变量y的观测值独立地来自一个依赖于未知参数向量β的概率分布。估计参数β的一种通用方法是基于最大似然（ML）估计。ML估计背后的直觉是为其指定一个概率分布，然后找到一个估计值β̂，使得数据最有可能被观测到。最大似然方法的缺点在于我们必须为数据指定一个完整的概率分布。这里，我们介绍一种替代的参数估计方法，称为广义矩估计（GMM）。GMM估计由Hansen（1982）形式化提出，是经济学和金融学中最广泛使用的估计方法之一。与ML估计相比，GMM估计仅需要指定某些矩条件，而不需要似然函数的形式。

GMM估计背后的思想是选择一个参数估计量，使得根据欧几里得距离的度量，样本矩条件尽可能接近零的总体矩。GMM估计提出一个权重矩阵，该矩阵反映了对匹配每个矩的重视程度。不同的权重矩阵对应不同的估计量。许多标准估计量，包括普通最小二乘法（OLS）、矩估计法（MM）、最大似然估计（ML）、工具变量法（IV）、两阶段最小二乘法（2SLS）和三阶段最小二乘法（3SLS），都可以视为GMM估计量的特例。例如，当矩条件的数量与未知参数的数量相同时，求解二次判别准则得到的GMM估计量，与恰好将样本矩条件设为零的MM估计量相同。在这种情况下，权重矩阵的选择无关紧要。特别是在模型具有更多与模型参数相比，基于更多的矩条件，GMM估计为检验所提模型的设定提供了一种直接的方法。这是GMM估计独有的一个重要特征。

近期，内生性问题在实证公司金融研究中受到了广泛关注。通常认为内生性至少有三个来源：遗漏解释变量、联立性偏差和变量测量误差。只要存在内生性，应用普通最小二乘（OLS）估计就会得到有偏且不一致的估计量。在文献中，工具变量（IV）方法通常用于处理这种内生性问题。IV方法的基本动机是处理方程中同时存在的联立性以及外生变量的测量误差。IV估计背后的思想是选择与扰动项正交且与回归量足够相关的合适工具变量。IV估计量使得样本正交条件的线性组合接近于零。Hansen（1982）提出的GMM估计量也基于正交条件，并提供了另一种解决方案。Hansen（1982）的GMM估计量基于矩条件的最优加权矩阵，推广了Sargan（1958, 1959）的线性和非线性IV估计量。与传统的IV类估计量（如2SLS和3SLS估计量）相比，GMM估计量使用了考虑时间依赖性、异方差性或自相关的加权矩阵。

在此，我们回顾GMM估计在线性回归模型中的应用，并进一步考察其在估计联立方程模型中的应用。

## 22.3.1 GMM估计在线性回归模型中的应用

考虑以下线性回归模型：

$$y_t = \mathbf{x}_t \boldsymbol{\beta} + \varepsilon_t, \quad t = 1, \dots, T \tag{22.1}$$

其中$y$是内生变量，$\mathbf{x}_t$是$1 \times K$的回归量向量，包含常数项，$\varepsilon_t$是误差项。此处，$\boldsymbol{\beta}$表示感兴趣的$K \times 1$参数向量。OLS估计所作的关键假设是扰动项$\varepsilon_t$与回归量$\mathbf{x}_t$不相关，即$E(\mathbf{x}_t' \varepsilon_t) = \mathbf{0}$。模型(22.1)中的$T$个观测值可以写成矩阵形式：

$$\mathbf{Y} = \mathbf{X} \boldsymbol{\beta} + \boldsymbol{\varepsilon} \tag{22.2}$$

这里$\mathbf{Y}$表示内生变量的$T \times 1$数据向量，$\mathbf{X}$是所有回归量的$T \times K$数据矩阵。在此矩阵记法下，$\boldsymbol{\beta}$的OLS估计量如下：

$$\widehat{\boldsymbol{\beta}}_{\text{OLS}} = (\mathbf{X}'\mathbf{X})^{-1} \mathbf{X}'\mathbf{Y} \tag{22.3}$$

如果扰动项与至少某些回归分量相关，我们称回归量是内生的。只要存在内生性，对等式(22.2)应用普通最小二乘（OLS）估计就会得到有偏且不一致的估计量。工具变量（IV）方法通常用于处理这种内生性问题。在典型的IV应用中，研究者首先选择一组外生的变量作为工具变量，并应用两阶段最小二乘（2SLS）方法来估计参数$\boldsymbol{\beta}$。一个好的工具变量应与内生回归量高度相关，同时与结构方程中的扰动项不相关。$\boldsymbol{\beta}$的IV估计量可以视为以下形式的矩条件的解：

$$E[\mathbf{z}_t' \varepsilon_t] = E[\mathbf{z}_t'(y_t - \mathbf{x}_t' \boldsymbol{\beta})] = \mathbf{0} \tag{22.4}$$

其中$\mathbf{z}_t$是$1 \times L$的工具变量向量，与扰动项不相关但与$\mathbf{x}_t$相关，而样本矩条件是：

$$\frac{1}{T} \sum_{t=1}^T \mathbf{z}_t'(y_t - \mathbf{x}_t \widehat{\boldsymbol{\beta}}) = \mathbf{0} \tag{22.5}$$

假设$\mathbf{Z}$表示一个$T \times L$的工具矩阵。如果系统恰好识别（$L = K$）且$\mathbf{Z}'\mathbf{X}$可逆，则样本矩条件方程组(22.5)有唯一解。我们得到一个IV估计量$\widehat{\boldsymbol{\beta}}_{\text{IV}}$如下：

$$\widehat{\boldsymbol{\beta}}_{\text{IV}} = (\mathbf{Z}'\mathbf{X})^{-1} \mathbf{Z}'\mathbf{Y} \tag{22.6}$$

假设工具变量的数量超过解释变量的数量（$L > K$），则方程组(22.5)是过度识别的。那么问题就来了：如何选择或组合多于所需的矩条件以得到$K$个方程？在此情况下，采用两阶段最小二乘（2SLS）估计量，它在同方差下是所有可能有效工具变量线性组合中最有效的IV估计量。2SLS估计量的第一阶段是将每个内生回归量对所有工具变量回归以得到其OLS预测值，用矩阵记法表示为$\widehat{\mathbf{X}} = \mathbf{Z}(\mathbf{Z}'\mathbf{Z})^{-1} \mathbf{Z}'$。第二阶段是将因变量对$\widehat{\mathbf{X}}$回归，以得到$\boldsymbol{\beta}$的2SLS估计量，即$\widehat{\boldsymbol{\beta}}_{2SLS} = (\widehat{\mathbf{X}}'\widehat{\mathbf{X}})^{-1} \widehat{\mathbf{X}}'\mathbf{Y}$。将$\mathbf{Z}(\mathbf{Z}'\mathbf{Z})^{-1}\mathbf{Z}'\mathbf{X}$代入$\widehat{\mathbf{X}}$，2SLS估计量$\widehat{\boldsymbol{\beta}}_{2SLS}$可以写为：

$$\widehat{\boldsymbol{\beta}}_{2SLS} = \left[(\mathbf{X}'\mathbf{Z})(\mathbf{Z}'\mathbf{Z})^{-1}\mathbf{Z}'\mathbf{X}\right]^{-1}(\mathbf{X}'\mathbf{Z})(\mathbf{Z}'\mathbf{Z})^{-1}\mathbf{Z}'\mathbf{Y} \tag{22.7}$$

Hansen（1982）的（GMM）估计为该过度识别模型的参数估计提供了另一种方法。GMM估计背后的思想是选择一个参数估计值，使(22.5)中的样本矩条件尽可能接近总体零矩。GMM估计量基于矩条件(22.5)构建，并最小化以下二次函数：

$$\left[\sum_{t=1}^{T} \mathbf{z}_t'(y_t - \mathbf{x}_t\boldsymbol{\beta})\right]' \mathbf{W}_T^{-1} \left[\sum_{t=1}^{T} \mathbf{z}_t'(y_t - \mathbf{x}_t\boldsymbol{\beta})\right] \tag{22.8}$$

其中$\mathbf{W}_T^{-1}$是某个$L \times L$的正定加权矩阵。如果系统恰好识别且$\mathbf{Z}'\mathbf{X}$可逆，我们可以解出使(22.5)样本矩条件为零的参数向量。在这种情况下，加权矩阵是无关紧要的。相应的GMM估计量就等于(22.6)中的IV估计量$\widehat{\boldsymbol{\beta}}_{IV}$。如果模型是过度识别的，我们不能使(22.5)中的样本矩条件完全等于零。$\boldsymbol{\beta}$的GMM估计量可以通过最小化(22.8)中的二次函数得到：

$$\widehat{\boldsymbol{\beta}}_{GMM} = \left[(\mathbf{X}'\mathbf{Z})\mathbf{W}_T^{-1}\mathbf{Z}'\mathbf{X}\right]^{-1}(\mathbf{X}'\mathbf{Z})\mathbf{W}_T^{-1}\mathbf{Z}'\mathbf{Y} \tag{22.9}$$

不同的加权矩阵$\mathbf{W}_T$对应不同的估计量。GMM估计的问题在于(22.8)中使用哪个$\mathbf{W}_T$。Hansen（1982）表明，对于所得估计量而言，最优加权矩阵$\mathbf{W}_T$是：

$$\mathbf{W}_T = \text{Var}[\mathbf{z}_t'\varepsilon_t] \equiv E[\mathbf{zz}'\varepsilon^2] = E_{\mathbf{z}}\{\mathbf{zz}'[E(\varepsilon^2|\mathbf{z})]\} \tag{22.10}$$

在条件同方差$E(\varepsilon^2|\mathbf{z}) = \sigma^2$下，此时的最优加权矩阵为：

$$\mathbf{W}_T = \left(\frac{\mathbf{Z}'\mathbf{Z}}{T}\right)\sigma^2 \tag{22.11}$$

因此，在此情况下，$\mathbf{W}_N$中的任何标量都会被消去，从而得到：

$$\widehat{\boldsymbol{\beta}}_{GMM} = \left[(\mathbf{X}'\mathbf{Z})(\mathbf{Z}'\mathbf{Z})^{-1}\mathbf{Z}'\mathbf{X}\right]^{-1}(\mathbf{X}'\mathbf{Z})(\mathbf{Z}'\mathbf{Z})^{-1}\mathbf{Z}'\mathbf{Y} \tag{22.12}$$

因此，在条件同方差下，GMM估计量就是2SLS估计量。然而，如果$\varepsilon_t$给定$\mathbf{z}_t$的条件方差依赖于$\mathbf{z}_t$，则最优加权矩阵$\mathbf{W}_T$应通过下式估计：

$$\mathbf{W}_T = \frac{1}{T} \sum_{t=1}^{T} \mathbf{z}_t \mathbf{z}_t' \hat{\varepsilon}_t^2 = \frac{1}{T} \mathbf{Z}' \hat{\mathbf{D}} \mathbf{Z} \tag{22.13}$$

其中$\hat{\varepsilon}_t$是样本残差，$\hat{\mathbf{D}} = \text{diag}(\hat{\varepsilon}_1^2, \dots, \hat{\varepsilon}_T^2)$。此处，我们可以应用(22.7)式中的两阶段最小二乘（2SLS）估计量，通过$\hat{\varepsilon}_t = y_t - \mathbf{x}_t \widehat{\boldsymbol{\beta}}_{2SLS}$获得样本残差，然后GMM估计量$\widehat{\boldsymbol{\beta}}_{GMM}$为：

$$\widehat{\boldsymbol{\beta}}_{GMM} = \left[(\mathbf{X}'\mathbf{Z})(\mathbf{Z}'\hat{\mathbf{D}}\mathbf{Z})^{-1}\mathbf{Z}'\mathbf{X}\right]^{-1}(\mathbf{X}'\mathbf{Z})(\mathbf{Z}'\hat{\mathbf{D}}\mathbf{Z})^{-1}\mathbf{Z}'\mathbf{Y} \tag{22.14}$$

注意，该GMM估计量是通过异方差下的两步程序获得的。首先，使用2SLS估计量作为初始估计量，因为它是相合的，通过$\hat{\varepsilon}_t = y_t - \mathbf{x}_t \widehat{\boldsymbol{\beta}}_{2SLS}$获得残差。然后，将$\sum_{t=1}^{T} \mathbf{z}_t \mathbf{z}_t' \hat{\varepsilon}_t^2$代入$\mathbf{W}_T$作为加权矩阵，以获得GMM估计量。因此，GMM估计量有时被称为两阶段工具变量估计量。

## 22.3.2 GMM估计在联立方程模型中的应用

考虑以下线性联立方程模型：

$$y_{1t} = \delta_{12}y_{2t} + \delta_{13}y_{3t} + \dots + \delta_{1J}y_{Jt} + x_{1t}\gamma_1 + \varepsilon_{1t}$$
$$y_{2t} = \delta_{21}y_{1t} + \delta_{23}y_{3t} + \dots + \delta_{2J}y_{Jt} + x_{2t}\gamma_2 + \varepsilon_{2t}$$
$$\vdots$$
$$y_{Jt} = \delta_{J1}y_{1t} + \delta_{J2}y_{2t} + \dots + \delta_{J(J-1)}y_{(J-1)t} + x_{Jt}\gamma_J + \varepsilon_{Jt} \tag{22.15}$$

这里$t=1,2,\dots,T$。定义$\mathbf{y}_t=[y_{1t} \ y_{2t} \ \dots \ y_{Jt}]'$为内生变量的$J \times 1$向量，$\mathbf{x}_t=[x_{1t} \ x_{2t} \ \dots \ x_{Jt}]$是该系统中所有外生变量的向量，包括常数项。$\boldsymbol{\varepsilon}_t = [\varepsilon_{1t} \ \varepsilon_{2t} \ \dots \ \varepsilon_{Jt}]'$是扰动项的$J \times 1$向量。此处，$\boldsymbol{\delta}$和$\boldsymbol{\gamma}$是感兴趣的参数矩阵，定义为：

$$\boldsymbol{\delta} = \begin{bmatrix} \delta_{12} & \delta_{13} & \dots & \delta_{1J} \\ \delta_{21} & \delta_{23} & \dots & \delta_{2J} \\ \vdots & \vdots & \vdots & \vdots \\ \delta_{J1} & \delta_{J2} & \dots & \delta_{J(J-1)} \end{bmatrix} = \begin{bmatrix} \boldsymbol{\delta}_1 \\ \boldsymbol{\delta}_2 \\ \vdots \\ \boldsymbol{\delta}_J \end{bmatrix} \quad \text{and} \quad \boldsymbol{\gamma} = \begin{bmatrix} \boldsymbol{\gamma}_1 \\ \boldsymbol{\gamma}_2 \\ \vdots \\ \boldsymbol{\gamma}_J \end{bmatrix}. \tag{22.16}$$

估计系统结构参数$\boldsymbol{\delta}$和$\boldsymbol{\gamma}$有两种方法，其一是单方程估计和系统估计。首先，我们介绍下面所示的单方程估计。我们可以将联立方程模型中的第 $j$ 个方程用全部 $T$ 个观测值重写为：

$$
\mathbf{y}_j = \mathbf{Y}_j\delta_j + \mathbf{X}_j\gamma_j + \boldsymbol{\varepsilon}_j = \mathbf{Z}_j\boldsymbol{\beta}_j + \boldsymbol{\varepsilon}_j, \quad j = 1,2,\ldots,J,$$
(22.17)

其中 $\mathbf{y}_j$ 表示第 $j$ 个方程左侧内生变量的 $T \times 1$ 观测向量。$\mathbf{Y}_j$ 表示该方程右侧内生变量的 $T \times (J-1)$ 数据矩阵。$\mathbf{X}_j$ 是该方程中所有外生变量的数据矩阵。由于这些联合决定的变量 $\mathbf{y}_j$ 和 $\mathbf{Y}_j$ 是在系统内决定的，它们与扰动项相关。这种相关性通常会造成估计困难，因为 OLS 估计量将是有偏且不一致的（例如，Johnston 和 DiNardo 1997；Greene 2011）。

如上所述，将 OLS 估计应用于方程 (22.17) 会得到有偏且不一致的估计，因为 $\mathbf{Z}_j$ 和 $\boldsymbol{\varepsilon}_j$ 相关。2SLS 方法是处理由 $\mathbf{Z}_j$ 和 $\boldsymbol{\varepsilon}_j$ 相关引起的这种内生性问题最常用的方法。2SLS 估计使用该系统中的所有外生变量作为工具变量，以获得 $\mathbf{Y}_j$ 的预测值。在第一阶段，我们将 $\mathbf{Y}_j$ 对系统中的所有外生变量进行回归，以获得该方程右侧内生变量的预测值 $\hat{\mathbf{Y}}_j$。在第二阶段，我们将 $\mathbf{y}_j$ 对 $\hat{\mathbf{Y}}_j$ 和 $\mathbf{X}_j$ 进行回归，以获得方程 (22.17) 中 $\boldsymbol{\beta}_j$ 的估计量。因此，方程 (22.17) 中 $\boldsymbol{\beta}_j$ 的 2SLS 估计量为

$$
\hat{\boldsymbol{\beta}}_{j,2SLS} = \left[(\mathbf{Z}_j'\mathbf{X})(\mathbf{X}'\mathbf{X})^{-1}\mathbf{X}'\mathbf{Z}_j\right]^{-1}(\mathbf{Z}_j'\mathbf{X})(\mathbf{X}'\mathbf{X})^{-1}\mathbf{X}'\mathbf{y}_j,$$
(22.18)

其中 $\mathbf{X} = [\mathbf{X}_1 \mathbf{X}_2 \cdots \mathbf{X}_J]$ 是该系统中所有外生变量的矩阵。

GMM 估计提供了一种处理这种联立性偏差问题的替代方法。对于以 $\mathbf{X}$ 为工具变量的 GMM 估计量，方程 (22.17) 中的矩条件为

$$
E_t(\mathbf{x}_t'\varepsilon_{jt}) = E_t\left[\mathbf{x}_t'(y_{jt} - \mathbf{Z}_{jt}\boldsymbol{\beta}_j)\right] = 0.$$
(22.19)

我们可以应用方程 (22.18) 中以 $\mathbf{X}$ 为工具变量的 2SLS 估计量来估计 $\boldsymbol{\beta}_j$，并获得样本残差 $\hat{\varepsilon}_j = \mathbf{y}_j - \mathbf{Z}_j\hat{\boldsymbol{\beta}}_{j,2SLS}$。然后，基于这些残差计算 GMM 估计量的权重矩阵 $\mathbf{W}_j$，如下所示：

$$
\mathbf{W}_j = \left[\frac{1}{\mathrm{T}^2}\left(\sum_{t=1}^{\mathrm{T}} \mathbf{x}_t'\hat{\varepsilon}_{jt}\hat{\varepsilon}_{jt}\mathbf{x}_t\right)\right].$$
(22.20)

基于矩条件 (22.19) 的 GMM 估计量最小化以下二次函数：

$$
\left[\sum_{t=1}^{\mathrm{T}} \mathbf{x}_t'(y_{jt} - \mathbf{Z}_{jt}\boldsymbol{\beta}_j)\right]'\mathbf{W}_j^{-1}\left[\sum_{t=1}^{\mathrm{T}} \mathbf{x}_t'(y_{jt} - \mathbf{Z}_{jt}\boldsymbol{\beta}_j)\right].$$
(22.21)

最小化此二次函数 (22.21) 的 GMM 估计量为

$$
\hat{\boldsymbol{\beta}}_{GMM} = \left[(\mathbf{Z}_j'\mathbf{X})\widehat{\mathbf{W}}_j^{-1}(\mathbf{X}'\mathbf{Z}_j)\right]^{-1}\left[(\mathbf{Z}_j'\mathbf{X})\widehat{\mathbf{W}}_j^{-1}(\mathbf{X}'\mathbf{y}_j)\right].$$
(22.22)

在同方差和序列无关的情况下，权重矩阵 $\widehat{\mathbf{W}}_j$ 的一个良好估计是

$$
\widehat{\mathbf{W}} = \left[\frac{\widehat{\sigma}^2}{\mathrm{T}}(\mathbf{X}'\mathbf{X})\right].$$
(22.23)

给定 $\widehat{\sigma}^2$ 的估计值已获得，然后重新整理方程 (22.22) 中的项，得到

$$
\hat{\boldsymbol{\beta}}_{GMM} = \left[(\mathbf{Z}_j'\mathbf{X})(\mathbf{X}'\mathbf{X})^{-1}\mathbf{X}'\mathbf{Z}_j)\right]^{-1}(\mathbf{Z}_j'\mathbf{X})(\mathbf{X}'\mathbf{X})^{-1}(\mathbf{X}'\mathbf{y}_j).$$
(22.24)

因此，2SLS 估计量是 GMM 估计量的一个特例。

正如 Chen 和 Lee (2010) 指出的，2SLS 估计是一种有限信息方法。3SLS 估计是一种完全信息方法。3SLS 估计考虑了整个方程组的信息。因此，它比 2SLS 估计更有效率。3SLS 方法联合估计该系统的所有结构参数。这允许不同结构方程的扰动项之间存在同期相关的可能性。下面我们介绍 3SLS 估计。我们将方程 (22.17) 中的完整方程组重写为

$$
\mathbf{Y} = \mathbf{Z}\boldsymbol{\beta} + \boldsymbol{\varepsilon},$$
(22.25)

其中 $\mathbf{Y}$ 是定义为 $[\mathbf{y}_1 \mathbf{y}_2 \cdots \mathbf{y}_J]'$ 的向量。$\mathbf{Z} = \mathrm{diag}[\mathbf{Z}_1 \mathbf{Z}_2 \cdots \mathbf{Z}_J]$ 是该系统右侧所有变量的分块对角数据矩阵，其形式为 $\mathbf{Z}_j = [\mathbf{Y}_j \quad \mathbf{X}_j]$，如方程 (22.17) 所定义。$\boldsymbol{\beta}$ 是定义为 $[\boldsymbol{\beta}_1 \quad \boldsymbol{\beta}_2 \cdots \boldsymbol{\beta}_J]'$ 的感兴趣参数向量。$\boldsymbol{\varepsilon}$ 是定义为 $[\boldsymbol{\varepsilon}_1 \quad \boldsymbol{\varepsilon}_2 \cdots \boldsymbol{\varepsilon}_J]'$ 的扰动项向量，其中 $E(\boldsymbol{\varepsilon})=\mathbf{0}$ 且 $E(\boldsymbol{\varepsilon}\boldsymbol{\varepsilon}') = \Sigma \otimes \mathbf{I}_T$，其中 $\otimes$ 表示 Kronecker 积。这里，$\Sigma$ 定义为

$$
\Sigma = \begin{bmatrix} \sigma_{11} & \sigma_{12} & \cdots & \sigma_{1J} \\ \sigma_{21} & \sigma_{22} & \cdots & \sigma_{2J} \\ \vdots & \vdots & \ddots & \vdots \\ \sigma_{J1} & \sigma_{J2} & \cdots & \sigma_{JJ} \end{bmatrix}.$$
(22.26)

基于矩条件 (22.30) 的系统 GMM 估计量最小化以下二次函数：

$$
\begin{bmatrix} \mathbf{X}'(\mathbf{y}_1 - \mathbf{Z}_1\boldsymbol{\beta}_1) \\ \mathbf{X}'(\mathbf{y}_2 - \mathbf{Z}_2\boldsymbol{\beta}_2) \\ \vdots \\ \mathbf{X}'(\mathbf{y}_J - \mathbf{Z}_J\boldsymbol{\beta}_J) \end{bmatrix}' \begin{bmatrix} \widehat{W}_{11} & \widehat{W}_{12} & \cdots & \widehat{W}_{1J} \\ \widehat{W}_{21} & \widehat{W}_{22} & \cdots & \widehat{W}_{2J} \\ \vdots & \vdots & \ddots & \vdots \\ \widehat{W}_{J1} & \widehat{W}_{J2} & \cdots & \widehat{W}_{JJ} \end{bmatrix}^{-1} \begin{bmatrix} \mathbf{X}'(\mathbf{y}_1 - \mathbf{Z}_1\boldsymbol{\beta}_1) \\ \mathbf{X}'(\mathbf{y}_2 - \mathbf{Z}_2\boldsymbol{\beta}_2) \\ \vdots \\ \mathbf{X}'(\mathbf{y}_J - \mathbf{Z}_J\boldsymbol{\beta}_J) \end{bmatrix}.$$
(22.32)

最小化此二次函数 (22.32) 的 GMM 估计量为

$$
\begin{bmatrix} \widehat{\boldsymbol{\beta}}_{1,GMM} \\ \widehat{\boldsymbol{\beta}}_{2,GMM} \\ \vdots \\ \widehat{\boldsymbol{\beta}}_{J,GMM} \end{bmatrix} = \begin{bmatrix} \mathbf{Z}'_1 \mathbf{X} \widehat{W}_{11}^{-1} \mathbf{X}' \mathbf{Z}_1 & \cdots & \mathbf{Z}'_1 \mathbf{X} \widehat{W}_{1J}^{-1} \mathbf{X}' \mathbf{Z}_J \\ \mathbf{Z}'_2 \mathbf{X} \widehat{W}_{21}^{-1} \mathbf{X}' \mathbf{Z}_1 & \cdots & \mathbf{Z}'_2 \mathbf{X} \widehat{W}_{2J}^{-1} \mathbf{X}' \mathbf{Z}_J \\ \vdots & \ddots & \vdots \\ \mathbf{Z}'_J \mathbf{X} \widehat{W}_{J1}^{-1} \mathbf{X}' \mathbf{Z}_1 & \cdots & \mathbf{Z}'_J \mathbf{X} \widehat{W}_{JJ}^{-1} \mathbf{X}' \mathbf{Z}_J \end{bmatrix}^{-1} \begin{bmatrix} \sum_{t=1}^J \mathbf{Z}'_t \mathbf{X} \widehat{W}_{1t}^{-1} \mathbf{y}_t \\ \sum_{t=1}^J \mathbf{Z}'_t \mathbf{X} \widehat{W}_{2t}^{-1} \mathbf{y}_t \\ \vdots \\ \sum_{t=1}^J \mathbf{Z}'_t \mathbf{X} \widehat{W}_{Jt}^{-1} \mathbf{y}_t \end{bmatrix}.$$
(22.33)

3SLS 方法是用于同时估计该系统结构参数的最常用方法。基本上，3SLS 估计量是考虑了方程 (22.26) 中协方差矩阵的整个系统的广义最小二乘 (GLS) 估计量。3SLS 估计量等同于使用所有外生变量作为工具变量，并使用 GLS 估计来估计整个系统 (Intriligator et al. 1996)。3SLS 估计在该系统的每个方程中使用所有外生变量 $\mathbf{X} = [\mathbf{X}_1 \mathbf{X}_2 \cdots \mathbf{X}_J]$ 作为工具变量，用 $\mathbf{X}'_I = \mathrm{diag}[\mathbf{X}'_1 \cdots \mathbf{X}'_J] = \mathbf{X} \otimes \mathbf{I}_J$ 左乘模型 (22.25) 得到模型

$$
\mathbf{X}'_I \mathbf{Y} = \mathbf{X}'_I \mathbf{Z} \boldsymbol{\beta} + \mathbf{X}'_I \boldsymbol{\varepsilon}.$$
(22.27)

来自 (22.26) 的协方差矩阵为

$$
\mathrm{Cov}(\mathbf{X}'_I \boldsymbol{\varepsilon}) = \mathbf{X}'_I \mathrm{Cov}(\boldsymbol{\varepsilon}) \mathbf{X}_I = \mathbf{X}'_I (\Sigma \otimes \mathbf{I}_T) \mathbf{X}_I.$$
(22.28)

方程 (22.27) 的 GLS 估计量就是 3SLS 估计量。因此，3SLS 估计量如下所示：

$$
\widehat{\boldsymbol{\beta}}_{3SLS} = \{\mathbf{Z}' \mathbf{X}_I [\mathbf{X}'_I (\Sigma \otimes \mathbf{I}_T) \mathbf{X}_I]^{-1} \mathbf{X}'_I \mathbf{Z}\}^{-1} \mathbf{Z}' \mathbf{X}_I [\mathbf{X}'_I (\Sigma \otimes \mathbf{I}_T) \mathbf{X}_I]^{-1} \mathbf{X}'_I \mathbf{Y}.$$
(22.29)

在这种情况下，如果 $\Sigma$ 是对角矩阵，则 3SLS 估计量等同于 2SLS 估计量。如上所述，以所有外生变量 $\mathbf{X} = [\mathbf{X}_1 \mathbf{X}_2 \cdots \mathbf{X}_J]$ 为工具变量的 GMM 估计量，该系统 (22.25) 的矩条件为

$$
E(\mathbf{X}'_I \boldsymbol{\varepsilon}) = E[\mathbf{X}'_I (\mathbf{Y} - \mathbf{Z}\boldsymbol{\beta})] = \left( E[\mathbf{X}'_1(\mathbf{y}_1 - \mathbf{Z}_1\boldsymbol{\beta}_1)] \quad E[\mathbf{X}'_2(\mathbf{y}_2 - \mathbf{Z}_2\boldsymbol{\beta}_2)] \quad \cdots \quad E[\mathbf{X}'_J(\mathbf{y}_J - \mathbf{Z}_J\boldsymbol{\beta}_J)] \right)' = \mathbf{0}$$
(22.30)

我们可以应用以 $\mathbf{X}$ 为工具变量的 2SLS 估计量来估计 $\boldsymbol{\beta}_j$，并获得样本残差 $\widehat{\boldsymbol{\varepsilon}}_j = \mathbf{y}_j - \mathbf{Z}_j \widehat{\boldsymbol{\beta}}_{j,2SLS}$。然后，基于这些残差计算 GMM 估计量的权重矩阵 $\widehat{W}_{jl}$，如下所示：

$$
\widehat{W}_{jl} = \left[ \frac{1}{T^2} \left( \sum_{t=1}^T \mathbf{x}'_t \widehat{\varepsilon}_{jt} \widehat{\varepsilon}_{lt} \mathbf{x}_t \right) \right].$$
(22.31)

2SLS 和 3SLS 估计量是系统 GMM 估计量的特例。如果 $\widehat{W}_{jj} = \left[ \frac{\widehat{\sigma}_{jj}}{T} \left( \sum_{t=1}^T \mathbf{x}'_t \mathbf{x}_t \right) \right]$ 且对于 $j \neq l$ 有 $\widehat{W}_{jl} = 0$，则系统 GMM 估计量等同于 2SLS 估计量。在 $\widehat{W}_{jl} = \left[ \frac{\widehat{\sigma}_{jl}}{T} \left( \sum_{t=1}^T \mathbf{x}'_t \mathbf{x}_t \right) \right]$ 的情况下，系统 GMM 估计量等同于 3SLS 估计量。

## 22.3.3 弱工具变量

如上所述，我们介绍了三种替代方法：2SLS、3SLS 和 GMM 估计，用于估计联立方程组。无论在第二阶段使用 2SLS、3SLS 还是 GMM 估计进行估计，第一阶段用于内生回归变量的工具变量回归都是通过 OLS 估计的。工具变量的选择对于 IV 方法的一致估计至关重要。先前的研究表明，如果工具变量是弱的，IV 估计量将不具备其理想特性并具有误导性（例如，Bound et al. 1995；Staiger and Stock, 1997；Stock and Yogo, 2005）。

检测弱工具变量存在的一种简单方法是查看第一阶段回归的 $R^2$ 或 F 统计量，该回归检验工具变量系数联合等于零的假设 (Wang 2015)。从经验上看，第一阶段 F 统计量必须很大，通常超过 10，2SLS 估计的推断才是可靠的 (Staiger and Stock 1997; Stock et al. 2002)。此外，Hahn 和Hausman (2005) 等人的研究表明，2SLS估计的相对偏差会随着工具变量与内生解释变量之间相关性的增强而减小，但会随着工具变量数量的增加而增大。Stock和Yogo (2005) 列出了用于检验工具变量是否为弱工具的第一阶段F统计量的临界值。例如，他们报告指出，当存在一个内生解释变量时，具有3个工具变量的2SLS回归的第一阶段F统计量值应大于9.08，而具有5个工具变量时应大于10.83。

总而言之，工具变量的选择对于工具变量方法的一致估计至关重要。工具变量在解释内生解释变量方面的弱性可以通过第一阶段回归的F统计量来衡量，并可与Stock和Yogo (2005) 中的临界值进行比较。此外，传统的工具变量模型，如2SLS和3SLS，通过为内生变量寻找工具变量来解决内生性问题。

## 22.4 在投资、融资和股利政策中的应用

### 22.4.1 模型与数据

投资、股利和债务融资是企业的主要决策。过去的研究探讨了投资、股利和债务融资之间的某些关联。为了控制这三种决策之间可能存在的内生性问题，我们应用2SLS、3SLS和GMM方法来估计考虑这三种政策相互作用的联立方程模型。

我们的联立方程系统包含三个方程；每个方程都包含其余两个内生变量以及其他外生变量作为解释变量。三个内生变量分别是公司$i$在$t$年的投资 ($Inv_{it}$)、股利 ($Div_{it}$) 和债务融资 (Leverage$_{it}$)。投资用固定资产、厂房和设备净值来衡量。遵循Fama (1974) 的方法，投资和股利均按每股基础进行衡量。我们遵循Fama和French (2002) 的做法，使用账面杠杆率作为债务融资的代理变量。账面杠杆率定义为总负债与总资产之比。

我们在模型中还使用了以下外生变量。除了三种政策的滞后项外，我们遵循Fama (1974) 的做法，将销售额加存货变动 ($Q_{it}$) 和净利润减优先股股利 ($P_{it}$) 分别纳入投资和股利决策。此外，我们遵循Fama和French (2002) 的做法，将滞后总资产的自然对数 (ln $A_{i,t-1}$) 和息税前利润滞后一期除以总资产 ($E_{i,t-1}/A_{i,t-1}$) 作为杠杆率的决定因素加入模型。

结构方程估计如下：

$$Inv_{it} = \alpha_{1i} + \alpha_{2i}Div_{it} + \alpha_{3i}Leverage_{it} + \alpha_{4i}Inv_{i,t-1} + \alpha_{5i}Q_{it} + \epsilon_{it}, \quad (22.34)$$

$$Div_{it} = \beta_{1i} + \beta_{2i}Inv_{it} + \beta_{3i}Leverage_{it} + \beta_{4i}Div_{i,t-1} + \beta_{5i}P_{it} + \eta_{it}, \quad (22.35)$$

$$Leverage_{it} = \gamma_{1i} + \gamma_{2i}Inv_{it} + \gamma_{3i}Div_{it} + \gamma_{4i}Leverage_{i,t-1} + \gamma_{5i}lnA_{i,t-1} + \gamma_{6i}(E_{i,t-1}/A_{i,t-1}) + \xi_{it}. \quad (22.36)$$

我们的样本包括强生公司和IBM公司从1966年到2019年的年度数据。表22.1展示了两家公司（即IBM和强生公司）在投资、股利和债务融资方面的描述性统计。

**表22.1 描述性统计**

|   | 均值 | 中位数 | 第一四分位数 (Q1) | 第三四分位数 (Q3) | 标准差 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **A部分. 强生公司案例** |   |   |   |   |   |
| *Inv* | 7.7107 | 6.3985 | 5.0117 | 9.4102 | 3.8303 |
| *Div* | 1.4714 | 1.2752 | 0.8478 | 1.9341 | 0.8242 |
| *Leverage* | 0.3996 | 0.4419 | 0.2844 | 0.4815 | 0.1176 |
| **B部分. IBM公司案例** |   |   |   |   |   |
| *Inv* | 27.5106 | 27.5306 | 11.4498 | 39.7225 | 16.1379 |
| *Div* | 3.7218 | 3.7672 | 1.5499 | 4.8527 | 2.5784 |
| *Leverage* | 0.5821 | 0.6842 | 0.3766 | 0.7666 | 0.2231 |

本表呈现了1966年至2019年共54个观测值中每个变量的描述性统计，包括均值、中位数、第一四分位数、第三四分位数和标准差。*Inv*代表固定资产、厂房和设备净值。*Div*代表股利。*Inv*和*Div*均按每股基础衡量。*Leverage*指账面杠杆率，定义为总负债与总资产之比。

### 22.4.2 弱工具变量检验结果

我们执行第一阶段F统计量检验以判断工具变量是否为弱工具。表22.2展示了检验工具变量相关性的结果。我们将每个内生变量对系统中所有外生变量进行回归，以获得内生变量的预测值，并为每家公司得到R²以及F统计量。在强生公司的案例中，投资、股利和账面杠杆率方程的R²值分别为0.9798、0.9847和0.8968，这表明了工具变量的强度。同样地，在IBM公司的案例中，投资、股利和融资决策方程的R²值分别为0.9448、0.8688和0.9807。此外，在强生和IBM公司案例中，三个内生变量的F统计量之比均超过10。所有结果都支持工具变量具有足够的强度。

**表22.2 工具变量相关性检验及异方差性检验结果**

| 工具变量 | Inv | Div | Leverage |
| :--- | :--- | :--- | :--- |
| **A部分. 强生公司案例** | | | |
| 第一阶段 R² | 0.9798 | 0.9847 | 0.8968 |
| F统计量 | 319.3 | 423.7 | 56.9 |
| **B部分. IBM公司案例** | | | |
| 第一阶段 R² | 0.9448 | 0.8688 | 0.9807 |
| F统计量 | 112.5 | 43.53 | 334.6 |

我们将每个内生变量对系统中所有外生变量进行回归，以获得内生变量的预测值，并为每家公司得到R²以及F统计量。F检验的原假设是工具变量联合等于零。三个内生变量分别是Inv_it、Div_it和Leverage_it，它们分别代表固定资产和设备净值、股利以及账面杠杆率。

### 22.4.3 实证结果

**A. 强生公司案例**

表22.3、22.4和22.5分别展示了针对强生公司案例的联立方程模型的2SLS、3SLS和GMM估计结果。总体而言，我们通过2SLS、3SLS和GMM方法得出的关于这三种财务决策之间关系的研究发现是相似的。强生公司三项财务决策的结果总结如下。

首先，观察投资方程（例如，表22.3），股利（Div_it）对投资支出水平（Inv_it）具有负面影响。投资与股利之间的这种负相关关系与McCabe (1979) 以及Peterson和Benesh (1983) 的研究一致。他们认为，股利是资金的一种竞争性用途，公司必须选择将资金用于投资还是股利。此外，融资决策（Leverage_it）对投资（Inv_it）具有正面影响。我们的研究发现，债务融资的增加增强了可用于投资支出的资金，这与McDonald等人 (1975)、McCabe (1979)、Peterson和Benesh (1983)、John和Nachman (1985) 以及Froot等人 (1993) 的研究一致。

其次，关于股利决策（例如，表22.3），债务融资对股利的影响显著为正，表明外部融资的增加应对股利产生积极影响。杠杆率与股利之间的正相关关系与McCabe (1979)、Peterson和Benesh (1983) 以及Switzer (1984) 的研究一致。此外，投资支出水平的增加对股利产生负面影响，因为投资和股利是资金的竞争性用途。

第三，转向融资决策（例如，表22.3），只有滞后杠杆率对杠杆率水平具有显著的正向影响。然而，投资和股利决策对杠杆率水平没有显著影响。这一发现支持了强生公司可能存在一个期望的最优杠杆水平的观点。

此外，强生公司控制变量的结果如下。首先，产出（Q_it）对投资的影响显著为正，这与Fama (1974) 的研究一致。其次，股利模型中P_it的系数显著为正，意味着净利润较高的公司倾向于增加股利支付。第三，在债务融资方程中，只有ln A_{i,t-1}的系数显著为正，表明大公司的杠杆率高于小公司。这一发现源于大公司通常比小公司拥有更高的声誉和更少的信息不对称，因此能够以更低的成本融资。公司规模与杠杆率之间的正相关关系与Fama和French (2002)、Flannery和Rangan (2006) 以及Frank和Goyal (2009) 的研究一致。

**B. IBM公司案例**

表22.6、22.7和22.8分别展示了针对IBM公司案例的联立方程模型的2SLS、3SLS和GMM估计结果。总体而言，我们通过2SLS、3SLS和GMM方法得出的关于这三种财务决策之间关系的研究发现是相似的。IBM公司三项财务决策的结果总结如下。

## 22.4 在投资、融资和股利政策中的应用

表 22.3 2SLS回归结果：强生公司案例

| | 因变量 | | |
|---|---|---|---|
| | $Inv_{it}$ | $Div_{it}$ | $Leverage_{it}$ |
| $Div_{it}$ | $-0.9507^{***}$ (0.1664) | | 0.0054 (0.0198) |
| $Leverage_{it}$ | $7.8215^{***}$ (1.2650) | $1.0104^{**}$ (0.4489) | |
| $Inv_{it}$ | | $-0.0276^{*}$ (0.0148) | 0.0006 (0.0030) |
| $Inv_{i,t-1}$ | $0.0581^{*}$ (0.0323) | | |
| $Q_{it}$ | $0.2496^{***}$ (0.0097) | | |
| $Leverage_{i,t-1}$ | | | $0.7835^{***}$ (0.0989) |
| $lnA_{i,t-1}$ | | | 0.0097 (0.0105) |
| $E_{i,t-1}/A_{i,t-1}$ | | | $-0.0653$ (0.3502) |
| $Div_{i,t-1}$ | | $0.6196^{***}$ (0.0766) | |
| $P_{it}$ | | $0.2055^{***}$ (0.0356) | |
| $Constant$ | $-2.3771^{***}$ (0.5196) | $-0.5971^{***}$ (0.1893) | 0.0029 (0.0778) |
| 观测值 | 54 | 54 | 54 |
| 调整后 $R^2$ | 0.9701 | 0.9002 | 0.8549 |

本表展示了投资、股利和债务融资联立方程组模型的2SLS回归结果：
$Inv_{it} = \alpha_{1i} + \alpha_{2i}Div_{it} + \alpha_{3i}Leverage_{it} + \alpha_{4i}Inv_{i,t-1} + \alpha_{5i}Q_{it} + \epsilon_{it}$,
$Div_{it} = \beta_{1i} + \beta_{2i}Inv_{it} + \beta_{3i}Leverage_{it} + \beta_{4i}Div_{i,t-1} + \beta_{5i}P_{it} + \eta_{it}$,
$Leverage_{it} = \gamma_{1i} + \gamma_{2i}Inv_{it} + \gamma_{3i}Div_{it} + \gamma_{4i}Leverage_{i,t-1} + \gamma_{5i}lnA_{i,t-1} + \gamma_{6i}(E_{i,t-1}/A_{i,t-1}) + \xi_{it}$,
其中，$Inv_{it}$、$Div_{it}$和$Leverage_{it}$分别代表净厂房设备、股利和账面杠杆率。投资回归中的自变量包括滞后投资（$Inv_{i,t-1}$）和销售额加存货变动（$Q_{it}$）。股利回归中的自变量包括滞后股利（$Div_{i,t-1}$）和扣除优先股股利的净利润（$P_{it}$）。投资和股利方程中的所有变量均以每股为基础衡量。债务融资回归中的自变量包括滞后账面杠杆（$Leverage_{i,t-1}$）、滞后总资产的自然对数（$lnA_{i,t-1}$）以及滞后息税前利润除以总资产（$E_{i,t-1}/A_{i,t-1}$）。括号内的数字是系数的标准误。$^{*} p < 0.10$, $^{**} p < 0.05$, $^{***} p < 0.01$

IBM公司的财务决策总结如下。
首先，就投资决策而言，只有融资决策对投资支出水平有显著的负面影响。其次，就股利决策而言，投资和融资决策对股利支付均无显著影响。第三，就融资决策而言，只有投资决策对杠杆水平有显著的正面影响。最后，IBM公司的控制变量结果与强生公司的发现相似。总体而言，我们的发现支持IBM公司的投资和融资决策是同时做出的。也就是说，应在联立方程组框架内考虑投资与融资决策之间的相互作用。

## 表 22.4 3SLS回归结果：强生公司案例

| | 因变量 | | |
|---|---|---|---|
| | $Inv_{it}$ | $Div_{it}$ | $Leverage_{it}$ |
| $Div_{it}$ | $-0.9827^{***}$<br>(0.0931) | | -0.0035<br>(0.0103) |
| $Leverage_{it}$ | $8.1380^{***}$<br>(0.7077) | $0.9683^{***}$<br>(0.2466) | |
| $Inv_{it}$ | | $-0.0293^{***}$<br>(0.0079) | 0.0010<br>(0.0016) |
| $Inv_{i,t-1}$ | $0.0953^{***}$<br>(0.0168) | | |
| $Q_{it}$ | $0.2436^{***}$<br>(0.0053) | | |
| $Leverage_{i,t-1}$ | | | $0.8220^{***}$<br>(0.0518) |
| $lnA_{i,t-1}$ | | | $0.0097^{*}$<br>(0.0054) |
| $E_{i,t-1}/A_{i,t-1}$ | | | $-0.2657$<br>(0.1790) |
| $Div_{i,t-1}$ | | $0.6193^{***}$<br>(0.0408) | |
| $P_{it}$ | | $0.2080^{***}$<br>(0.0183) | |
| $Constant$ | $-2.5608^{***}$<br>(0.2906) | $-0.5792^{***}$<br>(0.1040) | 0.0360<br>(0.0406) |
| 观测值 | 54 | 54 | 54 |
| 调整后 R$^2$ | 0.9681 | 0.8980 | 0.8486 |

本表展示了投资、股利和债务融资联立方程组模型的3SLS回归结果：
$Inv_{it} = \alpha_{1i} + \alpha_{2i}Div_{it} + \alpha_{3i}Leverage_{it} + \alpha_{4i}Inv_{i,t-1} + \alpha_{5i}Q_{it} + \epsilon_{it}$,
$Div_{it} = \beta_{1i} + \beta_{2i}Inv_{it} + \beta_{3i}Leverage_{it} + \beta_{4i}Div_{i,t-1} + \beta_{5i}P_{it} + \eta_{it}$,
$Leverage_{it} = \gamma_{1i} + \gamma_{2i}Inv_{it} + \gamma_{3i}Div_{it} + \gamma_{4i}Leverage_{i,t-1} + \gamma_{5i}lnA_{i,t-1} + \gamma_{6i}(E_{i,t-1}/A_{i,t-1}) + \xi_{it}$。
三个内生变量是$Inv_{it}$、$Div_{it}$和$Leverage_{it}$，分别代表净厂房设备、股利和账面杠杆率。其他变量与表22.4相同。括号内的数字是系数的标准误。括号中的符号是回归中每个变量的预期符号。$^{*} p < 0.10$, $^{**} p < 0.05$, $^{***} p < 0.01$

## 表 22.5 GMM回归结果：强生公司案例

| | 因变量 | | |
| :--- | :--- | :--- | :--- |
| | $Inv_{it}$ | $Div_{it}$ | $Leverage_{it}$ |
| $Div_{it}$ | $-0.9014^{***}$ | | $-0.0045$ |
| | $(0.0693)$ | | $(0.0070)$ |
| $Leverage_{it}$ | $7.8582^{***}$ | $0.5768^{***}$ | |
| | $(0.4749)$ | $(0.1737)$ | |
| $Inv_{it}$ | | $-0.0461^{***}$ | $0.0016$ |
| | | $(0.0053)$ | $(0.0011)$ |
| $Inv_{i,t-1}$ | $0.0790^{***}$ | | |
| | $(0.0084)$ | | |
| $Q_{it}$ | $0.2456^{***}$ | | |
| | $(0.0041)$ | | |
| $Leverage_{i,t-1}$ | | | $0.7838^{***}$ |
| | | | $(0.0445)$ |
| $lnA_{i,t-1}$ | | | $0.0098^{*}$ |
| | | | $(0.0043)$ |
| $E_{i,t-1}/A_{i,t-1}$ | | | $-0.1738$ |
| | | | $(0.1219)$ |
| $Div_{i,t-1}$ | | $0.5280^{***}$ | |
| | | $(0.0478)$ | |
| $P_{it}$ | | $0.2585^{***}$ | |
| | | $(0.0210)$ | |
| $Constant$ | $-2.5196^{***}$ | $-0.4035^{***}$ | $0.0206$ |
| | $(0.1751)$ | $(0.0708)$ | $(0.0295)$ |
| 观测值 | 54 | 54 | 54 |
| 调整后 $R^2$ | 0.9693 | 0.8871 | 0.8491 |

本表展示了投资、股利和债务融资联立方程组模型的GMM回归结果：
$Inv_{it} = \alpha_{1i} + \alpha_{2i}Div_{it} + \alpha_{3i}Leverage_{it} + \alpha_{4i}Inv_{i,t-1} + \alpha_{5i}Q_{it} + \epsilon_{it}$,
$Div_{it} = \beta_{1i} + \beta_{2i}Inv_{it} + \beta_{3i}Leverage_{it} + \beta_{4i}Div_{i,t-1} + \beta_{5i}P_{it} + \eta_{it}$,
$Leverage_{it} = \gamma_{1i} + \gamma_{2i}Inv_{it} + \gamma_{3i}Div_{it} + \gamma_{4i}Leverage_{i,t-1} + \gamma_{5i}lnA_{i,t-1} + \gamma_{6i}(E_{i,t-1}/A_{i,t-1}) + \xi_{it}$,
三个内生变量是$Inv_{it}$、$Div_{it}$和$Leverage_{it}$，分别代表净厂房设备、股利和账面杠杆率。其他变量与表22.4相同。括号内的数字是系数的标准误。$^{*} p < 0.10$, $^{**} p < 0.05$, $^{***} p < 0.01$

## 表 22.6 2SLS回归结果：IBM公司案例

| | 因变量 | | |
| :--- | :--- | :--- | :--- |
| | $Inv_{it}$ | $Div_{it}$ | $Leverage_{it}$ |
| $Div_{it}$ | -0.2382 | | -0.0012 |
| | (0.3815) | | (0.0034) |
| $Leverage_{it}$ | -45.4795*** | 1.0228 | |
| | (5.6080) | (1.3274) | |
| $Inv_{it}$ | | 0.0149 | 0.0012 |
| | | (0.0214) | (0.0009) |
| $Inv_{i,t-1}$ | 0.2404*** | | |
| | (0.0684) | | |
| $Q_{it}$ | 0.2964*** | | |
| | (0.0366) | | |
| $Leverage_{i,t-1}$ | | | 0.9306*** |
| | | | (0.0640) |
| $lnA_{i,t-1}$ | | | 0.0284** |
| | | | (0.0112) |
| $E_{i,t-1}/A_{i,t-1}$ | | | -0.0224 |
| | | | (0.1599) |
| $Div_{i,t-1}$ | | 0.5499*** | |
| | | (0.0835) | |
| $P_{it}$ | | 0.1640*** | |
| | | (0.0309) | |
| 常数项 | 23.2712*** | -1.8168 | -0.2790* |
| | (4.2838) | (1.2531) | (0.1502) |
| 观测值 | 54 | 54 | 54 |
| 调整后 $R^2$ | 0.9221 | 0.7734 | 0.9759 |

本表展示了投资、股利和债务融资联立方程组模型的2SLS回归结果：
$Inv_{it} = \alpha_{1i} + \alpha_{2i}Div_{it} + \alpha_{3i}Leverage_{it} + \alpha_{4i}Inv_{i,t-1} + \alpha_{5i}Q_{it} + \epsilon_{it}$,
$Div_{it} = \beta_{1i} + \beta_{2i}Inv_{it} + \beta_{3i}Leverage_{it} + \beta_{4i}Div_{i,t-1} + \beta_{5i}P_{it} + \eta_{it}$,
$Leverage_{it} = \gamma_{1i} + \gamma_{2i}Inv_{it} + \gamma_{3i}Div_{it} + \gamma_{4i}Leverage_{i,t-1} + \gamma_{5i}lnA_{i,t-1} + \gamma_{6i}(E_{i,t-1}/A_{i,t-1}) + \xi_{it}$,
三个内生变量是$Inv_{it}$、$Div_{it}$和$Leverage_{it}$，分别代表净厂房设备、股利和账面杠杆率。投资回归中的自变量包括滞后投资（$Inv_{i,t-1}$）和销售额加存货变动（$Q_{it}$）。股利回归中的自变量包括滞后股利（$Div_{i,t-1}$）和扣除优先股股利的净利润（$P_{it}$）。投资和股利方程中的所有变量均以每股为基础衡量。债务融资回归中的自变量包括滞后账面杠杆（$Leverage_{i,t-1}$）、滞后总资产的自然对数（$lnA_{i,t-1}$）以及滞后息税前利润除以总资产（$E_{i,t-1}/A_{i,t-1}$）。括号内的数字是系数的标准误。* $p < 0.10$, ** $p < 0.05$, *** $p < 0.01$

## 表22.7 3SLS结果：IBM案例

| | 因变量 | | |
| :--- | :--- | :--- | :--- |
| | $Inv_{it}$ | $Div_{it}$ | $Leverage_{it}$ |
| $Div_{it}$ | -0.3028 (0.2107) | | -0.0015 (0.0018) |
| $Leverage_{it}$ | -42.5825*** (3.0531) | 0.8453 (0.7312) | |
| $Inv_{it}$ | | 0.0112 (0.0118) | 0.0012** (0.0005) |
| $Inv_{i,t-1}$ | 0.2958*** (0.0364) | | |
| $Q_{it}$ | 0.2809*** (0.0200) | | |
| $Leverage_{i,t-1}$ | | | 0.9285*** (0.0349) |
| $lnA_{i,t-1}$ | | | 0.0304*** (0.0061) |
| $E_{i,t-1}/A_{i,t-1}$ | | | -0.0012 (0.0872) |
| $Div_{i,t-1}$ | | 0.5713*** (0.0454) | |
| $P_{it}$ | | 0.1590*** (0.0163) | |
| 常数项 | 21.5511*** (2.3508) | -1.6140** (0.6898) | -0.3031*** (0.0819) |
| 观测值 | 54 | 54 | 54 |
| 调整后R² | 0.9190 | 0.7669 | 0.9753 |

本表展示了投资、股利与债务融资联立方程系统模型的3SLS回归结果：
$Inv_{it} = \alpha_{1i} + \alpha_{2i}Div_{it} + \alpha_{3i}Leverage_{it} + \alpha_{4i}Inv_{i,t-1} + \alpha_{5i}Q_{it} + \epsilon_{it}$,
$Div_{it} = \beta_{1i} + \beta_{2i}Inv_{it} + \beta_{3i}Leverage_{it} + \beta_{4i}Div_{i,t-1} + \beta_{5i}P_{it} + \eta_{it}$,
$Leverage_{it} = \gamma_{1i} + \gamma_{2i}Inv_{it} + \gamma_{3i}Div_{it} + \gamma_{4i}Leverage_{i,t-1} + \gamma_{5i}lnA_{i,t-1} + \gamma_{6i}(E_{i,t-1}/A_{i,t-1}) + \xi_{it}$.
三个内生变量分别是 $Inv_{it}$、$Div_{it}$ 和 $Leverage_{it}$，依次代表净厂房设备、股利和账面杠杆比率。其他变量与表22.4相同。括号内数字为系数的标准误。* p < 0.10, ** p < 0.05, *** p < 0.01

## 表22.8 GMM结果：IBM案例

| | 因变量 | | |
| :--- | :--- | :--- | :--- |
| | $Inv_{it}$ | $Div_{it}$ | $Leverage_{it}$ |
| $Div_{it}$ | -0.0309 (0.1634) | | -0.0017* (0.0010) |
| $Leverage_{it}$ | -35.8505*** (2.1937) | -0.9110** (0.3846) | |
| $Inv_{it}$ | | -0.0120 (0.0088) | 0.0016*** (0.0003) |
| $Inv_{i,t-1}$ | 0.4382*** (0.0300) | | |
| $Q_{it}$ | 0.2016*** (0.0160) | | |
| $Leverage_{i,t-1}$ | | | 0.9434*** (0.0299) |
| $lnA_{i,t-1}$ | | | 0.0437*** (0.0043) |
| $E_{i,t-1}/A_{i,t-1}$ | | | 0.1056 (0.0710) |
| $Div_{i,t-1}$ | | 0.8039*** (0.0520) | |
| $P_{it}$ | | 0.0921*** (0.0156) | |
| 常数项 | 19.9544*** (1.4990) | 0.3580 (0.4224) | -0.4845*** (0.0534) |
| 观测值 | 54 | 54 | 54 |
| 调整后R² | 0.9063 | 0.7013 | 0.9190 |

本表展示了投资、股利与债务融资联立方程系统模型的GMM回归结果：
$Inv_{it} = \alpha_{1i} + \alpha_{2i}Div_{it} + \alpha_{3i}Leverage_{it} + \alpha_{4i}Inv_{i,t-1} + \alpha_{5i}Q_{it} + \epsilon_{it}$,
$Div_{it} = \beta_{1i} + \beta_{2i}Inv_{it} + \beta_{3i}Leverage_{it} + \beta_{4i}Div_{i,t-1} + \beta_{5i}P_{it} + \eta_{it}$,
$Leverage_{it} = \gamma_{1i} + \gamma_{2i}Inv_{it} + \gamma_{3i}Div_{it} + \gamma_{4i}Leverage_{i,t-1} + \gamma_{5i}lnA_{i,t-1} + \gamma_{6i}(E_{i,t-1}/A_{i,t-1}) + \xi_{it}$.
三个内生变量分别是 $Inv_{it}$、$Div_{it}$ 和 $Leverage_{it}$，依次代表净厂房设备、股利和账面杠杆比率。其他变量与表22.4相同。括号内数字为系数的标准误。* p < 0.10, ** p < 0.05, *** p < 0.01

## 22.5 结论

在本章中，我们探讨了与联立方程系统相关的内生性问题，并介绍了2SLS、3SLS和GMM估计方法如何处理内生性问题。除了回顾联立方程在资本结构决策中的应用，我们还使用强生公司和IBM公司1966年至2019年的年度数据，通过运用2SLS、3SLS和GMM方法，考察了公司投资、杠杆和股利支付政策在一个联立方程系统中的相互关系。我们从2SLS、3SLS和GMM方法中得出的关于这三者之间关系的发现是相似的。总体而言，我们的研究表明，这三项公司决策是联合决定的，并且应在联立方程框架内考虑它们之间的相互作用。

## 附录22.1：强生公司与IBM数据

### 1.1 强生公司数据

| fyear | pstar | div | inv | q | debtratio | et | lna | debtratio_peer | invlag_1 | divlag_1 | debtratiolag | etlag | lnalag |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1966 | 8.6129 | 1.6441 | 18.7782 | 83.7590 | 0.2160 | 0.1696 | 5.7948 | 0.3105 | 16.3320 | 1.4456 | 0.2152 | 0.3146 | 5.7206 |
| 1967 | 3.2342 | 0.6139 | 7.0284 | 29.4397 | 0.2084 | 0.1613 | 5.9186 | 0.3180 | 18.7782 | 1.6441 | 0.2160 | 0.1696 | 5.7948 |
| 1968 | 3.7749 | 0.6481 | 7.5312 | 33.0988 | 0.2073 | 0.1841 | 6.0540 | 0.3494 | 7.0284 | 0.6139 | 0.2084 | 0.1613 | 5.9186 |
| 1969 | 4.3568 | 0.8413 | 8.4597 | 36.8895 | 0.1868 | 0.1904 | 6.1772 | 0.3560 | 7.5312 | 0.6481 | 0.2073 | 0.1841 | 6.0540 |
| 1970 | 2.0867 | 0.3387 | 4.2893 | 18.9954 | 0.2422 | 0.2109 | 6.5604 | 0.3635 | 8.4597 | 0.8413 | 0.1868 | 0.1904 | 6.1772 |
| 1971 | 2.4711 | 0.4285 | 4.8064 | 20.7572 | 0.2477 | 0.2102 | 6.7215 | 0.3929 | 4.2893 | 0.3387 | 0.2422 | 0.2109 | 6.5604 |
| 1972 | 2.8925 | 0.4455 | 5.3408 | 23.6784 | 0.2506 | 0.2131 | 6.8890 | 0.3952 | 4.8064 | 0.4285 | 0.2477 | 0.2102 | 6.7215 |
| 1973 | 3.4686 | 0.5194 | 6.3477 | 29.0629 | 0.2663 | 0.2168 | 7.0809 | 0.4191 | 5.3408 | 0.4455 | 0.2506 | 0.2131 | 6.8890 |
| 1974 | 3.8532 | 0.7233 | 8.0820 | 36.3433 | 0.2844 | 0.1850 | 7.2483 | 0.4631 | 6.3477 | 0.5194 | 0.2663 | 0.2168 | 7.0809 |
| 1975 | 4.3495 | 0.8475 | 9.1023 | 37.7274 | 0.2551 | 0.1934 | 7.3470 | 0.4280 | 8.0820 | 0.7233 | 0.2844 | 0.1850 | 7.2483 |
| 1976 | 4.8568 | 1.0473 | 9.7586 | 44.3202 | 0.2442 | 0.2033 | 7.4563 | 0.4482 | 9.1023 | 0.8475 | 0.2551 | 0.1934 | 7.3470 |
| 1977 | 5.7056 | 1.3976 | 11.1505 | 50.6008 | 0.2644 | 0.2040 | 7.6108 | 0.4793 | 9.7586 | 1.0473 | 0.2442 | 0.2033 | 7.4563 |
| 1978 | 6.7198 | 1.6827 | 13.1696 | 60.0825 | 0.2825 | 0.2076 | 7.7759 | 0.4906 | 11.1505 | 1.3976 | 0.2644 | 0.2040 | 7.6108 |
| 1979 | 7.7318 | 1.9964 | 15.4836 | 71.1573 | 0.3059 | 0.1960 | 7.9634 | 0.4719 | 13.1696 | 1.6827 | 0.2825 | 0.2076 | 7.7759 |
| 1980 | 8.7276 | 2.2151 | 18.7998 | 79.9422 | 0.3183 | 0.1843 | 8.1145 | 0.5060 | 15.4836 | 1.9964 | 0.3059 | 0.1960 | 7.9634 |
| 1981 | 3.3144 | 0.8478 | 7.1399 | 29.1363 | 0.3353 | 0.1877 | 8.2481 | 0.4093 | 18.7998 | 2.2151 | 0.3183 | 0.1843 | 8.1145 |
| 1982 | 3.6991 | 0.9644 | 8.3431 | 30.7638 | 0.3327 | 0.1658 | 8.3451 | 1.6483 | 7.1399 | 0.8478 | 0.3353 | 0.1877 | 8.2481 |
| 1983 | 3.6524 | 1.0694 | 8.7191 | 31.3993 | 0.3205 | 0.1666 | 8.4032 | 0.3971 | 8.3431 | 0.9644 | 0.3327 | 0.1658 | 8.3451 |
| 1984 | 4.0515 | 1.2027 | 9.4102 | 33.2396 | 0.3544 | 0.1642 | 8.4210 | 0.4385 | 8.7191 | 1.0694 | 0.3205 | 0.1666 | 8.4032 |
| 1985 | 4.7262 | 1.2753 | 10.0622 | 35.1705 | 0.3423 | 0.1649 | 8.5360 | 0.5177 | 9.4102 | 1.2027 | 0.3544 | 0.1642 | 8.4210 |
| 1986 | 3.4984 | 1.4157 | 11.0865 | 40.8348 | 0.5194 | 0.1674 | 8.6787 | 0.4621 | 10.0622 | 1.2753 | 0.3423 | 0.1649 | 8.5360 |
| 1987 | 6.6591 | 1.6154 | 13.0741 | 47.4532 | 0.4676 | 0.1847 | 8.7866 | 0.4540 | 11.0865 | 1.4157 | 0.5194 | 0.1674 | 8.6787 |
| 1988 | 7.8722 | 1.9636 | 14.9698 | 54.6912 | 0.5079 | 0.1972 | 8.8705 | 0.5207 | 13.0741 | 1.6154 | 0.4676 | 0.1847 | 8.7866 |
| 1989 | 4.3236 | 1.1199 | 8.5452 | 29.5358 | 0.4762 | 0.2097 | 8.9770 | 0.5143 | 14.9698 | 1.9636 | 0.5079 | 0.1972 | 8.8705 |
| 1990 | 4.6536 | 1.3090 | 9.7485 | 34.2925 | 0.4845 | 0.2096 | 9.1597 | 0.5147 | 8.5452 | 1.1199 | 0.4762 | 0.2097 | 8.9770 |
| 1991 | 5.6999 | 1.5398 | 11.0065 | 37.8370 | 0.4649 | 0.2058 | 9.2604 | 0.5172 | 9.7485 | 1.3090 | 0.4845 | 0.2096 | 9.1597 |
| 1992 | 3.2408 | 0.8956 | 6.2786 | 21.0453 | 0.5649 | 0.1916 | 9.3829 | 0.3546 | 11.0065 | 1.5398 | 0.4649 | 0.2058 | 9.2604 |
| 1993 | 3.6393 | 1.0249 | 6.8525 | 21.9493 | 0.5452 | 0.1956 | 9.4126 | 0.3472 | 6.2786 | 0.8956 | 0.5649 | 0.1916 | 9.3829 |
| 1994 | 4.2457 | 1.1306 | 7.6360 | 25.1598 | 0.5454 | 0.1792 | 9.6594 | 0.8785 | 6.8525 | 1.0249 | 0.5452 | 0.1956 | 9.4126 |
| 1995 | 5.0334 | 1.2769 | 8.0225 | 29.2691 | 0.4939 | 0.1964 | 9.7910 | 1.5659 | 7.6360 | 1.1306 | 0.5454 | 0.1792 | 9.6594 |
| 1996 | 2.9239 | 0.7310 | 4.2410 | 16.3919 | 0.4585 | 0.2150 | 9.9040 | 0.5254 | 8.0225 | 1.2769 | 0.4939 | 0.1964 | 9.7910 |## 1.2 IBM数据

| fyear | pstar | div | inv | q | debratio | et | lna | debratio_peer | invlag_1 | divlag_1 | debratiolag | debratiolag_peer | etlag | lnalag |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1997 | 3.2487 | 0.8453 | 4.3193 | 16.8362 | 0.4239 | 0.2154 | 9.9736 | 0.5929 | 4.2410 | 0.7310 | 0.4585 | 0.5254 | 0.2150 | 9.9040 |
| 1998 | 3.2030 | 0.9709 | 4.6427 | 17.8520 | 0.4815 | 0.1925 | 10.1739 | 0.5440 | 4.3193 | 0.8453 | 0.4239 | 0.5929 | 0.2154 | 9.9736 |
| 1999 | 4.0376 | 1.0643 | 4.8349 | 19.9420 | 0.4441 | 0.2032 | 10.2807 | 0.40815 | 4.6427 | 0.9709 | 0.4815 | 0.5440 | 0.1925 | 10.1739 |
| 2000 | 4.5401 | 1.2395 | 5.0117 | 20.7673 | 0.3995 | 0.2068 | 10.3520 | 4.3154 | 4.8349 | 1.0643 | 0.4441 | 0.40815 | 0.2032 | 10.2807 |
| 2001 | 2.3868 | 0.6718 | 2.5331 | 10.8801 | 0.3704 | 0.2049 | 10.5581 | 3.5906 | 5.0117 | 1.2395 | 0.3995 | 4.3154 | 0.2068 | 10.3520 |
| 2002 | 2.7824 | 0.8021 | 2.9343 | 12.3333 | 0.4404 | 0.2386 | 10.6104 | 3.7052 | 2.5331 | 0.6718 | 0.3704 | 3.5906 | 0.2049 | 10.5581 |
| 2003 | 3.0546 | 0.9252 | 3.3174 | 14.2006 | 0.4433 | 0.2252 | 10.7844 | 2.0155 | 2.9343 | 0.8021 | 0.4404 | 3.7052 | 0.2386 | 10.6104 |
| 2004 | 3.5789 | 1.0942 | 3.5126 | 15.9891 | 0.4033 | 0.2413 | 10.8840 | 2.2194 | 3.3174 | 0.9252 | 0.4433 | 2.0155 | 0.2252 | 10.7844 |
| 2005 | 4.2038 | 1.2752 | 3.6410 | 17.0279 | 0.3473 | 0.2291 | 10.9686 | 2.4548 | 3.5126 | 1.0942 | 0.4033 | 2.2194 | 0.2413 | 10.8840 |
| 2006 | 4.5727 | 1.4748 | 4.5085 | 18.7071 | 0.4427 | 0.1925 | 11.1642 | 0.5554 | 3.6410 | 1.2752 | 0.3473 | 2.4548 | 0.2291 | 10.9686 |
| 2007 | 4.7014 | 1.6442 | 4.9943 | 21.5673 | 0.4649 | 0.1872 | 11.3016 | 0.5565 | 4.5085 | 1.4748 | 0.4427 | 0.5554 | 0.1925 | 11.1642 |
| 2008 | 5.6988 | 1.8143 | 5.1875 | 22.9992 | 0.4994 | 0.1904 | 11.3494 | 1.2258 | 4.9943 | 1.6442 | 0.4649 | 0.5565 | 0.1872 | 11.3016 |
| 2009 | 5.4605 | 1.9341 | 5.3585 | 22.5192 | 0.4657 | 0.1772 | 11.4583 | 1.5623 | 5.1875 | 1.8143 | 0.4994 | 1.2258 | 0.1904 | 11.3494 |
| 2010 | 5.9432 | 2.1197 | 5.3150 | 22.5649 | 0.4502 | 0.1606 | 11.5416 | 1.2891 | 5.3585 | 1.9341 | 0.4657 | 1.5623 | 0.1772 | 11.4583 |
| 2011 | 4.7094 | 2.2596 | 5.4101 | 24.2027 | 0.4977 | 0.1430 | 11.6408 | 1.3479 | 5.3150 | 2.1197 | 0.4502 | 1.2891 | 0.1606 | 11.5416 |
| 2012 | 5.2255 | 2.3804 | 5.7934 | 24.6299 | 0.4658 | 0.1413 | 11.7064 | 2.5761 | 5.4101 | 2.2596 | 0.4977 | 1.3479 | 0.1430 | 11.6408 |
| 2013 | 6.3585 | 2.5831 | 5.9242 | 25.4181 | 0.4419 | 0.1429 | 11.7957 | 1.9465 | 5.7934 | 2.3804 | 0.4658 | 2.5761 | 0.1413 | 11.7064 |
| 2014 | 7.2642 | 2.7910 | 5.7940 | 26.8168 | 0.4680 | 0.1629 | 11.7839 | 0.8565 | 5.9242 | 2.5831 | 0.4419 | 1.9465 | 0.1429 | 11.7957 |
| 2015 | 6.9524 | 2.9664 | 5.7728 | 25.3862 | 0.4667 | 0.1377 | 11.8012 | 1.1927 | 5.7940 | 2.7910 | 0.4680 | 0.8565 | 0.1629 | 11.7839 |
| 2016 | 7.4982 | 3.1853 | 5.8792 | 26.5955 | 0.5013 | 0.1502 | 11.8580 | 0.6180 | 5.7728 | 2.9664 | 0.4667 | 1.1927 | 0.1377 | 11.8012 |
| 2017 | 2.5879 | 3.3338 | 6.3392 | 28.7308 | 0.6176 | 0.1262 | 11.9659 | 0.9751 | 5.8792 | 3.1853 | 0.5013 | 0.6180 | 0.1502 | 11.8580 |
| 2018 | 8.3483 | 3.5661 | 6.3985 | 30.5804 | 0.6093 | 0.1398 | 11.9379 | 0.5902 | 6.3392 | 3.3338 | 0.6176 | 0.9751 | 0.1262 | 11.9659 |
| 2019 | 8.4057 | 3.7671 | 7.0712 | 31.3314 | 0.6230 | 0.1339 | 11.9686 | 0.5648 | 6.3985 | 3.5661 | 0.6093 | 0.5902 | 0.1398 | 11.9379 |

## 附录 22.2：R语言在估计联立方程组参数中的应用

| fyear | pstar | div | inv | q | debratio | et | lna | debratio_peer | invlag_1 | divlag_1 | debratiolag | debratiolag_peer | etlag | lnalag |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1966 | 8.5221 | 4.5439 | 16.2576 | 71.1472 | 0.3244 | 0.2413 | 9.4662 | 0.4644 | 14.5714 | 5.2414 | 0.3455 | 0.4282 | 0.3119 | 9.4404 |
| 1967 | 8.1448 | 3.7954 | 16.8217 | 70.4698 | 0.3022 | 0.2185 | 9.4935 | 0.4608 | 16.2576 | 4.5439 | 0.3244 | 0.4644 | 0.2413 | 9.4662 |
| 1968 | 8.5660 | 4.2949 | 17.1392 | 80.3665 | 0.3036 | 0.2423 | 9.5475 | 0.4619 | 16.8217 | 3.7954 | 0.3022 | 0.4608 | 0.2185 | 9.4935 |
| 1969 | 11.7416 | 4.2953 | 19.7534 | 86.1986 | 0.3099 | 0.2227 | 9.6037 | 0.4726 | 17.1392 | 4.2949 | 0.3036 | 0.4619 | 0.2423 | 9.5475 |
| 1970 | 7.3457 | 3.3945 | 22.3586 | 66.7942 | 0.3048 | 0.0459 | 9.5592 | 0.4816 | 19.7534 | 4.2953 | 0.3099 | 0.4726 | 0.2227 | 9.6037 |
| 1971 | 12.9961 | 3.3975 | 21.6745 | 98.3157 | 0.4077 | 0.2004 | 9.8115 | 0.4876 | 22.3586 | 3.3945 | 0.3048 | 0.4816 | 0.0459 | 9.5592 |
| 1972 | 13.7900 | 4.4525 | 21.6790 | 107.1750 | 0.3607 | 0.2215 | 9.8132 | 0.4931 | 21.6745 | 3.3975 | 0.4077 | 0.4876 | 0.2004 | 9.8115 |
| 1973 | 15.3130 | 5.2543 | 21.8781 | 128.7056 | 0.3809 | 0.2099 | 9.9182 | 0.5305 | 21.6790 | 4.4525 | 0.3607 | 0.4931 | 0.2215 | 9.8132 |
| 1974 | 9.2478 | 3.3985 | 24.5583 | 114.4483 | 0.3878 | 0.0760 | 9.9266 | 0.5541 | 21.8781 | 5.2543 | 0.3809 | 0.5305 | 0.2099 | 9.9182 |
| 1975 | 11.6256 | 2.4013 | 24.7175 | 122.1282 | 0.3961 | 0.1100 | 9.9834 | 0.5242 | 24.5583 | 3.3985 | 0.3878 | 0.5541 | 0.0760 | 9.9266 |
| 1976 | 17.9336 | 5.5570 | 24.3210 | 167.0687 | 0.4115 | 0.2051 | 10.1041 | 0.5306 | 24.7175 | 2.4013 | 0.3961 | 0.5242 | 0.1100 | 9.9834 |
| 1977 | 20.0019 | 6.8103 | 28.7248 | 195.4323 | 0.4086 | 0.2244 | 10.1909 | 0.5301 | 24.3210 | 5.5570 | 0.4115 | 0.5306 | 0.2051 | 10.1041 |
| 1978 | 22.9187 | 6.0032 | 23.6705 | 223.0148 | 0.4258 | 0.2119 | 10.3287 | 0.5379 | 28.7248 | 6.8103 | 0.4086 | 0.5301 | 0.2244 | 10.1909 |
| 1979 | 21.0012 | 5.2539 | 40.2199 | 230.8880 | 0.4047 | 0.1448 | 10.3802 | 0.5441 | 23.6705 | 6.0032 | 0.4258 | 0.5379 | 0.2119 | 10.3287 |
| 1980 | 11.4936 | 2.9093 | 50.6284 | 192.1633 | 0.4848 | -0.0343 | 10.4511 | 0.5594 | 40.2199 | 5.2539 | 0.4047 | 0.5441 | 0.1448 | 10.3802 |
| 1981 | 15.5674 | 2.3634 | 66.0044 | 206.4705 | 0.5455 | 0.0101 | 10.5711 | 0.5103 | 50.6284 | 2.9093 | 0.4848 | 0.5594 | -0.0343 | 10.4511 |
| 1982 | 17.6421 | 2.3649 | 69.0837 | 189.1997 | 0.5583 | 0.0232 | 10.6310 | 0.4923 | 66.0044 | 2.3634 | 0.5455 | 0.5103 | 0.0101 | 10.5711 |
| 1983 | 28.0638 | 2.7925 | 60.8639 | 238.2435 | 0.5455 | 0.1205 | 10.7297 | 0.5152 | 69.0837 | 2.3649 | 0.5583 | 0.4923 | 0.0232 | 10.6310 |
| 1984 | 30.0178 | 4.7903 | 61.5003 | 268.2601 | 0.5356 | 0.0901 | 10.8618 | 0.5033 | 60.8639 | 2.7925 | 0.5455 | 0.5152 | 0.1205 | 10.7297 |
| 1985 | 32.2438 | 5.0766 | 77.9633 | 307.6458 | 0.5375 | 0.0660 | 11.0640 | 0.5969 | 61.5003 | 4.7903 | 0.5356 | 0.5033 | 0.0901 | 10.8618 |
| 1986 | 30.0407 | 5.2097 | 95.7772 | 320.9095 | 0.5774 | 0.0374 | 11.1926 | 0.6127 | 77.9633 | 5.0766 | 0.5375 | 0.5969 | 0.0660 | 11.0640 |
| 1987 | 31.0784 | 5.3279 | 103.1967 | 330.0916 | 0.6199 | 0.0294 | 11.3785 | 0.5799 | 95.7772 | 5.2097 | 0.5774 | 0.6127 | 0.0374 | 11.1926 |
| 1988 | 38.1362 | 5.3237 | 120.5252 | 404.2870 | 0.7826 | 0.0744 | 12.0080 | 0.6298 | 103.1967 | 5.3279 | 0.6199 | 0.5799 | 0.0294 | 11.3785 |
| 1989 | 18.7529 | 3.1863 | 64.5974 | 206.4430 | 0.7886 | 0.0766 | 12.0628 | 0.6199 | 120.5252 | 5.3237 | 0.7826 | 0.6298 | 0.0744 | 12.0080 |
| 1990 | 8.8140 | 3.1713 | 69.3982 | 206.2301 | 0.8216 | 0.0472 | 12.1020 | 0.6483 | 64.5974 | 3.1863 | 0.7886 | 0.6199 | 0.0766 | 12.0628 |
| 1991 | 4.5951 | 1.7718 | 72.4874 | 197.6762 | 0.8447 | 0.0236 | 12.1245 | 1.2313 | 69.3982 | 3.1713 | 0.8216 | 0.6483 | 0.0472 | 12.1020 |
| 1992 | 8.5340 | 1.5206 | 66.1788 | 183.9771 | 0.9634 | 0.0221 | 12.1601 | 2.2858 | 72.4874 | 1.7718 | 0.8447 | 1.2313 | 0.0236 | 12.1245 |
| 1993 | 16.0407 | 1.0097 | 65.7128 | 187.3181 | 0.9679 | 0.0405 | 12.1453 | 0.5685 | 66.1788 | 1.5206 | 0.9634 | 2.2858 | 0.0221 | 12.1601 |
| 1994 | 20.3661 | 1.0489 | 72.7017 | 203.5847 | 0.9332 | 0.0581 | 12.1990 | 0.5353 | 65.7128 | 1.0097 | 0.9679 | 0.5685 | 0.0405 | 12.1453 |
| 1995 | 24.5531 | 1.4840 | 86.9076 | 221.7449 | 0.8925 | 0.0612 | 12.2882 | 0.5368 | 72.7017 | 1.0489 | 0.9332 | 0.5353 | 0.0581 | 12.1990 |
| 1996 | 21.8776 | 2.0222 | 89.3659 | 208.8503 | 0.8946 | 0.0382 | 12.3111 | 0.5786 | 86.9076 | 1.4840 | 0.8925 | 0.5368 | 0.0612 | 12.2882 |
| 1997 | 27.2202 | 2.3361 | 97.8707 | 243.8843 | 0.9203 | 0.0519 | 12.3410 | 0.7819 | 89.3659 | 2.0222 | 0.8946 | 0.5786 | 0.0382 | 12.3111 |
| 1998 | 22.8623 | 2.1191 | 109.1803 | 242.1635 | 0.9392 | 0.0369 | 12.4583 | 1.1206 | 97.8707 | 2.3361 | 0.9203 | 0.7819 | 0.0519 | 12.3410 |
| 1999 | 28.7838 | 2.2069 | 122.8843 | 288.6657 | 0.9227 | 0.0562 | 12.5235 | 0.6431 | 109.1803 | 2.1191 | 0.9392 | 1.1206 | 0.0369 | 12.4583 |
| 2000 | 32.4783 | 2.3605 | 142.0021 | 330.0820 | 0.8981 | 0.0464 | 12.6218 | 0.6408 | 122.8843 | 2.2069 | 0.9227 | 0.6431 | 0.0562 | 12.5235 |
| 2001 | 24.1037 | 2.1483 | 131.9002 | 319.9569 | 0.9369 | 0.0253 | 12.6884 | 0.7494 | 142.0021 | 2.3605 | 0.8981 | 0.6408 | 0.0464 | 12.6218 |
| 2002 | 26.1559 | 2.0840 | 129.8675 | 336.3791 | 0.9794 | 0.0195 | 12.8234 | 0.7190 | 131.9002 | 2.1483 | 0.9369 | 0.7494 | 0.0253 | 12.6884 |
| 2003 | 29.9645 | 1.9947 | 129.1713 | 334.5991 | 0.9430 | 0.0233 | 13.0137 | 0.6427 | 129.8675 | 2.0840 | 0.9794 | 0.7190 | 0.0195 | 12.8234 |
| 2004 | 30.0036 | 1.9978 | 132.8610 | 340.4939 | 0.9422 | 0.0252 | 13.0814 | 0.6392 | 129.1713 | 1.9947 | 0.9430 | 0.6427 | 0.0233 | 13.0137 |
| 2005 | 9.3914 | 2.0052 | 138.6357 | 343.4957 | 0.9672 | -0.0075 | 13.0733 | 0.6263 | 132.8610 | 1.9978 | 0.9422 | 0.6392 | 0.0252 | 13.0814 |
| 2006 | 15.8608 | 0.9953 | 105.8250 | 327.1360 | 1.0228 | 0.0726 | 12.1345 | 0.6057 | 138.6357 | 2.0052 | 0.9672 | 0.6263 | -0.0075 | 13.0733 |
| 2007 | -59.6828 | 1.0017 | 87.8513 | 321.7686 | 1.2383 | -0.0023 | 11.9109 | 0.6066 | 105.8250 | 0.9953 | 1.0228 | 0.6057 | 0.0726 | 12.1345 |
| 2008 | -34.2827 | 0.4636 | 68.5965 | 240.9273 | 1.9373 | -0.1316 | 11.4191 | 0.7057 | 87.8513 | 1.0017 | 1.2383 | 0.6066 | -0.0023 | 11.9109 |
| 2009 | 224.9040 | 0.0000 | 37.3800 | 203.3080 | 0.7876 | -0.0895 | 11.8226 | 0.6845 | 68.5965 | 0.4636 | 1.9373 | 0.7057 | -0.1316 | 11.4191 |
| 2010 | 7.5426 | 0.0000 | 12.8222 | 97.1316 | 0.7325 | 0.0429 | 11.8415 | 0.6697 | 37.3800 | 0.0000 | 0.7876 | 0.6845 | -0.0895 | 11.8226 |
| 2011 | 9.0923 | 0.0000 | 15.1733 | 97.4451 | 0.7304 | 0.0492 | 11.8818 | 0.6128 | 12.8222 | 0.0000 | 0.7325 | 0.6697 | 0.0429 | 11.8415 |
| 2012 | 8.2093 | 0.0000 | 18.9150 | 111.7161 | 0.7524 | 0.0037 | 11.9145 | 0.6016 | 15.1733 | 0.0000 | 0.7304 | 0.6128 | 0.0492 | 11.8818 |
| 2013 | 6.4520 | 0.0000 | 19.5000 | 103.1680 | 0.7405 | 0.0403 | 12.0218 | 0.6003 | 18.9150 | 0.0000 | 0.7524 | 0.6016 | 0.0037 | 11.9145 |
| 2014 | 5.6513 | 1.2050 | 21.7519 | 97.2075 | 0.7973 | 0.0353 | 12.0877 | 0.6259 | 19.5000 | 0.0000 | 0.7405 | 0.6003 | 0.0403 | 12.0218 |
| 2015 | 11.2707 | 1.4493 | 34.2673 | 101.6520 | 0.7927 | 0.0504 | 12.1783 | 0.6661 | 21.7519 | 1.2050 | 0.7973 | 0.6259 | 0.0353 | 12.0877 |
| 2016 | 13.0247 | 1.5580 | 46.8973 | 110.9360 | 0.8012 | 0.0539 | 12.3090 | 0.6344 | 34.2673 | 1.4493 | 0.7927 | 0.6661 | 0.0504 | 12.1783 |
| 2017 | 8.7964 | 1.5821 | 56.5250 | 101.7593 | 0.8296 | 0.0619 | 12.2666 | 0.6303 | 46.8973 | 1.5580 | 0.8012 | 0.6344 | 0.0539 | 12.3090 |
| 2018 | 15.1614 | 1.5314 | 58.7979 | 104.4300 | 0.8118 | 0.0323 | 12.3342 | 0.6618 | 56.5250 | 1.5821 | 0.8296 | 0.6303 | 0.0619 | 12.2666 |
| 2019 | 13.9421 | 1.5464 | 58.5036 | 98.4422 | 0.7985 | 0.0260 | 12.3373 | 0.6853 | 58.7979 | 1.5314 | 0.8118 | 0.6618 | 0.0323 | 12.3342 |

在本附录中，我们展示了如何通过R语言应用2SLS、3SLS和GMM技术来估计联立方程组参数的流程。本章的结构方程构建如下：

```
$$Inv_{it} = \alpha_1 + \alpha_2 Div_{it} + \alpha_3 Debt_{it} + \alpha_4 Inv_{i,t-1} + \alpha_5 Q_{it} + \epsilon_{it}$$
$$Div_{it} = \beta_1 + \beta_2 Inv_{it} + \beta_3 Debt_{it} + \beta_4 Div_{i,t-1} + \beta_5 P_{it} + \eta_{it}$$
$$Debt_{it} = \gamma_1 + \gamma_2 Inv_{it} + \gamma_3 Div_{it} + \gamma_4 Debt_{i,t-1} + \gamma_5 \ln(A_{i,t-1}) + \gamma_6 (E_{i,t-1}/A_{i,t-1}) + \xi_{it}$$
```

三个内生变量是公司 $i$ 在年份 $t$ 的投资 ($Inv_{it}$)、股利 ($Div_{it}$) 和债务融资 ($Leverage_{it}$)。除了这三项政策的滞后项外，我们分别将销售额加上存货变动 ($Q_{it}$) 以及净利润减去优先股股利 ($P_{it}$) 纳入投资和股利决策。此外，我们还加入了滞后总资产的自然对数 ($\ln A_{i,t-1}$) 和息税前利润除以总资产的滞后项 ($E_{i,t-1}/A_{i,t-1}$) 作为杠杆的决定因素。基于附录A中展示的强生公司和IBM公司从1966年到2019年的年度数据，以下提供了在联立方程系统中估计公司投资、杠杆和股利支付政策之间相互关系的流程。

首先，我们将数据加载到R环境中，并应用两阶段最小二乘法（2SLS）来估计这个联立方程系统的参数。在此，我们使用该系统中的所有外生变量（$Inv_{i,t-1}$、$Q_t$、$Div_{i,t-1}$、$P_t$、$Debt_{i,t-1}$、$\ln(A_{i,t-1})$、$E_{i,t-1}/A_{i,t-1}$）作为工具变量，以获得每个内生变量的预测值。通过使用R语言中的`ivreg`包，我们得到以下程序代码。

```r
Data <- read.csv(file="IBM.csv")
library(ivreg)

# Investment policy

INVEq <- ivreg(inv ~ div + debtratio + invlag_1 + q |
               invlag_1 + q + divlag_1 + pstar + debtratio-
               lag_1 + lnalag + etlag, data=Data)
summary(INVEq)

# Dividend policy

DIVEq <- ivreg(div ~ debtratio + inv + di-
               vlag_1 + pstar |
               invlag_1 + q + divlag_1 + pstar + debtratio-
               lag_1 + lnalag + etlag, data=Data)

summary(DIVEq)

# Financing policy

FINEq <- ivreg(debtratio ~ inv + div + debtratio-
               lag_1 + lnalag + etlag |
               invlag_1 + q + divlag_1 + pstar + debtratio-
               lag_1 + lnalag + etlag, data=Data)
summary(FINEq)
```

接下来，我们介绍如何通过R语言中的`gmm`包，应用三阶段最小二乘法（3SLS）和广义矩估计（GMM）方法来估计这个联立方程系统的参数。我们首先需要指定一个关于投资政策、融资政策和股利政策的联立方程系统，以及该系统中使用的工具变量。

```r
# Specify the simultaneous-equation system

EqInv <- inv ~ div + debtratio + invlag_1 + q
EqDiv <- div ~ debtratio + inv + divlag_1 + pstar
EqFin <- debtratio ~ inv + div + debtratiolag_1 + lnalag
+ etlag

EqSystem <- list(Investment = EqInv, Dividend = EqDiv,
                 Financing = EqFin)

# Specify the instruments

Insts <- list( ~ invlag_1 + q + divlag_1 + pstar + deb-
               tratiolag_1 + lnalag + etlag)
```

在指定了联立方程系统及其工具变量之后，我们接着介绍如何在R语言中应用3SLS方法来估计这个联立方程系统的参数。通过使用`gmm`包中的`threeSLS`函数，我们得到以下程序。

```r
library(gmm)

# 3SLS method

threeSLS.fit <- threeSLS(EqSystem, Insts, data=Data)
summary( threeSLS.fit )
```

最后，我们应用GMM方法来估计这个联立方程系统的参数。通过使用`gmm`包中的`sysGmm`函数，我们得到以下程序。

```r
# GMM method

GMM.fit <- sysGmm(EqSystem, Insts, data=Data)
summary(GMM.fit)
```

值得注意的是，`gmm`包中的默认结果列表并未提供R平方和调整后R平方统计量。R语言允许用户定义自己的函数和过程来计算所需的统计量。下面我们展示如何在`gmm`包中定义一个`R_square`函数，以计算R平方和调整后R平方统计量。

```r
# Define a function to calculate R-squared and adjusted
# R-squared statistics

R_square <- function(Model, i){
  TrueY = Model$fitted.values[[i]]+Model$residuals
  [[i]]
  PredY = Model$fitted.values[[i]]
  R2 = cor(TrueY, PredY)^2
  Obs = length(Model$fitted.values[[i]])
  ParaNum = length(Model$coefficients[[i]])
  adj_R2 = 1-((1-R2)*(Obs -1)/(Obs - ParaNum -1))
  return(list(R2,adj_R2))
}
```

例如，在拟合一个3SLS模型并将结果保存在`threeSLS.fit`中之后，我们可以调用`R_square`函数来计算R平方和调整后R平方统计量，如下所示。

```r
R_square(threeSLS.fit,1) # 1st equation: Investment policy
R_square(threeSLS.fit,2) # 2nd equation: Dividend policy
R_square(threeSLS.fit,3) # 3rd equation: Financing policy
```

类似地，通过将`R_square`函数应用于GMM估计结果，我们得到以下程序。

```r
R_square(GMM.fit.fit,1) # Investment equation
R_square(GMM.fit.fit,2) # Dividend equation
R_square(GMM.fit.fit,3) # Financing equation
```

## 参考文献

- Aggarwal R, Kyaw NA (2010) 资本结构、股利政策与跨国性：
- Berger AN, Bonaccorsi di Patti E (2006) 资本结构与公司绩效：检验代理理论的新方法及其在银行业的应用。J Bank Financ 30:1065–1102
- Bhagat S, Black BS (2002) 董事会独立性与长期公司绩效之间缺乏相关性。J Corp Law 27:231–273
- Billett MT, Xue H (2007) 公开市场股票回购的收购威慑效应。J Financ 62:1827–1850
- Billett MT, King THD, Mauer DC (2007) 增长机会与杠杆、债务期限和契约的选择。J Financ 62:697–730
- Boone AL, Field LC, Karpoff JM, Raheja CG (2007) 公司董事会规模和构成的决定因素：一项实证分析。J Financ Econ 85:66–101
- Bound J, Jaeger D, Baker R (1995) 当工具变量与内生解释变量之间的相关性较弱时，工具变量估计存在的问题。J Am Stat Assoc 90:443–450
- Chen CR, Lee CF (2010) 联立方程在金融研究中的应用。见：Lee CF 等 (编) 量化金融与风险管理手册。Springer, Berlin, pp 1301–1306.
- Demsetz H, Villalonga B (2001) 所有权结构与公司绩效。J Corp Financ 7:209–233
- Dhrymes PJ, Kurz M (1967) 公司的投资、股利和外部融资行为。见：Ferber R (编) 投资行为的决定因素。NBER, pp 427–486
- Fama EF (1974) 公司股利与投资决策之间的经验关系。Am Econ Rev 64:304–318
- Fama EF, French KR (2002) 检验关于股利和债务的权衡理论与啄食顺序理论预测。Rev Financ Stud 15:1–33
- Ferreira MA, Matos P (2008) 投资者资金的色彩：机构投资者在全球的角色。J Financ Econ 88:499–533
- Fich EM, Shivdasani A (2007) 财务欺诈、董事声誉与股东财富。J Financ Econ 86:306–336
- Flannery MJ, Rangan KP (2006) 向目标资本结构的部分调整。J Financ Econ 79:469–506
- Frank MZ, Goyal VK (2009) 资本结构决策：哪些因素可靠地重要？Financ Manag 38:1–37
- Froot KA, Scharfstein DS, Stein JC (1993) 风险管理：协调公司投资与融资政策。J Financ 48:1629–1658
- Grabowski HG, Mueller DC (1972) 公司支出的经理与股东福利模型。Rev Econ Stat 54:9–24
- Greene WH (2011) 计量经济学分析，第7版。Prentice Hall, New Jersey
- Gugler K (2003) 公司治理、股利支付政策以及股利、研发与资本投资之间的相互关系。J Bank Financ 27:1297–1321
- Hahn J, Hausman J (2005) 使用有效和无效工具变量的工具变量估计。工作论文。
- Hansen LP (1982) 广义矩估计量的大样本性质。Econometrica 50:1029–1054
- Harford J, Klasa S, Maxwell WF (2014) 再融资风险与现金持有。J Financ 69:975–1012
- Harvey CR, Lins KV, Roper AH (2004) 当预期代理成本极高时资本结构的影响。J Financ Econ 74:3–30
- Higgins RC (1972) 公司股利节约决策。J Financ Quant Anal 7:1527–1541
- Intriligator MD, Bodkin RG, Hsiao C (1996) 计量经济学模型、技术与应用，第2版。Prentice Hall, New Jersey
- John K, Nachman DC (1985) 风险债务、投资激励与序贯均衡中的声誉。J Financ 40:863–878
- Johnston J, DiNardo J (1997) 计量经济学方法。McGraw-Hill, New York
- Lee CF, Chen HY, Lee J (2019) 金融计量经济学、数学与统计学。Springer.
- Lee CF, Liang WL, Lin FL, Yang Y (2016) 联立方程在金融研究中的应用：方法与实证结果。Rev Quant Finan Acc, 47: 943–971
- Lee, CF, Lee J (2020) 金融计量经济学、数学、统计学与机器学习手册。World Scientific, Singapore
- Lee CF, Chen HY, Lee J (2019) 金融计量经济学、数学与统计学。Springer.
- Lee CF, Lin FL (2020) 测量误差对股利与投资决策联立方程估计的影响。金融计量经济学、数学、统计学与机器学习手册（第四卷），第116章，4001–4023。World Scientific, Singapore
- Loderer C, Martin K (1997) 高管持股与绩效追踪微弱痕迹。J Financ Econ 45:223–255
- MacKay P, Phillips GM (2005) 行业如何影响公司财务结构？Rev Financ Stud 18:1433–1466
- McCabe GM (1979) 投资与融资之间的经验关系：新视角。J Financ Quant Anal 14:119–135
- McDonald JG, Jacquillat B, Nussenbaum M (1975) 股利、投资与融资决策：法国公司的经验证据。J Financ Quant Anal 10:741–755
- Morgan IG, Saint-Pierre J (1978) 加拿大公司的股利与投资决策。Can J Econ 11:20–37
- Peterson PP, Benesh GA (1983) 投资与融资决策之间经验关系的再检验。J Financ Quant Anal 18:439–453
- Prevost AK, Rao RP, Hossain M (2002) 新西兰董事会构成的决定因素：一种联立方程方法。J Empir Financ 9:373–397

Ruland W, and Zhou P (2005) 债务、多元化与估值。Rev Quant Financ Acc 25:277–291

Sargan JD (1958) 使用工具变量估计经济关系。Econometrica 26:393–415

Sargan JD (1959) 使用工具变量估计具有自相关残差的关系。J R Stat Soc B 21:91–105

Staiger D, Stock JH (1997) 弱工具变量下的工具变量回归。Econom 65:557–586

Stock JH, Yogo M (2005) 线性IV回归中弱工具变量的检验。见：Andrews DWK (编) 计量经济学模型的识别与推断。剑桥大学出版社，纽约，第80–108页

Stock JH, Wright JH, Yogo M (2002) 广义矩方法中弱工具变量与弱识别综述。J Bus Econ Stat 20:518–529

Switzer L (1984) 工业研发的决定因素：资金流量联立方程方法。Rev Econ Stat 66:163–168

Wang, CJ (2015) 金融中纠正内生性的工具变量方法。见：Lee CF and Lee J (编) 金融计量经济学与统计手册。Springer，纽约，第2577–2600页

Woidtke T (2002) 代理人监督代理人？：来自养老基金所有权与公司价值的证据。J Financ Econ 63:99–131

Ye P (2012) 主动投资的价值：主动型机构投资者能否消除股票收益的过度联动？J Financ Quant Anal 47:667–688

## 三种估计二项式期权定价模型与布莱克-斯科尔斯期权定价模型的替代程序

### 23.1 引言

在第5章中，我们使用Microsoft Excel程序为二项式定价模型创建大型决策树，以计算看涨期权和看跌期权的价格。在本章中，我们将介绍Microsoft Excel程序以及R代码，用于计算以下情况下的看涨和看跌期权价格：(a) 个股的布莱克-斯科尔斯模型，(b) 股票指数的布莱克-斯科尔斯模型，以及 (c) 货币的布莱克-斯科尔斯模型。第23.2节介绍使用Microsoft Excel程序的期权定价模型，第23.3–23.5节分别介绍用于计算个股、股票指数和货币期权价格的Microsoft Excel程序。第23.6节介绍使用二项式树模型计算期权价格的R代码。第23.7节介绍使用布莱克-斯科尔斯模型计算期权价格的R代码。第23.8节总结本章。附录23.1介绍使用二项式树模型计算期权价格的SAS程序。附录23.2介绍使用布莱克-斯科尔斯模型计算期权价格的SAS程序。

### 23.2 二项式树期权定价模型的Microsoft Excel程序

在第5章中，我们通过从最后一期向前一期进行反向定价，来计算看涨和看跌期权的价值。这种定价方法适用于任何n期。为两期看涨期权定价需要七组计算。随着n的增加，计算数量急剧增加。表23.1列出了特定时期数的计算次数。

两期之后，计算和创建看涨和看跌期权的决策树变得非常繁琐。为解决此问题，开发了Microsoft Excel程序`binomialoptionpricingmodel.xlsm`来执行计算并创建决策树：(1) 股票价格；(2) 看涨期权价格；以及 (3) 看跌期权价格，如下所示：

![](img/2631152e20bb00adcf47c6dc0a608814_508_0.png)

### 欧式看涨期权定价

![](img/2631152e20bb00adcf47c6dc0a608814_509_0.png)

### 欧式看跌期权定价

![](img/2631152e20bb00adcf47c6dc0a608814_509_1.png)

### 表23.1 特定时期数的计算次数

| 时期 | 计算次数 |
|---------|--------------|
| 1       | 3            |
| 2       | 7            |
| 3       | 15           |
| 4       | 31           |
| 5       | 63           |
| 6       | 127          |
| 7       | 255          |
| 8       | 511          |
| 9       | 1023         |
| 10      | 2047         |
| 11      | 4065         |
| 12      | 8191         |

Benninga (2000, p 260) 将n期二项式期权定价模型中的看涨期权价格定义为
$$C = \sum_{i=0}^{n} \binom{n}{i} q_u^i q_d^{n-i} \max[S(1+u)^i(1+d)^{n-i} - X, 0] \quad (23.1)$$

n期二项式期权定价模型中的看跌期权价格定义为
$$P = \sum_{i=0}^{n} \binom{n}{i} q_u^i q_d^{n-i} \max[X - S(1+u)^i(1+d)^{n-i}, 0] \quad (23.2)$$

Lee et al. (2000, p 237) 将n期二项式期权定价模型中的看涨期权定价定义为
$$C = \frac{1}{R^n} \sum_{k=0}^{n} \frac{n!}{k!(n-k)!} p^k (1-p)^{n-k} \max[0, (1+u)^k (1+d)^{n-k}S - X] \quad (23.3)$$

n期二项式期权定价模型中的看跌期权定价则定义为
$$P = \frac{1}{R^n} \sum_{k=0}^{n} \frac{n!}{k!(n-k)!} p^k (1-p)^{n-k} \max[0, X - (1+u)^k (1+d)^{n-k}S] \quad (23.4)$$

### 23.3 个股的布莱克-斯科尔斯期权定价模型

个股的看涨期权公式可定义为
$$C = SN(d_1) - Xe^{-r(T)}N(d_2) \quad (23.5)$$

### 表23.2 欧式看涨和看跌期权的输入

| 行 | A | B |
|---|---|---|
| 1 | 布莱克-斯科尔斯定价公式计算 | |
| 2 | | |
| 3 | | S(当前股票价格)= 42 |
| 4 | | X(期权执行价格)= 40 |
| 5 | | r(无风险利率)= 0.1 |
| 6 | | σ(股票波动率)= 0.2 |
| 7 | | T-t(期权到期日 - 当前时间)= 0.5 |
| 8 | | d1= =(LN(B3/B4)+(B5+B6^2/2)*(B7))/(B6*SQRT(B7)) |
| 9 | | d2= =(LN(B3/B4)+(B5-B6^2/2)*(B7))/(B6*SQRT(B7)) |
| 10 | | |
| 11 | | c(购买一股的欧式看涨期权价值)= =B3*NORMSDIST(B8)-B4*EXP(-B5*B7)*NORMSDIST(B9) |
| 12 | | p(出售一股的欧式看跌期权价值)= =B4*EXP(-B5*B7)*NORMSDIST(-B9)-B3*NORMSDIST(-B8) |

### 表23.3 欧式看涨和看跌期权的输出

| 行 | A | B |
|---|---|---|
| 1 | 布莱克-斯科尔斯定价公式计算 | |
| 2 | | |
| 3 | | S(当前股票价格)= 42 |
| 4 | | X(期权执行价格)= 40 |
| 5 | | r(无风险利率)= 0.1 |
| 6 | | σ(股票波动率)= 0.2 |
| 7 | | T-t(期权到期日 - 当前时间)= 0.5 |
| 8 | | d1= 0.7693 |
| 9 | | d2= 0.6278 |
| 10 | | |
| 11 | | c(购买一股的欧式看涨期权价值)= 4.76 |
| 12 | | p(出售一股的欧式看跌期权价值)= 0.81 |

其中

$$d_1 = \frac{\ln(S/X) + (r + \frac{1}{2}\sigma^2)T}{\sigma\sqrt{T}}$$

$$d_2 = \frac{\ln(S/X) + (r - \frac{1}{2}\sigma^2)T}{\sigma\sqrt{T}} = d_1 - \sigma\sqrt{T}$$

$C$ = 看涨期权价格，
$S$ = 股票当前价格，
$X$ = 期权执行价格，
$e$ = 2.71828，
$r$ = 短期利率（国库券利率）= $R_f$，
$T$ = 期权到期时间（以年为单位），
$N(d_i)$ = 累积标准正态分布值（$i = 1,2$），以及
$\sigma^2$ = 股票收益率的方差。

看跌期权公式可定义为

$$P = Xe^{-r(T)}N(-d_2) - SN(-d_1), \quad (23.6)$$

其中 $P$ = 看跌期权价格。以下展示了如何设置Microsoft Excel来解决该问题，假设 $S = 42$, $X = 40$, $r = 0.1$, $\sigma = 0.2$, 且 $T = 0.5$。

以下显示了输出结果：
从Excel输出中，我们发现看涨期权和看跌期权的价格分别为$4.76和$0.81。

### 23.4 股票指数的布莱克-斯科尔斯期权定价模型

股票指数的看涨期权公式可定义为

$$C = Se^{-q(T)}N(d_1) - Xe^{-r(T)}N(d_2), \quad (23.7)$$

其中

$$d_1 = \frac{\ln(S/X) + (r - q + \frac{\sigma^2}{2})(T)}{\sigma\sqrt{T}}$$

$$d_2 = \frac{\ln(S/X) + (r - q - \frac{\sigma^2}{2})(T)}{\sigma\sqrt{T}} = d_1 - \sigma\sqrt{T}$$

$q$ = 股息收益率，
$S$ = 指数值，
$X$ = 执行价格，
$r$ = 短期利率（国库券利率）= $R_f$，
$T$ = 期权到期时间（以年为单位），
$N(d_i)$ = 累积标准正态分布值（$i = 1, 2$），以及
$\sigma^2$ = 股票收益率的方差。

股票指数的看跌期权公式可定义为

$$P = Xe^{-r(T)}N(-d_2) - Se^{-q(T)}N(-d_1), \quad (23.8)$$

其中 $P$ = 看跌期权价格。以下展示了如何设置Microsoft Excel来解决该问题，假设 $S = 950$, $X = 900$, $r = 0.06$, $\sigma = 0.15$, $q = 0.03$, 且 $T = 2/12$。

以下显示了输出结果：
从Excel输出中，我们发现看涨期权和看跌期权的价格分别为$59.26和$5.01。

### 23.5 货币的布莱克-斯科尔斯期权定价模型

货币的看涨期权公式可定义为

$$C = Se^{-r_f(T)}N(d_1) - Xe^{-r(T)}N(d_2),$$

其中

$$d_1 = \frac{\ln(S/X) + (r - r_f + \frac{\sigma^2}{2})(T)}{\sigma\sqrt{T}}$$

$$d_2 = \frac{\ln(S/X) + (r - r_f - \frac{\sigma^2}{2})(T)}{\sigma\sqrt{T}} = d_1 - \sigma\sqrt{T}$$

$S$ = 即期汇率，
$r$ = 本国无风险利率，
$X$ = 执行价格，
$T$ = 期权到期时间（以年为单位），
$N(d_i)$ = 累积标准正态分布值（$i = 1, 2$），以及
$\sigma$ = 即期汇率的标准差。

货币的看跌期权公式可定义为

$$P = Xe^{-r(T)}N(-d_2) - Se^{-r_f(T)}N(-d_1), \quad (23.9)$$

其中 $P$ = 看跌期权价格。假设 $S = 130$, $X = 125$, $r = 0.06$, $r_f = 0.02$, $\sigma = 0.15$, 且 $T = 4/12$。以下展示了如何设置Microsoft Excel来解决该问题。

以下显示了Microsoft Excel程序的输出结果：
从Excel输出中，我们发现看涨期权和看跌期权的价格分别为$8.43和$1.82。

### 23.6 实现二项式树期权定价模型的R代码

当前股票价格为 $S = \$100$，执行价格为 $X = \$100$。上涨和下跌因子分别为 $u = 1.175$ 和 $d = 0.85$。利率为 $r = 7\%$。

表 23.4 欧式看涨期权和看跌期权的输入参数

| | |
|---|---|
| **指数期权估值** | |
| S（当前股票价格）= | 950 |
| X（期权行权价）= | 900 |
| r（无风险利率）= | 0.06 |
| q（股息收益率）= | 0.15 |
| s（股票波动率）= | 0.03 |
| T-t（期权到期日 - 当前时间）= | 0.166666666666667 |
| d1= | =(LN(B3/B4)+(B5-B6+B7^2/2)*(B8))/(B7*SQRT(B8)) |
| d2= | =(LN(B3/B4)+(B5-B6-B7^2/2)*(B8))/(B7*SQRT(B8)) |
| c（购买一股的欧式看涨期权价值）= | =B3*EXP(-B6*B8)*NORMSDIST(B9)-B4*EXP(-B5*B8)*NORMSDIST(B10) |
| p（出售一股的欧式看跌期权价值）= | =B4*EXP(-B5*B8)*NORMSDIST(-B10)-B3*EXP(-B6*B8)*NORMSDIST(-B9) |

表 23.5 表 23.5 中函数的结果

| | |
|---|---|
| **指数期权估值** | |
| S（当前股票价格）= | 950 |
| X（期权行权价）= | 900 |
| r（无风险利率）= | 0.06 |
| q（股息收益率）= | 0.15 |
| s（股票波动率）= | 0.03 |
| T-t（期权到期日 - 当前时间）= | 1/6 |
| d1= | 3.195948984 |
| d2= | 3.183701535 |
| c（购买一股的欧式看涨期权价值）= | 35.50170669 |
| p（出售一股的欧式看跌期权价值）= | 0.002140637 |

## 表 23.6 欧式看涨期权和看跌期权的输入参数与 Excel 函数

![](img/2631152e20bb00adcf47c6dc0a608814_513_0.png)

## 表 23.7 表 23.6 中函数的结果

![](img/2631152e20bb00adcf47c6dc0a608814_513_1.png)

n = 5 期的二叉树可以通过以下 R 代码创建：

```r
build_stock_tree <- function(S, u, d, n) {
    tree = matrix(0, nrow=n+1, ncol=n+1)
    for (i in 1: (n+1)) {
        for (j in 1: i) {
            tree[i, j] = S * u^(j-1) * d^((i-1)-(j-1))
        }
    }
    return(tree)
}

q_prob <- function(r, u, d) {
    return((exp(r) - d)/(u-d))
}

value_binomial_option <- function (tree, r, u, d, X, type) {
    q = q_prob(r, u, d)
    option_tree = matrix(0, nrow=nrow(tree), ncol=ncol(tree))
    
    if (type == 'put') {
        option_tree[nrow(option_tree),] = pmax (X - tree[nrow(tree),], 0)
    } else { option_tree[nrow(option_tree),] = pmax(tree[nrow(tree),] - X, 0) }
    
    for (i in (nrow(tree)-1):1) {
        for (j in 1: i) {
            option_tree[i, j]=((1-q)*option_tree[i+1,j] +q*option_tree[i+1,
            j+1])/exp(r)
        }
    }
    return (option_tree)
}

binomial_option <- function (type, n, r, u, d, X, S) {
    q <- q_prob(r, u, d)
    tree <- build_stock_tree(S, u, d, n)
    
    option <- value_binomial_option(tree, r, u, d, X, type)
    return(list(stock_tree=tree, option_tree=option, option_price=option[1,1]))
}
```

输出结果如下所示：

(i) 欧式看涨期权：

```r
> binomial_option <- function (type, n, r, u, d, x, s) {
+     q <- q_prob(r, u, d)
+     tree <- build_stock_tree(s, u, d, n)
+     option <- value_binomial_option(tree, r, u, d, x, type)
+     return(list(stock_tree=tree, option_tree=option, option_price=option[1,1]))
+ }
>
> c<-binomial_option(type, n, r, u, d, x, s)
> c
$stock_tree
          [,1]      [,2]      [,3]      [,4]      [,5]      [,6]
[1,] 100.00000   0.00000   0.00000   0.00000   0.00000   0.00000
[2,]  85.00000 117.50000   0.00000   0.00000   0.00000   0.00000
[3,]  72.25000  99.87500 138.06250   0.00000   0.00000   0.00000
[4,]  61.41250  84.89375 117.35313 162.22344   0.00000   0.00000
[5,]  52.20062  72.15969  99.75016 137.88999 190.61250   0.00000
[6,]  44.37053  61.33573  84.78763 117.20640 162.02070 223.96970

$option_tree
          [,1]      [,2]      [,3]      [,4]      [,5]      [,6]
[1,] 32.151885  0.000000  0.000000  0.000000  0.000000  0.000000
[2,] 15.563065 43.198142  0.000000  0.000000  0.000000  0.000000
[3,]  4.475864 22.318293 57.390810  0.000000  0.000000  0.000000
[4,]  0.000000  7.011564 31.732550 75.287610  0.000000  0.000000
[5,]  0.000000  0.000000 10.983810 44.650540 97.373160  0.000000
[6,]  0.000000  0.000000  0.000000 17.206430 62.020660 123.96970

$option_price
[1] 32.15188
```

(ii) 欧式看跌期权：

```r
> c
$stock_tree
          [,1]      [,2]      [,3]      [,4]      [,5]      [,6]
[1,] 100.00000   0.00000   0.00000   0.00000   0.00000   0.00000
[2,]  85.00000 117.50000   0.00000   0.00000   0.00000   0.00000
[3,]  72.25000  99.87500 138.06250   0.00000   0.00000   0.00000
[4,]  61.41250  84.89375 117.35313 162.22344   0.00000   0.00000
[5,]  52.20062  72.15969  99.75016 137.88999 190.61250   0.00000
[6,]  44.37053  61.33573  84.78763 117.20640 162.02070 223.96970

$option_tree
          [,1]      [,2]      [,3]      [,4]      [,5]      [,6]
[1,]  2.620694  0.000000  0.0000000         0         0         0
[2,]  6.141439  1.276516  0.0000000         0         0         0
[3,] 13.284289  3.501718  0.3867341         0         0         0
[4,] 25.523324  9.053637  1.3152468         0         0         0
[5,] 41.038757 21.079694  4.4730322         0         0         0
[6,] 55.629469 38.664266 15.2123672         0         0         0

$option_price
[1] 2.620694
```

## 23.7 使用布莱克-斯科尔斯模型计算期权价格的 R 代码

在本节中，我们编写 R 代码来为个股、股票指数和货币定价期权。我们使用与前几节相同的例子，在 R 中展示结果。

```r
BlackScholes <- function(S, K, r, T, sig, type){
    if(type=="C"){
        d1 <- (log(S/K) + (r + sig^2/2)*T) / (sig*sqrt(T))
        d2 <- d1 - sig*sqrt(T)
        value <- S*pnorm(d1) - K*exp(-r*T)*pnorm(d2)
        return(value)
    }
    if(type=="P"){
        d1 <- (log(S/K) + (r + sig^2/2)*T) / (sig*sqrt(T))
        d2 <- d1 - sig*sqrt(T)
        value <- (K*exp(-r*T)*pnorm(-d2) - S*pnorm(-d1))
        return(value)
    }
}
```

### (i) 个股期权模型

当前股价为 S = $42，行权价为 X = $40。利率为 r = 10%，波动率 sig = 0.2，到期时间 = 0.5 年，则欧式看涨和看跌期权价格如下。

| 观察值 | d1 | d2 | C（欧式看涨期权价格） | P（欧式看跌期权价格） |
|-----|------|------|-----------------------------------|-----------------------------------|
| 1 | 0.7693 | 0.6278 | 4.7594 | 0.8086 |

### (ii) 股票指数期权模型

当前股票指数为 S = $950，行权价为 X = $900。利率为 r = 6%，波动率 sig = 0.15，股息率 = 3%，到期时间 = 1/6 年，则欧式看涨和看跌期权价格如下。

| 观察值 | d1 | d2 | C（欧式看涨期权价格） | P（欧式看跌期权价格） |
|-----|------|------|-----------------------------------|-----------------------------------|
| 1 | 0.7693 | 0.6278 | 4.7594 | 0.8086 |

| 观察值 | d1 | d2 | C（欧式看涨期权价格） | P（欧式看跌期权价格） |
|-----|------|------|-----------------------------------|-----------------------------------|
| 1 | 0.9952 | 0.9339 | 59.2225 | 5.0055 |

### (iii) 货币期权

当前汇率为 S = $130，行权价为 X = $125。利率为 r = 6%，波动率 sig = 0.15，外币利率 = 2%，到期时间 = 1/3 年，则欧式看涨和看跌期权价格如下：

| 观察值 | d1 | d2 | C（欧式看涨期权价格） | P（欧式看跌期权价格） |
|-----|------|------|-----------------------------------|-----------------------------------|
| 1 | 0.6501 | 0.5635 | 8.4275 | 1.8162 |

## 23.8 总结

在本章中，我们介绍了二叉树期权定价模型和布莱克-斯科尔斯期权定价模型，然后展示了如何使用 Excel 来估计个股期权、指数期权和货币期权的二叉树及布莱克-斯科尔斯模型。我们还展示了如何使用 R 语言来估计二叉树和布莱克-斯科尔斯期权定价模型。最后，在附录中，我们展示了如何使用 SAS 语言编程来估计二叉树期权定价模型和布莱克-斯科尔斯期权定价模型。

## 附录 23.1：实现二叉树期权的 SAS 编程

以下 SAS 宏用于实现二叉树，并计算股票价格、看涨期权、看跌期权和无风险债券价格。此宏的参数为：

- S：股票价格，
- X：行权价，
- U：上升因子，
- D：下降因子，
- N：期数，以及，
- r：利率。

## 23 用于估算二项式期权的三种替代程序 ...

```sas
%macro test(S, X, U, D, N, r);
data a;
%do i=1 %to &N.;
    output;
%end;
run;

/*Stock Price*/
data b;
set a;
array S(&N.);
num=_N_;
if num=1 then do;
    S1=&S;
end;

%do j=1 %to (&N.-1);
    if num=1 then do;
        S(&j.+1)=&U*S(&j.);
    end;
    newS=lag(S(&j.));
    if num>1 then do;
        S(&j.+1)=&D*newS;
    end;
%end;

drop newS num;
run;

proc print data=b;
run;
```

```sas
/*Call Option Pricing*/
data cpre;
set b;
v=&N.+1-_N_;
run;

proc sort data=cpre;
by v;
run;

data c;
set cpre;
array C(&N.);
C&N.=max(S&N.-&X.,0);
prob=(1+&r.-&D.)/(&U.-&D.);

%do k=&N. %to 2 %by -1;
    newC=lag(C&k.);
    C(&k.-1)=((1-prob)*newC+prob*C(&k.))/(1+&r.);
%end;

drop newC prob S1-S&N.;
run;

proc sort data=c;
by descending v;
run;

data c;
set c;
drop v;
run;

proc print data=c;
run;
```

```sas
/*Put Option Pricing*/
data dpre;
set b;
u=&N.+1-_N_;
run;

proc sort data=dpre;
by u;
run;

data d;
set dpre;
array P(&N.);
P&N.=max(&X.-S&N.,0);
prob=(1+&r.-&D.)/(&U.-&D.);

%do k=&N. %to 2 %by -1;
    newP=lag(P&k.);
    P(&k.-1)=((1-prob)*newP+prob*P(&k.))/(1+&r.);
%end;
drop newP prob S1-S&N.;
run;

proc sort data=d;
by descending u;
run;

data d;
set d;
drop u;
run;

proc print data=d;
run;
```

```sas
/*Bond Pricing*/
data e;
set a;
array B(&N.);
num=_N_;
if num=1 then do;
    B1=1;
end;

%do q=1 %to (&N.-1);
    if num=1 then do;
        B(&q.+1)=(1+&r.)*B(&q.);
    end;
    newB=lag(B(&q.));
    if num>1 then do;
        B(&q.+1)=(1+&r.)*newB;
    end;
%end;
drop newB num;
run;

proc print data=e;
run;

%mend;
```

## 附录 23.2：使用布莱克-斯科尔斯模型计算期权价格的 SAS 编程

在本节中，我们编写 SAS 宏函数代码，为个股、股票指数和货币期权定价。我们使用前面章节中的相同示例，以展示其在 SAS 中的结果。

### 1. 个股期权模型

```sas
%macro Individual_Stock(S, X, r, sigma, T);
data Individual;
    d1=(log(&S./&X.)+(&r.+1/2*&sigma.**2)*&T.)/(&sigma.*sqrt(&T.));
    d2=(log(&S./&X.)+(&r.-1/2*&sigma.**2)*&T.)/(&sigma.*sqrt(&T.));
    C=&S.*CDF('NORMAL',d1)-&X.*exp(-&r.*&T.)*CDF('NORMAL',d2);
    P=&X.*exp(-&r.*&T.)*CDF('NORMAL',-d2)-&S.*CDF('NORMAL',-d1);
run;

proc print data=Individual label;
    var d1 d2 C P;
    label C="C(欧式看涨期权价格)"
          P="P(欧式看跌期权价格)";
run;
%mend;
```

### 2. 股票指数期权模型

```sas
%macro Stock_Indices(S, X, r, sigma, q, T);
data Indices;
    d1=(log(&S./&X.)+(&r.-&q.+1/2*&sigma.**2)*&T.)/(&sigma.*sqrt(&T.));
    d2=d1-&sigma.*sqrt(&T.);
    C=&S.*exp(-&q.*&T.)*CDF('NORMAL',d1)-&X.*exp(-&r.*&T.)*CDF('NORMAL',d2);
    P=&X.*exp(-&r.*&T.)*CDF('NORMAL',-d2)-&S.*exp(-&q.*&T.)*CDF('NORMAL',-d1);
run;
proc print data=Indices label;
    var d1 d2 C P;
    label C="C(欧式看涨期权价格)"
          P="P(欧式看跌期权价格)";
run;
%mend;
```

### 3. 货币期权

```sas
%macro Currencies(S, X, r, rf, sigma, T);
data Individual;
    d1=(log(&S./&X.)+(&r.-&rf.+1/2*&sigma.**2)*&T.)/(&sigma.*sqrt(&T.));
    d2=d1-&sigma.*sqrt(&T.);
    C=&S.*exp(-&rf.*&T.)*CDF('NORMAL',d1)-&X.*exp(-&r.*&T.)*CDF('NORMAL',d2);
    P=&X.*exp(-&r.*&T.)*CDF('NORMAL',-d2)-&S.*exp(-&rf.*&T.)*CDF('NORMAL',-d1);
run;
proc print data=Individual label;
    var d1 d2 C P;
    label C="C(欧式看涨期权价格)"
          P="P(欧式看跌期权价格)";
run;
%mend;
```

## 参考文献

- Anderson, T. W. 《多元统计分析导论》(第3版). New York: Wiley-Interscience, 2003.
- Benninga, S. 《金融建模》. Cambridge, MA: MIT Press, 2000.
- Benninga, S. 《金融建模》. Cambridge, MA: MIT Press, 2008.
- Black, F. and M. Scholes, “期权和公司负债的定价.” 《政治经济学杂志》, 第31卷 (1973年5–6月), 第637–659页.
- Black, F. “商品合约的定价.” 《金融经济学杂志》, 第3卷 (1976年1–3月), 第167–178页.
- Cox, J. C. and S. A. Ross. “针对不同随机过程的期权估值.” 《金融经济学杂志》, 第3卷 (1976), 第145–166页.
- Cox, J., S. Ross and M. Rubinstein. “期权定价：一种简化方法.” 《金融经济学杂志》, 第7卷 (1979), 第229–263页.
- Hull, J. 《期权、期货及其他衍生品》(第10版). Pearson: 2017.
- Johnson, N. L. and S. Kotz. 《统计中的分布：连续单变量分布 2》. New York: Wiley, 1970.
- Johnson, N. L. and S. Kotz. 《统计中的分布：连续多变量分布》. New York: Wiley, 1972.
- Lee, J. C., “使用 Microsoft Excel 和决策树演示二项式期权定价模型.” 《投资分析与投资组合管理进展》, 第8卷 (2001), 第303–329页.
- Lee, C. F. and Lee, A.C. 《金融百科全书》(第3版), Springer, 即将出版 2022.
- Rubinstein, M. “不确定收入流的估值与期权定价.” 《贝尔经济学与管理科学杂志》, 第7卷 (1976), 第407–425页.
- Stoll, H. R. “看跌与看涨期权价格之间的关系.” 《金融杂志》, 第24卷 (1969年12月), 第801–824页.
- Whaley, R. E. “论已知股息的美国股票看涨期权的估值.” 《金融经济学杂志》, 第9卷 (1981), 第207–211页.