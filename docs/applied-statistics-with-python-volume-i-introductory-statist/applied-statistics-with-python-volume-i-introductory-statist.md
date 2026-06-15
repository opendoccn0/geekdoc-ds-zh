

# Python应用统计学

第一卷：入门统计学与回归分析

列昂·卡加诺夫斯基

《Python应用统计学：第一卷：入门统计学与回归分析》专注于统计学的应用与计算方面，着重于概念理解和基于Python的计算。基于在托罗大学和布鲁克林学院多年教授入门和中级统计学课程的经验，本书汇编了应用统计学的多个方面，在注重概念理解的前提下，向读者传授统计学和计算科学的实用技能。本书不要求读者具备统计学和Python的先前经验，在深入讲解更高级方法之前，会从零开始解释基本概念。《Python应用统计学》适用于商学、经济学、生物学、社会科学和自然科学的本科生，同时也可作为更高级学生的补充教材。

**主要特点：**

-   专注于更入门的主题，如描述性统计、概率、概率分布、比例和均值假设检验，以及单变量回归。
-   本书的计算（Python）方法使我们能够更有效地学习统计学。它消除了手工/计算器计算的繁琐，并使人们能够学习更高级的主题。
-   标准化的sklearn Python包提供了对机器学习主题的高效访问。
-   作者在My Open Math网络门户（免费）的课程平台上提供了随机化的作业和考试。

**列昂·卡加诺夫斯基**是托罗大学数学系的副教授。他获得了哈尔科夫国立大学的理论物理学硕士学位，以及密歇根大学的应用数学硕士和博士学位。他最近的兴趣在于应用统计学的广泛领域，并开发了新的课程，包括使用R的生物统计学、使用R的精算师统计学以及使用R的商业分析。此外，他还在托罗学院的语言病理学研究生项目中教授统计学研究课程。

# Taylor & Francis

Taylor & Francis集团

http://taylorandfrancis.com

# Python应用统计学

第一卷：入门统计学与回归分析

列昂·卡加诺夫斯基

CRC出版社
Taylor & Francis集团
博卡拉顿 伦敦 纽约

CRC出版社是
Taylor & Francis集团的印记，一家informa企业
CHAPMAN & HALL图书

设计封面图片：© 列昂·卡加诺夫斯基

第一版于2025年出版
由CRC出版社出版
地址：佛罗里达州博卡拉顿西北行政中心大道2385号，套房320，邮编33431
以及由CRC出版社出版
地址：英国牛津郡阿宾登米尔顿公园4广场，邮编OX14 4RN

*CRC出版社是Taylor & Francis集团有限责任公司的印记*

© 2025 列昂·卡加诺夫斯基

我们已尽合理努力发布可靠的数据和信息，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尝试追溯本出版物中所有复制材料的版权所有者，如果未获得以这种形式出版的许可，我们向版权所有者表示歉意。如果任何版权材料未被确认，请写信告知我们，以便我们在任何未来的重印中予以纠正。

除美国版权法允许的情况外，本书的任何部分不得以任何形式通过任何电子、机械或其他方式（无论是现在已知的还是将来发明的）进行重印、复制、传输或利用，包括影印、缩微拍摄和录制，或在任何信息存储或检索系统中使用，未经出版商书面许可。

要获得影印或以电子方式使用本作品材料的许可，请访问[www.copyright.com](http://www.copyright.com)或联系版权结算中心（CCC），地址：马萨诸塞州丹弗斯罗斯伍德大道222号，邮编01923，电话：978-750-8400。对于CCC上不可用的作品，请联系[mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*商标声明*：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN：978-1-032-75193-1（精装）
ISBN：978-1-032-75263-1（平装）
ISBN：978-1-003-47311-4（电子书）

DOI：[10.1201/9781003473114](https://doi.org/10.1201/9781003473114)

由KnowledgeWorks Global Ltd.使用Latin Modern字体排版

*出版商注*：本书由作者提供的照相排版稿编制而成。

# 目录

前言 ix

## 1 引言 1

1.1 统计学简介 1

1.2 数据简介 2

1.3 抽样方法 7

1.4 统计实验 8

1.5 本书路线图 9

## 2 描述性数据分析 11

2.1 数值数据 11

2.1.1 样本与总体均值 11

2.1.2 数值分布形状 14

2.1.3 方差与标准差 18

2.1.4 中位数、四分位数与箱线图 22

2.2 分类数据 26

2.2.1 表格与条形图 26

2.2.2 列联表 28

2.2.3 跨组比较数值数据 30

## 3 概率 35

3.1 概率基本概念 35

3.2 加法法则 37

3.3 简单有限概率分布 38

3.4 事件的补集 41

3.5 独立性 42

3.6 条件概率 45

3.7 列联表概率 46

3.8 一般乘法法则与树状图 56

3.9 概率分布的期望值 62

## 4 概率分布 65

4.1 概率分布 65

4.2 正态分布 67

4.2.1 正态分布模型 67

4.2.2 正态概率计算 70

4.2.3 中心极限定理 73

# 目录

vii

## 8.3 线性模型示例

- 8.3 线性模型示例

# Taylor & Francis

Taylor & Francis集团

http://taylorandfrancis.com

# 前言

本教材基于在Touro大学和布鲁克林学院多年教授初级和中级统计学课程的经验。与其他作者类似，我对拼凑现有教材内容感到沮丧，因此希望创建一本自己的教材，按照我喜欢的方式涵盖主题，并教授我认为对学生最重要的技能。在本教材中，我专注于应用统计学，将数学推导留给相应的数理统计课程，而是集中于对学科概念的理解。在应用统计学中，我们自然避免任何冗长的手算，并教授学生有用的计算科学技能。目标读者包括商学、经济学、生物学、社会科学和自然科学的本科生，但其他更高级的学生也可能从中受益。经与出版商制作团队协商，最好将这本大型教材分成两个更易管理的部分。本书是《应用统计学与Python》的第一卷。它专注于更入门的主题，如描述性统计、概率、概率分布、比例和均值假设检验，以及单变量回归。本书的第二卷将涵盖方差分析、多元回归、模型选择、lasso、ridge、逻辑回归、KNN、支持向量分类器、非线性模型、树模型、聚类等。

通常，统计学是学生最不喜欢的学科。我敢说，部分原因可能归咎于教学风格，这种风格往往过于数学化，和/或过于依赖冗长、老式的手算，最多只是少量使用科学计算器，而大量使用上世纪的表格。现在没有人再那样做真正的统计了；那么，我们为什么要教学生过时、不切实际且耗时的技能呢？这就像用对数尺教对数。我坚信，我们应该专注于统计检验的概念理解和适用性，并使用适当的计算工具进行实际计算。对于更大的数据文件，还有许多新的计算方法至关重要，如正则化方法（lasso、ridge等）、交叉验证、树结构、集成方法等。所有这些都需要成熟的软件实现，无法在Excel等工具中完成。

初级和中级统计学有几十种不同的教材。其中一些介绍了计算软件，如SPSS、STATA、Minitab、R等，但通常是在计算机实验室中单独进行，并且仅针对基于数据文件的某些问题[15, 13, 5, 14, 12, 18, 3, 16, 2, 7]。另一方面，有许多基于软件的统计学教材，假设学生已经修过统计学课程[8, 17, 4, 9, 1, 6, 19, 10, 11, 20]。其中一些使用Python，但大多数使用R。在本书中，我不假设学生有统计学方面的先前经验。我们从头开始学习基本概念并开发更高级的方法。我使用Python作为每一步的计算工具，因为它具有惊人的多功能性和灵活性。它是一种免费的编程语言，初学者和高级从业者都在使用，并且有许多用于统计学及其应用的免费附加库。它是一种脚本语言，允许将原本繁琐的手算转化为逐步函数，学生可以看到每次计算的结果，从而实时从数据中获取信息。

本教材与其他教材的主要区别在于，以清晰易懂的方式将代码编织到文本的每一步，为学生提供一个实用的计算工具，这将使他们在本课程和许多其他课程中受益。每章的作业和考试在我的My Open Math网络门户课程平台上提供。这是一个用于教授数学和统计学的绝佳免费平台。所有问题都是随机生成的。我为每章提供脚本文件，其中包含每个问题的清晰说明，学生们表示，与那些不得不处理老式统计学方法的同学相比，他们非常喜欢这门课程。

# 1 引言

## 1.1 统计学简介

统计学是处理数据收集（民意调查、调查、实验等）以及随后的数据分析和解释的科学。它已成为几乎所有学科不可或缺的一部分，从商业和经济到医学、生物学、工程学等。

考虑一个来自医学的典型例子。一种新的降胆固醇药物被发明出来，需要测试其疗效与医疗实践中使用的标准药物相比如何。在对200名高胆固醇患者的研究中，每个人被**随机**分配到两组之一：
**治疗组** - 98名患者接受新药治疗。
**对照组** - 102名患者接受标准药物治疗。
一个月后评估结果。对于治疗组，77/98 = 0.786 = 78.6%的患者胆固醇水平降低了10点以上。在对照组中，75/102 = 0.735 = 73.5%的患者胆固醇水平降低了10点以上。

治疗组在胆固醇显著降低方面有大约5%的更好机会。统计学的主要问题是，这是偶然发生的，还是一个**统计上显著**的结果。任何数据中总是存在**自然变异（波动）**——一枚完全公平的硬币抛掷200次，并不会恰好落在100次正面和100次反面。每次这样的试验结果都会略有不同。那么问题就变成了，如果新药和旧药的效果大致相同，获得5%差异的可能性有多大？我们必须等到后面的章节才能开发计算工具来回答这个问题，但直观地说，差异越大，偶然获得它的可能性就越小。

## 1.2 数据简介

文件必须采用正确的数据格式，以便统计软件读取和分析。将广泛使用两个标准文件：HELPrct（关于药物滥用者的医疗数据）和CPS85（关于小时工资的经济数据）。我们在下面展示第一个文件一部分的摘要。Python代码行以以井号#开头的文本注释掉。这些是为我们人类理解正在发生的事情而提供的解释。Python通过引入许多库（如下文导入的pandas）来处理统计学和数据科学。Pandas库有read_csv()命令，用于读取逗号分隔值（.csv）格式的数据文件，如下所示。.shape命令显示HELPrct文件中有453名药物滥用者，有31列描述他们。这里，我们只展示一个非常小的部分，用双括号mydata[['cesd',...]]选择感兴趣的变量（列）。

```python
import pandas as pd   # pandas库在Python中处理数据框
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # 保存为mydata文件
print('数据框维度: ',mydata.shape)   # 行数和列数

mydata = mydata[['cesd','age','mcs','pcs','homeless','substance','sex']];
mydata   # 注意Python从第0行开始计数!!!
```

数据框维度: (453, 31)

```
      cesd  age       mcs       pcs homeless substance     sex
0      49   37  25.111990  58.413689   housed  cocaine    male
1      30   37  26.670307  36.036942  homeless  alcohol    male
2      39   26   6.762923  74.806328   housed   heroin    male
3      15   39  43.967880  61.931679   housed   heroin  female
4      39   32  21.675755  37.345585  homeless  cocaine    male
..    ...  ...        ...        ...      ...      ...     ...
448    28   33  41.943066  56.968681   housed   heroin    male
449    37   49  62.175503  57.253838   housed  alcohol    male
450    28   39  33.434536  40.045715  homeless   heroin  female
451    11   59  54.424816  53.732044  homeless  cocaine    male
452    35   45  30.212227  43.476074  homeless  alcohol    male

[453行 x 7列]
```

上面的文件具有**数据框（数据矩阵）**形式。每一行（案例）是一名患者，每一列是描述该患者的变量。变量有不同的类型。**age**（年龄）、**cesd**（抑郁评分）、**mcs**（心理健康评分）和**pcs**（身体健康评分）都是**数值（定量）变量**。**homeless**（无家可归状态）、**sex**（性别）和**substance**（物质滥用类型）都是**分类（定性）变量**（标签）。

## 数据介绍

下表展示了关于工资的CPS85.csv数据集：

```python
import pandas as pd
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/CPS85.csv"
mydata = pd.read_csv(url)   # save as mydata file
print('Data Frame dimensions: ',mydata.shape)   # shape #rows and # cols
mydata = mydata[['wage','educ','race','sex','south','married','exper','sector']];
mydata.head(10)
```

数据框维度：(534, 12)

| | wage | educ | race | sex | south | married | exper | sector |
|---|---|---|---|---|---|---|---|---|
| 0 | 9.00 | 10 | W | M | NS | Married | 27 | const |
| 1 | 5.50 | 12 | W | M | NS | Married | 20 | sales |
| 2 | 3.80 | 12 | W | F | NS | Single | 4 | sales |
| 3 | 10.50 | 12 | W | F | NS | Married | 29 | clerical |
| 4 | 15.00 | 12 | W | M | NS | Married | 40 | const |
| 5 | 9.00 | 16 | W | F | NS | Married | 27 | clerical |
| 6 | 9.57 | 12 | W | F | NS | Married | 5 | service |
| 7 | 15.00 | 14 | W | M | NS | Single | 22 | sales |
| 8 | 11.00 | 8 | W | M | NS | Married | 42 | manuf |
| 9 | 5.00 | 12 | W | F | NS | Married | 14 | sales |

变量`wage`、`age`、`educ`和`exper`是数值型变量，而`race`、`sex`、`south`、`married`和`sector`是分类变量。

最后，MHEALTH.csv数据文件包含了关于40名男性健康指标的大量信息。所有变量均为数值型。

```python
import pandas as pd
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
mydata = pd.read_csv(url)   # save as mydata file
print('Data Frame dimensions: ',mydata.shape)   # #rows and # cols
mydata = mydata[['AGE','HT','WT','WAIST','PULSE','BMI']];
mydata.head(10)
```

数据框维度：(40, 14)

| | AGE | HT | WT | WAIST | PULSE | BMI |
|---|---|---|---|---|---|---|
| 0 | 20 | 69.7 | 137.4 | 75.2 | 88 | 19.9 |
| 1 | 25 | 67.6 | 151.3 | 75.6 | 64 | 23.3 |
| 2 | 34 | 63.7 | 119.5 | 75.7 | 56 | 20.7 |
| 3 | 29 | 70.0 | 162.4 | 77.0 | 56 | 23.4 |
| 4 | 22 | 66.2 | 144.2 | 78.1 | 64 | 23.2 |
| 5 | 41 | 66.5 | 135.0 | 78.8 | 60 | 21.5 |
| 6 | 26 | 68.5 | 144.1 | 79.6 | 64 | 21.6 |
| 7 | 20 | 66.3 | 151.0 | 79.9 | 72 | 24.2 |
| 8 | 36 | 70.3 | 137.1 | 81.6 | 64 | 19.6 |
| 9 | 54 | 65.6 | 139.0 | 82.5 | 60 | 22.7 |

此外，数值（定量）变量可以细分为**离散**和**连续**两类。**离散变量**只能取不同的、独立的值，这些值通常以整数（0,1,2,...）计数。与**连续变量**（可以在某个范围内取任意值）不同，离散变量的可能取值是有限的或可数无限的。例如，一个班级的学生数量、车库里的汽车数量、书架上的书籍数量等是离散的，而距离、时间、身高、体重等是连续的。

分类（定性）变量也可以细分为**名义**和**有序**两类。**名义变量**代表没有任何内在顺序或关系的类别或标签。例如，性别、眼睛颜色、婚姻状况、实验组（处理组 vs. 对照组）、国家等。名义变量的取值称为**水平**。**有序变量**是具有顺序或等级的分类变量，但各水平之间的间隔不一定均匀或有意义。例如，教育水平（高中 < 学士 < 硕士 < 博士）、收入（低 < 中 < 高）以及调查中的李克特量表（非常不同意 < 不同意 < 中立 < 同意 < 非常同意）。

对于数值变量（无论是离散还是连续），均值、中位数等数值统计量以及数据变换是有意义的。对于分类变量（无论是名义还是有序），只有对每个组（水平）进行计数才有意义。还需注意，有些通过数字表示的变量实际上是分类变量，例如邮政编码。计算一个班级学生邮政编码的平均值没有任何意义。

除了单个变量的分类外，变量之间的关系在统计学中也起着重要作用。对于两个数值变量，散点图可以展示它们之间可能的关系。例如，考虑下图所示的物质滥用者中，CESD抑郁评分与MCS心理评分之间的依赖关系：

```python
import pandas as pd;
import seaborn as sns  # - seaborn is a Statistics graphics library

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file
# mydata.head(10)
sns.scatterplot(data=mydata, x="mcs", y="cesd")
```

![](img/aa8582c786706f354ba20892f12a1da1_15_0.png)

毫不奇怪，随着心理评分的升高，抑郁评分降低，因此这些变量是**负相关**（依赖）的。在这种情况下，x轴的`mcs`将是一个**解释（独立、预测）变量**，而y轴的`cesd`将是一个**响应（依赖）变量**。另一方面，男性的体重（`WT`）与腰围测量值（`WAIST`）是**正相关**的，如下图所示。

```python
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
mydata = pd.read_csv(url)   # save as mydata file
# mydata.head(10)
sns.scatterplot(data=mydata, x="WAIST", y="WT")
```

![](img/aa8582c786706f354ba20892f12a1da1_16_0.png)

最后，男性的体重（`WT`）与脉搏（`PULSE`）**不相关（独立）**，如下图所示。

```python
sns.scatterplot(data=mydata, x="PULSE", y="WT")
```

![](img/aa8582c786706f354ba20892f12a1da1_16_1.png)

请记住，**相关不意味着因果**。`mcs`并不会导致`cesd`分数的降低；它们只是相互关联的抑郁和心理状态的测量值。一个经典的“相关非因果”例子是纽约市地铁票价和披萨片的平均价格，自20世纪50年代以来，两者几乎保持不变。由于通货膨胀等原因，两者的价格多年来都在上涨，并非一个导致了另一个。

数据主要通过两种方式收集：**观察性研究和实验**。如果研究人员不直接干预数据的产生过程，这就是一项**观察性研究**。本节考虑的数据集都是观察性的。任何民意调查、问卷调查等都是观察性的。回顾过去查看医疗或商业记录的研究（*回顾性研究*），以及跟踪一个相似个体队列（群体）多年进入未来的研究（*前瞻性研究*）都是观察性的。然而，**实验**涉及操纵一个或多个自变量，以观察它们对因变量的影响。本章开头关于新型降胆固醇药物效果的例子就是一项实验研究。研究人员将患者随机分配到治疗组和对照组，并比较比例。解释变量`group`有两个水平（治疗和对照）。各组的比例是响应变量。*观察性研究可能只显示变量之间的关联/关系，而非因果关系。只有精心设计的随机实验才能用于确定因果关系。*

为了说明为什么基于简单关联推断因果关系是错误的，让我们考虑以下例子。一项关注血压和死亡率的医学研究可能发现，低血压与较高的死亡风险相关。然而，它并不直接导致死亡，而是由于心脏病的混杂效应。一个与解释变量（低血压）和响应变量（死亡率）都相关，但未被研究直接考虑的变量，称为**混杂（潜在）变量**。有方法可以处理混杂变量；不应忽视它们。

## 1.3 抽样方法

在统计学中，**总体**是所有个体或项目的集合，从中抽取一个小得多的**统计样本**进行研究。例如，在之前考虑的药物研究中，200名高胆固醇患者是从所有此类患者的总体中随机抽取的一个样本。这在实践中是不可行的与其对**全部人口**进行普查，不如考虑一个小型的随机样本。例如，总统支持率民意调查几乎每天都在进行。每次对数百万美国选民进行普查是不可能的，因此会获取一个规模小得多的1200-1500人的随机样本。样本应**具有目标总体的代表性**，这对民意调查机构来说并非易事。他们中的大多数未能正确预测唐纳德·特朗普在2016年的当选，忽略了赋予他优势的新“特朗普选民”。整个总体的特征称为**参数**，用希腊字母表示，如总体均值$\mu$。在样本上测量的相同量称为**统计量**，用带有特殊符号的普通字母表示，如样本均值$\bar{x}$。

在统计学中，我们几乎总是使用**简单随机样本**——一种**无偏**的方法，其中子集是随机选择的，所有项目被选中的可能性相等（就像电脑抽奖）。系统性偏差不同于数据中的自然变异，无法通过任何统计技术进行纠正。例如，在精通技术的年轻用户中进行的关于智能手机使用情况的调查，将无法准确反映整个总体的手机使用情况。

抽样中另一个可能的缺陷是**自愿响应**样本。例如，一份投票问卷被邮寄给大量个体样本，但只有更小的子样本做出了回应，对应着很高的**无回应率**。可能是大多数对选举有强烈看法的人做出了回应，这将产生额外的*偏差*。同样，像FOX和MSNBC这样高度党派性的网络的观众自我选择的民意调查，并不代表整个总体。还有其他更专业的抽样技术，如**分层抽样**、**整群抽样**等，但它们主要用于民意调查，本教材不予考虑。

## 1.4 统计实验

在本节中，我们考虑**随机实验设计**，它涉及将参与者随机分配到不同的实验条件，以控制混杂因素并允许因果推断。必须始终包括一个对照组，以便与一个或多个实验组进行比较提供基线。例如，在本章开头描述的新药研究中，有一个服用标准药物的患者对照组。此外，两组患者应以相似的方式服用新药和标准药物，例如饭后、一天中的同一时间等。随机化可以通过随机数生成器实现。这有助于解释无法控制的其他变量。例如，由于生活方式，一些患者可能更健康，因此随机化有助于平衡这些差异并避免偏差。实验应在不同的样本和/或不同的环境中重复足够多次。这增强了将观察到的效果推广到更大总体的信心。

在某些研究中，需要**随机区组设计**，它涉及在随机分配之前将参与者分成同质的区组。当存在可能影响结果但不是研究主要关注点的因素（混杂变量）时，它可能特别有用。例如，再次考虑新药实验，假设胆固醇水平中等偏高（中等）的患者与胆固醇水平非常高（高）的患者对药物的反应可能不同，这似乎是合乎逻辑的。因此，我们创建一个区组变量Chol，包含中等和高两个水平，根据此变量将所有200名患者分开，然后分别从中等组和高组中抽取等大小的简单随机样本。这种策略确保每个治疗组拥有相同数量的中等和高胆固醇水平患者。

此外，通过**双盲**减少无意的人为偏差也很重要，即患者和医生都不知道特定患者是服用新药还是标准药物。如果新药是与无治疗进行比较，对照组（无治疗）的患者仍应接受安慰剂，以避免可能的**安慰剂效应**。

## 1.5 本书路线图

在本书第一章结束时，让我们讨论一下本书其余部分的路线图。在本章中，我们介绍了一些统计学的基本概念。下一章回顾**描述统计学**的主要方法。它根据均值、标准差和计数来总结样本，并介绍重要的可视化方法，如直方图、箱线图等。在描述性方法中，我们只试图描述手头的样本，而不对其来源的更大总体进行任何推断；那将是**推断统计学**的任务。

推断统计学方法使用样本统计量对总体参数进行推断。然而，首先必须介绍/回顾与统计学相关的基本概率概念和概率分布（正态分布和二项分布）。接下来的章节介绍了推断统计学的主要方法，如置信区间和假设检验。它们应用于分类数据和数值数据，导致比例、拟合优度、独立性和均值检验。接下来，本书的第二部分将探讨更高级的主题，如方差分析、线性和非线性模型、多元和逻辑回归、树模型、主成分分析、聚类等。

# 2 描述性数据分析

本章回顾**描述统计学**的概念，它根据均值、标准差、计数、可视化等来总结样本。它不试图将样本统计量推广到整个总体（**推断统计学**）。

## 2.1 数值数据

我们在前面的导论章节中将数值数据定义为可以用数字描述的定量数据。在本章中，我们回顾此类数据的中心趋势和离散程度的标准度量。除了介绍基本的统计定义外，我们还引入一些新的概念，如处理缺失值（NAs）、截尾均值等。

### 2.1.1 样本均值和总体均值

我们从数值样本最标准的中心趋势度量——**均值**（平均值）开始。
对于一个包含$n$个测量值$x_1, x_2, ..., x_n$的样本，均值定义为：

$$\bar{x} = \frac{x_1 + x_2 + ... + x_n}{n} = \frac{\sum_{i=1}^n x_i}{n} = \frac{1}{n} \sum_{i=1}^n x_i \quad (2.1)$$

计算方法取决于你是处理需要手动输入数组的小型数据集，还是处理数据文件。
首先假设我们只有一个包含班级学生身高的小数据集，我们想求平均值。Python数组可以用`[]`定义，但需要导入*numpy*库才能有效地使用数值数组和统计函数。Numpy数组更适合统计，因为它们是向量化的（加法、减法和许多其他操作会自动逐元素完成），并且具有丰富的数学函数集。首先，定义`np.array()`，然后使用`np.mean`计算均值。结果使用格式规范（如`{: .4f}`）打印，以显示所需的小数位数，而不是完整的16位双精度精度。

```python
import numpy as np  # numerical library
x = np.array([69,64,63,73,74,64,66,70,70,68,67])
xbar = np.mean(x);
print('xbar = {:.4f} for n = {:d} observations'.format(xbar,len(x)))
```

xbar = 68.0000 for n = 11 observations

请注意，如果任何数据缺失并用*nan*表示，均值计算结果将是*nan*。为避免这种情况，我们必须调整命令：

```python
x = np.array([69,64,63,73,74,64,66,70,70,68,67,float("nan")])
xbar = np.mean(x);  print('regular mean xbar = {:.4f}'.format(xbar))
xbar = np.nanmean(x);  print('nanmean() xbar = {:.4f}'.format(xbar))
```

regular mean xbar = nan
nanmean() xbar = 68.0000

或者，我们可以将均值在低端和高端极端值处截尾指定百分比。

```python
from scipy import stats
x = np.array([69,64,63,73,74,64,66,70,70,68,67,float("nan")])
xbar = stats.trim_mean(x,0.1);
print('trimmed mean xbar = {:.4f}'.format(xbar))
```

trimmed mean xbar = 68.5000

接下来，让我们计算数据文件中定义的变量的平均值。我们使用HELPrct数据文件中的cesd抑郁评分，我们之前用过：

```python
import pandas as pd;  import numpy as np
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file
print(mydata[['cesd','pcs','mcs']].head(10)) # first 10 lines for 3 vars
print('\n')

xbar = np.mean(mydata['cesd'])  # data column is referenced as ['cesd']
print('mean of cesd = {:.4f}'.format(xbar))
```

cesd  pcs  mcs
0  49  58.413689  25.111990
1  30  36.036942  26.670307
2  39  74.806328  6.762923
3  15  61.931679  43.967880
4  39  37.345585  21.675755
5  6  46.475212  55.508991
6  52  24.515039  21.793024
7  32  65.138008  9.160530
8  50  38.270878  22.029678
9  46  22.610598  36.143761

mean of cesd = 32.8477

## 数值数据

我们也可以使用 `np.mean()` 函数或 `.mean` 方法一次性计算多个列的均值，如下所示。

```python
print('Mean of the two columns using np.mean:')
print( np.mean(mydata[['cesd', 'mcs']],axis=0) )

print('\nMean of the two columns .mean():')
print( mydata[['cesd', 'mcs']].mean() )
```

Mean of the two columns using np.mean:
cesd    32.847682
mcs     31.676678
dtype: float64

Mean of the two columns .mean():
cesd    32.847682
mcs     31.676678
dtype: float64

我们也可以计算数据框列的截尾均值：

```python
print('\nTrimmed mean from stats library : ',
        stats.trim_mean(mydata[['cesd', 'mcs']], 0.05))
```

Trimmed mean from stats library :  [33.06356968 31.31445885]

cesd抑郁分数代表了所有物质滥用者此类抑郁分数总体的一个样本。所有$N$名此类患者的分数的**总体均值**可以类似地找到：

$$\mu = \frac{x_1 + x_2 + ... + x_N}{N} = \frac{\sum_{i=1}^{N} x_i}{N}$$

通常，计算整个总体的均值是不切实际的，因此使用样本均值$\bar{x}$来估计$\mu$。对于抑郁分数，$\bar{x} = 32.85$是所有此类物质滥用者抑郁分数真实总体均值的**点估计**。自然地，对于更大的样本，准确性会提高。在后面的章节中，我们将开发一种量化方法（置信区间）来量化此类点估计的准确性。

考虑以下计算均值的有趣例子。假设在常规日期对班级30名学生中的29名进行了考试，班级平均分为72分。最后一名学生因家庭原因参加了补考，得了84分。新的平均分是多少？在这种情况下，没有给出实际的考试分数，但是可以找到在常规日期参加考试的29名学生的分数总和：

$$\bar{x} = \frac{\sum x}{n} \implies \sum x = \bar{x} \cdot n = 72 \cdot 29 = 2088$$

然后可以找到新的平均分：

$$\frac{72 \cdot 29 + 84}{30} = \frac{2088 + 84}{30} = 72.4$$

这比之前略高，因为缺席学生的分数高于平均分，这是合理的。

## 2.1.2 数值分布形状

**直方图**是数值数据的图形表示，它将观测值分组到箱中。箱的宽度可以变化。y轴显示每个箱的频率（观测值数量）。下面使用高级seaborn图形库来显示CPS85文件中每小时工资的直方图（kde=True在直方图顶部添加平滑的密度图）：

```python
import pandas as pd; import numpy as np; import seaborn as sns
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/CPS85.csv"
mydata = pd.read_csv(url) # save as mydata file
# print(mydata.head())

sns.histplot(data=mydata, x="wage", binwidth=2, kde=True)
# kde adds kernel density estimate smoothing histogram shape
# of the distribution. The binwidth allows varying the number of bins.
```

<Axes: xlabel='wage', ylabel='Count'>

![](img/aa8582c786706f354ba20892f12a1da1_24_0.png)

数值数据

15

上图直方图的**形状**表明，大多数小时工的收入低于每小时10美元，大约20美元/小时的要少得多，只有一人超过40美元/小时（一个异常值）。每小时工资的形状向右拖尾——**右偏形状**。右偏分布最常见的例子是收入。大多数人处于较低的收入范围，只有少数人赚很多钱，导致分布右侧有一个长而细的尾巴，如下图所示的2014年家庭收入分布：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/Income2014.jpg'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((550, 300))
```

![](img/aa8582c786706f354ba20892f12a1da1_25_0.png)

接下来，下面的退休年龄数据的直方图有一个更长的左尾——**左偏形状**。大多数人在60多岁和70多岁退休，但少数人可以在40多岁和50多岁提前退休。

```python
import pandas as pd; import numpy as np; import seaborn as sns
x = np.array([69,45,67,52,57,59,65,64,65,65,70,67,67,62,65])
sns.histplot(x)
```

```python
<Axes: ylabel='Count'>
```

![](img/aa8582c786706f354ba20892f12a1da1_26_0.png)

最后，下面的Python代码生成了**对称**（钟形）的考试分数分布，其左右拖尾程度大致相同。

```python
import numpy as np; import seaborn as sns
# Set seed for reproducibility (optional) np.random.seed(1)
# Mean and standard deviation for the normal distribution
mean = 70; std_dev = 10
# Number of test scores to generate
num_scores = 2000
# Generate normally distributed test scores
test_scores = np.random.normal(mean, std_dev, num_scores)
# Plot the histogram of the generated test scores
sns.histplot(test_scores)
```

<Axes: ylabel='Count'>

![](img/aa8582c786706f354ba20892f12a1da1_27_0.png)

直方图可以帮助我们识别分布的**众数**——分布中突出的峰值。本节中考虑的直方图都只有一个众数（峰值）——**单峰**。具有两个众数的分布称为**双峰**，而具有两个以上众数的分布称为**多峰**，如下图所示：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/UniBiMultiModal.jpg'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((600, 300))
```

![](img/aa8582c786706f354ba20892f12a1da1_27_1.png)

众数的定义不是很严格，但有助于更好地理解数据。例如，班级成绩分布通常是单峰的，只有一个突出的峰值，通常被指定为B或B-范围。然而，有时存在两个独立的学生群体，成绩好和成绩差，各有自己的峰值——双峰。

## 2.1.3 方差与标准差

均值描述了分布的中心，但数据围绕均值的变异性同样重要。在金融中，投资回报的变异性（*波动性*）衡量其风险。衡量数据均值周围变异性的标准方法是**标准差**。

定义$d_i = x_i - \bar{x}, i = 1, 2, ..., n$为数据相对于总体均值$\bar{x}$的偏差。均值位于数据的中心，因此一些偏差为正，而另一些为负；因此，它们在求和或平均时会相互抵消：

$$\sum d_i = \sum (x_i - \bar{x}) = \sum x_i - \sum \bar{x} = \bar{x}n - \bar{x}n = 0$$

相反，**样本标准差**对偏差的平方进行平均：

$$s = \sqrt{\frac{\sum_{i=1}^n (x_i - \bar{x})^2}{n - 1}} \quad (2.2)$$

**样本方差**只是样本标准差的平方：

$$s^2 = \frac{\sum_{i=1}^n (x_i - \bar{x})^2}{n - 1}$$

除以**自由度**$n - 1$而不是$n$，确保了样本方差是真实**总体方差**的无偏估计：

$$\sigma^2 = \frac{\sum_{i=1}^n (x_i - \mu)^2}{N}$$

让我们首先用之前考虑的成绩列表来说明。注意Python中总体与样本标准差计算的区别。

```python
import numpy as np; import pandas as pd
x = np.array([69,64,63,73,74,64,66,70,70,68,67])

# this part of the code is FYI ############################
xbar = np.mean(x)
d = x - xbar;
d2 = d**2    # d^2
```

## 数值数据

```python
stdframe = pd.DataFrame({'x':x,'xbar':np.repeat(xbar,len(x)),'d':d,'d2':d2})
print(stdframe,'\n')
print('sum of deviations =', np.sum(d), '\n')
################################################################################

s = np.std(x,ddof=1);    # sample standard deviation requires ddof=1!!
sig = np.std(x);         # population standard deviation (default)
print('s, sig = ', s, sig)
```

x  xbar    d    d2
0  69  68.0  1.0   1.0
1  64  68.0 -4.0  16.0
2  63  68.0 -5.0  25.0
3  73  68.0  5.0  25.0
4  74  68.0  6.0  36.0
5  64  68.0 -4.0  16.0
6  66  68.0 -2.0   4.0
7  70  68.0  2.0   4.0
8  70  68.0  2.0   4.0
9  68  68.0  0.0   0.0
10  67  68.0 -1.0   1.0

sum of deviations = 0.0

s, sig =  3.63318042491699 3.4641016151377544

现在将其应用于数据文件列：

```python
import pandas as pd;   import numpy as np
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file

s = np.std(mydata['cesd'],ddof=1)   # data column is referenced as ['cesd']
print('s = {:.4f} '.format(s))
```

s = 12.5145

标准差的含义是根据给定的数据分布定义的。我们在后面的章节中推导出，对于**钟形正态分布**，大约68%的观测值在均值的1个标准差范围内，95%在2个标准差范围内，99.7%在3个标准差范围内，如下图所示：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/Normal1s2s3s.JPG'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((450, 300))
```

例如，智商分数的分布往往呈钟形曲线，通常被设定为均值100，标准差15。因此：
$Mean \pm 1 \cdot sd = 100 \pm 1 \cdot 15 = (85, 115)$ 包含68%的数据。
$Mean \pm 2 \cdot sd = 100 \pm 2 \cdot 15 = (70, 130)$ 包含95%的数据。
$Mean \pm 3 \cdot sd = 100 \pm 3 \cdot 15 = (55, 145)$ 包含99.7%的数据。
这*仅适用于对称的钟形分布*；然而，概率论中一个通用的切比雪夫定理表明，落在均值$k$个标准差范围内的观测值比例至少为$1 - \frac{1}{k^2}$。因此，即使对于高度偏斜的银行账户分布，也保证至少有$1 - \frac{1}{2^2} = 1 - \frac{1}{4} = \frac{3}{4} = 75\%$的数据落在均值2个标准差范围内。

需要注意的是，均值、标准差以及其他任何汇总统计量并不能完全描述数据。查看实际的直方图仍然至关重要。例如，下图显示了三个看起来相当不同的分布，但它们都具有相同的均值0和标准差1。使用峰态，我们可以区分第一个图（双峰）和后两个图（单峰）。使用偏度，我们可以区分最后一个图（右偏）和前两个图。

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/SameMeanSd3distr.JPG'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((450, 300))
```

我们之前提到过，标准差的单位与原始观测值相同。例如，如果股票价格以美元计价，标准差也是美元。然而，如何比较以*不同单位*（例如，美元计价的股票价格与比索计价的股票价格）给出的两个数据集的变异性呢？类似地，如何比较总体价格差异很大的两只股票的变异性——例如，一只股票以数百美元交易，另一只以美分交易。

为了便于此类比较，定义了**变异系数**：

$$CV = \frac{s}{\bar{x}}100\%$$

样本标准差和均值具有相同的单位，因此一旦相除，就得到一个无量纲的数字，该数字随观测值的量级而缩放。对于较高的CV值，标准差占均值的百分比很大，数据波动性非常大；而较低的CV值，例如低于10%，则表明波动性较小。考虑以下两家公司A和B的股票价格数据：

```python
import numpy as np
StockA = np.array([1.23,1.50,2.27,0.54,2.40,3.10,5.18])
StockB = np.array([171,169,182,159,164,175,180,173,176,177])

Abar = np.mean(StockA);  sa = np.std(StockA,ddof=1); CVa = sa/Abar*100;
print('Company A: ')
print('Mean = {:.3f}, standard deviation = {:.3f}, CV = {:.3f}'
      .format(Abar,sa,CVa))

Bbar = np.mean(StockB);  sb = np.std(StockB,ddof=1);  CVb = sb/Bbar*100;
print('Company B: ')
print('Mean = {:.3f}, standard deviation = {:.3f}, CV = {:.3f}'
      .format(Bbar,sb,CVb))
```

Company A:
Mean = 2.317, standard deviation = 1.518, CV = 65.511
Company B:
Mean = 172.600, standard deviation = 7.106, CV = 4.117

因此，股票B的波动性要小得多。

## 2.1.4 中位数、四分位数和箱线图

**中位数**是**有序**数据的中间值。没有排序，这个定义就没有意义，因此第一步是将数据重新排列成有序数组。然后，中位数是这样一个值：一半的观测值大于它，一半小于它。它也是第50百分位数（50%低于它，50%高于它）。如果样本量$n$是奇数，中位数就是有序数组中间的那个观测值。如果$n$是偶数，中位数就是两个中间观测值的平均值。在下面的代码中，我们演示了如何计算小数据集的中位数。请注意，`np.sort()`命令只是为了方便我们查看排序后的列表，`np.median()`命令会自行排序。

```python
import numpy as np
x = np.array([3, 99, 100, 5, 20, 2, 0])
n = len(x); print('number of data points = ',n)
print('sorted array: ', np.sort(x))
xmed = np.median(x);
print('xmed = ', xmed)

x = np.array([3, 99, 5, 20, 2, 0])
n = len(x); print('number of data points = ',n)
print('sorted array: ', np.sort(x))
xmed = np.median(x);
print('xmed = ', xmed)
```

number of data points = 7
sorted array: [ 0 2 3 5 20 99 100]
xmed = 5.0
number of data points = 6
sorted array: [ 0 2 3 5 20 99]
xmed = 4.0

中位数最重要的性质是，与均值不同，它**受极端值（异常值）的影响较小**。如果我们在上面的例子中将100替换为1亿，均值会发生巨大变化，但中位数仍然是5。

中位数将有序数据分成两半；反过来，四分位数又将每一半再分成两半。**第一四分位数**$Q_1$是第25百分位数（25%的数据低于此值，75%高于此值）。**第三四分位数**$Q_3$是第75百分位数（75%低于此值，25%高于此值）。**箱线图**以图形方式表示数据，如下图所示。

## 数值数据

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/BoxPlotdef.jpg'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((300, 350))
```

实际的箱体从$Q_1$延伸到$Q_3$，中位数在箱体内画成一条线。**四分位距**是箱体的长度：$IQR = Q_3 - Q_1$。它包含了中间50%的数据，因此也是一种*变异性的度量*。**上须**从$Q_3$延伸到低于$Q_3 + 1.5 \cdot IQR$的最高观测值。如果没有观测值位于或接近此值，上须可能远低于此值。高于上须的观测值被认为是**异常值**，用点或星号表示。类似地，下须从$Q_1$向下延伸到高于$Q_1 - 1.5 \cdot IQR$的最低数据点（它可能远高于此值）。低于此值的观测值也是异常值。下图比较了CPS85中工资的箱线图和HELPrct中cesd抑郁评分的箱线图。

```python
import pandas as pd; import numpy as np;
import seaborn as sns; import matplotlib.pyplot as plt;

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
HELPrct = pd.read_csv(url)
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/CPS85.csv"
CPS85 = pd.read_csv(url)
fig, axes = plt.subplots(1, 2, figsize=(10, 3), sharey=False)
sns.boxplot(data=CPS85, x="wage", ax=axes[0])
sns.boxplot(data=HELPrct, x="cesd", ax=axes[1])
```

quantile()函数可用于计算任何百分位数。
$Q_1$是第25百分位数，$Q_3$是第75百分位数。下面我们使用这些值来计算四分位距和须的位置。

```python
x = CPS85.wage  # we can refer to just one variable with dot .wage
Q1 = np.quantile(x,0.25);
Q3 = np.quantile(x,0.75);
IQR = Q3-Q1;
print('Q1, Q3, IQR, whisker lower bound, whisker upper bound = ',
      Q1, Q3, IQR, Q1-1.5*IQR, Q3+1.5*IQR)
```

Q1, Q3, IQR, lower bound, upper bound =  5.25 11.25 6.0 -3.75 20.25

工资的箱线图高度偏斜，许多观测值被识别为高于上须20.25的异常值。下须本应在$-3.75$，这低于最低工资值，因此它停止在该值。上图右侧的cesd箱线图大致对称，没有显示任何异常值。

我们之前分别考虑了均值、中位数和四分位数，但有一种方法可以一次性获得多个变量的完整摘要：

```python
HELPct[['cesd','mcs','pcs']].describe()
```

```
        cesd        mcs        pcs
count  453.000000  453.000000  453.000000
mean    32.847682   31.676678   48.048542
std     12.514460   12.839337   10.784603
min      1.000000    6.762923   14.074291
25%     25.000000   21.675755   40.384377
50%     34.000000   28.602417   48.876808
75%     41.000000   40.941338   56.953285
max     60.000000   62.175503   74.806328
```

```python
CPS85[['wage','exper','educ']].describe()
```

## 数值数据

| | wage | exper | educ |
|---|---|---|---|
| count | 534.000000 | 534.000000 | 534.000000 |
| mean | 9.024064 | 17.822097 | 13.018727 |
| std | 5.139097 | 12.379710 | 2.615373 |
| min | 1.000000 | 0.000000 | 2.000000 |
| 25% | 5.250000 | 8.000000 | 12.000000 |
| 50% | 7.780000 | 15.000000 | 12.000000 |
| 75% | 11.250000 | 26.000000 | 15.000000 |
| max | 44.500000 | 55.000000 | 18.000000 |

工资观测值中最极端的异常值特别大，超过每小时40美元。让我们通过引入一个`.loc[]`子集来比较包含和不包含该异常值的样本统计量。

```python
CPS85new = CPS85.loc[CPS85.wage<30]  # select subset of data frame
print('Original wage summary: \n', CPS85.wage.describe())
print()
print('Updated wage summary: \n', CPS85new.wage.describe())
```

```
Original wage summary:
count    534.000000
mean       9.024064
std        5.139097
min        1.000000
25%        5.250000
50%        7.780000
75%       11.250000
max       44.500000
Name: wage, dtype: float64

Updated wage summary:
count    533.000000
mean       8.957505
std        4.908140
min        1.000000
25%        5.250000
50%        7.780000
75%       11.250000
max       26.290000
Name: wage, dtype: float64
```

中位数和四分位数Q1与Q3（因此四分位距IQR）没有变化。它们是所谓的**稳健统计量**——极端观测值影响很小。然而，均值和标准差发生了变化（**非稳健统计量**——受极端值影响很大）。原则上，如果观测值高度偏斜（如收入），中位数和IQR是衡量中心和离散程度的更好指标；而对于更对称的数据（如智商分数和身高），均值和标准差分别是更好的指标。

下图中间的图表显示，对于对称的钟形数据，均值、中位数和众数重合。右偏数据表明，极端的尾部值将均值向右拉动的程度远大于中位数（稳健）。类似地，对于左偏数据，极端的左尾值将均值向左拉动的程度远大于中位数。

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/MeanMedModeGraph.png'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((600, 250))
```

![](img/aa8582c786706f354ba20892f12a1da1_36_0.png)

## 2.2 分类数据

分类数据，无论是名义型还是有序型，只能对每个类别进行计数，不能应用均值、中位数和其他数值摘要。

### 2.2.1 表格和条形图

对分类变量应用`value_counts()`方法会产生类别计数，然后`plot.bar()`方法创建条形图。例如，考虑下图所示的物质滥用者HELPrct数据文件中`substance`变量的条形图：

```python
import pandas as pd; import numpy as np; import seaborn as sns
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url) # save as mydata file

mytable = mydata['substance'].value_counts()
print(mytable)
mytable.plot.bar()
```

```
alcohol 177
cocaine 152
heroin    124
Name: substance, dtype: int64
```

![](img/aa8582c786706f354ba20892f12a1da1_37_0.png)

它显示了每种物质的计数，酒精最高，其次是可卡因，最后是海洛因。`normalize=True`选项允许将计数转换为比例，这更具信息量。

```python
mytable = mydata['substance'].value_counts(normalize=True)
print(mytable)
mytable.plot.bar()
```

```
alcohol    0.390728
cocaine    0.335541
heroin     0.273731
Name: substance, dtype: float64
```

![](img/aa8582c786706f354ba20892f12a1da1_38_0.png)

与条形图相同的信息可以用饼图呈现；然而，人眼对高度差异的辨别能力远好于对角度和面积的辨别能力。因此，科学文献中*不*使用饼图。

### 2.2.2 列联表

本节研究两个分类变量之间的关系，从而引出**列联表**。继续上一节关于物质滥用的内容，将无家可归状态加入考虑。`pd.crosstab()`函数生成带或不带边际的列联表。`.plot.bar()`方法创建堆叠或非堆叠的条形图。

```python
import pandas as pd;  import numpy as np;
import seaborn as sns; import matplotlib.pyplot as plt;
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file

O  = pd.crosstab(mydata.homeless, mydata.substance, margins=False)
Om = pd.crosstab(mydata.homeless, mydata.substance, margins=True)
print(O, '\n')
print(Om, '\n')

fig, axes = plt.subplots(1, 2, figsize=(10, 3), sharey=False)
O.plot.bar(stacked=True,ax=axes[0])
O.plot.bar(stacked=False,ax=axes[1])
```

| substance | alcohol | cocaine | heroin |
|---|---|---|---|
| homeless | 103 | 59 | 47 |
| housed | 74 | 93 | 77 |

| substance | alcohol | cocaine | heroin | All |
|---|---|---|---|---|
| homeless | 103 | 59 | 47 | 209 |
| housed | 74 | 93 | 77 | 244 |
| All | 177 | 152 | 124 | 453 |

![](img/aa8582c786706f354ba20892f12a1da1_39_0.png)

表中的每个值代表特定变量结果组合出现的次数。例如，有59名无家可归的可卡因滥用者和74名有住所的酗酒者。边际提供了行和列的总计。例如，酗酒者总数为103+74 = 177，有住所的患者总数为74+93+77 = 244，所有患者的总计为453。我们也可以创建一个比例表。总体比例通过将每个条目除以总计获得：

```python
pd.crosstab(mydata.homeless, mydata.substance, margins=True, normalize = 'all')
```

| substance | alcohol | cocaine | heroin | All |
|---|---|---|---|---|
| homeless | 0.227373 | 0.130243 | 0.103753 | 0.461369 |
| housed | 0.163355 | 0.205298 | 0.169978 | 0.538631 |
| All | 0.390728 | 0.335541 | 0.273731 | 1.000000 |

例如，有住所的酗酒者占总体的比例为74/453 = 0.163。类似地，无家可归的可卡因滥用者的比例为59/453 = 0.13。

研究条件（行和列）比例更具信息量。行比例：

```python
pd.crosstab(mydata.homeless, mydata.substance, margins=True, normalize = 'index')
```

| substance | alcohol | cocaine | heroin |
|---|---|---|---|
| homeless | 0.492823 | 0.282297 | 0.224880 |
| housed | 0.303279 | 0.381148 | 0.315574 |
| All | 0.390728 | 0.335541 | 0.273731 |

输出提供了有住所和无家可归者的比例细分。例如，所有无家可归者中103/209 = 0.493是酗酒者，59/209 = 0.282是可卡因滥用者，等等...类似地，所有有住所者中74/244 = 0.303是酗酒者，等等...

列比例：

```python
pd.crosstab(mydata.homeless, mydata.substance, margins=True, normalize = 'columns')
```

| substance | alcohol | cocaine | heroin | All |
|---|---|---|---|---|
| homeless | 0.581921 | 0.388158 | 0.379032 | 0.461369 |
| housed | 0.418079 | 0.611842 | 0.620968 | 0.538631 |

输出提供了按物质分类的比例。例如，所有酗酒者中103/177 = 0.582是无家可归者，所有可卡因滥用者中93/152 = 0.612是有住所者。请注意，上述条件比例在各组间有所不同，这意味着存在关联。在第6章中，将推导出列联表独立性的正式卡方检验。

### 2.2.3 跨组比较数值数据

通常，考虑按一个或多个分类变量分组的数值数据至关重要。例如，我们可能想使用`groupby()`研究按性别划分的抑郁分数。

```python
import pandas as pd;  import numpy as np;
import seaborn as sns;  import matplotlib.pyplot as plt;
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)  # save as mydata file

mydata.groupby('sex')['cesd'].describe()
```

| | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| female | 107.0 | 36.887850 | 13.017642 | 3.0 | 29.0 | 38.0 | 46.5 | 60.0 |
| male | 346.0 | 31.598266 | 12.103318 | 1.0 | 24.0 | 32.5 | 40.0 | 58.0 |

## 分类数据

我们也可以按分类变量来展示箱线图、直方图等图形。

```python
sns.boxplot(data=mydata, x='sex', y='cesd')
```

```
<Axes: xlabel='sex', ylabel='cesd'>
```

![](img/aa8582c786706f354ba20892f12a1da1_41_0.png)

我们可以按多个分类变量来分解cesd数据——这里是性别和物质使用，并通过图形的色调来表示第二个分类变量：

```python
mydata.groupby(['sex', 'substance'])['cesd'].describe()
```

| sex | substance | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|---|
| female | alcohol | 36.0 | 40.277778 | 9.808484 | 21.0 | 34.25 | 40.0 | 47.25 | 58.0 |
| | cocaine | 41.0 | 32.975610 | 14.487042 | 3.0 | 23.00 | 35.0 | 42.00 | 60.0 |
| | heroin | 30.0 | 38.166667 | 13.274511 | 7.0 | 33.00 | 39.0 | 51.00 | 56.0 |
| male | alcohol | 141.0 | 32.865248 | 12.134496 | 4.0 | 24.00 | 33.0 | 41.00 | 58.0 |
| | cocaine | 111.0 | 28.108108 | 12.791582 | 1.0 | 18.00 | 29.0 | 37.50 | 55.0 |
| | heroin | 94.0 | 33.819149 | 10.309159 | 4.0 | 27.00 | 34.5 | 40.75 | 55.0 |

```python
plt.figure(figsize=(10, 3))
sns.boxplot(data=mydata, x='sex', y='cesd', hue='substance')
```

```
<Axes: xlabel='sex', ylabel='cesd'>
```

![](img/aa8582c786706f354ba20892f12a1da1_42_0.png)

另一方面，同一张图上的两个直方图会相互重叠，更难区分。将它们分开显示可能更好，如下图所示。选项`col="sex"`会在两列中创建两个图形。

```python
sns.displot(mydata, x="cesd", hue="sex")
```

```
<seaborn.axisgrid.FacetGrid at 0x7f0a4f3b76a0>
```

![](img/aa8582c786706f354ba20892f12a1da1_42_1.png)

```python
sns.displot(mydata, x="cesd", col="sex")
```

```
<seaborn.axisgrid.FacetGrid at 0x7f0a1793b520>
```

![](img/aa8582c786706f354ba20892f12a1da1_43_0.png)

为男性和女性分别绘制两个独立直方图的图形更可取。或者，我们可以生成密度图，它是直方图的平滑版本，如下图所示：

```python
sns.kdeplot(data=mydata, x="cesd", hue="sex", cut=0, fill=True,
            common_norm=False, alpha=0.2)
# alpha提供透明度
```

```
<Axes: xlabel='cesd', ylabel='Density'>
```

![](img/aa8582c786706f354ba20892f12a1da1_43_1.png)

在这种情况下，重叠问题就不那么严重了。

![](img/aa8582c786706f354ba20892f12a1da1_44_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 3 概率

正如本书路线图中所述，必须发展概率概念才能理解推断统计学。概率是一门至关重要的学科，在医学、生物学、遗传学、工程学、商业、经济学等领域有着广泛的应用。本章介绍基本概念以及概率模拟和贝叶斯定理应用等额外技术。

### 3.1 概率的基本概念

**概率**研究的是**随机过程**，这些过程产生的结果无法提前预测。这类过程最简单的例子是抛硬币或掷骰子，但随机过程适用于更复杂的情况，如股票市场波动、基因突变等。

让我们从**样本空间**开始讨论概率，样本空间是实验所有可能结果的集合。样本空间的任何子集都是一个**事件**。简单事件由样本空间中的一个元素组成。例如，抛两枚硬币的样本空间是 $S = \{HH, HT, TH, TT\}$。上述任何结果都是一个简单事件。一个更一般的事件可能是，比如，抛出一个正面和一个反面 $A = \{HT, TH\}$。对于等可能的结果，概率可以简单地定义为感兴趣事件中的结果数量与样本空间中简单事件总数的比值。那么，一个正面和一个反面的概率是 $P(A) = 2/4 = 1/2$。

更一般地，我们使用频率学派的方法，其中结果的概率是如果该过程被观察*无限次*时该结果发生的比例。让我们考虑一个模拟，大量但当然是有限次数地重复抛掷一枚公平硬币。令 $\hat{p}_n$ 为前 $n$ 次抛掷中正面的比例。下图显示了两次公平硬币抛掷的序列。最初，它们非常不同，但随着抛掷次数的增加，$\hat{p}_n$ 最终收敛到理论概率 $p = 1/2$。请注意，仅仅几次抛掷甚至10或20次后，比例仍然波动很大，只有在成千上万次抛掷的长期运行中，$\hat{p}_n$ 才会稳定在真实的理论概率附近。一个常见的误解是，如果你抛一枚公平硬币10或20次，正面的比例应该接近一半，但这只有在长期（大数）中才能实现。出于同样的原因，如果赌场桌面上“红色”连续出现几次，那么“黑色”出现的可能性*并不会*更大，它们只在长期中趋于平衡！

```python
import matplotlib.pyplot as plt
import numpy as np

def coinFlip(size):
    flips = np.random.randint(0, 2, size=size)
    return flips.mean()
coinFlip = np.frompyfunc(coinFlip, 1, 1)

x = np.arange(1, 10000, 1)
y1 = coinFlip(x)
y2 = coinFlip(x)
fig, ax = plt.subplots()
ax.plot(x, y1); ax.plot(x, y2);
ax.set_xscale('log')
```

![](img/aa8582c786706f354ba20892f12a1da1_46_0.png)

### 3.2 加法法则

如果事件没有共同元素，则它们是**不相交（互斥）**的。维恩图有助于理解不相交与非不相交事件（集合），如下图所示：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/VennDiagram1.JPG'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((400, 300))
```

![](img/aa8582c786706f354ba20892f12a1da1_47_0.png)

例如，掷出骰子的奇数（{1,3,5}）与掷出偶数（{2,4,6}）是不相交的。然而，掷出小于3的数（{1,2}）和掷出偶数（{2,4,6}）不是不相交的，因为它们共享{2}（交集是{2}）。

给定两个**不相交**事件 $A_1$ 和 $A_2$，其中一个发生**或**另一个发生的概率由**加法法则**给出：

$$P(A_1 \text{ 或 } A_2) = P(A_1) + P(A_2)$$

例如，从一副标准扑克牌中抽到一张皇后或一张国王的概率是：

$$P(Q \text{ 或 } K) = P(Q) + P(K) = \frac{4}{52} + \frac{4}{52} = \frac{8}{52} \approx 0.154$$

现在考虑一个非不相交的情况。例如，设事件 $K$ 是从一副洗好的牌中随机选择一张国王（$P(K) = \frac{4}{52}$），事件 $R$ 是从一副牌中随机选择一张红色牌（$P(R) = \frac{26}{52}$）。$K$ 和 $R$ 不是不相交的（红桃K和方块K在交集中）。如果简单地将概率相加，红桃K和方块K被重复计算了 $P(K \text{ 且 } R) = \frac{2}{52}$，所以应该减去它：

$$P(K \text{ 或 } R) = P(K) + P(R) - P(K \text{ 且 } R) = \frac{4}{52} + \frac{26}{52} - \frac{2}{52} = \frac{28}{52} = \frac{7}{13}$$

因此，我们得到**一般加法法则**：
给定两个事件 $A_1$ 和 $A_2$（无论是否不相交）：

$$P(A_1 \text{ 或 } A_2) = P(A_1) + P(A_2) - P(A_1 \text{ 且 } A_2) \quad (3.2)$$

在它们不相交的情况下，$P(A_1 \text{ 且 } A_2) = 0$，我们得到简单的加法法则。

这里是另一个与大学生相关的例子。假设10%的学生主修会计（A），15%主修商业（B），3%是双学位（同时主修A和B）。随机选择的学生是会计或商业专业学生的概率是多少？由于双学位的存在，这些事件显然不是互斥的，所以

$$P(A \text{ 或 } B) = P(A) + P(B) - P(A \text{ 且 } B) = .10 + .15 - .03 = .22$$

### 3.3 简单有限概率分布

对于由固定数量结果组成的简单有限样本空间的情况，概率分布只是所有可能结果及其相关概率的表格。例如，对于一枚公平硬币，它就是：

| x | 正面 (H) | 反面 (T) |
|---|---|---|
| p | 0.5 | 0.5 |

硬币不一定是公平的，所以一个同样有效的概率分布可能是：

## 简单有限概率分布

| x | 正面 (H) | 反面 (T) |
|---|---|---|
| p | 0.6 | 0.4 |

类似地，一个公平骰子的分布如下：

| x | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| p | 1/6 | 1/6 | 1/6 | 1/6 | 1/6 | 1/6 |

公平的骰子和硬币是**均匀**分布的例子，其中所有结果的可能性相等；不公平的硬币则不是。

掷两个公平骰子时，结果之和提供了一个非常有趣的非均匀分布的例子。可能的和如下所示：

| . | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| 6 | 7 | 8 | 9 | 10 | 11 | 12 |

概率是通过计算在所有可能的 6 · 6 = 36 种等可能组合中，得到特定和的方式数量来获得的：

```
import numpy as np; import pandas as pd
x = np.arange(start=2,stop=13,step=1);
p = np.array([1,2,3,4,5,6,5,4,3,2,1])/36;
df = pd.DataFrame({'x':x, 'p':p}); print(df)
df.index = ["2","3","4","5","6","7","8","9","10","11","12"]
df['p'].plot(kind='bar')
```

```
x p
0 2 0.027778
1 3 0.055556
2 4 0.083333
3 5 0.111111
4 6 0.138889
5 7 0.166667
6 8 0.138889
7 9 0.111111
8 10 0.083333
9 11 0.055556
10 12 0.027778
```

一个有效的概率分布必须满足以下三个性质：
1. 所有有限结果必须是互斥的。
2. 所有概率都在 0 和 1 之间。
3. 概率之和为 1。

另一个有趣的有限离散分布是*本福特定律*：许多真实数据集中首位（第一个数字）的分布不是均匀的，而是严重向右偏斜。如下图所示，“1”作为首位有效数字出现的概率约为 30%，“2”为 17.6%，“9”则少于 5%。金融数据相当好地遵循这一定律，因此美国国税局会将不符合此定律的纳税申报表标记为可能的欺诈。

```
import numpy as np; import pandas as pd
x = np.arange(start=1,stop=10,step=1);
p = np.log(1+1/x)/np.log(10)
df = pd.DataFrame({'x':x, 'p':p})
df.index = ["1","2","3","4","5","6","7","8","9"]
print(df)
df['p'].plot(kind='bar')
```

| | x | p |
|---|---|---|
| 1 | 1 | 0.301030 |
| 2 | 2 | 0.176091 |
| 3 | 3 | 0.124939 |
| 4 | 4 | 0.096910 |
| 5 | 5 | 0.079181 |
| 6 | 6 | 0.066947 |
| 7 | 7 | 0.057992 |
| 8 | 8 | 0.051153 |
| 9 | 9 | 0.045757 |

## 3.4 事件的补集

事件 $A$ 的**补集**（记为 $A^c$）由样本空间中所有不在 $A$ 中的结果组成。例如，设事件 $A$ 为掷出 1 到 4 中的任何一个 $A = (1, 2, 3, 4)$，则 $A^c = (5, 6)$。注意 $P(A) = \frac{4}{6}$ 且 $P(A^c) = \frac{2}{6}$，它们的和为 1。根据上述定义，$A$ 和 $A^c$ 覆盖了整个样本空间并且显然互斥，因此：

$1 = P(S) = P(A \text{ or } A^c) = P(A) + P(A^c) \implies P(A) = 1 - P(A^c)$

这个简单的代数公式对于许多复杂的概率问题非常有用。通常很难或不可能直接找到事件的概率，但可以找到其补集的概率，然后用 1 减去它来回答原始问题。

例如，对于掷两个骰子，和小于等于 9 的概率是多少？可以直接计数，但使用补集规则更高效：

$$P(sum \leq 9) = 1 - P(sum \geq 10) = 1 - \frac{6}{36} = \frac{30}{36} = \frac{5}{6}$$

补集规则在后续章节中还有更多应用，但首先需要讨论独立性。

## 3.5 独立性

如果一个事件的发生不影响另一个事件的发生，则随机过程或事件是**独立的**。有时这很明显——一次骰子投掷不影响另一次，一次硬币抛掷不影响另一次。其他时候则需要研究；例如，研究表明眼睛颜色与性别是独立的，但起初这并不明显。另一方面，保险公司众所周知，年龄和事故率不是独立的。更年轻、经验更少、更鲁莽的司机发生事故的频率更高，因此被收取更高的保险费。股票价格逐日之间不是独立的，但这种依赖性的本质仍然是个谜。

**独立事件（过程）的乘法规则**指出，两个事件 $A$ 和 $B$ 同时发生的概率是每个事件单独发生概率的乘积：

$$P(A \text{ and } B) = P(A) \cdot P(B) \quad (3.3)$$

例如，大约 27% 的美国人口有蓝眼睛。假设随机独立地选择两个人。两人都有蓝眼睛的概率是：

$$P(B \text{ and } B) = P(B) \cdot P(B) = 0.27 \cdot 0.27 = 0.0729$$

随机选择的两人中至少有一人有蓝眼睛的概率最好使用补集规则来计算：

$$P(\text{at least one blue eyes}) = 1 - P(\text{none}) = 1 - P(\text{both not blue}) =$$
$$= 1 - 0.73 \cdot 0.73 = 0.4671$$

在只有两个人的情况下，至少有一人有蓝眼睛的概率本可以直接计算，因为总共只有四种可能 {BB,BN,NB,NN}，其中三种至少有一人有蓝眼睛（尽管你仍然需要计算三个乘积并将它们相加）。如果我们有三个人，总共有 $2^3 = 8$ 种可能 {BBB,BBN,BNB,BNN,NBB,NBN,NNB,NNN}，其中有七种组合至少有一人有蓝眼睛。使用补集计算要容易得多。

$P(at\ least\ one\ blue\ eyes) = 1 - P(none) = 1 - P(NNN) = 1 - 0.73^3 = 0.61098$

最后，对于更多的人，例如 10 人，使用补集是唯一的选择：

$P(at\ least\ one\ blue\ eyes) = 1 - P(none) = 1 - 0.73^{10} = 0.9570$

我们将在下一章学习二项分布时回到这类问题。

独立性也可以用于经典的冗余闹钟问题。假设一个学生有一场非常重要的考试，并设置了两个*独立的*闹钟。每个闹钟正常工作的概率是 0.99（不工作的概率为 $1 - 0.99 = 0.01$）。那么

$P(at\ least\ one\ works) = 1 - P(both\ fail) = 1 - 0.01 \cdot 0.01 = 0.9999$

因此，至少有一个闹钟工作并让学生醒来的可能性要高得多。

注意，乘法规则通常被用作独立性的定义，因此可以用来确定独立性。例如，考虑从一副洗好的牌中随机抽取两张牌。它们是“红桃K”的概率是

$P(Red\ and\ Kings) = \frac{2}{52}$

同时考虑

$P(Red) \cdot P(Kings) = \frac{26}{52} \cdot \frac{4}{52} = \frac{104}{52 \cdot 52} = \frac{2}{52}$

这些概率相同，因此随机抽取红牌和抽取K是独立的，这起初并不明显。

还请注意，我们不应混淆独立事件和互斥事件。将上述与我们之前计算的抽到一张K**或**一张红牌（*加法规则*）的概率进行比较：

$P(K\ or\ R) = P(K) + P(R) - P(K\ and\ R) = \frac{4}{52} + \frac{26}{52} - \frac{2}{52} = \frac{28}{52} = \frac{7}{13}$

概率 $P(K\ and\ R) = \frac{2}{52} \neq 0$，所以这些事件不是互斥的，但它们是独立的。一个常见的误解是互斥性（互斥事件）和独立性是相同的。相反，对于任何非平凡的互斥事件 $A$ 和 $B$，独立性甚至不可能成立。

$P(A \text{ and } B) = 0 \neq P(A) \cdot P(B)$

因为 $P(A)$ 和 $P(B)$ 不为 0。

## 生日问题

这是概率论中的一个经典问题，说明了补集和独立性的概念。假设从普通人群中随机选择 $k$ 个人。这 $k$ 人中至少有两人生日相同的概率是多少？

“至少两人”给出了太多的可能性，但补集（没有人生日相同）更容易追踪。

$P(\text{at least two same bday}) = 1 - P(\text{none}) = 1 - \frac{365}{365} \frac{364}{365} \frac{363}{365} \dots \frac{365 - k + 1}{365}$

为了计算一般的 $k$，我们需要一个程序来迭代地将第一个人“选择”一天的概率乘以第二个人独立地“选择”与第一个人不同的一天的概率，等等。迭代计算是必要的，因为计算 365 的幂很快就会超过计算机能存储的最大数字。

```
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt
kmax = 40;
kv = np.arange(0,kmax+1)
pv = np.repeat(1.0,kmax+1)
for j in range(2, kmax+1):
    pv[j] = pv[j-1]*(365-j+1)/365

pv = 1 - pv  # complement
df = pd.DataFrame({'class_size':kv, 'probability': pv});
# print(df)
plt.plot(kv,pv)
plt.axhline(y = 0.5, color = 'r', linestyle = '-')
```

上图显示，这些概率远超我们的直觉判断。对于23人的班级，概率已超过50%，而到40人时，概率几乎达到90%。

## 3.6 条件概率

有时，我们已知某个事件已经发生，这可能会影响我们试图计算的概率——即**条件概率**。例如，考虑掷一个公平骰子，事件为掷出3或更小：A = {1,2,3}。样本空间为{1,2...6}，所有结果等可能，因此 $P(A) = \frac{3}{6} = \frac{1}{2}$。但假设有人观察了掷骰过程并告诉你，不是具体结果，而是出现了奇数。将其记为事件 B = {1, 3, 5}。这将样本空间缩小为更小的*条件样本空间* B = {1,3,5}，仍然等可能。因此，更新后的**条件概率** $P(A|B) = \frac{2}{3}$。

注意

$$P(A|B) = \frac{2}{3} = \frac{\frac{2}{6}}{\frac{3}{6}} = \frac{P(A \text{ and } B)}{P(B)}$$

公式

$$P(A|B) = \frac{P(A \text{ and } B)}{P(B)} \quad (3.4)$$

实际上被用作**条件概率的定义**。

一个更实际的例子是，汽车保险公司会考虑一个人的驾驶历史信息（基于过去的历史条件）来评估事故概率。

条件概率也涉及有放回和无放回抽样的计算。如果一个人/物品不能被重复选取，则是**无放回**抽样。相反，如果一个人或物品被放回，则是**有放回**抽样。

例如，先抽到A再抽到Q的概率与抽到两张A的概率分别是多少？

首先，无放回抽样：

$$P(\text{先A后Q}) = \frac{4}{52} \cdot \frac{4}{51}$$
$$P(\text{先A后A}) = \frac{4}{52} \cdot \frac{3}{51}$$

其次，有放回抽样：

$$P(\text{先A后Q}) = \frac{4}{52} \cdot \frac{4}{52} = \left(\frac{4}{52}\right)^2$$
$$P(\text{先A后A}) = \frac{4}{52} \cdot \frac{4}{52} = \left(\frac{4}{52}\right)^2$$

注意，在无放回抽样中，第二个概率是条件概率，而在有放回抽样中，所有概率都是独立的，实际上相同。

## 3.7 列联表概率

条件概率在列联表的背景下非常有用。

**示例**

考虑一项关于社会阶层和两个品牌A、B购买习惯的市场研究。下面显示带边际数据的数据框的代码有点技术性。

| | 低层 | 中层 | 高层 | 合计 |
|---|---|---|---|---|
| 品牌A | 2 | 22 | 21 | 45 |
| 品牌B | 24 | 28 | 3 | 55 |
| 合计 | 26 | 50 | 24 | 100 |

```python
import pandas as pd; import numpy as np;
df = pd.DataFrame({})

nr = 2; nc = 3;
0 = pd.DataFrame({'Lower':[2,24], 'Middle':[22,28], 'Upper':[21,3]},
                 index= ['Brand A','Brand B'])
print(0)
0m = pd.DataFrame.copy(0)   # creating data frame with margins
0m['Sum'] = 0.sum(axis=1);
c = 0.sum(axis=0);
0m.loc[len(0m.index)] = c.tolist() + [0.sum().sum()]
print(0m)
```

我们在前一章已经遇到过基于数据的列联表。这里，我们直接给出了每个列联对中的计数。在这个例子中，比如说，低层有2人坚持购买更贵的品牌A，中层有28人接受不那么花哨的品牌B。行和列的总计已给出。偏好品牌A的总人数为2 + 22 + 21 = 45，无论社会阶层如何，中层总人数为22 + 28 = 50。总人数为100。每个条目除以总人数得到总体概率。例如：

$$P(\text{品牌B且低层}) = \frac{24}{100} = 0.24$$

$$P(\text{品牌A且中层}) = \frac{22}{100} = 0.22$$

上述概率是用**和**连接事件的**联合概率**。另一方面，**边际概率**是每个变量单独的行和列总计概率：

$$P(\text{品牌B}) = \frac{55}{100} = 0.55$$

$$P(\text{低层}) = \frac{26}{100} = 0.26$$

然而，**行和列（条件）概率**信息量更大。
首先，行概率：

$$P(\text{低层} \mid \text{品牌A}) = \frac{2}{45} = 0.0444$$

$$P(\text{中层} \mid \text{品牌A}) = \frac{22}{45} = 0.489$$

列概率：

$$P(\text{品牌A} \mid \text{低层}) = \frac{2}{26} = 0.0769$$

$$P(\text{品牌A} \mid \text{中层}) = \frac{22}{50} = 0.44$$

注意上面，交换条件顺序会产生不同的概率 $P(\text{低层} \mid \text{品牌A}) \neq P(\text{品牌A} \mid \text{低层})$。
概率比公式也可用于求任何条件概率。例如：

$$P(\text{品牌B} \mid \text{高层}) = \frac{3}{24} = \frac{\frac{3}{100}}{\frac{24}{100}} = \frac{P(\text{品牌B且高层})}{P(\text{高层})} = 0.125$$

答案相同，但更费力。然而，当未给出完整列联表时，这是必需的。
列联表的主要问题是行和列变量是否相互依赖。让我们比较条件概率和边际概率：

$$P(\text{品牌A} \mid \text{低层}) = \frac{2}{26} = 0.077$$

$$P(\text{品牌A} \mid \text{中层}) = \frac{22}{50} = 0.44$$

$$P(\text{品牌A} \mid \text{高层}) = \frac{21}{24} = 0.875$$

$P(\text{品牌A}) = \frac{45}{100} = 0.45$

这些概率差异很大，因此行变量（品牌）依赖于列变量（社会阶层）。如果它们接近但不完全相同呢？第6章的卡方检验将回答多接近才算足够接近以实现独立。

我们还可以检查联合概率是否是边际概率的乘积：

$P(\text{品牌A且低层}) ? =? P(\text{品牌A}) \cdot P(\text{低层})$

$\frac{2}{100} ? =? \frac{45}{100} \cdot \frac{26}{100} \implies$

$0.02 ? =? 0.45 \cdot 0.26 = 0.117$

不，不是，这从另一个角度证明了依赖性。

最后，让我们说明列联表的加法法则。

$P(\text{品牌A或高层}) = P(\text{品牌A}) + P(\text{高层}) - P(\text{品牌A且高层}) =$

$\frac{45}{100} + \frac{24}{100} - \frac{21}{100} = \frac{48}{100}$

## 示例

现在让我们考虑一个关于性别使用多芬香皂的2x2列联表的类似问题。这种表格非常常见，将条目称为 $a, b, c, d$，我们可以建立表格并用比率回答任何概率问题，如下方的Python代码所示：

| | 男性 | 女性 | 合计 |
|---|---|---|---|
| 使用多芬 | a=80 | b=120 | a+b=200 |
| 不使用多芬 | c=320 | d=480 | c+d=800 |
| 合计 | a+c=400 | b+d=600 | a+b+c+d=1000 |

```python
# Contingency table for Dove Soap
import pandas as pd; import numpy as np;
a = 80;    b = 120;
c = 320;   d = 480;
Om = np.matrix( [[a ,b ,a+b],
                [ c ,d ,c+d],
                [ a+c,b+d,a+b+c+d ]]);
Om = pd.DataFrame(Om,columns=['Male','Female','Sum'],
                  index=['DoveYes','DoveNo','Sum']);    Om
```

| | 男性 | 女性 | 合计 |
|---|---|---|---|
| 使用多芬 | 80 | 120 | 200 |
| 不使用多芬 | 320 | 480 | 800 |
| 合计 | 400 | 600 | 1000 |

```python
JointMarginal = Om.div(a+b+c+d); JointMarginal
```

| | 男性 | 女性 | 合计 |
|---|---|---|---|
| 使用多芬 | 0.08 | 0.12 | 0.2 |
| 不使用多芬 | 0.32 | 0.48 | 0.8 |
| 合计 | 0.40 | 0.60 | 1.0 |

```python
print('P(Male | DoveYes) = a/(a+b): ', a/(a+b))
print('P(Female | DoveNo) = d/(c+d): ', d/(c+d))
print('P(DoveYes | Male) = a/(a+c): ', a/(a+c))
print('P(DoveNo | Female) = d/(b+d): ', d/(b+d))

print('\nDependence check')
print('Two conditional probabilities and the marginal:')
print('P(DoveYes | Male) = a/(a+c): ', a/(a+c))
print('P(DoveYes | Female) = b/(b+d): ', b/(b+d))
print('P(DoveYes) = (a+b)/(a+b+c+d): ', (a+b)/(a+b+c+d))

print('\nJoin probability vs. product of marginal ones')
print('P(DoveYes and Male) = a/(a+b+c+d): ', a/(a+b+c+d))
print('P(DoveYes)=(a+b)/(a+b+c+d): ', (a+b)/(a+b+c+d))
print('P(Male)=(a+c)/(a+b+c+d): ', (a+c)/(a+b+c+d))
print('P(DoveYes) * P(Male) = (a+b)/(a+b+c+d)*(a+c)/(a+b+c+d): ',
      (a+b)/(a+b+c+d)*(a+c)/(a+b+c+d))
```

P(Male | DoveYes) = a/(a+b): 0.4
P(Female | DoveNo) = d/(c+d): 0.6
P(DoveYes | Male) = a/(a+c): 0.2
P(DoveNo | Female) = d/(b+d): 0.8

Dependence check
Two conditional probabilities and the marginal:
P(DoveYes | Male) = a/(a+c): 0.2
P(DoveYes | Female) = b/(b+d): 0.2
P(DoveYes) = (a+b)/(a+b+c+d): 0.2

Join probability vs. product of marginal ones
P(DoveYes and Male) = a/(a+b+c+d): 0.08
P(DoveYes)=(a+b)/(a+b+c+d): 0.2
P(Male)=(a+c)/(a+b+c+d): 0.4
P(DoveYes) * P(Male) = (a+b)/(a+b+c+d)*(a+c)/(a+b+c+d): 0.08

依赖性检查表明，性别和多芬香皂使用是相互独立的。
我们也可以说明加法法则。例如：

$P(\text{使用多芬或男性}) = P(\text{使用多芬}) + P(\text{男性}) - P(\text{使用多芬且男性})$

## 列联表概率

P(鸽子为是 或 男性) = (a+b)/(a+b+c+d) + (a+c)/(a+b+c+d) - a/(a+b+c+d) : 0.2 + 0.4 - 0.08 = 0.52

## 示例

在下一个问题中，我们考虑一个类似的二乘二列联表，用于评估一种新的扫描技术检测肌肉撕裂的效果，并与“金标准”（可以是标准扫描或手术）进行比较。此外，我们引入这类问题的标准术语。

| | 有撕裂 | 无撕裂 | 合计 |
|---|---|---|---|
| 检测阳性 | a=47 (真阳性) | b=5 (假阳性) | a+b=52 (总阳性) |
| 检测阴性 | c=2 (假阴性) | d=46 (真阴性) | c+d=48 (总阴性) |
| 合计 | a+c=49 (总患病) | b+d=51 (总未患病) | a+b+c+d=100 (总计) |

金标准（“真实情况”）在列中，新检测结果在行中，尽管顺序无关紧要——只需保持一致即可。表格展示了标准术语。患有该疾病且检测呈阳性的患者称为**真阳性**，检测呈阴性的患者称为**假阴性**。未患该疾病但检测呈阳性的患者称为**假阳性**，检测呈阴性的患者称为**真阴性**。行合计分别给出了阳性和阴性检测的总数，而列合计给出了患病和未患病患者的总数。右下角还有总计。首先，下面的代码设置了列联表，并通过将每个条目除以总计100来计算总体概率：

```python
import pandas as pd; import numpy as np; import matplotlib.pyplot as plt
a = 47; # true positive
b = 5; # false positive
c = 2; # false negative
d = 46; # true negative
Om = np.matrix( [[a ,b ,a+b],
                 [ c ,d ,c+d],
                 [ a+c,b+d,a+b+c+d ]]);
Om = pd.DataFrame(Om,columns=['Had Tear','No Tear','Sum'],
                   index=['Test Positive','Test Negative','Sum']); Om
```

| | 有撕裂 | 无撕裂 | 合计 |
|---|---|---|---|
| 检测阳性 | 47 | 5 | 52 |
| 检测阴性 | 2 | 46 | 48 |
| 合计 | 49 | 51 | 100 |

```python
JointMarginal = Om.div(a+b+c+d); JointMarginal
```

| | 有撕裂 | 无撕裂 | 合计 |
|---|---|---|---|
| 检测阳性 | 0.47 | 0.05 | 0.52 |
| 检测阴性 | 0.02 | 0.46 | 0.48 |
| 合计 | 0.49 | 0.51 | 1.00 |

这给出了以下*联合*概率：

$P(有撕裂且检测阳性) = \frac{47}{100} = 0.47$

$P(有撕裂且检测阴性) = \frac{2}{100} = 0.02$

$P(无撕裂且检测阳性) = \frac{5}{100} = 0.05$

$P(无撕裂且检测阴性) = \frac{46}{100} = 0.46$

*边缘*概率：

$P(有撕裂) = \frac{49}{100} = 0.49$

$P(无撕裂) = \frac{51}{100} = 0.51$

$P(检测阳性) = \frac{52}{100} = 0.52$

$P(检测阴性) = \frac{48}{100} = 0.48$

接下来，我们使用新的检测术语设置行概率。
首先，**阳性预测值**是检测呈阳性的人确实患病的概率 $P(有撕裂|检测阳性)$。

```python
print('\nPos Predict Value = a/(a+b) = ',a,'/',a+b,' = ', a/(a+b))
```

Pos Predict Value = a/(a+b) = 47 / 52 = 0.9038461538461539

## 列联表概率

接近100%的高阳性预测值对于一个有用的检测很重要。接近50/50的值表示检测无用（无信息量）。类似地，**阴性预测值**是检测呈阴性的人确实未患病的概率 $P(无撕裂|检测阴性)$。

```python
print('Neg Predict Value = d/(c+d) = ',d,'/',c+d,' = ', d/(c+d))
```

Neg Predict Value = d/(c+d) = 46 / 48 = 0.9583333333333334

现在考虑列比例。**灵敏度**（真阳性率）是患病的人检测呈阳性的概率 $P(检测阳性|有撕裂)$。

```python
print('Sensitivity = a/(a+c) = ',a,'/',a+c,' = ', a/(a+c))
```

Sensitivity = a/(a+c) = 47 / 49 = 0.9591836734693877

**特异度**（真阴性率）是未患病的人检测呈阴性的概率 $P(检测阴性|无撕裂)$。

```python
print('Specificity = d/(b+d) = ',d,'/',b+d,' = ',d/(b+d))
```

Specificity = d/(b+d) = 46 / 51 = 0.9019607843137255

最后，检测的总体准确度定义为正确结果的比例：

```python
print('P(Correct Test) = (a+d)/(a+b+c+d) = (',a,'+',d,')/',a+b+c+d,' =\n',(a+d)/(a+b+c+d))
```

P(Correct Test) = (a+d)/(a+b+c+d) = ( 47 + 46 )/ 100 = 0.93

我们可以将上述所有Python步骤总结为一个函数。

```python
def ProbabilityTable22(a,b,c,d,rnames,cnames):
    import pandas as pd; import numpy as np;

    Om = np.matrix( [[a ,b ,a+b],
                     [ c ,d ,c+d],
                     [ a+c,b+d,a+b+c+d ]]);
    Om = pd.DataFrame(Om,columns=[cnames[0],cnames[1],'Sum'],
                       index  =[rnames[0],rnames[1],'Sum']);
    print(Om, '\n')
    JointMarginal = round(Om.div(a+b+c+d),4);
    print('Joint and Marginal Probabilities: \n\n',JointMarginal)

    print('\nPos Predict Value = P({:s}|{:s}) = a/(a+b) = {:d}/{:d} = {:.4f}'
          .format(cnames[0],rnames[0],a,a+b,a/(a+b)))
    print('\nNeg Predict Value = P({:s}|{:s}) = d/(c+d) = {:d}/{:d} = {:.4f}'
          .format(cnames[1],rnames[1],d,c+d,d/(c+d)))
    print('\nSensitivity = P({:s}|{:s}) = a/(a+c) = {:d}/{:d} = {:.4f}'
          .format(rnames[0],cnames[0],a,a+c,a/(a+c)))
    print('\nSpecificity = P({:s}|{:s}) = d/(b+d) = {:d}/{:d} = {:.4f}'
          .format(rnames[1],cnames[1],d,b+d,d/(b+d)))
    print('\nP(Correct Test) = (a+d)/(a+b+c+d) = {:d}/{:d} = {:.4f}'
          .format(a+d,a+b+c+d,(a+d)/(a+b+c+d)))

ProbabilityTable22(a=47,b=5,c=2,d=46,rnames=['Test Positive','Test Negative'],
                   cnames=['Had Tear','No Tear'])
```

| | 有撕裂 | 无撕裂 | 合计 |
|---|---|---|---|
| 检测阳性 | 47 | 5 | 52 |
| 检测阴性 | 2 | 46 | 48 |
| 合计 | 49 | 51 | 100 |

联合和边缘概率：

| | 有撕裂 | 无撕裂 | 合计 |
|---|---|---|---|
| 检测阳性 | 0.47 | 0.05 | 0.52 |
| 检测阴性 | 0.02 | 0.46 | 0.48 |
| 合计 | 0.49 | 0.51 | 1.00 |

阳性预测值 = P(有撕裂|检测阳性) = a/(a+b) = 47/52 = 0.9038

阴性预测值 = P(无撕裂|检测阴性) = d/(c+d) = 46/48 = 0.9583

灵敏度 = P(检测阳性|有撕裂) = a/(a+c) = 47/49 = 0.9592

特异度 = P(检测阴性|无撕裂) = d/(b+d) = 46/51 = 0.9020

检测准确度 = (a+d)/(a+b+c+d) = 93/100 = 0.9300

## 示例

在之前关于肌肉撕裂诊断新扫描的问题中，有和没有肌肉撕裂的患者数量大致相同。然而，有时我们检测的是罕见的疾病/感染。例如，对于下面的传染病数据，我们应用相同的函数来计算所有概率。

| | 有感染 | 无感染 | 合计 |
|---|---|---|---|
| 检测阳性 | a=90 (真阳性) | b=625 (假阳性) | a+b=715 (总阳性) |
| 检测阴性 | c=10 (假阴性) | d=2575 (真阴性) | c+d=2585 (总阴性) |
| 合计 | a+c=100 (总患病) | b+d=3200 (总未患病) | a+b+c+d=3300 (总计) |

## 列联表概率

```python
ProbabilityTable22(a=90,b=625,c=10,d=2575,rnames=['Test Positive','Test Negative'], cnames=['Has Infection','No Infection'])
```

| | 有感染 | 无感染 | 合计 |
|---|---|---|---|
| 检测阳性 | 90 | 625 | 715 |
| 检测阴性 | 10 | 2575 | 2585 |
| 合计 | 100 | 3200 | 3300 |

联合和边缘概率：

| | 有感染 | 无感染 | 合计 |
|---|---|---|---|
| 检测阳性 | 0.0273 | 0.1894 | 0.2167 |
| 检测阴性 | 0.0030 | 0.7803 | 0.7833 |
| 合计 | 0.0303 | 0.9697 | 1.0000 |

阳性预测值 = P(有感染|检测阳性) = a/(a+b) = 90/715 = 0.1259

阴性预测值 = P(无感染|检测阴性) = d/(c+d) = 2575/2585 = 0.9961

灵敏度 = P(检测阳性|有感染) = a/(a+c) = 90/100 = 0.9000

特异度 = P(检测阴性|无感染) = d/(b+d) = 2575/3200 = 0.8047

检测准确度 = (a+d)/(a+b+c+d) = 2665/3300 = 0.8076

特异度和灵敏度都相当高，但阳性预测值非常低。这并不一定使检测无效，而是因为该感染的**患病率**较低——此处人群中患病比例仅约3%。可能需要对阳性病例进行复检，或者如果可能的话，专注于患病率较高的人群亚组。

## 示例

这里是另一个实际应用。一家公司推出了一种新的测谎仪，并向警察局、联邦调查局等进行宣传。以下是该检测在100人身上运行的结果，这些人被大致平均分为说谎者和未说谎者。

```python
ProbabilityTable22(a=44,b=16,c=8,d=32,rnames=['Test Positive','Test Negative'], cnames=['Lied','Not Lied'])
```

| | 说谎 | 未说谎 | 合计 |
|---|---|---|---|
| 检测阳性 | 44 | 16 | 60 |
| 检测阴性 | 8 | 32 | 40 |
| 合计 | 52 | 48 | 100 |

联合和边缘概率：

| | 说谎 | 未说谎 | 合计 |
|---|---|---|---|
| 检测阳性 | 0.44 | 0.16 | 0.6 |
| 检测阴性 | 0.08 | 0.32 | 0.4 |
| 合计 | 0.52 | 0.48 | 1.0 |

阳性预测值 = P(说谎|检测阳性) = a/(a+b) = 44/60 = 0.7333

阴性预测值 = P(未说谎|检测阴性) = d/(c+d) = 32/40 = 0.8000

灵敏度 = P(检测阳性|说谎) = a/(a+c) = 44/52 = 0.8462

特异度 = P(检测阴性|未说谎) = d/(b+d) = 32/48 = 0.6667

P(检测正确) = (a+d)/(a+b+c+d) = 76/100 = 0.7600

总体而言，这并不十分令人印象深刻，但你必须将其与竞争方法进行比较。

## 3.8 一般乘法法则与树状图

之前给出的条件概率定义

$$P(A|B) = \frac{P(A \text{ and } B)}{P(B)}$$

可以用来简单地求解联合概率 $P(A \text{ and } B)$，从而得到**一般乘法法则**：

$$P(A \text{ and } B) = P(A|B) \cdot P(B) = P(B) \cdot P(A|B) \quad (3.5)$$

对于独立事件，条件概率与原始概率相同 $P(A|B) = P(A)$，因此我们再次得到独立事件乘法法则 $P(A \text{ and } B) = P(A) \cdot P(B)$。

虽然有些冗余，但可以用肌肉撕裂的例子来说明一般乘法法则：

| | 有撕裂 | 无撕裂 | 总计 |
|---|---|---|---|
| 检测阳性 | a=47 (真阳性) | b=5 (假阳性) | a+b=52 (总阳性) |
| 检测阴性 | c=2 (假阴性) | d=46 (真阴性) | c+d=48 (总阴性) |
| 总计 | a+c=49 (总患病) | b+d=51 (总未患病) | a+b+c+d=100 (总计) |

$P(\text{检测阳性且有撕裂}) = P(\text{有撕裂}) \cdot P(\text{检测阳性} \mid \text{有撕裂})$

$\frac{a}{a+b+c+d} = \frac{a+c}{a+b+c+d} \cdot \frac{a}{a+c}$

$\frac{47}{100} = \frac{49}{100} \cdot \frac{47}{49}$

$0.47 = 0.49 \cdot 0.959$

**树状图**有助于根据数据的条件结构来组织结果及其概率。当过程按顺序发生且每个过程都以其前驱过程为条件时，它们最为有用。让我们首先用树状图表示一个传染病的例子。首先，让我们回顾一下下面的设定。

| | 有感染 | 无感染 | 总计 |
|---|---|---|---|
| 检测阳性 | a=90 (真阳性) | b=625 (假阳性) | a+b=715 (总阳性) |
| 检测阴性 | c=10 (假阴性) | d=2575 (真阴性) | c+d=2585 (总阴性) |
| 总计 | a+c=100 (总患病) | b+d=3200 (总未患病) | a+b+c+d=3300 (总计) |

实际上，我们通常没有完整的列联表，而是知道疾病的总体发病率：

$P(\text{有感染}) = \frac{a+c}{a+b+c+d} = \frac{100}{3300} = 0.0303$

以及制造商提供的灵敏度和特异度：

$\text{灵敏度} = P(\text{检测阳性} \mid \text{有感染}) = \frac{90}{100}$

$\text{特异度} = P(\text{检测阴性} \mid \text{无感染}) = \frac{2575}{3200} = 0.8047$

仅基于上述信息，可以构建下面的概率树：

![](img/aa8582c786706f354ba20892f12a1da1_68_0.png)

树状图从一个根节点开始。下一层给出有感染或无感染的边际概率（总和为1）。下一列给出在前一分支（感染状态）条件下检测阳性或阴性的条件概率（使用给定的灵敏度和特异度以及互补法则）。最后，最后一列将边际概率和条件概率的乘积列为联合概率：

$P(\text{有感染且检测阳性}) = $

$P(\text{有感染}) \cdot P(\text{检测阳性}|\text{有感染}) = 0.0303 \cdot 0.9 = 0.02727$

$P(\text{有感染且检测阴性}) = $

$P(\text{有感染}) \cdot P(\text{检测阴性}|\text{有感染}) = 0.0303 \cdot 0.1 = 0.00303$

$P(\text{无感染且检测阳性}) = $

$P(\text{无感染}) \cdot P(\text{检测阳性}|\text{无感染}) = 0.9697 \cdot 0.19531 = 0.18939$

$P(\text{无感染且检测阴性}) = $

$P(\text{无感染}) \cdot P(\text{检测阴性}|\text{无感染}) = 0.9697 \cdot 0.80469 = 0.7803$

将其与原始的联合概率和边际概率表进行比较，我们发现得到了相同的结果。

更重要的是，概率树可用于求反向条件概率 P(有感染|检测阳性) - 阳性预测值 和 P(无感染|检测阴性) - 阴性预测值。

**贝叶斯定理**交换了条件：

$$P(\text{有感染}|\text{检测阳性}) = \frac{P(\text{有感染且检测阳性})}{P(\text{检测阳性})} = \frac{P(\text{感染}) \cdot P(\text{检测阳性}|\text{感染})}{P(\text{感染}) \cdot P(\text{检测阳性}|\text{感染}) + P(\text{未感染}) \cdot P(\text{检测阳性}|\text{未感染})}$$

根据上面的树状图，我们得到阳性预测值：

$$P(\text{有感染}|\text{检测阳性}) = \frac{0.0303 \cdot 0.9}{0.0303 \cdot 0.9 + 0.9697 \cdot 0.19531} = 0.12587$$

阴性预测值：

$$P(\text{无感染}|\text{检测阴性}) = \frac{0.9697 \cdot 0.80469}{0.9697 \cdot 0.80469 + 0.0303 \cdot 0.1} = 0.99613$$

这些正是我们之前得到的条件概率。

**示例**
让我们考虑一个更现实的传染病问题，其中未给出列联表。假设一家制造商生产了一种新的传染病检测试剂，该病的患病率为0.05（P(随机选择的人患病)=0.05）。此外，制造商声称其检测的灵敏度 = P(检测阳性 | 有感染) = 0.91，特异度 = P(检测阴性 | 无感染) = 0.84。请注意，这种表述适用于任何新的检测扫描或设备；例如，我们可以评估新报警系统、测谎仪测试等的有效性。请注意，给出条件概率的另一种方式是说假阴性率为9%，假阳性率为16%。基于这些信息，我们可以创建下图所示的树状图：

![](img/aa8582c786706f354ba20892f12a1da1_70_0.png)

**贝叶斯定理**给出：

$$P(\text{有感染} | \text{检测阳性}) = \frac{P(\text{有感染且检测阳性})}{P(\text{检测阳性})} = \frac{P(\text{感染}) \cdot P(\text{检测阳性} | \text{感染})}{P(\text{感染}) \cdot P(\text{检测阳性} | \text{感染}) + P(\text{未感染}) \cdot P(\text{检测阳性} | \text{未感染})}$$

根据树状图，我们得到阳性预测值：

$$P(\text{有感染} | \text{检测阳性}) = \frac{0.05 \cdot 0.91}{0.05 \cdot 0.91 + 0.95 \cdot 0.16} = 0.23038$$

类似地，阴性预测值为：

$$P(\text{无感染} | \text{检测阴性}) = \frac{0.95 \cdot 0.84}{0.95 \cdot 0.84 + 0.05 \cdot 0.09} = 0.99439$$

由于患病率低，阳性预测值再次偏低。

## 示例

条件树和贝叶斯定理有许多应用。在这个例子中，研究了一个用于质量控制的商业应用。假设一家计算机制造商从A、B、C三家公司购买计算机芯片，其供应份额和缺陷百分比如下表所示。如果一台计算机因芯片缺陷被退回，它来自每家公司的可能性有多大？

| | A公司 | B公司 | C公司 |
|---|---|---|---|
| 供应份额 % | 30 | 50 | 20 |
| 缺陷率 % | 4 | 3 | 5 |

基于供应份额百分比，创建了下面概率树的主分支，缺陷率百分比是每个供应商的条件概率。

![](img/aa8582c786706f354ba20892f12a1da1_71_0.png)

**贝叶斯定理**给出：

$$P(A公司|缺陷) = \frac{P(A公司 \text{ and } 缺陷)}{P(缺陷)} = \frac{P(A公司) \cdot P(缺陷|A公司)}{P(A) \cdot P(缺陷|A) + P(B) \cdot P(缺陷|B) + P(C) \cdot P(缺陷|C)}$$

沿着决策树，我们得到：

$$P(Firm\ A|defective) = \frac{0.30 \cdot 0.04}{0.30 \cdot 0.04 + 0.50 \cdot 0.03 + 0.20 \cdot 0.05} = 0.3243$$

类似地，对于公司B和公司C：

$$P(Firm\ B|defective) = \frac{0.50 \cdot 0.03}{0.30 \cdot 0.04 + 0.50 \cdot 0.03 + 0.20 \cdot 0.05} = 0.4054$$

$$P(Firm\ C|defective) = \frac{0.20 \cdot 0.05}{0.30 \cdot 0.04 + 0.50 \cdot 0.03 + 0.20 \cdot 0.05} = 0.2703$$

考虑到一个有缺陷的芯片，它最有可能来自公司B，这或许有些令人惊讶，尽管他们的缺陷率最低。然而，他们供应的芯片数量远超其他公司，占50%，而另外两家公司分别占30%和20%。

## 3.9 概率分布的期望值

我们之前将简单的有限概率分布定义为一个包含所有可能结果及其相关概率的表格。在上一章中，我们研究了第2章中数据的中心和离散程度度量。在本节中，我们将为概率分布引入类似的度量。

**示例**

考虑一个在赌场轮盘上下注10美元押单个数字的例子，比如27，但具体是哪个数字并不重要。轮盘上有38个等可能的槽位。你最有可能输掉赌注，概率为$\frac{37}{38}$。在不太可能赢的情况下，概率为$\frac{1}{38}$，净收益为350美元。因此，概率分布如下：

| 收益 | -10 | 350 |
|---|---|---|
| 概率 | $\frac{37}{38}$ | $\frac{1}{38}$ |

假设你下注100次。你预计平均会赢$350 \cdot 100 \cdot \frac{1}{38} = \$921.05$，输掉$10 \cdot 100 \cdot \frac{37}{38} = \$973.68$，净预期收益为-$52.63。每局游戏，这相当于$\frac{-\$52.63}{100} = -\$0.53$美元的损失。请注意，你不可能在一局游戏中就损失这个金额，大多数时候你会输掉你的10美元赌注，偶尔会赢350美元。然而，在100局游戏中，平均而言，你预计每局会损失这个金额。请注意，这个金额不取决于你下注的次数：

$\frac{\$350 \cdot 100 \cdot \frac{1}{38} - \$10 \cdot 100 \cdot \frac{37}{38}}{100} = \$350 \cdot \frac{1}{38} - \$10 \cdot \frac{37}{38}$

因此，我们得到**概率分布的期望值**的定义：

$\mu = E(X) = \sum_{i=1}^{n} x_i \cdot P(X = x_i) = x_1 \cdot P(X = x_1) + x_2 \cdot P(X = x_2) + ... + x_n \cdot P(X = x_n)$

它是可能结果的加权和，权重为概率（位于x值处的概率权重的质心）。

数据集的标准差在第2章中使用与均值的偏差平方来定义：$s = \sqrt{\frac{\sum (x_i - \bar{x})^2}{n-1}}$。类似地，**概率分布标准差**使用与期望值的偏差平方来定义：

$\sigma = \sqrt{\sum_{i=1}^{n} (x_i - \mu)^2 \cdot P(X = x_i)} = \sqrt{(x_1 - \mu)^2 \cdot P(X = x_1) + ... + (x_n - \mu)^2 \cdot P(X = x_n)}$

**方差**是标准差的平方：

$\sigma^2 = \sum_{i=1}^{n} (x_i - \mu)^2 \cdot P(X = x_i) = (x_1 - \mu)^2 \cdot P(X = x_1) + ... + (x_n - \mu)^2 \cdot P(X = x_n)$

对于轮盘概率分布，我们得到：

```python
import numpy as np
x = np.array([-10,350])
p = np.array([37/38,1/38])
mu = np.sum(x*p); sig = np.sqrt(np.sum((x-mu)**2*p));
print('Expected Value = {:.3f}, Standard Deviation = {:.3f}'.format(mu,sig))
print('mu +- 2sig = {:.3f}, {:.3f}'.format(mu-2*sig, mu+2*sig))
```

Expected Value = -0.526, Standard Deviation = 57.626
mu +- 2sig = -115.779, 114.726

$\mu = E = -10 \cdot 0.974 + 350 \cdot 0.026 = -0.526$
$\sigma = \sqrt{(-10 - 0.526)^2 \cdot 0.974 + (350 - 0.526)^2 \cdot 0.026} = 57.626$

在上面的Python代码中，包含了期望值加减2倍标准差的范围，以说明最可能结果的离散程度。

## 示例

在保险的背景下，期望值指的是公司预计支付给客户的平均金额。它是风险管理中的一个关键概念，用于确定保险费的定价。

考虑一份年保费为800美元的汽车保险，用于承保事故。根据历史数据，使用以下概率和相应的赔付：

| | 无事故 | 一次事故 | 两次事故 |
|---|---|---|---|
| 赔付 | 0 | 5000 | 10000 |
| 概率 | 0.96 | 0.03 | 0.01 |

```python
import numpy as np
x = np.array([0 , 5000, 10000])
p = np.array([0.96 , 0.03, 0.01])
mu = np.sum(x*p); sig = np.sqrt(np.sum((x-mu)**2*p));
print('Expected Value = {:.3f}, Standard Deviation = {:.3f}'.format(mu,sig))
print('mu +- 2sig = {:.3f}, {:.3f}'.format(mu-2*sig, mu+2*sig))
```

Expected Value = 250.000, Standard Deviation = 1299.038
mu +- 2sig = -2348.076, 2848.076

因此，在这个例子中，保险公司的期望值是250美元——每份保单的平均预期赔付。此信息对于做出关于保费水平的商业决策非常有用，需要考虑管理成本、利润率等。任何给定时期的实际赔付会有所不同，但平均到许多保单上，它提供了一种风险度量。

# 4 概率分布

## 4.1 概率分布

有许多重要的概率分布，在工程、生物学、医学、金融等领域有广泛应用。在本章中，只考虑统计学中重要的几种分布。

我们已经在第3章研究了简单的有限概率分布。例如，下表回顾了保险公司的赔付分布。

| 表格 | 无事故 | 一次事故 | 两次事故 |
| :--- | :--- | :--- | :--- |
| 赔付 | 0 | 5000 | 10000 |
| 概率 | 0.96 | 0.03 | 0.01 |

以上是**离散随机变量**的一个例子，具有有限个不同的值，每个值被赋予特定的概率。更一般地，离散概率分布可以具有**可数无限**个结果。唯一的要求是：
1. 对于样本空间$S$中的每个事件$s$，$0 \leq p(s) \leq 1$
2. $\sum_{s \in S} p(s) = 1$

另一方面，**连续随机变量**可以在给定范围内取任何值。它通常与身高、体重、时间、温度、距离等测量值相关。与离散随机变量不同，连续随机变量具有不可数无限个可能结果。任何实数范围都包含无限多个值，因此任何特定值的概率为0。相反，使用连续概率分布函数下的面积来计算概率。连续概率分布函数的两个要求是：
1. 对于所有$x$，$0 \leq f(x) \leq 1$
2. $\int_{-\infty}^{\infty} f(x)dx = 1$

例如，电源插座的电压在规定的120伏特值附近略有波动。一个假设是它在119 – 121 V范围内具有**均匀分布**，即数值在可能范围内均匀分布。
对于区间$[a, b]$上的一般**均匀分布**，概率分布函数由下式给出：

$$f(x) = \begin{cases} \frac{1}{b-a} & \text{if } a < x < b \\ 0 & \text{if } x < a \text{ or } x > b \end{cases} = \begin{cases} \frac{1}{121-119} = \frac{1}{2} & \text{if } 119 < x < 121 \\ 0 & \text{if } x < 119 \text{ or } x > 121 \end{cases}$$

请注意，任何概率分布下的面积始终为1。

$$Total \ Area = base \cdot height = (b - a) \cdot \frac{1}{(b - a)} = 1$$

任何特定事件（区间）的概率等于该区间上概率分布函数下的面积（见下图）。例如，要找到电压在119到120.5 V之间的概率，我们计算：

$$P(119 < V < 120.5) = base \cdot height = (120.5 - 119) \cdot \frac{1}{2} = 0.75$$

另外，请注意单个特定值没有面积，因此其概率为0。$P(V = 120) = 0$。我们可以改为询问围绕感兴趣值的紧密区间：$P(119.9 < V < 120.1) = (120.1 - 119.9) \cdot \frac{1}{2} = 0.1$。

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/UniformDistrib.JPG'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((900, 200))
```

![](img/aa8582c786706f354ba20892f12a1da1_76_0.png)

## 4.2 正态分布

### 4.2.1 正态分布模型

统计学中最重要的分布之一是**正态（钟形）**分布，它对称且单峰。智商分数、SAT分数、身高、婴儿体重以及许多其他实际量都紧密遵循这种形状，两端极端值的概率较低，中间呈钟形。它完全由均值 $\mu$（钟形曲线的中心）和标准差 $\sigma$（离散程度）描述。下图显示了一个典型的智商分数分布，均值为100，标准差为15（距离均值一个标准差的区域被涂成红色）。通常我们将正态分布表示为 $N(\mu, \sigma)$。

```python
import numpy as np; import matplotlib.pyplot as plt;
from scipy.stats import norm;
mu=100; sig=15
x=np.linspace(mu-3*sig, mu+3*sig,1000)
plt.plot(x,norm.pdf(x,loc=mu,scale=sig),'b')
px=np.arange(85,115,1)
plt.fill_between(px,norm.pdf(px,loc=mu,scale=sig),color='r')
```

![](img/aa8582c786706f354ba20892f12a1da1_77_0.png)

其概率分布函数为：

$$f(x) = \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{(x-\mu)^2}{2\sigma^2}} \quad (4.1)$$

然而，我们无法用它来解析地求曲线下的面积，只能通过数值计算。改变均值 $\mu$ 会使正态曲线水平移动，而 $\sigma$ 则指定了离散程度，如下图所示。左侧我们展示了三个不同国家人群身高的分布，均值分别为66英寸、69英寸和72英寸，但标准差相同，均为3英寸。右侧所有分布的均值相同，均为69英寸，但标准差分别为3英寸、6英寸和9英寸。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
figure(figsize=(10, 3), dpi=80)
plt.subplot(1, 2, 1)
x = np.arange(55, 85, 0.01)
#define multiple normal distributions
plt.plot(x, norm.pdf(x, 66, 3), label='μ: 66, σ: 3')
plt.plot(x, norm.pdf(x, 69, 3), label='μ: 69, σ: 3')
plt.plot(x, norm.pdf(x, 72, 3), label='μ: 72, σ: 3')
plt.legend()

plt.subplot(1, 2, 2)
x = np.arange(45, 95, 0.01)
#define multiple normal distributions
plt.plot(x, norm.pdf(x, 69, 3), label='μ: 69, σ: 3')
plt.plot(x, norm.pdf(x, 69, 6), label='μ: 69, σ: 6')
plt.plot(x, norm.pdf(x, 69, 9), label='μ: 69, σ: 9')
plt.legend()
```

![](img/aa8582c786706f354ba20892f12a1da1_78_0.png)

均值为 $\mu = 0$、标准差为 $\sigma = 1$ 的正态分布称为**标准正态分布**。其概率分布函数为：

$$f(x) = \frac{1}{\sqrt{2\pi}} e^{-\frac{x^2}{2}} \quad (4.2)$$

它用于计算任何其他正态分布 $N(\mu, \sigma)$ 下的面积，但首先，给定的分布必须被标准化为均值为0、标准差为1的Z分数。**Z分数**是高于或低于均值的标准差数：

$$z = \frac{x - \mu}{\sigma} \quad (4.3)$$

例如，在均值为 $\mu = 100$、标准差为 $\sigma = 15$ 的标准智商量表上，智商分数为130的人的标准化分数为：

$$z = \frac{x - \mu}{\sigma} = \frac{130 - 100}{15} = \frac{30}{15} = 2$$

另一方面，原始分数85意味着

$$z = \frac{x - \mu}{\sigma} = \frac{85 - 100}{15} = \frac{-15}{15} = -1$$

一般来说，任何高于均值的分数都会得到正的 $z$，任何低于均值的分数都会得到负的 $z$，而均值分数得到 $z = \frac{\mu - \mu}{\sigma} = 0$。请注意，对于任何分布，你总是可以减去均值并除以标准差，因此Z分数可以为任何类型的数据/分布定义，而不仅仅是正态分布。

Z分数对于比较不同尺度上测量的变量非常方便。例如，假设在某一年，SAT分数呈正态分布，均值为 $\mu = 1000$，标准差为 $\sigma = 250$，而Regents分数也呈正态分布，均值为 $\mu = 60$，标准差为 $\sigma = 20$。假设Jane的SAT分数是1210，John的Regents考试分数是70。分数处于完全不同的尺度上，因此我们无法直接比较它们。然而，让我们找出相应的标准化Z分数。

```python
muSAT = 1000;  sigSAT = 250;  x1 = 1210;
z1 = (x1-muSAT)/sigSAT;  print('Jane z score = ', z1)
muReg = 60;  sigReg = 20;  x2 = 70;
z2 = (x2-muReg)/sigReg;  print('John z score = ', z2)
```

Jane z score = 0.84
John z score = 0.5

$$z = \frac{1210 - 1000}{250} = \frac{210}{250} = 0.84$$
$$z = \frac{70 - 60}{20} = \frac{10}{20} = 0.5$$

因此，Jane在SAT考试中的表现优于John在Regents考试中的表现。

### 4.2.2 正态概率计算

现在让我们开始讨论正态分布的概率问题。例如，分数**低于**John分数的学生比例（百分比）是多少？或者等价地，如果我们随机选择一名学生，其分数低于70的概率是多少？这由下图所示的正态概率分布函数下的左尾面积给出。我使用 `def` 命令创建了自己的（用户）函数 `plot_normal()`。括号中是其输入参数。此函数不产生任何输出；它绘制给定参数下正态曲线下的面积以及相应的标准正态面积。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 60; # mean
sig = 20; # standard deviation
x = 70; # raw x value
z = (x-mu)/sig; print('z score = {:.4f}'.format(z))
p = norm.cdf(z); print('probability = {:.4f} \n\n'.format(p))
```

z score = 0.5000
probability = 0.6915

```python
def plot_normal(mu,sig,x1,x2,z1,z2):
    # Plotting the shaded areas for normal distribution
    figure(figsize=(10, 3), dpi=80)
    plt.subplot(1, 2, 1)
    xv = np.arange(mu-5*sig, mu+5*sig, 0.01)
    plt.plot(xv, norm.pdf(xv, mu, sig))
    px=np.arange(x1,x2,0.01)
    plt.fill_between(px,norm.pdf(px,mu,sig),color='r')
    plt.subplot(1, 2, 2)
    zv = np.arange(-5, 5, 0.01)
    plt.plot(zv, norm.pdf(zv, 0, 1))
    pz=np.arange(z1,z2,0.01)
    plt.fill_between(pz,norm.pdf(pz),color='r')
```

```python
plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

![](img/aa8582c786706f354ba20892f12a1da1_80_0.png)

因此，69.15%的学生分数低于John的70分。

下一个常见的问题是，分数**高于**John分数（**至少**和John一样好）的学生比例（百分比）是多少？或者等价地，如果我们随机选择一名学生，其分数高于John的70分的概率是多少？这由下图所示的正态概率分布函数下的右尾面积给出。任何概率分布下的总面积都是1，因此我们可以找到左侧的*补集面积*，然后用1减去它：

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 60; # mean
sig = 20; # standard deviation
x = 70; # raw x value
z = (x-mu)/sig; print('z score = {:.4f}'.format(z))
p = 1-norm.cdf(z); print('probability = {:.4f} \n\n'.format(p))

plot_normal(mu=mu,sig=sig,x1=x,x2=mu+5*sig,z1=z,z2=5)
```

z score = 0.5000
probability = 0.3085

![](img/aa8582c786706f354ba20892f12a1da1_81_0.png)

最后，学校董事会可能会决定分数在45到59之间的学生需要额外帮助。有多少比例的学生落在**这个区间内**？或者等价地，随机选择的学生落在这个区间的概率是多少？

这个概率最好通过计算低于59分的概率与低于45分的概率之**差**来获得，如下图所示：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/ProbSubtract.JPG'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((700, 150))
```

## 正态分布

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 60; # mean
sig = 20; # standard deviation
x1 = 45;  x2 = 59;  # raw x value
z1 = (x1-mu)/sig;  z2 = (x2-mu)/sig;
print('z1, z2 scores = {:.4f}, {:.4f}'.format(z1,z2))
p = norm.cdf(z2)-norm.cdf(z1);
print('probability = {:.4f}\n\n'.format(p))

plot_normal(mu=mu,sig=sig,x1=x1,x2=x2,z1=z1,z2=z2)
```

z1, z2 scores = -0.7500, -0.0500
probability = 0.2534

前几个问题集中于为特定观测值寻找百分位数（左侧尾部面积）或右侧尾部面积。现在有一个相反类型的问题——哪个值（**分位数**）对应于特定的百分位数？例如，在 Regents 考试中，第 95 百分位数对应的分数是多少？或者等价地，哪个分数对应于 Regents 考试中前 5% 的成绩？要回答这个问题，首先，我们需要使用累积概率分布（CDF）的反函数来找到对应于 95% 数据在其下方的标准化 z 分数，如下图所示。然后，根据 $z$ 的定义找到原始分数 $x$：

$$z = \frac{x - \mu}{\sigma} \implies z \cdot \sigma = x - \mu \implies x = \mu + z \cdot \sigma$$

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 60; # mean
sig = 20; # standard deviation
ProbLeft = 0.95
z = norm.ppf(ProbLeft); print('z = {:.4f}'.format(z))
x = mu + z*sig; print('raw score x = {:.4f}\n\n'.format(x))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

z = 1.6449
raw score x = 92.8971

对应于第 95 百分位数的值（分位数）是 92.897。第 50 百分位数对应于 $z = 0$，因此原始分数为 $x = \mu + z \cdot \sigma = \mu + 0 \cdot \sigma = \mu$。
我们再计算 Regents 考试中较低 10% 百分位数对应的分位数。或者等价地，哪个分数对应于 Regents 考试中后 10% 的成绩？下图说明了正态分布下底部 10% 的面积。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 60; # mean
sig = 20; # standard deviation
ProbLeft = 0.10
z = norm.ppf(ProbLeft); print('z = {:.4f}'.format(z))
x = mu + z*sig; print('raw score x = {:.4f}\n\n'.format(x))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

z = -1.2816
raw score x = 34.3690

对应于第 10 百分位数的值（分位数）是 34.369。在这种情况下，z 是负数，分位数低于均值。

## 4.2.3 中心极限定理

中心极限定理（CLT）可能是最令人惊叹的科学成果。我们将在本书中反复看到它。目前，我们只想从调整正态分布计算中样本均值的标准差的角度来理解它。CLT 证明，对于一个具有均值 $\mu$ 和标准差 $\sigma$ 的**任意分布**的总体，随着样本量 $n$ 的增加（$n \geq 30$ 是一个常见的指导原则），样本均值的分布会收敛于正态分布。这个样本均值分布的均值与总体均值 $\mu$ 相同，但标准差要小得多，为 $\frac{\sigma}{\sqrt{n}}$，这会产生一个更“尖锐”、更集中于均值周围的正态分布。如果原始总体已经是正态分布的，那么 CLT 对于任何大小的样本都成立。

## 4.2.4 正态分布示例

正态分布还有许多其他例子。

## 示例

让我们考虑一个商业相关的例子。假设某种类型汽车的燃油效率（每加仑英里数，mpg）服从正态分布，均值为 22 mpg，标准差为 6 mpg。

首先，有多少百分比的汽车燃油效率**低于** 19 mpg（下图中的左侧尾部）？或者等价地，如果我们随机选择一辆汽车，其燃油效率低于 19 mpg 的概率是多少？

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # mean
sig = 6; # standard deviation
x = 19; # raw x value
z = (x-mu)/sig;   p = norm.cdf(z);
print('z score = {:.4f},  p = {:.4f}'.format(z,p))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

z score = -0.5000,  p = 0.3085

因此，30.85% 的汽车燃油效率低于 19 mpg。
接下来，燃油效率**高于** 28 mpg 的汽车比例（百分比）是多少（右侧尾部）？或者等价地，如果我们随机选择一辆汽车，其燃油效率高于 28 mpg 的概率是多少？

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # mean
sig = 6; # standard deviation
x = 28;  # raw x value
z = (x-mu)/sig;  p = 1-norm.cdf(z);
print('z score = {:.4f},  p = {:.4f}'.format(z,p))

plot_normal(mu=mu,sig=sig,x1=x,x2=mu+5*sig,z1=z,z2=5)
```

z score = 1.0000,  p = 0.1587

因此，15.86% 的汽车燃油效率高于 28 mpg。

有多少百分比的汽车燃油效率属于“良好”范围，即**介于** 20 和 30 mpg 之间，如下图所示？或者等价地，随机选择的汽车燃油效率落在这个范围内的概率是多少？

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # mean
sig = 6; # standard deviation
x1 = 20;  x2 = 30;  # raw x value
z1 = (x1-mu)/sig;  z2 = (x2-mu)/sig;
p = norm.cdf(z2)-norm.cdf(z1);
print('z1 = {:.4f}, z2 = {:.4f},  p = {:.4f}'.format(z1,z2,p))

plot_normal(mu=mu,sig=sig,x1=x1,x2=x2,z1=z1,z2=z2)
```

z1 = -0.3333, z2 = 1.3333,  p = 0.5393

因此，53.93% 的汽车燃油效率在 20 到 30 mpg 之间。

我们再考虑一个 $n = 30$ 辆汽车的**样本**的均值。**样本均值**燃油效率**低于** 19 mpg 的概率是多少？根据 CLT，样本均值的标准差要小得多：

$$\sigma_{\bar{x}} = \frac{\sigma}{\sqrt{n}} = \frac{6}{\sqrt{30}} = 1.095$$

请注意，由于 $\sigma_{\bar{x}}$ 小得多，我们得到一个更尖锐（更紧凑）的正态分布，因此样本均值低于 19 的可能性也小得多，如下图所示。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # mean
sig = 6; # standard deviation
x = 19;  # raw x value
z1 = (x-mu)/sig;  p1 = norm.cdf(z1);
print('1 item: z1 score = {:.4f}, probability = p1 = {:.4f}\n'.format(z1,p1))

n = 30; # sample size
zn = (x-mu)/(sig/np.sqrt(n));    pn = norm.cdf(zn);
print('mean of n items: zn = {:.4f}, pn = {:.4f}\n'.format(zn,pn))

xv = np.arange(mu-2*sig, mu+2*sig, 0.01)
plt.plot(xv, norm.pdf(xv, mu, sig))
plt.plot(xv, norm.pdf(xv, mu, sig/np.sqrt(n)))
px=np.arange(mu-2*sig,x,0.01)
plt.fill_between(px,norm.pdf(px,mu,sig/np.sqrt(n)),color='r')
```

1 item: z1 score = -0.5000, probability = p1 = 0.3085

mean of n items: zn = -2.7386, pn = 0.0031

继续讨论分位数，汽车燃油效率第 90 百分位数对应的值（分位数）是多少（即 90% 的汽车燃油效率低于该值）？或者等价地，哪个分数对应于燃油效率的前 10%？首先，让我们找到对应于第 90 百分位数的标准化 z 分数，如下图所示。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # mean
sig = 6; # standard deviation
ProbLeft = 0.90
z = norm.ppf(ProbLeft); print('z = {:.4f}'.format(z))
```

x = mu + z*sig; print('raw score x = {:.4f}'.format(x))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)

z = 1.2816
raw score x = 29.6893

![](img/aa8582c786706f354ba20892f12a1da1_88_0.png)

对应于第90百分位数的值（分位数）是29.689。
我们再计算一个对应于下侧第8百分位数的分位数（即只有8%的汽车每加仑英里数低于该值）。或者等价地，哪个分数对应于数值的底部8%？与之前一样，找到对应于数据8%的标准化z分数，如下面的图所示，并计算相应的原始分数。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # mean
sig = 6; # standard deviation
ProbLeft = 0.08
z = norm.ppf(ProbLeft); print('z = {:.4f}'.format(z))
x = mu + z*sig; print('raw score x = {:.4f}'.format(x))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

z = -1.4051
raw score x = 13.5696

![](img/aa8582c786706f354ba20892f12a1da1_88_1.png)

对应于第8百分位数的值（分位数）是13.57。在这种情况下，z是负数，分位数低于均值。

## 示例

已知婴儿体重的分布是正态的，均值约为3400克，标准差约为600克。

有多少百分比的婴儿体重**低于**4000克？等价地，对于一个随机选择的婴儿，其体重低于4000克的概率是多少？这由下面所示的正态概率分布函数下的左侧尾部面积给出。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 3400; # mean
sig = 600; # standard deviation
x = 4000; # raw x value
z = (x-mu)/sig; p = norm.cdf(z);
print('z score = {:.4f}, probability = {:.4f}'.format(z,p))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

z score = 1.0000, probability = 0.8413

![](img/aa8582c786706f354ba20892f12a1da1_89_0.png)

接下来，有多少比例（百分比）的婴儿体重**超过**（大于）4500克？等价地，对于一个随机选择的婴儿，其体重**高于**4500克的概率是多少？这由下面所示的正态概率分布函数下的右侧尾部面积给出：

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 3400; # mean
sig = 600; # standard deviation
x = 4500; # raw x value
z = (x-mu)/sig; p = 1-norm.cdf(z);
print('z score = {:.4f}, probability = {:.4f}'.format(z,p))

plot_normal(mu=mu,sig=sig,x1=x, x2=mu+5*sig,z1=z,z2=5)
```

z score = 1.8333, probability = 0.0334

![](img/aa8582c786706f354ba20892f12a1da1_90_0.png)

如下面的图所示，有多少比例（百分比）的婴儿体重**介于**2200克和4600克之间？等价地，对于一个随机选择的婴儿，其体重在上述范围内的概率是多少？

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 3400; # mean
sig = 600; # standard deviation
x1 = 2200; x2 = 4600; # raw x value

z1 = (x1-mu)/sig; z2 = (x2-mu)/sig;
print('z1, z2 scores = {:.4f}, {:.4f}'.format(z1,z2))
p = norm.cdf(z2)-norm.cdf(z1);
print('probability = {:.4f}\n\n'.format(p))

plot_normal(mu=mu,sig=sig,x1=x1,x2=x2,z1=z1,z2=z2)
```

z1, z2 scores = -2.0000, 2.0000
probability = 0.9545

![](img/aa8582c786706f354ba20892f12a1da1_90_1.png)

上述结果接近95%，但不完全相等。让我们更详细地考虑数据的中间95%。首先，让我们确定对应于第97.5百分位数的分位数或婴儿体重（即，使得97.5%的婴儿体重低于该值的体重）？等价地，哪个体重将婴儿体重的顶部2.5%分开？

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 3400; # mean
sig = 600; # standard deviation
ProbLeft = 0.975
z = norm.ppf(ProbLeft); print('z = {:.4f}'.format(z))
x = mu + z*sig; print('raw score x = {:.4f}'.format(x))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

z = 1.9600
raw score x = 4575.9784

![](img/aa8582c786706f354ba20892f12a1da1_91_0.png)

类似地，哪个体重（分位数）对应于婴儿体重的下侧第2.5百分位数（即，使得只有2.5%的婴儿体重低于该值的体重）？等价地，哪个体重将婴儿体重的底部2.5%分开？

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 3400; # mean
sig = 600; # standard deviation
ProbLeft = 0.025
z = norm.ppf(ProbLeft); print('z = {:.4f}'.format(z))
x = mu + z*sig; print('raw score x = {:.4f}'.format(x))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

z = -1.9600
raw score x = 2224.0216

![](img/aa8582c786706f354ba20892f12a1da1_92_0.png)

分位数大约是第2.5百分位数的2224克和第97.5百分位数的4576克。这些界限包含了数据的中间95%。医疗专业人员通常使用它们来定义需要特殊医疗关注的低出生体重和高出生体重婴儿的临界值。

我们还可以通过比较一个婴儿体重超过，比如说，3600克的概率，与一个**样本**为$n = 30$个婴儿的平均体重超过3600克的概率来说明中心极限定理。对于样本，我们必须调整样本标准差

$$\sigma_{\bar{x}} = \frac{\sigma}{\sqrt{n}} = \frac{600}{\sqrt{30}} = 109.545$$

一如既往，$\sigma_{\bar{x}}$远小于$\sigma$，因此样本均值的正态分布要尖锐（集中）得多，并且样本均值超过3600克的可能性要小得多，如下图所示。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 3400; # mean
sig = 600; # standard deviation
x = 3600; # raw x value
z1 = (x-mu)/sig;    p1 = 1-norm.cdf(z1);
print('1 item: z1 score = {:.4f}, probability = p1 = {:.4f}\n'.format(z1,p1))

n = 30; # sample size
zn = (x-mu)/(sig/np.sqrt(n));    pn = 1-norm.cdf(zn);
print('mean of n items: zn = {:.4f}, pn = {:.4f}\n'.format(zn,pn))

xv = np.arange(mu-2*sig, mu+2*sig, 0.01)
plt.plot(xv, norm.pdf(xv, mu, sig))
plt.plot(xv, norm.pdf(xv, mu, sig/np.sqrt(n)))
px=np.arange(x,mu+2*sig,0.01)
plt.fill_between(px,norm.pdf(px,mu,sig/np.sqrt(n)),color='r')
```

1 item: z1 score = 0.3333, probability = p1 = 0.3694

mean of n items: zn = 1.8257, pn = 0.0339

<matplotlib.collections.PolyCollection at 0x7bf3b5cfeb00>

![](img/aa8582c786706f354ba20892f12a1da1_93_0.png)

## 4.2.5 68-95-99.7法则

我们在前一章中提到，对于钟形数据，有一定百分比的数据落在均值的1、2和3个标准差范围内。让我们在这里更精确地将其形式化。首先，用$z$来重写。例如，距离均值1个标准差的结果是

$$z = \frac{(\mu \pm \sigma) - \mu}{\sigma} = \frac{\pm \sigma}{\sigma} = \pm 1$$

类似地，对于2个标准差：

$$z = \frac{(\mu \pm 2\sigma) - \mu}{\sigma} = \frac{\pm 2\sigma}{\sigma} = \pm 2$$

包含在$z = \pm 1, \pm 2, \text{ 和 } \pm 3$内的正态概率分布函数下的面积计算如下：

```python
from scipy.stats import norm;
print('Areas under the standard normal probability distribution')
p1 = norm.cdf(1)-norm.cdf(-1);
print('Between -1 to 1  = {:.4f}'.format(p1))
p2 = norm.cdf(2)-norm.cdf(-2);
print('Between -2 to 2  = {:.4f}'.format(p2))
p3 = norm.cdf(3)-norm.cdf(-3);
print('Between -3 to 3  = {:.4f}'.format(p3))
```

Areas under the standard normal probability distribution
Between -1 to 1 = 0.6827
Between -2 to 2 = 0.9545
Between -3 to 3 = 0.9973

因此，下图中给出的所有标准百分比都得到了验证。

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/Normal6895__.JPG'
page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((600, 300))
```

![](img/aa8582c786706f354ba20892f12a1da1_94_0.png)

让我们用分位数方法使这个陈述更精确一点。
如果我们希望正好有95%的数据在中间，我们需要找到对应于左侧2.5%和右侧97.5%的z分数。

正态分布是对称的，所以这些值具有相同的大小，只是符号相反。它们大约是z = ±1.960，这非常接近z = ±2，但并不相同，如下图所示。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
ProbLeft = 0.025; z1 = norm.ppf(ProbLeft);
ProbLeft = 0.975; z2 = norm.ppf(ProbLeft);
print('z1 = {:.4f}, z2 = {:.4f}\n'.format(z1,z2))

zv = np.arange(-4, 4, 0.01)
plt.plot(zv, norm.pdf(zv, 0, 1))
pz=np.arange(z1,z2,0.01)
plt.fill_between(pz,norm.pdf(pz),color='r')
```

z1 = -1.9600, z2 = 1.9600

## 正态分布

标准正态分布包含 $e^{-x^2/2}$ 项，该项会非常快地趋近于0，但永远不会触及或穿过0轴。因此，一个正态随机变量可以偏离均值4个、5个甚至更多个标准差，但这种情况发生的可能性极低，如下所示。

```python
from scipy.stats import norm;
print('Areas under the standard normal probability distribution')
print('Area above 4  = {:.16f}'.format(1-norm.cdf(4)))
print('Area above 5  = {:.16f}'.format(1-norm.cdf(5)))
print('Area above 6  = {:.16f}'.format(1-norm.cdf(6)))
print('Area above 10 = {:.16f}'.format(1-norm.cdf(10)))
```

标准正态概率分布下的面积
大于4的面积 = 0.0000316712418331
大于5的面积 = 0.0000002866515719
大于6的面积 = 0.0000000009865877
大于10的面积 = 0.0000000000000000

## 4.3 二项分布

以抛掷一枚硬币10次为例。每次抛掷（**试验**）只有两种可能的结果：正面（H）或反面（T），其概率固定，且各次抛掷之间**相互独立**。定义一个随机变量为这10次抛掷中出现正面的次数。这就是**二项分布**的一个例子。因此，它用于描述以下情况：*存在n次独立的试验，每次试验要么成功要么失败，概率固定，我们关注的是成功次数的分布*。另一个基本例子是掷一个公平的骰子。有人可能会说它提供了6种结果，而不是两种。但是，如果我们把掷出6点（或任何其他特定点数）定义为成功，那么我们可以进行，比如，$n = 20$次独立的骰子投掷（试验），每次试验要么是成功（掷出6点，概率为1/6），要么是失败（掷出其他点数，概率为5/6）。那么，成功次数的分布就是二项分布。

导致成功（概率 $p$）或失败（$1-p$）的单个试验称为伯努利试验。二项分布是此类伯努利试验的总和。**伯努利随机变量**的分布为：

$$f(x) = \begin{cases} p & \text{if } x = 1 \text{ (成功)} \\ (1-p) & \text{if } x = 0 \text{ (失败)} \end{cases}$$

其期望值为：

$$\mu = E(X) = \sum x \cdot P(X = x) = 1 \cdot p + 0 \cdot (1 - p) = p$$

标准差为：

$$\sigma = \sqrt{\sum (x - \mu)^2 \cdot P(X = x)} = \sqrt{(1 - p)^2 \cdot p + (0 - p)^2 \cdot (1 - p)} = \sqrt{p(1 - p)(1 - p + p)} = \sqrt{p(1 - p)}$$

伯努利随机变量提供了一种连接均值与比例的方法。假设观察到10次伯努利试验，结果为 $x = (1, 0, 0, 1, 0, 1, 0, 0, 0, 1)$。其均值为

$$\bar{x} = \frac{\sum x_i}{n} = \frac{1 + 0 + 0 + 1 + 0 + 1 + 0 + 0 + 0 + 1}{10} = \frac{4}{10} = \frac{\text{成功次数}}{\text{试验次数}} = \text{成功比例} = \hat{p}$$

因此，比例可以表示为均值。

### 4.3.1 排列与组合

为了推导二项式公式，我们需要简要地绕道介绍组合数学这个复杂的主题。
首先，让我们回顾一下阶乘的定义：

$$n! = n \cdot (n-1) \cdot (n-2) \cdot (n-3) \cdot \dots \cdot 3 \cdot 2 \cdot 1 = n \cdot (n-1)!$$

例如

$$0! = 1$$
$$1! = 1$$
$$2! = 2 \cdot 1 = 2$$
$$3! = 3 \cdot 2 \cdot 1 = 6$$
$$4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24$$
$$5! = 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120$$
$$6! = 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 720$$

阶乘增长得非常快。
考虑一个有7名教职员工的商学院。有多少种方式可以选出一名系主任、一名副主任和一名财务主管（7个不同的职位，3个岗位）？注意这里**顺序很重要**。有7种方式选择系主任，从剩下的6人中有6种方式选择副主任，从剩下的5人中有5种方式选择财务主管。这被称为**排列数**。我们可以用阶乘来表示它。

$$_7P_3 = 7 \cdot 6 \cdot 5 = \frac{7 \cdot 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1}{4 \cdot 3 \cdot 2 \cdot 1} = \frac{7!}{4!} = \frac{7!}{(7-3)!} = 210$$

一般来说，如果给定 $n$ 个不同的物品，要选出 $r$ 个物品，且**顺序重要**，那么**排列数**为

$$_nP_r = \frac{n!}{(n-r)!}$$

有多少种方式让这些教职员工围坐在桌子旁？同样，顺序很重要，我们有7种方式选择第1个座位的人，6种方式选择第2个座位的人，依此类推，所以

$$7 \cdot 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 7! = _7P_7$$

一般来说，

$$_nP_n = \frac{n!}{(n-n)!} = \frac{n!}{(0)!} = \frac{n!}{1} = n!$$

另一方面，让我们考虑有多少种方式从7名教职员工中选出3人组成一个委员会。在这种情况下，**顺序不重要**。我们知道，当顺序重要时，有 $_7P_3$ 种方式从7人中选出3人。对于每一种这样的选择，被选中的3名教职员工内部有3!种排列方式。因此，从7个不同物品中选出3个物品的**组合数（顺序不重要）**为：

$$_7C_3 = \frac{_7P_3}{3!} = \frac{\frac{7!}{4!}}{3!} = \frac{7!}{3!4!} = \frac{7 \cdot 6 \cdot 5}{6} = 35$$

一般来说，从 $n$ 个不同物品中选出 $r$ 个物品的**组合数（顺序不重要）**为：

$$_nC_r = \frac{n!}{r!(n-r)!} \quad (4.7)$$

组合数的例子有很多。例如，从一副标准的52张扑克牌中可以抽出多少种不同的牌型？一手扑克牌是5张牌，它们的顺序无关紧要；因此，组合数为：

$$_{52}C_5 = \frac{52!}{5!47!} = 2598960$$

另一个标准例子是州彩票。从50个编号的球中选出6个球有多少种方式？请注意，如果你的号码以**任何顺序**匹配，你就中奖了，所以顺序不重要，我们使用组合：

$$_{50}C_6 = \frac{50!}{6!44!} = 15890700$$

因此，如果你买一张彩票，你中奖的概率是 $\frac{1}{15890700}$。上述计算在下面的Python代码中进行了演示。

```python
import math
fact = math.factorial(7); print('factorial of 7 = ',fact )
fact = math.factorial(50); print('factorial of 50 = ',fact )
nPr = math.perm(7,3); print('7P3 = ',nPr )
nCr = math.comb(7,3); print('7C3 = ',nCr )
nCr = math.comb(52,5); print('52C5 = ',nCr )
nCr = math.comb(50,6); print('50C6 = ',nCr )
P = 1/nCr; print('Probability to win = ',P )
```

factorial of 7 =  5040
factorial of 50 =  3041409320171337804361260816606476884437764156896051200000000000
7P3 =  210
7C3 =  35
52C5 =  2598960
50C6 =  15890700
Probability to win =  6.292988980976294e-08

### 4.3.2 二项式公式

以一个医学科学的例子来介绍二项式公式。假设测试一种新药。它要么有效（成功），要么无效（失败）。在临床试验过程中，这种药物被给予一组 $n$ 名独立的患者，每位患者的结果是二元的——要么以临床试验前的概率 $p$ 产生预期效果，要么没有（互补概率为 $1-p$）。为了理解这个公式，让我们从一个极小的样本开始，样本量为 $n=3$ 名患者，记录为A、B和C，成功概率 $p=0.87$。药物在恰好2名患者身上产生预期效果的概率是多少？有3种可能的情况，概率利用患者的*独立性*计算如下：

$P(A=是, B=是, C=否) = 0.87 \cdot 0.87 \cdot 0.13$

$P(A=是, B=否, C=是) = 0.87 \cdot 0.13 \cdot 0.87$

$P(A=否, B=是, C=是) = 0.13 \cdot 0.87 \cdot 0.87$

这些概率是相同的，药物在恰好两名患者身上有效的概率为

$P = (方式数量) \cdot P(一种方式) = 3 \cdot 0.87^2 \cdot 0.13 = {}_3C_2 \cdot 0.87^2 \cdot 0.13$

使用组合数 ${}_3C_2$ 是因为成功和失败的顺序在方程中没有区别。

推广一下，考虑一个具有 $n$ 次独立试验的二项分布，每次试验要么以概率 $p$ 成功，要么以概率 $1-p$ 失败。令 $X=$ 为成功次数。那么

$P(X=k) = (k次成功和(n-k)次失败的方式数量) \cdot P(一种方式) =$

${}_nC_k \cdot p \cdot p \dots \cdot p \cdot (1-p) \cdot (1-p) \dots \cdot (1-p)$

$P(X=k) = {}_nC_k p^k (1-p)^{n-k} = \frac{n!}{k!(n-k)!} p^k (1-p)^{n-k} \quad (4.8)$

像任何其他标准分布一样，二项分布的均值和标准差有众所周知的公式：

$\mu = E = n \cdot p \qquad \sigma = \sqrt{n \cdot p \cdot (1-p)} \qquad (4.9)$

我们不必从头使用基本公式 $\mu = E = \sum x_i \cdot P(X=x_i)$ 和 $\sigma = \sqrt{\sum (x_i - \mu)^2 \cdot P(X=x_i)}$ 进行计算。

## 二项分布

这里使用了一个非常小的样本量 $n = 3$ 来说明公式。更现实地，考虑一个包含 $n = 25$ 名**独立**患者的随机样本，对于每位患者，药物要么有效（成功 $p = 0.87$），要么无效（失败 $1 - p = 1 - 0.87 = 0.13$）。让我们用二项分布来说明一些典型问题。

首先，让我们找出药物对20名患者有效的概率是多少？

$$P(X = 20) = \frac{25!}{20!5!} 0.87^{20} 0.13^5$$

```python
from scipy.stats import binom
n = 25; p = 0.87
p1 = binom.pmf(k=20,n=n,p=p); print('p1 = {:.4f}'.format(p1))
```

p1 = 0.1217

我们可以计算在 $k = 0..n$ 范围内任意成功次数的概率，这会产生如下柱状图所示的**概率分布函数（PDF）**。

```python
import matplotlib.pyplot as plt; import numpy as np
kv = np.arange(n+1);
pv = binom.pmf(k=kv,n=25,p=0.87);
plt.bar(kv, pv)
```

<BarContainer object of 26 artists>

![](img/aa8582c786706f354ba20892f12a1da1_100_0.png)

接下来，20名**或更少**（**少于**21名）患者对该药物反应良好的概率是多少？

$P(X \leq 20) = P(X = 0) + P(X = 1) + P(X = 2) + \dots + P(X = 20)$

这正是所谓的**累积分布函数（CDF）**：

```python
p2 = binom.cdf(k=20,n=n,p=p); print('p2 = {:.4f}'.format(p2))
```

p2 = 0.2183

或者，我们可以问21名**或更多**（**多于**20名）患者对该药物反应良好的概率是多少？这是前一个问题的补集，因此可以计算为：

```python
p3 = 1-p2; print('p3 = {:.4f}'.format(p3)) # 或者
p3 = 1-binom.cdf(k=20,n=n,p=p); print('p3 = {:.4f}'.format(p3))
```

p3 = 0.7817
p3 = 0.7817

接下来，让我们考虑16到21名患者对该药物反应良好的概率。与连续分布不同，对于任何离散分布，计算区间概率需要从下限减去1，以便将该值包含在内：

```python
p4 = binom.cdf(k=21,n=n,p=p) - binom.cdf(k=15,n=n,p=p);
print('p4 = {:.4f}'.format(p4))
```

p4 = 0.4116

最后，让我们找出该分布的均值和标准差。在下面的代码中，我们还包含了 $\mu \pm 2\sigma$ 的通常值范围（根据切比雪夫定理，至少75%）。概率分布的柱状图显示了类似的可能结果范围。

```python
mu = n*p; sig = np.sqrt(n*p*(1-p));
print('mean mu = {:.4f}, standard deviation = {:.4f}'.format(mu,sig))
print('usual range {:.4f}, {:.4f} '.format(mu-2*sig, mu+2*sig))
```

mean mu = 21.7500, standard deviation = 1.6815
usual range 18.3870, 25.1130

请注意，在二项分布设置中，成功或失败的指定有些随意，可能并不对应于常识中的成功。例如，在下面的问题中，事件是患者经历药物的负面副作用，这并非成功。然而，重要的是结果是二元的，并且我们保持一致性。

## 示例

考虑一种副作用发生率为3%的药物。在一个包含 $n = 20$ 名（独立）患者的随机样本中，每位患者要么出现副作用（$p = 0.03$），要么没有（$1 - p = 1 - 0.03 = 0.97$）。

在下面的Python代码中，考虑了与前一个问题相同的问题。我们只用包含阶乘的二项式公式展示了其中一个的理论答案。2名患者出现副作用的概率是多少？

$$P(X = 2) = \frac{20!}{2!18!} 0.03^2 0.97^{18}$$

```python
from scipy.stats import binom
import matplotlib.pyplot as plt; import numpy as np

n = 20;  p = 0.03; k = 2;
p1 = binom.pmf(k=k,n=n,p=p);
print('Probability of {:d} out of {:d} = p1 = {:.4f}\n'.format(k,n,p1))

kv = np.arange(n+1);
pv = binom.pmf(k=kv,n=n,p=p);
plt.bar(kv, pv)

p2 = binom.cdf(k=k,n=n,p=p);
print('Probability of {:d} or less out of {:d} = p2 = {:.4f}\n'.format(k,n,p2))

p3 = 1-binom.cdf(k=k,n=n,p=p);
print('Probability of {:d} or more out of {:d} = p3 = {:.4f}\n'.format(k+1,n,p3))

p4 = binom.cdf(k=3,n=n,p=p) - binom.cdf(k=1,n=n,p=p);
print('Probability between 2 to 3  = {:.4f}\n'.format(p4))

mu = n*p;  sig = np.sqrt(n*p*(1-p));
print('mean mu = {:.4f}, standard deviation = {:.4f}'.format(mu,sig))
print('usual range {:.4f}, {:.4f} '.format(mu-2*sig, mu+2*sig))
```

Probability of 2 out of 20 = p1 = 0.0988

Probability of 2 or less out of 20 = p2 = 0.9790

Probability of 3 or more out of 20 = p3 = 0.0210

Probability between 2 to 3  = 0.1172

mean mu = 0.6000, standard deviation = 0.7629
usual range -0.9258, 2.1258

![](img/aa8582c786706f354ba20892f12a1da1_103_0.png)

上面的柱状图显示了副作用数量的概率分布。

## 示例

这是一个质量控制的例子。假设一家制造公司生产的所有计算机芯片中约有8%是缺陷品。假设有 $n = 45$ 个（独立）芯片被随机选中；每个芯片要么是缺陷品（$p = 0.08$），要么不是（$1 - p = 1 - 0.08 = 0.92$）。

同样，问题以计算方式展示；我们只提及一个包含阶乘的二项式公式。
4个芯片是缺陷品的概率是多少？

$$P(X = 4) = \frac{45!}{4!41!}0.08^40.92^{41}$$

```python
from scipy.stats import binom; import pandas as pd;
import matplotlib.pyplot as plt; import numpy as np;

n = 45;  p = 0.08; k = 4;
p1 = binom.pmf(k=k,n=n,p=p);
print('Probability of {:d} out of {:d} = p1 = {:.4f}\n'.format(k,n,p1))

kv = np.arange(n+1);
pv = binom.pmf(k=kv,n=n,p=p);
plt.bar(kv, pv)
```

```python
p2 = binom.cdf(k=k,n=n,p=p);
print('Probability of {:d} or less out of {:d} = p2 = {:.4f}\n'.format(k,n,p2))

p3 = 1-binom.cdf(k=k,n=n,p=p);
print('Probability of {:d} or more out of {:d} = p3 = {:.4f}\n'.format(k+1,n,p3))

# 我会在这里添加不同数量缺陷芯片的计算
kv = np.arange(11)
pv = 1-binom.cdf(k=kv,n=n,p=p);
df = pd.DataFrame({'kv':kv,'pv':pv});
print('Probability to get k or more defective chips:')
pd.set_option("display.precision", 4); print(df,'\n')

p4 = binom.cdf(k=9,n=n,p=p) - binom.cdf(k=1,n=n,p=p);
print('Probability between 2 to 9  = {:.4f}\n'.format(p4))

mu = n*p;  sig = np.sqrt(n*p*(1-p));
print('mean mu = {:.4f}, standard deviation = {:.4f}'.format(mu,sig))
print('usual range {:.4f}, {:.4f} '.format(mu-2*sig, mu+2*sig))
```

Probability of 4 out of 45 = p1 = 0.1999

Probability of 4 or less out of 45 = p2 = 0.7098

Probability of 5 or more out of 45 = p3 = 0.2902

Probability to get k or more defective chips:

| kv | pv |
|---|---|
| 0 | 0.9765 |
| 1 | 0.8847 |
| 2 | 0.7090 |
| 3 | 0.4901 |
| 4 | 0.2902 |
| 5 | 0.1476 |
| 6 | 0.0650 |
| 7 | 0.0250 |
| 8 | 0.0084 |
| 9 | 0.0025 |
| 10 | 0.0007 |

Probability between 2 to 9  = 0.8822

mean mu = 3.6000, standard deviation = 1.8199
usual range -0.0398, 7.2398

![](img/aa8582c786706f354ba20892f12a1da1_105_0.png)

同样，上图显示了概率分布。

### 4.3.3 二项分布的正态近似

对于较大的样本量 $n$，二项分布可以用正态分布很好地近似。这也避免了计算可能无法直接放入计算机内存的大阶乘 $n!$，尽管Python的 `binom.pmf()` 和 `binom.cdf()` 即使对于大样本量也能精确计算。

在前面关于缺陷芯片的例子中，样本量并不小，$n = 45$，但分布有点右偏。让我们将样本（批次）量增加到 $n = 300$，那么如下图所示，二项分布看起来完全呈钟形（正态分布）。

```python
from scipy.stats import binom; import pandas as pd;
import matplotlib.pyplot as plt; import numpy as np;

n = 300;  p = 0.08;
kv = np.arange(50);
pv = binom.pmf(k=kv,n=n,p=p);
plt.bar(kv, pv)
```

<BarContainer object of 50 artists>

![](img/aa8582c786706f354ba20892f12a1da1_106_0.png)

当样本量足够大以满足**（成功/失败）条件**时，具有样本量 $n$ 和概率 $p$ 的二项分布 $B(n, p)$ **近似正态**：

$$n \cdot p \geq 10 \quad \text{and} \quad n \cdot (1 - p) \geq 10$$

那么，近似的正态分布与“母体”二项分布具有相同的均值和标准差：

$$\mu = n \cdot p \qquad \sigma = \sqrt{n \cdot p \cdot (1 - p)}$$

回到缺陷芯片问题：
对于 $n = 45$ 和 $p = 0.08$，则

$$n \cdot p = 45 \cdot 0.08 = 3.6 < 10, \quad n \cdot (1 - p) = 45 \cdot 0.92 = 41.4 \geq 10$$

因此成功/失败条件不满足，分布仍然有点偏斜，不应使用正态近似。对于 $n = 300$ 和 $p = 0.08$，条件变为：

$$n \cdot p = 300 \cdot 0.08 = 24 \geq 10, \quad n \cdot (1 - p) = 300 \cdot 0.92 = 276 \geq 10$$

## 二项分布

因此，成功/失败条件得到满足，且分布呈钟形。在这种情况下，正态近似是合适的。

考虑出现30个或更多缺陷芯片的概率。直接使用二项公式，我们得到：

$$P(X \geq 30) = \sum_{k=30}^{300} \frac{300!}{k!(300-k)!} 0.08^k 0.92^{300-k}$$

这无法直接逐项计算。Python的`binom.cdf()`仍然可以给出精确答案，以便与正态近似进行比较。

```python
from scipy.stats import binom, norm; import numpy as np;

# 精确计算
n = 300; p = 0.08;
pb = 1-binom.cdf(k=29,n=n,p=p);
print('Binomial probability 30 or more defective = pb = {:.6f}\n'.format(pb))

# 应用正态近似
print('Success/failure validity check >= 10: n*p,n*(1-p)', n*p,n*(1-p))
mu = n*p; sig = np.sqrt(n*p*(1-p));
print('mean mu = {:.4f}, standard deviation = {:.4f}'.format(mu,sig))

# 不使用连续性校正：
z = (30 - mu)/sig; pn = 1-norm.cdf(z);
print('Standard z = {:.4f}, approx prob pn ={:.4f}'
.format(z,pn))
```

二项概率 30个或更多缺陷 = pb = 0.122641

成功/有效性检查 >= 10: n*p,n*(1-p) 24.0 276.0
均值 mu = 24.0000, 标准差 = 4.6989
标准 z = 1.2769, 近似概率 pn =0.1008

答案有些接近，但这不是一个合理的近似。当我们用连续概率分布近似离散分布时，需要**连续性校正**，即根据需要加上或减去0.5以校正差异。

```python
# 使用连续性校正：
z = (30 -0.5 - mu)/sig; pn = 1-norm.cdf(z);
print('Standardized z = {:.4f}, approximate probability pn ={:.4f}'
.format(z,pn))
```

标准化 z = 1.1705, 近似概率 pn =0.1209

使用连续性校正的近似值更接近精确答案。对于小区间的概率，这种连续性校正甚至更为重要。例如，缺陷芯片数量在25到35之间的概率是多少？

```python
pb = binom.cdf(k=35,n=n,p=p) - binom.cdf(k=24,n=n,p=p);
print('Binomial probability pb = {:.4f}\n'.format(pb))

print('Without the continuity correction:')
z1 = (25 - mu)/sig;
z2 = (35 - mu)/sig;
print('standardized scores: z1 = {:.4f}, z2 = {:.4f}'.format(z1, z2))
pn = norm.cdf(z2)-norm.cdf(z1);
print('approximate probability pn = {:.4f}'.format(pn))

print('\nWith the continuity correction:')
z1 = (25-0.5 - mu)/sig;
z2 = (35+0.5 - mu)/sig;
print('standardized scores: z1 = {:.4f}, z2 = {:.4f}'.format(z1, z2))
pn = norm.cdf(z2)-norm.cdf(z1);
print('approximate probability pn = {:.4f}'.format(pn))
```

二项概率 pb = 0.4359

不使用连续性校正：
标准化分数: z1 = 0.2128, z2 = 2.3410
近似概率 pn = 0.4061

使用连续性校正：
标准化分数: z1 = 0.1064, z2 = 2.4474
近似概率 pn = 0.4504

精确概率更接近使用连续性校正计算出的结果。

## 5 推断统计与比例检验

### 5.1 推断简介

在前面的章节中，我们阐述了统计学和概率论的主要思想。在本章中，我们将从推断统计学的主要主题开始，即从可用的样本数据对整个总体进行推断。

例如，许多民意调查机构（皮尤、盖洛普等）定期进行总统支持率民意调查。随机选择大约1000-2000人的样本。样本比例 $\hat{p}$ 估计真实的总体比例 $p$。考虑一个特定的民意调查，样本量 $n = 1600$，其中660人支持总统的表现。那么样本比例是 $\hat{p} = yes/total = 660/1600 = 0.4125$ - **点估计**。要找到真实的总体比例 $p$，我们必须对，比如说，$N = 250$ *百万*人进行**普查**，这是不现实的。然而，$\hat{p}$ 近似于 $p$。

一个不同大小的随机样本会产生略有不同的样本比例，比如，$\hat{p} = yes/total = 665/1600 = 0.416$。这种点估计值从一个样本到另一个样本的变化由**抽样误差**来量化。请注意，总是假设使用**无偏简单随机抽样**以避免任何系统误差。

为了理解**抽样误差**的行为，让我们用已知的总体支持率 $p = 0.41$ 来模拟其变化。在现实中这是未知的，但为了模拟目的，我们将其设置为这个特定值。

```python
# 样本比例的模拟
import numpy as np; import seaborn as sns
from sklearn.utils import resample
p = 0.41 # 真实的总体比例
N = 250000000; # 总体大小
n = 1600; # 样本大小
numsamples = 20000 # 模拟中的样本数量
numYes = p*N;
numNo = (1-p)*N;
```

```python
print('numYes, numNo = {:.1f}, {:.1f}'.format(numYes, numNo))
possible_entries = np.concatenate((np.repeat(1,numYes), np.repeat(0,numNo)))
pv = np.repeat(0.0,numsamples)  # 样本比例
for j in range(numsamples):
    # 下面的重采样产生一个简单随机样本！！！
    onesample = resample(possible_entries, n_samples=n, replace=True)
    pv[j] = np.sum( onesample == 1) / n

sns.histplot(pv,bins=14)  # 创建样本比例的直方图
pvbar = np.mean(pv); # 样本比例的均值
pvsd1  = np.std(pv,ddof=1);  # 样本比例的标准差
print('pvbar, pvsd1 = {:.4f}, {:.4f}'.format(pvbar, pvsd1))
```

numYes, numNo = 102500000.0, 147500000.0
pvbar, pvsd1 = 0.4101, 0.0123

![](img/aa8582c786706f354ba20892f12a1da1_110_0.png)

从上图可以看出，样本比例的分布（**抽样分布**）是对称的钟形（*正态分布*）。该分布的中心（*均值*）几乎与真实的总体比例 $p = 0.41$ 相同。抽样分布的离散程度（其标准差）称为**标准误 SE**，也已计算出来。实际上只从总体中抽取了一个样本，因此这样的抽样分布并未被观察到，但它提供了关于点估计性质的宝贵信息。

如果取一个较小的样本量 $n = 400$，抽样分布仍然是钟形的，并且以相同的真实总体比例为中心，但分布更加分散，如下图所示。

```python
# 样本比例的模拟
import numpy as np; import seaborn as sns
from sklearn.utils import resample
p = 0.41   # 真实的总体比例
N = 250000000; # 总体大小
n = 400; # 样本大小
numsamples = 20000 # 模拟中的样本数量
numYes = p*N;
numNo = (1-p)*N;
print('numYes, numNo = {:.1f}, {:.1f}'.format(numYes, numNo))
possible_entries = np.concatenate((np.repeat(1,numYes), np.repeat(0,numNo)))
pv = np.repeat(0.0,numsamples)  # 样本比例
for j in range(numsamples):
    # 下面的重采样产生一个简单随机样本！！！
    onesample = resample(possible_entries, n_samples=n, replace=True)
    pv[j] = np.sum( onesample == 1) / n

sns.histplot(pv,bins=14)   # 创建样本比例的直方图
pvbar = np.mean(pv); # 样本比例的均值
pvsd1  = np.std(pv,ddof=1);  # 样本比例的标准差
print('pvbar, pvsd1 = {:.4f}, {:.4f}'.format(pvbar, pvsd1))
```

numYes, numNo = 102500000.0, 147500000.0
pvbar, pvsd1 = 0.4101, 0.0247

![](img/aa8582c786706f354ba20892f12a1da1_111_0.png)

标准误大约是 $n = 1600$ 样本量所得结果的两倍。然而，如果样本量非常小 $n = 25$，且真实比例 $p = 0.1$ 比0.41更远离0.5，那么得到的抽样分布是右偏的（不是钟形），如下图所示：

```python
# 样本比例的模拟
import numpy as np; import seaborn as sns
from sklearn.utils import resample
p = 0.10   # 真实的总体比例
N = 250000000; # 总体大小
n = 25; # 样本大小
numsamples = 20000 # 模拟中的样本数量
numYes = p*N;
numNo = (1-p)*N;
print('numYes, numNo = {:.1f}, {:.1f}'.format(numYes, numNo))
possible_entries = np.concatenate((np.repeat(1,numYes), np.repeat(0,numNo)))
pv = np.repeat(0.0,numsamples)  # 样本比例
for j in range(numsamples):
    # 下面的重采样产生一个简单随机样本！！！
    onesample = resample(possible_entries, n_samples=n, replace=True)
    pv[j] = np.sum( onesample == 1) / n

sns.histplot(pv,bins=10)   # 创建样本比例的直方图
pvbar = np.mean(pv); # 样本比例的均值
pvsd1  = np.std(pv,ddof=1);  # 样本比例的标准差
print('pvbar, pvsd1 = {:.4f}, {:.4f}'.format(pvbar, pvsd1))
```

numYes, numNo = 25000000.0, 225000000.0
pvbar, pvsd1 = 0.0999, 0.0598

![](img/aa8582c786706f354ba20892f12a1da1_112_0.png)

## 推断简介

上述模拟证实了中心极限定理：

**比例的中心极限定理：**
假设观测值相互独立，且样本量足够大以满足**成功/失败**条件：$np \geq 10$ 且 $n(1-p) \geq 10$，则样本比例 $\hat{p}$ 服从均值为 $\mu_{\hat{p}} = p$、标准差（**标准误**）为 $SE_{\hat{p}} = \sqrt{\frac{p(1-p)}{n}}$ 的正态分布。

首先，让我们验证上述示例是否满足该中心极限定理的条件：
1.  $n = 1600, p = 0.41 \implies np = 656 \geq 10, n(1-p) = 944 \geq 10$
2.  $n = 400, p = 0.41 \implies np = 164 \geq 10, n(1-p) = 236 \geq 10$
3.  $n = 25, p = 0.10 \implies np = 2.5 < 10, n(1-p) = 22.5 \geq 10$

因此，对于前两次模拟，中心极限定理的条件成立，正态分布是一个有效的近似，但在第三种情况下条件不成立，且分布呈右偏。个体观测值的独立性必须成立，并且可以通过例如从总体中进行简单随机抽样（样本量小于总体的10%）来确保。在样本量 $n$ 超过总体规模 $N$ 的10%这种不太可能发生的情况下，标准误必须乘以一个**有限总体修正因子** $\sqrt{\frac{N-n}{N-1}}$，当 $n < 0.1N$ 时，该因子非常接近1。

让我们将第一次模拟（$n = 1600$）的结果与中心极限定理的预测进行比较。在模拟中 $p = 0.41$；因此，对应的正态分布均值和标准误为：

$\mu = p = 0.41 \quad \text{且} \quad SE = \sqrt{\frac{p(1-p)}{n}} = \sqrt{\frac{0.41(1-0.41)}{1600}} \approx 0.0123$

理论标准误与模拟标准误0.0122非常接近。

实际上，真实的总体比例 $p$ 是未知的。假设进行了一次 $n = 1600$ 的民意调查，有 $x = 675$ 名参与者认可总统的表现，因此样本比例 $\hat{p} = 675/1600 \approx 0.422$。由于真实的总体比例 $p$ 未知，我们无法检验成功/失败条件，因此**用样本比例 $\hat{p}$ 代替**：
$np \approx n\hat{p} = 1600 \cdot 0.422 = 675.2 \geq 10$
$n(1-p) \approx n(1-\hat{p}) = 1600 \cdot (1-0.422) = 924.8 \geq 10$

因此，样本比例近似服从均值和标准误如下的正态分布：

$\mu = 0.422 \quad SE = \sqrt{\frac{p(1-p)}{n}} \approx \sqrt{\frac{\hat{p}(1-\hat{p})}{n}} = \sqrt{\frac{0.422(1-0.422)}{1600}} = 0.01235$

该标准误与使用精确值 $p = 0.41$ 计算出的结果极其接近。

## 5.2 比例的置信区间

从上一节我们知道，样本比例服从以真实总体比例为中心的正态分布。样本比例自然地在不同样本之间变化，因此，一个合理值的范围（**置信区间**）比单个样本估计值能更好地描述真实总体比例。这就像用网捕鱼，而不是试图用矛去刺鱼。

假设中心极限定理的条件得到满足，$\hat{p}$ 服从均值和标准差（称为标准误）如下的正态分布：
$\mu = \hat{p}$ 且 $SE = \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$。

请注意，未知的真实总体比例 $p$ 已被其样本比例近似值 $\hat{p}$ 所取代。

我们知道，对于正态分布，95%的数据位于均值周围约1.96个标准差范围内，如下图所示。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm
xv = np.arange(-4, 4, 0.01)
plt.plot(xv, norm.pdf(xv, 0, 1))
px=np.arange(-1.96,1.96,0.01)
plt.fill_between(px,norm.pdf(px,0,1),color='r')
plt.text(-3.6,0.03,"0.025"); plt.text(3.2,0.03,"0.025")
```

[ ]: Text(3.2, 0.03, '0.025')

![](img/aa8582c786706f354ba20892f12a1da1_114_0.png)

因此，区间：

$点估计值 \pm 1.96 \cdot SE = \hat{p} \pm 1.96 \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$

以95%的确定性包含真实总体比例 $p$ —— **95%置信区间 (CI)**。

为了更好地理解置信区间，我们进行了100次此类置信区间的模拟，如下图所示。每个区间都有一个略有不同的中心 $\hat{p}$ 和略有不同的长度，但大约95%的区间包含真实总体比例 $p$。因此，如果重复选择简单随机样本并计算置信区间的程序，预计大约95%的最终置信区间将包含真实总体比例。

少数置信区间不包含真实总体比例，但这*并不*使理论失效。这是自然抽样变异性的体现。正如一些观测值自然地出现在距离均值超过1.96个标准差的地方，类似地，一些点估计值自然地离真实比例更远。置信区间给出了一个合理的值范围。其之外的值是不太合理的（可能性小得多），但并非不可能！

```python
# 模拟样本比例
import numpy as np; import seaborn as sns
from sklearn.utils import resample; import matplotlib.pyplot as plt
p0 = 0.41   # 真实总体比例
N = 250000000; # 总体规模
n = 1600; # 样本量
numsamples = 100 # 模拟中的样本数量
numYes = p0*N;
numNo = (1-p0)*N;
numin = 0;  #  包含p的区间数量
# print('numYes, numNo = ', numYes, numNo)
possible_entries = np.concatenate((np.repeat(1,numYes), np.repeat(0,numNo)))
CIL = np.repeat(0.0,numsamples);  CIR = np.repeat(0.0,numsamples);
_, ax = plt.subplots(1, 1, figsize=(6, 8))
for j in range(numsamples):
    # 下面的重采样产生一个简单随机样本！！！
    onesample = resample(possible_entries, n_samples=n, replace=True)
    phat = np.sum( onesample == 1) / n
    SE = np.sqrt(phat*(1-phat)/n)
    CIL[j] = phat - 1.96*SE
    CIR[j] = phat + 1.96*SE
    if (p0 > CIL[j] and p0 < CIR[j]):
        # 区间包含p
        numin = numin + 1
        ax.errorbar(phat, j, lolims=True, xerr=1.96*SE, yerr=0.0, linestyle='', c='black')
    else:
        # 区间不包含p
        ax.errorbar(phat, j, lolims=True, xerr=1.96*SE, yerr=0.0, linestyle='', c='red')

ax.axvline(p0, color='darkorange')
print('Proportion inside = ', numin/numsamples)
```

Proportion inside = 0.97

![](img/aa8582c786706f354ba20892f12a1da1_116_0.png)

## 比例的置信区间

## 示例

抽取一个 $n = 1600$ 名随机选择的选民样本，其中 $x = 675$ 人认可总统的表现。构建并解释总体比例的95%置信区间。

```python
import numpy as np; from scipy.stats import norm; import pandas as pd
alpha = 0.05 # 对应于95%置信水平的误差水平
x = 675; # "是"的数量
n = 1600; # 样本量
phat = x/n  # 样本比例
print('success/failure conditions  n*phat, n*(1-phat) <=10?? ', n*phat, n*(1-phat))
SE = np.sqrt(phat*(1-phat)/n);   # 标准误
zstar = norm.ppf(1-alpha/2);     # z临界值
MarginErr = zstar*SE;  # 误差范围
CIL = phat - MarginErr;   CIR = phat + MarginErr;
df = pd.DataFrame({'phat':phat,'SE':SE,'zstar':zstar, \
                   'MarginErr':MarginErr,'CIL':CIL,'CIR':CIR},index=[0]);
pd.set_option("display.precision", 4); print(df,'\n')
```

success/failure conditions  n*phat, n*(1-phat) <=10??  675.0 925.0
      phat      SE  zstar  MarginErr     CIL     CIR
0  0.4219  0.0123   1.96     0.0242  0.3977  0.4461

解释是：我们有95%的信心认为，实际认可总统表现的美国选民比例在 $CIL = 0.400$ 和 $CIR = 0.446$ 之间。

### 5.2.1 一般置信区间

最常见的置信水平是95%，但可以使用任何置信水平 $1 - \alpha$（相当于 $\alpha$ 水平的误差）。下图显示了标准正态曲线上90%、95%和99%的置信水平区域。

```python
import numpy as np;  import matplotlib.pyplot as plt
from scipy.stats import norm;  import pandas as pd
fig, axs = plt.subplots(3, 1, figsize=(6, 9), sharey=True)
xv = np.arange(-4, 4, 0.01)
ConfLevel = np.array([0.9,0.95,0.99])
alpha = 1-ConfLevel
zstar = norm.ppf(1-alpha/2);
df = pd.DataFrame({'ConfLevel':ConfLevel,'alpha':alpha,'zstar':zstar});

axs[0].plot(xv, norm.pdf(xv, 0, 1))
px=np.arange(-zstar[0],zstar[0],0.01)
axs[0].fill_between(px,norm.pdf(px,0,1),color='r')
axs[0].text(-3.6,0.03,"0.05"); axs[0].text(3.2,0.03,"0.05")

axs[1].plot(xv, norm.pdf(xv, 0, 1))
px=np.arange(-zstar[1],zstar[1],0.01)
axs[1].fill_between(px,norm.pdf(px,0,1),color='r')
```

## 比例的置信区间

对于任意临界值 $z^*$，**通用置信区间**为：

$$点估计值 \pm z^* \cdot SE = \hat{p} \pm z^* \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$

随着置信水平的提高，中间置信区域的面积增大，因此对应的**临界 $z^*$ 值**增大，区间变得更宽。于是，我们更有把握，但把握的是一个更宽的区间。再次用钓鱼来类比：为了更确定能捕到鱼，必须使用更宽的网（**权衡关系**）。

书写置信区间的最佳方式是使用**误差范围** $e$：

$$e = z^* \cdot SE = z^* \sqrt{\frac{\hat{p}(1-\hat{p})}{n}} \quad \Rightarrow \quad CI = \hat{p} \pm e$$

临界值 $z^*$ 的确定方式是，使得标准正态分布 $N(0, 1)$ 下 $-z^*$ 和 $z^*$ 之间的面积对应于置信水平。标准水平对应的这些 $z^*$ 值在下面的 Python 代码中给出。

```python
import numpy as np; from scipy.stats import norm; import pandas as pd
ConfLevel = np.array([0.9,0.95,0.99])  # confidence level
alpha = 1-ConfLevel  # error level corresponding to confidence level
x = 675; # number of Yes
n = 1600; # sample size
phat = x/n  # sample proportion
print('sample proportion phat = ', x ,'/',n,'=',phat)
print('success/failure conditions  n*phat, n*(1-phat) <=10?? ', n*phat, n*(1-phat))
SE = np.sqrt(phat*(1-phat)/n);   # standard error
print('Standard error = sqrt(phat*(1-phat)/n) = ',SE)
zstar = norm.ppf(1-alpha/2);     # z critical
MarginErr = zstar*SE;  # margin of error
CIL = phat - MarginErr;   CIR = phat + MarginErr;
df = pd.DataFrame({'ConfLevel':ConfLevel,'alpha':alpha,'zstar':zstar,'SE':SE,
                   'e':MarginErr,'phat':phat,'CIL':CIL,'CIR':CIR});
pd.set_option("display.precision", 4); df
```

sample proportion phat =  675 / 1600 = 0.421875
success/failure conditions  n*phat, n*(1-phat) <=10??  675.0 925.0
Standard error = sqrt(phat*(1-phat)/n) =  0.012346469241624303

| ConfLevel | alpha | zstar | SE | e | phat | CIL | CIR |
|---|---|---|---|---|---|---|---|
| 0 | 0.90 | 0.10 | 1.6449 | 0.0123 | 0.0203 | 0.4219 | 0.4016 | 0.4422 |
| 1 | 0.95 | 0.05 | 1.9600 | 0.0123 | 0.0242 | 0.4219 | 0.3977 | 0.4461 |
| 2 | 0.99 | 0.01 | 2.5758 | 0.0123 | 0.0318 | 0.4219 | 0.3901 | 0.4537 |

上表逐列展示了每个置信水平的所有步骤。无论置信水平如何，样本比例 $\hat{p} = \frac{x}{n} = \frac{675}{1600} \approx 0.422$ 和标准误 $SE = \sqrt{\frac{\hat{p}(1-\hat{p})}{n}} \approx \sqrt{\frac{0.422(1-0.422)}{1600}} \approx 0.0123$ 都是相同的。误差范围是乘积 $e = z^* \cdot SE$，它随着置信水平的提高而增加。置信区间是 $\hat{p} \pm e$，随着置信水平的提高变得越来越宽。

在解释置信区间时存在一些常见错误。首先，上述置信区间适用于*全体美国选民的总体比例*。置信区间**不能**预测来自另一个样本的样本比例！例如，如果收集另一个1600名选民的随机样本，那么说前一个例子中获得的区间 (39.01%, 45.37%) 有99%的机会包含一个新的样本比例，这种说法是*错误的*。此外，最好避免使用不正确的语言，暗示真实总体比例有，比如说，99%的机会*落入*上述置信区间内。真实总体比例是一个固定数字——它不会变化。相反，置信区间是可变的，并且有机会包含（捕获）真实总体比例。

## 5.2.2 比例置信区间的更多示例

## 示例

一家公司声称其产品中只有约8%是次品。随机抽取了 $n = 100$ 个样本，发现其中 $x = 10$ 个是次品。构建90%、95%和99%的置信区间并解释结果。

编写一个Python通用函数来一次性计算所有置信区间要高效得多。

```python
def OneProportionCI(x,n,ConfidenceLevels):
    import numpy as np; from scipy.stats import norm; import pandas as pd
    import matplotlib.pyplot as plt
    print('One Proportion Confidence Interval function')
    print('Number of successes x = ', x)
    print('Sample size n = ', n)
    print('Confidence Levels',ConfidenceLevels)

    phat = x/n; phat  # sample proportion
    print('sample proportion phat = {:.2f}/{:d} = {:.4f}'.format(x,n,phat))

    ConfLevel = np.array(ConfidenceLevels)  # confidence level
    alpha = 1-ConfLevel  # error level corresponding to confidence level
    print('success/failure: n*phat = {:.3f}, n*(1-phat) = {:.3f}  <=10?? '
          .format(n*phat, n*(1-phat)))
    SEci = np.sqrt(phat*(1-phat)/n);   # standard error for CI
    print('Standard Error = SEci =sqrt(phat*(1-phat)/n) =')
    print('       sqrt({:.4f}*(1-{:.4f})/{:d}) = {:.4f}'.
          format(phat,phat,n,SEci))
    zstar = norm.ppf(1-alpha/2);     # z critical
    MarginErr = zstar*SEci;  # margin of error
    CIL = phat - MarginErr;   CIR = phat + MarginErr;
    df = pd.DataFrame({'ConfLevel':ConfLevel,'zstar':zstar,'SEci':SEci,
            'MarginErr':MarginErr,'phat':phat,'CIL':CIL,'CIR':CIR});
    pd.set_option("display.precision", 4); print(df,'\n')

OneProportionCI(x=10,n=100,ConfidenceLevels=[0.9,0.95,0.99])
```

```
One Proportion Confidence Interval function
Number of successes x = 10
Sample size n = 100
Confidence Levels [0.9, 0.95, 0.99]
sample proportion phat = 10.00/100 = 0.1000
success/failure: n*phat = 10.000, n*(1-phat) = 90.000 <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
sqrt(0.1000*(1-0.1000)/100) = 0.0300
ConfLevel zstar SEci MarginErr phat CIL CIR
0 0.90 1.6449 0.03 0.0493 0.1 0.0507 0.1493
1 0.95 1.9600 0.03 0.0588 0.1 0.0412 0.1588
2 0.99 2.5758 0.03 0.0773 0.1 0.0227 0.1773
```

最常见的95%置信区间包含了公司声称的8%次品比例，因此*没有理由拒绝公司的说法*。事实上，在这种情况下，所有常见置信水平产生的区间都包含了声称的8%。

## 示例

为了评估一种新药的疗效，随机抽取了 $n = 159$ 名患者，其中86%的人对该药有效。该公司声称其有效率至少为80%。构建90%、95%和99%的置信区间并解释结果。

在这种情况下，没有给出药物有效的实际人数，而是一个百分比——86%。因此，需要通过 $x = 0.86 \cdot 159$ 来计算。

$\hat{p} = \frac{x}{n} \Rightarrow x = \hat{p} \cdot n$

```python
OneProportionCI(x=0.86*159,n=159,ConfidenceLevels=[0.9,0.95,0.99])
```

```
One Proportion Confidence Interval function
Number of successes x = 136.74
Sample size n = 159
Confidence Levels [0.9, 0.95, 0.99]
sample proportion phat = 136.74/159 = 0.8600
success/failure: n*phat = 136.740, n*(1-phat) = 22.260 <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
sqrt(0.8600*(1-0.8600)/159) = 0.0275
ConfLevel zstar SEci MarginErr phat CIL CIR
0 0.90 1.6449 0.0275 0.0453 0.86 0.8147 0.9053
1 0.95 1.9600 0.0275 0.0539 0.86 0.8061 0.9139
2 0.99 2.5758 0.0275 0.0709 0.86 0.7891 0.9309
```

## 5.3 比例的假设检验

90%和95%的置信区间完全高于80%，证实了公司的说法，但99%的置信区间则不然。因此，置信水平的选择会产生影响。置信水平的选择*没有对错之分*；这是一个由成本效益分析指导的主观决定。如果市场上已有成熟的药物，可能需要更高的99%置信水平。另一方面，如果根本没有药物，或许应该使用90%的置信水平，以给这种药物更多机会。

## 示例

一项针对美国成年人的民意调查发现，在310名共和党人中，有26%支持一项通用的“国家健康计划”。一位政治家声称，超过1/3的共和党人支持这样的计划。构建标准置信区间并解释结果。

```
[ ]: OneProportionCI(x=310*0.26,n=310,ConfidenceLevels=[0.9,0.95,0.99])
```

```
One Proportion Confidence Interval function
Number of successes x = 80.60000000000001
Sample size n = 310
Confidence Levels [0.9, 0.95, 0.99]
sample proportion phat = 80.60/310 = 0.2600
success/failure: n*phat = 80.600, n*(1-phat) = 229.400 <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
sqrt(0.2600*(1-0.2600)/310) = 0.0249
ConfLevel zstar SEci MarginErr phat CIL CIR
0 0.90 1.6449 0.0249 0.0410 0.26 0.2190 0.3010
1 0.95 1.9600 0.0249 0.0488 0.26 0.2112 0.3088
2 0.99 2.5758 0.0249 0.0642 0.26 0.1958 0.3242
```

最常见的95%置信区间远低于1/3 ≈ 0.3333 = 33.33%；因此，该说法可能被拒绝。事实上，在这种情况下，所有常见的置信水平产生的置信区间都低于所声称的1/3。

在许多情况下，关于总体的声明需要一个具有预定义确定性的直接答案，这就需要一个**假设检验框架**。我们将通过一个例子来介绍它。

## 示例

一位政治家声称，民众对州长实施两届任期限制持无所谓态度（50%支持，50%不支持）。对*n* = 1200名可能的选民进行了民意调查，该请求因被视为高风险而被拒绝
The request was rejected because it was considered high risk

## 5.3.1 更多比例假设检验示例

## 示例

一家公司声称其产品中只有约9%是次品。随机抽取了120件产品，发现其中14件是次品。在5%的显著性水平下检验该公司的声明。

**H0 : p = 0.09（公司声明 - 假设为真）。**
**H1 : p ≠ 0.09（与公司声明不符）。**

```
[ ]: OneProportionTest(x=14,n=120,p0=0.09,ConfidenceLevels=[0.9,0.95,0.99])
```

```
One Proportion Test function
Number of successes x = 14
Sample size n = 120
Null hypothesis claimed proportion p0 = 0.09
Confidence Levels [0.9, 0.95, 0.99]

H0: p = p0
H1: p not p0 or one-sided test

sample proportion phat = 14.00/120 = 0.1167
Hypothesis Testing Approach:
success/failure: n*p0 = 10.8000, n*(1-p0) = 109.2000 <=10??
Standard Error = SE =sqrt(p0*(1-p0)/n) =
sqrt(0.0900*(1-0.0900)/120) = 0.0261
Standardized z = (phat-p0)/SE = (0.1167-0.0900)/0.0261=1.0207
P-values: 2-sided = 0.3073751089, 1-sided =0.1536875545

Confidence Interval Approach:

success/failure: n*phat = 14.000, n*(1-phat) = 106.000 <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
sqrt(0.1167*(1-0.1167)/120 = 0.0293 )
ConfLevel zstar SEci MarginErr phat CIL CIR
0 0.90 1.6449 0.0293 0.0482 0.1167 0.0685 0.1649
1 0.95 1.9600 0.0293 0.0574 0.1167 0.0592 0.1741
2 0.99 2.5758 0.0293 0.0755 0.1167 0.0412 0.1922
```

## 比例的假设检验

该假设检验试图推断样本比例 $\hat{p} = 0.117$ 是否与 H0: $p_0 = 0.09$ 存在显著差异。此零值 $p_0$ 用于检验中心极限定理（CLT）的假设。假设产品样本是简单随机样本，因此观测值是*独立的*。此外，上述代码显示 $n \cdot p_0 \geq 10$ 且 $n \cdot (1 - p_0) \geq 10$，因此成功/失败条件得到满足。因此，$\hat{p}$ 的抽样分布（**零分布**）是**正态的**，其均值和标准差由 $\mu = p_0$ 和 $SE = \sqrt{\frac{p_0(1-p_0)}{n}}$ 给出（见上述代码）。

**p值**是在此钟形正态零分布下，观察到样本比例 $\hat{p}$ 或更极端情况的概率。与观测到的 $\hat{p}$ 对应的 z 值为：

$$z = \frac{\hat{p} - p_0}{SE} = \frac{0.117 - 0.09}{0.026} = 1.021$$

备择假设 $H1 : p \neq p_0$ 是双侧的，因此两侧尾部概率之和为 p值 = 0.3073751 > 0.05 = $\alpha$。因此，*没有*足够的证据拒绝初始假设 H0: $p = p_0$ - 没有理由拒绝公司的声明。

此外，从置信区间方法来看，我们有95%的把握（对应5%的显著性误差率）认为真实总体比例在5.92%到17.41%之间，该区间包含了声明的 H0: $p = 0.09$。这证实了*不*拒绝 H0 的结论。

## 示例

某国约7%的人口是左撇子。其余是右撇子，约1%是双手灵巧者（无优势手）。在某地区随机抽取了300名儿童，其中32名是左撇子。这些数据是否提供了证据表明该地区儿童的7%比例不准确？使用更严格的1%显著性水平。

**H0** : $p = 0.07$（标准比例 - **假设为真**）。
**H1** : $p \neq 0.07$（非标准比例）。

```
[ ]: OneProportionTest(x=32,n=300,p0=0.07,ConfidenceLevels=[0.9,0.95,0.99])
```

```
One Proportion Test function
Number of successes x = 32
Sample size n = 300
Null hypothesis claimed proportion p0 = 0.07
Confidence Levels [0.9, 0.95, 0.99]

H0: p = p0
H1: p not p0 or one-sided test

sample proportion phat = 32.00/300 = 0.1067
Hypothesis Testing Approach:
success/failure: n*p0 = 21.0000, n*(1-p0) = 279.0000 <=10??
Standard Error = SE =sqrt(p0*(1-p0)/n) =
sqrt(0.0700*(1-0.0700)/300) = 0.0147
Standardized z = (phat-p0)/SE = (0.1067-0.0700)/0.0147=2.4891
P-values: 2-sided = 0.0128068551, 1-sided =0.0064034276

Confidence Interval Approach:

success/failure: n*phat = 32.000, n*(1-phat) = 268.000 <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
sqrt(0.1067*(1-0.1067)/300 = 0.0178 )
```

| ConfLevel | zstar | SEci | MarginErr | phat | CIL | CIR |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.6449 | 0.0178 | 0.0293 | 0.1067 | 0.0774 | 0.1360 |
| 1 | 0.95 | 1.9600 | 0.0178 | 0.0349 | 0.1067 | 0.0717 | 0.1416 |
| 2 | 0.99 | 2.5758 | 0.0178 | 0.0459 | 0.1067 | 0.0608 | 0.1526 |

该假设检验试图推断样本比例 $\hat{p} = 0.107$ 是否与 H0: $p_0 = 0.07$ 存在显著差异。此零值 $p_0$ 用于检验中心极限定理（CLT）的假设。假设儿童样本是简单随机样本，因此观测值是*独立的*。此外，上述代码显示 $n \cdot p_0 \ge 10$ 且 $n \cdot (1 - p_0) \ge 10$，因此成功/失败条件得到满足。因此，$\hat{p}$ 的抽样分布（**零分布**）是正态的，其均值和标准差由 $\mu = p_0$ 和 $SE = \sqrt{\frac{p_0(1-p_0)}{n}}$ 给出（见上述代码和图表）。

## 比例的假设检验

**p值**是在此钟形正态零分布下，观察到样本比例 $\hat{p}$ 或更极端情况的概率。

与观测到的 $\hat{p}$ 对应的 z 值为：

$$z = \frac{\hat{p} - p_0}{SE} = \frac{0.107 - 0.07}{0.015} = 2.489$$

备择假设 $H1 : p \neq p_0$ 是双侧的，因此两侧尾部概率之和为 p值 = 0.0128069 > 0.01 = $\alpha$。因此，*没有*足够的证据拒绝初始假设 H0: $p = p_0$ - 没有理由拒绝零假设。但请注意，如果我们使用通常的 $\alpha = 0.05$ 水平，我们本应拒绝 H0。

此外，从置信区间方法来看，我们有99%的把握（对应1%的显著性误差率）认为真实总体比例在6.08%到15.26%之间，该区间包含了声明的 H0: $p = 0.07$。这证实了我们不拒绝 H0 的结论。再次注意，在95%水平下，置信区间在7.17%到14.16%之间，不包含 H0: $p = 0.07$，这本会导致拒绝 H0。

到目前为止，只考虑了双侧假设检验。通常事先不知道数据会落在哪一边，因此这是一种更安全、更保守的方法（医学研究通常是双侧的）。单侧假设可能会*忽略支持相反结论的数据*，但单侧检验仍然相当常见。以下是一个示例。

## 示例

一个学区声称**至少**有80%的学生通过了SAT考试。州教育委员会需要核实他们的声明。在随机抽取的200名学生中，有149人通过。在5%的误差水平下进行检验。

上面编写的Python函数对于单侧检验无需任何更改，因为它总是同时打印双侧和单侧p值（单侧p值只是双侧的一半）。然而，解释方式发生了变化。

问题表述中的“至少”意味着一个**单侧检验**，州委员会试图驳斥学区的声明，因此备择假设在左侧。单侧检验是驳斥还是支持声明，这是一个有些微妙但重要的决定。

**H0 : $p = 0.80$（学区声明 - 假设为真）。**
**H1 : $p < 0.80$（试图驳斥他们的声明）。**

```
[ ]: OneProportionTest(x=149,n=200,p0=0.80,ConfidenceLevels=[0.9,0.95,0.99])
```

```
One Proportion Test function
Number of successes x = 149
Sample size n = 200
Null hypothesis claimed proportion p0 = 0.8
Confidence Levels [0.9, 0.95, 0.99]

H0: p = p0
H1: p not p0 or one-sided test

sample proportion phat = 149.00/200 = 0.7450
Hypothesis Testing Approach:
success/failure: n*p0 = 160.0000, n*(1-p0) = 40.0000 <=10??
Standard Error = SE =sqrt(p0*(1-p0)/n) =
sqrt(0.8000*(1-0.8000)/200) = 0.0283
Standardized z = (phat-p0)/SE = (0.7450-0.8000)/0.0283=-1.9445
P-values: 2-sided = 0.0518299272, 1-sided =0.0259149636
```

置信区间方法：

```
success/failure: n*phat = 149.000, n*(1-phat) = 51.000 <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
sqrt(0.7450*(1-0.7450)/200 = 0.0308 )
```

| ConfLevel | zstar | SEci | MarginErr | phat | CIL | CIR |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.6449 | 0.0308 | 0.0507 | 0.745 | 0.6943 | 0.7957 |
| 1 | 0.95 | 1.9600 | 0.0308 | 0.0604 | 0.745 | 0.6846 | 0.8054 |
| 2 | 0.99 | 2.5758 | 0.0308 | 0.0794 | 0.745 | 0.6656 | 0.8244 |

该假设检验试图推断样本比例 $\hat{p} = 0.745$ 是否显著**低于** H0: $p_0 = 0.80$。此零值 $p_0$ 用于检验中心极限定理（CLT）的假设。假设学生样本是简单随机样本，因此观测值是*独立的*。此外，上述代码显示 $n \cdot p_0 \geq 10$ 且 $n \cdot (1 - p_0) \geq 10$，因此成功/失败条件得到满足。因此，$\hat{p}$ 的抽样分布（**零分布**）是**正态的**，其均值和标准差由 $\mu = p_0$ 和 $SE = \sqrt{\frac{p_0(1-p_0)}{n}}$ 给出（见上述代码）。

**p值**是在此钟形正态零分布下，观察到样本比例 $\hat{p}$ 或更极端情况（向左）的概率。

与观测到的 $\hat{p}$ 对应的 $z$ 值为：

## 比例的假设检验

$$z = \frac{\hat{p} - p_0}{SE} = \frac{0.745 - 0.8}{0.028} = -1.944$$

备择假设 H1: $p < 0.80$ 是单侧的，因此只有左侧尾部区域给出 p 值 = 0.025915 < 0.05 = $\alpha$。因此，州官员可以拒绝该区的声明。我的代码同时提供了双侧和单侧 p 值。如果进行双侧检验，则 p 值 = 0.0518299 > 0.05，因此我们将无法拒绝 H0。

请注意，单侧检验实际上使犯错的机会加倍。
如果 $\hat{p} < p_0$，单侧备择假设 H1: $p < p_0$ 意味着零分布下尾 5% 区域内的任何观测值都会拒绝 H0。
如果 $\hat{p} > p_0$，单侧备择假设 H1: $p > p_0$ 意味着零分布上尾 5% 区域内的任何观测值都会拒绝 H0。
然而，如果 H0 实际上是正确的，那么现在有 10% 的概率落在两个尾部之一，而不是 5%。

之前介绍的置信区间方法总是双侧的，因此置信水平必须调整为 $1 - 2\alpha = 0.90$，而不是 $1 - \alpha = 0.95$。因此，我们有 90% 的把握（10% 的显著性误差）认为区间 (69.43%, 79.57%) 包含真实的总体比例。该区间不包含声称的 H0: $p = 0.80$，这证实了拒绝 H0。请注意，95% 置信区间 (68.46%, 80.54%) 包含了声称的 H0: $p = 0.8$，因此结论会相反。这突显了单侧检验在预设左或右方向之外，还存在上述精度损失的困难。

请注意，如果，比如说，有 165 名学生通过了测试，那么 $\hat{p} = 165/200 = 0.825 > 0.80$。因此，$\hat{p}$ 已经与备择假设 $H1 : p < 0.80$ 相反；因此继续计算是没有意义的——数据支持 H0。只有因为实际的 $\hat{p} = 149/200 = 0.745 < 0.80$，继续计算才有意义。

此外，如果样本比例低于声称的 80%，那么问题就变成了它是否显著低于。例如，假设 $\hat{p} = \frac{155}{200} = 0.775 < 0.80$，那么代码和下面的图给出了一个非常大的 p 值，我们无法拒绝 H0。因此，$\hat{p}$ 不仅要低于 0.80，还必须足够低才能拒绝它。

```
[ ]: OneProportionTest(x=155,n=200,p0=0.80,ConfidenceLevels=[0.9,0.95,0.99])
```

```
One Proportion Test function
Number of successes x = 155
Sample size n = 200
Null hypothesis claimed proportion p0 = 0.8
Confidence Levels [0.9, 0.95, 0.99]

H0: p = p0
H1: p not p0 or one-sided test
sample proportion phat = 155.00/200 = 0.7750
Hypothesis Testing Approach:
success/failure: n*p0 = 160.0000, n*(1-p0) = 40.0000 <=10??
Standard Error = SE =sqrt(p0*(1-p0)/n) =
sqrt(0.8000*(1-0.8000)/200) = 0.0283
Standardized z = (phat-p0)/SE = (0.7750-0.8000)/0.0283=-0.8839
P-values: 2-sided = 0.3767591178, 1-sided =0.1883795589

Confidence Interval Approach:

success/failure: n*phat = 155.000, n*(1-phat) = 45.000 <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
sqrt(0.7750*(1-0.7750)/200) = 0.0295
```

| 置信水平 | z星 | SEci | 误差范围 | phat | CIL | CIR |
|---|---|---|---|---|---|---|
| 0.90 | 1.6449 | 0.0295 | 0.0486 | 0.775 | 0.7264 | 0.8236 |
| 0.95 | 1.9600 | 0.0295 | 0.0579 | 0.775 | 0.7171 | 0.8329 |
| 0.99 | 2.5758 | 0.0295 | 0.0761 | 0.775 | 0.6989 | 0.8511 |

![](img/aa8582c786706f354ba20892f12a1da1_132_0.png)

下一个例子也是单侧的，旨在说明如何证实而非反驳假设。

## 示例

假设从一所顶尖州立大学随机抽取了 1000 名学生，其中 629 名来自本州。我们能否在 5% 的显著性水平下得出结论：**超过 60%** 的学生是本州学生？

**H0 : p = 0.60 (假设为真)。**
**H1 : p > 0.60**
检验再次是单侧的。然而，这一次，我们不是要反驳 H0，而是试图证实它。

```
[ ]: OneProportionTest(x=629,n=1000,p0=0.60,ConfidenceLevels=[0.9,0.95,0.99])
```

```
One Proportion Test function
Number of successes x = 629
Sample size n = 1000
Null hypothesis claimed proportion p0 = 0.6
Confidence Levels [0.9, 0.95, 0.99]

H0: p = p0
H1: p not p0  or one-sided test

sample proportion phat = 629.00/1000 = 0.6290
Hypothesis Testing Approach:
success/failure: n*p0 = 600.0000, n*(1-p0) = 400.0000  <=10??
Standard Error = SE =sqrt(p0*(1-p0)/n) =
    sqrt(0.6000*(1-0.6000)/1000) = 0.0155
Standardized z = (phat-p0)/SE = (0.6290-0.6000)/0.0155=1.8719
P-values: 2-sided = 0.0612146350, 1-sided =0.0306073175

Confidence Interval Approach:

success/failure: n*phat = 629.000, n*(1-phat) = 371.000  <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
    sqrt(0.6290*(1-0.6290)/1000) = 0.0153
```

| 置信水平 | z星 | SEci | 误差范围 | phat | CIL | CIR |
|---|---|---|---|---|---|---|
| 0.90 | 1.6449 | 0.0153 | 0.0251 | 0.629 | 0.6039 | 0.6541 |
| 0.95 | 1.9600 | 0.0153 | 0.0299 | 0.629 | 0.5991 | 0.6589 |
| 0.99 | 2.5758 | 0.0153 | 0.0393 | 0.629 | 0.5897 | 0.6683 |

![](img/aa8582c786706f354ba20892f12a1da1_133_0.png)

该假设检验试图推断样本比例 $\hat{p} = 0.629$ 是否显著**大于** H0: $p_0 = 0.60$。中心极限定理的假设如前所述成立。因此，$\hat{p}$ 的抽样分布（**零分布**）是**正态**的，其均值和标准差由 $\mu = p_0$ 和 $SE = \sqrt{\frac{p_0(1-p_0)}{n}}$ 给出（见代码）。

**p 值**是在正态零分布下，观测到抽样比例 $\hat{p}$ 或更极端情况的概率。与观测到的 $\hat{p}$ 对应的 $z$ 值为：

$$z = \frac{\hat{p} - p_0}{SE} = \frac{0.629 - 0.60}{0.0155} = 1.879$$

备择假设 H1: $p > 0.60$ 是单侧的，因此只有下图所示的右侧尾部区域给出 p 值 = $0.030607 < 0.05 = \alpha$。因此，有足够的证据拒绝初始假设。因此，本州学生的比例超过 60%（单侧备择假设得到证实）。请注意，如果检验是双侧的，p 值将是 0.06121 > 0.05，我们将无法拒绝 H0。

与之前的单侧检验示例一样，我们必须使用 $1 - 2\alpha = 0.90$ 的置信水平，而不是 $1 - \alpha = 0.95$。因此，我们只有 90% 的把握（10% 的显著性错误率）认为真实总体比例在 60.39% 到 65.41% 之间，该区间不包含声称的 H0: $p = 0.60$。这证实了我们拒绝 H0 的结论。另一方面，95% 置信区间在 59.91% 到 65.89% 之间，包含了声称的 H0: $p = 0.60$，因此它会给出与假设检验结果相反的结论。

## 示例

在一项大型调查中，一年前人们被问及是否认为失业率会上升，46% 的人认为会上升。第二年，进行了一项小型民意调查，649 人中有 282 人表示他们认为失业率会上升。在 10% 的水平下，是否有足够的证据表明认为失业率会上升的公民比例**低于**早期调查中认为会上升的比例？

请注意，在代码中，我们添加了一个异常低的置信水平 0.8；我们稍后会用到它。

**H0 : $p = 0.46$ (假设为真)。**
**H1 : $p < 0.46$。**

```
[ ]: OneProportionTest(x=282,n=649,p0=0.46,ConfidenceLevels=[0.8,0.9,0.95,0.99])
```

```
One Proportion Test function
Number of successes x = 282
Sample size n = 649
Null hypothesis claimed proportion p0 = 0.46
Confidence Levels [0.8, 0.9, 0.95, 0.99]

H0: p = p0
H1: p not p0 or one-sided test

sample proportion phat = 282.00/649 = 0.4345
Hypothesis Testing Approach:
success/failure: n*p0 = 298.5400, n*(1-p0) = 350.4600 <=10??
Standard Error = SE =sqrt(p0*(1-p0)/n) =
sqrt(0.4600*(1-0.4600)/649) = 0.0196
Standardized z = (phat-p0)/SE = (0.4345-0.4600)/0.0196=-1.3027
P-values: 2-sided = 0.1926844267, 1-sided =0.0963422133

Confidence Interval Approach:

success/failure: n*phat = 282.000, n*(1-phat) = 367.000 <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
sqrt(0.4345*(1-0.4345)/649) = 0.0195
```

| 置信水平 | z星 | SEci | 误差范围 | phat | CIL | CIR |
|---|---|---|---|---|---|---|
| 0.80 | 1.2816 | 0.0195 | 0.0249 | 0.4345 | 0.4096 | 0.4595 |
| 0.90 | 1.6449 | 0.0195 | 0.0320 | 0.4345 | 0.4025 | 0.4665 |

## 比例的假设检验

| | | | | | | | |
|---|---|---|---|---|---|---|---|
| 2 | 0.95 | 1.9600 | 0.0195 | 0.0381 | 0.4345 | 0.3964 | 0.4727 |
| 3 | 0.99 | 2.5758 | 0.0195 | 0.0501 | 0.4345 | 0.3844 | 0.4846 |

该假设检验试图推断样本比例 $\hat{p} = 0.435$ 是否显著**低于**原假设 H0: $p_0 = 0.46$。中心极限定理的假设与之前一样成立。因此，$\hat{p}$ 的抽样分布（**零分布**）是正态分布，其均值和标准差由 $\mu = p_0$ 和 $SE = \sqrt{\frac{p_0(1-p_0)}{n}}$ 给出（参见代码）。

**p值**是在零分布下，观察到抽样比例 $\hat{p}$ 或更极端情况的概率。与观察到的 $\hat{p}$ 对应的 z 值为：

$$z = \frac{\hat{p} - p_0}{SE} = \frac{0.435 - 0.46}{0.020} = -1.303$$

备择假设 H1: $p < 0.46$ 是单侧的，因此只有左侧尾部面积给出 p值 = 0.0963422 < 0.10 = $\alpha$，如下图所示。因此，有足够的证据拒绝初始假设。因此，认为失业率会上升的人数显著减少。如果我们使用更常见的 $\alpha = 0.05$，我们将无法拒绝 H0。请注意，我的 Python 代码同时提供了单尾和双尾 p值。在这种情况下，如果我们进行双侧检验，p值将是 0.1926844 > 0.10，我们也同样无法拒绝 H0。

与之前的单侧检验示例一样，我们必须使用 $1 - 2\alpha = 0.80$ 的置信水平，而不是 $1 - \alpha = 0.90$。因此，我们只有 80% 的把握（20% 的显著性误差）认为真实总体比例在 40.96% 到 45.95% 之间，这个区间不包含声称的 H0: $p = 0.46$。这证实了我们拒绝 H0 的结论。另一方面，90% 的置信区间在 40.25% 到 46.65% 之间，包含了声称的 H0: $p = 0.46$，因此它会给出与假设检验结果相反的结论。

## 5.3.2 决策错误与选择显著性（误差）水平

数据因样本而异，因此假设检验并不完美——可能会犯错，如下表所示。

| 表格 | 未能拒绝 H0 | 拒绝 H0 |
| :--- | :--- | :--- |
| H0 为真 | 正确 | 第一类错误 |
| H0 为假 | 第二类错误 | 正确 |

行显示实际真相，而列对应于基于数据的假设检验所做出的决策。因此，第一类错误是在原假设 H0 实际上为真时拒绝它。其概率是显著性水平 α，位于置信区间区域的尾部，如下图再次所示。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; import pandas as pd
fig, axs = plt.subplots(1, 3, figsize=(12, 3), sharey=True)
xv = np.arange(-4, 4, 0.01)
ConfLevel = np.array([0.9,0.95,0.99])
alpha = 1-ConfLevel
zstar = norm.ppf(1-alpha/2);
df = pd.DataFrame({'ConfLevel':ConfLevel,'alpha':alpha,'zstar':zstar});
axs[0].plot(xv, norm.pdf(xv, 0, 1))
px=np.arange(-zstar[0],zstar[0],0.01)
axs[0].fill_between(px,norm.pdf(px,0,1),color='r')
axs[0].text(-3.8,0.03,"0.05"); axs[0].text(2.8,0.03,"0.05")

axs[1].plot(xv, norm.pdf(xv, 0, 1))
px=np.arange(-zstar[1],zstar[1],0.01)
axs[1].fill_between(px,norm.pdf(px,0,1),color='r')
axs[1].text(-3.8,0.03,"0.025"); axs[1].text(2.8,0.03,"0.025")

axs[2].plot(xv, norm.pdf(xv, 0, 1))
px=np.arange(-zstar[2],zstar[2],0.01)
axs[2].fill_between(px,norm.pdf(px,0,1),color='r')
axs[2].text(-3.8,0.03,"0.005"); axs[2].text(2.8,0.03,"0.005")
df
```

| | ConfLevel | alpha | zstar |
| :--- | :--- | :--- | :--- |
| 0 | 0.90 | 0.10 | 1.644854 |
| 1 | 0.95 | 0.05 | 1.959964 |
| 2 | 0.99 | 0.01 | 2.575829 |

## 比例的假设检验

第二类错误是在原假设 H0 实际上为假（即备择假设 H1 实际上为真）时未能拒绝它。第二类错误的概率无法直接计算，因为它假设备择假设 H1 为真，并且需要知道备择的真实比例。检验的功效是第二类错误的补集概率。它衡量在 H0 实际上为假时正确拒绝它的概率。在本节中，我们只介绍这个概念，功效计算在后续章节中针对均值检验会更自然地引入。

请注意，如果你拒绝了原假设 H0，你可能犯了第一类错误；如果你未能拒绝 H0，你可能犯了第二类错误。情况不一定如此，但存在这种可能性。第一类和第二类错误处于权衡关系。如果减少第一类错误，当 H0 实际上为真时更难拒绝它，但当 H0 实际上为假时也更难拒绝它，从而增加了第二类错误，反之亦然。如果增加样本量，它将同时减少这两种错误，从而提高整体准确性。

与法院系统类比，被告在被证明有罪之前被假定为无罪。因此：
H0：被告是无辜的
H1：被告是有罪的
第一类错误是在被告实际无辜时认定其有罪。
第二类错误是在被告实际有罪时认定其无辜。

只有在有足够强的证据反对原假设时，才应拒绝它。最常见的选择是使用 α = 0.05 = 5% 的显著性误差水平（第一类错误的概率），这样如果 H0 为真，它只在大约 5% 的情况下被拒绝。

通常，如果更担心第一类错误，则需要更强的证据支持备择假设 H1，并应选择更小的显著性水平（例如 0.01）。例如，考虑一种新药与一种已确立的药物进行测试：
H0：新药不比标准药物好（现状）
H1：新药比标准药物好或差
只有在支持新药的证据非常充分时，才值得投资数百万进行大规模生产。

如果更担心第二类错误，则可以选择更高的显著性水平（比如 0.10）。例如，如果根本没有可用的药物，那么或许可以通过将显著性水平阈值提高到 $\alpha = 0.10$ 来给一种有前景的新药更多机会。显著性水平 $\alpha$ 的选择最终是一个成本效益分析的商业决策。

## 统计显著性与实际显著性

随着样本量 $n$ 的增加，标准误差 $SE = \sqrt{\frac{p(1-p)}{n}}$ 减小，这减少了误差范围 $e = z^* \cdot SE$，从而导致更紧凑的置信区间。同时，$z = \frac{\hat{p}-p_0}{SE}$ 增加，导致更小的 p值。因此，假设检验中样本 $\hat{p}$ 和零假设 $p_0$ 之间的差异更可能具有统计显著性。在统计学早期，样本是逐项收集的，而且相当小，所以这不是问题。如今，样本通常是在线自动收集的，这可能产生巨大的样本量。那么，即使是最小的、实际意义不大的差异也可能被认为具有统计显著性。例如，假设广告策略的改变可能使电视节目收视率提高 0.01%，这在实际意义上微不足道，但面对数百万观众，使用假设检验可能会发现它具有统计显著性。有专门的方法处理非常大的样本量，尤其是在遗传学领域。此外，这些考虑引出了下一节：样本量需要多大才能最小程度地达到所需的准确性。

## 5.3.3 比例的样本量

在本节中，我们研究样本量 $n$ 应该多大才能确保给定的误差范围 $e$（准确性）。首先，求解误差范围公式中的 $n$：

$$e = z^* \cdot SE = z^* \cdot \sqrt{\frac{p(1-p)}{n}} \Rightarrow e^2 = (z^*)^2 \cdot \frac{p(1-p)}{n} \Rightarrow n = (z^*)^2 \cdot \frac{p(1-p)}{e^2} \quad (5.3)$$

请注意，我们试图在实验*之前*确定样本量 $n$，因此 $p$ 或 $\hat{p}$ 是*未知*的。如果从之前的研究中可以获得 $p$ 的估计值，请使用它。如果没有，$p(1-p) = p - p^2$ 是一个向下开口的抛物线，在区间 $[0, 1]$ 的中点 $p = 0.5$ 处达到最大值（见下图）。那么 $p = 0.5$ 被作为保守的最坏情况估计值。

```python
import numpy as np; import matplotlib.pyplot as plt
pv = np.arange(0,1.01,0.01)
fv = pv*(1-pv)
plt.plot(pv,fv); plt.grid()
```

样本量与 $(z^*)^2$ 成正比。因此，随着置信水平的提高（例如从90%到95%，再到99%），$z^*$ 增大，样本量 $n$ 也随之增加（见下图）。此外，$n$ 与 $e^2$ 成反比，所以当误差范围 $e$ 增大（精度降低）时，$n$ 会减小。

## 示例

对于一项民意调查，要以95%的置信水平测量使用互联网的成年人比例，且最大误差为1%，需要多大的样本量？
(a) 假设我们已知之前的调查显示70%的成年人使用互联网。
(b) 假设对该比例一无所知。

```python
from scipy.stats import norm
e = 0.01; alpha = 0.05;
zstar = norm.ppf(1-alpha/2);
print('e = {:.3f}, alpha = {:.3f}, zstar = {:.3f}'.format(e,alpha,zstar))
# (a)
p = 0.70
na = zstar**2*p*(1-p)/e**2;
print('For p = {:.3f} number needed for the study na = {:.3f}'.format(p,na))
# (b)
p = 0.50
nb = zstar**2*p*(1-p)/e**2;
print('For p = {:.3f} number needed for the study nb = {:.3f}'.format(p,nb))
```

e = 0.010, alpha = 0.050, zstar = 1.960
For p = 0.700 number needed for the study na = 8067.064
For p = 0.500 number needed for the study nb = 9603.647

两个样本量都相当大。原因是给定的1%误差范围太小，因此将其增加到2%，我们得到样本量减少了4倍。

```python
from scipy.stats import norm
e = 0.02; alpha = 0.05;
zstar = norm.ppf(1-alpha/2);
print('e = {:.3f}, alpha = {:.3f}, zstar = {:.3f}'.format(e,alpha,zstar))
# (a)
p = 0.70
na = zstar**2*p*(1-p)/e**2;
print('For p = {:.3f} number needed for the study na = {:.3f}'.format(p,na))
# (b)
p = 0.50
nb = zstar**2*p*(1-p)/e**2;
print('For p = {:.3f} number needed for the study nb = {:.3f}'.format(p,nb))
```

e = 0.020, alpha = 0.050, zstar = 1.960
For p = 0.700 number needed for the study na = 2016.766
For p = 0.500 number needed for the study nb = 2400.912

让我们说明不同置信水平所需的样本量。

```python
from scipy.stats import norm; import numpy as np; import pandas as pd
e = 0.02;
ConfLevel = np.array([0.90,0.95,0.99]); # confidence levels
alpha = 1-ConfLevel; # corresponding error levels
zstar = norm.ppf(1-alpha/2);
print('e, alpha, zstar = ', e, alpha, zstar)
# (a)
p = 0.70
na = zstar**2*p*(1-p)/e**2;
df = pd.DataFrame({'ConfLevel':ConfLevel,'zstar':zstar,'na':na});
print('\nFor p = 0.7: \n',df)
# (b)
p = 0.50
nb = zstar**2*p*(1-p)/e**2;
df = pd.DataFrame({'ConfLevel':ConfLevel,'zstar':zstar,'nb':nb});
pd.set_option("display.precision", 4); print(df,'\n')
```

e, alpha, zstar = 0.02 [0.1 0.05 0.01] [1.64485363 1.95996398 2.5758293 ]

For p = 0.7:
ConfLevel zstar na
0 0.90 1.6449 1420.4103
1 0.95 1.9600 2016.7659
2 0.99 2.5758 3483.3207
For p = 0.5:
ConfLevel zstar nb
0 0.90 1.6449 1690.9647
1 0.95 1.9600 2400.9118
2 0.99 2.5758 4146.8104

随着置信水平的提高，$z^*$ 增大，所需的样本量也随之增加。

## 5.3.4 数据文件的单比例检验

本节将单比例检验应用于数据文件，这需要首先确定每个类别的计数，如第2章所述。

## 示例

在本例中，我们将研究第2章中已经使用的文件 HELPrct.csv。它包含了关于453名药物滥用者的大量信息。我们关注的是该样本中无家可归者与有住所者的比例，并想检验其是否为50/50。

**H0 : $p = 0.5$ （假设为真）。**
**H1 : $p \neq 0.5$。**

我们使用 `value_counts()` 方法来计数子组。这是该数据类型的一个方法。此外，`.bar()` 方法用于生成条形图。

```python
import pandas as pd;  import numpy as np;  import seaborn as sns
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file

mytable = mydata['homeless'].value_counts()  #

print(mytable)
mytable.plot.bar()
```

homeless
housed      244
homeless    209
Name: count, dtype: int64

[39]: <Axes: xlabel='homeless'>

132 推断统计与比例检验

```python
[40]: OneProportionTest(x=209,n=209+244,p0=0.50,ConfidenceLevels=[0.9,0.95,0.99])

One Proportion Test function
Number of successes x = 209
Sample size n = 453
Null hypothesis claimed proportion p0 = 0.5
Confidence Levels [0.9, 0.95, 0.99]

H0: p = p0
H1: p not p0 or one-sided test

sample proportion phat = 209.00/453 = 0.4614
Hypothesis Testing Approach:
success/failure: n*p0 = 226.5000, n*(1-p0) = 226.5000 <=10??
Standard Error = SE =sqrt(p0*(1-p0)/n) =
sqrt(0.5000*(1-0.5000)/453) = 0.0235
Standardized z = (phat-p0)/SE = (0.4614-0.5000)/0.0235=-1.6444
P-values: 2-sided = 0.1000846363, 1-sided =0.0500423181

Confidence Interval Approach:

success/failure: n*phat = 209.000, n*(1-phat) = 244.000 <=10??
Standard Error = SEci =sqrt(phat*(1-phat)/n) =
sqrt(0.4614*(1-0.4614)/453 = 0.0234 )
ConfLevel zstar SEci MarginErr phat CIL CIR
```

## 比例的假设检验

133

| ConfLevel | zstar | SEci | MarginErr | phat | CIL | CIR |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.6449 | 0.0234 | 0.0385 | 0.4614 | 0.4228 | 0.4999 |
| 1 | 0.95 | 1.9600 | 0.0234 | 0.0459 | 0.4614 | 0.4155 | 0.5073 |
| 2 | 0.99 | 2.5758 | 0.0234 | 0.0603 | 0.4614 | 0.4010 | 0.5217 |

假设检验试图推断样本比例 $\hat{p} = 0.461$ 是否与 H0: $p_0 = 0.5$ 存在显著差异。这个零值 $p_0$ 用于检验中心极限定理的条件。可以假设患者之间是*独立的*（基于选择、简单随机抽样等）。此外，上面的代码显示 $n \cdot p_0 \geq 10$ 且 $n \cdot (1 - p_0) \geq 10$，因此成功/失败条件得到满足。因此，$\hat{p}$ 的抽样分布（**零分布**）是正态的，其均值和标准差由 $\mu = p_0$ 和 $SE = \sqrt{\frac{p_0(1-p_0)}{n}}$ 给出（见上面的代码）。

**p值**是在这个钟形正态零分布下，观察到样本比例 $\hat{p}$ 或更极端情况的概率。与观察到的 $\hat{p}$ 对应的z值为：

$$z = \frac{\hat{p} - p_0}{SE} = \frac{0.461 - 0.5}{0.023} = -1.644$$

备择假设 $H1: p \neq p_0$ 是双侧的，因此两侧尾部之和为 p值 = 0.1000846 > 0.05 = $\alpha$，如上图所示。因此，*没有*足够的证据拒绝初始假设 H0: $p = p_0$。因此，没有理由拒绝50/50的说法。

使用置信区间方法，我们有95%的把握（对于5%的显著性误差率）认为真实总体比例在41.55%到50.73%之间，这包含了声称的 H0: $p = 0.50$。这证实了我们不拒绝H0的结论。

## 5.4 两个比例之差

本章前面讨论了单样本比例。然而，更常见的情况是比较两个比例。例如，智能手机制造商可能需要比较两家芯片制造商的缺陷芯片比例。政府监管机构可能希望比较两家医院心脏移植手术的成功比例。疾病控制中心可能需要比较两所大学的COVID-19感染率，等等。

## 两个比例的中心极限定理

考虑两个简单随机样本。假设满足以下条件：
1. 数据在*两组内部和两组之间是独立的*（例如，两个独立的简单随机样本）。
2. 两组都满足*成功/失败条件*：
$n_1p_1 \ge 10$, $n_1(1-p_1) \ge 10$, 且 $n_2p_2 \ge 10$, $n_2(1-p_2) \ge 10$
那么样本比例之差 $\hat{p}_1 - \hat{p}_2$ 服从**正态分布**，其均值和标准误分别为：
$\mu = p_1 - p_2$ 和 $SE = \sqrt{\frac{p_1(1-p_1)}{n_1} + \frac{p_2(1-p_2)}{n_2}}$
其中 $p_1$ 和 $p_2$ 代表总体比例，$n_1$ 和 $n_2$ 是样本量。

对于置信区间方法，成功/失败条件和标准误计算直接使用 $\hat{p}_1$ 和 $\hat{p}_2$：
1. 成功/失败条件：
$n_1\hat{p}_1 \ge 10$, $n_1(1-\hat{p}_1) \ge 10$, 且 $n_2\hat{p}_2 \ge 10$, $n_2(1-\hat{p}_2) \ge 10$
2. $SE = \sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1} + \frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}$
那么误差范围 $e$ 和置信区间 $CI$ 为：
$e = z^* \cdot SE = z^* \sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1} + \frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}$ $CI = \hat{p}_1 - \hat{p}_2 \pm e$

对于两个比例的假设检验方法 H0: $p_1 - p_2 = 0$ （总体比例相等）；因此，样本比例合并如下：
设 $\hat{p}_1 = \frac{x_1}{n_1}$ 和 $\hat{p}_2 = \frac{x_2}{n_2}$ 为两个样本比例，则**合并比例**为：
$p_{pool} = \frac{x_1+x_2}{n_1+n_2} = \frac{\frac{x_1}{n_1}n_1 + \frac{x_2}{n_2}n_2}{n_1+n_2} = \frac{\hat{p}_1n_1 + \hat{p}_2n_2}{n_1+n_2}$
它用于成功/失败条件和标准误计算：
1) 成功/失败条件：
$n_1p_{pool} \ge 10$, $n_1(1-p_{pool}) \ge 10$, 且
$n_2p_{pool} \ge 10$, $n_2(1-p_{pool}) \ge 10$
2) $SE = \sqrt{\frac{p_{pool}(1-p_{pool})}{n_1} + \frac{p_{pool}(1-p_{pool})}{n_2}} = \sqrt{p_{pool}(1-p_{pool})(\frac{1}{n_1} + \frac{1}{n_2})}$

## 两个比例之差

那么检验统计量为：

$$z = \frac{(\hat{p}_1 - \hat{p}_2) - (p_1 - p_2)}{SE} = \frac{(\hat{p}_1 - \hat{p}_2) - 0}{\sqrt{p_{pool}(1 - p_{pool})(\frac{1}{n_1} + \frac{1}{n_2})}}$$

最后，基于这个标准化统计量 $z$ 计算 p 值，其方式与单样本检验相同。

## 示例

一家计算机制造公司评估 A、B 两家公司提供的计算机芯片质量。在制造商 A 的随机样本中，80 个芯片中有 23 个有缺陷；在制造商 B 的样本中，64 个芯片中有 30 个有缺陷。在 5% 的显著性水平下比较这两个比例并得出结论。

**H0 : $p_1 - p_2 = 0$（比例无差异 - 假设为真）。**
**H1 : $p_1 - p_2 \neq 0$（比例存在差异）。**

首先，我们创建 TwoProportionTest 函数来实现此方法。代码较长，但完全基于上述公式，外加一些用于打印步骤和绘制图形的技术细节。

```python
[41]: def TwoProportionTest(x1,n1,x2,n2,CIs):
    import numpy as np; from scipy.stats import norm; import pandas as pd
    import matplotlib.pyplot as plt
    print('Two Proportions Test function')
    print('Group 1: number of yes x1 = {:d}, out of n1 = {:d}'.format(x1,n1))
    print('Group 2: number of yes x2 = {:d}, out of n2 = {:d}'.format(x2,n2))
    print('Confidence Levels',CIs,'\n')

    print('H0: p1-p2 = 0');
    print('H1: p1-p2 not 0  or one-sided test\n')

    ph1 = x1/n1;   # sample proportion for 1st group
    ph2 = x2/n2;   # sample proportion for 2nd group
    print('sample proportions ph1 = {:d}/{:d} = {:.4f}'.format(x1,n1,ph1))
    print('sample proportions ph2 = {:d}/{:d} = {:.4f}'.format(x2,n2,ph2))
    print('Hypothesis Testing Approach:')
    pL = (x1+x2)/(n1+n2);
    print('p pooled = pL = ({:d}+{:d})/({:d}+{:d})={:.4f}'.
          format(x1,x2,n1,n2,pL))
    print("success-failure conditions n1*pL,n1*(1-pL),n2*pL, n2*(1-pL) >=10??")
    print('  {:.4f},{:.4f},{:.4f},{:.4f}'.
          format(n1*pL,n1*(1-pL),n2*pL,n2*(1-pL)))
    SE = np.sqrt(pL*(1-pL)*(1/n1+1/n2)); SE  # standard error
    print('Standard Error = SE =sqrt(pL*(1-pL)*(1/n1+1/n2)) =')
    print(' = sqrt({:.4f}(1-{:.4f})(1/{:d}+1/{:d})) = {:.4f}'.
          format(pL,pL,n1,n2,SE))
    diffphats = ph1-ph2;
    print('difference phat1-phat2 = {:.4f}-{:.4f} = {:.4f}'.
          format(ph1,ph2,diffphats))
    z = (diffphats)/SE;        # standardized statistic
    print('Standardized statistic = z = diffphats/SE = {:.4f}/{:.4f} = {:.4f}'.
          format(diffphats,SE,z))
    pval2 = 2*(1-norm.cdf(np.abs(z)));  # 2 sided p-value
    print('P-values: 2-sided = {:.10f}, 1-sided ={:.10f}\n'.format(pval2,pval2/2))

    # P-value graphical illustration FYI------------------------
    fig, axs = plt.subplots(1, 2, figsize=(10, 3), sharey=False)
    xv = np.arange(-4*SE, 4*SE, 0.001);  diff = np.abs(diffphats)
    axs[0].plot(xv, norm.pdf(xv, 0, SE))
    xL=np.arange(-4*SE,-diff,0.001)
    axs[0].fill_between(xL,norm.pdf(xL,0,SE),color='r')
    xR=np.arange(diff,4*SE,0.001)
    axs[0].fill_between(xR,norm.pdf(xR,0,SE),color='b')
    xv = np.arange(-4, 4, 0.001)
    axs[1].plot(xv, norm.pdf(xv, 0, 1))
    xL=np.arange(-4,-np.abs(z),0.001)
    axs[1].fill_between(xL,norm.pdf(xL,0,1),color='r')
    xR=np.arange(np.abs(z),4,0.001)
    axs[1].fill_between(xR,norm.pdf(xR,0,1),color='b')
    #-----------------------------------------------------------

    print('Confidence Interval Approach:')
    ConfLevel = np.array(CIs)  # confidence level
    alpha = 1-ConfLevel  # error level corresponding to confidence level
    print("success-failure conditions n1*ph1,n1*(1-ph1),n2*ph2, n2*(1-ph2)>=10??")
    print(' {:.4f},{:.4f},{:.4f},{:.4f}'.format(n1*ph1,n1*(1-ph1),n2*ph2,n2*(1-ph2)))
    SEci = np.sqrt(ph1*(1-ph1)/n1+ph2*(1-ph2)/n2);
    print("Standard Error = SEci =sqrt(ph1*(1-ph1)/n1+ph2*(1-ph2)/n2) =")
    print(' = sqrt({:.4f}(1-{:.4f})/{:d}+{:.4f}(1-{:.4f})/{:d}) = {:.4f}'.format(ph1,ph1,n1,ph2,ph2,n2,SEci))
    zstar = norm.ppf(1-alpha/2);     # z critical
    MarginErr = zstar*SEci;  # margin of error
    CIL = diffphats - MarginErr;  CIR = diffphats + MarginErr;
    df = pd.DataFrame({'ConfLevel':ConfLevel,'zstar':zstar,'SEci':SEci,
                       'MarginErr':MarginErr,'diffphats':diffphats,'CIL':CIL,'CIR':CIR});
    pd.set_option("display.precision", 4); print(df,'\n')
```

现在，我们调用上述函数来解决给定的问题。

```python
[42]: TwoProportionTest(x1=23,n1=80,x2=30,n2=64,CIs=[0.90,0.95,0.99])
```

```
Two Proportions Test function
Group 1: number of yes x1 = 23, out of n1 = 80
Group 2: number of yes x2 = 30, out of n2 = 64
Confidence Levels [0.9, 0.95, 0.99]

H0: p1-p2 = 0
H1: p1-p2 not 0  or one-sided test

sample proportions ph1 = 23/80 = 0.2875
sample proportions ph2 = 30/64 = 0.4688
Hypothesis Testing Approach:
p pooled = pL = (23+30)/(80+64)=0.3681
success-failure conditions n1*pL,n1*(1-pL),n2*pL, n2*(1-pL) >=10??
29.4444,50.5556,23.5556,40.4444
Standard Error = SE =sqrt(pL*(1-pL)*(1/n1+1/n2)) =
= sqrt(0.3681(1-0.3681)(1/80+1/64)) = 0.0809
difference phat1-phat2 = 0.2875-0.4688 = -0.1813
Standardized statistic = z = diffphats/SE = -0.1813/0.0809 = -2.2410
P-values: 2-sided = 0.0250281627, 1-sided =0.0125140813

Confidence Interval Approach:
success-failure conditions n1*ph1,n1*(1-ph1),n2*ph2, n2*(1-ph2) >=10??
23.0000,57.0000,30.0000,34.0000
Standard Error = SEci =sqrt(ph1*(1-ph1)/n1+ph2*(1-ph2)/n2) =
= sqrt(0.2875(1-0.2875)/80+0.4688(1-0.4688)/64) = 0.0803
ConfLevel zstar SEci MarginErr diffphats CIL CIR
0 0.90 1.6449 0.0803 0.1321 -0.1813 -0.3134 -0.0491
1 0.95 1.9600 0.0803 0.1574 -0.1813 -0.3387 -0.0238
2 0.99 2.5758 0.0803 0.2069 -0.1813 -0.3881 0.0256
```

![](img/aa8582c786706f354ba20892f12a1da1_147_0.png)

假设检验旨在推断样本比例差 $\hat{p}_1 - \hat{p}_2 = 0.288 - 0.469 = -0.181$ 是否与声称的零假设差值 0 存在显著差异。芯片样本被假定为简单随机样本，因此组内观测值是*独立的*，且样本之间也是独立的。此外，上述代码显示：
$n_1p_{pool} = 80 \cdot 0.368 = 29.444 \ge 10$, $n_1(1 - p_{pool}) = 80 \cdot (1 - 0.368) = 50.556 \ge 10$,
$n_2p_{pool} = 64 \cdot 0.368 = 23.556 \ge 10$, $n_2(1 - p_{pool}) = 64 \cdot (1 - 0.368) = 40.444 \ge 10$
因此，成功/失败条件得到满足。

因此，根据中心极限定理，$\hat{p}_1 - \hat{p}_2$ 的抽样分布（**零分布**）是正态的，其均值和标准差为：
$\mu = 0$ 且 $SE = \sqrt{p_{pool}(1 - p_{pool})(\frac{1}{n_1} + \frac{1}{n_2})} = \sqrt{0.368(1 - 0.368)(\frac{1}{80} + \frac{1}{64})} = 0.081$（见上图左图）。
**p 值**是在正态零分布下，观察到抽样比例差 $\hat{p}_1 - \hat{p}_2 = -0.181$ 或更极端情况的概率。
对应于 $\hat{p}_1 - \hat{p}_2 = -0.181$ 的 $z$ 值为

$$z = \frac{\hat{p}_1 - \hat{p}_2 - 0}{SE} = \frac{0.288 - 0.469}{0.081} = \frac{-0.181}{0.081} = -2.241$$

备择假设 $H1 : p_1 - p_2 \neq 0$ 是双侧的，因此双尾之和为 p 值 $= 0.0250282 < 0.05 = \alpha$，如上图所示（左图为原始比例，右图为标准化 z 分数）。因此，有足够的证据拒绝初始假设 H0，即拒绝这两家公司生产的缺陷芯片比例相等的主张。

对于置信区间的计算，成功/失败条件和标准误使用 $\hat{p}_1$ 和 $\hat{p}_2$ 计算：
$n_1\hat{p}_1 = 80 \cdot 0.288 = 23 \geq 10, n_1(1 - \hat{p}_1) = 80 \cdot (1 - 0.288) = 57 \geq 10,$
$n_2\hat{p}_2 = 64 \cdot 0.469 = 30 \geq 10, n_2(1 - \hat{p}_2) = 64 \cdot (1 - 0.469) = 34 \geq 10 \implies$ 成功/失败条件得到满足。

标准误：
$$SE = \sqrt{\frac{\hat{p}_1(1 - \hat{p}_1)}{n_1} + \frac{\hat{p}_2(1 - \hat{p}_2)}{n_2}}$$
$$= \sqrt{\frac{0.288(1 - 0.288)}{80} + \frac{0.469(1 - 0.469)}{64}} = 0.0803$$

因此，总体比例差 $p_1 - p_2$ 的 95% 置信区间为：
$$\hat{p}_1 - \hat{p}_2 \pm z^* \cdot SE = 0.288 - 0.469 \pm 1.96 \cdot 0.0803 =$$
$$-0.181 \pm 0.157 = (-0.3387, -0.0238)$$

因此，我们有 95% 的把握（5% 的显著性误差）认为真实的总体比例差在 $-33.87\%$ 和 $-2.38\%$ 之间，这再次*不*包含 $H0 : p_1 - p_2 = 0$，从而确认了我们拒绝 H0 的结论。

## 示例

在准备使用 B 公司备考指南的 100 名学生中，共有 87 人通过了医学入学考试 MCAT；而在使用 P 公司指南的 120 名学生中，有 91 人通过。在 1% 的显著性水平下是否存在显著差异？在 5% 的水平下呢？

**H0 : $p_1 - p_2 = 0$（比例无差异 - 假设为真）。**
**H1 : $p_1 - p_2 \neq 0$（比例存在差异）。**

```python
[43]: TwoProportionTest(x1=87,n1=100,x2=91,n2=120,CIs=[0.90,0.95,0.99])

Two Proportions Test function
Group 1: number of yes x1 = 87, out of n1 = 100
Group 2: number of yes x2 = 91, out of n2 = 120
Confidence Levels [0.9, 0.95, 0.99]
```

## 两个比例之差

H0: p1-p2 = 0
H1: p1-p2 不为 0 或单侧检验

样本比例 ph1 = 87/100 = 0.8700
样本比例 ph2 = 91/120 = 0.7583
假设检验方法：
合并比例 pL = (87+91)/(100+220)=0.8091
成功-失败条件 n1*pL, n1*(1-pL), n2*pL, n2*(1-pL) >= 10??
80.9091, 19.0909, 97.0909, 22.9091
标准误 SE = sqrt(pL*(1-pL)*(1/n1+1/n2)) =
= sqrt(0.8091(1-0.8091)(1/100+1/120)) = 0.0532
比例差 phat1-phat2 = 0.8700-0.7583 = 0.1117
标准化统计量 z = diffphats/SE = 0.1117/0.0532 = 2.0984
P值：双侧 = 0.0358687200，单侧 = 0.0179343600

置信区间方法：
成功-失败条件 n1*ph1, n1*(1-ph1), n2*ph2, n2*(1-ph2) >= 10??
87.0000, 13.0000, 91.0000, 29.0000
标准误 SEci = sqrt(ph1*(1-ph1)/n1+ph2*(1-ph2)/n2)) =
= sqrt(0.8700(1-0.8700)/100+0.7583(1-0.7583)/120) = 0.0516

| 置信水平 | z*值 | SEci | 误差范围 | 比例差 | 置信下限 | 置信上限 |
|---|---|---|---|---|---|---|
| 0.90 | 1.6449 | 0.0516 | 0.0848 | 0.1117 | 0.0269 | 0.1965 |
| 0.95 | 1.9600 | 0.0516 | 0.1011 | 0.1117 | 0.0106 | 0.2127 |
| 0.99 | 2.5758 | 0.0516 | 0.1328 | 0.1117 | -0.0211 | 0.2445 |

假设检验试图推断样本比例差 $\hat{p}_1 - \hat{p}_2 = 0.87 - 0.758 = 0.112$ 是否与声称的零假设差值 0 存在显著差异。
假设学生样本为简单随机样本，因此组内观测值是*独立的*，且样本之间也相互独立。此外，上述代码显示：$n_1p_{pool}, n_1(1-p_{pool}), n_2p_{pool}, n_2(1-p_{pool})$ 均至少为 10，因此满足成功/失败条件。
因此，根据中心极限定理，$\hat{p}_1 - \hat{p}_2$ 的抽样分布（**零分布**）是正态的，其均值为：$\mu = p_1 - p_2 = 0$，标准差为 $SE = \sqrt{p_{pool}(1 - p_{pool})(\frac{1}{n_1} + \frac{1}{n_2})}$（参见上述代码及上图左图）。

**p值**是在我们钟形正态零分布下，观察到观测到的样本比例差或更极端情况的概率。对应于 $\hat{p}_1 - \hat{p}_2$ 的 $z$ 值为：

$$z = \frac{\hat{p}_1 - \hat{p}_2 - 0}{SE} = \frac{0.87 - 0.758}{0.053} = \frac{0.112}{0.053} = 2.098$$

备择假设 $H1 : p_1 - p_2 \neq 0$ 是双侧的，因此两侧尾部面积之和即为p值 p-value = 0.0358687 > 0.01 = $\alpha$，如上图左右所示。因此，在更严格的 1% 显著性水平下，*没有*足够证据拒绝初始假设 $H0 : p_1 - p_2 = 0$。因此，我们不能拒绝两种备考指南的MCAT通过率相等的说法。然而，如果采用 5% 的显著性水平，则相同的p值 < 0.05，我们将拒绝总体比例相等的假设。

在置信区间计算中，成功/失败条件和标准误是使用 $\hat{p}_1$ 和 $\hat{p}_2$ 计算的。上述代码显示 $n_1\hat{p}_1, n_1(1 - \hat{p}_1), n_2\hat{p}_2, n_2(1 - \hat{p}_2)$ 均为 10 或更多，因此满足成功-失败条件。

因此，总体比例差 $p_1 - p_2$ 的置信区间为：

$$\hat{p}_1 - \hat{p}_2 \pm z^* \cdot SE = 0.87 - 0.758 \pm 2.576 \cdot 0.052 = 0.112 \pm 0.132 = (-0.021, 0.244)$$

因此，我们有 99% 的把握（1% 的显著性误差）认为真实总体比例在 -2.11% 到 24.45% 之间，该区间包含了声称的 $H0 : p_1 - p_2 = 0$，证实*不*拒绝 H0。同样，95% 置信区间 (1.06%, 21.27%)*不*包含 0，因此我们将拒绝 H0。

## 示例

在此示例中，我们再次查看药物滥用者数据集。我们想调查无家可归患者与有住所患者中接受治疗的比例是否不同。在 5% 水平上是否存在显著差异？在 10% 水平上呢？

**H0 : $p_1 - p_2 = 0$（比例无差异 - 假设为真）。**
**H1 : $p_1 - p_2 \neq 0$（比例存在差异）。**

```python
import pandas as pd
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url1)

# 注意 pd.crosstab() 用于交叉制表计数
Om = pd.crosstab(mydata.homeless, mydata.satreat, margins=True);
print(Om)
```

| satreat | no | yes | All |
|---|---|---|---|
| homeless | 141 | 68 | 209 |
| housed | 183 | 61 | 244 |
| All | 324 | 129 | 453 |

```python
[45]: TwoProportionTest(x1=68,n1=209,x2=61,n2=244,CIs=[0.90,0.95,0.99])
```

双比例检验函数
组 1：是的数量 x1 = 68，总数 n1 = 209
组 2：是的数量 x2 = 61，总数 n2 = 244
置信水平 [0.9, 0.95, 0.99]

H0: p1-p2 = 0
H1: p1-p2 不为 0 或单侧检验

样本比例 ph1 = 68/209 = 0.3254
样本比例 ph2 = 61/244 = 0.2500
假设检验方法：
合并比例 pL = (68+61)/(209+244)=0.2848
成功-失败条件 n1*pL, n1*(1-pL), n2*pL, n2*(1-pL) >= 10??
59.5166, 149.4834, 69.4834, 174.5166
标准误 SE = sqrt(pL*(1-pL)*(1/n1+1/n2)) =
= sqrt(0.2848(1-0.2848)(1/209+1/244)) = 0.0425
比例差 phat1-phat2 = 0.3254-0.2500 = 0.0754
标准化统计量 z = diffphats/SE = 0.0754/0.0425 = 1.7717
P值：双侧 = 0.0764485137，单侧 = 0.0382242569

置信区间方法：
成功-失败条件 n1*ph1, n1*(1-ph1), n2*ph2, n2*(1-ph2) >= 10??
68.0000, 141.0000, 61.0000, 183.0000
标准误 SEci = sqrt(ph1*(1-ph1)/n1+ph2*(1-ph2)/n2)) =
= sqrt(0.3254(1-0.3254)/209+0.2500(1-0.2500)/244) = 0.0426

| 置信水平 | z*值 | SEci | 误差范围 | 比例差 | 置信下限 | 置信上限 |
|---|---|---|---|---|---|---|
| 0.90 | 1.6449 | 0.0426 | 0.0701 | 0.0754 | 0.0052 | 0.1455 |
| 0.95 | 1.9600 | 0.0426 | 0.0836 | 0.0754 | -0.0082 | 0.1589 |
| 0.99 | 2.5758 | 0.0426 | 0.1098 | 0.0754 | -0.0345 | 0.1852 |

假设检验试图推断样本比例差 $\hat{p}_1 - \hat{p}_2 = 0.325 - 0.25 = 0.075$ 是否与声称的零假设差值 0 存在显著差异。
假设每组中的药物滥用患者为简单随机样本，因此组内观测值是*独立的*，且样本之间也相互独立。此外，上述代码显示：$n_1p_{pool}, n_1(1-p_{pool}), n_2p_{pool}, n_2(1-p_{pool})$ 均至少为 10，因此满足成功/失败条件。因此，根据中心极限定理，$\hat{p}_1 - \hat{p}_2$ 的抽样分布（**零分布**）是正态的，其均值为 $\mu = p_1 - p_2 = 0$，标准差为 $SE = \sqrt{p_{pool}(1-p_{pool})(\frac{1}{n_1} + \frac{1}{n_2})}$（参见上述计算及上图左图）。

**p值**是在我们钟形正态零分布下，观察到观测到的样本比例差或更极端情况的概率。对应于 $\hat{p}_1 - \hat{p}_2$ 的 $z$ 值为：

$$z = \frac{\hat{p}_1 - \hat{p}_2 - 0}{SE} = \frac{0.325 - 0.25}{0.043} = \frac{0.075}{0.053} = 1.772$$

鉴于备择假设 $H1: p_1 - p_2 \neq 0$ 的双侧性质，我们必须考虑左右两侧尾部。这些尾部的面积之和即为最终的p值 = 0.0764485 > 0.05 = $\alpha$，如上图左右所示。因此，我们得出结论，在 5% 水平下，*没有*足够证据拒绝初始假设 $H0: p_1 - p_2 = 0$，即*不*拒绝无家可归与有住所人群中接受治疗比例相等的说法。注意，如果我们采用 10% 的显著性水平，则相同的p值 < 0.10，我们的结论恰恰相反——有足够证据拒绝两个总体比例相等的假设。

对于置信区间计算，成功/失败条件和标准误是使用 $\hat{p}_1$ 和 $\hat{p}_2$ 计算的。上述代码显示 $n_1\hat{p}_1, n_1(1-\hat{p}_1), n_2\hat{p}_2, n_2(1-\hat{p}_2)$ 均为 10 或更多，因此满足成功/失败条件。因此，总体比例差 $p_1 - p_2$ 的置信区间为：

$$\hat{p}_1 - \hat{p}_2 \pm z^* \cdot SE = 0.325 - 0.25 \pm z^* \cdot 0.0426 = 0.075 \pm z^* \cdot 0.0836$$

因此，我们有 95% 的把握（5% 的显著性误差率）认为真实总体比例在 $-0.82\%$ 到 $15.89\%$ 之间，该区间包含了声称的 $H0: p_1 - p_2 = 0$。这证实了我们*不*在 95% 水平拒绝 H0 的结论。然而，90% 置信区间 $(0.52\%, 14.55\%)*不*包含 0，导致拒绝 H0。

## 6 拟合优度与列联表

## 6.1 拟合优度

拟合优度是指评估分箱数据分布的一种方法。最好通过一个例子来说明。

**示例**
一位店主想要比较售出的各尺寸T恤数量与订购比例。假设售出的（观测）T恤数量和每种类型的预期比例如下表前两列所示：

| 尺寸 | 观测值 | 预期比例 | 预期值 |
|---|---|---|---|
| 小号 | 25 | 0.1 | 22.5 |
| 中号 | 41 | 0.2 | 45 |
| 大号 | 91 | 0.4 | 90 |
| 加大号 | 68 | 0.3 | 67.5 |

售出的T恤总数为 $Total = 25 + 41 + 91 + 68 = 225$。如果销售遵循预期比例，我们预计会售出 $225 \cdot 0.1 = 22.5$ 件小号T恤，$225 \cdot 0.2 = 45$ 件中号，等等（见上表中的预期值列）。

在这种情况下，每种类型的T恤数量（观测值）与预期值相当接近（由于抽样变异，并不完全相同）。这些差异是否大到足以表明观测（样本）销售没有遵循预期（总体）销售？
让我们将其表述为一个假设检验：
$H0$：观测销售遵循预期比例，即 $O \approx E$（无偏差，自然的抽样波动）。
$H1$：观测销售不遵循预期比例，即 $O \neq E$。

在比例的假设检验中，检验统计量是：

$$\frac{\text{点估计} - \text{原假设估计}}{\text{点估计的标准误}}$$

与假设检验中通常的做法一样，原假设 H0 最初被假定为真，因此预期计数 - E 被视为原假设估计。在数理统计中，可以证明标准误 $SE = \sqrt{E}$。因此，每个类别的标准化残差为

$$\frac{O_i - E_i}{\sqrt{E_i}}$$

其中 i 指代类别（小号、中号等）。与通常一样，残差有正有负，直接相加会导致相互抵消；因此考虑它们的平方。

设 $O_1, O_2, ..., O_k$ 为 k 组中的观测计数，$E_1, E_2, ..., E_k$ 为在原假设下的相应预期计数。那么，只要所有 $E_i \ge 5$，**卡方检验统计量**

$$\chi^2 = \frac{(O_1 - E_1)^2}{E_1} + \frac{(O_2 - E_2)^2}{E_2} + ... + \frac{(O_k - E_k)^2}{E_k}$$

服从自由度为 $k - 1$ 的卡方分布。观测值与预期值之间的差异越大（反对 H0），$\chi^2$ 就越大，因此 p 值是该卡方分布的上尾面积。

与正态分布不同，$\chi^2$ 是一个分布族，其形状基于自由度而变化。它是右偏的，不像正态分布那样对称，如下方代码和生成的图所示。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import chi2

# Parameters for the chi-squared distributions
df_values = [2, 5, 10]  # Degrees of freedom
x = np.linspace(0, 20, 500)  # x-values for the plots

# Line styles and colors for the distributions
linestyles = ['-', '--', ':'];  colors = ['blue', 'green', 'red']

# Plotting the chi-squared distributions
plt.figure(figsize=(8, 5))

for df, ls, color in zip(df_values, linestyles, colors):
    y = chi2.pdf(x, df)  # Compute the PDF of the chi-squared distribution
    plt.plot(x, y, linestyle=ls, color=color, label=f"df={df}")

# Add title, labels, legend, and grid
plt.title("Chi-Squared Distributions with Different Degrees of Freedom")
plt.xlabel("x");  plt.ylabel("Probability Density")
plt.legend();  plt.grid(True);  plt.show()
```

对于我们的数据：

$$\chi^2 = \frac{(O_1 - E_1)^2}{E_1} + \frac{(O_2 - E_2)^2}{E_2} + ... + \frac{(O_k - E_k)^2}{E_k} =$$
$$\frac{(25 - 22.5)^2}{22.5} + \frac{(41 - 45)^2}{45} + ... + \frac{(68 - 67.5)^2}{67.5} =$$
$$0.278 + 0.356 + ... + 0.004 = 0.648$$

下面定义的函数计算了拟合优度方法的步骤，并绘制了一个自由度为 $df = k - 1 = 4 - 1 = 3$ 的卡方分布，其中阴影区域对应于 p 值，如下图所示。

```python
def GoodnessFit(Observed,BinNames,Pexpect):
    import numpy as np;  import matplotlib.pyplot as plt;  import pandas as pd
    from scipy.stats import chisquare;  from scipy.stats import chi2

    O = np.array(Observed);   P_exp = np.array(Pexpect);    n = len(O)
    total = np.sum(O);
    print("Total Observed = {:d} + {:d} + ... {:d} = {:d}"
          .format(O[0],O[1],O[n-1], total))
    E = total*P_exp;
    print("Expected frequencies = E = total*P_exp ={:d}*[{:.3f},{:.3f},...,{:.3f}]="
          .format(total,P_exp[0],P_exp[1],P_exp[n-1]))
    print('      [{:.3f},{:.3f},...,{:.3f}]'.format(E[0],E[1],E[n-1]))
    print('Residuals = (Observed - Expected)/sqrt(Expected) = ')
    print('=({:d}-{:.2f})/sqrt({:.2f}), ... , ({:d}-{:.2f})/sqrt({:.2f})\n'
          .format(O[0],E[0],E[0],O[n-1],E[n-1],E[n-1]))
    R = (O-E)/np.sqrt(E);   R2 = R**2;

    Frame = pd.DataFrame({'Observed': O, 'Expected P': P_exp, 'Expected': E,
                          'Residuals': R, 'Residuals**2': R2})
    Frame.index = BinNames;
    pd.set_option("display.precision", 4); print(Frame,'\n')

    df = len(O)-1; print("df = len(O)-1 ={:d}-1 = {:d}".format(len(O),df))
    X2 = np.sum(R2);

    print('Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2 ) = ')
    print('=({:d}-{:.2f})**2/{:.2f} +  ... + ({:d}-{:.2f})**2/{:.2f} = {:.3f}'
          .format(O[0],E[0],E[0],O[n-1],E[n-1],E[n-1],X2))

    pval = 1 - chi2.cdf(X2,df)
    print('p-value = 1 - chi2.cdf(X2,df) = ', pval, '\n')

    (X2, pval) = chisquare(f_obs=O,f_exp=E)
    print("From chisquare function: X2 = ", round(X2,3), '  pval = ', pval)

    x = np.arange(0, X2+10, 0.001)  #x-axis 0 to 20 with .001 steps
    P1 = plt.plot(x, chi2.pdf(x, df=df)) #plot Chi-square
    xR=np.arange(X2,X2+10,0.001)
    plt.fill_between(xR,chi2.pdf(xR, df=df),color='r') # filling for p-value
    plt.show(P1)

    Frame[['Observed','Expected']].plot(kind='bar')   # observed barplot
```

```python
GoodnessFit(Observed=[25, 41, 91, 68],
            BinNames=["Small","Medium","Large","X-Large"],
            Pexpect=[0.1, 0.2, 0.4, 0.3])
```

Total Observed = 25 + 41 + ... 68 = 225
Expected frequencies = E = total*P_exp =225*[0.100,0.200,...,0.300]=
    [22.500,45.000,...,67.500]
Residuals = (Observed - Expected)/sqrt(Expected) =
=(25-22.50)/sqrt(22.50), ... , (68-67.50)/sqrt(67.50)

| | 观测值 | 预期比例 | 预期值 | 残差 | 残差**2 |
|---|---|---|---|---|---|
| 小号 | 25 | 0.1 | 22.5 | 0.5270 | 0.2778 |
| 中号 | 41 | 0.2 | 45.0 | -0.5963 | 0.3556 |
| 大号 | 91 | 0.4 | 90.0 | 0.1054 | 0.0111 |
| 加大号 | 68 | 0.3 | 67.5 | 0.0609 | 0.0037 |

df = len(O)-1 =4-1 = 3
Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) =
=(25-22.50)**2/22.50 + ... + (68-67.50)**2/67.50 = 0.648
p-value = 1 - chi2.cdf(X2,df) = 0.8853267818237286

From chi-squared function: X2 = 0.648 pval = 0.8853267818237286

对于我们的示例，观测值 O 非常接近期望值 E，导致 χ² = 0.648 非常小，从而得到一个非常大的 p 值 = 0.8853268 > 0.05，如上图卡方分布所示。因此，没有足够的证据拒绝 H0，观测到的T恤销售遵循预期比例。我们也可以从上方观测值和预期值的并列条形图中看出这一点。

## 示例

以下是某医院急诊室上个月的入院数据。为了合理分配资源，调查入院人数是否按星期几*均匀*分布。

H0：医院入院人数的观测值遵循预期比例 O ≈ E（7天等可能，因此 pᵢ = 1/7）。
H1：观测值不遵循预期比例 O ≠ E。

```python
GoodnessFit(Observed=[99,72,69,62,67,74,92],
            BinNames=['Sun','Mon','Tue','Wed','Thr','Fri','Sat'],
            Pexpect=[1/7,1/7,1/7,1/7,1/7,1/7,1/7])
```

Total Observed = 99 + 72 + ... 92 = 535
Expected frequencies = E = total*P_exp =535*[0.143,0.143,...,0.143]=
[76.429,76.429,...,76.429]
Residuals = (Observed - Expected)/sqrt(Expected) =
=(99-76.43)/sqrt(76.43), ... , (92-76.43)/sqrt(76.43)

| | 观测值 | 预期比例 | 预期值 | 残差 | 残差**2 |
|---|---|---|---|---|---|
| 周日 | 99 | 0.1429 | 76.4286 | 2.5819 | 6.6660 |
| 周一 | 72 | 0.1429 | 76.4286 | -0.5066 | 0.2566 |
| 周二 | 69 | 0.1429 | 76.4286 | -0.8497 | 0.7220 |
| 周三 | 62 | 0.1429 | 76.4286 | -1.6504 | 2.7239 |
| 周四 | 67 | 0.1429 | 76.4286 | -1.0785 | 1.1632 |
| 周五 | 74 | 0.1429 | 76.4286 | -0.2778 | 0.0772 |
| 周六 | 92 | 0.1429 | 76.4286 | 1.7812 | 3.1725 |

df = len(O)-1 =7-1 = 6
Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2 ) =
=(99-76.43)**2/76.43 + ... + (92-76.43)**2/76.43 = 14.781
p-value = 1 - chi2.cdf(X2,df) = 0.022027570437209598

From chi-squared function: X2 = 14.781 pval = 0.022027570437209612

将观测值相加，我们得到 $Total = 535$。如果观测值遵循预期比例，则周日预计有 $535 \cdot \frac{1}{7} \approx 76.429$ 例入院，其他日子相同。所有预期值均在上表中给出，*且没有低于5*。由此产生的检验统计量 $\chi^2$ 为：

$$\chi^2 = \frac{(O_1 - E_1)^2}{E_1} + \frac{(O_2 - E_2)^2}{E_2} + \dots + \frac{(O_k - E_k)^2}{E_k} =$$

$$\frac{(99 - 76.429)^2}{76.429} + \frac{(72 - 76.429)^2}{76.429} + ... \frac{(92 - 76.429)^2}{76.429} =$$

$$6.666 + 0.257 + ... + 3.172 = 14.781$$

$\chi^2$ 的自由度为 $df = k - 1 = 7 - 1 = 6$。

自由度为 $df = k - 1 = 7 - 1 = 6$ 的 $\chi^2 = 14.781$ 足够大，从而产生一个小的 p 值 $= 0.0220276 < 0.05$，如上图卡方分布所示。因此，有足够的证据拒绝 H0，即一周中不同日期的观测呼叫并非均匀分布。从表中我们可以看到，周末当常规医生不可用时，急诊就诊更多。我们也可以从上图观测值和预期值的并列条形图中看到这一点。

## 示例

在 HELPct 文件中关于药物滥用者健康数据，调查物质变量在酒精、可卡因和海洛因之间是否均匀分布。

请注意，我们使用 value_counts() 来获取每个物质水平的计数。

$H0$：药物滥用者在各组中的观测值遵循预期比例 $O \approx E$（等可能）。

$H1$：观测值不遵循预期比例或 $O \neq E$。

```
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPct.csv"
mydata = pd.read_csv(url)   # save as mydata file
counts = mydata['substance'].value_counts(); counts
```

```
substance
alcohol    177
cocaine    152
heroin     124
Name: count, dtype: int64
```

```
GoodnessFit(Observed=[177,152,124],
            BinNames=['alcohol','cocaine','heroin'],
            Pexpect=[1/3,1/3,1/3])
```

总观测值 = 177 + 152 + ... 124 = 453
预期频率 = E = 总数*预期比例 =453*[0.333,0.333,...,0.333]=
[151.000,151.000,...,151.000]
残差 = (观测值 - 预期值)/sqrt(预期值) =
=(177-151.00)/sqrt(151.00), ... , (124-151.00)/sqrt(151.00)

观测值  预期值 P 预期值  残差  残差**2

## 拟合优度

| | | | | | |
|---|---|---|---|---|---|
| alcohol | 177 | 0.3333 | 151.0 | 2.1158 | 4.4768 |
| cocaine | 152 | 0.3333 | 151.0 | 0.0814 | 0.0066 |
| heroin | 124 | 0.3333 | 151.0 | -2.1972 | 4.8278 |

```
df = len(O)-1 =3-1 = 2
Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2 ) =
=(177-151.00)**2/151.00 + ... + (124-151.00)**2/151.00 = 9.311
p-value = 1 - chi2.cdf(X2,df) = 0.009507929549892102

From chi-squared function: X2 = 9.311   pval = 0.009507929549892056
```

观测值总和为 $Total = 453$。如果观测值遵循预期比例，则每种物质的预期计数应为 $453 \cdot \frac{1}{3} = 151$（*且没有低于5*）。由此产生的检验统计量 $\chi^2$ 为：

$$\chi^2 = \frac{(O_1 - E_1)^2}{E_1} + \frac{(O_2 - E_2)^2}{E_2} + \dots + \frac{(O_k - E_k)^2}{E_k} =$$

$$\frac{(177 - 151)^2}{151} + \frac{(152 - 151)^2}{151} + \frac{(124 - 151)^2}{151} =$$

$$4.477 + 0.007 + 4.828 = 9.311$$

自由度为 $df = k - 1 = 3 - 1 = 2$ 的卡方分布如上图所示。此处，$\chi^2 = 9.311$，由此产生的 p 值 $= 0.0095 < 0.05$，如上图卡方分布所示。因此，有足够的证据拒绝 H0；物质并非均匀分布。酒精成瘾者多于其他任何种类。我们也可以从上图观测值和预期值的并列条形图中看到这一点。

## 示例

一包 M&M 糖果应包含 23% 蓝色、23% 橙色、15% 绿色、15% 黄色、12% 红色和 12% 棕色糖果。随机抽取几包样本并计数不同颜色。观测计数是否遵循声称的比例？

$H0$：颜色的观测计数遵循预期比例 $O \approx E$。
$H1$：观测值不遵循预期比例或 $O \neq E$。

```
GoodnessFit(Observed=[58, 69, 50, 42, 41, 29],
           BinNames=["Blue","Orange","Green","Yellow","Red","Brown"],
           Pexpect=[0.23,0.23,0.15,0.15,0.12,0.12])
```

```
Total Observed = 58 + 69 + ... 29 = 289
Expected frequencies = E = total*P_exp =289*[0.230,0.230,...,0.120]=
[66.470,66.470,...,34.680]
Residuals = (Observed - Expected)/sqrt(Expected) =
=(58-66.47)/sqrt(66.47), ... , (29-34.68)/sqrt(34.68)

         Observed  Expected P  Expected  Residuals  Residuals**2
Blue          58      0.23    66.47    -1.0389      1.0793
Orange        69      0.23    66.47     0.3103      0.0963
Green         50      0.15    43.35     1.0100      1.0201
Yellow        42      0.15    43.35    -0.2050      0.0420
Red           41      0.12    34.68     1.0732      1.1517
Brown         29      0.12    34.68    -0.9645      0.9303

df = len(O)-1 =6-1 = 5
Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2 ) =
=(58-66.47)**2/66.47 + ... + (29-34.68)**2/34.68 = 4.320
p-value = 1 - chi2.cdf(X2,df) =  0.5043501118366657
```

来自卡方函数：X2 = 4.32 pval = 0.5043501118366656

观测值总和为 *Total* = 289。如果它们遵循预期比例，则应有 289 · 0.23 ≈ 66.47 个蓝色，等等。预期值在上表中，*且没有低于5*。由此产生的检验统计量 χ² 为：

$\chi^2 = \frac{(O_1 - E_1)^2}{E_1} + \frac{(O_2 - E_2)^2}{E_2} + \dots + \frac{(O_k - E_k)^2}{E_k} =$

$\frac{(58 - 66.47)^2}{66.47} + \frac{(69 - 66.47)^2}{66.47} + \dots + \frac{(29 - 34.68)^2}{34.68} =$

$1.079 + 0.096 + \dots + 0.93 = 4.32$

自由度为 $df = k - 1 = 6 - 1 = 5$ 的卡方分布如上图所示。$\chi^2 = 4.32$ 较小，产生一个非常大的 p 值 = 0.5044 > 0.05（非常大的右尾），如上图卡方分布所示。因此，没有足够的证据拒绝 H0，所以观测到的糖果颜色遵循制造商的比例声明。我们也可以从上图观测值和预期值的并列条形图中看到这一点。

## 示例

对于许多数值数据集，首位数字分布惊人地严重右偏（本福特定律）：首位 1 - 30% 可能，首位 2 - 17.6%，...，首位 9 < 5%。如果它们均匀分布，则九个数字中的每一个出现的概率约为 11.1%。首位数字 $d = 1, 2, ..., 9$ 的概率分布公式为：

$P(d) = \log_{10}(d + 1) - \log_{10}(d) = \log_{10}(1 + 1/d)$

来自一份大型财务文件的首位数字观测计数如下。它们是否遵循本福特定律？

$H0$：首位数字的观测值遵循预期比例 $O \approx E$。
$H1$：观测值不遵循预期比例或 $O \neq E$。

```
import numpy as np
nv = np.arange(1,10)
P_exp = np.array(np.log10(nv+1)-np.log10(nv)); P_exp
# log10(2)-log10(1), log10(3)-log10(2), log10(4)-log10(3)
```

```
array([0.30103   , 0.17609126, 0.12493874, 0.09691001, 0.07918125,
       0.06694679, 0.05799195, 0.05115252, 0.04575749])
```

```
GoodnessFit(Observed=[1110,601,462,345,260,223,205,180,156],
            BinNames=["1","2","3","4","5","6","7","8","9"],
            Pexpect=P_exp)
```

总观测值 = 1110 + 601 + ... 156 = 3542
预期频率 = E = 总数*预期比例 = 3542*[0.301,0.176,...,0.046]=
[1066.248,623.715,...,162.073]

## 拟合优度

残差 = (观测值 - 期望值)/sqrt(期望值) =
=(1110-1066.25)/sqrt(1066.25), ... , (156-162.07)/sqrt(162.07)

| 观测值 | 期望概率 P | 期望值 | 残差 | 残差**2 |
|---|---|---|---|---|
| 1 | 1110 | 0.3010 | 1066.2482 | 1.3399 | 1.7953 |
| 2 | 601 | 0.1761 | 623.7152 | -0.9095 | 0.8273 |
| 3 | 462 | 0.1249 | 442.5330 | 0.9254 | 0.8564 |
| 4 | 345 | 0.0969 | 343.2553 | 0.0942 | 0.0089 |
| 5 | 260 | 0.0792 | 280.4600 | -1.2217 | 1.4926 |
| 6 | 223 | 0.0669 | 237.1255 | -0.9173 | 0.8415 |
| 7 | 205 | 0.0580 | 205.4075 | -0.0284 | 0.0008 |
| 8 | 180 | 0.0512 | 181.1822 | -0.0878 | 0.0077 |
| 9 | 156 | 0.0458 | 162.0730 | -0.4770 | 0.2276 |

```
df = len(O)-1 =9-1 = 8
Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2 ) =
=(1110-1066.25)**2/1066.25 + ... + (156-162.07)**2/162.07 = 6.058
p-value = 1 - chi2.cdf(X2,df) = 0.6407462181172101
```

根据卡方函数：X2 = 6.058 p值 = 0.6407462181172101

![](img/aa8582c786706f354ba20892f12a1da1_165_0.png)

![](img/aa8582c786706f354ba20892f12a1da1_166_0.png)

观测计数总和为 $Total = 3542$。如果观测计数遵循期望比例，那么首位数字为1的期望数量应为 $3542 \cdot 0.301 \approx 1066.248$，依此类推。期望值显示在表格和上图中，*没有一个低于5*。由此得到的检验统计量 $\chi^2$ 为：

$$\chi^2 = \frac{(O_1 - E_1)^2}{E_1} + \frac{(O_2 - E_2)^2}{E_2} + \dots + \frac{(O_k - E_k)^2}{E_k} =$$

$$\frac{(1110 - 1066.248)^2}{1066.248} + \frac{(601 - 623.715)^2}{623.715} + \dots \frac{(156 - 162.073)^2}{162.073} =$$

$$1.795 + 0.827 + \dots + 0.228 = 6.058$$

$\chi^2$ 服从自由度为 $df = k - 1 = 9 - 1 = 8$ 的卡方分布，如上图所示。此处，$\chi^2 = 6.058$ 非常小，导致 p值非常大，$= 0.64 > 0.05$（上图中卡方分布的右侧尾部）。因此，没有足够的证据拒绝原假设 H0；该财务报告中观测到的首位数字分布遵循本福特定律。我们也可以从上图中观测值和期望值的并列条形图中看出这一点。

## 6.2 列联表中的卡方独立性检验

本节研究分类数据的频率计数二维列联表，以评估这两个变量之间是否存在依赖关系。

**示例**
一家保健品公司声称其提取物能有效预防普通感冒病毒。将健康的志愿者随机分组，分别给予安慰剂、低剂量或高剂量的补充剂，并暴露于感冒病毒。结果总结在下表中。在5%的显著性水平下，检验感冒感染是否与治疗组独立（即行变量和列变量独立）的声明。

| | 安慰剂 | 低剂量 | 高剂量 | 合计 |
|---|---|---|---|---|
| 感染 | 10 | 28 | 31 | 69 |
| 未感染 | 40 | 60 | 64 | 164 |
| 合计 | 50 | 88 | 95 | 233 |

*H0*：感染与治疗独立（即**行变量和列变量独立**）。
*H1*：**不独立**。
再次使用 $\chi^2$ 统计量方法，但期望计数是多少？像往常一样，首先假设 H0 为真——感染与治疗组独立。让我们关注左上角的特定单元格：

$P(\text{感染且使用安慰剂}) = [H0 \text{ 为真} \implies \text{独立}] =$

$P(\text{感染}) \cdot P(\text{安慰剂}) = \frac{69}{233} \cdot \frac{50}{233}$

因此，该单元格的期望计数应为：

$E = (\text{总计}) \cdot (\text{概率}) = 233 \cdot \frac{69}{233} \cdot \frac{50}{233} = \frac{69 \cdot 50}{233}$

因此，每个单元格的期望值由下式给出：

$E = \frac{(\text{行合计}) \cdot (\text{列合计})}{\text{总计}}$

因此：

$$E_{1,1} = \frac{69 \cdot 50}{233} = 14.807$$

$$E_{1,2} = \frac{69 \cdot 88}{233} = 26.06$$

$$E_{2,3} = \frac{164 \cdot 95}{233} = 66.87$$

给定期望计数后，进行与拟合优度相同的 $\chi^2$ 计算，但自由度为：

$$df = (\text{行数} - 1)(\text{列数} - 1) = (2 - 1)(3 - 1) = 2$$

为了说明这个自由度，让我们考虑与上面相同的列联表，但只指定两个单元格的值。那么所有其他条目都可以通过从总计中减去得到。例如，感染且高剂量的条目是 $69 - 10 - 28 = 31$，或未感染且安慰剂的条目是 $50 - 10 = 40$。

| | 安慰剂 | 低剂量 | 高剂量 | 合计 |
|---|---|---|---|---|
| 感染 | 10 | 28 | ? | 69 |
| 未感染 | ? | ? | ? | 164 |
| 合计 | 50 | 88 | 95 | 233 |

$\chi^2$ 统计量为

$$\chi^2 = \frac{(O_{1,1} - E_{1,1})^2}{E_{1,1}} + \frac{(O_{2,1} - E_{2,1})^2}{E_{2,1}} + ... + \frac{(O_{2,3} - E_{2,3})^2}{E_{2,3}} =$$

$$\frac{(10 - 14.807)^2}{14.807} + \frac{(28 - 26.060)^2}{26.060} + ... + \frac{(64 - 66.867)^2}{66.867} =$$

$$1.56 + 0.144 + ... + 0.123 = 2.837$$

$\chi^2$ 服从自由度为 $df = (2 - 1)(3 - 1) = 2$ 的卡方分布，如下图所示。$\chi^2 = 2.837$ 非常小，导致 p值非常大，$= 0.2420422 > 0.05$（图中的右侧尾部）。因此，没有足够的证据拒绝 H0，所以感染与治疗组独立，这意味着该补充剂无效。注意下面的代码中，计数必须逐列输入，行名在数据框索引中。第二张图显示了数据的堆叠条形图。

```
[ ]: def ChiSqIndependence(Observed):
    import numpy as np;  import matplotlib.pyplot as plt;
    import pandas as pd;  from scipy.stats import chi2_contingency;
    from scipy.stats import chi2

    O = Observed;  nr = Observed.shape[0];  nc = Observed.shape[1];

    Om = pd.DataFrame.copy(O)   # creating margins
    Om['Sum'] = O.sum(axis=1)
    rowsum = O.sum(axis=1)
    colsum = O.sum(axis=0)
    Om.loc[len(Om.index)] = colsum.tolist() + [O.sum().sum()]
    print(Om)
    print('nr, nc = ', nr,nc)

    chi_val, p_val, dof, E =  chi2_contingency(O,correction=False)

    print('Expected in cell E00 = {:d}*{:d}/{:d} = {:.3f}'
          .format(rowsum[0],colsum[0],O.sum().sum(),E[0,0]))
    print('Expected in cell E01 = {:d}*{:d}/{:d} = {:.3f}'
          .format(rowsum[0],colsum[1],O.sum().sum(),E[0,1]))
    print('Expected in the last cell = {:d}*{:d}/{:d} = {:.3f}'
          .format(rowsum[nr-1],colsum[nc-1],O.sum().sum(),E[nr-1,nc-1]))

    print('Chi-Squared = sum( (O-E)**2/E ) = sum( Residuals**2 ) = ')
    print('=({:d}-{:.2f})**2/{:.2f} +  ... + ({:d}-{:.2f})**2/{:.2f} = {:.3f}'
    .format(O.iloc[0,0],E[0,0],E[0,0],O.iloc[nr-1,nc-1], \n            E[nr-1,nc-1],E[nr-1,nc-1],chi_val))

    print('degree of freedom = df =(nr-1)(nc-1)= ({:d}-1)({:d}-1) = {:d}'
          .format(nr,nc,dof))
    pval = 1 - chi2.cdf(chi_val,df=dof)
    print('pval = 1 - chi2.cdf(X2,df) = ',pval,'\n')

    print("From built-in chi-squared : X2 = ", round(chi_val,3), '  pval = ',
    pval)
    print("Expected: ")
    print(E)

    from scipy.stats import chi2
    x = np.arange(0, chi_val+10, 0.001)
    P1 = plt.plot(x, chi2.pdf(x, df=dof))
    xR=np.arange(chi_val,chi_val+10,0.001)
    plt.fill_between(xR,chi2.pdf(xR, df=dof),color='r') # filling for p-value
    plt.show(P1)
    O.plot.bar(stacked=True)
```

```
[ ]: import pandas as pd
O = pd.DataFrame({'Placebo':[10,40], 'LowDose':[28,60], 'HighDose':[31,64]},
                 index= ['Infected','NotInfected'])
```

160

拟合优度与列联表

```
ChiSqIndependence(0)
```

```
Placebo LowDose HighDose Sum
Infected 10 28 31 69
NotInfected 40 60 64 164
2 50 88 95 233
nr, nc = 2 3
Expected in cell E00 = 69*50/233 = 14.807
Expected in cell E01 = 69*88/233 = 26.060
Expected in the last cell = 164*95/233 = 66.867
Chi-Squared = sum( (O-E)**2/E ) = sum( Residuals**2 ) =
=(10-14.81)**2/14.81 + ... + (64-66.87)**2/66.87 = 2.837
degree of freedom = df =(nr-1)(nc-1)= (2-1)(3-1) = 2
pval = 1 - chi2.cdf(X2,df) = 0.24204221633323164

From built-in chi-squared : X2 = 2.837 pval = 0.24204221633323164
Expected:
[[14.80686695 26.06008584 28.13304721]
 [35.19313305 61.93991416 66.86695279]]
```

![](img/aa8582c786706f354ba20892f12a1da1_170_0.png)

## 双向列联表中的卡方独立性检验

请注意，当只有两行（如本例）或只有两列时，我们可以从比例比较的角度来看待这个问题：
$H_0: p_1 = p_2 = p_3$ 各治疗组中感染个体的比例相同。
$H_1$：至少有一个比例不同。
因此，这是之前研究过的双比例检验的推广。事实上，我们示例中感染个体的比例分别如下所示，对应于安慰剂组、低剂量组和高剂量补充剂组。

```
[ ]: 0.iloc[0,:]/0.sum(axis=0)
```

```
[ ]: Placebo    0.200000
    LowDose    0.318182
    HighDose   0.326316
    dtype: float64
```

```
[ ]:
```

**示例**
一家民意调查公司进行了一项研究，以确定随机选择的、具有不同党派归属的受访者对国家医疗保健计划的支持度。数据如下方代码所示。检验响应与党派归属无关（即行变量和列变量独立）的主张。

$H_0$：响应与党派归属无关（即行变量和列变量独立）
$H_1$：相关。

让我们从代码开始，然后解释步骤。请注意，所有期望频数都不低于5，因此$\chi^2$检验的适用性假设成立。

```
[ ]: import pandas as pd
0 = pd.DataFrame({'Support':[250,431,320], 'Oppose':[489,220,298]},
                 index= ['Republicans','Democrats','Independents'])
ChiSqIndependence(0)
```

| | 支持 | 反对 | 总计 |
|---|---|---|---|
| 共和党人 | 250 | 489 | 739 |
| 民主党人 | 431 | 220 | 651 |
| 独立人士 | 320 | 298 | 618 |
| 3 | 1001 | 1007 | 2008 |

nr, nc = 3 2
单元格E00的期望频数 = 739*1001/2008 = 368.396
单元格E01的期望频数 = 739*1007/2008 = 370.604
最后一个单元格的期望频数 = 618*1007/2008 = 309.923
卡方值 = sum( (O-E)**2/E )= sum( 残差**2 ) =
=(250-368.40)**2/368.40 + ... + (298-309.92)**2/309.92 = 146.450
自由度 = df =(nr-1)(nc-1)= (3-1)(2-1) = 2
p值 = 1 - chi2.cdf(X2,df) = 0.0
根据内置卡方函数：X2 = 146.45 p值 = 0.0
期望频数：
[[368.39591633 370.60408367]
 [324.52739044 326.47260956]
 [308.07669323 309.92330677]]

## 双向列联表中的卡方独立性检验

$\chi^2 = 146.45$ 非常大，产生的p值极小 $= 1.5803313 \cdot 10^{-32} \ll 0.05$，因此有充分证据拒绝H0，如上图卡方分布所示。对国家计划的响应在很大程度上取决于党派归属——共和党人大多反对任何国家计划，民主党人大多支持，而独立人士大约各占一半。我们也可以从上面的堆叠条形图中看出这一点。

此表中只有两列，因此问题可以从比例比较的角度重写：
$H_0 : p_1 = p_2 = p_3$ 各党派的支持比例相同。
$H_1$：至少有一个比例不同。
我们示例中各党派的支持比例如下所示，分别对应共和党人、民主党人和独立人士，并且根据问题结果，它们存在显著差异。

```
python
[ ]: 0.iloc[:,0]/0.sum(axis=1)
```

```
[ ]: Republicans    0.338295
    Democrats      0.662058
    Independents   0.517799
    dtype: float64
```

## 示例

一项关于按社会阶层划分的购物习惯的营销研究产生了以下数据。调查品牌选择是否与社会阶层无关（即行变量和列变量独立）。

$H_0$：品牌选择与社会阶层无关（即行变量和列变量独立）。
$H_1$：相关。

以下所有期望频数均不小于5，因此χ²方法适用。

```
import pandas as pd
O = pd.DataFrame({'Upper Class':[130,30,20,20], 'Middle Class':
    [100,400,60,40],
    'Low Class':[70,70,20,40]},
    index= ['Brand A','Brand B','Brand C','Brand D'])
ChiSqIndependence(O)
```

| | 上层阶级 | 中层阶级 | 下层阶级 | 总计 |
|---|---|---|---|---|
| 品牌A | 130 | 100 | 70 | 300 |
| 品牌B | 30 | 400 | 70 | 500 |
| 品牌C | 20 | 60 | 20 | 100 |
| 品牌D | 20 | 40 | 40 | 100 |
| 4 | 200 | 600 | 200 | 1000 |

nr, nc = 4 3
单元格E00的期望频数 = 300*200/1000 = 60.000
单元格E01的期望频数 = 300*600/1000 = 180.000
最后一个单元格的期望频数 = 100*200/1000 = 20.000
卡方值 = sum( (O-E)**2/E )= sum( 残差**2 ) =
=(130-60.00)**2/60.00 + ... + (40-20.00)**2/20.00 = 236.889
自由度 = df =(nr-1)(nc-1)= (4-1)(3-1) = 6
p值 = 1 - chi2.cdf(X2,df) = 0.0

根据内置卡方函数：X2 = 236.889 p值 = 0.0
期望频数：
[[ 60. 180. 60.]
 [100. 300. 100.]
 [ 20. 60. 20.]
 [ 20. 60. 20.]]

## 双向列联表中的卡方独立性检验

$\chi^2 = 236.89$ 非常大，产生的p值基本为0 $= 2.591575 \cdot 10^{-49} \ll 0.05$，如上图卡方分布所示。有充分证据拒绝H0——品牌选择在很大程度上取决于社会阶层。我们也可以从上面的堆叠条形图中看出这一点。请注意，在这种情况下，行和列的水平超过两个，因此这个问题不能被视为比例检验。

## 示例

再次考虑HELPrct数据文件。在5%的显著性水平下，检验性别（**sex**）与首选物质（**substance**）无关的主张。

$H_0$：物质与性别无关（即行变量和列变量独立）。
$H_1$：相关。

首先，由于数据文件可用，使用`pd.crosstab()`对**substance**和**sex**进行制表（行和列名称自动分配）。其输出直接输入到我的函数中。所有期望频数都不低于5，因此可以应用$\chi^2$检验。

```
import pandas as pd
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)

O = pd.crosstab(mydata.substance, mydata.sex, margins=False)
ChiSqIndependence(O)
```

## 拟合优度与列联表

| 性别 | 女性 | 男性 | 总计 |
|---|---|---|---|
| 物质 | | | |
| 酒精 | 36 | 141 | 177 |
| 可卡因 | 41 | 111 | 152 |
| 海洛因 | 30 | 94 | 124 |
| 3 | 107 | 346 | 453 |

```
nr, nc = 3 2
单元格E00的期望频数 = 177*107/453 = 41.808
单元格E01的期望频数 = 177*346/453 = 135.192
最后一个单元格的期望频数 = 124*346/453 = 94.711
卡方值 = sum( (O-E)**2/E )= sum( 残差**2 ) =
=(36-41.81)**2/41.81 + ... + (94-94.71)**2/94.71 = 2.026
自由度 = df =(nr-1)(nc-1)= (3-1)(2-1) = 2
p值 = 1 - chi2.cdf(X2,df) = 0.3630623650067597
```

```
根据内置卡方函数：X2 = 2.026 p值 = 0.3630623650067597
期望频数：
[[ 41.80794702 135.19205298]
 [ 35.90286976 116.09713024]
 [ 29.28918322  94.71081678]]
```

## 双向列联表中的卡方独立性检验

$\chi^2 = 2.026$ 非常小，导致p值很大 $= 0.363 > 0.05$，如上图卡方分布所示。因此，*没有*足够证据拒绝H0——物质与性别无关。上面的堆叠条形图也显示了这一点。

由于只有两列，问题可以重新表述为比例检验：
$H_0: p_1 = p_2 = p_3$ 各物质中男性的比例相同。
$H_1$：至少有一个比例不同。
每种物质中观察到的男性比例如下：

```
[ ]: 0.iloc[:,1]/0.sum(axis=1)
```

```
[ ]: substance
alcohol    0.796610
cocaine    0.730263
heroin     0.758065
dtype: float64
```

根据结果，这些比例*没有*显著差异。

## 示例

让我们回到前一章考虑过的一个例子。首先，我们重复主要思想：100名使用Barron指南准备的学生中有87人通过了医学院入学考试MCAT，而120名使用Princeton指南的学生中有91人通过了。在1%的显著性水平下是否存在显著差异？在5%的水平下呢？我们将此问题重新表述为列联表如下：检验通过与否与所使用的复习类型无关（即，

## 双向列联表中的卡方独立性检验

行变量和列变量是独立的）。

```python
import pandas as pd
O = pd.DataFrame({'Barrons':[87,13], 'Princeton':[91,29]},
                 index= ['Passed','Failed'])
ChiSqIndependence(O)
```

|          | Barrons | Princeton | Sum  |
|----------|---------|-----------|------|
| Passed   | 87      | 91        | 178  |
| Failed   | 13      | 29        | 42   |
| Sum      | 100     | 120       | 220  |

nr, nc = 2, 2
单元格 E00 的期望频数 = 178*100/220 = 80.909
单元格 E01 的期望频数 = 178*120/220 = 97.091
最后一个单元格的期望频数 = 42*120/220 = 22.909
卡方值 = sum( (O-E)**2/E )= sum( 残差**2 ) =
=(87-80.91)**2/80.91 + ... + (29-22.91)**2/22.91 = 4.403
自由度 = df =(nr-1)(nc-1)= (2-1)(2-1) = 1
p值 = 1 - chi2.cdf(X2,df) = 0.03586871998573926

根据内置卡方函数：X2 = 4.403 p值 = 0.03586871998573926
期望频数：
[[80.90909091 97.09090909]
 [19.09090909 22.90909091]]

![](img/aa8582c786706f354ba20892f12a1da1_178_0.png)

$\chi^2 = 4.4033$ 得到的 p 值 $= 0.0358 > 0.01$，如上图卡方分布所示。因此，在 0.01 的显著性水平下，*没有*足够的证据拒绝原假设 H0，所以在这一更严格的水平下，MCAT 通过与否与备考类型是独立的。我们也可以从上面的堆叠条形图中看出这一点。另一方面，如果使用 $\alpha = 0.05$，我们就会拒绝 H0。

将这些结果与上一章的两比例检验进行比较，我们注意到 p 值是相同的，并且 $z^2 = 2.098^2 = 4.4033 = \chi^2$，这在一般情况下是成立的。

![](img/aa8582c786706f354ba20892f12a1da1_179_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 7 均值的推断

在前面的章节中，我们专注于分类变量，因此只能考虑计数和比例。在本章中，我们将研究数值变量，因此可以考虑均值检验。

## 7.1 单样本均值检验

类似于用正态分布对样本比例 $\hat{p}$ 进行建模，样本均值 $\bar{x}$ 也可以用正态分布建模，如下所示。

### 均值的中心极限定理

如果从一个具有**任意分布**、均值为 $\mu$、标准差为 $\sigma$ 的总体中抽取一个大小为 $n$ 的独立观测样本，并且样本量足够大，那么样本均值 $\bar{x}$ 的抽样分布将近似正态分布，其

$$均值 = \mu \qquad 标准误 = SE = \frac{\sigma}{\sqrt{n}} \qquad (7.1)$$

另外请注意，*如果原始总体分布是正态的*，那么该定理对**任意大小**的样本都成立。

值得注意的是，这对*任何分布*都成立，原始分布*不必是钟形的*。证明这个定理，就像证明比例的中心极限定理（CLT）一样，需要更高级的课程，但可以通过模拟再次说明。我们使用总是右偏的指数分布，如下图所示。排队等待时间或某些设备的使用寿命往往具有这种右偏分布。我们在这里纯粹是为了说明目的而使用它。

```python
from scipy.stats import expon; import pandas as pd;
import matplotlib.pyplot as plt; import numpy as np;
L = 0.5; # 形状参数 lambda，尺度 = 1 / lambda = 均值
xv = np.arange(0,5,0.2)
dv1 = expon.pdf(x=xv,scale=1/L)
plt.plot(xv,dv1,'r-',label='L=0.5')
```

```python
L = 1;
dv2 = expon.pdf(x=xv,scale=1/L)
plt.plot(xv,dv2,'g--',label='L=1')

L = 2;
dv3 = expon.pdf(x=xv,scale=1/L)
plt.plot(xv,dv3,'b-.',label='L=2')
plt.legend()
```

![](img/aa8582c786706f354ba20892f12a1da1_182_0.png)

下面的代码模拟了来自均值为 1/2 的指数分布的样本均值的分布。样本量为 n = 100。

```python
# 模拟样本均值，样本量 n = 100
import seaborn as sns; import numpy as np

L = 2;
n = 100; numsamples = 20000
xv = np.repeat(0.0,numsamples)  # 样本均值
for j in range(numsamples):
    onesample = np.random.exponential(scale=1/L, size=n)
    xv[j] = np.mean(onesample)

sns.histplot(xv,bins=14)  # 创建样本均值的直方图
xvbar = np.mean(xv); # 样本均值的均值
xvsd1 = np.std(xv,ddof=1);  # 样本均值的标准差
print('xvbar = {:.6f}, mu = {:.1f}, xvsd1 = {:.6f}, sig/sqrt(n) = {:.6f}'
      .format(xvbar, 1/L, xvsd1, (1/L)/np.sqrt(n)))
```

xvbar = 0.499573, mu = 0.5, xvsd1 = 0.050356, sig/sqrt(n) = 0.050000

![](img/aa8582c786706f354ba20892f12a1da1_183_0.png)

如上图所示，样本均值的分布（**抽样分布**）是对称的钟形（*正态分布*）。这个样本均值分布的中心（*均值*）非常接近原始总体均值 $\mu = \frac{1}{\lambda} = \frac{1}{2}$。标准差（**标准误**）$SE$ 也非常接近中心极限定理预测的值 $SE = \frac{\sigma}{\sqrt{n}} = \frac{\frac{1}{\lambda}}{\sqrt{n}} = \frac{0.5}{\sqrt{100}} = 0.05$。

如果我们尝试用更小的样本量 $n = 30$ 运行，它仍然有效。均值仍然是 0.5，但标准差增加了。

```python
# 模拟样本均值，样本量 n = 30
import seaborn as sns; import numpy as np

L = 2;
n = 40; numsamples = 10000
xv = np.repeat(0.0,numsamples)  # 样本均值
for j in range(numsamples):
    onesample = np.random.exponential(scale=1/L, size=n)
    xv[j] = np.mean(onesample)

sns.histplot(xv,bins=14)   # 创建样本均值的直方图
xvbar = np.mean(xv); # 样本均值的均值
xvsd1 = np.std(xv,ddof=1); # 样本均值的标准差
print('xvbar = {:.6f}, mu = {:.1f}, xvsd1 = {:.6f}, sig/sqrt(n) = {:.6f}'
      .format(xvbar, 1/L, xvsd1, (1/L)/np.sqrt(n)))
```

xvbar = 0.499090, mu = 0.5, xvsd1 = 0.079335, sig/sqrt(n) = 0.079057

![](img/aa8582c786706f354ba20892f12a1da1_184_0.png)

下面的模拟显示了一个非常小的样本量 $n = 10$，其分布是右偏的，不再是钟形，如图所示。

```python
# 模拟样本均值，小样本量 n = 10
import seaborn as sns; import numpy as np

L = 2;
n = 10; numsamples = 10000
xv = np.repeat(0.0,numsamples) # 样本均值
for j in range(numsamples):

    onesample = np.random.exponential(scale=1/L, size=n)
    xv[j] = np.mean(onesample)

sns.histplot(xv,bins=14) # 创建样本均值的直方图
xvbar = np.mean(xv); # 样本均值的均值
xvsd1 = np.std(xv,ddof=1); # 样本均值的标准差
print('xvbar = {:.6f}, mu = {:.1f}, xvsd1 = {:.6f}, sig/sqrt(n) = {:.6f}'
      .format(xvbar, 1/L, xvsd1, (1/L)/np.sqrt(n)))
```

![](img/aa8582c786706f354ba20892f12a1da1_185_0.png)

xvbar = 0.498134, mu = 0.5, xvsd1 = 0.156169, sig/sqrt(n) = 0.158114

然而，让我们用 $n = 10$ 重新运行之前的模拟，但这次是从标准正态分布中抽样。这再次得到了一个正态的抽样分布，如下图所示，这说明了中心极限定理末尾提到的观点：对于正态的底层分布，中心极限定理对任何大小的样本都成立。

```python
# 模拟样本均值，小样本量 n = 10
import seaborn as sns; import numpy as np

n = 10; numsamples = 10000
xv = np.repeat(0.0,numsamples)  # 样本均值
for j in range(numsamples):

    onesample = np.random.normal(size=n)
    xv[j] = np.mean(onesample)

sns.histplot(xv,bins=14)   # 创建样本均值的直方图
xvbar = np.mean(xv); # 样本均值的均值
xvsd1  = np.std(xv,ddof=1);  # 样本均值的标准差
print('xvbar = {:.6f}, mu = {:.1f}, xvsd1 = {:.6f}, sig/sqrt(n) = {:.6f}'
      .format(xvbar, 0, xvsd1, (1)/np.sqrt(n)))
```

xvbar = -0.008623, mu = 0.0, xvsd1 = 0.314911, sig/sqrt(n) = 0.316228

![](img/aa8582c786706f354ba20892f12a1da1_186_0.png)

与样本比例的中心极限定理相比，样本均值的中心极限定理有一个重要的复杂之处。对于比例，标准误使用相同的比例 $p$：$SE = \sqrt{\frac{p(1-p)}{n}}$，而对于均值，标准误 $SE = \frac{\sigma}{\sqrt{n}}$ 依赖于总体标准差 $\sigma$，而 $\sigma$ 通常是未知的，必须进行估计。任何估计都是不完美的，因此需要更分散的 t 分布，这将在稍后介绍。

应用样本均值 $\bar{x}$ 的中心极限定理需要满足两个条件：

1.  **独立性**
    样本观测值必须是独立的。例如，当样本量小于总体的 10% 时，通过简单随机抽样可以满足此条件。

2.  **正态性**
    当样本量**较小**时，样本观测值必须来自**正态**分布的总体。样本量越大，这个条件就可以越**放宽**。这个条件确实更*模糊*。对于现实数据，特别是样本量较小时，没有好的方法来检验正态性条件。例如，下图是从正态分布中随机抽取的 20 个数字的直方图，但它看起来一点也不像钟形。

## 单样本均值检验

通常使用两条**经验法则**：
- 2a. 如果样本量 $n \leq 30$ 且数据中没有明显的异常值，则假设数据来自近似正态分布。
- 2b. 如果样本量 $n > 30$ 且没有特别极端的异常值，则假设样本均值 $\bar{x}$ 的抽样分布是近似正态的（中心极限定理），即使底层个体分布并非如此。

例如，考虑下图。左侧样本有 $n = 20 < 30$ 个观测值。它没有任何明显的异常值（见左下图）。直方图右侧有一个峰值，但它不是一个明显的异常值。因此，满足正态性条件。另一方面，右侧样本有 $n = 50 > 30$ 个观测值，但存在特别极端的异常值，因此正态性条件不满足（见右下图）。

如果实际数据可用，可以使用 Shapiro 检验来评估正态性假设（低 p 值意味着拒绝正态性的原假设）。结果与我们的视觉线索非常吻合。但需要注意的是，模拟表明本章介绍的 t 检验程序是**稳健的**——并不严重依赖于正态性假设。

```python
import numpy as np; import seaborn as sns
import matplotlib.pyplot as plt; from scipy.stats import shapiro

x = [40.93, 40.94, 49.02, 23.93, 48.10, 45.56,
     38.55, 31.83, 23.12, 27.69, 27.34, 51.01,
     42.44, 52.21, 42.30, 36.55, 44.01, 30.51,
     46.71, 24.66, 70]
out1 = shapiro(x)
print('1st data pvalue = ', out1.pvalue)
fig, axs = plt.subplots(1, 2, figsize=(10,5))
sns.histplot(x,ax=axs[0])

x = np.random.normal(loc=40, scale=10, size=50);
x = np.append(x,[125,127]);
out1 = shapiro(x)
print('2nd data pvalue = ', out1.pvalue)
sns.histplot(x,ax=axs[1])
```

1st data pvalue =  0.24952353537082672
2nd data pvalue =  2.485375905081355e-09

当数据不直接可用时，我们可以根据经验尝试评估数据的正态性和偏度。例如，考虑银行账户分布。绝大多数账户金额适中，而相对极小的一部分积累了数百万甚至数十亿。因此，分布是极度偏斜的。另一方面，考试分数往往呈钟形，即使对于较小的样本量，我们也可以使用中心极限定理。

## 7.1.1 t 分布

上述中心极限定理在标准误公式 $SE = \frac{\sigma}{\sqrt{n}}$ 中包含了真实的总体标准差 $\sigma$，而这通常是未知的。对于样本比例的分布，未知的真实总体比例 $p$ 用样本比例 $\hat{p}$ 来近似：

$$SE = \sqrt{\frac{p(1-p)}{n}} \approx \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$

类似地，对于样本均值，真实总体标准差 $\sigma$ 用样本标准差 $s$ 来近似：

$$SE = \frac{\sigma}{\sqrt{n}} \approx \frac{s}{\sqrt{n}}$$
$$s = \sqrt{\frac{\sum (x_i - \bar{x})^2}{n-1}}$$

对于较大的样本量 $n \geq 30$，样本标准差 $s$ 可以相当准确地估计总体值 $\sigma$。然而，对于较小的样本 $n < 30$，这种估计就不那么精确了。在这种情况下，W. Gosset 证明样本均值的分布应该用一个略有不同的 **t 分布**来建模。它也是**对称且呈钟形的**，但**更分散（尾部更厚）**。因此，观测值落在距离均值超过 2 个标准差之外的可能性比正态分布下更大。与 $\chi^2$ 分布类似，t 分布不是一个，而是一个基于

$$自由度 = df = n - 1 = (观测值数量) - 1$$

的分布族。下图显示了几个 t 分布（具有不同的自由度）和标准正态分布。随着自由度的增加，t 分布收敛于标准正态分布。对于 $df > 30$，视觉上几乎无法区分。

```python
from scipy.stats import norm, t; import pandas as pd;
import matplotlib.pyplot as plt; import numpy as np;

xv = np.arange(-6,6,0.01)
dv = t.pdf(x=xv,df = 2)
plt.plot(xv,dv,'r--',label='t, df=2')

dv = t.pdf(x=xv,df = 4)
plt.plot(xv,dv,'g--',label='t, df=4')

dv = t.pdf(x=xv,df = 10)
plt.plot(xv,dv,'b--',label='t, df=10')

dv = t.pdf(x=xv,df = 30)
plt.plot(xv,dv,'y--',label='t, df=30')

dv = norm.pdf(x=xv)
plt.plot(xv,dv,label='normal')

plt.legend()
```

下图显示了在自由度 $df = n - 1 = 10 - 1 = 9$ 的 t 分布上，我们通常的 90%、95% 和 99% 置信区间的中间区域。整体形状与标准正态曲线相同，但临界值更大，区间更宽。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import t; import pandas as pd
fig, axs = plt.subplots(1, 3, figsize=(10, 3), sharey=True)
df1 = 9 # degree of freedom
xv = np.arange(-4, 4, 0.01)
ConfLevel = np.array([0.9,0.95,0.99])
alpha = 1-ConfLevel
tstar = t.ppf(1-alpha/2,df=df1);
df = pd.DataFrame({'ConfLevel':ConfLevel,'alpha':alpha,'tstar':tstar});
axs[0].plot(xv, t.pdf(xv, df=df1))
px=np.arange(-tstar[0],tstar[0],0.01)
axs[0].fill_between(px,t.pdf(px,df=df1),color='r')
axs[0].text(-3.9,0.03,"0.05"); axs[0].text(3.0,0.03,"0.05")

axs[1].plot(xv, t.pdf(xv,df=df1))
px=np.arange(-tstar[1],tstar[1],0.01)
axs[1].fill_between(px,t.pdf(px,df=df1),color='r')
axs[1].text(-4,0.03,"0.025"); axs[1].text(2.9,0.03,"0.025")

axs[2].plot(xv, t.pdf(xv,df=df1))
px=np.arange(-tstar[2],tstar[2],0.01)
axs[2].fill_between(px,t.pdf(px,df=df1),color='r')
axs[2].text(-4.1,0.03,"0.005"); axs[2].text(2.8,0.03,"0.005")
pd.set_option("display.precision", 4); print(df,'\n')
```

| 置信水平 | alpha | t* |
|---|---|---|
| 0.90 | 0.10 | 1.8331 |
| 0.95 | 0.05 | 2.2622 |
| 0.99 | 0.01 | 3.2498 |

## 7.1.2 单样本均值的置信区间

在第 5 章关于比例的内容中，推导了样本比例的置信区间公式，其表述为：

$$\text{点估计} \pm z^* \times SE = \hat{p} \pm z^* \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$

类似地，单样本均值的置信区间构建为：

$$\text{点估计} \pm t_{df}^* \times SE = \bar{x} \pm t_{df}^* \frac{s}{\sqrt{n}}$$

其中误差范围为：

$$\text{误差范围} = e = t_{df}^* \frac{s}{\sqrt{n}} \Rightarrow \quad (7.2)$$
$$CI = \bar{x} \pm e \quad (7.3)$$

## 示例

随机抽取了 20 辆汽车进行有害排放测试。平均值为 0.174 g/mi，标准差为 0.016 g/mi（最小值 0.142，最大值 0.020）。构建 90%、95% 和 99% 的置信区间。EPA 要求这些排放不得超过 0.165 g/mi。是否满足此要求？

由于观测值是简单随机样本，独立性成立。如下方的 Python 代码所示，最小和最大观测值在均值的 2.5 个标准差范围内，因此没有极端异常值。为什么是 2.5？这是另一条经验法则。对于正态分布，95% 的数据落在距离均值约 2 个标准差的范围内。t 分布稍微更分散一些，因此使用 2.5。因此，在这种情况下，正态性假设似乎是合理的。下面的代码总结了在给定一组显著性水平下计算置信区间所需的步骤。

```python
def OneMeanCI(xbar,s,n,ConfidenceLevels):
    import numpy as np; from scipy.stats import t; import pandas as pd
    import matplotlib.pyplot as plt
    print('One Mean Confidence Interval function')
    print('Sample mean xbar = ', xbar)
    print('Sample standard deviation = ', s)
    print('Sample size n = ', n)
    print('Confidence Levels',ConfidenceLevels,'\n')

    ConfLevel = np.array(ConfidenceLevels)  # confidence level
    alpha = 1-ConfLevel  # error level corresponding to confidence level
    print('xbar -+ 2.5*s bounds are {:.4f}, {:.4f}'.format(xbar-2.5*s,xbar+2.5*s))
    SE = s/np.sqrt(n);   # standard error for Confidence Interval (CI)
    print('Standard Error = SE = s/sqrt(n) = {:.3f}/sqrt({:d}) = {:.4f}'
          .format(s,n,SE))
    df1 = n-1; print('degree of freedom = df1 = {:d}-1 = {:d}\n'.format(n,df1))
    tstar = t.ppf(1-alpha/2,df=df1);     # t critical
    MarginErr = tstar*SE;  # margin of error
    CIL = xbar - MarginErr;    CIR = xbar + MarginErr;
    display = pd.DataFrame({'ConfLevel':ConfLevel,'tstar':tstar,'SE':SE,
                            'MarginErr':MarginErr,'xbar':xbar,'CIL':CIL,'CIR':CIR});
    pd.set_option("display.precision", 4); print(display,'\n')

    fig, axs = plt.subplots(1, 3, figsize=(10, 3), sharey=True)
    xv = np.arange(-4, 4, 0.01)
    axs[0].plot(xv, t.pdf(xv, df=df1))
    px=np.arange(-tstar[0],tstar[0],0.01)
    axs[0].fill_between(px,t.pdf(px,df=df1),color='r')
    axs[0].text(-3.9,0.03,"0.05"); axs[0].text(3.0,0.03,"0.05")

    axs[1].plot(xv, t.pdf(xv,df=df1))
    px=np.arange(-tstar[1],tstar[1],0.01)
    axs[1].fill_between(px,t.pdf(px,df=df1),color='r')
    axs[1].text(-4,0.03,"0.025"); axs[1].text(2.9,0.03,"0.025")

    axs[2].plot(xv, t.pdf(xv,df=df1))
    px=np.arange(-tstar[2],tstar[2],0.01)
    axs[2].fill_between(px,t.pdf(px,df=df1),color='r')
    axs[2].text(-4.1,0.03,"0.005"); axs[2].text(2.8,0.03,"0.005")
```

```python
OneMeanCI(xbar=0.174,s=0.016,n=20,ConfidenceLevels=[0.90,0.95,0.99])
```

```
One Mean Confidence Interval function
Sample mean xbar =  0.174
Sample standard deviation =  0.016
Sample size n =  20
Confidence Levels [0.9, 0.95, 0.99]

xbar -+ 2.5*s bounds are 0.1340, 0.2140
Standard Error = SE = s/sqrt(n) = 0.016/sqrt(20) = 0.0036
degree of freedom = df1 = 20-1 = 19
```

## 单样本均值检验

| 置信水平 | t临界值 | 标准误 | 误差范围 | 样本均值 | 置信下限 | 置信上限 |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.7291 | 0.0036 | 0.0062 | 0.174 | 0.1678 | 0.1802 |
| 1 | 0.95 | 2.0930 | 0.0036 | 0.0075 | 0.174 | 0.1665 | 0.1815 |
| 2 | 0.99 | 2.8609 | 0.0036 | 0.0102 | 0.174 | 0.1638 | 0.1842 |

标准误的计算公式为：
$SE = \frac{0.016}{\sqrt{20}} = 0.00358$
误差范围的计算公式为：
$e = t^* \cdot SE = t^* \cdot 0.00358$
然后，使用以下公式获得每个置信水平的置信区间：
$\bar{x} \pm e = 0.174 \pm t^* \cdot 0.00358$
通过这种方式，我们得到了上表中所有标准水平的置信区间。此外，上图也展示了这些区间。我们有90%的把握认为真实总体均值排放量在0.168到0.18之间，95%的把握在0.167到0.181之间，99%的把握在0.164到0.184之间。随着置信水平的提高，置信区间变得越来越宽（与比例的情况相同）。最常见的95%置信区间完全高于EPA要求的0.165值，这意味着总体均值不符合污染标准。然而，请注意，如果我们使用99%的置信水平，置信区间包含了0.165，因此置信水平的选择很重要。尽管如此，为了满足EPA标准，我们希望置信区间完全低于0.165。

## 示例

在一项测试大蒜降低胆固醇水平有效性的研究中，25名随机选择的受试者定期食用固定量的生大蒜。胆固醇水平变化的均值为(-1.7)，标准差为4.2。该差异的最小值为-10.1，最大值为7.9。构建治疗后LDL胆固醇平均净变化的90%、95%和99%置信区间。

观测值是一个简单随机样本；因此独立性是合理的。我们可以假设数据没有显示出任何明显的异常值，因为所有观测值都在均值的2.5个标准差范围内。因此，正态性假设似乎是合理的。

```
[ ]: OneMeanCI(xbar=-1.7,s=4.2,n=25,ConfidenceLevels=[0.90,0.95,0.99])
```

单样本均值置信区间函数
样本均值 xbar = -1.7
样本标准差 = 4.2
样本量 n = 25
置信水平 [0.9, 0.95, 0.99]

xbar -+ 2.5*s 边界为 -12.2000, 8.8000
标准误 = SE = s/sqrt(n) = 4.200/sqrt(25) = 0.8400
自由度 = df1 = 25-1 = 24

| 置信水平 | t临界值 | 标准误 | 误差范围 | 样本均值 | 置信下限 | 置信上限 |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.7109 | 0.84 | 1.4371 | -1.7 | -3.1371 | -0.2629 |
| 1 | 0.95 | 2.0639 | 0.84 | 1.7337 | -1.7 | -3.4337 | 0.0337 |
| 2 | 0.99 | 2.7969 | 0.84 | 2.3494 | -1.7 | -4.0494 | 0.6494 |

标准误的计算公式为：
$SE = \frac{4.2}{\sqrt{25}} = 0.84$
误差范围的计算公式为：
$e = t^* \cdot SE = t^* \cdot 0.84$
然后，使用以下公式获得每个置信水平的置信区间：
$\bar{x} \pm e = -1.7 \pm t^* \cdot 0.84$
我们有90%的把握认为真实的LDL胆固醇平均变化在-3.137到-0.263之间，95%的把握在-3.434到0.034之间，99%的把握在-4.049到0.649之间。随着置信水平的提高，区间变得越来越宽。最常见的95%置信区间包含了差异值0，这意味着大蒜无效。请注意，如果我们使用90%的置信水平，置信区间全部为负值，这将意味着胆固醇有效降低，因此，置信水平的选择再次显得非常重要。

## 7.1.3 单样本均值t检验

单样本均值假设检验的程序与单样本比例检验类似。首先设定原假设H0和备择假设H1。然后，假设H0为真，计算标准化检验统计量$t$，并在适当的t分布下找到p值区域。t统计量公式与比例的z统计量类似。对于比例：

$$H0: p = p_0 \quad SE = \sqrt{\frac{p_0(1-p_0)}{n}}$$
$$z = \frac{(\text{点估计}) - (\text{原假设值})}{SE} = \frac{\hat{p} - p_0}{SE}$$

类似地，对于单样本均值：

$$H0: \mu = \mu_0 \quad SE = \frac{s}{\sqrt{n}} \quad df = n - 1$$
$$t_{df} = \frac{(\text{点估计}) - (\text{原假设值})}{SE} = \frac{\bar{x} - \mu_0}{SE}$$

## 示例

一家咨询公司声称其顾问平均每小时赚取150美元。在24名顾问的随机样本中，平均费率为每小时127美元，标准差为每小时41美元（最低100美元，最高180美元）。在5%的显著性水平下进行假设检验。

**H0 : $\mu = 150$ （假设为真）。**
**H1 : $\mu \neq 150$**
该假设检验旨在确定样本均值$\bar{x} = 127$是否与声称的原假设$\mu_0 = 150$有显著差异。

下面的代码在一个函数中实现了上述公式。它还展示了稍后将讨论的Cohen D的计算。

```
[ ]: def OneMeanTTest(xbar,s,n,mu0,ConfidenceLevels):
    import numpy as np; from scipy.stats import t; import pandas as pd
    import matplotlib.pyplot as plt
    print('单样本均值T检验详细计算')
    print('样本均值 xbar = {:.4f}'.format(xbar))
    print('样本标准差 = {:.4f}'.format(s))
    print('样本量 n = {:d}'.format(n))
    print('原假设声称的均值 mu0 = ', mu0)
    print('置信水平',ConfidenceLevels,'\n')

    print('H0: mu = mu0')
    print('H1: mu 不等于 mu0  或单侧检验\n')

    print('xbar -+ 2.5*s 边界为 {:.4f}, {:.4f}'.format(xbar-2.5*s,xbar+2.5*s))
    SE = s/np.sqrt(n);   # 置信区间(CI)的标准误
    print('标准误 = SE = s/sqrt(n) = {:.4f}/sqrt({:d}) = {:.4f}'.format(s,n,SE))
    df1 = n-1; print('自由度 = df1 = {:d}-1 = {:d}\n'.format(n,df1))
    meansdiff = xbar - mu0
    print("均值差 = xbar - mu0 = {:.4f} - {:.4f} = {:.4f}".format(xbar, mu0, meansdiff))
    t1 = meansdiff/SE
    print("检验统计量 = t1 = 均值差/SE = {:.4f}/{:.4f} = {:.4f}"
          .format(meansdiff,SE,t1))
    pval2 = 2*(1-t.cdf(np.abs(t1),df=df1));   #  双侧p值
    print('P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 =\n',
          pval2, pval2/2,'\n')

    CohenD = meansdiff/s
    print("Cohen D = 均值差/s = {:.4f}/{:.4f} = {:.4f}\n"
          .format(meansdiff,s,CohenD))


    # P值图形说明（仅供参考）-----------------------------
    xv = np.arange(-4, 4, 0.001)
    plt.plot(xv, t.pdf(xv,df=df1))
    xL=np.arange(-4,-np.abs(t1),0.001)
    plt.fill_between(xL,t.pdf(xL,df=df1),color='r')
    xR=np.arange(np.abs(t1),4,0.001)
    plt.fill_between(xR,t.pdf(xR,df=df1),color='b')
    #-----------------------------------------------------------------

    print('置信区间(CI)方法')
    ConfLevel = np.array(ConfidenceLevels)  # 置信水平
    alpha = 1-ConfLevel  # 与置信水平对应的错误水平
    print('临界t值 = tstar = t.ppf(1-alpha/2,df=df1)')
    tstar = t.ppf(1-alpha/2,df=df1);     # t临界值
    print('误差范围 = tstar*SE')
    MarginErr = tstar*SE;  # 误差范围
    print('CI = xbar +- 误差范围')
    CIL = xbar - MarginErr;   CIR = xbar + MarginErr;
    display = pd.DataFrame({'置信水平':ConfLevel,'t临界值':tstar,'标准误':SE,
                            '误差范围':MarginErr,'样本均值':xbar,'置信下限':CIL,'置信上限':CIR});
    pd.set_option("display.precision", 4); print(display,'\n')
```

```
[ ]: OneMeanTtest(xbar=127,s=41,n=24,mu0=150,ConfidenceLevels=[0.90,0.95,0.99])
```

单样本均值T检验详细计算
样本均值 xbar = 127.0000
样本标准差 = 41.0000
样本量 n = 24
原假设声称的均值 mu0 = 150
置信水平 [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu 不等于 mu0  或单侧检验

xbar -+ 2.5*s 边界为 24.5000, 229.5000
标准误 = SE = s/sqrt(n) = 41.0000/sqrt(24) = 8.3691
自由度 = df1 = 24-1 = 23

均值差 = xbar - mu0 = 127.0000 - 150.0000 = -23.0000
检验统计量 = t1 = 均值差/SE = -23.0000/8.3691 = -2.7482
P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 =
0.011450910049694007 0.005725455024847004

## 单样本均值检验

Cohen D = 均值差/s = -23.0000/41.0000 = -0.5610

```
置信区间（CI）方法
临界 t = tstar = t.ppf(1-alpha/2,df=df1)
误差范围 = tstar*SE
CI = xbar +- 误差范围
```

| 置信水平 | tstar | SE | 误差范围 | xbar | CI下限 | CI上限 |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.7139 | 8.3691 | 14.3435 | 127 | 112.6565 | 141.3435 |
| 1 | 0.95 | 2.0687 | 8.3691 | 17.3128 | 127 | 109.6872 | 144.3128 |
| 2 | 0.99 | 2.8073 | 8.3691 | 23.4948 | 127 | 103.5052 | 150.4948 |

![](img/aa8582c786706f354ba20892f12a1da1_197_0.png)

t检验的假设：
1. 基于简单随机样本，假设独立性。
2. 如代码所示，给定的最小和最大数据值在均值的2.5个标准差范围内，因此没有极端异常值，可以假设正态性，并可以应用t检验。另请注意，正如我们之前提到的，t检验过程是稳健的，即在任何情况下都不严重依赖正态性假设。

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（**零分布**）是t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{41}{\sqrt{24}} = 8.369$。
**p值**是在我们的t零分布下（如上图所示）观察到样本均值 $\bar{x} = 127$ 或更极端值的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{127 - 150}{8.369} = -2.748$$

备择假设 $H1 : \mu \neq 150$ 是双侧的；因此必须考虑左右两个尾部。尾部下的面积之和为p值 = 0.0114509 < 0.05 = $\alpha$，如上图所示。因此，有足够的证据拒绝初始假设 H0: $\mu = 150$。因此，顾问的平均时薪不是 $150，存在显著差异。但请注意，如果我们使用较低的 $\alpha = 0.01$ 水平，我们将*无法*拒绝 H0，因此显著性水平 $\alpha$ 的选择非常重要。

使用置信区间方法，我们有95%的把握（对于5%的显著性错误率）认为真实总体均值在109.69和144.31之间。该区间*不*包含声称的 $H0 : \mu = 150$，这证实了拒绝H0。如果使用99%水平，置信区间 (103.51, 150.49) 将包含150（勉强），导致无法拒绝H0。

## 示例

当20人使用一种流行的饮食法一年后，他们的平均体重减轻了2.7磅，标准差为6.1磅（最小-8，最大10）。使用0.01的显著性水平来检验平均体重减轻不是0磅的说法。根据这些结果，该饮食法似乎有效吗？

**H0 : $\mu = 0$ （假设为真）**
**H1 : $\mu \neq 0$**
假设检验旨在确定样本均值 $\bar{x} = 2.7$ 是否与声称的零假设 $\mu_0 = 0$ 存在显著差异。

```
[ ]: OneMeanTtest(xbar=2.7,s=6.1,n=20,mu0=0,ConfidenceLevels=[0.90,0.95,0.99])
```

```
单样本T检验详细计算
样本均值 xbar = 2.7000
样本标准差 = 6.1000
样本量 n = 20
零假设声称均值 mu0 = 0
置信水平 [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu 不等于 mu0 或单侧检验

xbar +- 2.5*s 边界为 -12.5500, 17.9500
标准误 = SE = s/sqrt(n) = 6.1000/sqrt(20) = 1.3640
自由度 = df1 = 20-1 = 19

均值差 = xbar - mu0 = 2.7000 - 0.0000 = 2.7000
检验统计量 = t1 = 均值差/SE = 2.7000/1.3640 = 1.9795
P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 =
0.06243778951725898 0.03121889475862949

Cohen D = 均值差/s = 2.7000/6.1000 = 0.4426
```

## 单样本均值检验

```
置信区间（CI）方法
临界 t = tstar = t.ppf(1-alpha/2,df=df1)
误差范围 = tstar*SE
CI = xbar +- 误差范围
```

| 置信水平 | tstar | SE | 误差范围 | xbar | CI下限 | CI上限 |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.7291 | 1.364 | 2.3585 | 2.7 | 0.3415 | 5.0585 |
| 1 | 0.95 | 2.0930 | 1.364 | 2.8549 | 2.7 | -0.1549 | 5.5549 |
| 2 | 0.99 | 2.8609 | 1.364 | 3.9023 | 2.7 | -1.2023 | 6.6023 |

![](img/aa8582c786706f354ba20892f12a1da1_199_0.png)

t检验的假设与前一个问题相同。简单随机样本确保了独立性。数据的最小/最大值在均值的2.5个标准差范围内，因此没有极端异常值。

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（**零分布**）是t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{6.1}{\sqrt{20}} = 1.364$。t检验过程通常对轻微偏离正态性是稳健的。

**p值**是在我们的t零分布下（如上图所示）观察到样本均值 $\bar{x} = 2.7$ 或更极端值的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{2.7 - 0}{1.364} = 1.979$$

备择假设是双侧的 $H1: \mu \neq 0$，因此必须考虑两个尾部。尾部下的面积之和为p值 = 0.0624378 > 0.01 = $\alpha$，如上图所示。因此，我们得出结论，*没有*足够的证据拒绝初始假设 H0。因此，该饮食法似乎无效。在最常见的 α = 0.05 (5%) 水平下，结论也成立，但在10%水平下不成立。

到目前为止，我们只考虑了双侧检验。让我们研究一些单侧检验，调整置信区间的水平，类似于比例检验。

## 示例

一家公司声称能将学生的数学 Regents 考试成绩提高到**至少**70分。消费者保护机构正在检验他们的说法。随机抽取了20名学生的样本，平均分是65，标准差是9。在5%的水平上检验该说法。

因为**至少**，备择假设是单侧的。此外，由于消费者保护机构正在检验他们的说法，他们试图反驳它，所以 H1 与公司的说法相反。

**H0 : μ = 70** （假设为真）。
**H1 : μ < 70**
假设检验旨在确定样本均值 x̄ = 65 是否显著**低于**声称的零假设 H0。

```
[ ]: OneMeanTtest(xbar=65,s=9,n=20,mu0=70,ConfidenceLevels=[0.90,0.95,0.99])
```

```
单样本T检验详细计算
样本均值 xbar = 65.0000
样本标准差 = 9.0000
样本量 n = 20
零假设声称均值 mu0 = 70
置信水平 [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu 不等于 mu0 或单侧检验

xbar +- 2.5*s 边界为 42.5000, 87.5000
标准误 = SE = s/sqrt(n) = 9.0000/sqrt(20) = 2.0125
自由度 = df1 = 20-1 = 19

均值差 = xbar - mu0 = 65.0000 - 70.0000 = -5.0000
检验统计量 = t1 = 均值差/SE = -5.0000/2.0125 = -2.4845
P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 =
0.02246083562915424 0.01123041781457712

Cohen D = 均值差/s = -5.0000/9.0000 = -0.5556
```

## 单样本均值检验

```
置信区间（CI）方法
临界 t = tstar = t.ppf(1-alpha/2,df=df1)
误差范围 = tstar*SE
CI = xbar +- 误差范围
```

| 置信水平 | tstar | SE | 误差范围 | xbar | CI下限 | CI上限 |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.7291 | 2.0125 | 3.4798 | 65 | 61.5202 | 68.4798 |
| 1 | 0.95 | 2.0930 | 2.0125 | 4.2121 | 65 | 60.7879 | 69.2121 |
| 2 | 0.99 | 2.8609 | 2.0125 | 5.7575 | 65 | 59.2425 | 70.7575 |

![](img/aa8582c786706f354ba20892f12a1da1_201_0.png)

t检验的假设成立。一如既往，假设简单随机样本，这确保了独立性。本例中未给出数据的最小/最大值，但考试成绩往往呈正态分布。

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（**零分布**）是t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{9}{\sqrt{20}} = 2.012$。t检验过程通常对轻微偏离正态性是稳健的。

**p值**是在我们的零分布下（如图所示）观察到样本均值 $\bar{x} = 70$ 或更极端值的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{65 - 70}{2.012} = -2.485$$

另一种情况是左侧单边检验 $H1 : \mu < 70$，因此只有左侧尾部贡献。该尾部下的面积即为p值 = 0.0112304 < 0.05 = $\alpha$，如上图所示。因此，有足够证据拒绝初始假设 H0: $\mu = 65$。

同样，对于单边检验，我们必须使用 $1 - 2\alpha = 1 - 2 \cdot 0.05 = 0.90$ 的置信水平。因此，我们有90%的把握（10%的显著性误差）认为真实总体均值在61.52和68.48之间，该区间*不*包含声称的 $H0 : \mu = 70$，这证实了我们拒绝H0的结论。

与比例情况类似的论证是，任何高于70的样本均值 $\bar{x}$ 都已经使 $H1 : \mu < 70$ 无效，因此没有理由继续检验这样的备择假设。消费者保护机构对该公司没有立案依据。此外，即使样本均值 $\bar{x}$ 低于70，它也必须足够低，显著低于70，从而拒绝H0。在上述案例中确实如此，但下面的代码显示了 $\bar{x} = 68$ 的相同计算，该值不够低，导致p值高于0.05，未能拒绝H0，如下图所示。

```
[ ]: OneMeanTtest(xbar=68,s=9,n=20,mu0=70,ConfidenceLevels=[0.90,0.95,0.99])
```

```
One Mean T test detailed computation
Sample mean xbar = 68.0000
Sample standard deviation = 9.0000
Sample size n = 20
Null hypothesis claimed mean mu0 = 70
Confidence Levels [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu not mu0 or one-sided test

xbar -+ 2.5*s bounds are 45.5000, 90.5000
Standard Error = SE = s/sqrt(n) = 9.0000/sqrt(20) = 2.0125
degree of freedom = df1 = 20-1 = 19

meansdiff = xbar - mu0 = 68.0000 - 70.0000 = -2.0000
test statistic = t1 = meansdiff/SE = -2.0000/2.0125 = -0.9938
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
0.3328052573100222 0.1664026286550111

Cohen D = meansdiff/s = -2.0000/9.0000 = -0.2222

Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar -+ MarginErr
ConfLevel tstar SE MarginErr xbar CIL CIR
0 0.90 1.7291 2.0125 3.4798 68 64.5202 71.4798
1 0.95 2.0930 2.0125 4.2121 68 63.7879 72.2121
2 0.99 2.8609 2.0125 5.7575 68 62.2425 73.7575
```

![](img/aa8582c786706f354ba20892f12a1da1_203_0.png)

## 示例

一家瓶装水公司声称其瓶装水中砷含量最多为1 ppm（百万分之一）。一家消费者机构准备检验这一声明。随机抽取了25瓶样本，砷的平均浓度为1.09，标准差为0.24（最小值0.9，最大值1.37）。在5%的显著性水平下检验该声明。

由于是**最多**的声明，备择假设是单边的。同时，由于消费者保护机构正在检验该声明，他们试图驳斥它，因此备择假设与公司的声明相反。

**H0 : $\mu = 1$ （假设为真）。**
**H1 : $\mu > 1$**
假设检验旨在确定样本均值 $\bar{x} = 1.09$ 是否显著高于声称的原假设H0。

```
[ ]: OneMeanTtest(xbar=1.09,s=0.24,n=25,mu0=1,ConfidenceLevels=[0.90,0.95,0.99])
```

```
One Mean T test detailed computation
Sample mean xbar = 1.0900
Sample standard deviation = 0.2400
Sample size n = 25
Null hypothesis claimed mean mu0 = 1
Confidence Levels [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu not mu0 or one-sided test

xbar -+ 2.5*s bounds are 0.4900, 1.6900
Standard Error = SE = s/sqrt(n) = 0.2400/sqrt(25) = 0.0480
degree of freedom = df1 = 25-1 = 24

meansdiff = xbar - mu0 = 1.0900 - 1.0000 = 0.0900
test statistic = t1 = meansdiff/SE = 0.0900/0.0480 = 1.8750
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
0.07301263858883189 0.036506319294415945

Cohen D = meansdiff/s = 0.0900/0.2400 = 0.3750

Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar -+ MarginErr

| ConfLevel | tstar | SE | MarginErr | xbar | CIL | CIR |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.7109 | 0.048 | 0.0821 | 1.09 | 1.0079 | 1.1721 |
| 1 | 0.95 | 2.0639 | 0.048 | 0.0991 | 1.09 | 0.9909 | 1.1891 |
| 2 | 0.99 | 2.7969 | 0.048 | 0.1343 | 1.09 | 0.9557 | 1.2243 |
```

![](img/aa8582c786706f354ba20892f12a1da1_204_0.png)

t检验的假设成立——观测值独立，且数据的最小值/最大值在均值的2.5个标准差范围内，因此没有极端异常值。

单样本均值检验

195

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（**零分布**）是一个t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{0.24}{\sqrt{25}} = 0.048$。
**p值**是在我们的t零分布下，观察到观测样本均值 $\bar{x}$ 或更极端值的概率，如图所示。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{1.09 - 1}{0.048} = \frac{0.09}{0.048} = 1.875$$

备择假设是右侧单边检验 $H1 : \mu > 1$，因此只包含右侧尾部，得到p值 $= 0.0365063 < 0.05 = \alpha$，如上图所示。因此，有足够证据拒绝初始假设 H0: $\mu = 1$。因此，该公司瓶装水中砷的平均浓度显著高于1。注意，如果在这种情况下使用双侧检验，p值 $= 0.0730126 > 0.05 = \alpha$，这将导致未能拒绝H0。再次强调，遵循给定的假设方向很重要。

同样，对于单边检验，置信水平调整为 $1 - 2\alpha = 1 - 2 \cdot 0.05 = 0.90$。因此，我们有90%的把握（10%的显著性误差）认为真实总体均值在1.01和1.17之间，该区间不包含声称的 $H0 : \mu = 1$。这证实了我们拒绝H0的结论。如果我们错误地使用了95%置信区间（0.99到1.19），结论将会相反。

## 7.1.4 数据文件上的单样本均值检验

在本节中，我们将处理实际数据，而不仅仅是像前面示例中的数据摘要（均值、标准差等）。

在开始示例之前，我们注意到，尽管t检验对偏离正态性相当稳健，但在更极端的情况下，非参数**Wilcoxon**符号秩检验是一个必要的替代方法。它使用数据秩而不是实际值。秩对异常值和偏度具有抵抗力，使得该检验成为小样本、偏斜样本的更好选择。例如，它可以用于确定样本的中心位置（均值或中位数）是否等于规定值。通常，如果正态性假设成立，非参数程序在H0为假时拒绝H0的功效低于相应的参数程序。当数据可用时，我们将同时使用t检验和Wilcoxon检验，并比较结果。

## 示例

温室气体 $CO_2$ 排放对环境是一个非常严重的问题。假设我们得知去年某国的 $CO_2$ 排放量为人均3.26公吨。下面的数据给出了今年 $CO_2$ 排放量的随机样本。在1%的显著性水平下，是否有足够证据表明今年的平均 $CO_2$ 排放水平更低？

问题要求排放量更低；因此备择假设是单边的：

H0 : μ = 3.26 （假设为真）。
H1 : μ < 3.26
假设检验旨在确定样本均值 x̄ = 3.092 是否显著低于声称的原假设H0。

这次给出了实际数据，因此我们首先考虑下面代码中数据的直方图和箱线图，以及stats包的 `stats.ttest_1samp()` 函数来执行t检验。此外，使用scipy.stats的wilcoxon函数对数据运行Wilcoxon检验。注意它以差值 mydata.x-3.26 作为输入。在两种检验中，我们必须记住指定 `alternative = "less"` 来计算左侧尾部检验；否则默认进行双侧检验。也使用了逐步代码。

```
[ ]: import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns
mydata = pd.DataFrame({'x':[3.2, 3.4, 3.2, 3.2, 2.8, 3.3, 2.9, 3.2,
                            2.6, 3.2, 2.9, 3.0, 3.1, 3.3]})

xbar1 = np.mean(mydata.x);
s1 = np.std(mydata.x,ddof=1); n1 = len(mydata.x);

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="x", ax=axs[0])
sns.boxplot(data=mydata,y="x", ax=axs[1])

from scipy import stats
print('Python Ttest_1sampResult built in function')
print(stats.ttest_1samp(mydata.x, popmean=3.26, alternative='less'),'\n')

from scipy.stats import wilcoxon # Built-in function approach
print('Python non-parametric Wilcoxon built in function')
print(wilcoxon(mydata.x-3.26, alternative='less'),'\n')# differences

OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=3.26,
 ConfidenceLevels=[0.90,0.95,0.98, 0.99])
```

Python Ttest_1sampResult built-in function
TtestResult(statistic=-2.7983729360306717, pvalue=0.007538301009340417, df=13)

Python non-parametric Wilcoxon built-in function
WilcoxonResult(statistic=11.0, pvalue=0.00335693359375)

One Mean T test detailed computation
Sample mean xbar = 3.0929
Sample standard deviation = 0.2235
Sample size n = 14
Null hypothesis claimed mean mu0 = 3.26
Confidence Levels [0.9, 0.95, 0.98, 0.99]

H0: mu = mu0
H1: mu not mu0 or one-sided test

xbar -+ 2.5*s bounds are 2.5341, 3.6516

## 单样本均值检验

标准误差 = SE = s/sqrt(n) = 0.2235/sqrt(14) = 0.0597
自由度 = df1 = 14-1 = 13

均值差 = xbar - mu0 = 3.0929 - 3.2600 = -0.1671
检验统计量 = t1 = 均值差/SE = -0.1671/0.0597 = -2.7984
P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 =
0.015076602018680774 0.007538301009340387

科恩D = 均值差/s = -0.1671/0.2235 = -0.7479

置信区间（CI）方法
临界t值 = tstar = t.ppf(1-alpha/2,df=df1)
误差范围 = tstar*SE
CI = xbar +- 误差范围

| 置信水平 | tstar | SE | 误差范围 | xbar | CI下限 | CI上限 |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.7709 | 0.0597 | 0.1058 | 3.0929 | 2.9871 | 3.1986 |
| 1 | 0.95 | 2.1604 | 0.0597 | 0.1290 | 3.0929 | 2.9638 | 3.2219 |
| 2 | 0.98 | 2.6503 | 0.0597 | 0.1583 | 3.0929 | 2.9346 | 3.2512 |
| 3 | 0.99 | 3.0123 | 0.0597 | 0.1799 | 3.0929 | 2.9129 | 3.2728 |

一如既往，我们假设这是一个简单随机样本，这保证了独立性。上面的直方图和箱线图没有显示极端异常值，因此正态性假设没有被违反。所以，t检验的假设条件成立。

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（**零分布**）是自由度为 $SE = \frac{s}{\sqrt{n}} = \frac{0.223}{\sqrt{14}} = 0.06$ 的t分布。

**p值**是在我们的t零分布下（如图所示），观察到样本均值 $\bar{x} = 3.093$ 或更极端值的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{3.093 - 3.26}{0.06} = -2.798$$

备择假设是左侧单侧检验 $H1: \mu < 3.26$，因此只有左侧尾部区域对p值有贡献，p值 = $0.0075383 < 0.01 = \alpha$。因此，有足够的证据拒绝原假设 H0: $\mu = 3.26$。请注意，如果在这种情况下我们使用了双侧检验，p值 = $0.0150766 > 0.01 = \alpha$，那么我们将无法拒绝H0。还要注意，非参数Wilcoxon检验得出了相同的结论。

再次强调，对于单侧检验，我们必须使用 $1 - 2\alpha = 1 - 2 \cdot 0.01 = 0.98$ 的置信水平。请注意，我们在上面的代码中将其添加到了置信水平列表中，因为它不是通常的水平。因此，我们有98%的把握（2%的显著性误差）认为真实总体均值在2.93到3.25之间，这个区间*不*包含声称的 $H_0: \mu = 3.26$。这证实了我们拒绝 $H_0$ 的结论。如果我们错误地使用了99%置信区间（2.91, 3.27），则会得出相反的结论。

## 示例

一种新的实验性阅读技巧在16名小学生身上进行了尝试。他们的阅读分数如下。是否有足够的证据表明平均分**高于**州要求的65分？在10%的显著性水平下进行检验。

请注意，我们正在检查平均分是否**高于**州要求，因此备择假设是单侧的。同样，我们*不是*试图反驳这个说法，只是检查它是否更高，所以备择假设是大于65。

**H0 : $\mu = 65$ （假设为真）**
**H1 : $\mu > 65$**
假设检验旨在确定样本均值 $\bar{x} = 72.938$ 是否显著高于声称的原假设H0。

实际数据再次给出，因此使用直方图和箱线图来检查极端偏度和/或异常值。再次注意，必须使用 `alternative="greater"` 以确保正确的单侧检验。

```
import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns
mydata = pd.DataFrame({'x':
    [72,53,64,100,45,56,75,94,59,43,104,75,81,63,106,77]})
xbar1 = np.mean(mydata.x);  # 样本均值
s1 = np.std(mydata.x,ddof=1);  # 样本标准差
n1 = len(mydata.x);  # 样本量

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="x", ax=axs[0])
sns.boxplot(data=mydata,y="x", ax=axs[1])

from scipy import stats
print(stats.ttest_1samp(mydata.x, popmean=65, alternative='greater'),'\n')

from scipy.stats import wilcoxon  # 内置函数方法
print('Python非参数Wilcoxon内置函数')
print(wilcoxon(mydata.x-65, alternative='greater'),'\n')  # 差值！

OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=65,ConfidenceLevels=[0.80,0.90,0.95,0.99])
```

## 单样本均值检验

TtestResult(statistic=1.5797600352187966, pvalue=0.06750718602179727, df=15)

Python非参数Wilcoxon内置函数
WilcoxonResult(statistic=93.5, pvalue=0.105712890625)

单样本T检验详细计算
样本均值 xbar = 72.9375
样本标准差 = 20.0980
样本量 n = 16
原假设声称的均值 mu0 = 65
置信水平 [0.8, 0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu 不等于 mu0 或单侧检验

xbar -+ 2.5*s 的边界是 22.6925, 123.1825
标准误差 = SE = s/sqrt(n) = 20.0980/sqrt(16) = 5.0245
自由度 = df1 = 16-1 = 15

均值差 = xbar - mu0 = 72.9375 - 65.0000 = 7.9375
检验统计量 = t1 = 均值差/SE = 7.9375/5.0245 = 1.5798
P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 =
0.13501437204359457 0.06750718602179728

科恩D = 均值差/s = 7.9375/20.0980 = 0.3949

置信区间（CI）方法
临界t值 = tstar = t.ppf(1-alpha/2,df=df1)
误差范围 = tstar*SE
CI = xbar -+ 误差范围

| 置信水平 | tstar | SE | 误差范围 | xbar | CI下限 | CI上限 |
|---|---|---|---|---|---|---|
| 0 | 0.80 | 1.3406 | 5.0245 | 6.7359 | 72.9375 | 66.2016 | 79.6734 |
| 1 | 0.90 | 1.7531 | 5.0245 | 8.8082 | 72.9375 | 64.1293 | 81.7457 |
| 2 | 0.95 | 2.1314 | 5.0245 | 10.7095 | 72.9375 | 62.2280 | 83.6470 |
| 3 | 0.99 | 2.9467 | 5.0245 | 14.8058 | 72.9375 | 58.1317 | 87.7433 |

一如既往，我们假设这是一个简单随机样本，这保证了独立性。上面的直方图和箱线图没有显示极端异常值，因此正态性假设没有被违反。所以，t检验的假设条件成立（t检验对轻微偏离正态性具有稳健性）。

因此，根据中心极限定理，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（零分布）是t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{20.098}{\sqrt{16}} = 5.024$。

**p值**是在上面所示的t零分布下，观察到样本均值 $\bar{x} = 72.938$ 或更极端值的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{72.938 - 65}{5.024} = 1.58$$

备择假设是右侧单侧检验 $H1 : \mu > 65$，因此只有右侧尾部有贡献。该尾部下的面积就是p值 = 0.0675072 < 0.10 = $\alpha$，所以我们得出结论，在10%的显著性水平下，有足够的证据拒绝初始假设 H0: $\mu = 65$。在更常用的5%水平下，我们将无法拒绝H0。此外，如果我们使用了双侧检验，p值 = 0.1350144 > 0.10 = $\alpha$，我们也无法拒绝H0。还要注意，非参数Wilcoxon检验得出了相反的结论——其p值略高于 $\alpha = 0.10$。这里应该遵循哪一个？箱线图相当对称；因此t检验似乎是可靠的。正如我们之前提到的，非参数检验在拒绝原假设方面往往功效较低。

再次强调，对于单侧检验，我们必须使用 $1 - 2\alpha = 1 - 2 \cdot 0.10 = 0.80$ 的置信水平，因为CI是双侧的。我们实际上必须将这个水平添加到代码中。因此，我们有80%的把握（20%的显著性误差）认为真实总体均值在66.2到79.67之间，这个区间*不*包含声称的 H0 : $\mu = 65$。这证实了我们拒绝H0的结论。如果我们错误地使用了90%置信区间（64.13, 81.75），则会得出相反的结论。

## 示例

再次考虑 **HELPrct.csv** 文件，并关注抑郁 **cesd** 分数。假设对于一般人群，平均分在30左右。调查这个药物滥用者样本的情况是否不同。使用5%的显著性水平。

**H0 : $\mu = 30$ （假设为真）**
**H1 : $\mu \neq 30$**
假设检验旨在确定样本均值 $\bar{x} = 32.848$ 是否与声称的原假设H0有显著差异。

代码有些不同——必须加载HELPrct.csv数据文件，我们引用变量cesd。

```
import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url) # 保存为mydata文件
```

## 单样本均值检验

```python
xbar1 = np.mean(mydata.cesd);    # 样本均值
s1 = np.std(mydata.cesd,ddof=1); # 样本标准差
n1 = len(mydata.cesd);   # 样本量

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="cesd", ax=axs[0])
sns.boxplot(data=mydata,y="cesd", ax=axs[1])

from scipy import stats
print('Python Ttest_1sampResult 内置函数')
print(stats.ttest_1samp(mydata.cesd, popmean=30),'\n')

from scipy.stats import wilcoxon   # 内置函数方法
print('Python 非参数 Wilcoxon 内置函数')
print(wilcoxon(mydata.cesd-30),'\n')  # 注意差异！

OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=30,ConfidenceLevels=[0.90,0.95,0.99])
```

Python Ttest_1sampResult 内置函数
TtestResult(statistic=4.843156493027925, pvalue=1.7582140620493572e-06, df=452)

Python 非参数 Wilcoxon 内置函数
WilcoxonResult(statistic=35171.5, pvalue=8.075719421734236e-07)

单样本T检验详细计算
样本均值 xbar = 32.8477
样本标准差 = 12.5145
样本量 n = 453
零假设声称均值 mu0 = 30
置信水平 [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu 不等于 mu0 或单侧检验

xbar -+ 2.5*s 边界为 1.5615, 64.1338
标准误 = SE = s/sqrt(n) = 12.5145/sqrt(453) = 0.5880
自由度 = df1 = 453-1 = 452

均值差 = xbar - mu0 = 32.8477 - 30.0000 = 2.8477
检验统计量 = t1 = 均值差/SE = 2.8477/0.5880 = 4.8432
P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 =
1.758214062119734e-06 8.79107031059867e-07

Cohen D = 均值差/s = 2.8477/12.5145 = 0.2276

置信区间 (CI) 方法
临界 t = tstar = t.ppf(1-alpha/2,df=df1)
误差范围 = tstar*SE
CI = xbar -+ 误差范围

| 置信水平 | tstar | SE | 误差范围 | xbar | CI下限 | CI上限 |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.6482 | 0.588 | 0.9691 | 32.8477 | 31.8786 | 33.8168 |
| 1 | 0.95 | 1.9652 | 0.588 | 1.1555 | 32.8477 | 31.6922 | 34.0032 |
| 2 | 0.99 | 2.5867 | 0.588 | 1.5210 | 32.8477 | 31.3267 | 34.3686 |

我们可以假设这些患者是所有此类患者的简单随机样本，因此它们是独立的。上面的直方图和箱线图几乎呈完美的钟形（正态分布）。因此，在这种情况下，t检验的假设条件满足得很好（t检验对这种偏离具有稳健性）。

因此，根据中心极限定理，$t = \frac{\bar{x} - \mu_0}{SE}$ 的抽样分布（**零分布**）是一个t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{12.514}{\sqrt{453}} = 0.588$。
**p值**是在上述t零分布下，观察到样本均值 $\bar{x} = 32.848$ 或更极端值的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{32.848 - 30}{0.588} = 4.843$$

我们回到双侧H1，因此必须同时考虑左右尾部。t分布中的这些尾部在上图中显示，但它们太小，肉眼无法看到。尾部下的面积总和为p值 $= 1.758 \cdot 10^{-6} < 0.05 = \alpha$，因此我们得出结论，有足够的证据拒绝初始假设H0。因此，这些药物滥用者的总体平均抑郁评分不是30。还请注意，非参数Wilcoxon检验也得出了相同的结论。

使用置信区间方法，我们有95%的把握（对于5%的显著性错误率）认为真实总体均值在31.69到34之间，这*不*包含声称的 $H0 : \mu = 30$。这证实了我们拒绝H0的结论。

## 示例

再次考虑 `HELPct.csv` 文件，并关注心理健康 `mcs` 评分。根据先前对药物滥用者的研究，平均 `mcs` 评分约为32。调查这个药物滥用者样本是否有所不同。在5%的显著性水平下进行假设检验。

**H0 : $\mu = 32$ (假设为真)**
**H1 : $\mu \neq 32$**

## 单样本均值检验

假设检验旨在确定样本均值 $\bar{x} = 31.677$ 是否与声称的零假设H0有显著差异。

```python
import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # 保存为mydata文件

xbar1 = np.mean(mydata.mcs);   # 样本均值
s1 = np.std(mydata.mcs,ddof=1);   # 样本标准差
n1 = len(mydata.mcs);   # 样本量

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="mcs", ax=axs[0])
sns.boxplot(data=mydata,y="mcs", ax=axs[1])

from scipy import stats
print('Python Ttest_1sampResult 内置函数')
print(stats.ttest_1samp(mydata.mcs, popmean=32),'\n')

from scipy.stats import wilcoxon   # 内置函数方法
print('Python 非参数 Wilcoxon 内置函数')
print(wilcoxon(mydata.mcs-32),'\n')   # 注意差异！

OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=32,ConfidenceLevels=[0.90,0.95,0.99])
```

Python Ttest_1sampResult 内置函数
TtestResult(statistic=-0.5359710658721357, pvalue=0.5922421917489025, df=452)

Python 非参数 Wilcoxon 内置函数
WilcoxonResult(statistic=47638.0, pvalue=0.17542737066915193)

单样本T检验详细计算
样本均值 xbar = 31.6767
样本标准差 = 12.8393
样本量 n = 453
零假设声称均值 mu0 = 32
置信水平 [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu 不等于 mu0 或单侧检验

xbar +- 2.5*s 边界为 -0.4217, 63.7750
标准误 = SE = s/sqrt(n) = 12.8393/sqrt(453) = 0.6032
自由度 = df1 = 453-1 = 452

均值差 = xbar - mu0 = 31.6767 - 32.0000 = -0.3233
检验统计量 = t1 = 均值差/SE = -0.3233/0.6032 = -0.5360
P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 = 0.5922421917489022 0.2961210958744511

Cohen D = 均值差/s = -0.3233/12.8393 = -0.0252

置信区间 (CI) 方法
临界 t = tstar = t.ppf(1-alpha/2,df=df1)
误差范围 = tstar*SE
CI = xbar +- 误差范围

| 置信水平 | tstar | SE | 误差范围 | xbar | CI下限 | CI上限 |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.6482 | 0.6032 | 0.9943 | 31.6767 | 30.6824 | 32.6710 |
| 1 | 0.95 | 1.9652 | 0.6032 | 1.1855 | 31.6767 | 30.4912 | 32.8622 |
| 2 | 0.99 | 2.5867 | 0.6032 | 1.5604 | 31.6767 | 30.1162 | 33.2371 |

与前面的问题相同，t检验的假设条件成立。尽管mcs评分的分布有点右偏，但样本量如此之大，以至于根据中心极限定理，样本均值的分布无论如何都是正态的。

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（**零分布**）是一个t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{12.839}{\sqrt{453}} = 0.603$。
**p值**是在上图右侧所示的t分布下，观察到样本均值 $\bar{x} = 31.677$ 或更极端值的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{31.677 - 32}{0.603} = -0.536$$

备择假设H1是双侧的，因此需要同时考虑左右尾部。尾部下的面积总和为p值 = 0.5922422 > 0.05 = $\alpha$，因此我们得出结论，*没有*足够的证据拒绝初始假设H0。因此，这个样本没有理由怀疑这些药物滥用者的总体平均mcs心理健康评分为32。还请注意，非参数Wilcoxon检验也得出了相同的结论。

此外，我们有95%的把握（5%的显著性错误）认为真实总体均值在30.49到32.86之间，这包含了声称的 $H_0 : \mu = 32$。这证实了我们*不*拒绝H0的结论。

### 7.1.5 估计均值时选择样本量

类似于比例，让我们研究样本量 $n$ 应该多大才能达到所需的精度（给定误差范围 $e$）。首先，让我们求解误差范围公式中的 $n$：

$\bar{x} \pm t^* \cdot SE$ &nbsp;&nbsp;&nbsp;&nbsp; $误差范围 = e = t^* \cdot SE = t^* \cdot \frac{s}{\sqrt{n}} \Rightarrow$

$\sqrt{n} = t^* \cdot \frac{s}{e} \Rightarrow n = \left( \frac{t^* s}{e} \right)^2$

然而，与比例计算不同，这里有一个额外的复杂性。临界 $t^*$ 需要知道自由度 $df = n-1$，而 $n$ 正在被计算。在实践中，$t^*$ 被标准正态分布中的 $z^*$ 所取代。严格来说，这种替换仅在 $n >= 30$ 时有效，此时t分布与标准正态分布几乎无法区分。

因此，我们得到一个估计值：

$n = \left( \frac{z^* s}{e} \right)^2$

## 7.1.6 效应量与统计功效

尽管假设检验方法被广泛使用，但它存在一些严重的问题。其中一个问题是，人们过于关注获得低于0.05的p值，而忽略了对总体中效应强度的关注。p值与样本量直接相关。随着样本量的增加，标准误 $SE = \frac{s}{\sqrt{n}}$ 减小，而 $t = \frac{\bar{x}-\mu_0}{SE}$ 增大，因此p值（$t$ 值以外的面积）减小。因此，对于大样本，更有可能拒绝原假设。因此，我们不仅应该关注p值，还应该关注我们所研究效应的实际强度——**效应量**。更准确地说，它是观测值与声称值之间，或两个或多个组之间的标准化差异。

对于前面章节研究的单样本均值检验，科恩将效应量定义为：
$$d = \frac{\bar{x} - \mu_0}{s}$$
这本质上是基于原始标准差 $s$（而非标准误 $SE = \frac{s}{\sqrt{n}}$）计算的 $\bar{x}$ 的 $t$ 或 $z$ 值。他还引入了关于小、中、大效应的指导标准：小效应（$d = 0.2$），中等效应（$d = 0.5$），大效应（$d = 0.8$）。

## 单样本均值检验

另一个批评是，人们过于关注犯第一类错误（当原假设为真时拒绝它）的概率，而对第二类错误（当原假设为假时不拒绝它）关注不足。理想情况下，我们需要一种足够敏感的方法来检测总体中的真实效应，这通过**统计功效（当原假设为假时拒绝它的概率——第二类错误的补数）**来衡量。一个合理的功效水平是0.80-0.90，这意味着如果效应存在于总体中，有80%-90%的概率能发现它。功效受多种因素影响：

- 1. 样本量——更大的样本量会提高功效。
- 2. 效应量——更大的效应会提高功效（大效应更容易检测）。
- 3. 显著性水平α（第一类错误概率）通常设定为0.05。例如，将α降低到0.01，会使得在原假设为真时更难拒绝它，但在原假设为假时也更难拒绝，从而功效降低。反之，将α提高到0.10，会使得在原假设为真时更容易拒绝它，但在原假设为假时也更容易拒绝，从而功效提高。
- 4. 你是使用单尾还是双尾假设，单尾统计检验往往比双尾检验更具功效。

如果我们未能拒绝原假设，可以认为总体中没有可检测的效应。然而，如果研究的功效不足（例如，样本量小），那么我们就不知道原假设是被正确接受，还是犯了第二类错误。

下面的代码展示了，给定样本量-*n*、第一类错误概率-*α*、效应量-*d*和功效-*power*中的任意三个，可以使用 `TTestPower().solve_power()` 函数求出第四个。

```python
from statsmodels.stats.power import TTestPower
n1 = 40;   print('Given sample size = n1 = ', n1)
d1 = 0.5;   print('Given Cohen d effect size = difference/s = ', d1)
alpha1 = 0.05;  print('Significance level = alpha = ', alpha1)
power1 = TTestPower().solve_power(nobs=n1, effect_size = d1,
                                 power = None, alpha = alpha1)
print('For the values above, power = {:.4f}\n'.format(power1))

power1 = 0.90;   print('Given power = ', power1)
d1 = 0.5;   print('Given Cohen d effect size = difference/s = ', d1)
alpha1 = 0.05;  print('Significance level = alpha = ', alpha1)
n1 = TTestPower().solve_power(nobs=None, effect_size = d1,
                             power = power1, alpha = alpha1)
print('Needed sample size = n1 = {:.4f}\n'.format(n1))

power1 = 0.90;   print('Given power = ', power1)
n1 = 40;   print('Given sample size = n1 = ', n1)
alpha1 = 0.05;  print('Significance level = alpha = ', alpha1)
d1 = TTestPower().solve_power(nobs=n1, effect_size = None,
                             power = power1, alpha = alpha1)
print('The detectable effect size = d1 = {:.4f}\n'.format(d1))

power1 = 0.90;   print('Given power = ', power1)
n1 = 40;   print('Given sample size = n1 = ', n1)
d1 = 0.5;   print('Given Cohen d effect size = difference/s = ', d1)
alpha1 = TTestPower().solve_power(nobs=n1, effect_size = d1,
                                 power = power1, alpha = None)
print('Probability of Type 1 error = alpha1 = {:.4f}\n'.format(alpha1))
```

Given sample size = n1 = 40
Given Cohen d effect size = difference/s = 0.5
Significance level = alpha = 0.05
For the values above, power = 0.8694

Given power = 0.9
Given Cohen d effect size = difference/s = 0.5
Significance level = alpha = 0.05
Needed sample size = n1 = 43.9955

Given power = 0.9
Given sample size = n1 = 40
Significance level = alpha = 0.05
The detectable effect size = d1 = 0.5256

Given power = 0.9
Given sample size = n1 = 40
Given Cohen d effect size = difference/s = 0.5
Probability of Type 1 error = alpha1 = 0.0698

绘制功效曲线更能说明问题，它展示了效应量和样本量的变化如何影响统计检验的功效。下图显示了检验的功效如何随着效应量的增大而增加（更大的效应量更容易检测）。对于更大的样本量，功效的增加也更为陡峭。

```python
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.stats.power import TTestIndPower

# power analysis varying parameters
effect_sizes = np.arange(0.1,1.6,0.1)
sample_sizes = np.array([10,20,30,40])

# plot power curves
TTestIndPower().plot_power(dep_var='effect_size', nobs=sample_sizes,
                           effect_size=effect_sizes,alpha=0.05)
plt.show()
```

## 检验的功效

![](img/aa8582c786706f354ba20892f12a1da1_219_0.png)

类似地，下图显示了检验的功效如何随着样本量的增加而增加。对于更大的效应量，曲线也更陡峭。

```python
# power analysis varying parameters
effect_sizes = np.array([0.2, 0.5, 0.8,1.3])
sample_sizes = np.array(range(5, 100))

# plot power curves
TTestIndPower().plot_power(dep_var='nobs', nobs=sample_sizes,
                           effect_size=effect_sizes,alpha=0.05)
plt.show()
```

![](img/aa8582c786706f354ba20892f12a1da1_220_0.png)

## 7.2 配对数据样本的均值检验

如果一个样本中的每个值都与另一个样本中的相应值配对，则这两个样本是**配对（相关）**的。配对样本的典型例子是同一受试者在饮食和运动治疗前后的两次体重测量。另一个配对样本的例子是比较校园书店和网上购买大学教科书的价格。在某些情况下，同一项研究可以同时以配对和非配对的方式进行。例如，考虑一项关于酒精对人们反应时间影响的研究。对于*配对*方法，我们可以让同一个受试者在饮酒前后进行反应时间测试。另一方面，我们也可以将所有受试者随机分配到两个*独立*的组。一组饮用真正的酒精饮料，另一组饮用口味相似的无酒精饮料。原则上，如果你有选择，配对设计要好得多，因为检验是在同一个人前后进行的，这消除了由于两组间无意偏差造成的混杂效应。显然，在许多情况下，配对设计是不可能的，例如，比较两个不同社会经济群体的考试成绩。我们将在下一节讨论独立样本检验。

## 配对数据样本的均值检验

关键观察在于，由于数据是配对的，我们可以构建**差值**。因此，我们得到**一组差值**，并回到上一节推导的单样本t检验，使用完全相同的代码！

$$H0: \mu_d = 0$$
$$H1: \mu_d \neq 0 \quad \text{或} \quad <>$$
$$SE = \frac{s_d}{\sqrt{n}} \qquad df = n - 1 \qquad t_{df} = \frac{\bar{d} - 0}{SE}$$
其中 $\bar{d}$ 是样本差值的均值，$n$ 是配对数，$s_d$ 是它们的标准差。

**示例**
在一项新锻炼系统有效性的测试中，随机选择了16名受试者进行观察。体重变化（前-后）的均值为2.7磅，标准差为5.5磅。该差值的最小值为-3.9，最大值为9.1。在5%的显著性水平下，是否存在差异？

**解答：**
这是一个经典的配对前后数据示例。事实上，我们已经得到了以*差值*形式呈现的摘要。与单样本均值检验代码相比，唯一的改变是将原假设H0设置为真实的总体均值差为0，即无差异。

**H0 : $\mu_d = 0$ （假设为真）**
**H1 : $\mu_d \neq 0$**
假设检验旨在确定样本均值2.7是否与声称的原假设0有显著差异，即锻炼课程前后是否存在显著差异。

```
[ ]: OneMeanTtest(xbar=2.7,s=5.5,n=16,mu0=0,ConfidenceLevels=[0.90,0.95,0.99])
```

```
单样本T检验详细计算
样本均值 xbar = 2.7000
样本标准差 = 5.5000
样本量 n = 16
原假设声称均值 mu0 = 0
置信水平 [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu 不等于 mu0 或单侧检验

xbar -+ 2.5*s 边界为 -11.0500, 16.4500
标准误 = SE = s/sqrt(n) = 5.5000/sqrt(16) = 1.3750
自由度 = df1 = 16-1 = 15

均值差 = xbar - mu0 = 2.7000 - 0.0000 = 2.7000
检验统计量 = t1 = 均值差/SE = 2.7000/1.3750 = 1.9636
```

P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 = 0.06838512873304659 0.03419256436652329

Cohen D = 均值差/s = 2.7000/5.5000 = 0.4909

置信区间（CI）方法
临界t值 = tstar = t.ppf(1-alpha/2,df=df1)
误差范围 = tstar*SE
CI = xbar +- 误差范围

| 置信水平 | tstar | SE | 误差范围 | xbar | CIL | CIR |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.7531 | 1.375 | 2.4104 | 2.7 | 0.2896 | 5.1104 |
| 1 | 0.95 | 2.1314 | 1.375 | 2.9307 | 2.7 | -0.2307 | 5.6307 |
| 2 | 0.99 | 2.9467 | 1.375 | 4.0517 | 2.7 | -1.3517 | 6.7517 |

![](img/aa8582c786706f354ba20892f12a1da1_222_0.png)

t检验的假设对差值同样成立。简单的随机抽样确保了独立性。差值数据的最小值/最大值在均值的2.5个标准差范围内，因此没有极端异常值。

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（**原分布**）是一个t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{5.5}{\sqrt{16}} = 1.375$。
**p值**是在上述t原分布下，观察到样本差值均值 $\bar{x} = 2.7$ 或更极端情况的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{2.7 - 0}{1.375} = 1.964$$

备择假设是双侧的 $H1 : \mu \neq 0$，因此必须考虑两个尾部。尾部面积之和为p值 = 0.0684 > 0.05 = $\alpha$，所以我们得出结论，*没有*足够的证据拒绝初始假设H0: $\mu = 0$。因此，该锻炼系统似乎无效。

使用置信区间方法，我们有95%的把握（5%的显著性误差）认为差值的真实总体均值在-0.231到5.631之间，该区间包含了声称的H0 : $\mu = 0$。这证实了我们*不*拒绝H0的结论。

## 示例

考虑来自openintro库的教科书数据集。它包含了UCLA书店和亚马逊上73本教科书的价格。检验在1%的显著性水平下是否存在差异。

这是另一个经典的配对数据示例——每本书在两个不同的卖家处有不同的价格。这次，我们有了实际的数据集，因此可以探索下图中差值的箱线图和直方图。在应用我的逐步函数之前，必须计算差值的均值、标准差和样本量。

H0 : $\mu = 0$ （假设为真）
H1 : $\mu \neq 0$
假设检验旨在确定样本均值 $\bar{x} = 12.762$ 是否与声称的原假设0有显著差异，即同一本教科书在UCLA书店和亚马逊的价格是否存在显著差异。

```
[ ]: import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/UCLAtextbooks.csv"
mydata = pd.read_csv(url) # 保存为mydata文件
mydata
```

```
[ ]: dept_abbr course isbn ucla_new amaz_new more diff
0 Am Ind C170 978-0803272620 27.67 27.95 Y -0.28
1 Anthro 9 978-0030119194 40.59 31.14 Y 9.45
2 Anthro 135T 978-0300080643 31.68 32.00 Y -0.32
3 Anthro 191HB 978-0226206813 16.00 11.52 Y 4.48
4 Art His M102K 978-0892365999 18.95 14.21 Y 4.74
... ... ... ... ... ... ...
68 Wld Art C180 978-1412923484 48.46 39.34 N 9.12
69 Wld Art C409A 978-0195390827 39.55 26.37 N 13.18
70 Wld Art 495 978-0820474151 29.65 24.19 Y 5.46
71 Wom Std M144 978-1570755637 23.76 18.72 Y 5.04
72 Wom Std 285 978-0822341147 27.70 18.22 Y 9.48

[73 行 x 7 列]
```

```
[ ]: mydata['difference'] = mydata['ucla_new'] - mydata['amaz_new']

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="difference", ax=axs[0])
sns.boxplot(data=mydata[["ucla_new","amaz_new"]], ax=axs[1])

from scipy import stats    # 内置函数方法
print('Python Ttest_1sampResult 内置函数')
print(stats.ttest_rel(mydata.ucla_new, mydata.amaz_new),'\n')

from scipy.stats import wilcoxon   # 内置函数方法
print('Python 非参数 Wilcoxon 内置函数')
print(wilcoxon(mydata.ucla_new, mydata.amaz_new),'\n')

# 我的函数详细计算
xbar1 = np.mean(mydata.difference);
s1 = np.std(mydata.difference,ddof=1);
n1 = len(mydata.difference);
OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=0,ConfidenceLevels=[0.90,0.95,0.99])
```

Python Ttest_1sampResult 内置函数
TtestResult(statistic=7.648771112479753, pvalue=6.927581126065491e-11, df=72)

Python 非参数 Wilcoxon 内置函数
WilcoxonResult(statistic=99.0, pvalue=9.216616365779943e-12)

单样本T检验详细计算
样本均值 xbar = 12.7616
样本标准差 = 14.2553
样本量 n = 73
原假设声称均值 mu0 = 0
置信水平 [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu 不等于 mu0 或单侧检验

xbar +- 2.5*s 边界为 -22.8766, 48.3999
标准误 = SE = s/sqrt(n) = 14.2553/sqrt(73) = 1.6685
自由度 = df1 = 73-1 = 72

均值差 = xbar - mu0 = 12.7616 - 0.0000 = 12.7616
检验统计量 = t1 = 均值差/SE = 12.7616/1.6685 = 7.6488
P值=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 =
6.927569629056052e-11 3.463784814528026e-11

Cohen D = 均值差/s = 12.7616/14.2553 = 0.8952

置信区间（CI）方法
临界t值 = tstar = t.ppf(1-alpha/2,df=df1)
误差范围 = tstar*SE
CI = xbar +- 误差范围

| 置信水平 | tstar | SE | 误差范围 | xbar | CIL | CIR |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.6663 | 1.6685 | 2.7801 | 12.7616 | 9.9815 | 15.5418 |
| 1 | 0.95 | 1.9935 | 1.6685 | 3.3260 | 12.7616 | 9.4356 | 16.0877 |
| 2 | 0.99 | 2.6459 | 1.6685 | 4.4145 | 12.7616 | 8.3472 | 17.1761 |

## 配对数据样本的均值检验

![](img/aa8582c786706f354ba20892f12a1da1_225_0.png)

一如既往，假设是简单的随机抽样，这确保了独立性。上面的直方图和箱线图显示数据右偏，但样本量 $n = 73 > 30$，因此中心极限定理保证了抽样分布的正态性，并且t检验对偏离正态性的情况是稳健的。我们还运行了非参数Wilcoxon检验进行比较——它得出了相同的结论。

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样原分布近似为t分布（尽管对于如此大的样本，也可以使用标准正态分布），其中 $SE = \frac{s}{\sqrt{n}} = \frac{14.255}{\sqrt{73}} = 1.668$。
**p值**是在上述t原分布下，观察到样本均值 $\bar{x}$ 或更极端情况的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{12.762 - 0}{1.668} = 7.649$$

备择假设是双侧的 $H1 : \mu \neq 0$，因此必须考虑两个尾部。尾部面积之和为p值 $= 6.93 \cdot 10^{-11} < 0.01 = \alpha$，所以我们得出结论，有足够的证据拒绝初始假设H0: $\mu = 0$。因此，教科书价格存在差异。

使用置信区间方法，我们有99%的把握（1%的显著性误差）认为差值的真实总体均值在8.35到17.18之间，该区间*不*包含声称的 $H0 : \mu = 0$。这证实了我们拒绝H0的结论。

## 示例

为了确定按摩对治疗肌肉疼痛是否有效，进行了一项试点研究，由一名认证治疗师治疗随机选择的患者。疼痛水平在治疗前后立即测量。数据在下面的代码中给出。数据是否表明治疗减轻了疼痛？在5%的显著性水平下进行检验。

首先，探索下图中差值（前-后）的箱线图和直方图。因为它询问的是*疼痛减轻*，这意味着

## 配对数据样本的均值检验

“治疗前”的平均疼痛评分高于“治疗后”；因此，这是一个向右的**单侧检验**：

**H0 : μd = 0**（假设为真）
**H1 : μd > 0**（注意这是一个单侧检验）

假设检验旨在确定样本均值 x̄ = 1.65 是否显著*大于*声称的原假设 H0: μd = 0，这意味着从治疗前到治疗后疼痛显著减轻。注意，在内置检验中必须使用 alternative = "greater"。

```python
import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns

mydata = pd.DataFrame({'before':[2, 3, 8, 2, 3, 3, 2, 6, 2, 5, 5, 3, 3, 3, 7, 5, 1, 3, 9, 1],
                       'after' :[0, 2, 6, 0, 0, 3, 3, 4, 1, 5, 2, 3, 0, 3, 3, 0, 2, 1, 4, 1]})

mydata['difference'] = mydata['before'] - mydata['after']

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="difference", ax=axs[0])
sns.boxplot(data=mydata[["before","after"]], ax=axs[1])

from scipy import stats    # Built-in function approach
print('Python Ttest_1sampResult built in function')
print(stats.ttest_rel(mydata.before, mydata.after, alternative='greater'),'\n')

from scipy.stats import wilcoxon    # Built-in function approach
print('Python non-parametric Wilcoxon built in function')
print(wilcoxon(mydata.before, mydata.after, alternative='greater'),'\n')

# My function detailed computations
xbar1 = np.mean(mydata.difference);
s1 = np.std(mydata.difference,ddof=1);
n1 = len(mydata.difference);
OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=0,ConfidenceLevels=[0.90,0.95,0.99])
```

Python Ttest_1sampResult built in function
TtestResult(statistic=4.066886812455412, pvalue=0.000328820598623293, df=19)

Python non-parametric Wilcoxon built in function
WilcoxonResult(statistic=115.0, pvalue=0.0008274046414323649)

One Mean T test detailed computation
Sample mean xbar = 1.6500
Sample standard deviation = 1.8144
Sample size n = 20
Null hypothesis claimed mean mu0 = 0
Confidence Levels [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu not mu0 or one-sided test

xbar -+ 2.5*s bounds are -2.8860, 6.1860
Standard Error = SE = s/sqrt(n) = 1.8144/sqrt(20) = 0.4057
degree of freedom = df1 = 20-1 = 19

meansdiff = xbar - mu0 = 1.6500 - 0.0000 = 1.6500
test statistic = t1 = meansdiff/SE = 1.6500/0.4057 = 4.0669
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
0.000657641197246539 0.0003288205986232695

Cohen D = meansdiff/s = 1.6500/1.8144 = 0.9094

Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar -+ MarginErr

| ConfLevel | tstar | SE | MarginErr | xbar | CIL | CIR |
|---|---|---|---|---|---|---|
| 0.90 | 1.7291 | 0.4057 | 0.7015 | 1.65 | 0.9485 | 2.3515 |
| 0.95 | 2.0930 | 0.4057 | 0.8492 | 1.65 | 0.8008 | 2.4992 |
| 0.99 | 2.8609 | 0.4057 | 1.1607 | 1.65 | 0.4893 | 2.8107 |

简单随机抽样确保了独立性。上面的直方图和箱线图没有显示极端异常值，因此正态性假设没有被违反。因此，t检验的假设成立。

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（**零分布**）是t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{1.814}{\sqrt{20}} = 0.406$。
**p值**是在我们的t零分布下（如上图所示）观察到观测样本均值 $\bar{x}$ 或更极端值的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{1.65 - 0}{0.406} = 4.067$$

备择假设是向右的单侧检验 $H1: \mu > 0$，因此我们只需考虑右尾面积，得到p值 $= 3.29 \cdot 10^{-4} = 0.000329 < 0.05 = \alpha$。因此，有足够证据在0.05水平（或在0.01水平）拒绝初始假设 H0: $\mu = 0$。因此，疼痛显著减轻。

对于单侧检验，我们必须使用 $1 - 2\alpha = 1 - 2 \cdot 0.05 = 0.90$ 置信水平，因为置信区间是双侧的。因此，我们有90%的把握（10%的显著性错误率）认为真实总体均值在0.95到2.35之间，该区间不包含声称的 $H_0: \mu = 0$。这证实了我们拒绝H0的结论。

## 示例

对一小部分学生在使用辅导中心前后进行测试。在1%的显著性水平上检验他们的成绩是否提高。

同样，我们有实际数据集；因此我们可以探索下图中差值的箱线图和直方图。还要注意，成绩提高的陈述意味着“治疗前”的平均分数小于“治疗后”；因此，这是一个*向左的单侧检验*。

**H0 : $\mu = 0$（假设为真）。**
**H1 : $\mu < 0$（单侧检验）。**
假设检验旨在确定差值的均值 $\bar{x} = -2.167$ 是否显著*小于*声称的原假设 $\mu_0 = 0$，即由于辅导，考试成绩是否有显著提高。

```python
import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns

mydata = pd.DataFrame({'before':[74, 89, 75, 83, 92, 91],
                       'after' :[78, 91, 77, 81, 96, 94]})

mydata['difference'] = mydata['before'] - mydata['after']

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="difference", ax=axs[0])
sns.boxplot(data=mydata[["before","after"]], ax=axs[1])

from scipy import stats    # Built-in function approach
print('Python Ttest_1sampResult built in function')
print(stats.ttest_rel(mydata.before, mydata.after, alternative='less'),'\n')

from scipy.stats import wilcoxon   # Built-in function approach
print('Python non-parametric Wilcoxon built in function')
print(wilcoxon(mydata.before, mydata.after, alternative='less'),'\n')

# My function detailed computations
xbar1 = np.mean(mydata.difference);
s1 = np.std(mydata.difference,ddof=1);
n1 = len(mydata.difference);
OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=0,ConfidenceLevels=[0.90,0.95,0.98,0.99])
```

Python Ttest_1sampResult built-in function
TtestResult(statistic=-2.381415742703763, pvalue=0.03152714133931948, df=5)

Python non-parametric Wilcoxon built-in function
WilcoxonResult(statistic=2.0, pvalue=0.046875)

## 配对数据样本的均值检验

One Mean T test detailed computation
Sample mean xbar = -2.1667
Sample standard deviation = 2.2286
Sample size n = 6
Null hypothesis claimed mean mu0 = 0
Confidence Levels [0.9, 0.95, 0.98, 0.99]

H0: mu = mu0
H1: mu not mu0 or one-sided test

xbar +- 2.5*s bounds are -7.7382, 3.4048
Standard Error = SE = s/sqrt(n) = 2.2286/sqrt(6) = 0.9098
degree of freedom = df1 = 6-1 = 5

meansdiff = xbar - mu0 = -2.1667 - 0.0000 = -2.1667
test statistic = t1 = meansdiff/SE = -2.1667/0.9098 = -2.3814
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided = 0.06305428267863888 0.03152714133931944

Cohen D = meansdiff/s = -2.1667/2.2286 = -0.9722

Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar +- MarginErr

| ConfLevel | tstar | SE | MarginErr | xbar | CIL | CIR |
|---|---|---|---|---|---|---|
| 0.90 | 2.0150 | 0.9098 | 1.8333 | -2.1667 | -4.0000 | -0.3333 |
| 0.95 | 2.5706 | 0.9098 | 2.3388 | -2.1667 | -4.5054 | 0.1721 |
| 0.98 | 3.3649 | 0.9098 | 3.0615 | -2.1667 | -5.2282 | 0.8948 |
| 0.99 | 4.0321 | 0.9098 | 3.6685 | -2.1667 | -5.8352 | 1.5019 |

简单随机抽样确保了独立性。本题中的数据集非常小，我们无法真正从直方图和/或箱线图确认正态性；然而，考试成绩往往呈钟形分布，因此可以合理地假设t检验的假设成立。

因此，$\frac{\bar{x}-\mu_0}{SE}$ 的抽样分布（**零分布**）是t分布，其中 $SE = \frac{s}{\sqrt{n}} = \frac{2.229}{\sqrt{6}} = 0.91$。

**p值**是在我们的t零分布下（如上图所示）观察到观测样本均值 $\bar{x} = -2.167$ 或更极端值的概率。

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{-2.167 - 0}{0.91} = -2.381$$

备择假设是向左的单侧检验 $H1 : \mu < 0$，因此我们只需考虑左尾面积，得到p值 = 0.0315271 > 0.01 = $\alpha$，因此*没有*足够证据拒绝初始假设 H0: $\mu = 0$。因此，在这个严格水平下，*没有*显著证据表明辅导带来了提高。如果使用通常的 $\alpha = 0.05$，则会拒绝H0。因此，注意显著性水平 $\alpha$ 非常重要。

对于单侧检验，我们必须使用 $1 - 2\alpha = 1 - 2 \cdot 0.01 = 0.98$ 置信水平，因为置信区间是双侧的（0.98已添加到置信水平列表中）。因此，我们有98%的把握（2%的显著性错误率）认为真实总体均值在-5.228到0.895之间，该区间包含声称的 $H0 : \mu = 0$。这证实了我们不拒绝H0的结论。

如果使用 $\alpha = 0.05$，则 $1 - 2\alpha = 1 - 2 \cdot 0.05 = 0.90$ 置信区间 $(-4.000, -0.333)$ 不包含0，将导致拒绝H0。

## 配对均值检验的功效

对于配对均值检验，**效应量**是配对组之间的标准化差异：

$$D = \frac{\bar{d}}{s_d}$$

其中 $\bar{d}$ 是配对差值的均值，$s_d$ 是其标准差。Cohen的指南类似：小 $D = 0.2$，中 $D = 0.5$，大 $D = 0.8$。另外，$n$ 现在是每个样本的观测数——即配对数。否则，计算和功效图与单样本检验相同。

## 7.3 两个独立样本的均值检验

最后，在这个较长的章节中，考虑两个**独立**（非配对）样本。它们的样本均值是 $\bar{x}_1$ 和 $\bar{x}_2$，样本标准差是 $s_1$ 和 $s_2$，样本量是 $n_1$ 和 $n_2$（样本量*不必相等*）。

使用t分布进行独立均值差异检验的条件如下：

1.  组间和组内的**独立性**。两个简单随机样本将确保每个组内的独立性，并且样本具有

## 两独立样本t检验

两独立样本t检验用于比较两个独立组的均值是否存在显著差异。其基本假设包括：

1. **独立性** - 两组数据相互独立（非配对）。
2. **正态性** - 对每组数据分别检查异常值的经验法则。

假设检验：
$H_0: \mu_1 = \mu_2 \iff \mu_1 - \mu_2 = 0$
$H_1: \mu_1 \neq \mu_2 \iff \mu_1 - \mu_2 \neq 0$

均值差的标准误计算方式取决于各组的方差：

### 1. 合并方差
假设总体方差相等：$\sigma_1^2 = \sigma_2^2$。如果原始数据可用，可以使用Levene检验来评估方差齐性。如果没有原始数据，当较大样本标准差与较小样本标准差的比值小于2时（经验法则），可假设方差相等。

$$合并方差 = s_p^2 = \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}$$

$$标准误 = SE = \sqrt{s_p^2 \left(\frac{1}{n_1} + \frac{1}{n_2}\right)}$$

$$检验统计量 = t_{df} = \frac{点估计 - 零假设值}{SE} = \frac{(\bar{x}_1 - \bar{x}_2) - (\mu_1 - \mu_2)}{s_p \sqrt{\frac{1}{n_1} + \frac{1}{n_2}}}$$

$$自由度 = df = n_1 + n_2 - 2$$

$$误差范围 = e = t_{df}^* SE \quad\quad 置信区间 = (\bar{x}_1 - \bar{x}_2) \pm e$$

### 2. 非合并方差
如果无法假设总体方差相等，则没有精确解，但可以使用Welch近似：

$$标准误 = SE = \sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}$$

$$检验统计量 = t_{df} = \frac{点估计 - 零假设值}{SE} = \frac{(\bar{x}_1 - \bar{x}_2) - (\mu_1 - \mu_2)}{\sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}}$$

$$自由度 = df = \frac{\left(\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}\right)^2}{\frac{\left(\frac{s_1^2}{n_1}\right)^2}{n_1 - 1} + \frac{\left(\frac{s_2^2}{n_2}\right)^2}{n_2 - 1}}$$

$$误差范围 = e = t_{df}^* SE \quad\quad 置信区间 = (\bar{x}_1 - \bar{x}_2) \pm e$$

## 两个独立样本的均值检验

```python
sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2)
print("sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2) = ")
print(' ({:d}-1){:.3f}**2 + ({:d}-1){:.3f}**2)/({:d}+{:d}-2) = {:.3f}'
      .format(n1,s1,n2,s2,n1,n2,sp2))
SE = np.sqrt(sp2*(1/n1+1/n2))
print("SE = np.sqrt(sp*(1/n1+1/n2)) = np.sqrt({:.3f}*(1/{:d}+1/{:d}) = {:.3f}"
      .format(sp2,n1,n2,SE))
df1 = n1+n2-2
print("degree of freedom = df = n1+n2-2 = {:d}+{:d}-2 = {:d}"
      .format(n1,n2,df1))
t1 = meansdiff/SE
print('t = meansdiff/SE = {:.3f}/{:.3f} = {:.3f}'
      .format(meansdiff,SE,t1))
pval2 = 2*(1 - t.cdf(x=abs(t1), df=df1))
print('pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))')
print("pval two and one tailed : ", pval2, pval2/2,'\n')

print("Compute confidence interval for the difference of means:")
alpha = 1-ConfLevels;
tstar = t.ppf(q=1-alpha/2,df=df1)
print("tstar = t.ppf(q=1-alpha/2,df=df1)")
MarginErr = tstar*SE;  # margin of error
print("MarginErr = tstar*SE")
CIL = meansdiff - MarginErr;  CIR = meansdiff + MarginErr;
print("CIL = meansdiff - MarginErr; CIR = meansdiff + MarginErr; ")
display = pd.DataFrame({'ConfLevels':ConfLevels,'tstar':tstar,
                        'SE':SE, 'MarginErr':MarginErr,'x1-x2':meansdiff,
                        'CIL':CIL,'CIR':CIR});
pd.set_option("display.precision", 4); print(display,'\n')

print("============================================")

print("2nd UNpooled approach (Welch Approximation):-------------- ")
SE = np.sqrt(s1**2/n1 + s2**2/n2)
print("SE = np.sqrt(s1^2/n1 + s2^2/n2) = ")
print("  sqrt({:.3f}**2/{:d} + {:.3f}**2/{:d}) = {:.3f}"
      .format(s1,n1,s2,n2,SE))
df1 = (s1**2/n1+s2**2/n2)**2/ \
      ((s1**2/n1)**2/(n1-1)+(s2**2/n2)**2/(n2-1));
print("degree of freedom = df = ",df1)
t1 = meansdiff/SE
print('t = meansdiff/SE = {:.3f}/{:.3f} = {:.3f}'
      .format(meansdiff,SE,t1))
pval2 = 2*(1 - t.cdf(x=abs(t1), df=df1))
print('pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))')
print("pval two and one tailed : ", pval2, pval2/2,'\n')

# P-value graphical illustration FYI-------------------------
xv = np.arange(-4, 4, 0.001)
plt.plot(xv, t.pdf(xv,df=df1))
xL=np.arange(-4,-np.abs(t1),0.001)
plt.fill_between(xL,t.pdf(xL,df=df1),color='r')
xR=np.arange(np.abs(t1),4,0.001)
plt.fill_between(xR,t.pdf(xR,df=df1),color='b')
#------------------------------------------------------------
```

```python
print("Compute confidence interval for the difference of means:")
alpha = 1-ConfLevels
tstar = t.ppf(q=1-alpha/2,df=df1)
print("tstar = t.ppf(q=1-alpha/2,df=df1)")
MarginErr = tstar*SE;  # margin of error
print("MarginErr = tstar*SE")
CIL = meansdiff - MarginErr;   CIR = meansdiff + MarginErr;
print("CIL = meansdiff - MarginErr;   CIR = meansdiff + MarginErr; ")
df = pd.DataFrame({'ConfLevels':ConfLevels,'tstar':tstar,'SE':SE,
                   'MarginErr':MarginErr,'x1-x2':meansdiff,'CIL':CIL,'CIR':CIR});
pd.set_option("display.precision", 4); print(df,'\n')

print("============================================")

print("Compute Cohen's d:")
averagesd = (s1+s2)/2;   d = meansdiff/averagesd
print('averagesd = (s1+s2)/2 = ({:.3f}+{:.3f})/2 = {:.3f}'
      .format(s1,s2,averagesd))
print("Cohen's d = meansdiff/averagesd = ({:.3f}/{:.3f})/2 = {:.3f}\n"
      .format(meansdiff,averagesd,d))
```

```python
[ ]: TwoMeansTtests2(x1=80,s1=12,n1=16,
                     x2=84,s2=14,n2=15,ConfLevels=[0.90,0.95,0.99])
```

两个独立均值T检验的详细计算
样本均值、标准差和样本量如下：
第1个样本：x1 = 80.000, s1 = 12.000, n1 = 16
第2个样本：x2 = 84.000, s2 = 14.000, n2 = 15
置信水平 [0.9, 0.95, 0.99]

H0: mu1-mu2 = 0
H1: mu1-mu2 不为 0 或单侧检验

第1个样本 xbar +- 2.5*s: (50.0000, 110.0000)
第2个样本 xbar +- 2.5*s: (49.0000, 119.0000)

标准差比率 <2?  = 1.1667

meansdiff = x1-x2 = 80.0000 - 84.0000 = -4.0000

==================================================
第1种合并方差方法：  ----------------------------------------
sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2) =
      (16-1)12.000**2 + (15-1)14.000**2)/(16+15-2) = 169.103
SE = np.sqrt(sp*(1/n1+1/n2)) = np.sqrt(169.103*(1/16+1/15)) = 4.674
自由度 = df = n1+n2-2 = 16+15-2 = 29
t = meansdiff/SE = -4.000/4.674 = -0.856
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
双尾和单尾p值：  0.39908551964946626 0.19954275982473313

计算均值差的置信区间：
tstar = t.ppf(q=1-alpha/2,df=df1)
MarginErr = tstar*SE
CIL = meansdiff - MarginErr; CIR = meansdiff + MarginErr;

| 置信水平 | tstar | SE | 误差范围 | x1-x2 | CIL | CIR |
|---|---|---|---|---|---|---|
| 0.90 | 1.6991 | 4.6736 | 7.9410 | -4 | -11.9410 | 3.9410 |
| 0.95 | 2.0452 | 4.6736 | 9.5586 | -4 | -13.5586 | 5.5586 |
| 0.99 | 2.7564 | 4.6736 | 12.8822 | -4 | -16.8822 | 8.8822 |

```python
============================================================
第2种非合并方差方法（Welch近似）：----------------
SE = np.sqrt(s1^2/n1 + s2^2/n2) =
    sqrt(12.000**2/16 + 14.000**2/15) = 4.698
自由度 = df =  27.67390755241222
t = meansdiff/SE = -4.000/4.698 = -0.852
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
双尾和单尾p值：  0.4017926906364071 0.20089634531820355

计算均值差的置信区间：
tstar = t.ppf(q=1-alpha/2,df=df1)
MarginErr = tstar*SE
CIL = meansdiff - MarginErr;   CIR = meansdiff + MarginErr;
置信水平  tstar      SE  误差范围  x1-x2       CIL       CIR
0      0.90  1.7018  4.6975    7.9943    -4  -11.9943   3.9943
1      0.95  2.0495  4.6975    9.6275    -4  -13.6275   5.6275
2      0.99  2.7656  4.6975   12.9915    -4  -16.9915   8.9915

============================================================
计算Cohen's d：
平均标准差 = (s1+s2)/2 = (12.000+14.000)/2 = 13.000
Cohen's d = meansdiff/averagesd = (-4.000/13.000)/2 = -0.308
```

![](img/aa8582c786706f354ba20892f12a1da1_235_0.png)

男性和女性组是独立的随机样本，因此组内和组间的独立性应成立。我们没有得到最小值和最大值来检查每个组的经验法则，但考试分数往往呈钟形分布，因此可以假设其正态性（无论如何，t检验对偏离正态性具有稳健性）。

备择假设 $H1 : \mu_1 - \mu_2 \neq 0$ 是双侧的，因此必须同时考虑左右尾部。**p值**是观察到观测到的样本均值差或更极端情况的概率，它是上图中所示两个尾部概率之和。

在这种情况下，标准差非常接近，因此可以使用合并方差方法，但合并与非合并方法的结果几乎相同。
p值 > 0.05 = $\alpha$，因此我们得出结论，*没有*足够的证据拒绝初始假设 H0: $\mu_1 - \mu_2 = 0$。因此，男性和女性的考试分数之间没有显著差异。此外，所有95%置信区间都包含声称的 H0: $\mu_1 - \mu_2 = 0$，这证实了我们*不*拒绝 H0 的结论。

## 示例

在本例中，我们得到了两家公司日薪的数据摘要：样本量分别为20和25，样本均值分别为240和220，标准差分别为26和12。第1组的最小值和最大值分别为200和275，第2组分别为200和245。我们希望确定两家公司日薪的差异在1%显著性水平下是否具有统计学意义。

请注意，由于我们被告知使用1%显著性水平，$\alpha$ 必须设置为0.01（置信水平0.99）。
$H0 : \mu_1 = \mu_2 \iff \mu_1 - \mu_2 = 0$ （假设成立）
$H1 : \mu_1 \neq \mu_2 \iff \mu_1 - \mu_2 \neq 0$

```python
[ ]: TwoMeansTtests2(x1=240,s1=26,n1=20,
                     x2=220,s2=12,n2=25,ConfLevels=[0.90,0.95,0.99])
```

```python
Two Independent Means T test detailed computation
Sample means, standard deviation, and sample size are:
1st Sample: x1 = 240.000, s1 = 26.000, n1 = 20
2nd Sample: x2 = 220.000, s2 = 12.000, n2 = 25
Confidence Levels [0.9, 0.95, 0.99]

H0: mu1-mu2 = 0
H1: mu1-mu2 not 0  or one-sided test

1st sample xbar +- 2.5*s: (175.0000, 305.0000)
2nd sample xbar +- 2.5*s: (190.0000, 250.0000)

standard deviations ratios <2?  = 2.1667
```

## 两个独立样本的均值检验

均值差 = x1-x2 = 240.0000 - 220.0000 = 20.0000

```
=============================================================
第一种合并方法：-------------------------------------------------
sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2) =
    (20-1)26.000**2 + (25-1)12.000**2)/(20+25-2) = 379.070
SE = np.sqrt(sp*(1/n1+1/n2)) = np.sqrt(379.070*(1/20+1/25)) = 5.841
自由度 = df = n1+n2-2 = 20+25-2 = 43
t = 均值差/SE = 20.000/5.841 = 3.424
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
双尾和单尾p值：  0.001366515043855987 0.0006832575219279935

计算均值差的置信区间：
tstar = t.ppf(q=1-alpha/2,df=df1)
边际误差 = tstar*SE
CIL = 均值差 - 边际误差; CIR = 均值差 + 边际误差;
  置信水平  tstar     SE  边际误差  x1-x2     CIL     CIR
0       0.90  1.6811  5.8409    9.8190     20  10.1810  29.8190
1       0.95  2.0167  5.8409   11.7793     20   8.2207  31.7793
2       0.99  2.6951  5.8409   15.7419     20   4.2581  35.7419

=============================================================
第二种非合并方法（Welch近似）：-----------------
SE = np.sqrt(s1^2/n1 + s2^2/n2) =
    sqrt(26.000**2/20 + 12.000**2/25) = 6.290
自由度 = df =  25.442573732854534
t = 均值差/SE = 20.000/6.290 = 3.180
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
双尾和单尾p值：  0.0038511672711767364 0.0019255836355883682

计算均值差的置信区间：
tstar = t.ppf(q=1-alpha/2,df=df1)
边际误差 = tstar*SE
CIL = 均值差 - 边际误差;   CIR = 均值差 + 边际误差;
  置信水平  tstar     SE  边际误差  x1-x2     CIL     CIR
0       0.90  1.7070  6.2897   10.7365     20   9.2635  30.7365
1       0.95  2.0577  6.2897   12.9424     20   7.0576  32.9424
2       0.99  2.7835  6.2897   17.5072     20   2.4928  37.5072

=============================================================
计算Cohen's d：
平均标准差 = (s1+s2)/2 = (26.000+12.000)/2 = 19.000
Cohen's d = 均值差/平均标准差 = (20.000/19.000)/2 = 1.053
```

假设来自两家公司的员工组是独立的随机样本，因此组内和组间独立性成立。每组的最小值和最大值都在 $\bar{x} \pm 2.5s$ 范围内，因此观测值不是极端值，可以假设正态性（t检验对偏离正态性的情况具有稳健性）。

备择假设 $H1: \mu_1 - \mu_2 \neq 0$ 是双侧的，因此必须同时考虑左右尾部。**p值**是观察到观测到的样本均值差或更极端情况的概率，是上图所示两个尾部概率之和。

这次，标准差之比大于2，不应使用合并方法。我们也可以在最终输出中看到其结果差异很大。不过结论仍然相同。$p值 < 0.01 = \alpha$，因此我们得出结论，有足够的证据拒绝初始假设 H0: $\mu_1 - \mu_2 = 0$。因此，组间存在显著差异。此外，99%置信区间不包含声称的0，这证实了我们拒绝H0的结论。

## **示例**

再次考虑HELPrct文件。按性别比较平均`cesd`抑郁分数。我们想在1%的显著性水平上检验是否存在显著差异。

## 两个独立样本的均值检验

这次我们有一个实际的数据文件，因此在下图中，我们按性别分别探索直方图和箱线图。此外，使用Levene检验来评估组方差的相等性。

$H0: \mu_1 = \mu_2 \iff \mu_1 - \mu_2 = 0$ （假设为真）
$H1: \mu_1 \neq \mu_2 \iff \mu_1 - \mu_2 \neq 0$

```
[ ]: import pandas as pd; import numpy as np; from scipy import stats
import matplotlib.pyplot as plt; import seaborn as sns

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # 保存为mydata文件
mydata[['cesd','sex']].head()
```

```
[ ]:     cesd    sex
0    49    male
1    30    male
2    39    male
3    15    female
4    39    male
```

```
[ ]: data1 = mydata.loc[mydata['sex']=='female']['cesd']   # 第一个变量
data2 = mydata.loc[mydata['sex']=='male']['cesd']       # 第二个变量

print("Levene检验结果，用于检查方差相等假设：")
print(stats.levene(data1, data2),'\n')

print("独立样本T检验内置函数（假设方差相等）：\n-->")
print(stats.ttest_ind(data1, data2, equal_var=True),'\n')
print("独立样本T检验内置函数（不假设方差相等）：\n-->")
print(stats.ttest_ind(data1, data2, equal_var=False),'\n')

print("内置非参数Mann Whitney函数的结果：")
print(stats.mannwhitneyu(data1, data2),'\n')

fig, axs = plt.subplots(1, 2, figsize=(7, 3))
sns.histplot(data=mydata,x="cesd",hue="sex", ax=axs[0])
sns.boxplot(data=mydata,x="cesd",y="sex", ax=axs[1])
```

Levene检验结果，用于检查方差相等假设：
LeveneResult(statistic=0.37376603677822684, pvalue=0.5412666039580007)

独立样本T检验内置函数（假设方差相等）：
TtestResult(statistic=3.8800707068561255, pvalue=0.00011999508048677403,
df=451.0)

独立样本T检验内置函数（不假设方差相等）：
TtestResult(statistic=3.733669101195794, pvalue=0.00025872584417343473,
df=166.59197910731234)

内置非参数Mann Whitney函数的结果：
MannwhitneyuResult(statistic=23105.0, pvalue=0.00010334835267409345)

```
[ ]: x1 = np.mean(data1); s1 = np.std(data1,ddof=1); n1 = len(data1);
    x2 = np.mean(data2); s2 = np.std(data2,ddof=1); n2 = len(data2);
    TwoMeansTtests2(x1=x1,s1=s1,n1=n1,
                    x2=x2,s2=s2,n2=n2,ConfLevels=[0.90,0.95,0.99])
```

两个独立均值T检验详细计算
样本均值、标准差和样本量如下：
第一个样本：x1 = 36.888, s1 = 13.018, n1 = 107
第二个样本：x2 = 31.598, s2 = 12.103, n2 = 346
置信水平 [0.9, 0.95, 0.99]

H0: mu1-mu2 = 0
H1: mu1-mu2 不等于 0 或单侧检验

第一个样本 xbar -+ 2.5*s: (4.3437, 69.4320)
第二个样本 xbar -+ 2.5*s: (1.3400, 61.8566)

标准差之比 <2?  = 1.0755

均值差 = x1-x2 = 36.8879 - 31.5983 = 5.2896

==================================================
第一种合并方法：--------------------------------------------------
sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2) =
      (107-1)13.018**2 + (346-1)12.103**2)/(107+346-2) = 151.889
SE = np.sqrt(sp*(1/n1+1/n2)) = np.sqrt(151.889*(1/107+1/346)) = 1.363
自由度 = df = n1+n2-2 = 107+346-2 = 451
t = 均值差/SE = 5.290/1.363 = 3.880
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
双尾和单尾p值：  0.00011999508048665675 5.999754024332837e-05

计算均值差的置信区间：
tstar = t.ppf(q=1-alpha/2,df=df1)
边际误差 = tstar*SE
CIL = 均值差 - 边际误差; CIR = 均值差 + 边际误差;

## 两个独立样本的均值检验

| 置信水平 | tstar | SE | 边际误差 | x1-x2 | CIL | CIR |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.6482 | 1.3633 | 2.2470 | 5.2896 | 3.0426 | 7.5366 |
| 1 | 0.95 | 1.9652 | 1.3633 | 2.6792 | 5.2896 | 2.6104 | 7.9687 |
| 2 | 0.99 | 2.5868 | 1.3633 | 3.5265 | 5.2896 | 1.7631 | 8.8161 |

```
============================================================
第二种非合并方法（Welch近似）：----------------
SE = np.sqrt(s1^2/n1 + s2^2/n2) =
    sqrt(13.018**2/107 + 12.103**2/346) = 1.417
自由度 = df =  166.5919791073123
t = 均值差/SE = 5.290/1.417 = 3.734
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
双尾和单尾p值：  0.000258725844173302 0.000129362922086651

计算均值差的置信区间：
tstar = t.ppf(q=1-alpha/2,df=df1)
边际误差 = tstar*SE
CIL = 均值差 - 边际误差;   CIR = 均值差 + 边际误差;
```

| 置信水平 | tstar | SE | 边际误差 | x1-x2 | CIL | CIR |
|---|---|---|---|---|---|---|
| 0 | 0.90 | 1.6541 | 1.4167 | 2.3433 | 5.2896 | 2.9462 | 7.6329 |
| 1 | 0.95 | 1.9743 | 1.4167 | 2.7971 | 5.2896 | 2.4925 | 8.0866 |
| 2 | 0.99 | 2.6057 | 1.4167 | 3.6915 | 5.2896 | 1.5981 | 8.9811 |

```
============================================================
计算Cohen's d：
平均标准差 = (s1+s2)/2 = (13.018+12.103)/2 = 12.560
Cohen's d = 均值差/平均标准差 = (5.290/12.560)/2 = 0.421
```

## 两个独立样本的均值检验

可以假设男性和女性药物滥用者是独立的随机样本，因此组内和组间的独立性成立。上图显示了男性和女性的直方图和箱线图。图形没有明显的偏斜，也没有极端异常值，因此我们可以假设数据服从正态分布。样本量足够大，中心极限定理（CLT）保证了样本均值的正态性。我们还查看了非参数检验以作比较。

由于Levene检验显示的p值远高于0.05，因此可以假设方差相等，合并方法是合理的。无论如何，合并和非合并方法得出的结果是相同的。

*p值* < 0.01 = α，因此我们得出结论，有足够的证据拒绝初始假设 H0: μ₁ − μ₂ = 0。不同性别的抑郁评分存在显著差异。此外，99%置信区间*不*包含声称的0，这证实了我们拒绝H0的结论。

## 示例

在这个例子中，我们想确定堪萨斯城和盐湖城的音乐会门票平均价格是否存在显著差异。我们从堪萨斯城抽取了11张票根，从盐湖城抽取了10张。使用0.05的显著性水平检验该主张。注意，这里使用了Welch近似！

这次，数据集很小，最好直接输入到pd.DataFrame中。下图显示了按城市分组的直方图和箱线图。使用Levene检验来评估组方差的相等性。注意数据是如何以长格式输入的：所有价格都输入到变量*price*中，分类变量*city*标识其来自哪个城市。

H0 : μ₁ = μ₂ ⟺ μ₁ − μ₂ = 0 (假设为真)
H1 : μ₁ ≠ μ₂ ⟺ μ₁ − μ₂ ≠ 0

```python
import pandas as pd; import numpy as np; from scipy import stats
import matplotlib.pyplot as plt; import seaborn as sns

mydata = pd.DataFrame({'price': [7, 8, 9, 6, 7, 7, 8, 9, 7, 6, 13, 11, 16,
                                 9, 14, 10, 9, 11, 8, 14],
                        'city': ["KC","KC","KC","KC","KC","KC","KC","KC","KC",
                                 "KC","KC","SL","SL","SL","SL","SL","SL","SL",
                                 "SL","SL","SL"]})
```

```python
data1 = mydata.loc[mydata['city']=='KC']['price']    # 1st variable
data2 = mydata.loc[mydata['city']=='SL']['price']    # 2nd variable

print("Results from Levene's test to check equality of variance assumption:")
print(stats.levene(data1, data2), '\n')

print("Independent Samples T-test built in function (NOT assume equal variances)")
print(stats.ttest_ind(data1, data2, equal_var=False), '\n')
```

```python
print("Results from built in Non-parametric Mann Whitney function:")
print(stats.mannwhitneyu(data1, data2),'\n')

fig, axs = plt.subplots(1, 2, figsize=(7, 3))
sns.histplot(data=mydata,x="price",hue="city", ax=axs[0])
sns.boxplot(data=mydata,x="price",hue="city", ax=axs[1])
```

Results from Levene's test to check equality of variance assumption:
LeveneResult(statistic=6.9249668313112425, pvalue=0.01643892458076757)

Independent Samples T-test built in function (NOT assume equal variances)
TtestResult(statistic=-4.65285335326208, pvalue=0.0006297276542999839,
df=11.459853276011748)

Results from built in Non-parametric Mann Whitney function:
MannwhitneyuResult(statistic=5.0, pvalue=0.0004181928783958954)

```python
x1 = np.mean(data1); s1 = np.std(data1,ddof=1); n1 = len(data1);
x2 = np.mean(data2); s2 = np.std(data2,ddof=1); n2 = len(data2);
TwoMeansTtests2(x1=x1,s1=s1,n1=n1,
                x2=x2,s2=s2,n2=n2,ConfLevels=[0.90,0.95,0.99])
```

Two Independent Means T test detailed computation
Sample means, standard deviation, and sample size are:
1st Sample: x1 = 7.364, s1 = 1.027, n1 = 11
1st Sample: x2 = 11.500, s2 = 2.635, n2 = 10
Confidence Levels [0.9, 0.95, 0.99]

H0: mu1-mu2 = 0
H1: mu1-mu2 not 0  or one-sided test

1st sample xbar -+ 2.5*s: (4.7964, 9.9309)
2nd sample xbar +- 2.5*s: (4.9119, 18.0881)

standard deviations ratios <2?  = 2.5662

meansdiff = x1-x2 = 7.3636 - 11.5000 = -4.1364

==================================================
1st Pooled approach:  --------------------------------------------------
sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2) =
      (11-1)1.027**2 + (10-1)2.635**2)/(11+10-2) = 3.844
SE = np.sqrt(sp*(1/n1+1/n2)) = np.sqrt(3.844*(1/11+1/10)) = 0.857
degree of freedom = df = n1+n2-2 = 11+10-2 = 19
t = meansdiff/SE = -4.136/0.857 = -4.828
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
pval two and one tailed :  0.00011681853580802759 5.8409267904013795e-05

Compute confidence interval for the difference of means:
tstar = t.ppf(q=1-alpha/2,df=df1)
MarginErr = tstar*SE
CIL = meansdiff - MarginErr; CIR = meansdiff + MarginErr;

| ConfLevels | tstar | SE | MarginErr | x1-x2 | CIL | CIR |
|---|---|---|---|---|---|---|
| 0.90 | 1.7291 | 0.8567 | 1.4814 | -4.1364 | -5.6177 | -2.6550 |
| 0.95 | 2.0930 | 0.8567 | 1.7931 | -4.1364 | -5.9295 | -2.3433 |
| 0.99 | 2.8609 | 0.8567 | 2.4510 | -4.1364 | -6.5874 | -1.6854 |

==================================================
2nd UNpooled approach (Welch Approximation):--------------
SE = np.sqrt(s1^2/n1 + s2^2/n2) =
    sqrt(1.027**2/11 + 2.635**2/10) = 0.889
degree of freedom = df =  11.459853276011748
t = meansdiff/SE = -4.136/0.889 = -4.653
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
pval two and one tailed :  0.0006297276542999164 0.0003148638271499582

Compute confidence interval for the difference of means:
tstar = t.ppf(q=1-alpha/2,df=df1)
MarginErr = tstar*SE
CIL = meansdiff - MarginErr;    CIR = meansdiff + MarginErr;

| ConfLevels | tstar | SE | MarginErr | x1-x2 | CIL | CIR |
|---|---|---|---|---|---|---|
| 0.90 | 1.7893 | 0.889 | 1.5907 | -4.1364 | -5.7271 | -2.5457 |
| 0.95 | 2.1903 | 0.889 | 1.9471 | -4.1364 | -6.0835 | -2.1892 |
| 0.99 | 3.0809 | 0.889 | 2.7389 | -4.1364 | -6.8753 | -1.3974 |

==================================================
Compute Cohen's d:
averagesd = (s1+s2)/2 = (1.027+2.635)/2 = 1.831
Cohen's d = meansdiff/averagesd = (-4.136/1.831)/2 = -2.259
```

两个城市的门票价格是独立的随机样本，因此组内和组间的独立性得以保持。上图显示了按组分组的直方图和箱线图。图形没有极端偏斜，也没有极端异常值。我们还查看了非参数检验以作比较。

由于Levene检验显示的p值小于0.05，因此不能假设方差相等，不应使用合并方法。

Welch近似给出的双侧*p值* < 0.01 = α，因此我们得出结论，有足够的证据拒绝初始假设 H0: μ₁ − μ₂ = 0。两个城市的价格存在显著差异。此外，99%置信区间*不*包含声称的0，这证实了我们拒绝H0的结论。

# 8 相关与回归

在本章中，我们介绍确定两个数值变量之间是否存在线性相关或关联的方法。如果存在，我们将学习如何推导线性模型以及如何将其用于预测，这在从商业和金融到生物学和医学等许多不同领域的应用中都非常重要。例如，基于收入、消费者债务以及关于一个人的其他几个预测变量，我们可能对预测一个人的信用评级感兴趣。或者，我们可能对基于当前经济状况和公司上一年的表现来预测其销售增长感兴趣。在医学中，基于健康测量和新药剂量来预测患者的血压将非常重要。公平地说，上面更有趣的例子有多个预测变量，这被称为多元回归，将在后面的章节中详细讨论。在本章中，我们研究一般的相关性，但线性模型仅限于单个预测变量。

## 8.1 相关性

举个例子，让我们回到前面第1章和第2章提到的文件MHEALTH.csv。它包含了40名男性的许多健康测量数据。让我们研究体重（WT）对腰围（WAIST）的依赖性。每当您计划进行相关/回归研究时，您*必须始终从散点图开始*，如下图所示。

```python
import pandas as pd; import numpy as np
import seaborn as sns; import matplotlib.pyplot as plt

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTHs.csv"
mydata = pd.read_csv(url)   # save as mydata file
# mydata.head(10)
sns.scatterplot(data=mydata, x="WAIST", y="WT")
```

数据存在相当大的变异，但总体上呈现出正斜率的线性趋势。毫不意外，腰围较大的男性体重也更高。衡量这种*线性趋势*强度的数值指标是**皮尔逊相关系数**：

$$r = \frac{1}{n-1} \sum_{i=1}^{n} (z_x)_i \cdot (z_y)_i = \frac{1}{n-1} \sum_{i=1}^{n} \frac{x_i - \bar{x}}{s_x} \cdot \frac{y_i - \bar{y}}{s_y} \quad (8.1)$$

其中 $n$ 是数据点对的数量。`scipy.stats` 库提供了一个有效的函数来执行这个相当繁琐的计算。

```python
from scipy.stats import pearsonr
r = pearsonr(mydata.WAIST, mydata.WT);
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
```

Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=0.8889256283970652, pvalue=1.8716847367134364e-14)

请注意，由于 $r$ 是使用标准化的 z 分数定义的，它是一个无量纲的数字，不依赖于任一变量的测量单位。例如，假设 x 是公寓的平方英尺数（$ft^2$），y 是其美元价格。如果我们将 x 改为平方米和/或将 y 改为千美元，相关系数不会改变。此外，x 和 y 在 $r$ 公式中是对称出现的，因此它们可以互换。

## 相关性

相关系数始终在 $-1 \leq r \leq 1$ 之间，下图展示了不同的样本散点图及其相关性。

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/CorrRcompare.JPG'
page = requests.get(url); Image.open(BytesIO(page.content))
```

相关系数的一组启发式界限可以定义如下：

- 1. $0 \leq |r| \leq 0.3$ - 无相关性到弱相关性
- 2. $0.3 \leq |r| \leq 0.6$ - 弱相关性到中等相关性
- 3. $0.6 \leq |r| \leq 1$ - 中等相关性到强相关性。

这些界限并不精确，很大程度上取决于研究领域。在科学或工程实验中，当变量通过物理定律相关时，相关性必须非常高，接近 -1 或 1。另一方面，在商业、经济学、医学等领域，考虑到人类行为的所有变异性，即使 0.6 的相关性也可能被认为是强的。在上图中，从上到下、从左到右，相关系数从完全正相关递减到强、中等、弱、无相关，负相关的情况类似。请注意，皮尔逊相关系数 $r$ 仅量化**线性**相关性。它**无法**描述任何**非线性**关系。$r$ 仍然可以计算，但如下面的图所示，它没有多大意义。

```python
n1 = 40; a = 1; b= 0.5; c = -2; sig = 1;
x = np.random.uniform(low=-2, high=1.75, size=n1)
y = a+b*x+c*x**2+ np.random.normal(loc=0.0, scale=1.0, size=n1)
from scipy.stats import pearsonr
r = pearsonr(x,y);
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
sns.scatterplot(x=x,y=y)
```

Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=0.2536672308873064, pvalue=0.11424060228942981)

相关系数的公式 $r = \frac{1}{n-1} \sum_{i=1}^{n} (z_x)_i \cdot (z_y)_i$，以及下图可以帮助理解相关性的符号和大小。

```python
n1 = 200; a = 1; b= 0.5; sig = 0.3;
x = np.random.uniform(low=-2, high=2, size=n1)
y = a + b*x + np.random.normal(loc=0.0, scale=sig, size=n1)
from scipy.stats import pearsonr
r = pearsonr(x,y);
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
fig, axs = plt.subplots(ncols=3,figsize=(7,3))
sns.scatterplot(x=x,y=y, ax = axs[0])
y = np.random.uniform(low=-2, high=2, size=n1)
r = pearsonr(x,y);
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
sns.scatterplot(x=x,y=y, ax = axs[1])
y = a - b*x + np.random.normal(loc=0.0, scale=sig, size=n1)
r = pearsonr(x,y);
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
sns.scatterplot(x=x,y=y, ax = axs[2])
```

Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=0.8813611654172478, pvalue=2.1305371897896783e-66)
Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=-0.002099667931854406, pvalue=0.9764596789551836)
Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=-0.8822726517735485, pvalue=1.0405663967474857e-66)

对于正斜率（上坡）线，$z_x$ 和 $z_y$ 要么都 $> 0$，要么都 $< 0$；因此 $\sum z_x \cdot z_y$ 为正且较大。类似地，对于负斜率（下坡）线，$z_x$ 和 $z_y$ 符号相反，所以 $\sum z_x \cdot z_y$ 为负且较大。对于中间图中的点，它们分布杂乱，$z_x \cdot z_y$ 符号不同并相互抵消，因此 $\sum z_x \cdot z_y$ 接近 0。这个和除以 $n - 1$ 进行平均，从而得到界限 $-1 \le r \le 1$。

样本相关系数 $r$ 是总体真实相关系数 $\rho$ 的近似值。$\rho$ 的假设检验为：
H0: $\rho = 0$ - 无线性相关
H1: $\rho \neq 0$ - 存在线性相关
该假设使用自由度为 $df = n - 2$ 的 t 分布进行检验：

$$SE = \sqrt{\frac{1 - r^2}{n - 2}} \quad (8.2)$$

$$t = \frac{(\text{点估计}) - (\text{零值})}{SE} = \frac{r - 0}{SE} = \frac{r}{SE} \quad (8.3)$$

请注意，皮尔逊 r 假设检验是一种参数检验，数据必须满足通常的假设，即两个变量都服从正态分布。至少不应有异常值显著改变 r。此类异常值是强影响观测值，将在本章后面讨论。

例如，对于 MHEALTH 数据文件中的 WT 和 WAIST 尺寸，上述公式给出：

```python
from scipy import stats
r = stats.pearsonr(mydata['WAIST'],mydata['WT']);
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
# step by step calculation of r to confirm
x = mydata['WAIST']; y = mydata['WT'];
xbar = np.mean(x); ybar = np.mean(y);
sx = np.std(x,ddof=1); sy = np.std(y,ddof=1); n = len(x)
print('xbar = {:.3f}, ybar = {:.3f}, sx = {:.3f}, sy = {:.3f}, n = {:d}'
      .format(xbar, ybar, sx, sy, n))
zx = (x-xbar)/sx;  zy = (y-ybar)/sy; r = sum(zx*zy)/(n-1);
SE = np.sqrt((1-r**2)/(n-2));  t1 = r/SE;
from scipy.stats import t
pval2 = 2*(1 - t.cdf(np.abs(t1), df=n-2));
print('r = {:.3f}, SE = {:.3f}, t = {:.3f}, pval2 = {:.3e}'
      .format(r, SE, t1, pval2))
```

Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=0.8889256283970652, pvalue=1.8716847367134364e-14)
xbar = 91.285, ybar = 172.550, sx = 9.862, sy = 26.327, n = 40
r = 0.889, SE = 0.074, t = 11.963, pval2 = 1.865e-14

因此，WAIST 和 WT 呈强正线性相关。此外，p 值 < 0.05，因此我们可以拒绝 H0: $\rho = 0$（无线性相关），并声称这种相关性是显著的。

另一方面，对于 WT 和 PULSE，实际上没有相关性，且 p 值 > 0.05（不显著）：

```python
print("Pearson correlation coefficient between PULSE and WT: ")
print(pearsonr(mydata['PULSE'],mydata['WT']),'\n')
sns.scatterplot(data=mydata, x="PULSE", y="WT")
```

Pearson correlation coefficient between PULSE and WT:
PearsonRResult(statistic=0.055829081775840124, pvalue=0.7322270590212745)

## 相关性

![](img/aa8582c786706f354ba20892f12a1da1_253_0.png)

请注意，相关性的强度由 $r$ 的大小决定，而其显著性则由相应 t 检验的 p 值决定。两者相关，但并非同一回事。例如，对于一个大型数据集，即使一个很弱的相关系数也可能具有统计学意义。

在存在多个相互关联的数值变量的情况下，可能存在许多成对的相关系数。下面的代码提供了一种高效的方法，可以一次性获得所有成对相关系数并进行可视化表示。

```
r = mydata[['AGE', 'HT', 'WT', 'WAIST', 'PULSE', 'CHOL', 'BMI']].corr(method='pearson'); r
```

| | AGE | HT | WT | WAIST | PULSE | CHOL | BMI |
|---|---|---|---|---|---|---|---|
| AGE | 1.000000 | 0.288736 | 0.285481 | 0.428930 | -0.121024 | -0.015371 | 0.137197 |
| HT | 0.288736 | 1.000000 | 0.522246 | 0.268548 | -0.132260 | -0.171151 | -0.089097 |
| WT | 0.285481 | 0.522246 | 1.000000 | 0.888926 | 0.055829 | -0.025909 | 0.799659 |
| WAIST | 0.428930 | 0.268548 | 0.888926 | 1.000000 | 0.141870 | 0.102332 | 0.855092 |
| PULSE | -0.121024 | -0.132260 | 0.055829 | 0.141870 | 1.000000 | 0.087083 | 0.180831 |
| CHOL | -0.015371 | -0.171151 | -0.025909 | 0.102332 | 0.087083 | 1.000000 | 0.110292 |
| BMI | 0.137197 | -0.089097 | 0.799659 | 0.855092 | 0.180831 | 0.110292 | 1.000000 |

```
sns.set(rc={'figure.figsize':(9.7,4.27)})
sns.heatmap(r,linewidth=1,annot=True,annot_kws={'size':20})
```

![](img/aa8582c786706f354ba20892f12a1da1_254_0.png)

因此，体重（WT）与年龄（AGE）呈弱相关，与胆固醇（CHOL）不相关，与身高（HT）呈中度相关，与身体质量指数（BMI）呈强正相关。我们可以通过 p 值来检验单个相关性的显著性，例如对于体重（WT）和身高（HT）：

```
python
pearsonr(mydata['HT'],mydata['WT'])
```

```
output
PearsonRResult(statistic=0.5222462687506603, pvalue=0.000547057356449642)
```

此外，$r$ 的平方——$r^2$——被称为**决定系数**，具有重要的意义。它表示响应变量 y 的变异中，可由 x 和 y 之间的线性关系解释的比例。

```
python
r, pval = pearsonr(mydata['HT'],mydata['WT'])
print('r = {:.3f}, pval = {:.10f}, r-squared = {:.3f}'.format(r, pval, r**2))
```

```
output
r = 0.522, pval = 0.0005470574, r-squared = 0.273
```

例如，对于身高（HT）和体重（WT）之间的关系，$r^2 = 0.522^2 = 0.273$。因此，体重（WT）变异的 27.3% 可以由其与身高（HT）的线性关系来解释。另一方面，对于体重（WT）和脉搏（PULSE）之间的关系，$r^2 = 0.056^2 = 0.0031$。因此，体重（WT）变异中只有 0.31% 可以由其与脉搏（PULSE）的线性关系来解释（两者无关系）。

重申开头提出的观点：**相关性并不意味着因果关系**。只有随机实验才能用于评估因果关系！

## 8.1.1 斯皮尔曼相关

当样本量较小和/或数据偏斜时，无法假设其正态性，此时应使用不依赖此假设的非参数检验。斯皮尔曼等级相关可以评估两个连续变量或有序变量之间的单调关系。在这种关系中，变量倾向于一起变化，但不一定以恒定的速率变化。与其他非参数检验（如 Wilcoxon、Mann-Whitney 等）类似，斯皮尔曼相关系数基于排序后的值而非原始数据。作为一种排序方法，它也可以自然地用于有序变量，如李克特量表（1 - 非常不同意，2 - 不同意，3 - 中立，4 - 同意，5 - 非常同意）。

举个例子，考虑一个关于一个人在过去一周服用的药物数量（离散计数变量，非正态分布）与标准记忆测试得分之间可能存在的相关性的数据文件。我们预期服药数量越多，患者的记忆力越差；因此应使用单侧检验。该数据集很小。

```
[ ]: mydata = pd.DataFrame({'NumberMeds': [3,4,1,0,3,1,1,3,5,7,3,2,2,0],
                          'TestScore':
                          [16,19,12,14,16,16,11,11,10,11,13,16,20,14]})
from scipy import stats
r, pval = stats.spearmanr(mydata['NumberMeds'],mydata['TestScore'])
print('r = {:.3f}, pval = {:.10f}, pval/2 = {:.10f}, r-squared = {:.3f}'.
      format(r, pval, pval/2, r**2))
r = mydata.corr(method='spearman'); r
```

r = -0.163, pval = 0.5784273124, pval/2 = 0.2892136562, r-squared = 0.026

```
[ ]:           NumberMeds  TestScore
NumberMeds     1.000000  -0.162685
TestScore     -0.162685   1.000000
```

相关系数为负（如预测所示），但很弱，且在任何可接受的显著性水平上都不具有统计学意义。请注意，我们必须将获得的 p 值除以 2（单侧检验），但它仍然远大于 0.05。因此，服药数量与记忆表现之间没有显著关联。

肯德尔等级相关检验的是按数量排序的数据在排序上的相似性。皮尔逊和斯皮尔曼相关以单个观测值作为相关性的基础，而肯德尔相关系数则使用观测值对。它基于观测值对之间的一致和不一致模式来确定关联的强度。对于上述药物问题，结论是相同的。

```
[ ]: r, pval = stats.kendalltau(mydata['NumberMeds'],mydata['TestScore'])
print('r = {:.3f}, pval = {:.10f}, pval/2 = {:.10f}, r-squared = {:.3f}'.
      format(r, pval, pval/2, r**2))
```

```
r = mydata.corr(method='kendall'); r
```

r = -0.099, pval = 0.6481060155, pval/2 = 0.3240530077, r-squared = 0.010

| | NumberMeds | TestScore |
|---|---|---|
| NumberMeds | 1.000000 | -0.099381 |
| TestScore | -0.099381 | 1.000000 |

## 8.1.2 偏相关

偏相关是在控制第三个（或更多）变量的情况下，两个变量之间的相关性。考虑一个包含收入（Income）、工作表现分数（Performance）以及工作年限（Experience）的示例数据集。从下面的相关矩阵图中可以看出，在未控制任何变量的情况下计算出的所有三个变量之间的相关性都非常强。

```
mydata = pd.DataFrame({'Experience':[1,1,2,2,4,4,7,7,10,10,12,12,12,20],
                       'Income':[50,51,55,53,61,62,70,74,89,90,91,90,90,98],
                       'Performance':
                       [16,19,21,24,20,21,25,24,28,30,31,32,28,35]})
r = mydata.corr(method='pearson'); r
```

| | Experience | Income | Performance |
|---|---|---|---|
| Experience | 1.000000 | 0.949088 | 0.933057 |
| Income | 0.949088 | 1.000000 | 0.931230 |
| Performance | 0.933057 | 0.931230 | 1.000000 |

```
sns.heatmap(r,linewidth=1,annot=True,annot_kws={'size':8})
```

![](img/aa8582c786706f354ba20892f12a1da1_256_0.png)

## 相关性

```
pip install pingouin --quiet pygam   # 注意：这是一个需要专门安装的外部包
```

```
from pingouin import partial_corr
partial_corr(data=mydata, x='Income', y='Performance', covar='Experience')
```

```
n  r  CI95%  p-val
pearson 14 0.403083 [-0.19, 0.78] 0.172036
```

在上面的输出中，工作年限（Experience）已被作为协变量控制（剔除）。收入（Income）与表现分数（Performance）之间的相关性已显著降低至原始值的一半以下，且 p 值 > 0.05，因此不再具有统计学意义。它剔除了收入与表现分数之间由工作年限引起的那部分相关性，剩下的相关性已不多。

```
partial_corr(data=mydata, x='Income', y='Experience', covar='Performance')
```

```
n  r  CI95%  p-val
pearson 14 0.611744 [0.09, 0.87] 0.026291
```

上述相关性已降至中等的 0.61，但仍然显著。

```
partial_corr(data=mydata, x='Performance', y='Experience', covar='Income')
```

```
n  r  CI95%  p-val
pearson 14 0.428899 [-0.16, 0.79] 0.143632
```

上述相关性不再显著。

```
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/PartialCorrDiagram.JPG'
page = requests.get(url); Image.open(BytesIO(page.content))
```

我们可以用上图所示的重叠圆圈来说明这个想法，每个圆圈代表我们的三个变量之一。这在数学上并不精确；圆圈被夸大了以便理解这个概念。收入与绩效之间的共享方差由区域 a 和 b 表示。经验与收入和绩效都相关（共享方差），分别对应区域 c、b 和 d。另一方面，区域 a 显示了收入和绩效的独特方差。区域 b 代表了收入和绩效之间关系中由经验导致的部分。如果我们移除经验的影响（区域 b），收入和绩效之间的相关性会显著降低（仅剩区域 a）。

偏相关的一个医学例子可能是症状与生活质量之间的关系，其中抑郁被剔除（协变）。如果剔除抑郁后，症状与生活质量之间的相关性显著降低，则可以得出结论：症状与生活质量之间的部分关系是由抑郁引起的。

## 8.2 最小二乘回归直线

鉴于 WT 和 WAIST 之间存在强相关性，观测值遵循线性模型。最佳直线的方程是什么？我们将其表示为：

## 最小二乘回归直线

$$\hat{y} = E(Y|X = x) = b_0 + b_1x \quad (8.4)$$

为了找到最佳直线，对于每个数据点 $i = 1...n$，定义一个**残差**，它是数据点的实际 y 值 $y_i$ 与其由直线预测的值 $\hat{y}_i$ 之间的垂直距离：

$$e_i = y_i - \hat{y}_y = y_i - (b_0 + b_1 \cdot x_i) \quad (8.5)$$

下图左侧显示了带有最佳回归直线的数据，右侧显示了残差，分别使用 `sns.regplot()` 和 `sns.residplot()` 绘制。

```python
import pandas as pd; import numpy as np; import seaborn as sns
import matplotlib.pyplot as plt

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
mydata = pd.read_csv(url)  # save as mydata file
fig, axs = plt.subplots(ncols=2); fig.set_figheight(3); fig.set_figwidth(8)
sns.regplot(data=mydata,x="WAIST", y="WT",ax=axs[0]);
sns.residplot(data=mydata,x="WAIST", y="WT",color='green',ax=axs[1])
```

```
[ ]: <Axes: xlabel='WAIST', ylabel='WT'>
```

残差似乎在 $y = 0$ 周围随机地为正和为负，因此这条直线很好地拟合了数据。正负残差在求和时会相互抵消。相反，我们最小化残差平方和：$e_1^2 + e_2^2 + ... + e_n^2$（**最小二乘回归直线**）。这个想法类似于使用与均值的偏差平方和来定义标准差 $s = \sqrt{\frac{\sum(x_i-\bar{x})^2}{n-1}}$。最小化是通过多元微积分完成的。斜率是：

$$b_1 = \frac{s_y \cdot r}{s_x} \quad (8.6)$$

其中 $r$ 是相关系数，$s_x$ 和 $s_y$ 是标准差。标准差的比例性和正定性意味着直线斜率的符号与相关系数 $r$ 的符号相同。此外，可以证明均值点 $(\bar{x}, \bar{y})$ 总是在回归直线上。因此，回归直线的点斜式方程为：

$$y - \bar{y} = b_1(x - \bar{x})$$
$$y = \bar{y} - b_1\bar{x} + b_1x$$

因此，y 截距为

$$b_0 = \bar{y} - b_1\bar{x} \quad (8.7)$$

让我们用这些公式来说明：

```python
x = mydata['WAIST']; y = mydata['WT'];
xbar = np.mean(x); sx = np.std(x,ddof=1);
ybar = np.mean(y); sy = np.std(y,ddof=1);
r, pval = pearsonr(x,y); b1 = sy*r/sx; b0 = ybar-b1*xbar;
print('y-intercept b0 = {:.4f} and slope b1 = {:.4f}'.format(b0,b1))
```

```
y-intercept b0 = -44.0759 and slope b1 = 2.3731
```

根据上面的代码，y 截距是 $b_0 = -44.08$，斜率是 $m = b_1 = 2.37$。因此，

$$\hat{y} = b_0 + b_1x = -44.08 + 2.37 \cdot x$$

或者用原始变量表示

$$\widehat{WT} = -44.08 + 2.37 \cdot WAIST$$

斜率是上升量除以水平变化量；因此，这里 WAIST 每增加 1 cm，预计 WT **平均**增加 2.37 磅。请注意，对于线性模型，**解释（自）变量 WAIST** 解释 **响应（因）变量 WT** 很重要，而对于相关性则无关紧要。

让我们为一个给定的男性计算残差，其 WAIST 尺寸为 95 cm，体重为 181 磅 -（数据点 (95, 181)）。

$$\hat{y} = -44.08 + 2.37 \cdot 95 \approx 181.37$$

因此，残差是

$$e = y - \hat{y} = 181 - 181.37 = -0.37 < 0$$

现在，对于另一个 WAIST 尺寸为 75 cm，体重为 170 磅的男性，残差为正：

$$\hat{y} = -44.08 + 2.37 \cdot 75 \approx 133.90$$
$$e = y - \hat{y} = 170 - 133.90 = 36.1 > 0$$

通常，如果预测值低于实际数据点（*低估*），则 $e = y - \hat{y} > 0$ - 正残差。另一方面，如果预测值高于实际数据点（*高估*），则 $e = y - \hat{y} < 0$ - 负残差。

### 8.2.1 最小二乘模型的假设

1.  **线性。** 散点图必须具有线性趋势，相应的残差图应该是随机的（没有规律模式）。下面的模拟显示了数据中的这种线性趋势以及相应的随机残差图，没有任何模式（下图左侧），以及数据和残差中的非线性模式（下图右侧）。

```python
n1 = 100; a = 10; b= 0.5; sig = 0.3;
x = np.random.uniform(low=-2, high=2, size=n1)
y = a + b*x + np.random.normal(loc=0.0, scale=sig, size=n1)
df = pd.DataFrame({'x':x,'y':y})
fig, axs = plt.subplots(2, 2,figsize=(7,5))
sns.regplot(data=df,x='x',y='y',ax=axs[0,0]);
sns.residplot(data=df,x='x',y='y',color='green',ax=axs[1,0])
y = a + b*x -x**2 + np.random.normal(loc=0.0, scale=sig, size=n1)
df = pd.DataFrame({'x':x,'y':y})
sns.regplot(data=df,x='x',y='y',ax=axs[0,1]);
sns.residplot(data=df,x='x',y='y',color='green',ax=axs[1,1])
```

```
[ ]: <Axes: xlabel='x', ylabel='y'>
```

2.  **残差正态性。** 残差必须近似正态分布。通常，是那些非常有影响力的异常值未能满足此条件，并且可能完全使线性模型失效。我们稍后将更详细地讨论杠杆值的分类和此类异常值的影响。下图显示了具有显著异常值的数据，这些异常值破坏了回归直线的正确线性趋势，并在下面的残差直方图中显示为极端的右偏异常值。

```python
x2 = np.append(x, [2.1,2.2])
y2 = a + b*x2 + np.random.normal(loc=0.0, scale=sig, size=n1+2);
y2[n1]=20; y2[n1+1]=20.2;
df = pd.DataFrame({'x':x2,'y':y2})
fig, axs = plt.subplots(nrows=2); fig.set_figheight(7);
fig.set_figwidth(7)
sns.regplot(data=df,x='x',y='y',ax=axs[0]);

import statsmodels.api as sm
from statsmodels.formula.api import ols
# fit simple linear regression model
linear_model = ols('y ~ x', data=df).fit()
sns.histplot(linear_model.resid,ax=axs[1])
```

```
[ ]: <Axes: ylabel='Count'>
```

3.  **方差齐性。** 观测值关于最小二乘直线的变异性应大致保持相同。下图显示了变异性增加（**漏斗模式**）的数据。

```python
n1 = 100; a = 1; b= 0.5; sig = 1
x2 = np.random.uniform(low=0, high=2, size=n1)
y2 = a+ b*x2 + np.random.choice([-1,0,1], size=n1, replace=True)*b*x2 + np.random.normal(loc=0.0, scale=0.1, size=n1)
df = pd.DataFrame({'x':x2,'y':y2})
fig, axs = plt.subplots(nrows=2); fig.set_figheight(7);
fig.set_figwidth(7)
sns.regplot(data=df,x='x',y='y',ax=axs[0]);
sns.residplot(data=df,x='x',y='y',color='green',ax=axs[1])
```

```
[ ]: <Axes: xlabel='x', ylabel='y'>
```

4.  **观测独立性。** 观测值必须是独立的——一个不影响另一个。最小二乘直线模型无法解释时间序列数据（时间上的连续观测，例如几年的汽油价格或随时间变化的股票价格）。对于此类数据，有专门的时间序列分析技术。下图显示了具有振荡时间依赖性的数据（在线性趋势之上的季节性变化）。此外，可以使用 Durbin-Watson 检验来检查自相关。它报告一个检验统计量，范围从 0 到 4，其中值为 2 表示没有自相关。(0,2) 范围对应于正自相关（在时间序列数据中常见），而 (2,4) 范围表示负自相关（在时间序列数据中较少见）。

```python
n1 = 100; a = 1; b= 0.5; sig = 1
x2 = np.random.uniform(low=0, high=2, size=n1)
y2 = a+ b*x2 + b/3*np.sin(7*x2)+
    np.random.normal(loc=0.0, scale=0.07, size=n1)
df = pd.DataFrame({'x':x2,'y':y2})
fig, axs = plt.subplots(nrows=2);
fig.set_figheight(7); fig.set_figwidth(7)
sns.regplot(data=df,x='x',y='y',ax=axs[0]);
sns.residplot(data=df,x='x',y='y',color='green',ax=axs[1])
```

[ ]: <Axes: xlabel='x', ylabel='y'>

![](img/aa8582c786706f354ba20892f12a1da1_264_0.png)

## 8.2.2 回归系数的统计分析

假设数据集满足上述所有线性回归的假设，我们可以通过多种方式分析线性模型的拟合优度：

# 最小二乘回归线

相关性、斜率、方差分析等。相关性分析已在上一节完成。

斜率假设检验：
$H0: \beta_1 = 0$ - 零斜率，无线性关系
$H1: \beta_1 \neq 0$ - 非零斜率，存在线性关系
斜率的标准误差为：

$$SE(b_1) = \sqrt{\frac{1}{n-2} \frac{\sum_{i=1}^n (y_i - \hat{y}_i)^2}{\sum_{i=1}^n (x_i - \bar{x})^2}}$$

WT 与 WAIST 的回归摘要见下表，图中显示了带有最佳拟合线的散点图。

```python
# import packages and libraries
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns
import statsmodels.api as sm; from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
mydata = pd.read_csv(url) # save as mydata file
# mydata.head(10)
fig, ax = plt.subplots(); fig.set_size_inches(7.5, 5.5)
sns.regplot(data=mydata, x="WAIST", y="WT")

# fit simple linear regression model
linear_model = ols('WT ~ WAIST', data=mydata).fit()
print(linear_model.summary())
```

OLS 回归结果
==============================================================================
因变量:                        WT   R-squared:                       0.790
模型:                            OLS   Adj. R-squared:                  0.785
方法:                 最小二乘法   F-statistic:                     143.1
日期:                2024年4月19日, 星期五   Prob (F-statistic):           1.87e-14
时间:                        18:20:36   Log-Likelihood:                -155.84
观测数:                  40   AIC:                             315.7
残差自由度:                      38   BIC:                             319.1
模型自由度:                           1                                         
协方差类型:            nonrobust                                         
==============================================================================
                 系数    标准误          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
截距    -44.0759     18.211     -2.420      0.020     -80.941      -7.210
WAIST          2.3731      0.198     11.963      0.000       1.972       2.775
==============================================================================
Omnibus:                        0.865   Durbin-Watson:                   2.231
Prob(Omnibus):                  0.649   Jarque-Bera (JB):                0.930
偏度:                           0.263   Prob(JB):                        0.628
峰度:                       2.469   Cond. No.                         866.
==============================================================================

注:
[1] 标准误假设误差的协方差矩阵被正确指定。

[1] 标准误假设误差的协方差矩阵被正确指定。

![](img/aa8582c786706f354ba20892f12a1da1_266_0.png)

```python
!pip install --quiet lmdiag   #
```

```python
plt.figure(figsize=(7.5,5.5))
import lmdiag
lmdiag.plot(linear_model);
```

最小二乘回归线

257

![](img/aa8582c786706f354ba20892f12a1da1_267_0.png)

![](img/aa8582c786706f354ba20892f12a1da1_267_1.png)

![](img/aa8582c786706f354ba20892f12a1da1_267_2.png)

![](img/aa8582c786706f354ba20892f12a1da1_267_3.png)

上述诊断图提供了极其重要的数据摘要。左上角是残差与拟合值图。此图检查残差是否具有非线性模式。如果你发现残差均匀地分布在一条水平线周围，没有明显的模式（如此例所示），这表明我们没有非线性关系。右上角图显示了标准化残差与标准正态分布分位数的分位数-分位数（QQ）图。如果残差近似遵循一条直线（如此例所示），则残差的正态性假设成立。左下角图是尺度-位置图。它检查残差是否在预测变量的范围内均匀分布——即等方差（同方差性）假设。左上角图也显示了这一点，但此图更清晰地显示了可能的漏斗模式。此例显示了点均匀（随机）分布的直线，因此同方差性成立。右下角图显示了残差与杠杆值图。我们将在下一节更详细地讨论它。

表格的“系数”部分给出了y轴截距、斜率和相应的统计分析。对于斜率：

$$t = \frac{(点估计) - (零假设值)}{SE} = \frac{(b_1 - 0)}{SE(b_1)} \approx \frac{2.37}{0.2} \approx 11.96 \quad (8.9)$$

斜率的t分布，自由度为 $df = n - 2 = 40 - 2 = 38$，产生了极低的 **p值** $= 1.87 \cdot 10^{-14} < 0.05$，因此可以拒绝零斜率假设 $\beta_1 = 0$（显著的线性模型）。还要注意，t检验和p值与相关性假设的完全相同。这不是偶然的，因为在简单的一元回归中 $b_1 = \frac{s_{xy}}{s_x}$，即斜率与相关系数成正比。此外，斜率标准误差可用于定义置信区间：

$(点估计) \pm t_{df} \cdot SE = b_1 \pm t_{n-2} \cdot SE(b_1) =$

$2.37 \pm 2.024 \cdot 0.2 = (1.97, 2.77)$

此置信区间不包含0，这再次证明斜率不为0，线性模型是有效的。

代码输出还显示了对y轴截距 $H0: \beta_0 = 0$ 的类似统计分析，这很少使用（除非我们寻找直接比例关系）。它是输入为零时线性模型的输出，但 $x = 0$ 通常不切实际。例如，在我们的 WT 与 WAIST 示例中，WAIST = 0 不切实际，且得到的 $b_0 = -44.08$ 对应于负体重，这也没有意义。我们将在未来的章节中看到一些其他示例，其中 $b_0$ 具有实际意义。

## 8.2.3 杠杆值与影响

通常，回归中的异常值是远离回归线的观测点。然而，必须研究此类异常值的杠杆值和影响。

1. **杠杆值。** 水平方向上远离数据云中心（均值）的点对直线的拉力更大——即高杠杆点，因此杠杆值衡量了预测变量的极端程度。高杠杆点是指其x值极端到*可能*显著改变拟合模型中斜率或趋势的观测点。异常值可能具有高或低杠杆值。
杠杆值的公式为

$$h_i = \frac{1}{n} + \frac{(x_i - \bar{x})^2}{s_x^2}$$

其中 $n$ 是 $(x, y)$ 对的样本量，$x_i$ 是特定点的x坐标，$\bar{x}$ 是所有x值的均值，$s_x^2$ 是x值的方差。
通常 $1/n \le h_i \le 1$。如果模型中有 $p$ 个自变量，杠杆值的平均值为 $(p + 1)/n$（对于简单回归 $p = 1$，因此是 $2/n$）。一个经验法则（Steven's）是，大于此平均值3倍的值被认为是大的。

2. **影响。** 具有高杠杆值且显著影响回归线的观测点是有影响的。影响的标准度量是库克距离距离，用于估计从模型中删除第 $i$ 个观测值的影响大小。库克距离是在具有 $p$ 个解释变量（预测变量）的多元回归的更一般背景下定义的，在我们的情况下 $p = 1$。

令：
$\hat{y}_j$ = 使用所有 $n$ 个观测值拟合的模型中，观测值 $j$ 的预测平均响应。
$\hat{y}_j^{(-i)}$ = 不使用第 $i$ 个观测值拟合的相同响应。
$s_e$ = 残差标准误差。则库克距离为：

$$D_i = \frac{\sum_{j=1}^n (\hat{y}_j - \hat{y}_j^{(-i)})^2}{(p+1)s_e^2} \quad (8.10)$$

残差与杠杆诊断图（其中库克距离显示为水平为 0.5、1 等的虚线等高线）说明了杠杆与影响之间的相互作用。下图显示了在原始数据中添加一个点（大正方形）对散点图和残差与杠杆图的影响。高度有影响的点会穿过库克距离等高线，如下方右图所示。

## 相关与回归

![](img/aa8582c786706f354ba20892f12a1da1_270_0.png)

![](img/aa8582c786706f354ba20892f12a1da1_270_1.png)

![](img/aa8582c786706f354ba20892f12a1da1_270_2.png)

在上图的顶部图中，附加点的杠杆较低，因为其预测值接近 $\bar{x}$。它的加入仅略微改变了原始直线的 y 截距，而没有改变斜率，因此其影响非常低，如右上图所示，没有点穿过库克距离 0.5 的等高线。在中间图中，附加点远离原始观测值的均值，因此具有高杠杆。然而，它与不包含该点拟合的回归线模型非常吻合。它的加入对回归线的改变非常小，因此影响仍然很低，所以它没有穿过库克距离 0.5 的等高线。最后，在底部图中，附加点远离原始观测值，具有高杠杆。然而，这次它的加入通过顺时针旋转显著改变了回归线，因此它具有非常高的影响，并且穿过了库克距离 0.5 和 1 的等高线。

## 8.2.4 回归方差分析

接下来，我们介绍回归的方差分析（ANOVA）。它在比较多个均值的背景下研究得更为详细，但它也可以阐明回归线的拟合优度。假设有一组观测值（未在下图中显示）产生了回归线 $\hat{y} = 9 + 1.5x$。为了保持图形清晰，我们只关注一个数据点 (2, 15)。此外，响应变量的总体均值为 $\bar{y} = 10$。

```python
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(6,3))
ax.axline((0, 9), slope=1.5, color='blue', label='regression line')
ax.set_xlim(0, 3); ax.set_ylim(8, 16)
ax.axline((0, 10), slope=0, color='black', label='mean line')
ax.plot(2, 15, 'bo', label='data point')
plt.plot([2,2], [10,12], 'blue', linestyle='--', label='explained deviation')
plt.plot([2,2], [12,15], 'red', linestyle='--', label='residual')
ax.legend()
```

![](img/aa8582c786706f354ba20892f12a1da1_272_0.png)

数据点 (2, 15) 相对于总体响应均值的总垂直偏差为 $y_i - \bar{y} = 15 - 10 = 5$。它可以分解为两个偏差之和：

（总偏差）=（可解释偏差）+（不可解释偏差（残差））

$$y_i - \bar{y} = (\hat{y}_i - \bar{y}) + (y_i - \hat{y}_i)$$
$$5 = 2 + 3$$

与往常一样，偏差有正有负，在求和时会相互抵消，因此考虑偏差的平方。总平方和可以分解为：

$SST(总) = SSR(可解释\ 或\ 回归) + SSE(残差\ 或\ 误差)$

$$\sum_{i=1}^{n} (y_i - \bar{y})^2 = \sum_{i=1}^{n} (\hat{y}_i - \bar{y})^2 + \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

方差分析的结果最好用下表表示，该表显示了自由度、平方和、平均平方偏差（平方和除以相应的自由度）、平均偏差的 F 比率以及相应的 p 值。

```python
sm.stats.anova_lm(linear_model)
```

|           | df      | sum_sq      | mean_sq          | F    | PR(>F) |
|-----------|---------|-------------|------------------|------|--------|
| WAIST     | 1.0     | 21360.114243| 21360.114243     | 143.115189 | 1.871685e-14 |
| Residual  | 38.0    | 5671.545757 | 149.251204       | NaN  | NaN    |

对于只有一个解释变量的**简单回归**，F 检验（$F = t^2$ 即 $143.12 \approx 11.96^2$）和 p 值与斜率假设 t 检验相同。因此，这再次证实了线性模型的有效性。对于多元回归则不然，其中 F 检验提供整体显著性，而每个变量都有自己的 t 检验。此外，方差分析中的平均残差平方和 $MME = \frac{1}{df} \sum_{i=1}^n (y_i - \hat{y}_i)^2$ 可用于计算

$$残差\ 标准\ 误差 = \sqrt{MME} = \sqrt{\frac{1}{df} \sum_{i=1}^n (y_i - \hat{y}_i)^2} \quad (8.11)$$

对于 WT 与 WAIST，残差标准误差为 $\sqrt{149.30} = 12.22$。

在介绍相关性时，定义了**决定系数 $r^2$**，它衡量了线性模型解释的响应变量变异的比例。更准确地说：

$$r^2 = \frac{SSR}{SST} = \frac{21360.1}{21360.1 + 5671} = 0.79019 \quad (8.12)$$

这是方差分析中可解释变异与总变异的比率。它正是我们之前得到的 $r^2$。

## 8.2.5 线性模型预测

如果线性模型适合数据，它可以用于预测给定解释变量的响应。然而，它只是一个点估计，而需要一个置信区间。实际上，预测有两种不同类型的置信区间。

**单个响应值的置信区间。**

首先，假设我们考虑一个特定的男性（John），其腰围（WAIST）为 81 厘米。对于我们的 WT 与 WAIST 模型，通过将 81 代入回归线方程，可以简单地找到最小二乘线预测的 WT：

$$y^* = b_0 + b_1 \cdot x^* = -44.08 + 2.37 \cdot 81 = 148.14$$

回归模型基于一个特定的 $n = 40$ 名男性的样本，对于不同的样本会有所不同。样本变异可以通过置信区间来量化。

$$(点\ 估计) \pm t_{df} \cdot SE = y^* \pm t_{df} \cdot SE \quad (8.13)$$

标准误差公式为

$$SE = \sqrt{s_e^2 + \frac{s_e^2}{n} + SE(b_1)^2(x^* - \bar{x})^2} \quad (8.14)$$

其中 $s_e$ 是残差标准误差，$SE(b_1)$ 是斜率标准误差。$s_e^2$ 项考虑了所有残差之间的变异，而 $\frac{s_e^2}{n}$ 考虑了 $y^*$ 的特定残差的变异。任何线性回归模型都锚定在均值点 $(\bar{x}, \bar{y})$。随着给定的 $x^*$ 远离均值 $\bar{x}$，项 $SE(b_1)^2(x^* - \bar{x})^2$ 变大，标准误差增加，产生更宽的置信区间。对于我们的例子：

```python
xs = 81; b = linear_model.params; ys = b[0] + b[1]*xs;
se = np.sqrt(linear_model.scale); SE1 = linear_model.bse['WAIST'];
n = mydata.shape[0]; xbar = np.mean(mydata['WAIST']);
print('xs = {:.3f}, ys = {:.3f}, se = {:.3f}, SE1 = {:.3f}, \n    n = {:d}, xbar = {:.3f}'.format(xs,ys,se,SE1,n,xbar))
SEobs = np.sqrt(se**2 + se**2/n + SE1**2*(xs-xbar)**2);
from scipy.stats import t; tf = t.ppf(0.975,df=n-2);
print('SEobs = {:.3f}, tf = {:.3f}'.format(SEobs, tf))
CIobsL = ys-tf*SEobs; CIobsR = ys+tf*SEobs;
print('Confidence interval for the observation:')
print('(CIobsL, CIobsR) = ({:.3f},{:.3f})'.format(CIobsL,CIobsR))
```

xs = 81.000, ys = 148.143, se = 12.217, SE1 = 0.198, n = 40, xbar = 91.285
SEobs = 12.536, tf = 2.024
Confidence interval for the observation:
(CIobsL, CIobsR) = (122.766,173.520)

$$SE = \sqrt{12.22^2 + \frac{12.22^2}{40} + 0.198^2(81 - 91.28)^2} = 12.54$$

$$CI = 148.14 \pm 2.024 \cdot 12.54 = (122.77, 173.52)$$

**平均响应值的置信区间。**

均值比单个测量值更可预测（基于中心极限定理），因此在预测腰围为 81 厘米男性的*平均* WT 时，我们可以预期一个更小的标准误差 SE：

$$SE = \sqrt{\frac{s_e^2}{n} + SE(b_1)^2(x^* - \bar{x})^2} \quad (8.15)$$

它与单个预测的公式几乎相同，只是它没有考虑所有残差之间变异的 $s_e^2$ 项。

```python
SEmean = np.sqrt(se**2/n + SE1**2*(xs-xbar)**2);
print('SEmean = {:.3f}, tf = {:.3f}'.format(SEmean, tf))
CImeanL = ys-tf*SEmean; CImeanR = ys+tf*SEmean;
print('Confidence interval for the mean (regression line):')
print('(CImeanL, CImeanR) = ({:.3f},{:.3f})'.format(CImeanL,CImeanR))
```

SEmean = 2.810, tf = 2.024
Confidence interval for the mean (regression line):
(CImeanL, CImeanR) = (142.455,153.831)

单个预测置信区间和平均预测置信区间实际上都是通过单个命令计算的：

## 最小二乘回归直线

```python
predictions = linear_model.get_prediction(pd.DataFrame({'WAIST': [xs]}))
predictions.summary_frame(alpha=0.05)
```

```
mean  mean_se  mean_ci_lower  mean_ci_upper  obs_ci_lower  obs_ci_upper
0  148.142956  2.809571      142.455278      153.830635     122.765668     173.520245
```

实际上，我们可以一次性计算多个值的预测区间，如下方代码所示：

```python
xs = np.linspace(80, 95, num=16)
predictions = linear_model.get_prediction(pd.DataFrame({'WAIST': xs}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df.insert(loc=0, column='xs', value=xs); df
```

```
xs      mean  mean_se  mean_ci_lower  mean_ci_upper  obs_ci_lower  obs_ci_upper
0   80.0  145.769885  2.956763      139.784230      151.755539     120.324156     171.215614
1   81.0  148.142956  2.809571      142.455278      153.830635     122.765668     173.520245
2   82.0  150.516028  2.669012      145.112896      155.919160     125.200995     175.831061
3   83.0  152.889100  2.536190      147.754852      158.023348     127.630091     178.148110
4   84.0  155.262172  2.412383      150.378558      160.145786     130.052913     180.471431
5   85.0  157.635244  2.299048      152.981064      162.289423     132.469425     182.801063
6   86.0  160.008316  2.197806      155.559090      164.457541     134.879593     185.137038
7   87.0  162.381387  2.110398      158.109110      166.653665     137.283391     187.479384
8   88.0  164.754459  2.038604      160.627521      168.881397     139.680794     189.828124
9   89.0  167.127531  1.984120      163.110890      171.144171     142.071784     192.183278
10  90.0  169.500603  1.948398      165.556277      173.444928     144.456347     194.544859
11  91.0  171.873675  1.932479      167.961575      175.785774     146.834473     196.912876
12  92.0  174.246746  1.936852      170.325794      178.167699     149.206161     199.287332
13  93.0  176.619818  1.961381      172.649210      180.590426     151.571409     201.668227
14  94.0  178.992890  2.005326      174.933320      183.052460     153.930225     204.055555
15  95.0  181.365962  2.067449      177.180629      185.551294     156.282619     206.449304
```

下图显示了回归直线周围均值预测的95%置信区间和个体预测（宽得多）。随着点离均值 $\bar{x}$ 越来越远，置信区间变得越来越宽。

```python
alpha = 0.05
predictions = linear_model.get_prediction(mydata).summary_frame(alpha)
print("Predictions based on the model: \n\n:")
print(predictions.head())

plt.fill_between(mydata['WAIST'], predictions['obs_ci_lower'],
                  predictions['obs_ci_upper'], alpha=.1, label='Prediction interval')
plt.fill_between(mydata['WAIST'], predictions['mean_ci_lower'],
                  predictions['mean_ci_upper'], alpha=.5, label='Confidence interval')
plt.scatter(mydata['WAIST'], mydata['WT'], label='Observed',
            marker='x', color='black')
plt.plot(mydata['WAIST'], predictions['mean'], label='Regression line')
plt.xlabel('WAIST');  plt.ylabel('WT'); plt.legend()
plt.show()
```

基于模型的预测：

:
          mean    mean_se  mean_ci_lower  mean_ci_upper  obs_ci_lower  obs_ci_upper
0  134.379140  3.729878     126.828396     141.929884    108.520470    160.237810
1  135.328369  3.662232     127.914568     142.742170    109.509354    161.147383
2  135.565676  3.645394     128.185962     142.945390    109.756429    161.374923
3  138.650669  3.429421     131.708169     145.593169    112.963019    164.338319
4  141.261048  3.251448     134.678836     147.843260    115.668421    166.853676

![](img/aa8582c786706f354ba20892f12a1da1_277_0.png)

## 8.3 线性模型示例

**示例**
研究以下关于寿命与吸烟的数据的相关性和回归。预测几个典型值。

```python
# import packages and libraries
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/LongevSmoke.csv"
mydata = pd.read_csv(url) # save as mydata file
print(mydata.head(10))
sns.regplot(data=mydata,x='Packs',y='Longevity')

r = pearsonr(mydata['Packs'],mydata['Longevity']);
print("\nPearson corelation: ")
print(r,'\n')

# fit simple linear regression model
linear_model = ols('Longevity ~ Packs', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

```
Packs  Longevity
0      0          80
1      0          70
2      0          75
3      0          77
4      1          72
5      1          70
6      1          69
7      2          68
8      2          65
9      2          70
```

皮尔逊相关性：
PearsonRResult(statistic=-0.8882477180477968, pvalue=4.323033187879979e-06)

OLS 回归结果
==============================================================================
Dep. Variable:              Longevity   R-squared:                       0.789
Model:                            OLS   Adj. R-squared:                  0.774
Method:                 Least Squares   F-statistic:                     52.35
Date:                Fri, 19 Apr 2024   Prob (F-statistic):           4.32e-06
Time:                        19:49:34   Log-Likelihood:                -40.467
No. Observations:                  16   AIC:                             84.93
Df Residuals:                      14   BIC:                             86.48
Df Model:                           1
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     75.3889      1.325     56.915      0.000      72.548      78.230
Packs         -4.0407      0.558     -7.235      0.000      -5.239      -2.843
==============================================================================
Omnibus:                        0.268   Durbin-Watson:                   1.911
Prob(Omnibus):                  0.875   Jarque-Bera (JB):                0.439
Skew:                           0.090   Prob(JB):                        0.803
Kurtosis:                       2.209   Cond. No.                         4.33
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.

p-values::
Intercept    5.735547e-18
Packs        4.323033e-06
dtype: float64

/usr/local/lib/python3.10/dist-packages/scipy/stats/_stats_py.py:1806:
UserWarning: kurtosistest only valid for n>=20 ... continuing anyway, n=16
  warnings.warn("kurtosistest only valid for n>=20 ... continuing "
```

## 线性模型示例

![](img/aa8582c786706f354ba20892f12a1da1_279_0.png)

```python
plt.figure(figsize=(7,5))
import lmdiag
lmdiag.plot(linear_model);
```

![](img/aa8582c786706f354ba20892f12a1da1_279_1.png)

![](img/aa8582c786706f354ba20892f12a1da1_279_2.png)

![](img/aa8582c786706f354ba20892f12a1da1_279_3.png)

![](img/aa8582c786706f354ba20892f12a1da1_279_4.png)

根据诊断图和带有回归直线的数据图（上图），我们得出以下结论。回归的假设：线性趋势（残差无模式）、残差正态性（QQ图）、方差恒定（无漏斗模式）、观测值独立（无时间序列，Durbin-Watson接近2）均得到满足。残差与杠杆图中没有点超过Cook距离等高线。因此，线性模型是适用的。

相关系数 $r = -0.888$ 表明存在强负相关。相关性假设检验：
H0: $\rho = 0$ 无线性相关
H1: $\rho \neq 0$ 存在线性相关。
t检验给出 $t = -7.24$，对应的p值 $= 4.3230332 \cdot 10^{-6} < 0.05$，因此拒绝H0，存在显著的线性相关。$r^2 = 0.789$；因此，该线性模型解释了寿命变异的78.9%（决定系数）。

斜率 $b_1 = -4.04$；因此，平均而言，每天每多吸一包烟，寿命减少4.04年。斜率的假设检验：
H0: $\beta_1 = 0$ 斜率为零，无线性关系
H1: $\beta_1 \neq 0$ 斜率非零，存在线性关系
相同的t检验 $t = -7.24$ 和p值 $= 4.3230332 \cdot 10^{-6} < 0.05$ 导致拒绝H0；因此存在显著的线性关系。
斜率的95%置信区间 $(-5.24, -2.84)$ 不包含0，这再次表明斜率非零。

y截距 $b_0 = 75.39$ 具有实际意义，这与大多数其他问题不同。它是非吸烟者（每天吸烟包数等于0）的预期寿命值。

因此，已经通过多种方式表明，线性模型 $\widehat{y} = 75.39 - 4.04 \cdot x$ 或 $\widehat{Longevity} = 75.39 - 4.04 \cdot Packs$ 适用于这些数据，因此可以用于预测。下面的代码给出了拟合的预测值以及个体预测置信区间和更窄的均值置信区间。

```python
xs = np.linspace(0, 7, num=8)
predictions = linear_model.get_prediction(pd.DataFrame({'Packs': xs}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df.insert(loc=0, column='xs', value=xs); df
```

| | xs | mean | mean_se | mean_ci_lower | mean_ci_upper | obs_ci_lower | obs_ci_upper |
|---|---|---|---|---|---|---|---|
| 0 | 0.0 | 75.388889 | 1.324591 | 72.547924 | 78.229854 | 67.872401 | 82.905377 |
| 1 | 1.0 | 71.348148 | 0.946977 | 69.317084 | 73.379212 | 64.098892 | 78.597404 |
| 2 | 2.0 | 67.307407 | 0.814142 | 65.561247 | 69.053568 | 60.132759 | 74.482055 |
| 3 | 3.0 | 63.266667 | 1.026024 | 61.066064 | 65.467269 | 55.968095 | 70.565239 |
| 4 | 4.0 | 59.225926 | 1.437519 | 56.142755 | 62.309097 | 51.614589 | 66.837263 |
| 5 | 5.0 | 55.185185 | 1.924586 | 51.057358 | 59.313012 | 47.094113 | 63.276257 |
| 6 | 6.0 | 51.144444 | 2.442425 | 45.905963 | 56.382926 | 42.434210 | 59.854678 |

线性模型示例

7  7.0  47.103704  2.975010      40.722941      53.484466  37.662272

obs_ci_upper
0    82.905376
1    78.597405
2    74.482056
3    70.565239
4    66.837262
5    63.276258
6    59.854679
7    56.545135

我们也可以计算一个略超出数据集范围的特定值的残差（合理的外推），以及典型的残差误差（残差标准误差 $s_e$）。

```
[ ]: xs = 5; yexact = 60; b = linear_model.params;  ys = b[0] + b[1]*xs;
print('xs = {:.3f}, ys = {:.3f}, yexact = {:.3f}, residual = {:.3f}'.
      format(xs,ys,yexact,yexact-ys))
se = np.sqrt(linear_model.scale);
print('Residual standard error = se = {:.3f}'.format(se))
```

xs = 5.000, ys = 55.185, yexact = 60.000, residual = 4.815
Residual standard error = se = 3.245

## 示例

考虑 MHEALTH 文件中 WT 与 CHOL 水平的相关性和回归分析。如果线性模型良好，预测几个典型值。

```
[ ]: # import packages and libraries
import numpy as np;  import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
mydata = pd.read_csv(url)   # save as mydata file
sns.regplot(data=mydata,x='CHOL',y='WT')

r = pearsonr(mydata['CHOL'],mydata['WT']);
print("\nPearson correlation:")
print(r,'\n')

# fit simple linear regression model
linear_model = ols('WT ~ CHOL', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

Pearson correlation:
PearsonRResult(statistic=-0.025909074093860555, pvalue=0.8739101443884549)

OLS Regression Results
==============================================================================
Dep. Variable:                    WT   R-squared:                       0.001
Model:                            OLS   Adj. R-squared:                 -0.026
Method:                 Least Squares   F-statistic:                    0.02553
Date:                Fri, 19 Apr 2024   Prob (F-statistic):              0.874
Time:                        19:50:06   Log-Likelihood:                -187.06
No. Observations:                  40   AIC:                             378.1
Df Residuals:                      38   BIC:                             381.5
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept    173.4719      7.146     24.274      0.000     159.005     187.939
CHOL          -0.0023      0.015     -0.160      0.874      -0.032       0.027
==============================================================================
Omnibus:                        0.927   Durbin-Watson:                   0.499
Prob(Omnibus):                  0.629   Jarque-Bera (JB):                0.902
Skew:                           0.332   Prob(JB):                        0.637
Kurtosis:                       2.684   Cond. No.                         830.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.

p-values::
Intercept    9.702267e-25
CHOL         8.739101e-01
dtype: float64
```

![](img/aa8582c786706f354ba20892f12a1da1_282_0.png)

```
[ ]: plt.figure(figsize=(7,5))
import lmdiag
lmdiag.plot(linear_model);
```

![](img/aa8582c786706f354ba20892f12a1da1_283_0.png)

![](img/aa8582c786706f354ba20892f12a1da1_283_1.png)

![](img/aa8582c786706f354ba20892f12a1da1_283_2.png)

![](img/aa8582c786706f354ba20892f12a1da1_283_3.png)

最重要的是，如上图回归线所示，数据中*没有*线性趋势。此外，根据上述诊断图，残差的正态性（QQ图）大致满足。恒定变异性似乎不满足；存在漏斗形模式。独立观测（非时间序列，尽管Durbin-Watson略低于2表明存在一些自相关）似乎满足。残差与杠杆图也未显示极端行为。由于没有线性趋势，没有理由继续；然而，我们继续探究每个检验如何详细失败。

相关系数 $r = -0.026$ 意味着几乎没有相关性。相关性假设检验：
H0: $\rho = 0$ 无线性相关
H1: $\rho \neq 0$ 存在线性相关。
t检验给出 $t = -0.16$，对应的 $pvalue = 0.8739101 > 0.05$，因此不能拒绝H0，不存在显著的线性相关。
决定系数 $r^2 = 0.00067$；因此，WT中只有0.067%的变异可由与CHOL的这种线性关系解释（决定系数）。

斜率的假设检验：
H0: $\beta_1 = 0$ 斜率为零，无线性关系
H1: $\beta_1 \neq 0$ 斜率非零，存在线性关系。
相同的t检验 $t = -0.16$，对应的 $pvalue = 0.8739101 > 0.05$ 再次告诉我们不要拒绝H0；因此不存在显著的线性关系。
此外，ANOVA检验给出 $F = 0.026$，p值相同，再次确认了我们的结论。斜率的95%置信区间为 $(-0.03, 0.03)$，包含0——这又是一个斜率不显著的迹象。
由于此线性模型不合适，*不*应将其用于预测。

## 示例

研究 HELPrct 物质滥用者数据中抑郁评分 cesd 与心理健康评分 mcs 的相关性和回归。预测几个典型值。

```
# import packages and libraries
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url) # save as mydata file
# print(mydata.head(10))
sns.regplot(data=mydata,x='mcs',y='cesd')

r = pearsonr(mydata['mcs'],mydata['cesd']);
print("\nPearson correlation:")
print(r,'\n')

# fit simple linear regression model
linear_model = ols('cesd ~ mcs', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

Pearson correlation:
PearsonRResult(statistic=-0.6819239139610712, pvalue=3.0189415357078893e-63)

```
OLS Regression Results
==============================================================================
Dep. Variable:                   cesd   R-squared:                       0.465
Model:                            OLS   Adj. R-squared:                  0.464
Method:                 Least Squares   F-statistic:                     392.0
Date:                Fri, 19 Apr 2024   Prob (F-statistic):           3.02e-63
Time:                        19:50:29   Log-Likelihood:                -1645.3
No. Observations:                 453   AIC:                             3295.
Df Residuals:                     451   BIC:                             3303.
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
```

## 线性模型示例

| | coef | std err | t | P>|t| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| Intercept | 53.9022 | 1.147 | 46.984 | 0.000 | 51.648 | 56.157 |
| mcs | -0.6647 | 0.034 | -19.800 | 0.000 | -0.731 | -0.599 |

| Omnibus: | 0.768 | Durbin-Watson: | 2.001 |
| Prob(Omnibus): | 0.681 | Jarque-Bera (JB): | 0.847 |
| Skew: | -0.025 | Prob(JB): | 0.655 |
| Kurtosis: | 2.794 | Cond. No. | 91.1 |

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

p-values::
Intercept    7.491255e-176
mcs          3.018942e-63
dtype: float64

![](img/aa8582c786706f354ba20892f12a1da1_285_0.png)

```
[ ]: plt.figure(figsize=(8,6))
import lmdiag
lmdiag.plot(linear_model);
```

## 相关性与回归分析

基于上述诊断图和带有回归线的数据图，可以得出以下结论。回归分析的假设条件：数据呈线性趋势（残差无规律模式）、残差正态性（QQ图）、方差恒定（无漏斗形模式）以及观测值独立（无时间序列）均得到满足。在残差与杠杆图中，没有任何观测点超过库克距离的等高线（甚至不可见）；因此，没有观测值具有过大的影响力。所以，线性模型是适用的。

皮尔逊相关系数 $r = -0.682$ 对应于中等程度的负相关。

相关性假设检验：
H0: $\rho = 0$ - 无线性相关
H1: $\rho \neq 0$ - 存在线性相关
t检验得到 $t = -19.8$，对应的 $p值 \approx 0 < 0.05$；因此，可以拒绝H0，即存在显著的线性相关。
决定系数为 $r^2 = 0.465$；因此，cesd（抑郁评分）46.5%的变异可由其与mcs（心理健康评分）的这种线性关系解释。

斜率 $b_1 = -0.665$，因此，mcs评分每增加1分，抑郁评分cesd平均减少0.665分。斜率的假设检验：
H0: $\beta_1 = 0$ - 斜率为零，无线性关系
H1: $\beta_1 \neq 0$ - 斜率非零，存在线性关系。
相同的t检验 $t = -19.8$ 和 $p值 \approx 0 < 0.05$ 导致拒绝H0，即存在显著的线性关系。

## 线性模型示例

斜率的95%置信区间为 (-0.73, -0.6)，不包含0，这再次表明斜率非零。

在通过多种方式确认线性模型 $\hat{y} = 53.90 - 0.665 \cdot x$ 是合适的之后，让我们用它进行预测：

```python
xs = np.linspace(10, 70, num=7)
predictions = linear_model.get_prediction(pd.DataFrame({'mcs':xs}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df.insert(loc=0, column='xs', value=xs);  df
```

| xs | mean | mean_se | mean_ci_lower | mean_ci_upper | obs_ci_lower | obs_ci_upper |
|---|---|---|---|---|---|---|
| 10.0 | 47.255498 | 0.845510 | 45.593869 | 48.917127 | 29.170530 | 65.340466 |
| 20.0 | 40.608808 | 0.582251 | 39.464547 | 41.753070 | 22.564019 | 58.653597 |
| 30.0 | 33.962118 | 0.434203 | 33.108806 | 34.815430 | 15.933441 | 51.990796 |
| 40.0 | 27.315428 | 0.513260 | 26.306751 | 28.324106 | 9.278730 | 45.352127 |
| 50.0 | 20.668738 | 0.750817 | 19.193204 | 22.144273 | 2.599918 | 38.737559 |
| 60.0 | 14.022048 | 1.043746 | 11.970840 | 16.073257 | -4.102866 | 32.146963 |
| 70.0 | 7.375358 | 1.356640 | 4.709239 | 10.041478 | -10.829401 | 25.580118 |

上述输出显示了更精确的均值预测和更宽的个体预测区间。

我们也可以为数据集之外的一个特定值（合理的外推）计算残差。使用此线性模型的典型残差误差由下面计算的残差标准误差 $s_e$ 给出。

```python
xs = 70; yexact = 12; b = linear_model.params;  ys = b[0] + b[1]*xs;
print('xs = {:.3f}, ys = {:.3f}, yexact = {:.3f}, residual = {:.3f}'.format(xs,ys,yexact,yexact-ys))
se = np.sqrt(linear_model.scale);
print('Residual standard error = se = {:.3f}'.format(se))
```

xs = 70.000, ys = 7.375, yexact = 12.000, residual = 4.625
Residual standard error = se = 9.164

## 示例

研究某只股票收益率与标普500指数收益率的相关性和回归关系。预测几个典型值。

```python
# 导入包和库
import numpy as np;  import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols
```

```python
mydata = pd.DataFrame({'ReturnsABC':[0.11, 0.06, -0.08, 0.12, 0.07, 0.08,
-0.10, 0.09, 0.06, -0.08, 0.04, 0.11,
-0.12, -0.02, 0.03, -0.06, -0.10, -0.01],
'Returns500':[0.20, 0.18, -0.14, 0.18, 0.13, 0.12,
-0.20, 0.14, 0.13, -0.17, 0.04, 0.14,
-0.15, 0.05, 0.04, -0.07, -0.08, -0.02]})
#mydata = pd.read_csv(url) # 保存为mydata文件
print(mydata.head(10))
sns.regplot(data=mydata,x='Returns500',y='ReturnsABC')

r = pearsonr(mydata['ReturnsABC'],mydata['Returns500']);
print("\nPearson correlation:")
print(r,'\n')

# 拟合简单线性回归模型
linear_model = ols('ReturnsABC~Returns500', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

| | ReturnsABC | Returns500 |
|---|---|---|
| 0 | 0.11 | 0.20 |
| 1 | 0.06 | 0.18 |
| 2 | -0.08 | -0.14 |
| 3 | 0.12 | 0.18 |
| 4 | 0.07 | 0.13 |
| 5 | 0.08 | 0.12 |
| 6 | -0.10 | -0.20 |
| 7 | 0.09 | 0.14 |
| 8 | 0.06 | 0.13 |
| 9 | -0.08 | -0.17 |

Pearson correlation:
PearsonRResult(statistic=0.9535123202590954, pvalue=9.475962314785722e-10)

/usr/local/lib/python3.10/dist-packages/scipy/stats/_stats_py.py:1806:
UserWarning: kurtosistest only valid for n>=20 ... continuing anyway, n=18
warnings.warn("kurtosistest only valid for n>=20 ... continuing "

OLS Regression Results
==============================================================================
Dep. Variable: ReturnsABC R-squared: 0.909
Model: OLS Adj. R-squared: 0.904
Method: Least Squares F-statistic: 160.2
Date: Fri, 19 Apr 2024 Prob (F-statistic): 9.48e-10
Time: 19:50:57 Log-Likelihood: 41.390
No. Observations: 18 AIC: -78.78
Df Residuals: 16 BIC: -77.00
Df Model: 1
Covariance Type: nonrobust
==============================================================================
coef std err t P>|t| [0.025 0.975]
Intercept -0.0059 0.006 -0.952 0.355 -0.019 0.007
Returns500 0.5894 0.047 12.656 0.000 0.491 0.688
==============================================================================
Omnibus: 2.225 Durbin-Watson: 1.754
Prob(Omnibus): 0.329 Jarque-Bera (JB): 1.801
Skew: -0.679 Prob(JB): 0.406
Kurtosis: 2.254 Cond. No. 7.68
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

```python
p-values::
Intercept    3.552459e-01
Returns500    9.475962e-10
dtype: float64
```

```python
plt.figure(figsize=(7,5))
import lmdiag
lmdiag.plot(linear_model);
```

基于上述诊断图和带有回归线的数据图，可以得出以下结论。回归分析的假设条件：数据呈线性趋势（残差无规律模式）、残差正态性（QQ图）、方差恒定（无漏斗形模式）、观测值独立（无时间序列）均得到满足。在残差与杠杆图中，没有任何观测点超过库克距离的等高线。因此，我们可以将线性模型应用于此数据。

皮尔逊相关系数 $r = 0.954$ 表明存在强正相关。

相关性假设检验：
H0: $\rho = 0$ - 无线性相关
H1: $\rho \neq 0$ - 存在线性相关。
t检验得到 $t = 12.66$，对应的 $p值 \approx 0 < 0.05$；因此，可以拒绝H0，存在显著的线性相关。
决定系数为 $r^2 = 0.909$，因此，股票ABC收益率90.9%的变异可由其与标普500指数收益率的这种线性关系解释。

斜率 $b_1 = 0.59$，因此，标普500指数收益率每增加1%，股票ABC的收益率平均增加0.59%。
斜率的假设检验：
H0: $\beta_1 = 0$ - 斜率为零，无线性关系
H1: $\beta_1 \neq 0$ - 斜率非零，存在线性关系
t检验结果相同 $t = 12.66$ 和 $p值 \approx 0 < 0.05$，因此可以拒绝H0，

## 线性模型示例

并且存在显著的线性关系。
斜率的95%置信区间（0.49, 0.69）不包含0，这再次表明斜率不为零。

在通过多种方式确认线性模型 $\hat{y} = -0.0059 + 0.5894 \cdot x$ 能很好地拟合数据后，我们用它来进行预测。

```python
xs = np.linspace(-0.3, 0.3, num=7)
predictions = linear_model.get_prediction(pd.DataFrame({'Returns500': xs}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df.insert(loc=0, column='xs', value=xs)
df
```

```
        xs      mean   mean_se  mean_ci_lower  mean_ci_upper  obs_ci_lower  obs_ci_upper
0 -0.3 -0.182752  0.016476      -0.217679      -0.147825     -0.247548     -0.117955
1 -0.2 -0.123807  0.012266      -0.149810      -0.097804     -0.184263     -0.063351
2 -0.1 -0.064862  0.008536      -0.082957      -0.046768     -0.122361     -0.007363
3  0.0 -0.005917  0.006216      -0.019094       0.007259     -0.062063      0.050228
4  0.1  0.053027  0.006913       0.038372       0.067683     -0.003483      0.109538
5  0.2  0.111972  0.010017       0.090738       0.133206      0.053410      0.170535
6  0.3  0.170917  0.014009       0.141219       0.200615      0.108783      0.233051
```

在下面的代码中，我们研究了特定值的残差。同时，典型的残差误差由残差标准误 $s_e$ 给出。

```python
xs = 0.3
yexact = 0.15
b = linear_model.params
ys = b[0] + b[1] * xs
print('xs = {:.3f}, ys = {:.3f}, yexact = {:.3f}, residual = {:.3f}'.format(xs, ys, yexact, yexact - ys))
se = np.sqrt(linear_model.scale)
print('Residual standard error = se = {:.3f}'.format(se))
```

```
xs = 0.300, ys = 0.171, yexact = 0.150, residual = -0.021
Residual standard error = se = 0.026
```

对于本问题中的标准化股票收益率，线性模型的斜率 $b_1 = 0.59$ 给出了**股票的贝塔系数**，它衡量了该股票相对于整个股票市场（通过标普500指数代表）的波动性。因此，这只ABC股票的波动性大约是市场的60%。

## 8.4 线性化模型 - 指数与对数变换

一些非线性关系可以通过适当的变换进行线性化。

### 8.4.1 指数回归

假设两个变量之间的关系最适合用以下形式的指数函数来描述：
$$y = a \cdot e^{bx}$$
其中 a 和 b 是待求的参数。
对两边取 ln()（自然对数）：
$$\ln(y) = \ln(a \cdot e^{bx}) = \ln(a) + \ln(e^{bx}) = \ln(a) + bx$$
因此，$\ln(y)$ 与 $x$ 呈线性关系。

例如，考虑摩尔定律，该定律指出每个芯片上的晶体管数量每18个月翻一番，这导致了一个指数模型。下面的代码使用了1975年至1995年的实际数据，并比较了线性拟合和指数拟合。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import statsmodels.api as sm
from scipy.stats import pearsonr
from statsmodels.formula.api import ols

mydata = pd.DataFrame({
    'year': [1975, 1978, 1982, 1985, 1989, 1993, 1995],
    'x': [0, 3, 7, 10, 14, 18, 20],
    'y': [4500, 29000, 90000, 229000, 1200000, 3100000, 5500000]
})
mydata.head()
```

| year | x | y |
|---|---|---|
| 1975 | 0 | 4500 |
| 1978 | 3 | 29000 |
| 1982 | 7 | 90000 |
| 1985 | 10 | 229000 |
| 1989 | 14 | 1200000 |

```python
sns.regplot(data=mydata, x='x', y='y')

r = pearsonr(mydata['x'], mydata['y'])
print("Pearson correlation : ")
print(r)

# fit simple linear regression model
linear_model = ols('y ~ x', data=mydata).fit()
```

```python
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n', linear_model.pvalues, '\n')
```

```
Pearson correlation :
PearsonRResult(statistic=0.8562985042360467, pvalue=0.01389401025685245)

OLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared:                       0.733
Model:                            OLS   Adj. R-squared:                  0.680
Method:                 Least Squares   F-statistic:                     13.74
Date:                Fri, 19 Apr 2024   Prob (F-statistic):              0.0139
Time:                        20:24:39   Log-Likelihood:                -106.69
No. Observations:                   7   AIC:                             217.4
Df Residuals:                       5   BIC:                             217.3
Df Model:                           1
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept   -1.024e+06   8.05e+05     -1.272      0.259   -3.09e+06    1.05e+06
x            2.406e+05   6.49e+04      3.707      0.014    7.38e+04    4.07e+05
==============================================================================
Omnibus:                          nan   Durbin-Watson:                   0.872
Prob(Omnibus):                    nan   Jarque-Bera (JB):                0.583
Skew:                           0.409   Prob(JB):                        0.747
Kurtosis:                       1.846   Cond. No.                         22.3
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

p-values::
Intercept    0.259373
x            0.013894
dtype: float64
```

如上图所示，线性拟合显然非常差；尽管如此，它在统计上是显著的，斜率的p值低于0.05。因此，必须始终检查散点图。

现在，考虑使用 ln(y) 进行指数拟合。

```python
mydata['logy'] = np.log(mydata['y'])  # adding logy variable to data frame
sns.regplot(data=mydata, x='x', y='logy')

r = pearsonr(mydata['x'], mydata['logy'])
print("Pearson correlation = ", r)

# fit simple linear regression model
linear_model = ols('logy ~ x', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n', linear_model.pvalues, '\n')
```

```
Pearson correlation = PearsonRResult(statistic=0.9933910639496113, pvalue=6.795843315161991e-06)

OLS Regression Results
==============================================================================
Dep. Variable:                   logy   R-squared:                       0.987
Model:                            OLS   Adj. R-squared:                  0.984
Method:                 Least Squares   F-statistic:                     374.5
Date:                Fri, 19 Apr 2024   Prob (F-statistic):           6.80e-06
Time:                        20:24:43   Log-Likelihood:                -0.89576
No. Observations:                   7   AIC:                             5.792
Df Residuals:                       5   BIC:                             5.683
Df Model:                           1
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      8.8884      0.220     40.434      0.000       8.323       9.453
x              0.3428      0.018     19.353      0.000       0.297       0.388
==============================================================================
Omnibus:                          nan   Durbin-Watson:                   1.955
Prob(Omnibus):                    nan   Jarque-Bera (JB):                0.394
Skew:                          -0.298   Prob(JB):                        0.821
Kurtosis:                       2.003   Cond. No.                         22.3
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

p-values::
Intercept    1.744644e-07
x            6.795843e-06
dtype: float64
```

如上图所示，在 ln(y) 与 x 的坐标系中，指数拟合效果非常好。

一旦线性模型拟合完成，我们就可以用原始坐标来表示该模型，并在常规的x-y坐标系中得到一个指数拟合图，如下图所示：

```python
a = np.exp(linear_model.params.values[[0]]);
b = linear_model.params.values[[1]];
# 拟合函数
def f(x, a, b):
    return a*np.exp(b*x)

plt.plot(mydata['x'], mydata['y'], 'o', label='data')
xv = np.linspace(start=0, stop=20, num=100)
plt.plot(xv, f(xv, a, b), '-', label='Fit')
plt.legend()
```

倍增时间 $h$ 可以通过以下等式求得：

$$e^{bh} = 2 \implies bh = \ln(2) \implies h = \frac{\ln(2)}{b}$$

因此，倍增时间由下式给出：

```python
doubling_time = np.log(2)/b;
print(doubling_time)
```

[2.02195535]

它仅比摩尔最初预测的18个月稍高一点。

## 8.4.2 对数回归

另一种能很好线性化的常见非线性模型是幂模型：

$y = a \cdot x^b$ (8.18)

对此方程两边取自然对数，得到：

$\ln(y) = \ln(a \cdot x^b) = \ln(a) + \ln(x^b) = \ln(a) + b\ln(x)$ (8.19)

因此，$\ln(y)$ 是 $\ln(x)$ 的线性函数。

例如，下表显示了行星到太阳的平均距离（$x$，以天文单位计，地球距离为1）和公转周期（$y$，以地球年计）。下面的代码将幂模型拟合到数据，并与线性模型进行比较。

```python
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

mydata = pd.DataFrame({'Planet':
    ['Mercury','Venus','Earth','Mars','Jupiter','Saturn'],
    'x':[0.39, 0.72, 1.00, 1.52, 5.20, 9.54],
    'y':[0.24, 0.62, 1.00, 1.89, 11.86, 29.46]})
mydata
```

| 行星 | x | y |
|---|---|---|
| 水星 | 0.39 | 0.24 |
| 金星 | 0.72 | 0.62 |
| 地球 | 1.00 | 1.00 |
| 火星 | 1.52 | 1.89 |
| 木星 | 5.20 | 11.86 |
| 土星 | 9.54 | 29.46 |

```python
sns.regplot(data=mydata,x='x',y='y')

r = pearsonr(mydata['x'],mydata['y']);
print("Pearson correlation: ")
print(r,'\n')

# 拟合简单线性回归模型
linear_model = ols('y ~ x', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

Pearson correlation:
PearsonRResult(statistic=0.9924524861041891, pvalue=8.523247707493205e-05)

### OLS 回归结果

```
==============================================================================
Dep. Variable:                      y   R-squared:                       0.985
Model:                            OLS   Adj. R-squared:                  0.981
Method:                 Least Squares   F-statistic:                     262.0
Date:                Fri, 19 Apr 2024   Prob (F-statistic):           8.52e-05
Time:                        20:26:42   Log-Likelihood:                -10.091
No. Observations:                   6   AIC:                             24.18
Df Residuals:                       4   BIC:                             23.77
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     -2.2213      0.886     -2.508      0.066      -4.681       0.238
x              3.1790      0.196     16.186      0.000       2.634       3.724
==============================================================================
Omnibus:                          nan   Durbin-Watson:                   1.846
Prob(Omnibus):                    nan   Jarque-Bera (JB):                0.722
Skew:                          -0.803   Prob(JB):                        0.697
Kurtosis:                       2.442   Cond. No.                         6.29
==============================================================================
```

注：
[1] 标准误差假设误差的协方差矩阵被正确指定。

```
p-values::
Intercept    0.066209
x            0.000085
dtype: float64
```

## 线性化模型 - 指数和对数变换

线性拟合再次表现很差（见上图），但在统计上仍然显著，p值远低于0.05。一如既往，必须检查散点图。

```python
mydata['logx'] = np.log(mydata['x'])
mydata['logy'] = np.log(mydata['y'])
sns.regplot(data=mydata,x='logx',y='logy')

r = pearsonr(mydata['logx'],mydata['logy']);
print("Pearson correlation: ")
print(r,'\n')

# 拟合简单线性回归模型
linear_model = ols('logy ~ logx', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

Pearson correlation:
PearsonRResult(statistic=0.9999855135331572, pvalue=3.147850623314139e-10)

```
OLS Regression Results
==============================================================================
Dep. Variable:                   logy   R-squared:                       1.000
Model:                            OLS   Adj. R-squared:                  1.000
Method:                 Least Squares   F-statistic:                 1.381e+05
Date:                Fri, 19 Apr 2024   Prob (F-statistic):           3.15e-10
Time:                        20:26:45   Log-Likelihood:                 19.759
No. Observations:                   6   AIC:                            -35.52
Df Residuals:                       4   BIC:                            -35.93
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.0009      0.005      0.175      0.870      -0.013       0.015
logx           1.5011      0.004    371.560      0.000       1.490       1.512
==============================================================================
Omnibus:                          nan   Durbin-Watson:                   2.505
Prob(Omnibus):                    nan   Jarque-Bera (JB):                0.138
Skew:                           0.025   Prob(JB):                        0.933
Kurtosis:                       2.259   Cond. No.                         1.63
==============================================================================
```

注：
[1] 标准误差假设误差的协方差矩阵被正确指定。

```
p-values::
Intercept    8.697703e-01
logx         3.147851e-10
dtype: float64
```

```python
a = np.exp(linear_model.params.values[[0]]);
b = linear_model.params.values[[1]];
# 拟合函数
def f(x, a, b):
    return a*x**b

plt.plot(mydata['x'], mydata['y'], 'o', label='data')
xv = np.linspace(start=0.5, stop=10, num=100)
plt.plot(xv, f(xv, a, b), '-', label='Fit')
plt.legend()
```

如上图所示，幂函数拟合效果非常好。它给出了
$$周期\ (y) = (距离\ (x))^{1.5}$$
这正是开普勒定律。

## 8.4.3 S形（逻辑）曲线

前面章节中的摩尔定律对应于计算机芯片中晶体管数量的持续指数增长。然而，芯片中能物理容纳的晶体管数量是有限的。在一个更现实的增长模型中，最初的指数增长会逐渐减弱。例如，细菌的繁殖、病毒或谣言的传播、全球市场的扩张以及新改革的接受都遵循这种模式。逻辑方程（S形曲线）能很好地描述此类数据：

$$y = \frac{L}{1 + e^{a+bx}}$$ (8.20)

随着 $x$ 的增加，$y$ 最初呈指数增长且向上凹，但随后逐渐减弱，变为向下凹的曲线，并趋近于一个称为**种群环境容纳量**（通过图形估计）的极限 $L$。为了将此方程线性化

$$\frac{1}{y} = \frac{1 + e^{a+bx}}{L} \implies \frac{L}{y} - 1 = e^{a+bx} \implies \frac{L - y}{y} = e^{a+bx} \implies$$ (8.21)

$$\ln \left( \frac{L - y}{y} \right) = a + bx$$ (8.22)

因此，$\ln \left( \frac{L-y}{y} \right)$ 与 $x$ 呈线性关系。

考虑在有限环境（如培养皿）中的细菌生长。最初的指数增长无法持续。有限的资源和毒素的积累降低了生长速率。曲线开始向上凹，然后拐点变为向下凹，并趋近于一个渐近极限，这看起来像一个**S形**。在这些数据中，种群数量正趋近于约3000；因此，环境容纳量取为 $L = 3000$。在代码中，我们通过向逻辑模型添加正态随机扰动来模拟数据。

```python
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

L = 3000; a = 3; b=-0.1
x = np.arange(0,100,5);
n = len(x)
y = L/(1+np.exp(a+b*x)) + 3*np.random.normal(0,1,n)
mydata = pd.DataFrame({'x':x,'y':y})
pd.set_option("display.precision", 4);
print(mydata.head(),'\n')
```

| x | y |
|---|---|
| 0 | 146.7065 |
| 5 | 227.8411 |
| 10 | 360.8243 |
| 15 | 554.7068 |
| 20 | 810.6091 |

```python
sns.regplot(data=mydata,x='x',y='y')

r = pearsonr(mydata['x'],mydata['y']);
```

## 线性化模型 - 指数与对数变换

```python
print("Pearson correlation = ")
print(r)

# fit simple linear regression model
linear_model = ols('y ~ x', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

Pearson correlation =
PearsonRResult(statistic=0.9389555271027002, pvalue=8.947154877473107e-10)

OLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared:                       0.882
Model:                            OLS   Adj. R-squared:                  0.875
Method:                 Least Squares   F-statistic:                     134.1
Date:                Sun, 21 Apr 2024   Prob (F-statistic):           8.95e-10
Time:                        19:39:32   Log-Likelihood:                -146.29
No. Observations:                  20   AIC:                             296.6
Df Residuals:                      18   BIC:                             298.6
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept    379.9340    165.107      2.301      0.034      33.057     726.811
x             34.4061      2.971     11.579      0.000      28.163      40.649
==============================================================================
Omnibus:                        3.951   Durbin-Watson:                   0.121
Prob(Omnibus):                  0.139   Jarque-Bera (JB):                1.395
Skew:                           0.057   Prob(JB):                        0.498
Kurtosis:                       1.711   Cond. No.                         107.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.

p-values::
Intercept    3.3551e-02
x            8.9472e-10
dtype: float64

如前所述，线性拟合效果很差，但统计上显著，p值远低于0.05；只有上面的散点图能说明这一点。如下所示，逻辑函数拟合效果非常好。

```python
mydata['logLy'] = np.log(np.abs(L-mydata['y'])/mydata['y'])
sns.regplot(data=mydata,x='x',y='logLy')

r = pearsonr(mydata['x'],mydata['logLy']);
print("Pearson correlation = ")
print(r,'\n')

# fit simple linear regression model
linear_model = ols('logLy ~ x', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

Pearson correlation =
PearsonRResult(statistic=-0.9930846432128577, pvalue=3.3500306084557878e-18)

OLS Regression Results
==============================================================================
Dep. Variable:                  logLy   R-squared:                       0.986
Model:                            OLS   Adj. R-squared:                  0.985
Method:                 Least Squares   F-statistic:                     1288.
Date:                Sun, 21 Apr 2024   Prob (F-statistic):           3.35e-18
Time:                        19:40:15   Log-Likelihood:                -7.4936
No. Observations:                  20   AIC:                             18.99
Df Residuals:                      18   BIC:                             20.98
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      3.0991      0.160     19.384      0.000       2.763       3.435
x             -0.1033      0.003    -35.888      0.000      -0.109      -0.097
==============================================================================
Omnibus:                     35.230   Durbin-Watson:                   1.679
Prob(Omnibus):                0.000   Jarque-Bera (JB):               94.154
Skew:                        -2.738   Prob(JB):                     3.59e-21
Kurtosis:                    12.110   Cond. No.                         107.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.

p-values::
Intercept    1.6513e-13
x            3.3500e-18
dtype: float64

```python
a = linear_model.params.values[[0]];
b = linear_model.params.values[[1]];
# fit function
def f(x, a, b, L):
    return L/(1+np.exp(a+b*x))

plt.plot(mydata['x'], mydata['y'], 'o', label='data')
xv = np.linspace(start=0.5, stop=100, num=100)
plt.plot(xv, f(xv, a, b, L), '-', label='Fit')
plt.legend()
```

上图显示了非常好的拟合效果，无论是在变换后的（线性化）坐标还是在原始坐标中。

## 8.5 分类预测变量

到目前为止，解释变量（x）和响应变量（y）都是数值型的。然而，线性回归方法可以应用于分类解释变量，但响应变量仍应是数值型的。分类响应变量需要采用本书第二部分讨论的逻辑回归这种特殊方法。

## 示例

研究 HELPrct 数据文件中按性别（sex）划分的 cesd 线性回归模型。

```python
# import packages and libraries
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url) # save as mydata file
# print(mydata.head(10))
sns.boxplot(data=mydata,x='sex',y='cesd')

# fit simple linear regression model
linear_model = ols('cesd ~ sex', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

OLS Regression Results
==============================================================================
Dep. Variable:                   cesd   R-squared:                       0.032
Model:                            OLS   Adj. R-squared:                  0.030
Method:                 Least Squares   F-statistic:                     15.05
Date:                Sun, 21 Apr 2024   Prob (F-statistic):           0.000120
Time:                        19:41:58   Log-Likelihood:                -1779.5
No. Observations:                 453   AIC:                             3563.
Df Residuals:                     451   BIC:                             3571.
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     36.8879      1.191     30.961      0.000      34.546      39.229
sex[T.male]   -5.2896      1.363     -3.880      0.000      -7.969      -2.610
==============================================================================
Omnibus:                       11.117   Durbin-Watson:                   2.114
Prob(Omnibus):                  0.004   Jarque-Bera (JB):               10.248
Skew:                          -0.314   Prob(JB):                      0.00595
Kurtosis:                       2.615   Cond. No.                         3.90
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.

p-values::
Intercept     1.1363e-113
sex[T.male]    1.2000e-04
dtype: float64

## 相关与回归

![](img/aa8582c786706f354ba20892f12a1da1_308_0.png)

```python
plt.figure(figsize=(10,7))
import lmdiag
lmdiag.plot(linear_model);
```

![](img/aa8582c786706f354ba20892f12a1da1_308_1.png)

上图显示的是箱线图而非散点图，因为数据是分类数据。预测变量**性别**只有两个水平，因此残差图看起来很不同，但至少两组的变异性大致相同。QQ图仍然没有违反正态性假设。这不是时间序列数据，残差与杠杆图也没有显示极端行为。因此，该模型可以应用于此数据。需要注意的是，数值变量cesd与分类变量sex之间的相关性无法被考虑。

回归中的**二元***是/否分类变量*被编码为**1/0（指示变量）**。对于我们的数据，基准水平=0是女性（F在字母表中排在M之前），但这个基准水平可以根据需要重新设定。我们的模型 $\hat{y} = b_0 + b_1 \cdot x = 36.89 - 5.29 \cdot x$ 现在可以理解如下：对于女性，$x = sex = 0$；因此，**平均**预测cesd分数为 $\hat{y} = b_0 = 36.89$。对于男性，$x = sex = 1$；因此，男性的**平均**预测cesd分数为 $\hat{y} = b_0 + b_1 \cdot 1 = b_0 + b_1 = 36.89 - 5.29 = 31.6$。因此，对于二元（是/否）分类变量，斜率 $b_1$ 是响应变量在两个类别之间的平均变化。下面的代码通过按性别（男/女）计算均值来证实这一点。

```python
print("Grouped means: \n",mydata.groupby(['sex'])['cesd'].mean())
```

```
Grouped means:
sex
female    36.8879
male      31.5983
Name: cesd, dtype: float64
```

斜率的假设检验：
H0: $\beta_1 = 0$ - 斜率为零
H1: $\beta_1 \neq 0$ - 斜率不为零
t检验 $t = -3.88$ 且 $pvalue = 0.00012 < 0.05$ 意味着拒绝H0，存在显著的斜率。
斜率的95%置信区间为 $(-7.97, -2.61)$，不包含0——这再次表明斜率不为零。

让我们在等方差假设下运行比较均值的t检验：

```python
from scipy import stats
stats.ttest_ind(mydata[mydata['sex']=='female']['cesd'],
                mydata[mydata['sex']=='male']['cesd'], equal_var=True)
```

```
TtestResult(statistic=3.8800707068561255, pvalue=0.00011999508048677403,
       df=451.0)
```

t检验 $t = -3.88$ 且 $pvalue = 0.00012 < 0.05$ 的结果相同。样本均值之差 $\bar{x}_{male} - \bar{x}_{female} = 31.6 - 36.89 = -5.29$ 就是回归线的斜率 $b_1$。因此，对于二元分类变量的线性回归等同于在等方差假设下的t检验（回归假设方差恒定）。

在通过多种方式确认线性模型 $\hat{y} = 36.89 - 5.29 \cdot x$ 与数据拟合良好后，我们用它来进行预测。解释变量只有两个值需要预测——女性/男性；因此它只给出了按性别（sex）的cesd分数的平均值。

```python
xs =['female','male']
predictions = linear_model.get_prediction(pd.DataFrame({'sex':xs}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df.insert(loc=0, column='xs', value=xs);
pd.set_option("display.precision", 2); print(df,'\n')
```

```
      xs   mean  mean_se  mean_ci_lower  mean_ci_upper  obs_ci_lower  obs_ci_upper
0  female  36.89     1.19          34.55          39.23         12.55         61.22
1    male  31.60     0.66          30.30          32.90          7.34         55.85
```

使用此线性模型的典型残差误差由下面计算的残差标准误 $s_e$ 给出。

```python
se = np.sqrt(linear_model.scale);
print('Residual standard error = se = {:.4f}'.format(se))
```

```
Residual standard error = se = 12.3243
```

接下来，考虑一个具有两个以上水平的分类变量。

## 示例

考虑HELPrct数据文件中按物质（substance）对cesd进行的线性回归模型。

```python
# import packages and libraries
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url) # save as mydata file
# print(mydata.head(10))
sns.boxplot(data=mydata,x='substance',y='cesd')

# fit simple linear regression model
linear_model = ols('cesd ~ substance', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

### 分类预测变量

```
OLS Regression Results
==============================================================================
Dep. Variable:                  cesd   R-squared:                       0.038
Model:                            OLS   Adj. R-squared:                  0.034
Method:                 Least Squares   F-statistic:                     8.936
Date:                Sun, 21 Apr 2024   Prob (F-statistic):           0.000156
Time:                        19:43:10   Log-Likelihood:                -1778.1
No. Observations:                 453   AIC:                             3562.
Df Residuals:                     450   BIC:                             3575.
Df Model:                           2                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     34.3729      0.925     37.178      0.000      32.556      36.190
substance[T.cocaine]    -4.9518      1.360     -3.640      0.000      -7.625     -2.279
substance[T.heroin]      0.4981      1.440      0.346      0.730      -2.333       3.329
==============================================================================
Omnibus:                        8.742   Durbin-Watson:                   2.091
Prob(Omnibus):                  0.013   Jarque-Bera (JB):                6.623
Skew:                          -0.189   Prob(JB):                       0.0365
Kurtosis:                       2.544   Cond. No.                         3.51
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.

p-values::
Intercept                    2.75e-139
substance[T.cocaine]         3.04e-04
substance[T.heroin]           7.30e-01
dtype: float64
```

![](img/aa8582c786706f354ba20892f12a1da1_312_0.png)

```python
plt.figure(figsize=(10,7))
import lmdiag
lmdiag.plot(linear_model);
```

![](img/aa8582c786706f354ba20892f12a1da1_312_1.png)

上图显示了三种物质的箱线图和模型的诊断图。物质变量有三个水平：酒精、可卡因和海洛因，因此需要两个指示变量。按字母顺序，酒精是基准水平。可卡因和海洛因的差异由两个指示变量给出：

$$\widehat{cesd} = b_0 + b_{1c} \cdot substance_{cocaine} + b_{1h} \cdot substance_{heroin}$$
$$\widehat{cesd} = 34.37 - 4.95 \cdot substance_{cocaine} + 0.50 \cdot substance_{heroin}$$

当一个分类变量有 $k$ 个水平时，需要 $k - 1$ 个指示变量。相对于参考水平，有 $k - 1$ 个斜率。

例如，如果我们考虑一个酗酒者，那么可卡因和海洛因的指示变量都为零：$substance_{cocaine} = substance_{heroin} = 0$，所以

$$\widehat{cesd} = b_0 + b_{1c} \cdot 0 + b_{1h} \cdot 0 = b_0 = 34.37$$

这是酗酒者的**平均**cesd抑郁分数。

对于可卡因滥用者：

$$\widehat{cesd} = b_0 + b_{1c} \cdot 1 + b_{1h} \cdot 0 = b_0 + b_{1c} = 34.37 - 4.95 = 29.42$$

对于海洛因滥用者：

$$\widehat{cesd} = b_0 + b_{1c} \cdot 0 + b_{1h} \cdot 1 = b_0 + b_{1h} = 34.37 + 0.5 = 34.87$$

按物质分组的抑郁分数均值产生了完全相同的结果：

```python
print("Grouped means: \n",mydata.groupby(['substance'])['cesd'].mean())
```

```
Grouped means:
substance
alcohol    34.37
cocaine    29.42
heroin     34.87
Name: cesd, dtype: float64
```

因此，斜率 $b_{1c} = -4.95$ 和 $b_{1h} = 0.5$ 给出了相对于酒精参考水平的平均差异。同样的问题在单独的章节中使用方差分析（ANOVA）来考虑会更自然。

此外，线性模型输出对每个斜率都有单独的假设检验。

对于可卡因与酒精的比较：

H0: $\beta_{1c} = 0$ - 可卡因的斜率为零
H1: $\beta_{1c} \neq 0$ - 斜率不为零
t检验 $t = -3.64$，p值 $= 0.0003 < 0.05$，因此拒绝H0，可卡因与酒精的平均cesd分数存在显著斜率（差异）。

对于海洛因与酒精的比较：
H0: $\beta_{1h} = 0$ - 海洛因的斜率为零
H1: $\beta_{1h} \neq 0$ - 斜率不为零
t检验 $t = 0.35$，p值 $= 0.73 > 0.05$，不拒绝H0，海洛因与酒精的平均cesd分数不存在显著斜率（差异）。

## 参考文献

- [1] S. Guido A. Muller. *Python机器学习入门：数据科学家指南*. O'Reilly Media, 2016. 本书介绍了更高级的机器学习概念。
- [2] Martha A. Allen. *理解基础统计学*. Cengage Learning, 第7版, 2022. 包含使用Excel等软件的示例。
- [3] Bruce A. Craig. *统计学第一课*. Pearson, 第12版, 2017. 使用SPSS等软件工具进行数据分析。
- [4] D.J. Dennis. *使用Python的应用单变量、双变量和多变量统计：高级数据分析入门指南*. Wiley, 2021. 本书面向心理学和社会科学学生，使用Python。
- [5] David M. Diez, Christopher D. Barr, and Mine Çetinkaya Rundel. *OpenIntro统计学*. OpenIntro, Inc., 第4版, 2019. 可在线获取。
- [6] Julian J. Faraway. *R语言线性模型*. Chapman & Hall/CRC, Boca Raton, 2005. 专为具有统计学背景的学生设计，侧重于使用R的线性模型。
- [7] Ronald A. Fisher. *社会科学统计方法*. Pearson, 第4版, 2018. 特点是使用各种软件工具的应用和练习。
- [8] J. Taylor G. James. D. Witten. T. Hastie, R. Tibshirani. *统计学习导论：Python应用*. Springer, 2023. 使用Python的高级教材，假定熟悉基础统计学。
- [9] T. Haslwanter. *Python统计学入门*. Springer, 2022. 本书假定熟悉统计学，并介绍了多种Python工具。
- [10] Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani. *统计学习导论：R应用*. Springer, New York, 2013. 涵盖使用R的机器学习和统计方法，适合已修读统计学入门课程的学生。
- [11] G. Jay Kerns. *使用R的概率与统计入门*. 2010. 开源书籍，全面概述了使用R的概率和统计，适合具有统计学先修知识的学生。
- [12] Robert L. Merriam and Paul D. Berger. *R语言入门统计学*. Wiley, 第2版, 2021. 侧重于使用R的统计分析。
- [13] David S. Moore and George P. McCabe. *统计实践入门*. W. H. Freeman, 第9版, 2016.
- [14] Michael J. Sullivan. *统计学基础*. Pearson, 第5版, 2018. 包含使用统计软件的示例和练习。
- [15] Mario F. Triola. *基础统计学*. Pearson, 第13版, 2018. 使用Excel和TI84等软件工具进行数据分析。
- [16] Maria A. Trujillo and Kevin C. Decker. *统计学入门：应用方法*. McGraw-Hill, 第4版, 2015. 整合了Excel和Minitab等软件。
- [17] W.N. Venables and B.D. Ripley. *现代应用统计学（S语言）*. Springer, New York, 第4版, 2002. 假定具有统计学先修知识，侧重于使用S-Plus和R的应用统计学。
- [18] Neil A. Weiss. *入门统计学*. Pearson, 第9版, 2016. 包含使用Excel和Minitab等软件的应用。
- [19] Hadley Wickham and Garrett Grolemund. *R语言数据科学：导入、整理、转换、可视化与建模数据*. O'Reilly Media, Sebastopol, 2016. 使用R进行数据分析的实用指南，假定具有基本的统计学理解。
- [20] Simon N. Wood. *广义加性模型：R语言入门*. Chapman & Hall/CRC, Boca Raton, 第2版, 2017. 面向熟悉统计学的读者的高级文本，侧重于使用R的广义加性模型。

## 索引

- 2个标准差规则, 83
- 95%置信区间, 105
- 加法法则, 37
- 备择假设, 113
- 自相关, 253
- 条形图, 26
- 贝叶斯定理, 59
- 钟形, 16, 67
- 本福特定律, 40
- 伯努利随机变量, 86
- 偏差, 8
- 双峰, 17
- 二项分布, 86
- 二项公式, 89
- 分箱, 14
- 生日问题, 44
- 箱线图, 22
- 分类变量, 2
- 普查, 8, 99
- 中心极限定理, 74
- 均值的中心极限定理, 171
- 比例的中心极限定理, 103
- 切比雪夫定理, 20
- 卡方独立性检验, 157
- 决定系数, 244, 263
- 变异系数, 21
- Cohen D, 185
- 组合, 88
- 补集, 41
- 条件概率, 45, 48
- 置信区间, 104
- 预测置信区间, 263
- 混杂变量, 7
- 列联表, 47
- 列联表, 28
- 连续性校正, 97
- 连续, 3
- 连续随机变量, 65
- 对照组, 1
- 相关性, 237
- 相关性t检验, 242
- CPS85, 2
- 临界z*, 109
- 数据格式, 2
- 数据框, 2
- 数据等级, 195
- 自由度, 18
- 因变量, 250
- 描述性统计, 9, 11
- 离散, 3
- 离散随机变量, 65
- 互斥, 37
- 双盲, 9
- Durbin-Watson检验, 253
- 效应量, 206
- 配对t检验的效应量, 220
- 效力, 1
- 事件, 35
- 期望频数, 143
- 期望比例, 143
- 期望值, 63
- 实验, 7
- 解释偏差, 262
- 解释变量, 250
- 指数回归, 282
- 假阴性, 51
- 假阳性, 51
- 有限样本空间, 38
- 第一四分位数, 22
- 波动, 1
- 频率, 14
- 漏斗形, 252
- 广义加法法则, 38
- 拟合优度, 143
- HELPrt, 2
- 直方图, 14
- 假设检验, 112
- 独立, 42
- 自变量, 250
- 推断统计, 9, 99
- 影响, 258
- 四分位距, 23
- 联合概率, 47
- 最小二乘回归线, 249
- 左尾, 74
- 左偏形状, 15
- 水平, 4
- 杠杆值, 258
- 线性模型, 248
- 线性趋势, 238
- Mann–Whitney检验, 222
- 误差范围, 109
- 边际概率, 47
- 均值, 11
- 中位数, 22
- MHEALTH, 3
- 众数, 17
- 多峰, 17
- 乘法法则, 42
- 互斥, 37
- 阴性预测值, 53
- 名义, 4
- 非参数检验, 195
- 无应答率, 8
- 正态分布, 67
- 原假设, 113
- numpy, 11
- 观察性研究, 7
- 观测频数, 143
- 单样本均值t检验, 184
- 单样本均值检验, 171
- 单侧均值t检验, 190
- 单侧检验, 119
- 有序, 4
- 异常值, 23
- 高估, 250
- 配对（相关）, 210
- pandas库, 2
- 参数, 8
- 偏相关, 246
- 皮尔逊相关系数, 238
- 百分位数, 24
- 排列, 87
- 饼图, 28
- 安慰剂效应, 9
- 点估计, 13, 99
- 民意调查, 1
- 合并比例, 134
- 合并方差, 221
- 总体, 7
- 总体均值, 13
- 总体方差, 18
- 阳性预测值, 52
- 功效, 207
- 实际显著性, 128
- 预测变量, 5
- 患病率, 55
- 概率, 35
- 前瞻性研究, 7
- 分位数, 72
- 定量变量, 2
- 随机过程, 35
- 随机区组设计, 9
- 随机实验设计, 8
- 回归方差分析, 261
- 回归分类预测变量, 296
- 残差, 249
- 残差标准误, 263
- 响应变量, 5, 250
- 回顾性研究, 7
- 右尾, 75
- 右偏形状, 15
- 稳健统计, 25
- 经验法则, 177
- 样本, 7
- 样本均值, 76
- 样本比例, 99
- 均值的样本量, 204
- 样本量均值, 204
- 比例的样本量, 128
- 样本空间, 35
- 样本标准差, 18
- 样本方差, 18
- 抽样分布, 100, 173
- 抽样误差, 99
- 散点图, 4, 237
- seaborn, 14
- 灵敏度, 53
- 形状, 15
- 简单随机抽样, 8
- 斯皮尔曼相关, 245
- 特异度, 53
- 标准差, 18
- 标准误, 100, 173
- 标准正态分布, 68
- 统计量, 8
- 统计显著, 1
- 统计学, 1
- 对称, 16
- t分布, 179
- 第三四分位数, 22
- 时间序列, 253
- 权衡关系, 109
- 处理组, 1
- 树状图, 57
- 截尾均值, 12
- 真阴性, 51
- 真阳性, 51
- 两比例检验, 134
- 双侧, 113
- 双向列联表, 157
- 第一类错误, 126
- 第二类错误, 127
- 无偏, 8
- 低估, 250
- 未解释偏差, 262
- 均匀分布, 39, 66
- 单峰, 17
- 上须, 23
- 值计数(), 26
- 变异性, 18
- 波动性, 18
- 自愿响应, 8
- Wilcoxon符号秩检验, 195
- 有放回, 46
- 无放回, 46
- Z分数, 69