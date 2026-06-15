

# Python应用统计学

第二卷：多元模型

列昂·卡加诺夫斯基

《Python应用统计学》第二卷重点讲解方差分析、多元模型（如多元回归）、模型选择与降维技术、正则化方法（如lasso和ridge）、逻辑回归、K近邻（KNN）、支持向量分类器、非线性模型、基于树的方法、聚类分析和主成分分析。

与第一卷一样，本书全程使用Python编程语言，因其灵活性和在数据科学与机器学习领域的广泛应用。本书大量依赖标准`sklearn`包中的工具，并将其直接融入讨论。与许多其他资源不同，Python在这里并非作为附加内容，而是学习过程的有机组成部分。

本书基于作者15年的统计学教学经验，专为商学、经济学、生物学、社会科学和自然科学等领域的本科生及研究生一年级学生设计。然而，更高级的学生和专业人士也可能发现其价值。虽然具备一些基础统计学知识会有所帮助，但这并非必需——核心概念会在过程中逐步介绍和解释，使内容对广泛的学习者都易于理解。

**主要特点：**

- 将Python作为学习过程的有机组成部分
- 消除手工/计算器计算的繁琐
- 在每一步都以清晰易懂的方式将代码融入文本
- 涵盖高级机器学习主题
- 使用标准化`sklearn` Python包中的工具

**列昂·卡加诺夫斯基**是托罗学院数学系的副教授。他获得了哈尔科夫国立大学的理论物理学硕士学位，以及密歇根大学的应用数学硕士和博士学位。他最近的研究兴趣集中在应用统计学的广泛领域，并开发了基于R语言的生物统计学、精算师统计学和商业分析等新课程。他在托罗学院的语言病理学研究生项目中教授统计学研究课程。

# Taylor & Francis

Taylor & Francis集团

http://taylorandfrancis.com

# Python应用统计学

## 第二卷：多元模型

列昂·卡加诺夫斯基

CRC出版社
Taylor & Francis集团
博卡拉顿 伦敦 纽约

CRC出版社是
Taylor & Francis集团的印记，一家Informa企业
CHAPMAN & HALL图书

封面设计：列昂·卡加诺夫斯基

第一版出版
2026年由CRC出版社出版
地址：佛罗里达州博卡拉顿西北行政中心大道2385号，套房320，邮编33431

以及由CRC出版社出版
地址：英国牛津郡阿宾登米尔顿公园4号广场，邮编OX14 4RN

*CRC出版社是Taylor & Francis集团有限责任公司的印记*

© 2026 列昂·卡加诺夫斯基

我们已尽合理努力发布可靠的数据和信息，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尝试追溯本出版物中所有复制材料的版权所有者，如果未获得以这种形式出版的许可，我们向版权所有者致歉。如果任何受版权保护的材料未被确认，请写信告知我们，以便我们在任何未来的重印中予以更正。

除非美国版权法允许，否则本书的任何部分不得以任何形式（无论是电子、机械或其他方式，无论是现在已知或未来发明的，包括影印、缩微胶片和录音）进行重印、复制、传输或利用，也不得用于任何信息存储或检索系统，除非获得出版商的书面许可。

如需获得影印或以电子方式使用本作品材料的许可，请访问[www.copyright.com](http://www.copyright.com)或联系版权结算中心（CCC），地址：马萨诸塞州丹弗斯罗斯伍德大道222号，邮编01923，电话：978-750-8400。对于CCC上不可用的作品，请联系[mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)。

有关产品安全问题和信息，请联系我们的欧盟代表[GPSR@taylorandfrancis.com](mailto:GPSR@taylorandfrancis.com)。Taylor & Francis Verlag GmbH，地址：德国慕尼黑考芬格大街24号，邮编80331。

*商标声明*：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN: 978-1-041-00625-1 (精装)
ISBN: 978-1-041-00623-7 (平装)
ISBN: 978-1-003-61083-0 (电子书)

DOI: [10.1201/9781003610830](https://doi.org/10.1201/9781003610830)

由KnowledgeWorks Global Ltd.使用CMR10字体排版。

*出版者注*：本书由作者提供的照相原稿编制而成。

### 目录

前言

## 1 方差分析（ANOVA）

- 1.1 单因素方差分析（ANOVA）
- 1.2 双因素方差分析
- 1.3 重复测量方差分析
- 1.4 Kruskal–Wallis检验
- 1.5 Friedman检验

## 2 多元数据模型

- 2.1 多元回归
- 2.2 多项式回归
- 2.3 交互项
- 2.4 模型选择
  - 2.4.1 模型选择标准
  - 2.4.2 子集选择方法
  - 2.4.3 预测精度与偏差-方差权衡
  - 2.4.4 交叉验证
  - 2.4.5 收缩方法（Ridge和Lasso）
- 2.5 逻辑回归
- 2.6 K近邻（KNN）
- 2.7 支持向量分类器（SVC）

## 3 非线性模型

- 3.1 多项式模型
- 3.2 曲线拟合
- 3.3 样条
- 3.4 广义加性模型
  - 3.4.1 用于回归的GAM模型
  - 3.4.2 用于分类的GAM模型

## 4 基于树的方法

- 4.1 回归树
- 4.2 剪枝
- 4.3 分类树
- 4.4 树方法示例
  - 4.4.1 回归的树方法示例

## 前言

这是我的《Python应用统计学》的第二卷/部分。本部分侧重于一些更高层次的统计学主题，如方差分析、包括回归在内的多元模型、模型简化、lasso、ridge、逻辑回归、KNN、支持向量分类器、非线性模型、树方法、聚类和主成分分析。我们采用流行的Python语言，因其多功能性和在机器学习应用中的广泛使用。与许多其他教科书不同，Python是本书的有机组成部分。本书源于我过去15年教授统计学的经验。目标读者包括商科、经济学、生物学和社会科学、自然科学的本科生和一年级研究生，但其他更高级的学生和专业人士也可能从中受益。背景假设要求很低，一些基本的统计学经验会有帮助，但并非必需，概念可以在学习过程中逐步理解。本书不要求具备Python或任何其他编程语言的先前经验。

在初级和中级统计学领域有许多教材。其中不少介绍了SPSS、STATA、Minitab、R等计算软件，但这通常是在计算机实验室中进行，并且仅针对某些问题和数据文件（[14, 12, 13, 11, 17, 3, 15, 2, 6]）。也有许多基于软件的统计学教材，假设学生已经具备统计学背景（[7, 16, 4, 8, 1, 5, 18, 9, 10, 19]）。其中一些使用Python，但大多数使用R。正如在第一部分中一样，我使用Python作为计算工具，因其多功能性和灵活性。它是一种免费的编程语言，初学者和高级从业者都在使用，并且有许多用于统计学及其应用的免费附加库。

本教科书与其他教材的主要区别在于，它以清晰易懂的方式将代码编织到文本的每一步中，为学生提供一个实用的计算工具，这将使他们在本课程以及许多其他课程中受益。

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 1 方差分析 (ANOVA)

### 1.1 单因素方差分析 (ANOVA)

在第一卷中，我们开发了比较两个独立样本均值的检验。在本章中，我们将考虑三个或更多均值的相等性。乍一看，似乎我们可以直接进行两两比较。假设，有三个组A、B和C，所以我们只需比较A与B、A与C以及B与C；然而，这会导致第一类错误增加。让我们计算至少有一对比较因偶然性而显著不同的第一类错误概率。设$K$表示两两比较的次数，并使用最常见的5%显著性水平。

$$P(\text{至少一对比较显著}) = 1 - P(\text{无显著差异}) = 1 - 0.95^K$$

因此，对于3个组：$K = 3 \implies P = 1 - 0.95^3 \approx 0.14$，这远高于0.05。注意$0.14 \approx 0.05 \cdot 3 = 0.05 \cdot (\text{比较次数})$。对于更大数量的比较，这并不成立，但它用于后面的Bonferroni校正。对于5个组，两两比较的次数为$K = \binom{5}{2} = 10$，因此至少有一个错误显著发现（第一类错误）的概率为$P = 1 - 0.95^{10} \approx 0.40$。最后，我们考虑一个大量组的情况，比如25个，那么$K = \binom{25}{2} = 300$，$P \approx 1 - 0.95^{300} = 0.9999998 \approx 1$。概率几乎为100%，因此即使没有显著差异，也会有一些两两比较被发现是显著的。

在下面的模拟中，我们取25个班级（每个班级30人），其分数服从*相同*的正态分布。这是随机化的，但在300次两两比较中，有3到20次甚至更多次被发现显著不同，尽管组分布完全相同。因此，如果你观察25个样本均值，找出最不同的那些，并进行样本均值比较检验，即使各组实际上相同，你也肯定会发现显著差异。因此，通过肉眼检查所有数据（非正式检验）并挑选最不同的那些也是不正确的。这被称为*数据窥探*或*数据挖掘*，会导致错误的结论。

```python
import numpy as np; from scipy.stats import t;
mu = 70; sig = 20; k = 25; n =30; alpha = 0.05
xbar = np.repeat(0,k+1); s = np.repeat(0,k+1);
for j in range(1,k+1) :
    scores = np.random.normal(loc=mu,scale=sig,size=n)
    xbar[j] = np.mean(scores)
    s[j] = np.std(scores,ddof=1)

numsignif = 0
for i in range(1,k):  # note range to k-1
    for j in range((i+1),(k+1)) :
        x1 = xbar[i]; x2 = xbar[j];
        s1 = s[i]; s2 = s[j]; n1 = n; n2 = n;
        sp = np.sqrt( ((n1-1)*s1**2+  # pooled sd
                       (n2-1)*s2**2)/(n1+n2-2) );
        SE = sp*np.sqrt(1/n1+1/n2); # standard error
        df1 = n1+n2-2;              # degree of freedom
        difference = x1-x2;  # sample means difference
        t1 = (difference-0)/SE; # standardized t
        pval2 = 2*(1-t.cdf(np.abs(t1),df=df1));
        if ( pval2 < alpha ) :
            numsignif = numsignif+1

import math
K = math.comb(k,2)  # number of pairwise comparisons
print('Out of K = ',K,'pairwise combinations',
      numsignif, ' significant')
print(' fraction = numsignif/K = ', numsignif/K)
```

Out of K = 300 pairwise combinations 22 significant
fraction = numsignif/K = 0.07333333333333333

相反，一个*综合*方差分析（ANOVA）检验检查任何一对组之间是否存在显著差异。
$H0: \mu_1 = \mu_2 = \mu_3 = ... = \mu_k$ - 所有组的平均结果相同
$H1$：至少有一个均值不同。（注意，这并不意味着所有均值都必须不同。）
这第一个检验被称为*单因素*ANOVA，因为组别是一个具有k个水平的分类变量。

ANOVA的假设：
1) 组内观测值相互独立。
2) 每个组近似服从正态分布。
3) 各组的总体标准差相同（组间变异性相似）。

独立性假设非常重要。违反它的一种方式是如果对每个受试者获得多次观测值。这需要重复测量ANOVA（在后面章节考虑），它是配对t检验的推广。另一方面，轻微违反正态性假设的后果并不严重（稳健检验，就像t检验一样）。类似地，适度违反组间方差相等的假设也不会严重影响ANOVA。也有不假设正态性和方差相等的非参数ANOVA模型，我们稍后也会考虑。

为什么在比较均值时要分析方差？如果组内变异性（由方差表示）远小于组间变异性，那么均值应该显著不同。相反，如果组内变异性大于或与组间变异性相当，则均值没有显著差异。

ANOVA的计算很复杂，总是在软件中完成，但为了理解主要思想，我们考虑一个非常小的例子，逐步进行。假设有三个非常小的班级A、B和C，学生的分数如下。

```python
import numpy as np
k = 3 # number of groups
A = [79,74,67,48,74,67]
B = [92,84,73,84,74]
C = [62,74,81,62]
print("Group means: {:.2f},{:.2f},{:.2f}".format(np.mean(A),np.mean(B),np.mean(C)))
print("Group std: {:.2f},{:.2f},{:.2f}".format(np.std(A,ddof=1),np.std(B,ddof=1),
           np.std(C,ddof=1)))
print("Group sizes: ",len(A),len(B),len(C))
```

Group means: 68.17,81.40,69.75
Group std: 10.91,7.92,9.39
Group sizes: 6 5 4

基于所有15个分数的总均值是

```python
print("Grand mean = {:.2f} ".format(np.mean(A+B+C)))
```

Grand mean = 73.00

有k = 3个组（班级），因此组间自由度为$df_G = 3 - 1 = 2$。类似于标准样本方差，**组间**变异性通过各组均值与总均值之差的平方和来评估

各组均值与按样本量加权的总体总均值：

$$SSG = \sum_{i=1}^{k} n_i(\bar{x}_i - \bar{x})^2 = 6(68.17 - 73)^2 + 5(81.4 - 73)^2 + 4(69.75 - 73)^2 = 535.22$$

组间均方方差 $MSG$ 是 $SSG$ 除以相应的自由度，等于：

$$MSG = \frac{SSG}{df_G} = \frac{535.22}{2} = 267.61$$

组内变异是残差（误差）之间的变异，即偏离组均值的偏差，因此误差平方和为

$$SSE = \sum_{A}(x_i - \bar{x}_A)^2 + \sum_{B}(x_i - \bar{x}_B)^2 + \sum_{C}(x_i - \bar{x}_C)^2 = \frac{n_A - 1}{n_A - 1}\sum_{A}(x_i - \bar{x}_A)^2 + \frac{n_B - 1}{n_B - 1}\sum_{B}(x_i - \bar{x}_B)^2 + \frac{n_C - 1}{n_C - 1}\sum_{C}(x_i - \bar{x}_C)^2 = (n_A - 1)s_A^2 + (n_B - 1)s_B^2 + (n_C - 1)s_C^2 = \sum_{i=1}^{k}(n_i - 1)s_i^2$$

在我们的例子中，SSE 变为：

$$SSE = (6 - 1)10.91^2 + (5 - 1)7.92^2 + (4 - 1)9.39^2 = 1110.78$$

组内自由度由各组自由度之和组成：

$$df_E = df_1 + df_2 + ... + df_k = (n_1 - 1) + (n_2 - 1) + ... + (n_k - 1) = n - k = 15 - 3 = 12$$

组内均方误差是误差平方和 SSE 除以相应的自由度：

$$MSE = \frac{SSE}{df_E} = \frac{1110.78}{12} = 92.57$$

我们现在有了组间（MSG）和组内（MSE）的可比变异度量。比值 $F = \frac{MSG}{MSE}$ 服从自由度为 $df_G$ 和 $df_E$ 的 F 分布。下图显示了我们案例中自由度为 $df_G = 2$ 和 $df_E = 12$ 的 F 分布。F 比值为：

$$F = \frac{MSG}{MSE} = \frac{267.61}{92.57} = 2.89$$

## 单因素方差分析 (ANOVA)

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import f
#x-axis ranges from 0 to 20 with .001 steps
x = np.arange(0, 12, 0.01)
#plot F-distribution with 2 and 12 degrees of freedom
plt.plot(x, f.pdf(x, dfn=2, dfd=12))
xR=np.arange(2.89,12,0.01)
plt.fill_between(xR,f.pdf(xR,dfn=2, dfd=12),color='r')
```

![](img/b901cac121f3ef121344c43ebcb162e0_13_0.png)

类似于 $\chi^2$ 分布，F 是一族依赖于自由度的分布，其 p 值尾部仅在右侧，因为 $F = \frac{MSG}{MSE} > 0$ 始终成立。如果均值存在显著差异，样本均值的变异（MSG）相对于组内变异（MSE）较大，因此 F 远大于 1 且 p 值较小，这意味着有强有力的证据反对均值相等的原假设。反之，假设均值没有显著差异。在这种情况下，组间平均变异（MSG）与组内平均变异（MSE）相似，因此 F 接近 1（p 值较大）。在我们的例子中：

$$F = \frac{MSG}{MSE} = \frac{267.61}{92.57} = 2.89$$

这个 $F$ 值相当接近 1，导致 p 值 = 0.094 > 0.05。因此，没有理由拒绝 $H_0: \mu_A = \mu_B = \mu_C$（均值相等），考虑到样本量极小，这并不太令人惊讶。方差分析的计算结果总结在 ANOVA 表中：

```python
import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/ANOVATable.JPG'
page = requests.get(url); Image.open(BytesIO(page.content))
```

| | Df | Sum Sq | Mean Sq | F value |
|---|---|---|---|---|
| Group | $df_G = k - 1$ | $SSG = \sum_{i=1}^k n_i(\bar{x}_i - \bar{x})^2$ | $MSG = \frac{1}{df_G} SSG$ | $F = \frac{MSG}{MSE}$ |
| Residuals | $df_E = n - k$ | $SSE = \sum_{i=1}^k(n_i - 1)s_i^2$ | $MSE = \frac{1}{df_E} SSE$ | |
| Total | $df_T = n - 1$ | $SST = \sum_{i=1}^n(x_i - \bar{x})^2$ | | |

此表的最后一行包含总自由度 $df_T = df_G + df_E$ 和总平方和 $SST = SSG + SSE$。事实上，在数理统计课程中，方差分析的推导始于

$$SST = \sum_{j=1}^n (x_j - \bar{x})^2$$

对所有分数与总均值的平方差求和，无论分组，然后将其分解为组间（处理）和组内（误差）方差之和。

正如我们在比较均值的背景下所讨论的，除了观察到的 p 值外，还需要一个 **效应量** 的度量。低 p 值可能只是大样本量的结果。

$$效应量 = \eta^2 = \frac{SS\ 处理}{SS\ 总}$$

它是归因于处理的变异或方差的比例。在我们的例子中，处理效应是班级效应；因此

$$\eta^2 = \frac{SS\ 处理}{SS\ 总} = \frac{535.22}{535.22 + 1110.78} \approx 0.33$$

因此，大约 33% 的考试分数方差可归因于班级差异。Cohen 的 $\eta^2$ 指南指出，0.01 是小效应，0.06 是中等效应，0.14 是大效应。在我们的例子中，$\eta^2 = 0.33$，这是一个大效应。这也意味着因变量 33% 的变化可以由自变量解释。

## 示例

再次考虑 HELPrct 文件，并在 1% 的显著性水平下检验不同物质的平均抑郁 cesd 分数是否存在显著差异。

## 单因素方差分析 (ANOVA)

解答：
有三种物质——酒精、可卡因和海洛因，因此需要使用方差分析来比较均值。下图显示了按组分隔的直方图和箱线图。Levene 检验用于检查组方差的相等性，Shapiro 检验用于检查每组的正态性假设。

H0: $\mu_1 = \mu_2 = \mu_3$（假设成立）
H1: 至少有一个均值不同。

```python
import pandas as pd; import numpy as np
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)
import seaborn as sns
sns.boxplot(x="substance", y="cesd", data=mydata)
```

![](img/b901cac121f3ef121344c43ebcb162e0_15_0.png)

```python
# Histograms, means, etc... by groups
mydata['cesd'].hist(by=mydata['substance'], edgecolor="black")
print("Mean by substance: \n")
print(mydata.groupby('substance')['cesd'].mean())
```

```python
print("\nStandard deviation by substance: \n")
print(mydata.groupby('substance')['cesd'].std(ddof=1))
print("\nLength by substance: \n")
print(mydata.groupby('substance')['cesd'].size())
print("\nDescribe by substance: \n")
print(mydata.groupby('substance')['cesd'].describe().round(1))
print('\n')
```

按物质分组的均值：

substance
alcohol    34.372881
cocaine    29.421053
heroin     34.870968
Name: cesd, dtype: float64

按物质分组的标准差：

substance
alcohol    12.050413
cocaine    13.397403
heroin     11.198118
Name: cesd, dtype: float64

按物质分组的样本量：

substance
alcohol    177
cocaine    152
heroin     124
Name: cesd, dtype: int64

按物质分组的描述性统计：

| substance | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| alcohol | 177.0 | 34.4 | 12.1 | 4.0 | 26.0 | 36.0 | 42.0 | 58.0 |
| cocaine | 152.0 | 29.4 | 13.4 | 1.0 | 19.0 | 30.0 | 39.0 | 60.0 |
| heroin | 124.0 | 34.9 | 11.2 | 4.0 | 28.0 | 35.0 | 43.0 | 56.0 |

![](img/b901cac121f3ef121344c43ebcb162e0_17_0.png)

![](img/b901cac121f3ef121344c43ebcb162e0_17_1.png)

![](img/b901cac121f3ef121344c43ebcb162e0_17_2.png)

```python
# Levene and Shapiro tests:
import scipy as sp
group1 = mydata[mydata['substance']=='alcohol']['cesd']
group2 = mydata[mydata['substance']=='cocaine']['cesd']
group3 = mydata[mydata['substance']=='heroin']['cesd']
print(sp.stats.levene(group1,group2,group3))
print("Shapiro Normality test for 3 groups:")
print(sp.stats.shapiro(group1))
print(sp.stats.shapiro(group2))
print(sp.stats.shapiro(group3))
```

LeveneResult(statistic=2.4620467678752496, pvalue=0.08640810091620722)
Shapiro Normality test for 3 groups:
ShapiroResult(statistic=0.9864528481125129, pvalue=0.08590054335177581)
ShapiroResult(statistic=0.984907377964012, pvalue=0.09624909671465955)
ShapiroResult(statistic=0.9816540424122983, pvalue=0.09046788941466044)

ANOVA的假设条件得到满足。最重要的是，药物滥用组之间相互独立。其次，从图表或Shapiro检验（所有p值 > 0.05）可以看出，各组的正态性未被违反。此外，图表显示变异性相似，且Levene检验的p值大于0.05。无论如何，ANOVA对正态性和方差齐性假设的违反具有稳健性。

所有繁琐的ANOVA计算均由下方的**statsmodels**函数`ols()`完成。此外，根据平方和，我们计算出效应量 = 0.038，属于小到中等效应。

```python
import statsmodels.api as sm  # load anove api
from statsmodels.formula.api import ols
model = ols('cesd ~ substance', data=mydata).fit()
print(sm.stats.anova_lm(model).round(4))
```

| | df | sum_sq | mean_sq | F | PR(>F) |
|---|---|---|---|---|---|
| substance | 2.0 | 2704.1121 | 1352.0561 | 8.9363 | 0.0002 |
| Residual | 450.0 | 68084.3779 | 151.2986 | NaN | NaN |

```python
EffectSize = 2704.11/(2704.11+68084.38);
print('EffectSize = {:.3f}'.format(EffectSize))
# medium according to Cohen's scale
```

EffectSize = 0.038

上表显示了*组间*（substance）和*组内*（Residual）平方和，以及由此得到的p值 < 0.01 = α，因此有足够证据拒绝初始假设 H0: μ1 = μ2 = μ3。所以，各组均值之间存在显著差异，但具体是哪些组呢？我们之前说过，成对比较是不可接受的。然而，一旦ANOVA显示均值之间存在显著差异，就可以使用多种修正的成对比较技术来找出实际存在差异的组。最简单的方法是Bonferroni校正，即只需将显著性水平α除以成对比较的次数 K = k(k-1)/2（k是组数）。这种方法通常过于保守，往往会降低检验的效能。Tukey HSD检验在p值中已包含调整，用于处理成对比较。

```python
# Tukey pairwise comparisons
from statsmodels.stats.multicomp import \
    (pairwise_tukeyhsd,MultiComparison)
post = pairwise_tukeyhsd(mydata['cesd'],mydata['substance'])
print(post)
```

Multiple Comparison of Means - Tukey HSD, FWER=0.05
================================================================================
group1  group2  meandiff p-adj   lower   upper  reject
--------------------------------------------------------------------------------
alcohol cocaine  -4.9518  0.0009  -8.1504  -1.7533  True
alcohol heroin    0.4981  0.9362  -2.8892   3.8853  False
cocaine heroin    5.4499  0.0008   1.9498   8.95   True
--------------------------------------------------------------------------------

因此，可卡因组的平均抑郁分数与酒精组和海洛因组的均值均存在显著差异。另一方面，海洛因组和酒精组的均值没有显著差异。这与上面的箱线图非常吻合。

### 1.2 双因素方差分析

在上一节中，只有一个自变量。然而，通常存在多个自变量。针对两个因素的方差分析模型称为**双因素方差分析**。这两个因素可能同等重要，或者其中一个可能是主要的解释（**处理**）因素变量，而另一个（**区组**）变量则解释*混淆*效应。

例如，考虑一个关于不同剂量维生素C对豚鼠牙齿生长影响的经典例子（`ToothGrowth`）。每只豚鼠接受三种可能剂量之一的维生素C（0.5、1和2毫克/天）。此外，有两种给药方式（`supp` 混淆变量）：橙汁或抗坏血酸（OJ vs. VC）。

在双因素方差分析中，总变异平方和可以分解为：

$$SST = SSG_1 + SSG_2 + SSG_{1\times2} + SSE$$

其中 $SSG_1$ 和 $SSG_2$ 分别是第一和第二因素（**主效应**）引起的变异。$SSG_{1\times2}$ 是两个因素特定组合引起的变异（**交互效应**）。最后，$SSE$ 是残差误差，即**组内变异**。当一个因素的效应*取决于*第二个因素的水平时，就存在因素间的交互效应。ANOVA表与单因素ANOVA的类似，但行数更多，对应于每个变异项。从仅考虑`dose`主处理效应的*单因素ANOVA*开始，逐步构建我们的模型是很有指导意义的，如下所示。注意，在下面的代码中，我们必须使用`.astype('category')`将具有3个数值水平（0.5、1和2毫克）的`dose`变量转换为分类（因子）变量。

```python
import pandas as pd; import numpy as np
url="https://raw.githubusercontent.com/vincentarelbundock/\
-Rdatasets/master/csv/datasets/ToothGrowth.csv"
mydata = pd.read_csv(url)
mydata['dose'] = mydata['dose'].astype('category')
import seaborn as sns
sns.boxplot(x="dose", y="len", data=mydata)
```

<Axes: xlabel='dose', ylabel='len'>

![](img/b901cac121f3ef121344c43ebcb162e0_20_0.png)

```python
# Histograms for each group
import warnings  # remove future warning
warnings.simplefilter(action='ignore', \
                      category=FutureWarning)
mydata['len'].hist(by=mydata['dose'],\
                   edgecolor="black")
print(mydata.groupby('dose')['len']. \
                  describe().round(1))
```

| dose | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| 0.5 | 20.0 | 10.6 | 4.5 | 4.2 | 7.2 | 9.8 | 12.2 | 21.5 |
| 1.0 | 20.0 | 19.7 | 4.4 | 13.6 | 16.2 | 19.2 | 23.4 | 27.3 |
| 2.0 | 20.0 | 26.1 | 3.8 | 18.5 | 23.5 | 26.0 | 27.8 | 33.9 |

![](img/b901cac121f3ef121344c43ebcb162e0_21_0.png)

```python
import scipy as sp  # Levene and Shapiro tests
group1 = mydata[mydata['dose']==0.5]['len']
group2 = mydata[mydata['dose']==1]['len']
group3 = mydata[mydata['dose']==2]['len']
print(sp.stats.levene(group1,group2,group3))
print("Shapiro Normality test for 3 groups:")
print(sp.stats.shapiro(group1))
print(sp.stats.shapiro(group2))
print(sp.stats.shapiro(group3))
```

LeveneResult(statistic=0.6457341109631506, pvalue=0.5280694573759905)
Shapiro Normality test for 3 groups:
ShapiroResult(statistic=0.9406450941776402, pvalue=0.24660148710022206)
ShapiroResult(statistic=0.9313431437348568, pvalue=0.16388214250707706)
ShapiroResult(statistic=0.9777535387900971, pvalue=0.901911496153141)

所有p值都远高于0.05，因此各组正态性以及方差齐性的假设均成立。此外，各组在设计上是独立的。

```python
# ANOVA test
import statsmodels.api as sm
from statsmodels.formula.api import ols
model1 = ols('len ~ dose', data=mydata).fit()
print(sm.stats.anova_lm(model1).round(2))
```

| | df | sum_sq | mean_sq | F | PR(>F) |
|---|---|---|---|---|---|
| dose | 2.0 | 2426.43 | 1213.22 | 67.42 | 0.0 |
| Residual | 57.0 | 1025.78 | 18.00 | NaN | NaN |

```python
# Post Hoc Tukey test
from statsmodels.stats.multicomp \
    import (pairwise_tukeyhsd,MultiComparison)
post = pairwise_tukeyhsd(mydata['len'], mydata['dose'])
print(post)
```

Multiple Comparison of Means - Tukey HSD, FWER=0.05
=====================================================
group1 group2 meandiff p-adj lower upper reject
-----------------------------------------------------
0.5 1.0 9.13 0.0 5.9018 12.3582 True
0.5 2.0 15.495 0.0 12.2668 18.7232 True
1.0 2.0 6.365 0.0 3.1368 9.5932 True
-----------------------------------------------------

上面代码中的ANOVA表给出了组间（*dose*）和组内（Residual）平方和，以及p值 < 0.05 = α，因此我们得出结论，有足够证据拒绝均值相等的初始假设。至少有一个均值不同。事实上，Tukey检验显示所有成对差异均显著不同。

接下来，让我们添加描述维生素C如何供给动物的给药方式（*supp*）变量，但暂不包含交互项。

```python
import seaborn as sns
sns.boxplot(x="dose", y="len", \
            hue="supp", data=mydata)
```

<Axes: xlabel='dose', ylabel='len'>

## 双因素方差分析

![](img/b901cac121f3ef121344c43ebcb162e0_23_0.png)

```python
print(mydata.groupby(['dose', 'supp'])['len'].describe().round(1))  # 按组汇总数据
```

| dose | supp | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|---|
| 0.5 | OJ | 10.0 | 13.2 | 4.5 | 8.2 | 9.7 | 12.2 | 16.2 | 21.5 |
| 0.5 | VC | 10.0 | 8.0 | 2.7 | 4.2 | 6.0 | 7.2 | 10.9 | 11.5 |
| 1.0 | OJ | 10.0 | 22.7 | 3.9 | 14.5 | 20.3 | 23.5 | 25.6 | 27.3 |
| 1.0 | VC | 10.0 | 16.8 | 2.5 | 13.6 | 15.3 | 16.5 | 17.3 | 22.5 |
| 2.0 | OJ | 10.0 | 26.1 | 2.7 | 22.4 | 24.6 | 26.0 | 27.1 | 30.9 |
| 2.0 | VC | 10.0 | 26.1 | 4.8 | 18.5 | 23.4 | 26.0 | 28.8 | 33.9 |

```python
import scipy as sp  # Levene 和 Shapiro 检验
group1 = mydata[(mydata['dose']==0.5) & (mydata['supp']=='VC')]['len']
group2 = mydata[(mydata['dose']==0.5) & (mydata['supp']=='OJ')]['len']
group3 = mydata[(mydata['dose']==1) & (mydata['supp']=='VC')]['len']
group4 = mydata[(mydata['dose']==1) & (mydata['supp']=='OJ')]['len']
group5 = mydata[(mydata['dose']==2) & (mydata['supp']=='VC')]['len']
group6 = mydata[(mydata['dose']==2) & (mydata['supp']=='OJ')]['len']
```

```python
print(sp.stats.levene(group1,group2,group3,group4,group5,group6))
print("6个组的Shapiro正态性检验：")
print(sp.stats.shapiro(group1))
print(sp.stats.shapiro(group2))
print(sp.stats.shapiro(group3))
print(sp.stats.shapiro(group4))
print(sp.stats.shapiro(group5))
print(sp.stats.shapiro(group6))
```

LeveneResult(statistic=1.7085782331448907, pvalue=0.14836058592870574)
6个组的Shapiro正态性检验：
ShapiroResult(statistic=0.889996871535131, pvalue=0.16956272671385486)
ShapiroResult(statistic=0.8927435252939755, pvalue=0.18204078965592319)
ShapiroResult(statistic=0.90834050744205, pvalue=0.269785508661854)
ShapiroResult(statistic=0.9266004163461353, pvalue=0.4152982817500704)
ShapiroResult(statistic=0.9732764184902006, pvalue=0.9194496739224957)
ShapiroResult(statistic=0.9625751906092406, pvalue=0.8147908229828051)

再次，所有p值都远大于0.05，因此各组正态性和方差相等的假设成立。

```python
import statsmodels.api as sm  # 方差分析
from statsmodels.formula.api import ols
model2 = ols('len ~ dose+supp', data=mydata).fit()
print(sm.stats.anova_lm(model2).round(2))
```

| | df | sum_sq | mean_sq | F | PR(>F) |
|---|---|---|---|---|---|
| dose | 2.0 | 2426.43 | 1213.22 | 82.81 | 0.0 |
| supp | 1.0 | 205.35 | 205.35 | 14.02 | 0.0 |
| Residual | 56.0 | 820.43 | 14.65 | NaN | NaN |

```python
from statsmodels.stats.multicomp import (pairwise_tukeyhsd, MultiComparison)
post = pairwise_tukeyhsd(mydata['len'], mydata['dose'])
print(post)  # 对剂量的Tukey检验
post = pairwise_tukeyhsd(mydata['len'], mydata['supp'])
print(post)  # 对补充剂的Tukey检验
```

```
Multiple Comparison of Means - Tukey HSD, FWER=0.05
=====================================================

group1 group2 meandiff p-adj   lower   upper  reject
-----------------------------------------------------
    0.5    1.0    9.13   0.0   5.9018  12.3582   True
    0.5    2.0   15.495  0.0  12.2668  18.7232   True
    1.0    2.0    6.365  0.0   3.1368   9.5932   True
-----------------------------------------------------
```

```
Multiple Comparison of Means - Tukey HSD, FWER=0.05
=====================================================

group1 group2 meandiff p-adj   lower   upper  reject
-----------------------------------------------------
    OJ     VC    -3.7  0.0604  -7.567  0.167  False
-----------------------------------------------------
```

代码中的方差分析表给出了所有组间（*剂量*和*补充剂*）和组内（残差）的平方和，并且两个主效应的p值都小于0.05 = α，因此我们得出结论，有足够的证据拒绝剂量和补充剂两个主效应均值相等的初始假设。至少有一个均值是不同的。Tukey检验显示了哪些组是不同的。

最后，添加*剂量*和*补充剂*变量之间的交互项，该交互项描述了在不同剂量下维生素C是如何提供给动物的。

```python
import statsmodels.api as sm
from statsmodels.formula.api import ols
model12 = ols('len ~ dose + supp + dose*supp',
              data=mydata).fit()
print(sm.stats.anova_lm(model12).round(2))
```

| | df | sum_sq | mean_sq | F | PR(>F) |
|---|---|---|---|---|---|
| dose | 2.0 | 2426.43 | 1213.22 | 92.00 | 0.00 |
| supp | 1.0 | 205.35 | 205.35 | 15.57 | 0.00 |
| dose:supp | 2.0 | 108.32 | 54.16 | 4.11 | 0.02 |
| Residual | 54.0 | 712.11 | 13.19 | NaN | NaN |

```python
from statsmodels.graphics.factorplots import interaction_plot
intractplot = interaction_plot(x=mydata['dose'],
    trace=mydata['supp'], response=mydata['len'],
    colors=["red", "blue"], markers=["D", "^"])
```

![](img/b901cac121f3ef121344c43ebcb162e0_26_0.png)

代码中的方差分析表显示了组间（*剂量*和*补充剂*）和组内（残差）的离差平方和。两个变量*补充剂*和*剂量*的主效应p值都非常小 < 0.001，因此它们都是显著的。因此，根据这两个变量，均值存在差异。此外，交互项的p值 < 0.05，因此交互作用也是显著的（这也可以从交互图中*非平行且相交的线*看出）。交互作用意味着在*补充剂*的不同水平上，*剂量*的影响存在差异。具体来说，在较低剂量0.5和1毫克时，OJ的给药方式比VC产生更高的牙齿长度，但在2毫克时，它们是相同的。需要注意的是，交互图中的非平行线几乎总是存在的，因为它基于样本。我们一如既往地兴趣不在于样本交互，而在于总体交互。交互项的显著性检验回答了这个问题。顺便说一句，有些例子中交互项可能是显著的，但主效应不显著。考虑到交互作用的显著性，我们不能移除那个不显著的主效应。事实上，*交互项应该总是首先被解释*。

注意我们的模型中**方差是如何划分的**。在以*剂量*为唯一变量的单因素方差分析中，组间*C(dose)*离差平方和（SS）相对于总均值约为2426.43，组内剩余的SS（残差）为1025.78。在不含交互项的双因素方差分析中，*剂量*的组间SS仍然是相同的 – 2426.43，但残差被拆分为另一个*补充剂*的组间SS（等于205.35）和新的、更小的组内SS（残差）820.425。最后，当我们引入交互项时，残差再次被拆分为交互作用平方和$SS(dose : supp)$（等于108.319）和剩余的组内SS（残差）（等于712.106）。每种情况下的自由度也被划分。计算了均方项$MS = \frac{SS}{df}$，并评估了效应的F比率$\frac{MS_{effect}}{MS_{within(residual)}}$，随着$MS_{within(residual)}$不断减小，导致更高的F统计量和更低的p值。

我们通过绘制原始数据以及使用Levene和Shapiro检验在一定程度上检查了方差分析的假设，但在模型运行后，必须使用statsmodels的qqplot()函数实现的分位数图（如下所示）检查残差的正态性。残差图显示了样本分位数与正态分布分位数的对比。点非常接近直线，表明由于常规抽样误差，与正态性只有很小的偏差。因此，残差的正态性假设成立。

```python
import statsmodels.api as sm
res = model12.resid
fig = sm.qqplot(res, line='s')
```

![](img/b901cac121f3ef121344c43ebcb162e0_27_0.png)

### 1.3 重复测量方差分析

到目前为止讨论的方差分析模型中，我们一直假设不同自变量水平上的观测值是独立的——即它们之间没有相关性。当个体被随机分配到每个条件时，这个假设通常是有效的，确保任何潜在的*干扰*因素在各组之间均匀分布。然而，在**重复测量设计**中，每个参与者都暴露于实验的所有条件。因此，独立性假设*不*成立，因为相同的个体在多个条件下贡献数据。这种设计本质上控制了个体差异，自动考虑了干扰变量。因此，条件之间的变异性不能归因于个体之间的差异。例如，考虑一项测量饮酒前后反应时间的研究。一些参与者可能天生反应更快或更慢。在被试间设计中，这种个体特征可能会使一组的平均反应时间相对于另一组产生偏差。相比之下，在重复测量设计中，同一个参与者贡献了两个条件的数据。因此，他们的个人特征对所有测量的影响是均等的。重复测量方差分析可以估计并减去这种个体水平的方差，更精确地分离出实验操作的效果。

重复测量方差分析有一个额外的*球形度假设*，要求每对条件中个体得分差异的方差在所有条件对之间近似相等（见下表）。这个假设在重复测量实验中经常被违反。Mauchly球形度检验检查给定数据是否违反了球形度假设（p值 < 0.05）。有Greenhouse-Geiser和一些其他可能的校正方法，但Python的AnovaRM尚未实现它们。通常，重复测量方差分析对球形度假设的适度违反是稳健的。

| 患者 | A | B | C | A-B | A-C | B-C |
|---|---|---|---|---|---|---|
| 1 | 32 | 29 | 21 | 3 | 11 | 8 |
| 2 | 36 | 31 | 27 | 5 | 9 | 4 |
| 3 | 25 | 25 | 22 | 0 | 3 | 3 |
| 4 | 19 | 26 | 20 | -7 | -1 | 6 |

让我们考虑一个基于假设数据集的例子，该数据集包含所有参与者进行的四个认知测试。重复测量方差分析产生的F比率、自由度和p值格式与被试间方差分析类似。注意数据最初是宽格式的，并且`pd.melt()` 用于将数据转换为测试和绘图所需的长格式。

```python
import pandas as pd
import numpy as np
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/MyRepeatANOVAdata3.csv"
mydata = pd.read_csv(url)
print(pd.DataFrame.head(mydata))
# NOTE wide format has to be melted to long.
mydata = pd.melt(mydata,var_name='test',
                 value_name='score')
# tiling produces 4 sets of 1,2,..60:
mydata['person'] =np.tile(np.arange(1,61),4)
mydata['test'] = mydata['test'].astype('category')
print(mydata)

import seaborn as sns
sns.boxplot(x="test", y="score", data=mydata)
```

```
   test1  test2  test3  test4
0    113    121    104    115
1    107    115     99    108
2    107    108    104     95
3     99     95    101    116
4    118    116    116     99
      test  score  person
0    test1    113       1
1    test1    107       2
2    test1    107       3
3    test1     99       4
4    test1    118       5
..     ...    ...     ...
235  test4     88      56
236  test4    114      57
237  test4     87      58
238  test4    117      59
239  test4    111      60

[240 rows x 3 columns]
```

```
<Axes: xlabel='test', ylabel='score'>
```

![](img/b901cac121f3ef121344c43ebcb162e0_30_0.png)

```python
import warnings  # remove future warning
warnings.simplefilter(action='ignore', category=FutureWarning)
print(mydata.groupby('test')['score'].describe().round(1))
```

| test | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| test1 | 60.0 | 102.8 | 13.3 | 78.0 | 92.5 | 101.5 | 113.0 | 127.0 |
| test2 | 60.0 | 108.9 | 14.2 | 75.0 | 98.5 | 108.0 | 119.5 | 135.0 |
| test3 | 60.0 | 96.1 | 13.0 | 67.0 | 87.8 | 98.0 | 106.0 | 122.0 |
| test4 | 60.0 | 101.6 | 14.9 | 66.0 | 90.0 | 103.0 | 112.0 | 135.0 |

```python
import scipy as sp  # Levene and Shapiro tests
group1 = mydata[mydata['test']=='test1']['score']
group2 = mydata[mydata['test']=='test2']['score']
group3 = mydata[mydata['test']=='test3']['score']
group4 = mydata[mydata['test']=='test4']['score']
print(sp.stats.levene(group1,group2,group3,group4))
print("Shapiro Normality test for 6 groups:")
print(sp.stats.shapiro(group1))
print(sp.stats.shapiro(group2))
print(sp.stats.shapiro(group3))
print(sp.stats.shapiro(group4))
```

LeveneResult(statistic=0.33909933748808785, pvalue=0.7970761727270438)

## 重复测量方差分析

Shapiro Normality test for 6 groups:
ShapiroResult(statistic=0.9700221951673282, pvalue=0.14629105937826603)
ShapiroResult(statistic=0.9795426642101868, pvalue=0.40949792767685567)
ShapiroResult(statistic=0.9826225530919241, pvalue=0.5488938092245741)
ShapiroResult(statistic=0.9732914605333403, pvalue=0.21082153649227503)

所有 p 值均大于 0.05，表明至少正态性和方差齐性的假设成立。如前所述，球形性假设检验及必要的校正目前在 Python 中尚未实现。下面实现了 `AnovaRM()`：

```python
from statsmodels.stats.anova import AnovaRM
print(AnovaRM(data = mydata, depvar = 'score',
    subject = 'person',within = ['test']).fit())
```

```
Anova
=====================================
    F Value Num DF  Den DF  Pr > F
-------------------------------------
test 13.4956 3.0000 177.0000 0.0000
=====================================
```

F 统计量较高，等于 13.49，基于 3 和 177 的自由度进行评估。所得 p 值至少低于 0.00001，因此我们可以拒绝四次测试平均分相等的原假设。我们有推断性证据表明，响应变量的平均值在不同试验中并不相同。

鉴于有四组，存在 $\binom{4}{2} = 6$ 个两两比较。因此，对于临界值 $\alpha$ 的 Bonferroni 校正为 $0.05/6 = 0.008333$。下面的代码查看了六个两两*配对* t 检验。

```python
from scipy import stats
print("6 pairwise t-tests with Bonferroni")
print(" correction, 0.05/6 = ", 0.05/6)
print(stats.ttest_rel(group1, group2,
                     alternative='two-sided'))
print(stats.ttest_rel(group1, group3,
                     alternative='two-sided'))
print(stats.ttest_rel(group1, group4,
                     alternative='two-sided'))
print(stats.ttest_rel(group2, group3,
                     alternative='two-sided'))
print(stats.ttest_rel(group2, group4,
                    alternative='two-sided'))
print(stats.ttest_rel(group3, group4,
                    alternative='two-sided'))
```

```
6 pairwise t-tests with Bonferroni
correction, 0.05/6 = 0.008333333333333333
TtestResult(statistic=-7.179371542374753, pvalue=1.3441962859864485e-09, df=59)
TtestResult(statistic=8.755455101174096, pvalue=2.9261118465183804e-12, df=59)
TtestResult(statistic=0.4388178879796653, pvalue=0.6623963023789322, df=59)
TtestResult(statistic=8.19385508759274, pvalue=2.5740020019158868e-11, df=59)
TtestResult(statistic=2.6445890165002646, pvalue=0.01046384296927085, df=59)
TtestResult(statistic=-2.1669519541883204, pvalue=0.034287750837270786, df=59)
```

test1 与 test2 和 test3 在任何水平上都有显著差异，而与 test4 在任何水平上都没有差异。test2 与 test3 在任何水平上都有差异。test2 与 test4 在 Bonferroni 水平上没有差异，test3 与 test4 也没有差异。

### 1.4 克鲁斯卡尔-沃利斯检验

方差分析（ANOVA）与 t 检验类似，对于偏离正态性和组间方差齐性的情况通常相当稳健。然而，如果样本量较小和/或严重偏态，我们可能需要使用非参数类似方法。非参数检验不假设正态分布或方差齐性。克鲁斯卡尔-沃利斯单因素方差分析是参数性参与者间方差分析的非参数等效方法。它是曼-惠特尼检验从两个独立组到三个或更多独立组的扩展。与曼-惠特尼检验类似，它基于分数的秩次，检验旨在寻找组间的显著差异。

克鲁斯卡尔-沃利斯检验首先对所有分数进行排序，不考虑分组。然后计算每个组内的秩和与平均秩。接着使用卡方检验进行比较。如果组间没有显著差异（原假设），则各组应具有相似的秩次，因为秩次应在不同组中随机分布。备择（实验）假设是组间秩次存在差异。

在下面的文件中，我们有三个非常小的组，分布有些偏态，且无法评估正态性。

```python
import pandas as pd
import numpy as np
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/K_W_median267.csv"
mydata = pd.read_csv(url); print(mydata)
import seaborn as sns
sns.boxplot(x="group", y="score", data=mydata)
```

```
   group  score
0      1      4
1      1      3
2      1      4
3      1      4
4      1      4
5      1      5
6      1      2
7      1      3
8      2      5
9      2      5
10     2      5
11     2      7
12     2      6
13     2      4
14     2      7
15     2      4
16     3      8
17     3      6
18     3      6
19     3      6
20     3      7
21     3      7
22     3      7
23     3      9
24     3      5
25     3      6
26     3      9
```

```
<Axes: xlabel='group', ylabel='score'>
```

## 方差分析

![](img/b901cac121f3ef121344c43ebcb162e0_34_0.png)

```python
# here there are too few data points for histograms.
mydata['score'].hist(by=mydata['group'], edgecolor="black")
print(mydata.groupby('group')['score'].describe())
```

| group | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| 1 | 8.0 | 3.625000 | 0.916125 | 2.0 | 3.00 | 4.0 | 4.00 | 5.0 |
| 2 | 8.0 | 5.375000 | 1.187735 | 4.0 | 4.75 | 5.0 | 6.25 | 7.0 |
| 3 | 11.0 | 6.909091 | 1.300350 | 5.0 | 6.00 | 7.0 | 7.50 | 9.0 |

![](img/b901cac121f3ef121344c43ebcb162e0_34_1.png)

```python
# create subgroups
group1 = mydata[mydata['group']==1]['score']
group2 = mydata[mydata['group']==2]['score']
group3 = mydata[mydata['group']==3]['score']
from scipy import stats
stats.kruskal(group1, group2, group3)
```

```
KruskalResult(statistic=16.749177843232566, pvalue=0.0002306546652534611)
```

```python
print("Mean Ranks by Groups: \n")
mydata['ranks'] = mydata['score'].rank()
print(mydata.groupby('group')['ranks'].mean())
```

```
Mean Ranks by Groups:

group
1    5.500000
2   13.750000
3   20.363636
Name: ranks, dtype: float64
```

此输出显示第 1 组的平均秩最低，第 3 组最高，第 2 组居中。克鲁斯卡尔-沃利斯检验表明组间存在显著差异（p 值 < 0.05），且各组的平均秩遵循第 3 组 > 第 2 组 > 第 1 组的方向。如果需要进行两两比较，则使用曼-惠特尼检验比较各组是合适的，但需对多重检验的显著性水平进行校正。更有效的策略是使用 Nemenyi 检验作为事后检验，该检验可在 `scikit-posthocs` 包中找到：

```python
pip install scikit_posthocs --quiet;
```

```python
import scikit_posthocs as sp
sp.posthoc_nemenyi([group1, group2, group3])
```

```
          1          2          3
1  1.000000  0.107890  0.000232
2  0.107890  1.000000  0.190732
3  0.000232  0.190732  1.000000
```

我们可以看到，检验报告第 1 组和第 3 组之间存在显著差异（校正后的 p 值 < 0.05），而其他两两比较则没有显著差异。

### 1.5 弗里德曼检验

弗里德曼检验是重复测量方差分析的非参数对应方法。正如克鲁斯卡尔-沃利斯检验将曼-惠特尼检验推广到两组以上，弗里德曼检验将威尔科克森符号秩检验扩展到三个或更多相关样本。在此方法中，对于每个参与者，各条件被单独排序，然后将所有参与者的秩次求和。请注意，排序是针对每个参与者分别进行的。例如，在一个有三个条件的实验中，参与者可能将条件2排为最高，条件3排为第二，条件1排为最低。零假设认为所有条件等效，任何观察到的差异都是随机变异造成的。如果这是真的，那么各条件之间的秩分布应该相似。备择假设则认为条件之间存在差异，这将反映在各组秩值之间的显著差异上。

例如，假设我们考虑10名患者，每人服用3种不同的药物（在不同日期），并希望比较服用每种药物后的反应时间。为此，我们首先创建三个数组，包含每位患者在三种药物下的反应时间：

```python
group1 = [5, 6, 3, 4, 3, 2, 7, 7, 6, 5]
group2 = [6, 6, 8, 7, 7, 6, 4, 6, 4, 3]
group3 = [3, 4, 4, 3, 2, 2, 1, 4, 3, 2]
import pandas as pd
df = pd.DataFrame({'data1':group1,
    'data2':group2,'data3':group3});
print(df)
import seaborn as sns
sns.boxplot(data=df)
```

| | data1 | data2 | data3 |
|---|---|---|---|
| 0 | 5 | 6 | 3 |
| 1 | 6 | 6 | 4 |
| 2 | 3 | 8 | 4 |
| 3 | 4 | 7 | 3 |
| 4 | 3 | 7 | 2 |
| 5 | 2 | 6 | 2 |
| 6 | 7 | 4 | 1 |
| 7 | 7 | 6 | 4 |
| 8 | 6 | 4 | 3 |
| 9 | 5 | 3 | 2 |

接下来，我们将使用`scipy.stats`库中的`friedmanchisquare()`函数执行弗里德曼检验。我们无需转换为长格式，因为它要求输入各个组。

```python
from scipy import stats
stats.friedmanchisquare(group1, group2, group3)
```

FriedmanchisquareResult(statistic=11.736842105263165, pvalue=0.0028273340231073714)

p值小于0.05，因此可以拒绝三种药物平均反应时间相同的零假设。也就是说，有充分的证据表明，所使用的药物类型会导致反应时间的统计显著差异。

鉴于有三组，存在$\binom{3}{2} = 3$个两两比较。因此，对于临界值$\alpha$的邦费罗尼校正为$0.05/3 = 0.01667$。下面的代码查看了三个两两非参数配对威尔科克森检验。

```python
from scipy import stats
print("Bonferroni correction, 0.05/3 = ", 0.05/3)
print(stats.wilcoxon(group1, group2,
                    alternative='two-sided'))
print(stats.wilcoxon(group1, group3,
                    alternative='two-sided'))
print(stats.wilcoxon(group2, group3,
                    alternative='two-sided'))
```

Bonferroni correction, 0.05/3 = 0.016666666666666666
WilcoxonResult(statistic=14.0, pvalue=0.3122341999396282)
WilcoxonResult(statistic=2.0, pvalue=0.014363814855532255)
WilcoxonResult(statistic=0.0, pvalue=0.001953125)

group1与group2没有显著差异，但group1与group3有显著差异，group2与group3也有显著差异。

## 2 多元数据模型

在本教材第一卷中，我们研究了只有一个解释变量的简单线性回归。然而，通常情况下，响应变量取决于多个解释（预测）变量——**多元数据**。对于此类数据，有许多不同的模型，包括常规的**多元回归**和收缩方法，如**岭回归**和**套索回归**，我们将在本章中讨论。此外，以前我们也限制了响应（结果）变量为数值型。在本章中，还将考虑用于预测二元（是/否）分类响应变量的模型，如**逻辑回归**、**KNN近邻**和**支持向量分类器**。

### 2.1 多元回归

我们现在不再只有一个预测变量，而是希望根据$p > 1$个独立解释变量$x_1, x_2, ...x_p$（预测变量）的值来确定**连续响应**变量$y$的值。线性模型定义为：

$\hat{y} = E(Y|X_1 = x_1, X_2 = x_2, ...X_p = x_p) = b_0 + b_1x_1 + b_2x_2 + ... + b_px_p$ (2.1)

因此，平均预测值$\hat{y}$是预测变量$x_1, x_2, ...x_p$的线性函数，具有估计的回归系数（斜率）$b_1, b_2, ...b_p$。请注意，每个斜率$b_i$表示在**其他解释变量**保持**不变**的情况下，变量$x_i$每变化一个单位，响应变量$y$的平均变化量。

在只有一个预测变量的简单线性回归中，目标是找到“最佳拟合线”。现在，数据是多维的，响应变量与预测变量之间的关系是一个多维平面（超平面），我们无法像以前那样用带直线的简单散点图来绘制。我们希望找到最能拟合多元数据的超平面，方法是最小化平面与给定y值之间的平方距离。具体来说，$b_0, b_1, b_2, ...b_p$被确定为使*误差平方和（SSE）*或等效地*残差平方和（RSS）*最小化的值：

$SSE = RSS = \sum_{i=1}^{n} [y_i - (b_0 + b_1x_{1,i} + b_2x_{2,i} + ... + b_px_{p,i})]^2$ (2.2)

假设与简单回归假设类似。然而，对于*多元回归*，有一个额外的重要且微妙的假设——**预测变量彼此独立**。如果变量是相关的，则称为**共线性**。这样的变量高度相关，这使得难以分离共线性变量对响应的个体影响。共线性导致系数的标准误差（SE）增大，因此每个预测变量的t统计量$t = b_i/SE$减小，p值增大。因此，我们可能无法拒绝H0：$\beta_i = 0$。这意味着假设检验的功效（正确检测非零系数的概率）因共线性而降低。

检测共线性的第一步是考虑预测变量的相关矩阵。高相关性表明数据中存在共线性问题。然而，即使两两相关性适中，三个或更多变量之间也可能存在共线性——**多重共线性**。评估多重共线性的一个更好方法是计算**方差膨胀因子（VIF）**，它是拟合完整模型时$b_j$的方差与仅拟合自身时$b_j$的方差之比。如果没有观察到共线性，最小的VIF为1。根据经验法则，VIF值超过5表示存在有问题的共线性。如果共线性很高，我们可以删除或合并这些变量，因为它们在其他变量存在时是冗余的。

然而，高VIF值*并非总是*问题。例如，我们将在本章后面考虑多项式回归，其中变量$x, x^2, x^3$自然相互依赖且具有高VIF，但模型仍然有意义。类似地，如果模型包含两个变量$x, y$的交互作用，写为乘积$x \cdot y$，多重共线性（VIF）也很高。最后，在具有三个或更多类别的分类变量的情况下，如果参考类别的案例比例很小，则指示变量必然具有高VIF。解决方案只是更改参考类别。

请注意，我们在简单回归中使用$r^2$作为线性模型解释的响应变量变异性的比例：

$$r^2 = 1 - \frac{\text{残差中的变异性}}{\text{结果中的变异性}} = 1 - \frac{SSE}{SST} = 1 - \frac{\sum(y_i - \hat{y}_i)^2}{\sum(y_i - \bar{y})^2}$$

这种策略对于只有一个预测变量的情况是可以接受的；然而，对于多个预测变量，当应用于*新样本数据*时，$r^2$是模型解释的变异性的有偏估计。无论添加的新变量是否与响应相关，$r^2$总是增加。为了解决这个问题，引入了调整后的$r^2$。

$$r_{adj}^2 = 1 - \frac{\frac{SSE}{n-p-1}}{\frac{SST}{n-1}} \quad (2.3)$$

其中 $n$ 是案例数量（数据文件中的行数），$p$ 是预测变量数量（数据文件中的列数）。请注意，每个方差都除以其自由度。为了最大化 $r^2_{adj}$，我们需要最小化 $\frac{SSE}{n-p-1}$。$SSE$ 总是随着我们向模型添加新变量（无论是否显著）而减少，但由于分母中 $p$ 的增加，$\frac{SSE}{n-p-1}$ 可能会增加或减少。一旦所有相关变量都已包含在模型中，添加额外的噪声变量只会导致 $SSE$ 非常小的减少，因此 $\frac{SSE}{n-p-1}$ 将会增加，导致 $r^2_{adj}$ 下降。因此，$r^2_{adj}$ 统计量为模型中包含不必要的变量付出了代价，因此它们不会被包含在内。此外，我们通常对*新*数据的预测感兴趣，因此未调整的 $r^2$ 往往过于乐观，而调整后的 $r^2_{adj}$ 有助于纠正这种偏差。

## 示例

研究 **HELPprct** 药物滥用者数据文件中 **cesd** 对一些可能预测变量的多元线性回归模型。我们之前在第一卷的几个其他示例中介绍过这个文件。它包含 453 名患者的 31 项健康指标。它是 R 中公开可用的 mosaic 数据包的一部分。

下面的代码展示了 **cesd** 抑郁评分对几个其他变量的线性模型。**age**、**mcs**（心理健康评分）、**pcs**（身体健康评分）、**pss_fr**（感知到的朋友支持系统）是数值型变量，而 **sex**、**homeless** 和 **substance** 是分类变量，必须转换为相对于参考水平的指示变量。这个文件有很多变量，因此我们使用 `mydata[[]]` 将注意力限制在上述重要变量上。

```python
import numpy as np;  import pandas as pd
import matplotlib.pyplot as plt;
import seaborn as sns;
import statsmodels.api as sm;
from scipy.stats import pearsonr
from statsmodels.formula.api import ols

# load dataset
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)  #
print('Data Frame dimensions # rows and cols: ')
print('dimensions = ',mydata.shape)

mydata = mydata[['cesd','age','mcs','pcs',
                  'pss_fr','homeless','substance','sex']];
print('After choosing variables, dimensions:')
print('dimensions = ',mydata.shape)
# Manually create dummy variables:
mydata = pd.get_dummies(mydata, columns =
['homeless','substance','sex'],drop_first = True)
# mydata.describe()  # only numerical vars
```

数据框维度 # 行和列：
维度 =  (453, 31)
选择变量后的维度：
维度 =  (453, 8)

计算相关矩阵（针对数值型变量使用 .corr()）：

```python
r = mydata[['cesd','age','mcs','pcs','pss_fr']] \
                .corr(method='pearson'); r
```

|        | cesd       | age       | mcs       | pcs       | pss_fr    |
|--------|------------|-----------|-----------|-----------|-----------|
| cesd   | 1.000000   | 0.008371  | -0.681924 | -0.292700 | -0.183568 |
| age    | 0.008371   | 1.000000  | 0.044617  | -0.228725 | 0.080150  |
| mcs    | -0.681924  | 0.044617  | 1.000000  | 0.110457  | 0.137870  |
| pcs    | -0.292700  | -0.228725 | 0.110457  | 1.000000  | 0.076532  |
| pss_fr | -0.183568  | 0.080150  | 0.137870  | 0.076532  | 1.000000  |

可视化上述相关矩阵：

```python
sns.set(rc={'figure.figsize':(7,6)})
sns.heatmap(r,linewidth=1,annot=True,
            annot_kws={'size':10})
```

![](img/b901cac121f3ef121344c43ebcb162e0_42_0.png)

## 多元回归

使用 ols().fit 函数拟合一个完整的多元回归模型：

```python
# fit linear regression model
linear_model = ols('cesd~age+mcs+pcs+pss_fr+ \
                  homeless_housed+substance_cocaine+ \
                  substance_heroin+sex_male', data=mydata).\
    fit()
print(linear_model.summary())
print('\np-values: \n')
print(linear_model.pvalues,'\n')
```

```
OLS Regression Results                            
==============================================================================
Dep. Variable:                  cesd   R-squared:                       0.533
Model:                            OLS   Adj. R-squared:                  0.525
Method:                 Least Squares   F-statistic:                     63.47
Date:                Mon, 19 Aug 2024   Prob (F-statistic):           8.84e-69
Time:                        07:16:33   Log-Likelihood:                -1614.3
No. Observations:                 453   AIC:                             3247.
Df Residuals:                     444   BIC:                             3284.
Df Model:                           8                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     70.3540      3.330     21.130      0.000      63.810      76.898
homeless_housed[T.True]   -0.1029      0.848     -0.121      0.903      -1.770       1.564
substance_cocaine[T.True]   -2.7287      1.000     -2.729      0.007      -4.694      -0.764
substance_heroin[T.True]   -2.1050      1.067     -1.972      0.049      -4.203      -0.007
sex_male[T.True]   -2.5564      0.986     -2.592      0.010      -4.495      -0.618
age                -0.0494      0.057     -0.873      0.383      -0.161       0.062
mcs                -0.6190      0.033    -18.857      0.000      -0.684      -0.554
pcs                -0.2287      0.040     -5.647      0.000      -0.308      -0.149
pss_fr             -0.2455      0.105     -2.337      0.020      -0.452      -0.039
==============================================================================
Omnibus:                        0.028   Durbin-Watson:                   2.091
Prob(Omnibus):                  0.986   Jarque-Bera (JB):                0.006
Skew:                           0.009   Prob(JB):                        0.997
Kurtosis:                       2.996   Cond. No.                         571.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

```
p-values:

Intercept                    4.252152e-69
homeless_housed[T.True]      9.034886e-01
substance_cocaine[T.True]    6.607361e-03
substance_heroin[T.True]     4.922177e-02
sex_male[T.True]             9.850558e-03
age                          3.829855e-01
mcs                          1.082626e-58
pcs                          2.914492e-08
pss_fr                       1.989295e-02
```

方差膨胀因子 (VIFs)：

```python
# Load packages to compute VIFS
from patsy import dmatrices
from statsmodels.stats.outliers_influence \
    import variance_inflation_factor

y, X = dmatrices('cesd~age+mcs+pcs+pss_fr+ \
                 homeless_housed+substance_cocaine+\
                 substance_heroin+sex_male', data=mydata,
                 return_type='dataframe')

#calculate VIF for each explanatory variable
vif = pd.DataFrame()
vif['VIF'] = [variance_inflation_factor(X.values, i)
              for i in range(X.shape[1])]
vif['variable'] = X.columns; vif
```

| VIF | variable |
|---|---|
| 67.518752 | Intercept |
| 1.089299 | homeless_housed[T.True] |
| 1.357752 | substance_cocaine[T.True] |
| 1.379549 | substance_heroin[T.True] |
| 1.068666 | sex_male[T.True] |
| 1.157716 | age |
| 1.079507 | mcs |
| 1.159264 | pcs |
| 1.070903 | pss_fr |

上述单元格输出中的 VIF 值都不高，因此对于这个数据文件来说，多重共线性不是问题。

下一个计算单元格使用了 Prajwal Kafle 在网上提供的 LinearRegDiagnostic()，它模拟了 R 中的 plot(model) 功能。下面的诊断图显示残差没有模式且变异性恒定，因为残差没有呈现漏斗状。QQ 图显示残差几乎完美地呈正态分布（完全没有异常值，更不用说任何极端异常值了）。此外，独立观测的假设（没有时间序列）也得到了满足（Durbin-Watson 接近 2）。残差与杠杆图也显示没有极端行为（没有点超出 Cook 距离水平曲线——这里甚至看不到它们）。LinearRegDiagnostic() 也计算了 VIF 系数。没有证据表明解释变量之间存在共线性。因此，该线性模型是适用的。

## 诊断图

```python
# LinearRegDiagnostic()
```

```python
cls = LinearRegDiagnostic(linear_model)
vif, fig, ax = cls()
print(vif)
```

![](img/b901cac121f3ef121344c43ebcb162e0_45_0.png)

| 特征 | VIF 因子 |
|---|---|
| sex_male[T.True] | 1.07 |
| pss_fr | 1.07 |
| mcs | 1.08 |
| homeless_housed[T.True] | 1.09 |
| age | 1.16 |
| pcs | 1.16 |
| substance_cocaine[T.True] | 1.36 |
| substance_heroin[T.True] | 1.38 |
| Intercept | 67.52 |

整体 ANOVA F 统计量检验高度显著。

对于多元回归，假设检验是针对每个系数（斜率）分别进行的。
H0: $\beta_j = 0$，$x_j$ 的系数（斜率）为零，无显著关系。
H1: $\beta_j \neq 0$，$x_j$ 的系数（斜率）不为零，存在显著关系。
代码为每个变量以及分类预测变量的每个指示变量提供了 t 检验和 p 值。其中一些是显著的，另一些则不显著。系数（斜率）的 95% 置信区间证实了 t 检验的结果，显著的置信区间不包含 0。
让我们移除 p 值最高的预测变量——homeless。年龄也不显著，但我们必须逐个移除变量并重新检查摘要，因为每次移除后*所有系数及其 p 值都会改变*。

```python
linear_model = ols('cesd~age+mcs+pcs+pss_fr \n                  +substance_cocaine+substance_heroin+sex_male',
                  data=mydata).fit()
print(linear_model.summary())
print('\n p-values: \n',linear_model.pvalues,'\n')
```

OLS 回归结果
==============================================================================
Dep. Variable:                  cesd   R-squared:                       0.533
Model:                            OLS   Adj. R-squared:                  0.526
Method:                 Least Squares   F-statistic:                     72.69
Date:                Mon, 19 Aug 2024   Prob (F-statistic):           1.01e-69
Time:                        07:16:35   Log-Likelihood:                -1614.3
No. Observations:                 453   AIC:                             3245.
Df Residuals:                     445   BIC:                             3277.
Df Model:                           7                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     70.3274      3.310     21.192      0.000      63.805      76.850
substance_cocaine[T.True]   -2.7437      0.991     -2.768      0.006      -4.692      -0.796
substance_heroin[T.True]   -2.1247      1.054     -2.016      0.044      -4.196      -0.053
sex_male[T.True]           -2.5404      0.980     -2.596      0.010      -4.462      -0.618
age                        -0.0492      0.056     -0.870      0.385      -0.160       0.062
mcs                        -0.6193      0.033    -18.922      0.000      -0.684      -0.555
pcs                        -0.2291      0.040     -5.678      0.000      -0.308      -0.150
pss_fr                     -0.2474      0.104     -2.384      0.018      -0.451      -0.043
==============================================================================
Omnibus:                        0.027   Durbin-Watson:                   2.091
Prob(Omnibus):                  0.987   Jarque-Bera (JB):                0.005
Skew:                           0.008   Prob(JB):                        0.997
Kurtosis:                       2.996   Cond. No.                         570.
==============================================================================

注：
[1] 标准误差假设误差的协方差矩阵被正确指定。

p 值：
Intercept                     2.014749e-69
substance_cocaine[T.True]     5.872753e-03
substance_heroin[T.True]      4.439452e-02
sex_male[T.True]              9.742928e-03
age                           3.847905e-01
mcs                           5.126248e-59
pcs                           2.468220e-08
pss_fr                        1.754323e-02

年龄仍然不显著，因此我们也将其移除，得到一个所有 p 值 < 0.05 的模型，即所有变量都显著。

```python
linear_model = ols('cesd~mcs+pcs+pss_fr+substance_cocaine \n+substance_heroin+sex_male', data=mydata).fit()
print(linear_model.summary())
print('\np-values: \n',linear_model.pvalues,'\n')
```

```
OLS 回归结果
==============================================================================
Dep. Variable:                     WT   R-squared:                       0.907
Model:                            OLS   Adj. R-squared:                  0.897
Method:                 Least Squares   F-statistic:                     85.81
Date:                Mon, 23 Jun 2025   Prob (F-statistic):           1.37e-17
Time:                        02:17:27   Log-Likelihood:                -139.47
No. Observations:                  40   AIC:                             288.9
Df Residuals:                      35   BIC:                             297.4
Df Model:                           4                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept   -222.0183     33.710     -6.586      0.000    -290.453    -153.584
AGE           -0.3775      0.112     -3.385      0.002      -0.604      -0.151
HT             2.9085      0.480      6.060      0.000       1.934       3.883
WAIST          2.3818      0.159     15.010      0.000       2.060       2.704
PULSE         -0.1184      0.125     -0.947      0.350      -0.372       0.135
==============================================================================
Omnibus:                        1.218   Durbin-Watson:                   2.128
Prob(Omnibus):                  0.544   Jarque-Bera (JB):                0.943
Skew:                          -0.371   Prob(JB):                        0.624
Kurtosis:                       2.883   Cond. No.                     3.49e+03
==============================================================================

注：
[1] 标准误差假设误差的协方差矩阵被正确指定
[2] 条件数很大，为 3.49e+03。这可能表明存在强多重共线性或其他数值问题。

p 值：
Intercept    1.315350e-07
AGE          1.768745e-03
HT           6.435014e-07
WAIST        8.062319e-17
PULSE        3.499192e-01
dtype: float64
```

随着我们移除不显著的变量，调整后的 $r_{adj}^2$ 略有增加 $0.5251 < 0.5261 < 0.5264$，这意味着模型的改进。请注意，其他指标——$AIC$ 和 $BIC$（在下一节中解释）下降得更为明显，更清晰地显示了模型的改进。

请注意，尽管 substance: heroin 的 p 值略高于 0.05，但 substance: cocaine 的 p 值 < 0.05，因此我们不能移除 substance 变量。使用这个模型，我们可以说明系数（斜率）的含义。如果所有其他变量保持不变，男性的 *平均* cesd 得分比女性的参考水平低 2.53。类似地，在所有其他变量保持不变的情况下，可卡因滥用者的平均 cesd 得分比酗酒者的参考水平低 2.59，海洛因滥用者的平均 cesd 得分比同一参考水平低 1.88。在所有其他变量保持不变的情况下，mcs 得分每增加一个单位，平均 cesd 得分降低 0.62，等等。
我们也可以使用这个简化模型来预测，例如，下面这位男性的 cesd 得分：

```python
predictions = linear_model.get_prediction(
    pd.DataFrame({'age':[30],'mcs':[40],'pcs':[50],
    'pss_fr':[15],'homeless_housed':[0],
    'substance_cocaine':[0],'substance_heroin':[0],
    'sex_male':[1]}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05)); df
```

| mean | mean_se | mean_ci_lower | mean_ci_upper | obs_ci_lower | obs_ci_upper |
|---|---|---|---|---|---|
| 25.906811 | 1.116783 | 23.711999 | 28.101622 | 8.83928 | 42.974342 |

示例结束

## 示例

研究 MHEALTH 数据文件中 WT 对一些可能预测变量的多元线性回归模型。再次说明，这是本书第一卷中使用的文件。它包含了 40 名男性的多项健康测量数据。

下面的代码展示了体重 WT 对几个预测变量的线性模型。这次所有变量都是数值型的，因此不需要指示变量。

```python
import numpy as np;  import pandas as pd
import matplotlib.pyplot as plt;
import seaborn as sns;
import statsmodels.api as sm;
from scipy.stats import pearsonr
from statsmodels.formula.api import ols

# 加载数据集
url="https://raw.githubusercontent.com/leonkag/Statistics0/\n    -main/MHEALTH.csv"
mydata = pd.read_csv(url)   #
print('Data Frame dimensions: ',mydata.shape)
mydata = mydata[['AGE','HT','WT','WAIST',
                 'PULSE','CHOL','BMI']]
# mydata.describe()  # 仅数值列
```

Data Frame dimensions:  (40, 14)

## 多元回归

```python
# obtain correlation matrix
r = mydata.corr(method='pearson'); r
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

WT、BMI 和 WAIST 之间的相关性很高。

```python
# correlation plot:
sns.set(rc={'figure.figsize':(7,7)})
sns.heatmap(r,linewidth=1,annot=True,annot_kws={'size':10})
```

![](img/b901cac121f3ef121344c43ebcb162e0_49_0.png)

```python
linear_model = ols('WT~AGE+HT+WAIST+BMI+PULSE',
                  data=mydata).fit()
print(linear_model.summary())
print('\n p-values: \n',linear_model.pvalues,'\n')
```

```
OLS Regression Results
==============================================================================
Dep. Variable:                     WT   R-squared:                       0.995
Model:                            OLS   Adj. R-squared:                  0.994
Method:                 Least Squares   F-statistic:                     1341.
Date:                Mon, 19 Aug 2024   Prob (F-statistic):           5.15e-38
Time:                        07:16:36   Log-Likelihood:                -81.282
No. Observations:                  40   AIC:                             174.6
Df Residuals:                      34   BIC:                             184.7
Df Model:                           5                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept   -349.7546      9.562    -36.579      0.000    -369.186    -330.322
AGE           -0.0188      0.030     -0.621      0.539      -0.080       0.043
HT             5.1883      0.147     35.191      0.000       4.889       5.488
WAIST          0.0281      0.104      0.270      0.789      -0.183       0.239
BMI            6.5149      0.268     24.266      0.000       5.970       7.060
PULSE         -0.0505      0.030     -1.700      0.098      -0.111       0.010
==============================================================================
Omnibus:                        6.736   Durbin-Watson:                   2.013
Prob(Omnibus):                  0.034   Jarque-Bera (JB):                9.345
Skew:                          -0.262   Prob(JB):                      0.00935
Kurtosis:                       5.309   Cond. No.                     4.26e+03
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
[2] The condition number is large, 4.26e+03. This might indicate that there are
strong multicollinearity or other numerical problems.

p-values:
Intercept    6.886724e-29
AGE          5.384434e-01
HT           2.483812e-28
WAIST        7.887329e-01
BMI          4.612324e-23
PULSE        9.826822e-02
```

```python
# Load packages to compute VIFs
from patsy import dmatrices
from statsmodels.stats.outliers_influence import variance_inflation_factor
# design matrix for linear regression model
```

```python
y, X = dmatrices('WT~AGE+HT+WAIST+BMI+PULSE',
                data=mydata, return_type='dataframe')

#calculate VIF for each explanatory variable
vif = pd.DataFrame()
vif['VIF'] = [variance_inflation_factor(X.values, i)
              for i in range(X.shape[1])]
vif['variable'] = X.columns; vif
```

```
          VIF  variable
0  911.997562  Intercept
1    1.727504        AGE
2    1.927632         HT
3   10.221581      WAIST
4    8.238270        BMI
5    1.096788      PULSE
```

下面的诊断图显示残差存在非线性模式，这使得线性模型无效。此外，WT、WAIST 和 BMI 之间存在高度相关性。WAIST 和 BMI 的 VIF 系数大于 5。关于首先移除哪个变量没有唯一答案，但在此情况下，很明显同时保留与 WT 直接相关的 WAIST 和 BMI 是不合理的，因此我们将首先移除 BMI。此外，QQ 图显示残差不服从正态分布。独立观测（无时间序列）的假设得到满足。残差与杠杆图未显示极端行为。

```python
cls = LinearRegDiagnostic(linear_model)
vif, fig, ax = cls()
print(vif)
```

![](img/b901cac121f3ef121344c43ebcb162e0_52_0.png)

![](img/b901cac121f3ef121344c43ebcb162e0_52_1.png)

![](img/b901cac121f3ef121344c43ebcb162e0_52_2.png)

![](img/b901cac121f3ef121344c43ebcb162e0_52_3.png)

| 特征 | VIF 因子 |
|---|---|
| 5 PULSE | 1.10 |
| 1 AGE | 1.73 |
| 2 HT | 1.93 |
| 4 BMI | 8.24 |
| 3 WAIST | 10.22 |
| 0 Intercept | 912.00 |

移除 BMI 后，我们得到

```python
linear_model = ols('WT~AGE+HT+WAIST+PULSE', data=mydata).fit()
print(linear_model.summary())
print('\np-values: \n', linear_model.pvalues, '\n')
```

## 多元回归

```
OLS Regression Results
==============================================================================
Dep. Variable:                     WT   R-squared:                       0.907
Model:                            OLS   Adj. R-squared:                  0.897
Method:                 Least Squares   F-statistic:                     85.81
Date:                Mon, 23 Jun 2025   Prob (F-statistic):           1.37e-17
Time:                        02:17:27   Log-Likelihood:                -139.40
No. Observations:                  40   AIC:                             288.9
Df Residuals:                      35   BIC:                             297.4
Df Model:                           4                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept   -222.0183     33.710     -6.586      0.000    -290.453    -153.584
AGE           -0.3775      0.112     -3.385      0.002      -0.604      -0.151
HT             2.9085      0.480      6.060      0.000       1.934       3.883
WAIST          2.3818      0.159     15.010      0.000       2.060       2.704
PULSE         -0.1184      0.125     -0.947      0.350      -0.372       0.135
==============================================================================
Omnibus:                        1.218   Durbin-Watson:                   2.128
Prob(Omnibus):                  0.544   Jarque-Bera (JB):                0.943
Skew:                          -0.371   Prob(JB):                        0.624
Kurtosis:                       2.883   Cond. No.                     3.49e+03
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified
[2] The condition number is large, 3.49e+03. This might indicate that there are
strong multicollinearity or other numerical problems.

p-values:
Intercept    1.315350e-07
AGE          1.768745e-03
HT           6.435014e-07
WAIST        8.062319e-17
PULSE        3.499192e-01
dtype: float64
```

```python
from patsy import dmatrices
from statsmodels.stats.outliers_influence import variance_inflation_factor

y, X = dmatrices('WT~AGE+HT+WAIST+PULSE', data=mydata, return_type='dataframe')

vif = pd.DataFrame()
vif['VIF'] = [variance_inflation_factor(X.values, i) for i in range(X.shape[1])]
vif['variable'] = X.columns; vif
```

```
         VIF  variable
0  636.024437  Intercept
1    1.316074        AGE
2    1.146114         HT
3    1.336336      WAIST
```

## 多元回归

现在，所有VIF值都接近1，因此多重共线性问题已得到解决。PULSE变量仍然不显著，因此我们也将其移除，最终得到一个所有p值均小于0.05的模型，即所有变量都显著。

```python
linear_model = ols('WT~AGE+HT+WAIST', data=mydata).fit()
print(linear_model.summary())
print('\n p-values: \n',linear_model.pvalues,'\n')
```

```
OLS Regression Results
==============================================================================
Dep. Variable:                     WT   R-squared:                       0.905
Model:                            OLS   Adj. R-squared:                  0.897
Method:                 Least Squares   F-statistic:                     114.4
Date:                Mon, 19 Aug 2024   Prob (F-statistic):           1.82e-18
Time:                        07:16:38   Log-Likelihood:                -139.98
No. Observations:                  40   AIC:                             288.0
Df Residuals:                      36   BIC:                             294.7
Df Model:                           3                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept   -232.0936     31.943     -7.266      0.000    -296.876    -167.311
AGE           -0.3591      0.110     -3.275      0.002      -0.581      -0.137
HT             2.9739      0.474      6.271      0.000       2.012       3.936
WAIST          2.3460      0.154     15.243      0.000       2.034       2.658
==============================================================================
Omnibus:                        2.349   Durbin-Watson:                   2.076
Prob(Omnibus):                  0.309   Jarque-Bera (JB):                1.567
Skew:                          -0.476   Prob(JB):                        0.457
Kurtosis:                       3.182   Cond. No.                     2.87e+03
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
[2] The condition number is large, 2.87e+03. This might indicate that there are
strong multicollinearity or other numerical problems.

p-values:
Intercept    1.474901e-08
AGE          2.342130e-03
HT           3.026955e-07
WAIST        2.797442e-17
```

```python
from patsy import dmatrices
from statsmodels.stats.outliers_influence import variance_inflation_factor

y, X = dmatrices('WT~AGE+HT+WAIST', data=mydata, return_type='dataframe')

vif = pd.DataFrame()
vif['VIF'] = [variance_inflation_factor(X.values, i) for i in range(X.shape[1])]
vif['variable'] = X.columns; vif
```

```
          VIF    variable
0  572.726161  Intercept
1    1.276228        AGE
2    1.122369         HT
3    1.260754      WAIST
```

现在，当我们获得了一个所有预测变量都显著且所有VIF值都远低于5的模型后，我们重新运行诊断图，发现残差的非线性问题已消除，残差的正态性得到改善，并且残差与杠杆图上没有任何点超过Cook距离等高线。因此，最新的线性模型是合理的。

```python
cls = LinearRegDiagnostic(linear_model)
vif, fig, ax = cls()
print(vif)
```

![](img/b901cac121f3ef121344c43ebcb162e0_55_0.png)

![](img/b901cac121f3ef121344c43ebcb162e0_55_1.png)

![](img/b901cac121f3ef121344c43ebcb162e0_55_2.png)

![](img/b901cac121f3ef121344c43ebcb162e0_55_3.png)

| 特征 | VIF值 |
|---|---|
| HT | 1.12 |
| WAIST | 1.26 |
| AGE | 1.28 |
| 截距 | 572.73 |

使用这个模型，我们可以解释系数（斜率）的含义。如果保持所有其他变量不变，身高每增加一英寸，体重平均增加2.97磅。腰围每增加一英寸，体重平均增加2.34磅，等等。

我们也可以使用这个简化模型来预测体重，如下所示：

```python
predictions = linear_model.get_prediction(
    pd.DataFrame({'AGE': [30], 'HT': [69], 'WAIST': [80]}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05)); df
```

| | mean | mean_se | mean_ci_lower | mean_ci_upper | obs_ci_lower | obs_ci_upper |
|---|---|---|---|---|---|---|
| 0 | 150.01856 | 2.173069 | 145.611372 | 154.425748 | 132.33988 | 167.69724 |

示例结束

### 2.2 多项式回归

有时，我们可以在散点图中观察到明显的曲线，因此线性模型不足以拟合数据。这通常（但并非总是）可以通过在模型中加入二次项或三次项来解决。例如，一个三次多项式关系表示为

$\hat{y} = b_0 + b_1 \cdot x + b_2 \cdot x^2 + b_3 \cdot x^3$

在1阶时，线性关系不允许任何曲率（直线）。在2阶时，二次函数（抛物线）允许一个弯曲。在3阶时，模型可以处理关系中的两个弯曲，等等。然而，请注意，更高阶的多项式会引入人为的波动，应予以避免。必须认识到，虽然模型在$x$上是非线性的，但在系数$b_0, b_1...$上仍然是线性的。一个在系数上真正非线性的模型需要不同的方法，这将在后面的章节中探讨。

更一般地，数值转换指的是将数学函数应用于数值观测值以重新缩放它们，这不仅限于多项式，可以是$x_i$的任何函数。

## 多项式回归

### 示例

考虑最经典的数据集之一——mtcars。让我们研究每加仑英里数（mpg）与马力（hp）之间的关系。下图所示的散点图表明两者关系存在明显的曲线，因此图中显示的回归线拟合效果似乎不佳。诊断图也显示残差模式存在问题。请注意，我们不需要检查VIF值——因为我们在添加同一变量的幂次，所以VIF值会很高。

```python
# import packages and libraries
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt;
import seaborn as sns;
import statsmodels.api as sm;
from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/\n    --main/mtcars.csv"
mydata = pd.read_csv(url)
sns.regplot(data=mydata,x='hp',y='mpg')

linear_model = ols('mpg ~ hp', data=mydata).fit()
print(linear_model.summary())
print('\n p-values:\n',linear_model.pvalues,'\n')
```

```
OLS Regression Results                            
==============================================================================
Dep. Variable:                    mpg   R-squared:                       0.602
Model:                            OLS   Adj. R-squared:                  0.589
Method:                 Least Squares   F-statistic:                     45.46
Date:                Mon, 19 Aug 2024   Prob (F-statistic):           1.79e-07
Time:                        07:16:40   Log-Likelihood:                -87.619
No. Observations:                  32   AIC:                             179.2
Df Residuals:                      30   BIC:                             182.2
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     30.0989      1.634     18.421      0.000      26.762      33.436
hp             -0.0682      0.010     -6.742      0.000      -0.089      -0.048
==============================================================================
Omnibus:                        3.692   Durbin-Watson:                   1.134
Prob(Omnibus):                  0.158   Jarque-Bera (JB):                2.984
Skew:                           0.747   Prob(JB):                        0.225
Kurtosis:                       2.935   Cond. No.                         386.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

p-values:
Intercept    6.642736e-18
hp           1.787835e-07
dtype: float64
```

## 多项式回归

| 特征 | VIF 因子 |
| :--- | :--- |
| hp | 1.00 |
| 截距 | 5.72 |

请注意，尽管散点图和残差图都显示拟合效果相当差，但斜率的 p 值仍然几乎为 0。因此，如果不仔细检查散点图，可能会错误地得出线性模型拟合良好的结论。所以，*应该*始终检查散点图。

mpg 和 hp 之间存在明显的非线性关系。我们下面使用 `sns.regplot()` 进行拟合。二次拟合效果好得多。另一方面，5 阶拟合波动太多，可能是过拟合。

```python
sns.regplot(data=mydata,x='hp',y='mpg',
            label='Linear', color='orange')
sns.regplot(data=mydata,x='hp',y='mpg',
            label='Degree 2', order=2,
            scatter=False, color='blue')
sns.regplot(data=mydata,x='hp',y='mpg',
            label='Degree 5', ci = False, order=5,
            scatter=False, color='red')
plt.legend(fontsize=10)
```

为了创建二次模型拟合，我们显式地引入一个二次项，并使用 ols().fit 来拟合这两个项。

```python
mydata['hp2'] = mydata['hp']**2;

model2 = ols('mpg ~ hp + hp2', data=mydata).fit()
print(model2.summary())
print('\n p-values: \n',model2.pvalues,'\n')
```

OLS 回归结果
==============================================================================
因变量:                    mpg   R-squared:                       0.756
模型:                            OLS   调整后 R-squared:                  0.739
方法:                 最小二乘法   F-statistic:                     44.95
日期:                Mon, 19 Aug 2024   Prob (F-statistic):           1.30e-09
时间:                        07:16:42   Log-Likelihood:                -79.801
观测数:                  32   AIC:                             165.6
残差自由度:                      29   BIC:                             170.0
模型自由度:                           2                                          
协方差类型:            nonrobust                                          
==============================================================================
                 系数    标准误          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
截距         48.4091      2.741     14.744      0.000      34.804      46.015
hp            -0.2133      0.035     -6.115      0.000      -0.285      -0.142
hp2            0.0004    9.84e-05      4.275      0.000       0.000       0.001
==============================================================================
Omnibus:                        6.211   Durbin-Watson:                   1.697
Prob(Omnibus):                  0.045   Jarque-Bera (JB):                4.579
偏度:                           0.844   Prob(JB):                        0.101
峰度:                       3.767   条件数:                     1.78e+05
==============================================================================

注:
[1] 标准误假设误差的协方差矩阵被正确指定。
[2] 条件数很大，为 1.78e+05。这可能表明存在强多重共线性或其他数值问题。

p 值:
截距    5.234398e-15
hp           1.162972e-06
hp2          1.889240e-04

```python
cls = LinearRegDiagnostic(model2)
vif, fig, ax = cls()
print(vif)
```

## 多项式回归

| 特征 | VIF 因子 |
|---|---|
| hp | 18.73 |
| hp2 | 18.73 |
| 截距 | 25.38 |

如上所示，二次项高度显著，p 值低于 0.0005，并且生成的诊断图显示残差中不再有非线性模式。另一方面，3 阶多项式拟合是不必要的，相应的 p 值不显著，如下所示。

```python
mydata['hp3'] = mydata['hp']**3;

model3 = ols('mpg ~ hp + hp2 + hp3', data=mydata).fit()
print(model3.summary())
print('\np-values: \n',model3.pvalues,'\n')
```

```
OLS 回归结果
==============================================================================
因变量:                    mpg   R-squared:                       0.761
模型:                            OLS   调整后 R-squared:                  0.735
方法:                 最小二乘法   F-statistic:                     29.65
日期:                Mon, 19 Aug 2024   Prob (F-statistic):           7.77e-09
时间:                        07:16:44   Log-Likelihood:                -79.506
观测数:                  32   AIC:                             167.0
残差自由度:                      28   BIC:                             172.9
模型自由度:                           3                                          
协方差类型:            nonrobust                                          
==============================================================================
                 系数    标准误          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
截距         44.2249      5.961      7.419      0.000      32.015      56.435
hp            -0.2945      0.118     -2.500      0.019      -0.536      -0.053
hp2            0.0009      0.001      1.328      0.195      -0.000       0.002
hp3        -8.701e-07   1.2e-06     -0.722      0.476   -3.34e-06    1.6e-06
==============================================================================
Omnibus:                        7.855   Durbin-Watson:                   1.742
Prob(Omnibus):                  0.020   Jarque-Bera (JB):                6.316
偏度:                           0.882   Prob(JB):                        0.0425
峰度:                       4.276   条件数:                     1.01e+08
==============================================================================

注:
[1] 标准误假设误差的协方差矩阵被正确指定。
[2] 条件数很大，为 1.01e+08。这可能表明存在强多重共线性或其他数值问题。

p 值:
截距    4.431320e-08
hp           1.853397e-02
hp2          1.948945e-01
hp3          4.759872e-01
```

请注意，多项式和大多数其他非线性拟合仅在数据区域内有效（内插）。它们在数据范围外通常表现完全不同（外推）。例如，拟合数据如此之好的抛物线会继续向右上升，这对于 mpg 来说是完全不现实的。

示例结束

### 2.3 交互项

到目前为止，对于回归分析，我们只考察了预测变量对结果的加性主效应。现在，我们考虑预测变量之间的交互作用。当一个变量的效应取决于另一个变量的值时，就会发生交互效应。例如，药物的交互效应非常常见。比如，用于降低胆固醇的他汀类药物与葡萄柚汁存在负向交互作用，因为葡萄柚汁含有（指葡萄柚汁的化学成分）抑制药物效果的化合物。交互作用可以发生在分类变量之间、数值变量之间，或两者之间。我们通常研究两个变量之间的交互作用（双向），高阶交互作用很少被考虑，因为它们难以解释。另请注意，我们不需要用 VIF 检查多重共线性——它们会很高，因为只考虑具有强交互作用的例子才有意义，而这些例子具有很强的相关性。显式地包含交互项可以解释这一点。

让我们首先考虑**一个分类变量和一个连续变量**之间的交互作用。分类变量会改变连续预测变量相对于其非参考水平的斜率。一个具有 $k$ 个水平的分类变量有 $k - 1$ 个主效应项，因此与连续变量的交互项也将有 $k - 1$ 个。

# 示例

考虑一个经典的鸢尾花数据文件示例，该文件包含 3 个类别，每个类别有 50 个实例，每个类别指一种鸢尾花植物及其测量值。下图显示了按分类变量 Species 分组的回归线的信息图。

```python
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt;
import seaborn as sns;
import statsmodels.api as sm;
from scipy.stats import pearsonr
from statsmodels.formula.api import ols

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/iris2.csv"
mydata = pd.read_csv(url) #
print('Dimensions: ',mydata.shape)
print(mydata.head())

sns.lmplot(data=mydata, x='PetalWidth',
           y='PetalLength', hue='Species')
```

维度：(150, 5)

| | 花萼长度 | 花萼宽度 | 花瓣长度 | 花瓣宽度 | 物种 |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | Setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | Setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | Setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | Setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | Setosa |

```
[ ]: <seaborn.axisgrid.FacetGrid at 0x7ec403db71c0>
```

![](img/b901cac121f3ef121344c43ebcb162e0_64_0.png)

让我们拟合一个线性模型，其中花瓣长度由花瓣宽度和物种解释，并包括由 `PetalWidth:Species` 项表示的它们之间的交互作用。

## 交互项

```
linear_model = ols('PetalLength ~ PetalWidth + Species \n                  + PetalWidth:Species', data=mydata).fit()
print(linear_model.summary())
print('\np-values: \n', linear_model.pvalues, '\n')
```

```
OLS 回归结果
==============================================================================
因变量:            PetalLength   R-squared:                       0.959
模型:                            OLS   调整后的 R-squared:                  0.958
方法:                 最小二乘法   F-statistic:                     681.9
日期:                Mon, 19 Aug 2024   Prob (F-statistic):           2.52e-98
时间:                        07:16:45   Log-Likelihood:                -57.145
观测数:                 150   AIC:                             126.3
残差自由度:                     144   BIC:                             144.4
模型自由度:                           5                                         
协方差类型:            nonrobust                                         
==============================================================================
                    系数    标准误          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
截距          1.3276      0.131     10.139      0.000       1.069       1.586
Species[T.Versicolor]   0.4537      0.374      1.214      0.227      -0.285       1.192
Species[T.Virginica]    2.9131      0.406      7.175      0.000       2.111       3.716
PetalWidth         0.5465      0.490      1.115      0.267      -0.422       1.515
PetalWidth:Species[T.Versicolor]   1.3228      0.555      2.382      0.019       0.225       2.420
PetalWidth:Species[T.Virginica]    0.1008      0.525      0.192      0.848      -0.937       1.138
==============================================================================
Omnibus:                       17.046   Durbin-Watson:                   1.890
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               24.218
偏度:                           0.635   Prob(JB):                     5.51e-06
峰度:                       4.504   条件数:                         63.8
==============================================================================

注:
[1] 标准误假设误差协方差矩阵被正确指定。

p-values:
Intercept                    1.447837e-18
Species[T.Versicolor]        2.266948e-01
Species[T.Virginica]         3.527347e-11
PetalWidth                   2.665889e-01
PetalWidth:Species[T.Versicolor]   1.850365e-02
PetalWidth:Species[T.Virginica]    8.480122e-01
```

```
cls = LinearRegDiagnostic(linear_model)
vif, fig, ax = cls()
```

![](img/b901cac121f3ef121344c43ebcb162e0_66_0.png)

输出显示了花瓣宽度和物种的主效应，以及物种每个非参考水平的交互作用。花瓣宽度的主效应不显著（p值 > 0.05），与参考水平 Setosa 相比，SpeciesVersicolor 不显著（p值 > 0.05），但与 Setosa 相比，SpeciesVirginica 显著（p值 < 0.05）。请注意，如果一个分类变量的至少一个非参考水平是显著的，那么整个效应就是显著的。交互项 `PetalWidth:SpeciesVersicolor` 是显著的（p值 < 0.05）。请注意，即使花瓣宽度的主效应不显著，我们也不能删除这个变量，因为它与物种存在显著的交互作用。按物种划分的散点图显示斜率因物种而异，这证实了交互作用的显著性。得到的模型是：

```
$$Petal.Length = 1.33 + 0.54 \cdot Petal.Width + 0.45 \cdot SpeciesVersicolor + 2.91 \cdot SpeciesVirginica$$
```

1.33 · Petal.Width : SpeciesVersicolor+
0.1 · Petal.Width : SpeciesVirginica

对于分类预测变量 **物种 - Setosa** 的参考水平，拟合模型从输出中读取：

Petal.Length = 1.33 + 0.54 · Petal.Width

首先，让我们考虑没有交互作用的效应。
将物种更改为水平 *SpeciesVersicolor* = 1（其他为 0）会添加一项：

Petal.Length = 1.33 + 0.54 · Petal.Width+
0.45 · SpeciesVersicolor =
1.33 + 0.54 · Petal.Width + 0.45 · 1 =
1.87 + 0.54 · Petal.Width

但请注意，它只改变了 y 截距，而不是斜率。
类似地，对于水平 *SpeciesVirginica* = 1 和其他为 0：

Petal.Length = 1.33 + 0.54 · Petal.Width+
2.91 · SpeciesVirginica =
1.33 + 0.54 · Petal.Width + 2.91 · 1 =
4.24 + 0.54 · Petal.Width

现在，让我们考虑交互项。它们不仅增加截距，还增加斜率。对于 *SpeciesVersicolor* = 1 的植物，

Petal.Length = 1.33 + 0.54 · Petal.Width+
0.45 · SpeciesVersicolor + 1.33 · Petal.Width : SpeciesVersicolor =
1.33 + 0.54 · Petal.Width + 0.45 · 1 + 1.33 · Petal.Width · 1 =
1.78 + 1.87 · Petal.Width

因此，我们得到了更高的 y 截距和更高的 *Petal.Width* 斜率。斜率和 y 截距的这种变化可以在按 **物种** 划分的 **花瓣长度与花瓣宽度** 的回归线中看到。带交互作用的预测代码工作原理完全相同：

```
[ ]: predictions = linear_model.get_prediction(
    pd.DataFrame({'PetalWidth':[1,2,3],
        'Species':['Setosa','Versicolor','Virginica']}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05));
df
```

| | 均值 | 均值标准误 | 均值置信下限 | 均值置信上限 | 观测值置信下限 | 观测值置信上限 |
|---|---|---|---|---|---|---|
| 0 | 1.874054 | 0.372982 | 1.136826 | 2.611281 | 0.847413 | 2.900694 |
| 1 | 5.519925 | 0.183276 | 5.157666 | 5.882183 | 4.718853 | 6.320997 |
| 2 | 6.182431 | 0.190131 | 5.806622 | 6.558239 | 5.375140 | 6.989721 |

示例结束

接下来，让我们考虑**两个连续变量**之间的交互作用。两个连续主效应拟合一个平面，而交互项以连续的方式修改斜率。

## 示例

在这个例子中，让我们使用另一个经典数据文件 `state.x77`，它包含美国各州的谋杀率、收入、人口等数据。我们专注于**收入**（平均）与**文盲率**和**谋杀率**，包括交互项。

```
import numpy as np;  import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

# 定义 url 并加载数据集
url="https://raw.githubusercontent.com/leonkag/Statistics0/"
url+="main/states.csv"
mydata = pd.read_csv(url)   #
print('数据框维度: ',mydata.shape)
# print(mydata.head())

sns.lmplot(data=mydata, x='Illiteracy', y='Income')
sns.lmplot(data=mydata, x='Murder', y='Income')
```

数据框维度:  (50, 9)

<seaborn.axisgrid.FacetGrid at 0x7ec403ba03d0>

![](img/b901cac121f3ef121344c43ebcb162e0_69_0.png)

![](img/b901cac121f3ef121344c43ebcb162e0_69_1.png)

```
# 拟合带交互项的线性回归模型
linear_model = ols('Income ~ Illiteracy + Murder + \n    Illiteracy:Murder', data=mydata).fit()
print(linear_model.summary())
print('\np-values: \n',linear_model.pvalues,'\n')
```

```
OLS 回归结果
==============================================================================
因变量:                 Income   R-squared:                       0.327
模型:                            OLS   调整后的 R-squared:                  0.283
方法:                 最小二乘法   F-statistic:                     7.461
日期:                Mon, 19 Aug 2024   Prob (F-statistic):           0.000359
时间:                        07:16:49   Log-Likelihood:                -381.57
观测数:                  50   AIC:                             771.1
残差自由度:                      46   BIC:                             778.8
模型自由度:                           3                                         
协方差类型:            nonrobust                                         
==============================================================================
                 系数    标准误          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
截距   3822.6074    405.332      9.431      0.000    3006.717    4638.498
Illiteracy    617.3414    434.851      1.420      0.162    -257.968    1492.650
Murder        146.8176     50.326      2.917      0.005      45.516     248.119
Illiteracy:Murder  -117.0959     40.131     -2.918      0.005    -197.876     -36.315
==============================================================================
Omnibus:                       12.177   Durbin-Watson:                   2.377
Prob(Omnibus):                  0.002   Jarque-Bera (JB):               16.734
偏度:                           0.783   Prob(JB):                     0.000232
峰度:                       5.362   条件数:                         125.
==============================================================================

注:
[1] 标准误假设误差协方差矩阵被正确指定。

p-values:
Intercept        2.537112e-12
Illiteracy       1.624475e-01
Murder           5.444413e-03
Illiteracy:Murder  5.437196e-03
```

```
cls = LinearRegDiagnostic(linear_model)
vif, fig, ax = cls()
```

## 交互项

上述诊断图表明模型是适用的。文盲率的主效应不显著（p值 > 0.05），但谋杀率与收入显著相关（p值 < 0.05）。这两个变量的交互作用是显著的（p值 < 0.05）。模型可写为：

$Income = 3822.61 + 617.34 \cdot Illiteracy + 146.82 \cdot Murder - 117.10 \cdot Illiteracy : Murder$

$Income = 3822.61 + 617.34 \cdot Illiteracy + 146.82 \cdot Murder - 117.10 \cdot Illiteracy \cdot Murder$

注意第二行如何将交互项写为两个预测变量的实际乘积。注意，在前面的例子中，我们也可以将连续变量和分类变量的交互项写成乘积形式，虚拟编码（0和1）会正确相乘（0 = 该项不存在，1 = 该项存在）。

连续变量交互项的解释取决于交互系数的符号 $\pm$。如果为负（如此处所示），随着预测变量的增加，平均响应会减少（在计算主效应之后）。如果为正，随着预测变量的增加，平均响应会额外放大。随着文盲率和谋杀率的增加，一个州的平均收入会下降。

预测按常规进行：

```python
[ ]: predictions = linear_model.get_prediction(
    pd.DataFrame({'Illiteracy':[1,2,3],
                  'Murder':[2,4,6]}))
df = pd.DataFrame(predictions.
                  summary_frame(alpha=0.05));
df
```

| | mean | mean_se | mean_ci_lower | mean_ci_upper | obs_ci_lower | obs_ci_upper |
|---|---|---|---|---|---|---|
| 0 | 4499.392170 | 156.633717 | 4184.104850 | 4814.679490 | 3405.946027 | 5592.838313 |
| 1 | 4707.793548 | 362.762857 | 3977.589790 | 5437.997306 | 3431.307785 | 5984.279310 |
| 2 | 4447.811485 | 502.314627 | 3436.704583 | 5458.918387 | 2992.285621 | 5903.337349 |

将包含交互项的模型与不包含交互项的模型以及单独模型进行比较是很有趣的：

```python
[ ]: # 不含交互项的线性模型
linear_model12 = ols('Income ~ \n    Illiteracy+Murder', data=mydata).fit()
print(linear_model12.summary())
```

```
OLS Regression Results
==============================================================================
Dep. Variable:                 Income   R-squared:                       0.203
Model:                            OLS   Adj. R-squared:                  0.169
Method:                 Least Squares   F-statistic:                     5.979
Date:                Mon, 19 Aug 2024   Prob (F-statistic):             0.00486
Time:                        07:16:51   Log-Likelihood:                -385.81
No. Observations:                  50   AIC:                             777.6
Df Residuals:                      47   BIC:                             783.4
Df Model:                           2                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept   4890.4505    187.642     26.063      0.000    4512.964    5267.937
Illiteracy  -548.7390    184.601     -2.973      0.005    -920.109    -177.369
Murder        25.3963     30.481      0.833      0.409     -35.923      86.716
==============================================================================
Omnibus:                       11.861   Durbin-Watson:                   2.199
Prob(Omnibus):                  0.003   Jarque-Bera (JB):               12.890
Skew:                           0.930   Prob(JB):                      0.00159
Kurtosis:                       4.651   Cond. No.                         22.5
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

```python
[ ]: # 仅包含文盲率的线性模型
linear_model1 = ols('Income ~ Illiteracy',
                    data=mydata).fit()
print(linear_model1.summary())
```

```
OLS Regression Results
==============================================================================
Dep. Variable:                 Income   R-squared:                       0.191
Model:                            OLS   Adj. R-squared:                  0.174
Method:                 Least Squares   F-statistic:                     11.34
Date:                Mon, 19 Aug 2024   Prob (F-statistic):            0.00151
Time:                        07:16:51   Log-Likelihood:                -386.18
No. Observations:                  50   AIC:                             776.4
Df Residuals:                      48   BIC:                             780.2
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     4951.3198    172.285     28.739      0.000    4604.918    5297.722
Illiteracy    -440.6152    130.872     -3.367      0.002    -703.752    -177.479
==============================================================================
Omnibus:                       12.645   Durbin-Watson:                   2.195
Prob(Omnibus):                  0.002   Jarque-Bera (JB):               14.766
Skew:                           0.933   Prob(JB):                     0.000622
Kurtosis:                       4.899   Cond. No.                         4.30
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

```python
[ ]: # 仅包含谋杀率的线性模型
linear_model2 = ols('Income ~ Murder', data=mydata).fit()
print(linear_model2.summary())
```

```
OLS Regression Results
==============================================================================
Dep. Variable:                 Income   R-squared:                       0.053
Model:                            OLS   Adj. R-squared:                  0.033
Method:                 Least Squares   F-statistic:                     2.683
Date:                Mon, 19 Aug 2024   Prob (F-statistic):              0.108
Time:                        07:16:51   Log-Likelihood:                -390.12
No. Observations:                  50   AIC:                             784.2
Df Residuals:                      48   BIC:                             788.1
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     4718.3570    192.506     24.510      0.000    4331.298    5105.416
Murder         -38.2972     23.381     -1.638      0.108     -85.308       8.713
==============================================================================
Omnibus:                        6.475   Durbin-Watson:                   2.223
Prob(Omnibus):                  0.039   Jarque-Bera (JB):                5.587
Skew:                           0.618   Prob(JB):                       0.0612
Kurtosis:                       4.075   Cond. No.                         18.8
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

我们可以看到，在没有交互作用的情况下，文盲效应被逆转了，两个个体模型分别对文盲率和谋杀率产生了负面影响。交互作用对于这个问题非常重要。

示例结束。

最后，让我们考虑**两个分类变量**的交互作用。我们实际上在双因素方差分析中已经考虑了两个分类解释变量之间的交互作用，但这种效应也可以在回归框架中考虑。**示例**

再次考虑方差分析示例中使用的 ToothGrowth 文件数据集。该文件包含关于维生素 C 对豚鼠牙齿生长影响的数据。每只动物通过两种给药方式（橙汁或抗坏血酸，OJ 与 VC）之一，接受了三种剂量水平（0.5、1 和 2 毫克/天）之一的维生素 C。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import statsmodels.api as sm
from scipy.stats import pearsonr
from statsmodels.formula.api import ols

# load dataset
url = "https://raw.githubusercontent.com/vincentarelbundock/Rdatasets/master/csv/datasets/ToothGrowth.csv"
mydata = pd.read_csv(url)
print('Data Frame dimensions: ', mydata.shape)
print(mydata.head())

sns.boxplot(x="dose", y="len",
            hue="supp", data=mydata)
```

Data Frame dimensions: (60, 4)

| rownames | len | supp | dose |
|---|---|---|---|
| 0 | 1 | 4.2 | VC | 0.5 |
| 1 | 2 | 11.5 | VC | 0.5 |
| 2 | 3 | 7.3 | VC | 0.5 |
| 3 | 4 | 5.8 | VC | 0.5 |
| 4 | 5 | 6.4 | VC | 0.5 |

`<Axes: xlabel='dose', ylabel='len'>`

![](img/b901cac121f3ef121344c43ebcb162e0_75_0.png)

请注意，在 `ols().fit` 公式中，我们必须指定 `C(dose)` 以将数值型的剂量值转换为分类变量。

```python
# fit linear regression model
linear_model = ols('len ~ supp + C(dose) + supp:C(dose)', data=mydata).fit()
print(linear_model.summary())
print('\np-values: \n', linear_model.pvalues, '\n')
```

OLS Regression Results

Dep. Variable: len R-squared: 0.794
Model: OLS Adj. R-squared: 0.775
Method: Least Squares F-statistic: 41.56
Date: Mon, 19 Aug 2024 Prob (F-statistic): 2.50e-17
Time: 07:16:52 Log-Likelihood: -159.35
No. Observations: 60 AIC: 330.7
Df Residuals: 54 BIC: 343.3
Df Model: 5
Covariance Type: nonrobust

coef std err t P>|t| [0.025 0.975]
Intercept 13.2300 1.148 11.521 0.000 10.928 15.532
supp[T.VC] -5.2500 1.624 -3.233 0.002 -8.506 -1.994
C(dose)[T.1.0] 9.4700 1.624 5.831 0.000 6.214 12.726
C(dose)[T.2.0] 12.8300 1.624 7.900 0.000 9.574 16.086
supp[T.VC]:C(dose)[T.1.0] -0.6800 2.297 -0.296 0.768 -5.285 3.925
supp[T.VC]:C(dose)[T.2.0] 5.3300 2.297 2.321 0.024 0.725 9.935

Omnibus: 0.336 Durbin-Watson: 2.025
Prob(Omnibus): 0.846 Jarque-Bera (JB): 0.324
Skew: 0.164 Prob(JB): 0.850
Kurtosis: 2.852 Cond. No. 9.77

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

p-values:
Intercept 3.602548e-16
supp[T.VC] 2.092470e-03
C(dose)[T.1.0] 3.175641e-07
C(dose)[T.2.0] 1.429712e-10
supp[T.VC]:C(dose)[T.1.0] 7.683076e-01
supp[T.VC]:C(dose)[T.2.0] 2.410826e-02

我们还可以使用 `statsmodel.graphics` 中的 `interaction_plot` 来说明交互作用，就像在方差分析章节中所做的那样。

```python
from statsmodels.graphics.factorplots import interaction_plot

fig = interaction_plot(x=mydata.dose,
            trace=mydata.supp, response=mydata.len,
            colors=["red", "blue"], markers=["D", "^"])
```

![](img/b901cac121f3ef121344c43ebcb162e0_77_0.png)

对于第一个预测变量的每个非参考水平与第二个预测变量的所有非参考水平的组合，都有一个项。与参考水平 OJ 相比，给药方式 VC 是显著的（p 值 < 0.05）。与参考剂量 0.5 mg 相比，1 mg 和 2 mg 剂量都是显著的（p 值 ≪ 0.05）。给药方式 suppVC 与剂量 1 mg 的交互作用不显著（p 值 > 0.05），但 suppVC 与剂量 2 mg 的交互作用是显著的（p 值 < 0.05）。这些结果与下面显示的方差分析分析得出相同的结论：

```python
import statsmodels.api as sm
from statsmodels.formula.api import ols
model12 = ols('len ~ C(dose) + supp + C(dose)*supp', data=mydata).fit()
print(sm.stats.anova_lm(model12))
```

| | df | sum_sq | mean_sq | F | PR(>F) |
|---|---|---|---|---|---|
| C(dose) | 2.0 | 2426.434333 | 1213.217167 | 91.999965 | 4.046291e-18 |
| supp | 1.0 | 205.350000 | 205.350000 | 15.571979 | 2.311828e-04 |
| C(dose):supp | 2.0 | 108.319000 | 54.159500 | 4.106991 | 2.186027e-02 |
| Residual | 54.0 | 712.106000 | 13.187148 | NaN | NaN |

该模型为：

$len = 13.23 - 5.25 \cdot suppVC + 9.47 \cdot dose1 + 12.83 \cdot dose2 - 0.68 \cdot suppVC \cdot dose1 + 5.33 \cdot suppVC \cdot dose2$

该模型被视为对总体截距的一系列加性项。根据预测变量的特定选择，我们得到平均估计值。以下是所有可能的组合预测：

```python
predictions = linear_model.get_prediction(
    pd.DataFrame({'dose': [0.5, 0.5, 1.0, 1.0, 2.0, 2.0],
                  'supp': ['OJ', 'VC', 'OJ', 'VC', 'OJ', 'VC']}))
df = pd.DataFrame(predictions.summary_frame(alpha=0.05))
df
```

| | mean | mean_se | mean_ci_lower | mean_ci_upper | obs_ci_lower | obs_ci_upper |
|---|---|---|---|---|---|---|
| 0 | 13.23 | 1.148353 | 10.927691 | 15.532309 | 5.594104 | 20.865896 |
| 1 | 7.98 | 1.148353 | 5.677691 | 10.282309 | 0.344104 | 15.615896 |
| 2 | 22.70 | 1.148353 | 20.397691 | 25.002309 | 15.064104 | 30.335896 |
| 3 | 16.77 | 1.148353 | 14.467691 | 19.072309 | 9.134104 | 24.405896 |
| 4 | 26.06 | 1.148353 | 23.757691 | 28.362309 | 18.424104 | 33.695896 |
| 5 | 26.14 | 1.148353 | 23.837691 | 28.442309 | 18.504104 | 33.775896 |

示例结束

### 2.4 模型选择

在本多元回归章节的开头，我们从一些可能与响应变量相关的预测变量开始，并使用最高（最不显著）的 p 值将它们逐一移除。保留这些无关变量只会阻碍模型的准确性和解释力。有许多不同的选择策略可以从模型中消除（修剪掉）不必要的预测变量，以获得更好的模型。包含所有可用解释变量的模型称为**全模型**。

拟合统计模型的主要目标是*忠实地表示数据及其内部的关系*。这是*拟合优度与复杂性之间的平衡行为*。**复杂性**与项的数量以及附加函数（转换、交互作用等）有关。**简约原则**是模型选择的原则，旨在找到一个尽可能简单（相对较低复杂性）的模型，而不会在主要方面牺牲拟合优度。当然，评估*预测变量或预测变量函数对响应影响的显著性*在这些决策中起着重要作用。变量选择的可能性数量随着变量数量呈指数增长，因此系统的选择算法对于此分析至关重要。有许多模型选择算法，通常会导致不同的最终模型。正如乔治·博克斯曾经说过的：“所有模型都是错的，但有些是有用的。”

还应注意，数据需要分为**训练**部分（用于创建模型）和**测试（验证）**部分（用于测试模型）。如果我们在创建模型的相同数据上测试模型，拟合往往过于乐观，并且容易对特定数据集过拟合，从而导致对新测试数据的结果更差。

此外，对预测变量的消除存在限制。正如我们在前面的示例中看到的，如果分类预测变量的至少一个非参考水平是显著的，则不能移除其单个不显著的水平。同样，如果模型中存在交互作用，则即使交互预测变量的低阶主效应在统计上不显著，也不能移除它们。最后，在多项式转换模型中，如果高阶项被认为是显著的，则不能移除模型中的所有低阶多项式项。

#### 2.4.1 模型选择标准

哪些标准可以用于选择算法？最小二乘模型旨在最小化残差平方和，我们之前定义过：

$$RSS = SSE = \sum_{i=1}^{n} [y_i - (b_0 + b_1x_{1,i} + b_2x_{2,i} + ... + b_px_{p,i})]^2$$

通常，训练集的均方误差（$MSE$）是测试数据集 $MSE$ 的低估。原因是当使用最小二乘法将模型拟合到训练数据时，回归系数被选择以最小化训练 $RSS$。当我们向模型添加更多预测变量（特征）时，它总是会减少，但测试误差可能会增加。因此，训练 $RSS$ 和由此产生的 $r^2$ 可能无法用于选择最佳模型，除非对此低估进行调整，因此我们定义了**调整后的** $r^2_{adj}$：

$$r^2_{adj} = 1 - \frac{\frac{SSE}{n-p-1}}{\frac{SST}{n-1}}$$

然而，正如我们在之前的示例中看到的那样，当我们减少模型时，它往往只发生轻微变化。还有许多其他更有效的度量标准用于模型选择。

例如，**Mallows的Cp**

$$C_p = \frac{1}{n}(RSS + 2p\hat{\sigma}^2)$$

其中$RSS$是训练数据集上的残差平方和，$p$是预测变量的数量，$\hat{\sigma}^2$是响应方差的估计值。$C_p$值越小，意味着模型越好。$C_p$在训练$RSS$上增加了$2p\hat{\sigma}^2$的惩罚项，以调整训练误差倾向于低估新数据测试误差的事实。只有当$RSS$的减少量显著高于惩罚项的增加量时，$C_p$才会下降。

对于我们的最小二乘模型，Mallows的$C_p$等价于针对一大类通过最大似然$\hat{L}$拟合的模型所定义的**赤池信息准则（AIC）**。

$$AIC = 2p - \ln(\hat{L}) = \frac{1}{n\hat{\sigma}^2}(RSS + 2p\hat{\sigma}^2)$$

**贝叶斯信息准则（BIC）**源于贝叶斯概率理论。对于具有$p$个预测变量的最小二乘模型，$BIC$由下式给出：

$$BIC = \frac{1}{n}(RSS + \log(n)p\hat{\sigma}^2)$$

与$C_p$类似，$BIC$对于测试误差较低的模型会更小，因此我们寻找具有最低$BIC$值的模型。因为对于任何合理的样本量$n$，$\log(n)>2$，所以$BIC$对具有许多变量的模型施加了更大的惩罚，因此它倾向于产生比$C_p$更小的模型。

#### 2.4.2 子集选择方法

最基本的选择方法是**最佳子集选择**，即对$p$个预测变量的每种可能组合都拟合一个最小二乘回归。存在$p$个具有一个预测变量的模型，$\frac{p(p-1)}{2}$个具有两个预测变量的模型，依此类推。每个预测变量可以包含在模型中或不包含，因此有$2^p$个可能的模型。假设$p=10$个预测变量，就有$2^{10}=1024$个模型需要研究。使用更有效的$AIC$或$BIC$方法之一来选择最佳模型。

模型数量的这种指数级增长是一个严重的计算问题。此外，具有非常大量预测变量的模型难以解释。因此，通常使用前向和后向逐步选择来代替。**前向逐步选择**从一个无预测变量的模型开始，每次添加一个能带来最大额外改进的预测变量。**后向逐步选择**从包含所有$p$个预测变量的完整模型开始，然后迭代地移除最不有用的预测变量，每次移除一个。我在本章开头的几个例子中已经说明了基于最高p值的后向选择。

模型选择

73

让我们在HELPrt数据上演示子集选择。我们将演示并比较两种特征选择方法：`SelectFromModel`（基于特征重要性）和`SequentialFeatureSelection`（依赖于贪婪的前向或后向方法）。

### 示例

使用`HELPrt`数据集演示子集选择。注意，变量集太大（超过30个变量），因此即使在使用选择技术之前，我们也使用命令`mydata[[]]`将注意力限制在八个可能相关的变量上。

```
[15]: import numpy as np;  import pandas as pd
import matplotlib.pyplot as plt; import seaborn as sns;
import statsmodels.api as sm; from scipy.stats import pearsonr
from statsmodels.formula.api import ols

# load dataset
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrt.csv"
mydata = pd.read_csv(url)    #
print('Full Frame dimensions: ',mydata.shape)

mydata = mydata[['cesd','age','mcs','pcs',
                  'pss_fr','homeless','substance','sex']];
print('Data Frame dimensions: ',mydata.shape)
# mydata.describe()  # only numerical vars
```

Full Frame dimensions:  (453, 31)
Data Frame dimensions:  (453, 8)

为了研究*基于系数的特征重要性*，所有数值变量必须*标准化*为均值为0、标准差为1。此外，为了使用sklearn中的`LinearRegression`，所有分类变量必须转换为虚拟变量。

```
[16]: feature_vars = ['age','mcs','pcs','pss_fr',
                     'homeless','substance','sex']
# numerical columns for input matrix X:
list_numerical = ['cesd','age','mcs','pcs','pss_fr'];

# Scale all numerical variables to z-scores
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(mydata[list_numerical])
mydata[list_numerical] = scaler.transform(mydata[list_numerical])
```

```
[17]: from sklearn.linear_model import LinearRegression

X = sm.add_constant(mydata[feature_vars])
# Categorical variables into dummy variables:
X = pd.get_dummies(X, columns = ['homeless',
       'substance','sex'],drop_first = True)
y = mydata.cesd

linear_reg = LinearRegression().fit(X, y)
importance = np.abs(linear_reg.coef_)
feature_names = np.array(linear_reg.feature_names_in_)
plt.bar(height=importance, x=feature_names)
plt.xticks(rotation=90, ha='right')
plt.title("Feature importances based on coefficients")
```

[17]: Text(0.5, 1.0, 'Feature importances via coefficients')

![](img/b901cac121f3ef121344c43ebcb162e0_82_0.png)

上图显示了系数的绝对值，由于数据已标准化为z分数，因此系数越大，重要性越高。我们现在可以根据这些绝对值选择所需数量的最重要特征。例如，仅包含两个最重要预测变量的模型应包含mcs和substance。

为了演示**前向**和**后向**选择，使用**SequentialFeatureSelector**（SFS）。*前向SFS*是一个贪婪过程，在每次迭代中，根据交叉验证分数（我们稍后将详细讨论交叉验证）选择最佳新特征添加到已选特征中。该算法从0个特征开始，并选择得分最高的最佳单个特征。重复此过程，直到达到所需的选定特征数量。*后向SFS*则反向进行，从所有特征开始，贪婪地逐一选择要移除的特征。两种方法如下所示。

```
from sklearn.feature_selection import SequentialFeatureSelector

sfsForward = SequentialFeatureSelector(
    linear_reg, n_features_to_select=2,
    direction="forward").fit(X, y)

sfsBackward = SequentialFeatureSelector(
    linear_reg, n_features_to_select=2,
    direction="backward").fit(X, y)

print(
    "Forward selection features: "
    f"{feature_names[sfsForward.get_support()]}"
)
print(
    "Backward selection features: "
    f"{feature_names[sfsBackward.get_support()]}"
)
```

Forward selection features: ['mcs' 'pcs']
Backward selection features: ['mcs' 'pcs']

在这种情况下，前向和后向选择选择了相同的特征集。通常，情况并非如此，这两种方法可能导致不同的特征。此外，SFS选择的特征与使用SelectFromModel的特征重要性选择的特征不同。

示例结束。

#### 2.4.3 预测精度与偏差-方差权衡

考虑在点x处的期望预测误差：

$Error(x) = E(Y - \hat{f}(x))^2$

它可以分解为三项：

$Error(x) = (E[\hat{f}(x)] - f(x))^2 + E[(\hat{f}(x) - E[\hat{f}(x)])^2] + \sigma_{\epsilon}^2$

$Error(x) = Bias^2 + Variance + Irreducible Error$

**偏差**是用模型近似现实问题时的误差。例如，线性回归假设响应和预测变量之间存在线性关系。如果真实的$f(x)$显著非线性，则使用线性回归不可能产生准确的估计——高偏差（**欠拟合**）。通常，更灵活的方法会导致更小的偏差。

**方差**是当使用不同的训练数据集估计预测$\hat{f}$时的变化。训练数据是随机的，因此对于一个好的模型，$\hat{f}$在不同训练集之间不应变化太大。对于高方差方法，训练数据的微小变化可能导致$\hat{f}$的较大变化。更灵活的统计方法具有更高的方差。例如，在灵活的非线性拟合中，改变任何数据点都可能导致估计$\hat{f}$发生显著变化，从而导致高方差。模型试图努力拟合特定数据集中的随机变化，这导致在测试集上的预测不佳（**过拟合**）。另一方面，最小二乘线拟合相对不灵活且方差较低，因为稍微移动任何单个观测值可能只会导致直线位置的微小偏移。偏差和方差的概念在下面流行的靶心图中得到了很好的说明。

```
[20]: import requests; from io import BytesIO; from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/VarianceBiasTarget.JPG'
page = requests.get(url); Image.open(BytesIO(page.content))
```

[20]:

随着我们增加方法的灵活性（模型复杂度），方差会增加而偏差会减小。然而，偏差的下降速度最初往往快于方差的增加速度。因此，预期的测试均方误差（$MSE$）会下降。然而，在某个点之后，增加灵活性只能为偏差带来微小的改善，却会显著增加方差。此时，测试$MSE$开始上升。我们可以在下面这张来自stackexchange（https://stats.stackexchange.com/questions/540494/bias-variance-train-and-test-validation-error-total-error）的免费标准图中看到这种**偏差-方差权衡**。

```python
import requests; from io import BytesIO;
from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/TestTrainBiasVar.JPG'
page = requests.get(url);
Image.open(BytesIO(page.content))
```

正如我们之前提到的，数据被分为训练部分和测试（验证）部分。模型在训练部分上进行拟合，然后在测试部分上进行评估。从上图中我们可以看到，随着方法灵活性的增加，训练误差持续下降，直到所有训练数据都被精确拟合到机器精度。然而，测试误差起初下降，但当方法变得过于灵活并拟合了训练数据集中不代表数据一般趋势的随机变异（过拟合）时，测试误差又会再次上升。这在测试误差中产生了特征性的**U形曲线**。这是偏差-方差权衡的又一种体现。

训练/验证测试集的随机划分有一些缺点。首先，测试误差的验证估计值会因哪些观测值被包含在训练集中而产生很大差异。其次，统计方法在训练观测值较少时往往表现更差，因此在训练子集上拟合的模型可能会高估在整个数据集上拟合的模型的测试误差率。**交叉验证**方法解决了这两个问题。

#### 2.4.4 交叉验证

**交叉验证**是一种重采样方法，用于在多个迭代中，在不同的数据子集上测试和训练模型。它有助于估计预测模型在新的、未见过的数据上的表现。有几种交叉验证技术。

**留一法交叉验证（LOOCV）**将每个观测值依次作为测试集，而其余的$n-1$个观测值构成训练集。由此产生的均方误差（MSE）被平均以提供最终估计。由于训练集几乎与完整数据集一样大，LOOCV产生无偏的测试误差估计，并避免了因测试集过小而高估误差。此外，LOOCV是确定性的——它总是产生相同的结果，因为数据划分中没有随机性。然而，它可能计算成本高昂，因为模型必须拟合$n$次。对于最小二乘线性或多项式回归，有一种快捷方法可以将LOOCV的计算成本降低到单次模型拟合，尽管这种快捷方法不能推广到其他模型。

LOOCV的一个常见替代方法是**K折交叉验证**。在这里，数据集被随机分成$k$个大小相等的组，或称为折（通常$k = 10$）。每一折作为测试集一次，而其余的$k - 1$折构成训练集。然后对每一折的误差进行平均。与LOOCV相比，K折交叉验证的计算要求较低，因为模型只需拟合$k$次而不是$n$次。尽管由于折的选择方式存在一些变异性，但这种变异性小于简单的验证集方法。

K折交叉验证通常在偏差和方差之间取得良好平衡。LOOCV在每个训练集中使用$n - 1$个观测值，提供几乎无偏的测试误差估计，但由于$n$个拟合模型之间的强相关性，往往具有高方差。相比之下，10折交叉验证通过平均来自训练在不太相似的子集上的模型的误差来减少方差，使其成为一种常用且通常是最优的方法。在本章及后续章节中，我们将探讨交叉验证在各种建模问题中的应用。

## 示例

让我们再次在HELPrct数据上演示验证训练/测试划分和交叉验证。

```python
import numpy as np;  import pandas as pd
import matplotlib.pyplot as plt;
import seaborn as sns;

# load dataset
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)
print('Dimensions: ',mydata.shape)

mydata = mydata[['cesd','age','mcs','pcs',
                  'pss_fr','homeless','substance','sex']];
print('Dimensions: ',mydata.shape)
# mydata.describe()  # only numerical vars
```

Dimensions: (453, 31)
Dimensions: (453, 8)

```python
# independent (feature) variables:
feature_vars = ['age','mcs','pcs','pss_fr',
                'homeless','substance','sex']
# numerical columns for input matrix X:
list_numerical = ['age','mcs','pcs','pss_fr'];

X = mydata[feature_vars] # Features
y = mydata.cesd # Target variable

# Categorical variables into dummy variables:
X = pd.get_dummies(X, columns = ['homeless',
        'substance','sex'],drop_first = True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25,
                         random_state=1)

# Scale all numerical X variables to z-scores.
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = scaler.transform(X_train[list_numerical])
X_test[list_numerical] = scaler.transform(X_test[list_numerical])

y_train_mean = np.mean(y_train);
y_train_std = np.std(y_train,ddof=1)
y_train = (y_train - y_train_mean)/y_train_std
y_test  = (y_test  - y_train_mean)/y_train_std
```

请注意，X_test的数值特征是使用基于训练数据X_train的缩放器进行转换的。如果我们使用基于所有X数据的缩放器，那么测试部分的信息就会“泄漏”到模型拟合中。

我们将演示使用**递归特征消除（RFE）**来选择“最佳模型”。它使用一个为特征分配权重的外部估计器（例如，线性模型的系数）来递归地考虑越来越小的特征集。最初，使用完整的特征集来训练估计器，并获得每个特征的重要性。然后，递归地逐一修剪最不重要的特征，直到达到所需的特征数量。

```python
# number of max features for feature ranking:
max_features = len(X_train.columns); max_features
```

8

```python
# first model with maximum number of features
from sklearn.linear_model import LinearRegression
lm = LinearRegression()
lm.fit(X_train, y_train)

import sklearn
from sklearn.feature_selection import RFE
rfe = RFE(lm, n_features_to_select = max_features)
rfe = rfe.fit(X_train, y_train)

# prediction on the test set:
y_pred = rfe.predict(X_test)

# comparing to test data:
r2 = sklearn.metrics.r2_score(y_test, y_pred)
rmse = sklearn.metrics.mean_squared_error(y_test, y_pred)
print('r2 = {:.4f},  rmse = {:.4f}'.format(r2,rmse))
```

r2 = 0.5641,  rmse = 0.4468

接下来，让我们用不同的特征数量重新运行上述代码，并观察调整后的$r^2$和$rmse$如何变化。

```python
# try another number of features
rfe = RFE(lm, n_features_to_select = 3)
rfe = rfe.fit(X_train, y_train)

y_pred = rfe.predict(X_test)

r2 = sklearn.metrics.r2_score(y_test, y_pred)
rmse = sklearn.metrics.mean_squared_error(y_test, y_pred)
print('r2 = {:.4f},  rmse = {:.4f}'.format(r2,rmse))
```

r2 = 0.5560,  rmse = 0.4550

交叉验证方法使我们能够找到“最佳”的特征数量。可以使用不同的指标来调优模型。我们将使用 $r^2$ 和 $MSE$。`cross_val_score` 的输出是一个分数数组，对应于模型在不同交叉验证折上的性能。

```python
# 对所有变量应用交叉验证，使用R2指标
from sklearn.model_selection import cross_val_score

lm = LinearRegression()
scores = cross_val_score(lm, X_train, y_train, scoring='r2', cv=10)
scores
```

```
array([0.46362764, 0.19836354, 0.36154566, 0.42533572,
       0.68025939, 0.55612951, 0.27508551, 0.64734351,
       0.36520147, 0.49989934])
```

还有其他指标可用于调优交叉验证。例如，最大化负损失的MSE指标：

```python
# 使用负损失的MSE指标：
scores = cross_val_score(lm, X_train, y_train,
                        scoring='neg_mean_squared_error', cv=10)
scores
```

```
array([-0.47622876, -0.66366325, -0.42020042, -0.61184498,
       -0.4515857, -0.52355507, -0.48704669, -0.44479773,
       -0.61333649, -0.38862404])
```

网格搜索与交叉验证提供了一个更通用的工具来拟合模型：

```python
# 网格搜索交叉验证：
from sklearn.model_selection import KFold
from sklearn.model_selection import GridSearchCV

FoldsInit = KFold(n_splits = 10,
                 shuffle = True, random_state = 1)
# 调优超参数的范围：
Parameters = [{'n_features_to_select':
               list(range(1, max_features))}]

lm = LinearRegression()
lm.fit(X_train, y_train)
rfe = RFE(lm)
```

```python
grid_cv = GridSearchCV(estimator = rfe,
                      parameter_grid = Parameters,
                      scoring= 'r2',
                      cv = FoldsInit, verbose = 1,
                      return_train_score=True)

grid_cv.fit(X_train, y_train)  # 拟合模型
```

```
Fitting 10 folds for each of 7 candidates, totaling 70 fits
```

```python
# 交叉验证结果太大，无法显示
cv_results = pd.DataFrame(grid_cv.cv_results_)
```

网格搜索产生了一个相当大的结果数据框。考虑绘制图表会更具信息量。

```python
# 绘制交叉验证结果
plt.figure(figsize=(16,6))

plt.plot(cv_results["param_n_features_to_select"],
         cv_results["mean_test_score"])
plt.plot(cv_results["param_n_features_to_select"],
         cv_results["mean_train_score"])
plt.xlabel('# of features')
plt.ylabel('$r^2$')
plt.legend(['test score', 'train score'],
           loc='upper left')
```

```
<matplotlib.legend.Legend at 0x242cb4aebd0>
```

![](img/b901cac121f3ef121344c43ebcb162e0_91_0.png)

正如我们所讨论的，*训练集* $r^2$ 持续增加，但*测试集* $r^2$ 在某个值处达到最大，这里是在5个特征时。因此，最优模型应该有5个特征。

```python
n_features_optimal = 5  # 基于上图

lm = LinearRegression()
lm.fit(X_train, y_train)

rfe = RFE(lm, n_features_to_select =
          n_features_optimal)
rfe = rfe.fit(X_train, y_train)

# 在测试集上预测
y_pred = lm.predict(X_test)
r2 = sklearn.metrics.r2_score(y_test, y_pred)
print(r2)
```

```
0.5641001802299492
```

要查看哪些列被包含在模型中以及它们的相对排名，我们可以运行以下代码：

```python
for i in range(X.shape[1]):
    print('Column: %22s, Selected %8s, Rank: %.2f' %
          (list(X.columns.values)[i], rfe.support_[i],
           rfe.ranking_[i]))
```

```
Column:                     age, Selected    False, Rank: 3.000
Column:                     mcs, Selected     True, Rank: 1.000
Column:                     pcs, Selected     True, Rank: 1.000
Column:                  pss_fr, Selected    False, Rank: 2.000
Column:          homeless_housed, Selected    False, Rank: 4.000
Column:      substance_cocaine, Selected     True, Rank: 1.000
Column:       substance_heroin, Selected     True, Rank: 1.000
Column:              sex_male, Selected     True, Rank: 1.000
```

mcs、pcs、substance和sex是第一等级，而homeless和age的重要性较低。我们用其他方法也看到了类似的结果。

示例结束。

#### 2.4.5 收缩方法（岭回归和Lasso回归）

模型选择的收缩方法约束或正则化系数估计，并有效地将它们收缩到零。这可以显著减少模型的方差。

### 岭回归

岭回归的进行方式类似于常规最小二乘法，但系数是通过最小化带有基于调优参数 $\lambda$ 的收缩惩罚项的 $RSS$ 来估计的：

$$\sum_{i=1}^{n}(y_i - \beta_0 - \sum_{j=1}^{p}\beta_j x_{ij})^2 + \lambda \sum_{j=1}^{p}\beta_j^2 = RSS + \lambda \sum_{j=1}^{p}\beta_j^2$$

最小化 $RSS$ 仍然是为了很好地拟合数据，但收缩惩罚项 $\lambda \sum_{j=1}^{p}\beta_j^2$ 试图将非截距系数 $\beta_1, \beta_2, ...\beta_p$ 收缩到0。调优参数 $\lambda$ 控制这两项对回归系数估计的相对影响。当 $\lambda = 0$ 时，我们得到标准的最小二乘回归。随着 $\lambda$ 增加，岭回归系数估计值收缩到零。最佳值通常通过交叉验证选择。请注意，与仅使用 $RSS$ 进行的常规回归不同，岭回归惩罚项取决于预测变量的尺度，因此*提前将它们标准化为z分数*以避免大数值预测变量的不当影响非常重要。随着 $\lambda$ 增加，岭回归拟合的灵活性降低，导致方差减小但偏差增加（偏差-方差权衡）。

岭回归在最小二乘估计具有高方差的情况下效果最好。例如，考虑一种情况，其中最小二乘线性模型是合适的（低偏差），但方差很高——即训练数据的微小变化可能导致最小二乘系数估计的较大变化。这可能发生在预测变量数量 $p$ 相对较大的情况下。事实上，如果 $p > n$，那么最小二乘法根本不适用（没有唯一解）。另一方面，岭回归仍然可以通过以偏差的小幅增加换取方差的大幅减少来很好地工作。

与需要遍历 $2^p$ 个模型的最佳子集选择相比，岭回归在计算上具有显著优势，对于较大的 $p$，这在计算上是不可行的。另一方面，对于任何固定的 $\lambda$，岭回归只拟合一个模型。事实上，同时运行所有 $\lambda$ 的岭回归所需的计算几乎与最小二乘法相同。

同时，与子集选择模型不同，岭回归在最终模型中包含所有 $p$ 个预测变量。惩罚项 $\lambda \sum_{j=1}^{p}\beta_j^2$ 将所有系数向零收缩，但没有一个系数恰好变为零。如果预测变量已适当地标准化为z分数，我们可以尝试解释其相对大小，但仍然——它不会选择一个预测变量更少的更简约的模型。

### Lasso回归

Lasso回归通过在收缩惩罚项中引入 $L_1$ 范数而不是 $L_2$ 范数来克服这一缺点：

$$\sum_{i=1}^{n}(y_i - \beta_0 - \sum_{j=1}^{p}\beta_j x_{ij})^2 + \lambda \sum_{j=1}^{p}|\beta_j| = RSS + \lambda \sum_{j=1}^{p}|\beta_j|$$

Lasso回归也将系数估计值向零收缩，但某些系数被强制恰好为零，这导致了变量选择（稀疏模型）和更清晰的模型解释。与岭回归类似，最佳值通过交叉验证选择，并且预测变量必须提前标准化为z分数。

岭回归和Lasso回归可以替代地表示为如下约束优化问题：

$$Ridge: \quad Minimize \sum_{i=1}^{n} (y_i - \beta_0 - \sum_{j=1}^{p} \beta_j x_{ij})^2 \quad subject \quad to \quad \sum_{j=1}^{p} \beta_j^2 \leq s$$

$$Lasso: \quad Minimize \sum_{i=1}^{n} (y_i - \beta_0 - \sum_{j=1}^{p} \beta_j x_{ij})^2 \quad subject \quad to \quad \sum_{j=1}^{p} |\beta_j| \leq s$$

对于只有两个预测变量（$p = 2$）的情况，岭回归系数估计在圆 $\beta_1^2 + \beta_2^2 \leq s$ 内具有最小的 $RSS$，而Lasso系数在菱形 $|\beta_1| + |\beta_2| \leq s$ 内具有最小的 $RSS$。这在下面的标准图中得到了很好的说明：

```python
import requests;
from io import BytesIO;
from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/LassoRidge2d.JPG'
page = requests.get(url);
Image.open(BytesIO(page.content))
```

![](img/b901cac121f3ef121344c43ebcb162e0_94_0.png)

## 模型选择

以 $\hat{\beta}$ 为中心的椭圆是残差平方和（$RSS$）的等值线。Lasso 和岭回归的系数由椭圆首次触及约束区域的点给出。岭回归的约束是圆形的，没有尖角，因此交点通常不会出现在坐标轴上。所以，岭回归的系数估计通常是非零的。另一方面，Lasso 的约束在每个坐标轴上都有角点，因此椭圆通常会在坐标轴上与约束区域相交，导致系数为零。这自然地推广到高维的超球面和超菱形（多面体）。

需要注意的是，对于特定问题，Lasso 和岭回归哪个表现更好，取决于我们是否预期会有多个预测变量的系数为零；如果不是，岭回归可能提供误差更小的更好预测。然而，与响应相关的预测变量数量事先是未知的，因此必须使用交叉验证来决定在特定数据集上哪个更好。选择“最佳”的 $\lambda$ 以提供最小的误差也很重要。

## 示例

作为一个例子，我们使用一个较小的经典 `mtcars` 数据文件，以便我们能更容易地看到系数的收缩。

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.preprocessing import StandardScaler
from sklearn.preprocessing import scale
from sklearn.model_selection import train_test_split
from sklearn.linear_model import Ridge, RidgeCV, Lasso, LassoCV
from sklearn.metrics import mean_squared_error
```

使用 sklearn 包来执行岭回归和 Lasso 回归。`Ridge()` 和 `Lasso()` 直接拟合回归模型，而 `RidgeCV()` 和 `LassoCV()` 执行交叉验证。

```python
# 加载和处理文件
mydata = pd.read_csv('https://raw.githubusercontent.com/plotly/datasets/master/mtcars.csv')
# 移除 NA
mydata = mydata.dropna()
mydata.head()
```

```python
# 自变量（特征）：
feature_vars = ['cyl', 'disp', 'hp', 'drat',
                'wt', 'qsec', 'vs', 'am', 'gear', 'carb']
# 数值变量：
list_numerical = ['disp', 'hp', 'drat', 'wt', 'qsec']

X = mydata[feature_vars]  # 特征
y = mydata.mpg  # 目标变量

# 将分类变量转换为虚拟变量：
X = pd.get_dummies(X, columns=['am', 'vs'],
                   drop_first=True)

# 将 X 和 y 分割为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=1)

# 将所有数值变量标准化为 z 分数
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = scaler.transform(X_train[list_numerical])
X_test[list_numerical] = scaler.transform(X_test[list_numerical])

y_train_mean = np.mean(y_train)
y_train_std = np.std(y_train, ddof=1)
y_train = (y_train - y_train_mean) / y_train_std
y_test = (y_test - y_train_mean) / y_train_std
```

`Ridge()` 函数有一个 alpha 参数（即 $\lambda$，只是名称不同），用于调整模型。我们创建一个包含广泛范围 $\lambda$ 值的数组，这些值基于 10 的幂，从非常大（仅包含截距的空模型）到非常小（常规最小二乘回归）。

```python
alphas = 10**np.linspace(5, -3, 200) * 0.5
# print(alphas)
```

我们使用每个 $\lambda$ 运行岭回归并保存系数：

```python
ridge = Ridge()
coefs = []

for a in alphas:
    ridge.set_params(alpha=a)
    ridge.fit(X_train, y_train)
    coefs.append(ridge.coef_)

np.shape(coefs)
```

```
(200, 10)
```

绘制这些系数值序列，以说明 λ 值的增加如何将模型系数驱动至 0。

```python
ax = plt.gca()
ax.plot(alphas, coefs)
ax.set_xscale('log')
plt.axis('tight')
plt.xlabel('alpha')
plt.ylabel('weights')
```

```
Text(0, 0.5, 'weights')
```

![岭回归系数图](img/b901cac121f3ef121344c43ebcb162e0_97_0.png)

接下来，我们在训练集上拟合一个岭回归模型，并在测试集上评估其均方误差（MSE）。目前，使用任意的 alpha = 10。

```python
ridge2 = Ridge(alpha=10)
# 在训练数据上拟合
ridge2.fit(X_train, y_train)
# 预测测试数据
pred2 = ridge2.predict(X_test)
print(pd.Series(ridge2.coef_, index=X.columns))
print('\nTest data MSE = ',
      mean_squared_error(y_test, pred2))  # 测试 MSE
```

```
cyl    -0.080381
disp   -0.101307
hp     -0.085435
drat    0.156755
wt     -0.220528
qsec   -0.001016
gear    0.096509
carb   -0.148460
am_1    0.082441
vs_1   -0.014402
dtype: float64

Test data MSE =  0.45920978027610504
```

作为比较，让我们创建一个具有非常大 λ 的岭模型，它将所有系数驱动至零，实际上对应于一个没有预测变量的空模型（过度收缩）。它具有高度偏差，导致 MSE 高得多。

```python
ridge3 = Ridge(alpha=10**10)
ridge3.fit(X_train, y_train)
pred3 = ridge3.predict(X_test)
print(pd.Series(ridge3.coef_, index=X.columns))
print('\nTest MSE = ',
      mean_squared_error(y_test, pred3))  # 测试 MSE
```

```
cyl   -3.311491e-09
disp  -1.939315e-09
hp    -1.825397e-09
drat   1.796395e-09
wt    -2.038610e-09
qsec   9.201327e-10
gear   7.691613e-10
carb  -2.209132e-09
am_1   6.130436e-10
vs_1   6.429116e-10
dtype: float64

Test MSE =  2.206744339426747
```

另外，让我们创建一个 λ = 0 的岭模型，对应于标准线性模型（完全没有收缩）。

```python
ridge2 = Ridge(alpha=0)
ridge2.fit(X_train, y_train)
pred = ridge2.predict(X_test)
print(pd.Series(ridge2.coef_, index=X.columns))
print('\nTest MSE = ', mean_squared_error(y_test, pred))  # 测试 MSE
```

```
cyl      0.255624
disp     0.245860
hp      -0.171200
drat     0.305311
wt      -0.609895
qsec     0.309174
gear     0.465191
carb    -0.218181
am_1     0.251257
vs_1    -0.027070
dtype: float64

Test MSE =  0.6343972570562748
```

MSE 比 λ = 10 的岭回归略高。

我们没有像上面那样任意选择 λ = 10，而是使用 `RidgeCV()` 进行交叉验证来选择调整参数。默认情况下，该函数执行广义交叉验证（一种高效的 LOOCV 形式），但我们可以通过 `cv = 10` 来更改它。

```python
ridgecv = RidgeCV(alphas=alphas,
                  scoring='neg_mean_squared_error')
ridgecv.fit(X_train, y_train)
ridgecv.alpha_  # 交叉验证误差最小的参数
```

```
5.744755000936543
```

现在，我们使用最优参数重新运行岭回归。

```python
ridge4 = Ridge(alpha=ridgecv.alpha_)
ridge4.fit(X_train, y_train)
mean_squared_error(y_test, ridge4.predict(X_test))
```

```
0.4540428098893712
```

这代表测试 MSE 的进一步改善。让我们看看系数：

```python
ridge4.fit(X_train, y_train)
pd.Series(ridge4.coef_, index=X.columns)
```

```
cyl    -0.041712
disp   -0.091496
hp     -0.085220
drat    0.183559
wt     -0.260905
qsec    0.014237
gear    0.126323
carb   -0.168192
am_1    0.098558
vs_1   -0.028085
dtype: float64
```

正如预期的那样，没有一个系数恰好为零，因为岭回归不执行变量选择，但由于我们将所有数值变量正则化为相应的 z 分数，我们可以比较相对大小。可以说，disp、qsec、am 和 vs 比其他变量更不重要。

让我们考虑使用 Lasso 回归处理相同的数据文件。

```python
alphas = 10**np.linspace(5, -3, 200) * 0.5
lasso = Lasso()
coefs = []

for a in alphas:
    lasso.set_params(alpha=a)
    lasso.fit(scale(X_train), y_train)
    coefs.append(lasso.coef_)

ax = plt.gca()
ax.plot(alphas * 2, coefs)
ax.set_xscale('log')
plt.axis('tight')
plt.xlabel('alpha')
plt.ylabel('weights')
```

```
Text(0, 0.5, 'weights')
```

![Lasso 系数图](img/b901cac121f3ef121344c43ebcb162e0_101_0.png)

在 Lasso 系数图中，一些系数比其他系数更早地精确为零。让我们计算 10 折交叉验证以选择最佳 alpha，重新拟合模型，并计算相关的测试误差：

```python
lassocv = LassoCV(alphas=None,
                  cv=10, max_iter=100000)
lassocv.fit(X_train, y_train)
print('Best alpha = ', lassocv.alpha_)
lasso.set_params(alpha=lassocv.alpha_)
lasso.fit(X_train, y_train)
print('Fit using MSE error with best alpha = ',
      mean_squared_error(y_test, lasso.predict(X_test)))
```

```
Best alpha = 0.027723158214665915
Fit using MSE error with best alpha = 0.5267394764521105
```

这比空模型和最小二乘法的测试集 MSE 低得多，并且只比通过交叉验证选择 alpha 的岭回归的测试 MSE 稍差。然而，Lasso 相对于岭回归有一个显著优势，即所得的系数估计是稀疏的——一些系数恰好为零，如下所示。

```python
pd.Series(lasso.coef_, index=X.columns)
```

### 2.5 逻辑回归

当响应变量为二元（1/0，是/否等）时，逻辑回归用于拟合回归模型。以下是一些典型例子：
- 医学研究人员可能想了解运动、BMI、胆固醇等如何影响心脏病发作（是/否）的概率。
- 高中生和大学管理人员希望了解GPA、ACT成绩和AP课程数量如何影响被大学录取（是/否）的概率。
- 商业安全专家想知道交易金额和信用评分是否会影响给定交易为欺诈（是/否）的概率。
- 银行官员希望了解客户财务数据如何影响贷款违约（是/否）的概率。

为什么我们不能直接使用普通的线性回归？首先，普通线性回归的主要假设是残差呈正态分布，这对于二元结果来说显然不成立。原则上，我们可以对编码为0和1的响应变量拟合线性回归，并预测，例如，如果结果 > 0.5则贷款违约，否则不违约。但线性模型的结果很容易超出[0,1]区间，这无法被解释为概率（如下图左侧所示）。此外，0/1虚拟结果方法无法扩展到具有两个以上水平的定性响应。

```python
import numpy as np;
import matplotlib.pyplot as plt
```

```python
x = np.linspace(-6, 6, 200)
ya = 0.1+0.5*x;  yb = np.exp(x)/(1+np.exp(x));
fig, ax = plt.subplots(1,2,
    figsize= (10,6), sharex=True)
ax[0].plot(x,ya); ax[1].plot(x,yb);
```

![](img/b901cac121f3ef121344c43ebcb162e0_103_0.png)

**逻辑回归**并不试图直接建模定性响应，而是建模结果属于特定类别的概率，例如P(欺诈 | 给定解释变量)。它使用一个范围在[0,1]之间的**S形（sigmoid）**函数，如上图右侧所示。

> $$P(x) = \frac{e^{b_0+b_1x_1+b_2x_2+...+b_px_p}}{1+e^{b_0+b_1x_1+b_2x_2+...+b_px_p}} = \frac{1}{e^{-b_0-b_1x_1-b_2x_2-...-b_px_p}+1}$$ (2.4)

请注意，与之前使用最小二乘法拟合的标准线性回归不同，逻辑模型是使用**最大似然法**拟合的。

求解指数，我们得到：

> $$P(x) = \frac{e^{Linear}}{1+e^{Linear}} \implies P(x) + P(x)e^{Linear} = e^{Linear} \implies \frac{P(X)}{1-P(X)} = e^{b_0+b_1x_1+b_2x_2+...+b_px_p}$$ (2.5)

事件发生概率$P(X)$与不发生概率$1 - P(x)$的比率是**优势比**。对于非常低的事件概率，$P(X) \approx 0$且优势比$\frac{P(X)}{1-P(X)} \approx 0$，但对于非常高的概率$P(X) \approx 1 \implies \frac{P(X)}{1-P(X)} \to \infty$。例如，如果10个客户中有1个违约

$$P(x) = 0.1 \implies \frac{P(X)}{1 - P(X)} = \frac{0.1}{1 - 0.1} = \frac{1}{9} \approx 0.111$$

另一方面，如果10个客户中有9个违约

$$P(x) = 0.9 \implies \frac{P(X)}{1 - P(X)} = \frac{0.9}{1 - 0.9} = \frac{9}{1} = 9$$

对两边取自然对数，我们得到：

$$\log \left( \frac{P(X)}{1 - P(X)} \right) = b_0 + b_1x_1 + b_2x_2 + ... + b_px_p \quad (2.6)$$

左边称为**对数优势或logit**。Logit是**关于$X$线性的**。对于普通的线性回归模型，例如$b_1$的系数（斜率）表示在保持所有其他预测变量不变的情况下，$x_1$每增加一个单位，输出$y$的平均变化。类似地，对于逻辑回归，$x_1$增加一个单位会使对数优势变化$b_1$，或者等价地，它将优势乘以$e^{b_1}$，同样保持所有其他预测变量不变。如果$b_1$为正，则增加$x_1$会增加概率$P(X)$。如果$b_1$为负，则增加$x_1$会降低概率$P(X)$。请注意，与线性模型不同，由于sigmoid函数的非线性性质，每个$x_i$单位变化引起的$P(X)$变化率取决于$x_i$的当前值。

逻辑回归的输出与线性回归的输出非常相似。系数估计的准确性如前所述通过标准误差来衡量，但使用z统计量（而非t统计量）和相应的p值来评估统计显著性。

### 示例

让我们首先考虑一个基于GRE、GPA和申请人本科学校排名（二元.csv文件可从https://stats.oarc.ucla.edu/stata/dae/logistic-regression/获取）的研究生院录取示例。排名记录为1-4，其中1为最高。我们将使用逻辑回归构建一个模型，试图预测录取状态（0 否 / 1 是）。

```python
import numpy as np; import pandas as pd;
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
```

```python
from sklearn.metrics import confusion_matrix, accuracy_score
import statsmodels.api as sm;
import statsmodels.formula.api as smf

url="https://stats.idre.ucla.edu/stat/data/binary.csv"
mydata = pd.read_csv(url)   #
print('Data Frame dimensions: ',mydata.shape)
print(mydata.head())
# mydata.describe()  # only numerical vars
```

Data Frame dimensions:  (400, 4)
   admit  gre  gpa  rank
0      0  380  3.61     3
1      1  660  3.67     3
2      1  800  4.00     1
3      1  640  3.19     4
4      0  520  2.93     4

首先，通过将列分为因变量（目标变量）和自变量（特征变量）来准备数据。

```python
feature_vars = ['gre','gpa','rank']
# numerical columns for input matrix X:
list_numerical = ['gre','gpa'];

X = mydata[feature_vars] # Features
X = sm.add_constant(X)  # add constant column
y = mydata.admit # Target variable

# Categorical variables into dummy variables:
X = pd.get_dummies(X, columns = ['rank'],drop_first = True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=1)

# Scale all numerical X variables to z-scores
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = scaler.transform(X_train[list_numerical])
```

```python
X_test[list_numerical] = scaler.transform(X_test[list_numerical])
```

使用smf.logit()拟合数据。

```python
# building the model and fitting the data
df = pd.concat([y_train,X_train],axis=1)
df.columns.values[0] = "admit"
log_reg = smf.logit(formula=
    'admit~gre+gpa+rank_2+rank_3+rank_4',
    data=df).fit()
# printing the summary table
print(log_reg.summary())
```

```
Optimization terminated successfully.
         Current function value: 0.571826
         Iterations 5
                           Logit Regression Results
==============================================================================
Dep. Variable:                  admit   No. Observations:                  300
Model:                          Logit   Df Residuals:                      294
Method:                           MLE   Df Model:                            5
Date:                Mon, 19 Aug 2024   Pseudo R-squ.:                  0.07636
Time:                        07:17:02   Log-Likelihood:                -171.55
converged:                       True   LL-Null:                       -185.73
Covariance Type:            nonrobust   LLR p-value:                 3.089e-05
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     -0.1410      0.335     -0.421      0.674      -0.798       0.516
rank_2[T.True] -0.3732      0.394     -0.948      0.343      -1.144       0.398
rank_3[T.True] -1.1341      0.409     -2.772      0.006      -1.936      -0.332
rank_4[T.True] -1.2871      0.488     -2.637      0.008      -2.244      -0.331
gre             0.1975      0.149      1.324      0.186      -0.095       0.490
gpa             0.3687      0.151      2.444      0.015       0.073       0.664
==============================================================================
```

让我们考虑上述摘要表中的各项：
- coef：回归方程中自变量的系数。
- Log-Likelihood：对数(最大似然估计)，其中MLE = 最大似然估计。
- LL-Null：仅包含截距（基准水平）而没有自变量的模型的对数似然。
- Pseudo R-squ.：最小二乘线性回归中R平方值的替代品。它是零模型与完整模型的对数似然之比。

请注意，在上述模型中，gre的p值不显著。让我们移除它（尽管领域知识建议保留它）。

```python
feature_vars = ['gpa','rank']
# numerical columns:
list_numerical = ['gpa'];
```

## 示例

在这个示例中，我们将研究一个关于皮马印第安部落糖尿病的经典数据文件。该文件包含皮马部落女性的几项健康测量指标，以及一个指示标签变量（0/1），表示她们是否患有糖尿病。我们将使用逻辑回归来构建一个模型，试图预测这个变量。

```python
# %reset
import numpy as np; import pandas as pd;
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import \
        confusion_matrix, accuracy_score
```

```python
X = mydata[feature_vars] # 特征
X = sm.add_constant(X)
y = mydata.admit # 目标变量

X = pd.get_dummies(X, columns = ['rank'],
                   drop_first = True)

from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.25, random_state=1)

from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = \
    scaler.transform(X_train[list_numerical])
X_test[list_numerical] = \
    scaler.transform(X_test[list_numerical])

df = pd.concat([y_train,X_train],axis=1)
df.columns.values[0] = "admit"
log_reg = smf.logit(
    formula='admit~gpa+rank_2+rank_3+rank_4',
    data=df).fit()
print(log_reg.summary())
```

```
Optimization terminated successfully.
         Current function value: 0.574779
         Iterations 5
                           Logit Regression Results
==============================================================================
Dep. Variable:                  admit   No. Observations:                  300
Model:                          Logit   Df Residuals:                      295
Method:                           MLE   Df Model:                            4
Date:                Mon, 19 Aug 2024   Pseudo R-squ.:                  0.07159
Time:                        07:17:02   Log-Likelihood:                -172.43
converged:                       True   LL-Null:                       -185.73
Covariance Type:            nonrobust   LLR p-value:                 2.402e-05
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     -0.0984      0.331     -0.297      0.766      -0.747       0.551
rank_2[T.True] -0.3991      0.391     -1.022      0.307      -1.165       0.367
rank_3[T.True] -1.1968      0.404     -2.959      0.003      -1.989      -0.404
rank_4[T.True] -1.3189      0.485     -2.717      0.007      -2.270      -0.367
gpa             0.4516      0.138      3.278      0.001       0.182       0.722
==============================================================================
```

现在所有变量都显著了。请注意，即使`rank_2`大学等级与基准`rank_1`相比不显著，也不能将其移除，因为`rank`的其他等级是显著的。`gpa`变量的系数为正，因此在保持其他变量不变的情况下，更高的值会增加录取机会。`rank_3`和`rank_4`变量的系数为负，因此拥有声望较低的本科学位的人录取概率较低。例如，`rank_3`有显著的降低，系数为$-1.19$（p值$< 0.05$）。也就是说，在保持其他变量不变的情况下，一名学生的几率比是拥有`rank_1`本科学位学生的$e^{-1.19} = 0.304$倍。应该记住，实际的降低程度取决于预测变量的值，因为逻辑模型*不是*一条直线。如果一名具有相同`gpa`的学生来自`rank_4`大学，她的录取几率比会下降$e^{-1.32} = 0.267$。

`predict()`函数给出被录取的概率。然后对这些概率进行四舍五入（因此0.5是断点），以获得0或1的离散值。我们可以使用这些值来生成混淆矩阵，这是一个评估分类模型性能的列联表。请注意，也可以指定0.5以外的断点。

```python
from sklearn.linear_model import LogisticRegression
logreg = LogisticRegression(solver = 'lbfgs',
    random_state=16) # lbfgs求解器更快
# 在训练数据集上拟合
logreg.fit(X_train, y_train)
# 在测试数据集上预测
y_pred = logreg.predict(X_test)

from sklearn.metrics import \
    ConfusionMatrixDisplay, confusion_matrix
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

![](img/b901cac121f3ef121344c43ebcb162e0_108_0.png)

分类报告提供了混淆矩阵结果的深入视图。它显示了您训练的分类模型的精确率、召回率、F1分数和支持数。**精确率**是真正例与真正例和假正例之和的比率。**召回率**是真正例与真正例和假负例之和的比率。**F1分数**是精确率和召回率的加权调和平均值。它越接近1.0，模型的预期性能就越好。最后，**支持数**是数据集中该类别的实际出现次数。它在不同模型之间没有变化，只是诊断性能评估过程。例如，对于被录取的学生（1）：

$$Precision = \frac{TP}{TP + FP} = \frac{5}{5 + 3} = 0.625$$

$$Recall = \frac{TP}{TP + FN} = \frac{5}{5 + 29} = 0.147$$

$$F_{1\ score} = \frac{2}{\frac{1}{0.625} + \frac{1}{0.147}} = 0.238$$

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | 精确率 | 召回率 | F1分数 | 支持数 |
|---|---|---|---|---|
| 0 | 0.68 | 0.95 | 0.80 | 66 |
| 1 | 0.62 | 0.15 | 0.24 | 34 |
| 准确率 | | | 0.68 | 100 |
| 宏平均 | 0.65 | 0.55 | 0.52 | 100 |
| 加权平均 | 0.66 | 0.68 | 0.61 | 100 |

受试者工作特征（ROC）曲线是一个图表，说明了二元分类器在其阈值变化时的诊断能力。它显示了在所有可能的阈值设置下，真正例率（TPR）与假正例率（FPR）的关系。真正例率（灵敏度）是如果条件确实存在，则检测到该条件的概率。假正例率（1 – 特异度）是错误检测到不存在的条件（误报）的概率。在我们的问题中，TPR是逻辑回归分类器正确识别被录取学生的比率，FPR是它错误地声称未被录取的学生被录取的比率。或者，ROC是决策规则的功效作为第一类错误函数的图表。

下图（来自[https://commons.wikimedia.org/wiki/File:Roc_curve.svg](https://commons.wikimedia.org/wiki/File:Roc_curve.svg)）说明了45度随机分类器对角线，以及更好的方法如何产生越来越接近左上角的ROC曲线。ROC曲线下面积（AUC）应与随机分类器进行比较，随机分类器的AUC为$\frac{1 \cdot 1}{2} = 0.5$。

```python
import requests; from io import BytesIO;
from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/main/ROCexplain.JPG'
page = requests.get(url);
img = Image.open(BytesIO(page.content));
img.resize((350, 350))
```

![](img/b901cac121f3ef121344c43ebcb162e0_110_0.png)

```python
from sklearn.metrics import RocCurveDisplay
from sklearn.metrics import roc_curve
from sklearn import metrics

y_score = logreg.decision_function(X_test)

fpr, tpr, _ = roc_curve(y_test, y_score,
                        pos_label=logreg.classes_[1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[89]: [<matplotlib.lines.Line2D at 0x242cde69910>]

![](img/b901cac121f3ef121344c43ebcb162e0_111_0.png)

在我们的案例中，ROC曲线相对接近随机分类器，AUC不是很高。然而，这是一个相当难以正确分类的例子，我们稍后也会看到其他方法的情况。

示例结束。

import statsmodels.api as sm
import statsmodels.formula.api as smf

url = "https://raw.githubusercontent.com/leonkag/Statistics0/main/pima.csv"
mydata = pd.read_csv(url)
print('数据框维度：', mydata.shape)
print(mydata.head())
# mydata.describe()  # 仅数值摘要

数据框维度：(768, 10)
number pregnant glucose bp skin insulin bmi pedigree age label
0 0 6 148 72 35 0 33.6 0.627 50 1
1 1 1 85 66 29 0 26.6 0.351 31 0
2 2 8 183 64 0 0 23.3 0.672 32 1
3 3 1 89 66 23 94 28.1 0.167 21 0
4 4 0 137 40 35 168 43.1 2.288 33 1

准备数据并构建第一个模型：

feature_vars = ['pregnant', 'glucose', 'bp', 'skin',
                'insulin', 'bmi', 'pedigree', 'age']

# 输入矩阵 X 的数值列
list_numerical = ['glucose', 'bp', 'skin', 'insulin',
                  'bmi', 'pedigree', 'age']

X = mydata[feature_vars]  # 特征
# 为模型添加常数列
X = sm.add_constant(X)
y = mydata.label  # 目标变量

# 将分类变量转换为虚拟变量。
# X = pd.get_dummies(X, columns = [], drop_first = True)

# 将 X 和 y 划分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=1)

# 将所有数值型 X 变量标准化为 z 分数
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])

X_train[list_numerical] = scaler.transform(X_train[list_numerical])
X_test[list_numerical] = scaler.transform(X_test[list_numerical])

# 构建模型并拟合数据
df = pd.concat([y_train, X_train], axis=1)
df.columns.values[0] = "label"
log_reg = smf.logit(formula=
    'label~pregnant+insulin+bmi+age+glucose+bp+pedigree',
    data=df).fit()
print(log_reg.summary())

优化成功终止。
         当前函数值：0.474172
         迭代次数：6
                           Logit 回归结果                            
==============================================================================
因变量：                  label   观测值数量：                  576
模型：                          Logit   残差自由度：                      568
方法：                           MLE   模型自由度：                            7
日期：                Mon, 19 Aug 2024   伪 R 平方：                  0.2644
时间：                        07:17:04   对数似然值：                -273.12
收敛：                       True   LL-Null：                       -371.29
协方差类型：            nonrobust   LLR p 值：                 6.828e-39
==============================================================================
                 系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     -1.3366      0.185     -7.225      0.000      -1.699      -0.974
pregnant       0.1183      0.037      3.235      0.001       0.047       0.190
insulin       -0.0981      0.110     -0.889      0.374      -0.314       0.118
bmi            0.6763      0.126      5.388      0.000       0.430       0.922
age            0.1673      0.126      1.327      0.185      -0.080       0.414
glucose        1.1115      0.133      8.333      0.000       0.850       1.373
bp            -0.2986      0.114     -2.631      0.009      -0.521      -0.076
pedigree       0.1944      0.110      1.763      0.078      -0.022       0.410
==============================================================================

请注意，在上述模型中，年龄和胰岛素水平不显著（p 值 > 0.05）。然而，根据医学知识，胰岛素水平应该是重要的，因此我们只移除年龄。

feature_vars = ['pregnant', 'glucose', 'bp', 'skin',
                'insulin', 'bmi', 'pedigree']
# 后续输入矩阵 X 的数值列！
list_numerical = ['glucose', 'bp', 'skin',
                  'insulin', 'bmi', 'pedigree']

X = mydata[feature_vars]  # 特征

X = sm.add_constant(X)
y = mydata.label  # 目标变量

# 将 X 和 y 划分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=1)

# 将所有数值型 X 变量标准化为 z 分数
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = scaler.transform(X_train[list_numerical])
X_test[list_numerical] = scaler.transform(X_test[list_numerical])

# 构建模型并拟合数据
df = pd.concat([y_train, X_train], axis=1)
df.columns.values[0] = "label"
log_reg = smf.logit(formula=
    'label~pregnant+insulin+bmi+glucose+bp+pedigree',
    data=df).fit()
# 打印摘要表
print(log_reg.summary())

优化成功终止。
         当前函数值：0.475686
         迭代次数：6
                           Logit 回归结果                          
==============================================================================
因变量：                  label   观测值数量：                  576
模型：                          Logit   残差自由度：                      569
方法：                           MLE   模型自由度：                            6
日期：                Mon, 19 Aug 2024   伪 R 平方：                  0.2621
时间：                        07:17:04   对数似然值：                -273.99
收敛：                       True   LL-Null：                       -371.29
协方差类型：            nonrobust   LLR p 值：                 2.677e-39
==============================================================================
                 系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     -1.4171      0.175     -8.076      0.000      -1.761      -1.073
pregnant       0.1419      0.032      4.397      0.000       0.079       0.205
insulin       -0.1267      0.109     -1.166      0.243      -0.340       0.086
bmi            0.6647      0.125      5.319      0.000       0.420       0.910
glucose        1.1530      0.130      8.840      0.000       0.897       1.409
bp            -0.2737      0.112     -2.450      0.014      -0.493      -0.055
pedigree       0.2044      0.110      1.860      0.063      -0.011       0.420
==============================================================================

新模型仍然显示胰岛素不显著，但根据医学经验，不应将其移除。出于同样的原因，我们也保留了 p 值略大于 0.05 的 pedigree 变量。变量 insulin 和 bp 的系数为负，因此这些变量的值越高，患糖尿病的概率越低。另一方面，怀孕次数、BMI、葡萄糖和 pedigree 的系数为正，因此这些变量的值越高，患糖尿病的概率越高。让我们使用 sklearn 的 LogisticRegression predict() 函数来找到标签 = 1 的可能性以及混淆矩阵。

from sklearn.linear_model import LogisticRegression
# 实例化默认模型
logreg = LogisticRegression(solver='lbfgs', random_state=1)  # lbfgs 求解器更快
# 在训练数据集上拟合并在测试数据集上预测
logreg.fit(X_train, y_train)
y_pred = logreg.predict(X_test)

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()

![](img/b901cac121f3ef121344c43ebcb162e0_115_0.png)

该矩阵的分类报告如下：

from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))

| | 精确率 | 召回率 | F1 分数 | 支持数 |
|---|---|---|---|---|
| 0 | 0.80 | 0.89 | 0.84 | 123 |
| 1 | 0.75 | 0.59 | 0.66 | 69 |
| 准确率 | | | 0.78 | 192 |
| 宏平均 | 0.77 | 0.74 | 0.75 | 192 |
| 加权平均 | 0.78 | 0.78 | 0.77 | 192 |

对于 0 和 1，精确率和召回率都相当不错。

# 创建 ROC 曲线
from sklearn.metrics import RocCurveDisplay
from sklearn.metrics import roc_curve
from sklearn import metrics
import matplotlib.pyplot as plt

y_score = logreg.decision_function(X_test)

fpr, tpr, _ = roc_curve(y_test, y_score,
                        pos_label=logreg.classes_[1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
                             tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)

[<matplotlib.lines.Line2D at 0x242cd42e710>]

![](img/b901cac121f3ef121344c43ebcb162e0_116_0.png)

在这种情况下，ROC曲线明显高于随机分类器，AUC为0.85，表明这是一个良好的预测模型。

示例结束。

### 2.6 K-近邻算法（KNN）

还有许多其他分类方法。其中最直观的方法之一是**K-近邻算法（KNN）**。给定一个正整数$K$和一个测试观测值$x_0$，KNN方法在训练数据中识别出与$x_0$最近的$K$个邻居。将这个最近邻集合记为$N_0$。然后，KNN将测试观测值$x_0$分类到$N_0$中占比最大的类别。将此应用于所有点，就得到了KNN的决策边界。

$K$的选择对KNN的准确性有显著影响。如果$K$太低（甚至$K = 1$），决策边界会过于灵活（低偏差但方差非常高）。KNN的训练错误率可能为0，但测试错误率会很高。如果$K$太高，它会产生一个接近线性的决策边界（低方差但高偏差）。随着分类方法灵活性的增加（$K$减小），训练误差持续下降，但测试误差先下降，然后在方法变得过于灵活并过拟合时再次上升（呈$U$形）——这就是偏差-方差权衡。交叉验证用于选择最优的灵活性水平（包含的最近邻数量）。

**示例**

让我们使用KNN重新考虑大学录取分类问题。

```python
from sklearn.neighbors import KNeighborsClassifier
from sklearn.model_selection import train_test_split
from sklearn.model_selection import cross_val_score
from sklearn.metrics import roc_curve
from sklearn.metrics import auc
import pandas as pd; import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm;
import statsmodels.formula.api as smf
```

加载数据文件并查看变量摘要。

```python
url="https://stats.idre.ucla.edu/stat/data/binary.csv"
mydata = pd.read_csv(url)
print('Data Frame dimensions: ',mydata.shape)
```

```python
print(mydata.head())
# mydata.describe()  # only numerical summary
```

Data Frame dimensions:  (400, 4)
    admit  gre  gpa  rank
0      0  380  3.61     3
1      1  660  3.67     3
2      1  800  4.00     1
3      1  640  3.19     4
4      0  520  2.93     4

识别特征列、数值变量，并将数据划分为训练集和测试集。所有数值预测变量都缩放为z分数。

```python
feature_vars = ['gre','gpa','rank']
list_numerical = ['gre','gpa'];

X = mydata[feature_vars] # Features
y = mydata.admit # Target variable

# Categorical variables into dummy variables:
X = pd.get_dummies(X,
                   columns = ['rank'],drop_first = True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.25, random_state=1)

# Scale all numerical X variables to z-scores
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = \
    scaler.transform(X_train[list_numerical])
X_test[list_numerical] = \
    scaler.transform(X_test[list_numerical])
```

通过运行一系列值的模型来选择最佳的K。

```python
# Find best K:
ErrorRate=[];  max_neigh = 30
for i in range(1,max_neigh):
    knn=KNeighborsClassifier(n_neighbors=i)
    knn.fit(X_train,y_train)
    ypredict=knn.predict(X_test)
    ErrorRate.append(np.mean(ypredict != y_test))
```

```python
plt.figure(figsize=(7,4))
plt.plot(range(1,max_neigh),ErrorRate,
         color="green",linestyle="dashed",marker="o")
plt.xlabel("K")
plt.ylabel("Error Rate")
plt.title("Error Rate vs K")
```

Text(0.5, 1.0, 'Error Rate vs K')

![](img/b901cac121f3ef121344c43ebcb162e0_119_0.png)

上图显示了错误率与最近邻数量的关系，表明$K = 13$个邻居时产生最小的错误率。或者，我们使用带有交叉验证的网格搜索（GridSearchCV）来选择最佳参数。

```python
k_values = list(range(1, 31))
parameter_grid = dict(n_neighbors=k_values)

# parameter range
from sklearn.model_selection import GridSearchCV
grid = GridSearchCV(knn, parameter_grid,
                    cv=10, scoring='accuracy',
                    return_train_score=False,verbose=1)

# model for grid search
grid_model=grid.fit(X_train, y_train)
```

```python
print(grid_model.best_params_)
accuracy = grid_model.best_score_ *100
print("Accuracy computed on train data with tuning is:")
print("{:.2f}%".format(accuracy) )
```

Fitting 10 folds for each of 30 candidates, totalling 300 fits
{'n_neighbors': 27}
Accuracy computed on train data with tuning is 69.67%

现在，在测试集上运行此模型并生成混淆矩阵。我尝试了两种方法——基于图表的13个邻居和基于GridSearchCV的27个邻居，但13个邻居的表现稍好一些。

```python
K_optimal = 13
knn = KNeighborsClassifier(n_neighbors = K_optimal)
knn.fit(X_train,y_train)

from sklearn.metrics import \
        ConfusionMatrixDisplay, confusion_matrix
y_pred = knn.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

![](img/b901cac121f3ef121344c43ebcb162e0_120_0.png)

## K-近邻算法（KNN）

更多细节由下面的分类报告给出。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.74 | 0.94 | 0.83 | 66 |
| 1 | 0.75 | 0.35 | 0.48 | 34 |
| accuracy | | | 0.74 | 100 |
| macro avg | 0.74 | 0.65 | 0.65 | 100 |
| weighted avg | 0.74 | 0.74 | 0.71 | 100 |

最后，我们生成ROC曲线。

```python
from sklearn.metrics import \
        RocCurveDisplay, roc_curve
y_score = knn.predict_proba(X_test)[:,1]
fpr, tpr, _ = roc_curve(y_test, y_score,
                        pos_label=knn.classes_[1])
roc_auc = auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
                             tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[<matplotlib.lines.Line2D at 0x242cd683290>]

![](img/b901cac121f3ef121344c43ebcb162e0_121_0.png)

ROC曲线的质量和ROC曲线下的面积（AUC）与逻辑回归的结果非常相似。

示例结束。

## 示例

让我们也回到皮马印第安人糖尿病数据集，再次使用KNN算法预测标签。

```python
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import mean_squared_error
from sklearn.model_selection import train_test_split
from sklearn.model_selection import cross_val_score
from sklearn.metrics import roc_curve
from sklearn.metrics import auc
import pandas as pd; import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm;
import statsmodels.formula.api as smf
```

加载文件并总结变量。

```python
url="https://raw.githubusercontent.com/leonkag/Statistics0/~/main/pima.csv"
mydata = pd.read_csv(url)
print('Data Frame dimensions: ',mydata.shape)
print(mydata.head())
```

识别特征变量、数值变量，并将数据划分为训练集和测试集。所有数值预测变量都缩放为z分数。

```python
feature_vars = ['pregnant','glucose','bp','skin',
                'insulin','bmi','pedigree','age']
# numerical columns for input matrix X
list_numerical = ['glucose','bp','skin','insulin',
                  'bmi','pedigree','age'];

X = mydata[feature_vars] # Features
y = mydata.label # Target variable


# Categorical variables into dummy variables.
# X = pd.get_dummies(X, columns = [],drop_first = True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
```

## K-近邻算法（KNN）

```python
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.25, random_state=1)

# Scale numerical variables to z-scores
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = scaler.transform(X_train[list_numerical])
X_test[list_numerical] = scaler.transform(X_test[list_numerical])
```

通过运行一系列值的模型来选择最佳的K。

```python
ErrorRate=[];  max_neigh = 30
for i in range(1,max_neigh):
    knn=KNeighborsClassifier(n_neighbors=i)
    knn.fit(X_train,y_train)
    ypredict=knn.predict(X_test)
    ErrorRate.append(np.mean(ypredict != y_test))

plt.figure(figsize=(10,6))
plt.plot(range(1,max_neigh),ErrorRate,
    color="green",linestyle="dashed",marker="o")
plt.xlabel("K")
plt.ylabel("Error Rate")
plt.title("Error Rate vs K")
```

Text(0.5, 1.0, 'Error Rate vs K')

![](img/b901cac121f3ef121344c43ebcb162e0_123_0.png)

上图的错误率与最近邻数量关系图再次表明，$K = 13$ 个邻居能产生最小的错误率。或者，我们也可以采用带交叉验证的网格搜索（GridSearchCV）来选择最佳参数。

```python
k_values = list(range(1, 31))
parameter_grid = dict(n_neighbors=k_values)

# parameter range
from sklearn.model_selection import GridSearchCV
grid = GridSearchCV(knn, parameter_grid, cv=10,
                   scoring='accuracy',
                   return_train_score=False, verbose=1)

# model fit for grid search
grid_model = grid.fit(X_train, y_train)

print(grid_model.best_params_)
accuracy = grid_model.best_score_ * 100
print("Accuracy for train data with tuning:")
print("accuracy = {:.2f}%".format(accuracy))
```

Fitting 10 folds for each of 30 candidates, totalling 300 fits
{'n_neighbors': 13}
Accuracy for train data with tuning: accuracy = 72.04%

这次，两种方法都得出了相同的最优最近邻数量 $k = 13$。让我们在测试集上运行此模型并生成混淆矩阵。

```python
K_optimal = 13  # best # neighbors - min on the graph above
knn = KNeighborsClassifier(n_neighbors=K_optimal)
knn.fit(X_train, y_train)
print("Test set score: {:.2f}".format(knn.score(X_test, y_test)))

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = knn.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

Test set score: 0.80

## K-近邻算法 (KNN)

![](img/b901cac121f3ef121344c43ebcb162e0_125_0.png)

同样，下面的分类报告提供了更多细节。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.80 | 0.90 | 0.85 | 123 |
| 1 | 0.78 | 0.61 | 0.68 | 69 |
| accuracy | | | 0.80 | 192 |
| macro avg | 0.79 | 0.76 | 0.77 | 192 |
| weighted avg | 0.79 | 0.80 | 0.79 | 192 |

最后，我们生成一条ROC曲线。

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
y_score = knn.predict_proba(X_test)[:, 1]
fpr, tpr, _ = roc_curve(y_test, y_score,
                        pos_label=knn.classes_[1])
roc_auc = auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr, tpr=tpr,
                             roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[<matplotlib.lines.Line2D at 0x242ce237a50>]

![](img/b901cac121f3ef121344c43ebcb162e0_126_0.png)

ROC曲线及其下方面积与逻辑回归方法得到的结果非常相似。KNN这种简单的最近邻思想能够表现得与看似更复杂的逻辑回归一样好，这确实相当了不起。

结束示例。

KNN也能非常有效地处理连续响应变量。

## 示例

使用KNN预测HELPrct物质滥用文件中的cesd抑郁评分。

```python
from sklearn.neighbors import KNeighborsRegressor
from sklearn.model_selection import train_test_split
from sklearn.model_selection import cross_val_score
from sklearn.metrics import roc_curve
from sklearn.metrics import auc
import pandas as pd; import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm;
import statsmodels.formula.api as smf
```

上传数据文件并选择变量。

```python
url = "https://raw.githubusercontent.com/leonkag/Statistics0/~main/HELPrct.csv"
mydata = pd.read_csv(url)
print('Data Frame dimensions: ', mydata.shape)

mydata = mydata[['cesd', 'age', 'mcs', 'pcs', 'pss_fr',
                 'homeless', 'substance', 'sex']];
print('Data Frame dimensions: ', mydata.shape)
list_numerical = ['cesd', 'age', 'mcs', 'pcs', 'pss_fr'];
```

Data Frame dimensions: (453, 31)
Data Frame dimensions: (453, 8)

识别特征列和数值变量，并将数据划分为训练集和测试集。所有数值预测变量都缩放为z分数。在这种情况下，响应变量是数值型的，因此也进行了缩放。

```python
feature_vars = ['age', 'mcs', 'pcs', 'pss_fr', 'homeless',
                'substance', 'sex']
# numerical columns
list_numerical = ['age', 'mcs', 'pcs', 'pss_fr'];

X = mydata[feature_vars]  # Features
y = mydata.cesd  # Target variable

# Categorical variables into dummy variables:
X = pd.get_dummies(X, columns=
    ['homeless', 'substance', 'sex'], drop_first=True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.25, random_state=1)

# Scale all numerical X variables to z-scores
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = \
    scaler.transform(X_train[list_numerical])
X_test[list_numerical] = \
    scaler.transform(X_test[list_numerical])

y_train_mean = np.mean(y_train);
y_train_std = np.std(y_train, ddof=1)
y_train = (y_train - y_train_mean) / y_train_std
y_test = (y_test - y_train_mean) / y_train_std
```

通过运行一系列值的模型来选择最佳K值。注意，在这种情况下，需要使用KNeighborsRegressor而不是KNeighborsClassifier。

```python
ErrorRate = []; max_neigh = 30
for i in range(1, max_neigh):
    knn = KNeighborsRegressor(n_neighbors=i)
    knn.fit(X_train, y_train)
    ypredict = knn.predict(X_test)
    ErrorRate.append(mean_squared_error(y_test, ypredict))

plt.figure(figsize=(10, 6))
plt.plot(range(1, max_neigh), ErrorRate, color="green",
         linestyle="dashed", marker="o")
plt.xlabel("K")
plt.ylabel("Error Rate")
plt.title("Error Rate vs K")
```

Text(0.5, 1.0, 'Error Rate vs K')

![](img/b901cac121f3ef121344c43ebcb162e0_128_0.png)

```python
K_optimal = 12  # minimal Error rate in graph above
knn = KNeighborsRegressor(n_neighbors=K_optimal)
knn.fit(X_train, y_train)

y_scores = knn.predict(X_test)
rmse = np.sqrt(np.mean((y_scores - y_test) ** 2))
print('rmse = ', rmse)
```

## K-近邻算法 (KNN)

rmse = 0.7322523731353348

或者，我们也可以采用带交叉验证的网格搜索（GridSearchCV）来选择最佳参数。

```python
k_values = list(range(1, 31))
param_grid = dict(n_neighbors=k_values)

knn = KNeighborsRegressor()

# defining parameter range
from sklearn.model_selection import GridSearchCV
grid = GridSearchCV(knn, param_grid, cv=10,
                   scoring='neg_mean_squared_error',
                   return_train_score=False, verbose=1)

# fitting the model for grid search
grid_search = grid.fit(X_train, y_train)

print(grid_search.best_params_)
nmse = grid_search.best_score_
print("Optimal neg_mean_squared_error = {:.2f}".format(-nmse))
```

Fitting 10 folds for each of 30 candidates, totalling 300 fits
{'n_neighbors': 23}
Optimal neg_mean_squared_error = 0.58

```python
K_optimal = 23  # minimal Error rate from cross-validation
knn = KNeighborsRegressor(n_neighbors=K_optimal)
knn.fit(X_train, y_train)

y_scores = knn.predict(X_test)
rmse = np.sqrt(np.mean((y_scores - y_test) ** 2))
print('rmse = ', rmse)
```

rmse = 0.7586081484929986

直接的knn比较表明 $k = 12$ 个邻居是最优的，而交叉验证发现 $k = 23$ 个邻居是最优的。使用12个邻居时的均方根误差略小，并且与我们使用更高级方法得到的结果相当。

结束示例。

### 2.7 支持向量分类器 (SVC)

支持向量机（SVM）是一种更先进的线性/非线性模型，用于分类和回归问题。它可以解决线性和非线性问题，并在许多实际应用中表现良好。这种方法有许多微妙的细节，Gareth等人的经典著作[7]中对此进行了详细的解释（重复了两次！）。我将只给出主要思想，并提供相关的Python代码示例。

简单来说，该算法创建一条直线或一个超平面：

$$\beta_0 + \beta_1 X_1 + \beta_2 X_2 + ... + \beta_p X_p = 0$$

它将数据分为两类，取决于点位于超平面的哪一侧：

$$f(X) = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + ... + \beta_p X_p > 0 \quad or \quad < 0$$

显然，大多数数据无法被一个超平面整齐地分开，因此该方法在超平面附近提供了一个间隔，允许一部分训练数据被错误分类，从而在测试数据上创建更稳健的预测。该方法正在寻找一个最大间隔超平面（MMH），以最佳方式将数据集划分为不同的类别。还有非线性核扩展，它们产生非线性边界。它们通过增加维度的数量，将不可分的问题转化为可分的问题。多项式核由下式给出：

$$K(x_i, x_j) = (1 + \sum_{k=1}^{p} x_{ik} x_{jk})^d$$

其中 $d$ 是多项式的次数。径向基函数（"rbf"）核根据数据点之间的距离来衡量它们的相似性，距离越近的点具有越高的相似性分数。

$$K(x_i, x_j) = e^{-\gamma \sum_{k=1}^{p} (x_{ik} - x_{jk})^2}$$

其中 $\gamma$ 决定了核函数的宽度。然后，

$$f(X) = \beta_0 + \sum_{S} \alpha_i K(x, x_i)$$

其中 $S$ 表示支持向量，它们是更靠近边界并影响其位置和方向的数据点。使用这些支持向量，我们最大化分类器的间隔。删除支持向量将改变边界的位置。这些是帮助我们构建SVM的点。远离超平面的非支持向量对SVM没有直接贡献。

## 支持向量分类器（SVC）

sklearn 包提供了 `SupportVectorClassifier()` 函数来拟合支持向量分类器。它有一个用于惩罚违反间隔的正则化**代价参数** $C$。对于较小的 $C$，间隔较宽，许多支持向量会位于间隔上或违反间隔。对于较大的 $C$，间隔较窄，位于间隔上或违反间隔的支持向量较少。

## 示例

让我们在一个简单的生成数据集上说明 SVM。首先加载所需的包。

```python
# import necessary packages
import numpy as np;  import pandas as pd
import matplotlib.pyplot as plt;
from matplotlib.pyplot import subplots, cm
import sklearn.model_selection as skm;
from sklearn.svm import SVC
from sklearn.metrics import RocCurveDisplay
roc_curve = RocCurveDisplay.from_estimator # shorthand
```

首先，通过 `make_blobs()` 函数创建两个独立的数据块来考虑线性决策边界。它是 scikit-learn 中 `sklearn.datasets` 模块的一部分。它用于生成用于聚类任务的各向同性高斯数据块，这对于测试算法特别有用。我们创建两个数据块，指定 `clusters = 2`，并使用 `cluster_std = [3,3]` 提供足够大的数据分散度，使得数据块混合，并且许多数据点位于间隔内。这样，数据无法被一条直线（二维中的超平面）清晰地分开。然后，数据被分割为训练集和测试集，并使用线性核的支持向量分类器（SVC）拟合训练集，这将产生线性决策边界。间隔内的支持向量用圆圈标记。

```python
from sklearn.datasets import make_blobs

# Create sample data
X, y = make_blobs(n_samples=200, centers=2,
                  random_state=6, cluster_std = [3,3])

# split the data into the train and test set
(X_train,X_test,y_train,y_test) = \
    skm.train_test_split(X,y,test_size=0.25,random_state=0)

# Train SVC model on the train dataset
svc = SVC(C = 1,kernel='linear')
svc.fit(X_train, y_train)
```

```python
def plot_decision_boundary(svc, X, y):
    # Create grid for plotting decision boundary
    xx, yy = np.meshgrid(np.linspace(X[:, 0].min() - 1,
                                    X[:, 0].max() + 1, 100),
                         np.linspace(X[:, 1].min() - 1,
                                    X[:, 1].max() + 1, 100))
    Z = svc.decision_function(np.c_[xx.ravel(),
        yy.ravel()]).reshape(xx.shape)

    # Plot decision boundary and margins
    plt.scatter(X[:, 0], X[:, 1], c=y, cmap='autumn')
    plt.contour(xx, yy, Z, levels=[-1, 0, 1],
                linestyles=['--', '-', '--'], colors='k')
    plt.scatter(svc.support_vectors_[:, 0],
                svc.support_vectors_[:, 1],
                facecolors='none', edgecolors='k',
                s=100, label="Support Vectors")
    plt.xlabel("Variable 1")
    plt.ylabel("Variable 2")
    plt.title("Decision Boundary of Support Vector\nClassification SVC")
    plt.legend()
    plt.show()

plot_decision_boundary(svc, X, y)
```

![](img/b901cac121f3ef121344c43ebcb162e0_132_0.png)

较小的代价参数 C 值会产生更宽的间隔，从而导致更多的支持向量。

```python
# Train SVC model
svc = SVC(C = 0.01,kernel='linear')
svc.fit(X_train, y_train)

plot_decision_boundary(svc, X, y)
```

![](img/b901cac121f3ef121344c43ebcb162e0_133_0.png)

对于线性核，线性决策边界的系数可以通过 `.coef_` 命令获得。在我们的例子中，它给出了斜率和 y 轴截距。

```python
svc.coef_
```

```
array([[-0.09187879, -0.34671634]])
```

让我们使用 `skm.KFold()` 函数通过 10 折交叉验证来调整这个支持向量机。

```python
import sklearn.model_selection as skm
KfoldCrossValidation = skm.KFold(10,random_state=0,shuffle=True)
grid_linear = skm.GridSearchCV(svc,
    {'C':[0.001,0.01,0.1,1,2,3,4,5,10,100]},refit=True,
    cv=KfoldCrossValidation,scoring='accuracy')
grid_linear.fit(X, y)
print("Best parameters: ", grid_linear.best_params_)
print("Best cross-validation score: {:.2f}".
      format(grid_linear.best_score_))
```

```
Best parameters:  {'C': 0.001}
Best cross-validation score: 0.83
```

交叉验证误差可以在 `grid.cv_results_` 中访问。

```python
grid_linear.cv_results_[('mean_test_score')]
```

```
array([0.835, 0.825, 0.825, 0.825, 0.83 , 0.83 , 0.83 , 0.83 , 0.83 , 0.83 ])
```

$C = 0.001$ 产生了最高的交叉验证准确率。然后，分类器 `grid.best_estimator_` 可用于预测测试观测值的类别标签。

```python
best_svm = grid_linear.best_estimator_
y_pred = best_svm.predict(X_test)

accuracy = np.mean(y_pred == y_test)
print('overall accuracy = ', accuracy)

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

```
overall accuracy =  0.84
              precision    recall  f1-score   support

           0       0.84      0.90      0.87        30
           1       0.83      0.75      0.79        20

    accuracy                           0.84        50
   macro avg       0.84      0.82      0.83        50
weighted avg       0.84      0.84      0.84        50
```

![](img/b901cac121f3ef121344c43ebcb162e0_135_0.png)

`np.mean()` 可用于计算上述预测的总体准确率：

```python
print('Accuracy on test set = ',np.mean(y_pred == y_test))
```

```
Accuracy on test set = 0.84
```

以下是这些数据的 ROC 曲线。它非常好，具有很高的 AUC。

```python
from sklearn.metrics import roc_curve
from sklearn.metrics import auc
ROC = RocCurveDisplay.from_estimator # shorthand

fig, ax = subplots(figsize=(6,6))
ROC(best_svm,X_test,y_test,name='Test',color='r',ax=ax);
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

```
[<matplotlib.lines.Line2D at 0x7df191a6b950>]
```

![](img/b901cac121f3ef121344c43ebcb162e0_136_0.png)

## 示例

在这个例子中，我们创建另一个具有圆形性质的人工数据集，对于它，**非线性**核：“poly”和“rbf”是必要的。对于多项式核（“poly”），必须指定多项式的次数 $d$。对于指数径向基核（“rbf”），必须给出指数衰减率 $\gamma$。

```python
# import necessary packages
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt; from sklearn import datasets;
from matplotlib.pyplot import subplots, cm
import sklearn.model_selection as skm;
from sklearn.svm import SVC
from sklearn.metrics import RocCurveDisplay
roc_curve = RocCurveDisplay.from_estimator # shorthand
```

```python
# Create synthetic non-linearly separable data
X, y = datasets.make_circles(n_samples=200, factor=0.3,
                            noise=0.23, random_state=0)
```

## 支持向量分类器（SVC）

```python
# split the data into the train and test set
(X_train,X_test,y_train,y_test) = \
    skm.train_test_split(X,y,test_size=0.22,random_state=0)

# Train SVM with RBF (exponential) kernel
svc = SVC(kernel='rbf', gamma=1, C=1)
svc.fit(X_train, y_train)

plot_decision_boundary(svc, X, y)
```

![](img/b901cac121f3ef121344c43ebcb162e0_137_0.png)

有许多误分类的训练点，但可以增加正则化参数 $C$ 来减少误分类。然而，这有过拟合的风险，因为如下所示，得到的边界更不规则。

```python
# Train SVM with RBF (exponential) kernel
svc = SVC(kernel='rbf', gamma=1, C=1000)
svc.fit(X_train, y_train)

plot_decision_boundary(svc, X, y)
```

## 支持向量分类 SVC 的决策边界

![](img/b901cac121f3ef121344c43ebcb162e0_138_0.png)

要找到最佳参数，执行交叉验证：

```python
SVCKfold = skm.KFold(10,random_state=0,shuffle=True)
gridrbf = skm.GridSearchCV(svc,
    {'C':[0.1,1,10,100,1000],'gamma':[0.1,0.25,0.5,1,2,3,4]},
    refit=True,cv=SVCKfold,scoring='accuracy');
gridrbf.fit(X_train, y_train)
print("Best parameters: ", gridrbf.best_params_)
print("Best cross-validation score: {:.2f}".format(gridrbf.best_score_))
```

```
Best parameters: {'C': 100, 'gamma': 0.1}
Best cross-validation score: 0.91
```

交叉验证误差可以在 `grid.cv_results_` 中访问。

```python
gridrbf.cv_results_[('mean_test_score')]
```

```
array([0.4683, 0.4683, 0.8483, 0.8854, 0.8970,
       0.9041, 0.8979, 0.6929, 0.8858, 0.8916,
       0.8720, 0.8658, 0.8920, 0.9045, 0.8983,
       0.9041, 0.8975, 0.885, 0.8916, 0.87875,
       0.885, 0.91, 0.89125, 0.885, 0.89125,
       0.8658, 0.8529, 0.8279, 0.8912, 0.885,
       0.885, 0.8658, 0.8341, 0.8533, 0.8541])
```

## 支持向量分类器 (SVC)

分类器 `grid.best_estimator_` 可用于预测测试观测值的类别标签。

得到的决策边界如下所示：

```python
# 使用上面的最佳估计器训练 SVM
svc = gridrbf.best_estimator_
svc.fit(X_train, y_train)

plot_decision_boundary(svc, X, y)
```

![](img/b901cac121f3ef121344c43ebcb162e0_139_0.png)

现在，使用这些最佳参数创建 SVM 模型，并测试其在测试集上的预测准确率。

```python
best_svm = gridrbf.best_estimator_
y_pred = best_svm.predict(X_test)

accuracy = np.mean(y_pred == y_test)
print('overall accuracy = ', accuracy)

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

overall accuracy = 0.9318181818181818

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.92 | 0.96 | 0.94 | 24 |
| 1 | 0.95 | 0.90 | 0.92 | 20 |
| accuracy | | | 0.93 | 44 |
| macro avg | 0.93 | 0.93 | 0.93 | 44 |
| weighted avg | 0.93 | 0.93 | 0.93 | 44 |

![](img/b901cac121f3ef121344c43ebcb162e0_140_0.png)

ROC 曲线如下所示。它表现极佳，几乎达到了完美的 AUC = 1。

```python
from sklearn.metrics import roc_curve
from sklearn.metrics import auc
ROC = RocCurveDisplay.from_estimator # 简写
fig, ax = subplots(figsize=(6,6))
ROC(best_svm,X_test,y_test,name='Test',color='r',ax=ax);
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[13]: [<matplotlib.lines.Line2D at 0x7894c762f590>]

![](img/b901cac121f3ef121344c43ebcb162e0_141_0.png)

让我们使用 *多项式* 核重新考虑上述计算。

```python
# 使用多项式核训练 SVM
svc = SVC(kernel='poly', degree=2, C=1)
svc.fit(X_train, y_train)

plot_decision_boundary(svc, X, y)
```

![](img/b901cac121f3ef121344c43ebcb162e0_142_0.png)

同样，可以增加正则化参数 $C$ 以减少误分类。

```python
svc = SVC(kernel='poly', degree=2, C=1000)
svc.fit(X_train, y_train)

plot_decision_boundary(svc, X, y)
```

![](img/b901cac121f3ef121344c43ebcb162e0_142_1.png)

## 支持向量分类器 (SVC)

同样，为了找到最佳参数，执行交叉验证：

```python
SVCKfold = skm.KFold(10,random_state=0,shuffle=True)
gridpoly = skm.GridSearchCV(svc,
    {'C':[0.01,0.1,1,10,100,1000],'degree':[1,2,3]},
    refit=True,cv=SVCKfold,scoring='accuracy');
gridpoly.fit(X_train, y_train)
print("Best parameters: ", gridpoly.best_params_)
print("Best cross-validation score: {:.2f}".
    format(gridpoly.best_score_))
```

Best parameters: {'C': 100, 'degree': 2}
Best cross-validation score: 0.90

交叉验证结果可在 `grid.cv_results_` 中找到。

```python
gridpoly.cv_results_[['mean_test_score']]
```

```
array([0.4683, 0.6492, 0.4683, 0.475, 0.8920,
       0.4808, 0.4558, 0.885, 0.5533, 0.4746,
       0.8846, 0.5596, 0.4746, 0.9046, 0.5596,
       0.4746, 0.9046, 0.5596])
```

同样，分类器 `grid.best_estimator_` 用于预测测试观测值的类别标签。
得到的决策边界如下所示：

```python
# 使用多项式核训练 SVM
svc = SVC(kernel='poly', degree=2, C=100)
svc.fit(X_train, y_train)

plot_decision_boundary(svc, X, y)
```

## 支持向量分类 (SVC) 的决策边界

![](img/b901cac121f3ef121344c43ebcb162e0_144_0.png)

现在，使用这些最佳参数创建 SVM 模型，并测试其在测试集上的预测准确率。

```python
best_svmPoly = gridpoly.best_estimator_
y_pred = best_svmPoly.predict(X_test)

accuracy = np.mean(y_pred == y_test)
print('overall accuracy = ', accuracy)

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

overall accuracy = 0.9545454545454546

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.92 | 1.00 | 0.96 | 24 |
| 1 | 1.00 | 0.90 | 0.95 | 20 |
| accuracy | | | 0.95 | 44 |
| macro avg | 0.96 | 0.95 | 0.95 | 44 |
| weighted avg | 0.96 | 0.95 | 0.95 | 44 |

![](img/b901cac121f3ef121344c43ebcb162e0_145_0.png)

ROC 曲线如下所示：

```python
from sklearn.metrics import roc_curve
from sklearn.metrics import auc
ROC = RocCurveDisplay.from_estimator # 简写
fig, ax = subplots(figsize=(6,6))
ROC(best_svmPoly,X_test,y_test,name='Test',color='r',ax=ax);
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[20]: [<matplotlib.lines.Line2D at 0x7894c7415650>]

![](img/b901cac121f3ef121344c43ebcb162e0_146_0.png)

最佳参数是具有高 C 值的二次多项式。ROC 曲线非常出色，与 RBF 指数核非常相似。

## 示例

让我们再次考虑基于申请人的 GRE、GPA 和本科院校排名的研究生院录取示例。排名记录为 1-4，其中 1 为最高。我们将使用支持向量分类器 (SVC) 来构建预测录取状态（0 否 / 1 是）的模型。

```python
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt;
from matplotlib.pyplot import subplots, cm
import sklearn.model_selection as skm
```

```python
from sklearn.svm import SVC
from sklearn.metrics import RocCurveDisplay
from sklearn.model_selection import train_test_split
from sklearn.metrics import confusion_matrix, accuracy_score
```

## 支持向量分类器 (SVC)

上传文件并查看摘要：

```python
url="https://stats.idre.ucla.edu/stat/data/binary.csv"
mydata = pd.read_csv(url,index_col=False)
print('Data Frame dimensions: ',mydata.shape)
print(mydata.head())
# mydata.describe()  # 仅数值列的摘要
```

Data Frame dimensions: (400, 4)

| admit | gre | gpa | rank |
|---|---|---|---|
| 0 | 380 | 3.61 | 3 |
| 1 | 660 | 3.67 | 3 |
| 1 | 800 | 4.00 | 1 |
| 1 | 640 | 3.19 | 4 |
| 0 | 520 | 2.93 | 4 |

识别特征列、数值变量，并将数据拆分为训练和测试子集。所有数值预测变量都缩放为 z 分数。

```python
# 自变量（特征）：
feature_cols = ['gre','gpa','rank']
# 输入矩阵 X 的数值列：
list_numerical = ['gre','gpa'];

X = mydata[feature_cols] # 特征
y = mydata.admit # 目标变量

# 分类变量转换为虚拟变量：
X = pd.get_dummies(X, columns = ['rank'],drop_first = True)

# 将 X 和 y 拆分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.25, random_state=16)

# 将所有数值 X 变量缩放为 z 分数
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = \
    scaler.transform(X_train[list_numerical])
X_test[list_numerical] = \
    scaler.transform(X_test[list_numerical])
```

让我们绘制 GPA 与 GRE 的二维图，并用颜色标记录取情况。

```python
fig, ax = subplots(figsize=(6,6))
ax.scatter(X.gre,X.gpa,c=y)
```

[5]: <matplotlib.collections.PathCollection at 0x7f46b7e13410>

![](img/b901cac121f3ef121344c43ebcb162e0_148_0.png)

上图显示了相当混杂的数据，很难分离。

让我们首先应用指数 RBF 核，并通过交叉验证选择最佳参数。

```python
svm_kernelrbf = SVC(kernel="rbf")

SVCKfold = skm.KFold(10,random_state=0,shuffle=True)
gridrbf = skm.GridSearchCV(svm_kernelrbf,
                           {'C': [0.01,0.1,1,10,100,1000,2000],
                            'gamma':[0.001,0.01,0.1,0.25,0.5,1,2,3,4]},
                           refit=True,cv=SVCKfold,scoring='accuracy');
gridrbf.fit(X_train, y_train)
print("Best parameters: ", gridrbf.best_params_)
print("Test set score: {:.2f}".
      format(gridrbf.score(X_test, y_test)))
print("Best cross-validation score: {:.2f}".
      format(gridrbf.best_score_))
```

Best parameters: {'C': 10, 'gamma': 0.5}
Test set score: 0.72
Best cross-validation score: 0.70

现在，使用这些最佳参数创建 SVM 模型，并测试其在测试集上的预测准确率。

```python
best_svmrbf = gridrbf.best_estimator_
y_pred = best_svmrbf.predict(X_test)

accuracy = np.mean(y_pred == y_test)
print('overall accuracy = ', accuracy)

from sklearn.metrics import \
    ConfusionMatrixDisplay, confusion_matrix
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

overall accuracy = 0.72

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.79 | 0.84 | 0.81 | 73 |
| 1 | 0.48 | 0.41 | 0.44 | 27 |
| accuracy | | | 0.72 | 100 |
| macro avg | 0.64 | 0.62 | 0.63 | 100 |
| weighted avg | 0.71 | 0.72 | 0.71 | 100 |

## 支持向量分类器 (SVC)

在之前的二维人工示例中，我们绘制了原始数据以及带有支持向量的SVC分离边界。在像这样的现实示例中，数据不再是二维的，而是多维的。此外，我们需要分别对测试数据和训练数据进行缩放。因此，下面这张仅基于训练数据的`gre`和`gpa`分数的图片，只是为了展示决策边界的概念，但它仍然是一个有用的说明。这是一个难以分离的困难案例，但该方法正在尽力而为。

```python
# 使用RBF（指数）核训练SVM
svc = SVC(kernel='rbf', gamma = 0.5, C=10)
svc.fit(X_train.iloc[:, :2], y_train)

# 创建用于绘制决策边界的网格
xx, yy = np.meshgrid(np.linspace(X_train.gre.min() - 1,
                                X_train.gre.max() + 1, 100),
                     np.linspace(X_train.gpa.min() - 1,
                                X_train.gpa.max() + 1, 100))
Z = svc.decision_function(np.c_[xx.ravel(), yy.ravel()]).reshape(xx.shape)

# 绘制决策边界和间隔
plt.scatter(X_train.gre, X_train.gpa, c=y_train, cmap='autumn')
plt.contour(xx, yy, Z, levels=[-1, 0, 1],
           linestyles=['--', '-', '--'], colors='k')
plt.scatter(svc.support_vectors_[:, 0],
           svc.support_vectors_[:, 1],
           facecolors='none', edgecolors='k',
           s=100, label="Support Vectors")
plt.xlabel("Variable 1");  plt.ylabel("Variable 2")
plt.title("Decision Boundary of Support Vector Classification SVC")
plt.legend();  plt.show()
```

接下来，让我们为这个问题构建一条ROC曲线。

```python
from sklearn.metrics import roc_curve
from sklearn.metrics import auc
ROC = RocCurveDisplay.from_estimator # 简写

fig, ax = subplots(figsize=(6,6))
ROC(best_svmrbf,X_test,y_test,name='Test',color='r',ax=ax);
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

结果与逻辑回归相似。我也尝试过应用线性和多项式核，但在这个问题上结果要差得多。

示例结束。

## 示例

让我们再次考虑经典的皮马印第安部落糖尿病数据文件。该文件包含许多女性的健康测量指标以及一个指示标签变量（0/1），表示她们是否患有糖尿病。我们将使用SVC来构建一个预测该变量的模型。

```python
import numpy as np; import pandas as pd;
import matplotlib.pyplot as plt;
from matplotlib.pyplot import subplots, cm
import sklearn.model_selection as skm
from sklearn.svm import SVC
from sklearn.metrics import RocCurveDisplay
from sklearn.model_selection import train_test_split
from sklearn.metrics import confusion_matrix, accuracy_score
```

上传数据并查看摘要：

```python
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/pima.csv"
mydata = pd.read_csv(url)
print('Data Dimensions: ',mydata.shape)
```

识别特征列、数值变量，并将数据拆分为训练集和测试集。所有数值预测变量都缩放为z分数。

```python
feature_cols = ['pregnant','glucose','bp','skin',
                     'insulin','bmi','pedigree','age']
# 输入矩阵X的数值列：
list_numerical = ['glucose','bp','skin','insulin',
                  'bmi','pedigree','age'];

X = mydata[feature_cols] # 特征
y = mydata.label # 目标变量

# 将分类变量转换为虚拟变量。
# X = pd.get_dummies(X, columns = [],drop_first = True)

# 将X和y拆分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=16)

# 将所有数值X变量缩放为z分数
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = scaler.transform(X_train[list_numerical])
X_test[list_numerical] = scaler.transform(X_test[list_numerical])
```

让我们将指数RBF核支持向量分类器应用于这个问题，并通过交叉验证选择最佳参数：

```python
svm_kernelrbf = SVC(kernel="rbf")

SVCKfold = skm.KFold(5,random_state=0,shuffle=True)
gridrbf = skm.GridSearchCV(svm_kernelrbf,
            {'C':[0.1,1,10,100,1000,2000,3000],
             'gamma':[0.0001,0.001,0.01,0.1,0.25,0.5,1]},
            refit=True,cv=SVCKfold,scoring='accuracy');
gridrbf.fit(X_train, y_train)
gridrbf.best_params_
```

`{'C': 100, 'gamma': 0.001}`

现在，使用这些最佳参数创建SVM模型，并测试其在测试集上的预测准确性。

```python
best_svmrbf = gridrbf.best_estimator_
y_pred = best_svmrbf.predict(X_test)

accuracy = np.mean(y_pred == y_test)
print('overall accuracy = ', accuracy)

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

overall accuracy = 0.8125

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.82 | 0.91 | 0.86 | 125 |
| 1 | 0.79 | 0.63 | 0.70 | 67 |
| accuracy | | | 0.81 | 192 |
| macro avg | 0.81 | 0.77 | 0.78 | 192 |
| weighted avg | 0.81 | 0.81 | 0.81 | 192 |

```python
from sklearn.metrics import roc_curve
from sklearn.metrics import auc
ROC = RocCurveDisplay.from_estimator

fig, ax = subplots(figsize=(6,6))
ROC(best_svmrbf,X_test,y_test,name='Test',color='r',ax=ax);
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

结果略优于逻辑回归。
让我们也对这个问题应用多项式核支持向量分类器，并通过交叉验证选择最佳参数：

```python
svm_kernelpoly = SVC(kernel="poly")

SVCKfold = skm.KFold(5,random_state=0,shuffle=True)
gridpoly = skm.GridSearchCV(svm_kernelpoly,
            {'C':[0.01,0.1,1,10,100,1000],
             'degree':[1,2,3,4]},
            refit=True,cv=SVCKfold,scoring='accuracy');
gridpoly.fit(X_train, y_train)
gridpoly.best_params_
```

`{'C': 100, 'degree': 1}`

它建议使用`degree = 1`和相当高的`C`。使用这些最佳参数创建SVM模型，并测试其在测试集上的预测准确性。

```python
best_svmpoly = gridpoly.best_estimator_
y_pred = best_svmpoly.predict(X_test)

accuracy = np.mean(y_pred == y_test)
print('overall accuracy = ', accuracy)

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

overall accuracy = 0.8229166666666666

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.82 | 0.93 | 0.87 | 125 |
| 1 | 0.82 | 0.63 | 0.71 | 67 |
| accuracy | | | 0.82 | 192 |
| macro avg | 0.82 | 0.78 | 0.79 | 192 |
| weighted avg | 0.82 | 0.82 | 0.82 | 192 |

```python
from sklearn.metrics import roc_curve
from sklearn.metrics import auc
ROC = RocCurveDisplay.from_estimator

fig, ax = subplots(figsize=(6,6))
ROC(best_svmpoly,X_test,y_test,name='Test',color='r',ax=ax);
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

这个多项式SVC的表现与更复杂的指数RBF核一样好。
示例结束。

## 示例

支持向量机算法不仅限于分类问题。它也可以用于回归。让我们从一个简单的正弦波开始

## 非线性模型

我们迄今为止研究的线性模型相对容易实现，并且在解释和推断方面具有优势。然而，有些数据本质上是非线性的，需要进行适当的处理。我们将探讨多项式回归、曲线拟合、样条函数和广义加性模型。

### 3.1 多项式模型

我们在上一章关于多元回归的内容中已经探讨了多项式回归，利用了这样一个事实：尽管 $x$ 的幂次是非线性的，但模型对于系数 $b_0, b_1...$ *仍然是线性的*。例如，一个三次多项式关系表示为

$$\hat{y} = b_0 + b_1 \cdot x + b_2 \cdot x^2 + b_3 \cdot x^3$$

在阶数为1时，它只是一条直线。在阶数为2时，二次函数（抛物线）允许一个弯曲。在阶数为3时，该模型可以处理关系中的两个弯曲，以此类推。对于更高阶的多项式，曲线通常会变得过度波动且不切实际（过拟合），尤其是在数据范围的边界处。在本章中，我们将使用广义最小二乘（GLS）框架重新审视多项式。

让我们考虑一个培养皿中细菌菌落在*不同条件下（非指数增长或逻辑斯蒂模型）*的种群增长。下图所示的散点图表明关系中存在明显的曲线，因此直线模型并不合适。我们将应用次数递增的多项式并比较所得模型。首先，我们加载包、设置数据，并使用 `sns.regplot()` 添加多项式图。

```python
import numpy as np; import pandas as pd
import matplotlib.pyplot as plt;
import seaborn as sns;
from sklearn.preprocessing import PolynomialFeatures
import statsmodels.api as sm
import statsmodels.formula.api as smf
```

# 支持向量回归（SVR）

## 使用RBF核的示例

使用最有效的RBF核进行拟合的示例。

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.svm import SVR
from sklearn.model_selection import GridSearchCV, train_test_split

# Create some synthetic sine wave non-linear data
np.random.seed(42)
X = np.sort(5 * np.random.rand(100, 1), axis=0)
y = np.sin(X).ravel() + 0.1 * np.random.randn(100)

# Split into training and test sets
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.2, random_state=1)

# Define SVR model
svr = SVR(kernel='rbf')

# Define a grid of C and gamma values to try
param_grid = {
    'C': [0.1, 1, 10, 100],
    'gamma': [0.01, 0.1, 1, 10]
}

# Perform grid search with cross-validation
grid_search = GridSearchCV(svr, param_grid, cv=5,
                           scoring='neg_mean_squared_error')
grid_search.fit(X_train, y_train)

# Best parameters
print("Best parameters found:", grid_search.best_params_)

# Train SVR with best parameters
best_svr = grid_search.best_estimator_

# Predict on test set
y_pred = best_svr.predict(X_test)

# Plot training and testing points
plt.figure(figsize=(10, 6))
plt.scatter(X_train, y_train, color='blue', label='Training data')
plt.scatter(X_test, y_test, color='red', label='Test data')

# Plot the fitted curve
X_plot = np.linspace(0, 5, 100).reshape(-1, 1)
y_plot = best_svr.predict(X_plot)
plt.plot(X_plot, y_plot, color='black', label='SVR fit')

# Highlight the support vectors
support_indices = best_svr.support_
plt.scatter(X_train[support_indices],
            y_train[support_indices],
            facecolors='none', edgecolors='green', s=200,
            label='Support Vectors', linewidths=2)

plt.legend(); plt.xlabel('X'); plt.ylabel('y')
plt.title('Support Vector Regression'); plt.show()
```

Best parameters found: {'C': 10, 'gamma': 0.1}

![](img/b901cac121f3ef121344c43ebcb162e0_159_0.png)

接下来，我们将多项式核应用于上述正弦波问题，但结果明显较差，如下所示。对于这个本质上非线性的问题，尝试线性核没有意义，它并不合适。

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.svm import SVR
from sklearn.model_selection import GridSearchCV, train_test_split

# Create some synthetic sine wave non-linear data
np.random.seed(42)
X = np.sort(5 * np.random.rand(100, 1), axis=0)
y = np.sin(X).ravel() + 0.1 * np.random.randn(100)

# Split into training and test sets
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.2, random_state=1)

# Define SVR model
svr = SVR(kernel='poly')

# Define a grid of C and gamma values to try
param_grid = {
    'C': [0.1, 1, 10, 100],
    'degree': [1, 2, 3, 4]
}

# Perform grid search with cross-validation
grid_search = GridSearchCV(svr, param_grid, cv=5,
                           scoring='neg_mean_squared_error')
grid_search.fit(X_train, y_train)

# Best parameters
print("Best parameters found:", grid_search.best_params_)

# Train SVR with best parameters
best_svr = grid_search.best_estimator_

# Predict on test set
y_pred = best_svr.predict(X_test)

# Plot training and testing points
plt.figure(figsize=(10, 6))
plt.scatter(X_train, y_train, color='blue', label='Training data')
plt.scatter(X_test, y_test, color='red', label='Test data')

# Plot the fitted curve
X_plot = np.linspace(0, 5, 100).reshape(-1, 1)
y_plot = best_svr.predict(X_plot)
plt.plot(X_plot, y_plot, color='black', label='SVR fit')

# Highlight the support vectors
support_indices = best_svr.support_
plt.scatter(X_train[support_indices],
           y_train[support_indices],
           facecolors='none', edgecolors='green', s=200,
           label='Support Vectors', linewidths=2)

plt.legend(); plt.xlabel('X'); plt.ylabel('y')
plt.title('Support Vector Regression'); plt.show()
```

Best parameters found: {'C': 0.1, 'degree': 3}

![](img/b901cac121f3ef121344c43ebcb162e0_161_0.png)

## 示例

让我们将SVR应用于预测之前反复使用的HELPrrct物质滥用者文件中的cesd抑郁评分。

```python
# import the necessary packages
from sklearn.svm import SVR;
from sklearn.model_selection import GridSearchCV
import sklearn.model_selection as skm
from sklearn.model_selection import train_test_split
from sklearn.model_selection import cross_val_score
import pandas as pd; import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm;
import statsmodels.formula.api as smf
```

上传数据文件并选择变量。

```python
# load dataset
url="https://raw.githubusercontent.com/leonkag/Statistics0-/main/HELPrct.csv"
mydata = pd.read_csv(url)   # save as mydata file
print('Data Frame dimensions: ',mydata.shape)

mydata = mydata[['cesd','age','mcs','pcs','pss_fr',
                  'homeless','substance','sex']];
print('Data Frame dimensions: ',mydata.shape)
list_numerical = ['cesd','age','mcs','pcs','pss_fr'];
```

Data Frame dimensions:  (453, 31)
Data Frame dimensions:  (453, 8)

识别特征列、数值变量，并将数据划分为训练和测试子集。所有数值预测变量都缩放为z分数。在这种情况下，响应变量也是数值型的，因此也进行了缩放。

```python
# Independen feature variables:
feature_cols = ['age','mcs','pcs','pss_fr','homeless',
                'substance','sex']
# numerical columns for input matrix X later!
list_numerical = ['age','mcs','pcs','pss_fr'];


X = mydata[feature_cols] # Features
y = mydata.cesd # Target variable

# Categorical variables into dummy variables:
X = pd.get_dummies(X, columns =
    ['homeless','substance','sex'],drop_first = True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.25, random_state=1)

# Scale all numerical X variables to z-scores
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = \
    scaler.transform(X_train[list_numerical])
X_test[list_numerical] =  \
    scaler.transform(X_test[list_numerical])
```

# 支持向量分类器（SVC）

```python
y_train_mean = np.mean(y_train);
y_train_std = np.std(y_train,ddof=1)
y_train = (y_train - y_train_mean)/y_train_std
y_test  = (y_test  - y_train_mean)/y_train_std
```

通过交叉验证选择RBF核的最佳参数，并使用这些参数预测测试集中的新数据。最后计算测试集上的均方根误差。结果比之前使用KNN和其他技术获得的结果稍好一些。

```python
# Define a grid of C and gamma values to try
param_grid = { 'C': [0.1, 1, 10, 100],
    'gamma': [0.01, 0.1, 1, 10]  }

# Perform grid search with cross-validation
grid_search = GridSearchCV(svr, param_grid, cv=10,
                scoring='neg_mean_squared_error')
grid_search.fit(X_train, y_train)

# Best parameters
print("Best parameters found:", grid_search.best_params_)

# Train SVR with best parameters
best_svr = grid_search.best_estimator_

# Predict on test set
y_pred = best_svr.predict(X_test)

rmse = np.sqrt(np.mean((y_pred-y_test)**2))
print('rmse = ', rmse)
```

Best parameters found: {'C': 1, 'gamma': 0.01}
rmse =  0.676341989801846
RMSE比之前的方法稍好一些。

from patsy import dmatrix

mydata = pd.DataFrame({'x':np.linspace(0,10,21),
    'y':np.array([0.82, 1.81, 2.09, 2.75, 2.96, 2.18, 2.7,
    1.89, 2.20, 2.16, 1.76, 1.42, 1.6, 1.87, 2.29, 2.93,
    3.86, 5.14, 6.43, 8.58, 11.3])})
print(mydata.head())
sns.regplot(data=mydata,x='x',y='y', label='Linear', color='black')
sns.regplot(data=mydata,x='x',y='y', label='Degree 2', order=2, scatter=False, color='blue')
sns.regplot(data=mydata,x='x',y='y', label='Degree 3', order=3, scatter=False, color='red')

x       y
0  0.0   0.82
1  0.5   1.81
2  1.0   2.09
3  1.5   2.75
4  2.0   2.96

[2]: <Axes: xlabel='x', ylabel='y'>

![](img/b901cac121f3ef121344c43ebcb162e0_165_0.png)

上图显示，三次多项式是最佳拟合。

在下面的代码中，我们使用一种更通用的方法，利用sklearn的PolynomialFeatures来创建多项式，并为每个多项式拟合一个广义线性模型。请注意，`reshape(-1, 1)`会生成一个单列多行的数组（一个列向量）。

```
# Create polynomials.
x = mydata.x; y = mydata.y;
X1 = PolynomialFeatures(1).fit_transform(x.values.reshape(-1,1))
X2 = PolynomialFeatures(2).fit_transform(x.values.reshape(-1,1))
X3 = PolynomialFeatures(3).fit_transform(x.values.reshape(-1,1))
X4 = PolynomialFeatures(4).fit_transform(x.values.reshape(-1,1))
# print X2 to understand the structure
print('X2 = \n', X2)

# use .GLS - generalized least squares mode
fit_1 = sm.GLS(y, X1).fit()
fit_2 = sm.GLS(y, X2).fit()
fit_3 = sm.GLS(y, X3).fit()
fit_4 = sm.GLS(y, X4).fit()

sm.stats.anova_lm(fit_1, fit_2, fit_3, fit_4, typ=1)
```

```
X2 =
 [[ 1.    0.    0.  ]
 [ 1.    0.5   0.25]
 [ 1.    1.    1.  ]
 [ 1.    1.5   2.25]
 [ 1.    2.    4.  ]
 [ 1.    2.5   6.25]
 [ 1.    3.    9.  ]
 [ 1.    3.5  12.25]
 [ 1.    4.   16.  ]
 [ 1.    4.5  20.25]
 [ 1.    5.   25.  ]
 [ 1.    5.5  30.25]
 [ 1.    6.   36.  ]
 [ 1.    6.5  42.25]
 [ 1.    7.   49.  ]
 [ 1.    7.5  56.25]
 [ 1.    8.   64.  ]
 [ 1.     8.5   72.25]
 [ 1.     9.    81.  ]
 [ 1.     9.5   90.25]
 [ 1.    10.   100.  ]]
```

## 多项式模型

```
[3]:
   df_resid      ssr  df_diff      ss_diff          F    Pr(>F)
0      19.0  69.318583      0.0          NaN       NaN       NaN
1      18.0  27.310978      1.0    42.007606  791.376846  2.493226e-16
2      17.0   0.851903      1.0    26.459075  498.459714  4.920385e-14
3      16.0   0.849307      1.0     0.002596    0.048905  8.277766e-01
```

上面的`anova()`比较表明，最高到3阶的多项式都是显著的，其p值非常低（计数从0开始，所以第一行是线性模型，第二行是二次模型，以此类推），但4阶多项式则不显著，因此我们将使用3阶多项式。

```
[ ]:
# Fit degree 3 polynomial
fitpolyn = sm.GLS(y, X3).fit()
print(fitpolyn.summary())
```

```
GLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared:                     0.994
Model:                            GLS   Adj. R-squared:                0.993
Method:                 Least Squares   F-statistic:                   883.8
Date:                Mon, 12 Aug 2024   Prob (F-statistic):         7.41e-19
Time:                        15:38:47   Log-Likelihood:                3.8527
No. Observations:                  21   AIC:                           0.2945
Df Residuals:                      17   BIC:                           4.473
Df Model:                           3                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          0.8931      0.165      5.409      0.000       0.545       1.241
x1             1.9000      0.147     12.963      0.000       1.591       2.209
x2            -0.6089      0.035    -17.622      0.000      -0.682      -0.536
x3             0.0521      0.002     22.978      0.000       0.047       0.057
==============================================================================
Omnibus:                        3.476   Durbin-Watson:                   2.654
Prob(Omnibus):                  0.176   Jarque-Bera (JB):                2.246
Skew:                          -0.800   Prob(JB):                        0.325
Kurtosis:                       3.095   Cond. No.                     1.76e+03
==============================================================================
```

接下来，我们创建一个包含从最小值到最大值所有x值的测试数据数组。将其转换为多项式并运行预测。

```
[5]:
x_grid = np.arange(x.min(), x.max()).reshape(-1,1)
X_test = PolynomialFeatures(3).fit_transform(x_grid)
pred = fitpolyn.predict(X_test)
```

```
predictframe = pd.DataFrame({'x':X_test[:,1], 'prediction':pred});
print('predictframe:\n',predictframe)
sns.regplot(data=mydata,x='x',y='y', label='Polynomial', order=3, scatter=True, color='blue')
```

predictframe:
      x  prediction
0  0.0    0.893106
1  1.0    2.236329
2  2.0    2.674477
3  3.0    2.520367
4  4.0    2.086813
5  5.0    1.686633
6  6.0    1.632642
7  7.0    2.237656
8  8.0    3.814491
9  9.0    6.675964

[5]: <Axes: xlabel='x', ylabel='y'>

![](img/b901cac121f3ef121344c43ebcb162e0_168_0.png)

另一种选择多项式最优阶数的方法是使用交叉验证，类似于前一章中使用的方法。下面是一个示例。

```
[26]: import numpy as np; import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import cross_val_score
from sklearn.preprocessing import PolynomialFeatures

# Generate cubic data with noise
np.random.seed(1)
X = np.linspace(0,10,21)
y = np.array([0.82, 1.81, 2.09, 2.75, 2.96, 2.18, 2.7, 1.89,
              2.20, 2.16, 1.76, 1.42, 1.6, 1.87, 2.29, 2.93, 
              3.86, 5.14, 6.43, 8.58, 11.3])
X = X.reshape(-1, 1)

# Try polynomial degrees from 1 to 10
degrees = range(1, 7)
mean_errors = []; models = []

for d in degrees:
    poly = PolynomialFeatures(degree=d)
    X_poly = poly.fit_transform(X)
    
    model = LinearRegression()
    scores = cross_val_score(model, X_poly, y, cv=10, scoring='neg_mean_squared_error')
    mean_errors.append(-scores.mean())
    models.append((poly, model))

# Find best degree
best_degree = degrees[np.argmin(mean_errors)]
best_poly, best_model = models[np.argmin(mean_errors)]

# Refit best model on full data
X_poly_best = best_poly.fit_transform(X)
best_model.fit(X_poly_best, y)

# Predict for smooth curve
X_fit = np.linspace(X.min(), X.max(), 200).reshape(-1, 1)
X_fit_poly = best_poly.transform(X_fit)
y_fit = best_model.predict(X_fit_poly)

print(f"Best polynomial degree by cross-validation: {best_degree}")

# Plot: cross-validation error vs degree
plt.figure(figsize=(6, 3))
plt.plot(degrees, mean_errors, marker='o', color='green')
plt.axvline(x=best_degree, color='blue', linestyle='--', label=f'Best Degree = {best_degree}')
plt.xlabel('Polynomial Degree')
plt.ylabel('Cross-Validation MSE')
plt.title('Cross-Validation Error by Polynomial Degree')
plt.xticks(degrees)
plt.legend()
plt.grid(True)
plt.show()

# Plot: data and best-fit polynomial
plt.figure(figsize=(6, 3))
plt.scatter(X, y, color='red', label='Data Points')
plt.plot(X_fit, y_fit, color='blue', label=f'Best Fit (degree={best_degree})')
plt.xlabel('X')
plt.ylabel('y')
plt.title('Polynomial Regression with Cross-Validated Degree')
plt.legend()
plt.grid(True)
plt.show()
```

通过交叉验证得到的最佳多项式阶数：3

![](img/b901cac121f3ef121344c43ebcb162e0_170_0.png)

![](img/b901cac121f3ef121344c43ebcb162e0_171_0.png)

我们可以看到，3阶再次是最佳选择。

### 3.2 曲线拟合

我们可以使用`curve_fit()`函数来拟合非线性模型。通常，曲线拟合旨在确定一个预定义数学函数的参数，使其能最好地表示一组数据点。由于现实世界的数据通常包含由测量误差或其他不确定性引起的噪声，因此目标是识别出能捕捉潜在趋势的函数。拟合过程涉及调整所选函数的参数，以最小化预测值与观测数据之间的平方差之和——这就是目标函数。这种优化通常使用迭代算法执行，例如最小二乘法或梯度下降法。拟合的质量可以通过决定系数（R-squared）等指标来评估，也可以通过将拟合曲线与实际数据进行视觉比较来判断。一旦获得良好的拟合，该模型就可以用于预测或深入了解变量之间的关系。然而，在使用模型进行超出观测数据范围的外推时应谨慎，尤其是在非线性关系中，因为这些区域的预测可能不可靠。其应用在物理学、工程学、经济学、生物学等多个领域都非常广泛。

`curve_fit()`函数返回两个输出：最优参数值（popt）和popt的估计近似协方差（pcov）。pcov矩阵的对角线代表参数估计的方差。要找到参数的标准差误差，可以使用`perr = np.sqrt(np.diag(pcov))`。然而，如果这个近似不准确，pcov可能无法可靠地度量不确定性。为确保结果准确，我们应避免对模型函数进行过度参数化，因为冗余参数可能导致协方差矩阵不可靠以及拟合质量低下。

## 示例

考虑一个由以下公式表示的逻辑斯谛种群增长模型：

$$P(t) = \frac{L}{1 + Ae^{-kt}}$$

其中 $L$ 是极限（环境容纳量）容量，因为 $\lim_{t \to \infty} P(t) = L$，$k$ 是时间变化率，$A$ 与初始条件相关，因为 $P(0) = \frac{L}{1+A}$。让我们考虑一个培养皿中细菌的例子，其种群受环境容纳量150（千细菌）限制，给定 $A = 14$ 和 $k = 0.06$。我们围绕这个逻辑斯谛模型生成正态随机变异，并使用 `curve_fit()` 进行拟合。因为在此例中我们知道原始函数，所以可以评估模型的质量。

```python
# %reset
import numpy as np;
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt; import random

random.seed(1)

n = 101
t = np.linspace(1, 120, n);  # print(t)
# set the model:
y = 150/(1+14*np.exp(-0.06*t)) + np.random.normal(0,5,n)

# define objective function with unknown parameters:
def objective(t, L, A, k):
        return L/(1+A*np.exp(-k*t))

fitting_parameters, pcov = \
    curve_fit(objective, t, y, p0=[100, 10, 0.01])
L, A, k = fitting_parameters
print('L, A, k = ', L, A, k)
print('diagonal elements (uncertainty) =', np.diag(pcov))

plt.plot(t, y, 'o', label='data')
plt.plot(t, objective(t, *fitting_parameters),\
                        '-', label='Fit')

plt.legend();  plt.show()
```

L, A, k = 148.1751619961949 13.746436982631057 0.0607531562331688
diagonal elements (uncertainty) = [1.53765882e+00 8.57366824e-01 3.07761848e-06]

![](img/b901cac121f3ef121344c43ebcb162e0_173_0.png)

如上代码所示，拟合效果相当好。

## 示例

让我们考虑一种药物在血液中随时间变化的浓度，它通常遵循先上升后下降的模式。这无法用纯指数函数很好地建模——相反，一个典型的模型通常涉及一个线性增长趋势与一个衰减指数项的乘积：

$$C(t) = ate^{-bt}$$

其中：
$C(t)$ = 时间 $t$ 时的浓度，
$a$ = 缩放因子，
$b$ = 衰减率，
$t$ = 自给药后的时间。
这被称为伽马变体函数，广泛应用于药代动力学和医学成像。

```python
# %reset
import numpy as np;
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt; import random
random.seed(1)
n = 101
t = np.linspace(0, 10, n); # print(t)
# set the model:
y = 50*t*np.exp(-0.7*t) + np.random.normal(0,1,n)

# define objective function with unknown parameters:
def objective(t, a, b):
    return a*t*np.exp(-b*t)

fitting_parameters, pcov = \
curve_fit(objective, t, y, p0=[10, 0.01])
a, b = fitting_parameters
print('a, b = ', a, b)
print('diagonal elements (uncertainty) =', np.diag(pcov))
plt.plot(t, y, 'o', label='data')
plt.plot(t, objective(t, *fitting_parameters),\
         '-', label='Fit')
plt.legend(); plt.show()
```

a, b =  49.05479548986682 0.6947144610011071
diagonal elements (uncertainty) = [5.38547140e-01 3.60676238e-05]

![](img/b901cac121f3ef121344c43ebcb162e0_174_0.png)

拟合效果非常好。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit
import random
random.seed(1)

# Define the power-law function to fit
def power_law_func(x, a, b, c ):
    return a * x**b + c

# Example data
np.random.seed(0)
x_data = np.linspace(1, 10, 50) # independent var
# Output (dependent) variable with added noise:
y_data = power_law_func(x_data,2,1.7,3) + \
    2 * np.random.normal(size=len(x_data))

# Curve fitting using curve_fit():
initial_guess = [2.0, 1.0, 1.0]
params, pcov = curve_fit(power_law_func, x_data, \
                        y_data, p0=initial_guess)

# Extract the fitted parameters
a_fit, b_fit, c_fit = params

# Generate fitted curve using the computed parameters
y_fit = power_law_func(x_data, a_fit, b_fit, c_fit)

print("Fitted a, b, c = ", a_fit, b_fit, c_fit)
print('diagonal elements (uncertainty) =', np.diag(pcov))

# Plot the original data and the fitted curve
plt.scatter(x_data, y_data, label='Original Data')
plt.plot(x_data, y_fit, label='Fitted Curve', color='red')
plt.xlabel('X')
plt.ylabel('Y')
plt.legend()
plt.title('Curve Fitting Example (Power Law)')
plt.show()
```

Fitted a, b, c =  1.762334048629636 1.7421733588754498 5.076694536217385
diagonal elements (uncertainty) = [0.04995529 0.00289249 0.99218814]

![](img/b901cac121f3ef121344c43ebcb162e0_176_0.png)

再次，拟合效果相当好。

### 3.3 样条

正如我们之前在多项式回归中讨论的，在整个x值范围内拟合高阶多项式可能导致不现实的波动（尤其是在边界处）和过拟合。解决这个问题的一个方法可能是使用*分段多项式回归*，在较小的子区域上使用三次多项式（**样条**）。这些多项式通过要求连续性和平滑性（在连接点——**节点**处一阶和二阶导数相同）连接起来。对分段三次多项式施加的每个约束通过降低最终分段多项式拟合的复杂性来释放一个自由度。通常，一个三次多项式有4个系数（包括常数项），每个节点需要3个约束（函数连续性、一阶和二阶导数）以确保平滑性。因此，具有 $K$ 个节点的三次样条具有 $(K+1) \cdot 4 - K \cdot 3 = K + 4$ 个自由度。如下方代码末尾的图所示，样条在预测变量的外部范围（蓝色曲线）往往具有更高的方差。**自然样条**要求在边界处*呈线性*，这会产生更稳定的估计（红色曲线）。

我们应该选择多少个节点，以及将它们放置在哪里？当节点彼此靠近（密集）时，回归样条最灵活，这样多项式系数可以快速变化。因此，我们需要在函数变化快或数据更密集的地方放置更多节点，在函数似乎更稳定或数据较少的地方放置更少节点。然而，在实践中，通常事先不知道哪里预期会有更快速的变化。一个合理的方法是使用数据百分位数来放置节点。一种选择是在第25、50和75百分位数或第10、20等百分位数处设置节点。在物理和工程的数值方法应用中，用户定义的点较少，均匀选择节点也很常见。

交叉验证可以作为一种更客观的方法。移除一部分数据（比如10%），对剩余数据拟合样条，并对保留部分进行预测。这个过程重复多次（另外9次以覆盖100%的数据），并计算整体交叉验证的残差平方和（RSS）。对不同数量/位置的节点进行此操作，并选择RSS最小的那个。

在下面的代码中，我们对上一节中使用的相同细菌生长数据在不同条件下进行拟合。鉴于x值在区间[0, 10]上均匀分布，选择3个均匀节点在2.5、5和7.5处。找到并绘制基本样条、6阶样条和自然样条以进行比较。

```python
# Load packages and define data
import numpy as np;  import pandas as pd
import matplotlib.pyplot as plt;
import seaborn as sns;
import statsmodels.api as sm;
from patsy import dmatrix

mydata = pd.DataFrame({'x':np.linspace(0,10,21),
  'y':np.array([0.82, 1.81, 2.09, 2.75, 2.96, 2.18, 2.7,
    1.89, 2.20, 2.16, 1.76, 1.42, 1.6,  1.87, 2.29, 2.93,
    3.86, 5.14, 6.43, 8.58, 11.3])})
```

三次样条

```python
x = mydata.x;  y = mydata.y
knotlocations = np.array([2.5,5,7.5])
# Basic splines with 3 knots
x_grid = np.arange(x.min(), x.max(),step=0.1).reshape(-1,1)
# transformed_x is computed on all x's
transformed_x = dmatrix("bs(x, knots=knotlocations, \
  degree=3, include_intercept=False)",
  {"x": x}, return_type='dataframe')
```

```python
fit4 = sm.GLM(y, transformed_x).fit()
#pred_x is computed on x_grid
pred4 = fit4.predict(dmatrix("bs(x_grid, \n    knots=knotlocations, degree=3, include_intercept=False)",
    {"x_grid": x_grid}, return_type='dataframe'))
# print(transformed_x)
fit4.params
```

[14]: Intercept 0.813897
bs(x, df=6, degree=3, include_intercept=False)[0] 1.895141
bs(x, df=6, degree=3, include_intercept=False)[1] 2.087725
bs(x, df=6, degree=3, include_intercept=False)[2] 0.574148
bs(x, df=6, degree=3, include_intercept=False)[3] 0.995648
bs(x, df=6, degree=3, include_intercept=False)[4] 5.634493
bs(x, df=6, degree=3, include_intercept=False)[5] 10.426210
dtype: float64

```python
# 具有6个自由度的样条
transformed_x2 = dmatrix("bs(x, df=6, degree=3, \n    include_intercept=False)",{"x": x}, \n    return_type='dataframe')
fit5 = sm.GLM(y, transformed_x2).fit()
pred5 = fit5.predict(dmatrix("bs(x_grid, df=6, \n    degree=3, include_intercept=False)",
    {"x_grid": x_grid}, return_type='dataframe'))
fit5.params
```

[14]: Intercept 0.813897
bs(x, df=6, degree=3, include_intercept=False)[0] 1.895141
bs(x, df=6, degree=3, include_intercept=False)[1] 2.087725
bs(x, df=6, degree=3, include_intercept=False)[2] 0.574148
bs(x, df=6, degree=3, include_intercept=False)[3] 0.995648
bs(x, df=6, degree=3, include_intercept=False)[4] 5.634493
bs(x, df=6, degree=3, include_intercept=False)[5] 10.426210
dtype: float64

自然样条

```python
# 具有4个自由度的自然样条
transformed_x3 = dmatrix("cr(x, df=4)", {"x": x}, \n                        return_type='dataframe')
fit6 = sm.GLM(y, transformed_x3).fit()
pred6 = fit6.predict(dmatrix("cr(x_grid, df=4)", \n    {"x_grid": x_grid}, return_type='dataframe'))
fit6.params
```

[15]: Intercept 3.199853
cr(x, df=4) [0] -1.981558
cr(x, df=4) [1] -0.568596
cr(x, df=4) [2] -1.519518
cr(x, df=4) [3] 7.269526
dtype: float64

绘制上述三种样条方法。

```python
plt.scatter(x,y)
plt.plot(x_grid, pred4, color='b', \n         label='指定三个节点')
plt.plot(x_grid, pred5, color='r', \n         label='指定df=6')
plt.plot(x_grid, pred6, color='g', \n         label='自然样条 df=4')
[plt.vlines(i , 0, 10, linestyles='dashed', \n     lw=2, colors='b') for i in [2.5,5,7.5]]
plt.legend(bbox_to_anchor=(1.5, 1.0))
plt.xlim(0,10); plt.ylim(0,12);
plt.xlabel('x'); plt.ylabel('y');
```

![](img/b901cac121f3ef121344c43ebcb162e0_179_0.png)

根据我们指定的优缺点，上述所有三种样条的拟合效果都相当好。

### 3.4 广义加性模型

在前面的章节中，我们考虑了具有单个预测变量的非线性模型。在这里，我们将讨论扩展到**广义加性模型（GAMs）**，它允许为多个变量 $X_1, ..., X_p$ 中的每一个使用不同的非线性函数，同时保持可加性。这类似于从简单回归推广到多元回归。GAMs 不会自动允许交互作用，但它们总是可以通过像 $X_1 \cdot X_2$ 这样的乘积项手动添加。

GAM 模型的结构可以表示为：

$g(E(Y)) = \beta + f_1(x_1) + f_2(x_2) + ...f_p(x_p)$

其中 $g$ 是适合响应变量 Y 分布（指数族——高斯分布、二项分布、泊松分布等）的连接函数。例如，对于逻辑回归，$g$ 是一个 sigmoid 连接函数。右侧的函数形式具有可加性结构，包含平滑的非参数函数。

GAM 检查响应变量和预测变量之间的部分关系。由于其可加性结构，GAM 确保单个变量的边际影响独立于模型中的其他变量。它可以控制预测函数的平滑度，以更好地解释每个关系。为每个预测变量显示了部分依赖图。

GAM 允许调整关键参数，如 **n_splines**、**lam** 和 **constraints**。**lam** 尤为重要，因为它控制着每个项的正则化惩罚强度。GAM 的网格搜索函数会搜索多个 lam 值，以找到最低的广义交叉验证（GCV）分数。

#### 3.4.1 用于回归的 GAM 模型

作为 GAM 用于回归的一个例子，我们将回到 HELPrct 物质滥用者文件。我们选择与多元回归相同的变量子集，将分类变量转换为指示变量，并将目标变量抑郁 **cesd** 分数建模为其他变量的 GAM 模型。

```python
import pandas as pd; import numpy as np
## 使用 !pip 安装 pygam 包
!pip install --quiet pygam
from pygam import LinearGAM, LogisticGAM

import matplotlib.pyplot as plt
```

上传数据文件并选择变量。

```python
url="https://raw.githubusercontent.com/leonkag/Statistics0/\n    --main/HELPrct.csv"
mydata = pd.read_csv(url)
print('数据框维度: ',mydata.shape)
```

数据框维度: (453, 31)

识别特征列和数值变量，并将数据拆分为训练集和测试集。所有数值预测变量都缩放为 z 分数。在这种情况下，响应是数值型的，因此也进行了缩放。

```python
feature_cols = ['age','mcs','pcs','pss_fr',
                'homeless','substance','sex']
list_numerical = ['age','mcs','pcs','pss_fr'];

X = mydata[feature_cols] # 特征
y = mydata.cesd # 目标变量

# 将分类变量转换为虚拟变量：
X = pd.get_dummies(X, columns = \n    ['homeless','substance','sex'],drop_first = True)

# 将 X 和 y 拆分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \n    train_test_split(X, y, test_size=0.25, random_state=1)

# 将 X_train 转换为 NumPy float 以避免布尔值问题
X_train_np = X_train.values.astype(np.float64)

# 将数值变量缩放为 z 分数
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = \n    scaler.transform(X_train[list_numerical])
X_test[list_numerical] =  \n    scaler.transform(X_test[list_numerical])

y_train_mean = np.mean(y_train);
y_train_std = np.std(y_train,ddof=1)
y_train = (y_train - y_train_mean)/y_train_std
# y_test 使用训练集的均值和标准差进行缩放
y_test  = (y_test  - y_train_mean)/y_train_std
```

通过网格搜索构建模型

```python
numpredictors = 8
# numpredictors 组，每组100个0到1之间的随机数
lams = np.random.rand(100, numpredictors)
lams = lams * 11 - 3   # 重新缩放到 [3, 8]
lams = np.exp(lams)    # 取指数
# print(lams) # print(lams.shape)

gam = LinearGAM(n_splines=10). \n        gridsearch(X_train_np, y_train, lam=lams)
```

100% (100 of 100)
|####################| 已用时间: 0:00:11 时间:  0:00:--110001

```python
gam.summary()
```

LinearGAM
=======================================================================================================
分布:        NormalDist 有效自由度:       14.7099
连接函数:       IdentityLink 对数似然:     -400.5192
样本数量:   339 AIC:                   832.4581
                                        AICc:                  834.0871
                                        GCV:                   0.5139
                                        尺度:                 0.4939
                                        伪 R 平方:      0.5453
=======================================================================================================
特征函数    Lambda    秩   EDoF     P > X    显著性代码
=======================================================================================================
s(0)                [289.2948]  10    2.1    2.58e-01
s(1)                [2146.4771] 10    1.4    1.11e-16 ***
s(2)                [3.8083]    10    3.3    1.76e-03 **
s(3)                [4.4482]    10    3.7    1.68e-02 *
s(4)                [0.0682]    10    1.0    8.98e-01
s(5)                [268.2073]  10    0.9    3.08e-02 *
s(6)                [5.2204]    10    0.8    2.08e-02 *
s(7)                [139.1249]  10    0.8    2.18e-02 *
截距                           1    0.0    5.14e-01
=======================================================================================================
显著性代码:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

部分依赖图

```python
titles = X_train.columns
plt.figure()
fig, axs = plt.subplots(1,numpredictors,figsize=(40, 5))

for i, ax in enumerate(axs):
    XX = gam.generate_X_grid(term=i)
    ax.plot(XX[:, i],gam.partial_dependence \n                (term=i, X=XX))
    ax.plot(XX[:, i],gam.partial_dependence \n        (term=i, X=XX, width=.95)[1], c='r', ls='--')
```

#### 3.4.2 用于分类的 GAM 模型

在本例中，我们回到经典的皮马印第安部落糖尿病数据文件，该问题我们之前用逻辑回归研究过。数据包含皮马部落女性的几项健康测量指标，以及一个表示是否患有糖尿病的 0/1 标签变量。

```python
import pandas as pd; import numpy as np

!pip install --quiet pygam
from pygam import LinearGAM, LogisticGAM

import matplotlib.pyplot as plt
```

加载文件并总结变量。

```python
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/pima.csv"
mydata = pd.read_csv(url)
print('Data Frame dimensions: ',mydata.shape)
print(mydata.head())
```

Data Frame dimensions: (768, 10)

| number | pregnant | glucose | bp | skin | insulin | bmi | pedigree | age | label |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 6 | 148 | 72 | 35 | 0 | 33.6 | 0.627 | 50 | 1 |
| 1 | 1 | 1 | 85 | 66 | 29 | 0 | 26.6 | 0.351 | 31 | 0 |
| 2 | 2 | 8 | 183 | 64 | 0 | 0 | 23.3 | 0.672 | 32 | 1 |
| 3 | 3 | 1 | 89 | 66 | 23 | 94 | 28.1 | 0.167 | 21 | 0 |
| 4 | 4 | 0 | 137 | 40 | 35 | 168 | 43.1 | 2.288 | 33 | 1 |

接下来，我们确定特征列和数值变量，并将数据划分为训练集和测试集。所有数值预测变量都缩放为 z 分数。

```python
numpredictors = 8
feature_cols = ['pregnant','glucose','bp','skin',
                'insulin','bmi','pedigree','age']
# numerical columns for input matrix X:
list_numerical = ['glucose','bp','skin','insulin',
                  'bmi','pedigree','age'];

X = mydata[feature_cols] # Features
y = mydata.label # Target variable

# Categorical variables into dummy variables.
# X = pd.get_dummies(X, columns = [],drop_first = True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.25, random_state=16)

# Scale all numerical X variables to z-scores
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train[list_numerical])
X_train[list_numerical] = \
    scaler.transform(X_train[list_numerical])
X_test[list_numerical] = \
    scaler.transform(X_test[list_numerical])
```

使用 LogisticGAM 构建模型

```python
log_gam = LogisticGAM(n_splines=20). \
    gridsearch(X_train.values, y_train)
```

100% (11 of 11)
|###########################| Elapsed Time: 0:00:06 Time: 0:00:06

```python
log_gam.summary()
```

LogisticGAM
===================================================================================================
Distribution:                  BinomialDist Effective DoF:     20.4087
Link Function:            LogitLink Log Likelihood:       -260.8213
Number of Samples:              576 AIC:                    562.1799
                                AICc:                   563.9131
                                UBRE:                    3.0044
                                Scale:                    1.0
                                Pseudo R-Squared:        0.3003
===================================================================================================
Feature Function    Lambda     Rank   EDoF     P > x    Sig. Code
===================================================================================================
s(0)                [63.0957]   20    4.4    9.13e-01
s(1)                [63.0957]   20    3.0    8.93e-12   ***
s(2)                [63.0957]   20    2.8    6.62e-01
s(3)                [63.0957]   20    2.7    9.73e-01
s(4)                [63.0957]   20    2.4    3.46e-01
s(5)                [63.0957]   20    1.8    3.40e-04   ***
s(6)                [63.0957]   20    1.6    3.15e-02   *
s(7)                [63.0957]   20    1.9    5.45e-03   **
intercept                                  0.0    2.01e-01
===================================================================================================
Significance codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

创建偏依赖图以展示可解释性

```python
titles = X_train.columns
plt.figure()
fig, axs = plt.subplots(1,numpredictors,figsize=(40, 5))

for i, ax in enumerate(axs):
    XX = log_gam.generate_X_grid(term=i)
    ax.plot(XX[:, i], \
        log_gam.partial_dependence(term=i, X=XX))
    ax.plot(XX[:, i], \
        log_gam.partial_dependence(term=i, X=XX,
            width=.95)[i], c='r', ls='--')
    if i == 0:
        ax.set_ylim(-30,30)
    ax.set_title(titles[i])
```

<Figure size 640x480 with 0 Axes>

该 GAM 模型使用样条函数基于 8 个预测变量预测糖尿病状态。偏依赖图展示了每个预测变量如何影响糖尿病。如上所示，葡萄糖和 BMI 与响应变量呈正相关，因此数值越高，患糖尿病的概率越高。血压和胰岛素水平与响应变量呈负相关，因此数值越高，患糖尿病的概率越低。家族史和年龄与糖尿病概率呈非线性依赖关系——它们先上升后下降。怀孕次数和皮肤厚度与糖尿病概率几乎没有关系。

让我们在测试数据上预测响应并生成混淆矩阵。

```python
log_gam.fit(X_train,y_train)
print("Test set score: {:.2f}".\
    format(log_gam.score(X_test, y_test)))
# score gives the prediction coefficient of determination.

from sklearn.metrics import \
    ConfusionMatrixDisplay, confusion_matrix
y_pred = log_gam.predict(X_test.values)
cm = confusion_matrix(y_test.values, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

Test set score: 0.80

更多细节由下面的分类报告给出。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.81 | 0.90 | 0.85 | 125 |
| 1 | 0.77 | 0.60 | 0.67 | 67 |
| accuracy | | | 0.80 | 192 |
| macro avg | 0.79 | 0.75 | 0.76 | 192 |
| weighted avg | 0.79 | 0.80 | 0.79 | 192 |

最后，我们绘制 ROC 曲线。

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = log_gam.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score)
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
                              tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[<matplotlib.lines.Line2D at 0x1519eff9310>]

ROC 曲线及其下面积与逻辑回归方法非常相似，且略优。

# 4
## 基于树的方法

基于树的方法通过将预测空间分割为矩形子区域来工作（见下图）。对于定量预测变量，使用每个子区域内观测值的均值来预测新的测试集观测值。对于定性（因子）预测变量，则使用众数。分割预测空间的规则集最好用树结构来概括，因此得名。它同样适用于回归和分类问题。

基于树的方法具有直观的解释性，但与我们已经研究过的多元回归和逻辑回归等最佳监督学习方法相比，竞争力较弱。可以组合多棵树以提高预测精度，但会牺牲解释的清晰度（如 bagging、随机森林、提升法等）。对于特定数据集，线性模型还是树模型更好取决于具体问题。假设响应变量与特征具有近似线性关系，在这种情况下，线性回归优于树模型，因为树的子区域是矩形框，无法很好地拟合一条线（或多维平面）。另一方面，如果响应变量与特征具有复杂的非线性关系，那么决策树可能优于传统方法。

### 4.1 回归树

回归树用于预测数值连续变量。让我们从下图开始。

```python
import requests;
from io import BytesIO;
from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0-/main/TreeRegions.JPG'
page = requests.get(url);
```

### 4.2 剪枝

上文描述的基本树模型在训练集上能给出良好的预测，但往往会产生*过于复杂、对训练数据过拟合*的树，从而导致对测试数据的预测效果不佳。与往常一样，存在偏差-方差权衡：一棵分裂较少的较小树可以降低方差、提高可解释性，同时略微增加偏差。一棵大型复杂的树会被**剪枝**为一个测试数据错误率最低的子树。

有几种不同的剪枝方法。

**预剪枝**试图在早期阶段控制决策树的生长。使用网格搜索交叉验证来寻找限制树生长的最优参数。

**后剪枝**试图将已构建的树缩减到某个较大的深度。它使用**代价复杂度剪枝（最弱链接剪枝）**，引入一个类似于 Lasso 和 Ridge 预测器惩罚项的树复杂度惩罚：

$$\sum_{j=1}^{L} \sum_{i \in R_j} (y_i - \overline{y}_{R_j})^2 + \alpha |T|$$

其中 $|T|$ 是树 $T$ 的终端节点（叶节点）数量。调节参数 $\alpha$ 控制树复杂度与训练数据拟合度之间的偏差-方差权衡。随着 $\alpha$ 增大，拥有更多叶节点的更复杂树需要付出代价，因此上述惩罚化的 $RSS$ 将在较小的子树上最小化。此外，分支以嵌套且可预测的方式被剪枝，因此我们得到一个作为 $\alpha$ 函数的树序列。$\alpha$ 的最优值通过交叉验证选择。然后，获得对应于最优 $\alpha$ 的树，并用于测试数据预测。

### 4.3 分类树

如果响应变量是定性（分类）的，则树模型以类似方式构建，称为**分类树**。对于*回归树*，对测试观测值的预测基于其所属叶（终端）节点中观测值的均值。对于*分类树*，预测基于叶节点观测值的众数（最常出现的类别）。使用叶区域中训练观测值的比例。树再次通过递归二元分裂生长，但 $RSS$ 不适用于分类响应；取而代之的是使用**分类错误率**。它是区域中不属于最常见类别的训练观测值的比例：

$$E = 1 - \max_k(\hat{p}_{mk})$$

这里 $\hat{p}_{mk}$ 是第 $m$ 个区域中来自第 $k$ 类的训练观测值的比例。不幸的是，它对于树的生长不够敏感。有两个更好的度量标准。

1) **基尼指数**：

$$G = \sum_{k=1}^K \hat{p}_{mk}(1 - \hat{p}_{mk})$$

它衡量 $K$ 个类别的总方差。如果 $\hat{p}_{mk}$ 接近 0 或 1，则 $G$ 很小，因此它是节点纯度的度量。纯节点主要包含来自单一类别的观测值。

2) **交叉熵**：

$$D = -\sum_{k=1}^K \hat{p}_{mk} \log(\hat{p}_{mk})$$

同样，如果 $\hat{p}_{mk}$ 都接近 0 或 1，则 $D$ 很小。因此，与基尼指数类似，如果第 $m$ 个节点是纯的，交叉熵将取一个小值。分类树可以使用这些方法中的任何一种进行剪枝，但如果目标是最终剪枝树的预测精度，则分类错误率更可取。

### 4.4 树方法示例

#### 4.4.1 回归树方法示例

让我们从一个回归树示例开始，使用我们之前用过的 HELPrct 物质滥用者数据。抑郁评分 cesd 再次作为我们的响应变量。请注意，下面的树代码遵循 sklearn 包指南的所有步骤。

首先上传数据文件并选择预测变量。

```python
import numpy as np; import pandas as pd;
import matplotlib.pyplot as plt;
from sklearn.model_selection import train_test_split

url="https://raw.githubusercontent.com/leonkag/Statistics0/main/HELPrct.csv"
mydata = pd.read_csv(url)
print('Data Frame dimensions: ',mydata.shape)
```

Data Frame dimensions: (453, 31)

接下来，我们识别特征列和数值变量，并将数据拆分为训练和测试子集。请注意，与大多数先前方法不同，树方法不需要对数值数据进行缩放，因为每个特征是单独分裂的。决策树在具有不同尺度的特征或二元和连续特征混合的情况下表现良好。

```python
# identify independent (feature) variables
feature_cols = ['age','mcs','pcs','pss_fr',
                'homeless','substance','sex']
# numerical columns for input matrix X:
list_numerical = ['age','mcs','pcs','pss_fr'];

X = mydata[feature_cols] # Features
y = mydata.cesd # Target variable

# Categorical variables into dummy variables:
X = pd.get_dummies(X, columns =
    ['homeless','substance','sex'],drop_first = True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.25, random_state=1)
```

导入 Decision Tree Regressor 类并拟合模型。`.score` 给出预测的决定系数。

```python
from sklearn.tree import DecisionTreeRegressor
from sklearn.metrics import mean_squared_error as mse
#Create model:
RegressTree1 = DecisionTreeRegressor()
#Fit (train) the model
RegressTree1.fit(X_train, y_train)
print('mse = ', mse(y_test,
                    RegressTree1.predict(X_test)))
print("Accuracy on train dataset: {:.3f}".
      format(RegressTree1.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".
      format(RegressTree1.score(X_test, y_test)))
# score is the coefficient of determination of prediction.

# Visualizing the tree - may take too long,
# terribly overfitted huge tree!
```

## 决策树方法示例

```python
from sklearn.tree import plot_tree
plt.figure(figsize=(19,12))
plot_tree(RegressTree1,feature_names= \
          X_train.columns.tolist(),filled=True)
plt.show()
```

mse = 154.1315789473684
训练集准确率：1.000
测试集准确率：0.031

![](img/b901cac121f3ef121344c43ebcb162e0_193_0.png)

上面的树非常大。它在训练集上产生了完美的拟合，但在测试集上结果却很糟糕——这是严重的过拟合！必须对树进行预剪枝。一种方法是限制叶节点的最大数量，如下所示。

```python
from sklearn.tree import DecisionTreeRegressor
from sklearn.metrics import mean_squared_error as mse
RegressTree1 = DecisionTreeRegressor(max_leaf_nodes=10)
RegressTree1.fit(X_train, y_train)
print('mse = ', mse(y_test,
          RegressTree1.predict(X_test)))
print("训练集准确率: {:.3f}".
      format(RegressTree1.score(X_train, y_train)))
print("测试集准确率: {:.3f}".
      format(RegressTree1.score(X_test, y_test)))
# 可视化树
from sklearn.tree import plot_tree
plt.figure(figsize=(19,12))
plot_tree(RegressTree1,feature_names= \
          X_train.columns.tolist(),filled=True)
plt.show()
```

mse = 83.28946935215839
训练集准确率：0.550
测试集准确率：0.476

![](img/b901cac121f3ef121344c43ebcb162e0_194_0.png)

上面的树状图将最大叶节点数限制为10，以创建一个更小、更易于管理的树。均方根误差（MSE）有所改善，测试集上的准确率也显著提高。该树由一系列分裂规则组成，从树的顶部开始。顶部的分裂将心理评分 $mcs \leq 32.526$ 的观测值分配到左分支，将大于该值的分配到右分支。它以类似的方式向下进行分裂，直到达到叶节点，每个新观测值的预测值基于平均值。同时，它显示了每个叶节点处的样本数量以及平均值。因此，心理状态评分 $mcs$ 是决定抑郁评分 $cesd$ 的最重要因素。心理评分非常低的人抑郁水平很高。对于较高的心理评分，身体评分 $pcs$ 是下一个最重要的变量，等等。请注意，我们不能将本问题中计算出的、未经标准化z缩放的较大 $mse$ 与前面章节中使用了缩放的计算结果进行太多比较。

特征重要性可以类似于线性模型中的系数进行可视化：

```python
num_features = X_train.shape[1]
plt.barh(range(num_features),
         RegressTree1.feature_importances_, align='center')
plt.yticks(np.arange(num_features), X_train.columns)
plt.xlabel("特征重要性")
plt.ylabel("特征")
```

Text(0, 0.5, 'Feature')

![](img/b901cac121f3ef121344c43ebcb162e0_195_0.png)

我们再次看到，用于顶部分裂的特征（mcs）是迄今为止最重要的，然后是pcs，等等……然而，如果一个特征的重要性很低，并不立即意味着它缺乏任何有用的信息——也许另一个特征能更好地编码相同的信息。此外，与线性模型中的系数不同，特征重要性总是正的，因此它无法显示响应是随着特征的增加而减少还是增加（它甚至可能是非线性的）。

另一种预先剪枝树大小的方法是设置最大深度，如下所示。MSE误差与之前的非常相似。

```python
from sklearn.tree import DecisionTreeRegressor
RegressTree1 = DecisionTreeRegressor(max_depth=3)
RegressTree1.fit(X_test, y_test)
print('mse = ', mse(y_test,RegressTree1.
                    predict(X_test)))
print("训练集准确率: {:.3f}".
      format(RegressTree1.score(X_train, y_train)))
print("测试集准确率: {:.3f}".
      format(RegressTree1.score(X_test, y_test)))

# 可视化树
from sklearn.tree import plot_tree
plt.figure(figsize=(19,12))
plot_tree(RegressTree1,feature_names= \
          X_train.columns.tolist(),filled=True)
plt.show()
```

mse = 83.24383467212904
训练集准确率：0.523
测试集准确率：0.477

![](img/b901cac121f3ef121344c43ebcb162e0_196_0.png)

上面显示的树有8个叶节点，因为最大深度被设置为3。通常，叶节点的数量等于 $2^{max\_depth}$。因此，分支的复杂性由超参数 $max\_depth$ 控制。当我们增加它时，树会迅速变得过大。它会过度拟合训练数据，但无法泛化到新的测试数据（过拟合）。我们需要避免欠拟合和过拟合。

**超参数调优** 寻找最优的 $max\_leaf\_nodes$ 或 $max\_depth$。模型使用 $X\_train$、$y\_train$ 进行训练，并使用 $X\_test$、$y\_test$ 进行测试。首先，让我们用 $max\_leaf\_nodes$ 进行调优。

```python
maxleafvec = range(5,55,5)
train_error =[]
for j in maxleafvec:
    model1 = DecisionTreeRegressor(max_leaf_nodes=j)
    model1.fit(X_train, y_train)
    train_error.append(mse(y_train, model1.predict(X_train)))

test_error = []
for j in maxleafvec:
    model2 = DecisionTreeRegressor(max_leaf_nodes=j)
    model2.fit(X_train, y_train)
    test_error.append(mse(y_test, model2.predict(X_test)))

plt.plot(maxleafvec, train_error, label='训练误差')
plt.plot(maxleafvec, test_error , label='测试误差')
plt.xlabel('最大叶节点数')
plt.axvline(x=20, color='red', linestyle='--')
plt.ylabel('均方误差')
plt.title('使用最大叶节点数调优模型')
plt.legend()
```

<matplotlib.legend.Legend at 0x1415d106250>

![](img/b901cac121f3ef121344c43ebcb162e0_197_0.png)

在 `max_leaf_nodes` = 20 左右，测试误差开始增加，而训练误差则持续下降。因此，`max_leaf_nodes` = 20 是最优值的一个估计。让我们用这个最优值评估树模型并可视化该树。

```python
from sklearn.tree import DecisionTreeRegressor
RegressTree1 = DecisionTreeRegressor(max_leaf_nodes=20, random_state=1)
RegressTree1.fit(X_train, y_train)

print('mse = ', mse(y_test,RegressTree1.
                    predict(X_test)))
print("训练集准确率: {:.3f}".
      format(RegressTree1.score(X_train, y_train)))
print("测试集准确率: {:.3f}".
      format(RegressTree1.score(X_test, y_test)))

# 可视化树
from sklearn.tree import plot_tree
plt.figure(figsize=(19,12))
plot_tree(RegressTree1,feature_names= \
          X_train.columns.tolist(),filled=True)
plt.show()
```

mse = 81.745818001409
训练集准确率：0.630
测试集准确率：0.486

![](img/b901cac121f3ef121344c43ebcb162e0_198_0.png)

这是一棵相当复杂的树，但均方误差（mse）降低了。然而，重要性图与之前非常相似，因为主要特征在树中多次出现。

```python
num_features = X_train.shape[1]
plt.barh(range(num_features),
         RegressTree1.feature_importances_, align='center')
plt.yticks(np.arange(num_features), X_train.columns)
plt.xlabel("特征重要性")
plt.ylabel("特征")
```

Text(0, 0.5, 'Feature')

![](img/b901cac121f3ef121344c43ebcb162e0_199_0.png)

接下来，让我们用 max_depth 进行调优。

```python
max_depthvec = range(1,10)
train_error =[]
for j in max_depthvec:
    model1 = DecisionTreeRegressor(max_depth=j)
    model1.fit(X_train, y_train)
    train_error.append(mse(y_train, model1.predict(X_train)))

test_error = []
for j in max_depthvec:
    model2 = DecisionTreeRegressor(max_depth=j)
    model2.fit(X_train, y_train)
    test_error.append(mse(y_test, model2.predict(X_test)))

plt.plot(max_depthvec, train_error, label='训练误差')
plt.plot(max_depthvec, test_error , label='测试误差')
plt.xlabel('树深度')
plt.axvline(x=4, color='red', linestyle='--')
plt.ylabel('均方误差')
plt.title('使用树深度调优')
plt.legend()
```

<matplotlib.legend.Legend at 0x1415ce669d0>

![](img/b901cac121f3ef121344c43ebcb162e0_200_0.png)

在 tree_depth = 4 左右，测试误差开始增加，而训练误差持续下降。这是最优深度的一个估计。下面研究了具有此深度的模型。

```python
from sklearn.tree import DecisionTreeRegressor
# 创建一个对象（模型）
RegressTree1 = \
    DecisionTreeRegressor(max_depth=4, random_state=1)
# 拟合（训练）模型
RegressTree1.fit(X_train, y_train)
print('mse = ', mse(y_test,RegressTree1.
                    predict(X_test)))
print("训练集准确率: {:.3f}".
      format(RegressTree1.score(X_train, y_train)))
print("测试集准确率: {:.3f}".
      format(RegressTree1.score(X_test, y_test)))
```

## 树方法示例

均方误差比之前更低了。模型超参数可以通过k折交叉验证进行调优，而不仅仅是使用单次训练/测试划分。同时，可以同时拟合多个超参数（此处为最大深度和每个叶子节点的最小样本数）。这是通过网格搜索方法结合k折交叉验证完成的。

```python
from sklearn.model_selection import GridSearchCV

model = DecisionTreeRegressor()

gs = GridSearchCV(model,
    param_grid = {'max_depth': range(1, 11),
    'min_samples_leaf': range(10, 60, 5)},
    cv=10, n_jobs=-1, scoring='neg_mean_squared_error')
gs.fit(X_train, y_train)
```

```python
print(gs.best_params_)
print(gs.best_score_)
print(gs.best_estimator_)
```

```
{'max_depth': 4, 'min_samples_leaf': 24}
-87.82516187575638
DecisionTreeRegressor(max_depth=4, min_samples_leaf=24)
```

现在，我们使用这些最优值来获得最佳模型。

```python
best_model = gs.best_estimator_
best_model.fit(X_train, y_train)

print('mse = ',
      mse(y_test,best_model.predict(X_test)))
print("Accuracy on train dataset: {:.3f}".
      format(best_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".
      format(best_model.score(X_test, y_test)))
```

```
mse =  83.06858873630306
Accuracy on training set: 0.522
Accuracy on test set: 0.478
```

```python
# 可视化树
plt.figure(figsize=(14,9))
plot_tree(best_model, feature_names=
          X_train.columns.tolist(),filled=True)
plt.show()
```

看起来在这种情况下，单一参数优化效果更好，因为均方误差又回到了较高的值。

#### 4.4.2 分类树方法示例

### 示例（扩展鸢尾花数据集）

作为分类树的一个例子，我们将使用来自Kaggle数据科学竞赛网站的扩展鸢尾花数据集。该数据集是经典鸢尾花数据集的增强版本，后者是数据科学、统计学和机器学习中最著名且使用最广泛的数据集之一。原始的鸢尾花数据集是一个简单的150行数据集。扩展版本添加了现实的新特征，将数据集扩展到1200行，并提供了关于鸢尾花生物学和生态学的更丰富见解。我们将构建一个分类树来预测物种。与之前介绍的逻辑回归示例不同，这个目标变量有三个类别，因此我们不再像其他模型那样局限于二元结果。

让我们加载文件并总结变量。

```python
import pandas as pd;  import numpy as np
import matplotlib.pyplot as plt

url = 'https://raw.githubusercontent.com/leonkag/Statistics0/refs/heads/main/iris_extended.csv'
mydata = pd.read_csv(url)

print("Dataset shape:", mydata.shape)
print('Variable names:',mydata.columns)
#print(mydata.head())
```

```
Dataset shape: (1200, 21)
Variable names: Index(['species', 'elevation', 'soil_type', 'sepal_length', 'sepal_width', 'petal_length', 'petal_width', 'sepal_area', 'petal_area', 'sepal_aspect_ratio', 'petal_aspect_ratio', 'sepal_to_petal_length_ratio', 'sepal_to_petal_width_ratio', 'sepal_petal_length_diff', 'sepal_petal_width_diff', 'petal_curvature_mm', 'petal_texture_trichomes_per_mm2', 'leaf_area_cm2', 'sepal_area_sqrt', 'petal_area_sqrt', 'area_ratios'], dtype='object')
```

识别特征列、数值变量，并将数据划分为训练集和测试集。

```python
feature_cols = ['elevation', 'soil_type', 'sepal_length',
    'sepal_width',
    'petal_length', 'petal_width', 'sepal_area',
    'petal_area',
    'sepal_aspect_ratio', 'petal_aspect_ratio',
    'sepal_to_petal_length_ratio',
    'sepal_to_petal_width_ratio',
    'sepal_petal_length_diff', 'sepal_petal_width_diff',
    'petal_curvature_mm',
    'petal_texture_trichomes_per_mm2',
    'leaf_area_cm2', 'sepal_area_sqrt', 'petal_area_sqrt',
    'area_ratios']

X = mydata[feature_cols] # 特征
y = mydata.species # 目标变量

# 将分类变量转换为虚拟变量：
X = pd.get_dummies(X, columns = ['soil_type'],drop_first = True)

# 将X和y划分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test =
    train_test_split(X, y, test_size=0.25, random_state=1)
```

首先，让我们构建一个未剪枝的决策树。

```python
# 未剪枝的决策树
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import mean_squared_error as mse

tree_class_model = DecisionTreeClassifier(random_state=1)
tree_class_model.fit(X_train,y_train)
y_train_pred = tree_class_model.predict(X_train)
y_test_pred = tree_class_model.predict(X_test)
print("Accuracy on training set: {:.3f}".
      format(tree_class_model.score(X_train, y_train)))
print("Accuracy on test set: {:.3f}".
      format(tree_class_model.score(X_test, y_test)))

# 可视化树
from sklearn.tree import plot_tree
plt.figure(figsize=(19,12))
classes = ['Setosa','Versicolor', 'Virginica']
plot_tree(tree_class_model,
          feature_names=X_train.columns.tolist(),
          class_names=classes,filled=True)
plt.show()
```

```
Accuracy on training set: 1.000
Accuracy on test set: 0.983
```

上面的未剪枝树很大，但并非无法管理，因此让我们在进一步优化之前先研究一下模型的质量。下面的代码绘制了特征重要性图。`area_ratios`和`petal_area_sqrt`是迄今为止最具影响力的特征。

```python
n_features = X_train.shape[1]
plt.barh(range(n_features),
         tree_class_model.feature_importances_, align='center')
plt.yticks(np.arange(n_features), X_train.columns)
plt.xlabel("Feature importance")
plt.ylabel("Feature")
```

让我们预测响应变量并生成混淆矩阵。

```python
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = tree_class_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

下面的分类报告提供了更多细节。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| setosa | 1.00 | 1.00 | 1.00 | 104 |
| versicolor | 0.97 | 0.98 | 0.97 | 92 |
| virginica | 0.98 | 0.97 | 0.98 | 104 |
| accuracy | | | 0.98 | 300 |
| macro avg | 0.98 | 0.98 | 0.98 | 300 |
| weighted avg | 0.98 | 0.98 | 0.98 | 300 |

请注意，我们无法生成ROC曲线，因为该曲线仅针对二元响应变量定义。上面显示的未剪枝树在训练集上产生了完美的拟合，在测试集上拟合效果仅略差——过拟合并不严重。尽管如此，我们还是来研究一下预剪枝。

**超参数调优**寻找最优的`max_leaf_nodes`或`max_depth`。模型使用`X_train`、`y_train`进行训练，并使用`X_test`、`y_test`进行测试。首先，让我们用`max_leaf_nodes`进行调优。

```python
maxleafvec = range(2,21,1)
train_error =[]
for j in maxleafvec:
    model_1 = DecisionTreeClassifier(max_leaf_nodes=j)
    model_1.fit(X_train, y_train)
    train_error.append(np.mean(y_train != model_1.predict(X_train)))

test_error = []
for j in maxleafvec:
    model_2 = DecisionTreeClassifier(max_leaf_nodes=j)
    model_2.fit(X_train, y_train)
    test_error.append(np.mean(y_test!=model_2.predict(X_test)))

plt.plot(maxleafvec, train_error, label='Train error')
plt.plot(maxleafvec, test_error , label='Test error')
plt.xlabel('Max Leaf Nodes')
plt.axvline(x=9, color='orange', linestyle='--')
plt.ylabel('Mean squared error')
plt.title('Tuning Max Leaf')
plt.legend()
```

## 决策树方法示例

当 `max_leaf_nodes = 9` 时，测试误差开始上升，而训练误差持续下降。这是一个最优值的估计。让我们用这个最优值来评估树模型并可视化该树。

```python
# 预剪枝。限制最大叶节点数
from sklearn.tree import DecisionTreeClassifier
tree_class_model = DecisionTreeClassifier(max_leaf_nodes=9, random_state=1)
tree_class_model.fit(X_train, y_train)
y_train_pred = tree_class_model.predict(X_train)
y_test_pred = tree_class_model.predict(X_test)
print("训练集准确率: {:.3f}".format(tree_class_model.score(X_train, y_train)))
print("测试集准确率: {:.3f}".format(tree_class_model.score(X_test, y_test)))

# 可视化树
from sklearn.tree import plot_tree
plt.figure(figsize=(10, 6))
classes = ['Setosa', 'Versicolor', 'Virginica']
plot_tree(tree_class_model,
          feature_names=X_train.columns.tolist(),
          class_names=classes, filled=True)
plt.show()
```

训练集准确率: 0.991
测试集准确率: 0.993

我们得到了一棵更小、更易于管理的树。让我们用这棵树来预测响应变量并生成混淆矩阵。

```python
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = tree_class_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

更多细节由下面的分类报告给出。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| setosa | 1.00 | 1.00 | 1.00 | 104 |
| versicolor | 0.98 | 1.00 | 0.99 | 92 |
| virginica | 1.00 | 0.98 | 0.99 | 104 |
| accuracy | | | 0.99 | 300 |
| macro avg | 0.99 | 0.99 | 0.99 | 300 |
| weighted avg | 0.99 | 0.99 | 0.99 | 300 |

即使使用这棵剪枝后的树，结果仍然非常好，与未剪枝的大树相比没有太大差异。

接下来，让我们用 `max_depth` 来调优。

```python
max_depthvec = range(1, 10, 1)
train_error = []
for j in max_depthvec:
    model_1 = DecisionTreeClassifier(max_depth=j)
    model_1.fit(X_train, y_train)
    train_error.append(np.mean(y_train != model_1.predict(X_train)))

test_error = []
for j in max_depthvec:
    model_2 = DecisionTreeClassifier(max_depth=j)
    model_2.fit(X_train, y_train)
    test_error.append(np.mean(y_test != model_2.predict(X_test)))

plt.plot(max_depthvec, train_error, label='训练误差')
plt.plot(max_depthvec, test_error, label='测试误差')
plt.xlabel('树深度')
plt.axvline(x=4, color='orange', linestyle='--')
plt.ylabel('均方误差')
plt.title('调优最大深度')
plt.legend()
```

当树深度 = 4 时，测试误差开始上升，而训练误差持续下降。这是最优深度的估计。下面研究具有此深度的模型。

```python
# 预剪枝。限制最大深度
from sklearn.tree import DecisionTreeClassifier
tree_class_model = DecisionTreeClassifier(max_depth=4, random_state=1)
tree_class_model.fit(X_train, y_train)
y_train_pred = tree_class_model.predict(X_train)
y_test_pred = tree_class_model.predict(X_test)
print("训练集准确率: {:.3f}".format(tree_class_model.score(X_train, y_train)))
print("测试集准确率: {:.3f}".format(tree_class_model.score(X_test, y_test)))

# 可视化树
from sklearn.tree import plot_tree
plt.figure(figsize=(10, 7))
classes = ['Setosa', 'Versicolor', 'Virginica']
plot_tree(tree_class_model,
          feature_names=X_train.columns.tolist(),
          class_names=classes, filled=True)
plt.show()
```

训练集准确率: 0.990
测试集准确率: 0.993

我们得到了一棵略有不同、大小可控且深度受限的树。让我们用这棵树来预测响应变量并生成混淆矩阵。

```python
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = tree_class_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

更多细节由下面的分类报告给出。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| setosa | 1.00 | 1.00 | 1.00 | 104 |
| versicolor | 0.98 | 1.00 | 0.99 | 92 |
| virginica | 1.00 | 0.98 | 0.99 | 104 |
| accuracy | | | 0.99 | 300 |
| macro avg | 0.99 | 0.99 | 0.99 | 300 |
| weighted avg | 0.99 | 0.99 | 0.99 | 300 |

结果与之前的树基本相同。

再次强调，除了单次训练/测试划分外，模型超参数可以通过 k 折交叉验证进行调优。通过网格搜索方法结合 k 折交叉验证，对两个超参数 `max_depth` 和 `min_samples_leaf` 进行了调优。

```python
from sklearn.model_selection import GridSearchCV

model = DecisionTreeClassifier()

gs = GridSearchCV(model,
                  param_grid={'max_depth': range(2, 11),
                              'min_samples_leaf': range(2, 21, 1)},
                  cv=10, n_jobs=-1)
gs.fit(X_train, y_train)

print(gs.best_params_)
print(gs.best_score_)
print(gs.best_estimator_)
```

{'max_depth': 7, 'min_samples_leaf': 4}
0.9800000000000001
DecisionTreeClassifier(max_depth=7, min_samples_leaf=4)

现在，我们使用这些最优值获得了最佳模型。

```python
best_model = gs.best_estimator_
best_model.fit(X_train, y_train)

print('误差 = ', np.mean(y_test != best_model.predict(X_test)))
print("训练集准确率: {:.3f}".format(best_model.score(X_train, y_train)))
print("测试集准确率: {:.3f}".format(best_model.score(X_test, y_test)))
```

误差 =  0.013333333333333334
训练集准确率: 0.992
测试集准确率: 0.987

```python
# 可视化树
plt.figure(figsize=(14, 9))
plot_tree(best_model, feature_names=X_train.columns.tolist(), filled=True)
plt.show()
```

我们得到了一棵稍大的树。

让我们预测响应变量并生成混淆矩阵。

```python
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = best_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

```python
# 分类报告
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| setosa | 1.00 | 1.00 | 1.00 | 104 |
| versicolor | 0.97 | 0.99 | 0.98 | 92 |
| virginica | 0.99 | 0.97 | 0.98 | 104 |
| accuracy | | | 0.99 | 300 |
| macro avg | 0.99 | 0.99 | 0.99 | 300 |
| weighted avg | 0.99 | 0.99 | 0.99 | 300 |

近似的质量仍然非常高，与之前的结果相似。

## 示例（大学录取）

在这个例子中，让我们回到大学录取数据文件，预测二元变量 `admit`。

加载文件并总结变量。

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

url = "https://stats.idre.ucla.edu/stat/data/binary.csv"
mydata = pd.read_csv(url)  # 保存为 mydata 文件
print('数据框维度: ', mydata.shape)
print(mydata.head())
# mydata.describe()  # 仅数值摘要
```

数据框维度: (400, 4)
   admit  gre  gpa  rank
0      0  380  3.61     3
1      1  660  3.67     3
2      1  800  4.00     1
3      1  640  3.19     4
4      0  520  2.93     4

识别特征列、数值变量，并将数据划分为训练和测试子集。

[3]: feature_cols = ['gre','gpa','rank']
list_numerical = ['gre','gpa'];

X = mydata[feature_cols] # 特征
y = mydata.admit # 目标变量

# 将分类变量转换为虚拟变量：
X = pd.get_dummies(X,
                   columns = ['rank'],drop_first = True)

# 将X和y拆分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=0.25, random_state=1)

首先，让我们构建一棵未剪枝的决策树。

[5]: # 未剪枝的决策树
from sklearn.tree import DecisionTreeClassifier

tree_class_model = DecisionTreeClassifier(random_state=1)
tree_class_model.fit(X_train,y_train)
y_train_pred = tree_class_model.predict(X_train)
y_test_pred = tree_class_model.predict(X_test)
print("训练集准确率: {:.3f}".
      format(tree_class_model.score(X_train, y_train)))
print("测试集准确率: {:.3f}".
      format(tree_class_model.score(X_test, y_test)))

# 可视化决策树
from sklearn.tree import plot_tree
plt.figure(figsize=(19,12))
classes = ['0','1']
plot_tree(tree_class_model,
          feature_names=X_train.columns.tolist(),
          class_names=classes,filled=True)
plt.show()

训练集准确率: 0.990
测试集准确率: 0.660

通常，上面的未剪枝树非常大，并且严重过拟合数据。必须进行预剪枝。

首先，让我们用`max_leaf_nodes`进行调优。

[6]: maxleafvec = range(2,15,1)
train_error =[]
for j in maxleafvec:
    model_1 = DecisionTreeClassifier(max_leaf_nodes=j)
    model_1.fit(X_train, y_train)
    train_error.append(np.mean(y_train!=model_1.predict(X_train)))

test_error = []
for j in maxleafvec:
    model_2 = DecisionTreeClassifier(max_leaf_nodes=j)
    model_2.fit(X_train, y_train)
    test_error.append(np.mean(y_test!=model_2.predict(X_test)))

plt.plot(maxleafvec, train_error, label='训练误差')
plt.plot(maxleafvec, test_error , label='测试误差')
plt.xlabel('最大叶节点数')
plt.axvline(x=8, color='orange', linestyle='--')
plt.ylabel('均方误差')
plt.title('调优最大叶节点数')
plt.legend()

[6]: <matplotlib.legend.Legend at 0x7e075ddc7350>

在这个问题中，当`max_leaf_nodes = 8`时，测试误差开始增加，而训练误差则持续下降，这是符合预期的。这是一个最优值的估计，因此让我们用这个最优值来评估树模型。

# 预剪枝。限制最大叶节点数
from sklearn.tree import DecisionTreeClassifier
tree_class_model = \
    DecisionTreeClassifier(max_leaf_nodes=8, random_state=1)
tree_class_model.fit(X_train,y_train)
y_train_pred = tree_class_model.predict(X_train)
y_test_pred = tree_class_model.predict(X_test)
print("训练集准确率: {:.3f}".
      format(tree_class_model.score(X_train, y_train)))
print("测试集准确率: {:.3f}".
      format(tree_class_model.score(X_test, y_test)))

# 可视化决策树
from sklearn.tree import plot_tree
plt.figure(figsize=(10,6))
plot_tree(tree_class_model,
          feature_names=X_train.columns.tolist(),
          class_names=classes,filled=True)
plt.show()

训练集准确率: 0.717
测试集准确率: 0.670

上面的树要小得多，过拟合程度更低，测试集预测结果也略有改善。特征重要性如下所示。

python
n_features = X_train.shape[1]
plt.barh(range(n_features),
         tree_class_model.feature_importances_,
         align='center')
plt.yticks(np.arange(n_features), X_train.columns)
plt.xlabel("特征重要性")
plt.ylabel("特征")

Text(0, 0.5, 'Feature')

重要性图显示，`gpa`和`gre`是最重要的变量。

让我们预测响应变量并生成混淆矩阵。

from sklearn.metrics import \
    ConfusionMatrixDisplay, confusion_matrix
y_pred = tree_class_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()

# 分类报告
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 0 | 0.67 | 0.97 | 0.80 | 66 |
| 1 | 0.60 | 0.09 | 0.15 | 34 |
| 准确率 | | | 0.67 | 100 |
| 宏平均 | 0.64 | 0.53 | 0.47 | 100 |
| 加权平均 | 0.65 | 0.67 | 0.58 | 100 |

最后，我们生成ROC曲线。

from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = tree_class_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr, tpr=tpr,
                             roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)

[<matplotlib.lines.Line2D at 0x7a529ddac5d0>]

其性能与之前使用的其他方法相似。这是一个用任何方法都难以分类的问题。

接下来，让我们用`max_depth`进行调优。

[7]: max_depthvec = range(1,10,1)
train_error =[]
for j in max_depthvec:
    model_1 = DecisionTreeClassifier(max_depth=j)
    model_1.fit(X_train, y_train)
    train_error.append(np.mean(y_train!=model_1.predict(X_train)))

test_error = []
for j in max_depthvec:
    model_2 = DecisionTreeClassifier(max_depth=j)
    model_2.fit(X_train, y_train)
    test_error.append(np.mean(y_test!=model_2.predict(X_test)))

plt.plot(max_depthvec, train_error, label='训练误差')
plt.plot(max_depthvec, test_error , label='测试误差')
plt.xlabel('树深度')
plt.axvline(x=5, color='orange', linestyle='--')
plt.ylabel('均方误差')
plt.title('调优最大深度')
plt.legend()

[7]: <matplotlib.legend.Legend at 0x7e075bea3990>

当树深度为5时，测试误差开始增加，而训练误差持续下降。这是最优深度的估计。下面研究具有此深度的模型。

# 预剪枝。限制最大深度
from sklearn.tree import DecisionTreeClassifier
tree_class_model = \
    DecisionTreeClassifier(max_depth=5, random_state=1)
tree_class_model.fit(X_train,y_train)
y_train_pred = tree_class_model.predict(X_train)
y_test_pred = tree_class_model.predict(X_test)
print("训练集准确率: {:.3f}".
    format(tree_class_model.score(X_train, y_train)))
print("测试集准确率: {:.3f}".
    format(tree_class_model.score(X_test, y_test)))

# 可视化决策树
from sklearn.tree import plot_tree
plt.figure(figsize=(19,12))
plot_tree(tree_class_model,
          feature_names=X_train.columns.tolist(),
          class_names=classes,filled=True)
plt.show()

训练集准确率: 0.753
测试集准确率: 0.680

我们得到了一棵稍大的树。让我们预测响应变量并生成混淆矩阵。

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = tree_class_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()

# 分类报告
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 0 | 0.74 | 0.79 | 0.76 | 66 |
| 1 | 0.53 | 0.47 | 0.50 | 34 |
| 准确率 | | | 0.68 | 100 |
| 宏平均 | 0.64 | 0.63 | 0.63 | 100 |
| 加权平均 | 0.67 | 0.68 | 0.67 | 100 |

最后，我们生成ROC曲线。

from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = tree_class_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr, tpr=tpr,
                             roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)

[<matplotlib.lines.Line2D at 0x7a529dc4a8d0>]

AUC值有所改善。

再次，让我们使用网格搜索方法结合k折交叉验证来同时调优最大深度和每个叶节点的最小样本数。

from sklearn.model_selection import GridSearchCV

model = DecisionTreeClassifier()

gs = GridSearchCV(model, param_grid =
                  {'max_depth': range(2, 11),
                   'min_samples_leaf': range(2, 21, 1)},
                  cv=10, n_jobs=-1)

gs.fit(X_train, y_train)

print(gs.best_params_)
print(gs.best_score_)
print(gs.best_estimator_)

{'max_depth': 6, 'min_samples_leaf': 17}
0.6833333333333333
DecisionTreeClassifier(max_depth=6, min_samples_leaf=17)

现在，我们使用这些最优值来获得最佳模型。

```python
best_model = gs.best_estimator_
best_model.fit(X_train, y_train)

print('Error = ', np.mean(y_test
    != best_model.predict(X_test)))
print("Accuracy on training set: {:.3f}".
    format(best_model.score(X_train, y_train)))
print("Accuracy on test set: {:.3f}".
    format(best_model.score(X_test, y_test)))
```

Error =  0.27
Accuracy on training set: 0.723
Accuracy on test set: 0.730

```python
# 可视化树
plt.figure(figsize=(19,15))
plot_tree(best_model,feature_names=
          X_train.columns.tolist(),filled=True)
plt.show()
```

![](img/b901cac121f3ef121344c43ebcb162e0_227_0.png)

我们得到了一棵相当大且复杂的树。

让我们预测响应变量并生成一个混淆矩阵。

```python
from sklearn.metrics import
    ConfusionMatrixDisplay, confusion_matrix
y_pred = best_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

![](img/b901cac121f3ef121344c43ebcb162e0_228_0.png)

```python
# 分类报告
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.73 | 0.92 | 0.82 | 66 |
| 1 | 0.71 | 0.35 | 0.47 | 34 |
| accuracy | | | 0.73 | 100 |
| macro avg | 0.72 | 0.64 | 0.64 | 100 |
| weighted avg | 0.73 | 0.73 | 0.70 | 100 |

ROC曲线：

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = best_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr, tpr=tpr,
    roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[ ]: [<matplotlib.lines.Line2D at 0x7a52a5d0aa10>]

![](img/b901cac121f3ef121344c43ebcb162e0_229_0.png)

在这种情况下，近似质量实际上有所下降。总体来看，似乎最优的较小树是仅通过最大叶节点优化得到的结果，这导致了 `max_leaf_nodes = 8`。

## 示例（皮马人数据）

在这个例子中，让我们回到皮马人数据文件，预测二元变量标签。

加载文件并总结变量。

```python
import pandas as pd; import numpy as np
import matplotlib.pyplot as plt

url="https://raw.githubusercontent.com/leonkag/Statistics0/~/main/pima.csv"
mydata = pd.read_csv(url)
print('Data Frame dimensions: ',mydata.shape)
# print(mydata.head())
# mydata.describe()
```

Data Frame dimensions: (768, 10)

识别特征列、数值变量，并将数据分割为训练和测试子集。

```python
feature_cols = ['pregnant','glucose','bp',
    'skin','insulin','bmi','pedigree','age']
# 输入矩阵X的数值列：
list_numerical = ['glucose','bp','skin',
                  'insulin','bmi','pedigree','age'];

X = mydata[feature_cols] # 特征
y = mydata.label # 目标变量

# 将分类变量转换为虚拟变量。此处没有
# X = pd.get_dummies(X, columns = [],drop_first = True)

# 将X和y分割为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test =
    train_test_split(X, y, test_size=0.25, random_state=1)
```

首先，让我们构建一棵未剪枝的决策树。

```python
# 未剪枝的决策树
from sklearn.tree import DecisionTreeClassifier

ClassTreeModel = DecisionTreeClassifier(random_state=1)
ClassTreeModel.fit(X_train,y_train)
y_train_pred = ClassTreeModel.predict(X_train)
y_test_pred = ClassTreeModel.predict(X_test)
print("Accuracy on train dataset: {:.3f}".
      format(ClassTreeModel.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".
      format(ClassTreeModel.score(X_test, y_test)))
```

Accuracy on train dataset: 1.000
Accuracy on test dataset: 0.724

```python
# 可视化树
from sklearn.tree import plot_tree
plt.figure(figsize=(19,12))
classes = ['0','1']
plot_tree(ClassTreeModel,
          feature_names=X_train.columns.tolist(),
          class_names=classes,filled=True)
plt.show()
```

![](img/b901cac121f3ef121344c43ebcb162e0_231_0.png)

通常，上面的未剪枝树非常大，并且在训练数据集上具有完美的准确率，严重过拟合了数据。必须进行预剪枝。首先，让我们用 `max_leaf_nodes` 来调整它。

```python
maxleafvec = range(2,15,1)
train_error =[]
for j in maxleafvec:
    model1 = DecisionTreeClassifier(max_leaf_nodes=j)
    model1.fit(X_train, y_train)
    train_error.append(np.mean(y_train!=model1.predict(X_train)))

test_error = []
for j in maxleafvec:
    model2 = DecisionTreeClassifier(max_leaf_nodes=j)
    model2.fit(X_train, y_train)
    test_error.append(np.mean(y_test!=model2.predict(X_test)))

plt.plot(maxleafvec, train_error, label='Training error')
plt.plot(maxleafvec, test_error , label='Testing error')
plt.xlabel('Max Leaf')
plt.axvline(x=6, color='red', linestyle='--')
plt.ylabel('Mean squared error')
plt.title('Tuning Max Leaf')
plt.legend()
```

![](img/b901cac121f3ef121344c43ebcb162e0_232_0.png)

在 `max_leaf_nodes = 6` 时，测试误差开始增加，而训练误差始终持续下降。这是最优值的一个估计。让我们用这个最优值来评估树模型并可视化该树。

```python
# 预剪枝树。限制max_leaf_nodes
from sklearn.tree import DecisionTreeClassifier

ClassTreeModel =
    DecisionTreeClassifier(max_leaf_nodes=6, random_state=1)
ClassTreeModel.fit(X_train,y_train)
y_train_pred = ClassTreeModel.predict(X_train)
y_test_pred = ClassTreeModel.predict(X_test)
print("Accuracy on train dataset: {:.3f}".
      format(ClassTreeModel.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".
      format(ClassTreeModel.score(X_test, y_test)))
```

Accuracy on train dataset: 0.783
Accuracy on test dataset: 0.802

```python
# 可视化树
from sklearn.tree import plot_tree
plt.figure(figsize=(10,6))
plot_tree(ClassTreeModel,
          feature_names=X_train.columns.tolist(),
          class_names=classes,filled=True)
plt.show()
```

![](img/b901cac121f3ef121344c43ebcb162e0_233_0.png)

上面的树小得多，过拟合更少，并且如预期的那样，在测试集上的预测更好。特征的重要性如下所示。

```python
num_features = X_train.shape[1]
plt.barh(range(num_features),
         ClassTreeModel.feature_importances_,
         align='center')
plt.yticks(np.arange(num_features), X_train.columns)
plt.xlabel("Feature importance")
plt.ylabel("Feature")
```

[86]: Text(0, 0.5, 'Feature')

![](img/b901cac121f3ef121344c43ebcb162e0_234_0.png)

重要性图显示，葡萄糖和BMI是最重要的变量。

让我们预测响应变量并生成一个混淆矩阵。

```python
from sklearn.metrics import
        ConfusionMatrixDisplay, confusion_matrix
y_pred = ClassTreeModel.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

![](img/b901cac121f3ef121344c43ebcb162e0_235_0.png)

```python
# 分类报告
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.84 | 0.85 | 0.85 | 123 |
| 1 | 0.73 | 0.71 | 0.72 | 69 |
| accuracy | | | 0.80 | 192 |
| macro avg | 0.79 | 0.78 | 0.78 | 192 |
| weighted avg | 0.80 | 0.80 | 0.80 | 192 |

最后，我们生成一个ROC曲线。

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = ClassTreeModel.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr, tpr=tpr, roc_auc=roc_auc).plot()
```

plt.plot([0, 1], [0, 1], 'k-', lw=2)

[89]: [<matplotlib.lines.Line2D at 0x1415feb6b50>]

![](img/b901cac121f3ef121344c43ebcb162e0_236_0.png)

性能表现良好，与之前使用的其他方法非常相似。
接下来，让我们用 `max_depth` 来调优它。

```
[90]: max_depthvec = range(1,10,1)
train_error =[]
for j in max_depthvec:
    model1 = DecisionTreeClassifier(max_depth=j)
    model1.fit(X_train, y_train)
    train_error.append(np.mean(y_train!=model1.
    predict(X_train)))

test_error = []
for j in max_depthvec:
    model2 = DecisionTreeClassifier(max_depth=j)
    model2.fit(X_train, y_train)
    test_error.append(np.mean(y_test!=model2.predict(X_test)))

plt.plot(max_depthvec, train_error, label='Training error')
plt.plot(max_depthvec, test_error , label='Testing error')
plt.xlabel('Tree depth')
plt.axvline(x=4, color='red', linestyle='--')
plt.ylabel('Mean squared error')
plt.title('Tuning Max Depth')
plt.legend()
```

[90]: <matplotlib.legend.Legend at 0x1415d74f950>

![](img/b901cac121f3ef121344c43ebcb162e0_237_0.png)

在树深度 = 4 时，测试误差开始增加，而训练误差持续下降。这是对最优深度的估计。下面将研究具有此深度的模型。

```
# Pre-pruning the tree. Limit the max_depth
from sklearn.tree import DecisionTreeClassifier
ClassTreeModel = DecisionTreeClassifier(max_depth=4, random_state=1)
ClassTreeModel.fit(X_train,y_train)
y_train_pred = ClassTreeModel.predict(X_train)
y_test_pred = ClassTreeModel.predict(X_test)
print("Accuracy on train dataset: {:.3f}".
    format(ClassTreeModel.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".
    format(ClassTreeModel.score(X_test, y_test)))

# Visualizing the tree
from sklearn.tree import plot_tree
plt.figure(figsize=(19,12))
plot_tree(ClassTreeModel,
          feature_names=X_train.columns.tolist(),
          class_names=classes,filled=True)
plt.show()
```

训练集准确率：0.814
测试集准确率：0.792

![](img/b901cac121f3ef121344c43ebcb162e0_238_0.png)

我们得到了一棵稍大的树。让我们预测响应变量并生成混淆矩阵。

```
[92]: from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = ClassTreeModel.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

![](img/b901cac121f3ef121344c43ebcb162e0_239_0.png)

```
# classification report
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 0 | 0.83 | 0.85 | 0.84 | 123 |
| 1 | 0.72 | 0.70 | 0.71 | 69 |
| 准确率 | | | 0.79 | 192 |
| 宏平均 | 0.77 | 0.77 | 0.77 | 192 |
| 加权平均 | 0.79 | 0.79 | 0.79 | 192 |

最后，我们生成ROC曲线。

```
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = ClassTreeModel.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr, tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[94]: [<matplotlib.lines.Line2D at 0x1415cec5990>]

![](img/b901cac121f3ef121344c43ebcb162e0_240_0.png)

AUC实际上稍微差了一点。总体而言，结果相同。
再次，让我们使用网格搜索方法结合k折交叉验证来调优最大深度和每个叶子的最小样本数。

```
[95]: from sklearn.model_selection import GridSearchCV

model = DecisionTreeClassifier()

gs = GridSearchCV(model,param_grid =
        {'max_depth': range(2, 11),
         'min_samples_leaf': range(2, 11, 1)},
        cv=10, n_jobs=-1)
gs.fit(X_train, y_train)

print(gs.best_params_)
print(gs.best_score_)
print(gs.best_estimator_)
```

{'max_depth': 8, 'min_samples_leaf': 9}
0.7412885662431942
DecisionTreeClassifier(max_depth=8, min_samples_leaf=9)

现在，我们使用这些最优值获得最佳模型。

```
[96]: best_model = gs.best_estimator_
best_model.fit(X_train, y_train)

print('Error = ', np.mean(y_test
        != best_model.predict(X_test)))
print("Accuracy on train dataset: {:.3f}".
      format(best_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".
      format(best_model.score(X_test, y_test)))
```

误差 =  0.21354166666666666
训练集准确率：0.844
测试集准确率：0.786

```
[97]: # Visualizing the tree
plt.figure(figsize=(19,15))
plot_tree(best_model,feature_names=
          X_train.columns.tolist(),filled=True)
plt.show()
```

![](img/b901cac121f3ef121344c43ebcb162e0_241_0.png)

我们得到了一棵相当大且复杂的树。
让我们预测响应变量并生成混淆矩阵。

```
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = best_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

![](img/b901cac121f3ef121344c43ebcb162e0_242_0.png)

```
# classification report
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 0 | 0.82 | 0.86 | 0.84 | 123 |
| 1 | 0.73 | 0.65 | 0.69 | 69 |
| 准确率 | | | 0.79 | 192 |
| 宏平均 | 0.77 | 0.76 | 0.76 | 192 |
| 加权平均 | 0.78 | 0.79 | 0.78 | 192 |

ROC曲线如下图所示：

```
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = best_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr, tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[100]: [<matplotlib.lines.Line2D at 0x1416162d990>]

![](img/b901cac121f3ef121344c43ebcb162e0_243_0.png)

在这种情况下，近似质量实际上有所降低。总体来看，似乎最优的较小树是仅通过最大叶子节点优化得到的结果，这导致了 `max_leaf_nodes = 6`。

#### 4.4.3 代价-复杂度剪枝示例

我们使用了 `DecisionTreeClassifier` 的参数 `min_samples_leaf` 和 `max_depth`，通过预先限制树的生长（预剪枝）来防止树过拟合。另一方面，**代价-复杂度剪枝**使用代价参数 `ccp_alpha` 来代表代价-复杂度公式中的 $\alpha$

$$\sum_{j=1}^{L} \sum_{i \in R_j} (y_i - \bar{y}_{R_j})^2 + \alpha |T|$$

以惩罚那些没有充分减少第一项误差的较大树（|T| 是树 T 的终端节点（叶子）数量）。较大的 ccp_alpha 值会增加被剪枝的节点数量。在此，我们研究 ccp_alpha 对树正则化的影响。

在这个例子中，让我们回到预测二元变量标签的 Pima Indian 数据文件。

加载文件并总结变量。

```
[101]: import pandas as pd; import numpy as np
import matplotlib.pyplot as plt

url="https://raw.githubusercontent.com/leonkag/Statistics0/~/main/pima.csv"
mydata = pd.read_csv(url)
print('Data Frame dimensions: ',mydata.shape)
# print(mydata.head())
```

数据框维度：(768, 10)

识别特征列和数值变量，并将数据划分为训练和测试子集。

```
[102]: feature_cols = ['pregnant','glucose','bp',
                    'skin','insulin','bmi','pedigree','age']
#numerical columns for input matrix X:
list_numerical = ['glucose','bp','skin',
                  'insulin','bmi','pedigree','age'];

X = mydata[feature_cols] # Features
y = mydata.label # Target variable

# Categorical variables into dummy variables. Here none
# X = pd.get_dummies(X, columns = [],drop_first = True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test =
    train_test_split(X, y, test_size=0.25, random_state=1)
```

接下来，我们使用 sklearn 的 cost_complexity_pruning_path 及相关代码。最小代价-复杂度剪枝递归地找到具有“最弱链接”的节点并首先剪除。cost_complexity_pruning_path 返回有效 alpha 值以及每个剪枝过程的步骤。如果我们增加alpha，会进行更多的剪枝，从而增加叶子的总不纯度。

```python
from sklearn.tree import DecisionTreeClassifier

clf = DecisionTreeClassifier(random_state=0)
path = clf.cost_complexity_pruning_path(X_train, y_train)
ccp_alphas, impurities = path.ccp_alphas, path.impurities

clfs = []
for ccp_alpha in ccp_alphas:
    clf = DecisionTreeClassifier(random_state=0, ccp_alpha=ccp_alpha)
    clf.fit(X_train, y_train)
    clfs.append(clf)

# 移除最大有效alpha - 平凡的单节点树。
clfs = clfs[:-1]
ccp_alphas = ccp_alphas[:-1]
```

```python
train_scores = [clf.score(X_train, y_train) for clf in clfs]
test_scores = [clf.score(X_test, y_test) for clf in clfs]

fig, ax = plt.subplots()
ax.set_xlabel("alpha")
ax.set_ylabel("accuracy")
ax.set_title("Accuracy vs alpha")
ax.plot(ccp_alphas, train_scores, marker="o",
        label="train", drawstyle="steps-post")
ax.plot(ccp_alphas, test_scores, marker="o",
        label="test", drawstyle="steps-post")
ax.legend()
plt.show()
```

## 准确率与alpha的关系

![](img/b901cac121f3ef121344c43ebcb162e0_246_0.png)

随着alpha的增加，树被剪枝得更多，从而创建出泛化能力更好的决策树。根据测试集的准确率，ccp_alpha=0.0080使测试准确率最大化。

```python
clf = DecisionTreeClassifier(random_state=0, ccp_alpha=0.0080)
clf.fit(X_train, y_train)
```

DecisionTreeClassifier(ccp_alpha=0.008, random_state=0)

现在，我们使用最优值来获得最佳模型。

```python
# ccp_alpha是从上面的图中设定的！！！
best_model = DecisionTreeClassifier(random_state=0, ccp_alpha=0.0080)
best_model.fit(X_train, y_train)

print('Error = ', np.mean(y_test !=
    best_model.predict(X_test)))
print("Accuracy on train dataset: {:.3f}".
    format(best_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".
    format(best_model.score(X_test, y_test)))
```

Error =  0.19791666666666666
Accuracy on train dataset: 0.788
Accuracy on test dataset: 0.802

```python
# 可视化树
from sklearn.tree import plot_tree

plt.figure(figsize=(19,15))
plot_tree(best_model, feature_names=X_train.columns.tolist(), filled=True)
plt.show()
```

![](img/b901cac121f3ef121344c43ebcb162e0_247_0.png)

我们得到了一棵紧凑且易于管理的树。

让我们预测响应变量并生成混淆矩阵。

```python
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = best_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

![](img/b901cac121f3ef121344c43ebcb162e0_248_0.png)

更多细节在下面的分类报告中给出。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 0 | 0.84 | 0.85 | 0.85 | 123 |
| 1 | 0.73 | 0.71 | 0.72 | 69 |
| 准确率 | | | 0.80 | 192 |
| 宏平均 | 0.79 | 0.78 | 0.78 | 192 |
| 加权平均 | 0.80 | 0.80 | 0.80 | 192 |

ROC曲线：

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = best_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
    tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[110]: [<matplotlib.lines.Line2D at 0x14160905990>]

![](img/b901cac121f3ef121344c43ebcb162e0_249_0.png)

我们再次得到了相当不错的ROC曲线，略优于我们之前使用的逻辑回归和其他方法。

### 4.5 集成方法

首先，让我们讨论各种树方法的优缺点。用于回归和分类的决策树易于解释和可视化，因为它们反映了人类的决策过程。不幸的是，决策树通常不具备先前所见方法的预测能力。它们也往往非常不稳健——数据的微小变化可能导致树的巨大变化。然而，通过聚合许多决策树（**集成方法——装袋、随机森林和提升**），预测能力可以显著提高。

#### 4.5.1 装袋

到目前为止讨论的基本决策树具有高方差（不稳健）。自助聚合是一种减少任何方法方差的通用程序。它对决策树特别有用。该方法的本质就是取平均值。考虑一组$n$个独立观测值$X_1, \dots, X_n$，每个的方差为$\sigma^2$。其均值的方差为$\frac{\sigma^2}{n}$，因此取平均可以减少方差。因此，似乎我们应该获取许多训练集，为每个训练集构建一个预测模型，然后对结果预测取平均。然而，假设拥有许多训练集是不切实际的。相反，我们从单个训练数据集中**有放回地**重复抽样——**自助法**，为每个样本创建一个模型，然后对所有预测取平均。这被称为**装袋**。

要将装袋应用于回归树，选择一定数量的随机自助训练集，为每个这样的集构建一个标准回归树（深树，不剪枝），并对结果预测取平均。每棵单独的树具有高方差但低偏差，然而，取平均将减少方差。使用大量树（数百甚至数千棵）的装袋可以显著提高准确性。对于分类问题，装袋使用多数规则（众数）而不是取平均。

虽然装袋提高了准确性，但对数百棵树取平均很难解释。我们失去了决策树模型最吸引人的特征之一——可解释的树图。然而，可以使用RSS（用于装袋回归树）或基尼指数（用于装袋分类树）获得每个预测变量重要性的总体摘要。对于回归树，记录由于在给定预测变量上进行分割而导致的总$RSS$减少量，并在所有自助树上取平均。然后，重要性条形图按这些数量的降序排列预测变量。较大的值表示重要的预测变量。类似地，对于分类树，记录由于在给定预测变量上进行分割而导致的基尼指数减少量，并在所有树上取平均。

#### 4.5.2 随机森林

随机森林通过**去相关**树来增强装袋方法。与装袋类似，使用自助训练样本构建多个决策树。然而，与装袋不同的是，在每次分割时，仅从完整的$p$个预测变量中随机选择$m$个预测变量的子集作为潜在的分割候选。此选择过程在每次分割时重复，$m$的选择远小于$p$，通常设置为$m \approx \sqrt{p}$。

这种方法背后的动机是防止单个主导预测变量持续影响大多数树的顶部分割。如果一个强预测变量总是首先被选中，那么装袋树将变得高度相似，导致它们之间存在强相关性。由于对高度相关的模型取平均并不能显著减少方差，装袋的优势就会减弱。通过在每次分割时仅随机选择$m \approx \sqrt{p} \ll p$个预测变量，随机森林确保其他重要预测变量有更大的机会做出贡献，从而减少树之间的相关性。这个过程最终降低了最终平均预测的方差，使模型更加稳健，特别是在具有高度相关预测变量的数据集（例如，生物学研究中的基因表达数据）中。

#### 4.5.3 提升

提升是增强决策树预测性能的有效技术。与装袋类似，它是一种灵活的方法，可以应用于树方法之外的各种模型。虽然装袋使用其自身的随机自助样本独立地构建每棵树，但提升采取不同的方法。它不依赖于自助抽样；相反，它按顺序构建树，其中每棵树都受到先前生长的树的性能的影响。每棵新树都在原始数据集的修改版本上进行训练，结合了从早期模型中获得的见解。

与装袋一样，提升聚合了大量的决策树。然而，与可能过拟合的单棵深树不同，提升是增量地构建模型，一次添加只有几个节点的小树。提升不是将每棵新树直接拟合到响应变量$Y$，而是将其拟合到残差——实际值与预测值之间的差异。然后将这棵树纳入模型，进一步细化残差。通常，这些树保持较小，只有几个终端节点，由算法中的参数$d$控制。这个迭代过程允许模型在初始预测较弱（即残差较大）的区域改进其性能。此外，引入了一个收缩参数$\lambda$来减慢学习过程。这有助于模型吸收更多样化的树，最终更有效地减少残差误差。

提升中有三个关键的调优参数：

1.  $B$ – 树的数量。如果使用过多的树，提升可能会过拟合（与装袋和随机森林不同）。需要使用交叉验证来选择最优的$B$。
2.  $\lambda$ – 收缩参数。它控制算法的学习率。通常在0.001到0.01之间变化。
3.  $d$ – 每棵树中的分割数。它决定了复杂度。如果设置为1，每棵树都是单个分割（树桩）——可加模型。通常，$d$是提升模型的交互深度。

#### 4.5.4 回归的集成方法示例

让我们首先回到之前使用过的 HELPrct 物质滥用者数据集上的回归树示例。抑郁评分 `cesd` 再次作为我们的响应变量。

首先，上传数据文件并选择预测变量。

```python
# load dataset
import numpy as np; import pandas as pd;
import matplotlib.pyplot as plt;
from sklearn.model_selection import train_test_split

url="https://raw.githubusercontent.com/leonkag/Statistics0/\n    --main/HELPrct.csv"
mydata = pd.read_csv(url)    # save as mydata file
print('Data Frame dimensions: ',mydata.shape)
```

Data Frame dimensions: (453, 31)

接下来，我们识别特征列和数值变量，并将数据划分为训练集和测试集。集成方法与常规树方法类似，不需要对数值数据进行缩放。

```python
feature_cols = ['age','mcs','pcs','pss_fr',
                'homeless','substance','sex']

X = mydata[feature_cols] # Features
y = mydata.cesd # Target variable

# Categorical variables into dummy variables:
X = pd.get_dummies(X, columns =
    ['homeless','substance','sex'],drop_first = True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \n    train_test_split(X, y, test_size=0.25, random_state=1)
```

导入相关包。

```python
from sklearn.model_selection \n        import train_test_split, cross_val_score
from sklearn.tree import \n        DecisionTreeRegressor, DecisionTreeClassifier
from sklearn.ensemble import \n        BaggingClassifier, RandomForestClassifier, \
        BaggingRegressor, RandomForestRegressor, \
        GradientBoostingRegressor
from sklearn.metrics import \n    mean_squared_error as mse
from sklearn.metrics import \n    confusion_matrix, classification_report
```

让我们从 Bagging 方法开始。请注意，使用所有特征的随机森林（Random Forest）实际上就是 Bagging，因此没有单独的 Bagging 方法；我们只需运行随机森林方法，并将 `max_features` 设置为 1.0（100% – 考虑所有特征）。

```python
# Bagging: max_features=numpredictors.
ensamble_model = \n    RandomForestRegressor(max_features=1.0, random_state=1)
ensamble_model.fit(X_train, y_train)
```

RandomForestRegressor(random_state=1)

```python
y_pred = ensamble_model.predict(X_test)
print('mean squared test error = ', mse(y_test,y_pred))
```

mean squared test error = 79.2538456140351

我们可以通过考虑不同的 `max_depth` 参数网格来尝试优化上述 Bagging 算法。

```python
# Initialize
rf = RandomForestRegressor(max_features=1.0, random_state=1)

param_grid = {'max_depth': range(2,5,1)}
from sklearn.model_selection import GridSearchCV
grid_rf = GridSearchCV(rf, param_grid, cv=10)
grid_rf.fit(X_train, y_train)

print('grid_rf.best_params_ = ', grid_rf.best_params_)
print('grid_rf.best_score_ = ', grid_rf.best_score_)
print('grid_rf.best_estimator_ = ', grid_rf.best_estimator_)

best_model = grid_rf.best_estimator_
best_model.fit(X_train, y_train)

y_pred = best_model.predict(X_test)

print('mse = ', mse(y_test,y_pred))
print("Accuracy on train dataset: {:.3f}". \
      format(best_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}". \
      format(best_model.score(X_test, y_test)))
```

grid_rf.best_params_ = {'max_depth': 3}
grid_rf.best_score_ = 0.4080379451375088
grid_rf.best_estimator_ = RandomForestRegressor(max_depth=3, random_state=1)
mse = 76.16394841043903
Accuracy on train dataset: 0.567
Accuracy on test dataset: 0.521

```python
[117]: Importance = pd.DataFrame({'Importance': \n      best_model.feature_importances_*100}, index=X.columns)
Importance.sort_values('Importance',
      axis=0, ascending=True).plot(kind='barh', color='r', )
plt.xlabel('Variable Importance')
plt.gca().legend_ = None
```

![](img/b901cac121f3ef121344c43ebcb162e0_254_0.png)

当 `max_depth` 为 3 时，我们获得了略好的均方误差（mse）。重要性图显示，`mcs` 是最重要的变量，其次是 `pcs` 等。

接下来，让我们考虑随机森林算法。
首先，我们计算特征数量的平方根并四舍五入，用作 `max_features`。

```python
[118]: np.sqrt(X_train.shape[1])
```

[118]: 2.8284271247461903

```python
# Random forest with 3 features.
ensamble_model = RandomForestRegressor \n    (max_features=3, random_state=1)
ensamble_model.fit(X_train, y_train)
```

[119]: RandomForestRegressor(max_features=3, random_state=1)

```python
y_pred = ensamble_model.predict(X_test)
print('mean squared test error = ', mse(y_test,y_pred))
```

mean squared test error = 80.09219736842104

结果实际上略差。
让我们对随机森林的特征数量和树深度进行网格优化。

```python
# Initialize
rf = RandomForestRegressor(random_state=1)

param_grid = { 'max_features': range(2,X_train.shape[1],1),
               'max_depth': range(2,5,1)}
from sklearn.model_selection import GridSearchCV
grid_rf = GridSearchCV(rf, param_grid, cv=10)
grid_rf.fit(X_train, y_train)

print('grid_rf.best_params_ = ', grid_rf.best_params_)
print('grid_rf.best_score_ = ', grid_rf.best_score_)
print('grid_rf.best_estimator_ = ', grid_rf.best_estimator_)

best_model = grid_rf.best_estimator_
best_model.fit(X_train, y_train)

y_pred = best_model.predict(X_test)

print('mse = ', mse(y_test,y_pred))
print("Accuracy on train dataset: {:.3f}". \
      format(best_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}". \
      format(best_model.score(X_test, y_test)))
```

grid_rf.best_params_ = {'max_depth': 4, 'max_features': 7}
grid_rf.best_score_ = 0.4090956470653341
grid_rf.best_estimator_ = RandomForestRegressor(max_depth=4,
max_features=7,
random_state=1)
mse = 75.24020690191306
Accuracy on train dataset: 0.629
Accuracy on test dataset: 0.527

```python
[122]: Importance = pd.DataFrame({'Importance':
    best_model.feature_importances_*100}, index=X.columns)
Importance.sort_values('Importance',
    axis=0, ascending=True).plot(kind='barh', color='r', )
plt.xlabel('Variable Importance')
plt.gca().legend_ = None
```

![](img/b901cac121f3ef121344c43ebcb162e0_256_0.png)

结果如预期那样更好。然而，最优的特征数量是全部 7 个！

最后，让我们将 Boosting 算法应用于我们的问题。

```python
[123]: # Boosting with default parameters
ensamble_model = GradientBoostingRegressor(random_state=1)
ensamble_model.fit(X_train, y_train)
```

[123]: GradientBoostingRegressor(random_state=1)

```python
[124]: y_pred = ensamble_model.predict(X_test)
print('mean squared test error = ', mse(y_test,y_pred))
print("Accuracy on train dataset: {:.3f}". \
    format(ensamble_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}". \
    format(ensamble_model.score(X_test, y_test)))
```

mean squared test error = 76.82663814949842
Accuracy on train dataset: 0.809
Accuracy on test dataset: 0.517

使用默认参数的 Boosting 算法已经给出了不错的结果。我们可以尝试进一步优化它。与之前的示例不同，我们将调整 Boosting 特有的参数 **learning_rate**（每棵树贡献的收缩率）和 **n_estimators**（要执行的 Boosting 阶段数）。

```python
[125]: # Initialize
br = GradientBoostingRegressor(random_state=1)

param_grid = {'learning_rate': [0.005, 0.01, 0.05, 0.1],
              'n_estimators': [25, 50, 100]}
from sklearn.model_selection import GridSearchCV
grid_br = GridSearchCV(br, param_grid, cv=10)
grid_br.fit(X_train, y_train)

print('grid_br.best_params_ = ', grid_br.best_params_)
print('grid_br.best_score_ = ', grid_br.best_score_)
print('grid_br.best_estimator_ = ', grid_br.best_estimator_)

best_model = grid_br.best_estimator_
best_model.fit(X_train, y_train)

y_pred = best_model.predict(X_test)

print('mse = ', mse(y_test,y_pred))
print("Accuracy on train dataset: {:.3f}". \
      format(best_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}". \
      format(best_model.score(X_test, y_test)))
```

grid_br.best_params_ = {'learning_rate': 0.05, 'n_estimators': 50}
grid_br.best_score_ = 0.4037752073894906
grid_br.best_estimator_ = GradientBoostingRegressor(learning_rate=0.05,
n_estimators=50, random_state=1)
mse = 79.47607189801201
Accuracy on train dataset: 0.626
Accuracy on test dataset: 0.500

令人惊讶的是，优化后的结果实际上比默认应用Boosting算法的效果还要稍差一些。

```python
Importance = pd.DataFrame({'Importance': best_model.feature_importances_*100}, index=X.columns)
Importance.sort_values('Importance', axis=0, ascending=True).plot(kind='barh', color='r')
plt.xlabel('Variable Importance')
plt.gca().legend_ = None
```

![](img/b901cac121f3ef121344c43ebcb162e0_258_0.png)

如上图所示，对于这个数据集，Bagging在*MSE*方面与具有最佳参数的剪枝树相当，但优化后的随机森林表现稍好一些。在这个例子中，优化后的Boosting表现比优化后的Bagging或随机森林都要稍差一些。

#### 4.5.5 分类集成方法示例

在这个例子中，让我们回到Pima印第安人数据文件，预测二元变量标签。

加载文件并总结变量。

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

url = "https://raw.githubusercontent.com/leonkag/Statistics0/main/pima.csv"
mydata = pd.read_csv(url)
print('Data Frame dimensions: ', mydata.shape)
```

Data Frame dimensions: (768, 10)

接下来，我们识别特征列和数值变量，并将数据划分为训练集和测试集。

```python
feature_cols = ['pregnant', 'glucose', 'bp', 'skin',
                'insulin', 'bmi', 'pedigree', 'age']
# numerical columns for input matrix X:
list_numerical = ['glucose', 'bp', 'skin', 'insulin',
                  'bmi', 'pedigree', 'age']

X = mydata[feature_cols]  # Feature variables
y = mydata.label  # Target variable

# Categorical variables into dummy variables. Here none
# X = pd.get_dummies(X, columns=[], drop_first=True)

# split X and y into training and testing sets
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=1)
```

导入包。

```python
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.tree import DecisionTreeRegressor, DecisionTreeClassifier
from sklearn.ensemble import BaggingClassifier, RandomForestClassifier, BaggingRegressor, RandomForestRegressor, GradientBoostingRegressor, GradientBoostingClassifier
from sklearn.metrics import mean_squared_error as mse
from sklearn.metrics import confusion_matrix, classification_report
```

让我们从Bagging方法开始，正如我们之前提到的，它只是使用所有特征的随机森林。注意，我们需要将适用于连续响应的均方误差更改为适用于二元响应的误分类比例。

```python
# Bagging: max_features=numpredictors.
ensamble_model = RandomForestClassifier(max_features=1.0, random_state=1)
ensamble_model.fit(X_train, y_train)
```

[130]: RandomForestClassifier(max_features=1.0, random_state=1)

```python
y_pred = ensamble_model.predict(X_test)
print('test error = ', np.mean(y_test != y_pred))
print("Accuracy on train dataset: {:.3f}".format(ensamble_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".format(ensamble_model.score(X_test, y_test)))
```

test error = 0.20833333333333334
Accuracy on train dataset: 1.000
Accuracy on test dataset: 0.792

对于二元预测器，我们还计算ROC曲线。

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = ensamble_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:, 1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr, tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[132]: [<matplotlib.lines.Line2D at 0x141613de4d0>]

![](img/b901cac121f3ef121344c43ebcb162e0_260_0.png)

得到的ROC曲线很好，但并不比之前的方法更好。我们可以尝试通过考虑不同的`max_depth`参数网格来优化上述bagging算法。

```python
# Initialize
rf = RandomForestClassifier(max_features=1.0, random_state=1)

param_grid = {'max_depth': range(2, 6, 1)}
from sklearn.model_selection import GridSearchCV
grid_rf = GridSearchCV(rf, param_grid, cv=10)
grid_rf.fit(X_train, y_train)

print('grid_rf.best_params_ = ', grid_rf.best_params_)
print('grid_rf.best_score_ = ', grid_rf.best_score_)
print('grid_rf.best_estimator_ = ', grid_rf.best_estimator_)

best_model = grid_rf.best_estimator_
best_model.fit(X_train, y_train)

y_pred = best_model.predict(X_test)

print('test error = ', np.mean(y_test != y_pred))
print('Accuracy on train dataset: {:.3f}'.format(best_model.score(X_train, y_train)))
print('Accuracy on test dataset: {:.3f}'.format(best_model.score(X_test, y_test)))
```

grid_rf.best_params_ = {'max_depth': 4}
grid_rf.best_score_ = 0.7568058076225046
grid_rf.best_estimator_ = RandomForestClassifier(max_depth=4, max_features=1.0, random_state=1)
test error = 0.21875
Accuracy on train dataset: 0.837
Accuracy on test dataset: 0.781

```python
Importance = pd.DataFrame({'Importance': best_model.feature_importances_*100}, index=X.columns)
Importance.sort_values('Importance', axis=0, ascending=True).plot(kind='barh', color='r')
plt.xlabel('Variable Importance')
plt.gca().legend_ = None
```

![](img/b901cac121f3ef121344c43ebcb162e0_262_0.png)

使用最优的`max_depth = 4`，我们得到了稍差的测试误差。重要性图显示`glucose`是最重要的变量，其次是`bmi`等。

对于二元预测器，可以如下计算混淆矩阵：

```python
best_model.fit(X_train, y_train)
print("Test set score: {:.2f}".format(best_model.score(X_test, y_test)))
# .score = coefficient of determination for prediction.

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = best_model.predict(X_test)
cm = confusion_matrix(y_test.values, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

Test set score: 0.78

![](img/b901cac121f3ef121344c43ebcb162e0_263_0.png)

更多细节在下面的分类报告中给出。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.80 | 0.87 | 0.84 | 123 |
| 1 | 0.73 | 0.62 | 0.67 | 69 |
| accuracy | | | 0.78 | 192 |
| macro avg | 0.77 | 0.75 | 0.75 | 192 |
| weighted avg | 0.78 | 0.78 | 0.78 | 192 |

ROC曲线和AUC计算如下：

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = best_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:, 1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
                             tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[137]: [<matplotlib.lines.Line2D at 0x141613e2e90>]

![](img/b901cac121f3ef121344c43ebcb162e0_264_0.png)

ROC曲线和AUC改善到了我们目前所见的最佳水平。

接下来，让我们考虑随机森林算法。首先，找到特征数量的平方根并四舍五入，用作`max_features`。

```python
np.sqrt(X_train.shape[1])
```

[138]: 2.8284271247461903

```python
# Random Forest
ensamble_model = RandomForestClassifier(max_features=3, random_state=1)
ensamble_model.fit(X_train, y_train)
```

[139]: RandomForestClassifier(max_features=3, random_state=1)

```python
y_pred = ensamble_model.predict(X_test)
print('test error = ', np.mean(y_test != y_pred))
print("Accuracy on train dataset: {:.3f}".format(ensamble_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".format(ensamble_model.score(X_test, y_test)))
```

test error = 0.20833333333333334
Accuracy on train dataset: 1.000
Accuracy on test dataset: 0.792

这种情况下的ROC曲线和AUC是：

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = ensamble_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:, 1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
                             tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[142]: [<matplotlib.lines.Line2D at 0x1416177e4d0>]

![](img/b901cac121f3ef121344c43ebcb162e0_265_0.png)

未经优化时，AUC与Bagging相似。

让我们对随机森林在特征数量和树深度上进行网格优化。

## 集成方法

```python
# Initialize
rf = RandomForestClassifier(random_state=1)

param_grid = { 'max_features': range(2,X_train.shape[1],1),
               'max_depth': range(2,6,1)}
from sklearn.model_selection import GridSearchCV
grid_rf = GridSearchCV(rf, param_grid, cv=10)
grid_rf.fit(X_train, y_train)

print('grid_rf.best_params_ = ', grid_rf.best_params_)
print('grid_rf.best_score_ = ', grid_rf.best_score_)
print('grid_rf.best_estimator_ = ', grid_rf.best_estimator_)

best_model = grid_rf.best_estimator_
best_model.fit(X_train, y_train)

y_pred = best_model.predict(X_test)

print('test error = ', np.mean(y_test != y_pred))
print('Accuracy on train dataset: {:.3f}'.format(best_model.score(X_train, y_train)))
print('Accuracy on test dataset: {:.3f}'.format(best_model.score(X_test, y_test)))
```

grid_rf.best_params_ = {'max_depth': 4, 'max_features': 6}
grid_rf.best_score_ = 0.7638233514821537
grid_rf.best_estimator_ = RandomForestClassifier(max_depth=4, max_features=6, random_state=1)
test error = 0.21875
Accuracy on train dataset: 0.833
Accuracy on test dataset: 0.781

再次，测试数据集上的准确率略低于默认方法。

```python
Importance = pd.DataFrame({'Importance':best_model.feature_importances_*100}, index=X.columns)
Importance.sort_values('Importance', axis=0, ascending=True).plot(kind='barh', color='r', )
plt.xlabel('Variable Importance')
plt.gca().legend_ = None
```

![](img/b901cac121f3ef121344c43ebcb162e0_267_0.png)

让我们再次查看混淆矩阵。

```python
best_model.fit(X_train,y_train)
print("Test set score: {:.2f}".format(best_model.score(X_test, y_test)))
# score gives the coefficient of determination

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = best_model.predict(X_test)
cm = confusion_matrix(y_test.values, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

Test set score: 0.78

![](img/b901cac121f3ef121344c43ebcb162e0_268_0.png)

分类报告如下所示。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.80 | 0.89 | 0.84 | 123 |
| 1 | 0.75 | 0.59 | 0.66 | 69 |
| accuracy | | | 0.78 | 192 |
| macro avg | 0.77 | 0.74 | 0.75 | 192 |
| weighted avg | 0.78 | 0.78 | 0.77 | 192 |

再次，下面计算了ROC曲线和AUC。AUC实际上略好一些。

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = best_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
                            tpr=tpr, roc_auc=roc_auc).plot()

plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[<matplotlib.lines.Line2D at 0x141615764d0>]

![](img/b901cac121f3ef121344c43ebcb162e0_269_0.png)

得到的ROC曲线比优化后的Bagging略差，但仍然是最佳之一。

最后，让我们将Boosting算法应用于我们的问题。

```python
# Boosting
ensamble_model = GradientBoostingClassifier(random_state=1)  # default parameters
ensamble_model.fit(X_train, y_train)
```

[149]: GradientBoostingClassifier(random_state=1)

```python
y_pred = ensamble_model.predict(X_test)
print('test error = ', np.mean(y_test != y_pred))
print("Accuracy on train dataset: {:.3f}".format(ensamble_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".format(ensamble_model.score(X_test, y_test)))
```

test error = 0.21354166666666666
Accuracy on train dataset: 0.927
Accuracy on test dataset: 0.786

这一次，默认参数给出了略高的测试误差。让我们计算ROC曲线。AUC相似。

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = ensamble_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
                             tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[<matplotlib.lines.Line2D at 0x1416173e4d0>]

![](img/b901cac121f3ef121344c43ebcb162e0_270_0.png)

使用默认参数的Boosting算法给出了相似的结果。我们可以尝试进一步优化它。

```python
# Initialize
br = GradientBoostingClassifier(random_state=1)

param_grid = {'learning_rate': [0.005, 0.01, 0.05, 0.1],
              'n_estimators': [25, 50, 100]}
from sklearn.model_selection import GridSearchCV
grid_br = GridSearchCV(br, param_grid, cv=10)
grid_br.fit(X_train, y_train)

print('grid_br.best_params_ = ', grid_br.best_params_)
print('grid_br.best_score_ = ', grid_br.best_score_)
print('grid_br.best_estimator_ = ', grid_br.best_estimator_)

best_model = grid_br.best_estimator_
best_model.fit(X_train, y_train)

y_pred = best_model.predict(X_test)

print('test error = ', np.mean(y_test != y_pred))
print("Accuracy on train dataset: {:.3f}".format(best_model.score(X_train, y_train)))
print("Accuracy on test dataset: {:.3f}".format(best_model.score(X_test, y_test)))
```

grid_br.best_params_ = {'learning_rate': 0.05, 'n_estimators': 100}
grid_br.best_score_ = 0.7674228675136116
grid_br.best_estimator_ = GradientBoostingClassifier(learning_rate=0.05, random_state=1)
test error = 0.21354166666666666
Accuracy on train dataset: 0.882
Accuracy on test dataset: 0.786
优化后的结果在测试误差方面与默认值相同。

```python
Importance = pd.DataFrame({'Importance':best_model.feature_importances_*100}, index=X.columns)
Importance.sort_values('Importance', axis=0, ascending=True).plot(kind='barh', color='r', )
plt.xlabel('Variable Importance')
plt.gca().legend_ = None
```

![](img/b901cac121f3ef121344c43ebcb162e0_272_0.png)

再次，观察混淆矩阵。

```python
best_model.fit(X_train,y_train)
print("Test set score: {:.2f}".format(best_model.score(X_test, y_test)))
# score gives the prediction coefficient of determination

from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix
y_pred = best_model.predict(X_test)
cm = confusion_matrix(y_test.values, y_pred)
cm_display = ConfusionMatrixDisplay(cm).plot()
```

Test set score: 0.79

![](img/b901cac121f3ef121344c43ebcb162e0_273_0.png)

下面的分类报告提供了更多细节。

```python
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.82 | 0.86 | 0.84 | 123 |
| 1 | 0.73 | 0.65 | 0.69 | 69 |
| accuracy | | | 0.79 | 192 |
| macro avg | 0.77 | 0.76 | 0.76 | 192 |
| weighted avg | 0.78 | 0.79 | 0.78 | 192 |

下面的ROC曲线同样非常好。

```python
from sklearn.metrics import RocCurveDisplay, roc_curve
from sklearn import metrics
y_score = best_model.predict_proba(X_test)
fpr, tpr, _ = roc_curve(y_test, y_score[:,1])
roc_auc = metrics.auc(fpr, tpr)
roc_display = RocCurveDisplay(fpr=fpr,
                              tpr=tpr, roc_auc=roc_auc).plot()
plt.plot([0, 1], [0, 1], 'k-', lw=2)
```

[<matplotlib.lines.Line2D at 0x1415cf92e90>]

![](img/b901cac121f3ef121344c43ebcb162e0_274_0.png)

我们为所有集成方法获得了非常相似的性能。

## 5 无监督模型（主成分与聚类）

我们在前面章节中考虑的所有模型（回归、knn、逻辑回归、非线性、树等）都有多个预测变量（输入）和一个在$n$个观测值上测量的*响应变量*（输出）。目标是预测响应变量。这类模型被称为**监督**模型。在**无监督**模型中，有输入但**没有监督输出**。目标是研究数据本身的关系和结构。也许数据具有有意义的子组（聚类）等。无监督模型通常作为*探索性数据分析*的一部分使用。分析没有明确的目标，并且无法进行交叉验证，因为没有东西可以与之验证。例如，在线零售商可能希望识别具有相似浏览和购买历史的购物者群体（聚类），以使广告更有效。搜索引擎可以根据用户的点击历史识别聚类，向他们展示可能感兴趣的信息。医学研究人员经常尝试创建与某些状况相关的基因聚类等。

### 5.1 主成分

主成分方法允许用一组更小的、不相关的、能解释原始数据集中大部分变异性的主成分变量来总结具有许多可能相关变量的数据。主成分方法识别特征空间中的高变异性方向。

假设我们有$n$个观测值在$p$个特征上，$x_1, x_2, ..., x_p$。为了探索这些数据，我们可能想从二维散点图开始，但这样的散点图有$\binom{p}{2} = \frac{p(p-1)}{2}$个，即使对于$p = 7$个特征，也有21个散点图。主成分方法找到数据的低维表示，以捕捉数据中的大部分变异。通常，仅两个主成分就能捕捉大量信息，并提供信息丰富的二维可视化。

要找到主成分，首先必须将特征 $x_1, x_2, ..., x_p$ 中心化，使其均值为0。第一个主成分是特征的归一化线性组合：

$$z_{i1} = a_{11}x_{i1} + a_{21}x_{i2} + ... + a_{p1}x_{ip}, \quad i = 1..n \qquad \sum_{k=1}^{p} a_{k1}^2 = 1$$

该组合具有最大的方差 $\sum_{i=1}^{n} z_{i1}^2$（特征 $x_k$ 已被归一化为均值0，因此 $z$ 的均值也为0）。包含条目 $a_{11}, a_{21}, ..., a_{p1}$ 的列向量是第一个主成分载荷向量。$z_{11}, ..., z_{n1}$ 被称为第一个主成分的得分。主成分通过线性代数中的奇异值分解（SVD）方法求得。这第一个主成分给出了特征空间中的一个方向，数据沿该方向变化最大。将数据点 $x_1, ..., x_n$ 投影到该方向上，即可得到主成分得分 $z_{11}, ..., z_{n1}$。

第二个主成分是特征的线性组合，它在所有与第一个主成分**不相关**（垂直）的线性组合中具有最大方差。第二个主成分得分必须满足：

$$z_{i2} = a_{12}x_{i2} + a_{22}x_{i2} + ... + a_{p2}x_{ip}, \quad i = 1..n \qquad \sum_{k=1}^{p} a_{k2}^2 = 1$$

其中，包含 $a_{12}, a_{21}, ..., a_{p2}$ 的列向量是第二个主成分载荷向量。在线性代数中可以证明，将第二个主成分 $z_2$ 约束为与 $z_1$ 不相关，会导致载荷向量 $\mathbf{a}_2$ 与载荷向量 $\mathbf{a}_1$ 垂直。前两个主成分在下图中进行了说明。该算法继续寻找与前两个主成分不相关的第三个主成分（$\mathbf{a}_3$ 将同时垂直于 $\mathbf{a}_1$ 和 $\mathbf{a}_2$），依此类推。

一旦计算出主成分，就可以将原始数据投影到由 $\mathbf{a}_1, \mathbf{a}_2$ 等张成的子空间上，以研究数据的低维视图。前两个主成分得分向量给出了观测值在由PC1和PC2张成的平面上的投影坐标。该平面上的方差被最大化。下图展示了这一过程。

```python
import requests; from io import BytesIO;
from PIL import Image
url = 'https://raw.githubusercontent.com/leonkag/Statistics0/\n    -main/PrincipalComponents.JPG'
page = requests.get(url);
img = Image.open(BytesIO(page.content));
img    #img.resize((400, 400))
```

![](img/b901cac121f3ef121344c43ebcb162e0_277_0.png)

## 示例

例如，考虑一个经典的 `mtcars` 数据文件。这是一个在几乎所有资源中都使用的标准示例，但我们需要一个带有描述性行名（此处为汽车）的小例子来首先说明基本思想。有11个变量，但其中两个 `vs` 和 `am` 是分类变量（因子），因此必须移除它们，因为PCA仅适用于数值变量。

```python
import pandas as pd; import numpy as np
import matplotlib as mpl
import matplotlib.pyplot as plt
import seaborn as sns

url="https://raw.githubusercontent.com/leonkag/Statistics0/\n    main/mtcars.csv"
# 注意 index_col=0 设置索引名称
mydata = pd.read_csv(url,index_col=0)
# print(mydata.head())
```

移除非数值预测变量，并查看数据摘要。

```python
mydata = mydata.drop(['vs','am'],axis=1)
print('Data Frame dimensions: ',mydata.shape)
# print(mydata.head())
```

Data Frame dimensions: (32, 9)

创建一个X矩阵并缩放所有变量。这是一个非常重要的步骤，因为未缩放的大值变量会使该方法产生偏差。

```python
X = mydata
# 将所有数值X变量缩放为z分数
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X)
X = scaler.transform(X)
```

计算PCA：

```python
from sklearn.decomposition import PCA
# 载荷向量
pca_model = PCA()
pca_rotations = pd.DataFrame( \n    pca_model.fit(X).components_.T[:,0:4],  \n    columns=['PC1', 'PC2', 'PC3', 'PC4'], \n    index=mydata.columns)
pca_rotations
```

```
          PC1       PC2       PC3       PC4
mpg   0.393148  0.027539 -0.221193 -0.006126
cyl  -0.402554  0.015710 -0.252316  0.040700
disp -0.397353 -0.088885 -0.078251  0.339494
hp   -0.367081  0.269414 -0.017212  0.068301
drat  0.311817  0.341653  0.149955  0.845658
wt   -0.373477 -0.171943  0.453734  0.191260
qsec  0.224351 -0.484044  0.628128 -0.030329
gear  0.209475  0.550783  0.206584 -0.282382
carb -0.244581  0.484313  0.464121 -0.214492
```

让我们打印出与每个主成分相关的方差和方差比率，并绘制它们。

```python
print('Explained variance = ', \n      pca_model.explained_variance_)
print('Explained variance ratios = ', \n      pca_model.explained_variance_ratio_)

number_vars = 9
plt.figure(figsize=(7,5))
plt.plot(np.arange(1,number_vars+1), \n  pca_model.explained_variance_ratio_, '-o',
  label='Individual component')
plt.ylabel('Proportion of Variance Explained')
plt.xlabel('Principal Component')
plt.xticks(np.arange(1,number_vars+1))
plt.legend();
```

Explained variance =  [5.83838913 2.14926482 0.52047982 0.2735768  0.18906698 0.12778652 0.10845102 0.06040129 0.0229062 ]

Explained variance ratios = [0.62843772 0.23134448 0.05602387 0.0294475 0.02035096 0.0137548 0.01167355 0.00650153 0.0024656 ]

![](img/b901cac121f3ef121344c43ebcb162e0_279_0.png)

主成分的数量与变量数量相同，但根据上面计算的解释方差比率，前几个主成分包含了大部分方差。具体来说，PC1解释了约63%的总方差，即数据集中近三分之二的信息仅由PC1概括。PC2解释了剩余方差的23%，依此类推。

我们如何确定要使用的主成分数量？通常，我们希望保留描述大部分变化所需的最小主成分数量。显示方差百分比随主成分变化的**碎石图**可以帮助做出决定。我们寻找一个点，在该点之后每个后续主成分解释的方差比例显著下降（**碎石图的肘部**）。在这个例子中，前两个主成分覆盖了大部分变化，肘部也证实了这一点。

接下来，计算原始数据在主成分上的投影。

```python
# 数据在主成分上的投影。
pca_X = pd.DataFrame(pca_model.fit_transform(X)[:,0:4], \n    columns=['PC1', 'PC2', 'PC3', 'PC4'], index=mydata.index)
pca_X.head()
```

272 无监督模型（主值与聚类）

| model | PC1 | PC2 | PC3 | PC4 |
|---|---|---|---|---|
| Mazda RX4 | 0.674852 | 1.192224 | -0.207587 | -0.128034 |
| Mazda RX4 Wag | 0.647394 | 0.992577 | 0.112550 | -0.087048 |
| Datsun 710 | 2.336534 | -0.331815 | -0.213512 | -0.110363 |
| Hornet 4 Drive | 0.218742 | -2.008441 | -0.334740 | -0.312992 |
| Hornet Sportabout | -1.612367 | -0.841989 | -1.049521 | 0.149742 |

主成分的数值可能难以直接解释。为了更好地可视化PCA的结果，我们使用sklearn的**双标图** `plot_pca()` 函数，该函数同时显示每个观测值在前两个主成分（PC1和PC2）上的位置，以及原始变量对这些成分的贡献。这种可视化有助于我们理解观测值之间的关系（哪些相似或不同）以及每个变量如何影响PC1和PC2。

```python
def plot_pca(pca_X, pca_rotations, color1 = None):
    fig , ax1 = plt.subplots(figsize=(10,8))

    axis_bound = 4
    ax1.set_xlim(-axis_bound, axis_bound)
    ax1.set_ylim(-axis_bound, axis_bound)

    # 绘制主成分1和2
    plt.scatter(pca_X.PC1, -pca_X.PC2, c=color1)

    for i in pca_X.index:
        ax1.annotate(i, (pca_X.PC1.loc[i], -pca_X.PC2.loc[i]), ha='center')

    # 绘制参考线
    ax1.hlines(0, -axis_bound, axis_bound, linestyles='dotted', colors='grey')
    ax1.vlines(0, -axis_bound, axis_bound, linestyles='dotted', colors='grey')

    ax1.set_xlabel('First Principal Component')
    ax1.set_ylabel('Second Principal Component')

    # 在第二个y轴上绘制主成分载荷向量。
    ax2 = ax1.twinx().twiny()

    ax2.set_ylim(-1, 1)
    ax2.set_xlim(-1, 1)
    ax2.tick_params(axis='y', colors='red')
```

## 主成分

变量 `hp`、`cyl` 和 `disp` 都对 PC1 有贡献，在此图中数值越高越靠左。而 `mpg`、`drat`、`qsec` 和 `gear` 则指向相反方向。这展示了数据点与坐标轴的关系。我们可以看出哪些汽车彼此相似。例如，左侧的汽车动力更强，而右侧的汽车更高效。我们还可以按原产国对汽车进行区分。我在下方添加了国家标签，其中 1 代表美国，2 代表欧洲，3 代表日本。它们在图中以三种不同的点颜色显示。

我们可以看到各国与其生产的汽车是如何对应的。

## 示例

另一个使用美国各州谋杀、袭击、强奸和城市人口数据的经典 PCA 示例。我们以相同的方式进行分析。

加载数据并显示前几行。

```python
import pandas as pd; import numpy as np
import matplotlib as mpl;
import matplotlib.pyplot as plt

from sklearn.preprocessing import scale
from sklearn.decomposition import PCA

#Importing the dataset
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/usarrests.csv"
mydata = pd.read_csv(url,index_col=0)
print(mydata.head())
```

| | Murder | Assault | UrbanPop | Rape |
|---|---|---|---|---|
| Alabama | 13.2 | 236 | 58 | 21.2 |
| Alaska | 10.0 | 263 | 48 | 44.5 |
| Arizona | 8.1 | 294 | 80 | 31.0 |
| Arkansas | 8.8 | 190 | 50 | 19.5 |
| California | 9.0 | 276 | 91 | 40.6 |

定义 X 并缩放变量。在这种情况下，所有特征都是数值型的，所以我们不需要删除任何变量。

```python
X = mydata
number_vars = X.shape[1]
# Scale all numerical X variables to z-scores
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X)
X = scaler.transform(X)
```

计算 PCA：

```python
pca_model = PCA()
pca_rotations = pd.DataFrame(pca_model.fit(X).components_.T[:,0:4],
  columns=['PC1', 'PC2', 'PC3', 'PC4'],
  index=mydata.columns)
pca_rotations
```

| | PC1 | PC2 | PC3 | PC4 |
|---|---|---|---|---|
| Murder | 0.535899 | 0.418181 | -0.341233 | 0.649228 |
| Assault | 0.583184 | 0.187986 | -0.268148 | -0.743407 |
| UrbanPop | 0.278191 | -0.872806 | -0.378016 | 0.133878 |
| Rape | 0.543432 | -0.167319 | 0.817778 | 0.089024 |

```python
print('Explained variance = ', pca_model.explained_variance_)
print('Explained variance ratio = ', pca_model.explained_variance_ratio_)

plt.figure(figsize=(7,5))
plt.plot(np.arange(1,number_vars+1),
    pca_model.explained_variance_ratio_, '-o',
    label='Individual component')
plt.ylabel('Proportion of Variance Explained')
plt.xlabel('Principal Component')
plt.xticks(np.arange(1,number_vars+1))
plt.legend();
```

Explained variance = [2.53085875 1.00996444 0.36383998 0.17696948]
Explained variance ratio = [0.62006039 0.24744129 0.0891408 0.04335752]

同样，前两个主成分包含了大部分变异。具体来说，PC1 解释了总方差的约 62%。PC2 解释了剩余方差的 25%。碎石图证实了这些成分是最重要的，并形成了一个肘部。

将原始数据投影到主成分上：

```python
# projections of data onto principal components.
pca_X = pd.DataFrame(
    pca_model.fit_transform(X)[:,0:4],
    columns=['PC1', 'PC2', 'PC3', 'PC4'],
    index=mydata.index)
pca_X.head(6)
```

| | PC1 | PC2 | PC3 | PC4 |
|---|---|---|---|---|
| Alabama | 0.985566 | 1.133392 | -0.444269 | 0.156267 |
| Alaska | 1.950138 | 1.073213 | 2.040003 | -0.438583 |
| Arizona | 1.763164 | -0.745957 | 0.054781 | -0.834653 |
| Arkansas | -0.141420 | 1.119797 | 0.114574 | -0.182811 |
| California | 2.523980 | -1.542934 | 0.598557 | -0.341996 |
| Colorado | 1.514563 | -0.987555 | 1.095007 | 0.001465 |

```python
# plot_pca() may need to re-run
plot_pca(pca_X, pca_rotations, color1 = None)
```

pca_X 显示了各州在 PC1 和 PC2 方向上的载荷系数。在 PC1 方向上得分较高的州，如加利福尼亚、内华达和佛罗里达，犯罪率较高，而康涅狄格的 PC1 符号相反，表明犯罪率较低。加利福尼亚在 PC2 方向上的得分也很高，因此城市化程度高，而阿拉巴马和阿肯色则相反。PC1 和 PC2 接近零的州，如特拉华，其犯罪率和城市化水平都大致处于平均水平。

### 5.2 聚类方法

通常，**聚类**是将数据划分为相似观测值的子组（簇）。同样，我们在这里试图发现结构，而不是预测响应变量，因此这是一个无监督问题。例如，电视或互联网流媒体服务可能会使用聚类，根据在线时间、观看的节目等来识别具有相似行为的观众。聚类的另一个例子是在体育运动中识别彼此相似的球员。零售公司使用聚类来识别可能更容易接受某种广告的市场细分人群。聚类在医学研究中被广泛用于识别遗传相似性等。

有许多不同的聚类方法。我们重点关注 K-means 聚类和层次聚类。在 K-means 聚类中，数据被划分为预先指定数量的簇。相反，在层次聚类中，簇的数量不是预先给定的，而是创建一个树状图，允许一次性查看每个可能簇数量的聚类结果。

#### 5.2.1 K-means 聚类

K-means 聚类将数据集划分为 $K$ 个不同的、不重叠的簇 $C_1, C_2, ..., C_K$，使得*簇内变异尽可能小*。通常，变异是用欧几里得距离来衡量的。我们将簇内变异定义为该簇观测值与相应质心 $\mu_k$ 之间的欧几里得距离平方和：

$$W(C_k) = \sum_{i \in C_k} ||\mathbf{x}_i - \mu_k||^2 = \sum_{i \in C_k} \sum_{m=1}^p (x_{mi} - \mu_{mk})^2$$

那么，总簇内变异为：

$$\sum_{k=1}^K W(C_k) = \sum_{k=1}^K \sum_{i \in C_k} ||\mathbf{x}_i - \mu_k||^2$$

观测值被分配到簇中，使得总簇内变异最小。

算法步骤如下：
首先，每个观测值被随机分配到 $K$ 个簇中。然后，对于每个簇，计算 $p$ 个特征均值的向量（簇质心），并将每个观测值分配到欧几里得距离最近的质心所在的簇。随着观测值的重新分配，质心发生变化，聚类得到改善，直到簇分配不再改变（算法收敛）。注意，K-means 算法可能达到局部最优而非全局最优。因此，结果可能取决于每个观测值的初始（随机）簇分配。因此，该算法从不同的随机初始分配运行多次，并选择总簇内变异最小的那次运行结果。

## 示例

作为第一个例子，让我们将其应用于我们用于主成分分析（PCA）的同一个经典 `mtcars` 数据集。事实上，我们需要再次使用 PCA 来获得分离簇的低维图像。注意，k-means 算法使用变量均值，因此它只能应用于数值数据；因此，分类变量`vs`和`am`必须再次移除。此外，为避免大规模变量的不当影响，所有变量均被缩放为均值为0、标准差为1的z分数（PCA也做了同样处理）。

```python
import pandas as pd; import numpy as np;
import matplotlib as mpl
import matplotlib.pyplot as plt;
import seaborn as sns
from sklearn.cluster import KMeans
from sklearn.decomposition import PCA

url="https://raw.githubusercontent.com/leonkag/Statistics0/\n--main/mtcars.csv"
mydata = pd.read_csv(url,index_col=0)
# mydata.head()
```

```python
# remove non-numerical vars
mydata = mydata.drop(['vs','am'],axis=1)
print('Data Frame dimensions: ',mydata.shape)
# print(mydata.head())
```

数据框维度：(32, 9)

通过缩放来预处理数据。

```python
# 1st scale the data
X = mydata

from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X)
X = scaler.transform(X)
```

应该使用多少个聚类？组内变异总是随着聚类数量的增加而减少，但就像PCA方差一样，我们将在图中寻找一个“肘部”来选择最优数量。K-Means输出将该变异称为惯性。

```python
inertias = []
for i in range(1,11):
    # n_init number of times to rerun it
    km_model = KMeans(n_clusters=i, n_init="auto")
    km_model.fit(X)
    inertias.append(km_model.inertia_)

plt.plot(range(1,11), inertias, marker='o')
plt.title('Elbow method')
plt.xlabel('Number of clusters')
plt.ylabel('Inertia')
plt.show()
```

![](img/b901cac121f3ef121344c43ebcb162e0_288_0.png)

在这种情况下，似乎只有两个聚类时出现了一个“肘部”，但我们也来看看3和4个聚类的情况。在下面的2聚类计算中，我们还展示了如何将类别标签添加到原始数据中，以查看每一行（汽车）属于哪个类别。将其可视化会更有启发性，但数据是多维的，因此PCA成分可视化在这方面会有所帮助。

```python
km_model = KMeans(n_clusters=2, n_init = "auto")
km_model.fit(mydata)
print('Cluster labels are given by km_model.labels_ :')
print(km_model.labels_)
```

聚类标签由km_model.labels_给出：
[1 1 1 0 1 0 1 1 1 1 0 0 0 0 0 1 1 1 1 0 0 0 0 1 1 1 0 1 0 1]

为了在二维中可视化聚类，我们需要创建主成分，以便在PC2与PC1平面上绘制数据。

```python
# Compute PCA
from sklearn.decomposition import PCA
pca_model = PCA()
pca_rotations = pd.DataFrame( \n    pca_model.fit(X).components_.T[:,0:4], \n    columns=['PC1', 'PC2', 'PC3', 'PC4'], \n    index=mydata.columns)
# projections of data onto principal components.
pca_X = pd.DataFrame(pca_model.fit_transform(X)[:,0:4],  \n    columns=['PC1', 'PC2', 'PC3', 'PC4'], \n    index=mydata.index)
```

```python
# may need to rerun plot_pca() cell above
plot_pca(pca_X,pca_rotations,color1=km_model.labels_)
```

![](img/b901cac121f3ef121344c43ebcb162e0_289_0.png)

```python
km_model = KMeans(n_clusters=3, n_init = "auto")
km_model.fit(mydata)
plot_pca(pca_X,pca_rotations,color1=km_model.labels_)
```

## 无监督模型（主成分值与聚类）

![](img/b901cac121f3ef121344c43ebcb162e0_290_0.png)

```python
km_model = KMeans(n_clusters=4, n_init = "auto")
km_model.fit(mydata)

plot_pca(pca_X,pca_rotations,color1=km_model.labels_)
```

![](img/b901cac121f3ef121344c43ebcb162e0_290_1.png)

聚类数量没有对错之分。2、3或4个聚类中的每一个都可以被认为在汽车技术参数和其他特征方面具有一些有价值的见解。例如，两个聚类的划分似乎再次将大马力汽车与高效汽车分开了。

## 示例

接下来，将相同的聚类方法应用于按州划分的USAarrests数据。

```python
import pandas as pd; import numpy as np;
import matplotlib as mpl
import matplotlib.pyplot as plt;
import seaborn as sns
from sklearn.cluster import KMeans
from sklearn.decomposition import PCA

url="https://raw.githubusercontent.com/leonkag/Statistics0/\n    main/USArrests.csv"
mydata = pd.read_csv(url,index_col=0)
mydata.head()
```

| | Murder | Assault | UrbanPop | Rape |
|---|---|---|---|---|
| Alabama | 13.2 | 236 | 58 | 21.2 |
| Alaska | 10.0 | 263 | 48 | 44.5 |
| Arizona | 8.1 | 294 | 80 | 31.0 |
| Arkansas | 8.8 | 190 | 50 | 19.5 |
| California | 9.0 | 276 | 91 | 40.6 |

在这种情况下，没有分类变量，因此不需要移除任何变量。

```python
# remove non-numerical vars, here none
# mydata = mydata.drop([],axis=1)
# print('Data Frame dimensions: ',mydata.shape)
# print(mydata.head())
```

通过缩放来预处理数据。

```python
# 1st scale the data
X = mydata

from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X)
X = scaler.transform(X)
```

为了决定使用多少个聚类，我们再次计算组内变异，并在图中寻找一个“肘部”来选择最优数量。

```python
inertias = []
for i in range(1,11):
    # n_init number of times to rerun it
    km_model = KMeans(n_clusters=i, n_init="auto")
    km_model.fit(X)
    inertias.append(km_model.inertia_)

plt.plot(range(1,11), inertias, marker='o')
plt.title('Elbow method')
plt.xlabel('Number of clusters')
plt.ylabel('Inertia')
plt.show()
```

![](img/b901cac121f3ef121344c43ebcb162e0_292_0.png)

在这种情况下，4个聚类时似乎有一个稍微更清晰的“肘部”，但有人可能会认为2和3个聚类也是合理的。我们将查看所有这些情况。

```python
km_model = KMeans(n_clusters=2, n_init = "auto")
km_model.fit(mydata)
print('Cluster labels are given by km_model.labels_ :')
print(km_model.labels_)
```

聚类标签由km_model.labels_给出：
[0 0 0 0 0 0 1 0 0 0 1 1 0 1 1 1 1 0 1 0 1 0 1 0 1 0 1 1 1 0 1 1 0
 ...0 0 1 1 1 1
 1 1 0 1 0 0 1 1 1 1 1 1 1]

再次，为了在二维中可视化聚类，我们需要创建主成分，以便在PC2与PC1平面上绘制数据。

```python
# Compute PCA
from sklearn.decomposition import PCA
pca_model = PCA()
pca_rotations = pd.DataFrame( \n    pca_model.fit(X).components_.T[:,0:4], \n    columns=['PC1', 'PC2', 'PC3', 'PC4'], \n    index=mydata.columns)
# projections of data onto principal components.
pca_X = pd.DataFrame(pca_model.fit_transform(X)[:,0:4], \n                      columns=['PC1', 'PC2', 'PC3', 'PC4'], \n                      index=mydata.index)
```

```python
plot_pca(pca_X,pca_rotations,color1=km_model.labels_)
```

![](img/b901cac121f3ef121344c43ebcb162e0_293_0.png)

两个聚类将犯罪率较高的州与犯罪率较低的州分开。

```python
km_model = KMeans(n_clusters=3, n_init = "auto")
km_model.fit(mydata)
plot_pca(pca_X,pca_rotations,color1=km_model.labels_)
```

## 无监督模型（主成分值与聚类）

![](img/b901cac121f3ef121344c43ebcb162e0_294_0.png)

使用3个聚类：犯罪极少、中等和犯罪很多。

```python
km_model = KMeans(n_clusters=4, n_init = "auto")
km_model.fit(mydata)
plot_pca(pca_X,pca_rotations,color1=km_model.labels_)
```

![](img/b901cac121f3ef121344c43ebcb162e0_294_1.png)

使用4个聚类，解释起来有些困难。

#### 5.2.2 层次聚类

正如我们之前讨论的，K-means聚类要求我们预先指定聚类数量$K$，而**层次聚类**则不需要。相反，它构建一个树状的树状图，允许我们考虑不同数量的聚类。在你看到树状图之前，你无法真正解释它是什么，所以让我们再次回到`mtcars`示例，并基于所有数值变量创建一个汽车的树状图。注意，数据被缩放为z分数（类似于k-means），以避免对测量尺度较大的变量给予过大的影响。

## 示例

```python
import pandas as pd; import numpy as np;
import matplotlib as mpl
import matplotlib.pyplot as plt;
import seaborn as sns
from scipy.cluster.hierarchy \n        import dendrogram, linkage
from sklearn.cluster import AgglomerativeClustering
from sklearn.decomposition import PCA
```

```python
url="https://raw.githubusercontent.com/leonkag/Statistics0/\n    --main/mtcars.csv"
# note index_col=0 sets index names
mydata = pd.read_csv(url,index_col=0)
# mydata.head()
```

再次，该算法仅适用于数值变量，因此我们移除分类变量`vs`和`am`。

```python
# remove non-numerical vars
mydata = mydata.drop(['vs','am'],axis=1)
print('Data Frame dimensions: ',mydata.shape)
# print(mydata.head())
```

数据框维度：(32, 9)

通过缩放来预处理数据。

```python
# 1st scale the data
X = mydata

from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X)
X = scaler.transform(X)
```

选择链接方式（稍后讨论）并显示数据的树状图。

```python
linkage_data = linkage(X, method='complete', metric='euclidean')
dendrogram(linkage_data)
plt.show()
```

**树状图**类似于一棵倒置的树，它从底部向上构建，从单个观测值（叶子）开始，逐渐将它们合并成更大的簇（分支），直到形成一个单一的簇（树干）。每个叶子代表一个观测值（例如，一辆车）。当我们向上移动时，最相似的观测值被合并成小簇，这些小簇又与其他簇或观测值合并。在树状图中，合并发生的位置越低，表明被合并的观测值越相似。

重要的是，树状图中叶子之间的水平间距**并不**反映相似性。相反，相似性是通过分支合并的高度来推断的——合并位置越低，表示相似性越高。

要从树状图中确定簇，通常需要在树上进行**水平切割**。例如，在靠近底部的位置切割会产生两个大簇。切割位置稍低一些，可能会得到三个、四个或更多的簇。切割的**高度**决定了簇的数量，而合并之间的**最大垂直间隙**可以帮助确定最佳数量——在我们的例子中，这种方法建议分为2个簇。

以这种方式识别出的簇是**层次化的**：较小的簇嵌套在较大的簇中。然而，这种嵌套可能并不总是与所有数据集中的自然分组一致。例如，在`mtcars`数据集中，最佳的两簇划分可能区分高性能车和经济型车，而三簇划分可能更好地反映汽车产地（美国、欧洲、日本）。这些分类*不一定*是嵌套的，因此，对于固定数量的簇，层次聚类有时可能不如K-means聚类合适。

要构建树状图，必须做出两个选择：

1.  **相异性度量** —— 最常用的是**欧几里得距离**来评估观测值之间的差异程度。
2.  **链接方法** —— 这定义了如何衡量簇之间的距离：
    - **完全链接**：使用不同簇中任意两个观测值之间的*最大*距离。
    - **单链接**：使用这些距离中的*最小值*。
    - **平均链接**：使用所有成对距离的*平均值*。
    - **质心链接**：使用簇的*质心*（均值）之间的距离。
    - **Ward链接**：将距离定义为合并两个簇时*误差平方和（ESS）*的增加量。

平均链接和完全链接是最常用的。单链接通常会导致不平衡的簇。质心链接在基因组学中使用，可能会产生*反转*——即合并后的簇看起来比其组成部分更低的情况。Ward链接倾向于产生紧凑、大小相等的簇。

一旦选择了距离度量和链接方式，算法就开始将每个*n*个观测值视为其自身的簇。然后，它反复合并两个最相似的簇，直到所有簇都合并成一个。

链接方式的选择极大地影响最终的树状图和建议的簇数量。例如，平均链接可能建议3个簇，单链接可能暗示5个簇，而Ward链接可能倾向于2个簇。这些方法产生结构上不同的树状图，因此解释在很大程度上取决于所选的链接方式。

**示例（续）**

```python
linkage_data = linkage(X, method='average', metric='euclidean')
dendrogram(linkage_data)
plt.show()
```

```python
linkage_data = linkage(X, method='single', metric='euclidean')
dendrogram(linkage_data)
plt.show()
```

## 聚类方法

```python
linkage_data = linkage(X, method='ward', metric='euclidean')
dendrogram(linkage_data)
plt.show()
```

请注意，没有单一的正确答案——我们只是试图解释数据，因此任何显示出有趣簇结构的解决方案都应予以考虑。通常，聚类方法对数据的扰动不是非常稳健。因此，理想情况下，必须使用不同的选择进行聚类，以观察哪些模式持续出现。

我们可以获得所有单个观测值的簇标签，并在主成分平面（PC2 vs. PC1）中以二维方式绘制这些簇。

```python
hierarchical_cluster = AgglomerativeClustering(
    n_clusters=2, metric='euclidean', linkage='complete')
labels = hierarchical_cluster.fit_predict(X);
```

为了在二维中可视化这些簇，我们需要创建主成分，以便在PC2 vs. PC1平面中绘制数据。

```python
# 计算PCA
from sklearn.decomposition import PCA
pca_model = PCA()
pca_rotations = pd.DataFrame(
    pca_model.fit(X).components_.T[:,0:4],
    columns=['PC1', 'PC2', 'PC3', 'PC4'],
    index=mydata.columns)

# 数据在主成分上的投影。
pca_X = pd.DataFrame(
    pca_model.fit_transform(X)[:,0:4],
    columns=['PC1', 'PC2', 'PC3', 'PC4'],
    index=mydata.index)
```

```python
plot_pca(pca_X, pca_rotations, color1=labels)
```

可视化结果与我们之前得到的非常相似，将高效汽车分在右侧，将动力更强的汽车分在左侧。

# 示例

现在让我们使用层次聚类来研究USArrest文件。

```python
import pandas as pd; import numpy as np;
import matplotlib as mpl
import matplotlib.pyplot as plt;
import seaborn as sns
from scipy.cluster.hierarchy import dendrogram, linkage
from sklearn.cluster import AgglomerativeClustering
from sklearn.decomposition import PCA
from sklearn.preprocessing import scale
```

```python
#导入数据集
url="https://raw.githubusercontent.com/leonkag/Statistics0/main/usarrests.csv"
mydata = pd.read_csv(url, index_col=0)
print(mydata.head())
```

| | Murder | Assault | UrbanPop | Rape |
|---|---|---|---|---|
| Alabama | 13.2 | 236 | 58 | 21.2 |
| Alaska | 10.0 | 263 | 48 | 44.5 |
| Arizona | 8.1 | 294 | 80 | 31.0 |
| Arkansas | 8.8 | 190 | 50 | 19.5 |
| California | 9.0 | 276 | 91 | 40.6 |

对于此数据，没有分类变量，因此无需删除任何列，但通常情况下，这是必须做的。

```python
# mydata = mydata.drop([],axis=1) #删除非数值列
# print('数据框维度: ',mydata.shape)
# print(mydata.head())
```

通过缩放来预处理数据。

```python
# 首先缩放数据
X = mydata

from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X)
X = scaler.transform(X)
```

考虑不同的链接方式。

```python
linkage_data = linkage(X, method='complete', metric='euclidean')
dendrogram(linkage_data)
plt.show()
```

## 无监督模型（主成分值和聚类）

```python
linkage_data = linkage(X, method='average', metric='euclidean')
dendrogram(linkage_data)
plt.show()
```

```python
linkage_data = linkage(X, method='single', metric='euclidean')
dendrogram(linkage_data)
plt.show()
```

```python
linkage_data = linkage(X, method='ward', metric='euclidean')
dendrogram(linkage_data)
plt.show()
```

再次强调，没有单一的正确答案；我们只是在研究数据的结构，任何链接方式都可能给出有趣的簇来解释数据。我们再次跳过单链接，因为它产生了一个特别不平衡的树状图。大多数其他树状图建议只考虑两个簇。

AgglomerativeClustering生成标签，我们用它们来标记主成分平面（PC2 vs. PC1）中的点。

```python
hierarchical_cluster = AgglomerativeClustering(
    n_clusters=2, metric='euclidean', linkage='complete')
labels = hierarchical_cluster.fit_predict(X);
```

为了在二维中可视化这些簇，我们需要创建主成分，以便在PC2 vs. PC1平面中绘制数据。

```python
# 计算PCA
from sklearn.decomposition import PCA
pca_model = PCA()
pca_rotations = pd.DataFrame(
    pca_model.fit(X).components_.T[:,:4],
    columns=['PC1', 'PC2', 'PC3', 'PC4'],
    index=mydata.columns)

# 数据在主成分上的投影。
pca_X = pd.DataFrame(
    pca_model.fit_transform(X)[:,:4],
    columns=['PC1', 'PC2', 'PC3', 'PC4'],
    index=mydata.index)
```

columns=['PC1', 'PC2', 'PC3', 'PC4'],
index=mydata.index)

plot_pca(pca_X, pca_rotations, color1=labels)

结果与之前分离高犯罪率州和低犯罪率州的主成分图非常相似。

# Taylor & Francis

Taylor & Francis 出版集团

http://taylorandfrancis.com

# 参考文献

- [1] S. Guido 和 A. Muller. *Python 机器学习入门：数据科学家指南*. O'Reilly, 2016. 本书介绍了更高级的机器学习概念。
- [2] Martha A. Allen. *理解基础统计学*. Cengage Learning, 第7版, 2022. 包含使用 Excel 等软件的示例。
- [3] Bruce A. Craig. *统计学第一课*. Pearson, 第12版, 2017. 使用 SPSS 等软件工具进行数据分析。
- [4] D.J. Dennis. *使用 Python 应用单变量、双变量和多变量统计：高级数据分析入门指南*. Wiley, 2021. 本书面向心理学和社会科学学生。使用 Python。
- [5] Julian J. Faraway. *R 语言线性模型*. Chapman & Hall/CRC, Boca Raton, 2005. 专为具有统计学背景的学生设计，侧重于使用 R 的线性模型。
- [6] Ronald A. Fisher. *社会科学统计方法*. Pearson, 第4版, 2018. 特点是使用各种软件工具的应用和练习。
- [7] J. Taylor, G. James, D. Witten, T. Hastie, 和 R. Tibshirani. *统计学习导论：基于 Python 的应用*. Springer, 2023. 使用 Python 的高级教材，假定熟悉基础统计学。
- [8] T. Haslwanter. *Python 统计学入门*. Springer, 2022. 本书假定熟悉统计学，并介绍了多种 Python 工具。
- [9] Gareth James, Daniela Witten, Trevor Hastie, 和 Robert Tibshirani. *统计学习导论：基于 R 的应用*. Springer, New York, 2013. 涵盖使用 R 的机器学习和统计方法，适合已修读统计学入门课程的学生。
- [10] G. Jay Kerns. *使用 R 的概率与统计入门*. 2010. 开源书籍，全面概述了使用 R 的概率和统计，适合具有统计学先修知识的学生。
- [11] Robert L. Merriam 和 Paul D. Berger. *R 语言入门统计学*. Wiley, 第2版, 2021. 侧重于使用 R 的统计分析。
- [12] David S. Moore 和 George P. McCabe. *统计实践入门*. W. H. Freeman, 第9版, 2016.
- [13] Michael J. Sullivan. *统计学基础*. Pearson, 第5版, 2018. 包含使用统计软件的示例和练习。
- [14] Mario F. Triola. *基础统计学*. Pearson, 第13版, 2018. 使用 Excel 和 TI84 等软件工具进行数据分析。
- [15] Maria A. Trujillo 和 Kevin C. Decker. *统计学入门：应用方法*. McGraw-Hill, 第4版, 2015. 整合了 Excel 和 Minitab 等软件。
- [16] W.N. Venables 和 B.D. Ripley. *现代应用统计学与 S*. Springer, New York, 第4版, 2002. 假定具有统计学先修知识，侧重于使用 S-Plus 和 R 的应用统计学。
- [17] Neil A. Weiss. *统计学入门*. Pearson, 第9版, 2016. 包含使用 Excel 和 Minitab 等软件的应用。
- [18] Hadley Wickham 和 Garrett Grolemund. *R 语言数据科学：导入、整理、转换、可视化和建模数据*. O'Reilly Media, Sebastopol, 2016. 使用 R 进行数据分析的实用指南，假定具备基本的统计学理解。
- [19] Simon N. Wood. *广义加性模型：基于 R 的入门*. Chapman and Hall/CRC, Boca Raton, 第2版, 2017. 面向熟悉统计学的读者的高级教材，侧重于使用 R 的广义加性模型。

# 索引

可加性, 172
调整 $r^2$, 32
赤池信息准则, 72
方差分析比较, 159
向后逐步选择, 72
袋装法, 242
贝叶斯信息准则, 72
最佳子集选择, 72
组间方差, 3
偏差, 76
偏差-方差权衡, 76
双标图, 272
区组, 11
提升法, 243
自助法, 242
分支, 181
分类错误率, 182
分类报告, 101
分类树, 182, 195
簇质心, 278
聚类, 277
共线性, 32
复杂度, 70
混杂, 11
代价复杂度剪枝, 182, 235
交叉验证, 78
交叉验证多项式阶数, 160
曲线拟合, 163
去相关, 242
树状图, 278, 287
效应量, 6
碎石图的肘部, 271
集成方法, 241
探索性数据分析, 267
指数族, 172
外推超出范围, 163
F 分布, 4
F1 分数, 101
基于系数的特征重要性, 73
向前逐步选择, 72
弗里德曼检验, 28
全模型, 70
广义加性模型, 172
广义最小二乘, 156
基尼指数, 183
拟合优度, 70
层次聚类, 289
层次聚类, 278, 287
交互效应, 11
预测变量的交互作用, 54
内部节点, 181
不可约误差, 76
k 折交叉验证, 79
K 均值聚类, 278
K 近邻 (KNN), 109
节点, 168
克鲁斯卡尔-沃利斯检验, 24
最大垂直间隙, 288
叶节点, 181
留一交叉验证 (LOOCV), 78
载荷向量, 268
局部贪心算法, 181
对数几率或 logit, 96
逻辑回归, 94
主效应, 11
马洛斯 Cp, 72
均方误差, 71
组内均方误差, 4
组间均方方差, 4
最大似然法, 95
模型选择, 70
多重共线性, 32
多元回归, 31
多变量数据, 31
自然样条, 168
内梅尼检验, 27
非线性模型, 156
优势比, 96
单因素方差分析 (ANOVA), 1, 2
过拟合, 76, 156
主成分分析, 270
分段多项式回归, 168
多项式特征, 158
多项式模型, 156
多项式回归, 48, 156
后剪枝, 182
预剪枝, 182
精确率, 101
预测准确度, 76
主成分得分, 268
主成分, 267
简约原则, 70
剪枝, 70
随机森林, 242
召回率, 101
受试者工作特征 (ROC) 曲线, 101
递归二元分割, 181
递归特征消除 (RFE), 80
回归树, 180
重复测量方差分析, 20
残差平方和, 71
响应变量, 267
S 形 (sigmoid) 函数, 95
碎石图, 271
收缩方法, 84
收缩参数, 243
sigmoid 链接, 172
奇异值分解, 268
球形假设, 20
样条, 168
分割规则, 186
标准化, 73
子集选择方法, 72
监督模型, 267
支持度, 101
支持向量分类器, 123
支持向量机 (SVM), 122
支持向量, 122
测试集, 71
训练集, 71
树剪枝, 182
树结构, 180
双因素方差分析, 11
U 形, 78
欠拟合, 76
无监督模型, 267
方差, 76
方差膨胀因子 (VIF), 32
(最弱链剪枝), 182
波动, 156
组内方差, 4
簇内变异, 278