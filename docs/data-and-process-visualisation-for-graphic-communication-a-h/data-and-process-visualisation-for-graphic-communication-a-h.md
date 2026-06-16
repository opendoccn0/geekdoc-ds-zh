

弗朗切斯科·比亚科尼

# 面向图形通信的数据与过程可视化

基于Python的实践方法

![](img/fb3f980dd876ecdd28627fd7231b7ac1_0_0.png)

弗朗切斯科·比亚科尼

# 面向图形通信的数据与过程可视化

基于Python的实践方法

![](img/fb3f980dd876ecdd28627fd7231b7ac1_2_0.png)

弗朗切斯科·比亚科尼
工程系
佩鲁贾大学
意大利佩鲁贾

ISBN 978-3-031-57050-6      ISBN 978-3-031-57051-3   (电子书)
https://doi.org/10.1007/978-3-031-57051-3

© 编者（如适用）与作者，根据与Springer Nature Switzerland AG 2024签订的独家许可协议
本作品受版权保护。所有权利均由出版商独家且完全授权，无论涉及材料的全部还是部分，特别是翻译权、转载权、插图重用权、朗诵权、广播权、以缩微胶片或任何其他物理方式复制的权利，以及信息存储与检索、电子改编、计算机软件或通过目前已知或未来开发的类似或不同方法进行传输的权利。
在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也并不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。
出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实准确的。无论是出版商还是作者或编辑，均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的担保。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本Springer印记由注册公司Springer Nature Switzerland AG出版
注册公司地址为：Gewerbestrasse 11, 6330 Cham, Switzerland

如处置本产品，请回收纸张。

献给C.和C.

# 前言

图形通信是一种视觉沟通形式，它运用图像和图形来传达信息、想法和讯息。它在我们个人和职业生活的多个方面都扮演着基础性角色，包括教育与学习、科学与研究、头脑风暴与决策，以及市场营销与品牌建设。

本卷旨在引导读者了解图形通信的过程，特别侧重于数据和过程的表示。它考虑了实际应用中出现最频繁的多种常见图形通信场景，例如表示量值、比例、关系、分组、地理数据、时间线等。

本书面向技术、科学和经济领域的本科高年级学生，同时也可作为数据科学、市场营销、娱乐、媒体及其他领域研究人员和从业者的宝贵辅助工具。

## 本书结构

本书分为两部分：数据表示（第一部分）和过程表示（第二部分）。第一部分涉及数据的图形表示。它从介绍变量类型的导论章节开始，然后引导读者了解最常见的数据可视化场景，即表示量值、比例、一个变量随另一个变量的变化、分组、关系以及双变量、三变量和地理空间数据。第二部分涵盖了用于过程可视表示的各种工具；这些工具包括时间线、流程图、甘特图和PERT图。

在两部分中，每个图形通信任务都在单独的章节中独立考虑，每个章节包含：

- 对图形通信任务的介绍和分析，特别强调理论方面，如涉及的变量数量和类型、维度与度量之间的区别等。
- 提出一种或多种用于处理该任务的视觉沟通工具，例如条形图、饼图、散点图、甘特图等。
- 为每种工具提供一个或多个基于真实数据的实践示例及其在Python中的相应实现。
- 讨论所提实现的技术细节。

本书还包含四个附录，涵盖跨章节主题：数学与统计复习、Matplotlib入门、颜色表示与使用，以及地理空间数据表示。

## 图表、数据列表、脚本、代码片段和注释框

对于每个示例，本书通常提供：

- 一个包含我们想要生成的视觉图表/绘图的图形。
- 一个或多个数据列表，报告用于生成图表/绘图的部分或完整数据视图。
- 一个脚本或一个代码片段，其中包含用于创建图表/绘图的Python代码。
- 每个脚本或代码片段之后的一个注释框，解释其中提出的实现。

请注意，脚本是独立的、可执行的Python脚本，而代码片段是不能单独执行的代码片段：这些通常用于展示对其他脚本的调整和更改。

## 配套网站

配套网站 www.graphic-communication-python.net 包含复制本书示例所需的所有代码和数据，以及实现细节，如所使用的Python和软件包版本。

## 前提条件

中级水平的Python预备知识并非严格必需，但强烈推荐。特别是假设读者熟悉一些常见的Python库，如NumPy和Pandas。但那些从零开始的人也不必惊慌，因为有很多优秀的资源可以帮助他们。Matthes的速成课程[1]是这门语言的绝佳入门；Ramalho的《流畅的Python》[2]是那些希望将技能提升到更高水平的人的经典读物。Martelli等人的《Python精粹》[3]也是一本极其深入但易于理解的桌面参考书。对于那些希望熟悉Pandas和NumPy的人，我们推荐McKinney的《利用Python进行数据分析》[4]。

在无数的在线资源中，我们推荐Real Python [5]，这是一个为各级Python开发者提供教程、新闻、文章和代码示例的平台。

## 为何选择Python？

在撰写本文时，Python一直被评为世界上最受欢迎的编程语言[6]。它之所以如此广受欢迎和赞赏，有诸多原因。其中主要的是其易用性、灵活性以及一个活跃且乐于助人的社区的存在。后者尤其使得几乎任何领域、任何类型的应用都能拥有量身定制的软件包。

针对同一任务拥有多种Python包的情况并不少见，此时程序员必须在可用选项中做出选择。图形通信也不例外。就数据可视化而言，已经有多种可用的软件包：Bokeh、HoloViz、Matplotlib、Plotly和Seaborn只是其中一些例子。因此，在撰写本书时，我们必须就哪些软件包用于本书中的示例做出选择。我们最初决定将选择范围缩小到免费工具；因此，本书不讨论PlotAPI等付费服务。然后，对于书中介绍的每种图表类型，我们都提出了我们认为最清晰简洁的实现方案。当存在实质上等效的解决方案时，我们倾向于选择Matplotlib，这既是基于个人经验，也是考虑到该库的历史重要性。

我们对代码的选择是让所有脚本保持独立，从而彼此分离。主要优点是读者可以独立查看和执行每个脚本，而无需在书中来回翻找缺失的部分。当然，缺点是存在一些代码重复：某些部分（例如数据加载和清洗）只是从一个脚本复制粘贴到另一个脚本。在少数情况下，当两个脚本之间的差异很小（大约两三行代码）时，我们使用了代码片段以避免过度冗余。

## 替代工具

正如标题所示，本书专注于特定工具：我们的目标不仅是向读者介绍图形传播的理论方面，还要提供具体的Python解决方案，因此标题中包含了“实践”二字。然而，Python有许多替代方案，包括交互式、拖放式工具以及其他编程语言（另见[7]中对此的有趣讨论）。

Microsoft Excel、Orange、Origin和Tableau主要是交互式解决方案的例子，尽管它们大多也提供脚本功能。这些工具通常入门门槛较低，允许任何人快速轻松地创建条形图或折线图。当使用仅限于预定义的模板/模型时尤其如此，但除此之外，自定义和微调可能需要一些额外的努力。

在编程语言中，JavaScript、MATLAB和R是Python的流行替代品。无论选择哪种，在这种情况下，用户都需要具备一定的编程背景，并理解不同语言之间的语法和结构差异（例如，过程式与面向对象）。如果缺乏编程背景，可能会有学习曲线；尽管如此，编程语言通常比交互式工具提供显著更多的灵活性和微调能力。

倾向于交互式还是基于代码的系统，本质上取决于品味、个人背景、倾向，以及最重要的，你是哪种类型的学习者——是视觉型、阅读/写作型、动觉型，还是其他类型。

意大利佩鲁贾
2024年5月

弗朗切斯科·比亚科尼

## 参考文献

1. Matthes E (2022) Python crash course, 3rd edn. No Starch Press, San Francisco
2. Ramalho L (2022) Fluent Python. Clear, concise and effective programming, 2nd edn. O’Reilly Media, Sebastopol
3. Martelli A, Ravenscroft AM, Holden S, McGuire P (2023) Python in a nutshell, 4th edn. O’Reilly Media, Sebastopol
4. McKinney W (2022) Python for data analysis: data wrangling with pandas, NumPy, and Jupyter, 3rd edn. O’Reilly Media, Sebastopol
5. Real Python. https://realpython.com/. Accessed 6 Dec 2022
6. TIOBE (The software quality company). TIOBE Index for January 2024. https://www.tiobe.com/tiobe-index/. Accessed 8 Jan 2022
7. Schwabish J (2021) Better data visualizations. A guide for scholars, researchers and wonks. Columbia University Press, New York

## 致谢

每本书都有自己的故事，以及在作者创作过程中给予鼓励和帮助的人们。本书也不例外。与我的同事兼朋友安东尼奥·费尔南德斯（西班牙维戈大学）的一次对话让我开始了这个项目：我感谢他在这段旅程的最初阶段就鼓励我。我还要向法布里齐奥·斯梅拉尔迪（英国伦敦玛丽女王大学）和斯特凡诺·萨埃塔（意大利佩鲁贾大学）表示感谢，感谢他们宝贵的意见和建议。特别感谢施普林格出版社的助理编辑以及施普林格出版社本身，感谢他们给予我出版这本书的机会。最后，我感谢海伦娜·梅多斯持续的支持以及她对我图表呈现选择的批判性眼光——我衷心感谢她。

## 免责声明

本书中使用的任何来自第三方来源的数据，包括国家数据，均因被视为高风险而被拒绝。
The request was rejected because it was considered high risk

### 3.6 发散型百分比堆积条形图

3.6 发散型百分比堆积条形图

## 目录

8 双变量数据 107

8.1 散点图 107

8.1.1 用于相关性分析的基本散点图 108

8.1.2 带回归线和置信区间的散点图 110

8.1.3 用于成对相关性分析的散点图矩阵 112

8.1.4 用于聚类可视化的散点图 114

8.1.5 用于聚类可视化的散点图（高级版） 116

8.1.6 数据恐龙十二例 119

参考文献 122

9 三变量数据 123

9.1 散点气泡图 124

9.1.1 简单散点气泡图 124

9.1.2 带注释的散点气泡图 128

9.2 格子气泡图 130

9.3 热力图 133

9.3.1 带色标的热力图 134

9.3.2 带色标和注释的热力图 137

参考文献 139

10 地理空间数据 141

10.1 分级统计图 141

10.2 六边形网格图 145

10.3 比例符号图 148

10.4 变形地图 151

参考文献 155

## 第二部分 过程表示

11 时间线 159

11.1 水平时间线 159

11.2 垂直时间线 163

参考文献 165

12 流程图 167

12.1 简单流程图 168

12.1.1 计算数字阶乘的流程图 171

参考文献 173

13 甘特图 175

13.1 简单甘特图 175

13.2 带活动和阶段的甘特图 178

参考文献 181

14 PERT 图

- 14.1 节点式 PERT 图
- 14.2 箭线式 PERT 图
- 参考文献

# 附录

## A 数学与统计学回顾

- A.1 集合论
  - A.1.1 偏序与全序
- A.2 相关性
  - A.2.1 皮尔逊线性相关系数
  - A.2.2 斯皮尔曼等级相关系数
  - A.2.3 相关系数的定性解释

## B Matplotlib 入门

- B.1 函数式与面向对象接口
- B.2 理解图形与坐标轴
  - B.2.1 向图形添加坐标轴
  - B.2.2 生成插图
  - B.2.3 自定义坐标轴
  - B.2.4 通过 mpl-ornaments 管理标题和副标题
  - B.2.5 更改图形和坐标轴的背景颜色
- B.3 深度排序

## C 颜色

- C.1 背景
  - C.1.1 色彩空间
- C.2 图表中使用颜色的指南
  - C.2.1 何时使用颜色
  - C.2.2 何时不使用颜色
- C.3 调色板
  - C.3.1 顺序调色板
  - C.3.2 发散调色板

D.3 地理信息系统的数据模型

# 第一部分
数据

# 第1章
数据简介

本章旨在简要介绍数据。我们将解释定量变量与分类变量、有序变量与无序变量之间的区别。此外，还将介绍维度和度量的概念。

## 1.1 变量类型

数据可以定义为可收集、分析并用于获取知识和辅助决策的信息片段。具体而言，数据是变量的集合，这些变量代表任何有助于区分个体、对象或各类元素的属性或特征[1]。

如图1.1所示，变量有不同的类型。在最高层次上，它们可以分为*分类*变量和*定量*变量（后者在本书其余部分也称为*数值*变量）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_17_0.png)

分类变量回答“什么类型？”的问题，其答案总是来自有限预定义值集合中的一个值。分类变量的例子包括性别、国家、省份、国籍、品牌等。如果预定义值的集合只有两个元素，则该变量被称为*二元*变量。

定量变量回答“多少？”或“数量？”的问题，可以进一步分为*离散*变量和*连续*变量[2]。离散变量的值存在于离散集合中，即每个元素都有一个仅包含该元素的邻域（另见附录A.1）。由于离散集合要么是有限的，要么是可数无限的[3]，因此生成离散变量的自然方式是通过计数，即记录某个事件、元素或特征出现的次数。相比之下，连续变量可以取不可数集合的值：给定两个值，总能在它们之间生成另一个值。连续变量通过测量产生。

变量也可以是有序的或无序的。当变量所有可能取值的集合上存在全序关系时，我们称该变量是有序的（关于全序和偏序的更多信息见附录A.1.1）。我们强调，变量类型（例如，分类变量与定量/数值变量）和变量是否有序是两个不同的概念。例如，通常假设所有单变量定量数据都是有序的。虽然这通常是正确的，但并非总是如此。以颜色色调为例：尽管是定量的，但它不是有序变量（我们不能说黄色大于绿色）。因此，我们将有序变量称为具有*自然*顺序的变量，其中“自然”表示某种直观的、普遍接受的排序。例如，没有人会反对身高、体重、年收入和脉搏率在这个意义上是有序变量。相比之下，我们可以按字母顺序对一些分类变量（如性别和国籍）进行排序，但这远非自然排序。此外，这种排序将依赖于语言，因此是任意的。

在本书的其余部分，我们将按照图1.1所示的方案表示变量类型。为简单起见，除非另有说明，我们将隐含地假设数值变量是有序的，而分类变量是无序的。

## 1.2 度量与维度

遵循某些数据可视化工具（例如Tableau [4]）中使用的惯例，我们将数据视为由*度量*和*维度*组成。

- 度量代表可以测量或计数的数量，通常表示为数值连续或离散变量。度量的例子包括身高、年龄、兄弟姐妹数量、汽车数量等。
- 维度是表示属于某个类别/类别的属性，通常编码为分类或数值离散变量，例如国家、地区、年份、月份等。因此，维度是将度量分成组和子组的变量，决定了数据呈现的聚合级别。

## 参考文献

1. Rowntree D (2018) Statistics without tears: An introduction for non-Mathematicians. Penguin UK, London
2. Ranganathan P, Gogtay NJ (2019) An introduction to statistics – data types, distributions and summarizing data. Indian J Critical Care Med 23:S169–S170
3. Weisstein EW (2023) Discrete Set. From MathWorld–A Wolfram Web Resource. Wolfram Research, Inc. Available Online at https://mathworld.wolfram.com/DiscreteSet.html. Accessed 7 December 2023. Available from: https://mathworld.wolfram.com/
4. Milligan JN (2016) Learning Tableau 10, 2nd edn. Packt, Birmingham

# 第2章
量级

本章处理量级在一组类别上的图形表示，其中类别由分类变量（例如，国家、省份、性别）或数值离散变量（例如，年份）标识。我们将*量级*称为某个类别的某种特征的水平，因此量级表示为数值、连续或离散变量，例如人口、国内生产总值、面积等。*条形图*及其变体（*配对条形图*、*堆叠条形图*）是此背景下的主要工具，均在第2.1节中介绍。另一种显示量级的选项——*打包气泡图*——在第2.2节中讨论。

## 2.1 条形图

条形图是数据可视化最基本的工具之一。这类图表的主要目标是比较不同类别之间的量级（类间比较），尽管它们也可用于显示频率分布（这种情况将在第5章中讨论）。

*垂直*条形图（以下简称条形图）在水平轴上报告类别，在垂直轴上报告量级，而水平条形图则相反。在这两种情况下，条形的长度与所代表的量级成正比。当条形图用于比较量级时，最佳实践是按长度降序排列条形：在垂直条形图中，最高的条形在左侧；在水平条形图中，最长的条形在顶部。为了说明条形图的使用，我们将考虑G7国家在2010年和2020年的国内生产总值（GDP）（数据列表2.1）。

数据列表2.1：G7国家2010年和2020年按部门划分的国内生产总值。数值单位为十亿美元。（来源：世界银行[1]。基于[署名4.0国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)提供）

| 国家 | 年份 | 总计 | 农业 | 工业 | 制造业 | 服务业 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 加拿大 | 2010 | 1617.3 | 24.3 | 427.0 | 161.7 | 1062.6 |
| 法国 | 2010 | 2645.2 | 42.3 | 470.8 | 272.5 | 1870.2 |
| ... | ... | ... | ... | ... | ... | ... |
| 意大利 | 2010 | 2136.1 | 38.4 | 467.8 | 303.3 | 1416.2 |
| ... | ... | ... | ... | ... | ... | ... |
| 美国 | 2010 | 15049.0 | 150.5 | 2904.5 | 1790.8 | 11482.4 |
| 加拿大 | 2020 | 1647.6 | 28.0 | 397.1 | 150.4 | 1115.4 |
| 法国 | 2020 | 2639.0 | 42.2 | 435.4 | 246.0 | 1879.0 |
| 德国 | 2020 | 3889.7 | 31.1 | 1034.7 | 635.7 | 2462.2 |
| ... | ... | ... | ... | ... | ... | ... |

### 2.1.1 基本条形图

图2.1中的条形图显示了G7国家在2020年的总GDP（数据列表2.1）。在此类图表中，我们有一个度量（GDP值）和一个维度（国家）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_21_0.png)

脚本2.1展示了如何生成图2.1中的条形图。提出的实现基于Matplotlib的Axes.bar()。

脚本2.1：生成基本条形图（图2.1）

```python
"""bar_chart.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/gdp-g7-2010-2020.csv', comment='#')

df = df[df['Year'] == (year := 2020)]
df.sort_values(by='Total', inplace=True, ascending=False)

ax.bar(x=df['Country'], height=df['Total'])

title = f'GDP of the G7 countries in {year}'
subtitle = 'In bn USD. Source: The World Bank.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=25)

fig.savefig('charts/bar-chart.png', dpi=600, bbox_inches='tight')
```

脚本2.1解释

1.  创建一个包含一个子图的图形。请注意，除非另有说明，此处及全书我们使用Matplotlib的显式、面向对象接口（详见附录B）。
2.  读取GDP数据。
3.  按年份筛选数据，并按GDP降序排序。
4.  生成条形图。参数：
    -   x=df['Country'] → 国家名称（条形的水平位置——维度）
    -   height=df['Total'] → 条形高度（显示总GDP——度量）
5.  放置标题和副标题。
6.  保存图表。需注意的参数：
    -   dpi=600 → 图像分辨率，单位为每英寸点数
    -   bbox_inches='tight' → 裁剪图形周围不必要的空白

### 2.1.2 带样式变化的基础条形图

我们现在对代码进行一些调整，使图表看起来更具风格。具体来说，我们移除了框架中除底部外的所有边框线，为条形添加了边框，并在每个条形的顶部显示GDP值（图2.2）。解决方案在脚本2.2中给出。代码的开头和结尾部分与脚本2.1相同；因此我们不再赘述。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_23_0.png)

图2.2：带样式变化的基础条形图（脚本2.2）。度量：GDP（条形高度），维度：国家（x轴刻度标签）

脚本2.2：带样式变化的基础条形图（图2.2）

```python
"""bar_chart_with_style_variations.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/gdp-g7-2010-2020.csv', comment='#')

df = df[df['Year'] == (year := 2020)]
df.sort_values(by='Total', inplace=True, ascending=False)

rects = ax.bar(x=df['Country'], height=df['Total'], linewidth=1,
               edgecolor='black')

ax.bar_label(container=rects, padding=3)

ax.spines[['top', 'right', 'left']].set_visible(False)
ax.get_yaxis().set_visible(False)

title = f'GDP of the G7 countries in {year}'
subtitle = 'In bn USD. Source: The World Bank.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=60)

fig.savefig('charts/bar-chart-with-style-variations.png', dpi=600,
            bbox_inches='tight')
```

> 脚本2.2详解

1.  生成条形图并存储返回值（matplotlib.container.BarContainer的实例）以供后续使用（见第2点）。参数（未提及的参数请参见脚本2.1）：
    -   linewidth=1, edgecolor='black' → 边框宽度和颜色
2.  在每个条形的顶部显示GDP值。参数：
    -   container=rects → 表示要添加标签的条形的BarContainer对象
    -   padding=3 → GDP标签与每个条形顶部的距离（单位：pt）
3.  移除顶部、左侧和右侧的边框线。
4.  移除y轴刻度。

### 2.1.3 并列条形图

在第2.1.1–2.1.2节中，我们展示了基础条形图如何用于类间量级比较。并列条形图则能同时实现类内和类间比较。在这类图表中，我们有一个度量和两个维度：条形按第一个维度的水平进行位置分组，而颜色和/或阴影则表示第二个维度。

图2.3中的示例再次基于G7国家的GDP数据（数据列表2.1）。此图表的目的是比较2010年和2020年各国的GDP值。在此例中，GDP值是度量；而国家和年份分别是第一和第二维度。

# 2020年和2010年G7国家的GDP

单位：十亿美元。来源：世界银行。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_25_0.png)

图2.3：并列条形图（脚本2.3）。度量：GDP（条形高度和标签），维度：国家（x轴刻度标签）和年份（颜色）

尽管在实践中*并列*和*分组*条形图这两个术语可以互换使用，但严格来说，前者应仅限于第二维度为二元的情况。

脚本2.3中提出的实现方案概念相对直接：国家由x轴刻度表示，年份则由对称分布在每个刻度前后的条形表示。为了增强可读性，我们还添加了水平网格线，这是[2]中推荐的可视化风格。

此方案可以轻松扩展到第二维度非二元（分组条形图）的数据集。但请记住，分组条形图的一个潜在问题是杂乱：过多的条形可能会让读者感到困惑。因此，对于每组超过两个条形的情况，应谨慎使用此类图表（另见[3, 图表类型, 并列条形图]中的讨论）。

脚本2.3：并列条形图（图2.3）

```python
"""paired_bar_chart.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/gdp-g7-2010-2020.csv', comment='#')

years = np.sort(df['Year'].unique()); num_years = len(years)

sorted_indices = df[df['Year'] == years[-1]]['Total'].argsort()[::-1]
countries_by_gdp = df[df['Year'] == years[-1]].iloc[sorted_indices]['Country'].to_list()

bar_width = 0.4

offsets = np.linspace(start=0, stop=bar_width*(num_years-1),
                      num=num_years)
offsets = offsets - np.mean(offsets)

x_ticks_pos = np.arange(df['Country'].nunique())

for (year, offset) in zip(years, offsets):

    x_pos = x_ticks_pos + offset

    df_year = df[df['Year'] == year]
    df_data = df_year.iloc[pd.Index(df_year['Country']).get_indexer(
        countries_by_gdp)]

    ax.bar(x=x_pos, height=df_data['Total'], width=bar_width,
           label=f'{year:d}')

ax.set_xticks(ticks=x_ticks_pos)
ax.set_xticklabels(labels=countries_by_gdp)

ax.legend(title='Year')

ax.grid(visible=True, which='major', axis='y')
ax.set_axisbelow(True)

ax.spines[['top', 'right', 'left']].set_visible(False)

title = f'GDP of the G7 countries in {years[-1]} and {years[0]}'
subtitle = f'In bn USD. Source: The World Bank.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=25)

fig.savefig('charts/paired-bar-chart.png', dpi=600, bbox_inches='tight')
```

脚本2.3详解

1.  对年份进行排序，获取年份总数。
2.  按最后可用年份记录的总GDP值对国家进行排序。
3.  设置条形宽度。
4.  计算偏移量，以便将条形交替放置在每个x轴刻度的左右两侧（见第7点）。
5.  定义x轴刻度的位置。
6.  遍历年份，为每个年份创建一组条形。
    7.  将条形对称地放置在每个刻度周围。
    8.  按年份和国家选择数据，并保持第2点中定义的相同排序顺序。
    9.  绘制条形。参数：
        -   x=x_pos → 条形的x坐标
        -   height=df_data['Total'] → 条形高度（与GDP成比例）
        -   width=bar_width → 条形宽度
        -   label=f'{year:d}' → 附加到当前条形组的标签（将显示在图例中；见第11点）
10. 设置x轴刻度的位置和标签。
11. 设置图例。
12. 添加水平网格线。
13. 将网格线置于背景层。

### 2.1.4 堆叠条形图

堆叠条形图是基础条形图（第2.1节）的扩展，其中条形被分解为代表主要类别组成部分的段（堆叠）。这些段通过颜色和/或阴影进行高亮显示，以便于区分。每个条形的总长度是各段长度之和；因此，堆叠条形图特别适合突出显示每个条形内各类别的相对权重[3]。与并列条形图一样，我们有一个度量和两个维度：在这种情况下，第一维度通常表示主要类别，第二维度表示主要类别的子类别。因此，第一维度区分不同的条形，第二维度区分同一条形内的不同段。

图2.4中的示例显示了按部门（即农业、工业、制造业和服务业）细分的G7国家GDP。在此图表中，GDP是度量，国家是第一维度，经济部门是第二维度。

# 2020年G7国家按部门划分的GDP

单位：十亿美元。来源：世界银行。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_28_0.png)

图2.4：堆叠条形图（脚本2.4）。度量：GDP（条形和堆叠高度），维度：国家（x轴刻度标签）和部门（颜色）

生成此图表的一种解决方案是，将每组GDP段视为一个独立的条形图，与其他组共享相同的x轴和y轴。我们可以通过重复调用Matplotlib的Axes.bar()并利用bottom参数来调整每个段底线（基线）的垂直位置来实现这一点。实现在脚本2.4中描述。

脚本2.4：堆叠条形图（图2.4）

```python
"""stacked_bar_chart.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/gdp-g7-2010-2020.csv', comment='#')

df = df[df['Year'] == (year := 2020)]
df.sort_values(by='Total', inplace=True, ascending=False)

gdp_sectors = ['Agriculture', 'Industry', 'Manufacturing', 'Services']
bottom = np.zeros(df['Country'].nunique())
```

### 2.1.5 多重条形图

多重条形图在概念上等同于堆叠条形图，区别在于构成每个条形的各部分被分离开来，并放置到独立的子图中（图 2.5）。这些子图被排列成一个垂直阵列，并且第一维度的类别保持对齐。这种布局便于比较第二维度（本例中为 GDP 部门）各类别之间的数值。更一般地，将图表细分为更小子图的方法被称为*小多图* [3]，本书其他部分也将使用此方法。

# 2020年G7国家各部门GDP
单位：十亿美元。来源：世界银行。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_30_0.png)

图 2.5：多重条形图（脚本 2.5）。度量：GDP（条形高度），维度：国家（x轴刻度标签）和部门（子图 + 子图标签和颜色）

在脚本 2.5 的解决方案中，我们首先生成子图作为条形图的占位符，然后再次使用 `Axes.bar()` 来绘制条形。

# 脚本 2.5：多重条形图（图 2.5）

```python
"""multiple_bar_chart.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

df = pd.read_csv('data/gdp-g7-2010-2020.csv', comment='#')

df = df[df['Year'] == (year := 2020)]
df.sort_values(by='Total', inplace=True, ascending=False)

gdp_sectors = ['Agriculture', 'Industry', 'Manufacturing', 'Services']

grid_spec = {'hspace':0.5}
fig, axes = plt.subplots(nrows=len(gdp_sectors), ncols=1,
                        gridspec_kw=grid_spec)

cpalette = ['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728']

max_val = df[gdp_sectors].max().max()

axes_gdp_sectors_and_colours = zip(axes, gdp_sectors, cpalette)

for ax, gdp_sector, colour in axes_gdp_sectors_and_colours:
    rects = ax.bar(x=df['Country'], height=df[gdp_sector], color=colour,
                   edgecolor='black')
    ax.set_ylim([0,max_val])
    ax.bar_label(container=rects, padding=3)
    ax.spines[['top', 'right', 'left']].set_visible(False)
    ax.get_yaxis().set_visible(False)
    ax.text(x=1.0, y=1.0, s=gdp_sector, ha='right', va='top',
            transform=ax.transAxes, color=colour)

for ax in axes.flatten()[:-1]:
    ax.set_xticklabels([])

title = f'GDP of the G7 countries by sector in {year}'
subtitle = f'In bn USD. Source: The World Bank.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=55)

fig.savefig('charts/multiple-bar-chart.png', dpi=600, bbox_inches='tight')
```

脚本 2.5 解释

1.  为每个 GDP 部门创建一个子图（关于 `grid_spec` 的含义，请参阅脚本 B.3 的注释）。
2.  定义一个定性调色板，颜色数量与 GDP 部门数量相同（关于调色板以及如何在 Matplotlib 中定义颜色的讨论，请参阅附录 B–C）。
3.  存储按 GDP 部门和国家划分的最大值，以便统一缩放 y 轴（见第 6 点）。
4.  将子图、GDP 部门和颜色打包成一个可迭代对象。
5.  遍历各个 GDP 部门。
6.  绘制当前 GDP 部门的条形图。
7.  调整 y 轴缩放。
8.  在条形顶部显示 GDP 值。
9.  通过 `Axes.text()` 手动添加 GDP 部门标签。参数：
    -   `x=1.0`, `y=1.0` → 文本锚点在 `transform` 定义的参考系中的坐标。
    -   `s=gdp_sector` → 要显示的文本。
    -   `ha='right'`, `va='top'` → 文本相对于锚点的位置（锚点位于文本的右侧和上方）。
    -   `transform=ax.transAxes` → 文本锚点的坐标以 Axes 参考系给出，因此 `x=1.0`, `y=1.0` 对应于子图的右上角。
10. 从除最底部子图外的所有子图中移除刻度标签。

### 2.1.6 水平条形图

水平条形图仅仅是垂直条形图旋转 90° 的结果。两种图表在概念上没有区别，只是当第一维度的类别名称较长时，水平条形图更可取。原因是图表左侧有更多空间来容纳类别标签 [2, 4]。图 2.6 中的水平条形图是图 2.1 中垂直条形图的旋转版本。
Matplotlib 的 `Axes.barh()` 可以轻松生成水平条形图，如脚本 2.6 所示。请注意，代码的大部分内容已在前面的示例中解释过；因此我们不再赘述。

脚本 2.6：水平条形图（图 2.6）

```python
"""horizontal_bar_chart.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/gdp-g7-2010-2020.csv', comment='#')
df = df[df['Year'] == (year := 2020)]

df.sort_values(by='Total', inplace=True, ascending=True)

ax.barh(y=df['Country'], width=df['Total'])

ax.spines[['top', 'bottom', 'right']].set_visible(False)

ax.grid(visible=True, which='major', axis='x')
ax.set_axisbelow(True)

title = f'GDP of the G7 countries in {year}'
subtitle = 'In bn USD. Source: The World Bank.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=10)

fig.savefig('charts/horizontal-bar-chart.png', dpi=600,
            bbox_inches='tight')
```

**脚本 2.6 解释**

1.  将 GDP 值按升序排序，以便最长的条形位于图表顶部。
2.  创建水平条形图。参数：
    -   `y=df['Country']` → 条形的 y 坐标
    -   `width=df['Total']` → 条形长度

![](img/fb3f980dd876ecdd28627fd7231b7ac1_33_0.png)

图 2.6：水平条形图（脚本 2.6）。度量：GDP（条形长度），维度：国家（y轴刻度标签）

## 2.2 气泡图

气泡图是另一种用于比较和可视化某个维度（通常由分类变量表示，通常是非二元的）各层级量级的技术。这种图表由一组圆圈（气泡）组成，每个类别对应一个圆圈。每个圆圈的面积与要表示的变量值（度量）成正比，而颜色和标签则表示类别（维度）。图表的排列方式使得没有两个圆圈重叠，并且一些（或全部）圆圈彼此相切（因此得名“packed”）。

图 2.7 中的示例展示了如何再次使用气泡图来显示 2020 年 G7 国家的 GDP（数据列表 2.1）。请注意，圆圈的整体空间布局无关紧要：我们可以改变两个或多个圆圈的相对位置，而不会改变图表的信息内容。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_34_0.png)

图 2.7：气泡图（脚本 2.7）。度量：GDP（气泡面积和标签），维度：国家（气泡颜色和标签）

其实现依赖于 `packed_bubble` 包 [5]，并在脚本 2.7 中进行了说明。

## 脚本 2.7：气泡图（图 2.7）

```python
"""packed_bubble_chart.py"""
import matplotlib.pyplot as plt
from matplotlib import colormaps
from matplotlib.colors import rgb2hex
import pandas as pd
from packed_bubbles import BubbleChart
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, subplot_kw={'aspect':'equal'})

df = pd.read_csv('data/gdp-g7-2010-2020.csv', comment='#')
df = df[df['Year'] == (year := 2020)]
df.sort_values(by='Total', inplace=True, ascending=False)

df['Labels'] = (df['Country'] + '\n(' +
                df['Total'].map('{:.1f}'.format) + ')')

cpalette = colormaps['Set3'].resampled(lutsize=df['Country'].nunique())

colour_codes = [rgb2hex(c) for c in cpalette.colors]

bubble_chart = BubbleChart(area=df['Total'], bubble_spacing=0.0)

bubble_chart.collapse()

bubble_chart.plot(ax=ax, labels=df['Labels'].to_list(),
                  colors=colour_codes)

ax.set_axis_off()

ax.autoscale_view()

title = f'GDP of the G7 countries in {year}'
subtitle = 'In bn USD. Source: The World Bank.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=100)

fig.savefig('charts/packed-bubble-chart.png', dpi=600,
            bbox_inches='tight')
```

## 脚本 2.7 详解

1.  创建一个包含单个子图的图形。参数：
    - `subplot_kw={'aspect':'equal'}` → 设置 x 轴和 y 轴相同的缩放比例，使气泡呈圆形。
2.  生成将显示在每个气泡中的文本。
3.  获取一个预定义的定性调色板（'Set3'），并将其降采样，使其条目数量与国家数量相同。
4.  将调色板的条目转换为与 `packed_bubbles` 兼容的格式（关于如何表示颜色，另见附录 C）。
5.  创建气泡图。参数：
    - `area=df['Total']` → 气泡的面积
    - `bubble_spacing=0.0` → 折叠后气泡之间的最小间距（我们使用 0.0 以实现相切气泡）
6.  将气泡向图表的质心折叠。
7.  在目标坐标轴中显示图表。参数：
    - `ax=ax` → 目标坐标轴
    - `labels=df['Country'].to_list(), colors=colour_codes` → 每个气泡的标签和颜色
8.  隐藏 x 轴和 y 轴的所有视觉元素。
9.  根据内容调整绘图限制。

## 参考文献

1.  The World Bank (2023) World Development Indicators: Structure of value added. Available Online at http://wdi.worldbank.org/table/4.2. Last Updated on 26 October 2023. Accessed 11 November 2023
2.  Wilke CO (2019) Fundamentals of data visualization. A primer on making informative and compelling figures. 1st edn. O'Reilly Media, Sebastopol
3.  Schwabish J (2021) Better data visualizations. A guide for scholars, researchers and wonks. Columbia University Press, New York
4.  Esselman A (2022) Which bar chart orientation should I use? In Storytelling with data/You asked. Available Online at https://www.storytellingwithdata.com/blog/2022/1/21/which-bar-orientation-should-i-use. Accessed 16 December 2023
5.  Hunter J, Dale D, Firing E, Droettboom M, The Matplotlib development team. Packed-bubble chart. Available Online at https://matplotlib.org/stable/gallery/misc/packed_bubbles.html. Accessed 11 November 2022

# 第 3 章
## 比例

本章的主题是比例的可视化，即部分与整体的关系。因此，我们面临的情况是数据可以被划分为一组类别，例如性别、国籍、年龄组等。类别通常表示为分类变量；比例值表示为连续变量，其值在 [0, 1] 范围内，或等效地表示为百分比，其约束条件是它们的总和为 1（或 100%）。因此，在这种类型的图表中，我们通常有一个度量（代表分数或百分比）和一个（偶尔更多）维度。总体目标是强调类别的相对重要性，同时引起读者对每个类别在总量中所占份额的关注。我们介绍了不同的比例可视化工具；这些工具包括*饼图、环形图、华夫饼图、百分比堆积条形图、百分比发散堆积条形图和树状图*。

### 3.1 饼图

饼图是表示比例最受欢迎的图表类型之一。饼图是一个被划分为径向切片（*楔形*）的圆，其中每个楔形代表一个类别（图 3.2、3.3、3.4）。每个楔形的弧长（因此是中心角和面积）与相应类别的份额成正比，而颜色表示类别。苏格兰统计学家威廉·普莱费尔被认为在十九世纪初首次引入了饼图。图 3.1 展示了普莱费尔《统计概要》[1] 中的一个早期饼图。

在接下来的例子中，我们展示了如何生成 2022 年美国年龄分布的饼图（数据列表 3.1）。在这种情况下，我们有一个度量（每个年龄组占总量的比例）和一个维度，即年龄组（每个年龄组代表一个类别）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_38_0.png)

图 3.1：普莱费尔《统计概要》中早期饼图的示例。（来源：Wikimedia Commons [2]，公共领域）

数据列表 3.1：2022 年美国年龄分布。人口值以千为单位，年龄组以年为单位。（来源：美国人口普查局 [3]，公共领域。年龄组根据原始数据修改）

| Age_group | Population |
| :--- | :--- |
| 0-4 | 18539 |
| 5-14 | 41459 |
| 15-24 | 42266 |
| 25-34 | 44583 |
| 35-44 | 43190 |
| 45-54 | 40130 |
| 55-64 | 42178 |
| 65+ | 56193 |

#### 3.1.1 基本饼图

图 3.2 展示了一个基于数据列表 3.1 中报告数据的饼图示例。脚本 3.1 中提出的实现依赖于 Matplotlib 的 `Axes.pie()`。

# 2022 年美国按年龄组划分的人口

来源：美国人口普查局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_39_0.png)

图 3.2：基本饼图（脚本 3.1）。度量：比例（楔形面积和标签），维度：年龄组（颜色和标签）

## 脚本 3.1：基本饼图（图 3.2）

```python
"""pie_chart.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/age-distribution-usa-2022.csv', comment='#')
df['Percentage'] = 100*df['Population']/df['Population'].sum()

df['labels'] = (df['Age_group'] + '\n' +
                df['Percentage'].map('({:3.1f}%)'.format))

textprops = {'ha':'center', 'va':'center'}
wedgeprops = {'linewidth':1.5, 'edgecolor':'white'}

ax.pie(x=df['Population'], labels=df['labels'].to_list(),
       wedgeprops=wedgeprops, textprops=textprops, labeldistance=1.18)

title = f'Population of the United States by age group (2022)'
subtitle = 'Source: US Census Bureau.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=25)

fig.savefig('charts/pie-chart.png', dpi=600, bbox_inches='tight')
```

## 脚本 3.1 详解

1.  加载数据并计算每个年龄组的百分比。
2.  生成将显示在每个楔形旁边的标签。
3.  打包标签和楔形的样式设置：
    - `textprops = {'ha':'center', 'va':'center'}` → 将文本水平和垂直居中。
    - `wedgeprops= {'linewidth':1.5, 'edgecolor':'white'}` → 楔形边框的宽度和颜色。
4.  创建饼图。参数：
    - `x=df['Population']` → 楔形的大小
    - `labels=df['Age_group']` → 楔形标签
    - `wedgeprops=wedgeprops, textprops=textprops` → 楔形样式
    - `labeldistance=1.18` → 标签距离饼图中心的径向距离

#### 3.1.2 带侧边图例的饼图

我们现在考虑第 3.1.1 节中介绍的饼图的一个变体，其中标签不再显示在楔形旁边，而是在侧边图例中（图 3.3）。该过程在脚本 3.2 中进行了示例说明。请注意，代码的第一部分与脚本 3.1 相同，因此不再进一步注释。

## 脚本 3.2：带侧边图例的饼图（图 3.3）

```python
"""pie_chart_side_legend.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows = 1, ncol = 1)

df = pd.read_csv('data/age-distribution-usa-2022.csv', comment='#')
df['Percentage'] = 100*df['Population']/df['Population'].sum()

df['labels'] = (df['Age_group'] + ' ' +
                df['Percentage'].map('({:3.1f}%)'.format))

wedgeprops = {'linewidth':1.5, 'edgecolor':'white'}

ax.pie(x=df['Population'], labels=None, wedgeprops=wedgeprops)

fig.legend(labels=df['labels'].to_list(), title='Age group',
           bbox_to_anchor=(1,0.5), loc='center right',
           frameon=False)
```

### 3.1 饼图

```python
title = f'Population of the United States by age group (2022)'
subtitle = 'Source: US Census Bureau.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=120)

fig.savefig('charts/pie-chart-side-legend.png', dpi=600,
            bbox_inches='tight')
```

**脚本 3.2 详解**

1.  创建饼图。操作与脚本 3.1 相同，但传入 `labels=None` 以防止扇区显示标签。
2.  添加图例。参数说明：
    -   `labels=labels` → 标签。
    -   `title='Age group'` → 图例标题。
    -   `bbox_to_anchor=(1, 0.5)` → 图例锚点在图表空间中的位置（x 和 y 坐标）。图例的右边界将与图表的右边缘对齐（x = 1.0），并且图例在垂直方向上居中（y = 0.5）。
    -   `loc='center right'` → 图例锚点相对于图例主体的位置。
    -   `frameon=False` → 图例周围无边框。

# 美国按年龄组划分的人口（2022年）

来源：美国人口普查局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_41_0.png)

图 3.3：带侧边图例的饼图（脚本 3.2）。度量：比例（扇区面积），维度：年龄组（颜色）

#### 3.1.3 分离扇区

我们可以利用 `Axes.pie()` 的 `explode` 参数轻松地从饼图中分离出一个或多个扇区。这个可迭代对象指定了每个扇区沿径向方向远离图表中心的程度。其值以半径的分数形式给出。

在图 3.2 中，我们将最后三个年龄组的扇区从饼图中分离出来。为此，我们按照脚本 3.3 所示修改脚本 3.1。同样，对于此处未注释的代码部分，我们请读者参考脚本 3.1。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_42_0.png)

图 3.4：分离扇区（脚本 3.1）。度量：比例（扇区面积和标签），维度：年龄组（颜色和标签）

```python
"""pie_chart_exploded.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows = 1, ncols = 1)

df = pd.read_csv('data/age-distribution-usa-2022.csv', comment='#')
df['Percentage'] = 100*df['Population']/df['Population'].sum()

labels = list()
for _, row in df.iterrows():
    labels.append(f'{row["Age_group"]}\n({row["Percentage"]:3.1f}%)')

textprops = {'ha':'center', 'va':'center'}
wedgeprops = {'linewidth':1.5, 'edgecolor':'white'}

offsets = np.zeros(len(labels));
offsets[-3::] = 0.05

ax.pie(x=df['Population'], labels=labels, wedgeprops=wedgeprops,
       textprops=textprops, labeldistance=1.18, explode=offsets)

title = f'Population of the United States by age group (2022)'
subtitle = 'Source: US Census Bureau.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=25)

fig.savefig('charts/pie-chart-exploded.png', dpi=600,
            bbox_inches='tight')
```

> **脚本 3.3 详解**

1.  定义我们想要分离的每个扇区的偏移量。偏移值以饼图半径的分数形式表示。
2.  创建饼图，并使用 `explode` 参数按照第 1 步定义的量分离最后三个扇区。

### 3.2 环形图

环形图是饼图的一种图形变体，主要区别在于整体形状是环形而非圆形（图 3.5）。
对脚本 3.1 的第 3 点进行一个小调整，就可以非常简单地创建一个环形图，如代码片段 3.1 所示。关键参数是传递给 Matplotlib 的 `Axes.pie()` 的 `'width':0.3`，其效果是将扇区的径向宽度设置为 0.3，即饼图半径的 30%。

```
代码片段 3.1：环形图（修改自脚本 3.1）
wedgeprops = {'linewidth':1.5, 'edgecolor':'white', 'width':0.3}
```

# 美国按年龄组划分的人口，2022年

来源：美国人口普查局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_44_0.png)

图 3.5：环形图（由代码片段 3.1 修改的脚本 3.1）。度量：比例，维度：年龄组

### 3.3 半环形图

半环形图本质上是环形图，但圆的一半被切掉了。原始环形图通常水平切成两半，保留上半部分。这种图表非常常用于表示议会的组成。在下面的例子中，我们确实考虑了 2022 年英国下议院的组成（图 3.6）；源数据如数据列表 3.2 所示。

**数据列表 3.2：** 2022 年英国下议院组成。字段说明：**Party** = 政党名称；**Abbreviation** = 政党识别缩写；**Colour**：用于表示政党的颜色（另见附录 C）。（来源：英国议会 [4]。包含根据 [Open Parliament Licence v3.0](https://www.parliament.uk/site-information/copyright-parliament/open-parliament-licence/) 许可的议会信息。颜色由作者添加）

| 政党 | 缩写 | 席位 | 颜色 |
| :--- | :--- | :--- | :--- |
| 保守党 | CON | 356 | 皇家蓝 |
| 工党 | LAB | 196 | 红色 |
| 苏格兰民族党 | SNP | 44 | 黄色 |
| 自由民主党 | LD | 14 | 橙色 |
| 其他 | Others | 40 | 灰色 |
| 总计 | TOT | 650 | 黑色 |

# 英国下议院组成，2022年

来源：英国议会。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_45_0.png)

图 3.6：半环形图（脚本 3.4）。度量：席位数，维度：政党

我们创建半环形图的步骤是生成一个环形图，其中包含一个跨越环形图下半部分的虚拟扇区。然后移除该虚拟扇区，只保留图表的上半部分。脚本 3.4 描述了实现过程。

# 脚本 3.4：半环形图（图 3.6）

```python
"""semi_doughnut_chart.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows = 1, ncols = 1)

df = pd.read_csv('data/uk-house-of-commons-2022.csv', comment='#')

df['labels'] = (df['Abbreviation'] + ' ' + df['Seats'].map('{:d}'.format))

textprops = {'ha':'center', 'va':'center'}
wedgeprops = {'linewidth':1.5, 'edgecolor':'white', 'width':0.4}

wedges, text = ax.pie(x=df['Seats'], labels=df['labels'].to_list(),
                      colors=df['Colour'], wedgeprops=wedgeprops,
                      textprops=textprops, labeldistance=1.25)

wedges[-1].set_visible(False); text[-1].set_visible(False)

df = df[df['Party'] != 'Total']
legend = fig.legend(labels=df['Party'], loc='center',
                   bbox_to_anchor=(0.5, 0.35), ncol=3, frameon=False)

title = f'Composition of the House of Commons, UK, 2022'
subtitle = 'Source: UK Parliament.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=25, v_offset=15)

fig.savefig('charts/semi-doughnut-chart.png', dpi=600,
            bbox_inches='tight')
```

**脚本 3.4 详解**

1.  读取数据。
2.  让标签显示政党缩写和席位数。
3.  创建环形图（另见脚本 3.1 的第 4 点）。注意：
    -   我们获取了数据集（数据列表 3.2）中的所有记录，包括“总计”记录——这构成了虚拟扇区。请注意，虚拟扇区的颜色无关紧要，因为该扇区将被移除（见第 4 点）。
    -   我们检索返回的值（`wedges`，`text`）以供后续使用（见第 4 点）。
4.  隐藏虚拟扇区及其标签。
5.  显示图例，其中包含除“总计”以外的所有条目。

### 3.4 华夫饼图

华夫饼图，有时称为*方形饼图*或*网格图* [5]，由方形或矩形单元格的网格组成。网格中的每个单元格代表总数据的某个百分比，而整个网格代表完整数据。颜色和/或色调表示类别，类别由具有相同填充的连续单元格簇表示。每个簇中的单元格数量与该类别占整体的份额成正比。为了便于理解，建议选择网格的总大小为一个简单的数字（100 个单元格是典型值）。图 3.7 中的示例再次显示了 2022 年美国按年龄组划分的人口分布（数据列表 3.1）。

请注意，这种表示形式的离散性质要求将原始数据转换为一组自然数（每个类别的单元格数），同时保持类别之间的比例与原始数据相似。这个过程被称为*分配* [6]。

在实现层面，华夫饼图可以看作是热图（第 9.3 节将详细介绍）的一种变体，具有以下显著特征：a) 调色板是定性的，b) 颜色表示类别，c) 表示相同类别的单元格是连续的。脚本 3.5 中提出的解决方案依赖于 `seaborn.heatmap()`。

## 美国按年龄组划分的人口（2022年）

来源：美国人口普查局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_47_0.png)

年龄组
- 0-5岁（5.6%）
- 5-14岁（12.6%）
- 15-24岁（12.9%）
- 25-34岁（13.6%）
- 35-44岁（13.1%）
- 45-54岁（12.2%）
- 55-64岁（12.8%）
- 65岁以上（17.1%）

图 3.7：华夫饼图（脚本 3.5）。度量：比例（每个簇的方格数；一个方格 ≈1%），维度：年龄组（颜色）

Seaborn的[7]方法用于生成热力图。对于分配，我们使用Voting [8]，一个用于选举配额、投票度量和分配方法的Python库。

脚本 3.5：华夫饼图（图 3.7）

```
"""waffle_chart.py"""
import matplotlib as mpl
import matplotlib.pyplot as plt
from matplotlib.patches import Patch
import pandas as pd
import seaborn as sns
import numpy as np
from mpl_ornaments.titles import set_title_and_subtitle
from voting.apportionment import huntington_hill as apportion

fig, ax = plt.subplots(nrows = 1, ncols = 1)

df = pd.read_csv('data/age-distribution-usa-2022.csv', comment='#')
df['Percentage'] = 100*df['Population']/df['Population'].sum()

df['Labels'] = (df['Age_group'] + ' ' +
                df['Percentage'].map('({:3.1f}%)'.format))

cmap = mpl.colormaps['tab10'].resampled(df.shape[0])

grid = np.zeros(shape=(10,10))

df['Apportionement'] = apportion(votes=df['Population'], seats=grid.size)

grid_data = []
for idx in df.index:
    grid_data.extend([idx]*df.iloc[idx]['Apportionement'])
grid = np.array(grid_data).reshape(grid.shape)

sns.heatmap(data=grid, ax=ax, linewidths=1.5, cmap=cmap, cbar=False)

ax.set_axis_off()
ax.set_aspect('equal')

handles = [Patch(color=cmap.colors[idx]) for idx in df.index]

ax.legend(handles=handles, labels=df['Labels'].tolist(), ncols=1,
          borderpad=1.2, bbox_to_anchor=(1.0, 0.5), loc='center left',
          frameon=False, title='Age group')

title = f'Population of the United States by age group (2022)'
subtitle = 'Source: US Census Bureau.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=102)

fig.savefig('charts/waffle-chart.png', dpi=600, bbox_inches='tight')
```

## 脚本 3.5 解释

1.  选择一个定性调色板，其条目数与年龄组数量相同。
2.  定义一个 10 × 10 的空网格（即华夫饼）。
3.  执行分配，即为每个年龄组确定与其规模成比例的方格数（详情另见Voting的文档[8]）。将结果存储在数据框的专用列中。
4.  使用分配的数据填充网格。假设有 $n$ 个类别（年龄组），表示为 $C_0, \dots, C_{n-1}$，并令 $|C_i|$ 表示第 $i$ 个类别的分配方格数。步骤4之后，变量 `grid` 将按列顺序包含：$|C_0|$ 个值为0的连续元素，$|C_1|$ 个值为1的连续元素，依此类推。
5.  生成华夫饼图（另见脚本 9.4 与热力图的比较）。参数：
    - data=grid → 数据（需要是矩形数组或可强制转换为矩形数组的二维数据集）。
    - ax=ax → 目标坐标轴。
    - linewidths=1.5 → 分隔每个单元格的线条宽度（单位：pt）。
    - cmap=cmap → 定义从值到颜色空间映射的颜色图。
    - cbar=False → 不绘制颜色条。
6.  隐藏两个坐标轴的所有视觉组件。
7.  将x轴和y轴设置为相同的比例，以创建方形单元格。
8.  生成将出现在图例中的颜色图块。

关于此处未注释的代码部分（特别是数据读取和图例放置），请参考脚本 3.1 和 3.2 的说明。

#### 3.4.1 多个华夫饼图

有时将多个华夫饼图排列成矩阵是方便的，这种方案导致我们有两个维度：华夫饼内部维度和华夫饼之间维度。当华夫饼内部维度是二元时，这种布局特别有效，例如当我们想显示具有某种特征的人口比例以及该比例如何在不同群体之间变化时。在这种情况下，每个华夫饼将有两个簇，分别代表具有该特征的人口比例和不具有该特征的人口比例。

例如，图 3.8 显示了G7国家中受过高等教育的成年人口百分比。该图表基于数据列表 3.3 中报告的数据。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_49_0.png)

图 3.8：多个华夫饼图（脚本 3.6）。度量：受过高等教育的人的比例（每个华夫饼中深色方格的数量；一个方格 ≈1%），维度：是否受过高等教育（颜色），以及国家（华夫饼标题）

数据列表 3.3：选定G20国家的成人教育水平和支出（高等教育）（2020年或最新可用数据）。字段说明：Abs_spending = 每名学生的绝对年度支出（美元/年），Rel_spending = 每名学生的相对年度支出（占该国GDP的比例），Tertiary_educated = 拥有高等教育学位的成年人口（25-64岁）百分比。（来源：OECD数据[9, 10]，根据OECD条款和条件提供。数据格式由作者重新整理）

| 国家代码 | 国家名称 | 绝对支出 | 相对支出 | 高等教育比例 |
| :--- | :--- | :--- | :--- | :--- |
| CAN | 加拿大 | 24362.68 | 2.3718591 | 64.386749 |
| DEU | 德国 | 20759.91 | 1.344276 | 34.876732 |
| FRA | 法国 | 18879.869 | 1.608725 | 49.449242 |
| GBR | 英国 | 29533.52 | 2.0621929 | 55.833538 |
| ITA | 意大利 | 12663.27 | 1.013808 | 12.822833 |
| JPN | 日本 | 19676.02 | 1.378301 | 45.491524 |
| KOR | 韩国 | 12225.23 | 1.555934 | 69.812752 |
| MEX | 墨西哥 | 5886.686 | 1.2482311 | 25.290871 |
| RUS | 俄罗斯 | 9024.109 | 0.9988661 | 62.09024 |
| TUR | 土耳其 | 9287.793 | 1.536371 | 10.765223 |
| USA | 美国 | 36172.02 | 2.5163031 | 51.856071 |

在这种情况下，有一个度量（受过高等教育的人的比例）和两个维度：是否受过高等教育的属性（华夫饼内部维度），以及国家（华夫饼之间维度）。
脚本 3.6 中提出的实现追溯了脚本 3.5 中展示的实现，主要区别在于我们将图形分解为子图，并在每个子图中生成一个华夫饼图（小多图）。

脚本 3.6：多个华夫饼图（图 3.8）

```
"""waffle_chart_multiple.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

country_codes_g7 = ['CAN', 'DEU', 'FRA', 'GBR', 'ITA', 'JPN', 'USA']
df = pd.read_csv('data/education-spending-and-level-g20.csv', comment='#')
df = df[df['Country_code'].isin(country_codes_g7)]
df.sort_values(by='Tertiary_educated', ascending=False, inplace=True)

cpalette = ['#f0e998', '#9b976e']

ncols = 4
nrows = np.ceil(len(country_codes_g7)/ncols).astype(int)
grid_spec = {'hspace': -0.3, 'wspace': 0.2}
fig, axes = plt.subplots(nrows=nrows, ncols=ncols, gridspec_kw=grid_spec)
axes = axes.flatten()

for idx, (_, row) in enumerate(df.iterrows()):
    rounded_percentage = np.round(row['Tertiary_educated']).astype(int)

    grid = np.ones(shape=(10,10))
    grid.reshape(-1)[0:(100-rounded_percentage)] = 0

    sns.heatmap(data=grid, ax=axes[idx], linewidths=1.5, cmap=cpalette,
                cbar=False)

    axes[idx].set_title(label=(f'{row["Country_name"]} '
                               f'({row["Tertiary_educated"]:3.1f}%)'),
                        fontsize=10)
for ax in axes:
    ax.set_axis_off()
    ax.set_aspect('equal')

title = f'Fraction of tertiary-educated people in the G7'
subtitle = 'Source: OECD Data (2020 or latest available)'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=60, v_offset=20)

fig.savefig('charts/waffle-chart-multiple.png', dpi=600,
            bbox_inches='tight')
```

## 脚本 3.6 解释

1.  读取数据，筛选G7国家，并按受过高等教育的人的百分比降序对国家进行排序。
2.  定义一个二元的、定性的调色板。
3.  创建一个包含七个子图的图形，排列成四列。使用 `grid_spec` 调整子图之间的水平和垂直间距（另见附录B了解操作方法）。
4.  遍历G7国家。
5.  将受过高等教育的人的百分比四舍五入到最接近的整数，以获得相应簇的方格数（分配）。
6.  填充网格（见脚本 3.7 的第4点）。
7.  为当前国家生成华夫饼图（见脚本 3.7 的第5点）。
8.  为当前华夫饼图添加标题。
9.  将所有子图的x轴和y轴设置为相同的比例，以创建方形单元格。

关于此处未讨论的代码部分，请参考脚本 3.5 的注释。

### 3.5 百分比堆积条形图

百分比堆积条形图是堆积条形图（第2.1.4节）的一种变体，其中每个条形中的各段总和为100%。因此，单个的百分比堆积条形（图3.9）等同于一个饼图，其中条形的各段扮演着与饼图扇区相同的角色。虽然可以创建一个仅包含单个百分比堆积条形的图表（这种情况下该图表将等同于饼图），但更典型的情况是在一个图表中包含多个百分比堆积条形。与堆积条形图一样，这里有一个度量和两个维度；第一个维度将数据在条形之间进行划分，第二个维度则在条形内部进行划分。这些维度可以是分类变量或数值离散变量。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_52_0.png)

图3.9：百分比堆积条形图（脚本3.7）。度量：受访者百分比（每个段的长度）。维度：受访者自述的对该主题的信心程度（y轴刻度标签），感知到的人工智能能够帮助发现新癌症药物的可能性（颜色）

图3.9中的示例展示了在可预见的未来，人工智能（AI）将帮助发现新癌症治疗方法的感知可能性。该调查于2023年对超过一千名AI和癌症研究人员的样本进行[11]。度量是回复的百分比；维度是受访者自述的对该主题的信心程度（一些、良好和高度了解）以及感知到的人工智能能够帮助发现新癌症药物的可能性（不太可能、10年内可能和10年后可能）。源数据在数据列表3.4中呈现。

数据列表3.4：感知到的人工智能能够帮助发现新癌症药物的可能性。字段说明：Knowledge = 自述的对该主题的信心程度；Unlikely, Before 10 yr 和 After 10 yr：认为结果不太可能、10年内可能或10年后可能的受访者人数。（来源：[11]，基于 Attribution 4.0 International (CC BY 4.0) 许可提供）

| Knowledge | Unlikely | Before 10 yr | After 10 yr |
|---|---|---|---|
| Some knowledge | 22 | 110 | 136 |
| Good knowledge | 24 | 163 | 225 |
| High knowledge | 17 | 80 | 153 |

脚本3.7中提出的解决方案与用于堆积条形图（第2.1.4节）的方案等同，主要区别在于本例中条形是水平绘制的。该实现依赖于Matplotlib的Axes.barh()。

脚本3.7：百分比堆积条形图（脚本3.7）

```python
"""hundred_percent_stacked_bar_chart.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(5,6.0))

df = pd.read_csv('data/ai-discovery-new-drugs.csv', comment='#')
likelihood_levels = ['Unlikely', 'Before 10 yr', 'After 10 yr']

row_totals = df[likelihood_levels].sum(axis=1)
df[likelihood_levels] = 100*df[likelihood_levels].div(row_totals, axis=0)

left = np.zeros(df['Knowledge'].nunique())

for likelihood_level in likelihood_levels:
    perceived_likelihood = df[likelihood_level]
    ax.barh(y=df['Knowledge'], width=perceived_likelihood, height=0.5,
            left=left, label=likelihood_level)
    left = left + perceived_likelihood

ax.set_xlabel('% of replies')
ax.spines[['right', 'top']].set_visible(False)
ax.legend(ncols=len(likelihood_levels), bbox_to_anchor=(0.5, 1.0),
          loc='center', frameon=False)

title = 'Will artificial intelligence help discover new cancer drugs?'
subtitle = 'By familiarity with the subject. Source: Cabral et al., ' + \
           'Curr. Oncol., 2023.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=-30)

fig.savefig('charts/hundred-percent-stacked-bar-chart.png',
            bbox_inches='tight', dpi=600)
```

脚本3.7详解

1.  读取数据并设置条形内变量的水平。
2.  将绝对计数转换为百分比。
3.  使用`left`变量存储条形段沿x轴的起始位置（基线）。
4.  遍历条形内变量（AI驱动发现新癌症药物的感知可能性）的各个水平。
5.  绘制当前条形内变量水平的条形段。参数：
    -   `y=df['Knowledge']` → 条形段的y坐标（垂直位置）（自述的主题信心水平）
    -   `width=perceived_likelihood` → 条形段的水平长度（AI帮助发现新药物的感知可能性）
    -   `height=0.5` → 条形的高度
    -   `left=left` → 条形段左侧的x坐标（水平位置）
    -   `label=level_secondary` → 标记条形内变量水平的标签（将显示在图例中）
6.  更新条形段左侧的x坐标。
7.  调整图表的整体外观并放置图例。

### 3.6 发散型百分比堆积条形图

与非发散型对应图表相比，发散型百分比堆积条形图的条形围绕一个垂直基线居中，该基线代表数据中的传统零点（图3.10）。这种类型的图表通过将条形段堆叠在基线的左侧和右侧，来描绘条形内变量的负值和正值的分布情况。类似于百分比堆积条形图，我们有一个度量和两个维度；然而，在这种情况下，条形内变量需要是有序的，并且应该具有一个有意义的零点。

# 哪种AI应用在癌症治疗中更可能成功？

调查后十年内。来源：Cabral et al., Curr. Oncol., 2023.

![](img/fb3f980dd876ecdd28627fd7231b7ac1_55_0.png)

图3.10：百分比发散型堆积条形图（脚本3.8）。度量：参与者给出的回复百分比（每个段的长度）。维度：AI在癌症护理中的应用领域（y轴刻度标签），感知到的AI在该应用领域成功的可能性（颜色）

发散型百分比堆积条形图的一个常见用途是报告李克特量表调查的结果，其中参与者被要求表达他们对某个陈述的同意程度，或对某项服务或产品的满意度[12]。回复通常在一个五点或七点量表上进行排序，从强烈不同意/最差到强烈同意/最好（示例见数据列表3.5）。

数据列表3.5：按调查后十年内成功可能性排序的人工智能在癌症护理中的应用。字段说明：Application = AI在癌症护理中的应用；1,...,5：回复百分比（1 = 最不可能，5 = 最可能）。（来源：[11]，基于 Attribution 4.0 International (CC BY 4.0) 许可提供）

| Application | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Drug discovery | 29.19 | 19.75 | 22.61 | 12.17 | 16.27 |
| Early detection | 9.03 | 9.03 | 15.31 | 28.61 | 38.02 |
| Diagnostics | 6.61 | 9.06 | 15.3 | 36.35 | 32.68 |
| Therapy admin. | 23.77 | 36.01 | 21.97 | 12.48 | 5.76 |
| Follow-up | 26.44 | 22.94 | 27.91 | 13.11 | 9.6 |

图3.10中的百分比发散型堆积条形图展示了关于哪些AI应用在调查后十年内更可能在癌症治疗中取得成功的同意程度。该调查是在第3.5节描述的相同样本人群中进行的；回复在一个从一到五的量表上进行排序（数据列表3.5）。度量是参与者给出的回复百分比（数值连续型）；第一个维度是AI在癌症护理中的应用领域（分类型），第二个维度是感知到的可能性，量表从1到5（数值离散型，有序）。

脚本3.8中提出的实现方案与脚本3.7的思路相同：我们只需要调整条形的水平位置，使其围绕垂直基线居中。同样，该解决方案依赖于Matplotlib的Axes.barh()。

脚本3.8：百分比发散型堆积条形图（图3.10）

```python
"""hundred_percent_divergent_stacked_bar_chart.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(6.5, 7.5))

df = pd.read_csv('data/ai-discovery-cancer-care.csv', comment='#')
likert_levels = list(df.columns); likert_levels.remove('Application')

nlevels = len(likert_levels)
likert_colors = plt.get_cmap('coolwarm')(np.linspace(0.1, 0.9, nlevels))

upper_bound = np.floor(nlevels/2).astype(int)
centroid = df[likert_levels[0:upper_bound]].apply(sum, axis=1)
if (nlevels % 2):
    centroid = centroid + df[likert_levels[upper_bound]]/2

left = -centroid
for likert_level, likert_color in zip(likert_levels, likert_colors):
    perceived_likelihood = df[likert_level]
    ax.barh(y=df['Application'], width=perceived_likelihood, left=left,
```

### 3.7 树状图

树状图是一种按层次结构组织的数据表示形式，呈现为树状结构，其中彩色矩形代表树中的每个节点。除没有父节点的根节点外，每个矩形可以有多个子节点，但只能有一个父节点。父矩形被子矩形划分，最外层的矩形作为根节点，代表整体。这种结构适合展示嵌套比例，其编码方式是子矩形面积与父矩形面积的比值。在其最简单的版本中，树状图只有一层平铺（图3.11），可以被视为饼图的“方形化”版本[13]。

#### 3.7.1 单层树状图

图3.11所示的单层树状图展示了2021年美国十大主要死因。该图表基于数据列表3.6中报告的数据。它包含一个度量（死亡人数）和一个维度（死因）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_58_0.png)

图3.11：单层树状图（脚本3.9）。度量：死亡人数（图块面积和标签）。维度：死因（图块颜色和标签）

数据列表3.6：2021年美国十大主要死因。（来源：美国国家卫生统计中心/美国疾病控制与预防中心[14]，公共领域。声明：使用这些数据不构成美国政府、卫生与公众服务部或CDC的认可或推荐。完整数据可在该机构网站上免费获取）

```
Cause_of_death,Number_of_fatalities
Heart disease,695547
Cancer,602350
Covid-19,605213
Accidents,224935
Stroke,162890
Chronic respiratory disease,142342
Alzheimer's,119399
Diabetes,103294
Liver disease,56585
Kidney disease,54358
```

我们生成树状图的解决方案依赖于`matplotlib-extra`包[15]。该工具允许创建优雅的树状图，支持层次结构，并使用自动换行和字体自动调整大小来使文本适应图块。此外，它还为用户提供了通过调整许多视觉特征（如颜色、文本定位和填充、图块填充）来微调图表的机会。脚本3.9展示了用于生成图3.11中单层树状图的代码。

脚本3.9：单层树状图（图3.11）

```
"""one_level_tree_map.py"""
import matplotlib.pyplot as plt
import pandas as pd
import mpl_extra.treemap as tr
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows = 1, ncols = 1)

df = pd.read_csv('data/top-10-causes-of-death-usa-2021.csv', comment='#')
df['Percentage'] = 100*df['Number_of_fatalities']/\
    df['Number_of_fatalities'].sum()

df['labels'] = (df['Cause_of_death'] + ' ' +
                df['Percentage'].map('{:3.1f}%'.format))

rectprops = {'ec':'w'}
textprops = {'c':'k', 'reflow':True, 'max_fontsize':14}

tr.treemap(axes=ax, data=df, area='Percentage',
           labels=df['labels'].to_list(), fill='Cause_of_death',
           cmap='Set3', textprops=textprops, rectprops=rectprops)

ax.set_axis_off()

title = ('The ten leading causes of death in the US, 2021')
subtitle = ('Source: CDC/National Center for Health Statistics.')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=60)

fig.savefig('charts/one-level-tree-map.png', dpi=600, bbox_inches='tight')
```

脚本3.9解释

- 1. 加载数据并计算每种死因的百分比。
- 2. 生成要在图块中显示的标签。
- 3. 将图块和文本标签的样式参数分别打包到`rectprops`和`textprops`变量中：
  - `ec='w'` → 白色是图块边框颜色。
  - `c='k'` → 黑色是文本颜色。
  - `reflow=True` → 请求自动换行图块区域中的文本。
  - `max_fontsize=14` → 将最大字体大小设置为14磅。
- 4. 通过调用`matplotlib-extra`的`treemap()`方法生成树状图。参数：
  - `axes=ax` → 目标坐标轴。
  - `data=df` → 数据源。
  - `area='Percentage'` → 使每个图块的面积与相应死因的相对权重成比例。
  - `labels=labels` → 图块标签。
  - `fill='Cause_of_death'` → 按死因为图块着色。
  - `cmap='Set3'` → 选择一个预定义的定性调色板进行着色。
  - `textprops=textprops` → 标签的文本属性。
  - `rectprops=rectprops` → 图块属性。
- 5. 隐藏x轴和y轴的所有视觉组件。

#### 3.7.2 双层树状图

在多层树状图中，每个矩形被划分为更小的矩形，这些矩形对应于层次结构中的较低级别。图3.12中的示例展示了一个双层树状图，报告了2017年美国十大贸易伙伴（数据列表3.7），按大洲（树的第一级）和国家（第二级）分组。因此，该图表有一个度量（贸易总额）和两个维度：伙伴国家（由标签表示）和伙伴国家所在的大洲（由颜色表示）。

# 2017年美国十大贸易伙伴

占商品贸易总额的百分比。来源：美国人口普查局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_61_0.png)

图3.12：双层树状图（脚本3.10）。度量：与伙伴国家的贸易占美国贸易总额的百分比（图块面积和标签）。维度：伙伴国家（图块标签），伙伴国家所在的大洲（图块颜色）

提出的实现再次基于`mpl_extra.treemap()`。对于脚本中未在此处注释的所有部分，我们请读者参考脚本3.9及其后的解释，因为代码本质上是等效的。

数据列表3.7：2017年美国十大贸易伙伴。数值单位为十亿美元，仅指商品。（来源：美国人口普查局[16]，公共领域）

```
Country,Continent,Exports,Imports,Total_trade
China,Asia,10.1,41.4,51.4
Canada,America,20.7,24.3,44.9
Mexico,America,19.5,23.5,43
Japan,Asia,5,10.5,15.5
Germany,Europe,3.9,8.8,12.7
South Korea,Asia,3.4,6,9.3
United Kingdom,Europe,3.7,4.3,8.1
France,Europe,2.4,3.8,6.2
Taiwan,Asia,2.2,3.4,5.6
India,Asia,1.7,3.8,5.5
```

## 脚本 3.10：两级树状图（3.12）

```python
"""two_level_tree_map.py"""
import matplotlib.pyplot as plt
import pandas as pd
import mpl_extra.treemap as tr
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/top-10-trading-partners-usa-2017.csv',
                  comment='#')
df['Percentage'] = 100*df['Total_trade']/df['Total_trade'].sum()

df['labels'] = (df['Country'] + ' ' +
                df['Percentage'].map('{:3.1f}%'.format))

rectprops = {'ec':'w'}
textprops = {'c':'k', 'reflow':True, 'max_fontsize':14}

tmap = tr.treemap(axes=ax, data=df, area='Percentage',
                  labels=df['labels'].to_list(), fill='Continent',
                  cmap='Set3', textprops=textprops,
                  rectprops=rectprops, levels=['Continent', 'Country'])

continents = sorted(df['Continent'].unique().tolist())
handles = tmap.handles['Country']
handles.sort(key=lambda x: x.get_label())

legend = fig.legend(handles=handles, labels=continents,
                    loc='lower center', ncol=len(continents),
                    frameon=False)

ax.set_axis_off()

title = (f'Top ten United States trade partners, 2017')
subtitle = (f'Percentage of total trade in goods. Source: '
            f'US Census Bureau.')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=60)

fig.savefig('charts/two-level-tree-map.png', dpi=600, bbox_inches='tight')
```

脚本 3.10 详解

1.  创建树状图并获取返回值以供后续使用（参见第2点）。参数说明（未在此注释的参数请参见脚本 3.11 的注释）：
    - `levels=['Continent','Country']` → 生成一个两级树状图，其中“大洲”为顶层，“国家”为底层。
    - `fill='Continent'` → 使用颜色表示大洲。
2.  将大洲名称按升序排序，并按相同顺序获取对应图块的句柄。
3.  添加图例。参数说明：
    - `handles=handles` → 代表国家的矩形图块的句柄。
    - `labels=continents` → 大洲的名称。
    - `loc='lower center'` → 图例的位置。
    - `ncol=len(continents)` → 设置列数与大洲数量相同，以便水平排列条目。
    - `frameon=False` → 图例周围无边框。

## 参考文献

1.  Playfair W (2005) Playfair's commercial and political atlas and statistical breviary, Wainer H, Spence I (eds). Cambridge University Press, Cambridge
2.  Playfair W (2007) Pie chart from Playfair's statistical breviary. Available online at https://commons.wikimedia.org/wiki/File:Playfair-piechart.jpg. Accessed 25 December 2023
3.  United States Census Bureau (2023) Age and Sex Composition in the United States: 2022. Available online at https://www.census.gov/data/tables/2022/demo/age-and-sex/2022-age-sex-composition.html. Revised on 19 July 2023. Accessed 26 September 2023
4.  UK Parliament (2022) State of the parties. Available online at https://members.parliament.uk/parties/Commons. Accessed 21 November 2022
5.  Kirk A (2019) Data visualisation. A handbook for data driven design, 2nd edn. SAGE, London
6.  Kohler U, Zeh J (2012) Apportionment methods. Stata J 12:375–92
7.  Waskom ML (2021) Seaborn: statistical data visualization. J Open Source Softw 6:3021
8.  Flynn C (2019) Voting. A pure Python module for election quotas, voting measures, and apportionment methods. Available online at https://pypi.org/project/voting/. Accessed on 19 November 2023
9.  The Organisation for Economic Co-operation and Development (OECD) (2023) Population with tertiary education (indicator). Available online at https://data.oecd.org/eduatt/population-with-tertiary-education.htm. https://doi.org/10.1787/0b8f90e9-en. Accessed 27 October 2023
10. The Organisation for Economic Co-operation and Development (OECD) (2023) Education spending (indicator). Available online at https://data.oecd.org/eduresource/education-spending.htm. Accessed 27 October 2023
11. Cabral BP, Braga LAM, Syed-Abdul S, Mota FB (2023) Future of artificial intelligence applications in cancer care: a global cross-sectional survey of researchers. Current Oncol 30:3432–46
12. Allen EI, Seaman CA (2007) Likert scales and data analyses. Quality Progr 40:64–5
13. Schwabish J (2021) Better data visualizations. A guide for scholars, researchers and wonks. Columbia University Press, New York
14. National Center for Health Statistics (2023) CDC Centers for Disease Control and Prevention. Leading causes of death. Available online at https://www.cdc.gov/nchs/fastats/leading-causes-of-death.htm. Last Revised on 18 January 2023. Accessed 27 September 2023
15. chenyulue. matplotlib-extra. Available online at https://github.com/chenyulue/matplotlib-extra. Accessed 15 November 2022
16. United States Census Bureau (2017) Foreign Trade, Top Trading Partners – January 2017. Available online at https://www.census.gov/foreign-trade/statistics/highlights/toppartners.html. Accessed 15 November 2022

## 第四章
一个变量作为另一个变量的函数

本章探讨当两个变量 $a$ 和 $b$ 之间的关系可以表示为显式函数（即 $b = f(a)$ 的形式）时，如何表示它们之间的关系。我们将 $a$ 和 $b$ 分别称为*自变量*和*因变量*。按照惯例，自变量绘制在图表的 $x$ 轴上，因变量绘制在 $y$ 轴上。虽然通常假设 $a$ 和 $b$ 是数值变量，但这种限制并非严格必要。事实上，只要两个变量是有序的，它们都可以是数值型（连续或离散）甚至是分类型。至于函数 $f$，它可以是一个代数表达式，或者更常见地，是一组 $(a, b)$ 对的列表。实际上，即使 $f$ 有可用的代数表达式，例如 $a = \sin(b)$，我们在绘图前最终也必须将其分解为一组 $(a, b)$ 对。我们将看到，在这类图表中，总是有两个度量（变量 $a$ 和 $b$）和一个维度。本章介绍的工具是*折线图*和*斜率图*。

### 4.1 折线图

折线图（或线图）是表示一个变量作为另一个变量函数的最简单工具。与条形图一样，它们是最广泛使用的数据可视化工具之一。折线图的一个典型用途是表示变量随时间的变化（*时间序列*）。在本节中，我们考虑 2013 年至 2021 年间美国按来源国划分的进口趋势。具体来说，我们重点关注截至 2021 年美国进口的前六大来源国（数据列表 4.1）。度量是年份（自变量，范围 2013–2021）和美国进口值（因变量），而国家是维度。

数据列表 4.1：2013 年至 2021 年间美国按来源国划分的进口（仅限截至 2021 年的前六大来源国）。进口值以十亿美元计，仅指货物。（来源：美国人口普查局 [1]，公共领域）

| 国家 | 进口额 | 份额 | 年份 |
| :--- | :--- | :--- | :--- |
| 中国 | 506.4 | 17.9% | 2021 |
| 墨西哥 | 384.7 | 13.6% | 2021 |
| 加拿大 | 357.2 | 12.6% | 2021 |
| 德国 | 135.2 | 4.8% | 2021 |
| 日本 | 135.1 | 4.8% | 2021 |
| ... | ... | ... | ... |
| 墨西哥 | 325.4 | 13.9% | 2020 |
| 加拿大 | 270.4 | 11.6% | 2020 |
| 日本 | 119.5 | 5.1% | 2020 |
| ... | ... | ... | ... |
| 中国 | 452.2 | 18.1% | 2019 |

#### 4.1.1 单线图

图 4.1 中的单线图显示了 2013 年至 2021 年间美国从中国进口的趋势。请注意，在这种情况下，我们认为图表没有维度，因为国家是固定的（中国）。脚本 4.1 解释了如何使用 Matplotlib 的 Axes.plot() 生成此图。

脚本 4.1：单线图（图 4.1）

```python
"""line_chart.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/top6-source-countries-us-imports.csv',
                  comment='#')
start_yr, end_yr = df['Year'].min(), df['Year'].max()

df = df[df['Country'] == 'China']

ax.plot(df['Year'], df['Imports'], marker='o')

ax.set_xticks(ticks=df['Year'].unique())
ax.set_ylim(bottom=0, top=700)

ax.spines[['right', 'top']].set_visible(False)

title = (f'United States imports from China ({start_yr}\u2012{end_yr})')
subtitle = ('Total imports in bn USD, goods only. '
```

## 美国从中国进口（2013–2021年）

总进口额，单位：十亿美元，仅含货物。数据来源：美国人口普查局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_67_0.png)

图 4.1：单线图（脚本 4.1）。度量：年份和美国进口值。维度：无

```python
'Source: US Census Bureau.')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                      alignment='left', h_offset=35)

fig.savefig('charts/line-chart.png', dpi=600, bbox_inches='tight')
```

## 脚本 4.1 详解

1.  读取数据并获取时间序列的起始年份和结束年份。
2.  按国家进行筛选。
3.  绘制图表。参数：
    -   `df['Year']`、`df['Imports']` → x 轴和 y 轴数据
    -   `marker='o'` → 标记样式
4.  设置 x 轴刻度并调整 y 轴范围。

#### 4.1.2 多线图

多线图在单个图表上显示多组数据，便于比较趋势。图 4.2 展示了 2014 年至 2021 年间美国从六大来源国进口的趋势（数据清单 4.1）。维度（国家）通过颜色表示。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_68_0.png)

图 4.2：多线图（脚本 4.2）。度量：年份（x 轴）和美国进口值（y 轴）。维度：国家（颜色）

使用 Matplotlib 生成此类图表有多种方法。此处采用的方案（脚本 4.2）是为每个数据系列调用 Matplotlib 的 `Axes.plot()`。虽然这可能不是最简洁的方案（另一种方法是将数据打包为多维数组并传递给绘图方法；参见 Matplotlib 文档 [2]），但我们选择了清晰性而非简洁性。

脚本 4.2：多线图（图 4.2）

```python
"""line_chart_multiple.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/top6-source-countries-us-imports.csv',
                  comment='#')

start_yr, end_yr = df['Year'].min(), df['Year'].max()

lines, labels = list(), list()
for country, group in df.groupby(by='Country'):
    line, = ax.plot(group['Year'], group['Imports'], marker='o')
    lines.append(line)
    labels.append(country)

ax.legend(handles=lines, labels=labels, ncol=3, loc='center right',
          bbox_to_anchor=[1.0,0.9])

ax.set_xticks(df['Year'].unique())
ax.set_ylim(bottom=0, top=700)
ax.spines[['right', 'top']].set_visible(False)

title = (f'United States imports by source country ({start_yr}\u2012{end_yr})')
subtitle = ('Total imports in bn USD, goods only. '
            'Source: US Census Bureau.')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=35)

fig.savefig('charts/line-chart-multiple.png', bbox_inches='tight',
            dpi=600)
```

> 脚本 4.2 详解

1.  定义两个容器，用于存储每条线图的句柄和相应的国家标签，以备后续使用（见第 5 点）。
2.  遍历各个国家。
3.  为当前国家创建线图（参数含义参见脚本 4.1）。检索并存储生成的线句柄。
4.  将线句柄和国家标签分别存储到相应的容器中。
5.  添加图例。参数：
    -   handles=lines, labels=labels → 图形对象（此处为线条）和相应的标签
    -   ncol=3 → 列数
    -   loc='center right', bbox_to_anchor=[1.0,0.9] → 图例的锚点及其在坐标轴坐标系中的位置

#### 4.1.3 分离线图

多线图的一个潜在问题是，当线条彼此靠近或多次交叉时，它们会变得难以区分，从而影响解读。这种情况很容易演变成所谓的“意大利面图”[3]。例如，图 4.2 的图表中线条存在一定程度的重叠，但尚未严重到影响解读的程度。

分离线图通过将图表分解为单线图矩阵（小多图）来避免意大利面效应，如图 4.3 所示。在此方案中，维度（国家）由子图及其标题表示。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_70_0.png)

图 4.3：分离线图（小多图；脚本 4.3）。度量：年份（x 轴）和美国进口值（y 轴）。维度：国家（由子图和子图标题表示）

脚本 4.3 中的方案为每个国家创建一个子图。请注意，我们为所有子图设置了相同的 y 轴范围（第 5 点），以使图表具有可比性。

## 脚本 4.3：分离线图（图 4.3）

```python
"""line_chart_split.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

df = pd.read_csv('data/top6-source-countries-us-imports.csv', comment='#')
start_yr, end_yr = df['Year'].min(), df['Year'].max()
countries = df['Country'].nunique()

ncols = 2
nrows = np.ceil(countries/ncols).astype(int)
grid_spec = {'hspace':0.5}
fig, ax = plt.subplots(nrows=nrows, ncols=ncols, gridspec_kw=grid_spec,
                       figsize=(6,7.0))

ax = ax.flatten()

ylims = (ymin := 0, ymax := 600)
yticks = np.linspace(ymin, ymax, num=4)

for idx, (country, group) in enumerate(df.groupby(by='Country')):
    x, y = group['Year'], group['Imports']
    ax[idx].plot(x, y, marker='o')
    ax[idx].set_title(country)
    ax[idx].set_xticks(df['Year'].unique()[0::2])
    ax[idx].set_xticks(df['Year'].unique()[1::2], minor=True)
    ax[idx].set_ylim(ylims)
    ax[idx].set_yticks(yticks)
    ax[idx].spines[['right', 'top', 'left']].set_visible(False)

title = (f'United States imports by source country '
          f'({start_yr}\u2012{end_yr})')
subtitle = ('Total imports in bn USD, goods only. '
            'Source: US Census Bureau.')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=30)

fig.savefig('charts/line-chart-split.png', bbox_inches='tight', dpi=600)
```

脚本 4.3 详解

1.  读取数据；获取起始年份、结束年份和国家数量。
2.  创建一个排列为 nrows × ncols 的子图网格。请注意，这里的指导参数是列数，行数随之确定。或者，我们也可以选择行数作为主导参数。另请参阅脚本 B.3 的注释以了解 grid_spec 的含义。
3.  将子图容器扁平化，以便按顺序访问子图。
4.  设置将用于所有子图的 y 轴范围和 y 轴刻度。
5.  遍历各个国家。
6.  绘制当前国家的单个线图。
7.  在子图标题中显示国家名称。
8.  为避免杂乱，设置 x 轴刻度以每隔一年显示一次——即 2013、2015、2017 等。调整 y 轴范围并设置 y 轴刻度。

### 4.2 斜率图

斜率图本质上是每条线只有两个点的线图。斜率图的结构类似于梯子，图表的两个垂直轴代表梯子的扶手，线条代表横档（图 4.4）。当然，区别在于斜率图的线条可以相交，而梯子的横档理想情况下不应相交。此类图表最典型的用途是显示因变量在自变量两个点之间的变化，后者通常表示时间。因此，斜率图的一个常见应用是显示一段时间内的整体趋势（时间序列）。

在以下示例中，我们展示如何使用斜率图来描绘 2015 年至 2021 年间美国对五大主要购买国出口的相对变化（份额）。初始数据如数据清单 4.2 所示。

#### 4.2.1 基本斜率图

脚本 4.4 展示了如何创建图 4.4 中的斜率图。实现再次基于 Matplotlib 的 Axes.plot()。需要注意的主要点是，我们通过调用 Axes.twinx() 方法生成两个重叠的图表。这会创建一个新的坐标轴，其 x 轴不可见，并且有一个与原始 y 轴相对的独立 y 轴。我们将这两个 y 轴用作图表的左右扶手。

数据列表 4.2：美国出口的主要采购国占总出口的比例（2015年和2021年，仅限货物）。（来源：美国人口普查局 [1]，公共领域。字段说明：Perc_total_exp = 年初至今出口（仅限货物）的比例）

```
Country,Year,Perc_total_exp
Canada,2021,17.5
Mexico,2021,15.8
China,2021,8.6
Japan,2021,4.3
South Korea,2021,3.7
Canada,2015,18.6
Mexico,2015,15.7
...
```

## 美国出口的主要采购国：2015年 vs 2021年

货物出口总额的百分比。来源：美国人口普查局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_73_0.png)

图 4.4：基础斜率图（脚本 4.4）。度量：年份（x轴刻度标签）和美国进口值（在轨道上的垂直位置和标签）。维度：国家（颜色和标签）

## 脚本 4.4：基础斜率图（图 4.4）

```python
"""slope_chart.py"""
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker
from mpl_ornaments.titles import set_title_and_subtitle

fig, left_ax = plt.subplots(nrows=1, ncols=1, figsize=(4,5.5))

df = pd.read_csv('data/top-purchasers-us-exports-2015-2021.csv',
                  comment='#')
start_end_yr = (start_yr := 2015, end_yr := 2021)
var = 'Perc_total_exp'

axes = [left_ax, left_ax.twinx()]

x_extra_space = 0.25
xlims = start_yr-x_extra_space, end_yr+x_extra_space

for _, country in df.groupby(by=['Country']):
    for ax in axes:
        x = [start_yr, end_yr]
        y = [country[country['Year'] == yr][var].values for
             yr in [start_yr, end_yr]]
        ax.plot(x, y, marker='o')

def generate_label(x): return f"{x['Country']} ({x[var]}%)"

for idx, ax in enumerate(axes):
    df_slice = df[df['Year'] == start_end_yr[idx]]
    ticks = df_slice[var]
    labels = df_slice.agg(generate_label, axis=1)

    ax.yaxis.set_major_locator(ticker.FixedLocator(ticks))
    ax.set_yticklabels(labels=labels, minor=False, fontweight="bold")

    ax.set_xlim(left=xlims[0], right=xlims[1])
    ax.xaxis.set_major_locator(ticker.FixedLocator(start_end_yr))

    ax.spines[['bottom','top']].set_visible(False)

title = (f'Top purchasers of United States exports: '
          f'{start_yr} vs {end_yr}')
subtitle = (f'Percentage of total exports in goods. '
            f'Source: US Census Bureau.')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=-55, v_offset=0)

fig.savefig('charts/slope-chart.png', bbox_inches='tight', dpi=600)
```

## 脚本 4.4 详解

1.  创建包含一个子图的图形，并将其标记为 `left_ax`。它将用于绘制图表的左侧轨道。
2.  读取数据，按起始年和结束年进行筛选，并设置目标变量。
3.  使用 `Axes.twinx()` 创建一个新的子图，其 x 轴不可见，且 y 轴与 `left_ax` 的 y 轴镜像对称。将新子图存储为 `right_ax`，稍后用于绘制图表的右侧轨道。将两个坐标轴打包到一个容器中。
4.  定义 x 轴刻度与轨道之间的额外空间量。
5.  要绘制横档，需遍历所有国家，并对每个国家在 `left_ax` 和 `right_ax` 上调用 `plot()`。
6.  定义一个函数，为图表的左右轨道生成 y 轴标签。
7.  遍历坐标轴。
8.  设置 y 轴刻度的位置。
9.  设置 x 轴的范围。
10. 设置 x 轴的刻度。

#### 4.2.2 带图例的斜率图

图 4.5 提出了上一节（图 4.4）所示基础斜率图的一个变体，其中颜色突出了每个目标国家在参考期间美国出口份额的趋势（上升或下降）。
脚本 4.5 中展示的实现与脚本 4.4 的实现大体重叠，仅在强调的点上有细微变化。对于此处未评论的部分，我们请读者参考脚本 4.4 附带的说明。

## 脚本 4.5：带图例的斜率图（图 4.5）

```python
"""slope_chart_legend.py"""
import pandas as pd
import matplotlib.patches as mpatches
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker
from mpl_ornaments.titles import set_title_and_subtitle

fig, left_ax = plt.subplots(nrows=1, ncols=1, figsize=(4,5))

df = pd.read_csv('data/top-purchasers-us-exports-2015-2021.csv',
                  comment='#')
start_end_yr = (start_yr := 2015, end_yr := 2021)
var = 'Perc_total_exp'

axes = [left_ax, left_ax.twinx()]

cpalette = {'Increasing':'#fdae61', 'Decreasing':'#2b83ba'}
countries = df.groupby(by=['Country'])
for _, country in countries:
    for ax in axes:
        x = [start_yr, end_yr]
        y = [country[country['Year'] == yr][var].values for
             yr in [start_yr, end_yr]]
        trend = 'Increasing' if (y[1] > y[0]) else 'Decreasing'
        ax.plot(x, y, marker='o', color=cpalette[trend])

def generate_label(x): return f"{x['Country']} ({x[var]}%)"
for idx, ax in enumerate(axes):
    df_slice = df[df['Year'] == start_end_yr[idx]]
    ticks = df_slice[var]
    labels = df_slice.agg(generate_label, axis=1)
    ax.yaxis.set_major_locator(ticker.FixedLocator(ticks))
    ax.set_yticklabels(labels=labels, minor=False, fontweight="bold")

x_extra_space = 0.25
xlims = start_yr-x_extra_space, end_yr+x_extra_space
for ax in axes:
    ax.set_xlim(left=xlims[0], right=xlims[1])
    ax.xaxis.set_major_locator(ticker.FixedLocator(start_end_yr))
    ax.spines[['bottom','top']].set_visible(False)

legend_entries = list()
for key, value in cpalette.items():
    legend_entries.append(mpatches.Patch(color=value, label=key))

ax.legend(handles=legend_entries, loc='upper center', ncol=2,
          bbox_to_anchor=(0.5,-0.05), title='Overall trend',
          frameon=False)

title = (f'Top purchasers of United States exports: '
         f'{start_yr} vs {end_yr}')
subtitle = (f'Percentage of total exports in goods. '
            f'Source: US Census Bureau.')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=-55, v_offset=0)

fig.savefig('charts/slope-chart-legend.png', bbox_inches='tight',
            dpi=300)
```

## 脚本 4.5 详解

1.  定义一个二元调色板来表示趋势（上升 vs. 下降）。
2.  根据相应的趋势为横档着色。
3.  手动创建图例条目，作为 matplotlib.patches 的实例。
4.  放置图例。

## 美国出口的主要采购国：2015年 vs 2021年

货物出口总额的百分比。来源：美国人口普查局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_77_0.png)

图 4.5：带图例的斜率图；颜色突出显示趋势（脚本 4.5）。度量：年份和美国进口值。维度：国家（由子图表示）

## 参考文献

1.  美国人口普查局 (2022) 对外贸易，主要贸易伙伴（2014年12月，2021年12月）。可在线访问 https://www.census.gov/foreign-trade/statistics/highlights/top/index.html。最后修订于 2023年9月14日。访问于 2023年10月3日
2.  Matplotlib 3.6.3 文档 (2023) 可在线访问 https://matplotlib.org/stable/index.html。访问于 2023年2月10日
3.  Knaflic CN (2015) 用数据讲故事。面向商业专业人士的数据可视化指南。Wiley, Hoboken

# 第 5 章
## 频率分布

考虑一个数值变量 $x$（连续或离散），其值在 $[a, b]$ 范围内，并令 $\mathcal{P}$ 为 $[a, b]$ 的一个划分，将其分为 $K$ 个单调递增的区间 $\mathcal{P} = \{C_1 = [a, x_1], \dots, C_i = [x_{i-1}, x_i], \dots, C_K = [x_{K-1}, b]\}$。$x$ 在 $\mathcal{P}$ 上的频率分布（*直方图*）是一个函数，它返回落在每个 $C_i$ 内的 $x$ 值的数量。这些区间通常称为*箱*，其边界称为*边缘*。生成直方图的过程也称为*分箱*。通常，每个箱中的值（计数）会除以观测总数进行归一化（归一化直方图）。然而，正如我们稍后将看到的，这对于可视化目的来说并非严格必要。

在本章中，我们介绍可视化频率分布的不同方法：*直方图图*、*点图*、*金字塔图*和*面积图*。虽然通常将术语“直方图”同时用于频率分布及其图形表示，但我们更倾向于将这两个概念分开。具体来说，我们使用*直方图*来指代频率分布，使用*直方图图*或*直方图图表*来表示其图形表示。

## 5.1 直方图图

直方图图是用于表示直方图的条形图。在直方图图中，条形的数量与直方图中的箱数相同，并且每个条形的面积与相应箱的计数（或相对频率）成正比。条形图和直方图图之间的一个区别是，在后者中，条形下的总面积之和为一个整体，这可以是观测总数或一（在归一化直方图的情况下）。此外，直方图图的条形可能具有不等的宽度（非均匀分箱），而这在条形图中通常不会发生。直方图图有一个度量（每个箱中的计数/频率）和一个维度（箱）。

在我们的示例中，我们考虑欧盟国家 GDP 的频率分布（数据列表 **5.1**）。在这种情况下，每个箱中的国家数量是

### 5.1 直方图

直方图是一种用于表示数据集分布的图形。数据被划分为一系列区间（或称为“箱”），并统计每个箱内的数据点数量。计数是度量值；箱（由相应的GDP范围定义）是维度。直方图如图5.1所示。

数据列表5.1：欧盟各国人均GDP（2021年）。数值单位为当前美元。（来源：世界银行[1]，基于[知识共享署名4.0国际许可协议 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)）

```
Country,Year,Per_capita_gdp
Austria,2021,53637.7
Belgium,2021,51247
Bulgaria,2021,12221.5
Croatia,2021,17685.3
Cyprus,2021,31551.8
Czechia,2021,26821.2
Denmark,2021,68007.8
...
```

### 欧盟人均GDP分布（2021年）

单位为当前千美元。来源：世界银行。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_79_0.png)

图5.1：直方图（脚本5.1）。度量值：国家数量（y轴）。维度：GDP范围（x轴箱）

脚本5.1中展示的解决方案基于Matplotlib的`axes.hist()`函数。请注意，该函数实际上同时执行两项任务：计算直方图（即对数据进行分箱）*并*生成直方图。

### 脚本5.1：直方图（图5.1）

```python
"""histogram_plot.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/eu-per-capita-gdp-by-country-2021.csv',
                  comment='#')
df['Per_capita_gdp'] = df['Per_capita_gdp']/10**3

bin_width, lbound, ubound = 15.0, 0.0, 135.0
bin_edges = np.arange(start=lbound, stop=ubound, step=bin_width)
bin_edges = np.append(bin_edges, ubound)

ax.hist(x=df['Per_capita_gdp'], bins=bin_edges, linewidth=1,
        edgecolor='black')

ax.set_xticks(ticks=bin_edges)
ax.set_xlabel(xlabel='Gross domestic product')
ax.set_ylabel(ylabel='Number of countries')

ax.spines[['right', 'top', 'left']].set_visible(False)

title = 'Distribution of per capita GDP in the EU (2021)'
subtitle = 'In current thousands of USD. Source: The World Bank.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=20)

fig.savefig('charts/histogram-plot.png', bbox_inches='tight',
            dpi=600)
```

### 脚本5.1解析

1. 读取数据并将数值转换为千美元。
2. 定义直方图的下限、上限和箱宽（均匀分箱）。计算箱的边界。
3. 使用Matplotlib的`Axes.hist()`生成直方图。参数：
   - x=df['Per_capita_gdp'] → 数据
   - bins=bin_edges → 箱的边界
   - linewidth=1, edgecolor='black' → 条形边缘的宽度和颜色
4. 使用箱的边界作为x轴刻度；设置x轴和y轴标签。

### 5.2 点图

点图（也称为*点状图*或*点图*）可以看作是直方图的一种离散变体，其中条形被等距排列的点阵所取代。每个点阵中的点数等于相应箱中的元素数量，或者是其整数分数[2]。点的中心与箱的质心对齐。

图5.2中的点图与图5.1中的直方图一样，展示了27个欧盟国家按2021年平均GDP值（数据列表5.1）的频率分布。每个点代表一个国家。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_81_0.png)

图5.2：点图（脚本5.2）。度量值：国家数量（*y*轴，每个箱中的点数；一个点 = 一个国家）。维度：GDP范围（*x*轴箱）

脚本5.2描述了所提出的实现方法。请注意，这里与脚本5.1不同，分箱和绘图是分开进行的：我们使用NumPy的`histogram()`对数据进行分箱，并使用Matplotlib的`Axes.scatter()`绘制点。实际上，我们生成的是一个散点图，这将在第8.1节详细讨论。脚本的其他部分遵循脚本5.1中展示的代码；对于此处未解释的部分，请读者参考相关注释。

### 脚本5.2：点图（脚本5.2）

```python
"""dot_diagram.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/eu-per-capita-gdp-by-country-2021.csv',
                  comment='#')
df['Per_capita_gdp'] = df['Per_capita_gdp']/10**3

bin_width, lbound, ubound = 15.0, 0.0, 135.0
bin_edges = np.arange(start=lbound, stop=ubound, step=bin_width)
bin_edges = np.append(bin_edges, ubound)

counts, _ = np.histogram(a=df['Per_capita_gdp'], bins=bin_edges)
centroids = (bin_edges[:-1] + bin_edges[1:])/2

for count, centroid in zip(counts, centroids):
    ax.scatter(x=[centroid]*count, y=np.arange(start=1, stop=count+1),
               marker='o', s=80, color='#1f77b4')

xticklabels = [f'{bin_edges[i]:.0f}-{bin_edges[i+1]:.0f}'
               for i, _ in enumerate(bin_edges[:-1])]

ax.set_xticks(ticks=centroids)
ax.set_xticklabels(labels=xticklabels)

ax.spines[['right', 'top', 'left']].set_visible(False)

title = 'Distribution of per capita GDP in the EU (2021)'
subtitle = 'In current k USD, one dot = one country. Source: The World Bank.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=40)

fig.savefig('charts/dot-diagram.png', bbox_inches='tight', dpi=600)
```

### 脚本5.2解析

1. 使用NumPy的`histogram()`对数据进行分箱，然后计算箱的质心。
2. 遍历每个箱，并为每个箱调用`Axes.scatter()`绘制点阵。参数：
   - x=[centroid]*count → 当前箱中点的x坐标（它们完全相同）
   - y=np.arange(start=1, stop=count+1) → 当前箱中点的y坐标；从1开始，到元素数量（包含）结束
   - marker='o', s=80, color='#1f77b4' → 标记形状、大小和颜色（后者用于确保每个点阵中的所有点颜色相同）
3. 设置x轴刻度标签。

### 5.3 金字塔图

金字塔图（或图表）可用于显示两个变量在相同箱上的频率分布。它们可以看作是两个水平直方图的组合，彼此镜像对称，共享垂直（y）轴（图5.3）。实际上，金字塔图在直方图的基础上增加了一个（二元）维度。

金字塔图的一个常见应用是生成通常被称为人口金字塔[3]的图表。这些图表显示特定人口（通常是一个国家或地理区域的人口）按年龄组和性别的分布。图5.3中显示的示例展示了英国2022年的人口年龄分布，基于英国国家统计局提供的预测数据（数据列表5.2）。该图表有一个度量值（人数）和两个维度，分别是年龄范围（定义直方图的箱）和性别。条形的垂直位置表示年龄范围；颜色表示性别。

数据列表5.2：英国年龄分布（2022年，预测数据）。数值单位为千人。（来源：英国国家统计局[4]。包含根据开放政府许可证v3.0许可的公共部门信息）

```
Age_group,Gender,Projected_pop,Year
0-4,Male,1839.468,2022
5-9,Male,2100.995,2022
10-14,Male,2159.965,2022
15-19,Male,1995.551,2022
...
0-4,Female,1747.104,2022
5-9,Female,1993.996,2022
...
```

### 英国年龄分布（2022年，预测数据）

单位为千人。来源：英国国家统计局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_84_0.png)

图5.3：金字塔图（脚本5.3）。度量值：人数（条形长度）。维度：年龄范围（条形的垂直位置和标签）和性别（颜色）

由于数据已经按年龄组排列，因此在这种情况下不需要进行初步分箱。因此，我们只需组合两个由Matplotlib的`Axes.barh()`生成的水平条形图即可生成金字塔图。该解决方案在脚本5.3中描述。

### 脚本5.3：金字塔图（图5.3）

```python
"""pyramid_plot.py"""
from collections import namedtuple
from matplotlib.patches import Patch
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=2, figsize=(6.4,5.5))
ax = ax.flatten()

df = pd.read_csv('data/projected-age-distribution-uk-2022.csv',
                 comment='#')

Gender = namedtuple("Gender", ["name", "colour"])
```

### 5.4 面积图

现在，让我们暂时回到本章开头对直方图的定义。再次考虑定义在区间 [a, b] 上的变量 x，并思考当分箱数 K 增加时会发生什么。结果是划分 P 变得更细，并且理想情况下，当 K → ∞ 时，频率分布趋近于概率密度函数。随着分箱数增加和条形变细，我们可以方便地用面积图来替代直方图。这本质上是一个折线图，但线下方的区域被填充了（图 5.4 和 5.5）。

#### 5.4.1 单一面积图

本节展示如何使用面积图来显示随机变量的频率分布。在示例中，我们考虑一个从自由度为 k = 3 的 χ² 分布中随机抽取的 10^6 个点的样本（图 5.4）。回顾一下，χ² 代表 k 个独立标准正态随机变量的平方的分布 [5, 附录 7A]。

从图形角度看，直方图将分布显示为离散的分箱，而面积图则显示为连续曲线。这种图有两个度量（自变量及其对应的概率密度），没有维度。

脚本 5.4 中提出的解决方案依赖于 Matplotlib 的 `Axes.plot()` 来绘制曲线，以及 `Axes.fill_between()` 来填充线下方的区域。

# 来自 $\chi^2$ 的随机样本的频率分布
1.00e+06 个样本点，100 个分箱，自由度 = 3。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_87_0.png)

图 5.4：单一面积图（脚本 5.4）。度量：自变量（x 轴），概率密度（y 轴）

脚本 5.4：单一面积图（图 5.4）

```python
"""area_chart_single.py"""
import matplotlib.pyplot as plt
import numpy as np
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

cpalette = {'Border': '#045a8d', 'Area': '#74a9cf'}

dof, npoints, nbins = 3, 10**6, 100
support = (lbound := -.5, ubound := 8.0)

bin_width = (ubound - lbound)/nbins
bin_edges = np.arange(start=lbound, stop=ubound, step=bin_width)
bin_edges = np.append(bin_edges, ubound)
centroids = (bin_edges[:-1] + bin_edges[1:])/2

raw_data = np.random.chisquare(df=dof, size=npoints)

density, _ = np.histogram(a=raw_data, bins=bin_edges, density=True)

ax.plot(centroids, density, color=cpalette['Border'])
ax.fill_between(x=centroids, y1=density, color=cpalette['Area'])

ax.set_xlim(left=lbound, right=ubound)
ax.spines[['right', 'top', 'left']].set_visible(False)

title = 'Frequency distribution of a random sample from $\chi^2$'
subtitle = f'{npoints:.2e} sample points, {nbins} bins, d.o.f. = {dof}.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=25)

fig.savefig('charts/area-chart-single.png', bbox_inches='tight',
            dpi=600)
```

脚本 5.4 解释

- 1. 定义图表边框和填充区域的调色板。
- 2. 设置 $\chi^2$ 分布的自由度、要绘制的随机点数以及分箱数。定义 $x$ 的范围。
- 3. 计算分箱边界和中心点。
- 4. 从 $\chi^2$ 分布中抽取随机样本。参数：
  - df=dof → 自由度
  - size=npoints → 样本数量
- 5. 对样本进行分箱。
- 6. 使用 `Axes.plot()` 绘制曲线，使用 `Axes.fill_between()` 填充线下方的区域。
- 7. 调整 x 轴限制，并移除除底部以外的所有坐标轴边框。

#### 5.4.2 多重面积图

多重面积图可用于在一个图中显示两个或多个频率分布。这就是透明度发挥作用的地方。例如，图 5.5 中的图表显示了从两个具有不同平均值 ($\mu$) 和标准差 ($\sigma$) 的正态（高斯）分布 ($N_1$, $N_2$) 中抽取的两组随机样本的频率分布。这里我们再次有两个度量（自变量及其对应的概率密度）加上一个维度（源分布，即它是 $N_1$ 还是 $N_2$）。

脚本 5.5 中提出的解决方案在概念上等同于脚本 5.4 中提出的方案，但在这种情况下，我们利用 alpha 通道来改变填充区域的透明度（另见第 C.4.1 节）。

# 两个正态随机样本的频率分布

1.00e+06 个样本点，100 个分箱。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_89_0.png)

图 5.5：多重面积图（脚本 5.5）。度量：自变量，概率密度。维度：源分布（由颜色表示）

# 脚本 5.5：多重面积图（图 5.5）

```python
"""area_chart_multiple.py"""
import matplotlib.pyplot as plt
import numpy as np
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

cpalette = {'Border1': '#045a8d', 'Border2': '#d7191c',
            'Area1': '#74a9cf', 'Area2': '#d7191c'}

npoints, nbins = 10**6, 100
mu, sigma = (3.0, 4.5), (1.0, 1.5)
support = (lbound := -.5, ubound := 8.0)

bin_width = (ubound - lbound)/nbins
bin_edges = np.arange(start=lbound, stop=ubound, step=bin_width)
bin_edges = np.append(bin_edges, ubound)
centroids = (bin_edges[:-1] + bin_edges[1:])/2

raw_data_1 = np.random.normal(loc=mu[0], scale=sigma[0], size=npoints)
raw_data_2 = np.random.normal(loc=mu[1], scale=sigma[1], size=npoints)

density_1, _ = np.histogram(a=raw_data_1, bins=bin_edges, density=True)
density_2, _ = np.histogram(a=raw_data_2, bins=bin_edges, density=True)

plot1, = ax.plot(centroids, density_1, color='#045a8d')
ax.fill_between(x=centroids, y1=density_1, color='#74a9cf', alpha=0.4)
plot2, = ax.plot(centroids, density_2, color='#d7191c')
ax.fill_between(x=centroids, y1=density_2, color='#fdae61', alpha=0.4)

ax.set_xlim(left=lbound, right=ubound)
ax.spines[['right', 'top', 'left']].set_visible(False)

label1 = f'$N_1$: $\mu$ = {mu[0]}, $\sigma$ = {sigma[0]}'
label2 = f'$N_2$: $\mu$ = {mu[1]}, $\sigma$ = {sigma[1]}'
ax.legend(handles=[plot1, plot2], labels=[label1, label2],
          loc='upper right', frameon=False)

title = 'Frequency distribution of two normal random samples'
subtitle = f'{npoints:.2e} sample points, {nbins} bins.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=25)

fig.savefig('charts/area-chart-multiple.png', bbox_inches='tight',
            dpi=600)
```

脚本 5.5 解释

- 1. 定义调色板。
- 2. 设置要绘制的随机点数和分箱数。定义两个正态分布的参数 ($\mu, \sigma$)；设置 $x$ 的范围。
- 3. 按照脚本 5.5 第 3 点的步骤进行。
- 4. 绘制随机样本。
- 5. 对样本进行分箱。
- 6. 按照脚本 5.4 第 5 点的步骤进行；设置 alpha=0.4 以更改透明度级别。存储由 plot() 返回的线条的句柄 (plot1, plot2) 以备后用（见第 7 点）。
- 7. 手动生成图例标签；创建并放置图例。注意传递给 `Axes.legend()` 的 handles=[plot1, plot2] 参数；见第 6 点。

## 参考文献

- 1. 世界银行。人均 GDP（现价美元）- 欧盟。在线获取地址：https://data.worldbank.org/indicator/NY.GDP.PCAP.CD?locations=EU。访问日期：2023 年 2 月 14 日
- 2. Rowntree D (2018) Statistics without tears: An introduction for non-Mathematicians. Penguin UK, London

# 第6章
分组

本章我们探讨用于表示和比较连续或离散变量（目标变量）在分类或数值离散变量（分组变量）各水平上的数据集的图表。在这类图表中，我们有一个度量（目标变量）和一个或多个定义分组的维度。因此，我们面临的情况与表示量级（第2章）时类似，但这里我们希望以更细的聚合程度显示数据，和/或提供关于数据统计分布的一些额外信息，而不是仅显示单个聚合值。

我们有多种选择，选择主要取决于所需的数据聚合程度。我们可以通过*条带图*或*蜂群图*显示每个组中的每个数据点，通过*箱线图*显示每个组的摘要统计量，或通过*小提琴图*可视化整体频率分布。我们还可以以各种方式组合上述图表，例如将条带图与箱线图重叠，或将小提琴图与箱线图重叠。

以下示例考虑的是截至2021年按国家和洲划分的预期寿命数据（数据列表6.1）。数据按国家和洲聚合；因此我们有一个度量（预期寿命）和两个维度（国家和洲）。

### 6.1 条带图

条带图将数据显示为标记——通常是点或圆圈——按行或列（*条带*）组织，每个组对应一个平行的条带。为防止数值相近的点重叠，通常会添加一些*抖动*。这包括通过添加一些随机位移，将每个标记稍微移离其所在的线。图6.1显示了一个带有抖动的垂直条带图。如图所示，y轴代表预期寿命，x轴代表洲，而点代表国家。

使用Seaborn的`stripplot()`创建图6.1中的条带图非常简单。脚本6.1描述了该过程。

数据列表6.1：出生时预期寿命（2021年）。（来源：世界银行[1]，基于知识共享署名4.0国际许可协议（CC BY 4.0））。数值四舍五入到第一位小数，洲由作者添加。注：跨洲国家如俄罗斯、亚美尼亚、哈萨克斯坦、阿塞拜疆、格鲁吉亚和土耳其被视为同时属于亚洲和欧洲。因此，这些国家中的每一个将在列表中出现两次，两条记录分别注明该国家所属的洲为亚洲和欧洲。

```
Country,Continent,Life_expectancy
Afghanistan,Asia,62.0
Albania,Europe,76.5
Algeria,Africa,76.4
Angola,Africa,61.6
Antigua and Barbuda,America,78.5
...
Botswana,Africa,61.1
Brazil,America,72.8
British Virgin Islands,America,74.5
Brunei Darussalam,Asia,74.6
Bulgaria,Europe,71.5
...
```

脚本6.1：条带图（图6.1）

```
"""strip_plot.py"""
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows = 1, ncols = 1)

df = pd.read_csv('data/life-expectancy-2021.csv', comment='#')

sns.stripplot(data=df, y='Life_expectancy', x='Continent',
              hue='Continent', jitter=0.1, edgecolor='auto', linewidth=1,
              ax=ax)

ax.set(**{'xlabel': None, 'ylabel': None})

ax.grid(visible=True, axis='y')
ax.spines[['top', 'right', 'left']].set_visible(False)

title = f'Life expectancy by continent (2021)'
subtitle = 'Both genders, in years. Source: The World Bank.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=40)

fig.savefig('charts/strip-plot.png', dpi=600, bbox_inches='tight')
```

# 按洲划分的预期寿命（2021年）

两性，单位：年。来源：世界银行。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_94_0.png)

图6.1：条带图（脚本6.1）。度量：预期寿命（y轴）。维度：国家（由标记表示；一个点 = 一个国家）和洲（x轴刻度标签）

> 脚本6.1解释

1. 读取数据。
2. 生成条带图。参数：
   - data=df → 源数据。
   - y='Life_expectancy' → 表示度量的变量。
   - x='Continent' → 定义分组的变量。
   - hue='Continent' → 让颜色表示洲。
   - jitter=0.1 → 水平抖动的量（True也能提供一个不错的默认值）。
   - edgecolor='auto' → 标记边缘颜色（默认为edgecolor='grey'）。
   - linewidth=1 → 标记边缘宽度（需要>0才能显示边缘）。
   - ax=ax → 目标坐标轴。
3. 隐藏x轴和y轴标签（否则Seaborn会默认显示它们）。
4. 显示水平网格线；隐藏除底部以外的所有坐标轴边框。

### 6.2 蜂群图

蜂群图是条带图的改进版本，不允许标记重叠。这是通过水平（或垂直）排列标记来实现的，使得任何两个相邻的标记彼此接触但不重叠（图6.2）。因此，蜂群图的形状将在一定程度上再现每个组内数据的概率分布，因为水平扩散与落在度量（目标变量）任何给定区间内的点数成正比。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_95_0.png)

图6.2：蜂群图（由代码片段6.1修改的脚本6.1）。度量：预期寿命（y轴）。维度：国家（标记）和洲（x轴刻度标签）

代码片段6.1展示了如何使用Seaborn的`swarmplot()`生成图6.2中的蜂群图；其余代码与脚本6.1相同。请注意，该方法的工作方式与`stripplot()`非常相似，只是`swarmplot()`的接口中没有jitter参数。

```
代码片段6.1：蜂群图（修改脚本6.1；图6.1）
python
sns.swarmplot(data=df, y='Life_expectancy', x='Continent',
              hue='Continent', edgecolor='auto', linewidth=1, ax=ax)
```

### 6.3 箱线图

箱线图（也称为箱须图）显示每组数据的摘要统计量。箱线图由两部分组成：*箱体*和*须*（图6.3）。箱体显示中位数，两端由两个*铰链*界定，分别代表样本的第一四分位数（$Q_1$）和第三四分位数（$Q_3$）。每条须的末端是一个观测数据点，在图中标记为*下*或*上*极端值。低于或高于极端值的数据点被称为*异常值*（或*离群值*）。然而，对于箱线图中下极端值和上极端值的含义，目前尚无统一标准。两种最流行的选项是：

+   (a) 下极端值和上极端值是最低和最高的数据点（样本的最小值和最大值）；因此在这种情况下不显示异常值。
(b) 下极端值是大于 $Q_1 - 1.5 \times \text{IQR}$ 的第一个数据点，上极端值是小于 $Q_3 + 1.5 \times \text{IQR}$ 的最后一个数据点。

其中IQR代表四分位距，即 $Q_3 - Q_1$。除非另有说明，此后介绍的箱线图默认使用选项(b)。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_96_0.png)

图6.4报告了五大洲的预期寿命箱线图（数据列表6.1）。代码片段6.2展示了如何使用Seaborn的`boxplot()`生成该图表；其余代码与脚本6.1相同。

# 按洲划分的预期寿命（2021年）

两性，单位：年。来源：世界银行。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_97_0.png)

图6.4：箱线图（由代码片段6.2修改的脚本6.1）。度量：预期寿命（y轴）。维度：洲（x轴刻度标签）

代码片段6.2：箱线图（修改脚本6.1；图6.4）

```
sns.boxplot(data=df, y='Life_expectancy', x='Continent', hue='Continent', whis=1.5, showfliers=False, ax=ax)
```

> 代码片段6.2解释

2 生成箱线图。参数（另见脚本6.1的第2点）：

- whis=1.5 → 须的最大长度，以四分位距的分数表示。
- showfliers=False → 不显示异常值。

## 6.4 组合箱线图与条带图

一种同时展示数据点和各组汇总统计量的方法，是在一个图表中组合箱线图和条带图（图6.5）。要生成此图，我们可以依次调用Seaborn的`striplot()`和`boxplot()`函数，如代码片段6.3所示。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_98_0.png)

图6.5：组合箱线图与条带图（基于脚本6.1，由代码片段6.3修改）。度量：预期寿命（y轴）。维度：国家（标记）和洲（x轴刻度标签）

```python
#2a
sns.boxplot(data=df, y='Life_expectancy', x='Continent', hue='Continent',
            whis=1.5, showfliers=False, boxprops={'alpha':0.4}, ax=ax)
#2b
sns.stripplot(data=df, y='Life_expectancy', x='Continent',
              hue='Continent', jitter=0.1, edgecolor='auto', linewidth=1,
```

代码片段6.3解析

- 2a 生成箱线图。参数说明（未在此注释的参数，请参见代码片段6.2第2点的注释）：
  - `boxprops={'alpha':0.4}` → 箱体的透明度
- 2b 生成条带图。参数说明（未在此注释的参数，请参见脚本6.1第2点的注释）：
  - `alpha=0.7` → 标记点的透明度

## 6.5 小提琴图

小提琴图使用核密度估计[2, 第6.6节]来展示数据的近似、平滑概率分布。对于目标变量的每个值，小提琴的宽度与该值对应的概率密度成正比（图6.6）。一方面，我们可以将小提琴图视为蜂群图（第6.2节）的连续对应物；另一方面，它也可以看作是箱线图（第6.3节）的一种变体，它描绘的是概率分布而非汇总统计量。

代码片段6.4展示了如何使用Seaborn的`violinplot()`生成小提琴图。其用法与`stripplot()`非常相似，只需注意第2点中的`inner=None`参数：这指定了每个小提琴的内部部分将不加修饰地绘制。

代码片段6.4：小提琴图（修改自脚本6.1；图6.6）

```python
sns.violinplot(data=df, y='Life_expectancy', x='Continent',
               hue='Continent', inner=None, ax=ax)
```

代码片段6.4解析

- 2 生成小提琴图。参数说明（未在此注释的参数，请参见脚本6.1第2点的注释）：
  - `inner=None` → 小提琴内部不显示数据表示

# 各大洲预期寿命（2021年）

两性合计，单位：年。来源：世界银行。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_100_0.png)

图6.6：小提琴图（基于脚本6.1，由代码片段6.4修改）。度量：预期寿命（y轴）。维度：洲（x轴刻度标签）

## 6.6 组合小提琴图与箱线图

Seaborn的`violinplot()`函数能够绘制内部带有微型箱线图的小提琴图（图6.7）。这可以通过向该方法传递参数`inner='box'`轻松实现，如代码片段6.5所示。或者，我们也可以使用`inner='quartiles'`来绘制四分位数而非内部箱线图，或使用`inner='points'`来显示底层数据点。

代码片段6.5：组合小提琴图与箱线图（修改自脚本6.1；图6.7）

```python
sns.violinplot(data=df, y='Life_expectancy', x='Continent',
    hue='Continent', inner='box')
```

代码片段6.5解析

- 2 生成小提琴图。参数说明（未在此注释的参数，请参见脚本6.1第2点的注释）：
  - `inner='box'` → 在每个小提琴图内部绘制一个微型箱线图。

# 各大洲预期寿命（2021年）

两性合计，单位：年。来源：世界银行。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_101_0.png)

图6.7：组合小提琴图与箱线图（基于脚本6.1，由代码片段6.5修改）。度量：预期寿命。维度：国家（由标记表示）和洲

## 参考文献

1. 世界银行 (2023) 出生时预期寿命（总计，年）。在线获取地址：https://databank.worldbank.org/source/world-developmentindicators/Series/SP.DYN.LE00.IN。访问日期：2023年10月10日
2. Hastie T, Tibshirani R, Friedman J (2001) 统计学习基础：数据挖掘、推断与预测。Springer统计学丛书。Springer，纽约

# 第7章 关系

在许多场景下，展示代表项目、实体或类别的类别之间的联系可能很有用。本章特别关注的是，当这种联系涉及从一个类别/实体到另一个类别/实体的某种单向或双向定量流动时，如何表示类别之间的成对交互。在这类图表中，有一个度量（类别/实体之间的流动量）和一个或多个定义类别的维度。本章介绍了两种表示关系的特定工具：*弦图*和*桑基图*。

## 7.1 弦图

弦图是表示类别间成对关系的一种选择。每对之间的关系可以表示简单的连接、从一个类别到另一个类别的流动，或两个类别之间的双向流动。

从概念上讲，弦图是一个*有向*或*无向伪图*，即一个允许自环和多重边的非简单图[1]。我们考虑两种类型的弦图：*有向*和*无向*。有向弦图（图7.1a）的参考模型是一个没有自环（因为自环按定义是无向的）且每对节点之间最多有两条方向相反的有向边的伪图。在这种情况下，边表示从一个节点到另一个节点的有向流动，例如从一个国家到另一个国家的出口，反之亦然。

无向弦图（图7.1b）的参考模型是一个每对节点之间最多有一条边且允许自环的伪图。在这种情况下，边表示两个节点之间的总流动量（例如，两国之间的总贸易额），而自环表示一个节点内部的流动量（例如，一国国内的总贸易额）。

在弦图中，节点由相邻的同心圆弧段表示，其长度与该节点相关的总流量（流入或流出）成正比；边是圆弧或贝塞尔曲线，其宽度与节点之间的流量成正比（图7.2和7.3）。在有向弦图中，圆弧末端带有箭头，指示流动的方向（图7.2）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_103_0.png)

以下示例展示了如何分别使用有向和无向弦图来显示2021年欧盟七大经济体之间的货物出口和总贸易额。我们有一个度量（出口额或总贸易额）和一个维度（国家）。起始数据的预览见数据列表7.1。

数据列表7.1：2021年欧盟七大经济体之间的货物进出口。字段说明：Reporter_country = 向数据源报告贸易数据的国家，Partner_country = 商品出口或进口的目标或来源国（根据报告国）。Exports, Imports = 以千欧元计的总出口/进口值。（来源：欧盟统计局[2]，根据欧盟统计局条款和条件提供。数据格式由作者重新整理）

```
Reporter_country,Partner_country,Exports,Imports
France,Germany,70602143792,101582777494
France,Italy,39501315437,50333864988
France,Netherlands,20030914013,53708147342
...
Germany,Italy,75503433596,66782718080
Germany,Netherlands,101042197684,175695542219
...
Netherlands,France,63533428383,19501157323
...
```

### 7.1.1 有向弦图

图7.2中的有向弦图展示了2021年欧盟七大经济体之间由报告国申报的总出口额（数据列表7.1）。对于每个报告国，该国所对应的圆弧扇区长度与其向伙伴国的总出口值成正比；对于每对国家，圆弧宽度与从报告国到伙伴国的出口值成正比，箭头指向目标国。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_104_0.png)

图7.2：有向弦图（脚本7.1）。度量：从一个国家到另一个国家的出口额（圆弧宽度；箭头指示流动方向）。维度：国家（由颜色和标签表示）

脚本7.1中提出的实现基于mpl-chord-diagram [3]，这是一个Matplotlib的扩展，允许快速创建弦图。简而言之，该脚本生成一个方阵——流量矩阵 $M(i, j)$，它存储从源节点（报告国，$i$）到目标节点（伙伴国，$j$）的出口量。然后将该矩阵传递给`mpl-chord-diagram.chord_diagram()`方法以生成图表。

## 脚本 7.1：有向弦图（图 7.2）

```python
"""chord_diagram_directed.py"""
from itertools import permutations
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_chord_diagram import chord_diagram
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(5,6))

df = pd.read_csv('data/eu7-trade-2021.csv', comment='#')

reporter_countries = set(df['Reporter_country'])
partner_countries = set(df['Partner_country'])
nodes = list(reporter_countries.intersection(partner_countries))
nodes.sort()

flow = np.zeros((len(nodes),len(nodes)))
pairs = permutations(nodes, r=2)

for pair in pairs:
    idx_reporter_country = nodes.index(pair[0])
    idx_partner_country = nodes.index(pair[1])

    exports = df[(df['Reporter_country'] == pair[0]) &
                 (df['Partner_country'] == pair[1])]['Exports']

    flow[idx_reporter_country][idx_partner_country] = exports

chord_diagram(mat=flow, names=nodes, ax=ax, directed=True, cmap='Set1')

title = f'Exports from/to the seven largest EU economies (2021)'
subtitle = 'In goods. Source: Eurostat.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left')

fig.savefig('charts/chord-diagram-directed.png', dpi=600,
            bbox_inches='tight')
```

## 脚本 7.1 详解

1.  读取数据。
2.  定义节点（获取同时出现在源列和目标列中的国家）。
3.  创建一个空的流量矩阵。
4.  将边定义为节点集合上所有长度为二的排列。
5.  遍历国家对。
6.  将每对中的第一个和第二个元素分别设为报告国和伙伴国。
7.  将出口值存储在流量矩阵中。注意，第 (i, j) 个元素表示从第 i 个节点到第 j 个节点的流量。同时请记住，索引必须与节点容器中节点的存储顺序保持一致。
8.  生成弦图。参数：
    - `mat=flow` → 流量矩阵。
    - `names=nodes` → 将显示在相应圆形扇区旁边的节点名称。
    - `ax=ax` → 目标坐标轴。
    - `directed=True` → 使边有向（用箭头标记终点）。
    - `cmap='Set1'` → 为节点和边选择一个定性调色板。

### 7.1.2 无向弦图

我们现在说明如何使用无向弦图来可视化 2021 年七大欧盟经济体之间的总贸易额（图 7.3）。我们再次从数据清单 7.1 中报告的数据开始；然后，对于每一对报告国/伙伴国，我们计算从前者到后者以及反向的进出口总和作为总贸易额。该解决方案与脚本 7.1 中提出的方案非常相似；因此我们只注释代码中发生显著变化的部分。

## 脚本 7.2：无向弦图（图 7.3）

```python
"""chord_diagram_undirected.py"""
from itertools import permutations
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_chord_diagram import chord_diagram
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(5,6))

df = pd.read_csv('data/eu7-trade-2021.csv', comment='#')
df['Total_trade'] = df['Exports'] + df['Imports']

reporter_countries = set(df['Reporter_country'])
partner_countries = set(df['Partner_country'])
nodes = list(reporter_countries.intersection(partner_countries))
nodes.sort()
```

## 七大欧盟经济体之间的总贸易额（2021）

货物。来源：欧盟统计局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_107_0.png)

图 7.3：无向弦图（脚本 7.1）。度量：国家间总贸易额（弧宽）。维度：国家（颜色和标签）

```python
flow = np.zeros((len(nodes),len(nodes)))
pairs = permutations(nodes, r=2)
for pair in pairs:
    
    idx_reporter_country = nodes.index(pair[0])
    idx_partner_country = nodes.index(pair[1])
    
    tot_trade = df[(df['Reporter_country'] == pair[0]) & 
                   (df['Partner_country'] == pair[1])]['Total_trade']
    
    flow[idx_reporter_country][idx_partner_country] = tot_trade

chord_diagram(mat=flow, names=nodes, ax=ax, directed=False, cmap='Set1')

title = f'Total trade between the seven largest EU economies (2021)'
subtitle = 'In goods. Source: Eurostat.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left')

fig.savefig('charts/chord-diagram-undirected.png', dpi=600,
            bbox_inches='tight')
```

## 脚本 7.2 详解

1.  读取数据并向数据框添加一个 'Total_trade' 列。
2.  将总贸易值存储在流量矩阵中。
3.  生成图表。参数（未在此注释的参数请参见脚本 7.1）：
    - `directed=False` → 使边无向。

## 7.2 桑基图

桑基图可用于表示流程、能源、材料或任何其他类型资源在过程或系统中的流动。它们以马修·H·桑基船长的名字命名，他首次构想出这种图表来展示蒸汽机的能效 [4]。从概念上讲，桑基图是一个有向无环图（DAG——图 7.4）。让我们回顾一下，有向图由以下部分组成：

(a) 一个非空的节点集合
(b) 一个称为边（或弧）的节点有序对集合

如果一条相邻边的序列（路径）的首尾节点相同，则称其形成一个环。有向无环图是一个没有环的有向图 [5, 6]。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_108_0.png)

在桑基图中，边携带有关该边起始节点和终止节点之间流动的信息。边的宽度与流量成正比，流量值也可以显示在边上（图 7.5 和 7.6）。桑基图的结构与 AoA PERT 图（在第 14.2 节中讨论）非常相似。在接下来的例子中，我们将考虑两种常见情况：

(a) 一对多，数据从一个类别流向多个类别
(b) 多对多，流量从多个类别流向多个类别

传统上，桑基图采用水平布局，流量从左向右流动 [7]，但也可以采用不同的排列方式。

### 7.2.1 一对多桑基图

在本节中，我们展示一个一对多桑基图，描绘 2021 年德国向六大欧盟经济体的总出口（图 7.5）。该示例再次基于数据清单 7.1 中显示的数据。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_109_0.png)

遗憾的是，在撰写本文时，Matplotlib 对桑基图的支持尚不完善；因此，脚本 7.3 中提出的解决方案依赖于另一个包：Plotly [8]。如图所示，该脚本的关键在于将节点定义为字符串列表 (6)，将边定义为表示起始节点和终止节点的索引对列表 (7)。

## 脚本 7.3：一对多桑基图（图 7.5）

```python
"""sankey_one_to_many.py"""
import pandas as pd
import plotly.graph_objects as go
from colorbrewer import Set3 as palette

reporter_country = 'Germany'

df = pd.read_csv('data/eu7-trade-2021.csv', comment='#')
df = df[df['Reporter_country'] == reporter_country]

df.sort_values(by='Exports', inplace=True, ascending=False)
df['Exports'] = df['Exports']/10**9

cpalette = palette[df.shape[0] + 1]
node_colours = [f'rgb({c[0]:d},{c[1]:d},{c[2]:d})' for c in cpalette]
edge_colours = node_colours[1::]

source_nodes_ids = [0] * df.shape[0]
target_nodes_ids = list(range(1, df.shape[0]+1))

node_labels = [reporter_country] + [f'{pcountry} {w:4.1f}' for
                pcountry, w in zip(df['Partner_country'], df['Exports'])]

nodes = {'thickness':5, 'line':{'color':'black', 'width':0.5},
         'label':node_labels, 'color':node_colours}

edges = {'source':source_nodes_ids, 'target':target_nodes_ids,
         'value':df['Exports'], 'line':{'color':'black', 'width':0.2},
         'color':edge_colours, 'arrowlen':15}

ptfig = go.Figure(data=[go.Sankey(node=nodes, link=edges)])

ptfig.update_layout(font_family='Times New Roman', font_color='black',
                    font_size=16)

ptfig.add_annotation(
    {'text':(f'<b>{reporter_country} exports to the EU by partner '
             f'country (2021)</b>'),
     'x':0.0, 'y':1.3, 'xanchor':'left', 'showarrow':False,
     'font':{'color':'black', 'size':26}})

ptfig.add_annotation(
    {'text':'Total exports in goods [bn EUR]. Source: Eurostat.',
     'x':0.0, 'y':1.2, 'xanchor':'left', 'showarrow':False,
     'font':{'color':'black', 'size':20}})
ptfig.update_layout(font_family="Times New Roman")
ptfig.write_image(file='charts/sankey-one-to-many.png', scale=3)
```

## 脚本 7.3 详解

1.  读取数据并按报告国（德国）进行筛选。
2.  按出口值降序排序，并将数值转换为十亿欧元。
3.  定义一个定性调色板，其条目数与国家总数相同。请注意，图表中的节点数将与国家数一致。
4.  将调色板的条目转换为 Plotly 兼容的格式。
5.  设置边的颜色。请注意，边的数量将与伙伴国数量相同，即等于国家总数减一。
6.  定义源节点（报告国）和目标节点（伙伴国）的 ID。
7.  创建每个节点上显示的标签。让起始节点仅显示报告国的名称，目标节点显示伙伴国的名称和出口金额。
8.  以 Plotly 兼容的格式定义节点：
    - 'thickness': 5 → 所有节点的水平宽度
    - 'line': {'color': 'black', 'width': 0.5} → 所有节点的边框颜色和宽度
    - 'labels': node_labels, 'colors': colours → 每个节点的标签和填充颜色
9.  以 Plotly 兼容的格式定义边：
    - 'source': source_nodes_ids, 'target': target_nodes_ids → 每条边的起始和结束节点的索引
    - 'value': df['Exports'] → 每条边的粗细（与每条边起始和结束节点之间的流量成正比）
    - 'line': {'color': 'black', 'width': 0.2} → 所有边标签的字体宽度和颜色
    - 'color': edge_colours → 每条边的填充颜色
    - 'arrowlen': 15 → 所有边箭头的长度（以像素为单位）
10. 创建图表。
11. 更新整体图形设置。参数：
    - font_family='Times New Roman', font_color='black', font_size=16 → 全局字体族、颜色和大小。
12. 添加标题。参数：
    - 'text': f'<b>{reporter_country} exports by partner country in the EU (2021)</b>' → 设置标题字符串；使用 HTML 标记 <b></b> 表示粗体。
    - 'x':0.0, 'y':1.3, 'xanchor':'left' → 定义文本位置和锚点。
    - 'showarrow':False → 隐藏箭头（默认显示）。
    - 'font':{'color':'black', 'size':26} → 设置字体大小和颜色。
13. 按照第 11 步的方法处理副标题。
14. 设置整体字体族。
15. 保存图像。参数：
    - file='charts/sankey-one-to-many.png' → 目标文件
    - scale=3 → 缩放因子（使用大于 1.0 的值以提高图像分辨率）

### 7.2.2 多对多桑基图

我们现在演示如何使用桑基图来表示 2021 年欧盟三大经济体（德国、法国和意大利）对拉丁美洲四大经济体（巴西、墨西哥、阿根廷和哥伦比亚）的总出口。源数据如数据列表 7.2 所示。图表右侧节点上的数值报告了每个欧盟国家的总出口；左侧节点上的数值报告了每个拉丁美洲国家的总进口（图 7.6）。

数据列表 7.2：欧盟三大经济体对拉丁美洲四大经济体的出口（2021 年）。字段说明：Reporter_country = 向数据源报告贸易数据的国家，Partner_country = 商品出口或进口（根据报告国）的国家，Exports, Imports = 以千欧元计的总出口/进口值。（来源：欧盟统计局 [2]，根据欧盟统计局条款和条件提供。数据格式由作者重新整理）

```
Reporter_country,Partner_country,Exports,Imports
France,Argentina,981560642,430175145
France,Brazil,3427719138,2546304560
...
Germany,Argentina,2235596827,692893928
...
Italy,Argentina,1030733544,903918106
Italy,Brazil,4573784895,4276283710
...
```

## 欧盟对拉丁美洲的出口（2021 年）

货物总出口量 [十亿欧元]。来源：欧盟统计局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_113_0.png)

图 7.6：多对多桑基图（脚本 7.4）。度量：从源国到目标国的出口量（由弧线宽度表示；箭头表示流量方向）。维度：国家（由颜色和标签表示）

脚本 7.4 中提供的解决方案的主干与列表 7.3 中介绍的相同。代码的核心部分再次是节点和边的定义，包括各自的颜色和标签。

脚本 7.4：多对多桑基图（图 7.6）

```python
"""sankey_many_to_many.py"""
from itertools import product
import pandas as pd
import plotly.graph_objects as go
from colorbrewer import Accent as palette

df = pd.read_csv('data/eu3-to-sa4-trade-2021.csv', comment='#')
df['Exports'] = df['Exports']/10**9

reporter_countries = set(df['Reporter_country'])
partner_countries = set(df['Partner_country'])

all_countries = list(reporter_countries) + list(partner_countries)
country_ids = {country: i for i, country in enumerate(all_countries)}

labels = list()
for country in all_countries:
    value = df[(df['Reporter_country'] == country) |
               (df['Partner_country'] == country)]['Exports'].sum()
    labels.append(f'{country} ({value:4.1f})')

alpha = 0.7

cpalette = palette[len(reporter_countries)]
colours_reporter = [f'rgba({c[0]:d},{c[1]:d},{c[2]:d},{alpha:3.2f})'
                   for c in cpalette]

colours_partner = ['rgba(127,127,127,0.0)'] * len(partner_countries)
all_colours = colours_reporter + colours_partner

source_nodes_ids, target_nodes_ids, weights, edge_colours = \
    [list() for i in range(4)]

for reporter_country, partner_country in product(reporter_countries,
                                               partner_countries):
    source_nodes_ids.append(country_ids[reporter_country])
    target_nodes_ids.append(country_ids[partner_country])

    df_slice = df[((df['Reporter_country'] == reporter_country) &
                   (df['Partner_country'] == partner_country))]
    weights.append(df_slice['Exports'].values[0])

    edge_colours.append(all_colours[country_ids[reporter_country]])

nodes = {'thickness':5, 'line':{'color':'black', 'width':0.5},
         'label':labels,
         'color':colours_reporter + colours_partner}

edges = {'source':source_nodes_ids, 'target':target_nodes_ids,
         'value':weights, 'line':{'color':'black', 'width':0.2},
         'color':edge_colours, 'arrowlen':15}

ptfig = go.Figure(data=[go.Sankey(node=nodes, link=edges)])

ptfig.update_layout(font_family='Times New Roman', font_color='black',
                    font_size=16)

ptfig.add_annotation(
    {'text':'<b>Exports from EU to Latin America (2021)</b>',
     'x':0.0, 'y':1.3, 'xanchor':'left', 'showarrow':False,
     'font':{'color':'black', 'size':26}})
ptfig.add_annotation(
    {'text':'Total exports in goods [bn EUR]. Source: Eurostat.',
     'x':0.0, 'y':1.2, 'xanchor':'left', 'showarrow':False,
     'font':{'color':'black', 'size':20}})

ptfig.update_layout(
    font_family="Times New Roman",
)

ptfig.write_image(file='charts/sankey-many-to-many.png', scale=3)
```

## 脚本 7.4 详解

1.  获取报告国（源）和伙伴国（目标）。
2.  为每个国家分配一个唯一的 ID。
3.  让节点标签显示：
    - 对于每个报告国（左侧节点），显示其对所有伙伴国的总出口
    - 对于每个伙伴国（右侧节点），显示其从所有报告国获得的总出口
4.  定义边填充的透明度值。这在技术上并非必需，但可以改善图表外观，因为有些边会重叠。
5.  对于报告国（左侧节点），从定性调色板中选择颜色。这些颜色也将用作边的颜色。
6.  为伙伴国（右侧节点）选择浅灰色。
7.  边是所有报告国/伙伴国的配对；遍历它们。
8.  存储当前边的源节点和目标节点的 ID。
9.  存储当前边的权重（粗细）。
10. 存储当前边的颜色（与起始节点的颜色相同）。

关于此处未注释的部分，请参考脚本 7.3 的说明。

## 参考文献

1.  Weisstein EW (2003) Pseudograph. From MathWorld–A Wolfram Web Resource. Available online at https://mathworld.wolfram.com/Pseudograph.html. Accessed 30 November 2022
2.  Eurostat (2023) EU trade since 1999 by SITC. Online data code ds-018995. Available at https://ec.europa.eu/eurostat/databrowser/view/ds-018995/legacyMultiFreq/table?lang=en. Last Revised on 15 December 2023. Accessed 12 October 2023
3.  Various Authors (2022) mpl-chord-diagram library. Available online at https://codeberg.org/tfardet/mpl_chord_diagram. Accessed 29 November 2022
4.  Schmidt M (2008) The Sankey diagram in energy and material flow management – Part II: methodology and current applications. J Ind Ecol 12:173–85
5.  Wilson RJ (2010) Introduction to graph theory, 5th edn. Pearson, Harlow
6.  Weisstein EW. Graph Cycle. From MathWorld–A Wolfram Web Resource. Publisher:Wolfram Research, Inc. Available online at https://mathworld.wolfram.com/GraphCycle.html. Accessed 23 November 2022

## 参考文献

7. Schwabish J (2021) 更好的数据可视化。面向学者、研究人员和专家的指南。哥伦比亚大学出版社，纽约

8. Plotly Technologies Inc (2015) 协作式数据科学。在线获取地址：https://plot.ly。访问日期：2023年12月29日。蒙特利尔，魁北克省

# 第8章
双变量数据

本章讨论双变量观测，即数据点由数值型（离散或更常见的连续）变量的值对 (x, y) 组成的观测。这些变量可以代表原始特征（例如身高、体重、血压），也可以是通过某些降维程序（如主成分分析、t-SNE等，方法综述见[1]）从原始多维数据转换而来的结果。在这种场景下，我们总是有两个度量（x 和 y），以及零个、一个或多个维度。当存在维度时，它们将每个数据点标记为属于一个或多个类别/类别。

表示双变量数据的主要工具是*散点图*，这也是本章的重点。通过散点图表示双变量数据在探索性数据分析中扮演着重要角色，尤其适用于：

- 1. 评估变量之间的*相关性*（或缺乏相关性）
- 2. 可视化*聚类*

## 8.1 散点图

散点图将观测描绘为*xy*平面上的点。维度（如果存在）通过标记的颜色、深浅和/或形状进行编码。与同样处理双变量数据的折线图（第4.1节）不同，这里没有因变量和自变量之分，因此选择哪个变量放在哪个轴上是任意的（两个轴可以安全地互换）。出于同样的原因——并且再次与折线图不同——散点图的点之间没有用线连接，因为数据中通常没有隐含的顺序。

在接下来的章节中，我们展示了基于经典鸢尾花物种数据集[2]的散点图示例。该数据集包含总共150个观测，每种鸢尾花植物各50个，分别是*Iris setosa*、*Iris virginica*和*Iris versicolor*（见图8.1）。每个数据点由四个特征组成：花萼的长度和宽度，以及花瓣的长度和宽度。每条记录还报告了类别标签和观测ID（见数据列表8.1）。

数据列表8.1：鸢尾花物种数据集。（来源：UCI机器学习库，通过Kaggle [6]。公共领域）

```
Id,SepalLengthCm,SepalWidthCm,PetalLengthCm,PetalWidthCm,Species
1,5.1,3.5,1.4,0.2,Iris-setosa
2,4.9,3.0,1.4,0.2,Iris-setosa
...
54,5.5,2.3,4.0,1.3,Iris-versicolor
55,6.5,2.8,4.6,1.5,Iris-versicolor
...
102,5.8,2.7,5.1,1.9,Iris-virginica
...
```

![](img/fb3f980dd876ecdd28627fd7231b7ac1_118_0.png)

图8.1：鸢尾花数据集中的物种：样本图片。（来源：维基共享资源。致谢：美国鱼类及野生动物管理局（setosa [3] 和 versicolor [4]），Robert H. Mohlenbrock @ USDA-NRCS PLANTS Database/USDA NRCS（virginica [5]）。公共领域（所有图片）。从原始图片裁剪）

### 8.1.1 用于相关性分析的基本散点图

散点图的一个典型应用是评估两个变量之间的潜在相关性（相关性讨论另见附录A）。例如，图8.2绘制了鸢尾花花萼长度与花瓣长度的关系图，以展示这两个特征之间的潜在关系。为了进行定量分析，该图还报告了皮尔逊线性相关系数 (r) 和斯皮尔曼等级相关系数 (ρ) 的值。

# 鸢尾花花萼长度与花瓣长度的关系

来源：鸢尾花数据集。UCI机器学习库（通过Kaggle）

![](img/fb3f980dd876ecdd28627fd7231b7ac1_119_0.png)

图8.2：散点图（脚本8.1）。度量：花萼长度和花瓣长度。维度：无。图表左上角的文本注释报告了皮尔逊和斯皮尔曼相关系数的值

乍一看，我们可以观察到两个度量之间存在整体正相关，这得到了两个相关系数值的证实。脚本8.1展示了如何通过Axes.scatter()生成该图。

```python
"""scatter_plot.py"""
import matplotlib.pyplot as plt
import pandas as pd
from scipy.stats import pearsonr, spearmanr
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(5,6))

df = pd.read_csv('data/iris.csv', comment='#')
x, y = df['SepalLengthCm'], df['PetalLengthCm']

ax.scatter(x=x, y=y, linewidths=0.5, edgecolors='black')

r, rho = pearsonr(x=x, y=y)[0], spearmanr(a=x, b=y)[0]

annotation = f'$r$ = {r:3.2f}, $\u03C1$ = {rho:3.2f}'
ax.text(0.05, 0.95, s=annotation, transform=ax.transAxes, fontsize=13,
        verticalalignment='top')

ax.set_xlabel('Sepal length [cm]')
ax.set_ylabel('Petal length [cm]')
ax.spines[['right', 'top']].set_visible(False)
ax.axis('equal')

title = 'Iris sepal length vs. petal length'
subtitle = ('Source: The Iris Dataset. UCI Machine Learning Repository '
            '(via Kaggle)')
set_title_and_subtitle(fig=fig, title=title, alignment='left',
                       subtitle=subtitle)

fig.savefig('charts/scatter-plot.png', dpi=600, bbox_inches='tight')
```

> 脚本8.1解析

1. 读取数据并选择要绘制的变量。
2. 创建散点图。参数：
   - x=x, y=y → x 和 y 变量
   - linewidths=0.5 → 标记边缘宽度
   - edgecolors='black' → 标记边缘颜色
3. 计算皮尔逊 r 和斯皮尔曼 ρ。
4. 在图上标注 r 和 ρ。

### 8.1.2 带回归线和置信区间的散点图

两个变量之间的整体相关趋势可以通过在散点图上叠加回归模型来进一步凸显。例如，图8.3中的图表显示了与图8.2相同的散点图，并叠加了拟合的回归线和相应的95%置信区间（阴影区域）。
脚本8.2中提出的实现方案使用Seaborn的regplot()一次性生成散点图和回归线。为了简单起见，我们在此省略了相关系数的显示，但当然可以使用脚本8.1中介绍的相同代码轻松恢复。

# 鸢尾花花萼长度与花瓣长度的关系

来源：鸢尾花数据集。UCI机器学习库（通过Kaggle）

![](img/fb3f980dd876ecdd28627fd7231b7ac1_121_0.png)

图8.3：带回归线和95%置信区间的散点图（脚本8.2）。度量：花萼长度（x轴）和花瓣长度（y轴）。维度：无

# 脚本8.2：带回归线和95%置信区间的散点图（图8.3）

```python
"""scatter_plot_with_regline.py"""
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(5,6))

df = pd.read_csv('data/iris.csv', comment='#')

sns.regplot(data=df, x='SepalLengthCm', y='PetalLengthCm', ci=95, ax=ax,
            scatter_kws={'linewidths':0.5, 'edgecolor':'black'})

ax.set_xlabel('Sepal length [cm]')
ax.set_ylabel('Petal length [cm]')
ax.spines[['right', 'top']].set_visible(False)
ax.axis('equal')

title = 'Iris sepal length vs. petal length'
subtitle = ('Source: The Iris Dataset. UCI Machine Learning Repository '
            '(via Kaggle)')
set_title_and_subtitle(fig=fig, title=title, alignment='left',
                       subtitle=subtitle)

fig.savefig('charts/scatter-plot-with-regline.png', dpi=600,
            bbox_inches='tight')
```

> **脚本8.2解析**

1. 读取数据。
2. 创建散点图和回归线。参数：
   - `data=df` → 包含数据的数据框
   - `x='SepalLengthCm', y='PetalLengthCm'` → x 和 y 变量
   - `ci=95` → 估计回归线的置信区间宽度
   - `ax=ax` → 目标坐标轴
   - `scatter_kws={'linewidths':0.5,'edgecolor':'black'}` → 标记边缘宽度和颜色

### 8.1.3 用于成对相关性分析的散点图矩阵

散点图矩阵是一种常用工具，用于在单个图表中可视化多个变量之间的成对关系。这种表示是一个方阵，其中每个 (i, j) 单元格包含第 i 个变量与第 j 个变量的散点图。这是第4.1.3节讨论的小倍数技术的另一个应用示例。图8.4再次展示了基于鸢尾花数据集（数据列表8.1）的示例。该图报告了四个特征之间所有的成对散点图。在此图表中，我们总共有四个度量（四个特征）和一个维度（特征对）。

脚本8.3中描述的实现使用了子图和Matplotlib的Axes.scatter()。然而，其他解决方案也是可能的；例如，Seaborn的pairplot()是一个有效的替代方案。尽管如此，我们相信所提出的技术提供了更大的灵活性和必要时进行微调的能力。

# 鸢尾花数据集：散点图矩阵

来源：鸢尾花数据集。UCI机器学习库（通过Kaggle）

![](img/fb3f980dd876ecdd28627fd7231b7ac1_123_0.png)

图 8.4：散点图矩阵（脚本 8.3）。度量：花瓣长度、花瓣宽度、花萼长度和花萼宽度。维度：特征对

脚本 8.3：散点图矩阵（图 8.4）

```python
"""scatter_plot_matrix.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

df = pd.read_csv('data/iris.csv', comment='#')

features = {'SepalLengthCm': 'Sepal length [cm]',
            'PetalLengthCm': 'Petal length [cm]',
            'SepalWidthCm': 'Sepal width [cm]',
            'PetalWidthCm': 'Petal width [cm]'}

fig, axes = plt.subplots(nrows=len(features), ncols=len(features),
                        figsize=(8,8))

for i, (ifeat_name, ifeat_label) in enumerate(features.items()):
    for j, (jfeat_name, jfeat_label) in enumerate(features.items()):

        x, y = df[ifeat_name], df[jfeat_name]
        axes[i,j].scatter(x=x, y=y, edgecolors='black', linewidths=0.5)

        if i == len(features)-1:
            axes[i,j].set_xlabel(jfeat_label)
        if j == 0:
            axes[i,j].set_ylabel(ifeat_label)

        axes[i,j].spines[['right', 'top']].set_visible(False)

title = 'Iris dataset: scatter plot matrix'
subtitle = ('Source: The Iris Dataset. UCI Machine Learning Repository '
            '(via Kaggle)')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=30, v_offset=20)

fig.savefig('charts/scatter-plot-matrix.png', dpi=600,
            bbox_inches='tight')
```

> 脚本 8.3 解析

1.  为特征分配友好的名称（将用作子图中的x轴和y轴标签；参见第5点）。
2.  创建一个包含m×m子图矩阵的图形，其中m是特征的数量。
3.  遍历特征对。
4.  生成第(i, j)个散点图。
5.  仅在左侧列的图中显示y轴标签，仅在底部行的图中显示x轴标签。
6.  从每个子图中移除左侧和顶部的轴脊。

### 8.1.4 用于聚类可视化的散点图

散点图的第二个主要用途是揭示数据中潜在的模式，例如显示属于同一组（由一个或多个维度定义）的点是否倾向于彼此更接近，而不是与组外的点更接近。在这种类型的散点图中，定义类别的维度通常通过标记颜色和/或形状进行编码。

图 8.5 展示了前几节中介绍的散点图的一个变体。在这个例子中，我们再次使用了两个度量（花萼长度和花瓣宽度）和一个维度，即鸢尾花物种，即山鸢尾、变色鸢尾或维吉尼亚鸢尾。颜色和形状都被用来编码鸢尾花物种（冗余编码）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_125_0.png)

图 8.5：用于聚类可视化的散点图（脚本 8.4）。度量：花萼长度（x轴）和花瓣宽度（y轴）。维度：鸢尾花物种（标记颜色和形状）

脚本 8.4 展示了通过Seaborn的`scatterplot()`生成图 8.5 中的图表是多么简单。

```python
"""scatter_plot_with_categories.py"""
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(5,6))

df = pd.read_csv('data/iris.csv', comment='#')

colours, shapes = ['#66c2a5', '#fc8d62', '#8da0cb'], ['o', 's', 'D']

sns.scatterplot(data=df, x='SepalLengthCm', y='PetalWidthCm',
                hue='Species', style='Species', palette=colours,
                markers=shapes, edgecolor='k', linewidth=0.5)

ax.legend(frameon=False)

ax.set_xlabel('Sepal length [cm]')
ax.set_ylabel('Petal width [cm]')
ax.spines[['right', 'top']].set_visible(False)

title = 'Iris sepal length vs. petal length'
subtitle = ('Source: The Iris Dataset. UCI Machine Learning Repository '
            '(via Kaggle)')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=30, v_offset=15)

fig.savefig('charts/scatter-plot-with-categories.png', dpi=600,
            bbox_inches='tight')
```

> 脚本 8.4 解析

1.  定义用于表示类别的颜色和标记符号。
2.  生成散点图。参数（未在此注释的参数请参见脚本 8.2 的注释）：
    1.  `hue='Species', style='Species'` → 标记颜色和样式表示物种。
    2.  `palette=colours, markers=shapes` → 定义如何绘制和着色不同类别的标记。
3.  移除图例的边框。

### 8.1.5 用于聚类可视化的散点图（花式版本）

我们在此展示第 8.1.4 节讨论的散点图的一个花式变体，其中我们用三种鸢尾花物种的图片来装饰图表（图 8.6）。
脚本 8.5 展示了一种实现方法。第一部分本质上重述了脚本 8.4 中描述的实现；因此我们不再进一步评论。在第二部分中，我们使用`Axes.inset_axes()`来添加图片插图。

# 鸢尾花数据集：花萼长度 vs. 花瓣宽度

来源：鸢尾花数据集。UCI机器学习库（通过Kaggle）

![](img/fb3f980dd876ecdd28627fd7231b7ac1_127_0.png)

图 8.6：用于聚类可视化的散点图，花式版本（脚本 8.5）。度量：花萼长度（x轴）和花瓣宽度（y轴）。维度：鸢尾花物种（标记形状和颜色）

脚本 8.5：标记形状和颜色表示类别的散点图，花式版本（图 8.6）

```python
"""scatter_plot_with_categories_fancy_version.py"""
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(5,6))

df = pd.read_csv('data/iris.csv', comment='#')

colours, styles = ['#66c2a5', '#fc8d62', '#8da0cb'], ['o', 's', 'D']
img_folder, ext = 'resources/pictures', 'png'
names = ['Iris-setosa', 'Iris-versicolor', 'Iris-virginica']

sns.scatterplot(data=df, x='SepalLengthCm', y='PetalWidthCm',
                hue='Species', style='Species', palette=colours,
                markers=styles, hue_order=names, style_order=names,
                edgecolor='k', linewidth=0.5, legend=False)

ax.set_xlabel('Sepal length [cm]')
ax.set_ylabel('Petal width [cm]')
ax.spines[['right', 'top']].set_visible(False)
ax.axis('equal')

x_bounds = ax.get_xbound()
y_bounds = ax.get_ybound()
ax_width = x_bounds[1] - x_bounds[0]
ax_height = y_bounds[1] - y_bounds[0]
ax_form_factor = ax_height/ax_width

h_starting_pos, v_starting_pos = 0.45, 0.10
h_spacing, v_spacing = 0.05, 0.075/ax_form_factor
width, height = 0.15, 0.15/ax_form_factor

for idx, item in enumerate(zip(colours, names)):

    h_pos = h_starting_pos + idx*(h_spacing + width)
    v_pos = v_starting_pos + idx*v_spacing

    axin = ax.inset_axes(bounds=[h_pos,v_pos,width,height])
    image = plt.imread(f'{img_folder}/{item[1]}.{ext}', format=ext)
    axin.imshow(image)

    axin.set_xticks([])
    axin.set_yticks([])
    axin.set_xlabel(f'{item[1]}', color=item[0])

    axin.spines[['left','bottom','right','top']].set_linewidth(3)
    axin.spines[['left','bottom','right','top']].set_color(item[0])

title = 'Iris dataset: Sepal length vs. petal width'
subtitle = 'Source: The Iris Dataset. UCI Machine Learning Repository (via Kaggle)'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=15, v_offset=15)

fig.savefig('charts/scatter-plot-with-categories-fancy-version.png',
            dpi=600, bbox_inches='tight')
```

> 脚本 8.5 解析

1.  定义代表三种鸢尾花物种的图像文件的名称、扩展名和源文件夹。
2.  确定坐标轴的纵横比（y轴长度除以x轴长度）。这对于生成用于鸢尾花物种图片的方形插图是必需的（参见第6点）。
3.  定义插图的大小和位置；在需要时应用纵横比校正。所有值均以坐标轴坐标表示。具体来说：
    - `h_starting_pos`, `v_starting_pos` → 第一个插图（从左到右）左下角的坐标。
    - `h_spacing`, `v_spacing` → 两个相邻插图之间的水平和垂直间距。
    - `width`, `height` → 插图的宽度和高度。
4.  遍历鸢尾花物种。
5.  计算当前物种插图左下角的坐标。
6.  生成插图，加载图像，并在插图中显示。
7.  移除插图坐标轴的刻度但不移除轴脊；使用x轴标签显示类别名称。
8.  设置当前插图的轴脊颜色，使其与相应的鸢尾花物种颜色匹配；调整边缘粗细。

### 8.1.6 数据恐龙十二宫

在本章的最后一节，我们希望再次强调散点图在探索性数据分析中的价值。在一篇现已成为经典的简短通讯中，Alberto Cairo 建议永远不要仅凭摘要统计量，而应始终先查看数据 [7]。为了使他的观点令人信服，他提出了一个名为“数据恐龙”的原创数据集。Matejka 和 Fitzmaurice [8] 将 Cairo 的想法更进一步，创建了数据恐龙十二宫。这是一个包含13个双变量数据集（数据恐龙加上另外12个；见数据列表 8.2）的集合，具有以下关键特征：它们的摘要统计量（x和y的均值和标准差，x和y之间的皮尔逊相关系数）在小数点后第二位是相等的，但它们的分布却截然不同，如图 8.7 所示。

脚本 8.6 再次使用小多图来显示数据恐龙十二宫的13个数据集以及摘要统计量。我们首先创建一个4×4的子图网格，然后使用左上角的位置报告摘要统计量，接下来的13个位置显示每个数据集的散点图。最后，我们使图表右下角的两个未使用的子图不可见。

## 数据列表 8.2：Datasaurus 十二数据集。由作者使用 R 4.1.2 版 [9] 和 datasauRus 0.1.7 版 [10] 生成。首次由 Matejka 和 Fitzmaurice [8] 提出

```
dataset x y
dino,55.3846,97.1795
dino,51.5385,96.0256
dino,46.1538,94.4872
...
away,32.3311102266,61.411101248
away,53.4214628807,26.1868803879
...
h_lines,53.366566866,90.2080300059
h_lines,52.8019793617,90.0880645063
```

## 脚本 8.6：Datasaurus 十二数据集（图 8.7）

```python
"""scatter_plot_datasaurus_dozen.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

grid_spec = {'hspace':0.35, 'wspace':0.3}
fig, axs = plt.subplots(nrows=4, ncols=4, figsize=(8.5,9),
                        gridspec_kw=grid_spec)
axs = axs.flatten()

df = pd.read_csv('data/datasaurus_dozen.csv', comment='#')

cols, funs = ('x', 'y'), ('mean', 'std')
stats = {f'{col} {fun}': df[col].agg(fun) for col in cols for fun in funs}
stats['r (x,y)'] = df['x'].corr(df['y'])

text = str().join([f'{key} = {val:4.2f}\n' for key, val in stats.items()])
axs[0].text(0.15, 0.45, s=text, va='center')
axs[0].set_title('Summary stats')
axs[0].set_xticks([]); axs[0].set_yticks([])

groups = df.groupby('dataset')
for idx, (name, group) in enumerate(groups):
    axs[idx+1].set_title(name)
    axs[idx+1].scatter(x=group['x'], y=group['y'], edgecolors='black',
                        linewidths=0.5)

[ax.axis('off') for ax in axs[-2::]]

title = 'The Datasaurus dozen'
subtitle = 'Data generated with R ver. 4.1.2 and datasauRus ver. 0.1.7.'
set_title_and_subtitle(
    fig=fig, title=title, subtitle=subtitle, alignment='left',
    v_offset=10, h_offset=55)

fig.savefig('charts/scatter-plot-datasaurus-dozen.png',
            bbox_inches='tight', dpi=600)
```

## 8.1 散点图

### Datasaurus 十二数据集

使用 R 4.1.2 版和 datasauRus 0.1.7 版生成的数据。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_131_0.png)

图 8.7：来自 Datasaurus 十二数据集的散点图（脚本 8.6）。度量：$x$, $y$。维度：数据集

> **脚本 8.6 解释**

1.  创建一个包含 $4 \times 4$ 子图矩阵的图形。
2.  计算汇总统计量：$x$ 和 $y$ 的均值与标准差，以及 $x$ 和 $y$ 之间的皮尔逊相关系数。
3.  使用左上角的子图显示汇总统计量。
4.  对于每组数据，在一个子图中显示相应的散点图。
5.  隐藏空子图的坐标轴。

## 参考文献

1.  Jia W, Sun M, Lian J, Hou S (2022) Feature dimensionality reduction: a review. Complex Intell Syst 8:2663–93
2.  Fisher RA (1936) The use of multiple measurements in taxonomic problems. Ann Eugen 7:179–88
3.  U.S. Fish and Wildlife Service (2024) Wild iris flower iris setosa. Available online at https://pixnio.com/flora-plants/flowers/iris-pictures/wild-iris-flower-iris-setosa. Accessed 5 January 2024
4.  U.S. Fish and Wildlife Service (2024). Iris versicolor. Available online at https://commons.wikimedia.org/wiki/File:Iris_versicolor_FWS.jpg. Accessed 5 January 2024.
5.  Mohlenbrock RH at USDA-NRCS PLANTS Database/USDA NRCS (2024) Iris virginica L. (Virginia iris). Available online at https://commons.wikimedia.org/wiki/File:Iris_virginica_-_NRCS.jpg. Accessed 5 January 2024
6.  UCI Machine Learning (2017) Iris Species. Via Kaggle. Available online at https://www.kaggle.com/datasets/uciml/iris. Accessed 2 March 2023
7.  Cairo A (2016) Download the Datasaurus: Never trust summary statistics alone; always visualize your data. CAIRO: Alberto Cairo’s www.thefunctionalart.com a weblog about information design and visualization. Available online at http://www.thefunctionalart.com/2016/08/download-datasaurus-never-trust-summary.html. Accessed 8 April 2023.
8.  Matejka J, Fitzmaurice G (2017) Same stats, different graphs: Generating datasets with varied appearance and identical statistics through simulated annealing. In: Proceedings of the ACM SIGCHI Conference on Human Factors in Computing Systems, Denver, CO, USA. Association for Computing Machinery, 2017 May, 1290–4
9.  R Core Team (2021) R: A language and environment for statistical computing. Available at https://www.R-project.org/. Accessed 21 November 2023. R Foundation for Statistical Computing. Vienna, Austria, 2021
10. Davies R, Locke S, D’Agostino McGowan L (2022) datasauRus: Datasets from the Datasaurus Dozen. Available online at https://github.com/jumpingrivers/datasauRus, Accessed 13 November 2023

# 第 9 章
## 三元数据

在本章中，我们介绍三元数据可视化的不同方法。在这种情况下，观测值由三元组值 (x, y, z) 表示，其中第三个变量 z 通常是数值型且连续的，而 x 和 y 可以是数值型（离散或连续）或分类型。

表示三元数据的一种可能方式是直接在散点图上添加一个 z 轴，这将得到一个三维图表。这个解决方案的问题在于，我们需要将三维图投影到平面上以获得平面图。这本身并不是一个主要问题，*除非*考虑到 (a) 任何 3D→2D 投影不可避免地会扭曲 x、y 和 z 的相对强度，使得难以弄清楚点在三维空间中的分布情况；(b) 投影不是唯一的。这就是为什么在实际数据可视化中不推荐使用三维散点图的原因之一（另见 [1, 第 26 章] 关于此的有趣讨论）。相反，常见的解决方案是在 xy 平面上绘制数据，并将 z 的编码委托给标记大小和/或颜色。在此背景下，x 和 y 变量的类型实际上决定了应使用哪种表示方法。我们可以识别两种场景：

-   a. x 和 y 是连续变量
-   b. x 和 y 是数值离散或分类变量

在第一种情况下，数据不规则地散布在平面上（图 9.1，左）；在第二种情况下，它们位于两条或多条网格线的交点处，形成一个二维的规则间隔阵列，即一个二维*格点*（图 9.1，右）。在本章的其余部分，我们为这两种情况提供解决方案：对于 (a) 使用*散点气泡图*，对于 (b) 使用*热力图*和*格点气泡图*。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_134_0.png)

图 9.1：左：数据点不规则地散布在平面上。右：数据点形成一个规则间隔的阵列（二维格点）

### 9.1 散点气泡图

散点气泡图是标准散点图（第 8 章）的一种变体，其中每个标记的大小（面积）与第三个变量 (z) 的值成正比。因此，在这种类型的图表中，我们有三个度量，分别由每个点的坐标和标记面积编码。就像在散点图中一样，可以有一个或多个维度，通常由标记颜色和/或形状表示，以指示类别归属。

#### 9.1.1 简单散点气泡图

图 9.2 中的散点气泡图再次基于鸢尾花数据集（数据列表 8.1）。如图所示，x 轴和 y 轴分别报告花萼长度和花瓣长度，而标记大小编码花瓣宽度（z 变量），颜色表示物种。

### 鸢尾花花萼长度、花瓣长度和花瓣宽度

来源：鸢尾花数据集。UCI 机器学习库（通过 Kaggle）

![](img/fb3f980dd876ecdd28627fd7231b7ac1_135_0.png)

图 9.2：散点气泡图（脚本 9.1）。度量：花萼长度（x 轴）、花瓣长度（y 轴）和花瓣宽度（标记面积）。维度：鸢尾花物种（标记颜色）

使用 Seaborn 的 `scatterplot()` 生成此图表相对容易；我们只需要进行一些小的调整，就能使图例如图所示。解决方案在脚本 9.1 中说明。

## 脚本 9.1：散点气泡图（图 9.2）

```python
"""scatter_bubble_plot.py"""
import matplotlib.pyplot as plt
from matplotlib.lines import Line2D
import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(7.5,6))

df = pd.read_csv('data/iris.csv', comment='#')

sns.scatterplot(data=df, x='SepalLengthCm', y='PetalLengthCm',
                size='PetalWidthCm', hue='Species', sizes=(50,800),
                alpha=0.4, ax=ax)

handles, labels = ax.get_legend_handles_labels()

blank_handle, blank_label = Line2D([0], [0], linewidth=0), ''
for i in range(3):
    handles.insert(4,blank_handle); labels.insert(4,blank_label)

labels = [s.replace('PetalWidthCm', 'Petal width [cm]') for s in labels]

legend_bubble_props = {'markerfacecolor': 'lightgrey', 'alpha': 1.0,
                       'markeredgecolor': 'dimgrey'}
for h in handles[-6:]:
    h.set(**legend_bubble_props)

ax.legend(handles=handles, labels=labels, ncols=2, borderpad=1.2)

ax.set_xlabel('Sepal length [cm]'); ax.set_ylabel('Petal length [cm]')
ax.spines[['right', 'top']].set_visible(False)
ax.grid(which='major')

title = 'Iris sepal length, petal length and petal width'
subtitle = ('Source: The Iris Dataset. UCI Machine Learning Repository '
            '(via Kaggle)')
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=35)

fig.savefig('charts/scatter-bubble-plot.png', bbox_inches='tight',
            dpi=600)
```

作为初步说明，让我们观察到生成图表只需一行代码（第 2 点）；脚本的其余部分主要是关于调整图例和调整图表的整体外观。

## 脚本 9.1 详解

1.  读取数据。
2.  生成散点气泡图。参数说明：
    - `data=df` → 输入数据。
    - `x='SepalLengthCm', y='PetalLengthCm'` → x 和 y 变量。
    - `size='PetalWidthCm'` → z 变量（标记面积）。
    - `hue='Species'` → 使用颜色表示物种。
    - `sizes=(50, 800)` → 将大小变量从原始单位映射到标记面积的尺寸范围（单位：pt²）。
    - `alpha=0.4` → 透明度值。

请注意，默认情况下，步骤 1-2 会创建一个单列图例，顶部包含三个颜色条目（三个物种），随后是六个显示气泡面积与大小数据关系的气泡。遗憾的是，这种布局看起来并不特别美观（读者可以尝试移除步骤 3-7 后运行脚本自行验证）。

更好的选择是创建一个双列图例，左列显示颜色，右列显示大小气泡。这正是步骤 3-7 的目的。

3.  获取图例条目的句柄和标签。请注意，句柄和标签变量各包含 11 个项目。从每个列表的第一个开始，它们分别对应：颜色条目的标题（'Species'）、三种颜色、气泡条目的标题（'PetalWidthCm'）以及六个气泡。
4.  在颜色条目之后追加三个空白条目（句柄和标签），即从位置 4 开始。图例现在将有 14 个条目：七个用于颜色（标题、三个类别和三个空白条目），七个用于大小（标题和六个气泡）。我们现在可以将图例分成两个具有相同项目数的列（参见步骤 7）。
5.  在图例中将 'PetalWidthCm' 更改为 '花瓣宽度 [cm]'。
6.  调整图例中气泡的填充颜色、透明度和边框颜色（否则默认颜色会使它们看起来相当不吸引人）。请注意，总共有六个气泡，因此使用了 `handles[-6:]` 切片。
7.  放置图例；使用 `ncols=2` 将列数设置为两列。
8.  调整图表的整体外观（坐标轴标签、边框和网格）。

#### 9.1.2 带注释的散点气泡图

散点气泡图也可以在每个数据点旁边或上方添加文本注释，以表示类别，如图 9.3 所示。该图表报告了选定的一组 G20 国家的教育支出（高等教育）占国民生产总值的比例（x 轴）与成人教育水平占成年人口的百分比（y 轴）（详见数据列表 3.3）。标记面积表示年度总支出，单位为千美元/年（z），每个数据点都标有相应国家的缩写。因此，该图表包含三个度量（教育支出占 GDP 的比例、成人教育水平和总教育支出）和一个维度（国家）。

### 教育支出与成人教育水平（高等教育）

选定的 G20 国家，2020 年或最新可用数据。来源：OECD 数据。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_138_0.png)

图 9.3：带注释的散点气泡图（脚本 9.2）。度量：教育支出占 GDP 的比例（x 轴）、教育水平（y 轴）和总教育支出（标记面积）。维度：国家（标记标签）

脚本 9.2 中展示的实现，第一部分追溯了脚本 9.1 的实现（步骤 1-3 本质上相同，因此我们不再进一步评论）。创建散点图后，我们使用 `Axes.annotate()` 为气泡添加注释。脚本的其余部分是关于调整图例和图表的整体外观。

## 脚本 9.2：带注释的散点气泡图

```python
"""scatter_bubble_plot_with_annotations.py"""
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
import numpy as np
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/education-spending-and-level-g20.csv', comment='#')
x, y, z, txt = df['Rel_spending'], df['Tertiary_educated'],\
                df['Abs_spending'], df['Country_code']

sns.scatterplot(data=df, x=x, y=y, size=z, sizes=(100,1000), alpha=0.4,
                ax=ax)

handles, labels = ax.get_legend_handles_labels()

for x_, y_, txt in zip(x, y, df['Country_code']):
    ax.annotate(txt, (x_, y_), ha='center', va='center')

labels = [f'{float(l)/1000:3.1f}' for l in labels]

for h in handles[-6:]:
    h.set_color('lightgrey'); h.set_edgecolor('grey')

leg = ax.legend(handles=handles, labels=labels, borderpad=1.5,
                labelspacing=1.0, ncols=2, handletextpad=1.0)

leg.set_title('Total spending, tertiary\n[k$ student/year]',
              prop={'weight':'bold'})
leg.get_title().set_multialignment('center')

ax.set_xlim(xmin=0.85*min(x), xmax=1.15*max(x))
ax.set_ylim(ymin=0.80*min(y), ymax=1.05*max(y))

ax.grid(which='major', axis='both')
ax.set_xlabel('Education spending, tertiary [% of GDP]')
ax.set_ylabel('Adult education level, tertiary [% of pop.]')
ax.spines[['right', 'top']].set_visible(False)

title = 'Education spending vs. adult education level (tertiary)'
subtitle = ('Selected G20 countries, 2020 or latest available data. '
            'Source: OECD Data.')
set_title_and_subtitle(fig=fig, title=title, alignment='left',
                       subtitle = subtitle, h_offset = 20)

fig.savefig('charts/scatter-bubble-plot-with-annotations.png',
            bbox_inches='tight', dpi=600)
```

## 脚本 9.2 详解

关于步骤 1-3，请参阅脚本 9.1 的注释。

4.  通过 `Axes.annotate()` 为每个数据点添加注释。参数说明：
    - `txt` → 注释的文本
    - `(x_, y_)` → 数据坐标系中锚点的坐标
    - `ha='center', va='center'` → 文本相对于锚点的水平和垂直对齐方式
5.  将总支出从美元转换为千美元，以缩短将出现在图例中的标签。
6.  按照脚本 9.1 的方法调整图例中气泡的颜色。
7.  放置图例并调整外观。参数说明：
    - `labelspacing=1.0` → 图例条目之间的垂直间距（以字体大小为单位）
    - `handletextpad=1.0` → 每个气泡与其相应标签之间的水平距离（以字体大小为单位）
    - `borderpad=1.5` → 图例边框内白色空间的宽度（以字体大小为单位）
8.  为图例添加多行标题。第一条指令创建多行标题（注意 f-string 中的 '\n' 转义字符）；第二条指令将文本水平居中。
9.  拉伸坐标轴以防止外围气泡被裁剪。
10. 调整图表的整体外观。

### 9.2 格子气泡图

格子气泡图（也称为矩阵气泡图或图表）等同于散点气泡图，只是 x 和 y 都是分类/离散变量，因此形成规则的格子。图 9.4 中报告的示例显示了 2010–2018 年期间伦敦按月份（x）和年份（y）划分的平均日降雨量（数据列表 9.1）。降雨量值（z）通过气泡面积和色调进行编码（冗余编码）。在此图表中，我们有一个度量（平均日降雨量）和两个维度（月份和年份）。该图可用于突出显示模式，例如一年中降雨量丰富或稀少的时期，以及潮湿和干燥的时段。

### 伦敦日平均降雨量（2010-2018）

数值单位为毫米。来源：英国环境署。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_141_0.png)

图 9.4：格子气泡图（脚本 9.3）。度量：平均日降雨量（标记面积和颜色）。维度：月份（y 轴刻度标签）和年份（x 轴刻度标签）

脚本 9.3 中展示的实现的核心再次依赖于 Seaborn 的 `scatterplot()`，并添加了一些额外代码来添加颜色条（步骤 4–5）。

数据列表 9.1：英国伦敦每日区域降雨量（2007–2018）。字段说明：avg_rf = 覆盖伦敦的五个区域单元（北伦敦、南伦敦、北唐斯南伦敦、下李和罗丁）的平均降雨量（单位：毫米）。（来源：英国环境署，由大伦敦管理局维护 [2]。包含根据开放政府许可证 v3.0 许可的公共部门信息）

```
Year,Month,avg_rf
2007,Jan,1.959
2008,Jan,2.554
...
2009,Feb,2.320
...
2015,Mar,0.671
2016,Mar,2.273
...
```

## 脚本 9.3：网格气泡图（图 9.4）

```python
"""lattice_bubble_plot.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/london-daily-areal-rainfall.csv', comment='#')
df = df[df['Year'].isin(years := range(2010, 2019))]

cpalette = 'Blues'

sns.scatterplot(data=df, x='Year', y='Month', size='avg_rf', hue='avg_rf',
                sizes=(50,500), legend=False, ax=ax, palette=cpalette,
                linewidth=0.5, edgecolor='dimgrey')

norm = plt.Normalize(df['avg_rf'].min(), df['avg_rf'].max())
sm = plt.cm.ScalarMappable(cmap=cpalette, norm=norm)

cbar = fig.colorbar(sm, ax=ax, format='%2.1f')
cbar.outline.set_visible(False)

xticks = np.sort(df['Year'].unique())
xticklabels = [f'{val}' for val in xticks]
ax.set_xticks(ticks=xticks, labels=xticklabels, rotation=90)

ax.set_xlabel(None); ax.set_ylabel(None)
ax.set_axisbelow(True)

ax.spines[['right', 'top']].set_visible(False)
ax.grid(which='major')

title = f'London daily average rainfall ({min(years)}-{max(years)})'
subtitle = 'Values are in mm. Source: UK Environment Agency.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=30)

fig.savefig('charts/lattice-bubble-plot.png', bbox_inches='tight',
            dpi=600)
```

## 脚本 9.3 详解

1.  读取数据并按年份范围进行筛选。
2.  选择蓝色系的顺序调色板（因为主题是降雨）。
3.  通过 Seaborn 的 `scatterplot()` 生成图表。参数说明（未在此处注释的参数请参见脚本 9.2–9.3）：
    - `legend=False` → 我们不希望在此图中显示图例。
    - `palette=cpalette` → 用于编码降雨数据的调色板。
    - `linewidth=0.5, edgecolor='dimgrey'` → 标记边缘的宽度和颜色。
4.  设置从数据值到颜色的转换管道（为添加颜色条做准备；见第 5 点）。我们需要定义两个操作符：
    - `norm` → 将数据归一化到 [0.0, 1.0] 区间。
    - `sm` → 将归一化后的数据从 [0.0, 1.0] 映射到 RGB 颜色空间。
5.  通过 `Figure.colorbar()` 添加颜色条，并移除颜色条的边框。
6.  定义 x 轴刻度的位置和标签；将 x 轴刻度标签旋转 90°。
7.  移除 x 轴和 y 轴的标签；将网格线置于背景层。

### 9.3 热力图

热力图是另一种在二维网格上表示三变量数据的方案。可以将其视为使用颜色来编码 z 值的表格，并可选择在每个单元格上显示数值。热力图是快速识别数据中模式的宝贵工具，包括水平或垂直方向上的梯度，以及聚类、异常值和热点。

我们基于 2013 年至 2022 年间在英国选定历史站点记录的温度数据（数据列表 9.2 和 9.3），展示了两个热力图示例（图 9.5 和 9.6）。x 和 y 变量分别是记录温度的年份（数值离散型）和站点（分类型），而 z 是温度值（日平均最高温或最低温）。两个热力图都包含一个度量（月平均日最高温或最低温）和两个维度（年份和气象站）。后者按纬度从上到下排列，最北端的站点位于每个图的顶部。

数据列表 9.2：英国历史站点的温度数据（2013–2022）。字段说明：mm = 月份，tmin (tmax) = 日最低（最高）温度，af = 霜冻日数。（来源：英国气象局 [3]。包含根据 [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) 许可的公共部门信息）

```
Year,mm,tmax,tmin,af,Station name
2013,1,6.8,3.1,10,Aberporth
2013,2,6.7,2.0,4,Aberporth
...
2020,6,15.8,9.3,0,Ballypatrick Forest
...
2017,1,9.2,5.3,0,Camborne
2017,2,10.1,5.8,2,Camborne
...
```

数据列表 9.3：英国历史站点的位置（经纬度）。（来源：英国气象局 [3]。包含根据 [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) 许可的公共部门信息）

```
Station name,Longitude,Latitude
Aberporth,-4.57,52.139
...
Ballypatrick Forest,-6.153,55.181
...
Camborne,-5.327,50.218
...
```

#### 9.3.1 带颜色条的热力图

图 9.5 中的热力图显示了 2013 年至 2022 年间英国选定气象站的日平均最高温（数据列表 9.3）。

## 英国选定历史站点的温度数据（2013-2022）

七月日平均最低温 [°C]。来源：英国气象局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_145_0.png)

图 9.5：带颜色条的热力图（脚本 9.4）。度量：七月日平均最高温（颜色）。维度：气象站（y 轴刻度标签）和年份（x 轴刻度标签）

我们可以看到，该图表有助于识别数据中的某些模式。例如，我们观察到从上到下存在一个递增的梯度，这与站点按纬度排列、最北端站点在顶部的布局一致。同样引人注意的是，Lerwick 站点的记录始终低于其他站点，因此可被视为异常值。最后，我们注意到 2015–2017 年和 2020 年记录的温度略低于该系列其他年份。

使用 Seaborn 的 `heatmap()` 生成热力图非常容易。如脚本 9.4 所述，该方法接受一个矩形数据数组作为输入来填充图表。

## 脚本 9.4：带颜色条的热力图（图 9.5）

```python
"""heat_map.py"""
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(6,6))

df_temp_data = pd.read_csv(
    'data/uk-metoff-temperature-data-2013-2022.csv', comment='#')
df_station_data = pd.read_csv(
    'data/uk-metoff-station-data.csv', comment='#')

df_station_data.sort_values(by='Latitude', ascending=False, inplace=True)
sel_stations = df_station_data['Station name'][0::3]
df = df_temp_data.loc[df_temp_data['Station name'].isin(sel_stations)]

month = ('July', 7); df = df[df['mm'] == month[1]]

df = df.pivot(index='Station name', columns='Year', values='tmax')

df = df.reindex(labels=sel_stations)

sns.heatmap(data=df, ax=ax, linewidths=1.5, linecolor='lightgray',
            cmap='Reds')

ax.set_xticklabels(ax.get_xticklabels(), rotation=90)
ax.set_yticklabels(ax.get_yticklabels(), rotation=0)

ax.set_xlabel(None), ax.set_ylabel(None)

start_yr, end_yr = min(df_temp_data['Year']), max(df_temp_data['Year'])
title = (f'UK temperature data at selected historic stations '
         f'({start_yr}-{end_yr})')
subtitle = (f'Mean daily low in {month[0]} [\u00B0C].'
            f' Source: UK Met Office.')
set_title_and_subtitle(title=title, subtitle=subtitle, fig=fig,
                       alignment='left', h_offset=-24)

fig.savefig('charts/heat-map.png', bbox_inches='tight', dpi=600)
```

## 脚本 9.4 详解

1.  读取温度和站点数据。
2.  按纬度降序排列站点（最北端的站点将出现在热力图顶部）。对站点进行降采样（每三个选一个）。
3.  按月份（七月）筛选。
4.  选择日最高温（`values='tmax'`）并将数据框重塑为二维 ndarray，其中行对应站点，列对应年份。
5.  重新排列行顺序，使其与第 2 点中的排序保持一致。
6.  生成热力图。参数说明：
    - `data=df` → 输入数据。
    - `ax=ax` → 目标坐标轴。
    - `linewidths=1.5, linecolor='lightgray'` → 分隔每个单元格的线条宽度和颜色（单位：pt）。
    - `cmap='Reds'` → 定义从数据值到颜色空间映射的调色板。由于我们考虑的是日最高温，因此采用红色系的顺序调色板。
7.  将 x 轴刻度标签垂直对齐，y 轴刻度标签水平对齐。
8.  隐藏 x 轴和 y 轴的标签。

#### 9.3.2 带颜色条和注释的热力图

热力图也可以在每个单元格中显示数据值，如图 9.6 所示。在这种情况下，图表显示了与图 9.5 相同的英国气象站一月份的日平均最低温。请注意，我们使用了绿色-蓝色系的顺序调色板，以强调我们报告的是日最低温。同样，该图表有助于识别数据中的某些模式，例如 Eskdalemuir 站点记录的值始终低于其他站点，以及 2020 年（2021 年）的数据普遍高于（低于）该系列其他年份的记录。

## 英国选定历史站点的温度数据（2013-2022年）

一月日均最低温度 [°C]。数据来源：英国气象局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_148_0.png)

代码片段 9.1 展示了如何通过对脚本 9.4 进行微小修改，轻松地为图表添加注释。该片段保持了脚本 9.4 中使用的相同项目符号顺序，并仅报告了发生显著变化的代码部分。

代码片段 9.1：带颜色条和注释的热力图（修改自脚本 9.4）

```
month = ('January', 1); df = df[df['mm'] == month[1]]
df = df.pivot(index='Station name', columns='Year', values='tmin')
df = df.reindex(labels=sel_stations)
```

代码片段 9.1 解释

3.  按月份（一月）筛选。
4.  选择最低温度（values='tmin'）并重塑数据框。
5.  按照脚本 9.4 中第 5 点的步骤继续操作。
6.  生成热力图。参数（未在此讨论的参数请参见脚本 9.4 的注释）：
    -   cmap='GnBu_r' → 选择绿蓝色调的顺序调色板。
    -   annot=True → 开启注释（在每个单元格中显示数据值）。
    -   fmt='3.1f' → 设置注释格式。

## 参考文献

1.  Wilke CO (2019) 数据可视化基础。制作信息丰富且引人注目的图表入门，第 1 版。O'Reilly Media，Sebastopol
2.  英国环境署 (2023) 日均区域降雨量计算。由大伦敦政府维护。在线获取地址：https://data.london.gov.uk/dataset/daily-areal-rainfall。访问日期：2023年5月19日
3.  气象局 (2023) 历史站点数据。在线获取地址：https://www.metoffice.gov.uk/research/climate/maps-and-data/historic-station-data。访问日期：2023年4月16日

# 第10章
地理空间数据

![](img/fb3f980dd876ecdd28627fd7231b7ac1_150_0.png)

本章探讨地理空间数据的可视化。我们用这个术语来指代任何携带地球表面位置信息的数据。为了方便不熟悉地理空间数据表示和存储（或如何使用 Python 管理它们）的读者，我们在附录 D 中提供了一些介绍性说明。我们在此仅回顾一下，地球表面上一个点的位置由三个坐标决定：其*纬度*、*经度*和*海拔*，其中只有前两个坐标与本章相关。因此，地理空间数据在概念上等同于三变量数据（第9章），只是它们携带了特定于地球表面位置的信息——通常是国家、地区、省界和其他边界——但在某些情况下也包括城市、河流和其他此类地标。我们介绍并讨论了四种表示地理空间数据的工具：*分级统计图*、*六边形网格图*、*比例符号图*和*变形地图*。

### 10.1 分级统计图

分级统计图（源自希腊语 χώρα ‘空间’ 和 πλῆθος ‘众多’）使用颜色（偶尔使用阴影）来表示一个数值（连续或离散）或分类变量在给定地理（空间）聚合级别（例如，国家、地区、省、市等）上的值。在这类图表中，我们有一个度量——要显示的变量——和一个维度——与变量显示聚合级别相对应的地理单元。

图 10.1 中展示的例子显示了 2021 年英国的人均 GDP（数据列表 10.1）。数据按英国国家统计局 [1] 定义的国际领土二级（ITL2，见数据列表 10.2）进行聚合。为了更好的可视化效果，我们将人均 GDP 量化为七个离散区间，如图表图例所示。这种设计选择使我们能够处理数据中的偏度和异常值的存在；例如，请注意，

数据列表 10.1：英国人均 GDP（2021年）。数据按 ITL2 领土级别聚合。字段说明：ITL2_code = 国际领土二级代码（定义见 [1]），per_capita_gdp = 人均 GDP，单位为英镑/年。（来源：英国国家统计局 [2]。包含根据开放政府许可证 v3.0 许可的公共部门信息）

```
ITL2_code,region_name,per_capita_gdp,year
TLC1,Tees Valley and Durham,22812,2021
TLC2,"Northumberland, and Tyne and Wear",26036,2021
TLD1,Cumbria,27385,2021
TLD3,Greater Manchester,30576,2021
TLD4,Lancashire,26065,2021
...
TLI3,Inner London - West,220269,2021
...
TLH1,East Anglia,29964,2021
TLH2,Bedfordshire and Hertfordshire,34008,2021
TLH3,Essex,27455,2021
...
```

数据列表 10.2：英国国际领土二级。字段说明：ITL2_code = 国际领土二级代码（定义见 [1]），geometry = 几何数据（如何解释这些数据请参见附录 D）。（来源：英国国家统计局，开放地理门户 [3]。包含根据开放政府许可证 v3.0 许可的公共部门信息）

```
ITL2_code, geometry
TLC1,POLYGON ((417008.003 558240.105, 417736.396 55...
TLC2,MULTIPOLYGON (((414032.896 641623.696, 412526....
TLD1,MULTIPOLYGON (((331637.105 565873.935, 331701....
...
TLM6,MULTIPOLYGON (((461245.500 1220194.000, 461189...
TLM7,POLYGON ((345866.000 788757.500, 348358.500 78...
...
```

TL13 地区（伦敦内城—西部）的人均 GDP 显著高于其他地区（数据列表 10.1）。

脚本 10.1 描述了一个基于 GeoPandas [4] 的简单解决方案。该脚本理想情况下可分为三个部分。第 1-6 点处理数据整理：我们读取 GDP 数据和空间数据，并将两者合并。接下来我们生成地图（第 7 点），最后在第 8-12 点处理图例。后者可能是脚本中最费力的部分（尽管并不复杂），而一旦数据安排妥当，生成地图实际上只需一行代码。

## 2021年英国人均 GDP

按 ITL2 区域划分。数据来源：国家统计局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_152_0.png)

图 10.1：分级统计图（脚本 10.1）。度量：人均 GDP（颜色）。维度：ITL2 区域（地理边界）

脚本 10.1：分级统计图（图 10.1）

```python
"""choropleth_map.py"""
import geopandas as gpd
import matplotlib.pyplot as plt
from matplotlib.patches import Patch
from matplotlib import colormaps
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

gdp_levels = [20000, 25000, 30000, 35000, 40000, 50000, 60000]
cpalette = colormaps['YlOrBr'].resampled(len(gdp_levels))
gdp = pd.read_csv(f'data/uk-per-capita-gdp-by-itl2-area-2021.csv', comment='#')
gdp['level'] = np.digitize(x=gdp['per_capita_gdp'], bins=gdp_levels)
boundaries = gpd.read_file(f'data/uk_itl2_geodata/ITL2_JAN_2021_UK_BUC_V2.shp')
boundaries.rename(columns={'ITL221CD':'ITL2_code'}, inplace=True)
boundaries = boundaries.to_crs("ESRI:53004")
merged_df = pd.merge(left=boundaries, right=gdp, on='ITL2_code')
```

```python
merged_df.plot(ax=ax, column='level', edgecolor='black', linewidth=0.3,
               cmap=cpalette)
labels, patches = list(), list()
for i in range(len(gdp_levels)-1):
    labels.append(f'{gdp_levels[i]}\u2014{gdp_levels[i+1]:d}')
    patches.append(Patch(edgecolor='lightgrey', facecolor=cpalette(i),
                         linewidth=0.3))
labels.append(f'> {gdp_levels[i+1]}')
patches.append(Patch(edgecolor='lightgrey', facecolor=cpalette(i+1),
                     linewidth=0.3))
ax.legend(handles=patches, labels=labels, loc = 'upper right',
          bbox_to_anchor=(1.4, 0.8), title='GBP/yr', frameon=False,
          fontsize=8)
ax.axis('off')
title = 'Per capita GDP in the United Kingdom, 2021'
subtitle = f'By ITL2 areas. Source: Office for National Statistics.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=90)
fig.savefig('charts/choroplet-map.png', bbox_inches='tight', dpi=600)
```

### 脚本 10.1 解释

1.  定义用于离散化 GDP 值的箱体边缘：20k–25k, 25k–30k,..., > 60k。数值单位为英镑/年。
2.  选择一个顺序调色板，其颜色数量与 GDP 量化成的级别数相同。
3.  读取 GDP 值（按 ITL2 区域），并使用 Numpy 的 digitize 函数对其进行离散化。
4.  读取英国 ITL2 区域的几何数据。
5.  设置地图投影类型（墨卡托投影；更多细节另见附录 D）。
6.  合并 GDP 和几何数据。
7.  生成分级统计图。参数：
    -   ax=ax → 目标坐标轴。
    -   column='level' → 要绘制的数据框列。其他参数的含义请参见脚本 D.1。
    -   edgecolor='black', linewidth=0.3 → 区域边界的宽度和颜色。
    -   cmap=cpalette → 用于编码 GDP 数据的调色板。

## 10.2 六边形网格地图

六边形网格（或六边形分箱）地图与分级统计图（第10.1节）类似，不同之处在于它们不使用地理单元（如国家、地区、省份）的真实边界，而是使用等面积的六边形。与分级统计图相似，它有一个度量——要显示的变量，以及一个维度——由一个六边形代表的地理单元。六边形网格地图相对于分级统计图的一个潜在优势是，不存在因某些区域面积大于其他区域而导致的数据感知偏差风险；其缺点是丢失了详细的几何形状。图10.2中的示例显示了2019年英国大选的投票率（数据列表10.3）。数据在威斯敏斯特议会选区级别进行汇总（数据列表10.4）；因此，地图中的每个六边形代表一个选区。

数据列表10.3：2019年英国大选：按选区划分的投票率。字段说明：constituency_id = 选区代码，constituency_name = 选区名称，turnout = 投票率（范围0–1），election = 选举年份。（来源：[5]。包含根据开放议会许可证v3.0授权的议会信息）

```
constituency_id,constituency_name,turnout,election
E14000530,Aldershot,0.660,2019
...
E14000533,Amber Valley,0.651,2019
E14000534,Arundel & South Downs,0.751,2019
...
E14000703,Finchley & Golders Green,0.071,2019
...
```

数据列表10.4：英国议会选区六边形数据。字段说明：CODE = 选区代码，NAME = 选区名称，geometry = 六边形数据（关于如何解释数据，请参见附录D）。（来源：[6]，根据署名4.0国际许可协议（CC BY 4.0）提供。原始单位（米）已由作者转换为纬度/经度度数）

```
CODE,NAME,geometry
E14000530,Aldershot Boro Const,POLYGON ((-2.89908 51.41503,...
...
E14000533,Amber Valley Co Const,POLYGON ((-1.53994 54.02892,...
E14000534,Arundel and South Downs Co Const,POLYGON ((-1.26811 51.01439,...
...
E14000703,Finchley and Golders Green Boro Const,POLYGON ((-1.26811 52.20588,...
...
```

# 2019年英国大选：投票率

按选区划分。来源：下议院图书馆

![](img/fb3f980dd876ecdd28627fd7231b7ac1_155_0.png)

图10.2：六边形网格地图（脚本10.2）。度量：选举投票率（颜色）。维度：议会选区（六边形：一个六边形 = 一个议会选区）

从实际操作的角度来看，生成六边形网格地图的流程与用于分级统计图的流程非常相似。在这两种情况下，我们都有两个数据源：区域边界（本例中为六边形）和相应的区域数据（选举投票率，将映射到颜色）。

脚本10.2的第一部分（第1-5点）等同于脚本10.1：我们读取变量数据（本例中为选举投票率）和几何数据（六边形），合并两者，并生成绘图。剩余部分设置颜色条，但请注意，这里我们使用的是连续的、顺序的调色板，而不是为分级统计图采用的离散调色板。这种选择在这种情况下是合适的，因为投票率数据具有相当均匀的分布。

# 脚本10.2：六边形网格地图（图10.2）

```python
"""hexgrid_map.py"""
import geopandas as gpd
import matplotlib as mpl
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

cpalette = 'YlGn'

turnout = pd.read_csv(f'data/uk-election-turnout-2019.csv', comment='#')
turnout['turnout'] = 100*turnout['turnout']

boundaries = gpd.read_file((f'data/uk-parliamentary-constituencies-hexagon-cartogram/GB_Hex_Cartogram_Const.shp'))
boundaries = boundaries.to_crs("ESRI:53004")

merged_df = pd.merge(left=boundaries, right=turnout,
                     left_on='CODE', right_on='constituency_id')

merged_df.plot(ax=ax, edgecolor='black', linewidth=0.3,
               column='turnout', cmap=cpalette)

lbound, ubound = turnout['turnout'].agg(['min', 'max'])

norm = mpl.colors.Normalize(vmin=lbound, vmax=ubound)
sm = plt.cm.ScalarMappable(cmap=cpalette, norm=norm)

ticks=np.linspace(start=45, stop=80, num=8)
ticklabels = [f'{tick:.0f}%' for tick in ticks]

cbar = fig.colorbar(mappable=sm, ticks=ticks, ax=ax, shrink=0.7)
cbar.set_ticklabels(ticklabels = ticklabels)

ax.axis('off')

title = 'UK general election 2019: Turnout'
subtitle = f'By constituency. Source: House of Commons Library'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=100)
fig.savefig('charts/hexgrid-map.png', bbox_inches='tight', dpi=600)
```

脚本10.2解释

1.  选择一个绿色-黄色色调的顺序调色板。
2.  读取英国各选区的投票率数据，并将其转换为百分比。
3.  读取英国选区的六边形数据，并设置地图投影类型（墨卡托投影；另见附录D了解详情）。
4.  合并投票率和几何数据。
5.  按照脚本10.1中的第7点进行操作，生成六边形网格地图。
6.  获取数据范围（用于第7点）。
7.  定义值到颜色的映射（另见脚本9.3的第4点）。
8.  手动定义颜色条的刻度和刻度标签。
9.  放置颜色条。注意参数：
    -   shrink=0.7 → 按给定的比例因子调整颜色条大小。

## 10.3 比例符号地图

比例符号地图使用大小可变且颜色可选的标记，来表示地图上某些特定位置（或区域）连续或离散数值变量的大小。标记通常是圆形，其面积与要表示的变量大小成比例；颜色（如果存在）用于冗余编码。虽然标记可以放置在地图上的任意位置，但通常以反映某种特定聚合级别（同样是国家、地区、省、市等）的方式分布它们。

从概念上讲，比例符号地图等同于分级统计图（第10.1节），但对所表示变量的编码方式不同：前者使用标记的大小和/或颜色，后者使用区域的颜色。我们也可以将比例符号地图视为叠加在地理地图上的散点气泡图（第9.1节）。

图10.3中展示的示例显示了22个欧盟国家的教育支出（从小学到高中后教育，不包括高等教育）占GDP的比例。请注意，此图表需要三部分信息：

1.  国家的行政边界（数据列表D.1）
2.  标记的位置（数据列表10.6）
3.  每个国家的教育支出（数据列表10.5）

至于标记的位置，选择一种能最小化相邻标记之间重叠的方式是方便的。在我们的示例中，我们将它们大致放置在每个区域的质心周围。坐标可以通过谷歌地图、QGIS或其他免费工具轻松获取。

数据列表10.5：欧盟教育支出。从小学到高中后教育（非高等教育），占GDP的百分比（2020年或最新可用数据）。（来源：OECD数据[7]。根据[OECD条款和条件](https://www.oecd.org/termsandconditions/)提供。数据格式由作者重新整理）

```
country,iso3,education_spending
Austria,AUT,2.927
Belgium,BEL,4.071
...
Denmark,DNK,3.564
Estonia,EST,3.194
Finland,FIN,3.726
...
```

数据列表10.6：欧盟国家的近似质心坐标。字段说明：iso3 ISO 3166 alpha-3国家代码；lat, lon = 纬度和经度（度）。由作者提供

```
country,iso3,lat,lon
Austria,AUT,47.38432655,14.18192698
Belgium,BEL,50.70138482,4.682803635
Bulgaria,BGR,42.78124331,25.28692841
...
Finland,FIN,63.37422303,26.55213447
France,FRA,46.27781228,2.634078021
Germany,DEU,50.50568617,10.1047814
Greece,GRC,39.81059579,22.05694784
...
```

脚本10.3中提出的解决方案依赖于GeoPandas生成行政边界地图，并使用Seaborn绘制标记。脚本的第2-6点读取国家边界、近似质心和支出数据。然后，第7-8点的代码生成地图和比例符号，第9点对图例进行最终调整。

# 脚本10.3：比例符号地图（图10.3）

```python
"""proportional_symbol_map.py"""
import geopandas as gpd
from shapely.geometry import Polygon
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

1 bounds = Polygon(shell=[sw := (-25,30), nw := (-25,72), ne := (60,72),
                        se := (60,30)])

2 iso_country_codes = pd.read_csv(
```

## 脚本 10.3 详解

1.  设置地理视口。
2.  获取欧盟国家的 ISO 3166 alpha-3 代码。
3.  检索欧盟国家的行政边界。
4.  读取欧盟国家的近似质心位置。标记将以此为中心。
5.  加载按国家划分的支出数据。
6.  将质心位置和支出数据合并到一个数据框中，以供后续使用（见第 8 点）。
7.  生成行政边界地图。
8.  在地图上绘制比例符号。需注意的参数：
    -   `sizes=(25, 300)` → 用于将数据值缩放到标记面积的尺寸范围（最小面积，最大面积）。
    -   `alpha=0.7` → 颜色填充的透明度级别。
9.  调整图例的外观。

## 欧盟国家的教育支出

从初等到高等教育。来源：OECD（2020 或最新可用数据）

![](img/fb3f980dd876ecdd28627fd7231b7ac1_160_0.png)

图 10.3：比例符号地图。（脚本 10.3）。度量：教育支出（由标记面积和颜色表示）。维度：国家（由标记位置和地理边界表示）

## 10.4 变形地图

变形地图是一种表示形式，其中国家、州或地区的大小被改变，使其面积与要表示的变量成正比。为清晰起见，此处术语“变形地图”指的是区域进行各向同性缩放（即无变形¹）的图表类型。变形地图有一个度量（要表示的变量）和一个维度（地理区域）。

图 10.4 中的示例显示了美国各州 GDP 的变形地图（数据列表 10.7）。为简洁和紧凑起见，该图表仅限于 48 个相邻（连片）的州（数据列表 10.8）。颜色和阴影区域与真实边界之间的比例关系编码了 GDP（双重编码）。

> ¹ 引入变形的变形地图被称为*变维地图*，此处不作讨论。

数据列表 10.7：美国各州国内生产总值（2022）。数值单位为百万美元。字段说明：name = 州名；gdp = 国内生产总值。（来源：美国经济分析局 [8]，公共领域）

| name | gdp |
|---|---|
| Connecticut | 321845 |
| Maine | 84497 |
| Massachusetts | 688392 |
| New Hampshire | 105414 |
| ... | ... |
| New Jersey | 745422 |
| New York | 2053180 |
| Pennsylvania | 923089 |

数据列表 10.8：美国各州列表。字段说明：name = 州名；contiguous = 该州是否属于 48 个相邻（连片）的州（0=否，1=是）。由作者提供

| name | contiguous |
|---|---|
| Alabama | 1 |
| Alaska | 0 |
| ... | ... |
| Hawaii | 0 |
| Idaho | 1 |
| Illinois | 1 |
| Indiana | 1 |
| ... | ... |

脚本 10.4 中提出的实现基于 Geoplot [9]，这是另一个用于地理空间数据可视化的 Python 包。代码首先读取州边界（第 1 点），然后选择 48 个相邻的州（第 2 点）并加载 GDP 数据（第 3 点）。接下来，它生成变形地图（第 4 点）并添加原始州边界的背景轮廓（第 5 点）。

脚本 10.4：变形地图（图 10.4）

```python
"""cartogram.py"""
import geoplot as gplt
import geoplot.crs as gcrs
import geopandas as gpd

import pandas as pd
import seaborn as sns
from mpl_ornaments.titles import set_title_and_subtitle

gdata = gpd.read_file(f'data/'
                     f'cb_2018_us_state_500k/cb_2018_us_state_500k.shp')

us_states = pd.read_csv(f'data/us-states.csv', comment='#',
                       dtype={'contiguous': 'bool'})
us_states = us_states[us_states['contiguous']]

us_gdp_by_state = pd.read_csv(f'data/us-gdp-by-state-2020.csv',
                             comment='#')
us_gdp_by_state['gdp'] = us_gdp_by_state['gdp']/1000

gdata = pd.merge(left=gdata, right=us_states, left_on='NAME',
                 right_on='name')
gdata = pd.merge(left=gdata, right=us_gdp_by_state, left_on='NAME',
                 right_on='name')

ax = gplt.cartogram(df=gdata, scale='gdp', hue='gdp',
                   projection=gcrs.AlbersEqualArea(), limits=(0.6,0.9),
                   legend=True, legend_var='hue', cmap='summer_r',
                   linewidth=1, edgecolor='dimgrey',
                   legend_kwargs={'shrink':.5, 'location':'top'},
)

gplt.polyplot(gdata, facecolor='lightgray', edgecolor='white', ax=ax)

ax.axis('off')
fig = ax.get_figure()

title = 'GDP by US state (2022)'
subtitle = f'In bn USD. Source: US Bureau of Economic Analysis.'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=80)
fig.savefig('charts/cartogram.png', bbox_inches='tight', dpi=600)
```

## 脚本 10.4 详解

1.  读取美国的行政边界。
2.  加载美国各州列表并保留相邻的州。
3.  检索每个州的 GDP。
4.  将 GDP 和地理空间数据合并到一个数据框中。
5.  生成变形地图。参数：
    -   `df=gdata` → GDP 和地理数据。
    -   `scale='gdp'` → 按 GDP 值缩放州面积。
    -   `hue='gdp'` → 使用颜色编码 GDP 值。
    -   `projection=gcrs.AlbersEqualArea()` → 选择等面积地图投影（另见附录 D）。
    -   `limits=(0.6,0.9)` → 设置面积缩放的范围（GDP 最低和最高的州将分别缩放到其真实面积的 60% 和 90%）。
    -   `legend=True, legend_var='hue'` → 添加颜色条。
    -   `linewidth=1, edgecolor='dimgrey'` → 边界的宽度和颜色。
    -   `cmap='summer_r'` → 选择顺序调色板来编码 GDP。
    -   `legend_kwargs={'shrink':.5, 'location':'top'}` → 调整颜色条的大小和位置。
6.  添加原始州边界的轮廓作为背景。

请注意，在此示例中，我们没有像通常在脚本开头那样调用 `matplotlib.pyplot.subplots` 来创建 Axes 和 Figure；相反，我们让 `geoplot.cartogram` 来完成这项工作（第 5 点）。

## 美国各州 GDP（2022）

单位：十亿美元。来源：美国经济分析局。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_163_0.png)

图 10.4：变形地图（脚本 10.4）。度量：GDP（颜色和每个州阴影区域与真实边界之间的比例关系）。维度：美国州（地理边界）

## 参考文献

1.  Office for National Statistics (ONS) (2021) International, regional and city statistics. Available online at https://www.ons.gov.uk/aboutus/whatwedo/programmesandprojects/europeancitystatistics. Accessed 7 December 2023
2.  Office for National Statistics (ONS) (2023) Regional gross domestic product: all ITL regions. Available online at https://www.ons.gov.uk/economy/grossdomesticproductgdp/datasets/regionalgrossdomesticproductallnutslevelregions. Accessed 15 June 2023
3.  Office for National Statistics (ONS) (2021) International Territorial Level 2 (January 2021) UK BUC V2. Available online through the Open Geography Portal https://geoportal.statistics.gov.uk/maps/international-territorial-level-2-january-2021-uk-buc-v2-1. Accessed on 16 June 2023
4.  Jordahl K, Van den Bossche J, Fleischmann M, Wasserman J, McBride J, Gerard J, Tratner J, Perry M, Badaracco AG, Farmer C, Hjelle GA, Snow AD, Cochran M, Gillies S, Culbertson L, Bartos M, Eubank N, maxalbert, Bilogur A, Rey S, Ren C, Arribas-Bel D, Wasser L, Wolf LJ, Journais M, Wilson J, Greenhall A, Holdgraf C, Filipe, Leblanc F (2023) geopandas/geopandas: v0.13.2. Zenodo. https://doi.org/10.5281/zenodo.8009629. Accessed on 13 June 2023
5.  House of Commons Library (2020). General election results from 1918 to 2019. Available online at https://commonslibrary.parliament.uk/research-briefings/cbp-8647/. Accessed 20 June 2023
6.  Flanagan B, Esri and Esri UK (2023) GB Parliamentary Constituency Hexagon Cartogram (Esri Shapefile). Available online at https://www.arcgis.com/home/item.html?id=15baaa6fecd54aa4b7250780b6534682. Accessed 20 June 2023
7.  The Organisation for Economic Co-operation and Development (OECD) (2023) Education spending indicator. Available online at https://data.oecd.org/eduresource/education-spending.htm. Accessed 30 August 2023
8.  US Bureau of Economic Analysis (2023) GDP by state. Available online at https://www.bea.gov/data/gdp/gdp-state. Accessed 1 September 2023
9.  Bilogur A (2023) Geoplot: geospatial data visualization. Available online at https://residentmario.github.io/geoplot/. Accessed 30 November 2023

# 第二部分
过程表示

## 第十一章
时间线

> 岁月只是瞬间
罗伯托·维基奥尼，《我想念你》

时间线（也称为*线性时间线*）是一种将一段时间可视化表示的方法，其中突出了重要事件。时间线通常用于可视化和理解一系列事件在由起点和终点界定的时间段内发生（或预计发生）的顺序和持续时间。这些事件通常表示为直线（垂直或水平）上的项目符号，每个项目符号都附有一个描述相应事件的文本标签（图11.1和11.2）。选择垂直还是水平时间线主要取决于上下文和可用空间。时间线主要用于显示年表，并应用于包括历史、家谱、项目管理、教育、新闻、传播和心理治疗在内的各个领域。

本章展示如何使用Matplotlib生成水平和垂直时间线。我们示例的源数据将是自1970年以来的英国首相列表（数据列表11.1）。

### 11.1 水平时间线

在本节中，我们将学习如何绘制1970年至2010年间英国首相的水平时间线（图11.1）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_166_0.png)

数据列表11.1：自1970年以来的英国首相。字段说明：Year = 首相就职年份；Party = 政党。（来源：英国政府[1]。包含根据开放政府许可证v3.0许可的公共部门信息）

```
Name,Surname,Year,Party
Rishi,Sunak,2022,Conservative
Elizabeth,Truss,2022,Conservative
Boris,Johnson,2019,Conservative
Theresa,May,2016,Conservative
David,Cameron,2010,Conservative
Gordon,Brown,2007,Labour
Tony,Blair,1997,Labour
John,Major,1990,Conservative
Margaret,Thatcher,1979,Conservative
James,Callaghan,1976,Labour
Harold,Wilson,1974,Labour
Edward,Heath,1970,Conservative
```

在继续之前，让我们首先将时间线（图11.1）分解为其组成部分。我们有：

1.  *基线*，即从第一个事件延伸到最后一个事件的水平部分
2.  *基线延伸段*，即在第一个事件之前和最后一个事件之后延伸的水平线段
3.  标记每个事件的*项目符号*
4.  描述事件的文本标签
5.  将项目符号连接到文本标签的线段（*茎*）

以下是脚本11.1中建议解决方案的工作原理。我们首先生成基线和茎（第6-7点），然后创建延伸段（第9点），接着绘制项目符号（第10点），最后添加文本标签（第11-13点）。

脚本11.1：水平时间线（图11.1）

```
"""horizontal_timeline.py"""
from matplotlib import colormaps
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(figsize=(11, 2.5), constrained_layout=True)

df = pd.read_csv('data/british-pm.csv', comment='#')
df = df[df['Year'].between(left=1970, right=2010)]

cpalette = colormaps['Dark2'].colors
extensions_col, baseline_col, stems_and_bullets_col = cpalette[0:3]
```

```
text_offset = (-0.3, 0.3)
text_va = ('top', 'bottom')
```

```
stem_tips = np.zeros(df.shape[0])
stem_tips[::2] = text_offset[0];
stem_tips[1::2] = text_offset[1]
```

```
markerline, stemline, baseline = ax.stem(df['Year'], stem_tips)
```

```
markerline.remove()
```

```
plt.setp(stemline, color=stems_and_bullets_col, zorder=0)
plt.setp(baseline, color=baseline_col, zorder=0)
```

```
delta = 2
start_yr, end_yr = df['Year'].apply([min, max])
ax.plot((start_yr-delta, start_yr), (0,0), c=extensions_col, zorder=0)
ax.plot((end_yr, end_yr+delta), (0,0), c=extensions_col, zorder=0)
```

```
ax.scatter(x=df['Year'], y=np.zeros(df.shape[0]), s=120,
           color=stems_and_bullets_col)
```

```
for row_index, row in df.iterrows():
```

```
    label = (f'{row["Year"]:d}\n'
             f'{row["Name"]} {row["Surname"]}\n'
             f'({row["Party"]})')
```

```
    ax.text(x=row['Year'], y=text_offset[row_index % 2],
            s=label, ha='center', va=text_va[row_index % 2])
```

```
ax.spines[["left", "top", "right", "bottom"]].set_visible(False)
ax.set_xticks([]); ax.set_yticks([])
```

```
ax.set_ylim(-1.5, 1.5)
```

```
title = (f'British Prime Ministers between {start_yr} and {end_yr}')
set_title_and_subtitle(fig=fig, title=title, subtitle=None,
                       alignment='center')
```

```
fig.savefig('charts/horizontal-timeline.png', bbox_inches='tight',
            dpi=600)
```

### 脚本11.1详解

1.  创建图形。参数：
    -   constrained_layout=True → 防止文本标签重叠。
2.  读取数据并按时间间隔筛选。
3.  从定性调色板中选择时间线组件（项目符号、基线、茎和延伸段）的颜色。
4.  定义文本标签的垂直坐标和锚点。将它们交替放置在基线上方和下方（这就是为什么我们有两个值；参见第13点我们如何使用它们）。
5.  设置茎尖的垂直坐标，同样交替位于基线上方和下方。
6.  使用Matplotlib的`Axes.stem()`绘制基线和茎。参数：
    -   `df['Year']` → 茎底部的水平位置
    -   `stem_heads` → 茎顶部的垂直位置
    注意`Axes.stem()`默认在茎尖放置一个标记。我们在第7点移除它。
7.  移除茎尖的标记。
8.  设置基线和茎的颜色；使用`zorder=0`将基线和茎都置于背景（另见B.3节关于深度排序的内容）。
9.  绘制基线延伸段（变量`delta`决定延伸段的长度）。
10. 以散点图形式绘制项目符号点。参数：
    -   `x=df['Year']`, `y=np.zeros(df.shape[0])` → 项目符号的x和y坐标（y恒为零，因为我们绘制的是水平时间线）
    -   `s=120`, `color=stems_and_bullets_col` → 项目符号的大小和颜色
11. 遍历数据集的条目。
12. 为当前条目生成文本标签。
13. 放置当前条目的文本标签。参数：
    -   `x=row['Year']`, `y=text_offset[row_index % 2]` → 锚点的水平和垂直坐标（注意`[row_index % 2]`用于将标签交替放置在时间线上方和下方；参见第4点）。
    -   `s=label` → 要显示的文本。
    -   `ha='center'` → 水平居中文本。
    -   `va=text_va[row_index % 2]` → 根据标签的放置设置锚点，即当文本在基线上方时为'bottom'，在下方时为'top'。
14. 移除坐标轴边框和刻度。
15. 设置y轴范围。

### 11.2 垂直时间线

垂直时间线实际上是水平时间线旋转90°。如引言所述，选择哪种布局主要取决于上下文、可用空间以及希望呈现的视觉格式。除了方向不同，此处展示的解决方案（图11.2）与图11.1中的水平时间线略有不同，因为标签周围有边框。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_170_0.png)

图11.2：垂直时间线（代码片段11.1）

代码片段11.1中展示的实现在概念上等同于脚本11.1中介绍的实现；因此，我们只评论有显著变化的部分。

代码片段11.1：垂直时间线（修改自脚本11.1；图11.2）。

```
text_offset = (-0.04, 0.04)
text_ha = ('right', 'left')

stem_tips = np.zeros(df.shape[0])
stem_tips[::2] = text_offset[0];
stem_tips[1::2] = text_offset[1]

markerline, stemline, baseline = ax.stem(df['Year'], stem_tips,
                                        orientation='horizontal')
```

```
markerline.remove()

plt.setp(stemline, color=stems_and_bullets_col, zorder=0)
plt.setp(baseline, color=baseline_col, zorder=0)

delta = 4
start_yr, end_yr = df['Year'].apply([min, max])
ax.plot((0,0), (start_yr-delta, start_yr), c=extensions_col, zorder=0)
ax.plot((0,0), (end_yr, end_yr+delta), c=extensions_col, zorder=0)

ax.scatter(x=np.zeros(df.shape[0]), y=df['Year'], s=120,
           color=stems_and_bullets_col)

for row_index, row in df.iterrows():

    label = (f'{row["Year"]:d}\n'
             f'{row["Name"]} {row["Surname"]}\n'
             f'({row["Party"]})')

    ax.text(x=text_offset[row_index % 2], y=row['Year'], s=label,
            ha=text_ha[row_index % 2], va='center',
            bbox={'edgecolor':'black', 'facecolor':'white'})
```

> 代码片段11.1详解

4.  定义文本标签的水平坐标和锚点。将它们交替放置在基线的左侧和右侧。
6.  绘制基线和茎。参数（未在此处注释的参数请参见脚本11.1的第6点）：
    -   orientation='horizontal' → 将茎水平定向。
10. 以散点图形式绘制项目符号点；注意与脚本11.1相比，参数x和y已交换。
13. 放置当前条目的文本标签；注意与脚本11.1相比，参数x和y再次交换。其他参数：
    -   ha=text_ha[row_index % 2] → 根据标签的放置设置锚点，即当文本在基线左侧时为'right'，在右侧时为'left'。
    -   va='center' → 垂直居中文本。

有关此处未讨论的部分，请参阅脚本11.1的注释。

## 参考文献

- 1. 英国政府（2023）英国政府历史。历任首相。在线获取地址为 https://www.gov.uk/government/history/pastprime-ministers。访问日期：2023年11月3日

# 第12章
流程图

流程图是用于展示问题定义、分析或解决步骤的图表，它使用符号来表示活动、数据、流程、设备和其他操作。流程图有多种类型，其中包括*数据流程图*、*系统流程图*和*程序流程图*（正式定义亦可参见[1]）。本章重点介绍程序流程图，这是实践中最常用的流程图，用于展示执行一个过程或算法所需的步骤和决策序列。在下文中——除非另有说明——为简便起见，我们将使用“流程图”一词来指代程序流程图。

程序流程图的主要组成部分是*过程符号*，用于显示特定操作，如过程的开始/结束、决策阶段、数据获取步骤或预定义过程/子程序；*连线符号*，用于连接图表的各个部分并显示操作执行的逻辑顺序；以及其他符号，如*连接符*和*终结符*。表12.1总结了后续章节讨论的示例中使用的流程图符号（完整列表请参见[1]）。

表12.1：图12.1和12.2中使用的流程图符号及其含义（完整列表请参见[1]）。颜色是任意的

| 符号 | 颜色 | 含义 |
| :--- | :--- | :--- |
| 椭圆形 | <span style="background-color: #ffcccc;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&

## 12.1 一个简单的流程图

图12.1中的流程图展示了一个非常基础的例子：解决一个简单家庭问题的步骤。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_174_0.png)

脚本12.1中提出的实现方案基于Schemdraw [2]，这是一个用于绘制电路图和示意图的包。我们的解决方案特别依赖于`schemdraw.flow`模块来绘制图表。从脚本中可以看出，Schemdraw遵循一种明显的面向对象范式。

该脚本以增量方式工作。它首先实例化一个`schemdraw.Drawing`对象（第1点），该对象代表绘制图表元素的画布。然后，它逐个向绘图中添加元素（符号和连接器）（第2-9点）。请注意，`Drawing`对象通过`Drawing.here`属性存储绘图的当前位置和方向（对于熟悉Git的人来说，这有点类似于HEAD [3]）。每次添加新元素时，HEAD都会更新，并设置到新元素的末尾。因此，每次我们向`Drawing`对象添加新元素时，新元素默认将从前一个元素的末尾开始。

## 脚本12.1：一个简单的流程图（图12.1）

```python
"""flowchart_base.py"""
import schemdraw
import schemdraw.flow as flow

1 cpalette = {'oval': '#fbb4ae', 'diamond': '#b3cde3'}

2 fc = schemdraw.Drawing()

3 fc.config(font='Times New Roman', fontsize = (global_fontsize := 18))

4 fc += (start := flow.Start(w=5, h=1.5, label="TV doesn't work",
                            fill=cpalette['oval']))

5 fc += (arrow1 := flow.Arrow().down(length=1))

6 fc += (decision1 = flow.Decision(w=5, h=3, S='Yes', E='No',
                                   fill=cpalette['diamond'],
                                   label='Cable plugged in?'))
fc += (arrow2 := flow.Arrow().down(length=1))

7 fc += (decision2 = flow.Decision(w=5, h=3, W='Yes', S='No',
                                   fill=cpalette['diamond'],
                                   label='Fuse blown?'))
fc += (arrow3 := flow.Arrow().down(length=1))

8 fc += (get_repaired := flow.Start(w=5, h=1.5, fill=cpalette['oval'],
                                   label='Get the TV repaired'))

9 fc += (arrow4 := flow.Arrow().at(decision1.E).right(length=1))

10 fc += (plug_cable := flow.Start(w=5, anchor='W', fill=cpalette['oval'],
                                   label="Plug the cable"))

11 fc += (arrow5 := flow.Arrow().at(decision2.W).left(length=1))
fc += (replace_fuse := flow.Start(w=5, anchor='E', fill=cpalette['oval'],
                                   label="Replace the fuse"))
12 fc.save(fname='charts/flowchart-base.png', dpi=600)
```

## 脚本12.1 解释

1.  为流程图符号定义一个二元颜色调色板。
2.  创建一个`Drawing`对象。
3.  更改符号内文本的默认字体大小和字体族。
4.  通过`flow.Start()`创建起始块并将其添加到绘图中。
    参数：
    -   `w=5, h=1.5` → 起始符号的宽度和高度（以绘图单位计）
    -   `label="TV doesn't work"` → 要在过程符号内显示的标签
    -   `fill=cpalette['oval']` → 填充颜色
5.  通过创建`flow.Arrow`对象来绘制`arrow1`。通过调用`flow.Arrow().down()`方法使箭头指向下方。参数：
    -   `length=1` → 箭头长度（以绘图单位计）

    请注意，`schemdraw.flow`以自上而下的方式布局元素；因此`arrow1`将从起始符号的底部开始。然后`flow.Arrow().down(length=1)`设置箭头的长度（1个绘图单位）和方向（向下）。

6.  生成第一个决策块（`decision1`）作为`flow.Decision`对象。参数（此处未注释的参数请参见第2点）：
    -   `E='Yes'` → 在东（右）决策分支中显示的文本
    -   `S='No'` → 在南（下）决策分支中显示的文本
    -   `fontsize=global_fontsize` → 是/否分支的字体大小

    按照第3步继续创建`arrow2`（此块的“是”分支）。

7.  按照第4步继续创建`decision2`块和`arrow3`（此块的“是”分支）。

8.  按照第2步绘制`get_repaired`终止符块。

9.  创建`arrow4`（`decision1`块的“否”分支）。使用`flow.Arrow()`创建箭头对象，然后以链式方式调用以下方法：
    -   `at(decision1.E)` → 使箭头从`decision1`的东锚点伸出。
    -   `right(length=1)` → 使箭头长度为一个单位。

    观察到绘图的HEAD现在位于`arrow4`的尖端。

10. 将`plug_cable`块放置在`decision1`的右侧。传递`anchor='W'`以指定锚点是块的最左侧点，这样块将从`arrow4`的尖端开始向东突出。

11. 按照第8-9步绘制`decision2`块的“是”分支；根据需要更改箭头方向和锚点。

12. 保存流程图。

### 12.1.1 计算数字阶乘的流程图

我们现在展示一个稍微复杂一点的例子：一个以迭代方式计算数字阶乘的算法流程图（图12.2）。脚本12.2中提出的实现方案同样基于Schemdraw。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_177_0.png)

图12.2：计算数字阶乘的流程图，迭代过程（脚本12.2）

## 脚本12.2：计算数字阶乘的流程图，迭代过程（图12.2）

```python
"""flowchart_factorial.py"""
import schemdraw
import schemdraw.flow as flow
from schemdraw.util import Point
from schemdraw.elements import Line

cpalette = {'oval': '#fbb4ae', 'diamond': '#b3cde3',
            'rectangle': '#ccebc5', 'parallelogram': '#fed9a6'}

fc = schemdraw.Drawing()
fc.config(font='Times New Roman', fontsize = (global_fontsize := 18))

width, height, arrow_length = (5.0, 1.5, 1.0)

fc += (start := flow.Start(w=width, h=height, fill=cpalette['oval'],
label="Start"))
fc += (arrow1 := flow.Arrow().down(length=arrow_length))

4 slant=0.5
fc += (read_n := flow.Data(w=width, h=height, s=slant, label='Read n',
                        fill=cpalette['parallelogram']))

5 fc.here = Point((fc.here.x + slant, fc.here.y))

6 fc += (arrow2 := flow.Arrow().down(length=arrow_length))
fc += (intialize := flow.Box(w=width, h=height,
                        fill=cpalette['rectangle'],
                        label="i=1, result=i"))
fc += (arrow3 := flow.Arrow().down(length=arrow_length))

7 fc += (decision := flow.Decision(w=width, h=height, E='No', S='Yes',
                        fontsize = global_fontsize,
                        fill=cpalette['diamond'],
                        label='i ≤ n'))
fc += (arrow4 := flow.Arrow().down(length=arrow_length))

8 fc += (iterate := flow.Box(w=width, h=height, fill=cpalette['rectangle'],
                        label="result=result×i"))

9 fc += (arrow5 := flow.Arrow().at(decision.E).right(length=arrow_length))

10 fc += (end := flow.Start(w=width, h=height, anchor='W',
                        fill=cpalette['oval'],
                        label="Print result"))

11 fc += (arrow6 := flow.Arrow().at(iterate.W).left(length=arrow_length))
fc += (increment := flow.Box(w=width, h=height,
                        fill=cpalette['rectangle'], label="i=i+1"))

12 fc += (connector := Line().at(increment.N).up(length=
                        arrow_length+height/2))
fc += (arrow7 := flow.Arrow().to(decision.W))

fc.save(fname='charts/flowchart-factorial.png', dpi=600)
```

## 脚本12.2 解释

1.  为流程图符号定义一个定性颜色调色板。
2.  设置图表的主要几何参数：
    -   `width, height` → 流程图符号的宽度和高度
    -   `arrow_length` → 箭头长度
3.  绘制起始框和`arrow1`。
4.  生成数据输入框（`data`）作为`flow.Data`的实例。参数（此处未注释的参数请参见第2点）：
    -   `s=slant` → 平行四边形边的倾斜度（以绘图单位计）
5.  将光标（`fc.head`）的位置向左移动`slant`个绘图单位，以便后续的向下箭头（`arrow2`）与`arrow1`对齐。
6.  绘制`arrow2`、初始化框（`initialize`）和`arrow3`。
7.  绘制决策块和`arrow4`。
8.  创建`iterate`框。
9.  生成流程图的右分支。使`arrow5`从决策块的东锚点（右侧）开始，然后绘制结束框。
10. 创建终止符块。
11. 创建流程图的左分支。使`arrow6`从`iterate`块的西锚点（左侧）开始，然后绘制递增框。
12. 将递增框连接到决策块。
    -   从递增框的北（顶部）锚点绘制一个`Line`对象（`connector`）。
    -   将连接器长度设置为`arrow_length+height/2`，以便终点与决策块的水平轴垂直对齐。
    -   从连接器的终点向决策块的西锚点绘制一个箭头（`arrow7`）。

请注意，在`Line`或`Arrow`上调用`.up()`、`.down()`、`.left()`或`.right()`方法的效果是沿相应方向按指定的`.length`扩展对象。对于此处未讨论的代码部分，请参阅脚本12.1的注释。

## 参考文献

1.  国际标准化组织 (1985) ISO 5807:1985. 信息处理 – 数据、程序和系统流程图、程序网络图和系统资源图的文档符号和约定。2019年修订并确认。
2.  Delker CJ (2022). Schemdraw 文档。可在线访问 https://schemdraw.readthedocs.io/en/stable/。访问于2023年1月15日。
3.  Chacon S, Straub B (2014) Pro Git, 第2版。Apress, 纽约。

# 第13章
甘特图

甘特图是项目管理中最常见的图形沟通工具之一。它以美国工程师亨利·L·甘特（1861–1919）的名字命名，本质上是一种条形图，其中的条形代表流程中的活动（任务）[1, Sect. 13.2]。在典型布局中，条形水平绘制，*x*轴代表时间，而图表左侧列出任务名称（见图13.1和13.2）。每个条形的起始和结束位置反映了活动的开始和结束日期；因此，条形的长度与完成该任务所需的时间成正比。条形按从上到下的顺序排列，第一个要执行的活动位于图表顶部，最后一个位于底部。甘特图可以选择性地显示按阶段分组的活动（图13.2）。

甘特图的主要优点是易于阅读和理解。特别是，它们可以一目了然地看到：

- 项目的活动（以及可选的阶段）
- 每个活动的开始、结束和持续时间（当显示阶段时，也可选地显示每个阶段的开始、结束和持续时间）
- 整个项目的开始、结束和持续时间

相比之下，以下内容无法在甘特图中显示：

- 活动之间的依赖关系（一个或多个活动是否需要在其他活动开始之前完成）
- 每个活动开始、结束以及随之而来的持续时间的任何不确定性
- 一个或多个任务的提前/延迟开始和/或结束对其他活动的影响

## 13.1 简单的甘特图

本节我们将展示如何使用Matplotlib生成一个简单的甘特图。作为一个激励性的例子，我们考虑一个通用的产品设计和制造过程。阶段和活动如数据清单13.1所示。可以看到，总共有九个活动和三个阶段，每个活动属于一个阶段。开始和结束日期以月为单位，其中第0个月约定表示过程的开始。请注意，每个活动由一个条形表示，而阶段则不单独标出。

**数据清单13.1：一个通用的产品设计和制造过程。** 每个活动的开始和结束日期是项目启动后的月数。作者提供

| 活动 | 阶段 | 开始 | 结束 |
| :--- | :--- | :--- | :--- |
| 市场分析 | 设计 | 0 | 4 |
| 构思 | 设计 | 3 | 8 |
| 细化 | 设计 | 8 | 12 |
| 实施 | 设计 | 10 | 15 |
| 原型制作 | 制造 | 15 | 19 |
| 测试与验证 | 制造 | 18 | 26 |
| 生产 | 制造 | 26 | 30 |
| 发布 | 营销 | 29 | 32 |
| 发布后 | 营销 | 31 | 36 |

### 产品设计甘特图
仅显示活动

![](img/fb3f980dd876ecdd28627fd7231b7ac1_181_0.png)

**图13.1：** 一个简单的甘特图（脚本13.1）。活动由y轴刻度标签表示

脚本13.1中提出的解决方案基于Matplotlib的barh()函数：实际上，我们将甘特图生成为一个水平条形图（详见第2.1.6节）。

### 脚本13.1：一个简单的甘特图（图13.1）

```python
"""gantt_chart.py"""
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/product-design.csv', comment='#')
df.sort_values(by='Start', inplace=True, ascending=True)

df['Duration'] = df['End'] - df['Start']

ax.barh(y=df['Activity'], left=df['Start'], width=df['Duration'],
        edgecolor='k')

start, end = df['Start'].min(), df['End'].max()
ax.set_xlim(left=start, right=end)

ax.invert_yaxis()

ax.set_xticks(ticks=range(start, end+1), minor=True)

ax.grid(visible=True, which='major', axis='x', linewidth=1)
ax.grid(visible=True, which='minor', axis='x', linewidth=0.5)

ax.set_xlabel('Months after go ahead', fontsize=14)

title = f'Product design Gantt chart'
subtitle = 'Activities only'
set_title_and_subtitle(title=title, subtitle=subtitle, fig=fig,
                       alignment='left', h_offset=-30)

fig.savefig('charts/gantt-base.png', bbox_inches='tight', dpi=600)
```

### 脚本13.1 解释

1. 读取数据并按开始日期升序对活动进行排序。
2. 添加一列以存储每个活动的持续时间。
3. 通过Axes.barh()生成水平条形图。参数：
   - y=df['Activity'] → 条形的垂直位置
   - left=df['Start'] → 条形左侧的x坐标
   - width=df['Duration'] → 条形的长度（每个活动的持续时间）
   - edgecolor='k' → 条形的边缘颜色
4. 让x轴的起始和结束限制分别对应第一个活动的开始和最后一个活动的结束。
5. 反转y轴的顺序，以便按开始日期从上到下排列活动（第一个活动在图表顶部，最后一个在底部）。请注意，在执行`ax.invert_yaxis()`之后，刻度索引=0将对应y轴的最顶部位置，刻度索引=1对应从顶部数第二个位置，依此类推。否则，没有这条指令的话，刻度索引=0将位于图表底部，这不是期望的结果。
6. 显示x轴的次刻度。
7. 沿x轴显示主网格线和次网格线，前者的线宽是后者的两倍（参数linewidth）。
8. 设置x轴标签。

## 13.2 包含活动和阶段的甘特图

在第13.1节示例的基础上，我们现在创建一个同时显示活动和阶段的甘特图。除了代表每个活动的条形外，还将为每个阶段添加一个条形。y轴刻度标签列出活动和阶段，后者以粗体显示（图13.2）。
脚本13.2中描述的解决方案与脚本13.1中的方案具有相同的骨架。我们再次依赖Matplotlib的Axes.barh()来生成图表；主要的调整在于使用y轴主刻度表示阶段，次刻度表示活动。

```python
"""gantt_chart_with_phases.py"""
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker
from matplotlib import colormaps
import numpy as np
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

df = pd.read_csv('data/product-design.csv', comment='#')
df['Duration'] = df['End'] - df['Start']
df.sort_values(by='Start', inplace=True, ascending=True)

cpalette = colormaps['Set2'].colors[0:df['Phase'].nunique()]

major_ticks, minor_ticks, major_labels, minor_labels = \
    (list() for i in range(4))
ticks_counter = 0

for phase_idx, (phase_name, phase) in enumerate(df.groupby(by='Phase')):
    phase_start = phase['Start'].min()
    phase_duration = phase['End'].max() - phase_start
    major_labels.append(phase_name)
    major_ticks.append(ticks_counter)
    ax.barh(y=ticks_counter, left=phase_start, width=phase_duration,
            color='gray', edgecolor='k', height=0.5)
    ticks_counter = ticks_counter + 1
    for activity_name, activity in phase.groupby(by='Activity', sort=False):
        activity_start = activity['Start'].min()
        activity_duration = activity['End'].max() - activity_start
        minor_labels.append(activity_name)
        minor_ticks.append(ticks_counter)
        ax.barh(y=ticks_counter, left=activity_start,
                width=activity_duration, color=cpalette[phase_idx],
                edgecolor='k', height=0.5)
        ticks_counter = ticks_counter + 1
ax.yaxis.set_major_locator(ticker.FixedLocator(major_ticks))
ax.yaxis.set_minor_locator(ticker.FixedLocator(minor_ticks))
ax.set_yticklabels(labels=major_labels, minor=False, fontweight="bold")
ax.set_yticklabels(labels=minor_labels, minor=True)
ax.invert_yaxis()
start, end = (df['Start'].min(), df['End'].max())
ax.set_xlim(left=start, right=end)
ax.set_xticks(ticks=range(start, end+1), minor=True)
ax.grid(visible=True, which='major', axis='x', linewidth=1)
ax.grid(visible=True, which='minor', axis='x', linewidth=0.5)
ax.grid(visible=True, which='major', axis='y', linewidth=1)
title = 'Product design Gantt chart'
subtitle = 'Activities and phases'
set_title_and_subtitle(title=title, subtitle=subtitle, fig=fig,
                       alignment='left', h_offset=-30)
ax.set_xlabel('Months after go ahead', fontsize=14)
fig.savefig('charts/gantt-with-phases.png', bbox_inches='tight',
            dpi=600)
```

## 产品设计甘特图

活动与阶段

![](img/fb3f980dd876ecdd28627fd7231b7ac1_185_0.png)

图 13.2：包含阶段和活动的甘特图（脚本 13.2）。活动和阶段由 $y$ 轴刻度标签表示，阶段以粗体显示

> **脚本 13.2 说明**

1.  选择一个定性调色板，颜色数量与阶段数量相同。
2.  创建容器以存储 $y$ 轴主刻度和次刻度以及相应的标签。
3.  遍历各个阶段。
4.  获取当前阶段的开始时间和持续时间。
5.  添加此阶段的 $y$ 轴刻度和刻度标签。
6.  为当前阶段绘制灰色条形；更新刻度计数器。
7.  遍历此阶段的活动。
8.  获取当前活动的开始时间和持续时间。
9.  为当前活动添加 $y$ 轴刻度和刻度标签。
10. 绘制当前活动的条形。参数（未在此处注释的，请参阅脚本 13.2 第 3 点的注释）：
    - color=cpalette[phase_idx] → 选择 cpalette 中对应的条目作为填充颜色。
    - height=0.5 → 条形的宽度。
    - 更新刻度计数器。
11. 设置主 $y$ 轴刻度和次 $y$ 轴刻度的位置。
12. 设置主 $y$ 轴标签和次 $y$ 轴标签（主标签为粗体）。
13. 反转 $y$ 轴的顺序（参见脚本 13.1 第 5 点）。
14. 让 $x$ 轴的起始和结束限制分别对应于第一个活动的开始和最后一个活动的结束。
15. 显示 $x$ 轴次刻度。
16. 沿 $x$ 轴显示主网格线和次网格线，前者的线宽是后者的两倍（参数 linewidth）。
17. 沿 $y$ 轴显示主网格线（对应于阶段）。

关于脚本中未注释的部分，请参考脚本 13.1 的说明。

## 参考文献

1. Kerzner H (2003) 项目管理。规划、调度和控制的系统方法，第 8 版。Wiley，Hoboken

## 第 14 章
PERT 图

PERT（计划评审技术）这个缩写词指的是一类可视化图表，其中流程被描绘为有向无环图（DAG，定义见第 7.2 节）。活动可以是图的节点或弧。该方法最初由美国海军在 1950 年代末作为北极星潜射导弹开发计划的一部分开发 [1, 第 12 章]。PERT 图相对于甘特图的一个主要优势是它们允许可视化活动之间的依赖关系，而甘特图则不能。查看 PERT 图，我们可以看到，例如，一个任务是否需要在另一个任务开始之前完成。缺点是 PERT 图可能比甘特图更难解释。甘特图通常更适用于相对简单直接的项目，而 PERT 图对于涉及多个相互关联操作的更大、更复杂的项目更有效。

PERT 图有两种类型：一种是活动表示为图的节点（*节点式活动*，AoN），另一种是活动表示为图的弧（*弧式活动*，AoA）。对于这两种图表，我们都提供了一个基于与甘特图（第 13 章）相同的案例研究（产品设计过程）的示例。

### 14.1 节点式活动 PERT 图

在这种类型的图表中，节点表示活动及其各自的持续时间；弧表示活动之间的关系（图 14.1）。对于任何一对活动（*A*，*B*），从 *A* 到 *B* 的弧表示 *B* 只能在 *A* 完成后才能开始。例如，图 14.1 中的 PERT 图告诉我们，活动“构思”不能在“市场分析”完成之前开始，并且“原型制作”不能在“优化”和“实施”都结束之前开始。节点式活动可视化最初在欧洲开发，因此也被称为欧洲表示法 [2]。

## 产品设计 PERT 图

节点式活动

![](img/fb3f980dd876ecdd28627fd7231b7ac1_188_0.png)

| 字母 | 活动 | 字母 | 活动 | 字母 | 活动 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| A | 市场分析 | D | 实施 | G | 生产 |
| B | 构思 | E | 原型制作 | H | 发布 |
| C | 优化 | F | 测试与验证 | I | 发布后 |

图 14.1：节点式活动 PERT 图（脚本 14.1）。每个节点都有一个表示活动的字母（详见图例）和一个表示相应持续时间的数字（以月为单位，除非另有说明）

脚本 14.1 提供了生成图 14.1 所示 AoN PERT 图的解决方案。提出的实现使用了 Matplotlib 和 Schemdraw，与用于流程图的包相同（见第 12 章）。脚本的第一部分（第 1-16 点）创建图表；第二部分（第 17-18 点）生成图例。第一部分分别依赖 schemdraw.flow.State 和 schemdraw.flow.Arrow 来绘制节点和弧。

请注意，schemdraw.flow.State 有八个预定义的锚点：N，在元素的顶部；然后，按逆时针顺序，NW、W、SW、S、SE 和 E（更多细节另见 Schemdraw 的文档 [3]）。锚点用于定义每条弧的起点和终点。

脚本 14.1：节点式活动 PERT 图（图 14.1）

```python
"""pert_aon.py"""
from string import ascii_uppercase
import matplotlib.pyplot as plt
from matplotlib.lines import Line2D
import pandas as pd
import schemdraw
import schemdraw.flow as flow
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

def node_label(df, activity):
    df_slice = df[df['Activity'] == activity]
    activity = df_slice['Activity letter'].to_list()[0]
    duration = df_slice['Duration'].to_list()[0]
    return f'{activity},{duration:d}'

df = pd.read_csv('data/product-design.csv', comment='#')
df['Duration'] = df['End'] - df['Start']
df['Activity letter'] = list(ascii_uppercase)[0:df.shape[0]]

dw = schemdraw.Drawing()
dw.config(font='Times New Roman')

arrow_props = {'headwidth': 0.25, 'headlength': 0.35}

dw += (mktana := flow.State().label(node_label(df, 'Market analysis')))

dw += (mktana_to_ideation := flow.Arrow(**arrow_props).
        at(mktana.E).right(length=1))

dw += (idea := flow.State().label(node_label(df, 'Ideation')))
dw.push()

dw += (idea_to_refinement := flow.Arrow(**arrow_props).
        theta(-45).length(1))

dw += (refn := flow.State().label(node_label(df, 'Refinement')))
dw.pop()

dw += (ideation_to_implementation := flow.Arrow(**arrow_props).
        theta(45).length(1))
dw += (impl := flow.State().label(node_label(df, 'Implementation')))

dw += (impl_to_proto := flow.Arrow(**arrow_props).
        at(impl.E).right(length=1))
dw += (proto := flow.State().label(node_label(df, 'Prototyping')))

dw += (refn_to_test_and_val := flow.Arrow(**arrow_props).
        at(refn.E).right(length=1))
dw += (test_and_val := flow.State().
        label(node_label(df, 'Testing & Validation')))

dw += (test_and_val_to_prod := flow.Arrow(**arrow_props).
        at(test_and_val.NE).theta(45).length(1))
dw += (prod := flow.State().anchor('W').
        label(node_label(df, 'Production')))

dw += (prod_to_launch := flow.Arrow(**arrow_props).
        at(prod.E).right(length=1))
dw += (launch := flow.State().label(node_label(df, 'Launch')))
dw += (launch_to_post_launch := flow.Arrow(**arrow_props).
        at(launch.E).right(length=1))
dw += (post_launch := flow.State().label(node_label(df, 'Post-launch')))

dw += (proto_to_prod := flow.Arrow(**arrow_props).at(proto.SE).to(prod.W))
dw += (refn_to_proto := flow.Arrow(**arrow_props).
        at(refn.NE).to(proto.SW))
dw += (impl_to_test_and_val := flow.Arrow(**arrow_props).at(impl.SE).
        to(test_and_val.NW))
```

## 脚本 14.1 详解

1.  定义一个函数，该函数接收项目数据（df）和活动名称（activity），生成每个节点上显示的标签（活动字母 + 时长，用逗号分隔）。
2.  读取数据，并在数据框中添加一个“Duration”列。为每个活动创建一个单字母标签，并将其作为一列添加到数据框中（列名为“Activity letter”）。
3.  创建一个 `schemdraw.Drawing`，并将“Times New Roman”设置为默认字体。
4.  设置箭头头部的宽度（`headwidth`）和长度（`headlength`）（以绘图单位计）。
5.  绘制“Market analysis”节点。
6.  绘制从“Market analysis”到下一个节点的箭头。注意，`at(mktana.E)` 将箭头的起点设置为节点的最右侧点（锚点 E），而 `right(length=1)` 设置了箭头的方向。
7.  按照步骤 4 的方式创建“Ideation”节点。使用 `dw.push()` 保存当前的绘图位置（head）。
8.  绘制一个从水平方向顺时针旋转 45° 的箭头；使用 `theta(-45)` 设置方向。
9.  创建“Refinement”节点，然后调用 `dw.pop()` 返回到步骤 6 中存储的位置。
10. 按照步骤 7-8 的方式创建箭头（现在逆时针旋转）和“Implementation”节点。
11. 绘制从“Implementation”到“Prototyping”的分支。
12. 绘制从“Refinement”到“Testing & Validation”的分支。
13. 创建从“Testing & Validation”到“Production”的弧线；调用 `at(test_and_val.NE)` 让箭头从“Testing & Validation”的东北锚点开始。生成“Production”节点。
14. 按照步骤 4–5 的方式创建“Launch”和“Post-launch”节点以及相关的弧线。
15. 绘制缺失的弧线。注意使用 `at()` 和 `to()` 来定义每个箭头的起点和终点。
16. 渲染绘图。参数：
    - `ax=ax` → 目标坐标轴。
    - `show=False` → 不在弹出窗口中显示绘图。
17. 关闭所有坐标轴线、刻度、刻度标签、网格标签和坐标轴标签。为 x 轴和 y 轴设置相同的缩放比例（这是避免失真所必需的）。
18. 手动生成图例的句柄和标签。让标签显示活动名称；对于句柄，使用 `matplotlib.lines.Line2D` 的虚拟实例。传递给 `Line2D()` 的参数：
    - `xdata=[0], ydata=[0]` → 折线顶点的坐标（可以是任意值，因为线条不会显示；参见下一个参数）。
    - `linestyle='none'` → 隐藏线条。
    - `marker=f'${row["Activity letter"]}$'` → 显示活动字母。
19. 放置图例。

### 14.2 AoA PERT 图

在 AoA 约定中，活动表示为图的弧，箭头表示时间的流向。节点表示每个活动前后的事件，而弧上方的标签则报告一个表示活动及其相关时长的唯一字母（图 14.2）。任何两个节点（事件）必须由单个活动连接，并且在前一个事件发生之前，任何活动都不能开始。

为了表示所有可能的场景，有时需要通过不代表真实活动的弧来连接两个节点。这些被称为*虚拟*活动，用虚线绘制。由于虚拟活动不需要资源或消耗时间，因此它们没有关联的标签或时长。弧上活动 PERT 图起源于美国，因此这种约定被称为美国表示法 [2]。

脚本 14.2 描述了如何生成图 14.2 所示的 AoA PERT 图。其实现与用于 AoN 图（脚本 14.1）的实现在概念上是等效的，只有少数细微差别。特别注意，图 14.2 有两个图例，一个用于活动（脚本的第 11 点），一个用于事件（脚本的第 12 点）。

## 产品设计 PERT 图

弧上活动

![](img/fb3f980dd876ecdd28627fd7231b7ac1_192_0.png)

| 字母 | 活动 | 字母 | 活动 | 字母 | 活动 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| A | 市场分析 | D | 实施 | G | 生产 |
| B | 构思 | E | 原型制作 | H | 发布 |
| C | 精炼 | F | 测试与验证 | I | 发布后 |

| 编号 | 事件 | 编号 | 事件 | 编号 | 事件 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 开始 | 4 | 实施完成 | 8 | 准备生产 |
| 1 | 市场报告可用 | 5 | 设计定稿 | 9 | 生产开始 |
| 2 | 首个概念 | 6 | 原型制作完成 | 10 | 产品发布 |
| 3 | 概念精炼 | 7 | 测试并验证 | 11 | 结束 |

图 14.2：弧上活动 PERT 图（脚本 14.2）。每条弧都有一个指定活动的字母（在图例中详述）和一个表示相应时长的数字（以月为单位，除非另有说明）。节点表示事件；虚线代表虚拟活动。

## 脚本 14.2：弧上活动 PERT 图（图 14.2）

```python
"""pert_aoa.py"""
from string import ascii_uppercase
import matplotlib.pyplot as plt
from matplotlib.lines import Line2D
import pandas as pd
import schemdraw
import schemdraw.flow as flow
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=[12, 4])

df = pd.read_csv('data/product-design.csv', comment='#')
df['Duration'] = df['End'] - df['Start']
df['Activity letter'] = list(ascii_uppercase)[0:df.shape[0]]

dw = schemdraw.Drawing()
dw.config(font='Times New Roman')

def arc(df, activity, start=None, end=None, length=3.0, theta=0,
        hlength=0.5, hwidth=0.5, dummy=False):
    if dummy:
        arc_label = ''
        linestyle = '--'
    else:
        df_slice = df[df['Activity'] == activity]
        activity = df_slice['Activity letter'].to_list()[0]
        duration = df_slice['Duration'].to_list()[0]
        arc_label = f'{activity},{duration:d}'
        linestyle = '-'
    retval = flow.Arrow(headwidth=hwidth, headlength=hlength).\
        label(arc_label).linestyle(linestyle)
    if start:
        retval.at(start)
    if end:
        retval.to(end)
    else:
        retval.length(length).theta(theta)
    return retval

def node(event_name, radius=1.5):
    global df_events
    event_id = df_events.shape[0]
    new_record = {'Event_id':[event_id], 'Event_name':[event_name]}
    df_events = pd.concat([df_events, pd.DataFrame.from_dict(new_record)])
    return flow.State(r=radius).label(f'{event_id:d}')

df_events = pd.DataFrame(columns=['Event_id', 'Event_name'])

dw += (start := node('Start'))
dw += (start_to_mktana := arc(df=df, activity='Market analysis'))
dw += (idea_done := node('Market report available'))
dw += (idea := arc(df=df, activity='Ideation'))
dw += (idea_done := node('First concept'))

dw.push()

dw += (refn := arc(df=df, activity='Refinement', theta=-45))
dw += (refn_done := node('Concept refined'))

dw.pop()
dw += (impl := arc(df, 'Implementation').theta(45))
dw += (impl_done := node('Implementation completed'))

dw += (fict_1 := arc(df, activity=None, start=impl_done.SE, dummy=True).\
    theta(-45))
dw += (design_finalised := node('Design finalised').anchor('W'))
dw += (fict_2 := arc(df, activity=None, start=refn_done.NE,
                    end=design_finalised.W, dummy=True))

dw += (proto := arc(df, 'Prototyping', start=design_finalised.E).\
    theta(45))
dw += (proto_done := node('Prototyping completed'))
dw += (proto := arc(df, 'Testing & Validation',
                    start=design_finalised.E).theta(-45))
dw += (tested_and_validated := node('Tested and validated'))
dw += (fict_3 := arc(df, activity=None, start=proto_done.SE, dummy=True).\

```

## 附录 A
数学与统计学回顾

### A.1 集合论

**定义 A.1** *（集合）* 一组互不相同的对象，其中顺序无关紧要。

**定义 A.2** *（集合的划分）* 集合 $X$ 的划分是 $X$ 的一组互不相交的子集，这些子集的并集为 $X$。

**定义 A.3** *（拓扑空间）* 一个集合 $X$ 连同 $X$ 的子集的一个集合 $O$，满足以下条件：

- 空集（$\emptyset$）属于 $O$。
- $X$ 属于 $O$。
- $O$ 中任意集合的并集属于 $O$。
- $O$ 中任意有限个集合的交集属于 $O$。

**定义 A.4** *（孤立点）* 拓扑空间 $S$ 中的一个元素 $x$，如果存在 $x$ 的一个邻域，该邻域不包含 $S$ 中除 $x$ 以外的任何其他元素。

**定义 A.5** *（离散集）* 拓扑空间中的一组点，其中每个点都是孤立点。

#### A.1.1 偏序与全序

**定义 A.6** *（偏序）* 如果 $A$ 是一个集合，则 $X$ 上的二元关系 '$\leq$' 是一个偏序，如果：

1. $\forall x \in X, x \leq x$ （自反性）
2. $\forall x, y \in X$，如果 $x \leq y$ 且 $y \leq x$，则 $x = y$ （反对称性）
3. $\forall x, y, z \in X$，如果 $x \leq y$ 且 $y \leq z$，则 $x \leq z$ （传递性）

**定义 A.7** *（全序）* 如果 $X$ 是一个集合，且 '$\le$' 是 $X$ 上的一个偏序，则 '$\le$' 是一个全序，如果：

1. $\forall x, y \in X$，要么 $x \le y$，要么 $y \le x$ （完全性）

### A.2 相关性

相关性是一个统计概念，用于量化两个变量之间关系的紧密程度。其目标是确定一个变量的变化是否与另一个变量的变化相关联。相关性的程度通过相关系数来衡量：这些参数量化了相关性的强度和方向。相关系数是连续变量，其值在 $[-1, 1]$ 范围内，其中：

- -1 表示完全负相关。
- 0 表示无相关性。
- 1 表示完全正相关。

实践中最常用的相关系数是皮尔逊线性相关系数和斯皮尔曼等级相关系数（更广泛的讨论另见参考文献 [1]）。

#### A.2.1 皮尔逊线性相关系数

皮尔逊线性相关系数（也称为皮尔逊 $r$）衡量两个变量之间*线性*依赖关系的强度。对于 $n$ 对观测值 $(x_i, y_i)$，其定义如下：

$$r = \frac{\sum_{i=1}^n (x_i - \mu_x)(y_i - \mu_y)}{\sqrt{\sum_{i=1}^n (x_i - \mu_x)^2 \sum_{i=1}^n (y_i - \mu_y)^2}}$$

其中 $\mu_x$ 和 $\mu_y$ 分别表示 $x$ 和 $y$ 的均值。

#### A.2.2 斯皮尔曼等级相关系数

斯皮尔曼等级相关系数（斯皮尔曼 $\rho$）评估两个变量之间*单调*关系的强度和方向。它可以通过公式 A.1 计算，只需将 $(x_i, y_i)$ 的值替换为它们的等级。由于它基于等级（因此是非参数的），它可以识别一个变量的增加或减少是否导致另一个变量的增加或减少，而与变化的量无关。

#### A.2.3 相关系数的定性解释

在实际应用中，我们经常需要赋予相关系数定性的含义，以便理解两个变量之间相关性的强度。为此，文献中提出了各种定性量表（相关综述见参考文献 [2, 3]）。表 A.1 报告了 [4, 5] 中提出的一种此类量表。

表 A.1：相关系数的定性解释。基于 [4, 5]

| 相关系数 (r, ρ) | 解释 |
|---|---|
| +0.9 至 +1.0 | 非常高的正相关 |
| +0.7 至 +0.9 | 高正相关 |
| +0.5 至 +0.7 | 中等正相关 |
| +0.3 至 +0.5 | 低正相关 |
| −0.3 至 +0.3 | 可忽略的相关性 |
| −0.5 至 −0.3 | 低负相关 |
| −0.7 至 −0.5 | 中等负相关 |
| −0.9 至 −0.7 | 高负相关 |
| −1.0 至 −0.9 | 非常高的负相关 |

图 A.1 中的散点图显示了六组具有不同线性和单调相关强度的双变量数据。该图有助于理解皮尔逊相关系数和斯皮尔曼相关系数之间的区别。前者衡量两个变量之间*线性*关系的强度和方向；后者衡量*单调*关系的强度和方向。

## 附录 B
Matplotlib：入门指南

### B.1 函数式与面向对象接口

Matplotlib 可以通过函数式或面向对象的方式使用。在函数式方法（也称为*隐式*方法）中，与系统的交互通过 `matplotlib.pyplot` 接口（下文简称 `pyplot`）进行。这是一组最初设计用于使 Matplotlib 的工作方式类似于 MATLAB 的函数集合。对 `pyplot` 的调用会执行对图形的操作，即创建图形、在图形中定义绘图区域、在绘图区域中绘制图表等。隐式方法本质上是一个基于状态的机器，图形和绘图区域的状态通过连续的函数调用得以保留。换句话说，函数调用建立在先前调用留下的状态之上；因此，重复调用（例如 `pyplot.scatter()`）会在彼此之上生成多个散点图。隐式接口便于快速可视化数据，但与面向对象接口相比，提供的自定义和微调功能较少。

另一方面，面向对象（*显式*）方法——本书中使用的方法——使图形对象在代码中显式化。我们认为，这能更清晰地理解图表的结构及其组成部分。面向对象接口依赖于三个主要类：

- `matplotlib.figure.Figure`
- `matplotlib.axes.Axes`
- `matplotlib.artist.Artist`

为简洁起见，分别简称为 `Figure`、`Axes` 和 `Artist`。我们可以将 `Figure` 视为一个顶层容器，持有一个或多个 `Axes` 的引用。一个给定的 `Figure` 可以包含多个 `Axes`（子图），但一个 `Axes` 只能属于一个 `Figure`。`Axes` 是实际绘制图表的画布。最后，`Artist` 代表构成每个图表的单个元素：这些可以是文本片段、补丁、线条等。

### B.2 理解 Figure 和 Axes

简而言之，Figure 是容纳一个或多个 Axes 的顶层容器。脚本 B.1 展示了如何生成一个尺寸为 2 英寸 × 2 英寸、带有黑色边框、灰色背景和 150 dpi 分辨率的空图形。边框宽度为 2 pt（图 B.1）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_202_0.png)

图 B.1：空图形（脚本 B.1）

脚本 B.1：空图形（图 B.1）

```
"""empty_figure.py"""
import matplotlib.pyplot as plt

fig = plt.figure(figsize=(2, 2), facecolor='gray', linewidth=2,
                 edgecolor='black', dpi=150)

fig.savefig('charts/empty-figure.png')
```

> **脚本 B.1 解释**

1. 通过 `matplotlib.pyplot.figure()` 生成一个空的 Figure。参数：
   - `figsize=(2, 2)` → 图形的宽度和高度（以英寸为单位）
   - `facecolor='gray'` → 背景颜色
   - `linewidth=2`, `edgecolor='black'` → 边框宽度（以 pt 为单位）和颜色
   - `dpi=150` → 图形分辨率（以每英寸点数为单位）

#### B.2.1 向 Figure 添加 Axes

##### 逐个向 Figure 添加 Axes

一个 Figure 对象可以包含一个或多个 Axes（图 B.2）。向 Figure 添加 Axes 的一种方法是通过 Figure.add_axes() 方法，如脚本 B.2 所示。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_203_0.png)

图 B.2：逐个向 Figure 添加 Axes（脚本 B.2）

脚本 B.2：逐个向 Figure 添加 Axes（图 B.2）

```
"""add_axes_to_figure.py"""
import matplotlib.pyplot as plt

fig = plt.figure()

axs = [fig.add_axes(rect=[0.05, 0.05, 0.4, 0.4]),
       fig.add_axes(rect=[0.05, 0.55, 0.4, 0.4]),
       fig.add_axes(rect=[0.55, 0.05, 0.4, 0.9])]

text_settings = {'x':0.5, 'y':0.5, 'fontsize':'xx-large',
                 'ha':'center', 'va':'center'}

for idx, ax in enumerate(axs):
    ax.text(s=f'Axis {idx}', **text_settings)

fig.savefig('charts/add-axes-to-figure.png', bbox_inches='tight',
            dpi=600)
```

> **脚本 B.2 解释**

1. 创建一个空的 Figure。
2. 通过 Figure.add_axes() 添加三个 Axes。参数：
   - rect=[left, bottom, width, height] → 新 Axes 的左下角位置（left, bottom）和大小（width, height）。值以图形宽度和高度的分数表示。
   注意，每次调用 Figure.add_axes() 都会返回生成的 Axes 对象的引用。我们将它们全部收集到 axs 容器中，以便在步骤 4 中使用。
3. 定义文本注释的设置：
   - 'x':0.5, 'y':0.5 → 文本锚点在数据坐标中的位置
   - 'fontsize':'xx-large' → 字体大小
   - 'ha':'center', 'va':'center' → 文本相对于锚点的水平和垂直对齐方式
4. 为每个 Axes 添加注释以标识哪个是哪个。

##### 一次性生成包含多个 Axes 的 Figure

另一种选择是通过 matplotlib.pyplot.subplots() 一次性生成一个 Figure 和一个 Axes 数组，如图 B.3 和脚本 B.3 所示。如果我们希望将 Axes 排列成矩形矩阵，此方法特别有用。请注意，pyplot.subplots() 返回打包在 NumPy 数组中的 Axes。

脚本 B.3：一次性生成 Figure 和 Axes（图 B.3）

```
"""generate_figure_and_axes.py"""
import matplotlib.pyplot as plt

grid_spec = {'hspace':0.3, 'wspace':0.2}
fig, axes = plt.subplots(nrows=3, ncols=2, gridspec_kw=grid_spec)
text_settings = {'x':0.5, 'y':0.5, 'fontsize':'xx-large',
                 'ha':'center', 'va':'center'}
for idx, ax in enumerate(axes.flatten()):
    ax.text(s = f'Axis {idx}', **text_settings)

fig.savefig('charts/generate-figure-and-axes.png', bbox_inches='tight',
            dpi=600)
```

![](img/fb3f980dd876ecdd28627fd7231b7ac1_205_0.png)

图 B.3：一次性生成 Figure 和 Axes（脚本 B.3）

> **脚本 B.3 解释**

1. 定义 Axes 之间的垂直和水平间距。值分别表示为平均 Axes 高度和宽度的分数。
2. 创建一个带有内置 Axes 数组（三行两列）的 Figure。参数：
   - nrows=3 → 行数
   - ncols=2 → 列数
   - gridspec_kw=grid_spec → 子图的网格布局
3. 定义文本注释的设置（参见脚本 B.2 的第 3 点）。
4. 为每个 Axes 添加注释以标识哪个是哪个。

有关此处未注释的代码部分，请参阅脚本 B.2 之后的说明。

#### B.2.2 生成插图

我们可以将一个或多个 Axes 放置在另一个 Axes 内部，这对于创建插图（图 B.4）非常方便。该过程在脚本 B.4 中描述。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_206_0.png)

图 B.4：生成插图（脚本 B.4）

脚本 B.4：生成插图（图 B.4）

```
"""generate_insets.py"""
import matplotlib.pylab as plt

fig, ax_main = plt.subplots(nrows= 1, ncols=1)

ax_inset_1 = fig.add_axes([0.6, 0.6, 0.2, 0.2])
ax_inset_2 = fig.add_axes([0.2, 0.2, 0.2, 0.2])

text_settings = {'x':0.5, 'y':0.5, 'fontsize':'xx-large',
                  'ha':'center', 'va':'center'}

ax_main.text(s='Main axis', **text_settings)
ax_inset_1.text(s='Inset axis 1', **text_settings)
ax_inset_2.text(s='Inset axis 2', **text_settings)

fig.savefig('charts/generate-insets.png', bbox_inches='tight', dpi=600)
```

> **脚本 B.4 解释**

1. 生成一个 Figure 和主 Axes。
2. 添加两个插图 Axes。
3. 为主 Axes 和插图添加注释。
有关此处未注释的代码部分，请参阅脚本 B.1–B.2 之后的说明。

#### B.2.3 自定义 Axes

正如我们在本附录开头所述，Axes 是包含绘图组件和结构的图片区域。图 B.5 展示了 Axes 的主要构建块，表 B.1 总结了用于操作它们的 Axes 类的主要方法。有关更多细节，我们请读者参阅 Matplotlib 的官方文档 [6] 和参考文献 [7]。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_207_0.png)

## 表 B.1：自定义坐标轴的主要方法

| 方法 | 效果 |
| :--- | :--- |
| set_title() | 设置坐标轴标题 |
| set_xlabel(), set_ylabel() | 设置 x 轴或 y 轴标签 |
| set_xticks(), set_yticks() | 设置主刻度和次刻度的位置 |
| set_xticklabels(), set_yticklabels() | 设置 x 轴或 y 轴的刻度标签 |
| grid() | 配置主网格线和次网格线 |
| spines.[top/bottom/...].set_visible() | 显示/隐藏选定的轴脊 |
| legend() | 放置图例 |

#### B.2.4 通过 mpl-ornaments 管理标题和副标题

Matplotlib 分别提供了 `Figure.suptitle()` 和 `Axes.set_title()` 方法，用于在 Figure 和 Axes 级别添加标题。然而，遗憾的是，它没有直接支持在 Figure 级别插入标题和副标题，同时为每个 Axes 保持独立的标题，而这在实践中经常遇到。例如，左对齐的 Figure 级别标题和副标题是 [8] 中推荐的布局，也是本书采用的解决方案。`mpl-ornaments.titles` 包的 `set_title_and_subtitle()` 函数有助于实现这一点。一个示例用例如图 B.6 和脚本 B.5 所示。

脚本 B.5：使用 mpl-ornaments 为整个图形添加全局标题和副标题，并为每个子图添加独立标题的示例（图 B.5）

```
"""title_and_subtitle.py"""
import matplotlib.pyplot as plt
from mpl_ornaments.titles import set_title_and_subtitle

grid_spec = {'hspace':0.3, 'wspace':0.4}
fig, axs = plt.subplots(nrows=2, ncols=2, gridspec_kw=grid_spec,
                        figsize=(5.5,5.5))

for idx, ax in enumerate(axs.flatten()):
    ax.set_title(f'Axes {idx} title')

set_title_and_subtitle(fig=fig, title='Figure title', alignment='left',
                       subtitle = 'Figure subtitle', h_offset=0, v_offset=0)

fig.savefig('charts/title-and-subtitle.png', bbox_inches='tight',
            dpi=600)
```

B Matplotlib：入门指南

207

# 图形标题

图形副标题

![](img/fb3f980dd876ecdd28627fd7231b7ac1_209_0.png)

图 B.6：`mpl-ornaments` 包允许为整个图形添加全局标题和副标题，并为每个子图添加独立标题（脚本 B.5）

> **脚本 B.5 解释**

1.  遍历所有 Axes。
2.  为当前 Axes 添加标题。
3.  在 Figure 级别添加整体标题和副标题。参数：
    - `fig=fig` → 目标 Figure。
    - `title='Figure title', subtitle = 'Figure subtitle'` → 标题和副标题。
    - `alignment='left'` → 文本的水平对齐方式。
    - `h_offset=0` → 水平偏移量，即相对于图形向右（正值）或向左（负值）的水平位移量（单位：pt）。参考点（零点）是由 `alignment` 指定的文本锚点。
    - `v_offset=0` → 从顶部边框开始，向图形底部的垂直位移量（单位：pt）。

#### B.2.5 更改图形和坐标轴的背景颜色

通过 `Axes.set_facecolor()` 和 `Figure.set_facecolor()` 方法，可以轻松更改 Axes 和 Figure 的背景颜色（图 B.7）。该过程在脚本 B.6 中进行了说明（有关如何指定颜色，请参见 C.4 节）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_210_0.png)

图 B.7：更改图形和坐标轴的背景颜色（脚本 B.6）

脚本 B.6：更改图形和坐标轴的背景颜色（图 B.6）

```
"""change_background_colour.py"""
import matplotlib.pyplot as plt

fig = plt.figure(facecolor='lightgrey', edgecolor='black', linewidth=2)

axes = [fig.add_axes(rect=[0.05, 0.05, 0.4, 0.4]),
        fig.add_axes(rect=[0.05, 0.55, 0.4, 0.4]),
        fig.add_axes(rect=[0.55, 0.05, 0.4, 0.9])]

colours = ['#66c2a5', '#fc8d62', '#8da0cb']

for ax, colour in zip(axes, colours):
    ax.set_facecolor(colour)

fig.savefig('charts/change-background-colour.png',
            bbox_inches='tight', dpi=600)
```

脚本 **B.6** 解释

1.  创建一个具有灰色背景和黑色边框的空 Figure。
2.  添加三个 Axes。
3.  为子图选择背景颜色。
4.  将背景颜色应用于每个子图。

### B.3 深度排序

深度排序是将图形对象从离观察者最近到最远进行排列的过程，使得对于任意两个对象，离观察者更近的那个会被先绘制。换句话说，深度排序定义了绘图中所有对象之间的前景—背景关系。
对象在深度排序列表中的排名由一个称为 *z-order* 的整数变量编码，其中较高的值表示对象离观察者更近。在 Matplotlib 中，补丁、线条和文本的默认 z-order 如下：

- `matplotlib.patches.Patch` → z-order = 1
- `matplotlib.lines.Line2D` → z-order = 2
- `matplotlib.text` → z-order = 3

当一个对象被创建并添加到目标 Axes 时，源代码中函数调用的顺序决定了同类对象内部的渲染顺序。对象创建得越晚，它离观察者就越近。脚本 **B.7** 说明了这种行为。请注意，代码的第一部分（特别是第 4 点）生成了三个圆，分别标记为‘0’、‘1’和‘2’，并按此顺序将它们添加到画布上。因此，圆‘2’将离观察者最近（前景对象），其次是‘1’和‘0’（见图 **B.8**，左图）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_211_0.png)

任何一组对象的渲染顺序都可以通过覆盖默认的 z-order 来修改，如脚本 **B.7** 的第二部分（第 5 点）所示。结果是圆‘0’现在离观察者最近（前景），其次是‘1’和‘2’（图 B.8，右图）。

## 脚本 B.7：深度排序（图 B.8）

```
"""depth_sorting.py"""
import matplotlib.pyplot as plt
from matplotlib.patches import Circle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(7.5,3))

❶ cpalette = ['#1b9e77', '#d95f02', '#7570b3']

❷ centers_left = [(0.0,2.5), (2.2,-1.3), (-2.2,-1.3)]
centers_right = [(15.0,2.5), (17.2,-1.3), (12.8,-1.3)]
radius = 3.0

❸ textprops = {'ha': 'center', 'va': 'center', 'fontsize':35,
               'color': 'white'}

❹ for idx, center in enumerate(centers_left):
    circle = Circle(xy=center, radius=radius, color=cpalette[idx])
    ax.add_patch(circle)
    ax.text(*center, s=f'{idx}', **textprops)

❺ zorders = [3, 2, 1]
❻ for idx, (center, zorder) in enumerate(zip(centers_right, zorders)):
    circle = Circle(xy=center, radius=radius, color=cpalette[idx],
                    zorder=zorder)
    ax.add_patch(circle)
    ax.text(*center, s=f'{idx}', **textprops)

❼ ax.set_xlim(left=-5.5, right=20.5)
ax.set_ylim(bottom=-4.5, top=5.5)

❽ ax.axis('equal')
ax.axis('off')

fig.savefig('charts/depth-sorting.png', bbox_inches='tight', dpi=600)
```

脚本 B.7 解释

❶ 定义一个定性调色板。
❷ 定义圆的位置和半径。
❸ 设置文本属性。
❹ 创建左侧的圆组，将它们添加到目标 Axes，并添加文本标签。请注意，没有向 `matplotlib.patches.Circle()` 传递 `zorder` 参数：我们接受默认顺序（最后生成的圆离观察者最近）。其他参数是：
- `xy=center, radius=radius` → 圆心的坐标和圆的半径
- `color=cpalette[idx]` → 填充颜色（从 ❶ 中定义的调色板中选择）

传递给 `Axes.text()` 的参数：
- `*center` → 文本的位置（与圆心居中对齐）
- `s=f'{idx}', **textprops` → 文本内容和格式属性

❺ 定义自定义深度排序。我们现在希望圆‘0’在前景，其次是圆‘1’和‘2’。
❻ 按照第 ❹ 点进行操作，但向 `matplotlib.patches.Circle()` 传递所需的 `zorder`。
❼ 设置 x 轴和 y 轴的限制。
❽ 关闭 x 轴和 y 轴的所有视觉组件。

## 附录 C
颜色

> 在新一天的黄色光芒中，万物向他回归

豪尔赫·路易斯·博尔赫斯，《南方》

### C.1 背景

颜色是进入眼睛的光线与人类视觉系统相互作用的结果。典型的人眼会对波长大约在380纳米到750纳米之间（即可见光谱）的光刺激产生反应。在眼睛内部，入射光通过视网膜上的光感受器转化为电信号。这类感受器有两种，即*视杆细胞*和*视锥细胞*，而正是视锥细胞负责颜色感知能力。原因是视锥细胞有三种类型：S型、M型和L型[9]，其敏感峰值分别位于420–440纳米、530–540纳米和560–580纳米（图C.1）。

由此可知，颜色可以通过三个坐标（三刺激值）的组合来确定，因此我们说人类视觉系统是*三变量*的。三色理论确实指出，任何颜色刺激都可以通过三种“原色”的加法混合来再现，前提是这三种原色中的任何一种都不能通过另外两种的加法混合得到[11]。因此，用**S**表示一个颜色刺激，用**P**₀、**P**₁和**P**₂表示原色，我们可以写成：

**S** = α**P**₀ + β**P**₁ + γ**P**₂ (C.1)

其中α、β和γ是三刺激值。因此，定义颜色就是选择一组合适的原色——一个颜色空间——并对于给定的刺激，确定标量因子α、β和γ，这些因子乘以各自的原色后与给定刺激相匹配。参数α、β和γ被称为在**P**₀、**P**₁和**P**₂定义的空间中的*颜色坐标*。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_215_0.png)

图C.1：S型、M型和L型视锥细胞的近似光谱敏感度。横轴表示波长[纳米]。来源：[10]，公共领域。完整复制

#### C.1.1 颜色空间

颜色空间可以是设备无关的或设备相关的。设备无关（也称为*色度*）空间使用标准原色，因此以绝对术语表达颜色。色度空间的例子包括CIE XYZ、CIE Lab、Adobe RGB和sRGB[12]。相比之下，设备相关的颜色空间基于用于捕获（例如相机）或再现（例如屏幕）颜色的设备的特性。因此，相同的颜色坐标在不同设备上会产生不同的结果。

### RGB颜色空间

RGB颜色空间将颜色表示为单位立方体中的点，原色红、绿、蓝分别位于立方体的三个角：(1, 0, 0)、(0, 1, 0)和(0, 0, 1)。因此，每个颜色坐标编码了给定颜色的红、绿、蓝分量（图C.2）。RGB颜色空间可以是设备相关的或设备无关的，这取决于原色是标准的还是设备特定的。例如，大多数现代相机允许将图像保存为原始RGB（设备相关），但也支持设备无关的空间，如Adobe RGB[14]和sRGB[15]。后者特别是Web的标准颜色空间，也是未明确标记为其他颜色空间或缺少嵌入颜色配置文件的图像的参考。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_216_0.png)

图C.2：RGB颜色空间。复制自[13, Fig. 1]，基于[Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)许可。从原始图像裁剪

### HSV颜色空间

HSV颜色空间最好描述为将RGB空间映射到人类更容易理解的维度的变换结果。如图C.3所示，这些维度是*色相(H)*、*饱和度(S)*和*明度(V)*。

色相是一个角度维度，编码颜色的纯色调。传统上，红色为0°，绿色为120°，蓝色为240°。将色相表示在一个圆圈上很方便，即*色相环*（图C.4）。

饱和度与混合到色相中的灰色量有关。其值在[0, 1]范围内，其中0表示灰色，1表示完全饱和（纯色）。高饱和度的颜色鲜艳明亮，而低饱和度的颜色则显得柔和、褪色（图C.5）。

明度（或亮度）描述颜色的亮度。与饱和度一样，其值在[0, 1]范围内，其中0表示漆黑。随着亮度增加，颜色显示出更多的色相和饱和度（图C.6）。

### C.2 在图表中使用颜色的指南

#### C.2.1 何时使用颜色

图表中的颜色可以服务于以下一个或多个目的[17, 18]：

1. 将对象与背景分离
2. 区分一个元素与另一个元素

![](img/fb3f980dd876ecdd28627fd7231b7ac1_217_0.png)

图C.3：HSV颜色空间。复制自[13, Fig. 1]，基于Attribution 4.0 International (CC BY 4.0)许可。从原始图像裁剪

![](img/fb3f980dd876ecdd28627fd7231b7ac1_217_1.png)

图C.4：HSV颜色空间的俯视图（色相环）。角度值编码颜色色调（色相），从红色（0°）开始逆时针方向正向测量。方框内的值（范围0到255）表示相应颜色的红、绿、蓝分量。基于[16, Fig. 2]，基于Attribution 4.0 International (CC BY 4.0)许可，略有修改复制

![](img/fb3f980dd876ecdd28627fd7231b7ac1_218_0.png)

增加饱和度 ($S$) $\rightarrow$

图C.5：饱和度与混合到色相中的白色量有关。饱和度越高，颜色看起来越鲜艳

![](img/fb3f980dd876ecdd28627fd7231b7ac1_218_1.png)

增加亮度 ($V$) $\rightarrow$

图C.6：明度描述颜色的亮度。明度越高，颜色看起来越亮

3. 突出属于同一组的元素之间的关系
4. 编码定量值

将对象与背景分离最好通过为所有上下文信息（例如轴、网格、标签和刻度）使用灰色阴影，为对象使用颜色来实现。特别是，对象的颜色应与背景形成足够的对比。

目标2-4通过为图表选择一组合适的颜色（即调色板）来实现。这将在C.3节中讨论。

#### C.2.2 何时不使用颜色

不建议将颜色用于C.2.1节中提到的目的以外的其他目的。特别是，最好在以下情况下不要使用颜色[17, 19]：

1. 当颜色与数据中的意义差异不对应时（例如，不要为无法分组的分类数据使用不同的颜色）
2. 在所有颜色不服务于特定沟通目标的情况下，例如，当颜色与黑白图表或基于二元调色板的图表相比没有带来附加值时

### C.3 调色板

调色板的设计依赖于色彩和谐规则，这些规则确保产生的颜色组合看起来赏心悦目。由于有许多用户友好的工具可以在几次点击内生成调色板（ColorBrewer[20]和Adobe Color wheel[21]只是其中一些例子），我们在此不深入探讨色彩和谐理论。感兴趣的读者可以在参考文献[22, 23]中找到详细信息和技术细节。此外，除了通过上述工具生成调色板外，总是可以从许多预定义的目录中“现成”选择一个[24–26]。

为了更好地理解图形通信中的调色板，特别是在数据可视化中，方便的做法是将它们分为三大类[27]：*顺序*、*发散*和*定性*（或*分类*）。

#### C.3.1 顺序调色板

顺序调色板最适合有序变量，特别是当我们想要强调量表上两个极端点之间的梯度时。这种方案使用浅色、低饱和度的颜色表示低值，使用深色、高饱和度的颜色表示高数据值（但在某些情况下也可以反过来，例如测深数据[28]）。色相通常保持大致恒定（单色调色板）或略有变化（多色调色板）。示例如图C.7所示。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_219_0.png)

#### C.3.2 发散调色板

发散调色板推荐用于双端有序变量，即存在一个参考中点（零点）将量表分成两个有意义的子集，一个在零点之上，另一个在零点之下。在这种调色板中，颜色

#### C.3.3 定性调色板

定性调色板适用于分类数据。它们可用于区分不同的数据点，和/或在所有颜色表示类别而非数量的情况下突出显示组/类别[28]。在这种调色板中，色相的差异编码了数据的差异，构成调色板的颜色的色相在色轮上大致均匀分布，以近似和谐方案（图 C.9）。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_220_1.png)

图 C.9：两种分类调色板

### C.4 在 Matplotlib 中指定颜色

Matplotlib 的颜色系统基于 RGB 颜色模型。颜色可以通过多种方式指定，如下所述，除非另有说明，否则假定值是在 sRGB 空间中给出的。

- 通过一个由三个浮点数组成的元组，分别表示红色、绿色和蓝色的级别，取值范围在 [0, 1] 区间内，例如：
  - `(0.961, 0.451, 0.157)`
  - `(1.000, 0.913, 0.627)`
- 通过一个不区分大小写的十六进制字符串，以井号（'#'）开头，其中从左到右的第1、第2和第3对数字分别以十六进制格式表示红色、绿色和蓝色的级别。值范围从 00 (0) 到 FF (255)，例如：
  - `'#A1C298'`
  - `'#FA7070'`
- 通过某些基本颜色的名称或对应的单字符简写，例如：
  - `'cyan'` 或 `'c'`
  - `'magenta'` 或 `'m'`
- 通过 X11 颜色命名系统 [29] 中定义的不区分大小写的名称，例如：
  - `'lightblue'`
  - `'goldenrod'`
- 通过 xkcd 颜色调查 [30] 中定义的不区分大小写的名称，并以 'xkcd:' 前缀开头，例如：
  - `'xkcd:salmon'`
  - `'xkcd:puke green'`
- 通过 Tableau 的 T10 调色板中定义的不区分大小写的名称，并以 'tab:' 前缀开头，例如：
  - `'tab:pink'`
  - `'tab:olive'`
- 通过一个形式为 'Cn' 的字符串，其中 n 表示 Matplotlib 默认属性循环（rcParams['axes.prop_cycle']）中的颜色索引，例如：
  - `'C0'`
  - `'C1'`

#### C.4.1 透明度

图形对象的透明度行为由一个称为 alpha ($\alpha$) 值的参数控制。当两个图形对象重叠时，重叠区域中一个像素的颜色是两个对象颜色的线性组合，混合程度由 $\alpha$ 调节（有关详细信息和公式，另见 [31, Sect. 17.6]）。$\alpha$ 的值范围在 0 到 1 之间，0 表示完全透明，1 表示不透明，即不透明对象。

Matplotlib 的 $\alpha$ 默认值为 1.0，因此除非另有说明，所有图形对象天生就是不透明的。这意味着，如果我们在另一个对象上绘制一个对象，前者将在重叠区域覆盖后者（另见第 B.3 节），例如图 C.10（左）所示。通过减小 $\alpha$，我们使前景色块更加透明，如图 C.10（中和右）所示。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_222_0.png)

图 C.10：透明度（脚本 C.1）

脚本 C.1 解释了如何生成图 C.10 中所示的色块，以及如何通过更改 $\alpha$ 的值来修改它们的透明度属性。请记住，如果需要，可以通过 zorder 参数修改对象的绘制顺序（另见第 B.3 节）。

```python
"""transparency.py"""
import matplotlib.pyplot as plt
from matplotlib.patches import Rectangle

fig, ax = plt.subplots(nrows=1, ncols=1, figsize=(8,2.5))

cpalette = {'Foreground': '#d97859', 'Background': '#0f8f6f'}

ax.add_patch(Rectangle(xy=(0, 1), width=4, height=4,
                       facecolor=cpalette['Background'], edgecolor='dimgrey'))
ax.add_patch(Rectangle(xy=(1, 0), width=4, height=4,
                       facecolor=cpalette['Foreground'], edgecolor='dimgrey',
                       alpha=1.0))
ax.text(x=2.5, y=-1.0, s='No transparency (\u03B1 = 1.0)',
        horizontalalignment='center', fontsize='14')

alpha = 0.8
ax.add_patch(Rectangle(xy=(7, 1), width=4, height=4,
                     facecolor=cpalette['Background'], edgecolor='dimgrey'))
ax.add_patch(Rectangle(xy=(8, 0), width=4, height=4,
                     facecolor=cpalette['Foreground'], edgecolor='dimgrey',
                     alpha=alpha))
ax.text(x=9.5, y=-1.0, s=f'\u03B1 = {alpha:2.1f}',
        horizontalalignment='center', fontsize='14')

alpha = 0.6
ax.add_patch(Rectangle(xy=(14, 1), width=4, height=4,
                     facecolor=cpalette['Background'], edgecolor='dimgrey'))
ax.add_patch(Rectangle(xy=(15, 0), width=4, height=4,
                     facecolor=cpalette['Foreground'], edgecolor='dimgrey',
                     alpha=alpha))
ax.text(x=16.5, y=-1.0, s=f'\u03B1 = {alpha:2.1f}',
        horizontalalignment='center', fontsize='14')

ax.set_xlim(left=0, right=21)
ax.set_ylim(bottom=0, top=6)

ax.axis('equal')
ax.axis('off')

fig.savefig('charts/transparency.png', bbox_inches='tight', dpi=600)
```

### 脚本 C.1 解释

1. 定义前景和背景对象的颜色。
2. 创建两个部分重叠的非透明方形色块。使用 matplotlib.patches.Rectangle() 创建色块，并使用 Axes.add_patch() 将它们添加到当前 Axes。传递给 matplotlib.patches.Rectangle() 的参数：
   - xy=(0, 1) → 左下角顶点的坐标
   - width=4, height=4 → 宽度和高度
   - facecolor=cmap['Background'] → 填充颜色
   - edgecolor='dimgrey' → 边缘颜色
3. 添加一个显示 α 值的文本标签。
4-5. 按照第 2-3 点的步骤进行，但为前景色块使用不同的透明度值。
6. 调整 x 轴和 y 轴的限制以容纳所有色块。
7. 设置等轴纵横比并隐藏 x 轴和 y 轴的所有视觉组件。

## 附录 D：大地测量学与制图学笔记

在本附录中，我们回顾一些与表示地球表面点（大地测量学）及其在平面上投影（制图学）相关的基本概念。本主题以入门级别进行讲解，此处介绍的材料旨在作为第 10 章讨论的空间数据可视化的入门。感兴趣的读者可以在参考文献 [32, 33] 中找到有关该主题的更多详细信息。

### D.1 1984年世界大地坐标系（WGS 84）

在地球表面定位一个点需要定义一个合适的三维参考系统，即一个*大地*坐标系。从 20 世纪 50 年代开始，人们提出了各种适用于全球的统一大地坐标系。其中，1984年世界大地坐标系（WGS 84 [34]）已成为包括制图、导航和定位系统（GPS）在内的许多应用的世界标准。WGS 84 定义了一个固定于地球的全球参考框架和一个地球模型（图 D.1）。

参考框架的原点是地球的质心，坐标轴定义如下：

- $Z$ 轴是国际时间局（BIH，法国巴黎）确定的用于极移的常规地球极点（CTP）方向。
- $X$ 轴是 WGS 84 参考子午面（也称为本初子午线或格林尼治子午线，同样由 BIH 定义）与 CTP 赤道平面的交线。
- $Y$ 轴的定义是为了构成一个右手、地心、正交坐标系。

WGS 84 的地球模型将地球近似为一个椭球体，其半长轴（在 $XY$ 平面上）长度为 6378137.0 米，半短轴（沿 $Z$ 轴）长度为 6356752.314245 米。

## D.1 WGS 84 参考框架

地球表面上的一个点由三个坐标唯一确定：纬度、经度和高度。纬度和经度（在图 D.2 中分别为 $\phi$ 和 $\lambda$）是以度为单位表示的角度。

纬度度数衡量的是相对于 $XY$ 平面（或等效地，赤道）以北或以南的距离。例如，$30^\circ\text{N}$（或 $30^\circ$）表示赤道以北 $30^\circ$ 的一个点，$20^\circ\text{S}$（或 $-20^\circ$）表示赤道以南 $20^\circ$ 的一个点。经度度数表示相对于 $XZ$ 平面（或等效地，本初子午线）以东或以西的距离。因此，50°E（或 50°）表示本初子午线以东 50° 的一个点，45°W（或 −45°）表示其以西 45° 的一个点。

### D.2 地图投影

地图投影是将地球表面表示在平面上的过程。地球表面上点的位置，最初在给定的大地测量参考系统（例如 WGS 84）中表示为纬度、经度和高度，经过投影后转换为平面上的坐标。如前一节所述，地球表面可以近似为一个椭球体，这是一个不可展曲面。¹ 因此，任何在平面上的投影都不可避免地会在长度、面积和角度上引入变形。

投影通常根据以下标准进行分类 [33, 38]：(a) 投影所在的曲面类型（第 D.2.1 节）和 (b) 投影所保持的几何性质（第 D.2.2 节）。

#### D.2.1 投影类型

将一个点 **P** 从中心 **C** 投影到曲面 *S* 上，包括绘制直线 $\overrightarrow{\mathbf{CP}}$ 并确定其与 *S* 的交点（图 D.3）。得到的点 **P**′ 就是 **P** 在中心为 **C** 时在 *S* 上的投影。*S* 的常见选择是平面或某些可展曲面，通常是圆锥或圆柱。当使用这种可展曲面时，投影分两步进行，圆锥或圆柱充当*辅助*曲面，随后被展开成平面（图 D.4）。

根据投影曲面 *S* 的类型，投影可分为*平面*、*圆柱*或*圆锥*投影（图 D.4）。投影中心可以是地球中心——当 $S$ 是圆柱或圆锥时通常是这种选择——或者，当 $S$ 是平面时，可以是地球表面上的一个点或距离地球无限远的一个点。通过图 D.3 所示过程且未做进一步修改获得的投影称为*纯*投影。然而，投影通常会经过进一步的数学修改，赋予它们一些理想的特性，如下一节所述。在这种情况下，投影被称为*修正*投影。

¹ 如果一个曲面可以变形为保持长度的平面形状，则称其为*可展*曲面 [37]。

#### D.2.2 投影的性质

我们已经注意到，将地球表面投影到平面上不可避免地会带来一定程度的变形。从实际角度来看，最相关的变形涉及角度、面积和距离。地图投影可以根据保留了这些特征中的哪一个来进行分类。

#### 等积地图

如果一张地图保持了面积之间的比例，我们称其为*等积*（或*面积等积*）地图。这意味着，例如，如果一个国家的面积是另一个国家的两倍，那么这个 2:1 的比例也会反映在地图上。图 D.5 显示了一种面积等积的修正圆柱投影。

#### 等角地图

如果一张地图保持了角度，则称其为*等角*地图。在等角地图上，地球表面上以某个角度相交的任何两条曲线（例如，一条纬线和一条经线）在投影上也会以相同的角度相交。因此，在等角地图的每个点上，基本方向总是相隔 90°。

图 D.6 显示了一张经典的等角地图：墨卡托投影。以其发明者（杰拉杜斯·墨卡托，1512–1594）命名，这种修正的圆柱投影广泛用于导航，因为它允许通过在地图上绘制直线（*等角航线*）来确定罗盘方位。请注意，墨卡托投影显著夸大了远离赤道的面积（与图 D.5 中的面积等积投影进行比较）。

#### 等距地图

*等距*地图保持了长度之间的比例。这一特性无法在整个地球表面上保持，但可以在 (a) 沿一条或多条平行线（*标准线*）或 (b) 从一个或两个点（*标准点*）的所有方向上保持。例如，图 D.5 和 D.6 中的地图沿赤道是等距的，而图 D.7 所示的北极方位投影则保持了从中心（北极）辐射出的所有直线上的距离（直到一个比例因子）。

#### 折衷地图

可以有等角或等积地图，但不能同时既是等角又是等积的地图。折衷地图试图在面积变形和角度变形之间取得平衡，总体目标是实现视觉上令人愉悦的表示。罗宾逊投影（图 D.8）是最受欢迎的此类地图之一。面积变形量随纬度增加，但在赤道 ±45° 范围内相当适中；角度变形在中心附近较低，向边缘逐渐增大。

### D.3 GIS 数据模型

地理信息系统（GIS）有两种主要的数据表示模型：*栅格*和*矢量*。第一种将空间数据编码为大小和形状相等（通常是正方形）的单元格网格。属于此类别的系统也称为*基于网格*的系统，在概念上等同于栅格图像。栅格数据模型在这里不是特别相关；因此我们将不再进一步讨论。

相比之下，矢量数据模型是第 10 章介绍的数据可视化方法的核心。矢量 GIS 使用几何图元（如点、线和多边形）来编码空间数据。这里特别相关的图元是点、多边形和多面体。ESRI shapefile 技术描述 [39] 将前两者定义如下。

- 点：由一对 *x*、*y* 坐标定义的几何元素
- 多边形：一个或多个环的集合，其中环是由四个或更多点组成的连接序列，形成一个封闭的、不自相交的环

请注意，一个多边形可以包含一个或多个环。总有一个环定义外部边界，可以有一个或多个内部环表示孔洞。点的顺序指示了环的哪部分是外部或内部。多边形内部的邻域总是在观察者沿着多边形边界按顶点顺序行进时的右侧；因此，外部环的顶点总是顺时针顺序，而内部环的顶点是逆时针顺序。

多要素是一个具有多个部分但被定义为一个要素的地点或事物的数字表示，因为它引用了一组属性 [40]。特别是，多面体是一个要素为多边形的多要素。多边形的实例可用于表示连接的区域（有或没有孔洞），例如国家、地区和省界。相比之下，多面体允许多个不相交区域的集合表示，例如国家边界，其中该国的部分地区在地理上与大陆分离海洋（岛屿）或被异国领土包围（飞地/外飞地）。图 D.9 也解释了 Polygon 和 MultiPolygon 之间的区别。

![](img/fb3f980dd876ecdd28627fd7231b7ac1_231_0.png)

图 D.9：Polygon 和 MultiPolygon。从左到右：具有一个外环的 Polygon；具有一个外环和一个内环的 Polygon；由两个 Polygon 元素组成的 MultiPolygon

#### D.3.1 存储地理空间数据

地理空间数据可以使用不同的文件格式存储，例如 ESRI Shapefile（.shp、.shx 和 .dbf）和 GeoJSON（.json）。Python 包 GeoPandas 可以读取这两种格式以及其他多种格式。

例如，数据列表 D.1 报告了某些欧洲国家行政边界的几何形状。原始 shapefile（.shp）被读取并通过 GeoPandas [41] 转换为 Pandas 数据框（另见脚本 D.1）。请注意，每个国家的形状被编码为 Polygon 或 MultiPolygon，具体取决于相应领土是否相连。例如，观察丹麦、英国和意大利等拥有岛屿的国家，它们被表示为 MultiPolygon，而那些没有岛屿或岛屿小于数据可用分辨率的国家，例如阿尔巴尼亚、安道尔、奥地利和卢森堡，则被表示为 Polygon。

### D.4 使用 Python 和 GeoPandas 生成地图

Python 为处理空间数据提供了良好的支持。特别是 GeoPandas [41]，它是一个开源项目，使得处理地理空间数据相对容易。作为一个简单的示例，我们将展示如何使用 Python 和 GeoPandas 生成欧洲行政边界地图（图 D.10）。

脚本 D.1 中提出的解决方案涉及以下步骤：定义视口边界 ❶，获取欧洲国家的三字符国家代码（数据列表 D.2，❷），检索相应的 Polygon 或 MultiPolygon（数据列表 D.1，❸），设置投影类型 ❹，裁剪到视口 ❺，以及绘图 ❻。

数据列表 D.1：欧洲行政边界。字段说明：iso3 = 字母、三字符（“alpha-3”）国家代码，定义见 [42]，geometry = 国家边界的形状数据（Polygon 或 MultiPolygon）。坐标采用 WGS 84。来源：[43]。包含根据开放政府许可证 v3.0 许可的公共部门信息。

```
iso3, geometry
ALB,POLYGON((20.07142 42.56091, 20.10208 42.53347...
AND,POLYGON((1.72361 42.50944, 1.71889 42.50305, ...
AUT,POLYGON((16.94618 48.61907, 16.94333 48.57333...
...
DNK,MULTIPOLYGON(((11.51389 54.82972, 11.56444 54...
...
GBR,MULTIPOLYGON(((-1.05972 50.68749, -1.16833 50...
ITA,MULTIPOLYGON(((15.52889 38.13694, 15.50361 38...
...
LUX,POLYGON((6.36217 49.45939, 6.32833 49.46916, ...
...
```

### 欧洲行政边界

来源：OpenDataSoft，墨卡托投影（ESRI:53004）

![](img/fb3f980dd876ecdd28627fd7231b7ac1_232_0.png)

图 D.10：脚本 D.1 的输出：欧洲行政边界地图

数据列表 D.2：国家代码和洲。字段说明见数据列表 D.1。来源：[44]，公共领域。洲由作者添加。

```
country,iso3,continent
Afghanistan,AFG,Asia
...
Albania,ALB,Europe
Algeria,DZA,Africa
...
Honduras,HND,America
...
```

### 脚本 D.1：欧洲行政边界（图 D.10）

```python
"""europe_administrative_boundaries.py"""
import geopandas as gpd
from shapely.geometry import Polygon
import matplotlib.pyplot as plt
import pandas as pd
from mpl_ornaments.titles import set_title_and_subtitle

fig, ax = plt.subplots(nrows=1, ncols=1)

bounds = Polygon(shell=[sw := (-25,30), nw := (-25,72), ne := (60,72),
                        se := (60,30)])

iso_country_codes = pd.read_csv(
    'data/iso-country-codes-with-continents.csv', comment='#')
iso_country_codes_eur = iso_country_codes[
    iso_country_codes['continent'] == 'Europe']['iso3']

gdata = gpd.read_file(f'data/world-administrative-boundaries/'
                       f'world-administrative-boundaries.shp')
gdata = gdata[gdata['iso3'].isin(iso_country_codes_eur)]

gdata = gdata.clip(mask=bounds)

gdata = gdata.to_crs("ESRI:53004")

gdata.plot(ax=ax, color='lightgrey', edgecolor='black', linewidth=0.3)

ax.axis('off')

title = 'Europe administrative boundaries'
subtitle = f'Source: OpenDataSoft, Mercator projection (ESRI:53004)'
set_title_and_subtitle(fig=fig, title=title, subtitle=subtitle,
                       alignment='left', h_offset=80)
fig.savefig('charts/europe-administrative-boundaries.png',
            bbox_inches='tight', dpi=600)
```

### 脚本 D.1 解释

1.  创建一个矩形 Polygon 作为地图视口（参见点 ❹）。顶点通过 shell 参数传递；sw、nw、ne 和 se 分别是视口的西南、西北、东北和东南顶点。坐标采用（经度，纬度）对。
2.  读取世界 ISO 国家代码，并按洲（欧洲）筛选以获取欧洲国家代码（iso_country_codes_eur）。
3.  加载世界行政边界，并按欧洲国家代码筛选。
4.  裁剪到视口。
5.  将投影类型设置为 'ESRI:53004'（墨卡托投影）。
6.  绘制地图。参数：
    -   ax=ax → 目标坐标轴
    -   color='lightgrey' → 填充颜色
    -   edgecolor='black' → 边框颜色
    -   linewidth=0.3 → 边框宽度
7.  关闭 x 轴和 y 轴。

## 参考文献

1.  Bland M (2015) An introduction to medical statistics, 4th edn. Oxford University Press, Oxford
2.  Overholser BR, Sowinski KM (2008) Biostatistics primer: part 2. Nutrition Clin Practice 23:76–84
3.  Akoglu H (2018) User’s guide to correlation coefficients. Turkish J Emerg Med 18:91–93
4.  Hinkle DE, Wiersma W, Jurs SG (2003) Applied statistics for the behavioral sciences, 5th edn. Houghton Mifflin, Boston
5.  Mukaka MM (2012) Statistics corner: a guide to appropriate use of correlation coefficient in medical research. Malawi Med J 24:69–71
6.  Matplotlib 3.6.3 documentation. Available online at https://matplotlib.org/stable/index.html. Accessed 10 Feb 2023
7.  Landup D (2021) Data visualization in Python with Pandas and Matplotlib. StackAbuse
8.  Schwabish J (2021) Better data visualizations. A guide for scholars, researchers and wonks. Columbia University Press, New York
9.  Mueller HFO (2013) Chapter 9—Daylighting. In: Sayigh A (ed) Sustainability, energy and architecture. Academic Press, Boston, pp 227–255
10. Rudjak-Gould B (2009) The Stockman & Sharpe (2000) cone fundamentals, plotted against the most accurate sRGB spectrum I could manage. https://commons.wikimedia.org/wiki/File:Cone-fundamentalswith-srgb-spectrum.png. Accessed 5 Dec 2023
11. Wyszecki G, Stiles WS (1982) Color science. Concepts and methods, quantitative data and formulae, 2nd edn. Wiley-Interscience, New York
12. Kang HR (2006) Computational color technology. SPIE Press, Bellingham
13. Chen R, Wang M, Lai Y (2020) Analysis of the role and robustness of artificial intelligence in commodity image recognition under deep learning neural network. PLoS ONE 15:e0235783
14. Adobe Systems, Inc. (1998) Adobe RGB. https://www.adobe.com/digitalimag/adobergb.html. Accessed 16 Sep 2022
15. Stokes M, Anderson M, Chandrasekar S, Motta R (1996) A standard default color space for the Internet—sRGB. Tech. rep. https://www.w3.org/Graphics/Color/sRGB.html. Accessed 7 Dec 2023. The World Wide Web Consortium (W3C)
16. Kim MT, Byung WK (2022) DeepCCB-OCC: deep learning-driven complementary color barcode-based optical camera communications. Appl Sci 12:11239
17. Stone M (2022) Choosing colors for data visualization. Perceptual Edge 2006 Jan. https://www.perceptualedge.com/articles/beye/choosing_colors.pdf. Accessed 27 Sep 2022
18. Few S (2022) Practical rules for using color in charts. Perceptual Edge 2008 Feb. https://www.perceptualedge.com/articles/visual_business_intelligence/rules_for_using_color.pdf. Accessed 27 Sep 2022
19. Office for National Statistics (ONS) (2023) Using colours. Resources and guidance on how best to use colour when visualising data and advice on accessibility. at https://style.ons.gov.uk/category/data-visualisation/using-colours/. Accessed 26 Feb 2023
20. Brewer CA, Harrower M (2023) ColorBrewer: color advice for maps. V2.0. https://colorbrewer2.org. Accessed 23 Feb 2023
21. Adobe Inc. (2023) Adobe Color: color wheel, a color palette generator. https://color.adobe.com/create/color-wheel. Accessed 23 Feb 2023
22. Sawahata L (1999) Color harmony workbook: a workbook and guide to creative color combinations. Rockport Publishers, Gloucester
23. Westland S, Laycock K, Cheung V, Henry P, Mahyar F (2007) Colour harmony. Colour: Design & Creativity 1:1–15
24. Migliaccio R (2022) Colori. La guida completa. Antonio Vallardi Editore, Milan
25. Bianchi F (2023) Coolors: trending color palettes. https://coolors.co/palettes/trending. Accessed 23 Feb 2023
26. The most popular color palettes of 2023—Color Hunt. https://colorhunt.co/palettes/popular. Accessed 23 Feb 2023
27. Brewer CA (1999) Color use guidelines for data representation. In: Proceedings of the Section on Statistical Graphics. American Statistical Association, Baltimore, pp 55–60
28. Blackwell RE, Harvey R, Queste BY, Fielding S (2020) Colour maps for fisheries acoustic echograms. ICES J Marine Sci 77:826–834
29. Tveten J (2023) “Tomato” versus “#FF6347”—the tragicomic history of CSS color names. Ars Technica 2015 Nov. https://arstechnica.com/information-technology/2015/10/tomato-versus-ff6347-the-tragicomic-history-of-css-color-names/. Accessed on 5 Dec 2023
30. Randall (2010) Color Name Survey. xkcd—The blag of the webcomic. https://blog.xkcd.com/2010/03/01/color-name-survey/. Accessed 5 Dec 2023
31. Foley JD, van Dam A, Feiner SK, Hughes JF (1999) Computer graphics principles and practice. Second edition in C. Pearson Education, Singapore
32. Robinson AH, Morrison JL, Muehrcke PC, Kimerling JA, Guptill SC (1995) Elements of cartography, 6th edn. John Wiley & Sons, New York

## 索引

A
- 聚合，81
- 变形地图，151
- 分配，34–36
- 面积图，75，76
  - 多系列，77

B
- 条形图，7，8，10，67，175
  - 分组（*参见* 配对条形图）
  - 水平，19
  - 多系列，16
  - 配对，11
  - 堆叠，14，40
  - 垂直，7
- 分箱，67，71，144
  - 非均匀，67
  - 均匀，69
- Bokeh，ix
- 箱线图，*参见* 箱形图
- 箱形图，81，85，87–89
  - 铰链，85
  - 须线，85，86
- 气泡图，124

C
- Cairo, Alberto，119
- 统计地图，141，151，153，154
- 弦图，91
  - 有向，91–93
  - 无向，91，95
- 分级统计图，141，143–148
- 聚类，34，37，107，115，117，133
- 杂乱，12
- 代码片段，viii，ix
- 颜色，213
  - 亮度（*参见* 颜色，明度）
  - 坐标，213，214
  - 和谐，218，219
  - 色相，215
  - 原色，213
  - 饱和度，215
  - 明度，215
  - 何时不使用，217
  - 何时使用，215
  - X11 命名系统，220
  - xkcd 调查，220
- 色条，37，131，133，138，147，148，154
- 调色板，77，79，217，218
  - 二元，64，74，169
  - 发散，45，218
  - 多色相，218
  - 定性，18，23，34，36，39，48，95，100，104，162，172，180，210，219
  - 顺序，132，137，139，144，147，148，154，218
  - 单色相，218
- 色彩空间，214
  - 设备相关，214
  - 设备无关，214
  - HSV，215
  - RGB，214，220
- 组合箱线图与条带图，87
- 组合箱线图与小提琴图，89，90
- 置信区间，110，112，198
- 相关性，108，110，196
  - 负相关，196
  - 正相关，196
- 相关系数，196
  - 皮尔逊，108，110，119，121，196
  - 定性解释，197
  - 斯皮尔曼，108，110，196
- 计数，4

## D
- 数据，3
  - 双变量，107
  - 地理空间，141
  - 数据中的模式，114，133，135，137
  - 数据中的感知偏差，145
  - 三变量，123，133
- 数据列表，viii
- 恐龙数据集，119
- 深度排序，162，209，211
  - z轴顺序，209
- 维度，4
- 点图，*参见* 点状图
- 点状图，70
- 点图，*参见* 点状图
- 环形图，31，32

## E
- 环境系统研究所（ESRI），227
  - shapefile，229，230
  - MultiFeature，229
  - MultiPolygon，229，230
  - Point，229
  - Polygon，229，230
  - 环与顶点顺序，229
- 赤道，223，224
- 探索性数据分析，107

## F
- Fitzmaurice, George，119
- 离群值，*参见* 异常值
- 流程图，167，168，170，171
  - 数据流程图，167
  - 线条符号，167
  - 过程符号，167
  - 程序流程图，167
  - 系统流程图，167
- 频率分布，67，75，81
  - 正态，77，79
  - 标准正态，75
  - χ²，75，77

## G
- 甘特图，175，176，178，183
  - 活动/任务，175，176，178，187
  - 活动/任务间的依赖关系，175
  - 阶段，175，176，178
  - 不确定性，175
- Gantt, Henry L.，175
- 大地测量系统，223
  - WGS 84，223，225
- 地理信息系统（GIS），229
- GeoJSON，230
- GeoPandas，149，230
- Geoplot，152
- 图，91
  - 有向，97
  - 有向无环，97，183
- 图形传达，vii，x
- 网格线，83
- 网格图，*参见* 华夫饼图

## H
- 热力图，34，36，123，133–135，138，139
- 六边形分箱图，*参见* 六边形网格图
- 六边形网格图，141，145，146
- 直方图，67，75
  - 分箱，67
  - 边界，67
  - 归一化，67
- 直方图与直方图图，67
- 直方图图，67，68
  - 水平，74
- HoloViz，ix
- 水平条形图，20
- HTML，100
- 人类视觉系统（HVS），213
- 百分比堆叠条形图，40
  - 发散型，42，43

## I
- 图像分辨率，9
- 插图，116，119，204
- 四分位距，86
- 孤立点，195

## J
- JavaScript，x
- 抖动，81，84

## L
- 纬度，224，225
- 格网，123，124，133
- 格网气泡图，123，130，131
- 李克特量表，43，45
- 折线图，53，55
  - 分裂，58
- 线图，75，107
  - *另见* 折线图
- 经度，224，225

## M
- 地图投影，148，153，225
  - 等面积，227
  - 辅助曲面，225
  - 折衷，228
  - 等角，227，228
  - 圆锥，225
  - 圆柱，225，227
  - 等距，228
  - 等积，226，228
  - 墨卡托，144，148，227，233
  - 修正，226，227
  - 平面，225
  - 投影操作，225
  - 纯粹，226
  - 等角航线，227
  - 罗宾逊，228
  - 标准线，228
  - 标准点，228
- Martelli, Alex，ix
- Matejka, Justin，119
- MATLAB，x，199
- Matplotlib，viii，ix，9，15，19，26，31，41，44，54，56，60，63，69–71，73–75，77，93，98，109，112，116，159，162，175，177，178，184，191，199，205，206，209，220，221
  - Artist，199
  - Axes，199–206，208–210
  - Figure，199–203，205，206，208，209
  - 函数式与面向对象接口，199
- 矩阵气泡图，*参见* 格网气泡图
- Matthes, Eric，ix
- 测量，4
- 度量，4
- 中位数，85
- Microsoft Excel，x
- 多系列折线图，56
- 多系列条形图，17

## N
- NumPy，viii，70，71，144，202

## O
- Orange，x
- 顺序，107
  - 偏序，4，195
  - 全序，4，196
- 原点，x
- 异常值，85，86，133，135

## P
- 打包气泡图，21
- 配对条形图，12
- Pandas，viii
- PERT图，183
  - 弧上活动，98，183，187
  - 节点上活动，183，184，187
  - 虚活动，187，188，191
- 饼图，25，27，28，46
  - 扇区，25，28，29，31，40
  - 虚拟，33
  - 分离，30，31
- Playfair, William，25
- Plotly，ix，98，100
- 人口金字塔，72
- 本初子午线，223，225
- 编程语言
  - 过程式与面向对象，x
  - 排名，ix
- 比例符号地图，141，148，151
- 比例，25
  - 嵌套，46
- 伪图
  - 有向，91
  - 无向，91
- 金字塔图，*参见* 金字塔图
- 金字塔图，72
- Python，viii–x，152
  - 替代方案，x

## Q
- 四分位数，85，89
  - 四分位距，85

## R
- R，x，120
- Ramalho, Luciano，ix
- Real Python，ix
- 冗余编码，115，130，148，152
- 回归，110，112

## S
- 桑基图，91，97，98
  - 多对多，98，101，102
  - 一对多，98
- Sankey, Matthew H.，97
- 散点气泡图，123–125，128，130，148
- 散点图，70，107，109，110，112–117，119
  - 矩阵，112
- Schemdraw，168，171，184
- 脚本，viii，ix
- Seaborn，ix，35，81，83，84，86–89，110，112，115，131，132，136，149
- 半环形图，32，33
- 集合，195
  - 离散，195
  - 集合的划分，67，195
- 斜率图，53，60

## V

曲面

变量

- 可展曲面，225
- 二元变量，3
- 不可展曲面，225
- 分类变量，3
- 连续变量，4，67
- 因变量，53，60，107
- 离散变量，4，67
- 自变量，53，60，107
- 数值变量，67
- 有序变量，4
- 变量类型，vii，3

## T

数据透视表，x，220

平铺，46

时间轴，159，160

- 基线，160
- 基线项目符号，160
- 基线延伸线，160
- 水平时间轴，159
- 茎线，160
- 垂直时间轴，159

时间序列，53，60

拓扑空间，195

透明度，77，88，104，127，151，221

## W

华夫饼图，34，35

- 多层华夫饼图，37，38

须线，85

小多图，17，38，58，112，119

Alpha通道，77，79，221

意大利面图，58

树状图，46

方形饼图，*参见* 华夫饼图

- 单层树状图，46
- 双层树状图，48，49

堆叠条形图，15

条带图，81，83，84，87，88

趋势，56，60，63

子图，9，17–19，39，58，59，112，114，119，121，122，199，206，207，209

蜂群图，81，84，88

垂直时间轴，163

小提琴图，81，88，89