# Excel VBA、Python与R精要：第一卷：金融统计与投资组合分析


## 前言

在本书的新版中，共有49章，分为两卷。第一卷名为《Excel VBA、Python与R精要：第一卷：金融统计与投资组合分析》，包含26章。第二卷名为《用于金融衍生品、财务管理和机器学习的Microsoft Excel VBA、Python和R》，包含23章。第一卷分为两部分：第一部分“金融统计”包含21章，第二部分“投资组合分析”包含5章。第二卷分为五个部分：第一部分“Excel VBA”包含3章；第二部分“金融衍生品”包含6章；第三部分“Python应用：金融衍生品的机器学习与风险管理”包含6章；第四部分“财务管理”包含4章；第五部分“R程序在金融分析与衍生品中的应用”包含3章。

在第一卷中，我们用Python和R取代了第一版中使用的Minitab和SAS。此外，我们使用了各公司更新后的股票价格EPS、股利、收益率和市场收益率数据，来展示如何理解统计分析工具。因此，这26章不仅展示了如何理解统计分析方法，还展示了如何分析单只股票和市场指数的数据。因此，这26章不仅为金融统计奠定了基础，也为第二部分的投资组合分析奠定了基础。总而言之，第一卷可以被视为金融专业学生最全面的书籍，它不仅阐明了需要统计工具，还展示了如何使用Excel VBA、Python和R进行投资组合分析。

本书有四种可能的应用：

- A. 作为商业统计书籍的补充，特别是像《商业与金融经济学统计（第三版）》（作者：Cheng-Few Lee, John C. Lee, and Alice C. Lee）这样的书籍
- B. 第1-21章可以独立用于教授统计学课程。在这种方法下，讲师可以使用数据和三种备选计算机程序来教授课程。换句话说，这种方法可以被视为以数据分析为导向的统计学教学方法。
- C. 本书可用于学习如何将Excel VBA、Python和R应用于金融数据分析。
- D. 本书可用于补充投资组合管理和财务管理等课程。

本书可用于学术课程和金融行业从业者。最后，我们感谢助手黄晓毅和Natalie Krawczyk的广泛帮助。

美国莫里斯普莱恩斯
美国北不伦瑞克
2022年

John Lee
Cheng-Few Lee


在进行投资组合确定时，若涉及卖空操作，则需要对其进行特定调整。卖空操作引入了额外的风险维度和收益来源，传统的投资组合理论框架通常需要修正才能有效涵盖此类交易策略。本节将探讨在允许卖空的情境下，如何调整投资组合的构建与优化过程，以纳入其独特的风险收益特征。

## 1.1 引言

一个人学习统计学是为了了解如何从数据集中获取信息。因此，统计学这门学科将数据转化为信息。但学习统计学面临的一个大问题是，它是一门计算强度非常高的学科。我们可以通过观察下面所示的平均值统计公式和相关系数统计公式，来感受统计学的计算强度：

\[
\bar{x} = \frac{\sum_{i=1}^n x_i}{n} \quad r = \frac{\frac{1}{n-1}\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\frac{1}{n-1}\sum_{i=1}^n (x_i - \bar{x})^2} \sqrt{\frac{1}{n-1}\sum_{i=1}^n (y_i - \bar{y})^2}}
\]
\(\text{平均值} \quad \text{相关系数}\)

平均值公式看起来相当简单，但随着 \(n\) 的增加，它会变得越来越复杂。相关系数公式的计算则更为繁琐复杂——其他计算公式甚至更加复杂。因此，在学习和使用统计学的过程中，耗时耗力的主要成本之一，就是将统计概念应用于我们感兴趣的研究、分析和理解的数据集上。为了应对这些实现成本，人们开发了统计计算机程序。一些较流行的统计程序有SAS、SPSS和R。进行统计分析的流行编程语言是Python。它之所以流行，是因为拥有免费且功能强大的统计库。在本书中，我们将探讨Python和R。

传统上，学校会使用一个统计程序来辅助统计学的学习。这样做的一个问题是，大多数学生并不会成为专业统计学家；这意味着他们花在学习如何使用该统计程序上的所有时间和精力都浪费了。而且，如果他们将来确实需要进行一些统计分析，他们当年在学校使用的统计程序很可能已经无法使用。

上述问题的一个解决方案是使用Microsoft Excel作为进行统计分析的计算机程序。Excel可以进行统计分析。虽然Excel的统计功能不如传统统计程序强大或复杂，但它确实能够处理商业世界中90%的统计分析工作。Excel最重要的特性之一是它几乎无处不在；这一点很重要，因为它允许一个人立即进行统计分析，而无需花费时间、精力和金钱去获取传统的统计程序。很多时候，他们可能需要数周时间才能拿到统计程序。

Excel的这些好处已经在学术界得到认可；这就是为什么你会发现越来越多的统计书籍使用Excel来进行统计分析。

本书将使用Microsoft Excel、Python和R来演示统计概念。我们使用Microsoft Excel是因为上述提到的好处。我们将使用Python和R来复核我们在Excel中的工作，并进行一些在Excel中不可能或不切实际的统计分析。

在本书中，我们将使用Microsoft Excel 365、Python 3.9和R 4.0.3。本书演示的大部分概念在Excel 2016、Excel 2019和Excel 365中都适用。本书将使用Excel 365。第1.2节讨论Microsoft Excel 2019与Microsoft Excel 365，第1.3节讨论Power Query，第1.4节讨论Microsoft Excel与Power Query，第1.5节比较Microsoft Excel 64位与32位。第1.6节介绍了Microsoft Excel 365的统计环境。第1.7节讨论Python编程语言，而第1.8节讨论R编程语言。第1.9节讨论用于获取市场与金融数据的网页抓取技术。第1.10节讨论一个案例研究、谷歌研究以及一种主动学习方法，最后，在第1.11节，我们将概述本书的结构。

## 1.2 Microsoft Excel 2019 与 Microsoft Excel 365

目前使用的Excel版本有很多。一些较流行的版本是Microsoft Excel 2016、Microsoft Excel 2019和Excel 365。截至2021年7月，有两个当前版本的Excel。这两个当前版本是Microsoft Excel 2019和Microsoft Excel 365。从根本上说，Excel 2019和Excel 365具有相同的功能。Excel 2019和Excel 365之间的一个主要根本区别是，Excel 365会随着时间推移通过新功能进行升级，而Excel 2019则不会。Excel 2019只会进行稳定性和错误修复更新。网址 https://www.windowscentral.com/office-2019-or-office-365-which-one-you-should-get 和网址 https://support.microsoft.com/en-us/office/what-s-the-difference-between-microsoft-365-and-office-2019-ed447ebf-6060-46f9-9e90-a239bd27eb96 详细讨论了Microsoft Excel 2019与Microsoft Excel 365之间的区别。

与购买Excel 2019相比，订阅Excel 365有两个值得注意的非Excel优势。Excel 365的第一个重要非Excel优势是，您可以在所有设备上安装Excel 365，并同时登录五台设备。使用Excel 365，您可以将其安装在多台PC或Mac上。相反，Excel 2019只能安装在一台PC或一台Mac上。Excel 365的第二个非Excel优势是您可以获得1 TB的OneDrive云存储。通过OneDrive，您可以进行设置，以便将计算机上的Excel文件与OneDrive同步；这样，您就可以始终在任何设备上处理您的Excel文件。

## 1.3 Power Query

Tableau和Power BI最近一直是数据分析领域的热门应用。Power BI是微软的产品。Power BI通过Power Query实现其数据分析功能。网址 https://docs.microsoft.com/en-us/power-query/power-query-what-is-power-query 将Power Query定义为“数据转换和数据准备引擎”。该网址还指出，通过Power Query，“您可以执行数据的提取、转换和加载（ETL）处理”。下面是一个表格，列出了可以找到Power Query的微软产品和服务。

| 产品 | M引擎 | Power Query Desktop | Power Query Online | 数据流 |
|---------|----------|---------------------|--------------------|-----------|
| Excel for Windows | 是 | 是 | 否 | 否 |
| Excel for Mac | 是 | 否 | 否 | 否 |
| Power BI | 是 | 是 | 是 | 是 |
| Power Apps | 是 | 否 | 是 | 是 |
| Power Automate | 是 | 否 | 是 | 否 |
| Azure Data Factory | 是 | 否 | 是 | 是 |
| SQL Server Integration Services | 是 | 否 | 否 | 否 |
| SQL Server Analysis Services | 是 | 是 | 否 | 否 |
| Dynamics 365 Customer Insights | 是 | 否 | 是 | 是 |

¹M引擎：运行以Power Query公式语言（“M”）表达的查询的底层查询执行引擎。  
²Power Query Desktop：在桌面应用程序中找到的Power Query体验。  
³Power Query Online：在Web浏览器应用程序中找到的Power Query体验。  
⁴数据流：作为在云中运行且与产品无关的服务的Power Query。存储的结果可以作为服务用于其他应用程序。

## 1.4 Microsoft Excel 与 Power Query

![](img/3d43132fc434376ae4bad2f2bc63ca59_17_0.png)

在Microsoft Excel 365中，*数据*选项卡的*获取和转换数据*部分就是*Power Query*。本书将使用*Power Query*从互联网检索数据，并使用*Power Query*转换数据集。由于*Power Query*的存在，进行Excel VBA编程的需求减少了。

## 1.5 Microsoft Excel 64位与 Microsoft Excel 32位

直到最近，软件应用程序大多以32位形式提供。慢慢地，越来越多的软件应用程序现在提供64位版本。64位应用程序比32位应用程序能够处理更多的数据。了解您使用的是Excel 32位还是64位非常重要。原因在于，32位软件应用程序无法与64位应用程序通信。Microsoft Excel 365 64位在零售市场默认安装。但是，在大型企业环境中，默认安装的是32位Excel，因为大型企业有许多尚未转换为64位的32位应用程序。

执行以下操作以查看您使用的是 Microsoft Excel 64 位还是 Microsoft Excel 32 位。

- 从 *文件* 菜单中，单击 *账户*。

![img](img/3d43132fc434376ae4bad2f2bc63ca59_18_0.png)

- 单击 *关于 Excel*

结果屏幕将告知您使用的是 Excel 64 位还是 Excel 32 位。

![img](img/3d43132fc434376ae4bad2f2bc63ca59_18_1.png)

### 1.5.1 Microsoft Excel 64 位与 Power Query

如果您大量使用 Excel Power Query，使用 Excel 64 位非常重要。如果您使用的是 Excel 32 位，您将看到以下消息：

![img](img/3d43132fc434376ae4bad2f2bc63ca59_19_0.png)

## 1.6 Microsoft Excel 365 的统计环境

Excel 具有许多内置统计功能。Excel 提供的一项统计功能是大量统计函数。要查看统计函数，请转到“公式”选项卡，然后选择“统计”，如下所示：

![img](img/3d43132fc434376ae4bad2f2bc63ca59_19_1.png)

网址 https://www.excelfunctions.net/excel-statistical-functions.html 是了解可用 Excel 统计函数的好地方。Microsoft 不断添加新的 Excel 统计函数。此网址将为您提供有关新 Excel 统计函数的信息。

此网站的一个很好的特点是，它会告诉您特定的统计函数何时可用，以及新的统计函数是否替换了之前较旧的统计函数，以及该统计函数是否在 Excel Mac 版本中可用。

以下列表列出了 Excel 365 中所有可用的统计函数。

| 函数 | 描述 |
| --- | --- |
| AVEDEV 函数 | 返回数据点到其均值的绝对偏差的平均值 |
| AVERAGE 函数 | 返回其参数的平均值 |
| AVERAGEA 函数 | 返回其参数的平均值，包括数字、文本和逻辑值 |
| AVERAGEIF 函数 | 返回范围内满足给定条件的所有单元格的平均值（算术平均值） |
| AVERAGEIFS 函数 | 返回满足多个条件的所有单元格的平均值（算术平均值） |
| BETA.DIST 函数 | 返回贝塔累积分布函数 |
| BETA.INV 函数 | 返回指定贝塔分布的累积分布函数的反函数 |
| BINOM.DIST 函数 | 返回项二项分布概率 |
| BINOM.DIST.RANGE 函数 | 使用二项分布返回试验结果的概率 |
| BINOM.INV 函数 | 返回累积二项分布小于或等于准则值的最小值 |
| CHISQ.DIST 函数 | 返回累积贝塔概率密度函数 |
| CHISQ.DIST.RT 函数 | 返回卡方分布的单尾概率 |
| CHISQ.INV 函数 | 返回累积贝塔概率密度函数 |
| CHISQ.INV.RT 函数 | 返回卡方分布的单尾概率的反函数 |
| CHISQ.TEST 函数 | 返回独立性检验 |
| CONFIDENCE.NORM 函数 | 返回总体均值的置信区间 |
| CONFIDENCE.T 函数 | 使用学生 t 分布返回总体均值的置信区间 |
| CORREL 函数 | 返回两个数据集之间的相关系数 |
| COUNT 函数 | 计算参数列表中数字的个数 |
| COUNTA 函数 | 计算参数列表中值的个数 |
| COUNTBLANK 函数 | 计算范围内的空白单元格数 |
| COUNTIF 函数 | 计算范围内满足给定条件的单元格数 |
| COUNTIFS 函数 | 计算范围内满足多个条件的单元格数 |
| COVARIANCE.P 函数 | 返回协方差，即配对偏差乘积的平均值 |
| COVARIANCE.S 函数 | 返回样本协方差，即两个数据集中每个数据点对的偏差乘积的平均值 |
| DEVSQ 函数 | 返回偏差的平方和 |
| EXPON.DIST 函数 | 返回指数分布 |
| F.DIST 函数 | 返回 F 概率分布 |
| F.DIST.RT 函数 | 返回 F 概率分布 |
| F.INV 函数 | 返回 F 概率分布的反函数 |
| F.INV.RT 函数 | 返回 F 概率分布的反函数 |
| F.TEST 函数 | 返回 F 检验的结果 |
| FISHER 函数 | 返回 Fisher 变换值 |
| FISHERINV 函数 | 返回 Fisher 变换的反函数 |
| FORECAST 函数 | 沿线性趋势返回一个值。注意：在 Excel 2016 中，此函数已由 FORECAST.LINEAR 替代，作为新的预测函数的一部分，但为了兼容早期版本，它仍然可用。 |
| FORECAST.ETS 函数 | 使用指数平滑 (ETS) 算法的 AAA 版本，基于现有（历史）值返回未来值 |
| FORECAST.ETS.CONFINT 函数 | 返回指定目标日期的预测值的置信区间 |
| FORECAST.ETS.SEASONALITY 函数 | 返回 Excel 为指定时间序列检测到的重复模式的长度 |
| FORECAST.ETS.STAT 函数 | 作为时间序列预测的结果返回统计值 |
| FORECAST.LINEAR 函数 | 基于现有值返回未来值 |
| FREQUENCY 函数 | 以垂直数组的形式返回频率分布 |
| GAMMA 函数 | 返回伽玛函数值 |
| GAMMA.DIST 函数 | 返回伽玛分布 |
| GAMMA.INV 函数 | 返回伽玛累积分布的反函数 |
| GAMMALN 函数 | 返回伽玛函数 Γ(x) 的自然对数 |
| GAMMALN.PRECISE 函数 | 返回伽玛函数 Γ(x) 的自然对数 |
| GAUSS 函数 | 返回标准正态累积分布函数值减 0.5 |
| GEOMEAN 函数 | 返回几何平均值 |
| GROWTH 函数 | 沿指数趋势返回值 |
| HARMEAN 函数 | 返回调和平均值 |
| HYPGEOM.DIST 函数 | 返回超几何分布 |
| INTERCEPT 函数 | 返回线性回归线的截距 |
| KURT 函数 | 返回数据集的峰度 |
| LARGE 函数 | 返回数据集中第 k 个最大值 |
| LINEST 函数 | 返回线性趋势的参数 |
| LOGEST 函数 | 返回指数趋势的参数 |
| LOGNORM.DIST 函数 | 返回累积对数正态分布 |
| LOGNORM.INV 函数 | 返回对数累积分布的反函数 |
| MAX 函数 | 返回参数列表中的最大值 |
| MAXA 函数 | 返回参数列表中的最大值，包括数字、文本和逻辑值 |
| MAXIFS 函数 | 返回由给定条件或准则集指定的单元格中的最大值 |
| MEDIAN 函数 | 返回给定数字的中位数 |
| MIN 函数 | 返回参数列表中的最小值 |
| MINIFS 函数 | 返回由给定条件或准则集指定的单元格中的最小值 |
| MINA 函数 | 返回参数列表中的最小值，包括数字、文本和逻辑值 |
| MODE.MULT 函数 | 返回数组或数据区域中最频繁出现或重复值的垂直数组 |
| MODE.SNGL 函数 | 返回数据集中的最常见值 |
| NEGBINOM.DIST 函数 | 返回负二项式分布 |
| NORM.DIST 函数 | 返回正态累积分布 |
| NORM.INV 函数 | 返回正态累积分布的反函数 |
| NORM.S.DIST 函数 | 返回标准正态累积分布 |
| NORM.S.INV 函数 | 返回标准正态累积分布的反函数 |
| PEARSON 函数 | 返回皮尔逊乘积矩相关系数 |
| PERCENTILE.EXC 函数 | 返回范围中第 k 个百分位值，其中 k 在 0..1 的范围内，不包含 0 和 1。 |
| PERCENTILE.INC 函数 | 返回范围中第 k 个百分位值 |
| PERCENTRANK.EXC 函数 | 返回数据集中某个值的排名，表示为数据集的百分比（0..1，不包含 0 和 1） |
| PERCENTRANK.INC 函数 | 返回数据集中某个值的百分比排名 |
| PERMUT 函数 | 返回给定对象数量的排列数 |
| PERMUTATIONA 函数 | 返回从总对象中可选出的给定数量对象（允许重复）的排列数 |
| PHI 函数 | 返回标准正态分布密度函数的值 |
| POISSON.DIST 函数 | 返回泊松分布 |
| PROB 函数 | 返回范围中的值位于两个极限之间的概率 |
| QUARTILE.EXC 函数 | 返回数据集的四分位数，基于 0..1 范围内的百分位值，不包含 0 和 1 |
| QUARTILE.INC 函数 | 返回数据集的四分位数 |
| RANK.AVG 函数 | 返回数字列表中某个数字的排名 |
| RANK.EQ 函数 | 返回数字列表中某个数字的排名 |
| RSQ 函数 | 返回皮尔逊乘积矩相关系数的平方 |
| SKEW 函数 | 返回分布的偏斜度 |
| SKEW.P 函数 | 基于总体返回分布的偏斜度：描述分布围绕其均值不对称程度的特征 |
| SLOPE 函数 | 返回线性回归线的斜率 |
| SMALL 函数 | 返回数据集中第 k 个最小值 |
| STANDARDIZE 函数 | 返回经过正态化的值 |
| STDEV.P 函数 | 基于整个总体计算标准偏差 |
| STDEV.S 函数 | 基于样本估计标准偏差 |
| STDEVA 函数 | 基于样本估计标准偏差，包括数字、文本和逻辑值 |
| STDEVPA 函数 | 基于整个总体计算标准偏差，包括数字、文本和逻辑值 |
| STEYX 函数 | 返回回归中每个 x 的预测 y 值的标准误差 |
| T.DIST 函数 | 返回学生 t 分布的百分点（概率） |
| T.DIST.2T 函数 | 返回学生 t 分布的百分点（概率） |

## 1.7 Python编程语言

许多网站将Python列为最受欢迎的编程语言。网址https://www.northeastern.edu/graduate/blog/most-popular-programming-languages/ 将Python评为2021年最受欢迎的编程语言。

Python编程语言是开源的。网址https://www.python.org/ 是Python编程语言的官方网站。

## 1.7.1 Python统计学库

Python本身不是统计软件，而是一种通用编程语言。使其如此强大和流行的原因是，有大量*免费*的Python库可供使用。以下是一些用于进行统计分析的流行Python库。

- (1) Numpy。Numpy的官方网址是 https://numpy.org/。
- (2) Pandas。Pandas的官方网址是 https://pandas.pydata.org/。
- (3) SciPy。SciPy的官方网址是 https://www.scipy.org/。
- (4) Statsmodels。Statsmodels的官方网址是 https://www.statsmodels.org/stable/index.html。

## 1.7.2 Python开发环境

### 1.7.2.1 Google Colaboratory

Python有许多不同的流行开发环境。在大多数情况下，本书将使用*Google Colaboratory*作为运行Python代码的环境。Google Colaboratory的官方网址是 https://colab.research.google.com/notebooks/intro.ipynb。

### 1.7.2.2 Visual Studio Code

Google Colaboratory深受希望探索数据集的数据科学家的欢迎。但Google Colaboratory不适合严肃的Python开发。最受欢迎的开发环境是*Visual Studio Code*。网址 https://insights.stackoverflow.com/survey/2019 展示了2019年排名前列的开发环境。

*Visual Studio Code*的官方网站是[https://code.visualstudio.com](https://code.visualstudio.com)。

## 1.8 *R* 编程语言

*R* 是一种专门用于统计分析的开源编程语言。根据网址[https://www.northeastern.edu/graduate/blog/most-popular-programming-languages/](https://www.northeastern.edu/graduate/blog/most-popular-programming-languages/)，*R* 是第八大最受欢迎的编程语言。

网址 https://www.r-project.org/ 是R的官方网站。R最受欢迎的开发环境是R Studio。R Studio的官方网站是 https://www.rstudio.com/。

## 1.9 用于市场和金融数据的网页抓取

进行统计分析最困难的部分之一是获取用于分析的数据。近年来，获取用于统计分析的数据变得容易得多。得益于互联网，现在获取数据更加便捷。许多网站拥有用户感兴趣的数据。

从互联网获取数据集通常有两种方式。第一种是通过网页抓取，即使用计算机程序或计算机语言读取网站来检索数据。

第二种方式是订阅数据提供商。大多数数据提供商以收费的方式销售特定数据。用户向数据提供商付费以检索其数据。用户会使用计算机程序或计算机语言向数据提供商请求特定数据。大多数数据提供商会标明特定价格下允许的请求频率、数据量和时间范围。许多数据提供商允许用户通过限制请求的频率、数据量和时间范围来试用其数据类型。政府数据提供商通常提供免费的数据集。

### 1.9.1 Microsoft Excel Power Query

Excel的Power Query是一项可以从互联网上抓取多种类型数据的功能。

在2021年4月25日，网址 https://www.slickcharts.com/ 显示了以下市场指数的余额。

我们可以使用Power Query来检索这些市场指数的余额。以下是使用Power Query进行此操作的步骤。

首先，转到“数据”选项卡并点击“自网站”按钮。

接下来，输入网址 https://www.slickcharts.com/。

接下来，选择“Table 0”，然后点击“转换数据”。

接下来，将列标题更改为 *Index*、*Value*、*Change* 和 *Percent Change*。

然后，点击 *Close & Load*。

数据即被保存在Excel中。

你可以通过在表格中选择一个单元格并单击鼠标右键来刷新数据。刷新是Power Query的一个功能。在此之前，完成此操作需要大量的VBA代码。现在，用户只需设置一次此刷新功能，而无需进行大量的VBA编程。
请注意，数据源是网址 [https://www.slickcharts.com/](https://www.slickcharts.com/)。

## 1.10 案例研究、谷歌式学习与主动学习法

Microsoft Excel是商业用户压倒性的默认首选程序。商业用户试图用Excel来满足他们所有的业务需求。大多数商业用户只使用了Excel可用功能中的一小部分，并且使用效率低下。主要问题在于，Excel是一个非常庞大、复杂的程序，这一点从市面上众多如“百科全书”般的厚重Excel书籍中可见一斑。大多数人不会从头到尾阅读一部百科全书。出于同样的原因，大多数人也不会从头到尾阅读这些“百科全书”式的Excel书籍。
学习Excel的最佳方式是将Excel应用于实际问题。“在实践中学习”是学习Excel的最佳方法。因此，本书将“一石二鸟”。本书将讨论统计学的概念，同时讨论如何使用Excel来实现这些统计概念。这种学习Excel的方法就是案例研究法。
本书将使用案例研究法来展示在Excel中能实现什么。众所周知，学习一个主题的最佳方式是主动学习而非被动学习。要主动学习，应始终针对所呈现的内容提出问题，然后在互联网上寻找答案，即通过谷歌搜索该主题。有经验的计算机程序员通常通过谷歌搜索来解决问题。

## 1.11 本书结构

本书分为七个部分。第一卷包括金融统计与投资组合分析。金融统计部分有21章，展示了如何将Excel VBA、Python和R用于金融统计分析。投资组合分析部分（包括5章）展示了如何使用Excel VBA进行投资组合分析。

第二卷题为*Microsoft Excel VBA、Python和R在金融衍生品、金融分析与机器学习中的应用*，包含23章，分为5个部分。它们是：Excel VBA；金融衍生品、Python的应用、金融衍生品的机器学习以及风险管理；财务管理；以及R程序在金融分析中的应用。

## 参考文献

- * 安德森，大卫·R，和斯威尼，丹尼斯·J，和威廉姆斯，托马斯·A，《商业与金融统计学》第14版，AbeBooks Seller，2020。
- * 库斯莱卡，迪克，和亚历山大，迈克尔。《Excel 2019 VBA高级编程》。Wiley，2019。
- * 李，C. F.，李，J. C.，和李，A. C.，《商业与金融统计学》，Springer学术出版社，第3版，2013。
- * 特勒斯，马特。《专业人员的Python：将Python作为第二语言学习》。BPB Publications，2019。
- * 威克姆，哈德利，和格罗勒蒙德，加勒特。《R语言数据科学：导入、整理、转换、可视化和建模数据》。O'Reilly Media，2017。

## 第一部分
## 金融统计

## 2.1 引言

学习统计学，我们需要做的第一步是收集数据，然后以表格或图表的形式呈现数据。数据收集的来源非常重要。在本章中，我们将展示如何收集数据，然后展示如何将数据以表格或图表的形式呈现。此外，我们还将展示如何使用Python从雅虎财经获取强生公司的数据，并将该数据呈现在图表中。在本节中，我们将展示如何从雅虎财经获取道琼斯工业平均指数、标普500指数和纳斯达克指数的数据并进行一些分析。

在本章的2.1节，我们讨论数据呈现，然后在2.2节讨论雅虎财经。第2.3节讨论市场指数，如道琼斯工业平均指数、标普500指数和纳斯达克指数。第2.4节探讨JSON数据格式。在2.5节，我们查看股票代码属性，第2.6节讨论历史数据。第2.7节讨论绘制这些历史数据的图表。在第2.8节，我们使用Python绘制强生公司的历史价格图表。最后，在2.9节，我们对本章进行总结。

## 2.2 数据呈现

统计学主要与数字相关。对一个数据集的完整统计分析包括数字和图表。很多时候，图表能让用户理解那些难以用数字捕捉的数据集。

在Microsoft Excel出现之前，制作专业外观的图表非常困难。Excel中有一个称为“图表向导”的功能，使制作图表变得容易。在本章中，我们将详细探讨图表向导。

直到最近，获取用于数据分析的市场、金融和经济数据一直非常困难。现在随着互联网的出现，获取用于数据分析的市场、金融和经济数据变得容易得多。获取市场和金融数据的首选地方是雅虎财经。雅虎财经的统一资源定位符或URL是 https://finance.yahoo.com/。URL https://www.verisign.com/en_US/website-presence/online/what-is-a-url/index.xhtml 更多地讨论了URL的定义。在本章中，我们将探讨如何从雅虎财经检索市场和金融数据。

## 2.3 雅虎财经

在本章中，我们将研究随时间变化的金融数据。分析随时间变化的金融数据最流行的技术是使用折线图。

在本章中，我们将分析苹果公司从2000年1月1日到2021年1月1日的股票价格。

获取金融数据最受欢迎的地方之一是雅虎财经。要获取苹果公司的历史股票价格，您需要访问 https://finance.yahoo.com/quote/AAPL/history。有趣的是，要获取强生公司的历史股票价格，您需要访问 https://finance.yahoo.com/quote/JNJ/history。要获取微软的历史价格，您需要访问 https://finance.yahoo.com/quote/MSFT/history。注意构建获取股票历史价格的URL的模式。

以下是从2000年1月1日到2021年1月1日获取AAPL历史股票价格的步骤：

- 1. 使用像Microsoft Edge、Firefox或Google Chrome这样的网络浏览器，转到位置 https://finance.yahoo.com/quote/AAPL/history。雅虎财经将向您显示可用的日期范围。AAPL可用的最早历史数据是1980年12月11日。在本例中，我们将使用Microsoft Edge网络浏览器。
- 2. 在网页顶部，设置感兴趣的日期范围。让我们将其设置为从2000年1月1日到2001年1月1日。
- 3. 单击“应用”按钮。
- 4. 在“应用”按钮下方，单击“下载”链接。
- 5. 历史文件将下载到Microsoft Edge的顶部。历史文件的名称是APPL.CSV。Microsoft Excel图标表示Microsoft Excel将默认打开APPL.CSV文件。

如果您转到工作表的底部，您会注意到从2000年1月1日到2021年1月1日，AAPL有5,285个历史价格。

![img/3d43132fc434376ae4bad2f2bc63ca59_32_0.png](img/3d43132fc434376ae4bad2f2bc63ca59_32_0.png)

除了从雅虎财经获取历史股票价格外，您还可以获取流行市场指数的历史价格，如道琼斯工业平均指数、标普500指数和纳斯达克指数。

## 2.4 市场指数

### 2.4.1 道琼斯工业平均指数

道琼斯工业平均指数历史价格的网络链接是 https://finance.yahoo.com/quote/^DJI/history。

### 2.4.2 标普500指数

标普500指数历史价格的网络链接是 https://finance.yahoo.com/quote/^GSPC/history。

### 2.4.3 纳斯达克指数

纳斯达克指数历史价格的网络链接是 https://finance.yahoo.com/quote/^IXIC/history。

## 2.5 JSON数据格式

计算机之间相互通信的首选方式是通过*应用程序接口*调用或API调用。URL https://blogs.mulesoft.com/biz/tech-ramblings-biz/what-are-apis-how-do-apis-work 更多地讨论了什么是API。通常，当一台计算机从另一台计算机请求数据时，请求数据的计算机会向拥有数据的计算机发送一个URL。创建请求URL通常有逻辑可循。这个请求URL就是一个API。

两台计算机之间需要就请求和返回的数据格式达成一致。长期以来，首选的返回数据格式是XML数据格式。现在，计算机之间发送数据的首选数据格式是JSON数据格式。这种偏好在URL https://www.infoworld.com/article/3222851/what-is-json-a-better-format-for-data-exchange.html 中进行了讨论。URL https://www.guru99.com/json-vs-xml-difference.html 讨论了JSON和XML之间的区别。

请求数据的计算机正在发出“API请求”。返回数据的计算机正在返回“API响应”或返回“JSON响应”，或返回“XML响应”。

### 2.5.1 Quandl数据提供商

互联网上的大多数数据提供商只返回JSON响应。少数为同一数据同时提供JSON响应和XML响应的数据提供商之一是*Quandl*。*Quandl*归纳斯达克所有。*Quandl*的URL是 https://www.quandl.com/。*Quandl*有免费数据和高级数据。

*Quandl*免费苹果公司历史数据的URL是 https://www.quandl.com/data/EOD/AAPL-Apple-Inc-AAPL-Stock-Prices-Dividends-and-Splits。

由于这只是免费数据，*Quandl*仅显示AAPL从2013年9月3日到2017年12月28日的历史价格。

#### 2.5.1.1 JSON数据格式

![img/3d43132fc434376ae4bad2f2bc63ca59_33_0.png](img/3d43132fc434376ae4bad2f2bc63ca59_33_0.png)

单击JSON标签会导致Quandl显示JSON API请求到JSON AAPL数据。

![img/3d43132fc434376ae4bad2f2bc63ca59_34_0.png](img/3d43132fc434376ae4bad2f2bc63ca59_34_0.png)

#### 2.5.1.2 美化JSON数据格式

查看JSON数据的首选网络浏览器是Firefox，因为它将JSON数据格式化为*美化格式*，以便人们可以更容易地阅读和理解数据。

![img/3d43132fc434376ae4bad2f2bc63ca59_34_1.png](img/3d43132fc434376ae4bad2f2bc63ca59_34_1.png)

AAPL的历史价格是*data*元素的一部分。*data*元素旁边的三个点表示该元素的子数据被隐藏。单击*data*元素旁边的灰色数组以查看AAPL历史价格。

![img/3d43132fc434376ae4bad2f2bc63ca59_35_0.png](img/3d43132fc434376ae4bad2f2bc63ca59_35_0.png)

#### 2.5.1.3 原始JSON数据格式

![img/3d43132fc434376ae4bad2f2bc63ca59_35_1.png](img/3d43132fc434376ae4bad2f2bc63ca59_35_1.png)

也可以通过在Firefox中单击*Raw Data*标签来查看AAPL的“原始”JSON数据集。

#### 2.5.1.4 XML数据格式

![img/3d43132fc434376ae4bad2f2bc63ca59_36_0.png](img/3d43132fc434376ae4bad2f2bc63ca59_36_0.png)

单击*XML*标签会导致Quandl显示XML API请求到XML AAPL数据。

![img/3d43132fc434376ae4bad2f2bc63ca59_36_1.png](img/3d43132fc434376ae4bad2f2bc63ca59_36_1.png)

对于XML数据，Microsoft Edge网络浏览器在格式化XML方面做得更好。

![img/3d43132fc434376ae4bad2f2bc63ca59_36_2.png](img/3d43132fc434376ae4bad2f2bc63ca59_36_2.png)

单击灰色箭头展开*data*元素以查看AAPL的历史价格。

## 2.6 股票代码属性

### 2.6.1 Yahoo! Finance API

URL `https://query1.finance.yahoo.com/v7/finance/quote?symbols=aapl` 是 Yahoo! Finance API，用于显示股票代码 AAPL 的属性。2020年9月10日凌晨，以下是 Firefox 中显示的股票代码 AAPL 的前26个属性。该 API 有时返回股票的74个属性，有时返回70个属性。属性的显示顺序是随机的；每次刷新，属性的顺序都会不同。

![](img/3d43132fc434376ae4bad2f2bc63ca59_37_0.png)

我们可以通过访问 Yahoo! Finance URL `https://finance.yahoo.com/quote/AAPL` 来确认这些属性的正确性。股票代码属性 *regularMarketPrice* 的值为117.32。这个价格与 URL `https://finance.yahoo.com/quote/AAPL` 显示的价格一致。股票代码属性 *preMarketPrice* 的值为117.88。这个价格也与 URL `https://finance.yahoo.com/quote/AAPL` 显示的价格一致。

股票代码属性 *regularMarketTime* 的值为1599681602。这个值是 *epoch* 时间（纪元时间）。访问 URL `https://www.epochconverter.com/`，我们可以看到 epoch 时间 1599681602 对应的是9月4日 下午4:00 DST（夏令时）。这个时间与 URL `https://finance.yahoo.com/quote/AAPL` 显示的9月9日 下午4:00 EDT（美国东部夏令时间）相符。

![](img/3d43132fc434376ae4bad2f2bc63ca59_38_0.png)

股票代码属性 *preMarketTime* 的值为1599738010。访问 URL `https://www.epochconverter.com/`，我们可以看到 epoch 时间 1599738010 对应的是9月10日 上午7:40 DST。这个时间与 URL `https://finance.yahoo.com/quote/AAPL` 显示的9月10日 上午7:40 EDT相符。

![](img/3d43132fc434376ae4bad2f2bc63ca59_38_1.png)

#### 2.6.1.1 Power Query

在配置 *Power Query* 之前，最好先在 Firefox 中查看一个 API，以理解 JSON 数据集的结构。理解 JSON 数据集的结构有助于指导我们如何配置 *Power Query*。我们可以看到，AAPL 股票代码的属性位于 *quoteResponse* 元素的第三层之下。

![](img/3d43132fc434376ae4bad2f2bc63ca59_39_0.png)

以下是检索股票代码 AAPL 所有属性的步骤。我们将通过创建两个 *Power Query* 查询，将这74个属性分成两个列表。

- (1) 在 *Data* 选项卡中点击 *From Web Page*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_39_1.png)

- (2) 输入 URL `https://query1.finance.yahoo.com/v7/finance/quote?symbols=aapl`。

![](img/3d43132fc434376ae4bad2f2bc63ca59_40_0.png)

- (3) Power query 首先向我们显示一个 *quoteResponse* 行。*quoteResponse* 行与上面显示的 JSON 数据集的第一个元素匹配。这就是为什么我们应该向下钻取 *Record* 这个词。

![](img/3d43132fc434376ae4bad2f2bc63ca59_40_1.png)

- (4) 我们应该持续向下钻取，直到看到 AAPL 股票代码的属性。看到属性后，点击 *Into Table*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_40_2.png)

- (5) 将查询名称更改为 TickerAttributesList1。

![](img/3d43132fc434376ae4bad2f2bc63ca59_41_0.png)

- (6) 由于属性是随机顺序传递的，让我们按升序对属性进行排序。点击 Name 字段中的下拉箭头，然后点击 Sort Ascending。

![](img/3d43132fc434376ae4bad2f2bc63ca59_41_1.png)

- (7) 下一步是将列表限制为37个属性。我们将通过保留列表中的前37个属性来实现。为此，在 *Home* 选项卡中点击 *Keep Top Rows*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_42_0.png)

- (8) 输入37。

![](img/3d43132fc434376ae4bad2f2bc63ca59_42_1.png)

- (9) 点击 *Close & Load*。注意，状态栏指示只有37个字段，这意味着只有37个属性。同时，请注意 *APPLIED STEPS* 部分正在跟踪我们应用于查询的手动步骤。

![](img/3d43132fc434376ae4bad2f2bc63ca59_42_2.png)

- (10) Excel 将查询加载到 Sheet2 中的一个 Excel 表中。它还显示了该 Excel 表正在使用的查询。现在让我们选择该 Excel 表并将其复制到单元格 D1。

![](img/3d43132fc434376ae4bad2f2bc63ca59_43_0.png)

- (11) 第二个 Excel 表导致创建了第二个重复查询。让我们通过右键点击第二个查询并选择 Edit 来编辑它。

![](img/3d43132fc434376ae4bad2f2bc63ca59_43_1.png)

Power query 将所有步骤记录在 APPLIED STEPS 部分。让我们通过点击下面显示的红色 X 来移除 Kept First Rows 步骤。同时，将查询重命名为 TickerAttributesList2，如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_44_0.png)

这次让我们保留底部37个属性。为此，在 Home 选项卡中点击 Keep Bottom Rows。注意，查询现在返回74行，而在步骤7中，它只返回70行。

![](img/3d43132fc434376ae4bad2f2bc63ca59_44_1.png)

- (14) 在 *Keep Bottom Rows* 窗口中输入37。

![](img/3d43132fc434376ae4bad2f2bc63ca59_45_0.png)

- (15) 点击 *Close & Load*。注意 *APPLIED STEPS* 区域中的 *Kept Last Rows* 和状态栏中的 *37 ROWS*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_45_1.png)

- (16) 点击 *Close & Load* 按钮后，第二个 Excel 表显示了股票代码 AAPL 的最后37个属性。同时，我们可以看到第二个查询被重命名为 *TickerAttributesList2*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_46_0.png)

#### 2.6.1.2 Power Query M 代码

在上一节中，我们执行了许多手动步骤来设置 *Power Query* 以检索 AAPL 的股票代码属性。为了避免对每个股票代码都这样做，我们将在本节中展示如何修改 AAPL 的 *Power Query*，以便我们可以轻松检索任何股票的股票代码属性。本质上，AAPL 的 *Power Query* 设置将成为股票代码的模板。

我们将设置它，以便可以在单元格 H1 中输入一个股票代码，然后让 *Power Query* 根据输入的股票代码检索其属性。所有手动步骤都记录在 *Power Query* 的脚本语言中，称为 *M Code*。我们将修改 *M Code*，以使用在单元格 H1 中输入的股票代码来检索该股票代码的属性。为此，*M Code* 将引用该单元格的区域名称。

- (1) 首先将单元格 H1 命名为 *Ticker*。为此，选择单元格 H1，然后在 *Name Box* 中输入“Ticker”。
    - a. 在单元格 G1 中输入值“Ticker:”。
    - b. 在单元格 H1 中输入值“MSFT”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_47_0.png)

- (2) 选择第一个 Excel 数据表，然后执行 Data → Get Data → Launch Power Query Editor。

![](img/3d43132fc434376ae4bad2f2bc63ca59_47_1.png)

- (3) 选择查询 TickerAttributeList1，然后点击 Advanced Editor。

![](img/3d43132fc434376ae4bad2f2bc63ca59_47_2.png)

- (4) 执行以下操作：
    - a. 添加第2行。第2行将检索工作表区域名称 *Ticker* 所指的关注股票代码，并将其存储在 *M Code* 变量 “ticker” 中。
    - b. 更新第3行。追加变量 “ticker” 将使 Yahoo! Finance API 变为动态。

![](img/3d43132fc434376ae4bad2f2bc63ca59_48_0.png)

- (5) 点击 *Continue*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_48_1.png)

- (6) 将隐私设置更改为“public”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_49_0.png)

- (7) 对 TickerAttributesList2 查询执行相同的操作。

![](img/3d43132fc434376ae4bad2f2bc63ca59_49_1.png)

- (8) 点击 Close and Load。

![](img/3d43132fc434376ae4bad2f2bc63ca59_50_0.png)

- (9) 在单元格 H2 中，输入以下 Excel 公式以检索股票价格，
    - a. `=XLOOKUP(G2,TickerAttributesList2[Name],TickerAttributesList2[Value],0)`

![](img/3d43132fc434376ae4bad2f2bc63ca59_50_1.png)

- (10) 在单元格 H3 中，输入以下 Excel 公式以检索市场时间，
    - a. `=XLOOKUP(G3,TickerAttributesList2[Name],TickerAttributesList2[Value],0)`

![](img/3d43132fc434376ae4bad2f2bc63ca59_51_0.png)

所有金融系统都以 GMT epoch 时间（即伦敦时间）报告时间。GMT 时间被称为协调世界时或 UTC 时间。

- (11) 单元格 H3 中的公式表示了单元格 H2 中 epoch 时间对应的伦敦时间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_51_1.png)

将 GMT/UTC 时间转换为纽约时间时，我们需要减去5小时或4小时，具体取决于是否处于夏令时。API `http://worldtimeapi.org/api/timezone/America/New_York` 指示了获取纽约时间所需的 UTC 调整。该 API 返回一个 JSON 响应。

当加载JSON响应时，请点击*关闭并加载到*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_52_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_52_1.png)

指向工作表2的单元格G10。

![](img/3d43132fc434376ae4bad2f2bc63ca59_53_0.png)

(12) 单元格H24中的 `utc_offset` 值是一个字符串。单元格H5中的公式将单元格H24转换为数字。

| 名称                     | 值                       | 名称                     | 值                       | 名称                     | 值                       |
|--------------------------|---------------------------|--------------------------|---------------------------|--------------------------|---------------------------|
| ask                      | 212.65                    | forwardPE                | 28.989595                 | regularMarketP           | 212.755                   |
| askSize                  | 9                         | fullExchangeName         | NasdaqGS                  | regularMarketT           | 1599748624                |
| averageDailyVolume10Day  | 43602442                  | gmtOffsetMilliseconds    | -14400000                 | GMT Time                 | Sep-10-20 02:37:04 PM     |
| averageDailyVolume3Month | 35811771                  | language                 | en-US                     | utc_offset               | New_York(Value)...)       |
| bid                      | 212.55                    | longName                 | Microsoft Corporation     | Name                     | Value                     |
| bidSize                  | 9                         | market                   | us_market                 | abbreviation             | EDT                       |
| bookValue                | 15.626                    | marketCap                | 1.61006E+12               | client_ip                | 193.56.116.7              |
| currency                 | USD                       | marketState              | REGULAR                   | datetime                 | 2020-09-10T12:06:18.581122-04:00 |
| displayName              | Microsoft                 | messageBoardId           | finmb_21835               | day_of_week              | 4                         |
| earningsDate             | 1599696000                | priceEpsCurrentYear      | 32.93421                  | day_of_year              | 254                       |
| earningsTimestamp        | 1595434164                | priceHint                | 2                         | dst                      | TRUE                      |
| earningsTimestampEnd     | 1603743400                | priceToBook              | 13.615449                 | dst_from                 | 2020-03-08T07:00:00+00:00 |
| earningsTimestampStart   | 1603310400                | quoteSourceName          | Nasdaq Real Time Price    | dst_offset               | 3600                      |
| epsCurrentYear           | 6.46                      | quoteType                | EQUITY                    | dst_until                | 2020-11-01T06:00:00+00:00 |
| epsForward               | 7.34                      | region                   | US                        | raw_offset               | -18000                    |
| epsTrailingTwelveMonths  | 5.76                      | regularMarketChange      | 1.4650116                 | timezone                 | America/New_York          |
| esgPopulated             | FALSE                     | regularMarketChangePercent | 0.69336534             | unixtime                 | 1599753978                |
| exchange                 | NMS                       | regularMarketDayHigh     | 214.73                    | utc_datetime             | 2020-09-10T16:06:18.581122+00:00 |
| exchangeDataDelayedBy    | 0                         | regularMarketDayRange    | 210.77 - 214.73           | utc_offset               | -04:00                    |
| exchangeTimezoneName     | America/New_York          | regularMarketDayLow      | 210.77                    | week_number              | 37                        |
| exchangeTimezoneShortName | EDT                      | regularMarketOpen        | 212.9                     |                          |                           |
| fiftyDayAverage          | 212.57915                 | regularMarketPreviousClose | 211.29                 |                          |                           |
| fiftyDayAverageChange    | 0.17085266                | regularMarketPrice       | 212.755                   |                          |                           |
| fiftyDayAverageChangePercent | 0.000803713          | regularMarketTime        | 1599748624                |                          |                           |
| fiftyTwoWeekHigh         | 232.86                    | regularMarketVolume      | 7692824                   |                          |                           |

(13) 下图显示了纽约时间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_54_0.png)

#### 2.6.1.3 Microsoft Excel 股票代码属性模板

我们已经投入了大量手动时间和精力来设置 3 个 *Power查询* 以检索股票代码的属性。我们进行了配置，使得 *Power查询* 将根据区域名称检索该股票代码的属性。

## 亚马逊股票代码属性

本节中，我们将检索亚马逊在2020年9月10日的股票代码属性。亚马逊的股票代码是 *AMZN*。

(1) 在单元格 H1 中，输入 *AMZN*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_54_1.png)

(2) 在 *数据* 选项卡中，点击 *全部刷新*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_54_2.png)

(3) 刷新后，以下是2020年9月10日星期四 AMZN 的股票代码属性。

![](img/3d43132fc434376ae4bad2f2bc63ca59_55_0.png)

我们可以通过访问 [https://finance.yahoo.com/quote/amzn](https://finance.yahoo.com/quote/amzn) 来确认 AMZN 的股票代码属性是否正确。

## 强生公司股票代码属性

本节将使用我们创建的Microsoft Excel股票代码属性模板来检索强生公司的股票代码属性。强生公司的股票代码是JNJ。为此，请在单元格 H1 中输入股票代码 JNJ，然后点击 *数据* 选项卡中的 *全部刷新*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_56_0.png)

我们可以通过访问 https://finance.yahoo.com/quote/jnj 来确认 JNJ 的股票代码属性是否正确。

## 2.7 历史数据

### 2.7.1 Yahoo! Finance API

在本节中，我们将演示 Yahoo! Finance 历史数据 API。以下是返回苹果公司从2000年1月1日至2021年1月1日每日历史价格的URL。

https://query1.finance.yahoo.com/v8/finance/chart/AAPL?symbol=AAPL&period1=946702800&period2=1609459200&interval=1d

下图显示了在Microsoft Edge网页浏览器中苹果公司的JSON数据集。Microsoft Edge显示的是未格式化的苹果公司JSON数据集；这使得审查和分析该数据集变得非常困难。

![](img/3d43132fc434376ae4bad2f2bc63ca59_56_1.png)

下图显示了在Firefox网页浏览器中的苹果公司JSON数据集。

![](img/3d43132fc434376ae4bad2f2bc63ca59_57_0.png)

Firefox会自动检测JSON数据集。一旦检测到JSON数据集，它会将其格式化为人类可读的形式，如上所示。它还会在包含子元素的元素旁边放置一个水平或垂直的灰色箭头。例如，*timestamp* 元素左侧有一个水平灰色箭头；这表明 *timestamp* 元素下有子元素。点击水平灰色箭头可以查看 *timestamp* 元素的子元素。此外，在 *timestamp* 元素旁边的方括号内有三个点；这也表明该元素下有子元素。

当子元素显示时，水平箭头会变成垂直灰色箭头。每个子元素都从0开始编号；这使得识别每个子元素更加容易。元素 *adjclose* 有一个垂直灰色箭头，表示所有子元素都已显示。

### 2.7.2 纪元时间

苹果公司的 Yahoo! Finance API 使用纪元时间来表示数据集的期间1和期间2。请访问网址 https://www.maketecheasier.com/what-is-epoch-time/ 了解更多关于纪元时间的信息。对于期间1，我们使用了纪元时间 946702800 来表示2000年1月1日，上午12:00:00。对于期间2，我们使用了 1609459200 来表示2021年1月1日，上午12:00:00。请访问网址 https://www.epochconverter.com/ 在纪元时间和常规时间之间进行转换。

需要注意的是，*纪元时间* 基于格林尼治标准时间（GMT时间）。伦敦位于GMT时区。所有其他时区都必须根据GMT时间进行调整。要获得纽约市时间，需要在给定的GMT时间基础上减去5或4小时。调整4或5小时取决于日期是否处于夏令时。网址 https://www.epochconverter.com/timezones 有一个表格，列出了全球所有主要城市的GMT时间调整。

![](img/3d43132fc434376ae4bad2f2bc63ca59_57_1.png)## 2.7.3 Power Query

我们将使用 *Power Query* 在 Microsoft Excel 中检索、格式化并理解一个 JSON 数据集。*Power Query* 自 Microsoft Excel 2016 起成为一项标准功能。*Power Query* 是*数据*选项卡中*获取和转换数据*部分的一部分。

![](img/3d43132fc434376ae4bad2f2bc63ca59_58_0.png)

Apple Inc. 的 JSON 数据集庞大且复杂。我们将使用 Firefox 来帮助指导我们如何配置 *Power Query* 以检索 AAPL 的历史价格。经验不足的 *Power Query* 用户可能会尝试创建一个查询来同时检索日期和价格；这是一种错误的方法。应该为日期和价格分别创建查询。我们将在 *Power Query* 中配置两个查询。一个查询用于检索日期，一个查询用于检索价格。创建这两个查询后，我们将再创建一个查询来合并日期查询和价格查询。

Firefox 中 AAPL JSON 数据集的以下视图将帮助我们指导配置 *Power Query* 来检索日期。

![](img/3d43132fc434376ae4bad2f2bc63ca59_58_1.png)

Firefox 中 AAPL JSON 数据集的以下视图将帮助我们指导配置 *Power Query* 来检索历史价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_58_2.png)

Firefox 中 AAPL JSON 数据集的以下视图将帮助我们指导配置 *Power Query* 来检索历史价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_58_3.png)

#### 2.7.3.1 日期查询

以下是配置 Power Query 以检索 AAPL 历史日期的步骤：

- (1) 在“数据”选项卡中，单击“自网站”按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_59_0.png)

- (2) 输入 URL 以检索 AAPL 的历史价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_59_1.png)

- (3) 右键单击“Record”并选择“向下钻取”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_59_2.png)

- (4) 右键单击“List”并选择“向下钻取”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_59_3.png)

请注意，*Power Query* 视图模拟了 Firefox 视图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_60_0.png)

- (5) 右键单击 *Record* 并选择 *向下钻取*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_60_1.png)

- (6) 右键单击 *timestamp* 并选择 *向下钻取*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_60_2.png)

请注意，*Power Query* 视图模拟了 Firefox 视图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_60_3.png)

- (7) 单击 *“转到表”* 按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_61_0.png)

请注意，*Power Query* 中的前 10 个 Epoch 时间与 Firefox 视图匹配。

![](img/3d43132fc434376ae4bad2f2bc63ca59_61_1.png)

- (8) 单击 *“确定”*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_61_2.png)

- (9) 双击“Column1”字段名并将其重命名为“EpochTime”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_62_0.png)

### 自定义查询列

现在让我们创建一个自定义查询列，将 epoch 时间转换为常规时间。

- (1) 在“添加列”选项卡中，单击“自定义列”按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_62_1.png)

- (2) 首先，将新列命名为 Date。其次，输入公式：

```
#datetime(1970,1,1,0,0,0)+#duration(0,-5,0,[EpochTime])
```

注意公式中的 -5。这是为了将 GMT 时间转换为纽约时间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_63_0.png)

- (3) 将查询重命名为 Date。

![](img/3d43132fc434376ae4bad2f2bc63ca59_63_1.png)

### 索引列

现在我们将向日期查询添加一个索引列。这是必要的，因为稍后我们将需要合并日期查询和价格查询。

以下是 timestamp 子项的索引列的指向。

![](img/3d43132fc434376ae4bad2f2bc63ca59_63_2.png)

单击“添加列”选项卡上的“索引列”按钮，向日期查询添加索引列。

![](img/3d43132fc434376ae4bad2f2bc63ca59_64_0.png)

下方显示最终的 Date 查询。

![](img/3d43132fc434376ae4bad2f2bc63ca59_64_1.png)

| EpochTime | Date | Index |
|---|---|---|
| 946909800 | 1/3/2000 9:30:00 AM | 0 |
| 946996200 | 1/4/2000 9:30:00 AM | 1 |
| 947082600 | 1/5/2000 9:30:00 AM | 2 |
| 947169000 | 1/6/2000 9:30:00 AM | 3 |
| 947255400 | 1/7/2000 9:30:00 AM | 4 |
| 947341800 | 1/8/2000 9:30:00 AM | 5 |
| 947428200 | 1/11/2000 9:30:00 AM | 6 |
| 947514600 | 1/12/2000 9:30:00 AM | 7 |
| 947601000 | 1/13/2000 9:30:00 AM | 8 |
| 947687400 | 1/14/2000 9:30:00 AM | 9 |
| 947773800 | 1/18/2000 9:30:00 AM | 10 |
| 947860200 | 1/19/2000 9:30:00 AM | 11 |
| 947946600 | 1/20/2000 9:30:00 AM | 12 |
| 948033000 | 1/21/2000 9:30:00 AM | 13 |

#### 2.7.3.2 价格查询

以下是如何创建价格查询的步骤。起点是上文讨论的已完成日期查询。

- (1) 在 *查询* 部分中右键单击，并选择正确的 *最近使用的源*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_65_0.png)

- (2) 右键单击 *Record* 并选择 *向下钻取*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_65_1.png)

- (3) 右键单击 *List* 并单击 *向下钻取*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_65_2.png)

- (4) 右键单击 *Record* 并单击 *向下钻取*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_66_0.png)

- (5) 右键单击 *Record* 并单击 *向下钻取*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_66_1.png)

请注意，*Power Query* 模拟了 Firefox。*Power Query* 有三个记录。Firefox 有三个类似的元素。

![](img/3d43132fc434376ae4bad2f2bc63ca59_66_2.png)

- (6) 右键单击 *adjclose* 并单击 *向下钻取*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_66_3.png)

请注意，Power Query 模拟了 Firefox。

![](img/3d43132fc434376ae4bad2f2bc63ca59_67_0.png)

- (7) 右键单击 *Record* 并选择 *向下钻取*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_67_1.png)

- (8) 右键单击 *adjclose* 并选择 *记录到表*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_67_2.png)

- (9) 右键单击 *List* 并选择 *向下钻取*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_68_0.png)

- (10) 在“转换”选项卡中单击“转到表”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_68_1.png)

- (11) 单击 *“确定”*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_68_2.png)

- (12) 将列和查询重命名为“AdjClose”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_69_0.png)

### 索引列

现在我们将向价格查询添加一个索引列；这是必要的，因为稍后我们将需要合并价格查询和日期查询。以下是 *adjclose* 子项的索引列的指向。

![](img/3d43132fc434376ae4bad2f2bc63ca59_69_1.png)

单击 *“添加列”* 选项卡上的 *“索引列”* 按钮，向日期查询添加索引列。

![](img/3d43132fc434376ae4bad2f2bc63ca59_70_0.png)

下方显示最终的 *AdjClose* 查询。

![](img/3d43132fc434376ae4bad2f2bc63ca59_70_1.png)

#### 2.7.3.3 合并查询

我们现在将创建一个新查询，其中包含日期和价格两列。新查询将使用“date”和“price”查询。

## 2.7 历史数据

- (1) 从 *“开始”* 选项卡，单击 *“将查询合并为新查询”*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_71_0.png)

- (2) 指示 *Date* 和 *AdjClose* 查询将被合并。*Date* 查询应作为顶部查询。选择两个查询中的 *Index* 列，以指示这些是用于合并两个查询的列。

![](img/3d43132fc434376ae4bad2f2bc63ca59_71_1.png)

单击展开列按钮以展开 *AdjClose* 列。

![](img/3d43132fc434376ae4bad2f2bc63ca59_72_0.png)

取消选择 *Index* 列，取消选择 *使用原始列名作为前缀*，然后单击 *“确定”* 按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_72_1.png)

- (5) 让我们先查看最近的日期。为此，单击 *Index* 字段上的下拉箭头，然后选择 *降序排序*。我们还将 *AdjClose.1* 重命名为 *AdjClose*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_73_0.png)

- (6) 我们将通过选择这些列，然后右键单击 *Index* 列并选择 *删除列* 来移除 *EpochTime* 和 *Index* 列。

![](img/3d43132fc434376ae4bad2f2bc63ca59_73_1.png)

(7) 让我们通过右键单击“Date”列，然后点击“Date”类型，将“Date”列更改为日期类型，如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_74_0.png)

(8) 让我们通过右键单击“Price”列，然后点击“Decimal Number”类型，将“Price”列更改为小数类型，如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_74_1.png)

(9) 将查询重命名为 *HistoricalPrice*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_75_0.png)

#### 2.7.3.4 将数据加载到 Microsoft Excel 工作表

点击 *主页* 选项卡上的 *关闭并加载*，将数据加载到 Excel 工作表中。

![](img/3d43132fc434376ae4bad2f2bc63ca59_75_1.png)

将填充三个 Excel 工作表，每个查询对应一个。Excel 首先会显示包含 *HistoricalPrice* 查询数据的工作表。查询数据被填充到一个 Excel 表格中。当 Excel 表格被选中时，Excel 会指示该表格使用的是哪个查询。下图显示工作表 *HistoricalPrice* 包含 *HistoricalPrice* 查询的数据。

![](img/3d43132fc434376ae4bad2f2bc63ca59_76_0.png)

下图显示工作表 *AdjClose* 包含 *Price* 查询的数据。

![](img/3d43132fc434376ae4bad2f2bc63ca59_76_1.png)

下图显示工作表 *Date* 包含 *Date* 查询的数据。

![](img/3d43132fc434376ae4bad2f2bc63ca59_76_2.png)

我们可以访问 URL https://finance.yahoo.com/quote/AAPL/history 来确认 *Power Query* 提供的 2020 年 12 月 23 日至 2020 年 12 月 31 日的价格是否正确。

![](img/3d43132fc434376ae4bad2f2bc63ca59_77_0.png)

如上所示，雅虎财经的 AAPL 价格与 *Power Query* 的 AAPL 价格一致。

### 2.7.4 Python

#### 2.7.4.1 Python 库

雅虎财经历来是获取金融数据的首选之地。我们可以从许多 Python 库都从雅虎财经抓取市场和金融数据这一点看出。以下是三个流行的雅虎财经 Python 库：

- 1. 雅虎财经 Python 库 "Yahoo_Fin"。URL http://theautomatic.net/yahoo_fin-documentation/ 有更多关于此库的详细信息。
- 2. 雅虎财经 Python 库 "yfinance"。URL https://aroussi.com/post/python-yahoo-finance 有更多关于此库的详细信息。
- 3. 雅虎财经 Python 库 "yahooquery"。URL https://yahooquery.dpguthrie.com/ 有更多关于此库的详细信息。

#### 2.7.4.2 用于安装库的 PIP Python 命令

使用 *Python pip* 命令在你的计算机上安装任何 *Python* 库。下图展示了如何安装 *yfinance* Python 库。

```
C:\>pip install yfinance
Collecting yfinance
  Using cached yfinance-0.1.54.tar.gz (19 kB)
Requirement already satisfied: pandas>=0.24 in c:\python\lib\site-packages (from yfinance) (1.1.1)
Requirement already satisfied: numpy>=1.16.5 in c:\python\lib\site-packages (from yfinance) (1.19.1)
Requirement already satisfied: requests>=2.20 in c:\python\lib\site-packages (from yfinance) (2.24.0)
Collecting multitasking>=0.0.7
  Using cached multitasking-0.0.9.tar.gz (8.1 kB)
Requirement already satisfied: pytz>=2017.2 in c:\python\lib\site-packages (from pandas>=0.24->yfinance) (2020.1)
Requirement already satisfied: python-dateutil>=2.7.3 in c:\python\lib\site-packages (from pandas>=0.24->yfinance) (2.8.1)
Requirement already satisfied: urllib3!=1.25.0,!=1.25.1,<1.26,>=1.21.1 in c:\python\lib\site-packages (from requests>=2.20->yfinance) (1.25.10)
Requirement already satisfied: idna<3,>=2.5 in c:\python\lib\site-packages (from requests>=2.20->yfinance) (2.10)
Requirement already satisfied: chardet<4,>=3.0.2 in c:\python\lib\site-packages (from requests>=2.20->yfinance) (3.0.4)
Requirement already satisfied: certifi>=2017.4.17 in c:\python\lib\site-packages (from requests>=2.20->yfinance) (2020.6.20)
Requirement already satisfied: six>=1.5 in c:\users\johnl\appdata\roaming\python\python38\site-packages (from python-dateutil>=2.7.3->pandas>=0.24->yfinance) (1.15.0)
Using legacy 'setup.py install' for yfinance, since package 'wheel' is not installed.
Using legacy 'setup.py install' for multitasking, since package 'wheel' is not installed.
Installing collected packages: multitasking, yfinance
    Running setup.py install for multitasking ... done
    Running setup.py install for yfinance ... done
Successfully installed multitasking-0.0.9 yfinance-0.1.54
C:\>
```

以下 Python pip 命令安装 openpyxl Python 库。此库是将 Python 数据保存到 Microsoft Excel 工作簿所必需的。

![](img/3d43132fc434376ae4bad2f2bc63ca59_78_0.png)

#### 2.7.4.3 Python 代码

以下是在 Visual Studio Code 中开发的 Python 代码，它使用 yfinance Python 库来检索某个股票代码的历史价格。Python 代码包含用户输入，以指示要检索哪个股票代码以及日期范围。

```python
#Python libraries
import yfinance # library to refrieve market data from Yahoo! finance
import openpyxl # library to save panda dataframes to Microsoft Excel files
import os # library used to find path
import datetime # library used for date manipulations

#initialize start date and end date
previousday = datetime.date.today()-datetime.timedelta(days=1)# get the date of previous day
Default_end = previousday.strftime("%Y-%m-%d") # change the format of the default datetime
years_ago = datetime.date.today()-datetime.timedelta(days=20 * 365)
Default_start = years_ago.strftime("%Y-%m-%d")

# request user input
# set default values if users does not enter a value
Ticker = input('Please enter ticker(Default = AAPL-->') or 'AAPL'
StartDate = input('Enter start date(Default = 20 Years ago, ' + Default_start + '-->)' or Default_start
EndDate = input('Enter end date(Default = Yesterday, ' + Default_end + '-->)') or Default_end
Time_interval = input('Enter date interval(1d,1wk,1mo Default = 1d-->') or '1d'
print("")

#display long name for ticker
ticker = yfinance.Ticker(Ticker)
Ticker_info = ticker.info
print ("Downloading historical prices for " + Ticker_info['longName'] )

dir_path = os.path.dirname(os.path.realpath(__file__))
ExcelFileName = Ticker + '_' + Time_interval + '_' + StartDate + '_to_' + EndDate + '.xlsx'

#prep historical data
tickerhistory=yfinance.download(Ticker,start=StartDate,end=EndDate,interval = Time_interval)
tickerhistory = tickerhistory.sort_index(ascending=0) # show most current date first
tickerhistory = tickerhistory.dropna()
tickerhistory["ticker"] = Ticker
tickerhistory.to_excel(ExcelFileName) #save historical data to Excel file

print("")
print(str( "{:,}".format(len(tickerhistory))) + " historical prices retrieved.")
print (ExcelFileName )
print('Saved to ' + dir_path)
print("")
```

#### 2.7.4.4 Python 输出

![](img/3d43132fc434376ae4bad2f2bc63ca59_79_0.png)

上图是上述 *Python* 代码的 *Python* 输出。请注意，为了获取 AAPL 在 2020 年 8 月 19 日的价格，我们必须输入 2020 年 8 月 20 日作为结束日期。历史文件以 Microsoft Excel 文件的形式保存在与 *Python* 代码相同的文件夹中。

打开 Microsoft Excel 文件 *AAPL_1d_2000-01-01_to_2020-08-19.xlsx*，我们可以看到 AAPL 在 2020 年 8 月 19 日和 2020 年 8 月 18 日的历史价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_79_1.png)

## 2.8 绘制历史数据图表

### 2.8.1 Microsoft Excel 365 图表向导

我们将使用 Excel 的 *图表向导* 来绘制 AAPL 的历史股票价格图表。*图表向导* 将使我们能够快速创建 AAPL 历史股票的时间序列图。我们将使用上面显示的 AAPL 历史数据集。

- 1. 在选中单元格 "a1" 的情况下，点击“插入”选项卡中的“插入折线图或面积图”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_80_0.png)

- 2. 点击第一个二维折线图选项。Excel 将自动创建一个折线图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_80_1.png)

(3) 右键单击图表，然后点击 *移动图表*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_81_0.png)

(4) 选择 *新工作表* 并输入 AAPL。

![](img/3d43132fc434376ae4bad2f2bc63ca59_81_1.png)

- 新工作表：AAPL
- 对象位于：HistoricalPrice

(5) 从“图表设计”选项卡中选择布局 10。

![](img/3d43132fc434376ae4bad2f2bc63ca59_82_0.png)

(6) 选择 *编辑文本*。将文本更改为“日期”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_83_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_83_1.png)

(7) 选择 *编辑文本*。将文本更改为“价格”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_84_0.png)

(8) 选择 *编辑文本*。将文本更改为“苹果公司”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_84_1.png)

以下是 *苹果公司* 的时间序列图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_85_0.png)

请注意，公式栏显示图表的数据源来自 *HistoricalPrice* 工作表。

### 2.8.2 Power Query M 代码

当我们执行上面的 *Power Query* 手动步骤时，*Power Query* 将这些步骤记录在一种名为 *M Code* 的语言中。在本节中，我们将调整 *M Code* 来检索亚马逊公司（Amazon.com, Inc）的历史股价。亚马逊公司的股票代码是 AMZN。

(1) 从 *数据* 选项卡中选择 获取数据 → 启动 Power Query 编辑器。

![](img/3d43132fc434376ae4bad2f2bc63ca59_86_0.png)

(2) 要编辑 *Date* 查询的 *M Code*，请选中 *Date* 查询，然后点击 *高级编辑器*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_86_1.png)

(3) 在第 2 行，将 *AAPL* 代码更改为 *TSLA*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_87_0.png)

(4) 要编辑 *AdjClose* 查询的 *M Code*，请选中 *AdjClose* 查询并点击 *高级编辑器*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_87_1.png)

(5) 在第 2 行，将 *AAPL* 代码更改为 *TSLA*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_87_2.png)

(6) 选择 *HistoricalPrice* 查询。请注意，AMZN 的价格会自动更新。无需更新 *HistoricalPrice* 查询，因为此查询依赖于 *Date* 和 *AdjClose* 查询。

![](img/3d43132fc434376ae4bad2f2bc63ca59_88_0.png)

我们可以通过访问 https://finance.yahoo.com/quote/AMZN/history 来确认此 *HistoricalPrice* 中的 TSLA 价格是正确的。
此示例表明，我们可以使用 AAPL 的 *Power Query* 设置作为模板，来检索其他代码的历史价格。

(7) 点击 *加载*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_88_1.png)

(8) 选择 *HistoricalPrice* 中的单元格“A7”，然后右键单击并点击 *刷新*。请注意，刷新前单元格“A7”显示的是 AAPL 2020 年 12 月的价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_89_0.png)

刷新后，单元格“B2”显示的是 AMZN 2020 年 12 月 31 日的价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_89_1.png)

# 2 数据收集、展示与 Yahoo! Finance

(9) 回到 AAPL 图表，我们可以看到它现在显示的是 AMZN 的历史价格。让我们通过右键单击图表标题并选择 *编辑文本* 来更改图表标题。将图表标题输入为“Amazon.com Inc”。将底部的工作表标签更改为 AMZN。

![](img/3d43132fc434376ae4bad2f2bc63ca59_90_0.png)

## 2.9 使用 Python 绘制强生公司历史价格

以下 Python 代码（在 Google Colab 中开发）将绘制强生公司 5 年的历史价格：

```
[23] pip install yfinance
```

```
[24] pip install requests
```

```
[25] pip install bs4
```

```
[26] #Last Update:Apr-10-2021
import yfinance as yf
import matplotlib.pyplot as plt
import numpy as np
import datetime as dt#get current date
import pandas as pd
from bs4 import BeautifulSoup
from google.colab import files
```

```
[27] #url: url that beautifulsoup will analyze
#beautifulsoup html will not look like source
#review beautifulsoup module to use find and findall
def html_to_beautifulsoup(url):
    response = requests.get(url)
    html = response.content
    soup = BeautifulSoup(html, 'lxml')
    return soup

#soup_html: soup html is not same as source html
def yahoo_description(soup_html):
    #element that has ticker description
    element = soup_html.find('p',class_='D(ib) Fz(14px)')
    return element.text
```

## 2.9 使用 Python 绘制强生公司历史价格

```
[41] #graph historical values of ticker
def graph_ticker(Ticker, time_interval, start_t, end_t):
    Data=yf.download(Ticker,start=start_t,end=end_t,interval = time_interval)
    AdjClose=Data['Adj Close']
    Dr= AdjClose.dropna()
    soup_html = html_beautifulsoup("https://finance.yahoo.com/quote/" + Ticker)

    #graph ticker
    plt.figure(figsize=(10,6))
    plt.style.use('seaborn-whitegrid')#set the background to be grid
    plt.xticks(rotation=90)# rotate the ylim so that it does not look too tight
    plt.title(start_t+' to '+end_t,fontsize=16)
    plt.suptitle(yahoo_description(soup_html),fontsize=24)

    plt.plot(Dr)

    plt.legend(labels =['Ticker Value'],fontsize=15, loc=8)
    plt.ylabel('Value',fontsize=13)
    plt.xlabel('Date',fontsize = 13)

    print("")
    print("")

    plt.show()

    #print data set
    Dr = pd.DataFrame(Dr)
    Dr = Dr.sort_values(by='Date', ascending=False)
    pd.set_option('display.max_rows', None)
    Dr = Dr['Adj Close'].round(decimals=2) # rounding results in a series
    Dr = pd.DataFrame(Dr) # convert to dataframe to print header
    print(Dr)

    #Download data as CSV
    Dr.to_csv('flowchart.csv')
    files.download('flowchart.csv')
```

```
[42] #initialize dates
previousday = dt.date.today()-dt.timedelta(days=1)# get the date of previous day
Default_end = previousday.strftime("%Y-%m-%d") # change the format of the default datetime
years_ago = dt.date.today()-dt.timedelta(days=5 * 365)
Default_start = years_ago.strftime("%Y-%m-%d")

# request user input
# set default value if users does not enter a value
Ticker = input('Please enter ticker(Default = JNJ)-->') or 'JNJ'
Start = input('Enter start date(Default = 5 Years ago, '+ Default_start + ')-->') or Default_start
End = input('Enter end date(Default = Yesterday, '+ Default_end + ')-->') or Default_end
T_interval = input('Enter date interval(1d,1wk,1mo Default = 1mo)-->') or '1mo'

Please enter ticker(Default = JNJ)-->JNJ
Enter start date(Default = 5 Years ago, 2016-04-11)-->2016-04-11
Enter end date(Default = Yesterday, 2021-04-09)-->2021-04-09
Enter date interval(1d,1wk,1mo Default = 1mo)-->1mo
```

```
print("")
graph_ticker(Ticker, T_interval,Start,End)
print("")
```

[*********************100%***********************] 1 of 1 completed

![](img/3d43132fc434376ae4bad2f2bc63ca59_91_0.png)

| 日期 | 调整收盘价 |
|------------|-----------|
| 2021-04-01 | 161.25    |
| 2021-03-01 | 164.35    |
| 2021-02-01 | 127.18    |
| 2021-01-01 | 162.12    |
| 2020-12-01 | 163.59    |
| 2020-11-01 | 142.79    |
| 2020-10-01 | 135.32    |
| 2020-09-01 | 115.04    |
| 2020-08-01 | 150.41    |
| 2020-07-01 | 113.31    |
| 2020-06-01 | 137.88    |
| 2020-05-01 | 143.39    |
| 2020-04-01 | 146.09    |
| 2020-03-01 | 127.68    |
| 2020-02-01 | 133.18    |
| 2020-01-01 | 144.03    |
| 2019-12-01 | 145.13    |
| 2019-11-01 | 132.11    |
| 2019-10-01 | 126.87    |
| 2019-09-01 | 138.61    |
| 2019-08-01 | 122.42    |
| 2019-07-01 | 125.23    |
| 2019-06-01 | 132.83    |
| 2019-05-01 | 122.79    |
| 2019-04-01 | 133.75    |
| 2019-03-01 | 132.41    |
| 2019-02-01 | 117.36    |
| 2019-01-01 | 125.22    |
| 2018-12-01 | 157.13    |
| 2018-11-01 | 137.35    |
| 2018-10-01 | 130.89    |
| 2018-09-01 | 133.29    |
| 2018-08-01 | 125.10    |
| 2018-07-01 | 146.29    |
| 2018-06-01 | 112.70    |
| 2018-05-01 | 123.07    |
| 2018-04-01 | 116.42    |
| 2018-03-01 | 118.15    |
| 2018-02-01 | 117.29    |
| 2018-01-01 | 126.60    |
| 2017-12-01 | 118.28    |
| 2017-11-01 | 126.87    |
| 2017-10-01 | 126.94    |
| 2017-09-01 | 118.38    |
| 2017-08-01 | 119.77    |
| 2017-07-01 | 118.48    |
| 2017-06-01 | 119.70    |
| 2017-05-01 | 118.45    |
| 2017-04-01 | 110.98    |
| 2017-03-01 | 111.95    |
| 2017-02-01 | 109.12    |
| 2017-01-01 | 101.12    |
| 2016-12-01 | 103.07    |
| 2016-11-01 | 98.70     |
| 2016-10-01 | 102.86    |
| 2016-09-01 | 105.96    |
| 2016-08-01 | 105.13    |
| 2016-07-01 | 120.52    |
| 2016-06-01 | 106.56    |

## 2.10 总结

统计学主要与数据和数字相关联。对数据集的完整统计分析包括数字和图形。在本章中，我们展示了如何在 Excel 和 Python 中绘制数据集。

统计分析中经常不被讨论的一个方面是为统计分析获取数据的困难过程。Excel、Python 和互联网使获取统计数据的分析过程变得更加容易。我们讨论了关于如何自动化获取市场数据的这些技术和概念。在 Excel 中，我们讨论了如何使用 Power Query 从 Yahoo! Finance 和 Quandl 获取市场数据。在 Python 中，我们演示了如何使用 Python 库获取市场数据。

本章发布并演示了使用 Python 代码从 Yahoo! Finance 检索和绘制 5 年历史数据。

## 参考文献

- Anderson, David R., Sweeney, Dennis J., and Williams, Thomas A., Statistics for Business and Financial Economics 14th edtion, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. "Excel 2019 Power Programming With Vba.", Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. "Python for Professionals: Learning Python as a Second Language.", BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. "R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.", O'Reilly Media, 2017.

## 3 直方图、收益率与财务报表

### 3.1 引言

在本章中，我们关注股票月度收益率的离散程度及其总体分布位置。我们将使用*直方图*来分析股票月度股价收益率的离散程度和分布位置，并探讨如何自动获取股票的财务报表。

本章3.2节将讨论收益率。接着，我们在3.3节介绍直方图。3.4节将使用Python创建强生公司的收益率直方图。3.5节我们将研究财务报表，最后在3.6节对本章进行总结。

### 3.2 收益率

假设P1是股票在上一年最后一个交易日的价格，P2是股票在当前月最后一个交易日的价格。那么，月度收益率将按以下公式计算：

$$\text{月度收益率} = (P2 - P1)/P1.$$

上述月度收益率计算未考虑股息的影响。

#### 3.2.1 Power Query

本节将演示如何使用*Power Query*计算AAPL的月度收益率。稍后，我们将将其扩展至任何股票代码。我们的起点将是第2章中创建的历史*Power Query*。

我们将使用Mike Girvin在*ExcelisFun*视频（https://www.youtube.com/watch?v=sOsw_d1-y8w&t=24s）中描述的概念。该视频讲解了如何计算股票相对于前一期的价格变化。在本节中，我们将通过讨论如何计算股票收益率来扩展这一内容。

在上一章中，我们获取了苹果公司从2000年1月1日到2021年1月1日的历史每日价格。在本章中，我们将不再获取每日价格，而是获取每月价格。获取每月价格的URL与每日价格相同；唯一的区别是我们将把间隔从“1d”改为“1mo”。以下是获取每月价格的URL：
https://query1.finance.yahoo.com/v8/finance/chart/AAPL?symbol=AAPL&period1=946702800&period2=1609459200&interval=1mo.

##### 3.2.1.1 每月历史价格

以下是将第2章中AAPL的每日历史价格修改为每月历史价格的步骤。

- 1. 从“数据”选项卡，点击“获取数据” → “启动Power Query编辑器”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_94_0.png)

- 2. 选择Date查询后，点击“高级编辑器”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_94_1.png)

- 3. 在第2行，将数据间隔从“1d”改为“1mo”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_95_0.png)

- 4. 选择*AdjClose*查询后，点击*高级编辑器*。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_95_1.png)

- 5. 在第2行，将数据间隔从“1d”改为“1mo”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_96_0.png)

- 6. 选择HistoricalPrice查询会显示历史数据现在已是按月频率。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_96_1.png)

##### 3.2.1.2 升序排列日期

我们在第2章创建的历史Power Query中日期是按降序排列的。为了计算收益率，我们需要日期按升序排列。

以下是将日期数据按升序排序的步骤：

- 1. 选择*Date*字段并点击*升序排序*图标。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_97_0.png)

##### 3.2.1.3 添加索引列

以下演示如何添加索引列：

- 1. 首先，选择*historicalPrice*查询。接下来，在*添加列*选项卡中，从*索引列*中选择*自定义*。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_97_1.png)

- 2. 让我们创建一个从-1开始并递增1的索引列。需要注意的是，Power Query是基于0的。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_98_0.png)

- 3. 在“已应用的步骤”部分，新表的名称为“已添加索引”。让我们通过选择该表并右键单击选择“重命名”将其重命名为“PreIndex”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_98_1.png)

- 4. 点击*自定义列*。注意最后应用的步骤是“PreIndex”，这是一个表。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_99_0.png)

- 5. 执行以下操作：
    - a. 将新列命名为*Pre*。
    - b. 将自定义公式设置为 = *PreIndex*。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_99_1.png)

- 6. *Power Query*表在*Pre*列中包含*table*元素。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_100_0.png)

##### 3.2.1.4 索引列记录

我们不返回表，而是修改*Power Query*以返回每行的正确记录。

- 1. 执行以下操作：
    - a. 在“已应用的步骤”部分，右键单击*已添加自定义*。
    - b. 选择*编辑设置*

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_100_1.png)

- 2. 在*自定义列表达式*中输入
    - a. PreIndex{[Index]}。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_101_0.png)

此公式告诉*Power Query*根据*Index*字段返回每行的记录。

- 3. 点击*Pre*字段中的展开按钮。注意每行的记录是前一行。第一行的值为*错误*，因为没有可用的前一行。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_101_1.png)

##### 3.2.1.5 收益率

- 1. 从“添加列”选项卡点击*自定义列*。我们现在将添加一个列来计算与前一期相比的价格差额。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_102_0.png)

- 2. 执行以下操作：
    - a. *新列名*可以是“差额”。
    - b. *自定义列表达式*应为“= [AdjClose] – [Pre.AdjClose]。”

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_102_1.png)

- 3. 点击*自定义列*以添加“收益率”列。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_102_2.png)

- 4. 执行以下操作：
    - a. *新列名*应为“收益率”。
    - b. *自定义列表达式*应为“= [差额]/[Pre.AdjClose]。”

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_103_0.png)

- 5. 执行以下操作：
    - a. 选择列 *Index*、*Pre.Date*、*Pre.AdjClose*、*Pre.Index*。
    - b. 在“主页”选项卡上，点击“删除列”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_103_1.png)

- 6. 执行以下操作：
    - a. 选择列 *差额*、*收益率*。
    - b. 从“转换”选项卡点击“替换错误”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_104_0.png)

- 7. 输入 *null*。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_104_1.png)

- 8. 执行以下操作：
    - a. 选择“收益率”列。
    - b. 从“转换”选项卡点击“百分比”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_105_0.png)

- 1. 执行以下操作：
    - a. 选择“差额”列。
    - b. 从“转换”选项卡点击“货币”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_105_1.png)

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_106_0.png)

- 2. 让我们添加一列来指示我们正在为其计算收益率的股票代码。
    - a. 点击*自定义列*。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_106_1.png)

- 3. 执行以下操作：
    - a. 选择*Date*列。
    - b. 点击*降序排序*图标。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_107_0.png)

- 4. 执行以下操作：
    - a. *新列名*应为“代码”。
    - b. *自定义列表达式*应为“= AAPL”。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_107_1.png)

- 5. 点击*关闭并加载*。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_108_0.png)

- 6. 执行以下操作：
    - a. 选择D列。
    - b. 点击*百分比样式*图标。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_108_1.png)

- 7. 点击两次*增加小数位数*。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_109_0.png)

下图显示了AAPL的收益率。

![Image](img/3d43132fc434376ae4bad2f2bc63ca59_109_1.png)

## 3.2.2 动态 Power Query

我们花了大量的时间和精力设置 Power Query 来检索和计算 AAPL 股票代码的回报率。事实证明，对于其他股票代码（如 MSFT、WMT 和 AMZN），需要相同的步骤。为了避免为每个股票代码花费时间和精力，我们将设置它，以便可以指明股票代码、开始时间和结束时间，然后单击 *Data*（数据）选项卡中的 *Refresh All*（全部刷新）来计算我们想要的股票代码的*回报率*；这意味着我们所有的时间和精力都花在第一个股票代码上，后续的股票代码几乎不需要时间。

我们的 *Power Query* 起点将是上一节的 *Power Query*。从该 *Power Query* 中，让我们删除 *AMZN*、*AdjClose* 和 *Date* 工作表，并将 *HistoricalPrice* 重命名为 *RateOfReturn*。

如果单击 *Data*（数据）选项卡中的 *Queries & Connections*（查询和连接），我们可以看到 *Date* 查询和 *AdjClose* 是“仅连接”；这意味着这些查询的数据集不会加载到工作表中。查询 *HistoricalPrice* 加载到工作表 *RateofReturn*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_110_0.png)

请按照以下步骤创建 *Microsoft Excel 回报率*模板：

- (1) 单击 *Formulas*（公式）选项卡中的 *Name Manager*（名称管理器）以创建区域名称。

![](img/3d43132fc434376ae4bad2f2bc63ca59_110_1.png)

- (2) 使用名称管理器为 Ticker、StartDate、EndDate、Interval、EpochStart 和 EpochEnd 创建区域名称。这些区域名称引用的单元格如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_111_0.png)

- (3) 在单元格 I1 到 I7 中输入内容，如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_111_1.png)

- (4) 执行以下操作：
    a. 转到 *Power Query Editor*（Power Query 编辑器）。
    b. 选择 *Date* 查询。
    c. 单击 *Advanced Editor*（高级编辑器）。

![](img/3d43132fc434376ae4bad2f2bc63ca59_112_0.png)

- (5) 插入第 2-5 行，并更新第 6 行，如下所示。第 2-5 行使 *Power Query* 动态化。第 2-5 行从 Excel 区域名称中检索值。

![](img/3d43132fc434376ae4bad2f2bc63ca59_112_1.png)

## 3.2 回报率

- (6) 对 *AdjClose* 查询执行与第 2-6 行相同的操作。

![](img/3d43132fc434376ae4bad2f2bc63ca59_113_0.png)

- (7) *HistoricalPrice* 中的最后两行显示了在 Excel 区域 *ticker* 中输入的股票代码。

![](img/3d43132fc434376ae4bad2f2bc63ca59_113_1.png)

现在，Microsoft Excel 回报率模板已完成。你现在可以更新工作表 *RateOfReturn* 中的黄色单元格，然后单击 *Data*（数据）选项卡中的 *Refresh All*（全部刷新）来检索历史数据，并为指定的股票代码和日期范围计算回报率。

![](img/3d43132fc434376ae4bad2f2bc63ca59_114_0.png)

需要注意的是，我们没有编写任何 VBA 程序就完成了很多工作。

### 3.2.3 Python

在本节中，我们将使用 *Python* 库 *yahoo_fin* 来检索股票代码的历史数据。*yahoo_fin* 的文档 URL 是 http://theautomatic.net/yahoo_fin-documentation/。另外需要注意的是，*Python* 代码使用 Yahoo! Finance API 来检索股票代码的全名。Yahoo! Finance API 在代码的第 7 行使用。

#### 3.2.3.1 代码

```
TickerReturns.py
C: > Demo > Chapter3 > > TickerReturns.py > ...

1 #Sep-18-2020 11 AM
2 import yahoo_fin.stock_info as yahoo_fin # http://theautomatic.net/yahoo_fin_documentation/
3 import requests,json,os,time, pandas as pd,datetime as dt
4 
5 #https://query1.finance.yahoo.com/v7/finance/quote?symbols=AAPL sample Yahoo! Finance API
6 def yahoo_TickerInfo(Ticker,Attribute):
7     response = requests.get("https://query1.finance.yahoo.com/v7/finance/quote?symbols=" + Ticker)
8     responseText = json.loads(response.text)
9     quoteResponse = responseText["quoteResponse"]
10    return quoteResponse["result"][0][Attribute]
11 
12 #Initialize dates
13 previousday = dt.date.today()-dt.timedelta(days=1)# get the date of previous day
14 Default_end = previousday.strftime("%Y-%m-%d") # change the format of the default datetime
15 years_ago = dt.date.today()-dt.timedelta(days=5 * 365)
16 Default_start = years_ago.strftime("%Y-%m-%d")
17 
18 # request user input
19 # set default values if users does not enter a value
20 ticker = input('Please enter ticker(Default = AAPL)-->') or 'AAPL'
21 startDate = input('Enter start date(Default = 5 Years ago, ' + Default_start + '-->') or Default_start
22 endDate = input('Enter end date(Default = Yesterday, ' + Default_end + '-->') or Default_end
23 ticker_interval = input('Enter date interval(1d,1wk,1mo Default = 1d)-->') or '1d'
24 
25 print("")
26 print("Getting historical data for " + ticker)
27 starttime = int(round(time.time() * 1000))
28 #get ticker history
29 tickerData = yahoo_fin.get_data(ticker, start_date = startDate, end_date = endDate,index_as_date= False)
30 print("Finish getting historical data for " + ticker)
31 print("Processing time: " + str(int(round(time.time() * 1000)) - starttime) + " milliseconds")
32 
33 #pull out 'adjclose' to a series
34 adjclose=tickerData['adjclose']
35 adjclose = adjclose.pct_change() #calculates rate of return with prior period
36 adjclose= adjclose.dropna()
37 
38 tickerData = tickerData.dropna(how = 'all')
39 tickerData["Return"]=adjclose #append return info back to dataframe
40 tickerData["longName"] = yahoo_TickerInfo(ticker,"longName")
41 #only get subset of tickerData
42 tickerReturn = tickerData[['date','adjclose','Return','ticker','longName']]
43 
44 #show sample datat and return data
45 print("")
46 print(tickerData)
47 print(tickerReturn)
48 
49 print('Saving ' + yahoo_TickerInfo(ticker,"longName") + ' return info to ' + os.getcwd())
50 starttime = int(round(time.time() * 1000))
51 tickerData.to_csv(ticker + '_data.csv')
52 tickerReturn.to_csv(ticker + '_return.csv')
53 print(ticker + '_data.csv')
54 print(ticker + '_return.csv')
55 print("Processing time: " + str(int(round(time.time() * 1000)) - starttime) + " milliseconds")
56 print("")
```

#### 3.2.3.2 输出

![](img/3d43132fc434376ae4bad2f2bc63ca59_116_0.png)

请注意，输出显示了完整数据集和回报数据集保存的文件夹。

### 3.3 直方图

在本节中，我们将创建直方图来了解股票代码的回报分布和锚定情况。

#### 3.3.1 Sturge 规则

直方图包含区间。我们将使用 *Sturge 规则*来确定直方图的区间数。公式为

number of intervals = 1 + 3.3 log(n).

以下是确定类宽度的公式：

class width = (largest number – smallest number)/number of intervals.

#### 3.3.2 Microsoft Excel

##### 3.3.2.1 Frequency 函数

本节将使用 Excel 的 *frequency* 函数创建 MSFT 从 2000 年 1 月 1 日到 2021 年 1 月 1 日的月度回报率直方图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_117_0.png)

单元格 I12 到 I18 是根据 *Sturge 规则*创建的，用于创建直方图区间。
直方图的容器（bins）位于单元格 H23 到 H32。请注意，第一个容器引用的是最小回报的单元格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_117_1.png)

在单元格 I23 中输入公式 = FREQUENCY(HistoricalPrice[Return],H23:H31)。请注意，该公式不包括单元格 H32。

![](img/3d43132fc434376ae4bad2f2bc63ca59_118_0.png)

按 Enter 后，Excel 会自动用相同的公式填充单元格 I24 到 I32。frequency 函数称为动态数组公式。有关动态数组公式的信息，请访问 URL https://exceljet.net/dynamic-array-formulas-in-excel。

![](img/3d43132fc434376ae4bad2f2bc63ca59_118_1.png)

第一个容器表示小于 -34.35% 的回报数量。最后一个容器表示等于或小于 40.78% 且大于 43.43% 的回报数量。

##### 3.3.2.2 快速分析

![](img/3d43132fc434376ae4bad2f2bc63ca59_119_0.png)

在本节中，我们将使用 *Quick Analysis*（快速分析）功能来创建直方图。

- (1) 选择单元格 H22 到 I32 并单击 *Quick Analysis*。
- (2) 在 *Charts*（图表）选项卡中单击 *Cluster*（簇状柱形图）。

![](img/3d43132fc434376ae4bad2f2bc63ca59_119_1.png)

在 *图表设计* 标签页中，选择 *布局 8*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_120_0.png)

## 格式化直方图

## 动态图表标题

在本节中，我们将为直方图创建一个动态图表标题。每当 I1 单元格中的代码单元格更新时，直方图的图表标题也将随之更新。

- (1) 选择图表标题。
- (2) 在公式栏中，输入公式 `=RateofReturn!$I$1`。

![](img/3d43132fc434376ae4bad2f2bc63ca59_121_0.png)

## 坐标轴

![](img/3d43132fc434376ae4bad2f2bc63ca59_121_1.png)

- 1. 右键单击 y 轴的 *Title* 标签，然后选择 *Edit Text*。
- 2. 将标签更改为 *Frequency*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_122_0.png)

- (3) 右键单击 x 轴的 *Title* 标签，然后选择 *Edit Text*。
- (4) 将标签更改为 *Return*。

##### 3.3.2.3 Excel 直方图模板

我们现在有了一个 Excel 直方图模板。我们现在可以为任何代码在任何日期范围内快速创建直方图。具体操作如下：

- (1) 在单元格 I1 中输入代码。
- (2) 在单元格 I2 中输入开始日期。
- (3) 在单元格 I3 中输入结束日期。
- (4) 在 *Data* 标签页中单击 *Refresh All*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_123_0.png)

S&P500 在 Yahoo! Finance 中的代码是 ^GSPC。上图是 2000 年 1 月 1 日至 2021 年 1 月 1 日的 S&P 500 收益率直方图。

### 3.4 使用 Python 创建强生公司的收益率直方图

在本节中，我们将使用 Python 库 *yfinance* 来获取代码的历史数据。*yfinance* 文档的 URL 是 [https://aroussi.com/post/python-yahoo-finance](https://aroussi.com/post/python-yahoo-finance)。

#### 3.4.1 代码

以下 Python 代码使用 Visual Studio Code 开发。
代码中有一个名为 *SturgeRule* 的函数调用，用于根据样本大小计算直方图的区间数。
第 43 行将直方图保存到与 *Python* 代码相同的文件夹中。

```
C: > Demo > Chapter3 > 📄 Chapter3_Return_Histogram.py > 📂 graph_return
1	#Sep-19-2020 3PM
2	import yfinance as yf
3	import numpy as np, pandas as pd, datetime as dt, requests,json,os
4	import math, matplotlib.pyplot as plt,datetime as dt#get current date
5
6	#https://query1.finance.yahoo.com/v7/finance/quote?symbols=AAPL sample Yahoo! Finance API
7	def yahoo_TickerInfo(Ticker,Attribute):
8	    response = requests.get("https://query1.finance.yahoo.com/v7/finance/quote?symbols=" + Ticker)
9	    responseText = json.loads(response.text)
10	    quoteResponse = responseText["quoteResponse"]
11	    return(quoteResponse["result"][0][Attribute])
12
13	#Sturge's Rules determine the number of intervals for a histogram based on the sample size
14	def SturgeRule(sampleSize):
15	    kinterval = 1 + 3.3 * math.log(sampleSize)
16	    kinterval = round(kinterval)
17	    return(kinterval)
18
19	# this function is to fetch the stock info and data and then plot it
20	def graph_return(Ticker, time_interval, start_t, end_t):
21	    Data=yf.download(Ticker,start=start_t,end=end_t,interval = time_interval)
22	    Adjclose=Data['Adj Close']
23	    AdjcloseDr = Adjclose.dropna()
24	    R=AdjcloseDr.pct_change()[1:]
25
26	    fig = plt.figure(figsize=(20,10))
27
28	    #graph chart
29	    ax1 = fig.add_subplot(111)
30	    (counts, bins, patch)=ax1.hist(R, bins=SturgeRule(len(AdjcloseDr)))
31	    ax1.set_xlabel('Rate of Return')
32	    ax1.set_ylabel('Frequency')
33	    ax1.legend([Ticker])
34	    ax2 = ax1.twinx()  # set another Y axis with label
35	    pct_counts = counts/sum(counts) # calculate the percent change count
36	    Cum_sum = np.cumsum(pct_counts)# calculate cumulative percent change
37	    ax2.plot(bins[1:],Cum_sum,'r') # set the bins
38	    ax2.set_ylim([0, 1])#set the scale of the right Y-axis
39	    ax2.set_ylabel('Cumulative %')
40	    plt.title(start_t+' to '+end_t,fontsize=16)#set font here
41	    plt.suptitle(yahoo_TickerInfo(Ticker,"longName") ,fontsize=18)
42	    print("")
43	    plt.savefig(Ticker + "_" + Start_Date + "_" + End_Date + "_chart.png")
44
45	    AdjcloseDr = AdjcloseDr.round(2) # AdjcloseDr is a series not a dataframe
46	    DataAdj = pd.concat([AdjcloseDr,R],axis=1)
47	    DataAdj.columns =['Adjclose','Rate of return']
48	    DataAdj = DataAdj.sort_values(by='Date', ascending=False)
49
50	    return DataAdj # return histogram data
```

```
52  #initialize dates
53  previousday = dt.date.today()-dt.timedelta(days=1)# get the date of previous day
54  Default_end = previousday.strftime("%Y-%m-%d") # change the format of the default datetime
55  years_ago = dt.date.today()-dt.timedelta(days=5 * 365)
56  Default_start = years_ago.strftime("%Y-%m-%d")
57  
58  # request user input
59  # set default values if users does not enter a value
60  Ticker = input('Please enter ticker(Default = JNJ)-->') or 'JNJ'
61  Start_Date = input('Enter start date(Default = 5 Years ago, ' + Default_start + ')-->') or Default_start
62  End_Date = input('Enter end date(Default = Yesterday, ' + Default_end + ')-->') or Default_end
63  T_interval = input('Enter date interval(1d,1wk,1mo Default = 1wk)-->') or '1wk'
64  
65  print("")
66  
67  DataAdj = graph_return(Ticker, T_interval,Start_Date,End_Date)
68  
69  print(DataAdj)
70  DataAdj.to_csv(Ticker + "_" + Start_Date + "_" + End_Date + '_histogram.csv')
71  
72  print("")
73  
74  print("Histrogram chart and data saved to " + os.getcwd())
```

#### 3.4.2 输出

![](img/3d43132fc434376ae4bad2f2bc63ca59_125_0.png)

由 *Python* 生成的 TSLA 直方图如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_126_0.png)

### 3.5 财务报表

财务会计报表用于了解公司的财务状况。上市公司所需的三份财务会计报表是 *资产负债表*、*利润表* 和 *现金流量表*。我们可以使用 Yahoo! Finance 查看一家公司过去 4 年的财务报表。
URL [https://finance.yahoo.com/quote/AAPL/balance-sheet](https://finance.yahoo.com/quote/AAPL/balance-sheet) 显示了苹果公司（Apple Inc.）过去 4 年的资产负债表。
URL [https://finance.yahoo.com/quote/AAPL/financials](https://finance.yahoo.com/quote/AAPL/financials) 显示了苹果公司过去 4 年的利润表。
URL [https://finance.yahoo.com/quote/AAPL/cash-flow](https://finance.yahoo.com/quote/AAPL/cash-flow) 显示了苹果公司过去 4 年的现金流量表。
一旦你知道了一家公司这些财务报表的链接，就很容易获得另一家公司的财务报表。
URL [https://finance.yahoo.com/quote/WMT/balance-sheet](https://finance.yahoo.com/quote/WMT/balance-sheet) 显示了沃尔玛（Walmart）过去 4 年的资产负债表。
URL [https://finance.yahoo.com/quote/WMT/financials](https://finance.yahoo.com/quote/WMT/financials) 显示了沃尔玛过去 4 年的利润表。
URL [https://finance.yahoo.com/quote/WMT/cash-flows](https://finance.yahoo.com/quote/WMT/cash-flows) 显示了沃尔玛过去 4 年的现金流量表。

#### 3.5.1 Power Query

##### 3.5.1.1 资产负债表

2021 年 7 月 23 日，URL [https://finance.yahoo.com/quote/AAPL/balance-sheet](https://finance.yahoo.com/quote/AAPL/balance-sheet) 显示了 AAPL 过去 4 年的资产负债表。
以下是用于获取 AAPL 资产负债表的 Yahoo! Finance API：
[https://query2.finance.yahoo.com/v10/finance/quoteSummary/AAPL?modules=balanceSheetHistory](https://query2.finance.yahoo.com/v10/finance/quoteSummary/AAPL?modules=balanceSheetHistory)。

在 Firefox 中查看 Yahoo! Finance API 将有助于指导我们如何设置 *Power Query* 来使用 Yahoo! Finance 资产负债表 API。4 年的资产负债表位于元素 *balanceSheetstatements* 下。子元素 0 包含第一年的资产负债表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_127_0.png)

#### 2020 年资产负债表

(1) 在 *Data* 标签页上，单击 *From Web*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_127_1.png)

输入 AAPL 的资产负债表 API。

![](img/3d43132fc434376ae4bad2f2bc63ca59_127_2.png)## 3.5 财务报表

(2) 右键单击 *Record* 并选择向下钻取。

(3) 向下钻取，直到看到以下屏幕。当看到此屏幕时，对第一条记录进行向下钻取。

请注意，*Power Query* 模仿了 Firefox。两者都有一个包含四个子项的 *balancesheetstatements*。

(4) 单击进入 Table。

(5) 在“转换”选项卡中单击“转置”。

(6) 在“主页”选项卡中单击“将第一行用作标题”。

(7) 选择 endDate 字段中的展开按钮。取消选中 raw。

(8) 选择 cash 字段中的展开按钮。保持 raw 选中，并取消选中 fmt 和 longFmt。

(9) 对于所有其他字段，保持 raw 选中，并取消选中 fmt 和 longFmt。

(10) 从“主页”选项卡，单击“将标题用作第一行”。

(11) 从“转换”选项卡，单击“转置”。

(12) 将查询名称更改为 BalanceSheet1。将第一列名称更改为 Label。将第二列名称更改为 Value。

## 2019 年资产负债表

创建 2019 年资产负债表的查询将基于 2020 年资产负债表的查询。

(1) 复制查询 BalanceSheet1 并将其重命名为 BalanceSheet2。

选中查询 *BalanceSheet2* 后，单击 *Advanced Editor*。

(2) 在第 8 行，将 balanceSheetStatements[0] 更改为 balanceSheetStatements[1]。

## 2018 年资产负债表

创建 2018 年资产负债表的查询将基于 2019 年资产负债表的查询。

(1) 复制查询 *BalanceSheet2* 并将其重命名为 *BalanceSheet3*。

(2) 选中查询 *BalanceSheet3* 后，单击 *Advanced Editor*。

(3) 在第 8 行，将 `balanceSheetStatements[1]` 更改为 `balanceSheetStatements[2]`。

```
let
    Source = Json.Document(Web.Contents("https://query2.finance.yahoo.com/v10/finance/quoteSummary/AAPL?module...")),
    quoteSummary = Source[quoteSummary],
    result = quoteSummary[result],
    result1 = result[0],
    balanceSheetHistory = result1[balanceSheetHistory],
    balanceSheetStatements = balanceSheetHistory[balanceSheetStatements],
    balanceSheetStatements1 = balanceSheetStatements[2],
    #"Converted to Table" = Record.ToTable(balanceSheetStatements1),
    #"Transposed Table" = Table.Transpose(#"Converted to Table"),
    #"Promoted Headers" = Table.PromoteHeaders(#"Transposed Table", [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"maxAge", Int64.Type}, {"endDate", type
    #"Expanded endDate" = Table.ExpandRecordColumn(#"Changed Type", "endDate", {"fmt", {"endDate.fmt"}}),
    #"Expanded cash" = Table.ExpandRecordColumn(#"Expanded endDate", "cash", {"raw", {"cash.raw"}}
No syntax errors have been detected.
```

2017 年资产负债表。
创建 2017 年资产负债表的查询将基于 2018 年资产负债表的查询。

### 3.5 财务报表

(1) 复制查询 *BalanceSheet3* 并将其重命名为 *BalanceSheet4*。

(2) 选中查询 *BalanceSheet4* 后，单击 *Advanced Editor*。

(3) 在第 8 行，将 *balanceSheetStatements{2}* 更改为 *balanceSheetStatements{3}*。

## 合并资产负债表

APPL 的 2020 年资产负债表加载到 *BalanceSheet1*。APPL 的 2019 年资产负债表加载到 *BalanceSheet2*。APPL 的 2018 年资产负债表加载到 *BalanceSheet3*。APPL 的 2017 年资产负债表加载到 *BalanceSheet4*。

##### 3.5.1.2 利润表

2021 年 7 月 23 日，网址 https://finance.yahoo.com/quote/AAPL/financials 显示了 AAPL 过去 4 年的利润表。

以下是用于获取 AAPL 利润表的 Yahoo! Finance API：https://query2.finance.yahoo.com/v10/finance/quoteSummary/AAPL?modules=incomeStatementHistory。

在 Firefox 中查看 Yahoo! Finance 利润表 API 将有助于指导我们如何设置 *Power Query* 来使用 Yahoo! Finance 利润表 API。4 年的利润表位于 *incomeStatementHistory* 元素下。子元素 0 包含第一年的利润表。

配置 *Power Query* 以获取 AAPL 利润表的概念和方法，与配置 *Power Query* 以获取 AAPL 资产负债表的概念和方法相同。

在配置 *Power Query* 以获取利润表时，您会遇到尝试展开但出现 *未找到列* 问题的列。

例如，对于 2020 年利润表的 *nonRecurring* 列，未找到列。在 Firefox 中查看相应的 JSON 响应后，这就说得通了。

我们可以看到 *nonRecurring* 元素为空，而 *totalOperatingExpenses* 元素不为空。我们可以删除 *Power Query* 中所有为空的列。

更新高级编辑器中的第 8 行以创建四个不同的利润表。

## 合并利润表

APPL 的 2020 年利润表加载到 *IncomeStatement1*。APPL 的 2019 年利润表加载到 *IncomeStatement2*。APPL 的 2018 年利润表加载到 *IncomeStatement3*。APPL 的 2017 年利润表加载到 *IncomeStatement4*。

##### 3.5.1.3 现金流量表

2021 年 7 月 23 日，网址 [https://finance.yahoo.com/quote/AAPL/cash-flow](https://finance.yahoo.com/quote/AAPL/cash-flow) 显示了 AAPL 过去 4 年的现金流量表。

> 以下是用于获取 AAPL 现金流量表的 Yahoo! Finance API：

> [https://query2.finance.yahoo.com/v10/finance/quoteSummary/AAPL?modules=cashflowStatementHistory](https://query2.finance.yahoo.com/v10/finance/quoteSummary/AAPL?modules=cashflowStatementHistory)

在 Firefox 中查看 Yahoo! Finance 现金流量表 API 将有助于指导我们如何设置 *Power Query* 来使用 Yahoo! Finance 现金流量 API。4 年的现金流量表位于 *cashflowstatements* 元素下。子元素 0 包含第一年的现金流量表。

更新高级编辑器中的第 8 行以创建四个不同的现金流量表。

## 合并现金流量表

APPL 的 2020 年现金流量表加载到 *CashFlow1*。APPL 的 2019 年现金流量表加载到 *CashFlow2*。APPL 的 2018 年现金流量表加载到 *CashFlow3*。APPL 的 2017 年现金流量表加载到 *CashFlow4*。

#### 3.5.2 Python

以下 Python 代码是在 Visual Studio Code 中开发的。

##### 3.5.2.1 代码

```
#Date: Sep-20-2020 12PM
from yahoo_fin.stock_info import get_financials # get all financials at once
import pandas as pd, json, requests, os # library used to find path

def yahoo_TickerInfo(Ticker,Attribute):
    response = requests.get("https://query1.finance.yahoo.com/v7/finance/quote?symbols=" + Ticker)
    responseText = json.loads(response.text)
    quoteResponse = responseText["quoteResponse"]
    return(quoteResponse["result"][0][Attribute])

#use python library xlsxwriter to format excel data columns
def saveToExcel(financialType,df_financial):
    # Create a Pandas Excel writer using XlsxWriter as the engine.
    # set default date format
    writer = pd.ExcelWriter(financialType + '_' + Ticker + '.xlsx', engine='xlsxwriter',
                            datetime_format='mmm-d-yyyy')
    # Convert the dataframe to an XlsxWriter Excel object.
    df_financial.to_excel(writer, sheet_name=financialType,index=True)

    # Get the xlsxwriter workbook and worksheet objects.
    workbook  = writer.book
    worksheet = writer.sheets[financialType]

    #Add cell formatting to workbook
    formatComma = workbook.add_format({'num_format': '#,##0;[Red](#,##0)'})

    worksheet.set_column('A:A',37)
    worksheet.set_column('B:F', 17,formatComma)
    worksheet.set_column('G:G', 8)
    worksheet.set_column('H:H', 25)

    # Close the Pandas Excel writer and output the Excel file.
    writer.save()

def financialstatement(financialtype,finStatements):
    statement = finStatements['yearly_' + financialtype ]
    statement['type']=financialtype
    statement['ticker']=Ticker
    statement['longName'] = TickerLongName
    return statement # return modified data frame

#****************************** Main **************************************
# request user input
# set default values if users does not enter a value
Ticker = input('Please enter ticker(Default = AAPL)-->') or 'AAPL'
TickerLongName = yahoo_TickerInfo(Ticker,"longName")

print("")
print ("Retrieving financial statements for  " +TickerLongName )

#retrieves all financial statements at once
financials =get_financials(Ticker, yearly = True, quarterly = False)

saveToExcel('balance_sheet',financialstatement('balance_sheet',financials))
print('balance_sheet_' + Ticker + '.xlsx' + ' saved to ' + os.getcwd())

saveToExcel('income_statement',financialstatement('income_statement',financials))
print('Income_statement_' + Ticker + '.xlsx' + ' saved to ' + os.getcwd())

saveToExcel('cash_flow',financialstatement('cash_flow',financials))
print('cash_flow_' + Ticker + '.xlsx' + ' saved to ' + os.getcwd())
```读者应从第46行开始阅读*Python*代码。上述代码的第53行检索三份标准财务报表，并将其存储在名为“financials”的DataFrame变量中。

##### 3.5.2.2 输出

```
Python 3.8.5 Shell
>>> RESTART: C:/Demo/Chapter3/Chapter3_FinancialStatements_200920_1PM_A.py
Please enter ticker (Default = AAPL) ->AAPL

Retrieving financial statements for Apple Inc.
balance_sheet_AAPL.xlsx saved to C:/Demo/Chapter3
Income_statement_AAPL.xlsx saved to C:/Demo/Chapter3
cash_flow_AAPL.xlsx saved to C:/Demo/Chapter3
>>>
```

三份财务报表被分别保存在各自的Microsoft Excel工作簿中。

## 资产负债表

| 明细项目 | 2019年9月28日 | 2018年9月29日 | 2017年9月30日 | 2016年9月24日 | 类型 | 股票代码 | 公司全名 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 总负债 | 248,028,000,000 | 258,578,000,000 | 241,272,000,000 | 193,437,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 股东权益总额 | 90,488,000,000 | 107,147,000,000 | 134,047,000,000 | 128,249,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 其他流动负债 | 41,342,000,000 | 39,293,000,000 | 38,099,000,000 | 8,243,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 总资产 | 338,516,000,000 | 365,725,000,000 | 375,319,000,000 | 321,686,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 普通股 | 45,174,000,000 | 40,201,000,000 | 35,867,000,000 | 31,251,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 其他流动资产 | 12,352,000,000 | 12,087,000,000 | 13,936,000,000 | 8,283,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 留存收益 | 45,898,000,000 | 70,400,000,000 | 98,330,000,000 | 96,364,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 其他负债 | 50,503,000,000 | 48,914,000,000 | 43,251,000,000 | 39,004,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 库存股 | (584,000,000) | (3,454,000,000) | (150,000,000) | 634,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 其他资产 | 32,978,000,000 | 22,283,000,000 | 18,177,000,000 | 8,757,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 现金 | 48,844,000,000 | 25,913,000,000 | 20,289,000,000 | 20,484,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 流动负债总额 | 105,718,000,000 | 115,929,000,000 | 100,814,000,000 | 79,006,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 短期长期债务 | 10,260,000,000 | 8,784,000,000 | 6,496,000,000 | 3,500,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 其他股东权益 | (584,000,000) | (3,454,000,000) | (150,000,000) | 634,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 物业、厂房及设备 | 37,378,000,000 | 41,304,000,000 | 33,783,000,000 | 27,010,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 流动资产总额 | 162,819,000,000 | 131,339,000,000 | 128,645,000,000 | 106,869,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 长期投资 | 105,341,000,000 | 170,799,000,000 | 194,714,000,000 | 170,430,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 有形资产净值 | 90,488,000,000 | 107,147,000,000 | 134,047,000,000 | 119,629,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 短期投资 | 51,713,000,000 | 40,388,000,000 | 53,892,000,000 | 46,671,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 应收账款净额 | 45,804,000,000 | 48,995,000,000 | 35,673,000,000 | 29,299,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 长期债务 | 91,807,000,000 | 93,735,000,000 | 97,207,000,000 | 75,427,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 存货 | 4,106,000,000 | 3,956,000,000 | 4,855,000,000 | 2,132,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 应付账款 | 46,236,000,000 | 55,888,000,000 | 44,242,000,000 | 37,294,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 无形资产 | | | | 3,206,000,000 | 资产负债表 | AAPL | Apple Inc. |
| 商誉 | | | | 5,414,000,000 | 资产负债表 | AAPL | Apple Inc. |

以上是AAPL在Microsoft Excel中的资产负债表。

我们可以前往 [https://finance.yahoo.com/quote/AAPL/balance-sheet](https://finance.yahoo.com/quote/AAPL/balance-sheet) 确认*Python*库 *yahoo_fin* 检索到的资产负债表是否正确。

## 利润表

![](img/3d43132fc434376ae4bad2f2bc63ca59_143_0.png)

以上是通过Python检索到的利润表。

我们可以前往 https://finance.yahoo.com/quote/AAPL/financials 确认Python库yahoo_fin检索到的利润表是否正确。

## 现金流量表

以下是通过Python检索到的现金流量表：

![](img/3d43132fc434376ae4bad2f2bc63ca59_143_1.png)

我们可以前往 https://finance.yahoo.com/quote/AAPL/cash-flow 确认Python库yahoo_fin检索到的现金流量表是否正确。

### 3.6 总结

本章我们展示了在Excel和Python中，如何自动化检索市场数据并计算收益率的技术。我们还演示了如何从雅虎财经自动化获取财务报表。

我们使用了直方图来展示收益率，以提供关于分布形状和形式的信息。我们查看了强生公司收益率的直方图。

## 参考文献

- Anderson, David R., and Sweeney, Dennis J., and Williams, Thomas A. Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. Excel 2019 Power Programming With Vba. Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee. Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. Python for Professionals: Learning Python as a Second Language. BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. R for Data Science: Import, Tidy, Transform, Visualize, and Model Data. O'Reilly Media, 2017.

## 股票与市场指数收益率的数值摘要度量 4

### 4.1 引言

统计学旨在从数据集中获取信息。我们应该从数据集中获取什么类型的信息？统计学家告诉我们，从数据集中获取的两个最重要的信息是数据集的中心位置和变异性或离散程度。除了数据集的这些特征外，了解数据集的形状也很有用。了解特定数据项相对于数据集中其他数据项的相对位置也很有帮助。在分析数据集时，经常感兴趣的是查看数据集中是否存在线性关系。

为了说明这些概念，我们将计算标普500指数、沃尔玛、塔吉特、微软和甲骨文收益率的这些摘要度量。我们将查看2000年至2020年的月度收益率。基准收益率是标普500指数。通常，标普500指数是经济的代理指标。

为了使收益率的分析更有意义，我们将比较来自两个不同市场板块行业的公司的收益率与标普500指数。我们将查看来自消费防御板块折扣店行业的沃尔玛和塔吉特。我们将查看来自技术板块软件——基础设施行业的微软和甲骨文。

本章的结构如下。在第4.2节，我们讨论集中趋势的度量。在第4.3节，我们讨论离散程度的度量；在第4.4节，我们讨论相对位置的度量。形状的度量在第4.5节讨论，线性关系的度量在第4.6节讨论。箱线图在第4.7节考察。一个Excel收益率箱线图工作簿在第4.8节给出。第4.9节详细说明了如何创建箱线图。在第4.10节，我们使用Python计算AAPL、MSFT和标普500指数收益率的5年数值度量。最后，在第4.11节，我们总结本章。

### 4.1.1 摘要度量Excel工作簿

在本章开头，我们将描述本章所用的摘要度量Excel工作簿的结构。然后，我们将研究标普500指数、沃尔玛和塔吉特的摘要度量结果。

#### 4.1.2 摘要工作表

摘要度量工作簿包含四个工作表。第一个工作表是一个摘要工作表，显示了三个股票代码的数值摘要度量。摘要工作表还为每个股票代码提供了一个直方图，以及一个包含所有三个股票代码的直方图。然后，工作簿还有三个工作表，分别显示这三个股票代码的收益信息。

股票代号1的回报信息展示在工作表“Ticker1”中。股票代号2的回报信息展示在工作表“Ticker2”中。股票代号3的回报信息展示在工作表“Ticker3”中。工作表“Summary”利用其他3个工作表的回报信息，生成这三个股票代号的数值摘要。

##### 4.1.2.1 数值摘要

以下展示了沃尔玛、塔吉特、微软和英伟达的数值摘要。沃尔玛和塔吉特公司属于*消费者防御*板块的*折扣店*行业。微软和英伟达属于*科技*板块的*软件—基础设施*行业。

![](img/3d43132fc434376ae4bad2f2bc63ca59_146_0.png)

## 月度收益率摘要

| Ticker1 | ^GSPC | Ticker2 | MSFT | Ticker3 | ORCL |
|---|---|---|---|---|---|
| 股票代号描述 | 标普500 | 股票代号描述 | 微软公司 | 股票代号描述 | 甲骨文公司 |
| 开始日期 | 2000年1月1日 | 开始日期 | 2000年1月1日 | 开始日期 | 2000年1月1日 |
| 结束日期 | 2020年9月2日 | 结束日期 | 2020年9月2日 | 结束日期 | 2020年9月2日 |
| 间隔 | 1月 | 间隔 | 1月 | 间隔 | 1月 |
| 板块 | 科技 | 板块 | 科技 | 板块 | 科技 |
| 行业 | 软件—基础设施 | 行业 | 软件—基础设施 | 行业 | 软件—基础设施 |
| 源数据范围 | Ticker1_tblReturns(Return | 源数据范围 | Ticker2_tblReturns(Return | 源数据范围 | Ticker3_tblReturns(Return |
| **标普500指数分析** | | **微软公司分析** | | **甲骨文公司分析** | |
| 平均回报率 | 0.436% | 平均回报率 | 1.115% | 平均回报率 | 0.842% |
| 月度回报率 | 0.457% | 月度回报率 | 1.258% | 月度回报率 | 1.261% |
| 方差 | 0.150% | 方差 | 0.693% | 方差 | 0.859% |
| 标准差 | 4.364% | 标准差 | 8.322% | 标准差 | 9.266% |
| 变异系数 - 月度 | 9.999 | 变异系数 - 月度 | 7.466 | 变异系数 - 月度 | 11.007 |
| 年化平均回报率 | 5.361% | 年化平均回报率 | 14.234% | 年化平均回报率 | 10.302% |
| 年化方差 | 2.285% | 年化方差 | 8.312% | 年化方差 | 10.302% |
| 年化标准差 | 15.117% | 年化标准差 | 28.830% | 年化标准差 | 32.097% |
| 变异系数 - 年度 | 0.282 | 变异系数 - 年度 | 2.026 | 变异系数 - 年度 | 3.115 |
| 最小回报率 | (16.942)% | 最小回报率 | (34.351)% | 最小回报率 | (34.764)% |
| 最大回报率 | 12.884% | 最大回报率 | 40.778% | 最大回报率 | 48.639% |
| 回报率范围 | 29.627% | 回报率范围 | 75.129% | 回报率范围 | 83.403% |
| 最低价格 | 698.69 | 最低价格 | 12.322 | 最低价格 | 5.21 |
| 最高价格 | 3,500.310 | 最高价格 | 224.986 | 最高价格 | 59.700 |
| 价格范围 | 2,765.22 | 价格范围 | 212.66 | 价格范围 | 52.92 |
| 第一四分位数 | 1.751% | 第一四分位数 | 1.375% | 第一四分位数 | 1.810% |
| 中位数 | 0.967% | 中位数 | 1.732% | 中位数 | 1.290% |
| 第三四分位数 | 3.053% | 第三四分位数 | 5.446% | 第三四分位数 | 5.431% |
| 四分位距 | 4.912% | 四分位距 | 6.821% | 四分位距 | 9.621% |
| 异常值 - 下界 | (9.019)% | 异常值 - 下界 | (17.605)% | 异常值 - 下界 | (19.580)% |
| 异常值 - 上界 | 10.297% | 异常值 - 上界 | 19.276% | 异常值 - 上界 | 20.437% |
| Z分数 -1 | (3.983)% | Z分数 -1 | (7.202)% | Z分数 -1 | (8.424)% |
| Z分数 +1 | 4.800% | Z分数 +1 | 10.238% | Z分数 +1 | 10.107% |
| Z分数 -2 | (8.291)% | Z分数 -2 | (15.530)% | Z分数 -2 | (17.690)% |
| Z分数 +2 | 9.164% | Z分数 +2 | 17.760% | Z分数 +2 | 19.373% |
| 峰度 | 1.156 | 峰度 | 3.937 | 峰度 | 4.283 |
| 偏度 | (0.146) | 偏度 | 0.247 | 偏度 | 0.196 |
| 计数 | 248 | 计数 | 248 | 计数 | 248 |
| | | 市场相关性 | 0.598 | 市场相关性 | 0.527 |

##### 4.1.2.2 收益率直方图

月度收益率摘要

| Ticker1 | ^GSPC |
|---|---|
| 股票代号描述 | 标普500 |
| 开始日期 | 2000年1月1日 |
| 结束日期 | 2020年9月30日 |
| 间隔 | 1月 |
| 板块 | 消费者防御 |
| 行业 | 折扣店 |
| 源数据范围 | Ticker1_tblReturn(Returns) |

| Ticker2 | WMT |
|---|---|
| 股票代号描述 | 沃尔玛公司 |
| 开始日期 | 2000年1月1日 |
| 结束日期 | 2020年9月30日 |
| 间隔 | 1月 |
| 板块 | 消费者防御 |
| 行业 | 折扣店 |
| 源数据范围 | Ticker2_tblReturn(Returns) |

| Ticker3 | TGT |
|---|---|
| 股票代号描述 | 塔吉特公司 |
| 开始日期 | 2000年1月1日 |
| 结束日期 | 2020年9月30日 |
| 间隔 | 1月 |
| 板块 | 消费者防御 |
| 行业 | 折扣店 |
| 源数据范围 | Ticker3_tblReturn(Returns) |

![](img/3d43132fc434376ae4bad2f2bc63ca59_148_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_148_1.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_148_2.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_148_3.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_149_0.png)

上图展示了沃尔玛、塔吉特、微软、甲骨文和标普500指数的收益率直方图。

##### 4.1.2.3 Excel 公式

以下展示了用于计算所有股票代号数值摘要的Excel函数和公式：

| 标签 | 详情 |
|-------|---------|
| Ticker3 | TGT |
| 股票代号描述 | 塔吉特公司 |
| 开始日期 | 2000年1月1日 |
| 结束日期 | 2020年12月31日 |
| 间隔 | 月度 |
| 板块 | 消费者防御 |
| 行业 | 折扣店 |
| 源数据范围 | Ticker3_tblReturns[Return] |
| 平均回报率 | 1.085% =AVERAGE(INDIRECT(H$12)) |
| 中位数回报率 | 0.466% =MEDIAN(INDIRECT(H$12)) |
| 方差 | 0.617% =VAR.S(INDIRECT(H$12)) |
| 标准差 | 7.852% =STDEV.S(INDIRECT(H$12)) |
| 变异系数 - 月度 | 7.237 =H17/H15 |
| 年化平均回报率 | 13.02% =(1+H15)^12-1 |
| 年化方差 | 7.399% =H17*12 |
| 年化标准差 | 27.201% =SQRT(H20) |
| 变异系数 - 年度 | 2.090 =H21/H19 |
| 最小回报率 | (20.04%) =MIN(INDIRECT(H$12)) |
| 最大回报率 | 27.092% =MAX(INDIRECT(H$12)) |
| 回报率范围 | 47.132% =H24-H23 |
| 最低价格 | 15.819 =MIN(INDIRECT($G$5 & "_tblReturns[AdjClose]")) |
| 最高价格 | 154.350 =MAX(INDIRECT($G$5 & "_tblReturns[AdjClose]")) |
| 价格范围 | 138.531 =H27-H26 |
| 第一四分位数 | (3.873%) =QUARTILE.INC(INDIRECT(H$12),1) |
| 中位数 | 0.466% =QUARTILE.INC(INDIRECT(H$12),2) |
| 第三四分位数 | 5.340% =QUARTILE.INC(INDIRECT(H$12),3) |
| 四分位距 | 9.213% =H32-H30 |
| 异常值 - 下界 | (17.693%) =H30-(H33*1.5) |
| 异常值 - 上界 | 19.162% =H32+(H33*1.5) |
| Z分数 | (0.256) =(H15-H18)/H18 |
| Z分数 +1 | 8.935% =H15+H18 |
| Z分数 -2 | (14.621%) =H15-(2*H18) |
| Z分数 +2 | 16.785% =H15+(2*H18) |
| 峰度 | 0.600 =KURT(INDIRECT(H$12)) |
| 偏度 | 0.363 =SKEW(INDIRECT(H$12)) |
| 计数 | 249 =COUNTA(INDIRECT(H$12)) |
| 市场相关性 | 0.501 =CORREL(Ticker3_tblReturns[Return],Ticker1_tblReturns[Return]) |

对于股票代号3，公式引用了一个名为 `Ticker3_tblReturns[Return]` 的区域名称。此区域名称引用的是工作表 Ticker3 中的一个 Excel 表格列。`Ticker3_tblReturns` 是该 Excel 数据表的名称。`[Return]` 是该 Excel 数据表中一个列的名称。

## 4.1 简介

![](img/3d43132fc434376ae4bad2f2bc63ca59_151_0.png)

##### 4.1.2.4 Ticker2、Ticker3 工作表

![](img/3d43132fc434376ae4bad2f2bc63ca59_151_1.png)

“Ticker3”工作表的数据源是另一个 Excel 工作簿。数据源工作簿显示在单元格 I19 中。数据源工作簿是我们第33章中创建的工作簿。

## M 代码

我们将调整“Ticker3”工作表中 *Power Queries* 的 *M 代码*，以便为 Excel 数据源名称查找区域名称 *Ticker3_SourceFile*。此 *M 代码* 技巧在第3章中已作演示。

##### 4.1.2.5 Ticker1 工作表

“Ticker1”工作表的结构与“Ticker2”和“Ticker3”相同。唯一缺失的是板块、行业和摘要表。股票代码的类型有很多。许多股票代码没有板块、行业和摘要信息。

##### 4.1.2.6 刷新所有数据

我们将从*数据*选项卡中点击*刷新所有*，从三个闭源 Excel 工作簿中检索数据。

### 4.2 集中趋势度量

*集中趋势度量*的目的是确定数据集分布的聚集位置。下面我们讨论两种集中趋势度量：均值和中位数。尽管均值和中位数各有优缺点，但均值是两者中更重要的一个。

#### 4.2.1 算术平均值（平均数）

我们将探讨数据集集中趋势的两种度量。第一种是算术平均值或平均数。在数学上，其定义为

$$\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n}$$

*AVERAGE* Excel 函数用于计算算术平均值。常有人说，平均数受极端值影响。

### 4.2.2 年化月度回报率

我们经常需要将月度回报率数据进行年化处理。将月度回报率转换为年度回报率的公式为

$$((1 + \text{平均月度回报率})^{12}) - 1$$

#### 4.2.3 中位数

数据集集中趋势的另一种度量是中位数。中位数是数据集的中间观测值。*MEDIAN* Excel 公式用于计算中位数。常有人说，中位数不受极端值影响。

#### 4.2.4 Excel 函数

以下展示了针对 *Consumer Defensive*（消费防御）板块、*Discount Stores*（折扣店）行业、*Technology*（科技）板块 *Software—Infrastructure*（软件—基础设施）行业以及标普 500 指数（S&P 500）的公司，用于计算均值、中位数和年化均值的 Excel 函数。

我们可以看到，来自同一板块和行业的公司聚集在相同的中位数附近，即极端值不影响中位数值。而来自同一板块和行业的公司并不围绕相同的均值聚集，即极端值影响均值。

### 4.3 离散度度量

集中趋势度量的目的在于告诉我们数据围绕集中趋势度量或均值聚集的紧密或松散程度。

#### 4.3.1 方差

对于数据集中的每个数据，我们都想知道它距离均值有多远。这个差异可以是正的，也可以是负的。了解数据集围绕均值聚集紧密或松散程度的一种方法是将差异求和。这种方法的问题在于负数和正数会相互抵消。统计学家提出了一种方法：将每个差异的平方求和。然后，统计学家将这个平方差异的总和除以数据集的大小，以得到数据集中每个数据的平均差异。总体方差的公式为

$$\sigma^2 = \frac{\sum_{i=1}^{N}(x_i - \mu)^2}{N}$$

样本方差的公式为

$$s^2 = \frac{\sum_{i=1}^{n}(x_i - \bar{x})^2}{n - 1}$$

*VAR.S* EXCEL 函数用于计算样本方差。

#### 4.3.2 年化月度方差

将月度方差转换为年度方差的公式为

$$\sigma_T = \sigma_t * \sqrt{T}$$

- 其中
- $\sigma_t =$ 月度标准差
- T = 月份数。

#### 4.3.3 标准差

方差的一个问题是，方差的单位是其对应数据单位的平方。这就是标准差常被引用的原因。标准差是方差的平方根。

总体*标准差*的公式为

$$\sigma = \sqrt{\frac{\sum_{i=1}^{N}(x_i - \mu)^2}{N}}$$

样本标准差的公式为

$$s = \sqrt{\frac{\sum_{i=1}^{n}(x_i - \bar{x})^2}{n - 1}}$$

*STDEV.S* EXCEL 函数用于计算样本标准差。

#### 4.3.4 年化月度标准差

将月度标准差转换为年度标准差的公式为

$$\sigma_T = \sigma_t * \sqrt{T}$$

- 其中
- $\sigma_t =$ 月度标准差
- T = 月份数。

#### 4.3.5 变异系数

解释标准差和方差的一个问题是，很难判断报告数字的重要性。在金融领域，较大的标准差或较大的方差等同于较高的风险。事实证明，标准差数字可能具有误导性。

在金融领域，我们希望有较高的平均值和较低的标准差。我们想要的是每单位均值下的最低风险，即标准差除以均值的比率。这个比率被称为*变异系数*。*变异系数*的公式为

$$CV_x = \frac{s}{\bar{x}}$$

#### 4.3.6 Excel 函数

以下展示了针对 *Consumer Defensive*（消费防御）板块、*Discount Stores*（折扣店）行业、*Technology*（科技）板块 *Software—Infrastructure*（软件—基础设施）行业以及标普 500 指数（S&P 500）的公司，用于计算均值、方差、年化均值和年化方差的 Excel 函数及公式。

### 4.4 相对位置度量

*相对位置度量*描述了数据集中特定测量值的相对位置。在分析相对位置时，我们首先假设数据集已按升序排序。

#### 4.4.1 四分位数

当我们讨论四分位数时，我们是在将数据集分成四个相等的部分。数据集按从小到大排序。四分位数的锚点视角是数据集中的最小值。
第一个四分位数意味着它大于升序排列数据集的前25%。第二个四分位数意味着它大于前50%。第三个四分位数意味着它大于前75%。第二个四分位数与数据集的中位数相同。四分位距是第三个四分位数与第一个四分位数之差。
*QUARTILE.INC* Excel 函数用于计算四分位数。该函数使用 1 表示第一四分位数，2 表示第二四分位数，3 表示第三四分位数。

#### 4.4.2 四分位距

四分位距定义为第三四分位数减去第一四分位数。四分位距用于寻找异常值和绘制箱线图。四分位距包含数据集的一半数据。

### 4.4.3 异常值

异常值是指与均值相距很远的极端值。异常值定义为大于或小于四分位距值1.5倍的值。

### 4.4.4 Z-分数

*Z-分数*的锚点视角是数据集的均值。*Z-分数*表示一个数据点偏离数据集均值多少个标准差。正的*Z-分数*表示该数字大于数据集的均值。负的*Z-分数*表示该数字小于数据集的均值。
*Z-分数*的公式为
$$z = \frac{x - \bar{x}}{s}$$
Z-分数将数据集转换为均值为0、标准差为1的数据集。
根据经验法则，对于呈钟形分布的数据集，大约68%的观测值的Z-分数在-1和1之间，大约95%的观测值的Z-分数在-2和2之间。

#### 4.4.5 Excel 函数

以下展示了针对 *Consumer Defensive*（消费防御）板块、*Discount Stores*（折扣店）行业、*Technology*（科技）板块 *Software—Infrastructure*（软件—基础设施）行业以及标普 500 指数（S&P 500）的公司，用于计算均值、方差、年化均值和年化方差的 Excel 函数及公式。

## 4.5 形状的度量

#### 4.5.1 偏度

*偏度*表示数据集的分布相对于均值是左偏或右偏，还是关于均值对称。

*零偏度*意味着分布是对称的，均值等于中位数。

*正偏度*意味着分布向右偏斜，且中位数位于均值下方或左侧。

*负偏度*意味着分布向左偏斜，且中位数位于均值上方或右侧。

请注意，零偏度时，分布的峰值在中间。正偏度时，峰值向左。负偏度时，峰值向右。

#### 4.5.2 峰度

*峰度*衡量分布的尖峭程度或平坦程度。正峰度表示分布相对尖峭。负峰度表示分布相对平坦。

#### 4.5.3 Excel 函数

下图显示了针对*消费防御*板块、*折扣店*行业、以及*科技*板块*软件—基础设施*行业公司与标普500指数的偏度和峰度的Excel函数。

## 4.6 线性关系的度量

#### 4.6.1 相关系数

相关系数是衡量两个数据集之间线性关系强弱的指标。相关系数是一个介于-1和1之间的数字。1表示完全正相关，-1表示完全负相关。使用Excel的CORREL函数来计算两个数据集之间的相关性。

#### 4.6.2 Excel 函数

下图显示了标普500指数中，消费防御板块、折扣店行业与科技板块软件—基础设施行业公司收益率之间的相关性的Excel函数。

### 4.7 箱线图

*箱线图*是一种数据集的图形化表示，它通过一个方框展示数据集的四分位数，并特别强调了中间的两个四分位数。箱线图会突出显示数据集的第25百分位数、中位数和均值、第75百分位数、非异常值中的最大或最小数值，以及异常值。*传统上，箱线图以水平方式展示。本节将讨论垂直展示的箱线图，因为Excel有一个内置的垂直箱线图。* Excel的箱线图图表是在Excel 2016中添加的。

### 4.7.1 异常值

异常值定义为：大于第3四分位数 + 1.5 * (第3四分位数 - 第2四分位数)，或小于第2四分位数 - 1.5 * (第3四分位数 - 第2四分位数) 的数值。第3四分位数减去第2四分位数被称为四分位距。

正异常值的公式为

大于第3四分位数 + 1.5 * 四分位距。

负异常值的公式为

小于第2四分位数 – 1.5 * 四分位距。

### 4.7.2 极端异常值

极端异常值使用乘数3而不是1.5。
极端正异常值的公式为

大于第3四分位数 + 3 * 四分位距。

极端负异常值的公式为

小于第2四分位数 – 3 * 四分位距。

#### 4.7.3 垂直须线

*箱线图*有从第3四分位数向上延伸的垂直线，以及从第2四分位数向下延伸的垂直线。这些垂直线被称为*须线*。大多数人定义这两条须线延伸到数据集的最大值和最小值。Excel使用的另一种更实用的定义是：上须线从方框顶部延伸到小于或等于1.5倍四分位距的最大数据点，下须线从方框底部延伸到大于1.5倍四分位距的最小数据点。根据这种定义，须线代表非异常值的数据范围。在这种定义下，异常值显示为须线上方和下方的数据点。

### 4.7.4 中位数与均值

*箱线图*中间的水平线是第3四分位数的起点。该水平线也代表数据集的中位数和第50百分位数。Excel的*箱线图*还用“x”标记表示均值。如果“x”在水平中位数线上方，则表示有较大的正数影响了均值。如果“x”在水平中位数线下方，则表示有较大的负数影响了均值。

### 4.8 Excel 收益率箱线图工作簿

在本节中，我们将使用Excel收益率工作簿来演示和研究*箱线图*。该工作簿有一个“Summary”工作表，其中包含创建*箱线图*所需的数字统计数据，并有标普500指数、沃尔玛和塔吉特的*箱线图*。它包含四个收益率数据表。工作表“Ticker1”、“Ticker2”和“Ticker3”包含我们在第3章创建的收益率工作簿。工作表“Ticker123”有一个表格，合并了来自工作表“Ticker1”、“Ticker2”和“Ticker3”的收益率数据。这个合并的收益率信息表是创建合并*箱线图*所必需的。

### 4.8.1 Summary 工作表

“Summary”工作表的顶部包含创建和描述*箱线图*所需的数字统计数据。

“Summary”工作表的底部包含标普500指数、沃尔玛和塔吉特的*箱线图*。

### 4.8.2 Ticker1, Ticker2, Ticker3 工作表

Ticker1、Ticker2和Ticker3工作表包含每个股票代码的收益率数据。每个工作表的源数据是一个独立的Excel工作簿。该独立Excel工作簿就是我们在第3章创建的收益率工作簿。我们使用*Power Query*从该独立工作簿中检索数据。下图展示了来自“Ticker3”工作表的内容。

#### 4.8.3 Ticker123 工作表

Ticker123工作表包含一个表格，其中有一列用于其他工作表的收益率。每一列都由一个动态数组公式填充。因为单元格A2包含一个动态公式，选中单元格A2会使Excel高亮显示该动态公式所代表的单元格。按下组合键`ctrl+~`可以显示单元格A2、B2、B3的动态公式。动态公式仅在Excel 365中可用。

## 4.9 在 Excel 中创建箱线图

#### 4.9.1 单个箱线图

在本节中，我们将为Ticker2工作表的收益率数据创建一个箱线图。

-   (1) 选择“Return”列。
-   (2) 从“插入”选项卡中，点击“箱形图”。
-   (3) 从“图表设计”选项卡中，在“快速布局”中选择布局2。
-   (4) 在图表上单击鼠标右键，选择“无填充”。

生成的WMT（沃尔玛）箱线图显示，非异常值的收益率范围在11.74%到-11.81%之间。有两个上异常值收益率和两个下异常值收益率。

### 4.9.2 合并箱线图

要创建合并箱线图，我们首先需要创建一个表格，将3个股票代码的收益率放在一个表中，每种收益率占一列。要获取Ticker 1的收益率数据，请在单元格A2中输入动态数组区域名称*Ticker1_tblReturns[Return]*。

输入动态数组区域名称后，Excel将自动用Ticker1的收益率信息填充A列。这通过高亮显示A列中的数据来表示。

对 ticker2 和 ticker3 的回报信息执行相同操作，在单元格 B2 中输入动态数组范围名称 *Ticker2_tblReturns[Return]*，在单元格 C2 中输入 *Ticker3_tblReturns[Return]*。

选中单元格 C3，您会在公式栏中看到一个灰色的 *Ticker3_tblReturns[Return]* 动态公式。这表明单元格 C3 是 *Ticker3_tblReturns[Return]* 动态公式的一部分。

![](img/3d43132fc434376ae4bad2f2bc63ca59_170_0.png)

接下来，从“插入”选项卡中选择“箱形图”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_170_1.png)

接下来，在“图表设计”选项卡的“快速布局”中选择布局 5。

![](img/3d43132fc434376ae4bad2f2bc63ca59_171_0.png)

右键单击第一个箱形图并选择“无填充”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_171_1.png)

对第二个和第三个箱形图执行相同操作。现在让我们修复图例标签。右键单击第一个箱形图并选择“选择数据”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_172_0.png)

选择 Ticker1Return，然后单击“编辑”。要将 shortName 设为系列名称，请在工作表 Ticker1 中指明单元格 I8。

![](img/3d43132fc434376ae4bad2f2bc63ca59_172_1.png)

对 ticker 2 和 ticker 3 的系列名称执行相同操作。

突出显示 X 轴标签，然后按 *delete* 键以删除图表底部的“1”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_173_0.png)

要添加垂直轴标题，请执行以下操作：

(1) 从“图表设计”选项卡中的“添加图表元素”按钮中，单击“主要纵坐标轴”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_173_1.png)

单击“坐标轴标题”，然后选择“编辑文本”。将坐标轴标题设为“回报率”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_174_0.png)

以下是最终合并的箱形图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_174_1.png)

## 4.10 使用 Python 计算 AAPL、MSFT 和标准普尔 500 指数的 5 年回报率数值度量

以下是用于计算 AAPL、MSFT 和标准普尔 500 指数 5 年回报率数值度量的 Python 代码。

```
bash
[20] 1 pip install yfinance
```

```python
#日期：2020年6月8日
import yfinance as yf
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from scipy.stats import kurtosis, skew
from tabulate import tabulate
import datetime as dt #获取当前日期
from google.colab import files
```

```python
class Analyze_Stock:

    def __init__(self, Stock_Name, Start_T, End_T, T_Interval):

        self.__Stock_price = yf.download(Stock_Name,start=Start_T,End=End_T,interval = T_Interval)['Adj Close'].dropna()
        self.__Ret = self.__Stock_price.pct_change()[1:]

        monthly_data = yf.download(Stock_Name,start=Start_T,End=End_T,interval = '1mo')['Adj Close'].dropna()
        slice_object = slice(1, len(monthly_data), 12)

        self.__Yr_Ret = monthly_data[slice_object].pct_change()[1:]
        self.__count = len(self.__Stock_price)
        self.stock = Stock_Name
        self.start = Start_T
        self.end = End_T
        self.frequency = T_Interval
    def helper(self,N):
        return '{:0.3%}'.format(N)
```

```python
    def __helper_2(self,N):
        return '{:0.2f}'.format(N)

    def __helper_4(self,N):
        return '{:0.4f}'.format(N)

    def Mean_Ret(self):
        mean = np.mean(self.__Ret)
        return mean

    def Median_Ret(self):
        median = np.median(self.__Ret)
        return median

    def STD_Ret(self):
        std = np.std(self.__Ret)
        return std

    def Var_Ret(self):
        Var = np.var(self.__Ret)
        return Var
```

```python
    def Annual_Mean_Ret(self):
        mean = np.mean(self.__Yr_Ret)
        return mean

    def Annual_Median_Ret(self):
        median = np.median(self.__Yr_Ret)
        return median

    def Annual_Std(self):
        std = np.std(self.__Yr_Ret)
        return std

    def Annual_Var(self):
        var = np.var(self.__Yr_Ret)
        return var

    def Min_Ret(self):
        Min = min(self.__Yr_Ret)
        return Min
```

```python
    def Max_Ret(self):
        Max = max(self.__Yr_Ret)
        return Max

    def Range_Ret(self):
        Range = max(self.__Yr_Ret)-min(self.__Yr_Ret)
        return Range

    def Min_Price(self):
        Min = min(self.__Stock_price)
        return Min

    def Max_Price(self):
        Max = max(self.__Stock_price)
        return Max

    def Range_Price(self):
        Range = max(self.__Stock_price)-min(self.__Stock_price)
        return Range

    def quartile_tile(self):
        quartile = np.quantile(self.__Ret,0.25)
        return quartile
```

```python
    def half_tile(self):
        half = np.quantile(self.__Ret,0.5)
        return half

    def Tquartile_tile(self):
        Tquartile = np.quantile(self.__Ret,0.75)
        return Tquartile

    def interquartile(self):
        Int_quartile = np.quantile(self.__Ret,0.75)-np.quantile(self.__Ret,0.25)
        return Int_quartile

    def kurt(self):
        Kurt = kurtosis(self.__Stock_price)
        return Kurt

    def skewness(self):
        Skew = skew(self.__Stock_price)
        return Skew

    def get_count(self):
        return self.__count

    def CoV(self):
        cov = np.std(self.__Ret)-np.mean(self.__Ret)
        return cov
```

```python
#计算相关系数
    def Market_corr(self):
        SNP = yf.download('^GSPC',start=self.start,End=self.end,interval = self.frequency)['Adj Close'].dropna()
        corr = np.corrcoef(SNP,self.__Stock_price)
        return corr[0,1]

    def Get_summary(self):
        dict_data = {
            'Measures' : ['开始日期','结束日期', '频率','平均回报', '回报中位数', '标准差', '方差', '年均平均回报','年均回报中位数','年化标准差', '年化方差','最小回报','最大回报','回报范围','最低价', '最高价','价格范围','25%分位数','50%分位数','75%分位数','四分位距', '峰度','偏度','数量','变异系数','与标准普尔500指数的市场相关性'],
            self.stock : [self.start, self.end,self.frequency, self.__helper(self.Mean_Ret()),self.__helper(self.Median_Ret()), self.__helper(self.STD_Ret()),self.__helper(self.Var_Ret()),self.__helper(self.Annual_Mean_Ret()), self.__helper(self.Annual_Median_Ret()),self.__helper(self.Annual_Std()),self.__helper(self.Annual_Var()), self.__helper(self.Min_Ret()),self.__helper(self.Max_Ret()),self.__helper(self.Range_Ret()),self.__helper(self.Min_Price()), self.__helper(self.Max_Price()),self.__helper_2(self.Range_Price()),self.__helper(self.quartile_tile()), self.__helper(self.Tquartile_tile()),self.__helper(self.interquartile()),self.__helper_4(self.kurt()), self.__helper_4(self.skewness()),self.get_count(),self.__helper_4(self.CoV()),self.__helper_4(self.Market_corr())]
        }
        frame_data = pd.DataFrame(dict_data)
        #print(self.__Stock_price)
        #print(self.__Ret)
        return frame_data
```

```python
##允许用户输入开始和结束日期及时间间隔
def Usr_input():
    #初始化日期
    previousday = dt.date.today()-dt.timedelta(days=1) #获取前一天的日期
    Default_end = previousday.strftime("%Y-%m-%d") #更改默认日期时间的格式
    years_ago = dt.date.today()-dt.timedelta(days=5 * 365)
    Default_start = years_ago.strftime("%Y-%m-%d")

    #请求用户输入
    #如果用户未输入值，则设置默认值
    Start = input('请输入开始日期（' + '默认为5年前，' + Default_start + ')-->') or Default_start
    End = input('请输入结束日期（默认为昨天，' + Default_end + ')-->') or Default_end
    T_interval = input('请输入日期间隔（1d,1wk,1mo 默认为1mo)-->') or '1mo'

    print("")
    return Start, End, T_interval
```

```python
##允许用户输入股票名称
def Stock_input():
    Stock = []
    Stock.append(input('请输入股票代码 '+str(1)+'（默认为AAPL)-->') or 'AAPL') #使用or操作设置默认输入
    Stock.append(input('请输入股票代码 '+str(2)+'（默认为MSFT)-->') or 'MSFT')
    return Stock

##返回股票报告摘要
def get_all_summary():
    
    stocks=Stock_input()

    (macro_start, macro_end, macro_T_interval) = Usr_input()

##获取标准普尔市场报告
    Market_ind = Analyze_Stock('^GSPC',macro_start,macro_end,macro_T_interval)
    M_summary = Market_ind.Get_summary()

    summary_append = []
    summary_append.append(M_summary)
##将股票报告附加到其中
    for i in range(2):
        test = Analyze_Stock(stocks[i],macro_start,macro_end,macro_T_interval)
        summary = test.Get_summary()
        summary_append.append(summary[test.stock])

    summary_append = pd.concat(summary_append,axis=1)
    return summary_append,stocks,macro_start, macro_end, macro_T_interval
```

## 收益率的数值摘要测量

python
#生成摘要测量报告
#询问用户输入
(Total_summary,stocks,macro_start, macro_end, macro_T_interval) = get_all_summary()

#将sp500插入stocks列表
stocks.insert(0,'GSPC')

please enter ticker 1(default be AAPL)-->AAPL
Please enter ticker 2(default be MSFT)-->MSFT
Enter start date(Default = 5 Years ago, 2016-04-11)-->2016-04-11
Enter end date(Default = Yesterday, 2021-04-09)-->2021-04-09
Enter date interval(1d,1wk,1mo Default = 1mo)-->1mo

[*..........100%..........*] 1 of 1 completed
[*..........100%..........*] 1 of 1 completed
[*..........100%..........*] 1 of 1 completed
[*..........100%..........*] 1 of 1 completed
[*..........100%..........*] 1 of 1 completed
[*..........100%..........*] 1 of 1 completed
[*..........100%..........*] 1 of 1 completed
[*..........100%..........*] 1 of 1 completed
[*..........100%..........*] 1 of 1 completed

python
1 print("")
2 print('Numerical Summary Measures of Rate of Returns')
3 print(' ')
4 print(tabulate(Total_summary, showindex=False, headers=Total_summary.columns,tablefmt="github"))

| 测量指标             | ^GSPC       | AAPL        | MSFT        |
|----------------------|-------------|-------------|-------------|
| 开始日期             | 2016-04-11  | 2016-04-11  | 2016-04-11  |
| 结束日期             | 2021-04-09  | 2021-04-09  | 2021-04-09  |
| 频率                 | 1mo         | 1mo         | 1mo         |
| 平均收益率           | 1.228%      | 3.289%      | 2.917%      |
| 中位数收益率         | 1.798%      | 4.483%      | 2.640%      |
| 标准差               | 4.274%      | 8.265%      | 4.757%      |
| 方差                 | 0.183%      | 0.683%      | 0.226%      |
| 年化平均收益率       | 10.310%     | 44.782%     | 43.943%     |
| 年化中位数收益率     | 10.195%     | 42.031%     | 41.964%     |
| 年化标准差           | 3.828%      | 28.872%     | 6.512%      |
| 年化方差             | 0.147%      | 8.336%      | 0.424%      |
| 最小收益率           | 5.389%      | 8.548%      | 38.054%     |
| 最大收益率           | 15.186%     | 80.317%     | 53.436%     |
| 收益率范围           | 10.074%     | 77.959%     | 15.382%     |
| 最低价格             | 2096.95     | 22.36       | 47.25       |
| 最高价格             | 4128.80     | 133.00      | 255.85      |
| 价格范围             | 2031.85     | 110.64      | 208.60      |
| 25%分位数            | -0.060%     | -1.631%     | 0.195%      |
| 50%分位数            | 1.798%      | 4.483%      | 2.640%      |
| 75%分位数            | 3.453%      | 9.095%      | 5.698%      |
| 四分位距             | 3.513%      | 10.726%     | 5.503%      |
| 峰度                 | 0.1441      | -0.05432    | -0.07474    |
| 偏度                 | 0.7535      | 1.124       | 0.6674      |
| 计数                 | 60          | 60          | 60          |
| 变异系数             | 0.03047     | 0.04976     | 0.0184      |
| 与标普500的市场相关性 | 1.0        | 0.9411      | 0.9525      |

python
#将摘要测量结果下载为csv文件
Total_summary.to_csv('Chapter4_Summary.csv')
files.download('Chapter4_Summary.csv')

### 4.11 总结

数值测量从不同的视角观察数据集。以下是五种不同的视角：

- 1. 集中趋势测量或位置测量：
   a. 算术平均数，
   b. 中位数。

   这组指标告诉我们数据集的中心位置。

- 2. 离散程度测量：
   a. 标准差，
   b. 方差。

   这组指标告诉我们数据集的分散程度。

- 3. 相对位置测量：
   a. 四分位数，
   b. Z分数。

   这组指标告诉我们一个数据值在数据集中的相对位置。

- 4. 形状测量：
   a. 偏度。

   该指标告诉我们数据集相对于均值或中位数是否对称。

- 5. 线性关系测量：
   a. 相关系数。

   该指标告诉我们两个变量之间的线性关系。

本章在苹果、微软、塔吉特、沃尔玛的收益率数据以及标普500指数上演示了这些概念。收益率数据的来源是雅虎财经。

## 参考文献

- Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With Vba.,” Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. “Python for Professionals: Learning Python as a Second Language.,” BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.,” O’Reilly Media, 2017.

## 概率概念及其分析

### 5.1 引言

在本章的5.2节，我们将讨论数据呈现。5.3节讨论概率，5.4节讨论组合。排列将在5.5节讨论，最后我们在5.6节总结本章。

### 5.2 数据呈现

在前面的章节中，我们学习了如何从数据集中分析和提取信息。其中隐含了我们拥有所有需要的数据项。我们现在将处理并非如此的情况。由于成本高昂，我们将无法获得所有我们感兴趣进行分析的数据项。成本可能是时间、金钱或精力。

因为我们曾拥有所有需要的数据项，所以我们可以做出明确的陈述，例如“数据集的平均值是50”。但现在，我们将不得不改变我们明确的陈述，改为类似“数据集平均值为50的概率是90%”的说法。有趣的是，在做出明智的教育决策之前，并不一定要有一个明确的答案。

我们将要做的是，以系统的方式，获取感兴趣数据集的部分数据，然后，从这组部分数据出发，对完整数据集做出陈述。粗略地，我们可以将感兴趣的部分数据集称为*样本数据*。同样，我们可以粗略地将完整数据集称为*总体数据*。研究如何做到这一点的学科称为*推断统计学*。

我们需要研究的首要内容是*概率*。有趣的是，概率与推断统计学正好相反。在概率中，我们拥有总体数据。我们感兴趣的是获得特定样本数据的概率是多少。

因此，推断统计学基本上是：

样本数据 → 总体数据。

而概率基本上是：

总体 → 样本数据。

### 5.3 概率

概率中最基本的概念之一是，所有可能结果的总概率等于100%（通常称为1）。一个项目的概率介于0到100%之间（即介于0和1之间）。

作为推论，所有可能结果中所有项目的概率之和等于1。

假设有两个项目A和B，那么

概率 (A) + 概率 (B) = 1

因此，如果我们知道B的概率，我们可以通过重新排列上述公式得到A的概率：

概率 (A) = 1 – 概率 (B)

一个潜在的问题是找出所有可能结果的总数，并确定我们感兴趣的项目，然后找出这些项目占所有可能结果的百分比。

事件的概率 = \frac{\text{感兴趣的项目数}}{\text{所有可能结果的总数}}

例如，掷一个骰子的所有可能结果的总数是6，因为只有6个可能的数字。因此，掷出数字3的概率是1/6 = 0.17。如果我们改为掷两个骰子，那么所有可能结果的总数将是12。如果我们问掷两个骰子得到3点的概率是多少，概率将是2/12 = 0.17。

一个事件的概率意味着什么？如果我们掷骰子十次，数字3可能从未出现，或者出现了五次，这都有很大可能。这与我们期望的“骰子掷出3的概率是0.17”不符。

值得注意的是，随着我们增加掷骰子的次数，数字3出现的频率将趋近于0.17。计算机模拟最好地展示了这一点。下面是Excel中的计算机模拟。

#### 5.3.1 使用Excel VBA进行概率模拟

我们将进行一些计算机模拟来说明概率概念。例如，如果我们抛硬币5次、10次、50次、100次、500次和5000次，我们每次都会看到50%的正面吗？我们将创建一个Excel Visual Basic for Application (VBA)宏来模拟抛硬币并绘制结果图表。

![概率模拟器对话框](img/3d43132fc434376ae4bad2f2bc63ca59_181_0.png)

按下*概率*按钮将显示*概率模拟器*对话框。

![](img/3d43132fc434376ae4bad2f2bc63ca59_182_0.png)

我们将首先生成100个样本，每个样本包含5个值。为此，按照上图所示填写*概率模拟器*对话框，然后点击*运行*按钮，即可得到一个与下图类似的图表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_182_1.png)

在上图中，有一条横穿数值0.5的线，因为当有两个可能的数字且出现概率相等时，这就是其理论概率。

我们现在将演示增加每个样本的样本大小会发生什么。我们将通过展示样本大小为10、50、100和500时的图表来进行说明。

以下图表绘制了在100次尝试中，模拟抛掷一枚硬币10次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_183_0.png)

以下图表绘制了在100次尝试中，模拟抛掷一枚硬币50次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_184_0.png)

以下图表绘制了在100次尝试中，模拟抛掷一枚硬币100次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_185_0.png)

以下图表绘制了在100次尝试中，模拟抛掷一枚硬币500次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_186_0.png)

请注意，随着我们增加模拟抛掷硬币的次数，样本值会更加贴近0.5（1/2）的理论值。

以下图表绘制了在100次尝试中，模拟投掷一个六面骰子1000次的结果。骰子的每一面出现的机会均等。请注意，图表数据在理论值0.1667（1/6）附近波动。

![](img/3d43132fc434376ae4bad2f2bc63ca59_187_0.png)

##### 5.3.1.1 概率模拟Excel工作簿

Excel概率宏会创建一个包含三个工作表的新工作簿。第一个是随机工作表。每一列代表一个样本。模拟器对话框中的默认值是100个样本；这将导致随机工作表有100列数据。模拟器对话框中的默认值是每个样本包含五个值；这将导致每列有五个值。

![](img/3d43132fc434376ae4bad2f2bc63ca59_187_1.png)

每个单元格使用Excel的`RANDBETWEEN`函数生成随机数。第二个是汇总工作表。第6行和第7行是概率图的数据行。单元格A6显示随机工作表中A列值为1的单元格所占的百分比。单元格B7显示随机工作表中B列值为1的单元格所占的百分比。这里使用了Excel的`SUMIF`和`OFFSET`函数来显示某一列中值为1的百分比。

![](img/3d43132fc434376ae4bad2f2bc63ca59_188_0.png)

第7行显示的是我们预期的理论值。

![](img/3d43132fc434376ae4bad2f2bc63ca59_188_1.png)

第三个工作表是概率图。点击蓝色线，我们可以看到这条线的数据源是“汇总”工作表的第6行。点击红色线将显示其数据源是“汇总”工作表的第7行。

##### 5.3.1.2 Excel VBA代码

在概率模拟器工作簿处于活动状态时，按下*Alt-F11*键；这将打开Excel的集成开发环境（IDE）。VBA代码是*frmProbability*窗体的一部分。

![](img/3d43132fc434376ae4bad2f2bc63ca59_190_0.png)

要查看代码：

- (1) 双击`frmProbability`。
- (2) 双击运行按钮。

以下是概率模拟器的VBA代码：

```
Option Explicit
'********** https://www.amazon.com/author/pythonexcelvba **********
'********** ...
Private Sub cmdCancel_Click()
    Unload Me
End Sub

Private Sub cmdRun_Click()
    If Me.txtSamples < 1 Or Me.txtSamples > 500 Then
        MsgBox "Please enter a number for the Samples between 1 and 500", _
        vbExclamation, "Probability Simulator"
        Exit Sub
    ElseIf Me.txtValues < 1 Or Me.txtValues > 65536 Then
        MsgBox "Please enter a number for the Values between 1 and 65536", _
        vbExclamation, "Probability Simulator"
        Exit Sub
    ElseIf Me.txtPossibleNum < 0 Then
        MsgBox "Please enter a number greater than 0 for the PossibleNum.", _
        vbExclamation, "Probability Simulator"
        Exit Sub
    End If
    Me.Hide
    ProbabilitySimulation
    Application.StatusBar = False
    Unload Me
End Sub
```

```
vba
'/************************************************************
'/Purpose:This procedure randomly chooses between 0 and 1 and then
'           graphs the percentage of 1s in each sample
'/Date: Oct-10-2020
'************************************************************
Sub ProbabilitySimulation()

    Dim lSamples As Long
    Dim lValues As Long
    Dim lBegin As Long
    Dim lEnd As Long
    Dim wbProbability As Workbook
    Dim wsRandom As Worksheet
    Dim wsSummary As Worksheet
    Dim rCell As Range
    Dim rRandom As Range
    Dim lRow As Long
    Dim lColumn As Long
    Dim vProb As Variant
    Dim dtStart As Date

    lSamples = Me.txtSamples
    lValues = Me.txtValues
    lBegin = 1
    lEnd = Me.txtPossibleNum

    Set wbProbability = Workbooks.Add
    Set wsRandom = wbProbability.Worksheets.Add
    Set wsSummary = wbProbability.Worksheets.Add

    wsRandom.Name = "Random"
    wsSummary.Name = "Summary"
    Application.Calculation = xlCalculationManual
    With wsRandom
        .Name = "Random"
        Set rRandom = .Range("a1").Resize(lValues, lSamples)
    End With

    dtStart = VBA.Now()
    ReDim vProb(1 To lValues, 1 To lSamples)

    For lColumn = 1 To lSamples

        wsRandom.Cells(1, 1).Offset(0, lColumn - 1).Resize(lValues, 1).FormulaR1C1 = _
            "=RANDBETWEEN(" & lBegin & "," & lEnd & ")"
    Next

    'change formulas to values
    wsRandom.Cells(1, 1).CurrentRegion.Value = wsRandom.Cells(1, 1).CurrentRegion.Value

    With wsSummary
        .Range("a1").Value = "Summary"
        .Range("a2").Value = 1
        .Range("B2").Value = 2
        .Range("a2:b2").AutoFill Destination:=.Range("a2").Resize(1, lSamples), Type:=xlFillDefault
        .Range("A4").Value = "Flipping Coin: Percent Head"
    End With

    ' Set rRandom = wbProbability.Worksheets("Random").Range("a1").CurrentRegion
    With wsSummary.Range("a6").Resize(1, lSamples).Cells
        .FormulaR1C1 = "=SUMIF(OFFSET(Random!R[-5]C,,," & lValues & ",1),1)/" & lValues
        .Offset(1, 0).Value = (1 / Me.txtPossibleNum)
    End With

    'Charting with Shape object instead of Chart object
    Dim chrt As Shape
    Set chr1 = wssummary.Shapes.AddChart2(227, xlLine)
    With chr1.Chart
        .Axes(xlValue).MaximumScale = 1
        .SetSourceData Source:=wssummary.Range("c6").CurrentRegion
        .SetElement (msoElementPrimaryCategoryAxisTitleAdjacentToAxis)
        .Axes(xlCategory, xlPrimary).AxisTitle.Text = "Sample Number"
        .SetElement (msoElementPrimaryValueAxisTitleAdjacentToAxis)
        .Axes(xlValue).HasTitle = True
        .Axes(xlValue).AxisTitle.Text = "Probability"
        .ChartTitle.Text = "Probability Chart" & Chr(10) _
            & "Number of Samples=" & lSamples & ","
            & "Sample Size=" & lValues & "," & Chr(10)
            & "Possible Outcomes=" & Me.txtPossibleNum
        .ChartTitle.Characters(Start:=1, Length:=17).Font.Size = 18
        .Legend.Delete
        .Axes(xlCategory).TickLabelSpacing = lSamples / 50
        .Location Where:=xlLocationAsNewSheet, Name:="Probability"
    End With

    On Error Resume Next
    Application.DisplayAlerts = False
    wbProbability.Worksheets("Sheet1").Delete
    Application.DisplayAlerts = True
    Application.Calculation = xlCalculationAutomatic
End Sub

Private Sub UserForm_Initialize()
    'Default dialog box values
    With Me
        .txtSamples = 100
        .txtValues = 5
        .txtPossibleNum = 2
    End With
End Sub
```

#### 5.3.2 在R中进行概率模拟

在本节中，我们将在R统计软件包中进行概率模拟。
*概率模拟器*函数是一个用于生成概率模拟的自定义函数。此函数有三个参数。第一个参数*N*告知函数在概率模拟中有多少种可能的结果，所有结果出现的概率相同。参数*Samples*表示要生成多少个样本。参数*samplesize*表示样本大小中包含多少个值。

![](img/3d43132fc434376ae4bad2f2bc63ca59_191_0.png)

## 5.3.3 Python中的概率模拟

##### 5.3.3.1 代码

```r
library(ggplot2)

sim <- data.frame(x = rep(1:100, each = 5), trial = 1:500)

sim$y <- rbinom(nrow(sim), size = 1, prob = 0.5)

ggplot(sim, aes(x = x, y = y)) +
  geom_point(alpha = 0.2) +
  geom_smooth(method = "glm", method.args = list(family = "binomial")) +
  labs(x = "Sample Number", y = "Probability")
```

下图展示了模拟在100次尝试中抛掷硬币五次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_192_0.png)

```r
library(ggplot2)

sim <- data.frame(x = rep(1:100, each = 10), trial = 1:1000)

sim$y <- rbinom(nrow(sim), size = 1, prob = 0.5)

ggplot(sim, aes(x = x, y = y)) +
  geom_point(alpha = 0.2) +
  geom_smooth(method = "glm", method.args = list(family = "binomial")) +
  labs(x = "Sample Number", y = "Probability")
```

下图展示了模拟在100次尝试中抛掷硬币十次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_192_1.png)

下图展示了模拟在100次尝试中抛掷硬币50次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_193_0.png)

下图展示了模拟在100次尝试中抛掷硬币100次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_193_1.png)

下图展示了模拟在100次尝试中抛掷硬币500次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_194_0.png)

下图展示了模拟在100次尝试中掷骰子1000次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_194_1.png)

```python
#Oct-16-2020 9AM A
import numpy as np # library to generate random numbers
import os # library to find current directory
import matplotlib.pyplot as plt

#generate random numbers
#N is possible outcomes
#size is the size of the sample
#number_of_sample is the number of samples to be generated
def PsudoRand(N
```

```python
import numpy as np  # library to generate random numbers

OUTPUT TERMINAL DEBUG CONSOLE PROBLEMS
Try the new cross-platform PowerShell https://aka.ms/pscore6

PS C:\Demo\Chapter5> & 'C:\Python\python.exe' 'c:\Users\john1\.vscode\extensions\ms-python.python-2020.9.114305\c
400' '--' 'C:\Demo\Chapter5\Chapter5_Probability_Simulation.py'
Creating graph for 2 equal outcomes, size 5, 100 samples in the folder C:\Demo\Chapter5
Creating graph for 2 equal outcomes, size 10, 100 samples in the folder C:\Demo\Chapter5
Creating graph for 2 equal outcomes, size 20, 100 samples in the folder C:\Demo\Chapter5
Creating graph for 2 equal outcomes, size 50, 100 samples in the folder C:\Demo\Chapter5
Creating graph for 2 equal outcomes, size 100, 100 samples in the folder C:\Demo\Chapter5
Creating graph for 2 equal outcomes, size 500, 100 samples in the folder C:\Demo\Chapter5
Creating graph for 2 equal outcomes, size 1000, 100 samples in the folder C:\Demo\Chapter5
PS C:\Demo\Chapter5> dir

Directory: C:\Demo\Chapter5

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        10/16/2020   9:34 AM           2100 Chapter5_Probability_Simulation.py
-a----        10/16/2020   9:34 AM          34373 Sample_100_Size_100_N_2.png
-a----        10/16/2020   9:34 AM          45640 Sample_100_Size_1000_N_2.png
-a----        10/16/2020   9:34 AM          65683 Sample_100_Size_100_N_2.png
-a----        10/16/2020   9:34 AM          41244 Sample_100_Size_500_N_2.png
-a----        10/16/2020   9:34 AM          52025 Sample_100_Size_50_N_2.png
-a----        10/16/2020   9:34 AM          68455 Sample_100_Size_5_N_2.png
```

下图展示了模拟在100次尝试中抛掷硬币五次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_196_0.png)

下图展示了模拟在100次尝试中抛掷硬币十次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_197_0.png)

下图展示了模拟在100次尝试中抛掷硬币50次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_197_1.png)

下图展示了模拟在100次尝试中抛掷硬币100次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_198_0.png)

下图展示了模拟在100次尝试中抛掷硬币500次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_198_1.png)

下图展示了模拟在100次尝试中掷骰子1000次的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_199_0.png)

### 5.4 组合

很多时候，当我们试图计算所有可能结果的总数时，需要找出一组值的*组合*。假设我们对字母A、B和C的所有可能排列方式感兴趣，且顺序不重要。也就是说，AB和BA被视为同一种排列。

组合的数学公式如下：

$nCr = \frac{n!}{r!(n - r)!}$

其中：
- $n$ = 列表中元素的总数。
- $r$ = 为组合选择的项目数量。

假设我们想从四个名字的列表中找出三个名字的所有可能组合。

Excel有一个名为COMBIN的内置函数，用于计算从一组值中选取组合的数量；如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_200_0.png)

点击“插入函数”图标会弹出“函数参数”对话框。此对话框显示COMBIN函数有两个参数：`Number`和`Number_chosen`。“函数参数”对话框说明COMBIN函数“返回给定项目数量的组合数”。

#### 5.4.1 使用Excel VBA列出组合

本节中，我们将使用一个Excel VBA宏，从四个名字的列表中找出三个名字的所有组合。

![](img/3d43132fc434376ae4bad2f2bc63ca59_200_1.png)

工作表`List`包含四个名字的列表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_201_0.png)

要运行程序，我们需要点击工作表`Main`上的*Combinations*按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_201_1.png)

按下*Run*按钮后，会从四个名字中选出三个名字的组合，结果以四行显示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_201_2.png)

#### 5.4.2 使用R列出组合

*R*函数根据参数*combinationsize*和*list*生成组合列表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_202_0.png)

第10和11行的*R*代码在*Console*中生成以下内容。

![](img/3d43132fc434376ae4bad2f2bc63ca59_202_1.png)

第12行的*R*代码生成以下输出，与*Excel*的输出一致。

| X1 | X2 | X3 |
|---|---|---|
| Bob | Tom | Wendy |
| Bob | Tom | Mary |
| Bob | Wendy | Mary |
| Tom | Wendy | Mary |

### 5.5 排列

很多时候，当我们试图计算所有可能结果的总数时，需要找出一组值的*排列*。假设我们对字母A、B和C的所有可能排列方式感兴趣，且顺序重要。也就是说，AB和BA是两种不同的排列。排列的概念可以帮助我们回答这个问题。

排列的数学公式如下：

$nPr = \frac{n!}{(n - r)!}$

其中：
- $n$ = 列表中元素的总数。
- $r$ = 为排列选择的项目数量。

*Excel*有一个名为*PERMUT*的内置函数，用于计算从一组值中选取排列的数量；如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_203_0.png)

点击*Insert Function*图标会弹出*Function Arguments*对话框。此对话框显示*PERMUT*函数有两个参数：*Number*和*Number_chosen*。“函数参数”对话框说明*PERMUT*函数“返回从总数中选取给定数量对象的排列数”。Excel计算得出，从四个名字中选取三个名字，共有二十四种可能的排列。很多时候，我们对排列的列表感兴趣。在下一节中，我们使用一个Excel宏来列出所有排列。

#### 5.5.1 使用Excel VBA列出排列

本节中，我们将使用一个Excel VBA宏，从四个名字的列表中找出三个名字的所有排列。

![](img/3d43132fc434376ae4bad2f2bc63ca59_203_1.png)

工作表*Data*包含四个名字的列表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_203_2.png)

要运行程序，我们需要在 *Main* 工作表上点击 *Permutation* 按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_204_0.png)

下图展示了在 *Main* 工作表上点击 *Permutation* 按钮后，从一个四个名字的列表中选取三个名字的所有可能排列。

![](img/3d43132fc434376ae4bad2f2bc63ca59_204_1.png)

## 5.5.2 使用 R 创建排列列表

需要使用R语言的 `gtools` 库来创建排列列表。

```r
library(gtools)
permutation.space<-readline("Please enter permutation list, separate by blank space: ")
permutation.space<-unlist(strsplit(permutation.space," "))
permutation.size<-readline("Please enter size of permutation list: ")
permutations<-permutations(n=length(permutation.space), r=as.integer(permutation.size), v=permutation.space, repeats.allowed=FALSE)
```

```
WARNING: Rtools is required to build R packages but is not currently installed. Please download and install the appropriate version of Rtools before proceeding:
https://cran.rstudio.com/bin/windows/Rtools/
Installing package into ‘C:/Users/john1/OneDrive/Documents/R/win-library/4.0’
(as ‘lib’ is unspecified)
trying URL 'https://cran.rstudio.com/bin/windows/contrib/4.0/gtools_3.8.2.zip'
Content type 'application/zip' length 336236 bytes (328 KB)
downloaded 328 KB
package ‘gtools’ successfully unpacked and MD5 sums checked
The downloaded binary packages are in
	C:\Users\john1\AppData\Local\Temp\Rtmp0SGTfb\downloaded_packages
```

第9、10和11行代码在控制台产生以下输出。

```
> permutation.space<-readline("Please enter permutation list, separate by blank space: ")
Please enter permutation list, separate by blank space: Bob Tom Wendy Mary
> permutation.space<-unlist(strsplit(permutation.space," "))
> permutation.size<-readline("Please enter size of permutation list: ")
Please enter size of permutation list: 3
```

第12行生成了以下排列列表，与Excel的输出结果一致。

|     | [,1] | [,2]  | [,3] |
|-----|------|-------|------|
|[1,] | "Bob"| "Mary"| "Tom"|
|[2,] | "Bob"| "Tom" | "Mary"|
|[3,] | "Mary"| "Bob"| "Tom"|
|[4,] | "Mary"| "Tom" | "Bob"|
|[5,] | "Tom" | "Bob" | "Mary"|
|[6,] | "Tom" | "Mary"| "Bob"|
|[7,] | "Bob" | "Wendy"| "Tom"|
|[8,] | "Bob" | "Tom" | "Wendy"|
|[9,] | "Wendy"| "Bob" | "Tom"|
|[10,]| "Wendy"| "Tom" | "Bob"|
|[11,]| "Tom" | "Wendy"| "Bob"|
|[12,]| "Tom" | "Bob" | "Wendy"|
|[13,]| "Bob" | "Mary"| "Wendy"|
|[14,]| "Bob" | "Wendy"| "Mary"|
|[15,]| "Mary"| "Bob" | "Wendy"|
|[16,]| "Mary"| "Wendy"| "Bob"|
|[17,]| "Wendy"| "Bob" | "Mary"|
|[18,]| "Wendy"| "Mary"| "Bob"|
|[19,]| "Bob" | "Wendy"| "Mary"|
|[20,]| "Bob" | "Mary"| "Wendy"|
|[21,]| "Mary"| "Wendy"| "Bob"|
|[22,]| "Mary"| "Bob" | "Wendy"|
|[23,]| "Wendy"| "Bob" | "Mary"|
|[24,]| "Wendy"| "Mary"| "Bob"|

### 5.6 总结

本章开始了我们对推断统计学的学习。我们首先考察了概率的基本概念，因为推断统计学需要利用概率从样本数据对总体进行推断。

我们学习推断统计学是为了完成以下任务：

样本数据 → 总体数据

我们学习概率是为了完成以下任务：

总体数据 → 样本数据

在本章中，我们分别在Excel、Python和R中进行了概率模拟，以说明概率的概念。我们模拟了抛掷一枚硬币得到“正面”的机会。从逻辑上，我们推断概率应为50%。在模拟中我们看到，在一次试验中抛掷的次数越多，结果就越接近50%。
我们还使用Excel和R列出了列表的组合和排列。

## 参考文献

- Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A. *Statistics for Business and Financial Economics 14th edition*, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. *Excel 2019 Power Programming With VBA.*, Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee. *Statistics for Business and Financial Economics*, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. *Python for Professionals: Learning Python as a Second Language.*, BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. *R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.*, O'Reilly Media, 2017.

# 离散随机变量与概率分布

## 6

### 6.1 引言与概率分布

在本章及接下来的三章中，我们将开始研究统计学中重要的特定数据集。对于所有这些数据集，我们都关注数据项是如何分布的，以及从数据集中获得特定数据项的可能性。

例如，让我们展示一个骰子的分布。一个骰子有六个可能的数字：1、2、3、4、5和6。我们可以把这些可能的数字看作总体。如果我们掷一个骰子，得到数字3的概率是16.66%。得到数字1、4、5或6的概率也都是16.66%。现在让我们列出获得每个特定数据项的概率，如下所示。

**骰子的概率分布**

| # | 概率 |
|---|---|
| 1 | 16.667% |
| 2 | 16.667% |
| 3 | 16.667% |
| 4 | 16.667% |
| 5 | 16.667% |
| 6 | 16.667% |
| 总概率 | 100% * |
| * 数字已四舍五入 | |

所有数据项的概率分布列表被称为 *概率分布*。我们经常绘制数据集的概率分布图。下面是一个数据集概率分布的图形。

![](img/3d43132fc434376ae4bad2f2bc63ca59_207_0.png)

到目前为止，我们一直观察的是具有可数数据项的数据集。在本章中，我们将研究统计学中有趣的可数数据集。统计学使用数学公式为每个感兴趣的数据集建模。我们骰子的数学公式将是

F(x) = .1666, 其中 1 ≤ x ≤ 6

在此函数中，*x* 变量可以是1到6之间（包含1和6）的任何值。统计学称这种类型的 *x* 变量为 *离散随机* 变量。

本章结构如下。在第2节中，我们讨论累积概率分布；在第3节中，我们讨论二项分布。第4节探讨泊松随机变量。第5节讨论Excel 4.0宏函数和Excel名称。第6节解释Stephen Bullen的图表方法。最后，在第7节中，我们对本章进行总结。

### 6.2 累积概率分布

在上一节中，我们关注获得特定数据项的概率。在统计学中，我们也对获得一个以上特定数据项的概率感兴趣；更具体地说，在统计学中，我们对累积概率感兴趣。对于我们的骰子，我们会对以下问题感兴趣：获得1或2的概率是多少？获得1、2或3的概率是多少？获得1、2、3或4的概率是多少？获得1、2、3、4或5的概率是多少？获得1、2、3、4、5或6的概率是多少？对这些问题建模的函数是

F(x) = .1666x, 其中 1 ≤ x ≤ 6.

![](img/3d43132fc434376ae4bad2f2bc63ca59_208_0.png)

| 结果 | 概率 | 累积 |
| :--- | :--- | :--- |
| 1 | 16.67% | 16.67% |
| 2 | 16.67% | 33.33% |
| 3 | 16.67% | 50.00% |
| 4 | 16.67% | 66.67% |
| 5 | 16.67% | 83.33% |
| 6 | 16.67% | 100.00% |

上表表示，掷一个骰子得到1或2或3或4的概率是66.67%。
在统计学中，我们喜欢为每个分布绘制两个图形。第一个图形是数据的概率分布图。
第二个图形是数据的累积分布图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_209_0.png)

以下是创建骰子概率分布图的步骤：

1.  选择单元格 b3:d9，然后点击 *插入* 选项卡上的 *推荐的图表*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_209_1.png)

(2) 选择折线图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_210_0.png)

(3) 点击累积线，然后按删除键。

![](img/3d43132fc434376ae4bad2f2bc63ca59_210_1.png)

(4) 右键点击纵轴，选择“设置坐标轴格式”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_211_0.png)

(5) 将最大值设置为 1。

![](img/3d43132fc434376ae4bad2f2bc63ca59_211_1.png)

(6) 右键点击图表，然后选择“*编辑文本*”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_212_0.png)

(7) 点击图例，然后按 *Delete* 键。

![](img/3d43132fc434376ae4bad2f2bc63ca59_212_1.png)

创建骰子累积概率分布图的步骤与创建骰子概率分布图的步骤相同。

### 6.3 二项分布

我们将研究的第一个重要分布是*二项分布*。二项分布有两个重要特征。第一个重要特征是，某事发生的概率与之前发生的情况无关。例如，如果我抛一枚硬币，我有 50% 的机会得到正面。如果我再抛一次，我仍然有 50% 的机会得到正面。现在假设我随机将十个数字放入一个帽子中。第一次我抽出一个数字时，每个数字被选中的概率是 10%。第二次我抽出一个数字时，每个剩余数字被选中的概率不再是 10%。现在是 1/9 或 11%。

二项分布的第二个重要特征是只有两种可能的取值。这些值可以代表真、假，或成功、失败，或 0、1。

二项分布的数学定义如下：

```
$$\frac{n!}{r!(n-r)!}p^r q^{n-r}$$
```

在公式中，$n$ 是我们抛硬币的次数，$r$ 是我们期望出现反面的次数，$p$ 是成功的概率，$q$ 是失败的概率。

举个例子，假设我们正在玩一个友好的博彩游戏。这个游戏包括预测当我们抛硬币十次时，我们会得到多少次正面。如果我们仔细考虑这个游戏，它遵循二项分布。在这个游戏中，我们需要支付 $1 玩一次，如果我们猜对硬币出现正面的次数，我们将获得 $2。我们应该选择哪个数字？我们应该选择 0、3、5、7 还是其他数字？我们可以随机选择六个数字（0–5）中的一个，或者进行一次有依据的下注。

### 6.3.1 Excel 中的二项分布

为了进行有依据的下注，让我们为十次抛硬币创建一个二项分布表，并为十次抛硬币绘制二项分布图。同时，我们还将创建一个表格并绘制累积二项分布图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_213_0.png)

点击 *二项* 按钮将产生以下对话框。

![](img/3d43132fc434376ae4bad2f2bc63ca59_213_1.png)

点击 *运行* 按钮将产生以下四项内容：

- 1. 二项 PDF 图。
- 2. 二项 CDF 图。
- 3. 二项 PDF 表。
- 4. 二项 CDF 表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_214_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_214_1.png)

### 6.3 二项分布

![](img/3d43132fc434376ae4bad2f2bc63ca59_215_0.png)

我们使用了 *BINOMDIST* Excel 函数来创建二项 PDF 和 CDF 分布。第一个参数是成功次数。第二个参数是独立试验次数。第三个参数是每次试验成功的概率。第四个参数指示它是否为累积二项分布。

从二项分布中，我们可以看到最佳选择是下注十次抛硬币会看到五次正面。在十次抛硬币后，我们看到五次正面的概率为 24.61%。

现在假设在我们的友好博彩游戏中，有另一个游戏，如果我们下注 $5，我们可以选择三个数字，如果我们猜对，我们将赢得 $10。我们应该选择哪三个数字？最合理的选择是 3、4 或 5。我们获胜的概率将是 20 + 24 + 20 = 64%。

现在让我们创建三个十次抛硬币的二项分布。第一个分布将使每次抛掷获得正面的概率只有 25%。第二个二项分布将使获得正面的概率为 50%。第三个二项分布将使获得正面的概率为 75%。这三个分布之间将如何比较？以下是这三个分布的表格和图表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_215_1.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_216_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_216_1.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_217_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_217_1.png)

### 6.3.2 R 中的二项分布

以下 R 代码将成功率分别为 25%、50% 和 75% 的二项分布数据填充到变量 “binomialData” 中。

```r
#日期：2020年10月19日 中午12点
P25 <-c()
P50 <-c()
P75 <-c()
#R 是从零开始计数的，所以计数从 0 开始而不是从 1 开始
for (i in 0:19) {
  P25<-append(P25,dbinom(i,10,0.25))
  P50<-append(P50,dbinom(i,10,0.5))
  P75<-append(P75,dbinom(i,10,0.75))
}
binomialData = data.frame(Success = c(0:19),P25,P50,P75)
```

以下是二项概率密度分布数据的前几行。点击右下角的两个按钮可查看下一行数据。

```r
colnames(binomialData)<-c("Success","25 percent","50 percent","75 percent")
binomialData
```

| Success | 25 percent | 50 percent | 75 percent |
| :--- | :--- | :--- | :--- |
| 0 | 5.631351e-02 | 0.0009765625 | 9.536743e-07 |
| 1 | 1.877117e-01 | 0.0097656250 | 2.861023e-05 |
| 2 | 2.815676e-01 | 0.0439453125 | 3.862381e-04 |
| 3 | 2.502823e-01 | 0.1171875000 | 3.089905e-03 |
| 4 | 1.459980e-01 | 0.2050781250 | 1.622200e-02 |
| 5 | 5.839920e-02 | 0.2460937500 | 5.839920e-02 |
| 6 | 1.622200e-02 | 0.2050781250 | 1.459980e-01 |
| 7 | 3.089905e-03 | 0.1171875000 | 2.502823e-01 |
| 8 | 3.862381e-04 | 0.0439453125 | 2.815676e-01 |
| 9 | 2.861023e-05 | 0.0097656250 | 1.877117e-01 |

下面的 R 代码绘制了三个二项概率密度函数。第一个概率密度函数的成功概率为 25%。第二个概率密度函数的成功概率为 50%。第三个概率密度函数的成功概率为 75%。请注意，随着成功概率的增加，二项概率密度函数会向右移动。

```r
plot(binomialData$`25 percent`,main = "Binomial Probability Density Function",xlab="Success",ylab="Probability",type = "l",col="red")
lines(binomialData$`50 percent`,col="green")
lines(binomialData$`75 percent`,col="blue")
legend("topright",c("25 percent","50 percent","75 percent"),fill = c("red","green","blue"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_218_0.png)

以下是二项累积密度分布数据的前几行。点击右下角的两个按钮可查看下一行数据。

```r
gradSum = cumsum(binomialData)
gradSum$Success <- c(0:19) # R 从零开始计数
gradSum
```

| Success | 25 percent | 50 percent | 75 percent |
| :--- | :--- | :--- | :--- |
| 0 | 0.05631351 | 0.0009765625 | 9.536743e-07 |
| 1 | 0.24402523 | 0.0107421875 | 2.956390e-05 |
| 2 | 0.52559280 | 0.0546875000 | 4.158020e-04 |
| 3 | 0.77587509 | 0.1718750000 | 3.505707e-03 |
| 4 | 0.92187309 | 0.3769531250 | 1.972771e-02 |
| 5 | 0.98027229 | 0.6230468750 | 7.812691e-02 |
| 6 | 0.99649429 | 0.8281250000 | 2.241249e-01 |
| 7 | 0.99958420 | 0.9453125000 | 4.744072e-01 |
| 8 | 0.99997044 | 0.9892578125 | 7.559748e-01 |
| 9 | 0.99999905 | 0.9990234375 | 9.436865e-01 |

下面的 *R* 代码绘制了三个二项累积密度函数。第一个二项累积密度函数的成功概率为 25%。第二个二项累积密度函数的成功概率为 50%。第三个二项累积密度函数的成功概率为 75%。请注意，随着成功概率的增加，二项概率密度函数会向右移动。

```r
plot((gradSum$`25 percent`),main = "Binomial Cumulative Density Function",xlab="Success",ylab="Probability",type = "l",col="red")
lines((gradSum$`50 percent`),col="green")
lines((gradSum$`75 percent`),col="blue")
legend("topright",c("25 percent","50 percent","75 percent"),fill = c("red","green","blue"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_219_0.png)

#### 6.3.3 Python中的二项分布

以下是创建和绘制二项分布的Python代码：

```python
#Apr-04-2021
import numpy as np
import pandas as pd
import operator as op
from functools import reduce
import matplotlib.pyplot as plt

##define the function of n choose k
def ncr(n, r):
    r = min(r, n-r)
    numer = reduce(op.mul, range(n, n-r, -1), 1)
    denom = reduce(op.mul, range(1, r+1), 1)
    return numer / denom

##define the calculation
def calculate_pdf(n, k, p):
    return ncr(n, k)*pow(p,k)*pow((1-p),n-k)

probability = np.zeros((31,3))##set the dataframe for probability
p = [0.25,0.5,0.75]
for i in range(3):
    for j in range(31):
        probability[j,i] = calculate_pdf(30,j,p[i])

prob = pd.DataFrame(probability)
prob.columns = ['25 percent', '50 percent','75 percent']

#compute culmulated probability density
cdf = prob.cumsum()
```

下图绘制了成功概率分别为25%、50%和75%的二项概率密度分布。

```python
fig, ax = plt.subplots()
ax.plot(prob['25 percent'],'g--', label='25 percent')
ax.plot(prob['50 percent'],'r:', label='50 percent')
ax.plot(prob['75 percent'],'b', label='75 percent')

legend = ax.legend(loc='upper right', shadow=True)
plt.xlabel('success')
plt.ylabel('probability')
plt.title('Binomial Probability Density Function')

Text(0.5, 1.0, 'Binomial Probability Density Function')
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_220_0.png)

下图显示了成功概率分别为25%、50%和75%的二项累积概率密度分布。

```python
fig2, bx = plt.subplots()
bx.plot(cdf['25 percent'], 'g--', label='25 percent')
bx.plot(cdf['50 percent'], 'r:', label='50 percent')
bx.plot(cdf['75 percent'], 'b', label='75 percent')

legend = bx.legend(loc=0, shadow=True)
plt.xlabel('success')
plt.ylabel('probability')
plt.title('Binomial Cumulative Density Function')
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_221_0.png)

### 6.4 泊松随机变量

在上一节中，随机变量是根据成功次数来定义的。这些成功是在某个随机实验的固定次数试验中获得的。在本节中，我们将讨论一种称为泊松分布的分布。这种分布可用于处理单一类型的结果或“事件”。

泊松分布的密度函数公式为
$$e^{-\lambda} \lambda^x / x! \text{ for } x = 0, 1, 2, 3, \dots \text{ and } \lambda > 0$$

其中 $x$ 表示单位时间、空间或体积内稀有事件的数量；$\lambda$ 是 $x$ 的均值；$e$ 是自然对数的底数，约等于2.71828；! 是阶乘符号。

#### 6.4.1 Excel中的泊松分布

为了分析泊松分布，我们将查看工作簿 *Poisson.xlsm*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_222_0.png)

我们现在将分析四个不同的泊松分布，其发生次数分别为4、6、8和10。点击上方的 *Poisson* 按钮来创建这四个泊松分布。点击 *Poisson* 按钮将弹出如下所示的 *Poisson Distribution* 对话框。

![](img/3d43132fc434376ae4bad2f2bc63ca59_222_1.png)

填写上述对话框，然后点击 *Run* 按钮以生成四个泊松分布。下面的对话框显示了四个PDF泊松分布。

![](img/3d43132fc434376ae4bad2f2bc63ca59_223_0.png)

下面的工作表显示了四个泊松概率密度分布的泊松PDF表格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_223_1.png)

上表使用了Excel的 *Poisson* 函数来创建泊松分布。*Poisson* 函数有三个参数。第一个参数是事件数量。第二个参数是期望数值。第三个参数指示是否应计算累积泊松分布。下面的图表显示了四个CDF泊松分布。

![](img/3d43132fc434376ae4bad2f2bc63ca59_224_0.png)

下面的工作表显示了四个泊松累积密度函数的泊松CDF表格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_225_0.png)

请注意，*POISSON* 函数中的第三个参数设置为true，以指示应计算累积泊松分布。

### 6.4.2 R语言中的泊松分布

以下 *R* 代码将变量“PoissonData”填充为发生次数分别为4、6、8和10的泊松分布：

![](img/3d43132fc434376ae4bad2f2bc63ca59_225_1.png)

以下是泊松概率密度分布数据的前10行。点击右下角的两个按钮可查看接下来的10行泊松概率密度分布数据。

```r
colnames(PoissonData) <- c("Occurrence", "m=4", "m=6", "m=8", "m=10")
PoissonData
```

| Occurrence | m=4 | m=6 | m=8 | m=10 |
|---|---|---|---|---|
| 0 | 1.831564e-02 | 2.478752e-03 | 0.0003354626 | 4.539993e-05 |
| 1 | 7.326256e-02 | 1.487251e-02 | 0.0026837010 | 4.539993e-04 |
| 2 | 1.465251e-01 | 4.461754e-02 | 0.0107348041 | 2.269996e-03 |
| 3 | 1.953668e-01 | 8.923508e-02 | 0.0286261442 | 7.566655e-03 |
| 4 | 1.953668e-01 | 1.338526e-01 | 0.0572522885 | 1.891664e-02 |
| 5 | 1.562935e-01 | 1.606231e-01 | 0.0916036616 | 3.783327e-02 |
| 6 | 1.041956e-01 | 1.606231e-01 | 0.1221382155 | 6.305546e-02 |
| 7 | 5.954036e-02 | 1.376770e-01 | 0.1395865320 | 9.007923e-02 |
| 8 | 2.977018e-02 | 1.032577e-01 | 0.1395865320 | 1.125990e-01 |
| 9 | 1.323119e-02 | 6.883849e-02 | 0.1240769173 | 1.251100e-01 |
| ... | ... | ... | ... | ... |

下图显示了四个泊松概率密度函数。

```r
plot(PoissonData[,1], main = "Poisson Distribution", xlab="Occurrence", ylab="Probability", type = "l", col="red")
lines((PoissonData[,2]), col="green")
lines((PoissonData[,3]), col="blue")
lines((PoissonData[,4]), col="black")
legend("topright",c("m=4","m=6","m=8","m=10"), fill = c("red", "green", "blue", "black"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_226_0.png)

以下是泊松累积密度分布数据的前10行。点击右下角的两个按钮可查看泊松累积密度分布数据的接下来10行。

```r
PoissonData_culmulative = cumsum(PoissonData)
PoissonData_culmulative$Occurrence <-c(0:19)
PoissonData_culmulative
```

| Occurrence | m=4 | m=6 | m=8 | m=10 |
|---|---|---|---|---|
| 0 | 0.01831564 | 0.002478752 | 0.0003354626 | 4.539993e-05 |
| 1 | 0.09157819 | 0.017351265 | 0.0030191637 | 4.993992e-04 |
| 2 | 0.23810331 | 0.061968804 | 0.0137539677 | 2.769396e-03 |
| 3 | 0.43347012 | 0.151203883 | 0.0423801120 | 1.033605e-02 |
| 4 | 0.62883694 | 0.285056500 | 0.0996324005 | 2.925269e-02 |
| 5 | 0.78513039 | 0.445679641 | 0.1912360621 | 6.708596e-02 |
| 6 | 0.88932602 | 0.606302782 | 0.3133742775 | 1.301414e-01 |
| 7 | 0.94886638 | 0.743979760 | 0.4529608095 | 2.202206e-01 |
| 8 | 0.97863657 | 0.847237494 | 0.5925473414 | 3.328197e-01 |
| 9 | 0.99186776 | 0.916075983 | 0.7166242587 | 4.579297e-01 |
| ... | ... | ... | ... | ... |

下图显示了四个泊松累积密度函数。

```r
plot(PoissonData_Culmulative$m=4, main = "Poisson Distribution",xlab="Occurrence",ylab="Probability",type = "l",col="red")
lines(PoissonData_Culmulative$m=6,col="green")
lines(PoissonData_Culmulative$m=8,col="blue")
lines(PoissonData_Culmulative$m=10,col="black")
legend("topright",c("m=4","m=6","m=8","m=10"),fill = c("red","green","blue","black"))
```

![泊松分布](image_chart_placeholder)

#### 6.4.3 Python中的泊松分布

以下Python代码将变量“PoissonData”填充为发生次数分别为4、6、8和10的泊松分布：

```python
#Date: Apr-04-2021 9 AM
import numpy as np
import math
import pandas as pd


def possion_pdf(x, mu):
    """
    calculate possion pdf
    :param x: list, a list of success count
    :param mu: int or float,  the mean of possion
    """
    return [(np.e ** -mu) * (mu ** i) / math.factorial(i) for i in x]


Percent4 = possion_pdf(list(range(21)), 4)
Percent6 = possion_pdf(list(range(21)), 6)
Percent8 = possion_pdf(list(range(21)), 8)
Percent10 = possion_pdf(list(range(21)), 10)
# preparing dataframe
pre_df = {'Percent4':Percent4,
          'Percent6':Percent6,
          'Percent8':Percent8,
          'Percent10':Percent10}

df = pd.DataFrame(pre_df)
```## 6.5 Excel 4.0 宏函数与 Excel 名称

以下 Python 代码绘制了出现次数为 4、6、8 和 10 的泊松概率密度分布图：

```
# the pdf plot
df.plot()
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_228_0.png)

以下 Python 代码绘制了出现次数为 4、6、8 和 10 的累积泊松概率密度分布图：

```
# cdf plot
df.cumsum().plot()
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_228_1.png)

Excel *名称* 有许多有益的用途。Excel 名称最常见的用途是指向单元格区域。Excel 名称的其他用途包括将名称定义为常量或公式。大多数人没有意识到，你可以在 Excel 名称中使用 Excel 4.0 宏函数；这使得你可以完成原本需要 VBA 才能实现的操作。返回值的 Excel 4.0 宏函数可用于 Excel 名称中。网址 https://exceloffthegrid.com/using-excel-4-macro-functions/ 提供了一个列出 Excel 4.0 宏函数的 PDF 文件。

## 6.6 示例

### 6.6.1 Files 函数

![](img/3d43132fc434376ae4bad2f2bc63ca59_229_0.png)

本节演示使用 *Files* Excel 4.0 宏函数来检索目录 "C:\Demo\Chapter6\Excel4Macro" 中的文件名列表。

- 1. 单击*公式*选项卡中的*名称管理器*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_229_1.png)

- 2. 单击“新建”按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_230_0.png)

- 3. 创建一个名为 *FilesAll* 的名称。该名称应引用 `= Files("C:\Demo\Chapter6\Excel4Macros\*.*")`。

![](img/3d43132fc434376ae4bad2f2bc63ca59_230_1.png)

- 4. 在单元格 b3 中，输入 “= FilesAll”。文件名以水平列表的形式返回。

![](img/3d43132fc434376ae4bad2f2bc63ca59_230_2.png)

- 5. 在单元格 b3 中，输入 “= TRANSPOSE(FilesAll)”。这将把水平列表转置为垂直列表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_231_0.png)

### 6.6.1.1 Get.CELL 函数

在本节中，我们将演示 *Get.CELL* 函数来检索工作簿的名称：

- 1. 单击*公式*选项卡中的*名称管理器*。

- 2. 单击*新建*按钮。

- 3. 创建一个名为 *WorkbookName* 的名称。该名称应引用 `= Get.Cell(66, !A1)`。

![](img/3d43132fc434376ae4bad2f2bc63ca59_231_1.png)

在单元格 b2 中，输入 “= WorkbookName”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_231_2.png)

在 Excel 名称中使用 Excel 4.0 宏的工作簿需要保存为 “xlsm” 文件扩展名，此扩展名表示工作簿包含宏。如果将工作簿保存为 “xlsx” 扩展名，Excel 会给出如下警告：

![](img/3d43132fc434376ae4bad2f2bc63ca59_232_0.png)

将工作簿保存为 “xlsm” 工作簿后，Excel 4 宏函数显示了新的工作簿名称。

![](img/3d43132fc434376ae4bad2f2bc63ca59_232_1.png)

### 6.6.1.2 EVALUATE 函数

*EVALUATE* Excel 4.0 宏函数对文本公式进行求值。下面的示例将更清楚地说明“对文本公式求值”的含义。

假设我们想从 1 到 10 求值公式 “x + 3”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_233_0.png)

Excel 的 Row 函数返回区域引用中的所有行号。下图显示了 Row 函数返回与区域 A1–A10 关联的行号列表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_233_1.png)

现在让我们定义一个名为 x 的 Excel 名称，如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_233_2.png)

现在让我们定义 *linear* 名称，如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_234_0.png)

在单元格 c3 中输入 “= linear”。结果是 Excel 名称 *linear* 返回单元格 A1 中公式的结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_234_1.png)

## 6.7 Stephen Bullen 的图表绘制方法

我们之前使用了 Excel 的 VBA 编程语言来绘制二项分布和泊松分布。在本节中，我们将展示 Stephen Bullen 的图表绘制方法。他的方法不需要 VBA 编程。Stephen Bullen 通过在 Excel 名称中使用 Excel 4.0 宏函数完成了这项任务。Stephen Bullen 是世界领先的 Microsoft Excel 专家之一。其网站为 http://www.oaltd.co.uk/Excel/Default.htm。

![](img/3d43132fc434376ae4bad2f2bc63ca59_235_0.png)

使用链接 http://www.oaltd.co.uk/DLCount/DLCount.asp?file=ChtFrmla.zip 获取文件 *ChtFrmla.zip*。压缩包内的 *chtfrmla.xls* 文件展示了 Stephen Bullen 的图表绘制方法。我们将使用此文件来绘制二项分布和泊松分布。*chtfrmla.xls* 文件如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_235_1.png)

在单元格 b7 中输入公式将更新图表。使图表工作的关键特性是 x 和 y 这两个 Excel 名称。

![](img/3d43132fc434376ae4bad2f2bc63ca59_236_0.png)

Excel 名称 y 使用了 Excel 4.0 宏函数 Evaluate，该函数对单元格 B7 中的文本公式进行求值。Excel 名称 x 为单元格 B7 中的公式生成顺序数据序列。Excel 名称 y 求值结果是一个数字数组。此求值过程如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_236_1.png)

Excel 名称 x 求值结果是一个数字数组；如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_237_0.png)

单击图表中的线条可以显示图表的数据源是 Excel 名称 x 和 Excel 名称 y。

![](img/3d43132fc434376ae4bad2f2bc63ca59_237_1.png)

### 6.7.1 二项分布

在单元格 b7 中输入二项式函数 `BINOMDIST(X,10,0.5, FALSE)`，并更新 x 值的“起始值”、“结束值”和“点数”，即可得到以下的二项分布概率密度函数（PDF）图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_238_0.png)

在单元格 b7 中输入二项式函数 `BINOMDIST(X,10,0.5, TRUE)`，并更新 x 值的“起始值”、“结束值”和“点数”，即可得到以下的二项分布累积分布函数（CDF）图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_238_1.png)

### 6.7.2 泊松分布

在单元格 b7 中输入泊松函数 `POISSON(x,5, FALSE)`，并更新 x 值的“起始值”、“结束值”和“点数”，即可得到以下的泊松分布概率密度函数（PDF）图：

![](img/3d43132fc434376ae4bad2f2bc63ca59_239_0.png)

在单元格 b7 中输入泊松函数 `POISSON(x,5, TRUE)`，并更新 x 值的“起始值”、“结束值”和“点数”，即可得到以下的泊松累积分布函数（CDF）图：

![](img/3d43132fc434376ae4bad2f2bc63ca59_239_1.png)

## 6.8 总结

在本章中，我们了解到*离散随机变量*是具有可数个结果的变量。我们还了解到*概率分布*是变量所有可能结果及其对应概率的列表。我们学习了二项分布和泊松分布。我们观察到，随着二项分布成功概率的增加，分布会向右偏移。对于泊松分布，我们看到随着发生次数的增加，分布也向右偏移。同时，随着发生次数的增加，泊松分布越来越接近正态分布。正态分布是一个非常重要的分布，我们将在接下来的几章中进行更多讨论。

本章使用了 Excel、Python 和 R 来创建二项分布和泊松分布。

本章还演示了 Stephen Bullen 非常精巧的 Excel 函数方法，用于绘制这两种分布图。

## 参考文献

Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, Statistics for Business and Financial Economics 14th edision, AbeBooks Seller, 2020.
Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With Vba.”, Wiley, 2019.
Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
Telles, Matt. “Python for Professionals: Learning Python as a Second Language.”, BPB Publications, 2019.
Wickham, Hadley and Grolemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.”, O’Reilly Media, 2017.

## 正态分布与对数正态分布 7

### 7.1 引言

在上一章中，我们研究了离散随机变量的概率分布。在本章中，我们将探讨*连续随机变量*的概率分布。

与限于有限或可数个不同（整数）值的离散随机变量不同，连续变量的值不限于整数；理论上，它们是无限可分的。连续随机变量可以取区间内的任何值。

本章后续内容分解如下：第**7.2**节讨论均匀分布，第**7.3**节讨论正态分布。标准正态分布在第**7.4**节中探讨，对数正态分布在第**7.5**节中讨论。第**7.6**节讨论Excel中的正态分位数-分位数（QQ）图，第**7.7**节讨论Python中的正态分位数-分位数（QQ）图。最后，第**7.8**节对本章进行总结。

### 7.2 均匀分布

连续随机变量的一个有趣特性是，在连续随机变量下，整个概率范围的总面积等于1。这一点在均匀连续分布中表现得最为清晰。均匀分布的公式为

$$f(x) = \frac{1}{d-c}, c < x < d$$

其中*c*是均匀分布的起点，*d*是终点。这之所以是均匀分布，是因为在点*c*和点*d*之间的任何两点将具有相同的概率。

#### 7.2.1 R中的均匀分布

创建均匀分布图的*R*代码如下：

```r
#date:Oct-27-2020 1PM
x <- seq(0,10,0.1)
y <- dunif(x,2,7)

plot(x,y,
     main = "Uniform Probability Density Function",
     type="l",
     xlab="x",ylab="Probability")
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_242_0.png)

我们可以通过观察到高度为0.2、宽度为5来确认此图的面积等于1。如果将这两个数字相乘，得到1。

从上图中，我们可以看到均匀分布任何一点的概率。例如，当均匀分布值为4时，概率为0.2。当均匀分布值为6时，概率也是0.2。此图及其定义函数通常被称为均匀分布的概率密度函数（PDF）或均匀概率密度函数。

另一个重要的概念是了解从左到右到分布中某一点的分布总概率。回答这个问题的图或函数被称为累积密度函数（CDF）。例如，当均匀分布值为4时，CDF为 (4 - 2) * 0.2 = 0.4。

使用R创建的累积均匀分布图如下：

```r
x <- punif(x,2,7)
plot(x,y,
     main = "Uniform Cumulative Density Function",
     type="l",
     col="blue",
     xlab="x",ylab="Probability")
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_242_1.png)

影响均匀分布的c点和d点如下所示。我们通过将三个分布一起绘图来演示。一个分布将比上述分布更长，另一个分布将比上述分布更短。

```r
x <- seq(0,10,0.1)
y <- dunif(x,3,5)

plot(x,y,
     main = "Uniform Probability Density Function",
     type="l",
     col="red",
     xlab = "x",ylab = "Probability")

y <- dunif(x,1,9)
lines(x,y,col="blue")

y <- dunif(x,2,7)
lines(x,y,col="black")

legend("topleft",c("1 to 9","2 to 7","3 to 5"),fill = c("blue","black","red"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_243_0.png)

如果我们对所有图形进行几何计算，会发现所有图形的面积都等于1。上述概率密度函数的累积均匀密度函数如下所示：

```r
y <- punif(x,3,5)
plot(x,y,
     main = "Uniform Cumulative Density Function",
     type="l",
     col="red",
     xlab = "x",ylab = "Probability")

y <- punif(x,1,9)
lines(x,y,col="blue")

y <- punif(x,2,7)
lines(x,y,col="black")

legend("topleft",c("1 to 9","2 to 7","3 to 5"),fill = c("blue","black","red"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_243_1.png)

### 7.3 正态分布

连续变量有多种形态，但其中最重要的是正态随机变量。正态分布的概率密度函数如下图所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_244_0.png)

该函数的公式为

$$f(x) = \frac{1}{\sqrt{2\pi\sigma}} e^{-(x-\mu)^2/2\sigma^2}, -\infty < x < \infty$$

我们应该牢记正态分布的一些特性。首先，该分布向两个方向无限延伸。正态分布下的面积等于1。正态分布呈钟形，其最大概率密度位于中点。正态分布关于其中点对称。也就是说，正态分布左侧的概率等于0.5，右侧的概率也等于0.5。正态分布的形状受标准差σ和均值μ的影响。

#### 7.3.1 R中的正态分布

创建均值为15、标准差为5的正态分布的R命令如下：

![](img/3d43132fc434376ae4bad2f2bc63ca59_244_1.png)

我们现在计算并绘制正态分布的累积密度函数，以证明正态分布的面积或总概率等于1。

```r
x <- seq(-100,100,0.1)
y <- pnorm(x,0,15)
plot(x,y,
     main = "Normal Cumulative Density Function",
     type = "l",
     col="blue",
     xlab="x",ylab = "Probability")
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_245_0.png)

正态分布受其两个参数的影响。第一个参数，均值，决定了正态分布的位置。第二个参数，标准差，决定了正态分布的峰值。均值的影响如下所示。注意，随着均值的增加，正态分布向右移动。

```r
x <- seq(-10,50,0.1)
y <- dnorm(x,10,5)
plot(x,y,
     main = "Normal Probability Distribution \n Influence of Mean",
     type = "l",
     col="black",
     xlab="x",ylab = "Probability")

y <- dnorm(x,20,5)
lines(x,y,col="blue")

y <- dnorm(x,30,5)
lines(x,y,col="red")

legend("topleft",c("Mean = 10","Mean = 20","Mean = 30"),fill = c("black","blue","red"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_245_1.png)

```r
#演示均值如何影响正态累积分布
x <- seq(-100,100,0.1)
y <- pnorm(x,10,5)
plot(x,y,
     main = "Normal Cumulative Distribution \n Influence of Mean",
     type="l",
     col = "black",
     xlab = "x",ylab = "Probability")

y <- pnorm(x,20,5)
lines(x,y,col="blue")

y <- pnorm(x,30,5)
lines(x,y,col="red")

legend("topleft",c("Mean = 10","Mean = 20","Mean = 30"),fill = c("black","blue","red"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_246_0.png)

标准差的影响如下所示。注意，随着标准差的减小，正态分布的峰值变得更高。

```r
#演示均值如何锚定正态分布
x <- seq(-20,40,0.1)
y <- dnorm(x,10,3)

plot(x,y,
     main = "Normal Probability Distribution \n Influence of Standard Deviation",
     type="l",
     xlab = "x",ylab = "Probability")

y <- dnorm(x,10,4)
lines(x,y,col="blue")

y <- dnorm(x,10,5)
lines(x,y,col="red")

legend("topright",c("Standard Deviation = 3","Standard Deviation = 4","Standard Deviation = 5"),fill = c("black","blue","red"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_246_1.png)

## 7.3.2 Python 中的正态分布

以下 *Python* 命令演示了均值如何影响正态分布：

```python
import scipy.stats as st
import matplotlib.pyplot as plt

# 均值的影响
val = st.norm(100,30).pdf(range(500))  # 用于计算密度的非常有用的库
val2 = st.norm(200,30).pdf(range(500))
val3 = st.norm(300,30).pdf(range(500))

print("绘制正态概率分布——均值的影响")
plt.figure(figsize=(15,5))
plt.plot(val,'g--')
plt.plot(val2,'b:')
plt.plot(val3,'r')
plt.legend(['m=100','m=200','m=300'])
plt.xlabel('success',fontsize=13)
plt.ylabel('probability',fontsize=13)
plt.title('Normal Distribution \n Influence of the Mean',fontsize = 15)
plt.show(block=False)

cdf = val.cumsum()  # 计算累积概率密度
cdf2 = val2.cumsum()
cdf3 = val3.cumsum()

print("绘制累积正态分布——均值的影响")
plt.figure(figsize=(15,5))
plt.plot(cdf,'g--')
plt.plot(cdf2,'b:')
plt.plot(cdf3,'r')
plt.legend(['m=100','m=200','m=300'])
plt.xlabel('success',fontsize = 13)
plt.ylabel('probability',fontsize=13)
plt.title('Cumulative Normal Distribution \n Influence of Mean',fontsize = 15)
plt.show(block=False)
```

上述 Python 命令生成的图形如下。请注意，随着均值的增加，正态分布向右移动。

相应的累积正态分布图形如下：

以下 Python 命令演示了标准差如何影响正态分布：

```python
# 标准差的影响
val = st.norm(200,20).pdf(range(500))  # 用于计算密度的非常有用的库
val2 = st.norm(200,30).pdf(range(500))
val3 = st.norm(200,40).pdf(range(500))

print("绘制正态分布——标准差的影响")
plt.figure(figsize=(15,5))
plt.plot(val,'g--')
plt.plot(val2,'b:')
plt.plot(val3,'r')
plt.legend(['s=100','s=200','s=300'])
plt.xlabel('success',fontsize=13)
plt.ylabel('probability',fontsize=13)
plt.title('Normal Distribution \n Influence of the Standard Deviation',fontsize = 15)
plt.show(block=False)

cdf = val.cumsum()  # 计算累积概率密度
cdf2 = val2.cumsum()
cdf3 = val3.cumsum()

print("绘制累积正态分布——标准差的影响")
plt.figure(figsize=(15,5))
plt.plot(cdf,'g--')
plt.plot(cdf2,'b:')
plt.plot(cdf3,'r')
plt.legend(['s=100','s=200','s=300'])
plt.xlabel('success',fontsize = 13)
plt.ylabel('probability',fontsize=13)
plt.title('Cumulative Normal Distribution \n Influence of the Standard Deviation',fontsize = 15)
plt.show()
```

上述 Python 命令生成的图形如下。请注意，随着标准差的减小，正态分布变得更加尖峰。

相应的累积正态分布图形如下：

### 7.4 标准正态分布

我们会发现，正态分布是统计学中应用最广泛的连续分布之一。实际上，统计学中存在无数条正态曲线。统计分析通过将正态曲线转换为标准正态分布，以便更轻松地分析正态曲线。Z 分数用于进行这种转换。标准正态分布是一条均值为 0、标准差为 1 的正态曲线。

### 7.4.1 R 中的标准正态分布

以下是创建均值为 0、标准差为 1 的标准正态分布的 R 命令：

### 7.4.2 Excel 中的标准正态分布

在 Excel 中创建标准正态分布的步骤如下：

- (1) 输入标准正态表，如下所示。
- (2) 下表使用了 Excel 函数 *NORM.DIST*。注意最后一个参数是 FALSE。
- (3) 在单元格 c4 中，输入“Standard Normal”。

| Value | Standard Normal |
|-------|-----------------|
| -5 | 1.48672E-06 |
| -4.5 | 1.59837E-05 |
| -4 | 0.00013383 |
| -3.5 | 0.000872683 |
| -3 | 0.004431848 |
| -2.5 | 0.0175283 |
| -2 | 0.053990967 |
| -1.5 | 0.129517596 |
| -1 | 0.241970725 |
| -0.5 | 0.352065327 |
| 0 | 0.39894228 |
| 0.5 | 0.352065327 |
| 1 | 0.241970725 |
| 1.5 | 0.129517596 |
| 2 | 0.053990967 |
| 2.5 | 0.0175283 |
| 3 | 0.004431848 |
| 3.5 | 0.000872683 |
| 4 | 0.00013383 |
| 4.5 | 1.59837E-05 |
| 5 | 1.48672E-06 |

- (4) 选中单元格 c4，在“插入”页中选择二维折线图，如下所示：

在 Excel 中创建累积标准正态分布的步骤如下：

- (1) 右键单击工作表标签，选择“移动或复制”，创建标准正态分布工作表的副本。
- (2) 点击“建立副本”。
- (3) 选择“移至最后”。
- (4) 在单元格 c4 中输入“Cumulative Standard Normal”。
- (5) 在表格中，将 *NORM.DIST* 的最后一个参数改为 TRUE。

### 7.5 对数正态分布

### 7.5.1 R 中的对数正态分布

以下是生成对数正态分布图形的 *R* 命令：

```r
x <- seq(0,20,0.1)
y <- dlnorm(x,1,1)  # 第二个参数是均值，第三个参数是标准差
plot(x,y,
     main = "Lognormal Probability Density Function",
     type="l",
     xlab = "x", ylab = "Probability")
```

以下是生成累积对数正态分布图形的 *R* 命令：

```r
x <- seq(0,20,0.1)
y <- plnorm(x,1,1)  # 第二个参数是均值，第三个参数是标准差
plot(x,y,
     main = "lognormal cumulative density function",
     type="l",
     xlab = "x",ylab = "Probability")
```

我们现在将演示均值和标准差如何影响对数正态分布。首先展示均值如何影响对数正态分布。我们将使用三个对数正态分布，其中一个的均值为 1，一个的均值为 2，一个的均值为 3。

```r
x <- seq(0,40,0.1)
y <- dlnorm(x,1,1)  # 第二个参数是均值，第三个参数是标准差
plot(x,y,
     main = "Lognormal Probability Density function \n Influence of the Mean",
     type="l",
     col="red",
     xlab = "x",ylab = "Probability")
y <- dlnorm(x,2,1)
lines(x,y,col="blue")
y <- dlnorm(x,3,1)
lines(x,y,col="green")
legend("topright",c("mean=1","mean=2","mean=3"),fill = c("red","blue","green"))
```

从上面的示例中，我们可以看到增加均值会使对数正态分布变得平缓。上述对数正态密度函数对应的累积对数正态密度函数如下：

```r
x <- seq(0,50,0.1)
y <- plnorm(x,1,1)  # 第二个参数是均值，第三个参数是标准差
plot(x,y,
     main = "Lognormal Probability Density function \n Influence of the Mean",
     type="l",
     col="red",
     xlab = "x",ylab = "Probability")
y <- dlnorm(x,2,1)
lines(x,y,col="blue")
y <- dlnorm(x,3,1)
lines(x,y,col="green")
legend("topleft",c("mean=1","mean=2","mean=3"),fill = c("red","blue","green"))
```

我们现在展示标准差如何影响对数正态分布。

```r
x <- seq(0,20,0.1)
y <- dlnorm(x,1,0.4)  # 第二个参数是均值，第三个参数是标准差
plot(x,y,
     main = "Lognormal Cumulative Density Function \n Influence of the Standard Deviation",
     type="l",
     col="red",
     xlab="x", ylab = "Probability")
y <- dlnorm(x,1,0.6)
lines(x,y,col="blue")
y <- dlnorm(x,1,1)
lines(x,y,col="green")
legend("topright",c("s=0.4","s=0.6","s=1"),fill = c("red","blue","green"))
```

我们可以看到，在保持均值不变的情况下，标准差减小会导致对数正态分布出现尖峰。现在，我们将看看标准差增加时对数正态分布的行为。

## 7.5.2 Python 中的对数正态分布

以下命令用于在 *Python* 中生成对数正态分布图形：

```python
#Jun-19-2020
import numpy as np
import scipy.stats as st
import matplotlib.pyplot as plt
import math as m
from scipy.special import erf
```

```python
def LognormPlot(mu, sd):
    x = np.linspace(0.01,10,num = 200, endpoint=True, dtype = None, axis = 0)
    length = len(x)
    y = []
    for i in range(length):
        y.append(1/(sd*x[i]*m.sqrt(2* m.pi)) * m.exp(-1/(sd*sd*2)*(m.log(x[i])-mu)**2))
    return x,y
```

```python
def cdfPlot(mu, sd):
    x = np.linspace(0.01,10,num = 200, endpoint=True, dtype = None, axis = 0)
    length = len(x)
    y = []
    for i in range(length):
        y.append(1/2*(1+erf((m.log(x[i])-mu)/(sd*m.sqrt(2)))))
    return x,y
```

```python
# 2nd argument is mean
# 1st argument is
a,val = LognormPlot(1,0.2)#very useful lib to calculate density
a,val2 = LognormPlot(1,0.4)
a,val3 = LognormPlot(1,0.6)

plt.figure(figsize=(15,5))
plt.plot(a,val,'g--')
plt.plot(a,val2,'b:')
plt.plot(a,val3,'r')
plt.legend(['s=0.2','s=0.4','s=0.6'])
plt.xlabel('success',fontsize=13)
plt.ylabel('probability',fontsize=13)
plt.title('Lognormal Distribution',fontsize = 15)
```

```python
a,val = LognormPlot(1,1.2)#very useful lib to calculate density
a,val2 = LognormPlot(1,1.4)
a,val3 = LognormPlot(1,1.6)

plt.figure(figsize=(15,5))
plt.plot(a,val,'g--')
plt.plot(a,val2,'b:')
plt.plot(a,val3,'r')
plt.legend(['s=1.2','s=1.4','s=1.6'])
plt.xlabel('success',fontsize=13)
plt.ylabel('probability',fontsize=13)
plt.title('Lognormal Distribution',fontsize = 15)
```

## 7.6 Excel 中的正态分位数-分位数（QQ）图

在本节中，我们将检验某只股票在特定时期内的收益率是否近似服从正态分布。为此，我们将使用分位数-分位数（QQ）图进行检验。QQ图可以帮助我们通过可视化方式判断一个数据集是否近似服从正态分布。如果数据集近似服从正态分布，那么QQ图将大致呈现为一条直线。

需要记住的是，分位数将一个区域或一组数字划分为相等的部分。四分位数是一种将数据划分为四个相等部分的分位数。

为了检验收益率的正态性，我们将按升序排列的收益率等级与标准正态分布进行比较。我们通过计算收益率的Z值并与标准正态分布的Z值进行对比来实现这一点。

下图显示了苹果公司2000年1月至2020年11月收益率的正态Q-Q图。我们使用了第4章中利用Power Query获取并计算股票收益率的工作簿。

从QQ图中我们可以看到，苹果公司2017年11月至2020年11月的收益率近似服从正态分布，因为橙色数据系列近似呈正态分布。

首先，我们将计算每只股票每个收益率的*Z值*。在计算*Z值*时，我们需要知道收益率的平均值和标准差。单元格J5显示了收益率的平均值。单元格J6显示了收益率的标准差。苹果公司2020年11月收益率的*Z值*计算公式显示在单元格J12中。

接下来，我们需要将收益率按升序排列。我们使用Excel公式*RANK.EQ*来实现这一点。收益率排名的公式显示在单元格L12中。

接下来，我们需要计算每个收益率的分位数。我们将使用计算出的分位数来找到标准正态分布中对应的*Z值*。计算每个收益率分位数的公式显示在单元格M12中。共有36个苹果公司的收益率，这些收益率将产生37个正态分布下的相等区域。

接下来，我们需要为每个收益率找到标准正态分布中对应的*Z值*。我们将使用每个收益率的分位数来实现这一点。我们将使用Excel公式*NORM.S.INV*来实现。计算每个收益率对应的标准正态分布*Z值*的公式显示在单元格N12中。

该图有两个数据系列。其中一个数据系列绘制了*股票Z值*与*标准Z值*的关系。如果苹果公司收益率的数据集近似服从正态分布，那么该数据系列的图形将大致呈正态分布。

另一个数据系列绘制了*标准Z值*与自身的关系。

图表标题引用了单元格I8。单元格I9显示了单元格I8中的公式。请注意，该公式包含函数*CHAR (10)*，这是一个回车符函数。

## 7.7 Python 中的正态分位数-分位数（QQ）图

以下Python代码用于为特定股票创建QQ图：

```python
#https://pypi.org/project/yfinance/
pip install yfinance

pip install requests

pip install bs4

#Date: Apr-03-2021
import yfinance as yf
import matplotlib.pyplot as plt
import numpy as np
import datetime as dt#get current date
import pandas as pd
from scipy import stats
import requests
from bs4 import BeautifulSoup
from google.colab import files

def html_beaufifulsoup(url):
    response = requests.get(url)
    html = response.content

    #beautifulsoup html will not look like source
    #review beautifulsoup html to use find and findall
    soup = BeautifulSoup(html,"lxml")
    return soup

#soup_html: soup html is not same as source html
#get ticker description from ticker Yahoo!finance page
#finance.yahoo.com/quote/<ticker>
def yahoo_description(soup_html):
    element = soup_html.find('h1',class_='D(ib) Fz(18px)')
    return element.text

def stock_return(Stock_Name, Start_T, End_T, T_Interval):
    Stock_price = yf.download(Stock_Name,start=Start_T,end=End_T,interval = T_Interval)['Adj Close'].dropna()
    Ret = Stock_price.pct_change()[1:].dropna()
    info = Stock_Name
    Ret = Ret.sort_values()
    stdRet = (Ret-np.mean(Ret))/np.std(Ret)
    ##get z-score
    zscore = stats.zscore(list(range(1,len(Ret)+1)))
    cdf = stats.norm.cdf(zscore)
    a=stdRet.to_list()
    stderr = sum(pow(a-zscore,2))
    return stdRet,info, zscore,Ret,cdf,stderr
```

以下Python代码提示用户输入股票代码信息：

```python
#initialize dates
previousday = dt.date.today()-dt.timedelta(days=1)# get the date of previous day
Default_end = previousday.strftime("%Y-%m-%d") # change the format of the default datetime
years_ago = dt.date.today()-dt.timedelta(days=5*365)
Default_start = years_ago.strftime("%Y-%m-%d")

# request user input
Ticker = input('Please enter ticker(Default = JNJ)-->') or 'JNJ'
Start = input('Enter start date(' + 'Default = 5 Years ago, ' + Default_start + ')-->') or Default_start
End = input('Enter end date(Default = Yesterday, ' + Default_end + ')-->') or Default_end
T_interval = input('Enter date interval(1d,1wk,1mo Default = 1mo)-->') or '1mo'

soup_html = html_beautifulsoup("https://finance.yahoo.com/quote/" + Ticker)
tickerDescription = yahoo_description(soup_html)
#ticker=Ticker

#get stock info
stdRet,info,zscore,Ret,cdf,stderr = stock_return(Ticker,Start,End,T_interval)

Please enter ticker(Default = JNJ)-->AAPL
Enter start date(Default = 5 Years ago, 2016-04-05)-->2017-11-01
Enter end date(Default = Yesterday, 2021-04-03)-->2020-11-01
Enter date interval(1d,1wk,1mo Default = 1mo)-->1mo
[*********************100%**********************] 1 of 1 completed
```

以下Python代码绘制指定股票的QQ图：

```python
#plot chart
plt.figure(figsize=(15,10))
plt.style.use('seaborn-whitegrid')#set the background to be grid
plt.minorticks_on()
plt.tick_params(which='minor', length=5, width=2, direction='out')
plt.tick_params(which='major', length=10, width=2, direction='inout')
plt.plot(zscore,zscore,'o')
plt.plot(zscore,Ret,'o')
plt.text(1,2,'stderr={0: 4f}'.format(stderr),fontsize = 15)
plt.legend(['z',tickerDescription],prop={'size': 15})
plt.suptitle(' QQ plot for '+tickerDescription,fontsize = 24)
plt.xlabel('z-score',fontsize = 15)
plt.ylabel(tickerDescription,fontsize = 15)
plt.title(Start+' to '+End,fontsize = 16)
stdRet = pd.DataFrame(stdRet.T)

print('')
```

以下Python代码打印特定股票的收益率数据集：

```python
#print chart dataset
pd.set_option('display.max_rows', None)
pd.options.display.float_format = '{:.4f}'.format
zscore = stats.zscore(list(range(1,len(Ret)+1)))
zscore = pd.DataFrame(zscore)
zscore.index = zscore.set_index(Ret.index)
cdf = pd.DataFrame(cdf)
cdf = cdf.set_index(Ret.index)
chart = pd.concat([Ret,stdRet,cdf,zscore],axis=1)
chart.columns = ['return','Return Z-Score','cdf','Standard Z-Score']
print(chart)
```

以下代码用于打印特定代码的收益率：

```python
#print chart dataset
pd.set_option('display.max_rows', None)
pd.options.display.float_format = '{:,.4f}'.format
zscore = stats.zscore(list(range(1,len(Ret)+1)))
zscore = pd.DataFrame(zscore)
zscore = zscore.set_index(Ret.index)
cdf = pd.DataFrame(cdf)
cdf = cdf.set_index(Ret.index)
chart = pd.concat([Ret,stdRet,cdf,zscore],axis=1)
chart.columns = ['return','Return Z-Score','cdf','Standard Z-Score']
print(chart)
```

| 日期 | 收益率 | 收益率Z值 | cdf | 标准Z值 |
| :--- | :--- | :--- | :--- | :--- |
| 2018-11-01 | -0.1840 | -2.3313 | 0.0454 | -1.6913 |
| 2019-05-01 | -0.1276 | -1.7179 | 0.0538 | -1.6088 |
| 2020-02-01 | -0.1168 | -1.6009 | 0.0635 | -1.5263 |
| 2018-12-01 | -0.1136 | -1.5664 | 0.0744 | -1.4438 |
| 2020-09-01 | -0.1009 | -1.4284 | 0.0867 | -1.3613 |
| 2021-02-01 | -0.0811 | -1.2131 | 0.1005 | -1.2788 |
| 2020-03-01 | -0.0676 | -1.0661 | 0.1158 | -1.1963 |
| 2020-10-01 | -0.0600 | -0.9842 | 0.1327 | -1.1138 |
| 2018-03-01 | -0.0542 | -0.9212 | 0.1512 | -1.0313 |
| 2018-10-01 | -0.0305 | -0.6634 | 0.1714 | -0.9488 |
| 2019-08-01 | -0.0202 | -0.5516 | 0.1932 | -0.8663 |
| 2018-04-01 | -0.0150 | -0.4956 | 0.2166 | -0.7838 |
| 2017-12-01 | -0.0117 | -0.4596 | 0.2416 | -0.7013 |
| 2018-01-01 | -0.0106 | -0.4479 | 0.2680 | -0.6188 |
| 2018-06-01 | -0.0056 | -0.3932 | 0.2959 | -0.5363 |
| 2021-01-01 | -0.0055 | -0.3922 | 0.3250 | -0.4538 |
| 2018-09-01 | -0.0048 | -0.3848 | 0.3552 | -0.3713 |
| 2021-04-01 | 0.0000 | -0.3324 | 0.3864 | -0.2888 |
| 2021-04-01 | 0.0070 | -0.2569 | 0.4183 | -0.2063 |
| 2021-03-01 | 0.0088 | -0.2364 | 0.4508 | -0.1238 |
| 2018-07-01 | 0.0280 | -0.0285 | 0.4835 | -0.0413 |
| 2019-02-01 | 0.0403 | 0.1054 | 0.5165 | 0.0413 |
| 2020-01-01 | 0.0540 | 0.2541 | 0.5492 | 0.1238 |
| 2019-01-01 | 0.0552 | 0.2666 | 0.5817 | 0.2063 |
| 2019-04-01 | 0.0564 | 0.2805 | 0.6136 | 0.2888 |
| 2018-02-01 | 0.0638 | 0.3610 | 0.6448 | 0.3713 |
| 2019-11-01 | 0.0743 | 0.4748 | 0.6750 | 0.4538 |
| 2019-07-01 | 0.0764 | 0.4973 | 0.7041 | 0.5363 |
| 2019-09-01 | 0.0770 | 0.5043 | 0.7320 | 0.6188 |
| 2020-05-01 | 0.0822 | 0.5599 | 0.7584 | 0.7013 |
| 2020-11-01 | 0.0936 | 0.6842 | 0.7834 | 0.7838 |
| 2019-03-01 | 0.1017 | 0.7724 | 0.8068 | 0.8663 |
| 2019-12-01 | 0.1021 | 0.7763 | 0.8286 | 0.9488 |
| 2019-10-01 | 0.1107 | 0.8697 | 0.8488 | 1.0313 |
| 2020-12-01 | 0.1165 | 0.9328 | 0.8673 | 1.1138 |
| 2018-05-01 | 0.1308 | 1.0877 | 0.8842 | 1.1963 |
| 2019-06-01 | 0.1349 | 1.1324 | 0.8995 | 1.2788 |
| 2020-06-01 | 0.1505 | 1.3020 | 0.9133 | 1.3613 |
| 2020-04-01 | 0.1554 | 1.3550 | 0.9256 | 1.4438 |
| 2020-07-01 | 0.1651 | 1.4610 | 0.9365 | 1.5263 |
| 2018-08-01 | 0.1962 | 1.7987 | 0.9462 | 1.6088 |
| 2020-08-01 | 0.2144 | 1.9959 | 0.9546 | 1.6913 |

### 7.8 总结

在本章中，我们探讨了均匀分布、正态分布、标准正态分布和对数正态分布。我们看到，正态分布受到均值和标准差的影响。对于正态分布，我们了解到改变其均值会导致分布曲线平移；改变其标准差则会使曲线变得更平坦或更陡峭。

我们看到，对数正态分布同样受到均值和标准差的影响。增加均值会使对数正态分布变得更平坦；增加标准差会使分布峰值趋近于0；减小标准差会使分布峰值变得更尖锐。

我们使用Excel、Python和R来创建和演示这些分布。

在本章中，我们使用Excel和Python为苹果公司2017年11月至2011年11月的收益率创建了QQ图。从QQ图中，我们可以得出结论：苹果公司的收益率近似服从正态分布。

## 参考文献

- Anderson, David R., Sweeney, Dennis J., and Williams, Thomas A. 《商业与金融经济学统计学》第14版，AbeBooks卖家，2020年。
- Kusleika, Dick 和 Alexander, Michael.《Excel 2019 VBA高级编程》。Wiley出版社，2019年。
- Lee, C. F., J. C. Lee, 和 A. C. Lee.《商业与金融经济学统计学》，Springer学术出版社，第3版，2013年。
- Telles, Matt.《专业人士的Python：将Python作为第二语言来学习》。BPB Publications出版社，2019年。
- Wickham, Hadley 和 Grolemund, Garrett.《R语言数据科学：数据导入、整理、转换、可视化与建模》。O'Reilly Media出版社，2017年。

## 8 抽样分布与中心极限定理

### 8.1 引言

很多时候，分析总体数据是不可能的或成本过高。因此，我们只能分析来自总体的样本。在分析样本数据后，我们能否从样本数据中对总体数据有一个良好的普遍理解？答案是肯定的。在本章中，我们将研究为什么答案是肯定的。

本章分为以下几个小节。8.2节讨论Excel中的抽样分布，8.3节讨论样本均值如何等于总体均值，8.4节讨论Python中的抽样分布。8.5节介绍中心极限定理，最后8.6节对本章进行总结。

### 8.2 Excel中的抽样分布

为了研究这个问题，我们将从一个非常小的总体中进行抽样。我们在此学到的概念将适用于大的总体。为使问题简单化，假设我们感兴趣的总体包含以下六个元素：
1, 2, 3, 4, 5, 6

该总体的均值为3.5。

假设我们想了解总体的均值。假设我们被限制每次只能从总体中随机抽取两个项目。我们可能得到的一个样本是由元素1和2组成的样本。该样本的均值为1.5。从这个样本中，我们能对总体均值说些什么呢？说不了太多。假设我们再从总体中随机抽取另一个样本。我们再次抽到包含元素1和2的样本的概率是多少？这个概率很小但大于零。我们的第二个样本可能包含元素1和3；这引出了一个问题：“从感兴趣的总体中，大小为2的样本所有可能的组合有哪些？”所有可能的组合以及每个组合的均值如下所示：

### 可能的样本组合

| | | 均值 |
|---|---|---|
| 1 | 2 | 1.5 |
| 1 | 3 | 2 |
| 1 | 4 | 2.5 |
| 1 | 5 | 3 |
| 1 | 6 | 3.5 |
| 2 | 3 | 2.5 |
| 2 | 4 | 3 |
| 2 | 5 | 3.5 |
| 2 | 6 | 4 |
| 3 | 4 | 3.5 |
| 3 | 5 | 4 |
| 3 | 6 | 4.5 |
| 4 | 5 | 4.5 |
| 4 | 6 | 5 |
| 5 | 6 | 5.5 |

观察上表，我们会注意到均值为3.5的样本出现的次数多于均值为2的样本；这意味着我们抽到均值为3.5的样本的机会更大。在上表中，共有15个元素。假设选择任意一个样本的机会是均等的。如果是这样，我们就可以创建下表，显示获得每个特定均值的概率。

### 抽样分布

| 均值 | 概率 |
|---|---|
| 1.5 | 6.67% |
| 2 | 6.67% |
| 2.5 | 13.33% |
| 3 | 13.33% |
| 3.5 | 20.00% |
| 4 | 13.33% |
| 4.5 | 13.33% |
| 5 | 6.67% |
| 5.5 | 6.67% |

上表通常被称为抽样分布，因为它代表了所有样本均值的可能分布。

当我们抽到一个包含元素1和2的样本时，我们可以说有6.67%的概率会抽到一个均值为1.5的样本。如果我们抽到一个包含元素1和3的样本，我们可以说有20%的概率会抽到一个均值为3.5的样本。

```
(1.5 * 0.067) + (2 * 0.067) + (2.5 * 0.1333)
+ (3 * 0.1333) + (3.5 * 0.2) + (4 * 0.1333)
+ (4.5 * 0.1333) + (5 * 0.067) + (5.5 * 0.067) = 3.5
```

这与总体均值相同。抽样分布的直方图如下：

## 抽样分布
样本均值 = 3.5，总体均值 = 3.5

![](img/3d43132fc434376ae4bad2f2bc63ca59_267_0.png)

现在，让我们创建一个样本量为3和4的抽样分布。

![](img/3d43132fc434376ae4bad2f2bc63ca59_267_1.png)

工作簿 `sampledistribution.xlsm` 包含两个工作表。Main（主）工作表是我们按下按钮，从总体分布创建抽样分布的地方。Data（数据）工作表是我们指定总体数据集的地方。让我们将总体数据集放入Data工作表中，如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_267_2.png)

现在，我们将通过按下Main工作表上的按钮，在样本量为3时创建抽样分布。按下按钮将出现以下对话框：

![](img/3d43132fc434376ae4bad2f2bc63ca59_268_0.png)

如果我们按照上图所示填写对话框，然后按下 *运行* 按钮，将创建一个包含以下工作表的工作簿。在第一张工作表 *样本均值* 的左侧，列出了从6个总体中抽取样本量为3的所有组合。D列显示了每个样本的均值。G3单元格显示了均值的平均值。

![](img/3d43132fc434376ae4bad2f2bc63ca59_268_1.png)

第二张工作表 *频数* 包含一个表格，显示了 *样本均值* 工表中各均值出现的频数。

## 样本均值频数表

| 频数 | 均值 | 概率 |
|-----------|------|-------------|
| 1 | 2 | 0.05 |
| 1 | 2.33333333 | 0.05 |
| 2 | 2.66666667 | 0.1 |
| 3 | 3 | 0.15 |
| 3 | 3.33333333 | 0.15 |
| 3 | 3.66666667 | 0.15 |
| 3 | 4 | 0.15 |
| 2 | 4.33333333 | 0.1 |
| 1 | 4.66666667 | 0.05 |
| 1 | 5 | 0.05 |

第三张工作表 *抽样分布图* 显示了频数工作表中表格的图表。

## 抽样分布
样本均值 = 3.5，总体均值 = 3.5

![](img/3d43132fc434376ae4bad2f2bc63ca59_269_0.png)

现在，我们将通过按下 *Main* 工作表上的按钮，在样本量为4时创建抽样分布。按下按钮将出现以下对话框：

![](img/3d43132fc434376ae4bad2f2bc63ca59_270_0.png)

对应的 *样本均值* 工作表如下所示。请注意，组合的数量减少了，而平均均值仍然是3.5。

![](img/3d43132fc434376ae4bad2f2bc63ca59_270_1.png)

对应的 *抽样分布图* 如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_271_0.png)

请注意，随着样本量的增加，得到的抽样分布趋近于正态分布。

### 8.3 抽样分布的均值等于总体均值

值得注意的是，抽样分布的均值等于总体的均值。
我们将用以下总体来演示这一点。以下总体是随机创建的。

| A |
|---|
| 67 |
| 94 |
| 17 |
| 16 |
| 69 |
| 8 |
| 16 |
| 35 |
| 8 |
| 24 |
| 86 |
| 57 |
| 67 |
| 77 |
| 85 |
| 29 |
| 57 |
| 27 |
| 71 |
| 7 |

使用这个总体，我们将创建样本量为5和15的抽样分布。以下是样本量为5时的抽样分布。

![](img/3d43132fc434376ae4bad2f2bc63ca59_272_0.png)

对应的样本均值工作表如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_272_1.png)

*样本均值* 工作表显示了15,504种组合。样本均值的平均值在I3单元格中计算。总体数据列在L列。总体平均值在F3单元格中计算。此工作表显示样本均值的平均值等于总体平均值。

对应的频数工作表如下所示：

| 频数 | 均值 | 概率 |
|-----------|------|-------------|
| 1         | 11   | 6.44995E-05 |
| 2         | 11.2 | 0.000128999 |
| 2         | 12.6 | 0.000128999 |
| 2         | 12.8 | 0.000193498 |
| 3         | 13   | 6.44995E-05 |
| 1         | 13.2 | 0.000128999 |
| 2         | 13.4 | 6.44995E-05 |
| 1         | 14.2 | 0.000128999 |
| 2         | 14.4 | 0.000322497 |
| 5         | 15   | 0.000322497 |
| 1         | 84   | 6.44995E-05 |
| 1         | 84.2 | 6.44995E-05 |
| 2         | 85   | 0.000128999 |
| 1         | 85.4 | 6.44995E-05 |
| 1         | 85.8 | 6.44995E-05 |
| 1         | 87   | 6.44995E-05 |

在频数工作表中，有354个唯一的均值。请注意，概率之和等于1。对应的抽样分布图表工作表如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_273_0.png)

以下是样本量为15时的抽样分布：

![](img/3d43132fc434376ae4bad2f2bc63ca59_274_0.png)

对应的 *样本均值* 工作表如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_274_1.png)

*样本均值* 工作表显示了15,504种组合。样本均值的平均值在I3单元格中计算。总体数据列在L列。总体平均值在O3单元格中计算。此工作表显示样本均值的平均值等于总体平均值。请注意，即使样本量从5增加到15，样本均值的平均值仍然等于总体平均值。

对应的频数工作表如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_275_0.png)

在频数工作表中，有354个唯一的均值。请注意，概率之和同样等于1。对应的抽样分布图表工作表如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_275_1.png)

### 8.4 使用Python进行抽样分布

本节将使用Python来演示样本均值等于总体均值。

```python
#Apr-20-2020
import numpy as np
import matplotlib.pyplot as plt
from itertools import combinations
import pandas as pd
from google.colab import files
```

```python
class Combination:
    def __init__(self, population):
        self.__population = population
        self.__combine = []
        self.__mean_result = []
        self.__counts=[]

    def comb_result(self,size):
        self.__combine = combinations(self.__population,int(size)) #Give the result of combination of population
        result = list(self.__combine)
        self.__mean_result = np.mean(result,axis=1)#calculate the mean of each combination
        dict_data = {'Combination':result,'Mean':self.__mean_result.T}
        frame_data = pd.DataFrame(dict_data)
        return frame_data

    def sample_dist_result(self):
        values, self.__counts = np.unique(self.__mean_result, return_counts=True) #count the unique mean
        self.__counts = np.divide(self.__counts,sum(self.__counts))
        formattedList = ['{:.2%}'.format(member) for member in self.__counts]
        dict_data = {'Sampling distribution':values,'Probability':formattedList}
        frame_data = pd.DataFrame(dict_data)
        return frame_data

    def Plot_hist(self):
        plt.figure(figsize=(10,5))
        plt.hist(self.__mean_result,bins=len(self.__counts),rwidth=0.5,density=True)# plot the density histogram
        plt.suptitle('Sample Distribution',fontsize=16)
        plt.title('Sample mean = {:.2f}, Population mean = {:.2f}'.format(np.mean(self.__population),np.mean(self.__population)))
        plt.xlabel('Mean')
        plt.ylabel('Probability')
```

```python
#request user input
population = input('Enter a list numbers separated by space. Default \'67 94 17 16 69 8 16 35 8 24 86 57 67 77 85 93 57 27 71 7\'-->') or \
    '67 94 17 16 69 8 16 35 8 24 86 57 67 77 85 93 57 27 71 7'
population = population.split()
population = [int(i) for i in population]#str to int
size = input('Number of values in each sample? Default is 15 -->') or 15
```

```
Enter a list numbers separated by space. Default '67 94 17 16 69 8 16 35 8 24 86 57 67 77 85 93 57 27 71 7'-->
Number of values in each sample? Default is 15 -->
```

```python
#print list of combinations
First = Combination(population)
frame_data = First.comb_result(size)
print(frame_data)
```

```
                                          Combination       Mean
0      (67, 94, 17, 16, 69, 8, 16, 35, 8, 24, 86,...  48.400000
1      (67, 94, 17, 16, 69, 8, 16, 35, 8, 24, 86,...  48.933333
2      (67, 94, 17, 16, 69, 8, 16, 35, 8, 24, 86,...  48.400000
3      (67, 94, 17, 16, 69, 8, 16, 35, 8, 24, 86,...  44.533333
4      (67, 94, 17, 16, 69, 8, 16, 35, 8, 24, 86,...  47.466667
...                                                  ...
15499  (69, 8, 16, 35, 24, 86, 57, 67, 77, 85, 93,...  51.933333
15500  (69, 8, 16, 8, 24, 86, 57, 67, 77, 85, 93, ...  50.133333
15501  (69, 8, 35, 8, 24, 86, 57, 67, 77, 85, 93, ...  51.400000
15502  (69, 16, 35, 8, 24, 86, 57, 67, 77, 85, 93,...  51.933333
15503  (8, 16, 35, 8, 24, 86, 57, 67, 77, 85, 93, ...  47.866667

[15504 rows x 2 columns]
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_276_0.png)

```python
#Save combination list to your download folder
frame_data.to_csv('Combination.csv')
files.download('Combination.csv')
print("Finish saving combination list to your download folder")
```

```
Finish saving combination list to your download folder
```

### 8.5 中心极限定理

在前面的章节中，我们计算了样本分布。我们在第 8.2 节中创建的样本分布相对容易计算。我们看到，在第 8.3 节中创建的样本分布更为复杂。通常，我们感兴趣的大多数样本分布都很难计算。幸运的是，由于**中心极限定理**的存在，我们不必计算样本分布。中心极限定理表述如下：

当从给定总体中抽取的样本量（n）变得“足够大”时，无论总体中个体值的分布如何，样本均值 x̄ 的抽样分布都可以用均值为 μ、标准差为 σ/√n 的正态分布来近似。

请注意，中心极限定理并未指出样本量在近似正态分布之前应该多大。有些总体分布在样本量较小时，其抽样分布就能近似正态分布；而其他总体分布则需要较大的样本量，其抽样分布才能近似正态分布。按照惯例，大多数人使用一个经验法则：确保样本量大于 30，以保证抽样分布近似正态分布。

为了说明中心极限定理，我们将为本章研究过的分布随机抽取 300 个样本。对于每种分布，我们将随机抽取：

1.  样本量为 5 的 300 个样本。
2.  样本量为 10 的 300 个样本。
3.  样本量为 30 的 300 个样本。
4.  样本量为 50 的 300 个样本。

通过这个练习，我们将看到，对于本章所示的每种分布，样本均值的分布都近似于正态分布。一些样本均值的分布在样本量小至 5 时，其分布就近似正态。相比之下，其他样本均值的分布则随着样本量的增加而逐渐趋近正态分布。
需要注意的是，由于这些数字是随机生成的，无法精确复制直方图，但下面展示的每个直方图的大致形态应该会出现。

### 8.5.1 R 中的均匀分布

下面的 UniformSimulation 函数生成均匀分布。参数 beginPoint 是均匀分布的起点。参数 endpoint 是均匀分布的终点。

```r
#Date: Nov-11-2020 10 AM
#beginpoint is beginning point of uniform distribution
#endpoint is end point of uniform distribution
UniformSimulation <- function(sampleSize, numOfSample, beginPoint, endPoint) {
  result <- c()
  for (i in 1:numOfSample) {
    #generate sampleSize random number and then take mean and store it
    result <- c(result, mean(runif(sampleSize, min=beginPoint, max=endPoint)))
  }
  hist(result, main = paste("Uniform Distribution \n Histogram of", numOfSample, "Samples, Sample size of", sampleSize))
}
```

#### 8.5.1.1 样本量 = 5，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_278_0.png)

#### 8.5.1.2 样本量 = 10，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_279_0.png)

#### 8.5.1.3 样本量 = 30，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_279_1.png)

#### 8.5.1.4 样本量 = 50，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_280_0.png)

### 8.5.2 R 中的正态分布

![](img/3d43132fc434376ae4bad2f2bc63ca59_280_1.png)

上述 *NormalSimulation* 函数生成正态分布。参数 *mean* 是正态分布的均值。参数 *standardDeviation* 是正态分布的标准差。

#### 8.5.2.1 样本量 = 5，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_280_2.png)

#### 8.5.2.2 样本量 = 10，300 个样本

```r
normalsimulation(10,300,5,2)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_281_0.png)

#### 8.5.2.3 样本量 = 30，300 个样本

```r
nsimulation(30,300)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_281_1.png)

#### 8.5.2.4 样本量 = 50，300 个样本

```r
normalsimulation(50,300,5,2)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_281_2.png)

### 8.5.3 R 中的对数正态分布

```r
Lognormalsimulation<-function(sampleSize,numofsample,mean, standardDeviation){
  #create an empty list to store the sampling result
  result<-c()
  for (i in 1:numofsample){
    #generate sampleSize number of random number and then take mean and store it
    result<-c(result,mean(rlnorm(sampleSize,meanlog=mean,sdlog=standardDeviation)))
  }
  hist(result, main = paste("Lognormal Distribution \n Histogram of",numofsample,"samples, Sample size of",sampleSize))
}
```

上述 *LognormalSimulation* 函数生成对数正态分布。参数 *mean* 是正态分布的均值。参数 *standardDeviation* 是*对数正态*分布的标准差。

#### 8.5.3.1 样本量 = 5，300 个样本

```r
Lognormalsimulation(5,300,1,1)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_282_0.png)

#### 8.5.3.2 样本量 = 10，300 个样本

```r
Lognormalsimulation(10,300,1,1)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_282_1.png)

#### 8.5.3.3 样本量 = 30，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_283_0.png)

#### 8.5.3.4 样本量 = 50，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_283_1.png)

### 8.5.4 R 中的二项分布

![](img/3d43132fc434376ae4bad2f2bc63ca59_283_2.png)

上述 BinomialSimulation 函数生成二项分布。参数 probabilitySuccess 是二项分布成功的概率。

#### 8.5.4.1 样本量 = 5，300 个样本

```r
binomialSimulation(5, 300, .3)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_284_0.png)

#### 8.5.4.2 样本量 = 10，300 个样本

```r
binomialSimulation(10, 300, .3)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_284_1.png)

#### 8.5.4.3 样本量 = 30，300 个样本

```r
binomialSimulation(30, 300, .3)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_284_2.png)

#### 8.5.4.4 样本量 = 50，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_285_0.png)

### 8.5.5 R 中的泊松分布

![](img/3d43132fc434376ae4bad2f2bc63ca59_285_1.png)

上述 *PoissonSimulation* 函数生成泊松分布。

#### 8.5.5.1 样本量 = 5，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_285_2.png)

#### 8.5.5.2 样本量 = 10，300 个样本

```r
PoissonSimulation(10, 300)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_286_0.png)

#### 8.5.5.3 样本量 = 30，300 个样本

```r
PoissonSimulation(30, 300)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_286_1.png)

#### 8.5.5.4 样本量 = 50，300 个样本

![](img/3d43132fc434376ae4bad2f2bc63ca59_287_0.png)

### 8.6 总结

在本章中，我们首先计算了一个小总体的样本分布。我们看到，一旦计算出样本分布，我们就能对总体做出有依据的推断。我们注意到，随着样本量的增加，抽样分布趋近于正态分布。

大多数情况下，要计算一个特定总体分布的样本分布是非常困难的。因此，我们不是直接计算样本分布，而是通过对总体分布进行多次随机抽样来推导样本分布。我们看到，如果样本量大于 30，得到的样本分布近似于正态分布。

我们看到，对于来自对数正态分布的样本量为 5 的样本，其样本分布的正态性值得怀疑。我们看到，当样本量变为 10 时，对数正态分布的样本分布近似正态。我们还看到，当样本量为 5 时，均匀分布的样本分布就是正态的。

我们使用 R 演示了中心极限定理。

## 参考文献

- Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. "Excel 2019 Power Programming With Vba.", Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. "Python for Professionals: Learning Python as a Second Language.", BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. "R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.", O’Reilly Media, 2017.

## 其他连续分布

### 9.1 引言

我们现在将探讨统计学中常用的其他连续分布。研究所有这些分布非常重要，因为后续我们将基于所使用的特定分布进行统计推断。我们需要记住，这些分布中每一个的概率密度曲线下的面积都等于 1。

本章组织为以下各节。第 9.2 节探讨 t 分布，第 9.3 节讨论卡方分布，第 9.4 节讨论 F 分布。第 9.5 节介绍指数分布，并最后对本章进行总结。

### 9.2 t 分布

t 分布是一个均值为 0 的对称分布。
t 分布的数学公式为：
$$t = \frac{\bar{x} - \mu}{\frac{s_x}{\sqrt{n}}}$$

t 分布受到自由度的影响。随着自由度的增加，t 分布越来越接近标准正态分布。实际上，标准正态分布是自由度无限大的 t 分布。

#### 9.2.1 R 中的 t 分布

下面阐述了 t 分布的特性。生成 t 分布和标准正态分布的 R 命令如下：

![](img/3d43132fc434376ae4bad2f2bc63ca59_288_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_289_0.png)

我们现在将计算并绘制自由度为 1 的 $t$ 分布和自由度为 4 的 $t$ 分布的累积密度函数，以说明 $t$ 分布的总概率等于 1。

```r
gradsum = cumsum(tdistribution_data)/5
plot(gradsum~stdnorm,main = "Cumulative t Distributionsand \n cumulative Standard Normal Distribution",lab="X",ylab="Probability",type = "l",col="red")
lines(gradsum~df4,col="green")
lines(gradsum~df1,col="blue")
legend("topleft",c("df=1","df=4","df=stdnorm"),fill = c("red","green","blue"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_289_1.png)

#### 9.2.2 Python 中的 $t$ 分布

生成 $t$ 分布和标准正态分布的 $R$ 命令讨论如下：

```python
from scipy.stats import t, norm
import numpy as np
import pandas as pd

t_df1 = t.pdf(np.linspace(-5,5,50),df=1)
t_df4 = t.pdf(np.linspace(-5,5,50),df=4)
norm_pdf = norm.pdf(np.linspace(-5,5,50))

# prepare dataframe
pre_df = {'t_pdf_df1':t_df1,
          't_pdf_df4':t_df4,
          'norm_pdf':norm_pdf}
df = pd.DataFrame(pre_df, index=np.linspace(-5,5,50))
```

```python
df.plot()
```

```python
(df.cumsum()/5).plot()
```

#### 9.2.3 Excel 中的学生 t 分布

下表给出了一个 t 分布和标准正态分布。C、D、E 列分别显示了自由度为 1、2 和 5 的 t 分布。F 列显示了标准正态分布，其均值为零，标准方差为 1。H 列显示了用于计算 E 列中学生 t 分布的公式。I 列显示了用于计算 F 列中标准正态分布的公式。

![](img/3d43132fc434376ae4bad2f2bc63ca59_290_0.png)

Excel 函数 T.DIST 计算学生 t 分布。第一个参数是 x 值。第二个参数是自由度。第三个参数用于指示函数是否应计算累积 t 分布。

![](img/3d43132fc434376ae4bad2f2bc63ca59_291_0.png)

Excel 公式 NORM.S.DIST 计算标准正态分布。第一个参数是 x 值。第二个参数用于指示函数是否应计算累积标准正态分布。

![](img/3d43132fc434376ae4bad2f2bc63ca59_291_1.png)

以下是绘制学生 t 分布和标准正态分布的步骤：
- (1) 选择单元格 B4 至 F25。
![](img/3d43132fc434376ae4bad2f2bc63ca59_291_2.png)
- (2) 在 *插入* 选项卡中，点击 *插入折线图或面积图*。
![](img/3d43132fc434376ae4bad2f2bc63ca59_292_0.png)
- (3) 在 *二维折线* 行中选择 *折线图*。
![](img/3d43132fc434376ae4bad2f2bc63ca59_292_1.png)
- (4) 单击图表标题的边框，并在编辑栏中输入“= ‘t Distribution’!$C$2。”
![](img/3d43132fc434376ae4bad2f2bc63ca59_293_0.png)
- (5) 选择图表后，转到 *图表设计* 选项卡中的 *添加图表元素*，以进一步格式化图表。
![](img/3d43132fc434376ae4bad2f2bc63ca59_293_1.png)

### 9.3 卡方 (χ²) 分布

统计学中常用的另一个分布是卡方 (χ²) 分布。卡方分布的数学公式为：

> χ² = \sum_{i=1}^n \left( \frac{X_i - \mu}{\sigma_X} \right)^2

这个概率密度函数受自由度的影响很大。

下面的 R 命令将展示随着自由度的增加，分布向右移动。我们将创建三个自由度分别为 5、10 和 30 的卡方分布，以说明卡方分布确实随着自由度的增加而向右移动。

#### 9.3.1 R 中的卡方 (χ²) 分布

R 中卡方分布的特性阐述如下：

```r
# Date: Nov-13-2020 6 AM
m10 <- c()
m30 <- c()
m5 <- c()
for (i in 0:60) {
  m10 <- append(m10, dchisq(i, 10))
  m30 <- append(m30, dchisq(i, 30))
  m5 <- append(m5, dchisq(i, 5))
}
ChiSquareData = data.frame(Success = c(0:60), m10, m30, m5)

colnames(ChiSquareData) <- c("Success", "df=10", "df=30", "df=5")
plot((ChiSquareData$`df=5`), main = "Chi-Square Distribution", xlab="Success", ylab="Probability", type = "l", col="red")
lines((ChiSquareData$`df=30`), col="green")
lines((ChiSquareData$`df=10`), col="blue")
legend("topright", c("df=10", "df=30", "df=5"), fill = c("red", "green", "blue"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_294_0.png)

绘制自由度分别为 5、10 和 30 的累积卡方分布的 R 命令如下：

```r
gradSum = cumsum(ChiSquareData)
gradSum$Success <- c(0:60)
plot((gradSum$`df=5`), main = "cumulative Chi-Square Distribution", xlab="Success", ylab="Probability", type = "l", col="red")
lines((gradSum$`df=30`), col="green")
lines((gradSum$`df=10`), col="blue")
legend("topright", c("df=10", "df=30", "df=5"), fill = c("red", "green", "blue"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_295_0.png)

#### 9.3.2 Python 中的卡方 (χ²) 分布

Python 中卡方分布的特性阐述如下：

```python
#Date: Apr-04-2021
from scipy.stats import chi2
import numpy as np
import pandas as pd

chi_df10 = chi2.pdf(np.linspace(0,60,100),df=10)
chi_df30 = chi2.pdf(np.linspace(0,60,100),df=30)
chi_df5 = chi2.pdf(np.linspace(0,60,100),df=5)

# prepare dataframe
pre_df = {'chi_pdf_df10':chi_df10,
          'chi_pdf_df30':chi_df30,
          'chi_pdf_df5':chi_df5}
df = pd.DataFrame(pre_df, index=np.linspace(0,60,100))

df.plot()
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_295_1.png)

```python
(df.cumsum()/1.5).plot()
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_295_2.png)

#### 9.3.3 Excel 中的卡方 (χ²) 分布

下表给出了一个卡方分布。C、D、E 列分别显示了自由度为 5、10 和 30 的卡方分布。G 列显示了用于计算 E 列中卡方分布的公式。

![](img/3d43132fc434376ae4bad2f2bc63ca59_296_0.png)

Excel 函数 CHISQ.DIST 计算卡方分布。第一个参数是 x 值。第二个参数是自由度。第三个参数用于指示函数是否应计算累积卡方分布。

![](img/3d43132fc434376ae4bad2f2bc63ca59_296_1.png)

以下是绘制卡方分布的步骤：
- (1) 选择单元格 B4 至 E18。
![](img/3d43132fc434376ae4bad2f2bc63ca59_297_0.png)
- (2) 在 *插入* 选项卡中，点击 *插入折线图或面积图*。
![](img/3d43132fc434376ae4bad2f2bc63ca59_297_1.png)(3) 在“二维折线图”行中选择“折线图”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_298_0.png)

(4) 点击图表标题的边框，然后在编辑栏中输入“Chi-Square”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_298_1.png)

(5) 选中图表后，转到“图表设计”选项卡中的“添加图表元素”，以进一步格式化图表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_299_0.png)

### 9.4 F分布

统计学中常用的另一种分布是F分布。其数学公式为

> $$F = \frac{s_X^2 / \sigma_X^2}{s_Y^2 / \sigma_Y^2}$$

每个F分布受两个不同的自由度影响。公式中分子有一个自由度，分母也有一个自由度。

下面的会话命令将展示，随着两个不同的自由度增加，F分布会向右移动，并且变得更加尖峰。我们将生成并绘制三个F分布来说明F分布的这一特性。

### 9.4.1 R语言中的F分布

F分布的特性在R语言中说明如下：

![](img/3d43132fc434376ae4bad2f2bc63ca59_299_1.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_300_0.png)

计算自由度为5,5、10,10和30,30的累积F分布的命令如下：

```
r
gradSum = cumsum(fdistribution_data)/10
gradSumSuccess = gradSum
plot(gradSum~df30, main = "Cumulative F Distribution", xlab="x", ylab="Probability", type = "l", col="red")
lines(gradSum~df10, col="green")
lines(gradSum~df5, col="blue")
legend("topright", c("df=30", "df=10", "df=5"), fill = c("red", "green", "blue"))
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_300_1.png)

#### 9.4.2 Python中的F分布

```
python
#Date: Apr-04-2021
from scipy.stats import f
import numpy as np
import pandas as pd

f_df10 = f.pdf(np.linspace(0,5,50), dfn=10, dfd=10)
f_df30 = f.pdf(np.linspace(0,5,50), dfn=30, dfd=30)
f_df5 = f.pdf(np.linspace(0,5,50), dfn=5, dfd=5)

# prepare dataframe
pre_df = {'f_pdf_df10': f_df10,
          'f_pdf_df30': f_df30,
          'f_pdf_df5': f_df5}
df = pd.DataFrame(pre_df, index=np.linspace(0,5,50))
```

```
[ ] df.plot()
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_301_0.png)

```
[ ] (df.cumsum()/10).plot()
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_301_1.png)

#### 9.4.3 Excel中的F分布

下图显示了Excel中的一个F分布表。C、D和E列分别显示了自由度为“5,5”、“10,10”和“30,30”的F分布。G列显示了用于计算E列中F分布的公式。

![](img/3d43132fc434376ae4bad2f2bc63ca59_301_2.png)

Excel函数F.DIST用于计算F分布。第一个参数是x值。第二个参数是第一个自由度。第三个参数是第二个自由度。第四个参数用于指示函数是否应计算累积F分布。

![](img/3d43132fc434376ae4bad2f2bc63ca59_302_0.png)

以下是绘制F分布的步骤：

- (1) 选择单元格B4到E25。

![](img/3d43132fc434376ae4bad2f2bc63ca59_302_1.png)

- (2) 从“插入”选项卡中点击“*插入折线图或面积图*”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_303_0.png)

- (3) 在“*二维折线图*”行中选择“*折线图*”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_303_1.png)

- (4) 点击图表标题的边框，然后在编辑栏中输入“= ‘F Distribution.’”。

| 值 | 5 | 10 | 30 | Excel公式 |
| --- | --- | --- | --- | --- |
| 0.00 | 0 | 0 | 0 | =F.DIST($B5,$E$4,$E$4,FALSE) |
| 0.25 | 0.556287 | 0.264241 | 0.00536515 | =F.DIST($B6,$E$4,$E$4,FALSE) |
| 0.50 | 0.632321 | 0.682823 | 0.370309118 | =F.DIST($B7,$E$4,$E$4,FALSE) |
| 0.75 | 0.537453 | 0.739955 | 1.060323393 | =F.DIST($B8,$E$4,$E$4,FALSE) |
| 1.00 | 0.424413 | 0.615234 | 1.083483361 | =F.DIST($B9,$E$4,$E$4,FALSE) |
| 1.25 | 0.329148 | 0.462547 | 0.719427037 | =F.DIST($B10,$E$4,$E$4,FALSE) |
| 1.50 | 0.255491 | 0.33443 | 0.391561048 | =F.DIST($B11,$E$4,$E$4,FALSE) |
| 1.75 | 0.19909 | 0.238872 | 0.194211071 | =F.DIST($B12,$E$4,$E$4,FALSE) |
| 2.00 | 0.15808 | 0.170706 | 0.092577279 | =F.DIST($B13,$E$4,$E$4,FALSE) |
| 2.25 | 0.126414 | 0.122811 | 0.043629129 | =F.DIST($B14,$E$4,$E$4,FALSE) |
| 2.50 | 0.101214 | 0.089211 | 0.020646237 | =F.DIST($B15,$E$4,$E$4,FALSE) |
| 2.75 | 0.081518 | 0.065518 | 0.009859592 | =F.DIST($B16,$E$4,$E$4,FALSE) |
| 3.00 | 0.065916 | 0.048666 | 0.004826363 | =F.DIST($B17,$E$4,$E$4,FALSE) |
| 3.25 | 0.053788 | 0.036558 | 0.002401161 | =F.DIST($B18,$E$4,$E$4,FALSE) |
| 3.50 | 0.044192 | 0.027764 | 0.00121983 | =F.DIST($B19,$E$4,$E$4,FALSE) |
| 3.75 | 0.036578 | 0.021307 | 0.000632924 | =F.DIST($B20,$E$4,$E$4,FALSE) |
| 4.00 | 0.030478 | 0.016515 | 0.000335322 | =F.DIST($B21,$E$4,$E$4,FALSE) |
| 4.25 | 0.025583 | 0.012921 | 0.000181296 | =F.DIST($B22,$E$4,$E$4,FALSE) |
| 4.50 | 0.021676 | 0.010199 | 9.99578E-05 | =F.DIST($B23,$E$4,$E$4,FALSE) |
| 4.75 | 0.018491 | 0.008118 | 5.6161E-05 | =F.DIST($B24,$E$4,$E$4,FALSE) |
| 5.00 | 0.015927 | 0.006512 | 3.21192E-05 | =F.DIST($B25,$E$4,$E$4,FALSE) |

![](img/3d43132fc434376ae4bad2f2bc63ca59_304_0.png)

- (5) 选中图表后，转到“*图表设计*”选项卡中的“*添加图表元素*”，以进一步格式化图表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_304_1.png)

### 9.5 指数分布

我们现在来看指数分布。指数分布的概率密度函数为

> $$f(x) = \lambda e^{-\lambda x} \quad x > 0$$

#### 9.5.1 Excel中的指数概率密度函数

下图显示了Excel中的一个指数概率密度函数表。C、D和E列分别显示了lambda为1、2和3的指数分布。G列显示了用于计算E列中指数分布的公式。

![](img/3d43132fc434376ae4bad2f2bc63ca59_305_0.png)

Excel函数EXPON.DIST用于计算指数分布。第一个参数是x值。第二个参数是lambda。第三个参数用于指示函数是否应计算累积指数分布。

![](img/3d43132fc434376ae4bad2f2bc63ca59_305_1.png)

## 9.5.1  Excel中的指数概率密度函数

绘制指数分布图的步骤如下：

- (1) 选择单元格 B4 到 E25。

![](img/3d43132fc434376ae4bad2f2bc63ca59_306_0.png)

- (2) 在“插入”选项卡上，点击“插入折线图或面积图”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_306_1.png)

- (3) 在“二维折线图”行中选择“折线图”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_307_0.png)

- (4) 在单元格 C2 中输入 `="Exponential Distribution" & CHAR(10) & "Probability Density Function."`。正是 `CHAR(10)` 函数导致了第二行的出现。

![](img/3d43132fc434376ae4bad2f2bc63ca59_307_1.png)

- (5) 点击图表标题的边框，然后在编辑栏中输入 `= 'Exponential PDF'!$C$2`。

![](img/3d43132fc434376ae4bad2f2bc63ca59_308_0.png)

- (6) 选中图表后，转到 *图表设计* 选项卡中的 *添加图表元素*，以进一步格式化图表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_308_1.png)

## 9.5.2  Excel中的指数累积密度函数

要创建 *指数* 累积密度函数表，请转到上一节所示的 *指数* 概率密度函数表，并将 `EXPON.DIST` 函数中的第三个参数从“false”更改为 true。

![](img/3d43132fc434376ae4bad2f2bc63ca59_309_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_309_1.png)

在单元格 C2 中，输入以下内容以更改标题：`="Exponential Distribution" & CHAR(10) & "Cumulative Density Function."`。

![](img/3d43132fc434376ae4bad2f2bc63ca59_310_0.png)

在单元格 C2 中输入标题将自动更新图表标题。

### 9.6 总结

在本章中，我们完成了对重要连续变量的概述。我们研究了 $t$ 分布、卡方分布、$F$ 分布和指数分布。我们已经证明，随着自由度的增加，$t$ 分布趋近于标准正态分布。对于卡方分布，我们已经证明，随着自由度的增加，密度函数向右移动得越远。对于 $F$ 分布，我们已经证明，随着自由度的增加，其密度函数变得越尖峰。对于指数分布，我们已经展示了其形状如何受到参数 $\lambda$ 值的影响。

## 参考文献

Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.

Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With VBA.”, Wiley, 2019.

Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.

Telles, Matt. “Python for Professionals: Learning Python as a Second Language.”, BPB Publications, 2019.

Wickham, Hadley and Grolemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.”, O’Reilly Media, 2017.

# 10 估计

## 10.1 引言

本章使用我们在第 7 章和第 9 章中研究的连续变量来估计均值、方差和总体比例。

通常，我们感兴趣的是基于样本参数对总体参数进行推断。一种方法是构建一个可能包含总体参数的置信区间。

置信区间是有可能包含总体参数的区间。例如，90% 的置信区间意味着我们创建的 90% 的置信区间将包含真实的总体参数。置信区间的概念如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_311_0.png)

从这个 90% 置信区间的示意图中，我们可以看到十个区间中有九个包含了真实的总体参数，而其中一个不包含真实均值。

本章分为以下几个部分。第 10.2 节讨论 Python 中的置信区间模拟，第 10.3 节讨论当 σ 已知时的区间估计，第 10.4 节讨论当 σ 未知时 μ 的置信区间。第 10.5 节讨论总体比例的置信区间，第 10.6 节讨论方差的置信区间。最后，第 10.7 节对本章进行总结。

## 10.2 Python中的置信区间模拟

![](img/3d43132fc434376ae4bad2f2bc63ca59_312_0.png)

上图是在 Python 中模拟 95% 置信区间的结果。在 95% 置信区间模拟中，我们预期在 100 个置信区间中，有 5 个置信区间将不包含总体均值。在模拟中，有七个置信区间未包含总体均值。失败的置信区间以红色显示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_312_1.png)

上图是模拟 85% 置信区间的结果。在 85% 置信区间模拟中，我们预期在 100 个置信区间中，有 15 个置信区间将不包含总体均值。在模拟中，有 21 个置信区间未包含总体均值。失败的置信区间以红色显示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_313_0.png)

上图是模拟 75% 置信区间的结果。在 75% 置信区间模拟中，我们预期在 100 个置信区间中，有 25 个置信区间将不包含总体均值。在模拟中，有 27 个置信区间未包含总体均值。

### 10.2.1 Python代码

```python
#Date:Dec-12-2020 7AM
import numpy as np,pandas as pd,random,math,datetime
import scipy.stats as stats,matplotlib.pyplot as plt
from tabulate import tabulate

def CI_simulation(Num_of_Interval, Sample_size, pop_mean, pop_std, CI_range):
    #generate population
    population = np.random.normal(pop_mean,pop_std,1000)
    intervals = []
    sample_data = []
    for sample in range(Num_of_Interval):
        sample = np.random.choice(a= population, size = Sample_size)
        sample_mean = sample.mean()
        sample_data.append(sample)
        t_critical = stats.t.ppf((1+CI_range)/2,CI_range,Sample_size) # Get the t-critical value*
        margin_of_error = t_critical * (np.std(sample)/math.sqrt(Sample_size))# get marginal error
        confidence_interval = (sample_mean - margin_of_error,sample_mean,sample_mean)
        intervals.append(confidence_interval)
    plt.figure(figsize=(13,6))

    #record data
    top_data = []
    mean_data = []
    bot_data = []
    pass_fail = []
    Fail = 0 #count the fail times
    for i in range(Num_of_Interval):
        (top,mean,bot) = intervals[i]
        top_data.append(top)
        mean_data.append(mean)
        bot_data.append(bot)

        if abs(mean-pop_mean)>abs(top-mean):
            plt.errorbar(i, mean, yerr=top-mean, fmt='o',color='red')
            Fail = Fail+1
            pass_fail.append('Fail')
        else:
            plt.errorbar(i, mean, yerr=top-mean, fmt='o',color='blue')
            pass_fail.append('Pass')

    plt.hlines(xmin=0, xmax=Num_of_Interval,y=0, linewidth=2.0,color="red")
    plt.title('#Interval = '+str(Num_of_Interval)+', Fail = '+str(Fail)+
              ' Confidence Interval = '+'{:.0%}'.format(CI_range),fontsize=16)
    plt.suptitle('Confidence Interval Simulation',fontsize=24)
    plt.xlabel('Sample Number', fontsize = 16)
    plt.ylabel('Mean', fontsize = 16)
    plt.show(block=False)
    return sample_data,top_data,mean_data,bot_data,pass_fail

#*********************************************************************************95%-confidence-interval-simulation

CI_data,top_data,mean_data,bot_data,pass_fail = CI_simulation(100, 50, 0, 1, 0.95)

#last 4 columns creates interval and indicates if it contains population mean
CI_data = pd.DataFrame(CI_data)
CI_data.insert(50, "bottom",bot_data , True)
CI_data.insert(51, "mean",mean_data , True)
CI_data.insert(52, "top",top_data , True)
CI_data.insert(53, "result",pass_fail , True)

# saving 95 percent CI data to current folder as an Excel File
CI_data.to_excel('Chapter10_CI_95Percent.xlsx')

#*********************************************************************************85%-confidence-interval-simulation
CI_data,top_data,mean_data,bot_data,pass_fail = CI_simulation(100, 50, 0, 1, 0.85)

#last 4 columns creates interval and indicates if it contains population mean
CI_data = pd.DataFrame(CI_data)
CI_data.insert(50, "bottom",bot_data , True)
CI_data.insert(51, "mean",mean_data , True)
CI_data.insert(52, "top",top_data , True)
CI_data.insert(53, "result",pass_fail , True)
pd.set_option('display.max_rows', None)
pd.set_option('display.max_columns', None)
print("Data for 85% Confidence Interval")

CI_data.to_excel('Chapter10_CI_85Percent.xlsx')

#*********************************************************************************75%-confidence-interval-simulation
CI_data,top_data,mean_data,bot_data,pass_fail = CI_simulation(100, 50, 0, 1, 0.75)

#print data set used in above graph
#last 4 columns creates interval and indicates if it contains population mean
CI_data = pd.DataFrame(CI_data)
CI_data.insert(50, "bottom",bot_data , True)
CI_data.insert(51, "mean",mean_data , True)
CI_data.insert(52, "top",top_data , True)
CI_data.insert(53, "result",pass_fail , True)

CI_data.to_excel('Chapter10_CI_75Percent.xlsx')

plt.show()
```

以上是生成 95%、85% 和 75% 置信区间模拟的 Python 代码。第 2-4 行是所使用的 Python 库。

## 10.2.2 置信区间模拟数据

第62、77和90行将模拟数据保存到Microsoft Excel文件中。

```
61  # saving 95 percent CI data to current folder as an Excel File
62  CI_data.to_excel('Chapter10_CI_95Percent.xlsx')
63
76
77  CI_data.to_excel('Chapter10_CI_85Percent.xlsx')
78
89
90  CI_data.to_excel('Chapter10_CI_75Percent.xlsx')
91
```

Python从0开始计数，而不是从1开始；这就是为什么代表样本大小的列在49处停止，而不是50，代表样本数量的行在99处停止，而不是100。

![](img/3d43132fc434376ae4bad2f2bc63ca59_315_0.png)

## 10.3 当σ²已知时μ的区间估计

通常，如果样本量大于30，我们知道样本分布将近似于正态分布。当样本量大于30时，我们可以用样本方差代替总体方差。我们之所以能这样做，是因为中心极限定理。以下是为总体均值创建置信区间的公式：

$\bar{x} - z_{\alpha/2}(\sigma/\sqrt{n}) < \mu < \bar{x} + z_{\alpha/2}(\sigma/\sqrt{n})$

### 10.3.1 Z置信区间

### 10.3.1.1 示例A

假设我们有兴趣为以下会计师的起薪创建一个95%的置信区间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_316_0.png)

下图展示了如何在Excel中创建95%置信区间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_316_1.png)

在单元格E10中，我们使用了总体标准差Excel函数，而不是样本总体标准差Excel函数。

![](img/3d43132fc434376ae4bad2f2bc63ca59_316_2.png)

在单元格E13中，我们使用了Excel函数*CONFIDENCE.NORM*来创建置信区间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_317_0.png)

Excel计算得出，会计薪资的95%置信区间在$27,296到$31,183之间，均值为$29,240。通常我们只知道样本量、均值和标准差，而没有数据集。

### 10.3.1.2 示例B

假设康涅狄格州的一位房地产经纪人对该州的平均房价感兴趣。一个包含50套房屋的随机样本显示平均价格为$175,622，假设总体样本标准差为$37,221。康涅狄格州平均房价的95%置信区间是多少？

![](img/3d43132fc434376ae4bad2f2bc63ca59_317_1.png)

Excel告诉我们，康涅狄格州平均房价的95%置信区间是从$165,305到$185,939。置信区间如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_317_2.png)

### 10.3.1.3 示例C

假设一台机器将沙子装入袋中。总体标准差为9.0磅，重量呈正态分布。随机抽取100袋作为样本。样本均值为105磅。计算袋子平均重量的95%置信区间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_318_0.png)

从输出中我们可以看到，袋子平均重量的95%置信区间是103-107磅。置信区间如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_318_1.png)

### 10.3.1.4 示例D

为了研究内部审计部门对审计费用的影响，W. A. Wallace对32家不同公司的审计部门进行了调查（《哈佛商业评论》，1984年3-4月）。她发现这32家公司支付的平均年度外部审计费用为$779,030，标准差为$1,083,162。求平均外部审计费用的95%置信区间。Excel中的计算如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_318_2.png)

从输出中我们可以看到，平均外部审计费用的95%置信区间是从$403,740到$1,154,320。置信区间如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_319_0.png)

## 10.4 当σ²未知时μ的置信区间

当样本量较小（小于30）且数据呈正态分布时，我们将不得不使用$t$检验。$t$检验使用$t$分布。创建置信区间的公式为

$\bar{x} - t_{n-1, a/2}(s/\sqrt{n}) < \mu < \bar{x} + t_{n-1, a/2}(s/\sqrt{n})$

### 10.4.1 T置信区间

### 10.4.1.1 示例E

假设Smooth Ride汽车租赁公司的经理们对客户每天驾驶的平均里程数感兴趣。一个包含六辆租赁汽车的随机样本显示客户驾驶了以下里程数：

- 152, 222, 300, 84, 90, 122

构建平均驾驶里程数的99%置信区间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_319_1.png)

从输出中我们可以看到，客户每天驾驶的平均里程数的99%置信区间是从139英里到301英里。置信区间如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_319_2.png)

### 10.4.1.2 示例F

假设随机抽取八名橄榄球运动员后，我们发现平均体重为212.75，样本标准差为23.34。计算95%置信区间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_320_0.png)

从输出中我们可以看到，橄榄球运动员平均体重的95%置信区间是从193.23英里到232.26英里。置信区间如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_320_1.png)

## 10.5 总体比例的置信区间

由于中心极限定理，如果样本量足够大，我们可以使用正态分布来计算总体比例的置信区间。计算总体比例置信区间的公式为

$$\hat{P} - z_{\alpha/2} \sqrt{\frac{\hat{P}(1-\hat{P})}{n}} < P < \hat{P} + z_{\alpha/2} \sqrt{\frac{\hat{P}(1-\hat{P})}{n}}$$

### 10.5.1 示例G

一家营销公司发现，在30名参与盲测的顾客中，有65%的人更喜欢A品牌而不是B品牌。为喜欢A品牌的人数开发一个95%置信区间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_321_0.png)

从上述计算中，喜欢A品牌的人的置信区间在48%到82%之间。置信区间如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_321_1.png)

### 10.5.2 示例H

假设随机抽取了100名选民，其中55%的样本支持现任候选人。构建支持现任候选人比例的90%置信区间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_321_2.png)

从上述计算中，我们了解到支持现任候选人的置信区间是从47%到63%。置信区间如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_322_0.png)

### 10.5.3 示例I

《广告研究杂志》（1984年4月/5月）的一项研究，旨在找出在工作中使用计算机设备的在职成年人的比例，采用了随机抽样方法调查了616名在职成年人。调查结果显示，有184名成年人，即29.9%，在工作中定期使用计算机设备。求在职成年人计算机使用率的95%置信区间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_322_1.png)

从上述计算中，我们可以看到在职成年人计算机使用率的95%置信区间是从26%到33%。置信区间如下图所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_322_2.png)

### 10.5.4 示例J

Harris等人（1979年）研究了购物者对商店行窃及其预防措施的态度。他们对403名购物中心顾客进行了抽样。该样本中有24%的人表示知道并反感使用电视摄像头作为预防商店行窃的手段。求总体的95%置信区间，以找出不喜欢使用电视设备预防商店行窃的人的比例。

从以上计算可知，反对使用电视摄像头防盗的95%置信区间比例为20%至28%。置信区间图示如下。

## 10.6 方差的置信区间

方差的置信区间使用卡方分布。方差置信区间的公式为

$$\frac{(n - 1)s_x^2}{\chi_{\nu,\alpha/2}^2} < \sigma^2 < \frac{(n - 1)s_x^2}{\chi_{\nu,1 - \alpha/2}^2}$$

### 10.6.1 示例 K

假设随机抽取了30袋沙子作为样本，重量的样本方差为5.5。求总体方差的95%置信区间。下图展示了如何在Excel中设置计算总体方差置信区间的步骤。

根据上述计算，我们得知沙袋重量样本方差的置信区间介于3.49至9.94磅之间。置信区间图示如下。

## 10.7 小结

在本章中，我们使用Python创建了一个置信区间模拟，以演示置信区间概念。我们分别在总体方差已知和未知时创建了总体均值的置信区间。我们还求出了总体比例的置信区间和总体方差的置信区间。在本章中，我们计算了总体均值的置信区间。大多数情况下，总体方差是未知的，但由于中心极限定理，我们可以使用样本方差来近似总体方差，并使用正态分布来计算置信区间。当样本量达到30或更大时，我们可以用样本方差代替总体方差。如果样本量小于30，我们将需要使用 $t$ 分布来计算总体均值的置信区间。同时，由于中心极限定理，我们可以使用正态分布计算总体比例的置信区间。

## 参考文献

- Anderson, David R., and Sweeney, Dennis J., and Williams, Thomas A., Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
- Harris, J. R., Guffey, H. J, and Laumer, J. F. “The windshield method of questionnaire distribution: A viable alternative.” Journal of the Academy of Marketing Science, v. 7(3) (1979), pp. 184–191.
- Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With Vba.”, Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. “Python for Professionals: Learning Python as a Second Language.”, BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.”, O'Reilly Media, 2017.

## 假设检验

### 11

#### 11.1 引言

在上一章，我们通过样本构建置信区间对总体参数进行了推断。现在，我们将探讨另一种对总体参数进行推断的方法，称为*假设检验*。在假设检验中，我们推断所陈述的零假设（H₀）为真，直到出现令人信服但*非完美*的证据表明零假设不成立。我们的证据来自所获取的样本。当*p*值小于显著性水平α值时，我们得出存在显著证据的结论。*p*值将在本章稍后讨论。

由于样本证据并非完美，我们可能做出四种决策：

1. 当真实的H₀确实为假时，我们拒绝H₀，这是正确决策。
2. 当真实的H₀确实为真时，我们未能拒绝H₀，这是正确决策。
3. 当真实的H₀确实为真时，我们拒绝H₀，这是错误决策。
4. 当真实的H₀确实为假时，我们接受H₀，这是错误决策。

在统计学中，我们将情形3称为第一类错误。我们将有α百分比的时间犯第一类错误。在统计学中，我们将情形4称为第二类错误。下图展示了假设检验四种可能决策结果的示意图：

|                  | 实际H₀为真 | 实际H₀为假 |
|------------------|------------------|------------------|
| 未能拒绝H₀ | 正确决策       | 第二类错误       |
| 拒绝H₀       | 第一类错误     | 正确决策       |

本章结构安排如下。第11.2节讨论大样本均值的单侧检验，第11.3节讨论Z检验，第11.4节讨论假设检验与*p*值。第11.5节讲述大样本均值的单侧检验，第11.6节讨论大样本均值的双侧检验。同时，第11.7节讲述小样本均值的单侧检验。第11.8节，我们将使用假设检验来检验总体比例。第11.9节讨论检验力与功效函数。第11.10节讨论功效与样本量，第11.11节讨论功效与显著性水平α。第11.12节我们将在Python中比较AAPL和MSFT的平均每股收益。最后，第11.13节对本章进行总结。

#### 11.2 大样本均值的单侧检验

我们从考察仅抽取一个样本且该样本是大样本的情况开始。使用大样本有两个重要优势。首先，我们可以应用中心极限定理。其次，大样本使我们能够通过选择显著性水平α来降低犯第二类错误的概率。

##### 11.2.1 示例 11.1

假设一位会计师想要了解会计师的平均起薪是否高于25,000美元。在显著性水平α=0.05下进行检验。该会计师收集了以下包含40个薪资的样本：

$24,000 $20,000 $18,000 $26,000 $23,750 $32,000 $36,789 $25,300
$27,500 $35,000 $31,000 $25,500 $25,000 $50,000 $23,750 $30,500
$28,000 $29,000 $27,000 $27,750 $25,000 $41,000 $28,900 $32,000
$22,000 $26,000 $34,000 $26,550 $33,000 $27,900 $23,750 $31,000
$32,000 $21,430 $42,014 $36,450 $24,750 $34,000 $35,000 $27,000

零假设和备择假设则为

> $H_0 = \$25,000$
> $H_1 > \$25,000$

#### 11.3 Z检验

检验统计量为

> $\frac{\bar{x} - \mu_0}{\sigma / \sqrt{n}} > Z_\alpha$

下图展示了在Excel中计算Z分数的过程：

Z分数表明观测到的样本均值与假设均值相差4.22个标准差。我们是在5%的显著性水平下进行检验。对于右侧单侧检验，5%的显著性水平始于值1.6449。当计算出的Z值大于1.6449，或计算出的Z值落在5%的α区域内时，我们将拒绝零假设。我们计算出的检验统计量4.22落在了拒绝域内。

#### 11.4 假设检验与p值

检验零假设的另一种方法是使用*p*值。*p*值是获得比计算统计量更极端值的概率。如果我们发现*p*值小于α值，就知道有足够的证据拒绝零假设，因为*p*值会落在α值的区域内，如上图所示。在我们的示例中，*p*值是计算值4.22右侧的面积。4.22右侧的这个面积就是获得比计算统计量更极端值的概率。

随着计算机统计软件的出现，使用*p*值法来接受或拒绝零假设比使用检验统计量法更容易。在后一种方法中，我们还必须查找α值开始的那个临界值。在我们的示例中，值1.6449是5%显著性水平开始的地方。然后，我们需要看计算出的值是否大于1.6449。如果是，我们得出有足够证据拒绝零假设的结论。如果不是，我们得出没有足够证据拒绝零假设的结论。

在*p*值法中，我们只需要看*p*值是大于还是小于α。如果大于或等于α值，我们未能拒绝零假设。如果小于α值，我们拒绝零假设。

为了计算计算出的检验统计量的*p*值，我们首先计算检验统计量左侧的面积。为此，我们使用Excel的*NORM.S.DIST*函数。为了得到检验统计量右侧的面积，我们用1减去该值，因为标准正态分布的总面积为1。检验统计量4.22的*p*值为0.000012。由于这个*p*值小于5%的α值，有足够的证据拒绝平均会计薪资为25,000美元的零假设，并接受平均会计薪资高于25,000美元的备择假设。

我们应该记住，我们有强有力的但并非完美的证据来拒绝零假设。有5%的可能性我们不应该拒绝零假设。如上所述，这种判断错误被称为第一类错误。

##### 11.4.1 示例 11.2

假设我们想在显著性水平α=0.05下，检验60盎司猫粮袋的平均重量是等于还是小于60盎司。零假设和备择假设可以表述为## 11.5 大样本均值的单尾检验：两样本均值检验

$H_0: \mu = 60$
$H_1: \mu < 60$

此外，假设我们已知样本量 n = 100，样本均值 X̄ = 59，标准差 s_x = 5。此检验的检验统计量为

$\frac{\bar{x} - \mu_0}{\sigma / \sqrt{n}} < Z_\alpha$

计算过程如下所示。根据以下所示的计算结果，我们将拒绝零假设，因为对于左侧尾检验，当 p 值小于 alpha 值时，我们拒绝零假设。

![](img/3d43132fc434376ae4bad2f2bc63ca59_328_0.png)

另一个重要问题是如何检验两个正态分布总体（方差为 σ₁² 和 σ₂²）的均值 μ₁ 和 μ₂ 之间的差异。由于我们将使用大样本，因此不必假设正态性。用于检验两样本均值差异的右侧尾检验统计量为

$Z_\alpha > \frac{(\bar{x}_1 - \bar{x}_2) - (\mu_1 - \mu_2)}{\sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}}$

### 11.5.1 示例 11.3

David Smith 进行了一项市场调查，比较 Texaco 加油站和 Shell 加油站的无铅汽油价格。研究随机抽取了新泽西州中部的 32 个 Texaco 加油站和 38 个 Shell 加油站。记录了 1 加仑无铅汽油的价格，汇总的数据如下。

| 样本 A (Texaco) |  |  |  |  |  |
|---|---|---|---|---|---|
| 1.06 | 0.97 | 0.97 | 0.96 | 1.02 | 1.09 |
| 1.08 | 1.04 | 1.11 | 1.12 | 1.19 | 1.07 |
| 1.14 | 1.17 | 1.22 | 0.97 | 1.08 |  |
| 1.05 | 1.21 | 0.95 | 0.99 | 1.18 |  |
| 1.05 | 1.21 | 1.03 | 1.14 | 1.14 |  |
| 1.13 | 1.00 | 1.16 | 0.96 | 0.98 |  |

| 样本 B (Shell) |  |  |  |  |
|---|---|---|---|---|
| 1.08 | 0.96 | 1.06 | 1.11 | 1.07 |
| 1.17 | 1.01 | 1.05 | 1.04 | 1.09 |
| 1.05 | 1.06 | 1.14 | 1.04 | 0.94 |
| 1.01 | 0.99 | 1.07 | 1.18 | 0.94 |
| 1.08 | 1.13 | 1.16 | 1.00 | 0.94 |
| 1.13 | 0.91 | 1.13 | 0.96 | 0.95 |
| 1.00 | 1.09 | 1.15 | 1.13 |  |
| 0.98 | 1.04 | 1.03 | 1.17 |  |

在 alpha 水平为 0.05 时检验以下假设：

$H_0: \mu_1 = \mu_2$
$H_1: \mu_1 > \mu_2$

![](img/3d43132fc434376ae4bad2f2bc63ca59_329_0.png)

根据上述在 Excel 中进行的计算，p 值大于 alpha 值，我们可以看出，无法拒绝零假设，即 Texaco 加油站每加仑无铅汽油的平均价格与 Shell 加油站的相同。

## 11.6 大样本均值的双尾检验

在双尾检验中，我们检验以下假设：

$H_0: \mu = D$
$H_1: \mu \neq D$

然后，我们对双尾检验进行与单尾检验相同的计算。主要区别在于我们基于指定的 alpha 值的一半做出决策。这有两个原因：

1.  我们基于大样本进行检验，并且根据中心极限定理，我们可以使用正态分布。
2.  因为我们可以使用正态分布，所以我们需要将 alpha 值一分为二，因为正态分布是对称的。

### 11.6.1 示例 11.4

我们不再检查工资是否大于 25,000 美元，而是可以检验均值是否等于 25,000 美元。零假设和备择假设将是

$H_0: \mu = \$25,000$
$H_1: \mu \neq \$25,000$

这代表一个双尾检验。计算此检验的数学公式为

$\frac{\bar{x} - \mu_0}{\sigma / \sqrt{n}} > Z_{\alpha/2}$ 或 $\frac{\bar{x} - \mu_0}{\sigma / \sqrt{n}} < -Z_{\alpha/2}$

![](img/3d43132fc434376ae4bad2f2bc63ca59_330_0.png)

根据数据集计算的 Z 分数为 4.22。如果样本 Z 分数大于标准 Z 分数 1.96，我们将拒绝零假设。由于情况如此，我们可以拒绝平均工资为 25,000 美元的零假设，并得出平均工资与 25,000 美元不同的结论。

使用 p 值法，我们可以看到计算出的 p 值为 0.000012。由于该值小于 alpha 值 0.05，表明 p 值位于 alpha 区域内，我们将拒绝零假设并接受备择假设。

![](img/3d43132fc434376ae4bad2f2bc63ca59_331_0.png)

### 11.6.2 示例 11.5

C. S. Patterson 研究了根据《穆迪手册》（《财务管理》，1984 年夏季）收入在 3 亿美元或以上的 47 家大型公开电力公用事业公司的样本。Patterson 的研究重点在于这些受监管公用事业公司的融资实践和政策。编制公司的实际债务比率或长期债务除以总资本得出以下结果：

$\bar{X} = 0.485, s_x = 0.29$

检验以下双尾假设：

$H_0: \mu = .459$
$H_1: \mu \neq .459$

下图显示了在 Excel 中进行的计算。根据下面的计算，我们将拒绝零假设。

![](img/3d43132fc434376ae4bad2f2bc63ca59_331_1.png)

请注意，上述双尾检验的计算格式与单尾检验相同。工作表格式中唯一的区别在于单元格 D16 中做出的决策过程。请注意，在单元格 D16 中，IF 函数将包含 alpha 值的单元格 D14 除以 2。

## 11.7 小样本均值的单尾检验

对于样本量小于 30 的单尾均值检验，应使用 *t* 检验。使用 *t* 分布的 *t* 检验如下所示：

$$\frac{\bar{x} - \mu_0}{s/\sqrt{n}} = t$$

### 11.7.1 示例 11.6

United Van Lines 公司正在考虑购买一辆新的大型搬家卡车。销售机构同意以试用方式将卡车租赁给 United Van Lines 4 周（24 个工作日）。United Van Lines 最关心的是卡车在典型搬家日的汽油里程数（mpg）。24 个试用日的 mpg 值为：

- 8.5, 9.5, 8.7, 8.9, 9.1, 10.1, 12, 11.5, 10.5, 9.6, 8.7, 11.6, 10.9, 9.8, 8.8, 8.6, 9.4, 10.8, 12.3, 11.1, 10.2, 9.7, 9.8, 8.1

他们想知道平均值是否大于 9.5。我们的假设将是：

$H_0: \mu = 9.5$
$H_1: \mu > 9.5$

![](img/3d43132fc434376ae4bad2f2bc63ca59_332_0.png)

95% 的临界值为 1.7109。样本的计算值为 1.75。由于计算值大于临界值，我们拒绝零假设并接受备择假设。

使用 *p* 值法，我们可以看到计算出的 *p* 值 0.047 小于 alpha 值 0.05。因此，我们可以得出结论，有足够证据拒绝零假设并接受备择假设。

从图形上看，这种情况如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_333_0.png)

## 11.8 总体比例的假设检验

如果样本量较大，可以使用 Z 检验来检验总体比例的假设。如果样本量较小，则应使用 t 检验。双尾总体比例的检验统计量为

$-z_{\alpha/2} > \frac{\hat{P} - P_0}{\sqrt{P_0(1 - P_0)/n}}$ 或 $z_{\alpha/2} > \frac{\hat{P} - P_0}{\sqrt{P_0(1 - P_0)/n}}$

### 11.8.1 示例 11.7

Francis 公司正在评估其员工的晋升可能性。也就是说，它正在确定其能力、培训和监管经验符合晋升到下一级管理层要求的员工比例。Francis 公司的人力资源总监告诉总裁，公司 80% 的员工是“可晋升的”。然而，总裁任命的一个特别委员会发现，在接受面试的 200 名员工中，只有 75% 符合晋升条件。使用此信息在 α = 5% 的水平上进行双尾假设检验。零假设和备择假设将是

$H_0: p = 0.80$
$H_1: p \neq 0.80$

![](img/3d43132fc434376ae4bad2f2bc63ca59_333_1.png)

由于样本比例小于假设比例，检验统计量将为负值。因为它将是负值，我们将使用计算得到的较低的 Z 值。我们不能拒绝零假设，因为样本的较低 Z 值大于给定 alpha 的 Z 值。

![](img/3d43132fc434376ae4bad2f2bc63ca59_334_0.png)

## 11.9 检验的功效与功效函数

*检验的功效*是当 H₀ 为假时拒绝它的概率。该概率等于 (1 – β)，其中 β 表示第二类错误的概率。在其他条件相同的情况下，检验的功效越大，检验越好。以下是右侧尾、左侧尾和双尾检验的功效函数。

右侧尾功效函数：

$$ Power = P\left( Z > \frac{\mu_o - \mu_1}{\sigma_x / \sqrt{n}} + z_{\alpha} \right) $$

左侧尾功效函数：

$$ Power = P\left( Z > \frac{\mu_o - \mu_1}{\sigma_x / \sqrt{n}} - z_{\alpha} \right) $$

双尾功效函数：

$$ Power = P\left( Z > \frac{\mu_o - \mu_1}{\sigma_x / \sqrt{n}} + z_{\alpha/2} \right) + P\left( Z > \frac{\mu_o - \mu_1}{\sigma_x / \sqrt{n}} - z_{\alpha/2} \right) $$

### 11.9.1 示例 11.8

假设我们想在显著性水平 α = 0.05 下检验 60 盎司猫粮的平均重量是等于还是小于 60 盎司。零假设和备择假设可以表述为

$$
\begin{align*}
H_0&: \mu = 60 \\
H_1&: \mu > 60
\end{align*}
$$

此外，假设我们已知样本量 n = 100，样本均值 X̄ = 59，标准差 sₓ = 5。下面显示了当 μ₁ = 60, 60.5, 61, 61.5, 62 时 μ₁ 的功效计算：## 11.10 功效与样本量

在本节中，我们将演示样本量如何影响检验的功效。下图展示了样本量对检验功效的影响。下图表明，随着样本量的增加，检验功效也随之提高。

## 11.11 功效与Alpha值

在本节中，我们将演示Alpha值（显著性水平）如何影响检验的功效。下图展示了Alpha值对检验功效的影响。下图表明，随着Alpha值的增大，检验的功效也随之提高。单元格 I5 的值为 0.87664。

## 11.12 使用Python比较AAPL和MSFT的平均每股收益

在本节中，我们将检验两只股票的平均每股收益是否相等。我们将使用Python和t检验来进行这项研究。

```python
import json
from urllib.request import urlopen

def usr_input():
    ticker_1 = input('Enter 1st ticker: (default AAPL) ') or 'AAPL'
    ticker_2 = input('Enter 2nd ticker: (default MSFT) ') or 'MSFT'
    return ticker_1, ticker_2

#Data source for EPS of ticks
URL = "https://www.alphavantage.co/query?function=EARNINGS"
API = "T2X24BND3JY3TK49"

ticker_1, ticker_2 = usr_input()

Enter 1st ticker: (default AAPL) AAPL
Enter 2nd ticker: (default MSFT) MSFT
```

```python
def get_jsonparsed_data(url):
    response = urlopen(url)
    data = response.read().decode("utf-8")
    return json.loads(data)

def get_dictdata(ticker):
    url = URL + "symbol=" + ticker + "&apikey=" + API
    data = get_jsonparsed_data(url)['annualEarnings']
    date = []
    eps = []
    for ele in data:
        date.append(ele['fiscalDateEnding'])
        eps.append(ele['reportedEPS'])
    return {ticker+' Date':date, ticker+' EPS':eps}
```

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats
from tabulate import tabulate

pd.set_option('display.max_rows', None, 'display.max_columns', None)
pd.set_option('max_colwidth', 1000)
test1 = get_dictdata(ticker_1)
test2 = get_dictdata(ticker_2)
framedata1 = pd.DataFrame(test1)
framedata2 = pd.DataFrame(test2)
print(framedata1)
print('')
print(framedata2)
```

| 索引 | AAPL 日期 | AAPL 每股收益 |
|-------|-----------|----------|
| 0 | 2021-03-31 | 1.68 |
| 1 | 2020-09-30 | 3.27 |
| 2 | 2019-09-30 | 2.98 |
| 3 | 2018-09-30 | 2.97 |
| 4 | 2017-09-30 | 2.72 |
| 5 | 2016-09-30 | 2.0675 |
| 6 | 2015-09-30 | 2.3 |
| 7 | 2014-09-30 | 1.6075 |
| 8 | 2013-09-30 | 1.4475 |
| 9 | 2012-09-30 | 1.1475 |
| 10 | 2011-09-30 | 0.9875 |
| 11 | 2010-09-30 | 0.54 |
| 12 | 2009-09-30 | 0.2225 |
| 13 | 2008-09-30 | 0.375 |
| 14 | 2007-09-30 | 0.55 |
| 15 | 2006-09-30 | 0.33 |
| 16 | 2005-09-30 | 0.2 |
| 17 | 2004-09-30 | 0.05 |
| 18 | 2003-09-30 | 0.0112 |
| 19 | 2002-09-30 | 0.0198 |
| 20 | 2001-09-30 | 0.0061 |
| 21 | 2000-09-30 | 0.1104 |
| 22 | 1999-09-30 | 0.09 |
| 23 | 1998-09-30 | 0.06 |
| 24 | 1997-09-30 | -0.1114 |
| 25 | 1996-09-30 | -0.1082 |

| 索引 | MSFT 日期 | MSFT 每股收益 |
|-------|-----------|----------|
| 0 | 2021-03-31 | 3.85 |
| 1 | 2020-06-30 | 5.75 |
| 2 | 2019-06-30 | 4.75 |
| 3 | 2018-06-30 | 3.88 |
| 4 | 2017-06-30 | 3.31 |
| 5 | 2016-06-30 | 2.76 |
| 6 | 2015-06-30 | 2.46 |
| 7 | 2014-06-30 | 2.63 |
| 8 | 2013-06-30 | 2.67 |
| 9 | 2012-06-30 | 2.73 |
| 10 | 2011-06-30 | 2.69 |
| 11 | 2010-06-30 | 2.1 |
| 12 | 2009-06-30 | 1.7 |
| 13 | 2008-06-30 | 1.88 |
| 14 | 2007-06-30 | 1.49 |
| 15 | 2006-06-30 | 1.27 |
| 16 | 2005-06-30 | 1.3 |
| 17 | 2004-06-30 | 1.26 |
| 18 | 2003-06-30 | 1.05 |
| 19 | 2002-06-30 | 0.93 |
| 20 | 2001-06-30 | 0.91 |
| 21 | 2000-06-30 | 0.87 |
| 22 | 1999-06-30 | 0.71 |
| 23 | 1998-06-30 | 0.46 |
| 24 | 1997-06-30 | 0.33 |
| 25 | 1996-06-30 | 0.215 |

```python
# changing the format of eps
eps_1 = test[ticker_1 + " EPS"]
eps_2 = test[ticker_2 + " EPS"]
eps_1 = [float(i) for i in eps_1]
eps_2 = [float(i) for i in eps_2]
print("Two sample T test result "+ticker_1+" vs "+ticker_2)
print('-'*60)
stat,pval = stats.ttest_ind(eps_1, eps_2)
Number_1 = len(eps_1)
Number_2 = len(eps_2)
mean_1 = np.mean(eps_1)
mean_2 = np.mean(eps_2)
std_1 = np.std(eps_1)
std_2 = np.std(eps_2)
metric = {'stock Name':[ticker_1,ticker_2],'N':[Number_1,Number_2],'Mean':[mean_1,mean_2],'standard deviation':[std_1,std_2]}
metric = pd.DataFrame(metric)
print(tabulate(metric,headers=metric.columns,tablefmt="github",showindex=False))
print('\n')
print("T test for hypothesis for equal mean on eps for "+ticker_1+" and "+ticker_2)
print('T = 0.05, P = {}, DF = {}, with assumed same std'.format(np.round(pval,4),Number_1+Number_2-2))
if pval<0.05:
    print('we reject the Null hypothesis because T > P')
else:
    print('we can not reject the Null hypothesis because T <= P')
```

| 股票名称 | N | 均值 | 标准差 |
|---|---|---|---|
| AAPL | 26 | 0.081223 | 1.07556 |
| MSFT | 26 | 2.07519 | 1.3765 |

关于AAPL和MSFT每股收益均值相等的假设检验的t检验
T = 0.05, P = 0.0029, DF = 50，假设标准差相同
我们拒绝零假设，因为 T > P

根据Python代码和t检验，我们拒绝零假设，即AAPL和MSFT的平均每股收益相等的假设。

## 11.13 总结

在本章中，我们通过检查是否有足够的证据来拒绝零假设，对总体参数进行了推断。**第一类错误**是在零假设为真时却拒绝了它。**第二类错误**是在零假设为假时却接受了它。

## 参考文献

- Anderson, David R., and Sweeney, Dennis J., and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. "Excel 2019 Power Programming With Vba.", Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. "Python for Professionals: Learning Python as a Second Language.", BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. "R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.", O'Reilly Media, 2017.

## 12.1 引言

在统计学中，我们常常关注两个或多个样本是否来自同一个总体且具有相同的均值。方差分析（ANOVA）的概念正是用来回答这个问题的。

我们必须确定样本组是否来自同一个总体，如上图所示，或者样本组是否并非来自同一个总体，如下图所示：

方差分析基于样本间变异性的概念，可以分为两个组成部分：组间变异和组内变异。如下图所示：

**总变异**是所有样本关于样本总均值的变异。
**组内变异**是每个样本内部关于其自身均值的变异。
**组间变异**是各组均值关于总均值的变异。

*如果组间变异显著大于组内变异，我们可以得出结论：这些样本并非都来自同一个总体。如果组间变异没有显著大于组内变异，我们就不能得出这样的结论。*

因此，基于以上概念，方差分析的检验统计量为：

$$\frac{\text{组间变异}}{\text{组内变异}} = \frac{\text{组间均方}}{\text{组内均方}}$$

上述比率服从F分布。

在方差分析中，一般的原假设和备择假设为：
H₀：所有样本的均值相同。
H₁：并非所有样本的均值都相等。

本章分为以下几个部分。在第12.2节中，我们讨论单因素方差分析；在第12.3节中，我们探讨双因素方差分析。在第12.4节，我们讨论卡方检验。在第12.5节，我们探讨拟合优度检验；在第12.6节，我们讨论独立性检验。在第12.7节，我们使用卡方检验和Python来判断苹果公司的回报率是否服从正态分布。最后，在第12.8节，我们对本章进行总结。

## 12.2 单因素方差分析

单因素方差分析基于一个分类变量，研究两个或多个样本的均值。

### 12.2.1 例12.1

一家研究机构声称汽油就是汽油，不同品牌的汽油在每加仑行驶里程方面没有差异。一个独立的消费者权益组织对三种不同品牌的汽油进行了实验。将条件相同的20辆汽车分成三组，每组使用不同品牌的汽油。测试结果显示|   | A 品牌 | B 品牌 | C 品牌 |
|---|--------|--------|--------|
| 汽油 | 34 | 29 | 32 |
|      | 28 | 32 | 34 |
|      | 29 | 31 | 30 |
|      | 37 | 43 | 42 |
|      | 42 | 31 | 32 |
|      | 27 | 29 | 33 |
|      | 29 | 28 |    |

这三种品牌的汽油是否存在差异？在5%的显著性水平下是否存在显著差异？我们将使用方差分析来检验均值是否存在显著差异。我们将使用原假设和备择假设来进行研究。

## 12.2.1.1 箱线图

让我们首先查看三种汽油的箱线图，以对数据有一个整体的了解。

要创建箱线图，首先选择数据，然后选择“插入 → 推荐的图表 → 所有图表 → 箱形图”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_342_0.png)

对箱线图进行格式设置后，箱线图如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_343_0.png)

从箱线图中，我们可以看到三种汽油的里程数相似。这向我们表明，这三个汽油品牌的均值甚至可能相同。我们将通过进行单因素方差分析来检验这一点。

## 12.2.1.2 单因素方差分析

要进行单因素方差分析，我们将使用“数据”选项卡中的*数据分析*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_343_1.png)

*数据分析*菜单项会弹出如下对话框：

![](img/3d43132fc434376ae4bad2f2bc63ca59_343_2.png)

我们将选择*方差分析：单因素*项来进行单因素方差分析。填写对话框，如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_344_0.png)

单因素方差分析报告如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_344_1.png)

从Excel的输出结果中，我们可以看到单因素分析的*p值*为0.7677。由于这个*p值*大于0.05的显著性水平，我们无法拒绝三个汽油品牌具有相同均值的原假设。

## 12.2.1.3 均值的95%置信区间

在方差分析报告中，通常包含均值的95%置信区间图。下面展示了创建均值95%置信区间图的步骤。

我们首先为汽油的均值创建一个95%置信区间。我们使用Excel函数*CONFIDENCE.T*来完成此操作；这在第35行完成。单元格C35的值为5.169。

![](img/3d43132fc434376ae4bad2f2bc63ca59_345_0.png)

接下来，我们选择单元格C33到E34，然后选择“插入折线图或面积图”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_345_1.png)

接下来，选择“带数据标记的折线图”类型。

![](img/3d43132fc434376ae4bad2f2bc63ca59_345_2.png)

接下来，在“图表设计”选项卡中，选择样式13。

![](img/3d43132fc434376ae4bad2f2bc63ca59_346_0.png)

接下来，在选择图表时，进行“图表设计 → 添加图表元素 → 网格线 → 主要纵坐标轴”以从图表中移除垂直线。

![](img/3d43132fc434376ae4bad2f2bc63ca59_346_1.png)

接下来，我们将通过选择该线条并单击鼠标右键，然后选择“设置数据系列格式”选项来移除实线。

![](img/3d43132fc434376ae4bad2f2bc63ca59_346_2.png)

## 12.2 单因素方差分析

接下来，选择“无线条”选项。

![](img/3d43132fc434376ae4bad2f2bc63ca59_347_0.png)

接下来，选择“图表设计 → 添加图表元素 → 误差线 → 更多误差线选项”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_347_1.png)

接下来，选择“设置误差线格式 → 自定义”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_347_2.png)

接下来，为*正错误值*和*负错误值*都选择单元格C35到E35。

![](img/3d43132fc434376ae4bad2f2bc63ca59_348_0.png)

接下来，在坐标轴上单击鼠标右键，然后选择*设置坐标轴格式*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_348_1.png)

接下来，将最小值设置为25。

![](img/3d43132fc434376ae4bad2f2bc63ca59_348_2.png)

以下是汽油均值的95%置信区间图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_349_0.png)

## 12.2.2 示例 12.2

有许多书籍帮助人们学习计算机软件包。一位教师检查了这些书籍，发现它们的质量都差不多。他挑选了四本书，并在他的四个班级中分别使用不同的书。如果学生们的平均成绩相同，他将使用最便宜的书。使用这四本书的学生的测试结果如下：

|      | 书籍 1 | 书籍 2 | 书籍 3 | 书籍 4 |
|------|--------|--------|--------|--------|
|      | 43     | 77     | 72     | 72     |
|      | 45     | 72     | 73     | 74     |
|      | 67     | 75     | 71     | 75     |
|      | 68     | 69     | 65     | 65     |
|      | 73     | 67     | 68     | 66     |
|      | 72     | 66     | 69     | 68     |
|      | 55     | 65     | 73     | 74     |
|      | 62     | 63     | 72     | 81     |
| 最小值  | 43     |        |        |        |
| 最大值  | 81     |        |        |        |

## 12.2.2.1 箱线图

![](img/3d43132fc434376ae4bad2f2bc63ca59_350_0.png)

从四本书的箱线图中，我们可以看到图形有些相似。这向我们表明，这四个班级可能具有相同的平均成绩。我们将通过进行单因素方差分析计算来检验这一点。

## 12.2.2.2 单因素方差分析

我们的原假设和备择假设为：

H₀：书籍1平均成绩 = 书籍2平均成绩 = 书籍3平均成绩 = 书籍4平均成绩。
H₁：并非所有书籍的平均成绩都相等。

选择“数据 → 数据分析 → 方差分析：单因素”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_350_1.png)

方差分析报告如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_351_0.png)

从输出结果中，我们可以看到计算出的*p值*为0.0156。因此，由于*p值*小于0.05的显著性水平，我们拒绝每个班级平均成绩相同的原假设。

## 12.2.2.3 均值的95%置信区间

书籍平均成绩的95%置信区间如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_351_1.png)

从图中，我们得出结论：具有统计显著差异平均成绩的书籍是书籍1。

到目前为止，我们已经看了基于单一分类的例子。第一个例子分析了基于汽油的均值。第二个例子分析了基于书籍的均值。这些分类被称为*因素*。在汽油例子中，我们有三种不同类型的汽油。在课堂例子中，我们有四个班级。单个汽油类型和书籍类型被称为*水平*。

## 12.3 双因素方差分析

进行单因素的方差分析被称为单因素方差分析。我们现在将扩展方差分析，以检验基于两个因素，不同样本的均值是否相同。基于两个因素的方差分析被称为双因素方差分析。

我们可以将因素视为影响每个样本均值的值。例如，在汽油例子中，我们感兴趣的是每加仑英里数。我们认为可能影响每加仑英里数的因素是不同的品牌。现在我们对双因素分析感兴趣，即两个我们感兴趣的因素影响均值。

## 12.3.1 示例 12.3

假设我们有兴趣了解工作年限和地理位置是否会影响年薪。下面给出的数据展示了以千美元为单位的年薪：

| 地区   | 工作经验年限 |        |        |
| :---     | :---                     | :---   | :---   |
|          | 1                        | 2      | 3      |
| 西部     | 16, 16.5                 | 19, 17 | 24, 25 |
| 中西部  | 21, 20.5                 | 20, 19 | 21, 22.5|
| 东北部| 18, 19                   | 21, 20.9| 22, 21|
| 南部    | 13, 13.5                 | 20, 20.8| 25, 23|

这里我们感兴趣的是年薪的均值。我们相信有两个因素影响均值：工作年限和所在地区。事实证明，我们也应该考虑这两个因素交互作用的影响。

因此，年薪的变异性可以分解如下：
总变异 = 因素A的变异 + 因素B的变异
+ 因素AB交互作用的变异 + 随机误差

在双因素方差分析中，我们感兴趣的是三个检验。在我们的薪水例子中，它们将是：

1.  检验由于工作年限没有差异的假设：
    H0：第1年平均值 = 第2年平均值 = 第3年平均值。
    H1：并非所有年份的平均值都相等。

    该检验将遵循F分布，并具有以下比率：
    F = 因素A（工作年限）的变异 / 随机误差

## 12.3.1.1 双因素方差分析

2.  为检验地理区域差异无显著影响的假设：

    H₀：区域1的均值 = 区域2的均值 = 区域3的均值。
    H₁：并非所有区域的均值都相等。

    检验将服从F分布，并具有以下比率：

    $$F = \frac{\text{因素B（地理区域）的变异}}{\text{随机误差}}$$

3.  为检验工作经验与区域交互效应无显著影响的假设：

    H₀：工作经验与地理区域的交互效应无影响。
    H₁：工作经验与地理区域的交互效应有影响。

    检验将服从F分布，并具有以下比率：

    $$F = \frac{\text{因素A与因素B（经验与区域）交互效应的变异}}{\text{随机误差}}$$

    要在Excel中进行双因素方差分析报告，我们需要按如下所示输入数据：

    ![](img/3d43132fc434376ae4bad2f2bc63ca59_353_0.png)

    Excel数据分析框中有两个ANOVA选项。由于每个区域有两行数据，我们将选择有重复项的选项。按如下所示填写“方差分析：可重复双因素分析”对话框：

    ![](img/3d43132fc434376ae4bad2f2bc63ca59_354_0.png)

    ![](img/3d43132fc434376ae4bad2f2bc63ca59_354_1.png)

    以下是Excel生成的“方差分析：可重复双因素分析”报告。观察该ANOVA报告，我们可以得出以下结论：

    - 1. 我们得出结论，地理区域确实会影响年薪，因为计算出的p值0.033小于我们关注的alpha值0.05。
    - 2. 我们得出结论，工作经验确实会影响年薪，因为计算出的p值0.00小于我们关注的alpha值0.05。
    - 3. 我们得出结论，工作经验与地理区域的交互效应确实会影响年薪，因为计算出的p值0.00小于我们关注的alpha值0.05。

    ![](img/3d43132fc434376ae4bad2f2bc63ca59_355_0.png)

## 12.4 卡方检验

本节将使用卡方检验来检验数据集的拟合优度和独立性。

## 12.5 拟合优度

本节将展示如何使用卡方统计量检验分布的适用性——即其对于一组数据的拟合优度。拟合优度检验旨在研究频率分布，以确定一组数据是否由某个特定的概率分布（如均匀分布、二项分布、泊松分布或正态分布）生成。

用于确定数据是否遵循特定概率分布的卡方统计量为：

$$\chi_{k-1}^2 = \sum_{i=1}^{k} \frac{(f_i^0 - f_i^e)^2}{f_i^e}$$

其中
$f_i^0$ = 观测频数，
$f_i^e$ = 期望频数，
$k$ = 分组数，
$\chi_{k-1}^2$ = 具有 $(k - 1)$ 个自由度的卡方统计量。

### 12.5.1 示例 12.4

一位营销经理想要验证他的一个信念：四种不同类别的汽车平分汽车市场。这四类汽车是品牌A、品牌B、品牌C和进口车。他向全国的车主发送了2000份问卷，收到了以下回复：

| 品牌 | 车主数量 |
|---|---|
| A | 475 |
| B | 505 |
| C | 495 |
| 进口 | 525 |
| 合计 | 2000 |

检验以下假设：

$H_0$：市场份额相同（均匀分布）。
$H_1$：市场份额不同。

以下是在Excel中完成的计算。我们未能拒绝原假设，因为计算出的p值0.4575大于alpha值0.05。

![](img/3d43132fc434376ae4bad2f2bc63ca59_356_0.png)

## 12.6 独立性检验

### 12.6.1 示例 12.5

我们现在感兴趣的是检验两个变量是否相互独立。假设有人问我们专业和成绩是否有关。此问题的数据如下所示：

| 专业 | 成绩 | | | |
|---|---|---|---|---|
| | A | B | C | F |
| 理科 | 12 | 36 | 34 | 8 |
| 文科 | 10 | 24 | 46 | 10 |
| 商科 | 8 | 30 | 70 | 12 |

假设将是

H₀：专业和成绩是独立的。
H₁：专业和成绩不是独立的。

对于此问题，我们将进行卡方检验。

![](img/3d43132fc434376ae4bad2f2bc63ca59_357_0.png)

下图展示了如何在Excel中设置上述工作表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_358_0.png)

在Excel中进行计算时，我们使用了 *chisq.test* 函数。此函数返回一个p值。在Excel中计算出的p值为0.07739。由于p值大于0.05的alpha值，我们不能拒绝专业和成绩相互独立的原假设。

## 12.7 使用卡方检验和Python确定苹果公司（Apple Inc.）的回报率是否服从正态分布

```
!pip install requests_html
!pip install requests
!pip install bs4
!pip install yahoo_fin
```

```
import pandas as pd
import numpy as np
from yahoo_fin.stock_info import *
import matplotlib.pyplot as plt
import matplotlib.ticker as mtick
from tabulate import tabulate
import scipy.stats as st
import requests
from bs4 import BeautifulSoup
import datetime as dt#get current date
```

```
def calculate_ret(ticker,start,end,period):
    data = get_data(ticker,start_date=start,end_date=end,index_as_date=True,interval=period)['adjclose'].dropna()
    ret = data.pct_change()[1:]
    return ret
```

```
def Plot(hist_ret,stock_name,Start,End):
    plt.figure(figsize=(15,6))
    plt.gca().xaxis.set_major_formatter(mtick.PercentFormatter())
    (count,bins,dum)=plt.hist(hist_ret*100)
    plt.suptitle('  hist for '+stock_name,fontsize = 24)
    plt.xlabel('Return',fontsize = 15)
    plt.ylabel('Frequency',fontsize = (15))

    plt.title(Start+' to '+End,fontsize = 16)
    bins = np.floor(bins)
    tuples = []
    for ele in range(len(bins)-1):
        tuple_range = (bins[ele],bins[ele+1])
        tuples.append(tuple_range)
    print('Estimated mean is '+str(round(hist_ret.mean(),4)))
    print('Estimated std is '+str(round(hist_ret.std(),4)))
    return tuples,count,bins
```

```
def html_beautifulsoup(url):
    response = requests.get(url)
    html = response.content

    #beautifulsoup html will not look like source
    #review beautifulsoup html to use .find and .findall
    soup = BeautifulSoup(html,"lxml")
    return soup

#soup.html: soup.html is not same as source html
def yahoo_description(soup_html):
    element = soup_html.find('h1',class_="D(ib) Fz(18px)")
    return element.text
```

```
python
def usr_input():
    previousday = dt.date.today()-dt.timedelta(days=1)# get the date of previous day
    Default_end = previousday.strftime("%Y-%m-%d") # change the format of the default datetime
    years_ago = dt.date.today()-dt.timedelta(days=1825)
    Default_start = years_ago.strftime("%Y-%m-%d")
    Ticker = input('Please enter ticker(Default = JNJ)-->') or 'JNJ'
    Start = input('Enter start date(Default = 5 Years ago, ' + Default_start + ')-->') or Default_start
    End = input('Enter end date(Default = Yesterday, ' + Default_end + ')-->') or Default_end
    T_interval = input('Enter date interval(1d,1wk,1mo Default = 1mo)-->') or '1mo'
    print("")
    soup_html = html_beautifulsoup("https://finance.yahoo.com/quote/" + Ticker)
    stock_name = yahoo_description(soup_html)
    return Ticker,Start,End,T_interval,stock_name
```

```
python
Ticker,Start,End,T_interval,stock_name = usr_input()
ret = calculate_ret(Ticker,Start,End,T_interval)
tuples,count,bins=Plot(ret,stock_name,Start,End)
```

Please enter ticker(Default = JNJ)-->AAPL
Enter start date(Default = 5 Years ago, 2016-03-11)-->2016-03-11
Enter end date(Default = Yesterday, 2021-04-05)-->2021-04-05
Enter date interval(1d,1wk,1mo Default = 1mo)-->1mo
Estimated mean = 0.0326
Estimated std = 0.0631

![](img/3d43132fc434376ae4bad2f2bc63ca59_359_0.png)

```
python
dict_data = pd.Series(count,index=tuples)
frame_data = dict_data.to_frame()
frame_data.columns = ['frequency']
#normalized X
normd_X = []
for ele in range(len(bins)):
    normd_ele = round((bins[ele]/100.0-ret.mean())/ret.std(),2)
    normd_X.append(normd_ele)
#calculate cdf
cdf = np.round(st.norm.cdf(normd_X),4)
#difference of cdf
shade_cdf = np.diff(cdf)
#expected frequency
freq = np.multiply(shade_cdf,len(ret))
#difference of expected freq and actual freq
diff = count - freq
#output
output = np.divide(pow(diff,2),freq)
output[output==np.inf] = 0
frame_data.insert(1, "X", bins[:-1], True)
frame_data.insert(2, "Z", normd_X[:-1], True)
frame_data.insert(3, "CDF", cdf[:-1], True)
frame_data.insert(4, "Area P", shade_cdf, True)
frame_data.insert(5, "Expect freq", freq, True)
frame_data.insert(6, "Fo - Fe", diff, True)
frame_data.insert(7, "(Fo - Fe)^2/Fe", output, True)
print(tabulate(frame_data,frame_data.columns))
```

| frequency | X | Z | CDF | Area P | Expect freq | Fo - Fe | (Fo - Fe)^2 /Fe |
|---|---|---|---|---|---|---|---|
| (-19.0,-15.0] | 1 | -19 | -2.68 | 0.0037 | 0.0102 | 0.612 | 0.388 | 0.245987 |
| (-15.0,-11.0] | 3 | -15 | -2.2 | 0.0139 | 0.0288 | 1.728 | 1.272 | 0.936333 |
| (-11.0,-7.0] | 3 | -11 | -1.72 | 0.0427 | 0.0666 | 3.996 | -0.996 | 0.248252 |
| (-7.0,-3.0] | 7 | -7 | -1.23 | 0.1093 | 0.1478 | 8.868 | -1.868 | 0.39347172 |
| (-3.0, 1.0] | 11 | -3 | -0.75 | 0.2266 | 0.167 | 10.02 | 0.98 | 0.0958483 |
| (1.0, 5.0] | 9 | 1 | -0.27 | 0.3936 | 0.1896 | 11.376 | -2.376 | 0.496253 |
| (5.0, 9.0] | 12 | 5 | 0.21 | 0.5832 | 0.1717 | 10.302 | 1.698 | 0.279686 |
| (9.0, 13.0] | 8 | 9 | 0.69 | 0.7549 | 0.1211 | 7.266 | 0.734 | 0.07412509 |
| (13.0, 17.0] | 4 | 13 | 1.17 | 0.879 | 0.0531 | 3.186 | 0.29 | 0.0196037 |
| (17.0, 21.0] | 2 | 17 | 1.65 | 0.9505 | 0.0329 | 1.974 | 0.026 | 0.000342452 |

卡方检验

```python
chi_stat = np.round(st.chi2.ppf(0.95, df=len(count)-1), 4)
test_stat = np.round(sum(output), 4)
result = ''
print("At 5% level of significance")

if test_stat > chi_stat:
    print('We conclude that the return is not normally distributed with mean {:.4f}, and variance of {:.4f}'.format(ret.mean()))
    print('The statistic ' + str(test_stat) + ' > the critical value of ' + str(chi_stat))
else:
    print('The statistic ' + str(test_stat) + ' <= the critical value of ' + str(chi_stat))
    print('We conclude that the return is normally distributed with mean {:.4f}, and variance of {:.4f}'.format(ret.mean()))
```

在5%的显著性水平下
统计量 2.3639 <= 临界值 16.919
我们得出结论，收益率服从均值为 0.0326，方差为 0.0831 的正态分布。

通过卡方检验，我们得出结论：苹果公司在2016年3月3日至2021年4月5日期间的收益率服从正态分布。

## 12.8 总结

本章中，我们使用单因素或双因素方差分析来检验几个样本均值之间是否存在统计上的显著差异。此外，我们讨论了如何使用卡方统计量来检验两个变量是否相互独立，以及一组数据是否来自特定分布（拟合优度检验）。

## 参考文献

Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With Vba.” Wiley, 2019.
Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
Telles, Matt. “Python for Professionals: Learning Python as a Second Language.” BPB Publications, 2019.
Wickham, Hadley and Gromlemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.” O’Reilly Media, 2017.

# 13 简单线性回归与相关系数

## 13.1 引言

在前面的章节中，我们主要关注的是分析单个变量。在本章中，我们将关注分析两个变量及其相互关系。我们将探讨的两种技术是回归分析和相关分析。

本章分为以下几个部分。在第13.2节，我们讨论回归分析；在第13.3节，我们将介绍如何使用 Power Query 获取数据。在第13.4节，我们将组合 Power Query 数据集。在第13.5节，我们讨论散点图。第13.6节探讨确定性关系和随机性关系。最小二乘法将在第13.7节讨论。第13.8节讨论线性回归的标准假设。第13.9节讨论估计标准误差，第13.10节讨论判定系数。第13.11节讨论相关系数，第13.12节讨论 Excel 中的回归分析。第13.13节讨论 Excel 函数 INTERCEPT 和 SLOPE，第13.14节讨论在 Python 中进行石油和汽油的回归分析。最后，第13.15节对本章进行总结。

## 13.2 回归分析

两个或多个变量之间存在多种关系类型。其中，两个变量之间的关系类型有线性、对数和多项式等。在接下来的四章中，我们将研究两个或多个变量之间的线性关系。我们将使用回归分析来研究线性关系。

数学上，一个线性方程如下所示：

```
y = a + bx
```

这个方程中涉及的两个变量是 x 和 y。在此方程中，x 称为自变量，y 称为因变量。

在回归分析中，我们首先对两个变量之间的关系进行建模，然后利用该模型，根据自变量的值来预测因变量的值。

从图形上看，这两个变量之间的关系被认为是下图所示的样子：

![](img/3d43132fc434376ae4bad2f2bc63ca59_362_0.png)

我们将研究汽油价格与原油价格之间的关系。我们将访问*美国能源信息署*网站来获取这些信息。以下网址包含关于多种类型原油和汽油年价格的信息：[https://www.eia.gov/dnav/pet/pet_pri_spt_s1_m.htm](https://www.eia.gov/dnav/pet/pet_pri_spt_s1_m.htm)。

![](img/3d43132fc434376ae4bad2f2bc63ca59_362_1.png)

我们将调查*纽约港常规汽油*价格与*WTI原油*价格之间的关系。以下是 WTI 原油年价格的网址：[https://www.eia.gov/opendata/qb.php?sdid=PET.RWTC.A](https://www.eia.gov/opendata/qb.php?sdid=PET.RWTC.A)。

![](img/3d43132fc434376ae4bad2f2bc63ca59_363_0.png)

以下是纽约港常规汽油年价格的网址：
https://www.eia.gov/opendata/qb.php?sdid=PET.EER_EPMRU_PF4_Y35NY_DPG.A。

![](img/3d43132fc434376ae4bad2f2bc63ca59_364_0.png)

## 13.3 使用 Power Query 获取数据

我们将使用 Power Query 来获取原油和汽油价格数据。首先，我们将原油网址输入到 Power Query 中。

![](img/3d43132fc434376ae4bad2f2bc63ca59_364_1.png)

接下来，选择*图表数据*，然后点击*转换数据*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_365_0.png)

接着，将查询重命名为“tableWTICrude”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_365_1.png)

然后，点击*关闭并上载*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_365_2.png)

*Power Query* 将 WTI 数据放入 Excel 表中。该 Excel 表的名称与 *Power Query* 相同。让我们将工作表重命名为“WTICrude”。

| 系列名称 | 时期 | 频率 | 值 | 单位 |
|---|---|---|---|---|
| Cushing, OK WTI Spot Price FOB, Annual | 2019 | A | 57 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2018 | A | 65.23 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2017 | A | 50.8 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2016 | A | 43.29 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2015 | A | 48.66 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2014 | A | 93.17 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2013 | A | 97.98 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2012 | A | 94.05 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2011 | A | 94.88 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2010 | A | 79.48 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2009 | A | 61.95 | 美元/桶 |
| Cushing, OK WTI Spot Price FOB, Annual | 2008 | A | 99.67 | 美元/桶 |

接下来，对纽约港汽油数据进行相同的操作。

![](img/3d43132fc434376ae4bad2f2bc63ca59_366_0.png)

| 系列名称 | 时期 | 频率 | 值 | 单位 |
|---|---|---|---|---|
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2019 | A | 1.75 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2018 | A | 1.931 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2017 | A | 1.637 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2016 | A | 1.392 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2015 | A | 1.612 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2014 | A | 2.61 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2013 | A | 2.811 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2012 | A | 2.939 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2011 | A | 2.797 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2010 | A | 2.095 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2009 | A | 1.665 | 美元/加仑 |
| New York Harbor Conventional Gasoline Regular Spot Price FOB, Annual | 2008 | A | 2.451 | 美元/加仑 |

## 13.4 合并 Power Query 数据集

现在让我们合并这两个 Excel 表。我们将首先从 WTI 原油 Excel 表中获取期间信息。

![](img/3d43132fc434376ae4bad2f2bc63ca59_367_0.png)

接下来，我们将获取 WTI 原油价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_367_1.png)

接下来，我们将获取纽约港汽油价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_368_0.png)

我们使用了*动态数组*从原油和汽油 Excel 表中检索数据。*动态数组*是仅在 Excel 365 中可用的功能。

![](img/3d43132fc434376ae4bad2f2bc63ca59_368_1.png)

## 13.5 散点图

我们将首先创建 WTI 原油和纽约港汽油的散点图，以了解 WTI 原油和纽约港汽油之间的关系。

![](img/3d43132fc434376ae4bad2f2bc63ca59_369_0.png)

要绘制上述数据，首先选择 WTI 原油和纽约港汽油列，然后选择“插入” → “散点图”。

| 期间 | WTI 原油 | 纽约港汽油 |
|--------|---------------|---------------------|
| 2019 | 57 | 1.75 |
| 2018 | 65.23 | 1.931 |
| 2017 | 50.8 | 1.637 |
| 2016 | 43.29 | 1.392 |
| 2015 | 48.66 | 1.612 |
| 2014 | 93.17 | 2.861 |
| 2013 | 97.98 | 2.811 |
| 2012 | 94.05 | 2.939 |
| 2011 | 94.88 | 2.797 |
| 2010 | 79.48 | 2.095 |
| 2009 | 61.95 | 1.665 |
| 2008 | 99.67 | 2.451 |
| 2007 | 72.34 | 2.062 |
| 2006 | 66.05 | 1.816 |
| 2005 | 56.64 | 1.565 |
| 2004 | 41.51 | 1.181 |
| 2003 | 31.08 | 0.884 |
| 2002 | 26.18 | 0.724 |
| 2001 | 25.98 | 0.742 |
| 2000 | 30.38 | 0.863 |
| 1999 | 19.34 | 0.545 |
| 1998 | 14.42 | 0.425 |
| 1997 | 20.61 | 0.604 |
| 1996 | 22.12 | 0.619 |
| 1995 | 18.43 | 0.543 |
| 1994 | 17.2 | 0.491 |
| 1993 | 18.43 | 0.515 |
| 1992 | 20.58 | 0.591 |
| 1991 | 21.54 | 0.674 |
| 1990 | 24.53 | 0.73 |
| 1989 | 19.64 | 0.57 |
| 1988 | 15.97 | 0.493 |
| 1987 | 19.2 | 0.516 |
| 1986 | 15.05 | 0.408 |

![](img/3d43132fc434376ae4bad2f2bc63ca59_370_0.png)

Excel 会将第一列选为 x 轴，第二列选为 y 轴。

![](img/3d43132fc434376ae4bad2f2bc63ca59_370_1.png)

选择“图表设计” → “添加图表元素” → “坐标轴标题”以添加 x 轴和 y 轴标题。

| 期间 | WTI 原油 | 纽约港汽油 |
|---|---|---|
| 2019 | 57 | 1.75 |
| 2018 | 65.23 | 1.931 |
| 2017 | 50.8 | 1.637 |
| 2016 | 43.29 | 1.392 |
| 2015 | 48.66 | 1.612 |
| 2014 | 93.17 | 2.61 |
| 2013 | 97.98 | 2.811 |
| 2012 | 94.05 | 2.939 |
| 2011 | 94.88 | 2.797 |
| 2010 | 79.48 | 2.095 |
| 2009 | 61.95 | 1.665 |
| 2008 | 99.67 | 2.451 |
| 2007 | 72.34 | 2.062 |
| 2006 | 66.05 | 1.823 |
| 2005 | 56.64 | 1.565 |
| 2004 | 41.51 | 1.181 |
| 2003 | 31.08 | 0.884 |
| 2002 | 26.18 | 0.724 |
| 2001 | 25.98 | 0.742 |
| 2000 | 30.38 | 0.863 |

![](img/3d43132fc434376ae4bad2f2bc63ca59_371_0.png)

从上面的散点图来看，WTI 原油和纽约港汽油的数据看起来呈线性关系。一个经常被问到的问题是：“最适合数据的最佳线性直线是什么？” 为了回答这个问题，我们可以使用 Excel 中的一个功能来绘制最适合上述数据的最佳线性直线。为此，请选择“图表设计” → “添加图表元素” → “趋势线” → “线性”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_371_1.png)

接下来，双击图表中的直线。*设置趋势线格式*选项将出现。填写选项，如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_372_0.png)

散点图显示了三件事：

- (1) 它显示了最适合 WTI 原油和纽约港汽油数据的最佳线性直线。
- (2) 它给出了最适合 WTI 原油和纽约港汽油数据的最佳线性直线的方程。
- (3) 它计算了最适合 WTI 原油和纽约港汽油数据的最佳线性直线的 $R^2$。

Excel 给出的最适合 WTI 原油和纽约港汽油数据的最佳线性直线为

$$y = 0.0281x + 0.0309$$

需要注意的是，这个线性方程产生的是 $y$ 的期望值或预测值。例如，解释上述方程的方法是，当原油价格上涨一美元时，汽油的预期涨幅为 $0.059 (0.0281 * 1 + 0.0309)。

$R^2$ 是一个介于 0 到 1 之间的数字。$R^2$ 代表线性直线对汽油和原油之间关系的解释程度。Excel 计算出的 $R^2$ 值为 0.9813。这意味着 WTI 原油解释了纽约港汽油价格上涨的 98.13%。

## 13.6 确定性关系与随机关系

当我们在代数中学习线性方程时，我们期望对于每个 $x$ 值，只有一个 $y$ 值。这种关系称为*确定性关系*。代数中直线的方程为

$$y = a + bx$$

当我们在统计学中学习线性方程时，情况并非如此。在统计学中，对于每个 $x$ 值，$y$ 都有一个概率分布。这种关系称为*随机关系*。在统计学中，直线或*回归线*的方程为

$$y = a + bx + \varepsilon.$$

其中 $\varepsilon$ 称为*残差*或回归线的未解释部分。正是 $\varepsilon$ 为每个数据点提供了一个值的分布。

## 13.7 最小二乘法

统计学家使用*最小二乘法*来找到最适合数据集的直线。使用*最小二乘法*，以下公式用于找到最佳拟合线的斜率，

$$ b = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n}(x_i - \bar{x})^2} $$

使用*最小二乘法*，以下公式用于找到最佳拟合线的最佳 y 截距，

$$ a = \bar{y} - b\bar{x} $$

最小二乘回归线则为

$$ \hat{y} = a + bx $$

## 13.8 线性回归的标准假设

![](img/3d43132fc434376ae4bad2f2bc63ca59_373_0.png)

最适合汽油和原油数据的直线（回归线）并未完美拟合数据；存在差异或残差。上面计算了汽油和原油数据回归线的残差。还注意到，回归线应被解释为因变量的期望值。

同样重要的是要注意，回归线有五个假设。这些假设必须为真，我们才能正确解释回归线。这五个假设是

1. 自变量 ($x$) 与残差独立。
2. 残差呈正态分布。
3. 残差的均值为零。
4. 残差彼此独立。
5. 残差具有恒定的方差。

上述五个假设使我们能够将得到的回归线解释为期望或平均回归线。同样重要的是要注意，根据上述五个假设，对于回归线的任何给定 $x$ 值，相应的 $y$ 值都具有正态分布。在我们的回归分析中，我们假设数据总体来自正态分布。由于样本量大，我们可以使用中心极限定理来指示正态分布近似。

例如，在我们的汽油/原油示例中，回归方程 $y = 0.0281x + 0.0309$ 表明，57 美元的原油价格应导致 1.6326 美元的预期价格。实际观察到的汽油价格为 1.75 美元。

## 13.9 估计标准误差

有两种方法可以衡量所得回归线的拟合优度。回归分析中拟合优度的第一个度量称为*估计标准误差*，通常表示为 $s_e$。估计标准误差的数学公式为

$$s_e = \sqrt{\frac{\sum(y_i - \hat{y}_i)^2}{n - 2}}$$

其中
$y_i$ 是第 $i$ 个元素的实际值，
$\hat{y}_i$ 是第 $i$ 个元素的预测值。

估计标准误差与标准差非常相似，因为它们都衡量离散程度。标准差衡量围绕均值的离散程度，而估计标准误差衡量围绕回归线的离散程度。

如果数据集完美地拟合在回归线上，则估计标准误差的值将为零。

我们的原油和汽油数据集的估计标准误差计算如下。估计标准误差为 0.11255，计算如下：我们也可以像解释标准差一样解释**估计的标准误差**，因为两者都假设数据集呈正态分布。在回归分析中，我们假设数据点围绕回归线呈正态分布。因此，我们可以预期有68%的数据点位于回归线**1个标准误差**范围内，95%的数据点位于回归线**2个标准误差**范围内，以及98%的数据点位于回归线**3个标准误差**范围内。

## 13.10 决定系数

回归分析中衡量拟合优度的第二个指标是***决定系数***，通常记为$R^2$。

在回归分析中，统计学家喜欢讨论两种类型的变异：未解释变异和解释变异。未解释变异与解释变异之和等于总变异。

> $$\text{SST} = \text{SSE} + \text{SSR}$$
> $$\text{总变异} \rightarrow \text{未解释变异} \rightarrow \text{解释变异}$$

现在，让我们对上面的方程进行变形以得到$R^2$。从上述方程可得

> $$\text{SST/SST} = 1 = \text{SSE/SST} + \text{SSR/SST}$$
> $$\text{SSR/SST} = 1 - \text{SSE/SST}.$$

总变异，即总平方和（SST），定义为 $\sum_{i=1}^n (y_i - \bar{y})^2$。
未解释变异，即误差平方和（SSE），定义为 $\sum_{i=1}^n (y_i - \hat{y}_i)^2$。
解释变异，即回归平方和（SSR），定义为 $\sum_{i=1}^{n} (\hat{y}_i - \bar{y})^2$。

$$R^2 = 1 - \frac{\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}{\sum_{i=1}^{n} (y_i - \bar{y})^2}$$

下面展示了我们的原油和汽油例子的***决定系数***计算过程：

计算出的$R^2$值为0.9813。这个数字告诉我们，原油价格的变异解释了汽油价格变异的98.13%。

## 13.11 相关系数

相关性分析是研究两个变量之间关系的另一种方式。特别是，它***衡量了***两个变量间关联的***强度***。相关性以介于$-1$和$+1$之间的数值表示。当$r = +1$时，$x$和$y$之间存在完全的正线性关系；$r = -1$意味着变量$x$和$y$之间存在完全的负线性关系；而$r = 0$表示$x$和$y$之间没有线性关系。这些概念如下图所示。

完全正相关 +1
r = 1

完全负相关 -1
r = -1

线性关系减弱，相关性小于 +1
0 < r < 1

线性关系减弱，相关性大于 -1
-1 < r < 0

无线性关系
r = 0

相关系数的计算公式为

$$r = \frac{\text{样本协方差}}{(\text{样本 } x \text{ 标准差})(\text{样本 } y \text{ 标准差})} = \frac{\frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\left[\frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2\right]^{1/2} \left[\frac{1}{n-1} \sum_{i=1}^{n} (y_i - \bar{y})^2\right]^{1/2}} = \frac{s_{xy}}{s_x s_y}$$

从上面的公式可以看出，相关系数的计算工作量较大。在Excel中，有CORREL工作表函数可用于计算相关系数。该函数的用法如下所示。用于计算决定系数的Excel函数RSQ如下所示：

相关系数和决定系数之间存在关系。将相关系数平方即可得到决定系数。

需要记住的一点是，两个变量之间0.7的强相关性等于0.49的决定系数。

## 13.12 Excel中的回归分析

在Excel中，我们可以进行回归分析，生成一份包含我们之前产生的所有统计信息的报告。我们将使用Excel的数据分析功能来生成回归报告。要使用数据分析功能，请选择“数据”→“数据分析”，然后选择“回归”选项。

填写完*回归*对话框（如上所示）后，点击*确定*按钮。点击*确定*按钮后，你将在Excel中得到以下的回归分析结果和图表：

### 13.12.1 相关系数与决定系数

在回归报告中，单元格h8是***相关系数***，单元格h9是***决定系数***或***R²***。我们可以确认相关系数的平方等于决定系数。

我们可以从回归报告的以下部分计算出$R^2$值：

|    | G         | H     | I              | J              | K           | L            | N       |
|----|-----------|-------|----------------|----------------|-------------|--------------|---------|
| 14 | 方差分析  |       |                |                |             |              |         |
| 15 |           | 自由度| 平方和         | 均方           | F           | 显著性 F     |         |
| 16 | 回归      | 1     | 21.30362246    | 21.30362246    | 1682.146263 | 3.07224E-29  |         |
| 17 | 残差      | 32    | 0.405265543    | 0.0126645      |             |              | 0.98133 |
| 18 | 总计      | 33    | 21.708888      |                |             |              |         |

单元格i16是SSR（回归平方和）。单元格i17是SSE（误差平方和）。单元格i18是SST（总平方和）。因此，

$$R^2 = 1 - \text{残差}/\text{总计} = 1 - (0.405265543/21.708888) = 1 - 0.018668185 = 0.981331815$$

### 13.12.2 回归线

我们可以从回归报告的以下部分构建回归线：

|    | G             | H             | I          | J       |
|----|---------------|---------------|------------|---------|
| 19 | 系数          | 标准误差      | t 统计量   |         |
| 20 | 截距          | 0.030908165   | 0.03589105 | 0.8611664 |
| 21 | WTI 原油      | 0.02808168    | 0.000684356| 41.013976 |

回归线的Y轴截距报告在单元格h21中。回归线的斜率报告在单元格h22中。回归线为

$$y = 0.0281x + 0.0309$$

### 13.12.3 回归线的残差

| 观测值 | 预测的纽约港汽油价格 | 残差        |
|--------|----------------------|-------------|
| 1      | 1.63079374           | 0.11920626  |
| 2      | 1.861794763          | 0.069205237 |
| 3      | 1.456771099          | 0.180228901 |
| 4      | 1.245979157          | 0.146020843 |
| 5      | 1.396705219          | 0.215294781 |
| 6      | 2.646019376          | -0.036019376|
| 7      | 2.781027264          | 0.029972736 |
| 8      | 2.670719364          | 0.268280636 |
| 9      | 2.694015944          | 0.102984056 |
| 10     | 2.261766157          | -0.166766157|
| 11     | 1.769731172          | -0.104731172|
| 12     | 2.828462468          | -0.377462468|
| 13     | 2.061359437          | 0.000640563 |
| 14     | 1.884810661          | -0.061810661|
| 15     | 1.6206892            | -0.0556892  |
| 16     | 1.196017818          | -0.015017818|
| 17     | 0.903266826          | -0.019266826|
| 18     | 0.765732803          | -0.041732803|
| 19     | 0.760119169          | -0.018119169|
| 20     | 0.883619109          | -0.020619109|
| 21     | 0.573746534          | -0.028746534|
| 22     | 0.435651147          | -0.008651147|
| 23     | 0.609393107          | -0.005393107|
| 24     | 0.651776041          | -0.032776041|
| 25     | 0.548204501          | -0.005204501|
| 26     | 0.513680654          | -0.022680654|
| 27     | 0.548204501          | -0.033204501|
| 28     | 0.608551062          | -0.017551062|
| 29     | 0.635496504          | 0.026503496 |
| 30     | 0.719420326          | 0.010579674 |
| 31     | 0.582166984          | -0.012166984|
| 32     | 0.479156808          | 0.013843192 |
| 33     | 0.56981699           | -0.05381699 |
| 34     | 0.453334093          | -0.045334093|

单元格 H29 到 H62 显示了数据集中每个数据点的残差。H 列显示预测的汽油价格。I 列显示与实际汽油价格的差值或残差。

## 13.12.4 数据集的拟合图

![](img/3d43132fc434376ae4bad2f2bc63ca59_382_0.png)

回归报告还创建了汽油和原油数据的散点图拟合图。此散点图类似于我们在本章开头创建的散点图。橙色数据点是汽油价格的预测值。蓝色数据点是汽油的实际价格。

## 13.13 INTERCEPT 和 SLOPE Excel 函数

也可以通过使用 *INTERCEPT* 和 *SLOPE* Excel 函数来创建汽油和原油数据集的回归线。*INTERCEPT* Excel 函数用于查找回归线的 y 截距，*SLOPE* Excel 函数用于查找回归线的斜率。

![](img/3d43132fc434376ae4bad2f2bc63ca59_383_0.png)

## 13.14 Python 中的石油与汽油回归分析

下面给出了 Python 中的石油与汽油回归分析：

```
[1] # Date: Apr-04-2021
# get html
import requests as _requests
from bs4 import BeautifulSoup

# Data Source
oil_url = "https://www.eia.gov/opendata/qb.php?edid=PET.WTIC.A"
gas_url = "https://www.eia.gov/opendata/qb.php?edid=PET.EER_EPMRU_PF4_Y35NY_DPG.A"

oil_html = _requests.get(oil_url)
gas_html = _requests.get(gas_url)

[2] # create html parser object
oil_soup = BeautifulSoup(oil_html.content, "html.parser", from_encoding=oil_html.apparent_encoding)
gas_soup = BeautifulSoup(gas_html.content, "html.parser", from_encoding=gas_html.apparent_encoding)

[3] # find table for two object
oil_table = oil_soup.find('tbody')
gas_table = gas_soup.find('tbody')

[4] # find all price and store in to a list
oil_price = []
gas_price = []
dates = []
for tr in oil_table.find_all('tr'):
    node = tr.find_all('td')[3]
    datenode = tr.find_all('td')[1]
    oil_price.append(float(node.text))
    dates.append(datenode.text)
for tr in gas_table.find_all('tr'):
    node = tr.find_all('td')[3]
    gas_price.append(float(node.text))

[5] # combine it to dataframe
import pandas as pd
price = pd.DataFrame(list(zip(dates, gas_price, oil_price)), columns = ['Date','Gas', 'Oil'])
```

|     |   日期 |    汽油价格 |     原油价格 |
|----:|-------:|-------:|--------:|
|   0 |   2020 |  1.178 |   39.16 |
|   1 |   2019 |  1.750 |   57.00 |
|   2 |   2018 |  1.931 |   65.23 |
|   3 |   2017 |  1.592 |   50.84 |
|   4 |   2016 |  1.032 |   43.29 |
|   5 |   2015 |  1.612 |   48.66 |
|   6 |   2014 |  2.610 |   93.17 |
|   7 |   2013 |  2.811 |   97.83 |
|   8 |   2012 |  2.316 |   94.05 |
|   9 |   2011 |  2.797 |   94.88 |
|  10 |   2010 |  2.095 |   79.48 |
|  11 |   2009 |  1.665 |   61.95 |
|  12 |   2008 |  2.285 |   94.72 |
|  13 |   2007 |  2.062 |   72.34 |
|  14 |   2006 |  1.823 |   66.05 |
|  15 |   2005 |  1.565 |   56.64 |
|  16 |   2004 |  1.281 |   41.51 |
|  17 |   2003 |  0.884 |   31.07 |
|  18 |   2002 |  0.724 |   26.18 |
|  19 |   2001 |  0.742 |   25.98 |
|  20 |   2000 |  0.863 |   30.38 |
|  21 |   1999 |  0.570 |   19.31 |
|  22 |   1998 |  0.427 |   14.42 |
|  23 |   1997 |  0.604 |   20.61 |
|  24 |   1996 |  0.619 |   22.12 |
|  25 |   1995 |  0.592 |   18.43 |
|  26 |   1994 |  0.491 |   17.20 |
|  27 |   1993 |  0.515 |   18.43 |
|  28 |   1992 |  0.591 |   20.58 |
|  29 |   1991 |  0.662 |   21.53 |
|  30 |   1990 |  0.695 |   24.53 |
|  31 |   1989 |  0.570 |   19.64 |
|  32 |   1988 |  0.493 |   15.97 |
|  33 |   1987 |  0.516 |   19.20 |
|  34 |   1986 |  0.408 |   15.05 |

![](img/3d43132fc434376ae4bad2f2bc63ca59_384_0.png)

```
# changed a library here
import statsmodels.api as sm
import statsmodels.formula.api as smf

fit = smf.ols('Gas ~ Oil', data = price).fit()
print(fit.summary())
```

### OLS 回归结果

|             |    系数 | 标准误 |        t |  P>|t| | [0.025 | 0.975] |
|:------------|--------:|--------:|---------:|-------:|-------:|-------:|
| 截距   |  0.0327 |   0.035 |    0.928 |  0.360 | -0.039 |  0.104 |
| 原油价格         |  0.0281 |   0.001 |   41.542 |  0.000 |  0.027 |  0.029 |

Omnibus: 10.098 Durbin-Watson: 1.198
Prob(Omnibus): 0.006 Jarque-Bera (JB): 18.293
偏度: -0.461 Prob(JB): 0.000107
峰度: 6.420 条件数: 97.7

```
# anova report
table = sm.stats.anova_lm(fit, typ=2)
print(table)
```

|             |    平方和 |   自由度 |          F |       PR(>F) |
|:------------|----------:|-----:|-----------:|-------------:|
| 原油价格         | 21.309975 |  1.0 | 1725.73148 | 4.497356e-30 |
| 残差    |  0.407496 | 33.0 |        NaN |          NaN |

```
# plot the original graph and prediction
import matplotlib.pyplot as plt
from sklearn.metrics import r2_score

plt.figure(figsize=(15,6))
predict = fit.predict(price["Oil"])
r2 = r2_score(gas_price, predict)
plt.xlabel("Oil", fontsize = 15)
plt.ylabel("Gas", fontsize = 15)
plt.title("NY Harbor Gasoline", fontsize = 20)
txt = f"Gas = {fit.params[1]:.4f} Oil + {fit.params[0]:.4f},\nR2 = {r2:.4f}"
plt.text(40, 2, txt, fontsize = 13)
plt.scatter(oil_price, gas_price)
plt.plot(oil_price, predict, color ='red')
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_385_0.png)

```
[11] price['Pred'] = predict
    price['Resid'] = fit.resid
    price['Resid square'] = fit.resid ** 2
```

|     |   日期 |    汽油价格 |    原油价格 |      预测值 |     残差 | 残差平方 |
|----:|-------:|-------:|-------:|----------:|----------:|-------------:|
|   3 |   2017 |  1.637 |  50.00 |  1.408062 |  0.176916 | 3.201153e-02 |
|   4 |   2016 |  1.392 |  43.29 |  1.247356 |  0.144644 | 2.092196e-02 |
|   5 |   2015 |  1.612 |  48.66 |  1.398035 |  0.213965 | 4.578099e-02 |
|   6 |   2014 |  2.610 |  93.17 |  2.646962 | -0.036962 | 1.366184e-03 |
|   7 |   2013 |  2.811 |  97.98 |  2.781928 |  0.029072 | 8.451835e-04 |
|   8 |   2012 |  2.939 |  94.05 |  2.671654 |  0.267346 | 7.147375e-02 |
|   9 |   2011 |  2.797 |  94.88 |  2.694944 |  0.102056 | 1.041551e-02 |
|  10 |   2010 |  2.095 |  79.48 |  2.262828 | -0.167828 | 2.816618e-02 |
|  11 |   2009 |  1.665 |  61.95 |  1.770945 | -0.105945 | 1.122443e-02 |
|  12 |   2008 |  2.451 |  99.67 |  2.829348 | -0.378348 | 1.431476e-01 |
|  13 |   2007 |  2.062 |  72.34 |  2.062483 | -0.000483 | 2.335253e-07 |
|  14 |   2006 |  1.823 |  66.05 |  1.885989 | -0.062989 | 3.967640e-03 |
|  15 |   2005 |  1.565 |  56.64 |  1.621950 | -0.056950 | 3.243260e-03 |

## 13.15 总结

在本章中，我们探讨了分析两个变量关系的两种方法。这两种方法是简单线性回归方法和相关性方法。简单线性回归分析可用于衡量一个变量被另一个变量解释的程度。

需要注意的是，在代数中，线性方程具有确定性关系，而在统计学中，线性方程具有*随机关系*。

相关分析可用于衡量两个变量之间线性关系的强度。

## 参考文献

Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.

Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With Vba.”, Wiley, 2019.

Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.

Telles, Matt. “Python for Professionals: Learning Python as a Second Language.”, BPB Publications, 2019.

Wickham, Hadley and Grolemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.”, O’Reilly Media, 2017.

# 简单线性回归与相关性：分析与应用

## 14

## 14.1 引言

当我们进行回归分析时，有五个基本假设：

1.  因变量和自变量之间存在线性关系。
2.  误差项的期望值为零。
3.  误差项的方差是恒定的。
4.  误差项是独立的。
5.  误差呈正态分布。

通常，我们使用样本数据而非总体数据来估计回归系数。如果回归模型遵循上述五个假设，我们就可以从样本回归系数推断总体回归系数。在上一章中，我们基于样本信息使用了回归和相关性分析来关联两个变量。但来自样本的数据仅代表总体的一部分。因此，我们可以将估计的样本回归线视为对真实但未知的总体回归线的估计，其形式为：

$$y = \alpha + \beta x$$

因此，我们所做的是使用样本回归线 $\hat{y} = a + bx$ 来估计真实的总体回归线。我们将使用样本回归线对总体回归线进行推断。

本章分为以下几个部分。14.2 节讨论估计的标准误。14.3 节讨论当 $\sigma^2$ 未知时的 $\mu$ 检验。14.4 节讨论针对 $\beta$ 的双尾 t 检验，14.5 节讨论 $\beta$ 的置信区间。在 14.6 节中，我们探讨 F 检验，而在 14.7 节中，我们讨论 F 检验与 t 检验之间的关系。市场模型在 14.8 节中讨论。Yahoo! Finance beta 筛选器在 14.9 节中讨论，而来自 Yahoo! Finance 的历史月度数据在 14.10 节中讨论。14.11 节讨论苹果公司在 Excel 中的市场模型，14.12 节讨论高乐氏公司在 Excel 中的市场模型。14.13 节讨论 Python 中的市场模型。最后，14.14 节对本章进行总结。

## 14.2 估计标准误差

![](img/3d43132fc434376ae4bad2f2bc63ca59_388_0.png)

衡量回归线拟合优度有两种方法。第一种衡量回归分析拟合优度的方法称为*估计标准误差*，通常记为 $s_e$。估计标准误差的数学公式如下：

$$s_e = \sqrt{\frac{\sum(y_i - \hat{y}_i)^2}{n - 2}}$$

其中 $y_i$ 是第 $i$ 个元素的实际值，$\hat{y}_i$ 是第 $i$ 个元素的预测值。估计标准误差与标准差非常相似，因为它们都衡量离散程度。标准差衡量围绕均值的离散程度，而估计标准误差衡量围绕回归线的离散程度。

Excel 的回归报告会报告*估计标准误差*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_388_1.png)

## 14.3 $\beta$ 的双尾 t-检验

我们感兴趣的一个统计推断是检验关于 $\beta$ 总体值的假设。我们想要检验 $x$ 和 $y$ 之间是否存在线性关系。如果它们相关，则 $\beta$ 不等于 0。原假设 ($H_0$) 和备择假设 ($H_1$) 将如下所示。

$$H_0: \beta = 0$$
$$H_1: \beta \neq 0$$

$b$ 的标准误如下：

$$s_b = \frac{s_e}{\sqrt{\sum (x_i - \bar{x})^2}}$$

其中 $s_e$ 是估计标准误差，$s_b$ 是 $b$ 的标准误。

我们将使用 $t$-分布来检验上述假设。$t$-检验统计量为：

$$t_{n-2} = \frac{b - \beta}{s_b}$$

在 $t$-检验统计量中，有 $n - 2$ 个自由度。

在第 13 章中，我们为汽油和原油数据集创建了以下回归线：$y = 0.0281x + 0.0309$。下面展示了检验斜率是否显著不等于零的计算过程。

Excel 表格截图，显示回归分析计算过程和结果。包含：
- 数据表（Period、WTI Crude Oil、NY Harbor Gasoline等列）
- 计算列（$x_i - \bar{x}$、$(x_i - \bar{x})^2$等）
- 统计摘要（回归统计）
- 系数表（系数、标准误差、t Stat、P-value）
- 手动计算单元格（J19 t统计量、J21 p值）
- 假设检验区域（拒绝域）
- 工作表标签“two-Tail t test”

单元格 J19 手动计算的 $t$ 统计量为 41.01。单元格 J21 计算的 $p$ 值为 $3.07224408348771E-29$，这基本等于零。由于 $t$ 统计量大于显著性水平 $\alpha$ 为 0.05 时的拒绝域 2.0369，我们拒绝斜率等于零的原假设。我们也可以拒绝原假设，因为 $p$ 值小于双尾 $\alpha$ 值 0.025。

范围 I3 到 M20 是对第 13 章所示统计报告的复制。

![](img/3d43132fc434376ae4bad2f2bc63ca59_390_0.png)

请注意，单元格 J19 中的手动 $t$ 统计量计算与单元格 L15 中的统计报告值一致。单元格 J20 中计算的 $p$ 值与单元格 M15 中的统计报告值一致。

## 14.4 $\alpha$ 的双尾 t-检验

我们也可以检验总体截距 $\alpha$ 是否显著不等于零。我们将使用 $t$ 统计量来检验 $\alpha$ 是否显著不等于零。$\alpha$ 的原假设和备择假设为：

-   $H_0: \alpha = 0$
-   $H_1: \alpha \neq 0$

$a$ 的标准误如下：

$$s_a = \sqrt{\frac{s_e^2 \sum_{i=1}^n x_i^2}{n \sum_{i=1}^n (x_i - \bar{x})^2}}$$

其中 $s_e$ 是估计标准误差，$s_a$ 是 $a$ 的标准误。

我们将使用 $t$-分布来检验上述假设。$t$-检验统计量为：

$$t_{n-2} = \frac{a - \alpha}{s_a}$$

在 $t$-检验统计量中，有 $n – 2$ 个自由度。

在第 13 章中，我们为汽油和原油数据集创建了以下回归线：$y = 0.0281x + 0.0309$。下面展示了检验 y 截距是否显著不等于零的计算过程。

![](img/3d43132fc434376ae4bad2f2bc63ca59_391_0.png)

单元格 N21 手动计算的 $t$ 统计量为 0.86117。单元格 J22 计算的 $p$ 值为 0.3955。由于 $t$ 统计量小于显著性水平 $\alpha$ 为 0.05 时的拒绝域 2.0369，我们不能拒绝 y 截距等于零的原假设。我们也不能拒绝原假设，因为 $p$ 值小于双尾 $\alpha$ 值 0.025。范围 M3 到 Q5 是对第 13 章所示统计报告的复制。

![](img/3d43132fc434376ae4bad2f2bc63ca59_391_1.png)

请注意，单元格 N21 中的手动 $t$ 统计量计算与单元格 P14 中的统计报告值一致。单元格 N22 中计算的 $p$ 值与单元格 O14 中的统计报告值一致。单元格 N17 中计算的估计标准误差与单元格 N9 中的统计报告值一致。

## 14.5 $\beta$ 的置信区间

另一种对总体参数进行推断的方法是创建置信区间。如果我们关注 95% 的置信区间，这意味着我们创建的置信区间中有 95% 将包含真实的总体参数。

$\beta$ 置信区间的公式为：

$$b - t_{\alpha/2}s_b \leq \beta \leq b + t_{\alpha/2}s_b$$

其中 $\beta$ 是总体斜率，$b$ 是样本斜率。单元格 E10 是 95% 下置信区间的手动计算值。单元格 E11 是 95% 上置信区间的手动计算值。范围 B15 到 H17 是 Excel 产生的回归报告。请注意，单元格 E10 与单元格 G17 一致，单元格 E11 与单元格 H17 一致。

![](img/3d43132fc434376ae4bad2f2bc63ca59_392_0.png)

根据上述计算，原油价格每上涨一美元，汽油价格预计上涨在 $0.02667$ 到 $0.0294$ 之间。

## 14.6 $F$ 检验

除了使用 $t$ 统计量来检验回归斜率是否显著不等于零外，我们还可以使用 $F$ 统计量来检验回归斜率是否显著不等于零。$F$ 检验的公式为：

$$F_{(1,n-2)} = \frac{\frac{\sum(y-\bar{y})^2}{1}}{\frac{\sum(y-\hat{y})^2}{n-2}} = \frac{MSR}{MSE}$$

![](img/3d43132fc434376ae4bad2f2bc63ca59_393_0.png)

单元格 M26 手动计算的 $F$ 值为 1682.15。单元格 M27 显示了在显著性水平 $\alpha$ 为 0.05 时的 $F$ 临界值 4.149。因为 $F$ 值 1682.15 大于临界值 4.149，我们拒绝原假设，并得出结论：原油确实有助于解释汽油价格。

请注意，单元格 M26 中的手动计算 $F$ 值与 Excel 回归报告中的单元格 P19 值一致。单元格 M28 中计算的 $p$ 值与 Excel 报告中的单元格 Q19 值一致。

## 14.7 $F$ 检验与 $t$ 检验之间的关系

$F$ 检验与 $t$ 检验之间存在关系。其数学关系为：

$$F = t^2$$

我们的 $t$ 值是 41.01397643631，我们的 $F$ 值是 1682.15。如果我们将 $t$ 值平方，得到：

$$t^2 = 41.01397643631^2 = 1682.15$$

![](img/3d43132fc434376ae4bad2f2bc63ca59_394_0.png)

## 14.8 市场模型

在金融学中，有一个模型称为市场模型。该模型表明，股票的收益率与市场的收益率呈线性关系。市场模型的方程为：

$$R = \alpha + \beta R_m + \varepsilon$$

其中 $R$ 是特定股票的收益率，$R_m$ 是市场的收益率。系数 $\beta$ 称为该股票的贝塔系数。该系数表示股票收益率对市场变动的敏感程度。通常使用标准普尔 500 指数作为市场的代理指标。贝塔值为 1 表示股票收益率与市场同步变动。贝塔值为 0 表示股票收益率不受市场影响。贝塔值为 2 表示股票收益率的敏感度是市场的两倍。负的贝塔值表示股票收益率的变动方向与市场相反。

## 14.9 Yahoo! Finance 贝塔筛选器

截至 2021 年 1 月 2 日，Yahoo! Finance 已经为美国的股票计算了 15,782 个贝塔值。

您可以访问网址 https://finance.yahoo.com/screener/new 来筛选具有特定贝塔值的股票。Yahoo! Finance 筛选器显示，只有两家大盘股公司的贝塔值大于 2。这两只大盘股分别是特斯拉公司 (Tesla, Inc.) 和超威半导体公司 (Advanced Micro Devices)。大盘股的市值大于 2000 亿美元。

Yahoo! Finance 筛选器显示，只有四家大盘股公司的贝塔值小于 -0.2。这四家公司如下所示。

大盘股的市值大于 100 亿美元。中盘股的市值在 20 亿到 100 亿美元之间。小盘股的市值在 3 亿到 20 亿美元之间。

## 14.10 来自 Yahoo! Finance 的历史月度数据

以下是获取苹果公司 (Apple Inc.) 从 2014 年 10 月到 2021 年 1 月的月度价格数据的 Yahoo! Finance 网址：
https://finance.yahoo.com/quote/AAPL/history?period1=1413244800&period2=1609804800&interval=1mo&filter=history&frequency=1mo&includeAdjustedClose=true以下是处理后的最终文本：

以下是从 2014 年 10 月到 2021 年 1 月的沃尔玛月度定价数据的 URL，https://finance.yahoo.com/quote/WMT/history?period1=1413244800&period2=1609804800&interval=1mo&filter=history&frequency=1mo&includeAdjustedClose=true。

苹果公司和沃尔玛 URL 之间的唯一区别是 URL 中的代码符号。

URL 中 "period1" 和 "period2" 之后的数字是纪元时间。网址 https://www.maketechasier.com/what-is-epoch-time/ 对纪元时间有更详细的讨论。

您可以使用网址 https://www.epochconverter.com/ 将纪元时间转换为常规时间。纪元时间 1413244800 对应的是 10 月 13 日星期一晚上 8 点。

![](img/3d43132fc434376ae4bad2f2bc63ca59_395_0.png)

纪元时间 1609804800 对应的是 2021 年 1 月 4 日星期一。

![](img/3d43132fc434376ae4bad2f2bc63ca59_395_1.png)

以下显示的是雅虎财经的网页，对应 URL：https://finance.yahoo.com/quote/AAPL/history?period1=1413244800&period2=1609804800&interval=1mo&filter=history&frequency=1mo&includeAdjustedClose=true。

该网页有一个下载链接。如果右键单击该链接，您可以获得以“CSV”文件形式检索苹果公司数据的 URL。

苹果公司从 2014 年 10 月到 2021 年 1 月的月度数据下载 URL 是，https://query1.finance.yahoo.com/v7/finance/download/AAPL?period1=1413244800&period2=1609804800&interval=1mo&events=history&includeAdjustedClose=true。

## 14.10.1 Excel 的文本导入向导

您可以通过“打开”URL 在 Excel 中检索苹果公司的月度定价数据。

![](img/3d43132fc434376ae4bad2f2bc63ca59_395_2.png)

单击*打开*按钮后，*文本导入向导*的第 1 步将显示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_396_0.png)

单击*我的数据具有标题*复选框，然后按*下一步*按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_396_1.png)

在第 2 步中，将分隔符设为*逗号*，然后按*下一步*按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_396_2.png)

在第 3 步中，单击*完成*按钮。Excel 将把苹果公司的月度定价数据放在工作表上。

![](img/3d43132fc434376ae4bad2f2bc63ca59_397_0.png)

## 14.11 Excel 中苹果公司的市场模型

雅虎财经报告了大多数股票的 5 年 Beta 值。网页 https://finance.yahoo.com/quote/aapl 报告称，苹果公司截至 2021 年 1 月 21 日的 5 年 Beta 值为 1.28。

要创建苹果公司的市场模型，我们需要苹果公司的定价数据和标普 500 的定价数据。我们将像雅虎财经一样使用 60 个月的时间段。我们将从雅虎财经获取 61 个月的定价数据来计算 61 个收益率。回归分析这 61 个收益率具有 60 个自由度。

以下是从雅虎财经获取 62 个月标普 500 定价数据的 URL。请注意，标普 500 的代码是 ^GSPC。https://query1.finance.yahoo.com/v7/finance/download/^GSPC?period1=1446681600&period2=1609804800&interval=1mo&events=history&includeAdjustedClose=true。

以下是从雅虎财经获取 62 个月苹果公司数据的 URL，https://query1.finance.yahoo.com/v7/finance/download/AAPL?period1=1446681600&period2=1609804800&interval=1mo&events=history&includeAdjustedClose=true。

下面的工作簿显示了苹果公司市场模型的回归报告。

![](img/3d43132fc434376ae4bad2f2bc63ca59_398_0.png)

从雅虎财经检索了苹果公司和标普 500 的 62 个月价格数据。网址 https://finance.yahoo.com/quote/AAPL/history 是苹果公司历史数据的来源。网址 https://finance.yahoo.com/quote/^GSPC/history 是标普 500 历史数据的来源。使用这 62 个月的数据计算了 61 个月度收益率。苹果公司的月度收益率显示在单元格 F6 至 F66 中。标普 500 的月度收益率显示在单元格 D6 至 D66 中。

回归模型计算出苹果公司的 Beta 值为 1.265。市场模型的 Beta 值显示在单元格 I22 中。雅虎财经报告称，苹果公司截至 2021 年 1 月 21 日的 Beta 值为 1.28。雅虎财经的 Beta 值显示在单元格 V40 中。我们对此的解释是，标普 500 收益率每增加 1%，苹果公司收益率的平均增幅为 1.28%。

回归报告中的单元格 I9 显示决定系数为 0.4194；这意味着苹果公司收益率 41.94% 的变动可以由标普 500 收益率的变动来解释。

### 14.11.1 数据分析和回归报告

使用了 Excel 的*数据分析*功能来创建市场模型回归报告。*数据分析*工具是*数据*选项卡的一部分。

![](img/3d43132fc434376ae4bad2f2bc63ca59_398_1.png)

下图显示了*数据分析*工具中的*回归*屏幕。

![](img/3d43132fc434376ae4bad2f2bc63ca59_399_0.png)

摘要回归输出显示在单元格 H5:N22 中。苹果公司的收益率是“Y 值输入区域”。标普 500 的收益率是 X 值输入区域。

残差输出报告从单元格 H26 开始。残差输出报告显示每个收益率的预测值和残差值。残差值是模型的预测值与实际值之间的差异。残差输出还显示了标准残差值。标准残差值表示一个收益率偏离其均值多少个标准差。

回归报告还生成了一个图表，显示苹果公司的实际收益率和苹果公司收益率的预测值。该图表位于单元格 M23。

### 14.11.2 雅虎财经 Beta 和 Power Query

单元格 V40 显示了雅虎财经报告的苹果公司 Beta 值 1.28。

![](img/3d43132fc434376ae4bad2f2bc63ca59_400_0.png)

单元格区域 U38:V36 是下面显示的红色部分，来自 URL https://finance.yahoo.com/quote/AAPL。Excel 使用 Power Query *TickerSummary2* 检索了此雅虎财经摘要部分。以下是返回雅虎财经摘要部分的 Power Query 代码。Power Query 代码存储在*主页*选项卡中的*高级编辑器*菜单中。

![](img/3d43132fc434376ae4bad2f2bc63ca59_400_1.png)

Power Query 代码使用区域名称“MarketModel.Ticker”来知道要检索哪个代码的摘要。单元格 V6 具有区域名称“MarketModel.Ticker”。

### 14.11.3 雅虎财经代码历史数据

![](img/3d43132fc434376ae4bad2f2bc63ca59_401_1.png)

工作表“Ticker”包含月度历史定价代码数据。“Ticker”工作表使用 Power Query *TickerHistoricalCSV* 从雅虎财经检索此历史代码数据。以下是从雅虎财经检索历史代码数据的 Power Query 代码。

```
let
    _ticker = Excel.CurrentWorkbook(){[Name="Ticker.Ticker"]}[Content]{0}[Column1],
    _epochStart = Excel.CurrentWorkbook(){[Name="Ticker.EpochStart"]}[Content]{0}[Column1],
    _epochEnd = Excel.CurrentWorkbook(){[Name="Ticker.EpochEnd"]}[Content]{0}[Column1],
    _interval = Excel.CurrentWorkbook(){[Name="Ticker.Interval"]}[Content]{0}[Column1],
    Source = Csv.Document(Content=Web.Contents("https://query1.finance.yahoo.com/v7/finance/download/" & _ticker & "?period1=" & _epochStart & "&period2=" & _epochEnd & "&interval=" & _interval & "&events=history&includeAdjustedClose=true"),[Delimiter=",", Columns=7, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromotedHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Date", type date}, {"Open", type number}, {"High", type number}, {"Low", type number}, {"Close", type number}, {"Adj Close", type number}, {"Volume", Int64.Type}}),
    #"Added Index" = Table.AddIndexColumn(#"Changed Type", "Index", 0, 1, Int64.Type),
    #"Sorted Rows" = Table.Sort(#"Added Index",{{"Date", Order.Descending}}),
    #"Removed Columns" = Table.RemoveColumns(#"Sorted Rows",{"Index"})
in
    #"Removed Columns"
```

Power Query 代码使用以下 URL 检索代码的月度价格，https://query1.finance.yahoo.com/v7/finance/download/AAPL?period1=1446681600&period2=1609804800&interval=1mo&events=history&includeAdjustedClose=true。

## 14.11.4 雅虎财经 S&P500 历史数据

![](img/3d43132fc434376ae4bad2f2bc63ca59_402_0.png)

工作表“SP500”包含 S&P500 的月度历史价格。该“SP500”工作表使用 Power Query `SP500HistoricalCSV` 从雅虎财经检索此历史 S&P500 数据。以下是用于从雅虎财经检索历史股票代码数据的 Power Query 代码。

```
powerquery
SP500HistoricalCSV
let
    Ticker = Excel.CurrentWorkbook(){[Name="SP500.Ticker"]}[Content][Column1],
    StartDate = Excel.CurrentWorkbook(){[Name="SP500.StartDate"]}[Content][Column1],
    EndDate = Excel.CurrentWorkbook(){[Name="SP500.EndDate"]}[Content][Column1],
    EpochStart = Duration.From(Duration.From("1899-12-30") + StartDate - #duration(1,0,0,0)),
    EpochEnd = Duration.From(Duration.From("1899-12-30") + EndDate - #duration(1,0,0,0)),
    Source = Csv.Document(Web.Contents("https://query1.finance.yahoo.com/v7/finance/download/" & Ticker & "?period1=" & EpochStart & "&period2=" & EpochEnd & "&interval=1mo&events=history&includeAdjustedClose=true"), [Delimiter=",", Columns=7, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    ChangedType = Table.TransformColumnTypes(PromotedHeaders,{{"Date", type date}, {"Open", type number}, {"High", type number}, {"Low", type number}, {"Close", type number}, {"Adj Close", type number}, {"Volume", Int64.Type}}),
    SortedRows = Table.Sort(ChangedType,{{"Date", Order.Descending}}),
    AddedIndex = Table.AddIndexColumn(SortedRows, "Index", 1, 1, Int64.Type)
in
    AddedIndex
```

该 Power Query 代码使用了以下 URL 来检索 S&P500 的月度价格：https://query1.finance.yahoo.com/v7/finance/download/^GSPC?period1=1446681600&period2=1609804800&interval=1mo&events=history&includeAdjustedClose=true。

## 14.11.5 计算回报率

苹果公司和 S&P 500 的回报率计算分别显示在 D 列和 F 列。

### 14.11.5.1 动态数组

要计算苹果公司的回报率，首先从 Ticker 工作表中检索收盘数据。使用公式 `= OFFSET(Ticker_Historical[Adj Close],,62,1)` 并将其放入单元格 b6。此公式从 Ticker 工作表中提取“Adj Close”列，并将数据放置到单元格 b6 到 b67。该区域被高亮显示，表明回报数据是一个动态数组。单元格 b6 中的公式还会在单元格 b7 到 b67 中放置该公式的副本。动态数组公式中第一个单元格的公式字体为粗体。

![](img/3d43132fc434376ae4bad2f2bc63ca59_403_0.png)

数组公式中其他单元格公式的字体均为浅灰色。

![](img/3d43132fc434376ae4bad2f2bc63ca59_403_1.png)

下表显示了计算 2021 年 1 月月度回报率的公式。

|    |    | AAPL AdjClose | SP500 AdjClose | SP500 Return | Date       | AAPL Return |
|----|----|---------------|----------------|--------------|------------|-------------|
| 6  | 1  | 132.03        | 3851.85        | 2.55%        | Jan-01-2021 | /B7          |
| 7  | 2  | 132.69        | 3756.070068    | 3.71%        | Dec-01-2020 | 11.65%       |
| 8  | 3  | 118.64        | 3621.629883    | 10.75%       | Nov-01-2020 | 9.36%        |
| 23 | 18 | 51.39         | 2928.459961    | -1.81%       | Aug-01-2019 | -2.74%       |
| 24 | 19 | 52.64         | 2980.389893    | 0.61%        | Jul-01-2019 | 7.64%        |
| 25 | 20 | 49.47         | 2941.76001     | 6.89%        | Jun-01-2019 | 13.49%       |
| 26 | 21 | 42.93         | 2752.060059    | -6.58%       | May-01-2019 | -12.76%      |
| 27 | 22 | 49.21         | 2945.830078    | 3.93%        | Apr-01-2019 | 5.64%        |
| 37 | 32 | 44.89         | 2718.370117    | 0.48%        | Jun-01-2018 | -0.56%       |
| 47 | 42 | 39.16         | 2471.649902    | 0.05%        | Aug-01-2017 | 10.27%       |
| 48 | 43 | 35.51         | 2470.300049    | 1.93%        | Jul-01-2017 | 3.27%        |
| 64 | 59 | 25.48         | 2059.73999     | 6.60%        | Mar-01-2016 | 13.33%       |
| 65 | 60 | 24.40         | 1940.460083    | -0.41%       | Feb-01-2016 | -0.67%       |
| 66 | 61 | 22.55         | 1940.23999     | -5.07%       | Jan-01-2016 | -7.32%       |
| 67 | 62 | 24.38         | 2043.939941    |              | Dec-01-2015 |              |

计算 S&P 500 回报率的步骤与计算苹果公司回报率相同。

## 14.11.6 日期、时间和纪元时间

Excel 中的日期实际上是以数字形式保存的。例如，将日期 2021 年 1 月 17 日格式化为 Excel 中的数字，将显示数字 44213。

![](img/3d43132fc434376ae4bad2f2bc63ca59_404_0.png)

数字 44214 将代表 2021 年 1 月 18 日。

![](img/3d43132fc434376ae4bad2f2bc63ca59_405_0.png)

在 Excel 中，数值 1 被视为 1900 年 1 月 1 日。1900 年 1 月 1 日在 Excel 中被视为纪元时间，因为它是 Excel 中时间的起点。

![](img/3d43132fc434376ae4bad2f2bc63ca59_405_1.png)

不同的系统有不同的纪元时间。对于 Mac，纪元时间是 1904 年 1 月 1 日。对于 Microsoft Windows，纪元时间是 1601 年 1 月 1 日。对于 Unix，纪元时间是 1970 年 1 月 1 日。互联网上的大多数数据提供商使用 Unix 纪元时间。雅虎财经使用纪元时间。

世界上有许多时区。世界各地的许多人都对同一数据集感兴趣。在报告数据集的时间时，需要使用一个锚定时区。锚定时区是格林威治标准时间（GMT）。伦敦位于 GMT 时区。锚定在 GMT 时区的 Unix 纪元时间也称为 Unix 时间。

### 14.11.6.1 纪元 Unix 时间

雅虎财经在其 URL 中使用纪元 Unix 时间来表示时间。例如，URL https://finance.yahoo.com/quote/AAPL/history?period1=1610582400&period2=161068800&interval=1d&filter=history&frequency=1d&includeAdjustedClose=true 将显示 2021 年 1 月 14 日的历史价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_406_0.png)

数字 1610582400 是格林威治标准时间 2021 年 1 月 14 日上午 12:00:00，但却是美国东部标准时间 2021 年 1 月 13 日晚上 7 点。使用 URL https://www.epochconverter.com/ 将纪元时间转换为常规时间。

![](img/3d43132fc434376ae4bad2f2bc63ca59_406_1.png)

数字 161066800 是格林威治标准时间 2021 年 1 月 15 日上午 12:00:00，但却是美国东部标准时间 2021 年 1 月 14 日晚上 7 点。

### 14.11.6.2 纽约时间和 UTC 偏移量

UTC 代表协调世界时，是另一个经常使用的时间缩写。虽然 UTC 时间和 GMT 时间之间存在技术差异，但出于所有实际目的，它们被视为相同的时间。许多应用程序以 UTC 时间报告。访问 URL https://www.timeanddate.com/time/gmt-utc-time.html 了解 UTC 时间和 GMT 时间之间的差异。

在标准时间期间，我们需要从 UTC 时间减去 5 小时才能得到纽约时间。在夏令时期间，我们需要从 UTC 时间减去 4 小时才能得到纽约时间。大多数人不记得夏令时是什么时候或标准时间是什么时候，而且对大多数人来说，如何创建一个公式来确定是夏令时还是标准时间也很令人困惑。

对于任何时间，网站 [http://worldtimeapi.org/timezone/America/New_York](http://worldtimeapi.org/timezone/America/New_York) 提供纽约市的具体时间信息。

![](img/3d43132fc434376ae4bad2f2bc63ca59_407_0.png)

该网站提供的一项信息是从 UTC 时间到纽约市时间的 UTC 偏移量。该网站还提供 API [http://worldtimeapi.org/api/timezone/America/New_York.txt](http://worldtimeapi.org/api/timezone/America/New_York.txt)，该 API 也提供相同的信息。

![](img/3d43132fc434376ae4bad2f2bc63ca59_408_0.png)

工作表“Ticker”包含纽约市 UTC 偏移量信息。“Ticker”工作表使用 Power Query *TickerNewYorkUTCOffset* 从世界时间 API 检索纽约市时间信息。

![](img/img/3d43132fc434376ae4bad2f2bc63ca59_408_1.png)

以下是从世界时间 API 检索纽约市时间信息的 Power Query 代码。

```
let
    Source = Csv.Document(Web.Contents("http://worldtimeapi.org/api/timezone/America/New_York.txt"),2,"",ExtraValues.Ignore,65001),
    #"Changed Type" = Table.TransformColumnTypes(Source,{{"Column1", type text}, {"Column2", type text}}),
    #"Renamed Columns" = Table.RenameColumns(#"Changed Type",{{"Column1", "Name"}, {"Column2", "Value"}}),
    #"Filtered Rows" = Table.SelectRows(#"Renamed Columns", each ([Name] = "timezone:" or [Name] = "utc_offset:" or [Name] = "week_number:"))
in
    #"Filtered Rows"
```

## 14.11.7 历纪元时间的相互转换

## 14.11.7.1 转换为历纪元时间

下图展示了将“开始日期”和“结束日期”转换为历纪元时间的公式。

![](img/3d43132fc434376ae4bad2f2bc63ca59_409_0.png)

要将2021年1月5日转换为历纪元时间，应先将该日期减去1970年1月1日，然后将结果乘以86,400。由此可得历纪元时间为1609804800。单元格N7显示了将日期2021年1月5日转换为历纪元时间的Excel公式。

## 14.11.7.2 从历纪元时间转换

![](img/3d43132fc434376ae4bad2f2bc63ca59_409_1.png)

上图显示，在历纪元时间1611262802时，苹果公司电脑的价格为136.87。要将此历纪元时间转换为常规时间，应从1970年1月1日开始除以86,400，得到结果。得到的日期和时间是2021年1月21日晚上9:00:02。此日期和时间是格林威治标准时间。要获得纽约时间，需要在标准时间下减去5小时，在夏令时下减去4小时。单元格O16指明了获取纽约时间需要调整的内容。单元格O16的数据来源是http://worldtimeapi.org/api/timezone/America/New_York.txt。单元格N23显示了将历纪元时间转换为常规时间（即格林威治标准时间）的Excel公式。单元格N24显示了如何将格林威治标准时间转换为纽约时间的Excel公式。

| 标签 | 值 |
| :--- | :--- |
| 输入 | 值 |
| 股票代码 | AAPL |
| 开始日期 | 2021年11月5日 |
| 结束日期 | 2021年1月5日 |
| 历纪元开始时间 | 144681600 |
| 历纪元结束时间 | 1609804800 |

| 标签 | 值 |
| :--- | :--- |
| quoteType | EQUITY |
| regularMarketTime | 1611262802 |
| regularMarketPrice | 136.87 |
| fullExchangeName | NasdaqGS |
| shortName | Apple Inc. |
| exchangeTimezoneName | America/New_York |
| symbol | AAPL |

| 名称 | 值 |
| :--- | :--- |
| timezone | America/New_York |
| utc_offset | -05:00 |
| week_number | 3 |

## 14.11.8 其他Power Query

![](img/3d43132fc434376ae4bad2f2bc63ca59_410_0.png)

该市场模型Excel工作簿包含八个Power Query。除了检索历史股票代码数据外，还有检索关于股票代码其他信息的Power Query。我们已经看过了八个Power Query中的四个。在本节中，我们将研究另外四个查询。

## 14.11.8.1 TickerSummary1（股票摘要1）

![](img/3d43132fc434376ae4bad2f2bc63ca59_410_1.png)

单元格U28:V36是下面来自URL https://finance.yahoo.com/quote/AAPL的绿色部分。

以下是 *TickerSummary1* Power Query M代码。

## 14.11 苹果公司的Excel市场模型

![](img/3d43132fc434376ae4bad2f2bc63ca59_411_0.png)

## 14.11.8.2 TickerDescription（股票描述）

![](img/3d43132fc434376ae4bad2f2bc63ca59_411_1.png)

*TickerDescription* Power Query返回股票代码的证券类型、该股票代码最后一个可用价格的日期和时间、交易该股票代码的交易所、交易时区以及股票代码的名称。以下是 *TickerDescription* Power Query M代码。

![](img/3d43132fc434376ae4bad2f2bc63ca59_411_2.png)

## 14.11.8.3 SP500Description（标普500描述）

![](img/3d43132fc434376ae4bad2f2bc63ca59_412_0.png)

*SP500Description* Power Query返回标普500指数的证券类型、标普500指数最后一个可用价格的日期和时间、发布标普500指数价格的交易所、交易所时区以及股票代码的名称。以下是 *TickerDescription* Power Query M代码。

```
let
    ticker = Excel.CurrentWorkbook(){[Name="SP500_Ticker"]}[Content]{0}[Column1],
    Source = Json.Document(Web.Contents("https://query1.finance.yahoo.com/v7/finance/quote?symbols=" & ticker)),
    quoteResponse = Source[quoteResponse],
    result = quoteResponse[results],
    ResultList = result{0},
    #"Converted to Table FullList" = Record.ToTable(ResultList),
    #"Filtered Rows" = Table.SelectRows(#"Converted to Table FullList", each ([Name] = "exchange" or [Name] = "exchangeTimezoneName" or [Name] = "quoteType" or [Name] = "region" or [Name] = "regularMarketPrice" or [Name] = "regularMarketTime" or [Name] = "shortName" or [Name] = "symbol"))
in
    #"Filtered Rows"
```

## 14.11.8.4 Sectors and Industry（行业与产业）

![](img/3d43132fc434376ae4bad2f2bc63ca59_413_0.png)

*TickerSectorIndustry* Power Query返回股票代码的行业和产业。
以下是 *TickerSectorIndustry* Power Query M代码。

```
let
    ticker = Excel.CurrentWorkbook(){[Name="Ticker.Ticker"]}[Content]{0}[Column1],
    Source = Json.Document(Web.Contents("https://query1.finance.yahoo.com/v8/finance/quoteSummary/" & ticker & "?modules=summaryProfile")),
    quoteSummary = Source[quoteSummary],
    result = quoteSummary[result],
    result1 = result{0},
    summaryProfile = result1[summaryProfile],
    #"Converted to Table" = Record.ToTable(summaryProfile),
    #"Filtered Rows" = Table.SelectRows(#"Converted to Table", each ([Name] = "industry" or [Name] = "longBusinessSummary" or [Name] = "sector")),
    #"Added Conditional Column" = Table.AddColumn(#"Filtered Rows", "SortOrder", each if [Name] = "sector" then 1 else if [Name] = "industry" then 2 else if [Name] = "longBusinessSummary" then 3 else null),
    #"Sorted Rows" = Table.Sort(#"Added Conditional Column",{{"SortOrder", Order.Ascending}}),
    #"Removed Columns" = Table.RemoveColumns(#"Sorted Rows",{ "SortOrder"}),
    #"Replaced Value" = Table.ReplaceValue(#"Removed Columns","longBusinessSummary","Summary",Replacer.ReplaceText,{"Name"})
in
    #"Replaced Value"
```

## 14.12 高乐氏公司的Excel市场模型

网页 https://finance.yahoo.com/quote/clx 报告称，高乐氏公司于2021年1月2日的5年贝塔系数为0.2。

#### 14.12.1 回归报告

以下是来自雅虎财经的62个月标普500指数定价数据的URL。请注意，标普500指数的代码是^GSPC， https://query1.finance.yahoo.com/v7/finance/download/^GSPC?period1=1446681600&period2=1609804800&interval=1mo&events=history&includeAdjustedClose=true。

以下是来自雅虎财经的62个月高乐氏公司定价数据的URL， https://query1.finance.yahoo.com/v7/finance/download/CLX?period1=1446681600&period2=1609804800&interval=1mo&events=history&includeAdjustedClose=true。

以下工作簿显示了高乐氏公司的市场模型回归报告。

![](img/3d43132fc434376ae4bad2f2bc63ca59_414_0.png)

### 14.12.2 雅虎财经贝塔系数与市场模型

单元格V40显示了雅虎财经报告的0.20贝塔值。

![](img/3d43132fc434376ae4bad2f2bc63ca59_414_1.png)

单元格U38:V36是下面来自URL https://finance.yahoo.com/quote/clx的红色部分。

市场模型计算出高乐氏公司的贝塔值为0.1846463。

![](img/3d43132fc434376ae4bad2f2bc63ca59_415_0.png)

我们将其解释为：标普500指数回报率每增加1%，高乐氏公司的平均回报率增加0.18%。

回归报告的单元格I9显示决定系数为0.021。这意味着高乐氏公司回报率变异的2.1%可由标普500指数回报率的变异解释。

#### 14.12.3 行业与产业

雅虎财经报告称，高乐氏公司属于 *消费防御* 行业和 *家庭与个人用品* 产业。

![](img/3d43132fc434376ae4bad2f2bc63ca59_415_1.png)

URL https://query1.finance.yahoo.com/v10/finance/quoteSummary/CLX?modules=summaryProfile 是用于获取股票代码行业和产业的雅虎财经API。

## 14.13 Python中的市场模型

本节展示了Python中的市场模型。

```
#Date: Apr-04-2021
import pandas as pd
import time
import datetime as dt
```

```
def Usr_input():
    previousday = dt.date.today()-dt.timedelta(days=1)# get the date of previous day
    Default_end = previousday.strftime("%Y-%m-%d")
    years_ago = dt.date.today()-dt.timedelta(days=(5 * 365) + 60)
    Default_start = years_ago.strftime("%Y-%m-%d")
    Ticker = input('Please enter ticker(Default = JNJ)-->') or 'JNJ'
    Start = input('Enter start date( ' + 'Default = 5 Years ago, ' + Default_start + ')-->') or str(Default_start)
    End = input('Enter end date(Default = Yesterday, ' + Default_end + ')-->') or str(Default_end)
    Start = int(time.mktime(time.strptime(Start, "%Y-%m-%d")))
    End = int(time.mktime(time.strptime(End, "%Y-%m-%d")))
    T_interval = input('Enter date interval(1d,1wk,1mo Default = 1mo)-->') or '1mo'
    return Ticker, Start, End, T_interval
```

```
query = """https://query1.finance.yahoo.com/v7/finance/download/{stock}?period1={start}&period2={end}&interval={T}&events=history&includeAdjustedClose=true"""
def calculate_ret(stock_a,stock_M,start,end_t,T_interval):
    Stock_price_a = pd.read_csv(query.format(stock=stock_a, start=start, end=end_t, T=T_interval), index_col=0)['Adj Close'].dropna()
    Ret_a = Stock_price_a.pct_change()[1:]
    Stock_price_M = pd.read_csv(query.format(stock=stock_M, start=start, end=end_t, T=T_interval), index_col=0)['Adj Close'].dropna()
    Ret_M = Stock_price_M.pct_change()[1:]
    Ret = pd.DataFrame([Ret_a,Ret_M])
    Ret = Ret.T
    Ret.columns = [stock_a,'SNP']
    return Ret
```

```
t, s, e, T = Usr_input()
returns = calculate_ret(t, '^GSPC', s, e, T)
market_return = returns['SNP']
```

Please enter ticker(Default = JNJ)-->AAPL
Enter start date(Default = 5 Years ago, 2016-02-05)-->2015-11-05
Enter end date(Default = Yesterday, 2021-04-03)-->2021-01-05
Enter date interval(1d,1wk,1mo Default = 1mo)-->1mo

```
import statsmodels.api as sm

X = sm.add_constant(market_return)
model = sm.OLS(returns[t], X).fit()
print(model.summary())
```

```
/usr/local/lib/python3.7/dist-packages/statsmodels/tools/_testing.py:19: FutureWarning: pandas.util.testing is deprecated
  import pandas.util.testing as tm
                            OLS Regression Results                            
==============================================================================
Dep. Variable:                   AAPL   R-squared:                       0.423
Model:                            OLS   Adj. R-squared:                  0.414
Method:                 Least Squares   F-statistic:                     43.30
Date:                Sun, 04 Apr 2021   Prob (F-statistic):           1.38e-08
Time:                        18:06:59   Log-Likelihood:                 80.223
No. Observations:                  61   AIC:                            -156.4
Df Residuals:                      59   BIC:                            -152.2
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          0.0179      0.009      2.049      0.045       0.000       0.035
SNP            1.2831      0.195      6.581      0.000       0.893       1.673
==============================================================================
Omnibus:                        8.030   Durbin-Watson:                   2.353
Prob(Omnibus):                  0.018   Jarque-Bera (JB):                7.990
Skew:                          -0.628   Prob(JB):                       0.0184
Kurtosis:                       4.252   Cond. No.                         23.1
==============================================================================
```## 方差分析测试

```python
from statsmodels.formula.api import ols
from statsmodels.stats.anova import anova_lm

tmp = ols(t + ' ~ SNP', returns).fit()
anova_table = anova_lm(tmp)
print(anova_table)
```

```
df  sum_sq  mean_sq       F    PR(>F)
SNP     1.0  0.186636  0.186636  42.321983  1.847943e-08
Residual   59.0  0.260185  0.004410        NaN        NaN
```

## 绘制结果

```python
import matplotlib.pyplot as plt
import matplotlib.ticker as mtick
import numpy as np

plt.figure(figsize=(14,7))
plt.gca().yaxis.set_major_formatter(mtick.PercentFormatter())
plt.gca().xaxis.set_major_formatter(mtick.PercentFormatter())
(a,b) = model.params
R_sq = model.rsquared
predict = a+np.multiply(market_return,b)
plt.scatter(market_return*100,predict*100)
plt.scatter(market_return*100,returns[t]*100)
plt.text(7, 6, 'Y={:.4f}+{:.4f}*X'.format(a,b), fontsize=12)
plt.text(7, 4, f'$R^2$ = {R_sq:.4f}', fontsize=12)
plt.suptitle(' Market model' ,fontsize=20)
plt.grid(True)
plt.xlabel('S&P 500 index',fontweight='bold')
plt.ylabel(t,fontweight='bold')
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_417_0.png)

Text(0, 0.5, 'AAPL')

| 日期 | AAPL | SNP |
|------|------|-----|
| 2016-01-01 | -0.075242 | -0.050735 |
| 2016-02-01 | -0.006678 | -0.004128 |
| 2016-03-01 | 0.133327 | 0.065991 |
| 2016-04-01 | -0.139921 | 0.002699 |
| 2016-05-01 | 0.065287 | 0.015325 |
| ... | ... | ... |
| 2020-09-01 | -0.100908 | -0.039228 |
| 2020-10-01 | -0.060012 | -0.027666 |
| 2020-11-01 | 0.093606 | 0.107546 |
| 2020-12-01 | 0.116497 | 0.037121 |
| 2021-01-01 | 0.077097 | 0.026435 |
| ... | ... | ... |
| (61 行 × 2 列) |  |  |

## 14.14 小结

在本章中，我们扩展了回归分析的应用。我们确定了β系数是否显著不等于零。我们通过检验b系数的计算p值是否小于我们关注的α值来进行此项检验。我们计算了β的置信区间。我们找到了给定数据集的回归直线。我们使用回归直线进行了预测，并找到了这些预测的置信区间。

## 参考文献

- Anderson, David R., and Sweeney, Dennis J., and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With Vba.” Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. “Python for Professionals: Learning Python as a Second Language.” BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.” O’Reilly Media, 2017.

## 15 多元线性回归

### 15.1 介绍

在前两章中，我们研究了两个变量之间的关系。在本章中，我们将探讨使用回归分析来研究三个或更多变量之间的关系。

当我们利用回归分析研究两个变量的关系时，一个变量解释了另一个我们感兴趣的变量。现在我们将有两个或更多变量来解释这个感兴趣的变量。进行解释的变量称为**自变量**。被解释的变量称为**因变量**。回归方程的数学公式如下所示：

$y = a + b_1x_1 + b_2x_2 + b_3x_3 + \dots + b_nx_n$

$x$ 代表自变量。$y$ 代表因变量。$b$ 是自变量的系数。

包含一个以上自变量的回归称为多元线性回归。我们将看到，在简单线性回归中进行的许多分析和检验都可以推广到多元线性回归。

假设我们相信受教育年限和工作经验年限可以解释年薪总额。为了检验这一点，我们有以下数据：

| y | x1 | x2 |
|---|---|---|
| 年薪（千） | 受教育年限 | 工作经验年限 |
| 15 | 5 | 7 |
| 17 | 10 | 5 |
| 26 | 9 | 14 |
| 24 | 13 | 8 |
| 27 | 15 | 6 |

为了验证我们的假设，我们将使用 Excel 对上述数据进行回归分析。

![](img/3d43132fc434376ae4bad2f2bc63ca59_420_0.png)

## 摘要输出

![](img/3d43132fc434376ae4bad2f2bc63ca59_420_1.png)

## 残差输出

此 Excel 输出显示回归方程为

> Salary = .98 + 1.238 Years Education + .992 Years Work

这个给出了年薪与受教育年限、工作经验年限之间关系的方程表明，受教育年限每增加一年，年薪将增加 $1.238。它还表明，工作经验每增加一年，年薪将增加 $0.992。

本章分为以下几个部分。第 15.2 节讨论 R 平方，第 15.3 节讨论 F 检验，第 15.4 节讨论 β 的置信区间。第 15.5 节我们讨论 t 检验，第 15.6 节我们分析每股价格的决定因素。第 15.7 节讨论 Power Query 资源问题。第 15.8 节讨论 Excel 365 和 OneDrive。在第 15.9 节，我们使用 R 进行预测，在第 15.10 节我们对本章进行总结。

## 15.2 R 平方

为了查看自变量（教育水平和经验）在多大程度上解释了因变量（薪资）的方差（如上一节所示），我们应该查看 R 平方。Excel 输出的以下部分显示，自变量解释了因变量变异的 95.13%。

| | |
|---|---|
| 摘要输出 | |
| 回归统计 | |
| 多重 R | 0.97532178 |
| R 平方 | 0.951252575 |
| 调整后的 R 平方 | 0.90250515 |
| 标准误差 | 1.701645392 |
| 观测值 | 5 |

R 平方也可以使用以下部分的 Excel 输出来计算：

| 方差分析 | 自由度 | 平方和 | 均方 | F | 显著性 F |
|---|---|---|---|---|---|
| 回归 | 2 | 113.0088059 | 56.50440296 | 19.5139041 | 0.048747425 |
| 残差 | 2 | 5.791194082 | 2.895597041 | | |
| 总计 | 4 | 118.8 | | | |

```
R-square = 113.009 / 118.8 = 0.951
```

R 平方的维恩图将如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_421_0.png)

## 15.3 F 检验

在多元回归中，我们经常使用样本数据进行回归分析，而非总体数据。因此，我们感兴趣的是知道所有真实的总体回归斜率系数是否都等于零。为了检验这一点，我们将使用 F 检验。F 统计量如下所示：

$$F_{k,n-k-1} = \frac{\sum_{i=1}^{n} (\hat{y}_i - \bar{y})^2 / k}{\sum_{i=1}^{n} (y_i - \hat{y}_i)^2 / (n-k-1)}$$

假设将是：

$$H_0: \beta_1 = \beta_2 = 0,$$
$$H_1: \text{至少有一个} \beta_1 \text{ 或 } \beta_2 \text{ 不等于零},$$

其中 $\beta_1$ 和 $\beta_2$ 是总体回归参数。

下面给出了我们需要用于 F 检验的回归分析部分的复现（来自第 15.1 节）：

| | 自由度 | 平方和 | 均方 | F | 显著性 F |
|---|---|---|---|---|---|
| 回归 | 2 | 113.0088059 | 56.50440296 | 19.5139041 | 0.048747425 |
| 残差 | 2 | 5.791194082 | 2.895597041 | | |
| 总计 | 4 | 118.8 | | | |

如果我们在 α 水平 0.05 下检验假设，有两种方法可以判断我们是否能够拒绝或接受原假设。检验原假设的第一种方法是找到对应于显著性水平 α = 0.05 的临界值。在 Excel 中，我们可以使用 `F.INV.RT` 函数来找到这个值，如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_422_0.png)

Excel 函数显示 α 值为 0.05 对应的 F 值为 19。第一个参数“0.05”是与 F 累积分布相关的概率。第二个参数“2”表示 F 检验的第一个自由度。此自由度等于自变量的数量。第三个参数“2”表示 F 检验的第二个自由度。此自由度是通过数据项数量减去自变量数量再减一得到的，数学上表示为 n – k – 1。在此例中，我们有 5 个数据项减去 2 个自变量再减一，等于 2。

如果计算得到的 F 值大于对应于 α 值为 0.05 的 F 值，我们将拒绝原假设。

由于对应于 α 值为 0.05 的 F 值是 19，而 Excel 计算出的 F 值为 19.51，我们可以得出结论：至少有一个回归系数显著不等于零。如下所示。

### 15.4 B的置信区间

检验原假设的第二种方法是找到计算得到的*F*值的*p*值。在像*F*检验这样的单尾检验中，*p*值是计算得到的*F*值右侧的面积。Excel计算的*p*值为0.049。这意味着计算得到的*F*值右侧的面积为0.049。一个0.05的α值意味着存在一个*F*值，其右侧面积为0.05。当*p*值小于α值时，我们拒绝原假设并接受备择假设。由于我们的*p*值小于0.05的α值，我们拒绝所有总体系数都等于零的原假设。

| | A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|---|
| 15 | | | | | | | | | |
| 16 | | 系数 | 标准误差 | t 统计量 | P 值 | 下限 95% | 上限 95% | 下限 95.0% | 上限 95.0% |
| 17 | 截距 | 0.980274745 | 3.438917382 | 0.285053299 | 0.80241072 | -13.81619252 | 15.776742 | -13.81619252 | 15.776742 |
| 18 | 受教育年限 | 1.238464248 | 0.225824662 | 5.484185117 | 0.03167741 | 0.266819152 | 2.21010934 | 0.266819152 | 2.21010934 |
| 19 | 工作年限 | 0.992462135 | 0.245723798 | 4.038933725 | 0.0561844 | -0.064802035 | 2.0497263 | -0.06480204 | 2.0497263 |

从以上回归分析可以看出，*受教育年限*自变量常数的95%置信区间为 0.2668 ≤ β ≤ 2.2101。

从以上回归分析可以看出，*工作年限*自变量常数的95%置信区间为 −0.0648 ≤ β ≤ 2.0497。

### 15.5 t检验

从*F*检验中我们知道，这两个自变量中至少有一个对因变量有显著影响。我们现在将使用*t*检验来看看哪个自变量有显著影响。

让我们首先检验*x*₁（受教育年限）是否对年薪有显著影响。*t*检验统计量如下：

$$t = \frac{\frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n} (x_i - \bar{x})^2} - 0}{\frac{s_e}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2}}} = \frac{b - 0}{s_b}$$

原假设和备择假设为：

$$H_0: \beta_1 = 0$$
$$H_1: \beta_1 \neq 0$$

以下是从第15.1节回归输出中复制的计算得到的*t*值。Excel将*t*统计量作为双尾检验来计算。

|    | 系数 | 标准误差 | t 统计量 | P 值 | 下限 95% | 上限 95% | 下限 95.0% | 上限 95.0% |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 截距 | 0.980274745 | 3.438917382 | 0.285053299 | 0.80241072 | -13.81619252 | 15.776742 | -13.81619252 | 15.776742 |
| 18 受教育年限 | 1.238464248 | 0.225824662 | 5.484185117 | 0.03167741 | 0.266819152 | 2.21010934 | 0.266819152 | 2.21010934 |
| 19 工作年限 | 0.992462135 | 0.245723798 | 4.038933725 | 0.0561844 | -0.064802035 | 2.0497263 | -0.06480204 | 2.0497263 |

由此我们可以看到，$x_1$（或受教育年限）计算得到的*t*统计量为5.48，对应的*p*值为0.032。由于*p*值小于0.05的α值，我们将拒绝$x_1$对因变量无影响的原假设。也就是说，我们将拒绝原假设并接受备择假设。

分析自变量$x_2$（工作经验年限）的假设为：

$$H_0: \beta_2 = 0$$
$$H_1: \beta_2 \neq 0$$

从Excel输出中我们可以看到，计算得到的*p*值等于0.056。由于*p*值大于α值，我们无法拒绝该自变量对因变量无显著影响的原假设。

计算*t*统计量是一个我们可以看到使用Excel比手动进行统计分析容易得多的领域，后者将花费非常长的时间。

### 15.6 分析每股价格的决定因素

在本节中，我们将进行一个*横截面回归*。在横截面回归中，所有数据都来自单个时期。本次回归中的因变量是用于编制2019年道琼斯工业平均指数的30家公司的每股价格（$P_j$）。自变量是这30家公司的每股股息（$DPS_j$）和每股留存收益（$EPS_j$）。每股留存收益定义为每股收益减去每股股息。每股价格是2019年底的收盘价。样本回归关系为：

$P_j = a + b_1DPS_j + b_2EPS_j + e_j \quad (j=1, 2, ..., 30)$

#### 15.6.1 回归分析

以下显示了2019年道琼斯30家成分股的价格、每股股息和每股留存收益：

活动单元格是A2，这导致出现了“表设计”和“查询”菜单。这两个菜单的出现表明该表是一个Excel表格，是Power Query的结果。

以下是回归输出：

| 摘要输出 | | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *回归统计* | | | | | | | |
| 复相关系数 | 0.691204671 | | | | | | |
| R 平方 | 0.477763897 | | | | | | |
| 调整后的 R 平方 | 0.439079741 | | | | | | |
| 标准误差 | 52.72600997 | | | | | | |
| 观测值 | 30 | | | | | | |
| *方差分析* | | | | | | | |
| | *df* | *SS* | *MS* | *F* | *显著性 F* | | |
| 回归 | 2 | 68668.88819 | 34334.4441 | 12.35037673 | 0.000155311 | | |
| 残差 | 27 | 75060.86743 | 2780.032127 | | | | |
| 总计 | 29 | 143729.7556 | | | | | |
| | *系数* | *标准误差* | *t 统计量* | *P 值* | *下限 95%* | *上限 95%* | *下限 95.0%* | *上限 95.0%* |
| 截距 | 62.35642487 | 20.22112533 | 3.083726739 | 0.004674873 | 20.86610284 | 103.8467469 | 20.86610284 | 103.8467469 |
| 股息 | 24.27697202 | 4.934680679 | 4.91966423 | 3.77953E-05 | 14.15184362 | 34.40210043 | 14.15184362 | 34.40210043 |
| 留存收益 | 2.360470168 | 2.201852105 | 1.072038473 | 0.293191906 | -2.157357174 | 6.87829751 | -2.157357174 | 6.87829751 |

常数项是显著的，*t*值为3.0837。该结果意味着截距项在统计上不等于零，并且可以在10%和5%的水平上拒绝原假设。留存收益不显著，*t*值为1.072，*p*值为0.2943。因此，我们无法拒绝系数为零且对每股价格无贡献的原假设。

每股股息变量的系数*t*值为4.9196，*p*值为0；因此，在10%和5%的水平上都拒绝了原假设。每股股息的系数为24.27。当股息增加$1.00时，每股价格倾向于上涨$24.27。

*R*²的值为0.478，这意味着该模型解释了观察到的每股价格波动的47.8%。回归的*F*值为12.35。回归和残差的自由度分别为2和27。使用Excel函数*F.INV.RT*，我们可以看到在1%显著性水平下，*F*的临界值为5.488。

由于回归*F*值大于临界值，因此拒绝了系数为零的原假设。

#### 15.6.2 工作簿来源

创建并使用了三个工作簿来生成价格决定因素回归。“PriceDeterminate”工作簿是汇总工作簿。使用Power Query，该工作簿从“Dividends”工作簿中拉取了道琼斯成分股的股息信息。同样使用Power Query，该工作簿从“EPS”工作簿中拉取了道琼斯成分股的每股收益信息。

以下是“Data Dividends”Power Query的M代码。第一行读取Excel范围“Data.CurrentDirectory”以找到股息工作簿所在的目录。第二行读取Excel范围“Data.Sourcedividends”以找到股息工作簿。let
    _path = Excel.CurrentWorkbook(){[Name="Data.CurrentDirectory"]}[Content]{0}[Column1],
    _dividend = Excel.CurrentWorkbook(){[Name="Data.SourceDividends"]}[Content]{0}[Column1],
    Source = Excel.Workbook(File.Contents(_path & _dividend), null, true),
    Data.Dividends_DefinedName = Source{[Item="Data.Dividends",Kind="DefinedName"]}[Data],
    #"Promoted Headers" = Table.PromoteHeaders(Data.Dividends_DefinedName, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Index", Int64.Type}, {"Symbol", type text}, {"Company Name", type text}, {"Date", Int64.Type}, {"Price", type number}, {"Dividends", type number}})
in
    #"Changed Type"

价格确定工作簿中的Excel区域“Data.CurrentDirectory”如下所示：

| A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|
| 32 |   |   | Chapter15 2019 PriceDeterminate 20210711 7 AM.xlsm |   |   |   |   |   |
| 33 |   | Path |   |   |   |   |   |   |
| 34 |   | Source EPS | Chapter15 2019 EPS 20210711 7 AM.xlsx |   |   |   |   |   |
| 35 |   | Source Dividends | Chapter15 2019 Dividends 20210711 7 AM.xlsx |   |   |   |   |   |
| 36 |   |   |   |   |   |   |   |   |
| 37 |   |   |   |   |   |   |   |   |
| 38 |   |   |   |   |   |   |   |   |

价格确定工作簿中的Excel区域“Data.SourceDividends”如下所示：

| A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|
| 32 |   |   | Chapter15 2019 PriceDeterminate 20210711 7 AM.xlsm |   |   |   |   |   |
| 33 |   | Path |   |   |   |   |   |   |
| 34 |   | Source EPS | Chapter15 2019 EPS 20210711 7 AM.xlsx |   |   |   |   |   |
| 35 |   | Source Dividends | Chapter15 2019 Dividends 20210711 7 AM.xlsx |   |   |   |   |   |
| 36 |   |   |   |   |   |   |   |   |
| 37 |   |   |   |   |   |   |   |   |
| 38 |   |   |   |   |   |   |   |   |

价格确定工作簿中的Excel区域“Data.SourceEPS”如下所示：

以下是“Data EPS” Power Query的M代码。第一行读取Excel区域“Data.CurrentDirectory”以找到股息工作簿所在的目录。第二行读取Excel区域“Data.SourceDividends”以找到股息工作簿。

![](img/3d43132fc434376ae4bad2f2bc63ca59_429_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_429_1.png)

#### 15.6.3 数据来源

##### 15.6.3.1 道琼斯30指数成分股

URL https://www.slickcharts.com/dowjones/performance 是道琼斯30指数成分股的来源。道琼斯30指数成分股会随时间变化。2021年7月10日的道琼斯30指数成分股如下所示：

Slickcharts  Ark ETF ▾  S&P 500 ▾  Nasdaq 100 ▾  Dow Jones ▾  Crypto ▾  About

# 道琼斯指数年初至今回报率

| # | 公司 | 代码 | 年初至今回报率 |
|---|---------|--------|------------|
| 1 | 美国运通公司 | AXP | ▲ 42.20% |
| 2 | 高盛集团 | GS | ▲ 40.97% |
| 3 | 微软公司 | MSFT | ▲ 24.96% |
| 4 | 雪佛龙公司 | CVX | ▲ 23.23% |
| 5 | 摩根大通公司 | JPM | ▲ 22.59% |
| 6 | 家得宝公司 | HD | ▲ 21.26% |
| 7 | 思科系统公司 | CSCO | ▲ 20.09% |
| 8 | 卡特彼勒公司 | CAT | ▲ 19.45% |
| 9 | 沃博联集团 | WBA | ▲ 18.88% |
| 10 | 联合健康集团 | UNH | ▲ 17.52% |
| 11 | 3M公司 | MMM | ▲ 15.00% |
| 12 | 耐克公司 B类股 | NKE | ▲ 13.81% |
| 13 | 陶氏公司 | DOW | ▲ 13.66% |
| 14 | 国际商业机器公司 | IBM | ▲ 12.42% |
| 15 | 英特尔公司 | INTC | ▲ 12.38% |
| 16 | 波音公司 | BA | ▲ 11.93% |
| 17 | Salesforce.com公司 | CRM | ▲ 10.12% |
| 18 | 麦当劳公司 | MCD | ▲ 9.83% |
| 19 | 苹果公司 | AAPL | ▲ 9.36% |
| 20 | 旅行者集团 | TRV | ▲ 9.23% |
| 21 | Visa公司 A类股 | V | ▲ 9.02% |
| 22 | 强生公司 | JNJ | ▲ 7.86% |
| 23 | 安进公司 | AMGN | ▲ 6.65% |
| 24 | 霍尼韦尔国际公司 | HON | ▲ 5.47% |
| 25 | 可口可乐公司 | KO | ▼ -0.69% |
| 26 | 宝洁公司 | PG | ▼ -1.52% |
| 27 | 华特迪士尼公司 | DIS | ▼ -2.29% |
| 28 | 沃尔玛公司 | WMT | ▼ -2.67% |
| 29 | 威瑞森通信公司 | VZ | ▼ -4.56% |
| 30 | 默克公司 | MRK | ▼ -4.66% |

## Power Query

以下是用于检索道琼斯30指数成分股的Power Query M代码：

![](img/3d43132fc434376ae4bad2f2bc63ca59_431_0.png)

##### 15.6.3.2 股票价格

使用Excel *STOCKHISTORY* 函数检索历史价格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_431_1.png)

##### 15.6.3.3 股息

以下URL是AAPL在2019年股息的来源：
https://query1.finance.yahoo.com/v7/finance/download/AAPL?period1=1546300800&period2=1577750400&interval=1d&events=div&includeAdjustedClose=true.

![](img/3d43132fc434376ae4bad2f2bc63ca59_431_2.png)

URL中的周期1和周期2使用*纪元时间*。公式“(+I4-DATE(1970,1,1))*86,400”将起始日期2019年1月1日转换为纪元时间1,546,300,800。公式“(+I5-DATE(1970,1,1))*86,400”将结束日期2019年12月31日转换为纪元时间1,577,750,400。

点击该URL将显示AAPL在2019年的以下四次股息支付。四次支付的总和为0.76。

![](img/3d43132fc434376ae4bad2f2bc63ca59_432_0.png)

## Power Query

使用*Power Query*检索AAPL的2019年股息并汇总股息。以下是实现此操作的*Power Query M*代码。

![](img/3d43132fc434376ae4bad2f2bc63ca59_432_1.png)

上述技术用于检索道琼斯30指数中的其他29只股票的股息。

在股息工作簿中，有31个Power Query。创建了三十个Power Query来检索每个道琼斯指数成分股的股息信息。创建了一个Power Query来检索道琼斯指数成分股列表。*Dow30Componets* Power Query的结果保存在工作表*Dow30*中。

Power Query *Dividend_30*的结果保存在单元格G39中。Power Query *Dividend_29*的结果保存在单元格G38中。Power Query *Dividend_28*的结果保存在单元格G37中。其他股息Power Query的模式相同。

![](img/3d43132fc434376ae4bad2f2bc63ca59_433_0.png)

##### 15.6.3.4 每股收益

以下URL是AAPL 2019年*每股收益*的来源：
https://www.alphavantage.co/query?function=EARNINGS&symbol=AAPL&apikey=TZX24BNDA3Y3TK49.

Firefox网络浏览器中的数据源如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_433_1.png)

## Power Query

使用Power Query检索AAPL的每股收益。Power Query将2019年的季度每股收益汇总。以下是实现此操作的Power Query M代码：

![](img/3d43132fc434376ae4bad2f2bc63ca59_434_0.png)

在每股收益工作簿中，有31个Power Query。创建了三十个Power Query来检索每个道琼斯指数成分股的每股收益信息。创建了一个Power Query来检索道琼斯指数成分股列表。Dow30Componets Power Query的结果保存在工作表Dow30中。

Power Query EPS_30的结果保存在单元格G39中。Power Query EPS_29的结果保存在单元格G38中。Power Query EPS_28的结果保存在单元格G37中。其他每股收益Power Query的模式相同。

![](img/3d43132fc434376ae4bad2f2bc63ca59_434_1.png)

### 15.7 Power Query资源问题

Excel 365有两个版本。有Excel 365 64位版本和Excel 365 32位版本。请通过“文件”→“帐户”→“关于Excel”来确定您拥有的版本。

![](img/3d43132fc434376ae4bad2f2bc63ca59_435_0.png)

Power Query使用大量Excel 365资源。如果工作簿中包含大量Power Query，您将需要使用Excel 365 64位版本。否则，您将收到以下“内存不足”错误，并且它会提示您使用Excel 365 64位版本。

![](img/3d43132fc434376ae4bad2f2bc63ca59_435_1.png)

## 15.8 Excel 365 和 OneDrive

订阅Excel 365后，您将获得1TB的OneDrive存储空间。OneDrive图标将显示在Windows任务栏上。

![](img/3d43132fc434376ae4bad2f2bc63ca59_436_0.png)

默认情况下，您的Excel文件将自动同步到OneDrive。

![](img/3d43132fc434376ae4bad2f2bc63ca59_436_1.png)

文件状态旁边的绿色对勾图标表示文件已同步，并且OneDrive上的文件副本与您“C”驱动器上的副本相同。文件状态旁边的云图标表示文件的副本在OneDrive上，但不在您的“C”驱动器上。

![](img/3d43132fc434376ae4bad2f2bc63ca59_436_2.png)

文件状态旁边的蓝色循环箭头图标表示文件的最当前版本在“C”驱动器上，而不在OneDrive上。文件“Chapter15 2019 PriceDeterminable 20210711 7 AM.xlsm”的“C”驱动器路径是“C:\Users\Python ExcelVBA\OneDrive\Years\2021\Books\ExcelPythonR\Spriger\Excel\Chapter15”。VBA显示此文件的OneDrive路径是“https://d.docs.live.net/6d5b45e02281a158/Years/2021/Books/ExcelPythonR/Spriger/Excel/Chapter15”。

### 15.9 使用R进行预测

Excel的CELL函数显示的也是OneDrive路径，而非“C”盘路径。

大多数VBA和Excel函数无法处理OneDrive路径。网址https://social.msdn.microsoft.com/Forums/office/en-US/1331519b-1dd1-4aa0-8f4f-0453e1647f57/how-to-get-physical-path-instead-of-url-onedrive 上提供了一个函数，可以将OneDrive路径转换为等效的“C”盘路径。

```vba
'https://social.msdn.microsoft.com/Forums/office/en-US/1331519b-1dd1-4aa0-8f4f-0453e1647f57/how-to-get-physical-path-instead-of-url-onedrive
Function strOneDriveLocalFilePath() As String
    Dim ShellScript As Object
    Dim strOneDriveLocalPath As String
    Dim strFileURL As String
    Dim iTryCount As Integer
    Dim strRegKeyName As String
    Dim strFileEndPath As String
    Dim iDocumentsPosition As Integer
    Dim i4thSlashPosition As Integer
    Dim iSlashCount As Integer
    Dim blnFileExist As Boolean
    Dim objFSO As Object

    On Error Resume Next 'invalid or non-existent registry keys check would evaluate error

    strFileURL = ThisWorkbook.FullName

    'get OneDrive local path from registry
    Set ShellScript = CreateObject("WScript.Shell")
    '3 possible registry keys to be checked
    For iTryCount = 1 To 3
        Select Case (iTryCount)
            Case 1:
                strRegKeyName = "OneDriveCommercial"
            Case 2:
                strRegKeyName = "OneDriveConsumer"
            Case 3:
                strRegKeyName = "OneDrive"
        End Select
        strOneDriveLocalPath = ShellScript.RegRead("HKEY_CURRENT_USER\Environment\" & strRegKeyName)
        'check if OneDrive location found
        If strOneDriveLocalPath <> vbNullString Then
            'for commercial OneDrive file path seems to be like
            'https://companyName-my.sharepoint.com/personal/userName_domain_com/Documents & file.FullName
            If InStr(1, strFileURL, "my.sharepoint.com") <> 0 Then
                'find /Documents in string and replace everything before the end with OneDrive local path
                iDocumentsPosition = InStr(1, strFileURL, "/Documents") + Len("/Documents")
                'get the ending file path without pointer in OneDrive
                strFileEndPath = Mid(strFileURL, iDocumentsPosition, Len(strFileURL) - iDocumentsPosition + 1)
            Else
                'do nothing
            End If
            'for personal onedrive it looks like https://d.docs.live.net/d7bbaa######1/ & file.FullName
            'by replacing https.. with OneDrive local path obtained from registry we can get local file path
            If InStr(1, strFileURL, "d.docs.live.net") <> 0 Then
                iSlashCount = 1
                i4thSlashPosition = 1
                Do Until iSlashCount > 4
                    'loop 4 times, looking for / after last found
                    i4thSlashPosition = InStr(i4thSlashPosition + 1, strFileURL, "/")
                    iSlashCount = iSlashCount + 1
                Loop
                'get the ending file path without pointer in OneDrive
                strFileEndPath = Mid(strFileURL, i4thSlashPosition, Len(strFileURL) - i4thSlashPosition + 1)
            Else
                'do nothing
            End If
        Else
            'continue to check next registry key
        End If
    Next iTryCount

    If Len(strFileEndPath) > 0 Then 'check if path found
        strFileEndPath = Replace(strFileEndPath, "/", "\") 'flip slashes from URL type to File path type
        'this is the final file path on Local drive
        strOneDriveLocalFilePath = strOneDriveLocalPath & strFileEndPath
        'verify if file exist in this location and exit for loop if True
        If objFSO Is Nothing Then Set objFSO = CreateObject("Scripting.FileSystemObject")
        If objFSO.FileExists(strOneDriveLocalFilePath) Then
            blnFileExist = True 'that is it - WE GOT IT
            Exit For 'terminate for loop
        Else
            blnFileExist = False 'not there try another OneDrive type (personal/business)
        End If
    Else
        'continue to check next registry key
    End If
    'display message if file could not be located in any OneDrive folders
    If Not blnFileExist Then MsgBox "File could not be found in any OneDrive folders"

    'clean up
    Set ShellScript = Nothing
    Set objFSO = Nothing
End Function
```

下面演示自定义函数 `strOneDriveLocalFilePath`：

为了展示房地产估价师如何运用多元回归技术，安德雷斯和弗格森（1986年）使用以下数据进行了多元回归分析。他们使用了这个公式：

$$y_i = a + b_1x_{1i} + b_2x_{2i} + e_i$$

其中

- $y_i$ = 第$i$套房屋的售价，
- $x_{1i}$ = 第$i$套房屋的面积，
- $x_{2i}$ = 第$i$套房屋的状况评分。

使用 $R$ 对数据进行回归分析，并预测当房屋面积为1800平方英尺、状况评分为5时的售价。

从 $R$ 的输出中，我们可以看到回归方程为：

$$price = 9.78 + 1.87\, size + 1.28\, rating$$

这个回归方程表明，面积每增加100平方英尺，房屋价格将增加1,870美元。状况评分每增加1分，房屋价格将增加1,290美元。

从回归输出中，我们可以看到，在5%的显著性水平下，面积和状况评分的系数都不等于零。我们之所以得出这个结论，是因为计算出的两个系数的$p$值都是零，这小于5%的显著性水平。

回归预测，对于一套面积为1800平方英尺、评分为5的房屋，其售价将为49,850美元。该预测的预测区间为47,164美元至52,536美元。

### 15.10 总结

在本章中，我们探讨了三个或更多变量之间的关系。我们看到，许多关于两个变量之间关系的概念也适用于三个或更多变量的情况。

## 参考文献

Anderson, David R., and Sweeney, Dennis J., and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.

Kusleika, Dick and Alexander, Michael. "Excel 2019 Power Programming With Vba.", Wiley, 2019.

Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.

Telles, Matt. "Python for Professionals: Learning Python as a Second Language.", BPB Publications, 2019.

Wickham, Hadley and Grolemund, Garrett. "R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.", O'Reilly Media, 2017.

## 16 残差与回归假设分析

### 16.1 引言

当我们进行回归分析时，有六个基本假设：

1.  因变量与自变量之间存在线性关系。
2.  残差项的期望值为零。
3.  残差项的方差是常数。
4.  残差项是独立的。
5.  自变量之间不相关。
6.  残差呈正态分布。

为了得出恰当的统计推断，这六个假设不能被实质性地违反。在本章中，我们将通过研究发表在《会计评论》上的一篇文章（Benston 1966）来探讨这六个主要假设。G. J. Benston 进行了一项多元回归，其因变量和自变量如下：

- $y$ = 第$i$周的工作小时数。
- $x_1$ = 运送量（千磅）。
- $x_2$ = 卡车运输的单位百分比。
- $x_3$ = 每次运送的平均磅数。

本章分为以下几个部分。第16.2节讨论回归分析，第16.3节讨论线性，第16.4节解释残差项的期望值为何为零。第16.5节解释误差项的方差为何是常数，第16.6节讨论Durbin–Watson自相关检验。在第16.7节，我们考察了沃尔玛2000年至2019年的股息和每股收益的自相关性。在第16.8节，我们使用VBA获取股票代码的名称；在第16.9节，我们讨论Durbin–Watson检验的市场模型Python代码。第16.10节讨论自变量如何因多重共线性而相关，第16.11节考察方差膨胀因子。最后，在第16.12节，我们对本章进行总结。

### 16.2 回归分析

根据上述信息，我们可以得出结论：Benston认为，运送量（千磅）、卡车运输的单位百分比以及每次运送的平均磅数可以解释特定周的工作小时数。其模型的数据展示如下。

以下是完成翻译的文档：


以下是对提供的OCR文本进行后处理后的最终文本：



以下是用于对数据执行回归分析的Excel回归分析屏幕。

![](img/3d43132fc434376ae4bad2f2bc63ca59_443_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_443_1.png)

### 16.2 回归分析

下方展示了回归报告。

| 统计量 | 数值 |
| --- | --- |
| 复相关系数R | 0.8775597 |
| R平方 | 0.77010448 |
| 调整后R平方 | 0.72699907 |
| 标准误差 | 9.810345853 |
| 观测值 | 20 |

| 来源 | 自由度 | 平方和 | 均方 | F值 | 显著性F |
| --- | --- | --- | --- | --- | --- |
| 回归 | 3 | 5158.313828 | 1719.437943 | 17.86561083 | 2.32332E-05 |
| 残差 | 16 | 1539.886172 | 96.24288576 | | |
| 总计 | 19 | 6698.2 | | | |

| 系数 | 标准误差 | t统计量 | P值 | 下限95% | 上限95% | 下限95.0% | 上限95.0% |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 截距 | 131.9242521 | 25.69321439 | 5.134595076 | 9.98597E-05 | 77.45707074 | 186.3914334 | 77.45707074 | 186.3914334 |
| 千 | 2.72608977 | 2.275004884 | 1.198278645 | 0.24825743 | -2.09670514 | 7.54888468 | -2.09670514 | 7.54888468 |
| 百分比 | 0.047218412 | 0.093348559 | 0.505829045 | 0.6198742 | -0.150671692 | 0.245108517 | -0.150671692 | 0.245108517 |
| 平均值 | -2.587443905 | 0.642818185 | -4.025156669 | 0.000978875 | -3.950157582 | -1.224730228 | -3.950157582 | -1.224730228 |

| 观测值 | 预测劳动力 | 残差 | 标准残差 |
| --- | --- | --- | --- |
| 1 | 98.32808892 | 1.671911084 | 0.185714438 |
| 2 | 90.03425012 | -5.034250116 | -0.559200151 |
| 3 | 99.94976158 | 8.05023842 | 0.894213524 |
| 4 | 114.3137614 | 1.686238625 | 0.187305929 |
| 5 | 94.99257221 | -2.992572209 | -0.332412334 |
| 6 | 75.62998011 | -12.62998011 | -1.402927271 |
| 7 | 82.25305118 | -3.25305118 | -0.361346113 |
| 8 | 95.18284891 | 5.81715109 | 0.646164114 |
| 9 | 83.37418853 | 4.625811472 | 0.513831139 |
| 10 | 71.35993426 | -0.359934255 | -0.039981186 |
| 11 | 128.2702596 | -6.270259628 | -0.696495019 |
| 12 | 69.18234214 | 15.81765786 | 1.75701176 |
| 13 | 73.32912638 | -23.32912638 | -2.591379189 |
| 14 | 120.3481494 | -6.348149382 | -0.705146945 |
| 15 | 94.10499115 | 9.895008851 | 1.099129028 |
| 16 | 98.42064909 | 12.57935091 | 1.397303424 |
| 17 | 115.2034894 | -5.203489414 | -0.577999105 |
| 18 | 93.69045661 | 6.309543394 | 0.700858625 |
| 19 | 84.97004577 | -2.970045774 | -0.329910117 |
| 20 | 83.06205326 | 1.937946736 | 0.215265448 |

从回归输出中，我们可以看到回归方程为

$$劳动力 = 131.9 + 2.73 \text{ 千} + 0.0472\% - 2.587 \text{ 平均值}$$

这个方程告诉我们：

- 1. 每增加一千磅，劳动力将增加2.73小时。
- 2. 每增加1%的运输单位，劳动力将增加0.0472小时。
- 3. 每次运输的平均磅数每增加1磅，劳动力将减少2.59小时。

从R平方计算值为72.7%可以看出，自变量解释了因变量72.7%的变异性。

## 16.3 线性

检查线性的一种方法是绘制$y$变量与每个$x$变量的图形，以查看图形是否呈线性。如果其中一张图看起来不是线性的，那么线性假设可能被违反。以下是$y$与三个$x$变量中每一个的图形。对于每张图，我们还将查看$y$与$x$之间关系的强度。

在Excel的*回归*屏幕中，有一个*线性拟合图*选项。

![](img/3d43132fc434376ae4bad2f2bc63ca59_445_0.png)

*线性拟合图*选项绘制y变量与每个x变量的关系。以下是劳动力与千磅数的关系图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_446_0.png)

以下是劳动力与百分比的关系图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_447_0.png)

以下是劳动力与平均值的关系图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_448_0.png)

在这三张图中，第二张图（劳动力与百分比）可能表明线性假设被违反。在这张图中，我们看不到一般的线性关系。此外，从下图所示的相关数0.031可以看出，这两个变量之间只有微弱的关联。

### 16.4 残差项的期望值为零

检查这一假设的一种方法是生成残差项的箱线图，看其中点是否为零。

执行以下步骤以生成残差项的箱线图。首先，从回归报告中选择残差。

![](img/3d43132fc434376ae4bad2f2bc63ca59_449_0.png)

接下来，单击*插入*选项卡上的*推荐图表*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_449_1.png)

接下来，在*所有图表*选项卡上单击*箱形图*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_450_0.png)

下方是残差的箱线图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_450_1.png)

从上面的箱线图中，我们可以看到中点非常接近零。

### 16.5 误差项的方差恒定

检查误差项的方差是否恒定的一种快速方法是查看残差图是否类似下图。

### 异方差性

![](img/3d43132fc434376ae4bad2f2bc63ca59_451_0.png)

如果图形看起来像上面那样，那么误差项方差恒定的假设就被违反了。这个问题被称为异方差性。下面，我们将绘制残差与自变量的关系图，以及残差与预测值的关系图。

在Excel回归屏幕中，有一个残差图选项。

![](img/3d43132fc434376ae4bad2f2bc63ca59_451_1.png)

*残差图*选项绘制残差与每个自变量的关系。以下是残差与千磅数的关系图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_452_0.png)

以下是残差与百分比的关系图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_453_0.png)

以下是残差与平均值的关系图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_454_0.png)

我们还可以通过计算$nR^2$统计量来检验异方差性。以下是计算异方差性的步骤。

- (1) 运行标准回归
- (2) 计算残差，残差 = 预测值 - 实际值
- (3) 使用残差的平方作为因变量，估计的因变量作为自变量运行回归。
- (4) 估计$nR^2$，其中$n$是样本量，$R^2$是决定系数。
- (5) 使用自由度为3的$\chi^2$统计量检验$nR^2$是否显著异于零。

以下运行了一个选择了*残差*选项的常规回归。

在*残差输出*部分，回归报告创建了一个残差平方列。

![](img/3d43132fc434376ae4bad2f2bc63ca59_455_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_455_1.png)

运行一个回归，其中残差平方为因变量，预测的劳动力值为自变量。

![](img/3d43132fc434376ae4bad2f2bc63ca59_456_0.png)

计算$nR^2$和$X^2$

![](img/3d43132fc434376ae4bad2f2bc63ca59_456_1.png)

$X^2$计算为0.382。在alpha 0.05和自由度为3的情况下，$X^2$为7.81。因此，我们可以得出结论，劳动力回归的残差具有相同的方差。

### 16.6 自相关 Durbin-Watson 检验

如果残差项不独立，我们就遇到了称为*自相关*的情况。Durbin-Watson检验是用于检测自相关的检验统计量。

DW统计量的值在0到4之间。0表示非常强的正自相关。4表示非常强的负自相关。2表示没有或几乎没有自相关。

> 根据James Stevens的观点：
> 这是一个非常重要的假设。...如果独立性只是轻微违反，那么犯第一类错误的概率将*数倍*于实验者认为他或她正在使用的水平。因此，实验者可能不是在5%的时间内错误地拒绝，而是在25%或30%的时间内错误地拒绝 (Stevens 1986)。

DW统计量的定义为

$DW = \frac{\sum_{t=2}^{n} (e_t - e_{t-1})^2}{\sum_{t=1}^{n} e_t^2}$

| 正自相关 | 不确定 | 无自相关 | 不确定 | 负自相关 |
|--------------------------|--------------|--------------------|--------------|--------------------------|
| 0                        | d_L          | d_U                | 2            | 4-d_U                    | 4-d_L                    | 4

我们将创建一个自定义Excel VBA函数来计算Durbin-Watson检验。

#### 16.6.1 VBA代码

以下是计算Durbin-Watson检验的自定义Excel VBA函数。你需要传入残差数据的范围。该范围需要包括标题。

```
'rResidual: 残差数据列。包含标题
'Sample =SUMXMY2(I27:I46,I26:I45)/SUMSQ(I26:I46)
Function DurbanWatson(rResidual As Excel.Range) As Double
    Dim numerator As Double
    Dim denominator As Double
    Dim rFirstArgument As Excel.Range
    Dim rSecondArgument As Excel.Range
    
    'SUMXMY2(I27:I46,I26:I45)
    '第一个参数无标题
    '第二个参数包含标题，但比最后一行少一行
    Set rFirstArgument = rResidual.Resize(rResidual.Rows.Count - 1, 1).Offset(1, 0)
    Set rSecondArgument = rResidual.Resize(rResidual.Rows.Count - 1, 1)
    numerator = WorksheetFunction.SumXMY2(rFirstArgument, rSecondArgument)
    
    'SUMSQ(I26:I46)
    '无需调整
    denominator = WorksheetFunction.SumSq(rResidual)
    
    DurbanWatson = numerator / denominator
End Function
```

自定义函数 *DurbanWatson* 将出现在Excel的下拉列表中。

![](img/3d43132fc434376ae4bad2f2bc63ca59_458_0.png)

下图展示了VBA函数 *DurbanWatson* 的使用及其等效的Excel公式。

![](img/3d43132fc434376ae4bad2f2bc63ca59_458_1.png)

#### 16.6.2 Durbin–Watson 1% 表

网址 http://www.sptechnical.com/tabledw01.htm 显示了一个1%的Durbin–Watson表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_459_0.png)

该表给出了不同样本量 n 和自变量个数 k 下的两个值，dL 和 dU。如果DW统计量介于 dU 和 4 – dU 之间，则接受滞后误差之间相关性为零的原假设。如果统计量小于 dL，则拒绝该原假设，支持存在正自相关。如果DW大于 4 – dL，则存在负自相关。有两个区域无法做出判断：介于 dL 和 dU 之间，以及介于 4 – dU 和 4 – dL 之间。

以下是用于检索和格式化Durbin–Watson表的Power Query M代码。

```
let
    Source = Web.Page(Web.Contents("http://www.sptechnical.com/tabledw01.htm")),
    Data0 = Source{0}[Data],
    #"Changed Type" = Table.TransformColumnTypes(Data0,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}, {"Column5", type text}, {"Column6", type text}, {"Column7", type text}, {"Column8", type text}, {"Column9", type text}, {"Column10", type text}, {"Column11", type text}}),
    #"Removed Top Rows" = Table.Skip(#"Changed Type",2),
    #"Removed Bottom Rows" = Table.RemoveLastN(#"Removed Top Rows",3),
    #"Renamed Columns" = Table.RenameColumns(#"Removed Bottom Rows",{{"Column1", "n"}, {"Column2", "k=1, DL"}, {"Column3", "k=1, DU"}, {"Column4", "k=2, DL"}, {"Column5", "k=2, DU"}, {"Column6", "k=3, DL"}, {"Column7", "k=3, DU"}, {"Column8", "k=4, DL"}, {"Column9", "k=4, DU"}, {"Column10", "k=5, DL"}, {"Column11", "k=5, DU"}}),
    #"Removed Bottom Rows1" = Table.RemoveLastN(#"Renamed Columns",12)
in
    #"Removed Bottom Rows1"
```

## 16.7 沃尔玛2000年至2019年股息与每股收益的自相关

沃尔玛2000年至2019年的每股股息(DPSₜ)和每股收益(EPSₜ)如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_460_0.png)

以上数据将用于估计以下回归方程：

DPSᵢ,ₜ = aᵢ + bᵢEPSᵢ,ₜ + eᵢ,ₜ

其中DPSᵢ,ₜ和EPSᵢ,ₜ分别为第i家公司在第t期的每股股息和每股收益。Excel的回归报告如下所示：

![](img/3d43132fc434376ae4bad2f2bc63ca59_460_1.png)

查阅上述DW 1%表，我们发现对于一个自变量和20个观测值，dL为0.95，dU为1.15。由于沃尔玛的DW值0.46小于dL，我们拒绝原假设，支持存在正自相关。

#### 16.7.1 数据来源

##### 16.7.1.1 每股收益

每股收益的数据来源是https://www.alphavantage.co。您需要在该网站注册以获取API密钥：https://www.alphavantage.co/support/#api-key。

获取沃尔玛每股收益的API是：
https://www.alphavantage.co/query?function=EARNINGS&symbol=WMT&apikey=YourAPI。

为每一年的每股收益创建了一个Power Query。以下是2019年的M代码。

![](img/3d43132fc434376ae4bad2f2bc63ca59_461_0.png)

其他年份的每股收益的M代码类似。

##### 16.7.1.2 每股股息

每股股息的数据来源是https://finance.yahoo.com/quote/WMT/history。

获取沃尔玛2019年股息的API是：
https://query1.finance.yahoo.com/v7/finance/download/WMT?period1=1546300800&period2=1577750400&interval=1d&events=div&includeAdjustedClose=true。

period1和period2使用的数字是纪元时间。请访问https://www.epochconverter.com/将纪元时间转换为常规时间。

EpochConverter.com显示，1,546,300,800纪元时间对应于2018年12月31日星期一下午7点。

![](img/3d43132fc434376ae4bad2f2bc63ca59_462_0.png)

为每年的每股股息创建了一个Power Query。以下是2019年的M代码。

```
let
    ticker = Excel.CurrentWorkbook(){[Name="Data.Ticker"]}[Content]{0}[Column1],
    StartDate = Excel.CurrentWorkbook(){[Name="Data.EpochStart.1"]}[Content]{0}[Column1],
    EndDate = Excel.CurrentWorkbook(){[Name="Data.EpochEnd.1"]}[Content]{0}[Column1],

    Source = Csv.Document(Web.Contents("https://query1.finance.yahoo.com/v7/finance/download/" & ticker &"?period1=" & StartDate &
        "&period2=" & EndDate & "&interval=1d&events=div&includeAdjustedClose=true"),
        [Delimiter=",", Columns=2, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Date", type date}, {"Dividends", type number}}),
    #"Removed Columns" = Table.RemoveColumns(#"Changed Type",{"Date"}),
    #"Calculated Sum" = List.Sum(#"Removed Columns"[Dividends]),
    #"Converted to Table" = Table.FromRows({{#"Calculated Sum"}}),
    #"Renamed Columns" = Table.RenameColumns(#"Converted to Table",{{"Column1", "Dividend"}})
in
    #"Renamed Columns"
```

其他年份的每股股息的M代码类似。

### 16.8 使用VBA获取股票代码名称

本节我们将展示VBA代码，并讨论VBA代码如何从www.marketwatch.com获取股票代码名称。
沃尔玛的股票代码名称的URL是https://www.marketwatch.com/investing/stock/wmt。
下图展示了VBA函数`TickerName`和`MarketWatch_HTML`。函数`TickerName`使用了函数`MarketWatch`。

```vba
Option Explicit

'Market watch has unique class name <hl class="company__name" that indicates company name
'Date: May-12-2021
Function TickerName(aTicker As String)
    Dim sHTML As String
    Dim sDescription As String

    sHTML = MarketWatch_HTML(aTicker)

    If InStr(1, sHTML, "company__name") > 0 Then
        'sample element
        '<hl class="company__name">Apple Inc.</hl>
        sDescription = Mid(sHTML, InStr(1, sHTML, "<hl class=""company__name""") + 26, 50)
        sDescription = Mid(sDescription, 1, InStr(1, sDescription, "</hl>") - 1)

        'special URL encoding
        sDescription = Replace(sDescription, "&amp;", "&")

        TickerName = sDescription
    Else
        TickerName = "#N/A"
    End If
End Function
```

```vba
Function MarketWatch_HTML(aTicker As String) As String

    Dim http As New MSXML2.ServerXMLHTTP60
    Dim HTML As New HTMLDocument
    Dim sWebSite As String

    sWebSite = "https://www.marketwatch.com/investing/Stock/" & aTicker

    With http
        .Open "GET", sWebSite, False
        .send

        If .Status = 200 Then
            HTML.body.innerHTML = http.responseText
            MarketWatch_HTML = HTML.body.innerHTML
        Else
            MarketWatch_HTML = http.statusText & "|" & http.Status

        End If

    End With

End Function
```

超文本标记语言（HTML）告诉网页如何构建和显示其内容。右键单击股票代码名称并点击“检查”。

网页浏览器将显示显示股票代码名称的HTML元素。

![](img/3d43132fc434376ae4bad2f2bc63ca59_464_0.png)

包含股票代码名称的元素有一个名为`class`的属性。`class`属性的值为`company__name`。如果你搜索这个网页的HTML，你会发现这是HTML中唯一一处包含文本`company__name`的地方。

VBA函数`MarketWatch_HTML`从marketwatch.com检索HTML并将其传递给函数`TickerName`。函数`TickerName`使用VBA函数`InStr`在HTML中查找文本`company__name`，以便返回股票代码名称。

```vb
'sample element
'<h1 class="company__name">Apple Inc.</h1>
sDescription = Mid(sHTML, InStr(1, sHTML, "<h1 class=""company__name""") + 26, 50)
sDescription = Mid(sDescription, 1, InStr(1, sDescription, "</h1>") - 1)
```

下图展示了函数`TickerName`返回股票代码*WMT*的名称。

![](img/3d43132fc434376ae4bad2f2bc63ca59_464_1.png)

## 16.9 Durbin–Watson检验 市场模型 Python代码

以下Python代码对市场模型执行Durbin–Watson检验，以检验AAPL在2016年3月7日至2021年3月31日期间是否存在自相关。

```
pip install requests_html
pip install yfinance
pip install requests
pip install bs4
```

```
#Date: Apr-05-2021
import yfinance as yf
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from scipy.stats import kurtosis, skew
from tabulate import tabulate
import datetime as dt#get current date
import statsmodels.api as sm
from statsmodels.formula.api import ols
import requests
from bs4 import BeautifulSoup
import matplotlib.ticker as mtick
```

```
def Usr_input():
    previousday = dt.date.today()-dt.timedelta(days=1)# get the date of previous day
    Default_end = previousday.strftime("%Y-%m-%d") # change the format of the default datetime
    years_ago = dt.date.today()-dt.timedelta(days=(5 * 365) + 30)
    Default_start = years_ago.strftime("%Y-%m-%d")
    Ticker = input('Please enter ticker(Default = JNJ)-->') or 'JNJ'
    Start = input('Enter start date( ' + 'Default is 5 Years ago, ' + Default_start + '-->') or Default_start
    End = input('Enter end date(Default = Yesterday, ' + Default_end + '-->') or Default_end
    T_interval = input('Enter date interval(1d,1wk,1mo Default = 1mo-->') or '1mo'
    return Ticker, Start, End, T_interval
```

```
def calculate_ret(stock_a,stock_M,start,end_t,T_interval):
    Stock_price_a = yf.download(stock_a,start=start,end=end_t,interval = T_interval)['Adj Close'].dropna()
    Ret_a = Stock_price_a.pct_change()[1:]
    Stock_price_M = yf.download(stock_M,start=start,end=end_t,interval = T_interval)['Adj Close'].dropna()
    Ret_M = Stock_price_M.pct_change()[1:]
    Ret = pd.DataFrame([Ret_a,Ret_M])
    Ret = Ret.T
    Ret.columns = [stock_a,'SNP']
    return Ret
```

```
def html_beautifulsoup(url):
    response = requests.get(url)
    html = response.content

    #beautifulsoup html will not look like source
    #review beautifulsoup html to use find and findall
    soup = BeautifulSoup(html,"lxml")
    return soup

#soup_html: soup html is not same as source html
def yahoo_description(soup_html):
    element = soup_html.find('h1',class_='D(ib) Fz(18px)')
    return element.text
```

```
(Ticker,macro_start,macro_end,macro_T_interval) = Usr_input()
soup_html = html_beautifulsoup("https://finance.yahoo.com/quote/" +Ticker)
Ticker_shortN = yahoo_description(soup_html)

Please enter ticker(Default = JNJ)-->AAPL
Enter start date(Default is 5 Years ago, 2016-03-07)-->2016-03-07
Enter end date(Default = Yesterday, 2021-04-04)-->2021-03-31
Enter date interval(1d,1wk,1mo Default = 1mo)-->1mo
```

```
ret = calculate_ret(Ticker, "^GSPC", macro_start, macro_end, macro_T_interval)
ret_M = ret['^SNP']
ret_a = ret[Ticker]
ret_Mc = sm.add_constant(ret_M)
results = sm.OLS(ret_a, ret_Mc).fit()
print("Market Model")
print(results.summary())
```

| 因变量： | AAPL | R方： | 0.385 |
| :--- | :--- | :--- | :--- |
| 模型： | OLS | 调整R方： | 0.374 |
| 方法： | 最小二乘法 | F统计量： | 35.70 |
| 日期： | 2021年4月5日，星期一 | Prob (F统计量)： | 1.58e-07 |
| 时间： | 11:19:28 | 对数似然值： | 77.457 |
| 样本量： | 39 | AIC： | -150.9 |
| 残差自由度： | 38 | BIC： | -146.8 |
| 模型自由度： | 1 | | |
| 协方差类型： | 非稳健 | | |
| | 系数 | 标准误差 | t | P>|t| | [0.025 | 0.975] |
| 截距项 | 0.0186 | 0.009 | 2.071 | 0.043 | 0.001 | 0.036 |
| SNP | 1.2001 | 0.201 | 5.975 | 0.000 | 0.798 | 1.602 |
| Omnibus： | 5.668 | Durbin-Watson： | 2.150 |
| Prob(Omnibus)： | 0.059 | Jarque-Bera (JB)： | 4.945 |
| 偏度： | -0.598 | Prob(JB)： | 0.0844 |
| 峰度： | 3.989 | 条件数： | 23.3 |

```
DW = np.sum( np.diff( results.resid.values )**2.0 ) / results.ssr
DW = round(DW, 3)
```

```
##使用5%的显著性水平，我们得到dL为1.20，dU为1.41。
dL = 1.2
dU = 1.41

if DW > 0 and DW < dL:
    print("Durbin-Watson statistic(DW) is " + str(DW) + " , we have dL as 1.2, dU as 1.41. \
    \nBecause DW value is greater than zero and less than dL, our test result is positive correlation")
elif DW > dL and DW < dU:
    print("Durbin-Watson statistic(DW) is " + str(DW) + " , we have dL as 1.2, dU as 1.41. \
    \nBecause DW value is greater than dL and less than dU, our test result is inconclusive")
elif DW > dU and DW < 4 - dU:
    print("Durbin-Watson statistic(DW) is " + str(DW) + " , we have dL as 1.2, dU as 1.41. \
    \nBecause DW value is greater than dU and less than 4 - dU, our test result is no correlation")
elif DW > 4 - dU and DW < 4 - dL:
    print("Durbin-Watson statistic(DW) is " + str(DW) + " , we have dL as 1.2, dU as 1.41. \
    \nBecause DW value is greater than 4 - dU and less than 4 - dL, our test result is inconclusive")
else:
    print("Durbin-Watson statistic(DW) is " + str(DW) + " , we have dL as 1.2, dU as 1.41. \
    \nBecause DW value is greater than 4 - dL and less than 4, our test result is negative correlation")
```

Durbin-Watson statistic(DW) is 2.15 , we have dL as 1.2, dU as 1.41. Because DW value is greater than dU and less than 4 - dU, our test result is no correlation

### 16.10 自变量不相关：多重共线性

接下来我们想观察自变量之间的相关性。自变量之间的相关性越高，我们对每个自变量能在多大程度上解释因变量就越不确定。多重共线性会导致一些问题，比如膨胀回归系数，产生过小的t统计量（Kvanli等人，1992）。理想的情况是自变量之间完全没有相关性。这可以用韦恩图表示如下。

![](img/3d43132fc434376ae4bad2f2bc63ca59_467_0.png)

在此图中，任何一个自变量都不与其他自变量相交。但大多数时候并非如此。通常，自变量之间存在交集，表明存在一定程度的相关性。这可以用韦恩图表示如下。

![](img/3d43132fc434376ae4bad2f2bc63ca59_467_1.png)

带有小“x”的区域表示圆圈×1和×2之间存在多重共线性。这意味着×1和×2都在解释y的同一部分。类似地，我们可以通过小“o”看到×2和×3之间也存在多重共线性。这意味着×2和×3在解释y的同一部分。因此，我们可以看到圆圈×2在回归中作用不大，因为它解释的那部分y同样也被×1和×3解释了。

![](img/3d43132fc434376ae4bad2f2bc63ca59_468_0.png)

从上面的Excel多重共线性表中，我们可以看出，“千磅运输量”和“每次运输平均磅数”之间存在很强的多重共线性。

### 16.11 方差膨胀因子（VIF）

相关矩阵只能衡量一个自变量与另一个自变量之间的相关性，无法衡量任何一个自变量与其余所有自变量整体之间可能存在的相关性。一个称为方差膨胀因子（VIF）的统计量可以衡量任何一个自变量与其余所有自变量整体之间的相关性。研究人员将VIF = 10作为一个经验法则的临界值，用于判断一个自变量与其余所有自变量整体之间是否存在过多的相关性。每个自变量的VIF定义为

> 方差膨胀因子（VIF）

```
VIF = 1 / (1 - R^2)
```

计算每个自变量的VIF的步骤是：将每个自变量对其他自变量进行回归。在我们的例子中，需要做三次自变量回归。下一步是找到每次回归的R²，然后计算VIF。
“千磅运输量”这个自变量的VIF是2.25。得到这个数字的计算过程如下所示。

“thousands”自变量的VIF值为1.09。计算该数值的步骤如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_469_0.png)

“thousands”自变量的VIF值为2.166。计算该数值的步骤如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_469_1.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_470_0.png)

根据我们的示例的VIF计算，我们可以得出结论：我们的每个自变量与其他自变量作为一个整体之间不存在相关性问题。

### 16.12 总结

在本章中，我们分析了线性回归的六个基本假设。在每种回归情境中分析这些假设都很重要，因为当我们对回归方程进行推断时，我们假设这六个基本假设没有被严重违反。如果这些假设被违反，而我们没有意识到，那么我们的推断就可能存在严重缺陷。

## 参考文献

- Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. "Excel 2019 Power Programming With Vba.", Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. "Python for Professionals: Learning Python as a Second Language.", BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. "R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.", O'Reilly Media, 2017.

# 非参数统计

### 17.1 引言

统计数据有三种类型。这三种统计数据分别是数值型、分类型和序数型。数值型数据用于测量，例如人的身高和到纽约市的英里数。你可以对数值型数据进行数学运算，得到的结果数字是有意义的。分类型数据代表特征，例如男性或女性，以及真或假。序数型数据具有排名。例如，一次体验可以是差、一般和优秀。在本章中，我们将对序数型数据进行统计检验。

在之前的大部分章节中，我们一直关注估计分布参数，如均值和方差，并假设我们知道所处理的分布类型。在非参数统计中，这些目标和假设已经改变或无法实现。现在我们将在不对总体参数做出限制性分布假设的情况下进行检验。

通常，使用相对排名来检验概率分布是否相等。我们将首先介绍一种称为Wilcoxon秩和检验的检验方法，也称为Mann–Whitney U检验。

本章分为以下几个部分。在第17.2节，我们讨论Mann–Whitney U检验；在第17.3节，我们讨论Kruskal–Wallis检验；在第17.4节，我们讨论Spearman秩相关检验；在第17.5节，我们使用Python检验JNJ（强生）收益率的随机性；在第17.6节，我们使用Python检验MSFT（微软）收益率的随机性。最后，在第17.7节，我们对本章进行总结。

### 17.2 Mann–Whitney U检验

当无法假设样本来自正态分布总体时，Mann–Whitney U检验是一种用于两个独立样本的非参数检验。

**示例17.1** 下表显示了两个主要行业A和B中各15家公司的研发支出。使用Mann–Whitney U检验来判断这两个行业的支出是否相等。◀

| 两大行业的研发支出（单位：百万美元） | | |
| :--- | :--- | :--- |
| # | 行业A | 行业B |
| 1 | 40 | 54 |
| 2 | 41 | 52 |
| 3 | 43 | 69 |
| 4 | 46 | 70 |
| 5 | 47 | 71 |
| 6 | 53 | 72 |
| 7 | 55 | 73 |
| 8 | 56 | 76 |
| 9 | 61 | 77 |
| 10 | 63 | 78 |
| 11 | 64 | 82 |
| 12 | 68 | 83 |
| 13 | 79 | 84 |
| 14 | 80 | 88 |
| 15 | 85 | 89 |

在前面的章节中，我们曾对类似问题使用t检验，但我们必须假设抽样来自正态分布。如果我们假设这个键盘问题不服从正态分布，就不能使用t检验。我们将改用Mann–Whitney U非参数检验，因为它不假设样本来自正态分布。

我们的原假设和备择假设将是：
H₀：两个行业的研发支出相等
H₁：两个行业的研发支出不相等。

以下是Mann–Whitney U检验统计量，
$$U = n_1n_2 + \frac{n_1(n_1 + 1)}{2} - R_1$$
其中$n_1$是样本1中的观测数，$n_2$是样本2中的观测数，$R_1$是样本1的秩和，$R_2$是样本2的秩和。

可以证明，U的样本分布具有以下均值和标准差。
$$\mu_U = \sqrt{\frac{(n_1n_2)}{2}}$$
$$\sigma_U = \sqrt{\frac{n_1n_2(n_1 + n_2 + 1)}{12}}$$

此外，当两个样本的观测数$n_1$和$n_2$均超过约10个观测值时，支出排名的美元价值的分布将趋近于正态分布。

#### 17.2.1 在Microsoft Excel中计算

以下是如何在Excel中计算Mann–Whitney U检验统计量的步骤。
我们需要做的第一件事是将所有数据合并到单个列中，并使用Excel函数`RANK.AVG`为每个数字排名。

![](img/3d43132fc434376ae4bad2f2bc63ca59_473_0.png)

单元格M15是计算出的*U*统计量。单元格M16显示了双尾检验在5%显著性水平下的*Z*值。由于计算出的*Z*值超过了临界值，我们可以拒绝样本观测值来自同一总体的原假设。

##### 17.2.1.1 箱线图

以下是行业A和行业B的箱线图。箱线图支持我们拒绝样本观测值来自同一总体的原假设的结论。

![](img/3d43132fc434376ae4bad2f2bc63ca59_473_1.png)

#### 17.2.2 在R中计算

在本节中，我们将在$R$中计算Mann–Whitney $U$检验统计量。以下是计算Mann–Whitney $U$检验统计量的$R$代码及运行结果。

```r
#Feb-20-2021 10AM
IndustryA <- c(40,41,43,46,47,53,55,56,61,63,64,68,79,80,85)
IndustryB <- c(54,52,69,70,71,72,73,76,77,78,82,83,84,88,89)
wilcox.test(IndustryA, IndustryB)
```

```
wilcoxon rank sum exact test
data:  IndustryA and IndustryB
W = 46, p-value = 0.00494
alternative hypothesis: true location shift is not equal to 0
```

$R$将Mann–Whitney统计量报告为$W$。$W$的计算公式为

$$W = R_1 - \frac{n_1(n_1 + 1)}{2}$$

$p$值小于0.05，这意味着我们可以拒绝样本观测值来自同一总体的原假设。

以下是生成行业A和行业B箱线图的$R$代码。

```r
boxplot(IndustryA, IndustryB)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_474_0.png)

### 17.3 Kruskal–Wallis检验

Kruskal–Wallis检验是一种单因素方差分析的秩和检验。它是一种非参数检验，是两样本Mann–Whitney $U$检验在涉及两个以上总体情况下的推广。与单因素方差分析不同，Kruskal–Wallis检验不对总体分布做任何假设。

**示例17.2** 假设从按规模（大、中、小）分类的公司中抽取了某行业执行副总裁的简单随机样本。在保证回复的机密性后，要求这20位高管对过去3年内其董事会在制定公司总体政策方面的整体表现进行评分，评分范围为0到100，其中0表示最低评分，100表示最高评分。按公司规模分类的评分以及合并样本的排名如下所示。◀

| 大 | 中 | 小 |
|---|---|---|
| 79 | 69 | 83 |
| 96 | 78 | 66 |
| 86 | 85 | 51 |
| 88 | 62 | 94 |
| 76 | 63 | 71 |
| 91 | 73 | 61 |
| 81 | | 74 |

以下是Kruskal–Wallis检验统计量$H$。

$$H = \frac{12}{n(n+1)}\sum_{i=1}^{c}\frac{R_i^2}{n_i} - 3(n+1)$$

可以证明，$H$统计量的抽样分布近似于自由度为样本数减1的卡方分布。

#### 17.3.1 在 Microsoft Excel 中的计算

以下是在Excel中计算Kruskal–Wallis $H$检验统计量的步骤。
我们首先需要做的是将所有数据合并到单列中，并使用Excel函数$RANK.AVG$为每个数字排序。

![](img/3d43132fc434376ae4bad2f2bc63ca59_475_0.png)

$H$统计量显示在单元格O4中。$H$统计量的计算过程显示在单元格L4:L19中。L列的公式显示在M列中。临界值5.99在单元格P11中计算。$p$值0.0361在单元格P10中计算。计算得到的$H$值在单元格P8中。
由于计算出的$H$值等于6.64，大于临界值5.991，我们拒绝总体分布相同的原假设。因此，我们得出结论，这3个执行副总裁样本在评分的公司规模上存在显著差异。

##### 17.3.1.1 箱线图

以下是行业A和行业B的箱线图。箱线图支持我们拒绝样本观测值来自同一总体的原假设的假设。

![](img/3d43132fc434376ae4bad2f2bc63ca59_476_0.png)

#### 17.3.2 在 R 中的计算

在本节中，我们将在R中计算Kruskal–Wallis H检验统计量。以下是计算Kruskal–Wallis H检验统计量的R代码及代码运行结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_476_1.png)

R报告的卡方值为6.6415。这个数字与我们上面在Excel部分计算出的H检验统计量数字相同。

以下是为大、中、小行业生成箱线图的*R*代码。

![](img/3d43132fc434376ae4bad2f2bc63ca59_477_0.png)

#### 17.3.3 在 Python 中的计算

在本节中，我们将在Python中计算Kruskal–Wallis *H*检验统计量。以下是计算Kruskal–Wallis *H*检验统计量的Python代码及代码运行结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_477_1.png)

*R*报告的卡方值为6.6415。这个数字与我们上面在Excel部分计算出的*H*检验统计量数字相同。

以下是为大、中、小行业生成箱线图的R代码。

```python
#Feb-22-2021
#https://www.tutorialspoint.com/matplotlib/matplotlib_box_plot.htm
import matplotlib.pyplot as plt

## combine these different collections into a list
data_to_plot = [large, medium, small]

# Create a figure instance
fig = plt.figure()

# Create an axes instance
ax = fig.add_axes([0,0,1,1])

ax.set_xticklabels(['large','medium','small'])

# Create the boxplot
bp = ax.boxplot(data_to_plot)
plt.show()
```

/usr/local/lib/python3.6/dist-packages/numpy/core/_asarray.py:83: VisibleDeprecationWarning: Creating an ndarray from ragged nested sequences (which is a list-or-tuple of lists-or-tuples-or ndarrays with different lengths or shapes) is deprecated. If you meant to do this, you must specify 'dtype=object' when creating the ndarray.
return array(a, dtype, copy=False, order=order)

![](img/3d43132fc434376ae4bad2f2bc63ca59_478_0.png)

## 17.4 Spearman 秩相关检验

Spearman秩相关检验是一种非参数相关方法，旨在衡量两组排序数据之间关联的强度。这与另一个更广为人知的相关检验——皮尔逊相关检验不同，后者不使用排序数据。
以下是Spearman秩相关系数的公式。

$$r_s = 1 - \frac{6 \sum d^2}{n(n^2 - 1)}$$

- $d$ = 配对观测值秩次之差
- $n$ = 配对观测值的数量。

以下是皮尔逊相关系数的公式。

```math
$$r = \frac{\text{sample covariance}}{(\text{sample standard deviation of } x)(\text{sample standard deviation of } y)}$$
$$= \frac{\frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{[\frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2]^{1/2} [\frac{1}{n-1} \sum_{i=1}^{n} (y_i - \bar{y})^2]^{1/2}} = \frac{s_{xy}}{s_x s_y}$$
```

比较这两个相关公式，我们可以看出*皮尔逊相关系数*要复杂得多，计算起来也更费时费力。

两种极端情况的秩相关系数计算如下。在第一个表格中，秩次之间存在完美的正相关；也就是说，在数学能力上排名最高的学生在物理上也最好。在第二个表格中，存在完美的负相关；也就是说，在数学上排名最高的学生在物理上最差。

**完美正相关**

| 学生 | 数学能力秩次，$X$ | 物理能力秩次，$Y$ | 秩次差，$d = X - Y$ | $d^2 = (X-Y)^2$ |
| :---: | :---: | :---: | :---: | :---: |
| A | 1 | 1 | 0 | 0 |
| B | 2 | 2 | 0 | 0 |
| C | 3 | 3 | 0 | 0 |
| D | 4 | 4 | 0 | 0 |
| E | 5 | 5 | 0 | 0 |
| F | 6 | 6 | 0 | 0 |
| G | 7 | 7 | 0 | 0 |
| H | 8 | 8 | 0 | 0 |
| I | 9 | 9 | 0 | 0 |
| J | 10 | 10 | 0 | 0 |
| | | | | 0 |

**完美负相关**

| 学生 | 数学能力秩次，$X$ | 物理能力秩次，$Y$ | 秩次差，$d = X - Y$ | $d^2 = (X-Y)^2$ |
| :---: | :---: | :---: | :---: | :---: |
| A | 1 | 10 | -9 | 81 |
| B | 2 | 9 | -7 | 49 |
| C | 3 | 8 | -5 | 25 |
| D | 4 | 7 | -3 | 9 |
| E | 5 | 6 | -1 | 1 |
| F | 6 | 5 | 1 | 1 |
| G | 7 | 4 | 3 | 9 |
| H | 8 | 3 | 5 | 25 |
| I | 9 | 2 | 7 | 49 |
| J | 10 | 1 | 9 | 81 |
| | | | | 330 |

在秩次完全相关的情况下，$r_s = 1$；在完全负相关的情况下，$r_s = -1$。$r_s$值为零表示秩次之间没有相关性。

```math
$$r_s = 1 - \frac{6 \sum d^2}{n(n^2 - 1)} = 1 - \frac{6(0)}{10(10^2 - 1)} = 1$$
$$r_s = 1 - \frac{6 \sum d^2}{n(n^2 - 1)} = 1 - \frac{6(330)}{10(10^2 - 1)} = 1$$
```

以下是Spearman秩相关的检验统计量。

$$ t = \frac{r_s}{\sqrt{\frac{(1-r_s^2)}{n-2}}} $$

此检验统计量服从自由度为\( (n - 2) \)的t分布。如果\( r_s = 0.90 \)，则

$$ t = \frac{0.90}{\sqrt{\frac{(1-0.81)}{(10-2)}}} = 5.84 $$

假设我们使用双尾检验来检验总体排序数据中相关性为零的原假设，在5%显著性水平下，自由度为8的临界t值为2.306。您可以使用Excel的T.INV函数得到此结果。

```r
#Feb-24-2021
#Perfect Direct Correlation
math = c(1, 2, 3, 4, 5,6,7,8,9,10)
physics = c(1, 2, 3, 4, 5,6,7,8,9,10)

result = cor.test(math, physics, method = "spearman")

print(result)
```

Spearman's rank correlation rho
data: math and physics
S = 3.6637e-14, p-value < 2.2e-16
alternative hypothesis: true rho is not equal to 0
sample estimates:
rho 
  1

我们拒绝秩次无相关的假设，并得出结论：在数学学习能力秩次与物理学习能力秩次之间存在正线性关系。

#### 17.4.1 在 R 中的计算

在本节中，我们将在R中计算Spearman秩相关检验统计量。以下是计算Spearman秩相关检验统计量的R代码及代码运行结果。

```r
#Perfect Inverse Correlation
math = c(1, 2, 3, 4, 5,6,7,8,9,10)
physics = c(10, 9, 8, 7, 6,5,4,3,2,1)

result = cor.test(math, physics, method = "spearman")

# Print the result
print(result)
```

Spearman's rank correlation rho
data: x and y
S = 3.6637e-14, p-value < 2.2e-16
alternative hypothesis: true rho is not equal to 0
sample estimates:
rho 
  1## 17.4.2 在 Python 中进行计算

在本节中，我们将在 Python 中计算 Spearman 秩相关检验统计量。以下是用于计算 Spearman 秩相关检验统计量的 Python 代码及代码运行结果。

```python
#日期:2021年2月24日
import pandas as pd
from scipy.stats import spearmanr

#完美正相关
#创建 DataFrame
df = pd.DataFrame({'student': ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J'],
                    'math': [1,2,3,4,5,6,7,8,9,10],
                    'physics': [1,2,3,4,5,6,7,8,9,10]})

#计算 Spearman 秩相关系数及对应的 p 值
rho, p = spearmanr(df['math'], df['physics'])

print("rho")
print(rho)

print("p")
print(p)
```

rho
0.9999999999999999
p
6.646897422032013e-64

```python
#日期:2021年2月24日
import pandas as pd
from scipy.stats import spearmanr

#完美负相关
#创建 DataFrame
df = pd.DataFrame({'student': ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J'],
                    'math': [1,2,3,4,5,6,7,8,9,10],
                    'physics': [10,9,8,7,6,5,4,3,2,1]})

#计算 Spearman 秩相关系数及对应的 p 值
rho, p = spearmanr(df['math'], df['physics'])

print("rho")
print(rho)

print("p")
print(p)
```

rho
-0.9999999999999999
p
6.646897422032013e-64

```bash
pip install requests_html
```

```bash
pip install yahoo_fin
```

```bash
pip install requests
```

```bash
pip install bs4

Requirement already satisfied: bs4 in /usr/local/lib/python3.7/dist-packages (0.0.1)
Requirement already satisfied: beautifulsoup4 in /usr/local/lib/python3.7/dist-packages (from bs4) (4.6.3)
```

```python
#日期: 2021年4月11日
import numpy as np
import scipy.stats as st
from yahoo_finance.stock_info import*
from tabulate import tabulate
import requests
from bs4 import BeautifulSoup
import datetime as dt#获取当前日期
from google.colab import files
```

### 17.5 使用 Python 测试强生 (JNJ) 收益率的随机性

在本节中，我们将进行非参数游程检验，以查看强生公司 (JNJ) 5 年的每日收益率是否为随机。

```python
def run_test(data, v, alpha = 0.05):
    #获取正收益率和负收益率
    mask = data>v
    p = mask == True
    n = mask == False
    change_sin = np.logical_xor(p[:-1],p[1:])
    run = sum(change_sin)+1
    cum_sum = np.cumsum(change_sin)
    cum_sum = np.insert(cum_sum,0,0)
    #正负数之和
    n_p = sum(p)
    n_n = sum(n)
    
    
    tmp = 2 * n_p * n_n
    tmps = n_p + n_n
    
    # 期望值
    r_hat = np.float64(tmp) / tmps + 1
    # 方差
    s_r_squared = (tmp*(tmp - tmps)) / (tmps*tmps*(tmps-1))
    # 标准差
    s_r = np.sqrt(s_r_squared)
    # z 分数
    z = (sum_run - r_hat) / s_r
    # 获取正态分布表
    z_alpha = st.norm.ppf(1-alpha)
    # 检查假设
    return z, z_alpha,cum_sum,n_p,n_n,sum_run
```

```python
def html_beautifulsoup(url):
    response = requests.get(url)
    html = response.content
    
    #beautifulsoup 的 html 与源代码不同
    #查看 beautifulsoup html 以使用 find 和 findall
    soup = BeautifulSoup(html, "lxml")
    return soup
    
#soup_html: soup html 与源 html 不同
#返回股票代码的描述
def yahoo_description(soup_html):
    element = soup_html.find('h1',class_='D(ib) Fz(18px)')
    return element.text
```

```python
def user_input():
    previousday = dt.date.today()-dt.timedelta(days=1)# 获取前一天的日期
    Default_end = previousday.strftime('%Y-%m-%d') # 更改默认日期时间的格式
    years_ago = dt.date.today()-dt.timedelta(days=1825)
    Default_start = years_ago.strftime('%Y-%m-%d')
    Ticker = input('请输入股票代码(默认 = JNJ)-->') or 'JNJ'
    Start = input('请输入开始日期( ' + ' 默认 = 5年前, ' + Default_start + '-->') or Default_start
    End = input('请输入结束日期(默认 = 昨天, ' + Default_end + ' -->') or Default_end
    
    soup_html = html_beautifulsoup('https://finance.yahoo.com/quote/' + Ticker)
    stock_name = yahoo_description(soup_html)
    
    return Ticker,Start,End,stock_name
```

```python
Ticker,Start,End,stock_name = usr_input()
temp = get_data(Ticker,start_date = Start,end_date=End,index_as_date=True)['adjclose']
Ret = temp.pct_change().dropna()
z,z_alpha,cum,n_p,n_n,run = run_test(Ret.to_numpy(),0)
Ret = Ret.to_frame()
Ret.columns = ['Return']
Ret.insert(1, "runs", cum, True)
```

请输入股票代码(默认 = JNJ)-->JNJ
请输入开始日期( 默认 = 5年前, 2016-04-12)-->2016-04-12
请输入结束日期(默认 = 昨天, 2021-04-10)-->2021-04-10

```python
print('Test result for '+stock_name)
print('')
result = {'n1':[n_p],'n2':[n_n],'run':[run],'statistic':[z],'Z-score':[z_alpha]}
result = pd.DataFrame.from_dict(result)
print(tabulate(result,result.columns))
print(' ')

print ('零假设：收益率是随机的')
if z>z_alpha:
   print(f"因为我们的 Z 值大于 {z_alpha}，我们能够在 0.05 水平上拒绝零假设")
else:
   print(f"因为我们的 Z 值小于 {z_alpha}，我们不能在 0.05 水平上拒绝零假设")
```

强生公司 (Johnson & Johnson, JNJ) 测试结果

      n1    n2    run    statistic    Z-score
--  ----  ----  -----  ----------  ---------
 0   662   662    644    0.921671    1.64485

零假设：收益率是随机的
因为我们的 Z 值小于 1.6448536269514722，我们不能在 0.05 水平上拒绝零假设

```python
pd.set_option('display.max_rows', None)
print(tabulate(Ret,Ret.columns))
```

| Return Timestamp       | Return Value | runs |
|------------------------|--------------|------|
| 2016-04-13 00:00:00    | 0.0024637    | 0    |
| 2016-04-14 00:00:00    | -0.000273259 | 1    |
| 2016-04-15 00:00:00    | 0.00309545   | 2    |
| 2016-04-18 00:00:00    | 0.00680703   | 2    |
| 2016-04-19 00:00:00    | 0.0157757    | 2    |
| 2016-04-20 00:00:00    | 0.00133333   | 2    |
| 2016-04-21 00:00:00    | -8.8887e-05  | 3    |
| 2016-04-22 00:00:00    | -0.00220149  | 3    |
| 2016-04-25 00:00:00    | 0.00167693   | 4    |
| 2016-04-26 00:00:00    | -0.00528585  | 5    |
| 2016-04-27 00:00:00    | -0.00124013  | 5    |
| 2016-04-28 00:00:00    | -0.00257151  | 5    |

根据游程检验，我们无法拒绝强生公司 5 年每日收益率为随机的零假设。

| Return Timestamp       | Return Value | runs |
|------------------------|--------------|------|
| 2021-03-15 00:00:00    | 0.00513779   | 634  |
| 2021-03-16 00:00:00    | 0.00592194   | 634  |
| 2021-03-17 00:00:00    | -0.00371811  | 635  |
| 2021-03-18 00:00:00    | -0.00186604  | 635  |
| 2021-03-19 00:00:00    | -0.00403588  | 635  |
| 2021-03-22 00:00:00    | 0.00287432   | 636  |
| 2021-03-23 00:00:00    | -0.000934541 | 637  |
| 2021-03-24 00:00:00    | 0.0097287    | 638  |
| 2021-03-25 00:00:00    | 0.000370561  | 638  |
| 2021-03-26 00:00:00    | 0.0018528    | 638  |
| 2021-03-29 00:00:00    | 0.00673013   | 638  |
| 2021-03-30 00:00:00    | -0.00620332  | 639  |
| 2021-03-31 00:00:00    | -0.00399969  | 639  |
| 2021-04-01 00:00:00    | -0.000403588 | 639  |
| 2021-04-05 00:00:00    | 0.00368477   | 640  |
| 2021-04-06 00:00:00    | -0.000244712 | 641  |
| 2021-04-07 00:00:00    | 0.00134648   | 642  |
| 2021-04-08 00:00:00    | -0.00391174  | 643  |
| 2021-04-09 00:00:00    | -0.0105541   | 643  |

```python
Ret.to_csv('Return.csv')
files.download('Return.csv')
print ("文件已下载到你电脑的'下载'文件夹中。")
```

文件已下载到你电脑的'下载'文件夹中。

```python
Ticker,Start,End,stock_name = usr_input()
temp = get_data(Ticker,start_date = Start,end_date=End,index_as_date=True)['adjclose']
Ret = temp.pct_change().dropna()
z,z_alpha,cum,n_p,n_n,run = run_test(Ret.to_numpy(),0)
Ret = Ret.to_frame()
Ret.columns = ['Return']
Ret.insert(1, "runs", cum, True)
```

请输入股票代码(默认 = JNJ)-->MSFT
请输入开始日期( 默认 = 5年前, 2016-04-12)-->2016-04-12
请输入结束日期(默认 = 昨天, 2021-04-10)-->2021-04-10

以下 Python 命令打印出 5 年的每日收益率，并将收益率保存为 CSV 文件。

### 17.6 使用 Python 测试微软 (MSFT) 收益率的随机性

在本节中，我们将进行非参数游程检验，以查看微软公司 (MSFT) 5 年的每日收益率是否为随机。

```python
print("Test result for "+stock_name)
print('')
result = {'n1':[n_p],'n2':[n_n],'run':[run],'statistic':[z],'Z-score':[z_alpha]}
result = pd.DataFrame.from_dict(result)
print(tabulate(result,result.columns))
print('')
print ('零假设：收益率是随机的')
if z>z_alpha:
    print(f"因为我们的 Z 值大于 {z_alpha}，我们能够在 0.05 水平上拒绝零假设")
else:
   print(f"因为我们的 Z 值小于 {z_alpha}，我们不能在 0.05 水平上拒绝零假设")
```

微软公司 (Microsoft Corporation, MSFT) 测试结果

      n1    n2    run    statistic    Z-score
----- ---- ----- ----------- ---------
    0   700   700         687    3.75255    1.64485

零假设：收益率是随机的
因为我们的 Z 值大于 1.6448536269514722，我们能够在 0.05 水平上拒绝零假设

```python
pd.set_option('display.max_rows', None)
print(tabulate(Ret,Ret.columns))
```

| Return Timestamp       | Return Value | runs |
|------------------------|--------------|------|
| 2016-04-13 00:00:00    | 0.0128808    | 0    |
| 2016-04-14 00:00:00    | 0.00818706   | 0    |
| 2016-04-15 00:00:00    | 0.00523845   | 0    |
| 2016-04-18 00:00:00    | 0.0145552    | 1    |
| 2016-04-19 00:00:00    | -0.00180028  | 1    |
| 2016-04-20 00:00:00    | -0.0141669   | 1    |
| 2016-04-21 00:00:00    | -0.007117101 | 2    |
| 2016-04-25 00:00:00    | -0.00637288  | 3    |
| 2016-04-26 00:00:00    | -0.00603232  | 4    |
| 2016-04-27 00:00:00    | -0.00921202  | 5    |
| 2016-04-28 00:00:00    | -0.0204661   | 5    |
| 2016-04-29 00:00:00    | -0.008601256 | 5    |

根据游程检验，我们可以拒绝微软公司 5 年每日收益率为随机的零假设。强生的收益率是随机的，而微软的收益率不是随机的；这可能是由于它们来自不同的行业。

以下 Python 命令打印出 5 年的每日收益率，并将收益率保存为 CSV 文件。

| Date/Time              | Return Value | runs |
|------------------------|--------------|------|
| 2020-07-02 00:00:00    | 0.00762094   | 576  |
| 2020-07-06 00:00:00    | 0.0215262    | 576  |
| 2020-07-07 00:00:00    | -0.0030706   | 577  |
| 2020-07-08 00:00:00    | 0.007900093  | 578  |
| 2020-07-09 00:00:00    | -0.0018029   | 579  |
| 2020-07-10 00:00:00    | -0.0068856   | 579  |
| 2020-07-13 00:00:00    | -0.0281352   | 580  |
| 2020-07-14 00:00:00    | -0.00148797  | 581  |
| 2020-07-15 00:00:00    | 0.0039036    | 581  |
| 2020-07-16 00:00:00    | -0.0160038   | 581  |
| 2020-07-17 00:00:00    | -0.0010006   | 581  |
| 2020-07-20 00:00:00    | 0.0289812    | 582  |
| 2020-07-21 00:00:00    | 0.0134502    | 583  |
| 2020-07-22 00:00:00    | 0.0143712    | 584  |

```python
Ret.to_csv('Return.csv')
files.download('Return.csv')
print ("文件已下载到你电脑的'下载'文件夹中。")
```

文件已下载到你电脑的'下载'文件夹中。

### 17.7 总结

在本章中，我们讨论了三种不需要假设总体分布服从正态性的统计检验。这些检验被称为非参数统计检验。这三种检验分别是曼-惠特尼 *U* 检验、克鲁斯卡尔-沃利斯检验和斯皮尔曼等级相关检验。

## 参考文献

Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With Vba.”, Wiley, 2019.
Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
Telles, Matt. “Python for Professionals: Learning Python as a Second Language.”, BPB Publications, 2019.
Wickham, Hadley and Grolemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.”, O’Reilly Media, 2017.

## 时间序列：分析、建模与预测

# 18

### 18.1 引言

在统计学中，数据分为两种：横截面数据和时间序列数据。时间序列数据是随时间记录的数据。横截面数据则与特定时间点相关。在本章中，我们将探讨时间序列数据的具体问题。
时间序列数据可以分解为四个组成部分：

1. 长期趋势分量，$T$
2. 循环分量，$C$
3. 季节性分量，$S$
4. 不规则分量，$I$。

这四个分量可以表示为加法模型

$x = T + C + S + I$

或乘法模型

$x = T * C * S * I$

时间序列数据可能剧烈波动，这主要是由这四个分量引起的。在下一节中，我们将讨论如何使用移动平均法来减少与季节性和不规则性相关的波动影响。
本章分为以下几个部分。第18.2节讨论移动平均，第18.3节讨论线性趋势，第18.4节讨论指数平滑。最后，在第18.5节，我们对本章进行总结。

### 18.2 移动平均

我们将使用强生公司（J&J）2011-2020年的季度每股收益数据来展示如何计算移动平均。
计算4点移动平均的公式为

$M_t = \frac{Y_{t-3} + Y_{t-2} + Y_{t-1} + Y}{4}$

我们从第4期开始计算。第4期的计算如下

$M_4 = \frac{Y_1 + Y_2 + Y_3 + Y_4}{4} = \frac{1.35 + 1.28 + 1.24 + 1.13}{4} = 1.25$

![](img/3d43132fc434376ae4bad2f2bc63ca59_487_0.png)

#### 18.2.1 Excel中的移动平均

##### 18.2.1.1 数据分析

在本节中，我们将使用数据分析工具来计算移动平均并生成移动平均图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_487_1.png)

从数据分析中选择移动平均选项，如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_487_2.png)

按照下图所示填写 *移动平均* 屏幕。

![](img/3d43132fc434376ae4bad2f2bc63ca59_488_0.png)

按下 *确定* 按钮后，将显示 *移动平均* 对话框，如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_488_1.png)

如上所示，*移动平均* 对话框将移动平均计算放在F列，并将移动平均图放在单元格H2处。移动平均计算从第4期开始，并使用了 *AVERAGE* Excel公式。请执行以下操作将图表中的x轴更改为日期。

1.  右键单击图表，然后单击 *选择数据*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_489_0.png)

2.  单击 *水平* 部分下的 *编辑* 按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_489_1.png)

3.  选择日期列。

![](img/3d43132fc434376ae4bad2f2bc63ca59_490_0.png)

4.  单击确定按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_490_1.png)

下图显示了生成的具有日期x轴的移动平均图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_491_0.png)

##### 18.2.1.2 移动平均趋势图

在本节中，我们将创建一个移动平均趋势图。

1.  选择每股收益数据，然后在“插入”选项卡中单击“插入折线图或面积图”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_491_1.png)

2.  在 *图表设计* 选项卡中单击 *更多趋势线选项*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_492_0.png)

3.  在 *趋势线选项* 屏幕中，选择 *移动平均*，将周期设置为4，并将自定义设置为4。

![](img/3d43132fc434376ae4bad2f2bc63ca59_492_1.png)

4.  在 *填充与线条* 部分，将 *颜色* 设置为橙色。

![](img/3d43132fc434376ae4bad2f2bc63ca59_493_0.png)

5.  现在我们将x轴设置为日期。右键单击图表，然后单击 *选择数据*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_493_1.png)

6.  单击水平部分下的 *编辑* 按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_493_2.png)

7.  选择日期范围。

![](img/3d43132fc434376ae4bad2f2bc63ca59_494_0.png)

以下是强生公司的移动平均趋势图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_494_1.png)

#### 18.2.2 R语言中的移动平均

在本节中，我们将在R中计算并绘制强生公司的移动平均。

![](img/3d43132fc434376ae4bad2f2bc63ca59_495_0.png)

我们需要R的TTR和ggplot2库来计算和绘制移动平均；这在第4行和第6行中有所指示。日期和每股收益在第9行和第11行中作为向量输入。TTR库使用数据框；因此，日期和每股收益在第17行中被转换为数据框。数据框没有字段名；因此，在第18行创建了数据框名称。

![](img/3d43132fc434376ae4bad2f2bc63ca59_495_1.png)

TTR的SMA函数在第23行用于计算移动平均。结果被放入数据框的 *EPS_MA4* 列中。第25行的“df”显示了数据框的内容。该行显示 *Date* 的类型为“date”，而 *EPS* 和 *EPS_MA4* 的类型为double。

以下R命令使用数据框绘制每股收益和移动平均数据。

```
29 - r
30 - p1 <- ggplot(df , aes(x = Date))
31 - p1 <- p1 + geom_line(aes(y = EPS_MA4, color = "EPS_MA4"), group = 1)
32 - p1 <- p1 + geom_line(aes(y = EPS, color = "EPS"), group = 1)
33 - p1 <- p1 + theme_minimal()
34 - p1 <- p1 + theme(legend.position = "top")
35 - p1 <- p1 + labs(title = "Moving averages")
36 - p1 <- p1 + labs(color = "Legend")
37 - p1
```

#### 18.2.3 Python中的移动平均

在本节中，我们将在Python中计算并绘制强生公司的移动平均。
每股收益数据首先作为列表输入。

```
python
import pandas as pd

#Enter data as lists
Date = ["2011-04-19","2011-07-19","2011-10-18","2012-01-24","2012-04-17","2012-07-17","2012-10-16","2013-01-22","2013-04-16","2013-07-16", "2013-10-15","2014-01-21","2014-04-15","2014-07-15","2014-10-14","2015-01-20","2015-04-14","2015-07-14","2015-10-13","2016-01-26", "2016-04-19","2016-07-19","2016-10-18","2017-01-24","2017-04-18","2017-07-18","2017-10-17","2018-01-23","2018-04-17","2018-07-17", "2018-10-16","2019-01-15","2019-04-16","2019-07-16","2019-10-15","2020-01-14","2020-04-14","2020-07-14","2020-10-13","2021-01-26"]

EPS = [1.39, 1.29, 1.24, 1.15, 1.37, 1.3, 1.25, 1.19, 1.44, 1.48, 1.38, 1.24, 1.34, 1.68, 1.49, 1.5, 1.27, 1.56, 1.71, 1.45, 1.44,
    1.68, 1.74, 1.66, 1.58, 1.83, 1.9, 1.74, 2.06, 2.12, 1.95, 1.97, 2.1, 1.58, 2.12, 2.18, 1.8, 1.83, 2.1, 1.97, 2.12, 1.891]
```

然后将列表转换为数据框。许多Python功能要求数据以数据框形式存在。

```
python
[20] #Convert the lists to a data frame
     df = pd.DataFrame(EPS,Date)
     #during conversion a data frame do not have column names
     df.columns = ['EPS']
     #first few months of data frame
     print(df)
```

*rolling* 函数用于计算移动平均。

```
[21] #calculate moving average
df['EPS'].rolling(window=4).mean()

2011-04-19          NaN
2011-07-19          NaN
2011-10-18          NaN
2012-04-17    1.250000
2012-04-17    1.255000
2012-10-16    1.262500
2012-10-16    1.262500
2013-01-22    1.277500
2013-04-16    1.296000
2013-07-16    1.340000
2013-10-15    1.367500
2014-01-21    1.384000
2014-04-15    1.405000
2014-07-15    1.430000
2014-10-14    1.465000
2015-01-20    1.492500
2015-04-14    1.501250
2015-07-14    1.510000
2016-01-26    1.538750
2016-01-26    1.550000
2016-04-19    1.580000
2016-07-19    1.602500
2016-10-18    1.635000
2017-01-17    1.652500
2017-04-18    1.707500
2017-07-18    1.730000
2017-10-17    1.762500
2018-01-23    1.825000
2018-04-17    1.882500
2018-07-17    1.932500
2018-10-16    1.987500
2019-01-22    2.045000
2019-04-16    2.055000
2019-07-16    2.175000
2019-10-15    2.193750
2020-01-22    2.170000
2020-07-21    2.225000
2020-07-16    1.991250
2020-10-13    2.012500
2021-01-20    2.013750

Name: EPS, dtype: float64
```

下面的Python代码将每股收益和移动平均每股收益一起绘制。

```
[23] #plot EPS and moving averages together
df['EPS'].plot(figsize=(10, 6))
df['EPS'].rolling(window=4).mean().plot()

<matplotlib.axes._subplots.AxesSubplot at 0x7f25eb1fe418>
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_497_0.png)

#### 18.2.4 数据来源

#### 18.2.4.1 [https://www.alphavantage.co/](https://www.alphavantage.co/)

强生公司每股收益数据的数据来源是 [https://www.alphavantage.co/](https://www.alphavantage.co/)。

![](img/3d43132fc434376ae4bad2f2bc63ca59_497_1.png)

它免费使用，但限制为每分钟5个API调用，每天500次调用。不过这个限制足以让你判断是否需要购买高级版本。

### 18.3 线性趋势

在本节中，我们将分析预期随时间线性变化的时间序列数据。我们将分析福特、宝马和雷克萨斯的汽车销量。

![](img/3d43132fc434376ae4bad2f2bc63ca59_498_0.png)

#### 18.3.1 Excel中的线性趋势分析

##### 18.3.1.1 Excel的TREND函数

我们将使用Excel的`TREND`函数来计算趋势线的数据。要使用`TREND`函数，你需要选择趋势数据的范围。

![](img/3d43132fc434376ae4bad2f2bc63ca59_498_1.png)

接下来要做的是，首先将销量范围作为第一个参数输入，年份作为第二个参数输入。

| 索引 | 年份 | 销量（单位） | 增长率 | 市场份额 | 趋势 |
|-------|------|---------------|--------|--------------|-------|
| 1 | 1995 | 3,180,549 | | 0 | B29 |
| 2 | 1996 | 3,181,378 | 0.03 | 21.1 | |
| 3 | 1997 | 3,212,698 | 0.98 | 21.2 | |
| 4 | 1998 | 3,288,544 | 2.36 | 21.2 | |
| 5 | 1999 | 3,414,169 | 3.82 | 20.2 | |
| 6 | 2000 | 3,457,996 | 1.28 | 19.9 | |
| 7 | 2001 | 3,294,190 | -4.74 | 19.2 | |
| 8 | 2002 | 2,990,472 | -9.22 | 17.8 | |
| 9 | 2003 | 2,886,575 | -3.47 | 17.31 | |
| 10 | 2004 | 2,766,025 | -4.18 | 16.35 | |
| 11 | 2005 | 2,634,041 | -4.77 | 15.5 | |
| 12 | 2006 | 2,415,059 | -8.31 | 14.58 | |
| 13 | 2007 | 2,087,048 | -13.58 | 12.92 | |
| 14 | 2008 | 1,680,321 | -19.49 | 12.69 | |
| 15 | 2009 | 1,440,653 | -14.26 | 13.81 | |
| 16 | 2010 | 1,752,511 | 21.65 | 15.12 | |
| 17 | 2011 | 2,057,210 | 17.39 | 16.1 | |
| 18 | 2012 | 2,160,838 | 5.04 | 14.91 | |
| 19 | 2013 | 2,403,542 | 11.23 | 15.42 | |
| 20 | 2014 | 2,376,841 | -1.11 | 14.38 | |
| 21 | 2015 | 2,501,855 | 5.26 | 14.32 | |
| 22 | 2016 | 2,487,487 | -0.57 | 14.18 | |
| 23 | 2017 | 2,464,041 | -0.94 | 14.29 | |
| 24 | 2018 | 2,381,635 | -3.34 | 13.74 | |
| 25 | 2019 | 2,293,984 | -3.68 | 13.42 | |
| 26 | 2020 | 1,929,298 | -15.9 | 13.24 | |
| 来源：https://carsalesbase.com/us-ford/ |

*TREND*函数返回一个包含趋势数据的动态数组。

| 索引 | 年份 | 销量（单位） | 增长率 | 市场份额 | 趋势 |
|-------|------|---------------|--------|--------------|-------|
| 1 | 1995 | 3,180,549 | | 0 | 3,218,668 |
| 2 | 1996 | 3,181,378 | 0.03 | 21.1 | 3,181,282 |
| 3 | 1997 | 3,212,698 | 0.98 | 21.2 | 3,143,896 |
| 4 | 1998 | 3,288,544 | 2.36 | 21.2 | 3,106,510 |
| 5 | 1999 | 3,414,169 | 3.82 | 20.2 | 3,069,124 |
| 6 | 2000 | 3,457,996 | 1.28 | 19.9 | 3,031,738 |
| 7 | 2001 | 3,294,190 | -4.74 | 19.2 | 2,994,352 |
| 8 | 2002 | 2,990,472 | -9.22 | 17.8 | 2,956,966 |
| 9 | 2003 | 2,886,575 | -3.47 | 17.31 | 2,919,580 |
| 10 | 2004 | 2,766,025 | -4.18 | 16.35 | 2,882,194 |
| 11 | 2005 | 2,634,041 | -4.77 | 15.5 | 2,844,808 |
| 12 | 2006 | 2,415,059 | -8.31 | 14.58 | 2,807,422 |
| 13 | 2007 | 2,087,048 | -13.58 | 12.92 | 2,770,036 |
| 14 | 2008 | 1,680,321 | -19.49 | 12.69 | 2,732,650 |
| 15 | 2009 | 1,440,653 | -14.26 | 13.81 | 2,695,264 |
| 16 | 2010 | 1,752,511 | 21.65 | 15.12 | 2,657,878 |
| 17 | 2011 | 2,057,210 | 17.39 | 16.1 | 2,620,492 |
| 18 | 2012 | 2,160,838 | 5.04 | 14.91 | 2,583,106 |
| 19 | 2013 | 2,403,542 | 11.23 | 15.42 | 2,545,720 |
| 20 | 2014 | 2,376,841 | -1.11 | 14.38 | 2,508,334 |
| 21 | 2015 | 2,501,855 | 5.26 | 14.32 | 2,470,948 |
| 22 | 2016 | 2,487,487 | -0.57 | 14.18 | 2,433,562 |
| 23 | 2017 | 2,464,041 | -0.94 | 14.29 | 2,396,176 |
| 24 | 2018 | 2,381,635 | -3.34 | 13.74 | 2,358,790 |
| 25 | 2019 | 2,293,984 | -3.68 | 13.42 | 2,321,404 |
| 26 | 2020 | 1,929,298 | -15.9 | 13.24 | 2,284,018 |
| 来源：https://carsalesbase.com/us-ford/ |

### 18.3 线性趋势

以下是宝马和雷克萨斯的销售趋势数据。

![](img/3d43132fc434376ae4bad2f2bc63ca59_500_0.png)

##### 18.3.1.2 Excel线性趋势图

Excel具有趋势图。其中一种可用的趋势图类型是线性趋势。以下是为福特的销售数据创建线性趋势图的步骤。首先，选择销售数据，然后在“插入”选项卡中点击“插入折线图或面积图”。

| 索引 | 年份 | 销量（单位） | 增长率 | 市场份额 | 索引 | 年份 | 销量（单位） | 增长率 | 市场份额 |
|-------|------|---------------|--------|--------------|-------|------|---------------|--------|--------------|
| 1 | 1995 | 3,180,549 | 0.03 | 21.1 | 1 | 1995 | 93,063 | 0.03 | 0.59 |
| 2 | 1996 | 3,181,378 | 0.03 | 21.1 | 2 | 1996 | 81,472 | -12.57 | 0.51 |
| 3 | 1997 | 3,212,698 | 0.98 | 21.2 | 3 | 1997 | 97,993 | 19.8 | 0.61 |
| 4 | 1998 | 3,288,544 | 2.36 | 21.2 | 4 | 1998 | 159,200 | 62.5 | 1 |
| 5 | 1999 | 3,414,169 | 3.82 | 20.2 | 5 | 1999 | 169,000 | 6.1 | 1 |
| 6 | 2000 | 3,457,996 | 1.28 | 19.9 | 6 | 2000 | 205,000 | 21.3 | 1.2 |
| 7 | 2001 | 3,294,190 | -4.74 | 19.2 | 7 | 2001 | 239,983 | 17.1 | 1.3 |
| 8 | 2002 | 2,990,472 | -9.22 | 17.8 | 8 | 2002 | 256,622 | 6.94 | 1.44 |
| 9 | 2003 | 2,886,575 | -3.47 | 17.31 | 9 | 2003 | 240,859 | -6.14 | 1.54 |
| 10 | 2004 | 2,766,025 | -4.18 | 16.35 | 10 | 2004 | 260,079 | 7.98 | 1.57 |
| 11 | 2005 | 2,634,041 | -4.77 | 15.5 | 11 | 2005 | 266,200 | 2.35 | 1.66 |
| 12 | 2006 | 2,415,059 | -8.31 | 14.58 | 12 | 2006 | 274,432 | 3.09 | 1.82 |
| 13 | 2007 | 2,087,048 | -13.58 | 12.92 | 13 | 2007 | 293,795 | 7.06 | 1.89 |
| 14 | 2008 | 1,680,321 | -19.49 | 12.69 | 14 | 2008 | 249,113 | -15.21 | 1.88 |
| 15 | 2009 | 1,440,653 | -14.26 | 13.81 | 15 | 2009 | 196,502 | -21.12 | 1.88 |
| 16 | 2010 | 1,752,511 | 21.65 | 15.12 | 16 | 2010 | 220,113 | 12.02 | 1.9 |
| 17 | 2011 | 2,057,210 | 17.39 | 16.1 | 17 | 2011 | 247,907 | 12.63 | 1.94 |
| 18 | 2012 | 2,160,859 | 5.04 | 14.91 | 18 | 2012 | 281,460 | 13.53 | 1.94 |
| 19 | 2013 | 2,403,542 | 11.23 | 15.42 | 19 | 2013 | 309,280 | 9.88 | 1.98 |
| 20 | 2014 | 2,376,841 | -1.11 | 14.38 | 20 | 2014 | 339,738 | 9.85 | 2.06 |
| 21 | 2015 | 2,501,855 | 5.26 | 14.32 | 21 | 2015 | 346,023 | 1.85 | 1.98 |
| 22 | 2016 | 2,487,487 | -0.57 | 14.18 | 22 | 2016 | 313,174 | -9.49 | 1.79 |
| 23 | 2017 | 2,464,041 | -0.94 | 14.29 | 23 | 2017 | 305,685 | -2.39 | 1.77 |
| 24 | 2018 | 2,381,635 | -3.34 | 13.74 | 24 | 2018 | 311,014 | 1.74 | 1.79 |
| 25 | 2019 | 2,293,984 | -3.68 | 13.42 | 25 | 2019 | 324,826 | 4.44 | 1.9 |
| 26 | 2020 | 1,929,298 | -15.9 | 13.24 | 26 | 2020 | 278,732 | -14.19 | 1.91 |

接下来，选中图表后，在“图表设计”选项卡中点击“线性趋势”。

![](img/3d43132fc434376ae4bad2f2bc63ca59_501_0.png)

| 索引 | 年份 | 销量（单位） | 增长率 | 市场份额 | 索引 | 年份 | 销量（单位） | 增长率 | 市场份额 | 销量（单位） | 增长率 | 市场份额 |
|-------|------|---------------|--------|--------------|-------|------|---------------|--------|--------------|---------------|--------|--------------|
| 1 | 1995 | 3,180,549 | 0.03 | 21.1 | 1 | 1995 | 93,063 | 0.03 | 0.59 | 93,063 | 0.03 | 0.59 |
| 2 | 1996 | 3,181,378 | 0.03 | 21.1 | 2 | 1996 | 81,472 | -12.57 | 0.51 | 81,472 | -12.57 | 0.51 |
| 3 | 1997 | 3,212,698 | 0.98 | 21.2 | 3 | 1997 | 97,993 | 19.8 | 0.61 | 97,993 | 19.8 | 0.61 |
| 4 | 1998 | 3,288,544 | 2.36 | 21.2 | 4 | 1998 | 159,200 | 62.5 | 1 | 159,200 | 62.5 | 1 |
| 5 | 1999 | 3,414,169 | 3.82 | 20.2 | 5 | 1999 | 169,000 | 6.1 | 1 | 169,000 | 6.1 | 1 |
| 6 | 2000 | 3,457,996 | 1.28 | 19.9 | 6 | 2000 | 205,000 | 21.3 | 1.2 | 205,000 | 21.3 | 1.2 |
| 7 | 2001 | 3,294,190 | -4.74 | 19.2 | 7 | 2001 | 239,983 | 17.1 | 1.3 | 239,983 | 17.1 | 1.3 |
| 8 | 2002 | 2,990,472 | -9.22 | 17.8 | 8 | 2002 | 256,622 | 6.94 | 1.44 | 256,622 | 6.94 | 1.44 |
| 9 | 2003 | 2,886,575 | -3.47 | 17.31 | 9 | 2003 | 240,859 | -6.14 | 1.54 | 240,859 | -6.14 | 1.54 |
| 10 | 2004 | 2,766,025 | -4.18 | 16.35 | 10 | 2004 | 260,079 | 7.98 | 1.57 | 260,079 | 7.98 | 1.57 |
| 11 | 2005 | 2,634,041 | -4.77 | 15.5 | 11 | 2005 | 266,200 | 2.35 | 1.66 | 266,200 | 2.35 | 1.66 |
| 12 | 2006 | 2,415,059 | -8.31 | 14.58 | 12 | 2006 | 274,432 | 3.09 | 1.82 | 274,432 | 3.09 | 1.82 |
| 13 | 2007 | 2,087,048 | -13.58 | 12.92 | 13 | 2007 | 293,795 | 7.06 | 1.89 | 293,795 | 7.06 | 1.89 |
| 14 | 2008 | 1,680,321 | -19.49 | 12.69 | 14 | 2008 | 249,113 | -15.21 | 1.88 | 249,113 | -15.21 | 1.88 |
| 15 | 2009 | 1,440,653 | -14.26 | 13.81 | 15 | 2009 | 196,502 | -21.12 | 1.88 | 196,502 | -21.12 | 1.88 |
| 16 | 2010 | 1,752,511 | 21.65 | 15.12 | 16 | 2010 | 220,113 | 12.02 | 1.9 | 220,113 | 12.02 | 1.9 |
| 17 | 2011 | 2,057,210 | 17.39 | 16.1 | 17 | 2011 | 247,907 | 12.63 | 1.94 | 247,907 | 12.63 | 1.94 |
| 18 | 2012 | 2,160,859 | 5.04 | 14.91 | 18 | 2012 | 281,460 | 13.53 | 1.94 | 281,460 | 13.53 | 1.94 |
| 19 | 2013 | 2,403,542 | 11.23 | 15.42 | 19 | 2013 | 309,280 | 9.88 | 1.98 | 309,280 | 9.88 | 1.98 |
| 20 | 2014 | 2,376,841 | -1.11 | 14.38 | 20 | 2014 | 339,738 | 9.85 | 2.06 | 339,738 | 9.85 | 2.06 |
| 21 | 2015 | 2,501,855 | 5.26 | 14.32 | 21 | 2015 | 346,023 | 1.85 | 1.98 | 346,023 | 1.85 | 1.98 |
| 22 | 2016 | 2,487,487 | -0.57 | 14.18 | 22 | 2016 | 313,174 | -9.49 | 1.79 | 313,174 | -9.49 | 1.79 |
| 23 | 2017 | 2,464,041 | -0.94 | 14.29 | 23 | 2017 | 305,685 | -2.39 | 1.77 | 305,685 | -2.39 | 1.77 |
| 24 | 2018 | 2,381,635 | -3.34 | 13.74 | 24 | 2018 | 311,014 | 1.74 | 1.79 | 311,014 | 1.74 | 1.79 |
| 25 | 2019 | 2,293,984 | -3.68 | 13.42 | 25 | 2019 | 324,826 | 4.44 | 1.9 | 324,826 | 4.44 | 1.9 |
| 26 | 2020 | 1,929,298 | -15.9 | 13.24 | 26 | 2020 | 278,732 | -14.19 | 1.91 | 278,732 | -14.19 | 1.91 |

我们的下一个任务是将 x 轴更改为年份。为此，请选中图表并单击鼠标右键，然后选择 *选择数据*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_502_0.png)

接下来，单击 *编辑* 按钮。

![](img/3d43132fc434376ae4bad2f2bc63ca59_502_1.png)

然后选择年份数据。

| 索引 | 年份 | 销量（台） | 增长率 | 市场份额 | 索引 | 年份 | 销量（台） | 增长率 | 市场份额 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1995 | 3,180,549 | - | 0.59 | 1 | 1995 | 93,309 | 10.03 | 0.59 |
| 2 | 1996 | 3,181,378 | 0.03 | 0.7 | 2 | 1996 | 105,761 | 13.34 | 0.7 |
| 3 | 1997 | 3,212,698 | 0.98 | 0.81 | 3 | 1997 | 122,468 | 15.8 | 0.81 |
| 4 | 1998 | 3,288,544 | 2.36 | 0.85 | 4 | 1998 | 122,468 | - | 0.85 |
| 5 | 1999 | 3,414,169 | 3.82 | 0.92 | 5 | 1999 | 122,468 | - | 0.92 |
| 6 | 2000 | 3,457,996 | 1.28 | 1.09 | 6 | 2000 | 122,468 | - | 1.09 |
| 7 | 2001 | 3,294,190 | -4.74 | 1.24 | 7 | 2001 | 122,468 | - | 1.24 |
| 8 | 2002 | 2,990,472 | -9.22 | 1.53 | 8 | 2002 | 122,468 | - | 1.53 |
| 9 | 2003 | 2,886,575 | -3.47 | 1.44 | 9 | 2003 | 122,468 | - | 1.44 |
| 10 | 2004 | 2,766,025 | -4.18 | 1.54 | 10 | 2004 | 122,468 | - | 1.54 |
| 11 | 2005 | 2,638,541 | -4.61 | 1.37 | 11 | 2005 | 122,468 | - | 1.37 |
| 12 | 2006 | 2,413,059 | -8.54 | 1.67 | 12 | 2006 | 122,468 | - | 1.67 |
| 13 | 2007 | 1,837,048 | -23.87 | 1.82 | 13 | 2007 | 122,468 | - | 1.82 |
| 14 | 2008 | 1,680,321 | -8.53 | 1.88 | 14 | 2008 | 122,468 | - | 1.88 |
| 15 | 2009 | 1,440,653 | -14.26 | 1.88 | 15 | 2009 | 122,468 | - | 1.88 |
| 16 | 2010 | 1,752,511 | 21.65 | 1.9 | 16 | 2010 | 122,468 | - | 1.9 |
| 17 | 2011 | 2,057,210 | 17.39 | 1.94 | 17 | 2011 | 122,468 | - | 1.94 |
| 18 | 2012 | 2,160,859 | 5.04 | 1.94 | 18 | 2012 | 281,460 | 13.53 | 1.94 |
| 19 | 2013 | 2,403,542 | 11.23 | 1.98 | 19 | 2013 | 309,280 | 9.88 | 1.98 |
| 20 | 2014 | 2,376,841 | -1.11 | 2.06 | 20 | 2014 | 339,738 | 9.85 | 2.06 |
| 21 | 2015 | 2,501,855 | 5.26 | 1.98 | 21 | 2015 | 346,023 | 1.85 | 1.98 |
| 22 | 2016 | 2,487,487 | -0.57 | 1.79 | 22 | 2016 | 313,174 | -9.49 | 1.79 |
| 23 | 2017 | 2,464,041 | -0.94 | 1.77 | 23 | 2017 | 305,685 | -2.39 | 1.77 |
| 24 | 2018 | 2,381,635 | -3.34 | 1.79 | 24 | 2018 | 311,014 | 1.74 | 1.79 |
| 25 | 2019 | 2,293,984 | -3.68 | 1.9 | 25 | 2019 | 324,826 | 4.44 | 1.9 |
| 26 | 2020 | 1,929,298 | -15.9 | 13.24 | 26 | 2020 | 278,732 | -14.19 | 1.91 |
| 来源：https://carsalesbase.com/us-ford/ | | | | | | 来源：https://carsalesbase.com/us-BMW/ | | | |

接下来，对宝马和雷克萨斯的销售数据执行相同的步骤。
以下是福特、宝马和雷克萨斯销售数据的 *线性趋势* 图。

![](img/3d43132fc434376ae4bad2f2bc63ca59_503_0.png)

从三个趋势图中，我们可以看出福特的销量从 1995 年到 2019 年呈下降趋势，而宝马和雷克萨斯的销量在同一时期（1995 年至 2019 年）呈上升趋势。宝马和雷克萨斯在 2008 年和 2009 年的销量下降趋势是由于 2008 年的严重经济衰退。

##### 18.3.1.3 数据来源

https://carsalesbase.com/

汽车销售数据的来源是 https://carsalesbase.com/。使用 Power Query 来检索销售数据。以下是检索福特销售数据的 M 代码。

![](img/3d43132fc434376ae4bad2f2bc63ca59_504_0.png)

以下是检索宝马销售数据的 M 代码。

![](img/3d43132fc434376ae4bad2f2bc63ca59_504_1.png)

以下是检索雷克萨斯销售数据的 M 代码。

![](img/3d43132fc434376ae4bad2f2bc63ca59_504_2.png)

#### 18.3.2 在 R 中进行线性趋势分析

以下是在 R 中对福特、宝马和雷克萨斯的销售趋势数据进行线性趋势分析的代码。

##### 18.3.2.1 在 R 中分析福特销售数据的线性趋势

以下 R 代码将福特的销售数据作为向量输入。它还根据年份和销量变量创建了一个数据框变量。

```r
#日期：2021年3月1日
#将数据输入为向量
years_x <- c(1995,1996,1997,1998,1999,2000,2001,2002,2003,2004,2005,2006,2007,2008,2009,2010,2011,2012,2013,2014,2015,2016,2017,2018,2019,2020)
sales_y <- c(3180549,3181378,3212698,3288544,3414169,3457996,3294190,2990472,2886575,2766025,2634041,2415059,2087048,1680321,1440653,1752511,2057210,2160859,2403542,2376841,2501855,2487487,2464041,2381635,2293984,1929989)

#创建数据框字段名
df <- data.frame(years_x,sales_y)
names(df) <- c('years', 'sales')
```

以下 R 代码对福特销售数据进行回归分析。`lm` 函数用于对销售数据进行回归。该函数需要一个数据框作为数据集。

```r
#进行回归以获得趋势线的斜率和截距
Model <- lm(sales ~ years, data=df)
coef.Model <- coef(Model)
coef.Model
```

```
(Intercept)        years
107243381.24  -52142.71
```

从回归输出中，福特销量的趋势线方程为

y = 107,243,381 – 52,142 * 年份

以下 R 代码绘制福特销售数据及其趋势线。趋势线来自上述回归线。R 的 `abline` 函数使用回归截距和回归斜率来绘制趋势线。

```r
plot(sales ~ years, data = df)
plot(years_x,sales_y, main = "福特销量趋势",xlab="年份", ylab="销量",
     col.axis="blue")
#向图表添加趋势线 a=截距 b=斜率
abline(a=coef.Model[1], b=coef.Model[2])
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_505_0.png)

##### 18.3.2.2 在 R 中分析宝马销售数据的线性趋势

以下 R 代码将宝马的销售数据作为向量输入。它还根据年份和销量变量创建了一个数据框变量。

```r
#日期：2021年3月1日
#将数据输入为向量
years_x <- c(1995,1996,1997,1998,1999,2000,2001,2002,2003,2004,2005,2006,2007,2008,2009,2010,2011,2012,2013,2014,2015,2016,2017,2018,2019,2020)
sales_y <- c(93309,105761,122468,131559,154970,189423,213127,256622,240859,260079,266200,274432,293795,249113,196502,220113,247907,281460,309280,339738,346023,331174,305685,311014,324826,278732)

#创建数据框字段名
df <- data.frame(years_x,sales_y)
names(df) <- c('years', 'sales')
```

以下 R 代码对宝马销售数据进行回归分析。`lm` 函数用于对销售数据进行回归。该函数需要一个数据框作为数据集。

```r
#进行回归以获得趋势线的斜率和截距
Model <- lm(Sales_y ~ years_x, data=df)
coef.Model <- coef(Model)
coef.Model
```

```
(Intercept)        Years_x 
-16212610.715      8197.223
```

从回归输出中，宝马销量的趋势线方程为

y = -16,212,610 + 8,197 * 年份

以下 R 代码绘制宝马销售数据及其趋势线。趋势线来自上述回归线。R 的 `abline` 函数使用回归截距和回归斜率来绘制趋势线。

![](img/3d43132fc434376ae4bad2f2bc63ca59_506_0.png)

##### 18.3.2.3 在 R 中分析雷克萨斯销售数据的线性趋势

以下 R 代码将雷克萨斯的销售数据作为向量输入。它还根据年份和销量变量创建了一个数据框变量。

```r
#日期：2021年3月1日

#将数据输入为向量
years_x <- c(1995,1996,1997,1998,1999,2000,2001,2002,2003,2004,2005,2006,2007,2008,2009,2010,2011,2012,2013,2014,2015,2016,2017,2018,2019,2020)
sales_y <- c(218451,251570,279365,288413,300685,328894,346463,374926,423039,399199,398552,244129,97393,156260,185890,206037,223983,234109,259755,287927,302895,322434,329177,260087,213922,223329)
#创建一个数据框字段
df <- data.frame(years_x,sales_y)
names(df) <- c('years','Sales')
```

以下 R 代码对雷克萨斯销售数据进行回归分析。`lm` 函数用于对销售数据进行回归。该函数需要一个数据框作为数据集。

```r
#进行回归以获得趋势线的斜率和截距
Model <- lm(Sales_y ~ years_x, data=df)
coef.Model <- coef(Model)
coef.Model
```

```
(Intercept)        Years_x 
-14451563.072      7320.581
```

从回归输出中，雷克萨斯销量的趋势线方程为

y = 16,212,610 + 7,320 * 年份

以下 R 代码绘制雷克萨斯销售数据及其趋势线。趋势线来自上述回归线。R 的 `abline` 函数使用回归截距和回归斜率来绘制趋势线。

```r
#plot(sales ~ years, data = df)
plot(years_x,sales_y, main = "雷克萨斯销量趋势",xlab="年份", ylab="销量",
    col="skyblue")
#向图表添加趋势线 a=截距 b=斜率
abline(a=coef.Model[1], b=coef.Model[2])
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_507_0.png)

#### 18.3.3 在 Python 中进行线性趋势分析

以下是在 Python 中对福特、宝马和雷克萨斯的销售趋势数据进行线性趋势分析的代码。

##### 18.3.3.1 在 Python 中分析福特销售数据的线性趋势

以下 Python 代码将福特的销售数据作为列表输入。它还根据年份和销量变量创建了一个数据框变量。

```python
#日期：2021年3月7日
#https://plotly.com/python/linear-fits/
#https://stackoverflow.com/questions/60164889/plotly-how-to-retrieve-regression-results-using-plotly-express
import plotly.express as px
import statsmodels.api as sm

#将福特数据输入为列表
years = [1995,1996,1997,1998,1999,2000,2001,2002,2003,2004,2005,2006,2007,2008,2009,2010,
        2011,2012,2013,2014,2015,2016,2017,2018,2019,2020]
sales = [3108540,3101178,3212898,3289544,3441609,3457996,3294198,2908472,2888575,2706825,2534841,2415859,2087048,1688321,1440653,1752511,
        1944019,2244012,2460232,2488121,2420837,2376441,2581852,2487467,2060804,1951108,1557086,1427211,1326326]

#将列表转换为数据框
df = pd.DataFrame(list(zip(years,sales)))
#在转换过程中，数据框没有列名
df.columns = ['years','sales']
#打印数据框内容
print(df)
```

##### 18.3.3.2 宝马销量的Python线性趋势分析

| 索引 | 年份 | 销量 |
|---|---|---|
| 0 | 1995 | 3184400 |
| 1 | 1996 | 3181378 |
| 2 | 1997 | 3216400 |
| 3 | 1998 | 3284544 |
| 4 | 1999 | 3414169 |
| 5 | 2000 | 3207134 |
| 6 | 2001 | 3294190 |
| 7 | 2002 | 2990472 |
| 8 | 2003 | 2889523 |
| 9 | 2004 | 2766025 |
| 10 | 2005 | 2688523 |
| 11 | 2006 | 2415059 |
| 12 | 2007 | 2087048 |
| 13 | 2008 | 1725028 |
| 14 | 2009 | 1448653 |
| 15 | 2010 | 1757718 |
| 16 | 2011 | 2018228 |
| 17 | 2012 | 2168859 |
| 18 | 2013 | 2245742 |
| 19 | 2014 | 2376841 |
| 20 | 2015 | 2501855 |
| 21 | 2016 | 2599639 |
| 22 | 2017 | 2464041 |
| 23 | 2018 | 2381961 |
| 24 | 2019 | 2422698 |
| 25 | 2020 | 1929298 |

以下 *Python* 代码对福特的销量数据进行回归分析。`get_trendline` 函数对销量数据执行回归。

```
# retrieve model estimates
fig = px.scatter(df, x="Years", y="Sales", trendline="ols", title="Ford Sales")
model = get_trendline_results(fig)
results = model.iloc[0]["px_fit_results"]
alpha = results.params[0]
beta = results.params[1]
p_beta = results.pvalues[1]
r_squared = results.rsquared

line1 = 'y = ' + str(round(alpha, 4)) + ' + ' + str(round(beta, 4))+'x'
line2 = 'p-value = ' + '{:.5f}'.format(p_beta)
line3 = 'R^2 = ' + str(round(r_squared, 3))

print (line1)
print (line2)
print (line3)
```

y = 107243381.2464 + -52142.7135x
p-value = 0.00006
R^2 = 0.494

从回归输出中，福特销量的趋势线为：

y = 107,243,381 - 52,142 年份

以下 *Python* 代码绘制福特的销量数据和趋势线。该趋势线源自上述回归直线。

```
summary = line1 + '<br>' + line2 + '<br>' + line3
fig.add_annotation(
    x=2004,
    y=140,
    xref="x",
    yref="y",
    text=summary,
    showarrow=False,
    font=dict(
        family="Courier New, monospace",
        size=16,
        color="#ffffff"
    ),
    align="left",
    arrowhead=0,
    arrowsize=1,
    arrowwidth=2,
    arrowcolor="#636363",
    ax=20,
    ay=-30,
    bordercolor="#c7c7c7",
    borderwidth=2,
    borderpad=4,
    bgcolor="rgba(100,100,100, 0.6)",
    opacity=0.8
)

fig.update_layout(xaxis_range=[1994,2021])
fig.show()
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_509_0.png)

以下 *Python* 代码将宝马的销量数据作为列表输入。它还从年份和销量变量创建了一个数据框变量。

```
python
#Date:Mar-07-2021
#https://plotly.com/python/linear-fits/
#https://stackoverflow.com/questions/66164609/plotly-how-to-retrieve-regression-results-using-plotly-express
import plotly.express as px
import pandas as pd

#Enter BMW data as lists
Years = [1995,1996,1997,1998,1999,2000,2001,2002,2003,2004,2005,2006,2007,2008,2009,2010,
         2011,2012,2013,2014,2015,2016,2017,2018,2019,2020]
Sales = [93309,105761,122468,131559,154970,109423,211127,256622,240859,260079,266200,274432,203795,249113,196502,220113,
         247007,281408,309200,339738,346023,311174,305685,311014,324826,278732]

#convert the lists to a data frame
df = pd.DataFrame(list(zip(Years,Sales)))
#during conversion a data frame do not have column names
df.columns = ['Years', 'Sales']
#show contents of data frame
print(df)
```

| 索引 | 年份 | 销量 |
|---|---|---|
| 0 | 1995 | 93309 |
| 1 | 1996 | 105761 |
| 2 | 1997 | 122468 |
| 3 | 1998 | 131559 |
| 4 | 1999 | 154970 |
| 5 | 2000 | 109423 |
| 6 | 2001 | 211127 |
| 7 | 2002 | 256622 |
| 8 | 2003 | 240859 |
| 9 | 2004 | 260079 |
| 10 | 2005 | 266200 |
| 11 | 2006 | 274432 |
| 12 | 2007 | 203795 |
| 13 | 2008 | 249113 |
| 14 | 2009 | 196502 |
| 15 | 2010 | 220113 |
| 16 | 2011 | 247007 |
| 17 | 2012 | 281408 |
| 18 | 2013 | 309200 |
| 19 | 2014 | 339738 |
| 20 | 2015 | 346023 |
| 21 | 2016 | 311174 |
| 22 | 2017 | 305685 |
| 23 | 2018 | 311014 |
| 24 | 2019 | 324826 |
| 25 | 2020 | 278732 |

以下 *Python* 代码对宝马的销量数据进行回归分析。`get_trendline` 函数对销量数据执行回归。

```
# retrieve model estimates
fig = px.scatter(df, x="Years", y="Sales", trendline="ols", title="BMW Sales")
model = px.get_trendline_results(fig)
results = model.iloc[0]["px_fit_results"]
alpha = results.params[0]
beta = results.params[1]
p_beta = results.pvalues[1]
r_squared = results.rsquared

line1 = 'y = ' + str(round(alpha, 4)) + ' + ' + str(round(beta, 4))+'x'
line2 = 'p-value = ' + '{:.5f}'.format(p_beta)
line3 = 'R^2 = ' + str(round(r_squared, 3))

print (line1)
print (line2)
print (line3)
```

y = -16212610.7145 + 8197.2229x
p-value = 0.00000
R^2 = 0.732

从回归输出中，宝马销量的趋势线为：

$$y = -16,212,610 + 8,197 \text{ 年份}$$

以下 *Python* 代码绘制宝马的销量数据和趋势线。该趋势线源自上述回归直线。

```
summary = line1 + '<br>' + line2 + '<br>' + line3
fig.add_annotation(
    x=2000,
    y=140,
    xref="x",
    yref="y",
    text=summary,
    showarrow=False,
    font=dict(
        family="Courier New, monospace",
        size=16,
        color="#ffffff"
        ),
    align="left",
    arrowhead=2,
    arrowsize=1,
    arrowwidth=2,
    arrowcolor="#636363",
    ax=20,
    ay=-30,
    borderwidth=2,
    borderpad=4,
    bgcolor="rgba(100,100,100, 0.6)",
    opacity=0.8
    )

fig.update_layout(xaxis_range=[1994,2021])
fig.show()
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_510_0.png)

##### 18.3.3.3 雷克萨斯销量的Python线性趋势分析

以下Python代码将雷克萨斯的销量数据作为列表输入。它还从年份和销量变量创建了一个数据框变量。

```
#Date:Mar-07-2021
#https://plotly.com/python/linear-fits/
#https://stackoverflow.com/questions/66146499/plotly-how-to-retrieve-regression-results-using-plotly-express
import plotly.express as px
import pandas as pd

#Enter Lexus’ sales data as lists
Years = [1995,1996,1997,1998,1999,2000,2001,2002,2003,2004,2005,2006,2007,2008,2009,2010,2011,2012,2013,2014,2015,2016,2017,2018,2019,2020]
Sales = [83616,91529,97593,105260,185890,208037,223983,234109,259755,267027,302895,322434,329177,268887,215975,229329,199552,244182,273847,311389,344061,331228,305229,298362,296114,275040]

#convert the lists to a data frame
df = pd.DataFrame(list(zip(Years,Sales)))
#because the lists converted to a data frame do not have column names
df.columns = ['Years','Sales']
#show contents of data frame
print(df)
```

| 年份 | 销量 |
|-------|-------|
| 1995 | 83616 |
| 1996 | 91529 |
| 1997 | 97593 |
| 1998 | 105260 |
| 1999 | 185890 |
| 2000 | 208037 |
| 2001 | 223983 |
| 2002 | 234109 |
| 2003 | 259755 |
| 2004 | 267027 |
| 2005 | 302895 |
| 2006 | 322434 |
| 2007 | 329177 |
| 2008 | 268887 |
| 2009 | 215975 |
| 2010 | 229329 |
| 2011 | 199552 |
| 2012 | 244182 |
| 2013 | 273847 |
| 2014 | 311389 |
| 2015 | 344061 |
| 2016 | 331228 |
| 2017 | 305229 |
| 2018 | 298362 |
| 2019 | 296114 |
| 2020 | 275040 |

以下Python代码对雷克萨斯的销量数据进行回归分析。`get_trendline` 函数对销量数据执行回归。

```
# retrieve model estimates
fig = px.scatter(df, x="Years", y="Sales", trendline="ols", title="Lexus Sales")
model = px.get_trendline_results(fig)
results = model.iloc[0]["px_fit_results"]
alpha = results.params[0]
beta = results.params[1]
p_beta = results.pvalues[1]
r_squared = results.rsquared

line1 = 'y = ' + str(round(alpha, 4)) + ' + ' + str(round(beta, 4))+'x'
line2 = 'p-value = ' + "{:.5f}".format(p_beta)
line3 = 'R^2 = ' + str(round(r_squared, 3))

print (line1)
print (line2)
print (line3)
```

y = -14451563.0718 + 7320.5005x
p-value = 0.00001
R^2 = 0.548

从回归输出中，雷克萨斯销量的趋势线为：

y = -14,451,563 + 7,320 年份

以下Python代码绘制雷克萨斯的销量数据和趋势线。该趋势线源自上述回归直线。

```
summary = line1 + '<br>' + line2 + '<br>' + line3
fig.add_annotation(
    x=1,
    y=140,
    xref="x",
    yref="y",
    text=summary,
    showarrow=False,
    font=dict(
        family="Courier New, monospace",
        size=16,
        color="#ffffff"
    ),
    align="left",
    arrowhead=2,
    arrowsize=1,
    arrowwidth=2,
    arrowcolor="#636363",
    ax=20,
    ay=-30,
    borderwidth=2,
    borderpad=4,
    bgcolor="rgba(100,100,100, 0.6)",
    opacity=0.8
    )

fig.update_layout(xaxis_range=[1994,2021])
fig.show()
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_512_0.png)

### 18.4 指数平滑

平滑技术常用于预测时间序列的未来值。使用移动平均预测时间序列时出现的一个问题是序列两端的值会丢失。因此，我们必须主观地将移动平均图向未来延伸。由于生成未来时间周期 *t* 的移动平均需要我们知道一个或多个未来的时间序列值，因此无法进行精确的预测计算。一种能够产生可明确计算预测值的技术称为 *指数平滑*。要在预测中使用指数平滑技术，我们只需要时间序列的过去值和当前值。

要获得指数平滑序列，我们首先需要选择一个介于0和1之间的权重 *α*，称为 *指数平滑常数*。指数平滑序列（记为 *s<sub>t</sub>*）的计算方法如下：$s_1 = x_1$
$s_2 = \alpha x_2 + (1 - \alpha) s_1$
$s_3 = \alpha x_3 + (1 - \alpha) s_2$
$\dots$
$\dots$
$\dots$
$s_t = \alpha x_t + (1 - \alpha) s_{t-1}$

我们可以看到，在时间 $t$ 的指数平滑值，仅仅是当前时间序列值 $x_t$ 与前一时期的指数平滑值 $s_{t-1}$ 的加权平均。然后，我们可以如下使用 $s_t$ 进行预测：

$\hat{x}_{t+1} = s_t = \alpha x_t + (1 - \alpha) s_{t-1}$

其中 $\hat{x}_{t+1}$ 是下一时期的预测值。换言之，$\hat{x}_{t+1}$ 由平滑常数乘以 $x_t$ 加上 $(1 - \alpha)$ 乘以 $s_{t-1}$ 来表示。

#### 18.4.1 Excel中的指数平滑

##### 18.4.1.1 福特销售的指数平滑

以下是在福特销售数据上执行*指数平滑*的步骤。

- (1) 在*数据分析*窗口中选择*指数平滑*。

![](img/3d43132fc434376ae4bad2f2bc63ca59_513_0.png)

- (2) 如下所示填写*指数平滑*屏幕。

![](img/3d43132fc434376ae4bad2f2bc63ca59_513_1.png)

指数平滑中的阻尼因子为 1-alpha。

- (3) 右键单击图表并选择“选择数据”

![](img/3d43132fc434376ae4bad2f2bc63ca59_514_0.png)

- (4) 在“水平轴标签”部分下点击“编辑”

![](img/3d43132fc434376ae4bad2f2bc63ca59_514_1.png)

- (5) 选择 b2 到 b27 作为横轴标签。

![](img/3d43132fc434376ae4bad2f2bc63ca59_515_0.png)

下图展示了福特的指数平滑图表和计算。H列是福特的指数平滑计算。

![](img/3d43132fc434376ae4bad2f2bc63ca59_515_1.png)

#### 18.4.2 Python中的指数平滑

##### 18.4.2.1 福特销售的指数平滑

以下展示了对福特 1995-2020 年销售数据进行*指数平滑*的 Python 代码。

```
#Mar-14-2021
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from statsmodels.tsa.api import ExponentialSmoothing, SimpleExpSmoothing

Years = [1995,1996,1997,1998,1999,2000,2001,2002,2003,2004,2005,2006,2007,2008,2009,2010,
         2011,2012,2013,2014,2015,2016,2017,2018,2019,2020]
data = [93389,185761,122468,131559,154970,189423,213127,255622,240859,260079,266200,274432,293795,249113,196582,220113,
        247907,281408,309288,330738,340019,313174,385685,311014,324826,278732]

forddata = pd.Series(data, Years)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_516_0.png)

### 18.5 总结

在本章中，我们探讨了时间序列成分分析。时间序列的主要成分包括趋势、周期、季节和不规则成分。为了分析这些时间序列成分，我们使用移动平均法来获得经季节性调整的时间序列。我们讨论了两种预测模型，分别是线性趋势和指数平滑。

## 参考文献

- Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, Statistics for Business and Financial Economics 14th edition, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. "Excel 2019 Power Programming With Vba.", Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. "Python for Professionals: Learning Python as a Second Language.", BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. "R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.", O'Reilly Media, 2017.

## 指数与股票市场指数 19

### 19.1 引言

在本章中，我们将探讨指数。指数是将某一时间或地点的活动与特定基准期或地点的类似活动进行比较的数字。我们将研究的第一个指数是单个商品的简单价格指数。以这种方式使用时，我们可以衡量随时间推移的相对价格变化。

本章分为以下几个部分。第 19.2 节讨论简单价格指数，第 19.3 节讨论拉斯佩雷斯价格指数，第 19.4 节讨论帕舍价格指数，第 19.5 节讨论费雪理想价格指数。在第 19.6 节，我们研究标准普尔 500 指数和纳斯达克综合指数。在第 19.7 节，我们了解道琼斯工业平均指数，在第 19.8 节，我们讨论道琼斯工业平均指数的成分。在第 19.9 节，我们讨论标准普尔 500 的成分，在第 19.10 节，我们讨论纳斯达克综合指数的成分。在第 19.11 节，我们使用 Python 计算标准普尔 500 中每个成分股回报率的四阶统计矩。最后，在第 19.12 节，我们对本章进行总结。

### 19.2 简单价格指数

简单价格指数的公式为

$$I_t = \frac{P_t}{P_0} * 100$$

其中 $P_t$ 是时期 $t$ 的价格，$P_0$ 是基准期价格，$I_t$ 是时间 $t$ 的简单价格指数。

#### 19.2.1 示例 19.1

假设我们想为鸡蛋创建一个简单价格指数。我们知道以下年份的鸡蛋价格。

| 年份 | 价格 |
| :--- | :--- |
| 2015 | $1.00 |
| 2016 | $1.20 |
| 2017 | $1.50 |

在创建指数时，我们必须决定一个基准年。在本例中，让我们选择 2015 年作为基准年。

我们将在 Excel 中创建自定义函数来计算本章的指数。用于计算简单价格指数的 Visual Basic for Application (VBA) 函数如下所示。

```
''' ***********************************************************************************************
'''' /Purpose: 根据当前年份和基准年份计算价格指数
'''' /Parameter: CurrentYear: 包含当前年份的区域。
'''' /            BaseYear: 包含基准年份的区域。
'''' ***********************************************************************************************
Function PriceIndex(CurrentYear As Range, BaseYear As Range) As Double
            PriceIndex = (WorksheetFunction.Sum(CurrentYear) / _
                         WorksheetFunction.Sum(BaseYear)) * 100
End Function
```

使用 VBA 代码时，应显示*开发工具*选项卡。默认情况下，*开发工具*选项卡是不可见的。

![](img/3d43132fc434376ae4bad2f2bc63ca59_518_0.png)

请按以下步骤显示*开发工具*选项卡。

- (1) 选择“文件” -> “选项”以进入 *Excel 选项*屏幕。

![](img/3d43132fc434376ae4bad2f2bc63ca59_518_1.png)

- (2) 勾选*开发工具*复选框。

点击*开发工具*选项卡上的 *Visual Basic* 按钮，将 VBA 代码插入工作簿。

![](img/3d43132fc434376ae4bad2f2bc63ca59_519_0.png)

选择 *Microsoft Excel 对象*，然后点击*模块*，如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_519_1.png)

在 Module1 中输入 VBA 代码。

![](img/3d43132fc434376ae4bad2f2bc63ca59_520_0.png)

点击 Excel 图标以查看 Excel 工作表。

![](img/3d43132fc434376ae4bad2f2bc63ca59_520_1.png)

PriceIndex 函数将出现在函数下拉列表中。请注意，Excel 函数以大写字母显示，而 PriceIndex 则不是。

![](img/3d43132fc434376ae4bad2f2bc63ca59_521_0.png)

在 Excel 中，输入鸡蛋价格数据并输入 *PriceIndex* 函数，如下所示。

| 年份 | 价格 | 指数 | 公式 |
|------|-------|-------|----------|
| 2015 | 1     | 100   | =PriceIndex(B2,$B$2) |
| 2016 | 1.2   | 120   | =PriceIndex(B3,$B$2) |
| 2017 | 1.5   | 150   | =PriceIndex(B4,$B$2) |

指数数字告诉我们，2016 年的鸡蛋价格比 2015 年高出 20%，即 2015 年鸡蛋价格的 120%。指数数字还告诉我们，2017 年的鸡蛋价格比 2015 年高出 50%，即 2015 年鸡蛋价格的 150%。

### 19.3 拉斯佩雷斯价格指数

之前，我们的指数中只考虑了价格。拉斯佩雷斯价格指数同时考虑了价格和数量。拉斯佩雷斯指数的分子和分母中都包含基准期数量。拉斯佩雷斯指数的公式为

$$I_t = \frac{\sum_{i=1}^{n} P_{ti}Q_{0i}}{\sum_{i=1}^{n} P_{0i}Q_{0i}} * 100$$

其中 $P_{0i}$ 是商品 $i$ 的基准价格，$Q_{0i}$ 是商品 $i$ 的基准数量，$P_{ti}$ 是商品 $i$ 在时间 $t$ 的价格，$I_t$ 是拉斯佩雷斯价格指数。

我们将使用以下商品来计算拉斯佩雷斯价格指数。

| 年份 | 鸡蛋价格 | 鸡蛋数量 | 牛奶价格 | 牛奶数量 | 黄油价格 | 黄油数量 | 面包价格 | 面包数量 |
|---|---|---|---|---|---|---|---|---|
| 2015 | 1.00 | 150 | 1.50 | 300 | 1.1 | 200 | 0.4 | 1100 |
| 2016 | 1.20 | 160 | 1.75 | 250 | 1.35 | 180 | 0.7 | 1000 |
| 2017 | 1.50 | 180 | 2.00 | 300 | 1.6 | 250 | 0.9 | 1050 |

我们现在将在 Excel 中创建一个自定义的拉斯佩雷斯价格指数函数。用于计算拉斯佩雷斯价格指数的 Excel 函数代码如下所示。

```
'/Purpose: 根据当前年份、基准年份和基准年份的数量计算拉斯佩雷斯价格指数
'/Parameter: CurrentYear: 包含当前年份的区域。
'/           BaseYear: 包含基准年份的区域。
'/           BaseQuantity: 包含基准年份数量的区域。
Function LaspeyresPriceIndex(BaseQuantity As Range, BaseYear As Range, _
                            CurrentYear As Range) As Double
    'sumproduct 是一个工作表函数
    LaspeyresPriceIndex = (WorksheetFunction.SumProduct(BaseQuantity, CurrentYear) / _
                           WorksheetFunction.SumProduct(BaseQuantity, BaseYear)) _
                           * 100
End Function
```下图展示了在 Excel 中计算拉氏价格指数的过程。

![](img/3d43132fc434376ae4bad2f2bc63ca59_523_0.png)

从 Excel 的输出结果可以看出，2016 年的商品篮子比 2015 年的商品篮子贵 37%，而 2017 年的商品篮子比 2015 年的商品篮子贵 57%。

### 19.4 帕氏价格指数

帕氏价格指数与拉氏指数类似，不同之处在于它使用当年数量而非基年数量，这体现在帕氏价格指数分母中的 $Q_{ti}$，其公式为

$$I_t = \frac{\sum_{i=1}^{n} P_{ti}Q_{ti}}{\sum_{i=1}^{n} P_{0i}Q_{ti}} * 100$$

我们将使用与拉氏价格指数相同的数据。为方便起见，数据在此重新列出。

| 年份 | 鸡蛋价格 | 鸡蛋数量 | 牛奶价格 | 牛奶数量 | 黄油价格 | 黄油数量 | 面包价格 | 面包数量 |
|------|------------|---------------|------------|---------------|--------------|-----------------|-------------|----------------|
| 2015 | 1.00       | 150           | 1.50       | 300           | 1.1          | 200             | 0.4         | 1100           |
| 2016 | 1.20       | 160           | 1.75       | 250           | 1.35         | 180             | 0.7         | 1000           |
| 2017 | 1.50       | 180           | 2.00       | 300           | 1.6          | 250             | 0.9         | 1050           |

现在我们将在 Excel 中创建一个自定义的帕氏价格指数。计算帕氏价格指数的 Excel 函数代码如下所示。

```
'/Purpose: Calculates the Paasche price index given the current year and base year
'/         and the current quantity
'/Parameter: CurrentYear: Range that contains the current year.
'/           BaseYear: Range that contains the base year.
'/           CurrentQuantity: Range that contains the current year quantity.
Function PaaschePriceIndex(CurrentQuantity As Range, CurrentYear As Range, _
                          BaseYear As Range) As Double
    PaaschePriceIndex = (WorksheetFunction.SumProduct(CurrentQuantity, CurrentYear) / _
                        WorksheetFunction.SumProduct(CurrentQuantity, BaseYear)) _
                        * 100
End Function
```

下图展示了在 Excel 中计算帕氏价格指数的过程。

![](img/3d43132fc434376ae4bad2f2bc63ca59_524_0.png)

从计算结果可以看出，2016 年的商品价格比 2015 年的商品价格高出 36%。我们还可以看到，2017 年的商品价格比 2015 年的商品价格高出 47%。

### 19.5 费雪理想价格指数

费雪理想价格指数综合了拉氏价格指数和帕氏价格指数，其值介于这两个指数之间。费雪理想价格指数的数学公式为

![](img/3d43132fc434376ae4bad2f2bc63ca59_524_1.png)

我们将使用与拉氏价格指数相同的数据。为方便起见，数据在此重新列出。

| 年份 | 鸡蛋价格 | 鸡蛋数量 | 牛奶价格 | 牛奶数量 | 黄油价格 | 黄油数量 | 面包价格 | 面包数量 |
|------|------------|---------------|------------|---------------|--------------|-----------------|-------------|----------------|
| 2015 | 1.00       | 150           | 1.50       | 300           | 1.1          | 200             | 0.4         | 1100           |
| 2016 | 1.20       | 160           | 1.75       | 250           | 1.35         | 180             | 0.7         | 1000           |
| 2017 | 1.50       | 180           | 2.00       | 300           | 1.6          | 250             | 0.9         | 1050           |

```
' ***********************************************************************************
'/Purpose: Calculates the Fisher Ideal Price Index. Calculates the index by
'         calling the Laspeyres Price Index and Paasche Price Index.
'/Parameter: CurrentYear: Range that contains the current year.
'/           BaseYear: Range that contains the base year.
'/           BaseQuantity: Range that contains the base year quantity of the base year.
'/           CurrentQuantity: Range that contains the current year quantity
' ***********************************************************************************
Function FisherIdealPriceIndex(CurrentQuantity As Range, CurrentYear As Range, _
                               BaseQuantity As Range, BaseYear As Range) As Double
    FisherIdealPriceIndex = Sqr(LaspeyresPriceIndex(BaseQuantity, BaseYear, CurrentYear) _
                                * PaaschePriceIndex(CurrentQuantity, CurrentYear, BaseYear))
End Function
```

为了说明费雪理想价格指数，我们将使用在 Excel 中输入的帕氏价格指数数据。我们将把费雪指数放在 J 列，如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_525_0.png)

从 Excel 的输出结果可以看出，2016 年的商品价格比 2015 年的商品价格高出 36%。我们还可以看到，2017 年的商品价格比 2015 年的商品价格高出 52%。

### 19.6 股票指数：标普500指数和纳斯达克综合指数

现在我们来看三个“头条”股票指数。这三个“头条”股票指数是道琼斯工业平均指数、标普500指数和纳斯达克综合指数。这三个指数通常会一起报道。

股票市场指数是一种统计指标，显示一组股票的价格随时间的变化情况。股票市场指数涵盖其市场中的全部或部分股票。股票市场指数采用不同的加权方案，因此我们可以以此为依据对指数进行分类。最常见的三种股票市场指数类型是市值加权指数、价格加权指数和等权重指数。当前时期的每股价格（$P_0$）、下一时期的每股价格（$P_1$）、当前时期的流通股数量（$Q_0$）和下一时期的流通股数量（$Q_1$）如下所列。这些数据用于说明各种加权方案，并提供关于应用于市场股票指数的权重信息。

**股票 A、B、C 的每股价格和流通股数量**

| 股票 | $P_0$ | $P_1$ | $Q_0$ | $Q_1$ |
|---|---|---|---|---|
| A | 100 | 100 | 60 | 55 |
| B | 50 | 60 | 90 | 100 |
| C | 20 | 40 | 250 | 300 |

我们将要研究的第一个股票市场指数是*市值加权指数*，如下所示。

> $$I = \frac{\sum_{i=1}^n Q_{1i} P_{1i}}{\sum_{i=1}^n Q_{0i} P_{0i}}$$

以下是上表的市值加权指数，

> $$I = \frac{55(100) + 100(60) + 300(40)}{60(100) + 90(50) + 250(20)}(100)$$
$$= \frac{23,500}{15,500}(100) = 152$$

标准普尔500综合指数是市值加权指数的一个例子。标普500指数包括工业企业、公用事业公司、运输公司和金融公司。标普500指数追踪按市值计算的500家最大的上市公司。指数的变化基于公司总市值相对于基年的变化。目前，标普500指数的基期（1941–1943 = 10）正式表述如下：

```
$$ S&P\ 500\ index = \frac{\sum_{i=1}^{n} Q_{it} P_{it}}{\sum_{i=1}^{n} Q_{0i} P_{0i}} (10) $$
```

纳斯达克综合指数也是市值加权指数的另一个例子。纳斯达克以科技股高度集中而闻名。

### 19.7 股票指数：道琼斯工业平均指数（DJIA）

接下来我们要研究的股票市场指数是价格加权指数。价格加权指数显示了指数中包含的股票的平均价格的变化。使用上表，我们可以按如下方式计算价格加权指数：

```
$$ I = \frac{(100 + 60 + 40)/3}{(100 + 50 + 20)/3} (100) = \frac{200/3}{170/3} (100) = 117.65 $$
```

最接近真正价格加权股票市场指数的是道琼斯工业平均指数（DJIA）。简单来说，DJIA 是构成该指数的股票价格的算术平均值。DJIA 最初假设指数中每只股票持有一股。DJIA 最初假设指数中每只股票持有一股，股票价格总和除以构成指数的股票数量：

```
$$ DJIA_t = \frac{\sum_{i=1}^{30} P_{it}}{\sum_{i=1}^{30} P_{0i}} $$
```

如今，该指数会根据股票拆分和股票股利的发行进行调整：

```
$$ DJIA_t = \frac{\sum_{i=1}^{30} \frac{P_{it}}{AD_{it}}}{\sum_{i=1}^{30} \frac{P_{0i}}{AD_{0i}}} $$
```

其中 \( P_{it} \) = 股票 \( i \) 在第 \( t \) 天的收盘价，\( AD_{it} \) = 第 \( t \) 天的调整后除数。调整过程如下所示。

#### 调整道琼斯工业平均指数除数以适应股票拆分

| 股票 | 价格（拆分前） | 价格（A股票1拆2后） |
|------|----------------|---------------------|
| A    | 60             | 30                  |
| B    | 30             | 30                  |
| C    | 20             | 20                  |
| D    | 10             | 10                  |
| 合计 | 120            | 90                  |

拆分前平均价格 = 120/4 = 30
调整除数 = （拆分后股价总和）/（拆分前平均价格） = 90/30 = 3
拆分后平均价格 = 90/30 = 30
拆分前除数 = 4 拆分后除数 = 3

如上所示，此调整过程旨在使指数值保持与未发生拆分时相同。当发现有必要用另一家公司的股票替换成分股之一时，也会进行类似的调整，从而保持指数值在不同时间点的一致性和可比性。

然而，用于道琼斯工业平均指数的调整过程也招致了不少批评。由于**价格加权**本身会导致高价股在该系列中占据主导地位，同样的效应在快速成长的公司进行股票拆分时，可能会打破这种平衡。例如，上表中A股票价格上涨20%本身会使样本指数在拆分前上涨10%，而B股票价格上涨20%则仅会使指数值上涨5%。在A股票进行1拆2之后，A股票或B股票价格上涨20%对指数值的影响将相同（上涨6.7%）；A股票相对于样本中其他股票的重要性地位下降。这种效应将使成长最快的公司的股票在确定指数值时处于最不重要的位置。

### 19.8 道琼斯工业平均指数（DJIA）的成分股

2021年3月19日，以下URL列出了道琼斯工业平均指数的全部30只成分股，https://www.slickcharts.com/dowjones。

![](img/3d43132fc434376ae4bad2f2bc63ca59_528_0.png)

#### 19.8.1 使用 Power Query 获取道琼斯30只成分股

以下是Excel的Power Query M代码，用于获取道琼斯30只成分股。

![](img/3d43132fc434376ae4bad2f2bc63ca59_529_0.png)

```
let
    Source = Web.Page(Web.Contents("https://www.slickcharts.com/dowjones")),
    Data0 = Source{0}[Data],
    #"Changed Type" = Table.TransformColumnTypes(Data0,{{"#", Int64.Type}, {"Company", type text}, {"Symbol", type text}, {"Weight", type number}, {"Price", type number}, {"Chg", type number}, {"% Chg", type text}})
in
    #"Changed Type"
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_529_1.png)

| #  | 公司名称                             | 代码   | 权重       | 价格   | 变动   | % 变动   |
|----|--------------------------------------|--------|------------|--------|--------|----------|
| 1  | 联合健康集团                         | UNH    | 7.247374   | 365.58 | 0      | (0.00%)  |
| 2  | 高盛集团                             | GS     | 6.966126   | 344.2  | 0      | (0.00%)  |
| 3  | 家得宝公司                           | HD     | 5.668185   | 288.71 | -0.39  | (-0.13%) |
| 4  | 波音公司                             | BA     | 5.125708   | 256    | 0.18   | (0.07%)  |
| 5  | 安进公司                             | AMGN   | 4.892703   | 245    | -0.94  | (-0.38%) |
| 6  | 微软公司                             | MSFT   | 4.618462   | 230.73 | 0.38   | (0.16%)  |
| 7  | 卡特彼勒公司                         | CAT    | 4.617661   | 225.75 | 0.46   | (0.20%)  |
| 8  | 麦当劳公司                           | MCD    | 4.461924   | 222.84 | 0.4    | (0.18%)  |
| 9  | Visa Inc. A类股                      | V      | 4.417085   | 207.2  | 0.3    | (0.14%)  |
| 10 | 霍尼韦尔国际公司                     | HON    | 4.304185   | 212.91 | 0      | (0.00%)  |
| 11 | salesforce.com inc.                 | CRM    | 4.193288   | 212.2  | 0      | (0.00%)  |
| 12 | 华特迪士尼公司                       | DIS    | 3.848985   | 191.36 | 0.22   | (0.12%)  |
| 13 | 3M公司                               | MMM    | 3.823362   | 188.89 | 0.18   | (0.10%)  |
| 14 | 强生公司                             | JNJ    | 3.212225   | 160.07 | 0.03   | (0.02%)  |
| 15 | 摩根大通公司                         | JPM    | 3.155775   | 154.3  | -0.84  | (-0.54%) |
| 16 | 旅行者保险公司                       | TRV    | 3.139361   | 149.3  | 0      | (0.00%)  |
| 17 | NIKE Inc. B类股                      | NKE    | 2.86592    | 138.1  | 0.61   | (0.44%)  |
| 18 | 美国运通公司                         | AXP    | 2.85411    | 140.71 | 0      | (0.00%)  |
| 19 | 国际商业机器公司                     | IBM    | 2.603489   | 128.91 | 0.01   | (0.01%)  |
| 20 | 沃尔玛公司                           | WMT    | 2.602488   | 131.74 | 0      | (0.00%)  |
| 21 | 宝洁公司                             | PG     | 2.576266   | 128.1  | 0.09   | (0.07%)  |
| 22 | 苹果公司                             | AAPL   | 2.412722   | 120.02 | 0.03   | (0.03%)  |
| 23 | 雪佛龙公司                           | CVX    | 2.084233   | 103.38 | 0      | (0.00%)  |
| 24 | 默克公司                             | MRK    | 1.54676    | 77.4   | -0.11  | (-0.14%) |
| 25 | 陶氏公司                             | DOW    | 1.295539   | 63.91  | 0      | (0.00%)  |
| 26 | 英特尔公司                           | INTC   | 1.275622   | 63.7   | -0.06  | (-0.09%) |
| 27 | 威瑞森电信公司                       | VZ     | 1.127191   | 56.11  | -0.13  | (-0.23%) |
| 28 | 沃博联合药妆店                       | WBA    | 1.054928   | 52.41  | -0.13  | (-0.25%) |
| 29 | 可口可乐公司                         | KO     | 1.01229    | 50.66  | -0.15  | (-0.30%) |
| 30 | 思科系统公司                         | CSCO   | 0.976859   | 48.75  | -0.23  | (-0.47%) |

### 19.9 标普500指数成分股

CNN商业网站列出了标普500指数中的500多只成分股。列表并非放在一个大表格中，而是分为34个表格。每个表格显示15只股票。表格34显示了9只股票。这34个表格中的列表按描述升序排列。2021年3月19日的第一个URL表格是 https://money.cnn.com/quote/quote.html?symb=spx&page=1。

第二个URL表格是 https://money.cnn.com/quote/quote.html?symb=spx&page=2。
最后一个URL表格是 https://money.cnn.com/quote/quote.html?symb=spx&page=34。

#### 19.9.1 使用 Power Query 获取标普500成分股

注意所示URL之间的规律。URL之间的差异在于显示的页面编号。
以下是Excel的power query M代码，用于获取第一页。

![](img/3d43132fc434376ae4bad2f2bc63ca59_530_0.png)

以下是Excel的power query M代码，用于获取第二页。

![](img/3d43132fc434376ae4bad2f2bc63ca59_531_0.png)

```
let
    Source = Web.Page(Web.Contents("https://money.cnn.com/quote/quote.html?symb=spx&page=2")),
    Data2 = Source{2}[Data],
    #"Changed Type" = Table.TransformColumnTypes(Data2,{{"Company", type text}, {"Price", type number}, {"Change", type number}, {"% Change", Percentage.Type}, {"P/E", type text}, {"Volume", type text}, {"YTD change", Percentage.Type}})
in
    #"Changed Type"
```

| 公司名称                       | 价格   | 变动   | % 变动   | 市盈率 | 交易量   | 年初至今变动 |
|--------------------------------|--------|--------|----------|--------|----------|--------------|
| AKAM Akamai Technologies Inc   | 99.38  | 1.21   | 0.0123   | 29.5   | 127.6K   | -0.0534      |
| ALK Alaska Air Group Inc       | 70.79  | 0.2    | 0.0028   | NM     | 2.4M     | 0.3613       |
| ALB Albemarle Corp             | 151.5  | -1.03  | -0.0067  | 43.0   | 1.7M     | 0.0269       |
| HWM Alcoa                      | 31.81  | 0.05   | 0.0016   | 66.3   | 3.5M     | 0.1146       |
| ARE Alexandria Real Estate Equities Inc | 166.01 | -2.87  | -0.017   | 27.6   | 1.9M     | -0.0685      |
| ALXN Alexion Pharmaceuticals Inc | 151    | -0.27  | -0.0018  | 55.5   | 177.4K   | -0.0335      |
| ALGN Align Technology Inc      | 529.27 | 14.91  | 0.029    | 23.6   | 35.8K    | -0.0096      |
| ALLE Allegion PLC              | 119.85 | -2.13  | -0.0175  | 35.4   | 1.0M     | 0.0298       |
| LNT Alliant Energy Corp        | 51.79  | 0.01   | 0.0002   | 21.0   | 146.2K   | 0.005        |
| ALL Allstate                   | 113.33 | -2.71  | -0.0234  | 6.5    | 8.8M     | 0.0309       |
| MO Altria Group                | 50.55  | -0.02  | -0.0004  | 21.1   | 37.2M    | 0.2329       |
| AMZN Amazon                    | 3072.12| 44.13  | 0.0146   | 73.4   | 340.1K   | -0.0567      |
| AMCR Amcor PLC                 | 11.29  | -0.075 | -0.0066  | 23.0   | 36.6M    | -0.0412      |
| AEE Ameren Corp                | 78.8   | 0.26   | 0.0033   | 22.5   | 3.0M     | 0.0095       |
| AAL American Airlines          | 24.97  | 0.27   | 0.0109   | NM     | 2.1M     | 0.5834       |

以下是Excel的power query M代码，用于获取第34页。

```
let
    Source = Web.Page(Web.Contents("https://money.cnn.com/quote/quote.html?symb=spx&page=34")),
    Data2 = Source{2}[Data],
    #"Changed Type" = Table.TransformColumnTypes(Data2,{{"Company", type text}, {"Price", type number}, {"Change", type number}, {"% Change", Percentage.Type}, {"P/E", type text}, {"Volume", type text}, {"YTD change", Percentage.Type}})
in
    #"Changed Type"
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_533_0.png)

这些M代码唯一的区别在于指示的页码。

### 19.10 纳斯达克综合指数的成分股

Investing.com 网站列出了纳斯达克综合指数中3000多支成分股。列表并非一个大表格，而是分在六个表格中展示。每个表格显示600支股票。表格6显示了九支股票。六个表格的列表按描述的字母顺序排序。2021年3月19日的第一个URL表格是 https://www.investing.com/indices/nasdaq-composite-components/1。

![](img/3d43132fc434376ae4bad2f2bc63ca59_534_0.png)

第二个URL表格的网址是 https://www.investing.com/indices/nasdaq-composite-components/2。

### 纳斯达克综合指数成分股

| 名称 | 最新价 | 最高价 | 最低价 | 变动 | 变动百分比 | 成交量 | 时间 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Change Healthcare | 22.75 | 22.91 | 22.63 | +0.01 | +0.04% | 2.39M | 19/03 |
| Charles & Colvard | 3.110 | 3.180 | 2.715 | +0.500 | +19.16% | 1.30M | 19/03 |
| Charter Communications | 629.74 | 636.86 | 626.84 | +0.35 | +0.06% | 2.78M | 19/03 |
| Check Cap Ltd | 2.150 | 2.295 | 2.020 | +0.110 | +5.39% | 7.54M | 19/03 |
| Check Point Software | 116.68 | 118.30 | 116.53 | +0.59 | +0.51% | 1.36M | 19/03 |
| Checkmate | 13.90 | 14.98 | 13.52 | -0.99 | -6.65% | 622.60K | 19/03 |
| Checkpoint Therapeutics | 3.500 | 3.650 | 3.250 | +0.180 | +5.42% | 1.09M | 19/03 |
| Chembio | 4.18 | 4.41 | 4.13 | -0.03 | -0.71% | 545.95K | 19/03 |
| ChemoCentryx | 58.12 | 58.69 | 53.90 | +4.60 | +8.59% | 1.28M | 19/03 |
| Chemung | 41.05 | 41.52 | 38.20 | +0.02 | +0.05% | 26.79K | 19/03 |
| Chesapeake Energy | 43.31 | 43.76 | 42.80 | -0.19 | -0.44% | 537.11K | 19/03 |

最后一个URL表格是 https://money.cnn.com/quote/quote.html?symb=spx&page=34。

![](img/3d43132fc434376ae4bad2f2bc63ca59_536_0.png)

### 纳斯达克综合指数成分股

| 名称 | 最新价 | 最高价 | 最低价 | 变动 | 变动百分比 | 成交量 | 时间 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Xiaobai Maimai | 2.0100 | 2.0736 | 2.0000 | -0.0700 | -3.37% | 71.68K | 19/03 |
| Xilinx | 122.88 | 123.85 | 120.72 | +0.63 | +0.52% | 6.38M | 19/03 |
| XOMA | 34.79 | 40.24 | 34.65 | -2.45 | -6.58% | 140.94K | 19/03 |
| Xp | 39.64 | 39.88 | 37.65 | +1.65 | +4.34% | 2.41M | 19/03 |
| Xpel | 56.07 | 56.62 | 54.11 | +0.12 | +0.21% | 334.98K | 19/03 |
| Xperi | 24.46 | 24.84 | 23.82 | +0.42 | +1.75% | 2.22M | 19/03 |
| XpresSpa | 2.0000 | 2.1200 | 1.9501 | 0.0000 | 0.00% | 6.35M | 19/03 |
| XTL Biopharma | 3.390 | 3.470 | 3.270 | +0.070 | +2.11% | 41.48K | 19/03 |
| Xunlei Ltd Adr | 9.25 | 9.37 | 8.62 | +0.42 | +4.76% | 3.14M | 19/03 |
| Y mAbs Therapeutics | 35.00 | 36.36 | 33.50 | -1.05 | -2.91% | 1.58M | 19/03 |
| Yandex | 65.55 | 66.57 | 64.85 | +0.32 | +0.49% | 1.71M | 19/03 |
| Yatra Online | 2.48 | 2.53 | 2.33 | +0.05 | +2.06% | 1.62M | 19/03 |

#### 19.10.1 使用 Power Query 获取纳斯达克综合指数成分股

注意所示 URL 之间的规律。URL 之间的区别在于显示的页码。以下是 Excel 的 Power Query M 代码，用于获取第一页。

```
let
    Source = Web.Page(Web.Contents("https://www.investing.com/indices/nasdaq-composite-components/1")),
    Data0 = Source{0}[Data],
    #"Changed Type" = Table.TransformColumnTypes(Data0,{{"", type text}, {"Name", type text}, {"Last", type number}, {"High", type number}, {"Low", type number}, {"Chg.", type number}, {"Chg. %", Percentage.Type}, {"Vol.", type text}, {"Time", type text}, {"2", type text}}),
    #"Removed Columns" = Table.RemoveColumns(#"Changed Type",{"", "2"})
in
    #"Removed Columns"
```

### 19.11 使用 Python 计算标普500指数每支成分股的回报率的四个统计矩

以下 Python 代码计算了标普500指数每支成分股回报率的四个统计矩。标普500成分股的来源是 [https://en.wikipedia.org/wiki/List_of_S%26P_500_companies](https://en.wikipedia.org/wiki/List_of_S%26P_500_companies)。每支成分股的数据来源是雅虎财经。Python 代码使用了 Python 库 yfinance 从雅虎财经检索定价数据。

Python 代码显示了标普500指数每支成分股的雅虎财经 URL。例如，3M 的 URL 是 [https://finance.yahoo.com/quote/MMM](https://finance.yahoo.com/quote/MMM)，超威半导体 (Advanced Micro Devices) 的 URL 是 [https://finance.yahoo.com/quote/AMD](https://finance.yahoo.com/quote/AMD)。

| 股票代码 | 描述 | 均值 | 标准差 | 偏度 | 峰度 | URL | 变异系数 |
|---|---|---|---|---|---|---|---|
| 3M | 3M Company | 0.00423805 | 0.01646032 | -0.446936 | 1.023338 | https://finance.yahoo.com/quote/MMM | 3.90438 |
| ABT | Abbott Laboratories | 0.01194443 | 0.03264195 | 0.237155 | 0.417821 | https://finance.yahoo.com/quote/ABT | 2.73257 |
| ABBV | AbbVie Inc. | 0.0176652 | 0.0312231 | 0.228136 | 0.605504 | https://finance.yahoo.com/quote/ABBV | 1.76857 |
| ABMD | Abiomed | 0.01013462 | 0.0275493 | 0.314733 | 0.605504 | https://finance.yahoo.com/quote/ABMD | 2.7185 |
| ACN | Accenture | 0.01544138 | 0.0320425 | -0.437785 | 0.414638 | https://finance.yahoo.com/quote/ACN | 2.0753 |
| ATVI | Activision Blizzard | 0.0184552 | 0.028109 | -0.876874 | 1.99475 | https://finance.yahoo.com/quote/ATVI | 1.5232 |
| ADBE | Adobe Inc. | 0.0211796 | 0.0342298 | -0.875679 | 0.416794 | https://finance.yahoo.com/quote/ADBE | 1.616 |
| AMD | Advanced Micro Devices | 0.0150877 | 0.0434308 | -0.315442 | 0.42854 | https://finance.yahoo.com/quote/AMD | 2.878 |

以下是完整的 Python 代码及其输出。

Chapter19_SP500Components.ipynb ☆ File Edit View Insert Runtime Tools Help All changes saved

```
python
#Date: May-02-2021
#Python library to retrieve market data from Yahoo! Finance
pip install yfinance
```

```
python
#Date: Apr-10-2021
import requests
from bs4 import BeautifulSoup as bs
import yfinance as yf
import datetime as dt
import time
import numpy as np
import pandas as pd
from tabulate import tabulate
from google.colab import files
```

```
python
def get_html(url):
    try:
        response = requests.get(url)
        response.raise_for_status()
        response.encoding = response.apparent_encoding
    except Exception as e:
        print(f'Exception happen: {e}')
    else:
        return response.text
```

```
python
def parser(html):
    soup = bs(html, 'html.parser')
    tbody = soup.find('tbody')
    resultlist = []
    for tr in tbody.find_all('tr'):
        tdas = tr.find_all('td')
        resultlist.append([tdas[0].string, tdas[1].string])
    return resultlist
```

```
python
#List of all the tickers in the S&P 500
url = 'https://en.wikipedia.org/wiki/List_of_S%26P_500_companies'
html = get_html(url)
result = parser(html)
```

```
python
previousday = dt.date.today()-dt.timedelta(days=1)# get the date of previous day
Default_end = previousday.strftime('%Y-%m-%d') # change the format of the default datetime
years_ago = dt.date.today()-dt.timedelta(days=5 * 365)
Default_start = years_ago.strftime('%Y-%m-%d')

# request user input
print("Calculate the 4 statistical moments of the rate of returns of the S&P 500 stocks.")
Start = input('Enter start date(' + 'Default = 5 Years ago, ' + Default_start + ')-->') or Default_start
T_interval = input('Enter date interval(1d,1wk,1mo Default = 1mo)-->') or '1mo'

Calculate the 4 statistical moments of the rate of returns of the S&P 500 stocks.
Enter start date(Default = 5 Years ago, 2016-05-03)-->2016-05-03
Enter date interval(1d,1wk,1mo Default = 1mo)-->1mo
```

```
python
"""get all data"""
pd.set_option('display.max_rows', None)
pd.set_option('display.max_columns', None)

Data = []
Url = []

for i in range(1,len(result)):
    try:
        Data.append(yf.download(result[i][0].replace(".","-"), start = Start, interval = T_interval)['Adj Close'].dropna())
        Url.append('https://finance.yahoo.com/quote/'+result[i][0])
    except Exception:
        print("Problem retrieving info for ticker: " + result[i][0])
        continue

    if i%20 == 0:
        r = np.random.randint(3,8)
        time.sleep(r)
        print(str(i) + ' of 500   Getting S&P 500 data ...')

Data = pd.concat(Data,axis=1)
```

[*********************100%**********************]  1 of 1 completed
480 of 500   Getting S&P 500 data ...
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
500 of 500   Getting S&P 500 data ...
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed
[*********************100%**********************]  1 of 1 completed

```

```
python
#calculate the 4 moments of statistics of the rates of returns of every ticker of the S&P 500
#https://medium.com/analytics-vidhya/statistics-moments-of-a-distribution-1bcfc4cbbd48
Ret = Data.pct_change()
summary = pd.concat([(Ret.mean(),Ret.std(),Ret.skew(),Ret.kurtosis(),np.divide(Ret.std(),Ret.mean()))],axis=1)
summary.columns = ['Mean', 'standard deviation', 'skewness', 'kurtosis', 'coefficient of variation']
Ticker = [i[0] for i in result]
Ticker = Ticker[1:]
description = [i[1] for i in result]
description = description[1:]
summary.insert(0, "description", description, True)
summary.insert(0, "Stock Name", Ticker, True)
summary.insert(6, "Url", Url, True)
```

```
python
#There are more then 500 tickers in the S&P500 Index
print("")
print(" ")
print("   First Four Moments of Rates of Returns")
print("           S&P 500 ")
print("           " + Start + ' to ' + Default_end + ")")
print(tabulate(summary,headers=summary.columns,tablefmt="github",showindex=False))
print("")
print("S&P 500 List Source: https://www.slickcharts.com/sp500")
```

### 19.12 小结

在本章中，我们讨论了几种用于分析经济活动的价格和数量指数。我们还介绍了三种流行的股票市场指数。我们了解了如何查找道琼斯工业平均指数、标准普尔500指数和纳斯达克综合指数的成分股。

## 参考文献

- Anderson, David R., and Sweeney, Dennis J., and Williams, Thomas A., *Statistics for Business and Financial Economics* 14th edition, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With Vba.”, Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, *Statistics for Business and Financial Economics*, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. “Python for Professionals: Learning Python as a Second Language.”, BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.”, O’Reilly Media, 2017.

# 抽样调查：方法与应用 20

### 20.1 引言

在前几章中，我们研究了抽样，但仅限于简单随机抽样，即每个包含 $n$ 个成员的可能样本都有同等的机会被选中。大多数情况下，由于样本量相对于总体而言较小，这一要求得以满足。但是，当样本量在总体中占据很大一部分时，就必须进行一些调整。

本章可以分为以下几个部分。在第 20.2 节中，我们讨论随机数表；在第 20.3 节中，我们讨论总体均值的置信区间；在第 20.4 节中，我们讨论总体比例的置信区间。在第 20.5 节中，我们确定样本量；最后，在第 20.6 节中，我们总结本章内容。

### 20.2 随机数表

随机数表经常用于获取随机样本。这里我们将用来生成随机数表的分布是均匀分布，因为在许多应用中，我们关注的是每个数字出现的概率相等。均匀分布具有这一性质。

#### 20.2.1 Excel VBA

假设我们有兴趣创建一个10行10列的表格，其中的数字是从0到100随机生成的。下面是用于创建此表格的 Excel VBA 代码。

```
'*************************************************
'/Purpose: To generate 100 numbers from 0 to 100 on the
'/         active sheet
'*************************************************
Sub Random100()
    Dim rRandom As Range
    Dim rCell As Range
    Set rRandom = ActiveSheet.Range("a1:j10")
    For Each rCell In rRandom.Cells
        Randomize ' Initialize random-number generator.
        rCell.Value = Rnd * 100
    Next
    rRandom.NumberFormat = "0"
End Sub
```

#### 20.2.2 Python 代码

下面展示了生成一个10行10列、数字从0到100随机生成的表格的 Python 代码。

```python
import numpy as np
randNum = np.random.randint(0, 100, (10, 10))
print(randNum)
```

输出：
```
[[13 45 85 14 57 66 29 82 4 34]
 [55 8 16 76 49 61 31 38 32 8]
 [33 81 39 77 70 68 28 86 8 42 95]
 [9 30 30 37 45 40 3 83 91 64]
 [62 78 16 2 53 51 99 9 94 14]
 [3 34 64 25 78 15 44 57 17 73]
 [47 25 70 69 46 68 34 46 8 47]
 [45 68 39 3 2 30 27 42 99 13]
 [30 53 45 65 63 94 96 26 72 73]
 [86 29 9 83 28 55 60 92 55 51]]
```

### 20.3 总体均值的置信区间

在前几章中，我们假设要么总体规模足够大，要么样本相对于总体而言足够小，从而可以认为样本是随机的。当情况并非如此时，我们就必须进行调整。一种这样的调整是样本均值的方差。调整后的样本均值方差定义为

$$ \widehat{\sigma_x^2} = \frac{S^2}{n} * \frac{N - n}{N - 1} $$

根据经验法则，如果 $n/N > 0.05$，我们应该使用上述调整后的样本方差。如果 $n/N < 0.05$，我们应该使用计算出的样本方差 $s^2$。

#### 20.3.1 示例 20.1

假设一位投资顾问正在考虑是否一个由1,000名居民组成的小型退休社区是一个有前景的潜在客户来源。为了确定潜在业务，该投资顾问决定分析居民的投资组合规模。一个随机抽样的75名能够匿名回应的居民，产生了 $375,000 的样本均值和 $120,000 的样本标准差。计算投资组合均值的95%置信区间。

样本量与总体量的比率为 n/N = 75/1000 = 0.08。由于样本量与总体量的比率大于0.05，我们应该使用调整后的样本方差。当我们不必对样本均值的方差进行调整时，置信区间的公式为

$$ \bar{x} - z_{\alpha/2} (\sigma/\sqrt{n}) < \mu < \bar{x} + z_{\alpha/2} (\sigma/\sqrt{n}) $$

调整样本均值的方差后，置信区间公式为

$$ \bar{x} - z_{\alpha/2} \hat{\sigma}_{\bar{x}} < \mu < \bar{x} + z_{\alpha/2} \hat{\sigma}_{\bar{x}} $$

##### 20.3.1.1 Python 代码

```python
from scipy import stats
import math

pop_size = int(input("What is the population size? -->"))
sample_size = int(input("What is the sample size? -->"))
sample_std = float(input("What is the sample standard Deviation? -->"))

adj_var = sample_std**2/sample_size * (pop_size - sample_size)/(pop_size - 1)
print("")
print("The adjusted standard deviation is " + "{:.2f}".format(adj_var))
print("")

sample_mean = float(input("What is sample mean? -->"))
CI_range = float(input("What is the desired percentage confidence interval? -->"))

z_score = stats.norm.ppf(1-(1-CI_range)/2)
lower_bound = sample_mean - z_score * math.sqrt(adj_var)
upper_bound = sample_mean + z_score * math.sqrt(adj_var)

print("")
print("the confidence interval is")
print("The lower bound is " + "{:.2f}".format(lower_bound))
print("The upper bound is " + "{:.2f}".format(upper_bound))
```

```
What is the population size? -->1000
What is the sample size? -->75
What is the sample standard Deviation? -->120000
The adjusted standard deviation is 177777777.78

What is sample mean? -->375000
What is the desired percentage confidence interval? -->.95

the confidence interval is
The lower bound is 348867.15
The upper bound is 401132.85
```

从上面的 Python 代码中，我们可以看到95%的置信区间是从 $348,867 到 $401,132。

下面展示了在 Excel 中进行的计算。

### 20.4 总体比例的置信区间

当样本相对于总体而言并非很小时，我们还需要调整样本比例的方差。样本比例的调整方差为

$σ̂²ₓ̄ = \frac{p̂(1 - p̂)}{n} \cdot \frac{N - n}{N - 1}$

#### 20.4.1 示例 20.2

假设我们想确定一个由500名高中毕业班学生组成的班级中，计划上大学的学生比例。对30名随机抽选的学生进行调查，发现有19人将上大学。为总体比例 p 创建一个90%的置信区间。

样本量与总体量的比率为30/500 = 0.06。由于该值大于0.05，我们必须对样本方差进行调整。

##### 20.4.1.1 Python 代码

以下是一个用于计算总体比例的调整方差和置信区间的 Python 程序。

```
import math

pop_size = int(input("What is the population size? -->"))
sample_size = int(input("What is the sample size? -->"))
prop = float(input("What is the proportion? -->"))
adjvar = prop * (1 - prop) / sample_size * (pop_size - sample_size) / (pop_size - 1)

print("")
print("The adjusted var is " + "{:.4f}".format(adjvar))
print("The adjusted std is " + "{:.4f}".format(math.sqrt(adjvar)))

print("")
print("The upper bound is " + "{:.4f}".format(1.645 * math.sqrt(adjvar) + prop))
print("The lower bound is " + "{:.4f}".format(-1.645 * math.sqrt(adjvar) + prop))

Input:
What is the population size? -->500
What is the sample size? -->30
What is the proportion? -->0.6333

Output:
The adjusted var is 0.0073
The adjusted std is 0.0854
The upper bound is 0.7733
The lower bound is 0.4933
```

从 Python 程序中，我们看到90%的置信区间是从49.33%到77.33%。下图展示了在 Excel 中进行的计算。

![](img/3d43132fc434376ae4bad2f2bc63ca59_544_0.png)

### 20.5 确定样本量

到目前为止，我们都是先获得样本量，然后找到标准差。如果我们反过来，知道一个特定的标准差但不知道样本量呢？为达到所需标准差而确定所需样本量的公式为

$$n = \frac{N\sigma^2}{(N-1)\sigma_{\bar{x}}^2 + \sigma^2}$$

#### 20.5.1 示例 20.3

Crow 公司的会计师决定，确定公司平均应收账款的最佳方法是对1,025个账户进行简单随机抽样。假设总体方差 σ² 为 $2,425。如果会计师希望达到 $75 的精确度水平，她应该抽取多大的样本量？

##### 20.5.1.1 Python 代码

以下是用于计算样本量的 Python 代码。

```
N = int(input("What is the population size? --> "))
s_var = float(input("What is the sample variance? --> "))
p_var = float(input("What is the population variance? --> "))
n = N * p_var / ((N-1) * s_var + p_var)
print("The required sample size is " + str(int(n + 1)))

What is the population size? --> 1025
What is the sample variance? --> 75
What is the population variance? --> 2425
The required sample size is 32
```

从 Python 输出中，我们可以看到32个账户的样本将产生所需的结果。下图展示了在 Excel 中进行的计算。

![](img/3d43132fc434376ae4bad2f2bc63ca59_545_0.png)

### 20.6 总结

在本章中，我们首先讨论了如何生成随机数表。然后我们讨论了样本量与总体量之比大于0.05的样本。这很重要，因为在这种情况下，我们必须进行一些调整以使估计无偏。我们还学习了如何为所需的样本方差确定所需的样本量。

## 参考文献

- Anderson, David R, and Sweeney, Dennis J, and Williams, Thomas A, *Statistics for Business and Financial Economics* 14th edition, AbeBooks Seller, 2020.
- Kusleika, Dick and Alexander, Michael. “Excel 2019 Power Programming With Vba.”, Wiley, 2019.
- Lee, C. F., J. C. Lee, and A. C. Lee, *Statistics for Business and Financial Economics*, Springer Academic Publishers, 3rd Edition, 2013.
- Telles, Matt. “Python for Professionals: Learning Python as a Second Language.”, BPB Publications, 2019.
- Wickham, Hadley and Grolemund, Garrett. “R for Data Science: Import, Tidy, Transform, Visualize, and Model Data.”, O’Reilly Media, 2017.

### 21.1 引言

本章最初出自 Lee 等人 (2013)。它讨论了统计决策理论。本章涵盖的主要主题包括：(i) 决策的四个关键要素，(ii) 基于极值的决策，(iii) 期望货币价值与效用分析，(iv) 贝叶斯策略，(v) 决策树与期望货币价值，(vi) 均值与方差权衡分析（可选），(vii) 用于资本预算决策的均值与方差方法。

本章将重点介绍 Excel 应用。第21.2节讨论了在决策树方法中计算期望货币价值的 Excel 应用。第21.3节介绍了在确定性条件下用于资本预算决策的 NPV 和 IRR 方法的 Excel 应用。第21.4节讨论了在不确定性条件下用于资本预算决策的 z 统计量方法的 Excel 应用。第21.5节对本章进行了总结。

### 21.2 决策树与期望货币价值

参照 Lee 等人 (2013) 第21.6节的例子，我们假设一家石油公司正在决定是先测试是否有石油，还是直接钻探。如果发现石油，收入为100万美元，钻探成本为10万美元。公司必须决定是否先测试是否有石油。如果不测试，发现石油的概率为0.1。因此，公司不测试的期望价值为0（100万美元乘以0.1，减去10万美元的钻探费用）。石油测试的成本为5万美元。如果测试结果为阳性，发现石油的概率为0.6；如果测试结果为阴性，发现石油的概率为0.05。

测试结果为阴性的预期收益为 0.05(1,000,000)–100,000–50,000 = –$100,000。如果测试结果为阳性，预期利润为 (1,000,000)(0.6)–100,000–50,000 = $450,000。如果公司的测试结果为阴性，则不应钻探；然而，如果测试结果为阳性，则应该钻探。这一分析清楚地表明应该进行测试。上述信息可以总结在表21.1中。表21.1对应的决策树 Excel 函数如图21.1所示。图21.1对应的决策树结果如图21.2所示。

### 21.3 确定性条件下资本预算决策的 NPV 和 IRR 方法

净现值（NPV）法和内部收益率（IRR）法都可用于进行资本预算决策。例如，项目A和项目B，第0年至第4年的初始支出和净现金流入如表21.2所示。在表21.2中，我们知道项目A和B在第0年的初始支出分别为80,000美元和50,000美元。在第1年，项目A和B的追加投资分别为20,000美元和50,000美元。项目A未来4年的净现金流入分别为20,000美元、30,000美元、50,000美元和50,000美元。项目B未来4年的净现金流入分别为40,000美元、60,000美元、30,000美元和10,000美元。

| 石油钻探问题数据 | |
| :--- | :--- |
| 测试成本 | 50,000 |
| 钻探成本 | 100,000 |
| 成功钻探的收益 | 1,000,000 |
| **测试结果概率** | |
| 阳性 | 0.5 |
| 阴性 | 0.5 |
| **钻探结果概率** | |
| 测试阳性 | |
| &nbsp;&nbsp;&nbsp;成功 | 0.6 |
| &nbsp;&nbsp;&nbsp;失败 | 0.4 |
| 测试阴性 | |
| &nbsp;&nbsp;&nbsp;成功 | 0.05 |
| &nbsp;&nbsp;&nbsp;失败 | 0.05 |
| 不测试 | |
| &nbsp;&nbsp;&nbsp;成功 | 0.1 |
| &nbsp;&nbsp;&nbsp;失败 | 0.0 |

![](img/3d43132fc434376ae4bad2f2bc63ca59_548_0.png)

项目的净现值是通过将项目的现金流以适当的资本成本折现到当前来计算的。用于计算 NPV 的公式定义如下：

$$NPV = \sum_{t=1}^{N} \frac{CF_t}{(1+k)^t} - I$$
(21.1)

其中
k = 适当的折现率。
CFt = 第 t 期的净现金流（正或负），
I = 初始支出，
N = 项目寿命。

### 21.4 统计分布法

#### 21.4.1 方法论

投资方案的风险通常定义为其可能收益的变异性。决策情境通常可分为三种类型：确定性、风险和不确定性。风险与不确定性的区别在于，风险涉及特定事件发生的概率是已知的情况，而不确定性则意味着这些概率本身是未知的。尽管两者之间的严格区别不容忽视，但在本章中，“风险”和“不确定性”这两个术语将交替使用。

投资、竞争、技术发展、消费者偏好和劳动力市场条件等特有的经济因素，是使得预测未来几乎不可能的少数因素之一。因此，投资项目的收入、成本和经济寿命都具有不确定性。

引入风险因素后，一家公司对于两个具有相等净现值或内部收益率的投资方案不再无动于衷。在不确定性下进行资本预算分析时，应同时估算净现值及其标准差（$\sigma_{\text{NPV}}$）。不确定性下的净现值方法可定义为

$$
\widehat{NPV} = \sum_{t=1}^{N} \frac{\widetilde{C}_t}{(1+k)^t} + \frac{S_n}{(1+k)^N} - I_0 \tag{21.3}
$$

其中 $C_t$ 是第 $t$ 期的不确定净现金流，$k$ 是风险调整折现率，$S_n$ 是残值，$I_0$ 是初始支出。净现值分布的均值及其标准差可定义为：

$$
\overline{NPV} = \sum_{t=1}^{N} \frac{\overline{C}_t}{(1+k)^t} + \frac{S_n}{(1+k)^N} - I_0 \tag{21.4}
$$

$$
\sigma_{NPV} = \left[ \sum_{t=1}^{N} \frac{\sigma_t^2}{(1+k)^{2t}} + \sum_{\tau=1}^{N} \sum_{t=1}^{N} w_t w_{\tau} Cov (C_{\tau}, C_{t}) \right]^{1/2} \quad (\tau \neq t), \tag{21.5}
$$

其中
$\sigma_t^2$ = 第 $t$ 期现金流的方差。
$W_t$, $W_{\tau}$ = 分别是第 $t$ 期和第 $\tau$ 期的折现因子，即，

$$
W_t = \frac{1}{(1+K_f)^t} \quad \text{and} \quad W_{\tau} = \frac{1}{(1+K_f)^{\tau}}
$$

$Cov(C_{\tau}, C_{t})$ = 现金流 $C_{\tau}$ 和 $C_{t}$ 之间的协方差。
第 $t$ 期和第 $\tau$ 期之间的现金流通常是相关的。因此，$Cov(C_{t}, C_{\tau})$ 是估算 $\sigma_{NPV}$ 的一个重要因素。这些现金流关系的大小、符号和程度取决于经济运营条件以及所生产产品或服务的性质。如果只有三个时期，那么公式 21.5 中括号内的所有项可以如表 21.3 所示。表 21.3 对角线元素 [$W_1^2\sigma_1^2$, $W_2^2\sigma_2^2$, $W_3^2\sigma_3^2$] 的总和构成了公式 21.5 的第一部分，即

$$
\sum_{t=1}^{N} \frac{\sigma_t^2}{(1+K_f)^{2t}}
$$

表 21.3 中所有其他元素的总和给出了公式 21.5 的第二部分，即

$$
\sum_{t=1}^{N} \sum_{\tau=1}^{N} w_t w_{\tau} Cov(C_{\tau}, C_t), \quad t \neq \tau
$$

$Cov(C_{\tau}, C_{t})$ 用于衡量第 $t$ 期和第 $\tau$ 期现金流之间的协变性。众所周知：

$$
Cov(C_t, C_{\tau}) = \rho_{t\tau}\sigma_t\sigma_{\tau}, \tag{21.6}
$$

其中 $\rho_{t\tau}$ 是第 $t$ 期现金流与第 $\tau$ 期现金流之间的相关系数。在一个特殊情况下，现金流在时间上是完全相关的。如果情况如此，那么实际现金流偏离其相应预期现金流盈利分布均值的程度，为我们提供了未来时期现金流将以类似方式偏离的信息。换句话说，公式 (21.5) 可以改写为：³

$$
\sigma_{NPV} = \sum_{t=1}^{N} \frac{\sigma_t}{(1 + k)^t}. \tag{21.7}
$$

如果现金流相互独立，则公式 (21.5) 简化为：

$$
\sigma_{NPV} = \sqrt{\sum_{t=1}^{N} \frac{\sigma_t^2}{(1 + k)^{2t}}}. \tag{21.8}
$$

Hillier (1963) 结合了相互独立和完全相关的假设，开发了一个处理混合情况的模型。公式 (21.9) 定义的模型可用于分析那些部分预期现金流密切相关，而其他现金流相当独立的投资方案。

$$
\sigma = \sqrt{\sum_{t=1}^{N} \frac{\sigma_{yt}^2}{(1 + k)^{2t}} + \sum_{h}^{m} \left( \sum_{t=1}^{N} \frac{\sigma_{ct}^{h}}{(1 + k)^{t}} \right)^{2}}, \tag{21.9}
$$

其中 $\sigma_{yt}^{2}$ 是第 $t$ 期独立净现金流的方差，$\sigma_{ct}^{h}$ 是完全相关现金流序列 $h$ 中第 $t$ 期的标准差。显然，公式 (21.9) 是公式 (21.7) 和 (21.8) 的组合。Chen 和 Moore (1982) 通过引入估计风险，将该模型进行了推广。

他们认为 Hillier (1963) 的方法由于参数确定性的假设而不切实际。在现实中，概率分布的参数从未被确切知晓，因此基于 Hillier 方法的资本预算决策可能具有潜在的误导性，因为该方法忽略了估计风险。因此，Chen 和 Moore (1982) 用贝叶斯框架扩展了 Hillier 的方法，从而推导出一个不依赖于未知参数的预测分布。因此，在 Chen 和 Moore (1982) 的方法中，可以消除估计风险对资本预算决策的影响。

此外，Wang 和 Lee (2010) 提供了模糊实物期权估值方法，以解决不确定性环境下的资本预算决策。在 Wang 和 Lee 的模型框架中，概率的概念被用于描述模糊事件，估计的现金流基于模糊数字，这能更好地反映项目中的不确定性。通过使用模糊实物期权估值，管理者可以在有限资本预算的假设下选择模糊项目并确定放弃项目的最佳时机。

为了说明公式 (21.9) 的模型，假设一家公司正在考虑推出一种新产品，预计未来 5 年会有回报。由于产品的市场接受度不确定，管理层认为，如果最初的接受度超过预期，那么未来几年的实际接受度也将超过预期，且比例大致相同。为简单起见，认为净营销现金流（销售额减去营销和广告费用）可以视为在时间上完全相关。

另一方面，对项目初始投资和生产成本的估计是相当可靠的，因此任何偏离预期的情况都被认为是随机波动造成的。因此，初始投资和净生产现金流被视为在时间上相互独立。推出新产品的概率信息如表 21.4 所示。我们假设所涉及的每个概率分布都可以视为正态分布。如果使用 10% 作为无风险利率，该方案的净现值期望值为

![](img/3d43132fc434376ae4bad2f2bc63ca59_549_0.png)

**图 21.2** 图 21.1 的决策树结果

**表 21.2** NPV 方法和 IRR 方法的部分输入信息

| | | 第 0 年 | 第 1 年 | 第 2 年 | 第 3 年 | 第 4 年 |
|---|---|---|---|---|---|---|
| **项目 A** | 成本 | -$80,000 | -$20,000 | 0 | 0 | 0 |
| | 回报 | 0 | $20,000 | $30,000 | $50,000 | $50,000 |
| **项目 B** | 成本 | -$50,000 | -$50,000 | 0 | 0 | 0 |
| | 回报 | 0 | $40,000 | $60,000 | $30,000 | $10,000 |

使用 Excel 函数，我们可以计算项目 A 和 B 的净现值。我们也可以使用 Excel NPV 函数计算上面的示例。NPV 是一个函数，用于通过折现率和一系列未来付款（负值）和收入（正值）来计算投资的净现值。单元格 H10 中的 NPV 函数等于

```
= NPV(C2, D10:G10) + C10
```

基于图 21.3 中的 NPV 函数，NPV 结果如图 21.4 所示。内部收益率（IRR, r）是使项目折现现金流等于其投资的折现率。因此，必须迭代求解公式 (21.2) 中的 r：

> $$\sum_{t=1}^{N} \frac{CF_t}{(1+r)^t} = I \qquad (21.2)$$

546

21 统计决策理论

![](img/3d43132fc434376ae4bad2f2bc63ca59_550_0.png)

图 21.3 NPV 方法的 Excel 计算函数

![](img/3d43132fc434376ae4bad2f2bc63ca59_550_1.png)

图 21.4 NPV 方法的 Excel 计算结果

![](img/3d43132fc434376ae4bad2f2bc63ca59_551_0.png)

图 21.5 IRR 的 Excel 计算结果

其中

CFt = 第 t 期的净现金流（正或负），
I = 初始投资，
N = 项目寿命。
r = 内部收益率。

此外，我们可以使用 Excel 函数 IRR 来计算内部收益率。IRR 是一个函数，用于计算内部收益率，该收益率是投资由定期发生的付款（负值）和收入（正值）所获得的回报率。单元格 I10 中的 IRR 函数是

```
= IRR(C10 : G10)
```

基于图 21.3 中的 IRR 函数，IRR 的 Excel 计算结果如图 21.5 所示。第 28 章将更详细地讨论资本预算中的 NPV 和 IRR 方法。

| $W_1^2\sigma_1^2$ | $W_1W_2\text{Cov}(C_1, C_2)$ | $W_1W_3\text{Cov}(C_1, C_3)$ |
|---|---|---|
| $W_2W_1\text{Cov}(C_2, C_1)$ | $W_2^2\sigma_2^2$ | $W_2W_3\text{Cov}(C_2, C_3)$ |
| $W_3W_1\text{Cov}(C_3, C_1)$ | $W_3W_2\text{Cov}(C_3, C_2)$ | $W_3^2\sigma_3^2$ |## 表21.4 新产品的预期现金流

| 年份 | 来源 | 净现金流预期值（单位：千美元） | 标准差（单位：千美元） |
|---|---|---|---|
| 0 | 初始投资 | -$600 | $50 |
| 1 | 生产现金流出 | -250 | 20 |
| 2 | 生产现金流出 | -200 | 10 |
| 3 | 生产现金流出 | -200 | 10 |
| 4 | 生产现金流出 | -200 | 10 |
| 5 | 生产流出 - 残值 | -100 | 15 |
| 1 | 营销 | 300 | 50 |
| 2 | 营销 | 600 | 100 |
| 3 | 营销 | 500 | 100 |
| 4 | 营销 | 400 | 100 |
| 5 | 营销 | 300 | 100 |

$$NPV = \sum_{t=0}^{5} \frac{C_t}{(1.04)^t} = -600 + \frac{300 - 250}{(1.04)} + \frac{600 - 200}{(1.04)^2} + \frac{500 - 200}{(1.04)^3} + \frac{400 - 200}{(1.04)^4} + \frac{300 - 100}{(1.04)^5} = \$419.95 = \$420.00.$$

$$\sigma_{NPV} = \left[ 50^2 + \frac{20^2}{(1.04)^2} + \cdots + \frac{15^2}{(1.04)^{10}} + \left( \frac{50}{1.04} + \cdots + \frac{100}{(1.04)^5} \right)^2 \right]^{1/2} = \$398.$$

$$\text{Pr} (\$420 \pm \$398) = 68.27\%;$$
$$\text{Pr} (\$420 \pm (2)(\$398)) = 95.45\%;$$
$$\text{Pr} (\$420 \pm (3)(\$398)) = 99.73\%.$$

根据式(21.7b)，我们可以计算标准差如下：

经希尔许可转载，"用于评估风险投资的概率信息的推导"，*《管理科学》* 9 (1963年4月)。版权 1963 归管理科学协会所有。

因此，该提案的预期净现值为$420，与净现值相关的分布的标准差为$398。利用此信息，我们可以对净现值给出一个区间推断如下：

希尔的方法对我们处理现金流在时间上的相关性有很大帮助，但他的方法并不总是实际可行。对于许多投资提案，现金流并不完全属于这两类中的任何一类，因为在实践中，它们在时间上的相关性并非完全。如果相关性是中等的，那么希尔提出的分类就不合适了。由博尼尼（1975）和其他人为处理中等相关性问题所提出的方法是使用一系列条件概率分布。王和李（2010）从模糊集和实物期权的角度扩展了博尼尼的研究成果。

为了说明这个模型的应用，我们参考表21.5，其中我们考虑一个项目，需要$10,000的初始支出（第1列）。在接下来的每个时间段（第3、5和7列），将收到的现金流并非完全已知，但假设每个时期每个现金流的概率是已知的（第2、4和6列），因此我们处理的是风险案例，而非严格的不确定性。我们注意到第（4）和（6）列是条件概率数字，其中后期的预期现金流很大程度上取决于前期发生的情况。根据我们在第1、2和3期的现金流及简单概率估计，我们发现有27种可能的联合概率（第8列），其中每一个都对应一个现金流序列。因此，在最上面的路径中，我们发现联合概率0.015与第1期$2000的现金流相关，随后是第2期和第3期的$2000和$1000现金流。这条特定路径是最差可能的结果：以未贴现美元计算，投资损失了50%。在另一端，我们发现最佳可能结果提供了$12,945的回报（表21.6的最后一行），联合概率为0.0125。其他25种可能模式的回报和联合概率可以类似地计算。

虽然这个过程中的主要障碍在于估计现金流和概率，但我们认识到我们最终感兴趣的是净现值数字。表21.8b给出了每个现金流序列的现金流的现值和项目的净现值，其中使用了4%的固定贴现率。当我们将每个联合概率乘以与该概率相关的预期净现值时，我们得到了整个项目的预期净现值，如表中所示为$2,517.18。此外，从所有27个预期净现值数字中，我们可以计算整个项目的方差和标准差，如表21.8b下半部分所示分别为$20,359,090.91和$4,512.11，这些数字可用于评估项目的风险性。

使用这种形式的条件概率分布使我们能够考虑现金流在时间上的依赖性或相关性。在上述例子中，第3期的现金流取决于第2期和第1期的现金流规模。给定第1期的现金流，第2期的现金流可以在一个范围内变化，但这个范围比不知道第1期现金流时更确定。类似地，允许第3期的现金流在一组值范围内变化，该范围部分由前期实现的现金流决定。最重要的是应该注意到，我们假设我们知道每个现金流数字的分布以及与每个现金流相关的概率，并且，进一步，一旦我们做出投资决策，我们或多或少地将自己锁定在该项目中。在下一节中，我们放宽后一个假设，并允许将序贯决策引入条件概率决策框架。

## 表21.5 条件概率分布方法示例

| 初始支出 第0期 (1) | 初始概率 P(1) (2) | 净现金流 (3) | 条件概率 P(3|2,1) (4) | 净现金流 (5) | 条件概率 P(3|2,1) (6) | 现金流 (7) | 联合概率 (8) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | | | 0.25 | 2000 | 0.2 | 1000 | 0.015 |
| | | | | | 0.5 | 2000 | 0.0375 |
| | | | | | 0.3 | 3000 | 0.0225 |
| | | | | | 0.2 | 2000 | 0.03 |
| 10,000 | 0.3 | 2000 | 0.5 | 3000 | 0.5 | 3000 | 0.075 |
| | | | | | 0.3 | 4000 | 0.045 |
| | | | | | 0.2 | 3000 | 0.015 |
| | | | 0.25 | 4000 | 0.5 | 4000 | 0.0375 |
| | | | | | 0.3 | 5000 | 0.0225 |
| | | | | | 0.3 | 2000 | 0.045 |
| | | | 0.3 | 3000 | 0.4 | 4000 | 0.06 |
| | | | | | 0.3 | 6000 | 0.045 |
| | | | | | 0.3 | 4000 | 0.06 |
| | 0.5 | 4000 | 0.4 | 5000 | 0.4 | 5000 | 0.08 |
| | | | | | 0.3 | 6000 | 0.06 |
| | | | | | 0.3 | 5000 | 0.045 |
| | | | 0.3 | 7000 | 0.4 | 7000 | 0.06 |
| | | | | | 0.3 | 9000 | 0.045 |
| | | | | | 0.25 | 4000 | 0.0125 |
| | | | 0.25 | 5000 | 0.5 | 6000 | 0.025 |
| | | | | | 0.25 | 8000 | 0.0125 |
| | | | | | 0.25 | 5000 | 0.025 |
| | 0.2 | 6000 | 0.5 | 7000 | 0.5 | 7000 | 0.05 |
| | | | | | 0.25 | 9000 | 0.025 |
| | | | | | 0.25 | 7000 | 0.0125 |
| | | | 0.25 | 8000 | 0.5 | 9000 | 0.025 |
| | | | | | 0.25 | 11,000 | 0.0125 |

## 表21.6 净现值与联合概率

| 现值 | 净现值 | 概率 |
|---|---|---|
| 4,661.2 | -5,338.8 | 0.015 |
| 5,550.2 | -4,449.8 | 0.0375 |
| 6,439.2 | -3,560.8 | 0.0225 |
| 6,474.76 | -3,525.24 | 0.03 |
| 7,363.76 | -2,636.24 | 0.075 |
| 8,252.76 | -1,747.24 | 0.045 |
| 8,288.32 | -1,711.68 | 0.015 |
| 9,177.32 | -822.68 | 0.0375 |
| 10,066.32 | 66.32 | 0.0225 |
| 8,297.84 | -1,602.16 | 0.045 |
| 10,175.84 | 175.84 | 0.06 |
| 11,953.84 | 1,953.84 | 0.045 |
| 12,024.96 | 2,024.96 | 0.06 |
| 12,913.96 | 2,913.96 | 0.08 |
| 13,802.96 | 3,802.96 | 0.06 |
| 14,763.08 | 4,763.08 | 0.045 |
| 16,541.08 | 6,541.08 | 0.06 |
| 18,319.08 | 8,319.08 | 0.045 |
| 13,948.04 | 3,948.04 | 0.0125 |
| 15,726.04 | 5,726.04 | 0.025 |
| 17,504.04 | 7,504.04 | 0.0125 |
| 16,686.16 | 6,686.16 | 0.025 |
| 18,464.16 | 8,464.16 | 0.05 |
| 20,242.16 | 10,242.16 | 0.025 |
| 19,388.72 | 9,388.72 | 0.0125 |
| 21,166.72 | 11,166.72 | 0.025 |
| 22,944.72 | 12,944.72 | 0.0125 |

#### 21.4.2 Excel 与 VBA 应用

在本节中，我们将展示如何使用 Excel 和 VBA 来计算式21.4、21.5和21.7。首先，我们将展示如何用 Excel 程序计算表21.6中连续数据的均值和标准差。在表21.6中，第一列“PV”代表未来净现金流入的现值总和。第二列代表净现值，即现值减去初始支出。最后，第三列代表发生的概率。

贴现率 = 4%
净现值 = $2,517.182。
方差 = $20,359,090.9093。
标准差 = $4,512.105。

## 21.4 Excel程序与VBA在资本预算中的应用

现在我们讨论如何使用Excel程序或VBA，基于图21.6中的数据来计算均值和方差。在此表格中，A列展示经济状态，B列展示发生概率，C列展示回报率，D列展示B列与C列的乘积。利用这些信息，我们可以使用Excel程序来计算项目X和项目Y的均值和标准差。从图21.6中，我们发现项目X和项目Y的回报率均为15%，但项目X的标准差为7.071%，而项目Y的标准差为17.678%。因此，我们可以得出结论：我们应当优先选择项目X而非项目Y。

图21.7展示了如何使用Excel程序来计算公式21.4和21.7。在图21.7中，我们拥有项目A和项目B的初始投资、净现金流入以及与净现金流入相关的标准差信息。从Excel输出结果中，我们发现项目A和项目B的净现值均为18.92美元。然而，项目A的标准差为15.16，高于项目B的标准差7.58。因此，我们将得出结论：项目B的表现会优于项目A。

现在，我们将通过允许不同时期的现金流之间不是正完全相关来推广前面的例子。换句话说，我们将使用公式21.4和21.5在不确定性条件下进行资本预算决策。计算 $\sigma_{NPV}$ 有两种方法。

第一种方法使用Excel的矩阵乘法和转置来计算 $\sigma_{NPV}$。单元格B10中的函数为

> = SQRT(MMULT(MMULT(TRANSPOSE(G4:G8), B4:F8), G4:G8))

由于这是矩阵运算的一种，在单元格中输入该函数后，我们必须按Ctrl + Shift + Enter来获得结果，该结果展示在图21.8中。

第二种方法使用VBA编写一个用户自定义函数来计算净现值的标准差。以下是VBA代码。

```
Function SigmaNPV(vcvm, rate)
    Dim n, i, j
    Dim sigmasum() As Variant
    n = vcvm.Columns.Count
    ReDim sigmasum(n, n)
    For i = 1 To n
        For j = 1 To n
            sigmasum(i, j) = vcvm(i, j) / (1 + rate) ^ (i + j)
        Next j
    Next i
    SigmaNPV = Sqr(Application.Sum(sigmasum))
End Function
```

图21.9展示了使用用户自定义VBA函数计算净现值标准差（sigma）的结果。在单元格B11下方为：

`= sigmaNPV(B4:F8, B9)`

*注：图21.9中的"variance"需要改为"variance"（此处原文提示如此，可能指中文翻译中的对应术语）。

在图21.9中，我们输入了五个时期之间的方差-协方差矩阵信息。此信息通常是通过输入与项目五个时期相关的现金流信息数据计算得出的。

无论使用哪种方法，我们都发现净现值的标准差为12.24。遵循与前面示例中讨论的相同步骤，我们可以在不确定性条件下进行资本预算。净现值法和用于资本预算决策的统计方法都将在第28章讨论。

### 21.5 总结

在本章中，我们已经展示了如何使用Excel程序来完成：(i) 决策树与期望货币价值，(ii) 在确定性条件下用于资本预算决策的净现值和内部收益率方法，(iii) 我们使用Excel程序或VBA程序来执行不确定性条件下资本预算的统计分布方法。在本书的B部分，我们将进一步详细讨论Excel和VBA程序。

### 图21.7 资本预算决策信息

| 项目            | 项目A现金流 | 项目A标准差 | 项目B现金流 | 项目B标准差 |
|----------------|------------|------------|------------|------------|
| 投资            | 60         |            | 60         |            |
| 第1年           | 20         | 4          | 20         | 2          |
| 第2年           | 20         | 4          | 20         | 2          |
| 第3年           | 20         | 4          | 20         | 2          |
| 第4年           | 20         | 4          | 20         | 2          |
| 第5年           | 20         | 4          | 20         | 2          |
| 残值            | 5          |            | 5          |            |
| 利率            | 10%        |            |            |            |
| 净现值          | $18.92     |            | $18.92     |            |
| σ_NPV          | 15.16      |            | 7.58       |            |

### 图21.8 净现值标准差的通用公式

| 项目          | 第1年 | 第2年 | 第3年 | 第4年 | 第5年 | 权重      |
|---------------|-------|-------|-------|-------|-------|-----------|
| 第1年         | 16    | 9     | 9     | 9     | 9     | 0.909091  |
| 第2年         | 9     | 16    | 9     | 9     | 9     | 0.826446  |
| 第3年         | 9     | 9     | 16    | 9     | 9     | 0.751315  |
| 第4年         | 9     | 9     | 9     | 16    | 9     | 0.683013  |
| 第5年         | 9     | 9     | 9     | 9     | 16    | 0.620921  |
| 利率          | 10%   |       |       |       |       |           |
| σ_NPV         | 12.24 |       |       |       |       | Excel矩阵乘法 |
| σ_NPV         | 12.24 |       |       |       |       | 用户自定义函数 |

## 参考文献

安德森, 大卫·R, 斯威尼, 丹尼斯·J, 和威廉姆斯, 托马斯·A，《商业与金融统计学》第14版，AbeBooks Seller，2020。

Chen, SN 和 WT Moore (1982). 不确定性下的投资决策：希尔勒方法中估计风险的应用。《金融与定量分析杂志》，17 (9月), 425-440。

Excel 2013 由 Microsoft Inc. 出版，One Microsoft Way, Redmond, WA, USA。

Hillier, F (1963). 评估风险投资的概率信息推导。《管理科学》，9 (4月), 443-457。

Kusleika, Dick 和 Alexander, Michael. "Excel 2019 VBA高级编程。", Wiley, 2019。

Lee, CF, JC Lee 和 AC Lee, "商业与金融统计学"，Springer, New York 2013。

Minitab 17, Minitab Inc., State College, Pennsylvania, USA。

SAS 2014 由 SAS Institute Inc. 出版，100 SAS Campus Drive, Cary, NC, USA。

Telles, Matt. "专业人士Python指南：将Python作为第二语言学习。", BPB Publications, 2019。

Wang, SY 和 CF Lee (2010) 一种模糊看涨期权估值方法。《国际信息技术与决策杂志》第09卷：第05期，2010年9月, 695–714。

Wickham, Hadley 和 Grolemund, Garrett. "R数据科学：导入、清洗、转换、可视化与建模数据。", O’Reilly Media, 2017。

## 第二部分

## 投资组合分析

## 风险分类、估计与分散化

### 22

### 22.1 引言

本章阐述在商业运营、公司融资决策和分散化背景下风险的基本概念。通过使用基本统计程序解释了风险的衡量方法。同时包含了优势原则的概念及其应用，以及投资组合理论。

我们将在第22.2节讨论风险的类型和分类，以此开始本章。接着是关于投资组合分析概念及其应用的第22.3节。第22.4节讨论了根据风险和回报概念确定商业贷款利率的问题。第22.5节讨论了优势原则以及使用业绩指标来比较不同投资组合表现的必要性。最后，在第22.6节总结了本章的结果。附录22A探讨正态分布。附录22B讨论了如何使用最小方差方法为双证券投资组合推导最优权重。在附录22C中，我们展示了如何使用夏普业绩指标方法为双证券投资组合推导最优权重。最后，在附录22D中，我们根据五家公司和标准普尔指数计算了贝塔系数、夏普业绩指标和最优投资组合权重。

### 22.2 风险分类

在前面，我们讨论了股票的回报率。在本章中，我们将讨论与回报率相关的风险。风险被定义为成功或失败的概率，其中成功是指投资获利，失败是指投资亏损。在金融和会计中，我们指的风险是与投资回报率（ROI）或证券回报率相关的波动程度。根据其来源，风险可分类为经营风险或财务风险。风险的来源对于公司管理者和股东确定和评估公司市场价值都很有用。

#### 22.2.1 经营风险

经营风险，有时称为运营风险，是指与不同业务类型和运营策略相关的净收入和现金流的波动程度。营业收入的波动代表了经营风险。对股东而言的经营风险通常源于对公司产品市场、投入市场或运营的不确定性的担忧。经营风险也可能内在于公司的商业活动中。如果一家公司完全由股权融资，那么可以使用投资回报率、每股收益（EPS）和净资产收益率（ROE）的波动来确定经营风险。

通用汽车（公司A）和福特（公司B）来年可能的回报率列于表22.1中。在表22.1中，我们看到有20%的概率来年经济繁荣，在这种情况下，通用汽车和福特都会有较高的回报率；还有20%的概率出现衰退，这将意味着通用汽车和福特的回报率都会较低。

### 表 22.1 投资回报率（ROI）与经济状态
| 经济状态 | 状态发生概率 (p<sub>i</sub>) | 通用汽车 (X<sub>AI</sub>) 的 ROI (A<sub>1</sub>) (%) | 福特 (X<sub>BI</sub>) 的 ROI (B<sub>1</sub>) (%) |
| :--- | :--- | :--- | :--- |
| 繁荣 | 0.20 | 15 | 14 |
| 正常 | 0.60 | 12 | 11 |
| 衰退 | 0.20 | 4 | 3 |

这两家汽车制造商的预期投资回报率和方差可以通过公式 22.1 和 22.2 计算：

```
预期 ROI = $\overline{X} = \sum_{i=1}^{n} X_iP_i$ 												(22.1)

ROI 方差 = $\sigma^2 = \sum_{i=1}^{n} (X_i - \overline{X})^2P_i$ 						(22.2)
```

其中，P<sub>i</sub> = 第 i 种经济状态发生的概率，X<sub>i</sub> = 第 i 种经济状态下的 ROI。
将表 22.1 的数据代入公式 22.1 和 22.2，我们得到：
通用汽车：$\overline{X}$<sub>A</sub> = (0.15)(0.2) + (0.12)(0.6) + (0.4)(0.2) = 11%
福特：$\overline{X}$<sub>B</sub> = (0.14)(0.2) + (0.11)(0.6) + (0.3)(0.2) = 10%
通用汽车：$\sigma$<sub>A</sub><sup>2</sup> = (0.15 – 0.11)<sup>2</sup>(0.2) + (0.12 – 0.11)<sup>2</sup>(0.6) + (0.4 – 0.11)<sup>2</sup>(0.2) = 0.00136。
福特：$\sigma$<sub>B</sub><sup>2</sup> = (0.14 – 0.10)<sup>2</sup>(0.2) + (0.11 – 0.10)<sup>2</sup>(0.6) + (0.3 – 0.1)<sup>2</sup>(0.2) = 0.00136。
这些结果显示，通用汽车的预期投资回报率为 11%，福特为 10%，两家公司的投资回报率方差均为 0.00316。因此，两公司的绝对经营风险大致相同。
为了同时从预期回报和风险角度比较这两家公司，我们使用公式 22.3 所示的变异系数：

```
变异系数 (CV) = $\frac{\sigma}{\overline{X}}$ 										(22.3)
```

通用汽车和福特的变异系数确定如下：

```
通用汽车：$CV_A \frac{\sqrt{0.00136}}{0.11} = \frac{0.369}{0.11} = 0.3353$

福特：$CV_B = \frac{\sqrt{0.00136}}{0.10} = \frac{0.0369}{0.10} = 0.3690$
```

这些变异系数表明，福特每单位回报所承担的风险大于通用汽车每单位回报所承担的风险。也就是说，即使两家公司面临相同的经营风险，但当我们同时考虑风险和回报时，通用汽车更为优越。应当注意的是，这一结论在投资组合的背景下不一定成立，在投资组合中，合适的衡量风险指标不仅是方差或变异系数，还包括相关系数。（这将在本章稍后更详细地讨论。）
如果公司投资回报率的概率分布是正态的，那么可以利用通用汽车和福特投资回报率的均值和标准差来计算投资回报率大于或小于某一特定金额的概率。我们现在将讨论用于标准化分布的方法，以确定某个特定的投资回报率偏离均值有多少个标准差。假设我们想知道通用汽车实际投资回报率大于 15.44% 的概率。在对分布进行标准化处理时（见附录 22A），我们得到：

```
$Z = \frac{15.44\% - 11\%}{3.69\%} = 1.20 \text{ 个标准差}$
```

参照本书末尾附录中的正态分布表，我们发现实际投资回报率大于 15.44% 的概率为 0.885。
对于正态分布，实际投资回报率落在预期投资回报率 ±1 个标准差范围内的概率为 68.27%，落在 ±2 个标准差范围内的概率为 95.45%，落在 ±3 个标准差范围内的概率为 99.73%。通用汽车和福特投资回报率的区间估计如下所示：

|   | 区间 | 发生概率 (%) |
|---|----------|--------------------------|
| 通用汽车 | 0.11 – 0.037 < X < 0.11 + 0.037 | 68.27 |
|   | 0.11 – 0.074 < X < 0.11 + 0.074 | 95.45 |
|   | 0.11 – 0.111 < X < 0.11 + 0.111 | 99.73 |
| 福特 | 0.10 – 0.037 < X < 0.10 + 0.037 | 68.27 |
|   | 0.11 – 0.074 < X < 0.11 + 0.074 | 95.45 |
|   | 0.11 – 0.111 < X < 0.11 + 0.111 | 99.73 |

这些信息对投资者非常有用，因为它使他们能够在通用汽车和福特之间进行风险比较。在这种情况下，两家公司的投资回报率标准差相同，意味着各自的风险相同。因此，通用汽车更可取，因为它在相同的风险水平下提供了更高的回报。

#### 22.2.2 财务风险

财务杠杆是指通过使用债务融资来放大利润或亏损。财务风险是指无法满足债务融资固定现金流要求的风险，这可能导致破产。因此，财务风险与财务杠杆有关。财务杠杆的大小取决于公司资本结构中所使用的短期和长期债务的金额。衡量财务风险的方法之一是通过公司的债务/权益比率。

经营风险和财务风险并非在时间上保持不变。两者都会受到经济周期波动或联邦政府财政政策与美联储货币政策变化的影响。因此，在评估特定情况的风险时，经济信息对财务管理者来说是相关的。

#### 22.2.3 总风险

总风险是指经营风险和财务风险的综合影响，如图 22.1 所示。总风险定义为

```
总风险 = 经营风险 + 财务风险
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_564_0.png)

对于跨国公司或拥有国际投资的公司而言，经营风险可能具有国际维度。汇率波动、政府稳定性和市场分割是国际风险的组成部分。汇率风险涉及公司母国与其投资所在外国之间的外汇汇率。汇率是以本国货币单位表示的外币价格。汇率的变化将导致以本国货币计价的外国商品价格发生变化，同时也将导致以外币计价的本国商品价格按比例变化。

例如，2007 年 9 月 24 日，美元与人民币的汇率为 0.1331 美元兑 1 人民币。假设 2007 年 9 月 25 日，人民币贬值 10%，使得 0.1198 美元等于 1 人民币。对于美国消费者来说，在中国售价 1000 人民币的商品在 9 月 24 日的成本是 133.1 美元。在 9 月 25 日，同一件商品的成本将是 119.8 美元。因此，美国将从中国进口更多商品，因为人民币贬值使得中国出口商品更便宜。对于中国消费者来说，一件价值 133.1 美元的商品在 9 月 24 日的成本是 1000 人民币，在 9 月 25 日的成本将是 1110 人民币。这种由人民币贬值引起的价格上涨，将导致对美国进口商品的需求减少。因此，人民币升值将产生相反的影响，即增加对进口商品的需求。显然，在国外有业务往来的公司必须意识到外汇波动。在外国赚取的利润，可能因美元的突然升值而轻易转变为亏损。

第二种国际业务风险是政治风险，它涉及一个国家的政治环境和状况。例如，一个政府不稳定的国家可能因为商界缺乏信心而经历利率的剧烈波动。或者，政府有可能征用厂房设备或废除合同。这些都是公司在进行国际业务时必须纳入其风险分析的政治风险。此类风险也包含在总风险的经营风险组成部分中。

### 22.3 投资组合分析与应用

投资组合是资产或投资的任何组合。投资组合分析用于确定任何资产组合的收益和风险特征。正如马克维茨（1959）首次描述的那样，投资组合分析涉及识别特定的统计特征，使管理者或投资者能够通过分散化系统性地降低风险；即，在投资组合中持有不止一种资产。

#### 22.3.1 投资组合的预期收益率

投资组合的收益率就是组合中各证券收益率的加权平均值。这是一种线性关系。例如，假设投资组合的 40% 投资于证券 a，30% 分别投资于证券 b 和 c。如果证券 a、b、c 的预期收益率分别为 10%、5% 和 12%，那么该投资组合的预期收益率为

```
\begin{aligned}
\bar{R}_p &= W_a\bar{R}_a + W_b\bar{R}_b + W_c\bar{R}_c \n&= (0.4)(0.1) + (0.3)(0.05) + (0.3)(0.12) \n&= 0.091
\end{aligned}
```

其中，Wa、Wb 和 Wc 分别是投资于证券 a、b 和 c 的投资组合比例。这些权重的总和为 1。\(\bar{R}_a\)、\(\bar{R}_b\) 和 \(\bar{R}_c\) 分别代表证券 a、b 和 c 的预期收益率。\(\bar{R}_p\) 代表投资组合的预期收益率，即证券预期收益率的加权平均值。通常，一个 n 资产投资组合的预期收益率由公式 22.4 定义：

```
\bar{R}_p = \sum_{i=1}^{n} W_i\bar{R}_i \quad \left( \text{其中 } \sum_{i=1}^{n} W_i = 1 \right) \qquad (22.4)
```

其中 \(W_i\) 为个人投资于证券 \(i\) 的比例，\(\bar{R}_i\) 为证券 \(i\) 的预期收益率。

如果投资者选择不将全部资产组合投资于金融资产，则其中一项资产将是现金。因此，个人投资者必须将其全部金融财富以某种形式持有盈利性资产和现金。

##### 22.3.1.1 投资组合的方差与标准差

投资组合的风险通过其标准差或方差来衡量。标准差是方差的平方根。要计算投资组合的标准差，我们应首先确定投资组合中证券之间的协方差。两种证券之间的协方差定义如下：

$$COV(W_1 R_1, W_2 R_2) = \frac{1}{N} \sum_{t=1}^{N} (W_1 R_{1t} - W_1 \bar{R}_1)(W_2 R_{2t} - W_2 \bar{R}_2) = \frac{W_1 W_2}{N} \sum_{t=1}^{N} (R_{1t} - \bar{R}_1)(R_{2t} - \bar{R}_2) = W_1 W_2 COV(R_1, R_2)$$

其中 \(R_{1t}\) 是第一种证券在 \(t\) 期的收益率，\(R_{2t}\) 是第二种证券在 \(t\) 期的收益率。\(\bar{R}_1\) 和 \(\bar{R}_2\) 是证券的平均收益率，而 \(COV(R_1, R_2)\) 表示 \(R_1\) 和 \(R_2\) 之间的协方差。

$$\sigma_p^2 = VAR(W_1 R_{1t} + W_2 R_{2t}) = \frac{1}{N} \sum_{t=1}^{N} [(W_1 R_{1t} + W_2 R_{2t}) - (W_1 \bar{R}_1 + W_2 \bar{R}_2)]^2 = W_1^2 \sigma_1^2 + W_2^2 \sigma_2^2 + 2 W_1 W_2 COV(R_1, R_2)$$

既然我们已经展示了如何求投资组合的协方差和方差，接下来我们讨论投资组合收益率的标准差，其确定方式如下：

$$\sigma_p = \sqrt{\frac{1}{N} \sum_{t=1}^{N} (R_{pt} - \bar{R}_p)^2}$$

其中 \(\sigma_p\) 是投资组合收益率的标准差，\(R_{pt}\) 是投资组合在 \(t\) 期的收益率，\(\bar{R}_p\) 是投资组合的平均收益率。图22.2展示了两个具有相同预期收益但风险程度不同的投资组合的两种可能分布。投资组合B的波动性大于投资组合A。因此，投资者认为投资组合B比投资组合A风险更高。所以，投资组合A比投资组合B更具吸引力，因为它在相同预期收益下提供更低的风险。

### 图22.2 两个投资组合收益的概率分布

![](img/3d43132fc434376ae4bad2f2bc63ca59_566_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_567_0.png)

#### 22.3.2 两资产情况

为了阐述投资组合风险分散的基本原理，我们考虑两资产情况。根据公式22.6和22.7，我们定义 \(\sigma_p\) 如下：

\(\sigma_p = \left[ W_1^2 \text{VAR}(R_1) + W_2^2 \text{VAR}(R_2) + 2W_1 W_2 \text{COV}(R_1, R_2) \right]^{\frac{1}{2}}\) (22.8)

其中 \(W_1 + W_2 = 1\)。协方差项可以用 \(R_1\) 和 \(R_2\) 之间的相关系数以及 \(R_1\) 和 \(R_2\) 各自的标准差来表示：

\(\text{COV}(R_1, R_2) = \rho_{12} \sigma_1 \sigma_2\) (22.9)

相关系数衡量时间序列运动的相似程度。\(\rho_{ij}\) 的定义范围是+1到-1。图22.3描绘了 \(\rho_{ij}\) 的各种取值。当 \(\rho_{ij} = 1\) 时，两个序列的收益率随时间波动完全相同；当 \(\rho_{ij} = 0\) 时，收益率不相关；当 \(\rho_{ij} = -1\) 时，波动方向相反。

公式22.7是一个二次方程，存在某个 \(W_1\) 值能使 \(\sigma_p\) 最小化。为求得该值，我们对公式22.8关于 \(W_1\) 求导，并令该导数等于0来解出 \(W_1\)：

\(W_1 = \frac{\sigma_2 (\sigma_2 - \rho_{12} \sigma_1)}{\sigma_1^2 + \sigma_2^2 - 2 \rho_{12} \sigma_1 \sigma_2}\) (22.10)

公式22.10可用于估计证券1的最优权重。根据约束条件 \(W_1 + W_2 = 1\)，也可以估计证券2的最优权重。根据估计的 \(W_1\) 和 \(W_2\)，我们可以估计两证券最小方差组合的 \(\bar{R}_p\) 和 \(\sigma_p\)。

¹ 在附录22B中，我们展示了如何获得两证券组合的最优权重。此外，附录22C讨论了如何使用夏普绩效衡量方法来推导最优投资组合权重。

#### 22.3.3 N资产情况

包含 \(N\) 证券的投资组合的公式22.8的扩展形式为：

$$\sigma_{p}=\sqrt{\sum_{i=1}^{n}W_{i}^{2}\sigma_{i}^{2}+\sum_{j=1}^{n}\sum_{i=1}^{n}W_{i}W_{j}\rho_{ij}\sigma_{i}\sigma_{j}} \quad i \neq j$$

其中 \(W_i\) 和 \(W_j\) 是投资者分配给证券 \(i\) 和 \(j\) 的投资比例。\(\rho_{ij}\) 是 \(i\) 和 \(j\) 之间的相关系数，\(n\) 是投资组合中包含的证券数量。

由于公式22.11包含 \(n\) 种证券，因此有 \(n\) 个方差项（即 \(W_i^2 \sigma_i^2\)）和 \((n^2 - n)\) 个协方差项（即 \(W_i W_j \rho_{ij} \sigma_i \sigma_j\)）。如果 \(n = 20\)，公式22.11将有20个方差项和380个协方差项。

使用矩阵符号，我们可以将这些项表示如下：

$$\begin{bmatrix} W_{1}^{2}\sigma_{1}^{2} & \cdots & \cdots & W_{1}W_{20}\sigma_{1,20} \\ \vdots & W_{2}^{2}\sigma_{2}^{2} & \vdots & \vdots \\ \vdots & \vdots & \ddots & \vdots \\ W_{20}W_{1}\sigma_{20,1} & \cdots & \cdots & W_{20}^{2}\sigma_{20}^{2} \end{bmatrix}$$

这是一个用于投资组合分析的方差-协方差矩阵。

#### 22.3.4 有效投资组合

根据均值-方差框架的定义，如果满足以下条件，则证券或投资组合是有效的：
1. 没有其他投资组合在相同风险下具有更高的预期收益。
2. 没有其他投资组合在相同预期收益下具有更低的风险。

这两条规则被称为*占优原则*，我们将在本章后面详细讨论。

这意味着，给定两个投资A和B，如果
$$E(A) > E(B) \text{ 且 } \text{var}(A) = \text{var}(B)$$
或
$$E(A) = E(B) \text{ 且 } \text{var}(A) < \text{var}(B).$$
则A优于B。

其中 \(E(A)\) 和 \(E(B)\) 分别是投资A和B的预期收益，\(\text{var}(A)\) 和 \(\text{var}(B)\) 是它们各自的方差或风险。投资的平均收益和标准差可以计算并绘制在均值-标准差图上，如图22.4所示。

曲线EF下方的所有点代表可能的投资组合组合。EF上方的所有点代表不存在的风险和收益组合。点D代表预期收益为 \(R_D\)、风险为 \(\sigma_D\) 的投资组合。因此，点B代表一个无法通过任何现有投资机会组合获得的风险和收益组合。

EF曲线也被称为有效前沿，因为该曲线下方的所有点都被曲线上某个点所占优。有效前沿定义为在每个给定风险水平下具有最大收益或在每个收益水平下具有最小风险的投资组合集合。假设一家公司愿意承担最大风险 \(\sigma_D\)。它可以通过投资组合D获得 \(R_D\) 的收益，或者移动到前沿上的点C，在相同风险水平下获得更高的收益 \(R_C\)。因此，投资组合C优于投资组合D，因为它优于投资组合D。

类似地，可以从风险角度论证。如果公司希望实现 \(R_A\) 的收益，它会选择投资组合A而不是D，因为A在相同收益水平下风险或标准差更低：\(\sigma_A < \sigma_D\)。因此，点D不是有效的，而点 \(A\) 和 \(C\) 是有效的。遵循这些论证的决策者因此会选择前沿上的任何点优于任何内部点。

### 图22.4 投资组合分析中的有效前沿

![](img/3d43132fc434376ae4bad2f2bc63ca59_569_0.png)

有效前沿的弯曲程度取决于两种资产之间的相关性。如果资产之间的相关性等于+1，则组合位于直线上。相关系数越低，有效前沿越弯曲。

**示例 22.1** 为展示本节讨论的投资组合概念和方法如何在实际分析中使用，我们评估了强生公司（JNJ）和国际商业机器公司（IBM）在2010年1月至2018年12月期间的月度收益率。

这两家公司的基本统计估计值是月平均收益率和方差-协方差矩阵。IBM的月平均收益率为-0.0011439，JNJ为-0.008967。方差和协方差列于表22.2。根据公式22.10，我们有

$$W_{IBM} = \frac{\sigma_{JNJ}^2 - COV(R_{IBM}, R_{JNJ})}{\sigma_{IBM}^2 + \sigma_{JNJ}^2 - COV(R_{IBM}, R_{JNJ})} = \frac{0.0016 - 0.0006}{0.0030 + 0.0016 - 0.0006} = 0.2512$$

$$W_{JNJ} = 1 - 0.2512 = 0.7488$$

使用权重估计值和公式22.5及22.8，

$$E(R_P) = -0.007002$$

$$\sigma_P^2 = 0.000226$$

$$\rho_{1,2} = 0.2746$$

当 \(\rho_{12}\) 小于1时，两种证券的组合导致的总体风险小于其加权风险之和。这就是分散化效应。当 \(\rho_{12}\) 等于1时，两种证券的组合完全没有分散化效应。

**表22.2 方差-协方差矩阵**

|      | IBM        | JNJ        |
|------|------------|------------|
| IBM  | 0.00298732 |            |
| JNJ  | 0.00060082 | 0.00160289 |

表 22.3 平均收益率与方差-协方差矩阵

| | 平均收益率 | |
| :--- | :--- | :--- |
| | IBM | JNJ |
| | −0.0011439 | −0.008967 |

| 方差-协方差矩阵 | | |
| :--- | :--- | :--- |
| | IBM | JNJ |
| IBM | 0.00298732 | |
| JNJ | 0.00060082 | 0.00160289 |

| 无风险收益率 | |
| :--- | :--- |
| 0.00266667 | |

对于相关系数 $\rho_{12} = 0.2746$，我们看到，与单独持有每种证券相比，一个结合了 JNJ 和 IBM 的投资组合显示出更大的分散化效应和风险的大幅降低。
根据证券之间的相关系数，只要证券不是正相关，以收益率标准差衡量的投资组合风险将小于单个证券风险（标准差）的加权平均值。用符号表示为，

$$\sigma_P < W_1\sigma_1 + W_2\sigma_2 \text{ if } \rho_{12} \neq 1$$

这总是成立的，并且代表了投资者和管理者在做出财务决策时必须牢记的一个重要事实。

## 使用 Excel 求解示例 22.1

根据月度收益率，我们在 Excel 中计算两家公司的月平均收益率以及两个收益率序列的方差-协方差矩阵，如表 22.3 所示。请注意，这里我们假设年无风险利率为 3.2%，因此月无风险收益率为 0.00266667。
要获得方差-协方差矩阵，我们可以使用 Excel 中的内置函数。转到“数据”选项卡，然后单击“数据分析”。（见下文。）

![](img/3d43132fc434376ae4bad2f2bc63ca59_570_0.png)

然后选择“协方差”选项，如下所示。

![](img/3d43132fc434376ae4bad2f2bc63ca59_570_1.png)

对于输入，选择收益率列。即我们为 IBM 和 JNJ 准备的两列月度收益率。然后对于输出区域，您可以选择工作表中希望显示输出矩阵的任意单元格。

![](img/3d43132fc434376ae4bad2f2bc63ca59_571_0.png)

一旦我们获得了方差和协方差，我们就可以根据方差最小化原则计算每只股票的最优权重（见下图。）从该表中，我们发现强生公司（W_A）的最优权重为 0.748815，那么另一只股票的权重就是 1 减去股票 A 的权重。

#### 22.3.5 分散化的公司应用

分散化的影响不一定局限于证券分析和投资组合管理，也可能在公司决策层面有更广泛的应用。管理者经常以分散化效应为由证明从事多产品线的合理性。他们不“把所有鸡蛋放在一个篮子里”，而是将投资风险分散到许多服务或产品线上，以期降低整体风险并最大化回报。这种分散化在其他类型的公司决策中达到何种程度，取决于决策者对风险和回报的偏好。总体目标是减少净收入的业务风险波动。这种类型的公司分散化也可以扩展到跨国层面。例如，通用汽车公司在世界各地都有海外分部，都生产相同的产品——汽车和汽车零部件。由于通用汽车是一家跨国公司，它可以利用不同汇率以及政治和经济环境的分散化效应，因为每个海外分部彼此之间并非完全正相关。公司层面的分散化策略受到了批评，因为股东可以在自己的投资组合中实现分散化，这使得公司分散化变得多余。有代理理论认为，公司分散化实际上是股东和债券持有人之间的一种风险分担形式，其中债券持有人由于公司分散化而持有风险较低的固定收益证券，而股东则遭受其股权价值的损失。最后，还有与期权相关的风险/回报交易，涉及并购和剥离。

### 22.4 商业贷款利率的确定

在本节中，我们将解释估算金融机构向企业提供的贷款利率，或企业认为合理的借款利率的过程。银行的贷款官员和公司的财务分析师需要考虑公司的业务、财务和总风险，以公平分析公司的借款成本或银行向公司贷款时应收取的利率。贷款利率部分基于无风险利率。因此，我们必须预测繁荣、正常和衰退经济下的无风险利率（R_f）。贷款利率的第二个组成部分是风险溢价（R_p），它通过考察三种经济条件下息税前利润（EBIT）的变化来为每家公司单独计算。EBIT 是贷款人衡量潜在借款人偿还借款能力的一个指标。

表 22.4 输入信息

| 经济状况 | R_t | (A) 概率 | (B) EBIT | (C) 概率 | (D) R_p |
|-------------------|-----|-----------------|----------|-----------------|--------|
| 繁荣              | 10% | 0.25            | $2.5 m   | 0.40            | 2%     |
|                   |     |                 | 1.5      | 0.30            | 3      |
|                   |     |                 | 0.5      | 0.30            | 5      |
| 正常            | 9   | 0.50            | $2.5 m   | 0.40            | 2      |
|                   |     |                 | 1.5      | 0.30            | 3      |
|                   |     |                 | 0.5      | 0.30            | 5      |
| 衰退              | 8   | 0.25            | $2.5 m   | 0.40            | 2      |
|                   |     |                 | 1.5      | 0.30            | 3      |
|                   |     |                 | 0.5      | 0.30            | 5      |

表 22.5 计算表

| 经济状况 | (A) R_t | (B) 概率 | (C) R_p | (D) 概率 | (B X D) 发生概率 | (A + C) 贷款利率 |
|--------------------|---------|-----------------|---------|-----------------|-----------------------------------|----------------------|
| 繁荣               | 10%     | 0.25            | 2%      | 0.40            | 0.100                             | 12%                  |
|                    |         |                 | 3       | 0.30            | 0.075                             | 13                   |
|                    |         |                 | 5       | 0.30            | 0.075                             | 15                   |
| 正常             | 9       | 0.50            | 2       | 0.40            | 0.200                             | 11                   |
|                    |         |                 | 3       | 0.30            | 0.150                             | 12                   |
|                    |         |                 | 5       | 0.30            | 0.150                             | 14                   |
| 衰退               | 8       | 0.25            | 2       | 0.40            | 0.100                             | 10                   |
|                    |         |                 | 3       | 0.30            | 0.075                             | 11                   |
|                    |         |                 | 5       | 0.30            | 0.075                             | 13                   |
|                    |         |                 |         |                 | 1.000                             |                      |

表 22.4 和 22.5 提供了分析所需的信息。在表 22.4 中，B 列列出了与整个经济的经济状况相关的概率，D 列列出了公司不同水平 EBIT 的概率。

对于三种经济状况，有九种可能的贷款利率。这些利率在三种经济状况下的概率在表 22.5 中进行了详细说明。

这些表格显示，在繁荣时期，无风险利率为 10%，但风险溢价可以取不同的值。风险溢价为 2% 的概率是 40%，为 3% 的概率是 30%，为 5% 的概率是 30%。通过将两个概率 Rf 和 Rp 相乘，我们得到联合发生概率。因此，有 10% 的概率获得 13% 或 15% 的利率。这个过程也适用于正常和衰退状况。

对于表 22.5 中设定的问题，加权平均贷款利率为

$$\bar{R} = (0.100)(12\%) + (0.75)(13) + (0.075)15 + (0.200)11 + (0.150)(12) + (0.150)(14) + (0.100)10 + (0.074)(13\%) = 12.2\%$$

标准差为

$$\sigma = \left[ (0.100)(12 - 12.2)^2 + (0.075)(13 - 12.2)^2 + (0.075)(15 - 12)^2 + (0.200)(11 - 12.2)^2 + (0.150)(12 - 12.2)^2 + (0.150)(14 - 12.2)^2 + (0.100)(10 - 12.2)^2 + (0.075)(11 - 12.2)^2 + (0.075)(13 - 12.2)^2 \right]^{0.5} = (0.004 + 0.048 + 0.588 + 0.288 + 0.006 + 0.436 + 0.484 + 0.108 + 0.048)^{0.5} = 1.42\%$$

如果贷款利率分布是正态的（如附录 22A 所讨论）。给定这种分布的均值和标准差，在图 22.5 中我们看到，正态分布的 68.3% 的观测值落在均值的 1 个标准差范围内，95.4% 落在 2 个标准差范围内，99.7% 落在 3 个标准差范围内。根据估计贷款利率的均值和标准差，我们在图 22.5 中描绘了预期贷款利率及其标准差。图 22.5 中的百分比，连同均值和标准差，阐明了正态分布。平均贷款利率服从正态分布，均值为 12.2%，标准差为 ±1.43%。这意味着几乎所有的利率（99.7%）都位于 7.91% 到 16.49% 的范围内。我们还知道 68.3% 的利率位于 10.77% 到 13.63% 的范围内。这个例子基于用于确定必要回报率的预期值。从金融理论的角度来看，均衡模型，如资本资产定价模型（CAPM）和期权定价模型（OPM），在确定必要回报率方面更为优越。

### 22.5 优势原则与绩效评估

优势原则可用于理解风险/回报的权衡。在做财务决策时，我们处理的是二维分析——风险和回报。优势原则允许我们固定一个变量，同时根据另一个变量进行比较。然而，在某些情况下，这可能还不够。当同时处理不同水平的风险和回报时，我们需要使用绩效评估的方法。与有效前沿分析一样，我们必须假设投资者偏好回报并厌恶风险。例如，如图 22.6 所示，如果愿意承担与 σ_A 相关的风险，投资者可以通过投资组合 A（μ_A）获得比投资组合 B（μ_B）更高的预期回报。因此，A 优于 B，并且会是首选。类似地，如果对回报 μ_B 感到满意，投资者会选择投资组合 B 而不是 C，因为与 B 相关的风险较小：σ_B < σ_C。点 B 和 C 由于具有共同的回报 R_B = R_C，因此可以直接比较。那么投资组合 D 呢？它的风险与回报与图中的其他投资组合，尤其是 B 相比如何？投资组合 D 无法使用优势原则直接比较，这是一个基本的局限性：没有共同风险或回报因素的投资组合无法直接比较。这个问题可以通过一种称为随机优势的技术来解决，这是高级公司金融或投资课程中涵盖的主题。随机优势允许联合考虑均值和方差。² 比较投资组合 A 和 D 的简化方法是使用绩效度量。基本上，有三种投资组合绩效度量：夏普、特雷诺和詹森方法。这里，我们详细说明夏普度量，它是三者中最基本的。使用这种方法，我们可以如下比较投资组合 *B* 和 *D* 的相对风险-回报权衡绩效：

$$SP^D = \frac{\overline{R}_D - R_f}{\sigma_D}$$
$$SP^B = \frac{\overline{R}_B - R_f}{\sigma_B}$$

其中 $SP^D$ 和 $SP^B$ = 夏普绩效指标；$\overline{R}_D$ 和 $\overline{R}_B$ = 各自投资组合的平均回报；$R_f$ = 平均无风险利率；$\sigma_D$ 和 $\sigma_B$ = 各自投资组合回报的各自标准差。

因为分子是平均回报减去无风险利率，它代表每个投资组合的平均风险溢价。用每个投资组合的总风险除以风险溢价，就得到了每个投资组合的单位风险单位回报（溢价）的度量。因此，夏普绩效指标方程可以在给定风险和回报的情况下，对任何投资组合进行直接比较。

### 图 22.6 优势原则

![图 22.6](img/3d43132fc434376ae4bad2f2bc63ca59_574_0.png)

**示例 22.3** 一家保险公司正在考虑两个投资基金。根据过去的业绩，他们计算了两个基金的平均回报和方差，如表 22.6 所列。国库券利率为 9.5%，该公司将其用作无风险利率的度量。

利用此信息，计算夏普绩效指标如下：

$$SP_S = \frac{0.18 - 0.095}{0.2} = 0.425$$
$$SP_J = \frac{0.16 - 0.095}{0.15} = 0.433$$

从这些计算中，我们看到琼斯基金的表现会稍好一些，因此将是两项投资中更好的选择。

| | 史密斯基金 | 琼斯基金 |
|---|---|---|
| 平均回报 ($\overline{R}$) | 18% | 16% |
| 标准差 ($\sigma$) | 20% | 15% |
| 无风险利率 = $R_f$ = 9.5% | | |

在附录 22D 中，我们使用强生、IBM、苹果、可口可乐、卡特彼勒和标准普尔 500 指数从 2016 年 1 月 1 日到 2021 年 3 月 1 日的月度数据，来计算这五家公司和标准普尔 500 指数的夏普绩效指标。此外，还计算了两种证券组合的最优权重。在下一章中，我们将使用这组数据来展示如何演示三种证券组合的最优权重。

### 22.6 总结

在本章中，我们定义了风险和风险衡量的基本概念。基于风险与回报的关系，我们阐述了有效投资组合的概念及其实施，以及优势原则和绩效度量。利率和市场回报率被用作度量标准，以展示商业贷款利率和市场风险溢价是如何计算的。根据格雷厄姆和哈维（2001）的一项调查论文，我们在本章中讨论了管理层在评估新的投资机会时，评估的是公司风险而非项目风险。此外，公司在发行债务时关注财务灵活性和信用评级，在发行股票时关注每股收益稀释和近期的股价上涨。

### 附录 22A：正态分布

在本章中，我们引入了这样一种思想：即通过将未来公司资产回报视为随机变量而非固定数值，来思考其中涉及的不确定性。具体来说，我们简要讨论了为此目的使用正态分布的可能性。正态分布通常由其概率密度函数描述。如果随机变量 $X$ 遵循这样的分布函数，其概率密度函数为

$$f_X(x) = \frac{1}{\sigma \sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$

其中 $\mu$ 是 $X$ 的均值或期望值，$\sigma^2$ 是其方差。这里，$\pi = 3.14158$ 和 $e = 2.71828\ldots$ 是物理常数。

图 22.7 显示了此概率密度函数的图形，呈现出以均值为中心的特征性“钟形”。概率密度函数的构建方式使得曲线下的面积，即在随机变量两个可能值之间的区域，衡量了随机变量落在相应范围内的概率，如图 22.7 所示。

正态分布的均值决定了分布的中心，但不影响其离散度。因此，具有相同方差但不同均值的两个正态分布的随机变量将具有相同的概率密度函数，只是其中一个会向另一个的右侧偏移。这在图 22.8 中以图形方式显示。

正态分布的方差决定了围绕均值的展布或离散度，但不影响分布的中心。方差越大，离散度越大。图 22.9 显示了两个具有相同均值但不同方差的正态分布的概率密度函数。

![图 22.7-22.9](img/3d43132fc434376ae4bad2f2bc63ca59_575_0.png)

² 完整的此主题内容可在 Levy 和 Sarnat (1984) 的教材中找到。

**图 22.8** 方差相等的正态随机变量的概率密度函数：均值 $\mu_2$ 大于 $\mu_1$

**图 22.9** 均值相等但方差不同的正态分布概率密度函数

由此可见，方差越大，一个正态分布的随机变量偏离其均值任意固定量的概率就越大。因此，在考虑可能收益率的分布时，我们常将方差与风险联系起来。

事实上，利用书末列出的正态分布表，可以计算一个正态随机变量落在任何指定区间内的概率。为方便起见，我们在表 22.7 中列出了一些有用的数值。该表显示了当 $K/\sigma$ 取特定值时（其中标准差为 $\sigma$），随机变量落在 $\mu - K$ 与 $\mu + K$ 之间的概率 $P$，如图 22.10 中的阴影区域所示。

**表 22.7** 均值为 $\mu$、标准差为 $\sigma$ 的正态随机变量落在 $\mu - K$ 与 $\mu + K$ 之间的概率，$P$

| P | K/$\sigma$ |
|---|---|
| 0.50 | 0.674 |
| 0.60 | 0.842 |
| 0.70 | 1.036 |
| 0.80 | 1.281 |
| 0.90 | 1.645 |
| 0.95 | 1.960 |

**图 22.10** 正态随机变量落在 $\mu-K$ 与 $\mu + K$ 之间的概率（阴影区域）

## **示例 22A-1**

一位投资者对某公司的前景感兴趣。该投资者预计公司明年的资产收益率为 12%，并认为其概率为 50%。如果这种不确定性可以表示为正态分布，求该分布的均值和方差。

均值即预期收益率，因此我们有

$$\mu = 12$$

根据该投资者的说法，实际收益率在 10.5% 至 13.5% 之间的概率为 0.50，因此，用我们的符号表示为

$$K = \frac{13.5 - 10.5}{2} = 1.5$$

查表 22.7，可得

$$\frac{K}{\sigma} = 0.674$$

因此

$$\sigma = \frac{K}{0.674} = \frac{1.5}{0.674} = 2.2255$$

最后，方差是标准差的平方，因此

$$\sigma^2 = (2.2255)^2 = 4.95$$

这一点如图 22.11 所示。

**图 22.11** 对于均值为 12、标准差为 4.95 的正态随机变量，其值在 10.5 到 13.5 之间的概率为 0.5

您可能希望扩展这些计算，以证明方差确实为衡量不确定性提供了有用的度量。假设我们的投资者对未来的前景不那么确定。这可以反映在以下两种方式之一：

-   A. 投资者可能认为明年资产收益率在 10.5% 到 13.5% 之间的概率为 70%。
-   B. 投资者可能认为明年资产收益率在 11% 到 13% 之间的概率为 50%。

留给读者验证的是，在这两种情况下，假设正态分布，这种不确定性将由一个均值为 12、方差小于 4.95 的分布来描述。

正态分布的一个重要性质是，正态随机变量的任何线性函数也具有正态分布。具体来说，假设随机变量 $X$ 服从均值为 $\mu$、方差为 $\sigma^2$ 的正态分布，并定义随机变量 $Y$ 为

$$Y = c + dX$$

其中 $c$ 和 $d$ 是任意常数。可以证明，$Y$ 服从均值为 $(c + d\mu)$、方差为 $d^2\sigma^2$ 的正态分布。

### 附录 22B：推导最优权重的最小方差法

如果有一个包含两种证券的投资组合，其方差可以定义为

$$\sigma_p^2 = w_1^2\sigma_1^2 + w_2^2\sigma_2^2 + 2w_1w_2Cov(r_1, r_2) \quad (22.12)$$

其中 $w_1$ 和 $w_2$ 分别是证券 1 和证券 2 的权重。
$\sigma_1^2$ 和 $\sigma_2^2$ 分别是证券 1 和证券 2 的方差。
问题是选择最优的 $w_1$ 以最小化投资组合方差 $\sigma_p^2$

$$\min_{w_1} \sigma_p^2 \quad (22.13)$$

我们可以通过对 $\sigma_p^2$ 关于 $w_1$ 求导，并令导数等于零来解决这个最小化问题，即，我们希望求解

$$\frac{\partial \sigma_p^2}{\partial w_1} = 0 \quad (22.14)$$

由于 $w_1 + w_2 = 1$ 或 $w_2 = 1 - w_1$。
因此，方差 $\sigma_p^2$ 可以重写为

$$\sigma_p^2 = w_1^2\sigma_1^2 + (1 - w_1)^2\sigma_2^2 + 2w_1(1 - w_1)Cov(r_1, r_2)$$
$$= w_1^2\sigma_1^2 + \sigma_2^2 - 2w_1\sigma_2^2 + w_1^2\sigma_2^2 + 2w_1Cov(r_1, r_2) - 2w_1^2Cov(r_1, r_2)$$

现在，方程 (E3) 的一阶条件可以写为

$$2w_1\sigma_1^2 - 2\sigma_2^2 + 2w_1\sigma_2^2 + 2Cov(r_1, r_2) - 4w_1Cov(r_1, r_2) = 0$$

整理上述方程

$$w_1\sigma_1^2 + w_1\sigma_2^2 - 2w_1Cov(r_1, r_2) = \sigma_2^2 - Cov(r_1, r_2)$$
$$[\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)]w_1 = \sigma_2^2 - Cov(r_1, r_2)$$

最后，我们得到

$$w_1 = \frac{\sigma_2^2 - Cov(r_1, r_2)}{\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)}$$

### 附录 22C：夏普绩效法推导最优权重

在附录 22B 中，我们使用最小方差法推导了最优投资组合权重。在这种情况下，我们假设投资者只关注风险而不考虑收益。如果投资者同时关注收益和风险，那么可以使用夏普绩效度量法来推导最优权重，这将在本附录中讨论。

包含两种证券的最优风险投资组合权重可通过求解以下最大化问题得到：

$$Max_{w_1} S_p = \frac{E(r_p) - r_f}{\sigma_p}$$

其中 $E(r_p)$ = 投资组合 P 的预期收益率。
$r_f$ = 无风险收益率。
$S_p$ = 夏普绩效度量。
$\sigma_p$ 定义同附录 22B 的方程 (22.12)。

我们可以通过对 $S_p$ 关于 $w_1$ 求导，并令导数等于零来解决这个最大化问题，即，我们希望求解

$$\frac{\partial S_p}{\partial w_1} = 0 \qquad\qquad\qquad\qquad\qquad\qquad(22.15)$$

对于两种证券的情况，我们知道

$$E(r_p) = w_1E(r_1) + w_2E(r_2) \qquad\qquad\qquad\qquad\qquad(22.16)$$

$$\sigma_p = [w_1^2\sigma_1^2 + w_2^2\sigma_2^2 + 2w_1w_2Cov(r_1, r_2)]^{1/2} \qquad\qquad(22.17)$$

$$w_1 + w_2 = 1 \qquad\qquad\qquad\qquad\qquad\qquad(22.18)$$

由上述方程 (22.16), (22.17) 和 (22.18)，我们可以将 $E(r_p) - r_f$ 和 $\sigma_p$ 重写为

$$E(r_p) - r_f = w_1E(r_1) + w_2E(r_2) - r_f = w_1E(r_1) + (1 - w_1)E(r_2) - r_f \equiv f(w_1) \quad(22.19)$$

$$\sigma_p = [w_1^2\sigma_1^2 + (1 - w_1)^2\sigma_2^2 + 2w_1(1 - w_1)Cov(r_1, r_2)]^{1/2} \equiv g(w_1) \quad(22.20)$$

方程 (22.15) 变为

$$\frac{\partial S_p}{\partial w_1} = \frac{\partial \frac{f(w_1)}{g(w_1)}}{\partial w_1} = \frac{f'(w_1)g(w_1) - f(w_1)g'(w_1)}{[g(w_1)]^2} = 0 \qquad(22.21)$$

其中

$$f'(w_1) = \frac{\partial f(w_1)}{\partial w_1} = E(r_1) - E(r_2) \qquad\qquad\qquad\qquad(22.22)$$

$$g'(w_1) = \frac{\partial g(w_1)}{\partial w_1} = \frac{1}{2} \times [w_1^2\sigma_1^2 + (1 - w_1)^2\sigma_2^2 + 2w_1(1 - w_1)Cov(r_1, r_2)]^{\frac{1}{2}-1} \times [2w_1\sigma_1^2 + 2(1 - w_1)(-1)\sigma_2^2 + 2(1 - w_1)Cov(r_1, r_2) + 2w_1(-1)Cov(r_1, r_2)]$$
$$= \frac{1}{g(w_1)} \times [w_1\sigma_1^2 - (1 - w_1)\sigma_2^2 + (1 - w_1)Cov(r_1, r_2) - w_1Cov(r_1, r_2)]$$
$$= \frac{w_1\sigma_1^2 + w_1\sigma_2^2 - \sigma_2^2 + Cov(r_1, r_2) - 2w_1Cov(r_1, r_2)}{g(w_1)} \quad(22.23)$$

由方程 (22.21)，
$f'(w_1)g(w_1) - f(w_1)g'(w_1) = 0$，或

$$f'(w_1)g(w_1) = f(w_1)g'(w_1) \quad(22.24)$$

现在，将 $f(w_1)$, $g(w_1)$, $f'(w_1)$, 和 $g'(w_1)$ [方程 (22.19), (22.20), (22.22), 和 (22.23)] 代入方程 (22.24)，我们得到

$$[E(r_1) - E(r_2)] \times g(w_1) = [w_1E(r_1) + (1 - w_1)E(r_2) - r_f] \times \frac{w_1\sigma_1^2 + w_1\sigma_2^2 - \sigma_2^2 + Cov(r_1, r_2) - 2w_1Cov(r_1, r_2)}{g(w_1)}$$

两边同乘以 $g(w_1)$，我们得到

$$[E(r_1) - E(r_2)] \times [w_1^2\sigma_1^2 + (1 - w_1)^2\sigma_2^2 + 2w_1(1 - w_1)Cov(r_1, r_2)]$$
$$= [w_1E(r_1) + (1 - w_1)E(r_2) - r_f] \times [w_1\sigma_1^2 + w_1\sigma_2^2 - \sigma_2^2 + Cov(r_1, r_2) - 2w_1Cov(r_1, r_2)]$$
(22.25)

整理方程 (22.25) 两边的所有项，即，

# 方程 (22.25) 的左边：

$$[E(r_1) - E(r_2)] \times [w_1^2\sigma_1^2 + (1 - w_1)^2\sigma_2^2 + 2w_1(1 - w_1)Cov(r_1, r_2)]$$
$$= [E(r_1) - E(r_2)] \times [w_1^2\sigma_1^2 + \sigma_2^2 - 2w_1\sigma_2^2 + w_1^2\sigma_2^2 + 2w_1Cov(r_1, r_2) - 2w_1^2Cov(r_1, r_2)]$$
$$= [E(r_1) - E(r_2)] \times \{w_1^2[\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)] + 2w_1[Cov(r_1, r_2) - \sigma_2^2] + \sigma_2^2\}$$
$$= [E(r_1) - E(r_2)] \times \{w_1^2[\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)]\}$$
$$+ [E(r_1) - E(r_2)] \times \{2w_1[Cov(r_1, r_2) - \sigma_2^2]\}$$
$$+ [E(r_1) - E(r_2)] \times \sigma_2^2$$
$$= [E(r_1) - E(r_2)] \times [\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)]w_1^2$$
$$+ 2[E(r_1) - E(r_2)] \times [Cov(r_1, r_2) - \sigma_2^2]w_1 + [E(r_1) - E(r_2)] \times \sigma_2^2$$

# 方程 (22.25) 的右边

$$[w_1E(r_1) + (1 - w_1)E(r_2) - r_f] \times [w_1\sigma_1^2 + w_1\sigma_2^2 - \sigma_2^2 + Cov(r_1, r_2) - 2w_1Cov(r_1, r_2)]$$
$$= [w_1E(r_1) + E(r_2) - w_1E(r_2) - r_f] \times [w_1\sigma_1^2 + w_1\sigma_2^2 - 2w_1Cov(r_1, r_2) - \sigma_2^2 + Cov(r_1, r_2)]$$
$$= \{w_1[E(r_1) - E(r_2)] + [E(r_2) - r_f]\} \times \{w_1[\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)] + Cov(r_1, r_2) - \sigma_2^2\}$$
$$= w_1[E(r_1) - E(r_2)] \times w_1[\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)] + w_1[E(r_1) - E(r_2)] \times [Cov(r_1, r_2) - \sigma_2^2]$$
$$+ [E(r_2) - r_f] \times w_1[\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)] + [E(r_2) - r_f] \times [Cov(r_1, r_2) - \sigma_2^2]$$
$$= [E(r_1) - E(r_2)] \times [\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)]w_1^2$$
$$+ [E(r_1) - E(r_2)] \times [Cov(r_1, r_2) - \sigma_2^2]w_1$$
$$+ [E(r_2) - r_f] \times [\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)]w_1$$
$$+ [E(r_2) - r_f] \times [Cov(r_1, r_2) - \sigma_2^2]$$

将 $[E(r_1) - E(r_2)][\sigma_1^2 + \sigma_2^2 - 2Cov(r_1, r_2)]w_1^2$ 和 $[E(r_1) - E(r_2)][Cov(r_1, r_2) - \sigma_2^2]w_1$ 从方程 (22.25) 两边减去，我们得到[E(r₁) - E(r₂)] × [Cov(r₁, r₂) - σ₂²]w₁ + [E(r₁) - E(r₂)] × σ₂² = [E(r₂) - r_f] × [σ₁² + σ₂² - 2Cov(r₁, r₂)]w₁ + [E(r₂) - r_f] × [Cov(r₁, r₂) - σ₂²] (22.27)

从公式 (22.26) 出发，将所有含有 w₁ 的项移到等式一边，其余项移到另一边，我们得到：

[E(r₁) - E(r₂)] × σ₂² - [E(r₂) - r_f] × [Cov(r₁, r₂) - σ₂²] = [E(r₂) - r_f] × [σ₁² + σ₂² - 2Cov(r₁, r₂)]w₁ - [E(r₁) - E(r₂)] × [Cov(r₁, r₂) - σ₂²]w₁ (22.28)

整理公式 (22.27) 以求解 w₁，即：

[E(r₁) - E(r₂) + E(r₂) - r_f] × σ₂² - [E(r₂) - r_f]Cov(r₁, r₂) = {[E(r₂) - r_f]σ₁² + [E(r₂) - r_f]σ₂² - [E(r₂) - r_f][2Cov(r₁, r₂)] - [E(r₁) - E(r₂)]Cov(r₁, r₂) + [E(r₁) - E(r₂)]σ₂²}w₁ = {[E(r₁) - r_f]σ₂² + [E(r₂) - r_f]σ₁² - [E(r₁) - r_f + E(r₂) - r_f]Cov(r₁, r₂)}w₁

最终，我们得到证券1的最优权重为：

w₁ = \frac{[E(r₁) - r_f]σ₂² - [E(r₂) - r_f]Cov(r₁, r₂)}{[E(r₁) - r_f]σ₂² + [E(r₂) - r_f]σ₁² - [E(r₁) - r_f + E(r₂) - r_f]Cov(r₁, r₂)}

在本附录中，我们讨论了夏普绩效衡量法在两种证券情形下的应用。此类方法可以扩展至 n 种证券的情形。Chiou 等人 (2008) 曾使用此方法研究国际分散化是否对投资者有益。此外，Lee 等人 (2013) 也对此方法进行了详细阐述。

## 附录22D：五家公司的贝塔系数、夏普绩效衡量与最优投资组合权重

### 步骤一：

从雅虎财经历史数据中收集强生公司 (JNJ)、IBM、苹果公司 (AAPL)、可口可乐公司 (KO)、卡特彼勒公司 (CAT) 和标准普尔500指数 (GSPC) 的月度调整收盘价。我们的样本期为2016年1月1日至2021年3月1日，共63个月。

### 步骤二：

使用公式计算月度实际收益率：\(\frac{\text{Adj Closed}_{i+1} - \text{Adj Closed}_i}{\text{Adj Closed}_i}\)。

| 日期 | JNJ月收益率 | IBM月收益率 | 苹果月收益率 | 可口可乐月收益率 | 卡特彼勒月收益率 | GSPC月收益率 |
|---|---|---|---|---|---|---|
| 2016/1/1 | 0.0074 | 0.0500 | -0.0067 | 0.0049 | 0.1013 | -0.0041 |
| 2016/2/1 | 0.0359 | 0.1676 | 0.1333 | 0.0756 | 0.1306 | 0.0660 |
| 2016/3/1 | 0.0359 | -0.0364 | -0.1399 | -0.0267 | 0.0154 | 0.0027 |
| 2016/4/1 | 0.0054 | 0.0534 | 0.0653 | -0.0045 | -0.0579 | 0.0153 |
| 2016/5/1 | 0.0841 | -0.0032 | -0.0368 | 0.0164 | 0.0455 | 0.0009 |
| 2016/6/1 | 0.0324 | 0.0582 | 0.0901 | -0.0301 | 0.0917 | 0.0356 |
| 2016/7/1 | -0.0470 | -0.0108 | 0.0181 | -0.0046 | -0.0002 | -0.0012 |
| 2016/8/1 | -0.0035 | 0.0084 | 0.0713 | -0.0256 | 0.0832 | -0.0012 |
| 2016/9/1 | -0.0181 | -0.0325 | 0.0043 | 0.0101 | -0.0598 | -0.0194 |
| 2016/10/1 | -0.0404 | 0.0555 | -0.0266 | -0.0483 | 0.1551 | 0.0342 |
| 2016/11/1 | 0.0423 | 0.0325 | 0.0533 | 0.0362 | -0.0295 | 0.0182 |
| 2016/12/1 | -0.0170 | 0.0514 | 0.0477 | 0.0027 | 0.0315 | 0.0179 |
| 2017/1/1 | 0.0791 | 0.0304 | 0.1289 | 0.0094 | 0.0188 | 0.0372 |
| 2017/2/1 | 0.0259 | -0.0239 | 0.0532 | 0.0114 | -0.0403 | -0.0004 |
| 2017/3/1 | -0.0087 | -0.0795 | -0.0001 | 0.0257 | 0.1024 | 0.0091 |
| 2017/4/1 | 0.0387 | -0.0478 | 0.0634 | 0.0538 | 0.0396 | 0.0116 |
| 2017/5/1 | 0.0383 | 0.0177 | -0.0533 | -0.0136 | 0.0193 | 0.0048 |
| 2017/6/1 | 0.0033 | -0.0595 | 0.0327 | 0.0305 | 0.0604 | 0.0193 |
| 2017/7/1 | -0.0026 | -0.0113 | 0.1027 | -0.0063 | 0.0385 | 0.0005 |
| 2017/8/1 | -0.0116 | 0.0250 | -0.0566 | -0.0119 | 0.0615 | 0.0193 |
| 2017/9/1 | 0.0723 | 0.0619 | 0.0968 | 0.0297 | 0.0889 | 0.0222 |
| 2017/10/1 | -0.0006 | -0.0006 | 0.0166 | -0.0046 | 0.0456 | 0.0281 |
| 2017/11/1 | 0.0089 | 0.0064 | -0.0117 | 0.0106 | 0.1164 | 0.0098 |
| 2017/12/1 | -0.0110 | 0.0670 | -0.0106 | 0.0373 | 0.0330 | 0.0562 |
| 2018/1/1 | -0.0601 | -0.0481 | 0.0638 | -0.0918 | -0.0457 | -0.0389 |
| 2018/2/1 | -0.0070 | -0.0057 | -0.0542 | 0.0049 | -0.0469 | -0.0269 |
| 2018/3/1 | -0.0130 | -0.0552 | -0.0150 | 0.0037 | -0.0205 | 0.0027 |
| 2018/4/1 | -0.0543 | -0.0252 | 0.1308 | -0.0049 | 0.0576 | 0.0216 |
| 2018/5/1 | 0.0219 | -0.0004 | -0.0056 | 0.0200 | -0.1069 | 0.0048 |
| 2018/6/1 | 0.0921 | 0.0374 | 0.0280 | 0.0726 | 0.0599 | 0.0360 |
| 2018/7/1 | 0.0164 | 0.0107 | 0.1962 | -0.0442 | -0.0285 | 0.0303 |
| 2018/8/1 | 0.0327 | 0.0434 | -0.0048 | 0.0363 | 0.0982 | 0.0043 |
| 2018/9/1 | 0.0132 | -0.2366 | -0.0305 | 0.0454 | -0.2044 | -0.0694 |
| 2018/10/1 | 0.0494 | 0.0766 | -0.1840 | 0.0526 | 0.1254 | 0.0179 |
| 2018/11/1 | -0.1159 | -0.0736 | -0.1136 | -0.0531 | -0.0634 | -0.0918 |
| 2018/12/1 | 0.0312 | 0.1825 | 0.0552 | 0.0165 | 0.0479 | 0.0787 |
| 2019/1/1 | 0.0268 | 0.0276 | 0.0403 | -0.0580 | 0.0380 | 0.0297 |
| 2019/2/1 | 0.0298 | 0.0334 | 0.1017 | 0.0335 | -0.0135 | 0.0179 |
| 2019/3/1 | 0.0101 | -0.0059 | 0.0564 | 0.0561 | 0.0290 | 0.0393 |
| 2019/4/1 | -0.0712 | -0.0947 | -0.1276 | 0.0014 | -0.1354 | -0.0658 |
| 2019/5/1 | 0.0693 | 0.0988 | 0.1349 | 0.0364 | 0.1376 | 0.0689 |
| 2019/6/1 | -0.0650 | 0.0750 | 0.0764 | 0.0417 | -0.0339 | 0.0131 |
| 2019/7/1 | -0.0143 | -0.0857 | -0.0202 | 0.0458 | -0.0893 | -0.0181 |
| 2019/8/1 | 0.0155 | 0.0856 | 0.0770 | -0.0109 | 0.0614 | 0.0172 |
| 2019/9/1 | 0.0206 | -0.0804 | 0.1107 | 0.0071 | 0.0910 | 0.0204 |
| 2019/10/1 | 0.0413 | 0.0054 | 0.0743 | -0.0189 | 0.0585 | 0.0340 |
| 2019/11/1 | 0.0683 | 0.0087 | 0.1021 | 0.0443 | 0.0204 | 0.0286 |
| 2019/12/1 | 0.0206 | 0.0723 | 0.0540 | 0.0551 | -0.1106 | -0.0016 |
| 2020/1/1 | -0.0967 | -0.0945 | -0.1168 | -0.0841 | -0.0475 | -0.0841 |
| 2020/2/1 | -0.0187 | -0.1388 | -0.0676 | -0.1727 | -0.0660 | -0.1251 |
| 2020/3/1 | 0.1442 | 0.1319 | 0.1554 | 0.0462 | 0.0029 | 0.1268 |
| 2020/4/1 | -0.0086 | -0.0053 | 0.0822 | 0.0172 | 0.0417 | 0.0453 |
| 2020/5/1 | -0.0480 | -0.0201 | 0.1505 | -0.0428 | 0.0530 | 0.0184 |
| 2020/6/1 | 0.0365 | 0.0180 | 0.1651 | 0.0669 | 0.0504 | 0.0551 |
| 2020/7/1 | 0.0525 | 0.0030 | 0.2144 | 0.0485 | 0.0790 | 0.0701 |
| 2020/8/1 | -0.0231 | -0.0004 | -0.1009 | -0.0032 | 0.0481 | -0.0392 |
| 2020/9/1 | -0.0791 | -0.0823 | -0.0600 | -0.0187 | 0.0530 | -0.0277 |
| 2020/10/1 | 0.0552 | 0.1062 | 0.0936 | 0.0737 | 0.1121 | 0.1075 |
| 2020/11/1 | 0.0953 | 0.0339 | 0.1165 | 0.0711 | 0.0486 | 0.0371 |
| 2020/12/1 | 0.0365 | -0.0538 | -0.0055 | -0.1220 | 0.0045 | -0.0111 |
| 2021/1/1 | -0.0286 | -0.0015 | -0.0811 | 0.0174 | 0.1870 | 0.0261 |
| 2021/2/1 | 0.0436 | 0.1355 | 0.0088 | 0.0759 | 0.0741 | 0.0424 |
| 2021/3/1 | -0.0084 | -0.0002 | 0.0070 | 0.0045 | 0.0038 | 0.0118 |

### 步骤三：

通过统计计算，我们可以得到每家公司的月度平均收益率（均值）、月度标准差（方差）、月度偏度和月度峰度。

| | JNJ | IBM | AAPL | KO | CAT | S&P 500 |
|---|---|---|---|---|---|---|
| 月度平均收益率 | 0.0105 | 0.0064 | 0.0341 | 0.0080 | 0.0236 | 0.0122 |
| 月度标准差 | 0.0491 | 0.0713 | 0.0864 | 0.0452 | 0.0728 | 0.0436 |
| 月度偏度 | -0.1373 | -0.3763 | -0.3242 | -1.2618 | -0.7115 | -0.5396 |
| 月度峰度 | 0.5526 | 1.7864 | -0.1893 | 3.3690 | 0.5872 | 1.9974 |

通过将月度平均收益率除以月度标准差，我们可以得到每家公司的变异系数。强生公司的变异系数为4.6904，IBM为11.1454，苹果为2.5311，可口可乐为5.6497，卡特彼勒为3.0843，标准普尔500指数为3.5750。
此外，我们可以利用月度实际收益率数据得到方差-协方差矩阵。

### 方差-协方差矩阵：

| | JNJ | IBM | AAPL | KO | CAT | SP 500 |
|---|---|---|---|---|---|---|
| JNJ | 0.0023 | 0.0015 | 0.0017 | 0.0011 | 0.0009 | 0.0012 |
| IBM | 0.0015 | 0.0050 | 0.0021 | 0.0014 | 0.0026 | 0.0022 |
| AAPL | 0.0017 | 0.0021 | 0.0071 | 0.0011 | 0.0011 | 0.0022 |
| KO | 0.0011 | 0.0014 | 0.0011 | 0.0022 | 0.0006 | 0.0011 |
| CAT | 0.0009 | 0.0026 | 0.0011 | 0.0006 | 0.0053 | 0.0017 |
| SP 500 | 0.0012 | 0.0022 | 0.0022 | 0.0011 | 0.0017 | 0.0018 |

假设月无风险利率为0.00167，我们可以计算夏普绩效衡量。强生公司的夏普绩效衡量为0.1792，IBM为0.0663，苹果为0.3758，可口可乐为0.1400，卡特彼勒为0.3013，标准普尔500指数为0.2414。

### 步骤四：

使用Excel程序，我们可以获得每家公司的贝塔系数。如下图所示，强生公司的贝塔系数为0.7032，IBM为1.2442，苹果为1.2345，可口可乐为0.6406，卡特彼勒为0.9651。

## 强生公司回归分析结果

| 摘要输出 | |
| :--- | :--- |
| **回归统计** | |
| 复相关系数 R | 0.621722749 |
| R 平方 | 0.386539177 |
| 调整后 R 平方 | 0.376482442 |
| 标准误差 | 0.037955638 |
| 观测值 | 63 |

![强生回归图](img/3d43132fc434376ae4bad2f2bc63ca59_584_0.png)

| 方差分析 | 自由度 | 平方和 | 均方 | F | 显著性 F |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 回归 | 1 | 0.055371859 | 0.055372 | 38.43585 | 5.38E-08 |
| 残差 | 61 | 0.087878456 | 0.001441 | | |
| 总计 | 62 | 0.143250315 | | | |

| | 系数 | 标准误差 | t 统计量 | P 值 | 下限 95% | 上限 95% | 下限 95.0% | 上限 95.0% |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | 0.001673129 | 0.004988496 | 0.335397 | 0.738476 | -0.0083 | 0.011648 | -0.0083 | 0.011648 |
| GSPC 收益率 | 0.70316021 | 0.113419056 | 6.19966 | 5.38E-08 | 0.476365 | 0.929956 | 0.476365 | 0.929956 |

> $(Cost\ of\ Equity)_i = R_f + \beta_i[E(R_M) - R_f]$

| | |
| :--- | :--- |
| 强生贝塔系数 | 0.7032 |
| 强生平均月收益率 | 0.0105 |
| 月无风险利率 | 0.00167 |

| 年度 | |
| :--- | :--- |
| 强生贝塔系数 | 0.7032 |
| 强生年收益率 | 0.125510126 |
| 年无风险利率 | 0.02 |
| 长期市场风险溢价 | 0.07 |

| 强生股权成本 | 0.069221215 |
| :--- | :--- |

> $(Cost\ of\ Equity)_i = R_f + \beta_i[E(R_M) - R_f]$

## IBM 回归分析结果

| 回归统计 | |
| :--- | :--- |
| 复相关系数 R | 0.741223083 |
| R 平方 | 0.54941166 |
| 调整后 R 平方 | 0.542024965 |
| 标准误差 | 0.04827716 |
| 观测值 | 63 |

![IBM 回归图](img/3d43132fc434376ae4bad2f2bc63ca59_585_0.png)

| 方差分析 | 自由度 | 平方和 | 均方 | F | 显著性 F |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 回归 | 1 | 0.173352927 | 0.173353 | 74.37856 | 3.74E-12 |
| 残差 | 61 | 0.142171733 | 0.002331 | | |
| 总计 | 62 | 0.31552466 | | | |

| | 系数 | 标准误差 | t 统计量 | P 值 | 下限 95% | 上限 95% | 下限 95.0% | 上限 95.0% |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | -0.008319285 | 0.006345049 | -1.31115 | 0.194723 | -0.02101 | 0.004368 | -0.02101 | 0.004368 |
| GSPC 收益率 | 1.244157398 | 0.144261834 | 8.6243 | 3.74E-12 | 0.955688 | 1.532627 | 0.955688 | 1.532627 |

> $(Cost\ of\ Equity)_i = R_f + \beta_i [E(R_M) - R_f]$

| | |
| :--- | :--- |
| IBM 贝塔系数 | 1.2442 |
| IBM 平均月收益率 | 0.0105 |
| 月无风险利率 | 0.00167 |

| 年度 | |
| :--- | :--- |
| IBM 贝塔系数 | 1.2442 |
| IBM 年收益率 | 0.125510126 |
| 年无风险利率 | 0.02 |
| 长期市场风险溢价 | 0.07 |

| IBM 股权成本 | 0.107091018 |
| :--- | :--- |

> $(Cost\ of\ Equity)_i = R_f + \beta_i [E(R_M) - R_f]$

## 苹果公司回归分析结果

| 回归统计 | |
| :--- | :--- |
| 复相关系数 R | 0.616784808 |
| R 平方 | 0.3804235 |
| 调整后 R 平方 | 0.370266508 |
| 标准误差 | 0.067503346 |
| 观测值 | 63 |

![苹果回归图](img/3d43132fc434376ae4bad2f2bc63ca59_586_0.png)

| 方差分析 | 自由度 | 平方和 | 均方 | F | 显著性 F |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 回归 | 1 | 0.170668292 | 0.170668 | 37.45435 | 7.34E-08 |
| 残差 | 61 | 0.277958809 | 0.004557 | | |
| 总计 | 62 | 0.4486271 | | | |

| | 系数 | 标准误差 | t 统计量 | P 值 | 下限 95% | 上限 95% | 下限 95.0% | 上限 95.0% |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | 0.015386694 | 0.00887194 | 1.73431 | 0.087914 | -0.00235 | 0.033127 | -0.00235 | 0.033127 |
| GSPC 收益率 | 1.234485966 | 0.201713535 | 6.119996 | 7.34E-08 | 0.831135 | 1.637837 | 0.831135 | 1.637837 |

> $(Cost \ of \ Equity)_i = R_f + \beta_i[E(R_M) - R_f]$

| | |
| :--- | :--- |
| **苹果贝塔系数** | 1.2345 |
| **苹果平均月收益率** | 0.0105 |
| **月无风险利率** | 0.00167 |

| **年度** | |
| :--- | :--- |
| **苹果贝塔系数** | 1.2345 |
| **苹果年收益率** | 0.125510126 |
| **年无风险利率** | 0.02 |
| **长期市场风险溢价** | 0.07 |

| **苹果股权成本** | 0.106414018 |
| :--- | :--- |

> $(Cost \ of \ Equity)_i = R_f + \beta_i[E(R_M) - R_f]$

## 可口可乐回归分析结果

| 回归统计 | |
| :--- | :--- |
| 复相关系数 R | 0.573210521 |
| R 平方 | 0.328570301 |
| 调整后 R 平方 | 0.317563257 |
| 标准误差 | 0.039235302 |
| 观测值 | 63 |

| 方差分析 | 自由度 | 平方和 | 均方 | F | 显著性 F |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 回归 | 1 | 0.045952759 | 0.045953 | 29.85091 | 9.11E-07 |
| 残差 | 61 | 0.093903944 | 0.001539 | | |
| 总计 | 62 | 0.139856703 | | | |

| | 系数 | 标准误差 | t 统计量 | P 值 | 下限 95% | 上限 95% | 下限 95.0% | 上限 95.0% |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | -0.000919725 | 0.005156681 | -0.17836 | 0.859034 | -0.01123 | 0.009392 | -0.01123 | 0.009392 |
| GSPC 收益率 | 0.640568432 | 0.11724295 | 5.463599 | 9.11E-07 | 0.406127 | 0.87501 | 0.406127 | 0.87501 |

![可口可乐回归图](img/3d43132fc434376ae4bad2f2bc63ca59_587_0.png)

> $(Cost\ of\ Equity)_i = R_f + \beta_i[E(R_M) - R_f]$

- 可口可乐贝塔系数：0.6406
- 可口可乐平均月收益率：0.0105
- 月无风险利率：0.00167

- 可口可乐年度贝塔系数：0.6406
- 可口可乐年收益率：0.125510126
- 年无风险利率：0.02
- 长期市场风险溢价：0.07

可口可乐股权成本：0.06483979

> $(Cost\ of\ Equity)_i = R_f + \beta_i[E(R_M) - R_f]$

## 卡特彼勒回归分析结果

| 回归统计 | |
| :--- | :--- |
| 复相关系数 R | 0.556611573 |
| R 平方 | 0.309816443 |
| 调整后 R 平方 | 0.298501958 |
| 标准误差 | 0.061722086 |
| 观测值 | 63 |

| 方差分析 | 自由度 | 平方和 | 均方 | F | 显著性 F |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 回归 | 1 | 0.104315989 | 0.104316 | 27.38229 | 2.17E-06 |
| 残差 | 61 | 0.232386569 | 0.00381 | | |
| 总计 | 62 | 0.336702558 | | | |

![卡特彼勒回归图](img/3d43132fc434376ae4bad2f2bc63ca59_588_0.png)

| | 系数 | 标准误差 | t 统计量 | P 值 | 下限 95% | 上限 95% | 下限 95.0% | 上限 95.0% |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | 0.014284366 | 0.008112111 | 1.760869 | 0.083273 | -0.00194 | 0.030506 | -0.00194 | 0.030506 |
| GSPC 收益率 | 0.965128579 | 0.184437969 | 5.232809 | 2.17E-06 | 0.596322 | 1.333935 | 0.596322 | 1.333935 |

> $(Cost\ of\ Equity)_i = R_f + \beta_i[E(R_M) - R_f]$

| | |
| :--- | :--- |
| **卡特彼勒贝塔系数** | 0.9651 |
| **卡特彼勒平均月收益率** | 0.0105 |
| **月无风险利率** | 0.00167 |

| **年度** | |
| :--- | :--- |
| **卡特彼勒贝塔系数** | 0.9651 |
| **卡特彼勒年收益率** | 0.125510126 |
| **年无风险利率** | 0.02 |
| **长期市场风险溢价** | 0.07 |

| **卡特彼勒股权成本** | 0.087559001 |
| :--- | :--- |

> $(Cost\ of\ Equity)_i = R_f + \beta_i[E(R_M) - R_f]$

## 步骤 5：

通过使用这些公式，我们可以在 Excel 程序中计算方差最小化和夏普绩效最大化。

## 方差最小化公式：

![方差最小化公式](img/3d43132fc434376ae4bad2f2bc63ca59_588_1.png)

方差最小化的表格结果：

| 股票对 | W_A | 股票对 | W_B |
| :--- | :--- | :--- | :--- |
| 强生 & 标普 500 | 0.188354 | 强生 & 标普 500 | 0.811646 |
| IBM & 标普 500 | -0.09488 | IBM & 标普 500 | 1.094882 |
| 苹果 & 标普 500 | -0.06217 | 苹果 & 标普 500 | 1.062174 |
| 可口可乐 & 标普 500 | 0.223491 | 可口可乐 & 标普 500 | 0.776509 |
| 卡特彼勒 & 标普 500 | 0.011466 | 卡特彼勒 & 标普 500 | 0.988534 |

## 夏普绩效最大化公式：

![夏普最大化公式](img/3d43132fc434376ae4bad2f2bc63ca59_589_0.png)

夏普绩效最大化的表格结果：

| 股票对 | W_1 | 股票对 | W_2 |
| :--- | :--- | :--- | :--- |
| 强生 & 标普 500 | 0.159602 | 强生 & 标普 500 | 0.840398 |
| IBM & 标普 500 | -0.54313 | IBM & 标普 500 | 1.543127 |
| 苹果 & 标普 500 | 0.902548 | 苹果 & 标普 500 | 0.097452 |
| 可口可乐 & 标普 500 | -0.04864 | 可口可乐 & 标普 500 | 1.048639 |
| 卡特彼勒 & 标普 500 | 0.528357 | 卡特彼勒 & 标普 500 | 0.471643 |

## 参考文献

- Bodie, Z., Kane, A., and Marcus, A., Investments (12th ed), McGraw-Hill Book Company, New York, 2021.
- Bowman, R.G. "The Theoretical Relationship between Systematic Risk and Financial (Accounting) Variables," Journal of Finance, 34 (June 1979, pp. 617-30).
- Chiou, W.J. Paul, Lee, Alice C., and Chang, Chiu-Chi A., "Do Investors Still Benefit from International Diversification with Investment Constraint?" The Quarterly Review of Economics and Finance, vol. 49, issue 2, 448-483, 2009.
- Cochrane, John H., Asset Pricing (Revised Edition), Princeton University Press, 2005.
- Elton, E.J., M.J. Gruber, Brown, S.J., and Goetzmann, W.N., Modern Portfolio Theory and Investment Analysis (Ninth ed), Wiley, 2013.
- Francis, J.C. and D. Kim. Modern Portfolio Theory: Foundations, Analysis, and New Developments, Wiley, 2013.
- Grabowski, R., C. Nunes, and J. P. Harrington. "2020 SBBI Yearbook: Stocks, Bonds, Bills, and Inflation."
- Ibbotson, R., R. J. Grabowski, J. P. Harrington, and C. Nunes, 2016 Stocks, Bonds, Bills, and Inflation (SBBI) Yearbook (First edition) Wiley, 2016.
- Ibbotson, R. G. and R. A. Sinquefield, "Stocks, Bonds, Bills, and Inflation" (Chicago: Morningstar, 2015).
- Lee, Cheng F., and Alice C. Lee, Encyclopedia of Finance, 3rd ed., Springer, New York, New York, 2022, forthcoming.
- Lee, C. F. J. C. Lee, J. R. Chang, and T. Tai, Essentials of Excel, Excel VBA, SAS and Minitab for Statistical and Financial Analyses, Springer International Publishing, 2016.
- Lee, C. F., J. C. Lee, and A. C. Lee, Statistics for Business and Financial Economics, Springer Academic Publishers, 3rd Edition, 2013a.
- Lee, Cheng, F., Finnerty, J., Lee, J., Lee, A. C., and Wort. D. Security Analysis, Portfolio Management, and Financial Derivatives, World Scientific, 2013b.
- Markowitz, H. M. Portfolio Selection: Efficient Diversification of Investments (New York: John Wiley & Sons, 1959).
- Modigliani, F. and G.A. Pogue. "An Introduction to Risk and Return," Financial Analysts Journal, 30 (May-June 1974, pp. 69-86).
- Lee, Cheng F., and Alice C. Lee, Encyclopedia of Finance, 2nd ed. Springer, New York, New York, 2013.

## 资产配置与马科维茨投资组合选择模型

### 23.1 引言

在第22章中，我们讨论了风险估计、风险分散化以及获取两种证券最优投资组合权重的流程。本章将讨论马科维茨投资组合选择模型中的基本投资组合分析概念与技术，以及投资组合分析中的其他相关问题。在哈里·马科维茨（Harry Markowitz，1952，1959）将其投资组合选择技术发展为后来被称为现代投资组合理论（MPT）的理论之前，证券选择模型主要关注投资机会产生的收益。马科维茨理论保留了对收益的关注，但它将风险提升到了同等重要的地位，投资组合风险的概念由此诞生。尽管风险已被视为一个重要因素，方差也被接受为一种衡量风险的方法，但马科维茨是第一个清晰且严谨地展示如何通过分散化效应降低投资组合方差的人。他证明，通过将并非完全正相关的证券组合成一个投资组合，可以降低该投资组合的方差。

**马科维茨模型**基于几个关于投资者行为的假设：

- i. 投资者可以估算在某个持有期内可能收益的概率分布。
- ii. 投资者拥有单期效用函数，在此框架内，他们在财富的边际效用递减规律下最大化效用。
- iii. 投资者使用收益可能值的变动性来衡量风险。
- iv. 投资者仅使用预期收益和风险做出投资决策。
- v. 投资者使用的预期收益和风险，通过收益概率分布的前两个矩——期望值和方差来衡量。
- vi. 收益是可取的；风险是要避免的。
- vii. 由此推之，如果不存在其他在给定风险水平下具有更高收益水平的投资机会，也不存在其他在给定收益水平下具有更低风险水平的机会，那么该证券或投资组合就是有效的。

现在讨论本章的结构。在第23.2节中，我们将讨论效用理论、效用函数和无差异曲线。第23.3节考察有效投资组合，第23.4节讨论计算允许卖空情况下有效前沿的技术。最后，第23.5节对本章进行总结。在附录23A中，使用Excel计算强生、IBM和卡特彼勒的最优权重；在附录23B中，展示了三种证券情况下的马科维茨投资组合选择模型的图形分析。

### 23.2 效用理论、效用函数与无差异曲线

本节将详细讨论投资组合分析和资本资产模型所需的效用理论与函数。此外，还将介绍无差异曲线。

#### 23.2.1 效用理论

**效用理论**是不确定性下选择理论的基础。依据亨德森和匡特（Henderson and Quandt, 1980）的分类，基数效用理论和序数效用理论是经济学家用来确定个人与社会如何选择配置稀缺资源以及如何随时间分配财富的两个主要理论。¹

#### 23.2.2 效用函数

经济学家将心理满足感与财富之间的关系定义为“效用”。如图23.1所示，一条向上倾斜的关系表明财富增加与满足感增加是直接相关的。这些关系可以分为线性、凹形和凸形效用函数。

在图23.1a中，对于财富的每一单位变化，都有一个线性效用函数，以及相等的满足感或效用的增加。财富翻倍将使满足感翻倍，以此类推。如果投资者的效用函数是线性效用函数，我们称这类投资者为风险中性投资者。这可能不太现实：财富从1美元增加到2美元（增加1美元）可能比从100万美元增加到200万美元（增加100万美元）更重要，因为边际效用随财富增加而递减。

在图23.1b中，凹形效用函数显示了财富增加与低于比例的效用增加之间的关系。换句话说，财富的边际效用随财富增加而递减。如上所述，财富从1美元增加到2美元（增加1美元）对个体而言，比从1,000,000美元增加到1,000,001美元更重要。随着财富水平的提高，每一次财富的连续增加所带来的满足感增加得更少。我们将拥有凹形效用函数的投资者称为风险厌恶投资者。

最后，图23.1c是凸形效用函数，表示财富的每一单位增加都带来高于比例的满足感增加。从行为上看，你越富有，获得额外一美元财富所带来的满足感就越高。拥有凸形效用函数的投资者被称为风险寻求投资者。

效用理论在金融中主要应用的是冯·诺依曼和摩根斯坦（Von Neumann and Morgenstern, VNM, 1947）发展的理论。VNM将投资者效用定义为收益率或财富的函数。毛（Mao, 1969）指出，VNM效用理论实际上介于基数效用理论和序数效用理论之间。与VNM效用理论相关的、以财富为变量的函数可以定义为：

$$U = f(\mu_w, \sigma_w)$$

其中，$\mu_w$表示预期的未来财富，$\sigma_w$代表实际未来财富偏离$\mu_w$的可能离散程度的预测标准差。

投资者预期更偏好较高的预期未来财富，而非较低的值。此外，他们通常也是风险厌恶的。也就是说，在$\mu_w$水平给定的情况下，他们偏好较低的$\sigma_w$值，而非较高的值。² 这些假设意味着，与$\mu_w$和$\sigma_w$相关的**无差异曲线**将是向上倾斜的，如图23.2所示。在图23.2中，每条无差异曲线都是一条预期效用等高线，展示了能为投资者提供等量预期效用的各种风险和收益组合。

在解释投资决策或投资组合选择如何做出时，此处使用效用理论并非暗示个人实际上使用效用曲线做决策，而是作为一种说明性工具，有助于解释投资者可能如何行动。一般来说，人类的行为表现为越多越好（效用曲线向上倾斜），且边际效用递减（效用曲线是凹的）。

在不确定环境中，有必要确定不同个体对风险情况的反应。风险被定义为成功或失败的概率。或者，风险也可以被描述为结果、收益或回报的变异性。这意味着与每个投资决策相关联的是一个结果分布。我们需要的是效用或期望效用与风险之间的联系。期望效用被定义为一个数值：

> ¹ *基数效用*意味着消费者能够为每种商品或商品组合分配一个数字，代表与之相关的效用数量或程度。*序数效用*意味着消费者无法分配数字（以任意单位）来代表与商品或商品组合相关的效用程度或数量。消费者只能对与商品相关的效用数量或程度进行排序和分级。

> ² 从技术上讲，这些条件可以通过数学表达式 $\partial U/\partial\mu_w > 0$ 和 $\partial U/\partial\sigma_w < 0$ 来表示。

该数值是通过取各种可能收益效用的加权平均数来计算的。权重是与每种可能收益相关的发生概率。计算公式如下：

$$E(U) = \sum_{i}^{n} U(w_i)P_i, \quad (23.1)$$

其中

$E(U) =$ 预期效用；
$U(w_i) =$ 第 $i$ 种结果 $w_i$ 的效用；以及
$P_i =$ 第 $i$ 种结果的概率。

**示例 23.1** 给定表23.1中所示的投资A和B，请确定给定效用函数下A和B的效用。

表 23.1 投资 A 和 B 的可能结果

| A | | B | |
| :--- | :--- | :--- | :--- |
| 结果 $w_i$ | 概率 | 结果 $w_i$ | 概率 |
| 10 | 2/5 | 9 | 2/3 |
| 5 | 2/5 | 3 | 1/3 |
| 1 | 1/5 | | |

$U(w) = w_i$
$U(w) = w_i^2$
$U(w) = w_i^2 - w_i$

## 解答

对于 $U(w) = w_i$

A 的期望效用 = $\frac{2}{5}(10) + \frac{2}{5}(5) + \frac{1}{5}(1) = 6\frac{1}{5}$
B 的期望效用 = $\frac{2}{3}(9) + \frac{1}{3}(3) = 7$

对于 $U(w) = w_i^2$

A 的期望效用 = $\frac{2}{5}(100) + \frac{2}{5}(25) + \frac{1}{5}(1) = 50\frac{1}{5}$
B 的期望效用 = $\frac{2}{3}(81) + \frac{1}{3}(9) = 57$

$U(w) = w_i^2 - w_i$

A 的期望效用 = $50\frac{1}{5} - 6\frac{1}{5} = 44$
B 的期望效用 = $57 - 7 = 50$

在以上三种情况中，B 都具有更高的效用程度，因为它不仅具有更高的期望值，而且与 A 相比，离差也更小。

##### 23.2.2.1 线性效用函数与风险

考虑个人效用函数的形状如何影响其对风险的反应是很有用的。假设一个拥有 $5,000 且其行为符合线性效用函数（图 23.1a）的个体，被提供一个机会：有 1/2 的概率获得 $10,000，或者有 1/2 的概率损失 $10,000。他或她应该为这样的机会支付多少？答案是零，因为如图 23.3 所示，这个个体接受或拒绝这个机会都不会变得更好或更差。如果他拒绝这个提议，他的财富将是 $5,000，效用为 $U_1$；如果他为这个机会支付零，他的财富将保持 $5,000，效用仍为 $U_1$。为这个机会支付任何金额都会减少他的财富，因此是不可取的。这是因为这个公平游戏的期望值为零：

$\frac{1}{2}(10,000) + \frac{1}{2}(-10,000) = 0$。

图 23.3 阐释了这个线性效用函数的概念。在下一节中，我们将分析凹效用函数的含义。

##### 23.2.2.2 凹效用函数与风险

现在考虑一个行为符合凹效用函数的个体。如果这个个体参与并获胜，他或她的效用由图 23.4 中的点 $U_W$ 表示。但如果该个体失败，他或她的状况由 $U_L$ 表示。这个公平游戏（有 50% 的机会赢，50% 的机会输）的期望值由点 A 表示。³ 该公平游戏的效用是 $U_F$。将 $U_F$ 与初始状况 $U_i$ 进行比较表明，投资者不应接受这个公平游戏。

如图 23.4 所示，获胜的效用 ($U_W - U_i$) 小于失败的效用损失 ($U_i - U_L$)。因此，不采取行动的效用大于接受公平游戏的预期效用。事实上，个体应该愿意支付高达获胜效用与失败效用之间的差值 ($U_i - U_L$) - ($U_W - U_i$) 来避免陷入这种情况。Alexander 和 Francis (1986) 在理论上更详细地分析了这个问题。因此，具有凹效用函数的投资者被称为风险厌恶型。也就是说，他们会拒绝一个公平游戏，因为从中获胜获得的效用小于如果他们输了游戏所损失的效用。换句话说，参与公平游戏的预期效用为负。示例 23.2 将提供线性、凹和凸效用函数的说明。

> ³ 遵循 Fama (1970) 以及 Alexander 和 Francis (1986, p.177) 的定义，公平游戏意味着在给定信息集 θ 的情况下，期望收益等于没有该信息集时的期望收益。注意，这并不意味着期望收益为零或为正——它们也可能是负的。

$E(U_F) = \frac{1}{2}(U_w + U_L)$ 是在凹效用函数下公平游戏的预期效用。
$E(U_\ell)$ 是在线性效用函数下公平游戏的预期效用。

## 示例 23.2

给定以下四位投资者的效用函数，你能就他们对公平游戏的反应得出什么结论？

- (1) $u(w) = w + 4$
- (2) $u(w) = w - \frac{1}{2}w^2$（二次效用函数）
- (3) $u(w) = -e^{-2w}$（负指数效用函数），以及
- (4) $u(w) = w^2 - 4w$。

根据以下规则评估效用函数的二阶导数。

$u''(w) < 0$ 意味着风险厌恶
$u''(w) = 0$ 意味着风险中性
$u''(w) > 0$ 意味着风险偏好

## 解答

$u(w) = w + 4$
$u'(w) = 1$
$u''(w) = 0$

这意味着风险中性；投资者对接受或拒绝公平博弈无差异。

$u(w) = w - \frac{1}{2}w^2$
$u'(w) = -w^2$
$u''(w) = -2w < 0$（我们假设财富为非负。）

这意味着投资者是风险厌恶型的，会拒绝公平博弈。

$u(w) = -e^{-2w}$
$u'(w) = 2e^{-2w}$
$u''(w) = -4e^{-2w} < 0$

这意味着风险厌恶；投资者会拒绝公平博弈。

$u(w) = w^2 - 4w$
$u'(w) = 2w - 4$
$u''(w) = 2 > 0$

这意味着风险偏好；投资者会寻求公平博弈。

凸效用函数在现实世界的决策中并不现实；因此，此处不作进一步探讨。下一节将讨论替代效用函数在无差异曲线方面的含义。Harel 等人（2018）在其论文《替代效用函数：回顾、分析与比较》中详细回顾了替代效用函数。

#### 23.2.3 风险厌恶与资产配置

但当风险随回报增加时，最具吸引力的投资组合并不明显。投资者如何量化他们愿意为回报而承担风险的权衡比率？假设每位投资者可以基于投资组合的预期收益和风险，为相互竞争的投资组合分配一个福利或效用分数。风险回报特征更具吸引力的投资组合会获得更高的效用分数。预期收益更高的投资组合会获得更高的分数，而波动率更高的投资组合则获得更低的分数。

为一个具有预期收益和收益方差的投资组合分配以下效用分数：

$$U = E(r) - \frac{1}{2} \times A \times s^2,\tag{23.2}$$
其中
- U = 效用；
- E(r) = 资产或投资组合的预期收益；
- A = 风险厌恶系数；以及
- s^2 = 收益的方差。

示例 23.3 考虑三位具有不同风险厌恶程度的投资者：A1 = 2.0，A2 = 3.0，和 A3 = 4.0，他们都在评估表 23.2 中的三个投资组合。由于假设无风险利率为 5%，效用分数意味着这三位投资者都会给无风险替代选项分配 0.05 的效用分数。表 23.2 展示了每位投资者为每个投资组合分配的效用分数。每位投资者得分最高的投资组合以粗体显示。请注意，高风险投资组合 H 只会被风险厌恶程度最低的投资者 A1 = 2.0 选择，而低风险投资组合 L 甚至会被我们三位投资者中最厌恶风险的那位所忽略。对于表 23.2 中给出的风险厌恶水平的投资者，所有三个投资组合都优于无风险替代选项。

示例 23.4 假设一个面临无风险利率和一个具有预期收益与标准差的风险投资组合的投资者会发现，对于任何 W 的选择，完整投资组合的预期收益由下式给出。

$$E(r_C) = r_f + W[E(r_p) - r_f].\tag{23.3}$$

完整投资组合的方差为

$$\sigma_C^2 = W^2 \sigma_p^2.\tag{23.4}$$

投资者试图通过选择对风险资产的最佳配置 W 来最大化效用。为了解决效用最大化问题，我们将问题表述如下：

表 23.2 每位投资者为每个投资组合分配的效用分数

| 投资者：风险厌恶系数 (A) | 投资组合 (L) 的效用分数 E(r) = 0.07; σ = 0.05 | 投资组合 (M) 的效用分数 E(r) = 0.09; σ = 0.1 | 投资组合 (H) 的效用分数 E(r) = 0.13; σ = 0.2 |
|---|---|---|---|
| 2.0 | $0.07 - \frac{1}{2} \times 2 \times 0.05^2 = 0.0675$ | $0.09 - \frac{1}{2} \times 2 \times 0.1^2 = 0.0800$ | $0.13 - \frac{1}{2} \times 2 \times 0.2^2 = 0.0900$ |
| 3.0 | $0.07 - \frac{1}{2} \times 3 \times 0.05^2 = 0.0663$ | $0.09 - \frac{1}{2} \times 3 \times 0.1^2 = 0.0750$ | $0.13 - \frac{1}{2} \times 3 \times 0.2^2 = 0.0700$ |
| 4.0 | $0.07 - \frac{1}{2} \times 4 \times 0.05^2 = 0.0650$ | $0.09 - \frac{1}{2} \times 4 \times 0.1^2 = 0.0700$ | $0.13 - \frac{1}{2} \times 4 \times 0.2^2 = 0.0500$ |

#### 23.2.4 无差异曲线

无差异（效用函数）曲线是抽象的理论概念。实际上，它们无法直接用于衡量个体如何做出投资决策——或任何其他决策。然而，它们是构建模型的有用工具，这些模型阐述了风险与收益之间的关系。投资者的效用函数可用于在概念上推导出一条无差异曲线，该曲线显示了个体对风险和收益的偏好。⁴ 无差异曲线可以绘制在风险-收益空间中，使得沿其整个长度的投资者效用相等。投资者对风险与收益的各种组合无差异；因此，得名无差异曲线。图 23.5 展示了各种类型的投资者无差异曲线。

在相同的满足水平下，风险厌恶投资者为每一单位额外风险所要求的收益，高于其为前一单位风险增加所要求的收益。因此，无差异曲线是凸的。图 23.5a 展示了两条风险厌恶的无差异曲线，且 $U_1 > U_2$（更高的收益和更低的风险）。对于风险中性投资者，无差异曲线是一条直线。在相同的满足水平下，投资者为每一单位额外风险所要求的收益，与其为前一单位风险增加所要求的收益相同。图 23.5b 展示了两条风险中性的无差异曲线，且 $U_1 > U_2$。对于风险寻求投资者，无差异曲线是一个凹函数。在相同的满足水平下，投资者为每一单位额外风险所要求的收益，低于其为前一单位风险增加所要求的收益。图 23.5c 展示了两条风险寻求的无差异曲线，且 $U_1 > U_2$。

风险厌恶程度更高的个体在面对不确定性（风险）时，会要求更高的风险溢价。在图 23.5d 中，当面对风险 $\sigma_0$ 时，投资者 1 和投资者 2 的预期收益相同，为 $E(R_0)$。然而，当风险增加到 $\sigma_1$ 时，投资者 1 所要求的预期收益 $E(R_1)$ 高于投资者 2 所要求的预期收益 $E(R_2)$。因此，投资者 1 比投资者 2 更厌恶风险。所以，在收益-风险平面中，投资者的无差异曲线斜率越大，其风险厌恶水平就越高。

本章后续部分将评估不同风险和收益水平下的证券和投资组合，以决定哪种证券或投资组合优于另一种。正是在该分析阶段，引入了假设个体的无差异曲线，以帮助确定哪些证券或投资组合是可取的，哪些是不可取的。基本方法是，将大量投资组合的收益和风险值绘制出来，同时绘制不同类型投资者的无差异曲线。那么，投资者的最佳投资组合将是在各种无差异曲线中效用水平最高的那一个。

投资者通常在投资组合中持有一种以上的投资资产。除了证券，投资者可能持有房地产、黄金、艺术品等。因此，随着单个证券的风险和收益度量方法的发展，这些度量方法可用于风险资产投资组合。风险厌恶投资者持有投资组合而非单个证券，以消除非系统性风险；因此，对风险和收益的考察将继续以投资组合而非单个证券的形式进行。无差异曲线可用于表明投资者将风险换取收益的*意愿*；现在，需要利用无差异曲线和有效投资组合来表示投资者将风险换取收益的*能力*，如下一节所述。

### 23.3 有效投资组合

众所周知，**有效投资组合**可以包含任意数量的资产组合。资产组合可以在图 23.6 中展示。在图 23.6 中，曲线 *XVYZ* 内部的区域是可行投资机会集，代表所有可能的投资组合组合。曲线 *YV* 代表所有可能的有效投资组合，即有效前沿。线段 *VX* 位于可行投资机会集内，但不在有效前沿上；*VX* 上的所有点都代表无效投资组合。

位于图 23.6 中前沿 *VX* 上的投资组合和证券不太可能成为投资者持有的候选。这是因为它们不满足在给定风险水平下最大化预期收益，或在给定收益水平下最小化风险的标准。通过比较点 *X* 和 *X*’ 所代表的投资组合可以清楚地看到这一点。由于投资者总是偏好在给定风险水平下获得更高的预期收益，因此 *X*’ 总是优于 *X*。使用类似的推理，投资者总是会偏好 *V* 而非 *X*，因为它具有更高的收益和更低的风险水平。事实上，点 *V* 处的投资组合被确定为**最小方差投资组合**，因为不存在其他方差更低的投资组合。

#### 23.3.1 投资组合组合

对于图 23.6 中每种单个证券和无效投资组合的组合，在有效前沿上都有一个对应的投资组合，该组合要么在相同风险下具有更高收益，要么在相同收益下具有更低风险。然而，有效前沿上的点彼此之间并不占优。虽然点 Y 的收益远高于点 V，但其风险也显著更高。根据此模型，有效前沿上的最佳投资组合并非唯一，它取决于每个投资者的风险/收益权衡效用函数。因此，投资组合的选择是通过将投资者的效用函数与可用投资机会的有效前沿集一起绘制来确定的。除非偶然或他们的效用曲线相同，否则没有两位投资者会选择相同的投资组合。在图 23.6 中，显示了两组无差异曲线 U 和 U'，以及有效前沿。U 曲线的斜率更高，表示更高的风险厌恶水平。对于给定曲线（例如 $U_1$、$U_2$ 或 $U_3$）上的任何 $R_p$ 和 $\sigma_p$ 组合，投资者是无差异的。U' 曲线则适用于风险厌恶程度较低的投资者——即愿意接受相对较高风险以获取更高收益水平的投资者。最佳投资组合将是能提供最高效用的投资组合——位于西北方向（更高收益和更低风险）的一个点。该点将是效用曲线与有效前沿的切点。图 23.6 中，风险厌恶投资者的切点是点 X’；对于风险寻求者则是点 Y。每个投资者都在根据其自身的风险-收益偏好，理性地选择最佳投资组合，二者并无对错之分。

个人投资者有时发现有必要将其投资组合限制在仅包含相对较少的证券。另一方面，共同基金投资组合通常包含来自超过 500 家不同公司的证券。为了对实现高度分散化所需的证券数量有所了解，Levy 和 Sarnat (1971) 考虑了一种简单的等权重投资组合策略——即将总投资平均分配到各组成证券中。将这种方式构建的投资组合方差相对于组成投资组合的证券数量作图，将得到一个类似于图 23.7 所示的函数。可以看出，当证券数量增加超过五只时，投资组合方差的额外减少会迅速趋于平缓。Evans 和 Archer (1986) 的一项早期研究表明，通过随机选择、等权重投资组合可以实现的分散化比例在投资组合规模超过约 15 只证券后，会迅速趋于稳定。

#### 23.3.2 卖空

卖空（或“做空”）是一种受到严格监管的市场交易类型。它涉及出售借入的股票，预期该证券价格会下跌。当价格下跌时，投资者以新的较低价格买入相同数量的同一股票，并将借入的股票归还给贷方。联邦## 23.4 允许卖空时有效前沿的计算技术

美联储要求卖空客户将卖空所得净收益的50%存放在执行交易的经纪公司。卖空的另一个关键要求由1934年《证券交易法》规定，即卖空价格必须高于前一笔交易的价格——或者如果前一笔交易价格高于更早的价格，则卖空价格可以与前一笔交易价格相同。这就是所谓的上涨报价或零报价规则。它防止证券价格因持续卖空而连续下跌。

在推导有效前沿时放松“不允许卖空”的假设，需要对前一节的分析进行修正。前几节分析的有效前沿，其两端分别以$Y$和最小方差组合$V$为界，如图23.6所示。点$Y$被称为最大收益组合，因为没有其他组合的收益更高。该点通常是一个具有最高风险和收益水平的有效证券或组合。它也可能是一个由所有具有相同最高风险和收益水平的证券组成的组合。点$Z$通常是一个具有最低收益水平的单一证券，尽管它也可能是一个由所有具有相同低收益水平的证券组成的组合。

布莱克（1972）模型与马科维茨模型相同，只是它允许卖空。$^5$ 也就是说，对每种证券投资金额的非负约束$W_A \geq 0$被放宽了。允许投资于某证券的权重为负值，这等同于允许卖空该证券。允许卖空时推导出的新有效前沿如图23.8a所示。

图23.8a（允许卖空）与图23.8b（不允许卖空）中的前沿主要区别在于端点$Y$和$Z$的消失。投资者可以卖空收益最低的证券（$Y$）。如果卖空数量不受限制，那么通过持续卖空$X$并将所得再投资于$Y$，投资者可以产生无限的预期收益。因此，最高收益组合的上界将不再是$Y$，而是无穷大（由有效前沿顶部的箭头表示）。同样，投资者可以卖空收益最高的证券$U$，并将所得再投资于收益最低的证券$X$，从而产生低于最低收益证券的收益。在卖空数量不受限制的情况下，可以实现无限负收益，从而消除了有效前沿上$X$的下界。但理性的投资者不会卖空高收益股票而买入低收益股票。

如图23.8a所示，$VZ'$上的组合总是优于$VX$上的组合。

投资者是否进行任何卖空活动，取决于投资者自身独特的无差异曲线。因此，卖空通常会扩大从最小方差组合到正负无穷大的替代投资范围。然而，在允许卖空的布莱克模型中，并未考虑美国证券交易委员会（SEC）的保证金要求。戴尔（1975）将保证金要求施加于卖空，并将其加入马科维茨的有效前沿推导中。

戴尔模型。戴尔通过创建一组新的风险证券（即被卖空的证券）来引入带有保证金要求的卖空，这些新证券与现有风险证券呈负相关。当这些新证券被纳入组合时，它们极大地增强了分散化效应。戴尔模型通过两种方式影响有效前沿：（1）如果投资者将任何证券或组合的多头头寸与任何证券或组合的空头头寸以等权重结合，所得组合将产生零收益和零方差；（2）任何不等权重的多头或空头头寸的组合，都将产生更高收益和更低风险水平的组合。总体而言，这两种效应将产生一个优于马科维茨有效前沿的有效前沿。图23.8b比较了戴尔和马科维茨的有效前沿。

尽管纳入卖空改变了有效前沿的位置和边界，但曲线的凹性仍然保持不变。这一点很重要，因为它保留了有效前沿作为风险厌恶投资者最优组合轨迹的地位。只要有效前沿保持凹性，就可以利用无差异曲线为每个投资者找到最优组合。

由于投资者可以从数千种证券中选择构建组合，计算有效前沿集可能非常昂贵且耗时。确定组合中最佳投资比例的一种方法是保持收益不变，并求解使方差最小化的权重因子（对于$n$种证券，权重为$W_1 \dots, W_n$），约束条件是所有权重之和为一，并且恒定收益等于组合的预期收益。然后，可以通过最小化组合方差的拉格朗日函数$C$来获得最优权重。

$$C = \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \rho_{ij} \sigma_i \sigma_j + \lambda_1 \left( 1 - \sum_{i=1}^{n} W_i \right) + \lambda_2 \left[ E^* - \sum_{i=1}^{n} W_i E(R_i) \right] \quad (23.8)$$

其中$\lambda_1$和$\lambda_2$是拉格朗日乘数，$E^*$和$E(R_i)$分别是目标收益率和证券$i$的预期收益率，$\rho_{ij}$是$R_i$和$R_j$之间的相关系数，其他变量如前所述。

函数$C$有$n + 2$个未知数：$W_1, \dots, W_n, \lambda_1,$和$\lambda_2$。通过对$C$关于$W_i, \lambda_1,$和$\lambda_2$求偏导，并令一阶导数为零，可以推导出$n + 2$个方程来求解$n + 2$个未知数。正如本章后面的经验示例所示，矩阵代数最适合这个求解过程。通过使用这种方法，可以计算任何给定预期组合收益水平下的最小方差（受权重之和为一的其他约束）。在实践中，最好使用计算机，因为随着考虑的证券数量增加，计算量呈爆炸式增长。由上述方法（公式23.1）生成的有效集有时被称为最小方差集，因为拉格朗日解具有最小化性质。

到目前为止，尚未假设用于衡量收益的特定分布。在大多数情况下，应用组合模型时需要收益的特定分布。正态分布和对数正态分布是最常用的两种分布。

#### 23.4.1 正态分布

正如您无疑所知，正态（概率）分布是以给定总体或样本分布的均值为中心的钟形曲线。曲线下的面积是概率的累积，总和为一。由于一半面积位于均值左侧，一半位于右侧，因此可以对构成分布的底层样本做出概率陈述。

在马科维茨模型的范围内，可以应用正态分布，因为使用了均值-方差假设。从底层样本形成概率陈述是标准差（方差的平方根）量化分布离散程度的结果。如果样本呈正态分布，大约68%的观测值将位于均值两侧各一个标准差范围内，大约95%将位于两个标准差范围内，大约99%将位于三个标准差范围内。这种确定观测值置信区间的能力，使得可以利用正态分布来预测组合收益将落入的范围。

利用标准正态分布（均值为零，标准差为一），任何一组均值-方差数据都可以被标准化，以形成关于给定组合收益的概率陈述。标准化是一种代数运算，其中从给定收益中减去均值，然后将该差值除以标准差。所得指标即为标准正态分布，可以与表格值进行比较以计算发生的概率量。在此框架内，任何假设的收益水平都可以被赋予一个发生概率，该概率基于样本的性质。

为说明目的，假设某项投资在给定期间的平均收益为10%，并且历史上这些收益的方差为0.16%，那么了解获得15%或更高收益的概率，或收益小于或等于8%的概率是多少，就很有意义。这些概率可以通过使用正态分布来评估，如下符号所示：$$P\left(X \geq 0.15 \mid \bar{R}_{p}=0.1, \sigma_{p}^{2}=0.0016\right)$$
$$P\left(X \leq 0.18 \mid \bar{R}_{p}=0.1, \sigma_{p}^{2}=0.0016\right)$$

通过将概率陈述标准化为$z$值：

$$P\left(z \geq \frac{0.15-0.1}{0.04}=1.25\right)$$
$$P\left(z \leq \frac{0.08-0.1}{0.04}=-0.5\right)$$

(23.9)

这些标准化值随后可以与标准正态分布表中查得的$z$值进行比较。对于$z \geq 1.25$，概率为$10.56\%$（$50\%-39.44\%$），对于$z=-0.5$，概率为$0.3085$。因此，该投资有$11.51\%$的概率获得$15\%$或更高的回报，有$30.85\%$的概率获得$8\%$或更低的回报。

使用正态分布进行概率陈述极其困难。鉴于所使用的回报数据是*事后*的，基于历史数据的正态分布预测能力有限。过去并不总能预测未来；因此，通过假设所考虑的证券处于静态状态，这个问题在一定程度上得到了缓解。然而，正如研究和常识所示，这个假设相当大胆，正态分布的使用应仅限于比较各种过去的组合回报。

正态分布的另一个困难是，如果样本分布以任何方式偏斜，标准差将无法正确反映均值两侧曲线下的等效面积。这个问题将在下一节通过应用**对数正态分布**来讨论和解决。如果一个变量的对数是正态分布的，则该变量是对数正态分布的。此外，Simkowitz 和 Beedles (1978) 讨论了偏度对投资组合分散化的影响。

#### 23.4.2 对数正态分布

上一节概述的描绘有效前沿的方法假设证券回报数据是正态分布的。实际上，大多数金融研究者会同意证券回报数据往往呈正偏态。由于假设回报分布的前两个矩（均值和方差）是重要的，这种偏度在使用马科维茨模型准确构建有效前沿时可能成为一个严重问题。

回报呈正偏态的一个原因是投资者无法损失超过其投资的$100\%$，这实际上为投资组合回报创造了一个下限。这被称为有限责任约束。但由于资本利得和股息可以想象是无限的，回报分布的上尾没有上限。可能回报的范围向正方向扩展，因此在用于构建统计估计时存在潜在的偏差。

如果回报分布显著偏斜，可以使用对数变换的持有期回报更准确地确定有效前沿。也就是说，对于持有期为$T$的证券$i$，其每个持有期回报$1+R_{iT}$通过计算其自然对数$\ln(1+R_{iT})$进行变换。对数变换将离散复利回报的数据集转换为连续复利回报。用于衡量回报的差分区间越大，离散时间回报的分布正偏态程度就越高；也就是说，如果回报分布中存在偏度，年度数据将比月度数据更正偏态，而月度数据又会比周度数据更偏态。

当回报率呈对数正态分布时，对数变换所隐含的连续复利实际上将消除原始回报数据中存在的任何正偏态。实际上，可以使用对数变换数据的均值和方差直接推导有效前沿。在这种情况下，假设效用函数使用连续回报和方差，然后对离散数据使用$\ln(1+R_{p})$变换。为了处理未变换的对数正态分布数据，Elton等人（1976）使用对数正态分布的均值和方差来推导有效前沿。换句话说，他们首先使用未变换数据的均值和方差描绘有效前沿，然后根据对数变换数据$\ln(1+R_{p})$确定$[E(1+R_{p}), \sigma(1+R_{p})]$有效前沿的子集。

使用对数变换还可以证明可以消除使用原始数据计算的有效前沿中最低回报部分中不太理想的组合。⁶ 然而，在进入示例之前，简要总结一下投资组合选择过程将是有用的。

### 23.4.3 计算有效前沿的数学方法⁷

马科维茨的投资组合选择模型是一种推导最优投资组合的数学方法，即满足以下条件的投资组合。

-   在给定预期回报水平下风险最小（最小方差投资组合）。
-   在给定风险水平下预期回报最大（有效投资组合）。
-   投资组合经理如何在现实世界中应用这些技术？

该过程通常从基金经理可用的证券池开始。这些证券将由共同基金的目标和宗旨决定。例如，管理专注于医疗保健股票的共同基金的投资组合经理将需要从医疗保健股票池中选择证券。这将通过限制可用证券的数量来大大减少基金经理的分析工作。

该过程的下一步是确定投资组合中每种证券的比例。为此，基金经理将首先为投资组合设定目标回报率。确定目标回报率后，基金经理可以确定每种证券的不同比例，以使投资组合达到该目标回报率。

该过程的最后一步是基金经理在给定目标回报率的情况下找到方差最小的投资组合。

遵循Elton等人（2014）以及Francis和Kim（2013）的方法，最优投资组合可以通过使用拉格朗日乘数在数学上获得。拉格朗日方法允许在目标函数受到某些约束时最小化或最大化目标函数。为了进行数学分析，我们需要计算投资组合的预期回报和方差。

投资组合分析的目标之一是在投资组合达到某个目标预期回报率，并且投资组合权重之和为一的条件下，最小化投资组合的风险或方差。该问题可以用数学表述为：

$$\text{Min } \sigma_p^2 = \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \sigma_{ij} \quad (23.10)$$

约束条件为

(i) $$\sum_{i=1}^{n} W_i E(R_i) = E^*$$，其中$E^*$是目标预期回报，以及

(ii) $$\sum_{i=1}^{n} W_i = 1.0$$。

第一个约束条件简单地表示投资组合的预期回报应等于投资组合经理确定的目标回报。第二个约束条件表示投资于投资组合的证券权重之和必须为一。

拉格朗日目标函数可以写为：

$$C = \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \text{Cov}(R_i, R_j) + \lambda_1 \left(1 - \sum_{i=1}^{n} W_i\right) + \lambda_2 \left[E^* - \sum_{i=1}^{n} W_i E(R_i)\right]$$

对于三种证券的情况，拉格朗日目标函数如下：

$$C = W_1^2 \sigma_1^2 + W_2^2 \sigma_2^2 + W_3^2 \sigma_3^2 + 2W_1 W_2 \sigma_{12} + 2W_1 W_3 \sigma_{13} + 2W_2 W_3 \sigma_{23} + \lambda_1(1 - W_1 - W_2 - W_3) + \lambda_2 E^* - W_1 E(R_1) - W_2 E(R_2) - W_3 E(R_3)$$

对(23.12)式中的每个变量$W_1$、$W_2$、$W_3$、$\lambda_1$、$\lambda_2$求偏导数，并将得到的五个方程设为零，即可得到在拉格朗日约束条件下风险最小化的解。我们可以得到以下方程。

$$\frac{\partial C}{\partial W_1} = 2W_1 \sigma_1^2 + 2W_2 \sigma_{12} + 2W_3 \sigma_{13} - \lambda_1 - \lambda_2 E(R_1) = 0$$
$$\frac{\partial C}{\partial W_2} = 2W_2 \sigma_2^2 + 2W_1 \sigma_{12} + 2W_3 \sigma_{23} - \lambda_1 - \lambda_2 E(R_2) = 0$$
$$\frac{\partial C}{\partial W_3} = 2W_3 \sigma_3^2 + 2W_1 \sigma_{13} + 2W_2 \sigma_{23} - \lambda_1 - \lambda_2 E(R_3) = 0$$
$$\frac{\partial C}{\partial \lambda_1} = 1 - W_1 - W_2 - W_3 = 0$$
$$\frac{\partial C}{\partial \lambda_2} = E^* - W_1 E(R_1) - W_2 E(R_2) - W_3 E(R_3) = 0$$

这个包含五个方程和五个未知数的方程组可以通过使用矩阵代数来求解。简而言之，这些方程的雅可比矩阵为

$$\begin{bmatrix} 2\sigma_{11} & 2\sigma_{12} & 2\sigma_{13} & -1 & -E(R_1) \\ 2\sigma_{21} & 2\sigma_{22} & 2\sigma_{23} & -1 & -E(R_2) \\ 2\sigma_{31} & 2\sigma_{32} & 2\sigma_{33} & -1 & -E(R_3) \\ 1 & 1 & 1 & 0 & 0 \\ E(R_1) & E(R_2) & E(R_3) & 0 & 0 \end{bmatrix} \times \begin{bmatrix} W_1 \\ W_2 \\ W_3 \\ \lambda_1 \\ \lambda_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 1 \\ E^* \end{bmatrix}$$

因此，可以在(23.13)式的矩阵方程AW = K两边同时左乘A的逆矩阵（记为$A^{-1}$）来求解W列向量。这是可能的，因为A和K矩阵中的所有值都是已知的或任意设定的。

第一个问题是系数矩阵的求逆。首先，推导矩阵A的行列式。接下来，在构建A的带符号的逆余子式矩阵后，将余子式除以行列式，得到原始矩阵的逆矩阵。最后，左乘投资权重的列向量。

### 示例 23.4

本示例重点关注2013年7月至2018年6月期间前三家工业公司——国际商业机器公司（IBM）、强生公司（JNJ）和摩根大通（JPM）——的回报和风险。所使用的数据列于表23.3中。所使用的每月每股价格数据可在附录23B中找到。

将表23.3中列出的数据和$E^* = 0.00193$代入上述矩阵，得到

$$\begin{bmatrix} 0.0451 & 0.0006 & 0.0014 & -1 & 0.0013 \\ 0.0019 & 0.0808 & 0.0019 & -1 & -0.0079 \\ 0.0014 & 0.0019 & 0.1163 & -1 & -0.0137 \\ 1 & 1 & 1 & 0 & 0 \\ -0.0013 & 0.0079 & 0.0137 & 0 & 0 \end{bmatrix} \times \begin{bmatrix} W_1 \\ W_2 \\ W_3 \\ \lambda_1 \\ \lambda_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 1 \\ 0.00193 \end{bmatrix}$$

当矩阵A被正确求逆并与K相乘后，得到解向量$A^{-1}K$：

#### 23.4.4 考虑卖空特殊调整的组合确定

表 23.3 三种证券的数据

| 公司 | $E(r_i)$ | $\sigma_i^2$ | $\text{Cov}(R_i, R_j)$ |
| :--- | :--- | :--- | :--- |
| IBM | -0.0013 | 0.0005 | $\sigma_{12} = 0.0003$ |
| JNJ | 0.0079 | 0.0016 | $\sigma_{23} = 0.0009$ |
| JPM | 0.0137 | 0.0034 | $\sigma_{13} = 0.0007$ |

$$
\begin{bmatrix} W \\ W_1 \\ W_2 \\ W_3 \\ \lambda_1 \\ \lambda_2 \end{bmatrix} = \begin{bmatrix} A^{-1}K \\ 0.7014 \\ 0.2168 \\ 0.0818 \\ 0.0301 \\ -1.4005 \end{bmatrix} \quad (23.15)
$$

公式 23.15 中给出的解由 Excel 得出，并列于附录 23A 中。已知有效组合权重为 0.7014、0.2168 和 0.0818，对应的目标期望收益 $E(R_p)$，可以通过将这些数值代入公式 (23.2) 来推导有效组合的方差。对方差开方得到标准差后，就可以绘制各种风险-收益组合，并如上一节图 23.8 所示描绘出有效前沿。将此图与通过图解法推导出的有效前沿进行比较可以看出，两者的结果几乎相同。

此外，我们可以通过改变目标收益率的值来进行敏感性分析。例如，如果我们设定一个更高的目标收益率，比如 $E^* = 0.01$，则可以计算出最优权重如下：
$$
W_1 = 0.0759, W_2 = 0.4420, \text{ and } W_3 = 0.4820
$$
在追求更高目标收益率时，预期收益率较高的证券所占权重也会更高。进而，如果我们设定的目标收益率甚至高于最盈利证券的收益率，例如 $E^* = 0.015$，则可以计算出
$$
W_1 = -0.3115, W_2 = 0.5816, \text{ and } W_3 = 0.7300
$$
这些结果表明，当目标收益率极高时，我们甚至可能需要卖空预期收益率非常低的证券。

在附录 23A 中，我们将使用附录 22D 中强生公司（JNJ）、IBM 和卡特彼勒公司（CAT）的数据，展示如何使用 Excel 程序计算这三家公司的最优权重。此外，在该附录中，我们还针对目标收益率的变化进行了最优权重确定的敏感性分析。

通过使用 Lintner (1965) 提出的卖空定义，可以对有效前沿的计算过程进行修改。Lintner 将卖空定义为投入一笔与卖空证券价值相等的资金。因此，对于卖空者而言，卖空是一种资金使用而非资金来源。投资者投入卖空的资金加上投入做多的资金，必须等于原始投资额。做空资金的比例为 $|X_i|$，因为 $X_i < 0$。因此，关于个股权重的最小化问题中的约束条件需要进行修正以包含这一事实。此外，最终的组合权重（矩阵求逆的输出）必须重新调整，使得所有权重的绝对值之和等于1。通过这种方式定义卖空，有效前沿就不会无限延伸（如图 23.8(a) 所示），而会类似于图 23.8(b) 中的有效前沿。

本节分析使用强生公司（JNJ）、IBM 和波音公司（BA）的月度回报率。样本期间为 2001 年 1 月至 2007 年 9 月。马科维茨模型通过使用约束优化程序最小化组合方差来确定最优资产配置：
$$
\text{Min Var}(R_p) = \sum_{i=1}^3 \sum_{j=1}^3 W_i W_j \sigma_{ij}. \quad (23.16)
$$
约束条件为

(i) $\sum_{i=1}^3 W_i E(R_i) = E^*$,

(ii) $\sum_{i=1}^3 |W_i| = 1.0$,

其中 $E^*$ 是投资者期望的收益率，权重的绝对值 $|W_i|$ 允许给定的 $W_i$ 为负（卖空），但保持所有资金都被投入或其总和为1的要求。

拉格朗日函数为
$$
\text{Min } L = \sum_{i=1}^n \sum_{j=1}^n W_i W_j + \lambda_1 \sum_{i=1}^n [W_i E(R_i) - E^*] + \lambda_2 \left( \sum_{i=1}^n W_i - 1 \right) \quad (23.17)
$$
使用 IBM、JNJ 和 JPM，将构建一个三证券组合并求解其最优权重。

| 公司 | $E(r_i)$ | $\sigma_i^2$ | $\text{Cov}(R_i, R_j)$ |
| :--- | :--- | :--- | :--- |
| IBM | -0.0013 | 0.0005 | $\sigma_{12}=0.0003$ |
| JNJ | 0.0079 | 0.0016 | $\sigma_{23}=0.0009$ |
| JPM | 0.0137 | 0.0034 | $\sigma_{13}=0.0007$ |

将这些值代入矩阵：
$$
\begin{bmatrix} 0.0451 & 0.0006 & 0.0014 & 0.0013 & 1 \\ 0.0019 & 0.0808 & 0.0019 & -0.0079 & 1 \\ 0.0014 & 0.0019 & 0.1163 & -0.0137 & 1 \\ -0.0013 & 0.0079 & 0.0137 & 0 & 0 \\ 1 & 1 & 1 & 0 & 0 \end{bmatrix} \times \begin{bmatrix} W_1 \\ W_2 \\ W_3 \\ \lambda_1 \\ \lambda_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ E^* \\ 1 \end{bmatrix} \quad (23.18)
$$
并设定 $E^*=0.022$。

使用单位矩阵法求解，可以得到三种证券的权重：
$$
W_{IBM} = -0.8541
$$
$$
W_{JNJ} = 0.7769
$$
$$
W_{JPM} = 1.0772
$$
通过以下关系重新调整这些权重，以满足第二个约束条件，即所有权重的绝对值之和等于1：
$$
W_{|A|} = \frac{|A|}{|A| + |B| + |C|} \quad (23.19)
$$
调整后的绝对权重为
$$
W_{IBM} = \frac{0.8541}{0.8541 + 0.7769 + 1.0772} = 0.3154
$$
$$
W_{JNJ} = \frac{0.7769}{0.8541 + 0.7769 + 1.0772} = 0.2869
$$
$$
W_{JPM} = \frac{1.0772}{0.8541 + 0.7769 + 1.0772} = 0.3978
$$
并且
$$
W_{IBM} + W_{JNJ} + W_{JPM} = 1
$$
该组合的收益率为
$$
\bar{R}_p = 0.3154 \times -0.0013 + 0.2869 \times 0.0079 + 0.3978 \times 0.0137 = 0.0073
$$
方差为：
$$
\begin{aligned}\sigma_p^2 &= (0.3154)^2 \times 0.0226 + (0.2869)^2 \times 0.0404 + (0.3978)^2 \times 0.0581 + 2 \times 0.3153 \times 0.2869 \ &\quad \times 0.0003 + 2 \times 0.3154 \times 0.3978 \times 0.0007 + 2 \times 0.2869 \times 0.3978 \times 0.0009 \ &= 0.0152\end{aligned}
$$

#### 23.4.5 不考虑卖空的组合确定

可以通过增加第三个约束条件来修改所研究的最小化问题，以包含禁止卖空的限制：
$$
W_i \geq 0, \quad i=1, \dots, N. \quad (23.20)
$$
添加这个非负性约束排除了权重为负值的可能性（即禁止卖空）。现在的问题是一个二次规划问题，与迄今为止解决的问题类似，只是最优组合可能落在不可行区域。在这种情况下，需要选择满足所有约束条件的次优组合。这种情况的一个示例如图 23.9 所示。

在图 23.9a 中，最优组合位于权重 $W_i^*$ 为正的区域，因此满足约束条件 $W_i^* \geq 0$。在图 23.9b 中，所示最优组合 $W_i^*$ 落在 $W_1$ 为负的区域，因此不满足约束条件。次优组合由 $B$ 表示，这就是满足非负性约束的问题解。最近，Lewis (1988) 为组合选择问题开发了一种简单算法。他的方法基于马科维茨临界线法在求解二次规划问题时的迭代应用。在图 23.9a、b 中，纵轴定义为 $(\bar{R}_p - R_f)/\sigma_p$，即夏普业绩指标，可被视为组合选择的目标函数。

### 23.5 总结

本章重点介绍了马科维茨模型的基础，以及通过创建不同风险和收益的有效组合来推导有效前沿。已经证明，只要构成证券之间不存在完全正相关，投资者就可以通过组合多元化来提高期望效用。相关性越低，收益增加的程度越大；包含的证券数量越多，收益增加的程度也越大。

马科维茨模型可用于开发有效前沿，该前沿描绘了与给定风险水平相匹配的最大收益的最优组合。同时，该前沿显示了在给定收益下风险最低的主导组合。本章包含了通过图形法以及微积分与矩阵代数相结合的方法（考虑和不考虑卖空）求解有效前沿的方法。

### 附录 23A：计算强生公司、IBM 和卡特彼勒公司最优权重的 Excel 程序

### 步骤 1

使用附录 22D 中强生公司（JNJ）、IBM 和卡特彼勒公司（CAT）的数据，我们拥有每家公司的月度预期收益、月度标准差和协方差。我们的样本包含从 2016 年 1 月 1 日到 2021 年 3 月 1 日的 63 个月度数据。

## 附录 23A：IBM、JNJ 与 CAT 的最优投资组合权重

利用附录 22D 中列出的信息，我们可以得到下表。

表：三种证券的数据

| 公司 | E(r_i) | σ_i^2 | Cov(R_i, R_j) |
| :--- | :--- | :--- | :--- |
| IBM | 0.0064 | 0.0051 | σ_12 = 0.0015 |
| JNJ | 0.0105 | 0.0024 | σ_23 = 0.0009 |
| CAT | 0.0236 | 0.0053 | σ_13 = 0.0026 |

### 第 2 步

这三家公司中，预期收益率最低的是 IBM，其预期收益率值为 0.0064。预期收益率最高的是 CAT，其预期收益率值为 0.0236。我们可以假设一个期望收益率 E* = 0.015。

将上表列出的数据和 $E^* = 0.015$ 代入矩阵，我们可以得到

```
$$
\begin{bmatrix}
0.1427 & 0.0030 & 0.0052 & -1 & -0.0064 \\
0.0030 & 0.0981 & 0.0018 & -1 & -0.0105 \\
0.0052 & 0.0018 & 0.1456 & -1 & -0.0236 \\
1 & 1 & 1 & 0 & 0 \\
0.0064 & 0.0105 & 0.0236 & 0 & 0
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
0.015
\end{bmatrix}
\quad (23.21)
$$
```

### 第 3 步

根据公式 23.13，我们有

```
$$
\begin{bmatrix}
2\sigma_{11} & 2\sigma_{12} & 2\sigma_{13} & -1 & -E(R_1) \\
2\sigma_{21} & 2\sigma_{22} & 2\sigma_{23} & -1 & -E(R_2) \\
2\sigma_{31} & 2\sigma_{32} & 2\sigma_{33} & -1 & -E(R_3) \\
1 & 1 & 1 & 0 & 0 \\
E(R_1) & E(R_2) & E(R_3) & 0 & 0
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
E^*
\end{bmatrix}
$$
```

使用公式 23.13 的逆矩阵，我们得到

```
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
2\sigma_{11} & 2\sigma_{12} & 2\sigma_{13} & -1 & -E(R_1) \\
2\sigma_{21} & 2\sigma_{22} & 2\sigma_{23} & -1 & -E(R_2) \\
2\sigma_{31} & 2\sigma_{32} & 2\sigma_{33} & -1 & -E(R_3) \\
1 & 1 & 1 & 0 & 0 \\
E(R_1) & E(R_2) & E(R_3) & 0 & 0
\end{bmatrix}^{-1}
\times
\begin{bmatrix}
0 \\
0 \\
0 \\
1 \\
E^*
\end{bmatrix}
$$
```

将所有信息合并到 Excel 计算中，我们可以得到每家公司的有效投资组合权重。

|   | A         | B        | C        | D  | E        | F | G         | H | I         |
|---|-----------|----------|----------|----|----------|---|-----------|---|-----------|
|11 | 矩阵 A    |          |          |    |          |   | 矩阵 K    |   | 矩阵 W    |
|12 | 0.14268   | 0.003075 | 0.0052   | -1 | -0.0064  |   | 0         |   | W1        |
|13 | 0.003075  | 0.098115 | 0.005107 | -1 | -0.01046 |   | 0         |   | W2        |
|14 | 0.005107  | 0.001757 | 0.145552 | -1 | -0.0236  |   | 0         |   | W3        |
|15 | 1         | 1        | 1        | 0  | 0        |   | 1         |   | lambda 1  |
|16 | 0.006401  | 0.010459 | 0.023596 | 0  | 0        |   | 0.015     |   | lambda 2  |
|   |           |          |          |    |          |   |           |   |           |
|19 | A 的逆矩阵|          |          |    |          |   | 矩阵 W    |   |           |
|20 | 3.154249  | -4.12871 | 0.974459 | 0.81632 | -40.4087 |   | 0.21019  |   |           |
|21 | -4.12871  | 5.404212 | -1.2755  | 0.727683 | -23.2315 |   | 0.37921  |   |           |
|22 | 0.974459  | -1.2755  | 0.301045 | -0.544   | 63.64017 |   | 0.4106   |   |           |
|23 | -0.82124  | -0.72125 | 0.542484 | 0.186466 | -10.9118 |   | 0.022789 |   |           |
|24 | 41.19089  | 22.20762 | -63.3985 | -11.0274 | 844.5425 |   | 1.640729 |   |           |

```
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
0.2102 \\
0.3792 \\
0.4106 \\
0.0228 \\
1.9407
\end{bmatrix}
\quad (23.22)
$$
```

根据公式 23.22，我们可知 JNJ、IBM 和 CAT 的最优权重分别为 0.2102、0.3792 和 0.4106。

此外，我们可以通过改变目标收益率的数值来进行敏感性分析。例如，如果我们将目标收益率设定得更低，$E^* = 0.01$，那么 $W_1$、$W_2$ 和 $W_3$ 的最优权重将分别为 0.4122、0.4954 和 0.0924。如果我们将目标收益率设定得更高，$E^* = 0.023$，那么 $W_1$、$W_2$ 和 $W_3$ 将分别为 $-0.1131$、0.1934 和 0.9197。

用于本附录的详细 Excel 程序可以在 Lee et al. (2016) 中找到。在下一个附录中，我们将展示如何使用图形分析法来计算 IBM、JNJ 和 JPM 的最优权重。

### 附录 23B：马科维茨投资组合选择模型中的图形分析：三种证券的实证解

本附录中描述的通过图形法寻找有效前沿的过程最初由 Markowitz (1952) 提出。Alexander 和 Francis (1986) 对此主题进行了详细讨论。为了便于进行一个现实的示例分析，我们使用了从 IBM、JNJ 和 JPM 在 2013 年 7 月至 2018 年 6 月期间的一组月度收益率中获取的实际数据。所使用的数据列于表 23.4。利用历史数据，我们可以得到如表 23.3 所示的 IBM、JNJ 和 JPM 的预期月度收益率、方差和协方差。我们同时采用图形分析法和数学分析法来获得实证解。

表 23.4 IBM、JNJ 和 JPM 的调整后价格（2013 年 7 月– 2018 年 6 月）

| 日期 | IBM | JNJ | JPM | 日期 | IBM | JNJ | JPM |
|---|---|---|---|---|---|---|---|
| 2013/7/1 | 158.0662 | 75.43977 | 45.59301 | 2016/2/1 | 111.0931 | 97.57764 | 55.08128 |
| 2013/8/1 | 161.8096 | 81.65747 | 49.46898 | 2016/3/1 | 120.8047 | 100.9686 | 55.39945 |
| 2013/9/3 | 152.7772 | 75.82388 | 44.73557 | 2016/4/1 | 137.1224 | 102.8238 | 56.02644 |
| 2013/10/1 | 154.787 | 76.74516 | 45.46177 | 2016/5/2 | 130.6044 | 106.1762 | 60.13674 |
| 2013/11/1 | 148.849 | 81.92174 | 46.28145 | 2016/6/1 | 139.7651 | 106.9627 | 61.92793 |
| 2013/12/2 | 148.1872 | 83.29762 | 50.22123 | 2016/7/1 | 139.6185 | 115.0338 | 58.2012 |
| 2014/1/2 | 154.9085 | 80.42622 | 51.6409 | 2016/8/1 | 147.958 | 118.9318 | 60.61437 |
| 2014/2/3 | 144.3631 | 76.67128 | 48.18102 | 2016/9/1 | 147.4704 | 113.6912 | 63.85411 |
| 2014/3/3 | 154.6915 | 81.47659 | 49.8666 | 2016/10/3 | 145.6864 | 113.4334 | 63.18907 |
| 2014/4/1 | 163.2883 | 87.15396 | 53.82328 | 2016/11/1 | 141.231 | 110.1204 | 66.00257 |
| 2014/5/1 | 162.474 | 89.45874 | 49.74346 | 2016/12/1 | 149.0694 | 107.0745 | 78.271 |
| 2014/6/2 | 156.7997 | 91.55177 | 49.41315 | 2017/1/3 | 155.9436 | 111.3621 | 83.47694 |
| 2014/7/1 | 157.3571 | 94.86723 | 51.7543 | 2017/2/1 | 162.5661 | 108.853 | 81.74485 |
| 2014/8/1 | 159.7214 | 89.51769 | 50.77442 | 2017/3/1 | 171.0527 | 119.8599 | 90.06849 |
| 2014/9/2 | 162.7131 | 93.24455 | 53.64217 | 2017/4/3 | 164.0488 | 120.6631 | 84.21787 |
| 2014/10/1 | 158.9841 | 94.09257 | 53.73206 | 2017/5/1 | 149.3268 | 119.3567 | 84.74188 |
| 2014/11/3 | 139.6091 | 96.94329 | 55.09868 | 2017/6/1 | 144.9284 | 125.4475 | 80.8484 |
| 2014/12/1 | 138.1529 | 98.09224 | 54.30224 | 2017/7/3 | 147.6908 | 129.4608 | 90.77698 |
| 2015/1/2 | 138.5976 | 94.90512 | 56.91961 | 2017/8/1 | 137.9321 | 129.0809 | 91.05102 |
| 2015/2/2 | 132.2689 | 91.55457 | 50.52538 | 2017/9/1 | 138.2191 | 128.4512 | 89.74931 |
| 2015/3/2 | 138.2091 | 94.3808 | 56.26378 | 2017/10/2 | 140.6941 | 128.6375 | 94.77997 |
| 2015/4/1 | 137.0895 | 90.65933 | 54.96896 | 2017/11/1 | 147.7643 | 137.225 | 99.35055 |
| 2015/5/1 | 149.5686 | 91.55539 | 58.32488 | 2017/12/1 | 149.9486 | 138.0654 | 103.1604 |
| 2015/6/1 | 148.8097 | 92.14014 | 60.58966 | 2018/1/2 | 149.4544 | 137.3256 | 106.2712 |
| 2015/7/1 | 143.8343 | 90.69412 | 62.82223 | 2018/2/1 | 157.351 | 138.1048 | 115.6519 |
| 2015/8/3 | 138.7801 | 92.12171 | 63.24679 | 2018/3/1 | 150.4954 | 126.343 | 112.2477 |
| 2015/9/1 | 125.7988 | 85.46677 | 56.71261 | 2018/4/2 | 146.836 | 123.643 | 106.7259 |
| 2015/10/1 | 126.6011 | 86.46911 | 56.68491 | 2018/5/1 | 141.8753 | 125.0823 | 108.1921 |
| 2015/11/2 | 123.7621 | 94.82182 | 60.92373 | 2018/6/1 | 140.4328 | 121.26 | 107.8141 |
| 2015/12/1 | 125.7328 | 95.69846 | 62.84793 | 2018/6/29 | 138.2068 | 121.34 | 103.6368 |
| 2016/1/4 | 120.9894 | 93.9408 | 59.53569 | | | | |**图形化分析**。要开始图形化构建有效前沿，有必要将由三种证券构成的组合所涉及的三维问题，转换为一个二维问题，方法是将第三种证券隐含为其他两种证券的函数。为此必须注意到，由于三种证券的权重之和等于1，因此隐含着：

$$W_3 = 1 - W_1 - W_2 \quad (23.23)$$

此外，可以将上述关系代入公式 (23.23)：

$$E(R_p) = W_1E(R_1) + W_2E(R_2) + W_3E(R_3) \\ = W_1E(R_1) + W_2E(R_2) + (1 - W_1 - W_2)E(R_3) \\ = W_1E(R_1) + W_2E(R_2) + E(R_3) - W_1E(R_3) - W_2E(R_3) \\ = [E(R_1) - E(R_3)]W_1 + [E(R_2) - E(R_3)]W_2 + E(R_3) \quad (23.24)$$

最后，代入第一和第二种证券的值，得到

$$E(R_p) = (-0.0013 - 0.0147)W_1 + (0.0079 - 0.0147)W_2 + 0.0147 \\ = -0.016W_1 - 0.0068W_2 + 0.0147 \quad (23.25)$$

如公式 (23.25) 所示，这是一个关于两个变量的线性函数，因此很容易图形化。因为给定某个组合收益率水平，该函数将共同解出证券1和证券2的权重，从而间接解出了证券3的权重。

公式 (23.2) 所示的方差公式也以类似方式转换，代入公式 (23.23) 如下：

$$\sigma_p^2 = \sum_{i=1}^{3}\sum_{j=1}^{3} W_i W_j Cov(R_i, R_j) = Var(R_p) \\ = W_1^2\sigma_{11} + W_2^2\sigma_{22} + W_3^2\sigma_{33} + 2W_1W_2\sigma_{12} + 2W_1W_3\sigma_{13} \\ + 2W_2W_3\sigma_{23} \\ = W_1^2\sigma_{11} + W_2^2\sigma_{22} + (1 - W_1 - W_2)^2\sigma_{33} + 2W_1W_2\sigma_{12} \\ + 2W_1(1 - W_1 - W_2)\sigma_{13} + 2W_2(1 - W_1 - W_2)\sigma_{23} \\ = (\sigma_{11} + \sigma_{33} - 2\sigma_{13})W_1^2 + (2\sigma_{33} + 2\sigma_{12} - 2\sigma_{13} - 2\sigma_{23})W_1W_2 \\ + (\sigma_{22} + \sigma_{33} - 2\sigma_{23})W_2^2 + (-2\sigma_{33} + 2\sigma_{13})W_1 \\ + (-2\sigma_{33} + 2\sigma_{13})W_2 + \sigma_{33} \quad (23.26)$$

代入表23.3中三种证券的协方差和方差：

$$\sigma_p^2 = [0.0226 + 0.0581 - 2(0.0007)]W_1^2 \\ + [2(0.0581) + 2(0.0003) - 2(0.0007) - 2(0.0009)]W_1W_2 \\ + [0.0404 + 0.0581 - 2(0.0009)]W_2^2 \\ + [-2(0.0581) + 2(0.0007)]W_1 \\ + [-2(0.0581) + 2(0.0007)]W_2 + 0.0581 \\ = 0.0793W_1^2 + 0.1136W_1W_2 + 0.0967W_2^2 - 0.1148W_1 \\ - 0.1148W_2 + 0.0581 \quad (23.27)$$

## 最小风险组合。

图形解法的一部分是确定最小风险组合。对公式 (23.26) 关于直接求解的权重因子求标准偏导数，如下所示：

$$\frac{\partial \sigma_p^2}{\partial W_1} = 2(\sigma_{11} + \sigma_{33} - 2\sigma_{13})W_1 + (2\sigma_{33} + 2\sigma_{12} - 2\sigma_{13} - 2\sigma_{23})W_2 + (-2\sigma_{33} + 2\sigma_{13}) = 0$$

$$\frac{\partial \sigma_p^2}{\partial W_2} = (2\sigma_{33} + 2\sigma_{12} - 2\sigma_{13} - 2\sigma_{23})W_1 + 2(\sigma_{22} + \sigma_{33} - 2\sigma_{23})W_2 + (2\sigma_{23} - 2\sigma_{33}) = 0$$

当这两个偏导数被设为零并求解未知的权重因子时，就得到了最小风险组合。使用表23.3中的数值：

$$\frac{\partial \sigma_p^2}{\partial W_1} = 2 \times [0.0226 + 0.0581 - 2 \times 0.0007]W_1 + (2 \times 0.0581 + 2 \times 0.0003 - 2 \times 0.0007 - 2 \times 0.0009)W_2 + (-2 \times 0.0581 + 2 \times 0.0007) = 0.1586W_1 + 0.1136W_2 - 0.1148 = 0$$

$$\frac{\partial \sigma_p^2}{\partial W_2} = (2 \times 0.0581 + 2 \times 0.0003 - 2 \times 0.0007 - 2 \times 0.0009)W_1 + 2(0.0404 + 0.0581 - 2 \times 0.0009)W_2 + (2 \times 0.0009 - 2 \times 0.0581) = 0.1136W_1 + 0.1934W_2 - 0.1144 = 0$$

联立求解这两个方程，即可得到最小风险组合的权重。该方差代表了给定这些股票的方差和协方差数据下可实现的最低组合方差水平。这可以用图23.6中的点 $V$ 来表示。这个解是一个代数练习，得出 $W_1 = 1.2176$ 和 $W_2 = 0.6894$，因此，通过公式 (23.23)，$W_3 = -0.907$。

### 等预期收益率线。

现在方差和收益率公式已经推导出来，是时候完成图形绘制过程了。首先，在给定各种预期收益率水平下，必须描绘出**等预期收益率函数线**。**等预期收益率线**是线上每一点具有相同预期收益率的直线。利用公式 (23.25)，指定三个任意收益率：0.0082, 0.01008, 0.01134。然后将这三个收益率分别设为公式 (23.25) 的等式右边，通过将 $W_1$ 设为零或其他值来求解 $W_2$，现在可以进行绘图了。例如，如果 $W_2 = 0$ 且 $E(R_p) = 0.0080$，则 $W_1$ 可以按如下方式求解（最终结果见表23.5）。

$$0.008 = -0.0033W_1 - 0.0063(0) + 0.0113$$
$$0.0033W_1 = 0.0113 - 0.008 = 0.0033$$
$$W_1 = 1.0000$$

类似地，计算其他点并列在表23.5中。可以在这些点之间连线，以构建各种等预期收益率函数线。可能的收益率函数有很多，但图23.10中只显示了基于表23.5所列数据的这三条线（$IR_1$、$IR_2$ 和 $IR_3$）。在图23.10中，纵轴和横轴分别代表 $W_1$ 和 $W_2$。

| $W_2$ | 目标收益率 | | |
|---|---|---|---|
| | 0.008 | 0.010 | 0.012 |
| | $W_1$ | $W_1$ | $W_1$ |
| -1.0 | 2.9091 | 2.3030 | 1.6970 |
| -0.5 | 1.9545 | 1.3485 | 0.7424 |
| 0.0 | 1.0000 | 0.3939 | -0.2121 |
| 0.5 | 0.0455 | -0.5606 | -1.1667 |
| 1.0 | -0.9091 | -1.5152 | -2.1212 |

![](img/3d43132fc434376ae4bad2f2bc63ca59_614_0.png)

图23.10 等收益线

表23.6 沿等收益线的组合方差

| $W_2$ | 0.0082 | | 0.0100 | | 0.0120 | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | $W_1$ | 方差 | $W_1$ | 方差 | $W_1$ | 方差 |
| -1.0000 | 2.9091 | 0.0284 | 2.3030 | 0.0173 | 1.6970 | 0.0130 |
| -0.7500 | 2.4318 | 0.0184 | 1.8258 | 0.0103 | 1.2197 | 0.0092 |
| -0.5000 | 1.9545 | 0.0107 | 1.3485 | 0.0058 | 0.7424 | 0.0077 |
| -0.4713 | 1.8998 | 0.0100 | 1.2937 | 0.0054 | 0.6876 | 0.0077* |
| -0.2500 | 1.4773 | 0.0054 | 0.8712 | 0.0036 | 0.2652 | 0.0086 |
| -0.1455 | 1.2778 | 0.0039 | 0.6717 | 0.0034* | 0.0657 | 0.0097 |
| 0.0000 | 1.0000 | 0.0025 | 0.3939 | 0.0038 | -0.2121 | 0.0119 |
| 0.1803 | 0.6558 | 0.0019* | 0.0497 | 0.0054 | -0.5563 | 0.0158 |
| 0.2500 | 0.5227 | 0.0020 | -0.0833 | 0.0063 | -0.6894 | 0.0176 |
| 0.5000 | 0.0455 | 0.0038 | -0.5606 | 0.0113 | -1.1667 | 0.0257 |
| 0.7500 | -0.4318 | 0.0081 | -1.0379 | 0.0187 | -1.6439 | 0.0361 |
| 1.0000 | -0.9091 | 0.0147 | -1.5152 | 0.0284 | -2.1212 | 0.0490 |

* 注：下划线标注的方差表示最小方差组合

图23.10的等预期收益率线上，每一个点都代表三种证券的不同权重组合。现在的问题是确定位于等预期收益率线上且方差最低的组合。表23.6显示了我们沿等预期收益率线移动时的组合方差。例如，沿着与预期收益率0.80%相关的等预期收益率线移动，注意最小方差组合对应着证券2的权重为0.1803，证券1的权重为0.6558。

### 等方差椭圆。

从表23.6可以看出，最小方差组合可以通过沿等预期收益率线移动直到找到最小方差组合来确定。为了更直观地理解这一点，可以考察当证券1和证券2的比例变化时组合的方差。绘制这些点的图将允许描绘出等方差椭圆族。**等方差椭圆**是曲线上每一点都具有相同方差的椭圆。应当注意，椭圆是一个具有共同中心和方向的蛋形点集。最小风险组合方差是所有可能椭圆的中心，因为它具有最小风险。因此，找到这个最小风险值将是理想的，因为这三种证券的任何其他权重组合都不会产生更低的风险。公式 (23.29) 的解已经确定，与最小风险组合相关的权重为 $W_1 = 0.3857$，$W_2 = 0.2810$，以及 $W_3 = 0.3333$。将此信息代入公式 (23.2)，最小风险组合的方差为 $W_1$。

## 表 23.7 给定 $W_2$ 和 $Var(R_p)$ 时不同的 $W_1$ 值

| $W_2$ | $Var(R_p)$ | $b$ | $b^2$ | $c$ | $4ac$ | $W_{11}$ | $W_{12}$ |
|---|---|---|---|---|---|---|---|
| 0.14 | 0.0019 | -0.013044 | 0.000170 | 0.004522 | 0.000170 | 0.711205 | 0.676454 |
| 0.16 | 0.0019 | -0.012736 | 0.000162 | 0.004300 | 0.000162 | 0.716669 | 0.638223 |
| 0.18 | 0.0019 | -0.012428 | 0.000154 | 0.004088 | 0.000154 | 0.706925 | 0.615203 |
| 0.20 | 0.0019 | -0.012120 | 0.000147 | 0.003888 | 0.000146 | 0.689362 | 0.600000 |
| 0.22 | 0.0019 | -0.011812 | 0.000140 | 0.003699 | 0.000139 | 0.663195 | 0.593401 |
| -0.20 | 0.0034 | -0.018280 | 0.000334 | 0.008548 | 0.000321 | 1.162299 | 0.782382 |
| 0.00 | 0.0034 | -0.015200 | 0.000231 | 0.004900 | 0.000184 | 1.172396 | 0.444625 |
| 0.20 | 0.0034 | -0.012120 | 0.000147 | 0.002388 | 0.000090 | 1.046640 | 0.242722 |
| 0.40 | 0.0034 | -0.009040 | 0.000082 | 0.001012 | 0.000038 | 0.832359 | 0.129343 |
| 0.60 | 0.0034 | -0.005960 | 0.000036 | 0.000772 | 0.000029 | 0.452575 | 0.181467 |
| -0.6 | 0.0077 | -0.024440 | 0.000597 | 0.014952 | 0.000562 | 1.615217 | 0.984783 |
| -0.2 | 0.0077 | -0.018280 | 0.000334 | 0.004248 | 0.000160 | 1.674858 | 0.269823 |
| 0.2 | 0.0077 | -0.012120 | 0.000147 | -0.001912 | -0.000072 | 1.431458 | -0.142096 |
| 0.6 | 0.0077 | -0.005960 | 0.000036 | -0.003528 | -0.000133 | 1.006820 | -0.372777 |
| 1.0 | 0.0077 | 0.000200 | 0.000000 | -0.000600 | -0.000023 | 0.242231 | -0.263508 |

$$Var(R_p) = \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j Cov(R_i R_j) = W_1^2 \sigma_{11} + W_2^2 \sigma_{22} + W_3^2 \sigma_{33} + 2W_1W_2\sigma_{12} + 2W_2W_3\sigma_{23} + 2W_1W_3\sigma_{13} = (0.6558)^2(0.0025) + (0.1803)^2(0.0071) + (0.1639)^2(0.0083) + 2(0.6558)(0.1803)(0.0007) + 2(0.1803)(0.1639)(0.0006) + 2(0.6558)(0.1639)(0.0007) = 0.0019$$

请注意，最小风险投资组合的方差可用作绘制等方差椭圆的基准。其可以通过取方程 (23.25) 并保持其中一个权重（如 $W_2$）为常数来完成。将 $Var(R_p)$ 移到方程右侧，并注意到该方程是二次形式，可以使用二次公式求解：

$$W_1 = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}, \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad (23.30)$$

其中

-   $a = \text{所有 } W_1^2 \text{ 的系数}$;
-   $b = \text{所有 } W_1 \text{ 的系数}$; 和
-   $c = \text{所有不乘以 } W_1 \text{ 或 } W_1^2 \text{ 的系数}$.

或

-   $a = \sigma_{11} + \sigma_{33} - 2\sigma_{13}$;
-   $b = (2\sigma_{33} + 2\sigma_{12} - 2\sigma_{13} - 2\sigma_{23})W_2 - 2\sigma_{33} + 2\sigma_{13}$; 和
-   $c = (\sigma_{22} + \sigma_{33} - 2\sigma_{23})W_2^2 + (-2\sigma_{33} + 2\sigma_{23})W_2 + \sigma_{33} - Var(R_p)$.

将表 23.4 中的数据代入方程 (23.26) 可得

$$Var (R_p) = 0.0094W_1^2 + 0.0154W_1W_2 + 0.0142W_2^2 - 0.0152W_1 - 0.0152W_2 + 0.0083$$
$$0 = 0.0094W_1^2 + 0.0154W_1W_2 + 0.0142W_2^2 - 0.0152W_1 - 0.0152W_2 + 0.0083 - Var(R_p)$$

其中

-   $a = 0.0094$;
-   $b = 0.0154W_2 - 0.0152$; 和
-   $c = 0.0142W_2^2 - 0.0152W_2 + 0.0083 - Var (R_p)$.

将这些表达式代入二次公式：

$$W_1 = \frac{-(0.0154W_2 - 0.0152) \pm \sqrt{b^2 - 4ac}}{2(0.0094)} \quad \quad \quad \quad \quad \quad \quad \quad \quad (23.31)$$

其中

$$b^2 = (0.0154W_2 - 0.0152)^2$$
$$4ac = 4[(0.0094)[0.0142W_2^2 - 0.0152W_2 + 0.0083 - Var(R_p)]]$$

这是针对给定投资组合方差和第二种证券权重（$W_2$）求解 $W_1$ 的两个点（$W_{11} \text{ 和 } W_{12}$）的解。选择 $Var(R_p)$ 的水平时，最好选择略大于最小风险值的值。

这确保了可能投资组合的计算，因为这三种证券的任何投资组合的风险都不可能低于此值。此外，初始选择接近最小风险投资组合 $W_2$ 的值将是可取的。

总之，方程 (23.31) 可用于构建任意 $W_2$ 下给定 $\text{Var}(R_p)$ 的等方差椭圆。通过结合考虑等期望收益线和等方差椭圆，可以识别出在给定预期收益率下具有最小方差的有效投资组合。如上一节所述，此任务可以由计算机完成。要获得有效投资组合的权重，必须将以下指令集输入计算机。

找到使投资组合方差最小化的投资组合权重，目标是满足目标预期收益率约束。在本例中，目标收益率分别为 0.82%、1.008% 或 1.1134%。投资组合中所有股票的投资组合权重之和必须等于一。从数学上讲，此指令定义在方程 (23.24) 中。

三种证券投资组合的预期收益和方差分别定义在方程 (23.25) 和 (23.27) 中。应将表 23.6 中定义的估计预期收益、方差和协方差输入计算机进行估计。

以 $E(R_p) = 0.80\%$ 为例，$W_1 = 0$ 且 $W_2 = 0.5238$。根据关系，$W_3 = 1 - W_1 - W_2 = 1 - 0 - 0.5238 = 0.4762$。换句话说，点 $H$ 代表了三只股票的投资组合权重。计算机将权重、方差和协方差（列于表 23.4）代入方程 (23.27) 以获得投资组合方差。计算出与点 $H$ 权重一致的投资组合方差。计算机现在沿着 0.80% 等期望收益线向东北或西南方向移动某个预定距离。通过这种搜索，确定与 0.82% 等期望收益线相关的最小方差为 0.0019，如表 23.6 所示。通过类似程序，确定与 1% 和 1.20% 等期望收益线相关的最小方差分别为 0.0034 和 0.0077。当确定了与预定义等期望收益相关的最小方差后，也计算了与表 23.4 所示数据相对应的、预期收益等于 1% 和 1.20% 的最优权重。这些结果列于表 23.6。

使用与等期望收益（0.80%、1% 和 1.20%）相关的最小方差，可以绘制三个等方差椭圆，记为 $IV_1, IV_2, \text{ 和 } IV_3$。当 $\text{Var}(R_p) = 0.0182$ 且 $W_2 = 0.3$ 时，上文方程 (23.31) 中的二次公式得出两个根。

$$W_{11} = \frac{-(0.0730) + \sqrt{(0.0730)^2 - (-0.0052)}}{2(0.0972)} = 0.4247$$

$$W_{12} = \frac{-(0.0730) - \sqrt{(0.0730)^2 - (-0.0052)}}{2(0.0972)} = 0.3263$$

为了解出 $W_{11} \text{ 和 } W_{12}$，我们需要 $b^2 > 4ac$。求解方差：

$$(0.104W_2 - 0.1042)^2 - 4\{(0.0972) > [0.1119W_2^2 - 0.103W_2 + 0.0525 - Var(R_p)]\}$$

如果 $W_2 \text{ 和 } \text{Var}(R_p)$ 的选择使得 $b^2 > 4ac$ 不成立，则方程 (23.31) 将需要取一个负数的平方根，从数学上讲，解将是一个虚数。求解以虚数形式表示的 $W_2$ 是没有意义的；因此，我们仅考虑 $b^2 > 4ac$ 的情况。

所选的方差是与 $E(R_p) = 0.0082$ 相关的投资组合的最小方差。实际上，只要大于最小风险投资组合的方差，任何方差都可以被合理地选择。表 23.7 列出了对于给定水平的 $W_2 \text{ 和 } \text{Var}(R_p)$，不同的 $W_{11} \text{ 和 } W_{12}$ 值。此外，表 23.7 给出了 $b^2 \text{ 和 } 4ac$ 的值，以检查根是否为实数。应该注意到，所有可能的方差都高于最小风险投资组合的方差。表 23.7 中的数据用于绘制三个等方差椭圆，如图 23.11 和 23.12 所示。

## 图 23.11 等方差椭圆

![](img/3d43132fc434376ae4bad2f2bc63ca59_617_0.png)

## 图 23.12 等方差椭圆与等收益线

![](img/3d43132fc434376ae4bad2f2bc63ca59_617_1.png)

## 表 23.8 有效点的权重、$\bar{R}_p$ 和 $\sigma_p$

| 投资组合* | $W_1$ | $W_2$ | $W_3$ | $E(R_p)$ | $Var(R_p)$ | $\sigma(R_p)$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A | 0.3521 | 0.2577 | 0.3902 | 0.0082 | 0.0182 | 0.1349 |
| B | 0.1983 | 0.1510 | 0.0795 | 0.01008 | 0.0258 | 0.1606 |
| C | 0.3902 | 0.6507 | 0.8252 | 0.01134 | 0.0368 | 0.1918 |

*投资组合A、B和C分别代表预期收益率为 0.82%、1.008% 和 1.134%。

*临界线与有效前沿*。在绘制等预期收益线和等方差椭圆之后，勾勒有效前沿就很容易了。根据定义，有效组合是在给定风险下回报最高的组合。在图 23.12 中，有效组合是等预期收益线恰好与方差椭圆相切的那些组合。MRPABC 被标记为**临界线**；位于点 MRP 和 C 之间的所有组合被称为是有效的，这些组合的权重可以直接从图中读出。从图中可以读出，给定预期收益率为 0.80%、1% 或 1.20% 时，使方差最小化的组合权重列于表 23.6。基于这些不同的权重，可以计算出这些组合的 $E(R_p)$ 和方差，如表 23.8 所示。然后，通过绘制每个风险收益组合，就得到了有效前沿，如图 23.13 所示。

在本节中，我们采用了一种分步图形方法来获得三只证券组合的最优权重。下一节将介绍一种数学优化方法，用于计算三只证券组合的最优权重。

## 参考文献

-   Alexander, G. J. 与 J. C. Francis. 《投资组合分析》. 纽约：Prentice-Hall 出版公司，1986年.
-   Baumol, W. J. “投资组合选择中的预期收益-置信界限准则.” 《管理科学》, 第10卷（1963年10月），第171–182页.
-   Bertsekas, D. “最优投资组合存在性的必要与充分条件.” 《经济理论杂志》, 第8卷（1974年6月），第235–247页.
-   Black, F. “存在借贷限制条件下的资本市场均衡.” 《商业杂志》, 第45卷（1972年7月），第444–455页.
-   Blume, M. “投资组合理论：迈向实际应用的一步.” 《商业杂志》, 第43卷（1970年4月），第152–173页.
-   Bodie, Z., A. Kane 与 A. Marcus. 《投资学》, 第12版. 纽约：McGraw-Hill 图书公司，2021年.
-   Brealey, R. A. 与 S. D. Hodges. “投资组合游戏.” 《金融杂志》, 第30卷（1975年3月），第125–134页.
-   Breen, W. 与 R. Jackson. “求解大规模投资组合问题的有效算法,” 《金融与定量分析杂志》, 第6卷（1971年1月），第627–637页.
-   Brennan, M. J. “存在固定交易成本的有风险资产投资组合的最优证券数量：理论与一些实证结果.” 《金融与定量分析杂志》, 第10卷（1975年9月），第483–496页.
-   Cohen, K. 与 J. Pogue. “备选投资组合选择模型的实证评估.” 《商业杂志》, 第46卷（1967年4月），第166–193页.
-   Dyl, E. A. “负贝塔值：卖空的吸引力,” 《投资组合管理杂志》, 第1卷（1975年春季），第74–76页.
-   Elton, E. J. 与 Martin Gruber. “当投资相关性呈对数正态分布时的投资组合理论.” 《金融杂志》, 第29卷（1974年9月），第1265–1273页.
-   Elton, E. J. 与 M. E. Padberg. “最优投资组合选择的简单准则.” 《金融杂志》, 第11卷（1976年12月），第1341–1357页.
-   Elton, E. J. 与 M. E. Padberg. “最优投资组合选择的简单准则：描绘有效前沿.” 《金融杂志》, 第13卷（1978年3月），第296–302页.
-   Elton, E. J., M. J. Gruber, S. J. Brown 与 W. N. Goetzmann. 《现代投资组合理论与投资分析》, 第9版. 纽约：John Wiley & Sons 出版社，2014年.
-   Evans, J. 与 S. Archer. “分散化与离散度的降低：一项实证分析.” 《金融杂志》, 第3卷（1968年12月），第761–767页.
-   Fama, E. F. “有效资本市场：理论与实证工作综述.” 《金融杂志》, 第25卷（1970年5月），第383–417页.
-   Feller, W. 《概率论及其应用导论》, 第1卷. 纽约：John Wiley and Sons 出版公司，1968年.
-   Francis, J. C. 与 S. H. Archer. 《投资组合分析》. 纽约：Prentice-Hall 出版公司，1979年.
-   Francis, J.C. 与 D. Kim. 《现代投资组合理论：基础、分析与新发展》, 第1版. 纽约：John Wiley and Sons 出版公司，2013年.
-   Gressis, N., G. Philippatos 与 J. Hayya. “多期投资组合分析与市场组合的无效性.” 《金融杂志》, 第31卷（1976年9月），第1115–1126页.
-   Harel, A., J.C. Francis, 与 G. Harpaz. “备选效用函数：综述、分析与比较.” 《定量金融与会计评论》, 第51卷（2018年10月），第1-27页.
-   Henderson, J. 与 R. Quandt. 《微观经济理论：一种数学方法》, 第3版. 纽约：McGraw-Hill 出版公司，1980年.
-   Lee, C. F. 与 A. C. Lee. 《金融百科全书》. 第2版. 纽约：Springer 出版社，2013年.
-   Lee, C. F., J. C. Lee 与 A. C. Lee. 《商业与金融经济学统计》. 新加坡：World Scientific 出版公司，2000年.
-   Lee, C. F., A. C. Lee 与 J. C. Lee . 《定量金融与风险管理手册》. 纽约：Springer 出版社，2010年.
-   Lee, C.F., J. Finnerty, J. Lee, A.C. Lee, 与 D. Wort. 《证券分析、投资组合管理与金融衍生品》. 新加坡：World Scientific 出版公司，2013年.
-   Lee, C. F, J. C. Lee, J. R. Chang, 与 T. Tai, 《统计与金融分析必备：Excel, Excel VBA, SAS 与 Minitab》, Springer International Publishing 出版，2016年.
-   Levy, H. 与 M. Sarnat. “关于投资组合选择与投资者财富的注释.” 《金融与定量分析杂志》, 第6卷（1971年1月），第639–642页.
-   Lewis, A. L. “投资组合选择问题的一个简单算法.” 《金融杂志》, 第43卷（1988年3月），第71–82页.
-   Lintner, J. “风险资产估值与股票投资组合及资本预算中风险投资的选择.” 《经济学与统计学评论》, 第47卷（1965年2月），第13–27页.
-   Maginn, J. L., D. L. Tuttle, J. E. Pinto 与 D. W. McLeavey. 《管理投资组合：一个动态过程》, CFA协会投资系列丛书, 第3版. 纽约：John Wiley & Sons 出版公司，2007年.
-   Mao, J. C. F. 《财务决策的定量分析》. 纽约：Macmillan 出版公司，1969年.
-   Markowitz, H. M. “Markowitz 重访.” 《金融分析师杂志》, 第32卷（1976年9月/10月），第47–52页.
-   Markowitz, H. M. 《投资组合选择与资本市场的均值-方差分析》. 纽约：Blackwell 出版公司，1987年.
-   Markowitz, H. M. 《投资组合选择》. Cowles基金会专题论文第16号. 纽约：John Wiley and Sons 出版公司，1959年.
-   Markowitz, H. M. “投资组合选择.” 《金融杂志》, 第1卷（1952年12月），第77–91页.
-   Martin, A. D., Jr. “投资组合选择的数学规划.” 《管理科学》, 第1卷（1955年），第152–166页.
-   Merton, R. “有效投资组合前沿的解析推导.” 《金融与定量分析杂志》, 第7卷（1972年9月），第1851–1872页.
-   Mossin, J. “最优多期投资组合策略.” 《商业杂志》, 第41卷（1968年4月），第215–229页.
-   Ross, S. A. “论均值-方差方法在大型市场中的普遍有效性,” 载于 W. F. Sharpe 与 C. M. Cootner 编《金融经济学：纪念Paul Cootner文集》, 第52–84页. 纽约：Prentice-Hall 出版公司，1982年.
-   Sharpe, W. F. 《投资组合理论与资本市场》. 纽约：McGraw-Hill 出版公司，1970年.
-   Simkowitz, M. A. 与 W. L. Beedles. “三阶矩世界中的分散化.” 《金融与定量分析杂志》, 第13卷（1978年），第927–941页.
-   Von Neumann, J. 与 O. Morgenstern. 《博弈论与经济行为》, 第2版. 新泽西州普林斯顿：普林斯顿大学出版社，1947年.
-   Wackerly, D., W. Mendenhall 与 R. L. Scheaffer. 《应用数理统计》, 第7版. 加利福尼亚州：Duxbury 出版社，2007年.

## 资本资产定价模型、贝塔值估计与预测

### 24.1 引言

本章分为以下几节。第24.2节探讨资本资产定价模型（CAPM）推导的图形化方法，第24.3节探讨其数学推导方法。第24.4节讨论市场模型与风险分解，第24.5节讨论增长率、会计贝塔值与EBIT的方差，第24.6节讨论CAPM的一些应用与含义。最后，第24.7节对本章进行总结。

### 24.2 资本资产定价模型推导的图形化方法

遵循风险回报权衡原则和投资组合多元化过程，夏普（Sharpe，1964年）、林特纳（Lintner，1965年）和莫辛（Mossin，1966年）开发了一个资产定价模型，该模型既能确定投资组合的市场价格，也能确定单个证券的价格。他们重点关注那些可通过多元化消除的证券风险部分以及无法消除的风险部分的定价决定。

**系统性风险**是总风险中由股票价格的共同变动性以及股票价格随后倾向于随整体市场同步波动所导致的那部分。总风险的另一部分是**非系统性风险**，源于公司或行业特有的变量——例如，劳工罢工或资源短缺。

系统性风险，也称为市场风险，反映了整体市场的波动。有些股票和投资组合对市场的波动可能非常敏感，而另一些则表现出更多的独立性和稳定性。基于历史记录来衡量股票或投资组合相对于市场敏感性的一个普遍接受的概念是希腊字母**贝塔（β）**。贝塔的估计、应用和预测将在以下各节中讨论。

#### 24.2.1 贷款组合、借款组合与市场组合

如果同时存在无风险资产和风险资产，投资者就可以选择投资于其中一种，或者投资于两者的某种组合。

无风险资产的概念通常由政府证券来近似，例如国库券（T-bill）。国库券由联邦政府支持且无违约风险，因此被视为无风险的。投资者的投资组合可以由不同比例的无风险资产和风险资产构成。图24.1是不同投资组合机会集的图形；它包括收益率为$R_f$的无风险资产。由于无风险资产的风险为零，它在图上用纵轴上的一个点表示。

有了投资于收益率为$R_f$的无风险资产这一额外选择，投资者就能够创建将无风险资产与风险资产相结合的新投资组合。因此，投资者能够实现沿着连接$R_f$和切点$M_p$（市场组合）的直线上的任何风险和回报组合。直线$R_fM_pC$上的所有投资组合都优于曲线$AM_pB$上的风险投资组合机会。因此，直线$R_fM_pC$上的点代表了可实现的最佳风险与回报组合。

图 24.1 资本市场线

![](img/3d43132fc434376ae4bad2f2bc63ca59_621_0.png)

在点R_f处，投资者将所有可用资金投资于无风险资产，并期望获得R_f的回报。沿着直线R_f M_p的投资组合是贷款组合，包含了对无风险资产和对风险资产组合M_p的投资组合。这些被称为贷款组合，因为当投资者投资于无风险资产时，他们实际上是在以无风险利率借钱给政府。

在点M_p处，投资者只想要风险资产，并将其财富投入到风险资产组合中，该组合被称为市场组合。在这一点上，投资者既不借出也不借入。另一种观点是，在这一点上，投资者可能借入和借出相互抵消的等额资金。在M_p点，投资者获得收益率R_m并承担风险\sigma_m。

如果假设投资者可以按无风险利率R_f借钱，并将这笔钱投资于风险组合M_p，那么他/她将能够沿着延伸至M_p C之外的直线获得更高回报率但更高风险的投资组合。沿着直线M_p C的投资组合是借款组合。它们之所以如此命名，是因为它们包含了负数量的无风险资产。投资于无风险资产的负数量可以被视为以无风险利率借入资金并投资于风险资产。为投资而进行的借款称为保证金，并受政府控制。因此，新的有效前沿变为R_f M_p C，并被称为资本市场线（CML）。CML描述了预期回报与总风险之间的关系。

#### 24.2.2 资本市场线

CML的说明和解释已经给出；CML的方程为

```
E(R_p) = R_f + [E(R_m) - R_f] \frac{\sigma_p}{\sigma_m}
```

- R_f = 无风险利率；
- R_m = 市场组合M_p的收益率；
- R_p = 由无风险资产和投资组合M_p构成的投资组合的收益率；以及
- \sigma_p \sigma_m = 投资组合和市场的标准差，分别。

公式 (24.1) 的实现可以通过图形来解释。投资者在投资方面有三个选择。他/她可以投资于市场组合中的无风险资产R_f，或M_p，或CML上的任何其他有效组合，例如图24.1中的组合P。

如果投资者将其资金投入无风险资产，他/她可以获得确定的R_f回报；如果他/她的投资投入市场组合，他/她可以预期获得平均回报R_m和风险\sigma_m；如果他/她投资于组合P，他/她可以预期获得平均回报Rp和风险σp。Rm和Rf之差（Rm − Rf）称为市场风险溢价。

组合P的投资者只需承担σp的风险，因此他/她的风险溢价是（Rp − Rf）。这小于市场风险溢价，因为投资者承担的风险较小，σp < σm。根据几何理论，三角形RfPF和RfMpD相似。因此，它们成正比。所以：

```
$$E(R_p) - R_f = [E(R_m) - R_f] \frac{\sigma_p}{\sigma_m}.$$
```

在均衡状态下，所有投资者都将希望持有无风险资产和切线组合（Mp）的组合。由于市场在均衡时出清——即价格使得所有可交易资产的需求等于其供给——切线组合Mp必须代表市场组合。单个证券在市场中的比例构成（Xi）将是其市场价值（其均衡价格乘以流通股总数）与市场中所有证券总市场价值的比率，即：

```
$$X_i = \frac{\text{单个资产的市场价值}}{\text{所有资产的总市场价值}}. \quad\quad (24.2)$$
```

因此，在均衡状态下，价格使得供给等于需求，并且市场中的所有证券将根据其市场价值在市场组合中得到体现。给定CML，假设投资者仅关注回报的均值和方差，根据占优原则，CML将支配所有其他可获得的投资组合和证券。这意味着他们将根据其个人风险偏好，试图将部分财富投入风险资产市场组合。由于已确定市场组合是唯一相关的风险资产组合，因此任何单个证券的相关风险衡量标准是它对市场组合风险的贡献。贝塔系数将证券与市场之间的协方差与市场的总方差联系起来，它是相关的市场风险度量。这将在接下来的两节中探讨。贝塔的符号表示为

```
$$\beta_i = \frac{\sigma_{im}}{\sigma^2_m} = \frac{\text{Cov}(R_i, R_m)}{\text{Var}(R_m)}.$$
```

示例24.1进一步说明了风险/回报权衡。

### **示例 24.1** 描述可能代表图24.2中A、B、C三点的风险/回报权衡特征的资产类型。

### **解答**

A是正确定价的资产，可能是一只股票或一个投资组合。B是定价过高的资产，可能是一只溢价过大的债券。C是预期回报为负的资产——例如，一张彩票。彩票的价格过高，无法通过赢得头奖的预期价值来证明其合理性。尽管头奖可能很大，但赢得它的概率非常小，因此其预期价值很小。因此，彩票的成本大于赢得的预期价值，从而产生负回报。

图 24.2 资本市场线

![](img/3d43132fc434376ae4bad2f2bc63ca59_622_0.png)## 24.2.3 证券市场线——资本资产定价模型

资产与市场相关的系统性风险$\beta$，是衡量单个资产和投资组合资本资产定价的唯一相关风险指标。因此，我们可以推导出系统性风险与收益率之间的关系，这两个变量之间的预期线性关系被称为**证券市场线（SML）**，如图24.3所示。

为了推导出SML的图形，需要对投资者和证券市场列出几个假设。

(1) 投资者是风险规避型的。
(2) CAPM是一个单期模型，因为它假设投资者最大化其期末财富的效用。
(3) 所有投资者拥有相同的有效前沿——即他们对资产收益率和风险具有同质预期。
(4) 投资组合可以用其均值和方差来表征。
(5) 存在收益率为$R_f$的无风险资产，所有投资者都以此利率进行借贷。借贷利率相等。
(6) 所有资产均可交易且完全可分，供给量固定。
(7) 没有交易成本。
(8) 投资者可以免费获取所有可用信息。
(9) 交易不涉及税收或法规。

所有单个资产或投资组合都将落在SML上。资产的位置将取决于其系统性风险或贝塔值。市场的必要风险溢价为$R_m - R_f$，且$\beta_m$等于1。给定SML，风险资产的收益率等于

$E(R_i) = R_f + \beta_i[E(R_m) - R_f], \text{ (24.3)}$

其中

- $E(R_i) =$ 资产$i$的预期收益率；
- $R_f =$ 无风险利率预期值；
- $\beta_i =$ 资产$i$标准化系统性风险（贝塔）的度量；以及
- $E(R_m) =$ 市场投资组合的预期收益率。

> （注：此SML通常也称为CAPM。该模型的数学推导将在下一节中展示。）

![图 24.3](img/3d43132fc434376ae4bad2f2bc63ca59_623_0.png)

CML与SML之间的关系可以通过重新整理贝塔系数的定义来看：

$$\beta_i = \frac{\text{Cov}(R_i, R_m)}{\text{Var}(R_m)} = \frac{\sigma_{im}}{\sigma_m^2} = \frac{\rho_{i,m} \sigma_i \sigma_m}{\sigma_m^2} = \frac{\rho_{i,m} \sigma_i}{\sigma_m}, \qquad (24.4)$$

其中

- $\sigma_i$ = 证券收益率的标准差；
- $\sigma_m$ = 市场收益率的标准差；
- $\rho_{i,m}$ = $R_i$与$R_m$的相关系数；且

$$\rho_{i,m} = \frac{\sigma_{im}}{\sigma_i \sigma_m}.$$

如果$\rho_{i,m} = 1$，则公式 (24.3) 简化为

$$E(R_i) = R_f + \frac{\sigma_i}{\sigma_m} [E(R_m) - R_f]. \qquad (24.5)$$

如果$\rho_{i,m} = 1$，这意味着该投资组合是一个有效投资组合。如果$i$是一个单个证券，这意味着该资产相关的收益率和风险与整体市场完全相关。这有几个含义：

(1) 公式 (24.5) 是公式 (24.3) 的一个特例。
(2) 对单个证券或非有效投资组合定价，应使用SML而非CML。
(3) CML基于总风险对风险溢价定价，而SML基于系统性风险对风险溢价定价。

示例24.2提供了进一步的说明。

### 示例24.2

假设市场投资组合的预期收益率为10%，且$R_f = 6\%$。进一步，假设你面临一个投资机会，可以购买一个预期收益率为12%且$\beta = 1.2$的证券。你应该进行这项投资吗？

### 解答

$$R_i = a + b\beta_i$$

对于贝塔值$\beta = 1$的市场投资组合，我们有

$$0.10 = a + (b \times 1) = a + b,$$

对于贝塔值$\beta = 0$的无风险利率，我们有

$$0.06 = a + (b \times 0) = a.$$

求解这两个方程得到$a$和$b$：

$$\begin{aligned} a &= 0.06 \\ b &= 0.04. \end{aligned}$$

对于贝塔值$\beta = 1.2$的证券，根据SML，其预期收益率为

$$R_i = 0.06 + 0.04(1.2) = 0.108.$$

由于$12\% > 10.8\%$，该证券被低估了——即应该购买该证券，因为其收益率高于该风险水平下的均衡收益率10.8%。

### 24.3 CAPM推导的数学方法

使用本章前面关于有效和完善市场的假设，我们可以展示夏普是如何推导出CAPM的。

夏普（1964）使用了一个不位于CML上的一般风险资产，并将其标记为*i*。证券*i*与市场投资组合*M*可能组合的风险和收益率如图24.4所示。任何*i*–*M*组合的平均收益率和标准差可以按照马科维茨的两资产情形方法来处理：

(i)  $E(R_p) = w_i E(R_i) + (1-w_i)E(R_m)$
(ii) $\sigma(R_p) = \left( w_i^2 \sigma_i^2 + (1-w_i)^2 \sigma_m^2 + 2(1-w_i)w_i \sigma_{im} \right)^{1/2}$

其中$w_i$表示对*i*的超额需求，即需求大于其在投资组合*M*中的均衡权重。

均值和标准差随比例$w_i$变化的变化率表示为

$\frac{\partial E(R_p)}{\partial w_i} = E(R_i) - E(R_m)$

$\frac{\partial \sigma(R_p)}{\partial w_i} = 1/2 \left[ w_i^2 \sigma_i^2 + (1 - w_i)^2 \sigma_m^2 + 2w_i(1 - w_i)\sigma_{im} \right]^{-1/2} \times \left[ (2w_i \sigma_i^2 - 2\sigma_m^2 + 2w_i \sigma_m^2 + 2\sigma_{im} - 4w_i \sigma_{im}) \right].$

当$w_i = 0$时，第$i$种证券的持有比例等于其总市值比例，对证券*i*没有超额需求。这是夏普论证的关键洞察点，因为当$w_i = 0$时，可以将曲线$iMi'$的斜率与CML等同起来，从而得到任何风险证券*i*的收益率表达式。在$w_i = 0$的均衡状态下，沿$iMi'$曲线的斜率将等于

$\frac{\partial E(R_p)}{\partial \sigma(R_p)} = \frac{\frac{\partial E(R_p)}{\partial w_i}}{\frac{\partial \sigma(R_p)}{\partial w_i}} = \frac{E(R_i) - E(R_m)}{\frac{\sigma_{im} - \sigma_m^2}{\sigma_m}}.$

CML在点*M*处的斜率是

$\frac{E(R_m) - R_f}{\sigma_m}.$

将公式 (24.7) 与公式 (24.8) 设为相等，并重新整理各项以求解$E(R_i)$，得到SML或CAPM的方程：

$E(R_i) = R_f + [E(R_m) - R_f] \frac{\sigma_{im}}{\sigma_m^2}.$

![图 24.4](img/3d43132fc434376ae4bad2f2bc63ca59_625_0.png)

这表示任何风险资产*i*的收益率。在均衡状态下，每种风险资产都会被定价，使其落在SML上。应该注意的是，项$\sigma_{im}/\sigma_m^2$代表$R_i$对$R_m$回归的贝塔系数，因此公式 (24.9) 可以重写为

$$E(R_i) = R_f + [E(R_m) - R_f]\beta_i, \quad (24.11)$$

这就是CAPM的公式。

### 24.4 市场模型与风险分解

要使用CAPM，必须采用市场模型来估计贝塔（系统性风险）。此外，市场模型可用于进行风险分解。本节将讨论市场模型和风险分解。

#### 24.4.1 市场模型

如前所述，投资组合或证券的总风险可视为其系统性风险和非系统性风险之和。表达这些概念的方程指出，任何资产在时间*t*的收益率可以表示为时间*t*市场收益率的线性函数加上一个随机误差项。因此，市场模型表示为

$$R_{i,t} = \alpha_i + \beta_i R_{m,t} + e_{i,t}, \quad (24.12)$$

其中

- $R_{i,t} =$ 第$i$种证券在时间$t$的收益率；
- $\alpha_i =$ 回归的截距；
- $\beta_i =$ 斜率；
- $R_{m,t} =$ 时间$t$的市场收益率；以及
- $e_{i,t} =$ 随机误差项。

#### 24.4.2 风险分解

公式 (24.12) 的回归模型描述了风险资产相对于市场投资组合的特性，也被称为*特征线*。由于贝塔是此回归（市场模型）的斜率系数，它展示了单个收益资产的收益率对市场投资组合的敏感度。通过使用市场模型，证券*i*的总方差（$\sigma_i^2$）可以表示并分解为

$$\sigma_i^2 = \beta_i^2 \sigma_m^2 + \sigma_{ei}^2, \quad (24.13)$$

其中$\beta_i^2 \sigma_m^2$是总风险中的系统性风险成分，$\sigma_{ei}^2$是非系统性成分。

这里推导的CAPM是用预期值表示的。由于预期值无法直接测量，我们必须将CAPM转换为使用可观测变量的表达式。假设证券的平均预期收益率$E(R_{i,t})$等于实际收益率，那么收益率可以表示为

$$R_{i,t} = E(R_{i,t}) + \beta_i [R_{m,t} - E(R_{m,t})] + e_{i,t}, \quad (24.14)$$

其中$e_{i,t}$是一个随机误差项。

假设误差项的期望值为0，它与项$[R_{m,t} - E(R_{m,t})]$不相关，且Cov $(e_{i,t}, e_{i,t-1}) = 0$，则可以将$E(R_{i,t})$的表达式从CAPM公式 (24.11) 代入(24.14)：

$$R_{i,t} = R_{f,t} + [E(R_{m,t}) - R_{f,t}]\beta_i + [R_{m,t} - E(R_{m,t})]\beta_i + e_{i,t}.$$

## 表 24.1 强生公司与IBM的平均收益率、贝塔系数、总方差和残差方差

| | 平均收益率 | 贝塔系数 | 残差方差 | 总方差 |
|---|---|---|---|---|
| 强生公司 | 0.008 | 0.3726 | 0.0022 | 0.0025 |
| IBM | 0.005 | 1.1964 | 0.0041 | 0.007 |

将上述公式简化：

```
$R_{i,t} - R_{f,t} = \alpha_i + \beta_i(R_{m,t} - R_{f,t}) + e_{i,t},$  (24.15)
```

其中 $\alpha_i$ 为截距项。公式 (24.14) 中的所有变量均可从观测数据中估算。公式 (24.14) 被称为市场模型的**风险溢价版本**。它与公式 (24.11) 所指的市场模型类似，区别在于它使用了收益率的风险溢价部分（即 $R_i - R_f$ 和 $R_m - R_f$），而非总收益率 $R_i$ 和 $R_m$。示例 24.3 将提供进一步说明。

### 示例 24.3
为展示公式 (24.11) 和 (24.12) 的应用，我们将使用强生公司（J&J）和IBM的月度收益率数据。时间段覆盖2000年3月至2010年4月。它们的平均收益率、贝塔系数、总方差和残差方差如下表24.1所示。我们可以看到，IBM的贝塔值 $\beta = 1.1964$ 比强生公司的贝塔值 $\beta = 0.3726$ 对市场波动更敏感。

IBM的总方差和贝塔系数均大于强生公司，尽管强生公司的平均收益率高于IBM。因此，如果这是投资者唯一的选择，强生公司是更可取的投资标的。

在附录22D中，我们使用Excel程序计算了2016年1月至2021年3月期间强生公司、IBM、苹果公司、可口可乐公司和卡特彼勒公司的市场模型。贝塔系数估计值为：强生公司0.7032，IBM为1.2442，苹果公司为1.2345，可口可乐公司为0.6406，卡特彼勒公司为0.9651。

### 示例 24.4
（空白）

#### 24.4.3 贝塔系数对证券分析的重要性
本节将讨论贝塔系数在证券分析中的含义与应用。贝塔被用作风险的度量指标：它衡量的是股票或投资组合相对于市场的敏感性，如公式 (24.11) 所示。贝塔值为1.0是诸如纽约证券交易所指数或标准普尔500指数等宽基市场指数的特征。贝塔值为2.0表明该股票的涨跌幅度将是市场平均涨跌幅度的两倍。如果市场上涨15%，预期贝塔值 $\beta = 2$ 的证券将上涨30%。反之，若市场下跌15%，该股票预期将下跌30%。

贝塔值为0.50表明该股票比市场更稳定，其波动幅度仅为市场的一半。例如，若市场下跌20%，贝塔值 $\beta = 0.50$ 的股票仅会下跌市场跌幅的一半，即10%；若市场上涨20%，该股票仅会上涨10%。高贝塔股票被归类为进取型股票，而低贝塔股票则被称为防御型股票。从表24.1可以清楚看出，宾州石油公司是进取型股票，而可口可乐公司是防御型股票。

资本资产定价模型（CAPM）阐明了风险与投资组合相关的概念，其中单个证券的（系统性）相关风险取决于该证券对投资组合风险的影响。因此，CAPM公式 $E(R_i) = R_f + \beta_i[E(R_m) - R_f]$ 描述了在假设投资者根据模型假设行事的情况下，收益率在市场中是如何确定的。因此，股票的贝塔系数衡量其对投资组合风险的贡献，从而成为衡量该股票相对于市场风险水平的指标。

在前一节中，我们发现股票 $i$ 的收益率被假定与市场收益率存在如公式 (24.11) 所定义的线性关系。公式 (24.11) 是一个固定系数市场模型。参照Fabozzi和Francis（1978）、Sunder（1980）以及Lee和Chen（1980）的研究，随机系数市场模型可定义为公式 (24.15a) 或 (24.15b)：

```
$R_{it} = \alpha_i + \beta_{it}R_{mt} + e_{it},$  (24.15a)

$R_{it} - R_{ft} = \alpha'_i + \beta'_{it}(R_{mt} - R_{ft}) + e_{it},$  (24.15b)
```

其中 $\beta_{it} = \beta_i + \eta_{it}\eta_{it}$ 代表与贝塔系数相关的随机波动。使用随机系数市场模型，总风险可以分解为三个组成部分，如公式 (24.16) 所定义：

```
$\sigma_i^2 = \beta_j^2\sigma_m^2 + \sigma_{\epsilon i}^2 + \sigma_{\eta}^2\sigma_m^2$ (24.16)
```

其中 $\sigma_{\eta}^2\sigma_m^2$ 代表市场与贝塔随机波动之间的交互风险。公式 (24.16) 是公式 (24.12) 的一般化情形。它包含了系统性风险、非系统性风险以及一个反映系统性风险与非系统性风险之间任何相互作用的风险项。

固定系数和随机系数市场模型均可用于后文将要讨论的证券分析和投资组合选择。

总风险、市场风险与公司特有风险之间的关系可表示为：

```
总风险 = 市场风险 + 公司特有风险。
```

由于公司特有风险可以通过分散化投资消除：

```
相关风险 = 市场风险。
```

贝塔系数对投资经理很重要，因为它可以：(1) 用于选择个别股票进行投资；(2) 构建具有所需风险和收益水平的金融资产组合；(3) 评估投资组合经理的业绩。贝塔系数和CAPM的各种具体用途将在后文详述。示例24.4提供了进一步说明。

### 示例 24.4
给定证券市场线 $\overline{R}_i = 0.06 + 0.08\beta_i$，如果一只证券的贝塔系数是另一只收益率为18%的类似证券的两倍，那么该证券的预期收益率应该是多少？

### 解答
```
$\overline{R}_i = 0.06 + 0.08\beta = 0.18$。
```

求解 $\beta$ 得：

```
$\beta = 1.5$。
```

因此，该证券的贝塔值为 $2 \times 1.5 = 3.0$，要求的收益率为：

```
$\overline{R}_i = 0.06 + 0.08(3.0)$
$= 0.30$。
```

要求的收益率为30%。

#### 24.4.4 系统性风险的决定因素
如上所述，系统性风险是不可分散化的，因为它跨越行业和公司，影响所有证券。在此，我们仅关注那些可与公司所表现的系统性风险程度相关联的管理层决策——即公司的经营决策和融资决策。

影响公司系统性风险有两个维度。第一个是**财务风险**，即公司因决定使用杠杆——即承担额外债务——而给公司及其股东带来的额外风险。第二个是**经营风险**，即如果公司不承担任何债务，其运营所固有的风险。

特定公司的资本结构影响其普通股的内在风险，从而影响其要求的收益率和股价。公司的资本结构政策需要在风险与回报之间做出权衡。承担更高水平的债务会增加公司盈利流的风险性，但它通常也会带来更高的预期收益率。高风险往往会压低股价，但高预期收益率又倾向于推高股价。因此，通过优化资本结构来达到平衡，可以实现股价最大化。

经营风险是公司运营中固有的风险。它也可以定义为未来经营收入或**息税前利润（EBIT）**预测中固有的不确定性。息税前利润的波动可能源于多种因素。在国家层面，这些因素可能是经济因素，如通货膨胀或经济衰退时期。在行业层面，一些因素可能是类似行业间的竞争水平、自然或人为灾难、劳工罢工、价格管制等。存在许多可能性通过提高或降低息税前利润水平来影响它。

未来收入流的不确定性是公司经营风险的函数。它可能在不同行业、不同公司以及不同时间点波动。经营风险的程度取决于公司和行业。周期性行业，如钢铁生产或汽车制造，其经营风险尤其高，因为它们依赖于经济的强劲程度。零售食品行业被认为相当稳定，因为食品是必需品，无论经济状况如何都会被购买。

经营风险取决于几个因素，其中最重要的是：

- (1) *需求变动性*：公司产品需求水平的稳定会导致经营风险*降低*。
- (2) *销售价格变动性*：价格的高度波动导致高风险、波动的市场；因此，价格的稳定会降低经营风险。
- (3) *供应商价格变动性*：投入价格高度可变的公司面临更高水平的风险。
- (4) *产出价格相对于投入价格的灵活性*：由于通货膨胀，能够随投入成本上升而提高产出价格的公司可以最小化其经营风险。

当公司使用债务或财务杠杆时，经营风险和财务风险就集中在了股东身上。例如，如果一家公司仅以普通股股本化，那么投资者按其持股比例共同承担经营风险。然而，如果一家公司是50%杠杆化（公司50%由债务融资，另一半由普通股融资），那么提供股本的投资者将不得不承担所有的经营风险和部分财务风险。

杠杆对资产收益率（ROE）和净资产收益率（ROE）的影响及其对股东的影响可以概括如下：

- (1) 使用杠杆或债务通常会增加净资产收益率（ROE）。
- (2) 资产收益率的标准差（$\sigma_{\text{ROA}}$）是经营风险的度量，而净资产收益率的标准差（$\sigma_{\text{ROE}}$）是股东所承担风险的度量；如果公司没有杠杆，则 $\sigma_{\text{ROA}} = \sigma_{\text{ROE}}$；否则，在使用债务的情况下，$\sigma_{\text{ROE}} > \sigma_{\text{ROA}}$，表明经营风险正由股东承担。
- (3) $\sigma_{\text{ROE}}$ 与 $\sigma_{\text{ROA}}$ 之间的差值是股东实际面临的风险，也是财务杠杆所导致的增加风险的度量。因此，

```
财务杠杆风险 $= \sigma_{\text{ROE}}^2 - \sigma_{\text{ROA}}^2$。
```

### 24.5 增长率、会计贝塔系数与息税前利润的方差
除了杠杆之外，与公司相关的其他财务变量也可能影响贝塔系数。这些是增长率、会计贝塔系数和息税前利润的方差。

#### 24.5.1 可持续增长率
估算增长率有两种方法。或者，**增长率**可以用总资产的增长或销售额的增长来衡量。它由两个时期之间的百分比变化决定。

```
$\frac{\text{sales}_t - \text{sales}_{t-1}}{\text{sales}_{t-1}} \times 100\% \quad \text{or} \quad \frac{\text{total assets}_t - \text{total assets}_{t-1}}{\text{total assets}_{t-1}} \times 100\%$。
```基于此定义，Higgins（1977, 1981, 和 2008）发展出了可持续增长率的概念。增长及其管理在财务规划中带来了特殊问题。从财务角度看，增长并不总是好事。快速增长会对公司的资源造成巨大压力，除非管理层意识到这一影响并采取积极措施加以控制，否则快速增长可能导致破产。因此，有必要定义公司的**可持续增长率**：

$$\frac{\Delta S}{S}=g^{*}=\frac{P(1-D)(1+L)}{T-P(1-D)(1+L)}=\frac{(1-D)ROE}{1-(1-D)ROE} \quad (24.17)$$

- $P=$ 所有销售的利润率；
- $D=$ 目标股利支付率；
- $L=$ 目标债务权益比；
- $T=$ 总资产与销售额的比率；
- $S=$ 年度销售额；且
- $\Delta S=$ 年内销售额的增加额。

公式（24.17）是如何推导出来的？假设公司没有发行新股权，为增长融资的现金必须来自留存利润和新增借款：

$$
\begin{aligned}
\text{留存利润} &= \text{利润} - \text{股利} \\
&= \text{利润率} \times \text{总销售额} - \text{股利} \\
&= P(S+\Delta S)(1-D).
\end{aligned}
$$

此外，由于公司希望保持债务权益比等于$L$，所有者权益每增加一美元，就可以增加$L$美元的负债。因为所有者权益的增加额等于留存利润：

$$
\begin{aligned}
\text{新增借款} &= \text{留存利润} \times \text{目标债务权益比} \\
&= P(S+\Delta S)(1-D)L.
\end{aligned}
$$

资产增加所代表的现金使用必须等于两个现金来源（留存利润和新增借款）：

$$
\begin{aligned}
\text{现金使用} &= \text{现金来源} \\
\text{资产增加} &= \text{留存利润} + \text{新增借款} \\
\Delta S T &= P(S+\Delta S)(1-D) + P(S+\Delta S)(1-D)L \\
\Delta S T &= P(1-D)(1+L)S + P(1-D)(1+L)\Delta S \\
\Delta S[T-P(1-D)(1+L)] &= P(1-D)(1+L)S \\
\frac{\Delta S}{S} &= \frac{P(1-D)(1+L)}{T-P(1-D)(1+L)}
\end{aligned}
$$

在公式（24.17）中，$\Delta S/S$ 或 $g^{*}$ 是公司在未注入新股权情况下的可持续增长率。因此，公司的销售额增长率必须等于四个比率 $P$、$D$、$L$ 和 $T$ 的特定组合。此外，如果公司的增长率与 $g^{*}$ 不同，则必须改变一个或多个比率。例如，假设一家公司的增长率超过 $g^{*}$，那么它要么必须更有效地利用其资产，要么必须改变其财务政策。效率由利润率和资产销售比表示。因此，它需要提高利润率（$P$）或降低资产销售比（$T$）以提高效率。财务政策由支付率或杠杆比率表示。在这种情况下，需要降低其支付率（$D$）或提高其杠杆率（$L$）来改变其财务政策以适应不同的增长率。需要注意的是，提高效率并非总是可行，改变财务政策也并非总是明智之举。（关于其他可用的增长调整方法，读者可参考 Lee 等人 (2009) 的第11章）。

如果我们将公式（24.17）的分子和分母同时除以 $T$ 并做一些整理，就可以证明可持续增长率可以表示为：

$$\frac{\Delta S}{S} = \frac{P(1-D)(1+L)}{T - P(1-D)(1+L)} = \frac{(1-D)ROE}{1 - (1-D)ROE}, \quad (24.17a)$$

其中 $ROE$ = 股本回报率。

由于可持续增长率不允许公司使用外部股权，通过允许公司同时使用外部债务和股权，Lee 等人 (2011) 推导出了一般化的可持续增长率：

$$g(t) = \frac{(1-D)ROE}{1 - (1-D)ROE} + \frac{\lambda \cdot \Delta n \cdot p/E}{1 - (1-D)ROE}, \quad (24.17b)$$

其中

- $\lambda =$ 市场不完善程度。
- $\Delta n =$ 新发行的普通股股数。
- $p =$ 新股的每股价格。
- $E =$ 总权益。

#### 24.5.2 会计贝塔

**会计贝塔**可以根据每股收益（EPS）数据计算。以 EPS 为例，贝塔系数可计算如下：

$$EPS_{i,t} = \alpha_i + \beta_i EPS_{m,t} + e_{i,t},$$

其中

- $EPS_{i,t} =$ 公司 $i$ 在时间 $t$ 的每股收益；
- $EPS_{m,t} =$ 市场平均在时间 $t$ 的每股收益；且
- $e_{i,t} =$ 误差项。

$\beta_i$ 的估计值就是 EPS 类型的会计贝塔。

#### 24.5.3 息税前利润的方差

息税前利润（$X$）的方差可以定义为：

$$\frac{\sum_{t=1}^n (X_t - \overline{X})^2}{n - 1},$$

其中 $X_t =$ 第 $t$ 期的息税前利润，$\overline{X} =$ 平均息税前利润。

息税前利润的总方差可用于衡量公司会计收益的整体波动性。

#### 24.5.4 资本-劳动比率

**资本-劳动比率**对贝塔系数的大小有影响。为了研究这种影响，有必要考察资本-劳动比率。

生产函数可以看作是劳动和资本的函数：

$$Q = f(K, L), \quad (24.18)$$

其中 *K* = 资本，*L* = 劳动。*K/L*（资本-劳动比率）通常用于衡量公司的资本密集程度。公司经常在以下选择中做出决定：通过安装计算机、使用机器人替代劳动力以及增加劳动投入来提高资本密集度。专门从事手工制品或工具制品的小型企业，将不得不提高其资本比率以增加产量。然而，近年来，许多成长型公司（无论是制造商还是其他商业领域的成员）都倾向于通过增加资本投资来提高效率。汽车制造商发现，机器人能够以仅相当于工人成本的一小部分，组装出质量高且稳定的汽车。

资本密集度导致总风险增加，通常也会导致贝塔系数增加。通常需要大量投资才能使工厂完全自动化或使银行完全计算机化。承担债务或发行证券通常是为这些资本增加融资的方式。如果资本-劳动比率大于1——即 *K* 大于 *L*——则公司属于资本密集型。如果资本-劳动比率小于1——即 *K* 小于 *L*——那么资本密集度降低，并向人力资源投资转移。

#### 24.5.5 固定成本与可变成本

经营风险取决于公司运营中**固定成本**所占的程度。如果公司成本中很大一部分是固定的，那么当需求下降时，成本无法按比例减少。如果固定成本很高，那么销售额的微小下降就可能导致息税前利润的大幅下降。因此，公司的固定成本越高，其经营风险就越大，通常其贝塔系数也越高。

拥有大量固定成本的公司被认为具有*较高的经营杠杆*。这些成本的一个例子可能是工程公司的高技能员工。公司不能轻易雇用和解雇有经验且技能高超的员工；因此，在需求疲软时期必须保留这些员工并支付工资。同样，一家高杠杆公司的特点是，销售额的小幅变化会导致营业利润的大幅变化。

**可变成本**则有相反的效果，因为它们可以根据公司的需要进行调整。如果销售额下降，可变成本可以降低以适应降低的产出。公司控制其经营杠杆的程度取决于其技术需求。那些需要对固定资产进行大量投资的公司——如钢铁厂、汽车制造商和航空公司——将拥有高固定成本和经营杠杆。因此，在资本预算决策过程中，必须考虑公司愿意承担多少经营杠杆。如果公司是风险规避型的，可能会选择投资和固定成本较小的替代方案。

一家公司固定成本比例较高通常意味着它们在生产中使用更多资本密集型技术。例如，像通用汽车（GM）这样的汽车制造商，其固定成本比例高于像通用食品（General Foods）这样的食品制造商。因此，可以预期 GM 的资本-劳动比率高于通用食品。这一现象的一个推论是，通用食品的贝塔系数低于 GM。

#### 24.5.6 贝塔预测

使用 CAPM 和贝塔的分析师和投资经理关心的是，贝塔系数以及不同证券和投资组合的标准差统计量是随时间保持稳定，还是以可预测的方式发生变化。如果贝塔系数和标准差是稳定的，那么使用从当前和历史价格数据推导出的贝塔是可以的，因为今天的贝塔与未来的贝塔相同。然而，如果贝塔系数和标准差不稳定或随时间变化，分析师或经理在使用之前必须预测贝塔的未来值。

关于贝塔稳定性的现有证据表明，单个证券的贝塔通常不稳定，而投资组合的贝塔是稳定的。因此，我们面临着为了对单个证券使用 CAPM 而需要预测未来贝塔的问题。**贝塔预测**指的是使用历史贝塔估计值或其他历史财务信息来预测未来的贝塔。

Beaver 等人（1970）认为，如果能够找到贝塔系数的潜在决定因素，那么这些知识就可以用来帮助预测未来的贝塔系数。Beaver 等人利用公司财务报表中的会计信息来帮助估计贝塔系数。他们得出结论，同时使用价格和会计信息来改进贝塔系数的估计是具有前景的。
Rosenberg 和 Marathe（1975）使用了六个类别中的54个因素来估计贝塔系数。他们的因素包括历史价格信息、市盈率（P/E）、财务比率以及与市场模型相关的统计指标。他们支持这样一种观点：贝塔系数不仅由市场定价数据决定，还由与公司相关的基本因素决定。
鉴于最有用的贝塔系数是能够被正确预测的那个，且贝塔系数与公司的财务和经营风险以及公司业务与整体经济的协变程度相关，因此有必要确定预测贝塔系数的最佳方法。下一节将讨论这个问题。

#### 24.5.7 基于市场的贝塔系数预测与基于会计信息的预测

基于市场的贝塔系数预测仅依赖于市场信息。公司的历史贝塔系数被用作其未来贝塔系数的代理变量。这意味着未经调整的样本贝塔系数 $\hat{\beta}_t$ 等于未来贝塔系数的总体值：

$$\beta_{t+1} = \hat{\beta}_t. \tag{24.19a}$$

或者，第一期估计的贝塔系数与第二期估计的贝塔系数之间可能存在系统性关系，如 Blume（1971）所示：

$$\hat{\beta}_{i,t+1} = a_0 + a_1\hat{\beta}_{i,t} \tag{24.19b}$$

其中 $\hat{\beta}_{i,t+1}$ 和 $\hat{\beta}_{i,t}$ 分别是第 $i$ 家公司在 $t+1$ 期和 $t$ 期的估计贝塔系数。例24.5提供了进一步说明。

**例24.5** 若 $\hat{a}_0 = 0.35, \hat{a}_1 = 0.80$, 且 $\hat{\beta}_{i,t} = 1.2$，则未来贝塔系数可能为：

$$\beta_{t+1} = 1.2 \quad \text{或}$$
$$\hat{\beta}_{t+1} = 0.35 + (0.80)(1.2) = 1.31.$$

值得注意的是，Value Line 公司使用公式 (24.19b) 来估计未来贝塔系数。

**基于会计信息的贝塔系数预测** 依赖于会计信息之间的关系，例如公司的增长率、息税前利润（EBIT）、杠杆率和会计贝塔系数，以此作为预测贝塔系数的基础。为了在贝塔系数预测中使用会计信息，首先需要将历史贝塔系数估计值与会计信息（如增长率、EBIT的方差、杠杆率、会计贝塔系数等）进行截面回归：

$$\beta_i = a_0 + a_1X_{1i} + a_2X_{2i} + a_jX_{ji} + \dots + a_mX_{mi}, \tag{24.20}$$

其中 $X_{ji}$ 是第 $i$ 家公司的第 $j$ 个会计变量，$a_j$ 是回归系数。

一些研究者发现，基于历史的贝塔系数是最好的预测值，而另一些人则发现基于会计信息的贝塔系数最好。Lee 等人（1986）使用了综合概念，表明会计信息和市场信息对贝塔系数预测都有用。他们发现，基于市场信息的贝塔系数预测和基于会计信息的贝塔系数预测之间，并不存在哪一个相对于另一个在条件上更有效率。由此可以推断，每组预测都包含了用于预测系统性风险的有用信息。综合方法可以在附录24B中找到。

Lee 等人（1986）使用的统计程序是普通最小二乘法。普通最小二乘法是一种为一组数据点寻找最佳拟合直线的统计程序；在许多方面，它似乎是用肉眼拟合直线这一过程的形式化。例如，当用肉眼将一条直线拟合到一组数据时，会移动尺子，直到看起来各点与拟合直线的偏差最小化。如果从拟合直线得到的 $y_i$（因变量）的预测值表示为 $\hat{y}_i$，那么预测方程变为

$$\hat{y}_i = \hat{\beta}_0 + \hat{\beta}_1 x_i,$$

其中 $\hat{\beta}_0$ 和 $\hat{\beta}_1$ 代表真实 $\beta_0$ 和 $\beta_1$ 的估计值；$x_i$ 是自变量。

在图形上，从预测线到每个点的垂直线代表了各点与 $y$ 的预测值的偏差。因此，第 $i$ 个点的偏差是 $y_i - \hat{y}_i$。

为了找到最佳拟合，有必要最小化各点的偏差。一个常被采用的最佳拟合准则称为 *最小二乘原理*。其表述如下：选择最佳拟合线，使 $Y$ 的观测值与预测值之间的误差平方和（SSE）最小化。用数学表达式表示为：

$$SSE = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2.$$

进一步地，$Y$ 的观测值与预测均值之间的误差均方和（MSSE）也可以被最小化。用数学表达式表示为：

$$MSSE = \frac{\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}{n}.$$

Mincer 和 Zarnowitz（1969）建议将均方误差项分解为三个部分，分别代表偏差、非有效性和随机误差。其数学表达式为：

$$\frac{\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}{n} = (\bar{y} - \hat{y}_i)^2 + (S_y - \rho S_y)^2 + (1 - \rho^2)S_y^2,$$

其中 $\bar{y}$、$S_y$ 和 $\rho$ 分别表示 $y$ 的均值、标准差和相关系数。

Lee 等人（1986）使用普通最小二乘法表明，通过结合两种类型的贝塔系数，可以实现更好的预测。他们使用普通最小二乘估计的 $\beta_{OLS}$ 以及 Vasicek（1973）定义的贝叶斯调整程序，如公式 (24.21) 所示：

$$\beta_V = \frac{\frac{\overline{\beta}}{V(\overline{\beta})} + \frac{\beta_{OLS}}{V(\beta_{OLS})}}{\frac{1}{V(\overline{\beta})} + \frac{1}{V(\beta_{OLS})}}.$$

其中

$\beta_{OLS} =$ 第一期单个贝塔系数的最小二乘估计值；
$V(\hat{\beta}_{OLS}) = \beta_{OLS}$ 的方差估计值；
$\overline{\beta} = \beta_{OLS}$ 的截面均值；
$V(\overline{\beta}) = \beta_{OLS}$ 的截面方差；以及
$\beta_V =$ 贝叶斯调整后的贝塔系数。

公式 (24.21) 表明，Vasicek 类型的贝叶斯调整贝塔系数是 $\overline{\beta}$ 和 $\beta_{OLS}$ 的加权平均值。权重为

$$w_1 = \frac{\frac{1}{V(\overline{\beta})}}{\frac{1}{V(\overline{\beta})} + \frac{1}{V(\beta_{OLS})}} \text{ 和 } w_2 = \frac{\frac{1}{V(\beta_{OLS})}}{\frac{1}{V(\overline{\beta})} + \frac{1}{V(\beta_{OLS})}}.$$

作者首先使用第一期的回归向前投影来获得第二期贝塔系数的预测值。表24.2给出了第一期数据的逐步回归结果摘要。表24.3总结了整体均方误差及其分解。

### 表24.2 第一期数据的逐步回归结果摘要

| 自变量 | $\widehat{\beta}_{OLS}$<br>调整后 R²<br>0.245 | $\widehat{\beta}_{U}$<br>调整后 R²<br>0.236 |
|---|---|---|
| | 系数（t值） | 系数（t值） |
| 截距 | 0.911<br>(11.92) | 1.037<br>(12.71) |
| 财务杠杆 | 0.704<br>(5.31) | 0.599<br>(5.81) |
| 股息支付率 | −0.175<br>(−3.50) | −0.108<br>(−2.85) |
| 销售额 | 0.030<br>(3.02) | 0.018<br>(2.28) |
| 营业收入 | 0.011<br>(2.18) | 0.026<br>(2.28) |
| 资产 | —<br>— | −0.026<br>(−2.41) |

*来源: Lee, C. F., P. Newbold, J. E. Finnerty, and C. C. Chu. The Financial Review, v. 21 (February 1986), p. 59*

### 表24.3 第二期预测的均方误差分解

| | 基于市场的预测 | | 基于会计信息的预测 | |
|---|---|---|---|---|
| | 无贝叶斯调整 | 有贝叶斯调整 | 无贝叶斯调整 | 有贝叶斯调整 |
| 偏差 | 0.0003 | 0.0000 | 0.0003 | 0.0000 |
| 非有效性 | 0.0309 | 0.0090 | 0.0015 | 0.0001 |
| 随机误差 | 0.0581 | 0.0577 | 0.0659 | 0.0638 |
| 总均方误差 | 0.0893 | 0.0667 | 0.0677 | 0.0640 |

*来源: Lee et al. The Financial Review, v. 21 (February 1986), p. 600*

Lee 等人（1986）指出，对于未经贝叶斯调整开发的预测，从总均方误差来看，基于会计信息的预测更好。这一优势完全源于基于市场的预测在 Mincer–Zarnowitz 意义上的非有效性。相比之下，经过贝叶斯调整的基于市场的预测受此问题的影响要小得多，因此，经贝叶斯调整的基于市场的预测均方预测误差仅略大于基于会计信息的预测——0.0667 与 0.0640。

Lee 等人（1986）测试了一个包含市场贝塔系数和会计贝塔系数的综合预测器。表24.4显示了使用这种综合方法对贝塔系数进行预测的结果，分别针对经贝叶斯调整和未经调整的模型。在表24.4中，$\beta_{OLS}$ (2) 代表第二期的 OLS 估计贝塔系数；$\beta_{V}^{A}$ 和 $\hat{\beta}_{V}^{A}$ 分别代表未经和经过贝叶斯调整的基于会计信息的贝塔系数。通过比较 MSE（市场）的 0.0893 和 0.0667，MSE（会计）的 0.0677 和 0.0640，以及 MSE（综合）的 0.0545 和 0.0530，可以得出结论：基于均方误差，综合预测器优于仅基于市场信息或仅基于会计信息的预测器。在用于综合预测器的模型中，经过贝叶斯调整的情况似乎更优。

因此，从研究来看，基于会计信息的预测和基于市场的预测可以结合起来，产生一个更优的综合贝塔系数预测。

在本节中，我们讨论了三种预测贝塔系数的替代方法。贝塔系数预测在投资组合管理中的重要性将在第25章讨论。在附录25C中，我们使用了强生公司、IBM、卡特彼勒公司以及标准普尔500指数的月度数据，来说明如何使用单指数模型估计三种证券组合的最优权重。

| | 未进行贝叶斯调整 | | 进行贝叶斯调整 | |
| --- | --- | --- | --- | --- |
| | $\hat{\beta}_{OLS}(2) = a + b_1 \hat{\beta}_{OLS}^A + b_2 \hat{\beta}_{OLS} + w$ | | $\hat{\beta}_{OLS}(2) = a + b_1 \hat{\beta}_{V}^A + b_2 \hat{\beta}_{V} + w$ | |
| | 截距 | $\hat{\beta}_{OLS}^A$ | $\hat{\beta}_{OLS}$ | 截距 | $\hat{\beta}_{V}^A$ | $\hat{\beta}_{V}$ |
| 系数 | 0.251 | 0.399 | 0.370 | -0.0% | 0.606 | 0.475 |
| 标准误差 | 0.104 | 0.102 | 0.052 | 0.134 | 0.133 | 0.067 |
| | MSE = 0.0545 | | MSE = 0.0530 | | |

### 24.6 资本资产定价模型的若干应用与含义

自其发展以来，资本资产定价模型的应用已扩展到公司金融和投资的各个领域。CAPM可应用于资本预算问题的两个方面：(1) 确定资本成本；(2) 评估所考虑项目的风险。CAPM在房地产领域的租赁或购买决策问题中也可能有用。CAPM的应用可扩展至整个公司的估值。由于其对公司估值的影响，CAPM在财务分析的并购分析领域非常有用。CAPM也被用于检验各种金融理论。通过加入股息项并考虑其影响，CAPM可用于检验公司股息政策的影响。一个受到广泛关注的领域是使用CAPM来检验有效市场假说。

将CAPM应用于资本预算过程涉及到对风险项目的估值。如果能够对项目的系统性风险进行准确估计，那么CAPM可用于确定公司为补偿项目风险所需的必要回报率。如果按CAPM计算的必要收益率折现后的估计现金流总和为正，则公司应接受该项目。

鲁宾斯坦（Rubinstein, 1973）展示了如何使用CAPM对证券进行估值并计算其风险调整后的均衡价格。首先，必须使用价格变量而非预期收益率来转换CAPM。它可以改写为

$$E(R_i) = \frac{P_1 - P_0}{P_0}$$

其中

$R_i$ = 第 i 家公司的预期收益率；
$P_1$ = 第 1 期的股票价格；且
$P_0$ = 前一期的股票价格。

因此，CAPM被重新定义为：

$$\frac{E(P_1) - P_0}{P_0} = R_{f,t} + \left[ E(R_m) - R_f \right] \frac{\sigma_{im}}{\sigma_m^2}, \tag{24.22}$$

$$P_0 = \frac{E(P_1)}{1 + R_f + \left[ E(R_m) - R_f \right] \frac{\sigma_{im}}{\sigma_m^2}}$$

CAPM也应用于并购分析。研究表明，通过纳入在收益率方面并非完全相关的证券，可以显著降低投资组合的风险。这一原则同样适用于公司间的并购。两家拥有不同产品线的公司的合并，称为*混合兼并*，能够产生被认为是极具益处的分散化效应。假设一家公司销售的产品具有抗衰退特性，那么集团中一个部门盈利的下降将被另一个部门稳定的盈利所抵消。最终的结果将是，尽管经济趋势不断变化，但仍能获得相对稳定的收入流。

### 24.7 总结

本章讨论了风险与分散化的基本概念，以及它们如何与CAPM相关。推导CAPM本身的步骤已经给出，并证明了CAPM是资本市场线理论的延伸。CAPM在财务管理中的可能用途也已指明。

引入了贝塔系数的概念及其对财务经理的重要性。贝塔系数代表公司的系统性风险，是特定公司的证券或投资组合风险与市场平均水平之间的比较度量。通过研究贝塔系数以及其他重要财务变量对贝塔系数大小的影响，进一步讨论了系统性风险。

介绍了最小二乘法及其应用，并将基于最小二乘法的贝塔预测与基于市场信息、会计信息以及两者组合的复合预测因子贝塔预测进行了比较。复合预测因子似乎比单独使用市场信息或会计信息的预测得出更好的预测结果。

### 附录 24A：风险-收益关系的实证证据

CAPM的有效性可以通过观察市场上实际持有的投资组合得到部分证实。风险与收益之间存在两个主要关系。首先，有效投资组合的收益率是其风险（以标准差衡量）的线性函数。这由资本市场线阐明。其次，单个资产的收益率由其对投资组合的风险贡献决定，这由贝塔系数衡量，贝塔系数与证券的预期收益率之间存在线性关系。这由证券市场线阐明。

共同基金的表现可用于检验CML关于风险与收益之间线性关系的解释力。共同基金由专业管理，因此是最常见的投资组合类型，便于进行比较测试。夏普（Sharpe, 1966）进行了一项研究，以测试基金的表现及其收益率与风险随时间的关系。夏普计算了1954年至1963年间34只共同基金的年平均收益率及其标准差。他的模型意味着，风险更高的投资组合将获得更高的回报。夏普发现所有34只基金都符合这一情况。他计算了平均收益与其标准差之间的相关性为0.836，表明超过80%的收益差异是由于风险差异造成的。

夏普还发现，除了在风险极高的区域外，收益率与风险之间存在线性关系。夏普的研究为CML能够解释投资组合理论和市场中风险与收益之间的关系这一观点提供了基本支持。

詹森（Jensen, 1969）进行了另一项研究。他研究了贝塔系数（市场敏感性）与共同基金预期收益之间的相关性。基于对115只共同基金在9年期间的分析，他得出结论认为，高收益与高波动性或高系统性风险相关。他还发现有证据表明贝塔系数是衡量风险的有效且准确的指标。

夏普和詹森关于共同基金风险与收益的研究都表明，在共同基金之间确实存在实证性的风险-收益关系。（然而，夏普使用资本市场线进行其实证检验，而詹森则使用了夏普（1964）推导出的证券市场线。）

风险-收益关系的第二个含义是，单个资产的风险溢价取决于每个资产对整个投资组合风险程度的贡献。

CAPM是一个简单的线性模型，以预期收益率和预期风险表示。在其*事前*形式中：

$$E(R_i) = R_f + [E(R_m) - R_f]\beta_i$$

尽管上述许多模型的扩展支持这种简单的线性形式，但其他研究表明它可能不是线性的，除了贝塔系数外还需要其他因素来解释$E(R_i)$，或者$R_f$并非合适无风险利率。

实证检验理论CAPM的第一步是将其从期望（*事前*）形式转换为使用观测数据的形式。平均而言，资产的预期收益率等于已实现收益率。这可以写为

> $R_{it} = E(R_{it}) + \beta_i \delta_{mt} + e_{it}$,

其中

> $\delta_{mt} = R_{mt} - E(R_{mt})$;
$E(\delta_{mt}) = 0$;
$e_{it} = a random error term$;
$\text{Cov}(e_{it}, \delta_{mt}) = 0$;
$\text{Cov}(e_{it}, e_{it-1}) = 0$; 且
$\beta_{it} = \text{Cov}(R_{it}R_{mt})\text{Var}(R_{mt})$.

当CAPM进行实证检验时，通常写成以下形式：

> $R'_{pt} = \gamma_0 + \gamma_1 \beta_p + e_{pt}$,

其中

> $\gamma_1 = \overline{R}_{mt} - \overline{R}_{ft}$
$R'_{pt} = R_{pt} - R_{ft}$.

这些关系可以陈述如下。

- (1) 截距项$\gamma_0$不应与零有显著差异。
- (2) 贝塔系数应是解释风险资产收益率的唯一因素。如果为了尝试解释收益而包含其他项，如残差方差、股息收益率、市盈率、公司规模或贝塔平方，它们应没有解释力。
- (3) 关系应与贝塔系数呈线性。
- (4) 贝塔系数的系数，“II”应等于$\overline{R}_{mt} - \overline{R}_{ft}$。
- (5) 当方程在很长时期内进行估计时，市场组合的收益率应高于无风险利率。

詹森（Jensen, 1972）的工作对该领域截至当时的理论发展和实证工作进行了全面而统一的回顾。在他的论文中他指出：

该领域原始论文的主要结果在于证明了可以推导出个人对资产的需求函数，将这些需求加总以获得均衡价格（或预期收益），并表示为潜在可测量的市场参数的函数。因此，该模型变得可检验。

现在让我们总结一下道格拉斯（Douglas, 1969）、布莱克等人（Black et al., 1972）以及法玛和麦克贝思（Fama and MacBeth, 1973）的实证工作。CAPM的首次发表的测试是由道格拉斯（Douglas, 1969）进行的，他将大量横截面样本的普通股收益率对其自身方差以及通过市场模型获得的贝塔系数$\beta_i$进行了回归。他的结果与夏普-林特纳-莫辛（S–L–M）模型不符，因为他发现收益率与证券的方差正相关，但与收益率指数的协方差无关。

道格拉斯还总结了林特纳（Lintner, 1965）的一些工作，林特纳从典型的市场模型中估计贝塔。然后道格拉斯增加了一项误差项的标准差（作为非系统性风险的代理）。他发现非系统性风险的系数为正且显著，截距项高于合适的无风险利率，市场风险溢价的系数则过低。

布莱克等人观察到横截面检验可能无法直接验证CAPM，于是他们着手构建了一种他们认为更强大的时间序列检验。他们的结果使他们断言，CAPM的通常形式CAPM未能准确描述证券收益的结构。他们的研究结果表明，$\beta$值不为零，且与风险水平直接相关。低$\beta$证券的平均收益显著高于模型预测值，而高风险证券的平均收益则显著低于模型预测值。他们进而主张采用双因子模型：

$$R_{it} = (1 - \beta_i)R_{zt} + \beta_i(R_{mt}) + e_{it}.$$
(24.25)

若$E(R_z) = 0$，则S–L–M CAPM将与此模型一致。然而，截距项的横截面项是一个非零常数。随后，他们试图在Black的零$\beta$模型中为这一发现寻找理论依据。

Fama和MacBeth (1973)检验了：(1) 投资组合收益与投资组合$\beta$之间的线性关系；(2) 除$\beta$外，非系统性风险是否对投资组合收益与风险度量之间的关系产生影响。他们的基本估计方程为

$$\bar{R}_{it} = \tilde{\gamma}_{0t} + \tilde{\gamma}_{1t}\bar{\beta}_i + \tilde{\gamma}_{2t}\bar{\beta}_i^2 + \tilde{\gamma}_{3t}\bar{\sigma}_i^2(\mu) + \tilde{e}_{it},$$
(24.26)

其中$\tilde{\gamma}_{0t}$是截距项，$\bar{\beta}_i$是投资组合$i$中所有个股$\beta_i$的平均值，$\bar{\sigma}_i(\mu)$是投资组合$j$中所有证券残差标准差的平均值。

尽管他们发现，除了投资组合$\beta$外，还有其他变量系统性地影响各期收益（这些变量显然与投资组合的平均$\beta$平方以及$\beta$以外的风险因子有关），但他们将后者视为“几乎可以肯定是代理变量”，因为“在我们的随机风险-收益模型中，没有理由让它们存在”。他们的结果似乎表明S–L–M模型并不成立。截距因子$\tilde{\gamma}_{0t}$通常大于$R_F$，而$\tilde{\gamma}_{1t}$则远小于$\bar{R}_m - \bar{R}_f$。这似乎表明零$\beta$模型与数据更为一致。

Blume和Husick (1973)发现了经验证据，表明历史收益率有时可能预示未来$\beta$的变化，并且交易成本较高的股票应产生略高的总预期收益。他们的数据表明，$\beta$并非随时间保持不变，而是随价格变化而变化。在解释未来收益或未来$\beta$时，交易成本效应似乎不如价格的信息效应重要。因此，收益生成过程可能比假设的更为复杂。

Blume和Friend (1973)从理论和实证两方面探讨了CAPM未能充分解释金融资产差异化收益的原因。从实证上看，二战后三个不同时期纽约证券交易所股票所隐含的风险-收益权衡关系，对CAPM（无论是S–L–M形式还是零$\beta$形式）的有效性提出了质疑。然而，他们确实证实了纽约证券交易所股票收益关系的线性特征。

Rosenberg和McKibben (1973)观察到，普通股收益风险的预测可以基于公司的基本会计数据，也可以基于股票价格的历史数据。本文试图结合这两种信息源以提供有效的预测。他们构建了一个参数的随机模型，并使用均方误差作为评估预测器预测性能的标准。他们得出结论，结果“有力地证实了基于会计描述符的特定风险预测的有用性”。

Merton (1980)关注市场预期收益的估计。他指出，当前估计预期市场收益的做法是将历史平均实现超额市场收益加上当前观察到的利率。然而，尽管该模型明确反映了市场收益对利率的依赖性，却未能考虑市场风险水平变化的影响。本文详细阐述了三种均衡预期市场收益模型，并推导和应用了包含“均衡预期市场超额收益必须为正”这一先验限制的估计程序，数据期为1926–1978年。以下是该研究的主要结论。

- (1) 上述非负限制应明确包含在模型设定中。
- (2) 使用实现收益的估计量应针对异方差性进行调整。

Roll (1977)对CAPM的实证检验提出了批评。尽管承认该理论原则上是可检验的，但他断言“文献中尚未出现针对该理论的正确且明确的检验，实际上未来也不可能完成这样的检验”。这一结论源于个股收益$\beta$线性关系与市场组合均值-方差有效性之间的数学等价性。

因此，任何有效的检验都以完全了解市场组合构成为前提。Roll从其理论研究中报告的主要结果包括：

- (1) 唯一可检验的假设是市场组合是均值-方差有效的。
- (2) CAPM所有其他所谓的推论都不能独立检验。
- (3) 在任何样本中，总会存在无限多个事后均值-方差有效的投资组合；无论真实市场组合是否均值-方差有效，计算出的$\beta$都将精确满足线性关系。
- (4) 除非确切知道真实市场组合的构成并将其用于检验，否则该理论不可检验。
- (5) 使用市场组合的代理变量并不能解决问题，因为即使真实市场组合并非均值-方差有效，代理变量本身也可能是均值-方差有效的，反之亦然。
- (6) 拒绝S–L–M模型的实证检验结果，与S–L–M模型以及所测度市场组合的设定误差是完全兼容的。
- (7) 如果所选指数是均值-方差有效的，那么所有资产的$\beta$都通过相同的线性函数与其平均收益相关（所有资产和投资组合都精确落在SML上）。
- (8) 对于使用均值-方差无效指数得到的任何业绩排序，都存在另一个无效指数可以逆转该排序。

Roll的批评是对大多数公认的CAPM理论实证证据的广泛质疑。

## 半强式有效市场假说中的异常现象

半强式有效市场假说中有三个异常现象值得注意。四位作者——Basu、Banz、Reinganum和Keim——探讨了这三个异常现象：(1) 市盈率；(2) 规模效应；(3) 一月效应。

Basu (1977)通过实证指出，经风险调整后，低市盈率公司的收益超过高市盈率公司。如果这是真的，那么这对市场效率或CAPM的有效性（或两者）都有影响。然而，Basu发现，在调整交易成本、税收等因素后，超额收益变得如此之小，以至于不显著。因此，CAPM和市场效率得到了支持。在推测市盈率差异为何会影响公司收益时，我们认为这种关系可能涉及公司的债务融资能力。低市盈率可能表明比高市盈率更难筹集资本。这种融资困难可能导致不同公司的借贷利率不同。因此，Brennan版本的标准CAPM定价模型可能更适用。或者，APT模型在定价资产时可能更合适，因为其中涉及的一个因子捕捉了市盈率效应。

Reinganum (1981)也实证检验了市盈率效应，发现了与Basu相同的结果。此外，Reinganum关注市场的效率性。为了观察市场是否具有信息效率，Reinganum还考察了市盈率既不高也不低的公司的收益。他发现这些公司的定价是正确的。根据这些结果，他推测市场是信息有效的，但CAPM没有考虑市盈率对收益的影响。因此，将市盈率效应作为其因子之一的APT模型可能优于CAPM模型。

Banz (1981)实证检验了公司规模效应，发现小公司股票收益高于大公司股票收益。Banz认为，市盈率是公司规模的代理变量，而非相反。他关于这一异常现象为何存在的推测主要围绕信息分布。小公司的信息分布有些有限，这导致投资者对购买其股票持谨慎态度，从而压低了价格。Banz提出，APT估值模型可能比CAPM更稳健，因为APT可以通过使用市盈率作为规模效应的代理变量来捕捉规模效应。由于信息分布影响公司筹集资本的能力（关于公司的信息较少可能导致公司支付资本溢价），该溢价表明不同公司的借贷利率并不相同。Brennan (1971)提供了一个捕捉不同借贷利率的估值模型。该模型可用于大公司和小公司利率不同的情况。如果小公司不在资本市场借款，那么Black的无借款CAPM将比标准CAPM更合适。

Keim (1983)实证检验了最令人困惑的异常现象之一——一月效应。他发现，对于有超额收益的股票，超过50%的超额收益是在一月份实现的。此外，一月超额收益的50%发生在一月的第一周。这种在纳税年度结束后一个月内出现超额收益的现象，在英国也得到了实证发现。尽管Keim没有为这一现象提供理论解释，但其他人试图寻找税收此异常现象的原因何在？有观点认为，一种可能的解释是投资者在一月而非十二月出售资产，以将资本利得税推迟到下一个纳税年度。与市盈率效应和规模效应不同，该异常现象没有明确的代理变量可用于套利定价理论模型。资本资产定价模型无法很好地捕捉这一效应，并且由于该效应缺乏任何理论或经济原理支持，任何估值模型都很难对其作出解释。

许多作者似乎都得出结论，标准资本资产定价模型表现不佳，应考虑采用其他估值模型来解释这些异常现象。这可能暗示，证券分析与投资组合管理技术可用于战胜市场。

### 附录 24B：复合预测方法

大多数预测都包含一些独立于其他预测的信息；因此，将这些预测进行组合，其表现通常优于任何单一预测。

纳尔逊 (1973) 已证明，无偏预测的组合预测也是无偏的。设有 $n$ 个个体无偏预测 $X_i(i = 1, 2, \ldots, n)$，对应 $n$ 个权重 $a_i$（每个权重均大于或等于零，且所有权重之和为一），组合预测为 $X$，则 $X$ 的值由下式给出：

$$X = \sum_{i=1}^{n} a_i X_i \quad \sum_{i=1}^{n} a_i = 1, \quad a_i \geq 0.$$

$X$ 的期望值为：

$$E(X) = E\left(\sum_{i=1}^{n} a_i X_i\right) = \sum_{i=1}^{n} a_i E(X_i) = \sum_{i=1}^{n} a_i(\mu_x) = \mu_x$$

其中 $\mu_x$ 是 $X_i$ 的期望值。因此，$n$ 个无偏预测组合的期望值本身也是无偏的。

然而，如果组合的 $n$ 个预测中有 $m$ 个是有偏的，则结果通常是一个有偏的组合预测。令第 $i$ 个有偏预测的期望值表示为 $E(X_i) = \mu_x + \epsilon_i$，则组合偏差可表示如下：

$$E(X) = \sum_{i=1}^{n} a_i E(X_i)$$
$$= \sum_{i=1}^{m} a_i(\mu + \epsilon_i) + \sum_{i=m+1}^{n} a_i(\mu_x)$$
$$= \mu_x + \sum_{i=1}^{m} a_i \epsilon_i$$

由 $m$ 个有偏预测组成的组合，其偏差由各预测偏差的组合决定。这表明，有偏预测的组合只有在 $\sum_{i=1}^{m} a_i \epsilon_i = 0$ 时才是无偏的。特别是，组合两个预测（一个具有正偏差，一个具有负偏差），通过适当选择权重，可以得到一个无偏组合。然而，对于偏差不能相互抵消的有偏预测，并且假设不希望将有偏预测的权重设为零，则可以选取众多权重组合，每一种组合都能给出一个无偏组合。

权重的选择可以遵循多种方法，从有些简单的经验法则到更复杂的加法规则。一个经验法则是，当有多个备选预测可用但缺乏各预测的历史表现记录时，用户可以通过计算它们的简单平均值来组合所有预测。

一些加法规则可能会将计量经济学预测和 ARIMA 预测组合成如下形式的线性组合预测：

$$A_t = B_1(\text{Econometric})_t + B_2(\text{ARIMA})_t + \epsilon_t, \qquad (24.27)$$

其中：

- $A_t$ = 时期 $t$ 的实际值；
- $B_1$ 和 $B_2$ = 固定系数；且
- $\epsilon_t$ = 组合预测误差。

对式 (24.27) 进行最小二乘拟合，需要在 $B_1$ 和 $B_2$ 的取值上使误差平方和最小化，因此提供了样本期内的最小均方误差线性组合预测。若计量经济学模型和 ARIMA 预测各自都是无偏的，则式 (24.27) 可改写为：

$$A_t = B(\text{Econometric}) + (1 - B)(\text{ARIMA})_t + \epsilon_t \quad (24.28)$$

式 (24.28) 中 $B$ 的最小二乘估计量由下式给出：

$$\hat{B} = \frac{\sum_{i=1}^N [(ECM)_i - (ARIMA)_i][A_i - (ARIMA)_i]}{\sum_{i=1}^N [(ECM)_i - (ARIMA)_i]^2} \quad (24.29)$$

其中 $(ECM)_t$ 和 $(ARIMA)_t$ 分别代表来自计量经济学模型和 ARIMA 模型的预测值。可见，式 (24.29) 是 ARIMA 预测误差 $[A_t - (ARIMA)_t]$ 对两种预测差值的回归系数。正如看起来相当合理的那样，两种预测之差解释 $(ARIMA)_t$ 所产生误差的能力越强，赋予 $(Econometric)_t$ 的权重就越大。

组合预测可以被视为预测的投资组合。如果计量经济学模型和 ARIMA 的误差分别记为 $u_{1t}$ 和 $u_{2t}$，那么由式 (24.28) 可知，组合预测误差为：

$$\epsilon_t = B(u_{1t}) + (1 - B)(u_{2t}) \quad (24.30)$$

组合误差是个体误差的加权平均。目标是在给定期望值的情况下，最小化加权平均的方差。对于预测组合而言，如果个体预测是无偏的，加权平均的期望值总是为零；或者可以通过加上一个适当的常数使其期望值为零。

在有限样本观测值上最小化组合误差方差，可得 $B$ 的估计值：

$$\hat{B} = \frac{s_2^2 - s_{12}}{s_1^2 + s_2^2 - 2s_{12}} \quad (24.31)$$

其中 $s_1^2$、$s_2^2$ 和 $s_{12}$ 分别是 $u_{1t}$ 的样本方差、$u_{2t}$ 的样本方差，以及 $u_{1t}$ 和 $u_{2t}$ 的样本协方差。对于大样本，或者当方差 $\text{Var}(u_{1t})$ 和 $\text{Var}(u_{2t})$ 以及协方差 $\text{Cov}(u_{1t}, u_{2t})$ 已知时，式 (24.31) 变为：

$$B = \frac{\text{Var}(u_{2t}) - \text{Cov}(u_{1t}, u_{2t})}{\text{Var}(u_{1t}) + \text{Var}(u_{2t}) - 2\text{Cov}(u_{1t}, u_{2t})} \quad (24.32)$$

可见，最小方差权重取决于个体误差之间的协方差及其各自的方差。保持协方差不变，ARIMA 误差的方差相对于计量经济学误差的方差越大，赋予计量经济学预测的权重就越大。

## 参考文献

Banz, R. W. “普通股市值与收益之间的关系。” *金融经济学杂志*, 第9卷 (1981年3月), 第3–18页.

Basu, S. “基于市盈率的普通股投资表现：对有效市场假说的检验。” *金融杂志*, 第32卷 (1977年6月), 第663–682页.

Beaver, W., P. Kettler 和 M. Scholes. “市场决定的风险度量与会计决定的风险度量之间的关联。” *会计评论*, 第45卷 (1970年10月), 第654–682页.

Black, F., M. C. Jensen 和 M. Scholes. “资本资产定价模型：一些实证检验，” 载于 M. C. Jensen (编), *资本市场理论研究*, 第20–46页. 纽约: Praeger, 1972.

Blume, M. E. “论风险的评估。” *金融杂志*, 第26卷 (1971年3月), 第1–10页.

Blume, M. E. 和 F. Husick. “价格、贝塔系数与交易所上市。” *金融杂志*, 第28卷 (1973年3月), 第283–299页.

Blume, M. E. 和 I. Friend. “资本资产定价模型新探。” *金融杂志*, 第28卷 (1973年3月), 第19–34页.

Brandt, J. 和 David A. Bessie, (1981年2月), “复合预测：在美国生猪价格上的应用,” *美国农业经济学杂志* 第63卷, 第1期 第135–140页.

Brennan, M. J. “借贷利率差异下的资本市场均衡。” *金融与定量分析杂志*, 第7卷 (1971年12月), 第1197–1205页.

Chen, P. J., S. S. Chen, 和 Y.C. Shih. “资本资产定价模型的演进。” *定量金融与会计评论*. 第42卷, 第3期, 第415-448页. (2014)

Douglas, G. W. “股票市场中的风险：对市场效率的实证评估。” *耶鲁经济论文*, 第9卷 (1969年春), 第3–45页.

Elton, E. J., M. J. Gruber, S. J. Brown 和 W. N. Goetzmann. *现代投资组合理论与投资分析*, 第7版. 纽约: John Wiley & Sons, 2006.

Fabozzi, F. J. 和 J. C. Francis. “贝塔作为随机系数。” *金融与定量分析杂志*, 第13卷 (1978年3月), 第101–116页.

Fama, E. F. “风险、收益与均衡：一些澄清性评论。” *金融杂志*, 第23卷 (1968年3月), 第29–40页.

Fama, E. F. 和 J. MacBeth. “风险、收益与均衡：实证检验。” *政治经济学杂志*, 第31卷 (1973年5–6月), 第607–636页.

Francis, J. C. *投资：分析与管理*, 第4版. 纽约, NY: McGraw-Hill Book Company, 1986.

Greene, W. H., *计量经济学分析*, 第8版., 新泽西: Prentice Hall, 2017.

Gu, S., B. Kelly, 和 D. Xiu. “通过机器学习的实证资产定价。” *工作论文*. 2018.

Harvey, C.R., Y. Liu, 和 H. Zhu. “…以及横截面预期收益。” *金融研究评论*, 第29卷, 第1期, 2016年1月1日, 第5–68页.

Higgins, R. C. “公司能负担多少增长？” *金融管理*, 第6卷 (1977), 第7–16页.

Higgins, R. C. “通货膨胀下的可持续增长。” *金融管理*, 第10卷 (1981), 第36–40页.

Higgins, R. C. *财务分析*, 第9版. 纽约, NY: McGraw-Hill, Inc. 2008.

Jensen, M. C. “资本市场：理论与证据。” *贝尔经济与管理科学杂志*, 第3卷 (1972年秋), 第357–398页.

Jensen, M. C. “风险、资本资产定价与投资组合评估。” *商业杂志*, 第42卷 (1969年4月), 第607–636页.

Keim, D. B. “规模相关异常与股票收益季节性：进一步实证证据。” *金融经济学杂志*, 第11卷 (1983年6月), 第13–32页.

Lee, A. C., J. C. Lee 和 C. F. Lee (2017). 财务分析、规划与预测：理论与应用. 第3版. 世界科学出版社. 新加坡.

Lee, A. C., J. C. Lee 和 C. F. Lee. *财务分析与规划与预测：理论与应用*. 新加坡: 世界科学出版社, 2009.

Lee, C. F. 和 S. N. Chen. “用于重新审视风险分解方法与风险收益关系检验的随机系数模型。” *经济学与商业季刊评论*, 第20卷 (1980年3月), 第58–69页.

Lee, C. F., A. C. Lee 和 J. C. Lee . *定量金融与风险管理手册*. 纽约: Springer, 2010.

Lee, C. F., M. C. Gupta, H. Y. Chen 和 A. C. Lee. “不确定性下的最优股利支付率与灵活性假说：理论与实证证据” *公司金融杂志* 第17卷 (2011年6月), 第483–501页.

Lee, C. F., P. Newbold, J. E. Finnerty 和 C. C. Chu. “论基于会计、基于市场与基于组合的贝塔预测：方法与启示。” *金融评论*, 第21卷 (1986年2月), 第51–68页.

Lee, Cheng-Few, John C. Lee, 和 Alice C. Lee (2013a). 商业与金融经济学统计学. 第3版. Springer. 纽约.

Lee, Cheng-Few, Joseph Finnerty, John Lee, Alice C Lee, 和 Donald Wort. 证券分析、投资组合管理与金融衍生品. 世界科学出版社. 新加坡. 2013b.

Lee, Cheng-Few, P. Newbold, J. E. Finnerty 和 C. C. Chu. “论基于会计、基于市场与基于组合的贝塔预测：方法与启示。” *金融评论*, 第21卷 (1986年2月), 第51–68页.

Lee, C.F. 和 G. Yen. “有效市场假说：过去、现在与未来” *太平洋盆地金融市场与政策评论*, 第11卷, 第02期, 第305-329页 (2008).

Lee, C.F., J. Finnerty, J. Lee, A.C. Lee, 和 D. Wort. 证券分析、投资组合管理与金融衍生品. 新加坡: 世界科学出版社, 2013c.

Lintner, J. “风险资产估值与股票投资组合及资本预算中风险投资的选择。” *经济学与统计学评论*, 第47卷 (1965年2月), 第13–37页.

Merton, R. C. “论市场预期收益的估计：一项探索性研究。” *金融经济学杂志*, 第8卷 (1980年12月), 第323–361页.

## 参考文献

Miller, M. and M. Scholes. “与风险相关的回报率：对近期一些发现的重新审视”，收录于 M. C. Jensen (编), *资本市场理论研究*, pp. 47–78. New York, NY: Praeger, 1972.

Mincer, J. and V. Zarnowitz. “经济预测的评估”，收录于 J. Mincer (编), *经济预测与预期*. New York, NY: National Bureau of Economic Research, 1969, pp. 1–46.

Mossin, J. “资本资产市场中的均衡。” *Econometria*, v. 34 (October 1966), pp. 768–873.

Reinganum, M. R. “资本资产定价模型的误设：基于收益率与市场价值的实证异常。” *Journal of Financial Economics*, v. 8 (March 1981), pp. 19–46.

Roll, R. “对资产定价理论检验的批评——第一部分：论理论的过去与潜在可检验性。” *Journal of Financial Economics*, v. 4 (March 1977), pp. 129–176.

Roll, R. “当绩效由证券市场线衡量时的模糊性。” *Journal of Finance*, v. 33 (September 1978), pp. 1051–1069.

Rosenberg, B. and V. Marathe. “资本资产定价假设的检验。” 研究计划工作论文第32号。加州大学伯克利分校商业与公共管理研究生院, May 1975.

Rosenberg, B. and W. McKibben. “普通股系统风险与特定风险的预测。” *Journal of Finance and Quantitative Analysis*, v. 8 (March 1973), pp. 317–333.

Rubinstein, M. E. “公司财务理论的均值-方差综合。” *Journal of Finance*, v. 28 (March 1973), pp. 167–168.

Sharpe, W. “资本资产定价：风险条件下市场均衡理论。” *Journal of Finance*, v. 19 (September 1964), pp. 425–442.

Sharpe, W. “共同基金业绩。” *Journal of Business*, v. 39 (January 1966), pp. 119–138.

Sunder, S. “市场风险的平稳性：个股的随机系数检验。” *Journal of Finance*, v. 35 (September 1980), pp. 883–896.

Vasicek, O. A. “关于使用截面信息进行证券贝叶斯贝塔估计的说明。” *Journal of Finance*, v. 28 (December 1973), pp. 1233–1239.

### 25.1 引言

单指数模型与多指数模型的本质区别在于其假设：单指数模型仅使用市场来解释证券或投资组合的回报。多指数模型则通过使用多个指数来描述投资组合回报。投资者可以通过寻求一个代表市场的指数，以及代表其成分证券所属行业或体现某些其他共同因素的指数，来量化投资组合的回报。本章稍后将详细讨论多指数模型；目前讨论的重点是单指数模型。我们在第25.2节讨论单指数模型，在下一节，第25.3节讨论多指数模型。最后，第25.4节对本章进行总结。

### 25.2 单指数模型

将指数模型从马科维茨的投资组合理论中简化出来的一个主要假设是，投资组合中包含的个股之间的协方差为零。该假设大大减少了寻找有效投资组合集合所需的计算量。使用指数模型需要对指数的参数进行额外的统计估计；然而，与忽略证券间协方差项所带来的计算量减少相比，这些增加是次要的。正如马科维茨（1959）所建议的，单指数模型由夏普（1970）充分发展，他假设协方差可以被忽略。单个证券的回报与两个因素相关——一个随机效应和某个基础市场指数的表现。用符号表示为：

$$R_{it} = a_i + b_i R_{It} + e_{it} \tag{25.1}$$

其中
$a_i$ 和 $b_i$ = 第 $i$ 家公司的回归参数；
$R_{It}$ = 某个基础市场指数的第 $t$ 期回报；
$R_{it}$ = 证券 $i$ 的第 $t$ 期回报；以及
$e_{it}$ = 证券 $i$ 的第 $t$ 期随机效应。

方程 (25.1) 即市场模型。该回归对随机效应项做出了几个假设。

1.  证券 $i$ 的第 $t$ 期随机效应的期望值为零。更明确地说，$E(e_{it}) = 0$。
2.  误差项的方差是常数。这等同于假设误差是同方差的。
3.  误差与市场回报之间没有关系：$\text{Cov}(e_{it}, R_{It}) = 0$。
4.  随机效应不存在序列相关：$E(e_{it}, e_{it + n}) = 0$。
5.  证券 $i$ 的随机效应与任何其他证券的任何其他随机效应无关：$E(e_{it}, e_{jt}) = 0$。

第五个假设保证了回归系数 $a_i$ 和 $b_i$ 是真实参数的最佳无偏线性估计量。

有必要考察上述假设的一些结果。证券 $i$ 回报的期望值等于截距、经调整的市场指数回报与某个随机效应之和。这可以表示为

$$E(R_i) = E(a_i + b_i R_{It} + e_{it})$$
$$= E(a_i) + E(b_i R_{It}) + E(e_{it})$$

由于 $a_i$ 和 $b_i$ 是常数，且 $E(e_{it})$ 等于零：

$$r_i = E(R_i) = a_i + b_i r_I,$$

其中 $r_I$ 等于市场指数回报的均值。

如果证券 $i$ 回报的均值等于 $r_i$，那么证券 $i$ 的方差就等于偏离 $r_{it}$ 的平方的期望值。这可以转化为

$$\sigma_i^2 = E(R_{it} - r_i)^2$$
$$= E[(a_i + b_i R_{It} + e_{it}) - (a_i + b_i r_I)]^2$$
$$= E[b_i(R_{It} - r_I) + e_{it}]^2$$
$$= b_i^2 E(R_{It} - r_I)^2 + 2b_i E[e_{it}(R_{It} - r_I)] + E(e_{it})^2$$

根据第三个假设，随机效应与市场指数回报偏差之间的协方差为零；此外，平方误差的期望值等于随机效应的方差。因此：

$$\sigma_i^2 = b_i^2 E(R_{It} - r_I)^2 + E(e_{it})^2$$
$$= b_i^2 \sigma_I^2 + \sigma_{ei}^2$$

这等同于说，证券回报的方差由市场方差的某个经调整的量（通常称为系统风险）加上该特定证券独有的随机效应方差（非系统风险）构成。

从这些假设中需要考察的最后一个结果涉及一点抽象性，即考虑了两个证券与市场指数之间互动的可能性。据推测，由于两个不同证券的回报变化之间没有相互关联，而只是与市场指数相连，因此这两个证券之间的协方差可以从市场指数的双重调整方差中推导出来（第一次根据第一个证券与市场的 $b$ 系数调整，第二次根据第二个证券与市场的 $b$ 系数调整）。研究从两个证券的协方差陈述开始：

$$\sigma_{ij} = E[(R_{it} - r_i)(R_{jt} - r_j)]$$
$$= E[((a_i + b_i R_{It} + e_{it})(a_i + b_i r_I))$$
$$\times ((a_j + b_j R_{It} + e_{jt})(a_j + b_j r_I))]$$
$$= E[(b_i(R_{It} - r_I) + e_{it}) \times (b_j(R_{It} - r_I) + e_{jt})]$$
$$= b_i b_j E(R_{It} - r_I)^2 + b_i E(e_{jt}(R_{It} - r_I))$$
$$+ b_j E(e_{it}(R_{It} - r_I)) + E(e_{it}e_{jt})$$

由于根据第三和第四个假设，最后求和式的后三项等于零：

$$\sigma_{ij} = b_i b_j \sigma_I^2.$$

使用马科维茨模型所需的计算数量为 $N + (N^2 - N)/2$。对于一个包含一百只证券的投资组合，这相当于 5,050 次计算。使用夏普单指数模型，只需要 881 个各种证券-回归系数的估计值，以及仅一次方差计算，即市场回报的方差。

另外，单指数模型还需要估计881个非系统性风险$\sigma_{\epsilon i}^2$。因此，单指数模型大大减少了所需的输入信息。$^{1}$

#### 25.2.1 推导单指数模型

目前为止，我们仅使用了夏普单指数模型来研究单只证券$i$的收益率如何由其与市场指数收益率的关系决定。

##### 25.2.1.1 投资组合的期望收益率

现在考虑一个包含$n$只证券的投资组合的收益率。一个包含$n$只证券的投资组合的收益率是各成分证券个别收益率的加权总和。用符号表示为：

$E(R_{pt}) = \sum_{i=1}^n x_i E(R_i)$

其中$R_{pt}$是投资组合在$t$期的收益率，$X_i$是与第$i$只证券相关的权重。

$R_{it} = a_i + b_i R_{It} + e_{it}$

$R_{pt} = \sum_{i=1}^n x_i(a_i + b_i R_{It} + e_{it})$

$= \sum_{i=1}^n x_i(a_i + e_{it}) + \sum_{i=1}^n x_i(b_i R_{It})$  (25.8a)

$= \sum_{i=1}^n x_i a_i + \sum_{i=1}^n (x_i b_i)(R_{It}) + \sum_{i=1}^n x_i e_{it}$

因此，

$E(R_{pt}) = \sum_{i=1}^n x_i a_i + \sum_{i=1}^n (x_i b_i)E(R_{It})$  (25.8b)

这个方程表明，投资组合的收益率可以分解为各证券特有加权收益率的总和，以及市场指数加权调整收益率的总和。因此，该投资组合可以被视为$n$只基本证券的组合，以及从市场指数投资中获得的加权调整收益率。

##### 25.2.1.2 投资组合的方差

为了推导投资组合的方差$\sigma_p^2$，首先考虑投资组合的平均收益率等于其期望收益率。然后，根据公式(25.5)和(25.7)中$\sigma_p^2$的定义，我们得到

$\sigma_p^2 = E\left[(R_{pt} - E(R_{pt}))^2\right]$

$= \sum_{i=1}^n x_i^2 \sigma_{\epsilon i}^2 + \sum_{i=1}^n \sum_{j=1}^n x_i x_j b_i b_j \sigma_I^2$  (25.9)

$= \left[\sum_{i=1}^n x_i b_i\right]\left[\sum_{j=1}^n x_j b_j\right] \sigma_I^2 + \sum_{i=1}^n x_i^2 \sigma_{\epsilon i}^2$

由于$b_i$系数的加权总和等于投资组合的系数 $\sum_{i=1}^n x_i b_i = b_p$，同理 $\sum_{j=1}^n x_j b_j = b_p$。因此，上式简化为

$$\sigma_p^2 = b_p^2 \sigma_I^2 + \sum_{i=1}^n x_i^2 \sigma_{ei}^2 \quad (25.81)$$

当投资组合中成分证券的数量接近15时，通过分散化降低了成分证券的特有风险。在公式(25.81)中，最后一项——随机效应方差的加权和，随着$n$的增加趋近于零。因此，同样地，随着证券数量的增加，非系统性风险降低，投资组合的剩余风险就是市场指数的调整方差。示例25.1进一步说明了这一概念。

**示例 25.1** 给定以下信息，该投资组合的$\beta$值（$b_p$）应为多少？

$$\sigma_p^2 = 0.082 \quad \sigma_I^2 = 0.021 \quad \sum_{i=1}^n x_i^2 \sigma_{ei}^2 = 0.04$$

**解答**
将相关信息代入公式(25.81)：

$$b_p^2 = \frac{\sigma_p^2 - \sum_{i=1}^n x_i^2 \sigma_{ei}^2}{\sigma_I^2} = \frac{0.082 - 0.04}{0.021} = 2.0$$

因此，$b_p = 1.414$。

公式(25.8b)意味着，该投资组合可被视为投资于$n$只基本证券和对市场的加权调整投资，即

$$\sum_{i=1}^n (x_i b_i) E(R_{It}).$$

市场收益率可以分解为期望收益率加上某些随机效应的组合。当该随机效应为正时，市场氛围看涨；当其为负时，市场氛围看跌。用符号表示为：

$$R_{It} = E(R_{It}) + e_{n+1,t} = a_{n+1} + e_{n+1,t} \quad (25.11)$$

这一小段代数处理使得对市场的加权调整投资可以被视为投资于一只人工证券，即该$n$只证券投资组合中的第$(n + 1)$只证券。这只第$(n + 1)$只证券的权重是$n$个权重乘以它们各自与市场指数的相关系数的总和。因此：

$$x_{n+1} = \sum_{i=1}^n x_i b_i. \quad (25.12)$$

导致这种符号差异并定义第$(n + 1)$只证券收益率和权重的原因在于，公式(25.8)可以简化，从而为投资组合分析提供一个可操作的模型。将关于$X_{n+1}$和$R_{It}$的最后结果代入公式(25.8b)得到

$$R_{pt} = \sum_{i=1}^{n} x_i(a_i + e_{it}) + x_{n+1}(a_{n+1} + e_{n+1,t})$$
$$= \sum_{i=1}^{n+1} x_i(a_i + e_{it})$$

由于随机效应项的期望值为零，在应用期望算子后得到的总和可以表示为

$$E(R_{pt}) = \sum_{i=1}^{n} x_i a_i + x_{n+1} E(R_{It})$$
$$= \sum_{i=1}^{n+1} x_i a_i$$

这得出了一个易于应用于投资组合分析的投资组合收益率公式。然而，在继续之前，有必要简化方差公式，以便也能使用它。

记住，投资组合的方差是与期望市场收益率偏差平方的期望值，关于$R_{pt}$和$E(R_{pt})$的最后结果可以应用：

$$\text{Var}(R_{pt}) = E\left\{\left[\sum_{i=1}^{n+1} x_i(a_i + e_{it})\right] - E\left[\sum_{i=1}^{n+1} x_i(a_i + e_{it})\right]\right\}^2$$
$$= E\left\{\left[\sum_{i=1}^{n+1} x_i(a_i + e_{it})\right] - \sum_{i=1}^{n+1} x_i[E(a_i) + E(e_{it})]\right\}^2$$
$$= E\left\{\left[\sum_{i=1}^{n+1} x_i(a_i + e_{it})\right] - \sum_{i=1}^{n+1} x_i E(a_i)\right\}^2$$
$$= E\left(\sum_{i=1}^{n+1} x_i e_{it}\right)^2$$
$$= \text{Var}\left(\sum_{i=1}^{n+1} x_i e_{it}\right)$$

这个结果源于协方差为零的假设。此外，每一项方差项仅仅是围绕市场收益率的误差的加权和。最后两个结论的直接用处将在求解证券权重时显现出来。示例25.2提供了进一步的说明。

**示例 25.2** 已知下表25.1所示的$R_{It}$、$R_{it}$和$\alpha_i$，以及事实$\sum_{i=1}^{n} \beta_i R_{It} = 56$，使用关系式

$$\sum_{t=1}^{n} R_{It} = n\alpha_i + \sum_{t=1}^{n} \beta_i R_{It} + \sum_{t=1}^{n} e_{it},$$

求$\alpha_i$、$\beta_i$和$e_i$的值。

| 表 25.1 单指数模型 | $R_{It}$ | $R_{it}$ | $\alpha_i$ | $\beta_i R_{It}$ | $e_{it}e_i$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | 4 | 12 | 2 | 8 | 12-2-8 = 2 |
| | 6 | 14 | 2 | 12 | 14-2-12 = 0 |
| | 8 | 20 | 2 | 20 | 20-2-20 = -2 |
| | $\frac{8}{28}$ | $\frac{18}{64}$ | $\frac{2}{8}$ | $\frac{16}{56}$ | 18-2-16 = $\frac{0}{0}$ |

## 解答

$$\sum_{t=1}^n R_{It} = 28, \text{ 因此 } \beta_i = \frac{\sum_{t=1}^n \beta_i R_{It}}{\sum_{t=1}^n R_{It}} = \frac{56}{28} = 2$$

将数值$\sum_{t=1}^n R_{It} = 64$、$\sum_{t=1}^n \beta_i R_{It} = 56$、$n = 4$代入回归方程

$$\sum_{t=1}^n R_{It} = n\alpha_i + \sum_{t=1}^n \beta_i R_{It} + \sum_{t=1}^n e_{it}$$

并求解$\alpha_i$。

表25.1中的$\beta_i R_{it}$列只需将$\beta(= 2)$乘以$R_{It}$列即可填满。$e_i$是使得$R_{it} = \alpha + \beta_i R_{mt} + e_{it}$成为等式的量，因此满足$R_{it} = \alpha_i + \beta_i R_{It} + e_{it}$。从表的最后一列我们知道$\sum_{i=1}^n e_{it} = 0$。因此

$$\alpha_i = \frac{64 - 56 + 0}{4} = 2.$$

在本节中，我们推导了基于单指数模型的投资组合期望收益率$E(R_{pt})$和方差$\text{Var}(R_{pt})$。在下一节中，我们将讨论基于单指数最优投资组合选择模型的投资组合分析。

#### 25.2.2 投资组合分析与单指数模型

在开始使用单指数模型进行投资组合分析之前，有必要解释如何通过拉格朗日微积分最大化方法来推导证券权重，这遵循Elton等人（2014）或Francis和Kim（2013）的理论。该最大化过程最大化了以下两个方程的线性组合$^2$：

$$E(R_p) = \sum_{i=1}^{n+1} E(R_i) \quad \text{或} \quad \text{Max} -\text{Var}(R_p) = -\text{Var}\left(\sum_{i=1}^{n+1} x_i e_{it}\right) \tag{25.16a}$$

约束条件为，

$$\sum_{i=1}^{n+1} x_i = 1 \quad \text{且} \quad x_{n+1} = \sum_{i=1}^n x_i b_i. \tag{25.16b}$$

第一个约束条件相当于要求成分证券的权重之和等于1。第二个约束条件要求，在投资组合收益率中，市场指数的权重等于成分证券加权调整因子的总和。这一要求如公式(25.16b)所述。

> ² 负方差的最大化等价于方差本身的最小化。这可以视为源自数轴的负谱，并向零最大化。

将上述两个目标函数与两个约束条件相结合，得到一个拉格朗日函数：

$$P = \Phi E(R_p) - \text{Var}(R_p) + \lambda_1 \left( \sum_{i=1}^n x_i - 1 \right) + \lambda_2 \left( \sum_{i=1}^n x_i b_i - x_{n+1} \right)$$
$$= \Phi \sum_{i=1}^{n+1} x_i a_i - \sum_{i=1}^{n+1} \text{Var}(e_{it}) + \lambda_1 \left( \sum_{i=1}^{n+1} x_i - 1 \right) + \lambda_2 \left( \sum_{i=1}^{n+1} x_i b_i - x_{n+1} \right) \qquad (25.16c)$$

此最大化函数与Elton等人 (2014) 或 Francis 和 Kim (2013) 中所示的最小化函数之间的唯一差异（除意图不同外），在于无需固定某个任意的目标收益率值（$E^*$），而是可以尝试量化投资组合投资者所要求的**风险厌恶水平**，从而通过效用水平（而非期望收益）将投资组合置于**有效前沿**上，如Elton等人 (2014) 和 Francis 与 Kim (2013) 所讨论。此风险厌恶系数用希腊字母 $\Phi$ (*Phi*) 表示。当其值较小时，表明风险厌恶显著；当其值较大时，则允许承担相当大的风险。这种风险厌恶水平的概念最好用图25.1来描述。在图25.1中，*A* 代表仅以最小化风险为目标的投资者的目标函数——因此，对收益的激进程度为零；*C* 代表仅以最大化收益为目标的投资者的目标函数——因此，对收益的激进程度是无限的。在 *B* 点，投资者对收益和风险的态度介于 *A* 和 *C* 之间。

图25.2进一步说明了所采用的方法。图中描绘了随着风险参数变化，目标函数 $P$ 的变化情况。同样请注意，对于较低的 $\Phi$ 值，风险-收益关系低于更具风险承受能力、$\Phi$ 值较高的情况。*A* 点和 *C* 点如图25.1所述。*BD* 线和 *B'D'* 线代表风险厌恶参数等于1时的目标函数。请注意，是 *BD* 而非 *B'D'* 代表了目标函数的最大化。总之，不同的 $\Phi$ 值会产生不同的最优目标函数。

现在考虑三证券组合。在此框架下，前述目标函数扩展为：

$$P = \Phi x_1 a_1 + \Phi x_2 a_2 + \Phi x_3 a_3 + \Phi x_4 a_4 - x_1^2 \text{Var}(e_{1t})$$
$$- x_2^2 \text{Var}(e_{2t}) - x_3^2 \text{Var}(e_{3t}) - x_4^2 \text{Var}(e_{4t}) + \lambda_1 x_1 + \lambda_1 x_2$$
$$+ \lambda_1 x_3 - \lambda_1 + \lambda_2 x_1 b_1 + \lambda_2 x_2 b_2 + \lambda_2 x_3 b_3 - \lambda_2 x_4 \qquad (25.17)$$

请注意前述方程中所有包含 $a_4$ 和 $x_4$ 的项。通过利用个股相对于市场的关系，得以删除完整马科维茨方差-协方差模型所需的大部分计算。通过此最大化方法获得的最优组合所产生的收益，依赖于对指数未来预期收益和方差的估计。这将能够对这些估计进行范围分析，从而为本节末尾强调的证券权重提供稳健的估计。

要进行拉格朗日最大化，必须注意到上述方程有六个未知数——四个权重和两个拉格朗日系数。所有其他值应为已知或可估计。为了最大化，需要对六个变量中的每一个求目标函数的偏导数：

$$
\begin{aligned}
\frac{\partial P}{\partial x_1} &= \Phi a_1 - 2x_1\sigma_1^2 + \lambda_1 + \lambda_2 b_1 = 0 \\
\frac{\partial P}{\partial x_2} &= \Phi a_2 - 2x_2\sigma_2^2 + \lambda_1 + \lambda_2 b_2 = 0 \\
\frac{\partial P}{\partial x_3} &= \Phi a_3 - 2x_3\sigma_3^2 + \lambda_1 + \lambda_2 b_3 = 0 \\
\frac{\partial P}{\partial x_4} &= \Phi a_4 - 2x_4\sigma_4^2 - \lambda_2 = 0 \\
\frac{\partial P}{\partial \lambda_1} &= x_1 + x_2 + x_3 - 1 = 0 \\
\frac{\partial P}{\partial \lambda_2} &= x_1 b_1 + x_2 b_2 + x_3 b_3 - x_4 = 0
\end{aligned}
$$
(25.18)

其中

$$
\begin{aligned}
\sigma_1^2 &= \text{Var}(e_{1t}); \\
\sigma_2^2 &= \text{Var}(e_{2t}); \\
\sigma_3^2 &= \text{Var}(e_{3t}); \text{以及} \\
\sigma_4^2 &= \text{Var}(e_{4t}).
\end{aligned}
$$

当方程组设为零时，方程 (25.18) 是一组包含六个未知数的六个方程。这六个方程可以重写为矩阵形式：

$$Ax = k$$

$$
\begin{bmatrix}
-2\sigma_1^2 & 0 & 0 & 0 & 1 & b_1 \\
0 & -2\sigma_2^2 & 0 & 0 & 1 & b_2 \\
0 & 0 & -2\sigma_3^2 & 0 & 1 & b_3 \\
0 & 0 & 0 & -2\sigma_4^2 & 0 & -1 \\
1 & 1 & 1 & 0 & 0 & 0 \\
b_1 & b_2 & b_3 & -1 & 0 & 0
\end{bmatrix}
\begin{bmatrix}
x_1 \\
x_2 \\
x_3 \\
x_4 \\
\lambda_1 \\
\lambda_2
\end{bmatrix}
=
\begin{bmatrix}
-\Phi a_1 \\
-\Phi a_2 \\
-\Phi a_3 \\
-\Phi a_4 \\
1 \\
0
\end{bmatrix}
$$
(25.19a)

方程 (25.19a) 将个股与指数联系起来，并摒弃了对众多协方差项的使用。方程 (25.19a) 中第一个矩阵所示的矩阵大部分元素为零。对于三种证券的情况，方程 (25.19a) 所需的输入是三个alpha、三个beta以及个股的三个残差方差。此外，我们还需要市场收益率的均值和方差信息。同样地，对于 $n$ 种证券的情况，我们需要 $3n + 2$ 个输入。我们知道，如果使用马科维茨模型来获得投资组合的最优权重，我们需要 $2n + \frac{n^2-n}{2}$ 个输入。

遵循Elton等人 (2014) 和 Francis 与 Kim (2013) 的方法，为了求解变量的 $x$ 列向量，将 $P$ 矩阵求逆，并在方程两边左乘 $A^{-1}$。这得到了左边的变量列向量 $x$ 和右边的 $A^{-1}$ 乘以解列向量 $k$ 的结果。

表25.2 单指数模型：三种证券案例

| 证券 | $\bar{R}_i$ | $Var(R_i)$ | $Cov(R_i, R_j)$ | $b_i$ |
|------|-------------|------------|-----------------|-------|
| JNJ | 0.0080 | 0.0025 | 0.0007 | 0.37 |
| IBM | 0.0050 | 0.0071 | 0.0006 | 1.20 |
| BA | 0.0113 | 0.0083 | 0.0007 | 1.04 |
| S&P 500 | $-0.0009$ | 0.0021 | 0.0021 | 1.00 |

$$Ax = k$$
$$A^{-1}Ax = A^{-1}k$$
$$Ix = A^{-1}k$$

(25.19b)

其中 I 是单位矩阵。

本章第一个附录讨论了求解此类模型的线性规划（LP）方法。

为了估计单指数类型的最优组合，需要市场模型的估计；因此，也需要讨论市场模型和beta估计。

## 示例 25.3

在讨论单指数模型时，介绍了一种在不同风险厌恶水平下确定最优组合权重的方法。本节考察一个三证券组合，其中证券的收益率与市场指数相关。

S&P 500被包含为市场指数。证券和指数具有以下从2000年4月至2081年4月期间实际月度收益率中获得的观测参数估计值（见表25.2）。该表包括每个证券的beta估计值的计算。请验证这些数字，记住beta等于证券 $i$ 与市场的协方差除以市场收益率的方差。

如方程 (25.19a) 所示，利用本题第一个表格中的数据集和 $\Phi$ 为 1.0（表示中等风险厌恶）可以建立一个矩阵：

$$Ax = k$$
$$\left[\begin{array}{cccccc}
-0.0050 & 0 & 0 & 0 & 1 & 0.37 \\
0 & -0.0142 & 0 & 0 & 1 & 1.2 \\
0 & 0 & -0.0166 & 0 & 1 & 1.04 \\
0 & 0 & 0 & -0.0042 & 0 & 0 \\
1.0 & 1.0 & 1.0 & 0 & 0 & 0 \\
0.37 & 1.2 & 1.04 & -1.0 & 0 & 0
\end{array}\right]
\left[\begin{array}{c}
x_1 \\
x_2 \\
x_3 \\
x_4 \\
\lambda_1 \\
\lambda_2
\end{array}\right]
=
\left[\begin{array}{c}
-0.0080 \\
-0.0050 \\
-0.0113 \\
0.0009 \\
1.0 \\
0
\end{array}\right]$$

当 $P$ 矩阵求逆并左乘方程两边时：

$$x = A^{-1}k$$
$$\left[\begin{array}{c}
x_1 \\
x_2 \\
x_3 \\
x_4 \\
\lambda_1 \\
\lambda_2
\end{array}\right]
=
\left[\begin{array}{c}
1.7092 \\
-0.6821 \\
-0.0271 \\
-0.2143 \\
0.0073 \\
-0.0184
\end{array}\right]$$

此解向量表明，投资应分配为：JNJ占170.92%，IBM占$-68.21\%$，BA占$-2.71\%$。此外，$x_4$ 的权重是如方程 (25.16b) 所示的加权调整之和。该组合的收益是各个证券收益的加权总和：

#### 25.2.3 市场模型与贝塔

公式 (25.1) 定义了市场模型：

$R_{it} = a_i + b_i R_{It} + e_{it}$。 (25.1)

由此市场模型，可以估计 $a_i$、$b_i$、$\text{Var}(e_{it})$ 以及 $\text{Var}(R_{It})$：这些参数均为单指数型最优投资组合所必需。

到目前为止，回归系数一直被记为 $b_j$，而实际上，它描述的是证券与市场之间的风险关系。贝塔被量化为证券 $i$ 与市场指数的协方差除以市场收益率的方差，它是一个描述证券 $i$ 的收益率如何随市场收益率变化而变化的关系系数。其符号表示如下：

$b_i = \frac{\sigma_{i,I}}{\sigma_I^2} = \sum_{t=1}^{n} \frac{[(R_{it} - r_{it})(R_{It} - r_{It})]}{(R_{It} - r_{It})^2}$。 (25.20)

当然，由于证券收益率的连续性质，上述计算的结果只是一个估计值，因此可能存在误差。这种误差可以通过使用标准误差估计来量化，标准误差能够为未来预测提供区间估计的能力。以下讨论与**贝塔估计**及其预测相关。

由于证券收益率与公司基本面性质之间的联系，贝塔估计会随时间变化。证券分析师的工作不仅是决定如何修正贝塔估计，还要确定用于抽取收益率样本的时间段。一些流行的证券评估技术使用分层增长模型来对应产品生命周期理论。在该理论的范畴内，证券与市场关系的贝塔估计会因所选的收益率样本时间段不同而变化。显而易见，一家公司初创期产生的收益率与其成长期或成熟期的收益率相关性很低。分析师需要判断公司可能处于哪个阶段，并相应调整贝塔估计。

为便于说明，假设所有股票都与市场完美同步变动，因此所有证券收益率产生的贝塔估计均为1。那么可以说，任何高于1的贝塔估计都意味着正的抽样误差，所有低于1的估计则表明负的抽样误差。未来的时期将显示收益率从估计偏差的任一侧向1回归。布鲁姆（Blume, 1975）表明，一个时期贝塔的调整可以准确预测后续时期的调整。利用回归分析，布鲁姆证明历史贝塔可以成功调整以预测未来水平。大型券商将此理论更进一步，在调整贝塔估计时，应用了历史贝塔和平均贝塔的加权平均值。这种方法计算简单，但仍能将贝塔调整回平均水平。

历史贝塔估计让分析师了解公司如何为投资者创造回报，但对其基本性质提供的信息很少。人们认为，公司随时间变化的资产负债表比率可以表明该公司相对于市场的风险程度。Beaver 等人（BKS 1970）使用公司的七个财务指标，通过多重回归将财务水平与公司的风险联系起来，证明可以估计贝塔，这些指标包括：
- (1) 股息支付率；
- (2) 资产增长率；
- (3) 杠杆率；
- (4) 流动性；
- (5) 资产规模；
- (6) 盈利波动性；以及
- (7) 会计贝塔（公司盈利与整体经济盈利之间的关系）。

BKS 不仅表明每个变量与市场之间存在逻辑关系，而且表明多重回归具有显著性。其他研究，尤其是罗森伯格和盖伊（Rosenberg and Guy, 1976a, b），在估计贝塔的回归中使用了更多的基本面因子。

历史贝塔之所以重要，在于它们与市场回报的关系；然而，抽样时间段往往会挤出因公司近期发展而包含在收益率中的信息。基本面贝塔倾向于识别公司构成的重大变化——例如债务结构或流动性的变化。与基本面贝塔相关的缺点是，它们将公司间的反应性视为恒定。显而易见，一家小型公司承担大额债务所面临的风险，远高于福特或通用汽车公司承担同样债务的风险。

由于两类贝塔估计各有优缺点，研究表明将两者结合更适用于风险分类。罗森伯格和麦基本（Rosenberg and McKibben, 1973）发现公司间的反应性差异显著，因此进行了一项分析，旨在将这些差异引入回归中。罗森伯格和马拉特（Rosenberg and Marathe, 1974）利用一组虚拟变量来捕捉两类贝塔的优点，描述了一个包含诸如变异性、成功水平、相对规模和增长潜力等信息的多重回归模型，用于估计公司贝塔。通过使用一个非常庞大和复杂的模型，他们发现回归分析的预测能力显著，但对于分析的收益是否超过计算成本，他们没有得出明确结论。

预测未来的贝塔水平，其根源在于预测公司自身基本面性质的困难。本节简要回顾了可用于贝塔估计的一些调整过程。尽管其范围合理，但本节对调整过程的介绍绝非详尽。本章末尾引用了额外的研究材料以供进一步学习。在未来的阅读中应记住，调整过程越复杂，计算成本超过贝塔预测改进的可能性就越大。在第24章，我们已经讨论了预测贝塔的三种不同方法。

### 25.3 多指数与多指数模型

上一节回顾了调整单指数模型中贝塔估计的可能性，以捕捉有关公司的、未包含在历史收益率中的一些信息。**MIM** 追求与贝塔调整相同的问题，但从不同的角度切入。MIM 不仅通过包含市场指数来处理证券与市场的关系问题，还通过包含量化其他变动的其他指数来解决此问题。例如，美国钢铁公司的证券收益率与市场相关，但由于美国钢铁行业的衰落性质，其收益率也与钢铁行业本身存在某种关系。如果能够开发一个代表美国钢铁行业走势的指数，就可以将其用于收益率分析，并得出更准确的美国钢铁公司证券的可能收益率估计。

单指数模型的基本假设是，证券的收益率仅随市场指数变动。多指数模型（MIM）的扩展则包含了除整体市场效应之外影响证券收益率的因素。实际上，任何指数都可能被使用，但通常会纳入知名的、已发布的指数。这些指数可能包括总体商业指标、特定行业指标，甚至是关于公司自身结构的自建指数。本文将讨论的模型包含$L$个指数；尽管如此，我们仍会提供一些可能感兴趣的指数示例。多指数模型与罗斯（Ross, 1976, 1977）开发的套利定价模型有关。

通过使用额外的指数来量化影响，证券收益率与其他市场影响因素之间的协方差可以直接添加到指数模型中。如果将单指数模型扩展以考虑利率、工厂订单和若干行业相关指数，模型将变为

$$R_i = a_i^* + b_{i1}^* I_1^* + b_{i2}^* I_2^* + \cdots + b_{iM}^* I_M^* + c_i. \qquad (25.21)$$

在这个多指数模型的描述中，$I_j^*$是指数$j$的实际水平，而$b_{ij}^*$是证券$i$对指数$j$的实际敏感度。如果证券收益率的组成部分与任何指数都无关，那么这个指数模型可以分为两部分：(1) $a_i$，独特收益率的期望值；(2) $c_i$，代表随机效应的分布；$c_i$的平均效应为零，方差为$\sigma_{c_i}^2$。

该模型可以利用多元回归技术，但如果指数彼此不相关，计算将大大简化。与马科维茨全方差-协方差模型相比，这一假设减少了计算量，但显然比单指数模型更复杂。为确保指数不相关，可以通过对指数本身进行相互回归来对指数变量进行正交化（使其不相关）。

假设有一个处理两个指数的假设模型：

$$R_i = a_i^* + b_{i1}^* I_1^* + b_{i2}^* I_2^* + c_i. \qquad (25.22)$$

假设这两个指数是市场指数和批发价格指数。如果这两个指数相关，可以从任一指数中去除这种相关性。

为了去除$I_1^*$和$I_2^*$之间的关系，可以通过回归分析推导出以下方程的系数：

$$I_2^* = e_0 + e_1 I_1^* + d_i,$$

其中
$e_0$和$e_1$ = 回归系数；以及
$d_i$ = 随机误差项。

根据回归分析的假设，$d_i$与$I_1$不相关。因此：

$$\hat{d}_i = I_2^* - (\hat{e}_0 + \hat{e}_1 I_1^*),$$

这代表了去除$I_1$（即市场）影响后的行业指数表现。定义：

$$I_2 = \hat{d}_i = I_2^* - \hat{e}_0 - \hat{e}_1 I_1^*$$

就得到了一个与市场不相关的指数。通过求解$I_2^*$并代入公式(25.22)：

$$R_i = a_i^* + b_{i1}^* I_1^* + b_{i2}^* I_2 - b_{i2}^* \hat{e}_0 - b_{i2}^* \hat{e}_1 I_1^* + c_i.$$

重新整理：

$$R_i = (a_i^* - b_{i2}^* \hat{e}_0) + (b_{i1}^* - b_{i2}^* \hat{e}_1) I_1^* + b_{i2}^* I_2 + c_i.$$

如果将括号中的第一组项定义为$a_i$，第二组项定义为$b_{i1}$，$b_{i2}^* = b_{i2}$，$I_1^* = I_1$，且$c_i = e_i$，则方程可以表示为：

$$R_i = a_i + b_{i1} I_1 + b_{i2} I_2 + e_i, \qquad (25.23)$$

其中$I_1$和$I_2$完全不相关：目标已经达成。正如后文将看到的，这些简化计算将使确定方差和协方差的工作变得简单得多。

期望收益率可以表示为：

$$E(R_{it}) = E(a_i + b_{i1}I_{1t} + b_{i2}I_{2t} + e_{it})$$
$$= E(a_i) + E(b_{i1}I_{1t}) + E(b_{i2}I_{2t}) + E(e_{it})$$
$$= a_i + b_{i1}\bar{I}_1 + b_{i2}\bar{I}_2$$
(25.24)

由于$a_i$、$b_{i1}$和$b_{i2}$是常数，根据假设$E(e_i) = 0$，其中$\bar{I}_1 = E(I_{1t})$且$\bar{I}_2 = E(I_{2t})$。

方差可以表示为：

$$\sigma^2 = E(R_{it} - R_i)^2 \text{ 其中 } R_i = E(R_{it})$$
$$= E[(a_i + b_{i1}I_{1t} + b_{i2}I_{2t} + e_{it}) - (a_i + b_{i1}\bar{I}_1 + b_{i2}\bar{I}_2)]^2$$
$$= E[(a_1 + a_i) + b_{i1}(I_{1t} + \bar{I}_1) + b_{i2}(I_{2t} + \bar{I}_2) + e_{it}]^2$$
$$= E[b_{i1}^2(I_{1t} + \bar{I}_1)^2 + 2b_{i1}b_{i2}(I_{1t} + \bar{I}_1)(I_{2t} + \bar{I}_2)$$
$$+ b_{i2}^2(I_{2t} + \bar{I}_2)^2 + 2b_{i1}(I_{1t} + \bar{I}_1)e_{it}$$
$$+ 2b_{i2}(I_{2t} + \bar{I}_2)e_{it} + e_{it}^2]$$
$$= b_{i1}^2E(I_{1t} + \bar{I}_1)^2 + b_{i1}b_{i2}E[(I_{1t} + \bar{I}_1)(I_{2t} + \bar{I}_2)]$$
$$+ b_{i2}^2E(I_{2t} + \bar{I}_2) + b_{i1}E[(I_{1t} + \bar{I}_1)e_i]$$
$$+ b_{i2}E[(I_{2t} + \bar{I}_2)e_i] + E(e_i^2)$$

但根据假设：

$$E[(I_{1t} + \bar{I}_1)(I_{2t} + \bar{I}_2)] = 0,$$
$$E[(I_{1t} + \bar{I}_1)e_i] = 0,$$
$$E[(I_{2t} + \bar{I}_2)e_i] = 0,$$

并且

$$E(I_{1t} + \bar{I}_1)^2 = \sigma_1^2,$$
$$E(I_{2t} + \bar{I}_2)^2 = \sigma_2^2,$$
$$E(e_i^2) = \sigma_{ei}^2;$$

因此，

$$\sigma_i^2 = b_{i1}^2\sigma_1^2 + b_{i2}^2\sigma_2^2 + \sigma_{ei}^2.$$ (25.25)

证券$i$与证券$j$之间的协方差可以表示为

$$\sigma_{ij} = E[(R_{it} - R_i)(R_{jt} - R_j)] \text{ 其中 } R_i = E(R_{it}) \text{ 且 } R_j = E(R_{jt})$$
$$= E\{[(a_i + b_{i1}I_{1t} + b_{i2}I_{2t} + e_{it}) - (a_i + b_{i1}\bar{I}_1 + b_{i2}\bar{I}_2)]$$
$$\times [(a_j + b_{j1}I_{1t} + b_{j2}I_{2t} + e_{jt}) - (a_j + b_{j1}\bar{I}_1 + b_{j2}\bar{I}_2)]\}$$
$$= E\{[b_{i1}(I_{1t} - \bar{I}_1) + b_{i2}(I_{2t} - \bar{I}_2) + e_i] \times [b_{j1}(I_{1t} - \bar{I}_1)$$
$$+ (b_{j2}(I_{2t} - \bar{I}_2) + e_{jt})]\}$$ (25.26)
$$= E[b_{i1}b_{j1}(I_{1t} - \bar{I}_1)^2 + b_{i2}b_{j2}(I_{2t} - \bar{I}_2)^2]$$
$$= b_{i1}b_{j1}\sigma_1^2 + b_{i2}b_{j2}\sigma_2^2$$

因为所有剩余的交叉乘积项的期望值都等于零。

多指数模型以及超过两个指数的期望收益率、方差和协方差的扩展结果可以在本章的第二个附录中找到。

应用多指数模型的一种简化方法是从基本的市场模型开始，并添加指数以反映行业相关效应。如果公司881%的业务集中在一个行业，公式(25.23)可以用来表示一个包含市场指数和行业指数的双指数模型。通常，这种方法将数据输入量减少到$4N + 2I + 2$。这些数据输入包括：(1) 每只股票和市场指数的期望收益率和方差；(2) 个别证券与市场指数和行业指数之间的协方差；(3) 每个行业指数的均值和方差。尽管这比简单市场模型的数据输入量要大，但证券收益率估计的准确性提高了。因此，权衡在于使用更多信息（更高的使用成本）与获得更准确的证券收益率预测之间。

应用多指数模型时必须谨慎。通常，应用更高复杂度模型所带来的额外信息会被计算成本的增加所抵消。为了使模型尽可能简洁，有必要判断使用更复杂模型所获得的额外信息。这可以通过检查对实际历史值预测的均方误差来实现。虽然这超出了本文的范围，但判断预测准确性的能力至关重要，可以从任何优秀的统计预测教材中获得。示例25.3提供了单指数模型的进一步说明。

### 25.4 总结

本章讨论了单指数和多指数模型的要点。探讨了这些理论的理论基础，并提供了数值示例。在模型的指导下推导了有效边界，并研究了相关参数的定量分析。结果表明，单指数和多指数模型都可用于简化马科维茨模型进行投资组合选择；但请记住，多指数模型比单指数模型复杂得多。

## 附录25A：投资组合分析模型的线性规划方法

夏普（Sharpe, 1967）开发了一个简化的投资组合分析模型，旨在将其表述为一个线性规划（LP）问题。雅各布（Jacob, 1974）为小型投资者开发了一个线性规划模型，该模型描绘了仅由少数证券组成的有效投资组合。这两种方法的目标都是：(1) 减少所需的数据量；(2) 减少解决投资组合选择问题所需的计算能力。

夏普通过以下方式捕捉均值-方差投资组合选择的精髓，并将其表述为线性规划问题：

- (1) 对变量进行对角变换，将问题转换为对角形式，以及
- (2) 对方差的每一项使用分段线性近似。

使用市场敏感度作为风险度量并对每项证券投资设置上限后，得到的线性规划问题为

$$\text{Max } P = \lambda \left[ \sum_{i=1}^{n} x_i E(R_i) \right] - (1 - \lambda) \left[ \sum_{i=1}^{n} x_i \beta_i \right] \quad (25\text{A}.1)$$

约束条件为

$$\sum_{i=1}^{n} x_i = 1$$
$$0 \le x_i \le U$$

其中
$x_i$ = 投资于证券$i$的投资组合比例；
$E(R_i)$ = 证券$i$的期望收益率；

$\beta_i$ = 证券 $i$ 的贝塔系数；
$U$ = 投资组合中可投资于任何单一证券的最大比例；以及
$\lambda$ = 反映风险厌恶程度的参数。

$\lambda$ 用于生成有效前沿。$\lambda$ 的值对应于以单个证券 $\beta$ 衡量的风险与收益的替代率，而 $U$（投资于任何单一证券的最大百分比）则大大减少了实现分散化所需的证券数量。

在此框架基础上，雅各布推导出一个线性规划模型，使小额投资者能够明确控制所持有证券的数量。雅各布的线性规划模型同时纳入了非系统性风险和系统性风险（即夏普线性规划中的贝塔）的影响。雅各布模型旨在最小化

系统性风险 非系统性风险
$$\sigma^2(R_p) = \frac{1}{K} \left( \sum_{i=1}^n x_i \beta_i \right)^2 \sigma^2(R_m) + \left( \frac{1}{K} \right)^2 \sum_{i=1}^n x_i^2 \sigma^2(e_i) \quad (25A.2)$$

约束条件为
$$\frac{1}{K} \sum_{i=1}^n x_i E(R_i) \leq E^*(R_p)$$
$$\frac{1}{K} \sum_{i=1}^n x_i = K \quad x_i = 0 \text{ 或 } 1$$

其中
$x_i$ = 对证券 $i$ 的投资——全部投入或完全不投；
$E(R_i)$ = 证券 $i$ 的预期收益率，等于 $\alpha_i + \beta_i R_m$。
$K$ = 投资者愿意考虑的证券数量的期望上限，通常在 15-20 之间；
$\beta_i$ = 系统性风险的度量；
$\sigma^2(e_i)$ = 非系统性风险的度量；以及
$E^*(R_p)$ = 投资者愿意在其投资组合上获得的最低可接受收益率。

另一个简化是将公式 (25A.2) 的目标函数转化为线性关系。由于决策变量 ($x_i$) 是二值的，目标函数的非系统性风险项已经是线性的。鉴于投资组合贝塔 ($\sum_{i=1}^n x_i \beta_i$)/$K$ 非常接近于 1，目标函数第一项的一个合理线性近似由下式给出

$$\frac{1}{K} \left[ \sum_{i=1}^n x_i \beta_i \sigma^2(R_m) \right] = \sigma^2(R_m) \left( \frac{1}{K} \sum_{i=1}^n x_i \beta_i \right)^2.$$

除以 $K$ 并重新整理各项后，目标函数可重新表述为
$$Z = \sum_{i=1}^n x_i \left[ \beta_i \sigma^2(R_m) + \frac{1}{K} \sigma^2(e_i) \right].$$

令 $Z_i = \beta_i \sigma^2(R_m) + (1/K)\sigma^2(e_i)$，该问题可表述为
$$\text{最小化 } Z = \lambda \sum_{i=1}^n X_i Z_i - (1 - \lambda) \sum_{i=1}^n X_i E(R_i),$$

约束条件为
$$\sum_{i=1}^n X_i = 1.0 \quad 0 \leq X_i \leq 1/K \quad i = 1, 2, \dots, N,$$

其中 $\lambda$ 从零变化到一。该问题可通过夏普 (1967) 提出的线性规划方法求解。求解该问题的一个示例可参见雅各布 (1974)。

### 附录 25B：多指数模型的预期收益率、方差与协方差

利用文中讨论的正交化技术，多指数模型被转换为
$$R_i = a_i + b_{i1}I_1 + b_{i2}I_2 + \cdots + b_{iL}I_L + c_i \quad (25B.1)$$
其中所有 $I_j$ 彼此不相关。为了理解转换后的指数，请注意 $I_2$ 现在是指数的实际水平与在给定其他指数水平下其应有的水平之间的差值。同时，$b_{i2}$ 现在是证券 $i$ 的收益率对 $I_2$ 变化的敏感度，前提是所有其他指数保持不变。

除了使指数不相关之外，假设残差与指数之间的协方差等于零也是方便的。基于这最后一个假设，多指数模型可概括如下。广义方程：
$$R_i = a_i + b_{i1}I_1 + b_{i2}I_2 + \cdots + b_{iL}I_L + c_i$$
适用于所有证券 $i = 1$ 到 $N$，并且

- (1) $E(c_i) = 0$
- (2) Var $(c_i) = \sigma_{ci}^2$
- (3) Var $(I_j) = \sigma_{Ij}^2$
- (4) Cov $(I_j, I_k) = E[(I_j - \bar{I}_j)(I_k - \bar{I}_k)] = 0, \bar{I}_j = E(I_j), \bar{I}_{ci} = E(I_{ci})$
- (5) Cov$(c_i, I_j) = E[c_i(I_j - \bar{I}_j)] = 0$
- (6) Cov$(c_i, c_j) = E(c_i, c_j) = 0$，对于所有 $i, j$ 和 $k$。

最后一个陈述等同于残差之间不相关，也就是说，收益率共同变动的唯一原因是指数的变动。尽管这类似于忽略模型的一些缺点，但它有助于建立一个可用的模型，以获得对未来收益率模式的量化概念。

多指数模型的预期值为
$$E(R_i) = E(a_i + b_{i1}I_1 + b_{i2}I_2 + \cdots + b_{iL}I_L + c_i)$$
$$= E(a_i) + E(b_{i1}I_1) + E(b_{i2}I_2) + \cdots + E(b_{iL}I_L) + E(c_i)$$
因为 $a$ 和 $b$ 是常数，且残差的预期值等于零
$$r_i = a_i + b_{i1}\bar{I}_1 + b_{i2}\bar{I}_2 + \cdots + b_{iL}\bar{I}_L, \quad (25B.2)$$
其中 $\bar{I}_j$ 是指数 $j$ 的预期值。

使用多指数的收益率方差为
$$\sigma_i^2 = E(R_i - r_i)^2,$$
其中 $r_i$ 是证券 $i$ 收益率的预期值。代入上面的 $R_i$ 和 $r_i$：
$$\sigma_i^2 = E[(a_i + b_{i1}I_1 + b_{i2}I_2 + \cdots + b_{iL}I_L + c_i)$$
$$\quad\quad\quad\quad\quad - (a_i + b_{i1}\bar{I}_1 + b_{i2}\bar{I}_2 + \cdots + b_{iL}\bar{I}_L)]^2.$$
重新整理，并注意到 $a_i$ 相互抵消，得到
$$\sigma_i^2 = E[b_{i1}(I_1 - \bar{I}_1) + b_{i2}(I_2 - \bar{I}_2) + \cdots + b_{iL}(I_L - \bar{I}_L) + c_i]^2.$$
接下来对括号内的项进行平方。为了进行此操作，我们专注于第一个指数，涉及其他指数的其余项可直接类推。第一个指数乘以自身及所有其他项得到
$$E[b_{i1}^2(I_1 - \bar{I}_1)^2 + b_{i1}b_{i2}(I_1 - \bar{I}_1)(I_2 - \bar{I}_2) + \cdots +$$
$$b_{i1}b_{iL}(I_1 - \bar{I}_1)(I_L - \bar{I}_L) + b_{i1}(I_1 - \bar{I}_1)(c_i)]$$

记住
$$E\left[(I_i - \bar{I}_i)(I_j - \bar{I}_j)\right] = 0 \text{ 且 } E\left[(I_i - \bar{I}_i)c_i\right] = 0$$
涉及指数一的唯一非零项表示为
$$b_{i1}^2 E(I_1 - \bar{I}_1)^2 = b_{i1}^2 \sigma_{I1}^2$$

因为所有涉及 $c_i$ 的项都为零且 $E(c_i)^2 = \sigma_{ci}^2$
$$\sigma_i^2 = b_{i1}^2 \sigma_{I1}^2 + b_{i2}^2 \sigma_{I2}^2 + \cdots + b_{iL}^2 \sigma_{IL}^2 + \sigma_{ci}^2 \quad (25B.3)$$

利用多指数模型，证券 $i$ 和 $j$ 之间的收益率协方差可表示为
$$\sigma_{ij} = E\left[(R_i - r_i)(R_j - r_j)\right]$$

同样，代入 $R_i$, $r_i$, $R_j$, 和 $r_j$：
$$\sigma_{ij} = E\left[\left((a_i + b_{i1}I_1 + b_{i2}I_2 + \cdots + b_{iL}I_L + c_i)\right.\right.$$
$$\quad\left.-\left(a_i + b_{i1}\bar{I}_1 + b_{i2}\bar{I}_2 + \cdots + b_{iL}\bar{I}_L\right)\right]^*$$
$$\quad\left.\left[(a_j + b_{j1}I_1 + b_{j2}I_2 + \cdots + b_{jL}I_L + c_j)\right.\right.$$
$$\quad\left.-\left(a_j + b_{j1}\bar{I}_1 + b_{j2}\bar{I}_2 + \cdots + b_{jL}\bar{I}_L\right)\right]$$

同样，注意到 $a_i$ 相互抵消，并合并涉及相同 $b$ 的项：
$$\sigma_{ij} = E\left\{\left[b_{i1}(I_1 - \bar{I}_1) + b_{i2}(I_2 - \bar{I}_2) + \cdots + b_{iL}(I_L - \bar{I}_L) + c_i\right]\right.$$
$$\quad\left.\times\left[b_{j1}(I_1 - \bar{I}_1) + b_{j2}(I_2 - \bar{I}_2) + \cdots + b_{jL}(I_L - \bar{I}_L) + c_j\right]\right\}$$

接下来展开各项，再次专注于涉及 $b_{i1}$ 的项：
$$E\left[b_{i1}b_{j1}(I_1 - \bar{I}_1)^2 + b_{i1}b_{j2}(I_1 - \bar{I}_1)(I_2 - \bar{I}_2) + \cdots +\right.$$
$$\quad\left.b_{i1}b_{jL}(I_1 - \bar{I}_1)(I_L - \bar{I}_L) + b_{i1}(I_1 - \bar{I}_1)c_j\right]$$

因为两个指数之间的协方差为零，且任何残差与指数之间的协方差也为零：
$$b_{i1}b_{j1}E(I_1 - \bar{I}_1)^2 = b_{i1}b_{j1}\sigma_{I1}^2$$

最后，记住残差的协方差等于零，因此：
$$\sigma_{ij} = b_{i1}b_{j1}\sigma_{I1}^2 + b_{i2}b_{j2}\sigma_{I2}^2 + \cdots + b_{iL}b_{jL}\sigma_{IL}^2 \quad (25B.4)$$

### 附录 25C：使用 Microsoft Excel 计算投资组合的最优权重

本附录将包含四个部分。第一部分将讨论求解联立方程组的矩阵求逆法。第二部分将讨论如何从雅虎财经收集强生、IBM 和卡特彼勒的数据。第三部分将展示如何使用单指数模型计算三只证券组合的最优权重。第四部分将讨论如何使用马科维茨模型计算三只证券组合的最优权重。

### 第一部分 矩阵求逆

本部分说明如何通过矩阵求逆法求解联立方程组。给定如下联立方程：$$3x_1 + 2x_2 + 4x_3 = 32$$
$$2x_1 + 3x_3 = 19$$
$$4x_1 + 2x_2 + 3x_3 = 29$$

联立方程组可以写成矩阵形式

$$\begin{bmatrix} 3 & 2 & 4 \\ 2 & 0 & 3 \\ 4 & 2 & 3 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} = \begin{bmatrix} 32 \\ 19 \\ 29 \end{bmatrix}$$

然后，我们可以通过将逆矩阵 $A^{-1}$ 与矩阵 $K$ 相乘来获得矩阵 X 的元素。在接下来的部分，我们将在 Excel 中演示逆矩阵的计算。

## 第二部分 数据收集

这里我们以强生公司（JNJ）、国际商业机器公司（IBM）、卡特彼勒公司（CAT）和标准普尔500指数（^GSPC）从2016年1月1日至2021年3月1日的月度价格为例。该过程包括数据收集、样本的统计分析、市场模型的结果以及马科维茨模型最优权重的计算。

### 数据收集

月度收益率的收集始于雅虎财经网站：http://finance.yahoo.com/，并输入股票代码“JNJ”以获取报价。

![](img/3d43132fc434376ae4bad2f2bc63ca59_662_0.png)

第二步是获取股票价格：在网站顶部面板选择“**历史数据**”，输入从2016年1月1日到2021年3月1日的数据范围，选择“**月度**”数据并点击“**应用**”。在网页显示历史价格后，滚动到网页底部并选择“**下载**”，然后我们就可以获得JNJ的月度价格。这里我们只需要调整后价格的数据。

![](img/3d43132fc434376ae4bad2f2bc63ca59_663_0.png)

| 调整后收盘价 | CAT | IBM | JNJ | GSPC |
|------------|-----|-----|-----|------|
| 12/1/2015 | 58.18733 | 109.2424 | 89.20029 | 2043.94 |
| 1/1/2016 | 53.28988 | 99.05798 | 90.69392 | 1940.24 |
| 2/1/2016 | 58.69045 | 104.0113 | 91.36257 | 1932.23 |
| 3/1/2016 | 66.35404 | 121.4486 | 94.63994 | 2059.74 |
| 4/1/2016 | 67.377 | 117.0301 | 98.0337 | 2065.3 |
| 5/1/2016 | 63.47326 | 123.285 | 98.56725 | 2096.95 |
| 6/1/2016 | 66.36198 | 122.8878 | 106.8558 | 2098.86 |
| 7/1/2016 | 72.44585 | 130.0451 | 110.3178 | 2173.6 |
| 8/1/2016 | 72.42784 | 128.6363 | 105.1291 | 2170.95 |
| 9/1/2016 | 78.45541 | 129.7228 | 104.7574 | 2168.27 |
| 10/1/2016 | 73.76241 | 125.5089 | 102.8597 | 2126.15 |
| 11/1/2016 | 85.20197 | 132.4749 | 98.7006 | 2198.81 |
| 12/1/2016 | 82.68765 | 136.7833 | 102.874 | 2238.83 |
| 1/1/2017 | 85.29113 | 143.8125 | 101.1239 | 2278.87 |
| 2/1/2017 | 86.89784 | 148.1799 | 109.1245 | 2363.64 |
| 3/1/2017 | 83.3917 | 144.6339 | 111.9498 | 2362.72 |

在重复第二步以获取IBM、CAT和标准普尔500指数的月度价格后，最后一步是计算月度收益率。时间 $t$ 的月度收益率是时间 $t$ 的价格减去时间 $t-1$ 的价格，再除以时间 $t$ 的价格。在Excel中，使用公式“= (D3-D2)/D2”来计算JNJ的月度收益率，然后以同样的方式我们可以获得各个证券和标准普尔500指数的月度收益率。

![](img/3d43132fc434376ae4bad2f2bc63ca59_665_0.png)

## 样本的统计分析

将JNJ、IBM、CAT和标准普尔500指数的月度收益率复制到新的工作表中。平均值和方差的值通过 **“AVERAGE”** 和 **“VARP”** 函数计算，协方差矩阵通过 **“数据分析”** 中的 **“协方差”** 计算。

| 日期 | JNJ | IBM | CAT | GSPC |  |  | 月度平均收益率 | 月度标准差 | JNJ | IBM | CAT | GSPC |
|------|-----|-----|-----|------|---|---|------------------------|------------------------|-----|-----|-----|------|
| 1/1/2016 | 0.0074 | 0.0500 | 0.1013 | -0.0041 |  |  | B60) | 0.006400851 | 0.023595667 | 0.012200655 | 0.043617634 |
| 2/1/2016 | 0.0359 | 0.1676 | 0.1306 | 0.0660 |  |  | 0.04905771 | 0.07134011 | 0.072775751 | 0.043617634 |
| 3/1/2016 | 0.0359 | -0.0364 | 0.0154 | 0.0027 |  |  |  |  |  |  |
| 4/1/2016 | 0.0054 | 0.0534 | -0.0579 | 0.0153 |  |  |  |  |  |  |
| 5/1/2016 | 0.0841 | -0.0032 | 0.0455 | 0.0009 |  |  |  |  |  |  |
| 6/1/2016 | 0.0324 | 0.0582 | 0.0917 | 0.0356 |  |  |  |  |  |  |
| 7/1/2016 | -0.0470 | -0.0108 | -0.0002 | -0.0012 |  |  |  |  |  |  |
| 8/1/2016 | -0.0035 | 0.0084 | 0.0832 | -0.0012 |  |  |  |  |  |  |
| 9/1/2016 | -0.0181 | -0.0325 | -0.0598 | -0.0194 |  |  |  |  |  |  |
| 10/1/2016 | -0.0404 | 0.0555 | 0.1551 | 0.0342 |  |  |  |  |  |  |
| 11/1/2016 | 0.0423 | 0.0325 | -0.0295 | 0.0182 |  |  |  |  |  |  |

**方差-协方差矩阵**

| JNJ | IBM | Cat | SP 500 |
|-----|-----|-----|--------|
| 0.002273815 | 0.001537512 | 0.000878446 | 0.001249955 |
| 0.001537512 | 0.005008328 | 0.002553661 | 0.002211644 |
| 0.000878446 | 0.002553661 | 0.005344485 | 0.001715636 |
| 0.001249955 | 0.002211644 | 0.001715636 | 0.001777624 |

```
=AVERAGE(B2:B60)
```

| 日期 | JNJ | IBM | CAT | GSPC |  |  | 月度平均收益率 | 月度标准差 | JNJ | IBM | CAT | GSPC |
|------|-----|-----|-----|------|---|---|------------------------|------------------------|-----|-----|-----|------|
| 1/1/2016 | 0.0074 | 0.0500 | 0.1013 | -0.0041 |  |  | 月度平均收益率 | 0.0105 | 0 | 0 | 0 |
| 2/1/2016 | 0.0359 | 0.1676 | 0.1306 | 0.0660 |  |  | 月度标准差 | B60) | 0 | 0 | 0 |
| 3/1/2016 | 0.0359 | -0.0364 | 0.0154 | 0.0027 |  |  |  |  |  |  |
| 4/1/2016 | 0.0054 | 0.0534 | -0.0579 | 0.0153 |  |  |  |  |  |  |
| 5/1/2016 | 0.0841 | -0.0032 | 0.0455 | 0.0009 |  |  |  |  |  |  |
| 6/1/2016 | 0.0324 | 0.0582 | 0.0917 | 0.0356 |  |  |  |  |  |  |
| 7/1/2016 | -0.0470 | -0.0108 | -0.0002 | -0.0012 |  |  |  |  |  |  |
| 8/1/2016 | -0.0035 | 0.0084 | 0.0832 | -0.0012 |  |  |  |  |  |  |
| 9/1/2016 | -0.0181 | -0.0325 | -0.0598 | -0.0194 |  |  |  |  |  |  |
| 10/1/2016 | -0.0404 | 0.0555 | 0.1551 | 0.0342 |  |  |  |  |  |  |
| 11/1/2016 | 0.0423 | 0.0325 | -0.0295 | 0.0182 |  |  |  |  |  |  |

**方差-协方差矩阵**

| JNJ | IBM | Cat | SP 500 |
|-----|-----|-----|--------|
| 0.002273815 | 0.001537512 | 0.000878446 | 0.001249955 |
| 0.001537512 | 0.005008328 | 0 | 0 |
| 0.000878446 | 0.002553661 | 0 | 0 |
| 0.001249955 | 0.002211644 | 0 | 0 |

```
=STDEV.S(B2:B60)
```

![](img/3d43132fc434376ae4bad2f2bc63ca59_667_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_667_1.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_667_2.png)

## 第三部分 市场模型

使用“数据分析”中的“回归”功能，针对JNJ的收益率运行市场模型，在“Y值输入区域”选择JNJ的月度收益率，在“X值输入区域”选择标准普尔500指数的月度收益率，然后点击“确定”。然后我们可以在新的工作表中获得针对JNJ的市场模型回归结果。截距项和标准普尔500指数的系数分别是JNJ收益率市场模型的“Alpha”和“Beta”。残差的均方是市场模型的“残差方差”。重复“回归”功能，然后我们就可以获得针对IBM和CAT月度收益率的市场模型结果。

![](img/3d43132fc434376ae4bad2f2bc63ca59_668_0.png)

![](img/3d43132fc434376ae4bad2f2bc63ca59_668_1.png)

## 第四部分 马科维茨模型

在马科维茨模型中，我们知道

$$
\begin{bmatrix} 
2\sigma_{11} & 2\sigma_{12} & 2\sigma_{13} & 1 & E(R_1) \\
2\sigma_{21} & 2\sigma_{22} & 2\sigma_{23} & 1 & E(R_2) \\
2\sigma_{31} & 2\sigma_{32} & 2\sigma_{33} & 1 & E(R_3) \\
1 & 1 & 1 & 0 & 0 \\
E(R_1) & E(R_2) & E(R_3) & 0 & 0 
\end{bmatrix}
\begin{bmatrix} 
w_1 \\
w_2 \\
w_3 \\
\lambda_1 \\
\lambda_2 
\end{bmatrix}
=
\begin{bmatrix} 
0 \\
0 \\
0 \\
1 \\
E^* 
\end{bmatrix}
.$$

$A$
$W$
$K$

根据上一步的样本统计分析，我们可以得到增广矩阵 A 各元素的值。根据马科维茨模型的矩阵计算，我们可以通过将 $A^{-1}$ 与 $K$ 相乘来获得最优权重。

$$
\begin{bmatrix} 
w_1 \\
w_2 \\
w_3 \\
\lambda_1 \\
\lambda_2 
\end{bmatrix}
=
\begin{bmatrix} 
2\sigma_{11} & 2\sigma_{12} & 2\sigma_{13} & 1 & E(R_1) \\
2\sigma_{21} & 2\sigma_{22} & 2\sigma_{23} & 1 & E(R_2) \\
2\sigma_{31} & 2\sigma_{32} & 2\sigma_{33} & 1 & E(R_3) \\
1 & 1 & 1 & 0 & 0 \\
E(R_1) & E(R_2) & E(R_3) & 0 & 0 
\end{bmatrix}^{-1}
\begin{bmatrix} 
0 \\
0 \\
0 \\
1 \\
E^* 
\end{bmatrix}
.$$

$W$
$A^{-1}$
$K$

要计算矩阵 A 的逆矩阵，选择从 F27 到 J31 的区域，输入“ = Minverse(F19:J23)”并按“Ctrl + Shift + Enter”，然后我们就可以得到矩阵 A 的逆矩阵。

![](img/3d43132fc434376ae4bad2f2bc63ca59_669_0.png)

输入矩阵 $K$ 各元素的值，其中 $E^*$ 是投资者的期望收益率。要将矩阵 $A^{-1}$ 和 $K$ 相乘，选择从 L27 到 L31 的区域，输入“ = MMULT(F27#,L19:L23)”。按“Ctrl + Shift + Enter”，然后我们就可以得到允许卖空的最优权重矩阵 $W$。

## 最终输出

最后，在 $E^* = 0.023$ 的条件下，我们可以在 Excel 程序中计算出 JNJ、IBM 和 CAT 的最优权重。$W_1 = -0.1131$，$W_2 = 0.1934$，$W_3 = 0.9197$。

这些结果表明，当目标回报率极高时，我们甚至可能需要卖空那些预期回报率非常低的证券。

## 参考文献

Beaver, W., P. Kettler and M. Scholes. “The Association between Market Determined and Accounting Determined Risk Measures.” *The Accounting Review*, v. 45 (1970), pp. 654–682.
Blume, M. “Betas and Their Regression Tendencies.” *Journal of Finance*, v. 20 (1975), pp. 785–795.
Brenner, M. “On the Stability of the Distribution of the Market Component in Stock Price Changes.” *Journal of Financial and Quantitative Analysis*, v. 9 (1974), pp. 945–961.
Elton, E. J., M. J. Gruber and T. Urich. “Are Betas Best?” *Journal of Finance*, v. 23 (1978), pp. 1375–1384.
Elton, E. J., M. J. Gruber, S. J. Brown and W. N. Goetzmann. Modern Portfolio Theory and Investment Analysis, 9th ed. New York: John Wiley & Sons, (2014).
Fouse, W., W. Jahnke and B. Rosenberg. “Is Beta Phlogiston?” *Financial Analysts Journal*, v. 30 (January/February 1974), pp. 70–80.
Francis, J.C. and D. Kim. Modern Portfolio Theory: Foundations, Analysis, and New Developments, 1st Edition. New York: John Wiley and Sons, Inc., (2013).
Frankfurter, G. and H. Phillips. “Alpha-Beta Theory: A Word of Caution.” *Journal of Financial Management*, v. 3 (Summer 1977), pp. 35–40.
Frankfurter, G. and J. Seagle. “Performance of the Sharpe Portfolio Selection Model: A Comparison.” *Journal of Financial and Quantitative Analysis*, v. 11 (1976), pp. 195–204.
Gibbons, M. R. “Multivariate Tests of Financial Models, a New Approach.” *Journal of Financial Economics*, v. 81 (1982), pp. 3–27.
Guerard, J. B. Handbook of Portfolio and Construction: Contemporary Applications of Markowitz Techniques. New York: Springer, (2008).
Haugen, R. and D. Wichern. “The Intricate Relationship between Financial Leverage and the Stability of Stock Prices. ” *Journal of Finance*, v. 20 (December 1975), pp. 1283–1292.
Jacob, N. “A Limited-Diversification Portfolio Selection Model for the Small Investor.” *Journal of Finance*, v. 19 (1974), pp. 847–856.
King, B. “Market and Industry Factors in Stock Price Behavior.” *Journal of Business*, v. 39 (1966), pp. 139–140.
Lee, C. F., A. C. Lee and J. C. Lee . Handbook of Quantitative Finance and Risk Management. New York: Springer, (2008).
Lee, A. C., J. C. Lee and F. C. Lee. *Financial Analysis and Planning and Forecasting: Theory and Application*. Singapore: World Scientific, (2009).
Lee, C.F., J. Finnerty, J. Lee, A.C. Lee, and D. Wort. Security Analysis, Portfolio Management, and Financial Derivatives. Singapore: World Scientific, (2013).
Latane, H., D. Tuttle and A. Young. “How to Choose a Market Index.” *Financial Analysts Journal*, v. 27 (September/October 1971), pp. 75–85.
Levy, R. “Beta Coefficients as Predictors of Return.” *Financial Analysts Journal*, v. 30 (January/February 1974), pp. 61–69.
Markowitz, H. *Portfolio Selection*. Cowles Foundation Monograph 16. New York: John Wiley & Sons, Inc., (1959).
Morgan, I. G. “Grouping Procedures for Portfolio Formation.” *Journal of Finance*, v. 21 (December 1977), pp. 1759–1765.
Roll, R. “Bias in Fitting the Sharpe Model to Time Series Data.” *Journal of Financial and Quantitative Analysis*, v. 4 (1969), pp. 271–289.
Rosenberg, B. and J. Guy. “Prediction of Beta from Investment Fundamentals.” *Financial Analysts Journal*, v. 32 (May/June 1976a), pp. 60–72.
Rosenberg, B. and J. Guy. “Prediction of Beta from Investment Fundamentals, Part II.” *Financial Analysts Journal*, v. 32 (July/August 1976b), pp. 62–70.
Rosenberg, B. and W. McKibben. “The Prediction of Systematic and Specific Risk in Common Stocks.” *Journal of Financial and Quantitative Analysis*, v. 8 (1973), pp. 317–333.
Rosenberg, B. and V. Marathe. “The Prediction of Investment Risk: Systematic and Residual Risk.” Berkeley Working Paper Series, (1974).
Ross, S. A. “Arbitrage Theory of Capital-Asset Pricing.” *Journal of Economic Theory*, v. 8 (1976), pp. 341–360.
Ross, S. A. “Return, Risk and Arbitrage,” in Friend and J. L. Bicksler (eds.), *Risk and Return in Finance*, Vol. 1, pp. 187–208. Cambridge, MA: Ballinger, (1977).
Sharpe, W. F. “A Linear Programming Algorithm for Mutual Fund Portfolio Selection.” *Management Science*, v. 13 (1967), pp. 499–581.
Sharpe, W. F. *Portfolio Theory and Capital Markets*. New York: McGraw-Hill Book Co., (1970).
Smith, K. V. “Stock Price and Economic Indexes for Generating Efficient Portfolios.” *Journal of Business*, v. 42 (1969), pp. 326–335.
Stone, B. “A Linear Programming Formulation of the General Portfolio Selection Problem.” *Journal of Financial and Quantitative Analysis*, v. 8 (1973), pp. 621–636.

## 基于投资绩效的组合选择方法

### 26.1 引言

本章的主要目的是展示如何将夏普绩效度量和特雷诺绩效度量用于组合选择。这些方法可以作为马科维茨（1952, 1959）的全方差-协方差方法的替代方案，用于确定组合的最优权重。此外，这些方法也可以作为夏普指数模型方法的替代方案。本章假设存在无风险借贷利率，并进一步简化了组合最优权重和有效前沿的计算。首先讨论的是林特纳（1965）和埃尔顿等人（1976）的夏普绩效度量方法，用于确定允许卖空情况下的有效前沿。接下来，我们介绍不允许卖空的情况，并设置权重上限以确保最优组合的可行性。随后，讨论了特雷诺绩效度量方法在确定允许**卖空**的有效前沿中的应用。然后，分析了特雷诺度量方法在确定不允许**卖空**的有效前沿中的应用。最后，使用2003年1月至2007年12月的道琼斯30指数数据，演示了特雷诺方法在现实世界中的应用。总的来说，本章将绩效度量的概念和方法与组合选择模型联系起来，使最优组合选择的见解更易于理解。

在第26.2节，我们讨论了允许卖空情况下的夏普绩效度量方法。第26.3节考察了允许卖空情况下的特雷诺度量方法，而下一节，第26.4节，讨论了不允许卖空情况下的特雷诺度量方法。第26.5节讨论了卖空对最优权重确定的影响。第26.6节考察了特雷诺绩效度量方法的经济学原理，最后在第26.7节对本章进行了总结。

### 26.2 允许卖空的夏普绩效度量方法

在推导资本资产定价模型（CAPM）时，林特纳（1965）提出了一种绩效度量方法，用于确定前几章讨论的有效前沿。林特纳通过一系列逻辑步骤得出了这种方法。

沿用前几章，组合选择的目标函数可以表示为：

$$
\text{Max } L = \sum_{i=1}^{n} W_i \bar{R}_i + \lambda_1 \left\{ \left[ \sum_{j=1}^{n} \sum_{i=1}^{n} \text{Cov}(R_i, R_j) \right]^{1/2} - \sigma_p \right\} + \lambda_2 \left( \sum_{i=1}^{n} W_i - 1 \right)
$$
(26.1)

其中
$\bar{R}_i$ = 证券 $i$ 的平均回报率；
$W_i$ (或 $W_j$) = 第 $i$ (或 $j$) 个证券的最优权重；
$\text{Cov}(R_i, R_j)$ = $R_i$ 和 $R_j$ 之间的协方差；
$\sigma_p$ = 组合的标准差；以及
$\lambda_1, \lambda_2$ = 拉格朗日乘数。

马科维茨组合选择模型在给定目标预期回报率的情况下最小化方差。公式 (26.1) 在给定目标标准差的情况下最大化预期回报率。
如果从公式 (26.1) 中减去一个恒定的无风险借贷利率 $R_f$：

$$
\text{Max } L' = \sum_{i=1}^{n} (W_i \bar{R}_i - R_f) + \lambda_1 \left\{ \left[ \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \text{Cov}(R_i, R_j) \right]^{1/2} - \sigma_p \right\} + \lambda_2 \left( \sum_{i=1}^{n} W_i - 1 \right) \quad (26.2a)
$$

公式 (26.1) 和 (26.2a) 都被表述为约束最大化问题，可用于获得最优组合权重 $W_i$ ($i = 1, 2, ..., n$)。由于 $R_f$ 是一个常数，从公式 (26.1) 得到的最优权重将等于从公式 (26.2a) 得到的权重。前几章使用了拉格朗日乘数法：可以证明，公式 (26.2a) 可以用以下无约束最大化方法替代。通过将常数 $\sum_{i=1}^{n} W_i - 1$ 纳入目标函数，将

$$
R_f = (1)R_f = \left( \sum_{i=1}^{n} W_i \right) R_f = \sum_{i=1}^{n} W_i R_f
$$

代入公式 (26.2a)：

$$
\text{Max } L' = \sum_{i=1}^{n} W_i (\bar{R}_i - R_f) + \lambda_1 \left[ \left( \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \text{Cov}(R_i, R_j) \right)^{1/2} - \sigma_p \right] \quad (26.2b)
$$

如公式 (26.2b) 所示，一个双拉格朗日乘数问题已简化为一个单拉格朗日问题。通过利用 $\sum_{i=1}^{n} (\bar{R}_i - R_f)$ 和 $\left( \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \text{Cov}(R_i, R_j) \right)^{1/2}$ 之间关系的特殊性质，公式 (26.2b) 的约束优化可以简化为一个无约束优化问题，如公式 (26.3)^1 所示

$$
\text{Max } L = \frac{\sum_{i=1}^{n} W_i (\bar{R}_i - R_f)}{\left( \sum_{i=1}^{n} W_i^2 \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \sigma_{ij} \right)^{1/2}} \quad (i \neq j), \quad (26.3)
$$

其中 $\sigma_{ij} = \text{Cov}(R_i, R_j)$。或者，公式 (26.3) 的目标函数可以如下推导。这个比率 $L$ 等于第 $i$ 个组合的超额平均回报率除以第 $i$ 个组合的标准差。这就是夏普绩效度量。

根据夏普（1964）和林特纳（1965）的理论，如果存在无风险借贷利率（$R_f$）且允许卖空，那么有效前沿（有效集）将是线性的，如前几章所述。在回报率（$R_p$）-标准差 $\sigma_p$ 空间中，这个线性的有效前沿如图 26.1 中的直线 $R_f$ E 所示。AEC 代表在没有无风险借贷利率的情况下，现有证券被纳入组合时的可行投资机会。如果存在无风险借贷利率，那么有效前沿就变成了 $R_f$ E。存在无限多个

^1 因为公式 (26.3) 的比率对 $W_i$ 是零次齐次的。换句话说，比率 $L$ 在 $W_i$ 的权重发生任何比例变化时保持不变。

## 图 26.1 线性有效前沿

![](img/3d43132fc434376ae4bad2f2bc63ca59_674_0.png)

线性直线代表无风险资产与风险组合的组合，例如 \(R_fA\)、\(R_fB\) 和 \(R_fE\)。显然，直线 \(R_fE\) 的斜率最高，如公式 (26.4) 所表示：

\[\Theta = \frac{\overline{R}_p - R_f}{\sigma_p}, \tag{26.4}\]

其中 \(\overline{R}_p = \sum_{i=1}^n W_i \overline{R}_i\)，\(R_f\) 和 \(\sigma_p\) 的定义与公式 (26.2a) 中相同。因此，有效集是通过最大化 \(\Theta\) 而获得的。通过施加约束条件 \(\sum_{i=1}^n W_i = 1\)，公式 (26.4) 可表示为：

\[\Theta' = \frac{\overline{R}_p - R_f}{\sigma_p} + \lambda \left( \sum_{i=1}^n W_i - 1 \right). \tag{26.5a}\]

通过运用推导公式 (26.2b) 的相同步骤，(26.5a) 式变为

\[\Theta' = \frac{\sum_{i=1}^n W_i (\overline{R}_i - R_f)}{\sum_{i=1}^n W_i^2 \sigma_i^2 + \sum_{i=1}^n \sum_{i=1}^n \sigma_{ij}} \quad (i \neq j) \tag{26.5b}\]

此方程等价于公式 (26.3)。Elton 和 Gruber (1987) 使用了这种方法来推导他们用于最优投资组合选择的目标函数。²

遵循前面章节讨论的最大化过程，可以清楚地看到，无论是公式 (26.3) 还是公式 (26.5b)，都需要求解 \(n\) 个未知数。因此，必须使用微积分来计算 \(n\) 个一阶条件，以构成一个 \(n\) 元联立方程组：

\begin{align*}
1 \frac{dL}{dW_1} &= 0 \\
2 \frac{dL}{dW_2} &= 0 \\
&\vdots \\
n \frac{dL}{dW_n} &= 0
\end{align*}

根据附录 26A，用于求解 $H_i$ 的 $n$ 个联立方程为

$$
\begin{aligned}
\bar{R}_1 - R_f &= H_1\sigma_1^2 + H_2\sigma_{12} + H_3\sigma_{13} + \cdots + H_n\sigma_{1n} \\
\bar{R}_2 - R_f &= H_1\sigma_{12} + H_2\sigma_2^2 + H_3\sigma_{23} + \cdots + H_n\sigma_{2n} \\
& \vdots \\
\bar{R}_m - R_f &= H_1\sigma_{1n} + H_2\sigma_{2n} + H_3\sigma_{3n} + \cdots + H_n\sigma_n^2
\end{aligned}
\tag{26.6a}$$

其中 $H_i = kW_i (i = 1, 2, \ldots, n)$；并且

$$k = - \frac{\bar{R}_p - R_f}{\sigma_p^2}.$$

$H_S$ 与最优投资组合权重 $W_i (i = 1, 2, \ldots, n)$ 成比例，比例常数为 $K$。为确定最优权重 $W_i$，首先需从公式 (26.6) 所示的方程组中解出 $H_i$。完成这一步后，必须调用 $H_i$ 来计算 $W_i$，如公式 (26.7) 所示。

$$W_i = \frac{H_i}{\sum_{i=1}^{n} H_i}\tag{26.7}$$

如果只有三种证券，则公式 (26.6a) 简化为：

$$
\begin{aligned}
\bar{R}_1 - R_f &= H_1\sigma_1^2 + H_2\sigma_{12} + H_3\sigma_{13} \\
\bar{R}_2 - R_f &= H_1\sigma_{12} + H_2\sigma_2^2 + H_3\sigma_{23} \\
\bar{R}_3 - R_f &= H_1\sigma_{13} + H_2\sigma_{23} + H_3\sigma_3^2
\end{aligned}
\tag{26.6b}$$

例题 26.1 提供了进一步的说明。

## 例题 26.1

设

$$
\begin{aligned}
\bar{R}_1 &= 15\% \quad \bar{R}_2 = 12\% \quad \bar{R}_3 = 20\% \\
\sigma_1 &= 8\% \quad \sigma_2 = 7\% \quad \sigma_3 = 9\% \\
r_{12} &= 0.5 \quad r_{13} = 0.4 \quad r_{23} = 0.2 \\
R_f &= 8\%
\end{aligned}$$

将这些信息代入公式 (26.6b)：

$$
\begin{aligned}
15 - 8 &= 64H_1 + (0.5)(8)(7)H_2 + (0.4)(8)(9)H_3 \\
12 - 8 &= (0.5)(8)(7)H_1 + 49H_2 + (0.2)(7)(9)H_3 \\
20 - 8 &= (0.4)(8)(9)H_1 + (0.2)(7)(9)H_2 + 81H_3
\end{aligned}$$

化简得：

$$
\begin{aligned}
7 &= 64H_1 + 28H_2 + 28.8H_3 \\
4 &= 28H_1 + 49H_2 + 12.6H_3 \\
12 &= 28.8H_1 + 12.6H_2 + 81H_3
\end{aligned}
\tag{26.6c}$$

使用克莱默法则，可以求解 $H_1$, $H_2$, 和 $H_3$ 如下：

$$H_1 = \frac{\begin{vmatrix}7 & 28 & 28.8 \\4 & 49 & 12.6 \\12 & 12.6 & 81\end{vmatrix}}{\begin{vmatrix}64 & 28 & 28.8 \\28 & 49 & 12.6 \\28.8 & 12.6 & 81\end{vmatrix}} = \frac{(4233.6 + 1451.5 + 27783) - (1111.3 + 9072 + 16934.4)}{(10160.6 + 10160.6 + 254016) - (10160.6 + 63504 + 40642.6)} = \frac{33648.1 - 27117.7}{160030} = \frac{6530.4}{160030} = 4.08\%$$

$$H_2 = \frac{\begin{vmatrix}64 & 7 & 28.8 \\28 & 4 & 12.6 \\28.8 & 12 & 81\end{vmatrix}}{\begin{vmatrix}64 & 28 & 28.8 \\28 & 49 & 12.6 \\28.8 & 12.6 & 81\end{vmatrix}} = \frac{(2540.2 + 9676.6 + 20736) - (9676.8 + 15876 + 3317.8)}{160030} = \frac{32952.8 - 28870.6}{160030} = 2.55\%$$

$$H_3 = \frac{\begin{vmatrix}64 & 28 & 7 \\28 & 49 & 4 \\28.8 & 12.6 & 12\end{vmatrix}}{\begin{vmatrix}64 & 28 & 28.8 \\28 & 49 & 12.6 \\28.8 & 12.6 & 81\end{vmatrix}} = \frac{(3225.6 + 2469.6 + 37632) - (3225.6 + 9480 + 9878.4)}{160030} = \frac{20815.2}{160030} = 13.01\%$$

使用公式 (26.7)，得到 $W_1$, $W_2$, 和 $W_3$：

$$W_1 = \frac{H_1}{\sum_{i=1}^3 H_i} = \frac{3.97}{3.97 + 2.55 + 13.01} = \frac{3.97}{18.53} = 20.33\%$$

$$W_2 = \frac{H_2}{\sum_{i=1}^3 H_i} = \frac{2.55}{18.53} = 13.76\%$$

$$W_3 = \frac{H_3}{\sum_{i=1}^3 H_i} = \frac{13.01}{18.53} = 70.21\%$$

## 图 26.2 示例 26.1 的有效前沿

![](img/3d43132fc434376ae4bad2f2bc63ca59_677_0.png)

此处，可以使用这些权重计算 $\bar{R}_p$ 和 $\sigma_p^2$：

$\bar{R}_p = (15)(0.2033) + (12)(0.1306) + (20)(0.6661)$
$= 3.049 + 1.5672 + 13.322$
$= 17.9382\%$

$\sigma_p^2 = \sum_{i=1}^{3} W_i^2 \sigma_i^2 + \sum_{i=1}^{3} \sum_{j=1}^{3} W_i W_j r_{ij} \sigma_i \sigma_j \quad i \neq j$
$= (0.2033)^2(64) + (0.1306)^2(49) + (0.6661)^2(81)$
$+ 2(0.2033)(0.1306)(0.5)(8)(7)$
$+ 2(0.2033)(0.6661)(0.4)(8)(9)$
$+ 2(0.1306)(0.6661)(0.2)(7)(9)$
$= 2.645 + 0.836 + 35.939 + 1.487 + 7.8 + 2.192$
$= 50.899\%$

该示例的有效前沿如图 26.2 所示。其中，A 代表一个有效投资组合，其 $\bar{R}_p = 17.94\%$，$\sigma_p^2 = 50.90\%$。

除了本示例中使用的克莱默法则方法，我们也可以使用矩阵求逆法来解决这个问题。公式 (26.6b) 可以写成以下矩阵形式：

$\begin{bmatrix} \bar{R}_1 - R_f \\ \bar{R}_2 - R_f \\ \bar{R}_3 - R_f \end{bmatrix} = \begin{bmatrix} \sigma_1^2 & \sigma_{12} & \sigma_{13} \\ \sigma_{21} & \sigma_2^2 & \sigma_{23} \\ \sigma_{31} & \sigma_{32} & \sigma_3^2 \end{bmatrix} \begin{bmatrix} H_1 \\ H_2 \\ H_3 \end{bmatrix}$

然后公式 (26.6c) 可以写成以下形式：

$\begin{bmatrix} 7 \\ 4 \\ 12 \end{bmatrix} = \begin{bmatrix} 64 & 28 & 28.8 \\ 28 & 49 & 12.6 \\ 28.8 & 12.6 & 81 \end{bmatrix} \begin{bmatrix} H_1 \\ H_2 \\ H_3 \end{bmatrix}$

通过使用第 10 章附录 10C 中的逆矩阵方法，我们可以求得 $H_1$, $H_2$, 和 $H_3$。

$\begin{bmatrix} H_1 \\ H_2 \\ H_3 \end{bmatrix} = \begin{bmatrix} 64 & 28 & 28.8 \\ 28 & 49 & 12.6 \\ 28.8 & 12.6 & 81 \end{bmatrix}^{-1} \begin{bmatrix} 7 \\ 4 \\ 12 \end{bmatrix} = \begin{bmatrix} 0.024 & -0.012 & -0.007 \\ -0.012 & 0.027 & 0 \\ -0.007 & 0 & 0.015 \end{bmatrix} \begin{bmatrix} 7 \\ 4 \\ 12 \end{bmatrix} = \begin{bmatrix} 0.0397 \\ 0.0255 \\ 0.1301 \end{bmatrix}$.

### 26.3 考虑卖空和上限约束的夏普绩效度量方法

本节讨论的夏普绩效度量方法是在投资组合管理实证研究中应用最广泛的方法。例如，Chiou 等 (2010) 使用了这种方法来研究全球的股票回报率、风险和法律环境。本文的实证结果可以在本书的第 22 章中找到。

我们进一步阐述在考虑卖空和权重上限约束下最大化夏普度量的方法。De Roon 等 (2001) 和 Li 等 (2003) 建议在发展中国家的投资组合中考虑卖空约束。然而，在发达经济体的投资组合分析中，这些约束也不应被忽视，因为监管的变化（例如 2008 年澳大利亚和美国的金融危机期间）可能会限制投资者卖空股票。我们进一步考虑了资产过度集中于少量资产的问题，这会导致流动性不足，并引发资产波动率和相关性的显著变化。我们考虑了投资组合权重方面的问题，以提高策略的可行性。Green 和 Hollifield (1992) 质疑非约束多元化中角点解的实用性。Jagannathan 和 Ma (2003) 从风险控制的角度评估了投资组合的界限，并指出权重约束降低了投资组合回报的波动率，提高了资产配置的可行性。通过将权重的上限设定为不超过某个百分比（U），可以使最优投资组合更具实践性。

$0 \leq W_i \leq U, \text{ for } i = 1,2,\dots,n$ (26.8)

对于公式 (26.7) 中的无约束最优权重 $\mathbf{W} = [W_1, W_2, \dots, W_n]$ 的解，定义为集合 $S$。考虑卖空且权重不得超过 $U$ 的投资组合权重，即集合 $P$（SS + UB($U$)），是 $S$ 的一个子集，可以描述为

$P_{SS + UB(U)} = \{\mathbf{w}_p \in S : 0 \leq W_i \leq U, i=1,2,\dots,N\}$ (26.9)

其中 $U$ 可以是任何不大于 1 的实数。当满足互补松弛条件、原始约束和梯度方程时，可以运用卡尔什-库恩-塔克条件求解最优权重。由于二次规划中存在多重非线性，解没有方程式形式。人们可以在受约束的有效前沿上的多个选择中生成最大夏普比率（MSR）投资组合。具体而言，

$MSR = \max_{\{\mathbf{w}_p\}} \left\{ \frac{\mathbf{w}_p^T \boldsymbol{\mu}}{(\mathbf{w}_p^T \mathbf{V} \mathbf{w}_p)^{\frac{1}{2}}} \bigg| \mathbf{w}_p \in P_J \right\}$ (26.10)

我们使用道琼斯 30 指数成分股在 2008 年 7 月至 2018 年 6 月期间的月度回报数据来演示一个例子。我们的分析禁止资产卖空以及超过特定权重的资产配置，以确保投资组合的多样性。由于仅考虑卖空时，资产中的最大最优权重约为 42%，我们通过将其设定为 20% 和 10% 来分析添加投资组合权重上限的影响。

图 26.3 展示了由不同权重约束集构建的有效前沿。在最优投资组合集中，仅禁止卖空的那一组展示了比另外两组（包含权重上限）更高的均值-方差效率。两条带有上限的曲线在低风险-回报区间接近无卖空有效前沿，并且是可行的。与 Jagannathan 和 Ma (2003) 提出的风险降低效应一致，当权重不能超过 20% 时，这些约束并没有显著改变低波动率的投资组合选择，但消除了高风险的投资机会。当多样性因权重不能高于 10% 而增加时，均值-方差效率下降，投资区域也收缩了。

我们报告了有效前沿上的两个特征投资组合。第一个是最大夏普比率（MSR）投资组合，它代表了通过多元化所能达到的最高均值-方差效率。第二个度量是最小方差投资组合（MVP），因为 Elton 等 (2007) 指出，由于预期收益缺乏可预测性，投资者可能会寻求最小化投资组合的方差。除了绩效表现，我们还分析了投资组合约束对最优投资组合中资产结构调整的影响。投资组合权重的赫芬达尔-赫希曼指数（HHI）和资产中的最大权重被用来衡量投资组合的多样性。为了评估候选资产的利用情况，我们展示了资产被纳入的百分比，即投资组合中的资产数量除以所有可用资产的总数。

### 26.4 允许卖空情况下的特雷诺测度方法

使用前一章讨论的单指数市场模型，Elton 等人 (1976) 定义：

$$\sigma_p = \left( \sum_{i=1}^n W_i^2 \beta_i^2 \sigma_m^2 + \sum_{i=1}^n \sum_{j=1}^n W_i W_j \beta_i \beta_j \sigma_m^2 + \sum_{i=1}^n W_i^2 \sigma_{ei}^2 \right)^{1/2}$$

将 $\sigma_p$ 的这个值代入公式 (26.3)：

$$L = \frac{\sum_{i=1}^n W_i(\bar{R_i} - R_f)}{\sigma_p = \left( \sum_{i=1}^n W_i^2 \beta_i^2 \sigma_m^2 + \sum_{i=1}^n \sum_{j=1}^n W_i W_j \beta_i \beta_j \sigma_m^2 + \sum_{i=1}^n W_i^2 \sigma_{ei}^2 \right)^{1/2}} \tag{26.11}$$

为了找到使 $L$ 最大化的 $W_i$ 组合，对上述公式分别关于每个 $W_i$ 求偏导，并进行一些整理，我们可以得到：

$$W_i = \frac{H_i}{\sum_{i=1}^n H_i} \tag{26.12}$$

其中

$$H_i = \frac{(\bar{R_i} - R_f)}{\sigma_{ei}^2} - \left( \frac{\sigma_m^2 \sum_{j=1}^n \frac{(\bar{R_j} - R_f)}{\sigma_{ej}^2} \beta_j}{1 + \sigma_m^2 \sum_{j=1}^n \frac{\beta_j^2}{\sigma_{ej}^2}} \right) \left( \frac{\beta_i^2}{\sigma_{ei}^2} \right) \tag{26.13}$$

推导公式 (26.12) 和 (26.13) 的过程可以在附录 26B 中找到。必须为投资组合中的所有股票计算 $H_i$ 值。如果 $H_i$ 为正值，则表明该股票将被做多；而负值则表明该股票应该被卖空。这种方法被称为特雷诺测度方法。当讨论不允许卖空的投资组合选择情况时，这一论点将更加清晰。

为了从 $H_i$ 值确定最优投资组合（使得 100% 的资金被投资），必须对权重进行缩放。一种方法遵循卖空的标准定义，该定义假定卖空股票是投资者的资金来源；它被称为**卖空标准方法**。这种标准缩放方法在公式 (26.13) 中体现。在公式 (26.13) 中，$H_i$ 可以是正数或负数。这个缩放因子包含了卖空的定义和约束：

$$\sum_{i=1}^n W_i = 1$$

第二种方法（**Lintner 1965 年的卖空方法**）假设卖空的收益对投资者不可用，且投资者必须提供与卖空收益等额的资金。额外的资金用作抵押品，以防范不利的价格变动。在这些假设下，对 $W_i$ 的约束可以表示为：

$$\sum_{i=1}^n |W_i| = 1$$

缩放因子表示为：

$$W_i = \frac{H_i}{\sum_{i=1}^n |H_i|} \tag{26.14}$$

示例问题 26.2 提供了进一步的说明。

### 示例问题 26.2

以下示例显示了由于不同的卖空假设导致的最优投资组合中证券权重的差异。与单指数模型回归相关的数据列于表 26.2 中。平均收益率 $\overline{R}$、超额收益率 $\overline{R}_i - R_f$、贝塔系数 $\beta_i$ 以及误差项方差 $\sigma_{ei}^2$ 列于第 2 至第 5 列。根据表 26.2 中的信息，使用公式 (26.12) 和 (26.13)，可以计算出 $H_i$ ($i = 1, 2, ..., 5$)：

$H_1 = \left( \frac{1}{30} \right) \left( \frac{15 - 5}{1} \right) - 3.067 = 0.2311$

$H_2 = \left( \frac{2}{50} \right) \left( \frac{13 - 5}{2} \right) - 3.067 = 0.0373$

$H_3 = \left( \frac{1.43}{20} \right) \left( \frac{10 - 5}{1.43} \right) - 3.067 = 0.0307$

$H_4 = \left( \frac{1.33}{10} \right) \left( \frac{9 - 5}{1.33} \right) - 3.067 = -0.0079$

$H_5 = \left( \frac{1}{30} \right) \left( \frac{7 - 5}{1} \right) - 3.067 = -0.0356$

如果使用卖空的标准定义（$\sum_{i=1}^{5} H_i$）对这个相同的示例进行缩放，该定义为投资者提供资金：

$\sum_{i=1}^{5} H_i = 0.2556$

$W_1 = \frac{0.2311}{0.2556} = 0.9041$

$W_2 = \frac{0.0373}{0.2556} = 0.1459$

$W_3 = \frac{0.0307}{0.2556} = 0.1201$

$W_4 = \frac{-0.0079}{0.2556} = -0.0309$

$W_5 = \frac{-0.0356}{0.2556} = -0.1393$

使用这种卖空定义表明，投资者应将他或她 90.41% 的资金投资于证券 1，依此类推。如果将所有 $W_i$ 相加，它们等于 100%。这是正确的，因为该定义规定，通过卖空证券获得的资金应用于购买更多的其他证券。

根据林特纳 (Lintner) 的方法：

$$\sum_{i=1}^{5} |H_i| = 0.3426$$

现在，为了将 $H_i$ 值缩放成一个最优投资组合，应用公式 (26.14)：

$$W_1 = \frac{0.2311}{0.3426} = 0.6745$$
$$W_2 = \frac{0.0373}{0.3426} = 0.1089$$
$$W_3 = \frac{0.0307}{0.3426} = 0.0896$$
$$W_4 = \frac{-0.0079}{0.3426} = -0.0231$$
$$W_5 = \frac{-0.0356}{0.3426} = -0.1039$$

因此，林特纳模型表明，投资者应在证券 1 上投资 67.45%，在证券 2 上投资 10.89%，在证券 3 上投资 8.96%。然后，投资者应该分别卖空证券 4 和证券 5 的 2.31% 和 10.39%。

林特纳方法和标准方法之间的差异源于前面讨论的不同的卖空定义。标准方法假定投资者拥有卖空的收益，而林特纳方法假定卖空者不获得收益，并且必须提供资金作为抵押品。

本节讨论的方法不需要输入个体证券之间的协方差。因此，它比前一节讨论的夏普业绩衡量方法更简单。夏普业绩方法相对于特雷诺业绩方法的相对优势，与马科维茨模型相对于夏普单指数模型的相对优势完全相同。总之，用于投资组合选择的特雷诺业绩方法需要无风险利率和市场收益率的信息。

### 26.5 不允许卖空情况下的特雷诺测度方法

公式 (26.13) 可以修改为：

$$H_i = \frac{\beta_i}{\sigma_{\epsilon i}^2} \left( \frac{\overline{R}_i - R_f}{\beta_i} - C^* \right), \tag{26.15}$$

其中 $\frac{\overline{R}_i - R_f}{\beta_i}$ 是**特雷诺业绩衡量指标**，$C^*$ 可以定义为：

$$C^* = \frac{\sigma_m^2 \sum_{j=1}^{i} \frac{(\overline{R}_j - R_f)\beta_j}{\sigma_{\epsilon j}^2}}{1 + \sigma_m^2 \sum_{j=1}^{i} \frac{\beta_j^2}{\sigma_{\epsilon j}^2}}, \tag{26.16}$$

Elton 等人 (1976) 也推导出了不允许卖空情况下的特雷诺测度方法。根据附录 26C，公式 (26.16) 应修改为：

$$H_i = \frac{\beta_i}{\sigma_{\epsilon i}^2} \left( \frac{\overline{R}_i - R_f}{\beta_i} - C^* \right) + \mu_i, \tag{26.17}$$

其中 $H_i \geq 0, \mu_i \geq 0$，且 $H_i \mu_i = 0$。

---

图 26.3 道琼斯 30 指数成分股的有效前沿

表 26.1 最大夏普比率和最小方差投资组合的特征

本表报告了最大夏普比率 (MSR) 投资组合和最小方差投资组合 (MVP) 的预期收益率 (E(r))、标准差 (σ)、夏普比率、投资组合权重的赫芬达尔–赫希曼指数 (HHI)、最优投资组合中的最大权重 (Max W) 以及最优投资组合中包含的资产比例 (% Asset)。

| | E(r) | σ | SR | HHI of W | Max W | % Asset |
|----|----|----|----|----|----|----|
| **MSR 投资组合** | | | | | | |
| 无卖空 | 0.0258 | 0.0510 | 0.51 | 0.2967 | 0.4282 | 10.00 |
| 无卖空 + 上限 (20%) | 0.0248 | 0.0506 | 0.49 | 0.1487 | 0.2000 | 20.00 |
| 无卖空 + 上限 (10%) | 0.0239 | 0.0515 | 0.46 | 0.0923 | 0.1000 | 23.33 |
| **MVP** | | | | | | |
| 无卖空 | 0.0167 | 0.0434 | 0.39 | 0.2042 | 0.2763 | 16.67 |
| 无卖空 + 上限 (20%) | 0.0165 | 0.0435 | 0.38 | 0.1731 | 0.2000 | 16.67 |
| 无卖空 + 上限 (10%) | 0.0189 | 0.0461 | 0.41 | 0.0870 | 0.1000 | 30.00 |

结果汇总在表 26.1 中。对于 MSR 投资组合，带有卖空约束的多元化投资产生了 0.51 的最大夏普比率。当投资约束增加并变得更具限制性时，MSR 逐渐下降。在最具限制性的情况下，即 SS + UB(10%)，均值为 0.0239，标准差为 0.0515。随着上限越来越严格，投资组合权重的 HHI 从 0.297 下降到 0.092，这表明投资组合更加多元化。随着上限的施加，投资组合中的最大权重下降，但更多可用资产被纳入最优选择中。

对于最小方差投资组合，随着投资约束变得更加严格，均值-方差效率略有改善（从 0.39 到 0.41），尽管 MVP 的波动性增加了（从 0.0434 到 0.0461）。根据 HHI、投资组合权重的最大值以及最优资产配置中包含的资产比例，当包含上限时，投资组合变得越来越多元化。

表 26.2 与单指数模型回归相关的数据

| (1) 证券编号 | (2) $\overline{R}_i$ | (3) $\overline{R}_i - R_f$ | (4) $\beta_i$ | (5) $\sigma_{ei}^2$ |
| --- | --- | --- | --- | --- |
| 1 | 15 | 10 | 1 | 30 |
| 2 | 13 | 8 | 2 | 50 |
| 3 | 10 | 5 | 1.43 | 20 |
| 4 | 9 | 4 | 1.33 | 10 |
| 5 | 7 | 2 | 1 | 30 |$$C^* = \frac{\sigma_m^2 \sum_{j=1}^d \frac{\bar{R}_j - R_f}{\sigma_{\epsilon j}^2} \beta_j}{1 + \sigma_m^2 \sum_{j=1}^d \frac{\beta_j^2}{\sigma_{\epsilon j}^2}}$$

(26.18)

其中，$d$ 是一个包含所有 $H_i$ 为正的股票的集合。

如果所有证券的 $\beta_i$ 均为正，则可以使用 Elton 等人提出的以下三步程序来选择纳入最优投资组合的证券$^3$：
- (1) 使用特雷诺绩效指标 $(\bar{R}_i - R_f)/\beta_i$ 对证券进行降序排名。
- (2) 使用公式 (26.18) 计算前 $i$ 只证券的 $C_i^*$。
- (3) 纳入那些 $(\bar{R}_i - R_f)/\beta_i$ 大于 $C_i^*$ 的 $i$ 只证券。此时 $C^*$ 等于 $C_i^*$。
- (4) 使用公式 (26.5) 计算这 $i$ 只证券的最优权重。

示例问题 26.3 提供了进一步的说明。

# 示例问题 26.3

证券价格研究中心（CRSP）的数据带提供了道琼斯工业平均指数（DJIA）中30只股票从2006年1月至2010年12月共5年的月度回报数据。标准普尔500指数的价值加权平均值被用作市场组合，而3个月期国债利率被用作无风险利率。

采用单指数模型，并通过普通最小二乘回归程序确定每只股票的贝塔系数。为每只股票汇编了以下数据：
- (1) 平均月度回报 $\bar{R}_i$；
- (2) 平均超额回报 $\bar{R}_i - R_f$；
- (3) 贝塔系数；
- (4) 残差误差的方差；以及
- (5) 特雷诺绩效指标 $(\bar{R}_i - R_f)/\beta_i$。

所有数据列于以下工作表中，公司按特雷诺绩效指标降序排列。

为计算公式 (26.18) 定义的 $C_i^*$，需计算 $(\bar{R}_j - R_f)\beta_j / \sigma_{\epsilon j}^2$、$\sum_{j=1}^i \left[ (\bar{R}_j - R_f)\beta_j / \sigma_{\epsilon j}^2 \right]$ 以及 $\beta_j^2 / \sigma_{\epsilon j}^2$、$\sum_{j=1}^i \left( \beta_j^2 / \sigma_{\epsilon j}^2 \right)$，并将结果呈现在工作表中。将 $\sigma_m^2 = 0.00207$、$\sum_{j=1}^i \left[ (\bar{R}_j - R_f)\beta_j / \sigma_{\epsilon j}^2 \right]$ 和 $\sum_{j=1}^i \left( \beta_j^2 / \sigma_{\epsilon j}^2 \right)$ 代入公式 (26.18)，即可得到工作表最后一列所列的每家公司的 $C_i^*$。

$^3$ 如果第 $i$ 只证券的贝塔系数 $\beta_i$ 为正，则 $H_i$ 的大小取决于括号内项的符号。因此，如果一只具有特定 $(\bar{R}_i - R_f)/\beta_i$ 的证券被纳入最优投资组合，那么所有贝塔为正且 $(\bar{R}_i - R_f)/\beta_i$ 值更高的证券都必须被纳入最优投资组合。

# 道琼斯工业平均指数工作表

| 股票代码 | 平均 $R_i$ | 标准差 $\sigma_i$ | (1) $R_i - R_f$ | (2) $\beta_i$ | (3) $\sigma^2_{\epsilon_i}$ | (4) $\frac{(R_i - R_f)}{\beta_i}$ | (5) $\frac{(R_i - R_f)\beta_i}{\sigma^2_{\epsilon_i}}$ | (6) 第(5)列累计和 | (7) $\frac{\beta^2_i}{\sigma^2_{\epsilon_i}}$ | (8) 第(7)列累计和 | (9) $C^*_i$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| MCD | 0.0173 | 0.0461 | 0.0155 | 0.4868 | 0.0015 | 0.0318 | 5.1718 | 5.17 | 162.78 | 162.78 | 0.0103 |
| VZ | 0.0095 | 0.0571 | 0.0077 | 0.6171 | 0.0022 | 0.0125 | 2.1822 | 7.35 | 174.64 | 337.42 | 0.0109 |
| KO | 0.0093 | 0.0510 | 0.0075 | 0.6107 | 0.0015 | 0.0122 | 2.9839 | 10.34 | 244.09 | 581.52 | 0.0112 |
| WMT | 0.0051 | 0.0473 | 0.0032 | 0.2939 | 0.0020 | 0.0110 | 0.4715 | 10.81 | 42.89 | 624.41 | 0.0112 |
| IBM | 0.0093 | 0.0603 | 0.0074 | 0.7494 | 0.0020 | 0.0099 | 2.7704 | 13.58 | 278.72 | 903.13 | 0.0109 |
| MRK | 0.0086 | 0.0778 | 0.0068 | 0.6950 | 0.0047 | 0.0097 | 0.9974 | 14.58 | 102.44 | 1005.57 | 0.0108 |
| TRV | 0.0072 | 0.0537 | 0.0054 | 0.5595 | 0.0020 | 0.0096 | 1.5043 | 16.08 | 156.46 | 1162.03 | 0.0107 |
| CVX | 0.0087 | 0.0624 | 0.0069 | 0.7161 | 0.0024 | 0.0096 | 2.0276 | 18.11 | 211.22 | 1373.25 | 0.0106 |
| DIS | 0.0109 | 0.0700 | 0.0091 | 1.0495 | 0.0017 | 0.0086 | 5.6156 | 23.72 | 650.72 | 2023.97 | 0.0100 |
| UTX | 0.0094 | 0.0616 | 0.0076 | 0.9454 | 0.0012 | 0.0080 | 6.0253 | 29.75 | 754.36 | 2778.32 | 0.0095 |
| PG | 0.0051 | 0.0489 | 0.0032 | 0.5031 | 0.0017 | 0.0064 | 0.9697 | 30.72 | 151.09 | 2929.41 | 0.0094 |
| XOM | 0.0048 | 0.0520 | 0.0030 | 0.4699 | 0.0021 | 0.0063 | 0.6699 | 31.39 | 105.85 | 3035.27 | 0.0093 |
| T | 0.0055 | 0.0616 | 0.0037 | 0.6707 | 0.0025 | 0.0055 | 0.9805 | 32.37 | 179.27 | 3214.53 | 0.0091 |
| MSFT | 0.0058 | 0.0802 | 0.0039 | 1.0130 | 0.0035 | 0.0039 | 1.1424 | 33.51 | 294.94 | 3509.47 | 0.0087 |
| HPQ | 0.0044 | 0.0752 | 0.0026 | 1.0496 | 0.0025 | 0.0024 | 1.0913 | 34.60 | 448.21 | 3957.68 | 0.0081 |
| KFT | 0.0030 | 0.0623 | 0.0012 | 0.6072 | 0.0028 | 0.0020 | 0.2581 | 34.86 | 129.35 | 4087.04 | 0.0079 |
| CAT | 0.0029 | 0.1279 | 0.0011 | 1.8954 | 0.0059 | 0.0006 | 0.3565 | 35.22 | 610.24 | 4697.27 | 0.0070 |
| DD | 0.0024 | 0.0872 | 0.0006 | 1.3410 | 0.0023 | 0.0004 | 0.3358 | 35.55 | 766.25 | 5463.52 | 0.0061 |
| JNJ | 0.0019 | 0.0443 | 0.0001 | 0.5758 | 0.0010 | 0.0002 | 0.0639 | 35.62 | 331.58 | 5795.10 | 0.0058 |
| MMM | 0.0019 | 0.0665 | 0.0000 | 0.7421 | 0.0029 | 0.0000 | 0.0071 | 35.63 | 192.91 | 5988.01 | 0.0056 |
| PFE | 0.0012 | 0.0638 | -0.0006 | 0.6569 | 0.0028 | -0.0009 | -0.1368 | 35.49 | 151.62 | 6139.63 | 0.0055 |
| CSCO | -0.0010 | 0.0892 | -0.0029 | 1.2445 | 0.0035 | -0.0023 | -1.0299 | 34.46 | 447.41 | 6587.04 | 0.0050 |
| JPM | -0.0016 | 0.0991 | -0.0034 | 1.1347 | 0.0061 | -0.0030 | -0.6362 | 33.82 | 209.63 | 6796.67 | 0.0047 |
| BA | -0.0036 | 0.0965 | -0.0055 | 1.2556 | 0.0048 | -0.0044 | -1.4447 | 32.38 | 331.72 | 7128.39 | 0.0043 |
| INTC | -0.0041 | 0.0855 | -0.0059 | 1.0853 | 0.0039 | -0.0055 | -1.6467 | 30.73 | 300.84 | 7429.23 | 0.0040 |
| HD | -0.0028 | 0.0768 | -0.0046 | 0.7130 | 0.0045 | -0.0065 | -0.7319 | 30.00 | 113.42 | 7542.65 | 0.0038 |
| AXP | -0.0094 | 0.1230 | -0.0113 | 1.7421 | 0.0063 | -0.0065 | -3.1098 | 26.89 | 480.54 | 8023.19 | 0.0032 |
| AA | -0.0211 | 0.1765 | -0.0229 | 2.6867 | 0.0101 | -0.0085 | -6.1104 | 20.78 | 716.57 | 8739.77 | 0.0023 |
| GE | -0.0135 | 0.1126 | -0.0154 | 1.6787 | 0.0045 | -0.0092 | -5.7667 | 15.01 | 629.83 | 9369.59 | 0.0015 |
| BAC | -0.0370 | 0.2225 | -0.0388 | 2.6688 | 0.0290 | -0.0145 | -3.5646 | 11.45 | 245.28 | 9614.87 | 0.0011 |
| | | | | | | | | | | 最大 $C^*_i$ | 0.0112 |
| $R_f$ | | | | | | | | | | | |
| $Var(R_m)$ | | | | | | | | | | | |
| $R_f$ | | | | | | | | | | | |

以公司 VZ 为例：
$C^*_{VZ} = \frac{(0.00294)(7.35)}{1 + (0.00294)(337.42)} = 0.0109$。

从工作表的 $C^*_i$ 可以清楚地看出，有八只证券应被纳入投资组合。这八只证券的估计 $\beta_i / \sigma^2_{\epsilon_i}$、$(R_i - R_f) / \beta_i$ 和 $C^*_i$ 列于表 26.3 中。将这些信息代入公式 (26.15)，即可得到所有八只证券的 $H_i$。以证券 MCD 为例：
$H_{MCD} = (334.4223)(0.0318 - 0.0112) = 6.8729$。

使用公式 (26.15)，可以估算所有三只证券的最优权重，如表 26.3 所示。换句话说，我们基金的 90.01% 应投资于证券 MCD，4.73% 投资于证券 VZ，5.26% 投资于证券 KO。基于最优权重，投资组合的平均回报率 $\overline{R}_p$ 计算为 1.65%，如表 26.3 最后一列所示。

表 26.3 三只证券的正最优权重

| 股票代码 | $H_i$ | $\frac{\beta_i}{\sigma^2_{\epsilon_i}}$ | $\frac{(\overline{R_i} - R_f)}{\beta_i}$ | (A) 最优百分比 | (B) 平均 $K$ | (A)X(B) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| MCD | 6.8729 | 334.4223 | 0.0318 | 0.9001 | 0.0173 | 0.0156 |
| VZ | 0.3609 | 282.9821 | 0.0125 | 0.0473 | 0.0095 | 0.0005 |
| KO | 0.4016 | 399.6946 | 0.0122 | 0.0526 | 0.0093 | 0.0005 |
| 合计 | 7.635466 | | | $1$ | $\overline{R}_p$ | 0.0165 |
| $c^*$ | 0.0112 | | | | | |## 26.6 卖空对最优权重确定的影响

马科维茨投资组合分析模型需要大量的输入数据，因为必须估计每对证券之间的协方差。此前，通过假设证券收益对某个市场指数存在共同响应的关联，简化了分析。这个被称为夏普单指数模型的模型，大大减少了分析投资组合风险和收益特征所需的输入数量。

在马科维茨和夏普模型中，卖空的存在都使得分析得以简化。

本章讨论了埃尔顿和格鲁伯提出的一种选择最优投资组合的方法。他们的方法涉及根据证券的超额收益与贝塔比率进行排序，并选择所有比率高于某个特定截止水平 $C^*$ 的证券。有趣的是，虽然卖空的存在在马科维茨和夏普模型中都便于选择最优投资组合，但当我们使用埃尔顿和格鲁伯的方法时，它却使分析复杂化。从示例 26.3 中可以看出，使用道琼斯工业平均指数时，没有卖空允许仅使用八只股票形成最优投资组合。

### 26.7 特雷诺绩效衡量方法的经济学原理

张和关（1988）基于单指数模型，推导出了另一种选择最优投资组合的简单比率。首先，张和关将公式 (26.13) 中定义的 $C^*$ 与包含 $i$ 只证券的投资组合收益率 $R_i$ 和市场收益率 $R_m$ 之间的相关系数 $\rho_i$ 联系起来：

$$\rho_i = \frac{C^*}{\sigma_m \Theta_i}$$

其中

- $\rho_i = \sigma_{im}/\sigma_i\sigma_m$;
- $\sigma_{im} =$ $R_i$ 和 $R_m$ 之间的协方差;
- $\Theta_i = (\overline{R_i} - R_f)/\sigma_i$，与第 $i$ 个投资组合相关的夏普绩效衡量指标；以及
- $\sigma_i$ 和 $\sigma_m =$ 分别是第 $i$ 个投资组合和市场投资组合的标准差。

张和关表明，$\rho_i$ 和 $C_i^*$ 在最优投资组合选择中表现出相同的功能行为。换句话说，如果通过从最高排名到最低排名依次添加证券来构建投资组合，那么当投资组合收益率与指数的相关性达到最大时，就达到了最优投资组合。由于如果投资者要投资股票，指数的预期收益率必须为正，因此投资者使用单指数模型建立风险-收益权衡的一个目标是选择从市场上涨中获益最多的证券。因此，指数在选择最优投资组合证券中的作用得到了明确展示。

基于单指数模型和前面章节讨论的风险分解，可以定义以下关系：

$$1. \rho_i = \frac{\sigma_{im}}{\sigma_i\sigma_m}$$
$$2. \sigma_{im} = \beta_i\sigma_m^2$$
$$3. \sigma_i^2 = \beta_i^2\sigma_m^2 + \sigma_{\epsilon i}^2$$

根据公式 (26.20)，张和关用 $\beta_i^2, \sigma_m^2,$ 和 $\sigma_i$ 来定义 $\rho_i$。

$$\rho_i = \sqrt{\beta_i^2\sigma_m^2/\sigma_i^2 + \sigma_{\epsilon i}^2} = \sqrt{1 - \frac{\sigma_{\epsilon i}^2}{\sigma_i^2}}$$

其中 $\sigma_{\epsilon_i}^2$ 是第 $i$ 个投资组合的非系统性风险。他们使用 $\rho_i$ 和 $\Theta_i$ 来选择最优投资组合的证券，并得出结论：$\rho_i$ 可以用来替代 $\Theta_i$ 选择最优投资组合的证券。然而，计算每只证券的权重仍然需要 $\Theta_i$ 的信息。因此，张和关的 $\rho_i$ 标准仅适用于理解埃尔顿和格鲁伯的投资组合选择绩效衡量方法。

### 26.8 总结

继埃尔顿等人（1976）以及埃尔顿和格鲁伯（1987）之后，我们讨论了选择最优投资组合的绩效衡量方法。我们已经表明，用于最优投资组合选择的绩效衡量方法是对马科维茨全方差-协方差方法和夏普指数模型方法的补充。因此，在研究了马科维茨方差-协方差方法和夏普的指数方法之后，金融专业的学生值得学习这些绩效衡量方法。

### 附录 26A：公式 (26.6a) 的推导

公式 (26.3) 中定义的目标函数 $L$ 可以重写为。

Max $L = \left[\sum_{i=1}^{n} W_i(\overline{R_i} - R_f)\right] \left[\sum_{i=1}^{n} W_i^2 \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \sigma_{ij}\right]^{-1/2} \quad i \neq j$

然后，根据乘积法则和链式法则，我们有

$$\frac{dL}{dW_i} = \frac{d}{dW_i} \left[\sum_{i=1}^{n} W_i(\overline{R_i} - R_f)\right] \left[\sum_{i=1}^{n} W_i \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_j \sigma_{ij}\right]^{-1/2} \quad i \neq j$$
$$= \left[\sum_{i=1}^{n} W_i^2 \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \sigma_{ij}\right]^{-1/2} \times \frac{d}{dW_i} \left[\sum_{i=1}^{n} W_i(\overline{R_i} - R_f)\right]$$
$$+ \left[\sum_{i=1}^{n} W_i(\overline{R_i} - R_f)\right] \frac{d}{dW_i} \left[\sum_{i=1}^{n} W_i \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_j \sigma_{ij}\right]^{-1/2}$$
$$= \left[\sum_{i=1}^{n} W_i^2 \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \sigma_{ij}\right]^{-1/2} [\overline{R_i} - R_f]$$
$$- \frac{1}{2} \left[\sum_{i=1}^{n} W_i(\overline{R_i} - R_f)\right] \left[\sum_{i=1}^{n} W_i \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_j \sigma_{ij}\right]^{-3/2} \times \left[2W_i \sigma_i^2 + 2\sum_{j=1}^{n} W_j \sigma_{ij}\right]$$
$$= 0 \quad (i = 1, 2, \dots, n)$$

将公式 (26A.1) 乘以 $\left[\sum_{i=1}^{n} W_i^2 \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \sigma_{ij}\right]^{1/2}, i \neq j$，并重新整理得到：

$$\overline{R_i} - R_f = \left( \frac{\sum_{i=1}^{n} W_i(\overline{R_i} - R_f)}{\sum_{i=1}^{n} W_i^2 \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \sigma_{ij}}, i \neq j \right) \left( W_i \sigma_i^2 + \sum_{j=1}^{n} W_j \sigma_{ij} \right).$$

定义

$$k = \frac{\sum_{i=1}^n W_i(\overline{R}_i - R_f)}{\sum_{i=1}^n W_i^2 \sigma_i^2 + \sum_{i=1}^n \sum_{j=1}^n W_i W_j \sigma_{ij}} \quad i \neq j$$

得到

$$-k \left( W_i \sigma_i^2 + \sum_{i=1}^n W_i \sigma_{ij} \right) + (\overline{R}_i - R_f) = 0 \quad j \neq i$$

因此，

$$\frac{dL}{dW_i} = -(kW_1\sigma_{1i} + kW_2\sigma_{2i} + \cdots + kW_i\sigma_i^2 + \cdots + kW_n\sigma_{ni}) + (\overline{R}_i - R_f) = 0$$

定义 $H_i = kW_i$，其中 $W_i$ 是投资于每只证券的比例，$H_i$ 与该比例成正比。用 $H_i$ 替换 $kW_i$：
$$\overline{R}_i - R_f = H_i\sigma_{i1} + H_2\sigma_{i2} + \cdots + H_i\sigma_i^2 + \cdots + H_n\sigma_{in}$$
对于每个 $i$ 值，都有一个这样的方程。

$$\overline{R}_1 - R_f = H_1\sigma_1^2 + H_2\sigma_{12} + \cdots + H_n\sigma_{1n}$$
$$\overline{R}_2 - R_f = H_1\sigma_{21} + H_2\sigma_2^2 + \cdots + H_n\sigma_{2n}$$
$$\vdots$$
$$\overline{R}_n - R_f = H_1\sigma_{n1} + H_2\sigma_{n2} + \cdots + H_n\sigma_n^2$$

这就是下一节的公式 (26.6a)。

### 附录 26B：公式 (26.10) 的推导

遵循附录 26A 中推导公式 (26A.2) 的优化过程：

$$\frac{dL}{dW_i} = (\overline{R}_i - R_f) - \frac{\sum_{i=1}^n W_i(\overline{R}_i - R_f)}{\sigma_p^2} \left( W_i \beta_i^2 \sigma_m^2 + \beta_i \sum_{j=1}^n W_j \beta_j \sigma_m^2 + W_i \sigma_{\epsilon i}^2 \right) = 0 \quad j \neq i$$

令 $H_i = \left[ (\overline{R}_p - R_f) / \sigma_p^2 \right] W_i$，并求解任意 $H_i$，
$$H_i = \frac{\overline{R}_i - R_f}{\sigma_{\epsilon i}^2} - \frac{\beta_i \sigma_m^2 \sum_{j=1}^n H_j \beta_j}{\sigma_{\epsilon i}^2} \tag{26B.1}$$
将方程两边乘以 $\beta_i$：
$$H_i \beta_i = \frac{(\overline{R}_i - R_f) \beta_i}{\sigma_{\epsilon i}^2} - \frac{\beta_i \sigma_m^2 \sum_{j=1}^n H_j \beta_j^2}{\sigma_{\epsilon i}^2} \tag{26B.2}$$
将 $n$ 个这种形式的方程相加得到## 附录 26C：公式 (26.15) 的推导

本附录讨论如何使用绩效指标来检验不允许卖空的最优投资组合。因此，必须修改附录 26.B 中的公式 (26B.1)：

$$H_i = \frac{\bar{R}_i - R_f}{\sigma_{\epsilon i}^2} - \frac{\beta_i \sigma_m^2}{\sigma_{\epsilon i}^2} \sum_{j=1}^{n} \beta_j H_j + \mu_i,$$

其中，对于所有 $i$，$H_i \geq 0, \mu_i \geq 0$，且 $\mu_i H_i = 0$。

该公式的论证可在 Elton 等人 (1976) 的著作中找到。假设所有将包含在最优投资组合（称为 $d$）中的股票都能被找到，并将这些股票排列为 $i = 1, 2, \dots, d$，那么对于构成最优投资组合的股票子集：

$$H_i = \frac{\bar{R}_i - R_f}{\sigma_{\epsilon i}^2} - \frac{\beta_i \sigma_m^2}{\sigma_{\epsilon i}^2} \sum_{j=1}^{d} H_j \beta_j \text{ 且 } \mu_i = 0$$

将等式两边乘以 $\beta_j$，对 $d$ 中的所有股票求和，并重新整理可得：

$$\sum_{j=1}^{d} H_j \beta_j = \frac{\sum_{j=1}^{d} \left( \frac{\bar{R}_j - R_f}{\sigma_{\epsilon j}^2} \right) \beta_j}{1 + \sigma_m^2 \sum_{j=1}^{d} \frac{\beta_j^2}{\sigma_{\epsilon j}^2}}.$$

注意，由于集合 $d$ 包含了所有 $H_i$ 为正的股票：

$$\sum_{j=1}^{n} H_j \beta_j = \sum_{j=1}^{d} H_j \beta_j,$$

并令：

$$C^* = \sigma_m^2 \frac{\sum_{j=1}^{d} \frac{\bar{R}_j - R_f}{\sigma_{\epsilon j}^2} \beta_j}{1 + \sigma_m^2 \sum_{j=1}^{n} \frac{\beta_j^2}{\sigma_{\epsilon j}^2}}.$$

利用 (26C.4)，将公式 (26C.1) 代入并重新整理后，可得到以下关于 $H_i$ 的方程：

$$H_i = \frac{\beta_i}{\sigma_{\epsilon i}^2} \left( \frac{\bar{R}_i - R_f}{\beta_i} - C^* \right) + \mu_i$$

由于 $\mu_i \geq 0$，$\mu_i$ 的存在只会增加 $H_i$ 的值。因此，如果 $H_i$ 为正，$\mu_i = 0$ 永远不会使其为零，该证券应被纳入投资组合。如果当 $\mu_i = 0$ 时 $H_i < 0$，那么 $\mu_i$ 的正值可以增加 $H_i$。然而，由于 $\mu_i$ 和 $H_i$ 的乘积必须等于零，如公式 (26C.1) 所示，$\mu_i$ 的正值意味着 $H_i = 0$。因此，任何当 $\mu_i = 0$ 时 $H_i < 0$ 的证券都必须被排除。所以，正文中的公式 (26.15) 可用于估计投资组合的最优权重。

### 附录 26D：二次规划与库恩-塔克条件

二次规划算法基于高等微积分中称为库恩-塔克条件的技术。该技术可以解决不允许卖空的最优投资组合问题。该问题可表述为：

$$\text{Max}_{\{W_i, i=1,2,...,n\}} F(W) = \frac{\overline{R_p} - R_f}{\sigma_p}$$

约束条件为：

$$\sum_{i=1}^{n} W_i = 1$$

$$W_i \geq 0, i = 1, 2, ...n$$

其中：

$$\overline{R_p} = \sum_{i=1}^{n} W_i \overline{R_i}$$

$$\sigma_p = \left[ \sum_{i=1}^{n} W_i^2 \sigma_i^2 + \sum_{i=1}^{n} \sum_{j=1}^{n} W_i W_j \sigma_{ij} \right]^{1/2}$$

为了找到 $F(W)$ 的最大值，最优权重 $W = (W_1, W_2, ...W_n)$ 在图 26.4 中有两种情况。如果 $F(W)$ 是图 26.4a 中 $W_i$ 的函数，那么 $F(W)$ 的最大值出现在 $P$ 点，此时在正的最优权重（$W_i > 0$）处 $\frac{dF(W)}{dW_i} = 0$。然而，在图 26.4b 中，由于不允许卖空，$F(W)$ 的最大可行值出现在 $P'$ 点而非 $P$ 点，此时在最优权重（$W_i = 0$）处 $\frac{dF(W)}{dW_i} < 0$。因此，通常情况下，我们可以在以下条件下获得最优权重：

$$\frac{dF(W)}{dW_i} \leq 0$$

$$\frac{dF(W)}{dW_i} W_i = 0$$

我们可以将这些条件重写为五个库恩-塔克条件：

$$\frac{dF(W)}{dW_i} + A_i = 0$$

$$W_i A_i = 0$$

$$W_i \geq 0$$

$$A_i \geq 0$$

$$\sum_{i=1}^{n} W_i = 1$$

当最大可行值出现在 $\frac{dF(W)}{dW_i} < 0$ 时，$A_i$ 为正且 $W_i$ 等于零。如果最大可行值出现在 $\frac{dF(W)}{dW_i} = 0$，则 $A_i$ 等于零且 $W_i$ 为正。在下一部分，我们将在 Excel 中求解库恩-塔克条件下的最优权重。

以图 26.5 中的示例为例：初始权重 $W = (0.1, 0.2, 0.7)$，$\frac{dF(W)}{dW_i}$ 可通过附录 26A 中的公式 (26A.2) 以及下表所示的超额收益和协方差矩阵值计算得出。

然后我们使用 Excel 中的“规划求解”功能来寻找最优权重 $W$。将目标单元格 B5 设置为等于 1（第五个库恩-塔克条件），选择 B2 到 C4 的范围作为可变单元格，并选择第一和第二个库恩-塔克条件作为约束条件。对于第三和第四个库恩-塔克条件，按“选项”进入规划求解选项，选择“假定非负”并按“确定”。然后返回规划求解参数并按“求解”。如果第一次求解找不到解决方案，请再次使用“规划求解”功能，直到规划求解找到如图 26.6 所示的解决方案。

## 附录 26E：具有卖空约束的投资组合优化⁴

- (1) 投资者具有单期效用函数，他们在财富边际效用递减的框架内最大化效用。他们追求回报，但规避风险。
- (2) 投资者只关心其投资组合在投资期内回报的前两阶矩。
- (3) 投资者可以无限制地进行多头和空头交易。
- (4) 金融市场是无摩擦的，即没有税收和成本。

假设风险投资可以用 \(N\) 个证券的多元回报向量 \(\mathbf{R}^T\) 来表征。资产回报的预期风险溢价和方差-协方差可以分别表示为向量 \(\mu\) 和正定矩阵 \(\mathbf{V}\)。令 \(\Omega\) 为所有定义资产权重的实向量 \(\mathbf{w}\) 的集合，使得 \(\mathbf{w}^T\mathbf{1} = 1\)，其中 \(\mathbf{1}\) 是一个 \(N\) 维的全1向量。投资组合的预期回报为 \(\mu_p = \mathbf{w}^T\mu\)，投资组合的方差为 \(\sigma_p = \mathbf{w}^T\mathbf{V}\mathbf{w}\)。在考虑所有约束条件以最小化投资组合风险的目标下，有效前沿可以表示为一个拉格朗日函数：

> $$\min_{\{\mathbf{w},\phi,\eta\}} \Xi = \frac{1}{2} \mathbf{w}^T \mathbf{V} \mathbf{w} + \phi(\mu_p - \mathbf{w}^T \mu) + \eta(1 - \mathbf{w}^T \mathbf{1}) \qquad (26\text{E}.1)$$

如前一节所述，最优投资组合权重是资产回报的均值、方差和协方差的函数。考虑一个具有 $N$ 个资产的广义情况，令：

$$\mathbf{A}=\mathbf{1}^T\mathbf{V}^{-1}\mathbf{R}, \mathbf{B}=\mathbf{R}^T\mathbf{V}^{-1}\mathbf{R}, \mathbf{X}=\mathbf{1}^T\mathbf{V}^{-1}, \text{ 且 } \Delta=\mathbf{B}\mathbf{X}-\mathbf{A}^2$$

上述二次函数的解为（参见 Pennacchi 2008）：

$$\mathbf{w}_p = \frac{1}{\Delta} \left[ (\mathbf{X}\mu_p - \mathbf{A})(\mathbf{V}^{-1}\mathbf{R}) + (\mathbf{B} - \mathbf{A}\mu_p)(\mathbf{V}^{-1}) \right]$$

在马科维茨模型中进一步考虑了卖空约束。表示非负投资组合权重的不等式为：

$$\mathbf{w}_1 \geq 0, \mathbf{w}_2 \geq 0, \ldots, \mathbf{w}_N \geq 0, \text{ 其中 } \mathbf{w} = [\mathbf{w}_1, \mathbf{w}_2, \ldots, \mathbf{w}_N]$$

这种约束分散化的解是将公式 (26.3) 纳入公式 (26.1)。尽管投资组合权重的约束（$\mathbf{w}^T\mathbf{1} = 1$ 和公式 (26E.3)）是线性的，但目标函数（即最小化 $\sigma_p$）是非线性的，因为它包含了投资组合权重的平方和交叉乘积。由于对 $\mathbf{w}$ 中每个元素的不等式限制，没有标准软件包可以解决这个二次规划问题。⁵

库恩-塔克条件经常被用来解决上述问题。考虑到目标函数的二次性质，传统的拉格朗日技术在求解全局最优值时会遇到困难。当不等式是活跃的，它们将被视为等式并包含在拉格朗日函数中。一旦等式不活跃，它们就应该被排除在外。其优点是库恩-塔克条件要求目标函数的梯度可以表示为约束梯度的乘子加权组合。一旦包含更多约束，二次规划问题就会变得复杂，并且可以通过计算机程序来解决。⁶ 然而，与无约束优化相比，这种资产配置中的约束优化结果会产生更多可行的投资组合。⁷

### (1) 一个数值示例

考虑前一节中举例的三资产情况，我们有以下目标函数和约束函数：

$$\min \sigma_p^2 = \sum_{j=1}^3 \sum_{i=1}^3 W_j W_i \text{Cov}(R_j, R_i),$$

$$\text{s.t.} E(R_p) = \sum_{i=1}^3 W_i E(R_i),$$

$$\sum_{i=1}^3 W_i = 1$$

$$W_1 \geq 0, W_2 \geq 0, W_3 \geq 0.$$

将公式 (26E.4) 中的变量替换，我们可以将公式 (26E.1) 重写为：

$$\min \Xi = [W_1^2 \sigma_{11} + W_2^2 \sigma_{22} + W_3^2 \sigma_{33}] + 2(W_1 W_2 \sigma_{12} + W_1 W_3 \sigma_{13} + W_2 W_3 \sigma_{23})$$

⁵ 详细讨论参见 Elton 等人 (2007) 的第 6 章和第 9 章。
⁶ 参见 Elton 等人 (2007) 的第 6 章和 Rardin (1998) 的第 14 章。
⁷ 参见 Jagannathan 和 Ma (2003)。Chiou 等人 (2009) 实证研究了权重约束对国际分散化的影响，并建议在投资组合权重中加入上下限可以增强资产配置的可行性。

其中 $\varphi$、$\eta$ 和 $\lambda_i$ ($i = 1, 2, 3$) 是拉格朗日乘数。它们代表了约束的影子价格或惩罚。相应的互补松弛条件为：

$$\varphi(E(R_p) - \sum_{i=1}^{3} W_i E(R_i)) = 0$$
$$\eta(\sum_{i=1}^{3} W_i - 1) = 0$$
$$-\lambda_1 W_1 = 0$$
$$-\lambda_2 W_2 = 0$$
$$-\lambda_3 W_3 = 0$$

上述互补松弛条件表明，在局部最优解处，要么不等式约束是起作用的（即取等号），要么对应的拉格朗日变量应等于零。对于可微的非线性规划，如果解 $W_i$、$\varphi$、$\eta$、$\lambda_i$ ($i = 1, 2, 3$) 满足互补松弛条件、原始约束条件和梯度方程：

$$\nabla \frac{\partial \sigma_p^2}{\partial W_i} = \sum \nabla \text{Constraint}(W_1, W_2, W_3) \cdot \text{LM}$$

那么它们就满足库恩-塔克条件。任何使得存在相应拉格朗日乘数满足这些条件的 $W_i$ ($i = 1, 2, 3$) 组合都被称为库恩-塔克点。我们的投资组合模型具有以下目标函数梯度：

$$\nabla \frac{\partial \sigma_p^2}{\partial W_i} = \begin{pmatrix} 0.91W_1 + 0.0018W_2 + 0.0008W_3 \\ 0.0018W_1 + 0.1228W_2 + 0.002W_3 \\ 0.0008W_1 + 0.002W_2 + 0.105W_3 \end{pmatrix}$$

五个线性约束的梯度为：

$$\nabla \text{Constraint}_1(W_1, W_2, W_3) = (0.0053, 0.0055, 0.0126)$$
$$\nabla \text{Constraint}_2(W_1, W_2, W_3) = (1, 1, 1)$$
$$\nabla \text{Constraint}_3(W_1, W_2, W_3) = (1, 0, 0)$$
$$\nabla \text{Constraint}_4(W_1, W_2, W_3) = (0, 1, 0)$$
$$\nabla \text{Constraint}_5(W_1, W_2, W_3) = (0, 0, 1)$$

因此，库恩-塔克条件中的梯度方程部分为：

$$0.0053\varphi + 1\eta + 1\lambda_1 = 0.91W_1 + 0.0018W_2 + 0.0008W_3 \qquad (26\text{E.10})$$

$$0.0055\varphi + 1\eta + 1\lambda_2 = 0.0018W_1 + 0.1228W_2 + 0.002W_3$$

$$0.0126\varphi + 1\eta + 1\lambda_3 = 0.0008W_1 + 0.002W_2 + 0.105W_3$$

以及作为条件一部分的原始约束：

$$E(R_p) = \sum_{i=1}^{3} W_i E(R_i) \qquad (26\text{E.10})$$

$$\sum_{i=1}^{3} W_i = 1$$

$$W_1 \ge 0$$

$$W_2 \ge 0$$

$$W_3 \ge 0$$

还有公式 (26E.6) 中的互补松弛条件。

请注意，投资组合权重是五个拉格朗日乘数的函数，并受不等式约束限制。由于 $W_i$ 的解函数是多维的，我们无法用图形展示它们的关系。可以从任意可行点出发，然后通过实施可行的小步长拉格朗日乘数调整，搜索一个改进的可行方向 $\Delta(W_1, W_2, W_3)$。一个改进可行搜索的停止不一定代表当前库恩-塔克点就是全局最优解，但表明它是一个局部最优解。由于每个权重没有解析解函数，可能需要持续搜索直到找不到改进为止。在我们的案例中，如果

$$\nabla \frac{\partial \sigma_p^2}{\partial W_i} \cdot \Delta(W_1, W_2, W_3) < 0, \qquad (26\text{E.12})$$

则目标函数得到改进。通过应用Microsoft Excel和MATLAB$^8$等计算机软件，可以加速耗时的约束投资组合选择计算。

我们使用相同的数据集来构建无约束（NC）有效前沿和卖空约束（SS）有效前沿，如图26.7所示。当投资组合权重没有限制时，理论上投资者可以通过在不同证券中配置极端多头和空头头寸来无限扩大有效前沿的上界。如果投资者愿意承担无限风险，无约束有效前沿的最大回报可以是无穷大。在图26.7中，卖空约束下的最优分散化是无约束投资组合的一个子集。

在此案例中，两种投资组合的全局最小方差（MV）是相同的。相关信息列于表26.4。当证券间的相关系数和资产间的相对回报大小变化时，不同约束下的最小方差相同这一结论并不总是成立。请注意，最优分散化策略对投资组合中资产回报的前两阶矩（均值和方差）的变化很敏感。

请注意，理论上，如果投资者愿意通过配置极端巨大的多头和空头头寸来承担无限风险，那么无约束有效前沿的最大回报可以是无穷大。然而，由于这种极端权重分散化策略的均值-方差效率较低，其有效性值得怀疑。如表26.5所示的有效前沿上的投资组合，假设长期年无风险利率为4%，角解处的投资组合的均值-方差效率低于没有负权重和极高正权重的投资组合。

$^8$ 例如，Matlab语法frontcon允许用户输入一个定义资产最小值和最大值相关约束的矩阵。更多详细讨论，读者可参考Matlab金融函数的文本。

![](img/3d43132fc434376ae4bad2f2bc63ca59_696_0.png)

图 26.7 有效前沿

表 26.4 最小方差投资组合

| E(R) (%) | σ (%) | 投资组合权重 | w₁ (%) | w₂ (%) | w₃ (%) |
|---|---|---|---|---|---|
| 0.78 | 13.39 | | 38.57 | 28.10 | 33.33 |

表 26.5 有效前沿上的投资组合

| E(R) (%) | σ(%) | 夏普比率 | 投资组合权重 | w₁ (%) | w₂ (%) | w₃ (%) |
|---|---|---|---|---|---|---|
| 0.78 | 13.39 | 0.0333 | | 38.57 | 28.10 | 33.33 |
| 1.04 | 16.87 | 0.0422 | | 16.86 | 13.04 | 70.10 |
| 1.24 | 22.38 | 0.0406 | | -25.82 | -16.90 | 142.72 |
| 2.63 | 72.96 | 0.0315 | | -100.53 | -199.47 | 400.00 |
| 3.38 | 101.30 | 0.0300 | | -366.73 | 66.73 | 400.00 |

## 参考文献

Alexander, G. J. and B. J. Resnick. “更多关于估计风险与最优投资组合选择的单一规则。” *Journal of Finance*, v. 40 (March 1985), pp. 125–134.
Bodie, Z., A. Kane and A. Marcus. *Investments*, 7th ed. New York: McGraw-Hill Book Company, 2006.
Chen, S. N. and S. J. Brown. “估计风险与最优投资组合选择的简单规则。” *Journal of Finance*, v. 38 (September 1983), pp. 1087–1093.
Cheung, C. S. and C. C. Y. Kwan. “关于最优投资组合选择简单标准的注记。” *Journal of Finance*, v. 43 (March 1988), pp. 241–245.
Chiou, W. P., A. C. Lee and C. A. Chang. “有投资约束的情况下，投资者是否仍能从国际分散化中获益？” *Quarterly Review of Economics and Finance*, v. 49 (2009), pp. 449–483.
Chiou, W. P., A. C. Lee and Cheng F. Lee. “全球范围的股票回报、风险与法律环境。” *International Review of Economics and Finance*, v. 19 (2010), pp. 95–105.
Elton, E. J and M. J. Gruber. “专业管理的公共交易商品基金。” *Journal of Business*, v. 60 (April 1987), pp. 175–199.
Elton, E. J., M. J. Gruber, S. J. Brown and W. N. Goetzmann. *Modern Portfolio Theory and Investment Analysis*, 7th ed. New York: John Wiley & Sons, 2006.
Elton, E. J., M. J. Gruber and M. W. Padberg. “最优投资组合选择的简单标准。” *Journal of Finance*, v. 31 (December 1976), pp. 1341–1357.
Guerard, J. B. *Handbook of Portfolio and Construction: Contemporary Applications of Markowitz Techniques*. New York: Springer, 2010.
Jagannathan, R. and T. Ma. “大规模投资组合的风险降低：为什么施加错误约束有帮助。” *Journal of Finance*, v. 58 (2003), pp. 1651–1683.
Kwan, C. C. Y. “使用单一指数、多指数和常相关模型的投资组合分析：统一处理。” *Journal of Finance*, v. 39 (December 1984), pp. 1469–1483.
Lee, C. F. and A. C. Lee. *Encyclopedia of Finance*. New York: Springer, 2006.
Lee, C. F., A. C. Lee and J. C. Lee . *Handbook of Quantitative Finance and Risk Management*. New York: Springer, 2010.
Lee, C. F., J. C. Lee and A. C. Lee. *Statistics for Business and Financial Economics*. Singapore: World Scientific Publishing Co., 2000.
Lintner, J. “风险资产估值与股票投资组合中风险投资选择及资本预算。” *The Review of Economics and Statistics*, v. 57 (February 1965), pp. 13–37.
Maginn, J. L., D. L. Tuttle, J. E. Pinto and D. W. McLeavey. *Managing Investment Portfolios: A Dynamic Process*, CFA Institute Investment Series, 3rd ed. New York: John Wiley & Sons, 2007.
Markowitz, H. “投资组合选择。” *Journal of Finance*, v. 7 (March 1952), pp. 77–91.
Markowitz, H. *Portfolio Selection: Efficient Diversification of Investments*. New York: John Wiley and Sons, 1959.
Pennacchi, G. *Theory of Asset Pricing*. Boston: Addison-Wesley, 2008.
Rardin, R. *Optimization in Operations Research*. New Jersey: Prentice Hall, 1998.
Sharpe, W. F. “投资组合分析的简化模型。” *Management Science*, v. 9 (January 1963), pp. 277–293.
Sharpe, W. F. “资本资产价格：风险条件下的市场均衡理论。” *Journal of Finance*, v. 19 (September 1964), pp. 425–442.
Wackerly, D., W. Mendenhall and R. L. Scheaffer. *Mathematical Statistics with Applications*, 7th ed. California: Duxbury Press, 2007.