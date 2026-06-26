# Python 数据分析：Pandas 实用指南（第2版）








## **关于本电子书**

ePUB是一种开放的、行业标准的电子书格式。然而，不同阅读设备和应用程序对ePUB及其众多功能的支持程度各不相同。请使用您的设备或应用程序设置来自定义显示效果。通常可以自定义的设置包括字体、字号、单栏或双栏、横屏或竖屏模式，以及可点击或轻触放大的图片。有关阅读设备或应用程序的设置和功能的更多信息，请访问设备制造商的网站。

许多书名包含编程代码或配置示例。为了优化这些元素的显示效果，请以单栏、横屏模式查看电子书，并将字号调整为最小设置。除了以可重排文本格式呈现代码和配置外，我们还包含了模拟印刷书籍呈现效果的代码图片；因此，在可重排格式可能影响代码清单显示的地方，您会看到一个“点击此处查看代码图片”链接。点击该链接可查看与印刷品保真度一致的代码图片。要返回到之前查看的页面，请点击设备或应用程序上的“返回”按钮。




































































































































































































































































































































































































































帮助处理书籍后勤的人员：Mary Roth和Debra Williams Cauley负责书籍制作，Cody Huddleston和Gloria W负责文字编辑。
所有给我机会教授你们并磨练如何呈现材料的学生们。
Quarto科学和技术出版系统的创建者、维护者和贡献者，他们创建了一个工具，使本书更易于维护。²
2. Quarto: https://quarto.org/docs/books
最后，感谢我的朋友和家人，他们帮助我度过了研究生阶段，并在书籍写作过程中提供了反馈。
## 第一版致谢
**数据科学导论：** 为本书铺平道路的三个人是我在哥伦比亚大学“数据科学导论”课程的讲师——Rachel Schutt、Kayur Patel和Jared Lander。没有他们，我甚至不知道“数据科学”这个术语是什么意思。我通过他们的讲座和实验室学到了很多关于这个领域的知识；我今天所知道和所做的一切都可以追溯到这门课。讲师只是学习过程的一部分。我的学习小组里的人，我们一起摸索完成作业，并将技能应用于总结科学文章的最终项目，使学习材料和通过课程成为可能。他们是Niels Bantilan、Thomas Vo、Vivian Peng和Sabrina Cheng（如图所示）。也许不足为奇的是，他们也帮助我完成了硕士课程（稍后详述）。
![](img/40fbfad1997b6b2e34eabc47ea9ee547_40_0.png)
*Vivian Peng为我们的项目小组绘制的午夜涂鸦之一。顶部是我们的项目负责人Niels；中间一排是Thomas、我和Sabrina；底部是Vivian。*
**Software-Carpentry：** 作为“数据科学导论”课程的一部分，我参加了一个Software-Carpentry研讨会，在那里我第一次接触到了Pandas。我的第一位讲师是Justin Ely和David Warde-Farley。从那时起，我就一直参与这个社区，这要感谢Greg Wilson，我仍然记得我帮助教授的第一堂课，由Aron Ahmadia和Randal S. Olson主讲。从那时起我教授的许多研讨会，以及我遇到的同行讲师，给了我掌握我今天所知道和实践的知识和技能的机会，并将其传播给新的学习者，这最终汇聚成了这本书。
Software-Carpentry还向我介绍了NumFOCUS、PyData和Scientific Python社区，我所有的（Python）英雄都在那里。这里无法一一列举。我与R世界的联系全都要感谢Jared Lander。
**哥伦比亚大学梅尔曼公共卫生学院：** 我的本科学习小组在我的硕士课程期间演变成了一群终身的朋友。这个小组的成员帮助我度过了课程的第一学期，该学期首次教授流行病学和生物统计学。我在这个项目中学到的知识后来转化为了我对机器学习的了解。感谢Karen Lin、Sally Cheung、Grace Lee、Wai Yee (Krystal) Khine、Ashley Harper和Jacquie Cheung。再次感谢我以前的学习小组成员：Niels Bantilan、Thomas Vo和Sabrina Cheng。
感谢我的讲师Katherine Keyes和Martina Pavlicova，分别是流行病学和生物统计学的模范教师。也感谢Dana March Palmer，我曾是她的助教，她给了我第一次教学经验。我在梅尔曼时，Mark Orr担任我的论文导师。流行病学系有一部分教师在系主任Sandro Galea的领导下从事计算和模拟建模。毕业后，我在哥伦比亚大学护理学院获得了第一份数据分析师的工作，与Jacquie Merrill共事。
进入梅尔曼是一个改变人生的事件。如果不是Ting Ting Guo，我根本不会考虑进入公共卫生硕士项目。作为顾问，Charlotte Glasser在我频繁更换本科专业和研究生计划方面给了我巨大的帮助。
**弗吉尼亚理工大学：** 我在社会与决策分析实验室（SDAL）的同事们使弗吉尼亚理工大学成为我工作过的最愉快的地方之一。再次感谢Mark Orr，是他让我来到这里。实验室的管理员Kim Lyman和Lori Conerly让我们的日常生活轻松了许多。实验室主任Sallie Keller和副主任Stephanie Shipp营造了一个协作的工作环境。实验室的其他成员，过去和现在的（按字母顺序排列）——David Higdon、Gizem Korkmaz、Vicki Lancaster、Mark Orr、Bianca Pires、Aaron Schroeder、Ian Crandell、Joshua Goldstein、Kathryn Ziemer、Emily Molfino和Ana Aizcorbe——也努力让我的研究生经历变得有趣。通过“公共利益数据科学”项目，与实验室的暑期本科生和研究生一起培训和工作也是一件乐事。我学到了很多关于教学和实施良好编程实践的知识。最后，Brian Goode通过随时可以讨论各种话题，为我在这个项目中的进步增添了经验。
在弗吉尼亚州布莱克斯堡，本书大部分内容是在这里完成的，这里的人们在我修读课程期间让我保持脚踏实地。我的博士同学——Alex Song Qi、Amogh Jalihal、Brittany Boribong、Bronson Weston、Jeff Law和Long Tian——总是为我、为彼此腾出时间，并提供机会让我从博士的苦读中抽身。我感谢他们愿意努力维持我们的联系，尽管我们身处一个跨学科项目，我们没有很多共同的课程，更不用说实验室了。
Brian Lewis和Caitlin Rivers帮助我最初在布莱克斯堡安顿下来，并在Network Dynamics and Simulation Science Laboratory为我提供了一个物理工作空间。在这里，我遇到了Gloria Kang、Pyrros (Alex) Telionis和James Schlitt，他们在过去的几年里给了我创造性和情感上的出口。NDSSL也提供和/或参与整理了本书中使用的一些数据集。
最后但同样重要的是，我的项目联络人Dennie Munson，感谢她忍受我所有的恶作剧，怎么感谢都不为过。
**书籍出版过程：** Debra Williams Cauley，非常感谢您给我这个机会为Python和数据科学社区做出贡献。在这个过程中，我作为一名教育者成长了许多，这次冒险为我打开了更多的大门，比我错过截止日期的次数还要多。再次感谢Jared Lander推荐我并让我承担这项任务。
还要特别感谢Gloria Kang、Jacquie Cheung和Jared Lander在写作过程中提供的反馈。我还要感谢Chris Zahn从头到尾审阅本书的所有工作，以及Kaz Sakamoto和Madison Arnsbarger提供的反馈和评论。
通过与我的多次交流，M Pacer、Sebastian Raschka、Andreas Müller 和 Tom Augspurger 帮助我确保涵盖了所有基础，并以“恰当”的方式完成了工作。
感谢所有参与书稿后期处理的人员：Julie Nahil（制作编辑）、Jill Hobbs（文字编辑）、Rachel Paul（项目经理兼校对）、Jack Lewis（索引编制）以及 SPi Global（排版）。与你们合作非常愉快。更重要的是，你们在我写作需要润色时提供了帮助，并确保了全书格式的一致性。
**家人：** 我的直系亲属和大家庭一直关系亲密。无论是节假日还是随意的家庭聚餐，我们相聚时总是充满欢乐。令人惊讶的是，我们五十多人的大家庭竟能在一年中定期聚会。我非常幸运能拥有这个美好群体的爱与支持。
致我的弟弟妹妹 Eric 和 Julia：当哥哥姐姐真不容易！你们俩一直推动我成为更好的人和榜样，你们为我的生活带来了幽默、欢乐和青春活力。
再次感谢我的姐姐，她为前言和附录提供了插图。
最后同样重要的是，感谢爸爸妈妈多年来的所有支持。我有过几次临近截止日期的职业转变，你们总是在经济上、情感上和行动上支持我的决定——包括帮助我在城市间搬迁。多亏了你们，我总能追求自己的抱负，同时深知一路上可以依靠你们的帮助。本书献给你们。
## 关于作者
**Daniel Y. Chen, PhD, MPH,** 在弗吉尼亚理工大学获得了遗传学、生物信息学和计算生物学（GBCB）博士学位。他的博士论文是关于医学和生物医学科学中的数据科学教育。他在哥伦比亚大学梅尔曼公共卫生学院获得了流行病学公共卫生硕士学位，研究态度如何在社会网络中扩散和传播。早年，他在纽约市立大学亨特学院的麦考利荣誉学院学习心理学和神经科学，并在实验室工作，通过显微镜研究与学习和记忆相关的大脑蛋白质。
Daniel 目前在不列颠哥伦比亚大学担任博士后研究与教学研究员，并在 Posit, PBC（前身为 RStudio, PBC）担任数据科学教育者。他一直参与 The Carpentries 的工作，担任讲师、讲师培训师和社区维护负责人。
## 第二版的变化
第二版主要更新了所有代码和库至写作时的最新版本。第一版的大部分代码未受影响。部分绘图代码和机器学习数据建模代码在几年间有所变化，因此进行了更新。
从教学角度来看，主要的 Pandas 章节也更新了恰当的学习目标，入门章节配有概念图，以帮助教育者规划学习路径，并帮助学习者可视化概念之间的关联。这些都是我在撰写博士论文期间学到的内容，我希望它们能对学习者和教育者有所帮助。本书还包含在线补充章节的访问权限，内容涉及 geopandas、Dask 以及使用 Altair 创建交互式图形。
我还根据教授研讨会的经验，在第二版中重新排列了章节。本书第一部分包含了我在研讨会中旨在涵盖的最重要信息。本书的其余部分可以看作是在涵盖更基础主题之后的数据处理细节。与第一版相比有重大变化的章节，在章节引言部分会详细说明变化内容。
本书结论章节中提到的许多库和工具，也将有免费的配套章节，以帮助你扩展学习。
# 第一部分
## 引言
- **第 1 章** Pandas DataFrame 基础














































在继续之前，请确保你熟悉Python容器（[附录F，附录H](Appendix F, Appendix H)）。
### 1.3.1 按名称选择和子集列
如果我们只想要数据中的特定列，我们可以使用方括号`[ ]`来访问数据。
```python





外层的方括号告诉我们，我们正在按列对`DataFrame`进行子集选择。内层的方括号告诉我们想要使用的列的列表。也就是说，Python也使用方括号`[ ]`将多个东西“列出”为一个对象。
```python


































































































请注意，当调用 `list(range(5))` 时，返回五个整数：0 – 4。
点击此处查看代码图片
```






我们还可以向 `range` 传入第三个参数 `step`，它允许我们改变起始值和停止值之间的增量方式（默认为 `step=1`）。
点击此处查看代码图片
```














































1701 津巴布韦 非洲 1997 46.809
1702 津巴布韦 非洲 2002 39.989
1703 津巴布韦 非洲 2007 43.487























最后，我们知道`lifeExp`列的类型是`float64`。我们可以对数字向量执行的一个操作是计算平均值，以得到我们最终期望的结果。
点击此处查看代码图片
```python















我们用来分组数据的列表顺序重要吗？
### 1.4.2 分组频率计数
另一个常见的数据相关任务是计算频率。我们可以分别使用`.nunique()`和`.value_counts()`方法来获取Pandas Series上唯一值的计数和频率计数。
点击此处查看代码图片
```python


如果你使用`.value_counts()`而不是`.nunique()`，你会得到什么？
### 1.5 基本绘图
可视化在数据处理的几乎每个步骤中都极其重要。它们帮助我们在理解和清理数据时识别数据中的趋势，并帮助我们传达最终发现。关于可视化和绘图的更多信息在[第3章](第3章)中描述。
让我们再次查看世界人口的逐年预期寿命。
点击此处查看代码图片
```python































首先，让我们重新创建我们的示例DataFrame。
```python



```
```python
```








Series方法的一个示例是`.keys()`，它是`.index`属性的别名。
```python
```































⁵ 缺失值将被自动丢弃。


```













```



























```




5     90
6     82
7    154
Name: Age, dtype: int64
```

```python
# note how we get the same values
# even though the vector is reversed
print(ages + rev_ages)
```

```
0     74
1    122
2    180
3    132
4    112
5     90
6     82
7    154
Name: Age, dtype: int64
```

## 2.3 DataFrame

`DataFrame` 是最常见的 Pandas 对象。它可以被视为 Python 存储类似电子表格数据的方式。`Series` 数据结构的许多特性都延续到了 `DataFrame` 中。

### 2.3.1 DataFrame 的组成部分

Pandas `DataFrame` 对象有 3 个主要部分：`.index`、`.columns` 和 `.values`。它们分别指代行名、列名和数据值。

点击此处查看代码图片

```python
scientists.index
```

```
RangeIndex(start=0, stop=8, step=1)
```

```python
scientists.columns
```

```
Index(['Name', 'Born', 'Died', 'Age',
       'Occupation'], dtype='object')
```

```python
scientists.values
```

```
array([['Rosaline Franklin', '1920-07-25', '1958-04-16', 37, 'Chemist'],
       ['William Gosset', '1876-06-13', '1937-10-16', 61, 'Statistician'],
       ['Florence Nightingale', '1820-05-12', '1910-08-13', 90, 'Nurse'],
       ['Marie Curie', '1867-11-07', '1934-07-04', 66, 'Chemist'],
       ['Rachel Carson', '1907-05-27', '1964-04-14', 56, 'Biologist'],
       ['John Snow', '1813-03-15', '1858-06-16', 45, 'Physician'],
       ['Alan Turing', '1912-06-23', '1954-06-07', 41, 'Computer Scientist'],
       ['Johann Gauss', '1777-04-30', '1855-02-23', 77, 'Mathematician']],
      dtype=object)
```

当你不需要所有的行索引标签信息，而只想获得数据的底层 `numpy` 表示时，`.values` 就非常方便。

### 2.3.2 布尔子集：DataFrame

正如我们能够使用布尔向量对 `Series` 进行子集选择一样，我们也可以使用 `bool` 对 `DataFrame` 进行子集选择。

点击此处查看代码图片

```python
# boolean vectors will subset rows
print(scientists.loc[scientists['Age'] > scientists['Age'].mean()])
```

| Name | Born | Died | Age | Occupation |
|---|---|---|---|---|
| William Gosset | 1876-06-13 | 1937-10-16 | 61 | Statistician |
| Florence Nightingale | 1820-05-12 | 1910-08-13 | 90 | Nurse |
| Marie Curie | 1867-11-07 | 1934-07-04 | 66 | Chemist |
| Johann Gauss | 1777-04-30 | 1855-02-23 | 77 | Mathematician |

表 2.3 总结了各种子集选择方法。

#### 表 2.3 DataFrame 子集选择方法表

| 语法 | 选择结果 |
|---|---|
| `df[column_name]` | Series |
| `df[[column1, column2, ...]]` | DataFrame |
| `df.loc[row_label]` | 按行索引标签（行名）选择行 |
| `df.loc[[label1, label2, ...]]` | 按索引标签选择多行 |
| `df.iloc[row_number]` | 按行号选择行 |
| `df.iloc[[row1, row2, ...]]` | 按行号选择多行 |
| `df[bool]` | 基于 `bool` 选择行 |
| `df[[bool1, bool2, ...]]` | 基于 `bool` 选择多行 |
| `df[start:stop:step]` | 基于切片表示法选择行 |

### 2.3.3 操作自动对齐和向量化（广播）

Pandas 支持*广播*，因为 `Series` 和 `DataFrame` 对象是建立在 `numpy` 库之上的。⁸ 广播描述了在类数组对象之间执行操作时发生的情况。这些行为取决于对象的类型、长度以及与对象关联的任何标签。

8. NumPy 库：http://www.numpy.org/

首先，让我们创建数据框的一个子集。

点击此处查看代码图片

```python
first_half = scientists[:4]
second_half = scientists[4:]

print(first_half)
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 37 | Chemist |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 61 | Statistician |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 90 | Nurse |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 66 | Chemist |

```python
print(second_half)
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 56 | Biologist |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 45 | Physician |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 41 | Computer Scientist |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 77 | Mathematician |

当我们对数据框执行标量操作时，它会尝试将操作应用于数据框的每个单元格。在这个例子中，数字将乘以 2，字符串将加倍（这是 Python 对字符串的正常行为）。

点击此处查看代码图片

```python
# multiply by a scalar
print(scientists * 2)
```

| Name | Born | Died | Age | Occupation |
|---|---|---|---|---|
| Rosaline FranklinRosaline Franklin | 1920-07-251920-07-25 | 1958-04-161958-04-16 | 74 | ChemistChemist |
| William GossetWilliam Gosset | 1876-06-131876-06-13 | 1937-10-161937-10-16 | 122 | StatisticianStatistician |
| Florence NightingaleFlorence Nightingale | 1820-05-121820-05-12 | 1910-08-131910-08-13 | 180 | NurseNurse |
| Marie CurieMarie Curie | 1867-11-071867-11-07 | 1934-07-041934-07-04 | 132 | ChemistChemist |
| Rachel CarsonRachel Carson | 1907-05-271907-05-27 | 1964-04-141964-04-14 | 112 | BiologistBiologist |
| John SnowJohn Snow | 1813-03-151813-03-15 | 1858-06-161858-06-16 | 90 | PhysicianPhysician |
| Alan TuringAlan Turing | 1912-06-231912-06-23 | 1954-06-071954-06-07 | 82 | Computer ScientistComputer Scientist |
| Johann GaussJohann Gauss | 1777-04-301777-04-30 | 1855-02-231855-02-23 | 154 | MathematicianMathematician |

如果你的数据框都是数值，并且你想逐个单元格地“相加”这些值，你可以使用 `.add()` 方法。自动对齐在[第 6 章](Chapter 6)中会看得更清楚，届时我们将数据框连接在一起。

## 2.4 修改 Series 和 DataFrame

既然我们知道了子集选择和切片数据的各种方法（参见[表 2.3](Table 2.3)），我们就应该能够修改我们的数据对象。

### 2.4.1 添加额外的列

`Born` 和 `Died` 列的 `type` 是 `object`，这意味着它们是字符串或字符序列。

```python
print(scientists.dtypes)
```

```
Name            object
Born            object
Died            object
Age              int64
Occupation      object
dtype: object
```

我们可以将字符串转换为适当的 `datetime` 类型，以便执行常见的日期和时间操作（例如，计算日期之间的差异或计算一个人的年龄）。如果你有一个特定格式的日期，可以提供自己的 `format`。`format` 变量的列表可以在 Python `datetime` 模块文档中找到。⁹ 更多关于日期时间的例子可以在第 12 章中找到。我们的日期格式看起来像“YYYY-MM-DD”，所以我们可以使用 `%Y-%m-%d` 格式。

9. `datetime` 模块文档：https://docs.python.org/3.10/library/datetime.html#strftime-and-strptime-behavior

点击此处查看代码图片

```python
# format the 'Born' column as a datetime
born_datetime = pd.to_datetime(scientists['Born'], format='%Y-%m-%d')
print(born_datetime)
```

```
0    1920-07-25
1    1876-06-13
2    1820-05-12
3    1867-11-07
4    1907-05-27
```

### 2.4.2 直接更改列

我们也可以直接为现有列赋一个新值。本节中的示例展示了如何随机化一列的内容。涉及多列的更复杂计算可以在第5章关于`.apply()`方法的讨论中看到。

首先，让我们查看原始的年龄值。

```python
print(scientists['Age'])
```

```
0    37
1    61
2    90
3    66
4    56
5    45
6    41
7    77
Name: Age, dtype: int64
```

现在让我们打乱这些值。

```python
# the frac=1 tells pandas to randomly select
# 100% of the values
# the random_state makes the randomization the
# same each time
scientists["Age"] = scientists["Age"].sample(frac=1, random_state=42)
```

> **注意**
> 我们设置`random_state`是为了确保每次运行代码时随机选取的值都相同。这样，当生成书中的代码时，代码能保持一致。但这种技术在你编程时也很有用，可以确保在尝试随机操作时，你的值不会不断波动。你总是可以移除它，让代码每次运行时都完全随机。

对于较长的代码段，我们可以用圆括号( )将代码包裹起来，将其分成多行。在本书中，对于较长的代码段，我们将使用这种约定（附录 D.1）。

```python
# the previous line of code is equivalent to
scientists['Age'] = (
    scientists['Age']
    .sample(frac=1, random_state=42)
)

print(scientists['Age'])
```

```
0    37
1    61
2    90
3    66
4    56
5    45
6    41
7    77
Name: Age, dtype: int64
```

如果你注意到，我们试图随机打乱该列，但当我们将值赋回数据框时，它又恢复了原始顺序。这是因为Pandas在许多操作中会尝试自动根据`.index`值进行对齐。对于这个例子，要解决这个问题，我们需要移除`.index`信息。一种方法是只赋值打乱后的`.values`，它不包含任何关联的`.index`值。

```python
scientists['Age'] = (
    scientists['Age']
    .sample(frac=1, random_state=42)
    .values # remove the index so it doesn't auto
    # align the values
)

print(scientists['Age'])
```

```
0       61
1       45
2       37
3       77
4       90
5       56
6       66
7       41
Name: Age, dtype: int64
```

我们可以使用`datetime`算术重新计算“真实”年龄。关于`datetime`的更多信息可以在[第12章](Chapter 12)中找到。

```python
# subtracting dates will give us number of days
scientists['age_days'] = (
    scientists['died_dt'] - scientists['born_dt']
)

print(scientists)
```

| Age | Name | Born | Died |
|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 |
| 61 | William Gosset | 1876-06-13 | 1937-10-16 |
| 45 | Florence Nightingale | 1820-05-12 | 1910-08-13 |
| 37 | Marie Curie | 1867-11-07 | 1934-07-04 |
| 77 | Rachel Carson | 1907-05-27 | 1964-04-14 |
| 90 | John Snow | 1813-03-15 | 1858-06-16 |
| 56 | Alan Turing | 1912-06-23 | 1954-06-07 |
| 66 | Johann Gauss | 1777-04-30 | 1855-02-23 |
| 41 | | | |

| Occupation | born_dt | died_dt | age_days |
|---|---|---|---|
| Chemist | 1920-07-25 | 1958-04-16 | 13779 days |
| Statistician | 1876-06-13 | 1937-10-16 | 22404 days |
| Nurse | 1820-05-12 | 1910-08-13 | 32964 days |
| Chemist | 1867-11-07 | 1934-07-04 | 24345 days |
| Biologist | 1907-05-27 | 1964-04-14 | 20777 days |
| Physician | 1813-03-15 | 1858-06-16 | 16529 days |
| Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days |
| Mathematician | 1777-04-30 | 1855-02-23 | 28422 days |

```python
# we can convert the value to just the year
# using the astype method
scientists['age_years'] = (
    scientists['age_days']
    .astype('timedelta64[Y]')
)
print(scientists)
```

| Age | Name | Born | Died |
|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 |
| 61 | William Gosset | 1876-06-13 | 1937-10-16 |
| 45 | Florence Nightingale | 1820-05-12 | 1910-08-13 |
| 37 | Marie Curie | 1867-11-07 | 1934-07-04 |
| 77 | Rachel Carson | 1907-05-27 | 1964-04-14 |
| 90 | John Snow | 1813-03-15 | 1858-06-16 |
| 56 | Alan Turing | 1912-06-23 | 1954-06-07 |
| 66 | Johann Gauss | 1777-04-30 | 1855-02-23 |
| 41 | | | |

| Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|
| Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

> **重要提示**
> `pandas`库中的许多函数和方法都有一个`inplace`参数，你可以将其设置为`True`。当设置此参数时，函数或方法将返回`None`而不是修改后的数据框。通常，你不应该使用此参数。
>
> 与普遍看法相反，这并不会使操作更快，并且该参数未来可能会被弃用：
> https://github.com/pandas-dev/pandas/issues/16529

### 2.4.3 使用`.assign()`修改列

另一种赋值和修改列的方法是使用`.assign()`方法。这种方法的好处是可以使用方法链（附录 R）。让我们重新创建`age_years`列，但这次使用`.assign()`。

```python
scientists = scientists.assign(
    # new columns on the left of the equal sign
    # how to calculate values on the right of the equal sign
    # separate new columns with a comma
    age_days_assign=scientists['died_dt'] - scientists['born_dt'],

    age_year_assign=scientists['age_days'].astype('timedelta64[Y]')
)

print(scientists)
```

| Age | Name | Born | Died |
|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 |
| 61 | William Gosset | 1876-06-13 | 1937-10-16 |
| 45 | Florence Nightingale | 1820-05-12 | 1910-08-13 |
| 37 | Marie Curie | 1867-11-07 | 1934-07-04 |
| 77 | Rachel Carson | 1907-05-27 | 1964-04-14 |
| 90 | John Snow | 1813-03-15 | 1858-06-16 |
| 56 | Alan Turing | 1912-06-23 | 1954-06-07 |
| 66 | Johann Gauss | 1777-04-30 | 1855-02-23 |
| 41 | | | |

你可以查阅`.assign()`的文档以获取更多示例。¹⁰ 由于这里仅展示了如何使用该方法赋新值的简单示例。要有效使用`.assign()`，你需要了解`lambda`函数，我们将在[第5章](#chapter-5)中介绍。

10. `.assign()`文档：
https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.assign.html

> **注意**

在我们刚刚使用`.assign()`的示例中，我们在计算第二个新值`age_year_assign`时，并未使用第一个新值`age_days_assign`。你需要知道如何编写`lambda`函数，才能理解以下代码的工作原理。

点击此处查看代码图片

```
scientists = scientists.assign(
    age_days_assign=scientists["died_dt"] - scientists["born_dt"],
    age_year_assign=lambda df_: df_["age_days_assign"].astype("timedelta64[Y]"),
)
print(scientists)
```

| Age | Name | Born | Died |
|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 |
| 61 | | | |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 |
| 45 | | | |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 |
| 37 | | | |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 |
| 77 | | | |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 |
| 90 | | | |
| 5 | John Snow | 1813-03-15 | 1858-06-16 |
| 56 | | | |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 |
| 66 | | | |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 |
| 41 | | | |

```
          Occupation      born_dt      died_dt
age_days  age_years  \n0              Chemist  1920-07-25  1958-04-16
13779 days          37.0
1          Statistician  1876-06-13  1937-10-16
22404 days          61.0
2              Nurse  1820-05-12  1910-08-13
32964 days          90.0
3              Chemist  1867-11-07  1934-07-04
24345 days          66.0
4            Biologist  1907-05-27  1964-04-14
20777 days          56.0
5            Physician  1813-03-15  1858-06-16
16529 days          45.0
6  Computer Scientist  1912-06-23  1954-06-07
15324 days          41.0
7        Mathematician  1777-04-30  1855-02-23
28422 days          77.0
```

```
  age_days_assign  age_year_assign
0       13779 days              37.0
1       22404 days              61.0
2       32964 days              90.0
3       24345 days              66.0
4       20777 days              56.0
5       16529 days              45.0
6       15324 days              41.0
7       28422 days              77.0
```

### 2.4.4 删除值

要删除一列，我们可以使用列子集技术（第1.3.1节）选择所有需要的列，或者使用数据框的`.drop()`方法选择要删除的列。¹¹

11. DataFrame `.drop()`方法：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop.html

点击此处查看代码图片

```
# 数据中当前的所有列
print(scientists.columns)
```

```
Index(['Name', 'Born', 'Died', 'Age',
       'Occupation', 'born_dt',
       'died_dt', 'age_days', 'age_years',
       'age_days_assign',
       'age_year_assign'], dtype='object')
```

```
# 删除打乱顺序的年龄列
# 通过提供 axis=1 参数来按列删除
scientists_dropped = scientists.drop(['Age'], axis="columns")
```

```
# 删除列后的列
print(scientists_dropped.columns)
```

```
Index(['Name', 'Born', 'Died', 'Occupation',
       'born_dt', 'died_dt',
       'age_days', 'age_years', 'age_days_assign',
       'age_year_assign'],
      dtype='object')
```

## 2.5 导出和导入数据

到目前为止，我们的示例一直在导入数据。在处理数据时，导出或保存数据集也是常见做法。数据集要么保存为最终清理版本，要么保存为中间步骤。这两种输出都可以用于分析或作为数据处理流程另一部分的输入。

> **提示**

在工作过程中保存中间数据集文件是可以的。你不需要在一个巨大的代码脚本中处理*所有*数据和分析。

将一个脚本的数据输出保存下来，再从另一个脚本导入，这是创建数据管道的基础。

### 2.5.1 Pickle

Python有一种`pickle`数据的方法。这是Python以二进制格式序列化和保存数据的方式。读取pickle数据也具有向后兼容性。`pickle`文件通常以`.p`、`.pkl`或`.pickle`为扩展名保存。我们将在下面看到如何保存和加载`pickle`数据。

#### 2.5.1.1 Series

`Series`的许多导出方法也适用于`DataFrame`。有`numpy`经验的读者会知道，`ndarray`有一个`.save()`方法。该方法已被弃用，替代方案是使用`.to_pickle`方法。

点击此处查看代码图片

```
names = scientists['Name']
print(names)
```

```
0          Rosaline Franklin
1              William Gosset
2        Florence Nightingale
3                Marie Curie
4              Rachel Carson
5                 John Snow
6                Alan Turing
7              Johann Gauss
Name: Name, dtype: object
```

```
# 传入要保存的路径字符串
names.to_pickle('output/scientists_names_series.pickle')
```

`pickle`输出是二进制格式。如果你尝试在文本编辑器中打开它，会看到一堆乱码。
如果你保存的对象是一系列计算中的中间步骤，或者你知道你的数据将留在Python环境中，那么将对象保存为`pickle`格式将针对Python和磁盘存储空间进行优化。然而，这种方法意味着不使用Python的人将无法读取数据。

#### 2.5.1.2 DataFrame

同样的方法可用于`DataFrame`对象。

点击此处查看代码图片

```
scientists.to_pickle('output/scientists_df.pickle')
```

#### 2.5.1.3 读取pickle数据

要读取pickle数据，我们可以使用`pd.read_pickle()`函数。

点击此处查看代码图片

```
# 对于 Series
series_pickle = pd.read_pickle(
    "output/scientists_names_series.pickle"
)
print(series_pickle)
```

```
0          Rosaline Franklin
1              William Gosset
2        Florence Nightingale
3                Marie Curie
4              Rachel Carson
5                 John Snow
6                Alan Turing
7              Johann Gauss
Name: Name, dtype: object
```

```
# 对于 DataFrame
dataframe_pickle = 
pd.read_pickle('output/scientists_df.pickle')
print(dataframe_pickle)
```

```
          Name        Born        Died
Age \                                
0   Rosaline Franklin  1920-07-25  1958-04-16
61
```

| | Name | born_dt | died_dt |
|---|---|---|---|
| 1 | William Gosset | 1876-06-13 | 1937-10-16 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 |

| | Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

age_days_assign  age_year_assign
0        13779 days              37.0
1        22404 days              61.0
2        32964 days              90.0
3        24345 days              66.0
4        20777 days              56.0
5        16529 days              45.0
6        15324 days              41.0
7        28422 days              77.0

同样，`pickle` 文件的保存扩展名为 `.p`、`.pkl` 或 `.pickle`。

### 2.5.2 逗号分隔值 (CSV)

逗号分隔值 (CSV) 是最灵活的数据存储类型。对于每一行，列信息用逗号分隔。然而，逗号并非唯一的分隔符类型。有些文件使用制表符 (TSV) 甚至分号进行分隔。CSV 成为协作和共享数据时首选数据格式的主要原因是，任何程序都可以打开这种数据结构。它甚至可以在文本编辑器中打开。然而，这种通用的存储格式也有其代价。与其他二进制格式相比，CSV 文件通常速度较慢且占用更多磁盘空间。

`Series` 和 `DataFrame` 都有 `.to_csv()` 方法来写入 CSV 文件。`Series`[^12] 和 `DataFrame`[^13] 的文档指出了许多修改生成的 CSV 文件的不同方式。例如，如果你想保存一个 TSV 文件，因为你的数据中包含逗号，你可以更改 `sep` 参数（附录 O）。

[^12]: 将 `Series` 保存为 CSV：https://pandas.pydata.org/docs/reference/api/pandas.Series.to_csv.html
[^13]: 将 DataFrame 保存为 CSV：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_csv.html

默认情况下，DataFrame 的 .index 会被写入 CSV 文件。这会创建一个第一列没有名称且仅包含被保存 DataFrame 行号的文件。当你尝试将 CSV 读回 Pandas 时，CSV 中的这个额外列会变得有问题。因此，我们在保存 CSV 文件时通常会放入 index=False 参数以避免此问题。

点击此处查看代码图片

```python
# do not write the row names in the CSV output
scientists.to_csv('output/scientists_df_no_index.csv', index=False)
```

#### 2.5.2.1 导入 CSV 数据

导入 CSV 文件在第 1.2 节中已有说明。此操作使用 pd.read_csv() 函数。在文档中，你可以看到有多种读取 CSV 的方法。[^14] 如果你需要有关使用函数参数的更多信息，请查看附录 O。

[^14]: pd.read_csv() 文档：https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html

### 2.5.3 Excel

Excel 可能是最常用的数据类型（或第二常用，仅次于 CSV），在数据科学界名声不佳，主要是因为颜色和其他多余信息很容易混入数据集，更不用说会破坏数据集矩形结构的一次性计算。本章开头列出了一些其他原因。本书的目标不是抨击 Excel，而是教你一个合理的数据分析替代工具。简而言之，你能在脚本语言中完成的工作越多，就越容易扩展到更大的项目、发现和修复错误以及进行协作。然而，Excel 的普及度和市场份额是无与伦比的。如果你绝对必须在 Excel 中工作，它有自己的脚本语言。这将使你能够以更可预测和可重复的方式处理数据。

#### 2.5.3.1 Series

`Series` 数据结构没有显式的 `.to_excel()` 方法。如果你有一个需要导出到 Excel 文件的 `Series`，一个选择是将 `Series` 转换为单列的 `DataFrame`。
在保存和读取 Excel 文件之前，请确保你已安装 `openpyxl` 库（使用 `pip install openpyxl`，参见[附录 B](#)）。

点击此处查看代码图片

```python
print(names)

0          Rosaline Franklin
1              William Gosset
2       Florence Nightingale
3                Marie Curie
4              Rachel Carson
5                  John Snow
6                Alan Turing
7              Johann Gauss
Name: Name, dtype: object
```

```python
# convert the Series into a DataFrame
# before saving it to an Excel file
names_df = names.to_frame()

# save to an excel file
names_df.to_excel(
    'output/scientists_names_series_df.xls',
    engine='openpyxl'
)
```

#### 2.5.3.2 DataFrames

从前面的示例中，你可以看到如何将 `DataFrame` 导出到 Excel 文件。文档展示了进一步微调输出的几种方法。[^15] 例如，你可以使用 `sheet_name` 参数将数据输出到特定的“工作表”。

[^15]: `.to_excel()` 文档：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_excel.html

点击此处查看代码图片

```python
# saving a DataFrame into Excel format
scientists.to_excel(
    "output/scientists_df.xlsx",
    sheet_name="scientists",
    index=False
)
```

### 2.5.4 Feather

称为“feather”的格式用于将 `DataFrames` 保存为二进制对象，该对象也可以加载到其他语言（例如 R）中。这种方法的主要好处是，它比在语言之间写入和读取 CSV 文件更快。有关向后兼容性存储的更多信息，请参阅 Pandas `.to_feather()`[^16] 和 feather 文件格式文档[^17]。

[^16]: Pandas `to_feather()` 文档：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_feather.html
[^17]: Feather 文件格式文档：https://arrow.apache.org/docs/python/feather.html

`feather` 格式化程序通过 `conda install -c conda-forge pyarrow` 或 `pip install pyarrow` 安装。有关安装包的更多信息在附录 B 中描述。

你可以使用 dataframe 上的 `.to_feather()` 方法来保存 feather 对象。

点击此处查看代码图片

```python
# save to feather file
scientists.to_feather('output/scientists.feather')

# read feather file
sci_feather = pd.read_feather('output/scientists.feather')
print(sci_feather)
```

| Age | Name | Born | Died |
|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 |
| 61 | William Gosset | 1876-06-13 | 1937-10-16 |
| 45 | Florence Nightingale | 1820-05-12 | 1910-08-13 |
| 37 | Marie Curie | 1867-11-07 | 1934-07-04 |
| 77 | Rachel Carson | 1907-05-27 | 1964-04-14 |
| 90 | John Snow | 1813-03-15 | 1858-06-16 |
| 56 | Alan Turing | 1912-06-23 | 1954-06-07 |
| 41 | Johann Gauss | 1777-04-30 | 1855-02-23 |

| Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|
| Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

| age_days_assign | age_year_assign |
|---|---|
| 13779 days | 37.0 |
| 22404 days | 61.0 |
| 32964 days | 90.0 |
| 24345 days | 66.0 |
| 20777 days | 56.0 |
| 16529 days | 45.0 |
| 15324 days | 41.0 |
| 28422 days | 77.0 |

### 2.5.5 Arrow

Feather 文件是 Apache Arrow 项目的一部分。[^18] Arrow 的主要目标之一是为 dataframe 对象提供一种内存存储格式，该格式可以在多种编程语言中工作，而无需为每种语言转换类型。

[^18]: Apache Arrow：https://arrow.apache.org/docs/index.html

> **注意**
> Apache Arrow 项目与用于日期和时间的 Python Arrow 库是分开的：
> https://arrow.readthedocs.io/en/latest/

Arrow 有自己的 Pandas 集成[^19]，用于将 Pandas DataFrame 对象转换为 Arrow 对象 (from_pandas()[^20])，以及将 Arrow 对象转换为 Pandas DataFrame 对象 (to_pandas()[^21])。一旦数据采用 Arrow 格式，就可以更高效地在其他编程语言中使用。

[^19]: Arrow Pandas 集成：https://arrow.apache.org/docs/python/pandas.html
[^20]: Arrow from_pandas()：https://arrow.apache.org/docs/python/generated/pyarrow.Table.html#pyarrow.Table.from_pandas
[^21]: Arrow to_pandas()：https://arrow.apache.org/docs/python/generated/pyarrow.Table.html#pyarrow.Table.to_pandas

### 2.5.6 字典

Pandas 的 Series 和 DataFrame 对象也拥有一个 `.to_dict()` 方法。该方法可以将对象转换为 Python 字典对象。如果你有一个 DataFrame 或 Series，并且希望在 Pandas 之外使用其中的数据，这种格式会特别有用。

让我们创建一个较小的科学家数据子集，以便所有字典数据都能正确显示。

点击此处查看代码图片

```python
# 前两行数据
sci_sub_dict = scientists.head(2)

# 将 dataframe 转换为字典
sci_dict = sci_sub_dict.to_dict()

# 使用 pretty print 库打印字典
import pprint
pprint.pprint(sci_dict)
```

```python
{'Age': {0: 61, 1: 45},
 'Born': {0: '1920-07-25', 1: '1876-06-13'},
 'Died': {0: '1958-04-16', 1: '1937-10-16'},
 'Name': {0: 'Rosaline Franklin', 1: 'William Gosset'},
 'Occupation': {0: 'Chemist', 1: 'Statistician'},
 'age_days': {0: Timedelta('13779 days 00:00:00'),
              1: Timedelta('22404 days 00:00:00')},
 'age_days_assign': {0: Timedelta('13779 days 00:00:00'),
                     1: Timedelta('22404 days 00:00:00')},
 'age_year_assign': {0: 37.0, 1: 61.0},
 'age_years': {0: 37.0, 1: 61.0},
 'born_dt': {0: Timestamp('1920-07-25 00:00:00'),
           1: Timestamp('1876-06-13 00:00:00')},
 'died_dt': {0: Timestamp('1958-04-16 00:00:00'),
           1: Timestamp('1937-10-16 00:00:00')}}
```

一旦创建了字典输出，我们就可以将其读回 Pandas。

点击此处查看代码图片

```python
# 将字典对象读回 dataframe
sci_dict_df = pd.DataFrame.from_dict(sci_dict)
print(sci_dict_df)
```

```python
              Name        Born        Died  Age
Occupation
0  Rosaline Franklin  1920-07-25  1958-04-16   61
Chemist
1       William Gosset  1876-06-13  1937-10-16   45
Statistician
```

```python
    born_dt    died_dt    age_days  age_years
age_days_assign
0 1920-07-25 1958-04-16 13779 days        37.0
13779 days
1 1876-06-13 1937-10-16 22404 days        61.0
22404 days
```

```python
  age_year_assign
0            37.0
1            61.0
```

> **危险**

因为我们正在处理的 `scientists` 数据集包含日期和时间，所以我们不能简单地将字典作为字符串复制粘贴到 `pd.DataFrame.from_dict()` 函数中。你会得到一个 `NameError: name 'Timedelta' is not defined` 错误。

日期和时间的存储格式与打印到屏幕上的格式不同。根据列中存储的 `dtype`，你简单复制粘贴 `.to_dict()` 输出的能力可能会也可能不会返回完全相同的数据框。

如果你需要一种处理日期的方法，你实际上需要将其**转换**为更通用的格式，并将值转换回日期。

### 2.5.7 JSON (JavaScript Object Notation)

JSON 数据是另一种常见的纯文本文件格式。使用 `.to_json()` 的好处是它可以为你转换日期和时间，以便读回 Pandas。通过使用 `orient='records'`，我们可以传入变量或从输出中复制粘贴，将其加载回 Pandas。`indent=2` 允许输出在屏幕（和书籍）上打印得更美观一些。

点击此处查看代码图片

```python
# 将 dataframe 转换为字典
sci_json = sci_sub_dict.to_json(
    orient='records', indent=2, date_format="iso"
)
```

点击此处查看代码图片

```python
pprint.pprint(sci_json)
```

```python
('[\n'
'  {\n'
'    "Name":"Rosaline Franklin",\n'
'    "Born":"1920-07-25",\n'
'    "Died":"1958-04-16",\n'
'    "Age":61,\n'
'    "Occupation":"Chemist",\n'
'    "born_dt":"1920-07-25T00:00:00.000Z",\n'
'    "died_dt":"1958-04-16T00:00:00.000Z",\n'
'    "age_days":"P13779DT0H0M0S",\n'
'    "age_years":37.0,\n'
'    "age_days_assign":"P13779DT0H0M0S",\n'
'    "age_year_assign":37.0\n'
'  },\n'
'  {\n'
'    "Name":"William Gosset",\n'
'    "Born":"1876-06-13",\n'
'    "Died":"1937-10-16",\n'
'    "Age":45,\n'
'    "Occupation":"Statistician",\n'
'    "born_dt":"1876-06-13T00:00:00.000Z",\n'
'    "died_dt":"1937-10-16T00:00:00.000Z",\n'
'    "age_days":"P22404DT0H0M0S",\n'
'    "age_years":61.0,\n'
'    "age_days_assign":"P22404DT0H0M0S",\n'
'    "age_year_assign":61.0\n'
'  }\n'
']')
```

```python
# 复制字符串以重新创建 dataframe
sci_json_df = pd.read_json(
    ('[\n'
    '  {\n'
    '     "Name":"Rosaline Franklin",\n'
    '     "Born":"1920-07-25",\n'
    '     "Died":"1958-04-16",\n'
    '     "Age":61,\n'
    '     "Occupation":"Chemist",\n'
    '     "born_dt":"1920-07-25T00:00:00.000Z",\n'
    '     "died_dt":"1958-04-16T00:00:00.000Z",\n'
    '     "age_days":"P13779DT0H0M0S",\n'
    '     "age_years":37.0,\n'
    '     "age_days_assign":"P13779DT0H0M0S",\n'
    '     "age_year_assign":37.0\n'
    '   },\n'
    '   {\n'
    '     "Name":"William Gosset",\n'
    '     "Born":"1876-06-13",\n'
    '     "Died":"1937-10-16",\n'
    '     "Age":45,\n'
    '     "Occupation":"Statistician",\n'
    '     "born_dt":"1876-06-13T00:00:00.000Z",\n'
    '     "died_dt":"1937-10-16T00:00:00.000Z",\n'
    '     "age_days":"P22404DT0H0M0S",\n'
    '     "age_years":61.0,\n'
    '     "age_days_assign":"P22404DT0H0M0S",\n'
    '     "age_year_assign":61.0\n'
    '   }\n'
    ' ]'),
    orient="records"
)
print(sci_json_df)
```

```python
Name Born Died Age Occupation
0  Rosaline Franklin  1920-07-25  1958-04-16      61
Chemist
1        William Gosset  1876-06-13  1937-10-16      45
Statistician
```

```python
              born_dt
died_dt
0  1920-07-25T00:00:00.000Z  1958-04-
16T00:00:00.000Z
1  1876-06-13T00:00:00.000Z  1937-10-
16T00:00:00.000Z
```

```python
          age_days  age_years  age_days_assign
age_year_assign
0  P13779DT0H0M0S          37  P13779DT0H0M0S
37
1  P22404DT0H0M0S          61  P22404DT0H0M0S
61
```

注意日期与原始值有何不同？这是因为我们选择将日期转换为 ISO 8601 字符串格式。

```python
print(sci_json_df.dtypes)
```

```python
Name              object
Born              object
Died              object
Age                int64
Occupation        object
born_dt           object
died_dt           object
age_days          object
age_years          int64
age_days_assign object
age_year_assign int64
dtype: object
```

如果我们想恢复原始的 datetime 对象，我们需要将该表示形式转换回日期。

点击此处查看代码图片

```python
sci_json_df["died_dt_json"] = 
pd.to_datetime(sci_json_df["died_dt"])

print(sci_json_df)
```

| Occupation | Name | Born | Died | Age |
|---|---|---|---|---|
| Chemist | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| Statistician | William Gosset | 1876-06-13 | 1937-10-16 | 45 |

| died_dt | born_dt |
|---|---|
| 1920-07-25T00:00:00.000Z | 1958-04-16T00:00:00.000Z |
| 1876-06-13T00:00:00.000Z | 1937-10-16T00:00:00.000Z |

| age_days | age_years | age_days_assign | age_year_assign |
|---|---|---|---|
| P13779DT0H0M0S | 37 | P13779DT0H0M0S | 37 |
| P22404DT0H0M0S | 61 | P22404DT0H0M0S | 61 |

```python
died_dt_json
0 1958-04-16 00:00:00+00:00
1 1937-10-16 00:00:00+00:00
```

```python
print(sci_json_df.dtypes)
```

```python
Name object
Born object
Died object
Age int64
Occupation object
born_dt object
died_dt object
age_days object
age_years int64
age_days_assign object
age_year_assign int64
died_dt_json datetime64[ns, UTC]
dtype: object
```

处理日期和时间总是很棘手。我们将在[第 12 章](Chapter 12)中更详细地讨论它们。

### 2.5.8 其他数据输出类型

Pandas 有多种导出和导入数据的方式。事实上，`.to_pickle()`、`.to_csv()`、`.to_excel()`、`.to_feather()`、`.to_dict()` 只是能够进入 Pandas DataFrame 的部分数据格式。[表 2.4](Table 2.4) 列出了其中一些其他输出格式。

**表 2.4 DataFrame 导出方法**

| 导出方法 | 描述 |
| :--- | :--- |
| `.to_clipboard()` | 将数据保存到系统剪贴板以供粘贴 |
| `.to_dense()` | 将数据转换为常规的“密集” DataFrame |
| `.to_dict()` | 将数据转换为 Python 字典 |
| `.to_gbq()` | 将数据转换为 Google BigQuery 表 |
| `.to_hdf()` | 将数据保存为分层数据格式 (HDF) |
| `.to_msgpack()` | 将数据保存为类似 JSON 的可移植二进制文件 |
| `.to_html()` | 将数据转换为 HTML 表格 |
| `.to_json()` | 将数据转换为 JSON 字符串 |
| `.to_latex()` | 将数据转换为 LATEX 表格环境 |
| `.to_records()` | 将数据转换为记录数组 |
| `.to_string()` | 将 DataFrame 显示为用于标准输出的字符串 |
| `.to_sparse()` | 将数据转换为 SparseDataFrame |
| `.to_sql()` | 将数据保存到 SQL 数据库 |
| `.to_stata()` | 将数据转换为 Stata dta 文件 |

## 结论

本章更详细地介绍了 Pandas Series 和 DataFrame 对象在 Python 中的工作原理。展示了一些更简单的数据清洗示例，以及几种将数据导出以与他人共享的常用方法。第 1 章和第 2 章应该为你提供了关于 Pandas 作为一个库如何工作的良好基础。

下一章涵盖了 Python 和 Pandas 中绘图的基础知识。数据可视化不仅在分析结束时用于绘制结果，而且在整个数据管道中都被广泛使用。

## 绘图基础

数据可视化既是数据处理步骤的一部分，也是数据呈现步骤的一部分。比较绘制出的数值比比较原始数值要容易得多。通过可视化数据，我们能比仅查看数值表格获得更好的直观感受。此外，可视化可以揭示数据中隐藏的模式，这些模式可以被你——分析师——用于模型选择。

## 学习目标

本章的概念图可在[图 A.3](Figure A.3)中找到。

-   解释为什么数据可视化很重要
-   为探索性数据分析创建各种统计图
-   使用`matplotlib`、`seaborn`和`pandas`库中的绘图函数
-   识别何时使用单变量、双变量和多变量图
-   使用不同的调色板使图表更易于理解

### 3.1 为什么要可视化数据？

创建数据可视化的典型例子是安斯库姆四重奏。这个数据集由英国统计学家弗兰克·安斯库姆创建，用以展示统计图表的重要性。

安斯库姆数据集包含四组数据，每组包含两个连续变量。每组数据具有相同的均值、方差、相关性和回归线。然而，只有当数据被可视化时，才能明显看出每组数据并不遵循相同的模式。这展示了可视化的好处，以及仅查看汇总统计量的弊端。

点击此处查看代码图片

```python
# the anscombe data set can be found in the seaborn library
import seaborn as sns
anscombe = sns.load_dataset("anscombe")
print(anscombe)
```

```
   data set     x      y
0         I  10.0   8.04
1         I   8.0   6.95
2         I  13.0   7.58
3         I   9.0   8.81
4         I  11.0   8.33
..      ...   ...    ...
39       IV   8.0   5.25
40       IV  19.0  12.50
41       IV   8.0   5.56
42       IV   8.0   7.91
43       IV   8.0   6.89

[44 rows x 3 columns]
```

## 3.2 Matplotlib 基础

matplotlib 是 Python 的基础绘图库。它极其灵活，赋予用户对图表所有元素的完全控制权。

导入 matplotlib 的绘图功能与我们之前导入包的方式略有不同。你可以将其视为导入 matplotlib 包，其中所有的绘图工具都存储在一个名为`pyplot`的子文件夹（或子包）中。就像我们导入一个包并给它一个缩写名称一样，我们也可以对`matplotlib.pyplot`做同样的事情。

[点击此处查看代码图片](http://example.com)

```python
import matplotlib.pyplot as plt
```

大多数基本绘图的名称都以`plt.plot()`开头。在我们的示例中，绘图函数接受一个向量作为 x 值，以及一个对应的向量作为 y 值（[图 3.1](http://example.com)）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_154_0.png)

**图 3.1 安斯库姆数据集 I**

[点击此处查看代码图片](http://example.com)

```python
# create a subset of the data
# contains only data set 1 from anscombe
data_set_1 = anscombe[anscombe['data set'] == 'I']

plt.plot(data_set_1['x'], data_set_1['y'])
plt.show() # will need this to show explicitly show the plot
```

默认情况下，`plt.plot()`会绘制线条。如果我们想改为绘制点，可以传递一个'o'参数来告诉`plt.plot()`使用点（图 3.2）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_155_0.png)

**图 3.2 使用点绘制的安斯库姆数据集 I**

点击此处查看代码图片

```python
plt.plot(data_set_1['x'], data_set_1['y'], 'o')
plt.show()
```

我们可以对安斯库姆数据中的其余`数据集`重复此过程。

[点击此处查看代码图片](Click here to view code image)

```python
# create subsets of the anscombe data
data_set_2 = anscombe[anscombe['data set'] == 'II']
data_set_3 = anscombe[anscombe['data set'] == 'III']
data_set_4 = anscombe[anscombe['data set'] == 'IV']
```

### 3.2.1 图形对象与坐标轴子图

此时，我们可以单独创建这些图表，但`matplotlib`提供了一种更便捷的方式来创建子图。你可以指定最终图形的尺寸，并放入较小的图表以适应指定的尺寸。这样，你就可以在单个图形中展示你的结果。

`subplot`语法接受三个参数：

-   图形中用于子图的行数
-   图形中用于子图的列数
-   子图位置

子图位置按顺序编号，图表首先从左到右放置，然后从上到下。如果我们现在尝试绘制（通过运行以下代码），我们将得到一个空图形（[图 3.3](Figure A.3)）。到目前为止，我们所做的只是创建一个图形并将其分成一个 2x2 的网格，以便放置图表。由于没有创建和插入任何图表，因此不会显示任何内容。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_157_0.png)

**图 3.3 包含四个空坐标轴的 2x2 网格的 Matplotlib 图形**

点击此处查看代码图片

```python
# create the entire figure where our subplots will go
fig = plt.figure()

# tell the figure how the subplots should be laid out
# in the example, we will have
# 2 row of plots, and each row will have 2 plots

# subplot has 2 rows and 2 columns, plot location 1
axes1 = fig.add_subplot(2, 2, 1)

# subplot has 2 rows and 2 columns, plot location 2
axes2 = fig.add_subplot(2, 2, 2)

# subplot has 2 rows and 2 columns, plot location 3
axes3 = fig.add_subplot(2, 2, 3)

# subplot has 2 rows and 2 columns, plot location 4
axes4 = fig.add_subplot(2, 2, 4)

plt.show()
```

我们可以在每个坐标轴上使用`.plot()`方法来创建我们的图表（图 3.4）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_159_0.png)

**图 3.4 包含四个散点图的 Matplotlib 图形**

> **重要提示**
> 对于大量的绘图代码，你需要*一起*运行所有代码。通常，在尝试构建图形时运行部分代码不会返回任何结果。

[点击此处查看代码图片](http://example.com)

```python
# you need to run all the plotting code together, same as above
fig = plt.figure()
axes1 = fig.add_subplot(2, 2, 1)
axes2 = fig.add_subplot(2, 2, 2)
axes3 = fig.add_subplot(2, 2, 3)
axes4 = fig.add_subplot(2, 2, 4)

# add a plot to each of the axes created above
axes1.plot(data_set_1['x'], data_set_1['y'], 'o')
axes2.plot(data_set_2['x'], data_set_2['y'], 'o')
axes3.plot(data_set_3['x'], data_set_3['y'], 'o')
axes4.plot(data_set_4['x'], data_set_4['y'], 'o')

plt.show()
```

最后，我们可以为子图添加标签，并使用`fig.tight_layout()`改进子图间距，但更推荐使用`fig.set_tight_layout()`（图 3.5）。

## 安斯库姆数据

![](img/40fbfad1997b6b2e34eabc47ea9ee547_161_0.png)

**图 3.5 安斯库姆数据可视化**

点击此处查看代码图片

```python
# you need to run all the plotting code together, same as above
fig = plt.figure()
axes1 = fig.add_subplot(2, 2, 1)
axes2 = fig.add_subplot(2, 2, 2)
axes3 = fig.add_subplot(2, 2, 3)
axes4 = fig.add_subplot(2, 2, 4)
axes1.plot(data_set_1['x'], data_set_1['y'], 'o')
axes2.plot(data_set_2['x'], data_set_2['y'], 'o')
axes3.plot(data_set_3['x'], data_set_3['y'], 'o')
axes4.plot(data_set_4['x'], data_set_4['y'], 'o')

# add a small title to each subplot
axes1.set_title("data_set_1")
axes2.set_title("data_set_2")
axes3.set_title("data_set_3")
axes4.set_title("data_set_4")

# add a title for the entire figure (title above the title)
fig.suptitle("Anscombe Data") # note spelling of "suptitle"

# use a tight layout so the plots and titles don't overlap
fig.set_tight_layout(True)

# show the figure
plt.show()
```

安斯库姆数据可视化说明了为什么仅查看汇总统计值可能会产生误导。一旦数据点被可视化，就更清楚地表明，尽管每个数据集具有相同的汇总统计值，但数据集之间点与点的关系却大相径庭。为了完成安斯库姆示例，我们可以为每个子图添加`.set_xlabel()`和`.set_ylabel()`来添加 x 轴和 y 轴标签，就像我们为图形添加标题一样。

### 3.2.2 图形的解剖结构

在我们继续学习如何创建更多统计图表之前，你应该先熟悉`matplotlib`文档中关于“图表解剖”的内容。¹ 我在图3.6中复现了其旧版图表，在图3.7中复现了新版图表。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_163_0.png)

**图3.6** Matplotlib 图表解剖（旧版）

![](img/40fbfad1997b6b2e34eabc47ea9ee547_164_0.png)

**图3.7** Matplotlib 图表解剖（新版）

1. Matplotlib 图表解剖：https://matplotlib.org/stable/gallery/showcase/anatomy.html

在Python中绘图最令人困惑的部分之一是“axis”和“axes”这两个术语的使用，尤其是在试图口头描述不同部分时（因为它们的发音相似）。在Anscombe示例中，每个单独的子图都有axes。axes包含一个x轴和一个y轴。所有四个子图共同构成了figure。

本章的剩余部分将向你展示如何创建统计图表，首先使用`matplotlib`，然后使用一个基于`matplotlib`并专为统计图形设计的更高级绘图库——seaborn。

> **重要提示**
>
> 了解绘图函数是返回一个或多个`axes`还是一个`figure`，在绘图时将非常重要。例如，你不能像放置一个或多个`axes`那样，将一个`figure`放在另一个`figure`内部。

## 3.3 使用`matplotlib`绘制统计图形

我们将在接下来的一系列可视化中使用的tips数据来自`seaborn`库。这个数据集包含了人们留下的小费金额以及各种变量。例如，账单总额、聚会规模、星期几和一天中的时间。

我们可以像加载Anscombe数据集一样加载这个数据集。

[点击此处查看代码图片](http://example.com)

```python
tips = sns.load_data set("tips")
print(tips)
```

| | total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | Female | No | Sun | Dinner | 2 |
| 1 | 10.34 | 1.66 | Male | No | Sun | Dinner | 3 |
| 2 | 21.01 | 3.50 | Male | No | Sun | Dinner | 3 |
| 3 | 23.68 | 3.31 | Male | No | Sun | Dinner | 2 |
| 4 | 24.59 | 3.61 | Female | No | Sun | Dinner | 4 |
| .. | ... | ... | ... | ... | ... | ... | ... |
| 239 | 29.03 | 5.92 | Male | No | Sat | Dinner | 3 |
| 240 | 27.18 | 2.00 | Female | Yes | Sat | Dinner | 2 |
| 241 | 22.67 | 2.00 | Male | Yes | Sat | Dinner | 2 |
| 242 | 17.82 | 1.75 | Male | No | Sat | Dinner | 2 |
| 243 | 18.78 | 3.00 | Female | No | Thur | Dinner | 2 |

[244 行 x 7 列]

### 3.3.1 单变量（单一变量）

在统计术语中，“单变量”指的是一个单一变量。

#### 3.3.1.1 直方图

直方图是查看单一变量最常见的方法。数值被“分箱”，意味着它们被分组在一起并绘制出来，以显示变量的分布（图3.8）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_167_0.png)

**图3.8** 使用matplotlib绘制的直方图

点击此处查看代码图片

```python
# 创建图形对象
fig = plt.figure()

# 子图有1行，1列，绘图位置为1
axes1 = fig.add_subplot(1, 1, 1)

# 绘制实际的直方图
axes1.hist(data=tips, x='total_bill', bins=10)

# 添加标签
axes1.set_title('Total Bill 直方图')
axes1.set_xlabel('频率')
axes1.set_ylabel('Total Bill')
plt.show()
```

### 3.3.2 双变量（两个变量）

在统计术语中，“双变量”指的是两个变量。

#### 3.3.2.1 散点图

当一个连续变量与另一个连续变量作图时，使用散点图（图3.9）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_168_0.png)

**图3.9** 使用matplotlib绘制的散点图

点击此处查看代码图片

```python
# 创建图形对象
scatter_plot = plt.figure()
axes1 = scatter_plot.add_subplot(1, 1, 1)

# 绘制实际的散点图
axes1.scatter(data=tips, x='total_bill',
y='tip')

# 添加标签
axes1.set_title('Total Bill 与 Tip 的散点图')
axes1.set_xlabel('Total Bill')
axes1.set_ylabel('Tip')

plt.show()
```

#### 3.3.2.2 箱线图

当一个离散变量与一个连续变量作图时，使用箱线图（图3.10）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_170_0.png)

**图3.10** 使用matplotlib绘制的箱线图

> **注意**
>
> 离散变量通常是可计数的（使用整数）。连续变量通常是可测量的，并且可以有小数或分数值。

[点击此处查看代码图片](#)

```python
# 创建图形对象
boxplot = plt.figure()
axes1 = boxplot.add_subplot(1, 1, 1)

# 绘制实际的箱线图
axes1.boxplot(
    # 箱线图的第一个参数是数据
    # 由于我们绘制的是多组数据
    # 我们必须将每组数据放入一个列表中
    x=[
        tips.loc[tips["sex"] == "Female", "tip"],
        tips.loc[tips["sex"] == "Male", "tip"],
    ],
    # 然后我们可以传入一个可选的标签参数
    # 来标记我们传入的数据
    labels=["Female", "Male"],
)

# 添加标签
axes1.set_xlabel('Sex')
axes1.set_ylabel('Tip')
axes1.set_title('按性别划分的小费箱线图')

plt.show()
```

### 3.3.3 多变量数据

绘制多变量数据很棘手，因为没有一种万能的模板可以适用于所有情况。为了说明绘制多变量数据的过程，让我们在之前的散点图基础上进行扩展。如果我们想添加另一个变量，比如性别，一个选择是根据第三个变量的值为点着色。如果我们想添加第四个变量，我们可以为点添加大小。使用大小作为变量的唯一注意事项是，人类在视觉上区分面积的能力并不强。当然，如果一个巨大的点旁边有一个微小的点，这种关系会被传达出来。但较小的差异很难区分，并且可能会给你的可视化增加杂乱。减少杂乱的一种方法是为单个点添加一些透明度值，这样许多重叠的点将显示为比不那么拥挤的区域更暗的区域。

一个通用的惯例是，不同的颜色比大小的变化更容易区分。如果必须使用面积来传达数值差异，请确保你实际上绘制的是相对面积。一个常见的陷阱是在绘图时将值映射到圆的半径，但由于圆的公式是 $\pi r^2$，你的面积实际上是基于平方尺度的。这不仅具有误导性，而且是错误的。

颜色也很难选择。人类对色相的感知不是线性的，因此在选择调色板时需要仔细思考。幸运的是，`matplotlib`[^2] 和 `seaborn`[^3] 都自带了一套调色板。像 `colorbrewer`[^4] 这样的工具可以帮助你选择好的调色板。

2. `matplotlib` 色图：[https://matplotlib.org/stable/tutorials/colors/colormaps.html](https://matplotlib.org/stable/tutorials/colors/colormaps.html)
3. `seaborn` 调色板：[https://seaborn.pydata.org/tutorial/color_palettes.html](https://seaborn.pydata.org/tutorial/color_palettes.html)
4. `colorbrewer` 调色板：[http://colorbrewer2.org/](http://colorbrewer2.org/)

图3.11使用颜色将第三个变量`sex`添加到我们的散点图中。由于我们的`sex`值只包含两个值：`Male`和`Female`，我们需要将这些值“映射”到颜色。

# Total Bill 与 Tip
按性别着色，按大小调整点大小

![](img/40fbfad1997b6b2e34eabc47ea9ee547_173_0.png)

**图3.11** 使用性别作为点颜色、大小作为点大小的Matplotlib散点图

[点击此处查看代码图片](#)

```python
# 分配颜色值
colors = {
    "Female": "#f1a340",  # 橙色
    "Male": "#998ec3",    # 紫色
}

scatter_plot = plt.figure()
axes1 = scatter_plot.add_subplot(1, 1, 1)

axes1.scatter(
```

## 3.4 Seaborn

matplotlib 是 Python 中的核心绘图工具。Seaborn 基于 matplotlib 构建，提供了更高级的声明式接口用于统计图形。它使我们能够用更少的代码行创建更复杂的可视化。Seaborn 库与 pandas 库以及 PyData 技术栈的其他部分（numpy、scipy、statsmodels 等）紧密集成，使得从数据分析的任何部分进行可视化都变得更加容易。由于 seaborn 是构建在 matplotlib 之上的，用户仍然可以对可视化进行微调。

我们已经加载了 seaborn 库以访问其数据集。

```python
# load seaborn if you have not done so already
import seaborn as sns

tips = sns.load_dataset("tips")
```

你可以从 seaborn 官方网站查阅所有 seaborn 绘图函数的文档，然后进入 API 参考部分。⁵

5. seaborn 网站：https://seaborn.pydata.org/

为了打印输出，我们还将设置 "paper" 上下文，以更改一些默认的字体大小、线宽、坐标轴刻度等。

```python
# set the default seaborn context optimized for
# paper print
# the default is "notebook"
sns.set_context("paper")
```

### 3.4.1 单变量数据

就像我们使用 `matplotlib` 示例一样，我们将制作一系列单变量图。

#### 3.4.1.1 直方图

直方图使用 `sns.histplot()` 创建（[图 3.12](#fig3_12)）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_176_0.png)

**图 3.12** Seaborn 直方图

我们不必分两步创建空图形，然后指定各个坐标轴子图，而是可以使用 `subplots()` 函数在单一步骤中创建包含所有坐标轴的图形。默认情况下，它会返回两样东西。第一个是图形对象，第二个是所有坐标轴对象。然后我们可以使用 Python 的多重赋值语法，在单一步骤中将各部分分配给变量（[附录 Q](#appendix_q)）。

然后我们可以像之前一样使用 `Figure` 和 `axes` 对象。

```python
# the subplots function is a shortcut for
# creating separate figure objects and
# adding individual subplots (axes) to the
# figure
hist, ax = plt.subplots()

# use seaborn to draw a histogram into the axes
sns.histplot(data=tips, x="total_bill", ax=ax)

# use matplotlib notation to set a title
ax.set_title('Total Bill Histogram')

# use matplotlib to show the figure
plt.show()
```

#### 3.4.1.2 密度图（核密度估计）

密度图是可视化单变量分布的另一种方式（[图 3.13](https://example.com/figure3.13)）。本质上，它们是通过绘制以每个数据点为中心的正态分布，然后平滑重叠的图，使得曲线下面积为 1 来创建的。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_178_0.png)

**图 3.13** Seaborn 核密度估计图

```python
den, ax = plt.subplots()

sns.kdeplot(data=tips, x="total_bill", ax=ax)

ax.set_title('Total Bill Density')
ax.set_xlabel('Total Bill')
ax.set_ylabel('Unit Probability')

plt.show()
```

#### 3.4.1.3 毛毯图

毛毯图是变量分布的一维表示。它们通常与其他图一起使用以增强可视化效果。图 3.14 显示了一个直方图，上面叠加了密度图，底部是毛毯图。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_179_0.png)

**图 3.14** Seaborn 毛毯图与直方图

```python
rug, ax = plt.subplots()

# plot 2 things into the axes we created
sns.rugplot(data=tips, x="total_bill", ax=ax)
sns.histplot(data=tips, x="total_bill", ax=ax)

ax.set_title("Rug Plot and Histogram of Total Bill")
ax.set_xlabel("Total Bill")
plt.show()
```

#### 3.4.1.4 分布图

较新的 `sns.displot()` 函数允许我们将许多单变量图组合到一个图中。这是旧版 `sns.distplot()` 函数的后继者（注意拼写上的细微差别）。

`sns.displot()` 函数返回一个 `FacetGrid` 对象，而不是一个坐标轴对象，因此我们之前创建图形和绘制坐标轴的方式不适用于这个特定函数。它返回更复杂对象的好处在于它可以同时绘制多个内容。图 3.15 展示了如何将许多分布图组合成一个图形。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_181_0.png)

**图 3.15** Seaborn 分布图，显示直方图、核密度估计图和毛毯图

```python
# the FacetGrid object creates the figure and axes for us
fig = sns.displot(data=tips, x="total_bill", kde=True, rug=True)

fig.set_axis_labels(x_var="Total Bill",
    y_var="Count")
fig.figure.suptitle('Distribution of Total Bill')

plt.show()
```

#### 3.4.1.5 计数图（条形图）

条形图与直方图非常相似，但条形图不是将值分箱以产生分布，而是可用于计数离散变量。Seaborn 将此称为计数图（图 3.16）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_182_0.png)

**图 3.16** Seaborn 计数图（即条形图），使用 viridis 调色板

```python
count, ax = plt.subplots()

# we can use the viridis palette to help
# distinguish the colors
sns.countplot(data=tips, x='day',
palette="viridis", ax=ax)

ax.set_title('Count of days')
ax.set_xlabel('Day of the Week')
ax.set_ylabel('Frequency')

plt.show()
```

> **注意**
>
> viridis 调色板由 Stéfan van der Walt 和 Nathaniel Smith 设计，旨在对色盲友好，并且在灰度下也能区分。他们在 SciPy 2015 会议上展示了这个调色板，“A Better Default Colormap for Matplotlib”
> https://www.youtube.com/watch?v=xAoljeRJ3lU

### 3.4.2 双变量数据

我们现在将使用 seaborn 库来绘制两个变量。

#### 3.4.2.1 散点图

在 seaborn 中创建散点图有几种方式。主要区别在于创建的对象类型，是 Axes 还是 FacetGrid（即图形类型）。`sns.scatterplot()` 返回一个 Axes 对象（图 3.17）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_184_0.png)

**图 3.17** 使用 `sns.scatterplot()` 的 Seaborn 散点图

```python
scatter, ax = plt.subplots()

# use fit_reg=False if you do not want the regression line
sns.scatterplot(data=tips, x='total_bill', y='tip', ax=ax)

ax.set_title('Scatter Plot of Total Bill and Tip')
ax.set_xlabel('Total Bill')
ax.set_ylabel('Tip')

plt.show()
```

我们也可以使用 `sns.regplot()` 创建散点图并绘制回归线（图 3.18）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_185_0.png)

**图 3.18** 使用 `sns.regplot()` 的 Seaborn 散点图

```python
reg, ax = plt.subplots()

# use fit_reg=False if you do not want the
# regression line
sns.regplot(data=tips, x='total_bill', y='tip',
            ax=ax)

ax.set_title('Regression Plot of Total Bill and Tip')
ax.set_xlabel('Total Bill')
ax.set_ylabel('Tip')

plt.show()
```

一个类似的函数 `sns.lmplot()` 也可以创建散点图。在内部，`sns.lmplot()` 调用 `sns.regplot()`，因此 `sns.regplot()` 是一个更通用的绘图函数。主要区别在于 `sns.regplot()` 创建一个 `axes` 对象，而 `sns.lmplot()` 创建一个 `figure` 对象（有关图形各部分的说明，请参见[第 3.2.2 节](#section-3-2-2)）。[图 3.19](#figure-3-19) 创建了一个带有回归线的散点图，但直接创建了 `figure` 对象，类似于[第 3.4.1.4 节](#section-3-4-1-4)中 `sns.displot()` 的 `FacetGrid`。

## 3.4.2.2 联合图

我们也可以使用 `sns.jointplot()` 创建一个包含每个轴上单变量图的散点图（图 3.20）。一个主要区别是 `sns.jointplot()` 不返回坐标轴，因此我们不需要创建一个带有坐标轴的图形来放置我们的图。相反，此函数创建一个 `JointGrid` 对象。如果我们需要访问基础的 `matplotlib` `Figure` 对象，我们使用 `.figure` 属性。

### 总账单和小费的联合图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_189_0.png)

图 3.20 使用 `sns.jointplot()` 的 Seaborn 散点图

```python
# jointplot 为我们创建图形和坐标轴
joint = sns.jointplot(data=tips, x='total_bill',
                      y='tip')

joint.set_axis_labels(xlabel='Total Bill',
                      ylabel='Tip')

# 添加标题并向上移动文本，以免与直方图冲突
joint.figure.suptitle('Joint Plot of Total Bill
and Tip', y=1.03)

plt.show()
```

## 3.4.2.3 六边形分箱图

散点图非常适合比较两个变量。然而，有时点太多，散点图就失去了意义。解决这个问题的一种方法是将图上附近的点分箱并聚合在一起。就像直方图可以将一个变量分箱以创建条形图一样，六边形分箱图可以将两个变量分箱（图 3.21）。这里使用六边形是因为它是覆盖任意二维表面最有效的形状。这是 seaborn 建立在 matplotlib 之上的一个例子，因为 `hexbin()` 是一个 matplotlib 函数。

### 总账单和小费的六边形分箱图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_191_0.png)

图 3.21 使用 `sns.jointplot()` 的 Seaborn 六边形分箱图

```python
# 我们可以使用 kind="hex" 的 jointplot 来创建六边形分箱图
hexbin = sns.jointplot(
    data=tips, x="total_bill", y="tip", kind="hex"
)

hexbin.set_axis_labels(xlabel='Total Bill', ylabel='Tip')
hexbin.figure.suptitle('Hexbin Plot of Total Bill and Tip', y=1.03)

plt.show()
```

## 3.4.2.4 二维密度图

你也可以创建一个二维核密度图。这个过程类似于 `sns.kdeplot()` 的工作方式，不同之处在于它创建了一个跨两个变量的密度图。双变量图可以单独显示（图 3.22）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_193_0.png)

图 3.22 使用 `sns.kdeplot()` 的 Seaborn KDE 图

```python
kde, ax = plt.subplots()

# shade 将填充轮廓线
sns.kdeplot(data=tips, x="total_bill", y="tip",
            shade=True, ax=ax)

ax.set_title('Kernel Density Plot of Total Bill and Tip')
ax.set_xlabel('Total Bill')
ax.set_ylabel('Tip')

plt.show()
```

`sns.jointplot()` 也允许我们创建 KDE 图（图 3.23）。

### 总账单和小费的二维 KDE 图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_195_0.png)

图 3.23 使用 `sns.jointplot()` 的 Seaborn KDE 图

```python
kde2d = sns.jointplot(data=tips, x="total_bill",
y="tip", kind="kde")

kde2d.set_axis_labels(xlabel='Total Bill',
ylabel='Tip')
kde2d.fig.suptitle('2D KDE Plot of Total Bill
and Tip', y=1.03)

plt.show()
```

## 3.4.2.5 条形图

条形图也可用于显示多个变量。默认情况下，`sns.barplot()` 会计算均值（图 3.24），但你可以将任何函数传递给 `estimator` 参数。例如，你可以传递 `np.mean()` 函数来使用 `numpy` 库中的版本计算均值。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_197_0.png)

图 3.24 使用 `np.mean()` 函数的 Seaborn 条形图

```python
import numpy as np

bar, ax = plt.subplots()

# 绘制每个时间值的平均总账单
# 均值使用 numpy 计算
sns.barplot(
    data=tips, x="time", y="total_bill",
    estimator=np.mean, ax=ax
)

ax.set_title('Bar Plot of Average Total Bill for Time of Day')
ax.set_xlabel('Time of Day')
ax.set_ylabel('Average Total Bill')

plt.show()
```

## 3.4.2.6 箱线图

与前面提到的图不同，箱线图（图 3.25）显示多个统计量：最小值、第一四分位数、中位数、第三四分位数、最大值，以及（如果适用）基于四分位距的异常值。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_198_0.png)

图 3.25 按一天中的时间划分的总账单的 Seaborn 箱线图

`sns.boxplot()` 中的 `y` 参数是可选的。如果省略，绘图函数将在图中创建一个单独的箱体。

```python
box, ax = plt.subplots()

# y 是可选的，但 x 必须是一个数值变量
sns.boxplot(data=tips, x='time', y='total_bill', ax=ax)

ax.set_title('Box Plot of Total Bill by Time of Day')
ax.set_xlabel('Time of Day')
ax.set_ylabel('Total Bill')

plt.show()
```

## 3.4.2.7 小提琴图

箱线图是一种经典的统计可视化，但它们可能会掩盖数据的底层分布。小提琴图（图 3.26）可以显示与箱线图相同的值，但将“箱体”绘制为核密度估计。这有助于保留更多关于数据的视觉信息，因为仅绘制汇总统计量可能会产生误导，正如安斯库姆四重奏（第 3.2.1 节）所展示的那样。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_200_0.png)

图 3.26 按一天中的时间划分的总账单的 Seaborn 小提琴图

```python
violin, ax = plt.subplots()

sns.violinplot(data=tips, x='time',
               y='total_bill', ax=ax)

ax.set_title('Violin plot of total bill by time of day')
ax.set_xlabel('Time of day')
ax.set_ylabel('Total Bill')

plt.show()
```

我们现在可以看到小提琴图与箱线图的关系。在图 3.27 中，我们将创建一个包含 2 个坐标轴（即子图）的图形。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_201_0.png)

图 3.27 比较箱线图与小提琴图

```python
# 创建包含 2 个子图的图形
box_violin, (ax1, ax2) = plt.subplots(nrows=1, ncols=2)

sns.boxplot(data=tips, x='time', y='total_bill', ax=ax1)
sns.violinplot(data=tips, x='time', y='total_bill', ax=ax2)

# 设置标题
ax1.set_title('Box Plot')
ax1.set_xlabel('Time of day')
ax1.set_ylabel('Total Bill')

ax2.set_title('Violin Plot')
ax2.set_xlabel('Time of day')
ax2.set_ylabel('Total Bill')

box_violin.suptitle("Comparison of Box Plot with Violin Plot")

# 调整图形间距，使标签不重叠
box_violin.set_tight_layout(True)

plt.show()
```

## 3.4.2.8 成对关系

当你主要拥有数值数据时，可以使用 `sns.pairplot()` 可视化所有成对关系。此函数将在每对变量之间绘制散点图，并为单变量数据绘制直方图（图 3.28）。

### 小费数据的成对关系

![](img/40fbfad1997b6b2e34eabc47ea9ee547_203_0.png)

图 3.28 Seaborn 成对图

```python
fig = sns.pairplot(data=tips)

fig.figure.suptitle(
    'Pairwise Relationships of the Tips Data',
    y=1.03
)

plt.show()
```

使用 `sns.pairplot()` 的一个缺点是存在冗余信息；也就是说，可视化的上半部分与下半部分相同。我们可以使用 `sns.PairGrid()` 来手动分配上半部分和下半部分的图。此图如图 3.29 所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_205_0.png)

图 3.29 上半部分和下半部分具有不同图的 Seaborn 成对图

## 3.4.3 多变量数据

如第3.3.3节所述，绘制多变量数据没有事实上的标准模板。在图中包含更多信息的可能方式是使用颜色、大小或形状来区分数据。

### 3.4.3.1 颜色

当我们使用 `sns.violinplot()` 时，可以传递 `hue` 参数，按 `sex` 为图表着色。我们可以通过让小提琴图的每一半代表不同的 `sex` 来减少冗余信息，如图3.30所示。尝试使用和不使用 `split` 参数运行以下代码。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_207_0.png)

图3.30 带有hue参数的Seaborn小提琴图

点击此处查看代码图片

```python
violin, ax = plt.subplots()

sns.violinplot(
    data=tips,
    x="time",
    y="total_bill",
    hue="smoker", # set color based on smoker variable
    split=True,
    palette="viridis", # palette specifies the colors for hue
    ax=ax,
)

plt.show()
```

`hue` 参数也可以传递给其他各种绘图函数。图3.31展示了其在 `sns.lmplot()` 中的用法。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_208_0.png)

图3.31 带有hue参数的Seaborn lmplot图

点击此处查看代码图片

```python
# note the use of lmplot instead of regplot to return a figure
scatter = sns.lmplot(
    data=tips,
    x="total_bill",
    y="tip",
    hue="smoker",
    fit_reg=False,
    palette="viridis",
)

plt.show()
```

我们可以通过将一个分类变量作为 `hue` 参数传递，使成对图更有意义。图3.32展示了在 `sns.pairplot()` 中的这种方法。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_210_0.png)

图3.32 带有hue参数的Seaborn成对图

点击此处查看代码图片

```python
fig = sns.pairplot(
    tips,
    hue="time",
    palette="viridis",
    height=2, # facet height to make the entire figure smaller
)

plt.show()
```

### 3.4.3.2 大小和形状

处理点大小可以作为向图表添加更多信息的另一种方式。然而，这个选项应该谨慎使用，因为人眼不太擅长比较面积。图3.33展示了在 `sns.scatterplot()` 函数中使用 `hue` 表示颜色和 `size` 表示点大小。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_211_0.png)

图3.33 小费与总账单的散点图，按一天中的时间着色，并按餐桌大小调整点大小

点击此处查看代码图片

```python
fig, ax = plt.subplots()

sns.scatterplot(
    data=tips,
    x="total_bill",
    y="tip",
    hue="time",
    size="size",
    palette="viridis",
    ax=ax,
)

plt.show()
```

## 3.4.4 分面图

如果我们想展示更多变量怎么办？或者如果我们知道可视化需要哪种图表，但想按分类变量制作多个图表怎么办？分面图正是为了满足这些需求而设计的。无需单独对数据进行子集划分并在图中布局坐标轴（如我们在图3.5中所做的那样），seaborn中的分面图可以为你处理这项工作。

要使用分面图，你的数据需要是Hadley Wickham⁶所称的“整洁数据”⁷，其中每一行代表数据中的一个观测值，每一列是一个变量。关于整洁数据的更多内容将在第4章讨论。

6. Hadley Wickham博士：http://hadley.nz

7. 整洁数据论文：http://vita.had.co.nz/papers/tidy-data.pdf

### 3.4.4.1 单个分面变量

图3.34展示了在seaborn中重新创建的图3.5中的Anscombe四重奏数据。在seaborn中创建分面图的技巧是寻找绘图函数中的 `col` 或 `row` 参数。这里，我们使用 `sns.relplot()` 来制作分面散点图（`sns.scatterplot()` 的文档也指出，对于分面图应使用 `sns.relplot()`）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_213_0.png)

图3.34 带有分面的Seaborn Anscombe图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_214_0.png)

图3.35 带有hue、style和分面的Seaborn tips散点图

点击此处查看代码图片

```python
anscombe_plot = sns.relplot(
    data=anscombe,
    x="x",
    y="y",
    kind="scatter",
    col="data set",
    col_wrap=2,
    height=2,
    aspect=1.6, # aspect ratio of each facet
)

anscombe_plot.figure.set_tight_layout(True)
plt.show()
```

`col` 参数是图表将按其进行分面的变量，`col_wrap` 参数创建一个包含两列的图表。如果我们不使用 `col_wrap` 参数，所有四个图表将绘制在同一行中。

### 3.4.4.2 两个分面变量

我们可以在此基础上，将两个分类变量纳入分面图中。额外的分类变量可以传递给 `hue`、`style` 等参数。

点击此处查看代码图片

```python
colors = {
    "Yes": "#f1a340", # orange
    "No" : "#998ec3", # purple
}
# make the faceted scatter plot
# this is the only part that is needed to draw the figure
facet2 = sns.relplot(
    data=tips,
    x="total_bill",
    y="tip",
    hue="smoker",
    style="sex",
    kind="scatter",
    col="day",
    row="time",
    palette=colors,
    height=1.7, # adjusted to fit figure on page
)

# below is to make the plot pretty
# adjust facet titles
facet2.set_titles(
    row_template="{row_name}",
    col_template="{col_name}"
)

# adjust the legend to not have it overlap the figure
sns.move_legend(
    facet2,
    loc="lower center",
    bbox_to_anchor=(0.5, 1),
    ncol=2, #number legend columns
    title=None, #legend title
    frameon=False, #remove frame (i.e., border box) around legend
)

facet2.figure.set_tight_layout(True)

plt.show()
```

### 3.4.4.3 手动创建分面图

我们在 `seaborn` 中创建的许多图表都是坐标轴级函数。这意味着并非每个绘图函数都有用于分面的 `col` 和 `col_wrap` 参数。相反，我们必须创建一个 `FacetGrid`，它知道要按哪个变量进行分面，然后为每个分面提供单独的绘图代码。图3.36展示了我们手动创建的分面图。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_217_0.png)

**图3.36 手动创建分面的Seaborn图**

> **警告**

如果可以，请使用返回带有 `row` 和 `col` 参数的图表对象的 `seaborn` 绘图函数之一来进行分面（例如，`sns.relplot()` 或 `sns.catplot()`）。你应该选择使用这些函数，而不是手动创建 `FacetGrid` 对象。许多 `seaborn` 绘图函数在你想进行分面时，会指向另一个不同的 `seaborn` 函数。

点击此处查看代码图片

```python
# create the FacetGrid
facet = sns.FacetGrid(tips, col='time')

# for each value in time, plot a histogram of total bill
# you pass in parameters as if you were passing them directly
# into sns.histplot()
facet.map(sns.histplot, 'total_bill')
plt.show()
```

各个分面不必是单变量图，如图3.37所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_218_0.png)

图3.37 手动创建的包含多个变量的分面Seaborn图

点击此处查看代码图片

```python
facet = sns.FacetGrid(
    tips, col='day', hue='sex', palette="viridis"
)
facet.map(plt.scatter, 'total_bill', 'tip')
facet.add_legend()
plt.show()
```

使用分面图的另一件事是，可以让一个变量在x轴上分面，另一个变量在y轴上分面。我们通过传递 `row` 参数来实现这一点。结果如图3.38所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_220_0.png)

图3.38 手动创建的具有两个变量的分面Seaborn图

点击此处查看代码图片

facet = sns.FacetGrid(
    tips, col='time', row='smoker', hue='sex',
    palette="viridis"
)
facet.map(plt.scatter, 'total_bill', 'tip')
plt.show()

如果你不希望所有的 `hue` 元素都重叠（即，你希望在散点图中实现这种行为，但在小提琴图中不希望），可以使用 `sns.catplot()` 函数。结果如 [图 3.39](Figure 3.39) 所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_222_0.png)

图 3.39 使用手动创建的分面和两个非重叠变量的 Seaborn 图

```python
facet = sns.catplot(
    x="day",
    y="total_bill",
    hue="sex",
    data=tips,
    row="smoker",
    col="time",
    kind="violin",
)
plt.show()
```

## 3.4.5 Seaborn 样式和主题

本章中展示的 `seaborn` 图都使用了默认的绘图样式。我们可以使用 `sns.set_style` 函数来更改绘图样式。通常，此函数在代码顶部只运行一次；所有后续绘图都将使用相同的样式集。

### 3.4.5.1 样式

`seaborn` 自带的样式有 `darkgrid`、`whitegrid`、`dark`、`white` 和 `ticks`。图 3.40 展示了一个基础图，图 3.41 展示了使用 `whitegrid` 样式的图。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_224_0.png)

图 3.40 使用默认 seaborn 样式的基础小提琴图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_225_0.png)

**图 3.41** 使用 "darkgrid" seaborn 样式的小提琴图

`with` 代码块允许我们临时使用一种样式，而不将其设置为所有后续绘图的默认样式。如果你想将样式设置为默认值，应使用 `sns.set_style("whitegrid")` 而不是 `with` 代码块。

[点击此处查看代码图片](http://example.com)

```python
# initial plot for comparison
fig, ax = plt.subplots()
sns.violinplot(
    data=tips, x="time", y="total_bill",
    hue="sex", split=True, ax=ax
)
plt.show()

# Use this to set a global default style
# sns.set_style("whitegrid")

# temporarily set style and plot
# remove the with line + indentation if using
sns.set_style()
with sns.axes_style("darkgrid"):
    fig, ax = plt.subplots()
    sns.violinplot(
        data=tips, x="time", y="total_bill",
        hue="sex", split=True, ax=ax
    )

plt.show()
```

以下代码展示了所有样式的外观（图 3.42）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_227_0.png)

图 3.42 所有 seaborn 样式

点击此处查看代码图片

```python
seaborn_styles = ["darkgrid", "whitegrid",
"dark", "white", "ticks"]

fig = plt.figure()
for idx, style in enumerate(seaborn_styles):
    plot_position = idx + 1
    with sns.axes_style(style):
        ax = fig.add_subplot(2, 3, plot_position)
        violin = sns.violinplot(
            data=tips, x="time", y="total_bill", ax=ax
        )
        violin.set_title(style)
fig.set_tight_layout(True)
plt.show()
```

### 3.4.5.2 绘图上下文

`seaborn` 库提供了一组上下文，可以快速调整图形的各个部分（文本大小、线宽、坐标轴刻度大小等），以适应不同的“上下文”。本章使用 `"paper"` 上下文，因为它适用于印刷文本，但默认上下文是 `"notebook"`。下面您将看到每个上下文设置的各种参数，[图 3.43](#figure-343) 展示了每个上下文的快速预览。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_228_0.png)

**图 3.43** seaborn 图形上下文示例

点击此处查看代码图片

```python
contexts = pd.DataFrame(
    {
        "paper": sns.plotting_context("paper"),
        "notebook": sns.plotting_context("notebook"),
        "talk": sns.plotting_context("talk"),
        "poster": sns.plotting_context("poster"),
    }
)
print(contexts)
```

| | paper | notebook | talk | poster |
|---|---|---|---|---|
| axes.linewidth | 1.0 | 1.25 | 1.875 | 2.5 |
| grid.linewidth | 0.8 | 1.00 | 1.500 | 2.0 |
| lines.linewidth | 1.2 | 1.50 | 2.250 | 3.0 |
| lines.markersize | 4.8 | 6.00 | 9.000 | 12.0 |
| patch.linewidth | 0.8 | 1.00 | 1.500 | 2.0 |
| xtick.major.width | 1.0 | 1.25 | 1.875 | 2.5 |
| ytick.major.width | 1.0 | 1.25 | 1.875 | 2.5 |
| xtick.minor.width | 0.8 | 1.00 | 1.500 | 2.0 |
| ytick.minor.width | 0.8 | 1.00 | 1.500 | 2.0 |
| xtick.major.size | 4.8 | 6.00 | 9.000 | 12.0 |
| ytick.major.size | 4.8 | 6.00 | 9.000 | 12.0 |
| xtick.minor.size | 3.2 | 4.00 | 6.000 | 8.0 |
| ytick.minor.size | 3.2 | 4.00 | 6.000 | 8.0 |
| font.size | 9.6 | 12.00 | 18.000 | 24.0 |
| axes.labelsize | 9.6 | 12.00 | 18.000 | 24.0 |
| axes.titlesize | 9.6 | 12.00 | 18.000 | 24.0 |
| xtick.labelsize | 8.8 | 11.00 | 16.500 | 22.0 |
| ytick.labelsize | 8.8 | 11.00 | 16.500 | 22.0 |
| legend.fontsize | 8.8 | 11.00 | 16.500 | 22.0 |
| legend.title_fontsize | 9.6 | 12.00 | 18.000 | 24.0 |

```python
context_styles = contexts.columns

fig = plt.figure()
for idx, context in enumerate(context_styles):
    plot_position = idx + 1
    with sns.plotting_context(context):
        ax = fig.add_subplot(2, 2, plot_position)
        violin = sns.violinplot(
            data=tips, x="time", y="total_bill", ax=ax
        )
        violin.set_title(context)
fig.set_tight_layout(True)
plt.show()
```

## 3.4.6 如何阅读 Seaborn 文档

在本章讨论 seaborn 绘图的过程中，我们谈到了 matplotlib 库提供的不同绘图对象，主要是 Axes 和 Figure 对象。对于所有基于 matplotlib 构建的绘图库，了解如何阅读文档的各个方面非常重要，这样你就可以根据自己的喜好自定义绘图。
让我们以第 3.4.2.7 节和第 3.4.2.8 节中的小提琴图（图 3.27）和配对图（图 3.28）为例，说明如何查阅对象文档。

### 3.4.6.1 Matplotlib Axes 对象

图 3.27 的代码片段如下：

点击此处查看代码图片

```python
box_violin, (ax1, ax2) = plt.subplots(nrows=1, ncols=2)

sns.boxplot(data=tips, x='time', y='total_bill', ax=ax1)
sns.violinplot(data=tips, x='time', y='total_bill', ax=ax2)

ax1.set_title('Box Plot')
ax1.set_xlabel('Time of day')
ax1.set_ylabel('Total Bill')

ax2.set_title('Violin Plot')
ax2.set_xlabel('Time of day')
ax2.set_ylabel('Total Bill')

box_violin.suptitle("Comparison of Box Plot with Violin Plot")

box_violin.set_tight_layout(True)
plt.show()
```

在这个特定的例子中，如果我们查阅 `sns.violinplot()` 的文档，我们会看到该函数返回一个 matplotlib Axes 对象。

Returns ax : matplotlib Axes

[点击此处查看代码图片](http://example.com)

Returns the Axes object with the plot drawn onto it.

我们也可以确认我们创建的 `ax2` 对象是一个 Axes 对象：

[点击此处查看代码图片](http://example.com)

```python
print(type(ax2))
```

```
<class 'matplotlib.axes._subplots.AxesSubplot'>
```

由于 `Axes` 对象来自 `matplotlib`，如果我们想在 `sns.violinplot()` 函数之外对图形进行额外调整，我们需要查阅 `matplotlib.axes` 文档。⁸ 这里是你可以找到用于创建图形标题的 `.set_title()` 方法文档的地方。

8. Axes API 文档：
https://matplotlib.org/stable/api/axes_api.html#module-matplotlib.axes

### 3.4.6.2 Matplotlib Figure 对象

使用上面重现的图 3.27 的相同代码，我们可以查看我们创建的 `box_violin` 对象的 `type()`，并查阅 `Figure` 文档。⁹

9. Figure API 文档：
https://matplotlib.org/stable/api/figure_api.html#module-matplotlib.figure

点击此处查看代码图片

```python
print(type(box_violin))
```

```
<class 'matplotlib.figure.Figure'>
```

在这里我们可以找到用于向图形添加整体标题的 `.suptitle()` 方法。

### 3.4.6.3 自定义 Seaborn 对象

图 3.28 的代码重现如下：

点击此处查看代码图片

```python
fig = sns.pairplot(data=tips)
fig.figure.suptitle(
    'Pairwise Relationships of the Tips Data',
    y=1.03
)
plt.show()
```

这是一个 seaborn 特有对象的示例，即 PairGrid 对象。10

10. seaborn.PairGrid 文档：https://seaborn.pydata.org/generated/seaborn.PairGrid.html

点击此处查看代码图片

```python
print(type(fig))
```

```
<class 'seaborn.axisgrid.PairGrid'>
```

如果我们向下滚动到文档页面的底部，我们可以看到 PairGrid 对象的所有属性和方法。然而，我们知道 `.suptitle()` 是一个 matplotlib.Figure 方法。从页面底部的 API 文档中，我们可以看到如何通过使用 `.figure` 属性来访问底层的 Figure 对象。这就是为什么我们需要编写 `.figure.suptitle()` 来获取 sns.FacetGrid 对象，访问 matplotlib.Figure 对象，然后调用 `.subtitle()` 方法。

## 3.4.7 下一代 Seaborn 接口

有一个新的 seaborn 接口正在开发中。11 然而，在撰写本文时，下一代接口尚未正式发布。当正式更改发生且 API 稳定时，本书网站将提供 seaborn 部分的更新代码。12

## 3.5 Pandas 绘图方法

Pandas 对象也自带绘图函数。与 seaborn 类似，Pandas 内置的绘图函数只是对 matplotlib 的封装，并预设了默认值。通常，使用 Pandas 绘图遵循 `DataFrame.plot.<PLOT_TYPE>` 或 `Series.plot.<PLOT_TYPE>` 方法。

### 3.5.1 直方图

可以使用 `Series.plot.hist()`（图 3.44）或 `DataFrame.plot.hist()`（图 3.45）函数创建直方图。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_235_0.png)

图 3.44 Pandas Series 的直方图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_236_0.png)

**图 3.45 Pandas DataFrame 的直方图**

[点击此处查看代码图片](#)

```python
# 在 Series 上
fig, ax = plt.subplots()
tips['total_bill'].plot.hist(ax=ax)
plt.show()

# 在 DataFrame 上
# 设置 alpha 通道透明度以查看
# 重叠的条形图
fig, ax = plt.subplots()
tips[['total_bill', 'tip']].plot.hist(alpha=0.5,
bins=20, ax=ax)
plt.show()
```

### 3.5.2 密度图

可以使用 `DataFrame.plot.kde()` 函数（[图 3.46](#)）创建核密度估计（密度）图。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_237_0.png)

图 3.46 Pandas KDE 图

```python
fig, ax = plt.subplots()
tips['tip'].plot.kde(ax=ax)
plt.show()
```

### 3.5.3 散点图

使用 `DataFrame.plot.scatter()` 函数（[图 3.47](#)）创建散点图。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_238_0.png)

图 3.47 Pandas 散点图

[点击此处查看代码图片](#)

```python
fig, ax = plt.subplots()
tips.plot.scatter(x='total_bill', y='tip',
ax=ax)
plt.show()
```

### 3.5.4 六边形分箱图

使用 `DataFrame.plot.hexbin()` 函数（[图 3.48](#)）创建六边形分箱图。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_239_0.png)

[点击此处查看代码图片](#)

```python
fig, ax = plt.subplots()
tips.plot.hexbin(x='total_bill', y='tip', ax=ax)
plt.show()
```

可以通过 `gridsize` 参数调整网格大小（[图 3.49](#)）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_240_0.png)

图 3.49 修改了网格大小的 Pandas 六边形分箱图

[点击此处查看代码图片](#)

```python
fig, ax = plt.subplots()
tips.plot.hexbin(x='total_bill', y='tip',
gridsize=10, ax=ax)
plt.show()
```

### 3.5.5 箱线图

使用 `DataFrame.plot.box()` 函数（图 3.50）创建箱线图。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_241_0.png)

图 3.50 Pandas 箱线图

```python
fig, ax = plt.subplots()
ax = tips.plot.box(ax=ax)
plt.show()
```

## 结论

数据可视化是探索性数据分析和数据展示不可或缺的一部分。本章介绍了探索和展示数据的各种方法。随着本书的深入，我们将学习更复杂的可视化技术。

互联网上有大量关于绘图和可视化的资源。`seaborn` 文档、Pandas 可视化文档和 `matplotlib` 文档都提供了进一步调整图表的方法（例如，颜色、线条粗细、图例位置、图表注释）。其他资源包括 `colorbrewer`，它可以帮助选择好的配色方案。本章提到的绘图库也有各种配色方案，可用于突出显示可视化内容。

# 4 整洁数据

R 社区中较为知名的成员之一，Hadley Wickham 博士¹，在一篇《统计软件杂志》论文²中引入了**整洁数据**的概念。整洁数据是一种构建数据集的框架，使其易于分析和可视化。可以将其视为清理数据时应追求的目标。一旦理解了整洁数据是什么，这些知识将使你的数据分析、可视化和收集工作变得更加容易。

1. Hadley Wickham 博士：[http://hadley.nz](http://hadley.nz)
2. 整洁数据论文：[http://vita.had.co.nz/papers/tidy-data.pdf](http://vita.had.co.nz/papers/tidy-data.pdf)

什么是整洁数据？Hadley Wickham 的论文将其定义为满足以下标准：(1) 每行是一个观测，(2) 每列是一个变量，(3) 每种观测单元类型构成一个表。

来自 R4DS 书籍³ 的更新定义侧重于单个数据集（即表）：

3. R For Data Science 书籍：[https://r4ds.had.co.nz/tidy-data.html](https://r4ds.had.co.nz/tidy-data.html)

1. 每个变量必须有自己的列。
2. 每个观测必须有自己的行。
3. 每个值必须有自己的单元格。

本章通过 Wickham 论文中的示例，介绍了整理数据的各种方法。

## 学习目标

本章的概念图可在[图 A.4](Figure A.4)中找到。

-   识别整洁数据的组成部分
-   识别常见的数据错误
-   使用函数和方法处理和整理数据

## 关于本章的说明

本章使用的数据在加载到 Pandas（[第 9 章](Chapter 9)）时会有 `NaN` 缺失值。在原始 CSV 文件中，它们显示为空值。我通常尽量避免在书中进行前向引用，但我认为整洁数据的概念值得在书中更早的位置介绍，因为它对于我们应该如何从技术上（而非伦理上）思考数据至关重要，因此本章被移到了书的前面，而无需先介绍更详细的数据处理步骤。我本可以更改数据集使其没有缺失值，但选择不这样做，因为 (1) 这将不再遵循 Wickham 的“整洁数据”论文中使用的数据，(2) 这将是一个不太真实的数据集。

## 4.1 列包含值，而非变量

数据可能包含值而非变量的列。这通常是数据收集和展示的便捷格式。

### 4.1.1 固定一列

我们将使用皮尤研究中心关于美国收入和宗教的数据来说明如何处理包含值而非变量的列。

[点击此处查看代码图片](#)

```python
import pandas as pd
pew = pd.read_csv('data/pew.csv')
```

当我们查看这个数据集时，可以看到并非每一列都是变量。与收入相关的值分散在多个列中。所示格式在表格中展示数据时是一个很好的选择，但对于数据分析，应该重塑表格，以便我们拥有宗教、收入和计数变量。

[点击此处查看代码图片](#)

```python
# 仅显示前几列
print(pew.iloc[:, 0:5])
```

| | religion | <$10k | $10-20k | $20-30k | $30-40k |
|---|---|---|---|---|---|
| 0 | Agnostic | 27 | 34 | 60 | 81 |
| 1 | Atheist | 12 | 27 | 37 | 52 |
| 2 | Buddhist | 27 | 21 | 30 | 34 |
| 3 | Catholic | 418 | 617 | 732 | 670 |
| 4 | Don't know/refused | 15 | 14 | 15 | 11 |
| ... | ... | ... | ... | ... | ... |
| 13 | Orthodox | 13 | 17 | 23 | 32 |
| 14 | Other Christian | 9 | 7 | 11 | 13 |
| 15 | Other Faiths | 20 | 33 | 40 | 46 |
| 16 | Other World Religions | 5 | 2 | 3 | 4 |
| 17 | Unaffiliated | 217 | 299 | 374 | 491 |

[18 行 x 5 列]

这种数据视图也被称为“宽”数据。要将其转换为“长”的整洁数据格式，我们需要对数据框进行逆透视/融化/聚集（取决于我们使用的统计编程语言）。

> **注意**
>
> 我通常使用 R 世界中的术语，用“透视”来指代从宽数据到长数据以及反向转换。我通常会用“透视更长”来指定从宽数据到长数据的方向，用“透视更宽”来指定从长数据到宽数据的方向。
>
> 在本章中，“透视更长”将指数据框的 `.melt()` 方法，“透视更宽”将指数据框的 `.pivot()` 方法。

Pandas `DataFrames` 有一个名为 `.melt()` 的方法，可以将数据框重塑为整洁格式，它接受几个参数：

-   `id_vars` 是一个容器（列表、元组、ndarray），表示将保持不变的变量。
-   `value_vars` 标识你想要融化（或逆透视）的列。默认情况下，它会融化 `id_vars` 参数中未指定的所有列。
-   `var_name` 是一个字符串，用于 `value_vars` 被融化后的新列名。默认情况下，它将被命名为 `variable`。
-   `value_name` 是一个字符串，用于表示 `var_name` 的值的新列名。默认情况下，它将被命名为 `value`。

[点击此处查看代码图片](#)

```python
# 我们不需要指定 value_vars，因为我们想要透视
```

# 除“religion”列外的所有列
pew_long = pew.melt(id_vars='religion')

print(pew_long)

| | religion | variable | value |
|---|---|---|---|
| 0 | Agnostic | <$10k | 27 |
| 1 | Atheist | <$10k | 12 |
| 2 | Buddhist | <$10k | 27 |
| 3 | Catholic | <$10k | 418 |
| 4 | Don't know/refused | <$10k | 15 |
| ... | ... | ... | ... |
| 175 | Orthodox | Don't know/refused | 73 |
| 176 | Other Christian | Don't know/refused | 18 |
| 177 | Other Faiths | Don't know/refused | 71 |
| 178 | Other World Religions | Don't know/refused | 8 |
| 179 | Unaffiliated | Don't know/refused | 597 |

[180 rows x 3 columns]

> **注意**
`.melt()` 方法也作为 pandas 函数 `pd.melt()` 存在。
以下两行代码是等价的：

```python
# melt 方法
pew_long = pew.melt(id_vars='religion')

# melt 函数
pew_long = pd.melt(pew, id_vars='religion')
```

在内部，`.melt()` 方法将函数调用重定向到 Pandas 的 `pd.melt()` 函数。`.melt()` 方法的表示法是为了使 Pandas API 更加一致，同时也允许我们进行方法链式调用（附录 U）。

我们可以更改默认值，以便为熔化/透视后的列命名。

```python
pew_long = pew.melt(
    id_vars="religion", var_name="income",
    value_name="count"
)

print(pew_long)
```

| | religion | income | count |
|---|---|---|---|
| 0 | Agnostic | <$10k | 27 |
| 1 | Atheist | <$10k | 12 |
| 2 | Buddhist | <$10k | 27 |
| 3 | Catholic | <$10k | 418 |
| 4 | Don't know/refused | <$10k | 15 |
| ... | ... | ... | ... |
| 175 | Orthodox | Don't know/refused | 73 |
| 176 | Other Christian | Don't know/refused | 18 |
| 177 | Other Faiths | Don't know/refused | 71 |
| 178 | Other World Religions | Don't know/refused | 8 |
| 179 | Unaffiliated | Don't know/refused | 597 |

[180 rows x 3 columns]

### 4.1.2 保持多列固定

并非每个数据集都有一列可以保持不动，而你对其他列进行透视。例如，考虑 Billboard 数据集。

```python
billboard = pd.read_csv('data/billboard.csv')

# 查看前几行和前几列
print(billboard.iloc[0:5, 0:16])
```

| | year | artist | track | time | date.entered | wk1 | wk2 | wk3 | wk4 | wk5 | wk6 | wk7 | wk8 | wk9 | wk10 | wk11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | 87 | 82.0 | 72.0 | 77.0 | 87.0 | 94.0 | 99.0 | NaN | NaN | NaN | NaN |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2000-09-02 | 91 | 87.0 | 92.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 2000-04-08 | 81 | 70.0 | 68.0 | 67.0 | 66.0 | 57.0 | 54.0 | 53.0 | 51.0 | 51.0 | 51.0 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | 76 | 76.0 | 72.0 | 69.0 | 67.0 | 65.0 | 55.0 | 59.0 | 62.0 | 61.0 | 61.0 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 2000-04-15 | 57 | 34.0 | 25.0 | 17.0 | 17.0 | 31.0 | 36.0 | 49.0 | 53.0 | 57.0 | 64.0 |

你可以看到，这里每周都有自己的列。同样，这种数据形式本身没有*问题*。以这种形式输入数据可能很容易，而且当数据以表格形式呈现时，理解其含义也快得多。然而，有时你可能需要熔化数据。例如，如果你想创建每周评分的分面图，分面变量就需要是数据框中的一列。

```python
# 使用列表来引用多个变量
billboard_long = billboard.melt(
    id_vars=["year", "artist", "track", "time",
             "date.entered"],
    var_name="week",
    value_name="rating",
)

print(billboard_long)
```

| | year | artist | track | time | date.entered | week | rating |
|---|---|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk1 | 87.0 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2000-09-02 | wk1 | 91.0 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 2000-04-08 | wk1 | 81.0 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk1 | 76.0 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 2000-04-15 | wk1 | 57.0 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 24087 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 | 2000-04-29 | wk76 | NaN |
| 24088 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 | 2000-04-01 | wk76 | NaN |
| 24089 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 | 2000-03-18 | wk76 | NaN |
| 24090 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 | 2000-09-02 | wk76 | NaN |
| 24091 | 2000 | matchbox twenty | Bent | 4:12 | 2000-04-29 | wk76 | NaN |

[24092 rows x 7 columns]

## 4.2 列包含多个变量

有时数据集中的列可能代表多个变量。例如，在处理健康数据时，这种格式很常见。为了说明这种情况，让我们看看 Ebola 数据集。

```python
ebola = pd.read_csv('data/country_timeseries.csv')
print(ebola.columns)
```

```
Index(['Date', 'Day', 'Cases_Guinea', 'Cases_Liberia',
       'Cases_SierraLeone', 'Cases_Nigeria', 'Cases_Senegal',
       'Cases_UnitedStates', 'Cases_Spain', 'Cases_Mali',
       'Deaths_Guinea', 'Deaths_Liberia', 'Deaths_SierraLeone',
       'Deaths_Nigeria', 'Deaths_Senegal', 'Deaths_UnitedStates',
       'Deaths_Spain', 'Deaths_Mali'],
      dtype='object')
```

```python
# 打印选定的行和列
print(ebola.iloc[:5, [0, 1, 2, 10]])
```

| | Date | Day | Cases_Guinea | Deaths_Guinea |
|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | 1786.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | 1781.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 1767.0 |
| 3 | 1/2/2015 | 286 | NaN | NaN |
| 4 | 12/31/2014 | 284 | 2730.0 | 1739.0 |

列名 `Cases_Guinea` 和 `Deaths_Guinea` 实际上包含两个变量：个体状态（分别是病例和死亡）以及国家名称（几内亚）。数据也以宽格式排列，需要使用 `.melt()` 方法进行重塑。

首先，让我们解决我们已知如何解决的问题，将数据熔化成长格式。

```python
ebola_long = ebola.melt(id_vars=['Date', 'Day'])

print(ebola_long)
```

| | Date | Day | variable | value |
|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | Cases_Guinea | 2776.0 |
| 1 | 1/4/2015 | 288 | Cases_Guinea | 2775.0 |
| 2 | 1/3/2015 | 287 | Cases_Guinea | 2769.0 |
| 3 | 1/2/2015 | 286 | Cases_Guinea | NaN |
| 4 | 12/31/2014 | 284 | Cases_Guinea | 2730.0 |
| ... | ... | ... | ... | ... |
| 1947 | 3/27/2014 | 5 | Deaths_Mali | NaN |
| 1948 | 3/26/2014 | 4 | Deaths_Mali | NaN |
| 1949 | 3/25/2014 | 3 | Deaths_Mali | NaN |
| 1950 | 3/24/2014 | 2 | Deaths_Mali | NaN |
| 1951 | 3/22/2014 | 0 | Deaths_Mali | NaN |

[1952 rows x 4 columns]

从概念上讲，感兴趣的列可以根据列名中的下划线 `_` 进行拆分。第一部分将成为新的状态列，第二部分将成为新的国家列。这将需要在 Python 中进行一些字符串解析和拆分（更多内容见[第 11 章](Chapter 11)）。在 Python 中，字符串是一个对象，类似于 Pandas 有 `Series` 和 `DataFrame` 对象。[第 2 章](Chapter 2)展示了 `Series` 可以有 `.mean()` 等方法，`DataFrame` 可以有 `.to_csv()` 等方法。字符串也有方法。在本例中，我们将使用 `.split()` 方法，该方法接受一个字符串并根据给定的分隔符将其“拆分”。默认情况下，`.split()` 会根据空格拆分字符串，但在我们的示例中，我们可以传入下划线 `_`。要访问字符串方法，我们需要使用 `.str.` 属性。`.str.` 是一种特殊类型的属性，Pandas 称之为“访问器”，因为它可以“访问”字符串方法（更多关于字符串的内容见[第 11 章](Chapter 11)）。访问 Python 字符串方法允许我们处理整个列。这将是分离存储在每个值中的多个信息位的关键。

### 4.2.1 逐个拆分并添加列

我们可以使用 `.str` 访问器调用 `.split()` 方法，并传入下划线作为分隔符。

点击此处查看代码图片

```python
# 获取 variable 列
# 访问字符串方法
# 并根据分隔符拆分该列
variable_split = ebola_long.variable.str.split('_')

print(variable_split[:5])
```

```
0    [Cases, Guinea]
1    [Cases, Guinea]
2    [Cases, Guinea]
3    [Cases, Guinea]
4    [Cases, Guinea]
Name: variable, dtype: object
```

在下划线处拆分后，值以列表形式返回。我们可以通过以下方式判断这是一个列表：

1.  了解 Python 基础字符串对象上的 `.split()` 方法⁴
2.  直观地看到输出中的方括号 [ ]
3.  获取 `Series` 中某个元素的 `type()`

4.  字符串 `.split()` 文档：https://docs.python.org/3/library/stdtypes.html#str.split

点击此处查看代码图片

```python
# 整个容器
print(type(variable_split))
```

```
<class 'pandas.core.series.Series'>
```

```python
# 容器中的第一个元素
print(type(variable_split[0]))
```

```
<class 'list'>
```

现在该列已被拆分成多个部分，下一步是将这些部分分配到新列中。然而，首先我们需要提取所有索引为 0 的元素作为 status 列，以及索引为 1 的元素作为 country 列。为此，我们需要再次访问字符串方法，然后使用 `.get()` 方法为每一行“获取”我们想要的索引。

点击此处查看代码图片

```python
status_values = variable_split.str.get(0)
country_values = variable_split.str.get(1)
```

```python
print(status_values)
```

```
0 Cases
1 Cases
2 Cases
3 Cases
4 Cases
...
1947 Deaths
1948 Deaths
1949 Deaths
1950 Deaths
1951 Deaths
Name: variable, Length: 1952, dtype: object
```

现在我们有了想要的向量，可以将它们添加到数据框中。

点击此处查看代码图片

```python
ebola_long['status'] = status_values
ebola_long['country'] = country_values

print(ebola_long)
```

| | Date | Day | variable | value | status | country |
|---|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | Cases_Guinea | 2776.0 | Cases | Guinea |
| 1 | 1/4/2015 | 288 | Cases_Guinea | 2775.0 | Cases | Guinea |
| 2 | 1/3/2015 | 287 | Cases_Guinea | 2769.0 | Cases | Guinea |
| 3 | 1/2/2015 | 286 | Cases_Guinea | NaN | Cases | Guinea |
| 4 | 12/31/2014 | 284 | Cases_Guinea | 2730.0 | Cases | Guinea |
| ... | ... | ... | ... | ... | ... | ... |
| 1947 | 3/27/2014 | 5 | Deaths_Mali | NaN | Deaths | Mali |
| 1948 | 3/26/2014 | 4 | Deaths_Mali | NaN | Deaths | Mali |
| 1949 | 3/25/2014 | 3 | Deaths_Mali | NaN | Deaths | Mali |
| 1950 | 3/24/2014 | 2 | Deaths_Mali | NaN | Deaths | Mali |
| 1951 | 3/22/2014 | 0 | Deaths_Mali | NaN | Deaths | Mali |

[1952 行 x 6 列]

### 4.2.2 单步拆分与合并

实际上，我们可以在单步中完成上述操作。如果我们查看 `.str.split()` 方法的文档（可以通过访问 Pandas API 文档 > Series > 字符串处理 (.str.) > .split() 方法⁵ 找到），有一个名为 `expand` 的参数，默认值为 `False`，但当我们将其设置为 `True` 时，它将返回一个 DataFrame，其中拆分结果的每个部分都在单独的列中，而不是一个包含列表容器的 Series。

5. Series.str.split() 方法文档：https://pandas.pydata.org/docs/reference/api/pandas.Series.str.split.html#pandas.Series.str.split

点击此处查看代码图片

```python
# 重置我们的 ebola_long 数据
ebola_long = ebola.melt(id_vars=['Date', 'Day'])

# 使用 expand 参数将列按 _ 拆分为数据框
variable_split = ebola_long.variable.str.split('_', expand=True)

print(variable_split)
```

```
        0       1
0   Cases  Guinea
1   Cases  Guinea
2   Cases  Guinea
3   Cases  Guinea
4   Cases  Guinea
...    ...     ...
1947  Deaths     Mali
1948  Deaths     Mali
1949  Deaths     Mali
1950  Deaths     Mali
1951  Deaths     Mali

[1952 行 x 2 列]
```

至此，我们实际上可以使用 Python 和 Pandas 的多重赋值特性（[附录 Q](https://example.com)），将新拆分的列直接赋值给原始 `DataFrame`。由于我们的输出 `variable_split` 返回了一个包含两列的 `DataFrame`，我们可以为 `ebola_long` `DataFrame` 赋值两个新列。

点击此处查看代码图片

```python
ebola_long[['status', 'country']] = variable_split

print(ebola_long)
```

```
          Date  Day        variable  value  status country
0      1/5/2015  289  Cases_Guinea  2776.0   Cases  Guinea
1      1/4/2015  288  Cases_Guinea  2775.0   Cases  Guinea
2      1/3/2015  287  Cases_Guinea  2769.0   Cases  Guinea
3      1/2/2015  286  Cases_Guinea       NaN   Cases  Guinea
4     12/31/2014  284  Cases_Guinea  2730.0   Cases  Guinea
...          ...  ...            ...       ...     ...     ...
1947   3/27/2014    5    Deaths_Mali       NaN  Deaths    Mali
1948   3/26/2014    4    Deaths_Mali       NaN  Deaths    Mali
1949   3/25/2014    3    Deaths_Mali       NaN  Deaths    Mali
1950   3/24/2014    2    Deaths_Mali       NaN  Deaths    Mali
1951   3/22/2014    0    Deaths_Mali       NaN  Deaths    Mali

[1952 行 x 6 列]
```

你也可以选择使用连接（`pd.concat()`）函数调用来完成此操作（[第 6 章](#)）。

## 4.3 变量同时存在于行和列中

有时，数据的格式会使得变量同时存在于行和列中——也就是说，以本章前面章节描述的格式的某种组合形式存在。整理此类数据所需的大部分方法已经介绍过（`.melt()` 和使用 `.str.` 访问器属性进行的一些字符串解析）。接下来需要展示的是，如果一列数据实际上包含两个变量而不是一个变量时会发生什么。在这种情况下，我们必须将变量“透视”到单独的列中，即从长格式数据转换为宽格式数据。

点击此处查看代码图片

```python
weather = pd.read_csv('data/weather.csv')
print(weather.iloc[:5, :11])
```

```
        id  year  month element    d1    d2    d3    d4    d5    d6    d7
0  MX17004  2010      1    tmax   NaN   NaN   NaN   NaN   NaN   NaN   NaN
1  MX17004  2010      1    tmin   NaN   NaN   NaN   NaN   NaN   NaN   NaN
2  MX17004  2010      2    tmax   NaN  27.3  24.1   NaN   NaN   NaN   NaN
3  MX17004  2010      2    tmin   NaN  14.4  14.4   NaN   NaN   NaN   NaN
4  MX17004  2010      3    tmax   NaN   NaN   NaN  32.1   NaN   NaN   NaN
```

天气数据包括每月（month）每天（d1, d2, ..., d31）记录的最低（tmin）和最高（tmax）温度。element 列包含需要被透视（pivot wider）以成为新列的变量，而日期变量需要被融合（melt）成行值。

同样，当前格式的数据本身没有问题。它只是不适合进行分析，尽管这种格式在报告中展示数据时可能很有帮助。让我们先修复日期值。

点击此处查看代码图片

```python
weather_melt = weather.melt(
    id_vars=["id", "year", "month", "element"],
    var_name="day",
    value_name="temp",
)
```

```python
print(weather_melt)
```

| | id | year | month | element | day | temp |
|---|---|---|---|---|---|---|
| 0 | MX17004 | 2010 | 1 | tmax | d1 | NaN |
| 1 | MX17004 | 2010 | 1 | tmin | d1 | NaN |
| 2 | MX17004 | 2010 | 2 | tmax | d1 | NaN |
| 3 | MX17004 | 2010 | 2 | tmin | d1 | NaN |
| 4 | MX17004 | 2010 | 3 | tmax | d1 | NaN |
| ... | ... | ... | ... | ... | ... | ... |
| 677 | MX17004 | 2010 | 10 | tmin | d31 | NaN |
| 678 | MX17004 | 2010 | 11 | tmax | d31 | NaN |
| 679 | MX17004 | 2010 | 11 | tmin | d31 | NaN |
| 680 | MX17004 | 2010 | 12 | tmax | d31 | NaN |
| 681 | MX17004 | 2010 | 12 | tmin | d31 | NaN |

[682 行 x 6 列]

接下来，我们需要将存储在 element 列中的变量进行透视。

点击此处查看代码图片

```python
weather_tidy = weather_melt.pivot_table(
    index=['id', 'year', 'month', 'day'],
    columns='element',
    values='temp'
)
```

```python
print(weather_tidy)
```

```
element       tmax  tmin
id       year month day
MX17004  2010 1     d30   27.8  14.5
                2     d11   29.7  13.4
                     d2    27.3  14.4
```

观察数据透视表，我们注意到 `element` 列中的每个值现在都成为了独立的列。我们可以保持该表的当前状态，但也可以将层级列展平。

[点击此处查看代码图片](Click here to view code image)

```
weather_tidy_flat = weather_tidy.reset_index()
print(weather_tidy_flat)
```

```
element id year month day tmax tmin
0 MX17004 2010 1 d30 27.8 14.5
1 MX17004 2010 2 d11 29.7 13.4
2 MX17004 2010 2 d2 27.3 14.4
3 MX17004 2010 2 d23 29.9 10.7
4 MX17004 2010 2 d3 24.1 14.4
.. ... ... ... ... ... ...
28 MX17004 2010 11 d27 27.7 14.2
29 MX17004 2010 11 d26 28.1 12.1
30 MX17004 2010 11 d4 27.2 12.0
31 MX17004 2010 12 d1 29.9 13.8
32 MX17004 2010 12 d6 27.8 10.5
```

[33 行 x 6 列]

同样，我们也可以无需中间数据框而直接应用这些方法：

点击此处查看代码图片

```
weather_tidy = (
    weather_melt
    .pivot_table(
        index=['id', 'year', 'month', 'day'],
        columns='element',
        values='temp')
    .reset_index()
)

print(weather_tidy)
```

| element | id | year | month | day | tmax | tmin |
|---|---|---|---|---|---|---|
| 0 | MX17004 | 2010 | 1 | d30 | 27.8 | 14.5 |
| 1 | MX17004 | 2010 | 2 | d11 | 29.7 | 13.4 |
| 2 | MX17004 | 2010 | 2 | d2 | 27.3 | 14.4 |
| 3 | MX17004 | 2010 | 2 | d23 | 29.9 | 10.7 |
| 4 | MX17004 | 2010 | 2 | d3 | 24.1 | 14.4 |
| .. | ... | ... | ... | ... | ... | ... |
| 28 | MX17004 | 2010 | 11 | d27 | 27.7 | 14.2 |
| 29 | MX17004 | 2010 | 11 | d26 | 28.1 | 12.1 |
| 30 | MX17004 | 2010 | 11 | d4 | 27.2 | 12.0 |
| 31 | MX17004 | 2010 | 12 | d1 | 29.9 | 13.8 |
| 32 | MX17004 | 2010 | 12 | d6 | 27.8 | 10.5 |

[33 行 x 6 列]

## 结论

本章探讨了如何将数据重塑为有利于数据分析、可视化和收集的格式。我们应用了 Hadley Wickham 的“整洁数据”论文中的概念，展示了重塑数据的各种函数和方法。这是一项重要的技能，因为某些函数需要数据以特定的形状（无论是否整洁）组织才能正常工作。了解如何重塑数据对于数据科学家和分析师来说都是一项重要技能。

# 5 应用函数

学习 `.apply()` 方法是数据清洗过程的基础。它也封装了编程中的关键概念，主要是编写函数。`.apply()` 方法接受一个函数，并将其应用于（即运行）`DataFrame` 的每一行或每一列，而无需你为每个元素单独编写代码。

如果你以前编程过，那么 apply 的概念应该很熟悉。它类似于编写一个 `for` 循环遍历每一行或每一列并调用函数，或者对函数进行 `map()` 调用。通常，这是在数据框上应用函数的首选方式，因为它通常比在 Python 中编写 `for` 循环快得多。

如果你以前没有编程过，那么准备好看看我们如何轻松地将自定义计算整合到我们的数据中，并且可以轻松地重复应用。

## 学习目标

本章的概念图可以在 [图 A.1](Figure A.1) 中找到。

- 创建和使用函数
- 使用 `.apply()` 方法在 `Series` 和 `DataFrames` 上迭代执行计算
- 识别 `Series` 和 `DataFrame` 的哪些部分被传递给 `.apply()`
- 使用 Python 装饰器创建向量化函数

## 关于本章的说明

本章在第二版中也从后面的章节提前了。这是本书中少数几个完全依赖一个简单示例来简化说明的部分之一。稍后，我们将能够在此基础上构建本章所教授的技能。

## 5.1 函数入门

函数是使用 `.apply()` 方法的核心要素。关于函数的更多信息可以在 [附录 O](https://example.com) 中找到，但这里有一个快速介绍。

函数是组织和重用 Python 代码的一种方式。如果你发现自己处于复制/粘贴代码并只更改其中几个部分的情况，那么很可能，复制的代码可以写成一个函数。要创建一个函数，我们需要定义它（使用 `def` 关键字）。函数体需要缩进。

PEP8 Python 代码风格指南建议使用四个空格进行缩进。由于水平空间限制，本书使用两个空格进行缩进，但我最近转而使用制表符进行缩进，因为它能创建更易于访问的代码，并且对使用盲文阅读器的人更友好。¹

1.  为无障碍访问使用制表符：[https://alexandersandberg.com/articles/default-to-tabs-instead-of-spaces-for-an-accessible-first-environment/](https://alexandersandberg.com/articles/default-to-tabs-instead-of-spaces-for-an-accessible-first-environment/)

基本的函数骨架如下所示：

[点击此处查看代码图片](https://example.com)

```
def my_function(): # 定义一个名为 my_function 的新函数
    # 函数代码的
    # 缩进
    pass # 此语句用于创建一个有效的空函数
```

由于 Pandas 用于数据分析，让我们编写一些更“有用”的函数：

-   对给定值求平方
-   接受两个数字并计算它们的平均值

点击此处查看代码图片

```
def my_sq(x):
    """对给定值求平方"""
    return x ** 2

def avg_2(x, y):
    """计算两个数字的平均值"""
    return (x + y) / 2
```

三引号 `"""` 内的文本是“文档字符串”。它是当你查看函数的帮助文档时出现的文本。你也可以使用这样的文档字符串为你编写的函数创建自己的文档。

我们在整本书中一直在使用函数（和方法）。如果我们想使用自己创建的函数，我们可以像调用从库中加载的函数一样调用它们。

```
my_calc_1 = my_sq(4)
print(my_calc_1)
```

16

```
my_calc_2 = avg_2(10, 20)
print(my_calc_2)
```

15.0

## 5.2 应用（基础）

现在我们知道如何编写函数了，如何在 Pandas 中使用它们呢？使用 DataFrame 时，你更可能希望将函数应用于数据的行或列。这是一个包含两列的模拟数据框。

点击此处查看代码图片

```
import pandas as pd

df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

我们可以对 Series（即单个列或行）使用 `.apply()` 应用我们的函数。出于教学目的，让我们使用我们编写的函数对 'a' 列求平方。在这个过于简化的例子中，我们本可以直接对该列求平方。

```
print(df['a'] ** 2)
```

```
0    100
1    400
2    900
Name: a, dtype: int64
```

当然，那样我们就无法使用自己编写的函数了。

### 5.2.1 在 Series 上应用

在我们的例子中，如果我们使用单个方括号 `[ ]` 对单个列或行进行子集选择，我们得到的对象的 `type()` 是 Pandas Series。

点击此处查看代码图片

```
# 获取第一列
print(type(df['a']))
```

<class 'pandas.core.series.Series'>

```
# 获取第一行
print(type(df.iloc[0]))
```

<class 'pandas.core.series.Series'>

`Series` 有一个名为 `.apply()` 的方法。² 要使用 `.apply()` 方法，我们将其传递给想要应用于 Series 中每个元素的函数。

2. Series apply 文档：https://pandas.pydata.org/docs/reference/api/pandas.Series.apply.html

例如，如果我们想对 a 列中的每个值求平方，我们可以这样做：

点击此处查看代码图片

```
# 在 'a' 列上应用我们的平方函数
sq = df['a'].apply(my_sq)
print(sq)
```

```
0     100
1     400
2     900
Name: a, dtype: int64
```

> **注意**

当我们将函数传递给 `.apply()` 时，我们不需要圆括号 `( )`，我们传递的是 `my_sq` 而不是 `my_sq()`。

用更技术性的术语来说，这被称为“函数工厂”，我们向 `.apply()` 提供了我们想要使用的函数的引用，但此时我们并没有调用该函数。

让我们在此基础上，编写一个接受两个参数的函数。第一个参数将是一个值，第二个参数将是我们要将该值提升到的指数。到目前为止，在我们的 `my_sq()` 函数中，我们“硬编码”了指数 2。

```
def my_exp(x, e):
    return x ** e
```

现在，如果我们想使用我们的函数，我们必须为它提供两个参数。

[点击此处查看代码图片](https://example.com)

```
# 传入指数，3
cubed = my_exp(2, 3)
print(cubed)
```

8

```
# 如果我们没有传入所有参数
my_exp(2)
```

### 5.2.2 在 DataFrame 上应用

既然我们已经了解了如何在一维 Series 上应用函数，现在让我们看看在处理 DataFrame 时语法有何变化。以下是之前示例中的 DataFrame：

```python
df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

DataFrame 通常至少有两个维度。因此，当我们对 DataFrame 应用函数时，首先需要指定在哪个轴上应用函数——例如，逐列或逐行。

让我们先编写一个函数，它接受一个值并打印出给定的值。下面的函数没有 `return` 语句，它只是将我们传入的内容显示在屏幕上。

```python
def print_me(x):
    print(x)
```

让我们在 DataFrame 上 `.apply()` 这个函数。语法与在 `Series` 上使用 `.apply()` 方法类似，但这次我们需要指定是希望函数逐列还是逐行应用。
如果我们希望函数逐列工作，可以将 `axis=0` 或 `axis="index"` 参数传递给 `.apply()`。如果我们希望函数逐行工作，可以将 `axis=1` 或 `axis="columns"` 参数传递给 `.apply()`。³

³ 我发现 `axis` 参数的 "index" 和 "column" 文本规范有些反直觉，所以我通常会使用 0/1 符号并加上注释来指定。实际上，出于性能原因，你几乎永远不会设置 `axis=1` 或 `axis="columns"`。

#### 5.2.2.1 逐列操作

在逐列方式（即对每一列）处理函数时，在 `.apply()` 中使用 `axis=0` 参数（默认值）。

```python
df.apply(print_me, axis=0)
```

```
0     10
1     20
2     30
Name: a, dtype: int64
0     20
1     30
2     40
Name: b, dtype: int64
```

将此输出与以下内容进行比较：

```python
print(df['a'])
```

```
0     10
1     20
2     30
Name: a, dtype: int64
```

```python
print(df['b'])
```

```
0     20
1     30
2     40
Name: b, dtype: int64
```

你可以看到输出完全相同。当你在 DataFrame 上应用函数时（本例中是使用 axis=0 逐列应用），整个轴（例如，列）会被传递给函数的第一个参数。为了进一步说明这一点，让我们编写一个函数来计算三个数字的平均值（我们的数据集中每一列都包含值）。

```python
def avg_3(x, y, z):
    return (x + y + z) / 3
```

如果我们尝试在列上应用此函数，会得到一个错误。

```python
# will cause an error
print(df.apply(avg_3))
```

```
TypeError: avg_3() missing 2 required positional arguments: 'y' and 'z'
```

从（最后一行）错误消息中，你可以看到函数接受三个参数（x、y 和 z），但我们未能传入 y 和 z（即第二个和第三个）参数。再次强调，当我们使用 .apply() 时，整个列会被传递给第一个参数。为了使此函数与 .apply() 方法一起工作，我们需要重写它的部分代码。

```python
def avg_3_apply(col):
    """The avg_3 function but apply compatible
    by taking in all the values as the first argument
    and parsing out the values within the function
    """
    x = col[0]
    y = col[1]
    z = col[2]
    return (x + y + z) / 3

print(df.apply(avg_3_apply))
```

```
a    20.0
b    30.0
dtype: float64
```

现在我们已经重写了函数以接受所有列值，应用后我们得到两个值（每个 DataFrame 列一个），每个值代表三个值的平均值。

#### 5.2.2.2 逐行操作

逐行操作的工作方式与逐列操作类似。不同之处在于我们使用的轴。我们现在将在 `.apply()` 方法中使用 `axis=1`。不是将整个列传递给函数的第一个参数，而是使用**整行**作为第一个参数。

由于我们的示例 DataFrame 有两列三行，我们刚刚编写的 `avg_3_apply()` 函数将不适用于逐行操作。

```python
# will cause an error
print(df.apply(avg_3_apply, axis=1))
```

```
IndexError: index 2 is out of bounds for axis 0 with size 2
```

这里的主要问题是“索引越界”。我们将数据行作为第一个参数传入，但在我们的函数中，我们开始索引超出范围（即，每行只有两个值，但我们尝试获取索引 2，这意味着第三个元素，它不存在）。

如果我们想逐行计算平均值，我们需要编写一个适用于两个值的新函数。

```python
def avg_2_apply(row):
    """Taking the average of row value.
    Assuming that there are only 2 values in a row.
    """
    x = row[0]
    y = row[1]
    return (x + y) / 2

print(df.apply(avg_2_apply, axis=1))
```

```
a    15.0
b    25.0
dtype: float64
```

## 5.3 向量化函数

当我们使用 `.apply()` 时，我们能够让函数逐列或逐行工作。在上一节 [第 5.2 节](第 5.2 节) 中，当我们想要应用函数时，不得不重写函数，因为整个列或行被传递给了函数的第一个参数。然而，有时以这种方式重写函数可能不可行。我们可以利用 `.vectorize()` 函数和装饰器来向量化任何函数。向量化你的代码也可以带来性能提升（[附录 V](附录 V)）。

这是我们的示例 DataFrame：

```python
df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

这是我们的平均函数，我们可以逐行应用它：

```python
def avg_2(x, y):
    return (x + y) / 2
```

对于向量化函数，我们希望能够为 x 传入一个值向量，为 y 传入一个值向量，结果应该是给定 x 和 y 值按相同顺序的平均值。换句话说，我们希望能够编写 `avg_2(df['a'], df['b'])` 并得到 `[15, 25, 35]` 作为结果。

```python
print(avg_2(df['a'], df['b']))
```

```
0    15.0
1    25.0
2    35.0
dtype: float64
```

这种方法有效，因为函数内的实际计算本质上是向量化的。也就是说，如果我们把两个数值列相加，Pandas（和 NumPy 库）会自动执行逐元素加法。同样，当我们除以一个标量时，它会“广播”该标量，并将每个元素除以该标量。

让我们修改函数并执行一个不可向量化的计算。

```python
import numpy as np

def avg_2_mod(x, y):
    """Calculate the average, unless x is 20
    If the value is 20, return a missing value
    """
    if (x == 20):
        return(np.NaN)
    else:
        return (x + y) / 2
```

如果我们运行这个函数，它会导致错误。

```python
# will cause an error
print(avg_2_mod(df['a'], df['b']))
```

```
ValueError: The truth value of a Series is ambiguous. Use a.empty,
a.bool(), a.item(), a.any() or a.all().
```

然而，如果我们给它单个数字而不是向量，它将按预期工作。

```python
print(avg_2_mod(10, 20))
```

```
15.0
```

```python
print(avg_2_mod(20, 30))
```

```
nan
```

### 5.3.1 使用 NumPy 进行向量化

我们希望修改函数，使其在接收一个值向量时，能够以逐元素的方式执行计算。我们可以通过使用 `numpy` 中的 `vectorize()` 函数来实现这一点。我们将 `np.vectorize()` 传递给需要向量化的**函数**，以创建一个新函数。

点击此处查看代码图片

```python
import numpy as np

# np.vectorize 实际上创建了一个新函数
avg_2_mod_vec = np.vectorize(avg_2_mod)

# 使用新创建的向量化函数
print(avg_2_mod_vec(df['a'], df['b']))
```

```
[15. nan 35.]
```

如果你没有现有函数的源代码，这种方法效果很好。但是，如果你正在编写自己的函数，可以使用 Python 装饰器来自动向量化函数，而无需创建新函数。装饰器是一个以另一个函数作为输入的函数，它会修改该函数输出的行为。

点击此处查看代码图片

```python
# 要使用向量化装饰器
# 我们在函数定义前使用 @ 符号
@np.vectorize
def v_avg_2_mod(x, y):
    """计算平均值，除非 x 等于 20
    与之前相同，但我们使用了向量化装饰器
    """
    if (x == 20):
        return(np.NaN)
    else:
        return (x + y) / 2

# 然后我们可以直接使用向量化函数
# 而无需创建新函数
print(v_avg_2_mod(df['a'], df['b']))
```

```
[15. nan 35.]
```

### 5.3.2 使用 Numba 进行向量化

numba 库<sup>4</sup>旨在优化 Python 代码，特别是对执行数学计算的数组进行优化。与 numpy 一样，它也有一个向量化装饰器。

4. numba: https://numba.pydata.org/

点击此处查看代码图片

```python
import numba

@numba.vectorize
def v_avg_2_numba(x, y):
    """计算平均值，除非 x 等于 20
    使用 numba 装饰器。
    """
    # 我们现在必须为函数添加类型信息
    if (int(x) == 20):
        return(np.NaN)
    else:
        return (x + y) / 2
```

`numba` 库经过高度优化，以至于它不理解 Pandas 对象。

点击此处查看代码图片

```python
print(v_avg_2_numba(df['a'], df['b']))
```

```
ValueError: Cannot determine Numba type of <class 'pandas.core.series.Series'>
```

我们实际上必须使用 `Series` 对象的 `.values` 属性（第 R 章）传入数据的 `numpy` 数组表示。

点击此处查看代码图片

```python
# 传入 numpy 数组
print(v_avg_2_numba(df['a'].values,
    df['b'].values))
```

```
[15. nan 35.]
```

## 5.4 Lambda 函数（匿名函数）

有时，`.apply()` 方法中使用的函数足够简单，无需创建单独的函数。

让我们再次查看简单的 `DataFrame` 示例和平方函数。

点击此处查看代码图片

```python
df = pd.DataFrame({'a': [10, 20, 30],
                  'b': [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

```python
def my_sq(x):
    return x ** 2

df['a_sq'] = df['a'].apply(my_sq)
print(df)
```

```
   a   b  a_sq
0  10  20   100
1  20  30   400
2  30  40   900
```

你可以看到实际的函数是一个简单的一行代码。通常在这种情况下，人们会选择直接在 `apply` 方法中编写这一行代码。这种方法称为使用 **lambda 函数**。我们可以按照以下方式执行与前面相同的操作。

点击此处查看代码图片

```python
df['a_sq_lamb'] = df['a'].apply(lambda x: x ** 2)
print(df)
```

```
   a   b  a_sq  a_sq_lamb
0  10  20   100        100
1  20  30   400        400
2  30  40   900        900
```

要编写 lambda 函数，我们使用 `lambda` 关键字。由于 apply 函数会将整个轴作为第一个参数传递，我们的 `lambda` 函数示例只接受一个参数 `x`。`lambda x` 中的 `x` 类似于 `def my_sq(x)` 中的 `x`，'a' 列中的每个值将单独传递给我们的 `lambda` 函数。然后我们可以直接编写函数，而无需定义它。计算结果会自动返回。

虽然你可以编写复杂的多行 lambda 函数，但通常人们会在需要小型单行计算时使用 lambda 函数方法。如果 lambda 函数试图一次做太多事情，代码可能会变得难以阅读。

## 结论

本章涵盖了一个重要概念——即创建可用于我们数据的函数。并非所有的数据清理步骤或操作都可以使用内置函数完成。很多时候，你将不得不编写自己的自定义函数来处理和分析数据。

本章使用了过于简化的示例来创建和使用函数，但这意味着随着我们对 `pandas` 库的了解加深，我们可以深入探讨更复杂的示例。

# 第二部分

## 数据处理

**第 6 章** 数据组装

**第 7 章** 数据规范化

**第 8 章** Groupby 操作：拆分-应用-合并

现在我们已经了解了处理数据的基础知识，我们可以更详细地探讨如何处理数据。数据并不总是以单一形式出现。我们从组合多个数据集开始，通过连接或按值连接它们（[第 6 章](第 6 章)）。组合数据通常是我们整理过程的一部分（[第 4 章](第 4 章)），但规范化数据是将其拆分为单独部分的过程。拆分数据似乎有违直觉，但这通常是为数据存储而做的，特别是对于数据库（[第 7 章](第 7 章)）。最后，我们更详细地探讨了在 [第 1 章](第 1 章) 中首次介绍的分组操作（[第 8 章](第 8 章)）。

## 数据组装

到现在为止，你应该能够将数据加载到 `pandas` 中并进行一些基本的可视化。本书的这一部分专注于各种数据清理任务。我们从通过组合各种数据集来组装一个用于分析的数据集开始。

## 学习目标

- 识别何时需要组合数据
- 识别数据是需要连接还是连接在一起
- 使用适当的函数或方法组合多个数据集
- 从多个文件生成单个数据集
- 评估数据是否正确连接

## 6.1 组合数据集

我们首先在 [第 4 章](http://vita.had.co.nz/papers/tidy-data.pdf) 中讨论了整洁数据原则。本章将涵盖原始“整洁数据”论文<sup>1</sup>中的第三个标准：“每种观测单元类型形成一个表。”

> 1. 整洁数据论文：http://vita.had.co.nz/papers/tidy-data.pdf

当数据整洁时，你需要将各种表组合在一起以回答一个问题。例如，可能有一个单独的表保存公司信息，另一个表保存股票价格。如果我们想查看科技行业的所有股票价格，我们可能首先需要从公司信息表中找到所有科技公司，然后将这些数据与股票价格数据组合起来，以获得我们问题所需的数据。数据可能被拆分成单独的表以减少冗余信息（我们不需要将公司信息与每个股票价格条目一起存储），但这种安排意味着我们作为数据分析师必须自己组合相关数据来回答问题。

其他时候，单个数据集可能被拆分为多个部分。例如，对于时间序列数据，每个日期可能在一个单独的文件中。在另一种情况下，文件可能被拆分成部分以使单个文件更小。你可能还需要组合来自多个来源的数据来回答一个问题（例如，将经纬度与邮政编码组合）。在这两种情况下，你都需要将数据组合成单个数据框进行分析。

## 6.2 连接

组合数据的一种（概念上）更简单的方法是连接。连接可以看作是向你的数据追加行或列。如果你的数据被拆分成部分，或者你执行了想要追加到现有数据集的计算，这种方法是可行的。

让我们从一些示例数据集开始，以便你可以看到实际发生的情况。

点击此处查看代码图片

```python
import pandas as pd

df1 = pd.read_csv('data/concat_1.csv')
df2 = pd.read_csv('data/concat_2.csv')
df3 = pd.read_csv('data/concat_3.csv')

print(df1)
```

```
    A   B   C   D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
```

连接操作通过使用 Pandas 中的 `concat()` 函数来完成。

### 6.2.1 回顾 DataFrame 的组成部分

第 2.3.1 节讨论了数据框的三个部分：`.index`、`.columns` 和 `.values`。本章我们将频繁使用 `.index` 和 `.columns`。

`.index` 指的是数据框左侧的标签，默认情况下它们是从 0 开始编号的。

点击此处查看代码图片

```
print(df1.index)
```

**RangeIndex(start=0, stop=4, step=1)**

“索引”是数据框的一个“轴”。这些术语很重要，因为 pandas 会尝试按轴自动对齐。另一个轴是“列”，我们可以通过 `.columns` 获取。

[点击此处查看代码图片](http://example.com)

```
print(df1.columns)
```

```
Index(['A', 'B', 'C', 'D'], dtype='object')
```

这指的是数据框的列名。
最后，为了完整性，数据框的主体可以用 `.values` 表示为一个 `numpy` 数组。

```
print(df1.values)
```

```
[['a0' 'b0' 'c0' 'd0']
 ['a1' 'b1' 'c1' 'd1']
 ['a2' 'b2' 'c2' 'd2']
 ['a3' 'b3' 'c3' 'd3']]
```

### 6.2.2 添加行

将数据框堆叠（即连接）在一起使用 `pandas` 中的 `concat()` 函数。所有要连接的数据框都通过一个 `list` 传入。

[点击此处查看代码图片](http://example.com)

```
row_concat = pd.concat([df1, df2, df3])
print(row_concat)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | c2 | d2 |
| 3 | a3 | b3 | c3 | d3 |
| 0 | a4 | b4 | c4 | d4 |
| .. | ... | ... | ... | ... |
| 3 | a7 | b7 | c7 | d7 |
| 0 | a8 | b8 | c8 | d8 |
| 1 | a9 | b9 | c9 | d9 |
| 2 | a10 | b10 | c10 | d10 |
| 3 | a11 | b11 | c11 | d11 |

[12 行 x 4 列]

如你所见，`concat()` 盲目地将数据框堆叠在一起。如果你查看行名（即行索引），它们也只是原始行索引的堆叠版本。如果我们应用各种子集选择方法（表 2.3），表格将按预期进行子集选择。

点击此处查看代码图片

```
# 选择连接后数据框的第四行
print(row_concat.iloc[3, :])
```

A a3
B b3
C c3
D d3
Name: 3, dtype: object

#### 问题

当你使用 `.loc[]` 来选择新数据框的子集时会发生什么？

第 2.1.1 节展示了创建 Series 的过程。然而，如果我们创建一个新的 series 来附加到数据框，它不会正确地附加。

点击此处查看代码图片

```
# 创建一行新数据
new_row_series = pd.Series(['n1', 'n2', 'n3', 'n4'])
print(new_row_series)
```

```
0    n1
1    n2
2    n3
3    n4
dtype: object
```

```
# 尝试将新行添加到数据框
print(pd.concat([df1, new_row_series]))
```

```
     A    B    C    D    0
0   a0   b0   c0   d0  NaN
1   a1   b1   c1   d1  NaN
2   a2   b2   c2   d2  NaN
3   a3   b3   c3   d3  NaN
0  NaN  NaN  NaN  NaN   n1
1  NaN  NaN  NaN  NaN   n2
2  NaN  NaN  NaN  NaN   n3
3  NaN  NaN  NaN  NaN   n4
```

你首先注意到的可能是 NaN 缺失值。这只是 Python 表示“缺失值”的方式（关于缺失值的更多信息在第 9 章）。我们本希望将新值作为一行附加，但并没有发生。事实上，我们的代码不仅没有将值作为一行附加，而且还创建了一个与所有其他内容完全不对齐的新列。

让我们思考一下这里发生了什么。首先，我们的 series 没有匹配的列，所以我们的 `new_row` 被添加到了一个新列中。其余的值被连接到数据框的底部，并且保留了原始的索引值。

为了解决这个问题，我们需要将我们的 series 转换为一个数据框。这个数据框包含一行数据，列名是数据将要绑定到的列名。

点击此处查看代码图片

```
new_row_df = pd.DataFrame(
    # 注意双括号用于创建一行数据
    data=[["n1", "n2", "n3", "n4"]],
    columns=["A", "B", "C", "D"],
)

print(new_row_df)

   A   B   C   D
0  n1  n2  n3  n4

# 连接这行数据
print(pd.concat([df1, new_row_df]))

   A   B   C   D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
2  a2  b2  c2  d2
3  a3  b3  c3  d3
0  n1  n2  n3  n4
```

`concat()` 是一个通用函数，可以一次连接多个对象。

#### 6.2.2.1 忽略索引

在上一个例子中，当我们向数据框添加一个 `dict` 时，我们必须使用 `ignore_index` 参数。如果我们仔细观察，可以看到行索引也增加了 1，并且没有重复之前的索引值。

如果我们只是想将数据连接或附加在一起，我们可以使用 `ignore_index` 参数在连接后重置行索引。

点击此处查看代码图片

```
row_concat_i = pd.concat([df1, df2, df3],
ignore_index=True)
print(row_concat_i)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | c2 | d2 |
| 3 | a3 | b3 | c3 | d3 |
| 4 | a4 | b4 | c4 | d4 |
| .. | ... | ... | ... | ... |
| 7 | a7 | b7 | c7 | d7 |
| 8 | a8 | b8 | c8 | d8 |
| 9 | a9 | b9 | c9 | d9 |
| 10 | a10 | b10 | c10 | d10 |
| 11 | a11 | b11 | c11 | d11 |

[12 行 x 4 列]

### 6.2.3 添加列

连接列与连接行非常相似。主要区别在于 `concat` 函数中的 `axis` 参数。`axis` 的默认值是 0（或 "index"），因此它将以逐行的方式连接数据。但是，如果我们向函数传递 `axis=1`（或 `axis="columns"`），它将以逐列的方式连接数据。

点击此处查看代码图片

```
col_concat = pd.concat([df1, df2, df3],
    axis="columns")
print(col_concat)
```

A B C D A B C D A B C D
0 a0 b0 c0 d0 a4 b4 c4 d4 a8 b8 c8 d8
1 a1 b1 c1 d1 a5 b5 c5 d5 a9 b9 c9 d9
2 a2 b2 c2 d2 a6 b6 c6 d6 a10 b10 c10 d10
3 a3 b3 c3 d3 a7 b7 c7 d7 a11 b11 c11 d11

如果我们尝试根据列名选择数据，我们将得到与按行连接并按行索引选择子集时类似的结果。

```
print(col_concat['A'])
```

A   A   A
0  a0  a4  a8
1  a1  a5  a9
2  a2  a6  a10
3  a3  a7  a11

向数据框添加单列可以直接完成，无需使用任何特定的 Pandas 函数（我们在第 2.4.1 节中看到过）。只需为你想要分配给新列的向量传递一个新的列名即可。

点击此处查看代码图片

```
col_concat['new_col_list'] = ['n1', 'n2', 'n3',
'n4']
print(col_concat)
```

   A   B   C   D   A   B   C   D   A   B   C   D  new_col_list
0  a0  b0  c0  d0  a4  b4  c4  d4  a8  b8  c8  d8             n1
1  a1  b1  c1  d1  a5  b5  c5  d5  a9  b9  c9  d9             n2
2  a2  b2  c2  d2  a6  b6  c6  d6  a10 b10 c10 d10            n3
3  a3  b3  c3  d3  a7  b7  c7  d7  a11 b11 c11 d11            n4

点击此处查看代码图片

```
col_concat['new_col_series'] = pd.Series(['n1',
'n2', 'n3', 'n4'])
print(col_concat)
```

```
A  B  C  D  A  B  C  D  A  B  C  D  new_col_list  new_col_series
0  a0  b0  c0  d0  a4  b4  c4  d4  a8  b8  c8  d8             n1             n1
1  a1  b1  c1  d1  a5  b5  c5  d5  a9  b9  c9  d9             n2             n2
2  a2  b2  c2  d2  a6  b6  c6  d6  a10  b10  c10  d10            n3             n3
3  a3  b3  c3  d3  a7  b7  c7  d7  a11  b11  c11  d11            n4             n4
```

使用 `concat()` 函数仍然有效，只要你给它一个数据框。然而，这种方法需要更多的代码。
最后，我们可以重置列索引，这样就不会有重复的列名。

[点击此处查看代码图片](http://example.com)

```
print(pd.concat([df1, df2, df3], axis="columns",
                ignore_index=True))
```

```
    0  1  2  3  4  5  6  7  8  9  10  11
0  a0  b0  c0  d0  a4  b4  c4  d4  a8  b8  c8  d8
1  a1  b1  c1  d1  a5  b5  c5  d5  a9  b9  c9  d9
2  a2  b2  c2  d2  a6  b6  c6  d6  a10  b10  c10  d10
3  a3  b3  c3  d3  a7  b7  c7  d7  a11  b11  c11  d11
```

### 6.2.4 使用不同索引进行连接

到目前为止展示的示例都假设我们正在执行行或列连接。它们还假设新行具有相同的列名，或者新列具有相同的行索引。本节将讨论当行和列索引未对齐时会发生什么。

#### 6.2.4.1 连接具有不同列的行

让我们为接下来的几个示例修改我们的数据框。

点击此处查看代码图片

```python
# 重命名数据框的列
df1.columns = ['A', 'B', 'C', 'D']
df2.columns = ['E', 'F', 'G', 'H']
df3.columns = ['A', 'C', 'F', 'H']

print(df1)
```

```
   A   B   C   D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
2  a2  b2  c2  d2
3  a3  b3  c3  d3
```

```python
print(df2)
```

```
    E   F   G   H
0  a4  b4  c4  d4
1  a5  b5  c5  d5
2  a6  b6  c6  d6
3  a7  b7  c7  d7
```

```python
print(df3)
```

```
    A   C   F   H
0  a8  b8  c8  d8
1  a9  b9  c9  d9
2 a10 b10 c10 d10
3 a11 b11 c11 d11
```

如果我们尝试像第 6.2.2 节那样连接这些数据框，数据框现在不仅仅是简单地将一个堆叠在另一个之上。列会自行对齐，并且 NaN 会填充任何缺失的区域。

点击此处查看代码图片

```python
row_concat = pd.concat([df1, df2, df3])
print(row_concat)
```

```
    A   B   C   D   E   F   G   H
0  a0  b0  c0  d0 NaN NaN NaN NaN
1  a1  b1  c1  d1 NaN NaN NaN NaN
2  a2  b2  c2  d2 NaN NaN NaN NaN
3  a3  b3  c3  d3 NaN NaN NaN NaN
0 NaN NaN NaN NaN  a4  b4  c4  d4
.. ... ... ... ... ... ... ... ...
3 NaN NaN NaN NaN  a7  b7  c7  d7
0  a8 NaN  b8 NaN NaN  c8 NaN  d8
1  a9 NaN  b9 NaN NaN  c9 NaN  d9
2 a10  NaN  b10  NaN  NaN  c10  NaN  d10
3 a11  NaN  b11  NaN  NaN  c11  NaN  d11

[12 rows x 8 columns]
```

避免包含 NaN 值的一种方法是仅保留要连接的对象列表中共同拥有的列。一个名为 `join` 的参数可以实现这一点。默认情况下，它的值为 'outer'，这意味着它将保留所有列。但是，我们可以设置 `join='inner'` 以仅保留数据集中共享的列。

如果我们尝试仅保留所有三个数据框共有的列，我们将得到一个空数据框，因为没有共同的列。

点击此处查看代码图片

```python
print(pd.concat([df1, df2, df3], join='inner'))
```

```
Empty DataFrame
Columns: []
Index: [0, 1, 2, 3, 0, 1, 2, 3, 0, 1, 2, 3]

[12 rows x 0 columns]
```

如果我们使用具有共同列的数据框，则只会返回所有数据框共享的列。

点击此处查看代码图片

```python
print(pd.concat([df1,df3], ignore_index=False,
join='inner'))
```

```
      A    C
0    a0   c0
1    a1    c1
2    a2    c2
3    a3    c3
0    a8    b8
1    a9    b9
2    a10   b10
3    a11   b11
```

#### 6.2.4.2 连接具有不同行的列

让我们再次修改数据框，使它们具有不同的行索引。这里，我们基于第 6.2.4.1 节中相同的数据框修改进行构建。

```python
df1.index = [0, 1, 2, 3]
df2.index = [4, 5, 6, 7]
df3.index = [0, 2, 5, 7]
```

```python
print(df1)
```

```
    A    B    C    D
0   a0   b0   c0   d0
1   a1   b1   c1   d1
2   a2   b2   c2   d2
3   a3   b3   c3   d3
```

```python
print(df2)
```

```
    E    F    G    H
4   a4   b4   c4   d4
5   a5   b5   c5   d5
6   a6   b6   c6   d6
7   a7   b7   c7   d7
```

```python
print(df3)
```

| | A | C | F | H |
|---|---|---|---|---|
| 0 | a8 | b8 | c8 | d8 |
| 2 | a9 | b9 | c9 | d9 |
| 5 | a10 | b10 | c10 | d10 |
| 7 | a11 | b11 | c11 | d11 |

当我们沿着 `axis="columns"` (axis=1) 连接时，新的数据框将以列的方式添加，并根据各自的行索引进行匹配。在索引未对齐的区域会出现缺失值指示符。

点击此处查看代码图片

```python
col_concat = pd.concat([df1, df2, df3],
                      axis="columns")
print(col_concat)
```

| | A | B | C | D | E | F | G | H | A | C | F | H |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 | NaN | NaN | NaN | NaN | a8 | b8 | c8 | d8 |
| 1 | a1 | b1 | c1 | d1 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | a2 | b2 | c2 | d2 | NaN | NaN | NaN | NaN | a9 | b9 | c9 | d9 |
| 3 | a3 | b3 | c3 | d3 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 4 | NaN | NaN | NaN | NaN | a4 | b4 | c4 | d4 | NaN | NaN | NaN | NaN |
| 5 | NaN | NaN | NaN | NaN | a5 | b5 | c5 | d5 | a10 | b10 | c10 | d10 |
| 6 | NaN | NaN | NaN | NaN | a6 | b6 | c6 | d6 | NaN | NaN | NaN | NaN |
| 7 | NaN | NaN | NaN | NaN | a7 | b7 | c7 | d7 | a11 | b11 | c11 | d11 |

就像我们以行方式连接时所做的那样，我们可以选择仅在存在匹配索引时保留结果，方法是使用 `join="inner"`。

点击此处查看代码图片

```python
print(pd.concat([df1, df3], axis="columns",
join='inner'))
```

```
   A   B   C   D   A   C   F   H
0  a0  b0  c0  d0  a8  b8  c8  d8
2  a2  b2  c2  d2  a9  b9  c9  d9
```

## 6.3 跨多个表的观测单元

数据可能被分割到多个文件中的一个原因是文件的大小。通过将数据分割成各个部分，每个部分会更小。当我们需要在互联网上或通过电子邮件共享数据时，这可能是有益的，因为许多服务限制可以打开或共享的文件大小。数据集可能被分割成多个部分的另一个原因是为了适应数据收集过程。例如，可以为每一天创建一个包含股票信息的单独数据集。

由于已经介绍了合并和连接，本节将重点介绍快速加载多个数据源并将它们组装在一起的技术。

在这个示例中，所有的 Billboard 排名数据都有一个模式。

点击此处查看代码图片

```
data/billboard-by_week/billboard-XX.csv
```

其中 XX 代表周数（例如，03）。我们可以使用 Python 内置 pathlib 模块中的模式匹配函数来获取所有匹配特定模式的文件名列表。

点击此处查看代码图片

```python
from pathlib import Path

# 从我当前的目录中查找（glob）此模式

billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)

# 如果你想查看完整的文件列表，这行是可选的
billboard_data_files = sorted(list(billboard_data_files))

print(billboard_data_files)
```

```
[PosixPath('data/billboard-by_week/billboard-01.csv'),
PosixPath('data/billboard-by_week/billboard-02.csv'),
PosixPath('data/billboard-by_week/billboard-03.csv'),
PosixPath('data/billboard-by_week/billboard-04.csv'),
PosixPath('data/billboard-by_week/billboard-05.csv'),
PosixPath('data/billboard-by_week/billboard-72.csv'),
PosixPath('data/billboard-by_week/billboard-73.csv'),
PosixPath('data/billboard-by_week/billboard-74.csv'),
PosixPath('data/billboard-by_week/billboard-75.csv'),
PosixPath('data/billboard-by_week/billboard-76.csv')]
```

`billboard_data_files` 的类型是一个生成器对象，所以如果你“使用它”，你将丢失其内容。如果你想查看完整的列表，你需要运行：

点击此处查看代码图片

```python
billboard_data_files = list(billboard_data_files)
```

现在我们有了要加载的文件名列表，我们可以将每个文件加载到一个数据框中。我们可以选择像之前那样单独加载每个文件。

点击此处查看代码图片

```python
billboard01 = pd.read_csv(billboard_data_files[0])
billboard02 = pd.read_csv(billboard_data_files[1])
billboard03 = pd.read_csv(billboard_data_files[2])
```

```python
# 只查看我们加载的数据集之一
print(billboard01)
```

```
      year          artist
track   time  \n0    2000          2 Pac  Baby Don't Cry
(Keep...   4:22
1    2000          2Ge+her  The Hardest Part Of
...    3:15
2    2000          3 Doors Down
Kryptonite   3:53
3    2000          3 Doors Down
Loser   4:24
4    2000          504 Boyz          Wobble
Wobble   3:35
..    ...          ...
...   ...
312  2000          Yankee Grey          Another Nine
Minutes   3:10
313  2000  Yearwood, Trisha          Real Live
Woman   3:55
314  2000  Ying Yang Twins  Whistle While You
Tw...   4:19
315  2000          Zombie Nation          Kernkraft
400   3:30
316  2000  matchbox twenty
Bent   4:12
```

```
  date.entered  week  rating
0    2000-02-26   wk1    87.0
1    2000-09-02   wk1    91.0
2    2000-04-08   wk1    81.0
3    2000-10-21   wk1    76.0
```

### 6.3.1 使用循环加载多个文件

加载多个文件的一种更简单的方法是：首先创建一个空列表，然后使用循环遍历每个 CSV 文件，将 CSV 文件加载到 Pandas 数据框中，最后将数据框追加到列表中。我们最终想要的数据类型是一个数据框列表，因为 `concat()` 函数接受一个数据框列表进行拼接。

```python
# 这部分与之前相同
from pathlib import Path
billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)

# 创建一个空列表用于追加
list_billboard_df = []

# 遍历每个 CSV 文件名
for csv_filename in billboard_data_files:
    # 你可以选择打印文件名以进行调试
    # print(csv_filename)

    # 将 CSV 文件加载到数据框中
    df = pd.read_csv(csv_filename)

    # 将数据框追加到将要保存数据框的列表中
    list_billboard_df.append(df)

    # 打印数据框的长度
    print(len(list_billboard_df))
```

76

> **重要提示**

`Path.glob()` 方法返回一个生成器（附录 P）。这意味着当我们遍历“列表”中的每个元素时，该项目会被“用掉”，因此它不会再次存在。这节省了大量的计算资源，因为 Python 不需要一次性将所有内容存储在内存中。缺点是，如果你计划多次使用它，就需要重新创建生成器。你可以选择使用 `list()` 函数将生成器转换为常规的 Python 列表，以便所有元素永久存储，例如 `list(billboard_data_files)`。

```python
# 第一个元素的类型
print(type(list_billboard_df[0]))
```

<class 'pandas.core.frame.DataFrame'>

```python
# 查看第一个数据框
print(list_billboard_df[0])
```

```
      year            artist
track  time  \n0   2000          2 Pac  Baby Don't Cry
(Keep...  4:22
1   2000      2Ge+her  The Hardest Part Of
...  3:15
2   2000  3 Doors Down
Kryptonite  3:53
3   2000  3 Doors Down
Loser  4:24
4   2000      504 Boyz          Wobble
Wobble  3:35

..    ...          ...
...   ...          ...
312  2000      Yankee Grey      Another Nine
Minutes  3:10
313  2000  Yearwood, Trisha          Real Live
Woman  3:55
314  2000  Ying Yang Twins  Whistle While You
Tw...  4:19
315  2000      Zombie Nation          Kernkraft
400  3:30
316  2000  matchbox twenty
Bent  4:12

    date.entered  week  rating
```

```
0     2000-02-26  wk15      NaN
1     2000-09-02  wk15      NaN
2     2000-04-08  wk15     38.0
3     2000-10-21  wk15     72.0
4     2000-04-15  wk15     78.0
..           ...   ...       ...
312   2000-04-29  wk15      NaN
313   2000-04-01  wk15      NaN
314   2000-03-18  wk15      NaN
315   2000-09-02  wk15      NaN
316   2000-04-29  wk15      3.0

[317 rows x 7 columns]
```

现在我们有了一个数据框列表，就可以将它们拼接起来。

```python
billboard_loop_concat = pd.concat(list_billboard_df)
print(billboard_loop_concat.shape)
```

(24092, 7)

### 6.3.2 使用列表推导式加载多个文件

Python 有一种惯用法，用于遍历某些内容并将其添加到列表中，称为列表推导式。前面给出的循环（此处再次展示，但不带注释）可以用列表推导式（附录 K）来编写。

```python
# 我们必须重新创建生成器，因为我们在前面的示例中“用完了”它
billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)
# 不带注释的循环代码
list_billboard_df = []
for csv_filename in billboard_data_files:
    df = pd.read_csv(csv_filename)
    list_billboard_df.append(df)

billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)

# 用列表推导式编写的相同代码
billboard_dfs = [pd.read_csv(data) for data in
billboard_data_files]
```

> **警告**

如果你收到 `ValueError: No objects to concatenate` 消息，这意味着你没有重新创建 `billboard_data_files` 生成器。

我们的列表推导式的结果是一个列表，就像前面的循环示例一样。

```python
print(type(billboard_dfs))
```

<class 'list'>

```python
print(len(billboard_dfs))
```

76

最后，我们可以像之前一样拼接结果。

```python
billboard_concat_comp = pd.concat(billboard_dfs)
```

```python
print(billboard_concat_comp)
```

| | year | artist | track | time |
|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 |
| ... | ... | ... | ... | ... |
| 312 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 |
| 313 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 |
| 314 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 |
| 315 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 |
| 316 | 2000 | matchbox twenty | Bent | 4:12 |

```
date.entered week rating
0 2000-02-26 wk15 NaN
1 2000-09-02 wk15 NaN
2 2000-04-08 wk15 38.0
3 2000-10-21 wk15 72.0
4 2000-04-15 wk15 78.0
.. ... ... ...
312 2000-04-29 wk18 NaN
313 2000-04-01 wk18 NaN
314 2000-03-18 wk18 NaN
315 2000-09-02 wk18 NaN
316 2000-04-29 wk18 3.0

[24092 rows x 7 columns]
```

## 6.4 合并多个数据集

上一节提到了一些数据库概念。`join="inner"` 和默认的 `join="outer"` 参数源于我们想要合并表时的数据库操作。

有时你可能有两个或更多数据框，希望基于共同的数据值将它们组合起来，而不仅仅是使用行或列索引来拼接值。这个任务在数据库领域被称为执行“连接”。

Pandas 有一个 `.join()` 方法，其底层使用 `.merge()`。`.join()` 将基于索引合并数据框对象，但 `.merge()` 函数更加明确和灵活。

如果你打算按行索引合并数据框，例如，你可能需要研究一下 `.join()` 方法。²

2. Pandas DataFrame.join() 方法：
https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.join.html

我们将在以下示例中使用一组调查数据。

```python
person = pd.read_csv('data/survey_person.csv')
site = pd.read_csv('data/survey_site.csv')
survey = pd.read_csv('data/survey_survey.csv')
visited = pd.read_csv('data/survey_visited.csv')

print(person)
```

```
  ident  personal    family
0  dyer  William    Dyer
1    pb     Frank  Pabodie
2  lake  Anderson      Lake
3   roe  Valentina  Roerich
4  danforth     Frank Danforth
```

```python
print(site)
```

```
      name    lat     long
0    DR-1 -49.85 -128.57
1    DR-3 -47.15 -126.72
2  MSK-4 -48.87 -123.40
```

```python
print(visited)
```

```
  ident  site        dated
0   619  DR-1  1927-02-08
1   622  DR-1  1927-02-10
```

### 6.4.1 一对一合并

在最简单的合并类型中，我们有两个数据框，我们希望将一个列与另一个列连接起来，并且我们希望连接的列不包含任何重复值。

在这个例子中，我们将修改 `visited` 数据框，使其没有重复的 `site` 值。

点击此处查看代码图片

```
visited_subset = visited.loc[[0, 2, 6], :]
print(visited_subset)
```

```
   ident  site       dated
0    619  DR-1  1927-02-08
2    734  DR-3  1939-01-07
6    837  MSK-4 1932-01-14
```

```
# get a count of the values in the site column
print(
    visited_subset["site"].value_counts()
)
```

```
DR-1    1
DR-3    1
MSK-4   1
Name: site, dtype: int64
```

我们可以如下执行一对一合并：

点击此处查看代码图片

```
# the default value for 'how' is 'inner'
# so it doesn't need to be specified
o2o_merge = site.merge(
    visited_subset, left_on="name",
    right_on="site"
)
print(o2o_merge)
```

```
    name    lat     long  ident  site       dated
0   DR-1 -49.85 -128.57    619  DR-1  1927-02-08
1   DR-3 -47.15 -126.72    734  DR-3  1939-01-07
2  MSK-4 -48.87 -123.40    837  MSK-4 1932-01-14
```

如你所见，我们现在从两个独立的数据框创建了一个新的数据框，其中的行是基于特定列集进行匹配的。用 SQL 的术语来说，用于匹配的列被称为“键”。

### 6.4.2 多对一合并

如果我们选择执行相同的合并，但这次不使用子集化的 `visited` 数据框，我们将执行多对一合并。在这种合并中，其中一个数据框的键值会重复。

点击此处查看代码图片

```
# get a count of the values in the site column
print(
    visited["site"].value_counts()
)
```

```
DR-3    4
DR-1    3
MSK-4   1
Name: site, dtype: int64
```

包含单个观测值的数据框将在合并中被复制。

点击此处查看代码图片

```
m2o_merge = site.merge(visited, left_on='name',
                      right_on='site')
print(m2o_merge)
```

| | name | lat | long | ident | site | dated |
|---|---|---|---|---|---|---|
| 0 | DR-1 | -49.85 | -128.57 | 619 | DR-1 | 1927-02-08 |
| 1 | DR-1 | -49.85 | -128.57 | 622 | DR-1 | 1927-02-10 |
| 2 | DR-1 | -49.85 | -128.57 | 844 | DR-1 | 1932-03-22 |
| 3 | DR-3 | -47.15 | -126.72 | 734 | DR-3 | 1939-01-07 |
| 4 | DR-3 | -47.15 | -126.72 | 735 | DR-3 | 1930-01-12 |
| 5 | DR-3 | -47.15 | -126.72 | 751 | DR-3 | 1930-02-26 |
| 6 | DR-3 | -47.15 | -126.72 | 752 | DR-3 | NaN |
| 7 | MSK-4 | -48.87 | -123.40 | 837 | MSK-4 | 1932-01-14 |

站点信息（name、lat 和 long）被复制并与访问数据匹配。

### 6.4.3 多对多合并

最后，有时我们希望基于多个列进行匹配。例如，假设我们有两个数据框，一个来自 person 与 survey 的合并，另一个来自 visited 与 survey 的合并。

> **警告**

所有执行合并的代码都使用相同的方法，`.merge()`。导致结果不同的唯一因素是左和/或右数据框是否具有重复的键。

在实践中，你通常不希望进行多对多合并。因为这意味着键的笛卡尔积被连接在一起。也就是说，重复值的每种组合都被组合在一起。

点击此处查看代码图片

```
ps = person.merge(survey, left_on='ident',
                  right_on='person')
vs = visited.merge(survey, left_on='ident',
                   right_on='taken')

print(ps)
```

| | ident | personal | family | taken | person | quant | reading |
|---|---|---|---|---|---|---|---|
| 0 | dyer | William | Dyer | 619 | dyer | rad | 9.82 |
| 1 | dyer | William | Dyer | 619 | dyer | sal | 0.13 |
| 2 | dyer | William | Dyer | 622 | dyer | rad | 7.80 |
| 3 | dyer | William | Dyer | 622 | dyer | sal | 0.09 |
| 4 | pb | Frank | Pabodie | 734 | pb | rad | 8.41 |
| .. | ... | ... | ... | ... | ... | ... | ... |
| 14 | lake | Anderson | Lake | 837 | lake | rad | 1.46 |
| 15 | lake | Anderson | Lake | 837 | lake | sal | 0.21 |
| 16 | roe | Valentina | Roerich | 752 | roe | sal | 41.60 |
| 17 | roe | Valentina | Roerich | 837 | roe | sal | 22.50 |
| 18 | roe | Valentina | Roerich | 844 | roe | rad | 11.25 |

[19 行 x 7 列]

```
print(vs)
```

| | ident | site | dated | taken | person | quant | reading |
|---|---|---|---|---|---|---|---|
| 0 | 619 | DR-1 | 1927-02-08 | 619 | dyer | rad | 9.82 |
| 1 | 619 | DR-1 | 1927-02-08 | 619 | dyer | sal | 0.13 |
| 2 | 622 | DR-1 | 1927-02-10 | 622 | dyer | rad | 7.80 |
| 3 | 622 | DR-1 | 1927-02-10 | 622 | dyer | sal | 0.09 |
| 4 | 734 | DR-3 | 1939-01-07 | 734 | pb | rad | 8.41 |
| .. | ... | ... | ... | ... | ... | ... | ... |
| 16 | 752 | DR-3 | NaN | 752 | roe | sal | 41.60 |
| 17 | 837 | MSK-4 | 1932-01-14 | 837 | lake | rad | 1.46 |
| 18 | 837 | MSK-4 | 1932-01-14 | 837 | lake | sal | 0.21 |
| 19 | 837 | MSK-4 | 1932-01-14 | 837 | roe | sal | 22.50 |
| 20 | 844 | DR-1 | 1932-03-22 | 844 | roe | rad | 11.25 |

[21 行 x 7 列]

我们知道正在发生多对多合并，因为**左**和**右**数据框的键中都有重复值。

点击此处查看代码图片

```
print(
    ps["quant"].value_counts()
)
```

```
rad    8
sal    8
temp    3
Name: quant, dtype: int64
```

```
print(
    vs["quant"].value_counts()
)
```

```
sal      9
rad      8
temp     4
Name: quant, dtype: int64
```

我们可以通过将要匹配的多个列作为 Python 列表传递来执行多对多合并。

```
ps_vs = ps.merge(
    vs,
    left_on=["quant"],
    right_on=["quant"],
)
```

让我们只看第一行数据。

点击此处查看代码图片

```
print(ps_vs.loc[0, :])
```

```
ident_x              dyer
personal          William
family               Dyer
taken_x               619
person_x             dyer
...
site                 DR-1
dated          1927-02-08
taken_y               619
person_y             dyer
reading_y           9.82
Name: 0, Length: 13, dtype: object
```

如果列名存在冲突，Pandas 会自动为列名添加后缀。在输出中，_x 指的是来自左dataframe，而 `_y` 后缀则来自右侧 dataframe 的值。

### 6.4.4 使用断言检查你的工作

在合并前后检查工作的一个简单方法是查看合并前后数据的行数。如果你最终得到的行数**多于**你正在合并的任何一个 dataframe，那就意味着发生了多对多合并，而这通常是你不希望出现的情况。

点击此处查看代码图片

```
print(ps.shape) # 左侧 dataframe

(19, 7)

print(vs.shape) # 右侧 dataframe

(21, 7)

print(ps_vs.shape) # 合并后

(148, 13)
```

一种检查工作的方法是在你知道存在不良条件时让你的代码失败。你可以通过使用 Python 的 `assert` 语句来实现这一点。当表达式求值为 `True` 时，`assert` 不会返回任何内容，你的代码将继续执行下一个表达式。

```
# 预期此表达式为真
# 注意没有输出
assert vs.shape[0] == 21
```

然而，如果 `assert` 的表达式求值为 `False`，它将抛出一个 `AssertionError`，你的代码将停止执行。

点击此处查看代码图片

```
assert ps_vs.shape[0] <= vs.shape[0]
```

AssertionError:

使用 `assert` 是在代码中内置检查的好技巧，无需运行代码并目视检查结果。这也是为函数创建“单元测试”的基础。

## 结论

有时，你可能需要根据你试图回答的问题来组合数据的各个部分或多个数据集。然而，请记住，分析所需的数据并不一定等同于存储的最佳数据形式。

上一个示例中使用的调查数据分为四个独立的部分，需要合并在一起。合并表格后，行中出现了大量冗余信息。从数据存储和数据录入的角度来看，这些重复中的每一个都可能导致错误和数据不一致。这就是 Hadley 所说的整洁数据中“每种观测单元类型形成一个表”的含义。

## 数据规范化

原始“整洁数据”论文的最后一点指出，数据要整洁，“……每种观测单元类型形成一个表。”然而，通常我们需要将多个数据集组合在一起以便进行分析（第 6 章）。但是，当我们考虑如何以减少重复量和潜在错误的方式来存储和管理数据时，我们应该尝试将数据规范化为单独的表，这样当我们再次组合数据时，单个修复就可以传播。

## 学习目标

-   识别整洁数据和数据规范化之间的区别
-   应用数据子集划分将数据拆分为规范化的部分

### 7.1 表中的多个观测单元（规范化）

了解表中是否表示多个观测单元的最简单方法之一是查看每一行，并注意任何在行与行之间重复的单元格或值。这在政府教育管理数据中非常常见，其中学生人口统计数据为每个学生每年入学时报告，以及其他随时间跟踪值的数据集。

让我们再次查看我们在第 4.1.2 节中清理的 Billboard 数据。

点击此处查看代码图片

```
import pandas as pd
billboard = pd.read_csv('data/billboard.csv')

billboard_long = billboard.melt(
    id_vars=["year", "artist", "track", "time",
             "date.entered"],
    var_name="week",
    value_name="rating",
)

print(billboard_long)
```

```
   year            artist
track  time  \n0   2000            2 Pac  Baby Don't Cry
(Keep...  4:22
1   2000          2Ge+her  The Hardest Part Of
...  3:15
2   2000      3 Doors Down
Kryptonite  3:53
3   2000      3 Doors Down
Loser  4:24
4   2000          504 Boyz              Wobble
Wobble  3:35
...       ...              ...
...  ...
24087  2000        Yankee Grey       Another Nine
Minutes  3:10
24088  2000  Yearwood, Trisha         Real Live
Woman  3:55
24089  2000    Ying Yang Twins  Whistle While You
Tw...  4:19
24090  2000      Zombie Nation              Kernkraft
400 3:30
24091 2000 matchbox twenty
Bent 4:12
```

| | date.entered | week | rating |
|---|---|---|---|
| 0 | 2000-02-26 | wk1 | 87.0 |
| 1 | 2000-09-02 | wk1 | 91.0 |
| 2 | 2000-04-08 | wk1 | 81.0 |
| 3 | 2000-10-21 | wk1 | 76.0 |
| 4 | 2000-04-15 | wk1 | 57.0 |
| ... | ... | ... | ... |
| 24087 | 2000-04-29 | wk76 | NaN |
| 24088 | 2000-04-01 | wk76 | NaN |
| 24089 | 2000-03-18 | wk76 | NaN |
| 24090 | 2000-09-02 | wk76 | NaN |
| 24091 | 2000-04-29 | wk76 | NaN |

[24092 行 x 7 列]

假设我们根据特定曲目对数据进行子集划分：

点击此处查看代码图片

```
print(billboard_long.loc[billboard_long.track == 'Loser'])
```

| | year | artist | track | time | date.entered | week | rating |
|---|---|---|---|---|---|---|---|
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk1 | 76.0 |
| 320 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk2 | 76.0 |
| 637 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk3 | 72.0 |
| 954 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk4 | 69.0 |
| 1271 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk5 | 67.0 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 22510 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk72 | NaN |
| 22827 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk73 | NaN |
| 23144 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk74 | NaN |
| 23461 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk75 | NaN |
| 23778 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk76 | NaN |

[76 行 x 7 列]

我们可以看到，这个表实际上包含两种类型的数据：曲目信息和每周排名。最好将曲目信息存储在单独的表中。这样，存储在 `year`、`artist`、`track` 和 `time` 列中的信息就不会在数据集中重复。如果数据是手动输入的，这一点尤其重要。在数据录入过程中一遍又一遍地重复相同的值会增加数据不一致的风险。

我们可以将 `year`、`artist`、`track` 和 `time` 放在一个新的 dataframe 中，其中每个唯一的值集被分配一个唯一的 ID。然后，我们可以在第二个 dataframe 中使用这个唯一的 ID，该 dataframe 代表输入日期、歌曲、日期、周数和排名。整个这个过程可以看作是反转[第 6 章](Chapter 6)中描述的连接和合并数据的步骤。

[点击此处查看代码图片](Click here to view code image)

```
billboard_songs = billboard_long[
    ["year", "artist", "track", "time"]
]
print(billboard_songs.shape)
```

(24092, 4)

我们知道这个 dataframe 中有重复的条目，所以我们需要删除重复的行。

点击此处查看代码图片

```
billboard_songs =
billboard_songs.drop_duplicates()
print(billboard_songs.shape)
```

(317, 4)

然后，我们可以为每一行数据分配一个唯一的值。有很多种方法可以做到这一点，这里我们取索引值并加 1，这样它就不会从 0 开始。

点击此处查看代码图片

```
billboard_songs['id'] = billboard_songs.index +
1
print(billboard_songs)
```

| | year | artist | track | time | id |
|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 1 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 3 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 4 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 5 |
| ... | ... | ... | ... | ... | ... |
| 312 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 | 313 |
| 313 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 | 314 |
| 314 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 | 315 |
| 315 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 | 316 |
| 316 | 2000 | matchbox twenty | Bent | 4:12 | 317 |

[317 行 x 5 列]

现在我们有了一个关于歌曲的单独 dataframe，我们可以使用新创建的 `id` 列将歌曲与其每周排名匹配起来。

[点击此处查看代码图片](Click here to view code image)

```
# 将歌曲 dataframe 合并到原始数据集
billboard_ratings = billboard_long.merge(
    billboard_songs, on=["year", "artist",
    "track", "time"]
)
print(billboard_ratings.shape)

(24092, 8)
```

print(billboard_ratings)

```
      year          artist
track  time  \n0      2000          2 Pac  Baby Don't Cry
(Keep...  4:22
1      2000          2 Pac  Baby Don't Cry
(Keep...  4:22
2      2000          2 Pac  Baby Don't Cry
(Keep...  4:22
3      2000          2 Pac  Baby Don't Cry
(Keep...  4:22
4      2000          2 Pac  Baby Don't Cry
(Keep...  4:22
...      ...          ...
...      ...
24087  2000  matchbox twenty
Bent  4:12
24088  2000  matchbox twenty
Bent  4:12
24089  2000  matchbox twenty
Bent  4:12
24090  2000  matchbox twenty
Bent  4:12
24091  2000  matchbox twenty
Bent  4:12
```

```
    date.entered  week  rating  id
0      2000-02-26   wk1    87.0   1
1      2000-02-26   wk2    82.0   1
2      2000-02-26   wk3    72.0   1
3      2000-02-26   wk4    77.0   1
4          2000-02-26    wk5   87.0        1
...                  ...    ...    ...       ...
24087    2000-04-29   wk72    NaN      317
24088    2000-04-29   wk73    NaN      317
24089    2000-04-29   wk74    NaN      317
24090    2000-04-29   wk75    NaN      317
24091    2000-04-29   wk76    NaN      317

[24092 rows x 8 columns]
```

最后，我们选择需要的列，将其放入评分数据框中。

点击此处查看代码图片

```
billboard_ratings = billboard_ratings[
    ["id", "date.entered", "week", "rating"]
]
print(billboard_ratings)
```

```
      id date.entered   week  rating
0       1   2000-02-26    wk1    87.0
1       1   2000-02-26    wk2    82.0
2       1   2000-02-26    wk3    72.0
3       1   2000-02-26    wk4    77.0
4       1   2000-02-26    wk5    87.0
...   ...          ...    ...     ...
24087  317   2000-04-29   wk72     NaN
24088  317   2000-04-29   wk73     NaN
24089  317   2000-04-29   wk74     NaN
24090  317   2000-04-29   wk75     NaN
24091  317   2000-04-29   wk76     NaN

[24092 rows x 4 columns]
```

## 结论

本章探讨了如何减少数据中的重复信息，以实现高效的数据存储。数据规范化可以看作是为分析、可视化和模型拟合准备数据的逆过程。但通常你需要将多个规范化的数据集组合成一个整洁的数据集。

## 分组操作：拆分-应用-合并

分组操作是聚合、转换和过滤数据的强大方式。它们依赖于“拆分-应用-合并”的核心思想：

1.  数据根据一个或多个键被拆分成独立的部分。
2.  对数据的每个部分应用一个函数。
3.  将每个部分的结果合并起来，创建一个新的数据集。

这是一个强大的概念，因为原始数据的各个部分可以被拆分成独立的部分来执行计算。如果你过去使用过数据库，那么你应该认识到 Pandas 的 `.groupby()` 工作方式与 SQL 的 `GROUP BY` 完全相同。“拆分-应用-合并”的概念在使用分布式计算的“大数据”系统中也被广泛使用，数据被拆分成独立的部分并分派到单独的服务器上，在那里应用一个函数，然后将结果合并起来。

本章展示的所有技术都可以在不使用 `.groupby()` 方法的情况下完成。例如：

-   聚合可以通过对数据框进行条件子集选择来完成
-   转换可以通过将一列传递给一个单独的函数来完成
-   过滤可以通过条件子集选择来完成

然而，当你使用 `.groupby()` 语句处理数据时，你的代码可以运行得更快，在需要创建多个分组时具有更大的灵活性，并且可以更轻松地在分布式或并行系统上处理更大的数据集。

## 学习目标

-   理解什么是分组数据
-   使用 `.groupby()` 操作计算数据摘要
-   对分组数据执行聚合、转换和过滤操作
-   按组分离数据以进行单独计算

### 8.1 聚合

聚合是获取多个值并返回**单个值**的过程。计算算术平均值就是一个例子，多个值被平均以产生一个单值。

#### 8.1.1 基本的单变量分组聚合

第 1.4.1 节展示了如何使用 `gapminder` 数据集计算分组均值。我们计算了数据中每一年的平均预期寿命并绘制了图表。这是使用分组操作进行数据聚合的一个例子；也就是说，我们使用了 `.groupby()` 方法来计算每年所有值的摘要统计量——均值。

聚合有时也被称为汇总。这两个术语都意味着涉及某种形式的数据缩减。例如，当你计算一个摘要统计量（如均值）时，你是在获取多个值并用一个单值替换它们。数据量现在变小了。

点击此处查看代码图片

```
import pandas as pd
df = pd.read_csv('data/gapminder.tsv', sep='\t')
```

```
# 计算每年的平均预期寿命
avg_life_exp_by_year = df.groupby('year')["lifeExp"].mean()

print(avg_life_exp_by_year)
```

```
year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64
```

分组语句可以看作是为列的每个唯一值（或列的唯一值对）创建一个子集。例如，我们可以获取列中唯一值的列表。

点击此处查看代码图片

```
# 获取数据中唯一的年份列表
years = df.year.unique()
print(years)
```

```
[1952 1957 1962 1967 1972 1977 1982 1987 1992 1997 2002 2007]
```

我们可以遍历每个年份并选择数据子集。

点击此处查看代码图片

```
# 选择1952年的数据子集
y1952 = df.loc[df.year == 1952, :]
print(y1952)
```

| pop | country | continent | year | lifeExp |
|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 |
| 8425333 | | | | |
| 12 | Albania | Europe | 1952 | 55.230 |
| 1282697 | | | | |
| 24 | Algeria | Africa | 1952 | 43.077 |
| 9279525 | | | | |
| 36 | Angola | Africa | 1952 | 30.015 |
| 4232095 | | | | |
| 48 | Argentina | Americas | 1952 | 62.485 |
| 17876956 | | | | |
| ... | ... | ... | ... | ... |
| 1644 | Vietnam | Asia | 1952 | 40.412 |
| 26246839 | | | | |
| 1656 | West Bank and Gaza | Asia | 1952 | 43.160 |
| 1030585 | | | | |
| 1668 | Yemen, Rep. | Asia | 1952 | 32.548 |
| 4963829 | | | | |
| 1680 | Zambia | Africa | 1952 | 42.038 |
| 2672000 | | | | |
| 1692 | Zimbabwe | Africa | 1952 | 48.451 |
| 3080907 | | | | |

```
gdpPercap
0       779.445314
12     1601.056136
24     2449.008185
36     3520.610273
48     5911.315053
...           ...
1644    605.066492
1656   1515.592329
1668    781.717576
1680   1147.388831
1692    406.884115

[142 rows x 6 columns]
```

最后，我们可以对子集数据执行一个函数。这里我们计算 `lifeExp` 值的均值。

点击此处查看代码图片

```
y1952_mean = y1952["lifeExp"].mean()
print(y1952_mean)
```

49.057619718309866

`.groupby()` 方法本质上为每一年（即，拆分数据）重复这个过程，计算均值（即，应用一个函数），并方便地将所有结果返回到一个数据框中（即，将值合并在一起）。
当然，均值并不是你可以使用的唯一类型的聚合函数。Pandas 中有许多内置方法可以与 `.groupby()` 方法一起使用。

#### 8.1.2 内置聚合方法

表 8.1 提供了你可以用于聚合数据的内置 Pandas 方法的非详尽列表。

##### 表 8.1 可与 .groupby() 一起使用的方法和函数

| Pandas 方法 | Numpy/Scipy 函数 | 描述 |
| :--- | :--- | :--- |
| .count() | np.count_nonzero() | 频率计数，**不**包括 NaN 值 |
| .size() | | 频率计数，**包括** NaN 值 |
| .mean() | np.mean() | 值的均值 |
| .std() | np.std() | 样本标准差 |
| .min() | np.min() | 最小值 |
| .quantile(q=0.25) | np.percentile(q=0.25) | 值的第 25 百分位数 |
| .quantile(q=0.50) | np.percentile(q=0.50) | 值的第 50 百分位数 |
| .quantile(q=0.75) | np.percentile(q=0.75) | 值的第 75 百分位数 |
| .max() | np.max() | 最大值 |
| .sum() | np.sum() | 值的总和 |
| .var() | np.var() | 无偏方差 |
| .sem() | scipy.stats.sem() | 均值的无偏标准误差 |
| .describe() | scipy.stats.describe() | 计数、均值、标准差、最小值、25%、50%、75% 和最大值 |
| .first() | | 返回第一行 |

| Pandas 方法 | Numpy/Scipy 函数 | 描述 |
| :--- | :--- | :--- |
| .last() | | 返回最后一行 |
| .nth() | | 返回第 *n* 行（Python 从 0 开始计数） |

例如，我们可以使用 `.describe()` 同时计算多个汇总统计量。

点击此处查看代码图片

```
# 按大洲分组并描述每个组
continent_describe = df.groupby('continent')
["lifeExp"].describe()
print(continent_describe)
```

| continent | count | mean | std | min | 25% | 50% | 75% | max |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Africa | 624.0 | 48.865330 | 9.150210 | 23.599 | 42.37250 | 47.7920 | 54.20250 | 76.44200 |
| Americas | 300.0 | 64.658737 | 9.345088 | 37.579 | 58.41000 | 67.0480 | 71.69550 | 80.65300 |
| Asia | 396.0 | 60.064903 | 11.864532 | 28.801 | 51.42625 | 61.7915 | 69.50525 | 82.60300 |
| Europe | 360.0 | 71.903686 | 5.433178 | 43.585 | 69.57000 | 72.2410 | 75.44500 | 81.75700 |
| Oceania | 24.0 | 74.326208 | 3.795611 | 69.120 | 71.20500 | 73.6650 | 76.94500 | 81.23500 |

Africa 54.41150 76.442
Americas 71.69950 80.653
Asia 69.50525 82.603
Europe 75.45050 81.757
Oceania 77.55250 81.235

#### 8.1.3 聚合函数

你也可以使用表 8.1 “Pandas 方法”列中未列出的聚合函数。无需直接调用聚合方法，你可以调用 `.agg()` 或 `.aggregate()` 方法，并在其中传入所需的聚合函数。使用 `.agg()` 或 `.aggregate()` 时，你将使用表 8.1 “Numpy/Scipy 函数”列中列出的函数。

> **注意**
`.agg()` 方法是 `.aggregate()` 的别名。Pandas 文档建议你使用别名 `.agg()`，而不是完整拼写的方法。

##### 8.1.3.1 来自其他库的函数

我们可以通过将函数传入 `.agg()` 方法来使用 `numpy` 库中的 `mean()` 函数。

点击此处查看代码图片

```
import numpy as np

# 按大洲计算平均预期寿命
# 但使用 np.mean 函数
cont_le_agg = df.groupby('continent')
["lifeExp"].agg(np.mean)

print(cont_le_agg)
```

continent
Africa          48.865330
Americas        64.658737
Asia            60.064903
Europe          71.903686
Oceania         74.326208
Name: lifeExp, dtype: float64

> **注意**

当我们把函数传入 `.agg()` 时，我们只需要实际的函数对象，而不需要“调用”该函数。这就是为什么我们写 `np.mean` 而不是 `np.mean()`。这类似于我们在[第 5 章](#)中调用 `.apply()` 的方式。

##### 8.1.3.2 自定义用户函数

有时我们可能想要执行 Pandas 或其他库未提供的计算。我们可以编写自己的函数来执行所需的计算，并同样在 `.agg()` 中使用它。

让我们创建自己的均值函数。回顾一下均值函数：

$$mean = x = \frac{1}{n} \sum_{i=1}^{n} x_i \quad (8.1)$$

[点击此处查看代码图片](#)

```
def my_mean(values):
    """我计算均值的版本"""
    # 获取数字总数作为分母
    n = len(values)

    # 从 0 开始求和
    sum = 0
    for value in values:
        # 将每个值加到累加和中
        sum += value

    # 返回累加和除以值的数量
    return sum / n
```

请注意，我们编写的函数只接受一个参数 `values`。然而，传入函数的是整个值序列。这就是为什么我们需要遍历这些值来求和。
另外，我们本可以在函数中使用 `values.sum()` 来计算总和，这实际上比当前 `for` 循环的写法能更好地处理缺失值。请参阅[第 5 章](#)复习这些概念。
我们可以将自定义函数直接传入 `.agg()` 或 `.aggregate()` 方法，使用 `my_mean`。

[点击此处查看代码图片](#)

```
# 在 agg 中使用我们的自定义函数
agg_my_mean = df.groupby('year')
["lifeExp"].agg(my_mean)

print(agg_my_mean)
```

```
year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64
```

最后，我们可以编写接受多个参数的函数。只要第一个参数接收来自数据框的值序列，你就可以将其他参数作为关键字参数传入 `.agg()` 或 `.aggregate()`。
在下面的例子中，我们将计算全球平均预期寿命 `diff_value`，并从每个分组值中减去它。

[点击此处查看代码图片](http://example.com)

```
def my_mean_diff(values, diff_value):
    """均值与 diff_value 之间的差值
    """
    n = len(values)
    sum = 0
    for value in values:
        sum += value
    mean = sum / n
    return(mean - diff_value)

# 计算全球平均预期寿命
# 均值
global_mean = df["lifeExp"].mean()
print(global_mean)
```

59.474439366197174

```
# 带有多个参数的自定义聚合函数
agg_mean_diff = (
    df
    .groupby("year")
    ["lifeExp"]
    .agg(my_mean_diff, diff_value=global_mean)
)

print(agg_mean_diff)
```

```
year
1952    -10.416820
1957     -7.967038
1962     -5.865190
1967     -3.796150
1972     -1.827053
          ...
1987      3.738173
1992      4.685899
1997      5.540237
2002      6.220483
2007      7.532983
Name: lifeExp, Length: 12, dtype: float64
```

#### 8.1.4 同时使用多个函数

当我们想要计算多个聚合函数时，可以将各个函数作为 Python 列表传入 `.agg()` 或 `.aggregate()`。你可以在此处使用的函数示例列在[表 8.1](Table 8.1) 的 “Numpy/Scipy 函数” 列中。

点击此处查看代码图片

```
# 按大洲计算 lifeExp 的计数、均值、标准差
gdf = (
    df
    .groupby("year")
    ["lifeExp"]
    .agg([np.count_nonzero, np.mean, np.std])
)

print(gdf)
```

| year | count_nonzero | mean | std |
|---|---|---|---|
| 1952 | 142 | 49.057620 | 12.225956 |
| 1957 | 142 | 51.507401 | 12.231286 |
| 1962 | 142 | 53.609249 | 12.097245 |
| 1967 | 142 | 55.678290 | 11.718858 |
| 1972 | 142 | 57.647386 | 11.381953 |
| ... | ... | ... | ... |
| 1987 | 142 | 63.212613 | 10.556285 |
| 1992 | 142 | 64.160338 | 11.227380 |
| 1997 | 142 | 65.014676 | 11.559439 |
| 2002 | 142 | 65.694923 | 12.279823 |
| 2007 | 142 | 67.007423 | 12.073021 |

[12 行 x 3 列]

#### 8.1.5 在 .agg() / .aggregate() 中使用字典

你还可以通过其他方式在 `.agg()` 和 `.aggregate()` 方法中应用函数。例如，你可以向 `.agg()` 传入一个 Python 字典。但是，结果会因你是直接在 `DataFrame` 上聚合还是在 `Series` 对象上聚合而有所不同。

##### 8.1.5.1 在 DataFrame 上

当在分组的 `DataFrame` 上指定一个 `dict` 时，键是 `DataFrame` 的列，值是用于聚合计算的函数。这种方法允许你对一个或多个变量进行分组，并同时对不同的列使用不同的聚合函数。

点击此处查看代码图片

```
# 在数据框上使用字典对不同列进行聚合
# 对于每一年，计算平均 lifeExp、中位数 pop 和中位数 gdpPercap
gdf_dict = df.groupby("year").agg(
    {
        "lifeExp": "mean",
        "pop": "median",
        "gdpPercap": "median"
    }
)

print(gdf_dict)
```

| year | lifeExp | pop | gdpPercap |
|---|---|---|---|
| 1952 | 49.057620 | 3943953.0 | 1968.528344 |
| 1957 | 51.507401 | 4282942.0 | 2173.220291 |
| 1962 | 53.609249 | 4686039.5 | 2335.439533 |
| 1967 | 55.678290 | 5170175.5 | 2678.334740 |
| 1972 | 57.647386 | 5877996.5 | 3339.129407 |
| ... | ... | ... | ... |
| 1987 | 63.212613 | 7774861.5 | 4280.300366 |
| 1992 | 64.160338 | 8688686.5 | 4386.085502 |
| 1997 | 65.014676 | 9735063.5 | 4781.825478 |
| 2002 | 65.694923 | 10372918.5 | 5319.804524 |
| 2007 | 67.007423 | 10517531.0 | 6124.371108 |

[12 行 x 3 列]

##### 8.1.5.2 在 Series 上

过去，在 `.groupby()` 之后向 `Series` 传入一个 `dict` 允许你直接计算汇总统计量作为返回值，其中 `dict` 的键是新列名。然而，这种表示法与将 `dicts` 传入分组 `DataFrame` 时的行为不一致，如[第 8.1.5.1 节](#section-8-1-5-1)中的示例所示。要在分组系列计算的输出中使用用户定义的列名，你需要在事后重命名这些列。

点击此处查看代码图片

```
gdf = (
    df
    .groupby("year")
    ["lifeExp"]
    .agg(
        [
            np.count_nonzero,
            np.mean,
            np.std,
        ]
    )
    .rename(
```

### 8.2 转换

当我们转换数据时，我们将数据框中的值传递给一个函数。该函数随后“转换”数据。与`.agg()`可以接受多个值并返回单个（聚合）值不同，`.transform()`接受多个值并返回值的一对一转换。也就是说，它不会减少数据量。

#### 8.2.1 Z分数示例

让我们按年份计算我们预期寿命数据的*z*分数。*z*分数标识了数据点距离数据均值的标准差数。它将我们的数据以0为中心，标准差为1。这项技术使我们的数据标准化，使得比较具有不同单位的不同变量变得更加容易。

以下是计算*z*分数的公式：

$$z = \frac{x-\mu}{\sigma} \quad (8.2)$$

- $x$ 是我们数据集中的一个数据点
- $\mu$ 是我们数据集的平均值，如公式8.1所计算
- $\sigma$ 是标准差，如公式8.3所计算

$$\sigma = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (x_i - \mu)^2} \quad (8.3)$$

让我们编写一个计算*z*分数的Python函数。

点击此处查看代码图片

```python
def my_zscore(x):
    '''Calculates the z-score of provided data
    'x' is a vector or series of values
    '''
    return((x - x.mean()) / x.std())
```

现在我们可以使用这个函数按组对数据进行`.transform()`。

点击此处查看代码图片

```python
transform_z = df.groupby('year')["lifeExp"].transform(my_zscore)

print(transform_z)
```

```
0       -1.656854
1       -1.731249
2       -1.786543
3       -1.848157
4       -1.894173
        ...
1699    -0.081621
1700    -0.336974
1701    -1.574962
1702    -2.093346
1703    -1.948180
Name: lifeExp, Length: 1704, dtype: float64
```

注意我们原始数据框的形状，以及transform_z值的形状。两者具有相同的行数和数据。

点击此处查看代码图片

```python
# note the number of rows in our data
print(df.shape)
```

```
(1704, 6)
```

```python
# note the number of values in our transformation
print(transform_z.shape)
```

```
(1704,)
```

scipy库有自己的zscore()函数。让我们在.groupby() .transform()中使用它的zscore()函数，并将其与不使用.groupby()时的情况进行比较。

点击此处查看代码图片

```python
from scipy.stats import zscore

# calculate a grouped zscore
sp_z_grouped = df.groupby('year')["lifeExp"].transform(zscore)

# calculate a nongrouped zscore
sp_z_nogroup = zscore(df["lifeExp"])
```

注意，并非所有的zscore()值都相同。

```python
# grouped z-score
print(transform_z.head())
```

```
0    -1.656854
1    -1.731249
2    -1.786543
3    -1.848157
4    -1.894173
Name: lifeExp, dtype: float64
```

```python
# grouped z-score using scipy
print(sp_z_grouped.head())
```

```
0    -1.662719
1    -1.737377
2    -1.792867
3    -1.854699
4    -1.900878
Name: lifeExp, dtype: float64
```

```python
# nongrouped z-score
print(sp_z_nogroup[:5])
```

```
0    -2.375334
1    -2.256774
2    -2.127837
3    -1.971178
4    -1.811033
Name: lifeExp, dtype: float64
```

我们的分组结果是相似的。然而，当我们在`.groupby()`之外计算z分数时，我们得到的是在整个数据集上计算的z分数，而不是按组分解的。

#### 8.2.2 缺失值示例

第9章涵盖了缺失值，并探讨了我们如何填充缺失值。在该章的埃博拉数据集示例中，使用`.interpolate()`方法或向前/向后填充数据来填充缺失数据更有意义。

在某些数据集中，用列的平均值填充缺失值也可能有意义。然而，在其他时候，根据特定组来填充缺失数据可能更有意义。让我们使用来自`seaborn`库的`tips`数据集。

点击此处查看代码图片

```python
import seaborn as sns
import numpy as np

# set the seed so results are deterministic
np.random.seed(42)

# sample 10 rows from tips
tips_10 = sns.load_dataset("tips").sample(10)

# randomly pick 4 'total_bill' values and turn them into missing
tips_10.loc[
    np.random.permutation(tips_10.index)[:4],
    "total_bill"
] = np.NaN

print(tips_10)
```

| | total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|---|
| 24 | 19.82 | 3.18 | Male | No | Sat | Dinner | 2 |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 |
| 153 | NaN | 2.00 | Male | No | Sun | Dinner | 4 |
| 211 | NaN | 5.16 | Male | Yes | Sat | Dinner | 4 |
| 198 | NaN | 2.00 | Female | Yes | Thur | Lunch | 2 |
| 176 | NaN | 2.00 | Male | Yes | Sun | Dinner | 2 |
| 192 | 28.44 | 2.56 | Male | Yes | Thur | Lunch | 2 |
| 124 | 12.48 | 2.52 | Female | No | Thur | Lunch | 2 |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2 |
| 101 | 15.38 | 3.00 | Female | Yes | Fri | Dinner | 2 |

第9章还展示了如何使用`.fillna()`方法来填充缺失值。然而，我们可能不想简单地用`total_bill`的平均值来填充缺失值。也许`sex`列中的男性和女性值有不同的消费习惯，或者`total_bill`值在一天中的时间（`time`）和桌子大小（`size`）之间有所不同。这些都是处理数据时需要考虑的有效问题。

我们可以使用`.groupby()`方法计算一个统计量来填充缺失值。我们不使用`.agg()`，而是使用`.transform()`方法。首先，让我们按`sex`统计非缺失值的数量。

点击此处查看代码图片

```python
count_sex = tips_10.groupby('sex').count()
print(count_sex)
```

```
            total_bill  tip  smoker  day  time  size
sex
Male                4    7       7    7     7     7
Female              2    3       3    3     3     3
```

这个结果给出了每个`sex`值在每个列中的非缺失值数量。男性有三个缺失值，女性有一个缺失值。现在让我们计算一个分组平均值，并使用分组平均值来填充缺失值。

点击此处查看代码图片

```python
def fill_na_mean(x):
    """Returns the average of a given vector"""
    avg = x.mean()
    return x.fillna(avg)
```

```python
# calculate a mean 'total_bill' by 'sex'
total_bill_group_mean = (
    tips_10
    .groupby("sex")
    .total_bill
    .transform(fill_na_mean)
)

# assign to a new column in the original data
# you can also replace the original column by
# using 'total_bill'
tips_10["fill_total_bill"] = total_bill_group_mean
```

如果我们只看两个`total_bill`列，我们会看到为NaN缺失值填充了不同的值。

点击此处查看代码图片

```python
print(tips_10[['sex', 'total_bill', 'fill_total_bill']])
```

| | sex | total_bill | fill_total_bill |
|---|---|---|---|
| 24 | Male | 19.82 | 19.8200 |
| 6 | Male | 8.77 | 8.7700 |
| 153 | Male | NaN | 17.9525 |
| 211 | Male | NaN | 17.9525 |
| 198 | Female | NaN | 13.9300 |
| 176 | Male | NaN | 17.9525 |
| 192 | Male | 28.44 | 28.4400 |
| 124 | Female | 12.48 | 12.4800 |
| 9 | Male | 14.78 | 14.7800 |
| 101 | Female | 15.38 | 15.3800 |

### 8.3 筛选

你可以使用`.groupby()`方法执行的最后一种操作是`.filter()`。这允许你按键拆分数据，然后对数据执行某种布尔子集操作。与所有`.groupby()`示例一样，你可以通过使用常规子集操作来完成相同的事情，如第1.3节和第2.4.1节所述。让我们使用完整的tips数据集，并查看各种`size`值的观测数量。

点击此处查看代码图片

```python
# load the tips data set
tips = sns.load_dataset('tips')

# note the number of rows in the original data
print(tips.shape)
```

```
(244, 7)
```

```python
# look at the frequency counts for the table size
print(tips['size'].value_counts())
```

```
2    156
3     38
4     37
5      5
1      4
6      4
Name: size, dtype: int64
```

输出结果显示，大小为1、5和6的表格出现频率较低。根据您的需求，您可能希望将这些数据点过滤掉。在本例中，我们希望每组包含30个或更多的观测值。为了实现这一目标，我们可以在分组操作上使用`.filter()`方法。

```python
# filter the data such that each group has more than 30 observations
tips_filtered = (
    tips
    .groupby("size")
    .filter(lambda x: x["size"].count() >= 30)
)
```

输出显示我们的数据集已被过滤。

```python
print(tips_filtered.shape)

(231, 7)

print(tips_filtered['size'].value_counts())

2    156
3     38
4     37
Name: size, dtype: int64
```

## 8.4 pandas.core.groupby.DataFrameGroupBy 对象

`.aggregate()`、`.transform()`和`.filter()`方法是Pandas中处理分组对象的常用方式。在本节中，我们将探讨分组对象的一些内部工作原理。`.groupby()`文档是了解`.groupby()`一些更细微特性的绝佳资源。<sup>1</sup>

1. groupby() 文档：
https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html

### 8.4.1 分组

在本章中，我们一直在`.groupby()`之后直接链接`.agg()`、`.transform()`或`.filter()`。然而，我们实际上可以在执行这些其他方法之前保存`.groupby()`的结果。我们将从子集化的`tips`数据集开始。

```python
tips_10 = sns.load_dataset('tips').sample(10,
random_state=42)
print(tips_10)
```

|      | total_bill | tip   | sex    | smoker | day  | time   |
|------|------------|-------|--------|--------|------|--------|
| size |            |       |        |        |      |        |
| 24   | 19.82      | 3.18  | Male   | No     | Sat  | Dinner |
| 2    |            |       |        |        |      |        |
| 6    | 8.77       | 2.00  | Male   | No     | Sun  | Dinner |
| 2    |            |       |        |        |      |        |
| 153  | 24.55      | 2.00  | Male   | No     | Sun  | Dinner |
| 4    |            |       |        |        |      |        |
| 211  | 25.89      | 5.16  | Male   | Yes    | Sat  | Dinner |
| 4    |            |       |        |        |      |        |
| 198  | 13.00      | 2.00  | Female | Yes    | Thur | Lunch  |
| 2    |            |       |        |        |      |        |
| 176  | 17.89      | 2.00  | Male   | Yes    | Sun  | Dinner |
| 2    |            |       |        |        |      |        |
| 192  | 28.44      | 2.56  | Male   | Yes    | Thur | Lunch  |
| 2    |            |       |        |        |      |        |
| 124  | 12.48      | 2.52  | Female | No     | Thur | Lunch  |
| 2    |            |       |        |        |      |        |
| 9    | 14.78      | 3.23  | Male   | No     | Sun  | Dinner |
| 2    |            |       |        |        |      |        |
| 101  | 15.38      | 3.00  | Female | Yes    | Fri  | Dinner |
| 2    |            |       |        |        |      |        |

我们可以选择只保存`groupby`对象，而不对其执行任何其他`.agg()`、`.transform()`或`.filter()`方法。

```python
# save just the grouped object
grouped = tips_10.groupby('sex')

# note that we just get back the object and its memory location
print(grouped)
```

```
<pandas.core.groupby.generic.DataFrameGroupBy object at 0x15ed37880>
```

当我们尝试打印`grouped`结果时，我们得到一个内存引用，其数据类型是Pandas的`DataFrameGroupBy`对象。在底层，实际上还没有进行任何计算，因为我们从未执行需要计算的操作。如果我们想实际查看计算后的分组，可以调用`groups`属性。

```python
# see the actual groups of the groupby
# it returns only the index
print(grouped.groups)
```

```
{'Male': [24, 6, 153, 211, 176, 192, 9], 'Female': [198, 124, 101]}
```

即使我们从`grouped`对象请求`groups`，我们也只得到数据框的`index`。可以将此索引视为指示行号。它主要用于优化性能。同样，我们还没有计算任何东西。

这种方法确实允许您只保存分组结果。然后您可以执行多个`.agg()`、`.transform()`或`.filter()`操作，而无需再次处理`.groupby()`语句。

### 8.4.2 涉及多个变量的分组计算

Python的一个优点是它遵循EAFP原则：它“请求原谅比请求许可更容易”。在本章中，我们一直在对单个列执行`.groupby()`计算。然而，如果我们在`.groupby()`之后立即指定我们想要的计算，Python将对所有它能处理的列执行计算，并静默地丢弃其余的列。

这是一个按`sex`对所有列进行分组求均值的例子。

```python
# calculate the mean on relevant columns
avgs = grouped.mean()
print(avgs)
```

```
        total_bill       tip      size
sex
Male     20.02  2.875714  2.571429
Female   13.62  2.506667  2.000000
```

如您所见，并非所有列都报告了均值。

```python
# list all the columns
print(tips_10.columns)
```

```
Index(['total_bill', 'tip', 'sex', 'smoker',
       'day', 'time', 'size'],
      dtype='object')
```

smoker、day和time列没有在结果中返回，因为这些列不包含数值，而是包含分类值。以time列为例，Dinner和Lunch这两个术语没有算术平均值。

### 8.4.3 选择特定分组

如果我们想提取特定的分组，可以使用.get_group()方法，并传入我们想要的分组。例如，如果我们想要Female的值：

```python
# get the 'Female' group
female = grouped.get_group('Female')
print(female)
```

```
        total_bill   tip     sex smoker  day    time
size
198         13.00  2.00  Female    Yes  Thur   Lunch
2
124         12.48  2.52  Female     No  Thur   Lunch
2
101         15.38  3.00  Female    Yes   Fri  Dinner
2
```

### 8.4.4 遍历分组

只保存`groupby`对象的另一个好处是，您可以单独遍历各个分组。有时，使用`for`循环来构思问题比尝试制定`.agg()`、`.transform()`或`.filter()`方法更容易。有时这可能是完成任务的唯一方法。其他时候，它可能是目前完成任务的方式，您可以稍后优化解决方案。

我们可以像遍历Python中的任何其他容器一样，使用`for`循环遍历我们的`grouped`值。

```python
for sex_group in grouped:
    print(sex_group)
```

```
('Male',        total_bill   tip     sex smoker  day    time  size
24         19.82  3.18    Male     No   Sat  Dinner     2
6           8.77  2.00    Male     No   Sun  Dinner     2
153         24.55  2.00    Male     No   Sun  Dinner     4
211         25.89  5.16    Male    Yes   Sat  Dinner     4
176         17.89  2.00    Male    Yes   Sun  Dinner     2
192         28.44  2.56    Male    Yes  Thur   Lunch     2
9           14.78  3.23    Male     No   Sun  Dinner     2)
('Female',       total_bill   tip     sex smoker  day    time  size
198         13.00  2.00  Female    Yes  Thur   Lunch     2
124         12.48  2.52  Female     No  Thur   Lunch     2
101         15.38  3.00  Female    Yes   Fri  Dinner     2)
```

如果您尝试从`grouped`对象中获取第一个索引，您将收到错误消息。此对象仍然是一个`pandas.core.groupby.DataFrameGroupBy`对象，而不是真正的Pandas容器。

```python
# you can't really get the 0 element from the grouped object
print(grouped[0])
```

```
KeyError: 'Column not found: 0'
```

现在，让我们修改`for`循环，只显示第一个元素，以及遍历`grouped`对象时我们得到的一些信息。

```python
for sex_group in grouped:
    # get the type of the object (tuple)
    print(f'the type is: {type(sex_group)}\n')

    # get the length of the object (2 elements)
    print(f'the length is: {len(sex_group)}\n')

    # get the first element
    first_element = sex_group[0]
    print(f'the first element is: {first_element}\n')

    # the type of the first element (string)
    print(f'it has a type of: {type(sex_group[0])}\n')

    # get the second element
    second_element = sex_group[1]
    print(f'the second element is:\n{second_element}\n')

    # get the type of the second element (dataframe)
    print(f'it has a type of: {type(second_element)}\n')

    # print what we have
    print(f'what we have:')
    print(sex_group)

    # stop after first iteration
    break
```

```
the type is: <class 'tuple'>

the length is: 2
```

第一个元素是：Male

它的类型是：<class 'str'>

第二个元素是：

| total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|
| 19.82 | 3.18 | Male | No | Sat | Dinner | 2 |
| 8.77 | 2.00 | Male | No | Sun | Dinner | 2 |
| 24.55 | 2.00 | Male | No | Sun | Dinner | 4 |
| 25.89 | 5.16 | Male | Yes | Sat | Dinner | 4 |
| 17.89 | 2.00 | Male | Yes | Sun | Dinner | 2 |
| 28.44 | 2.56 | Male | Yes | Thur | Lunch | 2 |
| 14.78 | 3.23 | Male | No | Sun | Dinner | 2 |

它的类型是：<class 'pandas.core.frame.DataFrame'>

我们得到的是：

('Male', total_bill tip sex smoker day time size
24 19.82 3.18 Male No Sat Dinner 2
6 8.77 2.00 Male No Sun Dinner 2
153 24.55 2.00 Male No Sun Dinner 4
211 25.89 5.16 Male Yes Sat Dinner 4
176 17.89 2.00 Male Yes Sun Dinner 2
192 28.44 2.56 Male Yes Thur Lunch 2
9 14.78 3.23 Male No Sun Dinner 2)

我们有一个包含两个元素的`元组`，其中第一个元素是一个`字符串`，代表`Male`键，第二个元素是`Male`数据的`DataFrame`。

如果你愿意，你可以跳过本章介绍的所有技术，以这种方式遍历你的分组值来进行计算。同样，有时这可能是完成任务的唯一方法。也许你有一个复杂的条件需要对每个组进行检查，或者你想将每个组分别写入不同的文件。如果你需要逐个遍历组，这个选项是可用的。

### 8.4.5 多重分组

到目前为止，在本章中，我们只在`.groupby()`方法中包含了一个变量。实际上，我们可以在`.groupby()`过程中添加多个变量。[第1.4.1节](Section 1.4.1)简要展示了这样一个例子。

假设我们想按性别（`sex`）、一天中的时间（`time`）和星期几（`day`）来计算`tips`数据的`平均值`。我们可以传入一个Python`列表` `['sex', 'time']`，而不是我们一直使用的单个字符串。

[点击此处查看代码图片](Click here to view code image)

```python
# 按性别和时间计算平均值
bill_sex_time = tips_10.groupby(['sex', 'time'])

group_avg = bill_sex_time.mean()
```

### 8.4.6 展平结果（.reset_index()）

本节将涵盖的最后一个主题是`.groupby()`语句的结果。让我们看看刚刚计算的`group_avg`的类型。

点击此处查看代码图片

```python
# group_avg的类型
print(type(group_avg))
```

```
<class 'pandas.core.frame.DataFrame'>
```

我们得到了一个DataFrame，但结果看起来有点奇怪：数据框中似乎有空单元格。
如果我们查看列，会得到预期的结果。

点击此处查看代码图片

```python
print(group_avg.columns)
```

```
Index(['total_bill', 'tip', 'size'],
dtype='object')
```

然而，当我们查看索引时，会发生更有趣的事情。

点击此处查看代码图片

```python
print(group_avg.index)
```

```
MultiIndex([('Male', 'Lunch'),
           ('Male', 'Dinner'),
           ('Female', 'Lunch'),
           ('Female', 'Dinner')],
          names=['sex', 'time'])
```

如果我们愿意，可以使用MultiIndex。如果我们想得到一个常规的扁平数据框，可以在结果上调用`.reset_index()`方法。

点击此处查看代码图片

```python
group_method = tips_10.groupby(['sex',
'time']).mean().reset_index()
print(group_method)
```

| sex | time | total_bill | tip | size |
|---|---|---|---|---|
| 0 | Male | Lunch | 28.440000 | 2.560000 | 2.000000 |
| 1 | Male | Dinner | 18.616667 | 2.928333 | 2.666667 |
| 2 | Female | Lunch | 12.740000 | 2.260000 | 2.000000 |
| 3 | Female | Dinner | 15.380000 | 3.000000 | 2.000000 |

或者，我们可以在`.groupby()`方法中使用`as_index=False`参数（默认值为`True`）。

点击此处查看代码图片

```python
group_param = tips_10.groupby(['sex', 'time'],
as_index=False).mean()
print(group_param)
```

| sex | time | total_bill | tip | size |
|---|---|---|---|---|
| 0 | Male | Lunch | 28.440000 | 2.560000 | 2.000000 |
| 1 | Male | Dinner | 18.616667 | 2.928333 | 2.666667 |
| 2 | Female | Lunch | 12.740000 | 2.260000 | 2.000000 |
| 3 | Female | Dinner | 15.380000 | 3.000000 | 2.000000 |

## 8.5 使用MultiIndex

有时，你可能想在`.groupby()`方法之后链接计算。你总是可以“展平”结果，然后执行另一个`.groupby()`语句，但这可能并不总是执行计算的最有效方式。
我们从芝加哥流感病例的流行病学模拟数据开始（这是一个相当大的数据集）。

点击此处查看代码图片

```python
# 注意我们甚至可以读取压缩的zip文件中的csv
intv_df = pd.read_csv('data/epi_sim.zip')

print(intv_df)
```

```
   ig_type  intervened         pid  rep  sid        tr
0        3          40  294524448    1  201  0.000135
1        3          40  294571037    1  201  0.000135
2        3          40  290699504    1  201  0.000135
3        3          40  288354895    1  201  0.000135
4        3          40  292271290    1  201  0.000135
...      ...        ...         ...  ...  ...       ...
9434648  2          87  345636694    2  201  0.000166
9434649  3          87  295125214    2  201  0.000166
9434650  2          89  292571119    2  201  0.000166
9434651  3          89  292528142    2  201  0.000166
9434652  2          95  291956763    2  201  0.000166

[9434653 rows x 6 columns]
```

### 关于流行病学模拟数据集

该数据集来自一个使用名为Indemics的程序运行的模拟。它由弗吉尼亚理工学院网络动力学与模拟科学实验室开发。

该程序的参考文献是：

- Bisset KR, Chen J, Deodhar S, Feng X, Ma Y, Marathe MV. Indemics: An interactive high-performance computing framework for data intensive epidemic modeling. *ACM Transactions on Modeling and Computer Simulation*. 2014; 24(1):10. 1145/2501602. doi:10.1145/2501602.
- Deodhar S, Bisset K, Chen J, Ma Y, Marathe MV. Enhancing software capability through integration of distinct software in epidemiological systems. 2nd ACM SIGHIT International Health Informatics Symposium, 2012.
- Bisset KR, Chen J, Feng X, Ma Y, Marathe MV. Indemics: An interactive data intensive framework for high performance epidemic simulation. In *Proceedings the 24rd International Conference on Conference on Supercomputing*. 2010; 233-242.

该数据集包含六列：

- `ig_type`：边类型（网络中两个节点之间的关系类型，例如“学校”和“工作”）
- `intervened`：模拟中对给定人员（`pid`）进行干预的时间
- `pid`：模拟人员的ID号
- `rep`：重复运行（每组模拟参数运行多次）
- `sid`：模拟ID
- `tr`：流感病毒的传播能力值

让我们统计每个重复运行、干预时间和治疗值的干预次数。这里，我们任意统计`ig_type`。我们只需要一个值来获取各组的观测计数。

[点击此处查看代码图片](http://example.com)

```python
count_only = (
    intv_df
    .groupby(["rep", "intervened", "tr"])
    ["ig_type"]
    .count()
)

print(count_only)
```

```
rep  intervened  tr
0    8           0.000166  1
     9           0.000152  3
                 0.000166  1
     10          0.000152  1
                 0.000166  1
     ..
2    193         0.000135  1
     195         0.000152  1
     198         0.000166  1
     199         0.000135  1
Name: ig_type, Length: 1196, dtype: int64
```

现在我们已经完成了`.groupby().count()`，可以执行另一个`.groupby()`来计算平均值。然而，我们最初的`.groupby()`方法并没有返回一个常规的扁平数据框。

点击此处查看代码图片

```python
print(type(count_only))
```

```
<class 'pandas.core.series.Series'>
```

相反，结果是一个多级索引的Series。如果我们想执行另一个`.groupby()`操作，必须传入`levels`参数来引用多级索引的级别。这里我们分别传入`[0, 1, 2]`来指代第一、第二和第三级索引。

点击此处查看代码图片

```python
count_mean = count_only.groupby(level=[0, 1,
2]).mean()
print(count_mean.head())
```

```
rep  intervened  tr
0    8           0.000166    1.0
     9           0.000152    3.0
                 0.000166    1.0
     10          0.000152    1.0
                 0.000166    1.0
Name: ig_type, dtype: float64
```

我们可以将所有这些操作组合在单个命令中。

```python
count_mean = (
    intv_df
    .groupby(["rep", "intervened", "tr"])
    ["ig_type"]
    .count()
    .groupby(level=[0, 1, 2])
    .mean()
)
```

图 8.1 展示了我们的结果。

```python
import seaborn as sns
import matplotlib.pyplot as plt

fig = sns.lmplot(
    data=count_mean.reset_index(),
    x="intervened",
    y="ig_type",
    hue="rep",
    col="tr",
    fit_reg=False,
    palette="viridis"
)

plt.show()
```

![](img/40fbfad1997b6b2e34eabc47ea9ee547_375_0.png)

图 8.1 分组计数与均值

![](img/40fbfad1997b6b2e34eabc47ea9ee547_375_1.png)

图 8.2 分组累计计数。该图显示我们的模拟中有一个重复实验未运行。

前面的示例展示了如何传入 `level` 参数来执行额外的 `.groupby()` 计算。它使用了整数位置，但我们也可以传入层级的字符串，使代码更具可读性。

这里，我们不再查看 `.mean()`，而是使用 `.cumsum()` 来计算累计和。

图 8.2 展示了我们的结果。

```python
cumulative_count = (
    intv_df
    .groupby(["rep", "intervened", "tr"])
    ["ig_type"]
    .count()
    .groupby(level=["rep"])
    .cumsum()
    .reset_index()
)

fig = sns.lmplot(
    data=cumulative_count,
    x="intervened",
    y="ig_type",
    hue="rep",
    col="tr",
    fit_reg=False,
    palette="viridis"
)
plt.show()
```

## 结论

`.groupby()` 语句遵循“拆分-应用-合并”的模式。这是一个强大的概念，对数据分析来说并非新事物，但它能帮助你以不同的方式思考你的数据和流程，从而更容易扩展到“大数据”和“分布式”系统。

我强烈建议你查阅 `.groupby()` 方法的文档以及 `.groupby()` 的通用文档，因为使用 `groupby` 语句可以完成更多复杂的操作。本章涵盖的内容应足以满足绝大多数需求和用例。

# 第三部分

## 数据类型

- **第 9 章** 缺失数据
- **第 10 章** 数据类型
- **第 11 章** 字符串与文本数据
- **第 12 章** 日期与时间

在获取了所有需要的数据后，我们就可以开始处理其中的不同部分。处理缺失数据（第 9 章）、更改列中存储的数据类型（第 10 章），以及处理字符串（第 11 章）和日期时间（第 12 章）数据，都是我们在数据清洗和整理过程中需要能够处理的常见数据类型。

# 9
## 缺失数据

你很少会得到一个没有任何缺失值的数据集。缺失数据有多种表示方式。在数据库中，它们是 `NULL` 值；某些编程语言使用 `NA`；而根据数据来源的不同，缺失值可能是一个空字符串 `""`，甚至是像 `88` 或 `99` 这样的数值。Pandas 将缺失值显示为 `NaN`。

## 学习目标

- 识别 pandas 中缺失值的表示方式
- 了解数据处理过程中数据可能缺失的潜在原因
- 使用不同的函数来填充缺失值

### 9.1 什么是 NaN 值？

Pandas 中的 `NaN` 值来自 `numpy`。缺失值在 Pandas 中可能以几种方式使用或显示——`NaN`、`NAN` 或 `nan`——在指定缺失（浮点）数字方面它们是相同的，但在相等性方面它们并不相同。[附录 I](Appendix I) 描述了这些缺失值是如何导入的。

```python
# 仅导入 numpy 的缺失值
from numpy import NaN, NAN, nan
```

缺失值与其他类型的数据不同，因为它们实际上不等于任何东西，甚至不等于自身。数据缺失，因此没有相等的概念。NaN 不等同于 0 或空字符串 `""`。这被称为“三值逻辑”。

```python
print(NaN == True)
```

False

```python
print(NaN == 0)
```

False

```python
print(NaN == "")
```

False

```python
print(NaN == NaN)
```

False

```python
print(NaN == NAN)
```

False

```python
print(NaN == nan)
```

False

```python
print(nan == NAN)
```

False

Pandas 有用于测试缺失值的函数 `isnull()`。

```python
import pandas as pd
print(pd.isnull(NaN))
```

True

```python
print(pd.isnull(nan))
```

True

```python
print(pd.isnull(NAN))
```

True

Pandas 也有用于测试非缺失值的函数 `notnull()`。

```python
print(pd.notnull(NaN))
```

False

```python
print(pd.notnull(42))
```

True

```python
print(pd.notnull('missing'))
```

True

### 9.2 缺失值从何而来？

我们可能在加载包含缺失值的数据集时获得缺失值，也可能在数据整理过程中产生缺失值。

#### 9.2.1 加载数据

我们在第 6 章中使用的调查数据包含一个名为 `visited` 的数据集，其中包含缺失数据。当我们加载数据时，Pandas 自动找到了缺失的数据单元格，并为我们提供了一个在相应单元格中包含 `NaN` 值的数据框。在 `read_csv()` 函数中，有三个参数与读取缺失值相关：`na_values`、`keep_default_na` 和 `na_filter`。

`na_values` 参数允许你指定额外的缺失值或 `NaN` 值。你可以传入一个 Python `str`（即字符串）或一个类列表对象，这些值在读取文件时将被自动编码为缺失值。当然，默认的缺失值（如 `NA`、`NaN` 或 `nan`）已经可用，这就是为什么这个参数并不总是被使用。一些健康数据可能将 `99` 编码为缺失值；要指定使用此值，你可以设置 `na_values=[99]`。

`keep_default_na` 参数是一个 `bool`（即 `True` 或 `False` 布尔值），允许你指定是否需要将任何额外的值视为缺失。此参数默认为 `True`，意味着使用 `na_values` 参数指定的任何额外缺失值将被追加到缺失值列表中。但是，`keep_default_na` 也可以设置为 `keep_default_na=False`，这将**仅**使用 `na_values` 中指定的缺失值。

最后，`na_filter` 是一个 `bool`，它将指定是否将任何值读取为缺失。`na_filter=True` 的默认值意味着缺失值将被编码为 `NaN`。如果我们设置 `na_filter=False`，则不会有任何值被重新编码为缺失。此参数可以被视为关闭为 `na_values` 和 `keep_default_na` 设置的所有参数的一种方式，但更可能在你希望通过加载没有缺失值的数据来提高性能时使用。

```python
# 设置数据位置
visited_file = 'data/survey_visited.csv'

print(pd.read_csv(visited_file))
```

| | ident | site | dated |
|---|---|---|---|
| 0 | 619 | DR-1 | 1927-02-08 |
| 1 | 622 | DR-1 | 1927-02-10 |
| 2 | 734 | DR-3 | 1939-01-07 |
| 3 | 735 | DR-3 | 1930-01-12 |
| 4 | 751 | DR-3 | 1930-02-26 |
| 5 | 752 | DR-3 | NaN |
| 6 | 837 | MSK-4 | 1932-01-14 |
| 7 | 844 | DR-1 | 1932-03-22 |

```python
print(pd.read_csv(visited_file,
keep_default_na=False))
```

| | ident | site | dated |
|---|---|---|---|
| 0 | 619 | DR-1 | 1927-02-08 |
| 1 | 622 | DR-1 | 1927-02-10 |
| 2 | 734 | DR-3 | 1939-01-07 |
| 3 | 735 | DR-3 | 1930-01-12 |
| 4 | 751 | DR-3 | 1930-02-26 |
| 5 | 752 | DR-3 | |
| 6 | 837 | MSK-4 | 1932-01-14 |
| 7 | 844 | DR-1 | 1932-03-22 |

```python
print(
    pd.read_csv(visited_file, na_values=[""],
keep_default_na=False)
)
```

| | ident | site | dated |
|---|---|---|---|
| 0 | 619 | DR-1 | 1927-02-08 |
| 1 | 622 | DR-1 | 1927-02-10 |
| 2 | 734 | DR-3 | 1939-01-07 |
| 3 | 735 | DR-3 | 1930-01-12 |
| 4 | 751 | DR-3 | 1930-02-26 |
| 5 | 752 | DR-3 | NaN |
| 6 | 837 | MSK-4 | 1932-01-14 |
| 7 | 844 | DR-1 | 1932-03-22 |

#### 9.2.2 合并数据

第 6 章向你展示了如何组合数据集。该章中的一些示例在输出中包含了缺失值。如果我们重新创建第 6.4.3 节中的合并表，我们将在合并输出中看到缺失值。

```python
visited = pd.read_csv('data/survey_visited.csv')
survey = pd.read_csv('data/survey_survey.csv')

print(visited)

   ident    site        dated
0    619    DR-1  1927-02-08
1    622    DR-1  1927-02-10
2    734    DR-3  1939-01-07
3    735    DR-3  1930-01-12
4    751    DR-3  1930-02-26
5    752    DR-3          NaN
6    837  MSK-4  1932-01-14
7    844    DR-1  1932-03-22

print(survey)

   taken person quant  reading
0    619   dyer   rad     9.82
```

| | | | | |
|---|---|---|---|---|
| 1 | 619 | dyer | sal | 0.13 |
| 2 | 622 | dyer | rad | 7.80 |
| 3 | 622 | dyer | sal | 0.09 |
| 4 | 734 | pb | rad | 8.41 |
| .. | ... | ... | ... | ... |
| 16 | 752 | roe | sal | 41.60 |
| 17 | 837 | lake | rad | 1.46 |
| 18 | 837 | lake | sal | 0.21 |
| 19 | 837 | roe | sal | 22.50 |
| 20 | 844 | roe | rad | 11.25 |

[21 行 x 4 列]

```
vs = visited.merge(survey, left_on='ident',
right_on='taken')
print(vs)
```

| | ident | site | dated | taken | person | quant | reading |
|---|---|---|---|---|---|---|---|
| 0 | 619 | DR-1 | 1927-02-08 | 619 | dyer | rad | 9.82 |
| 1 | 619 | DR-1 | 1927-02-08 | 619 | dyer | sal | 0.13 |
| 2 | 622 | DR-1 | 1927-02-10 | 622 | dyer | rad | 7.80 |
| 3 | 622 | DR-1 | 1927-02-10 | 622 | dyer | sal | 0.09 |
| 4 | 734 | DR-3 | 1939-01-07 | 734 | pb | rad | 8.41 |
| .. | ... | ... | ... | ... | ... | ... | ... |
| 16 | 752 | DR-3 | NaN | 752 | roe | sal | 41.60 |
| 17 | 837 | MSK-4 | 1932-01-14 | 837 | lake | rad | 1.46 |
| 18 | 837 | MSK-4 | 1932-01-14 | 837 | lake | sal | 0.21 |
| 19 | 837 | MSK-4 | 1932-01-14 | 837 | roe | sal | 22.50 |
| 20 | 844 | DR-1 | 1932-03-22 | 844 | roe | rad | 11.25 |

[21 行 x 7 列]

### 9.2.3 用户输入值

用户也可以创建缺失值——例如，通过创建一个来自计算或手动整理的值向量。为了在第 2.1 节示例的基础上进行扩展，我们将创建自己的带有缺失值的数据。NaN 值对于 Series 和 DataFrame 对象都是有效的。

点击此处查看代码图像

```
# series 中的缺失值
num_legs = pd.Series({'goat': 4, 'amoeba': nan})
print(num_legs)
```

```
goat    4.0
amoeba    NaN
dtype: float64
```

```
# dataframe 中的缺失值
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "missing": [NaN, nan],
    }
)
print(scientists)
```

```
            Name          Occupation          Born         Died  missing
0  Rosaline Franklin          Chemist  1920-07-25  1958-04-16      NaN
1        William Gosset  Statistician  1876-06-13  1937-10-16      NaN
```

你会注意到 missing 列的 dtype 是 float64。这是因为来自 numpy 的 NaN 缺失值是一个浮点值。

```
print(scientists.dtypes)
```

```
Name              object
Occupation        object
Born              object
Died              object
missing           float64
dtype: object
```

你也可以直接将一列缺失值赋值给一个 dataframe。

点击此处查看代码图像

```
# 创建一个新的 dataframe
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
    }
)

# 赋值一列缺失值
scientists["missing"] = nan

print(scientists)
```

```
            Name          Occupation          Born         Died  missing
0  Rosaline Franklin          Chemist  1920-07-25  1958-04-16      NaN
1        William Gosset  Statistician  1876-06-13  1937-10-16      NaN
```

### 9.2.4 重新索引

将缺失值引入数据的另一种方法是重新索引你的 dataframe。当你想向 dataframe 添加新索引，但又想保留其原始值时，这很有用。一个常见的用法是当索引表示某个时间间隔，而你想添加更多日期时。

如果我们只想查看 [第 1.5 节](#section-1.5) 中 Gapminder 数据图的 2000 年到 2010 年的数据，我们可以执行相同的分组操作，对数据进行子集划分，然后重新索引它。

点击此处查看代码图像

```
gapminder = pd.read_csv('data/gapminder.tsv',
sep='\t')

life_exp = gapminder.groupby(['year'])
['lifeExp'].mean()
print(life_exp)
```

```
year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64
```

我们可以通过对数据进行子集划分并使用 `.reindex()` 方法来重新索引。

点击此处查看代码图像

```
# 子集划分
y2000 = life_exp[life_exp.index > 2000]
print(y2000)
```

```
year
2002    65.694923
2007    67.007423
Name: lifeExp, dtype: float64
```

```
# 重新索引
print(y2000.reindex(range(2000, 2010)))
```

```
year
2000         NaN
2001         NaN
2002    65.694923
2003         NaN
2004         NaN
2005         NaN
2006         NaN
2007    67.007423
2008         NaN
2009         NaN
Name: lifeExp, dtype: float64
```

## 9.3 处理缺失数据

现在我们知道了如何创建缺失值，让我们看看在处理数据时它们的行为。

### 9.3.1 查找和计数缺失数据

查看缺失值数量的一种方法是使用 `count()` 进行计数。

点击此处查看代码图像

```
ebola =
pd.read_csv('data/country_timeseries.csv')

# 计算非缺失值的数量
print(ebola.count())
```

```
Date                        122
Day                         122
Cases_Guinea                 93
Cases_Liberia                83
Cases_SierraLeone            87
...
Deaths_Nigeria               38
Deaths_Senegal               22
Deaths_UnitedStates          18
Deaths_Spain                 16
Deaths_Mali                  12
Length: 18, dtype: int64
```

你也可以从总行数中减去非缺失行的数量。

点击此处查看代码图像

```
num_rows = ebola.shape[0]
num_missing = num_rows - ebola.count()
print(num_missing)
```

```
Date                        0
Day                         0
Cases_Guinea                29
Cases_Liberia               39
Cases_SierraLeone           35
...
Deaths_Nigeria              84
Deaths_Senegal             100
Deaths_UnitedStates        104
Deaths_Spain               106
Deaths_Mali                110
Length: 18, dtype: int64
```

如果你想计算数据中缺失值的总数，或者计算特定列的缺失值数量，你可以结合使用 `numpy` 的 `count_nonzero()` 函数和 `.isnull()` 方法。

点击此处查看代码图像

```
import numpy as np

print(np.count_nonzero(ebola.isnull()))
```

```
1214
```

```
print(np.count_nonzero(ebola['Cases_Guinea'].isnull()))
```

```
29
```

获取缺失数据计数的另一种方法是在 series 上使用 `.value_counts()` 方法。这将打印一个值的频率表。如果你使用 `dropna` 参数，你也可以获得缺失值计数。

点击此处查看代码图像

```
# Cases_Guinea 列的值计数
cnts =
ebola.Cases_Guinea.value_counts(dropna=False)
print(cnts)
```

```
NaN       29
86.0        3
495.0       2
112.0       2
390.0       2
..          
1199.0      1
1298.0      1
1350.0      1
1472.0      1
49.0        1
Name: Cases_Guinea, Length: 89, dtype: int64
```

结果是排序过的，因此你可以对计数向量进行子集划分，只查看缺失值。

点击此处查看代码图像

```
# 选择 Series 中索引为 NaN 值的值
print(cnts.loc[pd.isnull(cnts.index)])
```

```
NaN       29
Name: Cases_Guinea, dtype: int64
```

在 Python 中，`True` 值等同于整数值 1，`False` 值等同于整数值 0。我们可以利用这种行为，通过对布尔向量使用 `.sum()` 方法来获取缺失值的数量。

点击此处查看代码图像

```
# 检查值是否缺失，并对结果求和
print(ebola.Cases_Guinea.isnull().sum())
```

```
29
```

### 9.3.2 清理缺失数据

我们有许多不同的方法来处理缺失数据。例如，我们可以用另一个值替换缺失数据，使用现有数据填充缺失数据，或者从数据集中删除数据。

#### 9.3.2.1 重新编码或替换

我们可以使用 `.fillna()` 方法将缺失值重新编码为另一个值。例如，假设我们希望将缺失值重新编码为 0。当我们使用 `.fillna()` 时，我们可以将值重新编码为特定值。

点击此处查看代码图像

```
# 将缺失值填充为 0，并只查看前 5 列
print(ebola.fillna(0).iloc[:, 0:5])
```

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | 0.0 | 10030.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | 0.0 | 9780.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 1/2/2015 | 286 | 0.0 | 8157.0 | 0.0 |
| 4 | 12/31/2014 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... | ... |
| 117 | 3/27/2014 | 5 | 103.0 | 8.0 | 6.0 |

### 9.3.2.2 前向填充

我们可以使用内置方法进行前向或后向填充。当我们前向填充数据时，会使用最后一个已知值（从上到下）来填充下一个缺失值。这样，缺失值就被替换为最后已知且记录的值。

点击此处查看代码图片

```python
print(ebola.fillna(method='ffill').iloc[:, 0:5])
```

```
          Date  Day  Cases_Guinea  Cases_Liberia  Cases_SierraLeone
0    1/5/2015  289        2776.0            NaN            10030.0
1    1/4/2015  288        2775.0            NaN             9780.0
2    1/3/2015  287        2769.0         8166.0             9722.0
3    1/2/2015  286        2769.0         8157.0             9722.0
4  12/31/2014  284        2730.0         8115.0             9633.0
```

```
...
...
...
...
...
117  3/27/2014  5  103.0  8.0  6.0
118  3/26/2014  4  86.0  8.0  6.0
119  3/25/2014  3  86.0  8.0  6.0
120  3/24/2014  2  86.0  8.0  6.0
121  3/22/2014  0  49.0  8.0  6.0

[122 rows x 5 columns]
```

如果一列以缺失值开头，那么该数据将保持缺失状态，因为没有先前的值可以填充。

### 9.3.2.3 后向填充

我们也可以让 Pandas 进行后向填充。当我们后向填充数据时，会使用最新的值（从上到下）来替换缺失数据。这样，缺失值就被替换为最新的值。

点击此处查看代码图片

```python
print(ebola.fillna(method='bfill').iloc[:, 0:5])
```

```
          Date  Day  Cases_Guinea  Cases_Liberia  Cases_SierraLeone
0    1/5/2015  289        2776.0         8166.0            10030.0
1    1/4/2015  288        2775.0         8166.0             9780.0
2    1/3/2015  287        2769.0         8166.0             9780.0
3    1/2/2015  286        2730.0         8157.0             9633.0
4  12/31/2014  284        2730.0         8115.0             9633.0
..          ...  ...           ...            ...               ...
117   3/27/2014    5         103.0            8.0               6.0
118   3/26/2014    4          86.0          NaN               NaN
119   3/25/2014    3          86.0          NaN               NaN
120   3/24/2014    2          86.0          NaN               NaN
121   3/22/2014    0          49.0          NaN               NaN

[122 rows x 5 columns]
```

如果一列以缺失值结尾，那么它将保持缺失状态，因为没有新的值可以填充。

### 9.3.2.4 插值

插值使用现有值来填充缺失值。填充缺失值的方法有很多种，Pandas 中的插值是线性填充缺失值。具体来说，它将缺失值视为应该等间距分布。

点击此处查看代码图片

```python
print(ebola.interpolate().iloc[:, 0:5])
```

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | NaN | 10030.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | NaN | 9780.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 1/2/2015 | 286 | 2749.5 | 8157.0 | 9677.5 |
| 4 | 12/31/2014 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... | ... |
| 117 | 3/27/2014 | 5 | 103.0 | 8.0 | 6.0 |
| 118 | 3/26/2014 | 4 | 86.0 | 8.0 | 6.0 |
| 119 | 3/25/2014 | 3 | 86.0 | 8.0 | 6.0 |
| 120 | 3/24/2014 | 2 | 86.0 | 8.0 | 6.0 |
| 121 | 3/22/2014 | 0 | 49.0 | 8.0 | 6.0 |

[122 rows x 5 columns]

注意它的行为有点像前向填充，但它不是传递最后一个已知值，而是填充值之间的差值。

`.interpolate()` 方法有一个 `method` 参数，可以更改插值方法。¹ 在撰写本文时，可能的值已在 [表 9.1](Table 9.1) 中列出。

1. Series.interpolate() 文档：
https://pandas.pydata.org/docs/reference/api/pandas.Series.interpolate.html

表 9.1 在撰写本文时，可传递给 `.interpolate()` 方法的 `method` 参数的可能值

| 技术 | 描述 |
| :--- | :--- |
| 1 linear | 忽略索引，将值视为等间距。这是 Multi-Indexes 上唯一支持的方法 |
| 2 time | 适用于每日及更高分辨率的数据，以插值给定长度的间隔 |
| 3 index, values | 使用索引的实际数值 |
| 4 pad | 使用现有值填充 NaN |
| 5 nearest, zero, slinear, quadratic, cubic, spline, barycentric, polynomial | 传递给 `scipy.interpolate.interp1d`；这些方法使用索引的数值 |
| 6 krogh, piecewise_polynomial, spline, pchip, akima, cubicspline | 对 SciPy 中同名插值方法的封装 |
| 7 from_derivatives | 指 `scipy.interpolate.BPoly` |

### 9.3.2.5 删除缺失值

处理缺失数据的最后一种方法是删除具有缺失数据的观测值或变量。根据缺失数据的多少，仅保留完整案例数据可能会让你得到一个无用的数据集。也许缺失数据不是随机的，因此删除缺失值会让你得到一个有偏差的数据集，或者仅保留完整数据可能会让你没有足够的数据来运行分析。

我们可以使用 `.dropna()` 方法来删除缺失数据，并指定控制如何删除数据的参数。例如，`how` 参数让你指定当数据 'any'（任意）或 'all'（全部）缺失时是否删除行（或列）。`thresh` 参数让你指定在删除行或列之前需要有多少个非 NaN 值。

```python
print(ebola.shape)
```

```
(122, 18)
```

如果我们只在埃博拉数据集中保留完整案例，我们只剩下一行数据。

点击此处查看代码图片

```python
ebola_dropna = ebola.dropna()
print(ebola_dropna.shape)
```

```
(1, 18)
```

```python
print(ebola_dropna)
```

```
          Date  Day  Cases_Guinea  Cases_Liberia  Cases_SierraLeone  Cases_Nigeria  Cases_Senegal  Cases_UnitedStates  Cases_Spain  Cases_Mali  Deaths_Guinea  Deaths_Liberia  Deaths_SierraLeone  Deaths_Nigeria  Deaths_Senegal  Deaths_UnitedStates  Deaths_Spain  Deaths_Mali
19  11/18/2014  241        2047.0         7082.0             6190.0           20.0            1.0                 4.0          1.0         6.0         1214.0          2963.0              1267.0             8.0             0.0                  1.0           0.0          6.0
```

### 9.3.3 缺失数据的计算

假设我们想查看多个地区的病例数。我们可以将多个地区相加，得到一个包含病例数的新列。

```python
ebola["Cases_multiple"] = (
    ebola["Cases_Guinea"]
    + ebola["Cases_Liberia"]
    + ebola["Cases_SierraLeone"]
)
```

让我们看看计算的前 10 行。

点击此处查看代码图片

```python
ebola_subset = ebola.loc[
    :,
    [
        "Cases_Guinea",
        "Cases_Liberia",
        "Cases_SierraLeone",
        "Cases_multiple",
    ],
]
print(ebola_subset.head(n=10))
```

| | Cases_Guinea | Cases_Liberia | Cases_SierraLeone | Cases_multiple |
|---|---|---|---|---|
| 0 | 2776.0 | NaN | 10030.0 | NaN |
| 1 | 2775.0 | NaN | 9780.0 | NaN |
| 2 | 2769.0 | 8166.0 | 9722.0 | 20657.0 |
| 3 | NaN | 8157.0 | NaN | NaN |
| 4 | 2730.0 | 8115.0 | 9633.0 | 20478.0 |
| 5 | 2706.0 | 8018.0 | 9446.0 | 20170.0 |
| 6 | 2695.0 | NaN | 9409.0 | NaN |
| 7 | 2630.0 | 7977.0 | 9203.0 | 19810.0 |
| 8 | 2597.0 | NaN | 9004.0 | NaN |
| 9 | 2571.0 | 7862.0 | 8939.0 | 19372.0 |

你可以看到，只有当 `Cases_Guinea`、`Cases_Liberia` 和 `Cases_SierraLeone` 都没有缺失值时，才会计算 `Cases_multiple` 的值。涉及缺失值的计算通常会返回缺失值，除非所调用的函数或方法在其计算中有忽略缺失值的方法。

可以忽略缺失值的内置方法示例包括 `.mean()` 和 `.sum()`。这些函数通常会有一个 `skipna` 参数，通过跳过缺失值来计算值。

点击此处查看代码图片

```python
# 跳过缺失值默认为 True
print(ebola.Cases_Guinea.sum(skipna = True))
```

```
84729.0
```

```python
print(ebola.Cases_Guinea.sum(skipna = False))
```

```
nan
```

## 9.4 Pandas 内置 NA 缺失值

Pandas 1.0 引入了一个内置的 NA 值（pd.NA）。在撰写本文时，此功能仍处于“实验性”阶段。² 此功能的主要目标是提供一个适用于不同数据类型的缺失值。

2. Pandas 实验性 NA：
https://pandas.pydata.org/docs/user_guide/missing_data.html#experimental-na-scalar-to-denote-missing-values

让我们使用之前科学家数据集，并查看 .dtypes。

点击此处查看代码图片

```python
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61]
    }
)
```

print(scientists)

```
Name                Occupation    Born
Died  Age
0  Rosaline Franklin  Chemist       1920-07-25
1958-04-16  37
1        William Gosset  Statistician  1876-06-13
1937-10-16  61
```

print(scientists.dtypes)

```
Name            object
Occupation      object
Born            object
Died            object
Age             int64
dtype: object
```

```python
scientists.loc[1, "Name"] = pd.NA
scientists.loc[1, "Age"] = pd.NA
```

print(scientists)

```
Name                Occupation    Born
Died  Age
0  Rosaline Franklin  Chemist       1920-07-25
1958-04-16  37
1              <NA>  Statistician  1876-06-13
1937-10-16  <NA>
```

print(scientists.dtypes)

```
Name                object
Occupation          object
Born                object
Died                object
Age                 object
dtype: object
```

比较本章前面提到的 `pd.NA` 和 `np.NaN` 的 `.dtypes`。

点击此处查看代码图片

```python
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61]
    }
)

scientists.loc[1, "Name"] = np.NaN
scientists.loc[1, "Age"] = np.NaN

print(scientists.dtypes)
```

```
Name                object
Occupation          object
Born                object
Died                object
Age                 float64
dtype: object
```

由于 `pd.NA` 仍处于实验阶段，最好参考其官方文档以了解其行为。

## 结论

没有任何缺失值的数据集是很少见的。了解如何处理缺失值非常重要，因为即使你处理的是完整的数据，缺失值也可能在你自己的数据清洗过程中产生。在本章中，我们探讨了数据分析过程中与数据有效性相关的一些基本方法。通过查看数据并制表缺失值，你可以开始评估数据是否具有足够高的质量以进行决策和推断。

# 10
## 数据类型

数据类型决定了对变量（即列）可以执行哪些操作，不可以执行哪些操作。例如，当数值数据类型相加时，结果将是值的总和；相反，如果字符串（在 Pandas 中它们是 `object` 或 `string` 类型）相加，字符串将被连接在一起。

本章简要概述了你在 Pandas 中可能遇到的各种数据类型，以及从一种数据类型转换为另一种数据类型的方法。

## 学习目标

- 识别数据中的列存储相同的数据类型
- 识别列中存储的数据类型
- 使用函数更改列的数据类型
- 修改分类列

## 10.1 数据类型

在本章中，我们将使用 `seaborn` 库中内置的 `tips` 数据集。

点击此处查看代码图片

```python
import pandas as pd
import seaborn as sns

tips = sns.load_dataset("tips")
```

要获取数据框中每列存储的数据类型列表，我们调用 `dtypes` 属性（[第 1.2 节](#)）。

```python
print(tips.dtypes)
```

```
total_bill    float64
tip           float64
sex           category
smoker        category
day           category
time          category
size          int64
dtype: object
```

[表 1.1](#) 列出了可以存储在 Pandas 列中的各种数据类型。我们的数据集包括 `int64`、`float64` 和 `category` 类型的数据。`int64` 和 `float64` 类型分别表示没有小数点和有小数点的数值。数值数据类型后面的数字表示将为该特定数字存储的信息位数。

`category` 数据类型表示分类变量。它与存储任意 Python 对象（通常是字符串）的通用 `object` 数据类型不同。我们将在本章后面探讨这些差异。由于 `tips` 数据集是一个完全准备和清理过的数据集，存储字符串的变量被保存为类别。

## 10.2 转换类型

列中存储的数据类型将决定你可以对该列中的数据执行哪些类型的函数和计算。因此，显然了解如何在数据类型之间转换很重要。

本节重点介绍如何从一种数据类型转换为另一种数据类型。请记住，你不必在首次获取数据时一次性完成所有数据类型转换。数据分析不是一个线性过程，你可以根据需要随时转换类型。我们在 [第 2.4.2 节](https://pandas.pydata.org/pandas-docs/version/0.23/generated/pandas.Series.astype.html) 中看到了一个例子，当时我们将日期值转换为仅仅是年数。

### 10.2.1 转换为字符串对象

在我们的 `tips` 数据中，`sex`、`smoker`、`day` 和 `time` 变量存储为 `category`。通常，当变量不是数字时，使用字符串 `object` 类型更容易处理。然而，使用 `category` 数据类型有性能优势。

一些数据集可能有一个 `id` 列，其中 `id` 存储为数字，但如果你对其执行计算（例如，如果你尝试求平均值），它没有意义。唯一标识符或 `id` 号通常以这种方式编码，你可能需要根据需要将它们转换为字符串 `object` 类型。

要将值转换为字符串，我们在列（即 `Series`）上使用 `.astype()` 方法。[^1] `.astype()` 方法接受一个参数 `dtype`，它将是列将采用的新数据类型。在这种情况下，我们希望将 `sex` 变量转换为字符串 `object`，即 `str`。

> 1. Series.astype() 方法文档：
https://pandas.pydata.org/pandas-docs/version/0.23/generated/pandas.Series.astype.html

点击此处查看代码图片

```python
# 将分类 sex 列转换为字符串 dtype
tips['sex_str'] = tips['sex'].astype(str)
```

Python 有内置的 `str`、`float`、`int`、`complex` 和 `bool` 类型。但是，你也可以指定 `numpy` 库中的任何 `dtype`。如果我们现在查看 `dtypes`，你会看到 `sex_str` 现在的 `dtype` 是 `object`。

```python
print(tips.dtypes)
```

```
total_bill            float64
tip                   float64
sex                   category
smoker                category
day                   category
time                  category
size                  int64
sex_str               object
dtype: object
```

### 10.2.2 转换为数值

`.astype()` 方法是一个通用函数，可用于将数据框中的任何列转换为另一种 `dtype`。

回想一下，`DataFrame` 中的每一列都是一个 Pandas `Series` 对象。这就是为什么 `.astype()` 文档列在 `pandas.Series.astype` 下。这里的示例展示了如何更改 `DataFrame` 列的类型，但如果你使用的是 `Series` 对象，你可以使用相同的 `.astype()` 方法来转换 `Series`。

我们可以向 `.astype()` 方法提供任何内置或 `numpy` 类型来转换列的 `dtype`。例如，如果我们想先将 `total_bill` 列转换为字符串 `object`，然后再转换回其原始的 `float64`，我们可以分别将 `str` 和 `float` 传递给 `astype`。

点击此处查看代码图片

```python
# 将 total_bill 转换为字符串
tips['total_bill'] = tips['total_bill'].astype(str)
print(tips.dtypes)
```

```
total_bill          object
tip                 float64
sex                 category
smoker              category
day                 category
time                category
size                int64
sex_str             object
dtype: object
```

```python
# 将其转换回浮点数
tips['total_bill'] = tips['total_bill'].astype(float)
print(tips.dtypes)
```

```
total_bill          float64
tip                 float64
sex                 category
smoker              category
day                 category
time                category
size                int64
sex_str             object
dtype: object
```

#### 10.2.2.1 .to_numeric() 方法

在将变量转换为数值（例如，int、float）时，你也可以使用 Pandas 的 `to_numeric()` 函数，它能更好地处理非数值。
由于数据框中的每一列都必须具有相同的 `dtype`，有时数值列会包含字符串作为其部分值。例如，在Pandas中，表示缺失值的`NaN`值可能被替换为字符串`'missing'`或`'null'`。这将使整个列成为字符串`object`类型，而不是数值类型。

让我们对`tips`数据框进行子集化，并在`total_bill`列中放入一个`'missing'`值，以说明`to_numeric()`函数的工作原理。

> **注意**
>
> 我们在这里使用`.copy()`方法，以避免在修改子集数据集时出现`SettingWithCopyWarning`消息（[附录T](https://example.com)）。

[点击此处查看代码图像](https://example.com)

```
# subset the tips data
tips_sub_miss = tips.head(10).copy()

# assign some 'missing' values
tips_sub_miss.loc[[1, 3, 5, 7], 'total_bill'] = 'missing'

print(tips_sub_miss)
```

```
   total_bill   tip     sex smoker day    time size
sex_str
0        16.99  1.01  Female     No  Sun  Dinner    2
Female
1        missing  1.66    Male     No  Sun  Dinner    3
Male
2        21.01  3.50    Male     No  Sun  Dinner    3
Male
3        missing  3.31    Male     No  Sun  Dinner    2
Male
4        24.59  3.61  Female     No  Sun  Dinner    4
Female
5        missing  4.71    Male     No  Sun  Dinner    4
Male
6         8.77  2.00    Male     No  Sun  Dinner    2
Male
7        missing  3.12    Male     No  Sun  Dinner    4
Male
8        15.04  1.96    Male     No  Sun  Dinner    2
Male
9        14.78  3.23    Male     No  Sun  Dinner    2
Male
```

查看`dtypes`，你会看到`total_bill`列现在是一个字符串对象。

```
print(tips_sub_miss.dtypes)
```

```
total_bill object
tip float64
sex category
smoker category
day category
time category
size int64
sex_str object
dtype: object
```

如果我们现在尝试使用`.astype()`方法将该列转换回`float`，将会得到一个错误：Pandas不知道如何将'missing'转换为`float`。

[点击此处查看代码图像](https://example.com)

```
# this will cause an error
tips_sub_miss['total_bill'].astype(float)
```

```
ValueError: could not convert string to float: 'missing'
```

如果我们使用pandas库中的`to_numeric()`函数，会得到类似的错误。

[点击此处查看代码图像](https://example.com)

```
# this will cause an error
pd.to_numeric(tips_sub_miss['total_bill'])
```

```
ValueError: Unable to parse string "missing" at position 1
```

`to_numeric()`函数有一个名为`errors`的参数，它控制当函数遇到无法转换为数值的值时会发生什么。默认情况下，该值设置为'raise'；也就是说，如果遇到无法转换为数值的值，它将'引发'一个错误。

根据文档：²

2. `to_numeric()`函数文档：
https://pandas.pydata.org/docs/reference/api/pandas.to_numeric.html

- ‘raise’，则无效解析将引发异常
- ‘coerce’，则无效解析将被设置为NaN
- ‘ignore’，则无效解析将返回输入

不按文档顺序，如果我们向`errors`传递'ignore'值，我们的列将不会发生任何变化。但我们也不会收到错误消息，这可能并不总是我们想要的行为。

[点击此处查看代码图像](https://example.com)

```
tips_sub_miss["total_bill"] = pd.to_numeric(
    tips_sub_miss["total_bill"], errors="ignore"
)

print(tips_sub_miss)
```

```
   total_bill   tip     sex smoker day    time size
sex_str
0        16.99  1.01  Female     No  Sun  Dinner    2
Female
1       missing  1.66    Male     No  Sun  Dinner    3
Male
2        21.01  3.50    Male     No  Sun  Dinner    3
Male
3       missing  3.31    Male     No  Sun  Dinner    2
Male
4        24.59  3.61  Female     No  Sun  Dinner    4
Female
5       missing  4.71    Male     No  Sun  Dinner    4
Male
6         8.77  2.00    Male     No  Sun  Dinner    2
Male
7       missing  3.12    Male     No  Sun  Dinner    4
Male
8        15.04  1.96    Male     No  Sun  Dinner    2
Male
9        14.78  3.23    Male     No  Sun  Dinner    2
Male
```

```
print(tips_sub_miss.dtypes)
```

```
total_bill      object
tip             float64
sex             category
smoker          category
day             category
time            category
size            int64
sex_str         object
dtype: object
```

相反，如果我们传入'coerce'值，对于'missing'字符串，我们将得到NaN值。

[点击此处查看代码图像](https://example.com)

```
tips_sub_miss["total_bill"] = pd.to_numeric(
    tips_sub_miss["total_bill"], errors="coerce"
)

print(tips_sub_miss)
```

| | total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|---|
| sex_str | | | | | | | |
| 0 | 16.99 | 1.01 | Female | No | Sun | Dinner | 2 |
| Female | | | | | | | |
| 1 | NaN | 1.66 | Male | No | Sun | Dinner | 3 |
| Male | | | | | | | |
| 2 | 21.01 | 3.50 | Male | No | Sun | Dinner | 3 |
| Male | | | | | | | |
| 3 | NaN | 3.31 | Male | No | Sun | Dinner | 2 |
| Male | | | | | | | |
| 4 | 24.59 | 3.61 | Female | No | Sun | Dinner | 4 |
| Female | | | | | | | |
| 5 | NaN | 4.71 | Male | No | Sun | Dinner | 4 |
| Male | | | | | | | |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 |
| Male | | | | | | | |
| 7 | NaN | 3.12 | Male | No | Sun | Dinner | 4 |
| Male | | | | | | | |
| 8 | 15.04 | 1.96 | Male | No | Sun | Dinner | 2 |
| Male | | | | | | | |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2 |
| Male | | | | | | | |

```
print(tips_sub_miss.dtypes)
```

```
total_bill    float64
tip           float64
sex           category
smoker        category
day           category
time          category
size          int64
sex_str       object
dtype: object
```

当你知道一列必须包含数值，但出于某种原因数据中包含非数值时，这是一个有用的技巧。

## 10.3 分类数据

并非所有数据值都是数值型的。Pandas有一个`category`数据类型，可以编码分类值。³ 以下是分类数据的一些用例：

3. 分类数据：https://pandas.pydata.org/docs/user_guide/categorical.html

- 以这种方式存储数据可以节省内存并提高速度，特别是当数据集包含许多重复的字符串值时
- 当一列值具有顺序时（例如，李克特量表），分类数据可能更合适
- 一些Python库知道如何处理分类数据（例如，在拟合统计模型时）

### 10.3.1 转换为分类类型

要将一列转换为分类类型，我们将`category`传递给`.astype()`方法。

[点击此处查看代码图像](https://example.com)

```
# convert the sex column into a string object first
tips['sex'] = tips['sex'].astype('str')
print(tips.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 244 entries, 0 to 243
Data columns (total 8 columns):

 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   total_bill    244 non-null    float64
 1   tip           244 non-null    float64
 2   sex           244 non-null    object 
 3   smoker        244 non-null    category
 4   day           244 non-null    category
 5   time          244 non-null    category
 6   size          244 non-null    int64  
 7   sex_str       244 non-null    object 
dtypes: category(3), float64(2), int64(1), object(2)
memory usage: 10.8+ KB
None
```

[点击此处查看代码图像](https://example.com)

```
# convert the sex column back into categorical data
tips['sex'] = tips['sex'].astype('category')
print(tips.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 244 entries, 0 to 243
Data columns (total 8 columns):

 #   Column          Non-Null Count  Dtype
---  ------          --------------  -----
 0   total_bill      244 non-null    float64
 1   tip             244 non-null    float64
 2   sex             244 non-null    category
 3   smoker          244 non-null    category
 4   day             244 non-null    category
 5   time            244 non-null    category
 6   size            244 non-null    int64
 7   sex_str         244 non-null    object
dtypes: category(4), float64(2), int64(1), object(1)
memory usage: 9.3+ KB
None
```

你还可以从字符串和分类存储中看到内存使用量的差异。

### 10.3.2 操作分类数据

API参考文档列出了可以对分类`Series`执行的操作列表。⁴ `.cat.`访问器是一个属性，允许你访问`Series`中的分类信息。该列表已在表10.1中重现。

> 4. `.cat.`访问器：
> https://pandas.pydata.org/docs/reference/series.html#categorical-accessor

## 表10.1 分类访问器属性和方法

| 属性或方法 | 描述 |
| :--- | :--- |
| `Series.cat.categories` | 分类 |
| `Series.cat.ordered` | 分类是否有序 |
| `Series.cat.codes` | 返回分类的整数编码 |
| `Series.cat.rename_categories()` | 重命名分类 |
| `Series.cat.reorder_categories()` | 重新排序分类 |
| `Series.cat.add_categories()` | 添加新分类 |
| `Series.cat.remove_categories()` | 移除分类 |
| `Series.cat.remove_unused_categories()` | 移除未使用的分类 |
| `Series.cat.set_categories()` | 设置新分类 |
| `Series.cat.as_ordered()` | 使分类有序 |
| `Series.cat.as_unordered()` | 使分类无序 |

## 结论

本章介绍了如何从一种数据类型转换为另一种数据类型。`dtypes`决定了对列可以执行哪些操作以及不能执行哪些操作。虽然本章篇幅相对较短，但在处理数据和使用其他Pandas方法时，类型转换是一项重要技能。

# 11 字符串和文本数据

## 引言

世界上大多数数据都可以存储为文本和字符串。即使是最终可能是数值的数据，最初也可能以文本形式出现。能够处理文本数据非常重要。本章不会专门针对Pandas。也就是说，我们将主要探讨如何在不使用Pandas的情况下，在Python中操作字符串。接下来的章节将涵盖更多Pandas材料。然后我们将回到字符串，看看这一切如何与Pandas联系起来。顺便提一下，本章中的一些字符串示例来自*《蒙提·派森与圣杯》*。

## 学习目标

- 回顾如何子集化容器和序列
- 认识到字符串是一种容器对象
- 根据用例修改字符串
- 创建正则表达式模式以匹配字符串
- 将姿势文本与代码输出组合成单个句子

## 11.1 字符串

在Python中，`string`只是一系列字符。它们由一对匹配的单引号或双引号创建。下面是两个字符串，`grail`和`a scratch`。这些字符串分别被赋值给变量`word`和`sent`。

```python
word = 'grail'
sent = 'a scratch'
```

到目前为止，在本书中，我们已经看到列中的字符串表示为对象dtype。

### 11.1.1 子集化和切片字符串

字符串可以被视为字符的容器。你可以像任何其他Python容器（例如`list`或`Series`）一样对字符串进行子集化。
表11.1和表11.2显示了字符串及其关联的索引。这些信息将帮助你理解我们使用索引切片值的示例。

**表11.1 字符串"grail"的索引位置**

| 索引 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 字符串 | g | r | a | i | l |
| 负索引 | -5 | -4 | -3 | -2 | -1 |

**表11.2 字符串"a scratch"的索引位置**

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| 字符串 | a | | s | c | r | a | t | c | h |
| 负索引 | -9 | -8 | -7 | -6 | -5 | -4 | -3 | -2 | -1 |

#### 11.1.1.1 单个字母

要获取字符串的第一个字母，我们可以使用方括号表示法`[ ]`。这种表示法与我们在第1.3节中查看各种数据切片时使用的方法相同。

```python
print(word[0])
```

g

```python
print(sent[3])
```

c

#### 11.1.1.2 切片多个字母

或者，我们可以使用切片表示法（附录L）来获取字符串的范围。

点击此处查看代码图像

```python
# 获取前3个字符
# 注意索引3实际上是第4个字符
print(word[0:3])
```

gra

回想一下，在Python中使用切片表示法时，它是左侧包含，右侧排除。换句话说，它将包含首先指定的索引值，但不包含第二个指定的索引值。
例如，表示法`[0:3]`将包含从0到3的字符，但不包含索引3。另一种说法是`[0:3]`将包含从0到2的索引，包括0和2。

#### 11.1.1.3 负数

回想一下，在Python中，传入负索引实际上是从容器的**末尾**开始计数。

点击此处查看代码图像

```python
# 从"a scratch"获取最后一个字母
print(sent[-1])
```

h

负索引也指索引位置，因此你也可以使用它来切片值。

```python
# 从"a scratch"获取'a'
print(sent[ -9: -8])
```

a

你可以将非负数与负数结合使用。

```python
# 获取'a'
print(sent[0: -8])
```

a

注意，当使用负索引作为第二个值时，你实际上无法获取最后一个字母。

```python
# scratch
print(sent[2: -1])
```

scratc

```python
# scratch
print(sent[ -7: -1])
```

scratc

### 11.1.2 获取字符串中的最后一个字符

仅获取字符串（或任何容器）中的最后一个元素可以通过负索引`-1`完成。但是，当我们想使用切片表示法并包含最后一个字符时，就会出现问题。例如，如果我们尝试使用切片表示法从`sent`变量中获取单词"scratch"，返回的结果将少一个字母。
由于Python是右侧排除的，我们需要指定一个比最后一个索引大1的索引位置。为此，我们可以获取字符串的`len`（长度），然后将该值传递给切片表示法。

点击此处查看代码图像

```python
# 注意最后一个索引比len返回的数字小一个位置
s_len = len(sent)
print(s_len)
```

9

```python
print(sent[2:s_len])
```

scratch

#### 11.1.2.1 从开头切片或切片到末尾

一个非常常见的任务是从字符串（或容器）的开头切片到某个点。第一个元素始终是0，因此我们总是可以写`word[0:3]`来获取前三个元素，或者`word[-3:len(word)]`来获取最后三个元素。
这个任务的另一个快捷方式是省略`:`左侧或右侧的数据。如果`:`的左侧为空，则切片将从开头开始，到右侧的索引结束（不包括该索引）。如果`:`的右侧为空，则切片将从左侧的索引开始，到字符串的末尾结束。例如，这些切片是等效的：

```python
print(word[0:3])
```

gra

```python
# 左侧留空
print(word[ :3])
```

gra

```python
print(sent[2:len(sent)])
```

scratch

```python
# 右侧留空
print(sent[2: ])
```

scratch

指定整个字符串的另一种方法是将两个值都留空。

```python
print(sent[:])
```

a scratch

#### 11.1.2.2 切片增量（步长）

切片的最终表示法允许你按增量切片。为此，你使用第二个冒号`:`来提供第三个数字。第三个数字允许你指定提取值的增量。

例如，你可以通过传入2来每隔一个字符获取字符串。

点击此处查看代码图像

```python
# 步长为2，获取每隔一个字符
print(sent[::2])
```

asrth

可以传入任何整数，因此如果你想每隔第三个字符（或容器中的值），可以传入3。

```python
# 获取每隔第三个字符
print(sent[::3])
```

act

## 11.2 字符串方法

在Python中处理数据时也使用许多方法。所有字符串方法的列表可以在"字符串方法"文档页面上找到。¹ 表11.3和表11.4总结了Python中常用的一些字符串方法。

1. 字符串方法：https://docs.python.org/3/library/stdtypes.html#string-methods

### 表11.3 Python字符串方法

| 方法 | 描述 |
|---|---|
| .capitalize() | 将第一个字符大写 |
| .count() | 计算字符串出现的次数 |
| .startswith() | 如果字符串以指定值开头则为True |
| .endswith() | 如果字符串以指定值结尾则为True |

## 方法描述

| 方法 | 描述 |
| :--- | :--- |
| `.find()` | 字符串匹配的最小索引，若无匹配则返回 -1 |
| `.index()` | 与 `find` 相同，但若无匹配则返回 `ValueError` |
| `.isalpha()` | 若所有字符均为字母则返回 `True` |
| `.isdecimal()` | 若所有字符均为十进制数字则返回 `True`（另请参阅 `.isdigit()`、`.isnumeric()` 和 `.isalnum()` 的文档） |
| `.isalnum()` | 若所有字符均为字母或数字则返回 `True` |
| `.lower()` | 返回字符串的副本，所有字母均为小写 |
| `.upper()` | 返回字符串的副本，所有字母均为大写 |
| `.replace()` | 返回字符串的副本，其中旧值被新值替换 |
| `.strip()` | 移除字符串开头和结尾的空白字符；另请参阅 `lstrip` 和 `rstrip` |
| `.split()` | 返回按分隔符分割的值列表 |
| `.partition()` | 类似于 `split(maxsplit=1)`，但也会返回分隔符 |
| `.center()` | 将字符串居中到给定宽度 |
| `.zfill()` | 返回字符串的副本，左侧用 '0' 填充 |

## 表 11.4 使用 Python 字符串方法的示例

| 代码 | 结果 |
| :--- | :--- |
| "black Knight".capitalize() | 'Black knight' |
| "It's just a flesh wound!".count('u') | 2 |
| "Halt! Who goes there?".startswith('Halt') | True |
| "coconut".endswith('nut') | True |
| "It's just a flesh wound!".find('u') | 7 |
| "It's just a flesh wound!".index('scratch') | ValueError |
| "old woman".isalpha() | False（存在空格） |
| "37".isdecimal() | True |
| "I'm 37".isalnum() | False（包含撇号和空格） |
| "Black Knight".lower() | 'black knight' |
| "Black Knight".upper() | 'BLACK KNIGHT' |
| "flesh wound!".replace('flesh wound', 'scratch') | 'scratch!' |
| " I'm not dead. ".strip() | "I'm not dead." |
| "NI! NI! NI! NI!".split(sep=' ') | ['NI!', 'NI!', 'NI!', 'NI!'] |
| "3,4".partition(',') | ('3', ',', '4') |
| "nine".center(width=10) | '    nine    ' |
| "9".zfill(with=5) | '00009' |

## 11.3 更多字符串方法

还有一些其他有用的字符串方法，但难以用表格呈现。

### 11.3.1 连接

`.join()` 方法接受一个容器（例如列表）并返回一个新字符串，该字符串组合了列表中的每个元素。例如，假设我们想以度、分、秒（DMS）表示法组合坐标。

```
d1 = '40°'
m1 = "46'"
s1 = '52.837"'
u1 = 'N'

d2 = '73°'
m2 = "58'"
s2 = '26.302"'
u2 = 'W'
```

我们可以使用空格字符串 `' '` 上的 `.join()` 方法，用空格连接所有值。

点击此处查看代码图像

```
coords = ' '.join([d1, m1, s1, u1, d2, m2, s2,
    u2])
print(coords)
```

40° 46' 52.837" N 73° 58' 26.302" W

如果你有一个字符串列表，并想使用自定义分隔符（例如，用 `\t` 表示制表符，用 `,` 表示逗号）来分隔它们，此方法也很有用。如果我们愿意，现在可以使用空格 `" "` 进行 `.split()`，并从 `coords` 中获取各个部分。

点击此处查看代码图像

```
coords.split(" ")
['40°', '46''', '52.837''', 'N', '73°', '58''', '26.302''', 'W']
```

### 11.3.2 按行分割

`.splitlines()` 方法类似于 `.split()` 方法。它通常用于多行字符串，并返回一个列表，其中列表的每个元素都是多行字符串中的一行。

> **注意**
你可以通过在字符串的开头和结尾使用三引号 `'''` 或 `"""` 来在 Python 中创建多行字符串。

点击此处查看代码图像

```
multi_str = """Guard: What? Ridden on a horse?
King Arthur: Yes!
Guard: You're using coconuts!
King Arthur: What?
Guard: You've got ... coconut[s] and you're
bangin' 'em together.
"""

print(multi_str)
```

```
Guard: What? Ridden on a horse?
King Arthur: Yes!
Guard: You're using coconuts!
King Arthur: What?
Guard: You've got ... coconut[s] and you're bangin' 'em together.
```

我们可以使用 `.splitlines()` 将每一行作为列表中的一个单独元素获取。

点击此处查看代码图像

```
multi_str_split = multi_str.splitlines()
print(multi_str_split)
```

```
[
    "Guard: What? Ridden on a horse?",
    "King Arthur: Yes!",
    "Guard: You're using coconuts!",
    "King Arthur: What?",
    "Guard: You've got ... coconut[s] and you're bangin' 'em together."
]
```

最后，假设我们只想要“守卫”的文本。这是一个两人对话，所以“守卫”每隔一行发言。

点击此处查看代码图像

```
guard = multi_str_split[::2]
print(guard)
```

```
[
    "Guard: What? Ridden on a horse?",
    "Guard: You're using coconuts!",
    "Guard: You've got ... coconut[s] and you're bangin' 'em together."
]
```

有几种方法可以只获取“守卫”的行。一种方法是在字符串上使用 `.replace()` 方法，并将 `Guard:` 字符串替换为空字符串 `' '`。然后我们可以使用 `.splitlines()` 方法。

点击此处查看代码图像

```
guard = multi_str.replace("Guard:","").splitlines()[::2]

print(guard)
```

```
[
    "What? Ridden on a horse?",
    "You're using coconuts!",
    "You've got ... coconut[s] and you're bangin' 'em together."
]
```

## 11.4 字符串格式化（F-字符串）

格式化字符串允许你为字符串指定一个通用模板，并将变量插入到模式中。它还可以处理各种方式来可视化地表示字符串——例如，显示 `float` 中的两个小数值，或者将数字显示为百分比而不是小数值。

字符串格式化甚至在你想要将某些内容打印到控制台时也能提供帮助。你可以打印一个提供有关打印值提示的字符串，而不是仅仅打印变量。

本章将只讨论“格式化字面量字符串”，也称为 f-字符串，它在 Python 3.6 中引入。旧的 C 风格格式化和 `.format()` 方法已分别移至附录 W.1 和附录 W.2。

要创建一个 f-字符串，我们将字符串写为 f""：

```
s = f"hello"
print(s)
```

hello

这告诉字符串它是一个 f-字符串。现在允许我们在字符串中使用 `{ }` 来放入 Python 变量或计算。

点击此处查看代码图像

```
num = 7
s = f"I only know {num} digits of pi."
print(s)
```

I only know 7 digits of pi.

这允许我们使用 Python 变量创建可读的字符串。你可以在 f-字符串中放入不同类型的对象。

点击此处查看代码图像

```
const = "e"
value = 2.718
s = f"Some digits of {const}: {value}"
print(s)
```

Some digits of e: 2.718

```
lat = "40.7815° N"
lon = "73.9733° W"
s = f"Hayden Planetarium Coordinates: {lat}, {lon}"
print(s)
```

Hayden Planetarium Coordinates: 40.7815° N, 73.9733° W

变量可以在 f-字符串中重复使用。

点击此处查看代码图像

```
word = "scratch"

s = f"""Black Knight: 'Tis but a {word}.
King Arthur: A {word}? Your arm's off!
"""
print(s)
```

Black Knight: 'Tis but a scratch.
King Arthur: A scratch? Your arm's off!

### 11.4.1 格式化数字

数字也可以被格式化。

点击此处查看代码图像

```
p = 3.14159265359
print(f"Some digits of pi: {p}")
```

Some digits of pi: 3.14159265359

你可以通过使用可选的冒号字符 `:` 来指定如何格式化占位符，并使用格式规范迷你语言² 来更改其在字符串中的输出方式。这是一个格式化数字并使用千位分隔符的示例。

2. 字符串格式化迷你语言：
https://docs.python.org/3.4/library/string.html#format-string-syntax

点击此处查看代码图像

```
digits = 67890
s = f"In 2005, Lu Chao of China recited
{67890:,} digits of pi."
print(s)
```

In 2005, Lu Chao of China recited 67,890 digits of pi.

格式化迷你语言还支持显示多少位小数值。

点击此处查看代码图像

```
prop = 7 / 67890
s = f"I remember {prop:.4} or {prop:.4%} of what
Lu Chao recited."
print(s)
```

I remember 0.0001031 or 0.0103% of what Lu Chao recited.

我们还可以使用格式化迷你语言用 0 左填充数字。

点击此处查看代码图像

```
id = 42
print(f"My ID number is {id:05d}")
```

My ID number is 00042

在 `:05d` 中，冒号告诉我们我们将提供一个格式化模式，`0` 是我们将用于填充的字符，`5d` 告诉我们要用 5 位数字填充。

有时我们可以使用格式化迷你语言，但也可以使用许多内置的字符串方法。

点击此处查看代码图片

```
id_zfill = "42".zfill(5)
print(f"My ID number is {id_zfill}")
```

My ID number is 00042

或者我们可以直接在 f-string 中放入一个 Python 表达式。

点击此处查看代码图片

```
print(f"My ID number is {'42'.zfill(5)}")
```

My ID number is 00042

通常最好在创建 f-string *之前*完成所有函数调用，这样你传入 f-string 的就只是一个变量。这仅仅是为了让代码更易于阅读。

## 11.5 正则表达式（RegEx）

当基础的 Python 字符串搜索模式的方法不够用时，你可以使用正则表达式（regex）来解决这个问题。功能极其强大的正则表达式提供了一种（非平凡的）在字符串中查找和匹配模式的方法。缺点是，在你编写完一个复杂的正则表达式后，仅通过查看它很难弄清楚这个模式的作用。也就是说，其语法难以阅读。

对于许多数据任务，例如匹配电话号码或地址字段验证，几乎更容易去谷歌搜索你试图匹配的模式类型，然后将别人已经写好的内容粘贴到你自己的代码中（别忘了记录你获取该模式的来源）。

在继续之前，你可能想访问 regex101.³ 这是一个很好的正则表达式参考和测试字符串模式的地方。它甚至有一个 Python 模式，所以你可以直接从该网站复制/粘贴模式到你自己的 Python 代码中。

Python 中的正则表达式使用 `re` 模块。⁴ 该模块还有一个很棒的 How To⁵，可以作为额外的资源。

3. Regex101 网站：https://regex101.com/

4. `re` 模块文档：
https://docs.python.org/3/library/re.html

5. 正则表达式 HOWTO：
https://docs.python.org/3/howto/regex.html#regex-howto

表 11.5 和表 11.6 显示了本节将使用的一些 RegEx 语法和特殊字符。

### 表 11.5 基本 RegEx 语法

| 语法 | 描述 |
| :--- | :--- |
| . | 匹配任意单个字符 |
| ^ | 从字符串开头匹配 |
| $ | 从字符串末尾匹配 |
| * | 匹配前一个字符零次或多次重复 |
| + | 匹配前一个字符一次或多次重复 |
| ? | 匹配前一个字符零次或一次重复 |
| {m} | 匹配前一个字符 m 次重复 |
| {m,n} | 匹配前一个字符 m 到 n 次重复 |
| \ | 转义字符 |
| [ ] | 一个字符集（例如，[a-z] 将匹配从 a 到 z 的所有字母） |
| \| | 或；A \| B 将匹配 A 或 B |
| ( ) | 精确匹配括号内指定的模式 |

### 表 11.6 RegEx 特殊字符

| 序列 | 描述 |
|---|---|
| \d | 一个数字 |
| \D | 任何非数字字符（与 \d 相反） |
| \s | 任何空白字符 |
| \S | 任何非空白字符（与 \s 相反） |
| \w | 单词字符 |
| \W | 任何非单词字符（与 \w 相反） |

要使用正则表达式，我们编写一个包含 RegEx 模式的字符串，并提供一个字符串供该模式匹配。`re` 模块中的各种函数可用于处理特定需求。一些常见任务在表 11.7 中提供。

### 表 11.7 re 中的常见 RegEx 函数

| 函数 | 描述 |
|---|---|
| search() | 查找字符串的第一次出现 |
| match() | 从字符串开头匹配 |
| fullmatch() | 匹配整个字符串 |
| split() | 按模式分割字符串 |
| findall() | 查找字符串的所有非重叠匹配 |
| finditer() | 类似于 findall，但返回一个 Python 迭代器 |
| sub() | 用提供的字符串替换匹配的模式 |

### 11.5.1 匹配模式

我们将使用 `re` 模块来编写我们想要在字符串中匹配的正则表达式模式。让我们编写一个匹配 10 位数字（美国电话号码的数字）的模式。

```
import re

tele_num = '1234567890'
```

有多种方法可以匹配 10 个连续的数字。我们可以使用 `match()` 函数来查看模式是否与字符串匹配。许多 `re` 函数的输出是一个 `match` 对象。

点击此处查看代码图片

```
m = re.match(pattern='\d\d\d\d\d\d\d\d\d\d',
string=tele_num)
print(type(m))
```

```
<class 're.Match'>
```

```
print(m)
```

```
<re.Match object; span=(0, 10),
match='1234567890'>
```

如果我们查看打印的 match 对象，会发现如果匹配成功，`span` 标识了匹配发生的字符串索引，而 `match` 标识了实际匹配到的字符串。

很多时候，当我们匹配模式到字符串时，我们只想要一个 `True` 或 `False` 值来表示是否匹配。如果你只需要返回 `True/False` 值，你可以运行内置的 `bool()` 函数来获取匹配对象的布尔值。

```
print(bool(m))
```

True

其他时候，正则表达式匹配将是 if 语句（附录 X）的一部分，因此这种 bool() 转换是不必要的。

```
# 应该打印 match
if m:
    print('match')
else:
    print('no match')
```

match

如果我们想提取匹配对象的一些值，例如索引位置或实际匹配的字符串，我们可以使用匹配对象上的一些方法。

点击此处查看代码图片

```
# 获取字符串匹配的第一个索引
print(m.start())
```

0

```
# 获取字符串匹配的最后一个索引
print(m.end())
```

10

```
# 获取字符串匹配的第一个和最后一个索引
print(m.span())
```

(0, 10)

```
# 匹配模式的字符串
print(m.group())
```

1234567890

电话号码可能比一系列 10 个连续数字更复杂一些。这是另一种常见的表示形式。

点击此处查看代码图片

```
tele_num_spaces = '123 456 7890'
```

假设我们在这个例子中使用之前的模式。

点击此处查看代码图片

```
# 我们可以简化之前的模式
m = re.match(pattern='\d{10}',
string=tele_num_spaces)
print(m)
```

None

你可以看出模式没有匹配，因为匹配对象返回了 None。如果我们再次运行 if 语句，它将打印 'no match'。

```
if m:
    print('match')
else:
    print('no match')
```

no match

让我们这次修改我们的模式，假设新字符串有三位数字、一个空格、另外三位数字和另一个空格，后跟四位数字。如果我们想让它对原始示例通用，空格可以匹配零次或一次。新的 RegEx 模式将如下所示：

点击此处查看代码图片

```
# 你可能会看到 RegEx 模式作为一个单独的变量
# 因为它可能很长，并且
# 使得实际的匹配函数调用难以阅读
p = '\d{3}\s?\d{3}\s?\d{4}'
m = re.match(pattern=p, string=tele_num_spaces)
print(m)
```

```
<re.Match object; span=(0, 12), match='123 456 7890'>
```

区号也可以用括号括起来，七个主要数字之间用破折号分隔。

点击此处查看代码图片

```
tele_num_space_paren_dash = '(123) 456-7890'
p = '\(?\d{3}\)?\s?\d{3}\s?-?\d{4}'
m = re.match(pattern=p,
string=tele_num_space_paren_dash)
print(m)
```

```
<re.Match object; span=(0, 14), match='(123) 456-7890'>
```

最后，号码前面可能有一个国家代码。

点击此处查看代码图片

```
cnty_tele_num_space_paren_dash = '+1 (123) 456-7890'
p = '\+?1\s?\(?\d{3}\)?\s?\d{3}\s?-?\d{4}'
m = re.match(pattern=p,
string=cnty_tele_num_space_paren_dash)
print(m)
```

```
<re.Match object; span=(0, 17), match='+1 (123) 456-7890'>
```

正如这些例子所表明的，尽管功能强大，但正则表达式很容易变得难以处理。即使是像电话号码这样简单的东西，也可能导致一系列令人生畏的符号和数字。即便如此，有时正则表达式是完成某项任务的唯一方法。

### 11.5.2 记住你的 RegEx 模式

最后一个电话号码的正则表达式有许多复杂的组成部分。很可能在你写完之后就忘记了大部分模式的含义，更不用说在最终回顾代码时试图弄清楚它的意思了。

让我们看看如何通过利用 Python 语言的一个特性，以一种更易于维护的方式重写最后一个例子。

在 Python 2 中，相邻的字符串会被连接并合并成一个字符串。

点击此处查看代码图片

```
"multiple" "strings" "next" "to" "each" "other"
```

```
'multiplestringsnexttoeachother'
```

请注意，后续字符串之间没有添加额外的分隔符、空格或字符，它们只是被连接在一起。

## 11.5.3 查找模式

我们可以使用 `findall()` 函数在模式中查找所有匹配项。让我们编写一个匹配数字的模式，并用它来从字符串中找出所有数字。

点击此处查看代码图片

```python
# python will concatenate 2 strings next to each other
s = (
    "14 Ncuti Gatwa, "
    "13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, "
    "11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston"
)

print(s)
```

```
14 Ncuti Gatwa, 13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, 11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston
```

点击此处查看代码图片

```python
# pattern to match 1 or more digits
p = "\d+"

m = re.findall(pattern=p, string=s)
print(m)
```

```
['14', '13', '12', '11', '10', '9']
```

## 11.5.4 替换模式

在我们的 `str.replace()` 示例（[第 11.3.2 节](#)）中，我们想要获取 `Guard` 的所有行，因此我们最终对脚本进行了直接字符串替换。然而，使用正则表达式，我们可以将模式泛化，这样我们既可以获取 `Guard` 的行，也可以获取 `King Arthur` 的行。

[点击此处查看代码图片](#)

```python
multi_str = """Guard: What? Ridden on a horse?
King Arthur: Yes!
Guard: You're using coconuts!
King Arthur: What?
Guard: You've got ... coconut[s] and you're
bangin' 'em together.
"""

p = '\w+\s?\w+:\s?'

s = re.sub(pattern=p, string=multi_str, repl='')
print(s)
```

```
What? Ridden on a horse?
Yes!
You're using coconuts!
What?
You've got ... coconut[s] and you're bangin' 'em
together.
```

现在我们可以通过使用带增量的字符串切片来获取任一方的台词。

[点击此处查看代码图片](#)

```python
guard = s.splitlines()[ ::2]
kinga = s.splitlines()[1::2] # skip the first element

print(guard)
```

```
[
    "What? Ridden on a horse?",
    "You're using coconuts!",
    "You've got ... coconut[s] and you're bangin' 'em together."
]
```

```python
print(kinga)
```

```
[
    "Yes!",
    "What?"
]
```

不要害怕将正则表达式与更简单的模式匹配和字符串方法混合使用。

## 11.5.5 编译模式

当我们处理数据时，通常许多操作会逐列或逐行进行。Python 的 `re` 模块允许你 `compile()` 一个模式，以便它可以被重用。这可以带来性能上的好处，特别是当你的数据集很大时。在这里，我们将看到如何编译一个模式，并像本节前面的示例一样使用它。

语法几乎相同。我们编写正则表达式模式，但这次，我们不是直接将其保存到变量，而是将字符串传递给 `compile()` 函数并保存该结果。然后我们可以在编译后的模式上使用其他 `re` 函数。此外，由于模式已经编译，你不再需要在方法中指定 pattern 参数。

这是 `match()` 示例：

点击此处查看代码图片

```python
# pattern to match 10 digits
p = re.compile('\d{10}')
s = '1234567890'

# note: calling match on the compiled pattern
# not using the re.match function
m = p.match(s)
print(m)
```

```
<re.Match object; span=(0, 10),
match='1234567890'>
```

`findall()` 示例：

点击此处查看代码图片

```python
p = re.compile('\d+')
s = (
    "14 Ncuti Gatwa, "
    "13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, "
    "11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston"
)

m = p.findall(s)
print(m)
```

```
['14', '13', '12', '11', '10', '9']
```

sub() 或替换示例：

点击此处查看代码图片

```python
p = re.compile('\w+\s?\w+:\s?')
s = "Guard: You're using coconuts!"

m = p.sub(string=s, repl='')
print(m)
```

```
You're using coconuts!
```

## 11.6 regex 库

re 库很受欢迎，因为它随 Python 安装包一起提供。然而，经验丰富的正则表达式编写者可能会发现 regex 库具有更全面的功能。它向后兼容 re 库，因此 re 正则表达式部分（第 11.5 节）的所有代码仍然可以与 regex 库一起使用。该库的文档可以在 PyPI 页面上找到。⁶

6. regex 文档：https://pypi.python.org/pypi/regex

点击此处查看代码图片

```python
import regex

# a re example using the regex library
p = regex.compile('\d+')
s = (
    "14 Ncuti Gatwa, "
    "13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, "
    "11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston"
)

m = p.findall(s)
print(m)
```

```
['14', '13', '12', '11', '10', '9']
```

更多细节，我将参考 http://www.rexegg.com/ 上的示例和解释：

- www.rexegg.com/regex-python.html
- www.rexegg.com/regex-best-trick.html

## 结论

世界充满了以文本形式存储的数据。理解如何操作文本字符串是数据科学家的一项基本技能。Python 有许多内置的字符串方法和库，可以使字符串和文本操作更容易。本章涵盖了一些基本的字符串操作方法，我们可以在处理数据时以此为基础。

# 12 日期和时间

使用 Pandas 的一个主要原因在于其处理时间序列数据的能力。我们在第 6 章连接数据并看到索引如何自动对齐时，已经观察到了这种能力的一部分。本章重点介绍在处理涉及日期和时间的数据时遇到的更常见的任务。

## 学习目标

- 使用 `datetime` 库创建日期对象
- 使用函数将字符串转换为日期
- 使用函数格式化日期
- 执行日期计算
- 使用函数重新采样日期
- 使用函数处理和转换时区

### 12.1 Python 的 `datetime` 对象

Python 有一个内置的 `datetime` 对象，可以在 `datetime` 库中找到。

点击此处查看代码图片

```python
from datetime import datetime
```

我们可以使用 `datetime` 来获取当前日期和时间。

点击此处查看代码图片

```python
now = datetime.now()
print(f"Last time this chapter was rendered for print: {now}")
```

```
Last time this chapter was rendered for print: 2022-09-01 01:55:41.496795
```

我们也可以手动创建自己的 `datetime`。

```python
t1 = datetime.now()
t2 = datetime(1970, 1, 1)
```

并且我们可以进行 `datetime` 运算。

```python
diff = t1 - t2
print(diff)
```

```
19236 days, 1:55:41.499914
```

日期计算的数据类型是 `timedelta`。

```python
print(type(diff))
```

```
<class 'datetime.timedelta'>
```

我们可以在 Pandas 数据框内执行这些类型的操作。

## 12.2 转换为 datetime

将对象类型转换为 `datetime` 类型是通过 `to_datetime` 函数完成的。让我们加载我们的埃博拉数据集，并将 Date 列转换为一个合适的 `datetime` 对象。

点击此处查看代码图片

import pandas as pd
ebola =
pd.read_csv('data/country_timeseries.csv')

# 数据的左上角
print(ebola.iloc[:5, :5])

```
Date Day Cases_Guinea Cases_Liberia
Cases_SierraLeone
0 1/5/2015 289 2776.0 NaN
10030.0
1 1/4/2015 288 2775.0 NaN
9780.0
2 1/3/2015 287 2769.0 8166.0
9722.0
3 1/2/2015 286 NaN 8157.0
NaN
4 12/31/2014 284 2730.0 8115.0
9633.0
```

第一个 `Date` 列包含日期信息，但 `.info()` 属性告诉我们，它在 Pandas 中实际上被编码为通用的字符串对象。

点击此处查看代码图像

```
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 18 columns):

# Column Non-Null Count Dtype
--- ------ -------------- -----
0  Date                     122 non-null    object
1  Day                      122 non-null    int64
2  Cases_Guinea              93 non-null    float64
3  Cases_Liberia             83 non-null    float64
4  Cases_SierraLeone         87 non-null    float64
5  Cases_Nigeria             38 non-null    float64
6  Cases_Senegal             25 non-null    float64
7  Cases_UnitedStates        18 non-null    float64
8  Cases_Spain               16 non-null    float64
9  Cases_Mali                12 non-null    float64
10 Deaths_Guinea             92 non-null    float64
11 Deaths_Liberia            81 non-null    float64
12 Deaths_SierraLeone        87 non-null    float64
13 Deaths_Nigeria            38 non-null    float64
14 Deaths_Senegal            22 non-null    float64
15 Deaths_UnitedStates       18 non-null    float64
16 Deaths_Spain              16 non-null    float64
17 Deaths_Mali               12 non-null    float64
dtypes: float64(16), int64(1), object(1)
memory usage: 17.3+ KB
None
```

我们可以创建一个新列 `date_dt`，将 `Date` 列转换为 `datetime` 类型。

点击此处查看代码图像

```
ebola['date_dt'] = pd.to_datetime(ebola['Date'])
```

我们也可以在将数据转换为 `datetime` 对象时，指定得更明确一些。
`to_datetime()` 函数有一个名为 `format` 的参数，允许你手动指定你希望解析的日期的 `format`。由于我们的日期是 `month/day/year` 格式，我们可以传入字符串 `%m/%d/%Y`。

点击此处查看代码图像

```
ebola['date_dt'] = pd.to_datetime(ebola['Date'],
format='%m/%d/%Y')
```

在这两种情况下，我们最终都会得到一个包含 `datetime` 类型的新列。

点击此处查看代码图像

```
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 21 columns):

 #   Column              Non-Null Count  Dtype 
---  ------              --------------  ----- 
 0   Date                122 non-null    object
 1   Day                 122 non-null    int64 
 2   Cases_Guinea        93 non-null     float64
 3   Cases_Liberia       83 non-null     float64
 4   Cases_SierraLeone   87 non-null     float64
 5   Cases_Nigeria       38 non-null     float64
 6   Cases_Senegal       25 non-null     float64
 7   Cases_UnitedStates  18 non-null     float64
 8   Cases_Spain         16 non-null     float64
 9   Cases_Mali          12 non-null     float64
 10  Deaths_Guinea       92 non-null     float64
 11  Deaths_Liberia      81 non-null     float64
 12  Deaths_SierraLeone  87 non-null     float64
 13  Deaths_Nigeria      38 non-null     float64
 14  Deaths_Senegal      22 non-null     float64
 15  Deaths_UnitedStates 18 non-null     float64
 16  Deaths_Spain        16 non-null     float64
17 Deaths_Mali            12 non-null    float64
18 date_dt                122 non-null    datetime64[ns]
19 date_dt_a              122 non-null    datetime64[ns]
20 date_dt_al             122 non-null    datetime64[ns]
dtypes: datetime64[ns](3), float64(16), int64(1), object(1)
memory usage: 20.1+ KB
None
```

`to_datetime()` 函数包含方便的内置选项。例如，如果日期格式以日开头（例如，31-03-2014）或以年开头（例如，2014-03-31），你可以分别将 `dayfirst` 或 `yearfirst` 选项设置为 True。

对于其他日期格式，你可以使用 Python 的 `strptime` 指定的语法来手动指定它们的表示方式。<sup>1</sup> 此语法在表 12.1 中复制自官方 Python 文档。

1. `strftime`（字符串格式化时间）和 `strptime`（字符串解析时间）行为：https://docs.python.org/3/library/datetime.html#strftime-and-strptime-behavior

## 表 12.1 Python strftime 和 strptime 行为（复制自官方 Python 文档<sup>2</sup>）

| 指令 | 含义 | 示例 |
| :--- | :--- | :--- |
| %a | 星期几的缩写名称 | Sun, Mon, ..., Sat |
| %A | 星期几的完整名称 | Sunday, Monday, ..., Saturday |
| %w | 星期几的数字表示，其中 0 是星期日 | 0, 1, ..., 6 |
| %d | 月份中的日期，两位数字 | 01, 02, ..., 31 |
| %b | 月份的缩写名称 | Jan, Feb, ..., Dec |
| %B | 月份的完整名称 | January, February, ..., December |
| %m | 月份，两位数字 | 01, 02, ..., 12 |
| %y | 年份，两位数字 | 00, 01, ..., 99 |
| %Y | 年份，四位数字 | 0001, 0002, ..., 2013, 2014, ..., 9999 |
| %H | 小时（24小时制），两位数字 | 00, 01, ..., 23 |
| %I | 小时（12小时制），两位数字 | 01, 02, ..., 12 |
| %p | AM 或 PM | AM, PM |
| %M | 分钟，两位数字 | 00, 01, ..., 59 |
| %S | 秒，两位数字 | 00, 01, ..., 59 |
| %f | 微秒，数字 | 000000, 000001, ..., 999999 |
| %z | UTC 偏移量，格式为 +HHMM 或 --HHMM | (空), +0000, -0400, +1030 |
| %Z | 时区名称 | (空), UTC, EST, CST |
| %j | 年份中的天数，三位数字 | 001, 002, ..., 366 |
| %U | 年份中的周数（星期日为第一天） | 00, 01, ..., 53 |
| %W | 年份中的周数（星期一为第一天） | 00, 01, ..., 53 |
| %c | 日期和时间表示 | Tue Aug 16 21:30:00 1988 |
| %x | 日期表示 | 08/16/88 (None);08/16/1988 |
| %X | 时间表示 | 21:30:00 |
| %% | 字面量 % 字符 | % |
| %G | ISO 8601 年份 | 0001, 0002, ..., 2013, 2014, ..., 9999 |
| %u | ISO 8601 星期几 | 1, 2, ..., 7 |
| %V | ISO 8601 周 | 01, 02, ..., 53 |

2. `strftime`（字符串格式化时间）和 `strptime`（字符串解析时间）行为：
https://docs.python.org/3/library/datetime.html#strftime-and-strptime-behavior

## 12.3 加载包含日期的数据

本书中使用的许多数据集都是 CSV 格式，或者来自 `seaborn` 库。`gapminder` 数据集是一个例外：它是一个制表符分隔的文件（TSV）。`read_csv()` 函数有很多参数——例如，`parse_dates`、`infer_datetime_format`、`keep_date_col`、`date_parser`、`dayfirst` 和 `cache_dates`。我们可以通过在 `parse_dates` 参数中指定我们想要的列来直接解析 `Date` 列。

点击此处查看代码图像

```
ebola = pd.read_csv('data/country_timeseries.csv',
parse_dates=["Date"])
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 18 columns):

 #   Column                Non-Null Count  Dtype         
---  ------                --------------  -----         
 0   Date                  122 non-null    datetime64[ns]
 1   Day                   122 non-null    int64         
 2   Cases_Guinea          93 non-null     float64       
 3   Cases_Liberia         83 non-null     float64       
 4   Cases_SierraLeone     87 non-null     float64       
 5   Cases_Nigeria         38 non-null     float64       
 6   Cases_Senegal         25 non-null     float64       
 7   Cases_UnitedStates    18 non-null     float64       
 8   Cases_Spain           16 non-null     float64       
 9   Cases_Mali            12 non-null     float64       
 10  Deaths_Guinea         92 non-null     float64       
 11  Deaths_Liberia        81 non-null     float64       
 12  Deaths_SierraLeone    87 non-null     float64       
 13  Deaths_Nigeria        38 non-null     float64       
 14  Deaths_Senegal        22 non-null     float64       
 15  Deaths_UnitedStates   18 non-null     float64       
 16  Deaths_Spain          16 non-null     float64       
 17  Deaths_Mali           12 non-null     float64       
dtypes: datetime64[ns](1), float64(16), int64(1)
memory usage: 17.3 KB
None
```

这个例子展示了我们如何在加载数据时直接将列自动转换为日期。

## 12.4 提取日期组件

既然我们有了一个`datetime`对象，就可以提取日期的各个部分，例如年、月或日。下面是一个`datetime`对象的示例。

```python
d = pd.to_datetime('2021-12-14')
print(d)
```

2021-12-14 00:00:00

如果我们传入一个字符串，会得到一个`Timestamp`。

```python
print(type(d))
```

<class 'pandas._libs.tslibs.timestamps.Timestamp'>

现在我们有了一个合适的`datetime`，就可以通过属性访问各种日期组件。

```python
print(d.year)
```

2021

```python
print(d.month)
```

12

```python
print(d.day)
```

14

在第4章中，当我们需要解析一个存储了多条信息的列时，我们整理了数据，并使用`.str.`访问器来使用`.split()`等字符串方法。我们也可以对`datetime`对象做类似的事情，通过`.dt.`访问器来使用`datetime`方法。³ 让我们首先重新创建`date_dt`列。

³ 类日期属性：https://pandas.pydata.org/docs/reference/series.html#datetimelike-properties

```python
ebola['date_dt'] = pd.to_datetime(ebola['Date'])
```

我们知道，可以通过在列上使用`year`、`month`和`day`属性来分别获取年、月、日等日期组件；我们在使用`.str.`解析列中的字符串时已经看到了这一点。这是我们刚刚创建的`Date`和`date_dt`列。

```python
print(ebola[['Date', 'date_dt']])
```

| | Date | date_dt |
|---|---|---|
| 0 | 2015-01-05 | 2015-01-05 |
| 1 | 2015-01-04 | 2015-01-04 |
| 2 | 2015-01-03 | 2015-01-03 |
| 3 | 2015-01-02 | 2015-01-02 |
| 4 | 2014-12-31 | 2014-12-31 |
| .. | ... | ... |
| 117 | 2014-03-27 | 2014-03-27 |
| 118 | 2014-03-26 | 2014-03-26 |
| 119 | 2014-03-25 | 2014-03-25 |
| 120 | 2014-03-24 | 2014-03-24 |
| 121 | 2014-03-22 | 2014-03-22 |

[122 rows x 2 columns]

我们可以基于`Date`列创建一个新的`year`列。

```python
ebola['year'] = ebola['date_dt'].dt.year
print(ebola[['Date', 'date_dt', 'year']])
```

```
          Date     date_dt  year
0  2015-01-05  2015-01-05  2015
1  2015-01-04  2015-01-04  2015
2  2015-01-03  2015-01-03  2015
3  2015-01-02  2015-01-02  2015
4  2014-12-31  2014-12-31  2014
..         ...         ...   ...
117 2014-03-27  2014-03-27  2014
118 2014-03-26  2014-03-26  2014
119 2014-03-25  2014-03-25  2014
120 2014-03-24  2014-03-24  2014
121 2014-03-22  2014-03-22  2014

[122 rows x 3 columns]
```

让我们完成日期的解析。

```python
ebola = ebola.assign(
    month=ebola["date_dt"].dt.month,
    day=ebola["date_dt"].dt.day
)

print(ebola[['Date', 'date_dt', 'year', 'month', 'day']])
```

```
          Date     date_dt  year  month  day
0  2015-01-05  2015-01-05  2015      1     5
1  2015-01-04  2015-01-04  2015      1     4
2  2015-01-03  2015-01-03  2015      1     3
3  2015-01-02  2015-01-02  2015      1     2
4  2014-12-31  2014-12-31  2014     12    31
..          ...        ...  ...   ...    ...
117 2014-03-27  2014-03-27  2014      3    27
118 2014-03-26  2014-03-26  2014      3    26
119 2014-03-25  2014-03-25  2014      3    25
120 2014-03-24  2014-03-24  2014      3    24
121 2014-03-22  2014-03-22  2014      3    22

[122 rows x 5 columns]
```

当我们解析日期时，数据类型没有被保留。

```python
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 22 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   Date              122 non-null    datetime64[ns]
 1   Day               122 non-null    int64
 2   Cases_Guinea      93 non-null     float64
 3   Cases_Liberia     83 non-null     float64
 4   Cases_SierraLeone 87 non-null     float64
 5   Cases_Nigeria     38 non-null     float64
 6   Cases_Senegal     25 non-null     float64
 7   Cases_UnitedStates 18 non-null    float64
 8   Cases_Spain       16 non-null     float64
 9   Cases_Mali        12 non-null     float64
 10  Deaths_Guinea     92 non-null     float64
 11  Deaths_Liberia    81 non-null     float64
 12  Deaths_SierraLeone 87 non-null    float64
 13  Deaths_Nigeria    38 non-null     float64
 14  Deaths_Senegal    22 non-null     float64
 15  Deaths_UnitedStates 18 non-null   float64
 16  Deaths_Spain      16 non-null     float64
 17  Deaths_Mali       12 non-null     float64
 18  date_dt           122 non-null    datetime64[ns]
 19  year              122 non-null    int64
 20  month             122 non-null    int64
 21  day               122 non-null    int64
dtypes: datetime64[ns](2), float64(16), int64(4)
memory usage: 21.1 KB
None
```

## 12.5 日期计算和时间差

拥有日期对象的好处之一是能够进行日期计算。我们的埃博拉数据集包含一个名为`Day`的列，表示一个国家处于埃博拉疫情爆发的第几天。我们可以使用日期算术来重新创建这一列。这是数据的左下角部分。

```python
print(ebola.iloc[-5:, :5])
```

```
          Date  Day  Cases_Guinea  Cases_Liberia  Cases_SierraLeone
117 2014-03-27    5         103.0            8.0                6.0
118 2014-03-26    4          86.0            NaN                NaN
119 2014-03-25    3          86.0            NaN                NaN
120 2014-03-24    2          86.0            NaN                NaN
121 2014-03-22    0          49.0            NaN                NaN
```

疫情爆发的第一天（此数据集中的最早日期）是2014-03-22。因此，如果我们想计算疫情爆发的天数，可以使用列的`.min()`方法，将每个日期减去这个日期。

```python
print(ebola['date_dt'].min())
```

```
2014-03-22 00:00:00
```

我们可以在计算中使用这个日期。

```python
ebola['outbreak_d'] = ebola['date_dt'] - ebola['date_dt'].min()
```

```python
print(ebola[['Date', 'Day', 'outbreak_d']])
```

```
        Date  Day  outbreak_d
0  2015-01-05  289  289 days
1  2015-01-04  288  288 days
2  2015-01-03  287  287 days
3  2015-01-02  286  286 days
4  2014-12-31  284  284 days
...
117 2014-03-27    5    5 days
118 2014-03-26    4    4 days
119 2014-03-25    3    3 days
120 2014-03-24    2    2 days
121 2014-03-22    0    0 days

[122 rows x 3 columns]
```

当我们执行这种日期计算时，实际上会得到一个`timedelta`对象。

```python
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 23 columns):
 #   Column              Non-Null Count  Dtype
---  ------              --------------  -----
 0   Date                122 non-null    datetime64[ns]
 1   Day                 122 non-null    int64
 2   Cases_Guinea        93 non-null     float64
 3   Cases_Liberia       83 non-null     float64
 4   Cases_SierraLeone   87 non-null     float64
 5   Cases_Nigeria       38 non-null     float64
 6   Cases_Senegal       25 non-null     float64
 7   Cases_UnitedStates  18 non-null     float64
 8   Cases_Spain         16 non-null     float64
 9   Cases_Mali          12 non-null     float64
 10  Deaths_Guinea       92 non-null     float64
 11  Deaths_Liberia      81 non-null     float64
 12  Deaths_SierraLeone  87 non-null     float64
 13  Deaths_Nigeria      38 non-null     float64
 14  Deaths_Senegal      22 non-null     float64
 15  Deaths_UnitedStates 18 non-null     float64
 16  Deaths_Spain        16 non-null     float64
 17  Deaths_Mali         12 non-null     float64
 18  date_dt             122 non-null    datetime64[ns]
 19  year                122 non-null    int64
 20  month               122 non-null    int64
 21  day                 122 non-null    int64
 22  outbreak_d          122 non-null    timedelta64[ns]
dtypes: datetime64[ns](2), float64(16), int64(4), timedelta64[ns](1)
memory usage: 22.0 KB
None
```

当我们使用`datetime`对象进行计算时，会得到`timedelta`对象作为结果。

## 12.6 日期时间方法

让我们看另一个数据集。这个数据集涉及银行倒闭。

```python
banks = pd.read_csv('data/banklist.csv')
print(banks.head())
```

```
Bank Name
0  Fayette County Bank
```

## 12.7 获取股票数据

一种常见的包含日期的数据类型是股票价格。幸运的是，Python 可以通过 `pandas-datareader` 库以编程方式获取这类数据。⁴

4. pandas-datareader 库：[https://pandas-datareader.readthedocs.io/](https://pandas-datareader.readthedocs.io/)

点击此处查看代码图片

```python
# 我们可以安装并使用 pandas_datareader
# 从互联网获取数据
import pandas_datareader.data as web

# 在这个例子中，我们获取特斯拉的
# 股票信息
tesla = web.DataReader('TSLA', 'yahoo')

print(tesla)
```

```
        Date        High         Low         Open  \n2017-09-05  23.699333  23.059334  23.586666   
23.306000                                                  
2017-09-06  23.398666  22.770666  23.299999   
22.968666                                                  
2017-09-07  23.498667  22.896667  23.065332   
23.374001                                                  
2017-09-08  23.318666  22.820000  23.266001   
22.893333                                                  
2017-09-11  24.247334  23.333332  24.246000   
24.246000                                                  
...              ...         ...         ...   
...
```

```
2022-08-25 302.959991 291.600006 302.359985 296.070007
2022-08-26 302.000000 287.470001 297.429993 288.089996
2022-08-29 287.739990 280.700012 282.829987 284.820007
2022-08-30 288.480011 272.649994 287.869995 277.700012
2022-08-31 281.250000 271.809998 280.619995 275.609985
```

| 日期 | 成交量 | 调整后收盘价 |
|---|---|---|
| 2017-09-05 | 57526500.0 | 23.306000 |
| 2017-09-06 | 61371000.0 | 22.968666 |
| 2017-09-07 | 63588000.0 | 23.374001 |
| 2017-09-08 | 48952500.0 | 22.893333 |
| 2017-09-11 | 115006500.0 | 24.246000 |
| ... | ... | ... |
| 2022-08-25 | 53230000.0 | 296.070007 |
| 2022-08-26 | 56905800.0 | 288.089996 |
| 2022-08-29 | 41864700.0 | 284.820007 |
| 2022-08-30 | 50541800.0 | 277.700012 |
| 2022-08-31 | 51788900.0 | 275.609985 |

[1257 行 x 6 列]

```python
# 股票数据已被保存
# 因此我们无需再次依赖互联网
# 相反，我们可以将相同的数据集作为文件加载
tesla = pd.read_csv(
    'data/tesla_stock_yahoo.csv', parse_dates=["Date"]
)

print(tesla)
```

| | 日期 | 开盘价 | 最高价 | 最低价 | 收盘价 |
|---|---|---|---|---|---|
| 0 | 2010-06-29 | 19.000000 | 25.000000 | 17.540001 | 23.889999 |
| 1 | 2010-06-30 | 25.790001 | 30.420000 | 23.299999 | 23.830000 |
| 2 | 2010-07-01 | 25.000000 | 25.920000 | 20.270000 | 21.959999 |
| 3 | 2010-07-02 | 23.000000 | 23.100000 | 18.709999 | 19.200001 |
| 4 | 2010-07-06 | 20.000000 | 20.000000 | 15.830000 | 16.110001 |
| ... | ... | ... | ... | ... | ... |
| 1786 | 2017-08-02 | 318.940002 | 327.119995 | 311.220001 | 325.890015 |
| 1787 | 2017-08-03 | 345.329987 | 350.000000 | 343.149994 | 347.089996 |
| 1788 | 2017-08-04 | 347.000000 | 357.269989 | 343.299988 | 356.910004 |
| 1789 | 2017-08-07 | 357.350006 | 359.480011 | 352.750000 | 355.170013 |
| 1790 | 2017-08-08 | 357.529999 | 368.579987 | 357.399994 | 365.220001 |

```
调整后收盘价    成交量
0    23.889999  18766300
1    23.830000  17187100
2    21.959999   8218800
3    19.200001   5139800
4    16.110001   6866900
...         ...        ...
1786  325.890015  13091500
1787  347.089996  13535000
1788  356.910004   9198400
1789  355.170013   6276900
1790  365.220001   7449837

[1791 行 x 7 列]
```

## 12.8 基于日期筛选数据

既然我们现在知道如何从一列中提取日期的各个部分（第 12.4 节），我们就可以将这些方法结合起来，无需手动解析各个组成部分即可筛选数据。

例如，如果我们只想从股票价格数据集中获取 2010 年 6 月的数据，可以使用布尔筛选。

点击此处查看代码图片

```python
print(
    tesla.loc[
        (tesla.Date.dt.year == 2010) &
        (tesla.Date.dt.month == 6)
    ]
)
```

```
日期          开盘价    最高价         最低价
收盘价 调整后收盘价 ",
            "bbox": [0.12, 0.86, 0.73, 0.90
```

```
0 2010-06-29  19.000000  25.00  17.540001  23.889999  23.889999
1 2010-06-30  25.790001  30.42  23.299999  23.830000  23.830000

成交量
0 18766300
1 17187100
```

### 12.8.1 DatetimeIndex 对象

当我们处理 `datetime` 数据时，通常需要将 `datetime` 对象设置为数据框的索引。到目前为止，我们主要将数据框的行索引保留为行号。我们也看到过一些副作用，因为行索引可能并不总是行号，例如在[第 6 章](第 6 章)中连接数据框时。

首先，让我们将 `Date` 列分配为索引。

点击此处查看代码图片

```python
tesla.index = tesla['Date']
print(tesla.index)
```

```
DatetimeIndex(['2010-06-29', '2010-06-30', '2010-07-01',
               '2010-07-02', '2010-07-06', '2010-07-07',
               '2010-07-08', '2010-07-09', '2010-07-12',
               '2010-07-13',
               ...
               '2017-07-26', '2017-07-27', '2017-07-28'],
              dtype='datetime64[ns]', length=1756, freq=None)
```

```
'2017-07-31', '2017-08-01', '2017-08-02',
'2017-08-03', '2017-08-04', '2017-08-07',
'2017-08-08'],
dtype='datetime64[ns]', name='Date',
length=1791, freq=None)
```

将索引设置为日期对象后，我们现在可以直接使用日期来筛选行。例如，我们可以根据年份筛选数据。

点击此处查看代码图片

```python
print(tesla['2015'])
```

```
日期 开盘价 最高价 最低价 \n日期
2015-01-02 2015-01-02 222.869995 223.250000 213.259995
2015-01-05 2015-01-05 214.550003 216.500000 207.160004
2015-01-06 2015-01-06 210.059998 214.199997 204.210007
2015-01-07 2015-01-07 213.350006 214.779999 209.779999
2015-01-08 2015-01-08 212.809998 213.800003 210.009995
... ... ... ...
2015-12-24 2015-12-24 230.559998 231.880005 228.279999
2015-12-28 2015-12-28 231.490005 231.979996 225.539993
```

## 12.8.2 TimedeltaIndex 对象

正如我们将数据框的索引设置为 `datetime` 以创建 DatetimeIndex 一样，我们也可以对 `timedelta` 执行相同操作来创建 TimedeltaIndex。
让我们创建一个 `timedelta`。

```python
tesla['ref_date'] = tesla['Date'] - tesla['Date'].min()
```

现在我们可以将 `timedelta` 赋值给索引。

```python
tesla.index = tesla['ref_date']
print(tesla)
```

| ref_date | Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|---|
| 0 days | 2010-06-29 | 19.000000 | 25.000000 | 17.540001 | 23.889999 | 23.889999 | 18766300 |
| 1 days | 2010-06-30 | 25.790001 | 30.420000 | 23.299999 | 23.830000 | 23.830000 | 17187100 |
| 2 days | 2010-07-01 | 25.000000 | 25.920000 | 20.270000 | 21.959999 | 21.959999 | 8218800 |
| 3 days | 2010-07-02 | 23.000000 | 23.100000 | 18.709999 | 19.200001 | 19.200001 | 5139800 |
| 7 days | 2010-07-06 | 20.000000 | 20.000000 | 15.830000 | 16.110001 | 16.110001 | 6866900 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 2591 days | 2017-08-02 | 318.940002 | 327.119995 | 311.220001 | 325.890015 | 325.890015 | 13091500 |
| 2592 days | 2017-08-03 | 345.329987 | 350.000000 | 343.149994 | 347.089996 | 347.089996 | 13535000 |
| 2593 days | 2017-08-04 | 347.000000 | 357.269989 | 343.299988 | 356.910004 | 356.910004 | 9198400 |
| 2596 days | 2017-08-07 | 357.350006 | 359.480011 | 352.750000 | 355.170013 | 355.170013 | 6276900 |
| 2597 days | 2017-08-08 | 357.529999 | 368.579987 | 357.399994 | 365.220001 | 365.220001 | 7449837 |

[1791 rows x 8 columns]

我们现在可以根据这些时间差来选择数据。

```python
print(tesla['0 day': '10 day'])
```

| ref_date | Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|---|
| 0 days | 2010-06-29 | 19.000000 | 25.000000 | 17.540001 | 23.889999 | 23.889999 | 18766300 |
| 1 days | 2010-06-30 | 25.790001 | 30.420000 | 23.299999 | 23.830000 | 23.830000 | 17187100 |
| 2 days | 2010-07-01 | 25.000000 | 25.920000 | 20.270000 | 21.959999 | 21.959999 | 8218800 |
| 3 days | 2010-07-02 | 23.000000 | 23.100000 | 18.709999 | 19.200001 | 19.200001 | 5139800 |
| 7 days | 2010-07-06 | 20.000000 | 20.000000 | 15.830000 | 16.110001 | 16.110001 | 6866900 |
| 8 days | 2010-07-07 | 16.400000 | 16.629999 | 14.980000 | 15.800000 | 15.800000 | 6921700 |
| 9 days | 2010-07-08 | 16.139999 | 17.520000 | 15.570000 | 17.459999 | 17.459999 | 7711400 |
| 10 days | 2010-07-09 | 17.580000 | 17.900000 | 16.549999 | 17.400000 | 17.400000 | 4050600 |

## 12.9 日期范围

并非每个数据集都具有固定频率的值。例如，在我们的埃博拉数据集中，日期范围内并非每一天都有观测值。

```python
ebola = pd.read_csv(
    'data/country_timeseries.csv', parse_dates=["Date"]
)
```

这里，数据的 `.head()` 中缺少了 2015-01-01。

```python
print(ebola.iloc[:, :5])
```

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|---|
| 0 | 2015-01-05 | 289 | 2776.0 | NaN | 10030.0 |
| 1 | 2015-01-04 | 288 | 2775.0 | NaN | 9780.0 |
| 2 | 2015-01-03 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 2015-01-02 | 286 | NaN | 8157.0 | NaN |
| 4 | 2014-12-31 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... | ... |
| 117 | 2014-03-27 | 5 | 103.0 | 8.0 | 6.0 |
| 118 | 2014-03-26 | 4 | 86.0 | NaN | NaN |
| 119 | 2014-03-25 | 3 | 86.0 | NaN | NaN |
| 120 | 2014-03-24 | 2 | 86.0 | NaN | NaN |
| 121 | 2014-03-22 | 0 | 49.0 | NaN | NaN |

[122 rows x 5 columns]

通常的做法是创建一个日期范围来对数据集进行 `.reindex()`。我们可以使用 `date_range()`

```python
head_range = pd.date_range(start='2014-12-31',
end='2015-01-05')
print(head_range)
```

```
DatetimeIndex(['2014-12-31', '2015-01-01', '2015-01-02',
               '2015-01-03', '2015-01-04', '2015-01-05'],
              dtype='datetime64[ns]', freq='D')
```

在这个例子中，我们只处理前五行数据。

```python
ebola_5 = ebola.head()
```

如果我们想将此日期范围设置为索引，需要先将日期设置为索引。

```python
ebola_5.index = ebola_5['Date']
```

接下来我们可以对数据进行 `.reindex()`。

```python
ebola_5 = ebola_5.reindex(head_range)

print(ebola_5.iloc[:, :5])
```

| Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|
| 2014-12-31 | 284.0 | 2730.0 | 8115.0 | 9633.0 |
| 2015-01-01 | NaN | NaN | NaN | NaN |
| 2015-01-02 | 286.0 | NaN | 8157.0 | NaN |
| 2015-01-03 | 287.0 | 2769.0 | 8166.0 | 9722.0 |
| 2015-01-04 | 288.0 | 2775.0 | NaN | 9780.0 |
| 2015-01-05 | 289.0 | 2776.0 | NaN | 10030.0 |

### 12.9.1 频率

当我们创建 `head_range` 时，打印语句包含一个名为 `freq` 的参数。在该示例中，`freq` 是 'D'，代表“天”。也就是说，我们日期范围中的值是按天递增的。可能的频率摘自表 12.2 中列出的 Pandas 时间序列文档。⁵

5. 频率偏移别名：https://pandas.pydata.org/docs/user_guide/timeseries.html#offset-aliases

### 表 12.2 可能的频率

| 别名 | 描述 |
|---|---|
| B | 工作日频率 |
| C | 自定义工作日频率（实验性） |
| D | 日历日频率 |
| W | 周频率 |
| M | 月末频率 |
| SM | 半月结束频率（15日和月末） |
| BM | 工作月末频率 |
| CBM | 自定义工作月末频率 |
| MS | 月初频率 |
| SMS | 半月开始频率（1日和15日） |
| BMS | 工作月初频率 |
| CBMS | 自定义工作月初频率 |
| Q | 季末频率 |
| BQ | 工作季末频率 |
| QS | 季初频率 |
| BQS | 工作季初频率 |
| A | 年末频率 |
| BA | 工作年末频率 |
| AS | 年初频率 |
| BAS | 工作年初频率 |
| BH | 工作小时频率 |
| H | 小时频率 |
| T | 分钟频率 |
| S | 秒频率 |
| L | 毫秒频率 |
| U | 微秒频率 |
| N | 纳秒频率 |

这些值可以在调用 `date_range` 时传递给 `freq` 参数。例如，2022年1月2日是星期日，我们可以创建一个包含该周工作日的范围。

```python
# 2022年1月1日所在周的工作日
print(pd.date_range('2022-01-01', '2022-01-07',
                    freq='B'))
```

```
DatetimeIndex(['2022-01-03', '2022-01-04', '2022-01-05',
               '2022-01-06', '2022-01-07'],
              dtype='datetime64[ns]', freq='B')
```

### 12.9.2 偏移

偏移是基础频率的变体。例如，我们可以取刚刚创建的工作日范围，并添加一个偏移，使得数据不是包含*每个*工作日，而是包含*每隔一个*工作日。

```python
# 2022年1月1日所在周每隔一个工作日
```

print(pd.date_range('2022-01-01', '2017-01-07',
    freq='2B'))

```
DatetimeIndex([], dtype='datetime64[ns]',
    freq='2B')
```

我们通过在基础频率前放置一个乘数值来创建这种偏移量。这种偏移量也可以与其他基础频率组合使用。例如，我们可以指定2022年每个月的第一个星期四。

点击此处查看代码图片

```
print(pd.date_range('2022-01-01', '2022-12-31',
    freq='WOM-1THU'))
```

```
DatetimeIndex(['2022-01-06', '2022-02-03', '2022-03-03',
               '2022-04-07', '2022-05-05', '2022-06-02',
               '2022-07-07', '2022-08-04', '2022-09-01',
               '2022-10-06', '2022-11-03', '2022-12-01'],
              dtype='datetime64[ns]', freq='WOM-1THU')
```

我们也可以指定每个月的第三个星期五。

点击此处查看代码图片

```
print(pd.date_range('2022-01-01', '2022-12-31',
    freq='WOM-3FRI'))
```

```
DatetimeIndex(['2022-01-21', '2022-02-18', '2022-03-18',
               '2022-04-15', '2022-05-20', '2022-06-17',
               '2022-07-15', '2022-08-19', '2022-09-16',
               '2022-10-21', '2022-11-18', '2022-12-16'],
              dtype='datetime64[ns]', freq='WOM-3FRI')
```

## 12.10 移动值

你可能出于几个原因想要将日期移动一定的值。例如，你可能需要纠正数据中的某种测量误差。或者，你可能希望标准化数据的起始日期，以便比较趋势。

尽管我们的埃博拉数据不是“整洁”的，但其当前格式的一个好处是它允许我们绘制疫情图。该图如[图 12.3](Figure 12.3)所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_493_0.png)

图 12.3 埃博拉病例和死亡人数图（未移动日期）

点击此处查看代码图片

```
import matplotlib.pyplot as plt


ebola.index = ebola['Date']


fig, ax = plt.subplots()
ax = ebola.plot(ax=ax)
ax.legend(fontsize=7, loc=2, borderaxespad=0.0)
plt.show()
```

当我们观察疫情爆发时，一个有用的信息是疫情相对于其他国家的传播速度。让我们看看埃博拉数据集中的几列。

点击此处查看代码图片

```
ebola_sub = ebola[['Day', 'Cases_Guinea',
    'Cases_Liberia']]
print(ebola_sub.tail(10))
```

| Date | Day | Cases_Guinea | Cases_Liberia |
|---|---|---|---|
| 2014-04-04 | 13 | 143.0 | 18.0 |
| 2014-04-01 | 10 | 127.0 | 8.0 |
| 2014-03-31 | 9 | 122.0 | 8.0 |
| 2014-03-29 | 7 | 112.0 | 7.0 |
| 2014-03-28 | 6 | 112.0 | 3.0 |
| 2014-03-27 | 5 | 103.0 | 8.0 |
| 2014-03-26 | 4 | 86.0 | NaN |
| 2014-03-25 | 3 | 86.0 | NaN |
| 2014-03-24 | 2 | 86.0 | NaN |
| 2014-03-22 | 0 | 49.0 | NaN |

你可以看到每个国家的起始日期不同，这使得在后期发生新疫情时难以比较各国之间的实际斜率。

在这个例子中，我们希望所有日期都从一个共同的0天开始。这个过程有多个步骤。

- 由于并非每个日期都列出，我们需要创建一个包含数据集中所有日期的日期范围。
- 我们需要计算数据集中最早日期与每个列中最早有效（非NaN）日期之间的差值。
- 然后，我们可以根据这个计算出的值移动每个列。

在开始之前，让我们从埃博拉数据集的一个全新副本开始。我们将`Date`列解析为一个合适的`date`对象，并将此日期分配给`.index`。在这个例子中，我们直接解析日期并将其设置为索引。

点击此处查看代码图片

```
ebola = pd.read_csv(
    "data/country_timeseries.csv",
    index_col="Date",
    parse_dates=["Date"],
)

print(ebola.iloc[:, :4])
```

| Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|
| 2015-01-05 | 289 | 2776.0 | NaN | 10030.0 |
| 2015-01-04 | 288 | 2775.0 | NaN | 9780.0 |
| 2015-01-03 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 2015-01-02 | 286 | NaN | 8157.0 | NaN |
| 2014-12-31 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... |
| 2014-03-27 | 5 | 103.0 | 8.0 | 6.0 |
| 2014-03-26 | 4 | 86.0 | NaN | NaN |
| 2014-03-25 | 3 | 86.0 | NaN | NaN |
| 2014-03-24 | 2 | 86.0 | NaN | NaN |
| 2014-03-22 | 0 | 49.0 | NaN | NaN |

[122 行 x 4 列]

首先，我们需要创建日期范围来填充数据中所有缺失的日期。然后，当我们向下移动日期值时，数据将移动的天数将与将要移动的行数相同。

点击此处查看代码图片

```
new_idx = pd.date_range(ebola.index.min(),
                        ebola.index.max())

print(new_idx)
```

```
DatetimeIndex(['2014-03-22', '2014-03-23', '2014-03-24',
               '2014-03-25', '2014-03-26', '2014-03-27',
               '2014-03-28', '2014-03-29', '2014-03-30',
               '2014-03-31',
               ...
               '2014-12-27', '2014-12-28', '2014-12-29',
               '2014-12-30', '2014-12-31', '2015-01-01'],
              dtype='datetime64[ns]', length=255, freq='D')
```

```
'2015-01-02', '2015-01-03', '2015-01-04',
'2015-01-05'],
dtype='datetime64[ns]', length=290,
freq='D')
```

查看我们的`new_idx`，我们看到日期不是我们想要的顺序。为了解决这个问题，我们可以反转索引的顺序。

点击此处查看代码图片

```
new_idx = reversed(new_idx)
print(new_idx)
```

```
<reversed object at 0x105aedfc0>
```

现在我们可以正确地`.reindex()`我们的数据。如果索引在我们的数据集中不存在，这将创建NaN值的行。

点击此处查看代码图片

```
ebola = ebola.reindex(new_idx)
```

如果我们查看结果数据的`.head()`和`.tail()`，我们看到原本未列出的日期已被添加到数据集中，并附带一行NaN缺失值。此外，`Date`列填充了`NaT`值，这是Pandas内部对缺失时间值的表示（类似于NaN用于数值缺失值的方式）。

点击此处查看代码图片

```
print(ebola.iloc[:, :4])
```

| Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|
| 2015-01-05 | 289.0 | 2776.0 | NaN | 10030.0 |
| 2015-01-04 | 288.0 | 2775.0 | NaN | 9780.0 |
| 2015-01-03 | 287.0 | 2769.0 | 8166.0 | 9722.0 |
| 2015-01-02 | 286.0 | NaN | 8157.0 | NaN |
| 2015-01-01 | NaN | NaN | NaN | NaN |
| ... | ... | ... | ... | ... |
| 2014-03-26 | 4.0 | 86.0 | NaN | NaN |
| 2014-03-25 | 3.0 | 86.0 | NaN | NaN |
| 2014-03-24 | 2.0 | 86.0 | NaN | NaN |
| 2014-03-23 | NaN | NaN | NaN | NaN |
| 2014-03-22 | 0.0 | 49.0 | NaN | NaN |

[290 行 x 4 列]

现在我们已经创建了日期范围并将其分配给`index`，下一步是计算数据集中最早日期与每个列中最早有效（非缺失）日期之间的差值。要执行此计算，我们可以使用名为`.last_valid_index()`的`Series`方法，它返回最后一个非缺失或非空值的标签（`index`）。一个类似的方法`.first_valid_index()`返回第一个非缺失或非空值。由于我们希望对所有列执行此计算，我们可以使用`.apply()`方法。

点击此处查看代码图片

```
last_valid =
ebola.apply(pd.Series.last_valid_index)
print(last_valid)
```

```
Day                     2014-03-22
Cases_Guinea            2014-03-22
Cases_Liberia           2014-03-27
Cases_SierraLeone       2014-03-27
Cases_Nigeria           2014-07-23
                        ...
Deaths_Nigeria          2014-07-23
Deaths_Senegal          2014-09-07
Deaths_UnitedStates     2014-10-01
Deaths_Spain            2014-10-08
Deaths_Mali             2014-10-22
Length: 17, dtype: datetime64[ns]
```

接下来，我们想获取数据集中的最早日期。

点击此处查看代码图片

```
earliest_date = ebola.index.min()
print(earliest_date)
```

```
2014-03-22 00:00:00
```

然后，我们从每个`last_valid`日期中减去这个日期。

点击此处查看代码图片

```
shift_values = last_valid - earliest_date
print(shift_values)
```

```
Day                     0 days
Cases_Guinea            0 days
Cases_Liberia           5 days
Cases_SierraLeone       5 days
Cases_Nigeria         123 days
                        ...
Deaths_Nigeria        123 days
Deaths_Senegal        169 days
Deaths_UnitedStates   193 days
Deaths_Spain          200 days
Deaths_Mali           214 days
Length: 17, dtype: timedelta64[ns]
```

最后，我们可以遍历每一列，使用`.shift()`方法根据`shift_values`中的相应值向下移动列。请注意，`shift_values`中的值都是正数。如果它们是负数（如果我们颠倒了减法的顺序），此操作将向上移动值。

点击此处查看代码图片

```
ebola_dict = {}

for idx, col in enumerate(ebola):
    d = shift_values[idx].days
    shifted = ebola[col].shift(d)
    ebola_dict[col] = shifted

#print(ebola_dict)
```

既然我们有一个值的`dict`，我们可以使用 Pandas 的 `DataFrame` 函数将其转换为数据框。

```python
ebola_shift = pd.DataFrame(ebola_dict)
```

现在每列的最后一行都有了值；也就是说，各列已经适当地向下移动了。

```python
print(ebola_shift.tail())
```

| Date | Cases_Guinea | Cases_Liberia | Cases_SierraLeone | Cases_Nigeria | Cases_Senegal | Cases_UnitedStates | Cases_Spain | Cases_Mali | Deaths_Guinea | Deaths_Liberia | Deaths_SierraLeone | Deaths_Nigeria | Deaths_Senegal | Deaths_UnitedStates | Deaths_Spain | Deaths_Mali |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2014-03-26 | 4.0 | 86.0 | 8.0 | 2.0 | 1.0 | NaN | 1.0 | 1.0 | NaN | 62.0 | 4.0 | 2.0 | 1.0 | NaN | 0.0 | 1.0 | NaN |
| 2014-03-25 | 3.0 | 86.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 60.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2014-03-24 | 2.0 | 86.0 | 7.0 | NaN | NaN | NaN | NaN | NaN | NaN | 59.0 | 2.0 | NaN | NaN | NaN | NaN | NaN | NaN |
| 2014-03-23 | NaN | NaN | 3.0 | 2.0 | NaN | NaN | NaN | NaN | NaN | NaN | 3.0 | 2.0 | NaN | NaN | NaN | NaN | NaN |
| 2014-03-22 | 0.0 | 49.0 | 8.0 | 6.0 | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 29.0 | 6.0 | 5.0 | 0.0 | 0.0 | 0.0 | 1.0 | 1.0 |

最后，由于索引在每一行中不再有效，我们可以移除它们，然后分配正确的索引，即 Day。请注意，Day 不再代表整个疫情爆发的第一天，而是给定国家疫情爆发的第一天。

```python
ebola_shift.index = ebola_shift['Day']
ebola_shift = ebola_shift.drop(['Day'], axis="columns")

print(ebola_shift.tail())
```

| Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone | Cases_Nigeria | Cases_Senegal | Cases_UnitedStates | Cases_Spain | Cases_Mali | Deaths_Guinea | Deaths_Liberia | Deaths_SierraLeone | Deaths_Nigeria | Deaths_Senegal | Deaths_UnitedStates | Deaths_Spain | Deaths_Mali |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 4.0 | 86.0 | 8.0 | 2.0 | 1.0 | NaN | 1.0 | 1.0 | NaN | 62.0 | 4.0 | 2.0 | 1.0 | NaN | 0.0 | 1.0 | NaN |
| 3.0 | 86.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 60.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2.0 | 86.0 | 7.0 | NaN | NaN | NaN | NaN | NaN | NaN | 59.0 | 2.0 | NaN | NaN | NaN | NaN | NaN | NaN |
| NaN | NaN | 3.0 | 2.0 | NaN | NaN | NaN | NaN | NaN | NaN | 3.0 | 2.0 | NaN | NaN | NaN | NaN | NaN |
| 0.0 | 49.0 | 8.0 | 6.0 | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 29.0 | 6.0 | 5.0 | 0.0 | 0.0 | 0.0 | 1.0 | 1.0 |

## 12.11 重采样

重采样将 `datetime` 从一种频率转换为另一种频率。可以发生三种类型的重采样：

-   降采样：从较高频率到较低频率（例如，从每日到每月）
-   升采样：从较低频率到较高频率（例如，从每月到每日）
-   无变化：频率不变（例如，从每月第一个星期四到最后一个星期五）

我们可以传递给 `.resample()` 的值列在表 12.2 中。

```python
# 将每日值降采样为月度值
# 由于我们有多个值，我们需要
# 聚合结果
# 这里我们将使用平均值
down = ebola.resample('M').mean()
print(down.iloc[:, :5])
```

| Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone | Cases_Nigeria |
|---|---|---|---|---|---|
| 2014-03-31 | 4.500000 | 94.500000 | 6.500000 | 3.333333 | NaN |
| 2014-04-30 | 24.333333 | 177.818182 | 24.555556 | 2.200000 | NaN |
| 2014-05-31 | 51.888889 | 248.777778 | 12.555556 | 7.333333 | NaN |
| 2014-06-30 | 84.636364 | 373.428571 | 35.500000 | 125.571429 | NaN |
| 2014-07-31 | 115.700000 | 423.000000 | 212.300000 | 420.500000 | 1.333333 |
| ... | ... | ... | ... | ... | ... |
| 2014-09-30 | 177.500000 | 967.888889 | 2815.625000 | 1726.000000 | 20.714286 |
| 2014-10-31 | 207.470588 | 1500.444444 | 4758.750000 | 3668.111111 | 20.000000 |
| 2014-11-30 | 237.214286 | 1950.500000 | 7039.000000 | 5843.625000 | 20.000000 |
| 2014-12-31 | 271.181818 | 2579.625000 | 7902.571429 | 8985.875000 | 20.000000 |
| 2015-01-31 | 287.500000 | 2773.333333 | 8161.500000 | 9844.000000 | NaN |

[11 行 x 5 列]

```python
# 这里我们将对降采样后的值进行升采样
# 注意缺失的日期是如何被填充的，
# 但它们被填充了缺失值
up = down.resample('D').mean()
print(up.iloc[:, :5])
```

| Date | Cases_Guinea | Cases_Liberia | Cases_SierraLeone | Cases_Nigeria |
|---|---|---|---|---|
| 2014-03-31 | 4.5 | 94.500000 | 6.5 | 3.333333 |
| 2014-04-01 | NaN | NaN | NaN | NaN |
| 2014-04-02 | NaN | NaN | NaN | NaN |
| 2014-04-03 | NaN | NaN | NaN | NaN |
| 2014-04-04 | NaN | NaN | NaN | NaN |
| ... | ... | ... | ... | ... |
| 2015-01-27 | NaN | NaN | NaN | NaN |
| 2015-01-28 | NaN | NaN | NaN | NaN |
| 2015-01-29 | NaN | NaN | NaN | NaN |
| 2015-01-30 | NaN | NaN | NaN | NaN |
| 2015-01-31 | 287.5 | 2773.333333 | 8161.5 | 9844.000000 |

[307 行 x 5 列]

## 12.12 时区

不要试图编写自己的时区转换器。正如 Tom Scott 在一个“Computerphile”视频中解释的那样，“那样做会让人发疯。”⁶ 在处理不同时区时，你可能有很多事情甚至没有想到要考虑。例如，并非每个国家都实行夏令时，即使实行夏令时的国家，也不一定在每年的同一天调整时钟。别忘了闰年和**闰秒**！幸运的是，Python 有一个专门设计用于处理时区的库⁷，Pandas 在处理时区时也封装了这个库。

6. 时间和时区的问题：Computerphile：www.youtube.com/watch?v=-5wpm-gesOY
7. pytz 文档：https://pythonhosted.org/pytz/

```python
import pytz
```

该库中有许多可用的时区。

```python
print(len(pytz.all_timezones))
```

594

以下是美国的时区：

```python
import re
regex = re.compile(r'^US')
selected_files = filter(regex.search, pytz.common_timezones)
print(list(selected_files))
```

['US/Alaska', 'US/Arizona', 'US/Central', 'US/Eastern', 'US/Hawaii', 'US/Mountain', 'US/Pacific']

在 Pandas 中与时区交互的最简单方法是使用 `pytz.all_timezones()` 中给出的字符串名称。
说明时区的一种方法是使用 Pandas 的 `Timestamp` 函数创建两个时间戳。例如，如果有一架从 JFK 机场飞往 LAX 机场的航班，于纽约时间上午 7:00 起飞，于洛杉矶时间上午 9:57 降落。我们可以用适当的时区来编码这些时间。

```python
# 东部时间上午7点
depart = pd.Timestamp('2017-08-29 07:00', tz='US/Eastern')
print(depart)
```

2017-08-29 07:00:00-04:00

```python
arrive = pd.Timestamp('2017-08-29 09:57')
print(arrive)
```

2017-08-29 09:57:00

我们编码时区的另一种方法是在一个“空”时间戳上使用 `.tz_localize()` 方法。

```python
arrive = arrive.tz_localize('US/Pacific')
print(arrive)
```

2017-08-29 09:57:00-07:00

我们可以将到达时间转换回东部时区，以查看航班到达时东海岸的时间。

点击此处查看代码图像

```
print(arrive.tz_convert('US/Eastern'))
```

2017-08-29 12:57:00-04:00

我们也可以对时区执行操作。这里我们查看时间差以获得飞行时长。

```
duration = arrive - depart
print(duration)
```

0 days 05:57:00

## 12.13 使用 Arrow 获得更好的日期和时间

如果你确实经常处理日期和时间列，我建议你研究一下 `arrow` 库。你可以在这里找到文档页面：https://arrow.readthedocs.io/en/latest/ 请不要将此 Arrow 库与用于语言无关数据帧格式的 Apache Arrow 项目混淆。

Arrow 是一个需要单独安装的库，但其工作方式与本章所示的方法略有不同。然而，它在处理时区方面确实做得更好。有关 `arrow` 相对于 `pytz` 的优势的更多信息，请参阅 Paul Ganssle 的这篇文章：https://blog.ganssle.io/articles/2018/03/pytz-fastest-footgun.html

## 结论

Pandas 在我们处理日期和时间时提供了一系列便捷的方法和函数，因为这类数据在时间序列数据中使用非常频繁。时间序列数据的一个常见例子是股票价格，但其他例子包括观测数据和模拟数据。这些便捷的 Pandas 函数和方法使你能够轻松地处理日期对象，而无需诉诸字符串操作和解析。

# 第四部分

# 数据建模

**第 13 章** 线性回归（连续结果变量）
**第 14 章** 广义线性模型
**第 15 章** 生存分析
**第 16 章** 模型诊断
**第 17 章** 正则化
**第 18 章** 聚类

本书的这一部分遵循 Jared Lander 的《*R for Everyone*》中描述的方法。其基本原理是，既然你已经学会了使用 Pandas 在 Python 中进行数据操作的方法，如果你需要使用另一种分析语言的方法，你可以保存清理后的数据集。

本部分涵盖了许多基本建模技术，并作为数据分析和机器学习的入门。其他优秀的参考书籍包括：

- Andreas Müller 和 Sarah Guido 的《*Introduction to Machine Learning with Python*》
- Sebastian Raschka 和 Vahid Mirjalili 的《*Python Machine Learning*》
- Mark Fenner 的《*Machine Learning with Python for Everyone*》
- Andrew Kelleher 和 Adam Kelleher 的《*Machine Learning in Production: Developing and Optimizing Data Science Workflows and Applications*》

到目前为止，本书涵盖的许多技术都适用于弄清楚我们的列中存储了什么信息，特别是我们试图建模或预测的变量。如果我们的数据有一个结果变量，我们可以使用监督建模技术。如果我们的目标变量是连续的，我们将使用线性回归模型（[第 13 章](https://example.com/ch13)）。如果我们的结果变量是二元的，我们将使用逻辑回归模型；如果是计数数据，我们将使用泊松模型（[第 14 章](https://example.com/ch14)）。当我们寻找感兴趣的结果但也存在删失数据时，会使用生存模型（[第 15 章](https://example.com/ch15)）。当我们为预测拟合模型时，有时需要找到一种方法来选择“最佳”模型，这时我们必须比较模型诊断（[第 16 章](https://example.com/ch16)）。

如果我们只对预测感兴趣，而不是推断，我们可以采用正则化技术使我们的模型在数值上更稳定（[第 17 章](https://example.com/ch17)）。如果我们没有可以用来检验模型的结果变量，我们将使用某种无监督建模技术，例如聚类（[第 18 章](https://example.com/ch18)）。

# 13 线性回归（连续结果变量）

## 13.1 简单线性回归

线性回归的目标是在响应变量（也称为结果或因变量）和预测变量（也称为特征、协变量或自变量）之间绘制一条直线关系。

让我们再次查看我们的 `tips` 数据集。

点击此处查看代码图像

```
python
import pandas as pd
import seaborn as sns

tips = sns.load_dataset('tips')
print(tips)
```

```
   total_bill   tip     sex smoker  day    time  size
0        16.99  1.01  Female     No  Sun  Dinner     2
1        10.34  1.66    Male     No  Sun  Dinner     3
2        21.01  3.50    Male     No  Sun  Dinner     3
3        23.68  3.31    Male     No  Sun  Dinner     2
4        24.59  3.61  Female     No  Sun  Dinner     4
..         ...   ...     ...    ...  ...      ...   ...
239      29.03  5.92    Male     No  Sat  Dinner     3
240      27.18  2.00  Female    Yes  Sat  Dinner     2
241      22.67  2.00    Male    Yes  Sat  Dinner     2
242      17.82  1.75    Male     No  Sat  Dinner     2
243      18.78  3.00  Female     No Thur  Dinner     2

[244 rows x 7 columns]
```

在我们的简单线性回归中，我们希望看看 `total_bill` 如何关联或预测 `tip`。

### 13.1.1 使用 statsmodels

我们可以使用 `statsmodels` 库来执行我们的简单线性回归。我们将使用 `statsmodels` 中的公式 API（应用程序编程接口）。这是我们正在使用的一个新库。

点击此处查看代码图像

```
import statsmodels.formula.api as smf
```

要执行这个简单的线性回归，我们使用 `ols()` 函数，它计算普通最小二乘值；这是估计线性回归参数的一种方法。回想一下，直线的公式是 $y = mx + b$，其中 $y$ 是我们的响应变量，$x$ 是我们的预测变量，$b$ 是截距，$m$ 是斜率，即我们正在估计的参数。公式表示法有两个部分，由波浪号 ~ 分隔。波浪号左边是响应变量，右边是预测变量。

点击此处查看代码图像

```
model = smf.ols(formula='tip ~ total_bill',
    data=tips)
```

一旦我们指定了模型，我们就可以使用 `fit` 方法将数据拟合到模型中。

点击此处查看代码图像

```
results = model.fit()
```

要查看我们的结果，我们可以在结果上调用 `.summary()` 方法。

点击此处查看代码图像

```
print(results.summary())
```

```
                            OLS Regression Results                            
==============================================================================
Dep. Variable:                    tip   R-squared:                       0.457
Model:                            OLS   Adj. R-squared:                  0.454
Method:                 Least Squares   F-statistic:                     203.4
Date:                Thu, 01 Sep 2022   Prob (F-statistic):           6.69e-34
Time:                        01:55:45   Log-Likelihood:                -350.54
No. Observations:                 244   AIC:                             705.1
Df Residuals:                     242   BIC:                             712.1
Df Model:                           1
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.9203      0.160      5.761      0.000       0.606       1.235
total_bill     0.1050      0.007     14.260      0.000       0.091       0.120
==============================================================================
Omnibus:                       20.185   Durbin-Watson:                   2.151
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               37.750
Skew:                           0.443   Prob(JB):                     6.35e-09
Kurtosis:                       4.711   Cond. No.                         53.0
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

标准误差假设误差的协方差矩阵被正确指定。

这里我们可以看到模型的`Intercept`（截距）和`total_bill`（总账单）。我们可以将这些参数用于直线的公式中，$y = (0.105)x + 0.920$。要解释这些数字，我们可以说：`total_bill`每增加一个单位（即账单每增加一美元），小费就增加0.105（即10.5美分）。

如果我们只想要系数，可以调用`results`的`.params`属性。

点击查看代码图片

```
print(results.params)

Intercept         0.920270
total_bill        0.105025
dtype: float64
```

根据你的领域，你可能还需要报告置信区间，它指明了估计值可能取值的范围。置信区间包括小于[0.025 0.975]的值。我们也可以使用`.conf_int()`方法提取这些值。

点击查看代码图片

```
print(results.conf_int())

                     0         1
Intercept     0.605622  1.234918
total_bill    0.090517  0.119532
```

## 13.1.2 使用 scikit-learn

我们也可以使用`sklearn`库来拟合各种机器学习模型。要执行我们刚才做的相同分析，我们需要从这个库中导入`linear_model`模块。

点击查看代码图片

```
from sklearn import linear_model
```

然后我们可以创建我们的线性回归对象。

点击查看代码图片

```
# 创建我们的 LinearRegression 对象
lr = linear_model.LinearRegression()
```

接下来，我们需要指定预测变量 X 和响应变量 y。为此，我们传入要用于模型的列。

> **注意**
> 注意参数是大写字母 X 和小写字母 y。
> 这源于数学符号，其中预测变量 X 是一个值的**矩阵**，而响应变量 y 是一个值的**向量**。

## 一个过于简单的例子

如果我们只将一个变量传入 X 参数，实际上会得到一个错误。

点击查看代码图片

```
# 注意是大写 X
# 和小写 y
# 这会失败，因为我们的 X 只有 1 个变量
predicted = lr.fit(X=tips['total_bill'],
                  y=tips['tip'])
```

```
ValueError: Expected 2D array, got 1D array instead:
array=[[16.99 10.34 21.01 23.68 24.59 25.29  8.77
 26.88 15.04 14.78 10.27 35.26
 15.42 18.43 14.83 21.58 10.33 16.29 16.97 20.65
 17.92 20.29 15.77 39.42
 19.82 17.81 13.37 12.69 21.7  19.65  9.55 18.35
 15.06 20.69 17.78 24.06
 16.31 16.93 18.69 31.27 16.04 17.46 13.94  9.68
 30.4  18.29 22.23 32.4
 28.55 18.04 12.54 10.29 34.81  9.94 25.56 19.49
 38.01 26.41 11.24 48.27
 20.29 13.81 11.02 18.29 17.59 20.08 16.45  3.07
 20.23 15.01 12.02 17.07
 26.86 25.28 14.73 10.51 17.92 27.2  22.76 17.29
 19.44 16.66 10.07 32.68
 15.98 34.83 13.03 18.28 24.71 21.16 28.97 22.49
  5.75 16.32 22.75 40.17
 27.28 12.03 21.01 12.46 11.35 15.38 44.3  22.42
 20.92 15.36 20.49 25.21
 18.24 14.31 14.    7.25 38.07 23.95 25.71 17.31
 29.93 10.65 12.43 24.08
 11.69 13.42 14.26 15.95 12.48 29.8   8.52 14.52
 11.38 22.82 19.08 20.27
 11.17 12.26 18.26  8.51 10.33 14.15 16.   13.16
 17.47 34.3  41.19 27.05
 16.43  8.35 18.64 11.87  9.78  7.51 14.07 13.13
 17.26 24.55 19.77 29.85
 48.17 25.   13.39 16.49 21.5 12.66  16.21 13.81
 17.51 24.52 20.76 31.71
 10.59 10.63 50.81 15.81  7.25 31.85 16.82 32.9
 17.89 14.48  9.6  34.63
 34.65 23.33 45.35 23.17 40.55 20.69 20.9  30.46
 18.15 23.1  15.69 19.81
 28.44 15.48 16.58  7.56 10.34 43.11 13.    13.51
 18.71 12.74 13.    16.4
 20.53 16.47 26.59 38.73 24.27 12.76 30.06 25.89
 48.33 13.27 28.17 12.9
 28.15 11.59  7.74 30.14 12.16 13.42  8.58 15.98
 13.42 16.27 10.09 20.45
 13.28 22.12 24.01 15.69 11.61 10.77 15.53 10.07
 12.6  32.83 35.83 29.03
 27.18 22.67 17.82 18.78]].

Reshape your data either using array.reshape(-1, 1) if your data has a single feature or array.reshape(1, -1) if it contains a single sample.
```

由于`sklearn`是为处理`numpy`数组而构建的，有时你需要进行一些数据操作才能将数据框传递给`sklearn`。前面输出中的错误消息本质上告诉我们传递的矩阵形状不正确。我们需要重塑输入。根据我们是拥有单个特征（此处的情况）还是单个样本（即多个观测值），我们将分别指定`reshape(-1, 1)`或`reshape(1, -1)`。

直接在列上调用`.reshape()`会引发`DeprecationWarning`（Pandas 0.17）、`ValueError`（Pandas 0.19）或`AttributeError`，具体取决于所使用的Pandas版本。

点击查看代码图片

```
# 这会失败
predicted = lr.fit(
    X=tips["total_bill"].reshape(-1, 1),
    y=tips["tip"]
)
```

AttributeError: 'Series' object has no attribute 'reshape'

要正确重塑数据，我们必须使用`.values`属性（否则你可能会得到另一个错误或警告）。当我们在Pandas数据框或序列上调用`.values`时，我们得到数据的`numpy ndarray`表示。

点击查看代码图片

```
# 我们通过将数据放入正确的形状来修复数据
# 以适应 sklearn
predicted = lr.fit(
    X=tips["total_bill"].values.reshape(-1, 1),
    y=tips["tip"]
)
```

由于`sklearn`处理的是`numpy ndarrays`，你可能会看到代码显式地将`numpy`向量传递给X或y参数：`y=tips['tip'].values`。

不幸的是，`sklearn`没有提供`statsmodels`那样的漂亮摘要表。这反映了不同的思想流派：统计学与计算机科学，对比预测与机器学习。要在`sklearn`中获取系数，我们在拟合模型上调用`.coef_`属性。

```
print(predicted.coef_)
```

[0.10502452]

要获取截距，我们调用`.intercept_`属性。

```
print(predicted.intercept_)
```

0.920269613554674

注意我们得到了与使用`statsmodels`相同的结果。也就是说，我们数据集中的人们大约支付账单金额10%的小费。

## 13.2 多元回归

在简单线性回归中，一个预测变量对单个响应变量进行回归。或者，我们可以使用多元回归将多个预测变量放入模型中。

### 13.2.1 使用 `statsmodels`

将多元回归模型拟合到数据集与拟合简单线性回归模型非常相似。使用公式接口，我们将其他协变量添加到右侧。

点击查看代码图片

```
# 注意末尾的 .fit() 方法链
model = smf.ols(formula="tip ~ total_bill + size", data=tips).fit()
```

点击查看代码图片

```
print(model.summary())
```

点击查看代码图片

```
OLS Regression Results
==============================================================================
Dep. Variable:                    tip   R-squared:                       0.468
Model:                            OLS   Adj. R-squared:                  0.463
Method:                 Least Squares   F-statistic:                     105.9
Date:                Thu, 01 Sep 2022   Prob (F-statistic):           9.67e-34
Time:                        01:55:46   Log-Likelihood:                -347.99
No. Observations:                 244   AIC:                             702.0
Df Residuals:                     241   BIC:                             712.5
Df Model:                           2
Covariance Type:             nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.6689      0.194      3.455      0.001       0.288       1.050
total_bill     0.0927      0.009     10.172      0.000       0.075       0.111
size           0.1926      0.085      2.258      0.025       0.025       0.361
==============================================================================
Omnibus:                       24.753   Durbin-Watson:                   2.100
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               46.169
Skew:                           0.545   Prob(JB):                     9.43e-11
```

## 13.2.2 使用 scikit-learn

在 `sklearn` 中进行多元回归的语法与使用该库进行简单线性回归的语法非常相似。要向模型添加更多特征，我们只需传入想要使用的列。

点击此处查看代码图片

```
lr = linear_model.LinearRegression()

# 由于我们正在执行多元回归
# 我们不再需要重塑 X 值
predicted = lr.fit(X=tips[["total_bill", "size"]], y=tips["tip"])

print(predicted.coef_)
```

```
[0.09271334 0.19259779]
```

我们可以像之前一样从模型中获取截距。

点击此处查看代码图片

```
print(predicted.intercept_)
```

```
0.6689447408125035
```

## 13.3 包含分类变量的模型

到目前为止，我们的模型中只使用了连续预测变量。然而，如果我们查看 `tips` 数据集的 `.info()` 方法，可以看到数据中包含了分类变量（你也可以使用 `.dtypes` 属性）。

点击此处查看代码图片

```
print(tips.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 244 entries, 0 to 243
Data columns (total 7 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   total_bill        244 non-null    float64
 1   tip               244 non-null    float64
 2   sex               244 non-null    category
 3   smoker            244 non-null    category
 4   day               244 non-null    category
 5   time              244 non-null    category
 6   size              244 non-null    int64
dtypes: category(4), float64(2), int64(1)
memory usage: 7.4 KB
None
```

当我们想要对分类变量建模时，必须创建“虚拟变量”。也就是说，类别中的每个唯一值都会成为一个新的二元特征。根据你所在的领域，这也被称为“独热编码”。例如，我们数据中的 `sex` 可以取两个值之一：`Female` 或 `Male`。

点击此处查看代码图片

```
print(tips.sex.unique())
```

```
['Female', 'Male']
Categories (2, object): ['Male', 'Female']
```

### 13.3.1 `statsmodels` 中的分类变量

`statsmodels` 会自动为我们创建虚拟变量。为避免多重共线性，我们通常会删除其中一个虚拟变量。也就是说，如果有一列指示个体是否为女性，那么我们知道如果这个人不是女性（在我们的数据中），那么这个人一定是男性。在这种情况下，我们可以有效地删除编码为男性的虚拟变量，同时仍然保留相同的信息。

以下是使用我们数据中所有变量的模型。

点击此处查看代码图片

```
model = smf.ols(
    formula="tip ~ total_bill + size + sex + smoker + day + time",
    data=tips,
).fit()
```

从摘要中我们可以看到，`statsmodels` 自动创建了虚拟变量，并删除了参考变量以避免多重共线性。

点击此处查看代码图片

```
print(model.summary())
```

# OLS 回归结果

```
==============================================================================
Dep. Variable:                    tip   R-squared:                       0.470
Model:                            OLS   Adj. R-squared:                  0.452
Method:                 Least Squares   F-statistic:                     26.06
Date:                Thu, 01 Sep 2022   Prob (F-statistic):           1.20e-28
Time:                        01:55:46   Log-Likelihood:                -347.48
No. Observations:                 244   AIC:                             713.0
Df Residuals:                     235   BIC:                             744.4
Df Model:                           8
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.5908      0.256      2.310      0.022       0.087       1.095
sex[T.Female]  0.0324      0.142      0.229      0.819      -0.247       0.311
smoker[T.No]   0.0864      0.147      0.589      0.556      -0.202       0.375
day[T.Fri]     0.1623      0.393      0.412      0.680      -0.613       0.937
day[T.Sat]     0.0408      0.471      0.087      0.931      -0.886       0.968
day[T.Sun]     0.1368      0.472      0.290      0.772      -0.793       1.066
time[T.Dinner] -0.0681      0.445     -0.153      0.878      -0.944       0.808
total_bill      0.0945      0.010      9.841      0.000       0.076       0.113
size            0.1760      0.090      1.966      0.051      -0.000       0.352
==============================================================================
Omnibus:                       27.860   Durbin-Watson:                   2.096
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               52.555
Skew:                           0.607   Prob(JB):                     3.87e-12
Kurtosis:                       4.923   Cond. No.                         281.
==============================================================================
```

注：
[1] 标准误差假设误差的协方差矩阵被正确指定。

连续（即数值）参数的解释与之前相同。然而，我们对分类变量的解释必须相对于参考变量（即从分析中删除的虚拟变量）来陈述。例如，`sex[T.Female]` 的系数是 0.0324。我们相对于参考值 Male 来解释这个值；也就是说，我们说当服务员的性别从 Male “变为” Female 时，小费增加了 0.0324。对于 day 变量：

点击此处查看代码图片

```
print(tips.day.unique())
```

```
['Sun', 'Sat', 'Thur', 'Fri']
Categories (4, object): ['Thur', 'Fri', 'Sat', 'Sun']
```

我们看到我们的 .summary() 中缺少 Thur，因此它是用于解释系数的参考变量。

### 13.3.2 scikit-learn 中的分类变量

我们必须为 sklearn 手动创建虚拟变量。幸运的是，Pandas 有一个函数 `.get_dummies()` 可以帮我们完成这项工作。此函数会自动将所有分类变量转换为虚拟变量，因此我们不需要逐个传入单独的列。sklearn 有一个 `OneHotEncoder` 函数可以做类似的事情。

#### 13.3.2.1 Pandas 中的虚拟变量

Pandas 中的 `get_dummies()` 函数可以为我们创建数据框的虚拟变量编码。

点击此处查看代码图片

```
tips_dummy = pd.get_dummies(
    tips[["total_bill", "size", "sex", "smoker", "day", "time"]]
)

print(tips_dummy)
```

```
   total_bill  size  sex_Male  sex_Female  smoker_Yes  smoker_No  day_Thur  day_Fri  day_Sat  day_Sun  time_Lunch  time_Dinner
0        16.99     2         0           1           0          1         0        0        0        1           0            1
1        10.34     3         1           0           0          1         0        0        0        1           0            1
2        21.01     3         1           0           0          1         0        0        0        1           0            1
3        23.68     2         1           0           0          1         0        0        0        1           0            1
4        24.59     4         0           1           0          1         0        0        0        1           0            1
..          ...   ...       ...         ...         ...        ...       ...      ...      ...      ...         ...          ...
239      29.03     3         1           0           0          1         0        0        0        1           0            1
240      27.18     2         0           1           1          0         0        0        0        1           0            1
241      22.67     2         1           0           1          0         0        0        0        1           0            1
242      17.82     2         1           0           0          1         0        0        0        1           0            1
243      18.78     2         0           1           0          1         0        0        0        1           0            1
```

## 13.3.2.2 保留来自 sklearn 的索引标签

在尝试解释来自 sklearn 的模型时，一个令人烦恼的问题是系数没有标签。标签被省略是因为 numpy 的 ndarray 无法存储这种类型的元数据。如果我们希望输出结果类似于 statsmodels 的输出，就需要手动存储标签并将其附加到系数上。

```python
import numpy as np

# 创建并拟合模型
lr = linear_model.LinearRegression()
predicted = lr.fit(X=x_tips_dummy_ref,
                   y=tips["tip"])

# 获取截距以及其他系数
values = np.append(predicted.intercept_,
                   predicted.coef_)

# 获取这些值的名称
names = np.append("intercept",
                  x_tips_dummy_ref.columns)

# 将所有内容放入一个带标签的数据框中
results = pd.DataFrame({"variable": names,
                         "coef": values})

print(results)
```

| variable | coef |
|---|---|
| intercept | 0.590837 |
| total_bill | 0.094487 |
| size | 0.175992 |
| sex_Female | 0.032441 |
| smoker_No | 0.086408 |
| day_Fri | 0.162259 |
| day_Sat | 0.040801 |
| day_Sun | 0.136779 |
| time_Dinner | -0.068129 |

## 13.4 在 scikit-learn 中使用转换器管道进行独热编码

Scikit-learn 有其自己的方式，使用“管道”来处理数据以进行分析。我们可以在管道中使用独热编码转换器来处理 scikit-learn 中的数据，而不是在 pandas 中处理，然后再拟合模型。

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import OneHotEncoder
from sklearn.pipeline import Pipeline
```

我们首先需要指定要处理的列，这里我们只处理分类变量。

```python
categorical_features = ["sex", "smoker", "day", "time"]
categorical_transformer = OneHotEncoder(drop="first")
```

一旦我们有了要处理的列和处理步骤，我们就可以将这些步骤传递给 `ColumnTransformer()`。由于我们希望在最终模型中仍然保留数值变量，但没有为它们指定处理步骤，因此我们传入 `remainder="passthrough"` 以确保那些未在 `transformers` 步骤中指定的变量仍然能进入最终模型。

```python
preprocessor = ColumnTransformer(
    transformers=[
        ("cat", categorical_transformer, categorical_features),
    ],
    remainder="passthrough",  # 保留数值列
)
```

最后，我们可以创建一个包含所有预处理步骤的 `Pipeline()`，然后连接到我们想要的模型。

```python
pipe = Pipeline(
    steps=[
        ("preprocessor", preprocessor),
        ("lr", linear_model.LinearRegression()),
    ]
)
```

最后，我们可以像之前一样拟合我们的模型。

```python
pipe.fit(
    X=tips[["total_bill", "size", "sex", "smoker", "day", "time"]],
    y=tips["tip"],
)
```

```
Pipeline(steps=[('preprocessor',
                 ColumnTransformer(remainder='passthrough',
                                   transformers=[('cat',
                                                  OneHotEncoder(drop='first'),
                                                  ['sex', 'smoker', 'day',
                                                   'time'])]),
                 ('lr', LinearRegression())])
```

我们无法直接获取 `.intercept_` 和 `coef_`，因为 `Pipeline()` 对象不是一个 `LinearRegression()` 对象。

```python
print(type(pipe))
```

```
<class 'sklearn.pipeline.Pipeline'>
```

我们需要通过额外的步骤来访问系数。这是因为并非所有模型都会有 `intercept_` 和 `coef_` 值，`Pipeline()` 是一个通用函数，适用于 `sklearn` 库中的任何模型。

```python
# 将截距和系数合并成
# 一个向量
coefficients = np.append(
    pipe.named_steps["lr"].intercept_,
    pipe.named_steps["lr"].coef_
)

# 将截距文本与其他特征名称合并
labels = np.append(
    ["intercept"], pipe[:-1].get_feature_names_out()
)

# 创建一个包含所有结果的数据框
coefs = pd.DataFrame({"variable": labels,
                       "coef": coefficients})

print(coefs)
```

```
              variable      coef
0            intercept  0.803817
1         cat__sex_Male -0.032441
2       cat__smoker_Yes -0.086408
3          cat__day_Sat -0.121458
4          cat__day_Sun -0.025481
5         cat__day_Thur -0.162259
6       cat__time_Lunch  0.068129
7  remainder__total_bill  0.094487
8          remainder__size  0.175992
```

请注意，这里的系数与 `statsmodels` 的值并不*完全*相同，因为参考变量不同。

## 结论

本章介绍了使用 `statsmodels` 和 `sklearn` 库拟合模型的基础知识。在拟合模型时，向模型添加特征和创建虚拟变量的概念被不断使用。到目前为止，我们专注于拟合线性模型，其中**响应变量**是**连续变量**。在后面的章节中，我们将拟合响应变量不是连续变量的模型。

# 14
## 广义线性模型

并非每个响应变量都是连续的，因此线性回归并非在所有情况下都是正确的模型。有些结果可能包含二元数据（例如，生病和未生病），甚至是计数数据（例如，抛硬币时我会得到多少次正面）。一类称为广义线性模型（GLM）的通用模型可以处理这些类型的数据，同时仍然使用预测变量的线性组合。

## 关于本章

本章相较于第一版在几个方面进行了改进。首先，数据集示例改为使用来自 `seaborn` 库的 `titanic` 数据集。来自纽约美国社区调查（ACS）的原始代码被替换为新的数据集，以使模型输出在多个库和编程语言之间更具可比性（[附录 Z](#)）。

其次，本书的第一版没有强调 scikit-learn 库函数中不同的参数选项。这最初有点误导性，因为它给人一种印象，即模型在做完全相同的事情，而实际上它们具有不同的默认行为。本章现在提供了更多的代码和示例，以强调建模库之间的模型差异。原始的 ACS 建模代码仍可在 [附录 Y](#) 中找到。

### 14.1 逻辑回归（二元结果变量）

当你有一个**二元响应变量**（即两种可能的结果）时，通常使用逻辑回归来建模数据。我们将使用从 seaborn 库导出的泰坦尼克号数据集。

## 关于泰坦尼克号数据集
泰坦尼克号数据集来自 seaborn 库。它直接从库中导出以便读取，这样本章以及附录 Z.2 中使用的示例可以复用完全相同的数据集。

以下是用于创建数据集的代码。

点击此处查看代码图片

```python
import seaborn as sns

titanic = sns.load_dataset("titanic")
titanic.to_csv("data/titanic.csv",
index=False)
```

数据加载后，我们首先只使用本模型所需的列来子集化数据框。我们还将删除包含缺失值的行，因为模型通常会忽略不完整的观测值，并且本章不展示如何插补缺失数据。请注意，我们是在子集化所需列**之后**才删除缺失值，因此我们并非人为地删除观测值。

点击此处查看代码图片

```python
titanic_sub = (
    titanic[["survived", "sex", "age",
    "embarked"]].copy().dropna()
)
```

```python
print(titanic_sub)
```

```
      survived     sex   age embarked
0            0    male  22.0        S
1            1  female  38.0        C
2            1  female  26.0        S
3            1  female  35.0        S
4            0    male  35.0        S
..         ...     ...   ...      ...
885          0  female  39.0        Q
886          0    male  27.0        S
887          1  female  19.0        S
889          1    male  26.0        C
890          0    male  32.0        Q

[712 rows x 4 columns]
```

在此数据集中，我们感兴趣的结果是 `survived` 列，即个体在泰坦尼克号沉没期间是否存活（1）或死亡（0）。其他列 `sex`、`age` 和 `embarked` 将是我们用来预测谁存活的变量。

点击此处查看代码图片

```python
# count of values in the survived column
print(titanic_sub["survived"].value_counts())
```

```
0    424
1    288
Name: survived, dtype: int64
```

`embarked` 列描述了个体从哪里登船。`embarked` 有三个值：南安普顿（S）、瑟堡（C）和皇后镇（Q）。

点击此处查看代码图片

```python
# count of values in the embarked column
print(titanic_sub["embarked"].value_counts())
```

```
S     554
C     130
Q      28
Name: embarked, dtype: int64
```

解释逻辑回归模型的结果不像解释线性回归模型那样直接。在逻辑回归中，与所有广义线性模型一样，存在一个转换（即连接函数），它影响结果的解释方式。

逻辑回归的连接函数通常是 `logit` 连接函数。

$$logit(p) = log\left(\frac{p}{1-p}\right)$$

其中 $p$ 是事件的概率，$\frac{p}{1-p}$ 是事件的几率。这就是为什么逻辑回归的输出通常被解释为“几率”，我们通过对结果进行指数运算来撤销 `log` 调用。你可以将某事的“几率”理解为结果发生的“可能性倍数”。然而，这种表述**仅应**用作类比，因为它在技术上并不正确。几率的值只能大于零，永远不能为负。然而，“对数几率”（即 logit）可以是负数。

### 14.1.1 使用 `statsmodels`

要在 `statsmodels` 中执行逻辑回归，我们可以使用 `logit()` 函数。此函数的语法与[第 13 章](Chapter 13)中用于线性回归的语法相同。

点击此处查看代码图片

```python
import statsmodels.formula.api as smf

# formula for the model
form = 'survived ~ sex + age + embarked'

# fitting the logistic regression model, note
# the .fit() at the end
py_logistic_smf = smf.logit(formula=form,
                            data=titanic_sub).fit()

print(py_logistic_smf.summary())
```

```
Optimization terminated successfully.
         Current function value: 0.509889
         Iterations 6
                           Logit Regression Results
==============================================================================
Dep. Variable:               survived   No. Observations:                  712
Model:                          Logit   Df Residuals:                      707
Method:                           MLE   Df Model:                            4
Date:                Thu, 01 Sep 2022   Pseudo R-squ.:                  0.2444
Time:                        01:55:49   Log-Likelihood:                -363.04
converged:                       True   LL-Null:                       -480.45
Covariance Type:            nonrobust    LLR p-value:                   1.209e-49
==============================================================================
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
------------------------------------------------------------------------------
Intercept      2.2046      0.322      6.851      0.000       1.574       2.835
sex[T.male]   -2.4760      0.191    -12.976      0.000      -2.850      -2.102
embarked[T.Q] -1.8156      0.535     -3.393      0.001      -2.864      -0.767
embarked[T.S] -1.0069      0.237     -4.251      0.000      -1.471      -0.543
age           -0.0081      0.007     -1.233      0.217      -0.021       0.005
==============================================================================
==============================================================================
```

然后我们可以获取模型的系数，并对其进行指数运算以计算每个变量的几率。

点击此处查看代码图片

```python
import numpy as np

# get the coefficients into a dataframe
res_sm = pd.DataFrame(py_logistic_smf.params,
                      columns=["coefs_sm"])

# calculate the odds
res_sm["odds_sm"] = np.exp(res_sm["coefs_sm"])
```

```python
# round the decimals
print(res_sm.round(3))
```

| | coefs_sm | odds_sm |
|---|---|---|
| Intercept | 2.205 | 9.066 |
| sex[T.male] | -2.476 | 0.084 |
| embarked[T.Q] | -1.816 | 0.163 |
| embarked[T.S] | -1.007 | 0.365 |
| age | -0.008 | 0.992 |

这些数字的一个解释示例是：年龄每增加一个单位，存活的几率就降低到 0.992 倍。由于该值接近 1，似乎年龄在存活方面不是太大的因素。你也可以通过查看摘要表中该变量的 p 值（在 P>|z| 列下）来确认这一说法。

对分类变量可以进行类似的解释。回想一下，分类变量总是相对于参考变量进行解释的。

在此数据集中，性别有两个可能的值：男性和女性，但只给出了男性的系数。因此，这意味着该值被解释为“男性与女性相比”，其中女性是参考变量。男性变量的几率被解释为：与女性相比，男性存活的可能性是 0.084 倍（男性在灾难中未存活的几率很高）。

### 14.1.2 使用 sklearn

使用 sklearn 时，请记住需要手动创建虚拟变量。

点击此处查看代码图片

```python
titanic_dummy = pd.get_dummies(
    titanic_sub[["survived", "sex", "age",
    "embarked"]],
    drop_first=True
)
```

点击此处查看代码图片

```python
# note our outcome variable is the first column
# (index 0)
print(titanic_dummy)
```

```
    survived   age sex_male embarked_Q embarked_S
0          0  22.0        1          0          1
1          1  38.0        0          0          0
2          1  26.0        0          0          1
3          1  35.0        0          0          1
4          0  35.0        1          0          1
..        ...   ...      ...        ...        ...
885        0  39.0        0          1          0
886        0  27.0        1          0          1
887        1  19.0        0          0          1
889        1  26.0        1          0          0
890        0  32.0        1          1          0

[712 rows x 5 columns]
```

然后我们可以使用 `linear_model` 模块中的 `LogisticRegression()` 函数来创建逻辑回归输出以拟合我们的模型。

点击此处查看代码图片

```python
from sklearn import linear_model

# this is the only part that fits the model
```

### 14.1.3 注意 scikit-learn 的默认设置

```python
py_logistic_sklearn1 = (
    linear_model.LogisticRegression().fit(
        X=titanic_dummy.iloc[:, 1:],  # all the columns except first
        y=titanic_dummy.iloc[:, 0]    # just the first column
    )
)
```

> **危险**
>
> 请阅读[第 14.1.3 节](Section 14.1.3)，该节强调了阅读文档并了解 scikit-learn LogisticRegression() 默认值影响的重要性。

下面的代码将把 scikit-learn 逻辑回归拟合模型处理成一个单一的数据框，以便我们更好地比较结果。

[点击此处查看代码图片](Click here to view code image)

```python
# get the names of the dummy variable columns
dummy_names = titanic_dummy.columns.to_list()
# get the intercept and coefficients into a dataframe
skl_res1 = pd.DataFrame(
    py_logistic_sklearn1.intercept_,
    index=["Intercept"],
    columns=["coef_sk1"],
)
skl_res2 = pd.DataFrame(
    py_logistic_sklearn1.coef_.T,
    index=dummy_names[1:],
    columns=["coef_sk1"],
)

# put the results into a single dataframe to
# show the results
res_sklearn_pd_1 = pd.concat([skl_res1,
skl_res2])

# calculate the odds
res_sklearn_pd_1["odds_sk1"] = np.exp(res_sklearn_pd_1["coef_sk1"])

print(res_sklearn_pd_1.round(3))
```

| | coef_sk1 | odds_sk1 |
|---|---|---|
| Intercept | 2.024 | 7.571 |
| age | -0.008 | 0.992 |
| sex_male | -2.372 | 0.093 |
| embarked_Q | -1.369 | 0.254 |
| embarked_S | -0.887 | 0.412 |

你会注意到这里的系数值与我们刚刚在 `statsmodels` 部分计算的不同。这些差异不仅仅是简单的舍入误差！

`sklearn` 结果与 `statsmodels` 结果不同的主要原因是两个包所属领域的差异。Scikit-learn 更多来自机器学习领域，专注于**预测**，因此模型默认值是为了数值稳定性而设置的，而不是为了推断。然而，`statsmodels` 函数的实现方式更符合统计学的传统。

`LogisticRegression()` 函数有一个 `penalty` 参数，默认为 'l2'，它会添加一个 L2 惩罚项（关于惩罚项的更多内容在第 17 章）。如果我们希望 `LogisticRegression()` 的行为更符合统计学的传统，我们需要设置 `penalty="none"`。

[点击此处查看代码图片](Click here to view code image)

```python
# fit another logistic regression with no penalty
py_logistic_sklearn2 = linear_model.LogisticRegression(
    penalty="none" # this parameter is important!
).fit(
    X=titanic_dummy.iloc[:, 1:],  # all the columns except first
    y=titanic_dummy.iloc[:, 0]    # just the first column
)

# rest of the code is the same as before, except variable names
sk2_res1 = pd.DataFrame(
    py_logistic_sklearn2.intercept_,
    index=["Intercept"],
    columns=["coef_sk2"],
)
sk2_res2 = pd.DataFrame(
    py_logistic_sklearn2.coef_.T,
    index=dummy_names[1:],
    columns=["coef_sk2"],
)

res_sklearn_pd_2 = pd.concat([sk2_res1,
sk2_res2])
res_sklearn_pd_2["odds_sk2"] = np.exp(res_sklearn_pd_2["coef_sk2"])
```

> **注意**
>
> 通常，始终检查你所使用函数的文档，并确保你知道所有参数的作用。

首先，让我们看看原始的 statsmodels 结果

[点击此处查看代码图片](Click here to view code image)

```python
sm_results = res_sm.round(3)

# sort values to make things easier to compare
sm_results = sm_results.sort_index()

print(sm_results)
```

| | coefs_sm | odds_sm |
|---|---|---|
| Intercept | 2.205 | 9.066 |
| age | -0.008 | 0.992 |
| embarked[T.Q] | -1.816 | 0.163 |
| embarked[T.S] | -1.007 | 0.365 |
| sex[T.male] | -2.476 | 0.084 |

现在，让我们将它们与两个 sklearn 结果进行比较

[点击此处查看代码图片](Click here to view code image)

```python
# concatenate the 2 model results
sk_results = pd.concat(
    [res_sklearn_pd_1.round(3),
    res_sklearn_pd_2.round(3)],
    axis="columns",
)

# sort cols and rows to make things easy to compare
sk_results = sk_results[sk_results.columns.sort_values()]
sk_results = sk_results.sort_index()

print(sk_results)
```

[点击此处查看代码图片](Click here to view code image)

| | coef_sk1 | coef_sk2 | odds_sk1 | odds_sk2 |
|---|---|---|---|---|
| Intercept | 2.024 | 2.205 | 7.571 | 9.066 |
| age | -0.008 | -0.008 | 0.992 | 0.992 |
| embarked_Q | -1.369 | -1.816 | 0.254 | 0.163 |
| embarked_S | -0.887 | -1.007 | 0.412 | 0.365 |
| sex_male | -2.372 | -2.476 | 0.093 | 0.084 |

这里的结果也可以与附录 Z.2 中使用 R 编程语言对相同数据和模型得到的结果进行比较。你可以看到模型参数之间的细微差异如何导致解释上的不同。

## 14.2 泊松回归（计数结果变量）

当我们的响应变量涉及计数数据时，会进行泊松回归。

[点击此处查看代码图片](Click here to view code image)

```python
acs = pd.read_csv('data/acs_ny.csv')
print(acs.columns)
```

```
Index(['Acres', 'FamilyIncome', 'FamilyType',
       'NumBedrooms',
       'NumChildren', 'NumPeople', 'NumRooms',
       'NumUnits',
       'NumVehicles', 'NumWorkers', 'OwnRent',
       'YearBuilt',
       'HouseCosts', 'ElectricBill', 'FoodStamp',
       'HeatingFuel',
       'Insurance', 'Language'],
      dtype='object')
```

例如，在 `acs` 数据中，`NumChildren` 变量就是计数数据的一个例子。

> **关于 ACS 数据集**
>
> 我们使用的美国社区调查 (ACS) 数据包含有关纽约家庭和房屋规模的信息。

### 14.2.1 使用 statsmodels

我们可以使用 `statsmodels` 中的 `poisson()` 函数执行泊松回归。我们将使用 `NumBedrooms` 变量（[图 14.1](https://example.com/figure14.1)）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_554_0.png)

图 14.1 使用 `statsmodels` `countplot()` 函数绘制的 `NumBedrooms` 变量条形图

[点击此处查看代码图片](Click here to view code image)

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
sns.countplot(data = acs, x = "NumBedrooms",
              ax=ax)

ax.set_title('Number of Bedrooms')
ax.set_xlabel('Number of Bedrooms in a House')
ax.set_ylabel('Count')

plt.show()
```

[点击此处查看代码图片](Click here to view code image)

```python
model = smf.poisson(
    "NumBedrooms ~ HouseCosts + OwnRent", data=acs
)
results = model.fit()

print(results.summary())
```

```
Optimization terminated successfully.
Current function value: 1.680998
Iterations 10

Poisson Regression Results

==============================================================================
==============================================================================

Dep. Variable:          NumBedrooms   No. Observations:       22745
Model:                  Poisson       Df Residuals:           22741
Method:                 MLE           Df Model:               3
Date:                   Thu, 01 Sep 2022   Pseudo R-squ.:      0.008309
Time:                   01:55:49       Log-Likelihood:        -38234.
converged:              True           LL-Null:               -38555.
Covariance Type:        nonrobust      LLR p-value:           1.512e-138

==============================================================================
==============================================================================
```

| | coef | std err | z | P>\|z\| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| Intercept | 1.1387 | 0.006 | 184.928 | 0.000 | 1.127 | 1.151 |
| OwnRent[T.Outright] | -0.2659 | 0.051 | -5.182 | 0.000 | -0.367 | -0.165 |
| OwnRent[T.Rented] | -0.1237 | 0.012 | -9.996 | 0.000 | -0.148 | -0.099 |
| HouseCosts | 6.217e-05 | 2.96e-06 | 21.017 | 0.000 | 5.64e-05 | 6.8e-05 |

使用广义线性模型的好处是，唯一需要更改的是需要拟合的模型的 `family`，以及转换我们数据的 `link` 函数。我们也可以使用更通用的 `glm()` 函数来执行所有相同的计算。

[点击此处查看代码图片](Click here to view code image)

```python
import statsmodels.api as sm
import statsmodels.formula.api as smf

model = smf.glm(
    "NumBedrooms ~ HouseCosts + OwnRent",
    data=acs,
    family=sm.families.Poisson(sm.genmod.families.links.log()),
).fit()
```

在这个例子中，我们使用了 `Poisson` family，它来自 `sm.families.Poisson`，并且我们传入了对数链接函数。

通过 `sm.genmod.families.links.log()` 实现。使用此方法时，我们得到的值与之前相同。

[点击此处查看代码图片](Click here to view code image)

```python
print(results.summary())
```

```
Poisson Regression Results
==============================================================================
Dep. Variable:            NumBedrooms   No. Observations:               22745
Model:                         Poisson   Df Residuals:                   22741
Method:                  Least Squares   Df Model:                           3
Date:                Thu, 01 Sep 2022   Pseudo R-squ.:                0.008309
Time:                        01:55:49   Log-Likelihood:                -38234.
converged:                       True   LL-Null:                       -38555.
Covariance Type:            nonrobust   LLR p-value:                 1.512e-138
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      1.1387      0.006    184.928      0.000       1.127       1.151
OwnRent[T.Outright]   -0.2659      0.051     -5.182      0.000      -0.367      -0.165
OwnRent[T.Rented]          -0.1237      0.012     -9.996      0.000      -0.148      -0.099
HouseCosts              6.217e-05    2.96e-06     21.017      0.000      5.64e-05     6.8e-05
==============================================================================
```

## 14.2.2 用于处理过度离散的负二项回归

如果我们对泊松回归的假设被违反——即数据存在过度离散——我们可以改用负二项回归（图14.2）。过度离散是一个统计学术语，指数据的方差比预期更大，即数值过于分散。

![使用 `statsmodels` 的 `countplot()` 函数绘制 `NumPeople` 变量的条形图](img/40fbfad1997b6b2e34eabc47ea9ee547_559_0.png)

**图 14.2** 使用 `statsmodels` 的 `countplot()` 函数绘制 `NumPeople` 变量的条形图

[点击此处查看代码图片](http://example.com)

```python
fig, ax = plt.subplots()

sns.countplot(data = acs, x = "NumPeople",
              ax=ax)
ax.set_title('Number of People')
ax.set_xlabel('Number of People in a Household')
ax.set_ylabel('Count')

plt.show()
```

[点击此处查看代码图片](Click here to view code image)

```python
model = smf.glm(
    "NumPeople ~ Acres + NumVehicles",
    data=acs,
    family=sm.families.NegativeBinomial(
        sm.genmod.families.links.log()
    ),
)

results = model.fit()
```

[点击此处查看代码图片](Click here to view code image)

```python
print(results.summary())
```

```
Generalized Linear Model Regression Results
==============================================================================
Dep. Variable:              NumPeople   No. Observations:                22745
Model:                            GLM   Df Residuals:                    22741
Model Family:        NegativeBinomial   Df Model:                            3
Link Function:                    log   Scale:                          1.0000
Method:                          IRLS   Log-Likelihood:              -53542.
Date:                Thu, 01 Sep 2022   Deviance:                       2605.6
Time:                        01:55:50   Pearson chi2:                 2.99e+03
No. Iterations:                     6    Pseudo R-squ. (CS):                     0.003504
Covariance Type:            nonrobust
==============================================================================
                coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      1.0418      0.025     41.580      0.000       0.993       1.091
Acres[T.10+]  -0.0225      0.040     -0.564      0.573      -0.101       0.056
Acres[T.Sub 1] 0.0509      0.019      2.671      0.008       0.014       0.088
NumVehicles    0.0661      0.008      8.423      0.000       0.051       0.081
==============================================================================
```

在 Acres 变量中寻找参考类别。

[点击此处查看代码图片](Click here to view code image)

```python
print(acs["Acres"].value_counts())
```

```
Sub 1     17114
1-10       4627
10+        1004
Name: Acres, dtype: int64
```

## 14.3 更多广义线性模型

`statsmodels` 中的 GLM 文档页面列出了可以传递给 `glm` 参数的各种族（families）。[^1] 这些族都可以在 `sm.families.<FAMILY>` 下找到：

- Binomial
- Gamma
- Gaussian
- InverseGaussian
- NegativeBinomial
- Poisson
- Tweedie

连接函数（link functions）可以在 `sm.families.family.<FAMILY>.links` 下找到。以下是连接函数列表，但请注意，并非所有连接函数都适用于每个族：

- CDFLink
- CLogLog
- LogLog
- Log
- Logit
- NegativeBinomial
- Power
- cauchy
- cloglog
- loglog
- identity
- inverse_power
- inverse_squared
- log
- logit

例如，使用 `Binomial` 族的所有连接函数。

[^1]: https://www.statsmodels.org/dev/glm.html

[点击此处查看代码图片](Click here to view code image)

```python
sm.families.family.Binomial.links
```

```
[statsmodels.genmod.families.links.Logit,
 statsmodels.genmod.families.links.probit,
 statsmodels.genmod.families.links.cauchy,
 statsmodels.genmod.families.links.Log,
 statsmodels.genmod.families.links.CLogLog,
 statsmodels.genmod.families.links.LogLog,
 statsmodels.genmod.families.links.identity]
```

## 结论

本章涵盖了一些数据分析中最基础和最常用的模型。这些类型的模型为更复杂的机器学习模型提供了一个可解释的基线。在我们介绍更复杂的模型时，请记住，有时简单且经过验证的可解释模型可能比花哨的新模型表现更好。

# 15 生存分析

生存分析用于我们想要建模某事发生前经过了多少时间的情况。它通常用于健康领域，当我们希望观察某种药物或干预措施是否能防止不良事件发生时。在开始生存分析的示例之前，让我们先定义一些术语。

- 事件（Event）：你在研究中感兴趣的结果、情况或“事件”。
- 随访（Follow-up）：“失访”是医学数据中的一个术语。它意味着患者停止了“随访”就诊。这可能意味着患者只是不再出现，或者患者已经死亡。通常，在这种情况下，死亡是感兴趣的“事件”。
- 删失（Censoring）：对特定观察结果的状态不确定。这可以是右删失（在此时间段之后没有更多数据），或左删失（在此时间段之前没有数据）。右删失通常发生在失访时，或感兴趣的事件已经发生（例如死亡）。
- 终止时间（Stop time）：数据中发生某些删失事件的时间点。

生存分析通常用于医学研究，试图确定一种治疗是否比标准治疗或另一种治疗更能预防严重不良事件（例如死亡）。生存分析也用于数据被删失的情况，这意味着事件的确切结果不完全已知。例如，遵循治疗方案的患者有时可能会失访。删失通常发生在“终止”事件时。

生存分析使用 lifelines 库进行。¹

¹ lifelines 文档：https://lifelines.readthedocs.io/en/latest/

## 15.1 生存数据

[点击此处查看代码图片](Click here to view code image)

```python
bladder = pd.read_csv('data/bladder.csv')

print(bladder)
```

[点击此处查看代码图片](Click here to view code image)

```
   id  rx  number  size  stop  event  enum
0   1   1       1     3     1      0     1
1   1   1       1     3     1      0     2
2   1   1       1     3     1      0     3
3   1   1       1     3     1      0     4
4   2   1       2     1     4      0     1
..  ..  ..     ...   ...   ...    ...   ...
335  84   2       2     1    54      0     4
336  85   2       1     3    59      0     1
337  85   2       1     3    59      0     2
338  85   2       1     3    59      0     3
339  85   2       1     3    59      0     4

[340 rows x 7 columns]
```

> **关于膀胱数据集**
> 膀胱数据集来自 R 的 {survival} 包。它包含 85 名患者、他们的癌症复发状态以及他们接受的治疗。以下是该数据代码簿的重新整理。

+   - id: 患者ID
- rx: 治疗方案（1 = 安慰剂，2 = 噻替派）
- number: 初始肿瘤数量（8 = 8个或更多）
- size: 最大初始肿瘤的尺寸（厘米）
- stop: 复发或删失时间
- event: 膀胱癌复发（0：否，1：是）
- enum: 第几次复发（最多4次）

以下是不同治疗方案 `rx` 的计数。

点击此处查看代码图片

```
print(bladder['rx'].value_counts())
```

```
1    188
2    152
Name: rx, dtype: int64
```

## 15.2 Kaplan Meier 曲线

为了进行生存分析，我们从 `lifelines` 库中导入 `KaplanMeierFitter()` 函数。

点击此处查看代码图片

```
from lifelines import KaplanMeierFitter
```

创建模型和拟合数据的过程与使用 `sklearn` 拟合模型类似。`stop` 变量表示事件发生的时间，`event` 变量则指示感兴趣的事件（膀胱癌复发）是否发生。`event` 的值可以为 0，因为有些人可能失访。如前所述，这类数据被称为“删失”数据。

点击此处查看代码图片

```
kmf = KaplanMeierFitter()
kmf.fit(bladder['stop'],
        event_observed=bladder['event'])
```

<lifelines.KaplanMeierFitter:"KM_estimate", fitted with 340 total observations, 228 right-censored observations>

我们可以使用 `matplotlib` 绘制生存曲线，如图 15.1 所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_567_0.png)

图 15.1 使用 KaplanMeierFitter 绘制的癌症复发生存函数

点击此处查看代码图片

```
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
kmf.survival_function_.plot(ax=ax)
ax.set_title('Survival function of cancer recurrence')
plt.show()
```

我们还可以显示生存曲线的置信区间，如图 15.2 所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_568_0.png)

**图 15.2** 带置信区间的癌症复发生存函数

[点击此处查看代码图片](#)

```
fig, ax = plt.subplots()
kmf.plot(ax=ax)
ax.set_title('Survival with confidence intervals')
plt.show()
```

## 15.3 Cox 比例风险模型

到目前为止，我们只是绘制了生存曲线。我们也可以拟合一个模型来预测生存率。其中一个模型叫做 Cox 比例风险模型。我们使用 `lifelines` 中的 `CoxPHFitter()` 类来拟合这个模型。

点击此处查看代码图片

```
from lifelines import CoxPHFitter

cph = CoxPHFitter()
```

然后，我们传入要用作预测变量的列。

点击此处查看代码图片

```
cph_bladder_df = bladder[
    ["rx", "number", "size", "enum", "stop",
     "event"]
]
cph.fit(cph_bladder_df, duration_col="stop",
        event_col="event")
```

<lifelines.CoxPHFitter: fitted with 340 total observations, 228 right-censored observations>

现在我们可以使用 `.print_summary()` 方法来打印系数。

点击此处查看代码图片

```
cph.print_summary()
```

| 协变量 | 系数 | exp(系数) | 系数标准误 | 系数95%置信下限 | 系数95%置信上限 | exp(系数)95%置信下限 | exp(系数)95%置信上限 | 比较对象 | z值 | p值 | -log2(p) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| rx | -0.60 | 0.55 | 0.20 | -0.99 | -0.20 | 0.37 | 0.82 | 0.0 | -2.97 | 0.0030 | 8.41 |
| number | 0.22 | 1.24 | 0.05 | 0.13 | 0.31 | 1.13 | 1.36 | 0.0 | 4.68 | 0.0000 | 18.38 |
| size | -0.06 | 0.94 | 0.07 | -0.20 | 0.08 | 0.82 | 1.09 | 0.0 | -0.84 | 0.4002 | 1.24 |
| enum | -0.60 | 0.55 | 0.09 | -0.79 | -0.42 | 0.45 | 0.66 | 0.0 | -6.42 | 0.0000 | 32.80 |

在查看 CPH 模型时，我们主要关注风险比。在表格中，这由结果中的 `exp(coef)` 列表示。接近 1 的值表示生存风险没有变化。0 到 1 之间的值表示风险较小，大于 1 的值表示风险增加。

> **注意**

在癌症研究中，风险比的解释方式有所不同。

- 风险比 > 1 是不良预后因素
- 风险比 < 1 是良好预后因素

也就是说，风险比 < 1 告诉我们可能导致癌症的因素。

### 15.3.1 检验 Cox 模型假设

检验 Cox 模型假设的一种方法是按分层绘制单独的生存曲线。在我们的例子中，分层将是 `rx` 列的值，这意味着我们将为每种治疗类型绘制一条单独的曲线。如果 `log(-log(生存曲线))` 与 `log(time)` 曲线相互交叉（图 15.3），则表明模型需要按该变量进行分层。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_571_0.png)

图 15.3 绘制单独的生存曲线以检验 Cox 模型假设

点击此处查看代码图片

```
rx1 = bladder.loc[bladder['rx'] == 1]
rx2 = bladder.loc[bladder['rx'] == 2]

kmf1 = KaplanMeierFitter()
kmf1.fit(rx1['stop'],
         event_observed=rx1['event'])

kmf2 = KaplanMeierFitter()
kmf2.fit(rx2['stop'],
         event_observed=rx2['event'])

fig, axes = plt.subplots()

# 将两个图放在同一个坐标轴上
kmf1.plot_loglogs(ax=axes)
kmf2.plot_loglogs(ax=axes)
```

点击此处查看代码图片

```
axes.legend(['rx1', 'rx2'])

plt.show()
```

由于这些线相互交叉，因此对我们的分析进行分层是合理的。

点击此处查看代码图片

```
cph_strat = CoxPHFitter()
cph_strat.fit(
    cph_bladder_df,
    duration_col="stop",
    event_col="event",
    strata=["rx"],
)
```

```
cph_strat.print_summary()
```

| 协变量 | 系数 | exp(系数) | 系数标准误 | 系数95%置信下限 | 系数95%置信上限 | exp(系数)95%置信下限 | exp(系数)95%置信上限 | 比较对象 | z值 | p值 | -log2(p) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| number | 0.21 | 1.24 | 0.05 | 0.12 | 0.30 | 1.13 | 1.36 | 0.0 | 4.06 | 0.000 | 17.84 |
| size | -0.05 | 0.95 | 0.07 | -0.19 | 0.08 | 0.82 | 1.09 | 0.0 | -0.77 | 0.444 | 1.19 |
| enum | -0.61 | 0.55 | 0.09 | -0.79 | -0.42 | 0.45 | 0.66 | 0.0 | -6.45 | 0.000 | 33.07 |

## 结论

生存模型衡量的是带有删失的“事件发生时间”。它们通常在健康领域使用，但不必仅限于该领域。如果你能定义某种感兴趣的事件，例如，访问我的网站并购买商品的人，你就可以潜在地使用生存模型。

# 16 模型诊断

构建模型是一门持续的艺术。随着我们开始向模型中添加和移除变量，我们需要一种方法来相互比较模型，以及一种一致的方式来衡量模型性能。我们可以通过多种方式比较模型，本章将描述其中一些方法。

## 16.1 残差

模型的残差比较了模型计算的值与数据中的实际值。让我们在一个住房数据集上拟合一些模型。

点击此处查看代码图片

```
import pandas as pd
housing = pd.read_csv('data/housing_renamed.csv')
print(housing.head())
```

```
  neighborhood type units year_built sq_ft income \n0 FINANCIAL R9-CONDOMINIUM 42 1920.0 36500 1332615 
1 FINANCIAL R4-CONDOMINIUM 78 1985.0 126420 6633257 
2 FINANCIAL RR-CONDOMINIUM 500 NaN 554174 17310000
```

| | | | |
|---|---|---|---|
| 3 | FINANCIAL R4-CONDOMINIUM | 282 | 1930.0 |
| 249076 | 11776313 | | |
| 4 | TRIBECA R4-CONDOMINIUM | 239 | 1985.0 |
| 219495 | 10004582 | | |

| | income_per_sq_ft | expense | expense_per_sq_ft |
|---|---|---|---|
| net_income \ | | | |
| 0 | 36.51 | 342005 | 9.37 |
| 990610 | | | |
| 1 | 52.47 | 1762295 | 13.94 |
| 4870962 | | | |
| 2 | 31.24 | 3543000 | 6.39 |
| 13767000 | | | |
| 3 | 47.28 | 2784670 | 11.18 |
| 8991643 | | | |
| 4 | 45.58 | 2783197 | 12.68 |
| 7221385 | | | |

| | value | value_per_sq_ft | boro |
|---|---|---|---|
| 0 | 7300000 | 200.00 | Manhattan |
| 1 | 30690000 | 242.76 | Manhattan |
| 2 | 90970000 | 164.15 | Manhattan |
| 3 | 67556006 | 271.23 | Manhattan |
| 4 | 54320996 | 247.48 | Manhattan |

我们将从一个包含三个协变量的多元线性回归模型开始。

点击此处查看代码图片

```
import statsmodels
import statsmodels.api as sm
import statsmodels.formula.api as smf
```

house1 = smf.glm(
    "value_per_sq_ft ~ units + sq_ft + boro",
    data=housing
).fit()

print(house1.summary())

广义线性模型回归结果

==============================================================================
==============================================================================
因变量:          value_per_sq_ft   观测值数量:                 2626
模型:                            GLM   残差自由度:                     2619
模型族:                  高斯   模型自由度:                           6
连接函数:                 恒等   尺度:                          1879.5
方法:                           IRLS   对数似然值:                -13621.
日期:                Thu, 01 Sep 2022   偏差:                     4.9224e+06
时间:                        01:55:55   皮尔逊卡方:                  4.92e+06
迭代次数:                     3   伪R方 (CS):            0.7772
协方差类型:            非稳健

==============================================================================
==============================================================================

                          系数    标准误          z      P>|z|      [0.025      0.975]

-----------------------------------------------------------------------------
-----------------------------------------------------------------------------
截距                     43.2909      5.330      8.122     0.000      32.845      53.737
boro[T.Brooklyn]              34.5621      5.535      6.244     0.000      23.714      45.411
boro[T.Manhattan]            130.9924      5.385     24.327    0.000     120.439     141.546
boro[T.Queens]                32.9937      5.663      5.827     0.000      21.895      44.092
boro[T.Staten Island]         -3.6303      9.993     -0.363    0.716     -23.216      15.956
units                         -0.1881      0.022     -8.511    0.000      -0.231      -0.145
sq_ft                          0.0002  2.09e-05     10.079    0.000       0.000       0.000
=============================================================================
=============================================================================

我们可以绘制模型的残差图（图16.1）。我们期望看到的是一个点随机散布的图。如果出现明显的模式，那么我们就需要调查我们的数据和模型，以了解为什么会出现这种模式。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_578_0.png)

图16.1 house1模型的残差

点击此处查看代码图像

```python
import seaborn as sns
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
sns.scatterplot(
    x=house1.fittedvalues,
    y=house1.resid_deviance, ax=ax
)

plt.show()
```

这个残差图令人担忧，因为它包含明显的聚类和分组（残差图本应看起来是随机的）。我们可以根据`boro`变量为图表着色，该变量表示数据适用的纽约行政区（图16.2）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_579_0.png)

**图16.2** 按`boro`着色的house1模型残差

[点击此处查看代码图像](link)

```python
# 获取用于残差图和boro着色的数据
res_df = pd.DataFrame(
    {
        "fittedvalues": house1.fittedvalues, # 获取模型属性
        "resid_deviance": house1.resid_deviance,
        "boro": housing["boro"], # 从数据列获取值
    }
)

# 灰度友好的调色板
color_dict = dict(
    {
        "Manhattan": "#d7191c",
        "Brooklyn": "#fdae61",
        "Queens": "#ffffbf",
        "Bronx": "#abdda4",
        "Staten Island": "#2b83ba",
    }
)

fig, ax = plt.subplots()
fig = sns.scatterplot(
    x="fittedvalues",
    y="resid_deviance",
    data=res_df,
    hue="boro",
    ax=ax,
    palette=color_dict,
    edgecolor='black',
)

plt.show()
```

当我们根据`boro`为点着色时，可以看到聚类在很大程度上受此变量值的影响。

### 16.1.1 Q-Q图

Q-Q图是一种图形技术，用于确定你的数据是否符合参考分布。由于许多模型假设数据是正态分布的，Q-Q图是确保你的数据确实是正态的一种方法（图16.3）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_581_0.png)

**图16.3** `house1`模型的Q-Q图

[点击此处查看代码图像](#)

```python
from scipy import stats

# 复制变量，这样我们就不需要反复输入
resid = house1.resid_deviance.copy()

fig = statsmodels.graphics.gofplots.qqplot(resid,
line='r')
plt.show()
```

我们还可以绘制残差的直方图，以查看我们的数据是否正态（图16.4）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_582_0.png)

**图16.4 house1模型残差的直方图**

点击此处查看代码图像

```python
resid_std = stats.zscore(resid)

fig, ax = plt.subplots()
sns.histplot(resid_std, ax=ax)
plt.show()
```

如果Q-Q图上的点落在红线上，这意味着我们的数据符合参考分布。如果点不在这条线上，那么我们可以做的一件事是对数据应用变换。表16.1显示了可以对数据执行哪些变换。如果Q-Q图上的点相对于红色参考线是凸的，那么你可以将数据向表格顶部方向变换。如果Q-Q图上的点相对于红色参考线是凹的，那么你可以将数据向表格底部方向变换。

表16.1 变换

| $x^p$ | 等价形式 | 描述 |
| :--- | :--- | :--- |
| $x^2$ | $x^2$ | 平方 |
| $x^1$ | $x$ | |
| $x^{\frac{1}{2}}$ | $\sqrt{x}$ | 平方根 |
| $\log x$ | $\log(x)$ | 对数 |
| $x^{-\frac{1}{2}}$ | $\frac{1}{\sqrt{x}}$ | 平方根的倒数 |
| $x^{-1}$ | $\frac{1}{x}$ | 倒数 |
| $x^{-2}$ | $\frac{1}{x^2}$ | 平方的倒数 |

## 16.2 比较多个模型

既然我们知道了如何评估单个模型，我们需要一种方法来比较多个模型，以便我们可以选择“最佳”模型。

### 16.2.1 使用线性模型

我们首先拟合五个模型。请注意，其中一些模型使用`+`运算符将协变量添加到模型中，而其他模型则使用`*`运算符。为了在模型中指定交互作用，我们使用`*`运算符。也就是说，相互作用的变量的行为方式*不是*相互独立的，而是它们的值相互影响，而不仅仅是简单的相加。

> **注意**

如果原始住房数据集有一个名为`"class"`的列，这将导致错误，因为`"class"`是Python关键字。因此，该列被重命名为`"type"`。

点击此处查看代码图像

```python
f1 = 'value_per_sq_ft ~ units + sq_ft + boro'
f2 = 'value_per_sq_ft ~ units *  sq_ft + boro'
f3 = 'value_per_sq_ft ~ units + sq_ft * boro + type'
f4 = 'value_per_sq_ft ~ units + sq_ft * boro + sq_ft * type'
f5 = 'value_per_sq_ft ~ boro + type'

house1 = smf.ols(f1, data=housing).fit()
house2 = smf.ols(f2, data=housing).fit()
house3 = smf.ols(f3, data=housing).fit()
house4 = smf.ols(f4, data=housing).fit()
house5 = smf.ols(f5, data=housing).fit()
```

对于所有模型，我们可以收集所有系数及其关联的模型。

点击此处查看代码图像

```python
mod_results = (
    pd.concat(
        [
            house1.params,
            house2.params,
            house3.params,
            house4.params,
            house5.params,
        ],
        axis=1,
    )
    .rename(columns=lambda x: "house" + str(x + 1))
    .reset_index()
    .rename(columns={"index": "param"})
    .melt(id_vars="param", var_name="model",
          value_name="estimate")
)

print(mod_results)
```

```
param    model
estimate
0         Intercept  house1
43.290863
1  boro[T.Brooklyn]  house1
34.562150
2  boro[T.Manhattan]  house1
130.992363
3     boro[T.Queens]  house1
32.993674
4  boro[T.Staten Island]  house1
-3.630251
..              ...     ...
...
85  sq_ft:boro[T.Queens]  house5
NaN
86  sq_ft:boro[T.Staten Island]  house5
```

由于查看一长列数值并不十分有用，我们可以绘制系数图，以便快速了解模型之间参数估计的相对关系（图16.5）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_586_0.png)

图16.5 house1至house5模型的系数

点击此处查看代码图片

```python
color_dict = dict(
    {
        "house1": "#d7191c",
        "house2": "#fdae61",
        "house3": "#ffffbf",
        "house4": "#abdda4",
        "house5": "#2b83ba",
    }
)
```

点击此处查看代码图片

```python
fig, ax = plt.subplots()
ax = sns.pointplot(
    x="estimate",
    y="param",
    hue="model",
    data=mod_results,
    dodge=True, # jitter the points
    join=False, # don't connect the points
    palette=color_dict
)

plt.tight_layout()
plt.show()
```

既然我们已经有了线性模型，就可以使用方差分析（ANOVA）方法来比较它们。ANOVA会给出残差平方和（RSS），这是我们衡量模型性能的一种方式（值越低越好）。

点击此处查看代码图片

```python
model_names = ["house1", "house2", "house3",
"house4", "house5"]
house_anova = statsmodels.stats.anova.anova_lm(
    house1, house2, house3, house4, house5
)

house_anova.index = model_names

print(house_anova)
```

点击此处查看代码图片

| | df_resid | ssr | df_diff | ss_diff | F |
|---|---|---|---|---|---|
| house1 | 2619.0 | 4.922389e+06 | 0.0 | NaN | NaN |
| house2 | 2618.0 | 4.884872e+06 | 1.0 | 37517.437605 | 20.039049 |
| house3 | 2612.0 | 4.619926e+06 | 6.0 | 264945.539994 | 23.585728 |
| house4 | 2609.0 | 4.576671e+06 | 3.0 | 43255.441192 | 7.701289 |
| house5 | 2618.0 | 4.901463e+06 | -9.0 | -324791.847907 | 19.275539 |

| | Pr(>F) |
|---|---|
| house1 | NaN |
| house2 | 7.912333e-06 |
| house3 | 2.754431e-27 |
| house4 | 4.025581e-05 |
| house5 | NaN |

另一种计算模型性能的方法是使用赤池信息准则（AIC）和贝叶斯信息准则（BIC）。这些方法会对添加到模型中的每个特征施加惩罚（AIC和BIC值越低越好）。因此，我们应该努力在性能和简约性之间取得平衡。

点击此处查看代码图片

```python
house_models = [house1, house2, house3, house4, house5]

abic = pd.DataFrame(
    {
        "model": model_names,
        "aic": [mod.aic for mod in house_models],
        "bic": [mod.bic for mod in house_models],
    }
)

print(abic.sort_values(by=["aic", "bic"]))
```

```
model          aic          bic
3  house4  27084.800043  27184.644733
2  house3  27103.502577  27185.727615
1  house2  27237.939618  27284.925354
4  house5  27246.843392  27293.829128
0  house1  27256.031113  27297.143632
```

## 16.2.2 使用GLM模型

我们可以对广义线性模型（GLMs）执行相同的计算和模型诊断。我们可以使用模型的偏差来进行模型比较：

点击此处查看代码图片

```python
def deviance_table( *models):
    """Create a table of model diagnostics from
model objects"""
    return pd.DataFrame(
        {
            "df_residuals": [mod.df_resid for mod in
models],
            "resid_stddev": [mod.deviance for mod in
models],
            "df": [mod.df_model for mod in models],
            "deviance": [mod.deviance for mod in
models],
        }
    )
```

点击此处查看代码图片

```python
f1 = 'value_per_sq_ft ~ units + sq_ft + boro'
f2 = 'value_per_sq_ft ~ units * sq_ft + boro'
f3 = 'value_per_sq_ft ~ units + sq_ft * boro +
type'
f4 = 'value_per_sq_ft ~ units + sq_ft * boro +
sq_ft * type'
f5 = 'value_per_sq_ft ~ boro + type'

glm1 = smf.glm(f1, data=housing).fit()
glm2 = smf.glm(f2, data=housing).fit()
glm3 = smf.glm(f3, data=housing).fit()
glm4 = smf.glm(f4, data=housing).fit()
glm5 = smf.glm(f5, data=housing).fit()

glm_anova = deviance_table(glm1, glm2, glm3,
glm4, glm5)
print(glm_anova)
```

| df_residuals | resid_stddev | df | deviance |
|---|---|---|---|
| 0 | 2619 | 4.922389e+06 | 6 | 4.922389e+06 |
| 1 | 2618 | 4.884872e+06 | 7 | 4.884872e+06 |
| 2 | 2612 | 4.619926e+06 | 13 | 4.619926e+06 |
| 3 | 2609 | 4.576671e+06 | 16 | 4.576671e+06 |
| 4 | 2618 | 4.901463e+06 | 7 | 4.901463e+06 |

我们可以在逻辑回归中执行相同的计算。

点击此处查看代码图片

```python
# create a binary variable
housing["high"] = (housing["value_per_sq_ft"] >= 150).astype(int)

print(housing["high"].value_counts())
```

```
0       1619
1       1007
Name: high, dtype: int64
```

```python
# create and fit our logistic regression using GLM

f1 = "high ~ units + sq_ft + boro"
f2 = "high ~ units * sq_ft + boro"
f3 = "high ~ units + sq_ft * boro + type"
f4 = "high ~ units + sq_ft * boro + sq_ft * type"
f5 = "high ~ boro + type"
```

点击此处查看代码图片

```python
logistic = statsmodels.genmod.families.family.Binomial(
    link=statsmodels.genmod.families.links.Logit()
)

glm1 = smf.glm(f1, data=housing,
    family=logistic).fit()
glm2 = smf.glm(f2, data=housing,
    family=logistic).fit()
glm3 = smf.glm(f3, data=housing,
    family=logistic).fit()
glm4 = smf.glm(f4, data=housing,
    family=logistic).fit()
glm5 = smf.glm(f5, data=housing,
    family=logistic).fit()

# show the deviances from our GLM models
print(deviance_table(glm1, glm2, glm3, glm4,
    glm5))
```

| df_residuals | resid_stddev | df | deviance |
|---|---|---|---|
| 0 | 2619 | 1695.631547 | 6 | 1695.631547 |
| 1 | 2618 | 1686.126740 | 7 | 1686.126740 |
| 2 | 2612 | 1636.492830 | 13 | 1636.492830 |
| 3 | 2609 | 1619.431515 | 16 | 1619.431515 |
| 4 | 2618 | 1666.615696 | 7 | 1666.615696 |

最后，我们可以创建一个AIC和BIC值的表格。

点击此处查看代码图片

```python
mods = [glm1, glm2, glm3, glm4, glm5]

abic_glm = pd.DataFrame(
    {
        "model": model_names,
        "aic": [mod.aic for mod in house_models],
        "bic": [mod.bic for mod in house_models],
    }
)

print(abic_glm.sort_values(by=["aic", "bic"]))
```

| model | aic | bic |
|---|---|---|
| 3 house4 | 27084.800043 | 27184.644733 |
| 2 house3 | 27103.502577 | 27185.727615 |
| 1 house2 | 27237.939618 | 27284.925354 |
| 4 house5 | 27246.843392 | 27293.829128 |
| 0 house1 | 27256.031113 | 27297.143632 |

综合所有这些指标，我们可以说模型4目前表现最佳。

## 16.3 k折交叉验证

交叉验证是另一种比较模型的技术。其主要优点之一是它可以评估模型在新数据上的表现。它通过将数据划分为k个部分来实现这一点。它将其中一个部分留作“测试”集，然后在剩余的k-1个部分（即“训练”集）上拟合模型。然后，将拟合好的模型应用于“测试”集，并计算误差率。此过程会重复进行，直到所有k个部分都曾被用作“测试”集。模型的最终误差是所有模型误差的某种平均值。

交叉验证可以通过多种不同的方式进行。刚才描述的方法称为“k折交叉验证”。执行交叉验证的其他方式包括“留一法交叉验证”，其中训练数据由除一个被指定为测试集的观测值之外的所有数据组成。
这里，我们将数据划分为$k - 1$个测试和训练数据集。

点击此处查看代码图片

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

print(housing.columns)
```

```
Index(['neighborhood', 'type', 'units',
       'year_built', 'sq_ft',
       'income', 'income_per_sq_ft', 'expense',
       'expense_per_sq_ft',
       'net_income', 'value', 'value_per_sq_ft',
       'boro', 'high'],
      dtype='object')
```

```python
# get training and test data
X_train, X_test, y_train, y_test = train_test_split(
    pd.get_dummies(
        housing[["units", "sq_ft", "boro"]],
        drop_first=True
    ),
    housing["value_per_sq_ft"],
    test_size=0.20,
    random_state=42,
)
```

> **警告**

在查阅 scikit-learn 教程和文档时，请注意字母 X 的大小写。这是一个源自统计学和数学中矩阵表示法的惯例。

我们可以使用测试数据获得一个分数，该分数表明我们的模型表现如何。

点击此处查看代码图片

```
lr = LinearRegression().fit(X_train, y_train)
print(lr.score(X_test, y_test))
```

0.6137125285030868

由于 `sklearn` 严重依赖 `numpy` 的 ndarray，`patsy` 库允许你像 `statsmodels` 中的公式 API 一样指定一个公式，并且它返回一个合适的 `numpy` 数组，你可以在 `sklearn` 中使用。

以下是与之前相同的代码，但使用了 `patsy` 库中的 `dmatrices` 函数。

点击此处查看代码图片

```
from patsy import dmatrices

y, X = dmatrices(
    "value_per_sq_ft ~ units + sq_ft + boro",
    housing,
    return_type="dataframe",
)
X_train, X_test, y_train, y_test = \
train_test_split(
    X, y, test_size=0.20, random_state=42
)
lr = LinearRegression().fit(X_train, y_train)
print(lr.score(X_test, y_test))
```

0.6137125285030818

要执行 $k$-折交叉验证，我们需要从 `sklearn` 导入此函数。

点击此处查看代码图片

```
from sklearn.model_selection import KFold, cross_val_score

# 获取一个新的 housing 数据集
housing = pd.read_csv('data/housing_renamed.csv')
```

现在我们需要指定想要多少折。这个数字取决于你有多少行数据。如果你的数据不包含太多观测值，你可以选择较小的 $k$（例如 2）。否则，5 到 10 之间的 $k$ 值相当常见。然而，请记住，较高的 $k$ 值带来的权衡是更多的计算时间。

点击此处查看代码图片

```
kf = KFold(n_splits=5)

y, X = dmatrices('value_per_sq_ft ~ units + sq_ft + boro', housing)
```

接下来，我们可以在每一折上训练和测试我们的模型。

点击此处查看代码图片

```
coefs = []
scores = []
for train, test in kf.split(X):
    X_train, X_test = X[train], X[test]
    y_train, y_test = y[train], y[test]
    lr = LinearRegression().fit(X_train, y_train)
    coefs.append(pd.DataFrame(lr.coef_))
    scores.append(lr.score(X_test, y_test))
```

我们也可以查看结果。

点击此处查看代码图片

```
coefs_df = pd.concat(coefs)
coefs_df.columns = X.design_info.column_names
print(coefs_df)
```

点击此处查看代码图片

```
          Intercept  boro[T.Brooklyn]  boro[T.Manhattan]  boro[T.Queens]  \
0          0.000000         33.369037         129.904011       32.103100   
1          0.000000         32.889925         116.957385       31.295956   
2          0.000000         30.975560         141.859327       32.043449   
3          0.000000         41.449196         130.779013       33.050968   
4          0.000000        -38.511915          56.069855      -17.557939   

   boro[T.Staten Island]     units    sq_ft  
0           -4.381085e+00 -0.205890  0.000220
0    -4.919232e+00  -0.146180  0.000155
0    -4.379916e+00  -0.179671  0.000194
0    -3.430209e+00  -0.207904  0.000232
0     3.552714e-15  -0.145829  0.000202
```

我们可以使用 `.apply()` 和 `np.mean()` 函数查看所有折的平均系数。

点击此处查看代码图片

```
import numpy as np
print(coefs_df.apply(np.mean))
```

```
Intercept                    0.000000
boro[T.Brooklyn]            20.034361
boro[T.Manhattan]          115.113918
boro[T.Queens]              22.187107
boro[T.Staten Island]       -3.422088
units                       -0.177095
sq_ft                        0.000201
dtype: float64
```

我们也可以查看我们的分数。每个模型都有一个默认的评分方法。例如，`LinearRegression()` 使用 $R^2$（决定系数）回归评分函数。¹

点击此处查看代码图片

```
print(scores)
```

```
[0.02731416291043942, -0.5538362212110504,
-0.1563637168806138,
-0.3234202061929452, -1.6929655586752923]
```

我们也可以使用 `cross_val_scores`（用于交叉验证分数）来计算我们的分数。

点击此处查看代码图片

```
# 使用 cross_val_scores 计算 CV 分数
model = LinearRegression()
scores = cross_val_score(model, X, y, cv=5)
print(scores)
```

```
[ 0.02731416 -0.55383622 -0.15636372 -0.32342021 -1.69296556]
```

1. Scikit-learn $R^2$ 评分：https://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html

当我们比较多个模型时，我们比较的是分数的平均值。

点击此处查看代码图片

```
print(scores.mean())
```

-0.5398543080098925

现在我们将使用 $k$-折交叉验证重新拟合所有模型。

点击此处查看代码图片

```
# 创建预测变量和响应变量矩阵
y1, X1 = dmatrices(
    "value_per_sq_ft ~ units + sq_ft + boro",
    housing)

y2, X2 = dmatrices("value_per_sq_ft ~ units*sq_ft + boro", housing)

y3, X3 = dmatrices(
    "value_per_sq_ft ~ units + sq_ft*boro + type",
    housing
)

y4, X4 = dmatrices(
    "value_per_sq_ft ~ units + sq_ft*boro + sq_ft*type", housing
)

y5, X5 = dmatrices("value_per_sq_ft ~ boro + type", housing)

# 拟合我们的模型
model = LinearRegression()

scores1 = cross_val_score(model, X1, y1, cv=5)
scores2 = cross_val_score(model, X2, y2, cv=5)
scores3 = cross_val_score(model, X3, y3, cv=5)
scores4 = cross_val_score(model, X4, y4, cv=5)
scores5 = cross_val_score(model, X5, y5, cv=5)
```

现在我们可以查看我们的交叉验证分数。

点击此处查看代码图片

```
scores_df = pd.DataFrame(
    [scores1, scores2, scores3, scores4, scores5]
)

print(scores_df.apply(np.mean, axis=1))
```

```
0    -5.398543e-01
1    -1.088184e+00
2    -8.668885e+25
3    -7.634198e+25
4    -3.172546e+25
dtype: float64
```

我们再次看到，模型 4 的表现最好。

## 结论

当我们处理模型时，衡量其性能非常重要。使用 ANOVA（方差分析）来评估线性模型，查看 GLM（广义线性模型）模型的偏差，以及使用交叉验证，都是我们在尝试选择最佳模型时衡量误差和性能的方法。

## 17 正则化

在第 16 章中，我们考虑了衡量模型性能的各种方法。第 16.3 节描述了 k-折交叉验证，这是一种试图通过查看模型在测试数据上的预测情况来衡量模型性能的技术。本章探讨正则化，这是一种提高测试数据性能的技术。具体来说，这种方法旨在防止过拟合。

### 17.1 为什么要正则化？

让我们从线性回归的基本情况开始。我们将使用 ACS 数据。

点击此处查看代码图片

```
import pandas as pd
acs = pd.read_csv('data/acs_ny.csv')
print(acs.columns)
```

```
Index(['Acres', 'FamilyIncome', 'FamilyType',
       'NumBedrooms',
       'NumChildren', 'NumPeople', 'NumRooms',
       'NumUnits',
       'NumVehicles', 'NumWorkers', 'OwnRent',
       'YearBuilt',
       'HouseCosts', 'ElectricBill', 'FoodStamp',
       'HeatingFuel',
       'Insurance', 'Language'],
dtype='object')
```

现在，让我们使用 patsy 创建我们的设计矩阵。

点击此处查看代码图片

```
from patsy import dmatrices

# 在 Python 中，连续的字符串会被连接在一起
response, predictors = dmatrices(
    "FamilyIncome ~ NumBedrooms + NumChildren + NumPeople + "
    "NumRooms + NumUnits + NumVehicles + NumWorkers + OwnRent + "
    "YearBuilt + ElectricBill + FoodStamp + HeatingFuel + "
    "Insurance + Language",
    data=acs,
)
```

创建了预测变量和响应变量矩阵后，我们可以使用 sklearn 将数据分割为训练集和测试集。

点击此处查看代码图片

```
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    predictors, response, random_state=0
)
```

现在，让我们拟合我们的线性模型。这里我们对数据进行标准化，以便在使用正则化技术时可以比较我们的系数。

点击此处查看代码图片

```
from sklearn.linear_model import LinearRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

lr = make_pipeline(
    StandardScaler(with_mean=False),
    LinearRegression()
)

lr = lr.fit(X_train, y_train)
print(lr)
```

```
Pipeline(steps=[('standardscaler', StandardScaler(with_mean=False)),
                ('linearregression', LinearRegression())])
```

```
model_coefs = pd.DataFrame(
    data=list(
        zip(
            predictors.design_info.column_names,
            lr.named_steps["linearregression"].coef_[0],
        )
    ),
    columns=["variable", "coef_lr"],
)
```

print(model_coefs)

| 变量 | 线性回归系数 |
| :--- | :--- |
| 0 | 截距 | 2.697159e-13 |
| 1 | 单元数量[类型=单户连排] | 9.661755e+03 |
| 2 | 单元数量[类型=单户独立] | 8.345408e+03 |
| 3 | 自有/租赁[类型=完全拥有] | 2.382740e+03 |
| 4 | 自有/租赁[类型=租赁] | 2.260806e+03 |
| ... | ... | ... |
| 34 | 房间数量 | 1.340575e+04 |
| 35 | 车辆数量 | 7.228920e+03 |
| 36 | 工作人数 | 1.877535e+04 |
| 37 | 电费 | 1.000008e+04 |
| 38 | 保险费 | 3.072892e+04 |

[39 行 x 2 列]

现在，我们可以查看模型的得分。

点击此处查看代码图片

```python
# 在_训练_数据上的得分
print(lr.score(X_train, y_train))
```

0.2726140465638568

```python
# 在_测试_数据上的得分
print(lr.score(X_test, y_test))
```

0.26976979568488013

在这个特定案例中，我们的模型表现不佳。在另一种可能的情况中，我们可能会得到一个高的训练得分和一个低的测试得分——这是过拟合的迹象。正则化通过约束系数和变量来解决这个过拟合问题。这会导致我们数据的系数变小。在LASSO（最小绝对收缩和选择算子）回归的情况下，一些系数实际上可以被丢弃（即变为0），而在岭回归中，系数会趋近于0，但永远不会被丢弃。

## 17.2 LASSO回归

第一种正则化技术称为LASSO，它代表最小绝对收缩和选择算子。它也被称为带有L1正则化的回归。

我们将拟合与线性回归中相同的模型。

点击此处查看代码图片

```python
from sklearn.linear_model import Lasso

lasso = make_pipeline(
    StandardScaler(with_mean=False),
    Lasso(max_iter=10000, random_state=42),
)

lasso = lasso.fit(X_test, y_test)
print(lasso)
```

```
Pipeline(steps=[('standardscaler', StandardScaler(with_mean=False)), ('lasso', Lasso(max_iter=10000, random_state=42))])
```

现在，让我们获取一个系数数据框，并将其与我们的线性回归结果合并。

点击此处查看代码图片

```python
coefs_lasso = pd.DataFrame(
    data=list(
        zip(
            predictors.design_info.column_names,
            lasso.named_steps["lasso"].coef_.tolist(),
        )
    ),
    columns=["variable", "coef_lasso"],
)
```

点击此处查看代码图片

```python
model_coefs = pd.merge(model_coefs, coefs_lasso,
                       on='variable')
print(model_coefs)
```

| 变量 | 线性回归系数 | LASSO系数 |
| :--- | :--- | :--- |
| 截距 | 2.697159e-13 | 0.000000 |
| 单元数量[类型=单户连排] | 9.661755e+03 | 7765.482025 |
| 单元数量[类型=单户独立] | 8.345408e+03 | 7512.067593 |
| 自有/租赁[类型=完全拥有] | 2.382740e+03 | 2431.710977 |
| 自有/租赁[类型=租赁] | 2.260806e+03 | 604.186925 |
| ... | ... | ... |
| 房间数量 | 1.340575e+04 | 10940.150208 |
| 车辆数量 | 7.228920e+03 | 7724.681161 |
| 工作人数 | 1.877535e+04 | 16911.035390 |
| 电费 | 1.000008e+04 | 9516.123582 |
| 保险费 | 3.072892e+04 | 32155.544169 |

[39 行 x 3 列]

请注意，系数现在比原始线性回归值要小。此外，一些系数现在为0。
最后，让我们看看训练和测试数据的得分。

点击此处查看代码图片

```python
print(lasso.score(X_train, y_train))
```

0.2669751487716776

```python
print(lasso.score(X_test, y_test))
```

0.2752627973740016

这里差异不大，但你可以看到测试结果现在比训练结果更好。也就是说，使用新的、未见过的数据进行预测时有所改善。

## 17.3 岭回归

现在让我们看看另一种正则化技术，岭回归。它也被称为带有L2正则化的回归。
大部分代码将与之前方法中看到的非常相似。我们将在训练数据上拟合模型，并将结果与我们持续更新的结果数据框合并。

点击此处查看代码图片

```python
from sklearn.linear_model import Ridge

ridge = make_pipeline(
    StandardScaler(with_mean=False),
    Ridge(random_state=42)
)

ridge = ridge.fit(X_train, y_train)
print(ridge)
```

```
Pipeline(steps=[('standardscaler',
                 StandardScaler(with_mean=False)),
                ('ridge',
                 Ridge(random_state=42))])
```

```python
coefs_ridge = pd.DataFrame(
    data=list(
        zip(
            predictors.design_info.column_names,
            ridge.named_steps["ridge"].coef_.tolist()[0],
        )
    ),
    columns=["variable", "coef_ridge"],
)

model_coefs = pd.merge(model_coefs, coefs_ridge,
                       on="variable")
print(model_coefs)
```

| 变量 | 线性回归系数 | LASSO系数 | 岭回归系数 |
| :--- | :--- | :--- | :--- |
| 0 | 截距 | 2.697159e-13 | 0.000000 | 0.000000 |
| 1 | 单元数量[类型=单户连排] | 9.661755e+03 | 7765.482025 | 9659.413514 |
| 2 | 单元数量[类型=单户独立] | 8.345408e+03 | 7512.067593 | 8342.247690 |
| 3 | 自有/租赁[类型=完全拥有] | 2.382740e+03 | 2431.710977 | 2381.429615 |
| 4 | 自有/租赁[类型=租赁] | 2.260806e+03 | 604.186925 | 2259.526329 |
| .. | ... | ... | ... | ... |
| 34 | 房间数量 | 1.340575e+04 | 10940.150208 | 13405.409584 |
| 35 | 车辆数量 | 7.228920e+03 | 7724.681161 | 7228.542922 |
| 36 | 工作人数 | 1.877535e+04 | 16911.035390 | 18773.079462 |
| 37 | 电费 | 1.000008e+04 | 9516.123582 | 10000.853603 |
| 38 | 保险费 | 3.072892e+04 | 32155.544169 | 30727.230542 |

[39 行 x 4 列]

## 17.4 弹性网络

弹性网络是一种结合了岭回归和LASSO回归技术的正则化技术。

点击此处查看代码图片

```python
from sklearn.linear_model import ElasticNet

en = ElasticNet(random_state=42).fit(X_train,
    y_train)

coefs_en = pd.DataFrame(
    list(zip(predictors.design_info.column_names,
        en.coef_)),
    columns=["variable", "coef_en"],
)

model_coefs = pd.merge(model_coefs, coefs_en,
    on="variable")
print(model_coefs)
```

| 变量 | 线性回归系数 | LASSO系数 | 岭回归系数 | 弹性网络系数 |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 截距 | 2.697159e-13 | 0.000000 | 0.000000 | 0.000000 |
| 1 | 单元数量[类型=单户连排] | 9.661755e+03 | 7765.482025 | 9659.413514 | 1342.291706 |
| 2 | 单元数量[类型=单户独立] | 8.345408e+03 | 7512.067593 | 8342.247690 | 168.728479 |
| 3 | 自有/租赁[类型=完全拥有] | 2.382740e+03 | 2431.710977 | 2381.429615 | 445.533238 |
| 4 | 自有/租赁[类型=租赁] | 2.260806e+03 | 604.186925 | 2259.526329 | -600.673747 |
| .. | ... | ... | ... | ... | ... |
| 34 | 房间数量 | 1.340575e+04 | 10940.150208 | 13405.409584 | 5685.101939 |
| 35 | 车辆数量 | 7.228920e+03 | 7724.681161 | 7228.542922 | 6059.776166 |
| 36 | 工作人数 | 1.877535e+04 | 16911.035390 | 18773.079462 | 12247.547800 |
| 37 | 电费 | 1.000008e+04 | 9516.123582 | 10000.853603 | 97.566664 |
| 38 | 保险费 | 3.072892e+04 | 32155.544169 | 30727.230542 | 32.484207 |

[39 行 x 5 列]

`ElasticNet`对象有两个参数，`alpha`和`l1_ratio`，它们允许你控制模型的行为。`l1_ratio`参数特别控制使用多少L2或L1惩罚。如果`l1_ratio = 0`，那么模型的行为将如岭回归所述。如果`l1_ratio = 1`，那么模型的行为将如LASSO回归所述。任何介于两者之间的值都将给出岭回归和LASSO回归结果的某种组合。

由于LASSO回归可以将系数归零，让我们看看系数在LASSO已将其变为0的变量上的比较情况。

点击此处查看代码图片

```python
print(model_coefs.loc[model_coefs["coef_lasso"] == 0])
```

| 变量 | 线性回归系数 | LASSO系数 | 岭回归系数 | 弹性网络系数 |
| :--- | :--- | :--- | :--- | :--- |
| 截距 | 2.697159e-13 | 0.0 | 0.000000 | 0.000000 |
| 取暖燃料[类型=太阳能] | 1.442204e+02 | 0.0 | 142.354045 | 0.994142 |

## 17.5 交叉验证

交叉验证（首次在第16.3节中描述）是拟合模型时常用的一种技术。它在本章开头被提及，作为引入正则化的过渡，但它也是一种选择最优模型的方法。

正则化的参数。由于用户必须调整某些参数（也称为超参数），可以使用交叉验证来尝试这些超参数的各种组合，以选择“最佳”模型。`ElasticNet`对象有一个类似的功能，称为`ElasticNetCV`，它可以使用各种超参数值迭代地拟合弹性网络。¹

1. ElasticNetCV文档：[https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.ElasticNetCV.html](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.ElasticNetCV.html)

点击此处查看代码图像

```
from sklearn.linear_model import ElasticNetCV

en_cv = ElasticNetCV(cv=5, random_state=42).fit(
    X_train, y_train.ravel() # ravel is to remove the 1d warning
)

coefs_en_cv = pd.DataFrame(
    list(zip(predictors.design_info.column_names,
             en_cv.coef_)),
    columns=["variable", "coef_en_cv"],
)

model_coefs = pd.merge(model_coefs, coefs_en_cv,
                       on="variable")
print(model_coefs)
```

点击此处查看代码图像

```
variable coef_lr coef_lasso coef_ridge coef_en coef_en_cv
0                       Intercept  2.697159e-13  0.000000  0.000000  0.000000  0.000000
1   NumUnits[T.Single attached]  9.661755e+03  7765.482025  9659.413514  1342.291706  -0.000000
2   NumUnits[T.Single detached]  8.345408e+03  7512.067593  8342.247690  168.728479  0.000000
3            OwnRent[T.Outright]  2.382740e+03  2431.710977  2381.429615  445.533238  0.000000
4              OwnRent[T.Rented]  2.260806e+03  604.186925  2259.526329  -600.673747  -0.000000
..                            ...            ...         ...         ...         ...
34                       NumRooms  1.340575e+04  10940.150208  13405.409584  5685.101939  0.028443
35                    NumVehicles  7.228920e+03  7724.681161  7228.542922  6059.776166  0.000000
36                    NumWorkers  1.877535e+04  16911.035390  18773.079462  12247.547800  0.000000
37                   ElectricBill  1.000008e+04  9516.123582  10000.853603  97.566664  26.166320
38                     Insurance  3.072892e+04  32155.544169  30727.230542  32.484207  38.561748

[39 rows x 6 columns]
```

让我们比较一下哪些系数被转换为0。

点击此处查看代码图像

```
print(model_coefs.loc[model_coefs["coef_en_cv"] == 0])
```

| variable | coef_lr | coef_lasso |
| :--- | :--- | :--- |
| Intercept | 2.697159e-13 | 0.000000 |
| NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 |
| NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 |
| OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 |
| OwnRent[T.Rented] | 2.260806e+03 | 604.186925 |
| ... | ... | ... |
| NumBedrooms | 3.755708e+03 | 4447.892458 |
| NumChildren | 9.524915e+03 | 6905.672216 |
| NumPeople | -1.153672e+04 | -8777.265840 |
| NumVehicles | 7.228920e+03 | 7724.681161 |
| NumWorkers | 1.877535e+04 | 16911.035390 |

| | coef_ridge | coef_en | coef_en_cv |
|---|---|---|---|
| 0 | 0.000000 | 0.000000 | 0.0 |
| 1 | 9659.413514 | 1342.291706 | -0.0 |
| 2 | 8342.247690 | 168.728479 | 0.0 |
| 3 | 2381.429615 | 445.533238 | 0.0 |
| 4 | 2259.526329 | -600.673747 | -0.0 |
| .. | ... | ... | ... |
| 31 | 3755.521256 | 2073.910045 | 0.0 |
| 32 | 9521.180875 | 2498.719581 | 0.0 |
| 33 | -11533.098634 | -2562.412933 | 0.0 |
| 35 | 7228.542922 | 6059.776166 | 0.0 |
| 36 | 18773.079462 | 12247.547800 | 0.0 |

[36 rows x 6 columns]

## 结论

正则化是一种用于防止数据过拟合的技术。它通过对添加到模型中的每个特征施加某种惩罚来实现这一目标。最终结果要么从模型中删除变量，要么减小模型的系数。这两种技术都试图不那么精确地拟合训练数据，但希望用未见过的数据提供更好的预测。这些技术可以结合使用（如在弹性网络中所见），也可以通过交叉验证进行迭代和改进。

# 18
## 聚类

机器学习方法通常可以分为两大类模型：监督学习和无监督学习。到目前为止，我们一直在处理监督学习模型，因为我们使用目标$y$或响应变量来训练模型。换句话说，在我们模型的训练数据中，我们知道“正确”的答案。无监督模型是“正确”答案未知的建模技术。其中许多方法涉及聚类，主要的两种方法是$k$-均值聚类和层次聚类。

## 18.1 $k$-均值

称为$k$-均值的技术首先通过选择数据中存在多少个簇，$k$，来工作。该算法在数据中随机选择$k$个点，并计算每个数据点到最初选择的$k$个点的距离。最接近每个$k$簇的点被分配到同一个簇组。然后，每个簇的中心被指定为新的簇质心。然后重复该过程，计算每个点到每个簇质心的距离，分配到一个簇，并选择一个新的质心。重复此算法直到收敛发生。

关于$k$-均值如何工作的优秀可视化¹和解释²可以在互联网上找到。我们将使用关于葡萄酒的数据作为$k$-均值示例。

1. 可视化$k$-均值：http://shabal.in/visuals.html
2. $k$-均值的可视化和解释：https://www.naftaliharris.com/blog/visualizing-k-means-clustering/

点击此处查看代码图像

```
import pandas as pd
wine = pd.read_csv('data/wine.csv')
```

我们将删除`Cultivar`列，因为它与我们数据中的实际簇相关性太强。

点击此处查看代码图像

```
wine = wine.drop('Cultivar', axis=1)

# note that the data values are all numeric
print(wine.columns)
```

点击此处查看代码图像

```
Index(['Alcohol', 'Malic acid', 'Ash', 'Alcalinity of ash',
       'Magnesium', 'Total phenols', 'Flavanoids',
       'Nonflavanoid phenols', 'Proanthocyanins', 'Color intensity',
       'Hue', 'OD280/OD315 of diluted wines', 'Proline'],
      dtype='object')
```

```
print(wine.head())
```

```
   Alcohol  Malic acid   Ash  Alcalinity of ash  Magnesium
0    14.23        1.71  2.43               15.6        127
1    13.20        1.78  2.14               11.2        100
2    13.16        2.36  2.67               18.6        101
3    14.37        1.95  2.50               16.8        113
4    13.24        2.59  2.87               21.0        118
```

```
   Total phenols  Flavanoids  Nonflavanoid phenols  Proanthocyanins
0           2.80        3.06                  0.28             2.29
1           2.65        2.76                  0.26             1.28
2           2.80        3.24                  0.30             2.81
3           3.85        3.49                  0.24             2.18
4           2.80        2.69                  0.39             1.82
```

```
   Color intensity   Hue  OD280/OD315 of diluted wines  Proline
0             5.64  1.04                          3.92     1065
1             4.38  1.05                          3.40     1050
2             5.68  1.03                          3.17     1185
3             7.80  0.86                          3.45     1480
4             4.32  1.04                          2.93      735
```

sklearn有一个k-means算法的实现，称为KMeans。这里我们将设置k=3，并使用数据集中的所有数据。我们将创建k=3个簇，随机种子为42。您可以选择省略random_state参数或使用不同的值；42将确保您的结果与书中打印的结果相同。

点击此处查看代码图像

```
from sklearn.cluster import KMeans
kmeans = KMeans(n_clusters=3,
random_state=42).fit(wine.values)
```

这是我们的kmeans对象。

点击此处查看代码图像

```
print(kmeans)
```

```
KMeans(n_clusters=3, random_state=42)
```

我们可以看到，由于我们指定了三个簇，因此只有三个唯一的标签。

点击此处查看代码图像

```
import numpy as np
print(np.unique(kmeans.labels_,
return_counts=True))
```

最后，我们可以可视化我们的聚类结果。由于人类只能可视化三维以内的事物，我们需要对数据进行降维。我们的葡萄酒数据集有13列，我们需要将其降至三维，以便理解数据。此外，由于我们试图在书籍（一种非交互式媒介）中绘制散点图，如果可能，我们应该将维度降至二维。

### 18.1.1 使用PCA进行降维

主成分分析（PCA）是一种用于减少数据集维度的投影技术。它通过在数据中找到一个方差最大化的低维空间来实现。想象一个三维的点球体。PCA本质上是用一束光穿过这些点，并在低维的二维平面上投下阴影。理想情况下，阴影会尽可能分散。虽然在PCA中相距较远的点可能无需担心，但在原始三维球体中相距较远的点，其光线可能以某种方式穿过，使得投下的阴影紧挨在一起。在解释彼此接近的点时要小心，因为这些点在原始空间中可能相距更远。

我们从sklearn导入PCA。

点击此处查看代码图像

```python
from sklearn.decomposition import PCA
```

我们告诉PCA我们希望将数据投影到多少个维度（即主成分）。这里我们将数据投影到两个成分。

点击此处查看代码图像

```python
# project our data into 2 components
pca = PCA(n_components=2).fit(wine)
```

接下来，我们需要将数据转换到新的空间，并将转换结果添加到我们的数据集中。

点击此处查看代码图像

```python
# transform our data into the new space
pca_trans = pca.transform(wine)

# give our projections a name
pca_trans_df = pd.DataFrame(pca_trans, columns=['pca1', 'pca2'])
```

```python
# concatenate our data
kmeans_3 = pd.concat([kmeans_3, pca_trans_df],
axis=1)

print(kmeans_3)
```

```
cluster          pca1          pca2
0        1  318.562979   21.492131
1        1  303.097420   -5.364718
2        1  438.061133   -6.537309
3        1  733.240139    0.192729
4        2  -11.571428   18.489995
..      ...          ...         ...
173      2   -6.980211   -4.541137
174      2    3.131605    2.335191
175      2   88.458074   18.776285
176      2   93.456242   18.670819
177      0 -186.943190   -0.213331

[178 rows x 3 columns]
```

最后，我们可以绘制结果（图18.1）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_625_0.png)

图18.1 使用PCA的*k*-means图

点击此处查看代码图像

```python
import seaborn as sns
import matplotlib.pyplot as plt

fig, ax = plt.subplots()

sns.scatterplot(
    x="pca1",
    y="pca2",
    data=kmeans_3,
    hue="cluster",
    ax=ax
)

plt.show()
```

现在我们已经看到了$k$-means对葡萄酒数据做了什么，让我们重新加载原始数据集，并保留我们之前删除的`Cultivar`列。

点击此处查看代码图像

```python
wine_all = pd.read_csv('data/wine.csv')
print(wine_all.head())
```

| Cultivar | Alcohol | Malic acid | Ash | Alcalinity of ash |
|---|---|---|---|---|
| 0 | 1 | 14.23 | 1.71 | 2.43 |
| 1 | 1 | 13.20 | 1.78 | 2.14 |
| 2 | 1 | 13.16 | 2.36 | 2.67 |
| 3 | 1 | 14.37 | 1.95 | 2.50 |
| 4 | 1 | 13.24 | 2.59 | 2.87 |

| Magnesium | Total phenols | Flavanoids | Nonflavanoid phenols |
|---|---|---|---|
| 0 | 127 | 2.80 | 3.06 |
| 1 | 100 | 2.65 | 2.76 |
| 2 | 101 | 2.80 | 3.24 |
| 3 | 113 | 3.85 | 3.49 |
| 4 | 118 | 2.80 | 2.69 |

| Proanthocyanins | Color intensity | Hue |
|---|---|---|
| 0 | 2.29 | 5.64 | 1.04 |
| 1 | 1.28 | 4.38 | 1.05 |
| 2 | 2.81 | 5.68 | 1.03 |
| 3 | 2.18 | 7.80 | 0.86 |
| 4 | 1.82 | 4.32 | 1.04 |

点击此处查看代码图像

| OD280/OD315 of diluted wines | Proline |
|---|---|
| 0 | 3.92 | 1065 |
| 1 | 3.40 | 1050 |
| 2 | 3.17 | 1185 |
| 3 | 3.45 | 1480 |
| 4 | 2.93 | 735 |

我们将像之前一样对数据运行PCA，并比较PCA的聚类结果与Cultivar变量。

点击此处查看代码图像

```python
pca_all = PCA(n_components=2).fit(wine_all)
pca_all_trans = pca_all.transform(wine_all)
pca_all_trans_df = pd.DataFrame(
    pca_all_trans, columns=["pca_all_1",
    "pca_all_2"]
)

kmeans_3 = pd.concat(
    [kmeans_3, pca_all_trans_df,
    wine_all["Cultivar"]], axis=1
)
```

我们可以通过分面绘图来比较分组（图18.2）。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_629_0.png)

图18.2 分面*k*-means图

点击此处查看代码图像

```python
with sns.plotting_context(context="talk"):
    fig = sns.relplot(
        x="pca_all_1",
        y="pca_all_2",
        data=kmeans_3,
        row="cluster",
        col="Cultivar",
    )

fig.figure.set_tight_layout(True)
plt.show()
```

或者，我们可以查看交叉制表的频率计数。

点击此处查看代码图像

```python
print(
    pd.crosstab(
        kmeans_3["cluster"], kmeans_3["Cultivar"],
        margins=True
    )
)
```

```
Cultivar  1  2  3  All
cluster
0         0  50  19  69
1         46  1  0  47
2         13  20  29  62
All       59  71  48  178
```

## 18.2 层次聚类

顾名思义，层次聚类旨在构建一个聚类层次结构。它可以通过自底向上（凝聚）或自顶向下（分裂）的方法来实现。
我们可以使用`scipy`库执行这种类型的聚类。

点击此处查看代码图像

```python
from scipy.cluster import hierarchy
```

我们将再次加载一个干净的葡萄酒数据集，并删除`Cultivar`列。

点击此处查看代码图像

```python
wine = pd.read_csv('data/wine.csv')
wine = wine.drop('Cultivar', axis=1)
```

层次聚类算法有许多不同的公式。我们可以使用`matplotlib`来绘制结果。

点击此处查看代码图像

```python
import matplotlib.pyplot as plt
```

下面我们将介绍几种聚类算法，它们的工作方式略有不同，但可能导致不同的结果。

-   Complete：试图使聚类彼此尽可能相似
-   Single：通过尽可能多地连接聚类来创建更松散、更紧密的聚类
-   Average和Centroid：Complete和Single之间的某种组合
-   Ward：最小化每个聚类内点之间的距离

### 18.2.1 Complete聚类

使用complete聚类算法的层次聚类如图18.3所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_632_0.png)

图18.3 层次聚类：complete

点击此处查看代码图像

```python
wine_complete = hierarchy.complete(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_complete)
plt.show()
```

### 18.2.2 Single聚类

使用single聚类算法的层次聚类如图18.4所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_633_0.png)

图18.4 层次聚类：single

点击此处查看代码图像

```python
wine_single = hierarchy.single(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_single)
plt.show()
```

### 18.2.3 Average聚类

使用average聚类算法的层次聚类如图18.5所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_634_0.png)

图18.5 层次聚类：average

点击此处查看代码图像

```python
wine_average = hierarchy.average(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_average)
plt.show()
```

### 18.2.4 Centroid聚类

使用centroid聚类算法的层次聚类如图18.6所示。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_635_0.png)

图18.6 层次聚类：centroid

点击此处查看代码图像

```python
wine_centroid = hierarchy.centroid(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_centroid)
plt.show()
```

### 18.2.5 Ward聚类

使用ward聚类算法的层次聚类如图18.7所示。

## 18.2.6 手动设置阈值

我们可以为 `color_threshold` 传入一个值，以便根据特定阈值对组进行着色（图18.8）。默认情况下，`scipy` 使用 MATLAB 的默认值。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_637_0.png)

图18.8 手动设置层次聚类阈值

点击此处查看代码图片

```python
wine_complete = hierarchy.complete(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(
    wine_complete,
    # default MATLAB threshold
    color_threshold=0.7 *
    max(wine_complete[:,2]),
    above_threshold_color='y')
plt.show()
```

## 结论

当你试图在数据集中发现潜在结构时，通常会使用无监督机器学习方法。*k*-均值和层次聚类是解决此问题的两种常用方法。关键在于调整你的模型，要么在 *k*-均值中指定 *k* 值，要么在层次聚类中指定一个对你试图回答的问题有意义的阈值。

混合多种分析技术来解决问题也是一种常见做法。例如，你可能会使用无监督学习方法对数据进行聚类，然后将这些聚类作为特征用于另一种分析方法。

# 第五部分

## 结论

**第19章** Pandas 之外的世界

**第20章** 独行危险！

如果你读到了本书的这一部分，感谢你的阅读，希望你喜欢跟随本书学习 Python 数据处理的基础技能。

随着数据需求的增长，你可能会遇到 Pandas 的一些局限性。第19章将为你介绍其他扩展和并行化 Pandas 的库。最后，第20章讨论了许多供你继续学习的额外资源。

# 19
## Pandas 之外的世界

### 19.1 （科学）计算技术栈

当 Jake VanderPlas<sup>1</sup> 在 SciPy<sup>2</sup> 2015 大会上发表主题演讲<sup>3</sup>时，他将演讲标题定为“技术栈的现状”。Jake 描述了围绕 Python 核心语言发展的软件包社区是如何演变的。Python 语言诞生于 1980 年代。数值计算始于 1995 年，并最终在 2006 年演变为 NumPy 库。NumPy 库是我们在本书中一直使用的 Pandas `Series` 对象的基础。核心绘图库 Matplotlib 创建于 2002 年，也用于 Pandas 的 `plot` 方法中。Pandas 处理异构数据的能力使分析师能够清理不同类型的数据，以便使用源自 2000 年 SciPy 包的 scikits 进行后续分析。

1. Jake VanderPlas: http://vanderplas.com/
2. SciPy Conference: https://conference.scipy.org/
3. Jake’s SciPy 2015 keynote address: https://speakerdeck.com/jakevdp/the-state-of-the-stack-scipy-2015-keynote

我们与 Python 交互的方式也取得了进展。2001 年，IPython 被创建出来，以提供与语言和 shell 更多的交互性。2012 年，Jupyter 项目为 Python 创建了交互式笔记本，这进一步巩固了该语言作为科学计算平台的地位，因为该工具提供了一种简单且高度可扩展的方式来进行文学编程等等。

然而，Python 生态系统不仅仅包含这几个库和工具。SymPy<sup>4</sup> 是 Python 中一个功能齐全的计算机代数系统（CAS），可以对数学公式和方程进行符号操作。虽然 Pandas 非常适合处理矩形平面文件并支持层次索引，但 `xarray` 库<sup>5</sup> 使 Python 能够处理 *n* 维数组。将 Pandas 视为一个二维数据框——即一个数组——就给了我们一个 *n* 维数据框。这类数据在科学界经常遇到。

4. SymPy: https://www.sympy.org/
5. Xarray: http://xarray.pydata.org/

## 19.2 性能

“过早优化是万恶之源”。首先以能工作的方式编写你的 Python 代码，并得到一个可以测试的结果。如果速度不够快，那么你可以着手优化代码。SciPy 生态系统中有使 Python 更快的库：`cython` 和 `numba`。

### 19.2.1 代码计时

附录 V 给出了一个使用 Jupyter `%%timeit` 单元魔法命令对代码进行计时的例子。这对于比较不同方法或实现可能很有帮助，但不一定能告诉你应该将精力集中在哪里。

### 19.2.2 代码性能分析

其他工具如 cProfile<sup>6</sup> 和 snakevis<sup>7</sup> 可以帮助你对整个脚本和代码块进行计时，并逐行分析其执行情况。此外，snakevis 附带一个 IPython `snakevis` 扩展！

6. cProfile: https://docs.python.org/3/library/profile.html#module-cProfile
7. Snakevis: https://jiffyclub.github.io/snakeviz/

### 19.2.3 并发未来

有许多不同的库和框架可用于帮助扩展你的计算。`concurrent.futures`<sup>8</sup> 允许你本质上将函数调用重写为内置的 `map` 函数。<sup>9</sup>

8. concurrent.futures: https://docs.python.org/3/library/concurrent.futures.html
9. Python map(): https://docs.python.org/3/library/functions.html#map

## 19.3 Dask

Dask 是另一个面向处理大型数据集的库。<sup>10</sup> 它允许你创建一个计算图，其中只有过时的计算才需要重新计算。Dask 还可以在你自己的（单台）机器上或跨集群中的多台机器并行化计算。它创建了一个系统，让你可以在笔记本电脑上编写代码，然后快速将代码扩展到更大的计算集群。Dask 最好的部分是其语法旨在模仿 Pandas 的语法，这反过来降低了学习使用该库的开销。

10. Dask: https://www.dask.org/

## 19.4 Siuba

R 编程语言的 `tidyverse` 软件包集试图将数据处理管道中的每一步分解为单个步骤。这允许每一步被转换成单独的函数调用（也称为动词）。这类似于 Pandas 中的方法链式调用。Siuba 构建在 Pandas 库之上，并试图将 Tidyverse 动词移植到 Pandas 中。<sup>11</sup>

11. Siuba documentation: https://siuba.readthedocs.io

## 19.5 Ibis

Ibis 项目为表格数据提供了一个高级 API。<sup>12</sup> 主要好处是它为用户提供了一种与数据库、Dask 和 Pandas 交互的一致方式。

12. Ibis project: https://ibis-project.org

## 19.6 Polars

Polars 是一个基于 Apache Arrow 构建的 Python（和 Rust）数据框库。<sup>13</sup> 其 API 类似于 Pandas，但严重依赖于方法调用。它还移除了 Pandas 索引，本书为了简单起见也避免了使用索引。Polars 文档包含一个值得查阅的用户指南：https://polars.github.io/polars-book

13. Polars Library: https://www.pola.rs/

## 19.7 PyJanitor

`pyjanitor` 是一个 Python 库，通过提供额外的 `DataFrame` 方法来扩展 Pandas `DataFrame` 对象，使数据处理变得更容易一些。<sup>14</sup> 它模仿 R 包 `janitor`，并为常见的数据处理步骤提供了许多便捷方法。

14. pyjanitor documentation: https://pyjanitor-devs.github.io/pyjanitor/

## 19.8 Pandera

数据处理中的许多步骤涉及检查和验证数据。`pandera` 为你提供了一种测试数据的机制。<sup>15</sup> 例如，你可以使用它来确保特定列具有有效值。`pandera` 中提供的工具允许你在对数据建模并从中得出结论之前检查数据，并在数据不满足假设时使代码失败。

15. pandera documentation: https://pandera.readthedocs.io/

## 19.9 机器学习

本书旨在为数据科学流程的所有部分奠定基础。要完全涵盖数据科学家可能需要的*所有*内容是很难的。像XGBoost这样的机器学习方法因其能够处理各种数据集并在预测任务中表现出色而变得极其流行。16 我们在第13.4节中简要提到了scikit-learn管道。17

16. XGBoost: https://xgboost.readthedocs.io/

17. scikit-learn管道: https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html

要在生产环境中使用这些机器学习模型，我们需要能够维护、进行版本控制、部署和监控它们。这就是MLOps（机器学习运维）发挥作用的地方，而像vetiver这样的工具可以提供帮助。18

18. Vetiver: https://vetiver.rstudio.com/

## 19.10 出版

本书是使用名为Quarto的出版系统编写的。19 这使你能够进行“文学化编程”，即可以将散文文本与代码和代码输出混合在一起。我喜欢Quarto的原因在于，它是一个单一的程序，让我能够编写报告、书籍、网站、演示文稿等。它还允许我同时使用R和Python工作，本书在附录Z中也这样做了。

19. Quarto: https://quarto.org/docs/books

JupyterBook是另一个文学化编程平台，它基于Jupyter Notebooks来创建书籍格式。20

20. JupyterBook: https://jupyterbook.org/

## 19.11 仪表板

多年来，已经为Python创建了许多仪表板库。Dash、21 Streamlit、22 Panel、23 和Voilà24 是其中一些。我个人在R生态系统中完成了大量数据科学结果沟通工作，因此我很高兴在撰写本文时Shiny for Python25 最近被宣布，因为它与我已知的工具相似。所有仪表板平台都有其优缺点，并且在学习曲线、可扩展性和灵活性方面存在权衡。

21. Dash: https://plotly.com/dash/
22. Streamlit: https://streamlit.io/
23. Panel: https://panel.holoviz.org/
24. Voilà: https://voila.readthedocs.io
25. Shiny for Python: https://shiny.rstudio.com/py/

## 结论

Pandas是Python中一个流行的数据科学库。它的普及使其成为在Python中处理数据时的首选库。然而，它可能无法满足每个人的需求，这就是为什么构建了许多其他库来与Pandas并行或扩展其功能。本书主要围绕Pandas作为工具，帮助你思考数据处理，并为你探索其他数据框库奠定基础。

请留意本书附带的免费发布的额外章节。本书这部分提到的许多库将在网上进行扩展和发布。

# 20
独自前行是危险的！

请听取这个建议！学习一门语言的最佳方法之一是与他人一起解决问题。例如，在结对编程中，两个人一起编程。或者，一个人负责打字，另一个人讲解代码。这允许两双眼睛审视代码，改善两位同事之间的沟通，并赋予一种主人翁感。这些共享编程技术都有助于产生更高质量的代码，并使编程变得有趣，这意味着你更有可能通过更频繁地实践来提高。

## 20.1 本地聚会

许多城市都有Meetup文化，人们可以找到共同的爱好或主题，并有一个“聚会”的地方。1 有专门针对Python的聚会，但参加其他专注于数据清洗、可视化或机器学习的聚会也是值得的。即使是其他语言的聚会也可能有所帮助。你越多地接触社区和这个领域，你就能为自己的工作建立越多的联系。

1. Meetup: https://www.meetup.com/

如果你所在的城市没有聚会，那就创建一个！你可以从朋友和感兴趣的人开始，并开始定期举办聚会和交流。保持趣味性。在酒吧讨论感兴趣的话题。同样，一件事越有趣，你就越有可能去做。
自COVID-19大流行以来，许多聚会已转向虚拟+线上形式，混合形式的聚会正成为常态。

## 20.2 会议

会议是了解最新库和技术的好方法。你还可以结识新朋友以及库的维护者。许多会议会赞助一个“冲刺日”，在此期间鼓励人们编写代码并为库做出贡献。这是了解库本身、提高编程技能以及为社区做出贡献的好方法。

PyCon是主要的Python会议。2 它涵盖了整个Python生态系统的话题，例如用于Web开发的Django3 和Flask4。这些会议的演讲通常会被录制并免费提供。5 SciPy6 和EuroSciPy7 会议则更侧重于Python的科学和分析栈方面。我过去几年参加了SciPy会议，我可以向你保证，教程涵盖了广泛的主题。查看会议教程和演讲的最佳方式是找到相应会议的YouTube页面。

2. PyCon会议: https://us.pycon.org
3. Django: www.djangoproject.com
4. Flask: https://flask.palletsprojects.com
5. Python 2017演讲: www.youtube.com/channel/UCrJhliKNQ8g0qoE_zvL8eVg
6. SciPy会议: https://conference.scipy.org
7. EuroSciPy会议: https://www.euroscipy.org/

AnacondaCon是一个较新的会议，同样有视频在线发布。8 Jupyter也举办自己的会议。Jupyter Days和JupyterCon有视频，你可以在Jupyter主博客上了解下次会议的时间。9 最后，PyData，一个支持许多开源项目的非营利组织，赞助会议并提供视频。10

8. AnacondaCon会议: https://anacondacon.io/
9. JupyterCon会议: https://jupytercon.com/
10. PyData: https://pydata.org/

## 20.3 The Carpentries

The Carpentries是一个非营利组织，旨在向研究人员教授所有编程和数据技能。这是我开始数据科学教育的地方。Software-Carpentry、Data Carpentry和Library Carpentry是The Carpentries旗下的姊妹组织。

The Carpentries在分享其课程材料方面做得非常出色。如果你需要学习或教学的资源，我强烈推荐The Carpentries的材料：
https://carpentries.org/workshops-curricula/。

## 20.4 播客

数据科学相关的播客有很多。以下是我听的一些（不分先后）：

- Vanishing Gradients: https://vanishinggradients.fireside.fm/
- Data Skeptic: https://dataskeptic.com/
- Talk Python to Me: https://talkpython.fm/
- Python Bytes: https://pythonbytes.fm/
- Super Data Science: https://www.superdatascience.com/podcast
- Shiny Developer Series: https://shinydevseries.com/
- R Weekly Highlights: https://rweekly.fireside.fm/
- Not So Standard Deviations: https://nssdeviations.com/
- Partially Derivative (已停更): http://partiallyderivative.com/
- Linear Digressions (已停更): http://lineardigressions.com/
- Becoming a Data Scientist (已停更): www.becomingadatascientist.com

虽然这不是一个详尽的列表，但这些播客将让你很好地了解Python和数据科学社区，以及许多数据科学方法背后的工具、新闻和思考。

## 20.5 其他资源

我没有试图在书中创建一个Python资源列表，而是启动了一个名为“The Big Book of Python”的项目，旨在与“The Big Book of R”并行。这些资源旨在将大量免费资源整理到一个页面上。我希望这些资源能帮助你未来的数据科学之旅。

- https://www.bigbookofpython.com/
- https://www.bigbookofr.com/

## 结论

本书旨在为你提供一个坚实的基础，以便你进一步学习Pandas及其相关库。请务必查看本书的配套github仓库以获取更新和额外资源：
https://github.com/chendaniely/pandas_for_everyone

# 第六部分

# 附录

- 附录 A 概念图
- 附录 B 安装与设置
- 附录 C 命令行
- 附录 D 项目模板
- 附录 E 使用 Python
- 附录 F 工作目录
- 附录 G 环境
- 附录 H 安装包
- 附录 I 导入库
- 附录 J 代码风格
- 附录 K 容器：列表、元组和字典
- 附录 L 切片值
- 附录 M 循环
- 附录 N 推导式
- 附录 O 函数
- 附录 P 范围与生成器
- 附录 Q 多重赋值
- 附录 R Numpy ndarray
- 附录 S 类
- 附录 T SettingwithCopyWarning
- 附录 U 方法链
- 附录 V 计时代码
- 附录 W 字符串格式化
- 附录 X 条件语句 (if-elif-else)
- 附录 Y 纽约 ACS 逻辑回归示例
- 附录 Z 在 R 中复现结果

## A

# 概念图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_652_0.png)

图 A.1 Pandas DataFrame 基础概念图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_653_0.png)

图 A.2 Pandas 数据结构基础概念图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_654_0.png)

图 A.3 绘图基础概念图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_655_0.png)

图 A.4 整洁数据概念图

![](img/40fbfad1997b6b2e34eabc47ea9ee547_656_0.png)

图 A.5 Apply 函数概念图

# B

# 安装与设置

## B.1 安装 Python

由于 Software-Carpentry 一直使用 Anaconda 发行版，我将在本附录的安装说明中使用它。你也可以在这里找到适用于 Python 的通用研讨会模板安装说明：

点击此处查看代码图片

https://carpentries.github.io/workshop-template/#python

### B.1.1 Anaconda

在大多数情况下，Anaconda 主下载站点上列出的说明与本书中列出的说明相同。1 你也可以查看 Anaconda 安装文档。2 请务必使用 Python 3 版本。如果你还需要 Python 2，请按照附录 F 中关于创建 Python 环境的说明操作。

1. https://www.anaconda.com/products/distribution
2. https://docs.continuum.io/anaconda/install/

#### B.1.1.1 Windows

使用 Windows 安装程序安装 Anaconda，保留所有默认设置。确保勾选 **Add Anaconda to my PATH environment variable** 复选框。

#### B.1.1.2 Mac

使用 Mac 安装程序安装 Anaconda，保留所有默认设置。

#### B.1.1.3 Linux

在 Linux 上安装涉及下载 `.sh` 文件并从命令行运行它。你可以通过导航到 Anaconda 下载站点并下载 `.sh` 文件来完成此操作。或者，如果你在服务器上，例如，你可以使用 `wget` 命令。假设 `.sh` 文件在你的 `Downloads` 文件夹中：

点击此处查看代码图片

```
cd ~/Downloads
bash Anaconda3-*.sh # 你的版本号会有所不同
```

请注意，到本书出版时，Anaconda 的版本可能会有所不同。
保留默认选项是一个不错的选择。当安装过程要求你阅读许可协议时，你可以按 `q` 退出或输入 `yes` 接受。
当安装程序询问是否要将 Anaconda 添加到 `PATH` 时，输入 `yes`。这将使 Anaconda 成为系统上的默认 Python 发行版。
完成后，关闭当前终端窗口。任何新的终端窗口都将默认使用 Anaconda Python 发行版。

### B.1.2 Miniconda

Anaconda 是一个很大的下载包，因为它预装了许多包和依赖项。Miniconda 是完整 Anaconda 发行版的替代品。它只安装了 Python，所有其他包都需要手动安装。

### B.1.3 卸载 Anaconda 或 Miniconda

由于 Anaconda 会在你的主目录中创建一个 `Anaconda3` 文件夹，删除此文件夹将完全移除与 Anaconda 相关的所有内容。这是我喜欢使用 Anaconda 的特点之一。如果我安装了一个有问题的 Python 包，我可以通过删除 `Anaconda3` 文件夹将一切重置回“正常”状态。
对于 Miniconda，你将有一个 `miniconda3` 文件夹。

### B.1.4 Pyenv

Pyenv 是一个让你管理不同 Python 版本的工具。它还有一个插件，可以让你管理包环境。`pyenv` 相对于 `conda` 的优势在于它与其他 Python 之外的工具配合得更好，因为它*只*管理 Python 版本。
以下是一些安装、设置和使用 `pyenv` 的资源

- Posit, PBC（前身为 RStudio, PBC）有一个关于 Pyenv 的最小可行 Python 设置说明：
  https://solutions.rstudio.com/python/minimum-viable-python/
- Calvin Hendryx-Parker 在 PyCon 2022 上做了一个关于*引导你的本地 Python 环境*的精彩演讲，介绍了使用 pyenv-virtualenv 插件进行 Pyenv 设置：
  https://www.youtube.com/watch?v=-YEUFgFHWgQ
- Real Python *使用 pyenv 管理多个 Python 版本*：
  https://realpython.com/intro-to-pyenv/

主要缺点是 Pyenv 插件在 Windows 上不受支持。这意味着非常有用的 pyenv-virtualenv 插件无法使用。因此，如果你想走 Pyenv 路线，我建议你研究一下 Pipenv 用于虚拟环境管理，并使用 Pyenv 进行 Python 版本管理。这样，你就有了一个与操作系统无关的设置。

## B.2 安装 Python 包

有关如何安装跟随本书编码所需的包，请参阅[附录 H](https://example.com)。如果你使用的是 Anaconda 以外的 Python 设置（或使用 `conda` 的衍生版本），你需要将 `conda install` 命令替换为 `pip install`。

## B.3 下载书籍数据

你可以通过访问书籍的代码仓库并下载仓库的 ZIP 文件来下载书籍的数据集。

书籍的代码仓库可以在这里找到：
https://github.com/chendaniely/pandas_for_everyone

你可以通过访问主仓库页面，然后点击 Code > Download ZIP（图 B.1）来完成此操作。

![](img/40fbfad1997b6b2e34eabc47ea9ee547_661_0.png)

**图 B.1** 点击 Code > Download ZIP 下载书籍的数据集。你也可以尝试直接访问 ZIP 文件的 URL：[https://github.com/chendaniely/pandas_for_everyone/archive/refs/heads/master.zip](https://github.com/chendaniely/pandas_for_everyone/archive/refs/heads/master.zip)

这将下载仓库中的所有内容，并提供一个文件夹，你可以在其中放置你的 Python 脚本或笔记本。你也可以从仓库中复制数据文件夹并将其放入你选择的文件夹中。GitHub 仓库上的说明将根据需要进行更新，以便于下载书籍的数据。

# C

## 命令行

熟悉命令行会大有裨益。我的主要建议是学习 Software-Carpentry 的 Unix Shell 课程。1 “导航文件和目录”这一课（即课程）可能是本书最重要的课程，但当你从命令行运行 Python 代码时，学习“Shell 脚本”也很重要。

1. https://swcarpentry.github.io/shell-novice/

由于本书主要是一本关于 Pandas 的 Python 书，我无法涵盖学习 Unix Shell 的所有主题。我想在本附录中传达的主要要点是“工作目录”的概念。

## C.1 安装

很可能，如果你使用的是 Mac 或 Linux 系统，你已经可以访问 Bash Shell。默认情况下，Windows 没有安装它。

### C.1.1 Windows

在 Windows 中，最好的安装方法是按照 Software-Carpentry 的 Bash Shell 说明操作。2 你将安装 Git for Windows，3 它也将提供 Bash Shell。

2. https://carpentries.github.io/workshop-template/#shell
3. https://gitforwindows.org/

如果你不想使用 Git for Windows，Anaconda 也自带了 Anaconda Prompt，你可以用它来运行 Python 代码。

## C.1.2 Mac

你可以在 `Applications / Utilities` 中找到 `Terminal` 应用程序。也就是说，在你的主应用程序文件夹中，会有一个名为 `Utilities` 的文件夹，你可以在其中找到 `Terminal`。
iTerm2 是默认 Mac `Terminal` 应用程序的一个流行替代品。⁴

4. https://iterm2.com/

## C.1.3 Linux

在 Linux 系统上，终端和 `bash` 是默认设置好的。

## C.2 基础知识

至少，你应该了解以下命令：

- 你当前在文件系统中的位置（Windows、Mac、Linux：`pwd`）
- 列出你当前所在文件夹的内容（Windows：`dir`，Mac、Linux：`ls`）
- 切换到不同的文件夹（Windows、Mac、Linux：`cd <文件夹名>`）
- 运行 Python 脚本（Windows、Mac、Linux：`python <python脚本>.py`）

另一个有用的“命令”是 `..`（两个点），它指的是你当前位置的父文件夹（Windows、Mac、Linux：`cd ..`）。

# D

### 项目模板

将所有数据、代码和输出放在同一个文件夹中是非常简单方便的。然而，这种便利性会被杂乱的项目文件夹的缺点所抵消。也就是说，将所有内容放入单个文件夹很容易导致你的计算机上出现一个包含数十或数百个文件的文件夹，这不仅会让其他人，也会让你自己感到难以管理和困惑。

至少，我建议为任何分析项目采用以下文件夹结构：

```
my_project/
  |
  |- data/
  |
  |- analysis/
  |
  +- output/
```

我将所有数据集放在 `data` 文件夹中，将我为分析编写的任何代码放在 `analysis` 文件夹中（有时我会将其命名为 `code` 或 `src`），最后将清理后的数据集或其他输出（如图表）放在 `output` 文件夹中。你可以根据需要调整这个通用的文件夹结构。

这里有一篇论文参考，进一步讨论了相关理论：

> Noble WS. (2009). “A Quick Guide to Organizing Computational Biology Projects.” *PLoS Comput Biol* 5(7): e1000424.
> https://doi.org/10.1371/journal.pcbi.1000424

# E

### 使用 Python

使用 Python 有很多不同的方式。“最简单”的方式是使用文本编辑器和终端。然而，像 IPython 和 Jupyter 这样的项目已经增强了 Python 的 REPL（读取-求值-打印-循环）接口，使其成为数据分析和科学 Python 社区的标准接口之一。

### E.1 命令行和文本编辑器

要从命令行和文本编辑器使用 Python，你需要一个纯文本编辑器和一个终端。虽然任何纯文本编辑器都可以工作，但一个“好的”编辑器会具有 Python 功能，可以进行语法高亮和自动补全。如今，VSCode 已经成为一个流行的文本编辑器，它拥有良好的 Python 支持扩展：
https://code.visualstudio.com/

如果你使用 Windows，请注意不要使用默认的记事本应用程序进行过多编辑，特别是如果你计划与其他操作系统的用户协作。记事本中的行尾符与 Windows 和 *nix 机器（Linux 和 Mac）上的不同。如果你打开一个 Python 文件，发现缩进和换行显示不正确，这很可能是因为 Windows 如何解释文件的换行符。

当你在文本编辑器中工作时，你所有的 Python 代码都将保存在 .py 脚本中。你可以通过从命令行执行它来运行该脚本。例如，如果你的脚本名称是 my_script.py，你可以使用以下命令逐行执行脚本中的所有代码：

```
python my_script.py
```

有关从命令行运行 Python 脚本的更多信息，请参见附录 C 和附录 F。

### E.2 Python 和 IPython

在 Windows 下，Anaconda 将提供一个“Anaconda 命令提示符”应用程序。这就像常规的 Windows 命令提示符，但配置为使用 Anaconda Python 发行版。在此处输入 `python` 或 `ipython` 将分别打开 `python` 或 `ipython` 命令提示符。

对于 OSX 和 Linux，你可以在终端中输入相应的命令来运行 `python` 或 `ipython` 命令提示符。

`python` 和 `ipython` 命令提示符之间有一些区别。常规的 `python` 提示符只接受 Python 命令，而 `ipython` 提示符提供了一些有用的附加命令，你可以输入这些命令来增强你的 Python 体验。我个人建议使用 `ipython` 提示符。

你可以直接在任一提示符中输入 Python 命令，或者你可以将代码保存在文件中，然后将命令复制/粘贴到提示符中以运行你的代码。

### E.3 Jupyter

你可以在命令提示符中运行 `jupyter notebook` 或 `jupyter lab`，而不是运行 `python` 或 `ipython` 来运行 Python。这将在 Web 浏览器中打开另一个 Python 界面。尽管打开了 Web 浏览器，但它实际上不需要任何互联网连接来运行，也没有任何信息通过互联网发送。

`jupyter notebook` 将在你计算机上的某个位置打开。你可以通过点击右上角的“New”按钮并选择“python”来创建一个新的笔记本。这将打开一个“笔记本”，你可以在其中输入你的 Python 命令。每个单元格提供了一个你可以输入代码的位置，你可以使用“Cell”菜单栏中的命令来运行该单元格。或者，你可以按 `Shift + Enter` 来运行该单元格并在其下方创建一个新单元格，或者按 `Ctrl + Enter` 来简单地运行该单元格。

笔记本的一个特别有用的方面是能够将你的 Python 代码、其输出和普通散文文本交织在一起。类似于本书中呈现文本、代码和输出的方式。

要更改单元格类型，请确保你已选中该单元格。然后，在菜单栏下方的右上角，点击一个显示“Code”的下拉菜单。如果你将其更改为“Markdown”，你可以编写不是 Python 代码的普通散文文本来帮助解释你的结果，或记录关于你的代码正在做什么的笔记。

### E.4 集成开发环境（IDE）

Anaconda 附带一个名为 Spyder 的 IDE。那些熟悉 Matlab 或 RStudio 的人可能会因为能够访问类似的界面而感到安心。

其他 IDE 包括以下：

- nteract: https://nteract.io/
- PyCharm: https://www.jetbrains.com/pycharm/
- VSCode: https://code.visualstudio.com/

我建议探索使用 Python 的各种方式，看看哪种最适合你。IPython/脚本、Jupyter notebook 和 Spyder 随 Anaconda 预装，因此它们是最容易获得的，但其他 IDE 可能更适合你的特定情况。

# F

### 工作目录

在[附录 C](Appendix C)、[附录 D](Appendix D) 和[附录 E](Appendix E) 的基础上，本附录涵盖工作目录，特别是当你使用项目模板（[附录 D](Appendix D)）时。

工作目录只是告诉程序基础或参考位置在哪里。将你所有的代码、数据、输出、图表和其他项目文件都放在同一个文件夹中是很常见的，因为这意味着工作目录很容易确定。然而，正如[附录 D](Appendix D) 中提到的，这种做法很容易导致文件夹杂乱。

我们喜欢完全文档化的项目模板，它们告诉我们在哪里以及如何运行我们的脚本。通过这种方法，我们所有的脚本都有一个可预测且一致的工作目录。

有几种方法可以确定你当前的工作目录。如果你使用 IPython，那么你可以在 `IPython` 提示符中输入 `pwd`，它将返回你当前工作目录的文件夹路径。如果你使用 Jupyter notebook，此方法也适用。

如果你直接在命令行中将 Python 代码作为脚本执行，那么工作目录是你在 Windows 上运行 `cd` 后的输出（注意命令后没有其他内容），以及在 OSX 和 Linux 上运行 `pwd` 后的输出。

以下是工作目录如何影响你的代码的一个示例。假设你有以下项目结构，其中当前工作目录用星号（*）表示。

```
my_project/
|
|- data/
|  |
```

# G

## 环境

使用环境是处理不同版本的 Python 和/或软件包的好方法。它还提供了一个隔离的环境来安装所有内容，这样如果出现问题，就不会影响系统的其余部分。当你需要在不同项目中安装不同版本的软件包时，Python 环境尤其方便。你还可以使用环境来查看所有软件包依赖项。

## G.1 Conda 环境

Anaconda Python 发行版附带了 `conda`。在这种情况下，“入门”指南是一个有用的资源。¹ 如果你安装了带有 Python 3 的 Anaconda（[附录 B](https://example.com)），本附录将向你展示如何创建一个包含不同 Python 版本的独立环境。如果我们在命令行中运行 `python`，我们将从 Python 3.9 开始。你的具体版本可能与本书中显示的版本不同。

1. https://conda.io/projects/conda/en/latest/user-guide/getting-started.html

点击此处查看代码图片

```
% python
Python 3.9.12 (main, Jun  1 2022, 06:34:44)
[Clang 12.0.0 ] :: Anaconda, Inc. on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

要创建一个新环境，我们从命令行运行 `conda` 命令。我们在 `conda` 中使用 `create` 命令，并为环境指定一个 `--name`。这里我们将我们的 Python 环境命名为 `py38`。默认情况下，系统将创建一个 Python 3.9 环境，因此我们必须使用 `python=3.8` 来指定我们的 Python 版本。

点击此处查看代码图片

```
# 在 (bash) 终端中输入此命令，而不是在 python 中
conda create -n py38 python=3.8
```

运行命令后，你将看到以下输出。

点击此处查看代码图片

```
Collecting package metadata (current_repodata.json): done
Solving environment: done

## Package Plan ##

  environment location: /Users/danielchen/anaconda3/envs/py38

  added / updated specs:
    - python=3.8


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    ca-certificates-2022.07.19 |       hca03da5_0
    124 KB
    certifi-2022.6.15             |    py38hca03da5_0
    153 KB
    libffi-3.4.2                  |    hc377ac9_4
    106 KB
    ncurses-6.3                   |    h1a28f6b_3
    866 KB
    openssl-1.1.1q                |    h1a28f6b_0
    2.2 MB
    pip-22.1.2                    |    py38hca03da5_0
    2.5 MB
    python-3.8.13                 |    hbdb9e5c_0
    10.6 MB
    setuptools-63.4.1             |    py38hca03da5_0
    1.1 MB
    sqlite-3.39.2                 |    h1058600_0
    1.1 MB
------------------------------------------------------------

Total:
18.6 MB
```

以下新软件包将被安装：

```
ca-certificates  pkgs/main/osx-arm64::ca-certificates-2022.07.19-hca03da5_0
certifi          pkgs/main/osx-arm64::certifi-2022.6.15-py38hca03da5_0
libcxx           pkgs/main/osx-arm64::libcxx-12.0.0-hf6beb65_1
libffi           pkgs/main/osx-arm64::libffi-3.4.2-hc377ac9_4
ncurses          pkgs/main/osx-arm64::ncurses-6.3-h1a28f6b_3
openssl          pkgs/main/osx-arm64::openssl-1.1.1q-h1a28f6b_0
pip              pkgs/main/osx-arm64::pip-22.1.2-py38hca03da5_0
python           pkgs/main/osx-arm64::python-3.8.13-hbdb9e5c_0
readline         pkgs/main/osx-arm64::readline-8.1.2-h1a28f6b_1
setuptools       pkgs/main/osx-arm64::setuptools-63.4.1-py38hca03da5_0
sqlite           pkgs/main/osx-arm64::sqlite-3.39.2-h1058600_0
tk               pkgs/main/osx-arm64::tk-8.6.12-hb8d0fd4_0
wheel            pkgs/main/noarch::wheel-0.37.1-pyhd3eb1b0_0
xz               pkgs/main/osx-arm64::xz-5.2.5-h1a28f6b_1
zlib             pkgs/main/osx-arm64::zlib-1.2.12-h5a0b063_2
```

继续 ([y]/n)? y

```
Downloading and Extracting Packages
certifi-2022.6.15    | 153 KB    | ############################ | 100%
python-3.8.13         | 10.6 MB   | ############################ | 100%
openssl-1.1.1q        | 2.2 MB    | ############################ | 100%
setuptools-63.4.1     | 1.1 MB    | ############################ | 100%
ca-certificates-2022  | 124 KB    | ############################ | 100%
pip-22.1.2            | 2.5 MB    | ############################ | 100%
sqlite-3.39.2         | 1.1 MB    | ############################ | 100%
ncurses-6.3           | 866 KB    | ############################ | 100%
libffi-3.4.2          | 106 KB    | ############################ | 100%
Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# 要激活此环境，请使用
#
#     $ conda activate py38
#
# 要停用活动环境，请使用
#
#     $ conda deactivate
```

输出的最后几行告诉你如何使用新创建的环境。如果我们现在从命令行运行 `conda activate py38`，我们的提示符前将加上环境名称。如果我们在终端中运行 `python` 来启动 Python，你将看到现在正在使用不同版本的 Python。

点击此处查看代码图片

```
% python

Python 3.8.13 (default, Mar 28 2022, 06:13:39)
[Clang 12.0.0 ] :: Anaconda, Inc. on darwin
Type "help", "copyright", "credits" or "license" for more information.
```

要删除一个环境，请导航到你的 `anaconda3` 文件夹。那里一个名为 `envs` 的文件夹存储了你所有的环境。在这个例子中，如果我们删除 `envs` 中的 `py38` 文件夹，就好像我们从未创建过该环境一样，它将被移除。

在给定的环境中，我们安装的任何软件包或库（[附录 H](#)）都将特定于该特定环境。因此，我们不仅可以拥有不同环境之间的不同 Python 版本，还可以拥有不同版本的库。你也可以为本书创建一个单独的 Python 环境（`p4e` 代表 “Pandas for Everyone”）。

点击此处查看代码图片

```
conda create --name p4e python=3
```

你可以按照 [附录 H](#) 中的说明安装所需的库。

## G.2 Pyenv + Pipenv

Calvin Hendryx-Parker 在 PyCon 2022 上做了一个关于 *引导你的本地 Python 环境* 的精彩演讲，介绍了使用 pyenv-virtualenv 插件进行 Pyenv 设置：[https://www.youtube.com/watch?v=-YEUFgFHWgQ](https://www.youtube.com/watch?v=-YEUFgFHWgQ)

*Python 漫游指南* 和 *Real Python* 也提供了关于使用 Pipenv 进行虚拟环境的资源：

- [https://docs.python-guide.org/dev/virtualenvs/#virtualenvironments-ref](https://docs.python-guide.org/dev/virtualenvs/#virtualenvironments-ref)
- [https://realpython.com/pipenv-guide/](https://realpython.com/pipenv-guide/)

# H

## 安装软件包

有时你必须安装一个未随发行版附带的 Python 软件包。如果你使用 Anaconda 安装了 Python，那么你将拥有一个名为 `conda` 的包管理器。

`conda` 在过去几年中因其能够安装需要非 Python 依赖项的 Python 软件包而广受欢迎。你可能听说过其他包管理器，例如 `pip`。

本书使用了一些需要安装的软件包。如果你安装了整个 Anaconda 发行版，那么像 Pandas 这样的库已经安装好了。但重新安装一个库也没有坏处。请查看随附的仓库¹以获取安装本书相关库的所有命令。

¹ https://github.com/chendaniely/pandas_for_everyone

我们可以使用 `conda` 来安装 Python 库。如果你为本书创建了一个单独的环境（附录 G），那么你可以 `conda activate p4e` 进入 “Pandas for Everyone” 环境。

`conda` 的默认仓库由 Anaconda, Inc（前身为 Continuum Analytics）维护。我们可以使用 `conda` 安装 `pandas` 软件包。

点击此处查看代码图片

```
# 在你的终端中输入，而不是在 Python 中
conda install pandas
```

对于某些未在默认通道中列出的软件包，或者如果默认通道没有软件包的最新版本，我们可以使用社区维护的 `conda-forge` 通道。²

## H.1 更新包

你可以使用以下命令更新 conda 本身：

```
conda update conda
```

运行此命令以更新给定 conda 环境中的所有包：

```
conda update --all
```

## I 导入库

库以一种有组织且打包的方式提供额外的功能。我们在本书中主要使用 Pandas 库，但有时我们也会导入其他库。你将看到许多不同的导入库的方法。最基本的方法是直接按库名导入。

```
import pandas
```

当我们导入一个库时，可以使用点号表示法在 Pandas 中使用其函数。

```
print(pandas.read_csv('data/concat_1.csv'))
```

```
   A  B  C  D
0 a0 b0 c0 d0
1 a1 b1 c1 d1
2 a2 b2 c2 d2
3 a3 b3 c3 d3
```

Python 为我们提供了一种为库创建别名的方法。这允许我们使用缩写来代替较长的库名。为此，我们在 `as` 语句后指定别名。

```
import pandas as pd
```

现在，我们不再将库称为 `pandas`，而是可以使用我们的缩写 `pd`。

```
print(pd.read_csv('data/concat_1.csv'))
```

```
   A   B   C   D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
2  a2  b2  c2  d2
3  a3  b3  c3  d3
```

有时，如果只需要库中的少数几个函数，我们可以直接导入它们。

```
from pandas import read_csv
```

这将允许我们直接使用 `read_csv()` 函数，而无需指定其来源库。

```
print(read_csv('data/concat_1.csv'))
```

```
   A   B   C   D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
2  a2  b2  c2  d2
3  a3  b3  c3  d3
```

最后，有一种方法允许用户将库的所有函数直接导入到命名空间中。

```
from pandas import *
from numpy import *
from scipy import *
```

不推荐使用此方法，因为库包含许多函数，并且一个函数可能会覆盖现有函数。例如，如果我们从 `numpy` 和 `scipy` 导入所有函数，那么使用哪个 `mean()` 函数呢？这就不如明确指定 `numpy.mean()` 和 `scipy.mean()` 那样清晰了。

## J 代码风格

Python 增强提案 8 (PEP8) 讨论了官方的 Python 代码风格指南：[https://peps.python.org/pep-0008/](https://peps.python.org/pep-0008/)。
通读风格指南是学习一门语言语法的好方法。只需记住，你不需要严格遵守每一条规则。
像 Black¹ 这样的工具已经为 Python 创建，因此你的代码可以自动格式化。这很有用，你可以让工具为你进行格式化，这样你就少了一件需要担心的事情。
1. [https://github.com/psf/black](https://github.com/psf/black)
在撰写本书时，我使用了在线的 black playground 来格式化部分代码：[https://black.vercel.app/](https://black.vercel.app/)。并非书中的每一段代码都遵循 PEP8 或 Black。有时，代码会添加额外的换行符以强调正在教授的代码。

### J.1 代码中的换行

编写分析代码有时确实会变得非常宽。本书中的一个额外约束是，代码需要比 PEP8 规则更窄。
有两种方法可以拆分过宽的代码行。

1. 在行尾使用 \ 告诉 Python 代码在下一行继续
2. 将整个语句包裹在一对圆括号 ( ) 中

让我们使用 [第 4.3 节](Section 4.3) 中的例子。

```
import pandas as pd
weather = pd.read_csv('data/weather.csv')
```

整理数据集的第一步是调用 `.melt()` 方法。

```
# 这行代码很宽，会超出页面
weather_melt = weather.melt(id_vars=["id",
"year", "month", "element"],
var_name="day", value_name="temp")
```

这最终成为一行很宽的代码。因此，我们可以在 `.melt()` 方法调用的圆括号之间插入换行符。

```
# 上一行代码可以重写为
weather_melt = weather.melt(
    id_vars=["id", "year", "month", "element"],
    var_name="day",
    value_name="temp",
)
```

在 Pandas 中，许多方法可以链接在一起（附录 U）。一个常见的做法是将每个方法调用放在自己的行上。这样，如果你的眼睛沿着一条直线向下看，你可以大致了解数据所经历的所有步骤。然而，仅仅在函数调用之外放置任意换行符是行不通的。

```
# 这会报错，在 .melt 之前换行
```

```
# 上一行代码可以重写为
weather_melt = weather
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp")
```

IndentationError: unexpected indent
(3804754158.py, line 4)

我们可以通过使用上面列出的其中一种技术来解决这个问题

```
# 在行尾使用 \
weather_melt = weather \
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp")
```

```
# 将整个语句包裹在 ( ) 中
weather_melt = (weather
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp")
)
```

( ) 方法是你在阅读 Pandas 代码时更常见的风格。

## K 容器：列表、元组和字典

Python 自带内置的容器对象。这些对象存储数据，并且是 `iterable`（可迭代的），这意味着有一种机制可以遍历存储在容器中的值。

### K.1 列表

列表是 Python 中的基本数据结构。它们用于存储异构数据，并使用一对方括号 [ ] 创建。

```
my_list = ['a', 1, True, 3.14]
print(my_list)
```

```
['a', 1, True, 3.14]
```

我们可以使用方括号并提供所需项目的索引来对列表进行子集选择。

```
# 获取第一个项目 - 索引 0
print(my_list[0])
```

a

我们也可以传入一个值范围（[附录 P](https://example.com)）。

```
# 获取前 3 个值
print(my_list[:3])
```

['a', 1, True]

当我们从列表中选择子集值时，可以重新赋值。

```
# 重新赋值第一个值
my_list[0] = 'zzzzz'
print(my_list)
```

['zzzzz', 1, True, 3.14]

列表是 Python 中的对象（[附录 S](https://example.com)），因此它们将具有可以执行的方法。例如，我们可以使用 `.append()` 向列表添加值。

```
my_list.append('appended a new value!')
print(my_list)
```

['zzzzz', 1, True, 3.14, 'appended a new value!']

更多关于列表及其各种方法的信息可以在文档中找到。¹

¹. [https://docs.python.org/3/tutorial/datastructures.html#more-on-lists](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)

### K.2 元组

`tuple`（元组）类似于 `list`（列表），因为两者都可以容纳异构的信息片段。主要区别在于元组的内容是“不可变的”，这意味着它们不能被更改。它们使用一对圆括号 ( ) 创建。

```
my_tuple = ('a', 1, True, 3.14)
print(my_tuple)
```

('a', 1, True, 3.14)

选择项目可以通过与列表相同的方式完成（即，使用方括号）。

```
# 获取第一个项目
print(my_tuple[0])
```

a

但是，如果我们尝试更改某个索引的内容，将会得到一个错误。

```
# 这会导致错误
my_tuple[0] = 'zzzzz'
```

TypeError: 'tuple' object does not support item assignment

更多关于元组的信息可以在文档中找到。²

². [https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences](https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences)

### K.3 字典

## Python 字典

Python 字典（`dict`）是存储信息的高效方式。正如实际字典存储单词及其对应定义一样，Python `dict` 存储某个键及其对应的值。使用字典可以使你的代码更具可读性，因为字典中的每个值都被分配了一个标签。与之相比，`list` 对象则没有标签。字典通过使用一组花括号 `{ }` 来创建。

```python
my_dict = {}
print(my_dict)
```

```
{}
```

```python
print(type(my_dict))
```

```
<class 'dict'>
```

当我们有一个 `dict` 时，可以使用方括号 `[ ]` 向其添加值。我们将键放在这些方括号内。通常，键是某个字符串，但实际上可以是任何不可变类型（例如，Python `tuple`，它是 Python `list` 的不可变形式）。这里我们创建两个键 `fname` 和 `lname`，分别代表名和姓。

```python
my_dict['fname'] = 'Daniel'
my_dict['lname'] = 'Chen'
```

我们也可以直接创建一个字典，使用键值对而不是逐个添加。为此，我们使用花括号 `{ }`，其中键值对由冒号指定。

```python
my_dict = {'fname': 'Daniel', 'lname': 'Chen'}
print(my_dict)
```

```
{'fname': 'Daniel', 'lname': 'Chen'}
```

要从键获取值，我们可以使用方括号并在其中放入键。

```python
fn = my_dict['fname']
print(fn)
```

```
Daniel
```

我们也可以使用 `.get()` 方法。

```python
ln = my_dict.get('lname')
print(ln)
```

```
Chen
```

这两种从字典获取值的方式的主要区别在于，当你尝试获取一个不存在的键时的行为。使用方括号表示法时，尝试获取一个不存在的键将返回错误。

```python
# will return an error
print(my_dict['age'])
```

```
KeyError: 'age'
```

相比之下，`.get()` 方法将返回 `None`。

```python
# will return None
print(my_dict.get('age'))
```

```
None
```

要获取字典中的所有键，我们可以使用 `.keys()` 方法。

```python
# get all the keys in the dictionary
print(my_dict.keys())
```

```
dict_keys(['fname', 'lname'])
```

要获取字典中的所有值，我们可以使用 `.values()` 方法。

```python
# get all the values in the dictionary
print(my_dict.values())
```

```
dict_values(['Daniel', 'Chen'])
```

要获取每个键值对，你可以使用 `.items()` 方法。如果你需要遍历字典，这会很有用。

```python
print(my_dict.items())
```

```
dict_items([('fname', 'Daniel'), ('lname', 'Chen')])
```

每个键值对都以元组的形式返回，如圆括号 `( )` 所示。

更多关于字典的信息可以在官方数据结构文档中找到。³

³ https://docs.python.org/3/tutorial/datastructures.html#dictionaries

## 切片值

切片的细节也在 [第 11.1.1 节](Section 11.1.1) 中描述过。

Python 是一种从零开始索引的语言（事物从零开始计数），并且在指定值范围时是左闭右开的。这适用于像 `lists` 和 `Series` 这样的对象，其中第一个元素的位置（索引）为 0。在创建 `ranges` 或从类似列表的对象中切片值范围时，我们需要指定起始索引和结束索引。这就是左闭右开术语发挥作用的地方。左索引将包含在返回的范围或切片中，但右索引不会。

可以将类似列表对象中的项目想象为被栅栏围住。索引代表栅栏柱。当我们指定一个范围或切片时，我们实际上指的是栅栏柱，因此柱子之间的所有内容都会被返回。

[图 L.1](Figure L.1) 说明了为什么可能是这种情况。当我们从 0 切片到 1 时，我们只得到一个值；当我们从 1 切片到 3 时，我们得到两个值。

```python
l = ['one', 'two', 'three']

print(l[0:1])
```

```
['one']
```

```python
print(l[1:3])
```

```
['two', 'three']
```

![图 L.1 将切片值视为引用栅栏柱](img/40fbfad1997b6b2e34eabc47ea9ee547_692_0.png)

使用的切片表示法 `:` 分为两部分。左边的值表示起始值（左闭），右边的值表示结束值（右开）。我们可以将其中一个值留空，切片将从开头开始（如果我们留空左边的值）或进行到末尾（如果我们留空右边的值）。

```python
print(l[1:])
```

```
['two', 'three']
```

```python
print(l[:3])
```

```
['one', 'two', 'three']
```

我们可以添加第二个冒号，它指的是“步长”。例如，如果我们有一个步长值 2，那么无论我们使用第一个冒号指定了什么范围，返回的值都将是该范围中的每隔一个值。

```python
# get every other value starting from the first value
print(l[::2])
```

```
['one', 'three']
```

## 循环

循环提供了一种在多个项目上执行相同操作的方法。多个项目通常存储在 Python `list` 对象中。任何类似列表的对象都可以被迭代（例如，元组、数组、数据框、字典）。更多关于循环的信息可以在 Software-Carpentry Python 课程的循环部分找到。¹

¹ https://swcarpentry.github.io/python-novice-inflammation/05-loop/index.html

要遍历列表，我们使用 `for` 语句。基本的 `for` 循环如下所示：

```python
for item in container:
    # do something
```

`container` 代表某个可迭代的值集合（例如，一个 `list`）。`item` 代表一个临时变量，它代表可迭代对象中的每个项目。在 `for` 语句中，容器的第一个元素被赋值给临时变量（在此示例中为 `item`）。然后执行冒号后缩进块中的所有内容。当到达循环末尾时，代码将可迭代对象中的下一个元素赋值给临时变量，并再次执行这些步骤。

```python
# an example list of values to iterate over
l = [1, 2, 3]

# write a for loop that prints the value and its squared value
for i in l:
    # print the current value
    print(f"the current value is: {i}")

    # print the square of the value
    print(f"its squared value is: {i*i}")

    # end of the loop, the \n at the end creates a new line
    print("end of loop, going back to the top\n")
```

```
the current value is: 1
its squared value is: 1
end of loop, going back to the top

the current value is: 2
its squared value is: 4
end of loop, going back to the top

the current value is: 3
its squared value is: 9
end of loop, going back to the top
```

## 推导式

Python 中的一个典型任务是遍历列表，对每个值运行某个函数，并将结果保存到一个新列表中。

```python
# create a list
l = [1, 2, 3, 4, 5]

# list of newly calculated results
r = []

# iterate over the list
for i in l:
    # square each number and add the new value to a new list
    r.append(i ** 2)

print(r)
```

```
[1, 4, 9, 16, 25]
```

不幸的是，这种方法需要几行代码来完成一个相对简单的任务。一种更紧凑地重写此循环的方法是使用 Python 列表推导式。这种快捷方式提供了一种简洁的方式来执行相同的操作。

```python
# note the square brackets around on the right-hand side
# this saves the final results as a list
rc = [i ** 2 for i in l]
print(rc)
```

```
[1, 4, 9, 16, 25]
```

```python
print(type(rc))
```

```
<class 'list'>
```

我们的最终结果将是一个列表，因此右侧将有一对方括号。从那里，我们编写的内容看起来非常类似于一个 `for` 循环。从中心开始向右移动，我们编写 `for i in l`，这与我们原始 `for` 循环的第一行非常相似。在右侧，我们编写 `i ** 2`，这类似于 `for` 循环的主体。由于我们使用的是列表推导式，我们不再需要指定要向其追加新值的列表。

## 函数

函数是编程的基石之一。它们提供了一种代码复用的方式。如果你曾经为了修改几个参数而复制粘贴多行代码，那么将这些代码行转换为一个函数不仅能让你的代码更具可读性，还能防止你日后犯错。每次复制粘贴代码，都会增加一个需要检查的地方，如果需要修正，这个负担就落在了程序员身上。而当你使用一个函数时，你只需修正一次，之后每次调用该函数时修正都会生效。

我强烈建议参考 Software-Carpentry 的 Python 函数章节以获取更多细节。¹ 一个空函数看起来像这样：

1. https://swcarpentry.github.io/python-novice-inflammation/08-func/index.html

```python
def empty_function():
    pass
```

函数以 `def` 关键字开头，然后是函数名（即函数将如何被调用和使用），一对圆括号，以及一个冒号。函数体需要缩进（一个制表符或四个空格）。这种缩进*极其*重要。如果你省略了它，将会得到一个错误。在这个例子中，`pass` 被用作一个占位符，表示什么都不做。

通常函数会有一个所谓的“文档字符串”——一个描述函数目的、参数和输出的多行注释，有时还包含测试代码。当你在 Python 中查找关于某个函数的帮助文档时，函数文档字符串中包含的信息通常就是显示的内容。这使得函数的文档和代码可以一起传播，从而让文档更易于维护。

点击此处查看代码图片

```python
def empty_function():
    """This is an empty function with a docstring.
    These docstrings are used to help document the
    function.
    They can be created by using 3 single quotes
    or 3 double quotes.
    The PEP-8 style guide says to use double
    quotes.
    """
    pass # this function still does nothing
```

函数不需要有参数也可以被调用。

点击此处查看代码图片

```python
def print_value():
    """Just prints the value 3
    """
    print(3)

# call our print_value function
print_value()
```

3

函数也可以接受参数。我们可以修改我们的 `print_value()` 函数，使其打印我们传入函数的任何值。

点击此处查看代码图片

```python
def print_value(value):
    """Prints the value passed into the parameter
    'value'
    """
    print(value)

print_value(3)
```

3

```python
print_value("Hello!")
```

Hello!

函数也可以接受多个值。

点击此处查看代码图片

```python
def person(fname, lname):
    """A function that takes 3 values, and prints them"""
    print(fname)
    print(lname)

person('Daniel', 'Chen')
```

Daniel
Chen

到目前为止的例子只是创建了打印值的函数。函数之所以强大，在于它们能够接收输入并返回输出，而不仅仅是将值打印到屏幕上。为了实现这一点，我们可以使用 `return` 语句。

点击此处查看代码图片

```python
def my_mean_2(x, y):
    """A function that returns the mean of 2 values"""
    mean_value = (x + y) / 2
    return mean_value

m = my_mean_2(0, 10)
print(m)
```

5.0

## O.1 默认参数

函数也可以有默认值。事实上，各种库中的许多函数都有默认值。这些默认值允许用户输入更少的内容，因为用户现在只需为函数指定最少的信息，同时也为用户提供了在需要时改变函数行为的灵活性。如果你有自己的函数，并且想在不破坏现有代码的情况下添加更多功能，那么默认值也很有用。

点击此处查看代码图片

```python
def my_mean_3(x, y, z=20):
    """A function with a parameter z that has a default value"""
    # you can also directly return values without having to create
    # an intermediate variable
    return (x + y + z) / 3
```

这里我们**需要**指定的只有 x 和 y。

```python
print(my_mean_3(10, 15))
```

15.0

如果我们想覆盖其默认值，也可以指定 z。

```python
print(my_mean_3(0, 50, 100))
```

50.0

## O.2 任意参数

有时函数文档会包含 `*args` 和 `**kwargs` 这些术语。它们分别代表“参数”和“关键字参数”。它们允许函数作者将任意数量的参数捕获到函数中。它们也可能为用户提供一种方式，将参数传递给在当前函数内部调用的另一个函数。

### O.2.1 *args

让我们编写一个更通用的 `mean()` 函数，它可以接受任意数量的值。

点击此处查看代码图片

```python
def my_mean(*args):
    """Calculate the mean for an arbitrary number
    of values
    """
    # add up all the values
    sum = 0
    for i in args:
        sum += i
    return sum / len(args)
```

```python
print(my_mean(0, 10))
```

5.0

```python
print(my_mean(0, 50, 100))
```

50.0

```python
print(my_mean(3, 10, 25, 2))
```

10.0

### O.2.2 **kwargs

**kwargs 与 *args 类似，但它们不像任意值列表那样使用，而是像字典一样使用——也就是说，它们指定了任意的键值对存储。

点击此处查看代码图片

```python
def greetings(welcome_word, **kwargs):
    """Prints out a greeting to a person,
    where the person's fname and lname are
    provided by the kwargs
    """
    print(welcome_word)
    print(kwargs.get('fname'))
    print(kwargs.get('lname'))
```

```python
greetings('Hello!', fname='Daniel', lname='Chen')
```

Hello!
Daniel
Chen

## 范围和生成器

Python 的 `range()` 函数允许用户通过提供起始值、结束值以及（如果需要）步长值来创建一个值序列。它与附录 L 中的切片语法非常相似。默认情况下，如果我们给 `range()` 一个数字，这个函数将创建一个从 0 开始的值序列。

```python
# create a range of 5
r = range(5)
```

然而，`range()` 函数并不只是返回一个数字列表。在 Python 3 中，它实际上返回一个生成器。

```python
print(r)
```

```
range(0, 5)
```

```python
print(type(r))
```

```
<class 'range'>
```

如果我们想要一个实际的 `list` 范围，我们可以将生成器转换为列表。

```python
lr = list(range(5))
print(lr)
```

```
[0, 1, 2, 3, 4]
```

在你决定转换生成器之前，你应该仔细考虑你打算用它做什么。如果你打算创建一个生成器来遍历一组数据（附录 M），那么就没有必要转换生成器。

```python
for i in lr:
    print(i)
```

0
1
2
3
4

生成器动态创建序列中的下一个值。因此，在使用生成器之前，不需要将其全部内容加载到内存中。由于生成器只知道当前位置以及如何计算序列中的下一个项目，你不能第二次使用生成器。

以下示例来自 Python 内置的 `itertools` 库。它创建了提供给函数的值的笛卡尔积。

点击此处查看代码图片

```python
import itertools
prod = itertools.product([1, 2, 3], ['a', 'b', 'c'])

for i in prod:
    print(i)
```

(1, 'a')
(1, 'b')
(1, 'c')
(2, 'a')
(2, 'b')
(2, 'c')
(3, 'a')
(3, 'b')
(3, 'c')

如果你需要再次使用笛卡尔积，那么你必须重新创建生成器对象，或者将生成器转换为更静态的东西（例如，一个列表）。

点击此处查看代码图片

```python
# this will not work because we already used this generator
for i in prod:
    print(i)

# create a new generator
prod = itertools.product([1, 2, 3], ['a', 'b', 'c'])
for i in prod:
    print(i)
```

(1, 'a')
(1, 'b')
(1, 'c')
(2, 'a')
(2, 'b')
(2, 'c')
(3, 'a')
(3, 'b')
(3, 'c')

如果你只是创建一个只迭代一次的东西，不将其转换为 `list` 对象将为你节省大量计算机内存，因为 Python 会边运行边创建对象，而不是试图一次性存储整个内容。

## 多重赋值

Python 中的多重赋值是一种语法糖。它为程序员提供了一种简洁表达事物的能力，同时使这些信息更易于表达和被他人理解。

举个例子，我们使用一个值列表。

```python
l = [1, 2, 3]
```

如果我们想为这个列表的每个元素分配一个变量，我们可以对列表进行切片并赋值。

```python
a = l[0]
b = l[1]
c = l[2]
```

```python
print(a)
```

```
1
```

```python
print(b)
```

```
2
```

```python
print(c)
```

```
3
```

使用多重赋值，如果右侧的语句是某种容器，我们可以直接将其值分配给左侧的多个变量。因此，前面的代码可以重写如下：

```python
a1, b1, c1 = 1, 2, 3
print(a1)
print(b1)
print(c1)
```

```
1
2
3
```

多重赋值在绘制数据时生成图形和坐标轴时经常使用。

点击此处查看代码图片

```python
import matplotlib.pyplot as plt
f, ax = plt.subplots()
```

![](img/40fbfad1997b6b2e34eabc47ea9ee547_711_0.png)

这个单行命令将创建图形和坐标轴。其他用例可以在以下 Stack Overflow 问题中看到：[https://stackoverflow.com/questions/5182573/multiple-assignment-semantics](https://stackoverflow.com/questions/5182573/multiple-assignment-semantics)

## Numpy ndarray

`numpy` 库<sup>1</sup>赋予 Python 处理矩阵和数组的能力。

1. https://numpy.org/doc/stable/

```python
import numpy as np
```

Pandas 最初是作为 `numpy.ndarray` 的扩展而出现的，提供了更多适合数据分析的功能。从那时起，Pandas 已经发展到不应再被视为 `numpy` 数组的集合，因为这两个库是不同的。

点击此处查看代码图片

```python
import pandas as pd

df = pd.read_csv('data/concat_1.csv')
print(df)
```

```
   A  B  C  D
0  a0 b0 c0 d0
1  a1 b1 c1 d1
2  a2 b2 c2 d2
3  a3 b3 c3 d3
```

如果你确实需要从 `Series` 或 `DataFrame` 中获取 `numpy.ndarray` 值，可以使用 `values` 属性。

点击此处查看代码图片

```python
a = df['A']
print(a)
```

```
0    a0
1    a1
2    a2
3    a3
Name: A, dtype: object
```

```python
print(type(a))
```

```
<class 'pandas.core.series.Series'>
```

```python
print(a.values)
```

```
['a0' 'a1' 'a2' 'a3']
```

```python
print(type(a.values))
```

```
<class 'numpy.ndarray'>
```

这在 Pandas 中清理数据时特别有用。然后你可以将新清理的数据用于其他不完全支持 `Series` 和 `DataFrame` 对象的 Python 库。Software-Carpentry Python Inflammation 课程²使用了 `numpy`，可以作为学习该库和 Python 整体的另一个好参考。

2. https://swcarpentry.github.io/python-novice-inflammation/

## 类

Python 是一种面向对象的语言，这意味着你创建或使用的任何东西都是一个“类”。类允许程序员将相关的函数和方法组合在一起。在 Pandas 中，`Series` 和 `DataFrame` 是类，每个类都有自己的属性（例如 `.shape`）和方法（例如 `.apply()`）。虽然本书的目的不是讲授面向对象编程课程，但我希望快速介绍类，希望这些信息能帮助你浏览官方文档并理解事物为何如此。

类的好处在于程序员可以根据自己的目的定义任何类。以下类表示一个人。每个人都有一个名字（`fname`）、一个姓氏（`lname`）和一个年龄（`age`）。当这个人庆祝生日（`celebrate_birthday`）时，年龄增加 1。

点击此处查看代码图片

```python
class Person(object):
    def __init__(self, fname, lname, age):
        self.fname = fname
        self.lname = lname
        self.age = age

    def celebrate_birthday(self):
        self.age += 1
        return(self)
```

创建了 `Person` 类后，我们可以在代码中使用它。让我们创建一个 `Person` 实例。

点击此处查看代码图片

```python
ka = Person(fname='King', lname='Arthur',
            age=39)
```

这创建了一个 Person——King Arthur，年龄 39 岁——并将其保存到名为 ka 的变量中。然后我们可以从 ka 获取一些属性（注意属性不是函数或方法，所以它们没有圆括号）。

```python
print(ka.fname)
```

```
King
```

```python
print(ka.lname)
```

```
Arthur
```

```python
print(ka.age)
```

```
39
```

最后，我们可以调用类上的方法来增加年龄。

```python
ka.celebrate_birthday()
print(ka.age)
```

```
40
```

Pandas Series 和 DataFrame 对象是我们 Person 类的更复杂版本。不过，一般概念是相同的。我们可以将任何新类实例化为一个变量，并访问其属性或调用其方法。

## SettingWithCopyWarning

`SettingWithCopyWarning` 只是一个警告，所以你的代码仍然会运行并产生结果。但是，如果你确实看到这个警告，它是一个“代码异味”，表明你可能需要重写代码中的某些部分。

让我们使用一个小型示例数据集来重现这个警告。

点击此处查看代码图片

```python
import pandas as pd

dat = pd.read_csv("data/concat_1.csv")
print(dat)
```

```
   A   B   C   D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
2  a2  b2  c2  d2
3  a3  b3  c3  d3
```

### T.1 修改数据子集

对数据进行子集选择以获取所需值，然后对该子集进行更改，这是非常常见的。

点击此处查看代码图片

```python
subset = dat[["A", "C"]]
print(subset)
```

```
   A  C
0 a0 c0
1 a1 c1
2 a2 c2
3 a3 c3
```

```python
# 这将触发警告
subset["new"] = ["bunch", "of", "new", "values"]
print(subset)
```

```
   A  C     new
0 a0 c0  bunch
1 a1 c1      of
2 a2 c2    new
3 a3 c3 values
```

```
/var/folders/2b/qckmp39n7qn1dh0tpcm8g89w0000gn/T/ipykernel_29772/
4023129152.py:2: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice
from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value
instead
```

```
See the caveats in the documentation:
https://pandas.pydata.org/
pandas-docs/stable/user_guide/indexing.html#returning-a-
view-versus-a-copy
    subset["new"] = ["bunch", "of", "new", "values"]
```

这涉及到 Python 如何通过引用传递内容，因此 Pandas *无法确定*你是在处理原始数据框的子集副本，还是想对原始数据框进行更改。

我们修复这个问题的方法是在处理计划修改的数据子集时要明确。

点击此处查看代码图片

```python
subset = dat[["A", "C"]].copy() # 显式复制
print(subset)
```

```
   A  C
0 a0 c0
1 a1 c1
2 a2 c2
3 a3 c3
```

```python
# 不再有警告！
subset["new"] = ["bunch", "of", "new", "values"]
print(subset)
```

```
   A  C     new
0 a0 c0  bunch
1 a1 c1     of
2 a2 c2    new
3 a3 c3 values
```

在较长的分析和数据处理脚本中，`SettingWithCopyWarning` 并不总是“靠近”子集选择发生的地方，因此你可能需要回溯代码以找到你对数据集进行复制的位置。在教科书中有几处我们进行了 `.copy()` 调用。这是为了避免 SettingWithCopyWarning。

### T.2 替换值

当你想替换数据框中的特定值时，请确保在单个 `.loc[]` 或 `.iloc[]` 调用中完成整个替换。

点击此处查看代码图片

```python
# 重置我们的数据
dat = pd.read_csv("data/concat_1.csv")
print(dat)
```

```
    A   B   C   D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
2  a2  b2  c2  d2
3  a3  b3  c3  d3
```

如果你分步筛选行和列，你也会遇到 SettingWithCopyWarning。

点击此处查看代码图片

```python
# 想要替换 c2 值
# 筛选行并单独选择列
dat.loc[dat["C"] == "c2"]["C"] = "new value"

print(dat)
```

```
    A   B   C   D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
2  a2  b2  c2  d2
3  a3  b3  c3  d3
```

```
/var/folders/2b/qckmp39n7qn1dh0tpcm8g89w0000gn/T/ipykernel_29772/3306879196.py:3: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation:
https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
```

```python
dat.loc[dat["C"] == "c2"]["C"] = "new value"
```

相反，你应该在单个步骤中完成整个替换。

点击此处查看代码图片

```python
dat = pd.read_csv("data/concat_1.csv")
dat.loc[dat["C"] == "c2", ["C"] ] = "new value"
print(dat)
```

```
    A   B          C   D
0  a0  b0       c0  d0
1  a1  b1       c1  d1
2  a2  b2  new value  d2
3  a3  b3       c3  d3
```

### T.3 更多资源

更多详情，可参考 Benjamin Pryke 为 Dataquest 撰写的精彩博文，其中详细讲解了此警告：
https://www.dataquest.io/blog/settingwithcopywarning/

Data School 的 Kevin Markham 也有一段关于此主题的精彩 YouTube 视频，题为 *如何避免 pandas 中的 SettingWithCopyWarning*：
https://www.youtube.com/watch?v=4R4WsDJ-KVc

## 方法链

Python 中的对象通常具有修改现有对象的方法。这意味着我们可以连续调用方法，而无需将结果保存到中间变量中。
如果我们使用附录 S 中的同一个 `Person` 类。

点击此处查看代码图片

```
class Person(object):
    def __init__(self, fname, lname, age):
        self.fname = fname
        self.lname = lname
        self.age = age

    def celebrate_birthday(self):
        self.age += 1
        return(self)
```

如果我们想让这个人连续过两次生日，可以使用方法链。

点击此处查看代码图片

```
ka = Person(fname='King', lname='Arthur',
age=39)
print(ka.age)
```

```
# King Arthur has 2 birthdays in a row!
ka.celebrate_birthday().celebrate_birthday()
```

<__main__.Person at 0x1039903a0>

```
print(ka.age)
```

41

我们可以在第 4.3 节中对天气数据进行整理时，在 Pandas 中做类似的事情。

点击此处查看代码图片

```
import pandas as pd

weather = pd.read_csv('data/weather.csv')
print(weather.head())
```

```
id year month element d1 d2 d3 d4
d5 d6 ... \n0 MX17004 2010 1 tmax NaN NaN NaN NaN
NaN NaN ...
1 MX17004 2010 1 tmin NaN NaN NaN NaN
NaN NaN ...
2 MX17004 2010 2 tmax NaN 27.3 24.1 NaN
NaN NaN ...
3 MX17004 2010 2 tmin NaN 14.4 14.4 NaN
NaN NaN ...
4 MX17004 2010 3 tmax NaN NaN NaN NaN
32.1 NaN ...
```

```
    d22   d23  d24  d25  d26  d27  d28  d29   d30  d31
0  NaN   NaN  NaN  NaN  NaN  NaN  NaN  NaN  27.8  NaN
1  NaN   NaN  NaN  NaN  NaN  NaN  NaN  NaN  14.5  NaN
2  NaN  29.9  NaN  NaN  NaN  NaN  NaN  NaN   NaN  NaN
3  NaN  10.7  NaN  NaN  NaN  NaN  NaN  NaN   NaN  NaN
4  NaN   NaN  NaN  NaN  NaN  NaN  NaN  NaN   NaN  NaN

[5 rows x 35 columns]
```

我们首先需要对日期进行 `.melt()`，然后进行 `.pivot_table()`，最后进行 `.reset_index()`。我们不必将每个步骤分开执行，而是可以像结果自身返回一样进行操作。

点击此处查看代码图片

```
weather_tidy = (
    weather
    .melt(
        id_vars=["id", "year", "month",
                 "element"],
        var_name="day",
        value_name="temp",
    )
    .pivot_table(
        index=["id", "year", "month", "day"],
        columns="element",
        values="temp",
    )
    .reset_index()
)

print(weather_tidy)
```

| element | id | year | month | day | tmax | tmin |
|---|---|---|---|---|---|---|
| 0 | MX17004 | 2010 | 1 | d30 | 27.8 | 14.5 |
| 1 | MX17004 | 2010 | 2 | d11 | 29.7 | 13.4 |
| 2 | MX17004 | 2010 | 2 | d2 | 27.3 | 14.4 |
| 3 | MX17004 | 2010 | 2 | d23 | 29.9 | 10.7 |
| 4 | MX17004 | 2010 | 2 | d3 | 24.1 | 14.4 |
| ... | ... | ... | ... | ... | ... | ... |
| 28 | MX17004 | 2010 | 11 | d27 | 27.7 | 14.2 |
| 29 | MX17004 | 2010 | 11 | d26 | 28.1 | 12.1 |
| 30 | MX17004 | 2010 | 11 | d4 | 27.2 | 12.0 |
| 31 | MX17004 | 2010 | 12 | d1 | 29.9 | 13.8 |
| 32 | MX17004 | 2010 | 12 | d6 | 27.8 | 10.5 |

[33 rows x 6 columns]

## V 计时代码

如果你在 IPython 实例（例如 Jupyter Notebook、Jupyter Lab 或直接使用 IPython）中运行 Python，你可以使用“魔法”命令轻松执行非 Python 任务。
魔法命令通过 % 或 %% 调用。在 Jupyter Notebook 中，`%timeit` 将对一行代码计时，而 `%%timeit` 将对整个代码单元格计时。
让我们对第 5 章中的不同向量化方法进行计时。

点击此处查看代码图片

```
import pandas as pd
import numpy as np
import numba

def avg_2(x, y):
    return (x + y) / 2

@np.vectorize
def v_avg_2_mod(x, y):
    """Calculate the average, unless x is 20
    Same as before, but we are using the vectorize decorator
    """
    if (x == 20):
        return(np.NaN)
    else:
        return (x + y) / 2

@numba.vectorize
def v_avg_2_numba(x, y):
    """Calculate the average, unless x is 20
    Using the numba decorator.
    """
    # we now have to add type information to our function
    if (int(x) == 20):
        return(np.NaN)
    else:
        return (x + y) / 2

df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
a   b
0  10  20
1  20  30
2  30  40
```

对不同方法进行计时。

点击此处查看代码图片

```
%%timeit
avg_2(df['a'], df['b'])
```

67.1 µs ± 12.7 µs per loop (mean ± std. dev. of 7 runs, 10,000 loops each)

```
%%timeit
v_avg_2_mod(df['a'], df['b'])
```

16.6 µs ± 1.05 µs per loop (mean ± std. dev. of 7 runs, 100,000 loops each)

```
%%timeit
v_avg_2_numba(df['a'].values, df['b'].values)
```

3.92 µs ± 632 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)

第一种方法甚至不如我们创建的自定义函数灵活。如果你进行数学计算，可以通过更换使用的库来获得性能提升。否则，使用 `vectorize()` 也可以帮助你编写更具可读性的 `apply` 代码。

## 字符串格式化

### W.1 C 风格

Python 中执行字符串格式化的一种较旧方法是使用 % 运算符。这遵循 C printf 风格的格式化。`str.format()` 方法（附录第 W.2 节）优于 C 风格格式化，如果你使用 Python 3.6+，则应使用第 11.4 节中描述的格式化字符串字面量（f-strings）。尽管如此，你可能仍会看到使用这种格式化风格的代码示例。

我们不会过多深入讨论此方法，但这里有一些使用 C printf 风格格式化重新创建的第 11.4 节示例。

对于数字，我们可以使用 %d 占位符，这里的 d 代表整数数字。

点击此处查看代码图片

```
s = 'I only know %d digits of pi' % 7
print(s)
```

I only know 7 digits of pi

对于字符串，我们可以使用 s 占位符。注意字符串模式使用圆括号 ( )，而不是花括号 { }。传递的变量是一个 Python 字典，它使用 { }。

点击此处查看代码图片

```
print(
    "Some digits of %(cont)s: %(value).2f"
    % {"cont": "e", "value": 2.718}
)
```

Some digits of e: 2.72

### W.2 字符串格式化：.format() 方法

格式化字符串语法¹ 在 Python 3.6 中被格式化字符串字面量（即 f-strings）取代。

1. https://docs.python.org/3/library/string.html#formatstrings

要使用 `.format()` 格式化字符串，你本质上是编写一个带有特殊占位符字符 `{ }` 的字符串，并在该字符串上调用 `.format()` 方法以将值插入占位符。

```
var = 'flesh wound'
s = "It's just a {}!"

print(s.format(var))
```

It's just a flesh wound!

```
print(s.format('scratch'))
```

It's just a scratch!

占位符也可以多次引用变量。

点击此处查看代码图片

```
# using variables multiple times by index
s = """Black Knight: 'Tis but a {0}.
King Arthur: A {0}? Your arm's off!
"""
print(s.format('scratch'))
```

Black Knight: 'Tis but a scratch.
King Arthur: A scratch? Your arm's off!

你也可以为占位符指定一个变量名。

点击此处查看代码图片

```
s = 'Hayden Planetarium Coordinates: {lat},
{lon}'
print(s.format(lat='40.7815° N', lon='73.9733°
W'))
```

Hayden Planetarium Coordinates: 40.7815° N,
73.9733° W

### W.3 数字格式化

数字也可以进行格式化。

点击此处查看代码图片

```
print('Some digits of pi:
{}'.format(3.14159265359))
```

Some digits of pi: 3.14159265359

你甚至可以格式化数字并使用千位分隔符。

点击此处查看代码图片

```
print(
    "In 2005, Lu Chao of China recited {:,} digits
    of pi".format(67890)
)
```

In 2005, Lu Chao of China recited 67,890 digits of pi

数字可以用于执行计算并格式化为特定的小数位数。这里我们可以计算一个比例并将其格式化为百分比。

点击此处查看代码图片

```
# the 0 in {0:.4} and {0:.4%} refer to the 0
# index in this format
# the .4 refers to how many decimal values, 4
# if we provide a %, it will format the decimal
# as a percentage
print(
    "I remember {0:.4} or {0:.4%} of what Lu Chao
    recited".format(
        7 / 67890
    )
)
```

I remember 0.0001031 or 0.0103% of what Lu Chao recited

最后，你可以使用字符串格式化来用零填充数字，类似于字符串上的 zfill 工作方式。在处理数据时，当处理被读取为数字但应为字符串的 ID 号时，此方法可能很有用。

点击此处查看代码图片

```
# 第一个0指的是此格式中的索引
# 第二个0指的是要填充的字符
# 这里的5指的是总共有多少个字符
# d表示将使用数字
# 用0填充数字，使整个字符串有5个字符
print("My ID number is {0:05d}".format(42))
```

我的身份证号码是 00042

## 条件语句（if-elif-else）

条件语句允许你的脚本或程序具有“控制流”。我们可以选择使用 `if`、`elif` 和 `else` 语句。
让我们将这些示例组合成一个流行的编程面试问题的简化版本：Fizz Buzz。
如果我们想检查的数字是2的倍数，我们想打印"fizz"。我们可以使用Python中的取模运算符`%`来获取一个数除以另一个数后的余数。因此，如果一个数除以2的余数（即模）为0，那么它就是2的倍数。如果该语句为真，它将运行该`if`块中的代码（由缩进表示）。

```
my_num = 4

if my_num % 2 == 0:
    print("fizz")
```

fizz

如果我们把多个`if`语句放在一起，它将按顺序运行每一个。

```
my_num = 4

if my_num % 2 == 0:
    print("fizz")
if my_num % 4 == 0:
    print("buzz")
```

fizz
buzz

```
my_num = 6

if my_num % 3 == 0:
    print("fizz")
if my_num % 4 == 0:
    print("buzz")
```

fizz

有时我们只希望代码运行第一个为`True`的语句。如果我们只关心其中一个条件，并且不想进行不必要的计算，这会很有用。我们可以将后续条件放在`elif`（代表“else if”）块中。

```
my_num = 4

if my_num % 2 == 0:
    print("fizz")
elif my_num % 4 == 0:
    print("buzz")
```

fizz

最后，我们可以使用`else`块来捕获所有前面条件都不为`True`的结果。

点击此处查看代码图片

```
my_num = 7

if my_num % 2 == 0:
    print("fizz")
elif my_num % 4 == 0:
    print("buzz")
else:
    print("Not multiple of 2 or 4.")
```

不是2或4的倍数。

## 纽约ACS逻辑回归示例

点击此处查看代码图片

```
import pandas as pd

acs = pd.read_csv('data/acs_ny.csv')
print(acs.columns)
```

```
Index(['Acres', 'FamilyIncome', 'FamilyType',
       'NumBedrooms', 'NumChildren',
       'NumPeople', 'NumRooms', 'NumUnits',
       'NumVehicles', 'NumWorkers',
       'OwnRent', 'YearBuilt', 'HouseCosts',
       'ElectricBill', 'FoodStamp',
       'HeatingFuel', 'Insurance', 'Language'],
      dtype='object')
```

```
print(acs.head())
```

```
  Acres  FamilyIncome  FamilyType  NumBedrooms  NumChildren  NumPeople
0  1-10           150     Married            4            1          3
1  1-10           180  Female Head            3            2          4
2  1-10           280  Female Head            4            0          2
3  1-10           330  Female Head            2            1          2
4  1-10           330    Male Head            3            1          2
```

| 编号 | 英亩数 | 家庭收入 | 家庭类型 | 卧室数 | 子女数 | 人数 | 房间数 | 单元数 | 车辆数 | 工人数 | 拥有/租赁 | 建造年份 | 住房成本 | 电费 | 食品券 | 取暖燃料 | 保险 | 语言 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1-10 | 150 | 已婚 | 4 | 1 | 3 | 9 | 独栋住宅 | 1 | 0 | 按揭贷款 | 1950-1959 | 1800 | 90 | 否 | 燃气 | 2500 | 英语 |
| 1 | 1-10 | 180 | 女性户主 | 3 | 2 | 4 | 6 | 独栋住宅 | 2 | 0 | 租赁 | 1939年以前 | 850 | 90 | 否 | 石油 | 0 | 英语 |
| 2 | 1-10 | 280 | 女性户主 | 4 | 0 | 2 | 8 | 独栋住宅 | 3 | 1 | 按揭贷款 | 2000-2004 | 2600 | 260 | 否 | 石油 | 6600 | 其他 |
| 3 | 1-10 | 330 | 女性户主 | 2 | 1 | 2 | 4 | 独栋住宅 | 1 | 0 | 租赁 | 1950-1959 | 1800 | 140 | 否 | 石油 | 0 | 英语 |
| 4 | 1-10 | 330 | 男性户主 | 3 | 1 | 2 | 5 | 联排住宅 | 1 | 0 | 按揭贷款 | 1939年以前 | 860 | 150 | 否 | 燃气 | 660 | 西班牙语 |

为了对这些数据建模，我们首先需要创建一个二元响应变量。这里我们将`FamilyIncome`变量拆分为一个二元变量。

点击此处查看代码图片

```
acs["ge150k"] = pd.cut(
    acs["FamilyIncome"],
    [0, 150000, acs["FamilyIncome"].max()],
    labels=[0, 1],
)

acs["ge150k_i"] = acs["ge150k"].astype(int)
print(acs["ge150k_i"].value_counts())
```

0 18294
1 4451
Name: ge150k_i, dtype: int64

> **注意**
我们使用`.cut()`函数对`FamilyIncome`变量进行分箱的截断值是任意的。

通过这样做，我们创建了一个二元（0/1）变量。

点击此处查看代码图片

```
acs.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 22745 entries, 0 to 22744
Data columns (total 20 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   Acres             22745 non-null  object
 1   FamilyIncome      22745 non-null  int64
 2   FamilyType        22745 non-null  object
 3   NumBedrooms       22745 non-null  int64
 4   NumChildren       22745 non-null  int64
 5   NumPeople         22745 non-null  int64
 6   NumRooms          22745 non-null  int64
 7   NumUnits          22745 non-null  object
 8   NumVehicles       22745 non-null  int64
 9   NumWorkers        22745 non-null  int64
 10  OwnRent           22745 non-null  object
 11  YearBuilt         22745 non-null  object
 12  HouseCosts        22745 non-null  int64
 13  ElectricBill      22745 non-null  int64
 14  FoodStamp         22745 non-null  object
 15  HeatingFuel       22745 non-null  object
 16  Insurance         22745 non-null  int64
 17  Language          22745 non-null  object
 18  ge150k            22745 non-null  category
 19  ge150k_i          22745 non-null  int64
dtypes: category(1), int64(11), object(8)
memory usage: 3.3+ MB
```

让我们用示例中将要使用的列来子集化我们的数据。

点击此处查看代码图片

```
acs_sub = acs[
    [
        "ge150k_i",
        "HouseCosts",
        "NumWorkers",
        "OwnRent",
        "NumBedrooms",
        "FamilyType",
    ]
].copy()

print(acs_sub)
```

```
       ge150k_i  HouseCosts  NumWorkers     OwnRent  NumBedrooms     FamilyType
0             0        1800           0    Mortgage            4        Married
1             0         850           0      Rented            3    Female Head
2             0        2600           1    Mortgage            4    Female Head
3             0        1800           0      Rented            2    Female Head
4             0         860           0    Mortgage            3      Male Head
...           ...         ...         ...         ...          ...            ...
22740         1        1700           2    Mortgage            5        Married
22741         1        1300           2    Mortgage            4        Married
22742         1         410           3    Mortgage            4        Married
22743         1        1600           3    Mortgage            3        Married
22744         1        6500           2    Mortgage            4        Married

[22745 rows x 6 columns]
```

```
import statsmodels.formula.api as smf

# 我们将公式字符串拆分以适应页面
model = smf.logit(
    "ge150k_i ~ HouseCosts + NumWorkers + OwnRent + NumBedrooms + FamilyType",
    data=acs_sub,
)

results = model.fit()
```

优化成功终止。
当前函数值：0.391651
迭代次数：7

```
print(results.summary())
```

```
                           Logit回归结果
==============================================================================
因变量:              ge150k_i   观测数:                22745
模型:                          Logit   残差自由度:                    22737
方法:                           MLE   模型自由度:                            7
日期:                Thu, 01 Sep 2022   伪R方:                  0.2078
时间:                        01:57:02   对数似然值:                -8908.1
收敛:                       True   空模型对数似然值:                       -11244.
协方差类型:            nonrobust   似然比检验p值:                 0.000
==============================================================================
==============================================================================
                          系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
截距             -5.8081      0.120    -48.456      0.000      -6.043      -5.573
OwnRent[T.Outright]    1.8276      0.208      8.782      0.000       1.420       2.236
OwnRent[T.Rented]     -0.8763      0.101     -8.647      0.000      -1.075      -0.678
FamilyType[T.Male Head]  0.2874      0.150      1.913      0.056      -0.007       0.582
FamilyType[T.Married]  1.3877      0.088     15.781      0.000       1.215       1.560
HouseCosts             0.0007    1.72e-05     42.453      0.000       0.001       0.001
NumWorkers             0.5873      0.026     22.393      0.000       0.536       0.639
NumBedrooms            0.2365      0.017     13.985      0.000       0.203       0.270
==============================================================================
==============================================================================
```

import statsmodels.formula.api as smf

# 我们将公式字符串拆分以适应页面显示
model = smf.logit(
    "ge150k_i ~ HouseCosts + NumWorkers + OwnRent + NumBedrooms + FamilyType",
    data=acs_sub,
)

results = model.fit()

Optimization terminated successfully.
Current function value: 0.391651
Iterations 7

print(results.summary())

Logit Regression Results
==============================================================================
Dep. Variable:              ge150k_i   No. Observations:               22745
Model:                          Logit   Df Residuals:                   22737
Method:                           MLE   Df Model:                           7
Date:                Thu, 01 Sep 2022   Pseudo R-squ.:                  0.2078
Time:                        01:57:02   Log-Likelihood:                -8908.1
converged:                       True   LL-Null:                       -11244.
Covariance Type:            nonrobust   LLR p-value:                 0.000
==============================================================================
coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     -5.8081      0.120    -48.456      0.000      -6.043      -5.573
OwnRent[T.Outright]    1.8276      0.208      8.782      0.000       1.420       2.236
OwnRent[T.Rented]     -0.8763      0.101     -8.647      0.000      -1.075      -0.678
FamilyType[T.Male Head]    0.2874      0.150      1.913      0.056      -0.007       0.582
FamilyType[T.Married]    1.3877      0.088     15.781      0.000       1.215       1.560
HouseCosts      0.0007    1.72e-05     42.453      0.000       0.001       0.001
NumWorkers      0.5873      0.026     22.393      0.000       0.536       0.639
NumBedrooms      0.2365      0.017     13.985      0.000       0.203       0.270
==============================================================================

import numpy as np

# 对我们的结果取指数
odds_ratios = np.exp(results.params)
print(odds_ratios)

Intercept 0.003003
OwnRent[T.Outright] 6.219147
OwnRent[T.Rented] 0.416310
FamilyType[T.Male Head] 1.332901
FamilyType[T.Married] 4.005636
HouseCosts 1.000731
NumWorkers 1.799117
NumBedrooms 1.266852
dtype: float64

print(acs.OwnRent.unique())

['Mortgage' 'Rented' 'Outright']

# Y.0.1 使用 sklearn

点击此处查看代码图像

predictors = pd.get_dummies(acs_sub.iloc[:, 1:],
    drop_first=True)
print(predictors)

HouseCosts NumWorkers NumBedrooms OwnRent_Outright OwnRent_Rented
0 1800 0 4 0 0
1 850 0 3 0 1
2 2600 1 4 0 0
3 1800 0 2 0 1
4 860 0 3 0 0
... ... ... ... ... ...
22740 1700 2 5 0 0
22741 1300 2 4 0 0
22742 410 3 4 0 0
22743 1600 3 3 0 0
22744 6500 2 4 0 0

FamilyType_Male Head FamilyType_Married
0 0 1
1 0 0
2 0 0
3 0 0
4 1 0
... ... ...
22740 0 1
22741 0 1
22742 0 1
22743 0 1
22744 0 1

[22745 rows x 7 columns]

from sklearn import linear_model
lr = linear_model.LogisticRegression()

results = lr.fit(X = predictors, y =
acs['ge150k_i'])

/Users/danielchen/.pyenv/versions/3.10.4/envs/pfe_book/lib/python3.10/site-packages/sklearn/linear_model/_logistic.py:444: ConvergenceWarning: lbfgs failed to converge (status=1): STOP: TOTAL NO. of ITERATIONS REACHED LIMIT.
Increase the number of iterations (max_iter) or scale the data as shown in:
https://scikit-learn.org/stable/modules/preprocessing.html
Please also refer to the documentation for alternative solver options:
https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
n_iter_i = _check_optimize_result(

我们也可以用同样的方式获取系数。

点击此处查看代码图像

print(results.coef_)

[[ 5.83764740e-04  7.29381775e-01  2.82543789e-01
  7.03519146e-02
 -2.11748592e+00 -1.02984936e+00  2.50310160e-01]]

我们也可以获取截距。

print(results.intercept_)

[-4.82088401]

我们可以用更美观的格式打印结果。

点击此处查看代码图像

values = np.append(results.intercept_,
results.coef_)

# 获取值的名称
names = np.append("intercept",
predictors.columns)

# 将所有内容放入一个带标签的数据框中
results = pd.DataFrame(
    values,
    index=names,
    columns=["coef"], # 这里需要方括号
)

print(results)

coef
intercept -4.820884
HouseCosts 0.000584
NumWorkers 0.729382
NumBedrooms 0.282544
OwnRent_Outright 0.070352
OwnRent_Rented -2.117486
FamilyType_Male Head -1.029849
FamilyType_Married 0.250310

为了解释我们的系数，我们仍然需要对值取指数。

点击此处查看代码图像

results['or'] = np.exp(results['coef'])
print(results)

coef or
intercept -4.820884 0.008060
HouseCosts 0.000584 1.000584
NumWorkers 0.729382 2.073798
NumBedrooms 0.282544 1.326500
OwnRent_Outright 0.070352 1.072886
OwnRent_Rented -2.117486 0.120334
FamilyType_Male Head -1.029849 0.357061
FamilyType_Married 0.250310 1.284424

# 在 R 中复现结果

准备本节使用的数据。

点击此处查看代码图像

library(MASS)

library(tidyverse)
library(tidymodels)

library(pscl)

# 加载小费数据
tips <- readr::read_csv("data/tips.csv")

# 加载泰坦尼克号数据
titanic <- readr::read_csv("data/titanic.csv")

# 选择列并删除缺失值
titanic_sub <- titanic %>%
  dplyr::select(survived, sex, age, embarked) %>%
  tidyr::drop_na()

# 加载 ACS 数据并修复数据类型
acs <- readr::read_csv("data/acs_ny.csv") %>%
  dplyr::mutate( # 数据加载方式与 pandas 不同
    NumChildren = as.integer(NumChildren),
    FamilyIncome = as.numeric(FamilyIncome),
    NumBedrooms = as.numeric(NumBedrooms),
    HouseCosts = as.numeric(HouseCosts),
    ElectricBill = as.numeric(ElectricBill),
    NumVehicles = as.numeric(NumVehicles)
)

## Z.1 线性回归

点击此处查看代码图像

r_lm <- lm(tip ~ total_bill, data = tips)
print(summary(r_lm))

Call:
lm(formula = tip ~ total_bill, data = tips)

Residuals:
    Min      1Q  Median      3Q     Max 
-3.1982 -0.5652 -0.0974  0.4863  3.7434 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  0.920270   0.159735   5.761 2.53e-08 ***
total_bill   0.105025   0.007365  14.260  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 1.022 on 242 degrees of freedom
Multiple R-squared:  0.4566,	Adjusted R-squared:  0.4544 
F-statistic: 203.4 on 1 and 242 DF,  p-value: < 2.2e-16

r_lm %>%
  broom::tidy()

# A tibble: 2 x 5
  term        estimate std.error statistic p.value
  <chr>          <dbl>     <dbl>     <dbl>   <dbl>
1 (Intercept)   0.920     0.160      5.76 2.53e- 8
2 total_bill     0.105     0.00736   14.3  6.69e-34

r_lm2 <- lm(tip ~ total_bill + size, data = tips)
print(summary(r_lm2))

Call:
lm(formula = tip ~ total_bill + size, data = tips)

Residuals:
    Min      1Q  Median      3Q     Max 
-2.9279 -0.5547 -0.0852  0.5095  4.0425

系数：
            估计值 标准误 t值    Pr(>|t|)    
(Intercept)  0.668945   0.193609   3.455 0.00065 ***
total_bill   0.092713   0.009115  10.172  < 2e-16 ***
size         0.192598   0.085315   2.258 0.02487 *  
---
显著性代码：  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

残差标准误：1.014，自由度为241
多元R平方：0.4679，调整后R平方：0.4635
F统计量：105.9，自由度为2和241，p值：< 2.2e-16

```r
r_lm2 %>%
  broom::tidy()
```

```
# A tibble: 3 x 5
  term        estimate std.error statistic p.value
  <chr>          <dbl>     <dbl>     <dbl>   <dbl>
1 (Intercept)   0.669     0.194      3.46 6.50e- 4
2 total_bill     0.0927    0.00911   10.2  1.88e-20
3 size           0.193     0.0853     2.26 2.49e- 2
```

```r
r_lm3 <- lm(
  tip ~ total_bill + size + sex + smoker + day +
  time, data = tips
)
print(summary(r_lm3))
```

Call:
lm(formula = tip ~ total_bill + size + sex +
smoker + day + time,
    data = tips)

Residuals:
    Min      1Q  Median      3Q     Max
-2.8475 -0.5729 -0.1026  0.4756  4.1076

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  0.803817   0.352702   2.279   0.0236 *  
total_bill   0.094487   0.009601   9.841   <2e-16 ***
size         0.175992   0.089528   1.966   0.0505 .  
sexMale     -0.032441   0.141612  -0.229   0.8190    
smokerYes   -0.086408   0.146587  -0.589   0.5561    
daySat      -0.121458   0.309742  -0.392   0.6953    
daySun      -0.025481   0.321298  -0.079   0.9369    
dayThur     -0.162259   0.393405  -0.412   0.6804    
timeLunch    0.068129   0.444617   0.153   0.8783    
---
Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 1.024 on 235 degrees of freedom
Multiple R-squared:  0.4701,	Adjusted R-squared:  0.452
F-statistic: 26.06 on 8 and 235 DF,  p-value: < 2.2e-16

```r
r_lm3 %>%
  broom::tidy()
```

```
# A tibble: 9 x 5
  term          estimate std.error statistic  p.value
  <chr>            <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)     0.804     0.353      2.28  2.36e- 2
2 total_bill       0.0945    0.00960    9.84  2.34e-19
3 size             0.176     0.0895     1.97  5.05e- 2
4 sexMale         -0.0324    0.142     -0.229 8.19e- 1
5 smokerYes       -0.0864    0.147     -0.589 5.56e- 1
6 daySat          -0.121     0.310     -0.392 6.95e- 1
7 daySun          -0.0255    0.321     -0.0793 9.37e- 1
8 dayThur         -0.162     0.393     -0.412 6.80e- 1
9 timeLunch        0.0681    0.445      0.153 8.78e- 1
```

## Z.2 逻辑回归

点击此处查看代码图像

```r
# 拟合一个逻辑回归模型
r_logistic_glm <- glm(
  survived ~ sex + age + embarked,
  family = binomial(link = "logit"),
  data = titanic_sub
)

summary(r_logistic_glm)
```

Call:
glm(formula = survived ~ sex + age + embarked,
family =
binomial(link = "logit"),      data = titanic_sub)

Deviance Residuals:
    Min       1Q   Median       3Q      Max  
-2.1185 -0.6498 -0.5972  0.7937  2.1977 

Coefficients:
            Estimate Std. Error z value Pr(>|z|)    
(Intercept)  2.204585   0.321796   6.851 7.34e-12 ***
sexmale      -2.475962   0.190807 -12.976  < 2e-16 ***
age          -0.008079   0.006550  -1.233  0.21746    
embarkedQ    -1.815592   0.535031  -3.393  0.00069 ***
embarkedS    -1.006949   0.236857  -4.251 2.13e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for binomial family taken to be 1)

Null deviance: 960.90 on 711 degrees of freedom
Residual deviance: 726.08 on 707 degrees of freedom
AIC: 736.08

Number of Fisher Scoring iterations: 4

```r
# 获取系数表并计算优势比
res_r_glm <- r_logistic_glm %>%
  broom::tidy() %>%
  dplyr::mutate(odds = exp(estimate) %>%
                  round(6))

res_r_glm
```

```
# A tibble: 5 x 6
  term          estimate std.error statistic  p.value   odds
  <chr>            <dbl>     <dbl>     <dbl>    <dbl>  <dbl>
1 (Intercept)      2.20      0.322      6.85 7.34e-12   9.07
2 sexmale         -2.48      0.191    -13.0  1.67e-38   0.0841
3 age             -0.00808   0.00655   -1.23 2.17e- 1   0.992
4 embarkedQ       -1.82      0.535     -3.39 6.90e- 4   0.163
5 embarkedS       -1.01      0.237     -4.25 2.13e- 5   0.365
```

## Z.3 泊松回归

点击此处查看代码图像

```r
poi <- glm(
  NumBedrooms ~ HouseCosts + OwnRent,
  family=poisson(link = "log"),
  data=acs
)

summary(poi)
```

Call:
glm(formula = NumBedrooms ~ HouseCosts + OwnRent,
    family = poisson(link = "log"),  data = acs)

Deviance Residuals:
    Min       1Q   Median       3Q      Max  
-2.8300  -0.2815  -0.1293   0.2890   2.8142  

Coefficients:
                Estimate Std. Error z value Pr(>|z|)    
(Intercept)    1.139e+00  6.158e-03 184.928   < 2e-16 ***
HouseCosts     6.217e-05  2.958e-06  21.017   < 2e-16 ***
OwnRentOutright -2.659e-01  5.131e-02  -5.182 2.19e-07 ***
OwnRentRented  -1.237e-01  1.237e-02  -9.996   < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for poisson family taken to be 1)

Null deviance: 7479.9 on 22744 degrees of freedom
Residual deviance: 6839.2 on 22741 degrees of freedom
AIC: 76477

Number of Fisher Scoring iterations: 4

```r
poi %>%
  broom::tidy()
```

```
# A tibble: 4 x 5
  term              estimate std.error statistic  p.value
  <chr>                <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)       1.14      0.00616     185.   0       
2 HouseCosts        0.0000622 0.00000296   21.0  4.60e-98
3 OwnRentOutright  -0.266     0.0513       -5.18 2.19e- 7
4 OwnRentRented    -0.124     0.0124      -10.0  1.58e-23
```

### Z.3.1 用于处理过离散的负二项回归

点击此处查看代码图像

```r
od <- MASS::glm.nb(
  NumPeople ~ Acres + NumVehicles,
  data=acs,
  link=log
)
```

Warning in theta.ml(Y, mu, sum(w), w, limit =
control$maxit, trace
= control$trace > : iteration limit reached

Warning in theta.ml(Y, mu, sum(w), w, limit =
control$maxit, trace
= control$trace > : iteration limit reached

```r
summary(od)
```

Call:
MASS::glm.nb(formula = NumPeople ~ Acres +
NumVehicles, data = acs,
    link = log, init.theta = 99662.32096)

Deviance Residuals:
    Min       1Q   Median       3Q      Max
-1.3263 -0.7064 -0.1315  0.3153  5.3101

Coefficients:
            Estimate Std. Error z value Pr(>|z|)    
(Intercept)  1.033460   0.012036   85.865  < 2e-16 ***
Acres10+    -0.025287   0.019301   -1.310    0.19   
AcresSub 1   0.050768   0.009143    5.553 2.81e-08 ***
NumVehicles  0.070067   0.003683   19.023  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for Negative Binomial(99662.32) family taken to be 1)

Null deviance: 12127 on 22744 degrees of freedom
Residual deviance: 11754 on 22741 degrees of freedom
AIC: 80879

Number of Fisher Scoring iterations: 1

Theta: 99662
Std. Err.: 93669
Warning while fitting theta: iteration limit reached

2 x log-likelihood: -80869.33

```r
od %>%
  broom::tidy()
```

```
# A tibble: 4 x 5
  term           estimate std.error statistic p.value
  <chr>             <dbl>     <dbl>     <dbl>   <dbl>
1 (Intercept)     1.03      0.0120      85.9   0     
2 Acres10+       -0.0253    0.0193      -1.31   1.90e- 1
3 AcresSub 1      0.0508    0.00914      5.55   2.81e- 8
4 NumVehicles     0.0701    0.00368     19.0    1.10e-80
```

```r
pm <- glm(
  NumChildren ~ FamilyIncome + FamilyType +
OwnRent,
  family = poisson(link="log"),
  data = acs
)

pchisq(
  2 * (logLik(od) - logLik(pm)),
  df = 1,
  lower.tail = FALSE
)
```

'log Lik.' 1 (df=5)

![](img/40fbfad1997b6b2e34eabc47ea9ee547_764_0.png)

## 索引

## 符号

- +   * 运算符，用于指定模型交互项，324
- {}（花括号），字典语法，397
- %（百分号）运算符，调用魔法命令，427
- +（加号）运算符，向线性模型添加协变量，324
- ()（圆括号）
    - 换行，393–394
    - 元组语法，396
- []（方括号）
    - 字典值，397
    - 获取字符串的第一个字符，230
    - 列表语法，395–396

## 数字

- 二维密度图，88–89

## A

- 聚合（或 `aggregate`）
    - 内置方法的聚合，178–179
    - 计算的聚合，23
    - 函数的聚合，179–182

同时执行多个函数，182–184

单变量分组聚合，176–177

在`aggregate`方法中应用函数的选项，182–184

概述，176

在不运行`aggregate`、`transform`或`filter`的情况下保存groupby对象，190–191

AIC（赤池信息准则），327，329

## 对齐

`DataFrame`，44–45

`Series`，39–42

## Anaconda

命令提示符，381–382

安装程序，373–374

Miniconda，374

包安装，389–390

Python发行版，385

Spyder IDE，382

卸载，374

AnacondaCon会议，364

ANOVA（方差分析），326–327

## Anscombe四重奏

用于数据可视化，65–66，70–71

使用分面绘图，99–100

Apache Arrow，58，280

## apply

概念图，372

创建/使用函数，131–132

跨数据行或列的函数，133

lambda函数，141–142

`numba`库与，140–141

在`DataFrame`上，135–138

在`Series`上，133–135

概述，131

入门，131–132

总结/结论，142

向量化函数，138–141

*args，函数参数，408

## 数组

科学计算栈，359

sklearn库与，286–287

使用，415–416

Arrow，58

用于日期和时间，280

assert，使用检查数据组装，166

assign，使用修改列，50–52

## 赋值

多重赋值，413–414

传递/重新赋值，395–396

## astype方法

将列转换为分类类型，225–226

转换为数值，221–222

将值转换为字符串，220

## 属性

类，417

点表示法与，10–11

Series，35

平均聚类算法，在层次聚类中，353–354

坐标轴，绘图，67–71

# B

条形图，89–91

Bash shell，377–378

BIC（贝叶斯信息准则），327，329

“Python大书”，365

“R大书”，365

## 二进制

用于保存的feather格式，56–57

用于二元响应变量的逻辑回归，297

以二进制格式序列化并保存数据，53

## 双变量统计

在`matplotlib`中，74–76

在`seaborn`中，83–94

## 布尔值（`bool`）

子集化`DataFrame`，43

子集化`Series`，36–39

## 箱线图

用于双变量统计，75–76

创建，114–115

广播，Pandas支持，40–41，44–45

# C

## 计算

`datetime`，257–258

涉及多个变量，191

使用缺失数据（值），215–216

同时执行多个函数，182–184

计时执行，360，427–428

Carpentries，364

CAS（计算机代数系统），359

## `category`

将列转换为，225–226

操作分类数据，226

概述，225

表示分类变量，221

`sklearn`库用于分类变量，291–293

`statsmodels`库用于分类变量，289–291

质心聚类算法，在层次聚类中，353–354

方法链，423–425

## 字符

格式化字符串，430

获取字符串的第一个字符，230

获取字符串的最后一个字符，231–233

切片字符串的多个字母，230

字符串作为字符序列，229

类，417–418

## 聚类

平均聚类算法，353–354

质心聚类算法，353–354

完全聚类算法，352

使用PCA降维，347–351

层次聚类，351–356

k-means，345–351

手动设置阈值，355–356

概述，345

单链接聚类算法，352–353

总结/结论，356

ward聚类算法，354–355

## 代码

性能分析，360

重用，405

风格，393–394

计时执行，360，427–428

强制转换，224–225

冒号（:），在切片语法中的使用，15，399–400

颜色，seaborn中的多变量统计，95–97

## 列

添加，45–47

连接通常，150–151

具有不同索引的连接，153–154

转换为分类，225–226

直接更改，47–50

点表示法提取值，10–11

删除值，52

索引方法，11

使用`assign`修改，50–52

行和列都包含变量，126–129

选择，15–16

单值返回，8–9

切片，18–21

按名称子集化，7–8

按范围子集化，16–18

子集化通常，21–23

使用切片语法子集化，15–16

## 列，包含多个变量

概述，122–123

单独拆分并添加，123–125

单步拆分并组合，125–126

## 列，包含值而非变量

保持多个列固定，120–122

保持一列固定，118–120

概述，118

## 命令行

基本命令，378

Linux，378

Mac，377

概述，377

Windows，377

逗号分隔值。*参见* CSV（逗号分隔值）

`compile`，模式编译，246–247

完全聚类算法，在层次聚类中，352

## 推导式

函数推导式，403–404

列表推导式，158–160

概述，401–402

计算机代数系统（CAS），359

## 连接（concat）

添加列，150–151

添加行，147–150

数据框部分与，146–147

具有不同索引，151–154

连接后的`ignore_index`参数，149–150

跨多个表的观测单元，154–160

概述，146

单步拆分并组合，125–126

概念图，369–372

`concurrent.features`，360

## conda

创建环境，385–387

`install`，374

管理包，389

`update`，390

条件语句，433–434

会议，363–364

置信区间，在线性回归示例中，285

## 容器

`join`方法与，234–235

循环遍历内容，401–402

概述，395

类型，229

## 转换，数据类型

转换为`category`，225–226

转换为`datetime`，250–253

转换为`numeric`，221–225

转换为`string`，220–221

## 计数

`groupby`计数，197–199

缺失数据（值），210–212

泊松回归与，304–308

计数（条形）图，用于单变量统计，81–83

## 协变量

添加到线性模型，324

具有三个协变量的多元线性回归，320–322

## Cox比例风险模型

生存分析，314–316

检验假设，315–316

`C printf`风格格式化，429

`cProfile`，性能分析代码，360

`create`（环境），385–387

## 交叉验证

模型诊断，329–333

正则化技术，341–343

`cross_val_scores`，332–333

## CSV（逗号分隔值）

用于数据存储，55

导入CSV文件，55

使用列表推导式加载多个文件，158–160

累积和（`cumsum`），199

`cython`，性能相关库，360

# D

Dash，362

仪表板，362

`Dask`库，360

## 数据组装

添加行，147–150

检查你的工作，166

组合数据集，145

连接，146–154

具有不同索引的连接，151–154

数据框部分与，146–147

连接后的`ignore_index`参数，149–150

使用列表推导式加载多个文件，158–160

多对多合并，163–166

多对一合并，163

合并多个数据集，160–166

跨多个表的观测单元，154–160

一对一合并，162–163

概述，145

总结/结论，167

整洁数据，167

# DataFrame

添加列，45–47

聚合，182–183

对齐和向量化，44–45

`apply`函数，135–138

基本绘图，27–28

布尔子集化，43

作为类，417–418

连接，149

基础概念图，369

转换为Arrow对象，58

转换为字典对象，58–59

创建，32–33

定义，3

直接更改列，47–50

导出，56

分组和聚合计算，23–27

分组频率计数，27

分组均值，23–26

直方图，111

加载第一个数据集，4–6

方法，43

`ndarray`保存方法，53

概述，3，42

部分，42–43

单值返回，8–9

切片列，18–21

按名称子集化列，7–8

按范围子集化列，16–18

使用切片语法子集化列，15–16

子集化行和列，21–23

按索引标签子集化行，11–13

按行号子集化行，13–14

总结/结论，28–29

`type`函数用于检查，5

写入CSV文件（`to_csv`方法），55

## 数据模型，281–282

诊断（*参见模型诊断*）

广义线性（*参见GLM（广义线性模型）*）

线性（*参见线性模型*）

## 数据规范化

表中的多个观测单元，169–170

概述，169

## 数据集

清理数据，416

组合，145

为本书下载，375

缺失数据的相等性测试，203–204

导出/导入数据（*参见导出/导入数据*）

Indemics（交互式流行病模拟），196

用于数据存储的列表，395–396

加载，4–6

多对多合并，163–166

多对一合并，163

合并，160–166

一对一合并，162–163

整洁数据，117

## 数据结构

- 添加列，45–47
- 概念图，370
- 创建，31–33
- CSV（逗号分隔值），55
- DataFrame 对齐与向量化，44–45
- DataFrame 布尔子集，43
- DataFrame 概述，42–43
- 直接修改列，47–50
- 删除值，52
- Excel 与，55–56
- 导出/导入数据，52
- feather 格式，56–57
- 进行修改，45
- 概述，31
- pickle 数据，53–54
- Series 对齐与向量化，39–42
- Series 布尔子集，36–39
- Series 概述，33–35
- Series 方法，35–37
- Series 与 ndarray 的相似性，35–36
- 总结/结论，63

## 数据类型（dtype）

- category dtype，225
- 转换为 category，225–226
- 转换为 datetime，250–253
- 转换为数值型，221–225
- 转换为字符串，220–221
- 获取列中存储的类型列表，225–226
- 操作分类数据，226
- 概述，219
- Series 属性，35
- 从 numpy 库指定，221
- 总结/结论，227
- `to_numeric` 函数，222–225
- 查看列表，219–220
- `date_range` 函数，266–269
- `datetime`
    - 向数据结构添加列，45–47
    - Arrow 与，280
    - 计算，257–258
    - 转换为，250–253
    - 直接修改列，48–49
    - 提取日期组件（年、月、日），254–257
    - 频率，268
    - 获取股票相关数据，261–263
    - 加载日期相关数据，253–254
    - 方法，259–261
    - 对象，249–250
    - 偏移量，268–269
    - 概述，249
    - 范围，266–269
    - 重采样，276–278
    - 移位值，270–276
    - 基于日期子集数据，263–266
    - 总结/结论，280
    - 时区，278–279
- `DatetimeIndex`，263–265，268
- 日，从 `datetime` 对象提取日期组件，254–257
- 夏令时，278
- `def` 关键字，与函数一起使用，405–406
- 密度图
    - 二维密度图，88–89
    - `plot.kde` 函数，111–112
    - 用于单变量统计，80
- 诊断。*参见* 模型诊断
- 字典（`dict`）
    - 创建 `DataFrame`，32–33
    - 将 `DataFrame` 对象转换为的对象，58–59
    - 概述，396–398
    - 传递方法，182–183
- 目录，工作，383–384
- `distplot`，创建直方图，81–82
- `dmatrix` 函数，`patsy` 库，331–333
- 文档字符串（`docstring`），函数文档，132，405
- 点表示法，用于提取列值，10–11
- `dropna` 参数
    - 计数缺失值，210–212
    - 删除缺失值，214–215
- 删除（`drop`）
    - 数据结构值，52
    - 缺失数据（值），214–215
- `dtype`。参见数据类型（`dtype`）

# E

- EAFP（先请求原谅，再请求许可），191
- 弹性网络，正则化技术，340–341
- `elif`，433–434
- `else`，433–434
- 环境
    - 创建，385–388
    - 删除，387
    - Pipenv，387–388
    - Pyenv，387
- 相等性测试，用于缺失数据，203–204
- `errors` 参数，数值型，223–224
- EuroSciPy 会议，364
- Excel
    - `DataFrame` 与，56
    - Series 与，56

## 导出/导入数据

- Arrow，58
- CSV（逗号分隔值），55
- 字典，58–59
- Excel，55–56
- feather 格式，56–57
- JSON，59–62
- 方法，63
- 输出类型，62–63
- 概述，52
- pickle 数据，53–54

# F

- 分面图，绘图，99–104
- Feather 格式，与 R 语言的接口，56–57
- 文件
    - 使用列表推导式加载多个，158–160
    - 工作目录与，383
- fillna 方法，212–213
- 过滤（filter），groupby 操作，188–189
- 查找
    - 缺失数据（值），210–212
    - 模式，244–245
- findall，模式，244–245
- Fizz Buzz，433–434
- float/float64，221
- 文件夹
    - 项目组织，379
    - 工作目录与，383
- for 循环。参见循环（for 循环）
- format 方法，236

## 格式/格式化

- 日期格式，252
- 以二进制格式序列化和保存数据，53
- 字符串（`string`），236–239，429–431
- 格式化字面字符串（f-strings），236–239
- `formula` API，在 `statsmodels` 库中，284–285
- `freq` 参数，268

## 频率

- datetime，268
- 分组频率计数，27
- 偏移量，268–269
- 重采样转换频率，276–278
- `f-strings`，236–238
- `f-strings`（格式化字面字符串），236–239

## 函数

- 跨数据行或列，133
- 聚合，179–182
- 在 DataFrame 上应用 `apply`，135–138
- 在 Series 上应用 `apply`，133–135
- 任意参数，407–408
- 同时计算多个，182–184
- 推导式与，403–404
- 创建/使用，131–132
- 自定义，180–181
- 默认参数，407
- `groupby`，178
- `**kwargs`，408
- `lambda`，141–142
- 在 `apply` 和 `aggregate` 方法中应用的选项，182–184
- 概述，405–408
- 正则表达式（RegEx），240
- 向量化，138–141
- z-score 转换数据示例，184–186

# G

- Ganssle, Paul，280
- Gapminder 数据集，4

## 广义线性模型（GLM）。*另见* 线性回归模型

- 逻辑回归，446–447
- 模型诊断，327–329
- 更多 GLM 选项，308–309
- 负二项回归，306–308，448–449
- 概述，297
- 泊松回归，304–308，447–449
- `sklearn` 库用于逻辑回归，300–304
- `statsmodels` 库用于逻辑回归，299–300
- `statsmodels` 库用于泊松回归，304–306
- 总结/结论，309
- 生存分析，311–317
- 检验 Cox 模型假设，315–316

## 生成器

- 转换为列表，16–17
- 概述，409–411

## `get`

- 获取字典值，397–398
- 选择组，191–192

- Git for Windows，377
- github，365
- GLM（广义线性模型）。*参见* 广义线性模型
- `glm` 函数，在 `statsmodels` 库中，306，308–309
- 独立完成，363–365

## Groupby

- 聚合，176–184
- 聚合函数，179–182
- 在 `apply` 和 `aggregate` 方法中应用函数，182–184
- 内置聚合方法，178–179
- 计算概述，24–25
- 涉及多个变量的计算，191
- 计算均值，23–26
- 与 SQL 比较，175
- 过滤，188–189
- 展平结果，194–195
- 频率计数，27
- 遍历组，192–194
- 方法和函数，178
- 缺失值示例，186–188
- 多个组，194
- 单变量分组聚合，176–177
- 概述，175
- 保存而不运行 `aggregate`、`transform` 或 `filter` 方法，190–191
- 选择组，192
- 总结/结论，199–200
- transform，184–188
- 使用多级索引，195–199
- z-score 转换数据示例，184–186

## 组

- 遍历，192–194
- 选择，191–192
- 处理多个，194

- Guido, Sarah，241

# H

- Hendryx-Parker, Calvin，387

## `hexbin` 图

- seaborn 中的双变量统计，87–88
- `plt.hexbin` 函数，113–114

## 层次聚类

- 平均聚类算法，353–354
- 质心聚类算法，353–354
- 完全聚类算法，352
- 手动设置阈值，355–356
- 概述，351–352
- 单一聚类算法，352–353
- ward 聚类算法，354–355

## 直方图

- 使用 `plot.hist` 函数创建，111
- 模型残差的，323
- 用于 `matplotlib` 中的单变量统计，73–74
- 用于 `seaborn` 中的单变量统计，79–83

# I

- Ibis，361
- `id`，唯一标识符，220
- IDE（集成开发环境），Python，382
- `if`，433–434
- `ignore_index` 参数，连接后，149–150

## iloc

- 索引行或列，11
- `Series` 属性，35
- 子集行和列，21–23
- 按数字子集行，13–14

## 导入（`import`）。*另见* 导出/导入数据

- `itertools` 库，410–411
- 库，391–392
- 加载第一个数据集，4–5
- `matplotlib` 库，66–72
- `pandas`，415

- Indemics（交互式流行病模拟）数据集，208

## 索引

- 范围中的起始和结束索引，399
- 连接具有不同索引的列，153–154

-   按不同索引连接行，151–153
-   日期范围，267–268
-   绝对索引的问题，22
-   越界通知，138
-   重新索引作为缺失值的来源，209–210
-   按索引位置切分子集列会中断，8
-   基于索引切分子集日期，263–266
-   按索引标签切分子集行，11–13
-   使用多级索引，195–199

`inplace` 参数，函数和方法，49–50

## 安装

-   Anaconda，373–374
-   从命令行，377–378
-   Python 包，374

## 整数 (`int`/`int64`)

-   转换为 `string`，220–221
-   包含整数（标量）的向量，40

集成开发环境 (IDEs)，382

交互式流行病模拟 (Indemics) 数据集，196

插值，用于填充缺失数据，213–214

## IPython (`ipython`)

-   ipython 命令，381–382
-   魔术命令，427

迭代。*参见* 循环 (for 循环)

iTerm2，377

`itertools` 库，410–411

## J

JavaScript 对象表示法，59–62

## join

-   合并与，160
-   字符串方法，234–235
-   `jointplot`，创建 seaborn 散点图，85–88
-   JSON 数据，59–62
-   Jupyter，360
-   `jupyter` 命令，382
-   JupyterCon，364
-   Jupyter Days，364

## K

-   `KaplanMeierFitter`，lifelines 库，312–313
-   KDE 图，双变量统计，89–90
-   `keep_default_na` 参数，指定 NaN 值，205
-   Kelleher, Adam，241
-   Kelleher, Andrew，241
-   键，创建 DataFrame，32–33
-   键值对，397–398
-   键值存储，408
-   关键字
    -   `lambda` 关键字，142
    -   传递关键字参数，134–135
-   k 折交叉验证，329–333
-   k 均值
    -   聚类，345–351
    -   使用 PCA，349–351
-   `**kwargs`，408

## L

-   L1 正则化，337–338, 341
-   L2 正则化，338–341
-   lambda 函数，应用，141–142
-   Lander, Jared，241
-   LASSO 回归，337–338, 341
-   闰年/闰秒，278
-   学习资源，供自主学习者使用，363–365

库。*另见* 各类型

-   导入，391–392
-   性能库，360

`lifelines` 库，311–313

-   `CoxPHFitter` 类，314–315
-   `KaplanMeierFitter` 类，312–313

线性回归模型。*另见* GLM (广义线性模型)

-   包含分类变量，289–293
-   交叉验证，341–343
-   弹性网络，340–341
-   LASSO 回归正则化，337–338
-   模型诊断，324–327
-   多元回归，287–289
-   独热编码，294–295
-   $R^2$ (决定系数) 回归评分函数，332
-   正则化的原因，335–337
-   在 R 中复现结果，444–446
-   残差，320–322
-   在 `sklearn` 模型中恢复标签，293
-   岭回归，338–340
-   简单线性回归，283–287
-   `sklearn` 库用于多元回归，288–289
-   `sklearn` 库用于简单线性回归，285–287
-   `statsmodels` 库用于多元回归，287–288
-   `statsmodels` 库用于简单线性回归，284–285
-   总结/结论，296

换行符，393–394

Linux

-   命令行，378
-   安装 Anaconda，373–374
-   运行 `python` 和 `ipython` 命令，382
-   查看工作目录，383

列表推导式，158–160

列表 (`list`)

-   推导式与，403–404
-   将生成器转换为列表，16–17, 409–410
-   创建 `Series`，31–32
-   数据类型列表，219–220
-   使用推导式加载多个文件，158–160
-   使用列表推导式加载多个文件，158–160
-   循环，401–402
-   多重赋值，413–414
-   概述，395–396
-   返回单个值，9–10

`lmplot`

-   创建散点图，85
-   使用 hue 参数，96–97

加载数据

-   `datetime` 数据，253–254
-   作为缺失数据的来源，205–206

`loc`

-   索引行或列，11–13
-   `Series` 属性，35
-   切分子集行和列，21–23
-   切分子集行或列，15–16

逻辑，三值逻辑，203–204

逻辑回归

-   示例，435–441
-   概述，297–304
-   在 R 中复现结果，446–447
-   `sklearn` 库，300–304
-   `statsmodels` 库，299–300
-   使用 GLM 模型，328–329

`logit` 函数，执行逻辑回归，299–300

循环 (`for` 循环)

-   推导式与，403–404
-   概述，401–402
-   遍历分组，192–194
-   遍历列表，401–402

## M

Mac

-   命令行，377–378
-   安装 Anaconda，373
-   `pwd` 命令查看工作目录，383
-   运行 `python` 和 `ipython` 命令，382

机器学习模型，285, 361–362

机器学习运维 (MLOps)，362

多对多合并，163–166

多对一合并，163

Markham, Kevin，422

`match`，模式匹配，240–243

`matplotlib` 库

-   坐标轴子图，67–71
-   双变量统计，74–76
-   图形解剖，71–72
-   图形对象，67–71
-   多变量统计，76–78
-   概述，66–72
-   统计图形，72–73
-   单变量统计，73–74

矩阵，331–333, 415–416

均值 (`mean`)

-   自定义函数，180–181
-   涉及多个变量的分组计算，191
-   分组均值，23–26
-   numpy 库，179
-   Series 中识别，37–38

聚会，363

melt 函数

-   将宽数据转换为整洁数据，118–120
-   换行符，393–394
-   行和列都包含变量，126–127

合并 (merge)

-   多对多，163–166
-   多对一，163
-   多个数据集的合并，160–166
-   一对一，162–163
-   作为缺失数据的来源，206–207

方法

-   内置聚合方法，178–179
-   链式调用，423–425
-   类，418
-   datetime，259–261
-   导出，62–63
-   Series，35–37
-   字符串，233–236

Miniconda，374

Mirjalili, Vahid，241

缺失数据 (NaN 值)

-   内置 Na 值，218
-   计算，215–216
-   清理，212–215
-   连接与，148–149, 153
-   用于填充的日期范围，272–273
-   删除，214–215
-   前向填充或后向填充，212–213
-   查找和计数，210–212
-   插值填充，213–214
-   加载数据作为来源，205–206
-   合并数据作为来源，206–207
-   概述，203
-   重新编码或替换 (`fillna` 方法)，212
-   重新索引导致，209–210
-   来源，205–210
-   使用 `na_values` 参数指定，205–206
-   总结/结论，218
-   转换示例，186–188
-   用户输入创建，207–208
-   什么是 `NaN` 值，203–204
-   处理，210–216

MLOps (机器学习运维)，362

模型诊断

-   比较多个模型，324–329
-   k 折交叉验证，329–333
-   概述，319
-   q-q 图，322–324
-   残差，319–324
-   总结/结论，334
-   使用 GLM 模型，327–329
-   使用线性模型，324–327

模型

-   数据，281–282
-   广义线性 (参见 GLM (广义线性模型))
-   线性 (参见 线性模型)

月份，从 `datetime` 对象提取日期组件，254–257

Müller, Andreas，241

多重赋值，413–414

多元回归

-   包含分类变量，289–293
-   概述，287
-   残差，320–322
-   sklearn 库，288–289
-   statsmodels 库，287–288

## 多变量统计

-   在 matplotlib 中，76–78
-   在 seaborn 中，94–99

## N

-   na_filter 参数，指定 NaN 值，205–206
-   名称，按名称切分子集列，7–8
-   NaN。参见 缺失数据 (NaN 值)
-   Na 值，内置缺失数据，218
-   na_values 参数，指定 NaN 值，205–206

## ndarray

-   在 sklearn 模型中恢复标签，293
-   Series 与之相似，35–36
-   处理矩阵和数组，415–416

负二项回归，306–308, 448–449

-   在 R 中复现结果，448–449

负数，从容器末尾切片值，230–231

纽约 ACS 逻辑回归示例，435–441

## 正态分布

-   数据的，336
-   q-q 图与，322–324

归一化，数据，169–173

## numba 库

-   性能相关库，360
-   计时执行语句或表达式，360
-   来自 numba 的 vectorize 装饰器，140–141

## 数字 (数值型)

-   将变量转换为数值，221–225
-   格式化数字字符串，238–239, 430–431
-   负数，230–231

## O

- 面向对象语言，417
- 对象
  - 类，417–418
  - 转换为 `datetime`，250–253
  - `datetime`，249–250
  - 图形绘制，67–71
  - 列表作为对象，395–396
  - 使用 Pandas 对象进行绘图，111–115
- 观测单元
  - 跨多个表，154–160
  - 在单个表中，169–173
- 优势比，执行逻辑回归，300
- 偏移量，频率，268–269
- 一对一合并，162–163
- OSX。*参见* Mac
- 数据过度离散，负二项回归处理，306–308，448–449

## P

- 包
  - 隔离环境的好处，385–386
  - 安装，389–390
  - 更新，390
- `pairgrid`，双变量统计，93–94
- 成对关系图（`pairplot`）
  - 双变量统计，93–94
  - 带有色调参数，98
- `pandera`，361
- Panel，362
- 参数
  - 任意函数参数，407–408
  - 默认函数参数，407
  - 接受参数的函数，406–407
- 传递/重新赋值值，395–396
- `patsy` 库，331–333
- 模式。*另见* 正则表达式（regex）
  - 编译，246–247
  - 匹配，240–243
  - 替换，245–246
- PCA（主成分分析），347–351
- `pd`
  - pandas 的别名，5
  - 读取 `pickle` 数据，53–54
- PEP8（Python 增强提案 8），393
- 性能
  - 避免过早优化，360
  - 分析代码，360
  - 计时代码，360，427–428
- `pickle` 数据，53–54
- 管道，294–295
- Pipenv，387–388
- `pip install`，374，389–390
- 透视/逆透视
  - 包含多个变量的列，122–126
  - 将宽数据转换为整洁数据，119–120
  - 固定多个列，120–122
  - 行和列都包含变量，127–128
- 占位符，格式化字符串，238，430
- 图形/绘图（plot）
  - 基本图形，27–28
  - matplotlib 中的双变量统计，74–76
  - seaborn 中的双变量统计，83–94
  - 概念图，371
  - 创建箱线图（plot.box），113–115
  - 创建密度图（plot.kde），111–112
  - 创建散点图（plot.scatter），112–113
  - 线性回归残差，320–322
  - matplotlib 库，66–72
  - matplotlib 中的多变量统计，76–78
  - seaborn 中的多变量统计，94–99
  - 概述，65
  - Pandas 对象与绘图，111–115
  - q-q 图，322–324
  - seaborn 库，78
  - 统计图形，72–73
  - 总结/结论，115
  - seaborn 中的主题和样式，105–108
  - matplotlib 中的单变量统计，73–74
  - seaborn 中的单变量统计，79–83
- PLOT_TYPE 函数，111
- `plt.hexbin` 函数，113–114
- 播客资源，供自主学习者使用，364–365
- 点表示，Anscombe 数据集，67
- `poisson` 函数，在 statsmodels 库中，304–306
- 泊松回归
  - 负二项回归作为其替代方案，306–308，448–449
  - 概述，304
  - 在 R 中复现结果，447–449
  - `statsmodels` 库实现，304–306
- Polars，360
- 主成分分析（PCA），347–351
- 项目模板，379，383
- Pryke, Benjamin，422
- PyCon 会议，364
- PyData，364
- `pyenv`，374
- Pyenv，387–388
- `pyjanitor`，361
- Python
  - Anaconda 发行版，385
  - `assert`，166
  - 命令行和文本编辑器，381
  - 与 Pandas 类型比较，7
  - 会议，364
  - Pandas 中的增强功能，3
  - IDE（集成开发环境），382
  - `ipython` 命令，381–382
  - `jupyter` 命令，382
  - 作为面向对象语言，417
  - 从命令行运行，377–378
  - 科学计算栈，350
  - 使用方式，381–382
  - 使用对象，5
  - 作为零索引语言，399
- Python 增强提案 8（PEP8），393
- q-q 图，模型诊断，322–324

## R

- `random_state` 方法，直接更改列，47–48
- 范围，409–410
- 范围（`range`）
  - 起始和结束索引，399
  - 日期范围，266–269
  - 填充缺失值，272–273
  - 概述，409–411
  - 传递值范围，395–396
  - 子集列，16–18
- Raschka, Sebastian，241
- R 生态系统，362
  - 在其中复现结果，443–449
- 正则表达式。*参见* 正则表达式（regex）
- `regplot`，创建散点图，83–85
- 回归
  - 在 `sklearn` 模型中保留标签，293
  - LASSO 回归正则化，337–338
  - 逻辑回归，297–304，446–447
  - 更多 GLM 选项，308–309
  - 多元回归，287–289
  - 负二项回归，306–308，448–449
  - 纽约 ACS 示例，435–441
  - 泊松回归，304–308，447–449
  - 正则化的原因，335–337
  - 岭回归正则化，338–340
  - 简单线性回归，283–287
  - `sklearn` 库实现逻辑回归，300–304
  - `sklearn` 库实现多元回归，288–289
  - `sklearn` 库实现简单线性回归，285–287
  - `statsmodels` 库实现逻辑回归，299–300
  - `statsmodels` 库实现多元回归，287–288
  - `statsmodels` 库实现泊松回归，304–306
  - `statsmodels` 库实现简单线性回归，284–285

## 正则表达式（RegEx）

- `re` 中的函数，240
- 概述，239
- 模式编译，246–247
- 模式匹配，240–243
- 模式替换，245–246
- regex 库，247
- 特殊字符，240
- 语法、特殊字符和函数，240

## 正则化

- 交叉验证，341–343
- 弹性网络，340–341
- LASSO 回归，337–338
- 概述，335
- 原因，335–337
- 岭回归，338–340
- 总结/结论，343

- `reindex` 方法，重新索引作为缺失值的来源，209–210
- `re` 模块，240–243，247
- 重采样，`datetime`，276–278
- 残差，模型诊断，319–324
- 残差平方和（RSS），326–327
- 资源，363–365

## 岭

- 回归弹性网络与，341
- 正则化技术，338–340

- R 语言，接口（`to_feather` 方法），56–57

## 行

- 一般连接，145–147
- 具有不同索引的连接，151–153
- 索引方法，11
- 表中的多个观测单元，169–173
- 从输出中移除行号，55
- 行和列都包含变量，126–129
- 子集多个行，13
- 子集行和列，21–23
- 按索引标签子集行，11–13
- 按行号子集行，13–14

- RSS（残差平方和），326–327
- 地毯图，用于单变量统计，80–81

## S

- 标量，40
- 散点图
  - 用于双变量统计，74–75
  - `matplotlib` 示例，69
  - 用于多变量统计，77–78
  - `plot.scatter` 函数，112–113
- 科学计算栈，350
- SciPy 会议，364
- `scipy` 库
  - 层次聚类，351
  - 性能库，360
  - 科学计算栈，359
- 脚本
  - 运行脚本的项目模板，383
  - 从命令行运行 Python，377–378
- `seaborn`
  - Anscombe 四重奏用于数据可视化，65–66
  - 双变量统计，83–94
  - 多变量统计，94–99
  - 概述，78
  - 主题和样式，105–108
  - `tips` 数据集，187
  - `titanic` 数据集，297–299
  - 单变量统计，79–83
- 搜索。*参见* 查找
- 分号（;），分隔符类型，55
- 序列化，以二进制格式序列化和保存数据，53
- Series
  - 添加列，45–47
  - 聚合函数，183–184
  - 对齐和向量化，39–42
  - 应用函数，133–135
  - 属性，35
  - 布尔子集，36–39
  - 分类属性或方法，226
  - 作为类，417–418
  - 创建，31–32
  - 定义，3
  - 直接更改列，47–50
  - 导出/导入数据，53
  - 导出到 Excel（`to_excel` 方法），56
  - 直方图，111
  - 方法，35–37
  - 概述，33–35
  - 与 `ndarray` 的相似性，35–36
  - 单值返回，8–9
  - 写入 CSV 文件（`to_csv` 方法），55
- `SettingWithCopyWarning`，419–422
- 形状
  - `DataFrame` 属性，5
  - `Series` 属性，35
- 形状，在绘图中，97–98
- Shell 脚本，从命令行运行 Python，377–378

## S

Shiny for Python, 362

### 简单线性回归

- 概述, 283
- sklearn 库, 285–287
- statsmodels 库, 284–285

单簇算法，在层次聚类中, 352–353

Siuba, 360

大小，在绘图中, 77–78

size 属性，Series, 35

### sklearn 库

- 默认值, 302–304
- 导入 PCA 函数, 347–348
- 在 sklearn 模型中保留标签, 293
- k 折交叉验证, 330–331
- KMeans 函数, 345–347
- 用于逻辑回归, 300–304
- 逻辑回归示例, 439–441
- 用于多元回归, 288–289
- 使用 sklearn 进行独热编码, 294–295
- 用于简单线性回归, 285–287
- 将数据拆分为训练集和测试集, 335–336
- 转换器管道, 294–295

### 切片

- 切片语法中的冒号 (:) 用法, 15, 399–400
- 列, 18–21
- 从开头或到结尾的字符串, 232
- 字符串, 230–231
- 逐步切片字符串, 232–233
- 子集列, 15–16
- 子集多行和多列, 22–23
- 值, 399–400

snakevis，分析代码性能, 360

sns.distplot，创建直方图, 81

Sns.set_style 函数, 105–108

特殊字符，正则表达式, 240

拆分-应用-合并, 175

`splitlines` 方法，字符串, 235–236

### `split` 方法

- 拆分并逐个添加列, 123–125
- 拆分并在单步中合并, 125–126

Spyder IDE, 382

### SQL

- 将 Pandas 与 SQL 进行比较, 162
- `groupby` 与 SQL `GROUP BY` 的比较, 175

### 方括号 (`[]`)

- 获取字符串的第一个字符, 230
- 列表语法, 395–396

### 统计图形

- `matplotlib` 中的双变量统计, 74–76
- `seaborn` 中的双变量统计, 83–94
- `matplotlib` 库, 66–72
- `matplotlib` 中的多变量统计, 76–78
- `seaborn` 中的多变量统计, 94–99
- 概述, 72–73
- `seaborn` 库, 78
- `matplotlib` 中的单变量统计, 73–74
- `seaborn` 中的单变量统计, 79–83

### 统计

- 基本绘图, 27–28
- 分组和聚合计算, 23–27
- 分组频率计数, 27
- 分组均值, 23–26

### `statsmodels` 库

- 用于逻辑回归, 299–300
- 用于多元回归, 287–288
- 用于泊松回归, 304–306
- 用于简单线性回归, 284–285

股票/股票价格, 261–263

### 存储

- 字典中的信息存储, 396–398
- 用于数据存储的列表, 395–396

str 访问器, 123

Streamlit, 362

strftime，用于日期格式, 252–253

### 字符串 (string)

- 访问方法, 123
- 将值转换为字符串, 220–221
- 格式化, 236–239, 429–431
- 获取最后一个字符, 231–233
- 方法, 233–236
- 概述, 229
- 模式编译, 246–247
- 模式匹配, 240–243
- 模式替换, 245–246
- 正则表达式 (regex) 与字符串, 239–240, 247
- 子集和切片, 229–231
- 总结/结论, 247

str.replace，模式替换, 245–246

样式，seaborn, 105–108

子图语法, 68

### 子集/子集化

- 按索引位置拆分列, 8
- 按名称选择列, 7–8
- 按范围选择列, 16–18
- 通用列选择, 21–23
- 使用切片语法选择列, 15–16
- 按日期选择数据, 263–266
- DataFrame 布尔子集化, 43
- 列表, 395–396
- 使用 SettingWithCopyWarning 进行修改, 419–420
- 多行, 13
- 按索引标签选择行, 11–13
- 按行号选择行, 13–14
- 通用行选择, 21–23
- 字符串, 229–231
- 元组, 396

### sum

- 累计求和 (cumsum), 199
- 自定义函数, 180

汇总。*参见* 聚合 (或 aggregate)

### 生存分析, 311–317

- Cox 比例风险模型, 314–316
- 数据, 311–312
- Kaplan Meier 曲线, 312–314
- 概述, 311
- 总结/结论, 317

SyiPy, 359

## T

### 表格

- 跨多个表格的观测单元, 154–160
- 表格中的观测单元, 169–173

制表符分隔值 (TSV), 55, 253

`tail`，返回最后一行, 13

`T` 属性，Series, 35

模板，项目, 379, 383

`Terminal` 应用程序，Mac, 377

### 文本。*另见* 字符；字符串 (string)

- 函数文档 (docstring), 132
- 概述, 229

主题，seaborn, 105–109

三值逻辑, 203–204

### 整洁数据

- 包含多个变量的列, 122–126
- 包含值而非变量的列, 118–122
- 概念图, 372
- 数据组装, 167
- 数据规范化, 169–173
- 定义, 117
- 固定多个列, 120–122
- 固定一个列, 118–120
- 概述, 117
- 行和列都包含变量, 126–129
- 拆分并逐个添加列, 123–125
- 拆分并在单步中合并, 125–126
- 总结/结论, 129

`tidyverse`, 360

时间。*参见* datetime

`TimedeltaIndex`, 265–266

### `timedelta` 对象

- 日期计算, 257–258
- 基于日期的子集化, 265–266

`timeit` 函数，计时语句或表达式的执行, 360, 427–428

时区, 278–279

`tips` 数据集，`seaborn` 库, 187, 283

`titanic` 数据集, 297–299

`to_csv` 方法, 55

`to_datetime` 函数, 250–253

`to_dict` 方法, 58–59

`to_excel` 方法, 56

`to_feather` 方法, 57

`to_numeric` 函数, 222–225

### 转换 (`transform`)

- 应用于数据, 323–324
- 缺失值转换数据示例, 186–188
- 概述, 184
- z-score 转换数据示例, 184–186

转换器管道, 294–295

True, 434

TSV (制表符分隔值), 55, 253

元组 (tuple), 396

二维密度图, 88–89

type 函数，处理 Python 对象, 5

## U

唯一标识符, 220

### 单变量统计

- 在 matplotlib 中, 73–74
- 在 seaborn 中, 79–83

更新，包, 390

用户输入，作为缺失数据的来源, 207–208

## V

value_counts 方法, 27, 211–212

### 值 (value)

- 包含值而非变量的列 (*参见* 列，包含值而非变量)
- 转换为字符串, 220–221
- 创建 DataFrame 值, 34
- 直接更改列, 47–50
- 删除值, 52
- 接受值的函数, 406–407
- 缺失值 (*参见* 缺失数据 (NaN 值))
- 列表值的多重赋值, 413–414
- 传递/重新赋值, 395–396
- 使用 SettingWithCopyWarning 替换值, 420–421
- Series 属性, 35
- 移动 `datetime` 值, 270–276
- 切片值, 399–400

VanderPlas, Jake, 359

## 变量

- 向线性模型添加协变量, 324
- 双变量统计 (*参见* 双变量统计)
- 涉及多个变量的计算, 191
- 包含多个变量的列 (*参见* 列，包含多个变量)
- 包含值而非变量的列 (*参见* 列，包含值而非变量)
- 转换为数值, 221–225
- 多重赋值, 413–414
- 包含三个协变量的多元线性回归, 320–322
- 多变量统计 (*参见* 多变量统计)
- 单变量分组聚合, 176–177
- 行和列都包含变量, 126–129
- 单变量统计 (*参见* 单变量统计)
- `sklearn` 库用于分类变量, 291–293
- `statsmodels` 库用于分类变量, 289–291

## 向量 (`vectorize`)

- 应用向量化函数, 138–141
- 具有共同索引标签的向量 (自动对齐), 41–42
- `DataFrame` 对齐和向量化, 44–45
- `Series` 对齐和向量化, 39–42
- `Series` 被称为向量, 35
- 计时, 427–428
- 使用 `numba` 库, 140–141
- 使用 `numpy` 库, 140
- 不同长度的向量, 40–41
- 相同长度的向量, 39–40
- 与整数 (标量) 的向量运算, 40

## 小提琴图

- 双变量统计, 91–93
- 创建散点图, 91–93
- 带有 hue 参数, 96–97

### 可视化

- 用于数据可视化的 Anscombe 四重奏, 65–66
- 使用绘图进行可视化, 27–28
- 可视化的价值, 65–66

Voilà, 362

## W

- Ward 聚类算法，在层次聚类中, 354–355
- Wickham, Hadley, 99, 117
- “宽”数据，转换为整洁数据, 118–120

### Windows

- Anaconda 命令提示符, 381–382
- cd 命令查看工作目录, 383
- 命令行, 377
- 安装 Anaconda, 373

## X

- xarray 库, 359
- XGBoost, 361

## Y

年份，从 datetime 对象中提取日期组件, 254–257

## Z

零索引语言, 399

z-score，转换数据, 184–186

# 在 informit.com/register 注册您的产品

获取额外福利，并在下次购买时节省高达 65%* 的费用

-   自动获得一张优惠券，可享受图书、电子书和网络版图书 35% 的折扣，以及视频课程 65% 的折扣，有效期为 30 天。请在您的 InformIT 购物车或账户页面的“管理代码”部分查找您的优惠码。
-   下载可用的产品更新。
-   访问额外的补充材料（如有提供）。**
-   勾选此框以接收我们的消息，并获取新版本和相关产品的独家优惠。

# InformIT——值得信赖的技术学习资源

InformIT 是全球领先的教育公司培生旗下信息技术品牌的在线平台。在 informit.com，您可以

-   购买我们的图书、电子书和视频培训。大多数电子书无 DRM 限制，并包含 PDF 和 EPUB 文件。
-   利用我们的特别优惠和促销活动 (informit.com/promotions)。
-   注册特别优惠和内容通讯 (informit.com/newsletters)。
-   访问数千个免费章节和视频课程。
-   享受美国境内订单的免费标准配送。*

* 优惠可能随时更改。
** 注册福利因产品而异。福利将列在您账户页面的“已注册产品”下。

# 与 InformIT 建立联系——访问 informit.com/community

Addison-Wesley • Adobe Press • Cisco Press • Microsoft Press • Oracle Press • Peachpit Press • Pearson IT Certification • Que

# 代码片段

许多书名包含编程代码或配置示例。为了优化这些元素的呈现效果，请以单栏、横向模式查看电子书，并将字体大小调整为最小设置。除了在可重排文本格式中呈现代码和配置外，我们还包含了模拟印刷书籍呈现效果的代码图像；因此，在可重排格式可能影响代码清单呈现的地方，您会看到一个“点击此处查看代码图像”链接。点击该链接可查看与印刷品保真度一致的代码图像。要返回到之前查看的页面，请点击您设备或应用程序上的“返回”按钮。

```
https://github.com/chendaniely/pandas_for_everyone
```

```
https://github.com/chendaniely/pandas_for_everyone
```

```
# 默认情况下，read_csv() 会读取逗号分隔的文件，
# 我们的 gapminder 数据集是用制表符分隔的
# 我们可以使用 sep 参数并用 \t 指定制表符
df = pandas.read_csv('./data/gapminder.tsv', sep='\t')
# 打印数据
print(df)
```

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 | 8425333 | 779.445314 |
| 1 | Afghanistan | Asia | 1957 | 30.332 | 9240934 | 820.853030 |
| 2 | Afghanistan | Asia | 1962 | 31.997 | 10267083 | 853.100710 |
| 3 | Afghanistan | Asia | 1967 | 34.020 | 11537966 | 836.197138 |
| 4 | Afghanistan | Asia | 1972 | 36.088 | 13079460 | 739.981106 |
| ... | ... | ... | ... | ... | ... | ... |
| 1699 | Zimbabwe | Africa | 1987 | 62.351 | 9216418 | 706.157306 |
| 1700 | Zimbabwe | Africa | 1992 | 60.377 | 10704340 | 693.420786 |
| 1701 | Zimbabwe | Africa | 1997 | 46.809 | 11404948 | 792.449960 |
| 1702 | Zimbabwe | Africa | 2002 | 39.989 | 11926563 | 672.038623 |
| 1703 | Zimbabwe | Africa | 2007 | 43.487 | 12311143 | 469.709298 |

[1704 行 x 6 列]

```
import pandas as pd
df = pd.read_csv('./data/gapminder.tsv', sep='\t')
```

```
print(type(df))
```

<class 'pandas.core.frame.DataFrame'>

```
# 获取行数和列数
print(df.shape)
```

(1704, 6)

```
# shape 是一个属性，而不是方法
# 这会导致错误
print(df.shape())
```

TypeError: 'tuple' object is not callable

```
# 获取列名
print(df.columns)
```

Index(['country', 'continent', 'year', 'lifeExp', 'pop',
       'gdpPercap'],
      dtype='object')

```
# 获取每列的数据类型
print(df.dtypes)
```

country         object
continent       object
year             int64
lifeExp       float64
pop              int64
gdpPercap      float64
dtype: object

```
# 获取关于数据的更多信息
print(df.info())
```

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1704 entries, 0 to 1703
Data columns (total 6 columns):
 #   Column      Non-Null Count  Dtype  
---  ------      --------------  -----  
 0   country     1704 non-null   object 
 1   continent   1704 non-null   object 
 2   year        1704 non-null   int64  
 3   lifeExp     1704 non-null   float64
 4   pop         1704 non-null   int64  
 5   gdpPercap   1704 non-null   float64
dtypes: float64(2), int64(2), object(2)
memory usage: 80.0+ KB
None

```
# 显示前 5 条观测值
print(df.head())
```

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 | 8425333 | 779.445314 |
| 1 | Afghanistan | Asia | 1957 | 30.332 | 9240934 | 820.853030 |
| 2 | Afghanistan | Asia | 1962 | 31.997 | 10267083 | 853.100710 |
| 3 | Afghanistan | Asia | 1967 | 34.020 | 11537966 | 836.197138 |
| 4 | Afghanistan | Asia | 1972 | 36.088 | 13079460 | 739.981106 |

```
# 只获取 country 列并将其保存到自己的变量中
country_df = df['country']
```

```
# 显示前 5 条观测值
print(country_df.head())
```

0    Afghanistan
1    Afghanistan
2    Afghanistan
3    Afghanistan
4    Afghanistan
Name: country, dtype: object

```
# 显示最后 5 条观测值
print(country_df.tail())
```

1699    Zimbabwe
1700    Zimbabwe
1701    Zimbabwe
1702    Zimbabwe
1703    Zimbabwe
Name: country, dtype: object

```
# 查看 country、continent 和 year
subset = df[['country', 'continent', 'year']]
```

```
print(subset)
```

| | country | continent | year |
|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 |
| 1 | Afghanistan | Asia | 1957 |
| 2 | Afghanistan | Asia | 1962 |
| 3 | Afghanistan | Asia | 1967 |
| 4 | Afghanistan | Asia | 1972 |
| ... | ... | ... | ... |
| 1699 | Zimbabwe | Africa | 1987 |
| 1700 | Zimbabwe | Africa | 1992 |
| 1701 | Zimbabwe | Africa | 1997 |
| 1702 | Zimbabwe | Africa | 2002 |
| 1703 | Zimbabwe | Africa | 2007 |

[1704 行 x 3 列]

```
# 根据位置选择第一列。
df[0]
```

```
KeyError: 0
```

```
country_df = df['country']
print(type(country_df))
```

```
<class 'pandas.core.series.Series'>
```

```
print(country_df)
```

0       Afghanistan
1       Afghanistan
2       Afghanistan
3       Afghanistan
4       Afghanistan
...
1699       Zimbabwe
1700       Zimbabwe
1701       Zimbabwe
1702       Zimbabwe
1703       Zimbabwe
Name: country, Length: 1704, dtype: object

```
country_df_list = df[['country']] # 注意双括号
print(type(country_df_list))
```

<class 'pandas.core.frame.DataFrame'>

```
print(country_df_list)
```

| | country |
|---|---|
| 0 | Afghanistan |
| 1 | Afghanistan |
| 2 | Afghanistan |
| 3 | Afghanistan |
| 4 | Afghanistan |
| ... | ... |
| 1699 | Zimbabwe |
| 1700 | Zimbabwe |
| 1701 | Zimbabwe |
| 1702 | Zimbabwe |
| 1703 | Zimbabwe |

[1704 行 x 1 列]

```
# 使用方括号表示法
print(df['country'])
```

0       Afghanistan
1       Afghanistan
2       Afghanistan
3       Afghanistan
4       Afghanistan
...
1699      Zimbabwe
1700      Zimbabwe
1701      Zimbabwe
1702      Zimbabwe
1703      Zimbabwe
Name: country, Length: 1704, dtype: object

```
# 使用点表示法
print(df.country)
```

0       Afghanistan
1       Afghanistan
2       Afghanistan
3       Afghanistan
4       Afghanistan
...
1699      Zimbabwe
1700      Zimbabwe
1701      Zimbabwe
1702      Zimbabwe
1703      Zimbabwe
Name: country, Length: 1704, dtype: object

```
print(df)
```

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 | 8425333 | 779.445314 |
| 1 | Afghanistan | Asia | 1957 | 30.332 | 9240934 | 820.853030 |
| 2 | Afghanistan | Asia | 1962 | 31.997 | 10267083 | 853.100710 |
| 3 | Afghanistan | Asia | 1967 | 34.020 | 11537966 | 836.197138 |
| 4 | Afghanistan | Asia | 1972 | 36.088 | 13079460 | 739.981106 |
| ... | ... | ... | ... | ... | ... | ... |
| 1699 | Zimbabwe | Africa | 1987 | 62.351 | 9216418 | 706.157306 |
| 1700 | Zimbabwe | Africa | 1992 | 60.377 | 10704340 | 693.420786 |
| 1701 | Zimbabwe | Africa | 1997 | 46.809 | 11404948 | 792.449960 |
| 1702 | Zimbabwe | Africa | 2002 | 39.989 | 11926563 | 672.038623 |
| 1703 | Zimbabwe | Africa | 2007 | 43.487 | 12311143 | 469.709298 |

[1704 行 x 6 列]

```
# 获取第一行
# Python 从 0 开始计数
print(df.loc[0])
```

country Afghanistan
continent Asia
year 1952
lifeExp 28.801
pop 8425333
gdpPercap 779.445314
Name: 0, dtype: object

# 获取第100行
# Python从0开始计数
print(df.loc[99])

country Bangladesh
continent Asia
year 1967
lifeExp 43.453
pop 62821884
gdpPercap 721.186086
Name: 99, dtype: object

# 获取最后一行
# 这会导致错误
print(df.loc[-1])

KeyError: -1

# 正确获取最后一行

# 使用shape给出的第一个值来获取行数
number_of_rows = df.shape[0]

# 从该值中减去1，因为我们想要最后一个索引值
last_row_index = number_of_rows - 1

# 最后使用最后一行的索引进行子集选择
print(df.loc[last_row_index])

country           Zimbabwe
continent         Africa
year              2007
lifeExp           43.487
pop               12311143
gdpPercap         469.709298
Name: 1703, dtype: object

# 有很多方法可以实现你的目标
print(df.tail(n=1))

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 1703 | Zimbabwe | Africa | 2007 | 43.487 | 12311143 | 469.709298 |

# 以不同方式获取最后一行数据
subset_loc = df.loc[0]
subset_head = df.head(n=1)

# 使用loc获取1行的类型
print(type(subset_loc))

<class 'pandas.core.series.Series'>

# 使用head获取1行的类型
print(type(subset_head))

<class 'pandas.core.frame.DataFrame'>

print(df.loc[[0, 99, 999]])

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 | 8425333 | 779.445314 |
| 99 | Bangladesh | Asia | 1967 | 43.453 | 62821884 | 721.186086 |
| 999 | Mongolia | Asia | 1967 | 51.253 | 1149500 | 1226.041130 |

# 获取第2行
print(df.iloc[1])

country Afghanistan
continent Asia
year 1957
lifeExp 30.332
pop 9240934
gdpPercap 820.85303
Name: 1, dtype: object

# 获取第100行
print(df.iloc[99])

country Bangladesh
continent Asia
year 1967
lifeExp 43.453
pop 62821884
gdpPercap 721.186086
Name: 99, dtype: object

# 使用-1获取最后一行
print(df.iloc[-1])

country Zimbabwe
continent Africa
year 2007
lifeExp 43.487
pop 12311143
gdpPercap 469.709298
Name: 1703, dtype: object

# 获取第1、100和1000行
print(df.iloc[[0, 99, 999]])

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 | 8425333 | 779.445314 |
| 99 | Bangladesh | Asia | 1967 | 43.453 | 62821884 | 721.186086 |
| 999 | Mongolia | Asia | 1967 | 51.253 | 1149500 | 1226.041130 |

# 使用loc选择列
# 注意冒号的位置
# 它用于选择所有行
subset = df.loc[:, ['year', 'pop']]
print(subset)

| | year | pop |
|---|---|---|
| 0 | 1952 | 8425333 |
| 1 | 1957 | 9240934 |
| 2 | 1962 | 10267083 |
| 3 | 1967 | 11537966 |
| 4 | 1972 | 13079460 |
| ... | ... | ... |
| 1699 | 1987 | 9216418 |
| 1700 | 1992 | 10704340 |
| 1701 | 1997 | 11404948 |
| 1702 | 2002 | 11926563 |
| 1703 | 2007 | 12311143 |

[1704 rows x 2 columns]

# 使用iloc选择列
# iloc允许我们使用整数
# -1将选择最后一列
subset = df.iloc[:, [2, 4, -1]]
print(subset)

| | year | pop | gdpPercap |
|---|---|---|---|
| 0 | 1952 | 8425333 | 779.445314 |
| 1 | 1957 | 9240934 | 820.853030 |
| 2 | 1962 | 10267083 | 853.100710 |
| 3 | 1967 | 11537966 | 836.197138 |
| 4 | 1972 | 13079460 | 739.981106 |
| ... | ... | ... | ... |
| 1699 | 1987 | 9216418 | 706.157306 |
| 1700 | 1992 | 10704340 | 693.420786 |
| 1701 | 1997 | 11404948 | 792.449960 |
| 1702 | 2002 | 11926563 | 672.038623 |
| 1703 | 2007 | 12311143 | 469.709298 |

[1704 rows x 3 columns]

# 使用loc选择列
# 但传入整数值
# 这会导致错误
subset = df.loc[:, [2, 4, -1]]
print(subset)

KeyError: "None of [Int64Index([2, 4, -1], dtype='int64')] are in the [columns]"

# 使用iloc选择列
# 但传入索引名称
# 这会导致错误
subset = df.iloc[:, ['year', 'pop']]
print(subset)

IndexError: .iloc requires numeric indexers, got ['year' 'pop']

# 创建一个从0到4（包含）的整数范围
small_range = list(range(5))
print(small_range)

[0, 1, 2, 3, 4]

# 使用该范围选择数据框的子集
subset = df.iloc[:, small_range]
print(subset)

| | country | continent | year | lifeExp | pop |
|---|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 | 8425333 |
| 1 | Afghanistan | Asia | 1957 | 30.332 | 9240934 |
| 2 | Afghanistan | Asia | 1962 | 31.997 | 10267083 |
| 3 | Afghanistan | Asia | 1967 | 34.020 | 11537966 |
| 4 | Afghanistan | Asia | 1972 | 36.088 | 13079460 |
| ... | ... | ... | ... | ... | ... |
| 1699 | Zimbabwe | Africa | 1987 | 62.351 | 9216418 |
| 1700 | Zimbabwe | Africa | 1992 | 60.377 | 10704340 |
| 1701 | Zimbabwe | Africa | 1997 | 46.809 | 11404948 |
| 1702 | Zimbabwe | Africa | 2002 | 39.989 | 11926563 |
| 1703 | Zimbabwe | Africa | 2007 | 43.487 | 12311143 |

[1704 rows x 5 columns]

# 创建一个从3到5（包含）的范围
small_range = list(range(3, 6))
print(small_range)

[3, 4, 5]

subset = df.iloc[:, small_range]
print(subset)

| | lifeExp | pop | gdpPercap |
|---|---|---|---|
| 0 | 28.801 | 8425333 | 779.445314 |
| 1 | 30.332 | 9240934 | 820.853030 |
| 2 | 31.997 | 10267083 | 853.100710 |
| 3 | 34.020 | 11537966 | 836.197138 |
| 4 | 36.088 | 13079460 | 739.981106 |
| ... | ... | ... | ... |
| 1699 | 62.351 | 9216418 | 706.157306 |
| 1700 | 60.377 | 10704340 | 693.420786 |
| 1701 | 46.809 | 11404948 | 792.449960 |
| 1702 | 39.989 | 11926563 | 672.038623 |
| 1703 | 43.487 | 12311143 | 469.709298 |

[1704 rows x 3 columns]

# 创建一个从0到5（包含）的范围，每隔一个整数
small_range = list(range(0, 6, 2))
subset = df.iloc[:, small_range]
print(subset)

| | country | year | pop |
|---|---|---|---|
| 0 | Afghanistan | 1952 | 8425333 |
| 1 | Afghanistan | 1957 | 9240934 |
| 2 | Afghanistan | 1962 | 10267083 |
| 3 | Afghanistan | 1967 | 11537966 |
| 4 | Afghanistan | 1972 | 13079460 |
| ... | ... | ... | ... |
| 1699 | Zimbabwe | 1987 | 9216418 |
| 1700 | Zimbabwe | 1992 | 10704340 |
| 1701 | Zimbabwe | 1997 | 11404948 |
| 1702 | Zimbabwe | 2002 | 11926563 |
| 1703 | Zimbabwe | 2007 | 12311143 |

[1704 rows x 3 columns]

print(df.columns)

Index(['country', 'continent', 'year', 'lifeExp', 'pop',
       'gdpPercap'],
      dtype='object')

small_range = list(range(3))
subset = df.iloc[:, small_range]
print(subset)

| | country | continent | year |
|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 |
| 1 | Afghanistan | Asia | 1957 |
| 2 | Afghanistan | Asia | 1962 |
| 3 | Afghanistan | Asia | 1967 |
| 4 | Afghanistan | Asia | 1972 |
| ... | ... | ... | ... |
| 1699 | Zimbabwe | Africa | 1987 |
| 1700 | Zimbabwe | Africa | 1992 |
| 1701 | Zimbabwe | Africa | 1997 |
| 1702 | Zimbabwe | Africa | 2002 |
| 1703 | Zimbabwe | Africa | 2007 |

[1704 rows x 3 columns]

# 切片前3列
subset = df.iloc[:, :3]
print(subset)

| | country | continent | year |
|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 |
| 1 | Afghanistan | Asia | 1957 |
| 2 | Afghanistan | Asia | 1962 |
| 3 | Afghanistan | Asia | 1967 |
| 4 | Afghanistan | Asia | 1972 |
| ... | ... | ... | ... |
| 1699 | Zimbabwe | Africa | 1987 |
| 1700 | Zimbabwe | Africa | 1992 |
| 1701 | Zimbabwe | Africa | 1997 |
| 1702 | Zimbabwe | Africa | 2002 |
| 1703 | Zimbabwe | Africa | 2007 |

[1704 rows x 3 columns]

small_range = list(range(3, 6))
subset = df.iloc[:, small_range]
print(subset)

| | lifeExp | pop | gdpPercap |
|---|---|---|---|
| 0 | 28.801 | 8425333 | 779.445314 |
| 1 | 30.332 | 9240934 | 820.853030 |
| 2 | 31.997 | 10267083 | 853.100710 |
| 3 | 34.020 | 11537966 | 836.197138 |
| 4 | 36.088 | 13079460 | 739.981106 |
| ... | ... | ... | ... |
| 1699 | 62.351 | 9216418 | 706.157306 |
| 1700 | 60.377 | 10704340 | 693.420786 |
| 1701 | 46.809 | 11404948 | 792.449960 |
| 1702 | 39.989 | 11926563 | 672.038623 |
| 1703 | 43.487 | 12311143 | 469.709298 |

[1704 rows x 3 columns]

# 切片第3到5列（包含）
subset = df.iloc[:, 3:6]
print(subset)

| | lifeExp | pop | gdpPercap |
|---|---|---|---|
| 0 | 28.801 | 8425333 | 779.445314 |
| 1 | 30.332 | 9240934 | 820.853030 |
| 2 | 31.997 | 10267083 | 853.100710 |
| 3 | 34.020 | 11537966 | 836.197138 |
| 4 | 36.088 | 13079460 | 739.981106 |
| ... | ... | ... | ... |
| 1699 | 62.351 | 9216418 | 706.157306 |
| 1700 | 60.377 | 10704340 | 693.420786 |
| 1701 | 46.809 | 11404948 | 792.449960 |
| 1702 | 39.989 | 11926563 | 672.038623 |
| 1703 | 43.487 | 12311143 | 469.709298 |

[1704 rows x 3 columns]

small_range = list(range(0, 6, 2))
subset = df.iloc[:, small_range]
print(subset)

| | country | year | pop |
|---|---|---|---|
| 0 | Afghanistan | 1952 | 8425333 |
| 1 | Afghanistan | 1957 | 9240934 |
| 2 | Afghanistan | 1962 | 10267083 |
| 3 | Afghanistan | 1967 | 11537966 |
| 4 | Afghanistan | 1972 | 13079460 |
| ... | ... | ... | ... |
| 1699 | Zimbabwe | 1987 | 9216418 |
| 1700 | Zimbabwe | 1992 | 10704340 |
| 1701 | Zimbabwe | 1997 | 11404948 |
| 1702 | Zimbabwe | 2002 | 11926563 |
| 1703 | Zimbabwe | 2007 | 12311143 |

[1704 rows x 3 columns]

## 数据处理与分析示例

### 数据加载与查看

```
# slice every other columns
subset = df.iloc[:, 0:6:2]
print(subset)
```

| | country | year | pop |
|---|---|---|---|
| 0 | Afghanistan | 1952 | 8425333 |
| 1 | Afghanistan | 1957 | 9240934 |
| 2 | Afghanistan | 1962 | 10267083 |
| 3 | Afghanistan | 1967 | 11537966 |
| 4 | Afghanistan | 1972 | 13079460 |
| ... | ... | ... | ... |
| 1699 | Zimbabwe | 1987 | 9216418 |
| 1700 | Zimbabwe | 1992 | 10704340 |
| 1701 | Zimbabwe | 1997 | 11404948 |
| 1702 | Zimbabwe | 2002 | 11926563 |
| 1703 | Zimbabwe | 2007 | 12311143 |

[1704 rows x 3 columns]

```
# get the 1st, 100th, and 1000th rows
# from the 1st, 4th, and 6th column
# note the columns we are hoping to get are:
# country, lifeExp, and gdpPercap
print(df.iloc[[0, 99, 999], [0, 3, 5]])
```

| | country | lifeExp | gdpPercap |
|---|---|---|---|
| 0 | Afghanistan | 28.801 | 779.445314 |
| 99 | Bangladesh | 43.453 | 721.186086 |
| 999 | Mongolia | 51.253 | 1226.041130 |

```
# if we use the column names directly,
# it makes the code a bit easier to read
# note now we have to use loc, instead of iloc
print(df.loc[[0, 99, 999], ['country', 'lifeExp', 'gdpPercap']])
```

| | country | lifeExp | gdpPercap |
|---|---|---|---|
| 0 | Afghanistan | 28.801 | 779.445314 |
| 99 | Bangladesh | 43.453 | 721.186086 |
| 999 | Mongolia | 51.253 | 1226.041130 |

```
print(df.loc[10:13, :])
```

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 10 | Afghanistan | Asia | 2002 | 42.129 | 25268405 | 726.734055 |
| 11 | Afghanistan | Asia | 2007 | 43.828 | 31889923 | 974.580338 |
| 12 | Albania | Europe | 1952 | 55.230 | 1282697 | 1601.056136 |
| 13 | Albania | Europe | 1957 | 59.280 | 1476505 | 1942.284244 |

```
print(df.iloc[10:13, :])
```

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 10 | Afghanistan | Asia | 2002 | 42.129 | 25268405 | 726.734055 |
| 11 | Afghanistan | Asia | 2007 | 43.828 | 31889923 | 974.580338 |
| 12 | Albania | Europe | 1952 | 55.230 | 1282697 | 1601.056136 |

```
print(df)
```

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 | 8425333 | 779.445314 |
| 1 | Afghanistan | Asia | 1957 | 30.332 | 9240934 | 820.853030 |
| 2 | Afghanistan | Asia | 1962 | 31.997 | 10267083 | 853.100710 |
| 3 | Afghanistan | Asia | 1967 | 34.020 | 11537966 | 836.197138 |
| 4 | Afghanistan | Asia | 1972 | 36.088 | 13079460 | 739.981106 |
| ... | ... | ... | ... | ... | ... | ... |
| 1699 | Zimbabwe | Africa | 1987 | 62.351 | 9216418 | 706.157306 |
| 1700 | Zimbabwe | Africa | 1992 | 60.377 | 10704340 | 693.420786 |
| 1701 | Zimbabwe | Africa | 1997 | 46.809 | 11404948 | 792.449960 |
| 1702 | Zimbabwe | Africa | 2002 | 39.989 | 11926563 | 672.038623 |
| 1703 | Zimbabwe | Africa | 2007 | 43.487 | 12311143 | 469.709298 |

[1704 rows x 6 columns]

### 数据分组与聚合

```
# For each year in our data, what was the average life expectancy?
# To answer this question, we need to:
# 1. split our data into parts by year
# 2. get the 'lifeExp' column
# 3. calculate the mean
print(df.groupby('year')['lifeExp'].mean())
```

| year | lifeExp |
|---|---|
| 1952 | 49.057620 |
| 1957 | 51.507401 |
| 1962 | 53.609249 |
| 1967 | 55.678290 |
| 1972 | 57.647386 |
| ... | ... |
| 1987 | 63.212613 |
| 1992 | 64.160338 |
| 1997 | 65.014676 |
| 2002 | 65.694923 |
| 2007 | 67.007423 |

Name: lifeExp, Length: 12, dtype: float64

```
# create grouped object by year
grouped_year_df = df.groupby('year')
print(type(grouped_year_df))
```

<class 'pandas.core.groupby.generic.DataFrameGroupBy'>

```
print(grouped_year_df)
```

<pandas.core.groupby.generic.DataFrameGroupBy object at 0x15fdb7df0>

```
grouped_year_df_lifeExp = grouped_year_df['lifeExp']
print(type(grouped_year_df_lifeExp))
```

<class 'pandas.core.groupby.generic.SeriesGroupBy'>

```
print(grouped_year_df_lifeExp)
```

<pandas.core.groupby.generic.SeriesGroupBy object at 0x106c55ae0>

```
mean_lifeExp_by_year = grouped_year_df_lifeExp.mean()
print(mean_lifeExp_by_year)
```

year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64

```
# the backslash allows us to break up 1 long line of python code
# into multiple lines
# df.groupby(['year', 'continent'])[['lifeExp', 'gdpPercap']].mean()
# is the same as
multi_group_var = df\n    .groupby(['year', 'continent'])\n    [['lifeExp', 'gdpPercap']]\n    .mean()
```

```
# look at the first 10 rows
print(multi_group_var)
```

| | lifeExp | gdpPercap |
|---|---|---|
| year | continent | |
| 1952 | Africa | 39.135500 | 1252.572466 |
| | Americas | 53.279840 | 4079.062552 |
| | Asia | 46.314394 | 5195.484004 |
| | Europe | 64.408500 | 5661.057435 |
| | Oceania | 69.255000 | 10298.085650 |
| ... | ... | ... |
| 2007 | Africa | 54.806038 | 3089.032605 |
| | Americas | 73.608120 | 11003.031625 |
| | Asia | 70.728485 | 12473.026870 |
| | Europe | 77.648600 | 25054.481636 |
| | Oceania | 80.719500 | 29810.188275 |

[60 rows x 2 columns]

```
# we can also wrap the entire statement
# around round parentheses
# with each .method() on a new line
# this is the preferred style for writing "method chaining"
multi_group_var = (
    df
    .groupby(['year', 'continent'])
    [['lifeExp', 'gdpPercap']]
    .mean()
)

flat = multi_group_var.reset_index()
print(flat)
```

| | year | continent | lifeExp | gdpPercap |
|---|---|---|---|---|
| 0 | 1952 | Africa | 39.135500 | 1252.572466 |
| 1 | 1952 | Americas | 53.279840 | 4079.062552 |
| 2 | 1952 | Asia | 46.314394 | 5195.484004 |
| 3 | 1952 | Europe | 64.408500 | 5661.057435 |
| 4 | 1952 | Oceania | 69.255000 | 10298.085650 |
| .. | ... | ... | ... | ... |
| 55 | 2007 | Africa | 54.806038 | 3089.032605 |
| 56 | 2007 | Americas | 73.608120 | 11003.031625 |
| 57 | 2007 | Asia | 70.728485 | 12473.026870 |
| 58 | 2007 | Europe | 77.648600 | 25054.481636 |
| 59 | 2007 | Oceania | 80.719500 | 29810.188275 |

[60 rows x 4 columns]

```
# use the nunique (number unique)
# to calculate the number of unique values in a series
print(df.groupby('continent')['country'].nunique())
```

continent
Africa       52
Americas     25
Asia         33
Europe       30
Oceania       2
Name: country, dtype: int64

```
global_yearly_life_expectancy = df.groupby('year')['lifeExp'].mean()
print(global_yearly_life_expectancy)
```

year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64

### 数据可视化

```
# matplotlib is the default plotting library
# we need to import first
import matplotlib.pyplot as plt

# use the .plot() DataFrame method
global_yearly_life_expectancy.plot()

# show the plot
plt.show()
```

### Series与DataFrame创建

```
import pandas as pd

s = pd.Series(['banana', 42])
print(s)
```

0    banana
1         42
dtype: object

```
# manually assign index values to a series
# by passing a Python list
s = pd.Series(
    data=["Wes McKinney", "Creator of Pandas"],
    index=["Person", "Who"],
)

print(s)
```

Person         Wes McKinney
Who       Creator of Pandas
dtype: object

```
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61],
    }
)

print(scientists)
```

```
scientists = pd.DataFrame(
    data={
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61],
    },
    index=["Rosaline Franklin", "William Gosset"],
    columns=["Occupation", "Born", "Died", "Age"],
)
print(scientists)
```

```
# create our example dataframe
# with a row index label
scientists = pd.DataFrame(
```

data={
    "Occupation": ["Chemist", "Statistician"],
    "Born": ["1920-07-25", "1876-06-13"],
    "Died": ["1958-04-16", "1937-10-16"],
    "Age": [37, 61],
},
index=["Rosaline Franklin", "William Gosset"],
columns=["Occupation", "Born", "Died", "Age"],
)

print(scientists)

```
Occupation          Born          Died  Age
Rosaline Franklin      Chemist  1920-07-25  1958-04-16   37
William Gosset   Statistician  1876-06-13  1937-10-16   61
```

```python
# 按行索引标签选择
first_row = scientists.loc['William Gosset']
print(type(first_row))
```

```
<class 'pandas.core.series.Series'>
```

```python
print(first_row)
```

```
Occupation    Statistician
Born          1876-06-13
Died          1937-10-16
Age                    61
Name: William Gosset, dtype: object
```

```python
print(first_row.index)
```

```
Index(['Occupation', 'Born', 'Died', 'Age'], dtype='object')
```

```python
print(first_row.values)
```

```
['Statistician' '1876-06-13' '1937-10-16' 61]
```

```python
print(first_row.keys())
```

```
Index(['Occupation', 'Born', 'Died', 'Age'], dtype='object')
```

```python
# 使用属性获取第一个索引
print(first_row.index[0])
```

```
Occupation
```

```python
# 使用方法获取第一个索引
print(first_row.keys()[0])
```

```
Occupation
```

```python
# 计算平均值
print(ages.mean())
```

```
49.0
```

```python
# 计算最小值
print(ages.min())
```

```
37
```

```python
# 计算最大值
print(ages.max())
```

```
61
```

```python
# 计算标准差
print(ages.std())
```

```
16.97056274847714
```

```python
scientists = pd.read_csv('data/scientists.csv')
```

```python
ages = scientists['Age']
print(ages)
```

```python
print(ages[ages > ages.mean()])
```

```
1    61
2    90
3    66
7    77
Name: Age, dtype: int64
```

```python
print(ages > ages.mean())
```

```
0    False
1     True
2     True
3     True
4    False
5    False
6    False
7     True
Name: Age, dtype: bool
```

```python
print(type(ages > ages.mean()))
```

```
<class 'pandas.core.series.Series'>
```

```python
# 获取索引 0, 1, 4, 5, 和 7
manual_bool_values = [
    True,  # 0
    True,  # 1
    False, # 2
    False, # 3
    True,  # 4
    True,  # 5
    False, # 6
    True,  # 7
]
print(ages[manual_bool_values])
```

```
0    37
1    61
4    56
5    45
7    77
Name: Age, dtype: int64
```

```python
print(ages + pd.Series([1, 100]))
```

```
0     38.0
1    161.0
2      NaN
3      NaN
4      NaN
5      NaN
6      NaN
7      NaN
dtype: float64
```

```python
import numpy as np
```

```python
# 这将导致错误
print(ages + np.array([1, 100]))
```

```python
# 数据中显示的年龄
print(ages)
```

```
0    37
1    61
2    90
3    66
4    56
5    45
6    41
7    77
Name: Age, dtype: int64
```

```python
rev_ages = ages.sort_index(ascending=False)
print(rev_ages)
```

```
7    77
6    41
5    45
4    56
3    66
2    90
1    61
0    37
Name: Age, dtype: int64
```

```python
# 参考输出以显示索引标签对齐
print(ages * 2)
```

```
0     74
1    122
2    180
3    132
4    112
5     90
6     82
7    154
Name: Age, dtype: int64
```

```python
# 注意我们如何得到相同的值
# 即使向量是反向的
print(ages + rev_ages)
```

```
0     74
1    122
2    180
3    132
4    112
5     90
6     82
7    154
Name: Age, dtype: int64
```

```python
scientists.index
```

```
RangeIndex(start=0, stop=8, step=1)
```

```python
scientists.columns
```

```
Index(['Name', 'Born', 'Died', 'Age', 'Occupation'], dtype='object')
```

```python
scientists.values
```

```
array([['Rosaline Franklin', '1920-07-25', '1958-04-16', 37, 'Chemist'],
       ['William Gosset', '1876-06-13', '1937-10-16', 61, 'Statistician'],
       ['Florence Nightingale', '1820-05-12', '1910-08-13', 90, 'Nurse'],
       ['Marie Curie', '1867-11-07', '1934-07-04', 66, 'Chemist'],
       ['Rachel Carson', '1907-05-27', '1964-04-14', 56, 'Biologist'],
       ['John Snow', '1813-03-15', '1858-06-16', 45, 'Physician'],
       ['Alan Turing', '1912-06-23', '1954-06-07', 41,
        'Computer Scientist'],
       ['Johann Gauss', '1777-04-30', '1855-02-23', 77, 'Mathematician']],
      dtype=object)
```

```python
# 布尔向量将子集化行
print(scientists.loc[scientists['Age'] > scientists['Age'].mean()])
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 61 | Statistician |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 90 | Nurse |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 66 | Chemist |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 77 | Mathematician |

```python
first_half = scientists[:4]
second_half = scientists[4:]
```

```python
print(first_half)
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 37 | Chemist |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 61 | Statistician |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 90 | Nurse |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 66 | Chemist |

```python
print(second_half)
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 56 | Biologist |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 45 | Physician |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 41 | Computer Scientist |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 77 | Mathematician |

```python
# 乘以标量
print(scientists * 2)
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 0 | Rosaline FranklinRosaline Franklin | 1920-07-251920-07-25 | 1958-04-161958-04-16 | 74 | ChemistChemist |
| 1 | William GossetWilliam Gosset | 1876-06-131876-06-13 | 1937-10-161937-10-16 | 122 | StatisticianStatistician |
| 2 | Florence NightingaleFlorence Nightingale | 1820-05-121820-05-12 | 1910-08-131910-08-13 | 180 | NurseNurse |
| 3 | Marie CurieMarie Curie | 1867-11-071867-11-07 | 1934-07-041934-07-04 | 132 | ChemistChemist |
| 4 | Rachel CarsonRachel Carson | 1907-05-271907-05-27 | 1964-04-141964-04-14 | 112 | BiologistBiologist |
| 5 | John SnowJohn Snow | 1813-03-151813-03-15 | 1858-06-161858-06-16 | 90 | PhysicianPhysician |
| 6 | Alan TuringAlan Turing | 1912-06-231912-06-23 | 1954-06-071954-06-07 | 82 | Computer ScientistComputer Scientist |
| 7 | Johann GaussJohann Gauss | 1777-04-301777-04-30 | 1855-02-231855-02-23 | 154 | MathematicianMathematician |

```python
# 将 'Born' 列格式化为日期时间
born_datetime = pd.to_datetime(scientists['Born'], format='%Y-%m-%d')
print(born_datetime)
```

```
0    1920-07-25
1    1876-06-13
2    1820-05-12
3    1867-11-07
4    1907-05-27
5    1813-03-15
6    1912-06-23
7    1777-04-30
Name: Born, dtype: datetime64[ns]
```

```python
# 将 'Died' 列格式化为日期时间
died_datetime = pd.to_datetime(scientists['Died'], format='%Y-%m-%d')
```

```python
scientists['born_dt'], scientists['died_dt'] = (
    born_datetime,
    died_datetime
)

print(scientists.head())
```

```
Name            Born        Died  Age  Occupation  \n0    Rosaline Franklin  1920-07-25  1958-04-16   37     Chemist   
1          William Gosset  1876-06-13  1937-10-16   61  Statistician   
2  Florence Nightingale  1820-05-12  1910-08-13   90       Nurse   
3            Marie Curie  1867-11-07  1934-07-04   66     Chemist   
4          Rachel Carson  1907-05-27  1964-04-14   56   Biologist   

      born_dt     died_dt  
0  1920-07-25  1958-04-16  
1  1876-06-13  1937-10-16  
2  1820-05-12  1910-08-13  
3  1867-11-07  1934-07-04  
4  1907-05-27  1964-04-14
```

```python
print(scientists.shape)
```

```
(8, 7)
```

```python
print(scientists.dtypes)
```

```
Name                     object
Born                     object
Died                     object
Age                       int64
Occupation               object
born_dt          datetime64[ns]
died_dt          datetime64[ns]
dtype: object
```

```python
# frac=1 告诉 pandas 随机选择 100% 的值
# random_state 使每次随机化结果相同
scientists["Age"] = scientists["Age"].sample(frac=1, random_state=42)
```

```python
# 上一行代码等同于
scientists['Age'] = (
    scientists['Age']
    .sample(frac=1, random_state=42)
)
```

```python
scientists['Age'] = (
    scientists['Age']
    .sample(frac=1, random_state=42)
    .values  # 移除索引，使其不会自动对齐值
)
```

```python
print(scientists['Age'])
```

```
0    61
1    45
2    37
3    77
4    90
5    56
6    66
7    41
Name: Age, dtype: int64
```

# 日期相减将得到天数
scientists['age_days'] = (
    scientists['died_dt'] - scientists['born_dt']
)

print(scientists)

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days |
|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days |

# 我们可以使用 astype 方法
# 将值转换为仅包含年份
scientists['age_years'] = (
    scientists['age_days']
    .astype('timedelta64[Y]')
)
print(scientists)

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

scientists = scientists.assign(
    # 等号左侧是新列
    # 等号右侧是如何计算值
    # 用逗号分隔新列
    age_days_assign=scientists['died_dt'] - scientists['born_dt'],
    age_year_assign=scientists['age_days'].astype('timedelta64[Y]')
)

print(scientists)

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|
| Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

| age_days_assign | age_year_assign |
|---|---|
| 13779 days | 37.0 |
| 22404 days | 61.0 |
| 32964 days | 90.0 |
| 24345 days | 66.0 |
| 20777 days | 56.0 |
| 16529 days | 45.0 |
| 15324 days | 41.0 |
| 28422 days | 77.0 |

scientists = scientists.assign(
    age_days_assign=scientists["died_dt"] - scientists["born_dt"],
    age_year_assign=lambda df_: df_["age_days_assign"].astype(
        "timedelta64[Y]"
    ),
)
print(scientists)

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

| | age_days_assign | age_year_assign |
|---|---|---|
| 0 | 13779 days | 37.0 |
| 1 | 22404 days | 61.0 |
| 2 | 32964 days | 90.0 |
| 3 | 24345 days | 66.0 |
| 4 | 20777 days | 56.0 |
| 5 | 16529 days | 45.0 |
| 6 | 15324 days | 41.0 |
| 7 | 28422 days | 77.0 |

# 数据中当前的所有列
print(scientists.columns)

Index(['Name', 'Born', 'Died', 'Age', 'Occupation', 'born_dt',
       'died_dt', 'age_days', 'age_years', 'age_days_assign',
       'age_year_assign'],
      dtype='object')

# 删除打乱顺序的年龄列
# 通过提供 axis=1 参数来按列删除
scientists_dropped = scientists.drop(['Age'], axis="columns")

# 删除列后的列
print(scientists_dropped.columns)

Index(['Name', 'Born', 'Died', 'Occupation', 'born_dt', 'died_dt',
       'age_days', 'age_years', 'age_days_assign',
       'age_year_assign'],
      dtype='object')

names = scientists['Name']
print(names)

0        Rosaline Franklin
1          William Gosset
2    Florence Nightingale
3            Marie Curie
4          Rachel Carson
5            John Snow
6           Alan Turing
7          Johann Gauss
Name: Name, dtype: object

# 传入要保存的路径字符串
names.to_pickle('output/scientists_names_series.pickle')

scientists.to_pickle('output/scientists_df.pickle')

# 对于 Series
series_pickle = pd.read_pickle(
    "output/scientists_names_series.pickle"
)
print(series_pickle)

0        Rosaline Franklin
1          William Gosset
2    Florence Nightingale
3            Marie Curie
4          Rachel Carson
5            John Snow
6           Alan Turing
7          Johann Gauss
Name: Name, dtype: object

# 对于 DataFrame
dataframe_pickle = pd.read_pickle('output/scientists_df.pickle')
print(dataframe_pickle)

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

| | age_days_assign | age_year_assign |
|---|---|---|
| 0 | 13779 days | 37.0 |
| 1 | 22404 days | 61.0 |
| 2 | 32964 days | 90.0 |
| 3 | 24345 days | 66.0 |
| 4 | 20777 days | 56.0 |
| 5 | 16529 days | 45.0 |
| 6 | 15324 days | 41.0 |
| 7 | 28422 days | 77.0 |

# 不要在 CSV 输出中写入行名
scientists.to_csv('output/scientists_df_no_index.csv', index=False)

print(names)

0         Rosaline Franklin
1           William Gosset
2    Florence Nightingale
3             Marie Curie
4           Rachel Carson
5              John Snow
6             Alan Turing
7           Johann Gauss
Name: Name, dtype: object

# 将 Series 转换为 DataFrame
# 然后保存为 Excel 文件
names_df = names.to_frame()

# 保存为 Excel 文件
names_df.to_excel(
    'output/scientists_names_series_df.xls', engine='openpyxl'
)

# 将 DataFrame 保存为 Excel 格式
scientists.to_excel(
    "output/scientists_df.xlsx",
    sheet_name="scientists",
    index=False
)

# 保存为 feather 文件
scientists.to_feather('output/scientists.feather')

# 读取 feather 文件
sci_feather = pd.read_feather('output/scientists.feather')

print(sci_feather)

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

| | age_days_assign | age_year_assign |
|---|---|---|
| 0 | 13779 days | 37.0 |
| 1 | 22404 days | 61.0 |
| 2 | 32964 days | 90.0 |
| 3 | 24345 days | 66.0 |
| 4 | 20777 days | 56.0 |
| 5 | 16529 days | 45.0 |
| 6 | 15324 days | 41.0 |
| 7 | 28422 days | 77.0 |

# 前 2 行数据
sci_sub_dict = scientists.head(2)

# 将 DataFrame 转换为字典
sci_dict = sci_sub_dict.to_dict()

# 使用 pretty print 库打印字典
import pprint
pprint.pprint(sci_dict)

{'Age': {0: 61, 1: 45},
 'Born': {0: '1920-07-25', 1: '1876-06-13'},
 'Died': {0: '1958-04-16', 1: '1937-10-16'},
 'Name': {0: 'Rosaline Franklin', 1: 'William Gosset'},
 'Occupation': {0: 'Chemist', 1: 'Statistician'},
 'age_days': {0: Timedelta('13779 days 00:00:00'),
              1: Timedelta('22404 days 00:00:00')},
 'age_days_assign': {0: Timedelta('13779 days 00:00:00'),
                     1: Timedelta('22404 days 00:00:00')},
 'age_year_assign': {0: 37.0, 1: 61.0},
 'age_years': {0: 37.0, 1: 61.0},
 'born_dt': {0: Timestamp('1920-07-25 00:00:00'),
             1: Timestamp('1876-06-13 00:00:00')},
 'died_dt': {0: Timestamp('1958-04-16 00:00:00'),
             1: Timestamp('1937-10-16 00:00:00')}}

# 将字典对象读回 DataFrame
sci_dict_df = pd.DataFrame.from_dict(sci_dict)
print(sci_dict_df)

          Name        Born        Died  Age  Occupation  \n0  Rosaline Franklin  1920-07-25  1958-04-16   61     Chemist   
1      William Gosset  1876-06-13  1937-10-16   45  Statistician   

    born_dt    died_dt  age_days  age_years  age_days_assign  \n0  1920-07-25  1958-04-16  13779 days       37.0     13779 days   
1  1876-06-13  1937-10-16  22404 days       61.0     22404 days   

   age_year_assign  
0             37.0  
1             61.0

# 将 DataFrame 转换为字典
sci_json = sci_sub_dict.to_json(
    orient='records', indent=2, date_format="iso"
)

pprint.pprint(sci_json)

('[\n'
 '  {\n'
 '    "Name": "Rosaline Franklin",\n'
 '    "Born": "1920-07-25",\n'
 '    "Died": "1958-04-16",\n'
 '    "Age": 61,\n'
 '    "Occupation": "Chemist",\n'
 '    "born_dt": "1920-07-25T00:00:00.000Z",\n'
 '    "died_dt": "1958-04-16T00:00:00.000Z",\n'
 '    "age_days": "P13779DT0H0M0S",\n'
 '    "age_years": 37.0,\n'
 '    "age_days_assign": "P13779DT0H0M0S",\n'
 '    "age_year_assign": 37.0\n'
 '  },\n'
 '  {\n'
 '    "Name": "William Gosset",\n'
 '    "Born": "1876-06-13",\n'
 '    "Died": "1937-10-16",\n'
 '    "Age": 45,\n'
 '    "Occupation": "Statistician",\n'
 '    "born_dt": "1876-06-13T00:00:00.000Z",\n'
 '    "died_dt": "1937-10-16T00:00:00.000Z",\n'
 '    "age_days": "P22404DT0H0M0S",\n'
 '    "age_years": 61.0,\n'
 '    "age_days_assign": "P22404DT0H0M0S",\n'
 '    "age_year_assign": 61.0\n'
 '  }\n'
 ']')

# 复制字符串以重新创建 DataFrame
sci_json_df = pd.read_json(
    ('[\n'
    '  {\n'
    '    "Name":"Rosaline Franklin",\n'
    '    "Born":"1920-07-25",\n'
    '    "Died":"1958-04-16",\n'
    '    "Age":61,\n'
    '    "Occupation":"Chemist",\n'
    '    "born_dt":"1920-07-25T00:00:00.000Z",\n'
    '    "died_dt":"1958-04-16T00:00:00.000Z",\n'
    '    "age_days":"P13779DT0H0M0S",\n'
    '    "age_years":37.0,\n'
    '    "age_days_assign":"P13779DT0H0M0S",\n'
    '    "age_year_assign":37.0\n'
    '  },\n'
    '  {\n'
    '    "Name":"William Gosset",\n'
    '    "Born":"1876-06-13",\n'
    '    "Died":"1937-10-16",\n'
    '    "Age":45,\n'
    '    "Occupation":"Statistician",\n'
    '    "born_dt":"1876-06-13T00:00:00.000Z",\n'
    '    "died_dt":"1937-10-16T00:00:00.000Z",\n'
    '    "age_days":"P22404DT0H0M0S",\n'
    '    "age_years":61.0,\n'
    '    "age_days_assign":"P22404DT0H0M0S",\n'
    '    "age_year_assign":61.0\n'
    '  }\n'
    ']'),
    orient="records"
)
print(sci_json_df)

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 | Chemist |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 | Statistician |

| | born_dt | died_dt |
|---|---|---|
| 0 | 1920-07-25T00:00:00.000Z | 1958-04-16T00:00:00.000Z |
| 1 | 1876-06-13T00:00:00.000Z | 1937-10-16T00:00:00.000Z |

| | age_days | age_years | age_days_assign | age_year_assign |
|---|---|---|---|---|
| 0 | P13779DT0H0M0S | 37 | P13779DT0H0M0S | 37 |
| 1 | P22404DT0H0M0S | 61 | P22404DT0H0M0S | 61 |

sci_json_df["died_dt_json"] = pd.to_datetime(sci_json_df["died_dt"])

print(sci_json_df)

          Name        Born        Died  Age  Occupation  \n0  Rosaline Franklin  1920-07-25  1958-04-16   61    Chemist   
1      William Gosset  1876-06-13  1937-10-16   45  Statistician   

             born_dt              died_dt  \n0  1920-07-25T00:00:00.000Z  1958-04-16T00:00:00.000Z   
1  1876-06-13T00:00:00.000Z  1937-10-16T00:00:00.000Z   

       age_days  age_years age_days_assign  age_year_assign  \n0  P13779DT0H0M0S         37  P13779DT0H0M0S               37   
1  P22404DT0H0M0S         61  P22404DT0H0M0S               61   

         died_dt_json  
0  1958-04-16 00:00:00+00:00  
1  1937-10-16 00:00:00+00:00

print(sci_json_df.dtypes)

Name                          object
Born                          object
Died                          object
Age                            int64
Occupation                   object
born_dt                      object
died_dt                      object
age_days                     object
age_years                     int64
age_days_assign              object
age_year_assign               int64
died_dt_json     datetime64[ns, UTC]
dtype: object

# anscombe 数据集可以在 seaborn 库中找到
import seaborn as sns
anscombe = sns.load_dataset("anscombe")
print(anscombe)

   dataset     x      y
0         I  10.0   8.04
1         I   8.0   6.95
2         I  13.0   7.58
3         I   9.0   8.81
4         I  11.0   8.33
..       ...   ...     ...
39       IV   8.0   5.25
40       IV  19.0  12.50
41       IV   8.0   5.56
42       IV   8.0   7.91
43       IV   8.0   6.89

[44 rows x 3 columns]

import matplotlib.pyplot as plt

# 创建数据子集
# 仅包含 anscombe 中的数据集 1
dataset_1 = anscombe[anscombe['dataset'] == 'I']

plt.plot(dataset_1['x'], dataset_1['y'])
plt.show()  # 需要此命令来显式显示图表

plt.plot(dataset_1['x'], dataset_1['y'], 'o')
plt.show()

## 创建安斯库姆数据的子集
data set_2 = anscombe[anscombe['data set'] == 'II']
data set_3 = anscombe[anscombe['data set'] == 'III']
data set_4 = anscombe[anscombe['data set'] == 'IV']

## 创建整个图形对象，子图将放置于此
fig = plt.figure()

## 告诉图形对象子图应如何布局
# 在示例中，我们将有
# 2行绘图，每行有2个绘图

## 子图有2行2列，绘图位置1
axes1 = fig.add_subplot(2, 2, 1)

## 子图有2行2列，绘图位置2
axes2 = fig.add_subplot(2, 2, 2)

## 子图有2行2列，绘图位置3
axes3 = fig.add_subplot(2, 2, 3)

## 子图有2行2列，绘图位置4
axes4 = fig.add_subplot(2, 2, 4)

plt.show()

# 你需要一起运行所有绘图代码，与上面相同
fig = plt.figure()
axes1 = fig.add_subplot(2, 2, 1)
axes2 = fig.add_subplot(2, 2, 2)
axes3 = fig.add_subplot(2, 2, 3)
axes4 = fig.add_subplot(2, 2, 4)

# 为上面创建的每个坐标轴添加一个绘图
axes1.plot(data set_1['x'], data set_1['y'], 'o')
axes2.plot(data set_2['x'], data set_2['y'], 'o')
axes3.plot(data set_3['x'], data set_3['y'], 'o')
axes4.plot(data set_4['x'], data set_4['y'], 'o')

plt.show()

# 你需要一起运行所有绘图代码，与上面相同
fig = plt.figure()
axes1 = fig.add_subplot(2, 2, 1)
axes2 = fig.add_subplot(2, 2, 2)
axes3 = fig.add_subplot(2, 2, 3)
axes4 = fig.add_subplot(2, 2, 4)
axes1.plot(data set_1['x'], data set_1['y'], 'o')
axes2.plot(data set_2['x'], data set_2['y'], 'o')
axes3.plot(data set_3['x'], data set_3['y'], 'o')
axes4.plot(data set_4['x'], data set_4['y'], 'o')

# 为每个子图添加一个小标题
axes1.set_title("data set_1")
axes2.set_title("data set_2")
axes3.set_title("data set_3")
axes4.set_title("data set_4")

# 为整个图形添加一个标题（标题之上的标题）
fig.suptitle("Anscombe Data") # 注意 "suptitle" 的拼写

# 使用紧凑布局，使绘图和标题不重叠
fig.set_tight_layout(True)

# 显示图形
plt.show()

tips = sns.load_data set("tips")
print(tips)

| | total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | Female | No | Sun | Dinner | 2 |
| 1 | 10.34 | 1.66 | Male | No | Sun | Dinner | 3 |
| 2 | 21.01 | 3.50 | Male | No | Sun | Dinner | 3 |
| 3 | 23.68 | 3.31 | Male | No | Sun | Dinner | 2 |
| 4 | 24.59 | 3.61 | Female | No | Sun | Dinner | 4 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 239 | 29.03 | 5.92 | Male | No | Sat | Dinner | 3 |
| 240 | 27.18 | 2.00 | Female | Yes | Sat | Dinner | 2 |
| 241 | 22.67 | 2.00 | Male | Yes | Sat | Dinner | 2 |
| 242 | 17.82 | 1.75 | Male | No | Sat | Dinner | 2 |
| 243 | 18.78 | 3.00 | Female | No | Thur | Dinner | 2 |

[244 行 x 7 列]

# 创建图形对象
fig = plt.figure()

# 子图有1行1列，绘图位置1
axes1 = fig.add_subplot(1, 1, 1)

# 制作实际的直方图
axes1.hist(data=tips, x='total_bill', bins=10)

# 添加标签
axes1.set_title('总账单直方图')
axes1.set_xlabel('频率')
axes1.set_ylabel('总账单')

plt.show()

# 创建图形对象
scatter_plot = plt.figure()
axes1 = scatter_plot.add_subplot(1, 1, 1)

# 制作实际的散点图
axes1.scatter(data=tips, x='total_bill', y='tip')

# 添加标签
axes1.set_title('总账单与小费散点图')
axes1.set_xlabel('总账单')
axes1.set_ylabel('小费')

plt.show()

# 创建图形对象
boxplot = plt.figure()
axes1 = boxplot.add_subplot(1, 1, 1)

# 制作实际的箱线图
axes1.boxplot(
    # 箱线图的第一个参数是数据
    # 由于我们绘制多组数据
    # 我们必须将每组数据放入一个列表中
    x=[
        tips.loc[tips["sex"] == "Female", "tip"],
        tips.loc[tips["sex"] == "Male", "tip"],
    ],
    # 然后我们可以传入一个可选的标签参数
    # 来标记我们传递的数据
    labels=["Female", "Male"],
)

# 添加标签
axes1.set_xlabel('性别')
axes1.set_ylabel('小费')
axes1.set_title('按性别划分的小费箱线图')

plt.show()

# 分配颜色值
colors = {
    "Female": "#f1a340",  # 橙色
    "Male": "#998ec3",    # 紫色
}

scatter_plot = plt.figure()
axes1 = scatter_plot.add_subplot(1, 1, 1)

axes1.scatter(
    data=tips,
    x='total_bill',
    y='tip',

    # 根据聚会规模设置点的大小
    # 我们将值乘以10以使点更大
    # 并强调差异
    s=tips["size"] ** 2 * 10,

    # 使用我们上面的颜色值设置性别的颜色
    c=tips['sex'].map(colors),

    # 设置透明度，使点更透明
    # 这有助于处理重叠的点
    alpha=0.5
)

# 标记坐标轴
axes1.set_title('按性别着色并按规模调整大小')
axes1.set_xlabel('总账单')
axes1.set_ylabel('小费')

# 图形标题在顶部
scatter_plot.suptitle("总账单与小费")

plt.show()

# 如果尚未加载seaborn，请加载它
import seaborn as sns

tips = sns.load_data set("tips")

# 设置默认的seaborn上下文，针对论文打印进行优化
# 默认值是 "notebook"
sns.set_context("paper")

# subplots函数是创建单独图形对象并
# 向图形添加单独子图（坐标轴）的快捷方式
hist, ax = plt.subplots()

# 使用seaborn在坐标轴中绘制直方图
sns.histplot(data=tips, x="total_bill", ax=ax)

# 使用matplotlib表示法设置标题
ax.set_title('总账单直方图')

# 使用matplotlib显示图形
plt.show()

den, ax = plt.subplots()

sns.kdeplot(data=tips, x="total_bill", ax=ax)

ax.set_title('总账单密度')
ax.set_xlabel('总账单')
ax.set_ylabel('单位概率')

plt.show()

rug, ax = plt.subplots()

# 在我们创建的坐标轴中绘制两件事
sns.rugplot(data=tips, x="total_bill", ax=ax)
sns.histplot(data=tips, x="total_bill", ax=ax)

ax.set_title("总账单的地毯图和直方图")
ax.set_title("总账单")

plt.show()

# FacetGrid对象为我们创建图形和坐标轴
fig = sns.displot(data=tips, x="total_bill", kde=True, rug=True)

fig.set_axis_labels(x_var="总账单", y_var="计数")
fig.figure.suptitle('总账单分布')

plt.show()

count, ax = plt.subplots()

# 我们可以使用viridis调色板来帮助区分颜色
sns.countplot(data=tips, x='day', palette="viridis", ax=ax)

ax.set_title('天数计数')
ax.set_xlabel('星期几')
ax.set_ylabel('频率')

plt.show()

scatter, ax = plt.subplots()

# 如果不想要回归线，请使用 fit_reg=False
sns.scatterplot(data=tips, x='total_bill', y='tip', ax=ax)

ax.set_title('总账单和小费散点图')
ax.set_xlabel('总账单')
ax.set_ylabel('小费')

plt.show()

reg, ax = plt.subplots()

# 如果不想要回归线，请使用 fit_reg=False
sns.regplot(data=tips, x='total_bill', y='tip', ax=ax)

ax.set_title('总账单和小费回归图')
ax.set_xlabel('总账单')
ax.set_ylabel('小费')

plt.show()

# 如果不想要回归线，请使用
fig = sns.lmplot(data=tips, x='total_bill', y='tip')

plt.show()

# jointplot为我们创建图形和坐标轴
joint = sns.jointplot(data=tips, x='total_bill', y='tip')

joint.set_axis_labels(xlabel='总账单', ylabel='小费')

# 添加标题并将文本上移，以免与直方图冲突
joint.figure.suptitle('总账单和小费联合图', y=1.03)

plt.show()

# 我们可以使用 kind="hex" 的 jointplot 来绘制六边形分箱图
hexbin = sns.jointplot(
    data=tips, x="total_bill", y="tip", kind="hex"
)

hexbin.set_axis_labels(xlabel='总账单', ylabel='小费')
hexbin.figure.suptitle('总账单和小费六边形分箱图', y=1.03)

plt.show()

kde, ax = plt.subplots()

# shade 将填充轮廓
sns.kdeplot(data=tips, x="total_bill", y="tip", shade=True, ax=ax)

ax.set_title('总账单和小费核密度图')
ax.set_xlabel('总账单')
ax.set_ylabel('小费')

plt.show()

kde2d = sns.jointplot(data=tips, x="total_bill", y="tip", kind="kde")

kde2d.set_axis_labels(xlabel='总账单', ylabel='小费')
kde2d.fig.suptitle('总账单和小费二维核密度图', y=1.03)

plt.show()

import numpy as np

bar, ax = plt.subplots()

# 绘制每个时间段的平均总账单
# 均值使用 numpy 计算
sns.barplot(
    data=tips, x="time", y="total_bill", estimator=np.mean, ax=ax
)

ax.set_title('按时间段划分的平均总账单柱状图')
ax.set_xlabel('时间段')
ax.set_ylabel('平均总账单')

plt.show()

box, ax = plt.subplots()

# y 参数是可选的，但 x 必须是数值型变量
sns.boxplot(data=tips, x='time', y='total_bill', ax=ax)

ax.set_title('按时间段划分的总账单箱线图')
ax.set_xlabel('时间段')
ax.set_ylabel('总账单')

plt.show()

violin, ax = plt.subplots()

sns.violinplot(data=tips, x='time', y='total_bill', ax=ax)

ax.set_title('按时间段划分的总账单小提琴图')
ax.set_xlabel('时间段')
ax.set_ylabel('总账单')

plt.show()

# 创建包含2个子图的图形
box_violin, (ax1, ax2) = plt.subplots(nrows=1, ncols=2)

sns.boxplot(data=tips, x='time', y='total_bill', ax=ax1)
sns.violinplot(data=tips, x='time', y='total_bill', ax=ax2)

# 设置标题
ax1.set_title('箱线图')
ax1.set_xlabel('时间段')
ax1.set_ylabel('总账单')

ax2.set_title('小提琴图')
ax2.set_xlabel('时间段')
ax2.set_ylabel('总账单')

box_violin.suptitle("箱线图与小提琴图的比较")

# 调整图形间距，防止标签重叠
box_violin.set_tight_layout(True)

plt.show()

fig = sns.pairplot(data=tips)

fig.figure.suptitle(
    '小费数据的成对关系图', y=1.03
)

plt.show()

# 创建 PairGrid，使对角线图使用不同的比例尺
pair_grid = sns.PairGrid(tips, diag_sharey=False)

# 为上三角、下三角和对角线设置不同的绘图函数
# 函数需要返回 axes 对象，而不是 figure 对象

# 我们可以使用 plt.scatter 代替 sns.regplot
pair_grid = pair_grid.map_upper(sns.regplot)
pair_grid = pair_grid.map_lower(sns.kdeplot)
pair_grid = pair_grid.map_diag(sns.histplot)

plt.show()

violin, ax = plt.subplots()

sns.violinplot(
    data=tips,
    x="time",
    y="total_bill",
    hue="smoker", # 根据吸烟者变量设置颜色
    split=True,
    palette="viridis", # 调色板指定色调的颜色
    
    ax=ax,
)

plt.show()

# 注意这里使用 lmplot 而不是 regplot 来返回一个 figure 对象
scatter = sns.lmplot(
    data=tips,
    x="total_bill",
    y="tip",
    hue="smoker",
    fit_reg=False,
    palette="viridis",
)

plt.show()

fig = sns.pairplot(
    tips,
    hue="time",
    palette="viridis",
    height=2,  # facet 高度，使整个图形更小
)
plt.show()

fig, ax = plt.subplots()

sns.scatterplot(
    data=tips,
    x="total_bill",
    y="tip",
    hue="time",
    size="size",
    palette="viridis",
    ax=ax,
)
plt.show()

anscombe_plot = sns.relplot(
    data=anscombe,
    x="x",
    y="y",
    kind="scatter",
    col="data set",
    col_wrap=2,
    height=2,
    aspect=1.6,  # 每个 facet 的宽高比
)

anscombe_plot.figure.set_tight_layout(True)

plt.show()

colors = {
    "Yes": "#f1a340", # 橙色
    "No" : "#998ec3", # 紫色
}
# 绘制分面散点图
# 这是绘制图形所需的部分
facet2 = sns.relplot(
    data=tips,
    x="total_bill",
    y="tip",
    hue="smoker",
    style="sex",
    kind="scatter",
    col="day",
    row="time",
    palette=colors,
    height=1.7,  # 调整以适应页面上的图形
)

# 以下是美化图形的部分
# 调整 facet 标题
facet2.set_titles(
    row_template="{row_name}",
    col_template="{col_name}"
)

# 调整图例位置，使其不与图形重叠
sns.move_legend(
    facet2,
    loc="lower center",
    bbox_to_anchor=(0.5, 1),
    ncol=2,  # 图例列数
    title=None,  # 图例标题
    frameon=False,  # 移除图例周围的边框
)

facet2.figure.set_tight_layout(True)
plt.show()

# 创建 FacetGrid
facet = sns.FacetGrid(tips, col='time')

# 为每个时间段绘制总账单的直方图
# 传入参数，就像直接传递给 sns.histplot() 一样
facet.map(sns.histplot, 'total_bill')
plt.show()

facet = sns.FacetGrid(
    tips, col='day', hue='sex', palette="viridis"
)
facet.map(plt.scatter, 'total_bill', 'tip')
facet.add_legend()
plt.show()

facet = sns.FacetGrid(
    tips, col='time', row='smoker', hue='sex', palette="viridis"
)
facet.map(plt.scatter, 'total_bill', 'tip')
plt.show()

# 用于比较的初始图形
fig, ax = plt.subplots()
sns.violinplot(
    data=tips, x="time", y="total_bill", hue="sex", split=True, ax=ax
)

plt.show()

# 使用此方法设置全局默认样式
# sns.set_style("whitegrid")

# 临时设置样式并绘图
# 如果使用 sns.set_style()，请移除 with 行和缩进
with sns.axes_style("darkgrid"):

    fig, ax = plt.subplots()
    sns.violinplot(
        data=tips, x="time", y="total_bill", hue="sex", split=True, ax=ax
    )

plt.show()

seaborn_styles = ["darkgrid", "whitegrid", "dark", "white", "ticks"]

fig = plt.figure()
for idx, style in enumerate(seaborn_styles):
    plot_position = idx + 1
    with sns.axes_style(style):
        ax = fig.add_subplot(2, 3, plot_position)
        violin = sns.violinplot(
            data=tips, x="time", y="total_bill", ax=ax
        )
        violin.set_title(style)
fig.set_tight_layout(True)
plt.show()

contexts = pd.DataFrame(
    {
        "paper": sns.plotting_context("paper"),
        "notebook": sns.plotting_context("notebook"),
        "talk": sns.plotting_context("talk"),
        "poster": sns.plotting_context("poster"),

    }
)
print(contexts)

| | paper | notebook | talk | poster |
|---|---|---|---|---|
| axes.linewidth | 1.0 | 1.25 | 1.875 | 2.5 |
| grid.linewidth | 0.8 | 1.00 | 1.500 | 2.0 |
| lines.linewidth | 1.2 | 1.50 | 2.250 | 3.0 |
| lines.markersize | 4.8 | 6.00 | 9.000 | 12.0 |
| patch.linewidth | 0.8 | 1.00 | 1.500 | 2.0 |
| xtick.major.width | 1.0 | 1.25 | 1.875 | 2.5 |
| ytick.major.width | 1.0 | 1.25 | 1.875 | 2.5 |
| xtick.minor.width | 0.8 | 1.00 | 1.500 | 2.0 |
| ytick.minor.width | 0.8 | 1.00 | 1.500 | 2.0 |
| xtick.major.size | 4.8 | 6.00 | 9.000 | 12.0 |
| ytick.major.size | 4.8 | 6.00 | 9.000 | 12.0 |
| xtick.minor.size | 3.2 | 4.00 | 6.000 | 8.0 |
| ytick.minor.size | 3.2 | 4.00 | 6.000 | 8.0 |
| font.size | 9.6 | 12.00 | 18.000 | 24.0 |
| axes.labelsize | 9.6 | 12.00 | 18.000 | 24.0 |
| axes.titlesize | 9.6 | 12.00 | 18.000 | 24.0 |
| xtick.labelsize | 8.8 | 11.00 | 16.500 | 22.0 |
| ytick.labelsize | 8.8 | 11.00 | 16.500 | 22.0 |
| legend.fontsize | 8.8 | 11.00 | 16.500 | 22.0 |
| legend.title_fontsize | 9.6 | 12.00 | 18.000 | 24.0 |

context_styles = contexts.columns

fig = plt.figure()
for idx, context in enumerate(context_styles):
    plot_position = idx + 1
    with sns.plotting_context(context):
        ax = fig.add_subplot(2, 2, plot_position)
        violin = sns.violinplot(
            data=tips, x="time", y="total_bill", ax=ax
        )
        violin.set_title(context)
fig.set_tight_layout(True)
plt.show()

box_violin, (ax1, ax2) = plt.subplots(nrows=1, ncols=2)

sns.boxplot(data=tips, x='time', y='total_bill', ax=ax1)
sns.violinplot(data=tips, x='time', y='total_bill', ax=ax2)

ax1.set_title('箱线图')
ax1.set_xlabel('时间段')
ax1.set_ylabel('总账单')

ax2.set_title('小提琴图')
ax2.set_xlabel('时间段')
ax2.set_ylabel('总账单')

box_violin.suptitle("箱线图与小提琴图的比较")

box_violin.set_tight_layout(True)
plt.show()

返回绘制了图形的 Axes 对象。

print(type(ax2))

<class 'matplotlib.axes._subplots.AxesSubplot'>

print(type(box_violin))

<class 'matplotlib.figure.Figure'>

fig = sns.pairplot(data=tips)
fig.figure.suptitle(
    '小费数据的成对关系图', y=1.03
)
plt.show()

print(type(fig))

<class 'seaborn.axisgrid.PairGrid'>

```python
# 在序列上
fig, ax = plt.subplots()
tips['total_bill'].plot.hist(ax=ax)
plt.show()
```

```python
# 在数据框上
# 设置 alpha 通道透明度以查看重叠的条形图
fig, ax = plt.subplots()
tips[['total_bill', 'tip']].plot.hist(alpha=0.5, bins=20, ax=ax)
plt.show()
```

```python
fig, ax = plt.subplots()
tips.plot.scatter(x='total_bill', y='tip', ax=ax)
plt.show()
```

```python
fig, ax = plt.subplots()
tips.plot.hexbin(x='total_bill', y='tip', ax=ax)
plt.show()
```

```python
fig, ax = plt.subplots()
tips.plot.hexbin(x='total_bill', y='tip', gridsize=10, ax=ax)
plt.show()
```

```python
import pandas as pd
pew = pd.read_csv('data/pew.csv')
```

```python
# 仅显示前几列
print(pew.iloc[:, 0:5])
```

| | religion | <$10k | $10-20k | $20-30k | $30-40k |
|---|---|---|---|---|---|
| 0 | Agnostic | 27 | 34 | 60 | 81 |
| 1 | Atheist | 12 | 27 | 37 | 52 |
| 2 | Buddhist | 27 | 21 | 30 | 34 |
| 3 | Catholic | 418 | 617 | 732 | 670 |
| 4 | Don't know/refused | 15 | 14 | 15 | 11 |
| ... | ... | ... | ... | ... | ... |
| 13 | Orthodox | 13 | 17 | 23 | 32 |
| 14 | Other Christian | 9 | 7 | 11 | 13 |
| 15 | Other Faiths | 20 | 33 | 40 | 46 |
| 16 | Other World Religions | 5 | 2 | 3 | 4 |
| 17 | Unaffiliated | 217 | 299 | 374 | 365 |

[18 行 x 5 列]

```python
# 我们不需要指定 value_vars，因为我们想要转换
# 除了 'religion' 列之外的所有列
pew_long = pew.melt(id_vars='religion')
```

```python
print(pew_long)
```

| | religion | variable | value |
|---|---|---|---|
| 0 | Agnostic | <$10k | 27 |
| 1 | Atheist | <$10k | 12 |
| 2 | Buddhist | <$10k | 27 |
| 3 | Catholic | <$10k | 418 |
| 4 | Don't know/refused | <$10k | 15 |
| ... | ... | ... | ... |
| 175 | Orthodox | Don't know/refused | 73 |
| 176 | Other Christian | Don't know/refused | 18 |
| 177 | Other Faiths | Don't know/refused | 71 |
| 178 | Other World Religions | Don't know/refused | 8 |
| 179 | Unaffiliated | Don't know/refused | 597 |

[180 行 x 3 列]

```python
# melt 方法
pew_long = pew.melt(id_vars='religion')

# melt 函数
pew_long = pd.melt(pew, id_vars='religion')
```

```python
pew_long = pew.melt(
    id_vars="religion", var_name="income", value_name="count"
)
```

```python
print(pew_long)
```

| | religion | income | count |
|---|---|---|---|
| 0 | Agnostic | <$10k | 27 |
| 1 | Atheist | <$10k | 12 |
| 2 | Buddhist | <$10k | 27 |
| 3 | Catholic | <$10k | 418 |
| 4 | Don't know/refused | <$10k | 15 |
| ... | ... | ... | ... |
| 175 | Orthodox | Don't know/refused | 73 |
| 176 | Other Christian | Don't know/refused | 18 |
| 177 | Other Faiths | Don't know/refused | 71 |
| 178 | Other World Religions | Don't know/refused | 8 |
| 179 | Unaffiliated | Don't know/refused | 597 |

[180 行 x 3 列]

```python
billboard = pd.read_csv('data/billboard.csv')
```

```python
# 查看前几行和列
print(billboard.iloc[0:5, 0:16])
```

| | year | artist | track | time | date.entered | wk1 | wk2 | wk3 | wk4 | wk5 | wk6 | wk7 | wk8 | wk9 | wk10 | wk11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | 87 | 82.0 | 72.0 | 77.0 | 87.0 | 94.0 | 99.0 | NaN | NaN | NaN | NaN |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2000-09-02 | 91 | 87.0 | 92.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 2000-04-08 | 81 | 70.0 | 68.0 | 67.0 | 66.0 | 57.0 | 54.0 | 53.0 | 51.0 | 51.0 | 51.0 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | 76 | 76.0 | 72.0 | 69.0 | 67.0 | 65.0 | 55.0 | 59.0 | 62.0 | 61.0 | 61.0 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 2000-04-15 | 57 | 34.0 | 25.0 | 17.0 | 17.0 | 31.0 | 36.0 | 49.0 | 53.0 | 57.0 | 64.0 |

```python
# 使用列表来引用多个变量
billboard_long = billboard.melt(
    id_vars=["year", "artist", "track", "time", "date.entered"],
    var_name="week",
    value_name="rating",
)

print(billboard_long)
```

| | year | artist | track | time | date.entered | week | rating |
|---|---|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk1 | 87.0 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2000-09-02 | wk1 | 91.0 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 2000-04-08 | wk1 | 81.0 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk1 | 76.0 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 2000-04-15 | wk1 | 57.0 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 24087 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 | 2000-04-29 | wk76 | NaN |
| 24088 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 | 2000-04-01 | wk76 | NaN |
| 24089 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 | 2000-03-18 | wk76 | NaN |
| 24090 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 | 2000-09-02 | wk76 | NaN |
| 24091 | 2000 | matchbox twenty | Bent | 4:12 | 2000-04-29 | wk76 | NaN |

[24092 行 x 7 列]

```python
ebola = pd.read_csv('data/country_timeseries.csv')
print(ebola.columns)
```

```
Index(['Date', 'Day', 'Cases_Guinea', 'Cases_Liberia',
       'Cases_SierraLeone', 'Cases_Nigeria', 'Cases_Senegal',
       'Cases_UnitedStates', 'Cases_Spain', 'Cases_Mali',
       'Deaths_Guinea', 'Deaths_Liberia', 'Deaths_SierraLeone',
       'Deaths_Nigeria', 'Deaths_Senegal', 'Deaths_UnitedStates',
       'Deaths_Spain', 'Deaths_Mali'],
      dtype='object')
```

```python
# 打印选定的行和列
print(ebola.iloc[:5, [0, 1, 2, 10]])
```

| | Date | Day | Cases_Guinea | Deaths_Guinea |
|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | 1786.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | 1781.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 1767.0 |
| 3 | 1/2/2015 | 286 | NaN | NaN |
| 4 | 12/31/2014 | 284 | 2730.0 | 1739.0 |

```python
ebola_long = ebola.melt(id_vars=['Date', 'Day'])
```

```python
print(ebola_long)
```

| | Date | Day | variable | value |
|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | Cases_Guinea | 2776.0 |
| 1 | 1/4/2015 | 288 | Cases_Guinea | 2775.0 |
| 2 | 1/3/2015 | 287 | Cases_Guinea | 2769.0 |
| 3 | 1/2/2015 | 286 | Cases_Guinea | NaN |
| 4 | 12/31/2014 | 284 | Cases_Guinea | 2730.0 |
| ... | ... | ... | ... | ... |
| 1947 | 3/27/2014 | 5 | Deaths_Mali | NaN |
| 1948 | 3/26/2014 | 4 | Deaths_Mali | NaN |
| 1949 | 3/25/2014 | 3 | Deaths_Mali | NaN |
| 1950 | 3/24/2014 | 2 | Deaths_Mali | NaN |
| 1951 | 3/22/2014 | 0 | Deaths_Mali | NaN |

[1952 行 x 4 列]

```python
# 获取 variable 列
# 访问字符串方法
# 并根据分隔符拆分列
variable_split = ebola_long.variable.str.split('_')
```

```python
print(variable_split[:5])
```

```
0    [Cases, Guinea]
1    [Cases, Guinea]
2    [Cases, Guinea]
3    [Cases, Guinea]
4    [Cases, Guinea]
Name: variable, dtype: object
```

```python
# 整个容器
print(type(variable_split))
```

```
<class 'pandas.core.series.Series'>
```

```python
# 容器中的第一个元素
print(type(variable_split[0]))
```

```
<class 'list'>
```

```python
status_values = variable_split.str.get(0)
country_values = variable_split.str.get(1)
```

```python
print(status_values)
```

```
0         Cases
1         Cases
2         Cases
3         Cases
4         Cases
          ...
1947    Deaths
1948    Deaths
1949    Deaths
1950    Deaths
1951    Deaths
Name: variable, Length: 1952, dtype: object
```

```python
ebola_long['status'] = status_values
ebola_long['country'] = country_values
```

```python
print(ebola_long)
```

| | Date | Day | variable | value | status | country |
|---|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | Cases_Guinea | 2776.0 | Cases | Guinea |
| 1 | 1/4/2015 | 288 | Cases_Guinea | 2775.0 | Cases | Guinea |
| 2 | 1/3/2015 | 287 | Cases_Guinea | 2769.0 | Cases | Guinea |
| 3 | 1/2/2015 | 286 | Cases_Guinea | NaN | Cases | Guinea |
| 4 | 12/31/2014 | 284 | Cases_Guinea | 2730.0 | Cases | Guinea |
| ... | ... | ... | ... | ... | ... | ... |
| 1947 | 3/27/2014 | 5 | Deaths_Mali | NaN | Deaths | Mali |
| 1948 | 3/26/2014 | 4 | Deaths_Mali | NaN | Deaths | Mali |
| 1949 | 3/25/2014 | 3 | Deaths_Mali | NaN | Deaths | Mali |
| 1950 | 3/24/2014 | 2 | Deaths_Mali | NaN | Deaths | Mali |
| 1951 | 3/22/2014 | 0 | Deaths_Mali | NaN | Deaths | Mali |

[1952 行 x 6 列]

```python
# 重置我们的 ebola_long 数据
ebola_long = ebola.melt(id_vars=['Date', 'Day'])

# 使用 expand 将列按 _ 拆分为数据框
variable_split = ebola_long.variable.str.split('_', expand=True)

print(variable_split)
```

| | 0 | 1 |
|---|---|---|
| 0 | Cases | Guinea |
| 1 | Cases | Guinea |
| 2 | Cases | Guinea |
| 3 | Cases | Guinea |
| 4 | Cases | Guinea |
| ... | ... | ... |
| 1947 | Deaths | Mali |
| 1948 | Deaths | Mali |
| 1949 | Deaths | Mali |
| 1950 | Deaths | Mali |
| 1951 | Deaths | Mali |

[1952 行 x 2 列]

```
ebola_long[['status', 'country']] = variable_split
```

```
print(ebola_long)
```

| | Date | Day | variable | value | status | country |
|---|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | Cases_Guinea | 2776.0 | Cases | Guinea |
| 1 | 1/4/2015 | 288 | Cases_Guinea | 2775.0 | Cases | Guinea |
| 2 | 1/3/2015 | 287 | Cases_Guinea | 2769.0 | Cases | Guinea |
| 3 | 1/2/2015 | 286 | Cases_Guinea | NaN | Cases | Guinea |
| 4 | 12/31/2014 | 284 | Cases_Guinea | 2730.0 | Cases | Guinea |
| ... | ... | ... | ... | ... | ... | ... |
| 1947 | 3/27/2014 | 5 | Deaths_Mali | NaN | Deaths | Mali |
| 1948 | 3/26/2014 | 4 | Deaths_Mali | NaN | Deaths | Mali |
| 1949 | 3/25/2014 | 3 | Deaths_Mali | NaN | Deaths | Mali |
| 1950 | 3/24/2014 | 2 | Deaths_Mali | NaN | Deaths | Mali |
| 1951 | 3/22/2014 | 0 | Deaths_Mali | NaN | Deaths | Mali |

[1952 行 x 6 列]

```
weather = pd.read_csv('data/weather.csv')
print(weather.iloc[:5, :11])
```

| | id | year | month | element | d1 | d2 | d3 | d4 | d5 | d6 | d7 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | MX17004 | 2010 | 1 | tmax | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 1 | MX17004 | 2010 | 1 | tmin | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | MX17004 | 2010 | 2 | tmax | NaN | 27.3 | 24.1 | NaN | NaN | NaN | NaN |
| 3 | MX17004 | 2010 | 2 | tmin | NaN | 14.4 | 14.4 | NaN | NaN | NaN | NaN |
| 4 | MX17004 | 2010 | 3 | tmax | NaN | NaN | NaN | NaN | 32.1 | NaN | NaN |

```
weather_melt = weather.melt(
    id_vars=["id", "year", "month", "element"],
    var_name="day",
    value_name="temp",
)
```

```
print(weather_melt)
```

| | id | year | month | element | day | temp |
|---|---|---|---|---|---|---|
| 0 | MX17004 | 2010 | 1 | tmax | d1 | NaN |
| 1 | MX17004 | 2010 | 1 | tmin | d1 | NaN |
| 2 | MX17004 | 2010 | 2 | tmax | d1 | NaN |
| 3 | MX17004 | 2010 | 2 | tmin | d1 | NaN |
| 4 | MX17004 | 2010 | 3 | tmax | d1 | NaN |
| ... | ... | ... | ... | ... | ... | ... |
| 677 | MX17004 | 2010 | 10 | tmin | d31 | NaN |
| 678 | MX17004 | 2010 | 11 | tmax | d31 | NaN |
| 679 | MX17004 | 2010 | 11 | tmin | d31 | NaN |
| 680 | MX17004 | 2010 | 12 | tmax | d31 | NaN |
| 681 | MX17004 | 2010 | 12 | tmin | d31 | NaN |

[682 行 x 6 列]

```
weather_tidy = weather_melt.pivot_table(
    index=['id', 'year', 'month', 'day'],
    columns='element',
    values='temp'
)
```

```
print(weather_tidy)
```

```
element              tmax  tmin
id       year month day
MX17004 2010 1     d30  27.8  14.5
              2     d11  29.7  13.4
                    d2   27.3  14.4
                    d23  29.9  10.7
                    d3   24.1  14.4
...
              11    d27  27.7  14.2
                    d26  28.1  12.1
                    d4   27.2  12.0
              12    d1   29.9  13.8
                    d6   27.8  10.5

[33 行 x 2 列]
```

```
weather_tidy_flat = weather_tidy.reset_index()
print(weather_tidy_flat)
```

| | element | id | year | month | day | tmax | tmin |
|---|---|---|---|---|---|---|---|
| 0 | MX17004 | 2010 | 1 | d30 | 27.8 | 14.5 | |
| 1 | MX17004 | 2010 | 2 | d11 | 29.7 | 13.4 | |
| 2 | MX17004 | 2010 | 2 | d2 | 27.3 | 14.4 | |
| 3 | MX17004 | 2010 | 2 | d23 | 29.9 | 10.7 | |
| 4 | MX17004 | 2010 | 2 | d3 | 24.1 | 14.4 | |
| .. | ... | ... | ... | ... | ... | ... | ... |
| 28 | MX17004 | 2010 | 11 | d27 | 27.7 | 14.2 | |
| 29 | MX17004 | 2010 | 11 | d26 | 28.1 | 12.1 | |
| 30 | MX17004 | 2010 | 11 | d4 | 27.2 | 12.0 | |
| 31 | MX17004 | 2010 | 12 | d1 | 29.9 | 13.8 | |
| 32 | MX17004 | 2010 | 12 | d6 | 27.8 | 10.5 | |

[33 行 x 6 列]

```
weather_tidy = (
    weather_melt
    .pivot_table(
        index=['id', 'year', 'month', 'day'],
        columns='element',
        values='temp')
    .reset_index()
)

print(weather_tidy)
```

| | id | year | month | day | tmax | tmin |
|---|---|---|---|---|---|---|
| 0 | MX17004 | 2010 | 1 | d30 | 27.8 | 14.5 |
| 1 | MX17004 | 2010 | 2 | d11 | 29.7 | 13.4 |
| 2 | MX17004 | 2010 | 2 | d2 | 27.3 | 14.4 |
| 3 | MX17004 | 2010 | 2 | d23 | 29.9 | 10.7 |
| 4 | MX17004 | 2010 | 2 | d3 | 24.1 | 14.4 |
| .. | ... | ... | ... | ... | ... | ... |
| 28 | MX17004 | 2010 | 11 | d27 | 27.7 | 14.2 |
| 29 | MX17004 | 2010 | 11 | d26 | 28.1 | 12.1 |
| 30 | MX17004 | 2010 | 11 | d4 | 27.2 | 12.0 |
| 31 | MX17004 | 2010 | 12 | d1 | 29.9 | 13.8 |
| 32 | MX17004 | 2010 | 12 | d6 | 27.8 | 10.5 |

[33 行 x 6 列]

```
def my_function(): # 定义一个名为 my_function 的新函数
    # 函数代码的缩进
    pass # 此语句用于创建一个有效的空函数
```

```
def my_sq(x):
    """计算给定值的平方
    """
    return x ** 2
```

```
def avg_2(x, y):
    """计算两个数字的平均值
    """
    return (x + y) / 2
```

```
import pandas as pd
```

```
df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

```
# 获取第一列
print(type(df['a']))
```

```
<class 'pandas.core.series.Series'>
```

```
# 获取第一行
print(type(df.iloc[0]))
```

```
<class 'pandas.core.series.Series'>
```

```
# 对 'a' 列应用我们的平方函数
sq = df['a'].apply(my_sq)
print(sq)
```

```
0    100
1    400
2    900
Name: a, dtype: int64
```

```
# 传入指数，3
cubed = my_exp(2, 3)
print(cubed)
```

```
8
```

```
# 如果我们没有传入所有参数
my_exp(2)
```

```
TypeError: my_exp() missing 1 required positional argument: 'e'
```

```
# 指数 e 设为 2
ex = df['a'].apply(my_exp, e=2)
print(ex)
```

```
0    100
1    400
2    900
Name: a, dtype: int64
```

```
# 指数 e 设为 3
ex = df['a'].apply(my_exp, e=3)
print(ex)
```

```
0    1000
1    8000
2    27000
Name: a, dtype: int64
```

```
df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

```
# 将导致错误
print(df.apply(avg_3))
```

```
TypeError: avg_3() missing 2 required positional arguments: 'y' and 'z'
```

```
def avg_3_apply(col):
    """avg_3 函数，但兼容 apply
    通过将所有值作为第一个参数传入，并在函数内部解析这些值
    """
    x = col[0]
    y = col[1]
    z = col[2]
    return (x + y + z) / 3
```

```
print(df.apply(avg_3_apply))
```

```
a    20.0
b    30.0
dtype: float64
```

```
# 将导致错误
print(df.apply(avg_3_apply, axis=1))
```

```
IndexError: index 2 is out of bounds for axis 0 with size 2
```

```
def avg_2_apply(row):
    """计算行值的平均值。
    假设一行中只有 2 个值。
    """
    x = row[0]
    y = row[1]
    return (x + y) / 2
```

```
print(df.apply(avg_2_apply, axis=0))
```

```
a    15.0
b    25.0
dtype: float64
```

```
df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

```
print(avg_2(df['a'], df['b']))
```

```
0    15.0
1    25.0
2    35.0
dtype: float64
```

```
import numpy as np

def avg_2_mod(x, y):
    """计算平均值，除非 x 是 20
    如果值是 20，则返回缺失值
    """
    if (x == 20):
        return(np.NaN)
    else:
        return (x + y) / 2
```

```
# 将导致错误
print(avg_2_mod(df['a'], df['b']))
```

```
ValueError: The truth value of a Series is ambiguous. Use a.empty, a.bool(), a.item(), a.any() or a.all().
```

```
import numpy as np

# np.vectorize 实际上创建了一个新函数
avg_2_mod_vec = np.vectorize(avg_2_mod)

# 使用新创建的向量化函数
print(avg_2_mod_vec(df['a'], df['b']))
```

```
[15. nan 35.]
```

```
# 要使用向量化装饰器
# 我们在函数定义前使用 @ 符号
@np.vectorize
def v_avg_2_mod(x, y):
    """计算平均值，除非 x 是 20
    与之前相同，但我们使用向量化装饰器
    """
    if (x == 20):
        return(np.NaN)
    else:
        return (x + y) / 2

# 然后我们可以直接使用向量化函数
# 而无需创建新函数
print(v_avg_2_mod(df['a'], df['b']))
```

```
[15. nan 35.]
```

```
import numba

@numba.vectorize
def v_avg_2_numba(x, y):
    """计算平均值，除非 x 是 20
    使用 numba 装饰器。
    """
    # 我们现在必须为函数添加类型信息
    if (int(x) == 20):
        return(np.NaN)
    else:
        return (x + y) / 2
```

```
print(v_avg_2_numba(df['a'], df['b']))
```

```
ValueError: Cannot determine Numba type of <class 'pandas.core.series.Series'>
```

```
# 传入 numpy 数组
print(v_avg_2_numba(df['a'].values, df['b'].values))
```

```
[15. nan 35.]
```

```python
df = pd.DataFrame({'a': [10, 20, 30],
                   'b': [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

```python
def my_sq(x):
    return x ** 2
```

```python
df['a_sq'] = df['a'].apply(my_sq)
print(df)
```

```
   a   b  a_sq
0  10  20  100
1  20  30  400
2  30  40  900
```

```python
df['a_sq_lamb'] = df['a'].apply(lambda x: x ** 2)
print(df)
```

```
   a   b  a_sq  a_sq_lamb
0  10  20  100       100
1  20  30  400       400
2  30  40  900       900
```

```python
import pandas as pd

df1 = pd.read_csv('data/concat_1.csv')
df2 = pd.read_csv('data/concat_2.csv')
df3 = pd.read_csv('data/concat_3.csv')
```

```python
print(df1)
```

```
      A    B    C    D
0    a0   b0   c0   d0
1    a1   b1   c1   d1
2    a2   b2   c2   d2
3    a3   b3   c3   d3
```

```python
print(df2)
```

```
      A    B    C    D
0    a4   b4   c4   d4
1    a5   b5   c5   d5
2    a6   b6   c6   d6
3    a7   b7   c7   d7
```

```python
print(df3)
```

```
       A    B    C    D
0     a8   b8   c8   d8
1     a9   b9   c9   d9
2   a10  b10  c10  d10
3   a11  b11  c11  d11
```

```python
print(df1.index)
```

RangeIndex(start=0, stop=4, step=1)

```python
print(df1.columns)
```

Index(['A', 'B', 'C', 'D'], dtype='object')

```python
row_concat = pd.concat([df1, df2, df3])
print(row_concat)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | c2 | d2 |
| 3 | a3 | b3 | c3 | d3 |
| 0 | a4 | b4 | c4 | d4 |
| ... | ... | ... | ... | ... |
| 3 | a7 | b7 | c7 | d7 |
| 0 | a8 | b8 | c8 | d8 |
| 1 | a9 | b9 | c9 | d9 |
| 2 | a10 | b10 | c10 | d10 |
| 3 | a11 | b11 | c11 | d11 |

[12 rows x 4 columns]

```python
# subset the fourth row of the concatenated dataframe
print(row_concat.iloc[3, :])
```

A    a3
B    b3
C    c3
D    d3
Name: 3, dtype: object

```python
# create a new row of data
new_row_series = pd.Series(['n1', 'n2', 'n3', 'n4'])
print(new_row_series)
```

0    n1
1    n2
2    n3
3    n4
dtype: object

```python
# attempt to add the new row to a dataframe
print(pd.concat([df1, new_row_series]))
```

```
     A    B    C    D    0
0   a0   b0   c0   d0  NaN
1   a1   b1   c1   d1  NaN
2   a2   b2   c2   d2  NaN
3   a3   b3   c3   d3  NaN
0  NaN  NaN  NaN  NaN   n1
1  NaN  NaN  NaN  NaN   n2
2  NaN  NaN  NaN  NaN   n3
3  NaN  NaN  NaN  NaN   n4
```

```python
new_row_df = pd.DataFrame(
    # note the double brackets to create a "row" of data
    data=[["n1", "n2", "n3", "n4"]],
    columns=["A", "B", "C", "D"],
)

print(new_row_df)
```

```
      A    B    C    D
0    n1   n2   n3   n4
```

```python
# concatenate the row of data
print(pd.concat([df1, new_row_df]))
```

```
      A    B    C    D
0    a0   b0   c0   d0
1    a1   b1   c1   d1
2    a2   b2   c2   d2
3    a3   b3   c3   d3
0    n1   n2   n3   n4
```

```python
row_concat_i = pd.concat([df1, df2, df3], ignore_index=True)
print(row_concat_i)
```

```
      A    B    C    D
0    a0   b0   c0   d0
1    a1   b1   c1   d1
2    a2   b2   c2   d2
3    a3   b3   c3   d3
4    a4   b4   c4   d4
..   ...  ...  ...  ...
7    a7   b7   c7   d7
8    a8   b8   c8   d8
9    a9   b9   c9   d9
10   a10  b10  c10  d10
11   a11  b11  c11  d11
```

[12 rows x 4 columns]

```python
col_concat = pd.concat([df1, df2, df3], axis="columns")
print(col_concat)
```

```
    A   B   C   D   A   B   C   D   A   B   C   D
0   a0  b0  c0  d0  a4  b4  c4  d4  a8  b8  c8  d8
1   a1  b1  c1  d1  a5  b5  c5  d5  a9  b9  c9  d9
2   a2  b2  c2  d2  a6  b6  c6  d6  a10 b10 c10 d10
3   a3  b3  c3  d3  a7  b7  c7  d7  a11 b11 c11 d11
```

```python
col_concat['new_col_list'] = ['n1', 'n2', 'n3', 'n4']
print(col_concat)
```

```
    A   B   C   D   A   B   C   D   A   B   C   D new_col_list
0   a0  b0  c0  d0  a4  b4  c4  d4  a8  b8  c8  d8           n1
1   a1  b1  c1  d1  a5  b5  c5  d5  a9  b9  c9  d9           n2
2   a2  b2  c2  d2  a6  b6  c6  d6  a10 b10 c10 d10          n3
3   a3  b3  c3  d3  a7  b7  c7  d7  a11 b11 c11 d11          n4
```

```python
col_concat['new_col_series'] = pd.Series(['n1', 'n2', 'n3', 'n4'])
print(col_concat)
```

| | A | B | C | D | A | B | C | D | A | B | C | D | new_col_list | new_col_series |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 | a4 | b4 | c4 | d4 | a8 | b8 | c8 | d8 | n1 | n1 |
| 1 | a1 | b1 | c1 | d1 | a5 | b5 | c5 | d5 | a9 | b9 | c9 | d9 | n2 | n2 |
| 2 | a2 | b2 | c2 | d2 | a6 | b6 | c6 | d6 | a10 | b10 | c10 | d10 | n3 | n3 |
| 3 | a3 | b3 | c3 | d3 | a7 | b7 | c7 | d7 | a11 | b11 | c11 | d11 | n4 | n4 |

```python
print(pd.concat([df1, df2, df3], axis="columns", ignore_index=True))
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 | a4 | b4 | c4 | d4 | a8 | b8 | c8 | d8 |
| 1 | a1 | b1 | c1 | d1 | a5 | b5 | c5 | d5 | a9 | b9 | c9 | d9 |
| 2 | a2 | b2 | c2 | d2 | a6 | b6 | c6 | d6 | a10 | b10 | c10 | d10 |
| 3 | a3 | b3 | c3 | d3 | a7 | b7 | c7 | d7 | a11 | b11 | c11 | d11 |

```python
# rename the columns of our dataframes
df1.columns = ['A', 'B', 'C', 'D']
df2.columns = ['E', 'F', 'G', 'H']
df3.columns = ['A', 'C', 'F', 'H']
```

```python
print(df1)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | c2 | d2 |
| 3 | a3 | b3 | c3 | d3 |

```python
print(df2)
```

| | E | F | G | H |
|---|---|---|---|---|
| 0 | a4 | b4 | c4 | d4 |
| 1 | a5 | b5 | c5 | d5 |
| 2 | a6 | b6 | c6 | d6 |
| 3 | a7 | b7 | c7 | d7 |

```python
print(df3)
```

| | A | C | F | H |
|---|---|---|---|---|
| 0 | a8 | b8 | c8 | d8 |
| 1 | a9 | b9 | c9 | d9 |
| 2 | a10 | b10 | c10 | d10 |
| 3 | a11 | b11 | c11 | d11 |

```python
row_concat = pd.concat([df1, df2, df3])
print(row_concat)
```

```
A  B  C  D  E  F  G  H
0  a0  b0  c0  d0  NaN  NaN  NaN  NaN
1  a1  b1  c1  d1  NaN  NaN  NaN  NaN
2  a2  b2  c2  d2  NaN  NaN  NaN  NaN
3  a3  b3  c3  d3  NaN  NaN  NaN  NaN
0  NaN  NaN  NaN  NaN  a4  b4  c4  d4
..  ...  ...  ...  ...  ...  ...  ...
3  NaN  NaN  NaN  NaN  a7  b7  c7  d7
0  a8  NaN  b8  NaN  NaN  c8  NaN  d8
1  a9  NaN  b9  NaN  NaN  c9  NaN  d9
2  a10  NaN  b10  NaN  NaN  c10  NaN  d10
3  a11  NaN  b11  NaN  NaN  c11  NaN  d11
```

[12 rows x 8 columns]

```python
print(pd.concat([df1, df2, df3], join='inner'))
```

```
Empty DataFrame
Columns: []
Index: [0, 1, 2, 3, 0, 1, 2, 3, 0, 1, 2, 3]
```

[12 rows x 0 columns]

```python
print(pd.concat([df1,df3], ignore_index=False, join='inner'))
```

|    | A    | C    |
|----|------|------|
| 0  | a0   | c0   |
| 1  | a1   | c1   |
| 2  | a2   | c2   |
| 3  | a3   | c3   |
| 0  | a8   | b8   |
| 1  | a9   | b9   |
| 2  | a10  | b10  |
| 3  | a11  | b11  |

```python
col_concat = pd.concat([df1, df2, df3], axis="columns")
print(col_concat)
```

|    | A    | B    | C    | D    | E    | F    | G    | H    | A    | C    | F    | H    |
|----|------|------|------|------|------|------|------|------|------|------|------|------|
| 0  | a0   | b0   | c0   | d0   | NaN  | NaN  | NaN  | NaN  | a8   | b8   | c8   | d8   |
| 1  | a1   | b1   | c1   | d1   | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  |
| 2  | a2   | b2   | c2   | d2   | NaN  | NaN  | NaN  | NaN  | a9   | b9   | c9   | d9   |
| 3  | a3   | b3   | c3   | d3   | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  |
| 4  | NaN  | NaN  | NaN  | NaN  | a4   | b4   | c4   | d4   | NaN  | NaN  | NaN  | NaN  |
| 5  | NaN  | NaN  | NaN  | NaN  | a5   | b5   | c5   | d5   | a10  | b10  | c10  | d10  |
| 6  | NaN  | NaN  | NaN  | NaN  | a6   | b6   | c6   | d6   | NaN  | NaN  | NaN  | NaN  |
| 7  | NaN  | NaN  | NaN  | NaN  | a7   | b7   | c7   | d7   | a11  | b11  | c11  | d11  |

```python
print(pd.concat([df1, df3], axis="columns", join='inner'))
```

|    | A    | B    | C    | D    | A    | C    | F    | H    |
|----|------|------|------|------|------|------|------|------|
| 0  | a0   | b0   | c0   | d0   | a8   | b8   | c8   | d8   |
| 2  | a2   | b2   | c2   | d2   | a9   | b9   | c9   | d9   |

data/billboard-by_week/billboard-XX.csv

```python
from pathlib import Path

# from my current directory fine (glob) the this pattern

billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)

# this line is optional if you want to see the full list of files
billboard_data_files = sorted(list(billboard_data_files))

print(billboard_data_files)
```

```
[PosixPath('data/billboard-by_week/billboard-01.csv'),
PosixPath('data/billboard-by_week/billboard-02.csv'),
PosixPath('data/billboard-by_week/billboard-03.csv'),
PosixPath('data/billboard-by_week/billboard-04.csv'),
PosixPath('data/billboard-by_week/billboard-05.csv'),
...
PosixPath('data/billboard-by_week/billboard-72.csv'),
PosixPath('data/billboard-by_week/billboard-73.csv'),
PosixPath('data/billboard-by_week/billboard-74.csv'),
PosixPath('data/billboard-by_week/billboard-75.csv'),
PosixPath('data/billboard-by_week/billboard-76.csv')]
```

```python
billboard_data_files = list(billboard_data_files)
```

billboard01 = pd.read_csv(billboard_data_files[0])
billboard02 = pd.read_csv(billboard_data_files[1])
billboard03 = pd.read_csv(billboard_data_files[2])

# 只查看我们加载的数据集之一
print(billboard01)

| | year | artist | track | time |
|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 |
| ... | ... | ... | ... | ... |
| 312 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 |
| 313 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 |
| 314 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 |
| 315 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 |
| 316 | 2000 | matchbox twenty | Bent | 4:12 |

| | date.entered | week | rating |
|---|---|---|---|
| 0 | 2000-02-26 | wk1 | 87.0 |
| 1 | 2000-09-02 | wk1 | 91.0 |
| 2 | 2000-04-08 | wk1 | 81.0 |
| 3 | 2000-10-21 | wk1 | 76.0 |
| 4 | 2000-04-15 | wk1 | 57.0 |
| ... | ... | ... | ... |
| 312 | 2000-04-29 | wk1 | 86.0 |
| 313 | 2000-04-01 | wk1 | 85.0 |
| 314 | 2000-03-18 | wk1 | 95.0 |
| 315 | 2000-09-02 | wk1 | 99.0 |
| 316 | 2000-04-29 | wk1 | 60.0 |

[317 行 x 7 列]

# 每个数据框的形状
print(billboard01.shape)
print(billboard02.shape)
print(billboard03.shape)

(317, 7)
(317, 7)
(317, 7)

# 将数据框连接在一起
billboard = pd.concat([billboard01, billboard02, billboard03])

# 最终连接后的出租车数据形状
print(billboard.shape)

(951, 7)

# 这部分与之前相同
from pathlib import Path
billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)

# 创建一个空列表用于追加
list_billboard_df = []

# 循环遍历每个CSV文件名
for csv_filename in billboard_data_files:
    # 你可以选择打印文件名以进行调试
    # print(csv_filename)

    # 将CSV文件加载到数据框中
    df = pd.read_csv(csv_filename)

    # 将数据框追加到将保存数据框的列表中
    list_billboard_df.append(df)

# 打印数据框的长度
print(len(list_billboard_df))

# 第一个元素的类型
print(type(list_billboard_df[0]))

<class 'pandas.core.frame.DataFrame'>

# 查看第一个数据框
print(list_billboard_df[0])

| | year | artist | track | time |
|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 |
| ... | ... | ... | ... | ... |
| 312 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 |
| 313 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 |
| 314 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 |
| 315 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 |
| 316 | 2000 | matchbox twenty | Bent | 4:12 |

| | date.entered | week | rating |
|---|---|---|---|
| 0 | 2000-02-26 | wk15 | NaN |
| 1 | 2000-09-02 | wk15 | NaN |
| 2 | 2000-04-08 | wk15 | 38.0 |
| 3 | 2000-10-21 | wk15 | 72.0 |
| 4 | 2000-04-15 | wk15 | 78.0 |
| ... | ... | ... | ... |
| 312 | 2000-04-29 | wk15 | NaN |
| 313 | 2000-04-01 | wk15 | NaN |
| 314 | 2000-03-18 | wk15 | NaN |
| 315 | 2000-09-02 | wk15 | NaN |
| 316 | 2000-04-29 | wk15 | 3.0 |

[317 行 x 7 列]

billboard_loop_concat = pd.concat(list_billboard_df)
print(billboard_loop_concat.shape)

(24092, 7)

# 我们必须重新创建生成器，因为
# 我们在前面的示例中“用完了它”
billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)
# 没有注释的循环代码
list_billboard_df = []
for csv_filename in billboard_data_files:
    df = pd.read_csv(csv_filename)
    list_billboard_df.append(df)

billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)

# 使用列表推导式的相同代码
billboard_dfs = [pd.read_csv(data) for data in billboard_data_files]

billboard_concat_comp = pd.concat(billboard_dfs)

print(billboard_concat_comp)

| | year | artist | track | time |
|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 |
| ... | ... | ... | ... | ... |
| 312 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 |
| 313 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 |
| 314 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 |
| 315 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 |
| 316 | 2000 | matchbox twenty | Bent | 4:12 |

| | date.entered | week | rating |
|---|---|---|---|
| 0 | 2000-02-26 | wk15 | NaN |
| 1 | 2000-09-02 | wk15 | NaN |
| 2 | 2000-04-08 | wk15 | 38.0 |
| 3 | 2000-10-21 | wk15 | 72.0 |
| 4 | 2000-04-15 | wk15 | 78.0 |
| ... | ... | ... | ... |
| 312 | 2000-04-29 | wk18 | NaN |
| 313 | 2000-04-01 | wk18 | NaN |
| 314 | 2000-03-18 | wk18 | NaN |
| 315 | 2000-09-02 | wk18 | NaN |
| 316 | 2000-04-29 | wk18 | 3.0 |

[24092 行 x 7 列]

person = pd.read_csv('data/survey_person.csv')
site = pd.read_csv('data/survey_site.csv')
survey = pd.read_csv('data/survey_survey.csv')
visited = pd.read_csv('data/survey_visited.csv')

print(person)

| | ident | personal | family |
|---|---|---|---|
| 0 | dyer | William | Dyer |
| 1 | pb | Frank | Pabodie |
| 2 | lake | Anderson | Lake |
| 3 | roe | Valentina | Roerich |
| 4 | danforth | Frank | Danforth |

print(site)

| | name | lat | long |
|---|---|---|---|
| 0 | DR-1 | -49.85 | -128.57 |
| 1 | DR-3 | -47.15 | -126.72 |
| 2 | MSK-4 | -48.87 | -123.40 |

print(visited)

| | ident | site | dated |
|---|---|---|---|
| 0 | 619 | DR-1 | 1927-02-08 |
| 1 | 622 | DR-1 | 1927-02-10 |
| 2 | 734 | DR-3 | 1939-01-07 |
| 3 | 735 | DR-3 | 1930-01-12 |
| 4 | 751 | DR-3 | 1930-02-26 |
| 5 | 752 | DR-3 | NaN |
| 6 | 837 | MSK-4 | 1932-01-14 |
| 7 | 844 | DR-1 | 1932-03-22 |

print(survey)

| | taken | person | quant | reading |
|---|---|---|---|---|
| 0 | 619 | dyer | rad | 9.82 |
| 1 | 619 | dyer | sal | 0.13 |
| 2 | 622 | dyer | rad | 7.80 |
| 3 | 622 | dyer | sal | 0.09 |
| 4 | 734 | pb | rad | 8.41 |
| ... | ... | ... | ... | ... |
| 16 | 752 | roe | sal | 41.60 |
| 17 | 837 | lake | rad | 1.46 |
| 18 | 837 | lake | sal | 0.21 |
| 19 | 837 | roe | sal | 22.50 |
| 20 | 844 | roe | rad | 11.25 |

[21 行 x 4 列]

visited_subset = visited.loc[[0, 2, 6], :]
print(visited_subset)

| | ident | site | dated |
|---|---|---|---|
| 0 | 619 | DR-1 | 1927-02-08 |
| 2 | 734 | DR-3 | 1939-01-07 |
| 6 | 837 | MSK-4 | 1932-01-14 |

# 获取site列中值的计数
print(
    visited_subset["site"].value_counts()
)

DR-1     1
DR-3     1
MSK-4    1
Name: site, dtype: int64

# 'how'的默认值是'inner'
# 所以不需要指定
o2o_merge = site.merge(
    visited_subset, left_on="name", right_on="site"
)
print(o2o_merge)

| | name | lat | long | ident | site | dated |
|---|---|---|---|---|---|---|
| 0 | DR-1 | -49.85 | -128.57 | 619 | DR-1 | 1927-02-08 |
| 1 | DR-3 | -47.15 | -126.72 | 734 | DR-3 | 1939-01-07 |
| 2 | MSK-4 | -48.87 | -123.40 | 837 | MSK-4 | 1932-01-14 |

# 获取site列中值的计数
print(
    visited["site"].value_counts()
)

DR-3    4
DR-1    3
MSK-4    1
Name: site, dtype: int64

m2o_merge = site.merge(visited, left_on='name', right_on='site')
print(m2o_merge)

| | name | lat | long | ident | site | dated |
|---|---|---|---|---|---|---|
| 0 | DR-1 | -49.85 | -128.57 | 619 | DR-1 | 1927-02-08 |
| 1 | DR-1 | -49.85 | -128.57 | 622 | DR-1 | 1927-02-10 |
| 2 | DR-1 | -49.85 | -128.57 | 844 | DR-1 | 1932-03-22 |
| 3 | DR-3 | -47.15 | -126.72 | 734 | DR-3 | 1939-01-07 |
| 4 | DR-3 | -47.15 | -126.72 | 735 | DR-3 | 1930-01-12 |
| 5 | DR-3 | -47.15 | -126.72 | 751 | DR-3 | 1930-02-26 |
| 6 | DR-3 | -47.15 | -126.72 | 752 | DR-3 | NaN |
| 7 | MSK-4 | -48.87 | -123.40 | 837 | MSK-4 | 1932-01-14 |

ps = person.merge(survey, left_on='ident', right_on='person')
vs = visited.merge(survey, left_on='ident', right_on='taken')

print(ps)

| ident | personal | family | taken | person | quant | reading |
|---|---|---|---|---|---|---|
| dyer | William | Dyer | 619 | dyer | rad | 9.82 |
| dyer | William | Dyer | 619 | dyer | sal | 0.13 |
| dyer | William | Dyer | 622 | dyer | rad | 7.80 |
| dyer | William | Dyer | 622 | dyer | sal | 0.09 |
| pb | Frank | Pabodie | 734 | pb | rad | 8.41 |
| ... | ... | ... | ... | ... | ... | ... |
| lake | Anderson | Lake | 837 | lake | rad | 1.46 |
| lake | Anderson | Lake | 837 | lake | sal | 0.21 |
| roe | Valentina | Roerich | 752 | roe | sal | 41.60 |
| roe | Valentina | Roerich | 837 | roe | sal | 22.50 |
| roe | Valentina | Roerich | 844 | roe | rad | 11.25 |

[19 行 x 7 列]

print(vs)

| ident | site | dated | taken | person | quant | reading |
|---|---|---|---|---|---|---|
| 619 | DR-1 | 1927-02-08 | 619 | dyer | rad | 9.82 |
| 619 | DR-1 | 1927-02-08 | 619 | dyer | sal | 0.13 |
| 622 | DR-1 | 1927-02-10 | 622 | dyer | rad | 7.80 |
| 622 | DR-1 | 1927-02-10 | 622 | dyer | sal | 0.09 |
| 734 | DR-3 | 1939-01-07 | 734 | pb | rad | 8.41 |
| ... | ... | ... | ... | ... | ... | ... |
| 752 | DR-3 | NaN | 752 | roe | sal | 41.60 |
| 837 | MSK-4 | 1932-01-14 | 837 | lake | rad | 1.46 |
| 837 | MSK-4 | 1932-01-14 | 837 | lake | sal | 0.21 |
| 837 | MSK-4 | 1932-01-14 | 837 | roe | sal | 22.50 |
| 844 | DR-1 | 1932-03-22 | 844 | roe | rad | 11.25 |

[21 行 x 7 列]

print(
    ps["quant"].value_counts()
)

rad     8
sal     8
temp    3
Name: quant, dtype: int64

print(
    vs["quant"].value_counts()
)

sal     9
rad     8
temp    4
Name: quant, dtype: int64

print(ps_vs.loc[0, :])

ident_x           dyer
personal      William
family           Dyer
taken_x           619
person_x         dyer
...
site             DR-1
dated      1927-02-08
taken_y           619
person_y         dyer
reading_y        9.82
Name: 0, Length: 13, dtype: object

print(ps.shape) # 左侧数据框

(19, 7)

print(vs.shape) # 右侧数据框

(21, 7)

print(ps_vs.shape) # 合并后

(148, 13)

assert ps_vs.shape[0] <= vs.shape[0]

import pandas as pd

billboard = pd.read_csv('data/billboard.csv')

billboard_long = billboard.melt(
    id_vars=["year", "artist", "track", "time", "date.entered"],
    var_name="week",
    value_name="rating",
)

print(billboard_long)

| | year | artist | track | time | date.entered | week | rating |
|---|---|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk1 | 87.0 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2000-09-02 | wk1 | 91.0 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 2000-04-08 | wk1 | 81.0 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk1 | 76.0 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 2000-04-15 | wk1 | 57.0 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 24087 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 | 2000-04-29 | wk76 | NaN |
| 24088 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 | 2000-04-01 | wk76 | NaN |
| 24089 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 | 2000-03-18 | wk76 | NaN |
| 24090 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 | 2000-09-02 | wk76 | NaN |
| 24091 | 2000 | matchbox twenty | Bent | 4:12 | 2000-04-29 | wk76 | NaN |

[24092 行 x 7 列]

print(billboard_long.loc[billboard_long.track == 'Loser'])

| | year | artist | track | time | date.entered | week | rating |
|---|---|---|---|---|---|---|---|
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk1 | 76.0 |
| 320 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk2 | 76.0 |
| 637 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk3 | 72.0 |
| 954 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk4 | 69.0 |
| 1271 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk5 | 67.0 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 22510 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk72 | NaN |
| 22827 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk73 | NaN |
| 23144 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk74 | NaN |
| 23461 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk75 | NaN |
| 23778 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk76 | NaN |

[76 行 x 7 列]

billboard_songs = billboard_long[
    ["year", "artist", "track", "time"]
]
print(billboard_songs.shape)

(24092, 4)

billboard_songs = billboard_songs.drop_duplicates()
print(billboard_songs.shape)

(317, 4)

billboard_songs['id'] = billboard_songs.index + 1
print(billboard_songs)

| | year | artist | track | time | id |
|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 1 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 3 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 4 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 5 |
| ... | ... | ... | ... | ... | ... |
| 312 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 | 313 |
| 313 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 | 314 |
| 314 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 | 315 |
| 315 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 | 316 |
| 316 | 2000 | matchbox twenty | Bent | 4:12 | 317 |

[317 行 x 5 列]

# 将歌曲数据框合并到原始数据集
billboard_ratings = billboard_long.merge(
    billboard_songs, on=["year", "artist", "track", "time"]
)
print(billboard_ratings.shape)

(24092, 8)

print(billboard_ratings)

| | year | artist | track | time | date.entered | week | rating | id |
|---|---|---|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk1 | 87.0 | 1 |
| 1 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk2 | 82.0 | 1 |
| 2 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk3 | 72.0 | 1 |
| 3 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk4 | 77.0 | 1 |
| 4 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk5 | 87.0 | 1 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 24087 | 2000 | matchbox twenty | Bent | 4:12 | 2000-04-29 | wk72 | NaN | 317 |
| 24088 | 2000 | matchbox twenty | Bent | 4:12 | 2000-04-29 | wk73 | NaN | 317 |
| 24089 | 2000 | matchbox twenty | Bent | 4:12 | 2000-04-29 | wk74 | NaN | 317 |
| 24090 | 2000 | matchbox twenty | Bent | 4:12 | 2000-04-29 | wk75 | NaN | 317 |
| 24091 | 2000 | matchbox twenty | Bent | 4:12 | 2000-04-29 | wk76 | NaN | 317 |

[24092 行 x 8 列]

billboard_ratings = billboard_ratings[
    ["id", "date.entered", "week", "rating"]
]
print(billboard_ratings)

| | id | date.entered | week | rating |
|---|---|---|---|---|
| 0 | 1 | 2000-02-26 | wk1 | 87.0 |
| 1 | 1 | 2000-02-26 | wk2 | 82.0 |
| 2 | 1 | 2000-02-26 | wk3 | 72.0 |
| 3 | 1 | 2000-02-26 | wk4 | 77.0 |
| 4 | 1 | 2000-02-26 | wk5 | 87.0 |
| ... | ... | ... | ... | ... |
| 24087 | 317 | 2000-04-29 | wk72 | NaN |
| 24088 | 317 | 2000-04-29 | wk73 | NaN |
| 24089 | 317 | 2000-04-29 | wk74 | NaN |
| 24090 | 317 | 2000-04-29 | wk75 | NaN |
| 24091 | 317 | 2000-04-29 | wk76 | NaN |

[24092 行 x 4 列]

import pandas as pd
df = pd.read_csv('data/gapminder.tsv', sep='\t')

# 计算每年的平均预期寿命
avg_life_exp_by_year = df.groupby('year')["lifeExp"].mean()

print(avg_life_exp_by_year)

year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64

# 获取数据中唯一的年份列表
years = df.year.unique()
print(years)

[1952 1957 1962 1967 1972 1977 1982 1987 1992 1997 2002 2007]

# 提取1952年的数据子集
y1952 = df.loc[df.year == 1952, :]
print(y1952)

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 | 8425333 | 779.445314 |
| 12 | Albania | Europe | 1952 | 55.230 | 1282697 | 1601.056136 |
| 24 | Algeria | Africa | 1952 | 43.077 | 9279525 | 2449.008185 |
| 36 | Angola | Africa | 1952 | 30.015 | 4232095 | 3520.610273 |
| 48 | Argentina | Americas | 1952 | 62.485 | 17876956 | 5911.315053 |
| ... | ... | ... | ... | ... | ... | ... |
| 1644 | Vietnam | Asia | 1952 | 40.412 | 26246839 | 605.066492 |
| 1656 | West Bank and Gaza | Asia | 1952 | 43.160 | 1030585 | 1515.592329 |
| 1668 | Yemen, Rep. | Asia | 1952 | 32.548 | 4963829 | 781.717576 |
| 1680 | Zambia | Africa | 1952 | 42.038 | 2672000 | 1147.388831 |
| 1692 | Zimbabwe | Africa | 1952 | 48.451 | 3080907 | 406.884115 |

[142 行 x 6 列]

y1952_mean = y1952["lifeExp"].mean()
print(y1952_mean)

49.057619718309866

# 按大洲分组并描述每个组
continent_describe = df.groupby('continent')["lifeExp"].describe()
print(continent_describe)

| 大洲 | 计数 | 均值 | 标准差 | 最小值 | 25% | 50% |
|---|---|---|---|---|---|---|
| 非洲 | 624.0 | 48.865330 | 9.150210 | 23.599 | 42.37250 | 47.7920 |
| 美洲 | 300.0 | 64.658737 | 9.345088 | 37.579 | 58.41000 | 67.0480 |
| 亚洲 | 396.0 | 60.064903 | 11.864532 | 28.801 | 51.42625 | 61.7915 |
| 欧洲 | 360.0 | 71.903686 | 5.433178 | 43.585 | 69.57000 | 72.2410 |
| 大洋洲 | 24.0 | 74.326208 | 3.795611 | 69.120 | 71.20500 | 73.6650 |

| 大洲 | 75% | 最大值 |
|---|---|---|
| 非洲 | 54.41150 | 76.442 |
| 美洲 | 71.69950 | 80.653 |
| 亚洲 | 69.50525 | 82.603 |
| 欧洲 | 75.45050 | 81.757 |
| 大洋洲 | 77.55250 | 81.235 |

```python
import numpy as np

# 按大洲计算平均预期寿命
# 但使用 np.mean 函数
cont_le_agg = df.groupby('continent')["lifeExp"].agg(np.mean)

print(cont_le_agg)
```

| 大洲 | 预期寿命 |
|---|---|
| 非洲 | 48.865330 |
| 美洲 | 64.658737 |
| 亚洲 | 60.064903 |
| 欧洲 | 71.903686 |
| 大洋洲 | 74.326208 |
| Name: lifeExp, dtype: float64 | |

```python
def my_mean(values):
    """我版本的计算均值方法"""
    # 获取数字总数作为分母
    n = len(values)

    # 从0开始求和
    sum = 0
    for value in values:
        # 将每个值加到累加和中
        sum += value

    # 返回累加和除以数值个数
    return sum / n
```

```python
# 在 agg 中使用我们的自定义函数
agg_my_mean = df.groupby('year')["lifeExp"].agg(my_mean)

print(agg_my_mean)
```

year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676

2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64

```python
def my_mean_diff(values, diff_value):
    """均值与 diff_value 之间的差值
    """
    n = len(values)
    sum = 0
    for value in values:
        sum += value
    mean = sum / n
    return(mean - diff_value)
```

```python
# 计算全球平均预期寿命均值
global_mean = df["lifeExp"].mean()
print(global_mean)
```

59.474439366197174

```python
# 带有多个参数的自定义聚合函数
agg_mean_diff = (
    df
    .groupby("year")
    ["lifeExp"]
    .agg(my_mean_diff, diff_value=global_mean)
)

print(agg_mean_diff)
```

year
1952    -10.416820
1957     -7.967038
1962     -5.865190
1967     -3.796150
1972     -1.827053
          ...
1987      3.738173
1992      4.685899
1997      5.540237
2002      6.220483
2007      7.532983
Name: lifeExp, Length: 12, dtype: float64

```python
# 按大洲计算预期寿命的计数、均值、标准差
gdf = (
    df
    .groupby("year")
    ["lifeExp"]
    .agg([np.count_nonzero, np.mean, np.std])
)

print(gdf)
```

| 年份 | 非零计数 | 均值 | 标准差 |
|---|---|---|---|
| 1952 | 142 | 49.057620 | 12.225956 |
| 1957 | 142 | 51.507401 | 12.231286 |
| 1962 | 142 | 53.609249 | 12.097245 |
| 1967 | 142 | 55.678290 | 11.718858 |
| 1972 | 142 | 57.647386 | 11.381953 |
| ... | ... | ... | ... |
| 1987 | 142 | 63.212613 | 10.556285 |
| 1992 | 142 | 64.160338 | 11.227380 |
| 1997 | 142 | 65.014676 | 11.559439 |
| 2002 | 142 | 65.694923 | 12.279823 |
| 2007 | 142 | 67.007423 | 12.073021 |

[12 行 x 3 列]

```python
# 使用字典对数据框的不同列进行聚合
# 对于每一年，计算
# 平均预期寿命、人口中位数和人均GDP中位数
gdf_dict = df.groupby("year").agg(
    {
        "lifeExp": "mean",
        "pop": "median",
        "gdpPercap": "median"
    }
)

print(gdf_dict)
```

| 年份 | 预期寿命 | 人口 | 人均GDP |
|---|---|---|---|
| 1952 | 49.057620 | 3943953.0 | 1968.528344 |
| 1957 | 51.507401 | 4282942.0 | 2173.220291 |
| 1962 | 53.609249 | 4686039.5 | 2335.439533 |
| 1967 | 55.678290 | 5170175.5 | 2678.334740 |
| 1972 | 57.647386 | 5877996.5 | 3339.129407 |
| ... | ... | ... | ... |
| 1987 | 63.212613 | 7774861.5 | 4280.300366 |
| 1992 | 64.160338 | 8688686.5 | 4386.085502 |
| 1997 | 65.014676 | 9735063.5 | 4781.825478 |
| 2002 | 65.694923 | 10372918.5 | 5319.804524 |
| 2007 | 67.007423 | 10517531.0 | 6124.371108 |

[12 行 x 3 列]

```python
gdf = (
    df
    .groupby("year")
    ["lifeExp"]
    .agg(
        [
            np.count_nonzero,
            np.mean,
            np.std,
        ]
    )
    .rename(
        columns={
            "count_nonzero": "count",
            "mean": "avg",
            "std": "std_dev",
        }
    )
    .reset_index() # 返回扁平数据框
)

print(gdf)
```

   年份  计数        均值    标准差
0  1952    142  49.057620  12.225956
1  1957    142  51.507401  12.231286
2  1962    142  53.609249  12.097245
3  1967    142  55.678290  11.718858
4  1972    142  57.647386  11.381953
..  ...    ...        ...        ...
7  1987    142  63.212613  10.556285
8  1992    142  64.160338  11.227380
9  1997    142  65.014676  11.559439
10 2002    142  65.694923  12.279823
11 2007    142  67.007423  12.073021

[12 行 x 4 列]

```python
def my_zscore(x):
    '''计算所提供数据的 z 分数
    'x' 是一个值向量或序列
    '''
    return((x - x.mean()) / x.std())
```

```python
transform_z = df.groupby('year')["lifeExp"].transform(my_zscore)

print(transform_z)
```

0       -1.656854
1       -1.731249
2       -1.786543
3       -1.848157
4       -1.894173
        ...
1699    -0.081621
1700    -0.336974
1701    -1.574962
1702    -2.093346
1703    -1.948180
Name: lifeExp, Length: 1704, dtype: float64

```python
# 注意我们数据中的行数
print(df.shape)
```

(1704, 6)

```python
# 注意我们转换后的值数量
print(transform_z.shape)
```

(1704,)

```python
from scipy.stats import zscore

# 计算分组 z 分数

sp_z_grouped = df.groupby('year')["lifeExp"].transform(zscore)

# 计算未分组 z 分数
sp_z_nogroup = zscore(df["lifeExp"])
```

```python
import seaborn as sns
import numpy as np

# 设置种子以使结果确定
np.random.seed(42)

# 从 tips 数据集中抽取 10 行
tips_10 = sns.load_dataset("tips").sample(10)

# 随机选择 4 个 'total_bill' 值并将其设为缺失值
tips_10.loc[
    np.random.permutation(tips_10.index)[:4],
    "total_bill"
] = np.NaN

print(tips_10)
```

   total_bill   tip     sex smoker    day    time  size
24       19.82  3.18    Male     No    Sat  Dinner      2
6         8.77  2.00    Male     No    Sun  Dinner      2
153         NaN  2.00    Male     No    Sun  Dinner      4
211         NaN  5.16    Male    Yes    Sat  Dinner      4
198         NaN  2.00  Female    Yes  Thur   Lunch      2
176         NaN  2.00    Male    Yes    Sun  Dinner      2
192       28.44  2.56    Male    Yes  Thur   Lunch      2
124       12.48  2.52  Female     No  Thur   Lunch      2
9         14.78  3.23    Male     No    Sun  Dinner      2
101       15.38  3.00  Female    Yes    Fri  Dinner      2

```python
count_sex = tips_10.groupby('sex').count()
print(count_sex)
```

            total_bill  tip  smoker  day  time  size
sex
Male                4    7       7    7     7    7
Female              2    3       3    3     3    3

```python
def fill_na_mean(x):
    """返回给定向量的平均值"""
    avg = x.mean()
    return x.fillna(avg)

# 按 'sex' 计算 'total_bill' 的均值
total_bill_group_mean = (
    tips_10
    .groupby("sex")
    .total_bill
    .transform(fill_na_mean)
)

# 赋值给原始数据中的新列
# 你也可以通过使用 'total_bill' 来替换原始列
tips_10["fill_total_bill"] = total_bill_group_mean

print(tips_10[['sex', 'total_bill', 'fill_total_bill']])
```

| | 性别 | 总账单 | 填充后总账单 |
|---|---|---|---|
| 24 | 男性 | 19.82 | 19.8200 |
| 6 | 男性 | 8.77 | 8.7700 |
| 153 | 男性 | NaN | 17.9525 |
| 211 | 男性 | NaN | 17.9525 |
| 198 | 女性 | NaN | 13.9300 |
| 176 | 男性 | NaN | 17.9525 |
| 192 | 男性 | 28.44 | 28.4400 |
| 124 | 女性 | 12.48 | 12.4800 |
| 9 | 男性 | 14.78 | 14.7800 |
| 101 | 女性 | 15.38 | 15.3800 |

# 加载小费数据集
tips = sns.load_dataset('tips')

# 注意原始数据中的行数
print(tips.shape)

(244, 7)

# 查看餐桌大小的频率计数
print(tips['size'].value_counts())

2    156
3     38
4     37
5      5
1      4
6      4
Name: size, dtype: int64

# 筛选数据，使每个组的观测值超过30个
tips_filtered = (
    tips
    .groupby("size")
    .filter(lambda x: x["size"].count() >= 30)
)

print(tips_filtered.shape)

(231, 7)

print(tips_filtered['size'].value_counts())

2    156
3     38
4     37
Name: size, dtype: int64

tips_10 = sns.load_dataset('tips').sample(10, random_state=42)
print(tips_10)

| | total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|---|
| 24 | 19.82 | 3.18 | Male | No | Sat | Dinner | 2 |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 |
| 153 | 24.55 | 2.00 | Male | No | Sun | Dinner | 4 |
| 211 | 25.89 | 5.16 | Male | Yes | Sat | Dinner | 4 |
| 198 | 13.00 | 2.00 | Female | Yes | Thur | Lunch | 2 |
| 176 | 17.89 | 2.00 | Male | Yes | Sun | Dinner | 2 |
| 192 | 28.44 | 2.56 | Male | Yes | Thur | Lunch | 2 |
| 124 | 12.48 | 2.52 | Female | No | Thur | Lunch | 2 |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2 |
| 101 | 15.38 | 3.00 | Female | Yes | Fri | Dinner | 2 |

# 仅保存分组对象
grouped = tips_10.groupby('sex')

# 注意我们只得到了对象及其内存位置
print(grouped)

<pandas.core.groupby.generic.DataFrameGroupBy object at 0x15ed37880>

# 查看 groupby 的实际分组
# 它只返回索引
print(grouped.groups)

{'Male': [24, 6, 153, 211, 176, 192, 9], 'Female': [198, 124, 101]}

# 计算相关列的平均值
avgs = grouped.mean()
print(avgs)

| sex | total_bill | tip | size |
|---|---|---|---|
| Male | 20.02 | 2.875714 | 2.571429 |
| Female | 13.62 | 2.506667 | 2.000000 |

# 列出所有列
print(tips_10.columns)

Index(['total_bill', 'tip', 'sex', 'smoker', 'day', 'time', 'size'],
      dtype='object')

# 获取 'Female' 组
female = grouped.get_group('Female')
print(female)

| | total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|---|
| 198 | 13.00 | 2.00 | Female | Yes | Thur | Lunch | 2 |
| 124 | 12.48 | 2.52 | Female | No | Thur | Lunch | 2 |
| 101 | 15.38 | 3.00 | Female | Yes | Fri | Dinner | 2 |

for sex_group in grouped:
    print(sex_group)

('Male', total_bill tip sex smoker day time size
24 19.82 3.18 Male No Sat Dinner 2
6 8.77 2.00 Male No Sun Dinner 2
153 24.55 2.00 Male No Sun Dinner 4
211 25.89 5.16 Male Yes Sat Dinner 4
176 17.89 2.00 Male Yes Sun Dinner 2
192 28.44 2.56 Male Yes Thur Lunch 2
9 14.78 3.23 Male No Sun Dinner 2)
('Female', total_bill tip sex smoker day time size
198 13.00 2.00 Female Yes Thur Lunch 2
124 12.48 2.52 Female No Thur Lunch 2
101 15.38 3.00 Female Yes Fri Dinner 2)

# 你无法真正从分组对象中获取第0个元素
print(grouped[0])

KeyError: 'Column not found: 0'

for sex_group in grouped:
    # 获取对象的类型（元组）
    print(f'the type is: {type(sex_group)}\n')

    # 获取对象的长度（2个元素）
    print(f'the length is: {len(sex_group)}\n')

    # 获取第一个元素
    first_element = sex_group[0]
    print(f'the first element is: {first_element}\n')

    # 第一个元素的类型（字符串）
    print(f'it has a type of: {type(sex_group[0])}\n')

    # 获取第二个元素
    second_element = sex_group[1]
    print(f'the second element is:\n{second_element}\n')

    # 获取第二个元素的类型（数据框）
    print(f'it has a type of: {type(second_element)}\n')

    # 打印我们得到的内容
    print(f'what we have:')
    print(sex_group)

    # 第一次迭代后停止
    break

the type is: <class 'tuple'>

the length is: 2

the first element is: Male

it has a type of: <class 'str'>

the second element is:

| total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|
| 24 | 19.82 | 3.18 | Male | No | Sat | Dinner | 2 |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 |
| 153 | 24.55 | 2.00 | Male | No | Sun | Dinner | 4 |
| 211 | 25.89 | 5.16 | Male | Yes | Sat | Dinner | 4 |
| 176 | 17.89 | 2.00 | Male | Yes | Sun | Dinner | 2 |
| 192 | 28.44 | 2.56 | Male | Yes | Thur | Lunch | 2 |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2 |

it has a type of: <class 'pandas.core.frame.DataFrame'>

what we have:

('Male', total_bill tip sex smoker day time size
24 19.82 3.18 Male No Sat Dinner 2
6 8.77 2.00 Male No Sun Dinner 2
153 24.55 2.00 Male No Sun Dinner 4
211 25.89 5.16 Male Yes Sat Dinner 4
176 17.89 2.00 Male Yes Sun Dinner 2
192 28.44 2.56 Male Yes Thur Lunch 2
9 14.78 3.23 Male No Sun Dinner 2)

# 按性别和时间计算平均值
bill_sex_time = tips_10.groupby(['sex', 'time'])

group_avg = bill_sex_time.mean()

# group_avg 的类型
print(type(group_avg))

<class 'pandas.core.frame.DataFrame'>

print(group_avg.columns)

Index(['total_bill', 'tip', 'size'], dtype='object')

print(group_avg.index)

MultiIndex([('Male', 'Lunch'),
            ('Male', 'Dinner'),
            ('Female', 'Lunch'),
            ('Female', 'Dinner')],
           names=['sex', 'time'])

group_method = tips_10.groupby(['sex', 'time']).mean().reset_index()
print(group_method)

| sex | time | total_bill | tip | size |
|---|---|---|---|---|
| Male | Lunch | 28.440000 | 2.560000 | 2.000000 |
| Male | Dinner | 18.616667 | 2.928333 | 2.666667 |
| Female | Lunch | 12.740000 | 2.260000 | 2.000000 |
| Female | Dinner | 15.380000 | 3.000000 | 2.000000 |

group_param = tips_10.groupby(['sex', 'time'], as_index=False).mean()
print(group_param)

| sex | time | total_bill | tip | size |
|---|---|---|---|---|
| Male | Lunch | 28.440000 | 2.560000 | 2.000000 |
| Male | Dinner | 18.616667 | 2.928333 | 2.666667 |
| Female | Lunch | 12.740000 | 2.260000 | 2.000000 |
| Female | Dinner | 15.380000 | 3.000000 | 2.000000 |

# 注意我们甚至可以读取压缩的zip文件中的csv
intv_df = pd.read_csv('data/epi_sim.zip')

print(intv_df)

| | ig_type | intervened | pid | rep | sid | tr |
|---|---|---|---|---|---|---|
| 0 | 3 | 40 | 294524448 | 1 | 201 | 0.000135 |
| 1 | 3 | 40 | 294571037 | 1 | 201 | 0.000135 |
| 2 | 3 | 40 | 290699504 | 1 | 201 | 0.000135 |
| 3 | 3 | 40 | 288354895 | 1 | 201 | 0.000135 |
| 4 | 3 | 40 | 292271290 | 1 | 201 | 0.000135 |
| ... | ... | ... | ... | ... | ... | ... |
| 9434648 | 2 | 87 | 345636694 | 2 | 201 | 0.000166 |
| 9434649 | 3 | 87 | 295125214 | 2 | 201 | 0.000166 |
| 9434650 | 2 | 89 | 292571119 | 2 | 201 | 0.000166 |
| 9434651 | 3 | 89 | 292528142 | 2 | 201 | 0.000166 |
| 9434652 | 2 | 95 | 291956763 | 2 | 201 | 0.000166 |

[9434653 rows x 6 columns]

count_only = (
    intv_df
    .groupby(["rep", "intervened", "tr"])
    ["ig_type"]
    .count()
)

print(count_only)

rep  intervened  tr
0    8           0.000166  1
     9           0.000152  3
           0.000166  1
     10          0.000152  1
           0.000166  1
           ..
2    193         0.000135  1
           0.000152  1
     195         0.000135  1
     198         0.000166  1
     199         0.000135  1
Name: ig_type, Length: 1196, dtype: int64

print(type(count_only))

<class 'pandas.core.series.Series'>

count_mean = count_only.groupby(level=[0, 1, 2]).mean()
print(count_mean.head())

rep  intervened  tr
0    8           0.000166  1.0
     9           0.000152  3.0
               0.000166  1.0
     10          0.000152  1.0
               0.000166  1.0
Name: ig_type, dtype: float64

count_mean = (
    intv_df
    .groupby(["rep", "intervened", "tr"])["ig_type"]
    .count()
    .groupby(level=[0, 1, 2])
    .mean()
)

import seaborn as sns
import matplotlib.pyplot as plt

fig = sns.lmplot(
    data=count_mean.reset_index(),
    x="intervened",
    y="ig_type",
    hue="rep",
    col="tr",
    fit_reg=False,
    palette="viridis"
)

plt.show()

cumulative_count = (
    intv_df
    .groupby(["rep", "intervened", "tr"])
    ["ig_type"]
    .count()
    .groupby(level=["rep"])
    .cumsum()
    .reset_index()
)

fig = sns.lmplot(
    data=cumulative_count,
    x="intervened",
    y="ig_type",
    hue="rep",
    col="tr",
    fit_reg=False,
    palette="viridis"
)
plt.show()

# 仅导入 numpy 的缺失值表示
from numpy import NaN, NAN, nan

# 设置数据文件路径
visited_file = 'data/survey_visited.csv'

print(pd.read_csv(visited_file))

|    | ident | site  | dated       |
|----|-------|-------|-------------|
| 0  | 619   | DR-1  | 1927-02-08  |
| 1  | 622   | DR-1  | 1927-02-10  |
| 2  | 734   | DR-3  | 1939-01-07  |
| 3  | 735   | DR-3  | 1930-01-12  |
| 4  | 751   | DR-3  | 1930-02-26  |
| 5  | 752   | DR-3  | NaN         |
| 6  | 837   | MSK-4 | 1932-01-14  |
| 7  | 844   | DR-1  | 1932-03-22  |

print(pd.read_csv(visited_file, keep_default_na=False))

|    | ident | site  | dated       |
|----|-------|-------|-------------|
| 0  | 619   | DR-1  | 1927-02-08  |
| 1  | 622   | DR-1  | 1927-02-10  |
| 2  | 734   | DR-3  | 1939-01-07  |
| 3  | 735   | DR-3  | 1930-01-12  |
| 4  | 751   | DR-3  | 1930-02-26  |
| 5  | 752   | DR-3  |             |
| 6  | 837   | MSK-4 | 1932-01-14  |
| 7  | 844   | DR-1  | 1932-03-22  |

print(
    pd.read_csv(visited_file, na_values=[""], keep_default_na=False)
)

|    | ident | site  | dated       |
|----|-------|-------|-------------|
| 0  | 619   | DR-1  | 1927-02-08  |
| 1  | 622   | DR-1  | 1927-02-10  |
| 2  | 734   | DR-3  | 1939-01-07  |
| 3  | 735   | DR-3  | 1930-01-12  |
| 4  | 751   | DR-3  | 1930-02-26  |
| 5  | 752   | DR-3  | NaN         |
| 6  | 837   | MSK-4 | 1932-01-14  |
| 7  | 844   | DR-1  | 1932-03-22  |

visited = pd.read_csv('data/survey_visited.csv')
survey = pd.read_csv('data/survey_survey.csv')

print(visited)

|    | ident | site  | dated       |
|----|-------|-------|-------------|
| 0  | 619   | DR-1  | 1927-02-08  |
| 1  | 622   | DR-1  | 1927-02-10  |
| 2  | 734   | DR-3  | 1939-01-07  |
| 3  | 735   | DR-3  | 1930-01-12  |
| 4  | 751   | DR-3  | 1930-02-26  |
| 5  | 752   | DR-3  | NaN         |
| 6  | 837   | MSK-4 | 1932-01-14  |
| 7  | 844   | DR-1  | 1932-03-22  |

print(survey)

|    | taken | person | quant | reading |
|----|-------|--------|-------|---------|
| 0  | 619   | dyer   | rad   | 9.82    |
| 1  | 619   | dyer   | sal   | 0.13    |
| 2  | 622   | dyer   | rad   | 7.80    |
| 3  | 622   | dyer   | sal   | 0.09    |
| 4  | 734   | pb     | rad   | 8.41    |
| .. | ...   | ...    | ...   | ...     |
| 16 | 752   | roe    | sal   | 41.60   |
| 17 | 837   | lake   | rad   | 1.46    |
| 18 | 837   | lake   | sal   | 0.21    |
| 19 | 837   | roe    | sal   | 22.50   |
| 20 | 844   | roe    | rad   | 11.25   |

[21 行 x 4 列]

vs = visited.merge(survey, left_on='ident', right_on='taken')
print(vs)

|    | ident | site  | dated       | taken | person | quant | reading |
|----|-------|-------|-------------|-------|--------|-------|---------|
| 0  | 619   | DR-1  | 1927-02-08  | 619   | dyer   | rad   | 9.82    |
| 1  | 619   | DR-1  | 1927-02-08  | 619   | dyer   | sal   | 0.13    |
| 2  | 622   | DR-1  | 1927-02-10  | 622   | dyer   | rad   | 7.80    |
| 3  | 622   | DR-1  | 1927-02-10  | 622   | dyer   | sal   | 0.09    |
| 4  | 734   | DR-3  | 1939-01-07  | 734   | pb     | rad   | 8.41    |
| .. | ...   | ...   | ...         | ...   | ...    | ...   | ...     |
| 16 | 752   | DR-3  | NaN         | 752   | roe    | sal   | 41.60   |
| 17 | 837   | MSK-4 | 1932-01-14  | 837   | lake   | rad   | 1.46    |
| 18 | 837   | MSK-4 | 1932-01-14  | 837   | lake   | sal   | 0.21    |
| 19 | 837   | MSK-4 | 1932-01-14  | 837   | roe    | sal   | 22.50   |
| 20 | 844   | DR-1  | 1932-03-22  | 844   | roe    | rad   | 11.25   |

[21 行 x 7 列]

# Series 中的缺失值
num_legs = pd.Series({'goat': 4, 'amoeba': nan})
print(num_legs)

goat        4.0
amoeba      NaN
dtype: float64

# DataFrame 中的缺失值
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "missing": [NaN, nan],
    }
)
print(scientists)

|    | Name               | Occupation   | Born       | Died       | missing |
|----|--------------------|--------------|------------|------------|---------|
| 0  | Rosaline Franklin  | Chemist      | 1920-07-25 | 1958-04-16 | NaN     |
| 1  | William Gosset     | Statistician | 1876-06-13 | 1937-10-16 | NaN     |

# 创建一个新的 DataFrame
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
    }
)

# 赋值一列缺失值
scientists["missing"] = nan

print(scientists)

|    | Name               | Occupation   | Born       | Died       | missing |
|----|--------------------|--------------|------------|------------|---------|
| 0  | Rosaline Franklin  | Chemist      | 1920-07-25 | 1958-04-16 | NaN     |
| 1  | William Gosset     | Statistician | 1876-06-13 | 1937-10-16 | NaN     |

gapminder = pd.read_csv('data/gapminder.tsv', sep='\t')

life_exp = gapminder.groupby(['year'])['lifeExp'].mean()
print(life_exp)

year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64

# 子集
y2000 = life_exp[life_exp.index > 2000]
print(y2000)

year
2002    65.694923
2007    67.007423
Name: lifeExp, dtype: float64

# 重新索引
print(y2000.reindex(range(2000, 2010)))

year
2000           NaN
2001           NaN
2002    65.694923
2003           NaN
2004           NaN
2005           NaN
2006           NaN
2007    67.007423
2008           NaN
2009           NaN
Name: lifeExp, dtype: float64

ebola = pd.read_csv('data/country_timeseries.csv')

# 统计非缺失值的数量
print(ebola.count())

Date                     122
Day                      122
Cases_Guinea              93
Cases_Liberia             83
Cases_SierraLeone         87
...
Deaths_Nigeria            38
Deaths_Senegal            22
Deaths_UnitedStates       18
Deaths_Spain              16
Deaths_Mali               12
Length: 18, dtype: int64

num_rows = ebola.shape[0]
num_missing = num_rows - ebola.count()
print(num_missing)

Date                     0
Day                      0
Cases_Guinea             29
Cases_Liberia            39
Cases_SierraLeone        35
...
Deaths_Nigeria           84
Deaths_Senegal          100
Deaths_UnitedStates     104
Deaths_Spain            106
Deaths_Mali             110
Length: 18, dtype: int64

import numpy as np

print(np.count_nonzero(ebola.isnull()))

1214

print(np.count_nonzero(ebola['Cases_Guinea'].isnull()))

29

# 统计 Cases_Guinea 列的值计数
cnts = ebola.Cases_Guinea.value_counts(dropna=False)
print(cnts)

NaN        29
86.0        3
495.0       2
112.0       2
390.0       2
..
1199.0      1
1298.0      1
1350.0      1
1472.0      1
49.0        1
Name: Cases_Guinea, Length: 89, dtype: int64

# 选择 Series 中索引为 NaN 值的值
print(cnts.loc[pd.isnull(cnts.index)])

NaN    29
Name: Cases_Guinea, dtype: int64

# 检查值是否缺失，并对结果求和
print(ebola.Cases_Guinea.isnull().sum())

29

# 将缺失值填充为 0，并仅查看前 5 列
print(ebola.fillna(0).iloc[:, 0:5])

|    | Date       | Day  | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|----|------------|------|--------------|---------------|-------------------|
| 0  | 1/5/2015   | 289  | 2776.0       | 0.0           | 10030.0           |
| 1  | 1/4/2015   | 288  | 2775.0       | 0.0           | 9780.0            |
| 2  | 1/3/2015   | 287  | 2769.0       | 8166.0        | 9722.0            |
| 3  | 1/2/2015   | 286  | 0.0          | 8157.0        | 0.0               |
| 4  | 12/31/2014 | 284  | 2730.0       | 8115.0        | 9633.0            |
| ...| ...        | ...  | ...          | ...           | ...               |
| 117| 3/27/2014  | 5    | 103.0        | 8.0           | 6.0               |
| 118| 3/26/2014  | 4    | 86.0         | 0.0           | 0.0               |
| 119| 3/25/2014  | 3    | 86.0         | 0.0           | 0.0               |
| 120| 3/24/2014  | 2    | 86.0         | 0.0           | 0.0               |
| 121| 3/22/2014  | 0    | 49.0         | 0.0           | 0.0               |

[122 行 x 5 列]

print(ebola.fillna(method='ffill').iloc[:, 0:5])

|    | Date       | Day  | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|----|------------|------|--------------|---------------|-------------------|
| 0  | 1/5/2015   | 289  | 2776.0       | NaN           | 10030.0           |
| 1  | 1/4/2015   | 288  | 2775.0       | NaN           | 9780.0            |

## 数据处理与缺失值处理示例

|    | 日期       | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|----|------------|-----|--------------|---------------|-------------------|
| 2  | 1/3/2015   | 287 | 2769.0       | 8166.0        | 9722.0            |
| 3  | 1/2/2015   | 286 | 2769.0       | 8157.0        | 9722.0            |
| 4  | 12/31/2014 | 284 | 2730.0       | 8115.0        | 9633.0            |
| .. | ...        | ... | ...          | ...           | ...               |
| 117| 3/27/2014  | 5   | 103.0        | 8.0           | 6.0               |
| 118| 3/26/2014  | 4   | 86.0         | 8.0           | 6.0               |
| 119| 3/25/2014  | 3   | 86.0         | 8.0           | 6.0               |
| 120| 3/24/2014  | 2   | 86.0         | 8.0           | 6.0               |
| 121| 3/22/2014  | 0   | 49.0         | 8.0           | 6.0               |

[122 行 x 5 列]

```python
print(ebola.fillna(method='bfill').iloc[:, 0:5])
```

|    | 日期       | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|----|------------|-----|--------------|---------------|-------------------|
| 0  | 1/5/2015   | 289 | 2776.0       | 8166.0        | 10030.0           |
| 1  | 1/4/2015   | 288 | 2775.0       | 8166.0        | 9780.0            |
| 2  | 1/3/2015   | 287 | 2769.0       | 8166.0        | 9722.0            |
| 3  | 1/2/2015   | 286 | 2730.0       | 8157.0        | 9633.0            |
| 4  | 12/31/2014 | 284 | 2730.0       | 8115.0        | 9633.0            |
| .. | ...        | ... | ...          | ...           | ...               |
| 117| 3/27/2014  | 5   | 103.0        | 8.0           | 6.0               |
| 118| 3/26/2014  | 4   | 86.0         | NaN           | NaN               |
| 119| 3/25/2014  | 3   | 86.0         | NaN           | NaN               |
| 120| 3/24/2014  | 2   | 86.0         | NaN           | NaN               |
| 121| 3/22/2014  | 0   | 49.0         | NaN           | NaN               |

[122 行 x 5 列]

```python
print(ebola.interpolate().iloc[:, 0:5])
```

|    | 日期       | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|----|------------|-----|--------------|---------------|-------------------|
| 0  | 1/5/2015   | 289 | 2776.0       | NaN           | 10030.0           |
| 1  | 1/4/2015   | 288 | 2775.0       | NaN           | 9780.0            |
| 2  | 1/3/2015   | 287 | 2769.0       | 8166.0        | 9722.0            |
| 3  | 1/2/2015   | 286 | 2749.5       | 8157.0        | 9677.5            |
| 4  | 12/31/2014 | 284 | 2730.0       | 8115.0        | 9633.0            |
| ... | ...        | ... | ...          | ...           | ...               |
| 117 | 3/27/2014  | 5   | 103.0        | 8.0           | 6.0               |
| 118 | 3/26/2014  | 4   | 86.0         | 8.0           | 6.0               |
| 119 | 3/25/2014  | 3   | 86.0         | 8.0           | 6.0               |
| 120 | 3/24/2014  | 2   | 86.0         | 8.0           | 6.0               |
| 121 | 3/22/2014  | 0   | 49.0         | 8.0           | 6.0               |

[122 行 x 5 列]

```python
ebola_dropna = ebola.dropna()
print(ebola_dropna.shape)
```

(1, 18)

```python
print(ebola_dropna)
```

| | 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 | 尼日利亚病例数 | 塞内加尔病例数 | 美国病例数 | 西班牙病例数 | 马里病例数 | 几内亚死亡数 | 利比里亚死亡数 | 塞拉利昂死亡数 | 尼日利亚死亡数 | 塞内加尔死亡数 | 美国死亡数 | 西班牙死亡数 | 马里死亡数 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 19 | 11/18/2014 | 241 | 2047.0 | 7082.0 | 6190.0 | 20.0 | 1.0 | 4.0 | 1.0 | 6.0 | 1214.0 | 2963.0 | 1267.0 | 8.0 | 0.0 | 1.0 | 0.0 | 6.0 |

```python
ebola_subset = ebola.loc[
    :,
    [
        "Cases_Guinea",
        "Cases_Liberia",
        "Cases_SierraLeone",
        "Cases_multiple",
    ],
]
print(ebola_subset.head(n=10))
```

| | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 | 多国病例数 |
|---|---|---|---|---|
| 0 | 2776.0 | NaN | 10030.0 | NaN |
| 1 | 2775.0 | NaN | 9780.0 | NaN |
| 2 | 2769.0 | 8166.0 | 9722.0 | 20657.0 |
| 3 | NaN | 8157.0 | NaN | NaN |
| 4 | 2730.0 | 8115.0 | 9633.0 | 20478.0 |
| 5 | 2706.0 | 8018.0 | 9446.0 | 20170.0 |
| 6 | 2695.0 | NaN | 9409.0 | NaN |
| 7 | 2630.0 | 7977.0 | 9203.0 | 19810.0 |
| 8 | 2597.0 | NaN | 9004.0 | NaN |
| 9 | 2571.0 | 7862.0 | 8939.0 | 19372.0 |

```python
# skipping missing values is True by default
print(ebola.Cases_Guinea.sum(skipna = True))
```

84729.0

```python
print(ebola.Cases_Guinea.sum(skipna = False))
```

nan

```python
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61]
    }
)
```

```python
print(scientists)
```

| | 姓名 | 职业 | 出生日期 | 逝世日期 | 年龄 |
|---|---|---|---|---|---|
| 0 | Rosaline Franklin | Chemist | 1920-07-25 | 1958-04-16 | 37 |
| 1 | William Gosset | Statistician | 1876-06-13 | 1937-10-16 | 61 |

```python
print(scientists.dtypes)
```

Name object
Occupation object
Born object
Died object
Age int64
dtype: object

```python
scientists.loc[1, "Name"] = pd.NA
scientists.loc[1, "Age"] = pd.NA
```

```python
print(scientists)
```

| | 姓名 | 职业 | 出生日期 | 逝世日期 | 年龄 |
|---|---|---|---|---|---|
| 0 | Rosaline Franklin | Chemist | 1920-07-25 | 1958-04-16 | 37 |
| 1 | <NA> | Statistician | 1876-06-13 | 1937-10-16 | <NA> |

```python
print(scientists.dtypes)
```

Name object
Occupation object
Born object
Died object
Age object
dtype: object

```python
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61]
    }
)

scientists.loc[1, "Name"] = np.NaN
scientists.loc[1, "Age"] = np.NaN

print(scientists.dtypes)
```

Name            object
Occupation      object
Born            object
Died            object
Age             float64
dtype: object

```python
import pandas as pd
import seaborn as sns

tips = sns.load_dataset("tips")
```

```python
# convert the category sex column into a string dtype
tips['sex_str'] = tips['sex'].astype(str)
```

```python
# convert total_bill into a string
tips['total_bill'] = tips['total_bill'].astype(str)
print(tips.dtypes)
```

total_bill       object
tip              float64
sex              category
smoker           category
day              category
time             category
size             int64
sex_str          object
dtype: object

```python
# convert it back to a float
tips['total_bill'] = tips['total_bill'].astype(float)
print(tips.dtypes)
```

total_bill       float64
tip              float64
sex              category
smoker           category
day              category
time             category
size             int64
sex_str          object
dtype: object

```python
# subset the tips data
tips_sub_miss = tips.head(10).copy()
```

```python
# assign some 'missing' values
tips_sub_miss.loc[[1, 3, 5, 7], 'total_bill'] = 'missing'
```

```python
print(tips_sub_miss)
```

| 总账单 | 小费 | 性别 | 吸烟者 | 星期 | 时间 | 人数 | 性别字符串 |
|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | Female | No | Sun | Dinner | 2 | Female |
| 1 | missing | 1.66 | Male | No | Sun | Dinner | 3 | Male |
| 2 | 21.01 | 3.50 | Male | No | Sun | Dinner | 3 | Male |
| 3 | missing | 3.31 | Male | No | Sun | Dinner | 2 | Male |
| 4 | 24.59 | 3.61 | Female | No | Sun | Dinner | 4 | Female |
| 5 | missing | 4.71 | Male | No | Sun | Dinner | 4 | Male |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 | Male |
| 7 | missing | 3.12 | Male | No | Sun | Dinner | 4 | Male |
| 8 | 15.04 | 1.96 | Male | No | Sun | Dinner | 2 | Male |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2 | Male |

```python
# this will cause an error
tips_sub_miss['total_bill'].astype(float)
```

ValueError: could not convert string to float: 'missing'

```python
# this will cause an error
pd.to_numeric(tips_sub_miss['total_bill'])
```

ValueError: Unable to parse string "missing" at position 1

```python
tips_sub_miss["total_bill"] = pd.to_numeric(
    tips_sub_miss["total_bill"], errors="ignore"
)

print(tips_sub_miss)
```

| total_bill | tip | sex | smoker | day | time | size | sex_str |
|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | 女性 | 否 | 周日 | 晚餐 | 2 | 女性 |
| 1 | missing | 1.66 | 男性 | 否 | 周日 | 晚餐 | 3 | 男性 |
| 2 | 21.01 | 3.50 | 男性 | 否 | 周日 | 晚餐 | 3 | 男性 |
| 3 | missing | 3.31 | 男性 | 否 | 周日 | 晚餐 | 2 | 男性 |
| 4 | 24.59 | 3.61 | 女性 | 否 | 周日 | 晚餐 | 4 | 女性 |
| 5 | missing | 4.71 | 男性 | 否 | 周日 | 晚餐 | 4 | 男性 |
| 6 | 8.77 | 2.00 | 男性 | 否 | 周日 | 晚餐 | 2 | 男性 |
| 7 | missing | 3.12 | 男性 | 否 | 周日 | 晚餐 | 4 | 男性 |
| 8 | 15.04 | 1.96 | 男性 | 否 | 周日 | 晚餐 | 2 | 男性 |
| 9 | 14.78 | 3.23 | 男性 | 否 | 周日 | 晚餐 | 2 | 男性 |

```python
print(tips_sub_miss.dtypes)
```

```
total_bill    object
tip           float64
sex           category
smoker        category
day           category
time          category
size          int64
sex_str       object
dtype: object
```

```python
tips_sub_miss["total_bill"] = pd.to_numeric(
    tips_sub_miss["total_bill"], errors="coerce"
)
```

```python
print(tips_sub_miss)
```

| | total_bill | tip | sex | smoker | day | time | size | sex_str |
|---|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | 女性 | 否 | 周日 | 晚餐 | 2 | 女性 |
| 1 | NaN | 1.66 | 男性 | 否 | 周日 | 晚餐 | 3 | 男性 |
| 2 | 21.01 | 3.50 | 男性 | 否 | 周日 | 晚餐 | 3 | 男性 |
| 3 | NaN | 3.31 | 男性 | 否 | 周日 | 晚餐 | 2 | 男性 |
| 4 | 24.59 | 3.61 | 女性 | 否 | 周日 | 晚餐 | 4 | 女性 |
| 5 | NaN | 4.71 | 男性 | 否 | 周日 | 晚餐 | 4 | 男性 |
| 6 | 8.77 | 2.00 | 男性 | 否 | 周日 | 晚餐 | 2 | 男性 |
| 7 | NaN | 3.12 | 男性 | 否 | 周日 | 晚餐 | 4 | 男性 |
| 8 | 15.04 | 1.96 | 男性 | 否 | 周日 | 晚餐 | 2 | 男性 |
| 9 | 14.78 | 3.23 | 男性 | 否 | 周日 | 晚餐 | 2 | 男性 |

```python
print(tips_sub_miss.dtypes)
```

```
total_bill    float64
tip           float64
sex           category
smoker        category
day           category
time          category
size          int64
sex_str       object
dtype: object
```

```python
# 首先将 sex 列转换为字符串对象
tips['sex'] = tips['sex'].astype('str')
print(tips.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 244 entries, 0 to 243
Data columns (total 8 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   total_bill    244 non-null    float64
 1   tip           244 non-null    float64
 2   sex           244 non-null    object 
 3   smoker        244 non-null    category
 4   day           244 non-null    category
 5   time          244 non-null    category
 6   size          244 non-null    int64  
 7   sex_str       244 non-null    object 
dtypes: category(3), float64(2), int64(1), object(2)
memory usage: 10.8+ KB
None
```

```python
# 将 sex 列转换回分类数据
tips['sex'] = tips['sex'].astype('category')
print(tips.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 244 entries, 0 to 243
Data columns (total 8 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   total_bill    244 non-null    float64
 1   tip           244 non-null    float64
 2   sex           244 non-null    category
 3   smoker        244 non-null    category
 4   day           244 non-null    category
 5   time          244 non-null    category
 6   size          244 non-null    int64  
 7   sex_str       244 non-null    object 
dtypes: category(4), float64(2), int64(1), object(1)
memory usage: 9.3+ KB
None
```

```python
# 获取前3个字符
# 注意索引3实际上是第4个字符
print(word[0:3])
```

```
gra
```

```python
# 从 "a scratch" 中获取最后一个字母
print(sent[-1])
```

```
h
```

```python
# 注意最后一个索引比 len 返回的数字小1
s_len = len(sent)
print(s_len)
```

```
9
```

```python
print(sent[2:s_len])
```

```
scratch
```

```python
# 步长为2，获取每隔一个字符
print(sent[::2])
```

```
asrth
```

```python
coords = ' '.join([d1, m1, s1, u1, d2, m2, s2, u2])
print(coords)
```

```
40° 46' 52.837" N 73° 58' 26.302" W
```

```python
coords.split(" ")
```

```
['40°', "46'", '52.837"', 'N', '73°', "58'", '26.302"', 'W']
```

```python
multi_str = """守卫：什么？骑在马上？
亚瑟王：是的！
守卫：你在用椰子！
亚瑟王：什么？
守卫：你有……椰子，然后你把它们撞在一起。
"""
```

```python
print(multi_str)
```

```
守卫：什么？骑在马上？
亚瑟王：是的！
守卫：你在用椰子！
亚瑟王：什么？
守卫：你有……椰子，然后你把它们撞在一起。
```

```python
multi_str_split = multi_str.splitlines()
```

```python
print(multi_str_split)
```

```
[
  "守卫：什么？骑在马上？",
  "亚瑟王：是的！",
  "守卫：你在用椰子！",
  "亚瑟王：什么？",
  "守卫：你有……椰子，然后你把它们撞在一起。"
]
```

```python
guard = multi_str_split[::2]

print(guard)
```

```
[
    "守卫：什么？骑在马上？",
    "守卫：你在用椰子！",
    "守卫：你有……椰子，然后你把它们撞在一起。"
]
```

```python
guard = multi_str.replace("守卫：", "").splitlines()[::2]

print(guard)
```

```
[
    "什么？骑在马上？",
    "你在用椰子！",
    "你有……椰子，然后你把它们撞在一起。"
]
```

```python
num = 7
s = f"我只知道圆周率的 {num} 位数字。"
print(s)
```

```
我只知道圆周率的 7 位数字。
```

```python
const = "e"
value = 2.718
s = f"{const} 的一些数字：{value}"
print(s)
```

```
e 的一些数字：2.718
```

```python
lat = "40.7815° N"
lon = "73.9733° W"
s = f"海登天文馆坐标：{lat}, {lon}"
print(s)
```

```
海登天文馆坐标：40.7815° N, 73.9733° W
```

```python
word = "scratch"

s = f"""黑骑士：不过是一道{word}。
亚瑟王：一道{word}？你的手臂没了！
"""
print(s)
```

```
黑骑士：不过是一道scratch。
亚瑟王：一道scratch？你的手臂没了！
```

```python
p = 3.14159265359
print(f"圆周率的一些数字：{p}")
```

```
圆周率的一些数字：3.14159265359
```

```python
digits = 67890
s = f"2005年，中国的陆超背诵了 {67890:,} 位圆周率数字。"
print(s)
```

```
2005年，中国的陆超背诵了 67,890 位圆周率数字。
```

```python
prop = 7 / 67890
s = f"我记住了陆超背诵内容的 {prop:.4} 或 {prop:.4%}。"
print(s)
```

```
我记住了陆超背诵内容的 0.0001031 或 0.0103%。
```

```python
id = 42
print(f"我的身份证号码是 {id:05d}")
```

```
我的身份证号码是 00042
```

```python
id_zfill = "42".zfill(5)
print(f"我的身份证号码是 {id_zfill}")
```

```
我的身份证号码是 00042
```

```python
print(f"我的身份证号码是 {'42'.zfill(5)}")
```

```
我的身份证号码是 00042
```

```python
m = re.match(pattern='\d\d\d\d\d\d\d\d\d\d', string=tele_num)
print(type(m))
```

```
<class 're.Match'>
```

```python
print(m)
```

```
<re.Match object; span=(0, 10), match='1234567890'>
```

```python
# 获取字符串匹配的第一个索引
print(m.start())
```

```
0
```

```python
# 获取字符串匹配的最后一个索引
print(m.end())
```

```
10
```

```python
# 获取字符串匹配的第一个和最后一个索引
print(m.span())
```

```
(0, 10)
```

```python
# 匹配模式的字符串
print(m.group())
```

```
1234567890
```

```python
tele_num_spaces = '123 456 7890'
```

```python
# 我们可以简化之前的模式
m = re.match(pattern='\d{10}', string=tele_num_spaces)
print(m)
```

```
None
```

```python
# 你可能会看到正则表达式模式作为一个单独的变量
# 因为它可能很长，并且
# 使得实际的匹配函数调用难以阅读
p = '\d{3}\s?\d{3}\s?\d{4}'
m = re.match(pattern=p, string=tele_num_spaces)
print(m)
```

```
<re.Match object; span=(0, 12), match='123 456 7890'>
```

```python
tele_num_space_paren_dash = '(123) 456-7890'
p = '\(?\d{3}\)?\s?\d{3}\s?-?\d{4}'
m = re.match(pattern=p, string=tele_num_space_paren_dash)
print(m)
```

```
<re.Match object; span=(0, 14), match='(123) 456-7890'>
```

```python
cnty_tele_num_space_paren_dash = '+1 (123) 456-7890'
p = '\+?1\s?\(?\d{3}\)?\s?\d{3}\s?-?\d{4}'
m = re.match(pattern=p, string=cnty_tele_num_space_paren_dash)
print(m)
```

```
<re.Match object; span=(0, 17), match='+1 (123) 456-7890'>
```

```python
"multiple" "strings" "next" "to" "each" "other"
```

```
'multiplestringsnexttoeachother'
```

```python
p = (
    '\+?'
    '1'
    '\s?'
    '\(?' 
    '\d{3}'
    '\)?'
    '\s?'
    '\d{3}'
    '\s?'
    '-?'
    '\d{4}'
)
print(p)
```

```
\+?1\s?\(?\d{3}\)?\s?\d{3}\s?-?\d{4}
```

p = (
    '\+?'    # 可能以 + 开头
    '1'      # 数字 1
    '\s?'    # 可能有一个空格
    '\(?'    # 可能有一个左圆括号 (
    '\d{3}'  # 3 个数字
    '\)?'    # 可能有一个右圆括号 )
    '\s?'    # 可能有一个空格
    '\d{3}'  # 3 个数字
    '\s?'    # 可能有一个空格
    '-?'     # 可能有一个连字符
    '\d{4}'  # 4 个数字
)
print(p)

\+?1\s?\(?\d{3}\)?\s?\d{3}\s?-?\d{4}

cnty_tele_num_space_paren_dash = '+1 (123) 456-7890'
m = re.match(pattern=p, string=cnty_tele_num_space_paren_dash)
print(m)

<re.Match object; span=(0, 17), match='+1 (123) 456-7890'>

# python 会将相邻的两个字符串连接起来
s = (
    "14 Ncuti Gatwa, "
    "13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, "
    "11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston"
)

print(s)

14 Ncuti Gatwa, 13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi,
11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston

# 匹配一个或多个数字的模式
p = "\d+"

m = re.findall(pattern=p, string=s)
print(m)

['14', '13', '12', '11', '10', '9']

multi_str = """守卫：什么？骑马来的？
亚瑟王：是的！
守卫：你在用椰子！
亚瑟王：什么？
守卫：你有……椰子[s]，然后你把它们砰砰地撞在一起。
"""

p = '\w+\s?\w+:\s?'

s = re.sub(pattern=p, string=multi_str, repl='')
print(s)

什么？骑马来的？
是的！
你在用椰子！
什么？
你有……椰子[s]，然后你把它们砰砰地撞在一起。

guard = s.splitlines()[ ::2]
kinga = s.splitlines()[1::2] # 跳过第一个元素

print(guard)

[
    "什么？骑马来的？",
    "你在用椰子！",
    "你有……椰子[s]，然后你把它们砰砰地撞在一起。"
]

print(kinga)

[
    "是的！",
    "什么？"
]

# 匹配 10 个数字的模式
p = re.compile('\d{10}')
s = '1234567890'

# 注意：在编译后的模式上调用 match
# 而不是使用 re.match 函数
m = p.match(s)
print(m)

<re.Match object; span=(0, 10), match='1234567890'>

p = re.compile('\d+')
s = (
    "14 Ncuti Gatwa, "
    "13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, "
    "11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston"
)

m = p.findall(s)
print(m)

['14', '13', '12', '11', '10', '9']

p = re.compile('\w+\s?\w+:\s?')
s = "守卫：你在用椰子！"

m = p.sub(string=s, repl='')
print(m)

你在用椰子！

import regex

# 一个使用 regex 库的 re 示例
p = regex.compile('\d+')
s = (
    "14 Ncuti Gatwa, "
    "13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, "
    "11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston"
)

m = p.findall(s)
print(m)

['14', '13', '12', '11', '10', '9']

from datetime import datetime

now = datetime.now()
print(f"Last time this chapter was rendered for print: {now}")

Last time this chapter was rendered for print: 2022-09-01 01:55:41.496795

import pandas as pd
ebola = pd.read_csv('data/country_timeseries.csv')

# 数据的左上角
print(ebola.iloc[:5, :5])

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | NaN | 10030.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | NaN | 9780.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 1/2/2015 | 286 | NaN | 8157.0 | NaN |
| 4 | 12/31/2014 | 284 | 2730.0 | 8115.0 | 9633.0 |

print(ebola.info())

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 18 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Date              122 non-null    object 
 1   Day               122 non-null    int64  
 2   Cases_Guinea      93 non-null     float64
 3   Cases_Liberia     83 non-null     float64
 4   Cases_SierraLeone 87 non-null     float64
 5   Cases_Nigeria     38 non-null     float64
 6   Cases_Senegal     25 non-null     float64
 7   Cases_UnitedStates 18 non-null    float64
 8   Cases_Spain       16 non-null     float64
 9   Cases_Mali        12 non-null     float64
 10  Deaths_Guinea     92 non-null     float64
 11  Deaths_Liberia    81 non-null     float64
 12  Deaths_SierraLeone 87 non-null    float64
 13  Deaths_Nigeria    38 non-null     float64
 14  Deaths_Senegal    22 non-null     float64
 15  Deaths_UnitedStates 18 non-null   float64
 16  Deaths_Spain      16 non-null     float64
 17  Deaths_Mali       12 non-null     float64
dtypes: float64(16), int64(1), object(1)
memory usage: 17.3+ KB
None

ebola['date_dt'] = pd.to_datetime(ebola['Date'])

ebola['date_dt'] = pd.to_datetime(ebola['Date'], format='%m/%d/%Y')

print(ebola.info())

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 21 columns):
 #   Column              Non-Null Count  Dtype         
---  ------              --------------  -----         
 0   Date                122 non-null    object        
 1   Day                 122 non-null    int64         
 2   Cases_Guinea        93 non-null     float64       
 3   Cases_Liberia       83 non-null     float64       
 4   Cases_SierraLeone   87 non-null     float64       
 5   Cases_Nigeria       38 non-null     float64       
 6   Cases_Senegal       25 non-null     float64       
 7   Cases_UnitedStates  18 non-null     float64       
 8   Cases_Spain         16 non-null     float64       
 9   Cases_Mali          12 non-null     float64       
 10  Deaths_Guinea       92 non-null     float64       
 11  Deaths_Liberia      81 non-null     float64       
 12  Deaths_SierraLeone  87 non-null     float64       
 13  Deaths_Nigeria      38 non-null     float64       
 14  Deaths_Senegal      22 non-null     float64       
 15  Deaths_UnitedStates 18 non-null     float64       
 16  Deaths_Spain        16 non-null     float64       
 17  Deaths_Mali         12 non-null     float64       
 18  date_dt             122 non-null    datetime64[ns]
 19  date_dt_a           122 non-null    datetime64[ns]
 20  date_dt_al          122 non-null    datetime64[ns]
dtypes: datetime64[ns](3), float64(16), int64(1), object(1)
memory usage: 20.1+ KB
None

ebola = pd.read_csv('data/country_timeseries.csv', parse_dates=["Date"])
print(ebola.info())

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 18 columns):
 #   Column             Non-Null Count  Dtype         
---  ------             --------------  -----         
 0   Date               122 non-null    datetime64[ns]
 1   Day                122 non-null    int64         
 2   Cases_Guinea       93 non-null     float64       
 3   Cases_Liberia      83 non-null     float64       
 4   Cases_SierraLeone  87 non-null     float64       
 5   Cases_Nigeria      38 non-null     float64       
 6   Cases_Senegal      25 non-null     float64       
 7   Cases_UnitedStates 18 non-null     float64       
 8   Cases_Spain        16 non-null     float64       
 9   Cases_Mali         12 non-null     float64       
 10  Deaths_Guinea      92 non-null     float64       
 11  Deaths_Liberia     81 non-null     float64       
 12  Deaths_SierraLeone 87 non-null     float64       
 13  Deaths_Nigeria     38 non-null     float64       
 14  Deaths_Senegal     22 non-null     float64       
 15  Deaths_UnitedStates 18 non-null    float64       
 16  Deaths_Spain       16 non-null     float64       
 17  Deaths_Mali        12 non-null     float64       
dtypes: datetime64[ns](1), float64(16), int64(1)
memory usage: 17.3 KB
None

d = pd.to_datetime('2021-12-14')
print(d)

2021-12-14 00:00:00

print(type(d))

<class 'pandas._libs.tslib.timestamps.Timestamp'>

ebola['date_dt'] = pd.to_datetime(ebola['Date'])

print(ebola[['Date', 'date_dt']])

| | Date | date_dt |
|---|---|---|
| 0 | 2015-01-05 | 2015-01-05 |
| 1 | 2015-01-04 | 2015-01-04 |
| 2 | 2015-01-03 | 2015-01-03 |
| 3 | 2015-01-02 | 2015-01-02 |
| 4 | 2014-12-31 | 2014-12-31 |
| ... | ... | ... |
| 117 | 2014-03-27 | 2014-03-27 |
| 118 | 2014-03-26 | 2014-03-26 |
| 119 | 2014-03-25 | 2014-03-25 |
| 120 | 2014-03-24 | 2014-03-24 |
| 121 | 2014-03-22 | 2014-03-22 |

[122 rows x 2 columns]

ebola['year'] = ebola['date_dt'].dt.year
print(ebola[['Date', 'date_dt', 'year']])

| | Date | date_dt | year |
|---|---|---|---|
| 0 | 2015-01-05 | 2015-01-05 | 2015 |
| 1 | 2015-01-04 | 2015-01-04 | 2015 |
| 2 | 2015-01-03 | 2015-01-03 | 2015 |
| 3 | 2015-01-02 | 2015-01-02 | 2015 |
| 4 | 2014-12-31 | 2014-12-31 | 2014 |
| ... | ... | ... | ... |
| 117 | 2014-03-27 | 2014-03-27 | 2014 |
| 118 | 2014-03-26 | 2014-03-26 | 2014 |
| 119 | 2014-03-25 | 2014-03-25 | 2014 |
| 120 | 2014-03-24 | 2014-03-24 | 2014 |
| 121 | 2014-03-22 | 2014-03-22 | 2014 |

[122 行 x 3 列]

ebola = ebola.assign(
    month=ebola["date_dt"].dt.month,
    day=ebola["date_dt"].dt.day
)

print(ebola[['Date', 'date_dt', 'year', 'month', 'day']])

| | Date | date_dt | year | month | day |
|---|---|---|---|---|---|
| 0 | 2015-01-05 | 2015-01-05 | 2015 | 1 | 5 |
| 1 | 2015-01-04 | 2015-01-04 | 2015 | 1 | 4 |
| 2 | 2015-01-03 | 2015-01-03 | 2015 | 1 | 3 |
| 3 | 2015-01-02 | 2015-01-02 | 2015 | 1 | 2 |
| 4 | 2014-12-31 | 2014-12-31 | 2014 | 12 | 31 |
| ... | ... | ... | ... | ... | ... |
| 117 | 2014-03-27 | 2014-03-27 | 2014 | 3 | 27 |
| 118 | 2014-03-26 | 2014-03-26 | 2014 | 3 | 26 |
| 119 | 2014-03-25 | 2014-03-25 | 2014 | 3 | 25 |
| 120 | 2014-03-24 | 2014-03-24 | 2014 | 3 | 24 |
| 121 | 2014-03-22 | 2014-03-22 | 2014 | 3 | 22 |

[122 行 x 5 列]

print(ebola.info())

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 22 columns):
 #   Column            Non-Null Count  Dtype         
---  ------            --------------  -----         
 0   Date              122 non-null    datetime64[ns]
 1   Day               122 non-null    int64         
 2   Cases_Guinea      93 non-null     float64       
 3   Cases_Liberia     83 non-null     float64       
 4   Cases_SierraLeone 87 non-null     float64       
 5   Cases_Nigeria     38 non-null     float64       
 6   Cases_Senegal     25 non-null     float64       
 7   Cases_UnitedStates 18 non-null    float64       
 8   Cases_Spain       16 non-null     float64       
 9   Cases_Mali        12 non-null     float64       
 10  Deaths_Guinea     92 non-null     float64       
 11  Deaths_Liberia    81 non-null     float64       
 12  Deaths_SierraLeone 87 non-null    float64       
 13  Deaths_Nigeria    38 non-null     float64       
 14  Deaths_Senegal    22 non-null     float64       
```

print(ebola.iloc[-5:, :5])

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|---|
| 117 | 2014-03-27 | 5 | 103.0 | 8.0 | 6.0 |
| 118 | 2014-03-26 | 4 | 86.0 | NaN | NaN |
| 119 | 2014-03-25 | 3 | 86.0 | NaN | NaN |
| 120 | 2014-03-24 | 2 | 86.0 | NaN | NaN |
| 121 | 2014-03-22 | 0 | 49.0 | NaN | NaN |

ebola['outbreak_d'] = ebola['date_dt'] - ebola['date_dt'].min()

print(ebola[['Date', 'Day', 'outbreak_d']])

```
          Date  Day outbreak_d
0  2015-01-05  289   289 days
1  2015-01-04  288   288 days
2  2015-01-03  287   287 days
3  2015-01-02  286   286 days
4  2014-12-31  284   284 days
..         ...  ...        ...
117 2014-03-27    5     5 days
118 2014-03-26    4     4 days
119 2014-03-25    3     3 days
120 2014-03-24    2     2 days
121 2014-03-22    0     0 days

[122 行 x 3 列]
```

print(ebola.info())

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 23 columns):
 #   Column            Non-Null Count  Dtype              
---  ------            --------------  -----              
 0   Date              122 non-null    datetime64[ns]     
 1   Day               122 non-null    int64              
 2   Cases_Guinea      93 non-null     float64            
 3   Cases_Liberia     83 non-null     float64            
 4   Cases_SierraLeone 87 non-null     float64            
 5   Cases_Nigeria     38 non-null     float64            
 6   Cases_Senegal     25 non-null     float64            
 7   Cases_UnitedStates 18 non-null    float64            
 8   Cases_Spain       16 non-null     float64            
 9   Cases_Mali        12 non-null     float64            
 10  Deaths_Guinea     92 non-null     float64            
 11  Deaths_Liberia    81 non-null     float64            
 12  Deaths_SierraLeone 87 non-null    float64            
 13  Deaths_Nigeria    38 non-null     float64            
 14  Deaths_Senegal    22 non-null     float64            
 15  Deaths_UnitedStates 18 non-null   float64            
 16  Deaths_Spain      16 non-null     float64            
 17  Deaths_Mali       12 non-null     float64            
 18  date_dt           122 non-null    datetime64[ns]     
 19  year              122 non-null    int64              
 20  month             122 non-null    int64              
 21  day               122 non-null    int64              
 22  outbreak_d        122 non-null    timedelta64[ns]    
dtypes: datetime64[ns](2), float64(16), int64(4), timedelta64[ns](1)
memory usage: 22.0 KB
None
```

banks = pd.read_csv('data/banklist.csv')
print(banks.head())

| Bank Name | City | ST | CERT | Acquiring Institution | Closing Date | Updated Date |
|---|---|---|---|---|---|---|
| Fayette County Bank | Saint Elmo | IL | 1802 | United Fidelity Bank, fsb | 26-May-17 | 26-Jul-17 |
| Guaranty Bank, (d/b/a BestBank in Georgia & Mi... | Milwaukee | WI | 30003 | First-Citizens Bank & Trust Company | 5-May-17 | 26-Jul-17 |
| First NBC Bank | New Orleans | LA | 58302 | Whitney Bank | 28-Apr-17 | 26-Jul-17 |
| Proficio Bank | Cottonwood Heights | UT | 35495 | Cache Valley Bank | 3-Mar-17 | 18-May-17 |
| Seaway Bank and Trust Company | Chicago | IL | 19328 | State Bank of Texas | 27-Jan-17 | 18-May-17 |

banks = pd.read_csv(
    "data/banklist.csv", parse_dates=["Closing Date", "Updated Date"]
)

print(banks.info())

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 553 entries, 0 to 552
Data columns (total 7 columns):
 #   Column              Non-Null Count  Dtype         
---  ------              --------------  -----         
 0   Bank Name           553 non-null    object        
 1   City                553 non-null    object        
 2   ST                  553 non-null    object        
 3   CERT                553 non-null    int64         
 4   Acquiring Institution 553 non-null  object        
 5   Closing Date        553 non-null    datetime64[ns]
 6   Updated Date        553 non-null    datetime64[ns]
dtypes: datetime64[ns](2), int64(1), object(4)
memory usage: 30.4+ KB
None
```

banks = banks.assign(
    closing_quarter=banks['Closing Date'].dt.quarter,
    closing_year=banks['Closing Date'].dt.year
)

closing_year = banks.groupby(['closing_year']).size()

closing_year_q = (
    banks
    .groupby(['closing_year', 'closing_quarter'])
    .size()
)

import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax = closing_year.plot()
plt.show()

fig, ax = plt.subplots()
ax = closing_year_q.plot()
plt.show()

# 我们可以安装并使用 pandas_datareader
# 从互联网获取数据
import pandas_datareader.data as web

# 在这个例子中，我们获取特斯拉的股票信息
tesla = web.DataReader('TSLA', 'yahoo')

print(tesla)

| Date | High | Low | Open | Close | Volume | Adj Close |
|---|---|---|---|---|---|---|
| 2017-09-05 | 23.699333 | 23.059334 | 23.586666 | 23.306000 | 57526500.0 | 23.306000 |
| 2017-09-06 | 23.398666 | 22.770666 | 23.299999 | 22.968666 | 61371000.0 | 22.968666 |
| 2017-09-07 | 23.498667 | 22.896667 | 23.065332 | 23.374001 | 63588000.0 | 23.374001 |
| 2017-09-08 | 23.318666 | 22.820000 | 23.266001 | 22.893333 | 48952500.0 | 22.893333 |
| 2017-09-11 | 24.247334 | 23.333332 | 23.423332 | 24.246000 | ... | ... |
| ... | ... | ... | ... | ... | ... | ... |
| 2022-08-25 | 302.959991 | 291.600006 | 302.359985 | 296.070007 | ... | ... |
| 2022-08-26 | 302.000000 | 287.470001 | 297.429993 | 288.089996 | ... | ... |
| 2022-08-29 | 287.739990 | 280.700012 | 282.829987 | 284.820007 | ... | ... |
| 2022-08-30 | 288.480011 | 272.649994 | 287.869995 | 277.700012 | ... | ... |
| 2022-08-31 | 281.250000 | 271.809998 | 280.619995 | 275.609985 | ... | ... |

# 股票数据已保存
# 因此我们不再需要依赖互联网
# 相反，我们可以将相同的数据集作为文件加载
tesla = pd.read_csv(
    'data/tesla_stock_yahoo.csv', parse_dates=["Date"]
)

print(tesla)

```
         Date        Open        High         Low       Close  \n0  2010-06-29   19.000000   25.000000   17.540001   23.889999   
1  2010-06-30   25.790001   30.420000   23.299999   23.830000   
2  2010-07-01   25.000000   25.920000   20.270000   21.959999   
3  2010-07-02   23.000000   23.100000   18.709999   19.200001   
4  2010-07-06   20.000000   20.000000   15.830000   16.110001   
...        ...         ...         ...         ...        ...   
1786 2017-08-02  318.940002  327.119995  311.220001  325.890015   
1787 2017-08-03  345.329987  350.000000  343.149994  347.089996   
1788 2017-08-04  347.000000  357.269989  343.299988  356.910004   
1789 2017-08-07  357.350006  359.480011  352.750000  355.170013   
1790 2017-08-08  357.529999  368.579987  357.399994  365.220001   

      Adj Close     Volume  
0     23.889999   18766300  
1     23.830000   17187100  
2     21.959999    8218800  
3     19.200001    5139800  
4     16.110001    6866900
```

```
...
1786  325.890015  13091500
1787  347.089996  13535000
1788  356.910004   9198400
1789  355.170013   6276900
1790  365.220001   7449837

[1791 rows x 7 columns]
```

```
print(
    tesla.loc[
        (tesla.Date.dt.year == 2010) & (tesla.Date.dt.month == 6)
    ]
)
```

```
        Date       Open   High        Low      Close  Adj Close  \n0 2010-06-29  19.000000  25.00  17.540001  23.889999  23.889999   
1 2010-06-30  25.790001  30.42  23.299999  23.830000  23.830000   

      Volume  
0  18766300  
1  17187100
```

```
tesla.index = tesla['Date']
print(tesla.index)
```

```
DatetimeIndex(['2010-06-29', '2010-06-30', '2010-07-01',
               '2010-07-02', '2010-07-06', '2010-07-07',
               '2010-07-08', '2010-07-09', '2010-07-12',
               '2010-07-13',
               ...
               '2017-07-26', '2017-07-27', '2017-07-28',
               '2017-07-31', '2017-08-01', '2017-08-02',
               '2017-08-03', '2017-08-04', '2017-08-07',
               '2017-08-08'],
              dtype='datetime64[ns]', name='Date', length=1791, freq=None)
```

```
print(tesla['2015'])
```

| 日期 | 开盘价 | 最高价 | 最低价 | 收盘价 | 调整后收盘价 | 成交量 |
|---|---|---|---|---|---|---|
| 2015-01-02 | 222.869995 | 223.250000 | 213.259995 | 219.309998 | 219.309998 | 4764400 |
| 2015-01-05 | 214.550003 | 216.500000 | 207.160004 | 210.089996 | 210.089996 | 5368500 |
| 2015-01-06 | 210.059998 | 214.199997 | 204.210007 | 211.279999 | 211.279999 | 6261900 |
| 2015-01-07 | 213.350006 | 214.779999 | 209.779999 | 210.949997 | 210.949997 | 2968400 |
| 2015-01-08 | 212.809998 | 213.800003 | 210.009995 | 210.619995 | 210.619995 | 3442500 |
| ... | ... | ... | ... | ... | ... | ... |
| 2015-12-24 | 230.559998 | 231.880005 | 228.279999 | 230.570007 | 230.570007 | 708000 |
| 2015-12-28 | 231.490005 | 231.979996 | 225.539993 | 228.949997 | 228.949997 | 1901300 |
| 2015-12-29 | 230.059998 | 237.720001 | 229.550003 | 237.190002 | 237.190002 | 2406300 |
| 2015-12-30 | 236.600006 | 243.630005 | 235.669998 | 238.089996 | 238.089996 | 3697900 |
| 2015-12-31 | 238.509995 | 243.449997 | 238.369995 | 240.009995 | 240.009995 | 2683200 |

[252 rows x 7 columns]

```
print(tesla.loc['2015'])
```

```
print(tesla['2010-06'])
```

| 日期 | 开盘价 | 最高价 | 最低价 | 收盘价 | 调整后收盘价 | 成交量 |
|---|---|---|---|---|---|---|
| 2010-06-29 | 19.000000 | 25.00 | 17.540001 | 23.889999 | 23.889999 | 18766300 |
| 2010-06-30 | 25.790001 | 30.42 | 23.299999 | 23.830000 | 23.830000 | 17187100 |

```
print(tesla.loc['2010-06'])
```

```
tesla['ref_date'] = tesla['Date'] - tesla['Date'].min()
```

```
tesla.index = tesla['ref_date']
```

```
print(tesla)
```

| 参考日期 | 日期 | 开盘价 | 最高价 | 最低价 | 收盘价 | 调整后收盘价 | 成交量 |
|---|---|---|---|---|---|---|---|
| 0 days | 2010-06-29 | 19.000000 | 25.000000 | 17.540001 | 23.889999 | 23.889999 | 18766300 |
| 1 days | 2010-06-30 | 25.790001 | 30.420000 | 23.299999 | 23.830000 | 23.830000 | 17187100 |
| 2 days | 2010-07-01 | 25.000000 | 25.920000 | 20.270000 | 21.959999 | 21.959999 | 8218800 |
| 3 days | 2010-07-02 | 23.000000 | 23.100000 | 18.709999 | 19.200001 | 19.200001 | 5139800 |
| 7 days | 2010-07-06 | 20.000000 | 20.000000 | 15.830000 | 16.110001 | 16.110001 | 6866900 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 2591 days | 2017-08-02 | 318.940002 | 327.119995 | 311.220001 | 325.890015 | 325.890015 | 13091500 |
| 2592 days | 2017-08-03 | 345.329987 | 350.000000 | 343.149994 | 347.089996 | 347.089996 | 13535000 |
| 2593 days | 2017-08-04 | 347.000000 | 357.269989 | 343.299988 | 356.910004 | 356.910004 | 9198400 |
| 2596 days | 2017-08-07 | 357.350006 | 359.480011 | 352.750000 | 355.170013 | 355.170013 | 6276900 |
| 2597 days | 2017-08-08 | 357.529999 | 368.579987 | 357.399994 | 365.220001 | 365.220001 | 7449837 |

[1791 rows x 8 columns]

```
print(tesla['0 day': '10 day'])
```

| 参考日期 | 日期 | 开盘价 | 最高价 | 最低价 | 收盘价 | 调整后收盘价 | 成交量 |
|---|---|---|---|---|---|---|---|
| 0 days | 2010-06-29 | 19.000000 | 25.000000 | 17.540001 | 23.889999 | 23.889999 | 18766300 |
| 1 days | 2010-06-30 | 25.790001 | 30.420000 | 23.299999 | 23.830000 | 23.830000 | 17187100 |
| 2 days | 2010-07-01 | 25.000000 | 25.920000 | 20.270000 | 21.959999 | 21.959999 | 8218800 |
| 3 days | 2010-07-02 | 23.000000 | 23.100000 | 18.709999 | 19.200001 | 19.200001 | 5139800 |
| 7 days | 2010-07-06 | 20.000000 | 20.000000 | 15.830000 | 16.110001 | 16.110001 | 6866900 |
| 8 days | 2010-07-07 | 16.400000 | 16.629999 | 14.980000 | 15.800000 | 15.800000 | 6921700 |
| 9 days | 2010-07-08 | 16.139999 | 17.520000 | 15.570000 | 17.459999 | 17.459999 | 7711400 |
| 10 days | 2010-07-09 | 17.580000 | 17.900000 | 16.549999 | 17.400000 | 17.400000 | 4050600 |

```
ebola = pd.read_csv(
    'data/country_timeseries.csv', parse_dates=["Date"]
)
```

```
print(ebola.iloc[:, :5])
```

| | 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|---|
| 0 | 2015-01-05 | 289 | 2776.0 | NaN | 10030.0 |
| 1 | 2015-01-04 | 288 | 2775.0 | NaN | 9780.0 |
| 2 | 2015-01-03 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 2015-01-02 | 286 | NaN | 8157.0 | NaN |
| 4 | 2014-12-31 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... | ... |
| 117 | 2014-03-27 | 5 | 103.0 | 8.0 | 6.0 |
| 118 | 2014-03-26 | 4 | 86.0 | NaN | NaN |
| 119 | 2014-03-25 | 3 | 86.0 | NaN | NaN |
| 120 | 2014-03-24 | 2 | 86.0 | NaN | NaN |
| 121 | 2014-03-22 | 0 | 49.0 | NaN | NaN |

[122 rows x 5 columns]

```
head_range = pd.date_range(start='2014-12-31', end='2015-01-05')
print(head_range)
```

```
DatetimeIndex(['2014-12-31', '2015-01-01', '2015-01-02',
               '2015-01-03', '2015-01-04', '2015-01-05'],
              dtype='datetime64[ns]', freq='D')
```

```
ebola_5.index = ebola_5['Date']
```

```
ebola_5 = ebola_5.reindex(head_range)
```

```
print(ebola_5.iloc[:, :5])
```

| | 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|---|
| 2014-12-31 | 2014-12-31 | 284.0 | 2730.0 | 8115.0 | 9633.0 |
| 2015-01-01 | NaT | NaN | NaN | NaN | NaN |
| 2015-01-02 | 2015-01-02 | 286.0 | NaN | 8157.0 | NaN |
| 2015-01-03 | 2015-01-03 | 287.0 | 2769.0 | 8166.0 | 9722.0 |
| 2015-01-04 | 2015-01-04 | 288.0 | 2775.0 | NaN | 9780.0 |
| 2015-01-05 | 2015-01-05 | 289.0 | 2776.0 | NaN | 10030.0 |

Cases_SierraLeone
2014-12-31 9633.0
2015-01-01 NaN
2015-01-02 NaN
2015-01-03 9722.0
2015-01-04 9780.0
2015-01-05 10030.0

```python
# 2022年1月1日所在周的工作日
print(pd.date_range('2022-01-01', '2022-01-07', freq='B'))
```

DatetimeIndex(['2022-01-03', '2022-01-04', '2022-01-05',
               '2022-01-06', '2022-01-07'],
              dtype='datetime64[ns]', freq='B')

```python
# 2022年1月1日所在周的每隔一个工作日
print(pd.date_range('2022-01-01', '2017-01-07', freq='2B'))
```

DatetimeIndex([], dtype='datetime64[ns]', freq='2B')

```python
print(pd.date_range('2022-01-01', '2022-12-31', freq='WOM-1THU'))
```

DatetimeIndex(['2022-01-06', '2022-02-03', '2022-03-03',
               '2022-04-07', '2022-05-05', '2022-06-02',
               '2022-07-07', '2022-08-04', '2022-09-01',
               '2022-10-06', '2022-11-03', '2022-12-01'],
              dtype='datetime64[ns]', freq='WOM-1THU')

```python
print(pd.date_range('2022-01-01', '2022-12-31', freq='WOM-3FRI'))
```

DatetimeIndex(['2022-01-21', '2022-02-18', '2022-03-18',
               '2022-04-15', '2022-05-20', '2022-06-17',
               '2022-07-15', '2022-08-19', '2022-09-16',
               '2022-10-21', '2022-11-18', '2022-12-16'],
              dtype='datetime64[ns]', freq='WOM-3FRI')

```python
import matplotlib.pyplot as plt

ebola.index = ebola['Date']
```

```python
fig, ax = plt.subplots()
ax = ebola.plot(ax=ax)
ax.legend(fontsize=7, loc=2, borderaxespad=0.0)
plt.show()
```

```python
ebola_sub = ebola[['Day', 'Cases_Guinea', 'Cases_Liberia']]
print(ebola_sub.tail(10))
```

| Date | Day | Cases_Guinea | Cases_Liberia |
| :--- | :--- | :--- | :--- |
| 2014-04-04 | 13 | 143.0 | 18.0 |
| 2014-04-01 | 10 | 127.0 | 8.0 |
| 2014-03-31 | 9 | 122.0 | 8.0 |
| 2014-03-29 | 7 | 112.0 | 7.0 |
| 2014-03-28 | 6 | 112.0 | 3.0 |
| 2014-03-27 | 5 | 103.0 | 8.0 |
| 2014-03-26 | 4 | 86.0 | NaN |
| 2014-03-25 | 3 | 86.0 | NaN |
| 2014-03-24 | 2 | 86.0 | NaN |
| 2014-03-22 | 0 | 49.0 | NaN |

```python
ebola = pd.read_csv(
    "data/country_timeseries.csv",
    index_col="Date",
    parse_dates=["Date"],
)

print(ebola.iloc[:, :4])
```

| Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|
| 2015-01-05 | 289 | 2776.0 | NaN | 10030.0 |
| 2015-01-04 | 288 | 2775.0 | NaN | 9780.0 |
| 2015-01-03 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 2015-01-02 | 286 | NaN | 8157.0 | NaN |
| 2014-12-31 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... |
| 2014-03-27 | 5 | 103.0 | 8.0 | 6.0 |
| 2014-03-26 | 4 | 86.0 | NaN | NaN |
| 2014-03-25 | 3 | 86.0 | NaN | NaN |
| 2014-03-24 | 2 | 86.0 | NaN | NaN |
| 2014-03-22 | 0 | 49.0 | NaN | NaN |

[122 rows x 4 columns]

```python
new_idx = pd.date_range(ebola.index.min(), ebola.index.max())
print(new_idx)
```

DatetimeIndex(['2014-03-22', '2014-03-23', '2014-03-24',
               '2014-03-25', '2014-03-26', '2014-03-27',
               '2014-03-28', '2014-03-29', '2014-03-30',
               '2014-03-31',
               ...
               '2014-12-27', '2014-12-28', '2014-12-29',
               '2014-12-30', '2014-12-31', '2015-01-01',
               '2015-01-02', '2015-01-03', '2015-01-04',
               '2015-01-05'],
              dtype='datetime64[ns]', length=290, freq='D')

```python
new_idx = reversed(new_idx)
print(new_idx)
```

<reversed object at 0x105aedfc0>

```python
ebola = ebola.reindex(new_idx)
```

```python
print(ebola.iloc[:, :4])
```

| Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|
| 2015-01-05 | 289.0 | 2776.0 | NaN | 10030.0 |
| 2015-01-04 | 288.0 | 2775.0 | NaN | 9780.0 |
| 2015-01-03 | 287.0 | 2769.0 | 8166.0 | 9722.0 |
| 2015-01-02 | 286.0 | NaN | 8157.0 | NaN |
| 2015-01-01 | NaN | NaN | NaN | NaN |
| ... | ... | ... | ... | ... |
| 2014-03-26 | 4.0 | 86.0 | NaN | NaN |
| 2014-03-25 | 3.0 | 86.0 | NaN | NaN |
| 2014-03-24 | 2.0 | 86.0 | NaN | NaN |
| 2014-03-23 | NaN | NaN | NaN | NaN |
| 2014-03-22 | 0.0 | 49.0 | NaN | NaN |

[290 rows x 4 columns]

```python
last_valid = ebola.apply(pd.Series.last_valid_index)
print(last_valid)
```

Day 2014-03-22
Cases_Guinea 2014-03-22
Cases_Liberia 2014-03-27
Cases_SierraLeone 2014-03-27
Cases_Nigeria 2014-07-23
...
Deaths_Nigeria 2014-07-23
Deaths_Senegal 2014-09-07
Deaths_UnitedStates 2014-10-01
Deaths_Spain 2014-10-08
Deaths_Mali 2014-10-22
Length: 17, dtype: datetime64[ns]

```python
earliest_date = ebola.index.min()
print(earliest_date)
```

2014-03-22 00:00:00

```python
shift_values = last_valid - earliest_date
print(shift_values)
```

Day                     0 days
Cases_Guinea            0 days
Cases_Liberia           5 days
Cases_SierraLeone       5 days
Cases_Nigeria         123 days
...
Deaths_Nigeria        123 days
Deaths_Senegal        169 days
Deaths_UnitedStates   193 days
Deaths_Spain          200 days
Deaths_Mali           214 days
Length: 17, dtype: timedelta64[ns]

```python
ebola_dict = {}

for idx, col in enumerate(ebola):
    d = shift_values[idx].days
    shifted = ebola[col].shift(d)
    ebola_dict[col] = shifted

#print(ebola_dict)
```

```python
ebola_shift = pd.DataFrame(ebola_dict)
```

```python
print(ebola_shift.tail())
```

| Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|
| 2014-03-26 | 4.0 | 86.0 | 8.0 | 2.0 |
| 2014-03-25 | 3.0 | 86.0 | NaN | NaN |
| 2014-03-24 | 2.0 | 86.0 | 7.0 | NaN |
| 2014-03-23 | NaN | NaN | 3.0 | 2.0 |
| 2014-03-22 | 0.0 | 49.0 | 8.0 | 6.0 |

| Date | Cases_Nigeria | Cases_Senegal | Cases_UnitedStates |
|---|---|---|---|
| 2014-03-26 | 1.0 | NaN | 1.0 |
| 2014-03-25 | NaN | NaN | NaN |
| 2014-03-24 | NaN | NaN | NaN |
| 2014-03-23 | NaN | NaN | NaN |
| 2014-03-22 | 0.0 | 1.0 | 1.0 |

| Date | Cases_Spain | Cases_Mali | Deaths_Guinea | Deaths_Liberia |
|---|---|---|---|---|
| 2014-03-26 | 1.0 | NaN | 62.0 | 4.0 |
| 2014-03-25 | NaN | NaN | 60.0 | NaN |
| 2014-03-24 | NaN | NaN | 59.0 | 2.0 |
| 2014-03-23 | NaN | NaN | NaN | 3.0 |
| 2014-03-22 | 1.0 | 1.0 | 29.0 | 6.0 |

| Date | Deaths_SierraLeone | Deaths_Nigeria | Deaths_Senegal |
|---|---|---|---|
| 2014-03-26 | 2.0 | 1.0 | NaN |
| 2014-03-25 | NaN | NaN | NaN |
| 2014-03-24 | NaN | NaN | NaN |
| 2014-03-23 | 2.0 | NaN | NaN |
| 2014-03-22 | 5.0 | 0.0 | 0.0 |

| Date | Deaths_UnitedStates | Deaths_Spain | Deaths_Mali |
|---|---|---|---|
| 2014-03-26 | 0.0 | 1.0 | NaN |
| 2014-03-25 | NaN | NaN | NaN |
| 2014-03-24 | NaN | NaN | NaN |
| 2014-03-23 | NaN | NaN | NaN |
| 2014-03-22 | 0.0 | 1.0 | 1.0 |

```python
ebola_shift.index = ebola_shift['Day']
ebola_shift = ebola_shift.drop(['Day'], axis="columns")
```

```python
print(ebola_shift.tail())
```

| Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone | Cases_Nigeria |
|---|---|---|---|---|
| 4.0 | 86.0 | 8.0 | 2.0 | 1.0 |
| 3.0 | 86.0 | NaN | NaN | NaN |
| 2.0 | 86.0 | 7.0 | NaN | NaN |
| NaN | NaN | 3.0 | 2.0 | NaN |
| 0.0 | 49.0 | 8.0 | 6.0 | 0.0 |

| Day | Cases_Senegal | Cases_UnitedStates | Cases_Spain | Cases_Mali |
|---|---|---|---|---|
| 4.0 | NaN | 1.0 | 1.0 | NaN |
| 3.0 | NaN | NaN | NaN | NaN |
| 2.0 | NaN | NaN | NaN | NaN |
| NaN | NaN | NaN | NaN | NaN |
| 0.0 | 1.0 | 1.0 | 1.0 | 1.0 |

| Day | Deaths_Guinea | Deaths_Liberia | Deaths_SierraLeone |
|---|---|---|---|
| 4.0 | 62.0 | 4.0 | 2.0 |
| 3.0 | 60.0 | NaN | NaN |
| 2.0 | 59.0 | 2.0 | NaN |
| NaN | NaN | 3.0 | 2.0 |
| 0.0 | 29.0 | 6.0 | 5.0 |

| Day | Deaths_Nigeria | Deaths_Senegal | Deaths_UnitedStates |
|---|---|---|---|
| 4.0 | 1.0 | NaN | 0.0 |
| 3.0 | NaN | NaN | NaN |
| 2.0 | NaN | NaN | NaN |
| NaN | NaN | NaN | NaN |
| 0.0 | 0.0 | 0.0 | 0.0 |

| Day | Deaths_Spain | Deaths_Mali |
|---|---|---|
| 4.0 | 1.0 | NaN |
| 3.0 | NaN | NaN |
| 2.0 | NaN | NaN |
| NaN | NaN | NaN |
| 0.0 | 1.0 | 1.0 |

```python
# 将每日数值降采样为月度数值
# 由于我们有多个值，需要对结果进行聚合
# 这里我们将使用平均值
```

```python
down = ebola.resample('M').mean()
```

print(down.iloc[:, :5])

| 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|
| 2014-03-31 | 4.500000 | 94.500000 | 6.500000 | 3.333333 |
| 2014-04-30 | 24.333333 | 177.818182 | 24.555556 | 2.200000 |
| 2014-05-31 | 51.888889 | 248.777778 | 12.555556 | 7.333333 |
| 2014-06-30 | 84.636364 | 373.428571 | 35.500000 | 125.571429 |
| 2014-07-31 | 115.700000 | 423.000000 | 212.300000 | 420.500000 |
| ... | ... | ... | ... | ... |
| 2014-09-30 | 177.500000 | 967.888889 | 2815.625000 | 1726.000000 |
| 2014-10-31 | 207.470588 | 1500.444444 | 4758.750000 | 3668.111111 |
| 2014-11-30 | 237.214286 | 1950.500000 | 7039.000000 | 5843.625000 |
| 2014-12-31 | 271.181818 | 2579.625000 | 7902.571429 | 8985.875000 |
| 2015-01-31 | 287.500000 | 2773.333333 | 8161.500000 | 9844.000000 |

| 日期 | 尼日利亚病例数 |
|---|---|
| 2014-03-31 | NaN |
| 2014-04-30 | NaN |
| 2014-05-31 | NaN |
| 2014-06-30 | NaN |
| 2014-07-31 | 1.333333 |
| ... | ... |
| 2014-09-30 | 20.714286 |
| 2014-10-31 | 20.000000 |
| 2014-11-30 | 20.000000 |
| 2014-12-31 | 20.000000 |
| 2015-01-31 | NaN |

[11 行 x 5 列]

```python
# here we will upsample our downsampled value
# notice how missing dates are populated,
# but they are filled in with missing values
up = down.resample('D').mean()
print(up.iloc[:, :5])
```

| 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|
| 2014-03-31 | 4.5 | 94.500000 | 6.5 | 3.333333 |
| 2014-04-01 | NaN | NaN | NaN | NaN |
| 2014-04-02 | NaN | NaN | NaN | NaN |
| 2014-04-03 | NaN | NaN | NaN | NaN |
| 2014-04-04 | NaN | NaN | NaN | NaN |
| ... | ... | ... | ... | ... |
| 2015-01-27 | NaN | NaN | NaN | NaN |
| 2015-01-28 | NaN | NaN | NaN | NaN |
| 2015-01-29 | NaN | NaN | NaN | NaN |
| 2015-01-30 | NaN | NaN | NaN | NaN |
| 2015-01-31 | 287.5 | 2773.333333 | 8161.5 | 9844.000000 |

| 日期 | 尼日利亚病例数 |
|---|---|
| 2014-03-31 | NaN |
| 2014-04-01 | NaN |
| 2014-04-02 | NaN |
| 2014-04-03 | NaN |
| 2014-04-04 | NaN |
| ... | ... |
| 2015-01-27 | NaN |
| 2015-01-28 | NaN |
| 2015-01-29 | NaN |
| 2015-01-30 | NaN |
| 2015-01-31 | NaN |

[307 行 x 5 列]

```python
print(len(pytz.all_timezones))
```

594

```python
import re
regex = re.compile(r'^US')
selected_files = filter(regex.search, pytz.common_timezones)
print(list(selected_files))
```

['US/Alaska', 'US/Arizona', 'US/Central', 'US/Eastern', 'US/Hawaii', 'US/Mountain', 'US/Pacific']

```python
# 7AM Eastern
depart = pd.Timestamp('2017-08-29 07:00', tz='US/Eastern')
print(depart)
```

2017-08-29 07:00:00-04:00

```python
arrive = pd.Timestamp('2017-08-29 09:57')
print(arrive)
```

2017-08-29 09:57:00

```python
arrive = arrive.tz_localize('US/Pacific')
print(arrive)
```

2017-08-29 09:57:00-07:00

```python
print(arrive.tz_convert('US/Eastern'))
```

2017-08-29 12:57:00-04:00

```python
import pandas as pd
import seaborn as sns

tips = sns.load_dataset('tips')
print(tips)
```

| | 总账单 | 小费 | 性别 | 是否吸烟 | 星期 | 时段 | 人数 |
|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | 女性 | 否 | 周日 | 晚餐 | 2 |
| 1 | 10.34 | 1.66 | 男性 | 否 | 周日 | 晚餐 | 3 |
| 2 | 21.01 | 3.50 | 男性 | 否 | 周日 | 晚餐 | 3 |
| 3 | 23.68 | 3.31 | 男性 | 否 | 周日 | 晚餐 | 2 |
| 4 | 24.59 | 3.61 | 女性 | 否 | 周日 | 晚餐 | 4 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 239 | 29.03 | 5.92 | 男性 | 否 | 周六 | 晚餐 | 3 |
| 240 | 27.18 | 2.00 | 女性 | 是 | 周六 | 晚餐 | 2 |
| 241 | 22.67 | 2.00 | 男性 | 是 | 周六 | 晚餐 | 2 |
| 242 | 17.82 | 1.75 | 男性 | 否 | 周六 | 晚餐 | 2 |
| 243 | 18.78 | 3.00 | 女性 | 否 | 周四 | 晚餐 | 2 |

[244 行 x 7 列]

```python
import statsmodels.formula.api as smf

model = smf.ols(formula='tip ~ total_bill', data=tips)

results = model.fit()
```

```python
print(results.summary())
```

# OLS 回归结果

```
==============================================================================
Dep. Variable:                    tip   R-squared:                       0.457
Model:                            OLS   Adj. R-squared:                  0.454
Method:                 Least Squares   F-statistic:                     203.4
Date:                Thu, 01 Sep 2022   Prob (F-statistic):           6.69e-34
Time:                        01:55:45   Log-Likelihood:                -350.54
No. Observations:                 244   AIC:                             705.1
Df Residuals:                     242   BIC:                             712.1
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.9203      0.160      5.761      0.000       0.606       1.235
total_bill     0.1050      0.007     14.260      0.000       0.091       0.120
==============================================================================
Omnibus:                       20.185   Durbin-Watson:                   2.151
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               37.750
Skew:                           0.443   Prob(JB):                     6.35e-09
Kurtosis:                       4.711   Cond. No.                         53.0
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.
```

```python
print(results.params)
```

```
Intercept     0.920270
total_bill    0.105025
dtype: float64
```

```python
print(results.conf_int())
```

| | 0 | 1 |
|---|---|---|
| Intercept | 0.605622 | 1.234918 |
| total_bill | 0.090517 | 0.119532 |

```python
from sklearn import linear_model
```

```python
# create our LinearRegression object
lr = linear_model.LinearRegression()
```

```python
# note it is an uppercase X
# and a lowercase y
# this will fail because our X has only 1 variable
predicted = lr.fit(X=tips['total_bill'], y=tips['tip'])
```

ValueError: Expected 2D array, got 1D array instead:
array=[16.99 10.34 21.01 23.68 24.59 25.29 8.77 26.88 15.04 14.78 10.27 35.26 15.42 18.43 14.83 21.58 10.33 16.29 16.97 20.65 17.92 20.29 15.77 39.42 19.82 17.81 13.37 12.69 21.7 19.65 9.55 18.35 15.06 20.69 17.78 24.06 16.31 16.93 18.69 31.27 16.04 17.46 13.94 9.68 30.4 18.29 22.23 32.4 28.55 18.04 12.54 10.29 34.81 9.94 25.56 19.49 38.01 26.41 11.24 48.27 20.29 13.81 11.02 18.29 17.59 20.08 16.45 3.07 20.23 15.01 12.02 17.07 26.86 25.28 14.73 10.51 17.92 27.2 22.76 17.29 19.44 16.66 10.07 32.68 15.98 34.83 13.03 18.28 24.71 21.16 28.97 22.49 5.75 16.32 22.75 40.17 27.28 12.03 21.01 12.46 11.35 15.38 44.3 22.42 20.92 15.36 20.49 25.21 18.24 14.31 14. 7.25 38.07 23.95 25.71 17.31 29.93 10.65 12.43 24.08 11.69 13.42 14.26 15.95 12.48 29.8 8.52 14.52 11.38 22.82 19.08 20.27 11.17 12.26 18.26 8.51 10.33 14.15 16. 13.16 17.47 34.3 41.19 27.05 16.43 8.35 18.64 11.87 9.78 7.51 14.07 13.13 17.26 24.55 19.77 29.85 48.17 25. 13.39 16.49 21.5 12.66 16.21 13.81 17.51 24.52 20.76 31.71 10.59 10.63 50.81 15.81 7.25 31.85 16.82 32.9 17.89 14.48 9.6 34.63 34.65 23.33 45.35 23.17 40.55 20.69 20.9 30.46 18.15 23.1 15.69 19.81 28.44 15.48 16.58 7.56 10.34 43.11 13. 13.51 18.71 12.74 13. 16.4 20.53 16.47 26.59 38.73 24.27 12.76 30.06 25.89 48.33 13.27 28.17 12.9 28.15 11.59 7.74 30.14 12.16 13.42 8.58 15.98 13.42 16.27 10.09 20.45 13.28 22.12 24.01 15.69 11.61 10.77 15.53 10.07 12.6 32.83 35.83 29.03 27.18 22.67 17.82 18.78].
Reshape your data either using array.reshape(-1, 1) if your data has a single feature or array.reshape(1, -1) if it contains a single sample.

```python
# this will fail
predicted = lr.fit(
    X=tips["total_bill"].reshape(-1, 1), y=tips["tip"]
)
```

AttributeError: 'Series' object has no attribute 'reshape'

```python
# we fix the data by putting it in the correct shape for sklearn
predicted = lr.fit(
    X=tips["total_bill"].values.reshape(-1, 1), y=tips["tip"]
)
```

```python
# note the .fit() method chain at the end
model = smf.ols(formula="tip ~ total_bill + size", data=tips).fit()
```

```python
print(model.summary())
```

```
                        OLS 回归结果                        
==============================================================================
Dep. Variable:                    tip   R-squared:                       0.468
Model:                            OLS   Adj. R-squared:                  0.463
Method:                 Least Squares   F-statistic:                     105.9
Date:                Thu, 01 Sep 2022   Prob (F-statistic):           9.67e-34
Time:                        01:55:46   Log-Likelihood:                -347.99
No. Observations:                 244   AIC:                             702.0
Df Residuals:                     241   BIC:                             712.5
Df Model:                           2                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.6689      0.194      3.455      0.001       0.288       1.050
total_bill     0.0927      0.009     10.172      0.000       0.075       0.111
size           0.1926      0.085      2.258      0.025       0.025       0.361
==============================================================================
Omnibus:                       24.753   Durbin-Watson:                   2.100
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               46.169
Skew:                           0.545   Prob(JB):                     9.43e-11
Kurtosis:                       4.831   Cond. No.                         67.6
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.
```

lr = linear_model.LinearRegression()

# 由于我们正在执行多元回归
# 我们不再需要重塑我们的 X 值
predicted = lr.fit(X=tips[["total_bill", "size"]], y=tips["tip"])

print(predicted.coef_)

[0.09271334 0.19259779]

print(predicted.intercept_)

0.6689447408125035

print(tips.info())

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 244 entries, 0 to 243
Data columns (total 7 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   total_bill        244 non-null    float64
 1   tip               244 non-null    float64
 2   sex               244 non-null    category
 3   smoker            244 non-null    category
 4   day               244 non-null    category
 5   time              244 non-null    category
 6   size              244 non-null    int64
dtypes: category(4), float64(2), int64(1)
memory usage: 7.4 KB
None

print(tips.sex.unique())

['Female', 'Male']
Categories (2, object): ['Male', 'Female']

model = smf.ols(
    formula="tip ~ total_bill + size + sex + smoker + day + time",
    data=tips,
).fit()

print(model.summary())

# OLS 回归结果

| 因变量: | tip | R-squared: | 0.470 |
| 模型: | OLS | 调整后 R-squared: | 0.452 |
| 方法: | 最小二乘法 | F 统计量: | 26.06 |
| 日期: | Thu, 01 Sep 2022 | Prob (F-statistic): | 1.20e-28 |
| 时间: | 01:55:46 | 对数似然值: | -347.48 |
| 观测值数量: | 244 | AIC: | 713.0 |
| 残差自由度: | 235 | BIC: | 744.4 |
| 模型自由度: | 8 | | |
| 协方差类型: | nonrobust | | |

| | 系数 | 标准误 | t | P>|t| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| 截距 | 0.5908 | 0.256 | 2.310 | 0.022 | 0.087 | 1.095 |
| sex[T.Female] | 0.0324 | 0.142 | 0.229 | 0.819 | -0.247 | 0.311 |
| smoker[T.No] | 0.0864 | 0.147 | 0.589 | 0.556 | -0.202 | 0.375 |
| day[T.Fri] | 0.1623 | 0.393 | 0.412 | 0.680 | -0.613 | 0.937 |
| day[T.Sat] | 0.0408 | 0.471 | 0.087 | 0.931 | -0.886 | 0.968 |
| day[T.Sun] | 0.1368 | 0.472 | 0.290 | 0.772 | -0.793 | 1.066 |
| time[T.Dinner] | -0.0681 | 0.445 | -0.153 | 0.878 | -0.944 | 0.808 |
| total_bill | 0.0945 | 0.010 | 9.841 | 0.000 | 0.076 | 0.113 |
| size | 0.1760 | 0.090 | 1.966 | 0.051 | -0.000 | 0.352 |

| Omnibus: | 27.860 | Durbin-Watson: | 2.096 |
| Prob(Omnibus): | 0.000 | Jarque-Bera (JB): | 52.555 |
| 偏度: | 0.607 | Prob(JB): | 3.87e-12 |
| 峰度: | 4.923 | 条件数: | 281. |

注:
[1] 标准误假设误差的协方差矩阵被正确指定。

print(tips.day.unique())

['Sun', 'Sat', 'Thur', 'Fri']
Categories (4, object): ['Thur', 'Fri', 'Sat', 'Sun']

tips_dummy = pd.get_dummies(
    tips[["total_bill", "size", "sex", "smoker", "day", "time"]]
)

print(tips_dummy)

| | total_bill | size | sex_Male | sex_Female | smoker_Yes | smoker_No |
|---|---|---|---|---|---|---|
| 0 | 16.99 | 2 | 0 | 1 | 0 | 1 |
| 1 | 10.34 | 3 | 1 | 0 | 0 | 1 |
| 2 | 21.01 | 3 | 1 | 0 | 0 | 1 |
| 3 | 23.68 | 2 | 1 | 0 | 0 | 1 |
| 4 | 24.59 | 4 | 0 | 1 | 0 | 1 |
| ... | ... | ... | ... | ... | ... | ... |
| 239 | 29.03 | 3 | 1 | 0 | 0 | 1 |
| 240 | 27.18 | 2 | 0 | 1 | 1 | 0 |
| 241 | 22.67 | 2 | 1 | 0 | 1 | 0 |
| 242 | 17.82 | 2 | 1 | 0 | 0 | 1 |
| 243 | 18.78 | 2 | 0 | 1 | 0 | 1 |

| | day_Thur | day_Fri | day_Sat | day_Sun | time_Lunch | time_Dinner |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 2 | 0 | 0 | 0 | 1 | 0 | 1 |
| 3 | 0 | 0 | 0 | 1 | 0 | 1 |
| 4 | 0 | 0 | 0 | 1 | 0 | 1 |
| ... | ... | ... | ... | ... | ... | ... |
| 239 | 0 | 0 | 1 | 0 | 0 | 1 |
| 240 | 0 | 0 | 1 | 0 | 0 | 1 |
| 241 | 0 | 0 | 1 | 0 | 0 | 1 |
| 242 | 0 | 0 | 1 | 0 | 0 | 1 |
| 243 | 1 | 0 | 0 | 0 | 0 | 1 |

[244 行 x 12 列]

x_tips_dummy_ref = pd.get_dummies(
    tips[["total_bill", "size", "sex", "smoker", "day", "time"]],
    drop_first=True,
)

print(x_tips_dummy_ref)

| | total_bill | size | sex_Female | smoker_No | day_Fri | day_Sat | day_Sun | time_Dinner |
|---|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 2 | 1 | 1 | 0 | 0 | 1 | 1 |
| 1 | 10.34 | 3 | 0 | 1 | 0 | 0 | 1 | 1 |
| 2 | 21.01 | 3 | 0 | 1 | 0 | 0 | 1 | 1 |
| 3 | 23.68 | 2 | 0 | 1 | 0 | 0 | 1 | 1 |
| 4 | 24.59 | 4 | 1 | 1 | 0 | 0 | 1 | 1 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 239 | 29.03 | 3 | 0 | 1 | 0 | 1 | 0 | 1 |
| 240 | 27.18 | 2 | 1 | 0 | 0 | 1 | 0 | 1 |
| 241 | 22.67 | 2 | 0 | 0 | 0 | 1 | 0 | 1 |
| 242 | 17.82 | 2 | 0 | 1 | 0 | 1 | 0 | 1 |
| 243 | 18.78 | 2 | 1 | 1 | 0 | 0 | 0 | 1 |

[244 行 x 8 列]

lr = linear_model.LinearRegression()
predicted = lr.fit(X=x_tips_dummy_ref, y=tips["tip"])

print(predicted.intercept_)

0.5908374259513787

print(predicted.coef_)

[ 0.09448701  0.175992    0.03244094  0.08640832  0.1622592   0.04080082
  0.13677854 -0.0681286 ]

import numpy as np

# 创建并拟合模型
lr = linear_model.LinearRegression()
predicted = lr.fit(X=x_tips_dummy_ref, y=tips["tip"])

# 获取截距以及其他系数
values = np.append(predicted.intercept_, predicted.coef_)

# 获取值的名称
names = np.append("intercept", x_tips_dummy_ref.columns)

# 将所有内容放入一个带标签的数据框中
results = pd.DataFrame({"variable": names, "coef": values})

print(results)

      variable      coef
0    intercept  0.590837
1   total_bill  0.094487
2         size  0.175992
3   sex_Female  0.032441
4    smoker_No  0.086408
5      day_Fri  0.162259
6      day_Sat  0.040801
7      day_Sun  0.136779
8  time_Dinner -0.068129

from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import OneHotEncoder
from sklearn.pipeline import Pipeline

categorical_features = ["sex", "smoker", "day", "time"]
categorical_transformer = OneHotEncoder(drop="first")

preprocessor = ColumnTransformer(
    transformers=[
        ("cat", categorical_transformer, categorical_features),
    ],
    remainder="passthrough",  # 保留数值列
)

pipe = Pipeline(
    steps=[
        ("preprocessor", preprocessor),
        ("lr", linear_model.LinearRegression()),
    ]
)

pipe.fit(
    X=tips[["total_bill", "size", "sex", "smoker", "day", "time"]],
    y=tips["tip"],
)

Pipeline(steps=[('preprocessor',
                 ColumnTransformer(remainder='passthrough',
                                   transformers=[('cat',
                                                  OneHotEncoder(drop='first'),
                                                  ['sex', 'smoker', 'day',
                                                   'time'])])),
                ('lr', LinearRegression())])

print(type(pipe))

<class 'sklearn.pipeline.Pipeline'>

# 将截距和系数合并为单个向量
coefficients = np.append(
    pipe.named_steps["lr"].intercept_, pipe.named_steps["lr"].coef_
)

# 将截距文本与其他特征名称合并
labels = np.append(
    ["intercept"], pipe[:-1].get_feature_names_out()
)

# 创建包含所有结果的数据框
coefs = pd.DataFrame({"variable": labels, "coef": coefficients})

print(coefs)

| | variable | coef |
|---|---|---|
| 0 | intercept | 0.803817 |
| 1 | cat__sex_Male | -0.032441 |
| 2 | cat__smoker_Yes | -0.086408 |
| 3 | cat__day_Sat | -0.121458 |
| 4 | cat__day_Sun | -0.025481 |
| 5 | cat__day_Thur | -0.162259 |
| 6 | cat__time_Lunch | 0.068129 |
| 7 | remainder__total_bill | 0.094487 |
| 8 | remainder__size | 0.175992 |

import seaborn as sns

titanic = sns.load_dataset("titanic")
titanic.to_csv("data/titanic.csv", index=False)

titanic_sub = (
    titanic[["survived", "sex", "age", "embarked"]].copy().dropna()
)

print(titanic_sub)

      survived     sex  age embarked
0            0    male  22.0        S
1            1  female  38.0        C
2            1  female  26.0        S
3            1  female  35.0        S
4            0    male  35.0        S
..         ...     ...   ...      ...
885          0  female  39.0        Q
886          0    male  27.0        S
887          1  female  19.0        S
889          1    male  26.0        C
890          0    male  32.0        Q

[712 行 x 4 列]

# 统计 survived 列中的值数量
print(titanic_sub["survived"].value_counts())

0    424
1    288
Name: survived, dtype: int64

# 统计 embarked 列中各值的数量
print(titanic_sub["embarked"].value_counts())

S    554
C    130
Q     28
Name: embarked, dtype: int64

```python
import statsmodels.formula.api as smf

# 模型公式
form = 'survived ~ sex + age + embarked'

# 拟合逻辑回归模型，注意末尾的 .fit()
py_logistic_smf = smf.logit(formula=form, data=titanic_sub).fit()

print(py_logistic_smf.summary())
```

Optimization terminated successfully.
Current function value: 0.509889
Iterations 6

Logit Regression Results

| Dep. Variable: | survived | No. Observations: | 712 |
| Model: | Logit | Df Residuals: | 707 |
| Method: | MLE | Df Model: | 4 |
| Date: | Thu, 01 Sep 2022 | Pseudo R-squ.: | 0.2444 |
| Time: | 01:55:49 | Log-Likelihood: | -363.04 |
| converged: | True | LL-Null: | -480.45 |
| Covariance Type: | nonrobust | LLR p-value: | 1.209e-49 |

| | coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| Intercept | 2.2046 | 0.322 | 6.851 | 0.000 | 1.574 | 2.835 |
| sex[T.male] | -2.4760 | 0.191 | -12.976 | 0.000 | -2.850 | -2.102 |
| embarked[T.Q] | -1.8156 | 0.535 | -3.393 | 0.001 | -2.864 | -0.767 |
| embarked[T.S] | -1.0069 | 0.237 | -4.251 | 0.000 | -1.471 | -0.543 |
| age | -0.0081 | 0.007 | -1.233 | 0.217 | -0.021 | 0.005 |

```python
import numpy as np

# 将系数提取到数据框中
res_sm = pd.DataFrame(py_logistic_smf.params, columns=["coefs_sm"])

# 计算几率
res_sm["odds_sm"] = np.exp(res_sm["coefs_sm"])

# 四舍五入小数
print(res_sm.round(3))
```

| | coefs_sm | odds_sm |
|---|---|---|
| Intercept | 2.205 | 9.066 |
| sex[T.male] | -2.476 | 0.084 |
| embarked[T.Q] | -1.816 | 0.163 |
| embarked[T.S] | -1.007 | 0.365 |
| age | -0.008 | 0.992 |

```python
titanic_dummy = pd.get_dummies(
    titanic_sub[["survived", "sex", "age", "embarked"]],
    drop_first=True
)
```

```python
# 注意我们的结果变量是第一列（索引 0）
print(titanic_dummy)
```

| | survived | age | sex_male | embarked_Q | embarked_S |
|---|---|---|---|---|---|
| 0 | 0 | 22.0 | 1 | 0 | 1 |
| 1 | 1 | 38.0 | 0 | 0 | 0 |
| 2 | 1 | 26.0 | 0 | 0 | 1 |
| 3 | 1 | 35.0 | 0 | 0 | 1 |
| 4 | 0 | 35.0 | 1 | 0 | 1 |
| ... | ... | ... | ... | ... | ... |
| 885 | 0 | 39.0 | 0 | 1 | 0 |
| 886 | 0 | 27.0 | 1 | 0 | 1 |
| 887 | 1 | 19.0 | 0 | 0 | 1 |
| 889 | 1 | 26.0 | 1 | 0 | 0 |
| 890 | 0 | 32.0 | 1 | 1 | 0 |

[712 rows x 5 columns]

```python
from sklearn import linear_model

# 这是拟合模型的唯一部分
py_logistic_sklearn1 = (
    linear_model.LogisticRegression().fit(
        X=titanic_dummy.iloc[:, 1:],  # 除第一列外的所有列
        y=titanic_dummy.iloc[:, 0]    # 仅第一列
    )
)
```

```python
# 获取虚拟变量列的名称
dummy_names = titanic_dummy.columns.to_list()

# 将截距和系数提取到数据框中
sk1_res1 = pd.DataFrame(
    py_logistic_sklearn1.intercept_,
    index=["Intercept"],
    columns=["coef_sk1"],
)
sk1_res2 = pd.DataFrame(
    py_logistic_sklearn1.coef_.T,
    index=dummy_names[1:],
    columns=["coef_sk1"],
)

# 将结果合并到一个数据框中以显示结果
res_sklearn_pd_1 = pd.concat([sk1_res1, sk1_res2])

# 计算几率
res_sklearn_pd_1["odds_sk1"] = np.exp(res_sklearn_pd_1["coef_sk1"])

print(res_sklearn_pd_1.round(3))
```

| | coef_sk1 | odds_sk1 |
|---|---|---|
| Intercept | 2.024 | 7.571 |
| age | -0.008 | 0.992 |
| sex_male | -2.372 | 0.093 |
| embarked_Q | -1.369 | 0.254 |
| embarked_S | -0.887 | 0.412 |

```python
# 拟合另一个无惩罚项的逻辑回归
py_logistic_sklearn2 = linear_model.LogisticRegression(
    penalty="none"  # 这个参数很重要！
).fit(
    X=titanic_dummy.iloc[:, 1:],  # 除第一列外的所有列
    y=titanic_dummy.iloc[:, 0]    # 仅第一列
)
# 其余代码与之前相同，只是变量名不同
sk2_res1 = pd.DataFrame(
    py_logistic_sklearn2.intercept_,
    index=["Intercept"],
    columns=["coef_sk2"],
)
sk2_res2 = pd.DataFrame(
    py_logistic_sklearn2.coef_.T,
    index=dummy_names[1:],
    columns=["coef_sk2"],
)

res_sklearn_pd_2 = pd.concat([sk2_res1, sk2_res2])
res_sklearn_pd_2["odds_sk2"] = np.exp(res_sklearn_pd_2["coef_sk2"])
```

```python
sm_results = res_sm.round(3)

# 对值进行排序以便于比较
sm_results = sm_results.sort_index()

print(sm_results)
```

| | coefs_sm | odds_sm |
|---|---|---|
| Intercept | 2.205 | 9.066 |
| age | -0.008 | 0.992 |
| embarked[T.Q] | -1.816 | 0.163 |
| embarked[T.S] | -1.007 | 0.365 |
| sex[T.male] | -2.476 | 0.084 |

```python
# 合并两个模型的结果
sk_results = pd.concat(
    [res_sklearn_pd_1.round(3), res_sklearn_pd_2.round(3)],
    axis="columns",
)

# 对列和行进行排序以便于比较
sk_results = sk_results[sk_results.columns.sort_values()]
sk_results = sk_results.sort_index()

print(sk_results)
```

| | coef_sk1 | coef_sk2 | odds_sk1 | odds_sk2 |
|---|---|---|---|---|
| Intercept | 2.024 | 2.205 | 7.571 | 9.066 |
| age | -0.008 | -0.008 | 0.992 | 0.992 |
| embarked_Q | -1.369 | -1.816 | 0.254 | 0.163 |
| embarked_S | -0.887 | -1.007 | 0.412 | 0.365 |
| sex_male | -2.372 | -2.476 | 0.093 | 0.084 |

```python
acs = pd.read_csv('data/acs_ny.csv')
print(acs.columns)
```

Index(['Acres', 'FamilyIncome', 'FamilyType', 'NumBedrooms',
       'NumChildren', 'NumPeople', 'NumRooms', 'NumUnits',
       'NumVehicles', 'NumWorkers', 'OwnRent', 'YearBuilt',
       'HouseCosts', 'ElectricBill', 'FoodStamp', 'HeatingFuel',
       'Insurance', 'Language'],
      dtype='object')

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
sns.countplot(data = acs, x = "NumBedrooms", ax=ax)

ax.set_title('Number of Bedrooms')
ax.set_xlabel('Number of Bedrooms in a House')
ax.set_ylabel('Count')

plt.show()
```

```python
model = smf.poisson(
    "NumBedrooms ~ HouseCosts + OwnRent", data=acs
)
results = model.fit()

print(results.summary())
```

Optimization terminated successfully.
Current function value: 1.680998
Iterations 10

Poisson Regression Results

| Dep. Variable: | NumBedrooms | No. Observations: | 22745 |
| Model: | Poisson | Df Residuals: | 22741 |
| Method: | MLE | Df Model: | 3 |
| Date: | Thu, 01 Sep 2022 | Pseudo R-squ.: | 0.008309 |
| Time: | 01:55:49 | Log-Likelihood: | -38234. |
| converged: | True | LL-Null: | -38555. |
| Covariance Type: | nonrobust | LLR p-value: | 1.512e-138 |

| | coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| Intercept | 1.1387 | 0.006 | 184.928 | 0.000 | 1.127 | 1.151 |
| OwnRent[T.Outright] | -0.2659 | 0.051 | -5.182 | 0.000 | -0.367 | -0.165 |
| OwnRent[T.Rented] | -0.1237 | 0.012 | -9.996 | 0.000 | -0.148 | -0.099 |
| HouseCosts | 6.217e-05 | 2.96e-06 | 21.017 | 0.000 | 5.64e-05 | 6.8e-05 |

```python
import statsmodels.api as sm
import statsmodels.formula.api as smf

model = smf.glm(
    "NumBedrooms ~ HouseCosts + OwnRent",
    data=acs,
    family=sm.families.Poisson(sm.genmod.families.links.log()),
).fit()

print(results.summary())
```

Poisson Regression Results
==============================================================================
Dep. Variable:           NumBedrooms   No. Observations:                22745
Model:                       Poisson   Df Residuals:                    22741
Method:                        MLE   Df Model:                             3
Date:                Thu, 01 Sep 2022   Pseudo R-squ.:                  0.008309
Time:                        01:55:49   Log-Likelihood:                -38234.
converged:                       True   LL-Null:                       -38555.
Covariance Type:            nonrobust   LLR p-value:                 1.512e-138
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      1.1387      0.006    184.928      0.000       1.127       1.151
OwnRent[T.Outright] -0.2659      0.051     -5.182      0.000      -0.367      -0.165
OwnRent[T.Rented] -0.1237      0.012     -9.996      0.000      -0.148      -0.099
HouseCosts     6.217e-05   2.96e-06     21.017      0.000    5.64e-05    6.8e-05
==============================================================================

```python
fig, ax = plt.subplots()

sns.countplot(data = acs, x = "NumPeople", ax=ax)
ax.set_title('Number of People')
ax.set_xlabel('Number of People in a Household')
ax.set_ylabel('Count')

plt.show()
```

model = smf.glm(
    "NumPeople ~ Acres + NumVehicles",
    data=acs,
    family=sm.families.NegativeBinomial(
        sm.genmod.families.links.log()
    ),
)

results = model.fit()

print(results.summary())

广义线性模型回归结果
==============================================================================
因变量:              NumPeople   观测数量:                22745
模型:                            GLM   残差自由度:                    22741
模型族:          负二项分布   模型自由度:                            3
连接函数:                    对数   比例:                          1.0000
方法:                          IRLS   对数似然值:                -53542.
日期:                Thu, 01 Sep 2022   偏差:                       2605.6
时间:                        01:55:50   皮尔逊卡方:                 2.99e+03
迭代次数:                     6   伪R方 (CS):             0.003504
协方差类型:            非稳健
==============================================================================
                 系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
截距      1.0418      0.025     41.580      0.000       0.993       1.091
Acres[T.10+]  -0.0225      0.040     -0.564      0.573      -0.101       0.056
Acres[T.Sub 1] 0.0509      0.019      2.671      0.008       0.014       0.088
NumVehicles    0.0661      0.008      8.423      0.000       0.051       0.081
==============================================================================

print(acs["Acres"].value_counts())

Sub 1    17114
1-10      4627
10+       1004
Name: Acres, dtype: int64

## sm.families.family.Binomial.links

[statsmodels.genmod.families.links.Logit,
statsmodels.genmod.families.links.probit,
statsmodels.genmod.families.links.cauchy,
statsmodels.genmod.families.links.Log,
statsmodels.genmod.families.links.CLogLog,
statsmodels.genmod.families.links.LogLog,
statsmodels.genmod.families.links.identity]

bladder = pd.read_csv('data/bladder.csv')
print(bladder)

       id  rx  number  size  stop  event  enum
0      1   1       1     3     1      0     1
1      1   1       1     3     1      0     2
2      1   1       1     3     1      0     3
3      1   1       1     3     1      0     4
4      2   1       2     1     4      0     1
..    ..  ..     ...   ...   ...    ...   ...
335   84   2       2     1    54      0     4
336   85   2       1     3    59      0     1
337   85   2       1     3    59      0     2
338   85   2       1     3    59      0     3
339   85   2       1     3    59      0     4

[340 行 x 7 列]

print(bladder['rx'].value_counts())

1    188
2    152
Name: rx, dtype: int64

from lifelines import KaplanMeierFitter

kmf = KaplanMeierFitter()
kmf.fit(bladder['stop'], event_observed=bladder['event'])

<lifelines.KaplanMeierFitter:"KM_estimate", fitted with 340 total observations, 228 right-censored observations>

import matplotlib.pyplot as plt

fig, ax = plt.subplots()
kmf.survival_function_.plot(ax=ax)
ax.set_title('癌症复发的生存函数')
plt.show()

fig, ax = plt.subplots()
kmf.plot(ax=ax)
ax.set_title('带置信区间的生存曲线')
plt.show()

from lifelines import CoxPHFitter

cph = CoxPHFitter()

cph_bladder_df = bladder[
    ["rx", "number", "size", "enum", "stop", "event"]
]
cph.fit(cph_bladder_df, duration_col="stop", event_col="event")

<lifelines.CoxPHFitter: fitted with 340 total observations, 228 right-censored observations>

cph.print_summary()

rx1 = bladder.loc[bladder['rx'] == 1]
rx2 = bladder.loc[bladder['rx'] == 2]

kmf1 = KaplanMeierFitter()
kmf1.fit(rx1['stop'], event_observed=rx1['event'])

kmf2 = KaplanMeierFitter()
kmf2.fit(rx2['stop'], event_observed=rx2['event'])

fig, axes = plt.subplots()

# 将两个图放在同一个坐标轴上
kmf1.plot_loglogs(ax=axes)
kmf2.plot_loglogs(ax=axes)

axes.legend(['rx1', 'rx2'])

plt.show()

cph_strat = CoxPHFitter()
cph_strat.fit(
    cph_bladder_df,
    duration_col="stop",
    event_col="event",
    strata=["rx"],
)

cph_strat.print_summary()

import pandas as pd
housing = pd.read_csv('data/housing_renamed.csv')

print(housing.head())

| neighborhood | type | units | year_built | sq_ft | income | income_per_sq_ft | expense | expense_per_sq_ft | net_income | value | value_per_sq_ft | boro |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FINANCIAL | R9-CONDOMINIUM | 42 | 1920.0 | 36500 | 1332615 | 36.51 | 342005 | 9.37 | 990610 | 7300000 | 200.00 | Manhattan |
| FINANCIAL | R4-CONDOMINIUM | 78 | 1985.0 | 126420 | 6633257 | 52.47 | 1762295 | 13.94 | 4870962 | 30690000 | 242.76 | Manhattan |
| FINANCIAL | RR-CONDOMINIUM | 500 | NaN | 554174 | 17310000 | 31.24 | 3543000 | 6.39 | 13767000 | 90970000 | 164.15 | Manhattan |
| FINANCIAL | R4-CONDOMINIUM | 282 | 1930.0 | 249076 | 11776313 | 47.28 | 2784670 | 11.18 | 8991643 | 67556006 | 271.23 | Manhattan |
| TRIBECA | R4-CONDOMINIUM | 239 | 1985.0 | 219495 | 10004582 | 45.58 | 2783197 | 12.68 | 7221385 | 54320996 | 247.48 | Manhattan |

import statsmodels
import statsmodels.api as sm
import statsmodels.formula.api as smf

house1 = smf.glm(
    "value_per_sq_ft ~ units + sq_ft + boro", data=housing
).fit()

print(house1.summary())

广义线性模型回归结果

| 因变量: | value_per_sq_ft | 观测数量: | 2626 |
| 模型: | GLM | 残差自由度: | 2619 |
| 模型族: | 高斯分布 | 模型自由度: | 6 |
| 连接函数: | 恒等 | 比例: | 1879.5 |
| 方法: | IRLS | 对数似然值: | -13621. |
| 日期: | Thu, 01 Sep 2022 | 偏差: | 4.9224e+06 |
| 时间: | 01:55:55 | 皮尔逊卡方: | 4.92e+06 |
| 迭代次数: | 3 | 伪R方 (CS): | 0.7772 |
| 协方差类型: | 非稳健 | | |

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| 截距 | 43.2909 | 5.330 | 8.122 | 0.000 | 32.845 | 53.737 |
| boro[T.Brooklyn] | 34.5621 | 5.535 | 6.244 | 0.000 | 23.714 | 45.411 |
| boro[T.Manhattan] | 130.9924 | 5.385 | 24.327 | 0.000 | 120.439 | 141.546 |
| boro[T.Queens] | 32.9937 | 5.663 | 5.827 | 0.000 | 21.895 | 44.092 |
| boro[T.Staten Island] | -3.6303 | 9.993 | -0.363 | 0.716 | -23.216 | 15.956 |
| units | -0.1881 | 0.022 | -8.511 | 0.000 | -0.231 | -0.145 |
| sq_ft | 0.0002 | 2.09e-05 | 10.079 | 0.000 | 0.000 | 0.000 |

import seaborn as sns
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
sns.scatterplot(
    x=house1.fittedvalues, y=house1.resid_deviance, ax=ax
)

plt.show()

# 获取用于残差图和boro颜色的数据
res_df = pd.DataFrame(
    {
        "fittedvalues": house1.fittedvalues, # 获取模型属性
        "resid_deviance": house1.resid_deviance,
        "boro": housing["boro"], # 从数据列获取值
    }
)

# 灰度友好的调色板
color_dict = dict(
    {
        "Manhattan": "#d7191c",
        "Brooklyn": "#fdae61",
        "Queens": "#ffffbf",
        "Bronx": "#abdda4",
        "Staten Island": "#2b83ba",
    }
)

fig, ax = plt.subplots()
fig = sns.scatterplot(
    x="fittedvalues",
    y="resid_deviance",
    data=res_df,
    hue="boro",
    ax=ax,
    palette=color_dict,
    edgecolor='black',
)

plt.show()

from scipy import stats

# 复制变量，这样就不需要反复输入
resid = house1.resid_deviance.copy()

fig = statsmodels.graphics.gofplots.qqplot(resid, line='r')
plt.show()

resid_std = stats.zscore(resid)

fig, ax = plt.subplots()
sns.histplot(resid_std, ax=ax)
plt.show()

f1 = 'value_per_sq_ft ~ units + sq_ft + boro'
f2 = 'value_per_sq_ft ~ units *  sq_ft + boro'
f3 = 'value_per_sq_ft ~ units + sq_ft *  boro + type'
f4 = 'value_per_sq_ft ~ units + sq_ft *  boro + sq_ft *  type'
f5 = 'value_per_sq_ft ~ boro + type'

house1 = smf.ols(f1, data=housing).fit()
house2 = smf.ols(f2, data=housing).fit()
house3 = smf.ols(f3, data=housing).fit()
house4 = smf.ols(f4, data=housing).fit()
house5 = smf.ols(f5, data=housing).fit()

mod_results = (
    pd.concat(
        [
            house1.params,
            house2.params,
            house3.params,
            house4.params,
            house5.params,
        ],
        axis=1,
    )
    .rename(columns=lambda x: "house" + str(x + 1))
    .reset_index()
    .rename(columns={"index": "param"})
    .melt(id_vars="param", var_name="model", value_name="estimate")
)

print(mod_results)

| param | model | estimate |
| :--- | :--- | :--- |
| Intercept | house1 | 43.290863 |
| boro[T.Brooklyn] | house1 | 34.562150 |
| boro[T.Manhattan] | house1 | 130.992363 |
| boro[T.Queens] | house1 | 32.993674 |
| boro[T.Staten Island] | house1 | -3.630251 |
| ... | ... | ... |
| sq_ft:boro[T.Queens] | house5 | NaN |
| sq_ft:boro[T.Staten Island] | house5 | NaN |
| sq_ft:type[T.R4-CONDOMINIUM] | house5 | NaN |
| sq_ft:type[T.R9-CONDOMINIUM] | house5 | NaN |
| sq_ft:type[T.RR-CONDOMINIUM] | house5 | NaN |

[90 行 x 3 列]

color_dict = dict(
    {
        "house1": "#d7191c",
        "house2": "#fdae61",
        "house3": "#ffffbf",
        "house4": "#abdda4",
        "house5": "#2b83ba",
    }
)

fig, ax = plt.subplots()
ax = sns.pointplot(
    x="estimate",
    y="param",
    hue="model",
    data=mod_results,
    dodge=True,  # 抖动点
    join=False,  # 不连接点
    palette=color_dict

)

plt.tight_layout()
plt.show()

model_names = ["house1", "house2", "house3", "house4", "house5"]
house_anova = statsmodels.stats.anova.anova_lm(
    house1, house2, house3, house4, house5
)

house_anova.index = model_names

print(house_anova)

| | df_resid | ssr | df_diff | ss_diff | F |
|---|---|---|---|---|---|
| house1 | 2619.0 | 4.922389e+06 | 0.0 | NaN | NaN |
| house2 | 2618.0 | 4.884872e+06 | 1.0 | 37517.437605 | 20.039049 |
| house3 | 2612.0 | 4.619926e+06 | 6.0 | 264945.539994 | 23.585728 |
| house4 | 2609.0 | 4.576671e+06 | 3.0 | 43255.441192 | 7.701289 |
| house5 | 2618.0 | 4.901463e+06 | -9.0 | -324791.847907 | 19.275539 |

| | Pr(>F) |
|---|---|
| house1 | NaN |
| house2 | 7.912333e-06 |
| house3 | 2.754431e-27 |
| house4 | 4.025581e-05 |
| house5 | NaN |

house_models = [house1, house2, house3, house4, house5]

abic = pd.DataFrame(
    {
        "model": model_names,
        "aic": [mod.aic for mod in house_models],
        "bic": [mod.bic for mod in house_models],
    }
)

print(abic.sort_values(by=["aic", "bic"]))

| | model | aic | bic |
|---|---|---|---|
| 3 | house4 | 27084.800043 | 27184.644733 |
| 2 | house3 | 27103.502577 | 27185.727615 |
| 1 | house2 | 27237.939618 | 27284.925354 |
| 4 | house5 | 27246.843392 | 27293.829128 |
| 0 | house1 | 27256.031113 | 27297.143632 |

def deviance_table(*models):
    """从模型对象创建模型诊断表"""
    return pd.DataFrame(
        {
            "df_residuals": [mod.df_resid for mod in models],
            "resid_stddev": [mod.deviance for mod in models],
            "df": [mod.df_model for mod in models],
            "deviance": [mod.deviance for mod in models],
        }
    )

f1 = 'value_per_sq_ft ~ units + sq_ft + boro'
f2 = 'value_per_sq_ft ~ units * sq_ft + boro'
f3 = 'value_per_sq_ft ~ units + sq_ft * boro + type'
f4 = 'value_per_sq_ft ~ units + sq_ft * boro + sq_ft * type'
f5 = 'value_per_sq_ft ~ boro + type'

glm1 = smf.glm(f1, data=housing).fit()
glm2 = smf.glm(f2, data=housing).fit()
glm3 = smf.glm(f3, data=housing).fit()
glm4 = smf.glm(f4, data=housing).fit()
glm5 = smf.glm(f5, data=housing).fit()

glm_anova = deviance_table(glm1, glm2, glm3, glm4, glm5)
print(glm_anova)

| df_residuals | resid_stddev | df | deviance |
|---|---|---|---|
| 0 | 2619 | 4.922389e+06 | 6 | 4.922389e+06 |
| 1 | 2618 | 4.884872e+06 | 7 | 4.884872e+06 |
| 2 | 2612 | 4.619926e+06 | 13 | 4.619926e+06 |
| 3 | 2609 | 4.576671e+06 | 16 | 4.576671e+06 |
| 4 | 2618 | 4.901463e+06 | 7 | 4.901463e+06 |

# 创建一个二元变量
housing["high"] = (housing["value_per_sq_ft"] >= 150).astype(int)

print(housing["high"].value_counts())

0    1619
1    1007
Name: high, dtype: int64

# 使用GLM创建并拟合我们的逻辑回归

f1 = "high ~ units + sq_ft + boro"
f2 = "high ~ units * sq_ft + boro"
f3 = "high ~ units + sq_ft * boro + type"
f4 = "high ~ units + sq_ft * boro + sq_ft * type"
f5 = "high ~ boro + type"

logistic = statsmodels.genmod.families.family.Binomial(
    link=statsmodels.genmod.families.links.Logit()
)

glm1 = smf.glm(f1, data=housing, family=logistic).fit()
glm2 = smf.glm(f2, data=housing, family=logistic).fit()
glm3 = smf.glm(f3, data=housing, family=logistic).fit()
glm4 = smf.glm(f4, data=housing, family=logistic).fit()
glm5 = smf.glm(f5, data=housing, family=logistic).fit()

# 显示我们GLM模型的偏差
print(deviance_table(glm1, glm2, glm3, glm4, glm5))

| df_residuals | resid_stddev | df | deviance |
|---|---|---|---|
| 0 | 2619 | 1695.631547 | 6 | 1695.631547 |
| 1 | 2618 | 1686.126740 | 7 | 1686.126740 |
| 2 | 2612 | 1636.492830 | 13 | 1636.492830 |
| 3 | 2609 | 1619.431515 | 16 | 1619.431515 |
| 4 | 2618 | 1666.615696 | 7 | 1666.615696 |

mods = [glm1, glm2, glm3, glm4, glm5]

abic_glm = pd.DataFrame(
    {
        "model": model_names,
        "aic": [mod.aic for mod in house_models],
        "bic": [mod.bic for mod in house_models],
    }
)

print(abic_glm.sort_values(by=["aic", "bic"]))

| model | aic | bic |
|---|---|---|
| house4 | 27084.800043 | 27184.644733 |
| house3 | 27103.502577 | 27185.727615 |
| house2 | 27237.939618 | 27284.925354 |
| house5 | 27246.843392 | 27293.829128 |
| house1 | 27256.031113 | 27297.143632 |

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

print(housing.columns)

Index(['neighborhood', 'type', 'units', 'year_built', 'sq_ft',
       'income', 'income_per_sq_ft', 'expense', 'expense_per_sq_ft',
       'net_income', 'value', 'value_per_sq_ft', 'boro', 'high'],
      dtype='object')

# 获取训练和测试数据
X_train, X_test, y_train, y_test = train_test_split(
    pd.get_dummies(
        housing[["units", "sq_ft", "boro"]], drop_first=True
    ),
    housing["value_per_sq_ft"],
    test_size=0.20,
    random_state=42,
)

lr = LinearRegression().fit(X_train, y_train)
print(lr.score(X_test, y_test))

0.6137125285030868

from patsy import dmatrices

y, X = dmatrices(
    "value_per_sq_ft ~ units + sq_ft + boro",
    housing,
    return_type="dataframe",
)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, random_state=42
)

lr = LinearRegression().fit(X_train, y_train)
print(lr.score(X_test, y_test))

0.6137125285030818

from sklearn.model_selection import KFold, cross_val_score

# 获取一个全新的housing数据集
housing = pd.read_csv('data/housing_renamed.csv')

kf = KFold(n_splits=5)

y, X = dmatrices('value_per_sq_ft ~ units + sq_ft + boro', housing)

coefs = []
scores = []
for train, test in kf.split(X):
    X_train, X_test = X[train], X[test]
    y_train, y_test = y[train], y[test]
    lr = LinearRegression().fit(X_train, y_train)
    coefs.append(pd.DataFrame(lr.coef_))
    scores.append(lr.score(X_test, y_test))

coefs_df = pd.concat(coefs)
coefs_df.columns = X.design_info.column_names
print(coefs_df)

| Intercept | boro[T.Brooklyn] | boro[T.Manhattan] | boro[T.Queens] | boro[T.Staten Island] | units | sq_ft |
|---|---|---|---|---|---|---|
| 0.0 | 33.369037 | 129.904011 | 32.103100 | -4.381085e+00 | -0.205890 | 0.000220 |
| 0.0 | 32.889925 | 116.957385 | 31.295956 | -4.919232e+00 | -0.146180 | 0.000155 |
| 0.0 | 30.975560 | 141.859327 | 32.043449 | -4.379916e+00 | -0.179671 | 0.000194 |
| 0.0 | 41.449196 | 130.779013 | 33.050968 | -3.430209e+00 | -0.207904 | 0.000232 |
| 0.0 | -38.511915 | 56.069855 | -17.557939 | 3.552714e-15 | -0.145829 | 0.000202 |

import numpy as np
print(coefs_df.apply(np.mean))

Intercept                    0.000000
boro[T.Brooklyn]            20.034361
boro[T.Manhattan]          115.113918
boro[T.Queens]              22.187107
boro[T.Staten Island]       -3.422088
units                       -0.177095
sq_ft                        0.000201
dtype: float64

print(scores)

[0.02731416291043942, -0.5538362212110504, -0.1563637168806138, -0.3234202061929452, -1.6929655586752923]

# 使用 cross_val_scores 计算交叉验证分数
model = LinearRegression()
scores = cross_val_score(model, X, y, cv=5)
print(scores)

[ 0.02731416 -0.55383622 -0.15636372 -0.32342021 -1.69296556]

print(scores.mean())

-0.5398543080098925

# 创建预测变量和响应变量矩阵
y1, X1 = dmatrices(
    "value_per_sq_ft ~ units + sq_ft + boro", housing)

y2, X2 = dmatrices("value_per_sq_ft ~ units*sq_ft + boro", housing)

y3, X3 = dmatrices(
    "value_per_sq_ft ~ units + sq_ft*boro + type", housing
)

y4, X4 = dmatrices(
    "value_per_sq_ft ~ units + sq_ft*boro + sq_ft*type", housing
)

y5, X5 = dmatrices("value_per_sq_ft ~ boro + type", housing)

# 拟合我们的模型
model = LinearRegression()

scores1 = cross_val_score(model, X1, y1, cv=5)
scores2 = cross_val_score(model, X2, y2, cv=5)
scores3 = cross_val_score(model, X3, y3, cv=5)
scores4 = cross_val_score(model, X4, y4, cv=5)
scores5 = cross_val_score(model, X5, y5, cv=5)

scores_df = pd.DataFrame(
    [scores1, scores2, scores3, scores4, scores5]
)

print(scores_df.apply(np.mean, axis=1))

0   -5.398543e-01
1   -1.088184e+00
2   -8.668885e+25
3   -7.634198e+25
4   -3.172546e+25
dtype: float64

```python
import pandas as pd
acs = pd.read_csv('data/acs_ny.csv')
print(acs.columns)
```

Index(['Acres', 'FamilyIncome', 'FamilyType', 'NumBedrooms',
       'NumChildren', 'NumPeople', 'NumRooms', 'NumUnits',
       'NumVehicles', 'NumWorkers', 'OwnRent', 'YearBuilt',
       'HouseCosts', 'ElectricBill', 'FoodStamp', 'HeatingFuel',
       'Insurance', 'Language'],
      dtype='object')

```python
from patsy import dmatrices

# 在Python中，顺序字符串会被连接在一起
response, predictors = dmatrices(
    "FamilyIncome ~ NumBedrooms + NumChildren + NumPeople + "
    "NumRooms + NumUnits + NumVehicles + NumWorkers + OwnRent + "
    "YearBuilt + ElectricBill + FoodStamp + HeatingFuel + "
    "Insurance + Language",
    data=acs,
)
```

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    predictors, response, random_state=0
)
```

```python
from sklearn.linear_model import LinearRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

lr = make_pipeline(
    StandardScaler(with_mean=False), LinearRegression()
)
```

lr = lr.fit(X_train, y_train)
print(lr)

Pipeline(steps=[('standardscaler', StandardScaler(with_mean=False)),
                ('linearregression', LinearRegression())])

model_coefs = pd.DataFrame(
    data=list(
        zip(
            predictors.design_info.column_names,
            lr.named_steps["linearregression"].coef_[0],
        )
    ),
    columns=["variable", "coef_lr"],
)

print(model_coefs)

| variable | coef_lr |
| :--- | :--- |
| Intercept | 2.697159e-13 |
| NumUnits[T.Single attached] | 9.661755e+03 |
| NumUnits[T.Single detached] | 8.345408e+03 |
| OwnRent[T.Outright] | 2.382740e+03 |
| OwnRent[T.Rented] | 2.260806e+03 |
| ... | ... |
| NumRooms | 1.340575e+04 |
| NumVehicles | 7.228920e+03 |
| NumWorkers | 1.877535e+04 |
| ElectricBill | 1.000008e+04 |
| Insurance | 3.072892e+04 |

[39 rows x 2 columns]

# 在_训练_数据上评分
print(lr.score(X_train, y_train))

0.2726140465638568

# 在_测试_数据上评分
print(lr.score(X_test, y_test))

0.26976979568488013

from sklearn.linear_model import Lasso

lasso = make_pipeline(
    StandardScaler(with_mean=False),
    Lasso(max_iter=10000, random_state=42),
)

lasso = lasso.fit(X_test, y_test)
print(lasso)

Pipeline(steps=[('standardscaler', StandardScaler(with_mean=False)),
                ('lasso', Lasso(max_iter=10000, random_state=42))])

coefs_lasso = pd.DataFrame(
    data=list(
        zip(
            predictors.design_info.column_names,
            lasso.named_steps["lasso"].coef_.tolist(),
        )
    ),
    columns=["variable", "coef_lasso"],
)

model_coefs = pd.merge(model_coefs, coefs_lasso, on='variable')
print(model_coefs)

| variable | coef_lr | coef_lasso |
| :--- | :--- | :--- |
| Intercept | 2.697159e-13 | 0.000000 |
| NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 |
| NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 |
| OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 |
| OwnRent[T.Rented] | 2.260806e+03 | 604.186925 |
| ... | ... | ... |
| NumRooms | 1.340575e+04 | 10940.150208 |
| NumVehicles | 7.228920e+03 | 7724.681161 |
| NumWorkers | 1.877535e+04 | 16911.035390 |
| ElectricBill | 1.000008e+04 | 9516.123582 |
| Insurance | 3.072892e+04 | 32155.544169 |

[39 rows x 3 columns]

print(lasso.score(X_train, y_train))

0.2669751487716776

print(lasso.score(X_test, y_test))

0.2752627973740016

from sklearn.linear_model import Ridge

ridge = make_pipeline(
    StandardScaler(with_mean=False), Ridge(random_state=42)
)

ridge = ridge.fit(X_train, y_train)
print(ridge)

Pipeline(steps=[('standardscaler', StandardScaler(with_mean=False)),
                ('ridge', Ridge(random_state=42))])

coefs_ridge = pd.DataFrame(
    data=list(
        zip(
            predictors.design_info.column_names,
            ridge.named_steps["ridge"].coef_.tolist()[0],
        )
    ),
    columns=["variable", "coef_ridge"],
)

model_coefs = pd.merge(model_coefs, coefs_ridge, on="variable")
print(model_coefs)

| variable | coef_lr | coef_lasso | coef_ridge |
| :--- | :--- | :--- | :--- |
| Intercept | 2.697159e-13 | 0.000000 | 0.000000 |
| NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 | 9659.413514 |
| NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 | 8342.247690 |
| OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 | 2381.429615 |
| OwnRent[T.Rented] | 2.260806e+03 | 604.186925 | 2259.526329 |
| ... | ... | ... | ... |
| NumRooms | 1.340575e+04 | 10940.150208 | 13405.750000 |
| NumVehicles | 7.228920e+03 | 7724.681161 | 7228.542922 |
| NumWorkers | 1.877535e+04 | 16911.035390 | 18773.079462 |
| ElectricBill | 1.000008e+04 | 9516.123582 | 10000.853603 |
| Insurance | 3.072892e+04 | 32155.544169 | 30727.230542 |

[39 rows x 4 columns]

from sklearn.linear_model import ElasticNet

en = ElasticNet(random_state=42).fit(X_train, y_train)

coefs_en = pd.DataFrame(
    list(zip(predictors.design_info.column_names, en.coef_)),
    columns=["variable", "coef_en"],
)

model_coefs = pd.merge(model_coefs, coefs_en, on="variable")
print(model_coefs)

| variable | coef_lr | coef_lasso | coef_ridge | coef_en |
| :--- | :--- | :--- | :--- | :--- |
| Intercept | 2.697159e-13 | 0.000000 | 0.000000 | 0.000000 |
| NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 | 9659.413514 | 1342.291706 |
| NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 | 8342.247690 | 168.728479 |
| OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 | 2381.429615 | 445.555238 |
| OwnRent[T.Rented] | 2.260806e+03 | 604.186925 | 2259.526329 | -600.673747 |
| ... | ... | ... | ... | ... |
| NumRooms | 1.340575e+04 | 10940.150208 | 13405.409584 | 5685.101939 |
| NumVehicles | 7.228920e+03 | 7724.681161 | 7228.542922 | 6059.776166 |
| NumWorkers | 1.877535e+04 | 16911.035390 | 18773.079462 | 12247.547800 |
| ElectricBill | 1.000008e+04 | 9516.123582 | 10000.853603 | 97.566664 |
| Insurance | 3.072892e+04 | 32155.544169 | 30727.230542 | 32.484207 |

[39 rows x 5 columns]

print(model_coefs.loc[model_coefs["coef_lasso"] == 0])

| variable | coef_lr | coef_lasso | coef_ridge | coef_en |
| :--- | :--- | :--- | :--- | :--- |
| Intercept | 2.697159e-13 | 0.0 | 0.000000 | 0.000000 |
| HeatingFuel[T.Solar] | 1.442204e+02 | 0.0 | 142.354045 | 0.994142 |

from sklearn.linear_model import ElasticNetCV

en_cv = ElasticNetCV(cv=5, random_state=42).fit(
    X_train, y_train.ravel() # ravel 是为了消除一维警告
)

coefs_en_cv = pd.DataFrame(
    list(zip(predictors.design_info.column_names, en_cv.coef_)),
    columns=["variable", "coef_en_cv"],
)

model_coefs = pd.merge(model_coefs, coefs_en_cv, on="variable")
print(model_coefs)

| 变量 | coef_lr | coef_lasso | coef_ridge | coef_en | coef_en_cv |
|---|---|---|---|---|---|
| 截距 | 2.697159e-13 | 0.000000 | 0.000000 | 0.000000 | 0.000000 |
| NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 | 9659.413514 | 1342.291706 | -0.000000 |
| NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 | 8342.247690 | 168.728479 | 0.000000 |
| OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 | 2381.429615 | 445.533238 | 0.000000 |
| OwnRent[T.Rented] | 2.260806e+03 | 604.186925 | 2259.526329 | -600.673747 | -0.000000 |
| ... | ... | ... | ... | ... | ... |
| NumRooms | 1.340575e+04 | 10940.150208 | 13405.409584 | 5685.101939 | 0.028443 |
| NumVehicles | 7.228920e+03 | 7724.681161 | 7228.542922 | 6059.776166 | 0.000000 |
| NumWorkers | 1.877535e+04 | 16911.035390 | 18773.079462 | 12247.547800 | 0.000000 |
| ElectricBill | 1.000008e+04 | 9516.123582 | 10000.853603 | 97.566664 | 26.166320 |
| Insurance | 3.072892e+04 | 32155.544169 | 30727.230542 | 32.484207 | 38.561748 |

[39 行 x 6 列]

```python
print(model_coefs.loc[model_coefs["coef_en_cv"] == 0])
```

| | 变量 | coef_lr | coef_lasso | coef_ridge | coef_en | coef_en_cv |
|---|---|---|---|---|---|---|
| 0 | 截距 | 2.697159e-13 | 0.000000 | 0.000000 | 0.000000 | 0.0 |
| 1 | NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 | 9659.413514 | 1342.291706 | -0.0 |
| 2 | NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 | 8342.247690 | 168.728479 | 0.0 |
| 3 | OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 | 2381.429615 | 445.533238 | 0.0 |
| 4 | OwnRent[T.Rented] | 2.260806e+03 | 604.186925 | 2259.526329 | -600.673747 | -0.0 |
| ... | ... | ... | ... | ... | ... | ... |
| 31 | NumBedrooms | 3.755708e+03 | 4447.892458 | 3755.521256 | 2073.910045 | 0.0 |
| 32 | NumChildren | 9.524915e+03 | 6905.672216 | 9521.180875 | 2498.719581 | 0.0 |
| 33 | NumPeople | -1.153672e+04 | -8777.265840 | -11533.098634 | -2562.412933 | 0.0 |
| 35 | NumVehicles | 7.228920e+03 | 7724.681161 | 7228.542922 | 6059.776166 | 0.0 |
| 36 | NumWorkers | 1.877535e+04 | 16911.035390 | 18773.079462 | 12247.547800 | 0.0 |

[36 行 x 6 列]

```python
import pandas as pd
wine = pd.read_csv('data/wine.csv')

wine = wine.drop('Cultivar', axis=1)

# 注意数据值都是数值型的
print(wine.columns)
```

```
Index(['Alcohol', 'Malic acid', 'Ash', 'Alcalinity of ash ',
       'Magnesium', 'Total phenols', 'Flavanoids',
       'Nonflavanoid phenols', 'Proanthocyanins', 'Color intensity',
       'Hue', 'OD280/OD315 of diluted wines', 'Proline              '],
      dtype='object')
```

```python
print(wine.head())
```

| | Alcohol | Malic acid | Ash | Alcalinity of ash | Magnesium |
|---|---|---|---|---|---|
| 0 | 14.23 | 1.71 | 2.43 | 15.6 | 127 |
| 1 | 13.20 | 1.78 | 2.14 | 11.2 | 100 |
| 2 | 13.16 | 2.36 | 2.67 | 18.6 | 101 |
| 3 | 14.37 | 1.95 | 2.50 | 16.8 | 113 |
| 4 | 13.24 | 2.59 | 2.87 | 21.0 | 118 |

| | Total phenols | Flavanoids | Nonflavanoid phenols | Proanthocyanins |
|---|---|---|---|---|
| 0 | 2.80 | 3.06 | 0.28 | 2.29 |
| 1 | 2.65 | 2.76 | 0.26 | 1.28 |
| 2 | 2.80 | 3.24 | 0.30 | 2.81 |
| 3 | 3.85 | 3.49 | 0.24 | 2.18 |
| 4 | 2.80 | 2.69 | 0.39 | 1.82 |

| | Color intensity | Hue | OD280/OD315 of diluted wines |
|---|---|---|---|
| 0 | 5.64 | 1.04 | 3.92 |
| 1 | 4.38 | 1.05 | 3.40 |
| 2 | 5.68 | 1.03 | 3.17 |
| 3 | 7.80 | 0.86 | 3.45 |
| 4 | 4.32 | 1.04 | 2.93 |

| | Proline |
|---|---|
| 0 | 1065 |
| 1 | 1050 |
| 2 | 1185 |
| 3 | 1480 |
| 4 | 735 |

```python
from sklearn.cluster import KMeans
kmeans = KMeans(n_clusters=3, random_state=42).fit(wine.values)
```

```python
print(kmeans)
```

```
KMeans(n_clusters=3, random_state=42)
```

```python
import numpy as np
print(np.unique(kmeans.labels_, return_counts=True))
```

```
(array([0, 1, 2], dtype=int32), array([69, 47, 62]))
```

```python
kmeans_3 = pd.DataFrame(kmeans.labels_, columns=['cluster'])
print(kmeans_3)
```

```
cluster
0        1
1        1
2        1
3        1
4        2
..      ...
173      2
174      2
175      2
176      2
177      0

[178 行 x 1 列]
```

```python
from sklearn.decomposition import PCA
```

```python
# 将我们的数据投影到2个主成分上
pca = PCA(n_components=2).fit(wine)
```

```python
# 将我们的数据转换到新的空间
pca_trans = pca.transform(wine)

# 给我们的投影数据命名
pca_trans_df = pd.DataFrame(pca_trans, columns=['pca1', 'pca2'])

# 合并我们的数据
kmeans_3 = pd.concat([kmeans_3, pca_trans_df], axis=1)

print(kmeans_3)
```

```
cluster pca1 pca2
0 1 318.562979 21.492131
1 1 303.097420 -5.364718
2 1 438.061133 -6.537309
3 1 733.240139 0.192729
4 2 -11.571428 18.489995
.. ... ... ...
173 2 -6.980211 -4.541137
174 2 3.131605 2.335191
175 2 88.458074 18.776285
176 2 93.456242 18.670819
177 0 -186.943190 -0.213331

[178 行 x 3 列]
```

```python
import seaborn as sns
import matplotlib.pyplot as plt

fig, ax = plt.subplots()

sns.scatterplot(
    x="pca1",
    y="pca2",
    data=kmeans_3,
    hue="cluster",
    ax=ax
)

plt.show()
```

```python
wine_all = pd.read_csv('data/wine.csv')
print(wine_all.head())
```

| Cultivar | Alcohol | Malic acid | Ash | Alcalinity of ash |
|---|---|---|---|---|
| 0 | 1 | 14.23 | 1.71 | 2.43 | 15.6 |
| 1 | 1 | 13.20 | 1.78 | 2.14 | 11.2 |
| 2 | 1 | 13.16 | 2.36 | 2.67 | 18.6 |
| 3 | 1 | 14.37 | 1.95 | 2.50 | 16.8 |
| 4 | 1 | 13.24 | 2.59 | 2.87 | 21.0 |

| Magnesium | Total phenols | Flavanoids | Nonflavanoid phenols |
|---|---|---|---|
| 0 | 127 | 2.80 | 3.06 | 0.28 |
| 1 | 100 | 2.65 | 2.76 | 0.26 |
| 2 | 101 | 2.80 | 3.24 | 0.30 |
| 3 | 113 | 3.85 | 3.49 | 0.24 |
| 4 | 118 | 2.80 | 2.69 | 0.39 |

| Proanthocyanins | Color intensity | Hue |
|---|---|---|
| 0 | 2.29 | 5.64 | 1.04 |
| 1 | 1.28 | 4.38 | 1.05 |
| 2 | 2.81 | 5.68 | 1.03 |
| 3 | 2.18 | 7.80 | 0.86 |
| 4 | 1.82 | 4.32 | 1.04 |

| OD280/OD315 of diluted wines | Proline |
|---|---|
| 0 | 3.92 | 1065 |
| 1 | 3.40 | 1050 |
| 2 | 3.17 | 1185 |
| 3 | 3.45 | 1480 |
| 4 | 2.93 | 735 |

```python
pca_all = PCA(n_components=2).fit(wine_all)
pca_all_trans = pca_all.transform(wine_all)
pca_all_trans_df = pd.DataFrame(
    pca_all_trans, columns=["pca_all_1", "pca_all_2"]
)

kmeans_3 = pd.concat(
    [kmeans_3, pca_all_trans_df, wine_all["Cultivar"]], axis=1
)
```

```python
with sns.plotting_context(context="talk"):
    fig = sns.relplot(
        x="pca_all_1",
        y="pca_all_2",
        data=kmeans_3,
        row="cluster",
        col="Cultivar",
    )

fig.figure.set_tight_layout(True)
plt.show()
```

```python
print(
    pd.crosstab(
        kmeans_3["cluster"], kmeans_3["Cultivar"], margins=True
    )
)
```

```
Cultivar  1   2   3  All
cluster
0          0  50  19   69
1         46   1   0   47
2         13  20  29   62
All       59  71  48  178
```

```python
from scipy.cluster import hierarchy
```

```python
wine = pd.read_csv('data/wine.csv')
wine = wine.drop('Cultivar', axis=1)
```

```python
import matplotlib.pyplot as plt
```

```python
wine_complete = hierarchy.complete(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_complete)
plt.show()
```

```python
wine_single = hierarchy.single(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_single)
plt.show()
```

```python
wine_average = hierarchy.average(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_average)
plt.show()
```

```python
wine_centroid = hierarchy.centroid(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_centroid)
plt.show()
```

```python
wine_ward = hierarchy.ward(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_ward)
plt.show()
```

```python
wine_complete = hierarchy.complete(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(
    wine_complete,
    # 默认的MATLAB阈值
    color_threshold=0.7 * max(wine_complete[:,2]),
    above_threshold_color='y')
plt.show()
```

https://carpentries.github.io/workshop-template/#python

```bash
cd ~/Downloads
bash Anaconda3-*.sh # 你的版本号会有所不同
```

```
% python
Python 3.9.12 (main, Jun  1 2022, 06:34:44)
[Clang 12.0.0 ] :: Anaconda, Inc. on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

```bash
# 在(bash)终端中输入此命令，而不是在python中
conda create -n py38 python=3.8
```

```
Collecting package metadata (current_repodata.json): done
Solving environment: done

# ## 包计划 ##

environment location: /Users/danielchen/anaconda3/envs/py38

added / updated specs:
- python=3.8

The following packages will be downloaded:

| package | build | size |
|---|---|---|
| ca-certificates-2022.07.19 | hca03da5_0 | 124 KB |
| certifi-2022.6.15 | py38hca03da5_0 | 153 KB |
| libffi-3.4.2 | hc377ac9_4 | 106 KB |
| ncurses-6.3 | h1a28f6b_3 | 866 KB |
| openssl-1.1.1q | h1a28f6b_0 | 2.2 MB |
| pip-22.1.2 | py38hca03da5_0 | 2.5 MB |
| python-3.8.13 | hbdb9e5c_0 | 10.6 MB |
| setuptools-63.4.1 | py38hca03da5_0 | 1.1 MB |
| sqlite-3.39.2 | h1058600_0 | 1.1 MB |
| **总计:** | | **18.6 MB** |

The following NEW packages will be INSTALLED:
```

## Conda 环境安装与激活

```
ca-certificates pkgs/main/osx-arm64::ca-certificates-2022.07.19-hca03da5_0
certifi          pkgs/main/osx-arm64::certifi-2022.6.15-py38hca03da5_0
libcxx           pkgs/main/osx-arm64::libcxx-12.0.0-hf6beb65_1
libffi           pkgs/main/osx-arm64::libffi-3.4.2-hc377ac9_4
ncurses          pkgs/main/osx-arm64::ncurses-6.3-h1a28f6b_3
openssl          pkgs/main/osx-arm64::openssl-1.1.1q-h1a28f6b_0
pip              pkgs/main/osx-arm64::pip-22.1.2-py38hca03da5_0
python           pkgs/main/osx-arm64::python-3.8.13-hbdb9e5c_0
readline         pkgs/main/osx-arm64::readline-8.1.2-h1a28f6b_1
setuptools       pkgs/main/osx-arm64::setuptools-63.4.1-py38hca03da5_0
sqlite           pkgs/main/osx-arm64::sqlite-3.39.2-h1058600_0
tk               pkgs/main/osx-arm64::tk-8.6.12-hb8d0fd4_0
wheel            pkgs/main/noarch::wheel-0.37.1-pyhd3eb1b0_0
xz               pkgs/main/osx-arm64::xz-5.2.5-h1a28f6b_1
zlib             pkgs/main/osx-arm64::zlib-1.2.12-h5a0b063_2
```

Proceed ([y]/n)? y

```
Downloading and Extracting Packages
certifi-2022.6.15    | 153 KB    | ############################ | 100%
python-3.8.13         | 10.6 MB   | ############################ | 100%
openssl-1.1.1q        | 2.2 MB    | ############################ | 100%
setuptools-63.4.1    | 1.1 MB    | ############################ | 100%
ca-certificates-2022 | 124 KB    | ############################ | 100%
pip-22.1.2           | 2.5 MB    | ############################ | 100%
sqlite-3.39.2        | 1.1 MB    | ############################ | 100%
ncurses-6.3          | 866 KB    | ############################ | 100%
libffi-3.4.2         | 106 KB    | ############################ | 100%
Preparing transaction: done
Verifying transaction: done
Executing transaction: done
```

```
# 要激活此环境，请使用
#
#     $ conda activate py38
#
# 要停用一个已激活的环境，请使用
#
#     $ conda deactivate
```

```
% python

Python 3.8.13 (default, Mar 28 2022, 06:13:39)
[Clang 12.0.0 ] :: Anaconda, Inc. on darwin
Type "help", "copyright", "credits" or "license" for more information.
```

```
conda create --name p4e python=3
```

```
# 在你的终端中输入，而不是在 Python 中
conda install pandas
```

```
conda install -c conda-forge pandas
```

```
conda install -c conda-forge pandas matplotlib pyarrow openpyxl \
    seaborn numba regex pandas-datareader statsmodels scikit-learn \
    arrow lifelines
```

## Pandas 读取 CSV 文件

```
print(pandas.read_csv('data/concat_1.csv'))
```

|    | A   | B   | C   | D   |
|----|-----|-----|-----|-----|
| 0  | a0  | b0  | c0  | d0  |
| 1  | a1  | b1  | c1  | d1  |
| 2  | a2  | b2  | c2  | d2  |
| 3  | a3  | b3  | c3  | d3  |

```
print(pd.read_csv('data/concat_1.csv'))
```

|    | A   | B   | C   | D   |
|----|-----|-----|-----|-----|
| 0  | a0  | b0  | c0  | d0  |
| 1  | a1  | b1  | c1  | d1  |
| 2  | a2  | b2  | c2  | d2  |
| 3  | a3  | b3  | c3  | d3  |

```
print(read_csv('data/concat_1.csv'))
```

|    | A   | B   | C   | D   |
|----|-----|-----|-----|-----|
| 0  | a0  | b0  | c0  | d0  |
| 1  | a1  | b1  | c1  | d1  |
| 2  | a2  | b2  | c2  | d2  |
| 3  | a3  | b3  | c3  | d3  |

## Pandas 数据处理

```
import pandas as pd
weather = pd.read_csv('data/weather.csv')
```

```
# 这段代码很宽，会超出页面范围
weather_melt = weather.melt(id_vars=["id", "year", "month", "element"],
var_name="day", value_name="temp")
```

```
# 上一行代码可以重写为
weather_melt = weather.melt(
    id_vars=["id", "year", "month", "element"],
    var_name="day",
    value_name="temp",
)
```

```
# 这会报错，在 .melt 之前换行
# 上一行代码可以重写为
weather_melt = weather
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp")
```

```
# 在行尾使用 \
weather_melt = weather \
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp")
```

```
# 用 ( ) 包裹整个语句
weather_melt = (weather
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp")
)
```

## Python 数据结构

### 列表

```
my_list = ['a', 1, True, 3.14]
print(my_list)
```

['a', 1, True, 3.14]

```
# 获取第一个项目 - 索引 0
print(my_list[0])
```

a

```
my_list.append('appended a new value!')
print(my_list)
```

['zzzzz', 1, True, 3.14, 'appended a new value!']

### 元组

```
my_tuple = ('a', 1, True, 3.14)
print(my_tuple)
```

('a', 1, True, 3.14)

```
# 这会导致错误
my_tuple[0] = 'zzzzz'
```

TypeError: 'tuple' object does not support item assignment

### 字典

```
my_dict = {'fname': 'Daniel', 'lname': 'Chen'}
print(my_dict)
```

{'fname': 'Daniel', 'lname': 'Chen'}

```
# 获取字典中的所有键
print(my_dict.keys())
```

dict_keys(['fname', 'lname'])

```
# 获取字典中的所有值
print(my_dict.values())
```

dict_values(['Daniel', 'Chen'])

```
print(my_dict.items())
```

dict_items([('fname', 'Daniel'), ('lname', 'Chen')])

### 列表切片

```
# 从第一个值开始，每隔一个获取一个值
print(l[::2])
```

['one', 'three']

## 循环与列表推导式

### For 循环

```
# 一个用于迭代的示例值列表
l = [1, 2, 3]

# 编写一个 for 循环，打印该值及其平方值
for i in l:
    # 打印当前值
    print(f"the current value is: {i}")

    # 打印该值的平方
    print(f"its squared value is: {i*i}")

    # 循环结束，末尾的 \n 创建一个新行
    print("end of loop, going back to the top\n")
```

the current value is: 1
its squared value is: 1
end of loop, going back to the top

the current value is: 2
its squared value is: 4
end of loop, going back to the top

the current value is: 3
its squared value is: 9
end of loop, going back to the top

### 列表推导式

```
# 创建一个列表
l = [1, 2, 3, 4, 5]

# 用于存储新计算结果的列表
r = []

# 遍历列表
for i in l:
    # 将每个数字平方，并将新值添加到新列表中
    r.append(i ** 2)

print(r)
```

[1, 4, 9, 16, 25]

```
# 注意右侧的方括号
# 这将最终结果保存为一个列表
rc = [i ** 2 for i in l]
print(rc)
```

[1, 4, 9, 16, 25]

```
print(type(rc))
```

<class 'list'>

## 函数定义

### 基本函数

```
def empty_function():
    """这是一个带有文档字符串的空函数。
    这些文档字符串用于帮助记录函数。
    它们可以使用 3 个单引号或 3 个双引号创建。
    PEP-8 风格指南建议使用双引号。
    """
    pass  # 这个函数仍然什么都不做
```

```
def print_value():
    """只打印值 3"""
    print(3)
```

```
# 调用我们的 print_value 函数
print_value()
```

3

### 带参数的函数

```
def print_value(value):
    """打印传入参数 'value' 的值"""
    print(value)
```

```
print_value(3)
```

3

```
print_value("Hello!")
```

Hello!

### 多参数函数

```
def person(fname, lname):
    """一个接受 3 个值并打印它们的函数
    """
    print(fname)
    print(lname)
```

```
person('Daniel', 'Chen')
```

Daniel
Chen

### 返回值

```
def my_mean_2(x, y):
    """一个返回两个值平均值的函数
    """
    mean_value = (x + y) / 2
    return mean_value
```

```
m = my_mean_2(0, 10)
print(m)
```

5.0

### 默认参数

```
def my_mean_3(x, y, z=20):
    """一个参数 z 具有默认值的函数
    """
    # 你也可以直接返回值，而不必创建
    # 一个中间变量
    return (x + y + z) / 3
```

### 可变参数

```
def my_mean(*args):
    """计算任意数量值的平均值
    """
    # 将所有值相加
    sum = 0
    for i in args:
        sum += i
    return sum / len(args)
```

```
print(my_mean(0, 10))
```

5.0

```
print(my_mean(0, 50, 100))
```

50.0

```
print(my_mean(3, 10, 25, 2))
```

10.0

### 关键字参数

```
def greetings(welcome_word, **kwargs):
    """向一个人打印问候语，
    其中人的名字和姓氏由 kwargs 提供
    """
    print(welcome_word)
    print(kwargs.get('fname'))
    print(kwargs.get('lname'))
```

```
greetings('Hello!', fname='Daniel', lname='Chen')
```

Hello!
Daniel
Chen

import itertools
prod = itertools.product([1, 2, 3], ['a', 'b', 'c'])

for i in prod:
    print(i)

(1, 'a')
(1, 'b')
(1, 'c')
(2, 'a')
(2, 'b')
(2, 'c')
(3, 'a')
(3, 'b')
(3, 'c')

```
# 这将不会工作，因为我们已经使用了这个生成器
for i in prod:
    print(i)
```

```
# 创建一个新的生成器
prod = itertools.product([1, 2, 3], ['a', 'b', 'c'])
for i in prod:
    print(i)
```

(1, 'a')
(1, 'b')
(1, 'c')
(2, 'a')
(2, 'b')
(2, 'c')
(3, 'a')
(3, 'b')
(3, 'c')

```
import matplotlib.pyplot as plt

f, ax = plt.subplots()
```

```
import pandas as pd

df = pd.read_csv('data/concat_1.csv')
print(df)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | c2 | d2 |
| 3 | a3 | b3 | c3 | d3 |

```
a = df['A']
print(a)
```

0    a0
1    a1
2    a2
3    a3
Name: A, dtype: object

```
print(type(a))
```

<class 'pandas.core.series.Series'>

```
print(a.values)
```

['a0' 'a1' 'a2' 'a3']

```
print(type(a.values))
```

<class 'numpy.ndarray'>

```python
class Person(object):
    def __init__(self, fname, lname, age):
        self.fname = fname
        self.lname = lname
        self.age = age

    def celebrate_birthday(self):
        self.age += 1
        return(self)

ka = Person(fname='King', lname='Arthur', age=39)
```

```
import pandas as pd

dat = pd.read_csv("data/concat_1.csv")
print(dat)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | c2 | d2 |
| 3 | a3 | b3 | c3 | d3 |

```
subset = dat[["A", "C"]]
print(subset)
```

| | A | C |
|---|---|---|
| 0 | a0 | c0 |
| 1 | a1 | c1 |
| 2 | a2 | c2 |
| 3 | a3 | c3 |

```
# 这将触发警告
subset["new"] = ["bunch", "of", "new", "values"]
print(subset)
```

| | A | C | new |
|---|---|---|---|
| 0 | a0 | c0 | bunch |
| 1 | a1 | c1 | of |
| 2 | a2 | c2 | new |
| 3 | a3 | c3 | values |

/var/folders/2b/qckmp39n7qn1dh0tpcm8g89w0000gn/T/ipykernel_29772/4023129152.py:2: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy

```
subset["new"] = ["bunch", "of", "new", "values"]
```

```
subset = dat[["A", "C"]].copy() # 显式复制
print(subset)
```

| | A | C |
|---|---|---|
| 0 | a0 | c0 |
| 1 | a1 | c1 |
| 2 | a2 | c2 |
| 3 | a3 | c3 |

```
# 不再有警告！
subset["new"] = ["bunch", "of", "new", "values"]
print(subset)
```

| | A | C | new |
|---|---|---|---|
| 0 | a0 | c0 | bunch |
| 1 | a1 | c1 | of |
| 2 | a2 | c2 | new |
| 3 | a3 | c3 | values |

```
# 重置我们的数据
dat = pd.read_csv("data/concat_1.csv")
print(dat)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | c2 | d2 |
| 3 | a3 | b3 | c3 | d3 |

```
# 想要替换 c2 的值
# 筛选行并单独选择列
dat.loc[dat["C"] == "c2"]["C"] = "new value"

print(dat)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | c2 | d2 |
| 3 | a3 | b3 | c3 | d3 |

/var/folders/2b/qckmp39n7qn1dh0tpcm8g89w0000gn/T/ipykernel_29772/3306879196.py:3: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
dat.loc[dat["C"] == "c2"]["C"] = "new value"

```python
dat = pd.read_csv("data/concat_1.csv")
dat.loc[dat["C"] == "c2", ["C"] ] = "new value"
print(dat)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | new value | d2 |
| 3 | a3 | b3 | c3 | d3 |

```
class Person(object):
    def __init__(self, fname, lname, age):
        self.fname = fname
        self.lname = lname
        self.age = age

    def celebrate_birthday(self):
        self.age += 1
        return(self)
```

```
ka = Person(fname='King', lname='Arthur', age=39)
print(ka.age)
```

39

```
# 亚瑟王连续过了两次生日！
ka.celebrate_birthday().celebrate_birthday()
```

<__main__.Person at 0x1039903a0>

```
print(ka.age)
```

41

```
import pandas as pd

weather = pd.read_csv('data/weather.csv')
print(weather.head())
```

| | id | year | month | element | d1 | d2 | d3 | d4 | d5 | d6 | ... | d22 | d23 | d24 | d25 | d26 | d27 | d28 | d29 | d30 | d31 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | MX17004 | 2010 | 1 | tmax | NaN | NaN | NaN | NaN | NaN | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 27.8 | NaN |
| 1 | MX17004 | 2010 | 1 | tmin | NaN | NaN | NaN | NaN | NaN | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 14.5 | NaN |
| 2 | MX17004 | 2010 | 2 | tmax | NaN | 27.3 | 24.1 | NaN | NaN | NaN | ... | NaN | 29.9 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 3 | MX17004 | 2010 | 2 | tmin | NaN | 14.4 | 14.4 | NaN | NaN | NaN | ... | NaN | 10.7 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 4 | MX17004 | 2010 | 3 | tmax | NaN | NaN | NaN | NaN | 32.1 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

[5 rows x 35 columns]

```
weather_tidy = (
    weather
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp",
    )
    .pivot_table(
        index=["id", "year", "month", "day"],
        columns="element",
        values="temp",
    )
    .reset_index()
)

print(weather_tidy)
```

| element | id | year | month | day | tmax | tmin |
|---|---|---|---|---|---|---|
| 0 | MX17004 | 2010 | 1 | d30 | 27.8 | 14.5 |
| 1 | MX17004 | 2010 | 2 | d11 | 29.7 | 13.4 |
| 2 | MX17004 | 2010 | 2 | d2 | 27.3 | 14.4 |
| 3 | MX17004 | 2010 | 2 | d23 | 29.9 | 10.7 |
| 4 | MX17004 | 2010 | 2 | d3 | 24.1 | 14.4 |
| ... | ... | ... | ... | ... | ... | ... |
| 28 | MX17004 | 2010 | 11 | d27 | 27.7 | 14.2 |
| 29 | MX17004 | 2010 | 11 | d26 | 28.1 | 12.1 |
| 30 | MX17004 | 2010 | 11 | d4 | 27.2 | 12.0 |
| 31 | MX17004 | 2010 | 12 | d1 | 29.9 | 13.8 |
| 32 | MX17004 | 2010 | 12 | d6 | 27.8 | 10.5 |

[33 rows x 6 columns]

```
import pandas as pd
import numpy as np
import numba

def avg_2(x, y):
    return (x + y) / 2

@np.vectorize
def v_avg_2_mod(x, y):
    """计算平均值，除非 x 是 20
    和之前一样，但我们使用了 vectorize 装饰器
    """
    if (x == 20):
        return(np.NaN)
    else:
        return (x + y) / 2

@numba.vectorize
def v_avg_2_numba(x, y):
    """计算平均值，除非 x 是 20
    使用 numba 装饰器。
    """
    # 我们现在必须为函数添加类型信息
    if (int(x) == 20):
        return(np.NaN)
    else:
        return (x + y) / 2
```

```
df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

| | a | b |
|---|---|---|
| 0 | 10 | 20 |
| 1 | 20 | 30 |
| 2 | 30 | 40 |

```
%%timeit
avg_2(df['a'], df['b'])
```

67.1 µs ± 12.7 µs per loop (mean ± std. dev. of 7 runs, 10,000 loops each)

```
%%timeit
v_avg_2_mod(df['a'], df['b'])
```

16.6 µs ± 1.05 µs per loop (mean ± std. dev. of 7 runs, 100,000 loops each)

```
%%timeit
v_avg_2_numba(df['a'].values, df['b'].values)
```

3.92 µs ± 632 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)

```
s = 'I only know %d digits of pi' % 7
print(s)
```

I only know 7 digits of pi

```
print(
    "Some digits of %(cont)s: %(value).2f"
    % {"cont": "e", "value": 2.718}
)
```

Some digits of e: 2.72

```
# 通过索引多次使用变量
s = """Black Knight: 'Tis but a {0}.
King Arthur: A {0}? Your arm's off!
"""
print(s.format('scratch'))
```

Black Knight: 'Tis but a scratch.
King Arthur: A scratch? Your arm's off!

```
s = 'Hayden Planetarium Coordinates: {lat}, {lon}'
print(s.format(lat='40.7815° N', lon='73.9733° W'))
```

Hayden Planetarium Coordinates: 40.7815° N, 73.9733° W

```
print('Some digits of pi: {}'.format(3.14159265359))
```

Some digits of pi: 3.14159265359

```
print(
    "In 2005, Lu Chao of China recited {:,} digits of pi".format(67890)
)
```

2005年，中国的**卢超**背诵了圆周率的67,890位数字。

```python
# the 0 in {0:.4} and {0:.4%} refer to the 0 index in this format
# the .4 refers to how many decimal values, 4
# if we provide a %, it will format the decimal as a percentage
print(
    "I remember {0:.4} or {0:.4%} of what Lu Chao recited".format(
        7 / 67890
    )
)
```

我只记住了卢超背诵内容的0.0001031或0.0103%。

```python
# the first 0 refers to the index in this format
# the second 0 refers to the character to fill
# the 5 in this case refers to how many characters in total
# the d signals a digit will be used
# Pad the number with 0s so the entire string has 5 characters
print("My ID number is {0:05d}".format(42))
```

我的身份证号码是00042。

```python
my_num = 7

if my_num % 2 == 0:
    print("fizz")
elif my_num % 4 == 0:
    print("buzz")
else:
    print("Not multiple of 2 or 4.")
```

不是2或4的倍数。

```python
import pandas as pd

acs = pd.read_csv('data/acs_ny.csv')
print(acs.columns)
```

```
Index(['Acres', 'FamilyIncome', 'FamilyType', 'NumBedrooms', 'NumChildren',
       'NumPeople', 'NumRooms', 'NumUnits', 'NumVehicles', 'NumWorkers',
       'OwnRent', 'YearBuilt', 'HouseCosts', 'ElectricBill', 'FoodStamp',
       'HeatingFuel', 'Insurance', 'Language'],
      dtype='object')
```

```python
print(acs.head())
```

| | Acres | FamilyIncome | FamilyType | NumBedrooms | NumChildren | NumPeople |
|---|---|---|---|---|---|---|
| 0 | 1-10 | 150 | Married | 4 | 1 | 3 |
| 1 | 1-10 | 180 | Female Head | 3 | 2 | 4 |
| 2 | 1-10 | 280 | Female Head | 4 | 0 | 2 |
| 3 | 1-10 | 330 | Female Head | 2 | 1 | 2 |
| 4 | 1-10 | 330 | Male Head | 3 | 1 | 2 |

| | NumRooms | NumUnits | NumVehicles | NumWorkers | OwnRent | YearBuilt |
|---|---|---|---|---|---|---|
| 0 | 9 | Single detached | 1 | 0 | Mortgage | 1950-1959 |
| 1 | 6 | Single detached | 2 | 0 | Rented | Before 1939 |
| 2 | 8 | Single detached | 3 | 1 | Mortgage | 2000-2004 |
| 3 | 4 | Single detached | 1 | 0 | Rented | 1950-1959 |
| 4 | 5 | Single attached | 1 | 0 | Mortgage | Before 1939 |

| | HouseCosts | ElectricBill | FoodStamp | HeatingFuel | Insurance | Language |
|---|---|---|---|---|---|---|
| 0 | 1800 | 90 | No | Gas | 2500 | English |
| 1 | 850 | 90 | No | Oil | 0 | English |
| 2 | 2600 | 260 | No | Oil | 6600 | Other European |
| 3 | 1800 | 140 | No | Oil | 0 | English |
| 4 | 860 | 150 | No | Gas | 660 | Spanish |

```python
acs["ge150k"] = pd.cut(
    acs["FamilyIncome"],
    [0, 150000, acs["FamilyIncome"].max()],
    labels=[0, 1],
)

acs["ge150k_i"] = acs["ge150k"].astype(int)
print(acs["ge150k_i"].value_counts())
```

```
0    18294
1     4451
Name: ge150k_i, dtype: int64
```

```python
acs.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 22745 entries, 0 to 22744
Data columns (total 20 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   Acres             22745 non-null  object
 1   FamilyIncome      22745 non-null  int64 
 2   FamilyType        22745 non-null  object
 3   NumBedrooms       22745 non-null  int64 
 4   NumChildren       22745 non-null  int64 
 5   NumPeople         22745 non-null  int64 
 6   NumRooms          22745 non-null  int64 
 7   NumUnits          22745 non-null  object
 8   NumVehicles       22745 non-null  int64 
 9   NumWorkers        22745 non-null  int64 
 10  OwnRent           22745 non-null  object
 11  YearBuilt         22745 non-null  object
 12  HouseCosts        22745 non-null  int64 
 13  ElectricBill      22745 non-null  int64 
 14  FoodStamp         22745 non-null  object
 15  HeatingFuel       22745 non-null  object
 16  Insurance         22745 non-null  int64 
 17  Language          22745 non-null  object
 18  ge150k            22745 non-null  category
 19  ge150k_i          22745 non-null  int64 
dtypes: category(1), int64(11), object(8)
memory usage: 3.3+ MB
```

```python
acs_sub = acs[
    [
        "ge150k_i",
        "HouseCosts",
        "NumWorkers",
        "OwnRent",
        "NumBedrooms",
        "FamilyType",
    ]
].copy()

print(acs_sub)
```

| | ge150k_i | HouseCosts | NumWorkers | OwnRent | NumBedrooms | FamilyType |
|---|---|---|---|---|---|---|
| 0 | 0 | 1800 | 0 | Mortgage | 4 | Married |
| 1 | 0 | 850 | 0 | Rented | 3 | Female Head |
| 2 | 0 | 2600 | 1 | Mortgage | 4 | Female Head |
| 3 | 0 | 1800 | 0 | Rented | 2 | Female Head |
| 4 | 0 | 860 | 0 | Mortgage | 3 | Male Head |
| ... | ... | ... | ... | ... | ... | ... |
| 22740 | 1 | 1700 | 2 | Mortgage | 5 | Married |
| 22741 | 1 | 1300 | 2 | Mortgage | 4 | Married |
| 22742 | 1 | 410 | 3 | Mortgage | 4 | Married |
| 22743 | 1 | 1600 | 3 | Mortgage | 3 | Married |
| 22744 | 1 | 6500 | 2 | Mortgage | 4 | Married |

[22745 rows x 6 columns]

```python
import statsmodels.formula.api as smf

# we break up the formula string to fit on the page
model = smf.logit(
    "ge150k_i ~ HouseCosts + NumWorkers + OwnRent + NumBedrooms + FamilyType",
    data=acs_sub,
)

results = model.fit()
```

```
Optimization terminated successfully.
Current function value: 0.391651
Iterations 7
```

```python
print(results.summary())
```

```
Logit Regression Results
==============================================================================
Dep. Variable:              ge150k_i   No. Observations:                22745
Model:                          Logit   Df Residuals:                    22737
Method:                           MLE   Df Model:                            7
Date:                Thu, 01 Sep 2022   Pseudo R-squ.:                  0.2078
Time:                        01:57:02   Log-Likelihood:                -8908.1
converged:                       True   LL-Null:                       -11244.
Covariance Type:            nonrobust   LLR p-value:                     0.000
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     -5.8081      0.120    -48.456      0.000      -6.043      -5.573
OwnRent[T.Outright]  1.8276      0.208      8.782      0.000       1.420       2.236
OwnRent[T.Rented] -0.8763      0.101     -8.647      0.000      -1.075      -0.678
FamilyType[T.Male Head]  0.2874      0.150      1.913      0.056      -0.007       0.582
FamilyType[T.Married]  1.3877      0.088     15.781      0.000       1.215       1.560
HouseCosts     0.0007   1.72e-05     42.453      0.000       0.001       0.001
NumWorkers     0.5873      0.026     22.393      0.000       0.536       0.639
NumBedrooms    0.2365      0.017     13.985      0.000       0.203       0.270
==============================================================================
```

```python
import numpy as np

# exponentiate our results
odds_ratios = np.exp(results.params)
print(odds_ratios)
```

```
Intercept 0.003003
OwnRent[T.Outright] 6.219147
OwnRent[T.Rented] 0.416310
FamilyType[T.Male Head] 1.332901
FamilyType[T.Married] 4.005636
HouseCosts 1.000731
NumWorkers 1.799117
NumBedrooms 1.266852
dtype: float64
```

```python
print(acs.OwnRent.unique())
```

```
['Mortgage' 'Rented' 'Outright']
```

predictors = pd.get_dummies(acs_sub.iloc[:, 1:], drop_first=True)
print(predictors)

| | HouseCosts | NumWorkers | NumBedrooms | OwnRent_Outrigh | OwnRent_Rented |
|---|---|---|---|---|---|
| 0 | 1800 | 0 | 4 | 0 | 0 |
| 1 | 850 | 0 | 3 | 0 | 1 |
| 2 | 2600 | 1 | 4 | 0 | 0 |
| 3 | 1800 | 0 | 2 | 0 | 1 |
| 4 | 860 | 0 | 3 | 0 | 0 |
| ... | ... | ... | ... | ... | ... |
| 22740 | 1700 | 2 | 5 | 0 | 0 |
| 22741 | 1300 | 2 | 4 | 0 | 0 |
| 22742 | 410 | 3 | 4 | 0 | 0 |
| 22743 | 1600 | 3 | 3 | 0 | 0 |
| 22744 | 6500 | 2 | 4 | 0 | 0 |

| | FamilyType_Male Head | FamilyType_Married |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 0 | 0 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 1 | 0 |
| ... | ... | ... |
| 22740 | 0 | 1 |
| 22741 | 0 | 1 |
| 22742 | 0 | 1 |
| 22743 | 0 | 1 |
| 22744 | 0 | 1 |

[22745 行 x 7 列]

from sklearn import linear_model
lr = linear_model.LogisticRegression()

results = lr.fit(X = predictors, y = acs['ge150k_i'])

/Users/danielchen/.pyenv/versions/3.10.4/envs/pfe_book/lib/python3.10/site-packages/sklearn/linear_model/_logistic.py:444: ConvergenceWarning: lbfgs failed to converge (status=1):
STOP: TOTAL NO. of ITERATIONS REACHED LIMIT.

Increase the number of iterations (max_iter) or scale the data as shown in:
    https://scikit-learn.org/stable/modules/preprocessing.html
Please also refer to the documentation for alternative solver options:
    https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
    n_iter_i = _check_optimize_result(

print(results.coef_)

[[ 5.83764740e-04  7.29381775e-01  2.82543789e-01  7.03519146e-02
  -2.11748592e+00 -1.02984936e+00  2.50310160e-01]]

values = np.append(results.intercept_, results.coef_)

# 获取变量的名称
names = np.append("intercept", predictors.columns)

# 将所有内容放入一个带标签的数据框中
results = pd.DataFrame(
    values,
    index=names,
    columns=["coef"],  # 这里需要方括号
)

print(results)

                    coef
intercept        -4.820884
HouseCosts        0.000584
NumWorkers        0.729382
NumBedrooms       0.282544
OwnRent_Outright  0.070352
OwnRent_Rented   -2.117486
FamilyType_Male Head -1.029849
FamilyType_Married   0.250310

results['or'] = np.exp(results['coef'])
print(results)

| | coef | or |
|---|---|---|
| intercept | -4.820884 | 0.008060 |
| HouseCosts | 0.000584 | 1.000584 |
| NumWorkers | 0.729382 | 2.073798 |
| NumBedrooms | 0.282544 | 1.326500 |
| OwnRent_Outright | 0.070352 | 1.072886 |
| OwnRent_Rented | -2.117486 | 0.120334 |
| FamilyType_Male Head | -1.029849 | 0.357061 |
| FamilyType_Married | 0.250310 | 1.284424 |

library(MASS)

library(tidyverse)
library(tidymodels)

library(pscl)

# 加载小费数据
tips <- readr::read_csv("data/tips.csv")

# 加载泰坦尼克号数据
titanic <- readr::read_csv("data/titanic.csv")

# 选择列并删除缺失值
titanic_sub <- titanic %>%
  dplyr::select(survived, sex, age, embarked) %>%
  tidyr::drop_na()

# 加载 ACS 数据并修正数据类型
acs <- readr::read_csv("data/acs_ny.csv") %>%
  dplyr::mutate( # 数据加载方式与 pandas 不同
    NumChildren = as.integer(NumChildren),
    FamilyIncome = as.numeric(FamilyIncome),
    NumBedrooms = as.numeric(NumBedrooms),
    HouseCosts = as.numeric(HouseCosts),
    ElectricBill = as.numeric(ElectricBill),
    NumVehicles = as.numeric(NumVehicles)
  )

r_lm <- lm(tip ~ total_bill, data = tips)
print(summary(r_lm))

Call:
lm(formula = tip ~ total_bill, data = tips)

Residuals:
    Min      1Q  Median      3Q     Max 
-3.1982 -0.5652 -0.0974  0.4863  3.7434 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  0.920270   0.159735   5.761 2.53e-08 ***
total_bill   0.105025   0.007365  14.260  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 1.022 on 242 degrees of freedom
Multiple R-squared:  0.4566,	Adjusted R-squared:  0.4544 
F-statistic: 203.4 on 1 and 242 DF,  p-value: < 2.2e-16

r_lm %>%
  broom::tidy()

# A tibble: 2 x 5
  term        estimate std.error statistic  p.value
  <chr>          <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)   0.920     0.160      5.76 2.53e- 8
2 total_bill    0.105     0.00736   14.3   6.69e-34

r_lm2 <- lm(tip ~ total_bill + size, data = tips)
print(summary(r_lm2))

Call:
lm(formula = tip ~ total_bill + size, data = tips)

Residuals:
    Min      1Q  Median      3Q     Max 
-2.9279 -0.5547 -0.0852  0.5095  4.0425 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  0.668945   0.193609   3.455  0.00065 ***
total_bill  0.092713  0.009115  10.172  < 2e-16 ***
size        0.192598  0.085315   2.258  0.02487 *
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 1.014 on 241 degrees of freedom
Multiple R-squared:  0.4679,    Adjusted R-squared:  0.4635
F-statistic: 105.9 on 2 and 241 DF,  p-value: < 2.2e-16

r_lm2 %>%
  broom::tidy()

# A tibble: 3 x 5
  term        estimate std.error statistic  p.value
  <chr>          <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)   0.669     0.194      3.46 6.50e- 4
2 total_bill     0.0927    0.00911    10.2  1.88e-20
3 size           0.193     0.0853      2.26 2.49e- 2

r_lm3 <- lm(
  tip ~ total_bill + size + sex + smoker + day + time, data = tips
)
print(summary(r_lm3))

Call:
lm(formula = tip ~ total_bill + size + sex + smoker + day + time, 
    data = tips)

Residuals:
    Min      1Q  Median      3Q     Max 
-2.8475 -0.5729 -0.1026  0.4756  4.1076 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  0.803817   0.352702   2.279  0.0236 *  
total_bill   0.094487   0.009601   9.841  <2e-16 ***
size         0.175992   0.089528   1.966  0.0505 .  
sexMale     -0.032441   0.141612  -0.229  0.8190
smokerYes  -0.086408  0.146587 -0.589  0.5561
daySat     -0.121458  0.309742 -0.392  0.6953
daySun     -0.025481  0.321298 -0.079  0.9369
dayThur    -0.162259  0.393405 -0.412  0.6804
timeLunch   0.068129  0.444617  0.153  0.8783
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 1.024 on 235 degrees of freedom
Multiple R-squared:  0.4701,	Adjusted R-squared:  0.452
F-statistic: 26.06 on 8 and 235 DF,  p-value: < 2.2e-16

r_lm3 %>%
  broom::tidy()

# A tibble: 9 x 5
  term        estimate std.error statistic  p.value
  <chr>          <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)   0.804     0.353      2.28  2.36e- 2
2 total_bill     0.0945    0.00960    9.84  2.34e-19
3 size           0.176     0.0895     1.97  5.05e- 2
4 sexMale       -0.0324    0.142     -0.229 8.19e- 1
5 smokerYes     -0.0864    0.147     -0.589 5.56e- 1
6 daySat        -0.121     0.310     -0.392 6.95e- 1
7 daySun        -0.0255    0.321     -0.0793 9.37e- 1
8 dayThur       -0.162     0.393     -0.412 6.80e- 1
9 timeLunch      0.0681    0.445      0.153 8.78e- 1

# 拟合一个逻辑回归模型
r_logistic_glm <- glm(
  survived ~ sex + age + embarked,
  family = binomial (link = "logit"),
  data = titanic_sub
)

summary(r_logistic_glm)

Call:
glm(formula = survived ~ sex + age + embarked, family =
binomial(link = "logit"),     data = titanic_sub)

Deviance Residuals:
    Min       1Q   Median       3Q      Max  
-2.1185  -0.6498  -0.5972   0.7937   2.1977 

Coefficients:
            Estimate Std. Error z value Pr(>|z|)    
(Intercept)  2.204585   0.321796   6.851 7.34e-12 ***
sexmale      -2.475962   0.190807 -12.976  < 2e-16 ***
age          -0.008079   0.006550  -1.233  0.21746    
embarkedQ    -1.815592   0.535031  -3.393  0.00069 ***
embarkedS    -1.006949   0.236857  -4.251 2.13e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for binomial family taken to be 1)

    Null deviance: 960.90  on 711  degrees of freedom
Residual deviance: 726.08  on 707  degrees of freedom
AIC: 736.08

Number of Fisher Scoring iterations: 4

## 获取系数表并计算优势比
```r
res_r_glm <- r_logistic_glm %>%
  broom::tidy() %>%
  dplyr::mutate(odds = exp(estimate) %>% round(6))

res_r_glm
```

```
# A tibble: 5 x 6
  term          estimate std.error statistic  p.value  odds
  <chr>            <dbl>     <dbl>     <dbl>    <dbl> <dbl>
1 (Intercept)      2.20     0.322      6.85 7.34e-12  9.07
2 sexmale         -2.48     0.191    -13.0  1.67e-38 0.0841
3 age             -0.00808  0.00655   -1.23 2.17e- 1 0.992
4 embarkedQ       -1.82     0.535     -3.39 6.90e- 4 0.163
5 embarkedS       -1.01     0.237     -4.25 2.13e- 5 0.365
```

```r
poi <- glm(
  NumBedrooms ~ HouseCosts + OwnRent,
  family=poisson(link = "log"),
  data=acs
)
```

```r
summary(poi)
```

Call:
glm(formula = NumBedrooms ~ HouseCosts + OwnRent,
    family = poisson(link = "log"),  data = acs)

Deviance Residuals:
    Min       1Q   Median       3Q      Max  
-2.8300  -0.2815  -0.1293   0.2890   2.8142

Coefficients:
                Estimate Std. Error z value Pr(>|z|)    
(Intercept)    1.139e+00  6.158e-03 184.928  < 2e-16 ***
HouseCosts     6.217e-05  2.958e-06  21.017  < 2e-16 ***
OwnRentOutright -2.659e-01  5.131e-02  -5.182 2.19e-07 ***
OwnRentRented  -1.237e-01  1.237e-02  -9.996  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for poisson family taken to be 1)

Null deviance: 7479.9  on 22744  degrees of freedom
Residual deviance: 6839.2  on 22741  degrees of freedom
AIC: 76477

Number of Fisher Scoring iterations: 4

```r
poi %>%
  broom::tidy()
```

```
# A tibble: 4 x 5
  term                estimate std.error statistic  p.value
  <chr>                  <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)         1.14      0.00616     185.   0       
2 HouseCosts          0.0000622 0.00000296   21.0  4.60e-98
3 OwnRentOutright    -0.266     0.0513       -5.18 2.19e- 7
4 OwnRentRented      -0.124     0.0124      -10.0  1.58e-23
```

```r
od <- MASS::glm.nb(
  NumPeople ~ Acres + NumVehicles,
  data=acs,
  link=log
)
```

Warning in theta.ml(Y, mu, sum(w), w, limit = control$maxit, trace = control$trace > : iteration limit reached

Warning in theta.ml(Y, mu, sum(w), w, limit = control$maxit, trace = control$trace > : iteration limit reached

```r
summary(od)
```

Call:
MASS::glm.nb(formula = NumPeople ~ Acres + NumVehicles, data = acs,
    link = log, init.theta = 99662.32096)

Deviance Residuals:
    Min       1Q   Median       3Q      Max  
-1.3263  -0.7064  -0.1315   0.3153   5.3101  

Coefficients:
            Estimate Std. Error z value Pr(>|z|)    
(Intercept)  1.033460   0.012036   85.865  < 2e-16 ***
Acres10+    -0.025287   0.019301   -1.310  0.19    
AcresSub 1   0.050768   0.009143    5.553 2.81e-08 ***
NumVehicles  0.070067   0.003683   19.023  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for Negative Binomial(99662.32) family taken to be 1)

    Null deviance: 12127  on 22744  degrees of freedom
Residual deviance: 11754  on 22741  degrees of freedom
AIC: 80879

Number of Fisher Scoring iterations: 1

Theta: 99662
Std. Err.: 93669

Warning while fitting theta: iteration limit reached

2 x log-likelihood: -80869.33

```r
od %>%
  broom::tidy()
```

```
# A tibble: 4 x 5
  term          estimate std.error statistic  p.value
  <chr>            <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)     1.03      0.0120      85.9 0       
2 Acres10+       -0.0253    0.0193      -1.31 1.90e- 1
3 AcresSub 1      0.0508    0.00914      5.55 2.81e- 8
4 NumVehicles     0.0701    0.00368     19.0  1.10e-80
```

```r
pm <- glm(
  NumChildren ~ FamilyIncome + FamilyType + OwnRent,
  family = poisson(link="log"),
  data = acs
)
```

```r
pchisq(
  2 * (logLik(od) - logLik(pm)),
  df = 1,
  lower.tail = FALSE
)
```

'log Lik.' 1 (df=5)