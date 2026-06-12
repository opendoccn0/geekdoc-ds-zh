

统计与计算

托马斯·哈斯万特

## Python统计入门

生命科学应用

第二版

![](img/4c660afbaf98aaf539f6092ddd0e7e41_0_0.png)

## 统计与计算

**丛书编辑**
沃尔夫冈·卡尔·赫尔德，柏林洪堡大学，德国柏林

统计与计算（SC）丛书包括关于统计计算和统计软件包的专著和高级教材。

更多关于本丛书的信息，请访问 [https://link.springer.com/bookseries/3022](https://link.springer.com/bookseries/3022)

托马斯·哈斯万特

## Python统计入门

生命科学应用

第二版

![](img/4c660afbaf98aaf539f6092ddd0e7e41_3_0.png)

托马斯·哈斯万特
医学工程与应用社会科学学院
上奥地利应用科学大学
林茨，奥地利

ISSN 1431-8784
统计与计算
ISBN 978-3-030-97370-4
https://doi.org/10.1007/978-3-030-97371-1

ISSN 2197-1706（电子版）
ISBN 978-3-030-97371-1（电子书）

第一版：© Springer International Publishing Switzerland 2016
第二版：© Springer Nature Switzerland AG 2022
本作品受版权保护。所有权利由出版商保留，无论涉及材料的全部或部分，特别是翻译权、转载权、插图重用权、朗诵权、广播权、以缩微胶片或任何其他物理方式复制的权利，以及信息存储和检索、电子改编、计算机软件或通过现在已知或未来开发的类似或不同方法进行传输的权利。
在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也并不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。
出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。无论是出版商还是作者或编辑，都不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的保证。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本施普林格印记由注册公司 Springer Nature Switzerland AG 出版
注册公司地址为：Gewerbestrasse 11, 6330 Cham, Switzerland

献给我两条腿、三条腿和四条腿的家庭伙伴：让、菲利克斯和他的妹妹杰西卡：感谢你们多年来提供的所有支持！

## 前言

### 第一版前言

在我自己研究工作的数据分析中，我经常被两件事拖慢：（1）我的统计知识不够，（2）现有的书籍提供理论背景，但没有真正的实践帮助。你手中（或在你的平板电脑或笔记本电脑上）的这本书，旨在解决这个确切的问题。它旨在提供足够的基本理解，让你知道你在做什么，并为你提供所需的工具。我相信本书中为最基本的统计问题提供的*Python*解决方案，至少解决了大多数物理学家、生物学家和医生在工作中遇到的90%的问题。所以，如果你是典型的攻读学位的研究生，或是分析最新实验的医学研究人员，你很可能会在这里找到所需的工具——包括解释和源代码。

这就是为什么我在本书中专注于统计基础和假设检验，并仅简要提及其他统计方法。我深知本书中介绍的大多数检验也可以使用统计建模来执行。但在许多情况下，这不是许多生命科学期刊中使用的方法。高级统计分析超出了本书的范围，而且——坦率地说——超出了我自己的统计知识。

我提供Python解决方案的动机基于两个考虑。一是我希望它们对每个人都是可用的。虽然像*Matlab*、*SPSS*、*Minitab*等商业解决方案提供了强大的工具，但大多数只能在学术环境中合法使用。相比之下，Python是完全免费的（在Python社区中常听到“免费啤酒”式的免费）。第二个原因是Python是我迄今为止遇到的最美的编程语言；大约在2010年，Python及其文档成熟到即使不是严肃的程序员也可以使用它。总之，本书、Python以及Python生态系统今天提供的工具，共同构成了一个美丽的、免费的套餐，涵盖了大多数研究人员一生中所需的全部统计知识。

### 第二版前言

自第一版出版以来，Python持续获得普及，并牢固确立为统计数据分析的首要编程语言之一。所有核心包都已成熟。并且得益于*Jupyter*作为交互式编程环境的惊人发展，Python对于编程背景较少的人来说变得更加易于使用。为了反映这些发展，并纳入我收到的关于改进材料呈现的建议，施普林格给了我机会出版《Python统计入门》的新版。

与第一版相比，进行了以下更改：

- 包*pandas*及其*DataFrames*已成为科学Python不可或缺的一部分，*Jupyter*框架用于交互式数据环境也是如此。相应地，本书为它们的介绍分配了更多的篇幅。
- 一个新的包*pingouin*为许多常见的统计函数提供了简化且更强大的接口。本书介绍了这个包，并添加了许多应用示例。
- 数据可视化得到了扩展，包括准备可发表的图形。
- 更详细地讨论了实验设计和功效分析。
- 新增了一节关于常用统计参数的置信区间。
- 新增了一章关于在数据中寻找模式，包括相关系数、互相关和自相关的介绍。为了应用这些概念，简要介绍了时间序列分析。

与第一版一样，本书的所有示例和解决方案再次在线提供。这包括代码示例和示例程序、包含额外或扩展信息的Jupyter笔记本，以及用于生成大多数图表的数据和Python代码。它们可以从 [https://github.com/thomas-haslwanter/statsintro-python-2e](https://github.com/thomas-haslwanter/statsintro-python-2e) 下载。

我希望这本书能帮助你进行数据的统计分析，并传达一些有时名称尴尬的统计分析程序背后通常非常简单的思想。

### 本书适用对象

本书假设

- 你有一些基本的编程经验：如果你之前没有做过编程，你可能想从Python开始，使用文中提供的一些优秀链接。同时开始编程*和*开始统计可能有点多。然而，大多数章节末尾提供的练习解决方案应该能帮助你快速掌握Python。
- 你不是统计专家：如果你有高级统计经验，Python和Python包中的在线帮助可能足以让你立即进行大部分数据分析。本书可能仍然能帮助你开始使用Python。然而，本书专注于统计的基本思想和假设检验，只有最后一部分介绍了线性回归建模和贝叶斯统计。

本书旨在为你提供统计数据分析所需的所有（或至少大部分）工具。我试图提供你需要理解你在做什么的背景。我不证明任何定理，也不应用数学，除非必要。对于所有检验，都提供了一个可运行的Python程序。原则上，你只需定义你的问题，选择相应的程序，并根据你的需要进行调整。这应该能让你快速上手，即使你的Python经验很少。这也是为什么我没有将软件作为一个单一的Python包提供；我预计你必须根据你的具体设置（数据格式等）定制每个程序。

本书分为三个部分

**第一部分**介绍了Python：如何设置它，用于入门的简单程序，以及如何避免一些常见错误的提示。它还展示了如何从不同来源读取数据到Python，以及如何可视化统计数据。

**第二部分**提供了统计分析的介绍；关于如何设计研究、功效分析，以及如何最好地分析数据；概率分布；以及最重要的假设检验概述。尽管现代统计牢固地建立在统计建模的基础上，但假设检验似乎仍然主导着生命科学。对于每个检验，都提供了一个Python程序，展示如何实现该检验。

**第三部分**介绍了相关和回归分析、时间序列分析和统计建模，并展望了高级统计分析程序。我还在本节中包含了离散数据的检验，如逻辑回归，因为它们利用了“广义线性模型”，我认为这是高级的。本部分以介绍贝叶斯统计的基本思想结束。

为了尽快实现所有这些目标，本书的附录A提供了关于如何高效开发正确且可运行代码的提示。这应该能让你达到快速完成任务的水平。

# 致谢

Python 的发展建立在用户社区的贡献之上，本书的某些章节也基于网络上一些优秀的资料。（已获得作者许可，可在此转载其贡献内容。）

我特别要感谢以下人士：

-   Christiane Takacs 通过润色统计学导论部分给予了我极大的帮助。
-   Connor Johnson 撰写了一篇非常出色的博客，解释了 statsmodels OLS 命令的结果，这为*统计模型*章节提供了基础。
-   Cam Davidson Pilon 撰写了优秀的开源电子书《*面向黑客的概率编程与贝叶斯方法*》。我从中借鉴了挑战者号灾难的例子来演示贝叶斯统计。
-   Fabian Pedregosa 关于有序逻辑回归的博客使我得以包含这个主题，否则坦白说这超出了我自身的能力范围。

我还要感谢 Springer 出版社给予我出版本书第二版的机会，并将前三章（Python、数据导入和数据展示）在很大程度上基于我的另一本书《*Python 信号分析实战*》的相应章节。

如果您有任何建议或更正，请发送电子邮件至我的工作地址 thomas.haslwanter@fh-ooe.at。如果我根据您的反馈进行了修改，除非另有说明，我将把您添加到贡献者列表中。如果您能包含错误所在句子的至少一部分，将便于我进行搜索。页码和章节编号也可以，但处理起来不那么容易。谢谢！

奥地利林茨
2022年8月

Thomas Haslwanter

# 目录

## 第一部分 Python 与统计学

1.  引言 ………………………………………………… 3
    1.1 为什么需要统计学？ ………………………………………………… 3
    1.2 约定 ………………………………………………… 5
    1.3 配套材料 ………………………………………………… 5

2.  Python ………………………………………………… 7
    2.1 入门 ………………………………………………… 8
    2.2 科学 Python 编程要素 ………………………………………………… 15
    2.3 交互式编程——IPython/Jupyter ………………………………………………… 28
    2.4 Python 统计包 ………………………………………………… 39
    2.5 编程技巧 ………………………………………………… 43
    2.6 练习 ………………………………………………… 45

3.  数据输入 ………………………………………………… 49
    3.1 文本 ………………………………………………… 49
    3.2 Excel ………………………………………………… 54
    3.3 Matlab ………………………………………………… 54
    3.4 二进制数据：NPZ 格式 ………………………………………………… 55
    3.5 其他格式 ………………………………………………… 56
    3.6 练习 ………………………………………………… 56

4.  数据展示 ………………………………………………… 59
    4.1 入门示例 ………………………………………………… 59
    4.2 Python 绘图 ………………………………………………… 62
    4.3 保存图形 ………………………………………………… 66
    4.4 为演示准备图形 ………………………………………………… 67
    4.5 统计数据集的展示 ………………………………………………… 70
    4.6 练习 ………………………………………………… 82

## 第二部分 分布与假设检验

5.  基本统计概念 ………………………………………………… 87
    5.1 总体与样本 ………………………………………………… 87
    5.2 数据类型 ………………………………………………… 89
    5.3 概率分布 ………………………………………………… 90
    5.4 自由度 ………………………………………………… 94
    5.5 研究设计 ………………………………………………… 94

6.  单变量分布 ………………………………………………… 105
    6.1 分布的特征 ………………………………………………… 105
    6.2 离散分布 ………………………………………………… 115
    6.3 正态分布 ………………………………………………… 120
    6.4 由正态分布导出的连续分布 ………………………………………………… 125
    6.5 其他连续分布 ………………………………………………… 132
    6.6 选定统计参数的置信区间 ………………………………………………… 135
    6.7 练习 ………………………………………………… 136

7.  假设检验 ………………………………………………… 139
    7.1 典型分析流程 ………………………………………………… 139
    7.2 假设检验与功效分析 ………………………………………………… 144
    7.3 灵敏度与特异度 ………………………………………………… 152
    7.4 受试者工作特征（ROC）曲线 ………………………………………………… 155
    7.5 练习 ………………………………………………… 157

8.  数值数据的均值检验 ………………………………………………… 159
    8.1 样本均值的分布 ………………………………………………… 159
    8.2 两组比较 ………………………………………………… 164
    8.3 多组比较 ………………………………………………… 168
    8.4 总结：为组间比较选择正确的检验方法 ………………………………………………… 176
    8.5 练习 ………………………………………………… 178

9.  分类数据的检验 ………………………………………………… 181
    9.1 比例与置信区间 ………………………………………………… 182
    9.2 使用频率表的检验 ………………………………………………… 183
    9.3 练习 ………………………………………………… 194

10. 生存时间分析 ………………………………………………… 197
    10.1 生存分布 ………………………………………………… 197
    10.2 生存概率 ………………………………………………… 198
    10.3 两组生存曲线的比较 ………………………………………………… 202

## 第三部分 统计建模

11. 发现信号中的模式 ………………………………………………… 205
    11.1 互相关 ………………………………………………… 205
    11.2 相关系数 ………………………………………………… 208
    11.3 决定系数 ………………………………………………… 211
    11.4 散点图矩阵 ………………………………………………… 214
    11.5 相关矩阵 ………………………………………………… 214
    11.6 自相关 ………………………………………………… 217
    11.7 时间序列分析 ………………………………………………… 218

12. 线性回归模型 ………………………………………………… 229
    12.1 简单拟合 ………………………………………………… 230
    12.2 设计矩阵与公式 ………………………………………………… 232
    12.3 使用 Python 进行线性回归分析 ………………………………………………… 237
    12.4 线性回归模型的结果 ………………………………………………… 241
    12.5 线性回归的假设与解释 ………………………………………………… 257
    12.6 自助法 ………………………………………………… 262
    12.7 练习 ………………………………………………… 262

13. 广义线性模型 ………………………………………………… 265
    13.1 比较与建模有序数据 ………………………………………………… 265
    13.2 GLM 要素 ………………………………………………… 266
    13.3 GLM 1：逻辑回归 ………………………………………………… 267
    13.4 GLM 2：有序逻辑回归 ………………………………………………… 270
    13.5 练习 ………………………………………………… 274

14. 贝叶斯统计 ………………………………………………… 275
    14.1 贝叶斯解释与频率学派解释 ………………………………………………… 275
    14.2 计算机时代的贝叶斯方法 ………………………………………………… 277
    14.3 示例：马尔可夫链蒙特卡洛模拟 ………………………………………………… 278
    14.4 总结 ………………………………………………… 280

# 附录 A：实用编程工具 ………………………………………………… 283

# 附录 B：习题解答 ………………………………………………… 293

# 附录 C：置信区间公式 ………………………………………………… 321

# 附录 D：网络资源 ………………………………………………… 323

# 术语表 ………………………………………………… 325

# 参考文献 ………………………………………………… 331

# 索引 ………………………………………………… 333

## 缩写

- **ACF**：自相关函数
- **AIC**：赤池信息准则
- **ANOVA**：方差分析
- **ARIMA**：自回归积分滑动平均模型
- **ARMA**：自回归滑动平均模型
- **BIC**：贝叶斯信息准则
- **CDF**：累积分布函数
- **CI**：置信区间
- **CQ**：代码量化程序
- **DF/DOF**：自由度
- **EOL**：行尾
- **GLM**：广义线性模型
- **GUI**：图形用户界面
- **HDF5**：层次数据格式5
- **HSD**：诚实显著差异
- **HTML**：超文本标记语言
- **IDE**：集成开发环境
- **IQR**：四分位距
- **ISF**：逆生存函数
- **ISO**：国际标准化组织
- **ISP2e**：https://github.com/thomas-haslwanter/statsintro-python-2e/tree/master/src/code_quantlets
- **JPEG**：联合图像专家小组
- **KDE**：核密度估计
- **MCMC**：马尔可夫链蒙特卡洛
- **NAN**：非数字
- **NPV**：阴性预测值
- **OLS**：普通最小二乘法
- **PACF**：偏自相关函数
- **PDF**：概率密度函数
- **PMF**：概率质量函数
- **PNG**：便携式网络图形
- **PPF**：百分位点函数
- **PPV**：阳性预测值
- **QQ-Plot**：分位数-分位数图
- **ROC**：受试者工作特征曲线
- **RVS**：随机变量样本
- **SARIMAX**：季节性自回归积分滑动平均外生模型
- **SD**：标准差
- **SE/SEM**：标准误（均值）
- **SF**：生存函数
- **SQL**：结构化查询语言
- **SS**：平方和
- **SVG**：可缩放矢量图形
- **TSA**：时间序列分析
- **Tukey HSD**：图基诚实显著差异检验

## 第一部分
Python与统计学

本书第一部分介绍了基于Python的统计学入门。在三四十页内涵盖整个语言是不可能的，因此，如果您是初学者，请参阅互联网上优秀的Python入门资料以获取详细信息。链接如下。本部分是Python的快速入门；它展示了如何在Windows、Linux或MacOS下安装Python，并通过有文档记录的编程示例逐步讲解。其中包含了一些技巧，以帮助避免学习Python时经常遇到的一些问题。

由于统计分析的大多数数据通常来自文本文件、Excel文件或由Matlab预处理的数据，第三章介绍了将这些类型的数据导入Python的简单方法。

第一部分的最后一章展示了在Python中可视化数据的各种方式。由于Python在交互式数据分析方面的灵活性导致了一定的复杂性，这可能会让新的Python程序员感到沮丧，因此各种类型交互式绘图的代码示例应该能帮助未来的Python开发者避免这些问题。

## 第1章
引言

![](img/4c660afbaf98aaf539f6092ddd0e7e41_16_0.png)

> 统计学是在未被解释的事物背景下，对变异性的解释（佚名）。

### 1.1 为什么需要统计学？

每天，我们都会面临结果不确定的情况，并且必须基于不完整的数据做出决策：“我应该跑去赶公交车吗？我应该买哪只股票？我应该和谁结婚？我应该服用这种药物吗？我应该给我的孩子接种疫苗吗？”其中一些问题超出了统计学的范畴（“我应该和谁结婚？”），因为它们涉及太多未知变量。但在许多情况下，统计学可以帮助从给定信息中提取最大化的知识，并清晰地阐明我们已知和未知的内容。例如，它可以将“这种药物可能会引起恶心”或“如果你不服用这种药物，你可能会死”这样的模糊陈述，转化为“每千名患者中有三名在服用此药时会感到恶心”或“如果你不服用此药，你有95%的几率会死亡”这样的具体陈述。

没有统计学，对数据的解释很快就会出现严重错误。以第二次世界大战期间德国坦克生产数量的估计为例，也被称为“德国坦克问题”。根据标准情报数据估计的每月德国坦克产量为1550辆；然而，基于观察到的坦克数量的统计估计为327辆，这与实际产量342辆非常接近（http://en.wikipedia.org/wiki/German_tank_problem）。

同样，使用错误的检验方法也可能导致错误的结果。

总的来说，统计学将有助于：

-   澄清问题。
-   确定能够回答该问题的变量及其度量方式。
-   确定所需的样本量。
-   描述变异性。
-   对估计参数做出定量陈述。
-   基于你的数据进行预测。

**阅读本书**：统计学最初是由著名数学家C. F. 高斯发明的——就像许多其他事物一样——他这样评价自己的工作：“Ich habe fleissig sein müssen; wer es gleichfalls ist, wird eben so weit kommen.”（“我必须努力工作；如果你也同样努力，你也会成功。”）正如阅读一本关于弹钢琴的书不会让你成为伟大的钢琴家一样，仅仅阅读本书也不会教会你统计数据分析。如果你没有自己的数据需要分析，你需要完成书中包含的练习。如果你感到沮丧或卡住了，你总是可以查看附录中提供的示例解答。

**练习**：大多数章节末尾提供的练习解答可以在附录中找到。根据我的经验，很少有人会独立完成大量练习，因此本书没有包含额外的练习。

如果这里的信息不够充分，可以在其他统计教科书和网络上找到更多材料。

**书籍**：有许多优秀的统计学书籍。我最喜欢的是（Altman 1999）：它没有过多讨论计算机和建模，而是对该领域进行了极其有用的介绍，特别是对于生命科学和医学应用。本手稿中的许多表述和例子都取自那本。一本更现代的书，篇幅更长，在我看来，读起来有点难，是（Riffenburgh 2012）。Kaplan（2009）提供了现代回归建模的简单介绍。如果你了解基本的统计学，Dobson和Barnett（2018）提供了一个非常好的广义线性模型入门，它对统计建模进行了扎实、高级的处理。

**WWW**：在网络上，你可以在以下网站找到非常广泛的英文统计学信息：

-   http://www.statsref.com/
-   http://www.vassarstats.net/
-   http://www.biostathandbook.com/
-   http://onlinestatbook.com/2/index.html
-   http://www.itl.nist.gov/div898/handbook/index.htm.

一个关于统计学和监管问题的优秀德语网页是 http://www.reiter1.com/。

我希望让你相信，Python为大多数你将遇到的统计问题提供了清晰灵活的工具，并且你会喜欢使用它。

### 1.2 约定

将使用以下约定。

-   需要在计算机上输入的文本使用Courier字体书写。例如，`plot(x,y)`。
-   命令行条目中的可选文本用 `<...>` 表示，例如 `<InstallationDir>`。
-   指代计算机程序和应用程序的名称用斜体书写，例如 *Jupyter*。
-   首次引入新术语或表达时也会使用斜体。
-   需要绝对记住的真正重要点如下所示：

> 这很重要！

### 1.3 配套材料

本书中展示的所有示例和解答均可在线获取。这包括代码示例和示例程序、包含额外或扩展信息的Jupyter Notebooks，以及用于生成许多图表的数据和Python代码。它们可以从 *GitHub* https://github.com/thomas-haslwanter/statsintro-python-2e 下载，该仓库按文件夹组织：

| **文件夹** | **描述** |
| :--- | :--- |
| **data** | 运行程序所需的原始数据。 |
| **resources** | 本仓库使用的图像。 |
| **ipynbs** | 包含示例以及超出本书内容的额外或扩展信息的Jupyter Notebooks。 |
| **src/exercise_solutions** | 大多数章节末尾呈现的练习的解答。 |
| **src/listings** | 本书中明确列出的程序。 |
| **src/figures** | 用于生成文本中Python图表的代码。除非另有说明，Python图表的源代码可在源文件 `F<chapter-#>_<figure-#>_xxx.py` 中找到。例如，图8.4可以用 `F8_4_anovaOneway.py` 中的Python代码生成。 |
| **src/code_quantlets** | 额外的代码示例。 |

在本书中，对本仓库中 `src/code_quantlets` 目录的引用将缩写为 `<ISP2e>`。同时请务必查看该存档顶层文件夹中的 `Errata.pdf` 文件，该文件会持续更新，以修正书籍出版后发现的任何错误。

*GitHub* 上的软件包被称为*仓库*，可以轻松复制到您的计算机：当您的计算机上安装了 git 后，只需在命令终端中输入 `git clone <RepositoryName>`（此处指上面给出的 `statsintro-python-2e` 仓库名称），整个仓库——包括代码和数据——就会被“克隆”到您的系统中。或者，您也可以从那里下载一个 ZIP 压缩包到您的本地系统。

## 第 2 章
Python

Python 是免费的，具有完全且一致的面向对象特性，并拥有大量（免费的）科学工具箱（例如，http://www.scipy.org/）。Google、NASA 以及许多其他机构都在使用它。关于 Python 的信息可以在 http://www.python.org/ 找到。如果您想将 Python 用于科学应用，目前最好的入门方式是使用 Python 发行版，例如 *WinPython*，或者来自 *Continuum Analytics* 的 *Anaconda*。这些发行版包含了基于 Python 的完整科学和工程开发软件，用于数值计算、数据分析和数据可视化。它们还附带了 *Qt* 图形用户界面以及交互式科学/开发环境 Spyder。如果您已经有使用 *Matlab* 的经验，文章 *NumPy for Matlab Users* (https://numpy.org/devdocs/user/numpy-for-matlab-users.html) 概述了这两种语言之间的异同。

Python 是一种非常高级的动态面向对象编程语言（图 2.1）。它被设计得易于编程和易于阅读。它始于 1980 年，此后在从 Web 开发、系统管理到科学和工程等广泛领域获得了巨大的普及。Python 是开源的，并已成为最成功的编程语言之一。我从其他编程语言转向 Python 有三个原因：

1.  它是我所知的最优雅的编程语言。
2.  它是免费的。
3.  它功能强大。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_21_0.png)

图 2.1 Python 标志

### 2.1 入门

#### 2.1.1 发行版和软件包

Python 核心发行版仅包含通用编程语言的基本功能。Python 本身是一种解释型编程语言，没有针对向量或矩阵操作或绘图进行优化。扩展 Python 功能的软件包必须显式加载。科学应用最重要的软件包是 numpy，它使得向量和矩阵操作快速高效；以及 matplotlib，这是用于生成图形输出最常用的软件包。SciPy 包含重要的科学算法。而 pandas 已被广泛用于统计数据分析。它提供了带标签的二维数据结构 DataFrames，使数据处理更加灵活和直观。Python 可以与不同的前端一起使用（图 2.2）：从命令行或终端；交互式地，使用 Jupyter 和 IPython；以及从“集成开发环境”（IDE）。

IPython 提供了交互式数据分析的工具，而 Jupyter 为 IPython 提供了不同的前端。IPython 让您可以快速显示图形、更改目录、探索工作区、提供命令历史记录等。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_21_1.png)

图 2.2 Python 可以从不同的前端使用：从命令行（左）、交互式（中）和从 IDE（右）

![](img/4c660afbaf98aaf539f6092ddd0e7e41_22_0.png)

图 2.3 展示了本书中使用的最重要 Python 软件包的模块化结构。

为了方便使用 Python，所谓的 *Python 发行版* 收集了最重要软件包的匹配版本，我强烈（!）建议在入门时使用这些发行版之一。否则，很容易被海量的可用 Python 软件包所淹没。我最喜欢的 Python 发行版是

- *WinPython*，推荐给 Windows 用户。撰写本文时，最新版本是 3.10.5
  https://winpython.github.io/
- *Anaconda*，由 Continuum 提供，适用于 Windows、Mac 和 Linux。撰写本文时，最新的 *Anaconda* 版本是 2020.11，使用 Python 3.9。
  https://www.anaconda.com/products/individual

我目前使用的是 *WinPython*，它是免费且可定制的。*Anaconda* 也可以在 Mac OS 和 Linux 下运行，并且对教育用途免费。
本书中的 Python 代码示例期望 Python 版本 ≥ 3.6。

本书中包含的程序已在 Windows 和 Linux 下测试过。在 Windows 下，使用了以下软件包版本：

- *python 3.8.9* ... 基本的 Python 安装。
- *numpy 1.20.2+mkl* ... 用于处理向量和数组。
- *scipy 1.6.2* ... 所有基本的科学算法。
- *matplotlib 3.4.1* ... 事实上的标准绘图和可视化模块。
- *pandas 1.2.4* ... 为 Python 添加了 `DataFrames`（想象一下功能强大的电子表格）。
- *seaborn 0.11.1* ... 统计可视化包和可视化。
- *pingouin 0.4.0* ... 易于使用的统计函数，用于执行最常用的统计检验。
- *statsmodels 0.12.2* ... 用于高级统计建模。
- *ipython 7.22.0* ... 用于交互式工作。
- *jupyter 1.0.0* ... 用于交互式工作环境，例如 *JupyterLab*、*Jupyter Notebook* 或 *Qt console*。

所有这些软件包都包含在 *WinPython* 和 *Anaconda* 发行版中。个别应用程序可能需要的其他软件包可以使用 `pip` 或 `conda` 轻松安装。

### a) **PyPI—Python 软件包索引**

Python 软件包索引 (*PyPI*) ([https://pypi.org/](https://pypi.org/)) 是一个 Python 编程语言的软件仓库，包含超过 390,000 个项目！

可以使用以下命令从 Windows 命令 shell (cmd) 或 Linux 终端轻松安装来自 *PyPI* 的软件包

```
pip install <package>
```

要更新软件包，请使用

```
pip install <package> -U
```

要获取计算机上安装的所有 Python 软件包列表，请输入

```
pip list
```

要显示有关特定软件包的信息，请输入

```
pip show <package>
```

*Anaconda* 使用 `conda`，一个更强大的安装管理器。但 `pip` 也适用于 *Anaconda*。

#### 2.1.2 Python 的安装

虽然 Python 和所需的软件包可以手动安装，但通常从一个完整的 Python 发行版开始要容易得多。

### a) **在 Windows 下**

*WinPython* 和 *Anaconda* 都不需要管理员权限进行安装。

**WinPython** 在下文中，我假设 `<WinPythonDir>` 是 *WinPython* 的安装目录。

> **提示：** 不要将 *WinPython* 安装到 Windows 程序目录（通常是 `C:\Program Files` 或 `C:\Program Files (x86)`），因为这可能导致在执行 *WinPython* 时出现权限问题。

- 从 [https://winpython.github.io/](https://winpython.github.io/) 下载 WinPython。
- 运行下载的 .exe 文件，并将 *WinPython* 安装到您选择的 `<WinPythonDir>` 中。（在我自己的系统上，我将所有不修改 Windows 注册表的程序，如 *WinPython*、`vim` 和 `ffmpeg`，都放在一个名为 `C:\Programs` 的文件夹中。）
- 安装后，对您的 *Windows 环境* 进行更改，方法是输入 `Win -> env -> Edit environment variables for your account`（注意这与系统环境不同！）：
- 将目录
  <WinPythonDir>\python-3.8.9.amd64;
  <WinPythonDir>\python-3.8.9.amd64\Scripts\;
  （或您的 Python 版本号）添加到 PATH 中。（这使得
  Python 和 IPython 可以从标准 Windows 命令行访问，
  可以通过输入 Win+cmd 快速到达。）
- 从 PATH 中移除默认的
  %USERPROFILE%\AppData\Local\Microsoft\WindowsApps
  （因为它包含一个误导性的 python.exe 链接）。
- 如果您确实拥有管理员权限，您应该激活
  <WinPythonDir>\WinPython Control Panel.exe ->
  Advanced -> Register Distribution。
  （这会将 .py 文件与此 Python 发行版关联起来。）

###### Anaconda

- 从
  https://www.anaconda.com/distribution/ 下载 Anaconda。
- 按照网页上的安装说明进行操作。在安装过程中，
  允许 Anaconda 对您的环境 PATH 进行建议的修改。
- 安装后：在 Anaconda Launcher 中，点击更新（在应用程序旁边），
  以确保您运行的是最新版本。

**安装其他软件包** 当我遇到安装其他软件包的困难时，Christoph Gohlke 提供的预编译软件包多次拯救了我，可在 http://www.lfd.uci.edu/~gohlke/pythonlibs/ 获取：从那里您可以下载适用于您当前 Python 版本的 <program>.whl 文件，然后只需使用 pip install <program>.whl 即可安装。

##### a) 在 Linux 下

以下过程适用于 Linux Mint 20.1：

- 下载最新版本的 Anaconda。
- 打开终端，并导航到您下载文件的位置。
- 使用 bash Anaconda<xx>-y.y.y-Linux-x86.sh 安装 Anaconda
- 使用 sudo apt-get update 更新您的 Linux 安装。

###### 关于 Anaconda 的说明

- 如果您选择一个用户可写的安装位置，例如 ~/Anaconda，则不需要 root 权限来安装 Anaconda。
- 自解压完成后，您应该将 Anaconda 二进制目录添加到您的 PATH 环境变量中。
- 由于所有 Anaconda 都包含在一个目录中，卸载 Anaconda 很容易：您只需删除整个安装位置目录。
- 如果仍然存在任何问题，Mac 和 Unix 用户应查阅 Johansson 的安装提示：
  https://github.com/jrjohansson/scientific-python-lectures

##### b) 在 Mac OS X 下

- 前往 https://www.anaconda.com/distribution/。
- 选择 Mac 安装程序（确保选择 *Mac OS X Python 3.x 图形安装程序*），并按照此按钮旁列出的说明操作。
- 安装完成后：在 *Anaconda Launcher* 中，点击 *update*（位于 Apps 旁边），以确保你运行的是最新版本。

安装后，*Anaconda* 图标应出现在桌面上。此过程不需要管理员密码。此下载版本的 *Anaconda* 包含 *Jupyter Notebook*、*Jupyter Qt console* 和 IDE *Spyder*。

要查看你的安装中包含哪些软件包（例如 *numpy*、*scipy*、*matplotlib* 和 *pandas*），请查阅适用于你 Python 版本的 *Anaconda Package List*。例如，Python 安装程序可能不包含 *seaborn*。要添加额外的软件包，例如 *seaborn*，请打开 *终端*，并输入 `pip install seaborn`。

#### 2.1.3 安装 R 和 rpy2

如果你之前没有使用过 *R*，可以安全地跳过本节。但是，如果你已经是 *R* 的热心用户，以下调整将允许你通过使用 *rpy2* 包，从 Python 内部利用 *R* 的强大功能。

##### a) 在 Windows 下

同样，*R* 的安装不需要管理员权限。你可以从 http://cran.r-project.org/ 下载最新版本（撰写本文时为 *R 4.1.0*），并将其安装到你选择的 `<RDir>` 安装目录中。

- 安装 *R* 后，通过输入以下命令将以下两个变量添加到你的 *Windows 环境* 中：
  `Win -> env -> Edit environment variables for your account:`
  - `R_HOME=<RDir> R-4.1.0`
  - `R_USER=<YourLoginName>`
  第一个条目是 *rpy2* 所必需的。最后一个条目并非真正必要，只是更好的风格。

**使用 Anaconda** 虽然 *WinPython* 自带 *rpy2*，但 *Anaconda* 不包含 *rpy2*。因此，在安装 *Anaconda* 和 *R* 之后，你应该使用以下命令安装 *rpy2*：

- `conda install -c conda-forge rpy2`。

##### b) 在 Linux 下

- 安装 *Anaconda* 后，使用以下命令安装 *R* 和 *rpy2*：
  `conda install -c conda-forge rpy2`。

#### 2.1.4 Python 资源

我最喜欢的 Python 科学应用入门书籍是 Scopatz 和 Huff (2015)。然而，该书不提供任何关于统计学的信息。如果你有一些编程经验，你当前阅读的这本书可能就足以让你开始进行数据分析。如果需要，可以在网上找到非常好的补充信息，那里有教程和优秀的免费书籍。以下链接都是开始学习 Python 的推荐信息来源：

- *Python Scientific Lecture Notes* 如果你不读其他任何东西，请读这个！ http://scipy-lectures.org/
- *NumPy for Matlab Users* 如果你有 Matlab 经验，请从这里开始 https://numpy.org/doc/stable/user/numpy-for-matlab-users.html 也请查看 http://mathesaurus.sourceforge.net/matlab-numpy.html
- *Lectures on scientific computing with Python* 来自 JR Johansson 的优秀 *IPython* 笔记本。 https://github.com/jrjohansson/scientific-python-lectures
- *The Python tutorial* 官方介绍 http://docs.python.org/3/tutorial
- *7 Steps to Python* 我自己为简化 Python 入门所做的努力 https://work.thaslwanter.at/py_intro/

在开发新代码时遇到问题，大多数时候我只是谷歌搜索；因此，我主要坚持使用官方 Python 文档页面和 http://stackoverflow.com。此外，我发现 Python 用户群出奇地活跃和乐于助人！

#### 2.1.5 一个简单的 Python 程序

##### a) Hello World

**Python Shell** 启动 Python 最简单的方法是在命令行输入 `python`。（当我说 *命令行* 时，在 *Windows* 中我指的是通过 `cmd` 启动的命令 shell，在 *Linux* 或 *Mac OS X* 中指的是 `terminal`。）然后你就可以开始执行 Python 命令了，例如，将 "Hello World" 打印到屏幕的命令：`print('Hello World')`。在我的 Windows 计算机上，这会产生

```
Python 3.8.9 (tags/v3.8.9:0a7dcbd, May  3 2021, 17:27:52)...
Type "help", "copyright", "credits" or "license" for more...
>>> print('Hello World')
Hello World
>>>
```

然而，大多数时候更推荐从第 2.3 节详细描述的 *IPython/Jupyter Qt console* 开始。例如，*Jupyter Qt console* 是一个交互式编程环境，提供了许多优势。当你在 *Qt console* 中输入 `print(` 时，你会立即看到关于 `print` 命令可能输入参数的信息。

**Python 模块**是扩展名为 `.py` 的文件，用于将 Python 命令存储在文件中以供以后使用。让我们创建一个名为 `helloWorld.py` 的新文件，其中包含单行代码

```
print('Hello World')
```

现在可以通过在命令行输入 `python helloWorld.py` 来执行此文件。

在 *Windows* 上，你实际上可以通过双击文件来运行它，或者如果扩展名 `.py` 与本地 Python 安装相关联，只需输入 `helloWorld.py`。在 *Linux* 和 *Mac OS X* 上，过程稍微复杂一些。在那里，文件需要包含一个额外的第一行，指定 Python 安装的路径。

```
#! \usr\bin\python
print('Hello World')
```

在这两个系统上，你还必须通过输入以下命令使文件可执行：

```
chmod +x helloWorld.py
```

然后才能使用 `helloWorld.py` 运行它。

##### b) square_me

为了增加复杂性，让我们编写一个 Python 模块，其中包含一个 *函数定义*，并打印出从零到五的数字的平方。（更多关于函数的内容在第 2.2.5 节。）我们将文件命名为 `L2_1_square_me.py`，它包含以下几行：

```
Listing 2.1: square_me.py

1 # This file shows the square of the numbers 0-5.
2 
3 def squared(x=10):
4     return x**2
5 
6 for ii in range(6):
7     print(ii, squared(ii))
8 
9 print(squared())
```

让我逐行解释这个文件中发生的事情：

1. 第一行以“#”开头，表示注释行。
3–4 这两行定义了函数 `squared`，它接受变量 `x` 作为输入，并返回该变量的平方（`x**2`）。如果函数在没有输入的情况下被调用，`x` 默认设置为 `10`。这种表示法使得定义函数输入的默认值非常简单。

**注意：** 函数的范围由缩进定义！这是许多 Python 程序员喜爱的一个特性，但新来者通常会觉得有点困惑。在这里，最后一个缩进的行是 *第 4 行*，它结束了函数定义。

6–7 这里，程序循环遍历前 6 个数字。同样，`for` 循环的范围由代码的缩进定义。在 *第 7 行*，每个数字及其对应的平方被打印到输出。

9 此命令没有缩进，因此在 `for` 循环结束后执行。它测试使用“()”调用函数（使用 `x` 的默认参数）是否也有效，并打印结果。

**注意：**

- 由于 Python 从 0 开始，*第 6 行* 中的循环包括从 0 到 5 的六个数字。
- 与某些其他语言不同，Python 区分函数调用的语法和寻址数组元素等的语法：函数调用，如 *第 7 行*，用圆括号 `( . . . )` 表示；数组或向量的单个元素通过方括号 `[ . . . ]` 寻址。

### 2.2 科学 Python 编程的要素

与上面的简单示例相比，现实世界的应用不仅涉及单个数字，还涉及向量和矩阵。这些，连同最重要的 Python 数据和文件结构，将在本节中描述。

#### 2.2.1 Python 数据类型

Python 提供了许多强大的数据结构，熟悉它们是值得的。最常见的有：

- *列表* 用于分组相同类型的对象。
- *Numpy 数组* 用于处理数值数据。（`numpy` 也提供数据类型 `np.matrix`。然而，根据我的经验，`np.array` 是可行的方法，因为许多数值和科学函数不接受 `matrix` 格式的输入数据。）
- *元组* 用于分组不同类型的对象。
- *字典* 用于命名的、结构化的数据集。
- *pandas DataFrames* 用于数据的简单导入和导出，以及统计数据分析。

对于简单的程序，你主要会用到列表和数组。字典用于将相关信息分组在一起。而元组主要用于从函数返回多个参数。

接下来，我们将使用*IPython*的输入/输出格式来展示Python代码，该格式将在第2.3节中介绍。

##### 列表 []
列表通常用于收集相同类型的项目（数字、字符串等）。它们是“可变的”，即其元素可以被修改。注意，“+”运算符用于连接列表。

```
In [1]: myList = ['abc', 'def', 'ghij']

In [2]: myList.append('klm')

In [3]: myList
Out[3]: ['abc', 'def', 'ghij', 'klm']

In [4]: myList2 = [1,2,3]

In [5]: myList3 = [4,5,6]

In [6]: myList2 + myList3
Out[6]: [1, 2, 3, 4, 5, 6]
```

##### 数组 []
用于数值数据操作的*向量*和*矩阵*。它们在*numpy*中定义。注意，向量和一维数组是不同的：向量*不能*被转置！对于数组，“+”运算符将对应元素相加；而数组方法*.dot*执行标量乘法。（从Python 3.5开始，标量乘法也可以使用运算符“@”执行。）

```
In [7]: import numpy as np
...: myArray2 = np.array(myList2)
...: myArray3 = np.array(myList3)

In [8]: myArray2 + myArray3
Out[8]: array([5, 7, 9])

In [9]: myArray2.dot(myArray3)
Out[9]: 32

In [10]: myArray2 @ myArray3
Out[10]: 32
```

##### 元组 ()
不同事物的集合。一旦创建，元组就不能被修改。（当我刚开始使用Python时，这真的让我很困扰。但由于我几乎只使用元组从函数返回参数，所以这并没有成为真正的限制。）

```
In [11]: import numpy as np

In [12]: myTuple = ('abc', np.arange(0,3,0.2), 2.5)
In [13]: myTuple[2]
Out[13]: 2.5
```

##### 字典 { }
字典是无序的（键/值）内容集合，其中内容通过`dict['key']`来访问。字典可以使用`dict`命令创建，也可以使用花括号{ ... }创建：

```
In [14]: myDict = dict(one=1, two=2, info='some information')

In [15]: myDict2 = {'ten':1, 'twenty':20, 'info':'more information'}

In [16]: myDict['info']
Out[16]: 'some information'

In [17]: myDict.keys()
Out[17]: dict_keys(['one', 'info', 'two'])
```

##### DataFrame
为处理命名的统计数据而优化的数据结构。它在pandas中定义。（参见第2.2.4节。）

#### 2.2.2 索引和切片

Greg Hewgill在stackoverflow¹上很好地总结了Python列表、元组或numpy数组中寻址单个元素的规则：

```
a[start:end]    # 从start到end-1的项目
a[start:]       # 从start到数组末尾的项目
a[:end]         # 从开头到end-1的项目
a[:]            # 整个数组的副本
```

还有一个`step`值，可以与上述任何一种形式一起使用：

```
a[start:end:step] # 从start到end，步长为step
```

需要记住的关键点是索引从0开始，*而不是*从1开始；并且`:end`值表示*不*在所选切片中的第一个值。因此，差值`end - start`是所选元素的数量（如果`step`为1，这是默认值）。`start`或`end`可以是负数。在这种情况下，计数从数组的末尾开始，而不是开头。所以

```
a[-1]       # 数组中的最后一个项目
a[-2:]      # 数组中的最后两个项目
a[:-2]      # 除最后两个项目外的所有项目
```

因此，`a[:5]`给你前五个元素（图2.4中的*Hello*），而`a[-5:]`给你最后五个元素（*World*）。

¹ http://stackoverflow.com/questions/509211/explain-pythons-slice-notation.

![](img/4c660afbaf98aaf539f6092ddd0e7e41_31_0.png)

图2.4 顶行的表达式表示选择列表或数组元素的可能表示法。索引从0开始，切片*不*包含最后一个值

#### 2.2.3 Numpy 向量和数组

*numpy*是使数字操作高效的Python模块。通常这样导入：

```
import numpy as np
```

默认情况下，它生成向量。最常用于生成数字的命令如下：

**np.zeros** 生成包含零的numpy数组。注意，它只接受一个(!)输入。如果你想生成一个零矩阵，这个输入必须是一个元组或列表，包含行数/列数！

```
In [1]: import numpy as np

In [2]: np.zeros(3)
    # 默认情况下numpy函数生成一维向量
Out[2]: array([ 0.,  0.,  0.])

In [3]: np.zeros( [2,3] )
Out[3]: array([[ 0.,  0.,  0.],
               [ 0.,  0.,  0.]])
```

**np.ones** 生成包含1的numpy数组。

**np.random.randn** 生成正态分布的数字，均值为*0*，标准差为*1*。要生成可重现的随机数，你必须指定随机数生成的起始点，例如，使用`np.random.seed(...)`，并选择一个整数。

**np.arange** 生成一个数字范围。参数可以是`start`、`end`、`steppingInterval`。注意，结束值被排除在外！虽然这有时可能有点麻烦，但它有一个优点，即可以轻松生成连续序列，没有任何重叠，也不会遗漏任何数据点：

```
In [4]: np.arange(3)
Out[4]: array([0, 1, 2])

In [5]: xLow = np.arange(0, 3, 0.5)

In [6]: xHigh = np.arange(3, 5, 0.5)

In [7]: xLow
Out[7]: array([ 0., 0.5, 1., 1.5, 2., 2.5])

In [8]: xHigh
Out[8]: array([ 3., 3.5, 4., 4.5])
```

**np.linspace** 生成线性间隔的数字

```
In [9]: np.linspace(0, 10, 6)
Out[9]: array([ 0., 2., 4., 6., 8., 10.])
```

**np.array** 从给定的数值数据生成numpy数组，是输入小矩阵的便捷表示法

```
In [10]: np.array([[1,2], [3,4]])
Out[10]: array([[ 1, 2],
       [3, 4]])
```

有几点是Python特有的，值得注意：

**矩阵** 简单来说就是“列表的列表”。因此，矩阵的第一个元素给你第一行，第二个元素给你第二行，依此类推：

```
In [11]: Amat = np.array([ [1, 2],
       [3, 4] ])

In [12]: Amat[0]
Out[12]: array([1, 2])
```

**警告：** 向量与一维矩阵不同！这是Python少数几个不直观的特性之一（至少对我来说是这样），并且可能导致难以发现的错误。例如，向量不能被转置，但矩阵可以。

```
In [13]: x = np.arange(3)

In [14]: Amat = np.array([ [1,2], [3,4] ])

In [15]: x.T == x
Out[15]: array([ True, True, True])
# 这表明向量仍然是向量，并且
# 使用'.T'进行转置对其形状
# 没有影响

In [16]: Amat.T == Amat
Out[16]: array([[ True, False],
       [False, True]])
```

**np.r_** 用于快速构建小行向量的有用命令。但我只用它来快速尝试。在我的程序中，我更喜欢更清晰但等效的np.array([...])

```
In [17]: np.r_[1,2,3]
Out[17]: array([1, 2, 3], dtype=int32)
```

**np.c_** 用于快速构建小列向量的有用命令。注意，列向量也可以使用**np.newaxis**命令生成：

```
In [18]: np.c_[[1.5,2,3]] # 注意双括号！
Out[18]: array([[1.5],
               [2. ],
               [3. ]])
```

```
In [19]: x[:, np.newaxis]
Out[19]: array([[0],
               [1],
               [2]])
```

**np.atleast_2d** 将向量（不能被转置；见上文）转换为相应的二维数组（可以被转置）：

```
In [20]: x = np.arange(5)

In [21]: x
Out[21]: array([0, 1, 2, 3, 4])

In [22]: x.T
Out[22]: array([0, 1, 2, 3, 4]) # 对一维向量没有影响

In [23]: x_2d = np.atleast_2d(x)

In [24]: x_2d.T
Out[24]: array([[0],
               [1],
               [2],
               [3],
               [4]])
```

**np.column_stack** 一个生成列矩阵的优雅命令：

```
In [25]: x = np.arange(3)

In [26]: y = np.arange(3,6)

In [27]: np.column_stack( (x,y) )
Out[27]: array([[0, 3],
               [1, 4],
               [2, 5]])
```

#### 2.2.4 pandas DataFrames

*pandas* (http://pandas.pydata.org/) 是一个广泛使用的Python包，提供了适合统计分析和数据操作的数据结构。它还增加了

##### a) DataFrame 的基本语法

特别是在统计数据分析（可理解为“数据科学”）中，*面板*数据结构（→ “pandas”）已被证明极其有用。为了在 Python 中处理此类带标签的数据，*pandas* 引入了所谓的“DataFrame”对象。DataFrame 是一个二维的、带标签的数据结构，其列可以包含不同类型的数据。你可以将其想象成一个电子表格或 SQL 表（见图 2.5）。DataFrame 是最常用的 *pandas* 对象。

对于统计分析，当 *pandas* 与 *statsmodels* 包（[https://www.statsmodels.org/](https://www.statsmodels.org/)）结合使用时，其功能会变得非常强大。

*pandas* 的 DataFrame 相比 *numpy* 数组具有一些显著优势：

- numpy 的 `array` 要求数据类型同质。相比之下，pandas 的 DataFrame 可以在每一列中包含不同的数据类型（浮点数、整数、字符串、日期时间等）（图 2.6）。
- pandas 内置了许多常见数据处理应用的功能：例如，简便的分组语法、简便的连接操作（在 pandas 中也非常高效），以及滚动窗口。
- DataFrame 允许通过列名来访问数据，这有助于你更好地跟踪和管理数据。

此外，*pandas* 拥有出色的数据输入和输出工具。让我从一个具体例子开始，创建一个包含“Time”、“x”和“y”三列的 DataFrame：

```python
import numpy as np
import pandas as pd

t = np.arange(0, 10, 0.1)
x = np.sin(t)
y = np.cos(t)

df = pd.DataFrame({'Time':t, 'x':x, 'y':y})
```

在 pandas 中，行通过索引访问，列通过列名访问。要仅访问第一列，你有两种选择：

```python
df.Time
df['Time']
```

要同时提取两列，可以将变量名放入一个列表中。使用以下命令，将生成一个新的 DataFrame `data`，其中包含 Time 和 y 两列：

```python
data = df[['Time', 'y']]
```

读入数据后，检查数据是否正确读入是一个好习惯。可以使用以下命令显示前几行或后几行数据：

```python
data.head()
data.tail()
```

例如，以下语句显示第 5 到第 10 行（注意，这里是 6 行）：

```python
data[4:10]
```

因为 10 – 4 = 6。（我知道，数组索引需要一些时间来适应。对我来说，将索引想象成指向元素的*指针*，并且它们从 0 开始，这很有帮助。见图 2.4）

DataFrame 的处理方式与 *numpy* 数组的处理方式有些不同。例如，可以同时访问（编号的）行和（带标签的）列，如下所示：

```python
df[['Time', 'y']][4:10]
```

可以通过应用 `iloc` 方法来使用标准的行/列表示法：

```python
df.iloc[4:10, [0,2]]
```

最后，有时我们希望直接访问数据，而不是 DataFrame 对象。这可以通过以下方式实现：

```python
data.values
```

如果所有数据类型相同，这将返回一个 *numpy* 数组。

##### b) 注意：数据选择

虽然 *pandas* 的 DataFrame 与 *numpy* 数组相似，但它们的设计理念不同。*numpy* 的语法源于 n 维矩阵的数学描述。相比之下，*pandas* 起源于面向列的数据库信息的数据分析。两者之间有一些你应该注意的区别：

- *numpy* 首先处理“行”。例如，`data[0]` 是数组的第一行。
- *pandas* 从列开始。例如，`df['values'][0]` 是 'values' 列的第一个元素。
- 如果 DataFrame 有带标签的行，可以使用 `df.loc['row_label']` 来提取，例如，名为“row_label”的行。如果想通过行号访问某一行，例如第“15”行，可以使用 `df.iloc[15]`。而 `iloc` 可用于访问“行/列”，例如 `df.iloc[2:4,3]`。
- 行的切片也有效，例如 `df[0:5]` 用于获取前 5 行。一个有时会令人困惑的约定是，如果你想切出单行，例如第“5”行，你必须使用 `df[5:6]`。`df[5]` 会引发错误！

代码：`ISP_showPandas.py` 演示了 pandas 处理缺失数据以及对数据项进行分组和透视的一些强大功能。

#### 2.2.5 函数、模块和包

Python 有三个不同层次的模块化结构：

**函数** 由关键字 `def` 定义，可以在 Python 程序的任何位置定义。它们返回 `return` 语句中的对象，通常位于函数末尾。

**模块** 是扩展名为 `.py` 的文件。模块可以包含函数和变量的定义，以及有效的 Python 语句。

**包** 是包含多个 Python 模块的文件夹，并且必须包含一个名为 `__init__.py` 的文件。例如，`numpy` 就是一个 Python 包。由于包主要用于组织大量的模块，本书将不对其进行讨论。

##### a) 函数

函数是一组接收输入、执行特定计算并产生输出的语句。其思想是将常用或重复执行的任务组合成一个函数，这样我们就不必为不同的输入一遍又一遍地编写相同的代码，而是可以调用该函数。在 Python 中，可以使用 `def` 命令在程序的任何位置声明函数。

清单 2.2 给出了一个简短的应用示例。注意，在函数定义中使用了所谓的“类型提示”（第 11 行）来指示输入和返回类型。它们是可选的，但能使代码更易于阅读和理解。

```python
# 清单 2.2: python_module.py

""" Python 函数演示 """

# 作者：    Thomas Haslwanter
# 日期：    2022年6月

# 导入标准包
import numpy as np
from typing import Tuple


def income_and_expenses(data : np.ndarray) -> Tuple[float,
        float]:
    """查找正数的总和与负数的总和。

    参数
    ----------
    data : numpy 数组 (:,n)
            收入和支出的账户交易记录

    返回
    -------
    income : 收入交易的总和
    expenses : 支出交易的总和
    """

    income = np.sum(data[data>0])
    expenses = np.sum(data[data<0])

    return (income, expenses)

if __name__=='__main__':
    testData = np.array([-5, 12, 3, -6, -4, 8])

    # 如果现实中的银行也能这么好就好了 ;)
    if testData[0] < 0:
        print('您的第一笔交易是亏损，已被移除。')
        testData = np.delete(testData, 0)
    else:
        print('恭喜：您的第一笔交易是盈利！')

    (my_income, my_expenses) = income_and_expenses(testData)
    print(f'您赚取了 {my_income:5.2f} 欧元，' + \
          f'花费了 {-my_expenses:5.2f} 欧元。')
```

下面详细描述了这段代码中发生的事情。清单 2.2 中的示例展示了如何定义和使用函数。

- **1:** 模块头，通常写成多行注释（"""< xxx > """)。
- **3/4:** 作者和日期信息（应与模块头分开）。<sup>3</sup>
- **7:** 必须显式导入所需的 Python 包。这里需要 *numpy*，按照惯例将其导入为 *np*。
- **8:** 来自 *typing* 包的 *Tuple* 命令将用于即将定义的函数的“类型提示”中。*类型提示* 提供了函数所使用对象类型及其返回类型的提示。它们是可选的，但能提高代码的可读性。
- **9/10:** 在函数定义前保留 2 个空行。

> <sup>3</sup>在本书的其余部分，为了保持程序清单的紧凑性，将省略“作者/日期”信息。

## 11：函数签名。

## 12–23：描述函数的多行注释。它还应包含函数所接受的参数信息，以及返回元素的信息。

## 11–28：函数定义。请注意，在Python中，函数块是通过缩进来定义的，而不是通过任何括号或`end`语句！这是让许多Python新手感到困扰的一个特性，但它确实有助于保持代码清晰和格式良好。重要提示：Python区分制表符和等量的空格。这可能导致非常难以检测的错误，因此请使用能自动将制表符转换为空格的优秀IDE！

## 25：
- `sum`命令来自`numpy`，因此必须在其前面加上`np`。
- 在Python中，函数参数用圆括号`( . . . )`表示，而列表、元组、向量和数组的元素则用方括号`[ . . . ]`表示。
- 在`numpy`中，你可以通过索引（参见第35行）或布尔数组（第25-26行）来选择数组的元素。

## 28：Python也使用圆括号来形成元素组，即所谓的“元组”。而`return`语句的作用显而易见：它从函数返回元素。

## 31：这里介绍了Python的许多新方面：
- 与函数定义一样，`if`循环或`for`循环也使用缩进来定义其上下文。
- 大多数Python程序员遵循的一个惯例是，将那些应被视为Python代码非公共部分的变量或方法以下划线为前缀，例如，`_geek`或`__name__`。
- 这里，我们检查名为`__name__`的变量，它由Python解释器自动生成，并指示模块评估的上下文。如果模块作为Python脚本运行，`__name__`会自动设置为`__main__`。但如果模块被导入（例如，参见清单2.3），它会被设置为导入模块的名称。这样，就可以向函数添加仅在模块执行时使用，而当该模块的函数被其他模块`imported`时（见下文）不使用的代码。这是测试在同一模块中定义的函数的好方法。

## 32：`numpy`数组的定义。

## 41：从函数`income_and_expenses`作为元组返回的两个元素可以同时赋值给两个不同的Python变量，这里是`(my_income, my_expenses)`。

## 42：虽然有多种方法可以生成格式化字符串，但Python 3.6引入的“f-strings”可能是最优雅的：花括号`{}`表示将要插入的值。冒号后面的可选表达式包含格式化语句：这里`:5.2f`表示“将此数字表示为浮点数，共5位数字，其中2位在小数点后”。⁴ 相应的值随后被传递到f-strings中进行格式化输出。行末的‘\’表示换行。

##### b) 模块

要从命令行执行模块`L2_2_python_module.py`，请输入`python L2_2_python_module.py`。在Windows中，如果扩展名“.py”与Python程序关联，只需双击模块，或在命令行输入`python_module.py`即可。在*WinPython*中，扩展名“.py”与Python函数的关联可以通过*WinPython Control Panel.exe*，通过菜单*Advanced*中的命令*Register Distribution ...*来设置。

要在*IPython*中运行模块，请使用魔术函数`%run`：

```
In [1]: %run L2_2_python_module
Your first transaction was a loss and is dropped.
You have earned 23.00 EUR, and spent 10.00 EUR.
```

请注意，你必须位于定义该函数的目录中，或者必须提供完整的路径名。

如果你想使用在不同模块中定义的函数或变量，你必须导入该模块。这可以通过三种不同的方式完成。对于以下示例，假设另一个模块名为`new_module.py`，我们想要的函数是`new_function`。

- `import new_module`：然后可以通过`new_module.new_function()`访问该函数。
- `from new_module import new_function`：在这种情况下，可以直接调用函数`new_function()`。
- `from new_module import *`：这会将`new_module`中的所有变量和函数导入到当前工作区；同样，函数可以直接用`new_function()`调用。但是，不鼓励使用这种语法！它会使当前工作区变得混乱，并且存在用与导入变量同名的现有变量被覆盖的风险。

如果你多次导入同一个模块，Python会识别该模块已知并跳过后续的导入。

下一个示例向你展示如何将函数从一个模块导入到另一个模块：

```
清单 2.3: python_import.py
1 """ Demonstration of importing a Python module """
2
3 # Import standard packages
4 import numpy as np
5
6 # additional packages: this imports the function from above
7  import L2_2_python_module as py_func
8  
9  # Generate test-data
10 testData = np.arange(-5, 10)
11 
12 # Use a function from the imported module
13 out = py_func.income_and_expenses(testData)
14 
15 # Show some results
16 print(f'You have earned {out[0]:5.2f} EUR, '+\n17       f' and  spent {-out[1]:5.2f} EUR.')
```

⁴ https://pyformat.info/ 包含Python中格式化输出的所有细节。

- **7**：模块`L2_2_python_module`（我们刚刚在上面讨论过）被导入为`py_func`。
- **13**：要访问模块`py_func`中的函数`income_and_expenses`，必须给出模块名和函数名：`py_func.income_and_expenses(...)`。请注意，这里的`out`包含两个返回变量。

### 2.3 交互式编程——IPython/Jupyter

#### 2.3.1 工作流程

开始一个程序的最佳方式是拿一张纸和一支笔，明确写下要实现的算法！这有助于澄清所需的编程步骤，哪些参数必须显式提供，以及哪些参数必须在程序执行期间计算。在大多数情况下，这也是开始开发新程序最有效的方式。

下一步是研究命令语法。在Python中，最好使用IPython/Jupyter来完成。IPython (http://ipython.org/) 提供了一个针对Python交互式计算优化的编程环境，类似于Matlab中的命令行。它具有命令历史记录、交互式数据可视化、命令补全以及许多使快速轻松尝试代码的功能。

一旦各个步骤都能工作，就可以使用IPython命令`%history`来获取使用的命令。可以使用复制/粘贴该历史记录，或者直接将其保存到文件中：

```
%history -f [fname]
```

然后可以切换到集成开发环境（IDE），在我的情况下是Wing，来生成最终的、可工作的程序。

图2.7中的示例显示了生成正弦波程序的初始步骤。给所需参数加下划线有助于我看到哪些参数需要在程序开始时定义。并且明确写出每个步骤，例如图2.7中第4行生成时间向量，澄清了在程序实现中出现的额外参数。这种方法加快了程序的实现，是避免错误的重要第一步。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_42_0.png)

图 2.7 仍然是成功开发新程序的最佳起点！

#### 2.3.2 Jupyter 接口

虽然IPython也可以在终端环境中运行，但其全部功能在*Jupyter*中得以实现。2013年，*IPython Notebook*，一个基于浏览器的Python前端，成为Python社区中分享研究和结果的一种非常流行的方式。2015年，该前端的开发成为了一个独立的项目，称为*Project Jupyter* (https://jupyter.org/)。如今，*Jupyter*不仅可以与Python一起使用，还可以与*Julia*、*R*以及100多种其他编程语言一起使用。Jupyter提供的最重要接口是

- *Qt console*。
- *Jupyter Notebook*。
- *JupyterLab*。

它们可以从终端使用以下命令启动：

```
jupyter <viewer>
```

其中*viewer*是qtconsole、notebook或lab。

##### a) Qt Console

*Qt console*（参见图2.8）是我开始编码的首选方式，特别是用于弄清楚正确的命令语法。它提供关于命令语法的即时反馈，以及对命令、文件名和变量名的良好文本补全。

##### b) Jupyter Notebook

Jupyter Notebook 是一个基于浏览器的界面，特别适合教学、文档编写和协作。它允许你将结构化布局、流行的 LaTeX 格式方程和图像结合起来，并且可以包含生成的图表、视频以及 Python 命令的输出（见图 2.9）。像 plotly (https://plot.ly/) 或 bokeh (https://bokeh.org/) 这样的包正是利用了这种基于浏览器的优势，使得在 Jupyter Notebook 中轻松构建交互式界面成为可能。

本书附带的代码示例也以 Jupyter Notebook 的形式提供，可以从 https://github.com/thomas-haslwanter/statsintro-python-2e 下载。

##### c) JupyterLab

JupyterLab 是 Jupyter Notebook 的后继者。如图 2.10 所示，它扩展了 Notebook 的功能，增加了非常实用的能力，例如文件浏览器、方便访问命令和快捷方式，以及灵活的图像查看器。文件格式与 Notebook 保持相同，两者都保存为 .ipynb 文件。

#### 2.3.3 个性化 IPython/Jupyter

在处理新问题时，我总是从 *Qt console* 开始（见图 2.8）。
在下文中，`<mydir>` 必须替换为你的主目录（即，在 Windows 中运行 `cmd` 或在 Linux 中运行 `terminal` 时打开的目录）。而 `<myname>` 应替换为你的名字或用户 ID。
要在你选择的文件夹中启动 *IPython* 并使用个性化的启动脚本，请按以下步骤操作：

##### a) 在 Windows 中

- 按 Win+R，然后用 `cmd` 启动命令 shell。
- 在新创建的命令 shell 中，输入

  ```
  ipython profile create.
  ```

  （这将创建目录 `<mydir>\.ipython`。）
- 将变量 `IPYTHONDIR` 添加到你的环境变量中（参见第 2.1.2 节），并将其设置为 `<mydir>\.ipython`。此目录包含你的 *IPython* 会话的启动命令。
- 在启动文件夹 `<mydir>\.ipython\profile_default\startup` 中，放置一个文件，例如命名为 `<myname>.py`，其中包含你希望每次启动 *IPython* 时执行的启动命令。我个人的启动文件包含以下几行，用于导入常用包：

  ```python
  import numpy as np
  import matplotlib.pyplot as plt
  import pandas as pd
  from scipy import stats
  ```

- 在 `<mydir>` 中生成一个名为 "ipy.bat" 的文件，内容为

  ```
  jupyter qtconsole
  ```

- 要自定义 `jupyter qtconsole`，请输入 `jupyter notebook -generate-config`。这将在你的 Jupyter 文件夹中创建文件 `jupyter_qtconsole_config.py`。Jupyter 文件夹位于主目录下的子文件夹 `~/.jupyter` 中。在此文件中，你可以找到多个配置 Qt Console 的选项，例如命令之间的间距、使用的编辑器以及程序启动时显示的标题。
  （同样的过程可用于自定义 `jupyter notebook` 和 `jupyter lab`。）

例如，要查看本书附带的所有 *Jupyter Notebooks*，请执行以下操作：

- 按 Win+R，然后用 `cmd` 启动命令 shell。
- 运行命令

  ```
  cd <ipynb-dir>
  jupyter lab
  ```

  其中 `<ipynb-dir>` 是所有 Jupyter Notebooks 存储的目录。
- 同样，如果你愿意，可以将此命令序列放入批处理文件中。

##### b) 在 Linux 中

- 使用命令 `terminal` 启动 Linux 终端。
- 在新创建的命令 shell 中，执行以下命令：

  ```
  ipython
  ```

  （这将生成一个文件夹 `.ipython`。）
- 在子文件夹 `.ipython/profile_default/startup` 中，放置一个文件，例如命名为 `00<myname>.py`，包含以下几行

  ```python
  import numpy as np
  import matplotlib.pyplot as plt
  from scipy import stats
  import pandas as pd
  ```

- 在你的 `.bashrc` 文件（包含 shell 脚本的启动命令）中，输入以下几行

  ```bash
  alias ipy='jupyter qtconsole'
  IPYTHONDIR='~/.ipython'
  ```

- 要查看所有 Jupyter Notebooks，请执行以下操作：
  - 转到 `<mydir>`。
  - 创建文件 `ipynb.sh`，包含以下几行

    ```bash
    #!/bin/bash
    cd <ipynb-dir>
    jupyter lab
    ```

  - 使用 `chmod 755 ipynb.sh` 使文件可执行。

现在，你只需输入 `ipy` 即可启动“你的” *IPython*，输入 `ipynb.sh` 即可启动 *JupyterLab*。

##### c) 在 Mac OS X 中

- 通过手动打开 *Spotlight* 或使用快捷键 CMD + SPACE 并输入 *Terminal* 来搜索“终端”，从而启动 *Terminal*。
- 在 *Terminal* 中，执行 `ipython`，这将在 `<mydir>/.ipython` 下生成一个文件夹。
- 在 *Terminal* 中输入命令 `pwd`。这将列出 `<mydir>`；复制此路径以备后用。
- 现在打开 *Anaconda* 并启动一个编辑器，例如 *spyder-app* 或 *TextEdit*。创建一个文件，包含你编写代码时经常使用的命令行（你随时可以打开并编辑此文件）。对于初学者，你可以创建一个包含以下命令行的文件：

  ```python
  import pandas as pd
  import os
  os.chdir('<mydir>/.ipython/profile_<myname>')
  ```

- 接下来的步骤有些棘手。*Mac OS X* 默认隐藏以 "." 开头的文件夹（可以通过 `cmd-shift-.` 显示它们）。因此，要访问 `.ipython`，请打开 文件 -> 存储为...。现在打开一个 *Finder* 窗口，点击 *前往* 菜单，选择 *前往文件夹*，然后输入 `<mydir>/.ipython/profile_default/startup`。这将打开一个标题为 "startup" 的 *Finder* 窗口。在此文本的左侧，应该有一个蓝色文件夹图标。将该文件夹拖放到编辑器中打开的 *存储为...* 窗口中。IPython 有一个 *README* 文件解释命名约定。在我们的例子中，文件应以 `00-` 开头，因此我们可以将其命名为 `00-<myname>`。
- 打开你的 `.bash_profile`（包含 shell 脚本的启动命令），并输入行 `alias ipy='jupyter qtconsole'`。
- 要查看所有 IPython Notebooks，请执行以下操作：
  - 转到 `<mydir>`。
  - 创建文件 `ipynb.sh`，包含以下几行

    ```bash
    #!/bin/bash
    cd <ipynb_dir>
    jupyter lab
    ```

  - 使用 `chmod 755 ipynb.sh` 使文件可执行。

#### 2.3.4 示例交互式会话

数据分析的一个重要方面是交互式地、可视化地检查数据。我个人对此以及推敲所需命令语法的偏好是，在 *Jupyter Qt console* 中开始数据分析。

在这个例子中，我从命令行使用命令 `jupyter qtconsole` 启动我的 *IPython* 会话。（在 WinPython 下：如果你从 cmd 控制台启动 Jupyter 有问题，请改用 *WinPython Command Prompt*——它不过是一个设置了环境变量的命令终端，以便 Python 可以被轻松找到。）

为了开始使用 Python 和 *IPython*，让我逐步讲解图 2.11 中的 *IPython* 会话：

- *IPython* 首先列出所使用的 *IPython* 和 Python 的版本。
- **In [1]:** 通常将 *numpy* 导入为 `np`，将包含所有绘图命令的 *matplotlib* 模块 *matplotlib.pyplot* 导入为 `plt`。注意，通过按 `CTRL+Enter`，可以执行多行命令。（命令序列将在下一个空行后执行。）
- **In [2]:** 命令 `t = np.arange(0,10,0.1)` 生成一个从 0 到 10、步长为 0.1 的向量。`arange` 是 *numpy* 包中的一个命令。
- **In [3]:** 计算 `omega`。注意，`pi` 的值仅在 *numpy* 中定义，在 Python 中不存在！
- **In [4]:** 由于 `t` 是一个向量，而 `sin` 是 *numpy* 中的一个函数，因此会自动为 `t` 的每个值计算正弦值。
- **In [5]:** “IPython 魔术函数” `pwd` 代表“打印工作目录”，它正是执行此操作。交互式计算中常见的任务，如更改目录（`%cd`）、目录书签（`%bookmark`）以及检查工作区（`%who` 和 `%whos`），都作为“IPython 魔术函数”实现。如果不存在同名的 Python 变量，则可以省略 "%" 符号，如此处所示。
- **In [7]:** 所有绘图命令都在 `plt` 包中。*IPython* 默认在 *Jupyter Qt console* 中生成图表，如图 2.11 所示。生成图形文件也非常简单：这里，我生成了一个分辨率为 200 点每英寸的 PNG 文件 "Sinewave.png"。

我上面提到 *matplotlib* 处理图形输出。在 *Jupyter* 中，你可以使用 `%matplotlib inline` 和 `%matplotlib qt5` 在内联图形和输出到外部图形窗口之间切换（见图 2.12）。（根据你的 Python 版本，你可能需要将 `%matplotlib qt5` 替换为 `%matplotlib` 或 `%matplotlib tk`。）外部图形窗口允许缩放和平移，获取光标位置（这有助于找到异常值），并通过命令 `plt.ginput` 获取交互式输入。*matplotlib* 的绘图命令紧密遵循 Matlab 约定。

#### 2.3.5 将交互式命令转换为 Python 程序

*IPython* 在推敲命令语法和顺序方面非常有帮助。下一步是将这些命令转换为带有注释的 Python 程序，以便从命令行运行。本节介绍一些 Python 约定和语法特性。

对我来说，将 *IPython* 命令转换为脚本的一种有效方法是

- 首先使用命令 `%hist` 或 `%history` 获取命令历史记录。（使用选项 `-f`，你可以直接将历史记录保存为所需的文件名。）
- 将历史记录复制到一个好的集成开发环境（IDE）中：我首选的 IDE 是 *Wing* (http://www.wingware.com/)，因为它提供了一个非常

### 2.3 交互式编程——IPython/Jupyter

![](img/4c660afbaf98aaf539f6092ddd0e7e41_50_0.png)

图 2.12 使用Qt框架的图形输出窗口。这允许你平移（键盘快捷键 p）、缩放（o）、返回主页（h）或切换网格（g）。通过 `plt.ginput()`，还可以用它来获取交互式输入（参见代码清单 2.4）

一个舒适且功能强大的工作环境，集成了代码版本控制、测试工具、帮助窗口等，并配备了一个强大的调试器（图 2.13）。最新版本的 Spyder，一个免费、面向科学的集成开发环境，随 Anaconda 和 WinPython 一起安装，也确实令人印象深刻（spyder4，https://www.spyder-ide.org/）。其他流行且强大的集成开发环境有 PyCharm（https://www.jetbrains.com/pycharm/）和 Visual Studio Code（https://code.visualstudio.com/）。

-   通过添加相关的包信息，将 IPython 魔术命令（如 `%cd`）替换为它们的 Python 等效命令，并添加更多文档，将其转换为一个可工作的 Python 程序。

将图 2.11 中交互式会话的命令转换为程序，我们得到

```
代码清单 2.4: python_script.py
1 """ Python 脚本的简短演示。
2 在内容的简短单行描述之后，
3 头部可以包含更多细节。
4 """
5
6 # 作者：Thomas Haslwanter
7 # 日期：2022年6月
8
9 # 导入标准包
10 import numpy as np
11 import matplotlib.pyplot as plt
12
13 # 生成时间值
14 t = np.arange(0, 10, 0.1)
15
16 # 设置频率，并计算正弦值
17 freq = 0.5
18 omega = 2 * np.pi * freq
19 x = np.sin(omega * t)
20
21 # 绘制数据
22 plt.plot(t,x)
23
24 # 格式化绘图
25 plt.xlabel('Time[sec]')
26 plt.ylabel('Values')
27
28 # 生成一个图形，保存到上一级目录，并通知用户
29 # 关于它
30 out_file = '../Sinewave.jpg'
31 plt.savefig(out_file, dpi=200)
32 print(f'Image has been saved to {out_file}')
33
34 # 在屏幕上显示
35 plt.show()
```

![](img/4c660afbaf98aaf539f6092ddd0e7e41_51_0.png)

图 2.13 Wing https://www.wingware.com 是我最喜欢的开发环境，拥有目前最好的 Python 调试器之一。提示：如果 Python 在 Wing 中不能立即运行，你可能需要转到 Project -> Project Properties 并设置 Custom Python Executable 和/或 Python Path

以下是从 *IPython* 历史记录中进行的修改：

-   命令被放入一个扩展名为 `.py` 的文件中，即所谓的 *Python 模块*。
-   **1–4：** 在 Python 模块前加上一个“多行”头部块是常见的风格，即使头部只有一行。多行注释写在三个引号 `""" <xxx> """` 之间。在描述模块的第一个注释块下方，应该有关于作者和日期的信息。（关于 Python 的优秀风格指南可以在 [https://pep8.org/](https://pep8.org/) 找到。）
-   **6：** 单行注释使用 `#`。
-   **29：** 路径名中的斜杠需要注意：在 Python 中，`"/"` 和 `""` 都是完全有效的路径分隔符。然而，`""` 也用作字符串中的转义字符。要在字符串中按字面意思使用 `""`，字符串必须以 `"r"`（表示“原始字符串”）为前缀，例如 `r'C:\Users\Peter'`，或者可以写成 `'C:\Users\Peter'`。
-   **31：** f-string 在 Python 3.6 中引入。对于更早的版本，相应的语法是 `print('Image has been saved to 0'.format(out_file))`。
-   **34：** 虽然 *IPython* 会自动显示图形输出，但 Python 程序在通过 `plt.show()` 显式请求之前不会显示输出。这样做的目的是优化程序速度，仅在需要时显示图形输出。输出看起来与图 2.12 相同。

### 2.4 Python 的统计包

#### 2.4.1 Seaborn——数据可视化

*Seaborn* ([https://seaborn.pydata.org/](https://seaborn.pydata.org/)) 是一个基于 *matplotlib* 的 Python 可视化库。其主要目标是提供一个简洁、高级的接口，用于绘制既信息丰富又吸引人的统计图形。

例如，以下代码已经可以生成一个漂亮的回归图（图 2.14），包含拟合线和置信区间：

```
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns

x = np.linspace(1, 7, 50)
y = 3 + 2*x + 1.5*np.random.randn(len(x))
df = pd.DataFrame({'xData':x, 'yData':y})
sns.regplot('xData', 'yData', data=df)
plt.show()
```

![](img/4c660afbaf98aaf539f6092ddd0e7e41_53_0.png)

**图 2.14** 来自 *seaborn* 的回归图。主坐标轴显示数据、最佳拟合线以及拟合的置信区间

关于 *seaborn* 绘图能力的更全面概述，请参阅本书 GitHub 存档中关于 *seaborn 绘图* 的 *Jupyter Notebook*。⁵

#### 2.4.2 Pingouin

虽然 *scipy* 的子包 *stats* 提供了低级统计函数，但最近的包 *pingouin* (https://pingouin-stats.org/) 试图提供简单而全面的统计函数。例如，比较对带噪声直线的线性回归拟合：

```
In [1]: import numpy as np
   ...: import pingouin as pg
   ...: from scipy import stats

In [2]: np.random.seed(123)
   ...: x = np.arange(100)
   ...: y = 1.5*x + 50 + 10*np.random.randn(len(x))

In [3]: stats.linregress(x,y)  # 使用 scipy 进行线性拟合
Out[3]: LinregressResult(slope=1.5028351171729766,
        intercept=50.130752434841256,
        rvalue=0.9678058655187531,
        pvalue=1.6044598942663455e-60,
        stderr=0.039481127739603966,
        intercept_stderr=2.2623409659387783)

In [4]: lm = pg.linear_regression(x,y) # 使用 pg 进行线性拟合
    ...: np.round(lm, 2)
Out[4]:
      names   coef    se      T  pval    r2  adj_r2  CI[2.5%]  CI[97.5%]
0  Intercept  50.13  2.26  22.16   0.0  0.94    0.94     45.64      54.62
1         x1   1.50  0.04  38.06   0.0  0.94    0.94      1.42       1.58
```

pingouin 的输出以更清晰、更有用的方式呈现信息。

#### 2.4.3 Statsmodels——统计建模工具

statsmodels 是由 statsmodels 开发团队 (https://www.statsmodels.org/) 为社区贡献的一个 Python 包。它拥有一个非常活跃的用户社区，并且在过去 12 年中极大地提高了 Python 适用于统计数据分析的程度。statsmodels 提供了用于估计许多不同统计模型的类和函数，以及进行统计检验和统计数据探索的函数。每个估计器都有广泛的结果统计列表。

statsmodels 还允许使用基于 Wilkinson 和 Rogers (1973) 引入的符号的流行公式语言来制定模型，S 和 R 也使用这种语言。例如，以下示例将拟合一个假设 x 和 y 之间存在线性关系的模型到给定的数据集：

```
import numpy as np
import pandas as pd
import statsmodels.formula.api as sm

# 生成带噪声的直线，并将数据保存在 pd-DataFrame 中
x = np.arange(100)
y = 0.5*x - 20 + np.random.randn(len(x))
df = pd.DataFrame({'x':x, 'y':y})

# 使用 "formula" 语言拟合线性模型
# 由包 "patsy" 添加
model = sm.ols('y~x', data=df).fit()
print( model.summary() )
```

导致输出（将在第 12 章“统计模型”中详细讨论）：

```
OLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared:                       0.996
Model:                            OLS   Adj. R-squared:                  0.996
Method:                 Least Squares   F-statistic:                 2.309e+04
Date:                Wed, 30 Jun 2021   Prob (F-statistic):           3.81e-118
Time:                        15:41:05   Log-Likelihood:                -135.77
No. Observations:                 100   AIC:                             275.5
Df Residuals:                      98   BIC:                             280.8
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept    -19.9691      0.189   -105.872      0.000     -20.343     -19.595
x              0.5001      0.003    151.943      0.000       0.494       0.507
==============================================================================
Omnibus:                        0.023   Durbin-Watson:                   2.260
Prob(Omnibus):                  0.988   Jarque-Bera (JB):                0.025
Skew:                           0.007   Prob(JB):                        0.988
Kurtosis:                       2.924   Cond. No.                         114.
==============================================================================
```

另一个例子是一个假设“成功”由“智力”和“勤奋”以及两者的交互作用决定的模型。使用 *patsy* 的公式语言，这样的模型可以描述为 `'success ~ intelligence * diligence'`。

每个估计器都有广泛的结果统计列表。所有 *statsmodels* 命令的结果都经过与现有统计软件包的测试，以确保其正确性。功能包括

-   线性回归。
-   广义线性模型。
-   广义估计方程。
-   稳健线性模型。
-   线性混合效应模型。
-   具有离散因变量的回归。
-   方差分析。
-   时间序列分析。
-   生存分析和持续时间分析模型。
-   统计（例如，多重检验和样本量计算）。
-   非参数方法。
-   广义矩方法。
-   经验似然。
-   图形函数。
-   一个数据集包。

⁵ https://github.com/thomas-haslwanter/statsintro-python-2e/blob/master/ipynbs/2_seaborn_plotting.ipynb.

### 2.5 编程技巧

#### 2.5.1 通用编程技巧

- 在开始编程之前，将你需要执行的步骤清晰地列出来，并将其写成注释。步骤列表可能如下所示：

    # 设置参数。
    # 选择输入文件。
    # 读取数据。
    # 分析数据。
    # 显示结果。
    # 将结果保存到输出文件。
    # 向用户显示输出文件的位置。

    这不仅有助于你组织代码，也为程序提供了初步的基本文档。
- 数据分析是一项交互式任务。利用 IPython/Jupyter 提供的强大交互式编程环境，首先在 Qt 控制台或 JupyterLab 中逐步开发你的分析。
- 一旦你完成了（针对单个代码块的）数据分析，使用 `history` 命令获取历史记录，并将其转换为一个函数。思考一下你的输入需要什么，以及输出应该是什么。
- 尽管我是在重复自己，但在实现一个数学算法之前，请先把它写在纸上！这会使实现过程快得多，因为你必须明确地写出你想做什么。
- 利用包文档（numpy、matplotlib 和 scipy）以及 https://stackoverflow.com/ 提供的帮助。（在第一步中，请将你的搜索限制在这些资源范围内：网上有如此多的 Python 参考资料和示例，很容易让人迷失其中！）
- 如果可能，使用一些简单的虚拟数据来测试你的程序。
- 使用清晰的变量名：这使代码更具可读性，并且从长远来看更易于维护。
- 熟悉你的编辑器——你将经常使用它。尤其要熟悉键盘快捷键！
- 学会使用调试器。调试器对于追踪程序中的执行错误非常有用（参见 A.1 节）。就个人而言，我总是使用 IDE 中的调试器，很少使用 Python 内置的调试器 pdb。
- 不要重复代码。如果你必须使用一段代码超过两次，那就写一个函数。Python 的理念在《Python 之禅》中得到了很好的阐述，你可以在 Python 控制台中输入 `import this` 来查看。

#### 2.5.2 Python 技巧

1. 你应该**始终**为你编写的代码添加文档——即使你只是编写一个小程序！我曾惊讶于自己有多少次不得不回头修改那些我以为“再也不需要”的代码。而如果没有注释，我常常很难理解自己的代码。关于 Python 推荐最佳实践的完整概述可以在 https://pep8.org/ 找到。

2. 遵循标准约定：

    - 每个函数都应该在函数定义下方的行中有一个文档字符串（使用三引号 `"""`）。
    - 包应该使用其常用名称导入：

    ```
    import numpy as np
    import matplotlib.pyplot as plt
    import scipy as sp
    import pandas as pd
    import pingouin as pg
    import seaborn as sns
    ```

3. 要获取当前目录，请使用 `os.path.abspath(os.curdir)` 或 `os.path.abspath('.')`。在 Python 模块中，不能使用 `cd`（如在 *IPython* 中那样）来更改目录，而是需要使用命令 `os.chdir(...)`。

4. Python 中的一切都是对象：要了解“obj”，请使用 `type(obj)`（了解数据类型）和 `dir(obj)`（了解对象的方法和属性）。

5. 使用函数来避免代码重复，并理解 `if __name__=='__main__':` 结构（参见第 27 页）。

6. 如果你有许多个人函数位于与当前工作目录不同的目录 `mydir` 中，你可以使用以下命令将该目录添加到你的 `PYTHONPATH` 中：

    ```
    import sys
    sys.path.append('mydir')
    ```

7. 确保你了解基本的 Python 语法，尤其是数据结构。尽可能尝试使用矩阵乘法而不是循环：这使代码更简洁，程序运行更快。

8. 同样地：注意许多命令使用 `axis` 参数，可以作用于行、列或所有数据：

    ```
    In [1]: mat = [[1, 2],
               [3, 4]]

    In [2]: np.max(mat)
    Out[2]: 4

    In [3]: np.max(mat, axis=0)
    Out[3]: array([3, 4])

    In [4]: np.max(mat, axis=1)
    Out[4]: array([2, 4])
    ```

#### 2.5.3 IPython/Jupyter 技巧

1. 在 Jupyter Qt 控制台或 JupyterLab 中使用 IPython，并按照第 2.3.3 节所述自定义你的启动配置：从长远来看，这将为你节省时间！
2. 要获取帮助，例如关于 `plot`，请使用 `help(plot)` 或 `plot?`。使用一个问号会显示帮助信息，使用两个问号（例如 `plot??`）还会显示源代码。此外，查看使用命令 `%quickref` 显示的帮助提示。在 JupyterLab 中，你可以：
    - 使用 `Shift+Tab` 获取当前命令的帮助。
    - 使用 `Ctrl+I` 获取上下文帮助（你可以通过简单地用鼠标点击并拖动标签页标题，将新标签页移动到单独的控制台）。
    - `Ctrl+Shift+C` 会列出所有命令及相应的键盘快捷键。
3. 使用 TAB 补全功能，用于文件和目录名、变量名以及 Python 命令。这可以加快编码速度，并有助于减少输入错误。
4. 要在内联图形和外部图形之间切换，请使用 `%matplotlib inline` 和 `%matplotlib` 或 `%matplotlib qt5`。
5. 你可以使用 `edit <fileName>` 编辑本地目录中的文件，并使用 `%run <fileName>` 在当前工作区中执行 Python 脚本。
6. 命令 `%bookmark` 让你可以快速导航到常用目录。

### 2.6 练习

1. 平移点
    编写一个 Python 脚本，该脚本：
    - 指定两个点，P0 = (0/0) 和 P1 = (2/1)。每个点应表示为一个 Python 列表（`[a, b]`），
    - 将这两个点组合成一个 `np.array`，
    - 通过将第一个坐标加 3，第二个坐标加 1 来平移这些数据，
    - 绘制一条从原始 P0 到原始 P1 的线，并在同一图上绘制一条连接平移后值的线。

    ![](img/4c660afbaf98aaf539f6092ddd0e7e41_59_0.png)

    结果如图 2.15 所示。
    关于数据展示的更多信息将在第 4 章中介绍。

2. 旋转向量
    编写一个 Python 脚本，指定两个点，$P_0 = (0/0)$ 和 $P_1 = (2/1)$。然后编写一个 Python 函数，该函数：
    - 接受一个向量和一个角度作为输入参数，
    - 通过将其与旋转矩阵 $\mathbf{R}$ 相乘，将向量旋转 25 度，
    - 并返回旋转后的向量。

    **提示** 二维旋转矩阵定义为

    ```
    R = np.array([[np.cos(alpha), -np.sin(alpha)],
                  [np.sin(alpha),  np.cos(alpha)]])
    ```

    如果你想尝试一下绘图，你可以尝试：
    - 绘制一条从 $P_0$ 到 $P_1$ 的绿色线，
    - 在此图上叠加一个坐标系，范围从 $-2$ 到 $+2$，
    - 用红色叠加旋转后的线，并增加线宽。（你可以使用 `plot` 参数 `"linewidth="` 来修改线的宽度）。

3. 泰勒级数
    - 编写一个函数，计算正弦和余弦的二阶近似。
    - 编写一个脚本，绘制精确值，并在 $-50$ 度到 $+50$ 度的范围内将其与近似值叠加。（命令 `plt.xlim`）
    - 将生成的图像保存为 PNG 文件。

    **提示** 正弦和余弦的二阶近似由下式给出

    $$\sin(\alpha) \approx \alpha$$
    $$\cos(\alpha) \approx 1 - \frac{\alpha^2}{2}$$

4. pandas 初步
    - 生成一个 `pandas` DataFrame，其中 x 列是时间戳，从 0 到 10 秒，频率为 10 Hz，y 列是数据值，为 1.5 Hz 的正弦波，z 列是相应的余弦值。将 x 列标记为 `time`，y 列标记为 `yvals`，z 列标记为 `zvals`。
    - 显示此 DataFrame 的头部。
    - 从 `yvals` 和 `zvals` 中提取第 10 到 15 行的数据，并将它们写入文件 `out.txt`。
    - 让用户知道数据已写入何处。

    **提示** 关于 pandas 的一个良好、简洁的介绍是 [https://pandas.pydata.org/pandas-docs/stable/user_guide/10min.html](https://pandas.pydata.org/pandas-docs/stable/user_guide/10min.html)

## 第3章
数据输入

本章展示如何将不同类型的数据读入Python。因此，它构成了Python章节与统计数据分析第一章之间的桥梁。可能令人惊讶的是，以正确的格式将数据读入系统并检查错误或缺失的条目，通常是数据分析中最耗时的部分之一。

文本数据输入可能因多种问题而变得复杂，例如数据条目之间使用不同的分隔符（如空格和/或制表符），或文件末尾存在空行。此外，数据可能以不同格式保存，例如 *MS Excel*、HDF5（也包含Matlab格式）或数据库中。本章概述了从何处以及如何开始数据输入。

### 3.1 文本

#### 3.1.1 目视检查

读取简单的ASCII文本听起来是件微不足道的事情。已经开发了许多用于数据输入的Python工具。但无论使用哪种工具，在尝试读取数据之前，你都应该始终检查以下内容：

- 数据是否有页眉和/或页脚？
- 文件末尾是否有空行？
- 第一个数字之前或每行末尾是否有空白字符？（后者更难发现。）
- 数据是用制表符和/或空格分隔的吗？（提示：你应该使用能够可视化制表符、空格和行尾符的文本编辑器。*不要*使用 *MS Excel* 检查文本文件，因为Excel中数字的表示取决于计算机的“区域设置”！）

![](img/4c660afbaf98aaf539f6092ddd0e7e41_62_0.png)

图 3.1 ASCII文件有多种类型。此图显示了尝试读取文本数据时可能出现的一些陷阱

- 是否存在缺失值，且它们是否被一致地标记？
- 每个变量（列）中的数据类型是否一致？

数据读入后，请检查以下内容：

- 第一行的数据是否被正确读取？
- 最后一行的数据是否被正确读取？
- 列数是否正确？

图3.1显示了文本文件中常见的一些可变方面。

#### 3.1.2 读取ASCII数据

我强烈建议你通过在 *Jupyter QtConsole* 或 *Jupyter notebook* 中读取和检查数据来开始数据分析。它允许你更轻松地移动、尝试操作，并快速获得命令执行成功的反馈。当你找到正确的命令语法来读取数据后，可以使用 `%history` 获取命令历史记录，将其复制到你最喜欢的IDE中，并按照上一章的描述将其转换为程序。

虽然 *numpy* 命令 `np.loadtxt` 允许读取简单格式的文本数据，但大多数情况下使用 *pandas* 命令 `pd.read_csv` 更容易，因为它提供了功能更强大的数据输入选项。

典型的工作流程可能包含以下步骤：

- 切换到存储数据的文件夹，
- 列出该文件夹中的文件，
- 选择其中一个文件并读取相应的数据，以及
- 检查数据是否已完全读取且格式正确。

这些步骤可以在 *IPython* 中实现，例如，使用以下命令：

```
In [1]: import pandas as pd
In [2]: cd 'C:\Data\storage'
In [3]: pwd      # 检查是否成功
In [4]: ls       # 列出该目录中的文件
In [5]: in_file = 'data.txt' # 不要硬编码参数
In [6]: df = pd.read_csv(in_file)
In [7]: df.head()   # 检查第一行是否正常
In [8]: df.tail()   # 检查最后一行
```

在“In [6]”之后，我经常需要调整 `pd.read_csv` 的选项以正确读取数据。请务必检查列标题的数量是否等于你预期的列数。可能会发生所有内容都被读入——但全部进入了一个大的单列中！

##### a) 简单文本文件

例如，一个包含以下内容的文件 `data.txt`：

```
1, 1.3, 0.6
2, 2.1, 0.7
3, 4.8, 0.8
4, 3.3, 0.9
```

可以使用以下命令读取并显示：

```
In [9]: data = np.loadtxt('data.txt', delimiter=',')

In [10]: data
Out[10]:
array([[ 1. ,  1.3,  0.6],
       [ 2. ,  2.1,  0.7],
       [ 3. ,  4.8,  0.8],
       [ 4. ,  3.3,  0.9]])
```

其中 `data` 是一个 *numpy* 数组。如果没有 `delimiter=','` 标志，`np.loadtxt` 函数会崩溃。读取这些数据的另一种方式是：

```
In [11]: df = pd.read_csv('data.txt', header=None)

In [12]: df
Out[12]:
   0    1    2
0  1  1.3  0.6
1  2  2.1  0.7
2  3  4.8  0.8
3  4  3.3  0.9
```

其中 `df` 是一个 *pandas* DataFrame。请注意，*pandas* 函数 `pd.read_csv` 已经将第一列识别为整数，而第二列和第三列被正确识别为浮点数。如果没有 `header=None` 标志，第一行的条目会被错误地解释为列标签，如下一步所示：

```
In [13]: df = pd.read_csv('data.txt')  # 警告：
        # 结果不正确！

In [14]: df
Out[14]:
      1    1.3    0.6
0     2    2.1    0.7
1     3    4.8    0.8
2     4    3.3    0.9
```

##### b) 更复杂的文本文件

使用 *pandas* 进行数据输入的优势在处理更复杂的文件时变得明显。例如，取一个包含以下行（包括页脚）的输入文件 `data2.txt`：

```
ID, Weight, Value
1, 1.3, 0.6
2, 2.1, 0.7
3, 4.8, 0.8
4, 3.3, 0.9

Those are dummy values, created by ThH.
May, 2020
```

`pd.read_csv` 的一个输入标志是 `skipfooter`，因此我们可以轻松地读取数据：

```
In [15]: df2 = pd.read_csv('data2.txt',
        skipfooter=3,
        delimiter='[ ,]*')
```

最后一个选项 `delimiter='[ ,]*'` 是一个 *正则表达式*（见下文），指定可以使用 *一个或多个空格和/或逗号* 来分隔条目值。此外，当输入文件包含带有列名的标题行时，可以立即使用相应的列名访问数据，例如：

```
In [16]: df2
Out[16]:
   ID  Weight  Value
0   1     1.3    0.6
1   2     2.1    0.7
2   3     4.8    0.8
3   4     3.3    0.9

In [17]: df2.Value
Out[17]:
0    0.6
1    0.7
2    0.8
3    0.9
Name: Value, dtype: float64
```

提示：`pd.read_csv` 命令的一个常用选项是 `delim_whitespace`。当此参数设置为True时，一个或多个空白字符（空格或制表符）被视为单个分隔符。

#### 3.1.3 正则表达式

处理文本数据通常需要使用简单的 *正则表达式*。正则表达式是查找和/或操作文本字符串的一种非常强大的方式，其语法独立于所使用的编程语言。大多数编程语言都直接支持它们。已经有很多关于它们的书籍，并且可以在网上找到关于正则表达式的良好、简洁的信息，例如，

- https://www.debuggex.com/cheatsheet/regex/python 提供了Python正则表达式的便捷备忘单。
- http://www.regular-expressions.info 对正则表达式进行了全面描述。

两个例子可以演示 *pandas* 如何利用正则表达式：

1. 从文件中读取数据，数据由逗号、分号或空格的组合分隔：

```python
df = pd.read_csv(inFile, sep='[ ;,]*')
```

方括号（"[...]"）表示括号内元素的 *组合*。星号（"*"）表示 *一个或多个* 前面的元素。

2. 从 *pandas* DataFrame 中提取具有特定名称模式的列。在以下示例中，提取所有以 `Vel` 开头的列并合并：

```
In [18]: data = np.round(np.random.randn(100,7), 2)

In [19]: df = pd.DataFrame(data, columns=['Time',
            'PosX', 'PosY', 'PosZ', 'VelX', 'VelY', 'VelZ'])

In [20]: df.head()
Out[20]:
   Time  PosX  PosY  PosZ  VelX  VelY  VelZ
0  0.30 -0.13  1.42  0.45  0.42 -0.64 -0.86
1  0.17  1.36 -0.92 -1.81 -0.45 -1.00 -0.19
2 -3.03 -0.55  1.82  0.28  0.29  0.44  1.89
3 -1.06 -0.94 -0.95  0.77 -0.10 -1.58  1.50
4  0.74 -1.81  1.23  1.82  0.45 -0.16  0.12

In [21]: vel = df.filter(regex='Vel*')

In [22]: vel.head()
```

### 3.2 Excel

在 pandas 中读取 MS Excel 文件有两种方法：函数 `read_excel` 和类 `ExcelFile`。

- `read_excel` 用于读取单个文件，并使用针对整个文件的参数（即，所有工作表的数据格式相同）。
- `ExcelFile` 用于读取单个文件，但可以为每个工作表指定不同的参数（即，不同工作表的数据格式不同）。

选择哪种方法主要取决于代码的可读性和执行速度。
以下命令展示了使用类和函数两种等效方式来读取单个工作表：

```python
# 使用 ExcelFile 类
xls = pd.ExcelFile('path_to_file.xls')
data = xls.parse('Sheet1', index_col=None,
                 na_values=['NA'])

# 使用 read_excel 函数
data = read_excel('path_to_file.xls', 'Sheet1',
                  index_col=None, na_values=['NA'])
```

如果上述方法失败，可以尝试使用 Python 包 `xlrd`。

### 3.3 Matlab

读取 Matlab 文件的最佳方案取决于文件的复杂性。对于仅包含字符串、数字、向量和矩阵的 .mat 文件，最简单的解决方案是使用 `scipy.io.loadmat`。
以下命令从 Matlab 文件 `data.mat` 中读取一个字符串、一个数字、一个向量和一个矩阵变量，并将它们存入一个 Python 字典。

> 以下部分摘自 pandas 文档。

```python
from scipy.io import loadmat

matlab_file = 'data.mat'
data = loadmat(matlab_file, squeeze_me=True)

# 字段名即 Matlab 变量的名称
text = data['my_text']
number = data['float_number']
vector = data['my_vector']
matrix = data['my_matrix']
```

如果 .mat 文件还包含单元格和结构体，但没有更复杂的数据结构（例如，超过 2 维的数组或包含复数的数组，以及稀疏数组），那么 mat4py 包是一个很好的选择。请注意，mat4py 通常不包含在常见的 Python 发行版中，因此需要手动安装（pip install mat4py）。它返回的是简单的 Python 数据类型（具体来说，它将数组作为列表而不是 np.array 返回）。

```python
import mat4py

data = mat4py.loadmat(matlab_file)
array_data = np.array( data['my_matrix'] )

cell = data['my_cell']
```

代码：`ISP_matlab_data.py` 展示了读取 .mat 数据文件的不同方法。

### 3.4 二进制数据：NPZ 格式

如果存储空间和/或带宽有限，或者处理大型数据集，可能需要将数据保存为二进制格式。在这种情况下需要更加小心，因为二进制表示提供了许多不同的选项。两个常见且有用的选项是 numpy 提供的 .npz 文件格式，或所谓的“结构化数组”。如果数据将再次由 Python 程序读取，前者很有用。如果数据需要由其他应用程序进一步处理，则后者更可取。

下面的示例展示了如何将数据保存为 .npz 格式，这是一种以包含的变量命名的文件的压缩归档。该归档未被压缩，其中的每个文件都包含一个 .npz 格式的变量。

```python
In [1]: import numpy as np
In [3]: t = np.arange(0, 10, 0.1) # 生成 np 数组
In [4]: x = np.sin(t)
In [5]: data_dict = {'time': t, 'signal': x} # 字典
In [6]: out_file = 'binary'
# 将字典保存为 '.npz'，然后重新加载 '.npz' 文件
In [7]: np.savez(out_file, **data_dict)
In [8]: new_data = np.load(out_file + '.npz')
# 使用加载的数据
In [9]: plt.plot(new_data['time'], new_data['signal'])
In [10]: new_dict = dict(new_data) # 转换为字典
```

### 3.5 其他格式

**剪贴板** 数据可以直接从系统剪贴板导入，使用 `pd.read_clipboard()`。

**其他文件格式** *pandas* 还支持 SQL 数据库和许多其他格式。访问它们最简单的方法是输入 `pd.read_` + TAB 键，这将显示所有当前可用的读取数据到 *pandas* DataFrame 的选项。

**网络上的压缩归档** Python 也允许直接从网络读取数据，即使它们是压缩的。参见 `ISP_read_zip.py`。

代码：`ISP_read_zip.py` 展示了如何直接从网络上存储在压缩归档中的 *Excel* 文件读取数据。

### 3.6 练习

#### 1. 读取数据

将以下文件中的数据读入你的工作区。（如果文件尚不可用，可以通过运行脚本 `S3_data_gen.py` 生成。）

- data.csv : 逗号分隔的数据文件
- data_tab.txt : 制表符分隔的数据文件
- data_modified.txt : 带表头的制表符分隔的数据文件
- data.xls : Excel 文件
- data.mat : Matlab 文件
- data.raw : 二进制数据文件

#### 2. 修改文本文件：虚数（困难）

文件 `imaginary.txt` 包含复数的实部和虚部，每列都有一个表头。编写一个 Python 脚本来读取这些数据，并为每个数据点添加极坐标表示（半径/角度 [弧度]），输出文件名为 `imaginary_out.txt`。

**提示：** 对于生成的输出文件，使用简单的制表符分隔表头标签和数字。

#### 3. 混合输入

- 文件 `.\data\swim100m.csv` 包含数值和字符串。读取数据，并显示前 5 个和后 5 个数据点。
- MS Excel 文件 `.\data\Table 2.8 Waist loss.xls` 在文件下方包含一些数据。读取数据，并显示后 5 个数据点。
- **困难：** 读取同一个文件，但这次从压缩归档 https://work.thaslwante.at/sapy/GLM.dobson.data.zip 中读取。

#### 4. 二进制数据

文件 `data.raw` 有一个 256 字节的头部，后面是三元组数据 (t, x, y)，以浮点数表示存储。读取这些数据，并绘制 x 和 y 相对于 t 的图。

**代码：** `S3_data_gen.py` 展示了如何以不同格式写入数据，以及如何生成格式化的文本字符串。该脚本还生成了本章练习的输入文件。

## 第 4 章
数据展示

本章介绍了 Python 中绘图的基本概念。它还提供了帮助，将 Python 绘图转换为适合演示的精美图形。不同 2D 和 3D 绘图类型的示例，让我们初步了解绘图包 *matplotlib* 的功能。
我们将从一个粒子沿简单轨迹的运动开始，展示一个沿八字形路径（见图 4.1）运动的粒子的位置和速度随时间的变化。
基于这样一个粒子的位置和速度，下一节将解释在 Python 中生成绘图的基本概念。它还展示了一些有用功能的代码示例，例如在计算机屏幕上定位图形，或查询图形的键盘输入。最后一节描述了如何将 Python 图形导出到一些常见的、基于矢量的图形程序，以便为不同类型的演示格式准备图形。

### 4.1 入门示例

清单 4.1 中的代码生成了图 4.2 中的绘图。

```python
# 清单 4.1: simple_figure.py
""" 基本绘图命令，展示两条曲线的位置和速度 """

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt
from datetime import date

# 生成数据
t = np.arange(0,10,0.1)

x = np.sin(t)        # 位置
y = np.sin(2*t)      # 速度

vx = np.cos(t)
vy = 2*np.cos(2*t)

# 将位置放在上方图，速度放在下方图
# 确保缩放一个图时，另一个也相应调整
fig, axs = plt.subplots(nrows=2, ncols=1,
                        sharex=True)

# 这里修改了一个绘图参数
# 'linewidth=' 和 'lw=' 是等效的
axs[0].plot(t, np.column_stack([x,y]), linewidth=2)
axs[1].plot(t, np.column_stack([vx,vy]), lw=2)

# 添加坐标轴标签
axs[0].set_ylabel('位置 [m]')
axs[1].set_xlabel('时间 [sec]')
axs[1].set_ylabel('速度 [m/s]')

# 设置 x 轴范围（注意，由于 x 轴是共享的，
# 我们只需设置一次！）
axs[0].set_xlim([0, 10])

# 在图形上添加日期
fig.text(0.8, 0.02, date.isoformat(date.today()))

# 图形元素的属性也可以在绘制后更改：
for ax in axs:
    lines = ax.get_lines()
    lines[0].set_linestyle('dashed')

# 为第一个坐标轴添加图例
axs[0].legend(['x', 'y'])

# 保存图形
out_file = 'simple_figure.jpg'
plt.savefig(out_file, dpi=200)

# 始终告知用户计算机上添加或修改了任何文件
print(f'图像已保存到 {out_file}')

plt.show()
```

以下基本规则有助于优化图形：

- 插图应包含尽可能少的元素，但必要时应包含足够多（图 4.2）。
- 始终为坐标轴添加标签，并在标签中包含坐标轴单位！！
- 尽量减少用户需要阅读的内容。例如，
  - 如果两个坐标轴上下排列且具有相同的 x 轴刻度，则仅为下方坐标轴使用 x 轴刻度标签。
  - 如果两个坐标轴具有相同的线型和标签，则只使用一个图例。

### 4.2 Python中的绘图

数据分析的第一步始终应该是对原始数据进行可视化检查。

人类大脑皮层的主要任务是从视网膜的活动模式中提取视觉信息。因此，我们的视觉系统极其擅长在可视化数据集中检测模式。结果是，人们几乎总是能在通过数据的定量分析证明之前，就*看到*发生了什么。可视化数据展示也有助于发现极端数据值，这些值通常是由实验范式执行错误或数据采集错误引起的。

在实践中，数据的展示可能很棘手，因为有太多的选择：图形输出可以作为图片显示在HTML页面上，或在交互式图形窗口中显示；图表可能需要用户关注（所谓的“阻塞图形”），或者可以在几秒钟后自动关闭，等等。因此，本节将重点介绍数据绘图的一般方面；下一节将介绍不同类型的图表，例如直方图、误差线和3D图。

Python核心不包含任何生成图表的工具。此功能由其他包添加。迄今为止，最常用的绘图包是*matplotlib*。如果你使用科学发行版（如*WinPython*或*Anaconda*）安装了Python，它通常已经包含在内。*Matplotlib*旨在模仿Matlab的风格。因此，用户可以以函数式风格（“Matlab风格”）或传统的、面向对象的Python风格（见下文）生成图表。

*Matplotlib* (https://matplotlib.org/) 包含不同的模块和功能：

**matplotlib.pyplot** 这是通常用于生成图表的模块。它提供了对*matplotlib*中绘图库的接口，按照惯例在Python函数和模块中通过 `import matplotlib.pyplot as plt` 导入。

*pyplot* 处理许多小细节，例如为绘图创建图形和坐标轴，以便用户可以专注于数据分析。

**matplotlib.mlab** 包含许多在Matlab中常用的函数，例如 `find` 和 `griddata`。

**后端** *matplotlib* 可以生成多种不同格式的输出，这些格式被称为“后端”：

- 在*Jupyter Notebook*或*Jupyter QtConsole*中，命令 `%matplotlib inline` 将输出定向到当前浏览器窗口。
- 在相同环境中，`%matplotlib qt5` 将输出定向到单独的图形窗口（图2.12）。这允许平移和缩放图表，以及用户使用命令 `plt.ginput` 在图表上交互式选择点。
- 使用 `plt.savefig`，可以轻松将输出定向到外部文件，例如PDF、PNG或JPG格式。

*pylab* 是一个便捷模块，它在一个命名空间中批量导入 `matplotlib.pyplot`（用于绘图）和 `numpy`（用于数学运算和数组操作）。尽管许多示例使用*pylab*，但它已不再推荐使用。

查找*matplotlib*提供的众多图像类型实现的最简单方法是浏览*matplotlib*图库 (https://matplotlib.org/stable/gallery/index.html)，并将相应的Python代码复制到你的程序中。

其他有趣的绘图包和资源包括：

- 此外，*pandas*（基于*matplotlib*构建）提供了许多便捷的方式来可视化DataFrame，因为坐标轴和线条标签已由列名定义。
https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html
- *bokeh* 是一个Python交互式可视化库，旨在面向现代Web浏览器进行展示。*bokeh* 允许创建交互式图表、仪表板和数据应用程序（见图4.4）
(https://docs.bokeh.org/)。

¹ 根据你的Python构建版本，此命令也可能是 `%matplotlib tk`。

图4.4 Bokeh https://bokeh.org 使得生成交互式图形成为可能。此处显示了当前光标下元素的信息。

- 来自 https://plotly.com 的 *Dash* 用于生成基于Web的分析应用程序。

#### 4.2.1 函数式与面向对象方法

Python图表可以以函数式的、类似Matlab的风格生成，也可以以面向对象的、更Python化的方式生成。这些风格都是完全有效的，各有优缺点。唯一的注意事项是避免在自己的代码中混合编码风格。

首先，考虑常用的函数式“pyplot”风格：

```
# 导入所需的包，使用其
# 惯用名称
import matplotlib.pyplot as plt
import numpy as np

# 生成数据
x = np.arange(0, 10, 0.2)
y = np.sin(x)

# 生成图表
plt.plot(x, y)

# 在屏幕上显示图表
plt.show()
```

请注意，所需图形和坐标轴的创建是由*pyplot*自动完成的。

其次，当处理多个图形和坐标轴时，更Python化、面向对象的风格可能更清晰。与上面的示例相比，只有标题为“# 生成图表”的部分发生了变化：

```
# 生成图表
fig = plt.figure()        # 生成图形
ax = fig.add_subplot(111) # 向该图形添加一个坐标轴
ax.plot(x,y)             # 向该坐标轴添加一个图表
```

那么，为什么随着远离纯Matlab风格，需要额外输入这么多呢？对于像这个示例这样非常简单的事情，唯一的优点是学术性的：更冗长的风格更明确，更清楚地表明事物的来源和正在发生的事情。对于更复杂的应用程序，这种明确性和清晰度变得越来越有价值，更丰富、更完整的面向对象接口可能会使程序更容易编写和维护。例如，以下几行代码生成一个包含两个上下排列图表的图形，并清楚地表明哪个图表放入哪个坐标轴：

```
# 导入所需的包
import matplotlib.pyplot as plt
import numpy as np

# 生成数据
x = np.arange(0, 10, 0.2)
y = np.sin(x)
z = np.cos(x)

# 同时生成图形和坐标轴
fig, axs = plt.subplots(nrows=2, ncols=1)

# 在第一个坐标轴上，绘制正弦曲线和y标签
axs[0].plot(x,y)
axs[0].set_ylabel('Sine')

# 在第二个坐标轴上，绘制余弦曲线
axs[1].plot(x,z)
axs[1].set_ylabel('Cosine')

# 显示生成的图表
plt.show()
```

代码：`ISP_getting_started.py`² 提供了Python用于科学数据分析的简短演示。

² <ISP2e> /04_DataDisplay/gettingStarted/ISP_getting_started.py。

#### 4.2.2 交互式图表

Matplotlib提供了与用户交互的不同方式。`ISP_interactive_plots.py` 中的示例可能有助于快速创建用于交互式可视化数据检查的用户界面。它们展示了如何

- 在屏幕上定位图形，
- 在两个图表之间暂停，并在几秒钟后自动继续，
- 在点击或按键后继续，
- 评估键盘输入，以及
- 交互式显示关于单个数据点的信息，帮助查找和评估异常值。

代码：`ISP_interactive_plots.py` 显示了相应的源代码。

### 4.3 保存图形

Matplotlib提供了多种导出图形的选项。通常，区分基于像素的选项（如PNG或TIFF）、基于矢量的选项（如SVG）或压缩格式（如JPEG）。其中三种格式特别有用：

**JPEG**（“联合图像专家组”）是一种压缩格式，推荐用于将要打印或导入其他文档的图形。导出为JPEG时，请注意建议指定相对较高的质量等级，以避免压缩伪影。

**SVG**（“可缩放矢量图形”）在需要在外部应用程序中修改图形时非常有用。SVG是一种矢量图形格式，允许你在外部应用程序中修改数据的不同方面（LineStyle、LineWidth等），如下一节所示。

**PNG**（“便携式网络图形”）是一种压缩的光栅图形格式。它在WWW上常用。

```
out_file = 'my_figure.jpg'

# 指定分辨率为每英寸200点
plt.savefig(out_file, dpi=200)

# 如果你想要/需要更高或更低的质量，请使用
# pil_kwargs = {'quality': 99}
# plt.savefig(out_file, dpi=200, pil_kwargs=
```

### 4.4 为演示准备图表

#### 4.4.1 一般性考虑

Python中的所有元素，因此*图形用户界面（GUI）*的所有元素，都是对象（见图4.3）。因此，图表元素的特性可以在三个阶段被确定或修改：

1.  在创建原始图表元素时，
2.  在创建后通过修改元素的属性。（例如，一条线有`linewidth`、`color`等属性），以及
3.  在外部图形程序中。

我强烈建议只在Python中进行基本的图表调整。然后将图表保存为SVG格式，这样你就可以在外部矢量图形程序（见下文）中修改各个元素以及所有细节，如线宽、线色和文本大小。像文本大小这样的属性可能会根据图表的使用方式而变化，通常在图形程序中修改这些属性要容易得多，而不必返回并重新执行图表的计算。（这需要数据分析程序仍然可用，输入数据仍然存在，并且它们也位于正确的位置，……）

##### 常用矢量图形程序

**Adobe Illustrator** 我曾经是Adobe的粉丝。但自从Adobe取消了购买软件的选项，只提供软件订阅后，我就不再使用它了。
**Affinity Designer** 新兴之秀，价格实惠，并且获得了非常好的评价。
**CorelDraw** 商业软件，比Illustrator便宜，但比Inkscape（我个人最喜欢的）更强大。
**Inkscape** 一款开源、免费的矢量绘图程序。

虽然具体步骤可能因所用程序而略有不同，但整体流程应该几乎相同：

1.  在Python中创建的SVG文件必须导入到矢量图形程序中。
2.  所有元素必须取消分组。（注意，组内可能还有其他分组元素！）
3.  现在可以修改各个元素。
4.  为了清晰起见，通常使用图层来区分图表的不同元素（线条、标签和注释）是很有用的。

#### 4.4.2 修改SVG图表

##### a) CorelDraw

以下描述了使用CorelDraw修改从sine.svg（一个用matplotlib生成的简单正弦波）获得的图表的工作流程：

-   文件 | 导入 → 选择sine.svg（图4.5，左）。
-   指定要插入图表的区域，可以通过单击，或单击并拖动来完成。
-   对象 | 组合 | 取消组合所有对象。
-   选择并删除背景。（这可能需要执行两次，因为可能有两个背景层。）注意背景通常是白色的，只有在线框视图中才可见（图4.5，中）。
-   选择线条。
-   更改元素的线条颜色（通过右键单击所需颜色）和填充颜色（左键单击）。（可以通过单击颜色 ⊠ 来选择“无颜色”。）
-   调整线宽和线型。

对于调整文本元素和标签，我通常通过添加额外的“图层”，并将所有文本（轴标签、线条标签等）移动到该图层来操作。这样我就可以“锁定”图表，并调整标签而无需担心曲线（图4.6）。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_79_0.png)

图4.5 左：原始SVG图表。中：导入到CorelDraw中的图表的线框视图。注意图表周围的背景框，在标准视图中不可见！。右：修改了线型、背景和刻度标签的图表，并导出为JPEG文件

![](img/4c660afbaf98aaf539f6092ddd0e7e41_80_0.png)

图4.6 CorelDraw中对象管理器的截图。右上角的黑色箭头允许你生成一个新图层

-   打开对象管理器（窗口 | 泊坞窗 | 对象管理器）。
-   单击右上角的黑色箭头/三角形，或对象管理器左下角的“新建图层”符号，添加一个新图层。
-   将原始图层命名为“图表”，新图层命名为“标签”。
-   选择所有文本元素，并将它们从“图表”移动/拖动到“标签”。
-   锁定“图表”。
-   选择“标签”，并进行所有所需的文本调整。

##### b) Affinity Designer

Affinity Designer的工作流程类似：

-   文件 | 置入 → 选择sine.svg。
-   指定要插入图表的区域。
-   双击图表。
-   图层 | 取消组合所有。
-   选择并删除背景。（这可能需要执行两次，因为可能有两个背景层。）注意背景通常是白色的，只有在“线框”视图中才可见（图4.5，中）。
-   使用节点工具选择线条。
-   使用快捷键X在填充颜色和线条颜色之间切换。将填充设置为空（通过单击颜色 ⊠），并将颜色设置为你想要的颜色。
-   调整线宽和线型。

以及在单独的图层中处理所有文本：

-   在图层面板中，选择添加图层。
-   将原始图层命名为“图表”，新图层命名为“标签”。
-   使用移动工具选择所有文本元素，使用CTRL+G将它们组合，并在图层面板中将该组命名为“文本”。
-   将此组从“图表”移动/拖动到“标签”。
-   锁定“图表”。
-   选择“标签”，并进行所有所需的文本调整。

##### c) Inkscape

在Inkscape中，流程也与其他程序类似。它是免费和开源的，并且能完成工作。但它肯定不如商业程序直观和方便。

-   文件 | 导入 → 选择sine.svg。
-   使用选择和移动工具选择图表，右键单击并取消组合。
-   选择所需的线条，然后按Ctrl+Shift+F调整填充和描边属性。
-   按Ctrl+Shift+L进入图层，为文本添加一个新图层，并将其放置在图层1之上。
-   要将现有标签从图层1移动到文本图层，请将所有标签组合在一起，选择它们，然后按Shift+PageUp。

### 4.5 统计数据集的显示

下面简要列出了用于显示统计数据的最重要的matplotlib图形命令。图4.17展示了这些不同的数据表示方式之间的相互关系。

#### 4.5.1 单变量数据的绘图

以下示例都具有相同的格式。只有“绘图命令”行会变化。

```python
# Import standard packages
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import scipy.stats as stats
import seaborn as sns

# Generate the data
x = np.random.randn(500)

# Plot-command start -----------------------
plt.plot(x, '.')
# Plot-command end -------------------------

# Show plot
plt.show()
```

![](img/4c660afbaf98aaf539f6092ddd0e7e41_82_0.png)

图4.7 散点图（来自代码量化库（“CQ”）show_plots.py）

##### a) 散点图

这是表示“单变量”数据（即具有单个变量的数据）最简单的方法：只需绘制每个单独的数据点（图4.7）。对应的绘图命令是

```python
plt.plot(x, '.')
```

或

```python
plt.scatter(np.arange(len(x)), x)
```

生成散点图时需要考虑的事项：

-   如果数据不是序列的一部分（例如，作为时间函数的数据），请*不要*用线连接数据点。
-   如果数据点很少，使用'o'或'*'代替'.'作为绘图符号，在美学上可能更令人愉悦，从而产生更大的点尺寸。

注意：在x轴上只有少量离散值的情况下（例如，*Group1*、*Group2*、*Group3*），稍微分散重叠的数据点（也称为“添加抖动”）可能有助于显示每个数据点。示例可在 http://stanford.edu/~mwaskom/software/seaborn/generated/seaborn.stripplot.html 找到。

##### b) 直方图

直方图提供了数据分布的良好初步概览（图4.8）。箱宽是任意的，直方图的平滑度取决于所选的箱宽。直方图可以表示为*频率直方图*，只需计算每个箱中的样本数量。通过使用命令`plt.histogram`的`density=True`选项，直方图可以被“归一化”，这对应于将频率计数除以总样本数和

##### c) 核密度估计（KDE）图

直方图存在不连续的缺点，且其形状严重依赖于所选的箱宽。为了获得平滑的*概率密度*，即提供每个点处随机变量值接近该点的相对可能性的曲线，可以使用*核密度估计*（KDE）技术。其中，通常使用正态分布作为核函数。该核函数的宽度决定了平滑程度。为了理解其工作原理，我们使用以下六个数据点来比较直方图和核密度估计量的构建：

```
x = [-2.1, -1.3, -0.4, 1.9, 5.1, 6.2].
```

对于直方图，首先将水平轴划分为覆盖数据范围的子区间或箱。在图4.9（左）中，我们有6个宽度为2的箱。每当一个数据点落在该区间内，我们就放置一个高度为1/12 = 1/(6 * 2)的方框。如果多个数据点落在同一个箱内，我们就将这些方框堆叠起来。

对于核密度估计，我们在每个数据点 $x_i$ 上放置一个方差为2.25的正态核（如图4.9右图中的红色虚线所示）。将这些核相加即得到核密度估计（蓝色实线）。核密度估计的平滑性显而易见。与直方图的离散性相比，对于连续随机变量，核密度估计能更快地收敛到真实的潜在密度。

```
python
sns.kdeplot(x)
```

核的带宽是决定我们平滑每个事件贡献程度的参数。为了说明其效果，我们从标准正态分布中取一个模拟随机样本，如图4.10左图中水平轴上的蓝色尖峰所示（*地毯图*）。（*地毯图*是一种每个数据条目都由一个小垂直刻度可视化的图。）右图显示了真实密度（蓝色，均值为0、方差为1的正态密度）。相比之下，灰色曲线欠平滑，因为它包含了使用过小带宽 $h = 0.1$ 产生的过多虚假数据伪影。绿色虚线曲线过平滑，因为使用带宽 $h = 1$ 掩盖了大部分潜在结构。带宽为 $h = 0.42$ 的红色曲线被认为是最佳平滑的，因为其密度估计接近真实密度。

可以证明，在某些条件下，$h$ 的最优选择为

$$h = \left( \frac{4\hat{\sigma}^5}{3n} \right)^{\frac{1}{5}} \approx 1.06\hat{\sigma}n^{-1/5},$$

其中 $\hat{\sigma}$ 是样本的标准差（“Silverman经验法则”）。

**图4.10** *左*：来自标准正态分布的100个点随机样本的地毯图、直方图和核密度估计（KDE）。*右*：真实密度分布（蓝色），以及不同带宽的KDE。灰色虚线：h = 0.1的KDE；红色：h = 0.42的KDE；绿色虚线：h = 1.0的KDE

##### d) 累积频率

*累积频率*给出低于给定值的数据点数量。将此数量除以总点数，即得到低于该值的数据点百分比，通常称为*累积分布函数*（*CDF*，图4.11）。该曲线对于统计分析非常有用，例如，当我们想知道包含所有值95%的数据范围时。累积频率也可用于比较两个或多个不同个体组的值分布。

**图4.11** 正态分布的经验累积分布函数

累积频率由`scipy.stats`包中的`cumfreq`命令提供。由于该命令返回*累积频率*、*下限*和*箱宽*，因此可以用以下代码绘制相应的CDF：

```
python
n_bins = 25    # 图表的箱数

res = stats.cumfreq(x, numbins=n_bins)
lower_lim = res.lowerlimit
upper_lim = res.lowerlimit + n_bins*res.binsize
values = np.linspace(lower_lim, upper_lim, n_bins)
cdf = res.cumcount / len(x)

plt.plot(values, cdf)
plt.xlabel('Values')
plt.ylabel('CDF')
plt.title('Cumulative Distribution Function')
```

##### e) 误差线

误差线是显示测量值比较时的平均值和变异性的常用方法（图4.12）。请注意，必须明确说明误差线对应于数据的*标准差*还是*标准误*。*标准误*（见第6.1.2节）使得辨别组间统计差异变得容易：当两组的标准误误差线重叠时，可以确定两组均值之间的差异在统计上不显著（*p* > 0.05）。然而，反之则不一定成立！

以下命令还展示了如何用字符串替换x轴上的刻度标签：

```
python
weight = {'USA':89, 'Austria':74}
sd_male = 12
plt.errorbar([1,2], weight.values(),
             yerr=sd_male * np.r_[1,1],
             capsize=5, lw=0,
             elinewidth=2, marker='o')
plt.xlim([0.5, 2.5])
plt.xticks([1,2], weight.keys())
plt.ylabel('Weight [kg]')
plt.title('Adult male, mean +/- sd')
```

##### f) 箱线图

箱线图在科学出版物中经常用于表示两个或多个组中的值（图4.13）。箱体的底部和顶部分别表示*下四分位数*（即大于25%数据的值）和*上四分位数*（即大于75%数据的值），因此箱体的高度也称为*四分位距（IQR）*。箱内的线表示中位数（大于50%数据的值）。换句话说，箱体包含50%的数据样本。须线通常对应于箱体外1.5 * IQR范围内的最极端值。根据定义，具有更极端值的样本是离群值。请注意，离群值通常对统计分析有重要贡献，应单独检查其正确性；默认情况下，它们必须包含在数据分析中！

```
plt.boxplot(x, sym='*')
```

使用*pandas* DataFrame和*seaborn*命令`sns.boxplot`，可以轻松地使用箱线图比较多个组（图4.14）。

##### g) 分组条形图

对于某些应用，*pandas*的绘图功能可以方便地生成有用的图表，例如分组条形图（图4.15）。这里，我使用了统计可视化包seaborn的颜色映射，通常导入为`sns`。除了许多统计可视化功能外，seaborn还提供了一些实用的颜色映射（https://seaborn.pydata.org/tutorial/color_palettes.html）。

```
df = pd.DataFrame(np.random.rand(10, 4),
                  columns=['a', 'b', 'c', 'd'])
df.plot(kind='bar', grid=False,
        color=sns.color_palette('muted')) # 护眼配色
```

##### h) 饼图

饼图可以通过多种不同的选项生成（图4.16）。

```
import seaborn as sns
import matplotlib.pyplot as plt

txtLabels = 'Cats', 'Dogs', 'Frogs', 'Others'
```

## 4 数据展示

图 4.16 “有时，会下倾盆大雨”（来自 CQ ISP_showPlots.py）

![](img/4c660afbaf98aaf539f6092ddd0e7e41_89_0.png)

```python
fractions = [45, 30, 15, 10]
offsets = (0, 0.05, 0, 0)

plt.pie(fractions, explode=offsets, labels=txtLabels, autopct='%1.1f%%', shadow=True, startangle=90, colors=sns.color_palette('muted'))
plt.axis('equal')
```

i) 程序：数据展示

![Python logo](image) 代码：ISP_show_plots.py⁴ 包含生成本节图表的 Python 代码。

j) 重要单变量图表总结

图 4.17 总结了单变量数据的一些重要表示形式之间的关系。右侧方程式的详细解释将在后续章节中描述。

#### 4.5.2 多变量数据的图表

简洁性和信息密度之间总是需要权衡。应注意保持那些将更多信息放入单个图表中的图表对读者来说是易于理解的。

a) 散点图

二维数据（“双变量数据”）的散点图可以通过符号大小添加额外信息（图 4.18）。这种类型的图表仍然非常直观易懂。

⁴ <ISP2e> /code_quantlets/04_DataDisplay/ISP_showPlots.py.

## 4.5 统计数据集的展示

![](img/4c660afbaf98aaf539f6092ddd0e7e41_90_0.png)

![](img/4c660afbaf98aaf539f6092ddd0e7e41_90_1.png)

![](img/4c660afbaf98aaf539f6092ddd0e7e41_90_2.png)

![](img/4c660afbaf98aaf539f6092ddd0e7e41_90_3.png)

图 4.17 重要统计图表之间的关系总结。**A** 对于*概率直方图*（左侧 y 轴），每个条形的面积对应于在相应值范围内找到样本的概率。这里，条形的宽度为 Δx = 2.5，因此在 35 到 37.5 之间找到一个值的概率（右侧第二个条形，黑色箭头，P = 0.02）为 0.02 * 2.5 = 0.05 ≡ 5%。这里，N=100，因此在该范围内找到了 5 个对象（频率直方图，右侧 y 轴）。**B** *核密度估计 (KDE)* 提供了概率直方图的平滑版本。相应的曲线是*概率密度函数 (PDF)*。在 *a* 和 *b* 之间找到一个值的概率由该范围内 PDF 下的面积给出，此处用橙色表示。由于任何测量都必须有*某个*值，因此 PDF 必须具有 ∫_{-∞}^∞ PDF(x)dx = 1 的性质。**C** *x* 的*累积分布函数 (CDF)* 给出了获得值小于 *x* = 30 的样本的概率，对应于 PDF 在该值之前的面积。*生存函数 (SF)* 只是互补概率：SF(x) = 1 - CDF(x)。**D** *分位数点函数 (PPF)* 是 CDF 的逆函数 (PPF = CDF⁻¹)。在此示例中，青色箭头表示为了获得 PDF 下 60% 的面积，必须包含所有值高达 30 的样本。

图 4.18 带有缩放数据点的散点图（来自 CQ ISP_showPlots.py）

![](img/4c660afbaf98aaf539f6092ddd0e7e41_91_0.png)

为了使图表可重现，我使用命令 np.random.seed 为随机数的生成指定了一个“种子”：

```python
np.random.seed(12)
data = np.random.rand(50, 3)
plt.scatter(data[:,0], data[:,1], s=data[:,2]*300)
```

b) 3D 图表

三维或更多维度的数据有时被称为“多变量数据”。对于 3D 图表，matplotlib 要求导入单独的模块，并显式声明 3D 图表的坐标轴（图 4.19）。

注意：应谨慎使用 3D 图表，因为通常几乎不可能从 3D 图表中估计定量关系。

一旦正确定义了 3D 图表坐标轴，绘图就很简单了。以下是两个示例：

```python
# 清单 4.2: plots3D.py
""" 3D 图表演示 """

# 本示例中图表特定的导入
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import cm
from mpl_toolkits.mplot3d.axes3d import get_test_data

# 宽度是高度的两倍。
fig = plt.figure(figsize=plt.figaspect(0.5))

#---- 第一个子图
# 注意，对于 3D 图表，
# 需要声明 "projection='3d'"！
ax = fig.add_subplot(1, 2, 1, projection='3d')
```

![](img/4c660afbaf98aaf539f6092ddd0e7e41_92_0.png)

图 4.19 两种类型的 3D 图表。**左** 曲面图。**右** 线框图（来自 CQ ISP_showPlots.py）

```python
# 生成网格
X = np.arange(-5, 5, 0.1)
Y = np.arange(-5, 5, 0.1)
X, Y = np.meshgrid(X, Y)

# 生成曲面数据
R = np.sqrt(X**2 + Y**2)
Z = np.sin(R)

# 绘制曲面
surf = ax.plot_surface(X, Y, Z, rstride=1,
    cstride=1, cmap=cm.GnBu, linewidth=0,
    antialiased=False)
ax.set_zlim3d(-1.01, 1.01)

fig.colorbar(surf, shrink=0.5, aspect=10)

#---- 第二个子图
ax = fig.add_subplot(1, 2, 2, projection='3d')
X, Y, Z = get_test_data(0.05)
ax.plot_wireframe(X, Y, Z, rstride=10, cstride=10)

outfile = '3dGraph.jpg'
plt.savefig(outfile, dpi=200)
print(f'Image saved to {outfile}')
plt.show()
```

### 4.6 练习

#### 1. 绘制数据

从命令行创建两个周期的带噪声正弦波，具有以下属性：
振幅 = 1，频率 = 0.3 Hz，采样率 = 100 Hz。
向这些数据添加标准差为 0.5 的高斯随机噪声。

- 绘制数据，标记 x 轴和 y 轴，并为图表添加标题。
- 当此操作成功后，获取你的命令历史记录，清理它，并创建一个 Python 函数，该函数
  - 接受周期数和频率作为输入。
  - 如上所述设置其余参数。
  - 显示生成的图表。
- 在函数中定义振幅之后的某个位置设置断点，并使用调试器检查该点的工作区变量。将振幅修改为 2 并继续执行函数。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_93_0.png)

![](img/4c660afbaf98aaf539f6092ddd0e7e41_93_1.png)

图 4.20 左 原始 matplotlib 图表，带注释。中 SVG 图表，在矢量图形程序中修改。右 与左图相同，但使用了 plt.xkcd()

#### 2. 修改图表

从以下开始：

- 绘制一个正弦波，并
- 在 y=0.8 处添加一条水平线。
- 然后找到 *matplotlib* 命令来注释图表上的一个点，并注释水平线与正弦曲线的交点（图 4.20，左）。

这将给你原始的 *matplotlib* 图表（见左侧面板）。然后：

- 将图表保存为 SVG 格式。使用矢量图形程序，修改图表的线条属性，并修改注释的文本（图 4.20，中）。
- 使图表看起来像手绘草图，如图 4.20 右侧面板所示。查看 *matplotlib* 文档中提供该功能的命令 `plt.xkcd()`。

## 第二部分
分布与假设检验

本书的这一部分将重点从 Python 转移到统计学。
本部分的第一章旨在定义统计基础，如*总体*和*样本*的概念、数据类型和*概率分布*。它还包括*研究设计*的简要概述。大多数初级研究人员严重低估了统计研究的设计：有缺陷的研究设计会产生垃圾数据，而最好的分析也无法补救这些问题（“垃圾进–垃圾出”）。然而，如果研究设计良好，但分析有误，则可以通过新的分析来解决这种情况，这通常比完全重新进行研究花费的时间少得多。
下一章展示如何表征分布的位置和变异性，然后使用正态分布来描述所有分布函数共有的最重要的 Python 方法。之后，介绍了最重要的离散和连续分布。
本部分的第三章首先描述了统计数据分析中的典型工作流程。然后解释了*假设检验*的概念，以及不同类型的错误，以及*敏感性*和*特异性*等常见概念。
其余章节解释了最重要的假设检验，包括连续变量和分类变量。有一章专门介绍生存分析（这也包括材料故障和机器故障的统计表征），因为这个问题需要与这里介绍的其他假设检验有些不同的方法。这些章节中的每一章还包括每个所介绍检验的可运行 Python 示例代码（包括所需的数据）。这应该使得为不同数据集实现这些检验变得容易。

## 第5章
基本统计概念

本章简要介绍数据分析所依据的主要概念。它定义了离散和连续概率分布，然后概述了各种类型的研究设计。

### 5.1 总体与样本

在数据分析中，我们通常使用从少数选定的*样本*中获得的数据，来推断这些样本所来自的*总体*。正确的*研究设计*应确保样本数据能够代表其来源的总体。

由于表征总体的参数是未知的，我们必须使用样本来获得这些参数的估计值（见图5.1）。

**总体**包括一组数据中的所有元素。
**样本**由来自总体的一个或多个观测值组成。

可以从同一个总体中抽取多个样本。
在估计*总体*的*参数*（例如，欧洲男性体重的期望值）时，我们通常无法测量所有个体。我们必须将自己限制在调查从该组中抽取的（希望具有代表性的）*样本*。基于*样本统计量*，即根据样本数据计算出的相应值，我们使用*统计推断*来得出关于总体中相应参数的结论。

**参数** 描述总体的分布特征，例如正态分布的均值或标准差。通常用希腊字母表示。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_97_0.png)

**统计量** 代表随机样本属性的数值。统计量的例子有

- 样本数据的平均值。
- 样本数据的范围。
- 数据与样本均值的偏差。

**（经验）抽样分布** 基于随机样本的给定统计量的概率分布。

**统计推断** 使你能够根据从该总体中具有代表性的样本计算出的统计量，对总体参数进行有根据的猜测。

表5.1给出了参数和统计量的例子。总体参数通常用希腊字母表示，而样本统计量通常使用标准字母。

表5.1 样本统计量与总体参数的比较

| | 样本统计量 | 总体参数 |
|---|---|---|
| 均值 | $\bar{x}$ | $\mu$ |
| 标准差 | sd | $\sigma$ |

### 5.2 数据类型

选择合适的统计程序取决于数据类型。数据可以是*分类*的或*数值*的。如果变量是数值型的，我们就会采用某种特定的统计策略。相反，如果变量代表定性分类，那么我们则遵循另一条路径。

#### 5.2.1 分类数据

**a) 布尔型**
*布尔数据*是只能有两个可能值的数据。例如，

- 0/1
- 是/否
- 吸烟者/非吸烟者
- 真/假

**b) 名义型**
许多分类需要两个以上的类别。这类数据称为*名义数据*。一个例子是*已婚/单身/离异*。

**c) 有序型**
与名义数据相反，*有序数据*，有时也称为*等级数据*，是有序的并具有逻辑顺序，例如，*极少/少/一些/多/极多*。

#### 5.2.2 数值数据

**a) 连续数值数据**
只要可能，最好以连续格式记录数据。当然，只保留有限的小数位数是可行的。例如，以超过1毫米的精度记录身高是没有意义的，因为由于椎间盘的压缩，早晨和晚上的身高之间存在更大的变化。

**b) 离散数值数据**
一些数值数据只能取整数值。这些数据称为*离散数值数据*。例如，*子女数量：0 1 2 3 4 5 ...*

#### 5.2.3 单变量、双变量或多变量数据

我们区分*单变量*、*双变量*和*多变量*数据。*单变量数据*是只有一个变量的数据，例如，一个人的身高。*双变量数据*有两个参数，例如，平面上的*x/y*位置，或收入与年龄的关系。*多变量数据*有三个或更多变量，例如，粒子在空间中的位置。

### 5.3 概率分布

#### 5.3.1 定义

##### a) 随机变量与随机变体

*随机变量* *X* 是一个依赖于随机事件的量。例如，它可以是掷骰子的值，可以是1到6之间的任何数字。*随机变体*是随机变量的一个特定结果或“实现”。例如，当你掷三次骰子得到值[1, 3, 4]时，这些值就是三个随机变体。

##### b) 概率分布

描述总体和样本中数据随机性的数学工具是*概率分布*。对于离散分布，使用所谓的*概率质量函数*（*PMF*）（见图5.2）；对于连续分布，则使用*概率密度函数*（*PDF*）（见图5.3）¹。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_99_0.png)

> ¹ 在*Mathematica*中，离散分布的分布函数也称为PDF。

图5.3 设p(x)是随机变量X的概率密度函数（PDF）。p(x)在a和b之间的积分表示在该范围内找到X值的概率

![](img/4c660afbaf98aaf539f6092ddd0e7e41_100_0.png)

#### 5.3.2 离散分布

离散概率分布的一个简单例子是掷骰子游戏：对于每个数字i = 1, ..., 6，掷骰子时显示数字i的面朝上的概率Pi是（图5.2）

$$P_i = \frac{1}{6}, \quad i = 1...6. \tag{5.1}$$

所有这些概率{Pi}的集合构成了掷骰子的概率分布。

注意，Pi的最小可能值是0。并且由于每次掷骰子时总有一个面朝上，我们有

$$\sum_{i=1}^{6} P_i = 1. \tag{5.2}$$

推广一下，我们可以说离散概率分布具有以下性质的{Pi}：

- $0 \leq P_i \leq 1 \forall i \in \mathbb{Z}$（即对所有整数）。
- $\sum_i P_i = 1$。

对于给定的离散分布，Pi称为该分布的概率质量函数（PMF）。

#### 5.3.3 连续分布

许多测量的结果并不局限于离散的整数值。例如，一个人的体重可以是任何正数。在这种情况下，描述*概率分布*的曲线，即每个值的概率，是一个（分段）连续函数$p(x)$，即*概率密度函数（PDF）*。

连续随机变量的PDF或*密度*是一个函数，它描述随机变量$X$取接近$x$的值的相对概率。

PDF $p(x)$具有以下性质（图5.3）$^2$：

- $p(x) \geq 0 \forall x \in \mathbb{R}$。
- 值在$a$和$b$之间出现的概率是
  $$p(a < x < b) = \int_{a}^{b} p(x)dx.$$
- $\int_{-\infty}^{\infty} p(x)dx = 1$。

#### 5.3.4 期望值与方差

##### 5.3.4.1 期望值

PDF允许我们计算连续分布$X$的*期望值* $\mathrm{E}[X]$或*一阶矩*：

$$E[X] = \int_{-\infty}^{\infty} x \cdot p(x) \, \mathrm{d}x. \qquad (5.3)$$

期望值通常用$\mu$表示。由于表征随机变量的参数有时会冠以“总体”属性，因此该值也称为*总体均值*。

对于离散分布，对$x$的积分被替换为对所有可能值的求和，乘以各自的概率：

$$E[X] = \sum_{i} x_{i} P_{i}, \qquad (5.4)$$

其中$x_{i}$代表随机变量可能具有的所有可能值。期望值仅取决于概率分布。

图5.1展示了样本统计量如何与相应的总体参数相关联。我们样本的*样本均值* $\bar{x}$是样本的观测平均值。如果实验设计正确，随着越来越多的数据被纳入样本，样本均值的预期不确定性应该会降低。

##### 5.3.4.2 方差

随机变量 $X$ 的变异性由其*方差*来表征，有时也称为*二阶中心矩*：

$$Var(X) = E[(X - E[X])^2] = E[X^2] - (E[X])^2 \quad (5.5)$$

这个*总体方差*也仅取决于 $X$ 的分布，通常用 $\sigma^2$ 表示，其中 $\sigma$ 是相应的*总体标准差*。

当我们计算*样本方差*时，通常不知道 $E[X] = \mu$ 的真实值。我们能做的最好的事情是用数据集的平均值 $\bar{x}$ 来代替 $\mu$，从而最小化均方误差。可以证明，期望样本方差 $\tilde{s}$，也称为*有偏样本方差*，略低于但系统性地低于总体方差：

$$E[\tilde{s}^2] = \frac{n-1}{n} \sigma^2, \quad (5.6)$$

其中 $n$ 是样本量。考虑到 $\frac{n-1}{n}$ 这个因子，总体方差的最佳估计是*（无偏）样本方差*，记为 $s^2$：

$$s^2 = \frac{n}{n-1} \tilde{s}^2 = \frac{\sum_i (x_i - \bar{x})^2}{n-1} \quad (5.7)$$

这个（无偏）样本方差，通常简称为*样本方差*，是你处理数据时常用的。

##### 5.3.4.3 标准差

*标准差*是方差的平方根，其优点是与 $X$ 具有相同的量纲。*样本标准差*是样本方差的平方根：

$$s = \sqrt{\frac{\sum_i (x_i - \bar{x})^2}{n-1}} \quad (5.8)$$

如表 5.1 所示，在统计学中，通常用 $\sigma$ 表示总体标准差，用 $s$ 表示样本标准差。为了提高清晰度，在本书的代码片段中，样本标准差将用 `sd` 或 `std` 表示。

### 5.4 自由度

自由度（DOF）的概念在力学中似乎非常清晰，但在统计应用中可能更难掌握。

在力学中，在平面上运动的粒子有“2个自由度”：在每个时间点，两个参数（x/y坐标）定义了粒子的位置。如果粒子在空间中运动，它有“3个自由度”：x/y/z坐标。

在统计学中，一组 $n$ 个值有 $n$ 个自由度。如果我们从每个值中减去样本均值，那么剩余的数据只有 $n-1$ 个自由度。（当 $n = 2$ 时最清楚：如果我们知道均值和 $sample_1$ 的值，那么我们可以通过 $val_2 = 2 * mean - val_1$ 计算出 $sample_2$ 的值。）

当我们有多个组时，情况会变得更复杂。例如，在第 8.3.1 节中，有一个包含 22 名患者、分为 3 组的例子。在方差分析（ANOVA）中，此例中的自由度划分如下：

- 1 个自由度用于总均值。
- 2 个自由度用于三个组中每个组的均值。记住：如果我们知道两个组的均值和总均值，我们就可以计算出第三个组的均值。
- 19 个自由度（= 22 – 1 – 2）留给组均值的残差偏差。

### 5.5 研究设计

最近的一项调查展示了良好研究设计的重要性，该调查揭示了 clinicaltrials.gov 注册库引入的影响（Kaplan and Irvin 2015）：1997 年的一项美国法律强制创建了该注册库，要求研究人员从 2000 年起在收集数据之前记录他们的试验方法和结果指标。Kaplan 等人研究了评估用于治疗或预防心血管疾病的药物或膳食补充剂的研究。他们发现，在引入 clinicaltrials.gov 之前，57% 的研究显示了积极的结果，而引入后，这一比例急剧下降到仅 8%。换句话说，没有严格的研究设计，结果会显著偏向于你所期望的结果。

#### 5.5.1 术语

在研究设计的背景下，可以找到各种术语（图 5.4）：

- 受控输入通常称为因子或处理。
- 非受控输入称为协因子、干扰因子或混杂因素。

协变量一词指的是可能对所研究结果具有预测性的变量，可以是因子或协因子。

当我们试图用两个输入和一个输出来建模一个过程时，我们可以建立一个数学模型，例如：

$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \beta_{12} X_1 X_2 + \epsilon.$

带有单个 $X$ 的项（$\beta_1$，$\beta_2$）称为*主效应*，带有多个 $X$ 的项（$\beta_{12}$）称为*交互项*。由于 $\beta$ 参数仅以线性方式进入方程，这被称为*一般线性模型*。$\epsilon$ 称为*残差*，如果模型正确描述了数据，预期它们围绕零近似正态分布。

*主要结局指标*是研究者认为最重要的结局。主要结局指标应在数据收集开始*之前*定义，以防止研究者挑选显著结果并将其作为研究的主要发现。主要结局指标构成了计算所需样本量的基础（Andrade 2015）。

#### 5.5.2 概述

研究设计的第一步是明确阐明研究目标。我们是想

1. 比较两个或多个组，或将一个组与固定值进行比较？
2. 筛选观察到的响应，以识别重要的因子/效应？
3. 最大化或最小化响应（变异性、与目标的距离、稳健性）？
4. 建立一个回归模型来量化响应变量对过程输入的依赖性？

第一个问题导向*假设检验*。第二个是*筛选研究*，如果模型中的因子不完全独立，则必须警惕伪影。第三个任务是*优化问题*。最后一个将我们带入*统计建模*的领域。

一旦我们确定了*要做什么*，我们就必须决定*如何*去做。可以使用*受控实验*或*观察*来获取必要的数据。在受控实验中，我们通常尝试只改变一个参数，并研究该参数对输出的影响。

#### 5.5.3 研究类型

**a) 观察性或实验性**
在*观察性研究*中，研究人员只收集信息，但不与研究人群互动。相比之下，在*实验性研究*中，研究人员有意影响事件（例如，用新型药物治疗患者）并研究这些干预措施的效果。
*观察性研究*有时也称为*非对照研究*，*实验性研究*称为*对照研究*。

**b) 前瞻性或回顾性**
在*前瞻性研究*中，数据从研究开始时收集。相比之下，*回顾性研究*使用从先前事件中获得的数据，例如在医院进行的常规检查。

**c) 纵向或横断面**
在*纵向*研究中，研究人员在一段时间内收集信息，可能对每位患者进行多次。相比之下，在*横断面研究*中，个体只被观察一次。例如，大多数调查是横断面的，但实验通常是纵向的。

**d) 病例对照研究和队列研究**
在*病例对照研究*中，首先对患者进行治疗，然后根据某些标准（例如，他们是否对某种药物有反应）选择他们纳入研究。相比之下，在*队列研究*中，首先选择感兴趣的研究对象，然后随时间研究这些对象，例如研究他们对治疗的反应。

**e) 随机对照试验**
实验性科学临床试验的黄金标准，也是新药批准的基础，是*随机对照试验*。在这里，通过将受试者分为*干预组*和*对照组*来避免偏倚。分组是*随机*的。
在设计实验中，可能有几个由实验者控制的条件，称为*因子*。通过使各组仅在一个方面（即*处理*因子）不同，应该能够检测到处理对患者的影响。
通过随机化，混杂因素应在各组间达到平衡。

##### f) 交叉研究

随机化的一种替代方案是研究的*交叉*设计。交叉研究是一种纵向研究，受试者会接受一系列不同的处理。每位受试者都会接受所有处理。（受试者从一种处理“交叉”到下一种处理。）为避免因果效应，处理分配的顺序应随机化。

例如，在一项测试站立和坐姿对受试者注意力影响的研究中，每位受试者既执行站立任务，也执行坐姿任务。站立/坐姿的顺序是随机化的，以消除任何顺序效应。

#### 5.5.4 实验设计

> 尽可能区组化；其余部分随机化！

我在上文中提到，我们有可以控制的*因素*，以及影响结果但我们无法控制和/或操纵的*干扰因素*。例如，假设我们有一个实验，其结果取决于执行实验的人（例如，测试受试者的护士）和一天中的时间。在这种情况下，我们可以通过让所有测试由同一名护士执行来区组化*护士*因素。但不可能同时测试所有受试者。因此，我们通过*随机*混合受试者的测试时间来尝试平均化时间效应。相反，如果我们上午测量患者，下午测量健康受试者，我们无疑会给数据带来一些*偏差*。

##### a) 样本选择

选择受试者时，应注意以下几点：

1.  样本应具有待研究群体的代表性。
2.  在比较研究中，各组在已知变异来源（例如，年龄等）方面必须相似。
3.  **重要：** 确保你选择的样本（或受试者）充分覆盖了你需要的所有参数！例如，如果年龄是一个干扰因素，请确保你有足够的年轻、中年和老年受试者。

关于第1点：例如，从医院患者中随机选择的受试者会自动使样本偏向有健康问题的受试者。

关于第3点：例如，测试一种新的中风患者康复疗法的效果时，*不应*只包括中风患者：确保有同等数量的轻度、中度和重度症状患者。否则，最终可能得到主要包含中风后遗症很少或没有后遗症的患者的数据。（这是最容易犯的错误之一，耗费了我数月的工作！）

许多调查和研究未能达到这些标准（参见下文关于*偏差*的部分）。“倾向评分匹配”领域试图纠正这些问题（Rosenbaum and Rubin 1983）。

##### b) 样本量

许多研究也因样本量太小而失败，无法观察到预期大小的效应。在确定样本量时，需要知道：

- 所研究参数的方差是多少？
- 预期效应的大小相对于参数的标准差是多少？

这被称为*功效分析*。它在行为研究中尤为重要，没有仔细的样本量计算，研究计划就不会被批准。（另见第7.2.5节。）

##### c) 偏差

为了说明选择偏差对统计分析的影响，考虑1936年美国总统选举。共和党人A. 兰登挑战现任总统F. D. 罗斯福。当时最受尊敬的杂志之一《文学文摘》询问了1000万美国人他们会投票给谁。240万人做出了回应，《文学文摘》预测兰登将获得57%的选票，而罗斯福为41%。然而，实际选举结果是罗斯福获得62%，兰登获得38%。换句话说，尽管样本量巨大，预测却偏差了惊人的19%！

哪里出了问题？
首先，样本选择不当，不能代表美国选民：调查的邮寄名单来自电话簿、俱乐部会员名单和杂志订阅者名单。因此，它们强烈偏向美国中上层阶级。其次，只有大约四分之一的被询问者做出了回应。而回应调查的人与不回应的人是不同的，这就是所谓的*无回应偏差*。这个例子表明，仅仅样本量大并不能保证具有代表性的回应。必须注意选择偏差和无回应偏差。

一般来说，在选择受试者时，会试图使他们具有待研究群体的代表性；并试图以其他研究人员研究的代表性方式进行实验。然而，很容易获得有偏差的数据。

偏差可能有多种来源：

- 受试者的选择。
- 实验的结构。
- 测量设备。
- 数据的分析。

应注意尽可能避免数据中的偏差。

##### d) 随机化

这可能是实验规划最重要的方面之一。随机化用于尽可能避免偏差，并且有多种方法可以随机化实验。对于随机化，可以使用大多数计算机语言中可用的*随机数生成器*。为了最小化偏差的机会，随机分配的数字应尽可能晚地呈现给实验者。

根据实验的不同，有多种方法可以随机化分组：

###### 简单随机化

此程序对选择偏差和偶然偏差具有鲁棒性。缺点是产生的组大小可能差异显著。

对于许多类型的数据分析，每个组具有相同的样本数量很重要。为了实现这一点，其他选项是可能的：

###### 区组随机化

这用于在所有时间保持不同组中的受试者数量紧密平衡。例如，有两种类型的处理A和B，区组大小为四，可以将两种处理分配给四个受试者的区组，序列如下：

1.  AABB
2.  ABAB
3.  ABBA
4.  BBAA
5.  BABA
6.  BAAB

基于此，可以使用随机数生成器生成1到6之间的随机整数，并使用相应的区组来分配各自的处理。这将使每个组中的受试者数量始终保持几乎相等。

###### 最小化法

一种密切相关但并非完全随机的处理分配方法是*最小化法*。这里，选择受试者数量最少的处理，并以大于0.5的概率将该处理分配给下一个患者。

例如，假设你正在进行一项新药的随机对照试验，有一个“安慰剂组”和一个“真实药物组”。试验进行到一半时，你发现安慰剂组已经有60名受试者，而药物组只有40名。你现在可以通过以60%的概率（而不是之前使用的50%）给每个剩余受试者药物而不是安慰剂来解决这种不平衡。

###### 分层随机化

有时，可能希望纳入更广泛的受试者，具有不同的特征。例如，可能选择包括年轻和年长的受试者。在这种情况下，应尝试保持每个*层*内的受试者数量平衡。为此，应为每组受试者保留单独的随机数列表。

##### e) 盲法

实验者会有意或无意地显著影响实验结果。例如，一位拥有新治疗“绝妙”想法的年轻研究人员，在执行实验和数据分析时都会存在偏差，以看到假设得到证实。为避免这种主观影响，理想情况下实验者和受试者都应对治疗不知情。这被称为*双盲*。当进行分析的人员也不知道受试者被分配到哪个组时，我们称之为*三盲*。

##### f) 析因设计

当测试每个因素组合时，我们称之为实验的*全析因设计*。

在规划分析时，必须区分*受试者内*比较和*受试者间*比较。前者，即*受试者内比较*，允许在相同数量的受试者下检测到比*受试者间比较*更小的差异。

#### 5.5.5 给研究人员的建议

Button等人关于低功效研究（即发现实际存在效应的可能性较低的研究）的非常值得推荐的文章列出了以下科学研究建议（Button et al. 2013）。

##### 进行先验功效计算

利用现有文献估计你正在寻找的效应大小，并相应地设计你的研究。如果时间或财务限制意味着你的研究功效不足，请在结果解释中明确说明并承认这一局限性（或局限性）。（这一点将在第7.2.5节关于样本量计算中详细阐述。）

##### 透明地公开方法和发现

如果预定的分析产生零结果，而你转而以其他方式探索数据，请说明这一点。锁在文件柜里的零结果会使文献产生偏差，而探索性分析只有在你承认其注意事项和局限性时才是有用和有效的。

##### 预先注册你的研究方案和分析计划

预先注册可以明确分析是验证性的还是探索性的，鼓励高功效研究，并减少不透明数据挖掘的机会。

#### 5.5.6 个人建议

1.  对你的任务要实事求是。
2.  规划足够的控制/校准实验。
3.  做好笔记。
4.  以结构良好的方式存储你的数据。

##### 初步调查与墨菲定律

大多数调查需要不止一轮的实验和分析。理论上，你先陈述假设，然后进行实验，最后接受或拒绝假设。完成。

我大多数的实际调查过程没那么直接，通常需要两轮实验。通常，我从一个想法开始。在确认其他人尚未找到解决方案后，我坐下来进行第一轮测量，并编写分析数据所需的程序。通过这个过程，我发现大多数可能出错的地方（正如墨菲定律所言：“凡是可能出错的事，就一定会出错。”），以及我本应从一开始就采取的不同做法。如果实验成功，这第一轮调查为我提供了我的问题可处理的“原理证明”；此外，我还获得了关于典型反应变异性的数据。这使我能够合理估计接受或拒绝假设所需的受试者/样本数量。到此时，我也知道我的实验设置是否足够，或者是否需要不同或更好的设置。第二轮调查在大多数情况下才是真正的实验，并且（如果我幸运的话）为我提供了足够的数据来发表我的发现。

##### 校准运行

数据的测量可能受到许多人为因素的影响。为了尽可能控制这些人为因素，应始终以已知事物开始和结束实验记录。例如，在运动记录中，我尝试从记录一个静止点开始，然后将其向前、向左和向上移动10厘米。拥有精确知道正在发生什么的记录，不仅有助于检测传感器的漂移和实验设置中的问题。这些记录还有助于验证分析程序的准确性。

##### 文档记录

确保记录所有可能影响结果的因素，以及实验过程中发生的一切：

-   实验的日期和时间。
-   关于实验者和受试者的信息。
-   你已确定的确切实验范式。
-   实验过程中发生的任何值得注意的事情。

尽可能简洁，但记下实验过程中发生的所有值得注意的事情。特别要清楚记录的数据文件的名称，因为它们将是你稍后分析数据时首先需要的东西。通常，你不需要笔记中的所有细节。但当你遇到异常值或不寻常的数据点时，这些笔记对于数据分析可能是无价的。

##### 数据存储

尝试采用清晰、直观且实用的命名约定。例如，当你在不同日期对患者和正常人进行实验时，你可以将这些记录命名为“[p/n][yyyy/mm/dd]_[x].dat”，例如 n20210329_a。通过这种约定，你的数据有了自然的分组，并且数据会按日期自动进行逻辑排序。

始终立即存储原始数据，最好放在一个单独的目录中。我倾向于将此目录设为只读，这样我就不会无意中删除宝贵的原始数据。在大多数情况下，你可以轻松地重新运行分析。但通常，你无法重复一个实验。

#### 5.5.7 良好的研究设计：临床调查计划

许多关于良好研究设计的提示可以从*临床调查计划*的要求中获得。（除了下面的第9、17和18点外，其余各点通常与统计研究相关）。为了正确设计一项医学研究，临床调查计划不仅是可取的，而且根据ISO 14155-1:2003《医疗器械对受试者的临床调查》的要求，甚至是必需的。该规范规定了临床研究的许多方面。它强制要求准备一份*CIP*，具体规定：

1.  研究类型（例如，双盲，以及有或无对照组）。
2.  对照组和分配程序的讨论。
3.  实验范式的描述。
4.  研究主要终点的描述和理由。
5.  所选测量变量的描述和理由。
6.  测量设备及其校准。
7.  受试者的纳入标准。
8.  受试者的排除标准。
9.  纳入时点（“受试者何时成为研究的一部分？”）。
10. 测量程序的描述。
11. 受试者退出的标准和程序。
12. 选定的样本数量和显著性水平，及其理由。
13. 记录不良反应或副作用的程序。
14. 可能影响测量结果或其解释的因素列表。
15. 记录程序，也包括缺失数据。
16. 统计分析程序。
17. 指定研究的*监查员*。
18. 指定*临床研究者*。
19. 数据处理的规范。

## 第6章
## 单变量分布

单变量分布称为*单变量分布*。（本书仅讨论单变量分布。）它们可以分为*离散分布*，其中观测值只能取整数值（例如，孩子的数量）；和*连续分布*，其中观测变量是连续值（例如，一个人的体重）。

本章开头展示了如何描述和处理统计分布。然后介绍了最重要的离散和连续分布。

### 6.1 描述分布特征

#### 6.1.1 分布中心

当我们有一个数据样本时，我们可以用不同的参数来描述分布的中心。因此，数据可以通过两种方式进行评估：

1.  按其数值。
2.  按其秩（即，按大小排序时的列表编号）。

##### a) 均值

默认情况下，当我们谈论均值时，我们指的是算术平均值 $\bar{x}$：

$$\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n}.$$
(6.1)

毫不奇怪，数组 $x$ 的均值可以通过命令 `np.mean` 找到。

现实世界的数据通常包含缺失值，在许多情况下，这些缺失值被替换为 *nan*（*nan* 代表“非数字”）。对于包含 *nan* 的数组的统计，*numpy* 有许多以 *nan*... 开头的函数。这些函数在执行任何其他计算之前，会从样本中移除 *nan* 值。

```
In [1]: import numpy as np

In [2]: x = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

In [3]: np.mean(x)
Out[3]: 4.5

In [4]: xWithNan = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, np.nan]

In [5]: np.mean(xWithNan)
Out[5]: nan

In [6]: np.nanmean(xWithNaN)
Out[6]: 4.5
```

**注意：** `np.mean` 与许多其他 *numpy* 命令一样，可以使用 `axis` 参数作用于行、列或所有数据：

```
mat = [[1, 2],
       [3, 4]]
np.max(mat)            # >> 4
np.max(mat, axis=0)    # >> array([3, 4])
np.max(mat, axis=1)    # >> array([2, 4])
```

##### b) 中位数

*中位数*是将数据样本的较高一半与较低一半分开的值，因此对于奇数个样本，它对应于样本的第50百分位数（见下文）。与均值不同，中位数不受异常数据点的影响。中位数可以通过以下方式找到：

```
In [7]: np.median(x)
Out[7]: 4.5
```

请注意，当分布对称时（如此处的情况），均值和中位数值重合。

##### c) 众数

样本的*众数*或*模态值*是该样本中最频繁出现的值。

找到众数值的最简单方法是使用 *scipy.stats* 中的相应函数，它提供众数值及其频率。

```
In [8]: from scipy import stats

In [9]: data = [1, 3, 4, 4, 7]

In [10]: stats.mode(data)
Out[10]: ModeResult(mode=array([4]), count=array([2]))
```

##### d) 几何平均数

在某些情况下，*几何平均数*可能很有用。它可以通过计算数值对数的算术平均值来得到：

$$mean_{geometric} = \left(\prod_{i=1}^{n} x_i\right)^{1/n} = exp\left(\frac{\sum_i ln(x_i)}{n}\right).$$

同样，相应的函数位于 *scipy.stats* 中：

```
In [11]: x = np.arange(1, 101)

In [12]: stats.gmean(x)
Out[12]: 37.9927
```

请注意，几何平均数的输入数字必须为正数。

#### 6.1.2 量化变异性

##### a) 极差

*极差*就是最高值与最低值之间的差值，可以通过以下方式计算：

```
range = np.ptp(x)
```

其中 *ptp* 代表“峰峰值”。在计算样本的极差时，唯一需要注意的是错误的数据点。这些通常是异常值，即数值远高于或低于其余数据的数据点。通常，此类点是由样本选择或测量过程中的错误引起的。

有多种检验方法可以检查异常值。其中一种是检查数据是否位于第一/第三四分位数（“四分位数”将在下一节定义）的 1.5 倍四分位距（IQR）之上或之下。

##### b) 百分位数

理解*百分位数*（也称为*百分位数*）最简单的方法是首先定义*累积分布函数（CDF）*：

$$CDF(x) = \int_{-\infty}^{x} PDF(x')dx'.$$

离散分布也存在 CDF，其中

$$CDF(n) = \sum_{i=-\infty}^{n} PMF(i).$$

![](img/4c660afbaf98aaf539f6092ddd0e7e41_116_0.png)

图 6.1 *正态分布的概率密度函数（左）和累积分布函数（右）*

（关于 PDF、CDF 和百分位数之间关系的直观总结，请参见图 4.17。）CDF 是 PDF 从负无穷到给定值的积分（见图 6.1），因此指定了低于该值的数据百分比。了解 CDF 可以简化计算在 $a$ 和 $b$ 之间找到 $X$ 值的概率（图 5.3）：在 $a$ 和 $b$ 之间找到值的概率由该范围内 PDF 的积分给出，并且可以通过相应 CDF 值的差值找到：

$$\mathbf{P}[a < X < b] = \int_{a}^{b} PDF(x)dx = CDF(b) - CDF(a). \quad (6.5)$$

对于离散分布，积分必须替换为求和，并且需要注意端点是否应包含在内。

回到连续分布的*百分位数*：它们只是 CDF 的逆函数，并给出给定百分比的数据值低于该值的值（见图 4.17d，“PPF”）。（对于离散分布，百分位数没有唯一定义。）人们会经常遇到特定的百分位数：

- 要找到包含 95% 数据的双尾范围，必须找到样本分布的第 2.5 和第 97.5 百分位数（图 6.3a）。
- 第 50 百分位数是*中位数*。
- 同样重要的是上、下*四分位数*，即第 25 和第 75 百分位数。它们之间的差值称为*四分位距（IQR）*。

中位数、上、下四分位数用于箱线图中的数据显示（图 4.13）。

在 Python 中，分布的百分位数可以使用*百分位点函数（PPF）*计算。例如，标准正态分布 *stats.norm()* 的下四分位数由以下给出：

```
lower_quartile = stats.norm().ppf(25/100)  # -0.674
```

###### 6.1.2.1 标准差和方差

在 Python 中计算方差和标准差时，*numpy* 在除数中使用参数 (n-ddof) 来区分总体参数和样本参数。ddof 代表“自由度增量”。

**注意：** 在 *numpy* 中，计算方差和标准差时 ddof 的默认值设置为 ddof=0，而在 *pandas* 中默认值为 ddof=1！

```
In [1]: data = np.arange(7,14)

In [2]: np.std(data, ddof=0) # 总体标准差
Out[2]: 2.0

In [3]: np.std(data)  # 默认 = 总体标准差！！
Out[3]: 2.0

In [4]: np.std(data, ddof=1) # 样本标准差，通常使用
Out[4]: 2.16025

In [5]: df = pd.DataFrame(data)
   ...: std = df.std()  # 返回一个 pandas 'Series'
   ...: std.values  # 对应的 numpy 数组
Out[5]: array([2.1602469])
```

##### c) 标准误差

*标准误差*是系数标准差的估计值。例如，在图 6.2 中，我们有来自均值约为 5 的正态分布的 100 个数据点。我们用于估计均值的数据点越多，我们对均值的估计就越好。

*样本均值标准误差（SE 或 SEM）*是

$SEM = \frac{s}{\sqrt{n}} = \sqrt{\frac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n - 1}} \cdot \frac{1}{\sqrt{n}}$ (6.6)

图 6.2 来自均值约为 5 的正态分布的 100 个随机数据点。样本均值（虚线）非常接近真实均值。均值的标准差（长虚线），或均值的标准误差（SEM），比样本标准差（短虚线）小 10 倍。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_118_0.png)

因此，对于 100 个数据点，我们估计的标准差，即均值的标准误差，比样本标准差小 10 倍。

模型参数的标准误差通常也随线性回归拟合结果一起提供（见第 230 页）。

##### d) 置信区间

置信区间（CI）是一种范围估计，总是在指定的置信水平下计算。最常见的置信水平是 95%。

对于数据，95%-CI 是包含 95% 数据的值范围。

对于未知参数，95%-CI 报告了以 95% 的概率包含参数真实值的范围。在数据的统计分析中，通常会陈述估计参数的置信区间。

这些 CI 可以是单侧或双侧的（见图 6.3）。一个例子可能有助于解释差异。假设你生产了一批钉子，预期长度为 10 厘米。你测量了 100 个钉子的长度，并得到了它们的经验分布函数。如果你问“生产的钉子是否符合预期的 10 厘米长度？”或者等效地“钉子的长度是否与 10 厘米不同？”，你必须查看参考值（此处为 10 厘米）是否位于钉子的双尾 95%-CI 内。但如果你问“钉子是否比 10 厘米长？”，你必须检查下限 95%-CI 是否大于 10 厘米。对于问题“钉子是否比 10 厘米短？”，你必须检查上限 95%-CI 是否小于 10 厘米。

如果抽样分布是对称且单峰的（即，在最大值两侧平滑衰减），通常可以通过以下方式近似置信区间：

$$ci = mean \pm std * N_{PPF}(\frac{\alpha}{2})$$

6.1 描述分布特征

111

![](img/4c660afbaf98aaf539f6092ddd0e7e41_119_0.png)

其中 *std* 是标准差，*N<sub>PPF</sub>* 是标准正态分布的*百分位点函数（PPF）*（见图 6.5）。例如，对于 95% 双侧置信区间，你必须计算标准正态分布的 `stats.norm.ppf(0.025)` 和 `stats.norm.ppf(0.975)` 以获得置信区间的下限和上限。正态分布的 *Python* 实现例如在第 122 页给出。

**注意：**

- 要计算均值的置信区间，标准差必须替换为标准误差，并且正态分布通常替换为 t 分布（公式 6.14）。
- 如果分布是偏斜的，公式 6.7 *不*合适，不能提供正确的置信区间，必须使用相应分布的精确百分位数。

#### 6.1.3 描述分布形状的参数

在 `scipy.stats` 中，连续分布函数由其*位置*和*尺度*来表征。举两个例子：对于正态分布，（*位置*，*尺度*）由分布的（均值，标准差）给出；对于均匀分布，它们由分布不为零的范围的（*起点*，*终点*）给出。

##### a) 位置

*位置参数* *x<sub>0</sub>* 决定分布的位置或偏移：

$$p_{x_0}(x) = p(x - x_0).$$

位置参数的例子包括均值、中位数和众数。

##### b) 尺度参数

*尺度参数* $s$ 描述了概率分布的宽度。如果尺度参数 $s$ 较大，则分布会更加分散；如果 $s$ 较小，则分布会更加集中。如果概率密度对所有 $s$ 值都存在，那么密度（仅作为尺度参数的函数）对于连续分布满足：

$$PDF_s(x) = PDF(x/s)/s$$

其中 $PDF_s$ 是 $PDF$ 的标准化版本。

##### c) 形状参数

通常将位置和尺度之外的所有参数统称为*形状参数*。值得庆幸的是，统计学中常用的几乎所有分布都只有一到两个参数。

**偏度** 如果分布偏离对称性，则称其为“偏态”分布（图 6.4，左）。例如，对于只能取正值的测量值，如果标准差大于均值的一半，我们可以推断数据呈偏态分布。这种不对称性被称为*正偏度*。相反的情况，负偏度，则比较罕见。

**峰度** *峰度*是衡量概率分布“尖峭程度”的指标（图 6.4，右）。由于正态分布的峰度为 3，因此正态分布的*超额峰度* = *峰度* - 3 为 0。具有负超额峰度或正超额峰度的分布分别称为*低峰态分布*或*尖峰态分布*。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_120_0.png)

**图 6.4** *左*：正态分布，以及具有正偏度的分布。*右*：（尖峰态）拉普拉斯分布的超额峰度为 3，而（低峰态）维格纳半圆分布的超额峰度为 $-1$

#### 6.1.4 概率密度函数的重要方法

图 6.5 展示了许多与 PDF 等效的函数，但每个函数代表了概率分布的不同方面。我将给出示例，展示每个方面在描述男性受试者身高的正态分布中的应用。括号中的缩写给出了 Python 中相应方法的名称。

- 概率密度函数 (PDF)：注意，要获得变量出现在某个区间的概率，必须对该区间上的 PDF 进行积分。

示例：一个男性身高在 160 到 165 厘米之间的概率是多少？

- 累积分布函数 (CDF)：给出获得小于给定值的值的概率。

示例：一个男性身高小于 165 厘米的概率是多少？

- 生存函数 (SF) = 1-CDF：给出获得大于给定值的值的概率。它也可以解释为数据“存活”在某个值以上的比例。

示例：一个男性身高大于 165 厘米的概率是多少？

- 分位点函数 (PPF)：CDF 的逆函数。PPF 回答的问题是“给定某个概率，对应的 CDF 输入值是多少？”

![](img/4c660afbaf98aaf539f6092ddd0e7e41_121_0.png)

图 6.5 连续分布的实用函数，此处以正态分布为例

示例：假设我正在寻找一个比 95% 的其他男性都矮的男性，那么该受试者的身高应该是多少？

- *逆生存函数 (ISF)*：顾名思义。

示例：假设我正在寻找一个比 95% 的其他男性都高的男性，那么该受试者的身高应该是多少？

另一个常用的方法是 *RVS（随机变量样本）*：这些是从给定分布中抽取的随机变量，即随机数。

> **注意：** 在 *Python* 中，处理分布函数最优雅的方式是两步过程（图 6.6）：
- 第一步，使用所有必需的参数创建分布（例如 `nd = stats.norm(mu, sigma)`）。注意，这是一个分布（在 *Python* 术语中称为“冻结分布”），还不是一个函数！
- 第二步，决定要使用该分布的哪个函数，并计算所需 x 输入的函数值（例如 `y = nd.cdf(x)`）。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_122_0.png)

```python
import numpy as np
from scipy import stats

my_dist = stats.norm(5,3) # 创建冻结分布

x = np.linspace(-5, 15, 101)
y = my_dist.cdf(x) # 计算对应的 CDF
```

### 6.2 离散分布

离散分布由其*概率质量函数 (PMF)* 定义。经常遇到的两种离散分布是*二项分布*（图 6.7）和*泊松分布*（图 6.8）。

这两种分布的主要区别在于：二项分布的应用有一个固有的上限（例如，当你掷骰子五次时，每一面最多只能出现五次）；相反，泊松分布没有固有的上限。（例如，“你认识多少人”这个问题的答案没有明确的上限。）

一种类似于二项分布的分布是*超几何分布*：但二项分布基于独立样本（通常是有放回抽样），而超几何分布的样本*不是*独立的（通常是无放回抽样）。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_123_0.png)

图 6.8 泊松分布。同样注意，合法值仅存在于整数 x。中间的虚线仅用于将值分组到各个分布参数。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_124_0.png)

#### 6.2.1 伯努利分布

单变量分布的最简单情况，也是二项分布的基础，是*伯努利分布*，它只有两种状态：0 和 1。它以概率 *p* 取值 1，以 *q = 1 - p* 取值 0。因此，单个参数 *p* 完全决定了分布。一个例子是简单的抛硬币试验。如果我们抛一枚硬币（且硬币没有被动过手脚），出现“正面”的概率是 *p<sub>heads</sub> = 0.5*。

我们使用以下命令实现描述抛硬币试验的分布：

```python
In [1]: from scipy import stats
In [2]: p = 0.5
In [3]: bernoulli_dist = stats.bernoulli(p)
```

在 Python 中，这被称为“冻结分布函数”，它允许我们计算该分布的所有内容。例如，出现 0 次或 1 次正面的概率由*概率质量函数 (PMF)* 给出：

```python
In [4]: p_tails = bernoulli_dist.pmf(0)
In [5]: p_heads = bernoulli_dist.pmf(1)
```

我们可以用以下命令模拟 10 次伯努利试验：

```python
In [6]: trials = bernoulli_dist.rvs(10)

In [7]: trials
Out[7]: array([0, 0, 0, 1, 0, 0, 0, 1, 1, 0])
```

在第 6 行，*rvs* 代表 *random variates*（随机变量）。

#### 6.2.2 二项分布

如果我们多次抛硬币并问“正面出现了多少次？”，我们就得到了*二项分布*。通常，二项分布与以下问题相关：“在给定的（固定）试验次数中，有多少次会成功？”。一些用二项分布建模的示例问题：

- 在十次抛掷中，硬币正面朝上多少次？
- 在给定医院给定日期出生的婴儿中，有多少是女孩？
- 在给定教室中，有多少学生有绿眼睛？
- 在一群蚊子中，喷洒杀虫剂后会死掉多少只？

我们进行 $n$ 次重复实验，其中成功的概率由参数 $p$ 给出，并将成功次数相加。这个成功次数由随机变量 $X$ 表示。$X$ 的值在 0 到 $n$ 之间。

当随机变量 $X$ 具有参数为 $p$ 和 $n$ 的二项分布时，我们将其记为 $X \sim B(n, p)$，并且在 $X == k$ 处的概率质量函数由以下方程给出：

$$P[X == k] = \begin{cases} \binom{n}{k} p^k (1-p)^{n-k} & 0 \le k \le n \\ 0 & \text{otherwise} \end{cases} \quad 0 \le p \le 1, \quad n \in \mathbb{N} \quad (6.8)$$

其中 $\binom{n}{k} = \frac{n!}{k!(n-k)!}$。

在 Python 中，过程与上面伯努利分布相同，只是多了一个参数，即抛硬币的次数。首先我们生成冻结分布函数，例如，对于四次抛硬币：

```python
In [1]: from scipy import stats
In [2]: import numpy as np

In [3]: (num, p) = (4, 0.5)
In [4]: binom_dist = stats.binom(num, p)
```

然后我们可以计算，例如，在这四次抛掷中正面出现次数的概率，由值 0 到 4 的 PMF 给出：

```python
In [5]: binom_dist.pmf(np.arange(5))
Out[5]: array([0.0625, 0.25, 0.375, 0.25, 0.0625])
```

例如，正面从未出现的概率约为 6%，恰好出现一次的概率是 25%，依此类推。

还要注意，所有概率之和必须精确等于 1：

$$p_0 + p_1 + ... + p_{n-1} = \sum_{i=0}^{n-1} p_i = 1. \quad (6.9)$$

##### 示例：二项检验

假设我们有一个依赖掷骰子的棋盘游戏，并且特别重视掷出6点。在一次特定游戏中，骰子被投掷了235次，6点出现了51次。如果骰子是公平的，我们预期6点出现的次数应为235/6 = 39.17次。在骰子公平的零假设下，6点出现的比例是否显著高于偶然预期的水平？

为了使用*二项检验*来回答这个问题，我们查阅参数为 $n = 235$ 和 $p = 1/6$ 的二项分布，通过概率质量函数（PMF）确定在每次投掷出现6点的真实概率为1/6的条件下，在235次样本中恰好出现51次6点的概率。然后，我们计算恰好出现52次、53次，直至235次的概率，并将所有这些概率相加。通过这种方式，我们计算出*在假设骰子公平的前提下，获得观测结果（51次6点）或更极端结果（> 51次6点）的概率*。在此示例中，结果为0.0265，这表明观察到51次6点不太可能（在5%水平上不显著）来自一个被做过手脚以产生许多6点的骰子（单尾检验）。

显然，骰子出现6点过少与过多一样容易，我们同样会感到怀疑，因此我们应该使用双尾检验，将5%的概率分配到两个尾部。该检验在`scipy.stats`中实现为`binomtest`（另见关于单尾和双尾t检验的解释，第161页）：

```
from scipy import stats
p = stats.binomtest(51, n=235, p=1/6)  # >> 4.4%
```

**代码：** `ISP_binomial.py`<sup>1</sup> 针对上述示例的单侧和双侧二项检验示例。

#### 6.2.3 泊松分布

任何讲法语的人都会注意到“Poisson”的意思是“鱼”，但这个分布实际上与鱼无关。它其实相当直接。这个名字来源于数学家西莫恩·德尼·泊松（1781–1840）。

泊松分布与二项分布非常相似。我们考察的是一个事件发生的次数。区别很微妙。二项分布关注的是在固定总试验次数中我们记录到成功的次数，而泊松分布衡量的是在一个连续空间或时间段内，一个离散事件发生的次数。这里没有“总”值 $n$，泊松分布由单个参数“期望值”定义。

以下问题可以用泊松分布来回答：

- 我在走回家的路上会遇到多少枚硬币？
- 今天医院会有多少婴儿出生？
- 播放新的电视广告后，我会卖出多少产品？
- 喷洒杀虫剂后，你今天被蚊子咬了多少次？
- 每100米售出的绳索会有多少个缺陷？

这个分布有点不同之处在于，计数事件次数的随机变量 $X$ 可以取任何非负整数值。换句话说，我可能在回家路上发现街上没有硬币。也可能发现一枚硬币。也有可能（尽管不太可能，除非附近有装甲运钞车爆炸）发现10枚、100枚或10,000枚硬币。

与二项分布中代表组成部分概率的参数 $p$ 不同，这次我们有参数“lambda”或 $\lambda$，它代表在我们的实验中事件发生的“平均”或“期望”次数。二项分布和泊松分布的均值和方差公式在表6.1中给出。泊松分布的概率质量函数由下式给出：

$P[X == k] = \frac{e^{-\lambda} \lambda^k}{k!}$。 (6.10)

代码：ISP_distDiscrete.py 展示了不同的离散分布函数。

#### 6.2.4 超几何分布

超几何分布的名字比分布本身要吓人得多。事实上，它类似于处理独立事件的二项分布，但适用于依赖事件。一个简单的例子可能有助于说明区别。

取一组两个球，一个白球和一个黑球。当你从这个总体中选择第一个球时，得到白球的概率是50%。如果你放回这个球，再选择另一个，得到白球的概率再次是50%。但如果你选择了一个白球（例如）并且不放回球，那么只剩下黑球——你再次选择白球的概率是0%。因此，有放回抽样（-> 二项分布）和无放回抽样（-> 超几何分布）之间显然存在差异。

另一个很好的应用示例来自 *scipy* 文档。假设我们有一组20只动物，其中7只是狗。那么，如果我们想知道从这20只动物中随机选择12只时，发现特定数量狗的概率，我们可以初始化一个冻结分布并绘制概率质量函数（图6.9）：

在样本量不超过总体5%的情况下，超几何分布和二项分布之间差异很小。

### 6.3 正态分布

“正态分布”或“高斯分布”是迄今为止所有分布函数中最重要的。这是由于*所有*分布函数的均值在样本数量足够大时都近似于正态分布（见第6.3.2节）。在数学上，正态分布由均值 $\mu$ 和标准差 $\sigma$ 表征：

$$p_{\mu,\sigma}(x) = \frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/2\sigma^2}$$

其中 $-\infty < x < \infty$，$p_{\mu,\sigma}$ 是正态分布的*概率密度函数*（PDF）。与离散分布的概率质量函数（PMF）仅定义在离散整数上不同，PDF定义在连续值上。*标准正态分布*是均值为零、标准差为1的正态分布，有时也称为 *z分布*。

对于较小的样本数量，样本分布可能表现出相当大的变异性。例如，观察从正态分布中抽取100个数字生成的25个分布（图6.11）。

参数为 $\mu$ 和 $\sigma$ 的正态分布表示为 $N(\mu, \sigma)$。如果 $X$ 的随机变量（rvs）服从期望为 $\mu$、标准差为 $\sigma$ 的正态分布，则写作：$X \in N(\mu, \sigma)$。图6.12和表6.2显示了一个、两个和三个标准差的置信区间。

代码：ISP_distNormal.py 展示了正态分布函数的简单操作。

以下代码示例展示了如何计算图6.10中紫色曲线的PDF包含95%数据的双尾区间。

**表6.2** 正态分布的尾部，距离均值以标准差（sd）表示

| 范围 | 在范围内概率 (%) | 在范围外概率 (%) |
| :--- | :---: | :---: |
| 均值 ± 1sd | 68.3 | 31.7 |
| 均值 ± 2sd | 95.4 | 4.6 |
| 均值 ± 3sd | 99.7 | 0.27 |

```
python
In [1]: import numpy as np
In [2]: from scipy import stats

In [3]: mu = -2
In [4]: sigma = 0.7
In [5]: my_dist = stats.norm(mu, sigma)
In [6]: alpha = 0.05

In [7]: my_dist.interval(1-alpha)
Out[8]: array([-3.3720, -0.6280])
```

##### 正态分布的和

正态分布的一个重要性质是，两个正态分布的和（或差）也是正态分布的，即，如果$X \in N(\mu_X, \sigma_X^2)$
$Y \in N(\mu_Y, \sigma_Y^2)$
$Z = X \pm Y,$

那么

$Z \in N(\mu_X \pm \mu_Y, \sigma_X^2 + \sigma_Y^2).$

或者用文字表述：

> 对于正态分布，和的方差等于方差的和。

#### 6.3.1 正态分布示例

-   如果男性的平均身高为175厘米，标准差为6厘米，那么随机选取一名男性身高为183厘米的概率是多少？
-   如果假设罐头的标准差为4克，那么平均重量需要达到多少才能确保99%的罐头重量至少为250克？
-   如果男性的平均身高为175厘米，标准差为6厘米，女性的平均身高为168厘米，标准差为3厘米，那么随机选取的一名男性比随机选取的一名女性矮的概率是多少？

#### 6.3.2 中心极限定理

中心极限定理指出，大量独立同分布随机变量的均值将近似服从正态分布。或者换句话说，无论原始分布如何，样本均值的抽样分布都趋向于正态性。图6.13显示，对10个均匀分布的数据取平均值，已经能产生一个平滑的、近似高斯分布的图形。

代码：`ISP_centralLimitTheorem.py` 演示了对10个均匀分布的数据点取平均值，就能产生一个近似高斯分布。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_132_0.png)

图6.13 均匀分布的*中心极限定理*演示：**左图**：0到1之间均匀分布随机数据的直方图。**中图**：两个数据点平均值的直方图。**右图**：10个数据点平均值的直方图

#### 6.3.3 分布与假设检验

为了说明分布函数与假设检验之间的联系，我将逐步分析以下问题：
美国新生儿的平均体重为3.5公斤，标准差为0.76公斤。如果我们想检查所有与典型婴儿有显著差异的婴儿，那么对于一个出生体重为2.6公斤的婴儿，我们应该怎么做？

我们可以将这个问题重新表述为一个*假设检验*：我们的假设是*这个婴儿来自健康婴儿群体*。我们是保留这个假设，还是婴儿的体重表明我们应该拒绝这个假设？
要回答这个问题，我们可以按以下步骤进行：

-   找到表征健康婴儿的（固定）分布 → $\mu = 3.5$, $\sigma = 0.76$。
-   计算感兴趣值处的累积分布函数 → $CDF(2.6\text{ kg}) = 0.118$。换句话说，一个健康婴儿比平均婴儿轻至少0.9公斤的概率是11.8%。
-   由于我们处理的是正态分布，一个健康婴儿比平均婴儿重至少0.9公斤的概率也是11.8%。
-   解释结果 → *如果婴儿是健康的，其体重偏离均值至少0.9公斤的概率是2*11.8% = 23.6% - 这并不显著，因此我们没有足够的证据拒绝我们的假设，我们的婴儿被认为是健康的。*（见图6.14）。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_133_0.png)

**图6.14** 一个健康婴儿体重为2.6公斤或更轻的概率是11.8%（较深区域）。与均值的差异达到或超过2.6公斤极端程度的概率是其两倍，因为较浅的区域也必须考虑在内。

```
In [1]: from scipy import stats

In [2]: nd = stats.norm(3.5, 0.76)

In [3]: nd.cdf(2.6)
Out[3]: 0.11816
```

**注意：** 初始假设通常被称为*零假设*。在我们的例子中，这意味着我们假设婴儿所属的分布与健康婴儿群体之间*没有*差异。

### 6.4 由正态分布导出的连续分布

一些常见的连续分布与正态分布密切相关：

-   **t分布**——来自正态分布总体的样本均值的抽样分布（图6.15）。通常用于样本量较小且真实均值和标准差未知的情况。（如果σ已知，均值的分布也服从正态分布。）
-   **卡方分布**——用于描述正态分布数据的变异性。
-   **F分布**——用于比较两组正态分布数据的变异性。

**图6.15** 正态分布描述数据的变异性，而t分布描述均值的变异性。**注意：** 在（罕见的）*真实*标准差$\sigma$*精确*已知的情况下，均值也服从正态分布！

![](img/4c660afbaf98aaf539f6092ddd0e7e41_134_0.png)

接下来，我们将讨论这些连续分布函数。

![Python Logo](python_logo.png) **代码：** `ISP_distContinuous.py` 展示了不同的连续分布函数。

#### 6.4.1 T分布

1908年，在都柏林吉尼斯啤酒厂工作的W.S.戈塞特对小样本问题感兴趣，例如，大麦的化学性质，其样本量可能低至3。由于在这些测量中，均值的真实方差未知，必须用样本均值的标准误来近似。而样本均值与标准误之间的比值具有一种分布，这种分布直到戈塞特以笔名“Student”解决了这个问题才被知晓。相应的分布就是*t分布*，并且对于较大的值会收敛到正态分布（图6.16）。由于戈塞特的笔名“Student”，它现在也被称为*学生t分布*。

由于在大多数情况下总体均值及其方差未知，在分析样本数据时通常使用t分布。

图6.16 t分布

![](img/4c660afbaf98aaf539f6092ddd0e7e41_135_0.png)

如果$\bar{x}$是样本均值，$s$是样本标准差，则得到的统计量为

$$t = \frac{\bar{x} - \mu}{s/\sqrt{n}} = \frac{\bar{x} - \mu}{SE}.$$ (6.13)

由于在公式6.13中均值已被减去，因此$n$个数据的均值的t分布具有$n - 1$个自由度（DOF）。t分布的一个非常常见的应用是计算均值的置信区间，即在给定置信水平$\alpha$下包含真实均值的区间：

$$ci = mean \pm se * t_{df,\alpha}.$$ (6.14)

以下示例展示了如何计算$n = 20$时95%置信区间的t值。95%置信区间的下限是大于分布2.5%的值，上限是大于分布97.5%的值。这些值可以通过*百分位点函数（PPF）*或*逆生存函数（ISF）*获得。为了比较，我也计算了正态分布的相应值：

```
In [1]: import numpy as np
In [2]: from scipy import stats
In [3]: n = 20
In [4]: df = n-1
In [5]: alpha = 0.05

In [6]: stats.t(df).isf(alpha/2)
Out[6]: 2.093

In [7]: stats.norm.isf(alpha/2)
Out[7]: 1.960
```

在Python中，均值的95%置信区间可以用一行代码获得：

```
In [8]: df = len(data)-1
In [9]: ci = stats.t.interval(1-alpha, df,
                     loc=np.mean(data), scale=stats.sem(data))
```

图6.17 t分布比正态分布对异常值更具鲁棒性。上图：来自正态总体的样本的最佳拟合正态分布和t分布。下图：相同的拟合，但添加了20个“异常值”，即均值为5的正态分布数据。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_136_0.png)

由于t分布的尾部比正态分布更长，它受极端情况的影响要小得多（见图6.17）。

#### 6.4.2 卡方分布

卡方分布（也写作“chi2分布”或“$\chi^2$分布”）与正态分布有简单的联系：如果一个随机变量$X$服从正态分布（$X \in N(0, 1)$），那么$X^2$服从卡方分布，自由度为1（$X^2 \in \chi_1^2$）。$n$个独立标准正态随机变量的平方和服从自由度为$n$的卡方分布（图6.18）：

$$\sum_{i=1}^{n} X_i^2 \in \chi_n^2. \qquad (6.15)$$

##### 应用示例

一家药丸生产商被要求交付标准差为$\sigma = 0.05$的药丸。从下一批药丸中随机抽取了$n = 13$个样本，重量分别为3.04, 2.94, 3.01, 3.00, 2.94, 2.91, 3.02, 3.04, 3.09, 2.95, 2.99, 3.10, 3.02克。

*问题：* 标准差是否大于允许值？

*回答：* 由于卡方分布描述的是来自*标准正态分布*的随机变量平方和的分布，因此在计算相应的累积分布函数值之前，我们必须对数据进行标准化：

$$SF_{\chi_{(n-1)}^2} = 1 - CDF_{\chi_{(n-1)}^2} \left( \sum \left( \frac{x - \bar{x}}{\sigma} \right)^2 \right) = 0.1929. \qquad (6.16)$$

解释：如果这批药片来自标准差为 σ = 0.05 的分布，那么获得与观察到的卡方值一样大或更大的概率约为 19%，因此这并不典型。换句话说，该批次符合预期的标准差。

注意：自由度的数量为 n − 1，因为我们只关心分布的形状，并且从所有数据点中减去了 n 个数据的平均值。

```python
In [1]: import numpy as np
In [2]: from scipy import stats
In [3]: data = [3.04, 2.94, 3.01, 3.00, 2.94, 2.91, 3.02,
           3.04, 3.09, 2.95, 2.99, 3.10, 3.02]
In [4]: sigma = 0.05
In [5]: chi2Dist = stats.chi2(len(data)-1)
In [6]: statistic = sum(((data-np.mean(data))/sigma)**2)
In [7]: chi2Dist.sf(statistic)
Out[7]: 0.19293
```

#### 6.4.3 F分布

该分布以罗纳德·费舍尔爵士的名字命名，他开发了F分布，用于确定方差分析（“ANalysis Of VARIance”，见第8.3.1节）中的临界值。

如果我们想研究两组是否具有相同的方差，就必须计算样本方差的比值：

$$F = \frac{var_x}{var_y}$$ (6.17)

其中 $var_x$ 和 $var_y$ 分别是第一个和第二个样本的方差。该统计量的分布就是F分布。

##### 应用示例

F分布最常见的应用是比较三个或更多组。在这种情况下，比较的是组*之间*的变异与组*内*的变异。恰当地，这被称为*方差分析（ANOVA）*，并在第8.3.1节中详细讨论。

对于方差分析中的应用，F分布的临界值通常使用三个变量来确定：

- 方差分析分子自由度
- 方差分析分母自由度
- 显著性水平。

方差分析比较两个不同样本之间方差的大小。这是通过将较大的方差除以较小的方差（公式6.17）来完成的。所得F统计量的公式为（图6.19）：

$$F(r_1, r_2) = \frac{\chi_{r1}^2/r_1}{\chi_{r2}^2/r_2} \quad (6.18)$$

其中 $\chi_{r1}^2$ 和 $\chi_{r2}^2$ 分别是样本一和样本二的卡方统计量，$r_1$ 和 $r_2$ 是它们的自由度，$r_i = n_i - 1$。

F分布的第二个常见应用是比较测量（或生产）方差。以一家生产髋关节植入物的公司为例，它从旧系统更换为新系统。对于旧工艺和新工艺，我们获得了以下股骨头直径（单位：mm）的样本：

```
旧方法: [29.7, 29.4, 30.1, 28.6, 28.8, 30.2, 28.7, 29. ]
新方法: [30.7, 30.3, 30.3, 30.3, 30.7, 29.9, 29.9, 29.9,
            30.3, 30.3, 29.7, 30.3]
```

为了比较新系统的*精度*是否与旧系统一样好，使用公式6.17来比较两个方差。$F = 1$ 的值将表明两种精度相当；如果新方法更精确，F将小于1；如果新方法精度较低，F将大于1。如果F值在95%置信区间内，则意味着两种方法*没有显著差异*。

对于本例，F统计量为 $F = 0.244$，具有 $n - 1$ 和 $m - 1$ 个自由度，其中 $n$ 和 $m$ 是每种方法的记录数量。下面的代码示例显示F统计量位于分布的尾部（$p = 0.019$），因此我们拒绝两种方法具有相同精度的假设。

请注意，准确度和精密度之间存在重要区别（图6.20）：

对于生产，*准确度*是目标零件与生产零件之间的差异，而*精密度*是生产零件之间的变异性。对于测量，*准确度*给出了真实值与测量值之间的偏差，而*精密度*则由测量的方差决定。虽然准确度通常可以通过调整系统控制来轻松改变，但精密度取决于生产或测量过程中的变异性，因此更难控制。在质量控制领域，质量与精密度成反比（Montgomery 2019）。

```python
import numpy as np
from scipy import stats

old = [29.7, 29.4, 30.1, 28.6, 28.8, 30.2, 28.7, 29.]
new = [30.7, 30.3, 30.3, 30.3, 30.7, 29.9, 29.9,
       29.9, 30.3, 30.3, 29.7, 30.3]

f_val = np.var(new, ddof=1)/np.var(old, ddof=1) # -> F=0.244
fd = stats.f(len(new)-1, len(old)-1)
p = fd.cdf(f_val)    # -> p=0.019

if (0.025 < p < 0.975):
    print('No significant difference.')
else:
    print('There is a significant difference ' +\n          'between the two distributions.')
```

### 6.5 其他连续分布

以下简要描述了一些与正态分布没有直接关系的常见分布：

- **对数正态分布**—在指数尺度上绘制的正态分布。这种转换通常用于将强偏态分布转换为正态分布。
- **威布尔分布**—主要用于可靠性或生存数据。
- **指数分布**—指数曲线。
- **均匀分布**—当所有结果的可能性相同时。

#### 6.5.1 对数正态分布

正态分布是最容易处理的。在某些情况下，一组具有正偏态分布的数据可以通过取对数转换为对称的正态分布。对偏态分布的数据取对数通常会得到一个接近正态的分布（见图6.21）。

图6.21 对数正态分布，针对线性横坐标（左）和对数横坐标（右）绘制

#### 6.5.2 威布尔分布

威布尔分布是用于建模可靠性数据或“生存”数据（第10章）最常用的分布。它有两个参数，使其能够处理递增、递减或恒定的故障率（见图6.22）。其概率密度函数定义为

$$p(x) = \begin{cases} \frac{k}{\lambda} \left(\frac{x}{\lambda}\right)^{k-1} e^{-(x/\lambda)^k} & x \geq 0, \\ 0 & x < 0, \end{cases} \quad (6.19)$$

其中 $k > 0$ 是形状参数，$\lambda > 0$ 是分布的尺度参数。（这是少数几个我们使用不同于偏度和峰度的形状参数的情况之一。）其互补累积分布函数是一个拉伸指数函数。

如果量 $x$ 是“故障时间”，威布尔分布给出的分布其故障率与时间的幂成正比。形状参数 k 是该幂加一，因此该参数可以直接解释如下：

- $k < 1$ 的值表示故障率随时间推移而降低。如果存在显著的“早期死亡率”，或者有缺陷的物品早期失效，并且随着有缺陷的物品从总体中剔除，故障率随时间推移而降低，就会发生这种情况。
- $k = 1$ 的值表示故障率随时间推移保持恒定。这可能表明随机外部事件导致了死亡或故障。
- $k > 1$ 的值表示故障率随时间推移而增加。如果存在“老化”过程，或者部件随着时间的推移更容易失效，就会发生这种情况。一个例子是具有内置缺陷的产品，在保修期过后不久就失效。

在材料科学领域，强度分布的形状参数 $k$ 被称为*威布尔模量*。

#### 6.5.3 指数分布

对于具有指数分布的随机变量 X，其概率密度函数为：

$$p(x) = \begin{cases} \lambda e^{-\lambda x}, & \text{if } x \geq 0 \\ 0, & \text{if } x < 0 \end{cases}$$

指数概率密度函数如图6.23所示。

#### 6.5.4 均匀分布

这是一个简单的分布：所有数据值的概率均等（图6.24）。在实际数据中并不常见。

### 6.6 选定统计参数的置信区间

统计学的一个重要应用领域是质量控制（Montgomery 2019）。根据“统计过程控制（SPC）”的目标，不同参数的观测值会与其各自的置信区间进行比较。

其中一个参数是正态分布数据的均值。如第6.4.1节所述，均值的分布通常由t分布表征，其尺度由均值的标准误差（公式6.14）决定。其他常用参数列于表6.3中。

由于这些置信区间背后的方程（不能立即）传达更深入的见解，它们已列在附录（C节）中。对于实际应用，函数`ISP_confidence_interval.py`应能提供过去在经典统计学书籍末尾长表中打印的所有值。

对于每个参数，可以确定`双侧[默认]`、`上侧`、`下侧`置信区间，默认显著性水平设置为$\alpha = 0.05$。

以下代码示例展示了如何计算其中一些区间：

```
import ISP_confidence_intervals as ci

# Set data and parameters
data = [89, 104.1, 92.3, 106.2, 96.3, 107.8, 102.5]
(n_obs, n_tot) = (1, 20) # for Binomial
n_expected = 12 # for Poisson

# Calculate CIs
ci_mean = ci.mean(data, ci_type='lower')
ci_s = ci.sigma(data, ci_type='upper')
ci_bin = ci.binomial(n_obs, n_tot, ci_type='two-sided')
ci_poisson = ci.poisson(n_expected, alpha=0.05)

print(f'CI-limit(s) for Poisson mean: {ci_poisson}')
```

由于经常混淆应该计算哪种类型的置信区间，以下经验法则应有助于决策，其中显著性水平$\alpha$通常设置为$0.05 = 5\%$：

- “数据是否与某个特定值*不同*？”
  → `双侧`置信区间，对应于
  $$CI = frozen\_dist.ppf([\frac{\alpha}{2}, 1 - \frac{\alpha}{2}]).$$

| 分布 | 参数 |
|---|---|
| 正态分布 | $\mu, \sigma$ |
| 二项分布 | n, p |
| 泊松分布 | $\lambda$ |

表6.3 标记为橙色的参数置信区间在统计质量控制领域中常用

- “数据是否*大于*某个允许的限值？”
  → *下侧*置信限

  $$CI_{lower} = frozen\_dist.ppf(\alpha)$$
  $$CI = [CI_{lower}, \infty].$$

- “数据是否*小于*某个允许的限值？”
  → *上侧*置信限

  $$CI_{upper} = frozen\_dist.ppf(1 - \alpha)$$
  $$CI = [-\infty, CI_{upper}].$$

代码：ISP_confidence_intervals.py⁶ 正态分布（均值、标准差）、二项分布（p）和泊松分布（λ）的置信区间。

### 6.7 练习

1. **样本标准差**
   创建一个numpy数组，包含数据1, 2, 3, . . . , 10。计算均值和样本（!）标准差。

2. **正态分布**
   - 生成并绘制一个正态分布的概率密度函数（PDF），均值为5，标准差为3。
   - 从该分布生成1000个随机数据。
   - 计算这些数据的均值的标准误差。
   - 绘制这些数据的直方图。
   - 根据PDF，计算包含95%数据的区间。
   - 你的医生告诉你，即使髋关节植入物比指定尺寸大或小1毫米，他也可以用于手术。你的财务主管告诉你，你可以丢弃1000个髋关节植入物中的1个，仍然可以盈利。髋关节植入物的生产商需要满足什么标准差才能同时满足这两个要求？

3. **连续分布**
   - **t分布：** 测量你同事的体重，你得到了以下重量：52, 70, 65, 85, 62, 83, 59 kg。计算相应的均值，以及均值的99%置信区间。注意：对于n个值，t分布有n-1个自由度。
   - **卡方分布：** 创建3个正态分布数据集（均值=0，标准差=1），每个数据集有1000个样本。然后将它们平方，求和（这样你有1000个数据点），并创建一个有100个区间的直方图。这应该类似于卡方分布的相应曲线，具有3个自由度（即，它应该在左侧下降，见图6.25）。
   - **F分布：** 在髋关节植入物的生产线上，一台旧机器被更新的型号取代。更换前，随机选择的髋关节植入物头部直径为[32.0, 32.5, 31.5, 32.1, 31.8] mm。安装新型号后，另一组选择产生的头部尺寸为[33.2, 33.3, 33.8, 33.5, 34.0] mm。两台机器的精度是否相等？注意：计算相应的F值，并检查相应F分布的CDF是否< 0.025。
   - **均匀分布：** 定义一个均匀分布，范围[0, 1]，并生成该分布的1000个随机变量。将这些数据绘制为散点图。该分布的95%置信区间是多少？99.9%置信区间是多少？尝试不用计算器解决这个问题！

4. **离散分布**
   - **二项分布** “研究表明，欧洲纯蓝色眼睛在芬兰、瑞典和挪威频率最高（72%），其次是爱沙尼亚、丹麦（69%）；拉脱维亚、爱尔兰（66%）；苏格兰（63%）；立陶宛（61%）；荷兰（58%）；白俄罗斯、英格兰（55%）；德国（53%）；波兰、威尔士（50%）；俄罗斯、捷克共和国（48%）；斯洛伐克（46%）；比利时（43%）；奥地利、瑞士、乌克兰（37%）；法国、斯洛文尼亚（34%）；匈牙利（28%）；克罗地亚（26%）；波斯尼亚和黑塞哥维那（24%）；罗马尼亚（20%）；意大利（18%）；塞尔维亚、保加利亚（17%）；西班牙（15%）；格鲁吉亚、葡萄牙（13%）；阿尔巴尼亚（11%）；土耳其和希腊（10%）。进一步分析显示，欧洲蓝眼睛的平均出现率为34%，北欧为50%，南欧为18%。”
     如果我们教室里有15名奥地利学生，找到3名、6名或10名蓝眼睛学生的概率是多少？
   - **泊松分布** 2012年，奥地利街道上发生了62起致命事故。假设这些事故均匀分布，我们平均每周有62 /(365/7) = 1.19起致命事故。在给定的一周内发生0起、2起或5起事故的概率有多大？

⁶ <ISP2e>/06_Distributions/confidenceIntervals/ISP_confidence_interval.py.

## 第7章
## 假设检验

本章描述了统计数据分析中的典型工作流程。特别关注数据的正态性视觉和定量检验。然后解释了*假设检验*的概念，以及不同类型的错误，并讨论了*p值*的解释。最后，介绍并解释了常用的*敏感性*和*特异性*检验概念。

### 7.1 典型分析流程

在“过去”（在拥有几乎无限计算能力的计算机出现之前），数据的统计分析通常仅限于假设检验：你提出一个假设，收集数据，然后接受或拒绝该假设。由此产生的假设检验构成了迄今为止医学和生命科学中绝大多数分析的基本框架，最重要的假设检验将在后续章节中描述。

强大计算机的出现改变了游戏规则。如今，统计数据分析是（或至少应该是）一个高度互动的过程：你查看数据，并生成可能解释数据的模型。然后你确定这些模型的最佳拟合参数，并通过查看残差来检查这些模型。如果你对结果不满意，你会修改模型以改善模型与数据之间的对应关系；当你满意时，你会计算模型参数的置信区间，并基于这些值形成你的解释。基于统计建模的此类统计分析的介绍见第12章。

无论哪种情况，都应该从以下步骤开始：

- 目视检查数据
- 找到极端样本，并仔细检查它们

-   确定数值的数据类型
-   如果数据是连续的，检查其是否呈正态分布。
-   选择并应用适当的检验方法，或从基于模型的数据分析开始。

#### 7.1.1 数据筛选与异常值

数据分析的第一步是对数据进行目视检查。我们的视觉系统非常强大，如果数据展示得当，能够清晰地揭示数据的特征趋势。除了检查首尾数据值是否被正确读入外，还建议检查缺失数据和异常值。

异常值没有唯一的定义。然而，对于正态分布的样本，异常值通常被定义为：超出上、下四分位数1.5倍*IQR（四分位距，见图4.13）的数据点，或超出样本均值2个标准差（见图6.12）的数据点。异常值通常分为两类：一类是由记录错误造成的，这种情况下应将其排除；另一类是非常重要且有价值的数据点，这种情况下必须将其纳入数据分析。要判断属于哪种情况，你需要检查原始数据（是否存在饱和或无效数据值）以及实验记录（记录过程中可能发生的错误）。如果发现根本性问题，那么——且仅在此时——才可以将异常值从分析中剔除。在其他所有情况下，数据都必须保留！

#### 7.1.2 正态性检验

统计假设检验可分为*参数检验*和*非参数检验*。参数检验假设数据可以很好地用一个或多个参数定义的分布来描述，大多数情况下是正态分布。对于给定的数据集，将确定该分布的最佳拟合参数及其置信区间，并进行解释。

然而，这种方法仅在给定的数据集确实能被所选分布很好地近似时才有效。如果不能，参数检验的结果可能完全错误。在这种情况下，必须使用非参数检验，它们敏感性较低，因此不依赖于数据遵循特定分布。

##### a) 概率图

在统计学中，有多种工具可用于分布的目视评估。存在不同的图形方法，通过绘制两个概率分布的分位数或密切相关参数来比较它们：

![](img/4c660afbaf98aaf539f6092ddd0e7e41_149_0.png)

图 7.1 概率图，用于检查样本分布的正态性

**QQ图** QQ图中的“Q”代表*分位数*。将给定数据集的分位数与参考分布（通常是标准正态分布）的分位数进行绘图。
**PP图** 将给定数据集的CDF（累积分布函数）与参考分布的CDF进行绘图。
**概率图** 将给定数据集的有序值与参考分布的分位数进行绘图。

在所有三种情况下，结果都是相似的：如果被比较的两个分布相似，点将大致落在直线 $y = x$ 上。如果分布是线性相关的，点将大致落在一条直线上，但不一定是直线 $y = x$（图 7.1）。

在Python中，可以使用以下命令生成概率图

```
stats.probplot(data, plot=plt)
```

使用 `pingouin` 命令生成QQ图

```
pg.qqplot(data, plot=plt)
```

要理解这些图背后的原理，请看图7.2中的右图。这里有100个来自卡方分布的随机数据点，该分布明显不对称（图7.2，左）。第一个数据点的x值（大约）是标准正态分布的1/100分位数（`stats.norm().ppf(0.01)`），对应于-2.33（由于一个小的修正，称为“Filliben估计”，精确值略有偏移）。y值是我们数据集中的最小值。类似地，第二个x值大约对应于

![](img/4c660afbaf98aaf539f6092ddd0e7e41_150_0.png)

`stats.norm().ppf(0.02)`，第二个y值是数据集中第二小的值，依此类推。

##### b) 正态性检验

正态性检验可能面临多种挑战：有时可用的样本很少，而有时可能有很多数据，但存在一些极端的异常值。为了应对不同的情况，已经开发了不同的正态性检验方法。这些评估正态性（或与某个特定分布的相似性）的检验大致可分为两类：

1.  基于与给定分布（通常以其CDF指定）比较（“最佳拟合”）的检验。例如，Kolmogorov–Smirnov检验、Lilliefors检验、Anderson–Darling检验、Cramer–von Mises准则，以及Shapiro–Wilk和Shapiro–Francia检验。
2.  基于样本描述性统计量的检验。例如，偏度检验、峰度检验、D’Agostino–Pearson综合检验或Jarque–Bera检验。

例如，基于Kolmogorov–Smirnov检验（见图7.3）的Lilliefors检验，量化了样本的经验分布函数与参考分布的累积分布函数之间的距离，或两个样本的经验分布函数之间的距离。（如果样本数量约为≤300，则不应使用原始的Kolmogorov–Smirnov检验。）

Shapiro–Wilk W检验依赖于观测值顺序统计量之间的协方差矩阵，也可用于≤50个样本，并被Altman (1999) 和 Ghasemi and Zahediasl (2012) 推荐。

*pingouin* 命令 `pg.normality(x)` 默认使用Shapiro–Wilk检验。使用选项 `method=normaltest` 可切换到 *scipy* 命令

7.1 典型分析流程

143

图 7.3 Kolmogorov–Smirnov统计量的图示。虚线是正态分布的CDF，实线是卡方分布（图7.2）的经验CDF，黑色箭头是被积分的K-S统计量

![](img/4c660afbaf98aaf539f6092ddd0e7e41_151_0.png)

`stats.normaltest(x)`，使用D'Agostino-Pearson综合检验。该检验结合了偏度和峰度检验，产生一个单一的、全局的“综合”统计量。

下面展示了Python模块ISP_checkNormality.py的输出，该模块检查来自正态分布的1000个随机变量的正态性。请注意，对于完整数据集，所有检验都正确地表明底层分布是正态的，但如果只包含前100个随机变量，极端值的影响强烈依赖于检验类型。请注意，p值为1表示零假设——数据呈正态分布——为真的概率很高。

```
p-values for all 1000 data points: -----------------
Omnibus                0.913684
Shapiro-Wilk           0.558346
Lilliefors             0.569781
Kolmogorov-Smirnov     0.898967

p-values for the first 100 data points: -----------------
Omnibus                0.004530
Shapiro-Wilk           0.047102
Lilliefors             0.183717
Kolmogorov-Smirnov     0.640677
```

![python logo](python_logo.png) 代码：ISP_checkNormality.py¹ 展示了如何通过图形化方式以及不同的定量检验来检查给定分布是否为正态分布。

#### 7.1.3 数据变换

如果数据显著偏离正态分布，有时可以通过变换数据使分布近似正态。例如，数据通常具有只能为正的值（例如，人的身高），并且具有长的正尾：这类数据通常可以通过对数变换使其正态化。这在图6.21中得到了演示。

### 7.2 假设检验与功效分析

#### 7.2.1 一个例子

假设你正在生产小袋装的巧克力饼干。与超市的合同规定，你的每袋饼干必须含有110克。
对10袋饼干的检查产生了以下重量（图7.4）：

```
In [1]: import numpy as np
In [2]: weights = np.array([ 109.4, 76.2, 128.7, 93.7, 85.6,
                           117.7, 117.2, 87.3, 100.3, 55.1])
```

我们想要回答的问题是：每袋饼干的平均重量（97.1）是否与110有显著差异？

*正态性检验*（`stats.normaltest(weights)`）表明数据可能来自正态分布。由于我们不知道重量的总体方差，我们必须做出最佳估计，即样本方差（另见图5.1）。我们知道，样本均值与总体均值之间的标准化差异，即t统计量，服从t分布（公式6.13）。

我们的样本均值与我们想要比较的值之间的差异，`np.mean(weights) - 110`，是-12.9。除以样本标准误（公式6.13）进行标准化，得到 $t = -1.84$。由于t分布是一条已知曲线

![](img/4c660afbaf98aaf539f6092ddd0e7e41_152_0.png)

¹ <ISP2e>/07_CheckNormality_CalcSamplesize/checkNormality/ISP_checkNormality.py.

仅依赖样本数量，我们就能计算出获得 t 统计量 |t| > 1.84 的概率：

```
In [3]: tval = (110-np.mean(weights))/stats.sem(weights)
# 1.84
In [4]: td = stats.t(len(weights)-1)
# "frozen" t-distribution
In [5]: p = 2*td.sf(tval)
# 0.0995
```

代码最后一行中的因子 2 是必需的，因为我们必须合并 t < -1.84 和 t > 1.84 的概率。用文字表述，根据我们的样本数据，我们可以说明总体均值为 110 的概率是 9.95%。但由于按照惯例，只有当概率小于 5% 时才认为存在统计差异，因此我们得出结论：观测值 97.1 与 110 没有显著差异，你的饼干可以继续在超市销售。

#### 7.2.2 推广与应用

##### a) 分析步骤

基于前面的例子，假设检验的一般步骤可以描述如下（图 5.1 的示意图说明了许多后续术语的含义）：

- 从总体中抽取一个随机样本。（在我们的例子中，随机样本是我们的重量数据。）
- 提出一个零假设。（“饼干平均重量与 110 这个值之间没有差异。”）
- 计算一个检验统计量，我们已知其概率分布。（这里指的是标准化的样本均值，因为我们知道来自正态分布的样本均值遵循 t 分布。）
- 将统计量的观测值（这里得到的 t 值）与相应的分布（t 分布）进行比较，我们可以找到“偶然发现一个与观测值一样极端或更极端的值”的概率。这就是所谓的 p 值。
- 如果 p 值 p < 0.05，我们拒绝零假设，并称存在统计显著差异。如果得到 p < 0.001 的值，结果通常被称为高度显著。假设检验的临界区域是导致拒绝零假设的所有结果的集合。

换句话说，p 值表示的是，如果零假设为真，仅凭偶然获得一个与观测值一样极端或更极端的值的可能性有多大。

与 p 值进行比较的值是显著性水平，通常用字母 α 表示。显著性水平是用户选择的，通常设定为 0.05。

这种检验假设的方法被称为统计推断。

请记住，*p* 仅表示在零假设为真的情况下，获得某个检验统计量值的概率——仅此而已！

并且请记住，不太可能的事件确实会发生，即使不是很频繁。例如，早在 1980 年，一位名叫莫琳·威尔科克斯的女士同时购买了罗德岛彩票和马萨诸塞州彩票的彩票。她两个彩票的号码都猜对了。不幸的是，她在罗德岛彩票上选中了所有马萨诸塞州的正确号码，而在马萨诸塞州彩票上选中了所有罗德岛的正确号码。从统计学角度看，此类事件的 p 值会非常小——但它还是发生了。

##### b) 额外示例

**示例 1：** 让我们比较两组受试者的体重。零假设是两组体重之间没有差异。如果体重的统计比较产生 p 值为 0.03，这意味着零假设正确的概率是 0.03，即 3%。由于这个概率相当低，我们说“两组体重之间存在显著差异”。

**示例 2：** 如果我们想检验一组数据的平均值是否为 75 kg，那么相应的零假设将是：“我们假设我们总体的平均值与 75 这个值之间没有差异”。

**示例 3——正态性检验：** 如果我们检验一个数据样本是否正态分布，零假设是“我的数据与正态分布数据之间没有差异”：这里一个较大的 *p* 值表明数据实际上是正态分布的！

#### 7.2.3 P 值的解释

仅陈述 p 值已不再是数据分析的最新做法。此外，还应给出所研究参数的置信区间。

为了减少数据解释中的错误，研究有时被分为*探索性研究*和*验证性研究*。以弗吉尼亚大学心理学博士生马特·莫蒂尔的情况为例。2010 年，他近 2000 人的研究数据表明，政治立场温和的人比政治观点更极端的人更准确地识别灰色阴影，p 值为 0.01。然而，当他试图重现数据时，p 值降到了 0.59。因此，虽然*探索性研究*表明某个假设可能是合理的，但*验证性研究*表明该假设并不成立（Nuzzo 2014）。

探索性研究和验证性研究之间差异的一个令人印象深刻的证明是一项合作科学研究，其中 270 名研究人员坐下来，试图复制 2008 年发表在三大心理学期刊上的 100 项实验和相关研究的结果。虽然 97% 的研究具有统计显著性结果，但只有 36% 的复制研究具有统计显著性（OSC 2015）！

Sellke 等人（2001）详细研究了这个问题，并建议使用“校准 p 值”来估计当数据产生 p 值 $p$ 时，拒绝零假设犯错的概率：

$$\alpha(p) = \frac{1}{1 + \frac{1}{-e \cdot p \cdot \log(p)}}$$

其中 $e = exp(1)$，$\log$ 是自然对数。例如，$p = 0.05$ 导致 $\alpha = 0.29$，而 $p = 0.01$ 导致 $\alpha = 0.11$。然而，我必须承认，我还没有在实际研究中看到这个想法被应用。

> 对于零假设，$p < 0.05$ 的值必须解释如下：
> 如果零假设为真，发现一个与观测值一样极端或更极端的检验统计量的机会小于 5%。
> 这并不等同于说零假设是错误的，更不等同于说备择假设是正确的！

#### 7.2.4 错误类型

在假设检验中，可能发生两种类型的错误：

##### a) 第一类错误

*第一类错误*是指尽管零假设为真，但结果却显著的错误。² 第一类错误的概率通常用 $\alpha$ 表示，并在数据分析开始前设定。在质量控制中，第一类错误被称为*生产者风险*，因为你拒绝了一批实际上符合约定要求的物品。

在图 7.8 中，第一类错误将是诊断出癌症（“阳性”测试结果），尽管受试者是健康的。

**示例** 假设奥地利年轻人的总体平均智商为 105（即如果奥地利男性比其他人更聪明），标准差为 15。我们现在想检查林茨的普通学生是否与奥地利普通人的智商相同，我们选择了 20 名学生。我们将显著性水平设定为 $\alpha = 0.05$，即我们想检查我们的样本均值是在 95% 置信区间内还是之外。现在让我们假设林茨的普通学生实际上与奥地利普通人的智商相同。在这种情况下，如果我们重复研究 20 次，平均而言，我们会发现这 20 次中有一次我们的样本均值与奥地利平均智商有显著差异。这样的发现将是一个错误的结果，尽管我们的假设是正确的，并且将构成第一类错误。

² 我个人记住这一点的方式：我们*首先*从*正常*开始，所以当正常被错误分类时，就是第一类错误。

##### b) 第二类错误与检验功效

如果我们想回答“当备择假设实际上为真时，我们有多大机会拒绝零假设？”，或者换句话说，“检测到真实效应的概率是多少？”，我们就面临一个不同的问题。要回答这些问题，我们需要一个*备择假设*。

*第二类错误*是指尽管零假设为假，但结果*不*显著的错误。在质量控制中，第二类错误被称为*消费者风险*，因为消费者获得的物品不符合法规要求。

在图 7.8 中，第二类错误将是“健康”诊断（“阴性”测试结果），尽管受试者患有癌症。

这种错误的概率通常用 β 表示。统计检验的“功效”定义为 (1 – β) * 100，是正确接受备择假设的机会。或者用健康受试者和患者来表示：*功效*是被正确识别为患病的患者的百分比。图 7.5 显示了统计检验功效的含义。请注意，要找到检验的功效，你需要一个备择假设（或一个“患者组”）。

##### c) P 值解释中的陷阱

P 值衡量的是反对假设的证据。不幸的是，它们经常被错误地视为拒绝假设的错误概率，或者更糟的是，被视为假设为真的后验概率（即在收集数据之后）。举个例子，假设备择假设是均值仅比零假设下的均值大一个标准差的一小部分：在这种情况下，一个产生0.05 p值的样本，在备择假设为真时产生的可能性，与在零假设为真时产生的可能性一样大！

#### 7.2.5 样本量

样本量的计算可以说是实验设计中最被低估的方面。例如，Button等人（2013）的一篇（强烈推荐的）文章回顾性地检查了2011年发表的神经科学研究的统计功效。他们发现，所测试研究的中位统计功效仅为21%！来自其他领域的经验证据证实了这一发现（Ioannidis 2005）。这带来了令人畏惧的后果：首先，这些研究中有五分之四可能错过了真实效应；其次，由于所谓的“赢家诅咒”（Button et al. 2013），发现并发表的效应往往显著偏大。此外，研究的功效越低，观察到的“显著”效应实际反映真实效应的概率就越低。（可以证明，较低的功效也意味着较低的阳性预测值，PPV，见下文。）

这一发现如此令人震惊，以至于我不得不通过模拟来复现它，你可以在 *ISP2e* 仓库中找到。

```
代码：7_powerAnalysis.ipynb：功效为25%的研究的功效分析。
```

二元假设检验的*功效*或*敏感度*是当备择假设为真时，检验正确拒绝零假设的概率（“被识别为患病的患者百分比”）。

确定统计检验的功效，以及计算揭示给定大小效应所需的最小样本量，称为*功效分析*。它涉及四个因素：

1.  $\alpha$，第一类错误的概率
2.  $\beta$，第二类错误的概率（$\Rightarrow$ 检验的功效）
3.  $d$，也称为“Cohen's $d$”：效应大小，即相对于样本标准差$\sigma$的所研究效应的大小
4.  $n$，样本量

这四个参数中只能选择三个，第四个则自动确定。例如，图7.6显示，随着样本数量的增加，检验的功效会提高。

能够回答所提出的临床问题的平均治疗结果之间的绝对差异大小$D(= d * \sigma)$通常被称为*临床意义*或*临床相关性*。例如，中风后手臂和手部的运动功能通常使用*Fugl-Meyer上肢评估*进行分级，其最高分为66分。2014年，一项关于中风后手臂任务特异性机器人治疗的多中心研究表明，这种治疗带来了0.78分的显著改善（Klamroth-Marganska et al. 2014）。但尽管这种改善是显著的，但它非常小，以至于在患者治疗中没有任何差异，因此没有临床相关性。

##### a) 功效分析示例

样本量的计算是一个出人意料的大课题，有专门的书籍（例如Chow 2008）和网站（例如https://sample-size.net 或 http://powerandsamplesize.com）致力于此。即使对于看似简单的情况，精确的分析也会迅速变得复杂（图7.7）。

这里我们只提供两个近似解，使用正态分布来近似t分布。得出的数字会略微低估正确结果。下一节中的Python示例提供了精确值。

**单均值检验** 如果我们假设我们抽样的总体具有均值$x_1$和标准差$\sigma$，而实际总体具有均值$x_1 + D$和相同的标准差，我们可以用最小样本量检测到“双侧”差异：

$$n = \frac{(z_{1-\alpha/2} + z_{1-\beta})^2}{d^2}.$$ (7.2)

这里$z$是标准化正态变量，$z_{...}$指的是标准正态分布的PPF（另见第6.3节）

$$z = \frac{x - \mu}{\sigma}$$ (7.3)

而$d = \frac{D}{\sigma}$是效应大小，有时也称为“Cohen's d”。

换句话说，如果真实均值为$x_1$，我们希望在至少$1 - \alpha\%$的所有检验中正确检测到这一点；并且如果真实均值偏移了$D$或更多，我们希望以至少$1 - \beta\%$的概率检测到这一点。

**两个不同总体之间的检验** 为了找到两个具有标准差$\sigma_1$和$\sigma_2$的正态分布均值之间的差异，我们需要在每组中检测到绝对差异$D$所需的最小样本数为：

$$n_1 = n_2 = \frac{(z_{1-\alpha/2} + z_{1-\beta})^2(\sigma_1^2 + \sigma_2^2)}{D^2}.$$ (7.4)

##### b) Python 解决方案

*statsmodels* 包中的命令 `tt_ind_solve_power` 和 `tt_solve_power`，以及 *pingouin* 包中的 `power_ttest`，巧妙地利用了上述四个因素中有三个是独立的这一事实，并结合了Python的“命名参数”特性，提供了一个程序，该程序接受其中三个参数作为输入，并计算出第四个参数。例如，

```python
In [1]: from statsmodels.stats import power
In [2]: nobs = power.tt_ind_solve_power(effect_size=0.5,
        alpha=0.05, power=0.8)
# 等效的 pingouin 命令：
# nobs = pg.power_ttest(d=0.5, alpha=0.05, power=0.8, n=None)
In [3]: print(np.ceil(nobs))
Out[3]: 64
```

告诉我们，如果我们比较两个具有相同受试者数量和相同标准差的组，要求α = 0.05且检验功效为80%，并且我们想要检测到组间差异为标准差的一半，那么我们需要测试64名受试者。

类似地，

```python
In [4]: effect_size = power.tt_ind_solve_power(alpha=0.05,
                                        power=0.8, nobs1=25)
In [5]: np.round(effect_size, decimals=2)
Out[5]: 0.81
```

告诉我们，如果我们有α = 0.05，检验功效为80%，并且每组有25名受试者，那么组间最小的显著差异是样本标准差的81%。

单样本t检验的相应命令是 `tt_solve_power`。请注意，`pingouin` 和 `statsmodels` 中的 `stats.power` 模块提供了许多用于功效分析的附加命令。例如，`pingouin` 包还为方差分析、卡方检验和相关检验提供了相应的命令（参见 https://pingouin-stats.org/api.html#power-analysis）。

##### c) 程序：样本量

代码：`ISP_sampleSize.py`⁴：用于具有任意标准差的正态分布数据的直接样本量计算，用于检测组内变化，以及用于比较具有不同方差的两个独立组；比 `statsmodel` 函数 `power.tt_in_solve_power` 更灵活。

### 7.3 敏感度和特异度

统计分析中一些更令人困惑的术语是*敏感度*和*特异度*。一个相关的主题是统计检验的*阳性预测值（PPV）*和*阴性预测值（NPV）*。下图显示了这四者之间的关系：

**敏感度** 等同于上一节描述的*功效*。被检验正确识别的阳性比例（= 给定受试者患病时，检验为阳性的概率）。

**特异度** 被检验正确识别的阴性比例（= 给定受试者健康时，检验为阴性的概率）。

**阳性预测值（PPV）** 检验结果为阳性的患者中被正确诊断的比例。

⁴ <ISP2e>/07_CheckNormality_CalcSamplesize/sampleSize/ISP_sampleSize.py.

#### 7.3.1 相关计算

在机器学习这一热门领域，模拟结果通常通过其*准确率*、*召回率*、*精确率*和*F1分数*来表征：

- 准确率 = $\frac{TP+TN}{P+N} = \frac{TP+TN}{TP+TN+FP+FN}$
- 召回率 = 灵敏度 = 检验效能
- 精确率 = 阳性预测值
- F1分数 = $2 \cdot \frac{PPV*sensitivity}{PPV+sensitivity}$，即精确率与灵敏度的调和平均数

在循证医学中，*似然比*用于评估进行诊断测试的价值。它们利用测试的灵敏度和特异性来确定测试结果是否会改变某种状况（如疾病状态）存在的概率。存在两种版本的似然比，分别对应阳性和阴性测试结果。它们分别被称为*阳性似然比 (LR+)*和*阴性似然比 (LR-)*。例如，LR+告诉你，在获得阳性测试结果的情况下，患某种疾病的概率增加了多少。LR+的比值是：患有该疾病的人测试呈阳性（真阳性）的概率与未患该疾病的人测试呈阳性（假阳性）的概率之比 = （真阳性率）/（假阳性率）。

对于图7.10中的示例，我们得到以下数值：

- 假阳性率 ($\alpha$) = I类错误 = $1 - 特异性 = \frac{FP}{FP+TN} = \frac{175}{175+2000} = 8\%$
- 假阴性率 ($\beta$) = II类错误 = $1 - 灵敏度 = \frac{FN}{TP+FN} = \frac{10}{25+10} = 29\%$
- 检验效能 = 灵敏度 = $1 - \beta$
- 阳性似然比 = $\frac{灵敏度}{1-特异性} = \frac{71\%}{1-92\%} = 8.9$
- 阴性似然比 = $\frac{1-灵敏度}{特异性} = \frac{1-71\%}{92\%} = 0.32$

在患有该疾病的受试者中，测试产生阳性结果的可能性是健康受试者的8.9倍。但由于该疾病的患病率非常低（35/[35+2175] = 1.6%），我们仍然会得到比真阳性更多的假阳性。因此，在这个例子中，阳性测试结果本身在确认癌症方面效果不佳（阳性预测值 = 12.5%），必须进行进一步检查；然而，它确实正确识别了71%的所有癌症（灵敏度）。但是，作为筛查测试，阴性结果在让患者放心没有癌症方面非常好（阴性预测值 = 99.5%），并且这个初步筛查正确识别了92%没有癌症的人（特异性）。

#### 7.3.2 示例：乳腺X光检查

作为另一个具体例子，让我们来看一个经常发生的测试：乳腺X光检查。乳腺X光检查的灵敏度约为80%，特异性约为90%（见图7.11）。现在想象你去看医生，做了乳腺X光检查，医生告诉你：“很抱歉通知您，您的乳腺X光检查结果呈阳性。”。你应该怎么想？

在不知道阳性预测值或乳腺癌发病率的情况下，你无法解释结果！但有了关于乳腺癌发病率的额外信息（例如，50岁女性的发病率约为1%），我们可以计算出阳性预测值，它告诉你所有阳性测试中有多少是真阳性：如图7.11所示，阳性预测值仅为$\frac{80}{1030} \approx 7.8\%$。所以，在你紧张之前——去做第二次测试！

### 7.4 受试者工作特征 (ROC) 曲线

与灵敏度和特异性密切相关的是受试者工作特征 (ROC) 曲线。该技术提供了一个清晰的程序，用于确定划分两个群体（例如，健康受试者和患者）参数的最佳阈值。ROC曲线是一个图表，显示了真阳性率（在纵轴上）和假阳性率（在横轴上）之间的关系。该技术来自工程领域，旨在找到最佳区分两个给定分布的预测器：ROC曲线最早在二战期间用于分析雷达效能。在雷达早期，有时很难区分鸟和飞机。英国人率先使用ROC曲线来优化他们依靠雷达区分来袭德国飞机和鸟的方法。

假设我们有两个不同的分布，例如，一个来自鸟的雷达信号，一个来自德国飞机的雷达信号，我们需要确定一个指标的临界值，以便将测试结果分配给分布一（“鸟”）或分布二（“德国飞机”）。我们唯一能改变的参数是临界值，问题就出现了：这个临界值是否存在一个最优选择？

答案是*肯定的*：它是ROC曲线上距离对角线最远的点（图7.12中的箭头）。⁵

> ⁵ 严格来说，这仅在I类错误和II类错误同等重要时才成立。否则，还必须考虑每种错误类型的权重。

阴性预测值 (NPV) 测试结果为阴性的患者中被正确诊断的比例。

例如，妊娠测试具有很高的灵敏度：当女性怀孕时，测试呈阳性的概率非常高。

相反，用于指示对白宫进行原子武器攻击的指标应该具有非常高的特异性：如果没有攻击，指标呈阳性的概率应该非常非常小。

虽然灵敏度和特异性表征了测试并且独立于患病率，但它们并不表明测试结果异常的患者中有多少是真正异常的。这些信息由阳性/阴性预测值 (PPV/NPV) 提供。这些是医生诊断患者时相关的数值：当患者测试结果呈阳性时，患者实际患病的可能性有多大？不幸的是，如图7.9所示，这些值受疾病患病率的影响。疾病的患病率表示每10万人中有多少人受到影响；相比之下，发病率给出的是每10万人中新诊断的病例数（例如，在过去一周或过去一年内）。总之，我们需要知道疾病的患病率以及测试的PPV/NPV，才能对医学测试结果进行合理的解释。

以一个测试为例，其中阳性测试结果意味着有50%的几率患有某种疾病（PPV = 50%）。如果一半的人口患有这种疾病，阳性测试结果对医生来说毫无意义。但如果这种疾病非常罕见，阳性测试结果表明患者有五五开的机会患上这种罕见疾病——这是一条非常有价值的信息。

图7.9显示了疾病的患病率如何影响诊断结果的解释，使用具有给定特异性和灵敏度的测试：高患病率增加了测试的PPV，但降低了NPV，而低患病率则恰恰相反。图7.10给出了一个计算示例：

| 状况 | 状况阳性 | 状况阴性 | |
|---|---|---|---|
| 测试结果 | | | 阳性预测值 = TP / (TP+FP) = 25 / (25+175) = 12.5% |
| 测试结果阳性 | 真阳性 (TP) = 25 | 假阳性 (FP) = 175 | |
| 测试结果阴性 | 假阴性 (FN) = 10 | 真阴性 (TN) = 2000 | 阴性预测值 = TN / (FN+TN) = 2000 / (10+2000) = 99.5% |
| | 灵敏度 = TP / (TP+FN) = 25 / (25+10) = 71% | 特异性 = TN / (FP+TN) = 2000 / (175+2000) = 92% | |

| | 癌症 | 健康 | |
|---|---|---|---|
| 阳性 | 80 | 950 | 7.8% PPV |
| 阴性 | 20 | 8,950 | 99.8% NPV |
| | 80% | 90% | |
| | 灵敏度 | 特异性 | |

*注意：PPV和NPV取决于患病率！*

**图 7.11** 当您的乳腺X光检查结果呈阳性时，您患乳腺癌的可能性有多大？

### 7.5 练习

#### 1. 灵敏度与特异性

一项新检测方法与“金标准”进行比较。结果如下：

- 真阳性：10
- 假阳性：2
- 假阴性：3
- 真阴性：8

- 计算灵敏度、特异性、阳性预测值和阴性预测值。
- 其中哪些指标受疾病患病率影响？

#### 2. ROC曲线

为实现背部问题的自动化检测，不同受试者执行了一项名为“服务员鞠躬”的动作。该动作的执行过程通过运动传感器记录，一位经验丰富的生理学家将每个动作评定为*健康*、*病理性*或*不确定*。结果存储在文件`Trunk_flexion.xlsx`中。

- 读取数据
- 剔除所有带有备注的数据，以及生理学家评定为“不确定”的数据。
- 计算并显示数据的灵敏度、特异性、PPV和NPV，假设计算值低于阈值=9表示受试者健康。
- 对于相同数据，绘制ROC曲线并计算最佳判别阈值。

#### 3. 精确率与召回率

你获得了一个手写数字分类程序，该程序在每次分类时还会提供一个“置信度”。现在你需要决定在哪个置信度下使用该程序。对于0到12之间选定的置信度，以下数字[8, 7, 3, 9, 5, 2, 5, 5, 6, 5, 5, 5]被分类为“5”：

例如，对于置信度“10”，最后两个数字被正确识别为“5”，但置信度较低的5则被遗漏。

- 绘制召回率/灵敏度/功效和精确率/PPV随置信度变化的函数图。
- 置信度为“7”时的召回率和精确率值是多少？

## 第8章
数值数据的均值检验

本章涵盖组均值的假设检验，并展示如何在Python中实现每种检验：

- 单组与固定值的比较，
- 两组之间的相互比较，
- 三组或更多组之间的相互比较。

在每种情况下，我们区分两种情形。如果数据近似正态分布，可以使用所谓的*参数检验*。这些检验比*非参数检验*更敏感，但需要满足某些假设。如果数据不是正态分布，或者只有排序形式的数据，则应使用相应的非参数检验。

### 8.1 样本均值的分布

#### 8.1.1 单样本均值T检验

t分布通常描述从正态分布中抽取的样本均值的分布。因此，要检验正态分布数据的均值是否与参考值相符，我们通常使用基于t分布的*单样本t检验*。

如果我们知道正态分布总体的均值和标准差，就可以计算相应的标准误，并利用正态分布的值来确定找到某个值的可能性。然而，在实践中，我们必须从样本中估计均值和标准差；而t分布（表征正态分布数据的样本均值分布）与正态分布略有偏差。

##### a) 示例

由于理解如何计算该检验的t统计量和相应p值的基本原理非常重要，我将通过逐步分析一个具体示例来说明其背后的统计学原理。以100个正态分布数据为例，均值为7，标准差为3。找到距离均值0.5或更远的均值的概率是多少？*答案：示例中t检验的概率为0.057，正态分布的概率为0.054。*

- 我们有一个总体，均值为7，标准差为3。
- 从该总体中，观察者随机抽取100个样本。图8.1所示示例的样本均值为7.10，接近但不同于真实均值。样本标准差为3.12，均值的标准误为0.312。这使观察者对总体的变异性有了概念。
- 观察者知道样本均值的分布遵循t分布，均值的标准误（SEM）表征了该分布的宽度。

**图8.1 左：** 样本数据的频率直方图，以及正态拟合（蓝线）。样本均值（非常接近总体均值）用蓝色三角形表示；待检验的值用橙色三角形表示。**右：** 均值的抽样分布（t分布，自由度为n-1）。底部是样本均值的标准化值（蓝色三角形）和待检验值的标准化值（橙色三角形）。橙色阴影区域的总和，表示与橙色箭头一样极端或更极端的值，对应于p值。

- 真实均值为$x_0$（例如6.5，如图8.1左图橙色三角形所示）的可能性有多大？要找出这一点，需要将该值减去样本均值并除以标准误进行转换（图8.1右图，公式6.13）。这提供了该检验的$t$统计量（$-1.93$）。
- 相应的p值告诉我们真实均值为6.5或相对于样本均值更极端的可能性，由曲线尾部的橙色阴影区域给出：$2*CDF(t\text{-statistic}) = 0.057$，这意味着与6.5的差异刚好不显著。因子“2”源于我们必须检查两个尾部，因此该检验被称为*双尾t检验*。
- 找到6.5或更小值的概率是其一半（$p = 0.0285$）。由于在这种情况下我们只看分布的一个尾部，这被称为*单尾t检验*。

在Python中，单样本t检验的检验统计量和p值可以通过以下方式计算：

```
t, pVal = stats.ttest_1samp(data, checkValue)
```

或通过

```
result = pg.ttest(data, checkValue)
```

##### b) Pingouin

Python统计包*pingouin*——通常缩写为`pg`——旨在通过（a）提供简化的接口，以及（b）以更丰富、更有用的格式呈现结果，来简化用户的工作。我将在这里使用单样本t检验来解释该包参数检验的一些常见输出参数。

```
# Get the required packages
import numpy as np
from scipy import stats
import pingouin as pg

# Generate the data
np.random.seed(12345)
data = stats.norm(7,3).rvs(100)

# T-test with scipy.stats
ref_val = 6.5
stats.ttest_1samp(data, ref_val)
# >>> Ttest_1sampResult(statistic
#            =1.9252254884316808, pvalue=0.05707107880872914)

# T-test with pingouin
result = pg.ttest(data, ref_val)
print(result.round(3))
#           T  dof      tail  p-val       CI95%  cohen-d   BF10  power
# T-test  1.925   99  two-sided  0.057  [6.48, 7.72]  0.193  0.651  0.479
```

大多数*pingouin*程序返回的参数可以轻松访问。对于上面的示例，检验的功效可以通过`result['power']`或`result.power`获得。`pg.ttest`的返回参数可以解释如下：

- **T** 样本均值与参考值之间的差异，经SEM标准化。
- **dof** `len(data)-1`
- **tail** 默认进行双侧比较，即检查数据是否与参考值*不同*。使用`alternative = 'greater'`或`alternative = 'less'`的比较采用相应的单侧比较。
- **p-val** T值比观测值更极端的T分布下的面积。
- **CI95%** 样本均值周围的95%置信区间。由于在上面的示例中这确实包含了参考值（6.5），因此结果*不显著*。
- **cohen-d** “科恩d”，也称为*效应量*。样本均值与参考值之间的差异，经样本标准差标准化。
- **BF10** （“贝叶斯因子一零”）经典假设检验的贝叶斯替代方法。虽然贝叶斯分析比假设检验更符合我们的直觉思维，但它需要显著更好的数学技能，因此本书不会详细讨论。有关Python中贝叶斯分析的简要介绍，请参见第14章。
- **power** *检验的功效*是样本均值概率分布曲线在临界值之外的面积（图7.7中的阴影区域）。这里的分布是相对于参考值的*非中心T分布*。

由于*pingouin*相对较新，我将在下面首先介绍已建立的命令，但会尝试指出*pingouin*提供了有益替代方案的地方。

代码：`ISP_oneGroup.py`<sup>1</sup> 一组连续数据的样本分析。

#### 8.1.2 Wilcoxon符号秩和检验

如果数据不是正态分布，则不应使用单样本t检验（尽管该检验对正态性偏差相当稳健，见图6.17）。相反，我们必须使用非参数检验来检验均值。我们可以通过执行*Wilcoxon符号秩和检验*来实现。注意，与单样本t检验不同，该检验检查与零值的差异：

<sup>1</sup> <ISP2e>/08_TestsMeanValues/oneGroup/ISP_oneGroup.py.

### 8.1 样本均值的分布

表 8.1 11名健康女性每日能量摄入量及其与推荐摄入量7725 kJ的差值（忽略符号）的秩次

| 受试者 | 每日能量摄入量 (kJ) | 与7725 kJ的差值 | 差值的秩次 |
| :--- | :--- | :--- | :--- |
| 1 | 5260 | 2465 | 11 |
| 2 | 5470 | 2255 | 10 |
| 3 | 5640 | 2085 | 9 |
| 4 | 6180 | 1545 | 8 |
| 5 | 6390 | 1335 | 7 |
| 6 | 6515 | 1210 | 6 |
| 7 | 6805 | 920 | 4 |
| 8 | 7515 | 210 | 1.5 |
| 9 | 7515 | 210 | 1.5 |
| 10 | 8230 | −505 | 3 |
| 11 | 8770 | −1045 | 5 |

此方法包含三个步骤²：

1.  计算每个观测值与目标值之间的差值。
2.  忽略差值的符号，按其绝对值大小进行排序。
3.  计算所有负（或正）秩次的总和，这些秩次对应于低于（或高于）所选假设值的观测值。

在表8.1中，你可以看到一个检验偏离7725这一数值显著性的例子。负值的秩次和为3 + 5 = 8，可在相应的表格中查得其显著性。实际上，如今你的计算程序会为你完成这项工作。这个例子也展示了秩次评估的另一个特点：相等的值（此处为7515）被赋予其平均秩次（此处为1.5）。

a) Pingouin

对于非参数检验，“功效”和“BF10”值未被定义。对于此类检验，*pingouin* 会返回以下值：

**CLES**（“共同语言效应量”）从一个总体中随机选取的分数大于从另一个总体中随机选取的分数的概率（McGraw and Wong, 2022）
**RBC**（“秩双列相关”）另一种表征非正态分布连续变量效应量的方法。与CLES相关。

```
result = pg.wilcoxon(data, checkValue*np.ones_like(data))
```

² 以下描述和示例取自 Altman (1999)，表 9.2。

### 8.2 两组比较

#### 8.2.1 配对T检验

在两组之间的比较中，需要区分两种情况。第一种情况是比较同一受试者在不同时间记录的两个值。例如，比较学生刚入学时和一年级后的身高，以检查他们是否长高了（图8.2）。由于我们只关心每个受试者第一次和第二次测量之间的差异，因此该检验被称为*配对t检验*，本质上等同于对平均差值进行的单样本t检验。

因此，`stats.ttest_1samp` 和 `stats.ttest_rel` 这两个检验提供相同的结果（除了微小的数值差异）：

```
In [1]: import numpy as np
In [2]: from scipy import stats

In [3]: np.random.seed(1234)
In [4]: diffs = np.random.randn(10)+0.1
In [5]: data_1 = np.random.randn(10)*5  # dummy data
In [6]: data_2 = data_1 + diffs # same group-difference
                                # as 'diffs'

In [7]: stats.ttest_1samp(diffs, 0)
Out[7]: (-0.1246, 0.90359)

In [8]: stats.ttest_rel(data_2, data_1)
Out[8]: (-0.1246, 0.90359)
```

![](img/4c660afbaf98aaf539f6092ddd0e7e41_172_0.png)

图 8.2 配对t检验可以检测到原本不显著的差异。在此示例中，所有受试者内部的差值均为正，配对t检验得出的p值为 *p* < 0.001，而非配对t检验得出的p值为 *p* = 0.81

#### 8.2.2 独立组间的T检验

*非配对t检验*，或*两独立组t检验*，用于比较两组。一个例子是比较两种药物对两组不同患者的效果。

其基本思想与单样本t检验相同。但现在我们需要的不是均值的方差，而是两组均值之差的方差。由于*独立随机变量和（或差）的方差等于方差之和*，我们有

$$sd(\bar{x}_1 \pm \bar{x}_2) = \sqrt{\text{var}(\bar{x}_1) + \text{var}(\bar{x}_2)}$$
$$= \sqrt{\{sd(\bar{x}_1)\}^2 + \{sd(\bar{x}_2)\}^2}$$
$$= \sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}$$

其中 $\bar{x}_i$ 是第 *i* 个样本的均值，$sd(\bar{x})$ 在此表示*均值的标准误*。

```
t_statistic, pVal = stats.ttest_ind(data_1, data_2)
```

#### 8.2.3 使用Pingouin进行T检验

`scipy.stats` 中的大多数t检验都可以用 `pg.ttest` 命令替代，利用其各种输入参数：

```
# 单样本T检验
stats.ttest_1samp(data, value)
pg.ttest(data, value)

# 非配对T检验
stats.ttest_ind(data_1, data_2)
pg.ttest(data_1, data_2)

# 配对T检验
stats.ttest_rel(data_1, data_2)
pg.ttest(data_1, data_2, paired=True)
```

#### 8.2.4 两组的非参数比较：Mann-Whitney检验

如果两组的测量值不服从正态分布，我们就必须求助于非参数检验。比较两个独立组最常用的非参数检验是*Mann-Whitney(-Wilcoxon)检验*。请注意，此检验有时也被称为*Wilcoxon秩和检验*。这与*Wilcoxon符号秩和检验*不同！此检验的检验统计量通常用 *u* 表示：

```
# 使用 scipy.stats ....
u_statistic, pVal = stats.mannwhitneyu(data_1, data_2)

# ... 或使用 pingouin
results = pg.mwu(data_1, data_2)
```

代码：ISP_twoGroups.py³ 两组比较，配对与非配对。

随着廉价计算能力的出现，统计建模已成为一个蓬勃发展的领域。这也影响了经典统计分析，因为大多数问题都可以从两个角度来看待：可以提出一个统计假设，并验证或证伪该假设；或者可以建立一个统计模型，并分析模型参数的显著性。
让我以一个经典的t检验为例。

```
清单 8.1: hypothesisTests_vs_modeling.py
""" T检验与统计模型的等效性 """

# 导入标准包
import numpy as np
import scipy.stats as stats
import pandas as pd
import statsmodels.formula.api as sm

# 生成围绕 'reference' + 0.2 的正态分布数据
np.random.seed(123)
reference = 5
diffs = 0.2 + np.random.randn(100)
values = reference + diffs
diffs_df = pd.DataFrame({'diffs': diffs})  # 将diffs放入DataFrame

# t检验
(t, pVal) = stats.ttest_1samp(values, reference)  # >> p=0.048
print('The probability that the sample mean is different' +
      f' from {reference} is {pVal:5.3f}.\n')
```

³ <ISP2e>/08_TestsMeanValues/twoGroups/ISP_twoGroups.py.

```
# 等效的线性模型
result = sm.ols(formula='diffs ~ 1', data=diffs_df).fit()
print(result.summary())
```

上面代码中的命令 `random.seed(123)` 用数字123初始化随机数生成器，这确保了连续两次运行此代码会产生相同的结果。t检验的输出（$p = 0.048$）表明样本均值与参考值存在显著差异。

用统计模型来表达，我们假设样本数据与参考值之间的差异只是一个常数值。（零假设是该值等于零。）这个模型有一个参数，即一个常数值，这在公式 'diffs ~ 1' 中表示。我们可以用上面列出的Python代码找到这个参数，以及它的置信区间和许多附加信息。

重要的一行是倒数第二行，它产生了结果。其中，statsmodels函数 sm.ols（“普通最小二乘法”）检验了仅用一个偏移量（在建模语言中也称为“截距”）来描述diffs的模型。下面的结果显示，该截距为零的概率是0.048，这与t检验的结果等效。

样本均值不同于5的概率是0.048。

```
OLS Regression Results
==============================================================================
Dep. Variable:                  diffs   R-squared:                      -0.000
Model:                            OLS   Adj. R-squared:                 -0.000
Method:                 Least Squares   F-statistic:                       nan
Date:                Tue, 24 Aug 2021   Prob (F-statistic):                nan
Time:                        16:07:28   Log-Likelihood:                -153.96
No. Observations:                 100   AIC:                             309.9
Df Residuals:                      99   BIC:                             312.5
Df Model:                           0                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.2271      0.113      2.003      0.048       0.002       0.452
==============================================================================
Omnibus:                        2.725   Durbin-Watson:                   1.975
Prob(Omnibus):                  0.256   Jarque-Bera (JB):                1.734
Skew:                           0.033   Prob(JB):                        0.420
Kurtosis:                       2.358   Cond. No.                         1.00
==============================================================================
```

OLS模型的输出在第12章中有更详细的解释。这里的关键点是，通过统计模型获得的截距的t值和p值与经典t检验的结果相同。

### 8.3 多组比较

#### 8.3.1 方差分析 (ANOVA)

方差分析 (ANOVA) 的核心思想是将总方差分解为*组间*方差和*组内*方差，并检验这些分布是否符合所有组来自同一分布的零假设。用于区分不同组的变量通常被称为*因素*或*处理*（图 8.3）。

（相比之下，t 检验考察两组的均值，并检验它们是否与两组来自同一分布的假设一致。）

例如，如果我们比较三组（一组*无处理*，另一组*处理 A*，第三组*处理 B*），那么我们进行的是*单因素 ANOVA*，有时也称为*单因素方差分析*，其中*处理*是唯一的分析因素。如果我们对男性和女性进行同样的检验，那么我们进行的是*双因素*或*双因素方差分析*，其中*性别*和*处理*是两个处理因素。请注意，在 ANOVA 中，每个分析组的样本数量完全相同非常重要！（这称为*平衡 ANOVA*：平衡设计对所有因素水平的组合都有相同数量的观测值。）

由于零假设是*组间没有差异*，该检验基于将观测到的组间变异（即组间均值的差异）与观测到的个体间变异所预期的变异进行比较。这种比较采用 F 检验的一般形式来比较方差，

![](img/4c660afbaf98aaf539f6092ddd0e7e41_176_0.png)

**图 8.3** 在这两种情况下，两组之间的差异是相同的。但左侧，组内差异小于组间差异，而右侧，组内差异大于组间差异

但对于两组，t 检验会得出完全相同的结果，如代码示例 `ISP_anovaOneway.py` 所示。

单因素 ANOVA 假设所有样本都来自正态分布的总体，这些总体具有相等的方差，并且样本彼此独立。方差齐性假设可以通过 Levene 检验来验证。

ANOVA 使用传统术语。DF 表示自由度 (DF)（另见第 5.4 节），求和称为平方和 (SS)，两者之比称为均方 (MS)，平方项是偏离样本均值的偏差。通常，样本方差定义为

$$s^2 = \frac{1}{DF} \sum (y_i - \bar{y})^2 = \frac{SS}{DF}.$$ (8.2)

基本技术是将总平方和 SS 分解为与模型中使用的效应相关的分量（图 8.4）。因此，ANOVA 估计了三个样本方差：基于所有观测值偏离总均值的*总方差*（由 $SS_{Total}$ 计算），*处理方差*（来自 $SS_{Treatments}$），以及基于所有观测值偏离其相应处理均值的*误差方差*（来自 $SS_{Error}$）。处理方差基于处理均值偏离总均值的偏差，其结果乘以每个处理中的观测值数量，以考虑观测值方差与均值方差之间的差异。三个平方和的关系为

$$SS_{Total} = SS_{Error} + SS_{Treatment}$$ (8.3)

其中 $SS_{Total}$ 是偏离总均值的平方和，$SS_{Error}$ 是组内均值的平方和，$SS_{Treatment}$ 是每组与总均值之间的平方和（图 8.4）。如果零假设成立，所有三个方差估计值（公式 8.2）在抽样误差范围内是相等的。

自由度 DF 可以类似地进行分解：其中一个分量（误差分量）指定了一个卡方分布，该分布描述了相关的平方和，而如果不存在处理效应，*处理*分量也是如此。

$$DF_{Total} = DF_{Error} + DF_{Treatments}.$$ (8.4)

##### a) 示例：单因素 ANOVA

例如，取三组接受不同水平一氧化二氮通气的心脏搭桥患者的红细胞叶酸水平（$\mu g/l$）（Amess 等人，1978 年），如下方的 Python 代码示例所述。总共有 22 名患者纳入分析。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_178_0.png)

**图 8.4** 长蓝线表示所有数据的总均值。$SS_{Error}$ 描述了*组内*的变异性，而 $SS_{Treatment}$（对所有相应点求和！）描述了*组间*的变异性

ANOVA 的零假设是所有组来自同一总体。检验是否保留或拒绝此零假设可以通过以下方式进行

```python
from scipy import stats
F_statistic, pVal = stats.f_oneway(group_1, group_2, group_3)
```

其中第 $i$ 组的数据在向量 `group_i` 中。（整个程序可以在 [ISP_anovaOneway.py](ISP_anovaOneway.py) 中找到。）

*pingouin* 或 *statsmodels* 中的实现提供了更详细的 ANOVA 输出：

```python
import pandas as pd
from statsmodels.formula.api import ols
from statsmodels.stats.anova import anova_lm
import pingouin as pg

df = pd.DataFrame(data, columns)

# Pingouin
pg_results = pg.anova(data=df,
                      dv='value', between='treatment')
# Statsmodels
model = ols('value ~ C(treatment)', df).fit()
sm_results = anova_lm(model)

print('pingouin ----------------')
print(pg_results.round(4))

print('\nstatsmodels ----------------')
print(sm_results.round(4))
```

其中数值 `values` 在数组 `data` 的第一列，（分类的）组变量 `treatment` 在第二列。这将产生以下输出：

```
pingouin -----------------
      Source  ddof1  ddof2      F  p-unc    np2
0  treatment      2     19  3.7113  0.0436  0.2809

statsmodels --------------
              df      sum_sq     mean_sq      F    PR(>F)
C(treatment)  2.0  15515.7664  7757.8832  3.7113  0.0436
Residual     19.0  39716.0972  2090.3209     NaN       NaN
```

`statsmodel` 的输出可以解释如下：

- 首先计算“平方和 (SS)”。这里处理间的 SS 是 15515.88，残差的 SS 是 39716.09。总 SS 是这两个值的和。
- 均方 (MS) 是 SS 除以相应的自由度 (DF)。
- *F* 检验或*方差比检验*用于比较总偏差的因素。F 值是较大的均方值除以较小的值。（如果我们只有两组，F 值是相应 t 值的平方。参见 `ISP_anovaOneway.py`。）
- 在两个正态分布总体具有相等方差的零假设下，我们期望两个样本方差的比率服从 *F 分布*（见第 6.5 节）。根据 F 值，我们可以查找相应的 p 值。

> $$F = \frac{variance\_between\_treatments}{variance\_within\_treatments}$$
> $$F = \frac{MS_{Treatments}}{MS_{Error}} = \frac{SS_{Treatments}/(n_{groups} - 1)}{SS_{Error}/(n_{total} - n_{groups})}.$$ (8.5)

代码：`ISP_anovaOneway.py` 单因素 ANOVA 的不同方面：如何检验假设（正态性和方差齐性），计算单因素 ANOVA 的不同方法，以及证明对于两组之间的比较，单因素 ANOVA 等同于 t 检验。

#### 8.3.2 多重比较

单因素 ANOVA 的零假设是所有样本的均值相同。因此，如果单因素 ANOVA 产生显著结果，我们只知道它们*不*相同。

然而，通常我们不仅对所有样本是否相同的联合假设感兴趣，而且还想知道哪些样本对的等值假设被拒绝。在这种情况下，我们同时进行多个检验，每对样本进行一次检验。（通常，这是用 t 检验完成的。）

这些检验有时被称为*事后分析*。在实验设计和分析中，事后分析（来自拉丁语 post-hoc，“在此之后”）是指在实验结束后查看数据，寻找事先未指定的模式。这里就是这种情况，因为 ANOVA 的零假设是组间没有差异。

这导致了一个*多重检验问题*：由于我们进行了多个比较检验，我们应该补偿即使零假设为真也可能得到显著结果的风险。这可以通过校正 p 值来实现。我们有多种选择：

- Tukey HSD 检验
- Bonferroni 校正
- Holms 校正
- ... 以及其他 ...

##### a) Tukey 检验

*Tukey 检验*，有时也称为 Tukey *诚实显著差异检验 (HSD)* 方法，控制多重比较中的 I 类错误率，通常被认为是一种可接受的技术。它基于一个我们尚未遇到的统计量，即*学生化极差*，通常用变量 q 表示。从数字列表 $x_1, ..., x_n$ 计算的*学生化极差*由下式给出

$$q_n = \frac{\max\{x_1, \dots x_n\} - \min\{x_1, \dots x_n\}}{s}$$

其中 $s$ 是样本标准差。在 Tukey HSD 方法中，样本 $x_1, ..., x_n$ 是均值的样本，$q$ 是基本检验统计量。它可以用作事后分析，在拒绝所有组来自同一总体（即所有均值相等）的零假设后，检验哪些两组均值之间存在显著差异（成对比较）（图 8.5）。

## 8.3.2 比较多个组的均值

![](img/4c660afbaf98aaf539f6092ddd0e7e41_181_0.png)

图 8.5 比较多个组的均值——此处为三种不同的处理选项

**代码：ISP_multipleTesting.py。** 该脚本提供了一个比较三种处理的示例。

##### b) Bonferroni 校正

Tukey 学生化极差检验（HSD）是一种专门用于比较所有 *k* 个独立样本对的检验。我们也可以对所有样本对运行 t 检验，计算 p 值，并应用针对多重检验问题的 p 值校正方法之一。最简单——同时也是非常保守——的方法是将所需的 p 值除以我们进行的检验次数（*Bonferroni 校正*）。例如，如果你进行了 4 次比较，你检验显著性时不是在 *p* = 0.05，而是在 *p* = 0.05/4 = 0.0125。

虽然 Python 中没有内置多重检验，但你可以使用 *statsmodels* 包完成多种多重检验校正：

```
In [7]: from statsmodels.stats.multitest import multipletests

In [8]: multipletests([.05, 0.3, 0.01], method='bonferroni')
Out[8]:
(array([False, False,  True]),
array([ 0.15,  0.9 ,  0.03]),
0.0170,
0.0167)
```

##### c) Holm 校正

Holm 调整，有时也称为 *Holm-Bonferroni 方法*，它依次将最低的 p 值与一个逐次检验递减的 I 类错误率进行比较。例如，如果你有三个组（因此有三次比较），这意味着第一个 p 值在 0.05/3 水平（0.017）上检验，第二个在 0.05/2 水平（0.025）上检验，第三个在 0.05/1 水平（0.05）上检验。正如 Holm（1979）所述：“除了微不足道且无趣的情况外，序贯拒绝的 Bonferroni 检验 [即 Holm-Bonferroni 方法] 拒绝错误假设的概率严格更大，因此它应该在通常应用经典 Bonferroni 检验的所有场合取而代之。”

#### 8.3.3 Kruskal–Wallis 检验

当我们比较 *两个* 组时，如果数据正态分布，我们使用 *t 检验*，否则使用非参数的 *Mann-Whitney 检验*。

对于 *三个或更多* 组，分析从检查正态性和 *Levene 检验*（检查变量是否可比）开始。如果满足条件，可以继续进行 *方差分析（ANOVA）检验*；如果不满足，则必须使用 *Kruskal–Wallis 检验*。对于通过 Kruskal-Wallis 检验后的成对多重事后比较，我建议使用 [scikit-posthocs](https://scikit-posthocs.readthedocs.io/) 包。

**代码：`ISP_kruskalWallis.py`** Kruskal-Wallis 检验示例（用于非正态分布数据）。

#### 8.3.4 双因素方差分析

与单因素方差分析相比，双因素方差分析增加了一个新元素。我们不仅可以查看每个因素是否显著；我们还可以检查因素的 *交互作用* 是否对数据分布有显著影响。让我们以一项研究为例，该研究调查了超声胎儿头围数据的可重复性，由四名观察者对三名胎儿进行头围测量。

对这些数据实现双因素方差分析最优雅的方式是使用 *statsmodels*：

```
# Import standard packages
import numpy as np
import pandas as pd
import pingouin as pg

# additional packages
from statsmodels.formula.api import ols
from statsmodels.stats.anova import anova_lm
```

```
# Get the data
inFile = 'altman_12_6.txt'
data = np.genfromtxt(inFile, delimiter=',')

# Bring them in DataFrame-format
df = pd.DataFrame(data, columns=['hs', 'fetus', 'observer'])

# Use ANOVA with interaction, either with statsmodels ...
formula = 'hs ~ C(fetus) + C(observer) + C(fetus):C(observer)'
lm = ols(formula, df).fit()
sm_results = anova_lm(lm)

# ... or with pingouin
pg_results = pg.anova(dv='hs', between=['fetus', 'observer'], data=df)

print(sm_results.round(4))
```

这将产生以下结果：

| | df | sum_sq | mean_sq | F | PR(>F) |
|---|---|---|---|---|---|
| C(fetus) | 2 | 324.00 | 162.00 | 2113.10 | 0.000 |
| C(observer) | 3 | 1.19 | 0.39 | 5.21 | 0.0065 |
| C(fetus):C(observer) | 6 | 0.56 | 0.09 | 1.22 | 0.3296 |
| Residual | 24 | 1.84 | 0.07 | NaN | NaN |

用文字描述：虽然——正如预期——不同的胎儿在头围大小上显示出高度显著的差异（$p < 0.001$），但观察者的选择也有显著影响（$p < 0.05$）。然而，没有任何单个观察者对任何单个胎儿的测量出现显著偏差（$p > 0.05$）。

**代码：ISP_anovaTwoway.py** 双因素方差分析（ANOVA）。

#### 8.3.5 三因素方差分析

对于超过两个因素的情况，建议使用 *统计建模* 进行数据分析（参见第 12 章）。然而，与所有统计数据分析一样，首先应该对数据进行可视化检查。*Seaborn* 使这变得相当简单。图 8.6 显示了例如在（休息/步行/跑步）（1/15/30）分钟后的心率，分为两组，他们食用不同的饮食。

```
import matplotlib.pyplot as plt
import seaborn as sns
```

![](img/4c660afbaf98aaf539f6092ddd0e7e41_184_0.png)

图 8.6 三因素方差分析

```
sns.set(style="whitegrid")

df = sns.load_dataset("exercise")

sns.factorplot("time", "pulse", hue="kind", col="diet",
               data=df, hue_order=["rest", "walking", "running"],
               palette="YlGnBu_d", aspect=.75).despine(left=True)
plt.show()
```

#### 8.3.6 Friedman 检验

用于比较两组以上配对数据的秩检验是 *Friedman 检验*。
Friedman 检验的一个应用示例：十名专业钢琴演奏者被蒙上眼睛，要求他们评判三架不同钢琴的质量。每位演奏者以 1-10 分制对每架钢琴进行评分（1 为最低可能分数，10 为最高可能分数）。零假设是三架钢琴的评分相同。为了检验零假设，对十名钢琴演奏者的评分使用了 Friedman 检验。
值得一提的是，在一篇博客中，Thom Baguley 建议，在单因素重复测量方差分析不适用的情况下，秩转换后进行方差分析将提供比 Friedman 检验更稳健且统计功效更高的检验（http://www.r-bloggers.com/beware-the-friedman-test/）。

### 8.4 总结：为组间比较选择正确的检验

当我们有单变量数据和两个组时，我们可以问：“它们不同吗？”假设检验提供了答案：如果数据正态分布，则使用 t 检验；否则使用 Mann-Whitney 检验。

那么当我们有超过两个组时会发生什么？
要回答“它们不同吗？”这个问题，对于超过两个组的情况，我们必须从检查正态性和使用 Levene 检验检查方差相等性开始。如果满足条件，我们继续进行方差分析（ANOVA）检验。如果不满足此条件，则必须使用 Kruskal-Wallis 检验。如果这些检验表明必须拒绝零假设，则必须使用事后检验来找出哪些组之间存在显著差异。

如果我们有配对数据该怎么办？
如果我们有两组的配对数据，并且差值不是正态分布的，我们可以使用 Wilcoxon 符号秩和检验。用于比较两组以上配对数据的秩检验是 *Friedman 检验*（表 8.2）。

##### 假设示例

- **2 组，名义型** 男性/女性，蓝眼睛/深色眼睛。例如，“女性比男性更频繁地拥有蓝眼睛吗？”
- **2 组，名义型，配对** 两个实验室，血液样本分析。例如，“实验室 1 的血液分析是否比实验室 2 的分析显示更多感染？”
- **1 组，有序型** 巨行星的顺序。例如，“在我们的太阳系中，巨行星在行星序列中是否比平均位置更靠外？”

表 8.2 针对名义型和有序型数据的统计问题的典型检验。请注意，将一组与固定值进行比较的检验与比较两组配对样本的检验相同。名义型数据的检验将在下一章详细讨论。

| 比较的组 | 独立样本 | 配对样本 |
| :--- | :--- | :--- |
| **名义型数据** | | |
| 2 | Fisher 精确检验，或卡方检验（也适用于 >2 组） | McNemar 检验 |
| **有序型数据** | | |
| 1 | Wilcoxon 符号秩和检验 | – |
| 2 | Mann-Whitney U 检验 | Wilcoxon 符号秩和检验 |
| 3 或更多 | Kruskal-Wallis 检验 | Friedman 检验 |
| **连续型数据** | | |
| 1 | 单样本 t 检验，或 Wilcoxon 符号秩和检验 | – |
| 2 | Student's t 检验，或 Mann-Whitney 检验 | 配对 t 检验，或 Wilcoxon 符号秩和检验 |
| 3 或更多 | 方差分析或 Kruskal-Wallis 检验 | 重复测量方差分析或 Friedman 检验 |

### 8.5 练习

1.  **单组或双组**
    -   **单样本均值t检验** 和 **Wilcoxon符号秩和检验**
        11名健康女性的每日能量摄入量为 [5260., 5470., 5640., 6180., 6390., 6515., 6805., 7515., 7515., 8230., 8770.] kJ。
        这个值与推荐值7725有显著差异吗？
    -   **独立样本t检验**
        在一家诊所，15名“懒惰”患者的体重为 [76, 101, 66, 72, 88, 82, 79, 73, 76, 85, 75, 64, 76, 81, 86.] kg，15名“运动型”患者的体重为 [64, 65, 56, 62, 59, 76, 66, 82, 91, 57, 92, 80, 82, 67, 54] kg。
        “懒惰”患者是否显著更重？
    -   **正态性检验**
        这两组数据是否服从正态分布？
    -   **Mann–Whitney检验**
        如果使用Mann–Whitney检验，“懒惰”患者是否仍然更重？
2.  **多组**
    -   给出一个双因素方差分析的具体例子。

以下示例取自AJ Dobson所著的一本非常好但有些高深的书《广义线性模型导论》：

-   **获取数据**
    文件 *Data/data_others/Table 6.6 Plant experiment.xls*（也可在 [https://github.com/thomas-haslwanter/statsintro-python-2e/tree/master/data](https://github.com/thomas-haslwanter/statsintro-python-2e/tree/master/data) 找到）包含一项植物在三种不同生长条件下进行的实验数据。将数据读入Python。提示：使用 *xlrd* 模块。
-   **执行方差分析**
    这三组数据有差异吗？
-   **多重比较**
    使用Tukey检验，哪些配对之间存在差异？
-   **Kruskal–Wallis检验**
    使用非参数检验会得到不同的结果吗？

## 第9章
分类数据的检验

在数据样本中，落入特定组别的数据数量称为*频数*，因此分类数据分析就是*频数分析*。当比较两个或更多组别时，数据通常以*频数表*（有时也称为*列联表*）的形式呈现。例如，表9.1给出了受试者为男性或女性*依从*下的左/右利手人数。

如果我们只有一个*因素*（即只有一行的表格），分析选项就有些有限（第9.2.1节）。相比之下，存在多种统计检验用于分析频数表：

**卡方检验** 这是最常见的类型。它是一种假设检验，用于检查频数表（例如表9.1）中各个单元格的条目是否都来自同一分布。换句话说，它检验零假设 $H_0$：结果与其所在的行或列无关。备择假设 $H_a$ 未指定关联类型，因此需要仔细关注数据才能正确解释检验提供的信息。

**Fisher精确检验** 卡方检验是近似的，而*Fisher精确检验*是一种精确检验。它在计算上比卡方检验更昂贵和复杂，最初仅用于小样本量。然而，总的来说，它现在是更可取的检验方法。

**McNemar检验** 这是针对2 × 2表格的*配对检验*。例如，如果你想查看两位医生在检查（相同的）患者是否适合工作时是否得到可比的结果，你会使用此检验。

**Cochran Q检验** Cochran Q检验是McNemar检验在相关样本上的扩展，它提供了一种检验三个或更多匹配/配对频数或比例集之间差异的方法。例如，如果你有完全相同的样本由三个不同的实验室分析，并且你想检查结果在统计上是否等效，你会使用此检验。

表9.1 频数表示例

| | 右利手 | 左利手 | 总计 |
|---|---|---|---|
| 男性 | 43 | 9 | 52 |
| 女性 | 44 | 4 | 48 |
| 总计 | 87 | 13 | 100 |

### 9.1 比例与置信区间

如果我们有一个样本组数据，我们可以检查该样本是否代表标准总体。为此，我们需要知道标准总体中该特征的比例 $p$。一个特征在 $n$ 个人的组中出现的情况由二项分布描述，其 $均值 = p * n$。具有此特征的样本的标准误由下式给出（另见表6.1）

$$se(p) = \sqrt{p(1-p)/n}$$

相应的95%置信区间为

$$ci = 均值 \pm se * t_{n,0.025}.$$

其中 $t_{n,0.025}$ 可以计算为t分布在0.025值处的逆生存函数（ISF）。如果数据落在这个置信区间之外，它们就*不*代表总体。

#### 9.1.1 解释

看似简单的公式9.1实际上比初看起来更复杂：
如果我们有来自二项分布 $B(k, p)$ 的 $n$ 个独立样本，其样本均值的方差为

$$\text{var}\left(\frac{1}{n}\sum_{i=1}^{n}X_i\right) = \frac{1}{n^2}\sum_{i=1}^{n}\text{var}(X_i) = \frac{n\text{ var}(X_i)}{n^2} = \frac{\text{var}(X_i)}{n} = \frac{kpq}{n}$$

其中 $q = 1 - p$。这是因为

1.  对于任何随机变量 $X$ 和任何常数 $c$，$\text{var}(cX) = c^2\text{var}(X)$。
2.  独立随机变量之和的方差等于方差之和。

样本均值 $\bar{X}$ 的标准误是方差的平方根：$\sqrt{\frac{kpq}{n}}$。
因此，

-   当 $k = n$ 时，我们得到 $se = \sqrt{pq}$。
-   当 $k = 1$，且二项变量仅为伯努利试验时，标准误由 $se = \sqrt{\frac{pq}{n}}$ 给出。

#### 9.1.2 示例

例如，让我们看看乳腺癌的发病率和死亡率，并尝试回答以下两个问题：在上奥地利应用科技大学（“FH”）的学生中，我们每年应该预期有多少乳腺癌病例？以及在FH的女性学生中，最终有多少人可能会死于乳腺癌？

我们知道：

-   上奥地利应用科技大学约有5000名学生，其中约一半是女性。
-   乳腺癌主要影响女性。
-   20-30岁年龄组的乳腺癌*发病率*约为10，其中*发病率*通常定义为每年每100,000人中的新发病例数。
-   3.8%的女性死于癌症。

根据这些信息，我们可以获得以下计算参数：

-   $n = 2'500$
-   $p_{incidence} = 10/100'000$
-   $p_{mortality} = 3.8/100$。

乳腺癌发病率的95%置信区间为[-0.7, 1.2]，死亡人数的置信区间为[76, 114]。因此，我们预期每年最有可能没有或有一名FH学生被诊断出乳腺癌，但当前的女性学生中最终会有76至114人死于这种疾病。

### 9.2 使用频数表的检验

如果数据可以组织成一组类别，并且以*频数*（即每个类别中的样本总数，而非百分比）给出，那么本节描述的检验适用于数据分析。

这些检验中有许多分析的是*与期望值的偏差*。由于卡方分布表征了数据的变异性（换句话说，它们与均值的偏差），因此许多检验都涉及此分布，并相应地称为*卡方检验*。

## 9 类别数据的检验

表 9.2 表 9.1 对应的*期望值*

| | 右利手 | 左利手 | 总计 |
|---|---|---|---|
| 男性 | 45.2 | 6.8 | 52 |
| 女性 | 41.8 | 6.2 | 48 |
| 总计 | 87 | 13 | 100 |

表 9.3 以原始数据形式表示的数据；*id* 表示*受试者编号*

| Id | 性别 | 利手性 |
|---|---|---|
| 0 | 男性 | 右 |
| 1 | 女性 | 左 |
| 2 | 女性 | 右 |
| 3 | 男性 | 右 |
| 4 | 女性 | 左 |
| : | : | : |

当 $n$ 是表中包含的观测总数时，双向表中每个单元格的期望值为（表 9.2）

$$expectedFrequency = \frac{RowTotal * ColumnTotal}{n} . \quad (9.2)$$

假设我们观测到绝对频数 $o_i$ 和期望绝对频数 $e_i$。在零假设下，所有数据来自同一总体，检验统计量

$$V = \sum_i \frac{(o_i - e_i)^2}{e_i} \approx \chi_f^2 \quad (9.3)$$

服从自由度为 $f$ 的卡方分布。$^1$ $i$ 可以表示一个从 $1, ..., f$ 的简单索引，或者一个从 $(1, ..., 1)$ 到 $(f_1, ..., f_n)$ 的多重索引 $(i_1, ..., i_n)$，且 $f = \sum_{i=1}^n f_i$。

一些分析程序要求输入数据不是频率表格式，而是对应于原始数据的格式。例如，表 9.1 中左利手和右利手的男性和女性数据将表示为（表 9.3）

$^1$ 公式 9.3 中的统计量也称为*皮尔逊卡方统计量*，实际上只是用于类别数据的*幂散度族统计量*之一。*pingouin* 命令 `pg.chi2_independence` 的输出也提供了该族中许多其他统计量的访问。

表 9.4 以原始数据形式表示的数据，组别采用数值表示

| Id | 性别 | 利手性 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 1 | 1 |
| 2 | 1 | 0 |
| 3 | 0 | 0 |
| 4 | 1 | 1 |
| : | : | : |

等效地，类别值可以用整数表示：男性/女性 → 0/1，右/左 → 0/1。对于两个以上的变量，应使用所谓的类别变量“虚拟编码”。²

一个将频率表（例如表 9.1）转换为相应整数格式（表 9.4）的 Python 函数可以在 `ISP_compGroups.py` 中找到（参见函数 `ISP_compGroups.frequency2events`，链接在本节末尾）。

#### 9.2.1 单向卡方检验

例如，假设你和朋友去徒步旅行。每天晚上，你抽签决定谁洗碗。但在旅行结束时，你似乎做了大部分工作：

| 你 | Peter | Hans | Paul | Mary | Joe |
|---|---|---|---|---|---|
| 10 | 6 | 5 | 4 | 5 | 3 |

你怀疑有人作弊，并计算这种分布是偶然出现的可能性有多大。期望频数

$$expectedFrequency = \frac{n_{total}}{n_{people}}$$ (9.4)

是 5.5。这种分布是偶然出现的概率是

```
V, p = stats.chisquare(data)
print(p)
>>> 0.3731
```

换句话说，你做了很多洗碗工作真的可能是偶然的！

² https://www.statsmodels.org/stable/examples/notebooks/generated/contrasts.html.

#### 9.2.2 卡方列联检验

当数据可以排列成行和列时，我们可以检查各列中的数字是否取决于行值。因此，这个检验有时被称为*列联检验*。使用表 9.1 中的例子，如果女性比男性更倾向于左利手，那么比例 $\frac{left\text{-}handed}{right\text{-}handed}$ 将取决于行，并且女性的该比例会大于男性。

卡方列联检验基于一个检验统计量，该统计量衡量观测数据与在“无关联”零假设下（例如表 9.2）预期值之间的差异。

##### a) 卡方列联检验的假设

如果满足以下条件，检验统计量 $V$ 近似服从 $\chi^2$ 分布：

- 对于所有绝对期望频数 $e_i$，满足：$e_i \geq 1$，并且
- 对于至少 80% 的绝对期望频数 $e_i$，满足：$e_i \geq 5$。

对于小样本量，应针对使用连续卡方分布而频率根据定义是整数所引起的一些偏差进行校正。这种校正被称为*耶茨校正*。

##### b) 自由度

自由度（DOF）可以通过可以自由选择的绝对观测频数的数量来计算。例如，一个 $2 \times 2$ 表，其侧边和底部有总和，只需要填充一个单元格，其他单元格可以通过减法得出。通常，一个具有 $r$ 行和 $c$ 列的 $r \times c$ 表具有

$$df = (r - 1) \times (c - 1)$$

自由度。我们知道绝对期望频数的总和是

$$\sum_i o_i = n.$$

我们可能需要从自由度中减去需要从样本中估计的参数数量，因为这意味着观测频数之间存在进一步的关系。

表 9.5 2 × 2 频率表的一般结构

| | B | | 总计 |
|---|---|---|---|
| | 0 | 1 | |
| A | 0 | a | b | a+b |
| | 1 | c | d | c+d |
| 总计 | | a+c | b+d | N=a+b+c+d |

##### c) 示例 1

Python 命令 `stats.chi2_contingency` 返回以下列表：(χ²值, p值, 自由度, 期望值)。

```
data = np.array([[43, 9],
                 [44, 4]])
V, p, dof, expected = stats.chi2_contingency(data)
print(p)
>>> 0.3004
```

对于表 9.1 中的示例数据，结果是 (χ² = 1.1, p = 0.3, df = 1)。换句话说，没有迹象表明男性和女性在左利手与右利手方面存在差异。

**注意：** 这些值假设使用默认设置，即使用*耶茨校正*。如果不进行此校正，即使用公式 9.3，结果是 χ² = 1.8, p = 0.18。

##### d) 示例 2

卡方检验可用于生成一个“快速粗略”的正态性检验，例如

*H₀*：随机变量 *X* 对称分布，对比
*H₁*：随机变量 *X* 不对称分布。

我们知道，在对称分布的情况下，算术平均值 x̄ 和中位数应该大致相同。因此，检验这个假设的一个简单方法是计算有多少观测值小于平均值（n₋）以及有多少观测值大于算术平均值（n₊）。如果平均值和中位数相同，那么 50% 的观测值应小于平均值，50% 应大于平均值。成立

$$V = \frac{(n_- - n/2)^2}{n/2} + \frac{(n_+ - n/2)^2}{n/2} \approx \chi^2_1.$$

(9.7)

##### e) 评论

卡方检验是一种纯粹的假设检验。它告诉你观测到的频率是否可能是从单个总体中随机抽样选择的结果。卡方检验使用了许多不同的表达式，这是由于公式的原始推导（在计算机普及之前的时代）。诸如 2 × 2 *表*、*r-c 表*或*卡方列联检验*等表达式都指的是频率表，通常使用卡方检验进行分析。

#### 9.2.3 费舍尔精确检验

如果 80% 的单元格期望值至少为 5 的要求未得到满足，则应使用*费舍尔精确检验*。该检验基于观测到的行和列总和。该方法包括评估与所有可能的 2 × 2 表相关的概率，这些表具有与观测数据相同的行和列总和，并假设零假设（即行和列变量无关）为真。在大多数情况下，费舍尔精确检验优于卡方检验。但在强大的计算机出现之前，它并不实用。你应该在频率表中大约有 10-15 个单元格时使用它。它被称为“精确”，是因为偏离零假设的显著性可以精确计算，而不是依赖于随着样本量增长到无穷大时才变得精确的近似值，就像许多统计检验那样。

在使用该检验时，你必须决定是使用单尾检验还是双尾检验。前者寻找找到与观测值一样极端或更极端的分布的概率。后者（在 Python 中是默认设置）也考虑了相反方向的极端表。

> **注意：** Python 命令 `stats.fisher_exact` 默认返回*找到与观测值一样极端或更极端的值*的 p 值。根据 Altman (1999)，这是一个合理的方法，尽管并非所有统计学家都同意这一点。

##### 示例：“一位女士品茶”

³R. A. Fisher 是现代统计学的奠基人之一。他早期的实验之一，也许是最著名的，是检验一位英国女士的声称，即她能分辨出牛奶是先于茶倒入还是后于茶倒入。以下是对这个看似微不足道的事件的记述，它对现代统计学的历史产生了最深远的影响，因此，可以说，对现代定量科学也产生了影响（Box 1978）（图 9.1）。

在他来到 Rothamstead 后不久，他的出现就将一个普通的茶歇时间变成了一个历史性的事件。那是一个下午，他从茶壶里倒了一杯茶，递给他旁边的女士，B. Muriel Bristol 博士，一位藻类学家。她拒绝了，说她更喜欢先倒入牛奶的茶。“胡说，”Fisher 笑着回答，“肯定没什么区别。”但她坚持说，当然有区别。就在他们身后，一个声音建议道：“让我们测试一下她。”那是 William Roach，不久之后他将与 Bristol 小姐结婚。他们立即开始了实验的准备工作，Roach 协助准备茶杯，并欣喜地发现 Bristol 小姐正确地辨别出了足够多的先倒入茶的杯子，足以证明她的观点。

³ 改编自 D. Nolan 和 T. Speed 的《Stat Labs: Mathematical statistics through applications》，Springer-Verlag，纽约，2000。

布里斯托尔小姐的个人胜利从未被记录下来，也许费舍尔当时对即兴的实验过程并不满意。然而，可以肯定的是，即使他在折叠桌旁构思并进行实验，旁观者无疑也对结果各执一词时，他也在深入思考实验引发的问题。

这个实验真正的科学意义在于这些问题。这些是，在考虑偶然细节之前，设计实验前必须考虑的问题。我们将这些问题视为与“女士品茶”相关，但你可以想象这些问题如何适应不同的情况。

- *对于温度、甜度等的随机变化应该如何处理？* 理想情况下，人们希望除了先倒牛奶还是先倒茶的顺序外，所有茶杯都完全相同。但永远不可能控制茶杯之间所有可能的差异。如果我们无法控制这些变化，那么我们能做的最好的——我们确实是指“最好的”——就是通过随机化。
- *测试中应该使用多少个茶杯？它们应该成对吗？茶杯应该以什么顺序呈现？* 这里的关键思想是，茶杯的数量和顺序应该让受试者有充分的机会证明其能力，并防止欺诈者轻易成功正确区分所有茶杯的倾倒顺序。
- *从完美得分或有一个或多个错误的得分中可以得出什么结论？* 如果这位女士无法区分不同的倾倒顺序，那么仅凭猜测，她正确判断所有测试茶杯的可能性应该极低。同样，如果她确实具备区分倾倒顺序的技能，那么要求她不出错以将其能力与纯粹猜测者区分开来可能是不合理的。

费舍尔描述并被许多其他人讲述为“女士品茶”实验的实际情景如下。

- 对于每一杯茶，我们记录实际倾倒的顺序和这位女士所说的顺序。我们可以用这样的表格来总结结果：

| | 实际倾倒顺序 | | 总计 |
|---|---|---|---|
| | 先茶 | 先奶 | |
| 女士说 | 先茶 | a | b | a + b |
| | 先奶 | c | d | c + d |
| 总计 | | a + c | b + d | n |

这里 $n$ 是制作的茶杯总数。先倒茶的茶杯数量是 $a + c$，这位女士将其中 $a + b$ 杯归类为先茶。理想情况下，如果她能尝出区别，计数 $b$ 和 $c$ 应该很小。另一方面，如果她真的无法分辨，我们预期 $a$ 和 $c$ 大致相同。

- 假设现在为了测试这位女士的能力，准备了8杯茶，4杯先茶，4杯先奶，并告知她实验设计（有4杯先奶和4杯先茶）。同时假设茶杯以随机顺序呈现给她。她的任务是识别出4杯先奶和4杯先茶。这个设计将上表中的行和列总计固定为各4。即，

$$a + b = a + c = c + d = b + d = 4.$$

在这些约束下，当 $a, b, c, d$ 中任何一个被指定时，其余三个被唯一确定：

$$b = 4 - a, \quad c = 4 - a, \quad \text{and} \quad d = a.$$

一般来说，对于这种设计，无论提供多少杯茶（$n$），行总计 $a + b$ 将等于 $a + c$，因为受试者知道有多少杯是“先茶”（或一种相对于另一种）。所以一旦 $a$ 给定，其他三个计数就被确定了。

- 我们可以通过随机化茶杯的呈现顺序来测试这位女士的辨别能力（如果有的话）。如果我们认为她没有辨别能力，那么顺序的随机化使得她选择的4杯作为先茶等可能地是8杯中的任意4杯。有 $\binom{8}{4} = 70$（在Python中由 `scipy.misc.comb(8, 4, exact=True)` 给出）种可能的方式将8杯中的4杯归类为“先茶”。如果受试者没有能力区分两种制备，那么通过随机化，这70种方式中的每一种都是等可能的。只有70种方式中的一种会导致完全正确的分类。所以没有辨别能力的人有1/70的机会不出错。

- 事实证明，如果我们假设她没有辨别能力，那么正确分类为先茶的数量（表中的“a”）服从“超几何”概率分布（在Python中为 hd=stats.hypergeom(8, 4, 4)，见第6.2.4节）。“a”有5种可能性：0, 1, 2, 3, 4，相应的概率（以及计算概率的Python命令）如下表所示。

| 正确判断的数量 | Python命令 | 概率 |
| :--- | :--- | :--- |
| 0 | hd.pmf(0) | 1/70 |
| 1 | hd.pmf(1) | 16/70 |
| 2 | hd.pmf(2) | 36/70 |
| 3 | hd.pmf(3) | 16/70 |
| 4 | hd.pmf(4) | 1/70 |

- 利用这些概率，我们可以计算检验假设“这位女士无法区分两种制备”的p值。回想一下，p值是在原假设下观察到与观测结果一样极端或更极端结果的概率。如果她全部判断正确，p值是1/70；如果她犯了一个错误（3次正确判断），那么p值是1/70 + 16/70 ~ 0.24。

上述检验被称为“费舍尔精确检验”，其实现非常简单：

```
odds_ratio, p = stats.fisher_exact(obs, alternative='greater')
```

其中 *obs* 是包含观测值的矩阵。

#### 9.2.4 麦克尼马尔检验

在统计学中，麦克尼马尔检验是一种用于配对名义数据的统计检验。它应用于具有二分特征（“0/1”）的2 × 2列联表，其中受试者是匹配对。尽管麦克尼马尔检验在表面上类似于分类关联检验（例如2 × 2卡方检验或2 × 2费舍尔精确概率检验），但它做的事情完全不同。关联检验考察的是表格单元格之间存在的关系。麦克尼马尔检验考察的是由表格边际总和得出的比例之间的差异（见表9.5）：p_A = (a + b)/N 和 p_B = (a + c)/N。麦克尼马尔检验中的问题是：这两个比例 p_A 和 p_B 是否有显著差异？它得到的答案必须考虑到这两个比例不是独立的这一事实。p_A 和 p_B 的相关性是由于两者都包含了表格左上角单元格中的数量。

麦克尼马尔检验可以用于，例如，患者作为自身对照的研究，或具有“前后”设计的研究。或者换句话说：与卡方检验相比，*相同*的受试者/部分被分类在行和列中。

##### 示例

在以下示例中，研究人员试图确定一种药物对特定疾病是否有影响。表格中给出了个体计数，其中行是治疗前的诊断（疾病：存在或不存在），列是治疗后的诊断。该检验要求相同的受试者包含在前后测量中（匹配对）（表9.6）。

在这个例子中，“边际同质性”的原假设意味着治疗没有效果。根据上述数据，带有耶茨连续性校正的麦克尼马尔检验统计量为

$$\chi^2 = \frac{(|b - c| - correctionFactor)^2}{b + c}$$

其中 $\chi^2$ 服从自由度为1的卡方分布。对于小样本量，*校正因子* 应为0.5（*耶茨校正*）或1.0（*爱德华兹校正*）。（对于 $b + c < 25$，应进行二项式计算，实际上，大多数软件包在所有情况下都简单地进行二项式计算，因为这样结果在所有情况下都是精确检验。）使用耶茨校正，我们得到

$$\chi^2 = \frac{(|121 - 59| - 0.5)^2}{121 + 59}.$$

得到的值是21.01，这在原假设（$p_b = p_c$）所暗示的分布下是极不可能的。因此，该检验提供了强有力的证据来拒绝无治疗效果的原假设。

**表9.6** 麦克尼马尔检验：示例

| | 治疗后：存在 | 治疗后：不存在 | 总计 |
|---|---|---|---|
| 治疗前：存在 | 101 | 121 | 222 |
| 治疗前：不存在 | 59 | 33 | 92 |
| 总计 | 160 | 154 | 314 |

要在Python中实现McNemar检验，请使用

```python
from statsmodels.stats.contingency_tables import mcnemar

obs = [[a, b], [c, d]]
chi2, p = mcnemar(obs)
```

其中*obs*再次代表观测矩阵。

#### 9.2.5 Cochran's Q 检验

Cochran's Q 检验是McNemar检验的扩展。它提供了一种检验三个或更多匹配频率集之间差异的方法。例如，如果你有完全相同的样本由三个不同的实验室分析，并且你想检查结果在统计上是否等效，你就会使用这个检验。

与McNemar检验类似，Cochran's Q 检验是一种假设检验，其中响应变量只能取两个可能的结果（编码为0和1）。它是一种非参数统计检验，用于验证*k*个处理是否具有相同的效果。Cochran's Q 检验不应与*Cochran's C 检验*混淆，后者是一种方差离群值检验。

##### 示例

12名受试者被要求执行3项任务。每项任务的结果是*成功*或*失败*。结果编码为0表示*失败*，1表示*成功*。在示例中，受试者1在任务2中成功，但在任务1和3中失败（见表9.7）。

表9.7 Cochran's Q 检验：12名受试者在3项任务中的成功或失败

| 受试者 | 任务1 | 任务2 | 任务3 |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 |
| 2 | 1 | 1 | 1 |
| 3 | 0 | 0 | 0 |
| 4 | 1 | 0 | 0 |
| 5 | 0 | 1 | 1 |
| 6 | 0 | 0 | 0 |
| 7 | 1 | 1 | 0 |
| 8 | 0 | 1 | 0 |
| 9 | 0 | 1 | 0 |
| 10 | 0 | 1 | 0 |
| 11 | 0 | 1 | 0 |

Cochran's Q 检验的原假设是变量之间没有差异。如果计算出的概率$p$低于所选的显著性水平，则拒绝原假设，并可以得出结论：至少两个变量中的比例彼此显著不同。对于我们的示例（表9.7），数据分析得出*Cochran's Q* = 8.6667，显著性$p$ = 0.013。换句话说，三项任务中至少有一项比其他任务更容易或更难。

要在Python中实现Cochran's Q 检验，请使用

```python
from statsmodels.stats.contingency_tables import cochrans_q

q_stat, p = cochrans_q(obs)
```

代码：*ISP_compGroups.py*<sup>4</sup> 分类数据分析，使用*scipy*、*statsmodels*和*pingouin*：一旦选择了正确的检验，计算步骤就很简单。请注意，由于*pingouin*需要稍有不同的输入格式，因此此模块中也提供了所需的转换函数。

### 9.3 练习

#### 1. Fisher精确检验——茶实验

在一次聚会上，一位女士声称她能分辨出一杯茶是先加茶还是先加奶。Fisher提议给她八杯茶，每种四杯，随机排列。然后可以问她，她答对的数量纯属偶然的概率是多少。

实验为这位女士提供了8杯随机排列的茶——4杯是先加奶准备的，4杯是先加茶准备的。她需要选出用一种方法准备的4杯茶。（这为这位女士提供了通过比较来判断茶杯的优势。）

原假设是这位女士没有这种能力。（在真实的历史实验中，这位女士八杯全对。）

- 计算如果这位女士在四对中答对了三对，她的说法是否得到支持。
  （正确答案：否。如果她答对了三对，那么随机选择“三对或更多”的概率是0.243。如果我们设定拒绝阈值为0.05，她需要全部答对。）

<sup>4</sup> <ISP2e>/09_TestsCategoricalData/compGroups/ISP_compGroups.py.

#### 2. 卡方列联检验（1自由度）

一项关于新药对心率影响的测试得出了以下结果：

| | 心率 | | |
|---|---|---|---|
| | 增加 | 未增加 | 总计 |
| 治疗组 | 36 | 14 | 50 |
| 未治疗组 | 30 | 25 | 55 |
| 总计 | 66 | 39 | 105 |

- 这种药物会影响心率吗？（正确答案：否）
- 如果其中一名未治疗者的反应不同，结果会怎样？在有和没有Yates校正的情况下进行此检验。
  （正确答案：
  无Yates校正：是，p = 0.042
  有Yates校正：否，p = 0.067）

| | 心率 | | |
|---|---|---|---|
| | 增加 | 未增加 | 总计 |
| 治疗组 | 36 | 14 | 50 |
| 未治疗组 | 29 | 26 | 55 |
| 总计 | 65 | 40 | 105 |

#### 3. 单因素卡方检验（>1自由度）

林茨市想知道人们是否想在多瑙河沿岸建造一个长海滩。他们采访当地人，并决定从五个年龄组（<15岁、15-30岁、30-45岁、45-60岁、>60岁）中各收集20份回复。
问卷上写着：“海滨开发将使林茨受益。”可能的答案是

| 1 | 2 | 3 | 4 |
|---|---|---|---|
| 非常同意 | 同意 | 不同意 | 非常不同意 |

市议会想了解人们的年龄是否影响了他们对开发的感受，特别是那些对计划中的开发持负面态度（即“不同意”或“非常不同意”）的人。

| 年龄组（类型） | 负面回复的频率（观测值） |
| :--- | :--- |
| <15 | 4 |
| 15–30 | 6 |
| 30–45 | 14 |
| 45–60 | 10 |
| >60 | 16 |

这些类别似乎显示出各组之间意见存在很大差异。

- 这些差异显著吗？（正确答案：是，p = 0.034。）
- 结果分析有多少个自由度？（正确答案：4。）

#### 4. McNemar检验

在一宗谋杀案诉讼中，辩方使用一份问卷来证明被告精神失常。根据问卷结果，被告声称“因精神错乱而无罪”。

作为回应，州检察官想证明该问卷无效。他聘请了一位经验丰富的神经科医生，并向他提供了40名患者，其中20名已完成问卷并显示“精神失常”结果，20名显示“精神正常”结果。当由神经科医生检查时，结果好坏参半：19名“精神正常”的人被发现精神正常，但20名“精神失常”的人中有6名被专家标记为精神正常。

| | 专家鉴定为精神正常 | 专家鉴定为精神失常 | 总计 |
| :--- | :---: | :---: | :---: |
| 精神正常 | 19 | 1 | 20 |
| 精神失常 | 6 | 14 | 20 |
| 总计 | 22 | 18 | 40 |

- 这个结果与问卷结果有显著差异吗？（正确答案：否）
- 如果专家正确诊断了所有“精神正常”的人，结果会有显著差异吗？（正确答案：是。）

## 第10章
生存时间分析

在分析生存时间时，会出现与目前讨论的问题不同的问题。一个问题是如何处理退出研究的受试者。例如，假设我们测试一种新的抗癌药物。虽然一些受试者死亡，但其他人可能认为新药无效，并决定在研究结束前退出研究。

这类研究使用的术语是*生存分析*，尽管相同的方法也用于分析其他领域的类似问题。例如，这些技术可用于研究机器在故障前能使用多久，或者人们订阅邮件列表的时间有多长（其中“死亡”对应于取消订阅邮件列表）。

### 10.1 生存分布

威布尔分布通常用于建模可靠性数据或生存数据。由于它最初由Fréchet（在1927年）确定，但由Weibull（在1951年）详细描述，因此有时也以Fréchet分布的名称出现。

在`scipy.stats`中，威布尔分布以`weibull_min`的名称提供，或等效地以`freschet_r`表示*Fréchet右*。（互补的`weibull_max`，也称为`freschet_l`表示*Fréchet左*，只是关于原点镜像。）

威布尔分布的特点是一个形状参数，即*威布尔模量k*（另见第6.5.2节）。所有Python分布都提供了一个方便的方法`fit`，允许快速拟合分布参数：

### 10.2 生存概率

为了对生存数据进行统计分析，Cam Davidson–Pilon 开发了 Python 包 *lifelines*。可以通过以下命令安装：

```
pip install lifelines
```

一份非常详尽的文档，其中也包括生存分析和生存回归建模的介绍，可在 http://lifelines.readthedocs.org/ 获取。

#### 10.2.1 删失

使用生存分析数据的难点在于，研究结束时，许多个体可能仍然“存活”。在统计学中，对于仅部分已知的测量值，其表达方式是 *删失* 或 *截尾*。举个例子，让我们考虑一个邮件列表，其订阅者分为两个子组。第一组很快对邮件感到厌倦，并在三个月后退订。第二组则很享受，通常订阅一年半。我们进行一项为期一年的研究，旨在调查平均订阅时长（图 10.1）：

![](img/4c660afbaf98aaf539f6092ddd0e7e41_206_0.png)

图 10.1 关于邮件列表订阅行为研究的示例结果

代码：ISP_lifelinesDemo.py¹ lifelines 的图形化表示。

红线表示已观察到流失事件的个体的订阅时间，蓝线表示右删失个体的订阅时间（未观察到流失）。如果我们被要求估计总体的平均订阅时间，并且我们天真地决定不包括右删失个体，那么很明显，我们将严重低估真实的平均订阅时间。

如果一些受试者在研究中途提高了他们的隐私设置，即他们在研究结束前禁止我们监控他们，也会出现类似的、进一步的问题。这些数据同样是右删失数据。

#### 10.2.2 Kaplan–Meier 生存曲线

处理这些问题的一个巧妙方法是使用 Kaplan–Meier 曲线来描述此类数据，该曲线在 Altman (1999) 中有详细描述。首先，将时间细分为小段。然后计算受试者在给定时间段内存活的概率。生存概率由下式给出：

$p_k = p_{k-1} * \frac{r_k - f_k}{r_k}$, (10.1)

¹ <ISP2e>/10_SurvivalAnalysis/lifelinesDemo/ISP_lifelinesDemo.py.

![](img/4c660afbaf98aaf539f6092ddd0e7e41_207_0.png)

其中 $p_k$ 是在第 $k$ 个时间段内存活的概率；$r_k$ 是在第 $k^{th}$ 天之前立即仍处于风险中（即仍在随访中）的受试者数量，$f_k$ 是在第 $k$ 天观察到的失败（死亡）数量。描述由此产生的生存概率的曲线称为 *生命表*、*生存曲线* 或 *Kaplan–Meier 曲线*（见图 10.2）。

以下数据展示了对果蝇属果蝇进行的一项研究结果。数字表示果蝇的基因型和存活天数。由于我们使用的是果蝇，我们不需要担心左删失：我们知道所有果蝇的出生日期。我们确实会遇到意外杀死一些果蝇或一些果蝇逃跑的问题。这些将是右删失的，因为我们实际上没有观察到它们因“自然”原因死亡。

```
清单 10.2: lifelines_survival.py

""" 生存曲线的图形化表示，以及
    使用 logrank 检验比较两条曲线。
    "miR-137" 是一种短的非编码 RNA 分子，其功能
    是调节其他基因的表达水平。
"""

# 作者: Thomas Haslwanter, 日期: 2022年6月

# 导入标准包
import matplotlib.pyplot as plt

# 额外包
import sys
sys.path.append(r'..\Code_Quantlets\Utilities')
import ISP_mystyle

from lifelines.datasets import load_waltons
from lifelines import KaplanMeierFitter
from lifelines.statistics import logrank_test

# 设置我最喜欢的字体
ISP_mystyle.setFonts(18)

# 加载并显示数据
df = load_waltons() # 返回一个 Pandas DataFrame

print(df.head())
"""
    T  E    group
0   6  1  miR-137
1  13  1  miR-137
2  13  1  miR-137
3  13  1  miR-137
4  19  1  miR-137
"""

T = df['T']
E = df['E']

groups = df['group']
ix = (groups == 'miR-137')

kmf = KaplanMeierFitter()

kmf.fit(T[~ix], E[~ix], label='control')
ax = kmf.plot()

kmf.fit(T[ix], E[ix], label='miR-137')
kmf.plot(ax=ax)

plt.ylabel('Survival Probability')
outFile = 'lifelines_survival.png'
ISP_mystyle.showData(outFile)

# 比较两条曲线
results = logrank_test(T[ix], T[~ix], event_observed_A=E[ix],
                       event_observed_B=E[~ix])
results.print_summary()
```

此代码产生以下输出：

```
Results
    t 0: -1
    alpha: 0.95
    df: 1
    test: logrank
    null distribution: chi squared

p-value __ test statistic __ test result __ is significant
0.00000 |          122.249 |  Reject Null  |        True
```

请注意，生存曲线仅在发生“失败”（即受试者死亡）时才会改变。*删失* 条目，描述受试者退出研究或研究结束的时间，会在“失败”时间点被考虑在内，但除此之外不会影响生存曲线。

### 10.3 比较两组生存曲线

比较独立生存时间组的最常用检验是 *logrank 检验*。该检验是一种非参数假设检验，检验两组来自同一总体的概率。为了探索不同变量对生存的影响，需要更高级的方法。例如，*Cox 回归模型*，也称为 *Cox 比例风险模型*，由 Cox 于 1972 年引入，当希望同时研究多个变量时被广泛使用。

这些检验，以及其他用于分析生存数据的模型，都包含在 *lifelines* 包中，一旦你知道如何使用 Python，就很容易应用。

## 第三部分
统计建模

假设检验可以决定两个或多个数据样本集是否来自同一总体或不同总体。但它们无法量化两个或多个变量之间关系的强度。它们也无法发现这些关系中的重复模式。这些问题，包括变量的定量预测，将在本书的第三部分进行探讨。虽然 Python 自带的基本代数工具可能足以解决简单问题，如线性拟合或确定相关系数，但许多包显著扩展了 Python 在统计数据分析和建模方面的能力。本书第三部分将展示以下包的应用：

- *Statsmodels*
- *PyMC*
- *scikit-learn*
- *scikits.bootstrap*

本部分包含四章。第一章描述如何检测信号中的模式：较短模式在较长信号中的出现（“互相关”）、两个相同长度信号的协变（“相关系数”）以及信号内的重复模式（“自相关”）。对“时间序列分析”的简要介绍给出了自相关实际应用的一个例子。本部分的第二章介绍线性回归分析，这是量化输出信号对一个或多个输入的线性依赖的标准工具。它构成了统计建模的基础。第三章关于“广义线性模型”，展示了两个例子，说明如何使线性模型更灵活，以将线性模型的能力扩展到非线性关系。最后一章介绍了贝叶斯统计，其中概率表示对事件的 *相信程度*（与事件的 *频率* 相对）。该章以一个运行马尔可夫链-蒙特卡洛模拟的实际例子作为结束。

## 第11章
在信号中寻找模式

前面的章节都讨论了数据组的分析，其中数据的顺序无关紧要。然而，对于许多现实生活中的量，顺序至关重要。例如，在医学、地质学和计量经济学中，事件的时间点会产生巨大影响：你的股票晚卖一天，就可能从百万富翁变成穷光蛋。

本章描述了在信号中寻找模式的不同方面。它首先介绍了*互相关*，即考察一个较短特征在较长信号中的出现情况。接下来更详细地研究了两种特殊情况。首先，当两个信号长度相同时，可以询问两个变量之间的线性关系有多强。这种信号比较需要进行归一化以消除简单的伪影，并引出了*相关系数*的定义。对于多变量数据，解释了从相关系数到*相关矩阵*的推广。通过考察相关系数与两个变量最佳拟合线的关系，可以获得其直观解释。在这种情况下，相关系数的平方，即*决定系数*，量化了一个变量的信号变化中有多少部分可以由另一个变量的相应变化来解释。第二种特殊情况是通过将一个信号与其自身的移位版本进行比较得到的。这称为*自相关*，可用于发现信号中隐藏的系统性模式。本章最后一节展示了自相关如何在时间序列分析中使用，以从时间序列数据中获取最大量的信息。

### 11.1 互相关

*互相关*是衡量两个序列相似性的一个度量，表示为其中一个序列相对于另一个序列的位移的函数。这也被称为*滑动点积*或*滑动内积*。它通常用于在长信号中搜索一个较短的、已知的特征。它在模式识别、单粒子分析、电子断层扫描、平均、密码分析和神经生理学等多个领域都有应用。互相关在性质上类似于两个函数的卷积：唯一的区别是第二个信号（“特征”）的顺序是反转的。

让我们考虑如何评估两个信号的相似性，这里我们称之为`signal`和`feature`（见图11.1）。为了找到相似性，我们需要某种“相似性函数”，使得当特征与信号匹配时函数取得最大值，并且随着`signal`和`feature`之间差异的增大而减小。

可以证明，点积满足这两个性质。因此，要将`signal`的一部分与`feature`进行比较，我们只需要将`signal`的那部分与`feature`相乘！如果我们想知道特征需要移动多少才能与信号匹配，我们可以计算不同相对位移下的相似性，并选择相似性最大的位移。

附带的程序`ISP_corrVis.py`允许交互式地探索滑动点积，以生成`signal`和`feature`的互相关。结果如图11.2所示。可以很容易地看出以下特征：

- 在图11.1所示的起始位置，`signal`和`feature`之间的点积为零。
- 将`feature`移动5步或12步会产生最大重叠。
- 在最大重叠时，`signal`和`feature`之间的点积为3。
- `feature`可以向左移动六个点，然后才会“超出范围”。

¹ <ISP2e>/11_Pattern/correlation/ISP_corrVis.py.

图11.2 程序ISP_corrVis.py的输出，用于交互式可视化互相关原理（来自CQ ISP_corrVis.py）

表11.1 手动计算$sig_1 = [2, 1, 4, 3]$和$sig_2 = [1, 3, 2]$之间的互相关。$sig_1$开头和结尾的缺失元素在此处设为0

| 0 | 0 | 2 | 1 | 4 | 3 | 0 | 0 | |
|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 2 | | | | | | → 2*2 = 4 |
| | 1 | 3 | 2 | | | | | → 2*3 + 1*2 = 8 |
| | | 1 | 3 | 2 | | | | → 2*1 + 1*3 + 4*2 = 13 |
| | | | 1 | 3 | 2 | | | → 1*1 + 4*3 + 3*2 = 19 |
| | | | | 1 | 3 | 2 | | → 4*1 + 3*3 = 13 |
| | | | | | 1 | 3 | 2 | → 3*1 = 3 |

对于与给定信号/特征范围之外的元素进行乘法运算（例如，图11.2中的点20），相应的缺失数据用零代替。
为了演示互相关原理，表11.1详细展示了信号$sig_1 = [2, 1, 4, 3]$和$sig_2 = [1, 3, 2]$的计算过程：
使用numpy命令`np.correlate(sig_1, sig_2, mode='full')`可以得到相同的结果。（最后一个选项指定了如何处理开头和结尾的缺失值；在表11.1中，我们将它们设为0。）

总之，互相关提供了两条信息：

- 信号和特征*有多相似*（通过互相关的最大值）。
- 相似性*出现在哪里*（通过最大值的位置）。

### 11.2 相关系数

具有两个相同长度变量的数据集称为“双变量数据”。*相关系数*衡量两个变量之间的线性关联。相比之下，*线性回归*用于根据一个变量的值预测另一个变量的值。

#### 11.2.1 协方差

描述*相关系数*最简单的方法是首先定义“协方差”这个术语。在数据的初步可视化分析中，查看两个变量是否“共同变化”或“协变”是有帮助的。例如，图11.3显示了*鸢尾花数据集*的两个特征，这是模式识别文献中最著名的数据库之一（https://archive.ics.uci.edu/ml/datasets/iris）。

```python
# Get the data
import seaborn as sns
iris = sns.load_dataset('iris')

# Make the plot
iris.plot('petal_length', 'petal_width',
          kind='scatter')
```

在图11.3中，随着花瓣长度的增加，花瓣宽度也上升。这个信号特征通过*协方差*来量化。对于两个变量$x$和$y$，相应的*样本协方差*$s_{xy}$定义为

$$s_{xy} = \frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x}) (y_i - \bar{y}). \qquad (11.1)$$

注意，$s_{xx}$和$s_{yy}$因此分别给出了$x$和$y$的样本方差。*正协方差*$s_{xy}$表示$x$和$y$同升同降；相反，*负协方差*表示$x$的上升伴随着$y$的下降，反之亦然。虽然这个信息本身可能有用，但协方差的实用性受到其大小取决于所用单位这一事实的限制。例如，如果图11.3中数据的花瓣尺寸以$mm$而不是$cm$表示，相应的协方差将增加100倍！

**图11.3** *petal_length*和*petal_width*（此处单位为cm）明显相关。这些数据中的簇对应于不同的植物类别（见图11.7）

为了消除这个问题，公式11.1中的变量$x$和$y$可以通过除以相应的标准差进行归一化，从而引出接下来描述的*相关性*定义。

#### 11.2.2 皮尔逊相关系数

两个变量之间的*相关性*回答了这样一个问题：“这两个变量是线性相关的吗？也就是说，如果一个变量发生变化，另一个变量也会变化吗？”如果两个变量是正态分布的，确定*相关系数*的标准度量（通常归功于皮尔逊）是

$$r(x, y) = \sum_{i=1}^{n} \left( \frac{(x_i - \bar{x})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2}} * \frac{(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2}} \right). \quad (11.2)$$

使用上面定义的样本协方差$s_{xy}$，并采用符号$s_x = \sqrt{s_{xx}}$，即$s_x$表示$x$值的样本标准差，公式11.2也可以写成

$$r = \frac{s_{xy}}{s_x \cdot s_y}. \quad (11.3)$$

由于值现在是归一化的，皮尔逊相关系数（有时也称为*总体相关系数*或*样本相关系数*）是无量纲的，可以取$-1$到$+1$之间的任何值。计算

#### 11.2.3 秩相关

如果数据分布不是正态的，则需要采用不同的方法。在这种情况下，可以对每个变量的数据集进行排序，并比较这些排序。计算秩相关有两种常用方法。

**斯皮尔曼 $\rho$** 与皮尔逊相关系数 $r$ 完全相同，但它是基于观测值的秩而非原始数值计算的。

**肯德尔 $\tau$** 也是一种秩相关系数，用于衡量两个测量量之间的关联性。它比斯皮尔曼 $\rho$ 更难计算，但有观点认为，斯皮尔曼 $\rho$ 的置信区间不如肯德尔 $\tau$ 参数的置信区间可靠和易于解释。

这些相关系数以及其他系数，可以通过调整 `pg.corr` 的 `methods` 参数来获得：

```
spearman_rho = pg.corr(x, y, method='spearman')
kendall_tau = pg.corr(x, y, method='kendall')
```

代码：`ISP_bivariate.py` 多变量数据分析（回归、相关）。

### 11.3 决定系数

相关系数与线性回归中的斜率密切相关。因此，为了理解其平方 $r^2$（通常称为*决定系数*），我们需要绕道讨论线性拟合。（线性拟合的详细内容将在第12章介绍）。

#### 11.3.1 通用线性回归模型

当我们想根据一个或多个其他变量的值来预测一个变量的值时，可以使用*线性回归*方法。例如，当我们为给定的数据集 $(x_i, y_i)$ 寻找最佳拟合线时，我们是在寻找使以下公式中残差 $\epsilon_i$ 的平方和最小的参数 $(m, b)$：

$$y_i = m * x_i + b + \epsilon_i \quad (11.4)$$

其中 $m$（“乘数”）是直线的*斜率*或*倾斜度*，$b$（“偏差”）是*截距*。$\epsilon_i$ 是*残差*，即观测值与预测值之间的差异（见图11.5）。这实际上只是一个更通用技术的一维示例，将在下一章描述。

由于线性回归方程是通过最小化残差的平方和来求解的，因此线性回归有时也称为*普通最小二乘（OLS）回归*。

写出确定 $m$ 和 $b$ 的方程，得到：

$$m = r * \frac{s_y}{s_x} \quad (11.5)$$

其中 $s_x$ 和 $s_y$ 分别是 x 和 y 方向的样本标准差，这显示了线性拟合的斜率 $m$ 与相关系数 $r$ 之间的密切关系。

#### 11.3.2 解释

一个数据集具有值 $y_i$，每个值都有一个相关的建模值 $\hat{y}_i$。这里，值 $y_i$ 称为*观测值*，建模值 $\hat{y}_i$ 有时称为*预测值*。

在下文中，$\bar{y}$ 表示观测数据的均值：

$$\bar{y} = \frac{1}{n} \sum_{i=1}^{n} y_i \qquad (11.6)$$

其中 n 是观测次数。

数据集的“变异性”通过不同的平方和来衡量：

- $SS_{\text{mod}} = \sum_{i=1}^{n} (\hat{y}_i - \bar{y})^2$ 是*模型平方和*，或回归平方和。这个值有时也称为*解释平方和*。
- $SS_{\text{res}} = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$ 是*残差平方和*，或误差平方和。
- $SS_{\text{tot}} = \sum_{i=1}^{n} (y_i - \bar{y})^2$ 是*总平方和*，等同于样本方差乘以 $n - 1$。

对于多元回归模型，

$$SS_{\text{mod}} + SS_{\text{res}} = SS_{\text{tot}}. \tag{11.7}$$

应避免使用符号 $SS_R$ 和 $SS_E$，因为“R”可以代表“回归”或“残差”，“E”可以代表“误差”或“解释”。

利用这些表达式，*决定系数* $R^2$ 最通用的定义是：

$$R^2 \equiv 1 - \frac{SS_{\text{res}}}{SS_{\text{tot}}}. \tag{11.8}$$

由于

$$SS_{\text{tot}} = SS_{\text{mod}} + SS_{\text{res}}. \tag{11.9}$$

公式 11.8 等同于

$$R^2 = \frac{SS_{\text{mod}}}{SS_{\text{tot}}}. \tag{11.10}$$

换句话说：决定系数是模型解释的平方和与总平方和的比值（图11.6中[蓝色方块之和] / [红色方块之和]）。从一般形式看，$R^2$ 可以被视为与未解释方差相关，因为公式11.8中的第二项将未解释方差（模型误差的方差）与总方差（数据的方差）进行了比较。

对于简单线性回归（即直线拟合），决定系数或 $R^2$ 是相关系数 $r$ 的平方。它比相关系数 $r$ 更容易解释：$R^2$ 的值接近1对应于强相关，接近0对应于弱相关。注意，对于一般模型通常写作 $R^2$，而对于简单线性回归则使用 $r^2$。

$R^2$ 的值需要多大才能被认为是“好”的，这取决于学科领域。在自然科学中，通常期望其值比生物学或社会科学中更大。在金融或营销领域，这也取决于建模的对象。

注意：如果自变量和因变量之间存在非线性关系（见图11.4），样本相关性和 $R^2$ 可能会产生误导！

### 11.4 散点图矩阵

如果我们有三个到六个可能相互关联的变量，可以使用*散点图矩阵*来可视化不同变量之间的相关性（图11.7）。散点图矩阵的非对角线元素由相关图组成，对角线元素是相应变量的直方图或KDE图。

```
import seaborn as sns
sns.set()

df = sns.load_dataset("iris")
sns.pairplot(df, hue="species", size=2.5)
```

### 11.5 相关矩阵

当从两个变量扩展到三个或更多变量 $x_i, i = 1, \dots n$ 时，相关系数被*相关矩阵*所取代。其中元素 $r_{ij}$ 表示变量 $x_i$ 和 $x_j$ 之间的相关系数。如果我们想*预测*一个以上其他变量的值，线性回归必须被*多元线性回归*取代，有时也称为*多重线性回归*。

然而，处理多个变量时，许多陷阱潜伏着！考虑以下例子：打高尔夫球的人往往更富有；同时已知平均而言，孩子数量随着收入的增加而减少。换句话说，打高尔夫球和孩子数量之间存在相当强的负相关，人们可能会（错误地）得出打高尔夫球会降低生育率的结论。但实际上，是更高的收入导致了这两种效应。Kaplan (2009) 很好地描述了这些问题的根源以及如何最好地避免它们。

##### 可视化

一种优雅地可视化大量变量间相关性的方法是*相关矩阵*。使用`seaborn`库，以下示例展示了如何实现一个相关矩阵。在该示例中，`np.random.RandomState`的参数是随机数生成的种子。数据为正态分布的虚拟数据，模拟了26个不同变量各100次的记录。下面的代码清单计算并可视化了所有可能变量组合之间的互相关（图11.8）：

```
代码清单 11.1: corr_matrix.py

""" 绘制对角线相关矩阵

经Michael Waskom许可，源自
http://seaborn.pydata.org/examples/many_pairwise_correlations
.html
"""
```

图 11.8 相关矩阵的可视化

![](img/4c660afbaf98aaf539f6092ddd0e7e41_222_0.png)

```
from string import ascii_letters
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

sns.set_theme(style="white")

# 生成一个大型随机数据集
# 此处的语法与之前使用的np.random.seed略有不同。详情请参见
# https://stackoverflow.com/questions/5836335/consistently-
# create-same-random-numpy-array
rs = np.random.RandomState(1234)
df = pd.DataFrame(data=rs.normal(size=(100, 26)),
                  columns=list(ascii_letters[26:]))

# 计算相关矩阵
corr = df.corr()

# 为上三角生成掩码
mask = np.triu(np.ones_like(corr, dtype=bool))

# 设置matplotlib图形
f, ax = plt.subplots(figsize=(11, 9))

# 生成自定义颜色映射
cmap = sns.color_palette("viridis", as_cmap=True)

# 使用掩码和正确的宽高比绘制热力图
sns.heatmap(corr, mask=mask, cmap=cmap, vmax=.3, center=0,
            square=True, linewidths=.5, cbar_kws={"shrink": .5})
out_file = 'many_pairwise_correlations.jpg'
plt.savefig(out_file, dpi=300)
print(f'相关矩阵已保存至 {out_file}')

plt.show()
```

### 11.6 自相关

为了在信号中发现重复的、未知的模式，可以将信号与其自身的移位版本进行比较，从而得到所谓的“自相关”。在统计学和时间序列分析中，*自相关系数*通常被定义为“自协方差系数”，并经过方差归一化。³ 因此，*滞后k的自协方差系数*由信号与其自身移位*k*个点（并减去均值）的副本之间的互相关给出。这听起来可能比实际更复杂：在实践中，自相关系数是通过计算滞后*k*的样本自协方差系数序列来计算的，公式为

$$c_k = \frac{1}{N} \sum_{t=1}^{N-k} (x_t - \bar{x})(x_{t+k} - \bar{x}) .$$

自相关系数则由下式给出

$$r_k = c_k/c_0 .$$

虽然第11.1节描述的互相关通常用于在较长信号中寻找较短特征的出现，但自相关函数通常用于检测较长信号中的重复特征。下一节将给出一个示例。

³ 相比之下，在信号处理和工程领域，自相关仅仅是函数与其自身的互相关。

### 11.7 时间序列分析

*时间序列分析*是深入分析带时间戳数据的强大工具，也是应用自相关函数的一个好例子。但由于并非每个人都需要这个工具，在初次阅读时可以跳过本节，因为它涉及数据分析的一个高级方面。

在股票市场和天气等诸多领域中，时机和事件的顺序非常重要。因此，关于那里发生的一切信息都带有时间戳存储。不仅如此：在我们这个传感器和数据驱动的世界里，如今几乎所有东西都被数字化记录和存储。*时间序列分析*（TSA）是一门试图从这种按时间记录的数据中提取信息的科学。它追求四个目标：

1.  简洁地描述记录的信号，
2.  解释观察到的模式，
3.  预测未来事件，以及
4.  控制被观测的系统。

由于应用领域如此广泛，TSA是一个远超本书范围的领域也就不足为奇了。对于时间序列的深入介绍，Chapman、Chatfield和Xing（2019）的经典著作是一个非常值得推荐的起点。

TSA主要关注以固定时间间隔记录的数据。分析此类数据的方法可分为两类：频域方法和时域方法。前者包括谱分析和小波分析；后者包括自相关和互相关分析。Smith（2007）对频域方法有很好的介绍。但由于频域分析在信号处理中比在统计学中更相关，因此这里不会涵盖这些方法。

本节将介绍一个简单的时间序列分析示例，以展示时域方法描述时间序列的一些基本原则。对于Python实现，我们将使用*statsmodels*包的`tsa`模块。时间序列分析的其他重要领域，如预测，将不在本节讨论。关于预测的入门，Hyndman和Athanasopoulos（2018）是一本值得推荐的著作，也可在线获取。

由于全球变暖可以说是人类目前面临的最紧迫挑战，下面的示例将使用来自*美国国家海洋和大气管理局*（NOAA，图11.9）的大气二氧化碳趋势数据。为了代表全球大气状况，这些数据是在太平洋一个岛屿上的偏远山顶——夏威夷的莫纳罗亚山——记录的。它们构成了大气中$CO_2$直接测量的最长可用记录，并显示了我们已经多么大规模地改变了地球上的空气。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_225_0.png)

图 11.9 从本书GitHub存档中的Jupyter笔记本11_timeSeries.ipynb读取TSA示例的数据。注意，pandas命令pd.read_csv可以直接从网络导入数据

#### 11.7.1 数据分解

大多数用于解释观测数据特征的模型都假设过程是平稳的。因此，数据处理的第一步是将数据分解为趋势、季节性和残差分量。这种分解可以是加性的

$$data = Trend + Seasonal + Residuals \quad (11.13)$$

也可以是*乘性的*

$$data = Trend * Seasonal * Residuals \quad (11.14)$$

本示例将使用*statsmodels*中的以下命令，我们将在使用时进行描述：

```python
from statsmodels.tsa.seasonal import seasonal_decompose
from statsmodels.tsa.stattools import acf, pacf
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf
from statsmodels.tsa.arima.model import ARIMA
```

命令`seasonal_decompose`使用一个相当简单的算法执行公式11.13所示的分解（图11.10）。

```python
result_add = seasonal_decompose(df['co2'], model='additive',
                               period=12, extrapolate_trend='freq')
result_add.plot()
plt.show()
```

我们在此指定使用*加性*模型（而非乘性模型），并且季节性分量的周期为12个时间步长（此处使用的数据是按月记录的）。参数`extrapolate_trend='freq'`确保趋势或残差中没有NaN值。

得到的图11.10值得评论几句。大气中总的$CO_2$水平（顶部图）是趋势、季节性分量和

![](img/4c660afbaf98aaf539f6092ddd0e7e41_226_0.png)

图 11.10 x轴表示记录的月份编号。$CO_2$水平以*ppm*（百万分之一）表示，即空气中分子的“百万分之几”

残差。从气候角度看，趋势是最令人担忧的部分。在工业革命之前，该数值基本保持恒定，约为280 ppm——如今已超过420 ppm。地球上次经历类似$CO_2$浓度值是在大约2000万年前！根据定义，季节性分量被假定为保持不变——这里我们看到$CO_2$水平随年周期变化。任何额外的变动都被归入残差，残差也包含所有其他剩余信息。请注意，本图中三个图表的y轴刻度不同！

下一步是查看可以从残差中提取哪些额外信息。

```
代码：ISP_TimeSeries.py 夏威夷莫纳罗亚全球CO2数据的时间序列分析。
```

#### 11.7.2 残差分析

##### a) 自相关

自相关现在可用于发现残差中未知的系统性模式。然而，正如Chatfield所言：“解释样本自相关系数需要相当的经验。此外，有必要研究平稳序列的概率论，并了解可能适用的模型类别。”（Chatfield and Xing 2019）。

自相关函数（ACF）可以通过以下方式可视化：

```
plot_acf(result_add.resid)
```

对于当前示例，这将得到（图11.11）。

持续12个时间步长的剩余振荡表明残差中仍存在一些季节性效应。我们不会深入探究这些剩余季节性效应的原因（在此例中，它们是由振幅随时间变化引起的，这可以通过对残差进行更深入的目视检查来显示）。相反，了解如何进一步分析ACF中的信息以用于时间序列分析（TSA）模型会更有帮助。

一旦主要趋势和季节性分量被消除，就可以使用模型来查看数据中的剩余特征如何得到最佳解释。下一节将介绍用于解释残差数据的最常见模型。但在介绍模型之前，我们需要另一个工具用于后续的模型选择：“偏自相关函数”。

##### b) 偏自相关

图11.11中需要注意的一点是，信号中（剩余的）周期性模式会在ACF中引起重复的峰值，因为周期性的信号平移一个、两个或更多周期会导致匹配的信号模式。为了消除这种“冗余”，滞后$k$的*偏自相关函数（PACF）*被定义为未被更小滞后解释的剩余相关性。相关函数和偏相关函数用于评估自回归模型，如下所述。（详细信息可参见Shumway and Stoffer, 2017）。

为了正式定义均值为零的平稳时间序列的PACF，令$\hat{x}_{t+h}$（对于$h \geq 2$）表示$x_{t+h}$对$x_{t+h-1}, x_{t+h-2}, \dots, x_{t+1}$的回归，我们写作：

```
$$\hat{x}_{t+h} = \beta_1 x_{t+h-1} + \beta_2 x_{t+h-2} + \cdots + \beta_{h-1} x_{t+1}.$$
```

此外，令$\hat{x}_t$表示$x_t$对$x_{t+1}, x_{t+2}, \dots, x_{t+h-1}$的回归，写作：

```
$$\hat{x}_t = \beta_1 x_{t+1} + \beta_2 x_{t+2} + \cdots + \beta_{h-1} x_{t+h-1}.$$
```

由于平稳性，系数$\beta_1, \dots, \beta_{h-1}$在公式11.15和11.16中是相同的。平稳过程$x_t$的*偏自相关函数（PACF）*定义为：

```
$$\begin{aligned} pacf(1) &= corr(x_{t+1}, x_t) \\ pacf(h) &= corr(x_{t+h} - \hat{x}_{t+h}, x_t - \hat{x}_t), \quad h \geq 2 \end{aligned}$$
```

其中$corr$是相关系数。或者用文字表述：$pacf(h)$是$x_{t+h}$和$x_t$之间的相关性，其中$x_{t+1}, \dots, x_{t+h-1}$对彼此的线性依赖已被移除。

#### 11.7.3 ARMA模型

用于解释时间序列的最常见模型是*自回归积分滑动平均*模型，简称*ARIMA*模型。这个名字比其背后的理念更令人望而生畏。由于这些模型背后的数学细节相当复杂，本节*不是*对ARIMA模型的严格数学分析。相反，它只是试图传达其背后的主要思想。

##### a) ARMA模型的假设

*自回归滑动平均*（ARMA）模型假设数据来自一个*平稳过程*。粗略地说，如果均值和/或方差没有系统性变化，并且严格周期性的变化已被移除，则称时间序列是“平稳的”。第二个假设是该过程由具有零均值且服从正态分布的随机外部事件驱动。在下文中，令$Z_t$表示随机外部输入，它们被假定为观测过程的驱动因素，其方差假定为$\sigma_Z^2$。

##### b) 滑动平均过程（MA）

如果过程$X_t$满足：

$$X_t = \beta_0 Z_t + \beta_1 Z_{t-1} + \cdots + \beta_q Z_{t-q} \qquad (11.19)$$

则称其为“$q$阶滑动平均过程”，简称$MA(q)$过程，其中MA系数$\beta_i$是常数。$Z_t$通常被缩放使得$\beta_0 = 1$。用文字表达，这意味着在时间$t_i$发生的事件会在稍后的时间$t_{i+k}$以$\beta_k$的强度修改信号，其中$k = 1, 2, \ldots, q$。在$t_{i+q}$之后，将不再感受到该事件的影响。

##### c) 自回归过程（AR）

如果过程$X_t$满足：

$$X_t = \alpha_1 X_{t-1} + \cdots + \alpha_p X_{t-p} + Z_t. \qquad (11.20)$$

则称其为“$p$阶自回归过程”，简称$AR(p)$过程。或者用文字表述：在时间$t_i$发生的事件会在稍后的时间$t_{i+k}$被记住，其强度由自回归系数$\alpha_k$决定，其中$k = 1, 2, \ldots, p$。在$t_{i+p}$之后，将不再感受到该事件的记忆效应。由于这类似于多元回归模型，但$X_t$是回归到自身的过去值，而不是单独的预测变量，因此被称为“自回归”过程。

##### d) ARMA模型

自回归过程和滑动平均过程可以组合，形成所谓的ARMA过程。

#### 11.7.4 积分ARMA（或ARIMA）模型

在实践中，大多数时间序列是非平稳的。然而，非平稳的变异来源通常可以通过简单或多重差分来消除。这样的模型称为*积分模型*（ARIMA），因为拟合到差分数据的平稳模型必须被求和或“积分”才能为原始非平稳数据提供模型。

为了表示差分，将使用以下符号：
$B$是“时间移位算子”

$$B X_t = X_{t-1}$$

##### MA模型

![](img/4c660afbaf98aaf539f6092ddd0e7e41_231_0.png)

这些模型对应于一阶移动平均过程（或“MA(1)过程”），相应的MA系数为 $ma=[1, \pm 0.9]$。

左侧的MA模型，$ma = [1, 0.9]$，实际上是一个对两个随机数进行平均的低通滤波器；而右侧的MA模型，$ma = [1, -0.9]$，则实际上是对两个相邻随机数进行差分。第二行显示了相应的自相关函数（ACF）。请注意，对于MA(1)过程，只有ACF的前两个值是显著的！

下一张图，图11.13，展示了两个 $ARMA(0,1)$ 自回归模型

$$X_t = \pm 0.9 * X_{t-1} + Z_t.$$

这些AR(1)过程对应的系数为 $ar=[1, \mp 0.9]$。

左列的过程本质上在正负值之间跳跃，而右列的过程则对应于一个“松弛的随机游走”。（这在图11.13中只能大致看出，运行ISP档案中的F11_TimeSeries.py并放大最上方的时间序列图会看得更清楚。）与上面的MA过程相比，ACF和偏自相关函数（PACF）的作用现在发生了逆转：对于AR(1)过程，只有PACF的前两个值是显著的；相反，ACF显示出缓慢衰减的行为，这无助于清晰地识别底层过程。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_232_0.png)

图11.13 AR模型（上），及其对应的ACF（中）和PACF（下）。右列的过程对应于 $X_t = 0.9 * X_{t-1} + Z_t$。注意底行，在这个只有两个AR系数的模型中，只有 $PACF$ 的前两个值是显著的。

**表11.2** ARMA模型的ACF和PACF行为

| | AR(p) | MA(q) | ARMA(p, q) |
|---|---|---|---|
| ACF | 拖尾 | 在滞后 $q$ 后截尾 | 拖尾 |
| PACF | 在滞后 $p$ 后截尾 | 拖尾 | 拖尾 |

表11.2总结了这些发现，并展示了如何确定纯AR和MA过程的阶数。

## **b) 拟合ARMA模型**

一旦ARIMA模型的阶数被确定（或在实践中：被估计），相应的模型系数就可以很容易地找到。例如，要生成AR(1)过程 $X_t = 0.9 * X_{t-1} + Z_t$（如图11.13右列所示），并找到相应的最佳拟合AR系数，可以使用

```python
from statsmodels import tsa

# Generate the data
ar = [1, -0.9]
ma = None
n_samples = 100
np.random.seed(123)    # to make it reproducible

arma_process = tsa.arima_process.ArmaProcess(ar, ma)
y = arma_process.generate_sample(n_samples)

# Fit the model
model = tsa.arima.model.ARIMA(y, order=(1,0,0))
model_fit = model.fit()

print(f'ARMA = {(ar, ma)}')
print(model_fit.summary())
```

这将产生

```
ARMA = ([1, -0.9], None)
                        SARIMAX Results
==============================================================================
Dep. Variable:                      y   No. Observations:                  100
Model:             ARIMA(1, 0, 0)   Log Likelihood                -154.409
Date:                Fri, 28 May 2021   AIC                            314.818
Time:                        12:06:34   BIC                            322.633
Sample:                             0   HQIC                           317.981
                                  - 100                                          
Covariance Type:                  opg                                          
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
const          0.1630      1.013      0.161      0.872      -1.823       2.149
ar.L1          0.8907      0.048     18.564      0.000       0.797       0.985
sigma2         1.2643      0.216      5.866      0.000       0.842       1.687
==============================================================================
Ljung-Box (L1) (Q):                   0.04   Jarque-Bera (JB):                 1.62
Prob(Q):                              0.84   Prob(JB):                         0.45
Heteroskedasticity (H):               0.70   Skew:                             0.03
Prob(H) (two-sided):                  0.31   Kurtosis:                         2.38
==============================================================================
```

SARIMAX（“季节性自回归积分移动平均外生模型”）结果的顶部框包含表征模型的参数，这些将在下一章（第12.4节）中描述。例如，赤池信息准则（AIC）可用于比较不同的模型：最佳模型通常是AIC值最低的那个。

SARIMAX结果的中间部分提供了最佳拟合参数，以及关于它们显著性的信息。const是一个不显著的偏移量，ar.L1是滞后1的自回归系数，sigma2（“sigma平方”）代表残差值的方差。这个值用于检验残差的正态性，以非正态性为备择假设。

底部部分包含关于剩余模型残差分布的信息。

应注意以下几点：

- 按照惯例，公式11.26中的系数 $\alpha_0$ 和 $\beta_0$ 被取为1。
- 同样由于公式11.26中的定义，AR系数的符号被反转了。这意味着这里的结果，ar.L1=0.9，对应于ar=[1, -0.9]的AR(1)模型。
- 由于样本数量相对较少，拟合的ARMA参数中出现了一个（不显著的）偏移量。
- 对于组合ARMA模型，可以通过拟合不同阶数的ARMA模型，并使用例如AIC来确定最佳拟合模型阶数，从而确定模型的阶数。
- 准确估计模型的正确阶数，以及获得“平稳”过程所需的差分次数（“ARIMA”中的“I”），需要大量的经验！详情请查阅专门关于时间序列分析（TSA）的文献，如Chatfield和Xing（2019）或Shumway和Stoffer（2017）。

## 第12章
线性回归模型

假设检验和统计建模在方法上存在显著差异。对于假设检验，通常从一个零假设开始。根据问题和数据，然后选择适当的统计检验以及所需的显著性水平，并接受或拒绝零假设。

相比之下，统计建模通常涉及对数据进行更交互式的分析。从数据的目视检查开始，寻找相关性和/或关系。基于这种初步检查，选择一个可能描述数据的统计模型。在简单情况下，数据中的关系可以用线性模型描述

$$y = m * x + b.$$

接下来

- 确定模型参数（例如，这里的 $m$ 代表“乘数”，$b$ 代表“偏置”），
- 评估模型的质量，
- 并检查残差（即剩余的误差），以检查所提出的模型是否遗漏了数据中的基本特征。

如果残差太大，或者残差的目视检查显示异常值或暗示另一个模型，则修改模型。重复此过程，直到结果令人满意。

本章描述了如何在Python中实现和解决线性回归模型，以及如何量化数据集之间的相关性。讨论了所得的模型参数，以及模型的假设和模型结果的解释。由于*自助法*在评估某些模型时可能有所帮助，本章最后一节展示了一个自助法示例的Python实现。

### 12.1 简单拟合

为了熟悉线性回归，本节从一个已知真实参数的含噪数据集开始，即一个三维空间中的含噪平面（图12.1和12.2）：

```python
# Generate some data
np.random.seed(12345)
x = np.random.randn(100)*30
y = np.random.randn(100)*10
z = 3 + 0.4*x + 0.05*y + 10*np.random.randn(len(x))

# Put them into a DataFrame
df = pd.DataFrame({'x':x, 'y':y, 'z':z})

# Show them
fig, axs = plt.subplots(1,2)
df.plot('x', 'z', kind='scatter', ax=axs[0])
df.plot('z', 'y', kind='scatter', ax=axs[1])
```

由于对图12.1（左）的目视检查显示出清晰的线性相关性，我们可以用以下方法对x/z数据拟合一条直线：

```python
# Simple linear regression
results = pg.linear_regression(df.x, df.z)

print(results.round(2))
#        names  coef    se      T  pval    r2  adj_r2  CI[2.5%]  CI[97.5%]
# 0  Intercept  1.27  0.96   1.33  0.19  0.65    0.65     -0.63       3.18
# 1          x  0.42  0.03  13.59  0.00  0.65    0.65      0.36       0.48

# show how to access individual parameters
print(f'p = {results.pval.values[1]:4.1e}')
# p = 2.9e-24
```

上述代码段注释中列出的输出可以解释如下：

- 数据的最佳拟合直线为 $z = 0.42 * x + 1.27$。
- *截距* *不显著*，因为对应的 *pval*（即截距等于零的概率）大于0.05。这一点也可以从对应的95%置信区间（95-%CI = [-0.63, 3.18]）与零重叠这一事实看出。
- 该直线*显著上升*，因为“x”的95%置信区间的两端都大于0（95%-CI = [0.36, 0.48]）。（如果两端都小于零，则该直线被称为*显著下降*；如果95%-CI与零重叠，则该直线*没有显著斜率*）。同样，这反映在p <0.05上。（由于p <0.001，该直线甚至*高度显著*上升。）

由于在我们的例子中，x变量和y变量彼此完全独立（我们知道这里两者都只是随机数；一般情况下，这需要检验！），我们也可以使用`pg.linear_regression`来计算z对x和y的多元线性回归（图12.2）：

```python
# Multiple linear regression
results = pg.linear_regression(df[['x', 'y']], df['z'])
print(results.round(2))

#       names  coef    se      T  pval    r2  adj_r2  CI[2.5%]  CI[97.5%]
# 0  Intercept  1.28  0.96   1.33  0.19  0.65    0.65     -0.63       3.19
# 1          x  0.42  0.03  13.52  0.00  0.65    0.65      0.36       0.48
# 2          y  0.02  0.10   0.20  0.84  0.65    0.65     -0.18       0.22
```

结果显示，*z对y没有显著依赖性*，因为（a）对应的p值远大于0.05（*pval* = 0.84），且（b）对应的95%-CI =[-0.18, 0.22]与零重叠。

请注意，`pg.linear_regression`可以通过许多强大的选项进行微调，例如，允许计算99.9%-CI、加权线性回归等。

为了充分发挥统计建模的威力，以下章节提供了一些线性回归分析的基础背景知识。

**代码：** `ISP_linearRegression.py`<sup>1</sup> 本节的完整源代码。

### 12.2 设计矩阵与公式

#### 12.2.1 示例1：简单线性回归

假设有7个数据点 $\{y_i, x_i\}$，其中 $i = 1, 2, ..., 7$。简单线性回归模型为

$$y_i = \beta_0 + \beta_1 x_i + \epsilon_i, \quad (12.1)$$

其中 $\beta_0$ 是y轴截距，$\beta_1$ 是回归直线的斜率。该模型可以用矩阵形式表示为

$$\begin{bmatrix} y_1 \\ y_2 \\ y_3 \\ y_4 \\ y_5 \\ y_6 \\ y_7 \end{bmatrix} = \begin{bmatrix} 1 & x_1 \\ 1 & x_2 \\ 1 & x_3 \\ 1 & x_4 \\ 1 & x_5 \\ 1 & x_6 \\ 1 & x_7 \end{bmatrix} \cdot \begin{bmatrix} \beta_0 \\ \beta_1 \end{bmatrix} + \begin{bmatrix} \epsilon_1 \\ \epsilon_2 \\ \epsilon_3 \\ \epsilon_4 \\ \epsilon_5 \\ \epsilon_6 \\ \epsilon_7 \end{bmatrix} \quad (12.2)$$

其中右侧矩阵的第一列全为1，代表y轴截距项，而第二列包含x值。这个矩阵被称为“设计矩阵”。（第12.3节展示了如何用Python求解这些方程以得到 $\beta_i$。）

#### 12.2.2 示例2：二次拟合

对给定数据进行二次拟合的方程为

$$y_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2 + \epsilon_i, \quad (12.3)$$

这可以改写为矩阵形式：

$$\begin{bmatrix} y_1 \\ y_2 \\ y_3 \\ y_4 \\ y_5 \\ y_6 \\ y_7 \end{bmatrix} = \begin{bmatrix} 1 & x_1 & x_1^2 \\ 1 & x_2 & x_2^2 \\ 1 & x_3 & x_3^2 \\ 1 & x_4 & x_4^2 \\ 1 & x_5 & x_5^2 \\ 1 & x_6 & x_6^2 \\ 1 & x_7 & x_7^2 \end{bmatrix} \cdot \begin{bmatrix} \beta_0 \\ \beta_1 \\ \beta_2 \end{bmatrix} + \begin{bmatrix} \epsilon_1 \\ \epsilon_2 \\ \epsilon_3 \\ \epsilon_4 \\ \epsilon_5 \\ \epsilon_6 \\ \epsilon_7 \end{bmatrix} \quad (12.4)$$

请注意，未知参数 $\beta_i$ 仅以线性方式进入，而二次分量被限制在（已知的）数据矩阵中。因此，确定参数 $\beta_i$ 所需的拟合是*线性*拟合，即使曲线是二次的！

#### 12.2.3 多元线性回归

如果我们有真正独立的变量，*多元线性回归*（或*多重回归*）是简单线性回归的直接扩展。

例如，让我们来看一个带有协变量（即自变量）$w_i$ 和 $x_i$ 的*多重回归*。假设数据是7次观测，对于每个要预测的观测值（$y_i$），有两个也被观测到的协变量 $w_i$ 和 $x_i$。要研究的模型是

$$y_i = \beta_0 + \beta_1 w_i + \beta_2 x_i + \epsilon_i, \quad (12.5)$$

该模型可以用矩阵形式写为

$$\begin{bmatrix} y_1 \\ y_2 \\ y_3 \\ y_4 \\ y_5 \\ y_6 \\ y_7 \end{bmatrix} = \begin{bmatrix} 1 & w_1 & x_1 \\ 1 & w_2 & x_2 \\ 1 & w_3 & x_3 \\ 1 & w_4 & x_4 \\ 1 & w_5 & x_5 \\ 1 & w_6 & x_6 \\ 1 & w_7 & x_7 \end{bmatrix} \cdot \begin{bmatrix} \beta_0 \\ \beta_1 \\ \beta_2 \end{bmatrix} + \begin{bmatrix} \epsilon_1 \\ \epsilon_2 \\ \epsilon_3 \\ \epsilon_4 \\ \epsilon_5 \\ \epsilon_6 \\ \epsilon_7 \end{bmatrix}, \quad (12.6)$$

#### 12.2.4 Patsy——公式语言

描述统计公式的微型语言最早在*R*和*S*语言中使用。现在通过Python包*patsy*，它在Python中也可用。

例如，如果我们有一个变量 $y$，并且想让它对另一个变量 $x$ 进行回归，我们可以简单地写成

$$y \sim x$$ (12.7)

在公式语言中，默认会自动假设一个截距。一个更复杂的情况是，$y$ 依赖于变量 $x$、$a$、$b$ 以及 $a$ 和 $b$ 的交互作用，可以表示为

$$y \sim x + a + b + a : b$$ (12.8)

这种公式语言基于Wilkinson和Rogers引入的符号（Wilkinson and Rogers, 1973）。表12.1中的符号用于右侧以表示不同的交互作用。完整的描述可以在 http://patsy.readthedocs.org 找到。

表12.1 公式语法最重要的元素

| 运算符 | 含义 |
| :--- | :--- |
| ~ | 分隔左侧和右侧。如果省略，则假定公式只有右侧 |
| + | 组合任一侧的项（集合并集） |
| - | 从左侧的项集中移除右侧的项（集合差集） |
| * | a*b 是 a + b + a:b 的简写 |
| / | a/b 是 a + a:b 的简写。当b嵌套在a内时使用（例如，州和县） |
| : | 计算左侧和右侧项之间的交互作用 |
| ** | 取左侧的一组项和右侧的一个整数n，计算该组项与自身进行n次*运算的结果 |

#### 12.2.5 设计矩阵

##### a) 定义

回归模型的一个非常通用的定义如下：

$$y = f(x, \epsilon)$$ (12.9)

对于线性回归模型，该模型可以改写为：

$$y = \mathbf{X} \cdot \beta + \epsilon,$$ (12.10)

矩阵 $\mathbf{X}$ 有时被称为模型的*设计矩阵*。对于简单线性回归和多重回归，相应的设计矩阵分别在公式12.2和12.6中给出。

<sup>1</sup> <ISP2e>/12_LinearModels/linearRegression/ISP_linearRegression.py.

给定一个包含 $n$ 个统计单元的数据集 $\{y_i, x_{i1}, \dots, x_{ip}\}_{i=1,\dots,n}$，线性回归模型假设因变量 $y_i$ 与 $p$ 维回归变量向量 $x_i$ 之间存在线性关系。这种关系通过一个扰动项或误差变量 $\epsilon_i$ 来建模，这是一个未被观测到的随机变量，它为因变量与回归变量之间的线性关系增加了噪声。因此，模型的形式为

$$y_i = \beta_0 + \beta_1 x_{i1} + \dots + \beta_p x_{ip} + \epsilon_i = \beta_0 + \mathbf{x}_i^T \cdot \boldsymbol{\beta} + \epsilon_i, \quad i = 1, \dots, n, \tag{12.11}$$

其中 $^T$ 表示转置，因此 $\mathbf{x}_i^T \cdot \boldsymbol{\beta}$ 是向量 $\mathbf{x}_i$ 和 $\boldsymbol{\beta}$ 之间的内积。

通常，这 $n$ 个方程被堆叠在一起，并以向量形式写为

$$\mathbf{y} = \beta_0 + \mathbf{X} \cdot \boldsymbol{\beta} + \boldsymbol{\varepsilon}, \tag{12.12}$$

其中

$$\mathbf{y} = \begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{pmatrix}, \quad \mathbf{X} = \begin{pmatrix} \mathbf{x}_1^T \\ \mathbf{x}_2^T \\ \vdots \\ \mathbf{x}_n^T \end{pmatrix} = \begin{pmatrix} x_{11} & \cdots & x_{1p} \\ x_{21} & \cdots & x_{2p} \\ \vdots & \ddots & \vdots \\ x_{n1} & \cdots & x_{np} \end{pmatrix}, \quad \boldsymbol{\beta} = \begin{pmatrix} \beta_1 \\ \vdots \\ \beta_p \end{pmatrix}, \quad \boldsymbol{\varepsilon} = \begin{pmatrix} \varepsilon_1 \\ \varepsilon_2 \\ \vdots \\ \varepsilon_n \end{pmatrix}. \tag{12.13}$$

关于术语和一般用法的一些说明：

- $y_i$ 被称为 *被回归变量*、*内生变量*、*响应变量*、*测量变量* 或 *因变量*。决定数据集中哪个变量被建模为因变量，哪些被建模为自变量，可能基于一个假设，即其中一个变量的值是由其他变量引起或直接影响的。或者，也可能出于操作上的原因，需要用其他变量来建模其中一个变量，在这种情况下，不需要假设因果关系。
- $\mathbf{x}_i$ 被称为 *回归变量*、*外生变量*、*解释变量*、*协变量*、*输入变量*、*预测变量* 或 *自变量*。（术语 *自变量* 是相对于 *因变量* 而言的，但不要与 *独立随机变量* 混淆，后者中的“独立”表示这些变量不依赖于任何其他事物）。
  - 通常，常数项被包含为回归变量之一。例如，我们可以取 $x_{i0} = 1$，其中 $i = 1, \dots, n$，从而将方程 12.12 简化为方程 12.10。$\boldsymbol{\beta}$ 中对应的元素被称为 *截距*。许多线性模型的统计推断过程都要求存在截距，因此即使理论考虑表明其值应为零，也常常将其包含在内。
  - 有时，其中一个回归变量可以是另一个回归变量或数据的非线性函数，例如在多项式回归和分段回归中。只要模型在参数向量 $\beta$ 上是线性的（参见方程 12.4），该模型就仍然是 *线性* 的。
- $\beta$ 是一个 $p$ 维参数向量。其元素也被称为 *效应* 或 *回归系数*。线性回归中的统计估计和推断都集中在 $\beta$ 上。
- $\epsilon_i$ 被称为 *残差*、*误差项*、*扰动项* 或 *噪声*。这个变量捕捉了除回归变量 $x_i$ 之外所有影响因变量 $y_i$ 的其他因素。误差项与回归变量之间的关系，例如它们是否相关，是构建线性回归模型的关键一步，因为它将决定用于估计的方法。
- 如果在方程 12.11 中 $p = 1$，我们得到的是 *简单线性回归*，对应于方程 11.4。如果 $i > 1$，我们讨论的是 *多元线性回归* 或 *多重线性回归*（参见方程 12.6）。

##### b) 示例：单因素方差分析

**单因素方差分析（单元均值模型）** 此示例演示了一个具有 3 组和 7 个观测值的单因素方差分析（ANOVA）。给定的数据集中，前三个观测值属于第一组，接下来的两个观测值属于第二组，最后两个观测值来自第三组。如果要拟合的模型只是每组的均值，那么模型为

$$y_{ij} = \mu_i + \epsilon_{ij} , \quad i = 1, 2, 3 \qquad (12.14)$$

可以写成

$$\begin{bmatrix} y_1 \\ y_2 \\ y_3 \\ y_4 \\ y_5 \\ y_6 \\ y_7 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 1 \end{bmatrix} \cdot \begin{bmatrix} \mu_1 \\ \mu_2 \\ \mu_3 \end{bmatrix} + \begin{bmatrix} \epsilon_1 \\ \epsilon_2 \\ \epsilon_3 \\ \epsilon_4 \\ \epsilon_5 \\ \epsilon_6 \\ \epsilon_7 \end{bmatrix} \qquad (12.15)$$

需要强调的是，在此模型中 $\mu_i$ 代表第 $i$ 组的均值。

这种对分类或有序变量的编码方式，其中每个类别的存在/缺失由 0/1 表示，被称为变量的“虚拟编码”或“独热编码”。

**单因素方差分析（相对于参考组的偏移）** ANOVA 模型也可以等价地写成每个组参数 $\tau_i$ 是相对于某个总体参考值的偏移。通常，这个参考点被取为所考虑的组之一。这在比较多个处理组与对照组的背景下是有意义的，其中对照组被视为“参考”。在此示例中，选择第 1 组作为参考组。因此，要拟合的模型为：

$$y_{ij} = \mu + \tau_i + \epsilon_{ij} \ , \ i = 1, 2, 3 \qquad (12.16)$$

约束条件是 $\tau_1$ 为零。

$$\begin{bmatrix} y_1 \\ y_2 \\ y_3 \\ y_4 \\ y_5 \\ y_6 \\ y_7 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 0 & 0 \\ 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 0 \\ 1 & 0 & 1 \\ 1 & 0 & 1 \end{bmatrix} \cdot \begin{bmatrix} \mu \\ \tau_2 \\ \tau_3 \end{bmatrix} + \begin{bmatrix} \epsilon_1 \\ \epsilon_2 \\ \epsilon_3 \\ \epsilon_4 \\ \epsilon_5 \\ \epsilon_6 \\ \epsilon_7 \end{bmatrix} \qquad (12.17)$$

在此模型中，$\mu$ 是参考组的均值，$\tau_i$ 是第 $i$ 组与参考组的差异。$\tau_1$ 未包含在矩阵中，因为它与参考组（自身）的差异必然为零。

### 12.3 使用 Python 进行线性回归分析

#### 12.3.1 示例 1：带置信区间的直线拟合

对于单变量分布，基于标准差的 95% 置信区间表示我们期望包含 95% 数据的区间，而基于均值标准误的置信区间表示以 95% 概率包含真实均值的区间。对于直线拟合，我们也有这两种类型的置信区间（一种针对数据，一种针对拟合参数），它们如图 12.3 所示。

对应的方程是方程 11.4，公式语法由方程 12.7 给出。

**代码：ISP_fitLine.py** 线性回归拟合，输出如图 12.3 所示。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_244_0.png)

图 12.3 回归，包含均值的置信区间以及预测数据的置信区间。橙色虚线显示均值的置信区间；绿色虚线显示预测数据的置信区间。相应代码可在 `ISP_fitLine.py` 中找到。

#### 12.3.2 示例 2：带噪声的二次多项式

为了了解如何使用不同的模型来评估给定的数据集，让我们看一个简单的例子：拟合一条带噪声的、略微呈二次曲线的数据。让我们从 `numpy` 中实现的算法开始，对数据进行线性、二次和三次曲线拟合。

```
In [1]: import numpy as np
   ...: import matplotlib.pyplot as plt

In [2]: ''' 生成一个带噪声的、略微呈二次的数据集 '''
   ...: x = np.arange(100)
   ...: y = 150 + 3*x + 0.03*x**2 + 5*np.random.randn(len(x))
   ...:

In [3]: # 为线性、二次和三次拟合创建设计矩阵
   ...: M1 = column_stack((np.ones_like(x), x))
   ...: M2 = column_stack((np.ones_like(x), x, x**2))
   ...: M3 = column_stack((np.ones_like(x), x, x**2, x**3))
   ...:
   ...: # 使用 statsmodels 的等效替代方案是
   ...: # M1 = sm.add_constant(x)
   ...:
In [4]: # 求解方程
   ...: p1 = np.linalg.lstsq(M1, y)
   ...: p2 = np.linalg.lstsq(M2, y)
   ...: p3 = np.linalg.lstsq(M3, y)
   ...:
```

## 12.3 使用Python进行线性回归分析

![](img/4c660afbaf98aaf539f6092ddd0e7e41_245_0.png)

图 12.4 一个带噪声的、略呈二次曲线的数据集，上面叠加了线性、二次和三次拟合曲线。二次和三次曲线几乎完全重合

```
In [5]: np.set_printoptions(precision=3)

In [6]: print(f'Coefficients from the linear fit: {p1[0]}')
Coefficients from the linear fit:
[ 100.42   5.98]

In [7]: print(f'Coefficients from the quadratic fit: {p2[0]}')
Coefficients from the quadratic fit:
[ 1.48e+02  3.10e+00  2.91e-02]

In [8]: print(f'Coefficients from the cubic fit: {p3[0]}')
Coefficients from the cubic fit:
[ 1.47e+02  3.12e+00  2.84e-02  4.81e-06]
```

通过这个简单的解析解，我们可以得到线性、二次和三次模型的拟合系数（公式12.11中的 $\beta_i$）。正如我们在图12.4中看到的，二次和三次拟合都很好，且本质上难以区分。

如果我们想找出哪个是“更好”的拟合，可以使用 *statsmodels* 提供的工具来再次拟合模型。使用 *statsmodels*，我们不仅能获得最佳拟合参数，还能获得关于模型的大量附加信息：

```
In [9]: '''Solution with the tools from statsmodels'''
    ...: import statsmodels.api as sm
    ...:
    ...: Res1 = sm.OLS(y, M1).fit()
    ...: Res2 = sm.OLS(y, M2).fit()
    ...: Res3 = sm.OLS(y, M3).fit()

In [10]: print(Res1.summary2())
```

```
Results: Ordinary least squares
==============================================================================
Model:              OLS              Adj. R-squared:         0.983
Dependent Variable: y                AIC:                    909.6344
Date:               2015-06-27 13:50 BIC:                    914.8447
No. Observations:   100              Log-Likelihood:         -452.82
Df Model:           1                F-statistic:            5818.
Df Residuals:       98               Prob (F-statistic):     4.46e-89
R-squared:          0.983            Scale:                  512.18
------------------------------------------------------------------------------
                 Coef.    Std.Err.      t      P>|t|     [0.025    0.975]
------------------------------------------------------------------------------
const          100.4163     4.4925   22.3519   0.0000    91.5010  109.3316
x1               5.9802     0.0784   76.2769   0.0000     5.8246    6.1358
------------------------------------------------------------------------------
Omnibus:           10.925   Durbin-Watson:           0.131
Prob(Omnibus):      0.004   Jarque-Bera (JB):        6.718
Skew:               0.476   Prob(JB):                0.035
Kurtosis:           2.160   Condition No.:           114
==============================================================================
```

```
In [11]: print(f'The AIC-value is {Res1.aic:4.1f} for the
         linear fit,\n' +
         f'{Res2.aic:4.1f} for the quadratic fit, and \n' +
         f'{Res3.aic:4.1f} for the cubic fit')

The AIC-value is 909.8 for the linear fit,
578.7 for the quadratic fit, and
580.2 for the cubic fit
```

在下一节中，我们将详细解释所有这些参数的含义。这里我只想指出 *AIC值*，即 *赤池信息准则*，它可用于评估模型质量：AIC值越低，模型越好。我们看到二次模型的AIC值最低，因此是最佳模型：它提供了与三次模型相同的拟合质量，但使用了更少的参数来实现该质量。

在进入下一个示例之前，让我展示如何使用公式语言执行相同的拟合，而无需手动生成设计矩阵，以及如何提取例如模型参数、标准误差和置信区间。请注意，使用 *pandas* DataFrame 允许Python为各个参数添加信息。

```
In [14]: '''Formula-based modeling '''
    ...: import pandas as pd
    ...: import statsmodels.formula.api as smf
    ...:
    ...: # Turn the data into a pandas DataFrame so that we
    ...: # can address them in the formulas with their name
    ...: df = pd.DataFrame({'x':x, 'y':y})
    ...:
    ...: # Fit the models, and show the results
    ...: Res1F = smf.ols('y~x', df).fit()
    ...: Res2F = smf.ols('y ~ x+I(x**2)', df).fit()
    ...: Res3F = smf.ols('y ~ x+I(x**2)+I(x**3)', df).fit()

In [15]: Res2F.params  # show e.g. parameters for quadratic fit
Out[15]:
Intercept    148.022539
x              3.043490
I(x ** 2)     0.029454
dtype: float64

In [16]: Res2F.bse    # standard errors
Out[16]:
Intercept    1.473074
x            0.068770
I(x ** 2)    0.000672
dtype: float64

In [17]: Res2F.conf_int()    # 95%-CI
Out[17]:
                0          1
Intercept  145.098896  150.946182
x            2.907001    3.179978
I(x ** 2)    0.028119    0.030788
```

代码：ISP_modelImplementations.py⁴ 在Python中求解线性回归模型的三种方法。

### 12.4 线性回归模型的结果

线性回归模型的输出，例如图12.4中的那个，起初可能令人望而生畏。由于理解这类输出是迈向更复杂模型的有价值一步，我将在下面通过一个简单的例子，逐步解释输出内容。我们将使用Python来探索线性回归的拟合度量：决定系数（R²）、假设检验（F、T、Omnibus）以及其他度量。⁵

⁴ <ISP2e>/12_LinearModels/modelImplementations/ISP_modelImplementations.py。
⁵ 以下内容基于Connor Johnson的博客（http://connor-johnson.com/2014/02/18/linear-regression-with-python/），经作者许可使用。

#### 12.4.1 示例：英国的烟草与酒精

首先，我们将查看来自DASL库（https://dasl.data description.com/datafile/tobacco-and-alcohol）的一个小数据集，该数据集涉及英国不同地区烟草和酒精购买量之间的相关性。该数据集的一个有趣特征是北爱尔兰被报告为一个异常值。尽管如此，我们将使用此数据集来描述两种计算线性回归的工具。我们将交替使用 *statsmodels* 和 *sklearn* 模块来计算线性回归，同时使用 *pandas* 进行数据管理，使用 *matplotlib* 进行绘图。首先，我们将导入模块，将数据加载到Python中，并查看它们（图12.5）：

```
In [1]: import numpy as np
    ...: import pandas as pd
    ...: import matplotlib as mpl
    ...: import matplotlib.pyplot as plt
    ...: import statsmodels.formula.api as sm
    ...: from sklearn.linear_model import LinearRegression
    ...: from scipy import stats
    ...:
```

```
In [2]: data_str = '''Region Alcohol Tobacco
    ...: North 6.47 4.03
    ...: Yorkshire 6.13 3.76
    ...: Northeast 6.19 3.77
    ...: East_Midlands 4.89 3.34
    ...: West_Midlands 5.63 3.47
    ...: East_Anglia 4.52 2.92
    ...: Southeast 5.89 3.20
    ...: Southwest 4.79 2.71
    ...: Wales 5.27 3.53
    ...: Scotland 6.08 4.51
    ...: Northern_Ireland 4.02 4.56'''
    ...: from io import StringIO
    ...: df = pd.read_csv(StringIO(data_str),
    ...:                  delim_whitespace=True)
    ...:
```

```
In [3]: # Plot the data
    ...: df.plot('Tobacco', 'Alcohol', style='o')
    ...: plt.ylabel('Alcohol')
    ...: plt.title('Sales in Several UK Regions')
    ...: plt.show()
    ...:
```

拟合模型，暂时忽略异常值（即最后一个数据点）非常容易：

```
In [4]: result = sm.ols('Alcohol ~ Tobacco', df[:-1]).fit()
    ...: print(result.summary())
    ...:
```

### 12.4 线性回归模型的结果

![](img/4c660afbaf98aaf539f6092ddd0e7e41_249_0.png)

图 12.5 英国酒精销售量与烟草销售量的关系。我们注意到似乎存在线性趋势，以及一个异常值，对应于北爱尔兰

请注意，使用statsmodels的 `formula.api` 模块会自动添加截距项。这给出了

```
OLS Regression Results
==============================================================================
Dep. Variable:                Alcohol   R-squared:                       0.615
Model:                            OLS   Adj. R-squared:                  0.567
Method:                 Least Squares   F-statistic:                     12.78
Date:                Sun, 27 Apr 2014   Prob (F-statistic):            0.00723
Time:                        13:19:51   Log-Likelihood:                -4.9998
No. Observations:                  10   AIC:                             14.00
Df Residuals:                       8   BIC:                             14.60
Df Model:                           1                                          
Covariance Type:            nonrobust                                          
==============================================================================
                 coef    std err          t      P>|t|      [95.0% Conf. Int.]
------------------------------------------------------------------------------
Intercept      2.0412      1.001      2.038      0.076        -0.268     4.350
Tobacco        1.0059      0.281      3.576      0.007         0.357     1.655
==============================================================================
Omnibus:                        2.542   Durbin-Watson:                   1.975
Prob(Omnibus):                  0.281   Jarque-Bera (JB):                0.904
Skew:                          -0.014   Prob(JB):                        0.636
Kurtosis:                       1.527   Cond. No.                         27.2
==============================================================================
```

现在我们得到了一个非常漂亮的数字表格——起初看起来相当令人畏惧。为了解释各个数字的含义，我将逐一进行说明。

摘要中列出的大多数值都可以通过 `result` 对象获取。例如，$R^2$ 值可以通过 `result.rsquared` 获得。如果你使用的是IPython，你可以输入 `result.` 然后按TAB键，以查看 `result` 对象所有可能属性的列表。

#### 12.4.2 模型特性

**a) 自由度**

OLS 回归结果分为三个部分。第一部分包含模型的特性。第一个表格的左列大多是不言自明的。模型的自由度（Df）是预测变量或解释变量的数量。残差的自由度是观测值数量减去模型的自由度，再减去一（用于偏移量）。

平方和变量 $SS_{xx}$ 已在第 11.3 节中定义。$n$ 是观测值数量，$k$ 是回归参数的数量。例如，如果你拟合一条直线，$k = 2$。并且如上所述（第 11.3 节），$\hat{y}_i$ 表示拟合的模型值，$\bar{y}$ 表示均值。除了这些，还将使用以下变量：

- $DF_{\text{mod}} = k - 1$ 是（校正的）模型自由度。（“-1”源于我们只关心相关性，而不关心数据的绝对偏移量。）
- $DF_{\text{res}} = n - k$ 是残差自由度
- $DF_{\text{tot}} = n - 1$ 是（校正的）总自由度。水平线回归是零假设模型。

对于带截距的多元回归模型，$DF_{\text{mod}} + DF_{\text{res}} = DF_{\text{tot}}$。

- $MS_{\text{mod}} = SS_{\text{mod}} / DF_{\text{mod}}$：模型均方
- $MS_{\text{res}} = SS_{\text{res}} / DF_{\text{res}}$：残差均方。对于多元回归模型，$MS_{\text{res}}$ 是 $\sigma^2$ 的无偏估计。
- $MS_{\text{tot}} = SS_{\text{tot}} / DF_{\text{tot}}$：总均方，即 y 变量的样本方差。

**b) $R^2$ 值**

正如我们在第 11.3 节中已经看到的，$R^2$ 值表示 y 变量中由 x 变量变化引起的变异比例。对于简单线性回归，$R^2$ 值是样本相关系数 $r_{xy}$ 的平方。对于带截距的多元线性回归（包括简单线性回归），$R^2$ 值定义为

$$R^2 = \frac{SS_{\text{mod}}}{SS_{\text{tot}}}$$

**c) $\bar{R}^2$ —— 调整后的 $R^2$ 值**

为了评估模型质量，许多研究者更喜欢使用调整后的 $R^2$ 值，通常用 $\bar{R}$ 上方的横线表示，它对模型中参数过多的情况进行了惩罚。

以下是 $\bar{R}^2$ 定义背后的逻辑：$R^2$ 定义为 $R^2 = 1 - SS_{\text{res}}/SS_{\text{tot}}$ 或 $1 - R^2 = SS_{\text{res}}/SS_{\text{tot}}$。为了考虑回归参数 $p$ 的数量，将*调整后的 R 平方*值定义为

$$1 - \bar{R}^2 = \frac{\text{残差方差}}{\text{总方差}} \quad (12.19)$$

其中（样本）*残差方差*由 $SS_{\text{res}}/DF_{\text{res}} = SS_{\text{res}}/(n - k)$ 估计，（样本）*总方差*由 $SS_{\text{tot}}/DF_{\text{tot}} = SS_{\text{tot}}/(n - 1)$ 估计。因此，

$$1 - \bar{R}^2 = \frac{SS_{\text{res}}/(n - k)}{SS_{\text{tot}}/(n - 1)} = \frac{SS_{\text{res}}}{SS_{\text{tot}}} \frac{n - 1}{n - k} \quad (12.20)$$

所以

$$\bar{R}^2 = 1 - \frac{SS_{\text{res}}}{SS_{\text{tot}}} \frac{n - 1}{n - k} = 1 - (1 - R^2) \frac{n - 1}{n - k} \quad (12.21)$$

##### d) F 检验

对于带截距的多元回归模型，

$$Y_j = \alpha + \beta_1 X_{1j} + \dots + \beta_n X_{nj} + \epsilon_i = \alpha + \sum_{i=1}^n \beta_i X_{ij} + \epsilon_j = E(Y_j|X) + \epsilon_j \quad (12.22)$$

在最后一行中，$E(Y_j|X)$ 表示“给定 X 时 Y 的期望值”。
我们想要检验以下零假设和备择假设：
$H_0: \beta_1 = \beta_2 = \dots = \beta_n = 0$
$H_1: \beta_j \neq 0$，对于至少一个 j 值
这个检验被称为*回归的整体 F 检验*。
记住，如果 $t_1, t_2, \dots, t_m$ 是独立的、$N(0, \sigma^2)$ 随机变量，那么 $\sum_{i=1}^m \frac{t_i^2}{\sigma^2}$ 是一个自由度为 $m$ 的 $\chi^2$（卡方）随机变量。可以证明，如果 $H_0$ 为真，并且残差是无偏的、同方差的（即所有函数值具有相同的方差）、独立的和正态的（见第 12.5 节），那么：

1. $SS_{\text{res}}/\sigma^2$ 服从自由度为 $DF_{\text{res}}$ 的 $\chi^2$ 分布。
2. $SS_{\text{mod}}/\sigma^2$ 服从自由度为 $DF_{\text{mod}}$ 的 $\chi^2$ 分布。
3. $SS_{\text{res}}$ 和 $SS_{\text{mod}}$ 是独立的随机变量。

如果 $u$ 是一个自由度为 $n$ 的 $\chi^2$ 随机变量，$v$ 是一个自由度为 $m$ 的 $\chi^2$ 随机变量，并且 $u$ 和 $v$ 独立，那么 $F = \frac{u/n}{v/m}$ 服从自由度为 $(n, m)$ 的 F 分布。

如果 $H_0$ 为真，

$$F = \frac{(SS_{\text{mod}}/\sigma^2)/DF_{\text{mod}}}{(SS_{\text{res}}/\sigma^2)/DF_{\text{res}}} = \frac{SS_{\text{mod}}/DF_{\text{mod}}}{SS_{\text{res}}/DF_{\text{res}}} = \frac{MS_{\text{mod}}}{MS_{\text{res}}}, \quad (12.23)$$

服从自由度为 $(DF_{\text{mod}}, DF_{\text{res}})$ 的 F 分布，并且与 $\sigma$ 独立。

我们可以在 Python 中直接检验这一点：

```
In [5]: N = result.nobs
   ...: k = result.df_model+1
   ...: dfm, dfe = k-1, N - k
   ...: F = result.mse_model / result.mse_resid
   ...: p = 1.0 - stats.f.cdf(F,dfm,dfe)
   ...: print(f'F-statistic: {F:.3f}, p-value: {p:.5f}')
   ...:
F-statistic: 12.785, p-value: 0.00723
```

这与上面模型摘要中的值相对应。

这里，`stats.f.cdf(F, m, n)` 返回形状参数为 $m = k-1 = 1$ 和 $n = N - k = 8$ 的 F 分布的累积和，直到 F 统计量 $F$。用一减去这个量，我们得到尾部的概率，它表示观察到比观察到的 F 统计量更极端的 F 统计量的概率。

##### e) 对数似然函数

统计学中一个非常常见的方法是*最大似然估计*的思想。其基本思想与 OLS（最小二乘）方法截然不同：在最小二乘方法中，模型是恒定的，响应的误差是可变的；相反，在最大似然方法中，数据响应值被视为恒定的，而模型的似然被最大化。（最大似然估计的概念在 Duda 等人 2004 年的著作中解释得非常好。）

对于经典线性回归模型（具有正态误差），我们有

$$\epsilon = y_i - \sum_{k=1}^n \beta_k x_{ik} = y_i - \hat{y}_i \in N(0, \sigma) \quad (12.24)$$

因此概率密度由下式给出

$$p(\epsilon_i) = \Phi\left(\frac{y_i - \hat{y}_i}{\sigma}\right) \quad (12.25)$$

其中 $\Phi(z)$ 是标准正态概率分布函数。独立样本的概率是各个概率的乘积

$$\Pi_{total} = \prod_{i=1}^{n} p(\epsilon_i) \quad (12.26)$$

*对数似然函数*定义为

$$\begin{aligned} \ln(\mathcal{L}) &= \ln(\Pi_{total}) \\ &= \ln\left[\prod_{i=1}^{n} \frac{1}{\sigma\sqrt{2\pi}} \exp\left(-\frac{(y_i - \hat{y}_i)^2}{2\sigma^2}\right)\right] \\ &= \sum_{i=1}^{n}\left[\ln\left(\frac{1}{\sigma\sqrt{2\pi}}\right) - \left(\frac{(y_i - \hat{y}_i)^2}{2\sigma^2}\right)\right] \end{aligned}$$

可以证明，$\sigma^2$ 的最大似然估计量是

$$E(\sigma^2) = \frac{SS_{\text{res}}}{n} \quad (12.27)$$

我们可以在 Python 中这样计算：

```
In [6]: N = result.nobs
...: SSR = result.ssr
...: sigma2 = SSR / N
...: L = (1.0/np.sqrt(2*np.pi*sigma2))**N * np.exp(-SSR/(2*sigma2))
...: print('ln(L) =', np.log( L ))
...:
ln(L) = -4.9998
```

这再次与模型摘要相符。

##### f) 统计模型的信息内容——AIC 和 BIC

要判断模型的质量，首先应该直观地检查残差。此外，还可以使用一些数值标准来评估统计模型的质量。这些标准代表了平衡模型准确性和简约性的各种方法。

上面我们已经遇到了*调整后的 $R^2$* 值，与 $R^2$ 值相比，如果模型中有太多的回归变量，它会减小。

其他常见的标准是 *赤池信息准则 (AIC)* 和 *施瓦茨* 或 *贝叶斯信息准则 (BIC)*，它们基于上一节描述的对数似然。这两种度量都对模型复杂度引入了惩罚，但 AIC 对复杂度的惩罚不如 BIC 严厉。*赤池信息准则 AIC* 由下式给出

$$AIC = 2 * k - 2 * ln(\mathcal{L})$$

施瓦茨或 *贝叶斯信息准则 BIC* 由下式给出

$$BIC = k * ln(N) - 2 * ln(\mathcal{L}).$$

这里，$N$ 是观测数量，$k$ 是参数数量，$\mathcal{L}$ 是似然。在本例中，我们有两个参数：斜率和截距。AIC 是不同模型之间信息损失的相对估计。BIC 最初是基于贝叶斯论证提出的，与信息概念无关。这两种度量仅在尝试在不同模型之间进行选择时使用。因此，如果我们有一个基于香烟销售的酒精销售回归模型，另一个包含香烟销售和打火机销售的酒精消费模型，那么我们应该选择 AIC 或 BIC 值较低的模型。

#### 12.4.3 模型系数及其解释

第 12.4.2 节模型摘要中的第二个块包含模型系数及其解释。

##### a) 系数

线性回归的 *系数* 或权重包含在 `result.params` 中，并作为 *pandas* Series 对象返回，因为我们使用了 *pandas* DataFrame 作为输入。这很方便，因为系数被命名以便于使用。

```
In [7]: result.params
Out[7]:
Intercept    2.0412
Tobacco      1.0059
dtype: float64
```

我们可以通过计算直接获得这个结果

$$\beta = (\mathbf{X}^T \cdot \mathbf{X})^{-1} \mathbf{X}^T \cdot \mathbf{y}.$$

这里，$\mathbf{X}$ 是设计矩阵，即预测变量作为列的矩阵，外加一列全为 1 的常数项；$\mathbf{y}$ 是响应变量的列向量，$\beta$ 是对应于 $\mathbf{X}$ 各列的系数列向量。在 Python 中：

```
In [8]: df['Ones'] = np.ones( len(df) )
   ...: Y = df.Alcohol[:-1]
   ...: X = df[['Tobacco', 'Ones']][:-1]
   ...:
```

注意：索引中的“-1”排除了最后一个数据点，即异常值北爱尔兰。

##### b) 标准误差

为了获得 *系数的标准误差*，我们将使用以下公式计算估计的预测变量系数 $\beta$ 的 *协方差-方差矩阵*，也称为 *协方差矩阵*

> $$C = cov(\beta) = \sigma^2(\mathbf{X}^T \cdot \mathbf{X})^{-1}.$$

这里，$\sigma^2$ 是方差，或残差的均方误差。标准误差是该协方差矩阵主对角线上元素的平方根。我们可以执行上述操作，并使用以下 Python 代码计算逐元素平方根，

```
In [9]: X = df.Tobacco[:-1]
   ...:
   ...: # 为常数截距项添加一列 1
   ...: X = column_stack( (np.ones_like(X), X) )
   ...:
   ...: # 执行矩阵乘法，
   ...: # 然后求逆
   ...: C = np.linalg.inv(X.T @ X)
   ...:
   ...: # 乘以残差的均方误差
   ...: C *= result.mse_resid
   ...:
   ...: # 取平方根
   ...: SE = np.sqrt(C)
   ...:
   ...: print(SE)
   ...:
[[ 1.00136021          nan]
 [         nan  0.28132158]]
```

##### c) t 统计量

我们使用 t 检验来检验给定预测变量系数为零的原假设，这意味着给定的预测变量对响应变量没有显著影响。备择假设是该预测变量确实对响应有贡献。在检验中，我们设定某个阈值，$\alpha = 0.05$ 或 $0.001$，计算相应的 t 值“T”，如果 $\Pr(T \geq |t|) < \alpha$，则我们在阈值 $\alpha$ 下拒绝原假设，否则我们未能拒绝原假设。t 检验通常允许我们评估不同预测变量的重要性，*假设模型的残差在零附近呈正态分布。* 如果残差不以这种方式表现，则表明变量之间存在某种非线性关系，并且它们的 t 检验不应用于评估单个预测变量的重要性。此外，最好尝试修改模型，使残差确实倾向于在零附近呈正态聚集。

t 统计量由感兴趣预测变量的系数（或因子）与其对应的标准误差之比给出。如果 $\beta$ 是我们预测变量的系数或因子向量，SE 是我们的标准误差，则 t 统计量由下式给出，

$$t_i = \beta_i / SE_{i,i}$$

因此，对于第一个因子，对应于我们示例中的斜率，我们有以下代码

```
In [10]: i = 1
   ...: beta = result.params[i]
   ...: se = SE[i,i]
   ...: t = beta / se
   ...: print(f't = {t:.3f}')
   ...:
t = 3.575
```

一旦我们有了 t 统计量，我们就可以计算在给定误差正态性假设下，观察到至少与我们已观察到的统计量一样极端的统计量的概率，使用以下代码

```
In [11]: N = result.nobs
   ...: k = result.df_model + 1
   ...: dof = N - k
   ...: p_onesided = stats.t(dof).sf(t)
   ...: p = p_onesided * 2.0
   ...: print(f'p = {p:.3f}')
   ...:
p = 0.007
```

这里，dof 是自由度，应该是八：观测数量 $N$ 减去参数数量，即两个。CDF 是 PDF 的累积和。我们感兴趣的是 t 统计量 t 右侧尾部的面积，因此我们计算该统计量的生存函数。然后我们将这个尾部概率乘以二，得到双尾概率。

##### d) 置信区间

置信区间是使用标准误差、我们 t 检验的 p 值以及具有 $N - k$ 自由度的 t 检验的临界值构建的，其中 $k$ 是观测数量，$P$ 是模型参数数量，即预测变量的数量。置信区间是基于我们的观察，我们期望找到感兴趣参数的值的范围。你会注意到，我们有一个预测变量系数和常数项的置信区间。较小的置信区间表明我们对估计的系数或常数项的值有信心。较大的置信区间表明估计项存在更大的不确定性或方差。再次让我重申，假设检验只是一个视角。此外，它是在十九世纪末和二十世纪初发展起来的视角，当时数据集通常较小且收集成本较高，数据科学家使用对数表进行算术运算。

置信区间由下式给出，

$$CI = \beta_i \pm z * SE_{i,i}$$

这里，$\beta_i$ 是估计的系数之一，$z$ 是 *临界值*，即获得小于 alpha 显著性水平的概率所需的 t 统计量，$SE_{i,i}$ 是标准误差。临界值是使用累积分布函数的逆计算的。在代码中，使用 t 分布的置信区间如下所示

```
In [12]: i = 0
    ...: # 估计的系数及其方差
    ...: beta, c = result.params[i], SE[i,i]
    ...: # t 统计量的临界值
    ...: N = result.nobs
    ...: P = result.df_model
    ...: dof = N - P - 1
    ...: z = stats.t( dof ).ppf(0.975)
    ...: # 置信区间
    ...: print(beta - z * c, beta + z * c)
    ...:
-0.2679 4.3504
```

#### 12.4.4 残差分析

第 243 页模型摘要中的第三个块包含表征残差的参数。如果这些参数明显偏离正态分布，那么模型很可能遗漏了数据的一个基本要素。

来自 `statsmodels.formula.api` 的 `OLS` 命令提供了关于模型残差的一些附加信息：Omnibus、Skewness、Kurtosis、Durbin-Watson、Jarque-Bera 和 Condition number。在下文中，我们将简要描述这些参数。

##### a) 偏度与峰度

偏度和峰度描述的是分布的形状（参见第6.1.3节）。*偏度*是衡量分布不对称性的指标。而*峰度*是衡量其弯曲程度的指标，具体指曲线的尖峭程度，对于正态分布的数据，其值约为3。这些值由以下公式定义：

$$S = \frac{\hat{\mu}_3}{\hat{\sigma}^3} = \frac{\frac{1}{N} \sum_{i=1}^N (y_i - \hat{y}_i)^3}{\left( \frac{1}{N} \sum_{i=1}^N (y_i - \hat{y}_i)^2 \right)^{3/2}}, \quad (12.34a)$$

$$K = \frac{\hat{\mu}_4}{\hat{\sigma}^4} = \frac{\frac{1}{N} \sum_{i=1}^N (y_i - \hat{y}_i)^4}{\left( \frac{1}{N} \sum_{i=1}^N (y_i - \hat{y}_i)^2 \right)^2} \quad (12.34b)$$

如你所见，$\hat{\mu}_3$ 和 $\hat{\mu}_4$ 分别是分布的三阶和四阶中心矩。
*超额峰度*定义为 $K - 3$，以确保其对于正态分布的值为零。
一种可能的Python实现方式如下：

```
In [13]: d = Y - result.fittedvalues
    ...:
    ...: S = np.mean( d**3.0 ) / np.mean( d**2.0 )**(3.0/2.0)
    ...: # equivalent to:
    ...: # S = stats.skew(result.resid, bias=True)
    ...:
    ...: K = np.mean( d**4.0 ) / np.mean( d**2.0 )**(4.0/2.0)
    ...: # equivalent to:
    ...: # K = stats.kurtosis(result.resid, fisher=False,
    ...: #                    bias=True)
    ...: print(f'Skewness: {S:.3f},  Kurtosis: {K:.3f}')
    ...:
Skewness: -0.014,  Kurtosis: 1.527
```

##### b) 综合检验

*综合检验*利用偏度和峰度来检验分布为正态的原假设。在此，我们考察的是残差的分布。如果我们得到一个非常小的 $P(Omnibus)$ 值，那么残差就不是围绕零呈正态分布的，我们或许应该更仔细地审视我们的模型。*statsmodels* 的 OLS 函数使用了 *stats.normaltest()* 函数：

```
In [14]: (K2, p) = stats.normaltest(result.resid)
    ...: print(f'Omnibus: {K2:.3f},  p = {p:.3f}')
    ...:
Omnibus: 2.542,  p = 0.281
```

因此，如果偏度或峰度任一指标提示非正态性，这个检验应该能捕捉到。

##### c) 杜宾-沃森检验

*杜宾-沃森检验*用于检测残差中是否存在自相关性（即相隔特定时间滞后的值之间的关系）。此处滞后阶数为1：

$$DW = \frac{\sum_{i=2}^{N} ((y_i - \hat{y}_i) - (y_{i-1} - \hat{y}_{i-1}))^2}{\sum_{i=1}^{N} (y_i - \hat{y}_i)^2} \quad (12.35)$$

```
In [15]: DW = np.sum( np.diff( result.resid.values )**2.0 ) \
        ...:     / result.ssr
        ...: print(f'Durbin-Watson: {DW:.3f}')
        ...:
Durbin-Watson: 1.975
```

##### d) 贾克-贝拉检验

*贾克-贝拉检验*是另一种考虑偏度（S）和峰度（K）的检验。原假设是分布为正态，因此偏度和超额峰度均等于零。不幸的是，在小样本情况下，当分布实际上确实是正态时，贾克-贝拉检验容易错误地拒绝原假设。

$$JB = \frac{N}{6} \left( S^2 + \frac{1}{4}(K - 3)^2 \right) \quad (12.36)$$

使用自由度为2的 $\chi^2$ 分布计算贾克-贝拉统计量，我们得到：

```
In [16]: JB = (N/6.0) * (S**2.0 + (1.0/4.0)*( K - 3.0 )**2.0)
        ...: p = stats.chi2(2).sf(JB)
        ...: print(f'JB-statistic: {JB:.3f},  p-value: {p:.3f}')
        ...:
JB-statistic: 0.904,  p-value: 0.636
```

##### e) 条件数

*条件数*衡量的是函数输出对其输入的敏感度。当两个预测变量高度相关时（称为*多重共线性*），这些预测变量的系数或因子会因数据或模型的微小变化而剧烈波动。理想情况下，相似的模型应该具有相似的系数，即大致相等。多重共线性可能导致数值矩阵求逆失败或产生不准确的结果（参见 Kaplan 2009）。回归分析中解决此问题的一种方法是*岭回归*技术，该技术在Python包 *sklearn* 中可用。

我们通过计算预测变量（包括常数向量1）乘积的特征值，然后取最大特征值与最小特征值之比的平方根来计算条件数。如果条件数大于30，则回归可能存在多重共线性。

```
In [17]: EV = np.linalg.eig( X * X.T )
   ...: print(EV)
   ...:
(array([  0.1841,  136.5153]),
 array([[-0.9633, -0.2683],
        [ 0.2683, -0.9633]]))
```

注意，$X.T * X$ 应该是 $(P + 1) \times (P + 1)$ 的矩阵，其中 $P$ 是模型的自由度（预测变量的数量），+1 表示为截距项添加的常数向量1。在我们的例子中，乘积应该是一个 $2 \times 2$ 矩阵，因此我们将有两个特征值。那么我们的条件数由下式给出：

```
In [18]: CN = np.sqrt( EV[0].max() / EV[0].min() )
   ...: print(f'Condition No.: {CN:.3f}')
   ...:
Condition No.: 27.229
```

我们的条件数略低于30（勉强过关！），所以我们勉强可以安心。

#### 12.4.5 与含离群值模型的比较

既然我们已经看到了一个具有合理线性度的线性回归示例，现在将其（以及第243页相应的模型结果）与一个包含显著离群值的示例进行比较。在实践中，离群值在被剔除之前应予以理解，因为它们可能非常重要。它们可能预示着一种新趋势或某些可能的灾难性事件。

```
In [19]: X = df[['Tobacco', 'Ones']]
   ...: Y = df.Alcohol
   ...: result = sm.OLS( Y, X ).fit()
   ...: result.summary()
   ...:
```

12.4 线性回归模型结果 255

```
OLS Regression Results
==============================================================================
Dep. Variable:                Alcohol   R-squared:                       0.050
Model:                            OLS   Adj. R-squared:                 -0.056
Method:                 Least Squares   F-statistic:                     0.4735
Date:                Sun, 27 Apr 2014   Prob (F-statistic):              0.509
Time:                        12:58:27   Log-Likelihood:                -12.317
No. Observations:                  11   AIC:                             28.63
Df Residuals:                       9   BIC:                             29.43
Df Model:                           1                                          
Covariance Type:            nonrobust                                          
==============================================================================
                 coef    std err          t      P>|t|      [95.0% Conf. Int.]
------------------------------------------------------------------------------
Intercept      4.3512      1.607      2.708      0.024         0.717     7.986
Tobacco        0.3019      0.439      0.688      0.509        -0.691     1.295
==============================================================================
Omnibus:                        3.123   Durbin-Watson:                   1.655
Prob(Omnibus):                  0.210   Jarque-Bera (JB):                1.397
Skew:                          -0.873   Prob(JB):                        0.497
Kurtosis:                       3.022   Cond. No.                         25.5
==============================================================================
```

#### 12.4.6 使用Sklearn进行回归

scikit-learn可以说是目前最先进的开源机器学习包（http://scikit-learn.org）。它提供了用于数据挖掘和数据分析的简单高效工具，涵盖监督学习和无监督学习。
它提供了以下工具：

- **分类** 识别新观测值属于哪个类别。
- **回归** 预测新样本的连续值。
- **聚类** 将相似对象自动分组。
- **降维** 减少需要考虑的随机变量数量。
- **模型选择** 比较、验证和选择参数与模型。
- **预处理** 特征提取和归一化。

这里我们将其用于回归分析的简单案例。
为了使用sklearn，我们需要以垂直向量的形式输入数据。

```
In [20]: data = df[['Alcohol', 'Tobacco']].values
   ...: X, Y = np.c_[data[:, 0]], np.c_[data[:, 1]]
```

接下来，我们创建回归对象并将数据拟合到它们。我们将考虑：i) 一个干净的数据集（它将更好地拟合线性回归），由除北爱尔兰外所有地区的数据组成；以及 ii) 一个包含原始数据的原始数据集。

```
In [21]: cln = LinearRegression()
   ...: org = LinearRegression()
   ...:
   ...: cln.fit(X[:-1], Y[:-1])
```

#### 12.4.7 结论

在采取任何行动之前，请先可视化你的数据。如果你的数据维度很高，那么至少使用箱线图检查几个切片。归根结底，你需要基于自己对领域的了解，对模型做出自己的判断。统计检验应该指导你的推理，但不应主导它。在大多数情况下，你的数据不会与大多数现有检验所做的假设相吻合。Nuzzo (2014) 撰写了一篇关于经典假设检验的非常有趣且公开可访问的文章。一种更直观——但也更数学化——的假设检验方法是贝叶斯分析（参见第14章）。

### 12.5 线性回归的假设与解释

#### 12.5.1 假设

使用标准估计技术的标准线性回归模型对预测变量、响应变量及其关系做出了一系列假设。目前已经开发了许多扩展方法，允许放宽这些假设中的每一个，在某些情况下甚至可以完全消除。通常，这些扩展会使估计过程更复杂、更耗时，并且可能还需要更多数据才能获得准确的模型。
以下是使用标准估计技术（例如普通最小二乘法）的标准线性回归模型所做的主要假设：

1.  *线性关系*：数据中应该存在线性关系！
2.  *同方差性*：方差相等
3.  *独立性*：残差中没有自相关
4.  *残差的正态性*
5.  *无或几乎没有多重共线性*：预测变量应该是独立的

让我更详细地讨论每一个假设：

-   **线性关系**：图12.7（安斯库姆四重奏）展示了如果选择了错误的模型，或者某些假设不成立，线性拟合可能变得毫无意义。为了使拟合有意义，响应变量应该是参数（回归系数）和预测变量的线性组合。请注意，这个假设远没有初看起来那么严格。例如，如果我们对一个变量求平方，并将平方值作为预测变量之一，我们就可以用线性回归拟合数据的多项式曲线（参见第12.2.2节）。这使得线性回归成为一个极其强大的工具。
-   **恒定方差**（又称同方差性）。这意味着不同的响应变量在其误差中具有相同的方差，无论预测变量的值如何。在实践中，如果响应变量可以在很宽的范围内变化，这个假设通常是不成立的。例如，一个预测收入为100,000美元的人，其实际收入很容易是80,000美元或120,000美元（标准差约为20,000美元），而另一个预测收入为10,000美元的人，不太可能有相同的20,000美元标准差，这将意味着他们的实际收入可能在-10,000美元到30,000美元之间的任何地方。（事实上，正如这所示，在许多情况下——通常是误差正态分布假设失效的相同情况——方差或标准差应该被预测为与均值成正比，而不是恒定。）当存在显著的异方差性时，简单线性回归估计方法给出的参数估计精度较低，并且会误导标准误差等推断量。

残差散点图通常是检查的好方法：如果数据不是同方差的，残差会随着预测变量值的增加而系统性地变窄或变宽。

-   **误差的独立性。** 这假设响应变量的误差彼此之间应该不相关。在时间序列中，情况通常并非如此：例如，当今天温度很高时，明天很可能至少是温暖的。相邻数据之间的关系可以通过自相关函数观察到，并通过*Durbin-Watson检验*进行量化。
-   **正态性** 当模型很好地描述数据时，残差应该是正态分布的（参见第7.1.2节）。如果残差随着预测变量的值系统性地变化，那么模型通常忽略了数据的一个重要方面。
-   **预测变量中缺乏多重共线性。** 对于标准的最小二乘估计方法，设计矩阵 **X** 必须具有满列秩 *p*；否则，我们就会遇到预测变量中*多重共线性*的情况。这个问题在 (Kaplan, 2009) 中得到了清晰而详细的分析。它可能由两个或多个相关的预测变量触发。例如，随着收入的增加，孩子的数量通常会减少，而在高尔夫球场花费的时间会增加。如果我们同时使用这两个变量作为预测变量，线性回归的结果将导致虚假的解，这些解可能取决于例如预测变量在模型中使用的顺序。

一个较少被提及的假设是，自变量是精确已知的，所有的变异性都来自残差。例如，看图12.8：当我们拟合 *y(x)*（橙色线）时，*x* 值是固定的，*y* 值中的残差（虚线）被最小化。相比之下，当我们拟合 *x(y)*（绿色线）时，*y* 值保持固定，点状残差被最小化。由此产生的两个拟合具有不同的斜率！

**代码：** `ISP_anscombe.py`<sup>6</sup> 用于生成安斯库姆四重奏的代码。

除了这些假设之外，数据的几个其他统计特性强烈影响不同估计方法的性能：

-   误差项与回归变量之间的统计关系在确定估计程序是否具有理想的抽样性质（如无偏性和一致性）方面起着重要作用。
-   $\mathbf{X}$ 中预测变量的排列或概率分布对 $\beta$ 估计的精度有重大影响。抽样和实验设计是统计学中高度发达的子领域，为收集数据以实现 $\beta$ 的精确估计提供了指导。

#### 12.5.2 解释多元线性回归模型

拟合的线性回归模型可用于识别单个预测变量 $x_j$ 与响应变量 $y$ 之间的关系，前提是模型中的所有其他预测变量都“保持固定”（公式12.11）。具体来说，$\beta_j$ 的解释是，当其他协变量保持不变时，$x_j$ 每变化一个单位，$y$ 的预期变化量。保持固定，即 $y$ 对 $x_j$ 的偏导数的期望值。这有时被称为 $x_j$ 对 $y$ 的*独特效应*。相比之下，$x_j$ 对 $y$ 的*边际效应*可以通过相关系数或简单的线性回归模型来评估，该模型将 $x_j$ 与 $y$ 联系起来；这个效应是 $y$ 对 $x_j$ 的全导数。

在解释回归结果时必须谨慎，因为一些回归变量可能不允许边际变化（例如虚拟变量或截距项），而另一些则无法保持固定。（回想一下第 12.2.2 节中多项式拟合的例子：不可能“保持 $t_j$ 固定”同时又改变 $t_j^2$ 的值。）

即使边际效应很大，独特效应也可能接近于零。这可能意味着其他协变量捕获了 $x_j$ 中的所有信息，因此一旦该变量进入模型，$x_j$ 对 $y$ 的变化就没有贡献了。相反，$x_j$ 的独特效应可能很大，而其边际效应却接近于零。如果其他协变量解释了 $y$ 的大部分变异，但它们主要以与 $x_j$ 所捕获的方式互补的方式来解释变异，就会发生这种情况。在这种情况下，在模型中包含其他变量会减少 $y$ 中与 $x_j$ 无关的变异性部分，从而加强与 $x_j$ 的明显关系。

“保持固定”这一表达的含义可能取决于预测变量值的产生方式。如果实验者根据研究设计直接设置预测变量的值，那么感兴趣的比较可能确实对应于预测变量已被实验者“保持固定”的单位之间的比较。或者，“保持固定”可以指在数据分析背景下进行的选择。在这种情况下，我们通过将注意力限制在恰好具有给定预测变量共同值的数据子集上来“保持变量固定”。这是在观察性研究中唯一可以使用的“保持固定”的解释。

在研究一个复杂的系统时，“独特效应”的概念很有吸引力，因为该系统中多个相互关联的组件会影响响应变量。在某些情况下，它可以被解释为与预测变量值相关的干预的因果效应。然而，有人认为，在许多情况下，当预测变量彼此相关且未按照研究设计分配时，多元回归分析未能阐明预测变量和响应变量之间的关系（Kaplan, 2009）。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_267_0.png)

**代码：** `ISP_simpleModels.py` 展示了一个示例。

### 12.6 自举法

另一种建模类型是*自举法*。有时我们有描述分布的数据，但不知道它是什么类型的分布。那么，如果我们想找出，例如，均值的置信值，我们能做什么呢？

答案是自举法。自举法是一种*重采样*方案，即从初始样本中反复抽取额外的样本，以提供其变异性估计。在初始样本分布未知的情况下，自举法特别有帮助，因为它提供了关于分布的信息。

Constantine Evans 的 *scikits.bootstrap* 包（https://github.com/cgevans/scikits-bootstrap）极大地促进了自举法在 Python 中的应用。

```
代码：ISP_bootstrapDemo.py 自举法示例，用于计算样本分布均值的置信区间。
```

### 12.7 练习

#### 1. 峰值观测

#### 相关性

首先从文件 `data/data_others/avgtemp.xls` 中读取奥地利最高气象观测站 Sonnblick 的年平均气温数据。然后计算温度与年份之间的皮尔逊相关系数、斯皮尔曼相关系数和肯德尔 tau 系数。

##### 回归

对于相同的数据，假设温度随时间线性增加，计算每年的温度增长。这个增长是否显著？

##### 正态性检验

对于回归模型的数据，通过检验残差是否正态分布（例如，使用 Kolmogorov-Smirnov 检验）来检查模型是否合适。

#### 2. 气候危机

- 从 https://www.esrl.noaa.gov/gmd/webdata/ccgg/trends/co2/co2_mm_mlo.txt 读取在夏威夷莫纳罗亚记录的 CO2 水平，并使用 `statsmodels` 函数 `seasonal_decompose` 去除季节性振荡。（参见第 11.7.1 节）
- 使用 *patsy* 公式语言，为数据拟合线性、二次和三次曲线。
- 绘制数据，并将拟合结果叠加在上面。
- 使用得到的 AIC 值来确定这三条曲线中哪一条对数据的拟合最好。

## 第 13 章
## 广义线性模型

数据可能因不同原因而离散。一种是它们是以离散方式获取的（例如，问卷中的等级）。另一种是范式只给出离散结果（例如，掷骰子）。为了分析此类数据，我们可以利用前面章节已经涵盖的*排序数据分析*工具。将此分析扩展到排序数据的统计模型需要引入*广义线性模型*（GLMs）。本章展示了如何使用 *Python* 提供的工具来实现*逻辑回归*，这是 GLMs 的一个常用应用。

### 13.1 比较和建模排序数据

有序数据有明确的排名，例如，“无—少—一些—多—非常多”。然而，它们不是连续的。对于此类*排序数据*的分析，我们可以使用第 8 章描述的秩次方法：

- **两组** 当比较三个或更多排序组时，我们可以使用 *Mann-Whitney 检验*（第 8.2.4 节）
- **三组或更多组** 当比较两个排序组时，我们可以使用 *Kruskal-Wallis 检验*（第 8.3.3 节）

*假设检验*为假设的概率提供一个值。而*线性回归建模*允许进行预测，并为线性依赖于给定输入的输出变量提供置信区间。但有一大类问题超出了这些要求。例如，假设我们想根据患者接受的麻醉剂量计算其手术存活的概率，并且我们想找出我们可以给患者多少麻醉剂，使得存活率至少为 95%。

这个问题的答案涉及统计建模和*逻辑回归*工具。如果涉及两个以上的有序（即自然排序）级别，则使用所谓的*有序逻辑回归*。

为了解决此类问题，引入了*广义线性模型*（GLMs），它将线性回归技术扩展到广泛的其他问题。全面介绍 GLMs 超出了本书的目标，我想推荐 Annette Dobson 的优秀著作 Dobson and Barnett (2018)。虽然 Dobson and Barnett 只提供了 *R* 和 *Stata* 的解决方案，但我为该书中的几乎所有示例开发了 *Python* 解决方案（https://github.com/thomas-haslwanter/dobson）。

在接下来的章节中，我想介绍一个常用的案例，*逻辑回归*，及其扩展到*有序逻辑回归*。所介绍的 *Python* 解决方案应能让读者自行解决类似问题，并对广义线性模型有一个简要的了解。

### 13.2 GLMs 的要素

这里仅描述*广义线性模型*（GLM）的一般原则。详情请参阅 Dobson and Barnett (2018) 的优秀著作。

一个 GLM 由三个要素组成：

1. 一个来自*指数族*的概率分布。
2. 一个线性预测器 $\eta = \mathbf{X} \cdot \beta$。
3. 一个连接函数 $g$，使得 $E(Y) = \mu = g^{-1}(\eta)$。

#### 13.2.1 指数族分布

指数族是一组具有特定形式的概率分布，如下所述。选择这种特殊形式是为了数学上的便利，基于一些有用的代数性质，同时也为了通用性，因为指数族在某种意义上是非常自然的分布集合。指数族包括许多最常见的分布，包括正态分布、指数分布、卡方分布、伯努利分布、泊松分布等等。（一个不属于指数族的常见分布是 t 分布。）

用数学术语来说，来自指数族的分布具有以下一般形式

$$f_X(x|\theta) = h(x)g(\theta) \exp[\eta(\theta) \cdot T(x)],$$

其中 $T(x)$、$h(x)$、$g(\theta)$、$\eta(\theta)$ 和 $A(\theta)$ 是已知函数（$g$ 与上一段中的“连接函数”不同）。尽管公式 13.1 看起来非常抽象，但它为大量不同统计模型的通用一致性处理提供了理论基础。

#### 13.2.2 线性预测器与连接函数

广义线性模型的线性预测器与*线性模型*中使用的相同。由此产生的术语不幸地相当令人困惑：

**一般线性模型**是形如 $y = \mathbf{X} \cdot \beta + \epsilon$ 的模型，其中 $\epsilon$ 服从正态分布（见第 12 章）。
**广义线性模型**涵盖了一类更广泛的模型，包括指数族中的所有分布*以及*一个连接函数。*线性预测器* $\eta = \mathbf{X} \cdot \beta$ 现在“只是”分布函数的一个元素，这提供了广义线性模型的灵活性。

*连接函数*是一个任意函数，唯一的要求是它连续且可逆。

### 13.3 广义线性模型 1：逻辑回归

到目前为止，我们一直在处理线性模型，其中输入的线性变化会导致输出的相应线性变化：

$$y = m * x + b + \epsilon .$$

然而，对于许多应用，这个模型并不合适。假设我们想根据病人接受的麻醉剂量来计算其手术后存活的概率。这个概率在两端都是有界的，因为它必须是 0 到 1 之间的值。

但是，如果我们不直接使用公式 13.2 的输出，而是用另一个函数将其包装起来，我们就可以实现这种有界关系。这里我们使用常用的*逻辑函数*来实现这一点：

$$p(y) = \frac{1}{1 + e^{\beta y + \alpha}} .$$

![](img/4c660afbaf98aaf539f6092ddd0e7e41_273_0.png)

图 13.1 航天飞机发射过程中 O 型圈故障作为温度的函数

##### 示例：挑战者号灾难

逻辑回归的一个好例子是模拟航天飞机发射过程中 O 型圈故障概率作为温度的函数。这里我们用逻辑回归模型来分析它，而在下一章我们将用贝叶斯建模的工具来研究它。

1986 年 1 月 28 日，美国航天飞机计划的第 25 次飞行以灾难告终，挑战者号航天飞机的一个火箭助推器在升空后不久爆炸，导致全部七名机组人员遇难。总统事故调查委员会得出结论，事故是由火箭助推器现场接头中的一个 O 型圈失效引起的，而这种失效是由于有缺陷的设计造成的，该设计使 O 型圈对包括外部温度在内的许多因素异常敏感。在之前的 24 次飞行中，有 23 次飞行的 O 型圈故障数据可用（有一次在海上丢失），这些数据在挑战者号发射前的晚上进行了讨论，但不幸的是，只有对应于 7 次发生损坏事件的飞行的数据被认为是重要的，并且这些数据被认为没有显示出明显的趋势（图 13.1 中的顶行点）。然而，完整数据集表明，随着温度降低，O 型圈故障有增加的趋势。完整数据集如下所示：

为了模拟 O 型圈故障的概率，我们可以使用*逻辑函数*（公式 13.3）：

给定一个 p 值，*二项分布*（第 6.2.2 节）确定了给定数量 *n* 次航天飞机发射的概率质量函数。这告诉我们在这 *n* 次发射中发生 0、1、2... 次故障的可能性有多大。

```
代码清单 13.1：L13_1_logitShort.py

# 导入标准包
import numpy as np
import os
import pandas as pd

# 额外包
from statsmodels.formula.api import glm
from statsmodels.genmod.families import Binomial

# 获取数据
inFile = '..\data\challenger_data.csv'
challenger_data = np.genfromtxt(inFile, skip_header=1,
                                usecols=[1, 2], missing_values='NA',
                                delimiter=',')
# 消除 NaN
challenger_data = challenger_data[~np.isnan(challenger_data[:, 1])]

# 创建一个数据框，包含适合拟合的列
df = pd.DataFrame()
df['temp'] = np.unique(challenger_data[:,0])
df['failed'] = 0
df['ok'] = 0
df['total'] = 0
df.index = df.temp.values

# 计算启动和故障次数
for ii in range(challenger_data.shape[0]):
    curTemp = challenger_data[ii,0]
    curVal  = challenger_data[ii,1]
# 以下几行在 df 中找到当前温度，并
# 将 'total' 以及 'failed' 或 'ok' 中的计数加一
    df.loc[curTemp,'total'] += 1
    if curVal == 1:
        df.loc[curTemp, 'failed'] += 1
    else:
        df.loc[curTemp, 'ok'] += 1

# 拟合模型

# --- >>> 开始统计 <<< ---
model = glm('ok + failed ~ temp', data=df, family=Binomial()).fit()
# --- >>> 停止统计 <<< ---

print(model.summary())
```

代码：ISP_logisticRegression.py¹ 显示了图 13.2 的完整代码。

¹ <ISP2e>/13_LogisticRegression/LogisticRegression/ISP_logisticRegression.py.

![](img/4c660afbaf98aaf539f6092ddd0e7e41_275_0.png)

图 13.2 O 型圈故障概率（红线）

总结一下，我们的模型中有三个要素：

- 1. 一个概率分布，它决定了给定试验中结果的概率（这里是二项分布）；
- 2. 一个线性模型，它将协变量（这里是温度）与变量（O 型圈的失败/成功）联系起来；以及
- 3. 一个*连接函数*，它包装线性模型以产生概率分布的参数（这里是逻辑函数）。

### 13.4 广义线性模型 2：有序逻辑回归

#### 13.4.1 模型

第 **13.3** 节展示了一个广义线性模型的例子——逻辑回归。在本节中，我想展示如何进一步从*是/否*决策推广到多组之一（*组*₁/*组*₂/*组*₃）的决策，从而进入数值优化领域。

²*有序逻辑回归*模型，也称为比例优势模型，由（McCullagh 1980; McCullagh and Nelder 1989）在 80 年代初提出，是一种专门为预测

> ² 本节经许可取自 Fabian Pedregosa 关于有序逻辑回归的博客，http://fa.bianp.net/blog/2013/logistic-ordinal-regression/.

有序变量而量身定制的广义线性模型，即离散的（如分类中）但可以排序的（如回归中）变量。它可以看作是上述逻辑回归模型向有序设置的扩展（图 13.3）。

$$P(y \leq j|X_i) = \phi(\theta_j - w^T X_i) = \frac{1}{1 + \exp(w^T X_i - \theta_j)}, \quad (13.4)$$

其中 $w$ 和 $\theta$ 是需要从数据中估计的向量，$\phi$ 是定义为 $\phi(t) = \frac{1}{1+\exp(-t)}$ 的逻辑函数。

与多类逻辑回归相比，我们增加了一个约束，即分隔不同类别的超平面对于所有类别都是*平行*的，也就是说，向量 $w$ 在所有类别中是共通的。为了决定 $X_i$ 将被预测到哪个类别，我们使用阈值向量 $\theta$。如果有 $K$ 个不同的类别，$\theta$ 是一个大小为 $K - 1$ 的非递减向量（即 $\theta_1 \leq \theta_2 \leq ... \leq \theta_{K-1}$）。然后，如果预测值 $w^T X$（回想一下它是一个线性模型）落在区间 $[\theta_{j-1}, \theta_j]$ 内，我们将分配类别 $j$。为了保持极端类别的相同定义，我们定义 $\theta_0 = -\infty$ 和 $\theta_K = +\infty$。

其直觉是，我们正在寻找一个向量 $w$，使得 $X \cdot w$ 产生一组值，这些值通过不同的阈值 $\theta_i$ 被很好地分隔到不同的类别中。我们选择逻辑函数来建模概率 $P(y \leq j|X_i)$，但其他

**图 13.3** 一个用不同颜色表示三个类别的玩具示例。还显示了系数向量 $\mathbf{w}$ 和阈值 $\theta_0$ 和 $\theta_1$。（图来自 Fabian Pedregosa，经许可使用）

![](img/4c660afbaf98aaf539f6092ddd0e7e41_276_0.png)

#### 13.4.2 优化

模型估计可以被表述为一个优化问题。在此，我们最小化模型的损失函数，该函数定义为负对数似然：

$$\mathcal{L}(w, \theta) = -\sum_{i=1}^n \log(\phi(\theta_{y_i} - w^T \cdot X_i) - \phi(\theta_{y_i-1} - w^T \cdot X_i)).$$

在此求和中，所有项对 $w$ 都是凸的，因此损失函数对 $w$ 是凸的。在求解中，我们将使用 `scipy.optimize` 中的函数 `fmin_slsqp`，在 $\theta$ 是一个非递减向量的约束下优化 $\mathcal{L}$。

利用公式 $\log(\phi(t))' = (1 - \phi(t))$，我们可以计算损失函数的梯度为：

$$\nabla_w \mathcal{L}(w, \theta) = \sum_{i=1}^n X_i (1 - \phi(\theta_{y_i} - w^T \cdot X_i) - \phi(\theta_{y_i-1} - w^T \cdot X_i))$$
$$\nabla_\theta \mathcal{L}(w, \theta) = \sum_{i=1}^n e_{y_i} \left(1 - \phi(\theta_{y_i} - w^T \cdot X_i) - \frac{1}{1 - \exp(\theta_{y_i-1} - \theta_{y_i})}\right) + e_{y_i-1} \left(1 - \phi(\theta_{y_i-1} - w^T \cdot X_i) - \frac{1}{1 - \exp(-(\theta_{y_i-1} - \theta_{y_i}))}\right),$$

其中 $e_i$ 是第 $i$ 个标准基向量。

#### 13.4.3 性能

Fabian Pedregosa 在机器学习中常用的数据集波士顿房价上，以平均绝对误差为标准比较了该模型的预测精度。为了得到一个有序变量，他将数值四舍五入到最接近的整数，这导致了一个规模为 506 * 13、包含 46 个不同目标值的问题。尽管精度提升不大，但该模型在这个特定数据集上确实给出了更好的结果（图 13.4）：

在此，有序逻辑回归是表现最好的模型，其次是线性回归模型和 scikit-learn 中实现的一对多逻辑回归模型。

代码：ISP_ordinalLogisticRegression.py³ 由 Fabian Pedregosa 提供的相应代码。它实现了上述算法的 Python 版本，使用了 scipy 的 optimize.fmin_slsqp 函数。该函数接受损失函数、前面提到的梯度以及一个在 $\theta$ 的不等式满足时大于 0 的函数作为参数。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_278_0.png)

![](img/4c660afbaf98aaf539f6092ddd0e7e41_279_0.png)

图 13.5 拥有 *iris setosa* 物种花朵的概率，作为花萼长度的函数

### 13.5 练习

#### 1. 找到正确的花

- 取 *iris-data*（见第 11.2.1 节），并绘制出对于哪些 *petal_length*，测量到的花朵属于 *iris setosa* 物种（见图 13.5）。
- 对数据拟合一条逻辑回归曲线，并将其叠加在图上。
- 找到仍然有 10% 概率拥有 *iris setosa* 的最大花萼长度。

## 第 14 章 贝叶斯统计

计算概率只是统计学的一部分。另一部分是对概率的解释——以及不同解释所带来的后果。

到目前为止，我们一直局限于 *频率派解释*，它将 *p* 解释为 *事件发生的频率*：如果一个实验结果的概率是 *p*，这意味着如果该实验重复 *N* 次（其中 *N* 是一个很大的数），那么我们将观察到这个特定结果 *N* * *p* 次。或者换句话说：给定某个模型，我们考察找到观测数据集的可能性。

*贝叶斯解释* 对 *p* 的理解则完全不同，它将 *p* 解释为我们对某个结果 *可能性的信念*。在这里，我们将观测数据视为固定，并考察找到某些模型参数的可能性。对于某些事件，这更有意义。例如，总统选举是一次性事件，我们永远不会有大量的 *N* 次重复。

### 14.1 贝叶斯解释与频率派解释

#### 14.1.1 贝叶斯定理

除了这种解释上的差异，贝叶斯方法还有另一个优势：它允许我们通过应用 *贝叶斯定理*，将 *先验知识* 引入概率 *p* 的计算中：

其最常见的形式是：

$$P(A|B) = \frac{P(B|A)\,P(A)}{P(B)}.$$
(14.1)

在贝叶斯解释中，概率衡量的是信念的程度。贝叶斯定理则将考虑证据前后对某个命题的信念程度联系起来。例如，假设我们有 50% 的把握相信一枚硬币正面朝上的可能性是反面的两倍。如果抛掷这枚硬币多次并观察结果，根据结果的不同，这种信念程度可能会上升、下降或保持不变。

> 伟大的经济学家和思想家约翰·梅纳德·凯恩斯说过：“当事实改变时，我的想法也会改变。您呢，先生？”这句话反映了一个贝叶斯派在看到证据后更新其信念的方式。

对于命题 A 和证据 B，

- P(A)，*先验概率*，是最初对 A 的信念程度。
- P(A|B)，*后验概率*，是考虑了 B 之后的信念程度。它可以读作“*给定 B 为真的情况下，A 的概率*”。
- 商 P(B|A)/P(B) 代表了 B 对 A 的支持程度。

如果可用的数据点数量很大，解释上的差异通常不会显著改变结果。然而，如果数据点数量很少，引入外部知识的可能性可能会显著改善对 *p* 的估计。

#### 14.1.2 贝叶斯示例

假设一个人告诉你他在火车上与某人进行了一次愉快的交谈。在对这次交谈一无所知的情况下，他与一位女性交谈的概率是 50%（假设说话者与男性或女性开始交谈的可能性相同）。现在假设他还告诉你他的交谈对象留着长发。现在他与一位女性交谈的可能性更大，因为女性比男性更有可能留长发。贝叶斯定理可以用来计算那个人是女性的概率。

为了说明这是如何做到的，令 W 表示与女性交谈的事件，L 表示与长发者交谈的事件。在此示例中，可以假设女性占总人口的一半。因此，在不知道其他任何信息的情况下，W 发生的概率是 P(W) = 0.5。

假设还知道 75% 的女性留长发，我们将其表示为 P(L|W) = 0.75（读作：给定事件 W，事件 L 的概率是 0.75，意味着在已知该人是女性（“事件 W”）的情况下，该人留长发（事件“L”）的概率是 75%）。同样，假设已知 15% 的男性留长发，或 P(L|M) = 0.15，其中 M 是 W 的互补事件，即与男性交谈的事件（假设每个人要么是男性，要么是女性）。

我们的目标是计算在已知该人留长发的情况下，交谈对象是女性的概率，或者用我们的符号表示，$P(W|L)$。使用贝叶斯定理的公式，我们有：

$$P(W|L) = \frac{P(L|W)P(W)}{P(L)} = \frac{P(L|W)P(W)}{P(L|W)P(W) + P(L|M)P(M)},$$

其中我们使用了 *全概率公式* 来展开 $P(L)$。将上述值代入此公式可以得到数值答案（代数乘法用“*”标注）。这得出：

$$P(W|L) = \frac{0.75 * 0.50}{0.75 * 0.50 + 0.15 * 0.50} = \frac{5}{6} \approx 0.83,$$

即，在已知该人留长发的情况下，交谈对象是女性的概率约为 83%。

另一种计算方法如下。最初，与女性交谈和与男性交谈的可能性相等，因此先验几率是 1:1。男性和女性留长发的各自概率是 15% 和 75%。女性留长发的可能性是男性的 5 倍。我们说似然比或贝叶斯因子是 5:1。几率形式的贝叶斯定理，也称为 *贝叶斯法则*，告诉我们该人是女性的后验几率也是 5:1（先验几率 1:1 乘以似然比 5:1）。用公式表示：

$$\frac{P(W|L)}{P(M|L)} = \frac{P(W)}{P(M)} \cdot \frac{P(L|W)}{P(L|M)}.$$

### 14.2 计算机时代的贝叶斯方法

贝叶斯定理以托马斯·贝叶斯牧师（1701–1761）的名字命名，他研究了如何计算二项分布概率参数的分布。因此它已经存在很长时间了。贝叶斯定理近年来在统计学中如此流行的原因是大规模计算能力的廉价普及。这使得我们可以对每一条新证据逐一进行后验概率的经验计算。这一点，结合马尔可夫链蒙特卡洛模拟等统计方法，使得全新的统计分析程序成为可能，并导致了不同哲学追随者之间所谓的“统计堑壕战”。如果你不相信我，请查看万维网上的相关讨论。

关于该主题的更多信息，请参考以下资料（按复杂度递增顺序排列）

-   维基百科，在“*贝叶斯……*”部分有一些很好的解释
-   《黑客的贝叶斯方法》
    C. 戴维森·皮隆，《pyMC实用入门》，参见第323页“网络资源”部分。
-   《PyMC用户指南》(http://pymc-devs.github.io/pymc/)：PyMC是一个非常强大的Python包，它使得应用MCMC技术变得非常简单。
-   《模式分类》并未回避数学，而是以实用的方式运用它，帮助你更深入地理解最重要的机器学习技术（Duda等人，2004年）。
-   《模式识别与机器学习》，克里斯托弗·毕晓普（2007年）所著的一本全面但通常相当技术性的书籍。

### 14.3 示例：马尔可夫链蒙特卡洛模拟

接下来，我们将重新分析上一章已经使用过的挑战者号灾难数据，但这次使用马尔可夫链蒙特卡洛（MCMC）模拟。（本章摘自优秀的《黑客的贝叶斯方法》（Pilon 2015，经作者许可））。

数据同样来自挑战者号灾难（参见第13.3节）。为了进行模拟，我们将使用*PyMC*，这是一个实现了贝叶斯统计模型和拟合算法的Python模块，包括MCMC模拟（http://pymc-devs.github.io/pymc/）。其灵活性和可扩展性使其适用于大量问题。除了核心采样功能外，PyMC还包括用于汇总输出、绘图、拟合优度和收敛诊断的方法。

PyMC提供了使贝叶斯分析尽可能无痛的功能。以下是其部分功能的简短列表：

-   使用马尔可夫链蒙特卡洛和其他算法拟合贝叶斯统计模型。
-   包含大量文档完善的统计分布。
-   包含用于建模高斯过程的模块。
-   创建包括表格和图表的摘要。
-   追踪结果可以保存为纯文本、Python pickle文件、SQLite或MySQL数据库，或HDF5存档。
-   可扩展：轻松整合自定义步进方法和非常规概率分布。
-   MCMC循环可以嵌入更大的程序中，并且可以使用Python的全部功能分析结果。

为了模拟O型环失效的概率，我们需要一个从1变为0的函数。我们再次应用逻辑函数：

$$p(t) = \frac{1}{1 + e^{\beta t + \alpha}}$$

在这个模型中，变量$\beta$描述函数从1变为0的速度，而$\alpha$表示这个变化的位置。

使用Python包PyMC，可以非常轻松地完成该模型的蒙特卡洛模拟：

```
# --- 执行MCMC模拟 ---
temperature = challenger_data[:, 0]
D = challenger_data[:, 1]  # 是否有缺陷？

# 定义alpha和beta的先验分布
# 'value' 设置模拟的起始参数
# 正态分布的第二个参数是“精度”，即标准差的倒数
beta = pm.Normal("beta", 0, 0.001, value=0)
alpha = pm.Normal("alpha", 0, 0.001, value=0)

# 定义温度的模型函数
@pm.deterministic
def p(t=temperature, alpha=alpha, beta=beta):
    return 1.0 / (1. + np.exp(beta * t + alpha))

# 通过伯努利随机变量将`p`中的概率与我们的观测值连接起来。
observed = pm.Bernoulli("bernoulli_obs", p, value=D,
                        observed=True)

# 将值组合成一个模型
model = pm.Model([observed, beta, alpha])

# 执行模拟
map_ = pm.MAP(model)
map_.fit()
mcmc = pm.MCMC(model)
mcmc.sample(120000, 100000, 2)
```

通过这次模拟，我们不仅获得了$\alpha$和$\beta$的最佳估计值，还获得了关于这些值不确定性的信息（图14.1）。

因此，O型环失效的概率曲线如下所示（图14.2）。

MCMC模拟的一个优点是它还提供了概率的置信区间（图14.3）：

![](img/4c660afbaf98aaf539f6092ddd0e7e41_285_0.png)

图14.1 来自MCMC模拟的alpha和beta的概率分布

![](img/4c660afbaf98aaf539f6092ddd0e7e41_285_1.png)

图14.2 O型环失效的概率，作为温度的函数

在挑战者号灾难当天，室外温度为华氏31度。给定此温度，缺陷发生的后验分布几乎可以肯定挑战者号将遭遇有缺陷的O型环。

```
代码：ISP_bayesianStats.py MCMC模拟的完整实现。
```

### 14.4 总结

贝叶斯方法提供了一个处理参数和模型不确定性的自然框架，并且已经变得非常流行，尤其是在机器学习等领域。然而，它在计算上要密集得多，因此通常借助现有工具（如PyMC或scikit-learn）来实现。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_286_0.png)

这也显示了像*Python*这样的自由开放语言的优势之一：它们提供了一种基于科学界现有工作进行构建的方式，只需要你的热情和奉献。因此，我想通过感谢Python社区为Python核心和Python包的开发所投入的大量工作来结束本书。我希望这本书能让你分享我对这门充满活力的语言的一些热情。

## 附录A
有用的编程工具

本章包含关于如何提升编程技能的信息。它将帮助你从投入编程的时间中获得最大价值，并确保你的程序可以被重用和后续调整。

### A.1 调试器

*调试器*是一种工具，它允许你在程序中的选定位置或发生错误时中断程序执行。这对于查找错误和解决问题非常有帮助。缺点是，为了*运行调试器*，需要加载额外的文件，而不仅仅是*执行代码*。请注意区分这两种模式，因为调试模式可能会明显变慢。

Python自带的调试器pdb使用起来有点繁琐。相反，你应该学习使用第2.3.5节介绍的某个IDE的调试器。

> **提示**
花时间去了解你所使用的IDE中的调试器。这将在你以后开发程序时节省大量时间。

文件<ISP2e>/App_DebugDemo/ISP_debug_demo.py展示了一个触发错误的示例。本节的第一个练习使用了该代码示例。

### A.2 测试工具

测试可以说是专业编码中最被低估的方面。但对于生成可信的程序来说，测试是不可或缺的。不同的框架可用于测试源代码。一个常用的框架是*基于函数的单元测试*，简称“unittest”。基于函数的测试遵循*xUnit*测试哲学。unittest的一个优点是它们已经包含在Python核心包中（[https://docs.python.org/3/library/unittest.html](https://docs.python.org/3/library/unittest.html)）。另一个流行的框架是*nose*，它扩展了unittest（[https://nose.readthedocs.io/](https://nose.readthedocs.io/)）。

但可能在Python中开始测试最简单的方法是*pytest*（[https://pytest.org](https://pytest.org)）。值得注意的是，*unittest*和*nose*测试套件也可以由*pytest*运行。*pytest*框架使得编写小型测试变得容易，同时也能扩展以支持应用程序和库的复杂功能测试。

为了展示测试背后的原理，让我在文件`test_sample.py`中给出一个非常简单的测试示例：

```
# test_sample.py的内容
def inc(x):
    """被测试的函数。将输入增加1。"""
    return x + 1

def test_answer():
    """检查函数'inc'是否提供正确结果的测试。"""
    assert inc(4) == 5
```

包含函数和测试的代码也可以分成两个单独的文件。为了演示编码错误的影响，我生成第二个文件`functions.py`，包含

```
def inc(x):
    """ 将输入增加1。是正确的。 """
    return x + 1

def dec(x):
    """ 应该将输入减少1。
    包含一个错误 """
    return x - 2
```

以及第三个名为`test_function.py`的文件，它测试`functions.py`中的函数：

```
import functions as fcn

def test_inc():
    """ 检查函数'inc'是否提供正确结果的测试。 """
    assert fcn.inc(4)==5
```

def test_dec():
    """ 检查函数 'dec' 是否提供正确结果的测试。 """
    assert fcn.dec(4)==3

将三个文件（test_sample.py、functions.py、test_functions.py）放在同一个文件夹中，我们可以在命令行终端中打开该文件夹，然后直接输入 `pytest`。在我的计算机上，这会产生以下结果：

```
============================= test session starts ==============================
platform win32 -- Python 3.7.6, pytest-5.3.2, py-1.8.0, pluggy-0.13.1
rootdir: D:\Users\thomas\Data\CloudStation\Books\sapy\testing
plugins: hypothesis-4.53.3
collected 3 items
test_functions.py .F                                                    [ 66%]
test_sample.py .                                                        [100%]

============================= FAILURES ==============================
_____________________________ test_dec ______________________________
def test_dec():
    """ 检查函数 'dec' 是否提供正确结果的测试。 """
>       assert fcn.dec(4)==3
E       assert 2 == 3
E        +  where 2 = <function dec at 0x000001A2881E04C8>(4)
E        +    where <function dec at 0x000001A2881E04C8> = fcn.dec
test_functions.py:13: AssertionError
========================= 1 failed, 2 passed in 0.06s ==========================
```

pytest 会遍历文件夹中的所有文件，尝试根据文件名识别要测试的文件，并运行相应的测试。输出中测试名称后的“.”数量表示该模块中成功运行了多少个测试（test_functions.py 中有一个成功的测试，test_sample.py 中有一个）。而“F”表示失败的测试（test_functions.py 中有一个）。最终消息 `1 failed, 2 passed` 总结了测试结果。

### A.3 使用 git 进行代码版本控制

#### A.3.1 概述

计算机程序很少在第一次尝试时就完美无缺。通常，它们是通过迭代开发，逐步消除已知错误来完成的。版本控制程序（如 git），也称为修订控制程序，允许仅跟踪修改，并存储开发中程序的先前版本。如果最新的更改导致了新问题，可以轻松地将其与早期版本进行比较，并将程序恢复到先前的状态。

如果你正在开发计算机软件，我强烈建议使用 git。它可以在本地使用，开销很小。它也可以用于维护和管理程序的远程备份副本。虽然 *git* 的真正威力在于其协作功能，但我个人对其用于管理自己的数据和软件非常满意。*git* 的介绍超出了本书的范围，但可以在 [https://git-scm.com/](https://git-scm.com/) 找到非常好的介绍。简短而简单的入门说明——有多种语言版本——可以在 [http://rogerdudler.github.io/git-guide/](http://rogerdudler.github.io/git-guide/) 找到。

一个可能引起混淆的地方是“git”和“github”的区别：

**git** 是一个版本控制程序，已很好地集成到大多数 Python IDE 中。
**github** 是一个网站（[https://github.com/](https://github.com/)），常用于共享代码，现在归微软所有。它是大多数开源 Python 包源代码托管的地方。虽然也可以从那里下载源代码，但使用 *git* 来完成此任务更高效。

在 Windows 下，*tortoisegit*（[https://tortoisegit.org/](https://tortoisegit.org/)）为 *git* 提供了一个非常有用的 Windows 外壳界面。（注意 *git* 和 *tortoisegit* 必须分开安装！）不同平台的 *git* GUI 客户端概述可以在 [https://git-scm.com/downloads/guis](https://git-scm.com/downloads/guis) 找到。

#### A.3.2 安装和界面

*git* 可以从 [https://git-scm.com/](https://git-scm.com/) 免费下载。那里也有非常好的文档和入门帮助。安装后，可以通过不同的方式运行：

-   可以从图形用户界面（GUI）运行。存在众多 GUI（参见 [https://git-scm.com/downloads/guis](https://git-scm.com/downloads/guis)）。注意 *git* 必须与 GUI 界面分开安装。
-   可以从命令行运行。如果使用标准命令行工具，首先需要确保 `git.exe` 是系统路径的一部分。
-   *git for windows* [https://gitforwindows.org/](https://gitforwindows.org/) 还附带一个 *git Bash*，它提供了一个 Bash 模拟环境，用于从命令行运行 *git*。¹ Unix 和 Linux 用户应该会感到非常熟悉，因为 Bash 模拟环境的行为与 Linux 和 Unix 环境中的 *git* 命令完全一样。

¹ *Bash* 是一个 Unix shell 和命令语言。

#### A.3.3 示例

a) **TortoiseGit**

要将一个仓库（例如，
https://github.com/thomas-haslwanter/statsintro-python-2e
）从 `github` 克隆到你的计算机，你只需右键单击要安装仓库的文件夹，选择 `Git Clone...`，然后输入仓库名称——整个仓库就会被克隆到那里。完成！

b) **命令行**

你可以 (i) 启动一个新的 git 仓库，(ii) 将文件 `test.txt` 添加到此仓库，以及 (iii) 使用以下命令序列提交此文件：

```
git init
git add test.txt
git commit -a -m 'This is the first commit'
```

`git commit` 的选项指定了“提交所有已暂存的文件”（`-a`），并附带消息“This is the first commit”（`-m "This is the first commit"`）。

克隆现有仓库甚至更简单：例如，要获取与本书配套的仓库副本，只需转到要放置它的目录并输入

```
git clone https://github.com/thomas-haslwanter/statsintro-python-2e.git
```

### A.4 图形用户界面（GUI）

许多应用程序如果提供 GUI，对用户来说会变得更容易访问。原因有两个：(1) 许多人害怕命令行，原因很简单，他们既不知道如何获取帮助，也不知道接下来该输入什么。(2) GUI 减少了选择的数量，使用户更清楚接下来可以和/或应该做什么。

可以开始通过直接使用 GUI 框架（如 `tkinter`、`Wx` 或 `Qt`）来编程 GUI。然而，这种方法应仅限于已经具有面向对象编程和用户界面设计经验的程序员。第二种选择是使用简化 GUI 使用的包。虽然 `PySimpleGUI` 是一个相当年轻的包，但它在易用性和功能之间提供了良好的平衡。

用户界面最常见的任务是

-   选择现有文件进行数据输入，
-   选择新（或现有）文件进行数据输出，以及
-   选择目录。

以下部分展示了如何使用 *PySimpleGUI* 完成这些任务。对于其他应用程序，请查看 https://github.com/PySimpleGUI/PySimpleGUI。

#### A.4.1 PySimpleGUI—示例

a) **选择现有文件**

这可以通过以下方式完成：

```python
import PySimpleGUI as sg

layout = [[sg.Text('Filename')],
          [sg.Input(), sg.FileBrowse()],
          [sg.OK(), sg.Cancel()]]

window = sg.Window('Get filename example', layout)

event, values = window.Read()
```

参数 `event` 是 'OK' 或 'Cancel'。`values` 是一个 Python 字典，包含在按下“OK”或“Cancel”按钮时选择的文件名和文本窗口中的文件名（通常与所选文件相同）。

可以使用标准 Python 包 `pathlib` 提取目录、文件名和扩展名：

```python
import pathlib
file_name = values[0]
path = pathlib.Path(file_name)

directory = path.parent    # 例如 WindowsPath('C:/Users/thomas/Python')
full_file = path.name      # 例如 'test.py'
extension = path.suffix    # 例如 '.py'
```

如果更喜欢使用文件浏览器进行文件选择（参见图 A.2），而不是图 A.1 中的界面，可以使用以下命令：

![](img/4c660afbaf98aaf539f6092ddd0e7e41_292_0.png)

图 A.1 来自 PySimpleGUI 的文件对话框

# 附录 A：实用编程工具

![](img/4c660afbaf98aaf539f6092ddd0e7e41_293_0.png)

图 A.2 用于文件选择的 PySimpleGUI 文件浏览器

```python
import PySimpleGUI as sg
filename = sg.popup_get_file('', no_window=True)
```

##### b) 选择输出文件

... 与上述选择输入文件的过程完全相同，只是将 `FileBrowse` 替换为 `FileSaveAs`。

##### c) 选择目录

... 同样与上述过程完全相同，只是将 `FileBrowse` 替换为 `FolderBrowse`（并且为了用户友好，您可能还应该将 'Filename' 替换为 'Foldername'）。

##### d) 嵌入 Matplotlib

与 PySimpleGUI 的接口也可以包含 Matplotlib 图形（图 A.3）。（另请参阅本章的相应练习。）

#### A.4.2 PyQtGraph

PyQtGraph (http://pyqtgraph.org/) 是一个基于 PyQt5/PySide 和 numpy 构建的纯 Python 图形和 GUI 库。它旨在用于数学、科学和工程应用。尽管完全用 Python 编写，但由于大量利用 numpy 进行数值计算以及 Qt 的图形视图框架进行快速显示，该库速度非常快。这使其非常适合信号的实时显示。

![](img/4c660afbaf98aaf539f6092ddd0e7e41_294_0.png)

图 A.3 在 PySimpleGUI 中嵌入 Matplotlib。另见下面的练习 2

以下命令可快速介绍 *PyQtGraph* 的功能：

```python
from pyqtgraph import examples
examples.run()
```

例如，*PyQtGraph* 中可用的不同折线图和散点图如图 A.4 所示。

#### A.4.3 用户界面技巧

GUI 的开发应系统地进行：首先收集用户信息并思考需求；然后设计并实现 GUI；之后，在最终发布前让真实用户进行测试。

- 在开始之前，思考使用该界面的人：他们真正需要什么，他们知道什么，以及他们将在哪些工作流程中使用它？
- 该程序是日常使用吗？还是偶尔使用一次？
- 谁在使用该程序？是您（或该领域的其他专家）？还是对该应用没有经验的人？

![](img/4c660afbaf98aaf539f6092ddd0e7e41_295_0.png)

图 A.4 *PyQtGraph* 中折线图和散点图概览

- 接下来，花些时间使用简单、快速的工具进行设计。纸笔，或者纸和剪刀，都是极好的起点！
- 如果界面是为专家设计的，应使用键盘快捷键来加速常用任务；如果面向新手，则按钮更可取。
- 如果界面是日常使用的，应针对效率进行优化，例如，为常用任务实现键盘快捷键；如果只是偶尔使用，界面应尽可能直观易懂，按钮比键盘快捷键更可取。
- 设计 GUI 时，特别重要的是要符合用户的期望，因此使其类似于人们已知的用户界面会有所帮助。
- 如果用户界面不是为自己设计的，通常让一个用户快速测试一下是值得的。我一次又一次地惊讶于可能存在他们不理解的词语或看不到的元素。

### A.5 练习

1.  **使用调试器** 在您选择的编辑器/调试器中打开代码 quantlet <ISP2e>/App_DebugDemo/ISP_debug_demo.py，并定位到第一个错误。在错误点，检查您在主程序中的位置，以及错误发生在何处和哪个函数中。检查错误点的局部和全局变量，并尝试在调试器中使用这些变量执行一些 python 命令。

2.  **构建 GUI（困难）** 为这个绘制正弦波两秒钟的函数创建一个图形用户界面（GUI，参见上一章），其中“振幅”和“频率”可以在 GUI 中输入，如图 A.3 所示。

## 附录 B
解答

### 第 2 章习题

#### 数据输入

**清单 B.1: S2_translation.py**

```python
""" Solution to Exercise 'Translation', Chapter 'Python' """

# author: Thomas Haslwanter
# date: June-2022

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt

# Define the original points
p_0 = [0,0]
p_1 = [2,1]

# Combine them to an array
array = np.array([p_0, p_1])
print(array)

# Translate the array
translated = array + [3,1]
print(translated)

# Plot the data
plt.plot(array[:,0], array[:,1], label='original')
plt.plot(translated[:,0], translated[:,1], label='translated')

# Format and show the plot
plt.xlabel('X')
plt.ylabel('Y')
plt.legend()
plt.show()
```

**清单 B.2: S2_rotation.py**

```python
""" Solution to Exercise 'Rotation', Chapter 'Python' """

# author:   Thomas Haslwanter
# date:     June-2022

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt


def rotate_me(in_vector:np.ndarray, alpha:float) -> np.ndarray:
    """Function that rotates a vector in 2 dimensions

    Parameters
    ----------
    in_vector : vector (2,) or array (:,2)
                vector(s) to be rotated
    alpha : rotation angle [deg]

    Returns
    -------
    rotated_vector : vector (2,) or array (:,2)
                rotated vector

    Examples
    --------
    perpendicular = rotate_me([1,2], 90)

    """

    alpha_rad = np.deg2rad(alpha)
    R = np.array([[np.cos(alpha_rad), -np.sin(alpha_rad)],
                  [np.sin(alpha_rad), np.cos(alpha_rad)]])
    return R @ in_vector


if __name__ == '__main__':

    vector = [2,1]
    # Draw a green line from [0,0] to [2,1]
    plt.plot([0,vector[0]], [0, vector[1]], 'g',
             label='original')

    # Coordinate system
    plt.hlines(0, -2, 2, linestyles='dashed')
    plt.vlines(0, -2, 2, linestyles='dashed')

    # Make sure that the x/y dimensions are equally drawn
    cur_axis = plt.gca()
    cur_axis.set_aspect('equal')

    # Rotate the vector
    rotated = rotate_me(vector, 25)
    plt.plot([0, rotated[0]], [0 ,rotated[1]],
             label='rotated',
             color='r',
             linewidth=3)

    plt.legend()
    plt.show()
```

**清单 B.3: S2_taylor.py**

```python
""" Solution to Exercise 'Taylor', Chapter 'Python' """

# author:   Thomas Haslwanter
# date:     June-2022

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt
from typing import Tuple


def approximate(angle:np.ndarray) -> Tuple[np.ndarray, np.ndarray]:
    """Function that calculates a second order approximation
    to sine and cosine

    Parameters
    ----------
    angle : angle [deg]

    Returns
    -------
    approx_sine :  approximated sine
    approx_cosine :  approximated cosine

    Examples
    --------
    alpha = 0.1
    sin_ax, cos_ax = approximate(alpha)

    Notes
    -----
    Input can also be a single float

    """

    sin_approx = angle
    cos_approx = 1 - angle**2/2

    return (sin_approx, cos_approx)


if __name__ == '__main__':
    limit = 50           # [deg]
    step_size = 0.1      # [deg]

    # Calculate the data
    theta_deg = np.arange(-limit, limit, step_size)
    theta = np.deg2rad(theta_deg)
    sin_approx, cos_approx = approximate(theta)

    # Plot the data
    plt.plot(theta_deg, np.column_stack((np.sin(theta),
                np.cos(theta))), label='exact')
    plt.plot(theta_deg,
                np.column_stack((sin_approx, cos_approx)),
                linestyle='dashed',
                label='approximated')
    plt.legend()
    plt.xlabel('Angle [deg]')
    plt.title('sine and cosine')
    out_file = 'approximations.png'
    plt.savefig(out_file, dpi=200)
    print(f'Resulting image saved to {out_file}')

    plt.show()
```

**清单 B.4: S2_pandas.py**

```python
""" Solution to Exercise "First Steps with pandas":
Generate a sine and cosine wave using pandas' DataFrames,
and write them to an out-file.
"""

# author: Thomas Haslwanter, date: June-2022

import numpy as np
import pandas as pd

# Set the parameters
rate = 10
dt = 1/rate
freq = 1.5

# Derived quantities
omega = 2*np.pi*freq

# Generate the data
t = np.arange(0,10,dt)
y = np.sin(omega*t)
z = np.cos(omega*t)

# Assemble them in a DataFrame
df = pd.DataFrame({'Time':t, 'YVals':y, 'ZVals':z})

# Show the top 5 values
print(df.head())

# Save lines 10-15 of the y- and z-values to an outfile
outfile = 'out.txt'
df[10:16][['YVals', 'ZVals']].to_csv(outfile)
print('Data written to {0}'.format(outfile))
input('Done')
```

### 第 3 章习题

#### 读取数据

**清单 B.5: S3_data_gen.py**

```python
""" Generation of data for Chapter 'Data Input'

It shows how to generate
- formatted text-strings
- CSV files                     -> 'data.csv'
- otherwise formmated TXT-files -> 'data_tab.txt',
                                  'data_modified.txt'
- Excel files                   -> 'data.xls'
- Matlab files                  -> 'data.mat'
- Binary data                   -> 'data.raw'

Requires the package "xlwt"
"""
```

# 作者：Thomas Haslwanter，日期：2022年6月

```python
# 导入所需的包
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

```python
def save_txt(df: pd.DataFrame, out_file='data.csv') -> None:
    """ 将数据保存为ASCII格式

    参数
    ----------
    df : 输入数据
    out_file : 输出文件；同时会生成另外两个具有相同
               主文件名的ASCII文件
    """

    # 将数据保存为CSV格式，这意味着默认情况下
    # - 以逗号分隔
    # - 包含列名
    # - 左侧带有连续索引
    df.to_csv(out_file)

    # 生成新文件时务必告知用户！！
    # 如果使用Python >3.7，可以使用"格式化字符串"
    print(f'数据已以CSV格式保存至 {out_file}')

    # 对于更早版本的Python，你需要使用
    # print(f'CSV数据已保存至 {out_file}')

    # 简单文件，制表符分隔，无表头，无索引
    simple_file = out_file.replace('.csv', '_tab.txt')
    df.to_csv(simple_file, sep='\t', header=False, index=False)
    print(f'数据已保存至 {simple_file}')

    # 展示如何向现有文本文件添加文件头
    with open(out_file, 'r') as original:
        text = original.read()

    modified_file = out_file.replace('.csv', '_modified.txt')
    with open(modified_file, 'w') as modified:
        modified.write('此文件生成于9月19日\n')
        modified.write(f'采样率：{rate} [Hz]\n')
        modified.write(text)
    print(f'已向 {out_file} 添加文件头，'+
          f'新文件保存为 {modified_file}')
```

```python
def save_xls(df: pd.DataFrame, out_file='data.xls') -> None:
    """ 将数据保存为MS Excel格式

    参数
    ----------
    df : 输入数据
    out_file : 输出文件名
    """

    # 将数据保存为Excel格式
    df.to_excel(out_file, index=False)
    print(f'MS-Excel数据已保存至 {out_file}')
```

```python
def save_matlab(t: np.ndarray, data: np.ndarray,
                out_file='data.mat') -> None:
    """ 将数据保存为Matlab格式

    参数
    ----------
    t : 时间值 [秒]
    data : 正弦波
    out_file : 输出文件名
    """

    # 将数据保存为Matlab格式需要"scipy.io"，...
    from scipy.io import savemat

    # ... 并且我们必须将数据放入Python字典中
    # 在此示例中，我添加了一个信息文本并将数据格式化为矩阵
    data_mat = np.column_stack( (t, data) )
    data_dict = {'data': data_mat,
                 'info':'这些是演示数据，展示了一个正弦波'}

    savemat(out_file, data_dict)
    print(f'Matlab数据已保存至 {out_file}')
```

```python
def generate_binary(out_file='data.raw') -> None:
    """生成二进制数据，包含一个256字节的ASCII头，
       以及三列数据。

    参数
    ----------
    out_file : 输出文件名
    """

    # 为了生成更有趣的信号，我产生一个"chirp"信号
    from scipy.signal import chirp

    # 设置参数
    length_header = 256     # 字节

    # 生成一个虚拟头文本
    txt = """这是文件头。

    它的长度是'length_header'字节。文本之后，
    用空格填充。"""
    out_txt = txt + ' '*(length_header-len(txt))

    # 将其写入输出文件
    fh = open(out_file, 'wb')
    fh.write(out_txt.encode())

    # 生成一些数据
    t = np.arange(0,20, 0.1)
    x = np.sin(t)
    y = chirp(t, 3, np.max(t), 0.01)
    data = np.column_stack((t, np.sin(t), y*t))

    # 同样将它们写入文件
    fh.write(data.tobytes())
    fh.close()
    print(f'二进制数据已写入 {out_file}')
```

## 附录B：解答

299

```python
if __name__ == '__main__':

    # 设置正弦波的参数
    rate = 50
    freq = 2
    duration  = 4
    amp = 5
    noise_amp = 0.8

    # 计算正弦值
    delta = np.deg2rad(15)
    dt = 1/rate
    omega = 2*np.pi*freq

    t = np.arange(0, duration, dt)
    data = amp * np.sin(omega*t + delta) + \
           noise_amp * np.random.randn(len(t))

    # 将它们放入pandas-DataFrame中，以便于文本输出
    df = pd.DataFrame({'t':t, 'values':data})

    # 展示如何在Python中生成格式化字符串
    print(f'第一个时间采样点是 {t[0]:5.3f}，'+
          f'第一个数据值是 {data[0]:5.3f}\n')

    # 生成输出文件
    save_txt(df)
    save_xls(df)
    save_matlab(t, data)
    generate_binary()
```

#### 修改文本文件：虚数

代码清单B.6：S3_data_read.py

```python
""" '读取数据'练习的解答，章节'数据输入' """

# 作者：Thomas Haslwanter，日期：2022年6月

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# ----------- data.csv -------------------------------
# 名称"df"表示一个Pandas-DataFrame
in_file = 'data.csv'
df = pd.read_csv(in_file, index_col=0)
print(df.head())
print(df.tail())

# ----------- data_tab.txt ---------------------------
in_file = 'data_tab.txt'
df = pd.read_csv(in_file, sep='\t', header=None)
print(df.head())
print(df.tail())

# ----------- data_modified.txt ----------------------
in_file = 'data_modified.txt'
df = pd.read_csv(in_file, sep=',', header=2, index_col=0)
df.plot('t', 'values')
plt.show()
```

```python
# ----------- data.xls ---------------------------------
in_file = 'data.xls'
df = pd.read_excel(in_file)
print(df.head())

# ----------- data.mat ---------------------------------
from scipy.io import loadmat
in_file = 'data.mat'
data_dict = loadmat(in_file)
print(data_dict['info'])
data = data_dict['data']
plt.plot(data[:,0], data[:,1])
plt.show()
```

#### 混合输入

代码清单B.7：S3_imaginary.py

```python
""" '修改文本文件'练习的解答，
    章节'数据输入' """

# 作者：Thomas Haslwanter，日期：2022年6月

# 导入所需的包
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import os

# 设置所需参数
data_dir = '../Misc'
file_name = 'imaginary.txt'
in_file = os.path.join(data_dir, file_name)
out_file = 'imaginary_out.txt'

# 获取数据
df = pd.read_csv(in_file, delim_whitespace=True)

# 添加半径和角度作为新列
df['Radius'] = np.sqrt(df.Real**2 + df.Imaginary**2)
df['Angle [rad]'] = np.arctan2(df.Imaginary, df.Real)

# 确保所有列都是浮点数，并写入新文件
df = df.astype('float')
df.to_csv(out_file, sep='\t', index=None, float_format='%5.3f')
print(f'修改后的数据已保存至 {out_file}')
```

#### 二进制数据

代码清单B.8：S3_read_binary.py

```python
"""'二进制数据'练习的解答，章节'数据输入'
***读取二进制数据，包含一个256字节的ASCII头。

# 作者：Thomas Haslwanter，日期：2022年6月

# 导入所需的包
import numpy as np
import matplotlib.pyplot as plt
import array
```

## 附录B：解答

```python
# 设置参数
data_file = 'data.raw'
length_header = 256    # 字节

# 方法 #1：-----------------------------

# 读取并显示文件头
fh = open(data_file, 'rb')
txt = fh.read(length_header).decode()
print(txt)

# 读取所有二进制数据
bin_data = fh.read()

# 将它们解释为'double'，并重塑为ndarray
double = 8  # 字节
num_cols = 3
num_data = int(len(bin_data)/(num_cols*double))  # 必须是整数
values = array.array('d', bin_data)
mat = np.reshape(values, (num_data,-1))

# 将三列赋值给变量 (t,x,y)
t,x,y = mat.T

# 绘制数据
fig, axs = plt.subplots(2,1)
axs[0].plot(t, x)
axs[1].plot(t, y)
axs[0].set_title('检索到的数据')
plt.show()


# 方法 #2：-----------------------------

# 定义一个结构化数组
dt = np.dtype([('t', 'd'), ('x', 'd'), ('y', 'd')])

# 将文件指针定位到头部之后
fh.seek(256)

# 将数据作为结构化数组读入
structured_array = np.fromfile(fh, dtype=dt)

# 将该数组转换为numpy-ndarray
mat = np.array(structured_array.tolist())

# 再次绘制数据
fig, axs = plt.subplots(2,1)
axs[0].plot(t, x)
axs[1].plot(t, y)
axs[0].set_title('检索到的数据，版本2')
plt.show()
```

### 第4章习题

#### 数据展示

```python
# 清单 B.9: S4_display.py

""" 练习“数据展示”的解答
读取新生儿体重数据，并根据婴儿性别进行分析。 """

# 作者：Thomas Haslwanter，日期：2022年6月

import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import pandas as pd
import seaborn as sns
import os


def getData():
    """ 从文本文件读取数据，并将其作为带标签的 DataFrame 返回
    """

    # 设置目录和输入文件
    dataDir = '.'
    inFile = 'babyboom.dat.txt'

    # 读取并标记数据
    os.chdir(dataDir)
    data = pd.read_csv(inFile, header=None,
                       delim_whitespace=True,
                       names= ['TOB', 'sex', 'Weight', 'Minutes'])

    # 删除“Minutes”列，因为它是冗余的
    df = data[['Minutes', 'sex', 'Weight']]

    return(df)


def showData(df):
    """ 图形化数据展示 """

    # 展示数据：首先是所有数据 ....
    plt.plot(df.Weight, 'o')

    plt.title('所有数据')
    plt.xlabel('受试者编号')
    plt.ylabel('体重 [g]')
    plt.show()

    # 为了使图表更易读，将“1/2”
    # 替换为“女性/男性”
    df.sex = df.sex.replace([1,2], ['female', 'male'])

    # ... 然后展示分组后的图表
    df.boxplot(by='sex')
    plt.show()

    # 以数值形式展示统计信息
    grouped = df.groupby('sex')
    print(grouped.describe())
```

## 附录 B: 解答

```python
# 这个更花哨一些：散点图，带有标签和
# 单独的符号
symbols = ['o', 'D']
colors = ['r', 'b']

fig = plt.figure()
ax = fig.add_subplot(111)

# "enumerate" 提供一个计数器，如果 "for" 循环使用元组
# 作为每次循环的输入，变量可以在一步中被赋值：
for (ii, (sex, group)) in enumerate(grouped):
    ax.plot(group['Weight'], marker = symbols[ii],
            linewidth=0, color=colors[ii], label=sex)

ax.legend()
ax.set_ylabel('体重 [g]')
plt.show()

# 花哨的结尾：一个 kde 图
df.Weight = np.double(df.Weight) # kdeplot 需要双精度浮点数

sns.kdeplot(grouped.get_group('male').Weight,
            color='b', label='male')
sns.kdeplot(grouped.get_group('female').Weight,
            color='r', label='female')

plt.xlabel('体重 [g]')
plt.ylabel('概率密度函数(体重)')
plt.show()
```

```python
def isNormal(data, dataType):
    """ 检查数据是否正态分布 """
    alpha = 0.05
    (k2, pVal) = stats.normaltest(data)
    if pVal < alpha:
        print(f'{dataType} 不是正态分布。')
    else:
        print(f'{dataType} 是正态分布。')
```

```python
def checkNormality(df):
    """ 检查选定数据值的正态性 """

    grouped = df.groupby('sex')

    # 对男性和女性组运行检查
    isNormal(grouped.get_group('male').Weight, 'male')
    isNormal(grouped.get_group('female').Weight, 'female')
```

```python
if __name__ == '__main__':
    """主程序"""

    df = getData()
    showData(df)
    checkNormality(df)

    # 退出前等待输入
    input('完成 - 按任意键继续')
```

### 第6章习题

#### 样本标准差

```python
# 清单 B.10: S6_sd.py

""" 练习“样本标准差”的解答 """

# 作者：Thomas Haslwanter，日期：2022年6月

import numpy as np

x = np.linspace(1, 10, 10)
std = np.std(x, ddof=1)
print('从1到10这些数字的标准差是 ' +
      f'{std:4.2f}')
```

#### 正态分布

```python
# 清单 B.11: S6_normDist.py

""" 练习“正态分布”的解答 """

# 作者：Thomas Haslwanter，日期：2022年6月

import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import pandas as pd
import seaborn as sns


# 生成一个均值为5，标准差为3的概率密度函数
nd = stats.norm(5,3)

# 从该分布生成1000个数据点
data = nd.rvs(1000)

# 标准误差
se = np.std(data, ddof=1)/np.sqrt(1000)
print('标准误差是 {0}'.format(se))

# 直方图
plt.hist(data)
plt.show()

# 95% 置信区间
print('95% 置信区间: ' +
      f'(nd.ppf(0.025):4.2f) - (nd.ppf(0.975):4.2f)')

# 髋关节植入物的标准差
nd = stats.norm()
numSDs = nd.isf(0.0005)
tolerance = 1/numSDs
print('满足两个要求所需的标准差 ' +
      f'= {tolerance:6.4f} mm')
```

#### 其他连续分布

```python
# 清单 B.12: S6_continuous.py

""" 练习“连续分布函数”的解答 """

# 作者：Thomas Haslwanter，日期：2022年6月

import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

# t分布 --------------------------------------------------
# 输入数据
x = [52, 70, 65, 85, 62, 83, 59]
""" 注意 "x" 是一个 Python "列表"，而不是数组！
数组来自 numpy 包，必须包含所有相同类型的元素。
列表可以混合不同类型，例如 "x = [1, 'a', 2]"
"""

# 生成 t 分布：注意自由度
# 是数据长度减1。
# 在 Python 中，对象 x 的长度由 "len(x)" 给出
num = len(x)
dof = num - 1
mean = np.mean(x)
alpha = 0.01

td = stats.t(dof, loc=mean, scale=stats.sem(x))
ci = td.interval(1-alpha)
# 这等同于：
# ci = td.ppf([alpha/2, 1-alpha/2])

print(f'平均体重 = {mean:3.1f} kg, 99%CI = [{ci[0]:3.1f}, {ci[1]:3.1f}] kg')

# 卡方分布，自由度为3 -------------------------------
# 定义正态分布
nd = stats.norm()

# 从该分布生成三组随机变量
num_data = 1000
data = np.random.randn(num_data, 3)

# 显示这些随机数据平方和的直方图
plt.hist(np.sum(data**2, axis=1), bins=100, density=True)

# 将其与精确的卡方分布叠加
x = np.arange(0, 18, 0.1)
chi2 = stats.chi2(df=3)
pdf = chi2.pdf(x)
plt.plot(x, pdf, lw=3)
plt.xlabel('x')
plt.ylabel('概率(x)')
plt.show()

# F分布 -------------------------------------------------
# 输入数据
femurs_1 = [32.0, 32.5, 31.5, 32.1, 31.8]
femurs_2 = [33.2, 33.3, 33.8, 33.5, 34.0]

# 进行计算
fval = np.var(femurs_1, ddof=1) / np.var(femurs_2, ddof=1)

fd = stats.distributions.f(len(femurs_1),len(femurs_2))
pval = fd.cdf(fval)

# 显示结果
print(f'F分布的 p 值 = {pval:5.3f}。')
if pval>0.025 and pval<0.975:
    print('两台机器的精度相等。')
else:
    print('两台机器的精度不相等。')

# 均匀分布 -----------------------------------------------
ud = stats.uniform(0, 1)
data = ud.rvs(1000)
plt.plot(data, '.')
plt.title('均匀分布')
for ci in [0.95, 0.999]:
    print(f'({ci*100:.1f})% 置信区间是 {np.float16(ud.interval(ci))}')
```

#### 离散分布

```python
""" 练习“连续分布函数”的解答 """

# 作者：Thomas Haslwanter，日期：2022年6月

from scipy import stats

# 二项分布 -----------------------------------------------
# 生成分布
p = 0.37
n = 15
bd = stats.binom(n, p)

# 选择感兴趣的数字，并计算
# “概率质量函数” (PMF)
x = [3,6,10]
y = bd.pmf(x)

# 为了打印结果，我们使用 "zip" 函数生成
# 数字对
for num, solution in zip(x,y):
    print(f'找到 {num} 个蓝眼睛学生的概率是 ' +
          f'{solution*100:4.1f}%。')

# 泊松分布 -----------------------------------------------
# 生成分布。
prob = 62/(365/7)
pd = stats.poisson(prob)

# 选择感兴趣的数字，计算 PMF，并打印结果
x = [0,2,5]
y = pd.pmf(x)*100
for num, solution in zip(x,y):
    print(f'一周内发生 {num} 起致命事故的概率是 ' +
          f'{solution:4.1f}%。')

# 最后一行只是确保当程序从命令行运行时
# 不会立即关闭。
input('完成！感谢使用 Thomas 的程序。')
```

### 第8章习题

#### 比较一个或两个组

```python
# 清单 B.14: S8_twoGroups.py

""" 练习“比较组”的解答 """

# 作者：Thomas Haslwanter，日期：2022年6月

import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import os

def oneGroup() -> None:
    """ 单组数据的均值检验 """

    print('单组数据 ==============================')

    # 首先获取数据
    data = np.array([5260, 5470, 5640, 6180, 6390,
                     6515, 6805, 7515, 7515, 8230, 8770],
                    dtype=float)
    checkValue = 7725   # 要与数据进行比较的值

    # (1) 正态性检验
    # 我们不需要第一个参数，所以我们将
    # 输出赋给虚拟变量 "_"
    (_, p) = stats.normaltest(data)
    if p > 0.05:
        print(f'数据呈正态分布，p = {p:5.3f}')

    # (2) 进行单样本 t 检验
    t, prob = stats.ttest_1samp(data, checkValue)
    if prob < 0.05:
        print('通过单样本 t 检验，' +
              f'{checkValue:4.2f} 与均值有显著差异 ' +
              f'(p={prob:5.3f})。')
    else:
        print('通过单样本 t 检验，与参考值无差异。')

    # (3) Wilcoxon 检验的这种实现检查的是
    # 一个数据向量与零的“差异”
    (_,p) = stats.wilcoxon(data-checkValue, correction=True)
    if p < 0.05:
        print(f'通过 Wilcoxon 检验，{checkValue:4.2f} ' +
              '与均值有显著差异 ' +
              f'(p={p:5.3f})。')
    else:
        print('通过 Wilcoxon 秩和检验，与参考值无差异。')

def twoGroups() -> None:
    """比较两组的均值"""
```

print('两组数据 ===============================')

# 输入数据
data1 = [76., 101., 66., 72., 88., 82., 79., 73., 76., 85.,
         75., 64., 76., 81., 86.]
data2 = [64., 65., 56., 62., 59., 76., 66., 82., 91., 57.,
         92., 80., 82., 67., 54.]

# (1) 正态性检验
print('\n 正态性检验 ------------------------------------')

# 为了对两个数据集进行检验，创建一个元组
# 使用 "(... , ...)"，用 "enumerate" 添加一个计数器，
# 并遍历该集合：
for ii, data in enumerate((data1, data2)):
    (_, pval) = stats.normaltest(data)
    if pval > 0.05:
        print(f'数据集 # {ii} 服从正态分布')

# (2) 独立样本T检验
print('\n 独立样本T检验 --------------------')

# 进行独立样本T检验
t, pval = stats.ttest_ind(data1, data2)
if pval < 0.05:
    print('通过T检验，data1和data2存在' +
          f'显著差异 (p = {pval:5.3f})')
else:
    print('通过T检验，data1和data2之间' +
          '无显著差异。')

# (3) Mann-Whitney检验 -------------------------------
print('\n Mann-Whitney检验 --------------------------------')
u, pval = stats.mannwhitneyu(data1, data2,
                             alternative='two-sided')
if pval < 0.05:
    print('通过Mann-Whitney检验，data1和data2存在' +
          f'显著差异 (p = {pval:5.3f})')
else:
    print('通过Mann-Whitney检验，data1和data2之间' +
          '无显著差异。')

if __name__ == '__main__':
    oneGroup()
    twoGroups()

#### 比较多个组

```
代码清单 B.15: S8_multiGroups.py

""" 练习“比较多个组”的解答 """

# 作者：Thomas Haslwanter，日期：2022年6月

# 加载所需模块 -------------------------------
# 标准模块
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import pandas as pd

# 数据分析模块
from statsmodels.formula.api import ols
from statsmodels.stats.anova import anova_lm
from statsmodels.stats import multicomp

# 处理Excel文件的模块
import xlrd

def get_ANOVA_data() -> pd.DataFrame:
    """获取方差分析的数据

    返回
    -------
    df : 包含 'group' 和 'weight' 的DataFrame
    """

    # 首先，我们需要将Excel数据导入Python。这可以
    # 例如使用 "xlrd" 包来完成。
    # 你必须确保在你的电脑上选择了一个有效的路径！
    inFile = r'..\..\data\Table 6.6 Plant experiment.xls'
    book = xlrd.open_workbook(inFile)
    # 我们假设数据在第一个工作表中。这
    # 避免了 "Tabelle/Sheet" 的语言问题
    sheet = book.sheet_by_index(0)

    # 选择你想要的列和行：
    # "处理"信息在列 "E" 中，
    #           即你需要跳过前4列
    # "重量"信息在列 "F" 中，
    #           即你需要跳过前5列
    treatment = sheet.col_values(4)
    weight = sheet.col_values(5)

    # 数据从第4行开始，所以你需要跳过前3行
    # 我使用 "pandas" DataFrame，这样我就可以为变量命名。
    df = pd.DataFrame({'group':treatment[3:],
                       'weight':weight[3:]})

    return df

def do_levene(data: pd.DataFrame) ->None:
    """对数据进行Levene检验

    参数
    ----------
    data : 包含 'group' 和 'weight' 的DataFrame
    """

    print('Levene: -----------------------------------------')
    # 对数据进行分组
    grouped = data.groupby('group')

    # 将值提取到一个列表中
    data = []
    for group in (grouped.groups.keys()):
        print(group)
        data.append(grouped.get_group(group).weight)

    # 对这些值进行Levene检验
    _, p = stats.levene(*data)
    if p > 0.05:
        print('方差相等，你可以进行方差分析。')
    else:
        print('方差不相等，你应该' +
              '改用Kruskal-Wallis检验。')

def do_ANOVA(data: pd.DataFrame) ->None:
    """对数据进行方差分析

    参数
    ----------
    data : 包含 'group' 和 'weight' 的DataFrame
    """

    print('ANOVA: -----------------------------------------')

    # 首先，我使用 "patsy" 的公式语言，将一个统计学上的
    # "普通最小二乘 (ols)" 模型拟合到数据上。公式
    #   'weight ~ C(group)'
    # 表示：
    #   "weight" 是分类变量 "group" 的函数，
    # 数据取自包含 "weight" 和 "group" 的DataFrame "data"。
    model = ols('weight ~ C(group)', data).fit()
    # "anova_lm"（其中 "lm" 代表 "线性模型"）
    # 从拟合的模型中提取方差分析参数。
    anovaResults = anova_lm(model)
    print(anovaResults)

    if anovaResults['PR(>F)'][0] < 0.05:
        print('其中一个组存在差异。')

def compare_many(data: pd.DataFrame) -> None:
    """多重比较：哪个组不同？

    参数
    ----------
    data : 包含 'group' 和 'weight' 的DataFrame
    """

    print('\n MultComp: --------------------------------------')

    # 方差分析是一种假设检验，它只回答
    # 问题：“所有组都来自同一分布吗？”
    # 它不会告诉你哪个组不同！
    # 既然我们现在要比较多个不同的组，
    # 我们必须调整p值以确保我们不会犯
    # 第一类错误。为此，我们使用statsmodels
    # 模块 "multicomp"
    mc = multicomp.MultiComparison(data['weight'],
                                  data['group'])

    # 有很多方法可以进行多重比较。这里，我们
    # 选择 "Tukey's Honestly Significant Difference" 检验。输出
    # 的第一个元素（"0"）是一个包含结果的表格
    print(mc.tukeyhsd().summary())

    # 显示组名
    print(mc.groupsunique)

    # 生成图表 -----------------

    res2 = mc.tukeyhsd()    # 获取数据

    simple = False
    if simple:
        # 你可以用一行代码绘制图表，但这样
        # 效果还不太好
        res2.plot_simultaneous()
    else:
        # 或者你可以用更复杂的方式，即手动绘制：

        # 绘制值和误差线
        xvals = np.arange(3)
        plt.plot(xvals, res2.meandiffs, 'o')
        errors = np.ravel(np.diff(res2.confint)/2)
        plt.errorbar(xvals, res2.meandiffs, yerr=errors,
                     fmt='o')

        # 设置x轴范围
        xlim = -0.5, 2.5
        # "*xlim" 将变量 "xlim" 的元素逐个传递给函数 "hlines"
        plt.hlines(0, *xlim)
        plt.xlim(*xlim)

        # 绘制标签（这有点复杂）：
        # 首先，"np.array(mc.groupsunique)" 创建一个包含
        # 组名的数组；然后，
        # "np.column_stack(res2[1][0])" 将正确的组配对
        pair_labels = \
            mc.groupsunique[
                np.column_stack(res2._multicomp.pairindices)]
        labels = ['\n'.join(label) for label in pair_labels]
        plt.xticks(xvals, labels)

        plt.title('均值的多重比较 - Tukey HSD,' +
        ' FWER=0.05' +
        '\n 成对均值差异')

    plt.show()

def KruskalWallis(data: pd.DataFrame) -> None:
    """组间的非参数比较

    参数
    ----------
    data : 包含 'group' 和 'weight' 的DataFrame
    """

    print('\n Kruskal-Wallis检验 -------------------------')

    # 首先，我从数据框中获取值
    g_a = data['weight'][data['group']=='TreatmentA']
    g_b = data['weight'][data['group']=='TreatmentB']
    g_c = data['weight'][data['group']=='Control']

    # 注意：这也可以通过pandas的 "groupby" 函数实现
    # groups = pd.groupby(data, 'group')
    # g_a = groups.get_group('TreatmentA').values[:,1]
    # g_c = groups.get_group('Control').values[:,1]
    # g_b = groups.get_group('TreatmentB').values[:,1]

    # 然后进行Kruskal-Wallis检验
    h, p = stats.kruskal(g_c, g_a, g_b)
    print(f'Kruskal-Wallis检验结果: p = {p:5.3f}')

if __name__ == '__main__':
    data = get_ANOVA_data()
    do_levene(data)
    do_ANOVA(data)
    compare_many(data)
    KruskalWallis(data)

    print('\n感谢使用Thomas编写的程序！\n' +
          '按任意键结束')

### 第9章的问题

#### 品茶的女士

```
代码清单 B.16: S9_fisherExact.py
""" 练习“分类数据”的解答
    “品茶的女士”
"""

# 作者：Thomas Haslwanter，日期：2022年6月

from scipy import stats
obs = [[3,1], [1,3]]
_, p = stats.fisher_exact(obs, alternative='greater')

#obs2 = [[4,0], [0,4]]
#stats.fisher_exact(obs2, alternative='greater')

print('\n--- 品茶的女士 (Fisher精确检验) ---')
print('这位女士仅凭运气正确选择3杯或更多杯的概率是 ' +
      f'{p:5.3f}')
```

#### 卡方列联检验

```
代码清单 B.17: S9_chi2Contingency.py
""" 练习“分类数据”的解答：
使用频率表的卡方检验
"""

# 作者：Thomas Haslwanter，日期：2022年6月

from scipy import stats

obs = [[36,14], [30,25]]
chi2, p, dof, expected = stats.chi2_contingency(obs)

print('--- 列联检验 ---')
```

if p < 0.05:
    print(f'p={p:6.4f}: 该药物影响心率。')
else:
    print(f'p={p:6.4f}: 该药物不影响心率。')

obs2 = [[36,14], [29,26]]
chi2, p, dof, expected = stats.chi2_contingency(obs2)
chi2, p2, dof, expected = stats.chi2_contingency(obs2,
                                                correction=False)

print('如果1名未接受治疗的人的反应不同，\n'+
      f' 使用耶茨校正，我们将得到 p={p:6.4f}，'+
      f' 不使用校正，则得到 p={p2:6.4f}。')

#### 卡方单向检验

清单 B.18: S9_chi2OneWay.py

""" '分类数据' 练习的解答 """

# 作者：Thomas Haslwanter，日期：2022年6月

from scipy import stats

#### 卡方单向检验
obs = [4,6,14,10,16]
_, p = stats.chisquare(obs)

print('\n--- 卡方单向检验 ---')
if p < 0.05:
    print('不同年龄组之间的意见差异显著' +
          f' (p={p:6.4f})')
else:
    print('不同年龄组之间的意见差异不显著' +
          f' (p={p:6.4f})')

print(f'自由度={len(obs)-1:3d}')

#### 麦克尼马尔检验

清单 B.19: S9_mcNemar.py

""" '分类数据' 练习的解答
麦克尼马尔检验
"""

# 作者：Thomas Haslwanter，日期：2022年6月

from scipy import stats
from statsmodels.sandbox.stats.runs import mcnemar

obs = [[19,1], [6, 14]]
obs2 = [[20,0], [6, 14]]

_, p = mcnemar(obs)
_, p2 = mcnemar(obs2)

print('\n--- 麦克尼马尔检验 ---')
if p < 0.05:
    print('神经科医生的结果与问卷结果' +
          '存在显著差异 ' +
          f'(p={p:5.3f})。')
else:
    print('神经科医生的结果与问卷结果' +
          '不存在显著差异 ' +
          f'(p={p:5.3f})。')

if (p<0.05 == p2<0.05):
    print('如果专家正确诊断了所有"健康"的人，' +
          '结果不会改变。')
else:
    print('如果专家正确诊断了所有"健康"的人，' +
          '结果将会改变。')

### 第12章习题

#### 相关性

#### 峰值观测

清单 B.20: S12_peakObservations.py

""" 第12章 '峰值观测' 练习的解答
需要安装 'xlrd' 包，使用

`pip install xlrd`

"""

# 作者：Thomas Haslwanter，日期：2022年6月

# 导入所需的库
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from scipy import stats
import seaborn as sns
import statsmodels.formula.api as sm

def getModelData(show: bool=True) ->None:
    """ 从Excel文件获取数据

    参数
    ----------
    show : 布尔标志，控制是否显示
    """

    # 首先，定义输入文件并获取数据
    in_file = '..\..\data\AvgTemp.xls'

    # 当数据组织整齐时，可以直接使用pandas函数读取：
    # 使用 "ExcelFile" 打开文件...
    xls = pd.ExcelFile(in_file)

    # ... 使用 "parse" 从指定的Excel工作表获取数据
    data = xls.parse('Tabelle1')

    if show:
        data.plot('year', 'AvgTmp')
        plt.xlabel('年份')
        plt.ylabel('平均温度')
        plt.show()

    return data

def correlation(data):
    """ 峰值观测练习 - 相关性 -----------------
        计算并展示不同的相关系数
    """

    pearson = data['year'].corr(data['AvgTmp'],
                method = 'pearson')
    spearman = data['year'].corr(data['AvgTmp'],
                method = 'spearman')
    tau = data['year'].corr(data['AvgTmp'],
                method = 'kendall')

    print(f'皮尔逊相关系数: {pearson:4.3f}')
    print(f'斯皮尔曼相关系数: {spearman:4.3f}')
    print(f'肯德尔tau: {tau:4.3f}')

def normality_check(data):
    """ 峰值观测练习 - 正态性检验  """

    # 拟合模型
    model = sm.ols('AvgTmp ~ year', data)
    results = model.fit()

    # 正态性检验 -----------------------------------------------
    res_data = results.resid    # 获取残差值

    # QQ图，用于可视化检查
    stats.probplot(res_data, plot=plt)
    plt.show()

    # 正态性检验，用于定量检查：
    _, pVal = stats.normaltest(res_data)
    if pVal < 0.05:
        print('警告：数据不服从正态分布 ' +
              f'(p = {pVal})')
    else:
        print('数据服从正态分布。')

def regression(data):
    """ 峰值观测练习 - 回归 """

    # 回归 ----------------------------------------------------
    # 对于"普通最小二乘"模型，你可以使用statsmodels的公式方法：
    # 偏移量会自动包含在模型中
    model = sm.ols('AvgTmp ~ year', data)
    results = model.fit()
    print(results.summary())

    # 可视化上，可以使用seaborn显示置信区间
    sns.lmplot('year', 'AvgTmp', data)
    plt.show()

    # 斜率是否显著？
    ci = results.conf_int()

    # 这行有点技巧：如果两者都高于或都低于零，乘积为正：
    # 我们查看描述与"year"相关性的系数
    if np.prod(ci.loc['year'])>0:
        print('斜率显著')

if __name__=='__main__':
    data = getModelData()

    correlation(data)
    regression(data)
    normality_check(data)

#### 气候危机

清单 B.21: S12_climateCrisis.py
""" '线性回归模型' 章节中 '气候危机' 练习的解答 """

# 作者：Thomas Haslwanter
# 日期：2022年6月

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt
import os
import pandas as pd
import seaborn as sns
""" 全球CO2水平的时间序列分析 """

# 来自 'statsmodels' 的模块
from statsmodels.tsa.seasonal import seasonal_decompose
import statsmodels.formula.api as smf


def get_CO2_data() -> pd.DataFrame:
    """读取数据，并将其作为pandas DataFrame返回

    返回
    -------
    df : 夏威夷莫纳罗亚山带时间戳的CO2水平
    """

    # 获取数据，显示几个值，并展示数据
    url = 'https://www.esrl.noaa.gov/gmd/webdata/ccgg/trends/co2/co2_mm_mlo.txt'
    df = pd.read_csv(url,
                     skiprows=53,
                     delim_whitespace=True,
                     names = ['year', 'month', 'time', 'co2',
                              'deseasoned', 'nr_days', 'std_days',
                              'uncertainty'])

    ## 将CO2水平显示为时间的函数
    #df.plot('time', 'co2')
    #plt.show()

    return df

def decompose(df: pd.DataFrame) -> np.array:
    """ 对输入数据进行季节性分解

    参数
    ----------
    df : 夏威夷莫纳罗亚山带时间戳的CO2水平

    返回
    -------
    decomposed : 趋势、季节性和残差数据
    """

    # 季节性分解
    result_add = seasonal_decompose(df['co2'],
                                   model='additive',
                                   period=12,
                                   extrapolate_trend='freq')

    ## 显示分解后的数据
    #result_add.plot()
    #plt.show()

    return result_add.trend

def find_best_fit(df: pd.DataFrame) -> None:
    """ 获取CO2测量的趋势数据，
        并找到最佳拟合

    参数
    ----------
    df : 'year' 为年份（十进制），'co2' 为CO2数据的趋势
    """

    # 拟合模型，并显示结果
    linear = smf.ols('co2 ~ year', df).fit()
    quadratic = smf.ols('co2 ~ year+I(year**2)', df).fit()
    cubic = smf.ols('co2 ~ year+I(year**2)+I(year**3)',
                    df).fit()

    df['linear'] = linear.predict()
    df['quadratic'] = quadratic.predict()
    df['cubic'] = cubic.predict()

    # 显示数据
    df.plot('year', ['co2', 'linear', 'quadratic', 'cubic'])

    # 选择最佳拟合
    aics = [linear.aic, quadratic.aic, cubic.aic]
    index = np.argmin(aics)

    print(f'最佳拟合的阶数为 {index+1}。')

    plt.show()
    return

### 第13章 问题

#### 寻找正确的花朵

```python
""" Solution to Exercise 'Logistic Regression' of the chapter 'GLM' """

# author: Thomas Haslwanter, date: June-2022

# Import standard packages
import numpy as np
import matplotlib.pyplot as plt
import os
import pandas as pd
import seaborn as sns

# additional packages
from statsmodels.formula.api import glm
from statsmodels.genmod.families import Binomial

sns.set_context('notebook')


def prepare_fit(in_data: np.ndarray) -> pd.DataFrame:
    """ Use the sepal-length as index, and count occurences
    of 'setosa' and 'other species' for each length

    Parameters
    ----------
    in_data : the iris data

    Returns
    -------
    df : 'num_setosa' and 'num_others', for each sepal length
    """

    # Create a dataframe, with suitable columns for the fit
    df = pd.DataFrame()
    df['length'] = np.unique(in_data.sepal_length)
    df['num_setosa'] = 0
    df['num_others'] = 0
    df.index = df.length    # make the 'length' the index

    # Count number of 'setosa' and 'others', for each length
    for cur_length in df.length:
        df.loc[cur_length, 'num_setosa'] = \
            ((iris.sepal_length == cur_length) &
             (iris.species == 'setosa')).sum()

        df.loc[cur_length, 'num_others'] = \
            ((iris.sepal_length == cur_length) &
             (iris.species != 'setosa')).sum()

    # Just to check the total number
    df['total'] = df.num_setosa + df.num_others

    return df


def logistic(x: np.ndarray, beta:float,
            alpha:float=0) -> np.ndarray:
    """ Logistic Function """

    return 1.0 / (1.0 + np.exp(np.dot(beta, x) + alpha))


def show_results(iris_data: np.ndarray, model) -> None:
    """ Show the original data, and the resulting logit-fit

    Parameters
    ---------
    iris_data : input data
    model : model results
            (statsmodels.genmod.generalized_linear_model.GLM)

    """

    sepal_length = iris_data.sepal_length

    # First plot the original data
    plt.figure()
    sns.set_style('darkgrid')
    np.set_printoptions(precision=3, suppress=True)

    plt.scatter(iris.sepal_length, iris.species=='setosa',
                s=50, color="k", alpha=0.2)
    plt.yticks(np.linspace(0, 1, 11))
    plt.ylabel("Setosa")
    plt.xlabel("Sepal Length (cm)")
    plt.title("Probability of 'setosa', " +
              "as function of sepal-length")
    plt.tight_layout

    # Plot the fit
    x = np.linspace(4, 8, 100)
    alpha = model.params[0]
    beta = model.params[1]
    y = logistic(x, beta, alpha)

    plt.plot(x, y,'r')
    plt.xlim([4, 8])

    out_file = 'setosa.jpg'
    plt.savefig(out_file, dpi=200)
    plt.show()
    print(f'Results save to {out_file}')

    return(x, y)


def find_probabilities(x: np.arange, px: np.arange,
                       lengths: list) -> None:
    """ Find the probability that flower is a 'setosa'

    Parameters
    ----------
    x : sepal length
    px: corresponding probability of being 'setosa'
    lengths : values of interest
    """

    # find the closest x-value
    for length in lengths:
        index = np.max(np.where(x<length))
        print(f'For a length of {length:4.2f} cm, the ' +
        f'probability of being a "setosa" is {px[index]:5.3f}')

    # Find maximum length of having at least a 10% chance of
    # being a 'setosa'
    chance = 10/100 # [%]

    max_index = np.max(np.where(px>chance))
    print('The maximum length where you still have a ' +
        f'{chance*100:3.0f}% chance of being a "setosa" is ' +
        f'{x[max_index]:3.1f}cm.')


if __name__ == '__main__':
    # Get the data
    iris = sns.load_dataset('iris')

    # Count occurences of 'setosa' and 'others',
    # for each length
    f_fit = prepare_fit(iris)

    # fit the model
    # --- >>> START stats <<< ---
    model = glm('num_others + num_setosa ~ length',
                data=df_fit, family=Binomial()).fit()
    # --- >>> STOP stats <<< ---

    print(model.summary())
    (x, px) = show_results(iris, model)
    find_probabilities(x, px, [5, 6])
```

## 附录 B：解答

## 附录 C
置信区间公式

### 正态分布的标准差

给定一组正态分布的数据，最常被问到的问题是：“我们对底层总体的真实均值了解得有多好？”这个问题的答案由公式6.14给出，其尺度由均值的标准误差决定。

另一个可以提出的问题是“我们对数据的变异性了解得有多好？”。这里的变异性通常由标准差表示。标准差的双侧置信区间由下式给出

$$\sigma \sqrt{\frac{\chi_{dof;\alpha/2}^2}{dof}} \leq s \leq \sigma \sqrt{\frac{\chi_{dof;1-\alpha/2}^2}{dof}},$$

其中 $dof = len(data) - 1$ 是该数据集的自由度。

由此可以确定估计标准差的不确定性：

$$s \sqrt{\frac{dof}{\chi_{dof;1-\alpha/2}^2}} \leq \sigma \leq s \sqrt{\frac{dof}{\chi_{dof;\alpha/2}^2}},$$

### 二项分布

#### 一般情况

当在 $n$ 次试验中有 $n_S$ 次成功时，二项分布概率 $p$ 的最佳估计值为

$$\hat{p} = n_S/n.$$

$p$ 的置信区间由下式给出

$p\_lower = 1 - beta_{inv}(n - n_S + 1, n_S, 1 - \alpha/2)$
$p\_upper = 1 - beta_{inv}(n - n_S, n_S + 1, \alpha/2)$

其中 $beta_{inv}$ 是逆贝塔函数的 PPF 方法。

#### 大型数据集

对于大型数据集（$p * n > 10$），二项分布可以很好地用正态分布来近似。在这种近似下，$p$ 的置信区间为

$CI_p = \hat{p} \pm N.ppf(1 - \alpha/2) * \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$

其中 $\mathcal{N}$ 是标准正态分布。

### 泊松分布

#### 一般情况

总体中的罕见事件，例如特定疾病的发生，通常使用泊松分布建模。其中，发病率估计为观察期间观察到的事件数除以事件风险时间。

预期率的置信区间可以使用 $\chi^2$ 分布精确计算（Ulm 1990）：

$\lambda_{lower} = \frac{\chi^2_{2n, \alpha/2}}{2}$
$\lambda_{upper} = \frac{\chi^2_{2(n+1), 1-\alpha/2}}{2}$

其中 $n$ 是观察到的事件数，$\lambda_{lower}$ 和 $\lambda_{upper}$ 分别是 $\lambda$ 的下限和上限置信限。$\chi^2_{v, \alpha}$ 是自由度为 $v$ 的上尾概率的卡方分位数。

#### 大型数据集

当来自泊松分布的 $n$ 个样本的结果为 $X_1, X_2, ..., X_n$ 时，对于大的 $n$，$\alpha$-% 置信区间可以使用 Wald 区间来估计，该区间利用了检验统计量的渐近正态性：

$conf\_interval = \bar{X} \pm N.ppf(\alpha/2) * \sqrt{\frac{\bar{X}}{n}}$

## 附录 D
网络资源

- **anaconda** https://www.anaconda.com/products/individual
- **astroem and murray: feedback systems** http://www.cds.caltech.edu/~murray/amwiki 关于控制系统的免费在线书籍
- **bokeh** https://bokeh.org/
- **git** https://git-scm.com/
- **github** https://github.com/
- **gohlke** http://www.lfd.uci.edu/~gohlke/pythonlibs/
- **Introduction to PyMC** http://camdavidsonpilon.github.io/Probabilistic-Programming-and-Bayesian-Methods-for-Hackers/
- **ipython** http://ipython.org/
- **jupyter** https://jupyter.org/
- **matplotlib** https://matplotlib.org/
- **numpy** https://numpy.org/devdocs/
- **pandas** https://pandas.pydata.org/docs/
- **pep8 = python style guide** https://pep8.org/.
- **pingouin** https://pingouin-stats.org/
- **plotly** https://plot.ly/
- **pypi** https://pypi.org/
- **pyqtgraph** http://pyqtgraph.org/
- **pysimplegui** https://github.com/PySimpleGUI/PySimpleGUI
- **pytest** https://docs.pytest.org
- **python** https://www.python.org/
- **python tutorial** https://docs.python.org/3/tutorial/
- **real python** https://realpython.com/

### 附录 D：网络资源

正则表达式 - 速查表 https://www.debuggex.com/cheatsheet/regex/python

正则表达式 http://www.regular-expressions.info/

样本量 https://sample-size.net

scikit-learn https://scikit-learn.org/

scikit-posthocs https://github.com/maximtrp/scikit-posthocs

scipy https://www.scipy.org/

scipy 讲义 https://scipy-lectures.org/

seaborn https://seaborn.pydata.org/

statsintro-2e https://github.com/thomas-haslwanter/statsintro-python-2e

spyder https://www.spyder-ide.org/

stackoverflow https://stackoverflow.com/

statsmodels https://www.statsmodels.org/

tortoisegit https://github.com/TortoiseGit/TortoiseGit

wing http://www.wingware.com/

winpython https://winpython.github.io/

## 术语表

**方差分析** 也称为 ANOVA。比较组内变异与组间变异。用于比较三个或更多组的测量值。

**自相关** 信号与其自身平移副本的相关性。用于发现信号中的隐藏模式。

**贝叶斯定理** 描述一个事件的概率，基于可能与该事件相关的条件的先验知识。例如，如果已知健康问题的风险随年龄增长而增加，贝叶斯定理允许更准确地评估已知年龄个体的风险（通过以其年龄为条件），而不是简单地假设该个体是整个人口的典型代表。在贝叶斯概率解释中，该定理表达了信念程度（以概率表示）应如何理性地改变以考虑相关证据的可用性。贝叶斯推断是贝叶斯统计的基础。

**偏差** 样本统计量与相应总体统计量的系统性偏差。通常由受试者选择不当引起。

**区组化** 通过固定一个无法随机化的变量来减少其变异性。

**箱线图** 数据分布的常用可视化方法，由一个带内部线条的箱子以及顶部和底部的须线表示。箱子表示第一和第三四分位数，线条表示数据样本的中位数。须线可以表示数据的范围，或 1.5 * 四分位距内的最极端值。

**病例对照研究** 一种观察性研究类型，其中识别出两个在结果上存在差异的现有组，并基于某些假定的因果属性进行比较。（“先治疗，后选择。”）

**分类数据** 可以取有限且通常固定数量的可能值的数据，没有自然顺序。（如果“平均值”没有意义。）

**百分位数** 也称为“百分位数”。α% 百分位数是大于 α% 样本/总体的统计量值。例如，中位数是 50% 百分位数。

**协变量** 研究中未控制的参数。

**队列研究** 一种观察性研究类型，首先选择患者，然后跟踪其发展。例如，在医学中，队列研究始于对风险因素的分析。然后研究跟踪一组没有疾病的人。最后，使用相关性来确定受试者感染的绝对风险。（“先选择，后治疗。”）

**置信区间** 对于参数：总体参数的区间估计，以定义的百分比概率（例如，95%-CI）包含参数的真实值。对于数据：包含 95% 数据的区间估计。

**相关性** 两个或多个随机变量偏离独立性的任何情况。

**协变量** 指可能预测所研究结果的变量，可以是因子或协变量。

**交叉研究** 一种纵向研究，所有受试者接受一系列不同的治疗。

**累积分布函数** 找到随机变量值低于给定值的概率。

**密度** 连续参数的函数。

**自由度** 自由度的数量是在统计量的最终计算中可以自由变化的数值数量。

**密度** 一个连续函数，描述随机变量取给定值的相对可能性。例如：*核密度* 估计 (KDE)，或 *概率密度* 函数 (PDF)。

**设计矩阵** 回归模型 $y = \mathbf{X} \cdot \beta + \epsilon$ 中的数据矩阵 **X**。

**分布** 为随机实验的每个可测量结果子集分配概率的函数。

**实验研究** 受试者的选择以及研究条件都在研究者控制下的研究。

**因子** 也称为 *处理* 或 *自变量*，是由实验者操纵的解释变量。研究的受控参数。

**函数** 一个 Python 对象，接受输入数据，执行命令和计算，并可以返回一个或多个返回对象。

**广义线性模型** 通过允许线性模型通过链接函数与响应变量相关联，对线性回归的推广。例如，线性模型可以是 $y = m * x + b$，而 GLM 可以是 $y = \frac{1}{1+exp(-m*x+b)}$。

**假设检验** 用于检验统计假设的统计推断方法。

**峰度** 分布相对于正态分布的峰值程度的度量。对于正态分布的数据，峰度约为 3。偏离 3 的值称为 *超额峰度*。

**线性回归** 使用线性预测函数对标量变量（*因变量*）进行建模。未知的模型参数从数据中估计。
简单线性回归：$y = k * x + d$。
多元线性回归：$y = k_1 * x_1 + k_2 * x_2 + \cdots + k_n * x_n + d$。

**位置** 移动概率分布均值的参数。

**逻辑回归** 也称为 *logit 回归*。描述单次试验可能结果的概率被建模为解释（预测）变量的函数，使用逻辑函数：$f(x) = \frac{L}{1+e^{-k(x-x_0)}}$。

**马尔可夫链** 过程的随机模型，其中每个状态的概率仅取决于前一个状态。

**最大似然** 对于固定的数据集和基础统计模型，最大似然法选择使似然函数最大化的模型参数值集。直观地说，这最大化了所选模型与观测数据的“一致性”，对于离散随机变量，它确实最大化了在所得分布下观测数据的概率。

**中位数** 将数据样本的上半部分与下半部分分开的值。

**最小化** 与 *随机化* 密切相关。在此方法中，选择受试者数量最少的处理，并以大于 0.5 的概率将该处理分配给下一个患者。

**众数** 离散或连续概率分布中的最高值。

**模块** 包含 Python 变量和函数定义的文件。

**蒙特卡洛模拟** 基于随机变量的重复抽样，对某些参数的行为进行重复模拟。

**数值数据** 可以用（连续或离散）数字表示的数据。

**观察性研究** 受试者分配到处理组还是对照组不在研究者控制下的研究。

**配对检验** 当两个数据集中的值之间存在以下一一对应关系时，两个数据集是 *配对* 的：(1) 每个数据集具有相同数量的数据点。(2) 一个数据集中的每个数据点与另一个数据集中的一个且仅一个数据点相关。

**百分位数** 也称为 *百分位数*。大于或等于 p*100% 数据的值，其中 $0 < p < 1$。

**总体** 包括数据集中的所有元素。

**事后分析** 分析数据中未事先指定的模式。例如，在 ANOVA 确定至少一个测试组 *不* 来自同一总体后，*事后检验* 可以调查 *哪些* 组彼此不同。

**功效分析** 计算所需的最小样本量，以便能够合理地检测到给定大小的效应。

**功效** 与 *灵敏度* 相同。表示为 $1 - \beta$，其中 $\beta$ 是 II 类错误的概率。

**主要结局指标** 研究中最重要的结局指标。

**概率密度函数 (PDF)** 一个连续函数，其在给定点的值提供了相应随机变量的值接近该点的相对可能性。在给定区间内找到随机变量值的概率是概率密度函数在该区间上的积分。

**概率质量函数 (PMF)** 一个离散函数，定义在实验或观察中获得给定事件数的概率。

## 参考文献

Altman, D. G. (1999). *医学研究实用统计学*. 伦敦: Chapman & Hall/CRC.
Andrade, C. (2015). 主要结局指标及其在临床试验中的重要性. *76*, e1320–e1323.
Bishop, C. (2007). *模式识别与机器学习*. 柏林: Springer.
Box, J. F. (1978). *R. A. 费希尔：一位科学家的生平*. 纽约: Wiley.
Button, K. S., Ioannidis, J. P. A., Mokrysz, C., Nosek, B. A., Flint, J., Robinson, E. S. J., & Munafò, M. R. (2013). 统计功效不足：小样本量如何损害神经科学研究的可靠性. *14*, 365–376.
Chatfield, C., & Xing, H. (2019). *时间序列分析* (第7版). 伦敦: Chapman and Hall/CRC.
Chow, S-C., Shao, J., & Wang, H. (2008). *临床研究中的样本量计算* (第2版). 博卡拉顿: Chapman & Hall/CRC.
Dobson, A., & Barnett, A. (2018). *广义线性模型导论* (第4版). 博卡拉顿: CRC Press.
Duda, R. O., Hart, P. E., & Stork, D. G. (2004). *模式分类* (第2版). 纽约: Wiley-Interscience.
Ghasemi, A., & Zahediasl, S. (2012). 统计分析的正态性检验：非统计学家指南. *国际内分泌与代谢杂志, 10*(2), 486–489.
Haslwanter, T. (2021). *Python信号分析实践*. 柏林: Springer International Publishing.
Holm, S. (1979). 一种简单的序贯拒绝多重检验程序. *斯堪的纳维亚统计杂志, 6*, 65–70.
Hyndman, R. J., & Athanasopoulos, G. (2018). *预测：原理与实践* (第3版). OTexts.
Ioannidis, J. P. A. (2005). 为什么大多数已发表的研究结果是错误的. *2*, e124.
Kaplan, D. (2009). *统计建模：一种新方法*. 圣保罗: Macalester College.
Kaplan, R. M., & Irvin, V. L. (2015). 大型NHLBI临床试验出现零效应的可能性随时间增加. *PLoS One, 10*(8), e0132382.
Klamroth-Marganska, V., Blanco, J., Campen, K., Curt, A., Dietz, V., Ettlin, T., et al. (2014). 卒中后上肢三维任务特异性机器人治疗：一项多中心、平行组随机试验. *柳叶刀神经病学, 13*(2), 159–166.
McCullagh, P. (1980). 有序数据的回归模型. *皇家统计学会杂志. B辑 (方法论), 42*(2), 109–142.
McCullagh, P., & Nelder, J. (1989). *广义线性模型* (第2版). 柏林: Springer.
McGraw, K. O., & Wong, S. P. (2022). 一种通用语言效应量统计量. *111*(2), 361–365.
Montgomery, D. C. (2019). *统计质量控制导论* (第8版). 纽约: Wiley.
Nuzzo, R. (2014). 科学方法：统计误差. *自然*, *506*(7487), 150–152.
OSC, O. S. C. (2015). 心理学. 估计心理科学的可重复性. *科学*, *349*(6251):aac4716.
Pilon, C. D. (2015). 面向黑客的概率编程与贝叶斯方法.
Riffenburgh, R. (2012). *医学统计学* (第3版). 剑桥: Academic.
Rosenbaum, P. R., & Rubin, D. B. (1983). 倾向得分在观察性研究因果效应中的核心作用. *生物统计学*, *70*(1), 41–55.
Scopatz, A., & Huff, K. D. (2015). *物理学中的有效计算*. 塞瓦斯托波尔: O’Reilly Media Inc.
Sellke, T., Bayarri, M. J., & Berger, J. O. (2001). 用于检验精确零假设的p值校准. *美国统计学家*, *55*, 62–71.
Shumway, R. H., & Stoffer, D. S. (2017). *时间序列分析及其应用*. 柏林: Springer.
Smith, III, J. O. (2007). *离散傅里叶变换 (DFT) 的数学：含音频应用*. W3K Publishing.
Ulm, K. (1990). 计算标准化死亡率比 (SMR) 置信区间的简单方法. *I3I*, 373–375.
Wilkinson, G., & Rogers, C. (1973). 用于方差分析的因子模型的符号描述. *应用统计学*, *22*, 392–399.

**前瞻性研究** 前瞻性研究在研究期间观察结局（如疾病的发展），并将其与其他因素（如疑似风险或保护因素）相关联。

**包** 包含一个或多个Python模块和一个“.ini”文件的文件夹。

**分位数** 大于或等于 p*100% 数据的值，其中 0<p<=1。

**四分位数** 大于或等于 25% / 50% / 75% 数据的值（第一/第二/第三四分位数）。第二四分位数等同于中位数。

**随机化** 通过将同质的研究对象组分为*对照组*（不接受治疗）和*处理组*，以消除研究结果偏差的方法。

**等级数据** 编号数据，其中编号对应于数据的秩次，即排序数据序列中的位置，而非连续值。

**回归** 根据一个或多个其他变量的值预测一个变量的值。

**正则表达式** 定义搜索模式的字符序列，主要用于字符串的模式匹配。适用于Unix，以及*Python*、*Perl*、*Java*、*C++*和许多其他编程语言。

**残差** 观测值与估计函数值之间的差异。

**回顾性研究** 回顾性研究向后看，检查与研究开始时确定的结局相关的疑似风险或保护因素的暴露情况。

**ROC曲线** *受试者工作特征*曲线的缩写。显示真阳性率与假阳性率关系的图表。ROC曲线是确定区分两组最佳值的工具。

**样本** 来自总体的一个或多个观测值。

**尺度参数** 控制概率分布方差的参数。

**灵敏度** 正确识别的实际阳性比例（例如，正确识别为患病的病人百分比）。

**形状参数** 超出*位置*和*尺度*参数、控制概率分布形状的参数。很少使用。

**显著性水平** 用α表示，是在假设零假设为真的前提下，研究拒绝零假设的概率。对于*显著差异*，通常使用α = 5%的显著性水平。

**偏度** 分布不对称性的度量。

**特异度** 正确识别的实际阴性比例（例如，正确识别为未患病的健康人百分比）。

**标准差** 方差的平方根。

**标准误差** 通常指*均值的标准误差*。统计量方差的平方根。

**处理** 同*因素*。

**I类错误** 当零假设为真时拒绝零假设，即发生I类错误。I类错误的概率是假设检验的显著性水平，通常用α表示。

**II类错误** 当备择假设为真时拒绝备择假设（未能拒绝零假设），即发生II类错误。因此，它依赖于备择假设。II类错误的概率通常用$\beta$表示。

**非配对检验** 使用两组独立数据的检验。

**变量** 作为数量占位符的符号。例如，变量*体重*可能代表一个研究对象的体重。与下文*变体*的含义进行比较。

**方差** 衡量一组数据离散程度的度量。数学上，它是与均值偏差的平方的期望值：$Var(X) = E[(X - \mu)^2]$。样本方差给出了总体方差的估计，但存在$\frac{n-1}{n}$因子的偏差。因此，总体方差的最佳无偏估计由$s^2 = \frac{1}{n-1} \sum_{i=1}^{n} (y_i - \bar{y})^2$给出，这被称为*（无偏）样本方差*。

**变体** 变量的一种具体表示。例如，变体 [65.3, 73.2] 可能是变量*体重*的具体实例。

# 索引

**A**
赤池信息量准则 (AIC), 240, 248
备择假设, 148
Anaconda, 9
方差分析 (ANOVA), 168
- 平衡, 168
- 三因素, 175
- 双因素, 174
安斯库姆四重奏, 258
ARMA, 224
数组, 16
自相关, 217
自回归积分滑动平均模型 (ARIMA), 223

删失, 198
百分位数, 107
中心极限定理, 123
卡方检验, 181, 183
临床研究计划, 102
临床相关性, 149
临床意义, *参见* 临床相关性
代码版本控制, 285
决定系数, 214
- 调整后, 244
协变量, 94
科恩 d 值, 149, 162
条件数, 253
置信区间, 127, 135, 182
验证性研究, 146
混杂因素, 94
消费者风险, 148
列联表, 181
对照组, 96
相关性
- 自相关, 217
- 系数, 208
- 互相关, 205
- 肯德尔 τ, 210
- 矩阵, 214
- 皮尔逊, 209
- 斯皮尔曼, 210
协方差, 208
协变量, 94, 235
Cox 比例风险模型, 202
Cox 回归模型, 202
互相关, 205
累积分布函数 (CDF), 107, 113
累积频率, 74

**B**
后端, 63
贝叶斯法则, 277
贝叶斯定理, 275
贝叶斯信息准则 (BIC), 248
贝叶斯统计, 275
偏差, 98
双变量, 90
双变量数据, 78, 208
盲法, 100
区组随机化, 99
邦费罗尼校正, 173
自助法, 262

**C**
单元均值模型, 236
删失, *参见* 删失

## D

数据
- 分类, 89
- 名义, 89
- 数值, 89
- 有序, 89
- 排序, 89

数据分解, 218

数据展示, 59

数据框, 17

数据输入, 49

调试器, 283

自由度 (DOF), 94

密度, 92

因变量, 235

设计矩阵, 234

实验设计
- 析因, 100
- 观察性, 96

字典, 17

分布
- 伯努利, 116
- 二项, 117
- 中心, 105
- 卡方, 128
- 连续, 132
- 离散, 115
- 指数, 134
- 指数族, 266
- F 分布, 129
- 弗雷歇, 197
- 超几何, 119
- 位置, 111
- 对数正态, 132
- 正态, 120
- 泊松, 118
- 尺度, 112
- t 分布, 126
- 均匀, 134
- 威布尔, 133
- z, 120

文档, 102

虚拟编码, 236

## E

效应, 236

效应量, 162

内生变量, 235

错误
- 第一类, 147
- 第二类, 148

Excel, 54

超额峰度, 112, 252

外生变量, 235

期望值, 92

解释变量, 235

探索性研究, 146

## F

析因设计, 100

因子, 94

菲利本估计, 141

频率, 181

频率表, 181, 183

冻结分布, 114

冻结分布函数, 116

## G

高斯分布, 120

广义线性模型 (GLM), 266

几何平均数, 107

Git, 285

Github, 286

图形用户界面 (GUI), 287

## H

霍尔姆-邦费罗尼校正, 174

霍尔姆校正, 174

同方差性, 258

假设, 144

假设检验, 229

## I

发病率, 183

自变量, 235

索引, 17

推断, 87

集成开发环境 (IDE), 28

交互作用, 95

截距, 167, 235

解释
- 贝叶斯, 275
- 频率学派, 275

四分位距 (IQR), 108

IPython
- 个性化, 31
- 技巧, 45

## J

Jupyter
- notebook, 30
- Qt console, 29

## K

卡普兰-迈耶生存曲线, 199

核密度估计 (KDE), 72

峰度, 112, 252

## L

似然比, 154

线性预测器, 266, 267

线性回归, 211
- 假设, 257

连接函数, 267, 270

列表, 16

对数似然函数, 247

逻辑函数, 267

有序逻辑回归, 270

逻辑回归, 266, 267

## M

主效应, 95

马尔可夫链蒙特卡洛建模, 278

Matlab, 从中输入数据, 54

Matplotlib, 63

最大似然, 246

均值, 105

中位数, 106

最小化, 99

众数值, 106

众数, 106

模型
- ARIMA, 223
- ARMA, 224

模块, 14

矩
- 一阶, 92
- 二阶标准化, 93

多重共线性, 253

多重比较, 172

多变量, 90

多变量数据, 80

## N

NaNs, 106

阴性似然比, 154

阴性预测值, 152

非参数检验, 140, 159

无应答偏差, 98

正态分布, 120
- 示例, 123
- 和, 122

正态性检验, 140

干扰因子, 94

零假设, 125, 145

Numpy, 8

## O

独热编码, 236

单尾 t 检验, 161

有序逻辑回归, 266

普通最小二乘法 (OLS), 211

异常值, 140

## P

Pandas, 20

参数检验, 140, 159

偏自相关, 221

Patsy, 233

模式, 205

百分位数, *参见* 百分位数

Pingouin, 40

绘图
- 3D, 80
- 箱线图, 76
- 误差条, 75
- 直方图, 71
- 交互式, 66
- kde, 72
- pp-plot, 141
- 概率图, 140, 141
- probplot, 140
- qq-plot, 141
- 地毯图, 73
- 散点图, 71
- 曲面图, 80
- 单变量数据, 71
- 线框图, 80

总体, 87

阳性似然比, 154

阳性预测值, 152

事后分析, 172

后验概率, 276

功效, 147, 149

功效分析, 98, 149

预测变量, 235

预测器, 线性, *参见* 线性预测器

患病率, 153

主要结局指标, 95

先验概率, 276

概率密度函数 (PDF), 92, 120

概率分布, 91

概率质量函数 (PMF), 90, 91, 116

过程
- ARMA, 223
- 自回归 (AR), 223
- 滑动平均 (MA), 223

生产者风险, 147

比例优势模型, 272

P 值, 145

Pylab, 63

Pyplot, 63

Pyqtgraph, 289

PySimpleGUI, 288

Python, 7
- 数据结构, 15
- 分布, 8
- IDE, 36
- 安装, 10
- 绘图, 62
- 资源, 13
- 技巧, 44

## Q

Qt console, 34

## R

随机变量, 90

随机化, 99

随机对照试验, 96

范围, 107

秩相关, 210

回归子, 235

回归
- 线性, 211
- 多元线性, 214, 233, 236
- 多重, 233

回归系数, 236

回归元, 235

正则表达式, 53

仓库, 6

残差, 95, 211

响应变量, 235

版本控制, 285

右删失数据, 199

ROC 曲线, 155

## S

样本, 87

样本均值, 92

样本选择, 97

样本量, 149

样本标准差, 93

样本方差, 169

散点图矩阵, 214

Scipy, 8

Seaborn, 39

敏感度, 152

形状参数, 112

显著性水平, 145

简单线性回归, 232

偏度, 112, 252

切片, 17

特异度, 152

标准差, 93

标准误, 109

标准正态分布, 120

平稳过程, 223

统计推断, 145

统计建模, 229

Statsmodels, 41

分层随机化, 99

学生化极差, 172

研究
- 病例对照, 96
- 队列, 96
- 对照, 96
- 交叉, 97
- 横断面, 96
- 实验性, 96
- 纵向, 96
- 观察性, 96
- 前瞻性, 96
- 回顾性, 96
- 非对照, 96

研究设计, 96

平方和, 169

生存分析, 197

生存时间, 197

## T

检验, 284
- ANOVA, 168, 174
- 二项, 118
- 卡方, 列联, 186
- 卡方, 单因素, 185
- Cochran's Q, 181, 193
- Durbin-Watson, 253, 259
- F 检验, 171
- Fisher 精确, 188
- Friedman, 176, 177
- Jarque-Bera, 253
- Kolmogorov-Smirnov, 142
- Kruskal-Wallis, 174
- Levene, 169
- Lilliefors, 142
- 对数秩, 202
- Mann-Whitney, 166
- McNemar's, 191
- nose, 284
- 综合, 143, 252
- 配对 t 检验, 164
- PyTest, 284
- Shapiro-Wilk, 142
- t 检验, 独立组, 165
- t 检验, 单样本, 159
- Tukey's, 172
- unittest, 284
- 方差比, 171
- Wilcoxon 符号秩和, 162

时间序列分析, 217

Tortoisegit, 287

转换, 143

处理, 94

元组, 16

双尾 t 检验, 161

## U

未解释方差, 213

单峰, 110

单变量, 90, 105

## V

变异性, 93

方差, 93

变量, 90, 114, 123

向量, 16

版本控制, 285
- 代码版本控制, 285

## W

威布尔模量, 133

Wing, 39

WinPython, 9