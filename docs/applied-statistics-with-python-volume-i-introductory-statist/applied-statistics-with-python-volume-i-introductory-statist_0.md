
![](img/cover.jpg)

![封面：《应用统计学与 Python：第一卷：描述性统计与回归》，作者：Leon Kaganovskiy，出版：CRC Press，Taylor and Francis Group，Boca Raton, London, New York，CRC Press 是 Taylor and Francis Group 的旗下品牌，一家 Informa 企业，Chapman and Hall 图书。](img/cover.jpg)

封面设计：© Leon Kaganovskiy

第一版出版于 2025 年

由 CRC Press 出版

地址：2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

以及 CRC Press 出版

地址：4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press 是 Taylor & Francis Group, LLC 的旗下品牌*

© 2025 Leon Kaganovskiy

我们已尽合理努力确保所发布数据和信息的可靠性，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尽力追溯本出版物中所有复制材料的版权持有者，若未获得以本形式出版的许可，特此向版权持有者致歉。如有任何版权材料未被确认，请来信告知，以便我们在未来的任何重印中予以更正。

除美国版权法允许的情况外，未经出版商书面许可，不得以任何形式（包括电子、机械或其他方式，无论是目前已知或未来发明的，包括影印、缩微胶片和录音）或任何信息存储或检索系统，对本书的任何部分进行重印、复制、传播或利用。

如需影印或以电子方式使用本作品的材料，请访问 [www.copyright.com](https://www.copyright.com) 或联系版权结算中心（CCC），地址：222 Rosewood Drive, Danvers, MA 01923，电话：978-750-8400。对于 CCC 上未提供的作品，请联系 mpkbookspermissions@tandf.co.uk

*商标声明：* 产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN: 978-1-032-75193-1 (精装)

ISBN: 978-1-032-75263-1 (平装)

ISBN: 978-1-003-47311-4 (电子书)

DOI: [10.1201/9781003473114](https://doi.org/10.1201/9781003473114)

使用 Latin Modern 字体排版

由 KnowledgeWorks Global Ltd.制作

*出版商注：* 本书由作者提供的付印稿编制而成。

# 前言

本教材基于我在 Touro 大学和布鲁克林学院多年教授初级和中级统计学课程的经验。与其他作者类似，我对拼凑现有教材内容感到沮丧，因此希望创建一本自己的教材，按照我喜欢的方式涵盖主题，并教授我认为对学生最重要的技能。在本教材中，我专注于应用统计学，将数学推导留给相应的数理统计课程，而是集中于对学科概念的理解。在应用统计学中，我们自然避免任何冗长的手算，并教授学生有用的计算科学技能。读者包括商科、经济学、生物学、社会科学和自然科学的本科生，但其他更高级的学生也可能从中受益。经与出版商制作团队协商，最好将这本大型教材分成两个更易管理的部分。本书是《应用统计学与 Python》的第一卷。它专注于更入门的主题，如描述性统计、概率、概率分布、比例和均值假设检验，以及单变量回归。本书的第二卷将探讨方差分析、多元回归、模型选择、lasso、ridge、逻辑回归、KNN、支持向量分类器、非线性模型、树模型、聚类等。

通常，统计学是学生最不喜欢的学科。我敢说，部分原因可能归咎于教学方式，这种方式往往过于数学化，和/或过于依赖冗长、老式的手算，最多只是少量使用科学计算器，并大量使用上世纪的表格。现在没有人再那样做真正的统计了；那么，我们为什么要教学生过时、不切实际且耗时的技能呢？这就像用对数尺教对数。我坚信，我们应该专注于统计检验的概念理解和适用性，并使用适当的计算工具进行实际计算。对于处理更大数据文件，还有许多新的计算方法至关重要，如正则化方法（lasso、ridge 等）、交叉验证、树结构、集成方法等。所有这些都需要成熟的软件实现，无法在 Excel 等工具中完成。

初级和中级统计学有数十种不同的教材。其中一些介绍了计算软件，如 SPSS、STATA、Minitab、R 等，但通常是在计算机实验室中单独进行，并且仅针对基于数据文件的某些问题 [15, 13, 5, 14, 12, 18, 3, 16, 2, 7]。另一方面，也有许多基于软件的统计学教材，它们假设学生已经修过统计学课程 [8, 17, 4, 9, 1, 6, 19, 10, 11, 20]。其中一些使用 Python，但大多数使用 R。在本书中，我不假设学生有统计学经验。我们从头开始学习基本概念并开发更高级的方法。我使用 Python 作为每一步的计算工具，因为它具有惊人的多功能性和灵活性。它是一种免费的编程语言，初学者和高级从业者都在使用，并且有许多用于统计学及其应用的免费附加库。它是一种脚本语言，可以将原本繁琐的手算转化为逐步函数，学生可以看到每次计算的结果，从而实时从数据中获取信息。

本教材与其他教材的主要区别在于，以清晰易懂的方式将代码编织到文本的每一步，为学生提供一个实用的计算工具，这将使他们在本课程以及许多其他课程中受益。每章的作业和考试在我的 My Open Math 网络门户课程平台上提供。这是一个用于教授数学和统计学的绝佳免费平台。所有问题都是随机的。我为每章提供脚本文件，其中包含每个问题的清晰说明，学生们表示，与那些不得不处理老式统计学方法的同学相比，他们非常喜欢这门课程。

# 1 引言

## 1.1 统计学简介

统计学是处理数据收集（-民意调查、调查、实验等）以及随后的数据分析和解释的科学。它已成为几乎所有学科不可或缺的一部分，从商业和经济到医学、生物学、工程学等。

考虑一个来自医学的典型例子。一种新的降胆固醇药物被发明出来，需要测试其疗效与医疗实践中使用的标准药物相比如何。在一项针对 200 名高胆固醇患者的研究中，每位患者被**随机**分配到两组之一：

**治疗组** - 98 名患者接受新药治疗。

**对照组** - 102 名患者接受标准药物治疗。



一个月后对结果进行了评估。在治疗组中，77/98 = 0.786 = 78.6% 的患者胆固醇水平降低了超过 10 个点。在对照组中，75/102 = 0.735 = 73.5% 的患者胆固醇水平降低了超过 10 个点。

治疗组出现显著胆固醇降低的可能性高出约 5%。统计学的核心问题是，这是偶然发生的，还是一个**具有统计学意义**的结果。任何数据中都存在**自然变异（波动）**——一枚完全公平的硬币抛掷 200 次，并不总是恰好出现 100 次正面和 100 次反面。每次这样的试验结果都会略有不同。那么问题就变成了：如果新药和旧药的效果大致相同，出现 5%差异的可能性有多大？我们必须等到后面的章节才能开发计算工具来回答这个问题，但直观地说，差异越大，偶然获得这种差异的可能性就越小。

## 1.2 数据介绍

文件必须采用正确的数据格式，才能被统计软件读取和分析。我们将广泛使用两个标准文件：`HELPrct`（关于药物滥用者的医疗数据）和`CPS85`（关于小时工资的经济学数据）。下面展示了第一个文件的部分摘要。Python 代码行以井号`#`开头的文本注释掉。这些是为我们人类理解正在发生的事情而提供的解释。Python 通过引入许多库（如下文导入的`pandas`）来处理统计学和数据科学。`Pandas`库有`read_csv()`命令，用于读取逗号分隔值（`.csv`）格式的数据文件，下文将使用此格式。`.shape`命令显示`HELPrct`文件中有 453 名药物滥用者，包含 31 个描述他们的列。这里，我们只展示其中非常小的一部分，使用双括号`mydata[['cesd',...]]`选择感兴趣的变量（列）。

```python
import pandas as pd   # pandas library works with data frames in Python
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file
print('Data Frame dimensions: ',mydata.shape)   # #rows and # cols

mydata = mydata[['cesd','age','mcs','pcs','homeless','substance','sex']];
mydata   # NOTE that Python counts from row 0!!!
```

```
Data Frame dimensions:   (453, 31)
```

```
        cesd   age         mcs         pcs   homeless substance      sex
0       49    37   25.111990   58.413689     housed   cocaine     male
1       30    37   26.670307   36.036942   homeless   alcohol     male
2       39    26    6.762923   74.806328     housed    heroin     male
3       15    39   43.967880   61.931679     housed    heroin   female
4       39    32   21.675755   37.345585   homeless   cocaine     male
..     ...   ...         ...         ...        ...       ...      ...
448     28    33   41.943066   56.968681     housed    heroin     male
449     37    49   62.175503   57.253838     housed   alcohol     male
450     28    39   33.434536   40.045715   homeless    heroin   female
451     11    59   54.424816   53.732044   homeless   cocaine     male
452     35    45   30.212227   43.476074   homeless   alcohol     male

[453 rows x 7 columns]
```

上述文件具有**数据框（数据矩阵）**的形式。每一行（案例）是一名患者，每一列是描述该患者的一个变量。变量有不同的类型。`age`（年龄）、`cesd`（抑郁评分）、`mcs`（心理健康评分）和`pcs`（身体健康评分）都是**数值（定量）变量**。`homeless`（无家可归状态）、`sex`（性别）和`substance`（物质滥用类型）都是**分类（定性）变量**（标签）。

关于工资的`CPS85.csv`数据集如下所示：

```python
import pandas as pd
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/CPS85.csv"
mydata = pd.read_csv(url)    # save as mydata file
print('Data Frame dimensions: ',mydata.shape)    # shape #rows and # cols
mydata = mydata[['wage','educ','race','sex','south','married','exper','sector']];

mydata.head(10)
```

```
Data Frame dimensions:   (534, 12)
```

```
        wage   educ race south   married   exper     sector
0    9.00     10    W    NS   Married      27      const
1    5.50     12    W    NS   Married      20      sales
2    3.80     12    W    NS    Single       4      sales
3   10.50     12    W    NS   Married      29   clerical
4   15.00     12    W    NS   Married      40      const
5    9.00     16    W    NS   Married      27   clerical
6    9.57     12    W    NS   Married       5    service
7   15.00     14    W    NS    Single      22      sales
8   11.00      8    W    NS   Married      42      manuf
9    5.00     12    W    NS   Married      14      sales
```

变量`wage`（工资）、`age`（年龄）、`educ`（教育年限）和`exper`（工作经验）是数值型，而`race`（种族）、`sex`（性别）、`south`（是否在南方）、`married`（婚姻状况）和`sector`（行业）是分类型。

最后，`MHEALTH.csv`数据文件包含关于 40 名男性健康测量的大量信息。所有变量都是数值型。

```python
import pandas as pd
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
mydata = pd.read_csv(url)   # save as mydata file
print('Data Frame dimensions: ',mydata.shape)   # #rows and # cols
mydata = mydata[['AGE','HT','WT','WAIST','PULSE','BMI']];
mydata.head(10)
```

```
Data Frame dimensions:   (40, 14)
```

```
       AGE     HT      WT   WAIST   PULSE    BMI
0    20   69.7   137.4    75.2      88   19.9
1    25   67.6   151.3    75.6      64   23.3
2    34   63.7   119.5    75.7      56   20.7
3    29   70.0   162.4    77.0      56   23.4
4    22   66.2   144.2    78.1      64   23.2
5    41   66.5   135.0    78.8      60   21.5
6    26   68.5   144.1    79.6      64   21.6
7    20   66.3   151.0    79.9      72   24.2
8    36   70.3   137.1    81.6      64   19.6
9    54   65.6   139.0    82.5      60   22.7
```

此外，数值（定量）变量可以细分为**离散**和**连续**。**离散变量**只能取不同的、独立的值，通常以整数（0,1,2,…）计数。与**连续变量**（可以在某个范围内取任意值）不同，离散变量具有有限或可数无限个可能值。例如，一个班级的学生数量、车库里的汽车数量、书架上的书籍数量等是离散的，而距离、时间、身高、体重等是连续的。

分类（定性）变量也可以细分为**名义**和**有序**。**名义变量**代表没有任何内在顺序或关系的类别或标签。例如，性别、眼睛颜色、婚姻状况、实验组（治疗组 vs. 对照组）、国家等。名义变量的值称为**水平**。**有序变量**是具有顺序或等级的分类变量，但水平之间的间隔不一定均匀或有意义。例如，教育水平（高中 < 学士 < 硕士 < 博士）、收入（低 < 中 < 高）以及调查中的李克特量表（非常不同意 < 不同意 < 中立 < 同意 < 非常同意）。

对于数值变量（无论是离散还是连续），均值、中位数等数值统计量以及数据变换是有意义的。对于分类变量（无论是名义还是有序），只有对每个组（水平）进行计数才有意义。还要注意，有些通过数字表示的变量实际上是分类变量，比如邮政编码。计算一个班级学生邮政编码的平均值没有任何意义。



除了单个变量的分类外，变量之间的关系在统计学中也扮演着重要角色。对于两个数值变量，散点图可以展示它们之间可能存在的关系。例如，考虑下图所示的物质滥用者中`cesd`抑郁评分与`mcs`心理健康评分之间的依赖关系：

```python
import pandas as pd;
import seaborn as sns   # - seaborn is a Statistics graphics library

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file
# mydata.head(10)
sns.scatterplot(data=mydata, x="mcs", y="cesd")
```

```
[ ]: <matplotlib.axes. subplots.AxesSubplot at 0x7f3e15d4c460>
```

![c e s d 与 m c s 的关系图，横轴为 m c s，范围从 10 到 60；纵轴为 c e s d，范围从 0 到 60。图中散布着大约 300 个数据点，呈现下降趋势。当 m c s 接近 10 时，c e s d 约为 60；当 m c s 接近 60 时，c e s d 降至约 0。](img/ufig1_1.jpg)

不出所料，随着心理健康评分升高，抑郁评分降低，因此这两个变量呈**负相关（相关）**。在此情境下，x 轴的`mcs`是**解释性（独立、预测）变量**，而 y 轴的`cesd`是**响应（因）变量**。另一方面，男性的体重（`WT`）与腰围（`WAIST`）呈**正相关**，如下图所示。

```python
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
mydata = pd.read_csv(url)   # save as mydata file
# mydata.head(10)
sns.scatterplot(data=mydata, x="WAIST", y="WT")
```

```
[ ]: <matplotlib.axes. subplots.AxesSubplot at 0x7f3e15ce27f0>
```

![W T 的相对变化与腰围变化的对比。散点图横轴为 WAIST，范围从 75 到 110；纵轴为 W T，范围从 120 到 240。图中散布着大约 50 个数据点，呈现上升趋势。数据点从 WAIST 约 75、W T 约 120 开始，延伸至 WAIST 接近 110、W T 约 240。](img/ufig1_2.jpg)

最后，男性的体重（`WT`）与脉搏（`PULSE`）**不相关（独立）**，如下图所示。

```python
sns.scatterplot(data=mydata, x="PULSE", y="WT")
```

```
[ ]: <matplotlib.axes. subplots.AxesSubplot at 0x7f3e157198b0>
```

![数据点以 PULSE 为横轴（范围 55 到 95），W T 为纵轴（范围 120 到 240）绘制。图中散布着大约 50 个点，没有明显趋势，表明两个变量之间没有强关联。点分散在整个范围内，在 PULSE 值 60 和 70 附近、W T 值约 160 到 200 处有聚集。](img/ufig1_3.jpg)

请记住，**相关不等于因果**。`mcs`并不会导致`cesd`评分降低；它们只是相互关联的抑郁和心理状态的测量值。一个经典的非因果相关例子是纽约市地铁票价与披萨平均价格，自 20 世纪 50 年代以来，两者几乎保持同步。由于通货膨胀等因素，两者价格多年来都在上涨，并非一方导致另一方。

数据主要通过两种方式收集：**观察性研究和实验**。如果研究人员不直接干预数据的产生过程，这就是**观察性研究**。本节考虑的数据集都是观察性的。任何民意调查、问卷调查等都属于观察性研究。回顾性地查看医疗或商业记录的研究（*回顾性研究*），以及跟踪一组相似个体多年进入未来的*前瞻性研究*，都是观察性的。然而，**实验**涉及操纵一个或多个自变量，以观察它们对因变量的影响。本章开头关于新型降胆固醇药物效果的例子就是一项实验研究。研究人员将患者随机分配到治疗组和对照组，并比较比例。解释性分组变量有两个水平（治疗和对照）。按组划分的比例是响应变量。*观察性研究可能只显示变量之间的关联/关系，而非因果关系。只有精心设计的随机实验才能用于确定因果关系。*

为了说明为什么基于简单关联推断因果关系是错误的，让我们考虑以下例子。一项关注血压和死亡率的医学研究可能发现，低血压与较高的死亡风险相关。然而，它并非直接导致死亡，而是由于心脏病的混杂效应。一个与解释变量（低血压）和响应变量（死亡率）都相关，但研究未直接考虑的变量，称为**混杂（潜在）变量**。有方法可以处理混杂变量；不应忽视它们。

## 1.3 抽样方法

在统计学中，**总体**是所有个体或项目的集合，从中抽取一个小得多的**统计样本**进行研究。例如，在之前考虑的药物研究中，200 名高胆固醇患者是从所有此类患者总体中随机抽取的一个样本。对整个总体进行**普查**是不切实际的，因此考虑使用小规模的随机样本。例如，总统支持率民意调查几乎每天都在进行。每次对数百万美国选民进行普查是不可能的，因此会抽取一个规模小得多的 1200-1500 人的随机样本。样本应**代表目标总体**，这对民意调查机构来说并非易事。他们大多数未能正确预测唐纳德·特朗普在 2016 年的当选，忽略了新的“特朗普选民”给他带来的优势。整个总体的特征称为**参数**，用希腊字母表示，如总体均值`μ`。在样本上测量的相同量称为**统计量**，用带有特殊符号的普通字母表示，如样本均值`$\overset{―}{x}$`。

在统计学中，我们几乎总是使用**简单随机抽样**——一种**无偏**的方法，其中子集是随机选择的，所有项目被选中的可能性相等（就像计算机抽奖）。系统性偏差不同于数据的自然变异，无法通过任何统计技术纠正。例如，在精通技术的年轻用户中进行的智能手机使用调查，可能无法准确反映整个总体的手机使用情况。

抽样中另一个可能的缺陷是**自愿响应**样本。例如，一份投票问卷被邮寄给大量个体，但只有更小的子样本做出了回应，对应着较高的**无回应率**。可能是大多数对选举有强烈看法的人做出了回应，这会产生额外的*偏差*。同样，像 FOX 和 MSNBC 这样高度党派性的网络的观众自我选择的民意调查，并不能代表整个总体。还有其他更专业的抽样技术，如**分层抽样、整群抽样**等，但它们主要用于民意调查，本教材不予考虑。

## 1.4 统计实验



在本节中，我们讨论**随机实验设计**，即通过随机分配参与者到不同实验条件来控制混杂因素并允许因果推断。必须始终包含一个对照组，以便为与一个或多个实验组的比较提供基线。例如，在本章开头描述的新药研究中，就有一个服用标准药物的患者对照组。此外，两组患者应以相似的方式服用新药和标准药物，例如饭后服用、在一天中的同一时间等。随机化可以通过随机数生成器实现。这有助于解释无法控制的其他变量。例如，一些患者可能由于生活方式而更健康，因此随机化有助于平衡此类差异并避免偏差。实验应在不同的样本和/或不同的环境中重复足够多次。这增强了将观察到的效果推广到更广泛人群的信心。

在某些研究中，需要采用**随机区组设计**，即在随机分配之前将参与者划分为同质区组。当存在可能影响结果但不是研究主要关注点的因素（混杂变量）时，这种方法尤其有用。例如，再次考虑新药实验，假设胆固醇水平中等偏高（中等）的患者与胆固醇水平非常高（高）的患者对药物的反应可能不同，这似乎是合理的。因此，我们创建一个具有中等和高两个水平的区组变量`Chol`，根据该变量将所有 200 名患者分开，然后分别从中等组和高组中抽取等大小的简单随机样本。这种策略确保每个治疗组拥有相同数量的中等和高胆固醇水平患者。

此外，通过**双盲**来减少无意的人为偏差非常重要，即患者和医生都不知道特定患者服用的是新药还是标准药物。如果新药是与无治疗进行对比，那么对照组（无治疗）的患者仍应接受安慰剂，以避免可能的**安慰剂效应**。

## 1.5 本书路线图

在本书第一章的最后，让我们讨论一下本书其余部分的路线图。在本章中，我们介绍了一些统计学的基本概念。下一章将回顾**描述性统计**的主要方法。它从均值、标准差和计数等方面总结样本，并介绍重要的可视化方法，如直方图、箱线图等。在描述性方法中，我们只试图描述手头的样本，而不推断其来源的更大总体；那将是**推断性统计**的任务。

推断性统计方法使用样本统计量对总体参数进行推断。然而，首先必须介绍/回顾与统计学相关的基本概率概念和概率分布（正态分布和二项分布）。接下来的章节将介绍推断性统计的主要方法，如置信区间和假设检验。它们应用于分类数据和数值数据，从而进行比例、拟合优度、独立性和均值检验。接下来，本书的第二部分将探讨更高级的主题，如方差分析、线性和非线性模型、多元和逻辑回归、树模型、主成分分析、聚类等。

# 2 描述性数据分析

本章回顾**描述性统计**的概念，即从均值、标准差、计数、可视化等方面总结样本。本章不尝试将样本统计量推广到整个总体（**推断性统计**）。

## 2.1 数值数据

我们在前面的导论章节中将数值数据定义为可以用数字描述的定量数据。在本章中，我们回顾此类数据的中心趋势和离散程度的标准度量。除了介绍基本的统计定义外，我们还引入一些新概念，如处理缺失值（NAs）、截尾均值等。

### 2.1.1 样本均值与总体均值

我们从数值样本最标准的中心趋势度量——**均值**（平均值）开始。

对于一个包含*n*个测量值*x*[1], *x*[2], ..., *x*[*n*]的样本，均值定义为：

$$\begin{array}{l} {\overset{―}{x} = \frac{x_{1} + x_{2} + ... + x_{n}}{n} = \frac{\sum\limits_{i = 1}^{n}x_{i}}{n} = \frac{1}{n}\sum\limits_{i = 1}^{n}x_{i}} \end{array}$$(2.1)

计算方法取决于你是处理需要手动输入数组的小型数据集，还是处理数据文件。

首先假设我们只有一个班级学生身高的小数据集，我们想求平均值。Python 数组可以用`[]`定义，但需要导入`numpy`库才能有效地使用数值数组和统计函数。Numpy 数组更适合统计，因为它们是向量化的（加法、减法和许多其他操作会自动逐元素完成），并且拥有丰富的数学函数集。首先定义`np.array()`，然后使用`np.mean`计算均值。结果使用格式规范（如`{:.4f}`）打印，以显示所需的小数位数，而不是完整的 16 位双精度。

```python
 [2]: import numpy as np # numerical library
     x = np.array([69,64,63,73,74,64,66,70,70,68,67])
     xbar = np.mean(x);
     print('xbar = {:.4f} for n = {:d} observations'.format(xbar,len(x)))
```

```
 xbar = 68.0000 for n = 11 observations
```

请注意，如果任何数据缺失并表示为`nan`，均值计算结果将是`nan`。为避免这种情况，我们必须调整命令：

```python
 [4]: x = np.array([69,64,63,73,74,64,66,70,70,68,67,float("nan")])
     xbar = np.mean(x); print('regular mean xbar = {:.4f}'.format(xbar))
     xbar = np.nanmean(x); print('nanmean() xbar = {:.4f}'.format(xbar))
```

```
 regular mean xbar = nan
    nanmean() xbar = 68.0000
```

或者，我们可以计算截尾均值，即去除指定百分比的低端和极端值后的均值。

```python
 [5]: from scipy import stats
     x = np.array([69,64,63,73,74,64,66,70,70,68,67,float("nan")])
     xbar = stats.trim_mean(x,0.1);
     print('trimmed mean xbar = {:.4f}'.format(xbar))
```

```
 trimmed mean xbar = 68.5000
```

接下来，让我们计算数据文件中定义的变量的平均值。我们使用之前用过的 HELPrct 数据文件中的 cesd 抑郁评分：

```python
 [7]: import pandas as pd;   import numpy as np
     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
     mydata = pd.read_csv(url)   # save as mydata file
     print(mydata[['cesd','pcs','mcs']].head(10)) # first 10 lines for 3 vars
     print('\n')

     xbar = np.mean(mydata['cesd']) # data column is referenced as ['cesd']
     print('mean of cesd = {:.4f}'.format(xbar))
```

```
 cesd          pcs          mcs
    0     49   58.413689   25.111990
    1     30   36.036942   26.670307
    2     39   74.806328    6.762923
    3     15   61.931679   43.967880
    4     39   37.345585   21.675755
    5      6   46.475212   55.508991
    6     52   24.515039   21.793024
    7     32   65.138008    9.160530
    8     50   38.270878   22.029678
    9     46   22.610598   36.143761
```

```
 mean of cesd = 32.8477
```

我们也可以使用`np.mean()`函数或`.mean`方法一次性计算多列的均值，如下所示。

```python
 [34]: print('Mean of the two columns using np.mean:')
      print( np.mean(mydata[['cesd', 'mcs']],axis=0) )

      print('\nMean of the two columns .mean():')
      print( mydata[['cesd', 'mcs']].mean() )
```




### 2.1.2 数值分布形状

**直方图**是一种将数值数据分组到区间中的图形表示。区间的宽度可以变化。Y 轴显示每个区间的频率（观测数量）。下面使用高级 `seaborn` 图形库来显示 CPS85 文件中每小时工资的直方图（`kde=True` 在直方图上添加平滑的密度图）：

```python
import pandas as pd;   import numpy as np; import seaborn as sns
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/CPS85.csv"
mydata = pd.read_csv(url)   # save as mydata file
# print(mydata.head())

sns.histplot(data=mydata, x="wage", binwidth=2, kde=True)
# kde adds kernel density estimate smoothing histogram shape
# of the distribution. The binwidth allows varying the number of bins.
```

```
<Axes: xlabel='wage', ylabel='Count'>
```

![工资分布与计数的对比。直方图表示工资分布，水平轴范围从 0 到 45，垂直轴计数范围从 0 到 120。大多数值集中在 0 到 10 之间，在 5 附近达到约 120 计数的峰值。分布超过 15 后急剧减少，超过 30 的计数非常少。一条曲线叠加在直方图上，表明这是一个右偏分布。](img/ufig2_1.jpg)

上面直方图的**形状**表明，大多数小时工的收入低于每小时 10 美元，收入在 20 美元左右的人要少得多，只有一人收入超过 40 美元（一个异常值）。每小时工资的形状向右拖尾——**右偏形状**。右偏分布最常见的例子是收入。大多数人处于较低的收入范围，只有少数人赚很多钱，导致分布向右有一个长而细的尾巴，如下图所示的 2014 年家庭收入分布：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/Income2014.JPG'

page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((550, 300))
```

```
```

![2014 年家庭收入分布图，收入值在水平轴上，频率在垂直轴上。分布呈右偏，大多数家庭收入低于 60,000 美元。标注了关键百分位数：第 10 百分位数为 12,300 美元，中位数为 53,700 美元，第 90 百分位数为 157,500 美元，第 95 百分位数为 206,600 美元。一条曲线叠加在直方图上，说明了收入分布的一般形状。](img/ufig2_2.jpg)

接下来，下面退休年龄数据的直方图有一个更长的左尾——**左偏形状**。大多数人退休年龄在 60 多岁和 70 多岁，但少数人可能在 40 多岁和 50 多岁提前退休。

```python
import pandas as pd;   import numpy as np; import seaborn as sns
x = np.array([69,45,67,52,57,59,65,64,65,65,70,67,67,62,65])
sns.histplot(x)
```

```
<Axes: ylabel='Count'>
```

![数值分布图，水平轴上的值在 45 到 70 之间，垂直轴上的计数范围从 0 到 10。大多数值落在 65 到 70 之间，计数约为 9。45 到 55 范围的计数约为 1 到 2，而 55 到 65 之间的值逐渐增加，在最后一个区间急剧达到峰值。](img/ufig2_3.jpg)

最后，下面的 Python 代码生成**对称**（钟形）的考试分数分布，其左右拖尾程度大致相同。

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

```
<Axes: ylabel='Count'>
```

![数值分布图，水平轴范围从 40 到 100，垂直轴计数范围从 0 到 160。数据对称且呈钟形，在 70 附近达到峰值，计数约为 160。当数值从 70 向 40 和 100 两个方向移动时，计数逐渐减少，表明这是一个以 70 为中心的正态分布。](img/ufig2_4.jpg)

直方图可以帮助我们识别分布的**众数**——分布中的显著峰值。本节中考虑的直方图都只有一个众数（峰值）——**单峰**。具有两个众数的分布称为**双峰**，而具有两个以上众数的分布称为**多峰**，如下图所示：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/UniBiMultiModal.jpg'

page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((600, 300))
```

```
```

![四种不同数据模态的表示，分别标记为单峰、双峰、均匀和多峰。单峰分布显示一个对称钟形的单峰。双峰分布具有两个被山谷隔开的明显峰值。均匀分布的条形在整个范围内高度相对相等，表示分布均匀。多峰分布表现出多个峰值和山谷。每条直方图上都叠加了一条曲线，以突出各自分布的形状。](img/ufig2_5.jpg)




这些模式的定义并非十分严格，但有助于更好地理解数据。例如，班级成绩分布通常是单峰的，只有一个显著的峰值，对应 B 或 B-的分数段。然而，有时会出现两个独立的学生群体，分别对应好成绩和差成绩，并各自形成峰值——即双峰分布。

### 2.1.3 方差与标准差

均值描述了分布的中心，但数据围绕均值的变异性同样重要。在金融领域，投资回报的变异性（*波动性*）衡量其风险。衡量数据围绕均值变异性的标准方法是**标准差**。

定义 $d_{i} = x_{i} - \overset{―}{x},i = 1,2,...,n$ 为数据与总体均值 $\overset{―}{x}$ 的偏差。均值位于数据的中心，因此一些偏差为正，另一些为负；因此，在求和或求平均时它们会相互抵消：

$$\begin{array}{l} {\sum d_{i} = \sum(x_{i} - \overset{―}{x}) = \sum x_{i} - \sum\overset{―}{x} = \overset{―}{x}n - \overset{―}{x}n = 0} \end{array}$$

因此，**样本标准差**对偏差的平方进行平均：

$$\begin{array}{l} {s = \sqrt{\frac{\sum\limits_{i = 1}^{n}(x_{i} - \overset{―}{x})^{2}}{n - 1}}} \end{array}$$(2.2)

**样本方差**就是样本标准差的平方：

$$\begin{array}{l} {s^{2} = \frac{\sum\limits_{i = 1}^{n}(x_{i} - \overset{―}{x})^{2}}{n - 1}} \end{array}$$

除以**自由度** *n* − 1 而非 *n*，确保了样本方差是真实**总体方差**的无偏估计：

$$\begin{array}{l} {\sigma^{2} = \frac{\sum\limits_{i = 1}^{n}(x_{i} - \mu)^{2}}{N}} \end{array}$$

让我们先用之前考虑的成绩列表来说明。注意 Python 中总体标准差与样本标准差计算的区别。

```python
 [ ]: import numpy as np; import pandas as pd
     x = np.array([69,64,63,73,74,64,66,70,70,68,67])

     # this part of the code is FYI ############################
     xbar = np.mean(x)
     d = x - xbar;
     d2 = d**2      # d²
     stdframe = pd.DataFrame({'x':x,'xbar':np.repeat(xbar,len(x)),'d':d,'d2':d2})
     print(stdframe,'\n')
     print('sum of deviations =', np.sum(d), '\n')
     ############################################################################

     s = np.std(x,ddof=1);   # sample standard deviation requires ddof=1!!
     sig = np.std(x);        # population standard deviation (default)
     print('s, sig = ', s, sig)
```

```
 x   xbar      d     d2
    0    69   68.0    1.0    1.0
    1    64   68.0   -4.0   16.0
    2    63   68.0   -5.0   25.0
    3    73   68.0    5.0   25.0
    4    74   68.0    6.0   36.0
    5    64   68.0   -4.0   16.0
    6    66   68.0   -2.0    4.0
    7    70   68.0    2.0    4.0
    8    70   68.0    2.0    4.0
    9    68   68.0    0.0    0.0
    10   67   68.0   -1.0    1.0

    sum of deviations = 0.0

    s, sig =    3.63318042491699 3.4641016151377544
```

现在将其应用于数据文件的一列：

```python
 [24]: import pandas as pd;   import numpy as np
      url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
      mydata = pd.read_csv(url)   # save as mydata file

      s = np.std(mydata['cesd'],ddof=1)   # data column is referenced as ['cesd']
      print('s = {:.4f} '.format(s))
```

```
 s = 12.5145
```

标准差的含义是根据给定的数据分布来定义的。我们将在后面的章节推导出，对于**钟形正态分布**，大约 68%的观测值位于均值的 1 个标准差范围内，95%位于 2 个标准差范围内，99.7%位于 3 个标准差范围内，如下图所示：

```python
 [ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/
      ↪Normal1s2s3s.JPG'

     page = requests.get(url); img = Image.open(BytesIO(page.content));
     img.resize((450, 300))
```

```
 [ ]:
```

![一条钟形曲线说明了正态分布，其各部分对应于与均值的标准差距离。均值标记在中心，两侧分别标出一个、两个和三个标准差。每个范围内的数据百分比被注明：68%在一个标准差内，95%在两个标准差内，99.7%在三个标准差内。超过三个标准差的外部尾部每侧占 0.1%，曲线下面积对称划分。](img/ufig2_6.jpg)

例如，智商分数的分布往往呈钟形，并且通常被设定为均值为 100，标准差为 15。因此：

`均值` ± 1 ⋅ `标准差` = 100 ± 1 ⋅ 15 = (85, 115) 包含 68%的数据。

`均值` ± 2 ⋅ `标准差` = 100 ± 2 ⋅ 15 = (70, 130) 包含 95%的数据。

`均值` ± 3 ⋅ `标准差` = 100 ± 3 ⋅ 15 = (55, 145) 包含 99.7%的数据。

这*仅适用于对称的钟形分布*；然而，概率论中一个通用的切比雪夫定理表明，位于均值 *k* 个标准差范围内的观测值比例至少为 $1 - \frac{1}{k^{2}}$。因此，即使对于高度偏斜的银行账户分布，也保证至少有 $1 - \frac{1}{2^{2}} = 1 - \frac{1}{4} = \frac{3}{4} = 75$ % 的数据位于均值的 2 个标准差范围内。

应当注意，均值、标准差以及任何其他汇总统计量并不能完全描述数据。查看实际的直方图仍然至关重要。例如，下图显示了三个看起来相当不同的分布，但它们都具有相同的均值 0 和标准差 1。使用峰态，我们可以区分第一个图（双峰）和后两个图（单峰）。使用偏度，我们可以区分最后一个图（右偏）和前两个图。

```python
 [ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/
      ↪SameMeanSd3distr.JPG'

     page = requests.get(url); img = Image.open(BytesIO(page.content));
     img.resize((450, 300))
```

```
 [ ]:
```

![三个不同数据分布的表示，沿水平轴从负 3 到 3。第一个直方图在约负 1 和正 1 处显示两个明显的峰值，中间没有数据。第二个直方图表示一个以 0 为中心的对称钟形分布，类似于正态分布。第三个直方图显示一个右偏分布，计数在 0 附近最高，随着数值向 3 增加而逐渐减少。](img/ufig2_7.jpg)

我们之前提到过，标准差与原始观测值的单位相同。例如，如果股票价格以美元给出，标准差也是以美元为单位。然而，如何比较以*不同单位*给出的两个数据集的变异性（例如，股票价格以美元计价 vs. 以比索计价）？类似地，如何比较两只总体价格差异很大的股票的变异性——例如，一只股票以数百美元交易，另一只以美分交易。

为了便于此类比较，定义**变异系数**：

$$\begin{array}{l} {CV = \frac{s}{\overset{―}{x}}100\%} \end{array}$$

样本标准差和均值具有相同的单位，因此一旦相除，就得到一个无量纲的数字，该数字随观测值的量级而缩放。对于较高的 `CV` 值，标准差等于均值的很大百分比，数据波动性非常大；而较低的 `CV`，例如低于 10%，则表明波动性较小。考虑下面两家公司 A 和 B 的股票价格数据：




```
[28]: import numpy as np
      StockA = np.array([1.23,1.50,2.27,0.54,2.40,3.10,5.18])
      StockB = np.array([171,169,182,159,164,175,180,173,176,177])

      Abar = np.mean(StockA); sa = np.std(StockA,ddof=1); CVa = sa/Abar*100;
      print('Company A: ')
      print('Mean = {:.3f}, standard deviation = {:.3f}, CV = {:.3f}'
             .format(Abar,sa,CVa))

      Bbar = np.mean(StockB); sb = np.std(StockB,ddof=1);    CVb = sb/Bbar*100;
      print('Company B: ')
      print('Mean = {:.3f}, standard deviation = {:.3f}, CV = {:.3f}'
             .format(Bbar,sb,CVb))
```

```
Company A:
    Mean = 2.317, standard deviation = 1.518, CV = 65.511
    Company B:
    Mean = 172.600, standard deviation = 7.106, CV = 4.117
```

因此，股票 B 的波动性要小得多。

### 2.1.4 中位数、四分位数与箱线图

**中位数**是**有序**数据的中间值。若不进行排序，这个定义就毫无意义，因此第一步是将数据重新排列成一个有序数组。然后，中位数就是这样一个值：一半的观测值比它大，一半比它小。它也是第 50 百分位数（50%低于它，50%高于它）。如果样本量`n`是奇数，中位数就是有序数组中间的那个观测值。如果`n`是偶数，中位数就是中间两个观测值的平均值。在下面的代码中，我们演示了如何计算小数据集的中位数。请注意，`np.sort()`命令只是为了方便我们查看排序后的列表，而`np.median()`命令会自行排序。

```
[ ]: import numpy as np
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

```
number   of data   points =   7
   sorted   array:    [0    2    3   5   20   99 100]
   xmed =    5.0
   number   of data   points = 6
   sorted   array:    [0 2 3 5 20 99]
   xmed =    4.0
```

中位数最重要的性质是，与均值不同，它**受极端值（异常值）的影响较小**。如果我们在上面的例子中将 100 替换为 1 亿，均值会发生巨大变化，但中位数仍然是 5。

中位数将有序数据分成两半；而四分位数则将每一半再分成两半。**第一四分位数** `Q[1]` 是第 25 百分位数（25%的数据低于此值，75%高于此值）。**第三四分位数** `Q[3]` 是第 75 百分位数（75%低于此值，25%高于此值）。**箱线图**以图形方式表示数据，如下图所示。

```
[ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/BoxPlotdef.
      ↪JPG'

     page = requests.get(url); img = Image.open(BytesIO(page.content));
     img.resize((300, 350))
```

```
[ ]:
```

![箱线图的组成部分。箱体从第一四分位数 Q1 延伸到第三四分位数 Q3，箱内的一条水平线代表中位数。须线从箱体延伸到下须和上须的界限，标记了典型数据的范围。疑似异常值显示为须线之外的单个点。](img/ufig2_8.jpg)

实际的箱体是从`Q[1]`到`Q[3]`，中位数被绘制为箱内的一条线。**四分位距**是箱体的长度：`IQR = Q[3] - Q[1]`。它*包含了中间 50%的数据*，因此也是一种*变异性的度量*。**上须**从`Q[3]`延伸到低于`Q[3] + 1.5 * IQR`的最高观测值。如果没有观测值位于或接近此值，上须可能会明显低于此值。高于上须的观测值被认为是**异常值**，用点或星号表示。类似地，下须从`Q[1]`向下延伸到高于`Q[1] - 1.5 * IQR`的最低数据点（它可能明显高于此值）。低于此值的观测值也是异常值。下图比较了 CPS85 中工资的箱线图和 HELPrct 中 cesd 抑郁评分的箱线图。

```
[ ]: import pandas as pd;   import numpy as np;
     import seaborn as sns; import matplotlib.pyplot as plt;

     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
     HELPrct = pd.read_csv(url)
     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/CPS85.csv"
     CPS85 = pd.read_csv(url)
     fig, axes = plt.subplots(1, 2, figsize=(10, 3), sharey=False)
     sns.boxplot(data=CPS85, x="wage", ax=axes[0])
     sns.boxplot(data=HELPrct, x="cesd", ax=axes[1])
```

```
[ ]: <Axes: xlabel='cesd'>
```

![工资和 c e s d 分布的两个比较。工资的中位数在 10 左右，四分位距大约从 5 到 15。在 20 以上有几个异常值，延伸到大约 45。c e s d 的中位数接近 30，四分位距大约从 20 到 40。与工资相比，c e s d 的须线覆盖了更广的范围，并且在 c e s d 图中没有可见的异常值。](img/ufig2_9.jpg)

`quantile()`函数可用于计算任何百分位数。`Q[1]`是第 25 百分位数，`Q[3]`是第 75 百分位数。下面，我们使用这些值来计算四分位距和须线位置。

```
[ ]: x = CPS85.wage # we can refer to just one variable with dot .wage
     Q1 = np.quantile(x,0.25);
     Q3 = np.quantile(x,0.75);
     IQR = Q3-Q1;
     print('Q1, Q3, IQR, whisker lower bound, whisker upper bound = ',
           Q1, Q3, IQR, Q1-1.5*IQR, Q3+1.5*IQR)
```

```
Q1, Q3, IQR, lower bound, upper bound =   5.25 11.25 6.0 -3.75 20.25
```

工资的箱线图高度偏斜，许多观测值被识别为高于上须（20.25）的异常值。下须本应在-3.75，这低于最低工资值，因此它就停在那个值上。上图右侧的 cesd 箱线图大致对称，没有显示任何异常值。

我们已经分别考虑了均值、中位数和四分位数，但有一种方法可以一次性获得多个变量的完整摘要：

```
[ ]: HELPrct[['cesd','mcs','pcs']].describe()
```

```
[ ]:                 cesd          mcs          pcs
       count   453.000000   453.000000   453.000000
       mean     32.847682    31.676678    48.048542
       std      12.514460    12.839337    10.784603
       min       1.000000     6.762923    14.074291
       25%      25.000000    21.675755    40.384377
       50%      34.000000    28.602417    48.876808
       75%      41.000000    40.941338    56.953285
       max      60.000000    62.175503    74.806328
```

```
[ ]: CPS85[['wage','exper','educ']].describe()
```

```
[ ]:                 wage        exper         educ
       count   534.000000   534.000000   534.000000
       mean      9.024064    17.822097    13.018727
       std       5.139097    12.379710     2.615373
       min       1.000000     0.000000     2.000000
       25%       5.250000     8.000000    12.000000
       50%       7.780000    15.000000    12.000000
       75%      11.250000    26.000000    15.000000
       max      44.500000    55.000000    18.000000
```

工资观测值中最极端的异常值特别大，超过每小时 40 美元。让我们通过引入`.loc[]`数据子集来比较包含和不包含该异常值的样本统计量。

```
[ ]: CPS85new = CPS85.loc[CPS85.wage<30] # select subset of data frame
     print('Original wage summary: \n', CPS85.wage.describe())
     print()
     print('Updated wage summary: \n', CPS85new.wage.describe())
```




```
原始工资摘要：
     count    534.000000
    mean       9.024064
    std        5.139097
    min        1.000000
    25%        5.250000
    50%        7.780000
    75%       11.250000
    max       44.500000
    Name: wage, dtype: float64
```

```
更新后的工资摘要：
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

中位数和四分位数 Q1 与 Q3（因此四分位距 IQR）没有变化。它们是所谓的**稳健统计量**——极端观测值的影响很小。然而，均值和标准差发生了变化（**非稳健统计量**——受极端值影响很大）。原则上，如果观测值像收入那样高度偏斜，中位数和 IQR 是衡量中心和离散程度的更好指标；而对于像智商分数和身高这样更对称的数据，均值和标准差分别是更好的指标。

下图中的中间图表显示，对于对称的钟形数据，均值、中位数和众数重合。右偏数据表明，极端的尾部值将均值向右拉动的程度远大于中位数（稳健）。类似地，对于左偏数据，极端的左尾值将均值向左拉动的程度远大于中位数。

```
[ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/
      ↪MeanMedModeGraph.png'

     page = requests.get(url); img = Image.open(BytesIO(page.content));
     img.resize((600, 250))
```

```
[ ]:
```

![三条钟形曲线分别展示了标记为左偏、对称和右偏的分布。在左偏分布中，众数是最高值，其次是中位数，然后是均值，左侧显示一个尾部。对称分布的均值、中位数和众数在中心对齐。在右偏分布中，众数是最高值，其次是中位数，然后是均值，尾部向右延伸。](img/ufig2_10.jpg)

```
[ ]:
```

## 2.2 分类数据

分类数据，无论是名义型还是有序型，只能在每个类别上进行计数，不能应用均值、中位数和其他数值摘要。

### 2.2.1 表格和条形图

将 `counts()` 方法应用于分类变量会产生类别计数，然后 `plot.bar()` 方法会创建条形图。例如，考虑下图所示的 HELPrct 数据文件中 `substance` 变量的条形图：

```
[ ]: import pandas as pd;   import numpy as np; import seaborn as sns
     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
     mydata = pd.read_csv(url)   # 保存为 mydata 文件

     mytable = mydata['substance'].value_counts()
     print(mytable)
     mytable.plot.bar()
```

```
 alcohol    177
    cocaine    152
    heroin     124
    Name: substance, dtype: int64
```

```
[ ]: <Axes: >
```

![酒精、可卡因和海洛因的计数比较。酒精的计数最高，约为 175，其次是可卡因，约为 150，海洛因的计数最低，接近 125。纵轴代表计数，横轴列出三个类别。条形高度从左到右递减。](img/ufig2_11.jpg)

它显示了每种物质的计数，酒精最高，然后是可卡因，最后是海洛因。`normalize=True` 选项允许将计数转换为比例，这更具信息量。

```
[ ]: mytable = mydata['substance'].value_counts(normalize=True)
     print(mytable)
     mytable.plot.bar()
```

```
 alcohol    0.390728
    cocaine    0.335541
    heroin     0.273731
    Name: substance, dtype: float64
```

```
[ ]: <Axes: >
```

![酒精、可卡因和海洛因的比例。酒精的比例最高，约为 0.38，其次是可卡因，约为 0.34，海洛因约为 0.28。纵轴代表从 0 到 0.4 的比例，横轴列出三个类别。](img/ufig2_12.jpg)

与条形图相同的信息可以用饼图呈现；然而，人眼辨别高度差异的能力远好于辨别角度和面积差异。因此，科学文献中*不*使用饼图。

### 2.2.2 列联表

本节研究两个分类变量之间的关系，从而引出**列联表**。继续上一节关于药物滥用的内容，将无家可归状态加入考虑。`pd.crosstab()` 函数生成带或不带边际的列联表。`plot.bar()` 方法创建堆叠或非堆叠的条形图。

```
[ ]: import pandas as pd;   import numpy as np;
     import seaborn as sns; import matplotlib.pyplot as plt;
     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
     mydata = pd.read_csv(url)   # 保存为 mydata 文件

     O = pd.crosstab(mydata.homeless, mydata.substance, margins=False)
     Om = pd.crosstab(mydata.homeless, mydata.substance, margins=True)
     print(O, '\n')
     print(Om, '\n')

     fig, axes = plt.subplots(1, 2, figsize=(10, 3), sharey=False)
     O.plot.bar(stacked=True,ax=axes[0])
     O.plot.bar(stacked=False,ax=axes[1])
```

```
 substance   alcohol   cocaine   heroin
    homeless
    homeless       103        59        47
    housed          74        93        77
```

```
 substance   alcohol   cocaine   heroin   All
    homeless
    homeless       103        59        47   209
    housed          74        93        77   244
    All            177       152       124   453
```

```
[ ]: <Axes: xlabel='homeless'>
```

![比较了无家可归者和有住所者之间酒精、可卡因和海洛因的使用情况。在左侧图表中，堆叠条形显示每组的总计数达到约 250，其中酒精占比最大，其次是可卡因和海洛因。在右侧图表中，单独的条形代表比例，显示酒精和可卡因是有住所组中最常使用的物质，而海洛因在两组中的比例略低。](img/ufig2_13.jpg)

表中的每个值代表特定变量结果组合出现的次数。例如，有 59 名无家可归的可卡因滥用者和 74 名有住所的酗酒者。边际提供了行和列的总计。例如，酗酒者的总数是 103+74 = 177，有住所患者的总数是 74+93+77 = 244，所有患者的总数是 453。我们还可以创建一个比例表。总体比例是通过将每个条目除以总数得到的：

```
[ ]: pd.crosstab(mydata.homeless, mydata.substance, margins=True,normalize =̺
      ↪'all')
```

```
[ ]: substance    alcohol    cocaine    heroin         All
     homeless
     homeless    0.227373   0.130243   0.103753   0.461369
     housed      0.163355   0.205298   0.169978   0.538631
     All         0.390728   0.335541   0.273731   1.000000
```

例如，有住所的酗酒者占总数的比例是 74/453 = 0.163。类似地，无家可归的可卡因滥用者的比例是 59/453 = 0.13。

研究条件（行和列）比例更具信息量。行比例：

```
[ ]: pd.crosstab(mydata.homeless, mydata.substance, margins=True, normalize =̺
      ↪'index')
```

```
[ ]: substance    alcohol    cocaine    heroin
     homeless
     homeless    0.492823   0.282297   0.224880
     housed      0.303279   0.381148   0.315574
     All         0.390728   0.335541   0.273731
```

输出提供了有住所者和无家可归者的比例细分。例如，所有无家可归者中有 103/209 = 0.493 是酗酒者，59/209 = 0.282 是可卡因滥用者，等等……类似地，所有有住所者中有 74/244 = 0.303 是酗酒者，等等……



列比例：

```
 [ ]: pd.crosstab(mydata.homeless, mydata.substance, margins=True, normalize='columns')
```

```
 [ ]: substance    alcohol    cocaine    heroin        All
     homeless
     homeless    0.581921   0.388158   0.379032   0.461369
     housed      0.418079   0.611842   0.620968   0.538631
```

输出结果提供了按物质分类的比例。例如，所有酗酒者中有 103/177 = 0.582 是无家可归者，而所有可卡因滥用者中有 93/152 = 0.612 是有住所者。请注意，上述条件比例在各组间有所不同，这暗示了关联性。在第 6 章中，将推导出列联表独立性的正式卡方检验。

```
 [ ]:
```

### 2.2.3 跨组比较数值数据

通常，考虑按一个或多个分类变量分组的数值数据至关重要。例如，我们可能想使用`groupby()`来研究按性别划分的抑郁评分。

```
 [ ]: import pandas as pd;   import numpy as np;
     import seaborn as sns; import matplotlib.pyplot as plt;
     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
     mydata = pd.read_csv(url)   # save as mydata file

     mydata.groupby('sex')['cesd'].describe()
```

```
 [ ]:             count       mean          std    min   25%     50%    75%   max
        sex
        female   107.0   36.887850   13.017642   3.0   29.0   38.0   46.5   60.0
        male     346.0   31.598266   12.103318   1.0   24.0   32.5   40.0   58.0
```

我们也可以按分类变量分组展示图形显示，如箱线图、直方图等。

```
 [ ]: sns.boxplot(data=mydata,x='sex',y='cesd')
```

```
 [ ]: <Axes: xlabel='sex', ylabel='cesd'>
```

![比较男性和女性的 c e s d 评分。两种分布的范围相似，大约从 0 到 60。男性的中位数约为 30，而女性略高，接近 35。两组的四分位距相似，男性覆盖约 20 到 40 的评分，女性覆盖 25 到 45。须线延伸至最小值和最大值，两组均未见显著异常值。](img/ufig2_14.jpg)

我们可以按多个分类变量拆分`cesd`——这里是性别和物质，并通过图表的色调表示第二个分类变量：

```
 [ ]: mydata.groupby(['sex','substance'])['cesd'].describe()
```

```
 [ ]:                       count        mean          std   min     25%     50%     75%    max
        sex    substance
        female alcohol      36.0   40.277778    9.808484   21.0   34.25   40.0   47.25   58.0
              cocaine      41.0   32.975610   14.487042    3.0   23.00   35.0   42.00   60.0
              heroin       30.0   38.166667   13.274511    7.0   33.00   39.0   51.00   56.0
        male   alcohol     141.0   32.865248   12.134496    4.0   24.00   33.0   41.00   58.0
              cocaine     111.0   28.108108   12.791582    1.0   18.00   29.0   37.50   55.0
              heroin       94.0   33.819149   10.309159    4.0   27.00   34.5   40.75   55.0
```

```
 [ ]: plt.figure(figsize=(10,3))
     sns.boxplot(data=mydata,x='sex',y='cesd',hue='substance')
```

```
 [ ]: <Axes: xlabel='sex', ylabel='cesd'>
```

![比较男性和女性在三种物质（可卡因、酒精和海洛因）下的 c e s d 评分。每组的评分范围大约从 0 到 60。所有物质的中位数都在 30 到 40 之间，海洛因在两性中的中位数略高于酒精和可卡因。各物质的四分位距相似。在男性酒精组中，c e s d 评分 10 附近可见一个异常值。](img/ufig2_15.jpg)

另一方面，同一图表上的两个直方图会相互重叠，更难区分。最好如下面两图所示分别显示它们。选项`col="sex"`在两列中创建两个图表。

```
 [ ]: sns.displot(mydata, x="cesd", hue="sex")   #
```

```
 [ ]: <seaborn.axisgrid.FacetGrid at 0x7f0a4f3b76a0>
```

![男性和女性的 c e s d 评分分布。c e s d 评分范围从 0 到 60，男性在 c e s d 评分 40 左右计数达到峰值约 50。女性评分较少，计数普遍低于 10，最高计数出现在 30 附近。男性的分布呈钟形，而女性的分布较小，并且在大多数区间与男性分布重叠。](img/ufig2_16.jpg)

```
 [ ]: sns.displot(mydata, x="cesd", col="sex")
```

```
 [ ]: <seaborn.axisgrid.FacetGrid at 0x7f0a1793b520>
```

![男性和女性的 c e s d 评分分布。左侧的男性直方图在 c e s d 评分 40 附近达到峰值约 50 计数，形成对称的钟形分布。右侧的女性直方图总体计数较少，在 c e s d 评分 40 附近达到峰值约 30 计数，形状略扁平且对称性较差。两种分布都覆盖了 0 到 60 的 c e s d 评分范围。](img/ufig2_17.jpg)

分别显示男性和女性的两个直方图的图表更可取。或者，我们可以生成密度图，它是直方图的平滑版本，如下图所示：

```
 [ ]: sns.kdeplot(data=mydata, x="cesd", hue="sex", cut=0, fill=True,
                  common_norm=False, alpha=0.2)
     # alpha provides transparency
```

```
 [ ]: <Axes: xlabel='cesd', ylabel='Density'>
```

![男性和女性的 c e s d 评分分布。两种分布都是单峰的，在评分 40 左右达到峰值。男性分布（蓝色曲线）的扩散略宽，而女性分布（橙色曲线）较窄但中心相似。在 30 到 50 的评分之间，密度显著重叠，在超出这些范围的尾部有细微差异。两条曲线都覆盖了 0 到 60 的 c e s d 评分。](img/ufig2_18.jpg)

在这种情况下，重叠问题不那么严重。

# 3 概率

正如本书路线图中所述，必须发展概率概念才能理解推断统计学。概率是一个至关重要的学科，在医学、生物学、遗传学、工程学、商业、经济学等领域有许多应用。本章介绍基本概念以及概率模拟和贝叶斯定理应用等额外技术。

## 3.1 概率的基本概念

**概率**处理的是**随机过程**，这些过程产生的结果无法提前预测。此类过程最简单的例子是抛硬币或掷骰子，但随机过程适用于更复杂的情况，如股票市场波动、基因突变等。

让我们从**样本空间**开始讨论概率，样本空间是实验所有可能结果的集合。样本空间的任何子集都是一个**事件**。简单事件由样本空间中的一个元素组成。例如，抛两枚硬币的样本空间是`S = {HH, HT, TH, TT}`。上述任何结果都是一个简单事件。一个更一般的事件可能是，比如说，抛出一个正面和一个反面`A = {HT, TH}`。对于等可能的结果，概率可以简单地定义为感兴趣事件中的结果数量与样本空间中简单事件总数的比率。那么，一个正面和一个反面的概率是`P(A) = 2/4 = 1/2`。



更一般地，我们采用频率学派的方法，其中某个结果的概率是如果该过程被观察*无限次*时该结果出现的比例。让我们考虑一个模拟，即大量（当然是有限次数）重复抛掷一枚公平硬币。令 `p̂[n]` 为前 `n` 次抛掷中正面朝上的比例。下图展示了两次公平硬币抛掷的序列。起初，它们差异很大，但随着抛掷次数增加，`p̂[n]` 最终收敛到理论概率 `p = 1/2`。请注意，即使在抛掷了几次，甚至 10 次或 20 次之后，比例仍然波动很大，只有在成千上万次的长期抛掷中，`p̂[n]` 才会稳定在真实的理论概率附近。一个常见的误解是，如果你抛掷一枚公平硬币 10 次或 20 次，正面朝上的比例应该接近一半，但这只有在长期（大数）情况下才能实现。出于同样的原因，如果在赌场赌桌上“红色”连续出现了几次，那么“黑色”出现的可能性并*不会*更大，它们只在长期中趋于平衡！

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

![两条序列在对数尺度（从 10 的 0 次方到 10 的 4 次方）的水平轴和从 0 到 1 的垂直轴上进行比较。在较低的 x 值处，两条线剧烈振荡，显示出显著的变异性，并随着 x 值的增加逐渐稳定，收敛到 0.5 附近。橙色线最初从 1 开始，而蓝色线从 0 开始，两者在 x 值增大时都表现出波动，最终趋于一致。](img/ufig3_1.jpg)

## 3.2 加法规则

如果事件没有共同元素，则它们是**互斥（互不相容）**的。维恩图有助于理解互斥与非互斥事件（集合），如下图所示：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/VennDiagram1.JPG'

page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((400, 300))
```

![两个集合及其交集。第一个图显示了两个分开的圆圈，分别标记为 A 和 B，表示互斥集合。第二个图描绘了重叠的圆圈，标记为 A 和 B，重叠区域被高亮并标记为 P(A ∪ B)，表示两个集合的交集。](img/ufig3_2.jpg)

例如，掷骰子得到奇数（{1,3,5}）与得到偶数（{2,4,6}）是互斥的。然而，掷出小于 3 的数（{1,2}）与掷出偶数（{2,4,6}）则不是互斥的，因为它们共享{2}（交集为{2}）。

给定两个**互斥**事件 `A[1]` 和 `A[2]`，其中一个发生**或**另一个发生的概率由**加法规则**给出：

$$\begin{array}{l} {P(A_{1}\ or\ A_{2}) = P(A_{1}) + P(A_{2})} \end{array}$$(3.1)

例如，从一副标准扑克牌中抽到一张皇后或一张国王的概率是：

$$\begin{array}{l} {P(Q\ or\ K) = P(Q) + P(K) = \frac{4}{52} + \frac{4}{52} = \frac{8}{52} \approx 0.154} \end{array}$$

现在考虑一个非互斥的情况。例如，令事件 `K` 为从一副洗好的牌中随机抽到一张国王（`P(K) = 4/52`），事件 `R` 为从一副牌中随机抽到一张红色牌（`P(R) = 26/52`）。`K` 和 `R` 不是互斥的（红桃 K 和方块 K 在交集中）。如果简单地将概率相加，红桃 K 和方块 K 会被重复计算 `P(K and R) = 2/52`，因此应该减去：

$$\begin{array}{l} {P(K\ or\ R) = P(K) + P(R) - P(K\ and\ R) = \frac{4}{52} + \frac{26}{52} - \frac{2}{52} = \frac{28}{52} = \frac{7}{13}} \end{array}$$

因此，我们得到**一般加法规则**：

给定两个事件 `A[1]` 和 `A[2]`（互斥或不互斥）：

$$\begin{array}{l} {P(A_{1}\ or\ A_{2}) = P(A_{1}) + P(A_{2}) - P(A_{1}\ and\ A_{2})} \end{array}$$(3.2)

在它们互斥的情况下，`P(A[1] and A[2]) = 0`，我们得到简单的加法规则。

这里是另一个与大学生相关的例子。假设 10%的学生主修会计（A），15%主修商科（B），3%是双学位（同时主修 A 和 B）。随机选择一名学生是会计或商科专业的概率是多少？由于存在双学位，这些事件显然不是互斥的，所以

$$\begin{array}{l} {P(A\ or\ B) = P(A) + P(B) - P(A\ and\ B) = .10 + .15 - .03 = .22} \end{array}$$

## 3.3 简单有限概率分布

对于由固定数量结果组成的简单有限样本空间，概率分布就是所有可能结果及其相关概率的表格。例如，对于一枚公平硬币，它就是：

| x | 正面 (H) | 反面 (T) |
| --- | --- | --- |
| p | 0.5 | 0.5 |

硬币不一定是公平的，因此同样有效的概率分布可能是：

| x | 正面 (H) | 反面 (T) |
| --- | --- | --- |
| p | 0.6 | 0.4 |

类似地，公平骰子的分布由下表给出

| x | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| p | 1/6 | 1/6 | 1/6 | 1/6 | 1/6 | 1/6 |

公平的骰子和硬币是**均匀**分布的例子，其中所有结果的可能性相等；不公平的硬币则不是。

掷两个公平骰子时结果之和提供了一个非常有趣的非均匀分布的例子。可能的和由下表给出：

| . | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| 6 | 7 | 8 | 9 | 10 | 11 | 12 |

概率是通过计算在所有 `6 * 6 = 36` 种等可能组合中，得到特定和的方式数量来获得的：

```python
import numpy as np; import pandas as pd
x = np.arange(start=2,stop=13,step=1);
p = np.array([1,2,3,4,5,6,5,4,3,2,1])/36;
df = pd.DataFrame({'x':x, 'p':p}); print(df)
df.index = ["2","3","4","5","6","7","8","9","10","11","12"]
df['p'].plot(kind='bar')
```

```
 x          p
    0     2   0.027778
    1     3   0.055556
    2     4   0.083333
    3     5   0.111111
    4     6   0.138889
    5     7   0.166667
    6     8   0.138889
    7     9   0.111111
    8    10   0.083333
    9    11   0.055556
    10   12   0.027778
```

![水平轴上显示从 2 到 12 的结果概率，垂直轴上的概率范围从 0 到 0.16。分布是对称的，在结果为 7 时达到约 0.16 的峰值，并向两端逐渐减少。结果接近 2 和 12 的概率最低，约为 0.02，数值向中心稳步增加。该图代表了经典的钟形概率分布。](img/ufig3_3.jpg)

要成为有效的概率分布，必须满足以下三个性质：

1.  所有有限结果必须是互斥的。

2.  所有概率都在 0 和 1 之间。

3.  概率之和为 1。

另一个有趣的有限离散分布是*本福特定律*：许多真实数据集中首位（第一个数字）的分布不是均匀的，而是严重右偏。如下图所示，“1”作为首位有效数字出现的频率约为 30%，“2”为 17.6%，“9”则少于 5%。金融数据相当好地遵循这一定律，因此美国国税局（IRS）会将不符合这一定律的纳税申报表标记为可能的欺诈。



```
 [ ]: import numpy as np; import pandas as pd
     x = np.arange(start=1,stop=10,step=1);
     p = np.log(1+1/x)/np.log(10)
     df = pd.DataFrame({'x':x, 'p':p})
     df.index = ["1","2","3","4","5","6","7","8","9"]
     print(df)
     df['p'].plot(kind='bar')
```

```
 x          p
    1   1   0.301030
    2   2   0.176091
    3   3   0.124939
    4   4   0.096910
    5   5   0.079181
    6   6   0.066947
    7   7   0.057992
    8   8   0.051153
    9   9   0.045757
```

```
 [ ]: <Axes: >
```

![水平轴表示 1 到 9 的结果，垂直轴表示概率，范围从 0 到 0.30。分布呈右偏态，结果为 1 时概率最高，接近 0.30。随着结果增大，概率稳步下降，到结果 9 时降至 0.05 以下。](img/ufig3_4.jpg)

## 3.4 事件的补集

事件 *A* 的**补集**（记作 *A^c*）由样本空间中所有不属于 *A* 的结果组成。例如，设事件 *A* 为掷出 1 到 4 中的任意一个，即 *A* = (1, 2, 3, 4)，则 *A*^(*c*) = (5, 6)。注意 $P(A) = \frac{4}{6}$ 且 $P(A^{c}) = \frac{2}{6}$，两者之和为 1。根据上述定义，*A* 和 *A^c* 覆盖了整个样本空间且显然互不相交，因此：

$$\begin{array}{l} {1 = P(S) = P(A\ or\ A^{c}) = P(A) + P(A^{c})\;\Longrightarrow\; P(A) = 1 - P(A^{c})} \end{array}$$

这个简单的代数公式在许多复杂的概率问题中非常有用。有时直接计算事件的概率很困难或不可能，但可以求出其补集的概率，然后用 1 减去它来回答原始问题。

例如，掷两个骰子，点数之和小于或等于 9 的概率是多少？可以直接计数，但使用补集规则更高效：

$$\begin{array}{l} {P(sum \leq 9) = 1 - P(sum \geq 10) = 1 - \frac{6}{36} = \frac{30}{36} = \frac{5}{6}} \end{array}$$

补集规则在后续章节中还有更多应用，但首先需要讨论独立性。

## 3.5 独立性

如果一个事件的发生不影响另一个事件的发生，则随机过程或事件是**独立的**。有时这很明显——一次掷骰子不影响另一次，一次抛硬币不影响另一次。有时则需要研究；例如，研究表明眼睛颜色与性别是独立的，但这起初并不明显。另一方面，保险公司众所周知，年龄和事故率并非独立。更年轻、经验更少、更鲁莽的司机发生事故的频率更高，因此被收取更高的保险费。股票价格逐日之间并非独立，但这种依赖性的本质仍是一个谜。

**独立事件（过程）的乘法法则**指出，两个事件 *A* 和 *B* 同时发生的概率等于它们各自发生概率的乘积：

$$\begin{array}{l} {P(A\ and\ B) = P(A) \cdot P(B)} \end{array}$$(3.3)

例如，约 27%的美国人口拥有蓝眼睛。假设随机独立地选择两个人。两人都有蓝眼睛的概率是：

$$\begin{array}{l} {P(B\ and\ B) = P(B) \cdot P(B) = 0.27 \cdot 0.27 = 0.0729} \end{array}$$

随机选择的两人中至少有一人有蓝眼睛的概率，最好使用补集规则来计算：

$$\begin{array}{l} {P(at\ least\ one\ blue\ eyes) = 1 - P(none) = 1 - P(both\ not\ blue) =} \end{array}$$

$$\begin{array}{l} {= 1 - 0.73 \cdot 0.73 = 0.4671} \end{array}$$

在只有两人的情况下，至少有一人有蓝眼睛的概率本可以直接计算，因为总共只有四种可能 {BB,BN,NB,NN}，其中三种至少有一人有蓝眼睛（尽管你仍需计算三个乘积并求和）。如果我们有三个人，总共有 2³ = 8 种可能 {BBB,BBN,BNB,BNN,NBB,NBN,NNB,NNN}，其中有七种组合至少有一人有蓝眼睛。使用补集规则计算要容易得多。

$$\begin{array}{l} {P(at\ least\ one\ blue\ eyes) = 1 - P(none) = 1 - P(NNN) = 1 - 0.73^{3} = 0.61098} \end{array}$$

最后，对于更多的人，例如 10 人，使用补集规则是唯一的选择：

$$\begin{array}{l} {P(at\ least\ one\ blue\ eyes) = 1 - P(none) = 1 - 0.73^{10} = 0.9570} \end{array}$$

我们将在下一章学习二项分布时，再回到这类问题。

独立性也可用于经典的冗余闹钟问题。假设一个学生有一场非常重要的考试，并设置了两个*独立*的闹钟。每个闹钟正常工作的概率是 0.99（不工作的概率为 1 − 0.99 = 0.01）。那么

$$\begin{array}{l} {P(at\ least\ one\ works) = 1 - P(both\ fail) = 1 - 0.01 \cdot 0.01 = 0.9999} \end{array}$$

因此，至少有一个闹钟工作并让学生醒来的可能性要高得多。

注意，乘法法则常被用作独立性的定义，因此可用于建立独立性。例如，考虑从一副洗匀的牌中随机抽取两张牌。它们是“红桃 K”的概率是

$$\begin{array}{l} {P(Red\ and\ Kings) = \frac{2}{52}} \end{array}$$

同时考虑

$$\begin{array}{l} {P(Red) \cdot P(Kings) = \frac{26}{52} \cdot \frac{4}{52} = \frac{104}{52 \cdot 52} = \frac{2}{52}} \end{array}$$

这些概率相同，因此随机抽取红牌和抽取 K 是独立的，这起初并不明显。

还要注意，我们不应混淆独立事件和互斥事件。将上述与我们之前计算的抽取一张 K**或**一张红牌（*加法法则*）的概率进行比较：

$$\begin{array}{l} {P(K\ or\ R) = P(K) + P(R) - P(K\ and\ R) = \frac{4}{52} + \frac{26}{52} - \frac{2}{52} = \frac{28}{52} = \frac{7}{13}} \end{array}$$

概率 $P(K\ and\ R) = \frac{2}{52} \neq 0$，所以这些事件不是互斥的，但它们是独立的。一个常见的误解是互斥性（互斥事件）和独立性是相同的。相反，对于任何非平凡的互斥事件 *A* 和 *B*，独立性甚至不可能成立。

$$\begin{array}{l} {P(A\ and\ B) = 0 \neq P(A) \cdot P(B)} \end{array}$$

因为 *P*(*A*) 和 *P*(*B*) 不为 0。

### 3.5.0.0.1 *生日问题*

这是概率论中的一个经典问题，它阐释了补集和独立性的概念。假设从普通人群中随机选择 *k* 个人。这 k 个人中至少有两人生日相同的概率是多少？

“至少两人”会产生太多的可能性，但补集（没有人生日相同）则容易追踪得多。

$$\begin{array}{l} {P(at\ least\ two\ same\ bday) = 1 - P(none) = 1 - \frac{365}{365}\frac{364}{365}\frac{363}{365}...\frac{365 - k + 1}{365}} \end{array}$$

要为一般的 *k* 计算它，我们需要一个程序来迭代地计算第一个人“选择”一天的概率，乘以第二个人独立地“选择”与第一天不同的概率，以此类推。迭代计算是必要的，因为计算 365 的幂会很快超过计算机能存储的最大数值。

```
 [ ]: import numpy as np; import pandas as pd
     import matplotlib.pyplot as plt
     kmax = 40;
     kv = np.arange(0,kmax+1)
     pv = np.repeat(1.0,kmax+1)
     for j in range(2, kmax+1):
       pv[j] = pv[j-1]*(365-j+1)/365

     pv = 1 - pv # complement
     df = pd.DataFrame({'class_size':kv, 'probability': pv});
     # print(df)
     plt.plot(kv,pv)
     plt.axhline(y = 0.5, color = 'r', linestyle = '-')
```

```
 [ ]: <matplotlib.lines.Line2D at 0x7eb397a1ee30>
```



![一条曲线表示累积分布，随着水平轴从 0 增加到 40，其值从 0 增加到 0.8。在约 0.5 处画有一条水平线，与曲线在水平值 20 附近相交。该图说明了数值的逐渐累积过程，其中点在 20 左右，此时累积概率达到 0.5。](img/ufig3_5.jpg)

上图表明，这些概率远超我们的直觉预期。对于一个 23 人的班级，概率已超过 50%，而到 40 人时，概率已接近 90%。

## 3.6 条件概率

有时，我们知道某个事件已经发生，这可能会影响我们试图计算的概率——即**条件概率**。例如，考虑掷一个公平骰子，事件为掷出 3 或更小的点数：`A = {1,2,3}`。样本空间为`{1,2…,6}`，且所有结果等可能，因此 $P(A) = \frac{3}{6} = \frac{1}{2}$。但假设有人观看了掷骰子过程并告诉你，不是确切结果，而是出现了一个奇数。将其记为事件 `B = {1, 3, 5}`。这将样本空间更改为更小的*条件样本空间* `B = {1,3,5}`，仍然等可能。因此，更新后的**条件概率** $P(A|B) = \frac{2}{3}$。

注意

$$\begin{array}{l} {P(A|B) = \frac{2}{3} = \frac{\frac{2}{6}}{\frac{3}{6}} = \frac{P(A\ and\ B)}{P(B)}} \end{array}$$

公式

$$\begin{array}{l} {P(A|B) = \frac{P(A\ and\ B)}{P(B)}} \end{array}$$(3.4)

实际上被用作**条件概率的定义**。

一个更实际的例子是，汽车保险公司会考虑一个人的驾驶历史信息（基于过去的历史条件）来评估发生事故的概率。

条件概率也涉及有放回和无放回抽样的计算。如果一个人/物品不能被多次选中，则是**无放回**抽样。相反，如果一个人或物品被放回，则是**有放回**抽样。

例如，先抽到一张 A 再抽到一张 Q 的概率，与抽到两张 A 的概率相比如何？

首先，无放回抽样：

$$\begin{array}{l} {P(Ace\ first\ and\ Queen\ second) = \frac{4}{52} \cdot \frac{4}{51}} \end{array}$$

$$\begin{array}{l} {P(Ace\ first\ and\ Ace\ second) = \frac{4}{52} \cdot \frac{3}{51}} \end{array}$$

其次，有放回抽样：

$$\begin{array}{l} {P(Ace\ first\ and\ Queen\ second) = \frac{4}{52} \cdot \frac{4}{52} = \left( \frac{4}{52} \right)^{2}} \end{array}$$

$$\begin{array}{l} {P(Ace\ first\ and\ Ace\ second) = \frac{4}{52} \cdot \frac{4}{52} = \left( \frac{4}{52} \right)^{2}} \end{array}$$

注意，在无放回抽样中，第二个概率是条件概率，而在有放回抽样中，所有概率都是独立的，实际上相同。

## 3.7 列联表概率

条件概率在列联表的背景下非常有用。

**示例**

考虑一项关于社会阶层和两个品牌 A、B 购买习惯的市场研究。下面显示带有边际值的数据框的代码有点技术性。

|  | 低 | 中 | 高 | 总计 |
| --- | --- | --- | --- | --- |
| 品牌 A | 2 | 22 | 21 | 45 |
| 品牌 B | 24 | 28 | 3 | 55 |
| 总计 | 26 | 50 | 24 | 100 |

```python
import pandas as pd; import numpy as np;
df = pd.DataFrame({})

nr = 2; nc = 3;
O = pd.DataFrame({'Lower':[2,24], 'Middle':[22,28], 'Upper':[21,3]},
                  index= ['Brand A','Brand B'])
print(O)
Om = pd.DataFrame.copy(O)   # creating data frame with margins
Om['Sum'] = O.sum(axis=1);
c = O.sum(axis=0);
Om.loc[len(Om.index)] = c.tolist() + [O.sum().sum()]
print(Om)
```

```
 Lower   Middle   Upper
    Brand A       2       22      21
    Brand B      24       28       3
              Lower   Middle   Upper   Sum
    Brand A       2       22      21    45
    Brand B      24       28       3    55
    2            26       50      24   100
```

我们在前一章已经遇到过基于数据的列联表。这里，我们直接给出了每个列联对中的计数。在这个例子中，例如，有 2 个低阶层的人坚持购买更贵的品牌 A，有 28 个中阶层的人接受不那么花哨的品牌 B。行和列的总计已给出。无论社会阶层如何，偏好品牌 A 的总人数为 2 + 22 + 21 = 45，中阶层的总人数为 22 + 28 = 50。总人数为 100。每个条目除以总人数即得到总体概率。例如：

$$\begin{array}{l} {P(Brand\ B\ and\ Lower) = \frac{24}{100} = 0.24} \end{array}$$

$$\begin{array}{l} {P(Brand\ A\ and\ Middle) = \frac{22}{100} = 0.22} \end{array}$$

上述概率是用**和**连接事件的**联合概率**。另一方面，**边际概率**是每个变量单独的行和列总计概率：

$$\begin{array}{l} {P(Brand\ B) = \frac{55}{100} = 0.55} \end{array}$$

$$\begin{array}{l} {P(Lower) = \frac{26}{100} = 0.26} \end{array}$$

然而，**行和列（条件）概率**信息量更大。

首先，行概率：

$$\begin{array}{l} {P(Lower\ |\ Brand\ A) = \frac{2}{45} = 0.0444} \end{array}$$

$$\begin{array}{l} {P(Middle\ |Brand\ A) = \frac{22}{45} = 0.489} \end{array}$$

列概率：

$$\begin{array}{l} {P(Brand\ A\ |\ Lower) = \frac{2}{26} = 0.0769} \end{array}$$

$$\begin{array}{l} {P(Brand\ A\ |\ Middle) = \frac{22}{50} = 0.44} \end{array}$$

注意，上面交换条件顺序会产生不同的概率 *P*(*L**o**w**e**r* | *B**r**a**n**d* *A*) ≠ *P*(*B**r**a**n**d* *A* | *L**o**w**e**r*)。

概率比值公式也可用于求任何条件概率。例如：

$$\begin{array}{l} {P(Brand\ B\ |\ Upper) = \frac{3}{24} = \frac{\frac{3}{100}}{\frac{24}{100}} = \frac{P(Brand\ B\ and\ Upper)}{P(Upper)} = 0.125} \end{array}$$

答案相同，但计算更繁琐。然而，当未给出完整列联表时，这是必需的。

列联表的主要问题是行和列变量是否相互依赖。让我们比较条件概率和边际概率：

$$\begin{array}{l} {P(Brand\ A\ |\ Lower) = \frac{2}{26} = 0.077} \end{array}$$

$$\begin{array}{l} {P(Brand\ A\ |\ Middle) = \frac{22}{50} = 0.44} \end{array}$$

$$\begin{array}{l} {P(Brand\ A\ |\ Upper) = \frac{21}{24} = 0.875} \end{array}$$

$$\begin{array}{l} {P(Brand\ A) = \frac{45}{100} = 0.45} \end{array}$$

这些概率差异很大，因此行变量（品牌）依赖于列变量（社会阶层）。如果它们接近但不完全相同呢？第 6 章中的卡方检验将回答多接近才足以认为独立。

我们还要检查联合概率是否等于边际概率的乘积：

$$\begin{array}{l} {P(Brand\ A\ and\ Lower)\ ? = ?\ P(Brand\ A) \cdot P(Lower)} \end{array}$$

$$\begin{array}{l} {\frac{2}{100}\ ? = ?\ \frac{45}{100} \cdot \frac{26}{100}\;\Longrightarrow\;} \end{array}$$

$$\begin{array}{l} {\ 0.02\ ? = ?\ 0.45 \cdot 0.26 = 0.117} \end{array}$$

不，不相等，这从另一个角度证明了依赖性。

最后，让我们用列联表说明加法法则。

$$\begin{array}{l} {P(Brand\ A\ or\ Upper) = P(Brand\ A) + P(Upper) - P(Brand\ A\ and\ Upper) =} \end{array}$$

$$\begin{array}{l} {\frac{45}{100} + \frac{24}{100} - \frac{21}{100} = \frac{48}{100}} \end{array}$$

**示例**

现在让我们考虑一个关于性别使用多芬香皂的二乘二列联表的类似问题。此类表格非常常见，将条目称为 *a*、*b*、*c*、*d*，我们可以建立表格并用比值回答任何概率问题，这在下面的 Python 代码中完成：

|  | 男性 | 女性 | 总计 |
| --- | --- | --- | --- |




| 多芬 是 | a=80 | b=120 | a+b=200 |
| 多芬 否 | c=320 | d=480 | c+d=800 |
| 合计 | a+c=400 | b+d=600 | a+b+c+d=1000 |

```
 [ ]: # 多芬香皂的列联表
     import pandas as pd; import numpy as np;
     a = 80;    b = 120;
     c = 320;   d = 480;
     Om = np.matrix( [[a ,b ,a+b],
                     [c ,d ,c+d],
                     [a+c,b+d,a+b+c+d ]]);
     Om = pd.DataFrame(Om,columns=['Male','Female','Sum'],
                       index=['DoveYes','DoveNo','Sum']);   Om
```

```
 [ ]:             Male   Female    Sum
       DoveYes     80      120    200
       DoveNo     320      480    800
       Sum        400      600   1000
```

```
 [ ]: JointMarginal = Om.div(a+b+c+d); JointMarginal
```

```
 [ ]:             Male   Female   Sum
       DoveYes   0.08     0.12   0.2
       DoveNo    0.32     0.48   0.8
       Sum       0.40     0.60   1.0
```

```
 [ ]: print('P(Male | DoveYes) = a/(a+b): ', a/(a+b))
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

```
 P(Male | DoveYes) = a/(a+b): 0.4
    P(Female | DoveNo) = d/(c+d): 0.6
    P(DoveYes | Male) = a/(a+c): 0.2
    P(DoveNo | Female) = d/(b+d): 0.8
```

```
 Dependence check
    Two conditional probabilities and the marginal:
    P(DoveYes | Male) = a/(a+c): 0.2
    P(DoveYes | Female) = b/(b+d): 0.2
    P(DoveYes) = (a+b)/(a+b+c+d): 0.2
```

```
 Join probability vs. product of marginal ones
    P(DoveYes and Male) = a/(a+b+c+d): 0.08
    P(DoveYes)=(a+b)/(a+b+c+d): 0.2
    P(Male)=(a+c)/(a+b+c+d): 0.4
    P(DoveYes) * P(Male) = (a+b)/(a+b+c+d)*(a+c)/(a+b+c+d):     0.08
```

独立性检验表明，性别与多芬香皂的使用是相互独立的。

我们也可以用加法法则来说明。例如：

$$\begin{array}{l} {P(DoveYes\ or\ Male) = P(DoveYes) + P(Male) - P(DoveYes\ and\ Male)} \end{array}$$

```
 [ ]: print('P(DoveYes or Male) = (a+b)/(a+b+c+d) + (a+c)/(a+b+c+d) - a/(a+b+c+d) :',
      ' ',

            (a+b)/(a+b+c+d),' + ',(a+c)/(a+b+c+d),' - ',a/(a+b+c+d),' = ',
            np.round((a+b)/(a+b+c+d) + (a+c)/(a+b+c+d) - a/(a+b+c+d),2) )
```

```
 P(DoveYes or Male) = (a+b)/(a+b+c+d) + (a+c)/(a+b+c+d) - a/(a+b+c+d) :   0.2   +
    0.4 - 0.08 = 0.52
```

## 示例

在下一个问题中，我们考虑一个类似的二乘二列联表，用于评估一种新的扫描技术检测肌肉撕裂的效果，并与“金标准”（可以是标准扫描或手术）进行比较。此外，我们还将介绍这类问题的标准术语。

|  | 有撕裂 | 无撕裂 | 合计 |
| --- | --- | --- | --- |
| 检测阳性 | a=47 (真阳性) | b=5 (假阳性) | a+b=52 (总阳性) |
| 检测阴性 | c=2 (假阴性) | d=46 (真阴性) | c+d=48 (总阴性) |
| 合计 | a+c=49 (总患病) | b+d=51 (总未患病) | a+b+c+d=100 (总计) |

金标准（“真实情况”）位于列，新检测结果位于行，尽管顺序无关紧要——只需保持一致即可。表格显示了标准术语。患有该疾病且检测呈阳性的患者称为**真阳性**，检测呈阴性的患者称为**假阴性**。未患该疾病但检测呈阳性的患者称为**假阳性**，检测呈阴性的患者称为**真阴性**。行合计分别给出了阳性和阴性检测的总数，而列合计给出了患病和未患病患者的总数。右下角还有总计。首先，下面的代码设置了列联表，并通过将每个条目除以总计 100 来计算总体概率：

```
 [ ]: import pandas as pd; import numpy as np; import matplotlib.pyplot as plt
     a =   47;   # true positive
     b =    5;   # false positive
     c =    2;   # false negative
     d =   46;   # true negative
     Om = np.matrix( [[a ,b ,a+b],
                     [c ,d ,c+d],
                     [a+c,b+d,a+b+c+d ]]);
     Om = pd.DataFrame(Om,columns=['Had Tear','No Tear','Sum'],
                       index=['Test Positive','Test Negative','Sum']); Om
```

```
 [ ]:                   Had Tear   No Tear   Sum
       Test Positive         47         5    52
       Test Negative          2        46    48
       Sum                   49        51   100
```

```
 [ ]: JointMarginal = Om.div(a+b+c+d); JointMarginal
```

```
 [ ]:                   Had Tear   No Tear    Sum
       Test Positive       0.47      0.05   0.52
       Test Negative       0.02      0.46   0.48
       Sum                 0.49      0.51   1.00
```

这给出了以下*联合*概率：

$$\begin{array}{l} {P(has\ tear\ and\ test\ positive) = \frac{47}{100} = 0.47} \end{array}$$

$$\begin{array}{l} {P(has\ tear\ and\ test\ negative) = \frac{2}{100} = 0.02} \end{array}$$

$$\begin{array}{l} {P(no\ tear\ and\ test\ positive) = \frac{5}{100} = 0.05} \end{array}$$

$$\begin{array}{l} {P(no\ tear\ and\ test\ negative) = \frac{46}{100} = 0.46} \end{array}$$

*边缘*概率：

$$\begin{array}{l} {P(has\ tear) = \frac{49}{100} = 0.49} \end{array}$$

$$\begin{array}{l} {P(no\ tear) = \frac{51}{100} = 0.51} \end{array}$$

$$\begin{array}{l} {P(test\ positive) = \frac{52}{100} = 0.52} \end{array}$$

$$\begin{array}{l} {P(test\ negative) = \frac{48}{100} = 0.48} \end{array}$$

接下来，我们使用新的检测术语来设置行概率。

首先，**阳性预测值**是指检测呈阳性的人确实患有该疾病的概率 *P*(*h**a**s* *t**e**a**r*|*t**e**s**t* *p**o**s**i**t**i**v**e*)。

```
 [ ]: print('\nPos Predict Value =   a/(a+b) = ',a,'/',a+b,' = ', a/(a+b))
```

```
 Pos Predict Value = a/(a+b) =   47 / 52   =0.9038461538461539
```

接近 100%的高阳性预测值对于一项有用的检测至关重要。接近 50/50 的值则表明检测无用（无信息量）。

类似地，**阴性预测值**是指检测呈阴性的人确实没有患病的概率 *P*(*n**o* *t**e**a**r*|*t**e**s**t* *n**e**g**a**t**i**v**e*)。

```
 [ ]: print('Neg Predict Value = d/(c+d) = ',d,'/',c+d,' = ', d/(c+d))
```

```
 Neg Predict Value = d/(c+d) =   46 / 48   = 0.9583333333333334
```

现在考虑列比例。

**灵敏度**（真阳性率）是指患有该疾病的人检测呈阳性的概率 *P*(*t**e**s**t* *p**o**s**i**t**i**v**e*|*h**a**s* *t**e**a**r*)。

```
 [ ]: print('Sensitivity =   a/(a+c) = ',a,'/',a+c,' = ', a/(a+c))
```

```
 Sensitivity =   a/(a+c) =   47 / 49   = 0.9591836734693877
```

**特异度**（真阴性率）是指未患该疾病的人检测呈阴性的概率 *P*(*t**e**s**t* *n**e**g**a**t**i**v**e*|*n**o* *t**e**a**r*)。

```
 [ ]: print('Specificity =   d/(b+d) = ',d,'/',b+d,' = ',d/(b+d))
```

```
 Specificity =   d/(b+d) =   46 / 51   = 0.9019607843137255
```

最后，检测的总体准确度定义为正确结果的比例：

```
 [ ]: print('P(Correct Test) =   (a+d)/(a+b+c+d) = (',a,'+',d,')/',a+b+c+d,' =',
      ' ',(a+d)/(a+b+c+d))
```

```
 P(Correct Test) =   (a+d)/(a+b+c+d) = (47 + 46 )/ 100   =   0.93
```




我们可以将上述所有 Python 步骤总结为一个函数。

```python
def ProbabilityTable22(a,b,c,d,rnames,cnames):
    import pandas as pd; import numpy as np;

    Om = np.matrix( [[a ,b ,a+b],
                     [c ,d ,c+d],
                     [a+c,b+d,a+b+c+d ]]);
    Om = pd.DataFrame(Om,columns=[cnames[0],cnames[1],'Sum'],
                      index =[rnames[0],rnames[1],'Sum']);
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

```
 Had Tear   No Tear   Sum
    Test Positive         47         5    52
    Test Negative          2        46    48
    Sum                   49        51   100

    Joint and Marginal Probabilities:

                    Had Tear   No Tear  Sum
    Test Positive      0.47      0.05 0.52
    Test Negative      0.02      0.46 0.48
    Sum                0.49      0.51 1.00

    Pos Predict Value = P(Had Tear|Test Positive) = a/(a+b) = 47/52 = 0.9038

    Neg Predict Value = P(No Tear|Test Negative) = d/(c+d) = 46/48 = 0.9583

    Sensitivity = P(Test Positive|Had Tear) = a/(a+c) = 47/49 = 0.9592

    Specificity = P(Test Negative|No Tear) = d/(b+d) = 46/51 = 0.9020

    P(Correct Test) =   (a+d)/(a+b+c+d) = 93/100 = 0.9300
```

**示例**

在之前关于肌肉撕裂诊断新扫描的问题中，有和没有肌肉撕裂的患者数量大致相同。然而，有时我们是在检测一种罕见的疾病/感染。例如，对于下面的传染病数据，我们应用相同的函数来计算所有概率。

|  | 有感染 | 无感染 | 总计 |
| --- | --- | --- | --- |
| 检测阳性 | a=90 (真阳性) | b=625 (假阳性) | a+b=715 (总阳性) |
| 检测阴性 | c=10 (假阴性) | d=2575 (真阴性) | c+d=2585 (总阴性) |
| 总计 | a+c=100 (总患病) | b+d=3200 (总未患病) | a+b+c+d=3300 (总计) |

```python
ProbabilityTable22(a=90,b=625,c=10,d=2575,rnames=['Test Positive','Test Negative'],
                   cnames=['Has Infection','No Infection'])
```

```
 Has Infection   No Infection    Sum
    Test Positive              90            625    715
    Test Negative              10           2575   2585
    Sum                       100           3200   3300

    Joint and Marginal Probabilities:

                    Has Infection   No Infection    Sum
    Test Positive         0.0273         0.1894 0.2167
    Test Negative         0.0030         0.7803 0.7833
    Sum                   0.0303         0.9697 1.0000

    Pos Predict Value = P(Has Infection|Test Positive) = a/(a+b) = 90/715 =0.1259

    Neg Predict Value = P(No Infection|Test Negative) = d/(c+d) = 2575/2585 = 0.9961

    Sensitivity = P(Test Positive|Has Infection) = a/(a+c) = 90/100 = 0.9000

    Specificity = P(Test Negative|No Infection) = d/(b+d) = 2575/3200 = 0.8047

    P(Correct Test) =   (a+d)/(a+b+c+d) = 2665/3300 = 0.8076
```

特异性和灵敏度都相当高，但阳性预测值非常低。这并不一定使检测无效，而是因为感染的**患病率**很低——人群中患病者的比例在此仅为约 3%。可能需要对阳性病例进行复检，或者如果可能的话，专注于患病率更高的人群亚组。

**示例**

这里是另一个实际应用。一家公司推出了一种新的测谎仪，并向警察局、联邦调查局等进行宣传。以下是在 100 人中进行测试的结果，这些人被大致平均分为说谎者和未说谎者。

```python
ProbabilityTable22(a=44,b=16,c=8,d=32,rnames=['Test Positive','Test Negative'],
                   cnames=['Lied','Not Lied'])
```

```
 Lied    Not Lied   Sum
    Test Positive     44          16    60
    Test Negative      8          32    40
    Sum               52          48   100

    Joint and Marginal Probabilities:

                     Lied   Not Lied Sum
    Test Positive   0.44       0.16 0.6
    Test Negative   0.08       0.32 0.4
    Sum             0.52       0.48 1.0

    Pos Predict Value = P(Lied|Test Positive) = a/(a+b) = 44/60 = 0.7333

    Neg Predict Value = P(Not Lied|Test Negative) = d/(c+d) = 32/40 = 0.8000

    Sensitivity = P(Test Positive|Lied) = a/(a+c) = 44/52 = 0.8462

    Specificity = P(Test Negative|Not Lied) = d/(b+d) = 32/48 = 0.6667

    P(Correct Test) =   (a+d)/(a+b+c+d) = 76/100 = 0.7600
```

总体而言，这并不十分令人印象深刻，但你必须将其与竞争对手进行比较。

## 3.8 一般乘法法则与树状图

之前给出的条件概率定义

$$P(A|B) = \frac{P(A\ and\ B)}{P(B)}$$

可以用来简单地求解联合概率 `P(A and B)`，从而得到**一般乘法法则**：

$$P(A\ and\ B) = P(A|B) \cdot P(B) = P(B) \cdot P(A|B)$$ (3.5)

对于独立事件，条件概率与原始概率相同 `P(A|B) = P(A)`，因此我们再次得到独立事件乘法法则 `P(A and B) = P(A) \cdot P(B)`。

虽然有些冗余，但一般乘法法则可以用肌肉撕裂的例子来说明：

|  | 有撕裂 | 无撕裂 | 总计 |
| --- | --- | --- | --- |
| 检测阳性 | a=47 (真阳性) | b=5 (假阳性) | a+b=52 (总阳性) |
| 检测阴性 | c=2 (假阴性) | d=46 (真阴性) | c+d=48 (总阴性) |
| 总计 | a+c=49 (总患病) | b+d=51 (总未患病) | a+b+c+d=100 (总计) |

$$P(test\ positive\ and\ has\ tear) = P(\ has\ tear) \cdot P(test\ positive\ |\ has\ tear)$$

$$\frac{a}{a + b + c + d} = \frac{a + c}{a + b + c + d} \cdot \frac{a}{a + c}$$

$$\frac{47}{100} = \frac{49}{100} \cdot \frac{47}{49}$$

$$0.47 = 0.49 \cdot 0.959$$

**树状图**有助于根据数据的条件结构来组织结果及其概率。当过程按顺序发生且每个过程都以其前驱过程为条件时，它们最为有用。让我们首先用树状图表示一个传染病的例子。首先，让我们回顾一下下面的设置。

|  | 有感染 | 无感染 | 总计 |
| --- | --- | --- | --- |
| 检测阳性 | a=90 (真阳性) | b=625 (假阳性) | a+b=715 (总阳性) |
| 检测阴性 | c=10 (假阴性) | d=2575 (真阴性) | c+d=2585 (总阴性) |
| 总计 | a+c=100 (总患病) | b+d=3200 (总未患病) | a+b+c+d=3300 (总计) |

实际上，我们通常没有完整的列联表，而是知道疾病的总体发病率：

$$P(has\ infection) = \frac{a + c}{a + b + c + d} = \frac{100}{3300} = 0.0303$$

以及制造商提供的灵敏度和特异性：

$$Sensitivity = P(test\ positive|has\ infection) = \frac{90}{100}$$



$$\begin{array}{l} {特异性 = P(检测阴性|未感染) = \frac{2575}{3200} = 0.8047} \end{array}$$

仅基于以上信息，可以构建如下概率树：

```
 [ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main//
      ↪TreeInfect1.JPG'

     page = requests.get(url); img = Image.open(BytesIO(page.content));
       img.resize((600, 320))
```

```
 [ ]:
```

![一棵决策树展示了感染检测的结果。从根节点开始，感染的概率为 0.0303，分支为检测阳性概率 0.9 和检测阴性概率 0.1。由此得出真阳性概率为 0.02727，假阴性概率为 0.00303。未感染的概率为 0.9697，分支为检测阳性概率 0.1953 和检测阴性概率 0.8047。由此得出假阳性概率为 0.1894，真阴性概率为 0.7803。每个分支都显示了计算过程。](img/ufig3_6.jpg)

一棵树从根节点开始。下一层给出感染或未感染的边缘概率（总和为 1）。下一列给出在给定前一分支（感染状态）下检测阳性或阴性的条件概率（使用给定的灵敏度和特异性以及互补定律）。最后，最后一列列出联合概率，即边缘概率与条件概率的乘积：

$$\begin{array}{l} {P(感染且检测阳性) =} \end{array}$$

$$\begin{array}{l} {P(感染) \cdot P(检测阳性|感染) = 0.0303 \cdot 0.9 = 0.02727} \end{array}$$

$$\begin{array}{l} {P(感染且检测阴性) =} \end{array}$$

$$\begin{array}{l} {P(感染) \cdot P(检测阴性|感染) = 0.0303 \cdot 0.1 = 0.00303} \end{array}$$

$$\begin{array}{l} {P(未感染且检测阳性) =} \end{array}$$

$$\begin{array}{l} {P(未感染) \cdot P(检测阳性|未感染) = 0.9697 \cdot 0.19531 = 0.18939} \end{array}$$

$$\begin{array}{l} {P(未感染且检测阴性) =} \end{array}$$

$$\begin{array}{l} {P(未感染) \cdot P(检测阴性|未感染) = 0.9697 \cdot 0.80469 = 0.7803} \end{array}$$

将其与原始的联合概率和边缘概率表进行比较，我们发现得到了相同的结果。

更重要的是，概率树可用于求反向条件概率 `P(感染 | 检测阳性)` - 阳性预测值 和 `P(未感染 | 检测阴性)` - 阴性预测值。

**贝叶斯定理**交换了条件：

$$\begin{array}{l} {P(感染|检测阳性) = \frac{P(感染\ \ 且\ \ 检测阳性)}{P(检测阳性)} =} \end{array}$$

$$\begin{array}{l} \frac{P(感染) \cdot P(检测阳性|感染)}{P(感染) \cdot P(检测阳性|感染) + P(未感染) \cdot P(检测阳性|未感染)} \end{array}$$

根据上面的树，我们得到阳性预测值：

$$\begin{array}{l} {P(感染|检测阳性) = \frac{0.0303 \cdot 0.9}{0.0303 \cdot 0.9 + 0.9697 \cdot 0.19531} = 0.12587} \end{array}$$

阴性预测值：

$$\begin{array}{l} {P(未感染|检测阴性) = \frac{0.9697 \cdot 0.80469}{0.9697 \cdot 0.80469 + 0.0303 \cdot 0.1} = 0.99613} \end{array}$$

这些正是我们之前得到的条件概率。

```
 [ ]:
```

**示例**

让我们考虑一个更现实的传染病问题，其中未给出列联表。假设一家制造商生产了一种新的传染病检测方法，该病的患病率为 0.05（`P(随机选择的人患有该病)=0.05`）。此外，制造商声称他们的检测方法灵敏度为 `P(检测阳性 | 感染) = 0.91`，特异性为 `P(检测阴性 | 未感染) = 0.84`。请注意，这种表述适用于任何新的检测扫描或设备；例如，我们可以评估新的报警系统、测谎仪测试等的有效性。请注意，给出条件概率的另一种方式是说假阴性率为 9%，假阳性率为 16%。基于这些信息，我们可以创建下图所示的树：

```
 [ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main//
      ↪TreeInfect2.JPG'

     page = requests.get(url); img = Image.open(BytesIO(page.content)); img.
      ↪resize((600, 320))
```

```
 [ ]:
```

![一棵决策树展示了感染检测结果的概率。从根节点开始，感染的概率为 0.05，分支为检测阳性概率 0.91 和检测阴性概率 0.09。由此得出真阳性概率为 0.0455，假阴性概率为 0.0045。未感染的概率为 0.95，分支为检测阳性概率 0.16 和检测阴性概率 0.84，由此得出假阳性概率为 0.152，真阴性概率为 0.798。每个决策节点都显示了计算过程。](img/ufig3_7.jpg)

**贝叶斯定理**给出：

$$\begin{array}{l} {P(感染|检测阳性) = \frac{P(感染\ \ 且\ \ 检测阳性)}{P(检测阳性)} =} \end{array}$$

$$\begin{array}{l} \frac{P(感染) \cdot P(检测阳性|感染)}{P(感染) \cdot P(检测阳性|感染) + P(未感染) \cdot P(检测阳性|未感染)} \end{array}$$

根据树，我们得到阳性预测值：

$$\begin{array}{l} {P(感染|检测阳性) = \frac{0.05 \cdot 0.91}{0.05 \cdot 0.91 + 0.95 \cdot 0.16} = 0.23038} \end{array}$$

类似地，阴性预测值为：

$$\begin{array}{l} {P(未感染|检测阴性) = \frac{0.95 \cdot 0.84}{0.95 \cdot 0.84 + 0.05 \cdot 0.09} = 0.99439} \end{array}$$

由于患病率低，阳性预测值再次偏低。

**示例**

条件树和贝叶斯定理有许多应用。在这个例子中，我们研究一个质量控制的商业应用。假设一家计算机制造商从 A、B、C 三家公司购买计算机芯片，其供应份额和缺陷百分比如下表所示。如果一台计算机因芯片缺陷被退回，它来自每家公司的可能性有多大？

| . | 公司 A | 公司 B | 公司 C |
| --- | --- | --- | --- |
| 供应份额 % | 30 | 50 | 20 |
| 缺陷率 % | 4 | 3 | 5 |

基于供应份额百分比，创建了下面概率树的主要分支，缺陷百分比是每个供应商的条件概率。

```
 [ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main//
      ↪TreeFirmChips.JPG'

     page = requests.get(url); img = Image.open(BytesIO(page.content));
       img.resize((600, 400))
```

```
 [ ]:
```

![一棵决策树显示了由三家公司 A、B 和 C 供应的缺陷和非缺陷芯片的概率分布。](img/ufig3_8.jpg) <details id="kufig3_8"><summary>无编号图 1 的详细描述</summary>

公司 A 有 30%的供应概率，分支为缺陷率 4%和非缺陷率 96%，得出概率分别为 0.012 和 0.288。公司 B 供应 50%，缺陷率 3%，非缺陷率 97%，得出概率分别为 0.015 和 0.485。公司 C 供应 20%，缺陷率 5%，非缺陷率 95%，得出概率分别为 0.01 和 0.19。所有结果都显示了计算过程。</details>

**贝叶斯定理**给出：

$$\begin{array}{l} {P(公司 A|缺陷) = \frac{P(公司 A\ \ 且\ \ 缺陷)}{P(缺陷)} =} \end{array}$$

$$\begin{array}{l} \frac{P(公司 A) \cdot P(缺陷|公司 A)}{P(A) \cdot P(缺陷|A) + P(B) \cdot P(缺陷|B) + P(C) \cdot P(缺陷|C)} \end{array}$$

根据树，我们得到：

$$\begin{array}{l} {P(公司 A|缺陷) = \frac{0.30 \cdot 0.04}{0.30 \cdot 0.04 + 0.50 \cdot 0.03 + 0.20 \cdot 0.05} = 0.3243} \end{array}$$



类似地，对于公司 B 和公司 C：

$$\begin{array}{l} {P(Firm\ B|defective) = \frac{0.50 \cdot 0.03}{0.30 \cdot 0.04 + 0.50 \cdot 0.03 + 0.20 \cdot 0.05} = 0.4054} \end{array}$$

$$\begin{array}{l} {P(Firm\ C|defective) = \frac{0.20 \cdot 0.05}{0.30 \cdot 0.04 + 0.50 \cdot 0.03 + 0.20 \cdot 0.05} = 0.2703} \end{array}$$

考虑到芯片有缺陷，它最有可能来自公司 B，这或许有些令人惊讶，尽管他们的缺陷率是最低的。然而，他们供应的芯片数量远超其他公司，占 50%，而另外两家公司分别占 30%和 20%。

## 3.9 概率分布的期望值

我们之前将简单的有限概率分布定义为一个包含所有可能结果及其相关概率的表格。在上一章中，我们研究了第 2 章中数据的中心和离散程度度量。在本节中，我们将介绍概率分布的此类度量。

**示例**

考虑一个在赌场轮盘上下注 10 美元押单个数字（例如 27，但具体是哪个数字并不重要）的例子。轮盘上有 38 个等可能的槽位。你最有可能输掉赌注，概率为$\frac{37}{38}$。在不太可能赢的情况下，概率为$\frac{1}{38}$，净收益为 350 美元。因此，概率分布为：

| 赔付 | −10 | 350 |
| --- | --- | --- |
| 概率 | $\frac{37}{38}$ | $\frac{1}{38}$ |

假设你下注 100 次。你预计平均会赢$\$ 350 \cdot 100 \cdot \frac{1}{38} = \$ 921.05$，输掉$\$ 10 \cdot 100 \cdot \frac{37}{38} = \$ 973.68$，净预期收益为−$52.63。每局游戏，这相当于$\frac{- \$ 52.63}{100} = - \$ 0.53$美元的损失。请注意，你不可能在一局游戏中就损失这个金额，大多数时候你会输掉你的 10 美元赌注，偶尔会赢 350 美元。然而，在 100 局游戏中，平均而言，你预计每局会损失这个金额。请注意，这个金额不取决于你下注的次数：

$$\begin{array}{l} {\frac{\$ 350 \cdot 100 \cdot \frac{1}{38} - \$ 10 \cdot 100 \cdot \frac{37}{38}}{100} = \$ 350 \cdot \frac{1}{38} - \$ 10 \cdot \frac{37}{38}} \end{array}$$

因此，我们得到了**概率分布的期望值**的定义：

$$\begin{array}{l} {\mu = E(X) = \sum\limits_{i = 1}^{n}x_{i} \cdot P(X = x_{i}) =} \end{array}$$

$$\begin{array}{l} {x_{1} \cdot P(X = x_{1}) + x_{2} \cdot P(X = x_{2}) + ... + x_{n} \cdot P(X = x_{n})} \end{array}$$

它是可能结果的加权和，权重为相应的概率（位于 x 值处的概率权重的质心）。

数据集的标准差在第 2 章中使用与均值的偏差平方来定义：$s = \sqrt{\frac{\sum{(x_{i} - \overline{x})^{2}}}{n - 1}}$。类似地，**概率分布标准差**使用与期望值的偏差平方来定义：

$$\begin{array}{l} {\sigma = \sqrt{\sum\limits_{i = 1}^{n}(x_{i} - \mu)^{2} \cdot P(X = x_{i})} =} \end{array}$$

$$\begin{array}{l} \sqrt{(x_{1} - \mu)^{2} \cdot P(X = x_{1}) + ... + (x_{n} - \mu)^{2} \cdot P(X = x_{n})} \end{array}$$

**方差**是标准差的平方：

$$\begin{array}{l} {\sigma^{2} = \sum\limits_{i = 1}^{n}(x_{i} - \mu)^{2} \cdot P(X = x_{i}) =} \end{array}$$

$$\begin{array}{l} {(x_{1} - \mu)^{2} \cdot P(X = x_{1}) + ... + (x_{n} - \mu)^{2} \cdot P(X = x_{n})} \end{array}$$

对于轮盘概率分布，我们得到：

```python
import numpy as np
x = np.array([-10,350])
p = np.array([37/38,1/38])
mu = np.sum(x*p); sig = np.sqrt(np.sum((x-mu)**2*p));
print('Expected Value = {:.3f}, Standard Deviation = {:.3f}'.format(mu,sig))
print('mu +- 2sig = {:.3f}, {:.3f}'.format(mu-2*sig, mu+2*sig))
```

```
Expected Value = -0.526, Standard Deviation = 57.626
mu +- 2sig = -115.779, 114.726
```

$$\begin{array}{l} {\mu = E = - 10 \cdot 0.974 + 350 \cdot 0.026 = - 0.526} \end{array}$$

$$\begin{array}{l} {\sigma = \sqrt{( - 10 - 0.526)^{2} \cdot 0.974 + (350 - 0.526)^{2} \cdot 0.026} = 57.626} \end{array}$$

在上面的 Python 代码中，包含了期望值加减 2 倍标准差的范围，以说明最可能结果的离散程度。

**示例**

在保险的背景下，期望值是指公司预计支付给客户的平均金额。它是风险管理中的一个关键概念，用于确定保险费的定价。

考虑一份每年保费为 800 美元的汽车保险，用于承保事故。根据历史数据，使用以下概率和相应的赔付：

|  | 无事故 | 一次事故 | 两次事故 |
| --- | --- | --- | --- |
| 赔付 | 0 | 5000 | 10000 |
| 概率 | 0.96 | 0.03 | 0.01 |

```python
import numpy as np
x = np.array([0   , 5000,    10000])
p = np.array([0.96, 0.03,     0.01])
mu = np.sum(x*p);   sig = np.sqrt(np.sum((x-mu)**2*p));
print('Expected Value = {:.3f}, Standard Deviation = {:.3f}'.format(mu,sig))
print('mu +- 2sig = {:.3f}, {:.3f}'.format(mu-2*sig, mu+2*sig))
```

```
Expected Value = 250.000, Standard Deviation = 1299.038
mu +- 2sig = -2348.076, 2848.076
```

因此，在这个例子中，保险公司的期望值是 250 美元——每份保单的平均预期赔付。此信息对于做出关于保费水平的商业决策非常有用，需要考虑管理成本、利润率等因素。任何给定时期的实际赔付会有所不同，但平均到许多保单上，它提供了一种风险度量。

# 4 概率分布

## 4.1 概率分布

有许多重要的概率分布，在工程、生物学、医学、金融等领域有广泛应用。本章仅考虑统计学中重要的几种分布。

我们已经在第 3 章中研究了简单的有限概率分布。例如，下表回顾了保险公司的赔付分布。

| 表 | 无事故 | 一次事故 | 两次事故 |
| --- | --- | --- | --- |
| 赔付 | 0 | 5000 | 10000 |
| 概率 | 0.96 | 0.03 | 0.01 |

以上是**离散随机变量**的一个例子，它具有有限个不同的值，每个值被赋予特定的概率。更一般地，离散概率分布可以具有**可数无限**个结果。唯一的要求是：

1.  对于样本空间*S*中的每个事件*s*，0 ≤ *p*(*s*) ≤ 1

2.  $\sum\limits_{s \in S}p(s) = 1$

另一方面，**连续随机变量**可以在给定范围内取任何值。它通常与身高、体重、时间、温度、距离等测量值相关。与离散随机变量不同，连续随机变量具有不可数无限个可能结果。任何实数范围都包含无限多个值，因此任何特定值的概率为 0。相反，使用连续概率分布函数下的面积来计算概率。连续概率分布函数的两个要求是：

1.  对于所有 x，0 ≤ *f*(*x*) ≤ 1

2.  ∫[−∞]^∞*f*(*x*)*d**x* = 1

例如，电源插座的电压在规定的 120 伏特值附近略有波动。一个假设可能是它在 119 − 121 V 范围内具有**均匀分布**，即数值在可能范围内均匀分布。

对于区间*[a, b]*上的一般**均匀分布**，概率分布函数由下式给出：

$$\begin{array}{l} {f(x) = \left\{ \begin{matrix} \frac{1}{b - a} & {\text{if}\, a < x < b} \\ 0 & {\text{if}\, x < a\ or\ x > b} \end{matrix} \right. = \left\{ \begin{matrix} {\frac{1}{121 - 119} = \frac{1}{2}} & {\text{if}\, 119 < x < 121} \\ 0 & {\text{if}\, x < 119\ or\ x > 121} \end{matrix} \right.} \end{array}$$




请注意，任何概率分布下的面积总和始终为 1。

$$\begin{array}{l} {总面积 = 底 \cdot 高 = (b - a) \cdot \frac{1}{(b - a)} = 1} \end{array}$$

任何特定事件（区间）的概率等于概率分布函数在该区间下的面积（见下图）。例如，要计算电压在 119 到 120.5 伏特之间的概率，我们计算如下：

$$\begin{array}{l} {P(119 < V < 120.5) = 底 \cdot 高 = (120.5 - 119) \cdot \frac{1}{2} = 0.75} \end{array}$$

同时，请注意单个特定值没有面积，因此其概率为 0。`P(V = 120) = 0`。我们可以改为询问围绕感兴趣值的一个狭窄区间：$P(119.9 < V < 120.1) = (120.1 - 119.9) \cdot \frac{1}{2} = 0.1$。

```
 [ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/
       ↪UniformDistrib.JPG'

     page = requests.get(url); img = Image.open(BytesIO(page.content));
       img.resize((900, 200))
```

```
 [ ]:
```

![一张水平图表，水平轴范围从 118.5 到 121，垂直轴范围从 0 到 0.5。阴影区域表示从 119 到 120.5 的范围，其中较深的阴影覆盖 119 到 120，较浅的阴影延伸到 120.5。一条细线代表沿水平轴的基线，另一条线标记了 121 处的边界。](img/ufig4_1.jpg)

## 4.2 正态分布

### 4.2.1 正态分布模型

统计学中最重要的分布之一是**正态（钟形）分布**，它对称且单峰。智商分数、SAT 分数、身高、婴儿体重以及许多其他实际量都紧密遵循这种形状，两端极端值的概率较低，中间呈钟形。它完全由均值`μ`（钟形曲线的中心）和标准差`σ`（离散程度）描述。下图显示了一个典型的智商分数分布，均值为 100，标准差为 15（距离均值一个标准差的区域被涂成红色）。通常我们将正态分布表示为`N(μ, σ)`。

```
 [ ]: import numpy as np; import matplotlib.pyplot as plt;
     from scipy.stats import norm;
     mu=100; sig=15
     x=np.linspace(mu-3*sig, mu+3*sig,1000)
     plt.plot(x,norm.pdf(x,loc=mu,scale=sig),'b')
     px=np.arange(85,115,1)
     plt.fill_between(px,norm.pdf(px,loc=mu,scale=sig),color='r')
```

```
 [ ]: <matplotlib.collections.PolyCollection at 0x7bf3b5d1f040>
```

![一条钟形曲线代表正态分布，水平轴范围从 60 到 140，垂直轴范围从 0 到 0.025。曲线下方的阴影区域突出了以 100 为中心的范围，表示最可能的值。曲线在 100 附近达到约 0.025 的峰值，并向两侧对称地逐渐降低，在接近 60 和 140 的极端值处概率较低。](img/ufig4_2.jpg)

其概率分布函数为：

$$\begin{array}{l} {f(x) = \frac{1}{\sqrt{2\pi}\sigma}e^{- \frac{(x - \mu)^{2}}{2\sigma^{2}}}} \end{array}$$(4.1)

然而，无法用它来解析地求曲线下的面积，只能进行数值计算。改变均值`μ`会使正态曲线水平移动，而`σ`则指定了离散程度，如下图所示。左侧，我们展示了三个不同国家人群的身高分布，均值分别为 66 英寸、69 英寸和 72 英寸，但标准差相同，均为 3 英寸。右侧，所有分布的均值相同，均为 69 英寸，但标准差分别为 3 英寸、6 英寸和 9 英寸。

```
 [ ]: import numpy as np; import matplotlib.pyplot as plt
     from scipy.stats import norm; from matplotlib.pyplot import figure
     figure(figsize=(10, 3), dpi=80)
     plt.subplot(1, 2, 1)
     x = np.arange(55, 85, 0.01)
     #define multiple normal distributions
     plt.plot(x, norm.pdf(x, 66, 3), label=': 66, : 3')
     plt.plot(x, norm.pdf(x, 69, 3), label=': 69, : 3')
     plt.plot(x, norm.pdf(x, 72, 3), label=': 72, : 3')
     plt.legend()

     plt.subplot(1, 2, 2)
     x = np.arange(45, 95, 0.01)
     #define multiple normal distributions
     plt.plot(x, norm.pdf(x, 69, 3), label=': 69, : 3')
     plt.plot(x, norm.pdf(x, 69, 6), label=': 69, : 6')
     plt.plot(x, norm.pdf(x, 69, 9), label=': 69, : 9')
     plt.legend()
```

```
 [ ]: <matplotlib.legend.Legend at 0x7bf3b575bf40>
```

![两张正态分布图。左图显示了三条标准差相同（均为 3）但均值不同（分别为 66、69 和 72）的曲线。曲线围绕各自的均值对称地达到峰值，最高点约为 0.12。右图描绘了三条均值相同（均为 69）但标准差递增（分别为 3、6 和 9）的曲线。随着标准差增大，曲线变得更平坦、更宽，表明数据的变异性更大。](img/ufig4_3.jpg)

均值`μ = 0`、标准差`σ = 1`的正态分布称为**标准正态分布**。其概率分布函数为：

$$\begin{array}{l} {f(x) = \frac{1}{\sqrt{2\pi}}e^{- \frac{x^{2}}{2}}} \end{array}$$(4.2)

它用于计算任何其他正态分布`N(μ, σ)`下的面积，但首先，给定的分布必须被标准化为均值为 0、标准差为 1 的 Z 分数。**Z 分数**是高于或低于均值的标准差数：

$$\begin{array}{l} {z = \frac{x - \mu}{\sigma}} \end{array}$$(4.3)

例如，在均值`μ = 100`、标准差`σ = 15`的标准智商量表上，智商分数为 130 的人的标准化分数为：

$$\begin{array}{l} {z = \frac{x - \mu}{\sigma} = \frac{130 - 100}{15} = \frac{30}{15} = 2} \end{array}$$

另一方面，原始分数 85 意味着

$$\begin{array}{l} {z = \frac{x - \mu}{\sigma} = \frac{85 - 100}{15} = \frac{- 15}{15} = - 1} \end{array}$$

通常，任何高于均值的分数都会得到正的`z`，任何低于均值的分数都会得到负的`z`，而均值分数则得到 $z = \frac{\mu - \mu}{\sigma} = 0$。请注意，对于任何分布，你总是可以减去均值并除以标准差，因此 Z 分数可以为任何类型的数据/分布定义，而不仅仅是正态分布。

Z 分数对于比较不同尺度上测量的变量非常方便。例如，假设在某一年，SAT 分数呈正态分布，均值`μ = 1000`，标准差`σ = 250`，而 Regents 分数也呈正态分布，均值`μ = 60`，标准差`σ = 20`。假设 Jane 的 SAT 分数是 1210，John 的 Regents 考试分数是 70。分数处于完全不同的尺度上，因此我们无法直接比较。然而，让我们找出相应的标准化 Z 分数。

```
 [ ]: muSAT = 1000; sigSAT = 250; x1 = 1210;
     z1 = (x1-muSAT)/sigSAT; print('Jane z score = ', z1)
     muReg = 60; sigReg = 20; x2 = 70;
     z2 = (x2-muReg)/sigReg; print('John z score = ', z2)
```

```
 Jane z score =   0.84
    John z score =   0.5
```

$$\begin{array}{l} {z = \frac{1210 - 1000}{250} = \frac{210}{250} = 0.84} \end{array}$$

$$\begin{array}{l} {z = \frac{70 - 60}{20} = \frac{10}{20} = 0.5} \end{array}$$

因此，Jane 在 SAT 考试中的表现优于 John 在 Regents 考试中的表现。

### 4.2.2 正态概率计算

现在让我们开始讨论正态分布的概率问题。




例如，得分**低于**约翰的学生比例（百分比）是多少？或者等价地，如果我们随机选择一名学生，其分数低于 70 的概率是多少？这由下图所示的正态概率分布函数下的左侧尾部面积给出。我使用`def`命令创建了自己的（用户）函数`plot_normal()`。括号内是其输入参数。此函数不产生任何输出；它绘制给定参数下正态曲线下的面积以及对应的标准正态面积。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 60; # mean
sig = 20; # standard deviation
x = 70; # raw x value
z = (x-mu)/sig;   print('z score = {:.4f}'.format(z))
p = norm.cdf(z); print('probability = {:.4f} \n\n'.format(p))
```

```
z score = 0.5000
probability = 0.6915
```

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

![两条钟形曲线代表正态分布，曲线下方有红色阴影区域。左图的水平轴范围从 0 到 150，阴影区域集中在 50 附近，突出了曲线峰值下的值。右图的水平轴从-4 到 4，阴影区域集中在 0 附近，表示最可能的值。](img/ufig4_4.jpg)

因此，69.15%的学生得分低于约翰的 70 分。

下一个常见的问题是，得分**高于**约翰分数（**至少**和约翰一样好）的学生比例（百分比）是多少？或者等价地，如果我们随机选择一名学生，其分数高于约翰的 70 分的概率是多少？这由下图所示的正态概率分布函数下的右侧尾部面积给出。任何概率分布下的总面积为 1，因此我们可以找到左侧的*补集面积*，然后用 1 减去它：

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 60; # mean
sig = 20; # standard deviation
x = 70; # raw x value
z = (x-mu)/sig;   print('z score = {:.4f}'.format(z))
p = 1-norm.cdf(z); print('probability = {:.4f} \n\n'.format(p))

plot_normal(mu=mu,sig=sig,x1=x,x2=mu+5*sig,z1=z,z2=5)
```

```
z score = 0.5000
probability = 0.3085
```

![两条钟形曲线代表正态分布，曲线下方有红色阴影区域。在左图中，水平轴范围从 0 到 150，阴影区域在大约 50 到 100 之间，聚焦于曲线峰值下的特定区间。在右图中，水平轴范围从-4 到 4，阴影区域在大约 0 到 2 之间，突出了曲线下的类似区间。](img/ufig4_5.jpg)

最后，学校董事会可能决定得分在 45 到 59 之间的学生需要额外帮助。有多少比例的学生落在**这个区间内**？或者等价地，随机选择的学生落在这个区间的概率是多少？

这个概率最好通过计算得分低于 59 和得分低于 45 的**概率差**来获得，如下图所示：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/
↪ProbSubtract.JPG'

page = requests.get(url); img = Image.open(BytesIO(page.content));
img.resize((700, 150))
```

```python
```

![三条钟形曲线说明了正态分布下的面积。第一条曲线突出了从大约 0 到 60 的红色区域，代表累积面积。第二条曲线突出了从 0 到大约 40 的蓝色区域，也代表累积面积。第三条曲线，通过从红色区域减去蓝色区域得到，突出了 40 到 60 之间剩余的红色区域，展示了这些区间内概率的差异。](img/ufig4_6.jpg)

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 60; # mean
sig = 20; # standard deviation
x1 = 45; x2 = 59; # raw x value
z1 = (x1-mu)/sig; z2 = (x2-mu)/sig;
print('z1, z2 scores = {:.4f}, {:.4f}'.format(z1,z2))
p = norm.cdf(z2)-norm.cdf(z1);
print('probability = {:.4f}\n\n'.format(p))

plot_normal(mu=mu,sig=sig,x1=x1,x2=x2,z1=z1,z2=z2)
```

```
z1, z2 scores = -0.7500, -0.0500
probability = 0.2534
```

![两条钟形曲线显示正态分布，峰值下有红色阴影区域。在左图中，水平轴范围从 0 到 150，阴影区域在 50 附近狭窄地集中，表示一个集中的区间。在右图中，水平轴范围从-4 到 4，阴影区域在 0 附近狭窄地集中。](img/ufig4_7.jpg)

前面几个问题集中在寻找特定观测值的百分位数（左侧尾部面积）或右侧尾部面积。存在一种相反类型的问题——什么值（**分位数**）对应于特定的百分位数？例如，Regents 考试中 95 百分位数对应的值是多少？或者等价地，哪个分数对应于 Regents 考试的前 5%？要回答这个问题，首先，我们需要使用累积概率分布（CDF）的反函数来找到对应于 95%数据在其下方的标准化 z 分数，如下图所示。然后，根据`z`的定义找到原始分数`x`：

$$\begin{array}{l} {z = \frac{x - \mu}{\sigma}\;\Longrightarrow\; z \cdot \sigma = x - \mu\;\Longrightarrow\;} \end{array}$$

$$\begin{array}{l} {x = \mu + z \cdot \sigma} \end{array}$$(4.4)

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

```
z = 1.6449
raw score x = 92.8971
```

![两条钟形曲线说明正态分布，曲线下方有红色阴影区域。在左图中，水平轴跨度从 0 到 150，阴影区域覆盖了以 50 为中心的更广泛范围。在右图中，水平轴范围从-4 到 4，阴影区域以 0 为中心，覆盖了分布的很大一部分。](img/ufig4_8.jpg)

对应于第 95 百分位数的值（分位数）是 92.897。第 50 百分位数对应于`z` = 0，因此原始分数是`x` = `μ` + `z` ⋅ `σ` = `μ` + 0 ⋅ `σ` = `μ`。

让我们也计算一下 Regents 考试中较低 10%百分位数对应的分位数。或者等价地，哪个分数对应于 Regents 考试的后 10%分数？下图说明了正态分布下底部 10%的面积。




```
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 60; # 均值
sig = 20; # 标准差
ProbLeft = 0.10
z = norm.ppf(ProbLeft); print('z = {:.4f}'.format(z))
x = mu + z*sig; print('raw score x = {:.4f}\n\n'.format(x))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

```
z = -1.2816
raw score x = 34.3690
```

![两条钟形曲线代表正态分布，红色阴影区域位于左侧尾部下方。左图中，水平轴范围从 0 到 150，阴影区域突出显示低于约 50 的值。右图中，水平轴范围从-4 到 4，阴影区域覆盖低于约 0 的值。](img/ufig4_9.jpg)

对应于第 10 百分位数的值（分位数）是 34.369。在这种情况下，`z`为负数，且分位数低于均值。

### 4.2.3 中心极限定理

中心极限定理（CLT）可能是最令人惊叹的科学成果。我们将在本书中反复看到它。目前，我们只想从调整正态分布计算中样本均值的标准差的角度来理解它。CLT 证明，对于一个具有均值`μ`和标准差`σ`的**任意分布**的总体，随着样本量`n`的增加（`n` ≥ 30 是一个常见的指导原则），样本均值的分布会收敛于正态分布。这个样本均值分布的均值仍然是`μ`，但标准差要小得多，为$\frac{\sigma}{\sqrt{n}}$，这会产生一个更“尖锐”、更集中于均值周围的正态分布。如果原始总体本身已经是正态分布，那么 CLT 对任何大小的样本都成立。

### 4.2.4 正态分布示例

正态分布还有许多其他例子。

**示例**

让我们考虑一个商业相关的例子。假设某种类型汽车的燃油效率（每加仑英里数，mpg）服从正态分布，均值为 22 mpg，标准差为 6 mpg。

首先，有多少百分比的汽车燃油效率**低于**19（下图所示的左侧尾部）？或者等价地，如果我们随机选择一辆汽车，其燃油效率低于 19 的概率是多少？

```
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # 均值
sig = 6; # 标准差
x = 19; # 原始 x 值
z = (x-mu)/sig;   p = norm.cdf(z);
print('z score = {:.4f}, p = {:.4f}'.format(z,p))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

```
z score = -0.5000,   p = 0.3085
```

![两条钟形曲线展示正态分布，红色阴影区域位于其峰值下方。左图中，水平轴范围从-10 到 50，阴影区域覆盖大约 10 到 20 之间的值，代表一个中心区间。右图中，水平轴范围从-4 到 4，阴影区域覆盖大约-1 到 0 之间的值。](img/ufig4_10.jpg)

因此，30.85%的汽车燃油效率低于 19 mpg。

接下来，燃油效率**高于**28 的汽车比例（百分比）是多少（右侧尾部）？或者等价地，如果我们随机选择一辆汽车，其燃油效率高于 28 的概率是多少？

```
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # 均值
sig = 6; # 标准差
x = 28; # 原始 x 值
z = (x-mu)/sig; p = 1-norm.cdf(z);
print('z score = {:.4f}, p = {:.4f}'.format(z,p))

plot_normal(mu=mu,sig=sig,x1=x,x2=mu+5*sig,z1=z,z2=5)
```

```
z score = 1.0000,   p = 0.1587
```

![两条钟形曲线说明正态分布，红色阴影区域位于其右侧尾部下方。左图中，水平轴范围从-10 到 50，阴影区域突出显示大约 20 到 30 之间的值。右图中，水平轴范围从-4 到 4，阴影区域覆盖大约 0 到 2 之间的值。](img/ufig4_11.jpg)

因此，15.86%的汽车燃油效率高于 28 mpg。

有多少百分比的汽车燃油效率“良好”，落在下图所示的 20 到 30 mpg**之间**？或者等价地，随机选择的汽车燃油效率落在这些界限内的概率是多少？

```
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # 均值
sig = 6; # 标准差
x1 = 20; x2 = 30; # 原始 x 值
z1 = (x1-mu)/sig; z2 = (x2-mu)/sig;
p = norm.cdf(z2)-norm.cdf(z1);
print('z1 = {:.4f}, z2 = {:.4f}, p = {:.4f}'.format(z1,z2,p))

plot_normal(mu=mu,sig=sig,x1=x1,x2=x2,z1=z1,z2=z2)
```

```
z1 = -0.3333, z2 = 1.3333,   p = 0.5393
```

![两条钟形曲线描绘正态分布，红色阴影区域集中在其峰值下方。左图中，水平轴范围从-10 到 50，阴影区域覆盖大约 15 到 25，聚焦于中心区间。右图中，水平轴范围从-4 到 4，阴影区域覆盖大约-1 到 1。](img/ufig4_12.jpg)

因此，53.93%的汽车燃油效率在 20 到 30 mpg 之间。

让我们也考虑一个`n` = 30 辆汽车的**样本**的均值。**样本均值**燃油效率**低于**19 的概率是多少？根据 CLT，样本均值的标准差要小得多：

$$\begin{array}{l} {\sigma_{\overset{―}{x}} = \frac{\sigma}{\sqrt{n}} = \frac{6}{\sqrt{30}} = 1.095} \end{array}$$

请注意，由于$\sigma_{\overset{―}{x}}$小得多，我们得到一个更尖锐（更紧凑）的正态分布，因此，样本均值低于 19 的可能性也小得多，如下图所示。

```
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # 均值
sig = 6; # 标准差
x = 19; # 原始 x 值
z1 = (x-mu)/sig;   p1 = norm.cdf(z1);
print('1 item: z1 score = {:.4f}, probability = p1 = {:.4f}\n'.format(z1,p1))

n = 30; # 样本量
zn = (x-mu)/(sig/np.sqrt(n));    pn = norm.cdf(zn);
print('mean of n items: zn = {:.4f}, pn = {:.4f}\n'.format(zn,pn))

xv = np.arange(mu-2*sig, mu+2*sig, 0.01)
plt.plot(xv, norm.pdf(xv, mu, sig))
plt.plot(xv, norm.pdf(xv, mu, sig/np.sqrt(n)))
px=np.arange(mu-2*sig,x,0.01)
plt.fill_between(px,norm.pdf(px,mu,sig/np.sqrt(n)),color='r')
```

```
1 item: z1 score = -0.5000, probability = p1 = 0.3085

mean of n items: zn = -2.7386, pn = 0.0031
```

```
<matplotlib.collections.PolyCollection at 0x7bf3b57581c0>
```

![两条概率密度曲线的比较。橙色曲线更高更窄，在 20 附近急剧达到峰值，而蓝色曲线更矮更宽，在相同值附近达到峰值。蓝色曲线下方 20 附近的阴影区域突出显示了一个特定的概率区间。水平轴范围从 10 到 35，垂直轴范围从 0 到 0.35，说明了两个分布在离散度和峰值高度上的差异。](img/ufig4_13.jpg)

继续讨论分位数，对应于汽车燃油效率第 90 百分位数的值（分位数）是多少（这个值使得 90%的汽车燃油效率低于它）？或者等价地，哪个分数对应于燃油效率最高的 10%？首先，让我们找到对应于第 90 百分位数的标准化 z 分数，如下图所示。




# 正态分布分位数与概率计算

## 计算第 90 百分位数

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 22; # mean
sig = 6; # standard deviation
ProbLeft = 0.90
z = norm.ppf(ProbLeft); print('z = {:.4f}'.format(z))
x = mu + z*sig; print('raw score x = {:.4f}'.format(x))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

```
z = 1.2816
raw score x = 29.6893
```

![两张钟形曲线图展示了正态分布，其峰值下方有红色阴影区域。左图中，水平轴范围从负 10 到 50，阴影区域覆盖约 15 到 25，聚焦于一个中心区间。右图中，水平轴范围从负 4 到 4，阴影区域覆盖约负 1 到 1。](img/ufig4_14.jpg)

第 90 百分位数对应的值（分位数）是 29.689。

## 计算第 8 百分位数

我们也可以计算对应于下侧 8%的分位数（即只有 8%的汽车油耗低于该值）。或者等价地，哪个分数对应于数值的底部 8%？与之前一样，找到对应于数据 8%的标准化 z 分数（如下图所示），并计算相应的原始分数。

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

```
z = -1.4051
raw score x = 13.5696
```

![两张钟形曲线图代表正态分布，其左尾下方有红色阴影区域。左图中，水平轴范围从负 10 到 50，阴影区域覆盖约 10 到 20。右图中，水平轴范围从负 4 到 4，阴影区域覆盖约负 2 到 0。](img/ufig4_15.jpg)

第 8 百分位数对应的值（分位数）是 13.57。在这种情况下，z 是负数，分位数低于均值。

## 示例：婴儿体重分布

婴儿体重的分布已知为正态分布，均值约为 3400 克，标准差约为 600 克。

**低于**4000 克的婴儿体重占百分比是多少？等价地，对于随机选择的婴儿，体重低于 4000 克的概率是多少？这由下图所示的正态概率分布函数下的左侧尾部面积给出。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 3400; # mean
sig = 600; # standard deviation
x = 4000; # raw x value
z = (x-mu)/sig;   p = norm.cdf(z);
print('z score = {:.4f}, probability = {:.4f}'.format(z,p))

plot_normal(mu=mu,sig=sig,x1=mu-5*sig,x2=x,z1=-5,z2=z)
```

```
z score = 1.0000,   probability = 0.8413
```

![两张钟形曲线图展示了正态分布，其峰值下方有红色阴影区域。左图中，水平轴范围从 1000 到 6000，阴影区域覆盖约 2500 到 4000，强调中心范围。右图中，水平轴范围从负 4 到 4，阴影区域集中在负 1 和 1 之间，突出核心区间。](img/ufig4_16.jpg)

接下来，体重**超过**4500 克的婴儿比例（百分比）是多少？等价地，对于随机选择的婴儿，体重**高于**4500 克的概率是多少？这由下图所示的正态概率分布函数下的右侧尾部面积给出：

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; from matplotlib.pyplot import figure
mu = 3400; # mean
sig = 600; # standard deviation
x = 4500; # raw x value
z = (x-mu)/sig;   p = 1-norm.cdf(z);
print('z score = {:.4f}, probability = {:.4f}'.format(z,p))
plot_normal(mu=mu,sig=sig,x1=x, x2=mu+5*sig,z1=z,z2=5)
```

```
z score = 1.8333,   probability = 0.0334
```

![两张钟形曲线图代表正态分布，其右尾下方有红色阴影区域。左图中，水平轴范围从 1000 到 6000，阴影区域覆盖约 4000 到 5000。右图中，水平轴范围从负 4 到 4，阴影区域覆盖约 2 到 3。](img/ufig4_17.jpg)

体重**介于**2200 克和 4600 克之间的婴儿比例（百分比）是多少，如下图所示？等价地，对于随机选择的婴儿，其体重在上述范围内的概率是多少？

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

```
z1, z2 scores = -2.0000, 2.0000
probability = 0.9545
```

![两张钟形曲线图代表正态分布，其峰值下方有红色阴影区域。左图中，水平轴范围从 1000 到 6000，阴影区域覆盖约 2500 到 4000。右图中，水平轴范围从负 4 到 4，阴影区域覆盖约负 1 到 1。](img/ufig4_18.jpg)

上述结果接近 95%，但不完全。让我们更详细地考虑数据的中间 95%。首先，让我们确定对应于第 97.5 百分位数的分位数或婴儿体重（即，使得 97.5%的婴儿体重低于该值的体重）？等价地，哪个体重将婴儿体重的顶部 2.5%分开？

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

```
z = 1.9600
raw score x = 4575.9784
```

![两张钟形曲线图代表正态分布，其峰值下方有红色阴影区域。左图中，水平轴范围从 1000 到 6000，阴影区域覆盖约 3000 到 4000。右图中，水平轴范围从负 4 到 4，阴影区域覆盖约 0 到 1。](img/ufig4_19.jpg)

类似地，哪个体重（分位数）对应于婴儿体重的下侧 2.5 百分位数（即，使得只有 2.5%的婴儿体重低于该值的体重）？等价地，哪个体重将婴儿体重的底部 2.5%分开？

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

```
z = -1.9600
raw score x = 2224.0216
```

![两张钟形曲线图代表正态分布，其左尾下方有红色阴影区域。左图中，水平轴范围从 1000 到 6000，阴影区域覆盖约 2000 到 2500。右图中，水平轴范围从负 4 到 4，阴影区域覆盖约负 2 到负 1。](img/ufig4_20.jpg)



分位数大约为：第 2.5 百分位数是 2224 克，第 97.5 百分位数是 4576 克。这两个界限包含了中间 95%的数据。医疗专业人员通常用它们来定义需要特殊医疗关注的低出生体重和高出生体重婴儿的临界值。

我们也可以通过比较一个婴儿体重超过，比如 3600 克的概率，与一个`样本`量为`n` = 30 的婴儿样本平均体重超过 3600 克的概率，来说明中心极限定理。对于样本，我们必须调整样本标准差

$$\begin{array}{l} {\sigma_{\overset{―}{x}} = \frac{\sigma}{\sqrt{n}} = \frac{600}{\sqrt{30}} = 109.545} \end{array}$$

一如既往，$\sigma_{\overset{―}{x}}$远小于`σ`，因此样本均值的正态分布要尖锐（集中）得多，样本均值超过 3600 的可能性也小得多，如下图所示。

```
 [ ]: import numpy as np; import matplotlib.pyplot as plt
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

```
 1 item: z1 score = 0.3333, probability = p1 = 0.3694

    mean of n items: zn = 1.8257, pn = 0.0339
```

```
 [ ]: <matplotlib.collections.PolyCollection at 0x7bf3b5cfeb00>
```

![两条概率密度曲线的比较。橙色曲线更高更窄，在 3500 附近急剧达到峰值，而蓝色曲线更矮更宽，在相同值附近达到峰值。橙色曲线下方靠近 3500 处的一个小阴影区域突出了一个特定的概率区间。水平轴范围从 2500 到 4500，垂直轴范围从 0 到 0.0035，展示了分布之间在离散程度和峰值高度上的差异。](img/ufig4_21.jpg)

### 4.2.5 68-95-99.7 法则

我们在前一章提到，对于钟形数据，有一定百分比的数据落在均值的 1、2 和 3 个标准差范围内。让我们在这里更精确地将其形式化。首先，用`z`来重写。例如，距离均值 1 个标准差的结果是

$$\begin{array}{l} {z = \frac{(\mu \pm \sigma) - \mu}{\sigma} = \frac{\pm \sigma}{\sigma} = \pm 1} \end{array}$$

类似地，对于 2 个标准差：

$$\begin{array}{l} {z = \frac{(\mu \pm 2\sigma) - \mu}{\sigma} = \frac{\pm 2\sigma}{\sigma} = \pm 2} \end{array}$$

正态概率分布函数在`z` = ±1、±2 和±3 范围内的面积计算如下：

```
 [ ]: from scipy.stats import norm;
     print('Areas under the standard normal probability distribution')
     p1 = norm.cdf(1)-norm.cdf(-1);
     print('Between -1 to 1 = {:.4f}'.format(p1))
     p2 = norm.cdf(2)-norm.cdf(-2);
     print('Between -2 to 2 = {:.4f}'.format(p2))
     p3 = norm.cdf(3)-norm.cdf(-3);
     print('Between -3 to 3 = {:.4f}'.format(p3))
```

```
 Areas under the standard normal probability distribution
    Between -1 to 1 = 0.6827
    Between -2 to 2 = 0.9545
    Between -3 to 3 = 0.9973
```

因此，下图中给出的所有标准百分比都得到了验证。

```
 [ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/Normal6895.
      ↪JPG'

     page = requests.get(url); img = Image.open(BytesIO(page.content));
     img.resize((600, 300))
```

```
 [ ]:
```

![一条钟形曲线说明了正态分布的经验法则，以均值（标记为 mu）为中心。曲线被划分为表示距离均值的标准差（sigma）的区间。中心范围，mu 减去 sigma 到 mu 加上 sigma，覆盖了 68%的数据。范围 mu 减去 2 sigma 到 mu 加上 2 sigma 覆盖了 95%，而 mu 减去 3 sigma 到 mu 加上 3 sigma 覆盖了 99.7%。在距离均值超过 3 sigma 的尾部，比例逐渐减小。](img/ufig4_22.jpg)

让我们用分位数方法将这个陈述再精确一点。如果我们希望正好有 95%的数据在中间，我们需要找到对应于左侧 2.5%和右侧 97.5%的`z`分数。

正态分布是对称的，所以这些值的大小相同，只是符号相反。它们大约是`z` = ±1.960，这与`z` = ±2 非常接近，但并不相同，如下图所示。

```
 [ ]: import numpy as np; import matplotlib.pyplot as plt
     from scipy.stats import norm; from matplotlib.pyplot import figure
     ProbLeft = 0.025; z1 = norm.ppf(ProbLeft);
     ProbLeft = 0.975; z2 = norm.ppf(ProbLeft);
     print('z1 = {:.4f}, z2 = {:.4f}\n'.format(z1,z2))

     zv = np.arange(-4, 4, 0.01)
     plt.plot(zv, norm.pdf(zv, 0, 1))
     pz=np.arange(z1,z2,0.01)
     plt.fill_between(pz,norm.pdf(pz),color='r')
```

```
 z1 = -1.9600, z2 = 1.9600
```

```
 [ ]: <matplotlib.collections.PolyCollection at 0x7bf3b53adff0>
```

![一条钟形曲线说明了正态分布，曲线下方中央部分有一个红色阴影区域。水平轴范围从负 4 到 4，阴影区域大约覆盖负 1 到 1。曲线在 0 附近达到峰值，突出了最可能的值，并向尾部对称地逐渐变细，表明极端值的概率较低。](img/ufig4_23.jpg)

标准正态分布具有`e`^(-`x`²/2)项，该项非常快地趋近于 0，但永远不会触及或穿过 0，因此一个正态随机变量可以落在距离均值 4、5 甚至更多个标准差之外，但这是非常不可能的，如下所示。

```
 [ ]: from scipy.stats import norm;
     print('Areas under the standard normal probability distribution')
     print('Area above 4 = {:.16f}'.format(1-norm.cdf(4)))
     print('Area above 5 = {:.16f}'.format(1-norm.cdf(5)))
     print('Area above 6 = {:.16f}'.format(1-norm.cdf(6)))
     print('Area above 10 = {:.16f}'.format(1-norm.cdf(10)))
```

```
 Areas under the standard normal probability distribution
    Area above 4 = 0.0000316712418331
    Area above 5 = 0.0000002866515719
    Area above 6 = 0.0000000009865877
    Area above 10 = 0.0000000000000000
```

```
 [ ]:
```

## 4.3 二项分布

考虑抛掷一枚硬币 10 次。每次抛掷（`试验`）只能产生两种结果：正面或反面，具有固定概率，且相互`独立`。定义一个随机变量为这 10 次抛掷中正面朝上的次数。这是`二项分布`的一个例子。因此，它用于描述以下情况：*有 n 次独立试验，每次试验要么成功要么失败，具有固定概率，我们考察成功次数的分布*。另一个基本例子可能是掷一个公平的骰子。有人可能会争辩说它没有提供两种结果，而是 6 种。但是，如果我们把掷出 6（或任何其他结果）定义为成功，那么我们可以有，比如`n` = 20 次独立的骰子投掷（试验），每次要么是成功（掷出 6，概率为 1/6）要么是失败（掷出其他任何结果，概率为 5/6）。那么，成功次数的分布就是二项分布。

导致成功（概率`p`）或失败（1 − `p`）的单个试验称为伯努利试验。二项分布是此类伯努利试验的总和。`伯努利随机变量`的分布为：



$$\begin{array}{l} {f(x) = \left\{ \begin{matrix} p & {\text{if~}\ x = 1\ (success)} \\ {(1 - p)} & {\text{if~}\ x = 0\ (failure)} \end{matrix} \right.} \end{array}$$(4.5)

其期望值为：

$$\begin{array}{l} {\mu = E(X) = \sum{x \cdot P(X = x)} = 1 \cdot p + 0 \cdot (1 - p) = p} \end{array}$$

标准差为：

$$\begin{array}{l} {\sigma = \sqrt{\sum{(x - \mu)^{2} \cdot P(X = x)}} = \sqrt{(1 - p)^{2} \cdot p + (0 - p)^{2} \cdot (1 - p)} =} \end{array}$$

$$\begin{array}{l} {\sqrt{p(1 - p)(1 - p + p)} = \sqrt{p(1 - p)}} \end{array}$$

伯努利随机变量提供了一种连接均值与比例的方法。假设观察到 10 次伯努利试验，结果为 *x* = (1, 0, 0, 1, 0, 1, 0, 0, 0, 1)。其均值为

$$\begin{array}{l} {\overset{―}{x} = \frac{\sum x_{i}}{n} = \frac{1 + 0 + 0 + 1 + 0 + 1 + 0 + 0 + 0 + 1}{10} = \frac{4}{10} =} \end{array}$$

$$\begin{array}{l} {\frac{number\ of\ successes}{number\ of\ trials} = proportion\ successes = \hat{p}} \end{array}$$

因此，比例可以表示为均值。

### 4.3.1 排列与组合

为了推导二项式公式，我们需要简要地绕道进入组合学这个复杂的领域。

首先，让我们回顾一下阶乘的定义：

$$\begin{array}{l} {n! = n \cdot (n - 1) \cdot (n - 2) \cdot (n - 3) \cdot ...\ \cdot 3 \cdot 2 \cdot 1 = n \cdot (n - 1)!} \end{array}$$

例如

$$\begin{array}{l} {0! = 1} \end{array}$$

$$\begin{array}{l} {1! = 1} \end{array}$$

$$\begin{array}{l} {2! = 2 \cdot 1 = 2} \end{array}$$

$$\begin{array}{l} {3! = 3 \cdot 2 \cdot 1 = 6} \end{array}$$

$$\begin{array}{l} {4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24} \end{array}$$

$$\begin{array}{l} {5! = 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120} \end{array}$$

$$\begin{array}{l} {6! = 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 720} \end{array}$$

阶乘增长得非常快。

考虑一个有 7 名教职员工的商学院。有多少种方式来选择一位系主任、一位副主任和一位财务主管（7 个不同的职位，3 个岗位）？请注意，这里**顺序很重要**。选择系主任有 7 种方式，从剩下的 6 人中选择副主任有 6 种方式，从剩下的 5 人中选择财务主管有 5 种方式。这被称为**排列数**。我们可以用阶乘来表示它。

$$\begin{array}{l} {{}_{7}P_{3} = 7 \cdot 6 \cdot 5 = \frac{7 \cdot 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1}{4 \cdot 3 \cdot 2 \cdot 1} = \frac{7!}{4!} = \frac{7!}{(7 - 3)!} = 210} \end{array}$$

一般来说，如果给定 *n* 个不同的物品，要选择 *r* 个物品，且**顺序很重要**，那么**排列数**为

$$\begin{array}{l} {{}_{n}P_{r} = \frac{n!}{(n - r)!}} \end{array}$$(4.6)

有多少种方式让这些教职员工围桌而坐？同样，顺序很重要，我们有 7 种方式选择第 1 个座位的人，6 种方式选择第 2 个座位的人，依此类推，所以

$$\begin{array}{l} {7 \cdot 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 7! =_{7}P_{7}} \end{array}$$

一般来说，

$$\begin{array}{l} {{}_{n}P_{n} = \frac{n!}{(n - n)!} = \frac{n!}{(0)!} = \frac{n!}{1} = n!} \end{array}$$

另一方面，让我们考虑选择 3 名教职员工组成一个委员会有多少种方式。在这种情况下，**顺序不重要**。我们知道，当顺序重要时，从 7 人中选择 3 人有 [7]*P*[3] 种方式。对于每一种这样的选择，被选中的 3 名教职员工内部有 3!种排列方式。因此，从 7 个不同物品中选择 3 个物品的**组合数（顺序不重要）**为：

$$\begin{array}{l} {{}_{7}C_{3} = \frac{{}_{7}P_{3}}{3!} = \frac{\frac{7!}{4!}}{3!} = \frac{7!}{3!4!} = \frac{7 \cdot 6 \cdot 5}{6} = 35} \end{array}$$

一般来说，从 *n* 个不同物品中选择 *r* 个物品的**组合数（顺序不重要）**为：

$$\begin{array}{l} {{}_{n}C_{r} = \frac{n!}{r!(n - r)!}} \end{array}$$(4.7)

组合数的例子有很多。例如，从一副标准的 52 张扑克牌中可以抽出多少种不同的牌型？一手牌是 5 张牌，它们的顺序无关紧要；因此，组合数为：

$$\begin{array}{l} {{}_{52}C_{5} = \frac{52!}{5!47!} = 2598960} \end{array}$$

另一个标准例子是州彩票。从 50 个编号的球中选择 6 个球有多少种方式？请注意，如果你的号码**以任何顺序**正确，你就中奖了，所以顺序不重要，我们使用组合：

$$\begin{array}{l} {{}_{50}C_{6} = \frac{50!}{6!44!} = 15890700} \end{array}$$

因此，如果你买一张彩票，你中奖的概率是 $\frac{1}{15890700}$。上述计算在下面的 Python 代码中进行了演示。

```python
import math
fact = math.factorial(7); print('factorial of 7 = ',fact )
fact = math.factorial(50); print('factorial of 50 = ',fact )
nPr = math.perm(7,3); print('7P3 = ',nPr )
nCr = math.comb(7,3); print('7C3 = ',nCr )
nCr = math.comb(52,5); print('52C5 = ',nCr )
nCr = math.comb(50,6); print('50C6 = ',nCr )
P = 1/nCr; print('Prabablity to win = ',P )
```

```
factorial of 7 = 5040
factorial of 50 =
30414093201713378043612608166064768844377641568960512000000000000
7P3 = 210
7C3 = 35
52C5 = 2598960
50C6 = 15890700
Prabablity to win = 6.292988980976294e-08
```

### 4.3.2 二项式公式

考虑一个医学科学的例子来介绍二项式公式。假设测试一种新药。它要么有效（成功），要么无效（失败）。在临床试验过程中，这种药物被给予一组 *n* 名独立的患者，每位患者的结果是二元的——要么有预期的效果，其临床前试验概率为 *p*，要么没有（互补概率为 1 − *p*）。为了理解这个公式，让我们从一个非常小的样本开始，样本量为 *n* = 3 名患者，记录为 A、B 和 C，成功概率 *p* = 0.87。药物在恰好 2 名患者身上产生预期效果的概率是多少？有 3 种选择，其概率利用患者的*独立性*求得：

$$\begin{array}{l} {P(A = yes,B = yes,C = no) = 0.87 \cdot 0.87 \cdot 0.13} \end{array}$$

$$\begin{array}{l} {P(A = yes,B = no,C = yes) = 0.87 \cdot 0.13 \cdot 0.87} \end{array}$$

$$\begin{array}{l} {P(A = no,B = yes,C = yes) = 0.13 \cdot 0.87 \cdot 0.87} \end{array}$$

这些概率是相同的，药物在恰好两名患者身上有效的概率为

$$\begin{array}{l} {P = (number\ of\ ways) \cdot P(one\ way) = 3 \cdot 0.87^{2} \cdot 0.13 = {}_{3}C_{2} \cdot 0.87^{2} \cdot 0.13} \end{array}$$

使用组合数 [3]*C*[2] 是因为成功和失败的顺序在方程中没有区别。

推广一下，考虑一个具有 *n* 次独立试验的二项分布，每次试验要么成功（概率为 *p*），要么失败（概率为 1 − *p*）。令 *X*= 为成功次数。那么

$$\begin{array}{l} {P(X = k) = (number\ of\ ways\ k\ successes\ and\ (n - k)\ failures) \cdot P(one\ way) =} \end{array}$$

$$\begin{array}{l} {{}_{n}C_{k} \cdot p \cdot p...\ \cdot p \cdot (1 - p) \cdot (1 - p) \cdot ...\ \cdot (1 - p)} \end{array}$$

$$\begin{array}{l} {P(X = k) = {}_{n}C_{k}p^{k}(1 - p)^{n - k} = \frac{n!}{k!(n - k)!}p^{k}(1 - p)^{n - k}} \end{array}$$(4.8)

像任何其他标准分布一样，二项分布的均值和标准差有众所周知的公式：

$$\begin{array}{l} {\mu = E = n \cdot p\ \ \ \ \ \ \ \ \ \ \ \ \sigma = \sqrt{n \cdot p \cdot (1 - p)}} \end{array}$$(4.9)

我们不必从头使用基本公式 *μ* = *E* = ∑*x*[*i*] ⋅ *P*(*X* = *x*[*i*]) 和 $\sigma = \sqrt{\sum(x_{i} - \mu)^{2} \cdot P(X = x_{i})}$ 进行计算。



# 二项分布示例

一个非常小的样本量 *n* = 3 仅用于说明公式。更现实地，考虑一个 *n* = 25 **独立**患者的随机样本，对于每个患者，药物要么有效（成功 *p* = 0.87），要么无效（失败 1 − *p* = 1 − 0.87 = 0.13）。让我们来说明二项分布的典型问题。

首先，让我们找出药物对 20 名患者有效的概率是多少？

$$\begin{array}{l} {P(X = 20) = \frac{25!}{20!5!}0.87^{20}0.13^{5}} \end{array}$$

```
from scipy.stats import binom
n = 25; p = 0.87
p1 = binom.pmf(k=20,n=n,p=p); print('p1 = {:.4f}'.format(p1))
```

```
p1 = 0.1217
```

我们可以计算在范围 *k* = 0..*n* 内任意成功次数的概率，这会产生如下柱状图所示的**概率分布函数（PDF）**。

```
import matplotlib.pyplot as plt; import numpy as np
kv = np.arange(n+1);
pv = binom.pmf(k=kv,n=25,p=0.87);
plt.bar(kv, pv)
```

```
<BarContainer object of 26 artists>
```

![值的分布，水平轴范围从 0 到 25，垂直轴代表相对频率，最高达 0.25。大多数值集中在 18 到 23 之间，最高频率在 21 附近。在此范围之外频率急剧下降，低于 15 和高于 24 的计数极少。直方图显示了一个偏斜分布，峰值在较高范围附近。](img/ufig4_24.jpg)

接下来，20 名或更少（**少于**21 名）患者对该药物反应良好的概率是多少？

$$\begin{array}{l} {P(X \leq 20) = P(X = 0) + P(X = 1) + P(X = 2) + ...\ + P(X = 20)} \end{array}$$

这正是所谓的**累积分布函数（CDF）**：

```
p2 = binom.cdf(k=20,n=n,p=p); print('p2 = {:.4f}'.format(p2))
```

```
p2 = 0.2183
```

或者，我们可以问 21 名或更多（**多于**20 名）患者对该药物反应良好的概率是多少？这是前一个问题的补集，因此可以计算为：

```
p3 = 1-p2; print('p3 = {:.4f}'.format(p3))   # OR
p3 = 1-binom.cdf(k=20,n=n,p=p); print('p3 = {:.4f}'.format(p3))
```

```
p3 = 0.7817
    p3 = 0.7817
```

接下来，让我们考虑 16 到 21 名患者对该药物反应良好的概率。与连续分布不同，对于任何离散分布，中间问题需要从下限减去 1，以便包含该值：

```
p4 = binom.cdf(k=21,n=n,p=p) - binom.cdf(k=15,n=n,p=p);
print('p4 = {:.4f}'.format(p4))
```

```
p4 = 0.4116
```

最后，让我们找出该分布的均值和标准差。

在下面的代码中，我们还包含了通常值的 *μ* ± 2*σ* 边界（根据切比雪夫定理至少 75%）。概率分布的柱状图显示了类似范围的可能结果。

```
mu = n*p; sig = np.sqrt(n*p*(1-p));
print('mean mu = {:.4f}, standard deviation = {:.4f}'.format(mu,sig))
print('usual range {:.4f}, {:.4f} '.format(mu-2*sig, mu+2*sig))
```

```
mean mu = 21.7500, standard deviation = 1.6815
    usual range 18.3870, 25.1130
```

请注意，在二项分布设置中，成功或失败的指定有些随意，可能并不对应常识上的成功。例如，在下面的问题中，事件是患者经历药物的负面副作用，这不是成功。然而，重要的是结果是二元的，并且我们保持一致。

**示例**

考虑一种副作用发生率为 3%的药物。在 *n* = 20（**独立**）患者的随机样本中，每个患者要么有副作用（*p* = 0.03），要么没有（1 − *p* = 1 − 0.03 = 0.97）。

在下面的 Python 代码中，考虑了与前一个问题相同的问题。我们只用阶乘的二项式公式显示了其中一个的理论答案。2 名患者有副作用的概率是多少？

$$\begin{array}{l} {P(X = 2) = \frac{20!}{2!18!}0.03^{2}0.97^{18}} \end{array}$$

```
from scipy.stats import binom
import matplotlib.pyplot as plt; import numpy as np

n = 20; p = 0.03; k = 2;
p1 = binom.pmf(k=k,n=n,p=p);
print('Probability of {:d} out of {:d} = p1 = {:.4f}\n'.format(k,n,p1))

kv = np.arange(n+1);
pv = binom.pmf(k=kv,n=n,p=p);
plt.bar(kv, pv)

p2 = binom.cdf(k=k,n=n,p=p);
print('Probability of {:d} or less out of {:d} = p2 = {:.4f}\n'.
     format(k,n,p2))

p3 = 1-binom.cdf(k=k,n=n,p=p);
print('Probability of {:d} or more out of {:d} = p3 = {:.4f}\n'.
     format(k+1,n,p3))

p4 = binom.cdf(k=3,n=n,p=p) - binom.cdf(k=1,n=n,p=p);
print('Probability between 2 to 3 = {:.4f}\n'.format(p4))

mu = n*p; sig = np.sqrt(n*p*(1-p));
print('mean mu = {:.4f}, standard deviation = {:.4f}'.format(mu,sig))
print('usual range {:.4f}, {:.4f} '.format(mu-2*sig, mu+2*sig))
```

```
Probability of 2 out of 20 = p1 = 0.0988

    Probability of 2 or less out of 20 = p2 = 0.9790

    Probability of 3 or more out of 20 = p3 = 0.0210

    Probability between 2 to 3   = 0.1172

    mean mu = 0.6000, standard deviation = 0.7629
    usual range -0.9258, 2.1258
```

![一个右偏分布，水平轴范围从 0 到 20，垂直轴代表相对频率，最高达 0.5。最高频率在 0 附近观察到，随着值增加，柱状图急剧下降。超过 5 的频率极小，15 以上没有记录。分布显示随着水平轴的推进，值急剧下降。](img/ufig4_25.jpg)

上面的柱状图显示了副作用数量的概率分布。

**示例**

这是一个质量控制示例。假设一家制造公司生产的所有计算机芯片中约有 8%是有缺陷的。假设随机选择了 *n* = 45（**独立**）个芯片；每个芯片要么有缺陷（*p* = 0.08），要么没有（1 − *p* = 1 − 0.08 = 0.92）。

再次，问题以计算方式展示；我们只提及一个带阶乘的二项式公式。

4 个芯片有缺陷的概率是多少？

$$\begin{array}{l} {P(X = 4) = \frac{45!}{4!41!}0.08^{4}0.92^{41}} \end{array}$$

```
from scipy.stats import binom; import pandas as pd;
import matplotlib.pyplot as plt; import numpy as np;

n = 45; p = 0.08; k = 4;
p1 = binom.pmf(k=k,n=n,p=p);
print('Probability of {:d} out of {:d} = p1 = {:.4f}\n'.format(k,n,p1))

kv = np.arange(n+1);
pv = binom.pmf(k=kv,n=n,p=p);
plt.bar(kv, pv)

p2 = binom.cdf(k=k,n=n,p=p);
print('Probability of {:d} or less out of {:d} = p2 = {:.4f}\n'.
     format(k,n,p2))

p3 = 1-binom.cdf(k=k,n=n,p=p);
print('Probability of {:d} or more out of {:d} = p3 = {:.4f}\n'.
     format(k+1,n,p3))

# I would add here a calculation for different number of defective chips
kv = np.arange(11)
pv = 1-binom.cdf(k=kv,n=n,p=p);
df = pd.DataFrame({'kv':kv,'pv':pv});
print('Probability to get k or more defective chips:')
pd.set_option("display.precision", 4); print(df,'\n')

p4 = binom.cdf(k=9,n=n,p=p) - binom.cdf(k=1,n=n,p=p);
print('Probability between 2 to 9 = {:.4f}\n'.format(p4))

mu = n*p; sig = np.sqrt(n*p*(1-p));
print('mean mu = {:.4f}, standard deviation = {:.4f}'.format(mu,sig))
print('usual range {:.4f}, {:.4f} '.format(mu-2*sig, mu+2*sig))
```



```
45 个中出现 4 个的概率 = p1 = 0.1999

45 个中出现 4 个或更少的概率 = p2 = 0.7098

45 个中出现 5 个或更多的概率 = p3 = 0.2902

获得 k 个或更多缺陷芯片的概率：
    kv     pv
0    0 0.9765
1    1 0.8847
2    2 0.7090
3    3 0.4901
4    4 0.2902
5    5 0.1476
6    6 0.0650
7    7 0.0250
8    8 0.0084
9    9 0.0025
10  10 0.0007

2 到 9 之间的概率 = 0.8822

均值 mu = 3.6000，标准差 = 1.8199
通常范围 -0.0398, 7.2398
```

![图中展示了一个分布，其横轴范围从 0 到 45，纵轴表示相对频率，最高到 0.25。大部分数值集中在 0 到 10 之间，最高频率出现在 3 附近。超过 10 后频率急剧下降，在 20 到 45 之间出现次数极少。该分布严重右偏，表明数值大量集中在较低范围。](img/ufig4_26.jpg)

上图再次展示了该概率分布。

### 4.3.3 二项分布的正态近似

对于较大的样本量 `n`，二项分布可以用正态分布很好地近似。这也避免了计算可能无法直接存入计算机内存的大型阶乘 `n!`，尽管 Python 的 `binom.pmf()` 和 `binom.cdf()` 即使对于大样本量也能精确计算。

在前面关于缺陷计算机芯片的例子中，样本量并不小，`n = 45`，但分布略微右偏。让我们将样本（批次）大小增加到 `n = 300`，那么如下图所示，二项分布看起来完全呈钟形（正态分布）。

```python
from scipy.stats import binom; import pandas as pd;
import matplotlib.pyplot as plt; import numpy as np;

n = 300; p = 0.08;
kv = np.arange(50);
pv = binom.pmf(k=kv,n=n,p=p);
plt.bar(kv, pv)
```

```
<BarContainer object of 50 artists>
```

![图中展示了一个对称的钟形分布，其横轴范围从 0 到 50，纵轴表示相对频率，最高到 0.08。峰值频率出现在 25 附近，当数值向范围的低端和高端移动时，频率对称下降。该分布代表了一种正态模式，以 25 为中心，大部分数值集中在 15 到 35 之间。](img/ufig4_27.jpg)

当样本量足够大以满足 **（成功/失败）条件** 时，具有大小 `n` 和概率 `p` 的二项分布 `B(n, p)` **近似正态**：

$$\begin{array}{l} {n \cdot p \geq 10\ \ \ and\ \ \ n \cdot (1 - p) \geq 10} \end{array}$$

那么，近似的正态分布与“母体”二项分布具有相同的均值和标准差：

$$\begin{array}{l} {\mu = n \cdot p\ \ \ \ \ \ \ \ \sigma = \sqrt{n \cdot p \cdot (1 - p)}} \end{array}$$

回到缺陷芯片问题：对于 `n = 45` 和 `p = 0.08`，则

$$\begin{array}{l} {n \cdot p = 45 \cdot 0.08 = 3.6 < 10,\ \ \ n \cdot (1 - p) = 45 \cdot 0.92 = 41.4 \geq 10} \end{array}$$

因此成功/失败条件不满足，分布仍然有些偏斜，不应使用正态近似。对于 `n = 300` 和 `p = 0.08`，条件变为：

$$\begin{array}{l} {n \cdot p = 300 \cdot 0.08 = 24 \geq 10,\ \ \ n \cdot (1 - p) = 300 \cdot 0.92 = 276 \geq 10} \end{array}$$

因此成功/失败条件得到满足，分布呈钟形。在这种情况下，正态近似是合适的。

考虑有 30 个或更多缺陷芯片的概率。直接使用二项公式，我们得到：

$$\begin{array}{l} {P(X \geq 30) = \sum\limits_{k = 30}^{300}\frac{300!}{k!(300 - k)!}0.08^{k}0.92^{300 - k}} \end{array}$$

这无法直接逐项计算。Python 的 `binom.cdf()` 仍然可以给出精确答案，以便与正态近似进行比较。

```python
from scipy.stats import binom, norm;   import numpy as np;

# 精确计算
n = 300; p = 0.08;
pb = 1-binom.cdf(k=29,n=n,p=p);
print('Binomial probability 30 or more defective = pb = {:.6f}\n'.format(pb))

# 应用正态近似
print('Success/failure validity check >= 10: n*p,n*(1-p)', n*p,n*(1-p))
mu = n*p; sig = np.sqrt(n*p*(1-p));
print('mean mu = {:.4f}, standard deviation = {:.4f}'.format(mu,sig))

# 不使用连续性校正：
z = (30 - mu)/sig;   pn = 1-norm.cdf(z);
print('Standard z = {:.4f}, approx prob pn ={:.4f}'
.format(z,pn))
```

```
Binomial probability 30 or more defective = pb = 0.122641

Success/failure validity check >= 10: n*p,n*(1-p) 24.0 276.0
mean mu = 24.0000, standard deviation = 4.6989
Standard z = 1.2769, approx prob pn =0.1008
```

答案有些接近，但这不是一个合理的近似。当我们用连续概率分布近似离散分布时，需要 **连续性校正**，即根据需要加上或减去 0.5 以校正差异。

```python
# 使用连续性校正：
z = (30 -0.5 - mu)/sig; pn = 1-norm.cdf(z);
print('Standardized z = {:.4f}, approximate probability pn ={:.4f}'
.format(z,pn))
```

```
Standardized z = 1.1705, approximate probability pn =0.1209
```

使用连续性校正的近似值更接近精确答案。对于小区间的概率，这种连续性校正甚至更为重要。例如，缺陷芯片数量在 25 到 35 之间的概率是多少？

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

```
Binomial probability pb = 0.4359

Without the continuity correction:
standardized scores: z1 = 0.2128, z2 = 2.3410
approximate probability pn = 0.4061

With the continuity correction:
standardized scores: z1 = 0.1064, z2 = 2.4474
approximate probability pn = 0.4504
```

精确概率与使用连续性校正计算出的结果更为接近。

# 5 推断统计与比例检验

## 5.1 推断简介

在前面的章节中，我们阐述了统计学和概率论的主要思想。在本章中，我们将从推断统计学的主要主题开始，即从可用的样本数据对整个总体进行推断。

例如，许多民意调查机构（皮尤、盖洛普等）定期进行总统支持率民意调查。随机选择大约 1000-2000 人的样本。样本比例 `p̂` 估计真实的总体比例 `p`。考虑一个特定的民意调查，样本量 `n = 1600`，其中 660 人支持总统的表现。那么样本比例是 `p̂ = yes/total = 660/1600 = 0.4125` - **点估计**。要找到真实的总体比例 `p`，我们必须对，比如说，`N = 2.5 亿` 人进行 **普查**，这是不现实的。然而，`p̂` 近似于 `p`。



一个不同但样本量相同的随机样本会产生略有不同的样本比例，例如，`p̂` = `yes/total` = 665/1600 = 0.416。这种点估计值在不同样本之间的变化程度由**抽样误差**来量化。请注意，为了避免任何系统性误差，我们总是假设使用**无偏简单随机抽样**。

为了理解**抽样误差**的行为，让我们用一个已知的总体支持率 `p` = 0.41 来模拟其变化。在现实中这个值是未知的，但为了模拟目的，我们将其设定为这个特定值。

```python
# Simulation of Sample Proportions
import numpy as np; import seaborn as sns
from sklearn.utils import resample
p = 0.41   # true population proportion
N = 250000000; # population size
n = 1600; # sample size
numsamples = 20000 # number of samples in the simulation
numYes = p*N;
numNo = (1-p)*N;
print('numYes, numNo = {:.1f}, {:.1f}'.format(numYes, numNo))
possible_entries = np.concatenate((np.repeat(1,numYes), np.repeat(0,numNo)))
pv = np.repeat(0.0,numsamples) # sample proportions
for j in range(numsamples):
    # resample below produces a SIMPLE RANDOM SAMPLE!!!
    onesample = resample(possible_entries, n_samples=n, replace=True)
    pv[j] = np.sum( onesample == 1) / n

sns.histplot(pv,bins=14)   # create histogram of sample proportions
pvbar = np.mean(pv); # mean of sample proportions
pvsd1 = np.std(pv,ddof=1); # standard deviation of sample proportions
print('pvbar, pvsd1 = {:.4f}, {:.4f}'.format(pvbar, pvsd1))
```

```
numYes, numNo = 102500000.0, 147500000.0
pvbar, pvsd1 = 0.4101, 0.0123
```

![一张数据集的图表，x 轴范围大约从 0.36 到 0.46，y 轴标记为“计数”。柱状图在 0.41 附近达到峰值，表明这是数据集中最频繁出现的数值，并且在两侧对称地逐渐减少，类似于钟形曲线。](img/ufig5_1.jpg)

从上图可以看出，样本比例的分布（**抽样分布**）是对称的钟形（*正态分布*）。该分布的中心（*均值*）几乎与真实总体比例 `p` = 0.41 相同。抽样分布的离散程度（其标准差）被称为**标准误 SE**，这里也进行了计算。实际上，我们只从总体中抽取了一个样本，因此这样的抽样分布是观察不到的，但它提供了关于点估计值性质的宝贵信息。

如果采用较小的样本量 `n` = 400，抽样分布仍然是钟形的，并且以相同的真实总体比例为中心，但分布更加分散，如下图所示。

```python
# Simulation of Sample Proportions
import numpy as np; import seaborn as sns
from sklearn.utils import resample
p = 0.41   # true population proportion
N = 250000000; # population size
n = 400; # sample size
numsamples = 20000 # number of samples in the simulation
numYes = p*N;
numNo = (1-p)*N;
print('numYes, numNo = {:.1f}, {:.1f}'.format(numYes, numNo))
possible_entries = np.concatenate((np.repeat(1,numYes), np.repeat(0,numNo)))
pv = np.repeat(0.0,numsamples) # sample proportions
for j in range(numsamples):
    # resample below produces a SIMPLE RANDOM SAMPLE!!!
    onesample = resample(possible_entries, n_samples=n, replace=True)
    pv[j] = np.sum( onesample == 1) / n

sns.histplot(pv,bins=14)   # create histogram of sample proportions
pvbar = np.mean(pv); # mean of sample proportions
pvsd1 = np.std(pv,ddof=1); # standard deviation of sample proportions
print('pvbar, pvsd1 = {:.4f}, {:.4f}'.format(pvbar, pvsd1))
```

```
numYes, numNo = 102500000.0, 147500000.0
pvbar, pvsd1 = 0.4101, 0.0247
```

![一张数据集的图表，x 轴范围大约从 0.325 到 0.500，y 轴标记为“计数”。柱状图在 0.400 附近达到峰值，显示最高频率，并在两侧对称地逐渐减少，形成钟形分布。](img/ufig5_2.jpg)

标准误大约是 `n` = 1600 样本量时所得标准误的两倍。然而，如果样本量非常小，`n` = 25，并且真实比例 `p` = 0.1 比 0.41 更远离 0.5，那么得到的抽样分布是右偏的（非钟形），如下图所示：

```python
# Simulation of Sample Proportions
import numpy as np; import seaborn as sns
from sklearn.utils import resample
p = 0.10   # true population proportion
N = 250000000; # population size
n = 25; # sample size
numsamples = 20000 # number of samples in the simulation
numYes = p*N;
numNo = (1-p)*N;
print('numYes, numNo = {:.1f}, {:.1f}'.format(numYes, numNo))
possible_entries = np.concatenate((np.repeat(1,numYes), np.repeat(0,numNo)))
pv = np.repeat(0.0,numsamples) # sample proportions
for j in range(numsamples):
    # resample below produces a SIMPLE RANDOM SAMPLE!!!
    onesample = resample(possible_entries, n_samples=n, replace=True)
    pv[j] = np.sum( onesample == 1) / n

sns.histplot(pv,bins=10)   # create histogram of sample proportions
pvbar = np.mean(pv); # mean of sample proportions
pvsd1 = np.std(pv,ddof=1); # standard deviation of sample proportions
print('pvbar, pvsd1 = {:.4f}, {:.4f}'.format(pvbar, pvsd1))
```

```
numYes, numNo = 25000000.0, 225000000.0
pvbar, pvsd1 = 0.0999, 0.0598
```

![数据集中在 0.10 附近，随着数值增加频率逐渐降低。x 轴范围从 0.00 到 0.40，y 轴标记为“计数”。分布呈右偏。第一个区间的频率约为 1000，在 0.10 附近的数值处达到超过 5000 的峰值，然后逐渐减少。高于 0.25 的数值计数稀疏，x 轴上最高值区间的频率可以忽略不计。](img/ufig5_3.jpg)

上述模拟证实了中心极限定理：

**比例的中心极限定理：**

只要观测值是独立的，并且样本量足够大以满足**成功/失败**条件：`np` ≥ 10 且 `n(1 - p)` ≥ 10，样本比例 `p̂` 就服从均值为 `μ[p̂]` = `p`，标准差（**标准误**）为 $SE_{\hat{p}} = \sqrt{\frac{p(1 - p)}{n}}$ 的正态分布。

首先，让我们验证上述示例是否满足该中心极限定理的条件：

1.  `n` = 1600, `p` = 0.41 ⇒ `np` = 656 ≥ 10, `n(1 - p)` = 944 ≥ 10

2.  `n` = 400, `p` = 0.41 ⇒ `np` = 164 ≥ 10, `n(1 - p)` = 236 ≥ 10

3.  `n` = 25, `p` = 0.10 ⇒ `np` = 2.5 < 10, `n(1 - p)` = 22.5 ≥ 10

因此，对于前两次模拟，中心极限定理的条件成立，正态分布是一个有效的近似，但在第三种情况下条件不满足，分布呈右偏。个体观测值的独立性必须成立，并且可以通过例如抽取小于总体规模 10%的简单随机样本来确保。在样本量 `n` 超过总体规模 `N` 的 10%这种不太可能的情况下，标准误必须乘以一个**有限总体修正因子** $\sqrt{\frac{N - n}{N - 1}}$，当 `n` < 0.1`N` 时，该因子非常接近 1。

让我们将第一次模拟（`n` = 1600）的结果与中心极限定理的预测进行比较。在模拟中 `p` = 0.41；因此，对应的正态分布均值和标准误为：

$$\begin{array}{l} {\mu = p = 0.41\ \ and\ \ \ \ \ SE = \sqrt{\frac{p(1 - p)}{n}} = \sqrt{\frac{0.41(1 - 0.41)}{1600}} \approx 0.0123} \end{array}$$

理论标准误与模拟标准误 0.0122 非常接近。



实际上，真实的总体比例 `p` 是未知的。假设进行了一次 `n = 1600` 的民意调查，其中 `x = 675` 名参与者认可总统的表现，因此样本比例 `p̂ = 675/1200 ≈ 0.422`。由于真实的总体比例 `p` 未知，我们无法检验成功/失败条件，因此使用样本比例 `p̂` 进行替代：

`n*p ≈ n*p̂ = 1600 ⋅ 0.422 = 675.2 ≥ 10`

`n*(1 − p) ≈ n*(1 − p̂) = 1600 ⋅ (1 − 0.422) = 924.8 ≥ 10`

因此，样本比例近似服从正态分布，其均值和标准误为：

$$\begin{array}{l} {\mu = 0.422\ \ \ \ \ SE = \sqrt{\frac{p(1 - p)}{n}} \approx \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}} = \sqrt{\frac{0.422(1 - 0.422)}{1600}} = 0.01235} \end{array}$$

该标准误与使用精确值 `p = 0.41` 计算出的结果极其接近。

## 5.2 比例的置信区间

从上一节我们知道，样本比例服从以真实总体比例为中心的正态分布。样本比例自然会因样本而异，因此，一个合理的取值范围（**置信区间**）比单一的样本估计值能更好地描述真实的总体比例。这就像用网捕鱼，而不是试图用矛刺中它。

在满足中心极限定理（CLT）定理的条件下，`p̂` 服从正态分布，其均值和标准差（称为标准误）由下式给出：

`μ = p̂` 且 $SE = \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$。

请注意，未知的真实总体比例 `p` 已被其样本比例近似值 `p̂` 所替代。

我们知道，对于正态分布，95% 的数据位于均值约 1.96 个标准差范围内，如下图所示。

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm
xv = np.arange(-4, 4, 0.01)
plt.plot(xv, norm.pdf(xv, 0, 1))
px=np.arange(-1.96,1.96,0.01)
plt.fill_between(px,norm.pdf(px,0,1),color='r')
plt.text(-3.6,0.03,"0.025"); plt.text(3.2,0.03,"0.025")
```

```python
Text(3.2, 0.03, '0.025')
```

![一条代表正态分布的钟形曲线。x 轴两端标记为 0.025 的值，表示相等的尾部概率。曲线下方的阴影区域占据中心部分，表示在分布特定范围内的面积。两侧未着色的区域代表尾部，每个尾部的概率为 0.025。曲线围绕中心对称，符合正态分布的特性。](img/ufig5_4.jpg)

因此，区间：

$$\begin{array}{l} {点估计值 \pm 1.96 \cdot SE = \hat{p} \pm 1.96\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}} \end{array}$$

以 95%的置信度包含真实的总体比例 `p` —— **95%置信区间（CI）**。

为了更好地理解置信区间，我们进行了 100 次此类置信区间的模拟，如下图所示。每个区间的中心 `p̂` 和长度都略有不同，但大约 95%的区间包含真实的总体比例 `p`。因此，如果重复选择简单随机样本并计算置信区间的程序，预计大约 95%的最终置信区间将包含真实的总体比例。

少数置信区间不包含真实的总体比例，但这*并不*使该理论失效。这是自然抽样变异性的体现。正如一些观测值自然会出现在距离均值超过 1.96 个标准差的地方，类似地，一些点估计值自然会离真实比例更远。置信区间给出了一个合理的取值范围。其之外的值是不太合理的（可能性小得多），但并非不可能！

```python
# 样本比例的模拟
import numpy as np; import seaborn as sns
from sklearn.utils import resample; import matplotlib.pyplot as plt
p0 = 0.41    # 真实的总体比例
N = 250000000; # 总体大小
n = 1600; # 样本大小
numsamples = 100 # 模拟中的样本数量
numYes = p0*N;
numNo = (1-p0)*N;
numin = 0; # 在区间内的 p 的数量
# print('numYes, numNo = ', numYes, numNo)
possible_entries = np.concatenate((np.repeat(1,numYes), np.repeat(0,numNo)))
CIL = np.repeat(0.0,numsamples); CIR = np.repeat(0.0,numsamples);
_, ax = plt.subplots(1, 1, figsize=(6, 8))
for j in range(numsamples):
    # 下面的重采样产生的是简单随机样本！！！
    onesample = resample(possible_entries, n_samples=n, replace=True)
    phat = np.sum( onesample == 1) / n
    SE = np.sqrt(phat*(1-phat)/n)
    CIL[j] = phat - 1.96*SE
    CIR[j] = phat + 1.96*SE
    if (p0 > CIL[j] and p0 < CIR[j]):
          # 区间包含 p
          numin = numin + 1
          ax.errorbar(phat, j, lolims=True, xerr=1.96*SE, yerr=0.0,
          linestyle='', c='black')

    else:
          # 区间不包含 p
          ax.errorbar(phat, j, lolims=True, xerr=1.96*SE, yerr=0.0,
          linestyle='', c='red')

ax.axvline(p0, color='darkorange')
print('Proportion inside = ', numin/numsamples)
```

```python
Proportion inside =   0.97
```

![一个由 100 个水平误差条组成的垂直数组，每个误差条以三角形标记为中心。x 轴范围从 0.36 到 0.46，y 轴范围从 0 到 100。一条位于约 0.40 的垂直线作为参考点。图表底部的三个误差条和三角形被突出显示，表示与其他部分的偏差。](img/ufig5_5.jpg)

**示例**

抽取一个 `n = 1600` 名随机选民的样本，其中 `x = 675` 人认可总统的表现。构建并解释总体比例的 95%置信区间。

```python
import numpy as np; from scipy.stats import norm; import pandas as pd
alpha = 0.05 # 对应于 95%置信水平的误差水平
x = 675; # "是"的数量
n = 1600; # 样本大小
phat = x/n # 样本比例
print('success/failure conditions n*phat, n*(1-phat) <=10?? ', n*phat,
  n*(1-phat))

SE = np.sqrt(phat*(1-phat)/n);   # 标准误
zstar = norm.ppf(1-alpha/2);     # z 临界值
MarginErr = zstar*SE; # 误差范围
CIL = phat - MarginErr;   CIR = phat + MarginErr;
df = pd.DataFrame({'phat':phat,'SE':SE,'zstar':zstar,    \
                   'MarginErr':MarginErr,'CIL':CIL,'CIR':CIR},index=[0]);
pd.set_option("display.precision", 4); print(df,'\n')
```

```python
success/failure conditions n*phat, n*(1-phat) <=10??   675.0 925.0
        phat    SE zstar MarginErr    CIL    CIR
    0 0.4219 0.0123  1.96    0.0242 0.3977 0.4461
```

解释是：我们有 95%的把握认为，认可总统表现的美国选民的实际比例在 `CIL = 0.400` 和 `CIR = 0.446` 之间。

### 5.2.1 通用置信区间

最常见的置信水平是 95%，但可以使用任何置信水平 `1 − α`，其对应于 `α` 水平的误差。下图显示了标准正态曲线上 90%、95%和 99%的置信水平区域。




# 置信区间与临界值

## 代码与输出

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import norm; import pandas as pd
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
axs[1].text(-3.6,0.03,"0.025"); axs[1].text(3.2,0.03,"0.025")

axs[2].plot(xv, norm.pdf(xv, 0, 1))
px=np.arange(-zstar[2],zstar[2],0.01)
axs[2].fill_between(px,norm.pdf(px,0,1),color='r')
axs[2].text(-3.6,0.03,"0.005"); axs[2].text(3.2,0.03,"0.005")
df
```

```
      ConfLevel   alpha      zstar
0        0.90    0.10   1.644854
1        0.95    0.05   1.959964
2        0.99    0.01   2.575829
```

![三条正态分布曲线，曲线下方的阴影区域突出了概率。顶部图的总概率为 0.90，对称分布在两侧尾部，每侧 0.05。中间图表示概率为 0.95，每侧尾部留下 0.025。底部图显示概率为 0.99，每侧尾部为 0.005。x 轴范围从-4 到 4，y 轴高度反映了曲线的峰值密度，范围从 0.0 到 0.4。](img/ufig5_6.jpg)

## 临界值与置信区间

临界值 `z*` 的确定方式是，使得标准正态分布 `N(0, 1)` 下 `-z*` 与 `z*` 之间的面积对应于置信水平。上述 Python 代码中给出了标准水平对应的 `z*` 边界。

对于任意临界值 `z*`，**一般置信区间**为：

$$\begin{array}{l} {point\ estimate \pm z^{\star} \cdot SE = \hat{p} \pm z^{\star}\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}} \end{array}$$(5.1)

随着置信水平的提高，中间置信区域的面积增大，因此相应的**临界值 `z*` 边界**增大，区间变得更宽。因此，我们更有把握，但把握的是一个更宽的区间。再次使用捕鱼的类比：为了更确定地捕到鱼，必须使用更宽的网（**权衡关系**）。

用**误差范围 `e`** 来书写置信区间是最好的方式：

$$\begin{array}{l} {e = z^{\star} \cdot SE = z^{\star}\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}\ \ \ \ \ \ \ \ \ \ \ \Rightarrow\ \ \ \ \ \ \ \ CI = \hat{p} \pm e} \end{array}$$(5.2)

## 示例

在前面的例子中，构建 90%、95% 和 99% 的置信区间。

```python
import numpy as np; from scipy.stats import norm; import pandas as pd
ConfLevel = np.array([0.9,0.95,0.99]) # confidence level
alpha = 1-ConfLevel # error level corresponding to confidence level
x = 675; # number of Yes
n = 1600; # sample size
phat = x/n # sample proportion
print('sample proportion phat = ', x ,'/',n,'=',phat)
print('success/failure conditions n*phat, n*(1-phat) <=10?? ', n*phat,
  n*(1-phat))

SE = np.sqrt(phat*(1-phat)/n);   # standard error
print('Standard error = sqrt(phat*(1-phat)/n) = ',SE)
zstar = norm.ppf(1-alpha/2);     # z critical
MarginErr = zstar*SE; # margin of error
CIL = phat - MarginErr;   CIR = phat + MarginErr;
df = pd.DataFrame({'ConfLevel':ConfLevel,'alpha':alpha,'zstar':zstar,'SE':
  SE,   \
                    'e':MarginErr,'phat':phat,'CIL':CIL,'CIR':CIR});
pd.set_option("display.precision", 4); df
```

```
sample proportion phat = 675 / 1600 = 0.421875
success/failure conditions n*phat, n*(1-phat) <=10?? 675.0 925.0
Standard error = sqrt(phat*(1-phat)/n) = 0.012346469241624303
```

```
      ConfLevel   alpha    zstar       SE        e     phat      CIL      CIR
0        0.90    0.10   1.6449   0.0123   0.0203   0.4219   0.4016   0.4422
1        0.95    0.05   1.9600   0.0123   0.0242   0.4219   0.3977   0.4461
2        0.99    0.01   2.5758   0.0123   0.0318   0.4219   0.3901   0.4537
```

上表逐列显示了每个置信水平的所有步骤。样本比例 $\hat{p} = \frac{x}{n} = \frac{675}{1600} \approx 0.422$ 和标准误差 $SE = \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}} \approx \sqrt{\frac{0.422(1 - 0.422)}{1600}} \approx 0.0123$ 与水平无关。误差范围是乘积 `e = z* * SE`，它随置信水平增加而增加。置信区间是 `p̂ ± e`，随着置信水平的提高，它变得越来越宽。

对置信区间的解释存在一些常见错误。首先，上述置信区间适用于*整个美国选民总体的总体比例*。置信区间**不能**预测来自另一个样本的样本比例！例如，如果收集另一个 1600 名选民的随机样本，那么说前一个例子中获得的区间 (39.01%, 45.37%) 有 99% 的机会包含一个新的样本比例，这是*错误*的。此外，最好避免使用不正确的语言，暗示真实的总体比例有，比如说，99% 的机会*落入*上述置信区间内。真实的总体比例是一个固定数字——它不会变化。相反，置信区间是可变的，并且有（一定的）机会包含（捕获）真实的总体比例。

### 5.2.2 比例置信区间的更多示例

**示例**

一家公司声称其产品中只有约 8% 可能有缺陷。随机抽取 `n = 100` 个产品样本，其中 `x = 10` 个被发现有缺陷。构建 90%、95% 和 99% 的置信区间并解释结果。

编写一个 Python 通用函数来一次性计算所有置信区间要高效得多。

```python
def OneProportionCI(x,n,ConfidenceLevels):
    import numpy as np; from scipy.stats import norm; import pandas as pd
    import matplotlib.pyplot as plt
    print('One Proportion Confidence Interval function')
    print('Number of successes x = ', x)
    print('Sample size n = ', n)
    print('Confidence Levels',ConfidenceLevels)

    phat = x/n; phat # sample proportion
    print('sample proportion phat = {:.2f}/{:d} = {:.4f}'.format(x,n,phat))

    ConfLevel = np.array(ConfidenceLevels) # confidence level
    alpha = 1-ConfLevel # error level corresponding to confidence level
    print('success/failure: n*phat = {:.3f}, n*(1-phat) = {:.3f} <=10?? '
            .format(n*phat, n*(1-phat)))
    SEci = np.sqrt(phat*(1-phat)/n);     # standard error for CI
    print('Standard Error = SEci =sqrt(phat*(1-phat)/n) =')
    print('        sqrt({:.4f}*(1-{:.4f})/{:d}) = {:.4f}'.
      format(phat,phat,n,SEci))

    zstar = norm.ppf(1-alpha/2);      # z critical
    MarginErr = zstar*SEci; # margin of error
    CIL = phat - MarginErr;    CIR = phat + MarginErr;
    df = pd.DataFrame({'ConfLevel':ConfLevel,'zstar':zstar,'SEci':SEci,    \
                       'MarginErr':MarginErr,'phat':phat,'CIL':CIL,'CIR':CIR});
    pd.set_option("display.precision", 4); print(df,'\n')

OneProportionCI(x=10,n=100,ConfidenceLevels=[0.9,0.95,0.99])
```




# 单比例置信区间

```
One Proportion Confidence Interval function
    Number of successes x = 10
    Sample size n = 100
    Confidence Levels [0.9, 0.95, 0.99]
    sample proportion phat = 10.00/100 = 0.1000
    success/failure: n*phat = 10.000, n*(1-phat)   = 90.000   <=10??
    Standard Error = SEci =sqrt(phat*(1-phat)/n)   =
           sqrt(0.1000*(1-0.1000)/100) = 0.0300
       ConfLevel   zstar SEci MarginErr phat          CIL      CIR
    0       0.90 1.6449 0.03       0.0493   0.1    0.0507   0.1493
    1       0.95 1.9600 0.03       0.0588   0.1    0.0412   0.1588
    2       0.99 2.5758 0.03       0.0773   0.1    0.0227   0.1773
```

最常见的 95%置信区间包含了声称的 8%缺陷品比例，因此*没有理由拒绝公司的声称*。事实上，在这种情况下，所有常见的置信水平产生的区间都包含了声称的 8%。

## 示例

为了评估一种新药的有效性，随机抽取了*n* = 159 名患者，其中 86%的人对该药有效。该公司声称其有效率至少为 80%。构建 90%、95%和 99%的置信区间并解释结果。

在这种情况下，没有给出药物有效的实际人数，而是一个百分比——86%。因此，它通过*x* = 0.86 ⋅ 159 即时计算。

$$\begin{array}{l} {\hat{p} = \frac{x}{n}\ \ \ \ \Rightarrow\ \ \ \ \ x = \hat{p} \cdot n} \end{array}$$

```
[ ]: OneProportionCI(x=0.86*159,n=159,ConfidenceLevels=[0.9,0.95,0.99])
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
       ConfLevel  zstar   SEci    MarginErr phat    CIL    CIR
    0       0.90 1.6449 0.0275       0.0453 0.86 0.8147 0.9053
    1       0.95 1.9600 0.0275       0.0539 0.86 0.8061 0.9139
    2       0.99 2.5758 0.0275       0.0709 0.86 0.7891 0.9309
```

90%和 95%的置信区间完全高于 80%，证实了公司的声称，但 99%的置信区间则不然。因此，置信水平的选择会产生影响。置信水平的选择*没有对错之分*；它是一个由成本效益分析指导的主观决定。如果市场上已经有一种成熟的药物，可能需要更高的 99%置信水平。另一方面，如果根本没有药物，也许应该使用 90%的置信水平，以给这种药物更多的机会。

## 示例

一项针对美国成年人的民意调查发现，310 名共和党人中有 26%支持一个通用的“国家健康计划”。一位政治家声称超过 1/3 的共和党人支持这样的计划。构建标准置信区间并解释结果。

```
[ ]: OneProportionCI(x=310*0.26,n=310,ConfidenceLevels=[0.9,0.95,0.99])
```

```
One Proportion Confidence Interval function
    Number of successes x = 80.60000000000001
    Sample size n = 310
    Confidence Levels [0.9, 0.95, 0.99]
    sample proportion phat = 80.60/310 = 0.2600
    success/failure: n*phat = 80.600, n*(1-phat) =   229.400    <=10??
    Standard Error = SEci =sqrt(phat*(1-phat)/n) =
           sqrt(0.2600*(1-0.2600)/310) = 0.0249
       ConfLevel   zstar    SEci MarginErr phat          CIL       CIR
    0       0.90 1.6449 0.0249       0.0410 0.26     0.2190    0.3010
    1       0.95 1.9600 0.0249       0.0488 0.26     0.2112    0.3088
    2       0.99 2.5758 0.0249       0.0642 0.26     0.1958    0.3242
```

最常见的 95%置信区间远低于 1/3 ≈ 0.3333 = 33.33%；因此，该声称可以被拒绝。事实上，在这种情况下，所有常见的置信水平产生的置信区间都低于声称的 1/3。

```
[ ]:
```

## 5.3 比例的假设检验

在许多情况下，关于总体的声称需要一个具有预定义确定性的直接答案，这需要一个**假设检验框架**。我们将通过一个例子来介绍它。

### 示例

一位政治家声称，民众对州长实施两届任期限制持中立态度（50%支持，50%不支持）。对*n* = 1200 名可能的选民进行了民意调查，其中*x* = 550 人支持。在 5%的*误差（显著性水平）*下调查这一假设声称。

第一步是陈述**原假设和备择假设**。**原假设**通常是怀疑的观点（“无差异”），与现状一致。**备择假设**是拒绝这种现状。在这个问题中，它将是*不是 50/50*，即存在某种偏好——多数支持或多数反对（*双侧*备择）。

**H0** : *p* = 0.5（有 50%的人支持任期限制）。

**H1** : *p* ≠ 0.5（支持任期限制的人少于 50%或多于 50%）。

假设检验确定样本比例$\hat{p} = \frac{550}{1200} = 0.4583$是否与声称的原假设比例*p*[0] = 0.5 有显著差异。

在假设检验中，总是**最初假设原假设 H0 为真**。然后，找到观察到实际数据或更极端数据的概率（**p 值**）。因此，假设 H0: *p* = 0.5 为真，设定了**原比例*p*[0] = 0.5**，用于所有计算。

首先，检查中心极限定理的适用条件：

1.  民意调查基于简单随机样本，因此*独立性*成立。

2.  *n* ⋅ *p*[0] = 1200 ⋅ 0.5 = 600 ≥ 10 且 *n* ⋅ (1 − *p*[0]) = 1200 ⋅ 0.5 = 600 ≥ 10 ⇒ 成功/失败条件成立。

因此，样本比例*p̂*的分布（**原分布**）是正态的，其均值和标准差由下式给出：

*μ* = *p*[0] = 0.5 且 $SE = \sqrt{\frac{p_{0}(1 - p_{0})}{n}}$ = $\sqrt{\frac{0.5(1 - 0.5)}{1200}} = 0.014$。

对于上一节的置信区间方法，在成功/失败条件和标准误差（SE）计算中使用了*p* = *p̂*。现在，假设 H0 为真，因此使用*p* = *p*[0]。

**p 值**是在以*p*[0] = 0.5 为中心、标准误差*SE* = 0.014 的钟形原分布下，观察到抽样比例*p̂* = *x*/*n* = 0.4583 或更极端数据的概率。

备择假设*H*1 : *p* ≠ 0.5 是双侧的；因此必须考虑左右两个尾部。正态分布是对称的，因此 p 值可以计算为单个尾部面积的两倍（见下图）。

为了找到这个尾部面积，我们首先找到对应于观测到的*p̂* = 0.458 的 z 值：

$$\begin{array}{l} {z = \frac{\hat{p} - p_{0}}{SE} = \frac{0.458 - 0.5}{0.014} = - 2.887} \end{array}$$

然后，使用 Python 找到尾部下的面积并乘以 2，得到 p 值 = 0.0038924。它衡量了观察到样本比例*p̂* = 0.458 或更极端数据的可能性，并且远小于给定的显著性（误差）水平*α* = 0.05，因此可以拒绝最初的假设 H0: *p* = 0.5。因此，支持州长两届任期限制的选民比例*p̂* = 0.458 与 0.5 = 50%有显著差异。请注意，即使*p̂* = 0.458 < 0.5，事后将备择假设 H1: *p* ≠ 0.5 更改为单侧 H1: *p* < 0.5 也是不正确的。这将产生负面的准确性影响，正如后面将解释的那样。

使用下面代码中的置信区间方法，我们有 95%的把握（对于 5%的显著性误差率），真实总体比例在 43.01%和 48.65%之间，这不包含声称的 H0: *p* = 0.5。这证实了我们拒绝 H0 的结论。



请注意，使用 `p̂` 计算的置信区间标准误：$SEci = \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$ *不同于* 使用 `p0` 计算的假设检验标准误：$SE = \sqrt{\frac{p_{0}(1 - p_{0})}{n}}$。因此，在少数**临界情况**下，关于接受或拒绝 H0 的结论可能相反。在关于均值假设检验的第 7 章中，置信区间的标准误将与假设检验的标准误相同，因此结论将始终一致。下面的 Python 代码将这些步骤总结为一个函数。

```python
 [38]: def OneProportionTest(x,n,p0,ConfidenceLevels):
        import numpy as np; from scipy.stats import norm; import pandas as pd
        import matplotlib.pyplot as plt
        print('One Proportion Test function')
        print('Number of successes x = ', x)
        print('Sample size n = ', n)
        print('Null hypothesis claimed proportion p0 = ', p0)
        print('Confidence Levels',ConfidenceLevels,'\n')

        print('H0: p = p0')
        print('H1: p not p0   or one-sided test\n')

        phat = x/n; phat # sample proportion
        print('sample proportion phat = {:.2f}/{:d} = {:.4f}'.format(x,n,phat))

         print('Hypothesis Testing Approach:')
         print('success/failure: n*p0 = {:.4f}, n*(1-p0) = {:.4f} <=10?? '
                 .format(n*p0, n*(1-p0)))
         SE = np.sqrt(p0*(1-p0)/n); # standard error
         print('Standard Error = SE =sqrt(p0*(1-p0)/n) =')
         print('         sqrt({:.4f}*(1-{:.4f})/{:d}) = {:.4f}'.format(p0,p0,n,SE))
         z = (phat-p0)/SE;     # standardized statistic
         print('Standardized z = (phat-p0)/SE = ({:.4f}-{:.4f})/{:.4f}={:.4f}'
                  .format(phat,p0,SE,z))
         pval2 = 2*(1-norm.cdf(np.abs(z)));    # 2 sided p-value
         print('P-values: 2-sided = {:.10f}, 1-sided ={:.10f}\n'.format(pval2,pval2/
       2))

        # P-value graphical illustration FYI-----------------------------
        fig, axs = plt.subplots(1, 2, figsize=(10, 3), sharey=False)
        xv = np.arange(p0-4*SE, p0+4*SE, 0.001); diff = np.abs(p0-phat)
        axs[0].plot(xv, norm.pdf(xv, p0, SE))
        xL=np.arange(p0-4*SE,p0-diff,0.001)
        axs[0].fill_between(xL,norm.pdf(xL,p0,SE),color='r')
        xR=np.arange(p0+diff,p0+4*SE,0.001)
        axs[0].fill_between(xR,norm.pdf(xR,p0,SE),color='b')
        xv = np.arange(-4, 4, 0.001)
        axs[1].plot(xv, norm.pdf(xv, 0, 1))
        xL=np.arange(-4,-np.abs(z),0.001)
        axs[1].fill_between(xL,norm.pdf(xL,0,1),color='r')
        xR=np.arange(np.abs(z),4,0.001)
        axs[1].fill_between(xR,norm.pdf(xR,0,1),color='b')
        #------------------------------------------------------------------

         ConfLevel = np.array(ConfidenceLevels) # confidence level
         alpha = 1-ConfLevel # error level corresponding to confidence level
         print('Confidence Interval Approach: \n')
         print('success/failure: n*phat = {:.3f}, n*(1-phat) = {:.3f} <=10?? '
                 .format(n*phat, n*(1-phat)))
         SEci = np.sqrt(phat*(1-phat)/n);     # standard error for CI
         print('Standard Error = SEci =sqrt(phat*(1-phat)/n) =')
         print('        sqrt({:.4f}*(1-{:.4f})/{:d} = {:.4f} )'.
       format(phat,phat,n,SEci))

         zstar = norm.ppf(1-alpha/2);      # z critical
         MarginErr = zstar*SEci; # margin of error
         CIL = phat - MarginErr;    CIR = phat + MarginErr;
       df = pd.DataFrame({'ConfLevel':ConfLevel,'zstar':zstar,'SEci':SEci,   \
                         'MarginErr':MarginErr,'phat':phat,'CIL':CIL,'CIR':CIR});
       pd.set_option("display.precision", 4); print(df,'\n')
```

```python
 [ ]: OneProportionTest(x=550,n=1200,p0=0.5,ConfidenceLevels=[0.9,0.95,0.99])
```

```
 One Proportion Test function
    Number of successes x = 550
    Sample size n = 1200
    Null hypothesis claimed proportion p0 =   0.5
    Confidence Levels [0.9, 0.95, 0.99]

    H0: p = p0
    H1: p not p0   or one-sided test

    sample proportion phat = 550.00/1200 = 0.4583
    Hypothesis Testing Approach:
    success/failure: n*p0 = 600.0000, n*(1-p0) = 600.0000 <=10??
    Standard Error = SE =sqrt(p0*(1-p0)/n) =
            sqrt(0.5000*(1-0.5000)/1200) = 0.0144
    Standardized z = (phat-p0)/SE = (0.4583-0.5000)/0.0144=-2.8868
    P-values: 2-sided = 0.0038924171, 1-sided =0.0019462086

    Confidence Interval Approach:

    success/failure: n*phat = 550.000, n*(1-phat) = 650.000   <=10??
    Standard Error = SEci =sqrt(phat*(1-phat)/n) =
           sqrt(0.4583*(1-0.4583)/1200 = 0.0144 )
       ConfLevel   zstar  SEci    MarginErr   phat    CIL       CIR
    0       0.90 1.6449 0.0144       0.0237 0.4583 0.4347     0.4820
    1       0.95 1.9600 0.0144       0.0282 0.4583 0.4301     0.4865
    2       0.99 2.5758 0.0144       0.0370 0.4583 0.4213     0.4954
```

![两个概率密度函数图。左图显示一条以 0.5 为中心的正态分布曲线，x 轴范围从 0.44 到 0.56，y 轴峰值约为 27。右图显示一条标准正态分布曲线，x 轴范围从-4 到 4，y 轴峰值约为 0.4。两幅图中都有小的红色和蓝色阴影区域，分别突出显示了下尾和上尾。](img/ufig5_7.jpg)

### 5.3.1 更多比例假设检验示例

**示例**

一家公司声称其产品中只有约 9%是次品。随机抽取了 120 个产品样本，发现其中有 14 个是次品。在 5%的显著性水平下检验该公司的声明。

**H0** : `p` = 0.09（公司的声明 - **假设为真**）。

**H1** : `p` ≠ 0.09（与他们的声明不符）。

```python
 [ ]: OneProportionTest(x=14,n=120,p0=0.09,ConfidenceLevels=[0.9,0.95,0.99])
```

```
 One Proportion Test function
    Number of successes x = 14
    Sample size n = 120
    Null hypothesis claimed proportion p0 =   0.09
    Confidence Levels [0.9, 0.95, 0.99]

    H0: p = p0
    H1: p not p0   or one-sided test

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
       ConfLevel  zstar   SEci    MarginErr   phat    CIL    CIR
    0       0.90 1.6449 0.0293       0.0482 0.1167 0.0685 0.1649
    1       0.95 1.9600 0.0293       0.0574 0.1167 0.0592 0.1741
    2       0.99 2.5758 0.0293       0.0755 0.1167 0.0412 0.1922
```

![两个概率密度函数图：左图表示一条正态分布曲线，x 轴范围从 0 到 0.2，y 轴峰值约为 15。右图描绘一条标准正态分布曲线，x 轴范围从-4 到 4，y 轴峰值约为 0.4。红色和蓝色阴影区域分别表示下尾和上尾。](img/ufig5_8.jpg)

该假设检验试图推断样本比例 `p̂` = 0.117 是否与 H0: `p0` = 0.09 存在显著差异。这个零值 `p0` 用于检查中心极限定理的假设条件。假设产品样本是简单随机样本，因此观测值是*独立的*。此外，上面的代码显示 `n` ⋅ `p0` ≥ 10 且 `n` ⋅ (1 − `p0`) ≥ 10，因此成功/失败条件得到满足。因此，`p̂` 的抽样分布（**零分布**）是正态的，其均值和标准差由 `μ` = `p0` 和 $SE = \sqrt{\frac{p_{0}(1 - p_{0})}{n}}$ 给出（见上面的代码）。



`p 值`是在这个钟形正态零分布下，观察到样本比例`p̂`或更极端情况的概率。与观察到的`p̂`对应的`z`值为：

$$\begin{array}{l} {z = \frac{\hat{p} - p_{0}}{SE} = \frac{0.117 - 0.09}{0.026} = 1.021} \end{array}$$

备择假设`H1 : p ≠ p[0]`是双侧的，因此两侧尾部概率之和为`p 值 = 0.3073751 > 0.05 = α`。因此，*没有*足够的证据拒绝初始假设`H0: p = p[0]`——没有理由拒绝公司的声明。

此外，从置信区间方法来看，我们有 95%的把握（对应 5%的显著性误差率）认为真实总体比例在 5.92%到 17.41%之间，这个区间包含了所声称的`H0: p = 0.09`。这证实了*不*拒绝`H0`的结论。

## 示例

某国约 7%的人口是左撇子。其余是右撇子，约 1%是双手通用（无优势手）。在某地区随机抽取的 300 名儿童样本中，有 32 名是左撇子。这些数据是否提供了证据表明该地区儿童的 7%值不准确？使用更严格的 1%显著性水平。

**H0** : `p = 0.07`（标准比例 - **假设为真**）。

**H1** : `p ≠ 0.07`（非标准比例）。

```
 [ ]: OneProportionTest(x=32,n=300,p0=0.07,ConfidenceLevels=[0.9,0.95,0.99])
```

```
 One Proportion Test function
    Number of successes x = 32
    Sample size n = 300
    Null hypothesis claimed proportion p0 =   0.07
    Confidence Levels [0.9, 0.95, 0.99]

    H0: p = p0
    H1: p not p0   or one-sided test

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
       ConfLevel   zstar    SEci MarginErr     phat     CIL    CIR
    0       0.90 1.6449 0.0178       0.0293 0.1067 0.0774 0.1360
    1       0.95 1.9600 0.0178       0.0349 0.1067 0.0717 0.1416
    2       0.99 2.5758 0.0178       0.0459 0.1067 0.0608 0.1526
```

![概率密度函数在 0.065 附近有一个峰值，范围大约在 0.02 到 0.12 之间。曲线下的高亮区域包括 0.02 到 0.04 附近的红色区域和 0.10 到 0.12 附近的蓝色区域。另一个类似的概率密度函数在 0.40 附近有一个峰值，范围大约在负 4 到 4 之间。高亮区域包括负 4 到负 3 的红色区域和 3 到 4 的蓝色区域。](img/ufig5_9.jpg)

假设检验试图推断样本比例`p̂ = 0.107`是否与`H0: p[0] = 0.07`有显著差异。这个零值`p[0]`用于检验中心极限定理的假设。假设儿童样本是简单随机样本，因此观测值是*独立的*。此外，上面的代码显示`n ⋅ p[0] ≥ 10`且`n ⋅ (1 − p[0]) ≥ 10`，因此成功/失败条件得到满足。因此，`p̂`的抽样分布（**零分布**）是正态的，其均值和标准差由`μ = p[0]`和$SE = \sqrt{\frac{p_{0}(1 - p_{0})}{n}}$给出（参见代码和上图）。

`p 值`是在这个钟形正态零分布下，观察到样本比例`p̂`或更极端情况的概率。

与观察到的`p̂`对应的`z`值为：

$$\begin{array}{l} {z = \frac{\hat{p} - p_{0}}{SE} = \frac{0.107 - 0.07}{0.015} = 2.489} \end{array}$$

备择假设`H1 : p ≠ p[0]`是双侧的，因此两侧尾部概率之和为`p 值 = 0.0128069 > 0.01 = α`。因此，*没有*足够的证据拒绝初始假设`H0: p = p[0]`——没有理由拒绝零假设。但请注意，如果我们使用通常的`α = 0.05`水平，我们本应拒绝`H0`。

此外，从置信区间方法来看，我们有 99%的把握（对应 1%的显著性误差率）认为真实总体比例在 6.08%到 15.26%之间，这个区间包含了所声称的`H0: p = 0.07`。这证实了我们不拒绝`H0`的结论。再次注意，在 95%水平下，置信区间在 7.17%到 14.16%之间，不包含`H0: p = 0.07`，这将导致拒绝`H0`。

到目前为止，只考虑了双侧假设检验。通常事先不知道数据会落在哪一边，因此这是一种更安全、更保守的方法（医学研究通常是双侧的）。单侧假设可能会*忽略支持相反结论的数据*，但单侧检验仍然相当常见。这里有一个例子。

## 示例

一个学区声称**至少**80%的学生通过了 SAT 考试。州教育委员会需要核实他们的声明。在随机抽取的 200 名学生样本中，有 149 人通过。在 5%的误差水平下进行检验。

上面编写的 Python 函数对于单侧检验不需要任何更改，因为它总是打印双侧和单侧 p 值（单侧 p 值只是双侧的一半）。然而，解释发生了变化。

问题表述中的“至少”意味着**单侧检验**，州委员会试图反驳学区的声明，因此备择假设在左侧。单侧检验是反驳还是支持声明，这是一个有些微妙但重要的决定。

**H0** : `p = 0.80`（学区声明 - **假设为真**）。

**H1** : `p < 0.80`（试图反驳他们的声明）。

```
 [ ]: OneProportionTest(x=149,n=200,p0=0.80,ConfidenceLevels=[0.9,0.95,0.99])
```

```
 One Proportion Test function
    Number of successes x = 149
    Sample size n = 200
    Null hypothesis claimed proportion p0 =   0.8
    Confidence Levels [0.9, 0.95, 0.99]

    H0: p = p0
    H1: p not p0   or one-sided test

    sample proportion phat = 149.00/200 = 0.7450
    Hypothesis Testing Approach:
    success/failure: n*p0 = 160.0000, n*(1-p0) = 40.0000 <=10??
    Standard Error = SE =sqrt(p0*(1-p0)/n) =
            sqrt(0.8000*(1-0.8000)/200) = 0.0283
    Standardized z = (phat-p0)/SE = (0.7450-0.8000)/0.0283=-1.9445
    P-values: 2-sided = 0.0518299272, 1-sided =0.0259149636

    Confidence Interval Approach:

    success/failure: n*phat = 149.000, n*(1-phat) =   51.000   <=10??
    Standard Error = SEci =sqrt(phat*(1-phat)/n) =
           sqrt(0.7450*(1-0.7450)/200 = 0.0308 )
       ConfLevel   zstar    SEci MarginErr    phat       CIL      CIR
    0       0.90 1.6449 0.0308       0.0507 0.745     0.6943   0.7957
    1       0.95 1.9600 0.0308       0.0604 0.745     0.6846   0.8054
    2       0.99 2.5758 0.0308       0.0794 0.745     0.6656   0.8244
```

![一个概率密度函数在 0.80 附近有一个峰值，范围大约在 0.70 到 0.90 之间。高亮的红色区域在 0.70 到 0.75 之间，蓝色区域在 0.85 到 0.90 之间。另一个类似的概率密度函数在 0.40 附近有一个峰值，覆盖范围大约从负 4 到 4。高亮的红色区域从负 4 到负 3，蓝色区域从 3 到 4。](img/ufig5_10.jpg)



# 假设检验：单比例检验

## 第一个示例：检验比例是否显著低于假设值

假设检验试图推断样本比例 *p̂* = 0.745 是否显著**低于**原假设 H0: *p*[0] = 0.80。这个原假设值 *p*[0] 用于检验中心极限定理（CLT）的假设。假设学生样本是简单随机样本，因此观测值是*独立的*。此外，上述代码显示 *n* ⋅ *p*[0] ≥ 10 且 *n* ⋅ (1 − *p*[0]) ≥ 10，因此成功/失败条件得到满足。因此，*p̂* 的抽样分布（**原分布**）是正态分布，其均值和标准差由 *μ* = *p*[0] 和 $SE = \sqrt{\frac{p_{0}(1 - p_{0})}{n}}$ 给出（见上述代码）。

**p 值**是在这个钟形正态原分布下，观测到样本比例 *p̂* 或更极端（向左）值的概率。

对应于观测 *p̂* 的 z 值为：

$$\begin{array}{l} {z = \frac{\hat{p} - p_{0}}{SE} = \frac{0.745 - 0.8}{0.028} = - 1.944} \end{array}$$

备择假设 H1: *p* < 0.80 是单侧的，因此只有左侧尾部面积给出 p 值 = 0.025915 < 0.05 = *α*。因此，州官员可以拒绝该地区的声明。我的代码提供了双侧和单侧 p 值。如果进行双侧检验，则 p 值 = 0.0518299 > 0.05，因此我们将无法拒绝 H0。

请注意，单侧检验实际上使错误机会加倍。

如果 *p̂* < *p*[0]，单侧备择假设 H1: *p* < *p*[0] 意味着原分布下部 5% 尾部中的任何观测都会拒绝 H0。

如果 *p̂* > *p*[0]，单侧备择假设 H1: *p* > *p*[0] 意味着原分布上部 5% 尾部中的任何观测都会拒绝 H0。

然而，如果 H0 实际上是正确的，那么现在有 10% 的机会位于两个尾部之一，而不是 5%。

之前介绍的置信区间方法总是双侧的，因此置信水平必须调整为 1 − 2*α* = 0.90，而不是 1 − *α* = 0.95。因此，我们有 90% 的置信度（10% 的显著性误差）认为区间 (69.43%, 79.57%) 包含真实总体比例。该区间不包含声称的 H0: *p* = 0.80，这证实了拒绝 H0。请注意，95% 置信区间 (68.46%, 80.54%) 包含声称的 H0: *p* = 0.8，因此结论将是相反的。这强调了单侧检验在假设左或右方向之外，还存在前述精度损失的困难。

请注意，如果，比如说，165 名学生通过了测试，那么 *p̂* = 165/200 = 0.825 > 0.80。因此，*p̂* 已经与备择假设 *H*1 : *p* < 0.80 相反；因此继续计算是没有意义的——数据支持 H0。只有因为实际的 *p̂* = 149/200 = 0.745 < 0.80，继续才有意义。

此外，如果样本比例低于声称的 80%，那么问题就变成了它是否显著低于。例如，假设 $\hat{p} = \frac{155}{200} = 0.775 < 0.80$，那么下面的代码和图表给出了一个非常大的 p 值，我们无法拒绝 H0。因此，*p̂* 不仅要低于 0.80，而且必须足够低才能拒绝它。

```
 [ ]: OneProportionTest(x=155,n=200,p0=0.80,ConfidenceLevels=[0.9,0.95,0.99])
```

```
 One Proportion Test function
    Number of successes x = 155
    Sample size n = 200
    Null hypothesis claimed proportion p0 =   0.8
    Confidence Levels [0.9, 0.95, 0.99]

    H0: p = p0
    H1: p not p0   or one-sided test

    sample proportion phat = 155.00/200 = 0.7750
    Hypothesis Testing Approach:
    success/failure: n*p0 = 160.0000, n*(1-p0) = 40.0000 <=10??
    Standard Error = SE =sqrt(p0*(1-p0)/n) =
            sqrt(0.8000*(1-0.8000)/200) = 0.0283
    Standardized z = (phat-p0)/SE = (0.7750-0.8000)/0.0283=-0.8839
    P-values: 2-sided = 0.3767591178, 1-sided =0.1883795589

    Confidence Interval Approach:

    success/failure: n*phat = 155.000, n*(1-phat) =   45.000   <=10??
    Standard Error = SEci =sqrt(phat*(1-phat)/n) =
           sqrt(0.7750*(1-0.7750)/200 = 0.0295 )
       ConfLevel  zstar   SEci    MarginErr  phat        CIL      CIR
    0       0.90 1.6449 0.0295       0.0486 0.775     0.7264   0.8236
    1       0.95 1.9600 0.0295       0.0579 0.775     0.7171   0.8329
    2       0.99 2.5758 0.0295       0.0761 0.775     0.6989   0.8511
```

![一个概率密度函数在 0.80 附近达到峰值，范围大约从 0.70 到 0.90。红色阴影区域覆盖 0.70 到 0.80，而蓝色阴影区域覆盖 0.80 到 0.90。另一个概率密度函数在 0 附近达到峰值，范围大约从-4 到 4。红色阴影区域从-4 延伸到 0，而蓝色阴影区域从 0 延伸到 4。](img/ufig5_11.jpg)

## 第二个示例：检验比例是否显著高于假设值

下一个示例也是单侧的，旨在证实而非反驳假设。

**示例**

假设随机抽取了 1000 名顶尖州立大学的学生，其中 629 名学生来自本州。我们能否在 5% 的显著性水平下得出结论：**超过** 60% 的学生是本州学生？

**H0** : *p* = 0.60（**假设为真**）。

**H1** : *p* > 0.60

检验再次是单侧的。然而，这一次，我们不是要反驳 H0，而是试图证实它。

```
 [ ]: OneProportionTest(x=629,n=1000,p0=0.60,ConfidenceLevels=[0.9,0.95,0.99])
```

```
 One Proportion Test function
    Number of successes x = 629
    Sample size n = 1000
    Null hypothesis claimed proportion p0 =   0.6
    Confidence Levels [0.9, 0.95, 0.99]

    H0: p = p0
    H1: p not p0   or one-sided test

    sample proportion phat = 629.00/1000 = 0.6290
    Hypothesis Testing Approach:
    success/failure: n*p0 = 600.0000, n*(1-p0) = 400.0000 <=10??
    Standard Error = SE =sqrt(p0*(1-p0)/n) =
            sqrt(0.6000*(1-0.6000)/1000) = 0.0155
    Standardized z = (phat-p0)/SE = (0.6290-0.6000)/0.0155=1.8719
    P-values: 2-sided = 0.0612146350, 1-sided =0.0306073175

    Confidence Interval Approach:

    success/failure: n*phat = 629.000, n*(1-phat) =   371.000    <=10??
    Standard Error = SEci =sqrt(phat*(1-phat)/n) =
           sqrt(0.6290*(1-0.6290)/1000 = 0.0153 )
       ConfLevel   zstar    SEci MarginErr    phat       CIL       CIR
    0       0.90 1.6449 0.0153       0.0251 0.629     0.6039    0.6541
    1       0.95 1.9600 0.0153       0.0299 0.629     0.5991    0.6589
    2       0.99 2.5758 0.0153       0.0393 0.629     0.5897    0.6683
```

![一个概率密度函数在 0.60 附近达到峰值，范围大约从 0.54 到 0.66。红色阴影区域覆盖 0.54 到 0.58，而蓝色阴影区域覆盖 0.62 到 0.66。另一个概率密度函数在 0 附近达到峰值，范围大约从-4 到 4。红色阴影区域从-4 延伸到-2，而蓝色阴影区域从 2 延伸到 4。](img/ufig5_12.jpg)

假设检验试图推断样本比例 *p̂* = 0.629 是否显著**高于**原假设 H0: *p*[0] = 0.60。中心极限定理的假设如前所述成立。因此，*p̂* 的抽样分布（**原分布**）是正态分布，其均值和标准差由 *μ* = *p*[0] 和 $SE = \sqrt{\frac{p_{0}(1 - p_{0})}{n}}$ 给出（见代码）。

**p 值**是在正态原分布下，观测到样本比例 *p̂* 或更极端值的概率。对应于观测 *p̂* 的 z 值为：

$$\begin{array}{l} {z = \frac{\hat{p} - p_{0}}{SE} = \frac{0.629 - 0.60}{0.0155} = 1.879} \end{array}$$

备择假设 H1: *p* > 0.60 是单侧的，因此只有下图所示的右侧尾部面积给出 p 值 = 0.030607 < 0.05 = *α*。因此，有足够的证据拒绝最初的假设。因此，本州学生超过 60%（单侧备择假设声明已得到证实）。请注意，如果检验是双侧的，p 值将是 0.06121 > 0.05，我们将无法拒绝 H0。



正如之前单侧检验的例子一样，我们必须使用 `1 - 2*α = 0.80` 的置信水平，而不是 `1 - α = 0.90`。因此，我们只有 80%的把握（20%的显著性误差）认为真实总体比例在 40.96%到 45.95%之间，这个区间不包含声称的 `H0: p = 0.46`。这证实了我们拒绝 `H0` 的结论。另一方面，90%的置信区间（40.25%到 46.65%）包含了声称的 `H0: p = 0.46`，因此它会给出与假设检验结果相反的结论。

### 5.3.2 决策错误与选择显著性（误差）水平

数据因样本而异，因此假设检验并不完美——如下表所示，可能会犯错误。

| 表格 | 未能拒绝 H0 | 拒绝 H0 |
| --- | --- | --- |
| H0 为真 | 正确 | 第一类错误 |
| H0 为假 | 第二类错误 | 正确 |

行显示实际真相，而列对应于基于数据的假设检验所做出的决策。因此，第一类错误是在原假设 `H0` 实际为真时拒绝它。其概率是显著性水平 `α`，位于置信区间区域的尾部，如下图再次所示。

```
 [ ]: import numpy as np; import matplotlib.pyplot as plt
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

```
 [ ]:       ConfLevel   alpha      zstar
       0        0.90    0.10   1.644854
       1        0.95    0.05   1.959964
       2        0.99    0.01   2.575829
```

![三幅概率密度图在 0 附近达到峰值，数值范围从-4 到 4。在第一幅图中，红色阴影区域从-2 延伸到 2，两侧尾部区域各占 0.05。在第二幅图中，红色阴影区域更窄，从-1.96 到 1.96，两侧尾部区域各占 0.025。在第三幅图中，红色阴影区域进一步缩小到-2.58 到 2.58，两侧尾部区域各占 0.005。所有数据均为近似值。](img/ufig5_14.jpg)

第二类错误是在原假设 `H0` 实际为假（即备择假设 `H1` 实际为真）时未能拒绝它。第二类错误的概率无法直接计算，因为它假设备择假设 `H1` 为真，并且需要知道备择假设下的真实比例。检验的功效是第二类错误的补集概率。它衡量了在 `H0` 实际为假时正确拒绝它的概率。在本节中，我们只介绍这个概念，功效计算在后续章节中针对均值检验会更自然地引入。




请注意，如果你拒绝了原假设 `H0`，你可能犯了第一类错误；如果你未能拒绝 `H0`，你可能犯了第二类错误。虽然情况并非必然如此，但这是一种可能性。第一类错误和第二类错误之间存在权衡关系。如果减少了第一类错误，那么在 `H0` 实际为真时更难拒绝它，但同时在 `H0` 实际为假时也更难拒绝它，从而增加了第二类错误，反之亦然。如果增加样本量，则可以同时减少这两类错误，从而提高整体准确性。

用法院系统作类比，被告在被证明有罪之前被假定为无罪。因此：

1.  `H0`：被告无罪
2.  `H1`：被告有罪
3.  第一类错误是当被告实际无罪时，却判定其有罪。
4.  第二类错误是当被告实际有罪时，却判定其无罪。

只有在有足够强的证据反对原假设时，才应拒绝它。最常见的选择是使用 `α = 0.05 = 5%` 的显著性水平（第一类错误的概率），这样如果 `H0` 为真，它只会在大约 5%的情况下被拒绝。

通常，如果更担心第一类错误，则需要更强的证据支持备择假设 `H1`，并应选择更小的显著性水平（例如 0.01）。例如，考虑一种新药与现有药物进行比较测试：

1.  `H0`：新药不比标准药物好（现状）
2.  `H1`：新药比标准药物好或差

只有在支持新药的证据非常充分时，才值得投资数百万进行大规模生产。

如果更担心第二类错误，则可以选择更高的显著性水平（比如 0.10）。例如，如果根本没有可用的药物，那么通过将显著性水平阈值提高到 `α = 0.10`，或许可以给一种有前景的新药更多机会。显著性水平 `α` 的选择最终是一个成本效益分析的商业决策。

#### 统计显著性与实际显著性

随着样本量 `n` 的增加，标准误差 `SE = sqrt(p(1 - p) / n)` 减小，这减少了误差范围 `e = z* * SE`，从而导致更窄的置信区间。同时，`z = (p̂ - p0) / SE` 增大，导致更小的 p 值。因此，假设检验中样本比例 `p̂` 与原假设比例 `p0` 之间的差异更可能具有统计显著性。在统计学早期，样本是逐个收集的，而且相当小，所以这不是问题。如今，样本通常是在线自动收集的，这可能产生巨大的样本量。那么，即使是最小的、实际意义不大的差异也可能被认为具有统计显著性。例如，假设广告策略的改变可能使电视节目收视率提高 0.01%，这在实际意义上微不足道，但面对数百万观众，使用假设检验可能会发现它具有统计显著性。有专门的方法处理非常大的样本量，尤其是在遗传学领域。此外，这些考虑引出了下一节关于样本量需要多大才能最小程度地达到所需精度的讨论。

### 5.3.3 比例的样本量

在本节中，我们将研究样本量 `n` 应该多大才能确保给定的误差范围 `e`（精度）。首先，求解误差范围公式中的 `n`：

$$e = z^{\ast} \cdot SE = z^{\ast} \cdot \sqrt{\frac{p(1 - p)}{n}}\Rightarrow\ \ \ \ \ \ \ e^{2} = (z^{\ast})^{2} \cdot \frac{p(1 - p)}{n}\Rightarrow$$

$$n = (z^{\ast})^{2} \cdot \frac{p(1 - p)}{e^{2}}$$ (5.3)

请注意，我们试图在实验前确定样本量 `n`，因此 `p` 或 `p̂` 是未知的。如果可以从先前的研究中获得 `p` 的估计值，请使用它。如果没有，`p(1 - p) = p - p²` 是一个开口向下的抛物线，在区间 `[0,1]` 的中点 `p = 0.5` 处达到最大值（见下图）。因此，`p = 0.5` 被作为保守的最坏情况估计值。

```python
import numpy as np; import matplotlib.pyplot as plt
pv = np.arange(0,1.01,0.01)
fv = pv*(1-pv)
plt.plot(pv,fv); plt.grid()
```

![一条对称的概率密度曲线，形状像倒置的抛物线，横跨水平轴从 0 到 1。曲线在 0.5 处达到峰值，垂直轴上的最大值约为 0.25，表明中点处的概率密度最高。密度向 0 和 1 的边缘对称递减，曲线在边缘处接触水平轴。](img/ufig5_15.jpg)

样本量与 `(z*)²` 成正比。因此，随着置信水平的提高（例如从 90%到 95%，再到 99%），`z*` 增大，样本量 `n` 也随之增加（见下图）。此外，`n` 与 `e²` 成反比，因此随着误差范围 `e` 的增加（精度降低），`n` 会减小。

**示例**

对于一项民意调查，要以 95%的置信度测量使用互联网的成年人比例，且最大误差为 1%，需要多大的样本量？

1.  (a) 假设我们已知先前的调查显示 70%的成年人使用互联网。
2.  (b) 假设对该比例一无所知。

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

```
e = 0.010, alpha = 0.050, zstar = 1.960
For p = 0.700 number needed for the study na = 8067.064
For p = 0.500 number needed for the study nb = 9603.647
```

两个样本量都相当大。原因是给定的误差范围 1%太小了，因此将其增加到 2%，我们得到样本量减少了 4 倍。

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

```
e = 0.020, alpha = 0.050, zstar = 1.960
For p = 0.700 number needed for the study na = 2016.766
For p = 0.500 number needed for the study nb = 2400.912
```

让我们说明不同置信水平所需的样本量。

```python
from scipy.stats import norm; import numpy as np; import pandas as pd
e = 0.02;
ConfLevel = np.array([0.90,0.95,0.99]); # confidence levels
alpha = 1-ConfLevel;     # corresponding error levels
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

```
e, alpha, zstar =    0.02 [0.1    0.05 0.01] [1.64485363 1.95996398 2.5758293 ]

For p = 0.7:
    ConfLevel     zstar           na
0       0.90    1.6449    1420.4103
1       0.95    1.9600    2016.7659
2       0.99    2.5758    3483.3207
For p = 0.5:
   ConfLevel     zstar           nb
0       0.90    1.6449    1690.9647
1       0.95    1.9600    2400.9118
2       0.99    2.5758    4146.8104
```




随着置信水平的提高，*z*^* 增大，所需的样本量也随之增加。

### 5.3.4 数据文件的单比例检验

本节将对数据文件应用单比例检验，这首先需要像在第 2 章中那样确定每个类别的计数。

**示例**

在本示例中，我们将研究已在第 2 章中使用过的文件 `HELPrct.csv`。它包含了关于 453 名药物滥用者的大量信息。我们关注的是该样本中无家可归者与有住所者的比例，并想检验该比例是否为 50/50。

**H0** : *p* = 0.5（**假设为真**）。

**H1** : *p* ≠ 0.5。

我们使用 `value_counts()` 方法来统计子组。这是该数据类型的一个方法。同时，`.bar()` 方法用于生成条形图。

```python
 [39]: import pandas as pd;   import numpy as np; import seaborn as sns
      url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
      mydata = pd.read_csv(url)   # save as mydata file

      mytable = mydata['homeless'].value_counts()    #

      print(mytable)
      mytable.plot.bar()
```

```
 homeless
     housed      244
     homeless    209
     Name: count, dtype: int64

[39]: <Axes: xlabel='homeless'>
```

![两个类别：有住所和无家可归，水平轴对应垂直轴上的计数。有住所属别的计数较高，约为 250，而无家可归类别的计数略低，约为 220。](img/ufig5_16.jpg)

```python
 [40]: OneProportionTest(x=209,n=209+244,p0=0.50,ConfidenceLevels=[0.9,0.95,0.99])
```

```
 One Proportion Test function
     Number of successes x = 209
     Sample size n = 453
     Null hypothesis claimed proportion p0 =   0.5
     Confidence Levels [0.9, 0.95, 0.99]

     H0: p = p0
     H1: p not p0   or one-sided test

     sample proportion phat = 209.00/453 = 0.4614
     Hypothesis Testing Approach:
     success/failure: n*p0 = 226.5000, n*(1-p0) = 226.5000 <=10??
     Standard Error = SE =sqrt(p0*(1-p0)/n) =
             sqrt(0.5000*(1-0.5000)/453) = 0.0235
     Standardized z = (phat-p0)/SE = (0.4614-0.5000)/0.0235=-1.6444
     P-values: 2-sided = 0.1000846363, 1-sided =0.0500423181

     Confidence Interval Approach:

     success/failure: n*phat = 209.000, n*(1-phat) = 244.000   <=10??
     Standard Error = SEci =sqrt(phat*(1-phat)/n) =
            sqrt(0.4614*(1-0.4614)/453 = 0.0234 )
        ConfLevel  zstar   SEci    MarginErr   phat    CIL        CIR
     0       0.90 1.6449 0.0234       0.0385 0.4614 0.4228     0.4999
     1       0.95 1.9600 0.0234       0.0459 0.4614 0.4155     0.5073
     2       0.99 2.5758 0.0234       0.0603 0.4614 0.4010     0.5217
```

![第一张图是带有曲线下阴影区域的分布曲线。红色阴影区域位于约 0.40 至 0.45 之间，蓝色阴影区域位于约 0.55 至 0.60 之间，曲线在 0.50 附近达到峰值。第二张图显示了带有红色和蓝色阴影区域的标准化分布曲线。红色阴影区域位于约-4 至-2 之间，蓝色阴影区域位于 2 至 4 之间，曲线以 0 为中心。](img/ufig5_17.jpg)

假设检验试图推断样本比例 *p̂* = 0.461 是否与 H0: *p*[0] = 0.5 存在显著差异。这个零值 *p*[0] 用于检验中心极限定理的假设条件。可以假设患者之间是*独立的*（基于选择、简单随机抽样等）。此外，上面的代码显示 *n* ⋅ *p*[0] ≥ 10 且 *n* ⋅ (1 − *p*[0]) ≥ 10，因此成功/失败条件得到满足。因此，*p̂* 的抽样分布（**零分布**）是正态的，其均值和标准差由 *μ* = *p*[0] 和 $SE = \sqrt{\frac{p_{0}(1 - p_{0})}{n}}$ 给出（见上面的代码）。

**p 值**是在这个钟形正态零分布下，观察到抽样比例 *p̂* 或更极端情况的概率。与观察到的 *p̂* 对应的 z 值为：

$$\begin{array}{l} {z = \frac{\hat{p} - p_{0}}{SE} = \frac{0.461 - 0.5}{0.023} = - 1.644} \end{array}$$

备择假设 *H*1 : *p* ≠ *p*[0] 是双侧的，因此两个尾部的总和为 p 值 = 0.1000846 > 0.05 = *α*，如上图所示。因此，*没有*足够的证据拒绝初始假设 H0: *p* = *p*[0]。因此，没有理由拒绝 50/50 的说法。

使用置信区间方法，我们有 95%的把握（对于 5%的显著性错误率）认为真实总体比例在 41.55%到 50.73%之间，该区间包含了声称的 H0: *p* = 0.50。这证实了我们不拒绝 H0 的结论。

## 5.4 两个比例之差

本章前面考虑了单样本比例。然而，更常见的情况是比较两个比例。例如，智能手机制造商可能需要比较两家芯片制造商的缺陷芯片比例。政府监督机构可能有兴趣比较两家医院心脏移植手术的成功比例。疾病控制中心可能需要比较两所大学的 COVID-19 感染率，等等。

**两个比例的中心极限定理**

考虑两个简单随机样本。假设满足以下条件：

1.  数据在*两组内部和两组之间是独立的*（例如，两个独立的简单随机样本）。

2.  *成功/失败条件*对两组都成立：

    *n*[1]*p*[1] ≥ 10, *n*1 ≥ 10, 且 *n*[2]*p*[2] ≥ 10, *n*2 ≥ 10

    那么样本比例之差 *p̂*[1] − *p̂*[2] 服从**正态分布**，其均值和标准误分别为：

    *μ* = *p*[1] − *p*[2] 和 $SE = \sqrt{\frac{p_{1}(1 - p_{1})}{n_{1}} + \frac{p_{2}(1 - p_{2})}{n_{2}}}$

    其中 *p*[1] 和 *p*[2] 代表总体比例，*n*[1] 和 *n*[2] 是样本量。

对于置信区间方法，成功/失败条件和标准误计算直接使用 *p̂*[1] 和 *p̂*[2]：

1.  成功/失败条件：

    *n*[1]*p̂*[1] ≥ 10, *n*1 ≥ 10, 且 *n*[2]*p̂*[2] ≥ 10, *n*2 ≥ 10

2.  $SE = \sqrt{\frac{{\hat{p}}_{1}(1 - {\hat{p}}_{1})}{n_{1}} + \frac{{\hat{p}}_{2}(1 - {\hat{p}}_{2})}{n_{2}}}$

    那么误差范围 *e* 和置信区间 *CI* 为

    $$\begin{array}{l} {e = z^{\ast} \cdot SE = z^{\ast}\sqrt{\frac{{\hat{p}}_{1}(1 - {\hat{p}}_{1})}{n_{1}} + \frac{{\hat{p}}_{2}(1 - {\hat{p}}_{2})}{n_{2}}}\ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ CI = {\hat{p}}_{1} - {\hat{p}}_{2} \pm e} \end{array}$$

对于两个比例的假设检验方法 H0: *p*[1] − *p*[2] = 0（总体比例相等）；因此，样本比例合并如下：

令 ${\hat{p}}_{1} = \frac{x_{1}}{n_{1}}$ 和 ${\hat{p}}_{2} = \frac{x_{2}}{n_{2}}$ 为两个样本比例，则**合并比例**为：

$p_{pool} = \frac{x_{1} + x_{2}}{n_{1} + n_{2}} = \frac{\frac{x_{1}}{n1}n_{1} + \frac{x_{2}}{n2}n_{2}}{n_{1} + n_{2}} = \frac{{\hat{p}}_{1}n_{1} + {\hat{p}}_{2}n_{2}}{n_{1} + n_{2}}$

它用于成功/失败条件和标准误计算：

1.  成功/失败条件：

    *n*[1]*p*[*p**o**o**l*] ≥ 10, *n*1 ≥ 10, 且

    *n*[2]*p*[*p**o**o**l*] ≥ 10, *n*2 ≥ 10

2.  $SE = \sqrt{\frac{p_{pool}(1 - p_{pool})}{n_{1}} + \frac{p_{pool}(1 - p_{pool})}{n_{2}}} = \sqrt{p_{pool}(1 - p_{pool})(\frac{1}{n_{1}} + \frac{1}{n_{2}})}$

    那么检验统计量为：

    $$\begin{array}{l} {z = \frac{({\hat{p}}_{1} - {\hat{p}}_{2}) - (p_{1} - p_{2})}{SE} = \frac{({\hat{p}}_{1} - {\hat{p}}_{2}) - 0}{\sqrt{p_{pool}(1 - p_{pool})(\frac{1}{n_{1}} + \frac{1}{n_{2}})}}} \end{array}$$

    最后，基于这个标准化统计量 *z* 计算 p 值，其方式与单样本相同。

**示例**



一家计算机制造公司正在评估 A、B 两家公司提供的计算机芯片质量。在制造商 A 的随机样本中，80 个芯片中有 23 个有缺陷；在制造商 B 的样本中，64 个芯片中有 30 个有缺陷。在 5%的显著性水平下比较这两个比例，并得出结论。

**H0** : `p[1] - p[2] = 0` （比例无差异 - **假设为真**）。

**H1** : `p[1] - p[2] != 0` （比例存在差异）。

首先，我们创建 `TwoProportionTest` 函数来实现此方法。代码较长，但都基于上述公式，外加一些用于打印步骤和绘制图形的技术细节。

```python
 [41]: def TwoProportionTest(x1,n1,x2,n2,CIs):
        import numpy as np; from scipy.stats import norm; import pandas as pd
        import matplotlib.pyplot as plt
        print('Two Proportions Test function')
        print('Group 1: number of yes x1 = {:d}, out of n1 = {:d}'.format(x1,n1))
        print('Group 2: number of yes x2 = {:d}, out of n2 = {:d}'.format(x2,n2))
        print('Confidence Levels',CIs,'\n')

        print('H0: p1-p2 = 0');
        print('H1: p1-p2 not 0 or one-sided test\n')

         ph1 = x1/n1;   # sample proportion for 1st group
         ph2 = x2/n2;   # sample proportion for 2nd group
         print('sample proportions ph1 = {:d}/{:d} = {:.4f}'.format(x1,n1,ph1))
         print('sample proportions ph2 = {:d}/{:d} = {:.4f}'.format(x2,n2,ph2))
         print('Hypothesis Testing Approach:')
         pL = (x1+x2)/(n1+n2);
         print('p pooled = pL = ({:d}+{:d})/({:d}+{:d})={:.4f}'.
       format(x1,x2,n1,n2,pL))

         print("success-failure conditions n1*pL,n1*(1-pL),n2*pL, n2*(1-pL) >=10??")
         print(' {:.4f},{:.4f},{:.4f},{:.4f}'.
       format(n1*pL,n1*(1-pL),n2*pL,n2*(1-pL)))

         SE = np.sqrt(pL*(1-pL)*(1/n1+1/n2)); SE # standard error
         print('Standard Error = SE =sqrt(pL*(1-pL)*(1/n1+1/n2)) =')
         print(' = sqrt({:.4f}(1-{:.4f})(1/{:d}+1/{:d})) = {:.4f}'.
       format(pL,pL,n1,n2,SE))

         diffphats = ph1-ph2;
         print('difference phat1-phat2 = {:.4f}-{:.4f} = {:.4f}'.
               format(ph1,ph2,diffphats))
         z = (diffphats)/SE;       # standardized statistic
         print('Standardized statistic = z = diffphats/SE = {:.4f}/{:.4f} = {:.4f}'
                 .format(diffphats,SE,z))
         pval2 = 2*(1-norm.cdf(np.abs(z)));    # 2 sided p-value
         print('P-values: 2-sided = {:.10f}, 1-sided ={:.10f}\n'.format(pval2,pval2/
       2))

        # P-value graphical illustration FYI-----------------------------
        fig, axs = plt.subplots(1, 2, figsize=(10, 3), sharey=False)
        xv = np.arange(-4*SE, 4*SE, 0.001); diff = np.abs(diffphats)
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
        #------------------------------------------------------------------

        print('Confidence Interval Approach:')
        ConfLevel = np.array(CIs) # confidence level
        alpha = 1-ConfLevel # error level corresponding to confidence level
  print("success-failure conditions n1*ph1,n1*(1-ph1),n2*ph2, n2*(1-ph2) >=10??")
  print(' {:.4f},{:.4f},{:.4f},{:.4f}'.
format(n1*ph1,n1*(1-ph1),n2*ph2,n2*(1-ph2)))

  SEci = np.sqrt(ph1*(1-ph1)/n1+ph2*(1-ph2)/n2);
  print('Standard Error = SEci =sqrt(ph1*(1-ph1)/n1+ph1*(1-ph2)/n2)) =')
  print(' = sqrt({:.4f}(1-{:.4f})/{:d}+{:.4f}(1-{:.4f})/{:d}) = {:.4f}'
        .format(ph1,ph1,n1,ph2,ph2,n2,SEci))
  zstar = norm.ppf(1-alpha/2);     # z critical
  MarginErr = zstar*SEci; # margin of error
  CIL = diffphats - MarginErr;   CIR = diffphats + MarginErr;
  df = pd.DataFrame({'ConfLevel':ConfLevel,'zstar':zstar,'SEci':SEci,   \
                    'MarginErr':MarginErr,'diffphats':diffphats,'CIL':
CIL,'CIR':CIR});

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
     H1: p1-p2 not 0   or one-sided test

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
     Standard Error = SEci =sqrt(ph1*(1-ph1)/n1+ph1*(1-ph2)/n2)) =
      = sqrt(0.2875(1-0.2875)/80+0.4688(1-0.4688)/64) = 0.0803
        ConfLevel  zstar   SEci    MarginErr  diffphats     CIL     CIR
     0       0.90 1.6449 0.0803       0.1321    -0.1813 -0.3134 -0.0491
     1       0.95 1.9600 0.0803       0.1574    -0.1813 -0.3387 -0.0238
     2       0.99 2.5758 0.0803       0.2069    -0.1813 -0.3881  0.0256
```

![一条在 0 处达到峰值的分布曲线。红色和蓝色阴影区域围绕中心对称分布。红色阴影区域大约覆盖-0.3 到-0.2，蓝色阴影区域覆盖 0.2 到 0.3。一条在 0 处达到峰值的标准化分布曲线。红色阴影区域大约覆盖-4 到-2，蓝色阴影区域覆盖 2 到 4。](img/ufig5_18.jpg)

假设检验旨在推断样本比例差 `p̂[1] - p̂[2] = 0.288 - 0.469 = -0.181` 是否与声称的零假设差值 0 有显著差异。芯片样本被假定为简单随机样本，因此组内观测值是*独立的*，且样本之间也是独立的。此外，上述代码显示：

`n[1]p[pool] = 80 * 0.368 = 29.444 >= 10`, `n1 = 80 * (1 - 0.368) = 50.556 >= 10`,

`n[2]p[pool] = 64 * 0.368 = 23.556 >= 10`, `n2 = 64 * (1 - 0.368) = 40.444 >= 10`

因此，成功/失败条件得到满足。

所以，根据中心极限定理，`p̂[1] - p̂[2]` 的抽样分布（**零分布**）是正态的，其均值和标准差由下式给出：

`μ = 0` 且 $SE = \sqrt{p_{pool}(1 - p_{pool})(\frac{1}{n1} + \frac{1}{n2})}$ = $\sqrt{0.368(1 - 0.368)(\frac{1}{80} + \frac{1}{64})} = 0.081$（见上图左图）。

**p 值**是在正态零分布下，观察到抽样比例差 `p̂[1] - p̂[2] = -0.181` 或更极端情况的概率。

与 `p̂[1] - p̂[2] = -0.181` 对应的 `z` 值为

$$\begin{array}{l} {z = \frac{{\hat{p}}_{1} - {\hat{p}}_{2} - 0}{SE} = \frac{0.288 - 0.469}{0.081} = \frac{- 0.181}{0.081} = - 2.241} \end{array}$$



备择假设 `H1: p[1] - p[2] ≠ 0` 是双侧的，因此两侧尾部的 p 值之和为 p-value = 0.0250282 < 0.05 = `α`，如上图所示（左图是原始比例，右图是标准化的 z 分数）。因此，有足够的证据拒绝初始假设 `H0`，即拒绝两家公司生产的缺陷芯片比例相等的主张。

对于置信区间的计算，成功/失败条件和标准误使用 `p̂[1]` 和 `p̂[2]` 计算：

`n[1]p̂[1] = 80 ⋅ 0.288 = 23 ≥ 10`，`n1 = 80 ⋅ (1 − 0.288) = 57 ≥ 10`，

`n[2]p̂[2] = 64 ⋅ 0.469 = 30 ≥ 10`，`n2 = 64 ⋅ (1 − 0.469) = 34 ≥ 10` ⇒

成功/失败条件满足。

标准误：

$$\begin{array}{l} {SE = \sqrt{\frac{{\hat{p}}_{1}(1 - {\hat{p}}_{1})}{n_{1}} + \frac{{\hat{p}}_{2}(1 - {\hat{p}}_{2})}{n_{2}}}} \end{array}$$

$$\begin{array}{l} {= \sqrt{\frac{0.288(1 - 0.288)}{80} + \frac{0.469(1 - 0.469)}{64}} = 0.0803} \end{array}$$

因此，总体比例差 `p[1] − p[2]` 的 95% 置信区间为：

$$\begin{array}{l} {{\hat{p}}_{1} - {\hat{p}}_{2} \pm z^{\ast} \cdot SE = 0.288 - 0.469 \pm 1.96 \cdot 0.0803 =} \end{array}$$

$$\begin{array}{l} {- 0.181 \pm 0.157 = ( - 0.3387, - 0.0238)} \end{array}$$

因此，我们有 95% 的把握（5% 的显著性误差）认为真实的总体比例差在 -33.87% 到 -2.38% 之间，这再次*不*包含 `H0: p[1] − p[2] = 0`，从而确认了我们拒绝 `H0` 的结论。

**示例**

使用 B 公司备考指南的 100 名学生中有 87 人通过了医学入学考试 MCAT，而使用 P 公司指南的 120 名学生中有 91 人通过。在 1% 的显著性水平上是否存在显著差异？在 5% 的水平上呢？

**H0** : `p[1] − p[2] = 0`（比例无差异 - **假设为真**）。

**H1** : `p[1] − p[2] ≠ 0`（比例存在差异）。

```
 [43]: TwoProportionTest(x1=87,n1=100,x2=91,n2=120,CIs=[0.90,0.95,0.99])
```

```
 Two Proportions Test function
     Group 1: number of yes x1 = 87, out of n1 = 100
     Group 2: number of yes x2 = 91, out of n2 = 120
     Confidence Levels [0.9, 0.95, 0.99]

     H0: p1-p2 = 0
     H1: p1-p2 not 0   or one-sided test

     sample proportions ph1 = 87/100 = 0.8700
     sample proportions ph2 = 91/120 = 0.7583
     Hypothesis Testing Approach:
     p pooled = pL = (87+91)/(100+120)=0.8091
     success-failure conditions n1*pL,n1*(1-pL),n2*pL, n2*(1-pL) >=10??
       80.9091,19.0909,97.0909,22.9091
     Standard Error = SE =sqrt(pL*(1-pL)*(1/n1+1/n2)) =
      = sqrt(0.8091(1-0.8091)(1/100+1/120)) = 0.0532
     difference phat1-phat2 = 0.8700-0.7583 = 0.1117
     Standardized statistic = z = diffphats/SE = 0.1117/0.0532 = 2.0984
     P-values: 2-sided = 0.0358687200, 1-sided =0.0179343600

     Confidence Interval Approach:
     success-failure conditions n1*ph1,n1*(1-ph1),n2*ph2, n2*(1-ph2) >=10??
       87.0000,13.0000,91.0000,29.0000
     Standard Error = SEci =sqrt(ph1*(1-ph1)/n1+ph1*(1-ph2)/n2)) =
      = sqrt(0.8700(1-0.8700)/100+0.7583(1-0.7583)/120) = 0.0516
        ConfLevel  zstar   SEci    MarginErr  diffphats     CIL    CIR
     0       0.90 1.6449 0.0516       0.0848     0.1117  0.0269 0.1965
     1       0.95 1.9600 0.0516       0.1011     0.1117  0.0106 0.2127
     2       0.99 2.5758 0.0516       0.1328     0.1117 -0.0211 0.2445
```

![一条分布曲线在 0 处达到峰值，红色和蓝色阴影区域对称分布。红色区域大约跨越 -0.2 到 -0.1，蓝色区域跨越 0.1 到 0.2。一条标准化分布曲线也在 0 处达到峰值。红色阴影区域跨越 -4 到 -2，蓝色阴影区域跨越 2 到 4。两个图都显示了围绕中心的对称性。](img/ufig5_19.jpg)

假设检验试图推断样本比例差 `p̂[1] − p̂[2] = 0.87 − 0.758 = 0.112` 是否与声称的零假设差异 0 存在显著差异。

假设学生样本是简单随机样本，因此组内观测值是*独立的*，样本本身也是相互独立的。此外，上面的代码显示：

`n[1]p[pool]`、`n1`、`n[2]p[pool]`、`n2` 都至少为 10，因此成功/失败条件满足。

因此，根据中心极限定理，`p̂[1] − p̂[2]` 的抽样分布（**零分布**）是正态的，均值为：`μ = p[1] − p[2] = 0`，标准差由 $SE = \sqrt{p_{pool}(1 - p_{pool})(\frac{1}{n1} + \frac{1}{n2})}$ 给出（参见代码以及上图的左图）。

**p 值**是在我们的钟形正态零分布下，观察到观测到的抽样比例差或更极端情况的概率。与 `p̂[1] − p̂[2]` 对应的 `z` 值为：

$$\begin{array}{l} {z = \frac{{\hat{p}}_{1} - {\hat{p}}_{2} - 0}{SE} = \frac{0.87 - 0.758}{0.053} = \frac{0.112}{0.053} = 2.098} \end{array}$$

备择假设 `H1: p[1] − p[2] ≠ 0` 是双侧的，因此两侧尾部的 p 值之和为 p-value = 0.0358687 > 0.01 = `α`，如上图的左右图所示。因此，在更严格的 1% 水平上，*没有*足够的证据拒绝初始假设 `H0: p[1] − p[2] = 0`。因此，我们不能拒绝两种备考指南的 MCAT 通过率相等的主张。然而，如果应用 5% 的显著性水平，那么相同的 p 值 < 0.05，我们就会拒绝总体比例相等的假设。

在置信区间的计算中，成功/失败条件和标准误使用 `p̂[1]` 和 `p̂[2]` 计算。上面的代码显示 `n[1]p̂[1]`、`n1`、`n[2]p̂[2]`、`n2` 都至少为 10，因此成功/失败条件满足。

因此，总体比例差 `p[1] − p[2]` 的置信区间为：

$$\begin{array}{l} {{\hat{p}}_{1} - {\hat{p}}_{2} \pm z^{\ast} \cdot SE = 0.87 - 0.758 \pm 2.576 \cdot 0.052 = 0.112 \pm 0.132 = ( - 0.021,0.244)} \end{array}$$

因此，我们有 99% 的把握（1% 的显著性误差）认为真实的总体比例差在 -2.11% 到 24.45% 之间，这包含了声称的 `H0: p[1] − p[2] = 0`，从而确认*不*拒绝 `H0`。同样，95% 的置信区间 (1.06%, 21.27%)*不*包含 0，因此我们会拒绝 `H0`。

**示例**

在这个例子中，我们再次查看药物滥用者数据集。我们想调查无家可归者与有住所的患者中接受治疗的比例是否不同。在 5% 的显著性水平上是否存在显著差异？在 10% 的水平上呢？

**H0** : `p[1] − p[2] = 0`（比例无差异 - **假设为真**）。

**H1** : `p[1] − p[2] ≠ 0`（比例存在差异）。

```
 [44]: import pandas as pd
      url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
      mydata = pd.read_csv(url)

      # Note pd.crosstab() is used to cross-tabulate the counts
      Om = pd.crosstab(mydata.homeless, mydata.satreat, margins=True);
      print(Om)
```

```
 satreat     no    yes   All
     homeless
     homeless   141     68   209
     housed     183     61   244
     All        324    129   453
```

```
 [45]: TwoProportionTest(x1=68,n1=209,x2=61,n2=244,CIs=[0.90,0.95,0.99])
```



# 6 拟合优度与列联表

## 6.1 拟合优度

拟合优度是指评估分箱数据分布的一种方法。最好通过一个例子来说明。

**示例**

一位店主想要比较售出的各尺寸 T 恤数量与订购比例。假设售出（观测）的 T 恤数量和每种类型的预期比例如下表前两列所示：

| 尺寸 | 观测值 | 预期比例 | 预期值 |
| --- | --- | --- | --- |
| 小号 | 25 | 0.1 | 22.5 |
| 中号 | 41 | 0.2 | 45 |
| 大号 | 91 | 0.4 | 90 |
| 加大号 | 68 | 0.3 | 67.5 |

售出的 T 恤总数为 `Total = 25 + 41 + 91 + 68 = 225`。如果销售遵循预期比例，我们预计会售出 `225 * 0.1 = 22.5` 件小号 T 恤，`225 * 0.2 = 45` 件中号，以此类推（见上表中的预期值列）。

在这种情况下，每种类型的 T 恤数量（观测值）与预期值相当接近（由于抽样变异，并不完全相同）。这些差异是否大到足以表明观测（样本）销售不符合预期（总体）销售？

让我们将其表述为一个假设检验：

`H0`：观测销售遵循预期比例，即 `O ≈ E`（无偏差，自然的抽样波动）。

`H1`：观测销售**不**遵循预期比例，即 `O ≠ E`。

在比例的假设检验中，检验统计量为：

$$\begin{array}{l} \frac{点估计\ - \ 零假设估计}{点估计的标准误} \end{array}$$

与假设检验中通常的做法一样，最初假设零假设 `H0` 为真，因此预期计数 `E` 被视为零假设估计值。在数理统计中，可以证明标准误 $SE = \sqrt{E}$。因此，每个类别的标准化残差为：

$$\begin{array}{l} \frac{O_{i} - E_{i}}{\sqrt{E_{i}}} \end{array}$$

其中 `i` 指代类别（小号、中号等）。与通常一样，残差有正有负，直接相加会导致相互抵消；因此考虑它们的平方。

设 `O[1], O[2], ..., O[k]` 为 k 组中的观测计数，`E[1], E[2], ..., E[k]` 为在零假设下的相应预期计数。那么，只要所有 `E[i] ≥ 5`，**卡方检验统计量**

$$\begin{array}{l} {\chi^{2} = \frac{(O_{1} - E_{1})^{2}}{E_{1}} + \frac{(O_{2} - E_{2})^{2}}{E_{2}} + ... + \frac{(O_{k} - E_{k})^{2}}{E_{k}}} \end{array}$$

服从自由度为 `k - 1` 的卡方分布。观测值与预期值之间的差异越大（反对 `H0`），`χ²` 值就越大，因此 p 值是该卡方分布的上尾面积。

与正态分布不同，`χ²` 是一个分布族，其形状基于自由度而不同。它是右偏的，不像正态分布那样对称，如下方代码和生成的图所示。

---

```
 两比例检验函数
     组 1：是的数量 x1 = 68，总数 n1 = 209
     组 2：是的数量 x2 = 61，总数 n2 = 244
     置信水平 [0.9, 0.95, 0.99]

     H0: p1-p2 = 0
     H1: p1-p2 不为 0     或单侧检验

     样本比例 ph1 = 68/209 = 0.3254
     样本比例 ph2 = 61/244 = 0.2500
     假设检验方法：
     合并比例 pL = (68+61)/(209+244)=0.2848
     成功-失败条件 n1*pL, n1*(1-pL), n2*pL, n2*(1-pL) >= 10??
       59.5166, 149.4834, 69.4834, 174.5166
     标准误 = SE = sqrt(pL*(1-pL)*(1/n1+1/n2)) =
      = sqrt(0.2848(1-0.2848)(1/209+1/244)) = 0.0425
     差值 phat1-phat2 = 0.3254-0.2500 = 0.0754
     标准化统计量 = z = diffphats/SE = 0.0754/0.0425 = 1.7717
     P 值：双侧 = 0.0764485137，单侧 = 0.0382242569

     置信区间方法：
     成功-失败条件 n1*ph1, n1*(1-ph1), n2*ph2, n2*(1-ph2) >= 10??
       68.0000, 141.0000, 61.0000, 183.0000
     标准误 = SEci = sqrt(ph1*(1-ph1)/n1+ph2*(1-ph2)/n2)) =
      = sqrt(0.3254(1-0.3254)/209+0.2500(1-0.2500)/244) = 0.0426
        置信水平   z 星    SEci  误差范围  差值       置信下限  置信上限
     0       0.90 1.6449 0.0426       0.0701     0.0754 0.0052 0.1455
     1       0.95 1.9600 0.0426       0.0836     0.0754 -0.0082 0.1589
     2       0.99 2.5758 0.0426       0.1098     0.0754 -0.0345 0.1852
```

![一条分布曲线在 0 处达到峰值，红色阴影区域大约从-0.15 延伸到-0.05，蓝色阴影区域从 0.05 延伸到 0.15。另一条标准化分布曲线也在 0 处达到峰值，红色阴影区域从-4 延伸到-2，蓝色阴影区域从 2 延伸到 4。两个图都关于中心对称。](img/ufig5_20.jpg)

该假设检验试图推断样本比例差 `p̂[1] − p̂[2] = 0.325 − 0.25 = 0.075` 是否与声称的零假设差值 0 有显著差异。

假设每组中的药物滥用患者都是简单随机样本，因此组内观测是*独立的*，且样本本身相互独立。此外，上方代码显示：

`n[1]p[pool], n1, n[2]p[pool], n2` 均至少为 10，因此满足成功/失败条件。因此，根据中心极限定理，`p̂[1] − p̂[2]` 的抽样分布（**零分布**）是正态的，均值为 `μ = p[1] − p[2] = 0`，标准差由 $SE = \sqrt{p_{pool}(1 - p_{pool})(\frac{1}{n1} + \frac{1}{n2})}$ 给出（见上方计算和左图）。

**p 值**是在我们的钟形正态零分布下，观察到观测到的抽样比例差或更极端情况的概率。对应于 `p̂[1] − p̂[2]` 的 `z` 值为：

$$\begin{array}{l} {z = \frac{{\hat{p}}_{1} - {\hat{p}}_{2} - 0}{SE} = \frac{0.325 - 0.25}{0.043} = \frac{0.075}{0.053} = 1.772} \end{array}$$

鉴于备择假设 `H1 : p[1] − p[2] ≠ 0` 的双侧性质，我们必须同时考虑左右尾部。这些尾部的面积之和即为最终的 p 值 = 0.0764485 > 0.05 = `α`，如上图左右所示。因此，我们得出结论，在 5%的显著性水平下，*没有*足够的证据拒绝初始假设 `H0 : p[1] − p[2] = 0`，即*不*拒绝无家可归者与有住所者群体中接受治疗的患者比例相等的主张。注意，如果我们采用 10%的显著性水平，那么相同的 p 值 < 0.10，我们的结论则正好相反——有足够的证据拒绝两个总体比例相等。

对于置信区间的计算，成功/失败条件和标准误是使用 `p̂[1]` 和 `p̂[2]` 计算的。上方代码显示 `n[1]p̂[1], n1, n[2]p̂[2], n2` 均为 10 或更多，因此满足成功/失败条件。因此，总体比例差 `p[1] − p[2]` 的置信区间为：

$$\begin{array}{l} {{\hat{p}}_{1} - {\hat{p}}_{2} \pm z^{\ast} \cdot SE = 0.325 - 0.25 \pm z^{\ast} \cdot 0.0426 = 0.075 \pm z^{\ast} \cdot 0.0836} \end{array}$$

因此，我们有 95%的把握（对应 5%的显著性错误率）认为真实总体比例在-0.82%到 15.89%之间，这确实包含了声称的 `H0 : p[1] − p[2] = 0`。这证实了我们*不*在 95%水平上拒绝 `H0` 的结论。然而，由(0.52%, 14.55%)给出的 90%置信区间*不*包含 0，从而导致拒绝 `H0`。




# 卡方拟合优度检验

## 卡方分布可视化

```python
import numpy as np; import matplotlib.pyplot as plt
from scipy.stats import chi2

# Parameters for the chi-squared distributions
df_values = [2, 5, 10] # Degrees of freedom
x = np.linspace(0, 20, 500) # x-values for the plots

# Line styles and colors for the distributions
linestyles = ['-', '--', ':']; colors = ['blue', 'green', 'red']

# Plotting the chi-squared distributions
plt.figure(figsize=(8, 5))

for df, ls, color in zip(df_values, linestyles, colors):
    y = chi2.pdf(x, df) # Compute the PDF of the chi-squared distribution
    plt.plot(x, y, linestyle=ls, color=color, label=f"df={df}")

# Add title, labels, legend, and grid
plt.title("Chi-Squared Distributions with Different Degrees of Freedom")
plt.xlabel("x"); plt.ylabel("Probability Density")
plt.legend(); plt.grid(True); plt.show()
```

```
[ ]: <matplotlib.legend.Legend at 0x789fa9c3f1c0>
```

![自由度为 2、5 和 10 的卡方分布。x 轴表示 X 的值，范围从 0 到 20，y 轴显示概率密度函数，范围从 0 到 0.5。自由度为 2 的曲线在 X 等于 0.5 附近达到峰值，然后急剧下降。自由度为 5 的曲线在 X 等于 4 附近达到峰值，下降趋势更为平缓。自由度为 10 的曲线在 X 等于 8 附近达到峰值，下降范围更广且更平滑。](img/ufig6_3.jpg)

## 计算示例

对于我们的数据：

$$\begin{array}{l} {\chi^{2} = \frac{(O_{1} - E_{1})^{2}}{E_{1}} + \frac{(O_{2} - E_{2})^{2}}{E_{2}} + ... + \frac{(O_{k} - E_{k})^{2}}{E_{k}} =} \end{array}$$

$$\begin{array}{l} {\frac{(25 - 22.5)^{2}}{22.5} + \frac{(41 - 45)^{2}}{45} + ... + \frac{(68 - 67.5)^{2}}{67.5} =} \end{array}$$

$$\begin{array}{l} {0.278 + 0.356 + ... + 0.004 = 0.648} \end{array}$$

## 拟合优度函数

下面定义的函数计算拟合优度方法的步骤，并绘制自由度为`df = k - 1 = 4 - 1 = 3`的卡方分布，其中阴影区域对应于 p 值，如下图所示。

```python
[ ]: def GoodnessFit(Observed,BinNames,Pexpect):
        import numpy as np; import matplotlib.pyplot as plt; import pandas as pd

        from scipy.stats import chisquare; from scipy.stats import chi2

       O = np.array(Observed);   P_exp = np.array(Pexpect);    n = len(O)
       total = np.sum(O);
       print("Total Observed = {:d} + {:d} + ... {:d} = {:d}"
             .format(O[0],O[1],O[n-1], total))
       E = total*P_exp;
       print("Expected frequencies = E = total*P_exp ={:d}*[{:.3f},{:.3f},....,{:.3f}]="

                .format(total,P_exp[0],P_exp[1],P_exp[n-1]))
       print('     [{:.3f},{:.3f},....,{:.3f}]'.format(E[0],E[1],E[n-1]))
       print('Residuals = (Observed - Expected)/sqrt(Expected) = ')
       print('=({:d}-{:.2f})/sqrt({:.2f}), ..., ({:d}-{:.2f})/sqrt({:.2f})\n'
       .format(O[0],E[0],E[0],O[n-1],E[n-1],E[n-1]))
       R = (O-E)/np.sqrt(E);   R2 = R**2;

       Frame = pd.DataFrame({'Observed': O, 'Expected P': P_exp, 'Expected': E,
                             'Residuals': R, 'Residuals**2': R2})
       Frame.index = BinNames;
       pd.set_option("display.precision", 4); print(Frame,'\n')

       df = len(O)-1; print("df = len(O)-1 ={:d}-1 = {:d}".format(len(O),df))
       X2 = np.sum(R2);

       print('Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) = ')
       print('=({:d}-{:.2f})**2/{:.2f} + ... + ({:d}-{:.2f})**2/{:.2f} = {:.3f}'
       .format(O[0],E[0],E[0],O[n-1],E[n-1],E[n-1],X2))

       pval = 1 - chi2.cdf(X2,df)
       print('p-value = 1 - chi2.cdf(X2,df) = ', pval, '\n')

       (X2, pval) = chisquare(f_obs=O,f_exp=E)
       print("From chisquare function: X2 = ", round(X2,3), ' pval = ', pval)

       x = np.arange(0, X2+10, 0.001) #x-axis 0 to 20 with .001 steps
       P1 = plt.plot(x, chi2.pdf(x, df=df)) #plot Chi-square
       xR=np.arange(X2,X2+10,0.001)
       plt.fill_between(xR,chi2.pdf(xR, df=df),color='r') # filling for p-value
       plt.show(P1)

       Frame[['Observed','Expected']].plot(kind='bar')   # observed barplot
```

## 函数调用与输出

```python
[ ]: GoodnessFit(Observed=[25, 41, 91, 68],
                 BinNames=["Small","Medium","Large","X-Large"],
                 Pexpect=[0.1, 0.2, 0.4, 0.3])
```

```
Total Observed = 25 + 41 + ... 68 = 225
   Expected frequencies = E = total*P_exp =225*[0.100,0.200,...,0.300]=
        [22.500,45.000,...,67.500]
   Residuals = (Observed - Expected)/sqrt(Expected) =
   =(25-22.50)/sqrt(22.50), ..., (68-67.50)/sqrt(67.50)

             Observed Expected P Expected   Residuals   Residuals**2
   Small           25        0.1     22.5      0.5270         0.2778
   Medium          41        0.2     45.0     -0.5963         0.3556
   Large           91        0.4     90.0      0.1054         0.0111
   X-Large         68        0.3     67.5      0.0609         0.0037

   df = len(O)-1 =4-1 = 3
   Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) =
   =(25-22.50)**2/22.50 + ... + (68-67.50)**2/67.50 = 0.648
   p-value = 1 - chi2.cdf(X2,df) = 0.8853267818237286

   From chis-quared function: X2 = 0.648    pval = 0.8853267818237286
```

![一个右偏的概率密度函数。曲线从大约 0 开始，急剧上升到 1 附近的峰值，然后逐渐下降，向 10 逐渐变细。曲线下方的区域被涂成红色，强调了从 0 到 10 的整个分布范围。y 轴代表概率密度，峰值接近 0.25。](img/ufig6_1.jpg)![四个类别（小、中、大和特大）的观测值和期望值的比较。对于小类别，观测值约为 25，期望值略低，约为 20。在中类别中，观测值和期望值接近，约为 40。大类别显示两个值都接近 90，观测值略高于期望值。特大类别的观测值和期望值接近 70，观测值略高。](img/ufig6_2.jpg)

## 结果解释

对于我们的例子，观测值`O`非常接近期望值`E`，导致卡方值`χ² = 0.648`非常小，从而得到一个非常大的 p 值 = 0.8853268 > 0.05，如上图卡方分布所示。因此，没有足够的证据拒绝原假设`H0`，观测到的衬衫销售遵循预期的比例。我们也可以从上面观测值和期望值的并排条形图中看出这一点。

## 示例：医院急诊室入院数据

**示例**

某医院急诊室过去一个月的入院数据如下。为了合理分配资源，调查入院人数是否按星期几*均匀*分布。

*   `H0`：医院入院人数的观测值遵循预期比例`O ≈ E`（7 天等可能，所以`p[i] = 1/7`）。

*   `H1`：观测值不遵循预期比例`O ≠ E`。

```python
[ ]: GoodnessFit(Observed=[99,72,69,62,67,74,92],
                 BinNames=['Sun','Mon','Tue','Wed','Thr','Fri','Sat'],
                 Pexpect=[1/7,1/7,1/7,1/7,1/7,1/7,1/7])
```





# 卡方拟合优度检验示例

## 示例一：一周中的紧急呼叫分布

```
Total Observed = 99 + 72 + ... 92 = 535
Expected frequencies = E = total*P_exp =535*[0.143,0.143,...,0.143]=
     [76.429,76.429,...,76.429]
Residuals = (Observed - Expected)/sqrt(Expected) =
=(99-76.43)/sqrt(76.43), ..., (92-76.43)/sqrt(76.43)

      Observed Expected P Expected Residuals Residuals**2
Sun         99     0.1429  76.4286    2.5819       6.6660
Mon         72     0.1429  76.4286   -0.5066       0.2566
Tue         69     0.1429  76.4286   -0.8497       0.7220
Wed         62     0.1429  76.4286   -1.6504       2.7239
Thr         67     0.1429  76.4286   -1.0785       1.1632
Fri         74     0.1429  76.4286   -0.2778       0.0772
Sat         92     0.1429  76.4286    1.7812       3.1725

df = len(O)-1 =7-1 = 6
Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) =
=(99-76.43)**2/76.43 + ... + (92-76.43)**2/76.43 = 14.781
p-value = 1 - chi2.cdf(X2,df) = 0.022027570437209598

From chi-squared function: X2 = 14.781    pval = 0.022027570437209612
```

![一张卡方概率密度函数图，x 轴为 X 值，范围从 0 到 25，y 轴为概率密度函数值，范围从 0 到 0.14。曲线在 X 等于 3 附近达到峰值，向右逐渐下降。曲线下方从 X 等于 15 附近开始有一个阴影区域，突出了分布的尾部。](img/ufig6_4.jpg)
![一张对比图，展示了每周各天的观测值和期望值。x 轴列出了从星期日到星期六的天数，y 轴代表从 0 到 100 的值。观测值在星期日和星期六持续较高，表现为比期望值更高的条形。对于其他工作日，观测值和期望值更为接近，从星期一到星期五有轻微变化。](img/ufig6_5.jpg)

将观测值相加，我们得到 `Total = 535`。如果观测值遵循预期的比例，那么星期日的预期入院人数为 $535 \cdot \frac{1}{7} \approx 76.429$，其他日子相同。所有期望值均在上表中给出，且 `none is below 5`。由此得到的检验统计量 `χ²` 为：

$$\begin{array}{l} {\chi^{2} = \frac{(O_{1} - E_{1})^{2}}{E_{1}} + \frac{(O_{2} - E_{2})^{2}}{E_{2}} + ... + \frac{(O_{k} - E_{k})^{2}}{E_{k}} =} \end{array}$$

$$\begin{array}{l} {\frac{(99 - 76.429)^{2}}{76.429} + \frac{(72 - 76.429)^{2}}{76.429} + ...\frac{(92 - 76.429)^{2}}{76.429} =} \end{array}$$

$$\begin{array}{l} {6.666 + 0.257 + ... + 3.172 = 14.781} \end{array}$$

`χ²` 的自由度为 `df = k − 1 = 7 − 1 = 6`。

自由度为 `df = k − 1 = 7 − 1 = 6` 的 `χ² = 14.781` 足够大，从而产生了如上图卡方分布所示的小 p 值 `= 0.0220276 < 0.05`。因此，有足够的证据拒绝 H0，即一周中不同日期的观测呼叫并非均匀分布。我们可以从表格中看到，周末当常规医生不可用时，紧急就诊更多。我们也可以从上面的观测值和期望值的并列条形图中看到这一点。

## 示例二：物质滥用者健康数据

**示例**

在 HELPrct 文件中关于物质滥用者健康数据，调查物质变量在酒精、可卡因和海洛因之间是否均匀分布。

请注意，我们使用 `value_counts()` 来获取每个物质水平的计数。

*   `H0`：物质滥用者的观测值遵循预期比例 `O ≈ E`（等可能）。

*   `H1`：观测值不遵循预期比例，或 `O ≠ E`。

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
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

```python
GoodnessFit(Observed=[177,152,124],
            BinNames=['alcohol','cocaine','heroin'],
            Pexpect=[1/3,1/3,1/3])
```

```
Total Observed = 177 + 152 + ... 124 = 453
Expected frequencies = E = total*P_exp =453*[0.333,0.333,...,0.333]=
     [151.000,151.000,...,151.000]
Residuals = (Observed - Expected)/sqrt(Expected) =
=(177-151.00)/sqrt(151.00), ..., (124-151.00)/sqrt(151.00)

          Observed   Expected P Expected   Residuals Residuals**2
alcohol        177     0.3333      151.0      2.1158       4.4768
cocaine        152     0.3333      151.0      0.0814       0.0066
heroin         124     0.3333      151.0     -2.1972       4.8278

df = len(O)-1 =3-1 = 2
Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) =
=(177-151.00)**2/151.00 + ... + (124-151.00)**2/151.00 = 9.311
p-value = 1 - chi2.cdf(X2,df) = 0.009507929549892102

From chi-squared function: X2 = 9.311    pval = 0.009507929549892056
```

![一条递减曲线，在 x 等于 0 时从 y 轴约 0.5 处开始，代表一个概率密度函数。x 轴范围从 0 到 20，在 x 等于 10 附近有一个高亮部分，标记了函数值接近 0 的尾部附近的特定区域。](img/ufig6_6.jpg)
![一张对比图，展示了三种物质（酒精、可卡因和海洛因）的观测频率和期望频率。对于酒精，观测频率约为 175，而期望频率约为 150。对于可卡因，观测频率和期望频率都约为 150。对于海洛因，观测频率接近 125，而期望频率更高，约为 150。](img/ufig6_7.jpg)

观测值相加得到 `Total = 453`。如果观测值遵循预期的比例，那么每种物质的预期计数应为 $453 \cdot \frac{1}{3} = 151$（`none of them is below 5`）。由此得到的检验统计量 `χ²` 为：

$$\begin{array}{l} {\chi^{2} = \frac{(O_{1} - E_{1})^{2}}{E_{1}} + \frac{(O_{2} - E_{2})^{2}}{E_{2}} + ... + \frac{(O_{k} - E_{k})^{2}}{E_{k}} =} \end{array}$$

$$\begin{array}{l} {\frac{(177 - 151)^{2}}{151} + \frac{(152 - 151)^{2}}{151} + \frac{(124 - 151)^{2}}{151} =} \end{array}$$

$$\begin{array}{l} {4.477 + 0.007 + 4.828 = 9.311} \end{array}$$

自由度为 `df = k − 1 = 3 − 1 = 2` 的卡方分布如上图所示。此处，`χ² = 9.311`，由此产生的 p 值 `= 0.0095 < 0.05`，如上图卡方分布所示。因此，有足够的证据拒绝 H0；物质并非均匀分布。酗酒者比其他任何种类都多。这也可以从上面的观测值和期望值的并列条形图中看出。

## 示例三：M&M 糖果颜色分布

**示例**

一包 M&M 糖果应包含 23% 蓝色、23% 橙色、15% 绿色、15% 黄色、12% 红色和 12% 棕色糖果。随机抽取几包样本并统计不同颜色的数量。观测计数是否遵循声称的比例？

*   `H0`：颜色的观测计数遵循预期比例 `O ≈ E`。

*   `H1`：观测值不遵循预期比例，或 `O ≠ E`。

```python
GoodnessFit(Observed=[58, 69, 50, 42, 41, 29],
            BinNames=["Blue","Orange","Green","Yellow","Red","Brown"],
            Pexpect=[0.23,0.23,0.15,0.15,0.12,0.12])
```




## 6.2 双向列联表的卡方独立性检验

本节研究分类数据的频率计数双向列联表，以评估这两个变量之间是否存在依赖关系。

**示例**

```
 总观测值 = 58 + 69 + ... 29 = 289
    期望频数 = E = 总数*期望概率 =289*[0.230,0.230,...,0.120]=
         [66.470,66.470,...,34.680]
    残差 = (观测值 - 期望值)/sqrt(期望值) =
    =(58-66.47)/sqrt(66.47), ..., (29-34.68)/sqrt(34.68)

             观测值 期望值 期望概率   残差     残差平方
    蓝色           58       0.23    66.47     -1.0389       1.0793
    橙色         69       0.23    66.47      0.3103       0.0963
    绿色          50       0.15    43.35      1.0100       1.0201
    黄色         42       0.15    43.35     -0.2050       0.0420
    红色            41       0.12    34.68      1.0732       1.1517
    棕色          29       0.12    34.68     -0.9645       0.9303

    自由度 = 观测值类别数-1 =6-1 = 5
    卡方值 = sum( (O-E)**2/E )= sum( 残差平方) =
    =(58-66.47)**2/66.47 + ... + (29-34.68)**2/34.68 = 4.320
    p 值 = 1 - chi2.cdf(X2,df) = 0.5043501118366657

    来自卡方函数: X2 = 4.32    pval = 0.5043501118366656
```

![一个概率密度函数图，曲线下方有显著部分被标记。曲线从 0 开始，在约 4 处达到峰值（约 0.15），然后逐渐下降至 14 处接近 0。阴影区域对应于 4 到 14 之间的区间。](img/ufig6_8.jpg)

![六个类别（蓝色、橙色、绿色、黄色、红色和棕色）的观测频数与期望频数对比图。蓝色、绿色和红色的观测值始终高于期望值。橙色的观测值和期望值几乎相等，都接近 70。黄色显示出微小差异，而棕色的差异最显著，观测值明显低于期望值。观测值范围约为 30 到 70，而期望值也在类似范围内。](img/ufig6_9.jpg)

观测值总和为 `总数 = 289`。如果它们遵循期望比例，则应有 `289 * 0.23 ≈ 66.47` 个蓝色糖果，等等。期望值在上表中，*没有一个低于 5*。由此产生的检验统计量 `χ²` 为：

$$\begin{array}{l} {\chi^{2} = \frac{(O_{1} - E_{1})^{2}}{E_{1}} + \frac{(O_{2} - E_{2})^{2}}{E_{2}} + ... + \frac{(O_{k} - E_{k})^{2}}{E_{k}} =} \end{array}$$

$$\begin{array}{l} {\frac{(58 - 66.47)^{2}}{66.47} + \frac{(69 - 66.47)^{2}}{66.47} + ...\frac{(29 - 34.68)^{2}}{34.68} =} \end{array}$$

$$\begin{array}{l} {1.079 + 0.096 + ... + 0.93 = 4.32} \end{array}$$

自由度为 `df = k - 1 = 6 - 1 = 5` 的卡方分布如上图所示。`χ² = 4.32` 值很小，产生了一个非常大的 p 值 `= 0.5044 > 0.05`（右侧尾部很大），如上图卡方分布图所示。因此，没有足够的证据拒绝 H0，所以观测到的糖果颜色遵循制造商声称的比例。我们也可以从上面的观测值和期望值的并列条形图中看出这一点。

**示例**

对于许多数值数据集，首位数字的分布出人意料地严重右偏（本福特定律）：首位为 1 的可能性约为 30%，首位为 2 约为 17.6%，……，首位为 9 小于 5%。如果它们是均匀分布的，九个数字中的每一个出现的概率都约为 11.1%。首位数字 `d = 1, 2, ..., 9` 的概率分布公式为：

$$\begin{array}{l} {P(d) = \log_{10}(d + 1) - \log_{10}(d) = \log_{10}(1 + 1/d)} \end{array}$$

下表给出了从一份大型财务文件中观测到的首位数字计数。它们是否遵循本福特定律？

*   `H0`：首位数字的观测值遵循期望比例 `O ≈ E`。

*   `H1`：观测值不遵循期望比例，即 `O ≠ E`。

```
 [ ]: import numpy as np
     nv = np.arange(1,10)
     P_exp = np.array(np.log10(nv+1)-np.log10(nv)); P_exp
     # log10(2)-log10(1), log10(3)-log10(2), log10(4)-log10(3)
```

```
 [ ]: array([0.30103, 0.17609126, 0.12493874, 0.09691001, 0.07918125,
            0.06694679, 0.05799195, 0.05115252, 0.04575749])
```

```
 [ ]: GoodnessFit(Observed=[1110,601,462,345,260,223,205,180,156],
                 BinNames=["1","2","3","4","5","6","7","8","9"],
                 Pexpect=P_exp)
```

```
 总观测值 = 1110 + 601 + ... 156 = 3542
    期望频数 = E = 总数*期望概率 =3542*[0.301,0.176,...,0.046]=
         [1066.248,623.715,...,162.073]
    残差 = (观测值 - 期望值)/sqrt(期望值) =
    =(1110-1066.25)/sqrt(1066.25), ..., (156-162.07)/sqrt(162.07)

        观测值 期望值 期望概率 残差     残差平方
    1       1110     0.3010 1066.2482   1.3399           1.7953
    2        601     0.1761 623.7152   -0.9095           0.8273
    3        462     0.1249 442.5330    0.9254           0.8564
    4        345     0.0969 343.2553    0.0942           0.0089
    5        260     0.0792 280.4600   -1.2217           1.4926
    6        223     0.0669 237.1255   -0.9173           0.8415
    7        205     0.0580 205.4075   -0.0284           0.0008
    8        180     0.0512 181.1822   -0.0878           0.0077
    9        156     0.0458 162.0730   -0.4770           0.2276

    自由度 = 观测值类别数-1 =9-1 = 8
    卡方值 = sum( (O-E)**2/E )= sum( 残差平方) =
    =(1110-1066.25)**2/1066.25 + ... + (156-162.07)**2/162.07 = 6.058
    p 值 = 1 - chi2.cdf(X2,df) = 0.6407462181172101

    来自卡方函数: X2 = 6.058    pval = 0.6407462181172101
```

![一个概率密度函数图，在 6 附近有一个峰值，从 6 到 16 有显著区域被阴影覆盖。曲线从 y 轴的 0 开始，上升到约 0.11 的最大密度，然后随着 x 的增加而逐渐减小。阴影区域表示 x 值从 6 到 16 范围内的曲线下累积面积。该函数表现出偏态，上升较陡，下降较缓。](img/ufig6_10.jpg)

![类别编号 1 到 9 的观测频数与期望频数对比图。最高频数出现在类别 1，观测值略高于期望值，超过 1000。频数在各类别中持续下降，类别 9 显示最低，观测值和期望值都接近 200。两个系列之间的差异在类别 1 到 3 的高频处更明显，随着数值减小而减弱。](img/ufig6_11.jpg)

观测值总和为 `总数 = 3542`。如果观测值遵循期望比例，则应有 `3542 * 0.301 ≈ 1066.248` 个首位数字为 1，等等。期望值显示在上表和第二张图中，*没有一个低于 5*。由此产生的检验统计量 `χ²` 为：

$$\begin{array}{l} {\chi^{2} = \frac{(O_{1} - E_{1})^{2}}{E_{1}} + \frac{(O_{2} - E_{2})^{2}}{E_{2}} + ... + \frac{(O_{k} - E_{k})^{2}}{E_{k}} =} \end{array}$$

$$\begin{array}{l} {\frac{(1110 - 1066.248)^{2}}{1066.248} + \frac{(601 - 623.715)^{2}}{623.715} + ...\frac{(156 - 162.073)^{2}}{162.073} =} \end{array}$$

$$\begin{array}{l} {1.795 + 0.827 + ... + 0.228 = 6.058} \end{array}$$

`χ²` 服从自由度为 `df = k - 1 = 9 - 1 = 8` 的卡方分布，如上图所示。这里，`χ² = 6.058` 相当小，导致一个非常大的 p 值 `= 0.64 > 0.05`（上图卡方图中的右侧尾部）。因此，没有足够的证据拒绝 H0；这份财务报告中观测到的首位数字分布遵循本福特定律。我们也可以从上面的观测值和期望值的并列条形图中看出这一点。



一家补充剂公司声称其提取物能有效预防普通感冒病毒。将健康的志愿者随机分为三组，分别给予安慰剂、低剂量或高剂量的补充剂，然后让他们接触感冒病毒。结果汇总在下表中。在 5%的显著性水平下，检验感冒感染是否与治疗组独立（即行变量和列变量独立）的假设。

|  | 安慰剂 | 低剂量 | 高剂量 | 合计 |
| --- | --- | --- | --- | --- |
| 感染 | 10 | 28 | 31 | 69 |
| 未感染 | 40 | 60 | 64 | 164 |
| 合计 | 50 | 88 | 95 | 233 |

*   `H0`：感染与治疗独立（即行变量和列变量独立）。
*   `H1`：感染与治疗相关。

再次使用`χ²`统计量方法，但期望频数是多少？和往常一样，首先假设`H0`为真——感染与治疗组独立。让我们关注左上角的一个特定单元格：

$$\begin{array}{l} {P(感染\ 且\ 安慰剂) = \lbrack H0\ 为真\;\Longrightarrow\; 独立\rbrack =} \end{array}$$

$$\begin{array}{l} {P(感染) \cdot P(安慰剂) = \frac{69}{233} \cdot \frac{50}{233}} \end{array}$$

因此，该单元格的期望频数应为：

$$\begin{array}{l} {E = (总计) \cdot (概率) = 233 \cdot \frac{69}{233} \cdot \frac{50}{233} = \frac{69 \cdot 50}{233}} \end{array}$$

因此，每个单元格的期望值由下式给出：

$$\begin{array}{l} {E = \frac{(行合计) \cdot (列合计)}{总计}} \end{array}$$(6.1)

因此：

$$\begin{array}{l} {E_{1,1} = \frac{69 \cdot 50}{233} = 14.807} \end{array}$$

$$\begin{array}{l} {E_{1,2} = \frac{69 \cdot 88}{233} = 26.06} \end{array}$$

$$\begin{array}{l} {.................................} \end{array}$$

$$\begin{array}{l} {E_{2,3} = \frac{164 \cdot 95}{233} = 66.87} \end{array}$$

给定期望频数后，进行与拟合优度检验相同的`χ²`计算，但自由度为：

$$\begin{array}{l} {df = (行数 - 1)(列数 - 1) = (2 - 1)(3 - 1) = 2} \end{array}$$

为了说明这个自由度，让我们考虑与上面相同的列联表，但只指定两个单元格的值。那么所有其他条目都可以通过从总计中减去得到。例如，感染且高剂量的条目是 69 − 10 − 28 = 31，或未感染且安慰剂的条目是 50 − 10 = 40。

|  | 安慰剂 | 低剂量 | 高剂量 | 合计 |
| --- | --- | --- | --- | --- |
| 感染 | 10 | 28 | ? | 69 |
| 未感染 | ? | ? | ? | 164 |
| 合计 | 50 | 88 | 95 | 233 |

`χ²`统计量为

$$\begin{array}{l} {\chi^{2} = \frac{(O_{1,1} - E_{1,1})^{2}}{E_{1,1}} + \frac{(O_{2,1} - E_{2,1})^{2}}{E_{2,1}} + ... + \frac{(O_{2,3} - E_{2,3})^{2}}{E_{2,3}} =} \end{array}$$

$$\begin{array}{l} {\frac{(10 - 14.807)^{2}}{14.807} + \frac{(28 - 26.060)^{2}}{26.060} + ... + \frac{(64 - 66.867)^{2}}{66.867} =} \end{array}$$

$$\begin{array}{l} {1.56 + 0.144 + ... + 0.123 = 2.837} \end{array}$$

`χ²`统计量服从自由度为`df = (2 - 1)(3 - 1) = 2`的卡方分布，如下图所示。`χ² = 2.837`非常小，导致一个非常大的 p 值 = 0.2420422 > 0.05（图中的右尾）。因此，没有足够的证据拒绝`H0`，所以感染与治疗组独立，这意味着该补充剂无效。注意下面的代码中，频数必须逐列输入，行名在数据框索引中。第二张图显示了数据的堆叠条形图。

```python
 [ ]: def ChiSqIndependence(Observed):
       import numpy as np; import matplotlib.pyplot as plt;
       import pandas as pd; from scipy.stats import chi2_contingency;
       from scipy.stats import chi2

       O = Observed; nr = Observed.shape[0];   nc = Observed.shape[1];

       Om = pd.DataFrame.copy(O)   # creating margins
       Om['Sum'] = O.sum(axis=1)
       rowsum = O.sum(axis=1)
       colsum = O.sum(axis=0)
       Om.loc[len(Om.index)] = colsum.tolist() + [O.sum().sum()]
       print(Om)
       print('nr, nc = ', nr,nc)

       chi_val, p_val, dof, E = chi2_contingency(O,correction=False)

       print('Expected in cell E00 = {:d}*{:d}/{:d} = {:.3f}'
              .format(rowsum[0],colsum[0],O.sum().sum(),E[0,0]))
       print('Expected in cell E01 = {:d}*{:d}/{:d} = {:.3f}'
              .format(rowsum[0],colsum[1],O.sum().sum(),E[0,1]))
       print('Expected in the last cell = {:d}*{:d}/{:d} = {:.3f}'
              .format(rowsum[nr-1],colsum[nc-1],O.sum().sum(),E[nr-1,nc-1]))

       print('Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) = ')
       print('=({:d}-{:.2f})**2/{:.2f} + ... + ({:d}-{:.2f})**2/{:.2f} = {:.3f}'
       .format(O.iloc[0,0],E[0,0],E[0,0],O.iloc[nr-1,nc-1], \
               E[nr-1,nc-1],E[nr-1,nc-1],chi_val))

       print('degree of freedom = df =(nr-1)(nc-1)= ({:d}-1)({:d}-1) = {:d}'
               .format(nr,nc,dof))
       pval = 1 - chi2.cdf(chi_val,df=dof)
       print('pval = 1 - chi2.cdf(X2,df) = ',pval,'\n')

       print("From built-in chi-squared : X2 = ", round(chi_val,3), ' pval = ',pval)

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

```python
 [ ]: import pandas as pd
     O = pd.DataFrame({'Placebo':[10,40], 'LowDose':[28,60], 'HighDose':[31,64]},
                      index= ['Infected','NotInfected'])
     ChiSqIndependence(O)
```

```
 Placebo LowDose  HighDose  Sum
    Infected          10      28        31   69
    NotInfected       40      60        64  164
    2                 50      88        95  233
    nr, nc = 2 3
    Expected in cell E00 = 69*50/233 = 14.807
    Expected in cell E01 = 69*88/233 = 26.060
    Expected in the last cell = 164*95/233 = 66.867
    Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) =
    =(10-14.81)**2/14.81 + ... + (64-66.87)**2/66.87 = 2.837
    degree of freedom = df =(nr-1)(nc-1)= (2-1)(3-1) = 2
    pval = 1 - chi2.cdf(X2,df) = 0.24204221633323164

    From built-in chi-squared : X2 = 2.837    pval = 0.24204221633323164
    Expected:
    [[14.80686695 26.06008584 28.13304721]
     [35.19313305 61.93991416 66.86695279]]
```

![一条代表概率分布的曲线从接近 0.5 的峰值开始，随着 x 轴的增加渐近地趋近于 0。红色阴影区域大约从 x 等于 1 延伸到 x 等于 4，说明了该范围内曲线下的面积。x 轴范围从 0 到 12，y 轴范围从 0 到 0.5。](img/ufig6_12.jpg)

![两个类别：感染和未感染进行比较。每个类别进一步分为三组：安慰剂、低剂量和高剂量。对于感染组，堆叠条形图显示安慰剂约为 10，低剂量约为 40，高剂量约为 60。对于未感染组，堆叠条形图显示安慰剂约为 30，低剂量约为 70，高剂量约为 160。y 轴范围从 0 到 160。](img/ufig6_13.jpg)

请注意，当只有两行（如本例）或只有两列时，我们可以从比例比较的角度来看待这个问题：

*   `H0`：`p[1] = p[2] = p[3]`，每个治疗组中感染个体的比例相同。
*   `H1`：至少有一个比例不同。

因此，这是之前研究的两比例检验的推广。事实上，我们例子中感染个体的比例分别如下所示，对应于补充剂的安慰剂、低剂量和高剂量组。

```python
 [ ]: O.iloc[0,:]/O.sum(axis=0)
```

```
 [ ]: Placebo     0.200000
     LowDose     0.318182
     HighDose    0.326316
     dtype: float64
```

```python
 [ ]:
```

**示例**



一家民意调查公司进行了一项研究，以确定不同党派归属的随机受访者对国家医疗计划的支持情况。数据如下方代码所示。检验响应是否独立于党派归属（即行变量和列变量相互独立）的假设。

*   *H*0：响应独立于党派归属（即行变量和列变量相互独立）。

*   *H*1：不独立。

让我们从代码开始，然后解释步骤。请注意，所有期望计数均不低于 5，因此*χ*²检验的适用性假设成立。

```python
import pandas as pd
O = pd.DataFrame({'Support':[250,431,320], 'Oppose':[489,220,298]},
                 index= ['Republicans','Democrats','Independents'])
ChiSqIndependence(O)
```

```
 Support Oppose Sum
    Republicans       250    489 739
    Democrats         431    220 651
    Independents      320    298 618
    3                1001   1007 2008
    nr, nc = 3 2
    Expected in cell E00 = 739*1001/2008 = 368.396
    Expected in cell E01 = 739*1007/2008 = 370.604
    Expected in the last cell = 618*1007/2008 = 309.923
    Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) =
    =(250-368.40)**2/368.40 + ... + (298-309.92)**2/309.92 = 146.450
    degree of freedom = df =(nr-1)(nc-1)= (3-1)(2-1) = 2
    pval = 1 - chi2.cdf(X2,df) = 0.0

    From built-in chi-squared : X2 =   146.45   pval = 0.0
    Expected:
    [[368.39591633 370.60408367]
     [324.52739044 326.47260956]
     [308.07669323 309.92330677]]
```

![一条指数衰减曲线。x 轴范围从 0 到 160，y 轴范围从 0 到 0.5。曲线在 x 等于 0 时从大约 0.5 开始，迅速下降，并在 x 接近 160 时趋于零，表明随着 x 值的增加呈递减趋势。](img/ufig6_14.jpg)![三个群体（共和党人、民主党人和独立人士）的支持和反对水平。共和党人的总响应数最高，约为 700，支持和反对大致均等。民主党人和独立人士的总响应数均约为 600；民主党人的支持和反对水平大致相等，而独立人士的支持略多于反对。](img/ufig6_15.jpg)

*χ*² = 146.45 非常大，产生的 p 值非常小，为 = 1.5803313 ⋅ 10^(−32)<< 0.05，因此有充分证据拒绝 H0，如上图卡方分布所示。对国家计划的响应在很大程度上取决于党派归属——共和党人大多反对任何国家计划，民主党人大多支持，独立人士则大约各占一半。我们也可以从上面的堆叠条形图中看出这一点。

此表中只有两列，因此可以从比例比较的角度重写问题：

*H*0 : *p*[1] = *p*[2] = *p*[3] 每个党派的支持比例相同。

*H*1：至少有一个比例不同。

我们示例中共和党人、民主党人和独立人士的支持比例如下所示，根据问题结果，它们存在显著差异。

```python
O.iloc[:,0]/O.sum(axis=1)
```

```
 [ ]: Republicans    0.338295
     Democrats      0.662058
     Independents   0.517799
     dtype: float64
```

**示例**

一项关于按社会阶层划分的购物习惯的营销研究产生了以下数据。调查品牌选择是否独立于社会阶层（即行变量和列变量相互独立）。

*   *H*0：品牌选择独立于社会阶层（即行变量和列变量相互独立）。

*   *H*1：不独立。

以下期望计数均不低于 5，因此*χ*²方法适用。

```python
import pandas as pd
O = pd.DataFrame({'Upper Class':[130,30,20,20], 'Middle Class':
↪[100,400,60,40],
                  'Low Class':[70,70,20,40]},
                 index= ['Brand A','Brand B','Brand C','Brand D'])
ChiSqIndependence(O)
```

```
 Upper Class Middle Class Low Class  Sum
    Brand A          130          100        70  300
    Brand B           30          400        70  500
    Brand C           20           60        20  100
    Brand D           20           40        40  100
    4                200          600       200 1000
    nr, nc = 4 3
    Expected in cell E00 = 300*200/1000 = 60.000
    Expected in cell E01 = 300*600/1000 = 180.000
    Expected in the last cell = 100*200/1000 = 20.000
    Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) =
    =(130-60.00)**2/60.00 + ... + (40-20.00)**2/20.00 = 236.889
    degree of freedom = df =(nr-1)(nc-1)= (4-1)(3-1) = 6
    pval = 1 - chi2.cdf(X2,df) = 0.0

    From built-in chi-squared : X2 =   236.889   pval = 0.0
    Expected:
    [[ 60\. 180\. 60.]
     [100\. 300\. 100.]
     [20\. 60\. 20.]
     [20\. 60\. 20.]]
```

![一个严重偏向低值的分布的概率密度函数。密度在 x 等于 5 附近达到约 0.12 的峰值，并逐渐下降，在 x 等于 250 时趋近于零。该曲线从峰值迅速下降，表明概率高度集中在较小的 x 值附近。](img/ufig6_16.jpg)![消费者对四个品牌（A、B、C、D）的偏好按三个社会经济阶层（上层、中层、下层）分类。品牌 A 的总数约为 300，分布在上层、中层和下层。品牌 B 占主导地位，总数超过 500，中层和下层贡献显著。品牌 C 和 D 的总数较小，均低于 150，三个阶层均有贡献。](img/ufig6_17.jpg)

*χ*² = 236.89 非常大，产生的 p 值基本为 0，为 = 2.591575 ⋅ 10^(−49)<< 0.05，如上图卡方分布所示。有充分证据拒绝 H0——品牌选择在很大程度上取决于社会阶层。我们也可以从上面的堆叠条形图中看出这一点。请注意，在这种情况下，行和列的水平超过两个，因此此问题不能被视为比例检验。

**示例**

再次考虑 HELPrct 数据文件。在 5%的显著性水平下，检验性别（sex）独立于首选物质（substance）的假设。

*   *H*0：物质独立于性别（即行变量和列变量相互独立）。

*   *H*1：不独立。

首先，由于数据文件可用，使用`pd.crosstab()`对物质和性别进行制表（行和列名称自动分配）。其输出直接输入到我的函数中。所有期望计数均不低于 5，因此可以应用*χ*²检验。

```python
import pandas as pd
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)

O = pd.crosstab(mydata.substance, mydata.sex, margins=False)
ChiSqIndependence(O)
```

```
 sex        female male Sum
    substance
    alcohol        36  141 177
    cocaine        41  111 152
    heroin         30   94 124
    3             107  346 453
    nr, nc = 3 2
    Expected in cell E00 = 177*107/453 = 41.808
    Expected in cell E01 = 177*346/453 = 135.192
    Expected in the last cell = 124*346/453 = 94.711
    Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) =
    =(36-41.81)**2/41.81 + ... + (94-94.71)**2/94.71 = 2.026
    degree of freedom = df =(nr-1)(nc-1)= (3-1)(2-1) = 2
    pval = 1 - chi2.cdf(X2,df) = 0.3630623650067597

    From built-in chi-squared : X2 =   2.026   pval = 0.3630623650067597
    Expected:
    [[ 41.80794702 135.19205298]
     [35.90286976 116.09713024]
     [29.28918322 94.71081678]]
```



![一条概率密度函数曲线从原点开始，在 0.5 附近急剧达到峰值，并随着 x 轴接近 12 而呈指数衰减。曲线下方的红色阴影区域从 x 轴的大约 1 延伸到 4，突出了特定的概率或密度范围。y 轴刻度范围从 0 到 0.5，显示密度值。](img/ufig6_18.jpg)
![观察到的物质使用分布在酒精、可卡因和海洛因中，分为女性和男性两组。对于酒精，男性占比较大，约 175 人，女性约 25 人。对于可卡因，男性约 150 人，女性 50 人。对于海洛因，男性接近 125 人，女性约 25 人。x 轴代表物质，y 轴显示计数。](img/ufig6_19.jpg)

`χ² = 2.026` 非常小，导致 p 值很大，为 0.363 > 0.05，如上图卡方分布所示。因此，*没有*足够的证据拒绝`H0` - 物质与性别独立。上面的堆叠条形图也显示了这一点。

只有两列时，问题可以重新表述为比例检验：

*   `H0`：`p[1] = p[2] = p[3]` 每种物质中男性的比例。
*   `H1`：至少有一个比例不同。

每种物质中男性的观察比例如下：

```
 [ ]: O.iloc[:,1]/O.sum(axis=1)
```

```
 [ ]: substance
     alcohol    0.796610
     cocaine    0.730263
     heroin     0.758065
     dtype: float64
```

根据结果，这些比例*没有*显著差异。

**示例**

让我们回到前一章考虑的一个例子。首先，我们重复主要思想：100 名使用 Barron 指南准备的学生中有 87 人通过了医学入学考试`MCAT`，而 120 名使用 Princeton 指南的学生中有 91 人通过。在 1%水平上是否存在显著差异？在 5%水平上呢？我们将这个问题重新表述为一个列联表如下：检验通过与否与所使用的复习类型（即行和列变量）独立的主张。

```
 [ ]: import pandas as pd
     O = pd.DataFrame({'Barrons':[87,13], 'Princeton':[91,29]},
                      index= ['Passed','Failed'])
     ChiSqIndependence(O)
```

```
 Barrons Princeton Sum
    Passed       87        91 178
    Failed       13        29  42
    2           100       120 220
    nr, nc = 2 2
    Expected in cell E00 = 178*100/220 = 80.909
    Expected in cell E01 = 178*120/220 = 97.091
    Expected in the last cell = 42*120/220 = 22.909
    Chi-Squared = sum( (O-E)**2/E )= sum( Residuals**2) =
    =(87-80.91)**2/80.91 + ... + (29-22.91)**2/22.91 = 4.403
    degree of freedom = df =(nr-1)(nc-1)= (2-1)(2-1) = 1
    pval = 1 - chi2.cdf(X2,df) = 0.03586871998573926

    From built-in chi-squared : X2 =   4.403   pval = 0.03586871998573926
    Expected:
    [[80.90909091 97.09090909]
     [19.09090909 22.90909091]]
```

![一条曲线急剧下降，然后在接近 x 轴时趋于平缓，说明了一个具有长尾的分布。x 轴范围从 0 到大约 14，而 y 轴范围从 0 到大约 12。阴影部分突出了 x 轴附近 4 到 6 之间的一个小范围。](img/ufig6_20.jpg)
![两组（标记为 Barron's 和 Princeton）在两种结果（通过和未通过）上的表现。对于通过者，Barron's 约占 75 人，Princeton 约占 100 人，总计 175 人。对于未通过者，Barron's 约占 10 人，Princeton 约占 20 人，总计 30 人。](img/ufig6_21.jpg)

`χ² = 4.4033` 导致 p 值 = 0.0358 > 0.01，如上图卡方分布所示。因此，在 0.01 水平上*没有*足够的证据拒绝`H0`，所以在这种更严格的水平下，`MCAT`通过与否与准备类型独立。我们也可以在上面的堆叠条形图中看到这一点。另一方面，如果使用`α = 0.05`，我们本应拒绝`H0`。

将这些结果与前一章的 2 比例检验进行比较，我们注意到 p 值相同，并且`z² = 2.098² = 4.4033 = χ²`，这在一般情况下是成立的。

# 7 均值的推断

在前面的章节中，我们专注于分类变量，因此只能考虑计数和比例。在本章中，我们将研究数值变量，因此可以考虑均值检验。

## 7.1 单样本均值检验

类似于用正态分布对样本比例`p̂`建模，样本均值`$\overset{―}{x}$`也可以用正态分布建模，如下所示。

**均值的中心极限定理**

如果从具有**任何分布**（均值为`μ`，标准差为`σ`）的总体中抽取大小为`n`的独立观测样本，并且样本量足够大，那么样本均值`$\overset{―}{x}$`的抽样分布将近似正态分布，其

$$\begin{array}{l} {Mean = \mu\ \ \ \ \ \ \ \ \ \ \ \ \ \ Standard\ Error = SE = \frac{\sigma}{\sqrt{n}}} \end{array}$$(7.1)

另外请注意，*如果原始总体分布是正态的*，那么这个定理对**任何大小**的样本都成立。

值得注意的是，这对*任何分布*都成立，原始分布*不必是钟形的*。证明这个定理，就像比例的中心极限定理（CLT）一样，需要更高级的课程，但可以用模拟再次说明。我们使用总是右偏的指数分布，如下图所示。排队等待时间或某些设备的寿命往往具有这种右偏分布。我们在这里纯粹是为了说明目的。

```
 [ ]: from scipy.stats import expon; import pandas as pd;
     import matplotlib.pyplot as plt; import numpy as np;
     L = 0.5; # shape parameter lambda, scale = 1 / lambda = mean
     xv = np.arange(0,5,0.2)
     dv1 = expon.pdf(x=xv,scale=1/L)
     plt.plot(xv,dv1,'r-',label='L=0.5')

     L = 1;
     dv2 = expon.pdf(x=xv,scale=1/L)
     plt.plot(xv,dv2,'g--',label='L=1')

     L = 2;
     dv3 = expon.pdf(x=xv,scale=1/L)
     plt.plot(xv,dv3,'b-.',label='L=2')
     plt.legend()
```

```
 [ ]: <matplotlib.legend.Legend at 0x7f3ee4e30280>
```

![三条曲线分别代表参数 L 取值为 0.5、1 和 2。红色实线对应 L 等于 0.5，绿色虚线代表 L 等于 1，蓝色点划线对应 L 等于 2。所有曲线都显示下降趋势，开始时陡峭，随着 x 轴增加而趋于平缓，L 值越高，斜率下降越平缓。](img/ufig7_1.jpg)

下面的代码模拟了来自均值为 1/2 的指数分布的样本均值的分布。样本量为`n = 100`。

```
 [ ]: # Simulation of sample means sample size n = 100
     import seaborn as sns; import numpy as np

     L = 2;
     n = 100; numsamples = 20000
     xv = np.repeat(0.0,numsamples)   # sample means
     for j in range(numsamples):

        onesample = np.random.exponential(scale=1/L, size=n)
       xv[j] = np.mean(onesample)

     sns.histplot(xv,bins=14)   # create histogram of sample means
     xvbar = np.mean(xv); # mean of sample means
     xvsd1 = np.std(xv,ddof=1); # standard deviation of sample pmeans
     print('xvbar = {:.6f}, mu = {:.1f}, xvsd1 = {:.6f}, sig/sqrt(n) = {:.6f}'
            .format(xvbar, 1/L, xvsd1, (1/L)/np.sqrt(n)))
```

```
 xvbar = 0.499573, mu = 0.5, xvsd1 = 0.050356, sig/sqrt(n) = 0.050000
```

![数据的分布以 0.5 为中心，呈对称的钟形曲线。x 轴范围从 0.35 到 0.7，y 轴代表计数，在 0.5 附近的值处达到约 4000 的峰值。随着值从中心向任一尾部移动，频率稳步下降，形成正态分布。](img/ufig7_2.jpg)



样本均值的分布（`抽样分布`）是对称的钟形分布（`正态分布`），如上图所示。该样本均值分布的中心（`均值`）非常接近原始总体均值 $\mu = \frac{1}{\lambda} = \frac{1}{2}$。标准差（`标准误`）`SE` 也非常接近中心极限定理预测的值 $SE = \frac{\sigma}{\sqrt{n}} = \frac{\frac{1}{\lambda}}{\sqrt{n}} = \frac{0.5}{\sqrt{100}} = 0.05$。

如果我们尝试用更小的样本量 `n` = 30 来运行，它仍然有效。均值仍然是 0.5，但标准差增大了。

```python
# 样本均值的模拟，样本量 n = 30
import seaborn as sns; import numpy as np

L = 2;
n = 40; numsamples = 10000
xv = np.repeat(0.0,numsamples)   # 样本均值
for j in range(numsamples):

    onesample = np.random.exponential(scale=1/L, size=n)
    xv[j] = np.mean(onesample)

sns.histplot(xv,bins=14)   # 创建样本均值的直方图
xvbar = np.mean(xv); # 样本均值的均值
xvsd1 = np.std(xv,ddof=1); # 样本均值的标准差
print('xvbar = {:.6f}, mu = {:.1f}, xvsd1 = {:.6f}, sig/sqrt(n) = {:.6f}'
      .format(xvbar, 1/L, xvsd1, (1/L)/np.sqrt(n)))
```

```
xvbar = 0.499090, mu = 0.5, xvsd1 = 0.079335, sig/sqrt(n) = 0.079057
```

![一个数据集显示出对称的钟形分布，以 x 轴上的 0.5 为中心，范围从 0.3 到 0.8。y 轴表示计数，在中心值处达到约 2000 的峰值。随着数值向尾部发散，计数稳步下降，形成正态分布。](img/ufig7_3.jpg)

下面的模拟显示了一个非常小的样本量 `n` = 10，分布是右偏的，不再是钟形，如图所示。

```python
# 样本均值的模拟，小样本量 n = 10
import seaborn as sns; import numpy as np

L = 2;
n = 10; numsamples = 10000
xv = np.repeat(0.0,numsamples)   # 样本均值
for j in range(numsamples):

    onesample = np.random.exponential(scale=1/L, size=n)
    xv[j] = np.mean(onesample)

sns.histplot(xv,bins=14)   # 创建样本均值的直方图
xvbar = np.mean(xv); # 样本均值的均值
xvsd1 = np.std(xv,ddof=1); # 样本均值的标准差
print('xvbar = {:.6f}, mu = {:.1f}, xvsd1 = {:.6f}, sig/sqrt(n) = {:.6f}'
      .format(xvbar, 1/L, xvsd1, (1/L)/np.sqrt(n)))
```

```
xvbar = 0.498134, mu = 0.5, xvsd1 = 0.156169, sig/sqrt(n) = 0.158114
```

![一个正偏态分布，x 轴范围从 0.2 到 1.2。峰值出现在 0.4 左右，计数超过 2000。随着数值向右尾部增加，计数逐渐减少，表明这是一个右偏数据集。](img/ufig7_4.jpg)

然而，让我们用 `n` = 10 重新运行之前的模拟，但这次是从标准正态分布中抽样。这再次产生了一个正态抽样分布，如下图所示，这说明了中心极限定理末尾的评论：对于正态的基础分布，中心极限定理对任何大小的样本都成立。

```python
# 样本均值的模拟，小样本量 n = 10
import seaborn as sns; import numpy as np

n = 10; numsamples = 10000
xv = np.repeat(0.0,numsamples)   # 样本均值
for j in range(numsamples):

    onesample = np.random.normal(size=n)
    xv[j] = np.mean(onesample)

sns.histplot(xv,bins=14)   # 创建样本均值的直方图
xvbar = np.mean(xv); # 样本均值的均值
xvsd1 = np.std(xv,ddof=1); # 样本均值的标准差
print('xvbar = {:.6f}, mu = {:.1f}, xvsd1 = {:.6f}, sig/sqrt(n) = {:.6f}'
      .format(xvbar, 0, xvsd1, (1)/np.sqrt(n)))
```

```
xvbar = -0.008623, mu = 0.0, xvsd1 = 0.314911, sig/sqrt(n) = 0.316228
```

![一个对称分布以 x 轴上的 0 为中心，范围从负 1 到正 1。最高的条形出现在 0 处，计数超过 2000。随着数值从中心向两个尾部移动，计数对称下降，形成钟形模式，表明是正态分布。](img/ufig7_5.jpg)

与样本比例的中心极限定理相比，样本均值的中心极限定理有一个重要的复杂之处。对于比例，标准误使用相同的比例 `p`：$SE = \sqrt{\frac{p(1 - p)}{n}}$，而对于均值，标准误 $SE = \frac{\sigma}{\sqrt{n}}$ 依赖于总体标准差 `σ`，而 `σ` 通常是未知的，必须进行估计。任何估计都不完美，因此需要一个更分散的 t 分布，这将在稍后介绍。

应用样本均值 $\overset{―}{x}$ 的中心极限定理需要满足两个条件：

1.  **独立性**

样本观测值必须是独立的。例如，当简单随机样本的大小小于总体的 10% 时，此条件得到满足。

2.  **正态性**

当样本量**较小**时，样本观测值必须来自**正态**分布的总体。样本量越大，这个条件就可以**放宽**得越多。这个条件诚然更*模糊*。对于现实数据，特别是样本量较小时，没有好的方法来检验正态性条件。例如，下面的图是从正态分布中随机抽取的 20 个数字的直方图，但它看起来一点也不像钟形。

![数据值在 20 到 60 之间的计数分布。x 轴代表数据值，而 y 轴显示计数。最高的条形（每个计数为 5）集中在 30 和 40 左右。随着数值向 20 和 60 移动，计数减少，在 60 附近观察到最低计数为 1。](img/ufig7_6.jpg)

取而代之的是使用两条**经验法则**：

1.  2a. 如果样本量 `n` ≤ 30 且数据中没有明显的异常值，则假设数据来自近似正态分布。

2.  2b. 如果样本量 `n` > 30 且没有特别极端的异常值，则假设 $\overset{―}{x}$ 的抽样分布是近似正态的（中心极限定理），即使基础个体分布不是正态的。

例如，考虑下面的图。左边的样本有 `n` = 20 < 30 个观测值。它没有任何明显的异常值（见下左图）。直方图中有一个向右的峰值，但它不是一个明显的异常值。因此，满足正态性条件。另一方面，右边的样本有 `n` = 50 > 30 个观测值，但有特别极端的异常值，因此正态性条件不满足（见下右图）。如果实际数据可用，可以使用 Shapiro 检验来评估正态性假设（低 p 值意味着拒绝正态性的原假设）。结果与我们的视觉线索非常吻合。不过应该注意的是，模拟表明本章介绍的 t 检验程序是**稳健的**——不严重依赖于正态性假设。

```python
import numpy as np; import seaborn as sns
import matplotlib.pyplot as plt; from scipy.stats import shapiro

x = [40.93, 40.94, 49.02, 23.93, 48.10, 45.56,
     38.55, 31.83, 23.12, 27.69, 27.34, 51.01,
     42.44, 52.21, 42.30, 36.55, 44.01, 30.51,
     46.71, 24.66, 70]
out1 = shapiro(x)
print('1st data pvalue = ', out1.pvalue)
fig, axs = plt.subplots(1, 2,figsize=(10,5))
sns.histplot(x,ax=axs[0])

x = np.random.normal(loc=40, scale=10, size=50);
x = np.append(x,[125,127]);
out1 = shapiro(x)
print('2nd data pvalue = ', out1.pvalue)
sns.histplot(x,ax=axs[1])
```

```
1st data pvalue =   0.24952353537082672
2nd data pvalue =   2.485375905081355e-09
```

```
<Axes: ylabel='Count'>
```



![数据值在 30 到 70 之间的计数以直方图表示。最高的条形图计数为 6，出现在 30 附近。计数稳步下降，在 70 附近达到最低计数 1。第二个直方图显示了数据值在 20 到 120 之间的计数。峰值计数为 14，出现在 40 到 50 左右。计数逐渐减少，在 120 附近达到低值，显示出一个向右偏斜的分布，具有长右尾。](img/ufig7_7.jpg)

当数据无法直接获取时，我们可以尝试根据经验评估数据的正态性和偏度。例如，考虑银行账户的分布。绝大多数账户拥有中等金额，而相对极小的一部分积累了数百万甚至数十亿美元。因此，该分布是极度偏斜的。另一方面，考试分数往往呈钟形分布，即使对于较小的样本量，我们也可以使用中心极限定理。

### 7.1.1 T 分布

上述中心极限定理在标准误的公式 $SE = \frac{\sigma}{\sqrt{n}}$ 中包含了真实的总体标准差 `σ`，而这通常是未知的。对于样本比例的分布，未知的真实总体比例 `p` 用样本比例 `p̂` 来近似：

$$\begin{array}{l} {SE = \sqrt{\frac{p(1 - p)}{n}} \approx \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}} \end{array}$$

类似地，对于样本均值，真实总体标准差 `σ` 用样本标准差 `s` 来近似：

$$\begin{array}{l} {SE = \frac{\sigma}{\sqrt{n}} \approx \frac{s}{\sqrt{n}}} \end{array}$$

$$\begin{array}{l} {s = \sqrt{\frac{\sum{(x_{i} - \overset{―}{x})^{2}}}{n - 1}}} \end{array}$$

对于较大的样本量 `n` ≥ 30，样本标准差 `s` 可以相当准确地估计总体值 `σ`。然而，对于较小的样本 `n` < 30，这种估计就不那么精确了。在这种情况下，W. 戈塞特证明，样本均值的分布应该用一个略有不同的 `t 分布` 来建模。它也是 `对称且呈钟形` 的，但 `更分散（尾部更厚）`。因此，观测值落在距离均值超过 2 个标准差之外的可能性比正态分布下更大。与 `χ²` 非常相似，t 分布不是单一的，而是一个基于以下内容的分布族：

$$\begin{array}{l} {自由度 = df = n - 1 = (观测值数量) - 1} \end{array}$$

下图显示了几个 t 分布（具有不同的自由度）和标准正态分布。随着自由度的增加，t 分布趋近于标准正态分布。对于 `df` > 30，视觉上几乎无法区分。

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

```
<matplotlib.legend.Legend at 0x7f5140ce4e50>
```

![不同自由度的 t 分布与正态分布的比较。x 轴代表数值，y 轴代表概率密度。自由度分别为 2、4、10 和 30 的 t 分布随着自由度的增加逐渐接近正态分布。较低的自由度显示出更重的尾部，而较高的自由度则与正态曲线紧密对齐。](img/ufig7_8.jpg)

下图显示了我们通常的 90%、95%和 99%的置信区间中间区域，对应于 `df` = `n` − 1 = 10 − 1 = 9 的 t 分布。整体形状与标准正态曲线相同，但临界值更大，区域更宽。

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

```
 ConfLevel   alpha    tstar
    0        0.90    0.10   1.8331
    1        0.95    0.05   2.2622
    2        0.99    0.01   3.2498
```

![三条正态分布曲线，阴影区域。每个图代表不同水平的置信区间。左图突出了中心区域，两端各有 0.05 的尾部。中间图进一步缩小了中心区域，每端尾部为 0.025。右图显示了最受限制的中心区域，每侧留下 0.005 的尾部。x 轴范围从-4 到 4，y 轴峰值在 0.4 左右。](img/ufig7_9.jpg)

### 7.1.2 单样本均值的置信区间

在关于比例的第 5 章中，推导了样本比例的置信区间公式，该公式表明：

$$\begin{array}{l} {\text{点估计} \pm z^{\ast} \times SE = \hat{p} \pm z^{\star}\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}} \end{array}$$

类似地，单样本均值的置信区间构建为：

$$\begin{array}{l} {\text{点估计} \pm t_{df}^{\star} \times SE = \overset{―}{x} \pm t_{df}^{\star}\frac{s}{\sqrt{n}}} \end{array}$$

其中误差范围为：

$$\begin{array}{l} {误差范围 = e = t_{df}^{\star}\frac{s}{\sqrt{n}}\Rightarrow} \end{array}$$(7.2)

$$\begin{array}{l} {CI = \overset{―}{x} \pm e} \end{array}$$(7.3)

**示例**

对 20 辆汽车进行了有害排放物的随机抽样测试。平均值为 0.174 g/mi，标准差为 0.016 g/mi（最小值 0.142，最大值 0.202）。构建 90%、95%和 99%的置信区间。美国环保署要求这些排放物不得超过 0.165 g/mi。这一要求是否得到满足？

由于观测值是简单随机样本，独立性成立。如下方的 Python 代码所示，最小和最大观测值都在均值的 2.5 个标准差范围内，因此没有极端异常值。为什么是 2.5？这是另一个经验法则。对于正态分布，95%的数据落在距离均值大约 2 个标准差的范围内。t 分布稍微更分散一些，因此使用 2.5。因此，在这种情况下，正态性假设似乎是合理的。下面的代码总结了在给定一组显著性水平下计算置信区间所需的步骤。




# 单样本均值置信区间

## 函数定义与调用

```python
def OneMeanCI(xbar, s, n, ConfidenceLevels):
    import numpy as np
    from scipy.stats import t
    import pandas as pd
    import matplotlib.pyplot as plt
    print('One Mean Confidence Interval function')
    print('Sample mean xbar = ', xbar)
    print('Sample standard deviation = ', s)
    print('Sample size n = ', n)
    print('Confidence Levels', ConfidenceLevels, '\n')

    ConfLevel = np.array(ConfidenceLevels)  # confidence level
    alpha = 1 - ConfLevel  # error level corresponding to confidence level
    print('xbar -+ 2.5*s bounds are {:.4f}, {:.4f}'.format(xbar - 2.5 * s, xbar + 2.5 * s))

    SE = s / np.sqrt(n)  # standard error for Confidence Interval (CI)
    print('Standard Error = SE = s/sqrt(n) = {:.3f}/sqrt({:d}) = {:.4f}'.format(s, n, SE))
    df1 = n - 1
    print('degree of freedom = df1 = {:d}-1 = {:d}\n'.format(n, df1))
    tstar = t.ppf(1 - alpha / 2, df=df1)  # t critical
    MarginErr = tstar * SE  # margin of error
    CIL = xbar - MarginErr
    CIR = xbar + MarginErr
    display = pd.DataFrame({
        'ConfLevel': ConfLevel,
        'tstar': tstar,
        'SE': SE,
        'MarginErr': MarginErr,
        'xbar': xbar,
        'CIL': CIL,
        'CIR': CIR
    })
    pd.set_option("display.precision", 4)
    print(display, '\n')

    fig, axs = plt.subplots(1, 3, figsize=(10, 3), sharey=True)
    xv = np.arange(-4, 4, 0.01)
    axs[0].plot(xv, t.pdf(xv, df=df1))
    px = np.arange(-tstar[0], tstar[0], 0.01)
    axs[0].fill_between(px, t.pdf(px, df=df1), color='r')
    axs[0].text(-3.9, 0.03, "0.05")
    axs[0].text(3.0, 0.03, "0.05")

    axs[1].plot(xv, t.pdf(xv, df=df1))
    px = np.arange(-tstar[1], tstar[1], 0.01)
    axs[1].fill_between(px, t.pdf(px, df=df1), color='r')
    axs[1].text(-4, 0.03, "0.025")
    axs[1].text(2.9, 0.03, "0.025")

    axs[2].plot(xv, t.pdf(xv, df=df1))
    px = np.arange(-tstar[2], tstar[2], 0.01)
    axs[2].fill_between(px, t.pdf(px, df=df1), color='r')
    axs[2].text(-4.1, 0.03, "0.005")
    axs[2].text(2.8, 0.03, "0.005")
```

```python
OneMeanCI(xbar=0.174, s=0.016, n=20, ConfidenceLevels=[0.90, 0.95, 0.99])
```

```
One Mean Confidence Interval function
    Sample mean xbar = 0.174
    Sample standard deviation = 0.016
    Sample size n = 20
    Confidence Levels [0.9, 0.95, 0.99]

    xbar -+ 2.5*s bounds are 0.1340, 0.2140
    Standard Error = SE = s/sqrt(n) = 0.016/sqrt(20) = 0.0036
    degree of freedom = df1 = 20-1 = 19

        ConfLevel    tstar       SE   MarginErr    xbar      CIL      CIR
    0        0.90   1.7291   0.0036      0.0062   0.174   0.1678   0.1802
    1        0.95   2.0930   0.0036      0.0075   0.174   0.1665   0.1815
    2        0.99   2.8609   0.0036      0.0102   0.174   0.1638   0.1842
```

![三幅图展示了具有不同阴影中心区域的正态分布曲线。第一幅图显示曲线带有红色阴影，两侧尾部各留出 0.05，表示 90%置信区间。第二幅图阴影更窄，两侧尾部各留出 0.025，对应 95%置信区间。第三幅图阴影最窄，两侧尾部各留出 0.005，代表 99%置信区间。所有图的 x 轴范围从-4 到 4，y 轴峰值在 0.4 左右。](img/ufig7_10.jpg)

标准误差为：

$$SE = \frac{0.016}{\sqrt{20}} = 0.00358$$

误差范围为：

$$e = t^{\star} \cdot SE = t^{\star} \cdot 0.00358$$

然后，每个置信水平的置信区间通过以下公式获得：

$$\bar{x} \pm e = 0.174 \pm t^{\star} \cdot 0.00358$$

通过这种方式，我们得到了上表中所有标准水平的置信区间。此外，上图也说明了这些区间。我们有 90%的把握认为真实的人口平均排放量在 0.168 到 0.18 之间，95%的把握在 0.167 到 0.181 之间，99%的把握在 0.164 到 0.184 之间。随着置信水平的提高，置信区间变得越来越宽（与比例的情况相同）。最常见的 95%置信区间完全高于 EPA 要求的 0.165，这意味着人口均值不符合污染标准。然而，请注意，如果我们使用 99%的水平，置信区间包含 0.165，因此置信水平很重要。尽管如此，为了满足 EPA 标准，我们希望置信区间完全低于 0.165。

## 示例

在一项测试大蒜降低胆固醇水平有效性的研究中，25 名随机选择的受试者定期食用固定量的生大蒜。胆固醇水平的变化平均值为-1.7，标准差为 4.2。该差异的最小值为-10.1，最大值为 7.9。构建治疗后 LDL 胆固醇平均净变化的 90%、95%和 99%置信区间。

观测值是一个简单随机样本；因此独立性是合理的。我们可以假设数据没有显示出任何明显的异常值，因为所有观测值都在均值的 2.5 个标准差范围内。因此，正态性假设似乎是合理的。

```python
OneMeanCI(xbar=-1.7, s=4.2, n=25, ConfidenceLevels=[0.90, 0.95, 0.99])
```

```
One Mean Confidence Interval function
    Sample mean xbar = -1.7
    Sample standard deviation = 4.2
    Sample size n = 25
    Confidence Levels [0.9, 0.95, 0.99]

    xbar -+ 2.5*s bounds are -12.2000, 8.8000
    Standard Error = SE = s/sqrt(n) = 4.200/sqrt(25) = 0.8400
    degree of freedom = df1 = 25-1 = 24

        ConfLevel    tstar     SE   MarginErr   xbar      CIL      CIR
    0        0.90   1.7109   0.84      1.4371   -1.7 -3.1371 -0.2629
    1        0.95   2.0639   0.84      1.7337   -1.7 -3.4337  0.0337
    2        0.99   2.7969   0.84      2.3494   -1.7 -4.0494  0.6494
```

![三幅图展示了具有不同置信区间的正态分布曲线，由阴影中心区域表示。第一幅图两侧尾部各为 0.05，对应 90%置信区间。第二幅图两侧尾部各为 0.025，代表 95%置信区间。第三幅图两侧尾部各为 0.005，表示 99%置信区间。所有三幅图的 x 轴范围均为-4 到 4，y 轴峰值在 0.4 左右。](img/ufig7_11.jpg)

标准误差为：

$$SE = \frac{4.2}{\sqrt{25}} = 0.84$$

误差范围为：

$$e = t^{\star} \cdot SE = t^{\star} \cdot 0.84$$

然后，每个置信水平的置信区间通过以下公式获得：

$$\bar{x} \pm e = -1.7 \pm t^{\star} \cdot 0.84$$

我们有 90%的把握认为真实的 LDL 胆固醇平均变化在-3.137 到-0.263 之间，95%的把握在-3.434 到 0.034 之间，99%的把握在-4.049 到 0.649 之间。随着置信水平的提高，区间变得越来越宽。最常见的 95%置信区间包含 0，这意味着大蒜无效。请注意，如果我们使用 90%的水平，置信区间全为负值，这意味着胆固醇有效降低，因此再次说明，置信水平的选择可能非常重要。

### 7.1.3 单样本均值 t 检验

单样本均值假设检验的程序与单样本比例的检验类似。首先设定原假设`H0`和备择假设`H1`。然后，假设`H0`为真，计算标准化检验统计量`t`，并在适当的 t 分布下找到 p 值区域。t 统计量公式类似于比例的 z 统计量。对于比例：

$$H0: p = p_{0} \quad SE = \sqrt{\frac{p_{0}(1 - p_{0})}{n}}$$

$$z = \frac{(\text{point estimate}) - (\text{null value})}{SE} = \frac{\hat{p} - p_{0}}{SE}$$

类似地，对于单样本均值：

$$H0: \mu = \mu_{0} \quad SE = \frac{s}{\sqrt{n}} \quad df = n - 1$$

$$t_{df} = \frac{(\text{point estimate}) - (\text{null value})}{SE} = \frac{\bar{x} - \mu_{0}}{SE}$$

## 示例




一家咨询公司声称其顾问平均每小时赚取 150 美元。在一个包含 24 名顾问的随机样本中，平均费率为每小时 127 美元，标准差为每小时 41 美元（最低 100 美元，最高 180 美元）。在 5%的显著性水平下进行假设检验。

**H0** : `μ` = 150 (**假设为真**)。

**H1** : `μ` ≠ 150

该假设检验旨在确定样本均值 $\overset{―}{x} = 127$ 是否与声称的零假设 `μ[0]` = 150 存在显著差异。

下面的代码在一个函数中实现了上述公式。它还展示了稍后将讨论的 Cohen D 的计算。

```python
 [ ]: def OneMeanTtest(xbar,s,n,mu0,ConfidenceLevels):
       import numpy as np; from scipy.stats import t; import pandas as pd
       import matplotlib.pyplot as plt
       print('One Mean T test detailed computation')
       print('Sample mean xbar = {:.4f}'.format(xbar))
       print('Sample standard deviation = {:.4f}'.format(s))
       print('Sample size n = {:d}'.format(n))
       print('Null hypothesis claimed mean mu0 = ', mu0)
       print('Confidence Levels',ConfidenceLevels,'\n')

       print('H0: mu = mu0')
       print('H1: mu not mu0   or one-sided test\n')

        print('xbar -+ 2.5*s bounds are {:.4f}, {:.4f}'.format(xbar-2.5*s,xbar+2.
      ↪5*s))
        SE = s/np.sqrt(n);   # standard error for Confidence Interval (CI)
        print('Standard Error = SE = s/sqrt(n) = {:.4f}/sqrt({:d}) = {:.4f}'
               .format(s,n,SE))
        df1 = n-1; print('degree of freedom = df1 = {:d}-1 = {:d}\n'.format(n,df1))
        meansdiff = xbar - mu0
        print("meansdiff = xbar - mu0 = {:.4f} - {:.4f} = {:.4f}"
                 .format(xbar,mu0,meansdiff))
        t1 = meansdiff/SE
        print("test statistic = t1 = meansdiff/SE = {:.4f}/{:.4f} = {:.4f}"
               .format(meansdiff,SE,t1))
        pval2 = 2*(1-t.cdf(np.abs(t1),df=df1));   # 2-sided p-value
        print('P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =\n',̺
      ↪pval2, pval2/2,'\n')

       CohenD = meansdiff/s
       print("Cohen D = meansdiff/s = {:.4f}/{:.4f} = {:.4f}\n"
              .format(meansdiff,s,CohenD))

       # P-value graphical illustration FYI-----------------------------
       xv = np.arange(-4, 4, 0.001)
       plt.plot(xv, t.pdf(xv,df=df1))
       xL=np.arange(-4,-np.abs(t1),0.001)
       plt.fill_between(xL,t.pdf(xL,df=df1),color='r')
       xR=np.arange(np.abs(t1),4,0.001)
       plt.fill_between(xR,t.pdf(xR,df=df1),color='b')
       #------------------------------------------------------------------

       print('Confidence Interval (CI) approach')
       ConfLevel = np.array(ConfidenceLevels) # confidence level
       alpha = 1-ConfLevel # error level corresponding to confidence level
       print('Critical t = tstar = t.ppf(1-alpha/2,df=df1)')
       tstar = t.ppf(1-alpha/2,df=df1);     # tz critical
       print('Margin of error = tstar*SE')
       MarginErr = tstar*SE; # margin of error
       print('CI = xbar +- MarginErr')
       CIL = xbar - MarginErr;   CIR = xbar + MarginErr;
       display = pd.DataFrame({'ConfLevel':ConfLevel,'tstar':tstar,'SE':SE,   \
                      'MarginErr':MarginErr,'xbar':xbar,'CIL':CIL,'CIR':CIR});
       pd.set_option("display.precision", 4); print(display,'\n')
```

```python
 [ ]: OneMeanTtest(xbar=127,s=41,n=24,mu0=150,ConfidenceLevels=[0.90,0.95,0.99])
```

```
 One Mean T test detailed computation
    Sample mean xbar = 127.0000
    Sample standard deviation = 41.0000
    Sample size n = 24
    Null hypothesis claimed mean mu0 = 150
    Confidence Levels [0.9, 0.95, 0.99]

    H0: mu = mu0
    H1: mu not mu0   or one-sided test

    xbar -+ 2.5*s bounds are 24.5000, 229.5000
    Standard Error = SE = s/sqrt(n) = 41.0000/sqrt(24) = 8.3691
    degree of freedom = df1 = 24-1 = 23

    meansdiff = xbar - mu0 = 127.0000 - 150.0000 = -23.0000
    test statistic = t1 = meansdiff/SE = -23.0000/8.3691 = -2.7482
    P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
     0.011450910049694007 0.005725455024847004

    Cohen D = meansdiff/s = -23.0000/41.0000 = -0.5610

    Confidence Interval (CI) approach
    Critical t = tstar = t.ppf(1-alpha/2,df=df1)
    Margin of error = tstar*SE
    CI = xbar +- MarginErr
       ConfLevel   tstar       SE MarginErr xbar         CIL        CIR
    0       0.90 1.7139 8.3691      14.3435   127   112.6565   141.3435
    1       0.95 2.0687 8.3691      17.3128   127   109.6872   144.3128
    2       0.99 2.8073 8.3691      23.4948   127   103.5052   150.4948
```

![一条以 0 为中心的正态分布曲线，峰值约为 0.4。x 轴范围从-4 到 4，左侧尾部为红色阴影，右侧尾部为蓝色阴影，代表分布中特定的关注区域。](img/ufig7_12.jpg)

t 检验的假设：

1.  基于简单随机样本，假设独立性。

2.  如代码所示，给定的最小和最大数据值均在均值的 2.5 个标准差范围内，因此没有极端异常值，可以假设正态性，并应用 t 检验。另请注意，正如我们之前提到的，t 检验过程是稳健的，即在任何情况下都不严重依赖于正态性假设。

因此，$\frac{\overset{―}{x} - \mu_{0}}{SE}$ 的抽样分布（**零分布**）是 t 分布，其中 $SE = \frac{s}{\sqrt{n}}$ = $\frac{41}{\sqrt{24}} = 8.369$。

**p 值**是在我们的 t 零分布下（如上图所示），观察到样本均值 $\overset{―}{x} = 127$ 或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{127 - 150}{8.369} = - 2.748} \end{array}$$

备择假设 `H1` : `μ` ≠ 150 是双侧的；因此必须同时考虑左右尾部。尾部下的面积之和为 p 值 = 0.0114509 < 0.05 = `α`，如上图所示。因此，有足够的证据拒绝初始假设 H0: `μ` = 150。因此，顾问们的平均收入并非每小时 150 美元，存在显著差异。然而请注意，如果我们使用更低的 `α` = 0.01 水平，我们将*无法*拒绝 H0，因此显著性水平 `α` 的选择非常重要。

使用置信区间方法，我们有 95%的把握（对应 5%的显著性错误率）认为真实总体均值在 109.69 到 144.31 之间。该区间*不*包含声称的 `H0` : `μ` = 150，这证实了拒绝 H0。如果使用 99%的水平，置信区间 (103.51, 150.49) 将包含 150（勉强包含），导致无法拒绝 H0。

**示例**

当 20 人使用一种流行的节食法一年后，他们的平均体重减轻了 2.7 磅，标准差为 6.1 磅（最低-8 磅，最高 10 磅）。使用 0.01 的显著性水平来检验平均体重减轻不是 0 磅的说法。根据这些结果，该节食法似乎有效吗？

**H0** : `μ` = 0 (**假设为真**)

**H1** : `μ` ≠ 0

该假设检验旨在确定样本均值 $\overset{―}{x} = 2.7$ 是否与声称的零假设 `μ[0]` = 0 存在显著差异。

```python
 [ ]: OneMeanTtest(xbar=2.7,s=6.1,n=20,mu0=0,ConfidenceLevels=[0.90,0.95,0.99])
```



# 单样本 T 检验详细计算

样本均值 `xbar` = 2.7000
样本标准差 = 6.1000
样本量 `n` = 20
零假设声称均值 `mu0` = 0
置信水平 [0.9, 0.95, 0.99]

`H0: mu = mu0`
`H1: mu not mu0` 或单侧检验

`xbar` -+ 2.5*`s` 边界为 -12.5500, 17.9500
标准误 = `SE` = `s/sqrt(n)` = 6.1000/`sqrt(20)` = 1.3640
自由度 = `df1` = 20-1 = 19

`meansdiff` = `xbar` - `mu0` = 2.7000 - 0.0000 = 2.7000
检验统计量 = `t1` = `meansdiff/SE` = 2.7000/1.3640 = 1.9795
`P-values=2*(1-t.cdf(np.abs(t1),df=df1))`, 双侧和单侧 =
0.06243778951725898 0.03121889475862949

Cohen D = `meansdiff/s` = 2.7000/6.1000 = 0.4426

置信区间 (CI) 方法
临界 `t` = `tstar` = `t.ppf(1-alpha/2,df=df1)`
误差范围 = `tstar*SE`
`CI` = `xbar` +- `MarginErr`

| 置信水平 | tstar | SE | 误差范围 | xbar | CI 下限 | CI 上限 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0.90 | 1.7291 | 1.364 | 2.3585 | 2.7 | 0.3415 | 5.0585 |
| 0.95 | 2.0930 | 1.364 | 2.8549 | 2.7 | -0.1549 | 5.5549 |
| 0.99 | 2.8609 | 1.364 | 3.9023 | 2.7 | -1.2023 | 6.6023 |

![一条以 0 为中心、峰值约为 0.4 的正态分布曲线。x 轴范围从-4 到 4。曲线下有两个特定区域被阴影覆盖：靠近-2 的左尾被涂成红色，靠近+2 的右尾被涂成蓝色。](img/ufig7_13.jpg)

t 检验的假设与前一个问题相同。简单随机抽样确保了独立性。数据的最小值/最大值在均值的 2.5 个标准差范围内，因此没有极端异常值。

因此，`$\frac{\overset{―}{x} - \mu_{0}}{SE}$` 的抽样分布（**零分布**）是自由度为 `$SE = \frac{s}{\sqrt{n}} = \frac{6.1}{\sqrt{20}} = 1.364$` 的 t 分布。t 检验程序通常对偏离正态性的小幅变化具有稳健性。

**p 值**是在我们的 t 零分布下（如上图所示），观察到样本均值 `$\overset{―}{x} = 2.7$` 或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{2.7 - 0}{1.364} = 1.979} \end{array}$$

备择假设是双侧的 `H1 : μ ≠ 0`，因此必须考虑两个尾部。两个尾部的面积之和为 p 值 = 0.0624378 > 0.01 = `α`，如上图所示。因此，我们得出结论，*没有*足够的证据拒绝初始假设 `H0`。因此，该饮食似乎无效。即使在最常见的 `α = 0.05` (5%) 水平下，结论也成立，但在 10%水平下不成立。

使用置信区间方法，我们有 99%的把握（对应 1%的显著性错误率）认为真实总体均值在-1.2 到 6.6 之间。这个区间包含了声称的 `H0 : μ = 0`，这证实了我们*不*拒绝 `H0` 的结论。95%的置信区间也包含 0，但 90%的置信区间不包含，这证实了我们之前的观察。

到目前为止，我们只考虑了双侧检验。让我们研究一些单侧检验，调整置信区间的水平，类似于比例检验。

## 示例

一家公司声称能将学生的数学成绩在 Regents 考试中提高到**至少**70 分。消费者保护机构正在检验他们的声明。随机抽取了 20 名学生的样本，平均分为 65，标准差为 9。在 5%的显著性水平下检验该声明。

由于是**至少**，备择假设是单侧的。此外，由于消费者保护机构正在检验他们的声明，他们试图驳斥它，所以 `H1` 与公司的声明相反。

**`H0` : `μ = 70` (假设为真)。**

**`H1` : `μ < 70`**

假设检验旨在确定样本均值 `$\overset{―}{x} = 65$` 是否显著**低于**声称的零假设 `H0`。

```
 [ ]: OneMeanTtest(xbar=65,s=9,n=20,mu0=70,ConfidenceLevels=[0.90,0.95,0.99])
```

```
 单样本 T 检验详细计算
    样本均值 xbar = 65.0000
    样本标准差 = 9.0000
    样本量 n = 20
    零假设声称均值 mu0 = 70
    置信水平 [0.9, 0.95, 0.99]

    H0: mu = mu0
    H1: mu not mu0   或单侧检验

    xbar -+ 2.5*s 边界为 42.5000, 87.5000
    标准误 = SE = s/sqrt(n) = 9.0000/sqrt(20) = 2.0125
    自由度 = df1 = 20-1 = 19

    meansdiff = xbar - mu0 = 65.0000 - 70.0000 = -5.0000
    检验统计量 = t1 = meansdiff/SE = -5.0000/2.0125 = -2.4845
    P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 双侧和单侧 =
     0.02246083562915424 0.01123041781457712

    Cohen D = meansdiff/s = -5.0000/9.0000 = -0.5556

    置信区间 (CI) 方法
    临界 t = tstar = t.ppf(1-alpha/2,df=df1)
    误差范围 = tstar*SE
    CI = xbar +- MarginErr
       置信水平   tstar       SE 误差范围 xbar        CI 下限       CI 上限
    0       0.90 1.7291 2.0125       3.4798    65   61.5202   68.4798
    1       0.95 2.0930 2.0125       4.2121    65   60.7879   69.2121
    2       0.99 2.8609 2.0125       5.7575    65   59.2425   70.7575
```

![一条以 0 为中心、峰值约为 0.4 的正态分布曲线。x 轴范围从-4 到 4。曲线下有两个特定区域被阴影覆盖：靠近-3 的左尾被涂成红色，靠近+3 的右尾被涂成蓝色。](img/ufig7_14.jpg)

t 检验的假设成立。一如既往，假设是简单随机抽样，这确保了独立性。本例中未给出数据的最小值/最大值，但考试成绩往往呈正态分布。

因此，`$\frac{\overset{―}{x} - \mu_{0}}{SE}$` 的抽样分布（**零分布**）是自由度为 `$SE = \frac{s}{\sqrt{n}} = \frac{9}{\sqrt{20}} = 2.012$` 的 t 分布。t 检验程序通常对偏离正态性的小幅变化具有稳健性。

**p 值**是在我们的零分布下（如图所示），观察到样本均值 `$\overset{―}{x} = 70$` 或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{65 - 70}{2.012} = - 2.485} \end{array}$$

备择假设是向左的单侧 `H1 : μ < 70`，因此只有左尾贡献。该尾部下的面积是 p 值 = 0.0112304 < 0.05 = `α`，如上图所示。因此，有足够的证据拒绝初始假设 `H0: μ = 65`。

再次强调，对于单侧检验，我们必须使用 `1 − 2α = 1 − 2 ⋅ 0.05 = 0.90` 的置信水平。因此，我们有 90%的把握（10%的显著性错误）认为真实总体均值在 61.52 到 68.48 之间，这个区间*不*包含声称的 `H0 : μ = 70`，这证实了我们拒绝 `H0` 的结论。

与比例情况类似的论证是，任何高于 70 的样本均值 `$\overline{x}$` 已经使 `H1 : μ < 70` 无效，没有理由继续检验这样的备择假设。消费者保护机构对该公司没有理由。此外，即使样本均值 `$\overline{x}$` 低于 70，它也必须足够低，才能显著低于 70，从而拒绝 `H0`。在上述案例中确实如此，但下面的代码显示了 `$\overline{x} = 68$` 的相同计算，它不够低，导致 p 值高于 0.05，未能拒绝 `H0`，如下图所示。

```
 [ ]: OneMeanTtest(xbar=68,s=9,n=20,mu0=70,ConfidenceLevels=[0.90,0.95,0.99])
```



# 单样本 T 检验详细计算

样本均值 `xbar` = 68.0000
样本标准差 = 9.0000
样本量 `n` = 20
零假设声称均值 `mu0` = 70
置信水平 [0.9, 0.95, 0.99]

`H0: mu = mu0`
`H1: mu not mu0` 或单侧检验

`xbar -+ 2.5*s` 边界为 45.5000, 90.5000
标准误 = `SE` = `s/sqrt(n)` = 9.0000/sqrt(20) = 2.0125
自由度 = `df1` = 20-1 = 19

`meansdiff` = `xbar - mu0` = 68.0000 - 70.0000 = -2.0000
检验统计量 = `t1` = `meansdiff/SE` = -2.0000/2.0125 = -0.9938
`P-values=2*(1-t.cdf(np.abs(t1),df=df1))`，双侧和单侧 =
0.3328052573100222 0.1664026286550111

科恩 D = `meansdiff/s` = -2.0000/9.0000 = -0.2222

置信区间 (CI) 方法
临界 t 值 = `tstar` = `t.ppf(1-alpha/2,df=df1)`
误差范围 = `tstar*SE`
`CI = xbar +- MarginErr`

| 置信水平 | tstar | SE | 误差范围 | xbar | CI 下限 | CI 上限 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0.90 | 1.7291 | 2.0125 | 3.4798 | 68 | 64.5202 | 71.4798 |
| 0.95 | 2.0930 | 2.0125 | 4.2121 | 68 | 63.7879 | 72.2121 |
| 0.99 | 2.8609 | 2.0125 | 5.7575 | 68 | 62.2425 | 73.7575 |

![一条正态分布曲线，其峰值大约在 0 处。x 轴范围从-4 到 4。曲线下有两个显著区域被着色：左侧从-4 到大约-1 的区域被涂成红色，而右侧从大约+1 到 4 的区域被涂成蓝色。](img/ufig7_15.jpg)

## 示例

一家瓶装水公司声称其瓶装水中砷含量最多为 1 ppm（百万分之一）。一家消费者机构准备检验这一声明。随机抽取了 25 瓶样本，砷的平均浓度为 1.09，标准差为 0.24（最小值 0.9，最大值 1.37）。在 5%的显著性水平下检验该声明。

由于是**最多**的声明，备择假设是单侧的。此外，由于消费者保护机构是在检验该公司的声明，他们试图驳斥它，因此备择假设与公司的声明相反。

**H0** : `μ` = 1 (**假设为真**)。

**H1** : `μ` > 1

假设检验旨在确定样本均值 `$\overset{―}{x} = 1.09$` 是否显著高于声称的零假设 `H0`。

```
[ ]: OneMeanTtest(xbar=1.09,s=0.24,n=25,mu0=1,ConfidenceLevels=[0.90,0.95,0.99])
```

```
单样本 T 检验详细计算
    样本均值 xbar = 1.0900
    样本标准差 = 0.2400
    样本量 n = 25
    零假设声称均值 mu0 = 1
    置信水平 [0.9, 0.95, 0.99]

    H0: mu = mu0
    H1: mu not mu0   或单侧检验

    xbar -+ 2.5*s 边界为 0.4900, 1.6900
    标准误 = SE = s/sqrt(n) = 0.2400/sqrt(25) = 0.0480
    自由度 = df1 = 25-1 = 24

    meansdiff = xbar - mu0 = 1.0900 - 1.0000 = 0.0900
    检验统计量 = t1 = meansdiff/SE = 0.0900/0.0480 = 1.8750
    P-values=2*(1-t.cdf(np.abs(t1),df=df1))，双侧和单侧 =
     0.07301263858883189 0.036506319294415945

    科恩 D = meansdiff/s = 0.0900/0.2400 = 0.3750

    置信区间 (CI) 方法
    临界 t 值 = tstar = t.ppf(1-alpha/2,df=df1)
    误差范围 = tstar*SE
    CI = xbar +- MarginErr
       置信水平   tstar     SE 误差范围 xbar          CI 下限      CI 上限
    0       0.90 1.7109 0.048       0.0821 1.09      1.0079   1.1721
    1       0.95 2.0639 0.048       0.0991 1.09      0.9909   1.1891
    2       0.99 2.7969 0.048       0.1343 1.09      0.9557   1.2243
```

![一条正态分布曲线，其峰值中心大约在 0 处。x 轴范围从-4 到 4。曲线下有两个不同的区域被着色：左侧区域被涂成红色，跨度大约从-3 到-1；右侧区域被涂成蓝色，跨度大约从+1 到+3。](img/ufig7_16.jpg)

t 检验的假设成立——观测值独立，且数据的最小值/最大值在均值的 2.5 个标准差范围内，因此没有极端异常值。

因此，`$\frac{\overset{―}{x} - \mu_{0}}{SE}$`（**零分布**）的抽样分布是一个 t 分布，其中 `$SE = \frac{s}{\sqrt{n}}$` = `$\frac{0.24}{\sqrt{25}} = 0.048$`。

**p 值**是在我们的 t 零分布下（如图所示），观察到样本均值 `$\overset{―}{x}$` 或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{1.09 - 1}{0.048} = \frac{0.09}{0.048} = 1.875} \end{array}$$

备择假设是右侧单侧 `H1 : μ > 1`，因此只包含右尾，得到 p 值 = 0.0365063 < 0.05 = `α`，如上图所示。因此，有足够的证据拒绝初始假设 `H0: μ = 1`。因此，该公司瓶装水中砷的平均浓度显著高于 1。注意，如果在这种情况下使用双侧检验，p 值 = 0.0730126 > 0.05 = `α`，这将导致无法拒绝 `H0`。再次强调，遵循给定的假设方向非常重要。

对于单侧检验，置信水平调整为 1 − 2`α` = 1 − 2 ⋅ 0.05 = 0.90。因此，我们有 90%的把握（10%的显著性误差）认为真实总体均值在 1.01 到 1.17 之间，这不包含声称的 `H0: μ = 1`。这证实了我们拒绝 `H0` 的结论。如果我们错误地使用了 95%置信区间（0.99 到 1.19），结论将会相反。

### 7.1.4 数据文件上的单样本均值检验

在本节中，我们将处理实际数据，而不仅仅是像前面示例中的数据摘要（均值、标准差等）。

在开始示例之前，我们注意到，尽管 t 检验对偏离正态性相当稳健，但在更极端的情况下，非参数**Wilcoxon**符号秩检验是一个必要的替代方法。它使用数据秩而不是实际值。秩对异常值和偏度具有抵抗力，这使其成为小样本、偏斜样本的更好选择。例如，它可以用于确定样本的中心位置（均值或中位数）是否等于规定值。通常，如果正态性假设成立，非参数程序在 `H0` 为假时拒绝它的功效低于相应的参数程序。当数据可用时，我们将同时使用 t 检验和 Wilcoxon 检验并比较结果。

## 示例

温室气体 `CO2` 排放是一个非常严重的环境问题。假设我们得知去年某个国家的 `CO2` 排放量为人均 3.26 公吨。下面的数据给出了今年 `CO2` 排放量的随机样本。在 1%的显著性水平下，是否有足够的证据表明今年的平均 `CO2` 排放水平更低？

问题要求排放量更低；因此备择假设是单侧的：

**H0** : `μ` = 3.26 (**假设为真**)。

**H1** : `μ` < 3.26

假设检验旨在确定样本均值 `$\overset{―}{x} = 3.092$` 是否显著低于声称的零假设 `H0`。

这次给出了实际数据，因此我们首先考虑下面代码中数据的直方图和箱线图，以及使用统计包 `stats.ttest_1samp()` 函数执行 t 检验。此外，使用 `scipy.stats` 的 `wilcoxon` 函数对数据运行 Wilcoxon 检验。注意它以差值 `mydata.x-3.26` 作为输入。在两种检验中，我们必须记住指定 `alternative = "less"` 来计算左侧检验；否则默认进行双侧检验。也使用了逐步代码。




# 单样本 t 检验与 Wilcoxon 符号秩检验

## 示例一：检验均值是否小于 3.26

```python
import pandas as pd; import numpy as np;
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

from scipy.stats import wilcoxon   # Built-in function approach
print('Python non-parametric Wilcoxon built in function')
print(wilcoxon(mydata.x-3.26, alternative='less'),'\n') # differences

OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=3.26,
 ConfidenceLevels=[0.90,0.95,0.98, 0.99])
```

```
Python Ttest 1sampResult built-in function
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
H1: mu not mu0   or one-sided test

xbar -+ 2.5*s bounds are 2.5341, 3.6516
Standard Error = SE = s/sqrt(n) = 0.2235/sqrt(14) = 0.0597
degree of freedom = df1 = 14-1 = 13

meansdiff = xbar - mu0 = 3.0929 - 3.2600 = -0.1671
test statistic = t1 = meansdiff/SE = -0.1671/0.0597 = -2.7984
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
 0.015076602018680774 0.007538301009340387

Cohen D = meansdiff/s = -0.1671/0.2235 = -0.7479

Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar +- MarginErr
   ConfLevel   tstar       SE MarginErr   xbar       CIL      CIR
0       0.90   1.7709 0.0597   0.1058   3.0929    2.9871   3.1986
1       0.95   2.1604 0.0597   0.1290   3.0929    2.9638   3.2219
2       0.98   2.6503 0.0597   0.1583   3.0929    2.9346   3.2512
3       0.99   3.0123 0.0597   0.1799   3.0929    2.9129   3.2728
```

![变量 x 的分布以直方图表示，x 的范围大约从 2.6 到 3.4，计数在 3.2 附近达到峰值 6。第二个是箱线图，描绘了 x 的中心趋势和离散程度，四分位距在 3.0 左右，须线略微延伸。第三个是以 0 为中心的正态分布曲线，左侧从大约-4 到-2 为红色区域，右侧从大约 2 到 4 为蓝色区域。](img/ufig7_17.jpg)

一如既往，我们假设这是一个简单随机样本，以确保独立性。上面的直方图和箱线图没有显示极端异常值，因此正态性假设没有被违反。因此，t 检验的假设成立。

因此，$\frac{\overset{―}{x} - \mu_{0}}{SE}$（**零分布**）的抽样分布是自由度为$SE = \frac{s}{\sqrt{n}}$ = $\frac{0.223}{\sqrt{14}} = 0.06$的 t 分布。

**p 值**是在我们的 t 零分布下，观察到样本均值$\overset{―}{x} = 3.093$或更极端值的概率，如图所示。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{3.093 - 3.26}{0.06} = - 2.798} \end{array}$$

备择假设是单侧向左*H*1 : *μ* < 3.26，因此只有左尾区域对 p 值有贡献，p 值 = 0.0075383 < 0.01 = *α*。因此，有足够的证据拒绝 H0: *μ* = 3.26。请注意，如果在这种情况下我们使用了双侧检验，p 值 = 0.0150766 > 0.01 = *α*，那么我们将无法拒绝 H0。还要注意，非参数 Wilcoxon 检验得出了相同的结论。

再次强调，对于单侧检验，我们必须使用 1 − 2*α* = 1 − 2 ⋅ 0.01 = 0.98 的置信水平。请注意，我们在上面的代码中将其添加到了置信水平列表中，因为它不是通常的水平。因此，我们有 98%的把握（2%的显著性误差）认为真实总体均值在 2.93 到 3.25 之间，这*不*包含声称的*H*0: *μ* = 3.26。这证实了我们拒绝 H0 的结论。如果我们错误地使用了 99%的置信区间（2.91, 3.27），则会得出相反的结论。

## 示例二：检验均值是否高于 65

**示例**

对 16 名小学生尝试了一种新的实验性阅读技巧。他们的阅读分数如下。是否有足够的证据表明平均分**高于**州要求的 65 分？在 10%的显著性水平下进行检验。

请注意，我们正在检查平均分是否**高于**州要求，因此备择假设是单侧的。同样，我们*不是*试图反驳这个说法，只是检查它是否更高，因此备择假设是大于 65。

**H0** : *μ* = 65（**假设为真**）

**H1** : *μ* > 65

假设检验旨在确定样本均值$\overset{―}{x} = 72.938$是否显著高于声称的零假设 H0。

实际数据再次给出，因此使用直方图和箱线图来检查极端偏度和/或异常值。再次注意，必须使用 alternative=“greater”以确保正确的单侧检验。

```python
import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns
mydata = pd.DataFrame({'x':
 [72,53,64,100,45,56,75,94,59,43,104,75,81,63,106,77]})

xbar1 = np.mean(mydata.x); # sample mean
s1 = np.std(mydata.x,ddof=1); # sample standard deviation
n1 = len(mydata.x); # sample size

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="x", ax=axs[0])
sns.boxplot(data=mydata,y="x", ax=axs[1])

from scipy import stats
print(stats.ttest_1samp(mydata.x, popmean=65, alternative='greater'),'\n')

from scipy.stats import wilcoxon   # Built-in function approach
print('Python non-parametric Wilcoxon built in function')
print(wilcoxon(mydata.x-65, alternative='greater'),'\n') # differences!

OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=65,ConfidenceLevels=[0.80,0.90,0.95,0.
 99])
```

```
TtestResult(statistic=1.5797600352187966, pvalue=0.06750718602179727, df=15)

Python non-parametric Wilcoxon built-in function
WilcoxonResult(statistic=93.5, pvalue=0.105712890625)

One Mean T test detailed computation
Sample mean xbar = 72.9375
Sample standard deviation = 20.0980
Sample size n = 16
Null hypothesis claimed mean mu0 = 65
Confidence Levels [0.8, 0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu not mu0   or one-sided test

xbar -+ 2.5*s bounds are 22.6925, 123.1825
Standard Error = SE = s/sqrt(n) = 20.0980/sqrt(16) = 5.0245
degree of freedom = df1 = 16-1 = 15

meansdiff = xbar - mu0 = 72.9375 - 65.0000 = 7.9375
test statistic = t1 = meansdiff/SE = 7.9375/5.0245 = 1.5798
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
 0.13501437204359457 0.06750718602179728

Cohen D = meansdiff/s = 7.9375/20.0980 = 0.3949

Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar +- MarginErr
   ConfLevel   tstar       SE MarginErr      xbar       CIL        CIR
0       0.80  1.3406   5.0245    6.7359   72.9375   66.2016    79.6734
1       0.90  1.7531   5.0245    8.8082   72.9375   64.1293    81.7457
2       0.95  2.1314   5.0245   10.7095   72.9375   62.2280    83.6470
3       0.99  2.9467   5.0245   14.8058   72.9375   58.1317    87.7433
```




![变量 x 以直方图形式呈现，x 范围从 40 到 100，计数在 60 和 100 附近达到峰值 4，在 80 附近出现低谷。第二个箱线图显示中位数为 70，四分位距在 60 到 80 之间，须线从 40 延伸到 100。第三个正态分布以 0 为中心，左侧从-4 到-2 为红色区域，右侧从 2 到 4 为蓝色区域。](img/ufig7_18.jpg)

一如既往，我们假设这是一个简单随机样本，这确保了独立性。上面的直方图和箱线图没有显示极端异常值，因此正态性假设没有被违反。因此，t 检验的假设成立（t 检验对轻微偏离正态性的情况具有稳健性）。

因此，根据中心极限定理，`$\frac{\overset{―}{x} - \mu_{0}}{SE}$`的抽样分布（**零分布**）是 t 分布，其中`$SE = \frac{s}{\sqrt{n}}$` = `$\frac{20.098}{\sqrt{16}} = 5.024$`。

**p 值**是在我们的 t 零分布下（如上图所示），观察到样本均值`$\overset{―}{x} = 72.938$`或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{72.938 - 65}{5.024} = 1.58} \end{array}$$

备择假设是单侧向右的*H*1 : *μ* > 65，因此只有右尾有贡献。该尾部下的面积即为 p 值 = 0.0675072 < 0.10 = *α*，所以我们得出结论，在 10%的显著性水平下，有足够的证据拒绝初始假设 H0: *μ* = 65。在更常用的 5%水平下，我们将无法拒绝 H0。此外，如果我们使用双侧检验，p 值 = 0.1350144 > 0.10 = *α*，我们也无法拒绝 H0。还需注意，非参数 Wilcoxon 检验得出了相反的结论——其 p 值略高于*α* = 0.10。这里应该遵循哪个结论？箱线图相当对称；因此 t 检验似乎是可靠的。正如我们之前提到的，非参数检验在拒绝原假设方面往往功效较低。

然而，对于单侧检验，我们必须使用 1 − 2*α* = 1 − 2 ⋅ 0.10 = 0.80 的置信水平，因为置信区间是双侧的。我们实际上必须在代码中添加这个水平。因此，我们有 80%的把握（20%的显著性误差）认为真实总体均值在 66.2 到 79.67 之间，这*不*包含声称的*H*0: *μ* = 65。这证实了我们拒绝 H0 的结论。如果我们错误地使用 90%置信区间（64.13 和 81.75），结论将会相反。

## 示例

再次考虑`HELPrct.csv`文件，并关注抑郁评分`cesd`。假设对于一般人群，平均分在 30 左右。调查这个药物滥用者样本的情况是否不同。使用 5%的显著性水平。

**H0** : *μ* = 30（**假设为真**）

**H1** : *μ* ≠ 30

假设检验旨在确定样本均值`$\overset{―}{x} = 32.848$`是否与声称的原假设 H0 有显著差异。

代码略有不同——必须加载`HELPrct.csv`数据文件，我们引用变量`cesd`。

```python
import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file

xbar1 = np.mean(mydata.cesd);    # sample mean
s1 = np.std(mydata.cesd,ddof=1); # sample standard deviation
n1 = len(mydata.cesd);   # sample size

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="cesd", ax=axs[0])
sns.boxplot(data=mydata,y="cesd", ax=axs[1])

from scipy import stats
print('Python Ttest_1sampResult built in function')
print(stats.ttest_1samp(mydata.cesd, popmean=30),'\n')

from scipy.stats import wilcoxon   # Built-in function approach
print('Python non-parametric Wilcoxon built-in function')
print(wilcoxon(mydata.cesd-30),'\n') # note differences!

OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=30,ConfidenceLevels=[0.90,0.95,0.99])
```

```
 Python Ttest 1sampResult built-in function
    TtestResult(statistic=4.843156493027925, pvalue=1.7582140620493572e-06, df=452)

    Python non-parametric Wilcoxon built-in function
    WilcoxonResult(statistic=35171.5, pvalue=8.075719421734236e-07)

    One Mean T test detailed computation
    Sample mean xbar = 32.8477
    Sample standard deviation = 12.5145
    Sample size n = 453
    Null hypothesis claimed mean mu0 = 30
    Confidence Levels [0.9, 0.95, 0.99]

    H0: mu = mu0
    H1: mu not mu0   or one-sided test

    xbar -+ 2.5*s bounds are 1.5615, 64.1338
    Standard Error = SE = s/sqrt(n) = 12.5145/sqrt(453) = 0.5880
    degree of freedom = df1 = 453-1 = 452

    meansdiff = xbar - mu0 = 32.8477 - 30.0000 = 2.8477
    test statistic = t1 = meansdiff/SE = 2.8477/0.5880 = 4.8432
    P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
     1.758214062119734e-06 8.79107031059867e-07

    Cohen D = meansdiff/s = 2.8477/12.5145 = 0.2276

    Confidence Interval (CI) approach
    Critical t = tstar = t.ppf(1-alpha/2,df=df1)
    Margin of error = tstar*SE
    CI = xbar +- MarginErr
       ConfLevel   tstar      SE    MarginErr      xbar       CIL       CIR
    0           0.90   1.6482  0.588       0.9691   32.8477   31.8786   33.8168
    1           0.95   1.9652  0.588       1.1555   32.8477   31.6922   34.0032
    2           0.99   2.5867  0.588       1.5210   32.8477   31.3267   34.3686
```

![变量 c e s d 以直方图形式呈现，值范围从 0 到 60，计数在值 40 附近达到峰值约 70。第二个图是 c e s d 的箱线图，显示中位数在 40 左右，四分位距在 30 到 50 之间，须线从大约 10 延伸到 60。第三个图显示一个以 0 为中心的正态分布，没有任何高亮区域。](img/ufig7_19.jpg)

我们可以假设这些患者是所有此类患者的简单随机样本，因此他们是独立的。上面的直方图和箱线图几乎是完美的钟形（正态分布）。因此，在这种情况下，t 检验的假设成立得很好（t 检验对这种偏离具有稳健性）。

因此，根据中心极限定理，`$t = \frac{\overset{―}{x} - \mu_{0}}{SE}$`的抽样分布（**零分布**）是 t 分布，其中`$SE = \frac{s}{\sqrt{n}}$` = `$\frac{12.514}{\sqrt{453}} = 0.588$`。

**p 值**是在我们的 t 零分布下（如上图所示），观察到样本均值`$\overset{―}{x} = 32.848$`或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{32.848 - 30}{0.588} = 4.843} \end{array}$$

我们回到双侧 H1，因此必须考虑左右两个尾部。t 分布中的这些尾部在上图中显示，但它们太小，肉眼无法看到。尾部下的面积之和为 p 值 = 1.758 ⋅ 10^(−6) < 0.05 = *α*，所以我们得出结论，有足够的证据拒绝初始假设 H0。因此，这些药物滥用者的总体平均抑郁评分不是 30。还需注意，非参数 Wilcoxon 检验得出了相同的结论。

使用置信区间方法，我们有 95%的把握（对于 5%的显著性误差率）认为真实总体均值在 31.69 到 34 之间，这*不*包含声称的*H*0: *μ* = 30。这证实了我们拒绝 H0 的结论。

## 示例

再次考虑`HELPrct.csv`文件，并关注心理健康评分`mcs`。根据之前对药物滥用者的研究，平均`mcs`评分在 32 左右。调查这个药物滥用者样本的情况是否不同。在 5%的水平上进行假设检验。

**H0** : *μ* = 32（**假设为真**）

**H1** : *μ* ≠ 32



假设检验旨在确定样本均值 $\overset{―}{x} = 31.677$ 是否与声称的原假设 `H0` 存在显著差异。

```python
import pandas as pd; import numpy as np;
import matplotlib.pyplot as plt; import seaborn as sns

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file

xbar1 = np.mean(mydata.mcs);   # sample mean
s1 = np.std(mydata.mcs,ddof=1); # sample standard deviation
n1 = len(mydata.mcs);   # sample size

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata,x="mcs", ax=axs[0])
sns.boxplot(data=mydata,y="mcs", ax=axs[1])

from scipy import stats
print('Python Ttest_1sampResult built in function')
print(stats.ttest_1samp(mydata.mcs, popmean=32),'\n')

from scipy.stats import wilcoxon   # Built-in function approach
print('Python non-parametric Wilcoxon built-in function')
print(wilcoxon(mydata.mcs-32),'\n') # note differences!

OneMeanTtest(xbar=xbar1,s=s1,n=n1,mu0=32,ConfidenceLevels=[0.90,0.95,0.99])
```

```
Python Ttest 1sampResult built in function
    TtestResult(statistic=-0.5359710658721357, pvalue=0.5922421917489025, df=452)

Python non-parametric Wilcoxon built-in function
    WilcoxonResult(statistic=47638.0, pvalue=0.17542737066915193)

One Mean T test detailed computation
Sample mean xbar = 31.6767
Sample standard deviation = 12.8393
Sample size n = 453
Null hypothesis claimed mean mu0 = 32
Confidence Levels [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu not mu0   or one-sided test

xbar -+ 2.5*s bounds are -0.4217, 63.7750
Standard Error = SE = s/sqrt(n) = 12.8393/sqrt(453) = 0.6032
degree of freedom = df1 = 453-1 = 452

meansdiff = xbar - mu0 = 31.6767 - 32.0000 = -0.3233
test statistic = t1 = meansdiff/SE = -0.3233/0.6032 = -0.5360
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
    0.5922421917489022 0.2961210958744511

Cohen D = meansdiff/s = -0.3233/12.8393 = -0.0252

Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar +- MarginErr
    ConfLevel   tstar        SE MarginErr     xbar       CIL       CIR
0      0.90   1.6482   0.6032   0.9943   31.6767   30.6824   32.6710
1      0.95   1.9652   0.6032   1.1855   31.6767   30.4912   32.8622
2      0.99   2.5867   0.6032   1.5604   31.6767   30.1162   33.2371
```

![变量 mcs 的直方图显示数值范围从 10 到 70，在 70 附近达到峰值，约为 30。箱线图显示中位数接近 30，四分位距为 20 到 40，须线从 10 延伸到 60。正态分布图在水平轴上突出了从-2 到-1 的红色区域和从 1 到 2 的蓝色区域。](img/ufig7_20.jpg)

与前面的问题相同，t 检验的假设成立。尽管`mcs`分数的分布略微右偏，但样本量如此之大，根据中心极限定理，样本均值的分布无论如何都是正态的。

因此，$\frac{\overset{―}{x} - \mu_{0}}{SE}$ 的抽样分布（**原假设分布**）是一个 t 分布，其中 $SE = \frac{s}{\sqrt{n}}$ = $\frac{12.839}{\sqrt{453}} = 0.603$。

**p 值**是在上述图中右侧所示的 t 分布下，观察到样本均值 $\overset{―}{x} = 31.677$ 或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{31.677 - 32}{0.603} = - 0.536} \end{array}$$

备择假设 `H1` 是双侧的，因此需要同时考虑左右尾部。尾部下的面积之和为 p 值 = 0.5922422 > 0.05 = *α*，所以我们得出结论，*没有*足够的证据拒绝初始假设 `H0`。因此，这个样本没有理由怀疑这些药物滥用者的总体平均 `mcs` 心理分数是 32。另请注意，非参数 Wilcoxon 检验也得出了相同的结论。

此外，我们有 95%的把握（5%的显著性误差）认为真实总体均值在 30.49 到 32.86 之间，该区间包含了声称的 *H*0: *μ* = 32。这证实了我们*不*拒绝 `H0` 的结论。

### 7.1.5 估计均值时选择样本量

类似于比例问题，我们来研究样本量 *n* 应该多大才能达到所需的精度（给定误差范围 *e*）。首先，让我们求解误差范围公式中的 *n*：

$$\begin{array}{l} {\overset{―}{x} \pm t^{\ast} \cdot SE\ \ \ \ \ \ \ \ \ Margin\ of\ error = e = t^{\ast} \cdot SE = t^{\ast} \cdot \frac{s}{\sqrt{n}}\Rightarrow} \end{array}$$

$$\begin{array}{l} {\sqrt{n} = t^{\ast} \cdot \frac{s}{e}\;\Longrightarrow\; n = \left( \frac{t^{\ast}s}{e} \right)^{2}} \end{array}$$

然而，与比例计算不同，这里有一个额外的复杂性。临界值 *t*^* 需要知道自由度 *df* = *n* − 1，而 *n* 正在被计算。在实践中，*t*^* 被标准正态分布的 *z*^* 替代。严格来说，这种替换仅在 *n* >= 30 时有效，此时 t 分布与标准正态分布几乎无法区分。

因此，我们得到一个估计值：

$$\begin{array}{l} {n = \left( \frac{z^{\ast}s}{e} \right)^{2}} \end{array}$$(7.4)

**示例**

估计美国成年人口的平均身高需要多大的样本量？假设我们希望有 95%的把握认为样本均值在总体均值的 0.2 英寸以内，标准差为 3 英寸。

```python
from scipy.stats import norm
e = 0.2; s= 3; alpha = 0.05;
zstar = norm.ppf(1-alpha/2);
print('e = {:.4f}, alpha = {:.2f}, zstar = = {:.4f}'.format(e,alpha,zstar))
n = (zstar*s/e)**2;
print('The number of people needed for the study = n = {:.2f}'.format(n))
```

```
e = 0.2000, alpha = 0.05, zstar = = 1.9600
    The number of people needed for the study = n = 864.33
```

与往常一样，估计值需要向上取整，因此你需要 865 名受试者才能达到所需的精度。

估计值对 *z*^* 和 *e* 的依赖性与比例检验中的样本量相同 - $n = \frac{(z^{\ast})^{2}p(1 - p)}{e^{2}}$。首先，它与 (*z*^*)² 成正比，因此当置信水平从 0.90 → 0.95 → 0.99 增加时，*z*^* 增加，导致 *n* 增加。相反，当误差范围 *e* 增加（精度降低）时，*n* 减少。让我们通过修改上面的示例来计算几个置信水平和几个误差范围下的 n 来说明这一点。

```python
from scipy.stats import norm; import numpy as np;
e = 0.2; s= 3;
ConfLevel = np.array([0.90,0.95,0.99]); # confidence levels
alpha = 1-ConfLevel;     # corresponding error levels
zstar = norm.ppf(1-alpha/2);
# print('e, alpha, zstar = ', e, alpha, zstar)
n = (zstar*s/e)**2;
df = pd.DataFrame({'ConfLevel':ConfLevel,'alpha':alpha,'zstar':zstar,'n':n});
pd.set_option("display.precision", 4); print(df,'\n')
```

```
ConfLevel   alpha    zstar           n
0        0.90    0.10   1.6449    608.7473
1        0.95    0.05   1.9600    864.3282
2        0.99    0.01   2.5758   1492.8517
```

```python
from scipy.stats import norm; import numpy as np;
e = np.array([0.1,0.2,0.3]);   s= 3;
ConfLevel = 0.95; # confidence levels
alpha = 1-ConfLevel;     # corresponding error levels
zstar = norm.ppf(1-alpha/2);
# print('e, alpha, zstar = ', e, alpha, zstar)
n = (zstar*s/e)**2;
df = pd.DataFrame({'ConfLevel':ConfLevel,'zstar':zstar,'e':e,'n':n});
pd.set_option("display.precision", 4); print(df,'\n')
```



```
置信水平   z 星值     e           n
    0        0.95    1.96   0.1   3457.3129
    1        0.95    1.96   0.2    864.3282
    2        0.95    1.96   0.3    384.1459
```

### 7.1.6 效应量与统计功效

尽管假设检验方法被广泛使用，但它存在一些严重的问题。其中一个问题是，人们过于关注获得低于 0.05 的 p 值，而忽略了总体中效应的强度。p 值与样本量直接相关。随着样本量的增加，标准误 $SE = \frac{s}{\sqrt{n}}$ 减小，而 $t = \frac{\overset{―}{x} - \mu_{0}}{SE}$ 增大，因此 p 值（*t*值以外的面积）减小。因此，对于大样本，更有可能拒绝原假设。因此，我们不仅应该关注 p 值，还应该关注我们所研究效应的实际强度——**效应量**。更准确地说，它是观测值与声称值之间，或两个或多个组之间的标准化差异。

对于前面章节研究的单样本均值检验，科恩将效应量定义为：

$$\begin{array}{l} {d = \frac{\overset{―}{x} - \mu_{0}}{s}} \end{array}$$

这本质上是基于原始标准差 *s*（而非标准误 $SE = \frac{s}{\sqrt{n}}$）计算的 $\overset{―}{x}$ 的 *t* 或 *z* 值。他还引入了关于小、中、大效应的指导标准：小效应（*d* = 0.2），中等效应（*d* = 0.5），大效应（*d* = 0.8）。

另一个批评是，人们过于关注犯第一类错误（当原假设实际为真时拒绝它）的概率，而对第二类错误（当原假设实际为假时不拒绝它）关注不足。理想情况下，我们需要一种足够敏感的方法来检测总体中的真实效应，这由**统计功效（当原假设实际为假时拒绝它的概率——第二类错误的补数）**来衡量。合理的功效水平是 0.80-0.90，这意味着如果效应存在于总体中，有 80%-90%的概率能发现它。功效受多种因素影响：

1.  样本量——更大的样本量会提高功效。
2.  效应量——更大的效应会提高功效（大效应更容易检测）。
3.  显著性错误标准 *α*（第一类错误概率）通常设定为 0.05。将 *α* 降低到 0.01，比如说，会使在原假设为真时更难拒绝它，但在原假设为假时也更难拒绝，从而功效降低。将 *α* 提高到 0.10，比如说，会使在原假设为真时更容易拒绝它，但在原假设为假时也更容易拒绝，从而功效提高。
4.  你是使用单尾还是双尾假设，单尾统计检验往往比双尾检验更具功效。

如果我们未能拒绝原假设，可以认为总体中没有可检测的效应。然而，如果研究的功效不足（例如，样本量小），那么我们不知道原假设是被正确接受，还是犯了第二类错误。

下面的代码展示了，给定样本量 *n*、第一类错误概率 *α*、效应量 *d* 和功效 *power* 中的任意三个，可以使用 `TTestPower().solve_power()` 函数求出第四个。

```python
from statsmodels.stats.power import TTestPower
n1 = 40;   print('Given sample size = n1 = ', n1)
d1 = 0.5;   print('Given Cohen d effect size = difference/s = ', d1)
alpha1 = 0.05; print('Significance level = alpha = ', alpha1)
power1 = TTestPower().solve_power(nobs=n1, effect_size = d1, \
                               power = None, alpha = alpha1)
print('For the values above, power = {:.4f}\n'.format(power1))

power1 = 0.90;   print('Given power = ', power1)
d1 = 0.5;   print('Given Cohen d effect size = difference/s = ', d1)
alpha1 = 0.05; print('Significance level = alpha = ', alpha1)
n1 = TTestPower().solve_power(nobs=None, effect_size = d1, \
                           power = power1, alpha = alpha1)
print('Needed sample size = n1 = {:.4f}\n'.format(n1))

power1 = 0.90;   print('Given power = ', power1)
n1 = 40;   print('Given sample size = n1 = ', n1)
alpha1 = 0.05; print('Significance level = alpha = ', alpha1)
d1 = TTestPower().solve_power(nobs=n1, effect_size = None, \
                           power = power1, alpha = alpha1)
print('The detectable effect size = d1 = {:.4f}\n'.format(d1))

power1 = 0.90;   print('Given power = ', power1)
n1 = 40;   print('Given sample size = n1 = ', n1)
d1 = 0.5;   print('Given Cohen d effect size = difference/s = ', d1)
alpha1 = TTestPower().solve_power(nobs=n1, effect_size = d1, \
                               power = power1, alpha = None)
print('Probability of Type 1 error = alpha1 = {:.4f}\n'.format(alpha1))
```

```
Given sample size = n1 = 40
    Given Cohen d effect size = difference/s =   0.5
    Significance level = alpha = 0.05
    For the values above, power = 0.8694

    Given power = 0.9
    Given Cohen d effect size = difference/s =   0.5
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
```

绘制功效曲线更能说明问题，这些曲线展示了效应量和样本量的变化如何影响统计检验的功效。下图显示了检验的功效如何随着效应量的增大而增加（更大的效应量更容易检测）。对于更大的样本量，功效的增加也更为陡峭。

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

![四个样本量（N 等于 10、20、30 和 40）的累积分布曲线。曲线显示随着 N 的增加，陡峭度逐渐增加，其中 N 等于 40 的曲线最陡峭且最靠前。水平轴可能代表所考虑的变量，而垂直轴代表累积概率。](img/ufig7_21.jpg)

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

![效应量为 0.20、0.50、0.80 和 1.30 的累积分布曲线。陡峭度随着效应量的增大而增加，其中 e s 等于 1.30 的曲线上升最快，e s 等于 0.20 的曲线上升最慢。水平轴可能代表一个变量，而垂直轴表示累积比例。](img/ufig7_22.jpg)

## 7.2 配对数据样本的均值检验



# 配对样本与独立样本

两个样本是**配对（依赖）**的，如果一个样本中的每个值都与另一个样本中的一个对应值配对。配对样本的典型例子是同一受试者在饮食和运动治疗前后的两次体重测量。另一个配对样本的例子是比较校园书店和网上购买大学教科书的价格。在某些情况下，同一项研究可以同时以配对和非配对的方式进行。例如，考虑一项关于酒精对人们反应时间影响的研究。对于*配对*方法，我们可以让同一个受试者在饮酒前后进行反应时间测试。另一方面，我们可以将所有受试者随机分配到两个*独立*的组。一组饮用真正的酒精饮料，另一组饮用味道相似的无酒精饮料。原则上，如果你有选择，配对设计要好得多，因为测试是在同一个人前后进行的，这消除了由于两组之间无意偏差造成的混杂效应。显然，在许多情况下，配对设计是不可能的，例如比较两个不同社会经济群体的考试成绩。我们将在下一节中考虑独立样本检验。

关键观察是，由于数据是配对的，我们可以构造**差值**。因此，我们只得到**一组差值**，我们又回到了上一节推导的单样本 t 检验，使用完全相同的代码！

$$\begin{array}{l} {H0:\mu_{d} = 0} \end{array}$$

$$\begin{array}{l} {H1:\mu_{d} \neq 0\ \ \ or\ \ < \ >} \end{array}$$

$$\begin{array}{l} {SE = \frac{s_{d}}{\sqrt{n}}\ \ \ \ \ \ \ \ \ \ \ df = n - 1\ \ \ \ \ \ \ \ \ \ \ \ t_{df} = \frac{\overset{―}{d} - 0}{SE}} \end{array}$$

其中$\overset{―}{d}$是样本差值的均值，*n*是配对数，*s[d]*是它们的标准差。

## 示例

在一项测试新锻炼系统有效性的研究中，随机选择了 16 名受试者进行观察。体重变化（前-后）的均值为 2.7 磅，标准差为 5.5 磅。该差值的最小值为-3.9，最大值为 9.1。在 5%的显著性水平上是否存在差异？

## 解决方案

这是一个经典的配对前后数据例子。事实上，我们已经得到了以*差值*形式给出的摘要。与用于单样本均值检验的代码相比，唯一的改变是将原假设 H0 设置为真实总体均值差为 0，意味着没有差异。

**H0** : *μ*[*d*] = 0（**假设为真**）

**H1** : *μ*[*d*] ≠ 0

假设检验旨在确定样本均值 2.7 是否与声称的原假设 0 有显著差异，即锻炼课程前后是否存在显著差异。

```
 [ ]: OneMeanTtest(xbar=2.7,s=5.5,n=16,mu0=0,ConfidenceLevels=[0.90,0.95,0.99])
```

```
 One Mean T test detailed computation
    Sample mean xbar = 2.7000
    Sample standard deviation = 5.5000
    Sample size n = 16
    Null hypothesis claimed mean mu0 = 0
    Confidence Levels [0.9, 0.95, 0.99]

    H0: mu = mu0
    H1: mu not mu0   or one-sided test

    xbar -+ 2.5*s bounds are -11.0500, 16.4500
    Standard Error = SE = s/sqrt(n) = 5.5000/sqrt(16) = 1.3750
    degree of freedom = df1 = 16-1 = 15

    meansdiff = xbar - mu0 = 2.7000 - 0.0000 = 2.7000
    test statistic = t1 = meansdiff/SE = 2.7000/1.3750 = 1.9636
    P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
     0.06838512873304659 0.03419256436652329

    Cohen D = meansdiff/s = 2.7000/5.5000 = 0.4909

    Confidence Interval (CI) approach
    Critical t = tstar = t.ppf(1-alpha/2,df=df1)
    Margin of error = tstar*SE
    CI = xbar +- MarginErr
       ConfLevel   tstar     SE MarginErr xbar       CIL      CIR
    0       0.90 1.7531 1.375       2.4104   2.7 0.2896    5.1104
    1       0.95 2.1314 1.375       2.9307   2.7 -0.2307   5.6307
    2       0.99 2.9467 1.375       4.0517   2.7 -1.3517   6.7517
```

![正态分布曲线突出了双尾区域，左尾在-3 和-2 之间用红色阴影表示，右尾在 2 和 3 之间用蓝色阴影表示。曲线的中心区域代表分布的大部分，强调了尾部的极端值。水平轴从-4 到 4，垂直轴在均值处达到峰值约 0.4。](img/ufig7_23.jpg)

t 检验的假设同样适用于差值。简单的随机患者样本确保了独立性。差值数据的最小值/最大值在均值的 2.5 个标准差范围内，因此没有极端异常值。

因此，$\frac{\overset{―}{x} - \mu_{0}}{SE}$（**零分布**）的抽样分布是一个 t 分布，其中$SE = \frac{s}{\sqrt{n}} = \frac{5.5}{\sqrt{16}} = 1.375$。

**p 值**是在 t 零分布下观察到样本差值均值$\overset{―}{x} = 2.7$或更极端值的概率，如上图所示。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{2.7 - 0}{1.375} = 1.964} \end{array}$$

备择假设是双侧*H*1 : *μ* ≠ 0，因此必须考虑两个尾部。尾部下的面积总和为 p 值 = 0.0684 > 0.05 = *α*，因此我们得出结论，没有足够的证据拒绝初始假设 H0: *μ* = 0。因此，该锻炼系统似乎无效。

使用置信区间方法，我们有 95%的置信度（5%的显著性误差），真实总体均值差在-0.231 和 5.631 之间，这包含了声称的*H*0: *μ* = 0。这证实了我们*不*拒绝 H0 的结论。

## 示例

考虑来自 openintro 库的数据集 textbooks。它包含了 UCLA 书店和亚马逊上 73 本教科书的价格。在 1%的显著性水平上测试是否存在差异。

这是另一个经典的配对数据例子——每本书在两个不同的卖家处有不同的价格。这一次，我们有了实际的数据集，因此我们可以探索下图中差值的箱线图和直方图。在应用我的逐步函数之前，必须计算差值的均值、标准差和样本量。

**H0** : *μ* = 0（**假设为真**）

**H1** : *μ* ≠ 0

假设检验旨在确定样本均值$\overset{―}{x} = 12.762$是否与声称的原假设 0 有显著差异，即同一本教科书在 UCLA 书店和亚马逊上的价格是否存在显著差异。

```
 [ ]: import pandas as pd; import numpy as np;
     import matplotlib.pyplot as plt; import seaborn as sns

     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/
      ↪UCLAtextbooks.csv"

     mydata = pd.read_csv(url)   # save as mydata file
     mydata
```

```
 [ ]:        dept abbr course             isbn ucla new amaz new more    diff
       0       Am Ind   C170   978-0803272620    27.67     27.95    Y   -0.28
       1       Anthro      9   978-0030119194    40.59     31.14    Y    9.45
       2       Anthro   135T   978-0300080643    31.68     32.00    Y   -0.32
       3       Anthro 191HB    978-0226206813    16.00     11.52    Y    4.48
       4      Art His M102K    978-0892365999    18.95     14.21    Y    4.74
       ..         ...    ...              ...       ...      ... ...      ...
       68     Wld Art   C180   978-1412923484    48.46     39.34    N    9.12
       69     Wld Art C409A    978-0195390827    39.55     26.37    N   13.18
       70     Wld Art    495   978-0820474151    29.65     24.19    Y    5.46
       71     Wom Std   M144   978-1570755637    23.76     18.72    Y    5.04
       72     Wom Std    285   978-0822341147    27.70     18.22    Y    9.48

       [73 rows x 7 columns]
```




# 统计分析示例

## 书籍价格差异分析

```python
mydata['difference'] = mydata['ucla_new'] - mydata['amaz_new']

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata, x="difference", ax=axs[0])
sns.boxplot(data=mydata[["ucla_new", "amaz_new"]], ax=axs[1])

from scipy import stats  # Built-in function approach
print('Python Ttest_1sampResult built in function')
print(stats.ttest_rel(mydata.ucla_new, mydata.amaz_new), '\n')

from scipy.stats import wilcoxon  # Built-in function approach
print('Python non-parametric Wilcoxon built in function')
print(wilcoxon(mydata.ucla_new, mydata.amaz_new), '\n')

# My function detailed computations
xbar1 = np.mean(mydata.difference)
s1 = np.std(mydata.difference, ddof=1)
n1 = len(mydata.difference)
OneMeanTtest(xbar=xbar1, s=s1, n=n1, mu0=0, ConfidenceLevels=[0.90, 0.95, 0.99])
```

```
Python Ttest 1sampResult built in function
TtestResult(statistic=7.648771112479753, pvalue=6.927581126065491e-11, df=72)

Python non-parametric Wilcoxon built in function
WilcoxonResult(statistic=99.0, pvalue=9.216616365779943e-12)

One Mean T test detailed computation
Sample mean xbar = 12.7616
Sample standard deviation = 14.2553
Sample size n = 73
Null hypothesis claimed mean mu0 = 0
Confidence Levels [0.9, 0.95, 0.99]

H0: mu = mu0
H1: mu not mu0   or one-sided test

xbar -+ 2.5*s bounds are -22.8766, 48.3999
Standard Error = SE = s/sqrt(n) = 14.2553/sqrt(73) = 1.6685
degree of freedom = df1 = 73-1 = 72

meansdiff = xbar - mu0 = 12.7616 - 0.0000 = 12.7616
test statistic = t1 = meansdiff/SE = 12.7616/1.6685 = 7.6488
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
6.927569629056052e-11 3.463784814528026e-11

Cohen D = meansdiff/s = 12.7616/14.2553 = 0.8952

Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar +- MarginErr
   ConfLevel   tstar    SE MarginErr    xbar       CIL       CIR
0       0.90 1.6663 1.6685    2.7801 12.7616    9.9815   15.5418
1       0.95 1.9935 1.6685    3.3260 12.7616    9.4356   16.0877
2       0.99 2.6459 1.6685    4.4145 12.7616    8.3472   17.1761
```

![变量差异的直方图显示计数峰值在 20 附近，数值范围从 0 到 60。中间的箱线图比较了 ucla_new 和 amaz_new，其中 ucla_new 显示出更高的中位数和四分位距。右侧面板显示了一条以 0 为中心的正态分布曲线，尾部延伸在-4 到 4 之间，峰值接近 0.4。](img/ufig7_24.jpg)

与往常一样，我们假设这是一个简单随机样本，这确保了独立性。上面的直方图和箱线图显示数据向右偏斜，但样本量 `n` = 73 > 30，因此中心极限定理保证了抽样分布的正态性，并且 t 检验对偏离正态性的情况具有稳健性。我们还运行了非参数 Wilcoxon 检验进行比较——它得出了相同的结论。

因此，$\frac{\overset{―}{x} - \mu_{0}}{SE}$ 的抽样零分布近似为 t 分布（尽管对于如此大的样本，也可以使用标准正态分布），其中 $SE = \frac{s}{\sqrt{n}}$ = $\frac{14.255}{\sqrt{73}} = 1.668$。

**p 值**是在我们的 t 零分布下（如上图所示），观察到样本均值 $\overset{―}{x}$ 或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{12.762 - 0}{1.668} = 7.649} \end{array}$$

备择假设是双侧的 *H*1 : *μ* ≠ 0，因此必须考虑两个尾部。尾部面积之和为 p 值 = 6.93 ⋅ 10^(−11) < 0.01 = *α*，所以我们得出结论，有足够的证据拒绝初始假设 H0: *μ* = 0。因此，书籍价格存在差异。

使用置信区间方法，我们有 99%的把握（1%的显著性误差）认为差异的真实总体均值在 8.35 到 17.18 之间，这*不*包含声称的 *H*0: *μ* = 0。这证实了我们拒绝 H0 的结论。

## 按摩治疗效果分析

**示例**

为了确定按摩是否对治疗肌肉疼痛有效，进行了一项试点研究，由一位认证治疗师治疗随机选择的患者。疼痛水平在治疗前后立即测量。数据在下面的代码中给出。数据显示治疗是否减轻了疼痛？在 5%的显著性水平下进行检验。

首先，在下图中探索了差异（治疗前 - 治疗后）的箱线图和直方图。因为它询问的是*疼痛减轻*，这意味着“治疗前”的平均疼痛评分大于“治疗后”；因此这是一个**单侧检验**：

**H0** : *μ*[*d*] = 0 (**假设为真**)

**H1** : *μ*[*d*] > 0 (**注意这是一个单侧检验**)

假设检验确定样本均值 $\overset{―}{x} = 1.65$ 是否显著*大于*声称的零假设 H0: *μ*[*d*] = 0，这意味着从治疗前到治疗后疼痛显著减轻。注意在内置检验中必须使用 alternative = “greater”。

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

mydata = pd.DataFrame({'before': [2, 3, 8, 2, 3, 3, 2, 6, 2, 5, 5, 3, 3, 3,
                                  7, 5, 1, 3, 9, 1],
                       'after': [0, 2, 6, 0, 0, 3, 3, 4, 1, 5, 2, 3, 0, 3,
                                 3, 0, 2, 1, 4, 1]})

mydata['difference'] = mydata['before'] - mydata['after']

fig, axs = plt.subplots(1, 3, figsize=(10, 3))
sns.histplot(data=mydata, x="difference", ax=axs[0])
sns.boxplot(data=mydata[["before", "after"]], ax=axs[1])

from scipy import stats  # Built-in function approach
print('Python Ttest_1sampResult built in function')
print(stats.ttest_rel(mydata.before, mydata.after,
                      alternative='greater'), '\n')

from scipy.stats import wilcoxon  # Built-in function approach
print('Python non-parametric Wilcoxon built in function')
print(wilcoxon(mydata.before, mydata.after, alternative='greater'), '\n')

# My function detailed computations
xbar1 = np.mean(mydata.difference)
s1 = np.std(mydata.difference, ddof=1)
n1 = len(mydata.difference)
OneMeanTtest(xbar=xbar1, s=s1, n=n1, mu0=0, ConfidenceLevels=[0.90, 0.95, 0.99])
```

```
Python Ttest 1sampResult built in function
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
H1: mu not mu0   or one-sided test

xbar -+ 2.5*s bounds are -2.8860, 6.1860
Standard Error = SE = s/sqrt(n) = 1.8144/sqrt(20) = 0.4057
degree of freedom = df1 = 20-1 = 19

meansdiff = xbar - mu0 = 1.6500 - 0.0000 = 1.6500
test statistic = t1 = meansdiff/SE = 1.6500/0.4057 = 4.0669
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
0.000657641197246539 0.0003288205986232695

Cohen D = meansdiff/s = 1.6500/1.8144 = 0.9094
```

```
Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar +- MarginErr
   ConfLevel  tstar     SE    MarginErr xbar      CIL      CIR
0       0.90 1.7291 0.4057       0.7015 1.65   0.9485   2.3515
1       0.95 2.0930 0.4057       0.8492 1.65   0.8008   2.4992
2       0.99 2.8609 0.4057       1.1607 1.65   0.4893   2.8107
```




![变量差异的直方图显示，计数在 2 和 4 附近达到峰值，接近 5。中间的箱线图比较了前后数据，显示前测的中位数更高，四分位距更宽。右侧的正态分布曲线以 0 为中心，尾部延伸在-4 到 4 之间，峰值接近 0.4。](img/ufig7_25.jpg)

简单随机抽样确保了独立性。上面的直方图和箱线图没有显示极端异常值，因此正态性假设没有被违反。因此，t 检验的假设成立。

因此，$\frac{\overset{―}{x} - \mu_{0}}{SE}$（**零分布**）的抽样分布是 t 分布，其中 $SE = \frac{s}{\sqrt{n}}$ = $\frac{1.814}{\sqrt{20}} = 0.406$。

**p 值**是在我们的 t 零分布（如上图所示）下，观察到样本均值 $\overset{―}{x}$ 或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{1.65 - 0}{0.406} = 4.067} \end{array}$$

备择假设是单侧向右的 *H*1 : *μ* > 0，因此我们只需考虑右侧尾部面积，得到 p 值 = 3.29 ⋅ 10^(−4) = 0.000329 < 0.05 = *α*。因此，有足够证据在 0.05 水平（或 0.01 水平）上拒绝初始假设 H0: *μ* = 0。因此，疼痛有显著减轻。

对于单侧检验，我们必须使用 1 − 2*α* = 1 − 2 ⋅ 0.05 = 0.90 置信水平，因为置信区间是双侧的。因此，我们有 90%的把握（10%的显著性错误率）认为真实总体均值在 0.95 到 2.35 之间，这不包含声称的 *H*0: *μ* = 0。这证实了我们拒绝 H0 的结论。

**示例**

对一小部分学生在使用辅导中心前后进行测试。检验他们的成绩是否在 1%水平上有所提高。

同样，我们有实际数据集；因此我们可以探索下图中差异的箱线图和直方图。还要注意，成绩提高的陈述意味着“前测”的平均分低于“后测”；因此这是一个*单侧向左检验*。

**H0** : *μ* = 0（**假设为真**）。

**H1** : *μ* < 0（**单侧检验**）。

假设检验旨在确定差异的均值 $\overset{―}{x} = - 2.167$ 是否显著*小于*声称的零假设 *μ*[0] = 0，即由于辅导，考试成绩是否有显著提高。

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

```
Python Ttest 1sampResult built-in function
TtestResult(statistic=-2.381415742703763, pvalue=0.03152714133931948, df=5)

Python non-parametric Wilcoxon built-in function
WilcoxonResult(statistic=2.0, pvalue=0.046875)

One Mean T test detailed computation
Sample mean xbar = -2.1667
Sample standard deviation = 2.2286
Sample size n = 6
Null hypothesis claimed mean mu0 = 0
Confidence Levels [0.9, 0.95, 0.98, 0.99]

H0: mu = mu0
H1: mu not mu0   or one-sided test

xbar -+ 2.5*s bounds are -7.7382, 3.4048
Standard Error = SE = s/sqrt(n) = 2.2286/sqrt(6) = 0.9098
degree of freedom = df1 = 6-1 = 5

meansdiff = xbar - mu0 = -2.1667 - 0.0000 = -2.1667
test statistic = t1 = meansdiff/SE = -2.1667/0.9098 = -2.3814
P-values=2*(1-t.cdf(np.abs(t1),df=df1)), 2-sided and 1-sided =
0.06305428267863888 0.03152714133931944

Cohen D = meansdiff/s = -2.1667/2.2286 = -0.9722

Confidence Interval (CI) approach
Critical t = tstar = t.ppf(1-alpha/2,df=df1)
Margin of error = tstar*SE
CI = xbar +- MarginErr
   ConfLevel  tstar     SE      MarginErr     xbar       CIL     CIR
0       0.90 2.0150 0.9098         1.8333   -2.1667   -4.0000 -0.3333
1       0.95 2.5706 0.9098         2.3388   -2.1667   -4.5054 0.1721
2       0.98 3.3649 0.9098         3.0615   -2.1667   -5.2282 0.8948
3       0.99 4.0321 0.9098         3.6685   -2.1667   -5.8352 1.5019
```

![变量差异的直方图显示，计数在-4 附近达到峰值 3，在 2 附近降至接近 1。中间的箱线图比较了前后数据，显示四分位距相似，但后测的中位数略高。右侧图显示了一个以 0 为中心的正态分布，红色阴影区域从-4 到-2，蓝色区域从 2 到 4。](img/ufig7_26.jpg)

简单随机抽样确保了独立性。本题中的数据集非常小，我们无法真正从直方图和/或箱线图确认正态性；然而，考试成绩往往呈钟形分布，因此合理假设 t 检验的假设成立。

因此，$\frac{\overset{―}{x} - \mu_{0}}{SE}$（**零分布**）的抽样分布是 t 分布，其中 $SE = \frac{s}{\sqrt{n}}$ = $\frac{2.229}{\sqrt{6}} = 0.91$。

**p 值**是在我们的 t 零分布（如上图所示）下，观察到样本均值 $\overset{―}{x} = - 2.167$ 或更极端值的概率。

$$\begin{array}{l} {t = \frac{\overset{―}{x} - \mu_{0}}{SE} = \frac{- 2.167 - 0}{0.91} = - 2.381} \end{array}$$

备择假设是单侧向左的 *H*1 : *μ* < 0，因此我们只需考虑左侧尾部面积，得到 p 值 = 0.0315271 > 0.01 = *α*，因此*没有*足够证据拒绝初始假设 H0: *μ* = 0。因此，在这个严格水平上，由于辅导*没有*显著提高。如果使用通常的 *α* = 0.05，H0 本应被拒绝。因此，注意显著性水平 *α* 非常重要。

对于单侧检验，我们必须使用 1 − 2*α* = 1 − 2 ⋅ 0.01 = 0.98 置信水平，因为置信区间是双侧的（0.98 已添加到置信区间水平列表中）。因此，我们有 98%的把握（2%的显著性错误率）认为真实总体均值在-5.228 到 0.895 之间，这包含声称的 *H*0: *μ* = 0。这证实了我们不拒绝 H0 的结论。

如果使用 *α* = 0.05，1 − 2*α* = 1 − 2 ⋅ 0.05 = 0.90 置信区间（−4.000, −0.333）不包含 0，将导致拒绝 H0。

### 配对均值检验的功效

对于配对均值检验，**效应量**是配对组之间的标准化差异：

$$\begin{array}{l} {D = \frac{\overset{―}{d}}{s_{d}}} \end{array}$$

其中 $\overset{―}{d}$ 是配对差异的均值，*s[d]* 是它们的标准差。Cohen 的指南类似：小 *D* = 0.2，中 *D* = 0.5，大 *D* = 0.8。另外，*n* 现在是每个样本的观测数——即配对数。否则，计算和功效图与单样本检验相同。

## 7.3 两个独立样本的均值检验



最后，在这个较长的章节中，我们考虑两个**独立（非配对）**样本。它们的样本均值分别为 ${\overset{―}{x}}_{1}$ 和 ${\overset{―}{x}}_{2}$，样本标准差为 `s[1]` 和 `s[2]`，样本量为 `n[1]` 和 `n[2]`（样本量*不一定相等*）。

使用 t 分布来检验独立均值之差的条件如下：

1.  **独立性**：组间和组内均需独立。两个简单随机样本可以确保组内独立，且样本之间必须相互独立（非配对）。

2.  **正态性**：对每组数据分别检查异常值的经验法则。

假设检验：

1.  `H0 : μ[1] = μ[2] ⇔ μ[1] − μ[2] = 0`

2.  `H1 : μ[1] ≠ μ[2] ⇔ μ[1] − μ[2] ≠ 0`

均值之差的标准误计算方式取决于各组的方差：

1.  **合并方差** - 假设总体方差相等：`σ[1]² = σ[2]²`。如果有原始数据，可以使用 Levene 方差齐性检验来评估。如果没有，当较大样本标准差与较小样本标准差的比值小于 2 时（经验法则），则假设方差相等。

    $$
    合并方差 = s_{p}^{2} = \frac{(n_{1} - 1)s_{1}^{2} + (n_{2} - 1)s_{2}^{2}}{n_{1} + n_{2} - 2}
    $$

    $$
    标准误 = SE = \sqrt{s_{p}^{2}\left( \frac{1}{n_{1}} + \frac{1}{n_{2}} \right)}
    $$

    $$
    检验统计量 = t_{df} = \frac{点估计 - 零假设值}{SE} = \frac{({\overset{―}{x}}_{1} - {\overset{―}{x}}_{2}) - (\mu_{1} - \mu_{2})}{s_{p}\sqrt{\frac{1}{n_{1}} + \frac{1}{n_{2}}}}
    $$

    $$
    自由度 = df = n_{1} + n_{2} - 2
    $$

    $$
    误差范围 = e = t_{df}^{\ast}SE\ \ \ \ \ \ \ 置信区间 = ({\overset{―}{x}}_{1} - {\overset{―}{x}}_{2}) \pm e
    $$

2.  **非合并方差**

    如果无法假设总体方差相等，则没有精确解，但可以使用 Welch 近似法：

    $$
    标准误 = SE = \sqrt{\frac{s_{1}^{2}}{n_{1}} + \frac{s_{2}^{2}}{n_{2}}}
    $$

    $$
    检验统计量 = t_{df} = \frac{点估计 - 零假设值}{SE} = \frac{({\overset{―}{x}}_{1} - {\overset{―}{x}}_{2}) - (\mu_{1} - \mu_{2})}{\sqrt{\frac{s_{1}^{2}}{n_{1}} + \frac{s_{2}^{2}}{n_{2}}}}
    $$

    $$
    自由度 = df = \frac{\left( \frac{s_{1}^{2}}{n_{1}} + \frac{s_{2}^{2}}{n_{2}} \right)^{2}}{\frac{\left( \frac{s_{1}^{2}}{n_{1}} \right)^{2}}{n_{1} - 1} + \frac{\left( \frac{s_{2}^{2}}{n_{2}} \right)^{2}}{n_{2} - 1}}
    $$

    $$
    误差范围 = e = t_{df}^{\ast}SE\ \ \ \ \ \ \ 置信区间 = ({\overset{―}{x}}_{1} - {\overset{―}{x}}_{2}) \pm e
    $$

    这些 t 检验的非参数对应方法是 **Mann–Whitney** 检验。与其他非参数检验一样，它使用数据的秩来比较两组，而非实际数据，因此对偏斜和异常值不敏感。当数据可用时，代码中会包含此检验。

**示例**

比较男性和女性在标准化会计测试中的独立样本成绩。我们随机抽取了 31 人（16 名男性和 15 名女性）。男性和女性的样本均值分别为 80 和 84，标准差分别为 12 和 14。注意，女性比男性高出 4 分，但这可能是抽样误差。我们希望检验在 5% 的显著性水平下，这一差异是否显著。

`H0 : μ[1] = μ[2] ⇔ μ[1] − μ[2] = 0`（假设成立）

`H1 : μ[1] ≠ μ[2] ⇔ μ[1] − μ[2] ≠ 0`

下面的函数相当长，但它只是实现了上述概述的公式。



# 两独立样本 T 检验函数 `TwoMeansTtests2`

## 函数定义与调用

```python
def TwoMeansTtests2(x1,s1,n1,x2,s2,n2,ConfLevels):
    import numpy as np; from scipy.stats import t; import pandas as pd
    import matplotlib.pyplot as plt
    print('Two Independent Means T test detailed computation')
    print('Sample means, standard deviation, and sample size are:')
    print('1st Sample: x1 = {:.3f}, s1 = {:.3f}, n1 = {:d}'
            .format(x1,s1,n1))
    print('1st Sample: x2 = {:.3f}, s2 = {:.3f}, n2 = {:d}'
            .format(x2,s2,n2))
    print('Confidence Levels',ConfLevels,'\n')
    ConfLevels = np.array(ConfLevels)

    print('H0: mu1-mu2 = 0')
    print('H1: mu1-mu2 not 0    or one-sided test\n')

    print('1st sample   xbar -+ 2.5*s: ({:.4f}, {:.4f})'.
          format(x1 -   2.5*s1,x1 + 2.5*s1))
    print('2nd sample   xbar -+ 2.5*s: ({:.4f}, {:.4f})\n'.
          format(x2 -   2.5*s2,x2 + 2.5*s2))

    sdratio = np.maximum(s1/s2,s2/s1)
    print("standard deviations ratios <2?    = {:.4f}\n".format(sdratio))

    meansdiff = x1-x2
    print('meansdiff = x1-x2 = {:.4f} - {:.4f} = {:.4f}\n'.
              format(x1,x2,meansdiff))

    print("=============================================")
    print("1st Pooled approach:---------------------------------------------- ")

    sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2)
    print("sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2) = ")
    print('       ({:d}-1){:.3f}**2 + ({:d}-1){:.3f}**2)/({:d}+{:d}-2) = {:.3f}'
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
    MarginErr = tstar*SE; # margin of error
    print("MarginErr = tstar*SE")
    CIL = meansdiff - MarginErr; CIR = meansdiff + MarginErr;
    print("CIL = meansdiff - MarginErr; CIR = meansdiff + MarginErr; ")
    display = pd.DataFrame({'ConfLevels':ConfLevels,'tstar':tstar,
                'SE':SE, 'MarginErr':MarginErr,'x1-x2':meansdiff,
                        'CIL':CIL,'CIR':CIR});
    pd.set_option("display.precision", 4); print(display,'\n')

    print("=========================================")

    print("2nd UNpooled approach (Welch Approximation):------------- ")
    SE = np.sqrt(s1**2/n1 + s2**2/n2)
    print("SE = np.sqrt(s1²/n1 + s2²/n2) = ")
    print(" sqrt({:.3f}**2/{:d} + {:.3f}**2/{:d}) = {:.3f}"
           .format(s1,n1,s2,n2,SE))
    df1 = (s1**2/n1+s2**2/n2)**2/      \
           ((s1**2/n1)**2/(n1-1)+(s2**2/n2)**2/(n2-1));
    print("degree of freedom = df = ",df1)
    t1 = meansdiff/SE
    print('t = meansdiff/SE = {:.3f}/{:.3f} = {:.3f}'
           .format(meansdiff,SE,t1))
    pval2 = 2*(1 - t.cdf(x=abs(t1), df=df1))
    print('pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))')
    print("pval two and one tailed : ", pval2, pval2/2,'\n')

    # P-value graphical illustration FYI-----------------------------
    xv = np.arange(-4, 4, 0.001)
    plt.plot(xv, t.pdf(xv,df=df1))
    xL=np.arange(-4,-np.abs(t1),0.001)
    plt.fill_between(xL,t.pdf(xL,df=df1),color='r')
    xR=np.arange(np.abs(t1),4,0.001)
    plt.fill_between(xR,t.pdf(xR,df=df1),color='b')
    #------------------------------------------------------------------

    print("Compute confidence interval for the difference of means:")
    alpha = 1-ConfLevels
    tstar = t.ppf(q=1-alpha/2,df=df1)
    print("tstar = t.ppf(q=1-alpha/2,df=df1)")
    MarginErr = tstar*SE; # margin of error
    print("MarginErr = tstar*SE")
    CIL = meansdiff - MarginErr;   CIR = meansdiff + MarginErr;
    print("CIL = meansdiff - MarginErr;   CIR = meansdiff + MarginErr; ")
    df = pd.DataFrame({'ConfLevels':ConfLevels,'tstar':tstar,'SE':SE,   \
                 'MarginErr':MarginErr,'x1-x2':meansdiff,'CIL':CIL,'CIR':CIR});
    pd.set_option("display.precision", 4); print(df,'\n')

    print("==========================================")

    print("Compute Cohen's d:")
    averagesd = (s1+s2)/2;   d = meansdiff/averagesd
    print('averagesd = (s1+s2)/2 = ({:.3f}+{:.3f})/2 = {:.3f}'
           .format(s1,s2,averagesd))
    print("Cohen's d = meansdiff/averagesd = ({:.3f}/{:.3f})/2 = {:.3f}\n"
           .format(meansdiff,averagesd,d))
```

```python
TwoMeansTtests2(x1=80,s1=12,n1=16,
                x2=84,s2=14,n2=15,ConfLevels=[0.90,0.95,0.99])
```

## 输出结果

```
Two Independent Means T test detailed   computation
    Sample means, standard deviation, and   sample size are:
    1st Sample: x1 = 80.000, s1 = 12.000,   n1 = 16
    1st Sample: x2 = 84.000, s2 = 14.000,   n2 = 15
    Confidence Levels [0.9, 0.95, 0.99]

    H0: mu1-mu2 = 0
    H1: mu1-mu2 not 0   or one-sided test

    1st sample xbar -+ 2.5*s: (50.0000, 110.0000)
    2nd sample xbar -+ 2.5*s: (49.0000, 119.0000)

    standard deviations ratios <2?   = 1.1667

    meansdiff = x1-x2 = 80.0000 - 84.0000 = -4.0000

    ===================================================
    1st Pooled approach: ----------------------------------------------
    sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2) =
          (16-1)12.000**2 + (15-1)14.000**2)/(16+15-2) = 169.103
    SE = np.sqrt(sp*(1/n1+1/n2)) = np.sqrt(169.103*(1/16+1/15) = 4.674
    degree of freedom = df = n1+n2-2 = 16+15-2 = 29
    t = meansdiff/SE = -4.000/4.674 = -0.856
    pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
    pval two and one tailed : 0.39908551964946626 0.19954275982473313

    Compute confidence interval for the difference of means:
    tstar = t.ppf(q=1-alpha/2,df=df1)
    MarginErr = tstar*SE
    CIL = meansdiff - MarginErr; CIR = meansdiff + MarginErr;
       ConfLevels  tstar     SE    MarginErr  x1-x2      CIL    CIR
    0        0.90 1.6991 4.6736       7.9410     -4 -11.9410 3.9410
    1        0.95 2.0452 4.6736       9.5586     -4 -13.5586 5.5586
    2        0.99 2.7564 4.6736      12.8822     -4 -16.8822 8.8822

    ========================================================
    2nd UNpooled approach (Welch Approximation):-------------
    SE = np.sqrt(s1²/n1 + s2²/n2) =
      sqrt(12.000**2/16 + 14.000**2/15) = 4.698
    degree of freedom = df = 27.67390755241222
    t = meansdiff/SE = -4.000/4.698 = -0.852
    pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
    pval two and one tailed : 0.4017926906364071 0.20089634531820355

    Compute confidence interval for the difference of means:
    tstar = t.ppf(q=1-alpha/2,df=df1)
    MarginErr = tstar*SE
    CIL = meansdiff - MarginErr;   CIR = meansdiff + MarginErr;
       ConfLevels  tstar     SE    MarginErr      x1-x2  CIL    CIR
    0        0.90 1.7018 4.6975       7.9943     -4 -11.9943 3.9943
    1        0.95 2.0495 4.6975       9.6275     -4 -13.6275 5.6275
    2        0.99 2.7656 4.6975      12.9915     -4 -16.9915 8.9915
    ===============================================================
    Compute Cohen's d:
    averagesd = (s1+s2)/2 = (12.000+14.000)/2 = 13.000
    Cohen's d = meansdiff/averagesd = (-4.000/13.000)/2 = -0.308
```



![一张以 0 为中心的正态分布图，带有阴影区域。红色区域覆盖了从-4 到-1 的左侧尾部，而蓝色区域覆盖了从 1 到 4 的右侧尾部，突出了分布的极端部分。](img/ufig7_27.jpg)

男性和女性群体是独立的随机样本，因此组内和组间应保持独立性。我们没有获得每组的最小值和最大值来检验经验法则，但考试分数往往呈钟形分布，因此可以假设其正态性（t 检验对偏离正态性的情况具有稳健性）。

备择假设 `H1 : μ[1] − μ[2] ≠ 0` 是双侧的，因此必须同时考虑左右尾部。`p 值` 是观察到样本均值差异或更极端情况的概率，它是上图中所示两个尾部概率之和。

在本例中，标准差非常接近，因此可以使用合并方差方法，但合并与非合并方法的结果几乎相同。

p 值 > 0.05 = `α`，因此我们得出结论，*没有*足够的证据拒绝初始假设 `H0: μ[1] − μ[2] = 0`。因此，男性和女性的考试分数之间没有显著差异。此外，所有 95%置信区间都包含声称的 `H0: μ[1] − μ[2] = 0`，这证实了我们*不*拒绝 `H0` 的结论。

## 示例

在本例中，我们获得了两家公司日薪的数据摘要：样本量分别为 20 和 25，样本均值分别为 240 和 220，标准差分别为 26 和 12。第一组的最小值和最大值分别为 200 和 275，第二组为 200 和 245。我们希望确定两家公司日薪的差异在 1%显著性水平下是否具有统计学意义。

请注意，由于我们被告知使用 1%的显著性水平，`α` 必须设置为 0.01（置信水平 0.99）。

`H0 : μ[1] = μ[2] ⇔ μ[1] − μ[2] = 0` （假设成立）

`H1 : μ[1] ≠ μ[2] ⇔ μ[1] − μ[2] ≠ 0`

```
 [ ]: TwoMeansTtests2(x1=240,s1=26,n1=20,
                     x2=220,s2=12,n2=25,ConfLevels=[0.90,0.95,0.99])
```

```
 Two Independent Means T test detailed computation
    Sample means, standard deviation, and sample size are:
    1st Sample: x1 = 240.000, s1 = 26.000, n1 = 20
    1st Sample: x2 = 220.000, s2 = 12.000, n2 = 25
    Confidence Levels [0.9, 0.95, 0.99]

    H0: mu1-mu2 = 0
    H1: mu1-mu2 not 0   or one-sided test

    1st sample xbar -+ 2.5*s: (175.0000, 305.0000)
    2nd sample xbar -+ 2.5*s: (190.0000, 250.0000)

    standard deviations ratios <2?   = 2.1667

    meansdiff = x1-x2 = 240.0000 - 220.0000 = 20.0000

    ========================================================
    1st Pooled approach: ----------------------------------------------
    sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2) =
          (20-1)26.000**2 + (25-1)12.000**2)/(20+25-2) = 379.070
    SE = np.sqrt(sp*(1/n1+1/n2)) = np.sqrt(379.070*(1/20+1/25) = 5.841
    degree of freedom = df = n1+n2-2 = 20+25-2 = 43
    t = meansdiff/SE = 20.000/5.841 = 3.424
    pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
    pval two and one tailed : 0.001366515043855987 0.0006832575219279935

    Compute confidence interval for the difference of means:
    tstar = t.ppf(q=1-alpha/2,df=df1)
    MarginErr = tstar*SE
    CIL = meansdiff - MarginErr; CIR = meansdiff + MarginErr;
       ConfLevels   tstar      SE MarginErr x1-x2        CIL     CIR
    0        0.90 1.6811 5.8409       9.8190     20 10.1810 29.8190
    1        0.95 2.0167 5.8409      11.7793     20   8.2207 31.7793
    2        0.99 2.6951 5.8409      15.7419     20   4.2581 35.7419

    ====================================================
    2nd UNpooled approach (Welch Approximation):-------------
    SE = np.sqrt(s1²/n1 + s2²/n2) =
      sqrt(26.000**2/20 + 12.000**2/25) = 6.290
    degree of freedom = df = 25.442573732854534
    t = meansdiff/SE = 20.000/6.290 = 3.180
    pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
    pval two and one tailed : 0.0038511672711767364 0.0019255836355883682

    Compute confidence interval for the difference of means:
    tstar = t.ppf(q=1-alpha/2,df=df1)
    MarginErr = tstar*SE
    CIL = meansdiff - MarginErr;   CIR = meansdiff + MarginErr;
       ConfLevels   tstar      SE MarginErr x1-x2       CIL     CIR
    0        0.90 1.7070 6.2897      10.7365     20 9.2635 30.7365
    1        0.95 2.0577 6.2897      12.9424     20 7.0576 32.9424
    2        0.99 2.7835 6.2897      17.5072     20 2.4928 37.5072

    ====================================================
    Compute Cohen's d:
    averagesd = (s1+s2)/2 = (26.000+12.000)/2 = 19.000
    Cohen's d = meansdiff/averagesd = (20.000/19.000)/2 = 1.053
```

![一张以 0 为中心的正态分布图，有两个小的阴影区域。红色区域在左侧尾部，介于-4 和大约-3 之间。蓝色区域在右侧尾部，介于 3 和 4 之间，突出了曲线的极端尾部。](img/ufig7_28.jpg)

假设来自两家公司的员工群体是独立的随机样本，因此组内和组间保持独立性。每组的最小值和最大值都在 $\overset{―}{x} \pm 2.5s$ 范围内，因此观测值不是极端值，可以假设其正态性（t 检验对偏离正态性的情况具有稳健性）。

备择假设 `H1 : μ[1] − μ[2] ≠ 0` 是双侧的，因此必须同时考虑左右尾部。`p 值` 是观察到样本均值差异或更极端情况的概率，它是上图中所示两个尾部概率之和。

这次，标准差比率大于 2，不应使用合并方差方法。我们也可以在最终输出中看到其结果差异很大。然而，结论仍然相同。`p 值` < 0.01 = `α`，因此我们得出结论，有足够的证据拒绝初始假设 `H0: μ[1] − μ[2] = 0`。因此，组间存在显著差异。此外，99%置信区间不包含声称的 0，这证实了我们拒绝 `H0` 的结论。

## 示例

再次考虑 `HELPrct` 文件。按性别比较平均 `cesd` 抑郁分数。我们希望检验在 1%显著性水平下是否存在显著差异。

这次我们有一个实际的数据文件，因此在下图中，我们按性别分别探索了直方图和箱线图。此外，使用 Levene 检验来评估组间方差的相等性。

`H0 : μ[1] = μ[2] ⇔ μ[1] − μ[2] = 0` （假设成立）

`H1 : μ[1] ≠ μ[2] ⇔ μ[1] − μ[2] ≠ 0`

```
 [ ]: import pandas as pd; import numpy as np;    from scipy import stats
     import matplotlib.pyplot as plt; import seaborn as sns

     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
     mydata = pd.read_csv(url)   # save as mydata file
     mydata[['cesd','sex']].head()
```

```
 [ ]:       cesd      sex
       0     49     male
       1     30     male
       2     39     male
       3     15   female
       4     39     male
```



```
# 独立样本 T 检验与非参数检验

## 代码与输出

```python
data1 = mydata.loc[mydata['sex']=='female']['cesd']   # 第一个变量
data2 = mydata.loc[mydata['sex']=='male']['cesd']     # 第二个变量

print("Levene 检验结果，用于检查方差齐性假设：")
print(stats.levene(data1, data2),'\n')

print("独立样本 T 检验内置函数（假设方差齐性）：")

print(stats.ttest_ind(data1, data2, equal_var=True),'\n')
print("独立样本 T 检验内置函数（不假设方差齐性）")

print(stats.ttest_ind(data1, data2, equal_var=False),'\n')

print("非参数 Mann-Whitney U 检验内置函数结果：")
print(stats.mannwhitneyu(data1, data2),'\n')

fig, axs = plt.subplots(1, 2, figsize=(7, 3))
sns.histplot(data=mydata,x="cesd",hue="sex", ax=axs[0])
sns.boxplot(data=mydata,x="cesd",y="sex", ax=axs[1])
```

```
Levene 检验结果，用于检查方差齐性假设：
LeveneResult(statistic=0.37376603677822684, pvalue=0.5412666039580007)

独立样本 T 检验内置函数（假设方差齐性）：
TtestResult(statistic=3.8800707068561255, pvalue=0.00011999508048677403,
df=451.0)

独立样本 T 检验内置函数（不假设方差齐性）
TtestResult(statistic=3.733669101195794, pvalue=0.00025872584417343473,
df=166.59197910731234)

非参数 Mann-Whitney U 检验内置函数结果：
MannwhitneyuResult(statistic=23105.0, pvalue=0.00010334835267409345)
```

```
<Axes: xlabel='cesd', ylabel='sex'>
```

![变量 cesd 按性别划分的直方图显示，男性计数在 40 附近达到峰值（接近 50），而女性计数在所有区间都较低，峰值在 10 附近。第二个箱线图显示了男性和女性的 cesd 分布，男性的四分位距更高，中位数接近 40，而女性的中位数接近 30，分布更窄，须线从 20 延伸到 60。](img/ufig7_29.jpg)

```python
x1 = np.mean(data1); s1 = np.std(data1,ddof=1); n1 = len(data1);
x2 = np.mean(data2); s2 = np.std(data2,ddof=1); n2 = len(data2);
TwoMeansTtests2(x1=x1,s1=s1,n1=n1,
                x2=x2,s2=s2,n2=n2,ConfLevels=[0.90,0.95,0.99])
```

```
两独立均值 T 检验详细计算
样本均值、标准差和样本量如下：
第一个样本：x1 = 36.888, s1 = 13.018, n1 = 107
第二个样本：x2 = 31.598, s2 = 12.103, n2 = 346
置信水平 [0.9, 0.95, 0.99]

H0: mu1-mu2 = 0
H1: mu1-mu2 不等于 0 或单侧检验

第一个样本 xbar -+ 2.5*s: (4.3437, 69.4320)
第二个样本 xbar -+ 2.5*s: (1.3400, 61.8566)

标准差比值 <2? = 1.0755

均值差 = x1-x2 = 36.8879 - 31.5983 = 5.2896

========================================================
第一种合并方差方法：----------------------------------------------
sp2 = ((n1-1)*s1**2 + (n2-1)*s2**2)/(n1+n2-2) =
      (107-1)13.018**2 + (346-1)12.103**2)/(107+346-2) = 151.889
SE = np.sqrt(sp*(1/n1+1/n2)) = np.sqrt(151.889*(1/107+1/346) = 1.363
自由度 = df = n1+n2-2 = 107+346-2 = 451
t = 均值差/SE = 5.290/1.363 = 3.880
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
双尾和单尾 p 值：0.00011999508048665675 5.999754024332837e-05

计算均值差的置信区间：
tstar = t.ppf(q=1-alpha/2,df=df1)
边际误差 = tstar*SE
CIL = 均值差 - 边际误差; CIR = 均值差 + 边际误差;
   置信水平  tstar     SE    边际误差    x1-x2  CIL  CIR
0        0.90 1.6482 1.3633       2.2470 5.2896 3.0426 7.5366
1        0.95 1.9652 1.3633       2.6792 5.2896 2.6104 7.9687
2        0.99 2.5868 1.3633       3.5265 5.2896 1.7631 8.8161

========================================================
第二种非合并方差方法（Welch 近似）：-------------
SE = np.sqrt(s1²/n1 + s2²/n2) =
  sqrt(13.018**2/107 + 12.103**2/346) = 1.417
自由度 = df = 166.5919791073123
t = 均值差/SE = 5.290/1.417 = 3.734
pval2 = 2*(1 - spst.t.cdf(x=abs(t1), df=df1))
双尾和单尾 p 值：0.000258725844173302 0.000129362922086651

计算均值差的置信区间：
tstar = t.ppf(q=1-alpha/2,df=df1)
边际误差 = tstar*SE
CIL = 均值差 - 边际误差;   CIR = 均值差 + 边际误差;
   置信水平   tstar      SE 边际误差    x1-x2     CIL    CIR
0        0.90 1.6541 1.4167       2.3433 5.2896 2.9462 7.6329
1        0.95 1.9743 1.4167       2.7971 5.2896 2.4925 8.0866
2       0.99   2.6057   1.4167    3.6915   5.2896   1.5981   8.9811

========================================================
计算 Cohen's d：
平均标准差 = (s1+s2)/2 = (13.018+12.103)/2 = 12.560
Cohen's d = 均值差/平均标准差 = (5.290/12.560)/2 = 0.421
```

![正态分布曲线在水平轴上从-4 到 4，在 0 附近达到峰值。左尾的红色区域突出了接近-4 的值，右尾的蓝色区域突出了接近 4 的值。两个阴影区域都很小。](img/ufig7_30.jpg)

## 结果分析

可以假设女性和男性物质滥用者是独立的随机样本，因此组内和组间的独立性成立。上图显示了男性和女性的直方图和箱线图。图形没有特别偏斜，也没有极端异常值，因此我们可以假设正态性。样本量足够大，中心极限定理保证了样本均值的正态性。我们还查看了非参数检验以作比较。

由于 Levene 检验的 p 值远高于 0.05，可以假设方差齐性，因此合并方差方法是合理的。无论如何，合并和非合并方法给出了相同的答案。

`pvalue` < 0.01 = `α`，因此我们得出结论，有足够的证据拒绝初始假设 `H0: μ[1] − μ[2] = 0`。不同性别的抑郁评分存在显著差异。此外，99%置信区间*不*包含声称的 0，这证实了我们拒绝 `H0` 的结论。

## 示例

在这个例子中，我们想确定堪萨斯城和盐湖城的音乐会门票平均价格是否存在显著差异。我们从堪萨斯城抽取了 11 张票根，从盐湖城抽取了 10 张。使用 0.05 的显著性水平检验该主张。注意，这里使用了 Welch 近似！

这次，数据集很小，最好直接输入到 `pd.DataFrame` 中。下图显示了按城市划分的直方图和箱线图。使用 Levene 检验来评估组方差的齐性。注意数据是如何以长格式输入的：所有价格都输入到变量 `price` 中，分类变量 `city` 标识它来自哪个城市。

`H0 : μ[1] = μ[2] ⇔ μ[1] − μ[2] = 0` (假设成立)

`H1 : μ[1] ≠ μ[2] ⇔ μ[1] − μ[2] ≠ 0`

```python
import pandas as pd; import numpy as np;    from scipy import stats
import matplotlib.pyplot as plt; import seaborn as sns

mydata = pd.DataFrame({'price':[7, 8, 9, 6, 7, 7, 8, 9, 7, 7, 6, 13, 11, 16,
                                9, 14, 10, 9, 11, 8, 14],
                       'city': ["KC","KC","KC","KC","KC","KC","KC","KC","KC",
                                "KC","KC","SL","SL","SL","SL","SL","SL","SL",
                                "SL","SL","SL"]})
```




# 8 相关与回归

本章介绍确定两个数值变量之间是否存在线性相关或关联的方法。如果存在，我们将学习如何推导线性模型以及如何将其用于预测，这在商业、金融、生物和医学等许多不同领域的应用中都非常重要。例如，基于收入、消费债务以及关于一个人的其他几个预测变量，我们可能对预测一个人的信用评级感兴趣。或者，我们可能对基于当前经济状况和公司上一年的表现来预测公司的销售增长感兴趣。在医学中，基于健康测量和新药的剂量来预测患者的血压将非常重要。公平地说，上面更有趣的例子有多个预测变量，这被称为多元回归，将在后面的章节中详细讨论。在本章中，我们一般性地研究相关性，但线性模型仅限于单个预测变量。

## 8.1 相关性

例如，让我们回到之前在第 1 章和第 2 章中提到的文件`MHEALTH.csv`。它包含了 40 名男性的许多健康测量数据。让我们研究体重（`WT`）对腰围（`WAIST`）的依赖性。每当您计划进行相关性/回归研究时，您*必须始终从散点图开始*，如下图所示。

```
 [ ]: import pandas as pd; import numpy as np
     import seaborn as sns; import matplotlib.pyplot as plt

     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTHs.csv"
     mydata = pd.read_csv(url)   # save as mydata file
     # mydata.head(10)
     sns.scatterplot(data=mydata, x="WAIST", y="WT")
```

```
 [ ]: <Axes: xlabel='WAIST', ylabel='WT'>
```

![水平轴上范围从 75 到 110 的 WAIST 测量值与垂直轴上范围从 120 到 240 的 WT 值之间的关系以散点图表示。数据点显示出正相关，随着 WAIST 测量值的增加，WT 值也随之增加。](img/ufig8_1.jpg)

存在相当大的变异，但似乎存在一个具有正斜率的整体线性趋势。毫不奇怪，腰围较大的男性体重较高。这种*线性趋势*强度的数值度量由**皮尔逊相关系数**给出：




## 皮尔逊相关系数

$$\begin{array}{l} {r = \frac{1}{n - 1}\sum\limits_{i = 1}^{n}(z_{x})_{i} \cdot (z_{y})_{i} = \frac{1}{n - 1}\sum\limits_{i = 1}^{n}\frac{x_{i} - \overset{―}{x}}{s_{x}} \cdot \frac{y_{i} - \overset{―}{y}}{s_{y}}} \end{array}$$(8.1)

其中 *n* 是数据点对的数量。`scipy.stats` 库有一个有效的函数来执行这个相当繁琐的计算。

```python
from scipy.stats import pearsonr
r = pearsonr(mydata.WAIST, mydata.WT)
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
```

```
Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=0.8889256283970652, pvalue=1.8716847367134364e-14)
```

请注意，由于使用了标准化的 z 分数来定义 *r*，它是一个无量纲的数字，不依赖于任一变量的测量单位。例如，假设 *x* 是公寓的平方英尺数（*ft*²），*y* 是其以美元计的价格。如果我们将 *x* 改为平方米和/或将 *y* 改为以千美元计，相关系数不会改变。此外，*x* 和 *y* 对称地出现在 *r* 公式中，因此它们可以互换。相关系数始终在 −1 ≤ *r* ≤ 1 之间，下图展示了不同的样本散点图及其相关性。

```python
import requests
from io import BytesIO
from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/CorrRcompare.JPG'
page = requests.get(url)
Image.open(BytesIO(page.content))
```

![一个 3x3 的散点图网格，展示了变量 x 和 y 之间不同程度的相关性。完美正相关为 r 等于 1，而较弱的正相关显示 r 等于 0.88 和 0.47。中间一行包括弱正相关：r 等于 0.28，无相关：r 等于 0.07，以及弱负相关：r 等于负 0.3。底部一行展示了中等负相关：r 等于负 0.47，强负相关：r 等于负 0.9，以及完美负相关：r 等于负 1。](img/ufig8_2.jpg)

相关系数的一组启发式界限可以定义如下：

1.  0 ≤ |*r*| ≤ 0.3 - 无相关到弱相关
2.  0.3 ≤ |*r*| ≤ 0.6 - 弱相关到中等相关
3.  0.6 ≤ |*r*| ≤ 1 - 中等相关到强相关。

这些界限是不精确的，并且在很大程度上取决于研究领域。在科学或工程实验中，当变量通过物理定律相关时，相关性必须非常高，接近 -1 或 1。另一方面，在商业、经济学、医学等领域，考虑到人类行为的所有变异性，即使 0.6 的相关性也可能被认为是强的。在上图中，从上到下，从左到右，相关系数从完美正相关递减到强、中等、弱、无相关，负相关也类似。请注意，皮尔逊相关系数 *r* 只量化**线性**相关性。它**不能**描述任何**非线性**关系。*r* 仍然可以被计算，但正如下面的图所示，它没有多大意义。

```python
n1 = 40
a = 1
b = 0.5
c = -2
sig = 1
x = np.random.uniform(low=-2, high=1.75, size=n1)
y = a + b*x + c*x**2 + np.random.normal(loc=0.0, scale=1.0, size=n1)
from scipy.stats import pearsonr
r = pearsonr(x, y)
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
sns.scatterplot(x=x, y=y)
```

```
Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=0.2536672308873064, pvalue=0.11424060228942981)
```

![数据点形成一个抛物线模式，x 值范围大约从 -2.0 到 1.5，y 值从 -6.0 到 2.5，如散点图所示。数据表现出非线性关系，在 x 等于 0 附近达到峰值，并在两侧对称地逐渐减少。](img/ufig8_3.jpg)

相关系数的公式为 $r = \frac{1}{n - 1}\sum\limits_{i = 1}^{n}(z_{x})_{i} \cdot (z_{y})_{i}$，下图可以帮助理解相关性的符号和大小。

```python
n1 = 200
a = 1
b = 0.5
sig = 0.3
x = np.random.uniform(low=-2, high=2, size=n1)
y = a + b*x + np.random.normal(loc=0.0, scale=sig, size=n1)
from scipy.stats import pearsonr
r = pearsonr(x, y)
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
fig, axs = plt.subplots(ncols=3, figsize=(7, 3))
sns.scatterplot(x=x, y=y, ax=axs[0])
y = np.random.uniform(low=-2, high=2, size=n1)
r = pearsonr(x, y)
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
sns.scatterplot(x=x, y=y, ax=axs[1])
y = a - b*x + np.random.normal(loc=0.0, scale=sig, size=n1)
r = pearsonr(x, y)
print("Pearson correlation coefficient r and corresponding p-value:")
print(r)
sns.scatterplot(x=x, y=y, ax=axs[2])
```

```
Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=0.8813611654172478, pvalue=2.1305371897896783e-66)
Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=-0.002099667931854406, pvalue=0.9764596789551836)
Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=-0.8822726517735485, pvalue=1.0405663967474857e-66)
```

![第一个散点图表示正线性关系，点沿一条线聚集。第二个散点图描绘了没有明显关系，点均匀分散。第三个散点图展示了负线性关系，点形成一条向下倾斜的线。每个图的 x 和 y 值范围从 -2 到 2。](img/ufig8_4.jpg)

对于正斜率（上坡）线，*z[x]* 和 *z[y]* 要么都 > 0，要么都 < 0；因此 ∑*z*[*x*] ⋅ *z*[*y*] 是正且大的。类似地，对于负斜率（下坡）线，*z[x]* 和 *z[y]* 符号相反，所以 ∑*z*[*x*] ⋅ *z*[*y*] 是负且大的。对于中间图中的点，它们四处分布，*z*[*x*] ⋅ *z*[*y*] 符号不同并相互抵消，所以 ∑*z*[*x*] ⋅ *z*[*y*] 接近 0。这个和除以 *n* − 1 以取平均，从而得到界限 −1 ≤ *r* ≤ 1。

样本相关系数 *r* 是总体相关系数 *ρ* 的近似值。*ρ* 的假设检验为：

1.  H0: *ρ* = 0 - 无线性相关
2.  H1: *ρ* ≠ 0 - 存在线性相关

该假设使用自由度为 *df* = *n* − 2 的 t 分布进行检验：

$$\begin{array}{l} {SE = \sqrt{\frac{1 - r^{2}}{n - 2}}} \end{array}$$(8.2)

$$\begin{array}{l} {t = \frac{(point\ estimate) - (null\ value)}{SE} = \frac{r - 0}{SE} = \frac{r}{SE}} \end{array}$$(8.3)

请注意，皮尔逊 r 假设检验是一种参数检验，数据必须满足通常的假设，即两个变量都服从正态分布。至少不应有异常值显著改变 r。这些异常值是有影响力的观测值，将在本章后面讨论。

例如，对于 MHEALTH 数据文件中的 WT 和 WAIST 尺寸，上述公式给出：




# 相关性分析

## 皮尔逊相关系数

首先，我们使用`scipy`库计算`WAIST`和`WT`之间的皮尔逊相关系数。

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
zx = (x-xbar)/sx; zy = (y-ybar)/sy; r = sum(zx*zy)/(n-1);
SE = np.sqrt((1-r**2)/(n-2));   t1 = r/SE;
from scipy.stats import t
pval2 = 2*(1 - t.cdf(np.abs(t1), df=n-2));
print('r = {:.3f}, SE = {:.3f}, t = {:.3f}, pval2 = {:.3e}'
      .format(r, SE, t1, pval2))
```

输出结果如下：

```
Pearson correlation coefficient r and corresponding p-value:
PearsonRResult(statistic=0.8889256283970652, pvalue=1.8716847367134364e-14)
xbar = 91.285, ybar = 172.550, sx = 9.862, sy = 26.327, n = 40
r = 0.889, SE = 0.074, t = 11.963, pval2 = 1.865e-14
```

因此，`WAIST`和`WT`之间存在强烈的正线性相关。同时，p 值 < 0.05，因此我们可以拒绝原假设`H0: ρ = 0`（无线性相关），并认为该相关性是显著的。

另一方面，对于`WT`和`PULSE`，它们之间几乎没有相关性，且 p 值 > 0.05（不显著）：

```python
print("Pearson correlation coefficient between PULSE and WT: ")
print(pearsonr(mydata['PULSE'],mydata['WT']),'\n')
sns.scatterplot(data=mydata, x="PULSE", y="WT")
```

输出结果如下：

```
Pearson correlation coefficient between PULSE and WT:
PearsonRResult(statistic=0.055829081775840124, pvalue=0.7322270590212745)
```

```
<Axes: xlabel='PULSE', ylabel='WT'>
```

![脉搏与体重的关系以散点图表示。脉搏值范围从 55 到 95，而体重范围从 120 到 240。数据点呈现分散模式，没有明显的线性关系，表明两个变量之间相关性极小或不存在。](img/ufig8_5.jpg)

请注意，相关性的强度由`r`的绝对值决定，而显著性则由相应 t 检验的 p 值决定。它们相关但不相同。例如，对于一个大型数据集，即使一个很弱的相关系数也可能在统计上是显著的。

当存在多个相互关联的数值变量时，会存在许多可能的成对相关系数。下面的代码提供了一种高效的方法，可以一次性获得所有成对相关系数并进行可视化表示。

```python
r = mydata[['AGE','HT','WT','WAIST','PULSE','CHOL','BMI']].
                     corr(method='pearson'); r
```

输出结果如下：

```
              AGE        HT       WT      WAIST     PULSE      CHOL       BMI
AGE    1.000000  0.288736  0.285481  0.428930 -0.121024 -0.015371  0.137197
HT     0.288736  1.000000  0.522246  0.268548 -0.132260 -0.171151 -0.089097
WT     0.285481  0.522246  1.000000  0.888926  0.055829 -0.025909  0.799659
WAIST  0.428930  0.268548  0.888926  1.000000  0.141870  0.102332  0.855092
PULSE -0.121024 -0.132260  0.055829  0.141870  1.000000  0.087083  0.180831
CHOL  -0.015371 -0.171151 -0.025909  0.102332  0.087083  1.000000  0.110292
BMI    0.137197 -0.089097  0.799659  0.855092  0.180831  0.110292  1.000000
```

```python
sns.set(rc={'figure.figsize':(9.7,4.27)})
sns.heatmap(r,linewidth=1,annot=True,annot_kws={'size':20})
```

输出结果如下：

```
<Axes: >
```

![热力图显示了七个变量（年龄、身高、体重、腰围、脉搏、胆固醇和 BMI）之间的成对相关系数。强相关包括体重与腰围（0.89）、腰围与 BMI（0.86）以及体重与 BMI（0.8）。中度相关存在于身高与体重（0.52）以及年龄与腰围（0.43）之间。其他相关性较弱或可忽略不计，例如年龄与胆固醇（-0.015）。](img/ufig8_6.jpg)

因此，`WT`与`AGE`弱相关，与`CHOL`（胆固醇）不相关，与`HT`（身高）中度相关，与`BMI`强正相关。我们可以通过 p 值来检查单个相关性的显著性，例如对于`WT`和`HT`：

```python
pearsonr(mydata['HT'],mydata['WT'])
```

输出结果如下：

```
PearsonRResult(statistic=0.5222462687506603, pvalue=0.000547057356449642)
```

此外，`r`的平方`r²`被称为**决定系数**，具有重要的意义。它表示响应变量`y`的变异中，可由`x`和`y`之间的线性关系解释的比例。

```python
r, pval = pearsonr(mydata['HT'],mydata['WT'])
print('r = {:.3f}, pval = {:.10f}, r-squared = {:.3f}'.format(r, pval, r**2))
```

输出结果如下：

```
r = 0.522, pval = 0.0005470574, r-squared = 0.273
```

例如，对于`HT`和`WT`之间的关系，`r² = 0.522² = 0.273`。因此，`WT`变异的 27.3%可以由其与`HT`的线性关系来解释。另一方面，对于`WT`和`PULSE`之间的关系，`r² = 0.056² = 0.0031`。因此，只有 0.31%的`WT`变异可以由其与`PULSE`的线性关系来解释（即没有关系）。

重申开头提出的观点：**相关性不等于因果关系**。只有随机实验才能用于评估因果关系！

### 8.1.1 斯皮尔曼相关系数

当样本量小和/或数据偏态分布时，无法假设正态性，此时应使用不依赖此假设的非参数检验。斯皮尔曼等级相关可以评估两个连续或有序变量之间的单调关系。在这种关系中，变量倾向于一起变化，但变化速率不一定恒定。与其他非参数检验（如 Wilcoxon、Mann-Whitney 等）类似，斯皮尔曼相关系数基于排序后的值而非原始数据。作为一种排序方法，它也可以自然地用于有序变量，如李克特量表（1 - 强烈不同意，2 - 不同意，3 - 中立，4 - 同意，5 - 强烈同意）。

例如，考虑一个关于一个人在过去一周服用的药物数量（离散计数变量，非正态分布）与标准记忆测试得分之间可能相关性的数据文件。我们预期药物数量越多，患者的记忆力越差；因此需要进行单尾检验。该数据集很小。

```python
mydata = pd.DataFrame({'NumberMeds':[3,4,1,0,3,1,1,3,5,7,3,2,2,0],
                       'TestScore':
  [16,19,12,14,16,16,11,11,10,11,13,16,20,14]})

from scipy import stats
r, pval = stats.spearmanr(mydata['NumberMeds'],mydata['TestScore'])
print('r = {:.3f}, pval = {:.10f}, pval/2 = {:.10f}, r-squared = {:.3f}'.
      format(r, pval, pval/2, r**2))
r = mydata.corr(method='spearman'); r
```

输出结果如下：

```
r = -0.163, pval = 0.5784273124, pval/2 = 0.2892136562, r-squared = 0.026
```

```
              NumberMeds   TestScore
NumberMeds     1.000000   -0.162685
TestScore     -0.162685    1.000000
```

相关系数为负（如预测所示），但很弱，且在任何可接受的显著性水平上都不显著。请注意，我们必须将获得的 p 值除以 2（单侧检验），但它仍然远大于 0.05。因此，药物数量与记忆表现没有显著关系。

肯德尔等级相关检验基于数量排序的数据在顺序上的相似性。皮尔逊和斯皮尔曼相关以单个观测值作为相关性的基础，而肯德尔相关系数则使用观测值对。它基于配对之间的一致性和不一致性模式来确定关联的强度。对于上述药物问题，结论是相同的。




```
 [ ]: r, pval = stats.kendalltau(mydata['NumberMeds'],mydata['TestScore'])
     print('r = {:.3f}, pval = {:.10f}, pval/2 = {:.10f}, r-squared = {:.3f}'.
           format(r, pval, pval/2, r**2))
     r = mydata.corr(method='kendall'); r
```

```
 r = -0.099, pval = 0.6481060155, pval/2 = 0.3240530077, r-squared = 0.010
```

```
 [ ]:                NumberMeds   TestScore
       NumberMeds     1.000000   -0.099381
       TestScore     -0.099381    1.000000
```

### 8.1.2 偏相关

偏相关是在控制第三个（或更多）变量的情况下，两个变量之间的相关性。考虑一个包含收入、工作绩效分数以及工作年限（经验）的示例数据集。正如我们在下面的相关矩阵图中所看到的，在未控制任何变量的情况下计算出的所有三个变量之间的相关性都非常强。

```
 [ ]: mydata = pd.DataFrame({'Experience':[1,1,2,2,4,4,7,7,10,10,12,12,12,20],
                             'Income':[50,51,55,53,61,62,70,74,89,90,91,90,90,98],
                             'Performance':
      ↪[16,19,21,24,20,21,25,24,28,30,31,32,28,35]})

     r = mydata.corr(method='pearson'); r
```

```
 [ ]:                  Experience     Income   Performance
       Experience      1.000000   0.949088      0.933057
       Income          0.949088   1.000000      0.931230
       Performance     0.933057   0.931230      1.000000
```

```
 [ ]: sns.heatmap(r,linewidth=1,annot=True,annot_kws={'size':8})
```

```
 [ ]: <Axes: >
```

![热力图显示了经验、收入和绩效之间的相关性。经验与收入显示出 0.95 的强相关性，收入与绩效为 0.93，经验与绩效也为 0.93。对角线上的值代表完美的 1 相关性。颜色梯度表示相关性的强度，颜色越浅表示关系越强。](img/ufig8_7.jpg)

```
 [ ]: pip install pingouin --quiet pygam    #   注意：这是一个需要专门安装的外部包
      ↪package which requires a specialized installation
```

```
 [ ]: from pingouin import partial_corr
     partial_corr(data=mydata, x='Income', y='Performance', covar='Experience')
```

```
 [ ]:               n          r           CI95%      p-val
       pearson   14   0.403083   [-0.19, 0.78]   0.172036
```

在上面的输出中，工作年限（经验）已被作为协变量控制（剔除）。收入与绩效分数之间的相关性已显著降低至原始值的一半以下，且 p 值 > 0.05，因此不再具有统计显著性。这移除了收入与绩效分数之间由于工作年限所导致的那部分相关性，剩下的相关性已不多。

```
 [ ]: partial_corr(data=mydata, x='Income', y='Experience', covar='Performance')
```

```
 [ ]:               n          r          CI95%      p-val
       pearson   14   0.611744   [0.09, 0.87]   0.026291
```

上面的相关性已降低至中等的 0.61，但仍然显著。

```
 [ ]: partial_corr(data=mydata, x='Performance', y='Experience', covar='Income')
```

```
 [ ]:               n          r           CI95%      p-val
       pearson   14   0.428899   [-0.16, 0.79]   0.143632
```

上面的相关性不再显著。

```
 [ ]: import requests; from io import BytesIO; from PIL import Image
     url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/
      ↪PartialCorrDiagram.JPG'

     page = requests.get(url); Image.open(BytesIO(page.content))
```

```
 [ ]:
```

![收入、经验和绩效之间的关系用维恩图的重叠圆圈表示。交集被标记：a 代表收入和绩效的重叠，b 代表三者的重叠，c 代表绩效和经验的重叠，d 代表收入和经验的重叠。每个圆圈还有一个不重叠的、其类别独有的区域。](img/ufig8_8.jpg)

我们可以用上面的图来说明这个想法，图中显示了我们三个变量各自的重叠圆圈。这在数学上并不精确；圆圈被夸大了以便理解这个概念。收入和绩效之间的共享方差由区域 a 和 b 表示。经验与收入和绩效都相关（共享方差），分别对应区域 c、b 和 d。另一方面，区域 a 显示了收入和绩效的独特方差。区域 b 代表了收入和绩效之间由于经验所导致的那部分关系。如果我们移除经验的影响（区域 b），收入和绩效之间的相关性会显著降低（仅剩区域 a）。

偏相关的一个医学例子可能是症状与生活质量之间的关系，其中抑郁被控制（作为协变量剔除）。如果在剔除抑郁后，症状与生活质量之间的相关性显著降低，则可以得出结论：症状与生活质量之间的部分关系是由于抑郁造成的。

## 8.2 最小二乘回归直线

鉴于体重（WT）和腰围（WAIST）之间存在强相关性，观测值遵循线性模型。最佳拟合直线的方程是什么？我们将其表示为：

$$\begin{array}{l} {\hat{y} = E(Y|X = x) = b_{0} + b_{1}x} \end{array}$$(8.4)

为了找到最佳拟合直线，对于每个数据点 *i* = 1...*n*，定义一个**残差**，它是数据点的实际 y 值 *y[i]* 与其由直线预测的值 *ŷ*[*i*] 之间的垂直距离：

$$\begin{array}{l} {e_{i} = y_{i} - {\hat{y}}_{i} = y_{i} - (b_{0} + b_{1} \cdot x_{i})} \end{array}$$(8.5)

下图左侧显示了带有最佳回归直线的数据，右侧显示了残差，分别使用 `sns.regplot()` 和 `sns.residplot()` 绘制。

```
 [ ]: import pandas as pd; import numpy as np; import seaborn as sns
     import matplotlib.pyplot as plt

     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
     mydata = pd.read_csv(url)   # 保存为 mydata 文件
     fig, axs = plt.subplots(ncols=2); fig.set_figheight(3); fig.set_figwidth(8)
     sns.regplot(data=mydata,x="WAIST", y="WT",ax=axs[0]);
     sns.residplot(data=mydata,x="WAIST", y="WT",color='green',ax=axs[1])
```

```
 [ ]: <Axes: xlabel='WAIST', ylabel='WT'>
```

![水平轴上的腰围与垂直轴上的体重之间存在正线性关系，并带有拟合的回归直线和置信区间。右侧图显示了回归模型的残差相对于腰围的分布，围绕零值波动，表明了误差的分布。两个图的水平轴都代表腰围，而左图的垂直轴代表体重，右图的垂直轴代表残差。](img/ufig8_9.jpg)

残差似乎在 *y* = 0 附近随机地为正和为负，因此这条直线很好地拟合了数据。正负残差在求和时会相互抵消。因此，我们最小化残差平方和：*e*[1]² + *e*[2]² + ... + *e*[*n*]²（**最小二乘回归直线**）。这个想法类似于使用与均值的偏差平方和来定义标准差 $s = \sqrt{\frac{\sum(x_{i} - \overset{―}{x})^{2}}{n - 1}}$。最小化过程使用多元微积分完成。斜率为：

$$\begin{array}{l} {b_{1} = \frac{s_{y} \cdot r}{s_{x}}} \end{array}$$(8.6)

其中 *r* 是相关系数，*s[x]* 和 *s[y]* 是标准差。标准差的比例性和正定性意味着直线斜率的符号与相关系数 *r* 的符号相同。此外，可以证明均值点 $(\overset{―}{x},\overset{―}{y})$ 总是在回归直线上。因此，回归直线的点斜式方程为：



$$\begin{array}{l} {y - \overset{―}{y} = b_{1}(x - \overset{―}{x})} \end{array}$$

$$\begin{array}{l} {y = \overset{―}{y} - b_{1}\overset{―}{x} + b_{1}x} \end{array}$$

因此，y 轴截距为

$$\begin{array}{l} {b_{0} = \overset{―}{y} - b_{1}\overset{―}{x}} \end{array}$$(8.7)

让我们用以下代码来演示这些公式：

```
 [ ]: x = mydata['WAIST']; y = mydata['WT'];
     xbar = np.mean(x); sx = np.std(x,ddof=1);
     ybar = np.mean(y); sy = np.std(y,ddof=1);
     r, pval = pearsonr(x,y); b1 = sy*r/sx; b0 = ybar-b1*xbar;
     print('y-intercept b0 = {:.4f} and slope b1 = {:.4f}'.format(b0,b1))
```

```
 y-intercept b0 = -44.0759 and slope b1 = 2.3731
```

根据上述代码，y 轴截距 `b[0]` = −44.08，斜率 `m` = `b[1]` = 2.37。因此，

$$\begin{array}{l} {\hat{y} = b_{0} + b_{1}x = - 44.08 + 2.37 \cdot x} \end{array}$$

或者用原始变量表示为

$$\begin{array}{l} {\hat{WT} = - 44.08 + 2.37 \cdot WAIST} \end{array}$$

斜率是上升量与水平变化量的比值；因此，这里 `WAIST` 每增加 1 厘米，预计 `WT` **平均**增加 2.37 磅。请注意，对于线性模型，**解释（自）变量** `WAIST` 解释**响应（因）变量** `WT` 这一点很重要，而对于相关性分析则不然。

让我们计算一个给定男子的残差，他的 `WAIST` 尺寸为 95 厘米，体重为 181 磅 - （数据点 (95, 181)）。

$$\begin{array}{l} {\hat{y} = - 44.08 + 2.37 \cdot 95 \approx 181.37} \end{array}$$

因此，残差为

$$\begin{array}{l} {e = y - \hat{y} = 181 - 181.37 = - 0.37 < 0} \end{array}$$

现在，对于另一个 `WAIST` 尺寸为 75 厘米、体重为 170 磅的男子，残差为正：

$$\begin{array}{l} {\hat{y} = - 44.08 + 2.37 \cdot 75 \approx 133.90} \end{array}$$

$$\begin{array}{l} {e = y - \hat{y} = 170 - 133.90 = 36.1 > 0} \end{array}$$

一般来说，如果预测值低于实际数据点（*低估*），则 `e = y - ŷ > 0` - 正残差。另一方面，如果预测值高于实际数据点（*高估*），则 `e = y - ŷ < 0` - 负残差。

### 8.2.1 最小二乘模型的假设

1.  **线性**。散点图必须具有线性趋势，相应的残差图应是随机的（无规律模式）。下面的模拟显示了数据中的这种线性趋势以及相应的随机残差图，没有任何模式（下图左侧），同时也显示了数据和残差中的非线性模式（下图右侧）。

    ```
     [ ]: n1 = 100; a = 10; b= 0.5; sig = 0.3;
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

    ![一个 2x2 的网格代表 4 个散点图。上方两个图显示了带有回归线的观测数据：左图描绘了 x 和 y 之间的线性关系，而右图显示了二次关系。下方两个图展示了残差：左图显示了线性模型的残差围绕零点分布，右图则显示了弯曲的残差模式，表明用线性模型拟合二次数据效果不佳。](img/ufig8_10.jpg)

2.  **残差正态性**。残差必须近似服从正态分布。通常，是那些影响很大的异常值违反了这一条件，并且可能完全使线性模型失效。我们稍后将更详细地讨论杠杆值的分类以及此类异常值的影响。下图显示了带有显著异常值的数据，这些异常值破坏了回归线中正确的线性趋势，并在下方的残差直方图中表现为极端的右偏异常值。

    ```
     [ ]: x2 = np.append(x, [2.1,2.2])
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

    ![散点图显示了一个拟合的线性回归线，其中变量 y 的范围从 8 到 20，x 的范围从-2 到 2，在 x 约等于 2、y 约等于 20 处有一个异常值。下方的图显示了残差的直方图，计数在 x 约等于 0 处达到峰值（接近 25），残差主要分布在-2 到 2 之间，有少数异常值超过 6。](img/ufig8_11.jpg)

3.  **方差齐性**。观测值关于最小二乘线的变异性应大致保持相同。下图显示了变异性增加（**漏斗模式**）的数据。

    ```
     [ ]: n1 = 100; a = 1; b= 0.5; sig = 1
     x2 = np.random.uniform(low=0, high=2, size=n1)
     y2 = a+ b*x2 + np.random.choice([-1,0,1], size=n1, \
           replace=True)*b*x2 + np.random.normal(loc=0.0, scale=0.1, size=n1)
     df = pd.DataFrame({'x':x2,'y':y2})
     fig, axs = plt.subplots(nrows=2); fig.set_figheight(7);
     fig.set_figwidth(7)
     sns.regplot(data=df,x='x',y='y',ax=axs[0]);
     sns.residplot(data=df,x='x',y='y',color='green',ax=axs[1])
    ```

    ```
     [ ]: <Axes: xlabel='x', ylabel='y'>
    ```

    ![散点图显示了 y 对 x 的关系，并拟合了一条线性回归线。y 值范围从 1 到 3，x 值范围从 0 到 2，点散布在线周围。y 对 x 的残差图显示残差范围从-1 到 1，点均匀分布在水平轴周围，表明没有明显的模式。](img/ufig8_12.jpg)

4.  **观测独立性**。观测值必须是独立的——一个不影响另一个。最小二乘线模型无法解释时间序列数据（时间上的连续观测，如几年的汽油价格或随时间变化的股票价格）。对于此类数据，有专门的时间序列分析技术。下图显示了具有振荡时间依赖性的数据（在线性趋势之上的季节性变化）。此外，可以使用 Durbin-Watson 检验来检查自相关性。它报告一个检验统计量，范围从 0 到 4，其中值为 2 表示没有自相关性。(0,2)范围对应正自相关（在时间序列数据中常见），(2,4)范围表示负自相关（在时间序列数据中较少见）。

    ```
     [ ]: n1 = 100; a = 1; b= 0.5; sig = 1
     x2 = np.random.uniform(low=0, high=2, size=n1)
     y2 = a+ b*x2 + b/3*np.sin(7*x2)+
                            np.random.normal(loc=0.0, scale=0.07, size=n1)
     df = pd.DataFrame({'x':x2,'y':y2})
     fig, axs = plt.subplots(nrows=2);
     fig.set_figheight(7); fig.set_figwidth(7)
     sns.regplot(data=df,x='x',y='y',ax=axs[0]);
     sns.residplot(data=df,x='x',y='y',color='green',ax=axs[1])
    ```

    ```
     [ ]: <Axes: xlabel='x', ylabel='y'>
    ```



![上方散点图显示了 y 对 x 的拟合回归线。y 值范围从 1 到 2.2，而 x 值范围从 0 到 2。数据点围绕回归线散布，略有聚集。下方是残差图，残差范围从-0.4 到 0.3，在 x 轴上呈现波浪形模式，表明 x 和 y 之间存在非线性关系。](img/ufig8_13.jpg)

### 8.2.2 回归系数的统计分析

假设数据集满足上述线性回归的所有假设，我们可以通过多种方式分析线性模型的拟合优度：相关性、斜率、方差分析（ANOVA）等。相关性分析已在上一节完成。

斜率假设检验：

*H*0 : *β*[1] = 0 - 斜率为零，无线性关系

*H*1 : *β*[1] ≠ 0 - 斜率非零，存在线性关系

斜率的标准误差为：

$$\begin{array}{l} {SE(b_{1}) = \sqrt{\frac{1}{n - 2}\frac{\sum\limits_{i = 1}^{n}(y_{i} - {\hat{y}}_{i})^{2}}{\sum\limits_{i = 1}^{n}(x_{i} - \overset{―}{x})^{2}}}} \end{array}$$(8.8)

WT 与 WAIST 的回归摘要见下表，图中显示了带有最佳拟合线的散点图。

```python
# import packages and libraries
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns
import statsmodels.api as sm; from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
mydata = pd.read_csv(url)   # save as mydata file
# mydata.head(10)
fig, ax = plt.subplots(); fig.set_size_inches(7.5, 5.5)
sns.regplot(data=mydata, x="WAIST", y="WT")

# fit simple linear regression model
linear_model = ols('WT ~ WAIST', data=mydata).fit()
print(linear_model.summary())
```

```
 OLS Regression Results
    ==============================================================================
    Dep. Variable:                     WT   R-squared:                       0.790
    Model:                            OLS   Adj. R-squared:                  0.785
    Method:                 Least Squares   F-statistic:                     143.1
    Date:                Fri, 19 Apr 2024   Prob (F-statistic):           1.87e-14
    Time:                        18:20:36   Log-Likelihood:                -155.84
    No. Observations:                  40   AIC:                             315.7
    Df Residuals:                      38   BIC:                             319.1
    Df Model:                           1
    Covariance Type:             nonrobust
    ==============================================================================
                     coef    std err          t      P>|t|      [0.025      0.975]
    ------------------------------------------------------------------------------
    Intercept    -44.0759     18.211     -2.420      0.020     -80.941      -7.210
    WAIST          2.3731      0.198     11.963      0.000       1.972       2.775
    ==============================================================================
    Omnibus:                        0.865   Durbin-Watson:                   2.231
    Prob(Omnibus):                  0.649   Jarque-Bera (JB):                0.930
    Skew:                           0.263   Prob(JB):                        0.628
    Kurtosis:                       2.469   Cond. No.                         866.
    ==============================================================================

    Notes:
    [1] Standard Errors assume that the covariance matrix of the errors is
        correctly specified.
```

![WT 对 WAIST 的散点图，WT 范围从 120 到 240，WAIST 范围从 75 到 110。数据点散布，显示出明显的正线性趋势，如拟合的回归线所示。回归线周围的阴影区域代表置信区间，说明了基于 WAIST 预测 WT 的不确定性范围。数据点总体上与回归线吻合良好。](img/ufig8_14.jpg)

```python
!pip install --quiet lmdiag   #
```

```python
plt.figure(figsize=(7.5,5.5))
import lmdiag
lmdiag.plot(linear_model);
```

![残差与拟合值的散点图显示出轻微的弯曲，表明可能存在非线性。正态 Q-Q 图将标准化残差与理论分位数进行比较，大部分点遵循对角线，但在极端值处有偏差。位置-尺度图将标准化残差与拟合值进行比较，显示出相对恒定的散布，有少量异常值。残差与杠杆图可视化了标准化残差与杠杆值，识别出如 36 和 39 等有影响力的点。](img/ufig8_15.jpg)

上述诊断图提供了极其重要的数据摘要。左上图是残差与拟合值图。此图检查残差是否具有非线性模式。如果你发现残差在水平线周围均匀散布，没有明显模式（如此例所示），这是一个很好的迹象，表明我们没有非线性关系。右上图显示了标准化残差与标准正态分布分位数的分位数-分位数（QQ）图。如果残差近似遵循一条直线（如此例所示），则残差的正态性假设成立。左下图是位置-尺度图。它检查残差是否在预测变量的范围内均匀分布——即等方差（同方差性）假设。左上图也显示了这一点，但此图更清晰地显示了可能的漏斗模式。此例显示该线周围点均匀（随机）分布，因此同方差性成立。右下图显示了残差与杠杆图。我们将在下一节更详细地讨论它。

表格的“Coef”部分给出了 y 轴截距、斜率和相应的统计分析。对于斜率：

$$\begin{array}{l} {t = \frac{(point\ estimate) - (null\ value)}{SE} = \frac{(b_{1} - 0)}{SE(b_{1})} \approx \frac{2.37}{0.2} \approx 11.96} \end{array}$$(8.9)

斜率的 t 分布，自由度为*d**f* = *n* − 2 = 40 − 2 = 38，产生了极低的**p 值 =** 1.87 ⋅ 10^(−14) < 0.05，因此可以拒绝斜率为零的零假设*β*[1] = 0（显著的线性模型）。还需注意，t 检验和 p 值与相关性假设检验完全相同。这并非偶然，因为在简单一元回归中，$b_{1} = \frac{s_{y}r}{s_{x}}$，即斜率与相关系数成正比。此外，斜率标准误差可用于定义置信区间：

$$\begin{array}{l} {(point\ estimate) \pm t_{df} \cdot SE = b_{1} \pm t_{n - 2} \cdot SE(b_{1}) =} \end{array}$$

$$\begin{array}{l} {2.37 \pm 2.024 \cdot 0.2 = (1.97,2.77)} \end{array}$$

此置信区间不包含 0，这再次证明斜率不为 0，线性模型是有效的。

代码输出还显示了对 y 轴截距*H*0: *β*[0] = 0 的类似统计分析，这很少使用（除非我们寻找直接比例关系）。它是输入为零时线性模型的输出，但*x* = 0 通常不切实际。例如，在我们的 WT 与 WAIST 示例中，WAIST = 0 不切实际，且得到的*b*[0] = −44.08 对应于负体重，这也没有意义。我们将在未来的章节中看到*b*[0]具有实际意义的其他示例。

### 8.2.3 杠杆与影响

通常，回归中的异常值是远离回归线的观测值。然而，必须研究此类异常值的杠杆和影响。



1.  **杠杆率**。在数据云中水平方向远离中心（均值）的点对回归线的拉力更强——即高杠杆点，因此杠杆率衡量的是预测变量的极端程度。高杠杆点是指其 x 值极端到*可能*显著改变拟合模型中斜率或趋势的观测值。一个异常值可能具有高杠杆率或低杠杆率。

    杠杆率的计算公式为

    $$\begin{array}{l} {h_{i} = \frac{1}{n} + \frac{(x_{i} - \overset{―}{x})^{2}}{s_{x}^{2}}} \end{array}$$

    其中 *n* 是 (*x*, *y*) 配对的样本量，*x[i]* 是特定点的 x 坐标，$\overset{―}{x}$ 是所有 *x* 的均值，*s*[*x*]² 是 *x* 的方差。

    通常 1/*n* ≤ *h*[*i*] ≤ 1。如果模型中有 *p* 个自变量，杠杆率的均值为 (*p* + 1)/*n*（对于简单回归 *p* = 1，因此是 2/*n*）。一个经验法则（Steven's）是，大于该均值 3 倍的值被认为是大的。

2.  **影响力**。具有高杠杆率且显著影响回归线的观测值具有影响力。影响力的标准度量是库克距离，它估计从模型中删除第 *i* 个观测值的影响大小。库克距离是在具有 *p* 个解释变量（预测变量）的多元回归的更一般背景下定义的，在我们的情况下 *p* = 1。

    设：

    *ŷ*[*j*] = 使用所有 *n* 个观测值拟合的模型中，观测值 *j* 的预测均值响应。

    *ŷ*[*j*]^((−*i*)) = 不使用第 i 个观测值拟合的相同响应。

    *s[e]* = 残差标准误。则库克距离为：

    $$\begin{array}{l} {D_{i} = \frac{\sum\limits_{j = 1}^{n}({\hat{y}}_{j} - {\hat{y}}_{j}^{( - i)})^{2}}{(p + 1)s_{e}^{2}}} \end{array}$$(8.10)

    显示库克距离（以 0.5、1 等水平的虚线等高线表示）的残差与杠杆率诊断图说明了杠杆率与影响力之间的相互作用。下图显示了向原始数据添加一个点（大正方形）对散点图和残差与杠杆率图的影响。具有高影响力的点会穿过库克距离等高线，如下方右图所示。

![三行两列图：左列显示 y 对 x 的散点图及拟合的回归线。偏差包括一个突出的红色方形异常值，位于回归线上方或下方。右列包含带有库克距离等高线的残差与杠杆率图。标记了如 11、8 和 10 等有影响力的点，突出了杠杆率和残差行为。](img/ufig8_16.jpg)

在上图的顶部图中，附加点的杠杆率较低，因为其预测值接近 $\overline{x}$。它的加入仅略微改变了原始线的 y 截距，而没有改变斜率，因此其影响力非常低，如右上图所示，没有点穿过库克距离 0.5 的水平线。在中间图中，附加点远离原始观测值的均值，因此具有高杠杆率。然而，它与不包含该点拟合的回归线模型非常吻合。它的加入对回归线的改变非常小，因此影响力仍然很低，没有穿过库克距离 0.5 的水平线。最后，在底部图中，附加点远离原始观测值，具有高杠杆率。然而，这次它的加入通过顺时针旋转显著改变了回归线，因此具有非常高的影响力，并穿过了库克距离 0.5 和 1 的等高线。

### 8.2.4 回归方差分析

接下来，我们介绍回归的方差分析（ANOVA）。它在比较多个均值的背景下研究得更为详细，但它也能阐明回归线的拟合优度。假设有一组观测值（未在下图中显示）产生了回归线 *ŷ* = 9 + 1.5*x*。为保持图形清晰，仅关注一个数据点 (2, 15)。此外，响应变量的总体均值为 $\overset{―}{y} = 10$。

```python
 [ ]: import matplotlib.pyplot as plt
      fig, ax = plt.subplots(figsize=(6,3))
      ax.axline((0, 9), slope=1.5, color='blue', label='regression line')
      ax.set_xlim(0, 3); ax.set_ylim(8, 16)
      ax.axline((0, 10), slope=0, color='black', label='mean line')
      ax.plot(2, 15, 'bo', label='data point')
      plt.plot([2,2], [10,12], 'blue', linestyle="--", label='explained deviation')
      plt.plot([2,2], [12,15], 'red', linestyle="--", label='residual')
      ax.legend()
```

```
 [ ]: <matplotlib.legend.Legend at 0x7e0530f2cdf0>
```

![一个线性回归场景显示了一条回归线和一条均值线。在 x 等于 2.0、y 等于 14.0 处标记了一个蓝色数据点。观测值与预测值之间的残差差异由红色虚线表示，而从均值到预测值的解释偏差差异由蓝色虚线表示。](img/ufig8_17.jpg)

数据点 (2, 15) 相对于总体响应均值的总垂直偏差为 $y_{i} - \overset{―}{y} = 15 - 10 = 5$。它可以分解为两个偏差之和：

$$\begin{array}{l} {(总偏差) = (解释偏差) + (未解释偏差\ (残差))} \end{array}$$

$$\begin{array}{l} {y_{i} - \overset{―}{y} = ({\hat{y}}_{i} - \overset{―}{y}) + (y_{i} - {\hat{y}}_{i})} \end{array}$$

$$\begin{array}{l} {5 = 2 + 3} \end{array}$$

与往常一样，偏差有正有负，在求和时会相互抵消，因此考虑偏差的平方。总平方和可以分解为：

$$\begin{array}{l} {SST(总) = SSR(解释\ 或\ 回归) + SSE(残差\ 或\ 误差)} \end{array}$$

$$\begin{array}{l} {\sum\limits_{i = 1}^{n}(y_{i} - \overset{―}{y})^{2} = \sum\limits_{i = 1}^{n}({\hat{y}}_{i} - \overset{―}{y})^{2} + \sum\limits_{i = 1}^{n}(y_{i} - {\hat{y}}_{i})^{2}} \end{array}$$

ANOVA 结果最好用下表表示，显示了自由度、平方和、平均平方偏差（平方和除以相应的自由度）、平均偏差的 F 比率以及相应的 p 值。

```python
 [ ]: sm.stats.anova_lm(linear_model)
```

```
 [ ]:                 df          sum sq        mean sq           F          PR(>F)
        WAIST       1.0   21360.114243   21360.114243   143.115189   1.871685e-14
        Residual   38.0    5671.545757     149.251204          NaN            NaN
```

对于只有一个解释变量的**简单回归**，F 检验（*F* = *t*²，即 143.12 ≈ 11.96²）和 p 值与斜率假设 t 检验相同。因此，这再次证实了线性模型的有效性。对于多元回归则不然，其中 F 检验提供整体显著性，而每个变量都有自己的 t 检验。此外，ANOVA 中的平均残差平方和 $MME = \frac{1}{df}\sum\limits_{i = 1}^{n}(y_{i} - {\hat{y}}_{i})^{2}$ 可用于计算

$$\begin{array}{l} {残差标准误 = \sqrt{MME} = \sqrt{\frac{1}{df}\sum\limits_{i = 1}^{n}(y_{i} - {\hat{y}}_{i})^{2}}} \end{array}$$(8.11)

对于 WT vs. WAIST，残差标准误为 $\sqrt{149.30} = 12.22$。

在介绍相关性时，定义了**决定系数** *r*²，它衡量线性模型解释的响应变量变异的比例。更准确地说：

$$\begin{array}{l} {r^{2} = \frac{SSR}{SST} = \frac{21360.1}{21360.1 + 5671} = 0.79019} \end{array}$$(8.12)

这是 ANOVA 中解释变异与总变异的比率。它正是我们之前得到的 *r*²。

### 8.2.5 线性模型预测



如果线性模型适用于该数据，则可用于预测给定解释变量的响应值。然而，这只是一个点估计，而我们需要的是置信区间。实际上，预测存在两种不同的置信区间。

## 个体响应值的置信区间。

首先，假设我们考虑一个特定的男性（约翰），其腰围（WAIST）为 81 厘米。对于我们的体重（WT）与腰围（WAIST）模型，通过将 81 代入回归直线方程，即可求得最小二乘线预测的体重：

$$\begin{array}{l} {y^{\ast} = b_{0} + b_{1} \cdot x^{\ast} = - 44.08 + 2.37 \cdot 81 = 148.14} \end{array}$$

该回归模型基于一个特定的 *n* = 40 男性的样本，对于不同的样本会略有不同。样本变异可以通过置信区间来量化。

$$\begin{array}{l} {(点估计) \pm t_{df} \cdot SE = y^{\ast} \pm t_{df} \cdot SE} \end{array}$$(8.13)

标准误公式为

$$\begin{array}{l} {SE = \sqrt{s_{e}^{2} + \frac{s_{e}^{2}}{n} + SE(b_{1})^{2}(x^{\ast} - \overset{―}{x})^{2}}} \end{array}$$(8.14)

其中 `s[e]` 是残差标准误，`SE(b[1])` 是斜率标准误。`s[e]²` 项解释了所有残差之间的变异，而 $\frac{s_{e}^{2}}{n}$ 解释了 `y^*` 特定残差的变异。任何线性回归模型都锚定在均值点 $(\overset{―}{x},\overset{―}{y})$。随着给定的 `x^*` 远离均值 $\overset{―}{x}$，项 $SE(b_{1})^{2}(x^{\ast} - \overset{―}{x})^{2}$ 变大，标准误增加，从而产生更宽的置信区间。对于我们的示例：

```
 [ ]: xs = 81; b = linear_model.params; ys = b[0] + b[1]*xs;
     se = np.sqrt(linear_model.scale); SE1 = linear_model.bse['WAIST'];
     n = mydata.shape[0]; xbar = np.mean(mydata['WAIST']);
     print('xs = {:.3f}, ys = {:.3f}, se = {:.3f}, SE1 = {:.3f}, \
     n = {:d}, xbar = {:.3f}'.format(xs,ys,se,SE1,n,xbar))
     SEobs = np.sqrt(se**2 + se**2/n + SE1**2*(xs-xbar)**2);
     from scipy.stats import t; tf = t.ppf(0.975,df=n-2);
     print('SEobs = {:.3f}, tf = {:.3f}'.format(SEobs, tf))
     CIobsL = ys-tf*SEobs; CIobsR = ys+tf*SEobs;
     print('Confidence interval for the observation:')
     print('(CIobsL, CIobsR) = ({:.3f},{:.3f})'.format(CIobsL,CIobsR))
```

```
 xs = 81.000, ys = 148.143, se = 12.217, SE1 = 0.198, n = 40, xbar = 91.285
    SEobs = 12.536, tf = 2.024
    Confidence interval for the observation:
    (CIobsL, CIobsR) = (122.766,173.520)
```

$$\begin{array}{l} {SE = \sqrt{12.22^{2} + \frac{12.22^{2}}{40} + 0.198^{2}(81 - 91.28)^{2}} = 12.54} \end{array}$$

$$\begin{array}{l} {CI = 148.14 \pm 2.024 \cdot 12.54 = (122.77,173.52)} \end{array}$$

## 均值响应值的置信区间。

均值比个体测量值更具可预测性（基于中心极限定理），因此在预测腰围 81 厘米男性的*平均*体重时，我们可以预期一个更小的标准误 SE：

$$\begin{array}{l} {SE = \sqrt{\frac{s_{e}^{2}}{n} + SE(b_{1})^{2}(x^{\ast} - \overset{―}{x})^{2}}} \end{array}$$(8.15)

它与个体预测的公式几乎相同，只是没有 `s[e]²` 项，该项解释了所有残差之间的变异。

```
 [ ]: SEmean = np.sqrt(se**2/n + SE1**2*(xs-xbar)**2);
     print('SEmean = {:.3f}, tf = {:.3f}'.format(SEmean, tf))
     CImeanL = ys-tf*SEmean; CImeanR = ys+tf*SEmean;
     print('Confidence interval for the mean (regression line):')
     print('(CImeanL, CImeanR) = ({:.3f},{:.3f})'.format(CImeanL,CImeanR))
```

```
 SEmean = 2.810, tf = 2.024
    Confidence interval for the mean (regression line):
    (CImeanL, CImeanR) = (142.455,153.831)
```

个体预测置信区间和均值预测置信区间实际上都是通过单个命令计算的：

```
 [ ]: predictions = linear_model.get_prediction(pd.DataFrame({'WAIST':[xs]}))
     predictions.summary_frame(alpha=0.05)
```

```
 [ ]:             mean    mean se mean ci lower mean ci upper obs ci lower \
       0   148.142956   2.809571    142.455278     153.830635    122.765668

           obs ci upper
       0     173.520245
```

事实上，我们可以一次性计算多个值的预测区间，如下方代码所示：

```
 [ ]: xs =np.linspace(80, 95, num=16)
     predictions = linear_model.get_prediction(pd.DataFrame({'WAIST':xs}))
     df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
     df.insert(loc=0, column='xs', value=xs); df
```

```
 [ ]:           xs         mean    mean_se mean_ci_lower mean_ci_upper obs_ci_lower \
       0    80.0   145.769885   2.956763    139.784230     151.755539    120.324156
       1    81.0   148.142956   2.809571    142.455278     153.830635    122.765668
       2    82.0   150.516028   2.669012    145.112896     155.919160    125.200995
       3    83.0   152.889100   2.536190    147.754852     158.023348    127.630091
       4    84.0   155.262172   2.412383    150.378558     160.145786    130.052913
       5    85.0   157.635244   2.299048    152.981064     162.289423    132.469425
       6    86.0   160.008316   2.197806    155.559090     164.457541    134.879593
       7    87.0   162.381387   2.110398    158.109110     166.653665    137.283391
       8    88.0   164.754459   2.038604    160.627521     168.881397    139.680794
       9    89.0   167.127531   1.984120    163.110890     171.144171    142.071784
       10   90.0   169.500603   1.948398    165.556277     173.444928    144.456347
       11   91.0   171.873675   1.932479    167.961575     175.785774    146.834473
       12   92.0   174.246746   1.936852    170.325794     178.167699    149.206161
       13   93.0   176.619818   1.961381    172.649210     180.590426    151.571409
       14   94.0   178.992890   2.005326    174.933320     183.052460    153.930225
       15   95.0   181.365962   2.067449    177.180629     185.551294    156.282619

            obs_ci_upper
       0      171.215614
       1      173.520245
       2      175.831061
       3      178.148110
       4      180.471431
       5      182.801063
       6      185.137038
       7      187.479384
       8      189.828124
       9      192.183278
       10     194.544859
       11     196.912876
       12     199.287332
       13     201.668227
       14     204.055555
       15     206.449304
```

下图显示了围绕回归线的均值预测的 95%置信区间和个体预测（宽得多）的 95%置信区间。随着点远离均值 $\overset{―}{x}$，置信区间变得越来越宽。

```
 [ ]: alpha = 0.05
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
     plt.xlabel('WAIST'); plt.ylabel('WT'); plt.legend()
     plt.show()
```



```
基于模型的预测：

    :
              mean    mean se mean ci lower mean ci upper obs ci lower \
    0   134.379140   3.729878    126.828396     141.929884    108.520470
    1   135.328369   3.662232    127.914568     142.742170    109.509354
    2   135.565676   3.645394    128.185962     142.945390    109.756429
    3   138.650669   3.429421    131.708169     145.593169    112.963019
    4   141.261048   3.251448    134.678836     147.843260    115.668421

        obs ci upper
    0     160.237810
    1     161.147383
    2     161.374923
    3     164.338319
    4     166.853676
```

![散点图展示了 x 轴上的腰围与 y 轴上的体重之间的关系，并拟合了一条线性回归线。回归线周围的置信区间以橙色高亮显示，更宽的预测区间以蓝色阴影表示。观测数据点用黑色十字标记。](img/ufig8_18.jpg)

## 8.3 线性模型示例

**示例**

研究以下关于寿命与吸烟的数据的相关性和回归关系。预测几个典型值。

```python
# import packages and libraries
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/LongevSmoke.csv"

mydata = pd.read_csv(url)   # save as mydata file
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
 Packs   Longevity
    0       0          80
    1       0          70
    2       0          75
    3       0          77
    4       1          72
    5       1          70
    6       1          69
    7       2          68
    8       2          65
    9       2          70

    Pearson corelation:
    PearsonRResult(statistic=-0.8882477180477968, pvalue=4.323033187879979e-06)

                             OLS Regression Results
    ===============================================================================
    Dep. Variable:               Longevity     R-squared:                    0.789
    Model:                             OLS    Adj. R-squared:               0.774
    Method:                  Least Squares     F-statistic:                  52.35
    Date:                 Fri, 19 Apr 2024     Prob (F-statistic):        4.32e-06
    Time:                         19:49:34     Log-Likelihood:              -40.467
    No. Observations:                   16     AIC:                          84.93
    Df Residuals:                       14     BIC:                          86.48
    Df Model:                            1
    Covariance Type:              nonrobust
    ===============================================================================
                      coef    std err            t      P>|t|      [0.025   0.975]
    ------------------------------------------------------------------------------
    Intercept      75.3889      1.325       56.915       0.000      72.548   78.230
    Packs          -4.0407      0.558      -7.235        0.000      -5.239   -2.843
    ===============================================================================
    Omnibus:                          0.268    Durbin-Watson:                1.911
    Prob(Omnibus):                    0.875    Jarque-Bera (JB):             0.439
    Skew:                             0.090    Prob(JB):                     0.803
    Kurtosis:                         2.209   Cond. No.                     4.33
    ===============================================================================

    Notes:
    [1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

    p-values::
     Intercept     5.735547e-18
    Packs        4.323033e-06
    dtype: float64

    /usr/local/lib/python3.10/dist-packages/scipy/stats/ stats py.py:1806:
    UserWarning: kurtosistest only valid for n>=20 ... continuing anyway, n=16
      warnings.warn("kurtosistest only valid for n>=20 ... continuing "
```

![散点图展示了 x 轴上每天吸烟包数与 y 轴上以年计的寿命之间的关系。图中描绘了一条负线性关系的回归线，阴影区域表示回归线周围的置信区间，显示了估计的不确定性。数据点代表个体，趋势表明吸烟增加与寿命减少相关。](img/ufig8_19.jpg)

```python
plt.figure(figsize=(7,5))
import lmdiag
lmdiag.plot(linear_model);
```

![四个线性回归模型假设诊断图。残差与拟合值图显示残差围绕零随机分布，表明随机性，但有轻微弯曲。正态 Q-Q 图将残差与正态分布进行比较，除了一些异常值外，大多数点遵循对角线。尺度-位置图显示标准化残差在拟合值上均匀分布，有轻微偏差。残差与杠杆图识别出影响模型拟合的高杠杆点，由库克距离标记。](img/ufig8_20.jpg)

基于上述诊断图和带有回归线的数据图，我们得出以下结论。回归的假设：线性趋势（残差无模式）、残差正态性（QQ 图）、方差恒定（无漏斗模式）、观测独立（无时间序列，Durbin-Watson 接近 2）均得到满足。残差与杠杆图中没有任何点超过库克距离的水平曲线。因此，线性模型是适用的。

相关系数 `r` = −0.888 表明存在强负相关。

相关性假设检验：

1.  H0: `ρ` = 0 无线性相关

2.  H1: `ρ` ≠ 0 存在线性相关。

t 检验给出 `t` = −7.24，对应的 p 值 = 4.3230332 ⋅ 10^(−6) < 0.05，因此拒绝 H0，存在显著的线性相关。

`r`² = 0.789；因此，该线性模型解释了寿命变异的 78.9%（决定系数）。

斜率 `b[1]` = −4.04；因此，每天每多吸一包烟，平均寿命减少 4.04 年。斜率的假设检验：

1.  H0: `β[1]` = 0 斜率为零，无线性关系

2.  H1: `β[1]` ≠ 0 斜率非零，存在线性关系

相同的 t 检验 `t` = −7.24 和 p 值 = 4.3230332 ⋅ 10^(−6) < 0.05 导致拒绝 H0；因此存在显著的线性关系。

斜率的 95%置信区间（−5.24, −2.84）不包含 0，这进一步表明斜率非零。

y 截距 `b[0]` = 75.39 具有实际意义，不同于大多数其他问题。它是非吸烟者（每天吸烟包数等于 0）的预期寿命值。

因此，已通过多种方式表明线性模型 `ŷ = 75.39 − 4.04 ⋅ x` 或 `$\hat{Longevity} = 75.39 - 4.04 \cdot Packs$` 适用于这些数据，因此可用于预测。下面的代码给出了拟合的预测值以及单个预测置信区间和更窄的均值置信区间。

```python
xs =np.linspace(0, 7, num=8)
predictions = linear_model.get_prediction(pd.DataFrame({'Packs':xs}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df.insert(loc=0, column='xs', value=xs); df
```



```
 [ ]:        xs        mean    mean_se mean_ci_lower mean_ci_upper obs_ci_lower \
       0   0.0   75.388889   1.324591     72.547924      78.229854     67.872401
       1   1.0   71.348148   0.946977     69.317084      73.379212     64.098892
       2   2.0   67.307407   0.814142     65.561247      69.053568     60.132759
       3   3.0   63.266667   1.026024     61.066064      65.467269     55.968095
       4   4.0   59.225926   1.437519     56.142755      62.309097     51.614589
       5   5.0   55.185185   1.924586     51.057358      59.313012     47.094113
       6   6.0   51.144444   2.442425     45.905963      56.382926     42.434210
       7   7.0   47.103704   2.975010     40.722941      53.484466     37.662272

           obs_ci_upper
       0      82.905376
       1      78.597405
       2      74.482056
       3      70.565239
       4      66.837262
       5      63.276258
       6      59.854679
       7      56.545135
```

我们也可以计算一个略超出数据集范围的特定值的残差（合理的外推），以及典型的残差误差（残差标准误 `s[e]`）。

```
 [ ]: xs = 5; yexact = 60; b = linear_model.params; ys = b[0] + b[1]*xs;
     print('xs = {:.3f}, ys = {:.3f}, yexact = {:.3f}, residual = {:.3f}'.
           format(xs,ys,yexact,yexact-ys))
     se = np.sqrt(linear_model.scale);
     print('Residual standard error = se = {:.3f}'.format(se))
```

```
 xs = 5.000, ys = 55.185, yexact = 60.000, residual = 4.815
    Residual standard error = se = 3.245
```

## 示例

考虑 MHEALTH 文件中 WT（体重）与 CHOL（胆固醇）水平的相关性和回归分析。如果线性模型拟合良好，预测几个典型值。

```
 [ ]: # 导入包和库
     import numpy as np; import pandas as pd
     import matplotlib.pyplot as plt; import seaborn as sns;
     import statsmodels.api as sm; from scipy.stats import pearsonr
     from statsmodels.formula.api import ols

     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MHEALTH.csv"
     mydata = pd.read_csv(url)   # 保存为 mydata 文件
     sns.regplot(data=mydata,x='CHOL',y='WT')

     r = pearsonr(mydata['CHOL'],mydata['WT']);
     print("\nPearson corelation:")
     print(r,'\n')

     # 拟合简单线性回归模型
     linear_model = ols('WT ~ CHOL', data=mydata).fit()
     print(linear_model.summary())
     print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

```
 Pearson corelation:
    PearsonRResult(statistic=-0.025909074093860555, pvalue=0.8739101443884549)

                                  OLS Regression Results
    ==============================================================================
    Dep. Variable:                     WT   R-squared:                       0.001
    Model:                            OLS   Adj. R-squared:                 -0.026
    Method:                 Least Squares   F-statistic:                   0.02553
    Date:                Fri, 19 Apr 2024   Prob (F-statistic):              0.874
    Time:                        19:50:06   Log-Likelihood:                -187.06
    No. Observations:                  40   AIC:                             378.1
    Df Residuals:                      38   BIC:                             381.5
    Df Model:                           1
    Covariance Type:             nonrobust
    ==============================================================================
                     coef    std err          t      P>|t|      [0.025  0.975]
    ------------------------------------------------------------------------------
    Intercept    173.4719      7.146     24.274      0.000     159.005 187.939
    CHOL          -0.0023      0.015     -0.160      0.874      -0.032   0.027
    ==============================================================================
    Omnibus:                        0.927   Durbin-Watson:                   0.499
    Prob(Omnibus):                  0.629   Jarque-Bera (JB):                0.902
    Skew:                           0.332   Prob(JB):                        0.637
    Kurtosis:                       2.684   Cond. No.                         830.
    ==============================================================================

    Notes:
    [1] Standard Errors assume that the covariance matrix of the errors is
     correctly

    specified.

    p-values::
     Intercept     9.702267e-25
    CHOL         8.739101e-01
    dtype: float64
```

![散点图表示了横轴上的胆固醇水平与纵轴上的体重之间的关系。回归线几乎平坦，表明两个变量之间没有显著的线性关系。阴影区域代表回归线周围的置信区间，指示了预测关系的不确定性。数据点分布广泛，显示了不同胆固醇水平下体重的变异性。](img/ufig8_21.jpg)

```
 [ ]: plt.figure(figsize=(7,5))
     import lmdiag
     lmdiag.plot(linear_model);
```

![回归模型的四个诊断图。残差与拟合值图显示残差围绕零点散布，潜在的异常值标记为 2、31 和 39。正态 Q-Q 图表明残差基本符合理论分位数，但在极端值处有些偏差。尺度-位置图显示标准化残差随拟合值增加而略有上升。残差与杠杆图突出了第 31 和 39 点具有影响力，并显示了库克距离线。](img/ufig8_22.jpg)

最重要的是，如上图所示的数据和回归线所示，*没有*线性趋势。此外，根据上述诊断图，残差的正态性（QQ 图）大致满足。恒定方差性似乎不满足；存在漏斗形模式。独立观测（非时间序列，尽管 Durbin-Watson 值略低于 2，表明存在一些自相关）似乎满足。残差与杠杆图也未显示极端行为。由于没有线性趋势，没有理由继续；然而，我们继续探究以了解每个检验如何失败。

相关系数 `r = -0.026` 意味着几乎没有相关性。相关性假设检验：

1.  H0: `ρ = 0` 无线性相关

2.  H1: `ρ ≠ 0` 存在线性相关。

t 检验给出 `t = -0.16`，对应的 `p-value = 0.8739101 > 0.05`，因此不能拒绝 H0，不存在显著的线性相关。

决定系数 `r² = 0.00067`；因此，WT 中只有 0.067% 的变异可由与 CHOL 的这种线性关系解释（决定系数）。

斜率的假设检验：

1.  H0: `β[1] = 0` 斜率为零，无线性关系

2.  H1: `β[1] ≠ 0` 斜率非零，存在线性关系。

相同的 t 检验 `t = -0.16` 和对应的 `p-value = 0.8739101 > 0.05` 再次告诉我们不要拒绝 H0；因此不存在显著的线性关系。此外，ANOVA 检验给出 `F = 0.026`，p 值相同，再次确认了我们的结论。斜率的 95% 置信区间为 (-0.03, 0.03)，包含 0——这再次表明斜率不显著。

由于此线性模型不适用，*不应用于预测*。

## 示例

研究 HELPrct 物质滥用者数据中抑郁评分 `cesd` 与心理健康评分 `mcs` 的相关性和回归。预测几个典型值。




# 导入包和库

```python
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file
# print(mydata.head(10))
sns.regplot(data=mydata,x='mcs',y='cesd')

r = pearsonr(mydata['mcs'],mydata['cesd']);
print("\nPearson corelation:")
print(r,'\n')

# fit simple linear regression model
linear_model = ols('cesd ~ mcs', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

```
 Pearson corelation:
    PearsonRResult(statistic=-0.6819239139610712, pvalue=3.0189415357078893e-63)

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
    Covariance Type:             nonrobust
    ==============================================================================
                     coef    std err          t      P>|t|      [0.025      0.975]
    ------------------------------------------------------------------------------
    Intercept     53.9022      1.147     46.984      0.000      51.648      56.157
    mcs           -0.6647      0.034    -19.800      0.000      -0.731      -0.599
    ==============================================================================
    Omnibus:                        0.768   Durbin-Watson:                   2.001
    Prob(Omnibus):                  0.681   Jarque-Bera (JB):                0.847
    Skew:                          -0.025   Prob(JB):                        0.655
    Kurtosis:                       2.794   Cond. No.                         91.1
    ==============================================================================

    Notes:
    [1] Standard Errors assume that the covariance matrix of the errors is
    correctly specified.

    p-values::
    Intercept     7.491255e-176
    mcs           3.018942e-63
    dtype: float64
```

![水平轴上的 mcs 与垂直轴上的 cesd 之间存在负线性关系，图中包含一条拟合回归线和阴影置信区间。当 mcs 从 10 增加到 60 时，cesd 从大约 60 下降到 10，数据点散布在回归线周围。](img/ufig8_23.jpg)

```python
plt.figure(figsize=(8,6))
import lmdiag
lmdiag.plot(linear_model);
```

![残差诊断图包含四个面板：残差与拟合值图，显示残差围绕水平轴散布，无明显模式；正态 Q-Q 图，点紧密跟随对角线，表明正态性；尺度-位置图，标准化残差显示轻微弯曲；残差与杠杆图，显示大多数点集中在低杠杆区域，有几个离群点被标记。](img/ufig8_24.jpg)

根据诊断图和带有回归线的数据图，可以得出以下结论。回归的假设：线性趋势（残差无模式）、残差正态性（QQ 图）、方差恒定（无漏斗模式）和观测独立（无时间序列）均得到满足。在残差与杠杆图中，没有点超过库克距离等高线（它们甚至不可见）；因此，没有观测值具有过大的影响力。因此，线性模型是适用的。

皮尔逊相关系数 `r` = -0.682 对应于中等程度的负相关。

相关性假设检验：

1.  H0: `ρ` = 0 - 无线性相关

2.  H1: `ρ` ≠ 0 - 存在线性相关

t 检验得到 `t` = -19.8，对应的 `p-value` ≈ 0 < 0.05；因此，可以拒绝 H0，即存在显著的线性相关。

变异系数为 `r²` = 0.465；因此，`cesd` 中 46.5%的变异可由其与 `mcs` 的这种线性关系解释（决定系数）。

斜率 `b[1]` = -0.665，因此，`mcs` 分数每增加一分，抑郁分数 `cesd` *平均*减少 0.665。斜率的假设检验：

1.  H0: `β[1]` = 0 - 斜率为零，无线性关系

2.  H1: `β[1]` ≠ 0 - 斜率非零，存在线性关系。

相同的 t 检验 `t` = -19.8 和 `p-value` ≈ 0 < 0.05 导致拒绝 H0，即存在显著的线性关系。

斜率的 95%置信区间 (-0.73, -0.6) 不包含 0，这再次表明斜率非零。

在通过多种方式确认线性模型 `ŷ = 53.90 − 0.665 ⋅ x` 是合适的之后，让我们用它进行预测：

```python
xs =np.linspace(10, 70, num=7)
predictions = linear_model.get_prediction(pd.DataFrame({'mcs':xs}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df.insert(loc=0, column='xs', value=xs); df
```

```
          xs        mean    mean se mean ci lower mean ci upper obs ci lower \
       0   10.0   47.255498   0.845510     45.593869      48.917127     29.170530
       1   20.0   40.608808   0.582251     39.464547      41.753070     22.564019
       2   30.0   33.962118   0.434203     33.108806      34.815430     15.933441
       3   40.0   27.315428   0.513260     26.306751      28.324106      9.278730
       4   50.0   20.668738   0.750817     19.193204      22.144273      2.599918
       5   60.0   14.022048   1.043746     11.970840      16.073257     -4.102866
       6   70.0    7.375358   1.356640       4.709239     10.041478    -10.829401

           obs ci upper
       0      65.340466
       1      58.653597
       2      51.990796
       3      45.352127
       4      38.737559
       5      32.146963
       6      25.580118
```

上面的输出显示了更精确的均值预测和更宽的个体预测。

我们还可以计算一个略超出数据集范围的特定值的残差（合理的外推）。使用此线性模型的典型残差误差由下面计算的残差标准误差 `s[e]` 给出。

```python
xs = 70; yexact = 12; b = linear_model.params; ys = b[0] + b[1]*xs;
print('xs = {:.3f}, ys = {:.3f}, yexact = {:.3f}, residual = {:.3f}'.
       format(xs,ys,yexact,yexact-ys))
se = np.sqrt(linear_model.scale);
print('Residual standard error = se = {:.3f}'.format(se))
```

```
 xs = 70.000, ys = 7.375, yexact = 12.000, residual = 4.625
    Residual standard error = se = 9.164
```

## 示例

研究特定股票收益率与标准普尔 500 股票平均指数的相关性和回归关系。预测几个典型值。





# 导入包和库

```python
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

mydata = pd.DataFrame({'ReturnsABC':[0.11, 0.06, -0.08, 0.12, 0.07, 0.08,
                                     -0.10, 0.09, 0.06, -0.08, 0.04, 0.11,
                                     -0.12, -0.02, 0.03, -0.06, -0.10, -0.01],

                       'Returns500':[0.20, 0.18, -0.14, 0.18, 0.13, 0.12,
                                     -0.20, 0.14, 0.13, -0.17, 0.04, 0.14,
                                     -0.15, 0.05, 0.04, -0.07, -0.08, -0.02]})

#mydata = pd.read_csv(url)   # save as mydata file
print(mydata.head(10))
sns.regplot(data=mydata,x='Returns500',y='ReturnsABC')

r = pearsonr(mydata['ReturnsABC'],mydata['Returns500']);
print("\nPearson corelation:")
print(r,'\n')

# fit simple linear regression model
linear_model = ols('ReturnsABC~Returns500', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

```
 ReturnsABC   Returns500
    0         0.11         0.20
    1         0.06         0.18
    2        -0.08        -0.14
    3         0.12         0.18
    4         0.07         0.13
    5         0.08         0.12
    6        -0.10        -0.20
    7         0.09         0.14
    8         0.06         0.13
    9        -0.08        -0.17

    Pearson corelation:
    PearsonRResult(statistic=0.9535123202590954, pvalue=9.475962314785722e-10)

    /usr/local/lib/python3.10/dist-packages/scipy/stats/ stats py.py:1806:
    UserWarning: kurtosistest only valid for n>=20 ... continuing anyway, n=18
      warnings.warn("kurtosistest only valid for n>=20 ... continuing "

                                OLS Regression Results
    ==============================================================================
    Dep. Variable:             ReturnsABC   R-squared:                       0.909
    Model:                            OLS   Adj. R-squared:                  0.904
    Method:                 Least Squares   F-statistic:                     160.2
    Date:                Fri, 19 Apr 2024   Prob (F-statistic):           9.48e-10
    Time:                        19:50:57   Log-Likelihood:                 41.390
    No. Observations:                  18   AIC:                            -78.78
    Df Residuals:                      16   BIC:                            -77.00
    Df Model:                           1
    Covariance Type:            nonrobust
    ==============================================================================
                      coef    std err          t      P>|t|   [0.025      0.975]
    ------------------------------------------------------------------------------
    Intercept      -0.0059      0.006     -0.952      0.355   -0.019       0.007
    Returns500      0.5894      0.047     12.656      0.000    0.491       0.688
    ==============================================================================
    Omnibus:                        2.225   Durbin-Watson:                   1.754
    Prob(Omnibus):                  0.329   Jarque-Bera (JB):                1.801
    Skew:                          -0.679   Prob(JB):                        0.406
    Kurtosis:                       2.254   Cond. No.                         7.68
    ==============================================================================

    Notes:
    [1] Standard Errors assume that the covariance matrix of the errors is
    correctly

    specified.

    p-values::
     Intercept      3.552459e-01
    Returns500     9.475962e-10
    dtype: float64
```

![散点图比较了纵轴上的 Returns ABC 和横轴上的 Returns 500。通过数据点拟合了一条带有置信区间的线性回归线，表明变量之间存在正相关关系。数据点分散在回归线周围，在 Returns 500 的整个范围内可见残差变异性。置信区间在 x 轴的两端略有加宽。](img/ufig8_25.jpg)

```python
plt.figure(figsize=(7,5))
import lmdiag
lmdiag.plot(linear_model);
```

![诊断图网格包括四个面板：残差与拟合值、正态 Q-Q 图、尺度-位置图以及残差与杠杆图。残差与拟合值图显示非随机模式，表明可能存在非线性。正态 Q-Q 图显示与正态性存在一些偏差，尤其是在低端。尺度-位置图显示方差相对一致，但出现轻微模式。残差与杠杆图识别出有影响力的点，由 Cook 距离等高线表示，并标注了点 16、13 和 1。](img/ufig8_26.jpg)

根据上述诊断图和带有回归线的数据图，可以得出以下结论。回归的假设：数据中的线性趋势（无残差模式）、残差的正态性（QQ 图）、恒定变异性（无漏斗模式）、独立观测（无时间序列）均得到满足。在残差与杠杆图中，没有观测值超过 Cook 距离的水平曲线。因此，我们可以将线性模型应用于此数据。

皮尔逊相关系数 `r` = 0.954 表明存在强正相关。

相关性假设检验：

1.  H0: `ρ` = 0 - 无线性相关

2.  H1: `ρ` ≠ 0 - 存在线性相关。

t 检验得出 `t` = 12.66，对应的 `p-value` ≈ 0 < 0.05；因此，可以拒绝 H0，存在显著的线性相关。

决定系数为 `r²` = 0.909，因此股票 ABC 收益率变异的 90.9%可由其与标普 500 收益率的这种线性关系解释。

斜率 `b[1]` = 0.59，因此标普 500 收益率每增加一个点，股票 ABC 的收益率平均增加 0.59。

斜率的假设检验：

1.  H0: `β[1]` = 0 - 斜率为零，无线性关系

2.  H1: `β[1]` ≠ 0 - 斜率非零，存在线性关系

t 检验结果相同，`t` = 12.66，`p-value` ≈ 0 < 0.05，因此可以拒绝 H0，存在显著的线性关系。

斜率的 95%置信区间 (0.49, 0.69) 不包含 0，这进一步表明斜率非零。

在通过多种方式确认线性模型 `ŷ = -0.0059 + 0.5894 ⋅ x` 拟合数据良好后，我们将其用于预测。

```python
xs =np.linspace(-0.3, 0.3, num=7)
predictions = linear_model.get_prediction(pd.DataFrame({'Returns500':xs}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df.insert(loc=0, column='xs', value=xs); df
```

```
        xs      mean    mean_se mean_ci_lower mean_ci_upper obs ci_lower \
0 -0.3 -0.182752   0.016476     -0.217679     -0.147825     -0.247548
1 -0.2 -0.123807   0.012266     -0.149810     -0.097804     -0.184263
2 -0.1 -0.064862   0.008536     -0.082957     -0.046768     -0.122361
3 0.0  -0.005917   0.006216     -0.019094      0.007259     -0.062063
4 0.1   0.053027   0.006913      0.038372      0.067683     -0.003483
5 0.2   0.111972   0.010017      0.090738      0.133206      0.053410
6 0.3   0.170917   0.014009      0.141219      0.200615      0.108783

           obs_ci_upper
       0      -0.117955
       1      -0.063351
       2      -0.007363
       3       0.050228
       4       0.109538
       5       0.170535
       6       0.233051
```

在下面的代码中，我们研究了特定值的残差。此外，典型的残差误差由残差标准误 `s[e]` 给出。





```
[ ]: xs = 0.3; yexact = 0.15; b = linear_model.params; ys = b[0] + b[1]*xs;
     print('xs = {:.3f}, ys = {:.3f}, yexact = {:.3f}, residual = {:.3f}'.
           format(xs,ys,yexact,yexact-ys))
     se = np.sqrt(linear_model.scale);
     print('Residual standard error = se = {:.3f}'.format(se))
```

```
xs = 0.300, ys = 0.171, yexact = 0.150, residual = -0.021
    Residual standard error = se = 0.026
```

对于本题中的标准化股票收益率，线性模型的斜率 `b[1]` = 0.59 给出了**股票的贝塔系数**，它衡量了该股票相对于整个股票市场（以标普 500 指数为代表）的波动性。因此，这只 ABC 股票的波动性大约是市场的 60%。

## 8.4 线性化模型 - 指数与对数变换

一些非线性关系可以通过适当的变换进行线性化。

### 8.4.1 指数回归

假设两个变量之间的关系最适合用以下形式的指数函数来描述

$$\begin{array}{l} {y = a \cdot e^{bx}} \end{array}$$(8.16)

其中 `a` 和 `b` 是待求的参数。

对等式两边应用 `ln()`（自然对数）：

$$\begin{array}{l} {\ln(y) = \ln(a \cdot e^{bx}) = \ln(a) + \ln(e^{bx}) = \ln(a) + bx} \end{array}$$(8.17)

因此，`ln(y)` 与 `x` 呈线性关系。

例如，考虑摩尔定律，该定律指出每个芯片上的晶体管数量每 18 个月翻一番，这导致了一个指数模型。下面的代码使用了 1975 年至 1995 年的实际数据，并比较了线性拟合和指数拟合。

```
[ ]: import numpy as np; import pandas as pd
     import matplotlib.pyplot as plt; import seaborn as sns;
     import statsmodels.api as sm; from scipy.stats import pearsonr
     from statsmodels.formula.api import ols

     mydata = pd.DataFrame({'year': [1975,1978,1982,1985,1989,1993,1995],
                          'x':[0,3,7,10,14,18,20],
                          'y':[4500,29000,90000,229000,1200000,3100000,5500000]})
     mydata.head()
```

```
[ ]:       year    x          y
       0   1975    0       4500
       1   1978    3      29000
       2   1982    7      90000
       3   1985   10     229000
       4   1989   14    1200000
```

```
[ ]: sns.regplot(data=mydata,x='x',y='y')

     r = pearsonr(mydata['x'],mydata['y']);
     print("Pearson correlation : ")
     print(r)

     # fit simple linear regression model
     linear_model = ols('y ~ x', data=mydata).fit()
     print(linear_model.summary())
     print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

```
Pearson correlation :
    PearsonRResult(statistic=0.8562985042360467, pvalue=0.01389401025685245)
                                 OLS Regression Results
    ==============================================================================
    Dep. Variable:                      y   R-squared:                       0.733
    Model:                            OLS   Adj. R-squared:                  0.680
    Method:                 Least Squares   F-statistic:                     13.74
    Date:                Fri, 19 Apr 2024   Prob (F-statistic):             0.0139
    Time:                        20:24:39   Log-Likelihood:                -106.69
    No. Observations:                   7   AIC:                             217.4
    Df Residuals:                       5   BIC:                             217.3
    Df Model:                           1
    Covariance Type:            nonrobust
    ==============================================================================
                     coef    std err          t      P>|t|      [0.025    0.975]
    ------------------------------------------------------------------------------
    Intercept  -1.024e+06   8.05e+05     -1.272      0.259   -3.09e+06 1.05e+06
    x           2.406e+05   6.49e+04      3.707      0.014    7.38e+04 4.07e+05
    ==============================================================================
    Omnibus:                        nan   Durbin-Watson:                   0.872
    Prob(Omnibus):                  nan   Jarque-Bera (JB):                0.583
    Skew:                          0.409   Prob(JB):                        0.747
    Kurtosis:                      1.846   Cond. No.                         22.3
    ==============================================================================

    Notes:
    [1] Standard Errors assume that the covariance matrix of the errors is
     correctly specified.

    p-values::
     Intercept     0.259373
    x            0.013894
    dtype: float64
```

![散点图显示了水平轴上的变量 x 与垂直轴上以百万为单位的变量 y 之间的线性关系。图中展示了一条带有阴影置信区间的回归线，指示了趋势和不确定性。数据点与回归线紧密对齐，尽管在 x 值较高（约 20）时观察到一些方差。](img/ufig8_27.jpg)

如上图所示，线性拟合显然非常差；尽管如此，它在统计上是显著的，斜率的 p 值低于 0.05。因此，必须始终检查散点图。

现在，考虑使用 `ln(y)` 进行指数拟合。

```
[ ]: mydata['logy'] = np.log(mydata['y']) # adding logy variable to data frame
     sns.regplot(data=mydata,x='x',y='logy')

     r = pearsonr(mydata['x'],mydata['logy']);
     print("Pearson correlation = ", r)

     # fit simple linear regression model
     linear_model = ols('logy ~ x', data=mydata).fit()
     print(linear_model.summary())
     print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

```
Pearson correlation = PearsonRResult(statistic=0.9933910639496113,
    pvalue=6.795843315161991e-06)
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
                     coef    std err          t      P>|t|      [0.025   0.975]
    ------------------------------------------------------------------------------
    Intercept      8.8884      0.220     40.434      0.000       8.323    9.453
    x              0.3428      0.018     19.353      0.000       0.297    0.388
    ==============================================================================
    Omnibus:                        nan   Durbin-Watson:                   1.955
    Prob(Omnibus):                  nan   Jarque-Bera (JB):                0.394
    Skew:                         -0.298   Prob(JB):                        0.821
    Kurtosis:                      2.003   Cond. No.                         22.3
    ==============================================================================

    Notes:
    [1] Standard Errors assume that the covariance matrix of the errors is
     correctly specified.

    p-values::
     Intercept     1.744644e-07
    x            6.795843e-06
    dtype: float64
```




![散点图展示了水平轴 x 与垂直轴 log y 之间的线性关系。图中包含一条回归线及阴影置信区间，突出了趋势及其相关不确定性。数据点与回归线紧密对齐，表明在观测范围内（x 值从 0 到 20，log y 值从 9 到 16）存在强线性关系。](img/ufig8_28.jpg)

如上图所示，在`ln(y)`与`x`坐标系中的指数拟合效果非常好。

一旦拟合了线性模型，我们就可以用原始坐标表示该模型，并在常规 x-y 坐标系中获得指数拟合图，如下图所示：

```python
 [ ]: a = np.exp(linear_model.params.values[[0]]);
      b =        linear_model.params.values[[1]];
      # fit function
      def f(x, a, b):
              return a*np.exp(b*x)

      plt.plot(mydata['x'], mydata['y'], 'o', label='data')
      xv = np.linspace(start=0, stop =20, num=100)
      plt.plot(xv, f(xv, a, b), '-', label='Fit')
      plt.legend()
```

```
 [ ]: <matplotlib.legend.Legend at 0x7e050ea47820>
```

![散点图展示了水平轴 x 与垂直轴 y 之间的指数关系数据点，其值高达约 700 万。一条拟合的指数曲线穿过数据，说明当 x 从 0 增加到 20 时，y 迅速增长。该曲线与数据点紧密吻合。](img/ufig8_29.jpg)

倍增时间`h`可以通过以下等式求得：

$$\begin{array}{l} {e^{bh} = 2\;\Longrightarrow\; bh = \ln(2)\;\Longrightarrow\; h = \frac{\ln(2)}{b}} \end{array}$$

因此，倍增时间由下式给出：

```python
 [ ]: doubling_time = np.log(2)/b;
      print(doubling_time)
```

```
 [2.02195535]
```

这仅略高于摩尔最初预测的 18 个月。

### 8.4.2 对数回归

另一种能很好线性化的常见非线性模型是幂模型：

$$\begin{array}{l} {y = a \cdot x^{b}} \end{array}$$(8.18)

对此方程两边取自然对数，得到：

$$\begin{array}{l} {\ln(y) = \ln(a \cdot x^{b}) = \ln(a) + \ln(x^{b}) = \ln(a) + b\ln(x)} \end{array}$$(8.19)

因此，`ln(y)`是`ln(x)`的线性函数。

例如，下表显示了行星到太阳的平均距离（`x`，以天文单位计，地球距离为 1）和公转周期（`y`，以地球年计）。下面的代码将幂模型拟合到数据，并将其与线性模型进行比较。

```python
 [ ]: import numpy as np; import pandas as pd
      import matplotlib.pyplot as plt; import seaborn as sns;
      import statsmodels.api as sm; from scipy.stats import pearsonr
      from statsmodels.formula.api import ols

      mydata = pd.DataFrame({'Planet':
       ↪['Mercury','Venus','Earth','Mars','Jupiter','Saturn'],

                              'x':[0.39, 0.72, 1.00, 1.52, 5.20, 9.54],
                              'y':[0.24, 0.62, 1.00, 1.89, 11.86, 29.46]})
      mydata
```

```
 [ ]:        Planet      x       y
        0   Mercury   0.39    0.24
        1     Venus   0.72    0.62
        2     Earth   1.00    1.00
        3      Mars   1.52    1.89
        4   Jupiter   5.20   11.86
        5    Saturn   9.54   29.46
```

```python
 [ ]: sns.regplot(data=mydata,x='x',y='y')

      r = pearsonr(mydata['x'],mydata['y']);
      print("Pearson correlation: ")
      print(r,'\n')

      # fit simple linear regression model
      linear_model = ols('y ~ x', data=mydata).fit()
      print(linear_model.summary())
      print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

```
 Pearson correlation:
     PearsonRResult(statistic=0.9924524861041891, pvalue=8.523247707493205e-05)

                                   OLS Regression Results
     ==============================================================================
     Dep. Variable:                     y    R-squared:                       0.985
     Model:                            OLS    Adj. R-squared:                  0.981
     Method:                 Least Squares     F-statistic:                     262.0
     Date:                Fri, 19 Apr 2024     Prob (F-statistic):           8.52e-05
     Time:                        20:26:42     Log-Likelihood:                -10.091
     No. Observations:                   6    AIC:                             24.18
     Df Residuals:                       4    BIC:                             23.77
     Df Model:                           1
     Covariance Type:             nonrobust
     ==============================================================================
                       coef    std err          t      P>|t|      [0.025      0.975]
     ------------------------------------------------------------------------------
     Intercept      -2.2213      0.886     -2.508      0.066      -4.681       0.238
     x               3.1790      0.196     16.186      0.000       2.634       3.724
     ==============================================================================
     Omnibus:                          nan    Durbin-Watson:                   1.846
     Prob(Omnibus):                    nan    Jarque-Bera (JB):                0.722
     Skew:                          -0.803    Prob(JB):                        0.697
     Kurtosis:                       2.442    Cond. No.                         6.29
     ==============================================================================

     Notes:
     [1] Standard Errors assume that the covariance matrix of the errors is
      ↪correctly

     specified.

     p-values::
      Intercept     0.066209
     x            0.000085
     dtype: float64
```

![散点图显示了 x 值范围从 0 到 9、y 值高达约 30 的数据点，呈现出线性关系。一条回归线紧密跟随数据点的趋势，其阴影置信区间随 x 增加而变宽，反映了在 x 值较高时预测的不确定性。](img/ufig8_30.jpg)

线性拟合再次非常差（见上图），但在统计上仍然显著，p 值远低于 0.05。一如既往，必须检查散点图。

```python
 [ ]: mydata['logx'] = np.log(mydata['x'])
      mydata['logy'] = np.log(mydata['y'])
      sns.regplot(data=mydata,x='logx',y='logy')

      r = pearsonr(mydata['logx'],mydata['logy']);
      print("Pearson correlation: ")
      print(r,'\n')

      # fit simple linear regression model
      linear_model = ols('logy ~ logx', data=mydata).fit()
      print(linear_model.summary())
      print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```



```
皮尔逊相关性：
    PearsonRResult(statistic=0.9999855135331572, pvalue=3.147850623314139e-10)

                                 OLS 回归结果
    ==============================================================================
    因变量:                      y   R-squared:                       1.000
    模型:                            OLS   Adj. R-squared:                  1.000
    方法:                 最小二乘法   F-statistic:                 1.381e+05
    日期:                2024 年 4 月 19 日，星期五   Prob (F-statistic):           3.15e-10
    时间:                        20:26:45   Log-Likelihood:                 19.759
    观测值数量:                   6   AIC:                            -35.52
    残差自由度:                       4   BIC:                            -35.93
    模型自由度:                           1
    协方差类型:            nonrobust
    ==============================================================================
                     系数    标准误          t      P>|t|      [0.025      0.975]
    ------------------------------------------------------------------------------
    截距项      0.0009      0.005      0.175      0.870      -0.013       0.015
    logx           1.5011      0.004    371.560      0.000       1.490       1.512
    ==============================================================================
    Omnibus:                          nan   Durbin-Watson:                   2.505
    Prob(Omnibus):                    nan   Jarque-Bera (JB):                0.138
    偏度:                           0.025   Prob(JB):                        0.933
    峰度:                       2.259   Cond. No.                         1.63
    ==============================================================================

    注释:
    [1] 标准误假设误差的协方差矩阵被正确指定。

    p 值::
    截距项     8.697703e-01
    logx          3.147851e-10
    dtype: float64
```

![log x 与 log y 之间的线性关系，数据点形成一条直线，log x 值从 -1 到 2，对应的 log y 值从 -1 到 3。该直线连接所有点，表明变量在对数尺度上存在完美的线性相关性。](img/ufig8_31.jpg)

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

```
[ ]: <matplotlib.legend.Legend at 0x7e050faca950>
```

![x 与 y 之间非线性关系的数据点，水平轴范围从 0 到 10，垂直轴范围从 0 到 30，以散点图表示。标记为 "Fit" 的橙色曲线紧密跟随数据点，表明与指数模型拟合良好。](img/ufig8_32.jpg)

如上图所示，幂函数拟合效果非常好。它给出

$$\begin{array}{l} {周期\ (y) = \left( 距离\ (x) \right)^{1.5}} \end{array}$$

这正是开普勒定律。

### 8.4.3 S 形（逻辑斯蒂）曲线

前面章节中的摩尔定律对应于计算机芯片中晶体管数量的持续指数增长。然而，芯片中能物理容纳的晶体管数量是有限的。在更现实的增长模型中，初始的指数增长会逐渐减弱。例如，细菌的繁殖、病毒或谣言的传播、全球市场的扩张以及新改革的接受都遵循这种模式。逻辑斯蒂方程（S 形曲线）能很好地描述此类数据：

$$\begin{array}{l} {y = \frac{L}{1 + e^{a + bx}}} \end{array}$$(8.20)

随着 `x` 的增加，`y` 最初呈指数增长且为凹向上，但随后逐渐减弱，变为凹向下曲线，并趋近于 `L`，该值被称为**种群环境容纳量**（通过图形估计）。为了将此方程线性化

$$\begin{array}{l} {\frac{1}{y} = \frac{1 + e^{a + bx}}{L}\;\Longrightarrow\;\frac{L}{y} - 1 = e^{a + bx}\;\Longrightarrow\;\frac{L - y}{y} = e^{a + bx}\;\Longrightarrow\;} \end{array}$$(8.21)

$$\begin{array}{l} {\ln\left( \frac{L - y}{y} \right) = a + bx} \end{array}$$(8.22)

因此 `$\ln\left( \frac{L - y}{y} \right)$` 与 `x` 呈线性关系。

考虑在有限环境（如培养皿）中细菌的生长。初始的指数增长无法持续。有限的资源和毒素的积累降低了生长速率。曲线开始时凹向上，然后拐点变为凹向下，并趋近于一个渐近极限，这看起来像一个 **S 形**。在这些数据中，种群数量趋近于约 3000；因此，环境容纳量取为 `L = 3000`。在代码中，我们通过向逻辑斯蒂模型添加正态随机扰动来模拟数据。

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

```
 x          y
0    0   146.7065
1    5   227.8411
2   10   360.8243
3   15   554.7068
4   20   810.6091
```

```python
sns.regplot(data=mydata,x='x',y='y')

r = pearsonr(mydata['x'],mydata['y']);
print("皮尔逊相关性 = ")
print(r)

# 拟合简单线性回归模型
linear_model = ols('y ~ x', data=mydata).fit()
print(linear_model.summary())
print('\n 更高精度的 p 值输出: \n',linear_model.pvalues,'\n')
```



```
皮尔逊相关系数 =
    PearsonRResult(statistic=0.9389555271027002, pvalue=8.947154877473107e-10)
                                  OLS 回归结果
    ==============================================================================
    因变量:                          y   R-squared:                       0.882
    模型:                            OLS   Adj. R-squared:                  0.875
    方法:                 最小二乘法   F-statistic:                     134.1
    日期:                Sun, 21 Apr 2024   Prob (F-statistic):           8.95e-10
    时间:                        19:39:32   Log-Likelihood:                -146.29
    观测值数量:                  20   AIC:                             296.6
    残差自由度:                      18   BIC:                             298.6
    模型自由度:                           1
    协方差类型:            nonrobust
    ==============================================================================
                     系数    标准误          t      P>|t|      [0.025      0.975]
    ------------------------------------------------------------------------------
    截距    379.9340    165.107      2.301      0.034      33.057     726.811
    x             34.4061      2.971     11.579      0.000      28.163      40.649
    ==============================================================================
    Omnibus:                        3.951   Durbin-Watson:                   0.121
    Prob(Omnibus):                  0.139   Jarque-Bera (JB):                1.395
    偏度:                           0.057   Prob(JB):                        0.498
    峰度:                       1.711   Cond. No.                         107.
    ==============================================================================

    注释:
    [1] 标准误假设误差的协方差矩阵被正确指定。

    p 值::
    Intercept     3.3551e-02
    x            8.9472e-10
    dtype: float64
```

![散点图中的数据点显示了 x 和 y 之间的非线性关系，水平轴的值范围从 0 到 90，垂直轴的值范围从 0 到 4000。一条蓝色的回归线代表线性拟合，线周围有一个阴影置信区间。在 x 值较高时，数据点偏离回归线。](img/ufig8_33.jpg)

与之前一样，线性拟合效果很差，但在统计上是显著的，p 值远低于 0.05；只有上面的散点图才能说明这一点。如下所示，逻辑函数拟合效果非常好。

```python
[4]: mydata['logLy'] = np.log(np.abs(L-mydata['y'])/mydata['y'])
     sns.regplot(data=mydata,x='x',y='logLy')

     r = pearsonr(mydata['x'],mydata['logLy']);
     print("Pearson correlation = ")
     print(r,'\n')

     # 拟合简单线性回归模型
     linear_model = ols('logLy ~ x', data=mydata).fit()
     print(linear_model.summary())
     print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```

```
皮尔逊相关系数 =
    PearsonRResult(statistic=-0.9930846432128577, pvalue=3.3500306084557878e-18)

                                  OLS 回归结果
    ==============================================================================
    因变量:                      logLy   R-squared:                       0.986
    模型:                            OLS   Adj. R-squared:                  0.985
    方法:                 最小二乘法   F-statistic:                     1288.
    日期:                Sun, 21 Apr 2024   Prob (F-statistic):           3.35e-18
    时间:                        19:40:15   Log-Likelihood:                -7.4936
    观测值数量:                  20   AIC:                             18.99
    残差自由度:                      18   BIC:                             20.98
    模型自由度:                           1
    协方差类型:            nonrobust
    ==============================================================================
                     系数    标准误          t      P>|t|      [0.025      0.975]
    ------------------------------------------------------------------------------
    截距      3.0991      0.160     19.384      0.000       2.763      3.435
    x             -0.1033      0.003    -35.888      0.000      -0.109     -0.097
    ==============================================================================
    Omnibus:                       35.230   Durbin-Watson:                   1.679
    Prob(Omnibus):                  0.000   Jarque-Bera (JB):               94.154
    偏度:                          -2.738   Prob(JB):                     3.59e-21
    峰度:                      12.110   Cond. No.                         107.
    ==============================================================================

    注释:
    [1] 标准误假设误差的协方差矩阵被正确指定。

    p 值::
    Intercept     1.6513e-13
    x            3.3500e-18
    dtype: float64
```

![散点图中的数据点显示了 x 和 log y 之间的对数关系，x 的值范围从 0 到 90，log y 的值范围从负 8 到 2。一条回归线代表通过数据的线性拟合，线周围有一个阴影置信区间。数据点与回归线紧密对齐。](img/ufig8_34.jpg)

```python
[ ]: a = linear_model.params.values[[0]];
     b = linear_model.params.values[[1]];
     # 拟合函数
     def f(x, a, b, L):
             return L/(1+np.exp(a+b*x))

     plt.plot(mydata['x'], mydata['y'], 'o', label='data')
     xv = np.linspace(start=0.5, stop =100, num=100)
     plt.plot(xv, f(xv, a, b, L), '-', label='Fit')
     plt.legend()
```

![散点图中的数据点形成一个 S 形关系，x 的范围从 0 到 100，因变量的范围从 0 到大约 3000。一条标记为“拟合”的曲线叠加在点上，紧密地遵循 S 形模式。](img/ufig8_35.jpg)

上图显示了非常好的拟合效果，无论是在变换后的（线性化）坐标还是在原始坐标中。

## 8.5 分类预测变量

到目前为止，解释变量（x）和响应变量（y）都是数值型的。然而，线性回归方法可以应用于分类解释变量，但响应变量仍应是数值型的。分类响应变量需要采用本书第二部分讨论的逻辑回归这种特殊方法。

**示例**

研究 `HELPrct` 数据文件中 `cesd` 关于 `sex` 的线性回归模型。

```python
[5]: # 导入包和库
     import numpy as np; import pandas as pd
     import matplotlib.pyplot as plt; import seaborn as sns;
     import statsmodels.api as sm; from scipy.stats import pearsonr
     from statsmodels.formula.api import ols

     url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
     mydata = pd.read_csv(url)   # 保存为 mydata 文件
     # print(mydata.head(10))
     sns.boxplot(data=mydata,x='sex',y='cesd')

     # 拟合简单线性回归模型
     linear_model = ols('cesd ~ sex', data=mydata).fit()
     print(linear_model.summary())
     print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```



```
OLS 回归结果
==============================================================================
因变量:                       cesd   R-squared:                       0.032
模型:                            OLS   Adj. R-squared:                  0.030
方法:                 最小二乘法   F-statistic:                     15.05
日期:                2024 年 4 月 21 日, 周日   Prob (F-statistic):           0.000120
时间:                        19:41:58   Log-Likelihood:                -1779.5
观测数:                       453   AIC:                             3563.
残差自由度:                   451   BIC:                             3571.
模型自由度:                     1
协方差类型:            非稳健
===============================================================================
                  系数    标准误          t      P>|t|      [0.025      0.975]
-------------------------------------------------------------------------------
截距          36.8879      1.191     30.961      0.000      34.546      39.229
sex[T.male]    -5.2896      1.363     -3.880      0.000      -7.969      -2.610
==============================================================================
Omnibus:                       11.117   Durbin-Watson:                   2.114
Prob(Omnibus):                  0.004   Jarque-Bera (JB):               10.248
偏度:                          -0.314   Prob(JB):                      0.00595
峰度:                           2.615   Cond. No.                         3.90
==============================================================================

注释:
[1] 标准误假设误差的协方差矩阵是
↪正确指定的。

p 值::
截距       1.1363e-113
sex[T.male]      1.2000e-04
dtype: float64
```

![箱线图比较了男性和女性之间的 cesd 分数分布。两组的范围相似，大约从 0 到 60。中位数接近，男性约为 30，女性略高于 30。四分位距也相似，表明两性分数的变异性相当。](img/ufig8_36.jpg)

```python
plt.figure(figsize=(10,7))
import lmdiag
lmdiag.plot(linear_model);
```

![评估了回归模型的残差。残差与拟合值图显示出递减模式，表明可能存在线性问题。正态 Q-Q 图表明残差紧密遵循正态分布，仅在极端值处有轻微偏差。尺度-位置图显示标准化残差的离散度递减，表明可能存在异方差性。残差与杠杆图识别出有影响力的点：观测值 293 和 94。](img/ufig8_37.jpg)

上图显示的是箱线图而非散点图，因为数据是分类的。预测变量`sex`只有两个水平，因此残差图看起来很不同，但至少两组的变异性大致相同。QQ 图仍然没有违反正态性。这不是时间序列数据，残差与杠杆图也没有显示极端行为。因此，该模型可以应用于此数据。请注意，数值变量`cesd`和分类变量`sex`之间的相关性不能被考虑。

回归中的`二元` `是/否分类变量`被编码为`1/0（指示变量）`。对于我们的数据，`base=0`水平是女性（F 在字母顺序上排在 M 之前），但如果需要，可以重置此基准水平。我们的模型`ŷ = b[0] + b[1] ⋅ x = 36.89 − 5.29 ⋅ x`现在可以理解如下：对于女性，`x = sex = 0`；因此，`平均`预测的`cesd`分数是`ŷ = b[0] = 36.89`。对于男性，`x = sex = 1`；因此，男性的`平均`预测`cesd`分数是`ŷ = b[0] + b[1] ⋅ 1 = b[0] + b[1] = 36.89 − 5.29 = 31.6`。因此，对于二元（是/否）分类变量，斜率`b[1]`是响应变量在两个类别之间的平均变化。下面的代码通过按性别（男/女）计算均值来证实这一点。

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

1.  `H0: β[1] = 0` - 斜率为零

2.  `H1: β[1] ≠ 0` - 斜率不为零

t 检验`t = −3.88`和`p 值 = 0.00012 < 0.05`意味着拒绝`H0`，且斜率显著。

斜率的 95%置信区间为`(−7.97, −2.61)`，不包含 0——这再次表明斜率不为零。

让我们在等方差假设下运行均值比较的 t 检验：

```python
from scipy import stats
stats.ttest_ind(mydata[mydata['sex']=='female']['cesd'],
                mydata[mydata['sex']=='male']['cesd'], equal_var=True)
```

```
TtestResult(statistic=3.8800707068561255, pvalue=0.00011999508048677403,
    df=451.0)
```

t 检验`t = −3.88`和`p 值 = 0.00012 < 0.05`是相同的。样本均值之差`${\overset{―}{x}}_{male} - {\overset{―}{x}}_{female} = 31.6 - 36.89 = - 5.29$`就是回归线的斜率`b[1]`。因此，对于二元分类变量的线性回归等同于在等方差假设下的 t 检验（回归假设方差恒定）。

在通过多种方式确认线性模型`ŷ = 36.89 − 5.29 ⋅ x`与数据拟合良好后，将其用于预测。解释变量只有两个值需要预测——女性/男性；因此它只给出了按性别（sex）的`cesd`分数的平均值。

```python
xs =['female','male']
predictions = linear_model.get_prediction(pd.DataFrame({'sex':xs}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df.insert(loc=0, column='xs', value=xs);
pd.set_option("display.precision", 2); print(df,'\n')
```

```
      xs    mean   mean se mean ci lower mean ci upper obs ci lower \
0   female   36.89      1.19          34.55         39.23         12.55
1     male   31.60      0.66          30.30         32.90          7.34

    obs ci upper
0           61.22
1           55.85
```

使用此线性模型的典型残差误差由下面计算的残差标准误`se`给出。

```python
se = np.sqrt(linear_model.scale);
print('Residual standard error = se = {:.4f}'.format(se))
```

```
Residual standard error = se = 12.3243
```

接下来，考虑一个具有两个以上水平的分类变量。

**示例**

考虑`HELPrct`数据文件中按`substance`对`cesd`的线性回归模型。

```python
# 导入包和库
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)   # 保存为 mydata 文件
# print(mydata.head(10))
sns.boxplot(data=mydata,x='substance',y='cesd')

# 拟合简单线性回归模型
linear_model = ols('cesd ~ substance', data=mydata).fit()
print(linear_model.summary())
print('\nHigher accuracy printout of p-values: \n',linear_model.pvalues,'\n')
```



```
OLS 回归结果
==============================================================================
因变量:                        cesd    R-squared:                       0.038
模型:                            OLS    Adj. R-squared:                  0.034
方法:                 最小二乘法    F-statistic:                     8.936
日期:                Sun, 21 Apr 2024    Prob (F-statistic):           0.000156
时间:                        19:43:10    Log-Likelihood:                -1778.1
观测数:                         453    AIC:                             3562.
残差自由度:                     450    BIC:                             3575.
模型自由度:                       2
协方差类型:            nonrobust
================================================================================
========
                                coef    std err          t      P>|t|    [0.025
      0.975]
--------------------------------------------------------------------------------
--------
Intercept               34.3729      0.925     37.178      0.000    32.556
      36.190
substance[T.cocaine]    -4.9518      1.360     -3.640      0.000    -7.625
      -2.279
substance[T.heroin]      0.4981      1.440      0.346      0.730    -2.333
       3.329
==============================================================================
Omnibus:                        8.742    Durbin-Watson:                   2.091
Prob(Omnibus):                  0.013    Jarque-Bera (JB):                6.623
Skew:                          -0.189    Prob(JB):                       0.0365
Kurtosis:                       2.544    Cond. No.                         3.51
==============================================================================

注:
[1] 标准误差假设误差的协方差矩阵被
↪正确

指定。

p 值::
  Intercept               2.75e-139
  substance[T.cocaine]     3.04e-04
  substance[T.heroin]      7.30e-01
  dtype: float64
```

![比较了三种物质（可卡因、酒精和海洛因）的 C E S D 分数。酒精和海洛因的 C E S D 分数中位数相似，略高于可卡因。除海洛因在 10 以下有一个异常值外，各物质的四分位距和须线基本一致。所有物质的 C E S D 分数范围大致在 0 到 60 之间。](img/ufig8_38.jpg)

```python
plt.figure(figsize=(10,7))
import lmdiag
lmdiag.plot(linear_model);
```

![四个面板：残差与拟合值图显示残差接近零，但在拟合值 30、32 和 34 附近有极端聚集。正态 Q Q 图显示残差与对角线紧密对齐，表明正态性。尺度-位置图显示同方差性，标准化残差趋势平坦。残差与杠杆图突出了有影响力的点，特别是观测值 193、204 和 84 接近高杠杆点，尽管库克距离表明影响很小。](img/ufig8_39.jpg)

上图展示了三种物质的箱线图和模型的诊断图。物质变量有三个水平：酒精、可卡因和海洛因，因此需要两个指示变量。按字母顺序，酒精是基准水平。可卡因和海洛因的差异由两个指示变量给出：

$$\begin{array}{l} {\hat{cesd} = b_{0} + b_{1c} \cdot substance_{cocaine} + b_{1h} \cdot substance_{heroin}} \end{array}$$

$$\begin{array}{l} {\hat{cesd} = 34.37 - 4.95 \cdot substance_{cocaine} + 0.50 \cdot substance_{heroin}} \end{array}$$

当一个分类变量有 *k* 个水平时，需要 *k* − 1 个指示变量。相对于参考水平，有 *k* − 1 个斜率。

例如，如果我们考虑一个酗酒者，那么可卡因和海洛因的指示变量都为零：`substance[cocaine]` = `substance[heroin]` = 0，因此

$$\begin{array}{l} {\hat{cesd} = b_{0} + b_{1c} \cdot 0 + b_{1h} \cdot 0 = b_{0} = 34.37} \end{array}$$

这是酗酒者的**平均**cesd 抑郁分数。

对于可卡因滥用者：

$$\begin{array}{l} {\hat{cesd} = b_{0} + b_{1c} \cdot 1 + b_{1h} \cdot 0 = b_{0} + b_{1c} = 34.37 - 4.95 = 29.42} \end{array}$$

对于海洛因滥用者：

$$\begin{array}{l} {\hat{cesd} = b_{0} + b_{1c} \cdot 0 + b_{1h} \cdot 1 = b_{0} + b_{1h} = 34.37 + 0.5 = 34.87} \end{array}$$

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

因此，斜率 `b[1c]` = −4.95 和 `b[1h]` = 0.5 给出了相对于酒精参考水平的平均差异。同样的问题在单独的章节中使用方差分析（ANOVA）来考虑会更自然。

此外，线性模型输出对每个斜率都有单独的假设检验。

对于可卡因 vs. 酒精：

1.  H0: `β[1c]` = 0 - 可卡因的斜率为零

2.  H1: `β[1c]` ≠ 0 - 斜率不为零

t 检验 `t` = −3.64，p 值 = 0.0003 < 0.05，因此拒绝 H0，可卡因与酒精的平均 cesd 分数存在显著的斜率（差异）。

对于海洛因 vs. 酒精：

1.  H0: `β[1h]` = 0 - 海洛因的斜率为零

2.  H1: `β[1h]` ≠ 0 - 斜率不为零

t 检验 `t` = 0.35，p 值 = 0.73 > 0.05，不拒绝 H0，海洛因与酒精的平均 cesd 分数不存在显著的斜率（差异）。

# 参考文献

*   [[1]](#preface.xhtml_brefbib1) S. Guido A. Muller. 《Python 机器学习入门：数据科学家指南》。O'Reily Media，2016 年。本书介绍了更高级的机器学习概念。

*   [[2]](#preface.xhtml_brefbib2) Martha A. Allen. 《理解基础统计学》。Cengage Learning，第 7 版，2022 年。包含使用 Excel 等软件的示例。

*   [[3]](#preface.xhtml_brefbib3) Bruce A. Craig. 《统计学第一课》。Pearson，第 12 版，2017 年。使用 SPSS 等软件工具进行数据分析。

*   [[4]](#preface.xhtml_brefbib4) D.J. Dennis. 《使用 Python 的应用单变量、双变量和多变量统计：高级数据分析入门指南》。Wiley，2021 年。本书面向心理学和社会科学学生。使用 Python。

*   [[5]](#preface.xhtml_brefbib5) David M. Diez, Christopher D. Barr, and Mine Çetinkaya Rundel. 《OpenIntro 统计学》。OpenIntro, Inc.，第 4 版，2019 年。可在线获取。

*   [[6]](#preface.xhtml_brefbib6) Julian J. Faraway. 《R 语言线性模型》。Chapman & Hall/CRC，Boca Raton，2005 年。专为具有统计学背景的学生设计，侧重于使用 R 的线性模型。

*   [[7]](#preface.xhtml_brefbib7) Ronald A. Fisher. 《社会科学统计方法》。Pearson，第 4 版，2018 年。特色是使用各种软件工具的应用和练习。

*   [[8]](#preface.xhtml_brefbib8) J. Taylor G. James. D. Witten. T. Hastie, R. Tibshirani. 《Python 统计学习导论》。Springer，2023 年。使用 Python 的高级教材，假设熟悉基础统计学。

*   [[9]](#preface.xhtml_brefbib9) T. Haslwanter. 《Python 统计学导论》。Springer，2022 年。本书假设熟悉统计学，并介绍了多种 Python 工具。

*   [[10]](#preface.xhtml_brefbib10) Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani. 《R 语言统计学习导论》。Springer，New York，2013 年。涵盖使用 R 的机器学习和统计方法，适合已经修过统计学入门课程的学生。




*   [[11]](#preface.xhtml_brefbib11) G. Jay Kerns. *R 语言概率与统计导论*. 2010\. 一本使用 R 语言全面介绍概率与统计的开源书籍，适合具备统计学基础知识的学生。

*   [[12]](#preface.xhtml_brefbib12) Robert L. Merriam and Paul D. Berger. *R 语言入门统计学*. Wiley, 第 2 版, 2021\. 侧重于使用 R 语言进行统计分析。

*   [[13]](#preface.xhtml_brefbib13) David S. Moore and George P. McCabe. *统计学实践导论*. W. H. Freeman, 第 9 版, 2016.

*   [[14]](#preface.xhtml_brefbib14) Michael J. Sullivan. *统计学基础*. Pearson, 第 5 版, 2018\. 包含使用统计软件的示例和练习。

*   [[15]](#preface.xhtml_brefbib15) Mario F. Triola. *基础统计学*. Pearson, 第 13 版, 2018\. 使用 Excel 和 TI84 等软件工具进行数据分析。

*   [[16]](#preface.xhtml_brefbib16) Maria A. Trujillo and Kevin C. Decker. *统计学导论：应用方法*. McGraw-Hill, 第 4 版, 2015\. 整合了 Excel 和 Minitab 等软件。

*   [[17]](#preface.xhtml_brefbib17) W.N. Venables and B.D. Ripley. *现代应用统计学与 S 语言*. Springer, New York, 第 4 版, 2002\. 假设读者具备统计学基础知识，侧重于使用 S-Plus 和 R 进行应用统计。

*   [[18]](#preface.xhtml_brefbib18) Neil A. Weiss. *入门统计学*. Pearson, 第 9 版, 2016\. 包含使用 Excel 和 Minitab 等软件的应用。

*   [[19]](#preface.xhtml_brefbib19) Hadley Wickham and Garrett Grolemund. *R 语言数据科学：导入、整理、转换、可视化与建模数据*. O'Reilly Media, Sebastopol, 2016\. 一本使用 R 语言进行数据分析的实用指南，假定读者具备基本的统计学理解。

*   [[20]](#preface.xhtml_brefbib20) Simon N. Wood. *广义加性模型：R 语言导论*. Chapman & Hall/CRC, Boca Raton, 第 2 版, 2017\. 面向熟悉统计学的读者的高级教材，侧重于使用 R 语言进行广义加性模型分析。

# 索引

*   2 个标准差规则, 83

*   95%置信区间, 105

*   加法法则, 37

*   备择假设, 113

*   自相关, 253

*   条形图, 26

*   贝叶斯定理, 59

*   钟形, 16, 67

*   本福特定律, 40

*   伯努利随机变量, 86

*   偏差, 8

*   双峰, 17

*   二项分布, 86

*   二项公式, 89

*   分箱, 14

*   生日问题, 44

*   箱线图, 22

*   分类变量, 2

*   普查, 8, 99

*   中心极限定理, 74

*   均值的中心极限定理, 171

*   比例的中心极限定理, 103

*   切比雪夫定理, 20

*   独立性卡方检验, 157

*   决定系数, 244, 263

*   变异系数, 21

*   科恩 D 值, 185

*   组合, 88

*   补集, 41

*   条件概率, 45, 48

*   置信区间, 104

*   预测置信区间, 263

*   混杂变量, 7

*   列联表, 47

*   列联表, 28

*   连续性校正, 97

*   连续, 3

*   连续随机变量, 65

*   对照组, 1

*   相关性, 237

*   相关性 t 检验, 242

*   CPS85 数据集, 2

*   临界 *z*^⋆, 109

*   数据格式, 2

*   数据框, 2

*   数据秩, 195

*   自由度, 18

*   因变量, 250

*   描述性统计, 9, 11

*   离散, 3

*   离散随机变量, 65

*   互斥, 37

*   双盲, 9

*   德宾-沃森检验, 253

*   效应量, 206

*   配对 t 检验的效应量, 220

*   效力, 1

*   事件, 35

*   期望频数, 143

*   期望比例, 143

*   期望值, 63

*   实验, 7

*   解释偏差, 262

*   解释变量, 250

*   指数回归, 282

*   假阴性, 51

*   假阳性, 51

*   有限样本空间, 38

*   第一四分位数, 22

*   波动, 1

*   频率, 14

*   漏斗形, 252

*   一般加法法则, 38

*   拟合优度, 143

*   HELPrct 数据集, 2

*   直方图, 14

*   假设检验, 112

*   独立, 42

*   自变量, 250

*   推断统计, 9, 99

*   影响, 258

*   四分位距, 23

*   联合概率, 47

*   最小二乘回归线, 249

*   左尾, 74

*   左偏形态, 15

*   水平, 4

*   杠杆值, 258

*   线性模型, 248

*   线性趋势, 238

*   曼-惠特尼检验, 222

*   误差范围, 109

*   边际概率, 47

*   均值, 11

*   中位数, 22

*   MHEALTH 数据集, 3

*   众数, 17

*   多峰, 17

*   乘法法则, 42

*   互斥, 37

*   阴性预测值, 53

*   名义, 4

*   非参数检验, 195

*   无应答率, 8

*   正态分布, 67

*   原假设, 113

*   numpy 库, 11

*   观察性研究, 7

*   观测频数, 143

*   单样本均值 t 检验, 184

*   单样本均值检验, 171

*   单侧均值 t 检验, 190

*   单侧检验, 119

*   有序, 4

*   异常值, 23

*   高估, 250

*   配对（相关）, 210





*   `pandas` 库，2
*   参数，8
*   偏相关，246
*   皮尔逊相关系数，238
*   百分位数，24
*   排列，87
*   饼图，28
*   安慰剂效应，9
*   点估计，13，99
*   民意调查，1
*   合并比例，134
*   合并方差，221
*   总体，7
*   总体均值，13
*   总体方差，18
*   阳性预测值，52
*   功效，207
*   实际显著性，128
*   预测变量，5
*   患病率，55
*   概率，35
*   前瞻性研究，7
*   分位数，72
*   定量变量，2
*   随机过程，35
*   随机区组设计，9
*   随机实验设计，8
*   回归方差分析，261
*   回归分类预测变量，296
*   残差，249
*   残差标准误，263
*   响应变量，5，250
*   回顾性研究，7
*   右尾，75
*   右偏形态，15
*   稳健统计，25
*   经验法则，177
*   样本，7
*   样本均值，76
*   样本比例，99
*   均值的样本量，204
*   样本量均值，204
*   比例的样本量，128
*   样本空间，35
*   样本标准差，18
*   样本方差，18
*   抽样分布，100，173
*   抽样误差，99
*   散点图，4，237
*   `seaborn`，14
*   灵敏度，53
*   形态，15
*   简单随机样本，8
*   斯皮尔曼相关，245
*   特异度，53
*   标准差，18
*   标准误，100，173
*   标准正态分布，68
*   统计量，8
*   统计显著，1
*   统计学，1
*   对称，16
*   t 分布，179
*   第三四分位数，22
*   时间序列，253
*   权衡关系，109
*   处理组，1
*   树状图，57
*   截尾均值，12
*   真阴性，51
*   真阳性，51
*   两比例检验，134
*   双侧，113
*   双向列联表，157
*   第一类错误，126
*   第二类错误，127
*   无偏，8
*   低估，250
*   未解释偏差，262
*   均匀分布，39，66
*   单峰，17
*   上须，23
*   `value_counts()`，26
*   变异性，18
*   波动性，18
*   自愿响应，8
*   Wilcoxon 符号秩检验，195
*   有放回，46
*   无放回，46
*   Z 分数，69

