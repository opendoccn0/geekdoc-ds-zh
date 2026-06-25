# Python、Pandas 和 Seaborn 生物数据探索：使用科学 Python 工具栈清洗、筛选、重塑和可视化复杂生物数据集



## 1 引言

### 1.1 动机

过去几年，我大部分职业生涯都在教授编程和生物信息学，主要面向生物科学领域的研究人员。正如你可能想象的那样，我的学生参与了许多不同领域的研究，处理着各种各样的生物数据。然而，无论是在众多课程还是研究机构中，一个主题总是以极高的可预测性反复出现：即组织、处理和可视化海量数据的需求。

当我们停下来思考时，这并不奇怪。所有形式的科学都依赖数据来提出和检验假设，因此这些是研究人员的基本工具。我认为，近期生物学领域对数据的特别关注可以归因于两个因素。首先，随着下一代测序技术的出现，数据集的规模增长到了每个人都清楚需要高效工具的地步。其次，计算在生物学中日益增长的应用——这包括编程，但也包括在研究中简单地使用软件——让我们许多人开始思考，还有什么其他工具可以让我们的生活更轻松。

本书是我尝试介绍我认为最适合处理和可视化生物数据的工具集。Python编程语言是一种优秀的、流行的通用编程语言，对于从事生物和生物信息学研究的人来说，可能无需介绍。然而，这门语言的真正优势在于其可用的库，而我们将要讨论的正是这些库的集合（在Python中称为*包*）。

#### 1.1.1 Python数据处理技术栈

我们特别关注四个包。在数据处理方面，我们有**pandas**，用于处理表格数据；以及**numpy**，用于处理数值数据。这两个包被设计为协同工作——pandas为我们提供了一套非常简洁的工具，用于读取、过滤、清理和重塑数据，而numpy则使用巧妙的编程技术来确保生成的代码运行迅速。

在数据可视化方面，我们有**matplotlib**，这是一个底层的通用绘图库；以及**seaborn**，这是一个用于绘制统计图表的高级库。同样，这两个包也被设计为协同工作。Seaborn允许我们用最少的代码创建复杂的图表，而matplotlib则允许我们在需要时进行底层操作，调整特定的图表元素。

总的来说，这四个包构成了一个功能极其强大的技术栈，用于执行数据处理和可视化。

#### 1.1.2 结构与涵盖内容

使用复杂工具有一个有用的原则，即只有大约20%的功能是完成你需要完成的80%任务所必需的。即使你选择不同的百分比，如果你思考一下你已经使用的计算工具，希望你会同意这个原则。如果我们使用文字处理器，有些功能——例如将文本加粗——我们一直在用，而有些——比如更改列表中的项目符号——我们很少需要。同样的原则也适用于生物信息学工具、编程语言和库。

本书大致分为四个部分。在第一部分，我们将介绍pandas，了解如何将数据导入Python，并学习其一些基本语法。在第二部分，我们将介绍seaborn，浏览各种可用的图表类型，并熟悉将数据列映射到图表方面的风格。在第三部分，我们将回到pandas，探讨一些更高级的主题，涉及数据的分组、分箱和重塑，并利用seaborn来查看结果。在最后一部分，我们将处理更具体的问题：如何绘制矩阵图，如何处理大型、碎片化的数据集，如何编写高性能代码，以及如何构建自定义图表类型。

在如何使用不同库的示例中，我们将穿插讨论数据可视化的最佳实践。这本身就是一个庞大的研究领域，因此我们只能触及最重要的几点，但关于有效使用颜色和网格的一些观察将会大有裨益。

你可能会注意到，这些部分中的章节长度差异很大。这仅仅是因为有些主题比其他主题更复杂。与其担心如何划分长章节，不如将相关材料放在一起更有意义。关于篇幅，你可能现在正掂量着这本书的重量（如果你有纸质版）或看着页数（如果你有电子版），并担心阅读它会是一场漫长的苦战。别担心！虽然这本书很厚，但这主要是因为它包含大量图表和代码示例，这两者都占据了很多页面空间。

#### 1.1.3 未涵盖的内容

也许编写技术书籍最重要的部分是决定省略什么。所以让我们快速提一下我们没有篇幅涵盖的几个主题。首先，我们不会讨论基础的Python编程——本书假设你了解基础知识，能够编写循环和调用函数。如果你是完全的初学者，请查看我的入门编程书籍*Python for Biologists*。

我们也不会涵盖任何基础生物学或生物信息学。在选择数据文件时，我特意挑选了应该易于理解的示例，因此只要你有生物学背景，就应该能理解它们。如果你知道生物体有基因组和物种名称，DNA由四种碱基组成，基因组是由小片段组装而成的，那么你可能就有足够的知识跟上进度。

两个通常与大数据集相关的巨大主题是统计学和机器学习。这两个主题都足够复杂，需要一整本书，甚至可能是一书架的书！因此，尽管我们将进行一些简单的统计测试，并大量使用描述性统计，但我们不会深入探讨——尽管我在最后一章提供了一些有用资源的链接。

我们也不会试图全面涵盖我们能制作的每一种图表的细微变体。如上所述，我们将专注于快速探索数据集并从中挖掘见解的技术，这要求我们主要坚持使用默认样式。

### 1.2 你的编程环境

Python编程语言的一个优点是，我们有如此多的环境选择来编写代码，从简单的文本编辑器到复杂的集成开发环境（IDE）。对于我们即将进行的编程类型，目前最好的环境无疑是Jupyter notebook。如果你已经熟悉Jupyter notebook，那么可以跳过本节的其余部分。如果你以前没有使用过，你需要知道的是，它是一个在网页浏览器中运行的交互式编程环境，允许我们创建包含文本、代码和图表的混合文档。它正迅速成为交互式出版物和可重复科学的标准，是一个非常值得学习的工具。

如果你还没有安装，安装Jupyter notebook以及本书所需所有包的最简单方法是安装Anaconda发行版：
https://www.anaconda.com/distribution/
请确保你获取的是Python 3版本。Jupyter notebook文档有一个快速入门指南：
https://jupyter.readthedocs.io/en/latest/content-quickstart.html

#### 1.2.1 包与版本

本书中的所有代码都是使用Python 3.7编写的。3.6版本也可以工作，但任何更旧的版本都缺少我们将依赖的某些功能。我们将使用的包处于相当快速的开发中，因此拥有较新的版本以避免冲突非常重要。对于本书，版本如下：

- pandas 1.0.3
- seaborn 0.10.0
- matplotlib 3.2

更新的版本可能可以正常工作，旧版本可能会产生奇怪的结果或错误。

### 1.3 格式约定

就我们在页面上看到的内容而言，这是一本相当复杂的书——我们混合了文本、代码、输出、图表和表格。因此，为了尽可能易于理解，我们将对每种类型的内容使用不同的格式。

Python代码将略微缩进，带有实线边框和浅蓝色背景。代码的纯文本输出格式相同，但背景为浅粉色。因此，一个代码示例及其输出将如下所示：

```
print("Hello world")
```

```
Hello world
```

代码和输出都使用等宽字体。对于较大的代码示例，我们经常会将语句——尤其是函数调用——拆分到多行，以使其更易于阅读。

因为我们将处理表格数据，代码的输出通常会以表格形式呈现。为了使这些表格更易于阅读，表格将如下所示：

| 物种 | 界 | 基因数量 |
|---|---|---|
| 100 Drosophila yakuba | 动物 | 16079 |
| 101 Tetraodon nigroviridis | 动物 | 27918 |
| 102 [Candida] glabrata | 真菌 | 5458 |
| 103 Yarrowia lipolytica CLIB122 | 真菌 | 7144 |
| 104 Kluyveromyces lactis | 真菌 | 5335 |

这种行为——代码的纯文本输出显示为纯文本，而表格输出显示为表格——与你在Jupyter notebook中运行示例时看到的行为一致。

在正文中，小段代码——通常是函数或变量名之类的东西——将以等宽字体和浅蓝色背景显示，像这样，以与主要代码示例匹配。特殊术语将以斜体书写，像这样，我们将使用粗体文本，像这样，用于强调和列名。

当我们有生成图表的代码时，图表将直接跟在代码后面——希望这一点是显而易见的。为了防止图表占用太多空间，我们将按需缩放它们，使其既不太大又易于阅读。我们不会试图让图表看起来很漂亮，而是会保持大多数样式的默认设置——因此你可能会注意到，例如，不同图表之间的标记大小不同，或者字体与本书其余部分使用的字体不匹配。这是有意为之，因为它将使我们能够保持代码尽可能简单，同时让图表类似于你自己运行示例时得到的结果。

#### 1.3.1 术语

我尝试在全书中使用美式英语，以匹配参数和函数名称。如果出现了任何英式拼写或习语，希望它们不会太分散注意力。

由于在编程和生物信息学中，我们使用 *graph* 一词来指代网络，因此我使用 *chart* 和 *plot* 来指代我们将要创建的图形。我们经常会讨论 *index* 的概念，它有两个常见的复数形式：*indexes* 和 *indices*——我使用了后者。

在撰写一本实用书籍时（我希望本书如此），使用哪种语气是个难题。应该是“我可以设置X轴标签”，“你可以设置X轴标签”，还是“我们可以设置X轴标签”？或者甚至是令人畏惧的被动语态：“X轴标签可以被设置”？对于本书，我决定沿用我习惯于面对面教学的协作语气。因此，就我们的目的而言，将是“我们可以设置X轴标签”。

#### 1.3.2 示例

本书中我们将讨论的大多数示例都需要相当多的代码才能运行，因为它们涉及在进行分析或可视化之前读取、清理和过滤数据。这给编写示例代码和配套示例文件带来了困难。如果我们将生成给定图形所需的全部代码放入文本中，那么本书的大部分内容将由重复的代码组成！另一方面，如果我们在每个示例中只放入最少的代码，那么将无法独立运行它们。

对于本书，我们将采用折衷方案。对于大型示例，我们将准备单独的Python文件。你可以从以下地址下载：

https://pythonforbiologists.com/datavis_examples

示例按章节组织到文件夹中。在阅读文本时，你会知道哪些示例有相关的Python文件，因为它们的第一行会有一个注释，其中包含文件名，如下所示：

```
# example.py

print("Hello world")
```

```
Hello world
```

这些示例文件将包含你在文本中看到的代码，以及开头的一个标准头部部分，该部分导入必要的模块并加载输入文件。这将使你能够专注于每个代码示例中有趣的部分，而无需反复查看大量相同的代码。在每个章节文件夹中，还有一个名为 *all.py* 的特殊文件，其中包含该章节的所有Python代码。如果你想复制某一行并用于自己的代码，这可能会很有用。

对于某些示例，我们将把过程分成几个代码片段。如果你想在自己的计算机上运行它们，可能需要按顺序执行几个不同的代码部分。这样做将是对你理解程度的一个很好的测试——如果你能弄清楚哪些代码片段应该按什么顺序运行，那么你很可能已经很好地掌握了这些材料！

几乎所有的代码示例都依赖于一个能够自动评估最后一行语句的环境。换句话说，我们不会像这样显式地打印输出：

```
print(2 + 2)
```

```
4
```

我们只会简单地评估它：

```
2 + 2
```

```
4
```

这对于pandas以正确的格式显示表格以及seaborn以正确的格式显示图形是必要的。如果你在Jupyter notebook中工作（强烈推荐），那么这些示例将按预期工作。

### 1.4 示例数据文件

由于本书非常注重实践，我们将广泛使用示例数据集。在选择要探索的数据集时，我们必须选择易于理解、不太大且能让我们展示所有可用工具的示例。那么，让我们来介绍它们。

#### 1.4.1 eukaryotes.tsv

这将是本书大部分内容的主要数据集，是NCBI编制的真核生物基因组序列摘要。原始数据可在此处获取：

ftp://ftp.ncbi.nlm.nih.gov/genomes/GENOME_REPORTS/eukaryotes.txt

但我们将使用一个经过轻微编辑的版本。当你下载示例文件时，你会在datasets文件夹中找到eukaryotes.tsv文件的副本。

正如你可能从文件名中猜到的，这是一个制表符分隔值文件，其中文件的每一行包含一个基因组的信息。每一行包含关于该基因组的9条信息。当我们以表格形式查看此文件时，这些将是列。它们是：

- 基因组所属物种的名称
- 物种所属的界
- 物种所属的纲
- 基因组的大小（以兆碱基为单位）
- 基因组的GC含量，即G或C碱基所占的百分比
- 基因组中预测的基因数量
- 基因组中预测的蛋白质数量
- 基因组发表的年份
- 基因组的组装状态

希望这些字段中的大多数都易于理解。唯一可能不熟悉的是组装状态。为了理解组装状态，你需要知道新测序的基因组需要经过一系列步骤，才能从原始的DNA读段转变为完成的基因组。首先，非常短的读段被组装成称为重叠群的中等长度序列。接下来，重叠群被组装成称为支架的更长序列。然后，支架被组装成染色体。最后，当基因组达到一定的完整性水平时，我们宣布它是一个完整的基因组。参与基因组组装的读者，希望他们能原谅这个对复杂领域的极度简化版本！

我们将在本书的过程中详细探讨这个数据集，因此在这里没有太多可说的。我们只想提到它很小（大约8000行），包含数值、时间和分类数据的混合，并且有很多缺失数据。

在本书的后面，我们将看到这个数据集的一个不同版本，它具有更复杂的格式，我们将用它来学习处理困难的数据文件。

#### 1.4.2 common_names.csv

这是一个非常简单的文件，存储了物种的学名以及对应的俗名（如果有的话）。它的格式非常简单：每一行包含一个学名和一个俗名，用逗号分隔。大约有14,000行。这个文件有一个非常有趣的特性：每个学名可能对应多个俗名。我们将使用这个文件来研究如何处理这个事实。

#### 1.4.3 contigs.csv

这个文件实际上是一个示例，展示了如何放大前一个文件中非常概括的描述之一。它包含了基因组组装第一步产生的每个重叠群的信息。文件中的每一行包含一个重叠群的信息，仅包含5条信息：

- 重叠群的名称（没有实际意义）
- 重叠群的长度（以碱基为单位）
- 重叠群的GC含量，即G或C碱基所占的比例
- 平均覆盖度，即每个碱基平均被测序了多少次
- 分类学注释，即该重叠群属于哪个门

与之前的数据集一样，这些是真实数据。它们取自一个旨在测序一种称为缓步动物的微观真核生物基因组的项目（后来发表在 https://doi.org/10.1073/pnas.1600338113）。进行分类学注释是为了识别原始DNA序列中的细菌污染物。

这个文件与真核生物基因组文件相比，带来了不同的挑战。它长得多，超过20,000行，因此需要不同的可视化方法。它还包含数值范围跨度非常大的列：重叠群的长度从两千碱基到一百五十万碱基不等。然而，它没有缺失数据。

#### 1.4.4 weather.csv

这个文件包含长期的天气记录——具体来说，是三个城市（伦敦、爱丁堡和柏林）的每日平均气温。每个城市每天一行，列包括：

- 城市名称
- 年份
- 月份
- 月份中的日期
- 一年中的第几天
- 当天的平均温度

这将是一个很好的示例，展示了一个包含非常长期趋势、只有单一测量值（温度）但有大量元数据（城市和日期）的文件。它相当大，包含大约60,000个测量值，涵盖了60年的数据。当我们将其与下一组文件结合使用时，它还将允许我们研究如何整合多个数据集。

#### 1.4.5 Berlin_daily_rain.csv, London_daily_rain.csv, Edinburgh_daily_rain.csv

这三个文件与weather.csv文件格式相似，有两个不同之处：每个文件只存储一个城市的信息，并且测量值不是温度而是降雨量。这将是我们示例中一个数据集分布在多个文件中的例子。

#### 1.4.6 london_rainfall.csv

这是自1960年以来伦敦月总降雨量的摘要。每一行包含一整年的信息，有十二列，每个月一列。这将是我们示例中一个宽格式数据文件的例子。

#### 1.4.7 fungi_genomes.csv

这个文件存储了30种不同真菌基因组中不同六碱基序列的比例。它是一个具有大量列的数据集示例，更像是一个矩阵而不是表格。每一行存储一个基因组的信息，包含物种和纲的名称，后面跟着4096列，每列对应一个六碱基序列（从AAAAAA到CCCCCC）。每个单元格中的数字是该特定六碱基序列在基因组中所占的比例。由于文件中包含了所有可能的六碱基序列，每一行的数字总和将始终为1。

## 2 pandas 简介

pandas 是我们在 Python 中处理表格数据的首选工具。所谓*表格数据*，我们指的是形状类似表格、具有行和列的数据。这涵盖了我们在生物信息学和生物学中遇到的绝大多数数据集——唯一的例外是像系统发育树或蛋白质相互作用网络这样的图状数据（即使这些数据，如果我们选择合适的表示方式，也常常可以存储为表格格式）。

我们在生物信息学中处理的许多文件类型都具有表格格式——例如 SAM（序列比对图）和 VCF（变异调用格式）文件，它们只是具有特定列和分隔符的表格数据示例。许多分析工具也以表格形式输出结果（命令行 BLAST 就是一个很好的例子）。然而，我们需要处理的大部分数据来自电子表格或数据库，最终会以 CSV（逗号分隔值）或 TSV（制表符分隔值）等格式呈现。

让我们从导入 pandas 模块开始。按照惯例，我们使用 `pd` 作为 pandas 的短别名，如下所示：

```
# you'll see this alias in documentation, examples, etc.
import pandas as pd
```

这意味着从现在起，当我们想引用 pandas 模块时，只需使用短名称 `pd`，这可以节省一些输入。

### 2.0.1 Series 和 dataframe 对象

我们将把大部分时间花在使用 pandas 处理两种不同的数据类型上。在实际应用中，我们几乎总是从现有文件中读取数据，但为了简单起见，我们将首先直接创建一些这些数据类型的示例。

我们需要了解的第一种类型是 `Series`。我们可以通过使用 `Series` 构造函数并传入一个值列表来创建一个：

```
pd.Series([1, 1, 2, 3, 5, 8, 13])
```

```
0     1
1     1
2     2
3     3
4     5
5     8
6    13
dtype: int64
```

`Series` 类似于 Python 列表，因为它是一个有序的值集合。然而，从上面的输出可以看出，它看起来并不特别像列表。这是因为它具有列表所没有的两个特性。首先，它有一个显式索引——左侧从 0 到 6 的数字。其次，它有一个类型（在 pandas 中这称为 `dtype`，是 *data type* 的缩写），在末尾给出——在本例中是 `int64`，因为数字是整数。dtype 名称中的 64 告诉我们 Python 使用 64 位精度存储这个数字——我们暂时不用担心这个。

如果我们传入的不是整数列表，而是浮点数列表：

```
pd.Series([3.1415, 2.7182, 1.4142])
```

```
0    3.1415
1    2.7182
2    1.4142
dtype: float64
```

或者字符串列表：

```
pd.Series(["apple", "banana", "orange"])
```

```
0    apple
1    banana
2    orange
dtype: object
```

我们可以看到索引保持不变（只是从零开始计数），但 dtype 发生了变化。注意在字符串示例中，dtype 是 `object`，而不是我们可能预期的 `str`。这是因为这些数据类型实际上是在 `numpy` 中定义的，而 `object` 是最通用的类型，pandas 默认将其用于字符串。在 pandas 的较新版本中，有一个特定的字符串数据类型，我们可以通过设置 `dtypes` 参数来告诉 pandas 使用它：

```
pd.Series(["apple", "banana", "orange"], dtype="string")
```

```
0    apple
1    banana
2    orange
dtype: string
```

注意输出中的 `dtype` 部分是如何变化的。我们现在不会深入探讨将文本存储为 `string` 而不是 `object` 的优势；只需说，现在养成这个习惯可以防止将来出现问题。

当查看 Python 对 series 的表示时，如上面的示例所示，很容易将其想象成一个有两列的小表格。然而，这可能会产生误导——不要将索引视为表格中的一列，而是视为 series 中值的标签集合。

如果我们把几个 series 对象放在一起，就会得到一个不同类型的对象——`DataFrame`。在 pandas 中创建 dataframe 有很多种方法——这里我们将向 `DataFrame` 构造函数传递一个字典，其中键是列名，值是 series 对象：

```
# simple_dataframe.py

s1 = pd.Series(["a", "b", "c", "d"], dtype="string")
s2 = pd.Series([2, 4, 8, 16])
pd.DataFrame({"letter": s1, "number": s2})
```

| | letter | number |
|---|---|---|
| 0 | a | 2 |
| 1 | b | 4 |
| 2 | c | 8 |
| 3 | d | 16 |

正如我们在引言中提到的，至少在 Jupyter notebook 环境中工作时，很容易区分 series 和 dataframe。Series 对象显示为纯文本，而 dataframes 显示为表格。

就像创建 series 一样，当我们创建 dataframe 时，左侧会有一个显式索引。重要的是要记住，这实际上不是一列——再次强调，将其视为 dataframe 中行的标签集合。

当我们显示 dataframe 时，pandas 不会显示数据类型，但我们可以显式查看它们：

```
df = pd.DataFrame({"letter": s1, "number": s2})
df.dtypes
```

```
letter     string
number      int64
dtype: object
```

注意 `dtypes` 是 `DataFrame` 对象的一个属性，因此在输入时我们不使用括号。正如预期的那样，我们的 letter 列的数据类型是 `string`（因为我们指定了），而 number 列的数据类型是整数（因为 pandas 正确地猜测了）。

对于 dataframe 的名称，我们使用了相当通用的名称 `df`。这是 pandas 文档中普遍使用的另一个惯例，因此最好习惯它。

### 2.0.2 从文件读取数据

在上面的示例中，我们通过直接调用构造函数创建了 series 和 dataframe 对象。然而，在实际应用中，我们几乎总是通过读取文件来创建 dataframe。让我们读取之前看到的真核生物基因组摘要文件。

在 pandas 中读取纯文本文件的函数是 `read_csv`。它有很多选项，但对于这个特定的数据文件，我们可以将大多数选项保留为默认值。唯一的复杂之处在于我们的数据文件是制表符分隔而不是逗号分隔的。因此，我们需要传递 `sep` 参数（separator 的缩写）来告诉 pandas 我们的数据是制表符分隔的：

```
# read_file.py

euk = pd.read_csv("eukaryotes.tsv", sep="\t")
euk
```

| | Species | Kingdom | Class | Size (Mb) | GC% | Number of genes | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|---|---|
| 0 | Emiliana huxleyi CCMP1516 | Protists | Other Protists | 167.676 | 64.5 | 38549 | 38554 | 2013 | Scaffold |
| 1 | Arabidopsis thaliana | Plants | Land Plants | 119.669 | 36.0529 | 38311 | 48265 | 2001 | Chromosome |
| 2 | Glycine max | Plants | Land Plants | 979.046 | 35.1153 | 59847 | 71219 | 2010 | Chromosome |
| 3 | Medicago truncatula | Plants | Land Plants | 412.924 | 34.047 | 37603 | 41939 | 2011 | Chromosome |
| 4 | Solanum lycopersicum | Plants | Land Plants | 828.349 | 35.6991 | 31200 | 37660 | 2010 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 8297 | Saccharomyces cerevisiae | Fungi | Ascomycetes | 3.99392 | 38.2 | ... | ... | 2017 | Scaffold |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | 0.586761 | 38.5921 | 155 | 298 | 1992 | Chromosome |
| 8299 | Saccharomyces cerevisiae | Fungi | Ascomycetes | 12.0204 | 38.2971 | - | - | 2018 | Chromosome |
| 8300 | Saccharomyces cerevisiae | Fungi | Ascomycetes | 11.9609 | 38.2413 | - | - | 2018 | Chromosome |
| 8301 | Saccharomyces cerevisiae | Fungi | Ascomycetes | 11.8207 | 38.2536 | - | - | 2018 | Chromosome |

既然我们正在处理真实数据，我们将停止使用通用的 `df` 变量名，而是选择更具描述性的名称。我们将使用变量名 `euk`（eukaryotes 的缩写）来表示这个数据集。尽管上面代码的输出比我们最初的示例大得多，但我们可以看到它具有相同的结构，只是有更多的行和列。

就像之前一样，我们看到的是一个表格，顶部有列名，左侧有索引。在这种情况下，列名来自文件本身——`read_csv` 假设文件的第一行是列名——因此我们不必指定它们。就像之前一样，索引只是从零开始计数。我们可以将其视为原始文件中每一行的编号。

因为有这么多行和列，pandas 只显示 `DataFrame` 的开头和结尾。我们在中间看到一行全是点——这只是一个占位符，代表所有未显示的行。对于大型 dataframe，pandas 会在输出末尾告诉我们有多少行和列。

因为在这个 dataframe 中我们有相当多的列，当全部显示时文本会变得非常小。为了便于阅读，在本书中我们经常只显示较少的列，如下所示：

```
euk
```

| | 物种 | 界 | ... | 发布年份 | 组装状态 |
|---|---|---|---|---|---|
| 0 | 赫氏颗石藻 CCMP1516 | 原生生物 | ... | 2013 | 脚手架 |
| 1 | 拟南芥 | 植物 | ... | 2001 | 染色体 |
| 2 | 大豆 | 植物 | ... | 2010 | 染色体 |
| 3 | 截形苜蓿 | 植物 | ... | 2011 | 染色体 |
| 4 | 番茄 | 植物 | ... | 2010 | 染色体 |
| ... | ... | ... | ... | ... | ... |
| 8297 | 酿酒酵母 | 真菌 | ... | 2017 | 脚手架 |
| 8298 | 酿酒酵母 | 真菌 | ... | 1992 | 染色体 |
| 8299 | 酿酒酵母 | 真菌 | ... | 2018 | 染色体 |
| 8300 | 酿酒酵母 | 真菌 | ... | 2018 | 染色体 |
| 8301 | 酿酒酵母 | 真菌 | ... | 2018 | 染色体 |

就像之前一样，我们有一行点来表示有一些行没有被显示。我们还有一列点来表示中间未显示的列。

请注意，为了查看 `DataFrame`，我们只是通过将变量名 `df` 放在代码的最后一行来对其求值。如果我们改为打印它：

```
print(euk)
```

```
          Species  Kingdom  ...  Publication year  \n0   Emiliania huxleyi CCMP1516  Protists  ...              2013   
1           Arabidopsis thaliana    Plants  ...              2001   
2                   Glycine max    Plants  ...              2010   
3             Medicago truncatula    Plants  ...              2011   
4             Solanum lycopersicum    Plants  ...              2010   
...                         ...      ...  ...                ...   
8297      Saccharomyces cerevisiae     Fungi  ...              2017   
8298      Saccharomyces cerevisiae     Fungi  ...              1992   
8299      Saccharomyces cerevisiae     Fungi  ...              2018   
8300      Saccharomyces cerevisiae     Fungi  ...              2018   
8301      Saccharomyces cerevisiae     Fungi  ...              2018   

       Assembly status
0              Scaffold
1            Chromosome
2            Chromosome
3            Chromosome
4            Chromosome
...                ...
8297           Scaffold
8298         Chromosome
8299         Chromosome
8300         Chromosome
8301         Chromosome

[8302 rows x 9 columns]
```

我们得到的输出略有不同，根据我们的环境，可能更难阅读。

### 2.0.3 探索数据框

现在我们已经将一个数据框存储在 `euk` 变量中，我们可以对它使用一些有用的函数和方法。我们已经见过 `dtypes` 属性，它告诉我们每一列的数据类型：

```
euk.dtypes
```

```
Species                     object
Kingdom                     object
Class                       object
Size (Mb)                   float64
GC%                         object
Number of genes             object
Number of proteins          object
Publication year            int64
Assembly status             object
dtype: object
```

就像我们创建序列对象时一样，文本数据最终会得到 `object` 数据类型，因此我们需要指定这些列应存储为字符串。`read_csv` 的 `dtype` 参数允许我们提供一个字典，将列名映射到我们想要的类型。我们可以直接在调用 `read_csv` 时提供这个字典，但在这个例子中，我们将它存储为一个变量，以便稍后重用：

```
my_types = {
    "Species": "string",
    "Kingdom": "string",
    "Class": "string",
    "Assembly status": "string",
}

euk = pd.read_csv("eukaryotes.tsv", sep="\t", dtype=my_types)
```

现在当我们查看数据类型时：

```
euk.dtypes
```

```
Species                     string
Kingdom                     string
Class                       string
Size (Mb)                   float64
GC%                         object
Number of genes             object
Number of proteins          object
Publication year            int64
Assembly status             string
dtype: object
```

包含文本数据的列已正确存储为字符串。

仍然看起来不正确的列是 **GC%**、**基因数量** 和 **蛋白质数量**。我们知道这些列包含数字，但为什么它们被存储为 `object`？回想一下我们对输入文件的描述，这三列中的一些值是缺失的，并且这些缺失值在文件中由占位符 `-` 表示。我们实际上可以通过查看数据框的最后几行来看到一些例子，我们可以通过调用 `tail` 来做到这一点：

```
euk.tail()
```

| | 物种 | 界 | 纲 | 大小 (Mb) | GC% | 基因数量 | 蛋白质数量 | 发布年份 | 组装状态 |
|---|---|---|---|---|---|---|---|---|---|
| 8297 | 酿酒酵母 | 真菌 | 子囊菌纲 | 3.993920 | 38.2 | - | - | 2017 | 脚手架 |
| 8298 | 酿酒酵母 | 真菌 | 子囊菌纲 | 0.586761 | 38.5921 | 155 | 298 | 1992 | 染色体 |
| 8299 | 酿酒酵母 | 真菌 | 子囊菌纲 | 12.020400 | 38.2971 | - | - | 2018 | 染色体 |
| 8300 | 酿酒酵母 | 真菌 | 子囊菌纲 | 11.960900 | 38.2413 | - | - | 2018 | 染色体 |
| 8301 | 酿酒酵母 | 真菌 | 子囊菌纲 | 11.820700 | 38.2536 | - | - | 2018 | 染色体 |

我们看到，对于文件中的最后几个基因组，基因和蛋白质的数量是缺失的，所以我们看到的是 `-` 而不是数字。问题在于 pandas 不知道 `-` 表示缺失数据。

如何解决这个问题？我们可以编辑文件并删除所有具有缺失数据的行，但这也会丢弃许多有用的数据。我们可以编辑文件，将所有破折号替换为零（我们可以很容易地使用 Python 本身来完成），但这似乎具有误导性——这些基因组并非*没有*基因或蛋白质，而是具有*未知*数量的基因和蛋白质。

所以最好的做法是告诉 pandas 破折号符号表示缺失数据。看看当我们再次读取数据文件时会发生什么，这次使用 `read_csv` 的 `na_values` 参数。要使用 `na_values`，我们创建一个字符串列表，这些字符串我们希望在输入文件中表示缺失数据——在这个例子中，它只是字符串 '-' 的列表：

```
euk = pd.read_csv("eukaryotes.tsv", sep="\t", dtype=my_types, na_values=["-"])
```

现在当我们再次查看最后几行时：

```
euk.tail()
```

| | 物种 | 界 | 纲 | 大小 (Mb) | GC% | 基因数量 | 蛋白质数量 | 发布年份 | 组装状态 |
|---|---|---|---|---|---|---|---|---|---|
| 8297 | 酿酒酵母 | 真菌 | 子囊菌纲 | 3.993920 | 38.2000 | NaN | NaN | 2017 | 脚手架 |
| 8298 | 酿酒酵母 | 真菌 | 子囊菌纲 | 0.586761 | 38.5921 | 155.0 | 298.0 | 1992 | 染色体 |
| 8299 | 酿酒酵母 | 真菌 | 子囊菌纲 | 12.020400 | 38.2971 | NaN | NaN | 2018 | 染色体 |
| 8300 | 酿酒酵母 | 真菌 | 子囊菌纲 | 11.960900 | 38.2413 | NaN | NaN | 2018 | 染色体 |
| 8301 | 酿酒酵母 | 真菌 | 子囊菌纲 | 11.820700 | 38.2536 | NaN | NaN | 2018 | 染色体 |

在 **基因数量** 和 **蛋白质数量** 列中，它现在显示的是特殊值 `NaN`，而不是破折号符号。这是 Not a Number 的缩写，是 pandas 表示缺失数据的方式，无论原始文件中是如何表示的。这种处理缺失数据的方法给了我们最大的灵活性：我们不必删除行或填充任何任意值，pandas 将能够以有用的方式使用缺失数据信息，我们很快就会看到。

查看上面更新后的数据框，我们注意到另一件事：**基因数量** 和 **蛋白质数量** 列中的值显示为浮点数而不是整数（`155.0` 而不是 `155`）。查看 `dtype` 的输出确认它们具有 `float64` 数据类型：

```
euk.dtypes
```

```
Species              string
Kingdom              string
Class                string
Size (Mb)           float64
GC%                 float64
Number of genes     float64
Number of proteins  float64
Publication year      int64
Assembly status      string
dtype: object
```

造成这种情况的原因是，由于历史原因，pandas 假定任何包含缺失数据的数值列都必须是浮点数。这种行为在未来版本的 pandas 中可能会改变，但目前我们必须显式地指定数据类型。为此，我们只需将这些列添加到我们的 `dtype` 字典中：

```
# read_file_with_types.py

my_types = {
    "Species": "string",
    "Kingdom": "string",
    "Class": "string",
    "Assembly status": "string",
    "Number of genes": "Int64",
    "Number of proteins": "Int64",
}

euk = pd.read_csv("eukaryotes.tsv", sep="\t", dtype=my_types, na_values=["-"])
```

现在我们可以最后看一下我们的数据类型：

```
euk.dtypes
```

物种                     string
界                       string
纲                       string
大小 (Mb)                float64
GC%                      float64
基因数量                 Int64
蛋白质数量               Int64
发表年份                 int64
组装状态                 string
dtype: object

并验证所有列是否都以正确的类型存储。这看起来只是为了将数据文件加载到 pandas 中就要做很多工作！但我们想要对这个文件进行的所有分析都依赖于数据具有正确的类型，因此在开始时完成这项工作将使我们后续的工作更轻松。如果你足够幸运，正在处理一个没有缺失数据的更简单的数据文件，你的代码将会简洁得多。

现在我们已经有了具有正确类型的数据框，我们可以用它做什么呢？

我们可以通过调用 `info` 方法获取关于各列的更多信息：

```
euk.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 8302 entries, 0 to 8301
Data columns (total 9 columns):
 #   Column              Non-Null Count  Dtype 
---  ------              --------------  ----- 
 0   Species             8302 non-null   string
 1   Kingdom             8302 non-null   string
 2   Class               8302 non-null   string
 3   Size (Mb)           8302 non-null   float64
 4   GC%                 7895 non-null   float64
 5   Number of genes     2372 non-null   Int64 
 6   Number of proteins  2371 non-null   Int64 
 7   Publication year    8302 non-null   int64 
 8   Assembly status     8302 non-null   string
dtypes: Int64(2), float64(2), int64(1), string(4)
memory usage: 600.1 KB
```

这将告诉我们更多从上到下的信息：

- 对象是什么类（一个 `DataFrame`）
- 索引是什么样子的（一个从 0 到 8301 的范围）
- 我们有多少数据列
- 对于每一列，有多少值及其数据类型
- 每种数据类型有多少列的摘要
- 对象占用多少内存（我们将在未来的章节中详细介绍）

请注意 **基因数量** 和 **发表年份** 数据类型之间的细微差别。**基因数量** 的数据类型是 `Int64`，其中的 `I` 是大写的，而 **发表年份** 是 `int64`，其中的 `i` 是小写的。这是因为 **发表年份** 列中没有缺失值。

为了获取关于不同列内容的更多信息，我们可以尝试 `describe` 方法：

```
euk.describe()
```

| | 大小 (Mb) | GC% | 基因数量 | 蛋白质数量 | 发表年份 |
|---|---|---|---|---|---|
| count | 8302.000000 | 7895.000000 | 2372.000000 | 2371.000000 | 8302.000000 |
| mean | 401.918437 | 43.230469 | 15098.307336 | 17137.252636 | 2015.849313 |
| std | 1111.538289 | 7.998250 | 11505.437961 | 14735.085888 | 2.924305 |
| min | 0.011236 | 3.100000 | 3.000000 | 3.000000 | 1992.000000 |
| 25% | 19.249775 | 38.219700 | 7361.500000 | 7010.500000 | 2015.000000 |
| 50% | 39.559700 | 42.700000 | 11998.500000 | 12051.000000 | 2017.000000 |
| 75% | 258.848000 | 49.000000 | 18303.500000 | 21671.000000 | 2018.000000 |
| max | 32396.400000 | 73.500000 | 119453.000000 | 123467.000000 | 2019.000000 |

这将为我们提供所有数值列的描述性统计信息，包括值的数量、均值和标准差、最小值和最大值以及四分位数。

由于我们的数据框有太多行，不方便全部显示，因此能够只查看前几行或后几行会很有用。我们可以使用 `head` 和 `tail` 方法来实现这一点，这两个方法都接受一个参数来指定我们想要查看的行数：

```
# 显示前三行
euk.head(3)
```

| | 物种 | 界 | ... | 发表年份 | 组装状态 |
|---|---|---|---|---|---|
| 0 | Emiliana huxleyi CCMP1516 | 原生生物 | ... | 2013 | Scaffold |
| 1 | Arabidopsis thaliana | 植物 | ... | 2001 | Chromosome |
| 2 | Glycine max | 植物 | ... | 2010 | Chromosome |

最后，让我们注意一下 Python 的一些内置函数可以很好地与 `DataFrame` 对象一起使用。如果我们想检查我们正在处理的对象类型，我们可以随时使用 `type` 函数：

```
type(euk)
```

```
pandas.core.frame.DataFrame
```

如果我们想知道有多少行，我们可以使用 `len` 函数：

```
len(euk)
```

```
8302
```

### 2.1 关于列名的说明

在为数据框中的列命名时，有两种思路。一种是我们应该让它们尽可能短，并移除任何空格或大写字母。我们可以在 pandas 中轻松更改列名，可以在调用 `read_csv` 时设置 `names` 参数：

```
# read_file_with_names.py

my_types = {
    "Species": "string", "Kingdom": "string", "Class": "string", "Assembly status": "string",
    "Number of genes": "Int64", "Number of proteins": "Int64",
}

my_names = [
    "species", "kingdom", "class", "size", "gc", "genes",
    "proteins", "year", "status",
]

pd.read_csv(
    "eukaryotes.tsv",
    sep="\t",
    dtype=my_types,
    na_values=["-"],
    names=my_names,
).head()
```

| | species | kingdom | class | size | gc | genes | proteins | year | status |
|---|---|---|---|---|---|---|---|---|---|
| 0 | Species | Kingdom | Class | Size (Mb) | GC% | Number of genes | Number of proteins | Publication year | Assembly status |
| 1 | Emiliania huxleyi CCMP1516 | Protists | Other Protists | 167.676 | 64.5 | 38549 | 38554 | 2013 | Scaffold |
| 2 | Arabidopsis thaliana | Plants | Land Plants | 119.669 | 36.0529 | 38311 | 48265 | 2001 | Chromosome |
| 3 | Glycine max | Plants | Land Plants | 979.046 | 35.1153 | 59847 | 71219 | 2010 | Chromosome |
| 4 | Medicago truncatula | Plants | Land Plants | 412.924 | 34.047 | 37603 | 41939 | 2011 | Chromosome |

或者通过设置现有 DataFrame 的 `columns` 属性：

```
df = pd.read_csv(
    "eukaryotes.tsv",
    sep="\t",
    na_values=["-"],
    dtype={"Number of genes": "Int64", "Number of proteins": "Int64"},
)

df.columns = my_names
df.head()
```

| | species | kingdom | class | size | gc | genes | proteins | year | status |
|---|---|---|---|---|---|---|---|---|---|
| 0 | Emiliania huxleyi CCMP1516 | Protists | Other Protists | 167.676 | 64.5000 | 38549 | 38554 | 2013 | Scaffold |
| 1 | Arabidopsis thaliana | Plants | Land Plants | 119.669 | 36.0529 | 38311 | 48265 | 2001 | Chromosome |
| 2 | Glycine max | Plants | Land Plants | 979.046 | 35.1153 | 59847 | 71219 | 2010 | Chromosome |
| 3 | Medicago truncatula | Plants | Land Plants | 412.924 | 34.0470 | 37603 | 41939 | 2011 | Chromosome |
| 4 | Solanum lycopersicum | Plants | Land Plants | 828.349 | 35.6991 | 31200 | 37660 | 2010 | Chromosome |

以这种风格命名列的优点是它们非常容易快速输入。正如我们将在本书的其余部分看到的，我们编写的大部分代码都涉及引用列，因此让它们更容易输入是一个诱人的前景。

然而，这种方法有一个缺点：当我们制作摘要表或图表时，将使用 DataFrame 中的列名。如果我们让列名非常简洁，那么最终得到的图表和表格可能只有对源数据非常熟悉的读者才能理解。你只需瞥一眼上面的表格就能看出问题：它是在说 *拟南芥* 的基因组大约是 120 个碱基、千碱基、兆碱基还是吉碱基？还是说单个基因组副本的分子量约为 120 kDa，或者展开的染色体总长度约为 120 毫米？基因组的 GC 含量是大约 36%，还是总共有 3600 万个 G 和 C 核苷酸？年份列告诉我们的是基因组测序开始的时间、基因组发表的时间、最后更新的时间，还是它进化的时间？

其中一些可能很明显，这取决于你的背景，但在现实世界的数据集中，通常会存在歧义，当你想向其他人展示图表或表格时，这种歧义往往尤其明显。因此，为了本书的目的，我们将使用描述性的列名，即使输入起来需要稍长一点的时间。这在大多数情况下还有一个额外的好处，就是使代码更具可读性。

### 2.2 总结

既然我们已经知道如何将数据以正确的数据类型和格式导入 pandas，我们就可以开始探索数据了。为了避免在每个示例中重复读取数据文件的代码，后续章节的代码将假设 `euk` 数据框已经存储在内存中。

在开发本章读取真核生物基因组数据集的代码时，我们尽可能使用了整数数据类型。对于后续章节将要探讨的某些类型的分析，我们偶尔需要将这些整数转换回浮点数。我们会在遇到这些情况时进行解释。

为了保持简单，我们选择了一个格式相当直接的数据文件。在后续章节中，我们将看到更复杂的数据文件示例，以及如何将它们导入 pandas。

#### 2.2.1 编码错误

我们在现实世界中遇到的读取数据文件最常见的障碍是编码错误。默认情况下，pandas 会假设你的数据文件是 `UTF-8` 格式。某些类型的字符可能会导致此假设失败；如果你在读取数据文件时遇到 `UnicodeDecodeError`，请尝试在 `read_csv` 函数调用中添加 `encoding='latin1'`。

#### 2.2.2 读取 Excel 文件

一个常见的情况是读取 Excel 格式的文件。幸运的是，pandas 可以轻松处理这个问题——有一个 `read_excel` 函数，其行为与 `read_csv` 非常相似，并共享许多相同的参数。读取 Excel 文件的主要复杂性在于它们可以包含多个工作表，因此我们通常需要指定要导入哪一个。

## 3 使用 Series

### 3.1 使用列

在我们最初的简单示例中，我们通过组合多个 Series 对象创建了一个数据框对象，每个 Series 对象都成为数据框中的一列。现在我们有了一个显示真实数据的数据框，我们可以反其道而行之——从数据框中提取单个列将给我们一个 Series。要提取单个列，我们只需将列名作为字符串放在方括号内：

```
euk["Size (Mb)"]
```

```
0        167.676000
1        119.669000
2        979.046000
3        412.924000
4        828.349000
         ...
8297       3.993920
8298       0.586761
8299      12.020400
8300      11.960900
8301      11.820700
Name: Size (Mb), Length: 8302, dtype: float64
```

注意这里的特殊语法。如果我们在普通的 Python 程序中看到这一行，我们可能会猜测 `euk` 是一个字典，我们正在获取键 `size` 的值。但因为 `euk` 是一个 pandas `DataFrame` 对象，我们知道这个表达式的输出将是一个 Series。就像我们之前手动创建的简单 Series 一样，这个 Series 有一个 dtype 和一个索引，而且因为它很长，我们只看到第一个和最后一个值，中间用 `...` 表示未显示的值。

如果你查看任何 pandas 文档，你可能会注意到，对于短变量名，我们也可以使用点语法来引用单个列：

```
euk.Kingdom
```

```
0        Protists
1          Plants
2          Plants
3          Plants
4          Plants
         ...
8297        Fungi
8298        Fungi
8299        Fungi
8300        Fungi
8301        Fungi
Name: Kingdom, Length: 8302, dtype: string
```

尽管这非常方便，但本书不会使用这种语法，因为：

- 它并非适用于所有情况（例如，我们不能用它来引用 **Size (Mb)**，因为它包含空格）
- 当我们想要引用多个列时（我们稍后会这样做），它不适用
- 当我们需要传递列名作为函数参数时，它不适用

因此，我们将坚持使用更明确的语法，即把列名作为字符串给出。

一旦我们以这种方式提取了一个 Series，我们可以通过将其存储在变量中来使其更便于使用：

```
sizes = euk["Size (Mb)"]
```

我们之前说过，Series 就像一个值列表，我们可以在很多方面像使用列表一样使用它：

```
# iterate_over_series.py

sizes = euk["Size (Mb)"]

# 在循环中使用 Series 的前十个值
for s in sizes[:10]:
    print("one size is " + str(s) + " Megabases")
```

```
one size is 167.676 Megabases
one size is 119.669 Megabases
one size is 979.046 Megabases
one size is 412.92400000000004 Megabases
one size is 828.3489999999997 Megabases
one size is 4006.12 Megabases
one size is 374.423 Megabases
one size is 14547.3 Megabases
one size is 12.1571 Megabases
one size is 2135.08 Megabases
```

```
# 最大的值是多少？
max(sizes)
```

```
32396.4
```

然而，Series 对象可以做很多列表无法做到的有用事情。它们有一系列方法可以为我们提供描述性统计：

```
# descriptive_statistics_series.py

sizes = euk["Size (Mb)"]

print("The minimum size is " + str(sizes.min()))
print("The maximum size is " + str(sizes.max()))
print("The mean size is " + str(sizes.mean()))
print("The median size is " + str(sizes.median()))
print("The standard deviation of the sizes is " + str(sizes.std()))
print("The skew of the size is " + str(sizes.skew()))
print("The 90th percentile size is " + str(sizes.quantile(0.9)))
```

```
The minimum size is 0.011236
The maximum size is 32396.4
The mean size is 401.91843726053963
The median size is 39.5597
The standard deviation of the sizes is 1111.5382890873323
The skew of the size is 11.096216999207364
The 90th percentile size is 1204.6580000000001
```

这些方法都接受一个值列表——在我们的例子中，是所有 8302 个基因组大小——并产生一个单一的值。具有这种签名的方法都是*聚合*的形式——这个概念在后面会非常有用。

还有其他方法可以做稍微复杂一些的事情。例如，`nlargest` 方法将给我们一个包含最大值的 Series：

```
sizes.nlargest(10)
```

```
210     32396.4
957     27602.7
4670    26936.2
820     24633.1
798     22103.6
5022    15344.7
940     14673.2
7       14547.3
5992    13916.9
5693    13427.4
Name: Size (Mb), dtype: float64
```

注意，在上面的输出中，基因组大小值仍然具有相同的索引。当然，顺序不同，因为我们现在实际上是将值从大到小排序。

当我们使用 `sample` 方法随机抽样一些值时，会发生类似的情况：

```
sizes.sample(5)
```

```
3796    239.575
1018    661.938
824     510.849
885     513.854
6244     31.252
Name: Size (Mb), dtype: float64
```

就像数据框一样，我们可以使用 `head` 来只显示前几个值：

```
sizes.head()
```

```
0    167.676
1    119.669
2    979.046
3    412.924
4    828.349
Name: Size (Mb), dtype: float64
```

让我们用 `value_counts` 来结束我们对单个 Series 操作的介绍：

```
euk["Species"].value_counts()
```

```
Saccharomyces cerevisiae    576
Homo sapiens                210
Pyricularia oryzae          199
Venturia inaequalis          85
Oryza rufipogon              62
                            ...
Diaporthe longicolla MSPL 10-6  1
Trypanosoma brucei gambiense DAL972  1
Arctogadus glacialis         1
Cyanophora paradoxa          1
Saiga tatarica               1
Name: Species, Length: 4936, dtype: Int64
```

这个方法告诉我们每个唯一值在 Series 中出现的次数——在我们的例子中，这是我们拥有的每个物种的基因组序列数量。这是一种与我们之前看到的不同的聚合类型——注意，原始数据框中物种列的值已经成为这个新 Series 的索引。

### 3.2 Series 上的广播操作

#### 3.2.1 数值操作

`Series` 对象真正的魔力在于我们尝试对它们进行任意计算时显现出来。我们的基因组大小列表是以兆碱基为单位测量的，所以如果我们想将它们转换为碱基，我们需要乘以一百万。如果我们处理的是一个普通的 Python 列表，那么我们需要类似循环、`map` 或列表推导式的东西，但对于 Series，我们只需写出表达式：

```
sizes * 1_000_000
```

```
0        167676000.0
1        119669000.0
2         97904600.0
3         41292400.0
4         82834900.0
          ...      
8297       3993920.0
8298        586761.0
8299      12020400.0
8300      11960900.0
8301      11820700.0
Name: Size (Mb), Length: 8302, dtype: float64
```

pandas 会将其应用于每个元素。这实际上是 numpy（pandas 底层使用的库）的一个特性，被称为*广播*或*向量化*。

这种广播魔力在许多不同的情况下都有效。我们可以进行更复杂的数学计算——例如，要将 GC 百分比转换为 AT 含量，我们首先除以 100 得到 GC 含量，然后用一减去该数字：

```
# 计算 AT 含量
1 - (euk["GC%"] / 100)
```

```
0       0.355000
1       0.639471
2       0.648847
3       0.659530
4       0.643009
          ...    
8297    0.618000
8298    0.614079
8299    0.617029
8300    0.617587
8301    0.617464
Name: GC%, Length: 8302, dtype: float64
```

我们也可以在表达式中使用多个列。例如，要计算每个基因组的基因密度（以每千碱基基因数计），我们必须将大小乘以 1000，然后将基因数除以结果：

```
# broadcasting_series.py

# 计算每千碱基的基因数
euk["Number of genes"] / (euk["Size (Mb)"] * 1000)
```

#### 3.2.2 字符串操作

如果我们选择包含字符串的列，可以像在 Python 中通常做的那样将它们连接起来：

```python
# string_series.py

# we can concatenate strings
euk["Species"] + " (" + euk["Class"] + ")"
```

```
0         Emiliania huxleyi CCMP1516 (Other Protists)
1               Arabidopsis thaliana (Land Plants)
2                    Glycine max (Land Plants)
3               Medicago truncatula (Land Plants)
4             Solanum lycopersicum (Land Plants)
...
8297       Saccharomyces cerevisiae (Ascomycetes)
8298       Saccharomyces cerevisiae (Ascomycetes)
8299       Saccharomyces cerevisiae (Ascomycetes)
8300       Saccharomyces cerevisiae (Ascomycetes)
8301       Saccharomyces cerevisiae (Ascomycetes)
Length: 8302, dtype: string
```

然而，当我们尝试使用熟悉的字符串方法时：

```python
# get species name in upper case
euk["Species"].upper()
```

会遇到困难：`AttributeError: 'Series' object has no attribute 'upper'`。

因为 `upper` 是字符串的方法，而不是 `Series` 对象的方法，所以这种语法行不通。如果我们想对字符串进行向量化操作，需要像这样调用 Series 的特殊 `str` 属性上的方法：

```python
# string_methods.py

# get species name in upper case
euk["Species"].str.upper()
```

```
0         EMILIANIA HUXLEYI CCMP1516
1               ARABIDOPSIS THALIANA
2                    GLYCINE MAX
3               MEDICAGO TRUNCATULA
4             SOLANUM LYCOPERSICUM
...
8297       SACCHAROMYCES CEREVISIAE
8298       SACCHAROMYCES CEREVISIAE
8299       SACCHAROMYCES CEREVISIAE
8300       SACCHAROMYCES CEREVISIAE
8301       SACCHAROMYCES CEREVISIAE
Name: Species, Length: 8302, dtype: string
```

我们可以在这里找到 pandas 字符串方法的列表：

https://pandas.pydata.org/pandas-docs/stable/user_guide/text.html#method-summary

它们包括大多数常见的 Python 字符串方法（如 `lower`、`split` 和 `count`）以及一系列正则表达式操作。

我们编写的所有这些表达式都以一个 Series 作为起点，并产生一个新的 Series 作为输出，因此我们通常可以将它们链接在一起。例如，让我们获取基因组大小对数的平均值：

```python
np.log(euk["Size (Mb)"]).mean()
```

```
4.201547332780875
```

对于数学运算，可能需要使用括号来包含 Series：

```python
# get the median gene density
(euk["Number of genes"] / (euk["Size (Mb)"] * 1000)).median()
```

```
0.2883939418821724
```

或者将新的 Series 赋值给一个变量：

```python
# get the median gene density
densities = euk["Number of genes"] / (euk["Size (Mb)"] * 1000)
densities.median()
```

```
0.2883939418821724
```

#### 3.2.3 选择多列

以上所有示例都涉及选择单列。即使是需要处理两列的基因密度示例，也一次只选择一列。要选择多列，我们只需提供一个列名列表，而不是单个列名：

```python
euk[["Species", "Size (Mb)", "Number of genes"]].head()
```

| | Species | Size (Mb) | Number of genes |
|---|---|---|---|
| 0 | Emiliania huxleyi CCMP1516 | 167.676 | 38549 |
| 1 | Arabidopsis thaliana | 119.669 | 38311 |
| 2 | Glycine max | 979.046 | 59847 |
| 3 | Medicago truncatula | 412.924 | 37603 |
| 4 | Solanum lycopersicum | 828.349 | 31200 |

这里唯一棘手的是看起来奇怪的语法，有两组方括号。只需记住，外层方括号表示我们正在选择列，内层方括号用于定义列名列表。像这样选择多列通常用于在查看 DataFrame 时隐藏我们不关心的列。

### 3.3 设置索引

当查看操作 Series 的输出时：

```python
np.log(euk["Size (Mb)"]).nlargest(3)
```

```
210     10.385803
957     10.225669
4670    10.201226
Name: Size (Mb), dtype: float64
```

或者甚至只是查看 DataFrame 中的一列时：

```python
euk["GC%"]
```

```
0       64.5000
1       36.0529
2       35.1153
3       34.0470
4       35.6991
        ...
8297    38.2000
8298    38.5921
8299    38.2971
8300    38.2413
8301    38.2536
Name: GC%, Length: 8302, dtype: float64
```

拥有一个更有意义的索引会很有用。对于这个数据集，知道值在原始文件中出现的顺序并不是很有用。看到每个值所属的实际物种会有趣得多。

我们将在后面更详细地讨论索引，但现在，我们将使用 DataFrame 上的 `set_index` 方法来指定我们想要作为标签的列：

```python
euk.set_index("Species").head()
```

| Species | Kingdom | Class | Size (Mb) | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| Emiliania huxleyi CCMP1516 | Protists | Other Protists | 167.676 | ... | 38554 | 2013 | Scaffold |
| Arabidopsis thaliana | Plants | Land Plants | 119.669 | ... | 48265 | 2001 | Chromosome |
| Glycine max | Plants | Land Plants | 979.046 | ... | 71219 | 2010 | Chromosome |
| Medicago truncatula | Plants | Land Plants | 412.924 | ... | 41939 | 2011 | Chromosome |
| Solanum lycopersicum | Plants | Land Plants | 828.349 | ... | 37660 | 2010 | Chromosome |

注意 **Species** 列已经消失，取而代之的是左侧的物种名称作为索引。这个索引将延续到我们从 DataFrame 获得的任何 Series，包括任何计算：

```python
# series_index.py

# show 5 species with the most genes
euk.set_index("Species")["Number of genes"].nlargest()
```

```
Species
Brassica napus        119453
Vitis vinifera        112321
Arachis hypogaea      111051
Camelina sativa        97832
Papaver somniferum     91114
Name: Number of genes, dtype: Int64
```

正如我们之前提到的，很容易将其视为一个两列表格，但这没有帮助——它实际上是一个带有索引的值的集合。将 Series 中的值视为被测量的东西（基因数量），将索引视为标签或元数据。

在上面的例子中，我们取的是最大的值，但我们也可以对整个值的 Series 进行排序：

```python
euk.set_index("Species")["Number of genes"].sort_values()
```

物种
Trichomalopsis sarcophagae          3
Brachionus plicatilis                4
Enteromyxum leei                     5
Kudoa iwatai                         7
Leucoraja erinacea                  13
...
Saccharomyces cerevisiae          <NA>
Saccharomyces cerevisiae          <NA>
Saccharomyces cerevisiae          <NA>
Saccharomyces cerevisiae          <NA>
Saccharomyces cerevisiae          <NA>
Name: Number of genes, Length: 8302, dtype: Int64

缺失数据（上文用 `<NA>` 表示）总是出现在排序后序列的末尾。我们也可以按索引排序：

```
euk.set_index("Species")["Number of genes"].sort_index()
```

```
Species
Abeoforma whisleri              <NA>
Abrus precatorius              28735
Absidia glauca                 15117
Absidia repens                 15151
Acanthamoeba astronyxis        <NA>
...
fungal sp. EF0021              <NA>
fungal sp. Mo6-1               <NA>
fungal sp. No.11243             9730
fungal sp. No.14919            14606
uncultured Bathyococcus        <NA>
Name: Number of genes, Length: 8302, dtype: Int64
```

这将使物种名称按字母顺序排列。

如果我们不想看到缺失数据值，可以使用 `dropna` 将其移除：

```
# remove_missing_data.py

euk.set_index("Species")["Number of genes"].sort_index().dropna()
```

```
Species
Abrus precatorius              28735
Absidia glauca                 15117
Absidia repens                 15151
Acanthamoeba castellanii str. Neff 15655
Acanthaster planci             18187
...
[Candida] intermedia            6073
[Candida] pseudohaemulonis      5284
[Nectria] haematococca mpVI 77-13-4 15708
fungal sp. No.11243             9730
fungal sp. No.14919            14606
Name: Number of genes, Length: 2372, dtype: Int64
```

这个表达式是 pandas 中我们经常使用的**方法链**的一个很好的例子。为了得到我们想要的答案，这里进行了四个独立的操作。有时，将这些长语句拆分到多行会很有帮助，我们可以通过用一对括号将整个语句括起来来实现。这样做通常是为了给各个步骤添加注释：

```
# multiline_method_chains.py
(
    euk # 从数据框开始
    .set_index("Species") # 将索引设置为物种名称
    ["Number of genes"] # 获取基因数量
    .sort_index() # 按索引对序列排序
    .dropna() # 移除任何缺失数据
)
```

```
Species
Abrus precatorius                    28735
Absidia glauca                       15117
Absidia repens                       15151
Acanthamoeba castellanii str. Neff   15655
Acanthaster planci                   18187
...
[Candida] intermedia                  6073
[Candida] pseudohaemulonis            5284
[Nectria] haematococca mpVI 77-13-4  15708
fungal sp. No.11243                   9730
fungal sp. No.14919                  14606
Name: Number of genes, Length: 2372, dtype: Int64
```

在结束这个例子之前，快速说明一点。像我们在第二步中那样对数据框调用 `set_index` 不会改变原始数据框，而是创建一个副本。如果我们回过头来看原始数据框：

```
euk.head()
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 0 | Emiliania huxleyi CCMP1516 | Protists | Other Protists | ... | 38554 | 2013 | Scaffold |
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | 48265 | 2001 | Chromosome |
| 2 | Glycine max | Plants | Land Plants | ... | 71219 | 2010 | Chromosome |
| 3 | Medicago truncatula | Plants | Land Plants | ... | 41939 | 2011 | Chromosome |
| 4 | Solanum lycopersicum | Plants | Land Plants | ... | 37660 | 2010 | Chromosome |

它仍然具有我们开始时的简单数字索引。这通常是许多数据框方法的普遍特性：它们不会改变原始数据。这类似于 Python 的字符串方法：

```
s = "Python"
s.upper() # 这不会改变原始变量
s
```

```
'Python'
```

许多 pandas 方法接受一个 `inplace` 参数，我们可以将其设置为 `True` 以使它们改变原始数据。然而，这可能会使代码逻辑难以理解，因此我们将在本书中避免使用它。

我们将以最后一个广播示例来结束本节。如果我们写一个涉及条件的序列表达式会发生什么？

```
# 大小是否大于 500 兆碱基？
euk["Size (Mb)"] > 500
```

```
0       False
1       False
2        True
3       False
4        True
...
8297    False
8298    False
8299    False
8300    False
8301    False
Name: Size (Mb), Length: 8302, dtype: bool
```

就像我们之前的例子一样，我们得到一个与原始索引相同的序列。这个序列的数据类型是新的 - `bool`，是 *boolean* 的缩写，表示 True/False 值的集合。

查看输出，它似乎没什么用。然而，事实证明这正是我们对数据框进行过滤所需要的。

## 4 过滤和选择数据

### 4.1 从数据框中选择行

很大一部分数据分析和可视化问题涉及选择（或过滤）数据点——在我们的例子中，就是找到我们感兴趣的基因组——然后使用它们进行进一步处理。考虑到这是一个如此常见的任务，我们即将看到的语法可能看起来不必要地复杂。然而，pandas 实现过滤的方式非常强大，值得掌握这种奇怪的语法，以便我们能够利用这种强大的功能。

我们将从一个非常简单的例子开始——这是我们之前的小数据框：

```
s1 = pd.Series(["a", "b", "c", "d"], dtype="string")
s2 = pd.Series([2, 4, 8, 16])
small_df = pd.DataFrame({"letter": s1, "number": s2})
small_df
```

| | letter | number |
|---|---|---|
| 0 | a | 2 |
| 1 | b | 4 |
| 2 | c | 8 |
| 3 | d | 16 |

我们将数据框赋值给变量 `small_df`，以免与我们的实际数据混淆。要从此数据框中选择一些行，我们创建一个与数据框长度相同的布尔值列表，其中包含 `True` 表示我们想要选择的行，`False` 表示我们不想要的行：

```
mask = [False, True, True, False]
```

我们将这个列表称为 `mask`，因为这种类型的列表有时被称为 *布尔掩码*。

现在我们将该列表放在数据框名称后面的方括号中：

```
small_df[mask]
```

| | letter | number |
|---|---|---|
| 1 | b | 4 |
| 2 | c | 8 |

我们得到一个新数据框，其中只包含掩码为 `True` 的行——在我们的例子中，是中间两行。请注意，索引与原始数据框相同，因此索引为 `0` 和 `3` 的行未出现在输出中。此表达式的结果是一个新数据框，其结构与旧数据框完全相同——它具有相同的列和数据，但只是行的子集。

对于实际数据，我们显然不想在需要选择一些行时坐下来输入列表。因此，我们使用 pandas 编写一个表达式，该表达式将生成一个布尔值序列，然后使用该序列选择我们想要的行。

这是一个使用我们基因组数据的例子。我们将在基因组大小的序列上编写一个比较，这将给我们一个新的 True/False 值序列：

```
mask = euk["Size (Mb)"] > 500
mask
```

```
0       False
1       False
2        True
3       False
4        True
...
8297    False
8298    False
8299    False
8300    False
8301    False
Name: Size (Mb), Length: 8302, dtype: bool
```

请注意，序列的长度与原始数据框的长度完全相同——这正是我们过滤所需要的。现在我们只需将该序列的名称放在方括号中：

```
euk[mask]
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 2 | Glycine max | Plants | Land Plants | ... | 71219 | 2010 | Chromosome |
| 4 | Solanum lycopersicum | Plants | Land Plants | ... | 37660 | 2010 | Chromosome |
| 5 | Hordeum vulgare | Plants | Land Plants | ... | <NA> | 2019 | Scaffold |
| 7 | Triticum aestivum | Plants | Land Plants | ... | <NA> | 2018 | Chromosome |
| 9 | Zea mays | Plants | Land Plants | ... | 58411 | 2010 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 7494 | Homo sapiens | Animals | Mammals | ... | <NA> | 2018 | Contig |
| 7495 | Homo sapiens | Animals | Mammals | ... | <NA> | 2018 | Contig |
| 7501 | Homo sapiens | Animals | Mammals | ... | <NA> | 2018 | Contig |
| 7502 | Homo sapiens | Animals | Mammals | ... | <NA> | 2018 | Contig |
| 7507 | Homo sapiens | Animals | Mammals | ... | <NA> | 2018 | Contig |

我们得到一个新数据框，其中只包含比较结果为真的行——所有大于 500 兆碱基的基因组。像以前一样，索引保持不变，因此由于一些行缺失，它不再从零开始计数。如果我们检查长度：

```
len(euk[mask])
```

```
1500
```

我们可以看到，这个新数据框包含 1500 个基因组，而我们最初有 8302 个。

对于大多数过滤任务，我们实际上不需要存储布尔掩码，因为一旦我们完成了过滤，它就没有任何用途了。因此，我们通常将序列表达式直接放在方括号中：

```
# simple_filter.py

euk[euk["Size (Mb)"] > 500]
```

这种语法需要一点时间来适应，但一旦掌握，它就是一个非常强大的工具。我们可以使用所有常规的比较运算符，并且可以非常精确地设置过滤条件：

```
# 查找属于单一物种的基因组
euk[euk["Species"] == "Penicillium expansum"]
```

| 物种 | 界 | 纲 | ... | 蛋白质数量 | 发布年份 | 组装状态 |
|---|---|---|---|---|---|---|
| Penicillium expansum | 真菌 | 子囊菌 | ... | 11060 | 2014 | Contig |
| Penicillium expansum | 真菌 | 子囊菌 | ... | <NA> | 2016 | Scaffold |
| Penicillium expansum | 真菌 | 子囊菌 | ... | <NA> | 2014 | Contig |
| Penicillium expansum | 真菌 | 子囊菌 | ... | 11023 | 2014 | Contig |
| Penicillium expansum | 真菌 | 子囊菌 | ... | 10089 | 2014 | Contig |
| Penicillium expansum | 真菌 | 子囊菌 | ... | <NA> | 2019 | Contig |

或者非常灵活：

```
# 查找所有非鱼类的基因组
euk[euk["Class"] != "Fishes"]
```

| 物种 | 界 | 纲 | ... | 蛋白质数量 | 发布年份 | 组装状态 |
|---|---|---|---|---|---|---|
| Emiliana huxleyi CCMP1516 | 原生生物 | 其他原生生物 | ... | 38554 | 2013 | Scaffold |
| Arabidopsis thaliana | 植物 | 陆生植物 | ... | 48265 | 2001 | Chromosome |
| Glycine max | 植物 | 陆生植物 | ... | 71219 | 2010 | Chromosome |
| Medicago truncatula | 植物 | 陆生植物 | ... | 41939 | 2011 | Chromosome |
| Solanum lycopersicum | 植物 | 陆生植物 | ... | 37660 | 2010 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... |
| Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | <NA> | 2017 | Scaffold |
| Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | 298 | 1992 | Chromosome |
| Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | <NA> | 2018 | Chromosome |
| Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | <NA> | 2018 | Chromosome |
| Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | <NA> | 2018 | Chromosome |

一旦我们习惯了这种语法，只要只使用常规的比较运算符（ == , != , < , <= , > 和 >= ），过滤操作就相当直接。下面是一些过滤变得稍微复杂的情况...

#### 4.1.1 从列表中选择元素

在普通的 Python 中，我们可以使用关键字 `in` 来测试列表成员资格：

```
"apple" in ["apple", "banana", "orange"]
```

```
True
```

因此，当我们开始使用 pandas 时，很容易也想这样用：

```
# 查找鸟类和鱼类的基因组
euk["Class"] in ["Birds", "Fish"]
```

但这会导致错误：`ValueError: The truth value of a Series is ambiguous....`。Pandas 认为我们试图检查整个序列，而不是分别检查每个值。我们必须在序列上使用 `isin` 方法，像这样：

```
# list_filter.py

# 查找所有鸟类和鱼类的基因组
euk[euk["Class"].isin(["Birds", "Fish"])]
```

| | 物种 | 界 | 纲 | ... | 蛋白质数量 | 发布年份 | 组装状态 |
|---|---|---|---|---|---|---|---|
| 85 | Gallus gallus | 动物 | 鸟类 | ... | 49681 | 2004 | Chromosome |
| 86 | Meleagris gallopavo | 动物 | 鸟类 | ... | 33312 | 2010 | Chromosome |
| 87 | Coturnix japonica | 动物 | 鸟类 | ... | 39088 | 2016 | Chromosome |
| 88 | Eudromia elegans | 动物 | 鸟类 | ... | <NA> | 2018 | Scaffold |
| 89 | Apteryx haastii | 动物 | 鸟类 | ... | <NA> | 2018 | Scaffold |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 5343 | Calypte anna | 动物 | 鸟类 | ... | <NA> | 2017 | Contig |
| 5422 | Spheniscus magellanicus | 动物 | 鸟类 | ... | <NA> | 2018 | Scaffold |
| 5499 | Calypte anna | 动物 | 鸟类 | ... | <NA> | 2018 | Scaffold |
| 5585 | Anas platyrhynchos | 动物 | 鸟类 | ... | <NA> | 2017 | Scaffold |
| 5629 | Taeniopygia guttata | 动物 | 鸟类 | ... | <NA> | 2018 | Scaffold |

#### 4.1.2 基于字符串属性进行选择

Python 有一套非常好的用于处理字符串的条件方法。在普通的 Python 中，很容易测试一个字符串是否以特定字母开头：

```
"banana".startswith("b")
```

```
True
```

尝试将相同的逻辑应用于序列：

```
# 查找物种名称以字母 Q 开头的基因组
euk["Species"].startswith("Q")
```

会产生错误：`'Series' object has no attribute 'startswith'`

同样，问题在于 pandas 认为我们想检查整个序列，而不是分别检查每个值。这种情况下的解决方法是使用我们之前见过的 `str` 属性：

```
# string_filter.py

# 查找物种名称以字母 Q 开头的基因组
euk[euk["Species"].str.startswith("Q")]
```

| 物种 | 界 | 纲 | ... | 蛋白质数量 | 发布年份 | 组装状态 |
|---|---|---|---|---|---|---|
| 789 Quercus robur | 植物 | 陆生植物 | ... | <NA> | 2018 | Scaffold |
| 2400 Quercus lobata | 植物 | 陆生植物 | ... | <NA> | 2016 | Chromosome |
| 3030 Quercus suber | 植物 | 陆生植物 | ... | 59614 | 2018 | Scaffold |
| 3431 Quillaja saponaria | 植物 | 陆生植物 | ... | <NA> | 2018 | Contig |
| 3874 Quambalaria eucalypti | 真菌 | 担子菌 | ... | <NA> | 2019 | Contig |
| 4690 Quercus robur | 植物 | 陆生植物 | ... | <NA> | 2018 | Scaffold |

#### 4.1.3 基于多个条件进行过滤

在普通的 Python 中，我们可以轻松地组合多个简单条件来构成一个复杂条件：

```
python
number = 42

# 我的数字在 10 到 100 之间吗？
number > 10 and number < 100
```

```
output
True
```

这种语法对于 pandas 条件并不完全适用。相反，我们必须用各自的括号将每个条件括起来，并使用 `&` 代替 `and` 这个词：

```
python
# 查找大小在一百到一千兆碱基之间的基因组
(euk["Size (Mb)"] > 100) & (euk["Size (Mb)"] < 1000)
```

```
output
0        True
1        True
2        True
3        True
4        True
...
8297    False
8298    False
8299    False
8300    False
8301    False
Name: Size (Mb), Length: 8302, dtype: bool
```

当我们添加实际使用这个掩码来获取所需行的代码时，最终可能会得到一个包含大量括号的相当复杂的表达式：

```
python
# complex_filter.py

# 查找大小在一百到一千兆碱基之间的基因组
euk[(euk["Size (Mb)"] > 100) & (euk["Size (Mb)"] < 1000)]
```

| 物种 | 界 | 纲 | ... | 蛋白质数量 | 发布年份 | 组装状态 |
|---|---|---|---|---|---|---|
| 0 Emiliana huxleyi CCMP1516 | 原生生物 | 其他原生生物 | ... | 38554 | 2013 | Scaffold |
| 1 Arabidopsis thaliana | 植物 | 陆生植物 | ... | 48265 | 2001 | Chromosome |
| 2 Glycine max | 植物 | 陆生植物 | ... | 71219 | 2010 | Chromosome |
| 3 Medicago truncatula | 植物 | 陆生植物 | ... | 41939 | 2011 | Chromosome |
| 4 Solanum lycopersicum | 植物 | 陆生植物 | ... | 37660 | 2010 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... |
| 7486 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |
| 7487 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |
| 7494 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |
| 7495 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |
| 7507 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |

因此，将其拆分成多行可能会有所帮助。

对于这个特定案例，即我们想要查找两个限制值之间的数值时，有一个特殊的 `between` 方法，它能以更易读的方式给出相同的结果：

```
# 查找大小在一百到一千兆碱基之间的基因组
euk[euk["Size (Mb)"].between(100, 1000)]
```

| 物种 | 界 | 纲 | ... | 蛋白质数量 | 发布年份 | 组装状态 |
|---|---|---|---|---|---|---|
| 0 Emiliana huxleyi CCMP1516 | 原生生物 | 其他原生生物 | ... | 38554 | 2013 | Scaffold |
| 1 Arabidopsis thaliana | 植物 | 陆生植物 | ... | 48265 | 2001 | Chromosome |
| 2 Glycine max | 植物 | 陆生植物 | ... | 71219 | 2010 | Chromosome |
| 3 Medicago truncatula | 植物 | 陆生植物 | ... | 41939 | 2011 | Chromosome |
| 4 Solanum lycopersicum | 植物 | 陆生植物 | ... | 37660 | 2010 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... |
| 7486 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |
| 7487 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |
| 7494 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |
| 7495 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |
| 7507 Homo sapiens | 动物 | 哺乳动物 | ... | <NA> | 2018 | Contig |

我们也可以使用 `|` 代替 `or`，使用 `~` 代替 `not`：

```
# 查找不是鸟类或鱼类，或者GC含量低的基因组
euk[~(euk["Class"].isin(["Birds", "Fishes"])) | (euk["GC%"] < 40)]
```

| 物种 | 界 | 纲 | ... | 蛋白质数量 | 发布年份 | 组装状态 |
|---|---|---|---|---|---|---|
| 0 Emiliana huxleyi CCMP1516 | 原生生物 | 其他原生生物 | ... | 38554 | 2013 | Scaffold |
| 1 Arabidopsis thaliana | 植物 | 陆生植物 | ... | 48265 | 2001 | Chromosome |
| 2 Glycine max | 植物 | 陆生植物 | ... | 71219 | 2010 | Chromosome |
| 3 Medicago truncatula | 植物 | 陆生植物 | ... | 41939 | 2011 | Chromosome |
| 4 Solanum lycopersicum | 植物 | 陆生植物 | ... | 37660 | 2010 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... |
| 8297 Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | <NA> | 2017 | Scaffold |
| 8298 Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | 298 | 1992 | Chromosome |
| 8299 Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | <NA> | 2018 | Chromosome |
| 8300 Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | <NA> | 2018 | Chromosome |
| 8301 Saccharomyces cerevisiae | 真菌 | 子囊菌 | ... | <NA> | 2018 | Chromosome |

### 4.2 处理包含缺失数据的列进行筛选

我们需要处理的最后一个复杂情况是，当条件中涉及的列存在缺失数据时。例如，假设我们想找出哪些基因组有超过10,000个预测基因：

```
euk["Number of genes"] > 10_000
```

```
0          True
1          True
2          True
3          True
4          True
...
8297       <NA>
8298       False
8299       <NA>
8300       <NA>
8301       <NA>
Name: Number of genes, Length: 8302, dtype: boolean
```

如果我们查看这个布尔序列的最后几个值，会发现 pandas 决定，如果某个特定值缺失，那么我们就不知道它是否大于10,000，因此结果也是缺失的。这是一个完全合理的假设，在许多情况下这种行为很有用。例如，如果我们对条件调用 `value_counts`：

```
(euk["Number of genes"] > 10_000).value_counts()
```

```
True     1495
False     877
Name: Number of genes, dtype: Int64
```

我们看到有1,495个基因组的基因数超过10,000，有877个基因组的基因数少于或等于10,000。但是，如果我们添加 `dropna=False`：

```
(euk["Number of genes"] > 10_000).value_counts(dropna=False)
```

```
NaN      5930
True     1495
False     877
Name: Number of genes, dtype: Int64
```

我们看到还有额外的5,930个基因组，其答案未知。

当我们尝试仅选择条件为真的行时，如前所述，使用序列作为布尔掩码，缺失数据值始终被视为假。因此，当我们尝试查找基因数超过10,000的基因组数量时：

```
len(euk[euk["Number of genes"] > 10_000])
```

```
1495
```

我们只得到1,495个。大多数情况下，这正是我们想要的。如果我们想包括基因数未知的基因组，那么最简单的解决方案是使用 `fillna` 将缺失数据替换为一个大于我们截止值的值：

```
len(euk[euk["Number of genes"].fillna(20000) > 10_000])
```

```
7425
```

经过此调整，我们的筛选器现在给出了1,495个已知基因数大于10,000的基因组，加上5,930个基因数未知的基因组。

### 4.3 综合运用

看看上面筛选示例的输出。希望不难看出，在每种情况下，我们最终得到的数据框都与起始数据框具有相同的结构。这意味着我们可以将筛选器的输出作为我们之前看过的其他一些工具的起点。例如，让我们获取所有人类基因组的大小：

```
# 所有人类基因组的大小是多少？
euk[euk["Species"] == "Homo sapiens"]["Size (Mb)"]
```

```
44      3257.32000
4993    2863.65000
5059    2844.00000
5673    3251.72000
5721    6503.44000
        ...
7783       4.89807
7784       2.09690
7789       4.78084
7790       4.79943
7793       2.78964
Name: Size (Mb), Length: 210, dtype: float64
```

一旦我们有了一个序列，我们已经知道可以对它做很多有用的事情。例如，假设我们想知道鸟类的平均基因组大小。计算这个需要三个步骤：

- 筛选数据框以仅包含鸟类基因组
- 从筛选后的数据框中，仅选择 **Size (Mb)** 列
- 对结果序列调用 `mean` 方法

当我们这样写出来时，这似乎工作量很大，但当我们将其转换为 pandas 代码时，我们得到一个非常简洁的表达式：

```
# filter_select_aggregate.py

euk[euk["Class"] == "Birds"]["Size (Mb)"].mean()
```

```
1131.3959991860465
```

如果难以将这三个阶段看作一行，我们可以将其拆分：

```
(
    euk[euk["Class"] == "Birds"] # 查找鸟类基因组
    ["Size (Mb)"] # 获取大小列
    .mean() # 计算平均值
)
```

```
1131.3959991860465
```

如果你习惯于常规 Python，这种链式编写代码的风格可能看起来很奇怪，但从概念上讲，它与编写类似以下内容没有区别：

```
name = "Gorilla gorilla"
name[:10].upper().count("G")
```

```
2
```

顺便说一句，我们也可以将其拆分为多行：

```
name = "Gorilla gorilla"
(
    name[:10]  # 获取名称的前十个字母
    .upper()  # 将其转换为大写
    .count("G")  # 计算 G 的数量
)
```

```
2
```

尽管我们在日常 Python 中通常不会这样做。

像 `euk[ euk['Class'] == 'Birds' ]['Size (Mb)'].mean()` 这样的表达式涉及对数据框进行*筛选*，*选择*一列，然后对序列执行某种*聚合*。一旦我们学会了这种通用模式，我们就可以重用它来进行各种不同的计算：

```
# GC含量低的基因组的基因数中位数是多少？
euk[euk["GC%"] < 50]["Number of genes"].median()
```

```
12640.0
```

```
# 2010年每个界测序了多少个基因组？
euk[euk["Publication year"] == 2010]["Kingdom"].value_counts()
```

```
Animals    24
Fungi      22
Plants     13
Protists    6
Other       1
Name: Kingdom, dtype: Int64
```

```
# 2017年鱼类基因组中蛋白质数量最多的是多少？
(
    euk[
        (euk["Class"] == "Fishes") & (euk["Publication year"] == 2017)
    ]
    ["Number of proteins"]
    .max()
)
```

```
71224
```

#### 4.3.1 筛选作为构建模块

正如最后几个例子所清楚表明的，筛选最常被用作其他类型分析的起点。在未来的章节中，我们将广泛使用这种模式。特别是，当我们进入可视化章节时，我们通常会先筛选数据以选择要显示的子集。在这种情况下，我们通常会执行一次筛选，然后将结果存储为一个新的数据框，以便我们可以轻松地重用它。留意这样的模式：

```
animals = euk[euk["Kingdom"] == "Animals"]

# 对 animals 数据框执行某些操作
```

你将能够轻松地理解发生了什么。

## 5 使用 pandas 进行数据探索的示例

在前几章中，我们已经了解了 pandas 的一些基本构建模块——选择、过滤、排序和转换数据。pandas 的强大之处在于将这些基本步骤组合起来以完成更复杂的任务（计算机科学家将这个概念称为*可组合性*）。

为了帮助大家理解如何使用 pandas 解决现实世界的问题，让我们看几个示例，展示我们如何从自然语言描述的问题过渡到一段代码。

这些示例问题都与我们已经熟悉的真核生物基因组数据文件相关，并假设该文件已被读入一个名为 `euk` 的数据框中。

### 5.0.1 有多少种真菌的基因组大于 100Mb？它们的名字是什么？

这是一个过滤问题——我们想要找到满足两个条件的行，然后获取物种名称列。我们将一步一步地构建解决方案。首先，让我们只找出真菌基因组：

```
euk[euk["Kingdom"] == "Fungi"]
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 8 | Saccharomyces cerevisiae S288C | Fungi | Ascomycetes | ... | 6002 | 1999 | Complete Genome |
| 10 | Pneumocystis carinii B80 | Fungi | Ascomycetes | ... | 3646 | 2015 | Contig |
| 11 | Schizosaccharomyces pombe | Fungi | Ascomycetes | ... | 5132 | 2002 | Chromosome |
| 12 | Aspergillus nidulans FGSC A4 | Fungi | Ascomycetes | ... | 9556 | 2003 | Scaffold |
| 13 | Aspergillus fumigatus Af293 | Fungi | Ascomycetes | ... | 19260 | 2005 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 8297 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2017 | Scaffold |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 298 | 1992 | Chromosome |
| 8299 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |
| 8300 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |
| 8301 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |

接下来，我们将添加对大小列的过滤。请记住，现在我们有两个条件，每个条件都需要用一对括号括起来：

```
euk[(euk["Kingdom"] == "Fungi") & (euk["Size (Mb)"] > 100)]
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 323 | Blumeria graminis f. sp. hordei DH14 | Fungi | Ascomycetes | ... | <NA> | 2018 | Scaffold |
| 347 | Puccinia triticina 1-1 BBBD Race 1 | Fungi | Basidiomycetes | ... | 15685 | 2009 | Scaffold |
| 354 | Tuber melanosporum | Fungi | Ascomycetes | ... | 7496 | 2010 | Scaffold |
| 372 | Puccinia striiformis f. sp. tritici | Fungi | Basidiomycetes | ... | <NA> | 2018 | Contig |
| 427 | Melampsora larici-populina 98AG31 | Fungi | Basidiomycetes | ... | 16372 | 2011 | Scaffold |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 6406 | Rhizophagus irregularis | Fungi | Other Fungi | ... | 24485 | 2016 | Scaffold |
| 6502 | Rhizophagus irregularis | Fungi | Other Fungi | ... | <NA> | 2018 | Scaffold |
| 6511 | Rhizophagus irregularis | Fungi | Other Fungi | ... | <NA> | 2018 | Scaffold |
| 6520 | Puccinia striiformis | Fungi | Basidiomycetes | ... | <NA> | 2019 | Scaffold |
| 6579 | Puccinia striiformis f. sp. tritici CY32 | Fungi | Basidiomycetes | ... | <NA> | 2013 | Scaffold |

最后，我们可以获取我们想要的列：

```
euk[(euk["Kingdom"] == "Fungi") & (euk["Size (Mb)"] > 100)]["Species"]
```

```
323         Blumeria graminis f. sp. hordei DH14
347         Puccinia triticina 1-1 BBBD Race 1
354         Tuber melanosporum
372         Puccinia striiformis f. sp. tritici
427         Melampsora larici-populina 98AG31
...
6406        Rhizophagus irregularis
6502        Rhizophagus irregularis
6511        Rhizophagus irregularis
6520        Puccinia striiformis
6579    Puccinia striiformis f. sp. tritici CY32
Name: Species, Length: 76, dtype: string
```

这个序列的输出回答了问题的第一部分：有 76 个基因组符合我们寻找的描述。序列中的值就是物种名称。如果我们想将其转换为常规的 Python 列表，可以使用 `to_list` 方法：

```
# fungal_species_names.py

species = (
    euk[
        (euk["Kingdom"] == "Fungi") & (euk["Size (Mb)"] > 100)
    ]
    ["Species"]
    .to_list()
)

# get first 10 elements
species[:10]
```

```
['Blumeria graminis f. sp. hordei DH14',
 'Puccinia triticina 1-1 BBBD Race 1',
 'Tuber melanosporum',
 'Puccinia striiformis f. sp. tritici',
 'Melampsora larici-populina 98AG31',
 'Ophiocordyceps sinensis',
 'Gigaspora rosea',
 'Leucoagaricus gongylophorus Ac12',
 'Hemileia vastatrix HvCat',
 'Cenococcum geophilum 1.58']
```

尽管这很少是必要的，因为我们可以在大多数通常使用列表的地方使用序列。

### 5.0.2 每个界（植物、动物、真菌、原生生物和其他）有多少个基因组，以及有多少个唯一的物种名称？

这个问题的第一部分相对容易回答：任何时候我们看到涉及“每个...有多少...”的问题，答案都是 `value_counts`：

```
euk["Kingdom"].value_counts()
```

```
Fungi       4494
Animals     2181
Plants       870
Protists     727
Other         30
Name: Kingdom, dtype: Int64
```

第二部分有点棘手。与所有编程问题一样，一个好的开始方法是先解决部分问题，所以我们首先只计算植物的唯一物种名称。这涉及过滤数据框：

```
euk[euk["Kingdom"] == "Plants"]
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | 48265 | 2001 | Chromosome |
| 2 | Glycine max | Plants | Land Plants | ... | 71219 | 2010 | Chromosome |
| 3 | Medicago truncatula | Plants | Land Plants | ... | 41939 | 2011 | Chromosome |
| 4 | Solanum lycopersicum | Plants | Land Plants | ... | 37660 | 2010 | Chromosome |
| 5 | Hordeum vulgare | Plants | Land Plants | ... | <NA> | 2019 | Scaffold |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 7256 | Oryza sativa | Plants | Land Plants | ... | <NA> | 2019 | Contig |
| 7259 | Oryza sativa | Plants | Land Plants | ... | <NA> | 2019 | Contig |
| 7262 | Oryza rufipogon | Plants | Land Plants | ... | <NA> | 2016 | Contig |
| 7267 | Oryza rufipogon | Plants | Land Plants | ... | <NA> | 2014 | Chromosome |
| 7270 | Oryza sativa | Plants | Land Plants | ... | <NA> | 2019 | Contig |

然后使用 `nunique` 获取唯一物种名称的数量：

```
euk[euk["Kingdom"] == "Plants"]["Species"].nunique()
```

```
464
```

好的，现在我们如何将其扩展到所有界？嗯，我们仍然在使用 Python，那么用循环怎么样？

```
for kingdom in ["Plants", "Animals", "Fungi", "Protists", "Other"]:
    print(kingdom, euk[euk["Kingdom"] == kingdom]["Species"].nunique())
```

```
Plants 464
Animals 1442
Fungi 2554
Protists 449
Other 27
```

我们只是将原始语句中的字符串 `Plants` 替换为一个可以在每次循环中更改的变量名。

这个解决方案有效，但感觉有点不灵活，因为我们必须提前知道我们想要哪些界。一种更优雅的方法是直接从数据框中获取唯一界名称的列表：

```
euk["Kingdom"].unique()
```

```
<StringArray>
['Protists', 'Plants', 'Fungi', 'Animals', 'Other']
Length: 5, dtype: string
```

然后在循环中直接使用该列表：

```
# kingdom_counts.py

for kingdom in euk["Kingdom"].unique():
    print(kingdom, euk[euk["Kingdom"] == kingdom]["Species"].nunique())
```

```
Protists 449
Plants 464
Fungi 2554
Animals 1442
Other 27
```

### 5.0.3 创建一个仅包含 *Aquila* 属行的新数据框。

对于这个挑战，我们需要一些生物学知识。**Species** 列包含学名，它由一个属名和一个物种名组成，中间用空格分隔（有一些不遵循此格式，但我们暂时忽略它们）。

这个问题的复杂性完全在于我们没有一个 **Genus** 列可供使用。如果我们有，那么答案就很简单——类似这样的代码

```
euk[euk["Genus"] == "Aquila"]
```

就能完成任务。然而，属名包含在物种名称中，因此我们的过滤将涉及一些字符串处理。

有几种方法可以解决这个问题。一个想法是获取物种名称，并在看到空格的地方进行分割，记住我们需要在 `str` 属性上调用 `split`：

```
euk["Species"].str.split(" ")
```

```
0        [Emiliania, huxleyi, CCMP1516]
1              [Arabidopsis, thaliana]
2                   [Glycine, max]
3              [Medicago, truncatula]
4            [Solanum, lycopersicum]
                          ...
8297       [Saccharomyces, cerevisiae]
8298       [Saccharomyces, cerevisiae]
8299       [Saccharomyces, cerevisiae]
8300       [Saccharomyces, cerevisiae]
8301       [Saccharomyces, cerevisiae]
Name: Species, Length: 8302, dtype: object
```

现在我们可以获取每个结果列表的第一个元素（同样记住要引用 `str` 属性）：

```
euk["Species"].str.split(" ").str[0]
```

```
0            Emiliania
1          Arabidopsis
2              Glycine
3             Medicago
4              Solanum
                  ...
8297    Saccharomyces
8298    Saccharomyces
8299    Saccharomyces
8300    Saccharomyces
8301    Saccharomyces
Name: Species, Length: 8302, dtype: object
```

这给了我们属名的序列。现在我们可以添加条件以获得一个布尔值序列：

```
euk["Species"].str.split(" ").str[0] == "Aquila"
```

```
0        False
1        False
2        False
3        False
4        False
          ...
8297     False
8298     False
8299     False
8300     False
8301     False
Name: Species, Length: 8302, dtype: bool
```

我们可以将其插入原始数据框，以仅选择值为 `True` 的行：

```
# genus_filter.py
euk[euk["Species"].str.split(" ").str[0] == "Aquila"]
```

| Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|
| 1755 Aquila chrysaetos canadensis | Animals | Birds | ... | 31284 | 2014 | Scaffold |
| 4388 Aquila chrysaetos canadensis | Animals | Birds | ... | <NA> | 2014 | Scaffold |
| 5342 Aquila chrysaetos chrysaetos | Animals | Birds | ... | <NA> | 2018 | Scaffold |

与常规 Python 一样，在 pandas 中表达条件测试通常也有几种不同的方式。另一种获得相同结果的方法是使用 `startswith`：

```
euk[euk["Species"].str.startswith("Aquila")]
```

| Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|
| 1745 Aquilaria agallochum | Plants | Land Plants | ... | <NA> | 2014 | Scaffold |
| 1755 Aquila chrysaetos canadensis | Animals | Birds | ... | 31284 | 2014 | Scaffold |
| 4388 Aquila chrysaetos canadensis | Animals | Birds | ... | <NA> | 2014 | Scaffold |
| 5342 Aquila chrysaetos chrysaetos | Animals | Birds | ... | <NA> | 2018 | Scaffold |

但我们必须小心！看看上面发生了什么——我们意外地包含了物种 *Aquilaria agallochum*，其属名确实以 *Aquila* 开头，但后面还有额外的字母。为了精确起见，我们应该在 `startswith` 的参数中让 *Aquila* 后面有一个空格：

```
euk[euk["Species"].str.startswith("Aquila ")]
```

| Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|
| 1755 Aquila chrysaetos canadensis | Animals | Birds | ... | 31284 | 2014 | Scaffold |
| 4388 Aquila chrysaetos canadensis | Animals | Birds | ... | <NA> | 2014 | Scaffold |
| 5342 Aquila chrysaetos chrysaetos | Animals | Birds | ... | <NA> | 2018 | Scaffold |

这样就避免了这个问题。

当然，一旦我们弄清楚了如何计算属名，我们可能会将其作为新列添加，以便稍后再次使用：

```
euk["Genus"] = euk["Species"].str.split(" ").str[0]
euk[["Species", "Genus", "Class", "Kingdom"]]
```

| | Species | Genus | Class | Kingdom |
|---|---|---|---|---|
| 0 | Emiliania huxleyi CCMP1516 | Emiliania | Other Protists | Protists |
| 1 | Arabidopsis thaliana | Arabidopsis | Land Plants | Plants |
| 2 | Glycine max | Glycine | Land Plants | Plants |
| 3 | Medicago truncatula | Medicago | Land Plants | Plants |
| 4 | Solanum lycopersicum | Solanum | Land Plants | Plants |
| ... | ... | ... | ... | ... |
| 8297 | Saccharomyces cerevisiae | Saccharomyces | Ascomycetes | Fungi |
| 8298 | Saccharomyces cerevisiae | Saccharomyces | Ascomycetes | Fungi |
| 8299 | Saccharomyces cerevisiae | Saccharomyces | Ascomycetes | Fungi |
| 8300 | Saccharomyces cerevisiae | Saccharomyces | Ascomycetes | Fungi |
| 8301 | Saccharomyces cerevisiae | Saccharomyces | Ascomycetes | Fungi |

### 5.0.4 哪种组装状态的昆虫基因组最多？两栖动物基因组呢？

这是另一个 `value_counts` 能帮助我们的例子，尽管其原因可能不那么明显。如果我们简化问题，询问在所有纲中，哪种组装状态的基因组最多，那么答案就是出现频率最高的状态。因此，我们可以通过执行 `value_counts`，然后取第一个元素来回答：

```
euk["Assembly status"].value_counts().head(1)
```

```
Scaffold    5437
Name: Assembly status, dtype: Int64
```

现在，为了过渡到只考虑昆虫基因组，我们只需要在获取 **Assembly status** 列之前过滤数据框：

```
(
    euk[euk["Class"] == "Insects"]
    ["Assembly status"]
    .value_counts()
    .head(1)
)
```

```
Scaffold    497
Name: Assembly status, dtype: Int64
```

这是一个通常很有用的通用规则示例：由于过滤数据框不会改变其结构，我们可以对数据框执行任何操作（在本例中是表达式的 `['Assembly status'].value_counts().head(1)` 部分），并在数据框的过滤版本上运行它。

得出表达式后，将 'Insects' 替换为 'Amphibians' 就相当容易了：

```
euk[euk["Class"] == "Amphibians"]["Assembly status"].value_counts().head(1)
```

```
Scaffold    3
Name: Assembly status, dtype: Int64
```

我们甚至可以重用上一个问题中的循环技术，找出每个不同纲最常见的状态：

```
# class_assembly_summary.py

for class_name in euk["Class"].unique():
    top_status = (
        euk[euk["Class"] == class_name]["Assembly status"]
        .value_counts()
        .index[0]
    )
    print(f"Most {class_name} genomes are assembled to {top_status} status")
```

```
Most Other Protists genomes are assembled to Scaffold status
Most Land Plants genomes are assembled to Scaffold status
Most Ascomycetes genomes are assembled to Scaffold status
Most Basidiomycetes genomes are assembled to Scaffold status
Most Kinetoplasts genomes are assembled to Scaffold status
Most Apicomplexans genomes are assembled to Scaffold status
Most Other Fungi genomes are assembled to Scaffold status
Most Roundworms genomes are assembled to Scaffold status
Most Insects genomes are assembled to Scaffold status
Most Fishes genomes are assembled to Scaffold status
Most Other Animals genomes are assembled to Scaffold status
Most Mammals genomes are assembled to Scaffold status
Most Other genomes are assembled to Scaffold status
Most Amphibians genomes are assembled to Scaffold status
Most Birds genomes are assembled to Scaffold status
Most Green Algae genomes are assembled to Scaffold status
Most Flatworms genomes are assembled to Scaffold status
Most Reptiles genomes are assembled to Scaffold status
Most Other Plants genomes are assembled to Scaffold status
```

请注意，要获取顶级状态的名称需要一些步骤——在执行 value_counts 之后，我们必须引用 `index` 来获取索引值列表（即状态名称），然后使用切片语法获取第一个元素。另请注意，我们没有使用显而易见的变量名 `class`，因为它与 Python 的保留关键字 `class` 冲突。

### 5.0.5 哪些基因组的蛋白质数量比基因数量多至少 10%？

这是一个简短的问题，但隐藏着相当多的复杂性。这显然是一个过滤问题，所以让我们从准确定义我们寻找的内容开始。"多 10%" 有几种不同的解释方式，但为了本问题的目的，我们将说我们希望将蛋白质数量除以基因数量，如果结果大于或等于 1.1，则我们希望包含该基因组。

得益于 pandas 的广播规则，计算比率相当简单：

```
euk["Number of proteins"] / euk["Number of genes"]
```

```
0        1.000130
1        1.259821
2        1.190018
3        1.115310
4        1.207051
        ...
8297           NaN
8298    1.922581
8299           NaN
8300           NaN
8301           NaN
Length: 8302, dtype: float64
```

正如我们可能预料的那样，任何没有同时具备基因数量和蛋白质数量的基因组都会导致缺失数据。

为了获得我们的布尔值序列，我们可以添加条件。我们必须记住括号：

```
(euk["Number of proteins"] / euk["Number of genes"]) >= 1.1
```

```
0       False
1        True
2        True
3        True
4        True
...
8297    False
8298     True
8299    False
8300    False
8301    False
Length: 8302, dtype: bool
```

现在我们可以使用该序列来过滤原始数据框：

```
# more_proteins.py

euk[(euk["Number of proteins"] / euk["Number of genes"]) >= 1.1]
```

| | Species | Kingdom | Class | ... | Publication year | Assembly status | Genus |
|---|---|---|---|---|---|---|---|
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | 2001 | Chromosome | Arabidopsis |
| 2 | Glycine max | Plants | Land Plants | ... | 2010 | Chromosome | Glycine |
| 3 | Medicago truncatula | Plants | Land Plants | ... | 2011 | Chromosome | Medicago |
| 4 | Solanum lycopersicum | Plants | Land Plants | ... | 2010 | Chromosome | Solanum |
| 6 | Oryza sativa Japonica Group | Plants | Land Plants | ... | 2015 | Chromosome | Oryza |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 6487 | Fusarium oxysporum f. sp. melonis 26406 | Fungi | Ascomycetes | ... | 2012 | Scaffold | Fusarium |
| 6523 | Fusarium oxysporum Fo47 | Fungi | Ascomycetes | ... | 2012 | Scaffold | Fusarium |
| 6626 | Arabidopsis thaliana | Plants | Land Plants | ... | 2000 | Chromosome | Arabidopsis |
| 6781 | Mus musculus | Animals | Mammals | ... | 2005 | Chromosome | Mus |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 1992 | Chromosome | Saccharomyces |

以得到我们的答案。

当然，如果我们认为这个值将来可能再次有用，我们可以将其作为额外列添加：

```
euk["Proteins per gene"] = euk["Number of proteins"] / euk["Number of genes"]
```

然后我们可以仅对该列进行过滤：

```
euk[euk["Proteins per gene"] >= 1.1][
    [
        "Species",
        "Class",
        "Number of proteins",
        "Number of genes",
        "Proteins per gene",
    ]
]
```

| | Species | Class | Number of proteins | Number of genes | Proteins per gene |
|---|---|---|---|---|---|
| 1 | Arabidopsis thaliana | Land Plants | 48265 | 38311 | 1.25982 |
| 2 | Glycine max | Land Plants | 71219 | 59847 | 1.19002 |
| 3 | Medicago truncatula | Land Plants | 41939 | 37603 | 1.11531 |
| 4 | Solanum lycopersicum | Land Plants | 37660 | 31200 | 1.20705 |
| 6 | Oryza sativa Japonica Group | Land Plants | 42580 | 35219 | 1.20901 |
| ... | ... | ... | ... | ... | ... |
| 6487 | Fusarium oxysporum f. sp. melonis 26406 | Ascomycetes | 26719 | 20030 | 1.33395 |
| 6523 | Fusarium oxysporum Fo47 | Ascomycetes | 24818 | 18553 | 1.33768 |
| 6626 | Arabidopsis thaliana | Land Plants | 20111 | 16842 | 1.1941 |
| 6781 | Mus musculus | Mammals | 45437 | 31682 | 1.43416 |
| 8298 | Saccharomyces cerevisiae | Ascomycetes | 298 | 155 | 1.92258 |

这样不仅使我们能在未来的工作中重用该列，而且通过为计算赋予一个名称，使得计算的含义更加清晰。

## 6 Seaborn 简介

在上一节中，我们探讨了使用 pandas 可以对数据集进行的各种操作。在我们看过的大多数示例中，一般模式是获取大量数据并用几个数字进行概括：

```python
# what are the five animal classes with the most sequenced genomes?
euk[euk["Kingdom"] == "Animals"]["Class"].value_counts().head(5)
```

```
Mammals         658
Insects         602
Fishes          282
Other Animals   210
Birds           172
Name: Class, dtype: Int64
```

这是理解大型数据集的一种方法，当我们要寻找的信息可以用一个简短的表格概括时，这种方法效果很好。然而，当我们寻找更大的模式时，这种方法就失效了。人类并不擅长阅读非常大的数据表。例如，看看这个显示爬行动物基因组大小和基因数量的表格：

```python
# reptiles_size_genes.py

# filter for class and remove outliers
selected = euk[
    (euk["Class"] == "Reptiles")
    & (euk["Number of genes"] > 1000).fillna(False)
]
selected[["Species", "Size (Mb)", "Number of genes"]]
```

| | Species | Size (Mb) | Number of genes |
|---|---|---|---|
| 282 | Anolis carolinensis | 1799.14 | 22092 |
| 565 | Pogona vitticeps | 1716.68 | 21445 |
| 944 | Chrysemys picta bellii | 2365.77 | 25289 |
| 1122 | Chelonia mydas | 2208.41 | 22336 |
| 1136 | Alligator mississippiensis | 2161.73 | 25012 |
| 1150 | Crocodylus porosus | 2049.54 | 19551 |
| 1218 | Notechis scutatus | 1665.53 | 22413 |
| 1248 | Pelodiscus sinensis | 2202.48 | 24516 |
| 1376 | Thamnophis sirtalis | 1424.90 | 20101 |
| 1513 | Python bivittatus | 1435.05 | 21877 |
| 1526 | Protobothrops mucrosquamatus | 1673.88 | 21073 |
| 1576 | Alligator sinensis | 2270.57 | 24320 |
| 2142 | Gekko japonicus | 2490.27 | 21197 |
| 3054 | Terrapene mexicana triunguis | 2571.27 | 24657 |
| 3487 | Pseudonaja textilis | 1590.04 | 22151 |

看看你能否发现其中的关系。即使对于这个小数据集，比较这些数字也非常耗时。但如果我们把完全相同的数据看作散点图：

```python
# reptiles_size_genes_plot.py

sns.relplot(data=selected, x="Size (Mb)", y="Number of genes")

plt.title("Genome size and number of genes for reptiles", pad=20)
```

# 爬行动物的基因组大小与基因数量

![](img/60e99b1546ef4b03aa6b756179ce8661_50_0.png)

只需一眼就能看出正相关关系。在本节中，我们将使用可视化而非聚合来理解我们的数据。

为了区分不同的数据集，我们有时会在本节的图表中使用不同的颜色。实现这一点的工具将在未来的章节中详细介绍；目前，希望这些参数是相当不言自明的。我们可能偶尔会调整图表的某些方面，比如标签旋转，以使图表更易于阅读。同样，这里没有解释的任何内容都将在我们讨论样式时涵盖。

### 6.1 绘制图表的准备工作

在绘制第一个图表之前，我们需要准备好几样东西。

首先，我们将导入所需的库。就像我们通常使用别名 `pd` 表示 pandas，`np` 表示 numpy 一样：

```python
import pandas as pd
import numpy as np
```

我们通常使用别名 `sns` 表示 seaborn：

```python
import seaborn as sns
```

使用 `plt` 表示 matplotlib：

```python
import matplotlib.pyplot as plt
```

对于 matplotlib，该包被分成几个模块。我们需要的函数在 `pyplot` 模块中，所以我们导入这个模块。

最后，我们需要决定图表绘制完成后如何查看它们。如果我们是在 Jupyter notebook 中工作（强烈推荐），那么我们应该运行：

```python
%matplotlib inline
```

这是一个特殊的 Jupyter 命令，意味着图表将在文档中实时显示。

如果我们是在常规的交互式 Python 终端中使用 matplotlib，或者我们正在编写 Python 程序并执行它，那么我们有两个选择。如果我们只想将图表保存到文件，那么可以在绘制图表后调用 `plt.savefig` 并指定文件名。如果我们想在交互式窗口中查看图表，就必须设置各种 *后端* 之一。操作系统和库的变体太多了，无法在此讨论，因此如果你使用的是 Jupyter notebook 以外的工具，请查看 matplotlib 的常见问题解答：

https://matplotlib.org/faq/usage_ffaq.html#what-is-a-backend

如果这看起来太复杂，可以考虑切换到 Jupyter notebook。就本书而言，我们将把图表直接放在生成它们的代码下方。

#### 6.1.1 绘制分布图

我们能做的最简单的事情是绘制直方图。`distplot` 函数（*distribution plot* 的缩写）接受一个值列表，可以是 pandas Series 的形式。与 seaborn 的其他函数不同，`distplot` 无法处理缺失数据，因此我们必须先调用 `dropna` 从 Series 中移除缺失值：

```python
# gc_histogram.py

sns.distplot(euk["GC%"].dropna())
```

![](img/60e99b1546ef4b03aa6b756179ce8661_51_0.png)

这看起来已经相当不错了。Seaborn 选择了合理的箱数、令人愉悦的蓝色配色方案，以及从 Series 名称中获取的 x 轴标签。默认情况下，它绘制一个显示每个箱中数据点数量的条形图，以及使用核密度估计对底层分布的估计。

让我们看看一些可能想要更改的选项。我们将把函数调用分成多行，以便于注释和阅读：

```python
# gc_histogram_custom.py

# set the shape of the plot
plt.figure(figsize=(8, 4))

sns.distplot(
    euk["GC%"].dropna(),  # this is our series of values
    color="red",  # change the color
    bins=100,  # set the number of bins
    kde=False,  # don't calculate KDE
)

# set the x limit between 0 and 100 for a percentage
plt.xlim((0, 100))

# set a title for the chart
plt.title("Distribution of GC percentage across eukaryote genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_52_0.png)

由于所有的 seaborn 绘图函数都有很多参数，而且大多数时候我们只想更改少数几个，因此我们严重依赖使用关键字参数。

请注意，要生成此图，我们需要同时使用 seaborn 和 matplotlib。图表的某些方面，如颜色和箱数，是 `distplot` 的参数，但其他方面，如标题和 x 轴限制，必须通过调用 `plt` 中的函数来设置。

瞥一眼上面图表中 GC 百分比的分布，看起来可能存在几个不同的子群体。为了看看这些是否对应于界，让我们分别绘制属于每个界的基因组。我们将使用 pandas 获取不同唯一界名称的列表，并从数据框中选择仅属于该界的基因组。然后，我们将为每组基因组调用一次 `distplot`，并附加一个标签，以便 seaborn 可以为我们绘制图例。如果我们为每组绘制直方图，图表会非常杂乱，因此我们将使用 `hist=False` 避免绘制条形图，只绘制 KDE：

```python
# gc_histogram_multiple.py

plt.figure(figsize=(8, 4))

# for each unique kingdom...
for kingdom in euk["Kingdom"].unique():

    # ...select just the rows for that kingdom...
    one_kingdom = euk[euk["Kingdom"] == kingdom]

    # ... and plot the GC values
    sns.distplot(one_kingdom["GC%"].dropna(), hist=False, label=kingdom)

plt.title(
    "Distribution of GC percentage for genomes\nbelonging to different kingdoms"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_53_0.png)

看起来属于不同界的基因组确实具有不同的 GC 百分比分布。注意设置标题的一个有用技巧：如果我们知道标题会很长，可以插入换行符将其分成多行。

像这样比较几个不同组之间值分布的可视化，通常更适合使用分类图来处理。我们稍后会看到这方面的例子。

#### 6.1.2 可视化两个变量之间的关系

从查看单个变量（我们上面示例中的 GC 百分比）的分布，下一个逻辑步骤是查看两个变量的联合分布。这是散点图的工作，在 seaborn 中由 `relplot`（*relationship plot* 的缩写）函数处理。

`relplot` 的接口与 `distplot` 有些不同。我们不是传递一组值，而是传递一个数据框，以及我们想要放在 X 轴和 Y 轴上的列名。让我们看看基因组大小和基因数量之间的关系：

```python
# size_genes_scatter.py

sns.relplot(data=euk, x="Size (Mb)", y="Number of genes")

plt.title("Genome size vs number of genes\n for all genomes")
```

在所有选项保持默认的情况下，我们得到一个普通的散点图，其中每个点代表一个基因组。请注意，与`distplot`不同，`relplot`可以轻松处理缺失数据，因此我们无需进行过滤。

上图展示了现实数据中常见的一个问题：存在一个基因组大小异常大的离群值，它将其他数据点压缩到左侧，使得难以观察数据模式。我们可以通过手动设置X轴范围来解决这个问题，但更简单的方法是使用pandas过滤数据框，排除那些非常大的基因组：

```python
# filtered_size_genes_scatter.py

sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000],
    x="Size (Mb)",
    y="Number of genes"
)

plt.title("Genome size vs number of genes\n for genomes < 5000 Mb")
```

排除离群值后，其他数据点之间的关系更容易观察。

这种指定绘图数据的方式起初可能看起来有些奇怪（尽管对于使用过R语言`ggplot`包的用户来说会很熟悉）。我们不是直接给`relplot`一组X和Y值来绘图，而是将整个数据框传递给它，然后指定哪些列用于确定每个点的X和Y位置。

当我们开始映射其他属性时，这种思考图表的方式的好处就变得清晰了。通过设置`hue`参数，我们可以指定哪一列用于确定每个点的颜色。这是另一个基因组大小与基因数量关系的散点图，这次仅限于动物，并且用色调表示GC含量百分比。由于seaborn选择颜色比例尺的方式存在一个特点，最好在绘图前移除任何包含缺失数据的行：

```python
# hue_scatter.py

animals = (
    euk[euk["Kingdom"] == "Animals"].dropna()
)

sns.relplot(
    data=animals,
    x="Size (Mb)",
    y="Number of genes",
    hue="GC%"
)

plt.title("Genome size vs number of genes\n for animal genomes")
```

如果我们仔细选择映射方式，这可以让我们在单个图表中看到变量之间的多种关系。毫不奇怪，更大的基因组拥有更多基因，并且倾向于具有更适中的GC百分比——所有GC百分比的极端值（即非常浅或非常深的颜色）都位于图表的左侧。

我们可以映射的另一个属性是`size`。让我们绘制基因数量与蛋白质数量的关系图，并让每个点的大小由基因组大小决定。我们将重用在上一个示例中创建的过滤后的`animals`数据框：

```python
# point_size_scatter.py

sns.relplot(
    data=animals,
    x="Number of genes",
    y="Number of proteins",
    size="Size (Mb)",
    sizes=(2, 150),
)
plt.title("Number of genes vs number of proteins\n for animal genomes")
```

请注意，当我们使用`size`时，通常还需要设置`sizes`参数，该参数决定了我们希望点具有的最小和最大尺寸。这个图表很好地展示了关键关系——基因数量和蛋白质数量之间存在非常强的相关性，并且基因组大小倾向于随着两者一起增加。

没有什么能阻止我们同时使用`size`和`hue`：

```python
# complex_scatter.py

sns.relplot(
    data=animals,
    x="Number of genes",
    y="Number of proteins",
    size="Size (Mb)",
    sizes=(2, 150),
    hue="Publication year",
)
plt.title("Number of genes vs number of proteins\n for animal genomes")
```

但我们应该保持克制，因为试图在图表上呈现的细节越多，就越难解读。不同点属性的相对重要性是由我们的视觉工作方式决定的。研究表明，我们最容易看到点位置（X和Y）的模式，其次是大小，最后是色调，因此在决定将哪些变量映射到哪些属性时，请考虑这一点。

请记住，所有这些图表的起点都是pandas数据框，因此我们仍然可以使用之前看到的所有pandas工具。要绘制像基因密度这样不属于原始文件的内容，我们只需要先将其作为新列添加：

```python
# gene_density_scatter.py

# create gene density column
animals["Genes per Kb"] = animals["Number of genes"] / animals["Size (Mb)"] * 1000

sns.relplot(
    data=animals,
    x="Size (Mb)",
    y="Genes per Kb",
    color="purple",
)

plt.title("Genome size vs gene density\n for animal genomes")
```

## 动物基因组的基因组大小与基因密度

从之前的图表中我们知道基因组大小和基因数量之间存在很强的正相关关系，但这个图表告诉我们，基因密度的模式是相反的。大的基因组可能拥有更多基因，但它们也拥有更多的基因间DNA！虽然这个结果并不特别令人惊讶，但看到如此清晰的图表还是令人安心的。

## 7 特殊类型的散点图

上面示例中概述的选项将处理大多数散点图，至少在我们开始处理分类数据之前是这样（我们将在后面的章节中处理）。然而，有几种情况需要稍微更专业的散点图。

### 7.0.1 绘制大量点

第一种情况出现在我们拥有一个包含大量点的数据集时。我们在真核生物基因组数据中没有遇到这个问题，所以让我们看看我们的基因组组装重叠群数据集。这是一个没有缺失数据的纯CSV文件，因此我们可以使用`read_csv`而无需任何额外参数来加载它。我们将它存储在一个名为`con`的变量中，以免与其他数据集混淆：

```python
con = pd.read_csv("contigs.csv")
con.head()
```

| | name | length | GC | coverage | phylum |
|---|---|---|---|---|---|
| 0 | scaffold1_size1534183 | 1534183 | 0.4304 | 0.603315 | Bacteroidetes |
| 1 | scaffold2_size1255804 | 1255804 | 0.4237 | 1.266944 | Bacteroidetes |
| 2 | scaffold3_size1208507 | 1208507 | 0.5007 | 0.364660 | Armatimonadetes |
| 3 | scaffold4_size1204010 | 1204010 | 0.4281 | 0.499764 | Bacteroidetes |
| 4 | scaffold5_size1189196 | 1189196 | 0.4942 | 0.320681 | Proteobacteria |

这个数据集的行数比真核生物数据集多得多：

```python
len(con)
```

22497

让我们尝试可视化GC含量与长度之间的关系（请注意，对于这个数据集，GC是以*含量*（0到1之间）来衡量的，而在前一个数据集中，它是以*百分比*（0到100之间）来衡量的）：

```python
# all_contigs.py

g = sns.relplot(data=con, x="GC", y="length")
plt.title("GC content vs length for all contigs", pad=20)
```

我们首先注意到的是离群值的存在——少数非常长的重叠群。就像我们之前所做的那样，我们可以使用pandas来过滤这些值，以便更好地观察其余数据的分布：

```python
# filtered_contigs.py

sns.relplot(
    data=con[con["length"] < 100_000],
    x="GC",
    y="length"
)

plt.title("GC content vs length\nfor contigs < 100 Kb", pad=20)
```

这个图表中显然存在一些结构，但绘制的点数量太多，难以看清。点与点之间重叠得太厉害了。

有几种方法可以应对这个问题。一种选择是使用`alpha`参数将点设置为透明：

```python
# transparent_contigs.py

sns.relplot(
    data=con[con["length"] < 100_000],
    x="GC",
    y="length",
    alpha=0.01
)

plt.title("GC content vs length\nfor contigs < 100 Kb", pad=20)
```

将点的透明度设置为99%会使圆点变成模糊的云状，从而让我们能够辨识出一些之前无法看清的结构。看起来确实存在几个具有不同GC含量和长度范围的重叠群（contig）群体。

一个类似的想法是缩小点的尺寸，我们可以通过设置`s`参数来实现（`s`是*size*的缩写——记得之前提到过，当我们希望点的大小变化时，会使用`size`参数）。我们还需要通过将每个点的边框线宽设置为零来移除边框：

```python
# small_points_contigs.py

sns.relplot(
    data=con[con["length"] < 100_000],
    x="GC",
    y="length",
    s=1,
    linewidth=0
)
plt.title("GC content vs length\nfor contigs < 100 Kb", pad=20)
```

## 长度小于100 Kb的重叠群的GC含量与长度关系图

当数据点过多时，另一个选择是只绘制样本。seaborn中没有直接的选项来实现这一点，但幸运的是，使用pandas很容易做到：

```python
# sampled_contigs.py

sns.relplot(
    data=con[con["length"] < 100_000].sample(1000),
    x="GC",
    y="length"
)

plt.title(
    "GC content vs length for a random sample\n of 1000 contigs < 100 Kb",
    pad=20, # 为两行标题留出更多空间
)
```

前三种方法仍然使用散点图，其中绘制了单个数据点。为了摆脱这种方式，我们可以想象将图表区域划分为不同的区域，并根据该区域中的点数进行着色。这给了我们一种稍微更奇特的图表类型——*六边形分箱图（hexbin）*。我们可以使用`jointplot`函数并指定`kind=hex`参数在seaborn中绘制一个：

```python
# 仅包含长度小于100Kb的重叠群
g = sns.jointplot(
    data=con[con["length"] < 100_000],
    x="GC",
    y="length",
    kind="hex",
    gridsize=30,  # 六边形的宽度和高度数量
)

# 为图表设置总标题
g.fig.suptitle("GC content vs length for all contigs < 100 Kb", y=1.05)
```

注意，对于这种图表，我们通常使用`plt.title`设置标题的方法不再有效。原因我们将在后面的章节中介绍，我们需要存储绘图结果，使用`fig`属性获取图表的引用，然后调用`suptitle`来设置总标题。

可以将其视为直方图的二维等价物。正如直方图中每个条形的高度告诉我们有多少值落在该范围内一样，上面每个单元格的颜色告诉我们有多少点落在该区域。边际直方图分别显示了每个轴的分布。

这个六边形分箱图很好地说明了它的一个弱点：尺寸较大的异常值实际上从图表中消失了，因为在任何一个六边形中都没有足够的点使其密度高于背景水平。这是我们在许多类型的图表中看到的一个基本权衡——能够可视化大型数据集通常意味着我们放弃了观察单个点的能力。

鉴于我们实际上无法看到y轴上大约40000以上的任何数据，我们不妨通过使pandas过滤条件更严格来排除那些重叠群：

```python
# hexplot.py

# 仅包含长度小于40Kb的重叠群
g = sns.jointplot(
    data=con[con["length"] < 40000],
    x="GC",
    y="length",
    kind="hex",
    gridsize=30,  # 六边形的宽度和高度数量
)
# 为图表设置总标题
g.fig.suptitle("GC content vs length for all contigs < 40 Kb", y=1.05)
```

这使我们能够以更高的细节层次查看大部分数据。

如果说六边形分箱图是直方图的二维等价物，那么KDE（核密度估计）就是我们在`distplot`中看到的KDE线的二维等价物。要绘制KDE图（可能更常称为*等高线图*），我们调用`jointplot`函数并指定`kind=kde`：

```python
# kdeplot.py

# 仅包含长度小于40Kb的重叠群
g = sns.jointplot(
    data=con[con["length"] < 40000],
    x="GC",
    y="length",
    kind="kde",
    n_levels=10,
    shade=False,
    color="red",
)
g.fig.suptitle(
    "Contour plot of GC content vs length\n for all contigs < 40 Kb", y=1.05
)
```

这种类型的图表可能需要很长时间来绘制，因为需要进行大量计算来估计数据的底层分布。对于等高线图的样式设置，主要有两种方法：如上所述，使用`shade=False`时，我们只绘制等高线，这通常在等高线数量较少时效果良好（数量由`n_levels`参数指定）。

或者，使用`shade=True`时，我们可以使用`cmap`指定颜色映射并绘制带阴影的等高线。这通常需要更多的层级：

```python
# shaded_kdeplot.py

# 仅包含长度小于40Kb的重叠群
g = sns.jointplot(
    data=con[con["length"] < 40000],
    x="GC",
    y="length",
    kind="kde",
    n_levels=20,
    shade=True,
    cmap="OrRd",
)
g.fig.suptitle(
    "Contour plot of GC content vs length\n for all contigs < 40 Kb", y=1.05
)
```

通过使用`gist_earth`颜色映射，我们可以让我们的重叠群数据看起来像一座岛屿，有郁郁葱葱的绿色平原和白雪皑皑的山峰：

```python
# 仅包含长度小于40Kb的重叠群
g = sns.jointplot(
    data=con[con["length"] < 40000],
    x="GC",
    y="length",
    kind="kde",
    n_levels=20,
    shade=True,
    cmap="gist_earth",
)
g.fig.suptitle(
    "Island plot of GC content vs length\n for all contigs < 40 Kb", y=1.05
)
```

但这可能应该只作为实验室墙上的新奇装饰！

### 7.0.2 绘制回归线和置信区间

虽然seaborn不是一个统计包，但它确实为了可视化目的而执行了一些统计方法。各种回归函数不能很好地处理缺失数据或整数，因此为了避免错误，我们将首先创建一个数据副本，将所有整数列转换为浮点数，并移除所有缺失数据。我们还将过滤此副本以移除之前困扰我们的非常大的异常基因组：

```python
euk_float = euk[euk["Size (Mb)"] < 4_000].dropna()
euk_float["Number of genes"] = euk_float["Number of genes"].astype(float)
euk_float["Number of proteins"] = euk_float["Number of proteins"].astype(float)
euk_float["Publication year"] = euk_float["Publication year"].astype(float)
euk_float.info()
```

```
<class 'pandas.core.frame.DataFrame'>
Int64Index: 2365 entries, 0 to 8298
Data columns (total 9 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   Species           2365 non-null   string
 1   Kingdom           2365 non-null   string
 2   Class             2365 non-null   string
 3   Size (Mb)         2365 non-null   float64
 4   GC%               2365 non-null   float64
 5   Number of genes   2365 non-null   float64
 6   Number of proteins 2365 non-null  float64
 7   Publication year  2365 non-null   float64
 8   Assembly status   2365 non-null   string
dtypes: float64(5), string(4)
memory usage: 184.8 KB
```

我们将在本节的所有图表中使用此浮点数版本的数据集。

最明显的起点是线性回归。为此，我们将使用`lmplot`（*线性模型图*的缩写）。基本接口与我们讨论`relplot`时类似：

```python
# linear_regression_plot.py

sns.lmplot(
    data=euk_float, x="Size (Mb)", y="Number of genes", height=7,
)

plt.title("Regression of size vs number of genes\nfor genomes < 4Gb")
```

这样我们得到一条带有阴影95%置信区间的回归线。有几个常用选项：设置`ci=None`会关闭置信区间（并加快大数据集的绘图速度），设置`order`参数可以拟合多项式回归：

```python
# polynomial_regression_plot.py

sns.lmplot(
    data=euk_float,
    x="Size (Mb)",
    y="Number of genes",
    height=7,
    ci=None,
    order=2,
)

plt.title(
    "First order polynomial regression of size vs number of genes\nfor genomes < 4Gb"
)
```

一个显而易见的问题是如何获得回归的实际结果。无法从图中直接获取这些结果，但使用`scipy`并不难做到。我们必须确保使用浮点数版本的数据：

```python
from scipy import stats

stats.linregress(
    euk_float["Size (Mb)"], euk_float["Number of genes"],
)
```

```
LinregressResult(slope=9.241624440044749, intercept=11703.969342377162, rvalue=0.5834836793744449, pvalue=7.717426152313987e-216, stderr=0.2646126179180758)
```

从`stats.linregress`函数返回的对象中，我们可以获取斜率、截距和p值。

### 7.0.3 绘制成对关系图

我们最后一个特殊情况是需要绘制成对关系图。这通常发生在开始查看新数据集时，要么是为了识别可能值得更详细研究的变量，要么是作为快速的合理性检查，以寻找不应存在的明显相关性。

`pairplot`函数将接受一个数据框，并为所有数值变量对绘制散点图。这通常会生成一个大图，因此我们通常希望将单个图表变小，并将点的大小变小。实现此目的的参数（`height`和`plot_kws`）将在后面的章节中详细讨论。

```python
# pair_plot.py

g = sns.pairplot(
    data=euk_float,
    plot_kws={"s": 5},  # 绘制小点
    height=1.5,  # 使单个图表变小
)
g.fig.suptitle(
    "真核生物基因组数据集中的成对关系", y=1.05
)
```

### 真核生物基因组数据集中的成对关系

对于我们的真核生物基因组数据集，此图显示了许多我们已经知道的关系，例如基因组大小与基因/蛋白数量之间的相关性，以及基因数量与蛋白数量之间非常强的相关性。我们还可以看到，具有较大大小/基因数量/蛋白数量的基因组往往具有中等的GC百分比，并且是最近测序的（考虑到测序技术的日益普及，这是一个合理的模式）。

鉴于图表尺寸较小，绘制回归线通常有助于使模式更清晰。对于大量数据点，最好用不同的颜色绘制回归线，以便在点的背景下更容易看到。中性、浅色能产生良好的效果，弱化点的显示以突出回归线。就像我们单独的回归图一样，我们必须使用浮点数版本的数据：

```python
# styled_pair_plot.py

g = sns.pairplot(
    data=euk_float,
    kind="reg",
    plot_kws={"scatter_kws": {"color": "lightgrey", "s": 5}},
    height=1.5,
)

g.fig.suptitle("真核生物基因组数据集中的成对回归", y=1.05)
```

### 真核生物基因组数据集中的成对回归

注意传递`color`参数时的一个复杂之处——它需要放在一个两级字典中，因为它必须从`pairplot`传递到`regplot`，然后再从`regplot`传递到matplotlib的`scatter`函数。我们将在关于图表样式的章节中解释这些特殊参数。

除了确认我们已经注意到的模式外，回归线还使其他一些模式变得清晰。GC百分比与基因/蛋白数量/大小之间存在明显的负相关。虽然确实最大的基因组是最近测序的，但年份与大小之间并没有很强的相关性——如果有的话，整体相关性是负的，这可能是由于现代DNA测序技术使得测序小基因组变得非常便宜。

我们这里还有一个很好的例子，说明简单线性回归未能识别的模式：大型基因组倾向于具有中等GC水平的趋势。这说明了将点和回归线一起绘制的价值——仅仅看回归线的斜率，我们可能会得出结论认为没有什么有趣的事情发生。切换到`order=2`的多项式回归线能更好地捕捉这种模式：

```python
# polynomial_pair_plot.py

g = sns.pairplot(
    data=euk_float,
    kind="reg",
    plot_kws={"scatter_kws": {"color": "lightgrey", "s": 5}, "order": 2},
    height=1.5,
)
g.fig.suptitle(
    "真核生物基因组数据集中的成对多项式回归", y=1.05
)
```

## 8 根据类别调整图表

在前几章中，我们探索了seaborn绘制散点图的能力，这些散点图展示了连续数值变量的各种组合。这里有一个最近的例子，它同时改变了标记的大小和颜色：

```python
# 仅选择动物并移除缺失数据
animals = euk[euk["Kingdom"] == "Animals"].dropna()

sns.relplot(
    data=animals,
    x="Number of genes",
    y="Number of proteins",
    size="Size (Mb)",
    sizes=(2, 150),
    hue="Publication year",
)
plt.title("动物基因组的基因数量与蛋白数量\n")
```

思考这些散点图的一个有用方法是，每个点有四个属性——X位置、Y位置、颜色和大小——我们可以用它们来表示数据的不同属性。

到目前为止，我们所有的例子都使用连续数值列来表示这四个属性。让我们看看如果将`hue`映射到分类变量（让`size`表示基因组大小）会发生什么：

```python
# category_hue.py
animals = euk[euk["Kingdom"] == "Animals"].dropna()

sns.relplot(
    data=animals,
    x="Number of genes",
    y="Number of proteins",
    size="Size (Mb)",
    sizes=(2, 150),
    hue="Class",
)
plt.title(
    "不同纲动物基因组的基因数量与蛋白数量\n"
)
```

生成的图表正如我们所料：**纲**列中的每个不同值都被分配了不同的颜色。请注意，默认情况下，seaborn会选择一个分类调色板，即相邻纲具有非常不同颜色的调色板。

因此，`hue`参数可以用于表示连续变量或分类变量。我们的其他属性呢？嗯，没有什么能阻止我们使用`x`或`y`与分类变量：

```python
# category_axis.py

sns.relplot(
    data=animals,
    y="Class",
    x="Number of genes",
    size="Size (Mb)",
    sizes=(2, 150),
)
plt.title("不同纲动物基因组的基因数量\n")
```

但除非我们只有很少的数据点，否则结果往往不太有信息量。这种类型的图表试图显示一种完全不同的关系类型：它不是查看基因数量与蛋白数量之间的关系，而是显示不同纲之间基因数量的差异。对于显示这些数据，有更好的选择，我们将在未来的章节中详细探讨。

我们也可以使用`size`来表示类别，但在大多数情况下这没有帮助：

```python
# category_size.py

sns.relplot(
    data=animals,
    x="Number of genes",
    y="Number of proteins",
    size="Class",
    sizes=(2, 150),
)
plt.title(
    "不同纲动物基因组的基因数量与蛋白数量\n"
)
```

我们不仅发现很难在图表上区分大小相似的点，而且图例具有误导性。它暗示，例如，昆虫和鱼类相似，因为它们的大小相似，而实际上纲的顺序是由它们在数据中出现的顺序决定的。很容易瞥一眼这个图例，然后混淆地认为线虫拥有最多的基因组，而熊猫会很容易地告诉我们这是错误的：

```python
animals["Class"].value_counts()
```

```
Insects         155
Mammals         137
Birds            82
Fishes           72
Other Animals    63
Roundworms       63
Flatworms        21
Reptiles         16
Amphibians        4
Name: Class, dtype: Int64
```

从这些例子中，我们看到颜色在显示数据方面具有独特的灵活性；根据调色板，它可以同样好地表示数值数据或分类数据。

那么，如果`x`、`y`和`size`不适合表示类别，除了`hue`之外，我们还有什么其他选择？使用`relplot`时，我们可以使用标记样式，只要类别数量不是太大。这里我们将使用pandas只选择两个纲，然后将`class`列分配给`style`参数：

```python
# category_style.py

my_genomes = euk[euk["Class"].isin(["Birds", "Fishes"])]

sns.relplot(
    data=my_genomes,
    x="Number of genes",
    y="Number of proteins",
    style="Class",
)
plt.title("鸟类和鱼类基因组的基因数量与蛋白数量\n")
```

在这张图中，两种标记样式足以展示鱼类基因组往往比鸟类基因组拥有更多基因和蛋白质的模式，尽管存在一些重叠。

或许将数据分类最有效的方法就是简单地绘制多个具有相同坐标轴的图表。这种方法有许多名称（不同的工具称之为 *trellis*、*lattice* 或 *grid chart*），但在这里我们称之为 *small multiples*（小多图）。我们可以通过在 `relplot` 中将列名分配给 `row` 和 `col` 参数来绘制这些图。

以下是与前一个示例相同的数据，但不同类别并排显示：

```python
# col_scatter_plot.py

g = sns.relplot(
    data=my_genomes, x="Number of genes", y="Number of proteins", col="Class",
)

g.fig.suptitle("Number of genes vs. number of proteins", y=1.05)
```

由于两个图共享相同的坐标轴，因此很容易进行比较。请注意，现在每个图都有自己的标题，告诉我们它显示的是哪个类别，因此要显示总标题，我们需要在图形上调用 `suptitle`。事实上，`relplot` 总是创建一个图表网格，即使我们只绘制一个图。这就是我们用于返回值的变量名 `g` 背后的原因。使用总标题时，我们必须通过设置 `y` 参数来告诉 seaborn 我们希望图表和标题之间有多少空间。我们上面使用的值 `1.05` 通常看起来不错，但如果我们想要更多间距，可以增加它。

如果我们分别设置 `col` 和 `row`，我们将得到一个二维网格。让我们比较组装成染色体或支架的动物和植物基因组。过滤器现在相当复杂，所以我们将在单独的一行中进行。

```python
# grid_plot.py

data = euk[
    (euk["Kingdom"].isin(["Plants", "Animals"]))
    & (euk["Assembly status"].isin(["Chromosome", "Scaffold"]))
    & (euk["Size (Mb)"] < 5000)
    ]

g = sns.relplot(
    data=data,
    x="Size (Mb)",
    y="Number of proteins",
    col="Kingdom",
    row="Assembly status",
    aspect=1.5,
    height=3,
    s=10,
)

g.fig.suptitle("Size vs. number of proteins for plant and animal genomes", y=1.05)
```

## 植物和动物基因组的大小与蛋白质数量关系

绘制小多图时，我们通常会明确设置一些样式选项，以使图表看起来更合适。在上面的示例中，我们设置了每个图的形状和大小，并使标记大小比通常更小，以适应图表较小的区域。小多图非常适合在单个图中显示一系列不同的模式。在上图中，我们可以看到：

- 基因组大小与蛋白质数量之间的总体关系
- 这种关系是否受状态或界的影响
- 四个不同类别中基因组大小和蛋白质数量的分布
- 属于四个不同类别的样本数量

因此，我们可以指出，基因组大小和蛋白质数量之间通常存在正相关关系，处于染色体状态的动物（右上角）似乎具有更高比例的大型基因组，并且数量最多的基因组属于动物，并组装成支架（右下角）。

当我们想使用具有大量变量的单个类别来显示小多图时，一个有用的技巧是换行。当值具有自然顺序时，这特别有效。例如，**年份** 列的行为类似于类别，因为它取多个离散值，但这些值具有明显的顺序。尝试在单行上显示 20 个单独的图（每年一个）有明显的缺点，但如果我们指定 `col_wrap`，则可以将每行限制为合理数量的图表：

```python
# wrapped_columns.py

g = sns.relplot(
    data=data,
    x="Size (Mb)",
    y="Number of proteins",
    col="Publication year",
    col_wrap=4,
    hue="Assembly status",
    height=2,
    s=20,
)

g.fig.suptitle(
    """Size vs. number of proteins for plant and animal genomes
in different years""",
    y=1.05,
)
```

## 不同年份植物和动物基因组的大小与蛋白质数量关系

这次使用颜色来表示状态，我们可以看到，虽然基因组大小和基因数量之间的总体关系多年来没有变化，但 2005 年后测序的基因组更可能处于支架状态。我们还可以看到测序基因组数量随时间的普遍增加。当我写这篇文章时，是 2019 年年中，这解释了最后一个图表中样本量明显下降的原因！

理论上，我们可以在单个图表上使用 `col`、`row`、`hue`、`style` 和 `size` 来显示五个不同的类别，但实际上，如此密集的图表很少有用。

我们可以使用相同的三个条件变量（`row`、`col` 和 `hue`）与 `lmplot` 为每组绘制单独的回归线：

```python
# grid_regression_plot.py

g = sns.lmplot(
    data=data,
    x="GC%",
    y="Number of proteins",
    col="Kingdom",
    hue="Assembly status",
)
g.fig.suptitle(
    """Linear regression of GC% vs. number of proteins
for plant and animal genomes""",
    y=1.05,
)
```

回顾我们之前的示例，当查看整个数据集时，蛋白质数量与 GC 百分比的相关性并不特别强。上图显示，在动物和植物基因组内，相关性很强，但在每个组中方向相反。进一步按状态划分并查看置信区间表明，对于处于支架状态的基因组，相关性更稳健（尽管这可能只是由于样本量更大；在比较不平衡组的回归时必须小心）。

上面的一对图显示了使用小多图可能被认为的一个缺点。因为 x 轴在图之间共享，所以范围必须容纳所有点。这通常会导致相当多的空白空间。在我们的图中，最高的植物 GC 约为 70%，所以这是我们的 X 轴最大值。但最高的动物 GC 只有 50% 左右，因此动物图表的右侧有空白空间。

虽然这看起来像是浪费空间，但它比另一种选择更好——如果我们允许坐标轴具有独立的范围，那么将很难比较两个图，而这正是使用小多图的全部意义！

## 9 seaborn 中的分类轴

在前几章中，我们已经看了 seaborn 可以生成的几种不同的图表类型，从基本的散点图开始，然后是回归图、等高线图和六边形图。虽然这些都是不同的图表类型，但它们都属于同一家族——旨在显示两个连续变量如何联合分布的图表。这些图表从根本上帮助我们回答关于两个变量之间关系的问题，这可以是简单的相关性情况或更复杂的模式。通过将其他变量映射到颜色和样式等属性，以及使用小多图将数据集划分为组，我们还可以了解组间关系的差异。

在本章中，我们将讨论 seaborn 图表类型的另一个主要家族：那些主要允许我们查看值分布如何在组间不同的图表。在这里，我们找到了著名的图表类型，如箱线图和条形图，以及较少使用的类型，如蜂群图和小提琴图。所有这些类型的共同点是，一个轴是类别，另一个是连续变量。

### 9.1 分类图的类型

鉴于具有分类轴的不同图表类型数量相对较多，拥有某种组织框架是有用的。因此，在本章中，我们将遵循优秀的 seaborn 教程的指导，并根据每个类别实际绘制的内容来划分类型。对于小型数据集，可能可以绘制每个数据点，给我们一个 *strip plot*（条带图）或 *swarm plot*（蜂群图）。当点太多无法绘制每一个时，我们可以采用以 *box*（箱线图）、*violin*（小提琴图）或 *boxen*（箱形图）形式绘制分布。对于非常大的数据集，或者具有大量类别的数据集，我们可以只绘制每个类别的值的点估计以及一些变异性度量，给我们一个 *bar*（条形图）或 *point*（点图）。

对于本章的示例，我们将主要集中在探索不同图表类型的用途上，因此我们将只关注每个图表最有用和最有趣的选项，而不是试图详尽地列出变体。我们将使用 seaborn 的默认值来设置每个图表外观的大部分方面，除了偶尔改变配色方案以增加一些变化。我们将在未来的章节中详细讨论图表样式，特别强调颜色的作用。

为了使我们能够专注于图表本身，我们将限制自己使用仅使用原始数据而没有太多处理的示例，除了过滤数据。我们的主要真核生物基因组数据集只有几个分类变量可供查看，因此我们的许多示例将围绕相同的主题。当我们将来深入研究使用 pandas 的更高级处理时，我们将能够探索分类图的更多变化。为了避免多次重复过滤，我们将首先制作几个可重用的过滤数据框：

```python
animals = euk[euk["Kingdom"] == "Animals"].dropna()

animals_and_plants = euk[
    (euk["Kingdom"].isin(["Animals", "Plants"])) & (euk["Size (Mb)"] < 5000)
].dropna()
```

### 9.2 分类散点图

绘制每个点的分类图表家族有时统称为 *categorical scatter plots*（分类散点图）。实际上，我们已经见过一个分类散点图的例子，当时我们尝试将分类列传递给 `relplot`：

```python
sns.relplot(
    data=animals, y="Class", x="Number of genes", aspect=2,
)
plt.title("Number of genes for animal genomes in different classes")
```

#### 9.2.1 条形图

首先，让我们尝试使用 `catplot` 函数（该名称是 *category plot* 的缩写）进行完全相同的函数调用：

```python
# strip_plot.py

sns.catplot(
    data=animals, y="Class", x="Number of genes", aspect=2,
)
plt.title("Number of genes for animal genomes in different classes")
```

这是 `catplot` 生成的默认分类图表类型，称为 *条形图*。观察 seaborn 在其中一个轴被明确假定为分类轴时如何尝试显示相同的数据集，这很有启发性。Y 轴上的网格线已经消失，因为垂直间距现在没有意义，并且不同的类别已被自动分配了不同的颜色。最显著的变化是，seaborn 在每个点的 Y 位置添加了一些随机噪声，以避免点相互覆盖。

在上面的例子中，这并没有完全成功，因为有太多点聚集得太近，无法避免碰撞。尽管如此，我们仍然可以辨别出许多模式——从这张图表可以清楚地看出，不同类别的动物具有不同数量的基因；同一类别的动物具有大致相似数量的基因；大多数类别至少有一些动物没有预测的基因；并且许多类别有少数异常值，其预测基因数量非常多。这张图表还告诉我们，每个类别中的样本数量并不相等：我们的数据集中哺乳动物显然比两栖动物多。

对于点数非常少的数据集，特别是如果点不是紧密聚集的，条形图可以很好地分离点，特别是如果我们增加允许的抖动量。例如，只取那些已组装成染色体的动物基因组：

```python
# jitter.py

sns.catplot(
    data=animals[animals["Assembly status"] == "Chromosome"],
    y="Class",
    x="Number of genes",
    aspect=2,
    jitter=0.3,
)
plt.title("Number of genes for scaffold animal genomes\n in different classes")
```

这给我们提供了一个几乎可以看到每个点的图表。在这两个图表中，类别的顺序仅由它们在数据框中出现的顺序决定。

正如我们在 `relplot` 中看到的那样，`catplot` 理解 `hue`、`row` 和 `col` 来映射不同的分类列，因此可以进一步细分数据。让我们看看每年测序的植物和动物基因组的大小，使用颜色来表示组装状态。我们将移除任何大于 5000 Mb 的异常基因组，以便更容易看到模式。就像使用 `relplot` 绘制小多图一样，我们需要为整个图形设置标题：

```python
# grid_strip_plot.py

g = sns.catplot(
    data=animals_and_plants,
    x="Publication year",
    y="Size (Mb)",
    aspect=2,
    hue="Assembly status",
    row="Kingdom",
)

g.fig.suptitle(
    "Genome size for plants and animals in different assembly status", y=1.05
)
```

与前面的例子不同，这里我们将分类列切换到了 X 轴。注意我们的分类列排序方式的差异：因为 **Publication year** 具有数值数据类型，seaborn 自动将其按正确顺序排列。相比之下，不同组装状态的顺序由它们在数据中首次出现的顺序决定，实际上相当烦人。组装状态有一个自然的排序，从最小的序列片段到最大的片段（或从最差到最好）：它依次是 Contig -> Scaffold -> Chromosome -> Complete Genome。在后面的章节中，我们将看到如何告诉 pandas 这个顺序；目前我们可以通过设置 `hue_order` 参数来强制执行我们想要的顺序：

```python
# ordered_grid_strip_plot.py

g = sns.catplot(
    data=animals_and_plants,  # workaround for https://github.com/mwaskom/seaborn/issues/1761
    x="Publication year",
    y="Size (Mb)",
    aspect=2,
    hue="Assembly status",
    hue_order=["Contig", "Scaffold", "Chromosome", "Complete Genome"],
    row="Kingdom",
)

g.fig.suptitle(
    "Genome size for plants and animals in different assembly status", y=1.05
)
```

现在我们已经修正了顺序，这是一个很好的例子，展示了 seaborn 的设计如何能够使用很少的代码设置一个相当复杂的图表。我们可以看到两组基因组的数量如何随时间增加，尽管动物比植物增加得更显著。植物测序基因组的平均大小增加了，但动物则没有那么多。颜色向我们展示了自 2010 年左右以来测序的绝大多数动物基因组已组装到支架状态，而植物基因组的状态则变化更大。

我们甚至可能注意到，动物基因组似乎大致分为两组，一组相对较大，一组相对较小，在 1000 到 2000 Mb 之间存在一个缺口。我们可能怀疑这两组对应于分类群，我们可以通过将颜色切换为表示纲来轻松验证这一点：

```python
# taxonomy_plot.py

g = sns.catplot(
    data=animals_and_plants,
    x="Publication year",
    y="Size (Mb)",
    aspect=2,
    hue="Class",
    row="Kingdom",
    palette="Set2",
)

g.fig.suptitle("Genome size for plants and animals colored by class", y=1.05)
```

这证实了我们的怀疑：大于 2000 Mb 的动物基因组组主要对应于哺乳动物，而小于 1000 Mb 的则对应其他纲。注意 seaborn 在找到足够颜色来表示所有不同纲时有点困难，因此有些颜色被重复使用了。十二个组可能太多，无法用颜色表示。

#### 9.2.2 群集图

我们绘制每个点的另一个选择是群集图，我们可以通过向 `catplot` 函数传递 `kind='swarm'` 来获得。条形图在点上添加随机噪声，而群集图使用布局算法来尝试防止点重叠。如果我们再次绘制动物染色体基因组，我们可以看到效果：

```python
# swarm_plot.py

sns.catplot(
    data=animals[animals["Assembly status"] == "Chromosome"],
    y="Class",
    x="Number of genes",
    aspect=2,
    kind="swarm",
)
plt.title("Number of genes for scaffold animal genomes in different classes")
```

与条形图一样，群集图在点不是太紧密聚集的小数据集上效果最好。点的布局方式让我们对分布有了一些洞察，这在条形图中可能不明显。例如，上面我们可以看到，对于哺乳动物和鱼类，有几组基因组具有非常相似的基因数量，由垂直排列的点表示。这些很可能是同一物种的多个基因组，它们被类似地注释了。

我们可以通过设置 `hue` 在群集图中很好地利用颜色。例如，让我们比较线虫（圆形蠕虫）和扁形虫（扁平蠕虫）的 GC%：

```python
# hue_swarm_plot.py

sns.catplot(
    data=euk[euk["Class"].isin(["Roundworms", "Flatworms"])],
    x="Class",
    y="GC%",
    height=6,
    kind="swarm",
    hue="Assembly status",
    aspect=0.7,
    hue_order=["Contig", "Scaffold", "Chromosome", "Complete Genome"],
)

plt.title("GC% of roundworms and flatworms\nin different assembly status")
```

通过使用色调来表示组装状态（注意我们复用了之前示例中的`hue_order`列表），我们可以很好地概览GC百分比在不同类别和组装状态下的分布情况。

我们还可以将`row`和`col`参数与`catplot`能生成的任何图表类型结合使用。下面是一个小型多图示例，比较了哺乳动物和鸟类在每年发布的基因组大小分布：

```python
# grid_swarm_plot.py

g = sns.catplot(
    data=euk[euk["Class"].isin(["Mammals", "Birds"])],
    x="Class",
    y="Size (Mb)",
    height=2.5,
    kind="swarm",
    col="Publication year",
    col_wrap=5,
)
g.fig.suptitle(
    "Sizes of genomes for mammals and birds published in each year", y=1.05
)
```

## 每年发布的哺乳动物和鸟类基因组大小

该图表展示了群集图方法的优缺点。主要优点在于，通过绘制每个数据点，我们可以看到更抽象图表中缺失的细节层次。例如，在2017年和2018年，我们可以看到一大片大小几乎相同的哺乳动物基因组。我们可能猜测这些属于同一个基因组测序项目，这可以通过统计物种数量来验证：

```python
(
    euk[
        (euk["Class"] == "Mammals")
        & (euk["Publication year"] == 2018)
    ]
    ["Species"]
    .value_counts()
)
```

Homo sapiens 51
Bubalus bubalis 2
Tursiops truncatus 2
Phascolarctos cinereus 2
Bos indicus x Bos taurus 2
..
Equus asinus asinus 1
Pongo abelii 1
Tursiops aduncus 1
Canis lupus dingo 1
Puma concolor 1
Name: Species, Length: 48, dtype: Int64

果然，在2017年和2018年有一个大型项目研究人类的结构变异。

群集图方法的主要局限性可以从最后几年的图表中看出。当数据点数量足够大时，水平空间不足以避免点重叠，导致我们最终在最左和最右位置得到成团的点。

当数据点多到无法有效绘制所有点时，我们需要放弃单独显示每个点的想法，转而使用以分布形式显示数据摘要的图表。

### 9.3 分布图

#### 9.3.1 箱线图

最熟悉的图表类型可能是*箱线图*。让我们从一个非常简单的例子开始：查看属于每个界的基因组的GC百分比分布。如果我们让`catplot`使用其默认图表类型——条带图：

```python
sns.catplot(data=euk, x="Kingdom", y="GC%")

plt.title("Distribution of GC% across kingdoms")
```

我们可以很容易地看到，如果尝试绘制每个点，点太多以至于无法辨别任何模式。添加`kind='box'`：

```python
# box_plot.py

sns.catplot(data=euk, x="Kingdom", y="GC%", kind="box")
plt.title("Distribution of GC% across kingdoms")
```

给我们一个更易读的图表。对于每个类别，箱体显示了包含75%数据的范围，并有一条水平线显示中位数值。须线显示了超出箱体1.5倍四分位距的范围，任何超出该范围的值都作为单独的点绘制。

即使这个简单的图表也显示了数据的许多特征。我们可以看到植物和动物的GC百分比往往低于其他界；有些植物的GC非常高，有些动物的GC非常低；植物和动物的GC百分比范围往往比其他组更受限。每个箱体内水平线的位置也告诉我们一些关于分布的信息。例如，动物的线靠近箱体顶部，这表明中位数值在四分位距中较高——换句话说，分布有一个延伸到低GC值的长尾。

因为我们仍然使用`catplot`函数进行绘图，我们仍然可以使用颜色和小型多图，使用完全相同的参数集。这使我们能够用相对较少的代码设置复杂的图表。举个例子，让我们查看数据的一个非常具体的子集，只找出2017年和2018年的植物和动物基因组。这是pandas的工作：

```python
data = euk[
    (euk["Kingdom"].isin(["Plants", "Animals"]))
    & euk["Publication year"].isin([2017, 2018])
]
```

现在我们可以构建一个箱线图，显示两个界之间的GC百分比，并进一步按年份和组装状态分离：

```python
# col_boxplot.py

data = euk[
    (euk["Kingdom"].isin(["Plants", "Animals"]))
    & euk["Publication year"].isin([2017, 2018])
]

g = sns.catplot(
    data=data,
    x="Kingdom",
    y="GC%",
    kind="box",
    hue="Assembly status",
    col="Publication year",
)

g.fig.suptitle(
    "Distribution of GC% in plant and animal genomes published in 2017 and 2018",
    y=1.05,
)
```

注意这里在处理各种颜色时的一个微妙之处。Seaborn知道在我们绘制的数据集中，没有**Complete Genome**组装状态的基因组，因此该特定类别在图表中缺失。然而，我们遇到了与之前注意到的组装状态顺序相同的问题：它们不是我们想要的顺序。如果我们尝试用之前相同的方法来修复问题，通过显式设置顺序：

```python
g = sns.catplot(
    data=data,
    x="Kingdom",
    y="GC%",
    kind="box",
    hue="Assembly status",
    col="Publication year",
    hue_order=["Contig", "Scaffold", "Chromosome", "Complete Genome"],
)

g.fig.suptitle(
    "Distribution of GC% in plant and animal genomes published in 2017 and 2018",
    y=1.05,
)
```

我们有一个新问题——现在**Complete Genome**组装状态出现在图例中，即使它没有出现在图表中，这可能会引起混淆。还有一个奇怪的间隙，那里有不存在的**Complete Genome**箱体的空间。我们将在未来的章节中看到如何避免这两个问题。

箱线图的一个显著特点是它们只呈现值分布的相当高层次的摘要。这既是优点也是缺点。优点在于它允许我们处理相当多的类别，同时仍然拥有可读的图表：

```python
# wide_boxplot.py

sns.catplot(
    data=euk,
    x="Class",
    y="GC%",
    kind="box",
    aspect=3,
    color="orange",
    height=4,
)

plt.xticks(rotation=90)
plt.title("Distribution of GC% across genomes in each class")
```

但缺点在于它隐藏了值实际分布的细节。我们实际上可以在第一个箱线图示例中看到这个限制的例子，其中我们比较了不同界的GC%分布：

```python
sns.catplot(data=euk, x="Kingdom", y="GC%", kind="box")
plt.title("Distribution of GC% across kingdoms")
```

正如我们之前讨论的，这显示了几个有趣的模式，但对每个类别内分布的形状知之甚少。

#### 9.3.2 小提琴图

小提琴图试图将箱线图的高层次视图与关于值分布的一些额外信息结合起来。这是与上面相同的图表，使用`kind='violin'`：

```python
# violin_plot.py

sns.catplot(data=euk, x="Kingdom", y="GC%", kind="violin")
plt.title("Distribution of GC% across kingdoms")
```

这种图表类型使用核密度估计来绘制底层分布的估计值，揭示了对于植物、动物和真菌，GC值的分布是强双峰的，表明它至少由两个不同的亚群组成。

因为小提琴图显示的是分布的估计值，而不是直接基于值本身，所以它们有时设计起来更复杂，需要我们做出几个决定。

首先，我们必须决定是否将分布扩展到观测点的限制之外。Seaborn的默认行为是这样做，在小提琴图的上下文中这是完全合理的。如果我们假设我们的数据集只包含数据的样本（在这种情况下，是属于每个界生物的所有基因组），那么它不太可能包含GC百分比最高和最低的基因组。然而，这在解释图表时可能会引起混淆。我们可以在上面的图表中看到这个问题，其中植物的GC分布尖端低于零。由于GC是以百分比测量的，这显然没有意义！我们可以通过将`cut`设置为零来获得相反的行为——即，在观测值的限制处截断分布：

```python
sns.catplot(data=euk, x="Kingdom", y="GC%", kind="violin", cut=0)
plt.title("Distribution of GC% across kingdoms")
```

还有一个带宽参数 `bw`，它能有效控制分布的平滑程度。将此值设得更低：

```python
sns.catplot(data=euk, x="Kingdom", y="GC%", kind="violin", cut=0, bw=0.1)
plt.title("Distribution of GC% across kingdoms")
```

会得到更详细的分布，这可能揭示有用的模式，但也更容易受到少量数据点的影响。

另一个选项是我们希望如何缩放每个小提琴图。将 `scale` 参数设置为 `'count'` 会将每个小提琴图的宽度设置为观测值的数量：

```python
sns.catplot(
    data=euk, x="Kingdom", y="GC%", kind="violin", cut=0, scale="count"
)
plt.title("Distribution of GC% across kingdoms")
```

这使我们能够看到真菌的基因组数量远多于其他王国，但代价是更难看清其他王国的分布。

这些关于如何估计分布的额外决策，是我们为了能够展示比箱线图更多细节而付出的代价。

我们可以像使用箱线图一样，很好地利用颜色来增强小提琴图的效果。这里我们将使用 pandas 仅选择组装状态为 scaffold 或 chromosome 的基因组，并查看各王国基因数量的分布，用颜色表示组装状态。由于 seaborn 在撰写本文时尚未将 `Int64` 数据类型识别为数值型，我们将使用真核生物基因组数据集的浮点数版本：

```python
# hue_violin_plot.py

g = sns.catplot(
    data=euk_float[
        euk_float["Assembly status"].isin(["Scaffold", "Chromosome"])
    ],
    x="Kingdom",
    y="Number of genes",
    kind="violin",
    cut=0,
    hue="Assembly status",
    aspect=3,
    height=3,
)

plt.title("Distribution of number of genes across genomes from each kingdom")
```

请注意，由于我们仍然设置了 `cut = 0`，分布被截断在观测数据的极限处，导致一些小提琴图呈现出相当钝的末端，形状不像小提琴。

因为小提琴图是对称的，当我们只有两种颜色时，可以使用 `split = True` 将每种颜色放在一侧：

```python
# split_violin_plot.py

sns.catplot(
    data=euk_float[
        euk_float["Assembly status"].isin(["Scaffold", "Chromosome"])
    ],
    x="Kingdom",
    y="Number of genes",
    kind="violin",
    cut=0,
    hue="Assembly status",
    aspect=2,
    split=True,
)
plt.title("Distribution of number of genes across genomes from each kingdom")
```

这会得到一个更紧凑的图表。

由于小提琴图比箱线图更复杂，我们能够有效展示的最大类别数量往往比箱线图要少。如果我们尝试重复绘制显示各纲 GC 百分比分布的图表，就能看到这一点：

```python
sns.catplot(
    data=euk,
    x="Class",
    y="GC%",
    kind="violin",
    aspect=3,
    color="orange",
    height=4,
)

plt.xticks(rotation=90)
plt.title("Distribution of GC% across genomes from each class")
```

这个图表说明了小提琴图的另一个问题：连续刻度（这里是 GC 百分比）必须涵盖整个值域。因此，当我们有分布差异很大的类别——一些窄，一些宽——刻度最终会使得细节难以看清。

#### 9.3.3 箱线图变体

与小提琴图密切相关的是 *箱线图变体*。它类似于箱线图，但不是只显示单个四分位距，而是使用多个箱子来显示多个分位数。让我们再看一下我们的王国图表：

```python
# boxen_plot.py

sns.catplot(data=euk, x="Kingdom", y="GC%", kind="boxen")
plt.title("Distribution of GC% across genomes from each kingdom")
```

就它们呈现的细节水平而言，它们介于箱线图和小提琴图之间。上面的图表比简单的箱线图更能体现每个类别的偏度，但仍然掩盖了某些分布是双峰的事实。当我们有大量数据点、大量类别，并且相当确定分布大致呈正态分布，或至少是单峰分布时，箱线图变体可能是一个不错的选择。我们展示各纲 GC 百分比的图表就是一个很好的例子：

```python
# wide_boxen_plot.py

sns.catplot(
    data=euk, x="Class", y="GC%", kind="boxen", aspect=3, color="orange"
)

plt.xticks(rotation=90)
plt.title("Distribution of GC% across genomes from each class")
```

### 9.4 点估计图

当我们不太关心类别内值的分布，或者类别太多无法显示分布时，我们可能只想显示一个点估计值。

#### 9.4.1 条形图

对于没有自然顺序的类别，简单的条形图通常是解决方案：

```python
# bar_plot.py

sns.catplot(
    data=euk_float,
    y="Class",
    x="Number of genes",
    kind="bar",
    aspect=1,
    color="darkgreen",
)

plt.title(
    "Mean and 95% CI of number of genes\nfor genomes in different classes"
)
plt.xticks(rotation=90)
```

默认情况下，`kind = 'bar'` 会显示每个类别的平均值，以及通过自举法估计的 95% 置信区间。我们可以通过分别设置 `estimator` 和 `ci` 参数来选择不同的汇总统计量或置信区间范围。如果我们想跳过自举法，只显示标准差，可以传递 `ci = 'sd'`，或者通过传递 `ci = None` 完全省略置信区间：

```python
sns.catplot(
    data=euk_float,
    y="Class",
    x="Number of genes",
    kind="bar",
    aspect=1,
    color="darkgreen",
    estimator=np.median,
    ci=None,
)

plt.title("Median number of genes\nfor genomes in different classes")
plt.xticks(rotation=90)
```

一般来说，图表越简单，我们就能在不使观众困惑的情况下添加越多的额外信息。由于条形图本身非常简单，我们通常可以放心地添加额外的复杂层次。例如，这里有一个图表，显示了每个王国每年测序的基因组的平均基因数量：

```python
# hue_bar_plot.py

sns.catplot(
    data=euk_float,
    x="Publication year",
    y="Number of genes",
    kind="bar",
    hue="Kingdom",
    ci=None,
    aspect=3,
    height=4,
)

plt.title("Mean number of genes in genomes published in each year")
```

试图通过绘制单个点甚至分布来显示这些数据，会导致图表难以阅读。条形图的一个显著特点是它们在数值轴上包含零点。对于某些图表这是有意义的；在上面的例子中，基因数量是一个量，其中一些值非常小。对于其他数据集，在轴上包含零点可能没有太大意义。例如，让我们看看 GC 百分比的分布：

```python
sns.catplot(
    data=euk_float,
    y="Class",
    x="GC%",
    kind="bar",
    aspect=1,
    color="lightgreen",
    ci="sd",
    height=6,
)

plt.title(
    "Mean and standard deviation of GC percentage\nfor genomes in different classes"
)
plt.xticks(rotation=90)
```

这里的数值轴与我们之前的例子有根本的不同。首先，GC 测量值是百分比，而不是一个量，所以刻度中是否包含零点并不那么重要。而且值的范围更受限：最低的平均 GC 值约为 35%，所以图表的左半部分并没有真正展示任何有趣的内容。

#### 9.4.2 点图

在这种情况下，我们可能会转向最后一种分类图表类型；*点图*：

```python
# point_plot.py

sns.catplot(
    data=euk_float,
    y="Class",
    x="GC%",
    kind="point",
    aspect=1,
    color="lightgreen",
    ci="sd",
    join=False,
)

plt.title(
    "Mean and standard deviation of GC percentage\nfor genomes in different classes"
)
plt.xticks(rotation=90)
```

这为我们提供了一个带误差条的单点，并允许数值刻度采用任何最能展示数据的最小值。这使得更多的图表区域可以用于展示类别之间的差异。请注意，在此示例中我们需要传递 `join = False`，因为我们不希望点被连接在一起——类别（类）没有自然的顺序。

对于这个数据集，我们在解释误差条时必须小心，因为我们知道每个类别中的样本数量差异很大。

让我们尝试一个更复杂的例子，它以年份为类别，并使用颜色来代表界。与条形图不同，点图不能很好地处理缺失的类别——我们需要所有的界在每年至少有一个基因组，以便 seaborn 可以计算均值。因此，在绘制之前，我们将使用 pandas 仅获取植物、动物和真菌基因组，并且只考虑 2000 年之后的年份：

```python
# hue_point_plot.py

sns.catplot(
    data=euk[
        (euk["Publication year"] > 2000)
        & (euk["Kingdom"].isin(["Plants", "Animals", "Fungi"]))
    ],
    x="Publication year",
    y="Number of genes",
    kind="point",
    hue="Kingdom",
    aspect=3,
    height=4,
    orient="v",
)

plt.title("Mean number of genes in genomes published in each year")
```

因为在这种情况下，类别——年份——确实有自然的顺序，我们将使用默认的 `join` 参数，并允许 seaborn 连接这些点。上面的图显示了点图中一个非常常见的问题，即不同颜色的点具有相似的数值：这些点，尤其是误差条，往往会重叠。为了解决这个问题，我们可以传递 `dodge = True`，告诉 seaborn 沿着分类轴分开这些点：

```python
sns.catplot(
    data=euk[
        (euk["Publication year"] > 2000)
        & (euk["Kingdom"].isin(["Plants", "Animals", "Fungi"]))
    ],
    x="Publication year",
    y="Number of genes",
    kind="point",
    hue="Kingdom",
    aspect=3,
    height=4,
    dodge=True,
    orient="v",
)

plt.title("Mean number of genes in genomes published in each year")
```

查看数据，明显的异常值是 2003 年，该年测序的植物和动物基因组的平均基因数都非常低。为了找出原因，我们将使用 pandas 来查找这些行：

```python
(
    euk[
        (euk["Publication year"] == 2003)
        & (euk["Kingdom"].isin(["Animals", "Plants"]))
    ][["Species", "Kingdom", "Number of genes"]]
)
```

| Species | Kingdom | Number of genes |
|---|---|---|
| 58 Ciona savignyi | Animals | <NA> |
| 118 Drosophila pseudoobscura pseudoobscura | Animals | 16721 |
| 4954 Pan troglodytes | Animals | 271 |
| 4971 Canis lupus familiaris | Animals | <NA> |
| 4996 Apis mellifera | Animals | <NA> |
| 5084 Pan troglodytes | Animals | <NA> |
| 6927 Oryza sativa Japonica Group | Plants | 12165 |

结果发现，碰巧的是，那一年只有两个动物基因组和一个植物基因组有估计的基因数量，而且这些值都低于其他年份的平均值。

当恰好有两个类别时，我们可以使用点图来制作*斜率图*，我们的重点是不同颜色的值在两个类别之间如何变化。例如，我们可以查看从重叠群到染色体时蛋白数量如何变化，并使用颜色来显示不同的界：

```python
# slope_plot.py

sns.catplot(
    data=euk[
        (euk["Assembly status"].isin(["Contig", "Chromosome"]))
        & (euk["Kingdom"].isin(["Plants", "Animals", "Protists"]))
    ],
    x="Assembly status",
    y="Number of proteins",
    kind="point",
    hue="Kingdom",
    dodge=True,
    palette="Set2",
    order=["Contig", "Chromosome"],
    orient="v",
)

plt.title(
    "Mean and 95% CI of number of proteins \nfor genomes in different assembly states"
)
```

斜率使得很容易看出原生生物的模式与植物和动物的模式相反。

### 9.5 使用统计检验比较均值

考虑一个非常简单的条形图，它比较了爱丁堡和伦敦的平均每日温度：

```python
# compare_temp.py

sns.catplot(
    data=weather[weather["City"].isin(["London", "Edinburgh"])],
    x="City",
    y="Mean temperature",
    kind="bar",
    ci="sd",
)
plt.title(
    "Mean and standard deviation\n of daily temperature in London and Edinburgh"
)
```

一旦我们有两个并排的均值，我们自然想知道它们之间是否存在统计学差异。对于像上面这样样本量大且相等的简单情况，t 检验可能是首选：

```python
# ttest_temp.py

from scipy.stats import ttest_ind

edinburgh_temps = weather[weather["City"] == "Edinburgh"]["Mean temperature"]
london_temps = weather[weather["City"] == "London"]["Mean temperature"]

ttest_ind(edinburgh_temps, london_temps)
```

```
Ttest_indResult(statistic=-39.14694915007634, pvalue=0.0)
```

结果是一个包含 t 统计量和 p 值的元组。在我们的例子中，p 值非常低，以至于被四舍五入为零，因此我们可以非常有信心地认为平均温度确实不同。尽管我们必须小心——t 检验假设样本是独立的，但相邻日期的温度很可能高度相关。一个更公平的检验可能是选择单一天：

```python
# ttest_day.py

from scipy.stats import ttest_ind

edinburgh_temps = weather[
    (weather["Day of year"] == 200) & (weather["City"] == "Edinburgh")
]["Mean temperature"]

london_temps = weather[
    (weather["Day of year"] == 200) & (weather["City"] == "London")
]["Mean temperature"]

ttest_ind(edinburgh_temps, london_temps)
```

```
Ttest_indResult(statistic=-8.023971334693872, pvalue=1.0085574332604367e-12)
```

尽管现在我们是在问这两个城市在一年中的特定时间是否有不同的温度。这就是统计学的风险！

如果我们更喜欢非参数检验，我们可以使用 `scipy.stats` 模块中的不同函数——大多数都包含在内。对于具有非正态分布和不等样本量的样本，Mann-Whitney U 检验可能是合适的：

```python
# mwu_test.py

from scipy.stats import mannwhitneyu

# do plant and animals have different genome sizes?
mannwhitneyu(
    euk[euk["Kingdom"] == "Animals"]["Size (Mb)"],
    euk[euk["Kingdom"] == "Plants"]["Size (Mb)"],
)
```

```
MannwhitneyuResult(statistic=711017.0, pvalue=1.36713633671408e-27)
```

### 9.6 折线图

当类别数量变得非常大时，点图方法开始变得难以解释。为此，我们将使用每日平均温度数据集：

```python
weather.head()
```

| | City | Year | Month | Day of year | Day of month | Mean temperature |
|---|---|---|---|---|---|---|
| 0 | Berlin | 1960 | January | 1 | 1 | 6.4 |
| 1 | Berlin | 1960 | January | 2 | 2 | 8.1 |
| 2 | Berlin | 1960 | January | 3 | 3 | 5.4 |
| 3 | Berlin | 1960 | January | 4 | 4 | 3.9 |
| 4 | Berlin | 1960 | January | 5 | 5 | 6.0 |

如果我们想显示一年中温度的趋势，那么我们可以使用一年中的天数作为类别并绘制温度，使用颜色来代表每个城市。从默认的条带图中可以清楚地看出，点太多，类别也太多，无法单独绘制每一天：

```python
sns.catplot(
    data=weather[weather["City"].isin(["Berlin", "Edinburgh"])],
    x="Day of year",
    y="Mean temperature",
    hue="City",
    aspect=3,
    height=4,
)
plt.title(
    "Mean daily temperature for each day of the year\nsince 1960 in Berlin and Edinburgh"
)
```

因此，我们可能会尝试一个显而易见的方法，即绘制数据集覆盖的60年中，每年的日平均温度：

```python
sns.catplot(
    data=weather[weather["City"].isin(["Berlin", "Edinburgh"])],
    x="Day of year",
    y="Mean temperature",
    hue="City",
    aspect=3,
    height=4,
    kind="point",
    ci="sd",
)
plt.title(
    "Mean daily temperature for each day of the year\nsince 1960 in Berlin and Edinburgh"
)
```

然而，这张图看起来也不太理想。由于我们有366个类别——对应一年中的每一天，包括闰年——“一年中的天数”这个变量的行为更像一个数值变量，而不是分类变量。点图的点和误差条完全重叠，并且由于seaborn为每个类别都添加了标签，x轴标签也同样重叠。

作为替代方案，我们可以回到`relplot`并传入`kind='line'`：

```python
# line_plot.py

sns.relplot(
    data=weather[weather["City"].isin(["Berlin", "Edinburgh"])],
    x="Day of year",
    y="Mean temperature",
    hue="City",
    aspect=3,
    height=4,
    kind="line",
    ci="sd",
)

plt.title(
    "Mean daily temperature for each day of the year\nsince 1960 in Berlin and Edinburgh"
)
```

这给我们提供了一张图，其中均值由一条连续的线表示，而不是单独的点；误差条则被一个连续的阴影区域取代，向我们展示标准差。将“一年中的天数”视为连续变量而非类别，也使得seaborn可以避免绘制每一个标签，而只绘制合理数量的网格线。

### 9.7 计数图

这里最后要提到的一种分类图是：显示每个类别中的样本数量，而不是某个数值的估计值。在后面的章节中，我们将看到如何使用pandas的分组功能来实现这一点，但我们也可以直接使用`catplot`，通过传入`kind='count'`并省略`x`或`y`变量来实现：

```python
# count_plot.py

sns.catplot(
    data=euk,
    x="Publication year",
    kind="count",
    aspect=3,
    height=4,
    hue="Assembly status",
)

plt.title(
    "Total number of genomes sequenced in different assembly status over time"
)
```

#### 9.7.1 总结

在本章中，我们介绍了许多不同的分类图类型。尽管seaborn提供了种类繁多的分类图，但它们都是通过一个函数`catplot`生成的，只需向`kind`参数传递不同的值即可。这对我们程序员来说是个好消息，因为这意味着我们只需学习一个用于设置颜色、布局小多图等的接口，然后就可以将其应用于各种不同的图表类型。

为了避免混淆我们可以为`kind`参数赋的不同值，请记住我们在本章开头讨论的三大类。如果我们想绘制每一个单独的点，我们有`'strip'`和`'swarm'`。如果我们想绘制分布，我们有`'box'`、`'violin'`和`'boxen'`。而如果我们想绘制点估计值，我们有`'bar'`和`'point'`，以及使用`relplot`进行线图绘制的选项。

## 10 使用seaborn设置图表样式

在上一章的示例中，我们探索了不同的数据呈现方式，并让seaborn自行决定图表的外观。对于许多可视化来说，这些决定是完全足够的，使我们能够将精力集中在探索数据上，而不是担心美观问题。然而，最终我们需要对图表进行更多的控制。

使用seaborn时，有几种不同的方法可以改变图表的外观。最简单的方法是在调用seaborn函数时提供参数。这对于控制图表大小、形状和配色方案等非常有效。然而，在seaborn函数层面只实现了有限数量的选项（这是可以理解的，因为潜在的自定义范围非常庞大）。

为了控制seaborn层面未实现的图表外观方面，我们可以向底层的matplotlib函数提供函数。这比直接使用seaborn需要更多的工作，并且通常需要我们深入研究matplotlib的复杂结构以找到正确的参数名称。这种方法的好处是，它允许我们控制seaborn未实现的图表方面。

作为最后的手段，如果我们无法通过向seaborn或matplotlib传递参数来获得想要的图表，我们可以让seaborn使用其默认设置绘制图表，然后调用生成对象的方法来设置其属性。这种方法需要最多的代码，但它允许我们做一些否则不可能做到的事情。

对于数据可视化来说，样式设置最重要的方面可能是颜色的使用。由于这是一个如此重要的话题，本书后面将用一整章来讨论它。

对于本章中的许多图表，我们只想使用动物基因组数据，因此我们首先在这里定义一个可以重复使用的变量：

```python
animals = euk[euk["Kingdom"] == "Animals"].dropna()
```

### 10.1 向seaborn函数传递美学参数

与`distplot`不同，后者我们必须依赖matplotlib来控制图表大小，`relplot`在内部处理大小和形状。我们不是给出宽度和高度，而是给出一个`height`参数和一个`aspect`参数。`aspect`参数决定了宽度与高度的比率，因此当`aspect=2`时，我们得到一个宽度是高度两倍的图表：

```python
# aspect.py

sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000],
    x="Size (Mb)",
    y="Number of genes",
    aspect=2,
)

plt.title("Genome size vs number of genes for genomes < 5000 Mb")
plt.xlabel("size (Megabases)")
```

这非常方便，因为它意味着我们可以独立地控制图表的*大小*和*形状*。要设置各种标签，最简单的方法是像我们在介绍pandas时讨论的那样，设置描述性的列名。如果我们只需要更改几个列名，`rename`方法可能会有所帮助：

```python
# 调整列名
new_animals = animals.rename(
    columns={
        "Number of genes": "Number of predicted genes",
        "Number of proteins": "Number of predicted proteins",
        "GC%": "GC percentage",
    }
)
new_animals.head()
```

| Species | Kingdom | Class | ... | Number of predicted proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|
| 34 Caenorhabditis briggsae | Animals | Roundworms | ... | 21959 | 2002 | Chromosome |
| 35 Caenorhabditis elegans | Animals | Roundworms | ... | 28420 | 2001 | Complete Genome |
| 36 Brugia malayi | Animals | Roundworms | ... | 11472 | 2002 | Scaffold |
| 37 Aedes aegypti | Animals | Insects | ... | 28317 | 2017 | Chromosome |
| 38 Aedes albopictus | Animals | Insects | ... | 42912 | 2016 | Contig |

由于seaborn的标签直接取自列名，这将自动修复所有图表中的标签，无需我们做任何额外操作：

```python
sns.relplot(
    data=new_animals,
    x="Number of predicted genes",
    y="Number of predicted proteins",
    size="Size (Mb)",
    sizes=(2, 150),
    hue="GC percentage",
)
plt.title("Number of genes vs number of proteins\n for animal genomes")
```

这还有几个额外的好处：这意味着我们使用pandas绘制的任何表格都会获得更好的标签：

```python
new_animals.describe()
```

| | Size (Mb) | GC percentage | Number of predicted genes | Number of predicted proteins | Publication year |
|---|---|---|---|---|---|
| count | 613.000000 | 613.000000 | 613.000000 | 613.000000 | 613.000000 |
| mean | 1126.914765 | 39.444252 | 21475.202284 | 28342.721044 | 2013.929853 |
| std | 1026.477620 | 4.194044 | 9662.588264 | 14840.070530 | 3.799721 |
| min | 1.255350 | 21.577700 | 3.000000 | 3.000000 | 2001.000000 |
| 25% | 256.132000 | 37.200000 | 14664.000000 | 17758.000000 | 2012.000000 |
| 50% | 807.712000 | 41.000000 | 20019.000000 | 24730.000000 | 2015.000000 |
| 75% | 2009.190000 | 41.900000 | 26692.000000 | 37422.000000 | 2017.000000 |
| max | 6250.350000 | 51.595500 | 79667.000000 | 119294.000000 | 2019.000000 |

并且它提高了`relplot`函数调用的可读性，因为更具描述性的名称被用作参数。

在像jupyter notebook这样的交互式环境中工作时，一个有用的技巧是将列名列表显示在某个地方：

```python
new_animals.columns
```

```python
Index(['Species', 'Kingdom', 'Class', 'Size (Mb)', 'GC percentage',
       'Number of predicted genes', 'Number of predicted proteins',
       'Publication year', 'Assembly status'],
      dtype='object')
```

这使我们可以在需要时随时复制和粘贴列名。

如果我们不想更改列名，可以在绘制图表后手动设置标签。对于轴标签来说，这并不太困难：

### 10.2 设置样式和上下文

当我们需要对图表进行更精细的控制时，可以使用 seaborn 的上下文管理器。这是一个功能强大的工具，但也是控制图表诸多方面的最佳方式。

使用时，我们需要创建一个字典，其中包含我们想要设置的图表各种元素。以下是一个更改多项设置的示例：

```
options = {
    "grid.linewidth": 5.0,  # make grid lines thick
    "axes.titlesize": 18.0,  # make title large
    "xtick.major.width": 3,  # make tick lines thick
    "axes.linewidth": 3,  # make axis lines thick
    "axes.facecolor": "lightpink",  # make background pink
    "axes.edgecolor": "green",  # make axis lines green
    "xtick.bottom": True,  # show ticks on the x axis
    "grid.linestyle": "--",  # make grid dotted
}
```

请注意，这只是一个普通的 Python 字典。现在我们将这个字典传递给 `plt.rc_context` 上下文管理器。注意绘图代码需要缩进，因为它位于上下文管理器块内：

```
# set_styles.py

options = {
    "grid.linewidth": 5.0,  # make grid lines thick
    "axes.titlesize": 18.0,  # make title large
    "xtick.major.width": 3,  # make tick lines thick
    "axes.linewidth": 3,  # make axis lines thick
    "axes.facecolor": "lightpink",  # make background pink
    "axes.edgecolor": "green",  # make axis lines green
    "xtick.bottom": True,  # show ticks on the x axis
    "grid.linestyle": "--",  # make grid dotted
}

with plt.rc_context(options):
    sns.relplot(
        data=animals, x="Number of genes", y="Number of proteins", height=6
    )
    plt.title("Number of genes vs number of proteins\n for animal genomes")
    plt.xlabel("Number of predicted genes")
    plt.ylabel("Number of predicted proteins")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_130_0.png)

我们这样使用上下文管理器的原因是为了确保对一个图表的更改不会影响另一个图表。通常情况下，最好没有充分理由不要更改样式。Seaborn 的默认设置在使数据易于解读方面做得非常出色，更改更有可能分散注意力而非提供帮助。毕竟，使用 seaborn 这样的库的主要好处之一就是让我们无需担心样式细节，从而专注于数据探索。

### 10.3 将关键字参数传递给底层函数

我们在 seaborn 的介绍中提到，它使用 matplotlib 函数进行实际绘图。事实上，很多时候将 seaborn 视为 matplotlib 的一个相当复杂的封装器会很有帮助。

由于 seaborn 旨在成为一个高级绘图库，其函数通常只接受最重要的参数来控制图表的属性。然而，它们都有一些机制可以将参数传递给底层的 matplotlib 函数。对于某些 seaborn 函数，这种机制就是简单地接受任意关键字参数并将其传递给 matplotlib。

例如，`relplot` 在幕后使用 matplotlib 的 `scatter` 函数。`s` 参数在 matplotlib 的 `scatter` 函数中设置标记大小。因此，当调用 `relplot` 时，我们可以传递 `s` 参数——即使它不是 `relplot` 的参数——`relplot` 会负责将其传递给 matplotlib 的 `scatter` 函数：

```
# marker_size.py

sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000],
    x="Size (Mb)",
    y="Number of genes",
    s=10,  # specify small marker size
)

plt.title("Genome size vs number of genes\n for genomes < 5000 Mb")
plt.xlabel("size (Megabases)")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_131_0.png)

这种技术通常需要做相当多的研究——我们必须找出我们正在使用的 seaborn 函数对应的底层 matplotlib 函数，然后去查找它的参数。不过，这些信息很容易从文档中获得，一旦我们知道，这是一种非常方便的方式，可以将所有内容放在一个函数调用中。

在某些情况下，这种方法会引起麻烦。一种情况是我们试图向 matplotlib 传递一个也是 seaborn 函数一部分的参数。例如，matplotlib 的 `scatter` 函数接受一个参数 `c` 来指定颜色。但如果我们试图将图表更改为橙色：

```
sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000],
    x="Size (Mb)",
    y="Number of genes",
    c="orange",  # specify orange color
)
```

我们会得到一个错误：`Supply a 'c' argument or a 'color' kwarg but not both ...`。

`relplot` 已经在使用 matplotlib `scatter` 的 `color` 参数，因此我们的 `c` 参数与之冲突。解决方法是像我们之前看到的那样，直接将 `color` 传递给 `relplot`：

```
# passing_color.py

sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000],
    x="Size (Mb)",
    y="Number of genes",
    color="orange",  # specify orange color
)

plt.title("Genome size vs number of genes\n for genomes < 5000 Mb")
plt.xlabel("size (Megabases)")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_132_0.png)

类似地，seaborn 的 `distplot` 使用 matplotlib 的 `hist` 函数来绘制直方图部分。matplotlib 的 `hist` 函数接受一个布尔参数 `cumulative` 来确定是否绘制累积直方图（该参数默认为 `False`）。要将此参数传递给 `hist` 函数，我们必须使用一种稍有不同的机制。

请记住，`distplot` 默认绘制直方图和底层分布的估计：

```
sns.distplot(euk["GC%"].dropna())
plt.title("Distribution of GC% for all genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_133_0.png)

为了实现这一点，它实际上使用了两个底层的 matplotlib 函数：`hist` 绘制条形，`plot` 绘制线条。因此，如果我们向 `distplot` 传递 `cumulative=True`，它如何知道应该传递给哪个底层的 matplotlib 函数呢？

为了避免这种歧义，`distplot` 不接受任意关键字参数，而是接受一对特殊参数，称为 `hist_kws` 和 `kde_kws`，它们分别包含我们想要传递给底层 matplotlib 函数 `hist` 和 `plot` 的参数。因此，要绘制累积直方图，我们将 `cumulative=True` 参数打包到一个字典中，并像这样传递：

```
# cumulative_hist.py

sns.distplot(euk["GC%"].dropna(), hist_kws={"cumulative": True}, kde=False)
plt.title("Cumulative histogram of GC% for all genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_134_0.png)

这种通用模式将适用于我们将在后续章节中看到的其他 seaborn 函数。只使用单个底层 matplotlib 函数的函数将简单地传递无法识别的关键字参数，而使用两个或更多底层函数的函数将接受关键字/值对的字典。

### 10.4 编辑图表

我们数据可视化工具包中的一个基本工具是能够以图形方式编辑图表。能够这样做有两个目的。首先，对于一次性图表（例如，用于海报或出版物），这意味着我们可以进行所需的更改，而无需翻阅 matplotlib 文档查找相关关键字。但即使对于我们打算以编程方式制作的图表，在图形编辑器中尝试不同的样式，然后再找出进行这些更改所需的代码，通常也要快得多。

能够以图形方式编辑我们的图表需要两件事。首先，我们需要将图表保存为 SVG 格式（可缩放矢量图形的缩写）。这很容易：只需使用以 `.svg` 结尾的文件名调用 `plt.savefig`：

```
sns.distplot(euk["GC%"].dropna(), hist_kws={"cumulative": True}, kde=False)
plt.title("Cumulative histogram of GC% for all genomes")
plt.savefig("hist.svg")
```

其次，我们需要一个 SVG 编辑器程序——换句话说，一个允许我们将图表作为形状和文本的集合而不是单个像素的集合来操作的程序。对于 Windows 和 Mac 用户，Adobe Illustrator 是最受欢迎的。对于 Linux 用户，Inkscape 是一个不错的起点。还有许多免费的在线 SVG 编辑器，足以完成基本任务。

## 11 在 seaborn 中使用颜色

### 11.1 颜色与调色板

在我们可以在图表上设置的所有属性中，颜色可能是最复杂的。部分原因在于其灵活性：我们可以用它来表示数值数据和分类数据，不同的颜色组合适用于不同的场景。部分原因在于我们有多种表示颜色的方式。还有一部分原因在于单个颜色与调色板之间的相互作用。

在本章中，我们将纯粹探讨在 seaborn 中有效使用颜色的方法。我们将混合使用过去几章中见过的所有图表类型，因为它们与颜色的交互方式各不相同。我们还将花一些时间讨论使用颜色时的最佳实践。

与前面的章节一样，数据的几个子集将使我们的代码更易于阅读：

```python
animals = euk[euk["Kingdom"] == "Animals"].dropna()
```

#### 11.1.1 设置颜色

对于不使用颜色来表示任何内容的图表，我们通常可以向函数传递一个参数来设置颜色。对于 `relplot` 函数，该参数就是 `color`，我们可以使用命名颜色来设置它：

```python
# named_color.py

sns.relplot(
    data=animals, x="Size (Mb)", y="Number of genes", color="purple",
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_135_0.png)

或者十六进制颜色代码：

```python
# hex_color.py

sns.relplot(
    data=animals, x="Size (Mb)", y="Number of genes", color="#00b3c7",
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_136_0.png)

或者一个表示红、绿、蓝分量的 0 到 1 之间的值的元组：

```python
# rgb_color.py

sns.relplot(
    data=animals, x="Size (Mb)", y="Number of genes", color=(1, 0.5, 0),
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_137_0.png)

你可以轻松找到在线工具来帮助你选择颜色。一个有用的资源是 HTML 颜色名称列表：https://en.wikipedia.org/wiki/Web_colors#HTML_color_names

### 11.2 使用调色板

对于像上面这样的单色示例，颜色的选择对图表的可读性影响不大。只要我们避免选择对比度太低、难以看清的颜色：

```python
sns.relplot(
    data=animals,
    x="Size (Mb)",
    y="Number of genes",
    color="mintcream",  # 太接近白色了！
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_138_0.png)

我们就不会出大错。事实上，许多简单的图表即使完全不使用颜色也看起来很棒：

```python
# grey_chart.py

sns.catplot(
    data=euk, kind="box", x="Kingdom", y="GC%", color="white", height=4
)
plt.title("Distribution of GC%\n for genomes in different kingdoms", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_139_0.png)

然而，大多数时候我们将使用颜色来表示图表中的某些内容——要么是数值变量，要么是类别。每当我们处理多种颜色时，我们就是在处理一个*调色板*。

### 11.3 用于顺序数据的调色板

要更改大多数图表的配色方案，我们使用 `palette` 参数。使用此参数有许多不同的方式，但目前最简单的方法是传入现有 matplotlib 调色板的名称。matplotlib 调色板分为不同类型；对于我们这里的数值数据，我们需要一个*顺序*调色板。

为方便起见，这里有一张图展示了最有用的顺序调色板——这些调色板将较高的值映射到更饱和的颜色，通常最容易解释：

![](img/60e99b1546ef4b03aa6b756179ce8661_140_0.png)

让我们以基因组大小与基因数量的图表为例，使用颜色来表示 GC 百分比：

```python
# sequential_palette.py

sns.relplot(
    data=animals,
    x="Size (Mb)",
    y="Number of genes",
    hue="GC%",
    palette="YlOrBr",
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_141_0.png)

人们常常忍不住使用各种“彩虹”调色板，因为它们能产生色彩非常丰富的图表：

```python
sns.relplot(
    data=animals, x="Size (Mb)", y="Number of genes", hue="GC%", palette="jet",
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_142_0.png)

但这些调色板往往会使解释变得更困难，因为它们用不同的颜色而不是像顺序颜色映射中那样用同一颜色的不同深浅来表示值的变化。

上图中所有命名的顺序调色板都可以通过在名称末尾添加 `_r` 来反转。因此，我们可以将较高的值映射到较浅的颜色：

```python
# reversed_palette.py

sns.relplot(
    data=animals,
    x="Size (Mb)",
    y="Number of genes",
    hue="Publication year",
    palette="OrRd_r",
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_143_0.png)

鉴于内置调色板种类繁多，我们很少需要使用其他调色板。但是，如果我们想要一个自定义调色板，我们可以取一个颜色，并使用 `light_palette` 或 `dark_palette` 函数来创建一个调色板。令人困惑的是，如果我们从一个深色开始，需要使用 `light_palette`，反之亦然。因此，要构建一个以紫色开始的调色板：

```python
# custom_sequential_palette.py

sns.relplot(
    data=animals,
    x="Size (Mb)",
    y="Number of genes",
    hue="Publication year",
    palette=sns.light_palette("purple", as_cmap=True),
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_144_0.png)

### 11.4 用于分类数据的调色板

上一节中的所有调色板都是顺序的：即相似的值被映射到相似的颜色。这正是我们处理数值数据时想要的，因为它使我们能够看到模式和趋势。然而，这恰恰是我们处理分类数据时**不**想要的。考虑我们之前的箱线图：

```python
sns.catplot(
    data=euk, kind="box", x="Kingdom", y="GC%", color="white", height=4
)
plt.title("Distribution of GC%\n for genomes in different kingdoms")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_145_0.png)

让我们添加一些颜色：

```python
sns.catplot(
    data=euk, kind="box", x="Kingdom", y="GC%", palette="BuGn", height=4
)
plt.title("Distribution of GC%\n for genomes in different kingdoms")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_146_0.png)

这看起来当然更漂亮了，但问题在于颜色现在具有误导性。原生生物和植物颜色相似这一事实会误导我们的大脑，让我们认为它们在某种程度上是相似的。事实上，它们在这个图表中颜色相似的原因是它们在数据集中恰好以那个顺序出现。

对于没有自然顺序的类别，我们需要一个*定性*调色板。在 seaborn 中，我们可以从 `Set1`、`Set2`、`Set3`、`Pastel1`、`Pastel2`、`Dark2` 和 `Accent` 中选择。所有这些调色板都经过设计，以避免相似的颜色相邻：

![](img/60e99b1546ef4b03aa6b756179ce8661_147_0.png)

如果我们为箱线图选择其中一个，看起来会好得多：

```python
# categorical_palette.py

sns.catplot(
    data=euk, kind="box", x="Kingdom", y="GC%", palette="Set2", height=4
)
plt.title("Distribution of GC%\n for genomes in different kingdoms")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_148_0.png)

这将帮助我们避免对颜色的误解。

在上面的简单箱线图中，颜色除了让图表更具吸引力外，并没有真正增加任何东西。然而，一旦我们有多个图表，颜色就可以发挥更重要的作用。例如，让我们通过为每一年绘制一个单独的图表，将这个图表转换为小多图：

```python
# grid_color.py

g = sns.catplot(
    data=euk[euk["Publication year"] > 2013],
    kind="box",
    x="Kingdom",
    y="GC%",
    palette="Dark2",
    height=3.5,
    col="Publication year",
    col_wrap=3,
)
g.fig.suptitle("Distribution of GC% for genomes in different kingdoms", y=1.05)
```

## 不同界别基因组的GC%分布

![](img/60e99b1546ef4b03aa6b756179ce8661_149_0.png)

现在颜色变得更有用了。尽管它显示了冗余信息——它告诉我们界别，而界别在x轴上也有标注——但在不同年份的图表之间找到匹配的方框要容易得多。

当我们想在多个不同类型的图表中使用相同的类别时，颜色也会非常有用。让我们绘制一组匹配的小倍数散点图，显示大小与基因数量的关系，这些图也按界别着色：

```python
# scatter_grid.py

g = sns.relplot(
    data=euk[euk["Publication year"] > 2013],
    x="Size (Mb)",
    y="Number of genes",
    palette="Dark2",
    height=3.5,
    col="Publication year",
    col_wrap=3,
    hue="Kingdom",
)
g.fig.suptitle(
    "Genome size vs. number of genes for genomes in different kingdoms", y=1.05
)
```

## 不同界别基因组的大小与基因数量关系

![](img/60e99b1546ef4b03aa6b756179ce8661_150_0.png)

交叉引用这两组图表是一项棘手的任务，但如果我们为类别（在本例中是界别）使用一致的颜色，这项任务就会变得容易得多。假设我们注意到2014年散点图中的一些深绿色点，其基因数量相对于其大小来说超出了预期，并且想检查这组基因组的GC%是否也存在异常值。如果在箱线图中没有匹配的颜色，我们就必须查看散点图的图例，找出深绿色对应哪个界别，然后转到相关的箱线图，沿着x轴查找，直到找到匹配的方框。实际上，我们所要做的就是寻找匹配的颜色——我们甚至不一定需要知道我们正在查看哪个界别。

请注意，使用此技术时，我们必须确保类别的顺序匹配。在本例中它们是匹配的，但我们总是可以通过使用`order`和`hue_order`参数来强制执行。

制作自定义定性调色板很简单；我们只需列出颜色名称、十六进制代码或RGB元组：

```python
# custom_category_colors.py

sns.catplot(
    data=euk,
    kind="box",
    x="Kingdom",
    y="GC%",
    palette=["salmon", "gold", "seagreen", "indigo", "firebrick"],
    height=4,
)
plt.title("Distribution of GC%\n for genomes in different kingdoms")
None
```

![](img/60e99b1546ef4b03aa6b756179ce8661_151_0.png)

我们必须注意seaborn的一个怪癖，即为分类图选择调色板时的默认行为。如果我们创建一个最多有10个类别的分类图，它默认会选择一个定性调色板：

```python
sns.catplot(data=euk, kind="bar", x="Kingdom", y="Number of genes", orient="v")
plt.title("Distribution of GC%\n for genomes in different kingdoms")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_152_0.png)

但如果我们有超过10个类别，它会选择一个顺序调色板：

```python
sns.catplot(
    data=euk, kind="bar", x="Class", y="Number of genes", aspect=3, orient="v"
)
plt.title("Distribution of GC%\n for genomes in different classes")
plt.xticks(rotation=45, horizontalalignment="right")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_152_1.png)

这会导致我们之前看到的那种解释问题。由于这种行为，在探索数据集时，很容易意外地创建一个使用了不恰当调色板的图表。

### 11.5 发散调色板

我们需要考虑的最后一种调色板需要一些解释。*发散*调色板是顺序的，因为它们是连续的——相似的值映射到相似的颜色。但它们旨在用于我们希望值范围中间的某个值被视为中性的情况。一个例子将使这一点变得清晰。

给定我们的动物基因组数据框，我们知道我们可以轻松地获得一个序列的平均值——例如，GC百分比：

```python
animals["GC%"].mean()
```

```
39.44425220228385
```

因此，我们可以创建一个新序列来存储每个GC百分比与平均值的差值，并将其存储为新列：

```python
animals["GC difference from mean"] = animals["GC%"] - animals["GC%"].mean()
animals.head()
```

| Species | Kingdom | Class | ... | Publication year | Assembly status | GC difference from mean |
|---|---|---|---|---|---|---|
| 34 Caenorhabditis briggsae | Animals | Roundworms | ... | 2002 | Chromosome | -1.747652 |
| 35 Caenorhabditis elegans | Animals | Roundworms | ... | 2001 | Complete Genome | -4.012552 |
| 36 Brugia malayi | Animals | Roundworms | ... | 2002 | Scaffold | -7.945252 |
| 37 Aedes aegypti | Animals | Insects | ... | 2017 | Chromosome | -1.277552 |
| 38 Aedes albopictus | Animals | Insects | ... | 2016 | Contig | 0.955648 |

这个新列告诉我们，对于每个基因组，其GC百分比是高于还是低于动物的平均水平，以及相差多少。

现在让我们在图表中使用它。如果我们把新列放在一个轴上，解释起来就很容易：中心线右侧的点具有高于平均值的GC。我们可能做的唯一调整是设置x轴限制，使其围绕零点对称：

```python
# difference_plot.py

animals["GC difference from mean"] = animals["GC%"] - animals["GC%"].mean()

sns.relplot(data=animals, x="GC difference from mean", y="Number of genes")
plt.xlim(-15, 15)
plt.title("Number of genes vs. GC difference\n from mean for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_154_0.png)

然而，当我们把这个新列用作色调时，事情就变得有点棘手了：

```python
sns.relplot(
    data=animals,
    x="Size (Mb)",
    y="Number of genes",
    hue="GC difference from mean",
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_155_0.png)

我们真正感兴趣的是看到每个点的GC是高于还是低于动物的平均水平，即差值是正还是负。但正如我们从图例中看到的，对应于零的特定紫色阴影并不容易辨认。对于我们见过的任何顺序调色板，我们都会遇到同样的问题。

解决方案是使用发散调色板，它在中间有一个中性颜色，我们可以用它来表示零。例如，RdBu调色板从红色到蓝色，中间经过白色。如果我们使用它作为调色板，颜色将更容易解释：

```python
# diverging_palette.py

animals["GC difference\n from mean"] = animals["GC%"] - animals["GC%"].mean()

sns.relplot(
    data=animals,
    x="Size (Mb)",
    y="Number of genes",
    hue="GC difference\n from mean",
    palette="RdBu",
    hue_norm=(-10, 10),  # make zero the middle of the color scale
)
plt.title("Genome size vs number of genes\n for animal genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_156_0.png)

从比例尺可以看出，红色点是负值，蓝色点是正值，颜色的饱和度告诉我们每个点距离零点有多远。这使得我们很容易看出，具有大量基因的大型基因组往往比动物平均水平具有更高的GC百分比。一个小提示：注意我们如何在新列的名称中放入换行符，使其在图例中看起来更美观。

每当我们想显示相对于某个中性点的值时，发散调色板都很有用。在讨论热图时，我们将广泛使用发散调色板，因为这是它们最常发挥作用的场景。以下是可用的发散调色板：

![](img/60e99b1546ef4b03aa6b756179ce8661_157_0.png)

### 11.6 冗余使用颜色

数据可视化中颜色的最佳用途之一可以是添加冗余信息。我们已经在小倍数箱线图中看到了一个例子：

```python
g = sns.catplot(
    data=euk[euk["Publication year"].isin([2016, 2017, 2018])],
    kind="box",
    x="Kingdom",
    y="GC%",
    palette="Dark2",
    height=3.5,
    col="Publication year",
)
g.fig.suptitle("Distribution of GC% for genomes in different kingdoms", y=1.05)
None
```

在这张图表中，每个条形的颜色在某种意义上是冗余的，因为它告诉我们所属的界，而这一点我们也可以通过查看X轴标签得知。然而，它仍然很有用。如果我们想比较某个特定界在不同出版年份的情况，找到匹配的颜色比在X轴上找到匹配的标签要容易得多。试试看：看看要弄清楚2016年与2017年发表的原生生物基因组的GC%是否存在差异需要多长时间，然后尝试使用单色版本回答同样的问题：

```python
g = sns.catplot(
    data=euk[euk["Publication year"].isin([2016, 2017, 2018])],
    kind="box",
    x="Kingdom",
    y="GC%",
    color="lightskyblue",
    height=3.5,
    col="Publication year",
)
g.fig.suptitle("Distribution of GC% for genomes in different kingdoms", y=1.05)
None
```

在解读复杂图表时，冗余是一件好事。通过让我们的视觉系统关注图表的两个方面——在这个例子中是颜色和X位置——我们使比较变得更容易。
其他方面通常也是如此。例如，我们可以在散点图中冗余地使用颜色和标记样式：

```python
# color_and_marker.py

sns.relplot(
    data=euk[euk["Class"].isin(["Mammals", "Birds"])].dropna(),
    x="Size (Mb)",
    y="Number of genes",
    hue="Class",
    palette="Set1",
    style="Class",
)
plt.title("Genome size vs number of genes\n for mammal and bird genomes")
```

这里我们用红色圆圈表示哺乳动物基因组，用蓝色叉号表示鸟类基因组。当然，这意味着我们不能像之前那样使用颜色来显示第三个变量。

对于数值列，同时使用颜色和大小可能很有用：

```python
# color_and_size.py

sns.relplot(
    data=euk[euk["Class"].isin(["Birds"])].dropna(),
    y="Number of proteins",
    x="Number of genes",
    hue="Size (Mb)",
    palette="YlOrBr",
    size="Size (Mb)",
    sizes=(2, 100),
)
plt.title("Number of genes and number of proteins\n for bird genomes")
```

这将双重强调最大值，这些值现在由既更大又更饱和的点表示。

我们可以通过在点图中将颜色与样式结合来实现类似的效果，方法是将`linestyles`参数设置为我们想要的样式字符串列表：

```python
# color_and_style.py

sns.catplot(
    data=euk[
        (euk["Publication year"] > 2000)
        & (euk["Kingdom"].isin(["Plants", "Fungi"]))
    ],
    x="Publication year",
    y="Number of genes",
    kind="point",
    hue="Kingdom",
    linestyles=["-", "--"],
    aspect=3,
    height=4,
    dodge=True,
    orient="v",
)

plt.title(
    "Mean number of genes for plant and fungal genomes\nsequenced each year since 2001",
)
```

或者在折线图中通过将`style`参数设置为与`hue`相同的列来实现：

```python
# color_and_style_line.py

sns.relplot(
    data=weather[weather["City"].isin(["Berlin", "Edinburgh"])],
    x="Day of year",
    y="Mean temperature",
    hue="City",
    aspect=3,
    height=4,
    kind="line",
    style="City",
    ci="sd",
)

plt.title(
    "Mean daily temperature for each day of the year\nsince 1960 in Berlin and Edinburgh"
)
```

这仅适用于少量不同的样式。

我们使用颜色的另一种冗余方式是用它来显示关于某个类别的额外信息。以一个主要类别是纲的图表为例：

```python
sns.catplot(
    data=euk,
    kind="bar",
    x="Class",
    y="Number of genes",
    aspect=2,
    color="lightblue",
    orient="v",
)
plt.title("Mean number of genes\n for genomes in different classes")
plt.xticks(rotation=45, horizontalalignment="right")
```

每个纲都属于一个界，因此原则上我们可以通过找到其X轴标签来确定每个条形属于哪个界。然而，如果我们使用颜色来表示界，这会容易得多：

```python
sns.catplot(
    data=euk,
    kind="bar",
    x="Class",
    y="Number of genes",
    aspect=2,
    hue="Kingdom",
    orient="v",
)
plt.title("Mean number of genes\n for genomes in different classes")
plt.xticks(rotation=45, horizontalalignment="right")
```

注意这个图表的问题：条形非常窄且间距不均匀。这是因为seaborn“不知道”每个纲属于一个界，因此它在每个X轴标签处为5个条形——每个界一个——留出了足够的空间。为避免这种情况，请将`dodge`设置为`False`：

```python
# color_as_category.py

sns.catplot(
    data=euk,
    kind="bar",
    x="Class",
    y="Number of genes",
    aspect=2,
    hue="Kingdom",
    dodge=False,
    orient="v",
)
plt.title("Mean number of genes\n for genomes in different classes")
plt.xticks(rotation=45, horizontalalignment="right")
None
```

顺便说一句，对于这个图表，X轴上的默认排序意义不大——纲只是按照它们在数据中出现的顺序出现。我们可以使用`order`指定顺序——例如，我们可以按界分组：

```python
# ordered_labels.py

labels_order = [
    "Insects", "Other Animals", "Mammals", "Roundworms", "Birds", "Fishes", "Flatworms", "Reptiles",
    "Amphibians", "Basidiomycetes", "Ascomycetes", "Other Fungi", "Other", "Land Plants",
    "Green Algae", "Other Plants", "Apicomplexans", "Kinetoplasts", "Other Protists",
]

sns.catplot(
    data=euk,
    kind="bar",
    x="Class",
    y="Number of genes",
    aspect=2,
    hue="Kingdom",
    dodge=False,
    order=labels_order,
    orient="v",
)
plt.title("Mean number of genes\n for genomes in different classes")
plt.xticks(rotation=45, horizontalalignment="right")
```

或者将纲从平均基因数最高到最低排列。我们将在未来的章节中看到如何以编程方式实现这一点，但现在我们只写一个字面列表：

```python
# sorted_labels.py

labels_order = ["Apicomplexans", "Ascomycetes", "Other Fungi", "Green Algae", "Basidiomycetes",
                "Kinetoplasts", "Other", "Other Protists", "Insects", "Flatworms", "Birds",
                "Roundworms", "Other Animals", "Reptiles","Other Plants", "Amphibians",
                "Mammals", "Fishes", "Land Plants"]

sns.catplot(
    data=euk,
    kind="bar",
    x="Class",
    y="Number of genes",
    aspect=2,
    hue="Kingdom",
    dodge=False,
    order=labels_order,
    orient="v",
)
plt.title("Mean number of genes\n for genomes in different classes")
plt.xticks(rotation=45, horizontalalignment="right")
```

这种使用颜色显示类别额外信息的技术在与pandas处理结合时可以非常灵活。我们可以为数据点添加任意类别，然后将这些类别映射到颜色。

例如，让我们取动物基因组的数据框，并将每个基因组分配为属于温血或冷血物种（这些术语在科学上并不真正使用，但为了简单起见，我们将在这里使用它们）。最简单的方法是编写一个函数，该函数接受纲的名称并返回我们想要的答案：

```python
def warm_or_cold(class_name):
    if class_name == "Mammals" or class_name == "Birds":
        return "Warm-blooded"
    else:
        return "Cold-blooded"
```

然后使用`apply`在每个基因组的纲值上运行它：

```python
animals["Class"].apply(warm_or_cold)
```

```
34      Cold-blooded
35      Cold-blooded
36      Cold-blooded
37      Cold-blooded
38      Cold-blooded
...
5642    Cold-blooded
5738    Warm-blooded
5779    Cold-blooded
5797    Cold-blooded
6781    Warm-blooded
Name: Class, Length: 613, dtype: object
```

一旦我们有了结果分类系列，我们就可以将其作为新列添加：

```python
animals["Thermoregulation"] = animals["Class"].apply(warm_or_cold)
animals.head()
```

| 物种 | 界 | 纲 | ... | 与平均值的GC差异 | 与平均值的GC差异 | 温度调节 |
|---|---|---|---|---|---|---|
| 34 秀丽隐杆线虫 | 动物 | 线虫 | ... | -1.747652 | -1.747652 | 冷血 |
| 35 秀丽隐杆线虫 | 动物 | 线虫 | ... | -4.012552 | -4.012552 | 冷血 |
| 36 马来丝虫 | 动物 | 线虫 | ... | -7.945252 | -7.945252 | 冷血 |
| 37 埃及伊蚊 | 动物 | 昆虫 | ... | -1.277552 | -1.277552 | 冷血 |
| 38 白纹伊蚊 | 动物 | 昆虫 | ... | 0.955648 | 0.955648 | 冷血 |

现在我们可以将其用作分类变量。由于属于每个纲的所有基因组显然都具有相同的值，因此当将其与`Class`作为主变量结合使用时，我们需要使用`dodge = False`：

```python
# color_as_metadata.py

def warm_or_cold(class_name):
    if class_name == "Mammals" or class_name == "Birds":
        return "Warm-blooded"
    else:
        return "Cold-blooded"

animals["Thermoregulation"] = animals["Class"].apply(warm_or_cold)

sns.catplot(
    data=animals,
    y="Class",
    x="Number of genes",
    kind="bar",
    hue="Thermoregulation",
    dodge=False,
    height=5,
)

plt.title("Mean and 95% CI of number of genes for each class")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_167_0.png)

一个类似的技巧是通过给单个类别分配与其他类别不同的颜色来突出显示它。我们可以通过组合`catplot`的`order`和`palette`参数来实现这一点。回到我们绘制不同年份每个界GC%箱线图的例子，以下是我们如何巧妙地突出显示动物界的方法：

```python
# highlight_subtle.py

g = sns.catplot(
    data=euk[euk["Publication year"].isin([2016, 2017, 2018])],
    kind="box",
    x="Kingdom",
    y="GC%",
    height=4,
    col="Publication year",
    order=["Plants", "Fungi", "Animals", "Protists", "Other"],
    palette=[
        "goldenrod",
        "goldenrod",
        "saddlebrown",
        "goldenrod",
        "goldenrod",
    ],
)
g.fig.suptitle("Distribution of GC% for genomes in different kingdoms", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_168_0.png)

或者更引人注目地：

```python
# highlight_bold.py

g = sns.catplot(
    data=euk[euk["Publication year"].isin([2016, 2017, 2018])],
    kind="box",
    x="Kingdom",
    y="GC%",
    height=4,
    col="Publication year",
    order=["Plants", "Fungi", "Animals", "Protists", "Other"],
    palette=["white", "white", "crimson", "white", "white"],
)
g.fig.suptitle("Distribution of GC% for genomes in different kingdoms", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_169_0.png)

### 11.7 颜色的一致性

正如我们在前面的示例中所看到的，在图表之间一致地使用颜色可以极大地帮助解释。相反，不一致地使用颜色会导致各种问题。我们可能陷入的一个陷阱是绘制两个具有相同类别和调色板但类别顺序不同的图表：

```python
sns.catplot(
    data=euk[euk["Number of genes"].fillna(0) > 10000],
    x="Kingdom",
    y="GC%",
    palette="Accent",
    kind="boxen",
)
plt.title(
    "Distribution of GC% across kingdoms\nfor genomes with more than 10000 genes"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_170_0.png)

```python
sns.catplot(
    data=euk[euk["Number of genes"].fillna(0) <= 10000],
    x="Kingdom",
    y="GC%",
    palette="Accent",
    kind="boxen",
)
plt.title(
    "Distribution of GC% across kingdoms\nfor genomes with 10000 genes or fewer"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_171_0.png)

在上面的一对图表中，我们将数据集分成了两个子集并分别绘制。由于界的顺序（因此也是颜色）由它们在数据中出现的顺序决定，因此每个图表的顺序都不同。单独看任何一个图表都没问题，但放在一起解释就是灾难——看到相同颜色和位置的箱体意味着我们正在比较两个不同的界。

一个解决方案是为界定义一个明确的顺序，我们在项目开始时定义一次：

```python
kingdom_order = ["Plants", "Animals", "Fungi", "Protists", "Other"]
```

然后在每次绘制图表时重复使用：

```python
sns.catplot(
    data=euk[euk["Number of genes"].fillna(0) > 10000],
    x="Kingdom",
    y="GC%",
    palette="Accent",
    kind="boxen",
    order=kingdom_order,
)
plt.title(
    "Distribution of GC% across kingdoms\nfor genomes with more than 10000 genes"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_172_0.png)

```python
sns.catplot(
    data=euk[euk["Number of genes"].fillna(0) <= 10000],
    x="Kingdom",
    y="GC%",
    palette="Accent",
    kind="boxen",
    order=kingdom_order,
)
plt.title(
    "Distribution of GC% across kingdoms\nfor genomes with 10000 genes or fewer"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_173_0.png)

这强制了顺序的一致性。另一个选择是创建一个新的分类列，其中包含我们想要用来分割数据的属性。这在分箱章节中有详细介绍，因此我们在这里简要说明：

```python
euk["Gene count category"] = (
    euk["Number of genes"]
    .fillna(0)
    .apply(lambda x: "More than 10,000" if x > 10000 else "10,000 or fewer")
)
euk.head()
```

| | 物种 | 界 | 纲 | ... | 发布年份 | 组装状态 | 基因数量类别 |
|---|---|---|---|---|---|---|---|
| 0 | 赫氏颗石藻 CCMP1516 | 原生生物 | 其他原生生物 | ... | 2013 | 脚手架 | 超过10,000 |
| 1 | 拟南芥 | 植物 | 陆生植物 | ... | 2001 | 染色体 | 超过10,000 |
| 2 | 大豆 | 植物 | 陆生植物 | ... | 2010 | 染色体 | 超过10,000 |
| 3 | 截形苜蓿 | 植物 | 陆生植物 | ... | 2011 | 染色体 | 超过10,000 |
| 4 | 番茄 | 植物 | 陆生植物 | ... | 2010 | 染色体 | 超过10,000 |

现在我们可以使用`catplot`在单个图表中分离出这两个类别，它将负责在各个子图之间强制执行一致的顺序：

```python
# simple_binning.py

euk["Gene count category"] = (
    euk["Number of genes"]
    .fillna(0)
    .apply(lambda x: "More than 10,000" if x > 10000 else "10,000 or fewer")
)

g = sns.catplot(
    data=euk,
    x="Kingdom",
    y="GC%",
    palette="Accent",
    kind="boxen",
    col="Gene count category",
    col_order=["10,000 or fewer", "More than 10,000"],
)
g.fig.suptitle("Distribution of GC% across kingdoms", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_174_0.png)

请注意，使用这种方法时，我们必须显式指定小多图的顺序，以使其按自然顺序排列。
确保图表间一致性的最终方法是将**Kingdom**列设为有序类别。我们将在后面的章节中讨论这一点。

#### 11.7.1 为不同类别重用调色板

另一个容易遇到的问题是意外地为不同类别使用相同的调色板。假设我们开始一个项目，使用与上面示例类似的图表来查看不同界GC%的分布：

```python
sns.catplot(data=euk, x="Kingdom", y="GC%", kind="boxen")
plt.title("Distribution of GC% across kingdoms")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_175_0.png)

然后我们绘制另一个图表，使用颜色来表示不同的类别：

```python
sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000],
    x="Size (Mb)",
    y="Number of genes",
    hue="Assembly status",
    aspect=2,
)
plt.title(
    "Genome size vs. number of genes\nfor genomes in different stages of assembly"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_176_0.png)

在解释这两个图表时，很容易会假设散点图中的深蓝色点对应于箱线图中的深蓝色箱体。当然，这是误导性的，因为这两个图表以完全不同的方式对基因组进行分组。

避免这种情况最简单的方法是简单地为其中一个图表使用不同的调色板：

```python
sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000],
    x="Size (Mb)",
    y="Number of genes",
    hue="Assembly status",
    aspect=2,
    palette="Set2",
)
plt.title(
    "Genome size vs. number of genes\nfor genomes in different stages of assembly"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_176_1.png)

事实上，养成在使用`hue`时始终指定调色板的习惯是个好主意，即使只是为了选择默认的（`Set1`）。

## 12 pandas中的分组与类别

在本书介绍pandas的前几章中，我们主要关注数值数据及其可进行的分析类型。在随后介绍seaborn的章节中，我们从数值数据入手，进而扩展到类别数据。既然我们已经介绍了最适合类别数据的图表类型，现在可以回到pandas，探讨一些处理类别的工具。

### 12.1 类别的类型

虽然将数据划分为类别型和数值型通常很方便，但当我们开始观察真实数据时，很快就会遇到区分更为微妙的情况。我们在真核生物基因组数据集中已经遇到过几种这样的情况。

出版年份列是数字还是类别？嗯，它显然以数字形式存储，并且具有自然的顺序。但它也不是连续的——它只能取离散的整数值。这些值的衡量方式也不同：与基因组大小或基因数量不同，谈论平均年份，或者说一个基因组的年份比另一个大10%是没有意义的。这是因为年份是从过去某个任意时间点开始衡量的。我们可能称其为*半连续*列，或者可能是*有序*列。

说到基因组大小和基因数量，让我们接下来思考一下它们。它们都是数值型的，并且表现得像连续变量——它们都有一个零基点，因此我们可以对它们进行有意义的统计。然而，大小是我们可能认为的真正连续变量，因为我们可以想象将其测量到任意小数位数（直到我们开始计算单个碱基！），而基因数量必须是整数。所以在某种意义上，大小比基因数量“更连续”。

最后，让我们考虑一些非数值列。物种、界和门显然是类别型的，但它们之间存在一些直观的差异。我们之前对这个数据集的探索已经知道，界和门具有少量的唯一值。我们可以使用pandas来检查这一点：

```
euk["Kingdom"].nunique(), euk["Class"].nunique()
```

```
(5, 19)
```

而物种具有大量的唯一值：

```
euk["Species"].nunique()
```

```
4936
```

换句话说，绝大多数物种在数据集中只出现一次。展示这一点最简单的方法是调用两次`value_counts`：

```
euk["Species"].value_counts().value_counts().head()
```

```
1    4051
2     538
3     150
4      62
5      27
Name: Species, dtype: Int64
```

在4936个唯一的物种名称中，有4051个在数据集中只出现一次。

因此，如果我们必须尝试对这个数据集中处理的不同数据类型进行分类，我们可能会按照从最具类别性到最不具类别性的顺序排列它们：

- 具有少量唯一文本值的列（**界**、**门**、**状态**）
- 具有大量唯一文本值的列（**物种**）
- 具有少量唯一离散数字的列（**年份**）
- 具有大量唯一离散数字的列（**基因**、**蛋白质**）
- 几乎每个测量值都是唯一的列（**大小**）

我们为什么要费心以这种方式遍历我们的列？因为每列中的数据类型极大地影响了我们分析和可视化它的方法。对于像**界**这样非常类别化的东西，通过计算中位数来总结某些属性（如GC百分比）可能很有用：

```
for k in euk["Kingdom"].unique():
    my_kingdom = euk[euk["Kingdom"] == k]
    print(k, my_kingdom["GC%"].median())
```

```
Protists 47.7
Plants 38.8437
Fungi 47.5
Animals 40.8
Other 46.905
```

而对每个物种这样做将毫无意义，因为绝大多数物种只有一个基因组，我们将在摘要中得到与原始数据集中几乎一样多的值——这根本算不上摘要。

具有少量唯一值的列也需要不同的可视化方法。正如我们所看到的，在图表上使用不同的颜色来表示不同的界效果很好，但想象一下试图使用近五千种不同的颜色来表示不同的物种！

考虑到这一点，让我们看看pandas处理类别数据的一些工具。

### 12.2 分组

在pandas中处理类别的基本工具是`groupby`方法。与pandas宇宙的许多部分一样，这个方法简洁、强大，有时理解起来有点棘手，因此我们将通过几个例子来探索它。

思考分组的最佳方式是将其视为一个两阶段过程。首先，我们告诉pandas如何对数据框的行进行分组，然后我们告诉它我们想对这些组做什么。对行进行分组最简单的方法是按特定列，而最简单的操作就是计算有多少行。

对于第一步，我们使用决定分组的列名调用`groupby`：

```
euk.groupby("Kingdom")
```

```
<pandas.core.groupby.generic.DataFrameGroupBy object at 0x7ffa844ee128>
```

正如我们所看到的，这个输出是一个`DataFrameGroupBy`对象。仅仅看这个对象并不令人兴奋——为了从中获得任何有用的信息，我们需要告诉pandas如何处理这些组。为了计算每个组中的行数，我们将使用`size`方法：

```
# count_kingdom.py

# count how many rows for each different kingdom
euk.groupby("Kingdom").size()
```

```
Kingdom
Animals      2181
Fungi        4494
Other          30
Plants        870
Protists      727
dtype: int64
```

这里的输出是一个序列，其索引是界列中的唯一条目，值是它们出现的次数。我们可能会注意到这非常类似于：

```
euk["Kingdom"].value_counts()
```

```
Fungi       4494
Animals     2181
Plants       870
Protists     727
Other         30
Name: Kingdom, dtype: Int64
```

区别在于，使用`groupby`时，我们得到的计数是按索引的字母顺序排列的，而使用`value_counts`时，我们总是得到最常用的值列在最前面。对于每种数据类型，pandas都有自己的排序方式。对于字符串是按字母顺序；对于数字是按升序：

```
euk.groupby("Publication year").size().tail()
```

```
Publication year
2015     890
2016    1229
2017    1207
2018    2389
2019     670
dtype: int64
```

稍后我们将看到如何在需要时强制执行特定的排序。

现在让我们尝试一个更复杂的分组——我们将向`groupby`提供一个包含两个列名的列表：

```
# complex_count.py

euk.groupby(["Kingdom", "Assembly status"]).size()
```

```
Kingdom  Assembly status
Animals  Chromosome           246
         Complete Genome        1
         Contig               203
         Scaffold            1731
Fungi    Chromosome           681
         ...
Plants   Scaffold             443
Protists Chromosome           101
         Complete Genome        7
         Contig               160
         Scaffold             459
Length: 20, dtype: int64
```

这个语句的输出是我们以前没见过的：一个具有两个索引的序列。不要忍不住把它想象成一个表格！相反，把它想象成一个值（计数）列表，其中每个值都有两个标签。两个索引（界和状态）都是按字母顺序排列的。

#### 12.2.1 计算组的摘要

现在我们知道如何指定组了，让我们尝试一些更复杂的计算。就像普通的数据框一样，我们可以使用方括号语法从`GroupBy`对象中提取单个列：

```
euk.groupby("Kingdom")["GC%"]
```

```
<pandas.core.groupby.generic.SeriesGroupBy object at 0x7ffa424e5ba8>
```

希望这个对象的名称有意义：当我们从`DataFrame`中提取单个列时，我们得到一个`Series`，而当我们从`DataFrameGroupBy`中提取单个列时，我们得到一个`SeriesGroupBy`。为了在这里获得有用的输出，我们需要告诉pandas如何总结每个组的值——换句话说，我们必须想出一种将一组的所有值汇总为单个值的方法。如果这听起来很熟悉，那是因为它与我们之前描述的*聚合*模式相同。因此，我们在前面章节中用来汇总值的所有函数也可以在这里使用。

最容易理解的聚合是常见的均值和中位数：

```python
# mean_kingdom_gc.py

# 每个王国的平均GC百分比是多少？
euk.groupby("Kingdom")["GC%"].mean()
```

```
Kingdom
Animals       38.979311
Fungi         45.708512
Other         46.600059
Plants        40.702560
Protists      43.159938
Name: GC%, dtype: float64
```

```python
# 每种组装状态的中位数大小是多少？
euk.groupby("Assembly status")["Size (Mb)"].median()
```

```
Assembly status
Chromosome          13.0771
Complete Genome     15.9383
Contig              35.8714
Scaffold            44.9756
Name: Size (Mb), dtype: float64
```

我们需要对复杂数据集提出的许多问题，都可以使用上面概述的通用方法来回答：选择一个列进行分组，选择一个列进行汇总，然后选择一个函数来汇总它。

#### 12.2.2 分组操作的多输入

现在我们已经了解了分组和聚合的基本方法，让我们尝试在每个位置使用多个输入。

正如我们之前看到的，给出多个列名会产生一个具有两个索引的序列。这对于聚合来说与`size`的工作方式完全相同（事实上，我们可以将`size`视为另一种类型的聚合，它接受一个值列表，忽略值本身，并给出列表的大小）：

```python
# max.py

# 每个王国和状态组合的最大GC百分比是多少？
euk.groupby(["Kingdom", "Assembly status"])["GC%"].max()
```

```
Kingdom  Assembly status
Animals  Chromosome          49.2464
         Complete Genome     35.4317
         Contig              64.3000
         Scaffold            60.2000
Fungi    Chromosome          59.5059
         ...
Plants   Scaffold            71.4000
Protists Chromosome          59.7916
         Complete Genome     59.7642
         Contig              63.4000
         Scaffold            67.4000
Name: GC%, Length: 20, dtype: float64
```

如果我们不是选择多个列进行分组，而是选择多个列进行汇总，会发生什么？

```python
# multiple_columns.py

# 每个王国的平均基因数和蛋白质数是多少？
euk.groupby("Kingdom")[["Number of genes", "Number of proteins"]].mean()
```

| Kingdom | Number of genes | Number of proteins |
| :--- | :--- | :--- |
| Animals | 21475.202284 | 28342.721044 |
| Fungi | 10176.505426 | 10041.961240 |
| Other | 13086.466667 | 13027.800000 |
| Plants | 34303.465608 | 38652.698413 |
| Protists | 10722.800000 | 10619.056818 |

这给我们一个包含两列但只有一个索引的数据框。这通常非常适合可视化。例如，让我们取每个类的基因和蛋白质的中位数，并将它们绘制在散点图上：

```python
# class_plot.py

g = sns.relplot(
    data=euk.groupby("Class")[["Number of genes", "Number of proteins"]].median(),
    x="Number of genes",
    y="Number of proteins",
)

g.fig.suptitle("Median numbers of genes and proteins for genomes in each class", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_182_0.png)

这看起来与我们之前绘制的基因/蛋白质散点图表面相似，但请注意，这里我们是在更高层次的抽象上显示数据。在之前的图中，每个点代表一个单一的基因组；而这里每个点代表一个完整的类。

因此，按多列分组会给我们一个具有多个索引的序列，而汇总多列会给我们一个具有多行的数据框。当我们取一个列但以多种方式汇总它时，会发生什么？

这种语法有点棘手：我们不是在`GroupBy`对象上调用单个聚合方法，而是必须调用`agg`方法并给它一个我们想要用于聚合的函数列表。许多有用的此类方法是numpy包的一部分：

```python
# multiple_stats.py

import numpy as np

euk.groupby("Kingdom")["Size (Mb)"].agg([np.mean, np.median])
```

| Kingdom | mean | median |
| :--- | :--- | :--- |
| Animals | 1128.217706 | 619.30100 |
| Fungi | 31.564293 | 29.95100 |
| Other | 93.289994 | 68.69715 |
| Plants | 800.261036 | 364.02650 |
| Protists | 48.429596 | 34.15200 |

作为一个完整的例子，如果我们使用多列进行分组、多列进行汇总以及多种方式来聚合它们，会发生什么：

```python
# multiple_everything.py

(
    euk
    .groupby(["Kingdom", "Assembly status"])
    ["Number of genes", "Number of proteins"]
    .agg([np.mean, np.median])
)
```

| | Number of genes mean | Number of genes median | Number of proteins mean | Number of proteins median |
| :--- | :--- | :--- | :--- | :--- |
| (Animals, Chromosome) | 27715.7 | 26671 | 41194.9 | 42019 |
| (Animals, Complete Genome) | 46857 | 46857 | 28420 | 28420 |
| (Animals, Contig) | 14660.8 | 15112.5 | 17969.3 | 18902.5 |
| (Animals, Scaffold) | 20280.4 | 18253.5 | 25898.7 | 23426.5 |
| (Fungi, Chromosome) | 7650.4 | 6848 | 6739.82 | 5420 |
| ... | ... | ... | ... | ... |
| (Plants, Scaffold) | 31339.3 | 29462 | 35077.6 | 34522 |
| (Protists, Chromosome) | 5721.68 | 5482 | 5475.51 | 5327 |
| (Protists, Complete Genome) | 6804.8 | 5670 | 6278.6 | 5392 |
| (Protists, Contig) | 13793.6 | 14050 | 13812.3 | 13643 |
| (Protists, Scaffold) | 11750.5 | 8685.5 | 11682.3 | 8625 |

在上面的例子中，我们使用括号将整个表达式括起来，以便将其分成多行。这是我们在本章中将大量使用的一种技术，因为分组操作通常涉及几个逻辑步骤。
生成的数据框有点难以解释，因为它既有多个索引，又有多个级别的列标签。为了将这个摘要恢复到我们可以处理的状态，可能需要将所有内容展平。我们可以使用`reset_index`来摆脱索引：

```python
(
    euk
    .groupby(["Kingdom", "Assembly status"])
    ["Number of genes", "Number of proteins"]
    .agg([np.mean, np.median])
    .reset_index()
)
```

| Kingdom | Assembly status | Number of genes | Number of proteins |
| --- | --- | --- | --- |
| | mean | median | mean | median |
| 0 | Animals | Chromosome | 27715.7 | 26671 | 41194.9 | 42019 |
| 1 | Animals | Complete Genome | 46857 | 46857 | 28420 | 28420 |
| 2 | Animals | Contig | 14660.8 | 15112.5 | 17969.3 | 18902.5 |
| 3 | Animals | Scaffold | 20280.4 | 18253.5 | 25898.7 | 23426.5 |
| 4 | Fungi | Chromosome | 7650.4 | 6848 | 6739.82 | 5420 |
| ... | ... | ... | ... | ... | ... | ... |
| 15 | Plants | Scaffold | 31339.3 | 29462 | 35077.6 | 34522 |
| 16 | Protists | Chromosome | 5721.68 | 5482 | 5475.51 | 5327 |
| 17 | Protists | Complete Genome | 6804.8 | 5670 | 6278.6 | 5392 |
| 18 | Protists | Contig | 13793.6 | 14050 | 13812.3 | 13643 |
| 19 | Protists | Scaffold | 11750.5 | 8685.5 | 11682.3 | 8625 |

我们可以通过简单地重命名它们来修复列标题：

```python
# summary_table.py

summary = (
    euk
    .groupby(["Kingdom", "Assembly status"])
    [["Number of genes", "Number of proteins"]]
    .agg([np.mean, np.median])
    .reset_index()
)

summary.columns = [
    "Kingdom",
    "Assembly status",
    "Mean number of genes",
    "Median number of genes",
    "Mean number of proteins",
    "Median number of proteins",
]

summary.head()
```

| Kingdom | Assembly status | Mean number of genes | Median number of genes | Mean number of proteins | Median number of proteins |
| --- | --- | --- | --- | --- | --- |
| 0 | Animals | Chromosome | 27715.653846 | 26671.0 | 41194.875000 | 42019.0 |
| 1 | Animals | Complete Genome | 46857.000000 | 46857.0 | 28420.000000 | 28420.0 |
| 2 | Animals | Contig | 14660.833333 | 15112.5 | 17969.333333 | 18902.5 |
| 3 | Animals | Scaffold | 20280.411290 | 18253.5 | 25898.727823 | 23426.5 |
| 4 | Fungi | Chromosome | 7650.397906 | 6848.0 | 6739.816754 | 5420.0 |

在所有上述示例中，我们都使用相同的聚合函数来处理所有列。最后的复杂情况出现在我们想要以不同方式聚合不同列时。我们通过向`agg`方法传递一个字典来实现这一点，其中键是列的名称，值是我们想要运行的聚合函数。

例如，让我们制作一个摘要表，显示每个类的平均基因数和蛋白质数以及基因组数量。使用我们上面学到的技术，我们可以很容易地做到这一点。要获取每个组的行数，我们可以直接使用Python内置的`len`函数：

```python
(
    euk
    .groupby("Class")
    [["Number of genes", "Number of proteins"]]
    .agg([np.mean, len])
).head()
```

| 类别 | 基因数量均值 | 长度 | 蛋白质数量均值 | 长度 |
|---|---|---|---|---|
| 两栖类 | 26670.250000 | 7 | 37515.250000 | 7 |
| 顶复门 | 5993.210084 | 254 | 5869.142857 | 254 |
| 子囊菌 | 9846.421053 | 3570 | 9687.493548 | 3570 |
| 担子菌 | 11231.524000 | 726 | 11118.984064 | 726 |
| 鸟类 | 17238.402439 | 172 | 23245.365854 | 172 |

然而，请注意，这个输出结果用起来有点别扭。我们计算了两次基因组数量——一次是通过计算**基因**列的值数量，另一次是通过计算**蛋白质**列的值数量。将上面的表格与此版本进行比较：

```python
# aggregate_with_dict.py
(
    euk
    .groupby("Class")
    [["Number of genes", "Number of proteins", "Species"]]
    .agg({
        "Number of genes": np.median,
        "Number of proteins": np.median,
        "Species": len,
    })
).head()
```

| 类别 | 基因数量 | 蛋白质数量 | 物种数 |
|---|---|---|---|
| 两栖类 | 24367.0 | 34243.0 | 7 |
| 顶复门 | 5815.0 | 5653.0 | 254 |
| 子囊菌 | 9925.0 | 9929.0 | 3570 |
| 担子菌 | 9174.5 | 9133.0 | 726 |
| 鸟类 | 16121.0 | 18359.0 | 172 |

通过向`agg`传递一个字典而不是列表，我们明确地告诉pandas，我们希望使用`np.median`来聚合**基因**和**蛋白质**列，使用`len`来聚合**物种**列。一个非常好的可视化此表格的方法是使用带大小的散点图：

```python
# class_scatter_size.py

data = euk.groupby("Class")[
    ["Number of genes", "Number of proteins", "Species"]
].agg(
    {
        "Number of genes": np.median,
        "Number of proteins": np.median,
        "Species": len,
    }
)

g = sns.relplot(
    data=data,
    x="Number of genes",
    y="Number of proteins",
    size="Species",
    sizes=(10, 100),
    color="indigo",
)

g.fig.suptitle(
    "Median numbers of genes and proteins for genomes in each class", y=1.05
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_186_0.png)

这里每个圆圈代表一个类别，大小代表基因组的数量。这个例子很好地说明了pandas和seaborn之间的流畅交互：我们使用pandas将数据转换成我们想要的格式，然后将其传递给seaborn进行绘图。

这个图表的一个缺点是无法分辨哪个点对应哪个类别。让我们尝试使用颜色来表示类别。为了能够做到这一点，我们需要稍微调整一下数据：目前**类别**是一个索引：

```python
(
    euk
    .groupby("Class")
    [["Number of genes", "Number of proteins", "Species"]]
    .agg({
        "Number of genes": np.median,
        "Number of proteins": np.median,
        "Species": len,
    })
).head()
```

| 类别 | 基因数量 | 蛋白质数量 | 物种数 |
|---|---|---|---|
| 两栖类 | 24367.0 | 34243.0 | 7 |
| 顶复门 | 5815.0 | 5653.0 | 254 |
| 子囊菌 | 9925.0 | 9929.0 | 3570 |
| 担子菌 | 9174.5 | 9133.0 | 726 |
| 鸟类 | 16121.0 | 18359.0 | 172 |

而我们需要它成为一个列。我们可以像之前看到的那样调用`reset_index`，或者向`groupby`传递`as_index=False`：

```python
(
    euk
    .groupby("Class", as_index=False)
    [["Number of genes", "Number of proteins", "Species"]]
    .agg({
        "Number of genes": np.median,
        "Number of proteins": np.median,
        "Species": len,
    })
).head()
```

| 类别 | 基因数量 | 蛋白质数量 | 物种数 |
|---|---|---|---|
| 两栖类 | 24367.0 | 34243.0 | 7 |
| 顶复门 | 5815.0 | 5653.0 | 254 |
| 子囊菌 | 9925.0 | 9929.0 | 3570 |
| 担子菌 | 9174.5 | 9133.0 | 726 |
| 鸟类 | 16121.0 | 18359.0 | 172 |

现在我们可以将其插入到我们的seaborn代码中，并使用`hue`来表示类别：

```python
data = (
    euk
    .groupby("Class", as_index=False)
    [["Number of genes", "Number of proteins", "Species"]]
    .agg({
            "Number of genes": np.median,
            "Number of proteins": np.median,
            "Species": len,
        })
)

g = sns.relplot(
    data=data,
    x="Number of genes",
    y="Number of proteins",
    size="Species",
    sizes=(10, 100),
    hue="Class",
    palette="Set2",
)

# we need a bit more y space to account for the tall legend
g.fig.suptitle(
    "Median numbers of genes and proteins for genomes in each class", y=1.1
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_188_0.png)

这勉强能用，但类别太多，用颜色表示不过来。也许我们可以用颜色来表示界；这样我们至少可以看到一般的分类模式。为了将**界**列加入我们的汇总表，我们只需将其添加到`groupby`中：

```python
(
    euk.groupby(["Class", "Kingdom"], as_index=False)[
        ["Number of genes", "Number of proteins", "Species"]
    ].agg(
        {
            "Number of genes": np.median,
            "Number of proteins": np.median,
            "Species": len,
        }
    )
).head()
```

| 类别 | 界 | 基因数量 | 蛋白质数量 | 物种数 |
|---|---|---|---|---|
| 0 | 两栖类 | 动物界 | 24367.0 | 34243.0 | 7 |
| 1 | 顶复门 | 原生生物界 | 5815.0 | 5653.0 | 254 |
| 2 | 子囊菌 | 真菌界 | 9925.0 | 9929.0 | 3570 |
| 3 | 担子菌 | 真菌界 | 9174.5 | 9133.0 | 726 |
| 4 | 鸟类 | 动物界 | 16121.0 | 18359.0 | 172 |

请注意，这个双列`groupby`的特定示例有一个我们以前没见过的有趣特性：这两列具有层次关系。换句话说，每个类别都恰好属于一个界，因此同时按界和类别分组并不会增加组数——我们在这里使用它纯粹是为了在汇总表中方便地获得一个界列。

现在让我们尝试绘图：

```python
# class_scatter_size_kingdom_color.py

data = (
    euk
    .groupby(["Class", "Kingdom"], as_index=False)
    [["Number of genes", "Number of proteins", "Species"]]
    .agg({
        "Number of genes": np.median,
        "Number of proteins": np.median,
        "Species": len,
    })
)

g = sns.relplot(
    data=data,
    x="Number of genes",
    y="Number of proteins",
    size="Species",
    sizes=(10, 100),
    hue="Kingdom",
    palette="Set2",
)

g.fig.suptitle("Median numbers of genes and proteins for genomes in each class", y=1.05)
```

## 每个类别中基因组的基因和蛋白质中位数

![](img/60e99b1546ef4b03aa6b756179ce8661_190_0.png)

这是一个更易于处理的颜色数量，并且实际上似乎显示出一个有趣的模式：几个动物类似乎每个基因的蛋白质数量高于总体平均水平（位于趋势线上方的淡绿色点）。这可能与动物基因组中存在更多剪接变体有关——或者这可能完全是人为造成的。

请注意，我们分组的起点只是一个数据框，因此我们可以在开始分组之前轻松地过滤行。让我们绘制相同的汇总表，但只考虑组装状态为Scaffold的基因组：

```python
(
    euk[euk["Assembly status"] == "Scaffold"]
    .groupby(["Class", "Kingdom"], as_index=False)
    [["Number of genes", "Number of proteins", "Species"]]
    .agg({
        "Number of genes": np.median,
        "Number of proteins": np.median,
        "Species": len,
    })
).head()
```

| 类别 | 界 | 基因数量 | 蛋白质数量 | 物种数 |
|---|---|---|---|---|
| 0 | 两栖类 | 动物界 | 21704.5 | 26764.5 | 3 |
| 1 | 顶复门 | 原生生物界 | 6297.0 | 6315.5 | 138 |
| 2 | 子囊菌 | 真菌界 | 10550.0 | 10662.0 | 2134 |
| 3 | 担子菌 | 真菌界 | 9262.0 | 9197.5 | 547 |
| 4 | 鸟类 | 动物界 | 15630.0 | 17084.0 | 150 |

现在这是一个非常复杂的pandas表达式，包含几个不同的操作。大量使用换行和缩进可以使操作序列尽可能清晰。

我们已经看到，使用`groupby`的表达式可以非常复杂，比如上面的汇总表，也可以非常简单，比如计算每个类别的平均基因数量：

```python
euk.groupby("Class")["Number of genes"].mean()
```

#### 12.2.3 基于分组属性进行筛选

我们已经看过许多筛选行的例子，但到目前为止所见的技术仅在基于每行属性进行筛选时有效——例如，基于大小：

```
euk[euk["Size (Mb)"] < 10]
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 10 | Pneumocystis carinii B80 | Fungi | Ascomycetes | ... | 3646 | 2015 | Contig |
| 23 | Cryptosporidium parvum Iowa II | Protists | Apicomplexans | ... | 7610 | 2004 | Chromosome |
| 30 | Babesia bovis | Protists | Apicomplexans | ... | 3706 | 2007 | Chromosome |
| 31 | Theileria annulata | Protists | Apicomplexans | ... | 3795 | 2005 | Chromosome |
| 32 | Theileria parva | Protists | Apicomplexans | ... | 4061 | 2005 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 7793 | Homo sapiens | Animals | Mammals | ... | <NA> | 2017 | Scaffold |
| 8244 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2017 | Scaffold |
| 8296 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2017 | Scaffold |
| 8297 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2017 | Scaffold |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 298 | 1992 | Chromosome |

如果我们想改为基于分组的属性进行筛选，那么我们需要先使用 `groupby`，然后在结果对象上调用 `filter`。`filter` 方法接受一个函数作为参数，该函数将对每个分组运行，并返回 `True` 或 `False` 以决定我们是否要保留该分组。

例如，让我们只选择属于至少有 1000 个基因组的纲的行。首先，我们编写一个函数，该函数将接受一个纲的数据框，并在包含超过 1000 行时返回 `True`：

```
def check_df(group_df):
    if len(group_df) > 1000:
        return True
    else:
        return False
```

然后，我们将该函数的名称作为参数传递给 `filter`：

```
euk.groupby("Class").filter(check_df)
```

| Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|
| 8 | Saccharomyces cerevisiae S288C | Fungi | Ascomycetes | ... | 6002 | 1999 | Complete Genome |
| 10 | Pneumocystis carinii B80 | Fungi | Ascomycetes | ... | 3646 | 2015 | Contig |
| 11 | Schizosaccharomyces pombe | Fungi | Ascomycetes | ... | 5132 | 2002 | Chromosome |
| 12 | Aspergillus nidulans FGSC A4 | Fungi | Ascomycetes | ... | 9556 | 2003 | Scaffold |
| 13 | Aspergillus fumigatus Af293 | Fungi | Ascomycetes | ... | 19260 | 2005 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... |
| 8297 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2017 | Scaffold |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 298 | 1992 | Chromosome |
| 8299 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |
| 8300 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |
| 8301 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |

我们得到了想要的行。注意这与我们之前见过的所有筛选有何不同：我们是基于分组进行筛选，但返回的是原始行。

编写上述筛选函数更符合 Python 风格的方式是直接返回条件的结果：

```
# filter_group.py

def check_df(group_df):
    return len(group_df) > 1000

euk.groupby("Class").filter(check_df)
```

| Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|
| 8 | Saccharomyces cerevisiae S288C | Fungi | Ascomycetes | ... | 6002 | 1999 | Complete Genome |
| 10 | Pneumocystis carinii B80 | Fungi | Ascomycetes | ... | 3646 | 2015 | Contig |
| 11 | Schizosaccharomyces pombe | Fungi | Ascomycetes | ... | 5132 | 2002 | Chromosome |
| 12 | Aspergillus nidulans FGSC A4 | Fungi | Ascomycetes | ... | 9556 | 2003 | Scaffold |
| 13 | Aspergillus fumigatus Af293 | Fungi | Ascomycetes | ... | 19260 | 2005 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... |
| 8297 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2017 | Scaffold |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 298 | 1992 | Chromosome |
| 8299 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |
| 8300 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |
| 8301 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |

由于函数现在只有一行，我们甚至可以将其重写为 lambda 表达式：

```
(euk.groupby("Class").filter(lambda x: len(x) > 1000))
```

| Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|
| 8 | Saccharomyces cerevisiae S288C | Fungi | Ascomycetes | ... | 6002 | 1999 | Complete Genome |
| 10 | Pneumocystis carinii B80 | Fungi | Ascomycetes | ... | 3646 | 2015 | Contig |
| 11 | Schizosaccharomyces pombe | Fungi | Ascomycetes | ... | 5132 | 2002 | Chromosome |
| 12 | Aspergillus nidulans FGSC A4 | Fungi | Ascomycetes | ... | 9556 | 2003 | Scaffold |
| 13 | Aspergillus fumigatus Af293 | Fungi | Ascomycetes | ... | 19260 | 2005 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... |
| 8297 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2017 | Scaffold |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 298 | 1992 | Chromosome |
| 8299 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |
| 8300 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |
| 8301 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | <NA> | 2018 | Chromosome |

因为我们可以在每个分组的数据框上运行任意代码，所以我们的筛选可以像我们想要的那样复杂。我们所要做的就是确保我们的筛选函数接受一个包含给定分组行的数据框作为参数，并返回一个布尔值。例如，让我们找出所有属于某个物种的基因组，其中预测基因数最多的基因组至少是预测基因数最少的基因组的两倍：

```
# complex_group_filter.py

def species_filter(df):
    max_genes = df["Number of genes"].max()
    min_genes = df["Number of genes"].min()
    ratio = max_genes / min_genes
    return ratio > 2

# 必须 dropna 以避免基因数全部缺失的物种
euk.dropna().groupby("Species").filter(species_filter)
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | 48265 | 2001 | Chromosome |
| 6 | Oryza sativa Japonica Group | Plants | Land Plants | ... | 42580 | 2015 | Chromosome |
| 19 | Trypanosoma cruzi | Protists | Kinetoplasts | ... | 19607 | 2005 | Scaffold |
| 22 | Eimeria tenella | Protists | Apicomplexans | ... | 8609 | 2013 | Scaffold |
| 38 | Aedes albopictus | Animals | Insects | ... | 42912 | 2016 | Contig |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 8174 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 5327 | 2017 | Contig |
| 8176 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 5324 | 2018 | Contig |
| 8177 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 5290 | 2018 | Contig |
| 8178 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 5323 | 2018 | Contig |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 298 | 1992 | Chromosome |

你可以看到在筛选函数中我们是如何分几步得出答案的。实际上我们也可以将其写成 lambda：

```
(
    euk.dropna()
    .groupby("Species")
    .filter(
        lambda x: (x["Number of genes"].max() / x["Number of genes"].min()) > 2
    )
)
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | 48265 | 2001 | Chromosome |
| 6 | Oryza sativa Japonica Group | Plants | Land Plants | ... | 42580 | 2015 | Chromosome |
| 19 | Trypanosoma cruzi | Protists | Kinetoplasts | ... | 19607 | 2005 | Scaffold |
| 22 | Eimeria tenella | Protists | Apicomplexans | ... | 8609 | 2013 | Scaffold |
| 38 | Aedes albopictus | Animals | Insects | ... | 42912 | 2016 | Contig |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 8174 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 5327 | 2017 | Contig |
| 8176 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 5324 | 2018 | Contig |
| 8177 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 5290 | 2018 | Contig |
| 8178 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 5323 | 2018 | Contig |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | 298 | 1992 | Chromosome |

但这开始挑战可读性的极限了。

#### 12.2.4 在分组内进行标准化

在上面的筛选示例中，我们取每个分组并使用其属性来决定是否保留它。类似的一类问题是取每个分组并使用其属性来创建一个新的序列。通过一个例子会更容易理解。

假设我们想弄清楚属于不同界的基因组是否倾向于处于不同的组装状态。为了简单起见，我们只看 contig 和 scaffold。我们将首先创建一个汇总表，显示每个界中处于每种组装状态的基因组数量：

## 数据分析与归一化

我们按感兴趣的两个属性进行分组，获取大小，然后将结果序列转换为数据框并重置索引，最终得到三列。

现在让我们尝试回答问题：哪些王国倾向于将其更多基因组组装成支架？从表格中看，这实际上很难判断，因为每个王国的基因组数量并不相等。

看看动物和植物的数字。它们组装成重叠群的基因组数量大致相等（植物略多）。但得出动物和植物同样可能拥有支架基因组的结论是误导性的，因为我们必须考虑每个王国的总数。动物的基因组总数要高得多，因此重叠群状态的数量只占整体的一小部分。

我们真正想比较的不是每个王国中重叠群基因组的**数量**，而是重叠群基因组的**比例**。这是数据分析中一个极其常见的问题的例子，通过*归一化*过程来解决：我们希望通过将每个计数除以该组的总计数来进行归一化。换句话说，我们希望每个王国的两个数字加起来等于一。

在 pandas 中让我们解决这个问题的工具是 `transform` 方法。就像 `filter` 一样，我们在 `GroupBy` 对象上调用此方法，并且就像 `filter` 一样，它接受一个函数的名称。但与只返回单个 True/False 值的 `filter` 不同，transform 在每个组上运行该函数并给我们一系列值。第一步，让我们按王国对摘要进行分组，并使用 Python 内置的 `sum` 函数转换 **Genome count** 列：

```
temp.groupby("Kingdom")["Genome count"].transform(sum)
```

```
0     1934
1     1934
2     3763
3     3763
4       23
5       23
6      681
7      681
8      619
9      619
Name: Genome count, dtype: int64
```

注意我们得到了一个包含 10 个值的序列，因为起始 `temp` 数据框有 10 行（五个王国，每个王国两个数字）。前两行对应于动物的行，它们具有相同的值；即该组的基因组总数（即 **Genome count** 列中值的 `sum`）。因此，为了进行归一化，我们可以将这些值作为新列添加：

```
temp["Total for kingdom"] = (
    temp
    .groupby("Kingdom")
    ["Genome count"]
    .transform(sum)
)
temp
```

| Kingdom | Assembly status | Genome count | Total for kingdom |
|---|---|---|---|
| Animals | Contig | 203 | 1934 |
| Animals | Scaffold | 1731 | 1934 |
| Fungi | Contig | 973 | 3763 |
| Fungi | Scaffold | 2790 | 3763 |
| Other | Contig | 9 | 23 |
| Other | Scaffold | 14 | 23 |
| Plants | Contig | 238 | 681 |
| Plants | Scaffold | 443 | 681 |
| Protists | Contig | 160 | 619 |
| Protists | Scaffold | 459 | 619 |

然后将计数除以总数：

```
# normalize.py

# make the summary table
temp = (
    euk[euk["Assembly status"].isin(["Contig", "Scaffold"])]
    .groupby(["Kingdom", "Assembly status"])
    .size()
    .to_frame(name="Genome count")
    .reset_index()
)

# calculate the totals
temp["Total for kingdom"] = (
    temp
    .groupby("Kingdom")
    ["Genome count"]
    .transform(sum)
)

# add a new column
temp["Proportion"] = temp["Genome count"] / temp["Total for kingdom"]
temp
```

| Kingdom | Assembly status | Genome count | Total for kingdom | Proportion |
|---|---|---|---|---|
| Animals | Contig | 203 | 1934 | 0.104964 |
| Animals | Scaffold | 1731 | 1934 | 0.895036 |
| Fungi | Contig | 973 | 3763 | 0.258570 |
| Fungi | Scaffold | 2790 | 3763 | 0.741430 |
| Other | Contig | 9 | 23 | 0.391304 |
| Other | Scaffold | 14 | 23 | 0.608696 |
| Plants | Contig | 238 | 681 | 0.349486 |
| Plants | Scaffold | 443 | 681 | 0.650514 |
| Protists | Contig | 160 | 619 | 0.258481 |
| Protists | Scaffold | 459 | 619 | 0.741519 |

正是这个新的**比例**列，我们现在将在比较王国时查看。回到我们最初的比较，很容易看出，虽然动物和植物的重叠群基因组的绝对数量大致相等，但植物的比例要高得多：约 35%，而动物约为 10%。

我们可以通过绘制一些分类图来直观地看到差异。这是一个比较每个王国中每个状态基因组数量的条形图：

```
sns.catplot(
    data=temp, x="Kingdom", y="Genome count", kind="bar", hue="Assembly status"
)
plt.title(
    "Number of genomes in contig and scaffold\n assembly status for each kingdom"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_196_0.png)

这是相同的图表，但查看的是比例：

```
sns.catplot(
    data=temp, x="Kingdom", y="Proportion", kind="bar", hue="Assembly status"
)
plt.title(
    "Fraction of genomes in contig and scaffold\n assembly status for each kingdom"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_197_0.png)

很容易看出，在第一个图表中，组合条形高度在王国之间差异很大，使得比较非常困难。相比之下，在下方的图表中，每对条形的组合高度为一。

在这个例子中，我们逐步执行了归一化步骤，因为它更容易遵循逻辑。然而，我们通常在 pandas 中通过直接在转换函数中进行归一化来完成此操作：

```
def normalize(counts):
    return counts / sum(counts)

temp.groupby("Kingdom")["Genome count"].transform(normalize)
```

```
0    0.104964
1    0.895036
2    0.258570
3    0.741430
4    0.391304
5    0.608696
6    0.349486
7    0.650514
8    0.258481
9    0.741519
Name: Genome count, dtype: float64
```

这直接给出了归一化的计数，如果需要，我们可以将其存储为新列。

这种归一化在数据分析中经常出现。这里还有一个例子；我们将制作一个摘要表，显示 2001 年至 2018 年间每个王国每年测序的兆碱基总数。为了获得总数，我们需要将 `size` 列中的所有值相加，因此我们的聚合方法将是 `sum`。这是另一个包含多个步骤的表达式，因此我们将它分成多行以使结构更容易看清：

```
# summary_year.py

temp2 = (
    euk[euk["Publication year"].between(2001,2018)]
    .groupby(["Publication year", "Kingdom"])["Size (Mb)"]
    .sum()
    .to_frame("Total Mb sequenced")
    .reset_index()
)
temp2
```

| | Publication year | Kingdom | Total Mb sequenced |
|---|---|---|---|
| 0 | 2001 | Animals | 100.286 |
| 1 | 2001 | Fungi | 2.49752 |
| 2 | 2001 | Plants | 119.669 |
| 3 | 2002 | Animals | 9724.15 |
| 4 | 2002 | Fungi | 12.7298 |
| ... | ... | ... | ... |
| 76 | 2018 | Animals | 606867 |
| 77 | 2018 | Fungi | 51363.7 |
| 78 | 2018 | Other | 265.241 |
| 79 | 2018 | Plants | 181508 |
| 80 | 2018 | Protists | 8459.06 |

现在我们想比较不同王国随时间推移的测序工作量。看看 2001 年和 2018 年植物的值。2018 年的总数要高得多，但这是因为我们投入了更多工作来测序植物基因组，还是仅仅因为测序总体上便宜得多？为了比较这些数字，我们必须按年份进行归一化：

```
# normalize_year.py

temp2["Proportion Mb sequenced"] = (
    temp2
    .groupby("Publication year")
    ["Total Mb sequenced"]
    .transform(lambda x: x / sum(x))
)
temp2
```

| | Publication year | Kingdom | Total Mb sequenced | Proportion Mb sequenced |
|---|---|---|---|---|
| 0 | 2001 | Animals | 100.286 | 0.45082 |
| 1 | 2001 | Fungi | 2.49752 | 0.0112272 |
| 2 | 2001 | Plants | 119.669 | 0.537953 |
| 3 | 2002 | Animals | 9724.15 | 0.952189 |
| 4 | 2002 | Fungi | 12.7298 | 0.0012465 |
| ... | ... | ... | ... | ... |
| 76 | 2018 | Animals | 606867 | 0.715254 |
| 77 | 2018 | Fungi | 51363.7 | 0.0605373 |
| 78 | 2018 | Other | 265.241 | 0.000312613 |
| 79 | 2018 | Plants | 181508 | 0.213926 |
| 80 | 2018 | Protists | 8459.06 | 0.00996986 |

现在很容易看出，虽然 2001 年只测序了略多于 100Mb 的植物基因组，但这占了当年总测序工作量的一半以上，而 2018 年仅占测序工作量的约 20%。

同样，我们可以通过可视化看到效果。当我们绘制每个王国每年测序的兆碱基总数时：

#### 12.2.5 其他类型的转换

我们上面看到的例子是数据分析中最常见的归一化类型。然而，我们可以使用 `transform` 来处理任何需要为每个原始行计算新值的情况，只要计算涉及分组。这里有一种略微不同的方式来观察测序随时间的变化：对于每个界，我们将所有测量值相对于2001年测序的碱基数量进行缩放。在这个例子中，我们将分析限制在动物、植物和真菌，因为它们是唯一在2001年有测量值的界：

```python
temp2[temp2["Kingdom"].isin(["Plants", "Animals", "Fungi"])]
```

| | Publication year | Kingdom | Total Mb sequenced | Proportion Mb sequenced |
|---|---|---|---|---|
| 0 | 2001 | Animals | 100.286 | 0.45082 |
| 1 | 2001 | Fungi | 2.49752 | 0.0112272 |
| 2 | 2001 | Plants | 119.669 | 0.537953 |
| 3 | 2002 | Animals | 9724.15 | 0.952189 |
| 4 | 2002 | Fungi | 12.7298 | 0.0012465 |
| ... | ... | ... | ... | ... |
| 72 | 2017 | Fungi | 20236 | 0.0464774 |
| 74 | 2017 | Plants | 136663 | 0.313883 |
| 76 | 2018 | Animals | 606867 | 0.715254 |
| 77 | 2018 | Fungi | 51363.7 | 0.0605373 |
| 79 | 2018 | Plants | 181508 | 0.213926 |

让我们首先弄清楚如何获取每个界在2001年测序的碱基数量。我们起始数据框中的行已经按年份排序，所以我们只需获取每个分组数据框的第一行。要按位置引用序列中的单个值，我们使用 `iloc`（**索引位置**的缩写）属性，并像列表一样使用方括号：

```python
(
    temp2[temp2["Kingdom"].isin(["Plants", "Animals", "Fungi"])]
    .groupby("Kingdom")
    ["Total Mb sequenced"]
    .apply(lambda x: x.iloc[0])
)
```

```
Kingdom
Animals    100.28600
Fungi        2.49752
Plants     119.66900
Name: Total Mb sequenced, dtype: float64
```

这为我们提供了每个界的一个值：2001年测序的兆碱基数。现在，为了将所有值相对于这个第一个值进行缩放，我们切换到 `transform` 并将序列除以第一个值：

```python
(
    temp2[temp2["Kingdom"].isin(["Plants", "Animals", "Fungi"])]
    .groupby("Kingdom")
    ["Total Mb sequenced"]
    .transform(lambda x: x / x.iloc[0])
)
```

```
0          1.000000
1          1.000000
2          1.000000
3         96.964223
4          5.096984
...
72    8102.451892
74    1142.008804
76    6051.361871
77   20565.883825
79    1516.752770
Name: Total Mb sequenced, Length: 54, dtype: float64
```

现在我们可以将这个新序列添加到原始数据框中：

```python
# baseline.py

temp2["Increase relative to 2001"] = (
    temp2[temp2["Kingdom"].isin(["Plants", "Animals", "Fungi"])]
    .groupby("Kingdom")
    ["Total Mb sequenced"]
    .transform(lambda x: x / x.iloc[0])
)
```

并将其用作绘图的值：

```python
# plot_baseline.py

sns.catplot(
    data=temp2[temp2["Kingdom"].isin(["Plants", "Animals", "Fungi"])],
    x="Publication year",
    y="Increase relative to 2001",
    hue="Kingdom",
    aspect=3,
    kind="point",
    height=4,
)

plt.title("Increase in bases sequenced relative to 2001 for each kingdom")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_203_0.png)

现在值已经缩放，使得2001年对于所有界的值都是1，所有其他值都是相对于它的。

### 12.3 遍历分组

一个非常有用的技巧是遍历我们创建的分组，我们可以使用Python普通的 `for` 循环来完成。唯一棘手的是循环变量：在每次迭代中，我们得到一个元组，其中第一个元素是分组的标签，第二个元素是包含该分组行的数据框。最好的遍历方式是在 `for` 行中使用两个变量，如下所示：

```python
for label, group_df in euk.groupby("Kingdom"):
    print(label, len(group_df))
```

```
Animals 2181
Fungi 4494
Other 30
Plants 870
Protists 727
```

这个例子只是打印每个分组的行数，但我们可以在循环内编写任意代码。例如，这提供了一种非常方便的方式来基于分组创建新的输出文件。数据框的 `to_csv` 方法将写入输出文件，所以这段代码：

```python
for label, group_df in euk.groupby("Kingdom"):
    filename = label + ".csv"
    group_df.to_csv(filename, index=False)
```

将为每个界创建一个新的CSV文件，名为 *Animals.csv*、*Plants.csv* 等。我们传入 `index=False` 以避免创建一个无用的列来存储索引。

当我们按多个属性分组时，情况会稍微复杂一些。在这种情况下，元组的第一个元素本身是一个元组，存储所有分组标签：

```python
for label, group_df in euk.groupby(["Kingdom", "Assembly status"]):
    print(label)
```

```
('Animals', 'Chromosome')
('Animals', 'Complete Genome')
('Animals', 'Contig')
('Animals', 'Scaffold')
('Fungi', 'Chromosome')
('Fungi', 'Complete Genome')
('Fungi', 'Contig')
('Fungi', 'Scaffold')
('Other', 'Chromosome')
('Other', 'Complete Genome')
('Other', 'Contig')
('Other', 'Scaffold')
('Plants', 'Chromosome')
('Plants', 'Complete Genome')
('Plants', 'Contig')
('Plants', 'Scaffold')
('Protists', 'Chromosome')
('Protists', 'Complete Genome')
('Protists', 'Contig')
('Protists', 'Scaffold')
```

因此，我们通常需要在 `for` 循环内解包它。这个循环将为每个界和状态的组合写入单独的输出文件：

```python
# iterate_group_labels.py

for label, group_df in euk.groupby(["Kingdom", "Assembly status"]):
    kingdom, status = label
    filename = kingdom + "_" + status + ".csv"
    group_df.to_csv(filename, index=False)
```

生成名为 *Animals_contig.csv* 等的文件。

### 12.4 对分组进行排序

我们可以用 `groupby` 做的另一个有用技巧是获取按分组的某个属性排序的分组标签列表。回想一下，当使用 `groupby` 聚合单列时，结果是一个每个分组一个值的序列：

```python
euk.groupby("Class")["Number of genes"].median()
```

## 13 分箱与有序类别

在前面的章节中，我们探讨了如何使用分类数据进行可视化（使用各种分类图、小多图和颜色）和数据分析（使用 `groupby`）。到目前为止，我们所有的示例都利用了数据中已有的类别——比如界、状态和出版年份等。

### 13.1 创建新类别

然而，我们想要对数据提出的许多问题，需要我们创建新的类别。假设我们希望将基因组划分为大组和小组。在本例中，我们将大于 500 兆碱基的基因组定义为大基因组。

有几种方法可以解决这个问题。我们已经知道如何计算一系列布尔值：

```
euk["Size (Mb)"] > 500
```

```
0        False
1        False
2         True
3        False
4        True
...
8297     False
8298     False
8299     False
8300     False
8301     False
Name: Size (Mb), Length: 8302, dtype: bool
```

因此，我们可以将其作为新列添加：

```
euk["Is large"] = euk["Size (Mb)"] > 500
euk[["Species", "Kingdom", "Is large"]].head()
```

| Species | Kingdom | Is large |
|---|---|---|
| 0 Emiliania huxleyi CCMP1516 | Protists | False |
| 1 Arabidopsis thaliana | Plants | False |
| 2 Glycine max | Plants | True |
| 3 Medicago truncatula | Plants | False |
| 4 Solanum lycopersicum | Plants | True |

我们甚至可以使用 `replace` 使值更具可读性：

```
# size_category.py

euk["Is large"] = euk["Size (Mb)"] > 500
euk["Size category"] = euk["Is large"].replace({True: "large", False: "small"})
euk[["Species", "Kingdom", "Is large", "Size category"]].head()
```

| Species | Kingdom | Is large | Size category |
|---|---|---|---|
| 0 Emiliania huxleyi CCMP1516 | Protists | False | small |
| 1 Arabidopsis thaliana | Plants | False | small |
| 2 Glycine max | Plants | True | large |
| 3 Medicago truncatula | Plants | False | small |
| 4 Solanum lycopersicum | Plants | True | large |

现在我们有了一个新的分类列，可以像使用任何其他列一样使用它。例如，我们可以在 `groupby` 中使用它：

```
euk.groupby("Size category")["Number of genes"].median()
```

```
Size category
large    26205.0
small    10551.0
Name: Number of genes, dtype: float64
```

或者作为可视化中的一个因子：

```
# size_category_plot.py

sns.catplot(
    data=euk,
    x="Kingdom",
    y="Number of genes",
    hue="Size category",
    kind="box",
    orient="v",
)
plt.title(
    "Distribution of number of genes\nfor small and large genomes in different kingdoms"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_208_0.png)

毫不奇怪，大基因组比小基因组拥有更多基因，而且这种模式在所有界中都成立。
然而，我们也可以将布尔序列直接放入 `groupby`：

```
(
    euk
    .groupby(euk["Size (Mb)"] > 500)
    ["Number of genes"]
    .median()
)
```

```
Size (Mb)
False    10551.0
True     26205.0
Name: Number of genes, dtype: float64
```

这是使用 `groupby` 的一种新方式；除了传入我们想要用于分组的列名之外，我们还可以传入一系列要使用的标签。这使我们能够避免添加新列，代价是类别名称的可读性稍差。

另一种方法是使用 `apply` 并编写一个函数，该函数接受单个大小值并返回我们想要的标签：

```
# apply_bin.py

def large_or_small(size):
    if size > 500:
        return "large"
    else:
        return "small"

euk["Size (Mb)"].apply(large_or_small)
```

```
0        small
1        small
2        large
3        small
4        large
...
8297     small
8298     small
8299     small
8300     small
8301     small
Name: Size (Mb), Length: 8302, dtype: object
```

我们也可以将 `apply` 的结果直接插入 `groupby`：

```
(
    euk
    .groupby(
        euk["Size (Mb)"].apply(large_or_small)
    )["Number of genes"]
    .median()
)
```

```
Size (Mb)
large    26205.0
small    10551.0
Name: Number of genes, dtype: float64
```

甚至可以在向 `groupby` 提供列表时混合使用序列和列名：

```
(
    euk.groupby([
        euk["Size (Mb)"].apply(large_or_small),
        "Kingdom"
    ])
    ["Number of genes"]
    .median()
)
```

| Size (Mb) | Kingdom | Number of genes |
|---|---|---|
| large | Animals | 24986.0 |
| large | Fungi | 31506.0 |
| large | Other | NaN |
| large | Plants | 38674.5 |
| large | Protists | 47715.0 |
| small | Animals | 14624.0 |
| small | Fungi | 9803.0 |
| small | Other | 11771.0 |
| small | Plants | 27242.0 |
| small | Protists | 8142.5 |

Name: Number of genes, dtype: float64

#### 13.1.1 使用新类别进行可视化

这种基于大小将基因组划分类别的做法，似乎并不是一项特别令人兴奋的分析。然而，它实际上是一个极其有用的数据探索技术的示例。通过获取一个连续列并将其转换为类别，我们为可视化开辟了各种额外的可能性。考虑我们在前面章节中看过的散点图。在我们可以映射的各种属性中，只有 `x`、`y`、`size` 和 `hue` 对于表示数值变量是有用的。而且由于我们视觉系统的工作方式，`size` 和 `hue` 只对辨别非常宽泛的趋势真正有用。

但是 `hue` 非常适合表示类别，`style`、`row` 和 `col` 也是如此。此外，我们可以使用分类图将分类列放在 X 轴或 Y 轴上。我们甚至可以在 X 和 Y 轴上都使用分类列来制作热图和聚类图。简而言之，将数值列转换为分类列，为我们提供了更多关于如何显示它的选项。

让我们看一个使用我们刚刚创建的大基因组与小基因组的小例子。我们将查看一个以前见过的图，该图试图显示 GC 百分比、预测蛋白数量和大小之间的关系。将 **GC%** 和 **Number of proteins** 放在 X 轴和 Y 轴上，并让基因组大小决定颜色，我们得到这个图：

```
# raw_size_hue.py

sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000].dropna(),
    x="GC%",
    y="Number of proteins",
    hue="Size (Mb)",
    palette="PuRd",
)

plt.title("GC% vs. Number proteins\n for genomes of different sizes")
```

如果我们对生成的值列表进行排序，那么我们就会得到按中位数基因数量排序的组：

```
euk.groupby("Class")["Number of genes"].median().sort_values()
```

```
Class
Apicomplexans      5815.0
Basidiomycetes     9174.5
Other Fungi        9344.0
Green Algae        9847.5
Ascomycetes        9925.0
...
Other Plants      23573.5
Amphibians        24367.0
Fishes            26863.5
Mammals           28462.0
Land Plants       33462.0
Name: Number of genes, Length: 19, dtype: float64
```

如果我们然后获取该排序序列的索引：

```
# sort_groups.py

euk.groupby("Class")["Number of genes"].median().sort_values().index
```

```
Index(['Apicomplexans', 'Basidiomycetes', 'Other Fungi', 'Green Algae',
       'Ascomycetes', 'Kinetoplasts', 'Other', 'Other Protists', 'Flatworms',
       'Insects', 'Roundworms', 'Birds', 'Other Animals', 'Reptiles',
       'Other Plants', 'Amphibians', 'Fishes', 'Mammals', 'Land Plants'],
      dtype='object', name='Class')
```

我们得到一个类似列表的对象，其中包含类列中的所有值，并按其中位数基因数量排序。
这在绘制分类图时非常有用。如果我们绘制一个显示每个类基因数量分布的图表：

```
sns.catplot(
    data=euk,
    x="Class",
    y="Number of genes",
    kind="box",
    color="sandybrown",
    aspect=3,
    height=4,
    orient="v",
)
plt.xticks(rotation=45, horizontalalignment="right")
plt.title("Distribution of number of genes for genomes in each class")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_206_0.png)

那么类别的顺序就是它们在数据中出现的顺序。但如果我们获取一个排序后的列表并将其作为 `order` 参数传递：

```
# plot_sorted_groups.py

sns.catplot(
    data=euk,
    x="Class",
    y="Number of genes",
    kind="box",
    color="sandybrown",
    aspect=3,
    height=4,
    order=euk.groupby("Class")["Number of genes"].median().sort_values().index,
    orient="v",
)
plt.xticks(rotation=45, horizontalalignment="right")
plt.title("Distribution of number of genes for genomes in each class")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_206_1.png)

我们得到了按 Y 轴中位数值排序的类，而无需显式写出名称。

该图在展示GC含量与蛋白质数量的联合分布方面效果相当不错。颜色也呈现出我们之前注意到的模式——蛋白质数量多的基因组往往位于GC分布的中间区域。但由于数据点数量庞大，很难精确看出它们的具体位置。

如果我们放弃展示精确大小（反正人眼也难以分辨）的想法，仅使用大小类别，就可以采用两种高对比度的颜色，并利用样式作为冗余信息：

```python
# binned_size_hue.py

sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000].dropna(),
    x="GC%",
    y="Number of proteins",
    hue="Size category",
    style="Size category",
    palette=["DarkBlue", "Orange"],
)
plt.title("GC% vs. Number proteins\n for genomes of different sizes")
```

或者，我们可以采用小多图方法，将小型和大型基因组分别放入不同的子图：

```python
# binned_col_plot.py

g = sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000].dropna(),
    x="GC%",
    y="Number of proteins",
    col="Size category",
    aspect=0.7,
    color="darkkhaki",
)
g.fig.suptitle(
    "GC% vs. Number of proteins for genomes of different sizes", y=1.1
)
```

## 不同大小基因组的GC%与蛋白质数量关系

由于两个图共享相同的坐标轴，该图非常清晰地展示了大型基因组的GC值范围更窄，且往往具有更多预测蛋白质的模式。

由于我们不再依赖颜色来展示大小，可以自由地将其用于其他方面。通过将相同的图映射色调到界：

```python
# binned_col_plot_with_hue.py

g = sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000].dropna(),
    x="GC%",
    y="Number of proteins",
    col="Size category",
    aspect=0.7,
    hue="Kingdom",
    palette="Set1",
)

g.fig.suptitle(
    "GC% vs. Number of proteins for genomes of different sizes", y=1.1
)
```

## 不同大小基因组的GC%与蛋白质数量关系

我们获得了关于大小类别分类分布的额外信息；几乎所有大型基因组都属于植物和动物。

回顾一下，我们也可以使用`lmplot`的类别进行回归绘制。因此，我们可以在单个图上比较小型和大型基因组的回归：

```python
# binned_regression_plot.py

sns.lmplot(
    data=euk[euk["Size (Mb)"] < 5000].dropna(),
    x="Size (Mb)",
    y="Number of genes",
    hue="Size category",
)
plt.title("GC% vs. Number of proteins\n for genomes of different sizes", y=1.1)
```

或者使用小多图：

```python
# binned_regression_cols.py

g = sns.lmplot(
    data=euk[euk["Size (Mb)"] < 5000].dropna(),
    x="Size (Mb)",
    y="Number of genes",
    col="Size category",
    scatter_kws={"color": "lightgrey"},
    line_kws={"color": "darkred"},
)

g.fig.suptitle(
    "GC% vs. Number of proteins for genomes of different sizes", y=1.1
)
```

## 不同大小基因组的GC%与蛋白质数量关系

无论哪种方法，在这个例子中都说明，对于小型基因组，基因数量随基因组大小的增长速度远快于大型基因组。注意在最后两个图中，我们同时使用了原始基因组大小（x轴）和大小类别——这是冗余性的又一良好应用。

#### 13.1.2 关于分箱的更多内容

我们刚刚探讨的想法——将连续变量转换为分类变量——通常被称为*分箱*。仔细想想，这实际上是绘制直方图的第一步：我们（或者更准确地说是我们的绘图工具）将数值列表分成若干个箱，统计每个箱中的数值数量，然后将结果绘制为条形图。回顾我们最初的seaborn示例，`distplot`实际上有一个名为`bins`的参数，它决定了箱的数量，从而决定了图中条形的数量。

如果我们尝试不同的箱数：

```python
sns.distplot(euk["GC%"].dropna(), kde=False, bins=10)
plt.title("Distribution of GC% for all genomes")
```

```python
sns.distplot(euk["GC%"].dropna(), kde=False, bins=100)
plt.title("Distribution of GC% for all genomes")
```

我们可以直观地感受到其中的权衡；更多的箱意味着更多的细节，但也意味着更多的噪声。
我们可以将这个想法扩展到我们的大小箱。从两个箱切换到三个箱：

```python
# three_bins.py

def categorize(size):
    if size > 500:
        return "large"
    elif size > 200:
        return "medium"
    else:
        return "small"

euk["Size category"] = euk["Size (Mb)"].apply(categorize)
```

将为我们提供更细的粒度。现在我们可以将基因组分成更小的组：

```python
# three_bin_plot.py

g = sns.catplot(
    data=euk,
    x="Size category",
    y="Number of proteins",
    col="Kingdom",
    kind="bar",
    order=["small", "medium", "large"],
    height=2.5,
    orient="v",
)
g.fig.suptitle("Mean number of proteins for genomes of different sizes", y=1.1)
```

然而，当我们探索进一步增加箱数的可能性时，可以看到一些潜在的问题。

首先，如果我们必须为每个箱编写单独的条件并想出不同的名称，分配箱的代码会变得相当繁琐。在探索大型数据集时，我们很可能想要尝试不同的箱数，因此每次想要更改某些内容时都必须明确写出逻辑，这既不优雅也难以阅读。

其次，更微妙的是，当我们以这种方式分配类别时，pandas并不“知道”它正在处理分类数据。这可能导致一些令人烦恼的不一致。注意在上面的例子中，我们必须明确给出我们想要的三个箱的顺序。

我们也可以在`groupby`中看到这种行为——如果我们使用新的类别作为分组列，我们会按字母顺序得到分组：

```python
euk.groupby("Size category")["Number of genes"].median()
```

```
Size category
large     26205.0
medium    19218.5
small      9934.0
Name: Number of genes, dtype: float64
```

这不太可能有用。

### 13.2 使用`pd.cut`进行分箱

这两个问题的解决方案是让pandas使用`pd.cut`处理分组逻辑。`pd.cut`的工作是接收一个值列表，并将每个值分配到一个箱中。至少我们可以提供一个值列表（或Series）和箱的数量，让pandas选择边界：

```python
pd.cut(euk["GC%"], bins=5).head()
```

```
0     (59.42, 73.5]
1     (31.26, 45.34]
2     (31.26, 45.34]
3     (31.26, 45.34]
4     (31.26, 45.34]
Name: GC%, dtype: category
Categories (5, interval[float64]): [(3.03, 17.18] < (17.18, 31.26] < (31.26, 45.34] < (45.34, 59.42] < (59.42, 73.5]]
```

如果先看最后几行，输出最容易理解。就像显示Series时一样，pandas告诉我们数据类型（`dtype`）。在之前的例子中，这通常是`float`、`int`或`object`之类的东西。这里我们有一个新的数据类型——category。这意味着pandas“知道”这个系列中的值必须是固定数量的不同选项之一，并且这些选项有特定的顺序。

在最后一行，我们可以看到pandas根据我们传入的值选择的箱边界。第一个箱包含3.03到10.14之间的所有GC值，第二个箱包含10.14到17.18之间的值，依此类推。不同箱的标签是自动生成的。在箱标签中，方括号表示上界是包含的；即箱`(10.14, 17.18]`将包含任何恰好为17.18的值。标签列表中的大于号表明它们是有序的。

通常，当我们创建这样一系列箱标签时，下一步是将其作为新列添加，以便在`groupby`中使用：

```python
# cut_bins.py

euk["GC category"] = pd.cut(euk["GC%"], bins=5)
euk.groupby("GC category").size()
```

```
GC category
(3.03, 17.18]        8
(17.18, 31.26]     449
(31.26, 45.34]    4285
(45.34, 59.42]    3003
(59.42, 73.5]      150
dtype: int64
```

或者作为图中的类别：

```python
# cut_bins_plot.py

g = sns.relplot(
    data=euk[euk["Size (Mb)"] < 5000],
    x="Size (Mb)",
    y="Number of proteins",
    col="GC category",
    height=2.5,
    color="teal",
)

g.fig.suptitle(
    "Genome size vs. number of proteins for genomes with varying GC contents",
    y=1.1,
)
```

请注意，在`groupby`和图表中，不同的类别标签都按正确的顺序——从低到高——出现，而无需我们手动指定。

pandas用于选择分箱边界的逻辑并不复杂：它只是将最低值和最高值之间的跨度平均分成若干等份，并在两端稍作扩展。大多数时候，我们希望自行指定边界，这可以通过将列表作为`bins`参数传递来实现。由于GC含量以百分比表示，将分箱设置在0到100之间是合理的。需要记住的是，由于每个分箱都有上下界，我们传入的边界数量需要比分箱数量多一个。例如，要将GC含量分为五个分箱，我们需要传入一个包含六个数字的列表：

```
my_bins = [0, 20, 40, 60, 80, 100]
euk["GC category"] = pd.cut(euk["GC%"], bins=my_bins)
euk.groupby("GC category").size()
```

```
GC category
(0, 20]          49
(20, 40]       2788
(40, 60]       4942
(60, 80]        116
(80, 100]         0
dtype: int64
```

`range`函数在这里通常能提供一个便捷的捷径：

```
# custom_bins.py

my_bins = range(0, 101, 20)
euk["GC category"] = pd.cut(euk["GC%"], bins=my_bins)
euk.groupby("GC category").size()
```

```
GC category
(0, 20]          49
(20, 40]       2788
(40, 60]       4942
(60, 80]        116
(80, 100]         0
dtype: int64
```

虽然等间距分箱可能是最常见的，但没有任何限制阻止我们使用不等间距的边界。当我们希望在大多数数据点所在的范围内设置更窄的分箱时，这尤其有用：

```
# unequal_bins.py

my_bins = [0, 40, 50, 53, 58, 100]
euk["GC category"] = pd.cut(euk["GC%"], bins=my_bins)
euk.groupby("GC category").size()
```

```
GC category
(0, 40]       2837
(40, 50]      3406
(50, 53]       892
(53, 58]       526
(58, 100]      234
dtype: int64
```

如果我们想要使用pandas默认标签以外的标签，只需提供一个标签列表即可：

```
# custom_labels.py

my_bins = [0, 40, 50, 53, 58, 100]
my_labels = ["very low", "low", "medium", "high", "very high"]
euk["GC category"] = pd.cut(euk["GC%"], bins=my_bins, labels=my_labels)
euk.groupby("GC category").size()
```

```
GC category
very low      2837
low           3406
medium         892
high           526
very high      234
dtype: int64
```

一旦我们创建了新的类别，它的行为就与数据集中已有的类别完全一样，并且还有一个额外的好处：它总是保持正确的顺序：

```
# custom_labels_plot.py

sns.catplot(
    data=euk.dropna()[euk.dropna()["Publication year"] == 2018],
    x="GC category",
    y="Number of genes",
    kind="swarm",
    aspect=4,
    height=3,
    orient="v",
)
plt.title(
    "Number of genes for genomes published in 2018 in with varying GC percentages"
)
```

#### 13.2.1 不等间距分箱

在上面的例子中，我们在分布的中部设置了更窄的分箱，因为那里是大多数数值所在的位置。但是，手动计算边界以使每个分箱大致包含相同数量的数据点是一项繁重的工作。幸运的是，pandas可以为我们完成这项工作。如果我们使用`pd.qcut`而不是`pd.cut`，就可以将数值分成包含相同数据点数量的分箱。在统计学中，包含相同数据点数量的分箱被称为*分位数*，因此决定分箱数量的参数是`q`。

让我们看看当要求pandas为我们的GC百分比创建五个分位数时会发生什么：

```
pd.qcut(euk["GC%"], q=5)
```

```
0          (50.3, 73.5]
1          (3.099, 37.6]
2          (3.099, 37.6]
3          (3.099, 37.6]
4          (3.099, 37.6]
          ...         
8297       (37.6, 41.0]
8298       (37.6, 41.0]
8299       (37.6, 41.0]
8300       (37.6, 41.0]
8301       (37.6, 41.0]
Name: GC%, Length: 8302, dtype: category
Categories (5, interval[float64]): [(3.099, 37.6] < (37.6, 41.0] < (41.0, 45.301] < (45.301, 50.3] < (50.3, 73.5]]
```

查看输出的末尾，我们可以看到pandas自动确定了分箱边界，以确保每个分箱包含几乎相同数量的数据点。如果我们用这些新的分箱重新绘制上面的图表：

```
# quantile_bins_plot.py

my_labels = ["very low", "low", "medium", "high", "very high"]
euk["GC category"] = pd.qcut(euk["GC%"], q=5, labels=my_labels)

sns.catplot(
    data=euk.dropna()[euk.dropna()["Publication year"] == 2018],
    x="GC category",
    y="Number of genes",
    kind="swarm",
    aspect=4,
    height=3,
    orient="v",
)
plt.title(
    "Number of genes for genomes published in 2018 in with varying GC percentages"
)
```

我们可以看到数据点在分箱中的分布更加均匀。通常，这样的图表比几乎所有点都落入单个分箱的图表更容易解释。

分箱中的一个相关问题是当我们遇到非常长尾的分布时。看看当我们尝试按大小对基因组进行分箱，使用10个分箱并让pandas选择边界时会发生什么：

```
pd.cut(euk["Size (Mb)"], bins=10).value_counts().sort_index()
```

```
(-32.385, 3239.65]       8195
(3239.65, 6479.289]        91
(6479.289, 9718.928]        3
(9718.928, 12958.567]       3
(12958.567, 16198.206]      5
(16198.206, 19437.844]      0
(19437.844, 22677.483]      1
(22677.483, 25917.122]      1
(25917.122, 29156.761]      2
(29156.761, 32396.4]        1
Name: Size (Mb), dtype: int64
```

请注意，为了使分箱按正确顺序排列，我们必须在结果序列上调用`sort_index`，否则我们将首先看到最常见的分箱。

由于存在大量小型基因组和极少数大型基因组，我们最终得到了非常不均匀的分箱。在我们大约8,300个基因组中，除了100个之外，其余全部在第一个分箱中；除了16个之外，其余全部在前两个分箱中。在许多具有长尾分布的真实数据集中，情况很可能如此。绘制这样的分箱得到的图表对数据的洞察力很有限：

```
euk["Size category"] = pd.cut(euk["Size (Mb)"], bins=10)

sns.catplot(
    data=euk, y="Size category", kind="count", color="orchid", aspect=2
)
plt.title("Number of genomes in each size category")
```

我们已经看到了一些处理这些数据的方法。一种是简单地使用pandas过滤器排除最大的基因组：

```
no_large = euk[euk["Size (Mb)"] < 5000]
pd.cut(no_large["Size (Mb)"], bins=10).value_counts().sort_index()
```

```
(-4.841, 485.2]        6778
(485.2, 970.389]        501
(970.389, 1455.578]     293
(1455.578, 1940.767]     93
(1940.767, 2425.956]    177
(2425.956, 2911.144]    246
(2911.144, 3396.333]    121
(3396.333, 3881.522]     31
(3881.522, 4366.711]     12
(4366.711, 4851.9]        8
Name: Size (Mb), dtype: int64
```

这给我们带来了稍微更均匀的分箱，代价是部分基因组没有被分配到任何分箱。

另一种方法是取基因组大小的对数，并将其用作我们分箱的值：

```
pd.cut(np.log(euk["Size (Mb)"]), bins=10).value_counts().sort_index()
```

```
(-4.504, -3.001]        4
(-3.001, -1.514]        6
(-1.514, -0.0263]     108
(-0.0263, 1.461]       82
(1.461, 2.949]       1866
(2.949, 4.436]       3465
(4.436, 5.923]       1028
(5.923, 7.411]       1047
(7.411, 8.898]        682
(8.898, 10.386]        14
Name: Size (Mb), dtype: int64
```

这给我们带来了一个更接近正态分布的形态，大部分数据集中在中间，但将分箱标签转换回有意义的大小对人类来说是项艰巨的工作。

另一种方法是保持数值不变，但让分箱边界呈指数增长。让我们创建一组分箱，其中每个边界都是前一个的两倍：

```
# logarithmic_bins.py

my_bins = [1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096,
           8192, 16384, 32768, 65536]

pd.cut(euk["Size (Mb)"], bins=my_bins).value_counts().sort_index()
```

```
(1, 2]                  24
(2, 4]                  51
(4, 8]                 159
(8, 16]               1525
(16, 32]              1186
...
(2048, 4096]           556
(4096, 8192]            45
(8192, 16384]            9
(16384, 32768]           5
(32768, 65536]           0
Name: Size (Mb), Length: 16, dtype: int64
```

这给我们提供了一组更易于处理的类别。分箱间距是可预测的（尽管不均匀）；数值在中间分布良好，并且分箱名称对应于真实的大小。当我们绘制这个图表时：

```
# log_bins_plot.py

euk["Size category (Mb)"] = pd.cut(euk["Size (Mb)"], bins=my_bins)
sns.catplot(
    data=euk, y="Size category (Mb)", kind="count", color="orchid", aspect=2
)
plt.title("Number of genomes in each size category")
```

只要我们注意X轴标签并记住各区间并非等距分布，解读起来就并不困难。

请注意，在上面的图表中，我们必须旋转区间标签才能使其适应坐标轴。一个节省空间的巧妙技巧是使用每个区间的上界作为标签，我们可以通过从区间边界列表中提取第二个元素到末尾的元素来实现：

```python
# easy_bin_labels.py

euk["Size category (Mb)"] = pd.cut(
    euk["Size (Mb)"], bins=my_bins, labels=my_bins[1:]
)
sns.catplot(
    data=euk, x="Size category (Mb)", kind="count", color="orchid", aspect=2
)
plt.title("Number of genomes in each size category")
```

我们通常可以程序化地生成区间边界，而无需像上面那样为清晰起见显式写出列表。列表推导式在这里非常有用。例如，要创建我们上面使用的加倍区间边界列表，只需计算连续的2的幂次即可：

```python
print([2 ** n for n in range(17)])
```

```
[1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536]
```

一旦我们将基因组按大小区间分类，就有了更多分析和可视化的选择。例如，我们现在可以在`groupby`中使用新的类别，为每个界生成汇总表：

```python
# bins_summary.py

summary = (
    euk.groupby(["Kingdom", "Size category (Mb)"])
    .size()
    .to_frame("Number of genomes")
    .reset_index()
)
summary.head()
```

| | Kingdom | Size category (Mb) | Number of genomes |
|---|---|---|---|
| 0 | Animals | 2 | 12 |
| 1 | Animals | 4 | 26 |
| 2 | Animals | 8 | 93 |
| 3 | Animals | 16 | 22 |
| 4 | Animals | 32 | 18 |

我们可以将其绘制成图：

```python
# bins_summary_plot.py

g = sns.catplot(
    data=summary,
    x="Size category (Mb)",
    y="Number of genomes",
    col="Kingdom",
    kind="bar",
    height=2.5,
    color="grey",
)
g.set_xticklabels(rotation=90)
g.fig.suptitle(
    "Number of genomes in each size category for different kingdoms", y=1.1
)
```

我们很快会遇到一个问题：不同界的基因组数量差异很大，这使得分布难以比较。然而，我们知道如何通过归一化来解决这个问题：

```python
# normalized_bins_summary_plot.py

summary["Proportion of genomes"] = (
    summary
    .groupby("Kingdom")
    ["Number of genomes"]
    .transform(lambda x: x / sum(x))
)

g = sns.catplot(
    data=summary,
    x="Size category (Mb)",
    y="Proportion of genomes",
    col="Kingdom",
    kind="bar",
    height=2.5,
    color="grey",
)
g.set_xticklabels(rotation=90)
g.fig.suptitle(
    "Proportion of genomes in each size category for different kingdoms", y=1.1
)
```

我们也可以将所有这些分布放在同一个坐标轴上，并使用颜色来区分不同的界：

```python
# line_bins_plot.py

sns.catplot(
    data=summary,
    x="Size category (Mb)",
    y="Proportion of genomes",
    hue="Kingdom",
    palette="Accent",
    kind="point",
    aspect=4,
    height=3,
)

plt.title("Proportion of genomes in each size category per kingdom")
```

这两种图表都讲述了相同的大致情况：植物和动物往往拥有最大的基因组。
通过对数值进行分箱创建的类别通常在热图中效果很好，我们将在未来的章节中讨论这一点。

当类别数量较少时，分箱通常能使关系图中的大小和色调等属性更加有用。
这是我们之前见过的一张图表：基因数量与蛋白质数量的关系，其中标记大小由基因组大小决定：

```python
sns.relplot(
    data=euk[euk["Class"] == "Birds"].dropna(),
    x="Number of genes",
    y="Number of proteins",
    size="Size (Mb)",
    aspect=2,
)

plt.title("Number of genes vs. number of proteins for bird genomes")
```

理论上每个圆圈的大小都是唯一的，因为大小是一个连续变量。然而，我们实际上无法区分大小非常相似的圆圈，因此如果我们将大小分箱为类别：

```python
# bins_for_size.py

my_bins = [0, 800, 1200, 1400, 1600]
my_labels = ["<800", "800-1200", "1200-1400", ">1400"]
my_sizes = {"<800": 10, "800-1200": 30, "1200-1400": 60, ">1400": 120}

euk["Size category (Mb)"] = pd.cut(
    euk["Size (Mb)"], bins=my_bins, labels=my_labels
)

sns.relplot(
    data=euk[euk["Class"] == "Birds"].dropna(),
    x="Number of genes",
    y="Number of proteins",
    size="Size category (Mb)",
    sizes=my_sizes,
    aspect=2,
)

plt.title("Number of genes vs. number of proteins for bird genomes")
```

我们就能得到一个更易读的图例和图表，而可感知的细节损失很小。请注意，为了设置这个图表，我们需要做大量的准备工作。我们需要创建一个区间边界列表、一个区间标签列表，以及一个将标签映射到所需点大小的字典。

### 13.3 自定义类别和顺序

让我们仔细看看使用`pd.cut`后生成的序列的数据类型：

```python
euk["Size category"].dtype
```

```
CategoricalDtype(categories=[(-32.385, 3239.65], (3239.65, 6479.289], (6479.289, 9718.928],
(9718.928, 12958.567], (12958.567, 16198.206], (16198.206, 19437.844], (19437.844, 22677.483],
(22677.483, 25917.122], (25917.122, 29156.761], (29156.761, 32396.4]],
ordered=True)
```

正如我们之前看到的，区间标签不是作为简单字符串存储的，而是作为一组类别。分类数据类型与字符串类型（回想一下，在pandas中，字符串的数据类型是`object`或`string`）有两个重要区别。首先，值只能取明确枚举的值。如果我们尝试将其中一个值更改为类别列表中不存在的值：

```python
df.loc[0, "Size category"] = "banana"
```

我们会得到一个错误：`Cannot setitem on a Categorical with a new category ...`。

其次，因为这是一个有序类别，pandas（以及扩展的seaborn）将始终按正确的顺序列出类别。这对于图表是成立的——例如，我们上面的散点图——对于`groupby`操作也是如此：

```python
euk.groupby("Size category")["Number of genes"].median()
```

```
Size category
(-32.385, 3239.65]       11973.5
(3239.65, 6479.289]      31682.0
(6479.289, 9718.928]          NaN
(9718.928, 12958.567]         NaN
(12958.567, 16198.206]        NaN
(16198.206, 19437.844]        NaN
(19437.844, 22677.483]        NaN
(22677.483, 25917.122]    6522.0
(25917.122, 29156.761]        NaN
(29156.761, 32396.4]          NaN
Name: Number of genes, dtype: float64
```

拥有这两个属性非常有用，能够将它们应用于现有的分类列将解决我们在处理类别时遇到的一些困难。回想一下我们关于颜色的讨论，分类值的默认顺序是它们在数据中出现的顺序，因此在处理不同的数据子集时，我们很容易得到顺序不同的相同类别：

```python
sns.catplot(
    data=euk[euk["Number of genes"].fillna(0) > 10000],
    x="Kingdom",
    y="GC%",
    kind="boxen",
    color="purple",
    height=4,
)

plt.title(
    "Distribution of GC% across kingdoms\nfor genomes with more than 10000 genes"
)
```

```python
sns.catplot(
    data=euk[euk["Number of genes"].fillna(0) <= 10000],
    x="Kingdom",
    y="GC%",
    color="purple",
    kind="boxen",
    height=4,
)
plt.title(
    "Distribution of GC% across kingdoms\nfor genomes with 10000 genes or fewer"
)
```

比较这两张紫色图表的X轴标签。不仅这两个图表中界的顺序不同，而且它们与我们在`groupby`中使用界时得到的顺序也不同：

```python
euk.groupby("Kingdom")["GC%"].median()
```

```
Kingdom
Animals      40.8000
Fungi        47.5000
Other        46.9050
Plants       38.8437
Protists     47.7000
Name: GC%, dtype: float64
```

这是按字母顺序排列的。在一个大型项目中，我们需要交叉引用许多不同的图表和表格，这将使解释变得困难。

在关于颜色的章节中，我们展示了如何通过使用`catplot`中的`order`参数来强制一致的顺序来解决第一个问题，但这对`groupby`没有帮助。解决方案是将**Kingdom**设为一个类别，并为不同的类别指定一个明确的顺序。请注意，为此我们必须选择一个顺序，这将是有些随意的——与我们之前示例中的大小区间不同，界（kingdoms）没有自然的顺序。出于我们的目的，假设我们希望按基因组数量从多到少的顺序排列界。这将允许我们使用 pandas 按所需顺序生成值列表：

```
my_labels = euk["Kingdom"].value_counts().index.to_list()
my_labels
```

```
['Fungi', 'Animals', 'Plants', 'Protists', 'Other']
```

而不是手动输入它们。

获得正确顺序的标签列表后，我们现在可以创建一个新的序列，将界值作为有序类别：

```
from pandas.api.types import CategoricalDtype

euk["Kingdom"].astype(CategoricalDtype(categories=my_labels, ordered=True))
```

```
0       Protists
1         Plants
2         Plants
3         Plants
4         Plants
         ...
8297       Fungi
8298       Fungi
8299       Fungi
8300       Fungi
8301       Fungi
Name: Kingdom, Length: 8302, dtype: category
Categories (5, object): [Fungi < Animals < Plants < Protists < Other]
```

请注意，数据类型描述现在类似于我们之前使用 `pd.cut` 创建的序列：数据类型是 `category`，小于号表明 pandas 知道正确的顺序。通常，我们将直接用这个新序列覆盖现有列：

```
# column_to_category.py

my_labels = euk["Kingdom"].value_counts().index.to_list()

euk["Kingdom"] = euk["Kingdom"].astype(
    CategoricalDtype(categories=my_labels, ordered=True)
)
```

现在 pandas 将负责确保界在任何使用它们的地方都始终以正确的顺序出现。这包括分组操作：

```
euk.groupby("Kingdom")["GC%"].mean()
```

```
Kingdom
Fungi       45.708512
Animals     38.979311
Plants      40.702560
Protists    43.159938
Other       46.600059
Name: GC%, dtype: float64
```

以及图表：

```
# plot_category.py

sns.catplot(
    data=euk.dropna()[euk.dropna()["Number of genes"] <= 10000],
    x="Kingdom",
    y="GC%",
    color="purple",
    kind="boxen",
    height=4,
)
plt.title(
    "Distribution of GC% across kingdoms\nfor genomes with 10000 genes or fewer"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_234_0.png)

尽管以这种方式创建有序类别最初需要一些工作，但它将在项目过程中节省大量时间，因为它使我们免于在每个图表和表格中显式设置顺序。如果我们将此技术与颜色章节中描述的一致配色方案相结合，我们将得到易于交叉引用的图表和表格，因为类别将始终处于相同的顺序。

## 14 长格式和宽格式数据

### 14.1 *长格式或整洁格式*

每当我们有一个包含两列以上的数据表时，我们就必须决定如何组织数据。让我们考虑一个使用 `groupby` 的非常简单的例子。我们将统计每个界中处于每种状态的基因组数量：

```
python
euk.groupby(["Kingdom", "Assembly status"]).size()
```

```
Kingdom Assembly status
Animals Chromosome 246
Complete Genome 1
Contig 203
Scaffold 1731
Fungi Chromosome 681
...
Plants Scaffold 443
Protists Chromosome 101
Complete Genome 7
Contig 160
Scaffold 459
Length: 20, dtype: int64
```

正如我们在分组章节中所看到的，当我们按数据的多个属性进行分组，然后以产生单个值的方式进行聚合时，我们最终会得到一个多索引序列。我们分组的两列（本例中的 **Kingdom** 和 **Assembly status**）成为两个索引级别，而组的属性（本例中的大小）成为值。

出于可视化目的，将这些数据作为数据框而不是序列通常更容易。回顾 `groupby` 章节，为此我们需要调用 `to_frame`，为值选择一个列名，然后调用 `reset_index`：

```
python
# long_summary.py
counts = (
    euk.groupby(["Kingdom", "Assembly status"])
    .size()
    .to_frame("Number of genomes")
    .reset_index()
)
counts
```

| | Kingdom | Assembly status | Number of genomes |
|---|---|---|---|
| 0 | Animals | Chromosome | 246 |
| 1 | Animals | Complete Genome | 1 |
| 2 | Animals | Contig | 203 |
| 3 | Animals | Scaffold | 1731 |
| 4 | Fungi | Chromosome | 681 |
| ... | ... | ... | ... |
| 15 | Plants | Scaffold | 443 |
| 16 | Protists | Chromosome | 101 |
| 17 | Protists | Complete Genome | 7 |
| 18 | Protists | Contig | 160 |
| 19 | Protists | Scaffold | 459 |

这给了我们最终的表格。此表中的数据处于我们所谓的*长格式*，也称为*整洁格式*。这意味着每行只有一个数字——基因组数量——其他列可以被视为该数字的标签或元数据。

通常，长格式是存储我们即将可视化的数据的最佳方式——事实上，我们看过的大多数 seaborn 绘图函数都要求长格式数据，因为我们可以映射的各种属性必须是列名。请记住，正是这种能够轻松将图表属性映射到列名的能力，使我们能够快速迭代图表。例如，我们可以用多色计数图来可视化这些数据：

```
# long_summary_plot.py

sns.catplot(
    data=counts,
    x="Kingdom",
    y="Number of genomes",
    hue="Assembly status",
    kind="bar",
)
plt.title("Number of genomes in different assembly status for each kingdom")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_236_0.png)

或者作为小多图条形图：

```
# long_summary_cols.py

g = sns.catplot(
    data=counts,
    y="Kingdom",
    x="Number of genomes",
    col="Assembly status",
    kind="strip",
    height=3,
)
g.set_titles("{col_name}")
g.fig.suptitle(
    "Number of genomes in different assembly status for each kingdom", y=1.1
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_237_0.png)

代码改动非常小。

### 14.2 *宽格式*或*汇总格式*

但这并不是组织数据的唯一方式。另一种方式是将其放入*宽格式*，其中每行有多个数字。让我们回到通过分组得到的多索引序列：

```
euk.groupby(["Kingdom", "Assembly status"]).size()
```

```
Kingdom  Assembly status
Animals   Chromosome        246
          Complete Genome     1
          Contig            203
          Scaffold         1731
Fungi     Chromosome        681
          ...
Plants    Scaffold          443
Protists  Chromosome        101
          Complete Genome     7
          Contig            160
          Scaffold          459
Length: 20, dtype: int64
```

我们不是通过将两个索引转换为列来创建数据框，而是只取第二个索引——**Assembly status**——并将每个不同的值转换为一列。我们通过调用 `unstack` 来实现：

```
# wide_summary.py

euk.groupby(["Kingdom", "Assembly status"]).size().unstack()
```

| Assembly status Kingdom | Chromosome | Complete Genome | Contig | Scaffold |
| :--- | :--- | :--- | :--- | :--- |
| Animals | 246 | 1 | 203 | 1731 |
| Fungi | 681 | 50 | 973 | 2790 |
| Other | 6 | 1 | 9 | 14 |
| Plants | 187 | 2 | 238 | 443 |
| Protists | 101 | 7 | 160 | 459 |

比较这两个表格，差异应该很清楚了。想象一下，将序列中那一长叠数字展开成四叠较短的数字（每种组装状态一叠），你就会明白这个名字的由来。

默认情况下，`unstack` 取最右边的索引并将其转换为列，但如果我们想取其他索引之一，我们可以将索引号（从零开始）传递给 `unstack`。因此，在我们的例子中，`unstack(0)` 将为每个界提供一个单独的列：

```
euk.groupby(["Kingdom", "Assembly status"]).size().unstack(0)
```

| Kingdom | Animals | Fungi | Other | Plants | Protists |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Assembly status** | | | | | |
| Chromosome | 246 | 681 | 6 | 187 | 101 |
| Complete Genome | 1 | 50 | 1 | 2 | 7 |
| Contig | 203 | 973 | 9 | 238 | 160 |
| Scaffold | 1731 | 2790 | 14 | 443 | 459 |

而 `unstack(1)`（或不带参数的 `unstack()`）将为每种状态提供一个单独的列：

```
euk.groupby(["Kingdom", "Assembly status"]).size().unstack(1)
```

| Assembly status | Chromosome | Complete Genome | Contig | Scaffold |
| :--- | :--- | :--- | :--- | :--- |
| **Kingdom** | | | | |
| Animals | 246 | 1 | 203 | 1731 |
| Fungi | 681 | 50 | 973 | 2790 |
| Other | 6 | 1 | 9 | 14 |
| Plants | 187 | 2 | 238 | 443 |
| Protists | 101 | 7 | 160 | 459 |

宽格式的数据，如最后两个示例，通常被称为*汇总表*。汇总表的好处是它们往往更容易被人阅读。在上面的例子中，我们可以通过查看单行轻松比较单个界内的数字，或者通过查看一列来比较单个状态内的数字。

相比之下，长格式的数据更难被人阅读。在上面的汇总表中，只需一瞥就能看出大多数完整基因组是真菌，但尝试从长格式表中获取相同的信息：

```
(
    euk.groupby(["Kingdom", "Assembly status"])
    .size()
    .to_frame("Number of genomes")
    .reset_index()
)
```

| 界 | 组装状态 | 基因组数量 |
|---|---|---|
| 动物 | 染色体 | 246 |
| 动物 | 完整基因组 | 1 |
| 动物 | 重叠群 | 203 |
| 动物 | 支架 | 1731 |
| 真菌 | 染色体 | 681 |
| 真菌 | 完整基因组 | 50 |
| 真菌 | 重叠群 | 973 |
| 真菌 | 支架 | 2790 |
| 其他 | 染色体 | 6 |
| 其他 | 完整基因组 | 1 |
| 其他 | 重叠群 | 9 |
| 其他 | 支架 | 14 |
| 植物 | 染色体 | 187 |
| 植物 | 完整基因组 | 2 |
| 植物 | 重叠群 | 238 |
| 植物 | 支架 | 443 |
| 原生生物 | 染色体 | 101 |
| 原生生物 | 完整基因组 | 7 |
| 原生生物 | 重叠群 | 160 |
| 原生生物 | 支架 | 459 |

这要困难得多，因为我们必须查看表格中许多不同的位置才能找到我们想要的数字。冒着过度简化的风险，可以公平地说，长格式数据最容易被计算机读取，而宽格式数据最容易被人类读取。

当然，有些问题用宽格式数据更容易回答。例如，一旦我们转换了数据：

```
summary = euk.groupby(["Kingdom", "Assembly status"]).size().unstack()
summary
```

| 组装状态 | 染色体 | 完整基因组 | 重叠群 | 支架 |
|---|---|---|---|---|
| 界 | | | | |
| 动物 | 246 | 1 | 203 | 1731 |
| 真菌 | 681 | 50 | 973 | 2790 |
| 其他 | 6 | 1 | 9 | 14 |
| 植物 | 187 | 2 | 238 | 443 |
| 原生生物 | 101 | 7 | 160 | 459 |

计算每个界中重叠群状态与染色体状态基因组的比例就非常容易：

```
summary["Contig"] / summary["Chromosome"]
```

```
Kingdom
Animals      0.825203
Fungi        1.428781
Other        1.500000
Plants       1.272727
Protists     1.584158
dtype: float64
```

汇总表也是生成热图的必要步骤，热图是可视化复杂数据集的好方法。我们将在下一章详细讨论热图。

#### 14.2.1 卡方检验

当每个单元格中的值是计数时，如上例所示，汇总表的形式是*交叉表*或*列联表*，这是一种进行统计检验的便捷形式。例如，让我们检验植物和动物在重叠群与支架状态下的基因组数量是否有显著差异。首先，我们像之前一样构建汇总表，使用一个过滤后的数据框：

```
# animals_plants.py

animals_vs_plants = (
    euk[
        (euk["Kingdom"].isin(["Animals", "Plants"]))
        & (euk["Assembly status"].isin(["Contig", "Scaffold"]))
    ]
    .groupby(["Kingdom", "Assembly status"])
    .size()
    .unstack()
)
animals_vs_plants
```

| 组装状态 | 重叠群 | 支架 |
| :--- | :--- | :--- |
| **界** | | |
| 动物 | 203 | 1731 |
| 植物 | 238 | 443 |

然后我们只需将汇总表传递给`scipy.stats`模块中的`chi2_contingency`函数：

```
# chi_square.py

import scipy.stats as stats

stats.chi2_contingency(animals_vs_plants)
```

```
(213.04938955646648,
 2.968914571955448e-48,
 1,
 array([[ 326.15449331, 1607.84550669],
        [ 114.84550669,  566.15449331]]))
```

它返回一个元组，给出了卡方统计量、p值、自由度和一个期望值数组。在这种情况下，p值使我们非常有信心地认为这两个类别不是独立的。

### 14.3 将数据整理成整洁形式

我们上面提到，宽（或汇总）形式的数据往往比长（或整洁）形式的数据更容易被人类阅读。因此，在现实世界中遇到宽格式的数据集是很常见的，这仅仅是因为它们主要是为人类阅读而设计的。例如，任何最初以电子表格形式存在的数据集几乎可以肯定是汇总形式的。

当我们想要处理这样的数据集时，这可能会引起问题，尤其是在可视化方面。正如我们在前面章节中看到的，绝大多数pandas和seaborn函数都是为长格式数据设计的。因此，当我们开始查看一个宽格式的数据集时，我们的首要任务通常是将其转换为长格式，以便充分利用我们的工具。

#### 14.3.1 使用 `melt`

处理此任务的函数是`melt`。让我们考虑一个使用我们已经熟悉的真核生物数据的小例子。如果我们取列的一个子集：

```
# make_subset.py

subset = euk[
    ["Species", "Kingdom", "Class", "Number of genes", "Number of proteins"]
]
subset.head()
```

| | 物种 | 界 | 纲 | 基因数量 | 蛋白质数量 |
|---|---|---|---|---|---|
| 0 | Emiliania huxleyi CCMP1516 | 原生生物 | 其他原生生物 | 38549 | 38554 |
| 1 | Arabidopsis thaliana | 植物 | 陆生植物 | 38311 | 48265 |
| 2 | Glycine max | 植物 | 陆生植物 | 59847 | 71219 |
| 3 | Medicago truncatula | 植物 | 陆生植物 | 37603 | 41939 |
| 4 | Solanum lycopersicum | 植物 | 陆生植物 | 31200 | 37660 |

我们看到的东西看起来有点像汇总表。每一行有两个测量值：基因数量和蛋白质数量。为了将其转换为真正的长格式，我们的目标是每一行只有一个数字。这显然需要我们将每一行拆分成两行，从而使行数加倍。并且为了跟踪哪些行指的是基因，哪些指的是蛋白质，我们需要一个新列。

`melt`函数为我们处理了所有这些。要使用它，我们需要告诉`melt`：

- 哪些列**不是**测量值，即我们希望保留为列的列。在我们的例子中，这些是**物种**、**界**和**纲**。我们将其作为列名列表提供给`id_vars`参数。
- 我们希望新列（包含旧列名称）的名称是什么。对于这个例子，我们称之为**测量类型**。这放在`var_name`参数中。
- 我们希望包含旧列值的列的名称是什么。对于这个例子，我们称之为**计数**。这放在`value_name`参数中。

让我们看看会发生什么：

```
# melt.py

long_subset = subset.melt(
    id_vars=["Species", "Kingdom", "Class"],
    var_name="Measurement type",
    value_name="Count",
)
long_subset
```

| | 物种 | 界 | 纲 | 测量类型 | 计数 |
|---|---|---|---|---|---|
| 0 | Emiliania huxleyi CCMP1516 | 原生生物 | 其他原生生物 | 基因数量 | 38549 |
| 1 | Arabidopsis thaliana | 植物 | 陆生植物 | 基因数量 | 38311 |
| 2 | Glycine max | 植物 | 陆生植物 | 基因数量 | 59847 |
| 3 | Medicago truncatula | 植物 | 陆生生物 | 基因数量 | 37603 |
| 4 | Solanum lycopersicum | 植物 | 陆生植物 | 基因数量 | 31200 |
| ... | ... | ... | ... | ... | ... |
| 16599 | Saccharomyces cerevisiae | 真菌 | 子囊菌 | 蛋白质数量 | <NA> |
| 16600 | Saccharomyces cerevisiae | 真菌 | 子囊菌 | 蛋白质数量 | 298 |
| 16601 | Saccharomyces cerevisiae | 真菌 | 子囊菌 | 蛋白质数量 | <NA> |
| 16602 | Saccharomyces cerevisiae | 真菌 | 子囊菌 | 蛋白质数量 | <NA> |
| 16603 | Saccharomyces cerevisiae | 真菌 | 子囊菌 | 蛋白质数量 | <NA> |

查看输出，我们可以看到发生了什么。不在`id_vars`中的列名（**基因数量**和**蛋白质数量**）被放入一个名为**测量类型**的新列中。而原来这两列中的值被放入一个名为**计数**的新列中。

希望我们可以通过比较原始数据和这个转换后的版本看出，这只是看待相同数据的两种不同方式。我们可以将基因数量和蛋白质数量视为基因组的两个完全独立的属性，就像在原始数据框中那样。或者，我们可以将计数视为测量值，而我们计数的东西（基因或蛋白质）是关于计数的另一条元数据。

将数据整理成这种长格式使得某些事情变得更容易，某些事情变得更难。回想前几章，使用原始形式的数据计算基因与蛋白质的比例非常容易：

```
euk["Number of proteins"] / euk["Number of genes"]
```

```
0        1.000130
1        1.259821
2        1.190018
3        1.115310
4        1.207051
        ...
8297           NaN
8298    1.922581
8299           NaN
8300           NaN
8301           NaN
Length: 8302, dtype: float64
```

现在这要困难得多。然而，我们现在可以制作一些使用原始数据框无法制作的图表，其中我们使用计数类型作为一个类别：

```
# plot_melt.py

sns.catplot(
    data=long_subset.dropna(),
    x="Kingdom",
    y="Count",
    hue="Measurement type",
    kind="box",
)

plt.title(
    "不同界基因组中基因和蛋白质数量的分布"
)
```

这张图表让我们看到了一个规律——植物和动物的蛋白质数量始终多于基因数量，而其他界则不然——如果数据保持原始形式，这个规律会更难发现。

#### 14.3.2 处理多列的表格融合

在实际数据中，我们可能对每一行都有大量测量值，而不仅仅是两个。让我们看一个来自现实世界的示例文件：伦敦每月的总降雨量：

```
london_rain = pd.read_csv("london_rainfall.csv")
london_rain
```

| | Year | January | February | ... | October | November | December |
|---|---|---|---|---|---|---|---|
| 0 | 1960 | 479 | 480 | ... | 1555 | 895 | 566 |
| 1 | 1961 | 644 | 551 | ... | 568 | 525 | 886 |
| 2 | 1962 | 761 | 126 | ... | 376 | 419 | 528 |
| 3 | 1963 | 129 | 66 | ... | 347 | 1190 | 165 |
| 4 | 1964 | 178 | 168 | ... | 292 | 296 | 299 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 55 | 2015 | 634 | 386 | ... | 398 | 482 | 394 |
| 56 | 2016 | 748 | 438 | ... | 216 | 864 | 104 |
| 57 | 2017 | 602 | 382 | ... | 92 | 342 | 812 |
| 58 | 2018 | 574 | 262 | ... | 600 | 684 | 664 |
| 59 | 2019 | 302 | 352 | ... | NaN | NaN | NaN |

这个数据文件与我们之前的日均温度示例形成了有趣的对比。它涵盖了相同的年份，但分辨率较低（每月一个测量值，而非每天一个），并且形式不同。具体来说，数据是宽格式的——每一行呈现了一年的汇总，包含12个独立的测量值。

这种汇总形式使得回答一些关于数据的问题变得容易。例如，计算每年一月和六月降雨量的差异相当直接：

```
london_rain["June"] - london_rain["January"]
```

```
0      -51.0
1     -352.0
2     -700.0
3      354.0
4      923.0
      ...
55    -512.0
56     186.0
57    -138.0
58    -570.0
59     520.0
Length: 60, dtype: float64
```

我们甚至可以将其存储为一个新列：

```
london_rain["January -> June difference"] = (
    london_rain["June"] - london_rain["January"]
)
```

然后进行可视化：

```
# plot_london_rain.py

london_rain["January -> June difference"] = (
    london_rain["June"] - london_rain["January"]
)

sns.distplot(london_rain["January -> June difference"], color="lightblue")
plt.title(
    """Distribution of difference in total rainfall
between January and June in London"""
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_244_0.png)

这让我们得出结论：伦敦六月通常比一月干燥，尽管年际变化很大。

我们可以使用筛选器找出六月比一月干燥的年份：

```
london_rain[london_rain["June"] < london_rain["January"]]
```

| | Year | January | February | ... | November | December | January -> June difference |
|---|---|---|---|---|---|---|---|
| 0 | 1960 | 479 | 480 | ... | 895 | 566 | -51 |
| 1 | 1961 | 644 | 551 | ... | 525 | 886 | -352 |
| 2 | 1962 | 761 | 126 | ... | 419 | 528 | -700 |
| 8 | 1968 | 651 | 253 | ... | 443 | 749 | -102 |
| 9 | 1969 | 717 | 450 | ... | 687 | 461 | -451 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 53 | 2013 | 501 | 328 | ... | 500 | 982 | -385 |
| 54 | 2014 | 1624 | 898 | ... | 1284 | 378 | -1216 |
| 55 | 2015 | 634 | 386 | ... | 482 | 394 | -512 |
| 57 | 2017 | 602 | 382 | ... | 342 | 812 | -138 |
| 58 | 2018 | 574 | 262 | ... | 684 | 664 | -570 |

或者统计该条件为真或假的年份数量：

```
(london_rain["June"] < london_rain["January"]).value_counts()
```

```
True     32
False    28
dtype: int64
```

并得出相同的结论。

然而，有许多明显的可视化难以绘制。在汇总形式的数据中，无法将月份作为类别使用，因此我们无法绘制按月份着色的图表，也无法在分类轴上绘制月份的箱线图。

为了使数据更易于处理，让我们像之前一样使用 `melt` 将数据转换为长格式。对于这个示例，我们想要保留的列只有 **Year**，其他列的名称应放入一个名为 **Month** 的新列中，其他列的值应放入一个名为 **Rainfall (mm)** 的新列中。以下是转换过程——注意我们需要在调用 `melt` **之前**删除之前创建的列：

```
# tidy_rain.py

london_rain = pd.read_csv("london_rainfall.csv")

tidy_rain = london_rain.melt(
    id_vars=["Year"], var_name="Month", value_name="Rainfall (mm)"
)
tidy_rain
```

| | Year | Month | Rainfall (mm) |
|---|---|---|---|
| 0 | 1960 | January | 479 |
| 1 | 1961 | January | 644 |
| 2 | 1962 | January | 761 |
| 3 | 1963 | January | 129 |
| 4 | 1964 | January | 178 |
| ... | ... | ... | ... |
| 715 | 2015 | December | 394 |
| 716 | 2016 | December | 104 |
| 717 | 2017 | December | 812 |
| 718 | 2018 | December | 664 |
| 719 | 2019 | December | NaN |

希望我们所做的操作足够清晰。我们整洁的数据集每行只有一个测量值，以及一个额外的列来告诉我们月份。

现在可以将月份作为类别使用，这让我们回到了熟悉的领域，并允许我们使用 seaborn 进行一些绘图。点图能很好地展示整体情况：

```
# plot_tidy_rain.py

g = sns.catplot(
    data=tidy_rain,
    x="Month",
    y="Rainfall (mm)",
    kind="point",
    aspect=3,
    height=3.5,
)

g.fig.suptitle("Mean total monthly rainfall in London since 1960")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_246_0.png)

顺便说一句，如果我们尝试用折线图绘制相同的图表，我们会注意到有些地方看起来不对：

```
g = sns.relplot(
    data=tidy_rain,
    x="Month",
    y="Rainfall (mm)",
    kind="line",
    aspect=3,
    height=3.5,
)

g.fig.suptitle("Mean total monthly rainfall in London since 1960")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_246_1.png)

折线图中月份的顺序是错误的，尽管在点图中是正确的。这是由于绘制点图的 `catplot` 和绘制折线图的 `relplot` 之间的行为差异造成的。因为 `catplot` 是为分类数据设计的，它会按照数据中出现的顺序来处理类别。然而，`lineplot` 是为连续数据设计的，因此它会在绘图前尝试对 X 轴的值进行排序。字符串的默认排序顺序是字母顺序，因此月份就按此顺序出现。

解决方案是为月份设置一个明确的顺序。我们在前一章已经学习了如何做到这一点：将月份转换为有序类别：

```
# set_month_category.py

from pandas.api.types import CategoricalDtype

months = ["January", "February", "March", "April", "May", "June", "July", "August",
          "September", "October", "November", "December"]

tidy_rain["Month"] = tidy_rain["Month"].astype(
    CategoricalDtype(categories=months, ordered=True)
)
```

现在正确的顺序被强制执行，我们可以再次看到规律：

```
# plot_month_category.py

g = sns.relplot(
    data=tidy_rain,
    x="Month",
    y="Rainfall (mm)",
    kind="line",
    aspect=3,
    height=3.5,
)

g.fig.suptitle("Mean total monthly rainfall in London since 1960")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_247_0.png)

#### 14.3.3 `pivot` 和 `pivot_table`

如果你习惯于在电子表格应用程序或关系数据库中处理数据，那么你可能熟悉使用数据透视表来解决我们上面讨论的那类问题。Pandas 也具有这些功能——请查看 `pivot` 和 `pivot_table` 方法的文档：
https://pandas.pydata.org/pandas-docs/stable/user_guide/reshaping.html#pivot-tables

然而，我们不会在这里讨论它们。Pandas 强大的分组能力，以及拥有层次化索引的能力（我们将在下面讨论）在很大程度上取代了数据透视。在电子表格/数据库中需要数据透视的问题在 pandas 中，通常更好的解决方法是先将数据整理成整洁形式，然后进行聚合，并使用 `unstack` 来重塑数据。

### 14.4 深入了解索引

到目前为止，我们在本书中很大程度上忽略了索引，这可能看起来是一个奇怪的选择，因为每个 Series 和 DataFrame 至少都有一个索引。我们之所以不太关注索引，是因为本书主要关注真实数据集的可视化，而 seaborn 的绘图函数实际上无法利用索引。我们看到的所有可视化示例，在使用从文件创建 DataFrame 时默认的数值索引时，都能完美运行。

我们已经看到一些有用索引的例子，但这些索引主要是由 pandas 本身生成的。例如，如果我们取一个 Series 并调用 `value_counts`：

```
euk["Species"].value_counts()
```

```
Saccharomyces cerevisiae    576
Homo sapiens                210
Pyricularia oryzae          199
Venturia inaequalis          85
Oryza rufipogon              62
...
Silybum marianum              1
Synchytrium endobioticum      1
Orcinus orca                  1
Komagataella populi           1
Rhodotorula toruloides MTCC 457 1
Name: Species, Length: 4936, dtype: Int64
```

该 Series 中的值会自动成为输出的索引。但这是自动发生的——我们不需要做任何特殊操作。对于分组操作产生的更复杂索引也是如此：

```
euk.groupby(["Kingdom", "Assembly status"])["GC%"].median()
```

```
Kingdom  Assembly status
Animals  Chromosome        41.64775
         Complete Genome   35.43170
         Contig            40.90000
         Scaffold          40.20000
Fungi    Chromosome        38.37770
...
Plants   Scaffold          37.60000
Protists Chromosome        29.88860
         Complete Genome   41.58030
         Contig            49.40000
         Scaffold          49.60000
Name: GC%, Length: 20, dtype: float64
```

当我们想对结果进行可视化时，第一步通常是将索引转换为列：

```
euk.groupby(["Kingdom", "Assembly status"])["GC%"].median().reset_index()
```

| Kingdom | Assembly status | GC% |
|---|---|---|
| Animals | Chromosome | 41.6478 |
| Animals | Complete Genome | 35.4317 |
| Animals | Contig | 40.9 |
| Animals | Scaffold | 40.2 |
| Fungi | Chromosome | 38.3777 |
| ... | ... | ... |
| Plants | Scaffold | 37.6 |
| Protists | Chromosome | 29.8886 |
| Protists | Complete Genome | 41.5803 |
| Protists | Contig | 49.4 |
| Protists | Scaffold | 49.6 |

这样我们就可以将数据传递给 seaborn：

```
# plot_median_gc.py

sns.catplot(
    data=euk.groupby(["Kingdom", "Assembly status"])["GC%"]
    .median()
    .reset_index(),
    x="Kingdom",
    y="GC%",
    hue="Assembly status",
    kind="bar",
)
plt.title("Median GC percentage for each kingdom\ngrouped by assembly status")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_249_0.png)

#### 14.4.1 设置新索引

有时，如果有一列可以作为行的自然标签，那么显式地为 DataFrame 设置索引可能很有用。例如，我们可以将物种列设置为真核生物基因组数据集的索引：

```
euk2 = euk.set_index("Species")
euk2
```

| Species | Kingdom | Class | Size (Mb) | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| Emiliania huxleyi CCMP1516 | Protists | Other Protists | 167.676 | ... | 38554 | 2013 | Scaffold |
| Arabidopsis thaliana | Plants | Land Plants | 119.669 | ... | 48265 | 2001 | Chromosome |
| Glycine max | Plants | Land Plants | 979.046 | ... | 71219 | 2010 | Chromosome |
| Medicago truncatula | Plants | Land Plants | 412.924 | ... | 41939 | 2011 | Chromosome |
| Solanum lycopersicum | Plants | Land Plants | 828.349 | ... | 37660 | 2010 | Chromosome |
| ... | ... | ... | ... | ... | ... | ... | ... |
| Saccharomyces cerevisiae | Fungi | Ascomycetes | 3.99392 | ... | <NA> | 2017 | Scaffold |
| Saccharomyces cerevisiae | Fungi | Ascomycetes | 0.586761 | ... | 298 | 1992 | Chromosome |
| Saccharomyces cerevisiae | Fungi | Ascomycetes | 12.0204 | ... | <NA> | 2018 | Chromosome |
| Saccharomyces cerevisiae | Fungi | Ascomycetes | 11.9609 | ... | <NA> | 2018 | Chromosome |
| Saccharomyces cerevisiae | Fungi | Ascomycetes | 11.8207 | ... | <NA> | 2018 | Chromosome |

这有几个小好处。例如，它允许我们使用 `loc` 属性来查找所有具有特定索引值的行：

```
euk2.loc["Arabidopsis thaliana"]
```

| Species | Kingdom | Class | Size (Mb) | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| Arabidopsis thaliana | Plants | Land Plants | 119.669 | ... | 48265 | 2001 | Chromosome |
| Arabidopsis thaliana | Plants | Land Plants | 118.891 | ... | 30837 | 2016 | Chromosome |
| Arabidopsis thaliana | Plants | Land Plants | 119.627 | ... | <NA> | 2019 | Chromosome |
| Arabidopsis thaliana | Plants | Land Plants | 96.5002 | ... | <NA> | 2011 | Scaffold |
| Arabidopsis thaliana | Plants | Land Plants | 98.0662 | ... | <NA> | 2011 | Scaffold |
| ... | ... | ... | ... | ... | ... | ... | ... |
| Arabidopsis thaliana | Plants | Land Plants | 119.167 | ... | <NA> | 2018 | Contig |
| Arabidopsis thaliana | Plants | Land Plants | 119.128 | ... | <NA> | 2018 | Contig |
| Arabidopsis thaliana | Plants | Land Plants | 119.75 | ... | <NA> | 2018 | Contig |
| Arabidopsis thaliana | Plants | Land Plants | 119.503 | ... | <NA> | 2018 | Contig |
| Arabidopsis thaliana | Plants | Land Plants | 93.6545 | ... | 20111 | 2000 | Chromosome |

但这并不比按列筛选少打多少字：

```
euk[euk["Species"] == "Arabidopsis thaliana"]
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | 48265 | 2001 | Chromosome |
| 5028 | Arabidopsis thaliana | Plants | Land Plants | ... | 30837 | 2016 | Chromosome |
| 5030 | Arabidopsis thaliana | Plants | Land Plants | ... | <NA> | 2019 | Chromosome |
| 5699 | Arabidopsis thaliana | Plants | Land Plants | ... | <NA> | 2011 | Scaffold |
| 5700 | Arabidopsis thaliana | Plants | Land Plants | ... | <NA> | 2011 | Scaffold |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 6455 | Arabidopsis thaliana | Plants | Land Plants | ... | <NA> | 2018 | Contig |
| 6458 | Arabidopsis thaliana | Plants | Land Plants | ... | <NA> | 2018 | Contig |
| 6549 | Arabidopsis thaliana | Plants | Land Plants | ... | <NA> | 2018 | Contig |
| 6554 | Arabidopsis thaliana | Plants | Land Plants | ... | <NA> | 2018 | Contig |
| 6626 | Arabidopsis thaliana | Plants | Land Plants | ... | 20111 | 2000 | Chromosome |

而且可以说更不明确，因为我们必须知道索引是什么才能确定我们正在选择什么。并且，将物种设置为索引，在我们需要按其他列进行筛选时，完全没有帮助。

使用索引进行筛选可以提高性能——我们将在后面的章节中讨论这一点。

#### 14.4.2 创建多级索引 Series

我们可以通过简单地将多个列名传递给 `set_index` 来创建自己的多级索引。例如，使用我们的每日温度数据，我们可以将日期和城市列转换为索引，并选择温度列：

```
# weather_index.py

weather = pd.read_csv("weather.csv")
temperatures = (
    weather
    .set_index(["Year", "Month", "Day of month", "City"])
    ["Mean temperature"]
)
temperatures
```

```
Year  Month  Day of month  City
1960  January  1             Berlin  6.4
                          2             Berlin  8.1
                          3             Berlin  5.4
                          4             Berlin  3.9
                          5             Berlin  6.0
                          ...
2018  October  27            London  4.9
                          28            London  7.4
                          29            London  5.8
                          30            London  6.6
                          31            London  7.0
Name: Mean temperature, Length: 63716, dtype: float64
```

这给了我们一个具有四个索引的 Series。当我们有多个索引时，引用单行时必须为 `loc` 提供每个级别的值。因此，要找到 1972 年 9 月 7 日伦敦的平均温度，我们会传递：

```
temperatures.loc[1972, "September", 7, "London"]
```

```
13.8
```

对于这样的索引，我们可以做一些有趣的技巧。如果我们的选择中缺少任何级别，那么我们将获得所有值。因此，这将给我们该日期所有三个城市的平均温度：

```
temperatures.loc[1972, "September", 7]
```

```
City
Berlin      19.2
Edinburgh   12.4
London      13.8
Name: Mean temperature, dtype: float64
```

而这将给我们 1972 年的所有测量值：

```
temperatures.loc[1972]
```

| 月份 | 月份中的日期 | 城市 | |
|---|---|---|---|
| 一月 | 1 | 柏林 | 1.2 |
| | 2 | 柏林 | 0.2 |
| | 3 | 柏林 | 1.2 |
| | 4 | 柏林 | 2.3 |
| | 5 | 柏林 | 0.4 |
| | ... | | |
| 十二月 | 27 | 伦敦 | 8.6 |
| | 28 | 伦敦 | 9.4 |
| | 29 | 伦敦 | 7.7 |
| | 30 | 伦敦 | 2.2 |
| | 31 | 伦敦 | 0.1 |
| Name: Mean temperature, Length: 1098, dtype: float64 | | | |

然而，如果我们只想获取柏林的所有测量值，我们不能这样做：

```python
temperatures.loc["Berlin"]
```

因为城市不是第一个索引。我们需要为其他索引级别显式地放入占位符：

```python
temperatures.loc[:, :, :, "Berlin"]
```

| 年份 | 月份 | 月份中的日期 | |
|---|---|---|---|
| 1960 | 一月 | 1 | 6.4 |
| | | 2 | 8.1 |
| | | 3 | 5.4 |
| | | 4 | 3.9 |
| | | 5 | 6.0 |
| | | ... | |
| 2018 | 十月 | 27 | 7.9 |
| | | 28 | 6.1 |
| | | 29 | 4.6 |
| | | 30 | 13.3 |
| | | 31 | 9.0 |
| Name: Mean temperature, Length: 21489, dtype: float64 | | | |

这个看起来很奇怪的语法 `:` 是 Python 中用于切片的语法，表示从可迭代对象的开头到结尾。你可能已经在常规 Python 中使用过这种切片语法来获取子字符串：

```python
s = "abcdefghijklm"

# 只获取第4到第8个字符
s[4:8]
```

```python
'efgh'
```

如果我们省略数字，只留下冒号，我们就得到了一个包含整个字符串的切片：

```python
s[:]
```

```python
'abcdefghijklm'
```

这虽然不太常用，但你能理解其含义——它只是意味着“给我我们正在查看的值的整个范围”。因此，在我们的温度示例中，我们可以用它来表示“给我所有的年份”，并将其与其他列中的特定值组合：

```python
temperatures.loc[:, "July", 18, "Berlin"]
```

```
Year
1960    19.2
1961    14.8
1962    16.3
1963    22.6
1964    24.0
...
2014    24.3
2015    23.1
2016    19.1
2017    19.1
2018    23.2
Name: Mean temperature, Length: 59, dtype: float64
```

就像处理字符串一样，我们也可以使用这种切片语法来获取两个限制值之间的值。我们必须先按索引对数据框进行排序：

```python
temperatures.sort_index(inplace=True)
```

然后我们可以在 `loc` 中使用切片。例如，这将为我们提供1978年至1982年间每年7月18日柏林的温度：

```python
temperatures.loc[1978:1982, "July", 18, "Berlin"]
```

```
Year  Month  Day of month  City
1978  July   18            Berlin    17.3
1979  July   18            Berlin    19.4
1980  July   18            Berlin    14.6
1981  July   18            Berlin    14.2
1982  July   18            Berlin    19.6
Name: Mean temperature, dtype: float64
```

注意常规 Python 和 pandas 之间的一个区别：pandas 的索引切片在**两端**都是包含的，而不仅仅是起始端。我们甚至可以使用扩展切片来跳过值；这是相同的切片，但步长为2，跳过奇数年份：

```python
temperatures.loc[1978:1982:2, "July", 18, "Berlin"]
```

```
Year  Month  Day of month  City
1978  July   18            Berlin    17.3
1980  July   18            Berlin    14.6
1982  July   18            Berlin    19.6
Name: Mean temperature, dtype: float64
```

当我们尝试对月份进行切片时会发生什么？让我们尝试获取1996年夏季每个月第一天爱丁堡的平均温度。为了挑战苏格兰的气候，我们将夏季定义为从五月到九月：

```python
temperatures.loc[1996, "May":"September", 1, "Edinburgh"]
```

```
Year  Month        Day of month  City
1996  May      1            Edinburgh    4.3
      November 1            Edinburgh   11.8
      October  1            Edinburgh    9.6
      September 1           Edinburgh   14.0
Name: Mean temperature, dtype: float64
```

这是那种麻烦的情况之一，输出乍一看似乎足够合理，以至于我们假设表达式已经起作用并继续前进。然而，仔细看看月份：我们实际选择的是所有在字母顺序上介于五月和九月之间的月份，而不是按时间顺序。我们在本章前面尝试绘制月降雨量折线图时遇到了同样的问题：pandas 将这些月份视为字符串，因此按字母顺序排序。解决方法是将月份设为有序类别：

```python
# set_month_order.py

from pandas.api.types import CategoricalDtype

months = ["January", "February", "March", "April", "May", "June", "July", "August",
          "September", "October", "November", "December"]

weather["Month"] = weather["Month"].astype(
    CategoricalDtype(categories=months, ordered=True)
)
```

然后重建多索引序列：

```python
temperatures = weather.set_index(["Year", "Month", "Day of month", "City"])[
    "Mean temperature"
].sort_index()
```

现在切片按预期工作：

```python
temperatures.loc[1996, "May":"September", 1, "Edinburgh"]
```

```
Year Month Day of month City
1996 May 1 Edinburgh 4.3
June 1 Edinburgh 11.2
July 1 Edinburgh 13.3
August 1 Edinburgh 14.6
September 1 Edinburgh 14.0
Name: Mean temperature, dtype: float64
```

当然，我们本可以使用更冗长的语法在原始数据框上使用常规过滤器完成所有这些操作。注意，因为我们已经将月份设为有序类别，所以我们可以使用 `between` 来获取我们想要的月份：

```python
weather[
    (weather["Year"] == 1996)
    & (weather["Month"].between("May", "September"))
    & (weather["Day of month"] == 1)
    & (weather["City"] == "Edinburgh")
]
```

```
City Year Month Day of year Day of month Mean temperature
34742 Edinburgh 1996 May 122 1 4.3
34773 Edinburgh 1996 June 153 1 11.2
34803 Edinburgh 1996 July 183 1 13.3
34834 Edinburgh 1996 August 214 1 14.6
34865 Edinburgh 1996 September 245 1 14.0
```

在这个示例数据集中，我们使用了单独的年、月、日列，以使示例更容易理解。如果我们有真实的时间序列数据，那么使用 datetime 数据类型可能是个好主意，这将允许我们将这些列合并为一个代表时间点的列。本书最后一章简要演示了这种技术。

## 15 矩阵图和热力图

在本章中，我们将探讨一种不属于我们已经见过的任何类别的可视化类型——热力图。热力图在我们的数据可视化领域中占据着独特的地位，因为它们是唯一一种两个轴都是分类轴的图表。之前我们见过有两个数值轴（直方图和散点图）和一个数值轴（各种分类图——蜂群图、箱线图、条形图等）的图表。对于热力图，其思想是在两个轴上都放置类别，并使用颜色来表示数值变量。由于我们识别颜色细微差异的能力不如识别位置细微差异的能力，热力图往往擅长展示非常宽泛、高层次的模式。在单个轴上显示两个类别的能力通常允许比其他图表提供更简洁的数据摘要。

我们之所以等这么久才介绍热力图，是因为与其他图表类型相比，它们更需要我们理解许多不同的技术才能有效使用。首先，我们传递给 seaborn 的 `heatmap` 函数的数据必须是宽格式或汇总格式，这与需要长格式数据的其他图表类型不同。其次，我们在热力图上显示的类别通常是通过分箱创建的。最后，热力图完全依赖颜色来显示数值数据。既然我们已经讨论了宽格式数据、分箱和颜色的使用，我们就可以探索热力图的使用，并了解它们适用于哪种类型的数据。

### 15.1 显示汇总表

在上一章中，我们看到了如何通过将 `groupby` 与聚合和 `unstack` 结合使用来创建灵活的汇总表。例如，让我们按界和组装状态计算基因组的平均GC百分比：

```python
summary = euk.groupby(["Kingdom", "Assembly status"])["GC%"].mean().unstack()
summary
```

| Assembly status Kingdom | Chromosome | Complete Genome | Contig | Scaffold |
| :--- | :--- | :--- | :--- | :--- |
| Animals | 41.053529 | 35.431700 | 40.267332 | 38.500344 |
| Fungi | 39.697680 | 46.113632 | 46.895987 | 46.828819 |
| Other | 43.155433 | 55.017100 | 46.795575 | 47.490608 |
| Plants | 39.541181 | 62.132700 | 42.837814 | 39.933651 |
| Protists | 34.947549 | 40.290271 | 44.385549 | 44.670750 |

注意，索引和列名现在都有标签（分别是 `Kingdom` 和 `Assembly status`）。Pandas 只是使用了我们在 `groupby` 中使用的原始数据框的列名。

至少，绘制热力图我们需要做的就是将此汇总表传递给 seaborn 的 `heatmap` 函数：

```python
# heatmap.py

summary = euk.groupby(["Kingdom", "Assembly status"])["GC%"].mean().unstack()

sns.heatmap(summary)
plt.title(
    "Mean GC% for genomes belonging to each kingdom\nin each assembly status"
)
```

默认样式对于热图来说不如其他图表类型那样精致，但图表本身足够易于解读：处于完整状态的植物和“其他”基因组具有高GC含量，而完整的动物和染色体原生生物基因组则具有低GC含量。

让我们看几个变体。要设置图表的尺寸和形状，我们需要调用`plt.figure`并传入`figsize`参数，指定水平和垂直尺寸。我们可以通过设置`cmap`参数来选择颜色映射——颜色章节中提到的任何顺序调色板都很合适。我们还可以使用`vmin`和`vmax`参数设置颜色刻度的范围——这相当于在散点图中设置坐标轴限制。由于GC%是百分比，让我们将颜色刻度设置在0到100之间。我们还将通过设置`annot=True`在每个单元格上标注实际值：

```
# styled_heatmap.py

summary = euk.groupby(["Kingdom", "Assembly status"])["GC%"].mean().unstack()

plt.figure(figsize=(3, 3))
sns.heatmap(summary, cmap="Blues", vmin=0, vmax=100, annot=True)
plt.title(
    "Mean GC% for genomes \nbelonging to each kingdom\nin each assembly status"
)
```

这些更改使我们得到了一个外观截然不同的图表。将颜色刻度设置为0到100很好地说明了需要做出的权衡；它清楚地表明大多数平均值都处于刻度的中间位置，但代价是使得单元格之间的差异更难看清。在单元格上标注实际值在一定程度上抵消了这一点。

请注意，这个新颜色映射的模式与默认的相反：在这个版本中，更深、更饱和的颜色意味着更高的值。

### 15.2 显示复杂摘要

让我们尝试一个更复杂的例子。我们将制作一个摘要表，显示每个纲每年测序的总兆碱基数。这将给我们更多的单元格，以及一些缺失数据。对于这个摘要，我们将在展开之前将我们的序列除以1000以转换为千兆碱基：

```
# mb_summary.py

mb_per_year = (
    euk.groupby(["Class", "Publication year"])["Size (Mb)"]
    .sum()
    .apply(lambda x: x / 1000)  # divide each sum by 1000 to get Gb
    .unstack()
)
mb_per_year
```

| Publication year | 1992 | 1998 | 1999 | ... | 2017 | 2018 | 2019 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Class** | | | | | | | |
| Amphibians | NaN | NaN | NaN | ... | 6.25035 | 34.9482 | NaN |
| Apicomplexans | NaN | 0.0233269 | NaN | ... | 0.590813 | 2.13286 | 0.618504 |
| Ascomycetes | 0.000586761 | NaN | 0.0121571 | ... | 14.9888 | 36.8003 | 7.26618 |
| Basidiomycetes | NaN | NaN | NaN | ... | 3.68506 | 11.8585 | 1.04647 |
| Birds | NaN | NaN | NaN | ... | 27.9578 | 62.9177 | 7.20372 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| Other Fungi | NaN | NaN | NaN | ... | 1.5622 | 2.70493 | 0.435296 |
| Other Plants | NaN | NaN | NaN | ... | NaN | 1.89711 | NaN |
| Other Protists | NaN | NaN | NaN | ... | 3.93469 | 4.99576 | 1.24802 |
| Reptiles | NaN | NaN | NaN | ... | NaN | 30.4156 | 6.41208 |
| Roundworms | NaN | NaN | NaN | ... | 3.7189 | 8.1105 | 1.07096 |

请注意，这里的聚合函数不是`mean`而是`sum`——我们想要将所有大小相加，而不是求平均值。因为我们的列比行多，我们将制作一个更宽的热图。我们还将使用`linewidths`参数在单元格之间添加一些间距，并使用`cbar_kws`参数设置颜色条的样式。就像我们在样式章节中看到的，当我们需要向底层的matplotlib函数传递参数时，我们使用一个键/值对的字典——在这种情况下，我们将稍微缩小颜色条，并给它一个标签。

```
# mb_summary_heatmap.py

plt.figure(figsize=(15, 5))
sns.heatmap(
    mb_per_year,
    cmap="GnBu",
    cbar_kws={"shrink": 0.5, "label": "Gb sequenced"},
    linewidths=1,
)
plt.title("Gigabases of genome sequence published for each class in each year")
```

在这个图中，我们有了新的东西：缺失数据，默认情况下不会着色。这是一个有用的特性，因为它使我们能够区分某个纲在哪些年份没有测序基因组，以及在哪些年份测序了非常少量的数据。这个图表很好地说明了热图的用例：我们无法确切知道哺乳动物在2019年的值是多少，但我们可以看到它是图表中最高的（并且哺乳动物和植物行的值总体上最高）。

如果我们想填充缺失数据，我们可以在摘要表中通过调用`fillna`并传入默认值作为参数来实现。对于这些数据，如果特定的年份/纲组合缺失，则意味着没有发布基因组，因此正确的默认值是零：

```
# filled_summary.py

mb_per_year = (
    euk.groupby(["Class", "Publication year"])["Size (Mb)"]
    .sum()
    .apply(lambda x: x / 1000)
    .unstack()
    .fillna(0)
)
mb_per_year
```

| Publication year | 1992 | 1998 | 1999 | ... | 2017 | 2018 | 2019 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Class** | | | | | | | |
| Amphibians | 0 | 0 | 0 | ... | 6.25035 | 34.9482 | 0 |
| Apicomplexans | 0 | 0.0233269 | 0 | ... | 0.590813 | 2.13286 | 0.618504 |
| Ascomycetes | 0.000586761 | 0 | 0.0121571 | ... | 14.9888 | 36.8003 | 7.26618 |
| Basidiomycetes | 0 | 0 | 0 | ... | 3.68506 | 11.8585 | 1.04647 |
| Birds | 0 | 0 | 0 | ... | 27.9578 | 62.9177 | 7.20372 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| Other Fungi | 0 | 0 | 0 | ... | 1.5622 | 2.70493 | 0.435296 |
| Other Plants | 0 | 0 | 0 | ... | 0 | 1.89711 | 0 |
| Other Protists | 0 | 0 | 0 | ... | 3.93469 | 4.99576 | 1.24802 |
| Reptiles | 0 | 0 | 0 | ... | 0 | 30.4156 | 6.41208 |
| Roundworms | 0 | 0 | 0 | ... | 3.7189 | 8.1105 | 1.07096 |

这将给我们这个图表：

```
# filled_summary_heatmap.py

plt.figure(figsize=(15, 5))
sns.heatmap(
    mb_per_year,
    cmap="GnBu",
    cbar_kws={"shrink": 0.5, "label": "Gb sequenced"},
    linewidths=1,
)
plt.title("Gigabases of genome sequence published for each class in each year")
```

请注意与前一个图表的区别：这里我们得到了一个一致的浅绿色背景。

### 15.3 具有许多类别的热图

我们上面的例子在每个轴上都有相对较少的类别。当我们看到一个特别亮或暗的单元格时，我们可以稍微费点力气查看轴标签来确定它属于哪个类别。

让我们看看当我们尝试显示更多数据时会发生什么。为此，我们将转向我们的日平均温度数据集：

```
weather
```

| | City | Year | Month | Day of year | Day of month | Mean temperature |
|---|---|---|---|---|---|---|
| 0 | Berlin | 1960 | January | 1 | 1 | 6.4 |
| 1 | Berlin | 1960 | January | 2 | 2 | 8.1 |
| 2 | Berlin | 1960 | January | 3 | 3 | 5.4 |
| 3 | Berlin | 1960 | January | 4 | 4 | 3.9 |
| 4 | Berlin | 1960 | January | 5 | 5 | 6 |
| ... | ... | ... | ... | ... | ... | ... |
| 63711 | London | 2018 | October | 300 | 27 | 4.9 |
| 63712 | London | 2018 | October | 301 | 28 | 7.4 |
| 63713 | London | 2018 | October | 302 | 29 | 5.8 |
| 63714 | London | 2018 | October | 303 | 30 | 6.6 |
| 63715 | London | 2018 | October | 304 | 31 | 7 |

我们将首先尝试可视化单个城市的完整天气数据。我们将筛选出柏林的行，然后通过将年份作为索引、一年中的天数作为列名来构建摘要表：

```
# berlin_summary.py

berlin_summary = (
    weather[weather["City"] == "Berlin"]
    .groupby(["Year", "Day of year"])["Mean temperature"]
    .first()
    .unstack()
)
berlin_summary
```

| Day of year | 1 | 2 | 3 | ... | 364 | 365 | 366 |
|---|---|---|---|---|---|---|---|
| Year | | | | | | | |
| 1960 | 6.4 | 8.1 | 5.4 | ... | 1.2 | 0.2 | -0.3 |
| 1961 | 1.5 | 0.4 | 3.5 | ... | 1.2 | 2.7 | NaN |
| 1962 | 2.1 | -1.6 | 0 | ... | -6.1 | -7.4 | NaN |
| 1963 | -12.7 | -10.5 | -7.4 | ... | 2.7 | -0.4 | NaN |
| 1964 | 2.5 | 4 | 1 | ... | -3 | -1.4 | 7 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 2014 | 1.1 | 3.9 | 6.5 | ... | -1.6 | 3.1 | NaN |
| 2015 | 3.9 | 5.4 | 4.8 | ... | 0.7 | 0.2 | NaN |
| 2016 | 1.6 | -3.6 | -9.8 | ... | 4.1 | 0.3 | 0.8 |
| 2017 | 2.3 | 1 | 2.7 | ... | 2.7 | 9.5 | NaN |
| 2018 | 8.5 | 4.6 | 5.1 | ... | NaN | NaN | NaN |

请注意，对于聚合，我们可以使用`first`而不是`mean`，因为我们知道对于每一天我们只有一个测量值，所以我们可以指示pandas简单地取第一个值。数据中一个有趣的模式是闰年——第366天在非闰年缺失。而2018年的数据在年末部分缺失，因为该数据集在那一年中途结束。

为了绘制数据，我们将把摘要表传递给`heatmap`，设置一个较大的尺寸，并选择一个符合温度主题的颜色调色板：

#### 15.3.1 使用热力图的发散色板

当我们的数据存在一个自然的中心点时，我们通常可以很好地利用发散色板为数据增添更多背景信息。以温度为例，我们可能会选择冰点——在我们的数据集中以摄氏度测量——作为中心点。如果我们选择一个发散色板并设置 `center` 参数，就会得到这样的数据视图：

```python
# diverging_heatmap.py

plt.figure(figsize=(15, 5))

sns.heatmap(
    berlin_summary, cmap="RdBu_r", center=0  # reversed so that red is highest
)

plt.title("A literal heatmap: mean daily temperature in Berlin since 1960")
```

现在我们可以快速找出日均温度低于冰点的区域。在这张图中，颜色承担了两项任务：单元格是红色还是蓝色告诉我们当天的平均温度是高于还是低于冰点，而颜色的强度则告诉我们它距离冰点有多远。

每当我们试图展示差异时，发散色板都很有用。例如，假设我们对爱丁堡和伦敦之间的日温差感兴趣。计算这个差异最简单的方法是创建一个汇总表，将每个城市放在不同的列中：

```python
# city_summary.py
city_summary = (
    weather.groupby(["Year", "Day of year", "City"])["Mean temperature"]
    .first()
    .unstack()
)
city_summary
```

| City | Berlin | Edinburgh | London |
| :--- | :--- | :--- | :--- |
| (1960, 1) | 6.4 | 6.4 | 10.6 |
| (1960, 2) | 8.1 | 1.4 | 6.1 |
| (1960, 3) | 5.4 | 3.9 | 8.4 |
| (1960, 4) | 3.9 | 3.6 | 9.4 |
| (1960, 5) | 6 | 4.2 | 8.9 |
| ... | ... | ... | ... |
| (2018, 300) | 7.9 | NaN | 4.9 |
| (2018, 301) | 6.1 | NaN | 7.4 |
| (2018, 302) | 4.6 | NaN | 5.8 |
| (2018, 303) | 13.3 | NaN | 6.6 |
| (2018, 304) | 9 | NaN | 7 |

现在我们可以通过简单地减去相关列来计算差异，利用序列对象能够进行广播计算的能力：

```python
difference = city_summary["London"] - city_summary["Edinburgh"]
difference
```

```
Year  Day of year
1960  1            4.2
      2            4.7
      3            4.5
      4            5.8
      5            4.7
      ...
2018  300          NaN
      301          NaN
      302          NaN
      303          NaN
      304          NaN
Length: 21489, dtype: float64
```

最后，我们可以通过再次调用 `unstack` 将其转换为我们想要的汇总表：

```python
difference.unstack()
```

| Day of year | 1 | 2 | 3 | ... | 364 | 365 | 366 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Year** | | | | | | | |
| 1960 | 4.2 | 4.7 | 4.5 | ... | 1 | 1.6 | 0.8 |
| 1961 | -0.1 | -0.8 | 0 | ... | 6.5 | 3.8 | NaN |
| 1962 | -5.9 | -4.5 | -1.2 | ... | -0.6 | -0.9 | NaN |
| 1963 | -2.3 | -2.1 | -2.5 | ... | -3 | -0.8 | NaN |
| 1964 | -1.4 | -3.9 | -5.1 | ... | 0.3 | 0.9 | 3.6 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 2014 | 2.8 | 3.1 | 2.9 | ... | -3.5 | -4 | NaN |
| 2015 | -4.1 | 3.5 | 1.1 | ... | 0.3 | 5.8 | NaN |
| 2016 | 0.8 | 1.8 | -0.5 | ... | -5.8 | -8.1 | -6.6 |
| 2017 | NaN | NaN | NaN | ... | NaN | NaN | NaN |
| 2018 | NaN | NaN | NaN | ... | NaN | NaN | NaN |

我们现在得到了一个与之前形状相同的汇总表，但每个单元格代表的是温度差异而非绝对温度。使用普通的顺序色板绘图会得到一个非常漂亮的图形，但很难分辨出哪些日子伦敦比爱丁堡更暖或更冷：

```python
# difference_heatmap.py

plt.figure(figsize=(15, 5))

sns.heatmap(difference.unstack(), cmap="GnBu", center=0)

plt.title("Difference in daily mean temperature between London and Edinburgh")
```

然而，使用发散色板的同一图表：

```python
# diverging_difference.py

plt.figure(figsize=(15, 5))

sns.heatmap(difference.unstack(), cmap="RdBu_r", center=0)

plt.title("Difference in daily mean temperature between London and Edinburgh")
```

则更容易看清。图表中红色远多于蓝色，告诉我们伦敦通常比爱丁堡更温暖（这并不奇怪，因为它在南方约300英里处）。然而，我们也可以看到一些蓝色区域（代表伦敦比爱丁堡更冷的日子），并且它们几乎都出现在冬季。有趣的是，我们还能看到一些缺失数据的区域（例如，查看2006年初附近），代表我们没有其中一个城市测量数据的日子。

在我们最后查看温度数据时，我们将取一个10年的时间跨度，并尝试可视化所有三个城市的温度。为了构建我们的汇总表，我们首先需要按年份筛选，然后在分组中包含城市：

```python
# daily_summary.py

ten_years = (
    weather[weather["Year"].between(1980, 1990)]
    .groupby(["City", "Day of year", "Year"])["Mean temperature"]
    .first()
    .unstack()
    .unstack()
)
ten_years
```

| City | (1980, 1) | (1980, 2) | (1980, 3) | ... | (1990, 364) | (1990, 365) | (1990, 366) |
|---|---|---|---|---|---|---|---|
| Berlin | 0.8 | -0.5 | -3.5 | ... | 5.8 | 3.4 | NaN |
| Edinburgh | -2.0 | -2.1 | 2.0 | ... | 2.2 | 3.3 | NaN |
| London | -1.8 | -1.8 | 2.6 | ... | 6.3 | 6.8 | NaN |

对于这个汇总，我们需要年份和日期都在列中，因此我们需要调用 `unstack` 两次。这给了我们一个非常宽的格式表，只有三行，但有超过四千列！绘制热力图会产生一个相应宽度的图形：

```python
# daily_summary_plot.py

plt.figure(figsize=(15, 2))

sns.heatmap(ten_years, cmap="hot")

plt.title("Mean daily temperature in three cities between 1980 and 1990")
```

这是一个热力图轴非常不平衡的例子。水平轴上有超过四千天，不可能看到单个日温度。然而，我们确实得到了一个非常好的周期性季节模式概览，并且可以找出一些年份——1984年、1985年和1986年——柏林在冬季有极其寒冷的时期。
注意，鉴于其复杂性，seaborn在标记水平轴方面做得相当好。它自动构建由年份和日期组成的标签，并弄清楚在我们要求的图形尺寸中能容纳多少标签。

### 15.4 汇总表、分箱和热力图

在前面的章节中，我们研究了数据分箱的过程——将连续值转换为一组类别。这样做的一个主要原因是，我们有更多可视化分类数据的选项。这一点在查看热力图时尤为明显。
例如，让我们可视化不同生物界中GC%的分布。我们已经在关于绘制分布的章节中研究过这个特定问题：

plt.figure(figsize=(8, 4))

# 对于每个独特的界...
for kingdom in euk["Kingdom"].unique():

    # ...选择该界的所有行...
    one_kingdom = euk[euk["Kingdom"] == kingdom]

    # ...并绘制GC值
    sns.distplot(one_kingdom["GC%"].dropna(), hist=False, label=kingdom)

plt.title(
    "不同界基因组的GC百分比分布\n"
)

![](img/60e99b1546ef4b03aa6b756179ce8661_266_0.png)

同样，在分类变量绘图章节中：

```python
sns.catplot(data=euk, x="Kingdom", y="GC%", kind="violin")

plt.title(
    "不同界基因组的GC百分比分布\n"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_267_0.png)

在上述两种情况下，GC%轴都是连续的。让我们看看如果使用`pd.cut`按GC%对基因组进行分箱会发生什么：

```python
pd.cut(euk["GC%"], bins=range(0, 100, 5))
```

```
0          (60, 65]
1          (35, 40]
2          (35, 40]
3          (30, 35]
4          (35, 40]
          ...     
8297       (35, 40]
8298       (35, 40]
8299       (35, 40]
8300       (35, 40]
8301       (35, 40]
Name: GC%, Length: 8302, dtype: category
Categories (19, interval[int64]): [(0, 5] < (5, 10] < (10, 15] < (15, 20] ... (75, 80] < (80, 85] < (85, 90] < (90, 95]]
```

`pd.cut`的输出是一系列类别，我们可以直接将其传入`groupby`，然后以通常的方式制作汇总表。

```python
# gc_counts_summary.py

summary = (
    euk.groupby(
        [
            "Kingdom",
            pd.cut(euk["GC%"], bins=range(0, 100, 5), labels=range(5, 100, 5)),
        ]
    )
    .size()
    .unstack()
)
summary
```

| GC% | 5 | 10 | 15 | ... | 85 | 90 | 95 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Kingdom** | | | | | | | |
| Animals | 0 | 0 | 1 | ... | 0 | 0 | 0 |
| Fungi | 0 | 0 | 0 | ... | 0 | 0 | 0 |
| Other | 0 | 0 | 0 | ... | 0 | 0 | 0 |
| Plants | 1 | 0 | 1 | ... | 0 | 0 | 0 |
| Protists | 0 | 0 | 0 | ... | 0 | 0 | 0 |

此时，我们有了一个适合`heatmap`函数的输入：

```python
# gc_counts_heatmap.py

plt.figure(figsize=(15, 5))

sns.heatmap(summary, cmap="PuRd", annot=True)

plt.title("每个界在各GC范围内的基因组数量")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_268_0.png)

由于单元格的绝对数量较少，我们有足够的空间在每个单元格上标注实际值。注意，seaborn默认显示数字的方式是使用科学计数法。这可能不太方便阅读，因此我们可以通过提供格式化字符串来强制使用特定格式：

```python
# annotated_heatmap.py

plt.figure(figsize=(15, 5))

sns.heatmap(summary, cmap="PuRd", annot=True, fmt=".0f")

plt.title("每个界在各GC范围内的基因组数量")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_269_0.png)

上面的神奇字符串`.0f`意味着我们希望将每个值显示为零位小数的浮点数。

分箱的一个优点是，它为我们提供了一种非常方便的方式来控制类别的粒度。在上面的例子中，我们使用`range`创建了一个包含20个分箱边界的列表，从而得到19个分箱。通过更改`range`的参数，我们可以快速调整分箱的数量以及最高和最低值：

```python
# more_bins.py

my_bins = range(12, 75, 2)
my_labels = range(14, 75, 2)

summary = (
    euk.groupby(
        ["Kingdom", pd.cut(euk["GC%"], bins=my_bins, labels=my_labels)]
    )
    .size()
    .unstack()
)

plt.figure(figsize=(15, 5))
sns.heatmap(summary, cmap="PuRd", square=True)
plt.title("每个界在各GC范围内的基因组数量")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_270_0.png)

使用热图查看不平衡类别中的分布时，一个常见问题是很难看到最小类别中的差异，因为这些值都接近颜色刻度的底部。我们在上面就看到了这个确切的问题：很难看到原生生物的值分布，因为与其他组相比，原生生物基因组非常少。

解决方案通常是某种形式的归一化。我们需要的是与之前在分组章节中看到的相同类型的归一化：如果我们将每个值除以该行的总数，那么我们将得到比例而不是绝对数字。最简单的方法是使用`apply`函数对每一行运行我们的归一化代码。因为我们想按行而不是按列进行归一化，所以我们需要传递`axis=1`。并且由于我们有缺失数据，我们需要先调用`fillna`：

```python
summary.fillna(0).apply(lambda x: x / sum(x), axis=1)
```

| GC% | 14 | 16 | 18 | ... | 70 | 72 | 74 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Kingdom** | | | | | | | |
| Animals | 0.000493 | 0.000493 | 0.000986 | ... | 0.00000 | 0.000000 | 0.000000 |
| Fungi | 0.000000 | 0.000000 | 0.000464 | ... | 0.00000 | 0.000000 | 0.000000 |
| Other | 0.000000 | 0.000000 | 0.000000 | ... | 0.00000 | 0.000000 | 0.000000 |
| Plants | 0.001205 | 0.000000 | 0.000000 | ... | 0.00241 | 0.001205 | 0.001205 |
| Protists | 0.000000 | 0.001431 | 0.002861 | ... | 0.00000 | 0.000000 | 0.000000 |

现在当我们绘制热图时，每一行的值总和为1。另一种理解方式是，每一行具有相同总量的颜色，因此更容易比较分布：

```python
# normalized_heatmap.py

plt.figure(figsize=(20, 5))

sns.heatmap(
    summary.fillna(0).apply(lambda x: x / sum(x), axis=1),
    cmap="PuRd",
    square=True,
)

plt.title("每个界在各GC范围内的基因组比例")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_271_0.png)

这张图很好地展示了，例如，真菌基因组中GC%的双峰分布。

我们已经看了很多涉及数量的例子，但请记住，我们可以制作汇总表来聚合组的任何属性。例如，对代码稍作修改，我们可以制作一个汇总表，显示落入每个分箱的基因组的基因数量中位数：

```python
# median_summary.py

my_bins = range(12, 75, 2)
my_labels = range(14, 75, 2)

genes_summary = (
    euk.groupby(
        ["Kingdom", pd.cut(euk["GC%"], bins=my_bins, labels=my_labels)]
    )["Number of genes"]
    .median()
    .unstack()
)
genes_summary
```

| GC% | 14 | 16 | 18 | ... | 70 | 72 | 74 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Kingdom** | | | | | | | |
| Animals | NaN | NaN | NaN | ... | NaN | NaN | NaN |
| Fungi | NaN | NaN | 13083.0 | ... | NaN | NaN | NaN |
| Other | NaN | NaN | NaN | ... | NaN | NaN | NaN |
| Plants | NaN | NaN | NaN | ... | 13428.0 | NaN | NaN |
| Protists | NaN | 16426.0 | 6667.0 | ... | NaN | NaN | NaN |

并绘制相应的热图：

```python
# median_heatmap.py

plt.figure(figsize=(15, 5))

sns.heatmap(genes_summary, cmap="YlOrBr", square=True)

plt.title("每个界在各GC范围内的基因组基因数量中位数")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_272_0.png)

像之前一样，我们可能会遇到比较范围差异很大的值的问题：真菌的平均基因数量远少于植物。在这种情况下，通过将每一行除以其平均值而不是总和来进行归一化可能更有意义。这将给我们一组值，其中1表示与平均值相同，因此使用发散色图并将中心设置为1可能会有所帮助：

```python
# divergence_from_mean_heatmap.py

plt.figure(figsize=(15, 5))

sns.heatmap(
    genes_summary.apply(lambda x: x / x.mean(), axis=1),
    cmap="PuOr",
    square=True,
    center=1,
)

plt.title("每个界在各GC范围内的基因组基因数量（归一化）")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_272_1.png)

这张图需要相当多的解读，因为我们看到的是经过高度处理的数据视图。白色单元格意味着该分箱中的基因组的基因数量大约是整个界的平均水平。紫色表示基因数量多于平均值，橙色表示少于平均值。

考虑到这一点，我们可以相当清晰地找出一些有趣的模式。对于植物，存在严格的划分：GC含量高于50%的基因组的基因数量低于平均水平。对于动物，模式则相反，较高的GC含量与高于平均水平的基因数量相关。

解读像上图这样的图表，一个复杂之处在于我们无法知道每个数值基于多少个样本。如果真菌基因组中GC含量约28%的高基因数量仅基于单个基因组，那么我们赋予它的重要性可能就低于它基于多个基因组中位数的情况。

为了在图上标示这一点，我们必须首先制作一个与摘要表结构相同的表格，其中包含每个区间内的基因组数量。幸运的是，我们已经有了这样一个表格——它就是我们之前热图所基于的摘要表：

```python
# count_summary.py

my_bins = range(12, 75, 2)
my_labels = range(14, 75, 2)

count_summary = (
    euk
    .groupby([
        "Kingdom",
        pd.cut(euk["GC%"], bins=my_bins, labels=my_labels)
    ])
    .size()
    .unstack()
)
count_summary
```

| GC% | 14 | 16 | 18 | ... | 70 | 72 | 74 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Kingdom** | | | | | | | |
| Animals | 1 | 1 | 2 | ... | 0 | 0 | 0 |
| Fungi | 0 | 0 | 2 | ... | 0 | 0 | 0 |
| Other | 0 | 0 | 0 | ... | 0 | 0 | 0 |
| Plants | 1 | 0 | 0 | ... | 2 | 1 | 1 |
| Protists | 0 | 1 | 2 | ... | 0 | 0 | 0 |

如果我们把这个表格作为`annot`参数的值传递，那么seaborn就会使用其中的数值来标注热图：

```python
# annotated_with_count.py

plt.figure(figsize=(17, 5))

sns.heatmap(
    genes_summary.apply(lambda x: x / x.mean(), axis=1),
    cmap="PuOr",
    square=True,
    center=1,
    annot=count_summary,
    fmt=".0f",
)

plt.title("Normalized number of genes for genomes in each GC range per genome")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_274_0.png)

我们可以看到，我们的真菌异常值基于19个基因组，因此它不太可能是由单个伪影造成的（当然，它仍可能来自同一物种的几个不同基因组）。

像上图这样的图表需要非常仔细地解读，因为很容易忘记颜色和数字显示的并不是同一回事！一个更好的方法可能是只高亮显示那些基于少量基因组的单元格。让我们制作一个注释表，简单地指示哪些单元格的值小于十。最简单的方法是使用`applymap`对计数摘要的每个单元格单独运行一个函数：

```python
# classify_cells.py

def classify_cell(value):
    if value < 10:
        return "*"
    else:
        return ""

annotation_table = count_summary.applymap(classify_cell)
annotation_table
```

| GC% | 14 | 16 | 18 | ... | 70 | 72 | 74 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Kingdom** | | | | | | | |
| Animals | * | * | * | ... | * | * | * |
| Fungi | * | * | * | ... | * | * | * |
| Other | * | * | * | ... | * | * | * |
| Plants | * | * | * | ... | * | * | * |
| Protists | * | * | * | ... | * | * | * |

这给了我们一个与数据表形状相同的数据框，但其中每个单元格要么为空，要么在计数小于十时包含一个星号。当我们用这个来标注热图时，必须记得将格式改为字符串格式的`'s'`：

```python
# very_custom_annotation.py

plt.figure(figsize=(15, 5))

sns.heatmap(
    genes_summary.apply(lambda x: x / x.mean(), axis=1),
    cmap="PuOr",
    square=True,
    center=1,
    annot=annotation_table,
    fmt="s",
)

plt.title(
    "Normalized number of genes for genomes in each GC range per genome\n * indicates <10 genomes"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_275_0.png)

现在我们不必担心解读一组数字了——当我们在某个单元格中看到星号时，就知道它基于少量基因组，因此在解读时应谨慎。

这种使用单独注释表的技术实际上非常强大，可以在热图上叠加另一层信息。考虑一个显示爱丁堡每月平均温度的摘要表：

```python
# edinburgh_summary.py

# first set the month order
from pandas.api.types import CategoricalDtype

months = ["January", "February", "March", "April", "May", "June", "July", "August",
          "September", "October", "November", "December"]

weather["Month"] = weather["Month"].astype(
    CategoricalDtype(categories=months, ordered=True)
)

edinburgh_summary = (
    weather[weather["City"] == "Edinburgh"]
    .groupby(["Year", "Month"])["Mean temperature"]
    .mean()
    .unstack()
)
edinburgh_summary
```

| Month Year | January | February | March | ... | October | November | December |
|---|---|---|---|---|---|---|---|
| 1960 | 3.59355 | 2.73448 | 5.65484 | ... | 9.93548 | 5.39667 | 2.52903 |
| 1961 | 3.06774 | 6.05357 | 8.42903 | ... | 10.1484 | 5.34667 | 1.55806 |
| 1962 | 3.82581 | 4.60357 | 2.63226 | ... | 10.2258 | 5.09333 | 2.89032 |
| 1963 | 0.387097 | -0.489286 | 5.63226 | ... | 10.1548 | 5.93333 | 4.06129 |
| 1964 | 4.22581 | 4.34828 | 4.14516 | ... | 8.31613 | 6.11 | 2.94839 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 2012 | 4.88387 | 5.88621 | 8.78387 | ... | 7.9 | 6.17 | 3.8871 |
| 2013 | 4.37097 | 3.66786 | 2.97097 | ... | 11.8226 | 5.34 | 6.86452 |
| 2014 | 5.23871 | 5.91786 | 7.36774 | ... | 11.4419 | 8.06 | 4.62903 |
| 2015 | 4.25806 | 4.72857 | 6.40645 | ... | 10.2355 | 7.91667 | 7.54194 |
| 2016 | 5.04839 | 3.92759 | 6.25806 | ... | 10.0387 | 4.54 | 6.95161 |

以及相应的热图：

```python
# edinburgh_summary_heatmap.py

plt.figure(figsize=(10, 10))

sns.heatmap(edinburgh_summary, cmap="hot")

plt.title("Mean monthly temperature (°C) in Edinburgh since 1960")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_276_0.png)

使用摘要表并应用`apply`，我们可以创建一个新表，其中每个单元格包含原始值与该月平均值的差值：

```python
# monthly_difference.py

edinburgh_difference = edinburgh_summary.apply(
    lambda month: month - month.mean()
)
edinburgh_difference
```

| Month | January | February | March | ... | October | November | December |
|---|---|---|---|---|---|---|---|
| Year | | | | | | | |
| 1960 | -0.382258 | -1.42823 | -0.184607 | ... | 0.0199208 | -0.881228 | -1.79134 |
| 1961 | -0.908065 | 1.89086 | 2.58959 | ... | 0.232824 | -0.931228 | -2.76231 |
| 1962 | -0.15 | 0.440863 | -3.20719 | ... | 0.310243 | -1.18456 | -1.43005 |
| 1963 | -3.58871 | -4.65199 | -0.207187 | ... | 0.239276 | -0.344561 | -0.25908 |
| 1964 | 0.25 | 0.185567 | -1.69428 | ... | -1.59943 | -0.167895 | -1.37198 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 2012 | 0.908065 | 1.7235 | 2.94443 | ... | -2.01556 | -0.107895 | -0.433274 |
| 2013 | 0.395161 | -0.494851 | -2.86848 | ... | 1.90702 | -0.937895 | 2.54415 |
| 2014 | 1.2629 | 1.75515 | 1.5283 | ... | 1.52637 | 1.78211 | 0.308662 |
| 2015 | 0.282258 | 0.565863 | 0.567006 | ... | 0.319921 | 1.63877 | 3.22156 |
| 2016 | 1.07258 | -0.235122 | 0.418619 | ... | 0.123147 | -1.73789 | 2.63124 |

接下来，我们可以使用`applymap`对每个单元格进行分类。如果某个月份比该月平均温度高出1度以上，我们给它一个`+`。如果比该月平均温度低1度以上，我们给它一个`-`，否则留空：

```python
# classify_months.py

def classify_month(difference):
    if difference > 1:
        return "+"
    elif difference < -1:
        return "-"
    else:
        return ""

edinburgh_annotation = edinburgh_difference.applymap(classify_month)
edinburgh_annotation
```

| Month | January | February | March | ... | October | November | December |
|---|---|---|---|---|---|---|---|
| Year | | | | | | | |
| 1960 | | - | | ... | | | - |
| 1961 | | + | + | ... | | | - |
| 1962 | | | - | ... | | - | - |
| 1963 | - | - | | ... | | | |
| 1964 | | | - | ... | - | | - |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 2012 | | + | + | ... | - | | |
| 2013 | | | - | ... | + | | + |
| 2014 | + | + | + | ... | + | + | |
| 2015 | | | | ... | | + | + |
| 2016 | + | | | ... | - | | + |

现在让我们用这个新表来标注我们原始的热图：

### 15.5 聚类热图

与热图密切相关的是聚类热图。要理解聚类热图的工作原理，可以想象将每一行视为一个值向量，并计算它到其他每一行的距离。这会得到一个距离矩阵。然后，我们可以利用这个距离矩阵，通过聚类算法创建一棵树（技术上称为*树状图*），展示哪些行组最为相似。

让我们通过一个简单的汇总表来逐步了解这个过程。我们将构建一个表格，其中每一行代表一个城市，每一列代表一年，单元格内是该年全年的平均气温：

```python
# year_summary.py

city_summary = (
    weather.groupby(["City", "Year"])
    ["Mean temperature"]
    .mean()
    .unstack()
    .dropna(axis=1)  # 移除有缺失数据的年份
)
city_summary
```

| Year | 1960 | 1961 | 1962 | ... | 2014 | 2015 | 2016 |
|---|---|---|---|---|---|---|---|
| City | | | | | | | |
| Berlin | 9.366120 | 9.829041 | 8.222192 | ... | 11.485205 | 11.290685 | 10.832787 |
| Edinburgh | 8.916944 | 9.002192 | 8.158333 | ... | 10.369041 | 9.601918 | 9.541530 |
| London | 10.617760 | 10.989041 | 9.396712 | ... | 12.660000 | 12.137260 | 11.919126 |

如我们所见，这给了我们一个包含三行（每个城市一行）和57列的表格。

下一步是取每一对行，并计算它们之间的距离。本质上，这意味着要得出一个单一的数字，来反映一对行的两个57个数字的列表有多大的不同。有很多不同的方法可以做到这一点（称为*度量*），但我们仍然坚持使用默认的欧几里得距离。实际执行此操作的函数是`pdist`，它是scipy包的一部分：

```python
from scipy.spatial.distance import pdist

distances = pdist(city_summary)
distances
```

```
array([ 6.66843123, 10.35684149, 15.05727929])
```

将我们的`city_summary`表格传递给`pdist`函数，会得到三个数字，分别对应三种不同的比较（爱丁堡/伦敦、爱丁堡/柏林和伦敦/柏林）。像这样将三个数字放在一个列表中，对人类来说不太方便阅读，因此scipy还有一个方便的函数可以将其转换为一个方阵：

```python
from scipy.spatial.distance import squareform

distance_matrix = squareform(distances)
distance_matrix
```

```
array([[ 0.        ,  6.66843123, 10.35684149],
       [ 6.66843123,  0.        , 15.05727929],
       [10.35684149, 15.05727929,  0.        ]])
```

这样读起来稍微容易一些——我们可以看到对角线上的数字是零（因为每个城市与自身的距离为零），并且数字是对称的（因为伦敦到爱丁堡的距离与爱丁堡到伦敦的距离相同）。尽管我们在这里使用了“距离”这个词，但重要的是要记住，我们讨论的不是地理距离！在这个上下文中，“距离”仅仅意味着属于每个城市的数字集合之间的差异程度。

我们可以通过将方阵转换回数据框，并从原始汇总表中复制索引值，使其更具可读性：

```python
pd.DataFrame(
    distance_matrix, index=city_summary.index, columns=city_summary.index
)
```

| City | Berlin | Edinburgh | London |
| :--- | :--- | :--- | :--- |
| Berlin | 0.000000 | 6.668431 | 10.356841 |
| Edinburgh | 6.668431 | 0.000000 | 15.057279 |
| London | 10.356841 | 15.057279 | 0.000000 |

这让我们能够看出，例如，柏林和伦敦的距离约为10，而柏林和爱丁堡的距离约为7。换句话说，柏林的57个数字的列表与爱丁堡的数字列表比与伦敦的数字列表更为相似。

对于只有三个城市的情况，阅读这样的距离矩阵还不算太难，但对于大量的行来说，这会变得困难。因此，为了理解这些数字，我们通常根据距离将行聚类成组。有多种不同的聚类方法，但目前我们将使用默认的（单连接聚类）。执行聚类的函数叫做`linkage`，来自`fastcluster`模块：

```python
import fastcluster

linkage_matrix = fastcluster.linkage(distance_matrix)
linkage_matrix
```

```
array([[ 0.        ,  1.        , 10.53708051,  2.        ],
       [ 2.        ,  3.        , 16.87901368,  3.        ]])
```

这个函数的输出人类完全无法解释，但如果我们再次使用scipy将其转换为树状图表示：

```python
from scipy.cluster.hierarchy import dendrogram

dendrogram(linkage_matrix, labels=city_summary.index)
```

那么解释就变得非常容易——柏林和爱丁堡被分在一组，因为它们的数字相似，而伦敦通过一个长分支与其他两个相连，因为它的数字与其他两个不同。简单来说：这张图告诉我们，柏林和爱丁堡的月平均气温模式最为相似。

在上面的例子中，我们经过了很多步骤才得到树状图。但当使用seaborn时，我们只需调用`clustermap`，它就会处理所有的计算，然后在热图旁边绘制最终的树状图：

```python
# simple_clustermap.py

g = sns.clustermap(
    city_summary, col_cluster=False, cmap="hot", figsize=(10, 4)
)

g.fig.suptitle("Mean yearly temperature for three cities", y=1.05)
```

树状图强化了从数据颜色中显而易见的模式：爱丁堡和柏林更为相似，而伦敦总体上更温暖。虽然`heatmap`和`clustermap`密切相关，但它们的返回值类型略有不同。`heatmap`返回一个matplotlib的`Axes`对象，而`clustermap`返回一个seaborn的`ClusterGrid`对象。这唯一的实际意义在于，要为聚类热图添加标题，我们需要像使用`relplot`时一样使用`g.fig.suptitle`。

注意，我们必须传递`col_cluster=False`，因为我们只想对行进行聚类。如果我们省略这个参数：

```python
g = sns.clustermap(city_summary, cmap="hot", figsize=(10, 4))

g.fig.suptitle("Mean yearly temperature for three cities", y=1.05)
```

那么我们将得到行和列都被聚类的结果。热图上方的树状图向我们展示了哪些年份最为相似，这对于某些数据集可能很有趣，但在这里却令人困惑，因为它重新排列了年份，使其不再按时间顺序排列。

### 15.6 使用聚类热图处理复杂分组

我们将以一个更具挑战性的例子来结束对热图和聚类热图的探讨。我们将从三个真菌纲——子囊菌纲、担子菌纲和其他真菌纲中各选取十个物种，并下载它们的基因组。然后，我们将获取基因组并计算每个独特的6碱基序列出现的次数。换句话说，我们将计算我们看到'AAAAAA'的次数，然后是'AAAAAT'，等等。当我们讨论这样的短序列时，我们称它们为*k-mers*，其中*k*代表长度。因此，在我们这里的实验中，我们计算的是6-mers。

每个基因组最终会得到多少个数字呢？嗯，第一个碱基有四种可能性，第二个碱基也有四种，以此类推。因此，我们需要计算$4^6$种不同的6-mers。正如Python会告诉我们的：

```python
4 ** 6
```

```
4096
```

这给了我们4096个不同的独特6-mers。由于基因组长度不同，我们将每个计数除以基因组长度以进行归一化。进行6-mer计数的代码超出了本书的范围，因此让我们直接查看最终的数据集：

```python
genomes = pd.read_csv("fungi_genomes.csv")
genomes
```

| 物种 | 纲 | AAAAAA | ... | CCCCCT | CCCCCG | CCCCCC |
|---|---|---|---|---|---|---|
| 0 八孢裂殖酵母 | 子囊菌纲 | 0.00244455 | ... | 4.68436e-05 | 2.68169e-05 | 2.85359e-05 |
| 1 阿波罗孢子菌 | 子囊菌纲 | 0.000194447 | ... | 0.000200801 | 0.000157198 | 0.000172419 |
| 2 阿泰瓶霉 | 子囊菌纲 | 6.05329e-05 | ... | 8.12815e-05 | 7.29491e-05 | 4.13982e-05 |
| 3 土生节皮菌 | 子囊菌纲 | 0.000832512 | ... | 0.000223264 | 0.000130323 | 0.00016676 |
| 4 粗糙木霉 | 子囊菌纲 | 0.00221537 | ... | 0.000209611 | 0.000125665 | 0.00027191 |
| ... | ... | ... | ... | ... | ... | ... |
| 25 横生腐霉 | 其他真菌 | 0.00959963 | ... | 0.000125465 | 4.23204e-05 | 0.000114335 |
| 26 壶菌 | 其他真菌 | 0.000864155 | ... | 1.63684e-05 | 1.11453e-05 | 9.17127e-06 |
| 27 水蚤微孢子虫 | 其他真菌 | 0.00154126 | ... | 0.000110698 | 7.16699e-05 | 0.000100054 |
| 28 小孢根霉 | 其他真菌 | 0.00332984 | ... | 9.38304e-05 | 1.44384e-05 | 5.502e-05 |
| 29 角膜拟青霉 | 其他真菌 | 0.0010126 | ... | 4.35661e-05 | 1.92935e-05 | 1.58705e-05 |

我们有30行，每行代表一个物种，以及4098列。其中两列给出了物种和纲，其余4096列是我们的kmer计数。请注意，这些数据已经是汇总形式，因此我们不需要像之前的例子那样对数据集进行重塑。

现在，我们可以尝试回答我们的问题：属于同一纲的真菌基因组是否具有相同的kmer计数模式？让我们从一个热图开始。由于这个数据框已经是汇总形式，我们需要显式地将索引设置为物种列，并且我们还将移除“纲”列，因为我们暂时还不使用它：

```
# kmers_heatmap.py

plt.figure(figsize=(12, 8))
sns.heatmap(genomes.set_index("species").drop(columns=["Class"]), cmap="BuPu")
plt.title("真菌基因组中kmers的比例")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_283_0.png)

在图中，我们可以看到这类数据的一个常见问题；我们有少数异常值具有非常高的比例，它们决定了颜色标度，使得很难看清模式。就像在散点图中我们可能手动设置轴限一样，我们可以用`vmax`设置颜色标度的上限：

```
# scaled_kmers_heatmap.py

plt.figure(figsize=(12, 8))
sns.heatmap(
    genomes.set_index("species").drop(columns=["Class"]),
    cmap="BuPu",
    vmax=0.002,
)
plt.title("真菌基因组中kmers的比例")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_284_0.png)

水平轴上有超过四千个数据点，标签太多无法全部显示，但seaborn会尽可能多地在可用空间内绘制标签。

这使得情况更清晰了。6mer计数的分布中肯定存在模式，但我们很难总结。让我们通过切换到`clustermap`让seaborn来进行聚类：

```
# clustered_kmers_heatmap.py

g = sns.clustermap(
    genomes.set_index("species").drop(columns=["Class"]),
    cmap="BuPu",
    vmax=0.002,
    col_cluster=False,
    figsize=(12, 8),
)
g.fig.suptitle("真菌基因组中kmers的比例", y=1.05)
```

## 真菌基因组中kmers的比例

![](img/60e99b1546ef4b03aa6b756179ce8661_285_0.png)

请注意我们设置大小的方式略有不同：`clustermap`有自己的`figsize`参数，所以我们不需要使用`plt.figure`。

树状图显示了一些定义良好的基因组簇，它们具有相似的模式。然而，我们仍然很难看出原始问题的答案。因为树状图在物种名称的对面，很难看出哪些物种属于哪个簇。而且除非我们非常熟悉真菌分类学，否则物种名称实际上并不能告诉我们每个物种属于哪个纲。

`clustermap`有一个最终特性可以帮助我们解决这两个问题。我们可以通过传递一个`row_colors`参数来添加一列颜色来注释树状图，该参数包含一个将标签（在我们的例子中是物种名称）映射到我们想要的颜色的序列。创建这个列表最简单的方法是从纲的列表开始，只需将纲的名称替换为我们想要的颜色：

```
# make_colors.py

genomes.set_index("species")["Class"].replace(
    {"Ascomycetes": "red", "Basidiomycetes": "green", "Other Fungi": "blue"}
)
```

```
species
Schizosaccharomyces octosporus red
Coniosporium apollinis red
Phialophora attae red
Nannizzia gypsea red
Trichoderma asperellum red
...
Lobosporangium transversale blue
Batrachochytrium dendrobatidis blue
Mitosporidium daphniae blue
Rhizopus microsporus blue
Vittaforma corneae blue
Name: Class, Length: 30, dtype: object
```

请注意，为了让seaborn知道哪种颜色属于哪个物种名称，物种名称必须是索引。

现在我们可以将这些颜色添加到我们的`clustermap`中。为这些颜色添加图例是可能的，但比较棘手，所以我们只在图表标题中添加描述。如果我们想制作一个更精致的版本，我们可以通过在SVG编辑器中编辑图表来添加图例，如样式章节中所述。

以下是代码：

```
# colored_clustered_heatmap.py

g = sns.clustermap(
    genomes.set_index("species").drop(columns=["Class"]),
    cmap="BuPu",
    vmax=0.002,
    col_cluster=False,
    figsize=(12, 8),
    row_colors=genomes.set_index("species")["Class"].replace(
        {
            "Ascomycetes": "red",
            "Basidiomycetes": "green",
            "Other Fungi": "blue",
        }
    ),
)
g.fig.suptitle(
    """真菌基因组中kmers的比例，按纲着色
    (红色 = 子囊菌纲, 绿色 = 担子菌纲, 蓝色 = 其他真菌)""",
    y=1.05,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_287_0.png)

最终我们得到了一张可能不美观但相当容易解释的图表。树状图右侧的色块向我们展示了哪些物种属于哪个纲。因此我们可以看到，例如，顶部两个基因组模式与其他物种非常不同的物种都是蓝色的，所以它们属于其他真菌纲。下面有一个不错的绿色基因组簇，它们是担子菌纲。但这个小簇是一个更大簇的一部分，这个更大的簇同时包含子囊菌（红色）和担子菌（蓝色）基因组。与许多生物系统一样，我们原始问题的答案原来是复杂的！

### 15.7 气泡网格图

本章前面我们讨论了热图作为唯一具有两个分类轴的图表类型的独特作用。如果我们绘制一个具有两个分类轴的散点图，我们可以绘制一个形状相似的图表，但其中标记的大小代表我们试图显示的数量。

假设我们想可视化三个城市的月平均降雨量。使用热图，我们首先构建一个汇总表：

```
# monthly_mean_summary.py

weather.groupby(["City", "Month"])["Mean temperature"].mean().unstack()
```

| 月份 | 一月 | 二月 | 三月 | ... | 十月 | 十一月 | 十二月 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **城市** | | | | | | | |
| 柏林 | 0.384746 | 1.289862 | 4.609295 | ... | 10.028868 | 5.084885 | 1.689043 |
| 爱丁堡 | 3.975806 | 4.164991 | 5.839445 | ... | 9.915563 | 6.277895 | 4.310194 |
| 伦敦 | 4.864079 | 5.086563 | 7.185621 | ... | 11.984910 | 7.774138 | 5.468242 |

然后将其传递给`heatmap`：

```
# monthly_mean_summary_heatmap.py

sns.heatmap(
    weather.groupby(["City", "Month"])["Mean temperature"].mean().unstack(),
    square=True,
    cmap="BuPu",
    cbar_kws={"shrink": 0.5},
)
plt.title("三个城市的月平均温度")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_288_0.png)

如果不用`unstack`来制作汇总表，而是传递`as_index=False`，我们将得到相同的一组测量值，但以长格式呈现：

```
# long_monthly_mean.py

monthly_mean = weather.groupby(["City", "Month"], as_index=False)[
    "Mean temperature"
].mean()
monthly_mean
```

| | 城市 | 月份 | 平均温度 |
| :--- | :--- | :--- | :--- |
| 0 | 柏林 | 一月 | 0.384746 |
| 1 | 柏林 | 二月 | 1.28986 |
| 2 | 柏林 | 三月 | 4.60929 |
| 3 | 柏林 | 四月 | 9.36486 |
| 4 | 柏林 | 五月 | 14.3454 |
| ... | ... | ... | ... |
| 31 | 伦敦 | 八月 | 17.9781 |
| 32 | 伦敦 | 九月 | 15.439 |
| 33 | 伦敦 | 十月 | 11.9849 |
| 34 | 伦敦 | 十一月 | 7.77414 |
| 35 | 伦敦 | 十二月 | 5.46824 |

我们可以将其传递给`sns.relplot`并绘制为散点图：sns.relplot(
    data=monthly_mean, x="Month", y="City", aspect=4, height=2,
)
plt.xticks(rotation=45, horizontalalignment="right")

![](img/60e99b1546ef4b03aa6b756179ce8661_289_0.png)

这张图并不十分引人注目——它只是简单地告诉我们，表格中每一行对应一个城市和月份的组合。通过将`size`参数设置为我们的第三列，我们得到了一个气泡网格，其中每个气泡的大小代表降雨量。由于点较大，我们需要更多空间，这可以通过在绘制图表后手动设置Y轴限制来实现：

```
g = sns.relplot(
    data=monthly_mean,
    x="Month",
    y="City",
    size="Mean temperature",
    sizes=(20, 200),
    aspect=4,
    height=2,
)
plt.xticks(rotation=45, horizontalalignment="right")
g.ax.set_ylim(-1, 4)
g.fig.suptitle(
    "Mean monthly temperature for three cities", y=1.1,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_289_1.png)

我们甚至可以将其与`hue`结合使用，使较大的标记也更暗：

```
g = sns.relplot(
    data=monthly_mean,
    x="Month",
    y="City",
    size="Mean temperature",
    sizes=(20, 200),
    hue="Mean temperature",
    palette="PuBu",
    aspect=4,
    height=2,
)
plt.xticks(rotation=45, horizontalalignment="right")
g.ax.set_ylim(-1, 4)
g.fig.suptitle(
    "Mean monthly temperature for three cities", y=1.1,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_290_0.png)

由于数据点总是直接位于网格线上，我们通常希望在此类图表中移除它们。我们在样式章节中看到的`plt.rc_context`上下文管理器可以完成这项工作：

```
# monthly_mean_bubble.py

with plt.rc_context({"axes.grid": False}):
    g = sns.relplot(
        data=monthly_mean,
        x="Month",
        y="City",
        size="Mean temperature",
        sizes=(20, 200),
        hue="Mean temperature",
        palette="PuBu",
        aspect=4,
        height=2,
    )
    plt.xticks(rotation=45, horizontalalignment="right")
    g.ax.set_ylim(-1, 4)
    g.fig.suptitle(
        "Mean monthly temperature for three cities", y=1.1,
    )
```

![](img/60e99b1546ef4b03aa6b756179ce8661_291_0.png)

对于其中一个轴较长的图表，使用颜色来指示短轴上每个圆圈所属的组可能会有所帮助。在这个例子中，我们将查看每个类别中每种组装状态的基因组数量。

由于标记尺寸较大，我们需要在数据和X轴线之间留出更多空间，这可以通过在绘制图表后设置Y轴限制来实现。我们还需要通过在rc字典中设置`legend.labelspacing`参数来增加图例中的间距：

```
# class_counts_bubble.py

with plt.rc_context({"legend.labelspacing": 1.2, "axes.grid": False}):

    g = sns.relplot(
        data=euk.groupby(["Class", "Assembly status"], as_index=False)[
            "Species"
        ].count(),
        x="Class",
        y="Assembly status",
        size="Species",
        sizes=(20, 400),
        hue="Assembly status",
        palette="Dark2",
        aspect=4,
        height=3,
    )
    plt.xticks(rotation=45, horizontalalignment="right")
    g.fig.suptitle(
        "Number of genomes in different assembly status for each eukaryote class",
        y=1.1,
    )
    g.ax.set_ylim(-1, 4)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_291_1.png)

## 16 处理复杂的数据文件

为了说明本书中迄今为止讨论的工具，我们依赖了一些示例文件。为了让我们能够专注于数据操作和可视化工具，我们特意选择了易于pandas读取的数据文件。在本章中，我们将探讨在将真实世界数据导入pandas时经常遇到的一些困难。这些困难涉及处理格式不佳的数据；分散在多个文件中的数据；以及太大而无法放入内存的数据。

### 16.1 棘手的输入文件

在我们整本书中使用的示例中，我们的数据文件都相对规整。我们遇到的唯一复杂情况是必须为真核生物基因组摘要文件指定制表符分隔符，并显式设置`na_values`。在现实世界中，我们通常无法控制数据文件的格式，因此我们需要做更多的工作才能将它们导入pandas。

例如，让我们看看`awkward.csv`文件。它包含一些与我们的真核生物基因组摘要文件相同的数据，但格式要不便得多。为了简单起见，它只包含植物和动物基因组。以下是前几行：

```
Data file prepared on 4/10/2019
Original data taken from https://www.ncbi.nlm.nih.gov/
From left to right, the columns are:
species name
genome size in megabases
gc percentage
number of genes
publication year
assembly status
whether the genome belongs to an animal
whether the genome belongs to a plant

Arabidopsis thaliana,"119,669",36.0529,38_311,2001.0,Chromosome,False,True,,
Glycine max,"979,046",35.1153,59_847,2010.0,Chromosome,False,True,,
Medicago truncatula,"412,924",34.047,37_603,2011.0,Chromosome,False,True,,
Solanum lycopersicum,"828,349",35.6991,31_200,2010.0,Chromosome,no,yes,,
Hordeum vulgare,"4006,12",44.3,,2019.0,Scaffold,False,True,,
Oryza sativa Japonica Group,"374,423",43.5769,35_219,2015.0,Chromosome,""f""",""t""",,
Triticum aestivum,"14547,3",46.0544,,2018.0,Chromosome,0,1,,
```

与原始文件相比，我们可以看到相当多的复杂情况。文件以几行非数据行开头，然后是列的描述，数据本身没有实际的标题行。为了将其读入pandas，我们将不得不跳过第一部分，这可以通过`skiprows`来实现：

```
pd.read_csv("awkward_input.csv", na_values=["-"], skiprows=11)
```

| | | | | | | |
|---|---|---|---|---|---|---|
| | Arabidopsis thaliana | 119,669 | 36.0529 | ... | True | Unnamed: 8 | Unnamed: 9 |
| 0 | Glycine max | 979,046 | 35.1153 | ... | True | NaN | NaN |
| 1 | Medicago truncatula | 412,924 | 34.047 | ... | True | NaN | NaN |
| 2 | Solanum lycopersicum | 828,349 | 35.6991 | ... | yes | NaN | NaN |
| 3 | Hordeum vulgare | 4006,12 | 44.3 | ... | True | NaN | NaN |
| 4 | Oryza sativa Japonica Group | 374,423 | 43.5769 | ... | "t" | NaN | NaN |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 3048 | Homo sapiens | 2,097 | 45.8 | ... | 0 | NaN | NaN |
| 3049 | Homo sapiens | 4,781 | 44.6 | ... | 0 | NaN | NaN |
| 3050 | Homo sapiens | 4,799 | 44.6 | ... | False | NaN | NaN |
| 3051 | Homo sapiens | 2,79 | 34.8 | ... | False | NaN | NaN |
| 3052 | This is version 2.5432 of the file | NaN | NaN | ... | NaN | NaN | NaN |

现在我们遇到了另一个问题：pandas假设第一行数据实际上是列名。我们可以通过在`names`参数中显式提供我们想要的列名列表来解决这个问题：

```
pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-"],
    names=["Species", "Genome size", "GC%", "Genes", "Year",
           "Status", "Is animal", "Is plant"]
)
```

| | Species | Genome size | GC% | ... | Status | Is animal | Is plant |
|---|---|---|---|---|---|---|---|
| (Arabidopsis thaliana, 119,669) | 36.0529 | 38_311 | 2001 | ... | True | NaN | NaN |
| (Glycine max, 979,046) | 35.1153 | 59_847 | 2010 | ... | True | NaN | NaN |
| (Medicago truncatula, 412,924) | 34.047 | 37_603 | 2011 | ... | True | NaN | NaN |
| (Solanum lycopersicum, 828,349) | 35.6991 | 31_200 | 2010 | ... | yes | NaN | NaN |
| (Hordeum vulgare, 4006,12) | 44.3 | NaN | 2019 | ... | True | NaN | NaN |
| ... | ... | ... | ... | ... | ... | ... | ... |
| (Homo sapiens, 2,097) | 45.8 | NaN | 2017 | ... | 0 | NaN | NaN |
| (Homo sapiens, 4,781) | 44.6 | NaN | 2017 | ... | 0 | NaN | NaN |
| (Homo sapiens, 4,799) | 44.6 | missing | 2017 | ... | False | NaN | NaN |
| (Homo sapiens, 2,79) | 34.8 | NaN | 2017 | ... | False | NaN | NaN |
| (This is version 2.5432 of the file, nan) | NaN | NaN | NaN | ... | NaN | NaN | NaN |

这修复了列名，但引入了另一个问题。文件中的第一行数据如下所示：

```
Arabidopsis thaliana,"119,669",36.0529,38_311,2001.0,Chromosome,False,True,,
```

注意它以两个缺失字段结尾，由两个逗号表示。这种情况相当常见，尤其是在从电子表格程序导出的文件中。这两个额外的逗号导致pandas假设每行有10个字段而不是8个，因此当我们只提供8个列名时，它会使用前两个作为索引。在我们的例子中，这意味着所有列名都偏移了两个位置。

修复这个问题最简单的方法是使用`usecols`参数显式告诉pandas我们想要使用哪些列。与其将列名列表输入两次，不如将其存储在变量中更方便：

```python
my_columns = ["Species", "Genome size", "GC%", "Genes", "Year",
              "Status", "Is animal", "Is plant"]

pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-"],
    names=my_columns,
    usecols=my_columns,
)
```

| | 物种 | 基因组大小 | GC% | ... | 状态 | 是否为动物 | 是否为植物 |
|---|---|---|---|---|---|---|---|
| 0 | 拟南芥 | 119,669 | 36.0529 | ... | 染色体 | False | True |
| 1 | 大豆 | 979,046 | 35.1153 | ... | 染色体 | False | True |
| 2 | 截形苜蓿 | 412,924 | 34.047 | ... | 染色体 | False | True |
| 3 | 番茄 | 828,349 | 35.6991 | ... | 染色体 | no | yes |
| 4 | 大麦 | 4006,12 | 44.3 | ... | 脚手架 | False | True |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 3049 | 智人 | 2,097 | 45.8 | ... | 脚手架 | 1 | 0 |
| 3050 | 智人 | 4,781 | 44.6 | ... | 脚手架 | 1 | 0 |
| 3051 | 智人 | 4,799 | 44.6 | ... | 脚手架 | True | False |
| 3052 | 智人 | 2,79 | 34.8 | ... | 脚手架 | True | False |
| 3053 | 这是文件的2.5432版本 | NaN | NaN | ... | NaN | NaN | NaN |

通过这组传递给 `read_csv` 的参数，我们离目标更近了。注意数据框的最后一行——它显然不是真实数据，因为它对应于原始文件中的页脚。原始文件的最后几行如下所示：

```
Homo sapiens,"4,781",44.6,,2017.0,Scaffold,1,0,,
Homo sapiens,"4,799",44.6,missing,2017.0,Scaffold,True,False,,
Homo sapiens,"2,79",34.8,,2017.0,Scaffold,True,False,,
This is version 2.5432 of the file
```

许多现实世界的数据文件都包含这样的页脚。我们可以通过传递 `skipfooter` 参数来告诉 pandas 跳过它（在某些版本中，这可能会引发 `ParserWarning`，但它仍然会工作）：

```python
df = pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    names=my_columns,
    na_values=["-"],
    usecols=my_columns,
    skipfooter=1,
)
df
```

| | 物种 | 基因组大小 | GC% | ... | 状态 | 是否为动物 | 是否为植物 |
|---|---|---|---|---|---|---|---|
| 0 | 拟南芥 | 119,669 | 36.0529 | ... | 染色体 | False | True |
| 1 | 大豆 | 979,046 | 35.1153 | ... | 染色体 | False | True |
| 2 | 截形苜蓿 | 412,924 | 34.047 | ... | 染色体 | False | True |
| 3 | 番茄 | 828,349 | 35.6991 | ... | 染色体 | no | yes |
| 4 | 大麦 | 4006,12 | 44.3 | ... | 脚手架 | False | True |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 3048 | 智人 | 4,898 | 44.6 | ... | 脚手架 | yes | no |
| 3049 | 智人 | 2,097 | 45.8 | ... | 脚手架 | 1 | 0 |
| 3050 | 智人 | 4,781 | 44.6 | ... | 脚手架 | 1 | 0 |
| 3051 | 智人 | 4,799 | 44.6 | ... | 脚手架 | True | False |
| 3052 | 智人 | 2,79 | 34.8 | ... | 脚手架 | True | False |

最后，看起来我们已经成功读取了所有数据。就像我们最初介绍 pandas 时所做的那样，我们将查看 pandas 为我们各列猜测的数据类型：

```python
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3053 entries, 0 to 3052
Data columns (total 8 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Species           3053 non-null   object 
 1   Genome size       3051 non-null   object 
 2   GC%               2897 non-null   object 
 3   Genes             1296 non-null   object 
 4   Year              3051 non-null   float64
 5   Status            3051 non-null   object 
 6   Is animal         3051 non-null   object 
 7   Is plant          3051 non-null   object 
dtypes: float64(1), object(7)
memory usage: 190.9+ KB
```

看起来我们还有一些工作要做：这些类型是不正确的。**基因组大小**、**GC%** 和 **基因** 列都应该是数字，但被解释为了字符串。让我们查看一下这些值，试图找出问题所在。我们将从基因组大小开始：

```python
df["Genome size"]
```

```
0       119,669
1       979,046
2       412,924
3       828,349
4     4006,12
        ...   
3048      4,898
3049      2,097
3050      4,781
3051      4,799
3052      2,79
Name: Genome size, Length: 3053, dtype: object
```

查看这些值，我们可以看到这些数字使用逗号而不是点作为小数分隔符（这在许多国家是常见做法）。设置 `decimal` 参数将允许正确解析这些数字，并将我们的 **基因组大小** 列转换为浮点数据类型：

```python
df = pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-"],
    names=my_columns,
    usecols=my_columns,
    skipfooter=1,
    decimal=",",
)
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3053 entries, 0 to 3052
Data columns (total 8 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Species           3053 non-null   object 
 1   Genome size       3051 non-null   float64
 2   GC%               2897 non-null   object 
 3   Genes             1296 non-null   object 
 4   Year              3051 non-null   float64
 5   Status            3051 non-null   object 
 6   Is animal         3051 non-null   object 
 7   Is plant          3051 non-null   object 
dtypes: float64(2), object(6)
memory usage: 190.9+ KB
```

接下来我们将处理 GC%。和之前一样，查看这些值希望能给我们提供问题所在的线索：

```python
df["GC%"].head()
```

```
0    36.0529
1    35.1153
2    34.047
3    35.6991
4    44.3
Name: GC%, dtype: object
```

快速查看前几个值，尚不清楚问题是什么——格式看起来没问题。在这种情况下，下一步通常是尝试 `value_counts`：

```python
df["GC%"].value_counts().head()
```

```
40.9      45
41.5      45
43.5      40
missing   38
41.8      38
Name: GC%, dtype: int64
```

这揭示了问题所在。一些缺失的 GC% 值用连字符表示，就像我们这个数据集的原始版本一样，但有些则用字符串 "missing" 表示。这种用多种不同方式表示缺失数据的情况，在手动标注或从多个来源汇编的数据集中非常常见。

幸运的是，修复方法很简单：我们所要做的就是将 `"missing"` 添加到我们的 `na_values` 列表中：

```python
df = pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-", "missing"],
    names=my_columns,
    usecols=my_columns,
    skipfooter=1,
    decimal=",",
)
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3053 entries, 0 to 3052
Data columns (total 8 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Species           3053 non-null   object 
 1   Genome size       3051 non-null   float64
 2   GC%               2859 non-null   float64
 3   Genes             802 non-null    object 
 4   Year              3051 non-null   float64
 5   Status            3051 non-null   object 
 6   Is animal         3051 non-null   object 
 7   Is plant          3051 non-null   object 
dtypes: float64(3), object(5)
memory usage: 190.9+ KB
```

接下来是 **基因** 列：

```python
df["Genes"]
```

```
0        38_311
1        59_847
2        37_603
3        31_200
4           NaN
         ...   
3048        NaN
3049        NaN
3050        NaN
3051        NaN
3052        NaN
Name: Genes, Length: 3053, dtype: object
```

这里的缺失数据处理得很好；问题在于千位分隔符，它是一个下划线。设置 `thousands` 参数将允许 pandas 正确解析这些数字：

```python
df = pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-", "missing"],
    names=my_columns,
    usecols=my_columns,
    skipfooter=1,
    decimal=",",
    thousands="_",
)
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3053 entries, 0 to 3052
Data columns (total 8 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Species           3053 non-null   object 
 1   Genome size       3051 non-null   float64
 2   GC%               2859 non-null   float64
 3   Genes             802 non-null    float64
 4   Year              3051 non-null   float64
 5   Status            3051 non-null   object 
 6   Is animal         3051 non-null   object 
 7   Is plant          3051 non-null   object 
dtypes: float64(4), object(4)
memory usage: 190.9+ KB
```

现在我们所有的列都具有正确的数据类型了，让我们看看数值的数量。我们有 3053 行，但五个我们期望没有缺失数据的列却只有 3051 个值。这很可疑！让我们找出那两个缺失大小的行，看看数据：df[df["Genome size"].isnull()]

| 物种 | 基因组大小 | GC% | ... | 状态 | 是否为动物 | 是否为植物 |
|---|---|---|---|---|---|---|
| 28 | # 接下来的两个基因组属于青蛙 | NaN | NaN | ... | None | None | None |
| 86 | # 三种不同的线虫属物种 | NaN | NaN | ... | None | None | None |

查看这些行的物种名称，为我们提供了关于问题的重要线索。原始文件中有两行是注释，而非数据。如果我们查看文件开头附近，会看到：

```
...
Coffea arabica,"1094,45",36.9585,54_774,2018.0,Chromosome,False,True,,
Felis catus,"2521,86",41.8806,35_234,2006.0,Chromosome,True,False,,
# the next two genomes belong to frogs
Xenopus tropicalis,"1440,4",40.5404,26_496,2009.0,Chromosome,1,0,,
Xenopus laevis,"2718,43",40.2325,36_776,2016.0,Chromosome,True,False,,
...
```

现在我们可以重建事件发生的顺序。这些注释行不包含逗号，因此整行内容都进入了**物种**列。这些行的其余列，对于数值列来说是缺失数据，对于字符串列来说则是**None**。

要修复这个问题，我们只需通过设置 `comment` 参数，告诉 pandas 以井号开头的行是注释：

```
df = pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-", "missing"],
    names=my_columns,
    usecols=my_columns,
    skipfooter=1,
    decimal=",",
    thousands="_",
    comment="#",
)
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3051 entries, 0 to 3050
Data columns (total 8 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   Species       3051 non-null   object 
 1   Genome size   3051 non-null   float64
 2   GC%           2859 non-null   float64
 3   Genes         802 non-null    float64
 4   Year          3051 non-null   float64
 5   Status        3051 non-null   object 
 6   Is animal     3051 non-null   object 
 7   Is plant      3051 non-null   object 
dtypes: float64(4), object(4)
memory usage: 190.8+ KB
```

这看起来好多了；那两行注释已从数据框中消失，只剩下3051个值，并且除了**GC%**和**基因数**之外的所有列都恰好有这个数量的值。

最后，让我们看看最后两列：**是否为动物**和**是否为植物**。这些是我们之前未见过的数据类型示例——*布尔*数据，即真/假值。我们可以通过传递一个 `dtype` 字典来指定给定列所需的数据类型，所以让我们尝试将这些设为布尔型：

```
df = pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-", "missing"],
    names=my_columns,
    usecols=my_columns,
    skipfooter=1,
    decimal=",",
    thousands="_",
    comment="#",
    dtype={"Is animal": bool, "Is plant": bool},
)
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3051 entries, 0 to 3050
Data columns (total 8 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Species           3051 non-null   object 
 1   Genome size       3051 non-null   float64
 2   GC%               2859 non-null   float64
 3   Genes             802 non-null    float64
 4   Year              3051 non-null   float64
 5   Status            3051 non-null   object 
 6   Is animal         3051 non-null   bool   
 7   Is plant          3051 non-null   bool   
dtypes: bool(2), float64(4), object(2)
memory usage: 149.1+ KB
```

起初这似乎成功了——**是否为动物**列的数据类型现在显示为 `bool`，即布尔型的缩写。但当我们查看值计数时：

```
df["Is animal"].value_counts()
```

```
True    3051
Name: Is animal, dtype: int64
```

我们可能会怀疑出了问题：我们确切地知道数据集中混合了植物和动物的基因组！让我们去掉 `dtype` 参数，让 pandas 将该列解析为字符串，然后查看值计数：

```
df = pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-", "missing"],
    names=my_columns,
    usecols=my_columns,
    skipfooter=1,
    decimal=",",
    thousands="_",
    comment="#",
)
df["Is animal"].value_counts()
```

```
1         750
True      661
yes       446
"t"       324
0         297
False     254
no        188
"f"       131
Name: Is animal, dtype: int64
```

这揭示了一个在现实世界数据集中令人沮丧的常见模式：我们在这个列中有多种不同的方式来表示真和假。我们可以安全地假设 `0`、`False`、`no` 和 `"f"` 旨在表示假，而 `1`、`True`、`yes` 和 `"t"` 旨在表示真。

当我们尝试将数据类型设置为布尔型时，`True` 值占主导地位的原因是 Python 确定布尔值的规则。对于字符串的规则很简单：任何非空字符串都计为真。因此，文件中的所有值都被解释为真：

```
for value in df["Is animal"].unique():
    print(repr(value), bool(value))
```

```
'False' True
'no' True
'"f"' True
'0' True
'1' True
'yes' True
'"t"' True
'True' True
```

唯一计为假的值是缺失数据（在上面的输出中表示为 `None`）。我们稍后会看到这些值存在的原因。现在，让我们修复布尔值。就像 `na_values` 一样，我们可以传递 `true_values` 和 `false_values` 来明确告诉 pandas 我们希望将哪些值解释为真和假：

```
# import_awkward_data_file.py

import numpy as np

df = pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-", "missing"],
    names=my_columns,
    usecols=my_columns,
    skipfooter=1,
    decimal=",",
    thousands="_",
    comment="#",
    true_values=["True", "1", "yes", "'t'"],
    false_values=["False", "0", "no", "'f'"],
    dtype={"Is animal": np.bool, "Is plant": np.bool},
)
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3051 entries, 0 to 3050
Data columns (total 8 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   Species       3051 non-null   object 
 1   Genome size   3051 non-null   float64
 2   GC%           2859 non-null   float64
 3   Genes         802 non-null    float64
 4   Year          3051 non-null   float64
 5   Status        3051 non-null   object 
 6   Is animal     3051 non-null   bool   
 7   Is plant      3051 non-null   bool   
dtypes: bool(2), float64(4), object(2)
memory usage: 149.1+ KB
```

一旦我们明确列出了真/假值，并明确设置了数据类型，我们就得到了两个布尔列，当我们检查值计数时：

```
df[["Is animal", "Is plant"]].apply(lambda x: x.value_counts())
```

| | 是否为动物 | 是否为植物 |
|---|---|---|
| False | 870 | 2181 |
| True | 2181 | 870 |

我们可以看到它们混合了真和假值，并且数字如预期的那样是对称的。这个特定的数据文件可以说是一个病态的例子——最坏的情况！我们最终使用了 `read_csv` 的几乎所有参数；对于大多数现实生活中的问题，我们只需要其中几个。

### 16.2 合并多个文件

数据分析中一个非常常见的障碍是数据分散在多个文件中。在本书的大多数示例中，我们特意使用单个数据文件以保持事情易于管理，但在现实世界中，我们通常需要在开始分析之前将来自多个来源的数据汇集在一起。

根据情况，合并来自多个文件的数据可能需要*连接*或*合并*。如果我们想简单地将两个（或更多）数据框水平或垂直地连接在一起，那么我们称之为*连接*。这是更简单的情况，当有多个数据框的行或列相同时，我们就会使用它。

#### 16.2.1 连接

让我们看一个例子。我们之前看过包含伦敦月度降雨量数据的数据框。这里有一个包含同一时期每日降雨量的数据集：

```
london_rain = pd.read_csv("London_daily_rain.csv")
london_rain.head()
```

| | 年份 | 月份 | 月内日 | 年内日 | 降雨量 (mm) |
|---|---|---|---|---|---|
| 0 | 1960 | January | 1 | 1 | 22.0 |
| 1 | 1960 | January | 2 | 2 | 23.0 |
| 2 | 1960 | January | 3 | 3 | 7.0 |
| 3 | 1960 | January | 4 | 4 | 0.0 |
| 4 | 1960 | January | 5 | 5 | 0.0 |

这些列与我们的每日温度数据相同，但最后一列是降雨量（毫米）而不是温度。

我们还有我们一直在研究的另外两个城市的降雨数据：

```
berlin_rain = pd.read_csv("Berlin_daily_rain.csv")
edinburgh_rain = pd.read_csv("Edinburgh_daily_rain.csv")
```

一旦我们将三个数据框加载到内存中，我们可以检查它们是否具有相同的长度：

```
all_dataframes = [london_rain, berlin_rain, edinburgh_rain]

for df in all_dataframes:
    print(len(df))
```

```
21762
21762
21762
```

以及相同的列集：

对于 `all_dataframes` 中的每个 `df`，我们打印其列名：

```
Index(['Year', 'Month', 'Day of month', 'Day of year', 'Rainfall (mm)'], dtype='object')
Index(['Year', 'Month', 'Day of month', 'Day of year', 'Rainfall (mm)'], dtype='object')
Index(['Year', 'Month', 'Day of month', 'Day of year', 'Rainfall (mm)'], dtype='object')
```

一旦我们确认所有列都相同，就知道可以通过简单地将这些数据框堆叠在一起来合并它们，从而得到一个长数据框。执行合并的函数是 `pd.concat`，我们只需给它一个要合并的数据框列表：

```
big_df = pd.concat(all_dataframes)
big_df
```

| | Year | Month | Day of month | Day of year | Rainfall (mm) |
|---|---|---|---|---|---|
| 0 | 1960 | January | 1 | 1 | 22 |
| 1 | 1960 | January | 2 | 2 | 23 |
| 2 | 1960 | January | 3 | 3 | 7 |
| 3 | 1960 | January | 4 | 4 | 0 |
| 4 | 1960 | January | 5 | 5 | 0 |
| ... | ... | ... | ... | ... | ... |
| 21757 | 2019 | July | 27 | 208 | NaN |
| 21758 | 2019 | July | 28 | 209 | NaN |
| 21759 | 2019 | July | 29 | 210 | NaN |
| 21760 | 2019 | July | 30 | 211 | NaN |
| 21761 | 2019 | July | 31 | 212 | NaN |

请注意，`pd.concat` 输出的数据框与所有原始数据框具有相同的 5 列，但行数是它们所有行数的总和：

```
len(big_df)
```

```
65286
```

尽管从 `big_df` 的概览来看数据似乎没问题，但实际上我们遇到了一个常见问题——我们丢失了哪些行属于哪个城市的信息。换句话说，如果我们从 `big_df` 中选取单日数据：

```
big_df[
    (big_df["Year"] == 1981)
    & (big_df["Month"] == "May")
    & (big_df["Day of month"] == 27)
]
```

| | Year | Month | Day of month | Day of year | Rainfall (mm) |
|---|---|---|---|---|---|
| 7817 | 1981 | May | 27 | 147 | 49.0 |
| 7817 | 1981 | May | 27 | 147 | 26.0 |
| 7817 | 1981 | May | 27 | 147 | 0.0 |

我们可以看到有三个降雨量测量值，但不知道它们属于哪个城市。一种理解方式是，城市信息被隐式地编码在每个输入文件的名称中，而不是显式地包含在数据中。

为了解决这个问题，我们需要在合并之前为每个单独的数据框添加一个城市列。这很容易做到：

```
london_rain["City"] = "London"
edinburgh_rain["City"] = "Edinburgh"
berlin_rain["City"] = "Berlin"

big_df = pd.concat(all_dataframes)
big_df
```

| | Year | Month | Day of month | Day of year | Rainfall (mm) | City |
|---|---|---|---|---|---|---|
| 0 | 1960 | January | 1 | 1 | 22 | London |
| 1 | 1960 | January | 2 | 2 | 23 | London |
| 2 | 1960 | January | 3 | 3 | 7 | London |
| 3 | 1960 | January | 4 | 4 | 0 | London |
| 4 | 1960 | January | 5 | 5 | 0 | London |
| ... | ... | ... | ... | ... | ... | ... |
| 21757 | 2019 | July | 27 | 208 | NaN | Edinburgh |
| 21758 | 2019 | July | 28 | 209 | NaN | Edinburgh |
| 21759 | 2019 | July | 29 | 210 | NaN | Edinburgh |
| 21760 | 2019 | July | 30 | 211 | NaN | Edinburgh |
| 21761 | 2019 | July | 31 | 212 | NaN | Edinburgh |

现在，当我们重复单日筛选时，每行所属的城市就一目了然了：

```
big_df[
    (big_df["Year"] == 1981)
    & (big_df["Month"] == "May")
    & (big_df["Day of month"] == 27)
]
```

| | Year | Month | Day of month | Day of year | Rainfall (mm) | City |
|---|---|---|---|---|---|---|
| 7817 | 1981 | May | 27 | 147 | 49.0 | London |
| 7817 | 1981 | May | 27 | 147 | 26.0 | Berlin |
| 7817 | 1981 | May | 27 | 147 | 0.0 | Edinburgh |

如果我们想偷懒（对程序员来说这总是一个好品质！），我们可以编写一个循环，加载所有匹配特定模式的文件，并根据文件名创建一个 **City** 列：

```
# import_all_rain_files.py

import os

# 这将保存我们的数据框
all_dataframes = []

for filename in os.listdir():

    # 只读取匹配模式的文件
    if filename.endswith("_daily_rain.csv"):
        print(f"reading {filename}...")
        df = pd.read_csv(filename)

        # 取文件名中下划线之前的部分
        df["City"] = filename.split("_")[0]

        # 将每个数据框添加到我们的列表中
        all_dataframes.append(df)

# 现在合并列表中的所有数据框
big_df = pd.concat(all_dataframes)
big_df
```

```
reading Berlin_daily_rain.csv...
reading Edinburgh_daily_rain.csv...
reading London_daily_rain.csv...
```

| | Year | Month | Day of month | Day of year | Rainfall (mm) | City |
|---|---|---|---|---|---|---|
| 0 | 1960 | January | 1 | 1 | 4 | Berlin |
| 1 | 1960 | January | 2 | 2 | 25 | Berlin |
| 2 | 1960 | January | 3 | 3 | 0 | Berlin |
| 3 | 1960 | January | 4 | 4 | 0 | Berlin |
| 4 | 1960 | January | 5 | 5 | 104 | Berlin |
| ... | ... | ... | ... | ... | ... | ... |
| 21757 | 2019 | July | 27 | 208 | 20 | London |
| 21758 | 2019 | July | 28 | 209 | 0 | London |
| 21759 | 2019 | July | 29 | 210 | 0 | London |
| 21760 | 2019 | July | 30 | 211 | 42 | London |
| 21761 | 2019 | July | 31 | 212 | 0 | London |

现在我们有了一个整洁的数据集，可以开始使用前面章节中介绍的所有工具进行分析。例如，让我们设置月份顺序，然后查看每个城市全年的降雨模式：

```
# monthly_rain_plot.py

from pandas.api.types import CategoricalDtype

months = ["January", "February", "March", "April", "May", "June", "July", "August",
          "September", "October", "November", "December"]

big_df["Month"] = big_df["Month"].astype(
    CategoricalDtype(categories=months, ordered=True)
)

sns.relplot(
    data=big_df,
    x="Month",
    y="Rainfall (mm)",
    aspect=3,
    height=4,
    hue="City",
    kind="line",
)

plt.title("Mean daily rainfall in each month since 1960 for three cities")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_304_0.png)

尽管比我们在前面章节中查看的温度数据噪声更大，但存在明显的模式。

柏林在夏季最潮湿，年初的月份非常干燥，而英国的两个城市则有一个较长的湿润期，一直持续到冬季后期。

#### 16.2.2 添加单列

为了真正研究天气模式，将温度和降雨量放在一个数据框中会很方便。让我们读入温度数据，看看如何进行：

```
weather
```

| | City | Year | Month | Day of year | Day of month | Mean temperature |
|---|---|---|---|---|---|---|
| 0 | Berlin | 1960 | January | 1 | 1 | 6.4 |
| 1 | Berlin | 1960 | January | 2 | 2 | 8.1 |
| 2 | Berlin | 1960 | January | 3 | 3 | 5.4 |
| 3 | Berlin | 1960 | January | 4 | 4 | 3.9 |
| 4 | Berlin | 1960 | January | 5 | 5 | 6 |
| ... | ... | ... | ... | ... | ... | ... |
| 63711 | London | 2018 | October | 300 | 27 | 4.9 |
| 63712 | London | 2018 | October | 301 | 28 | 7.4 |
| 63713 | London | 2018 | October | 302 | 29 | 5.8 |
| 63714 | London | 2018 | October | 303 | 30 | 6.6 |
| 63715 | London | 2018 | October | 304 | 31 | 7 |

这里我们遇到了一个现实生活中常见的问题：我们的两个数据集的行数几乎——但并非完全——相同。在这种情况下，是因为温度数据在 2018 年 10 月停止，而降雨数据在 2019 年 7 月停止。在现实世界的数据中，两个数据集之间的细微差异可能有多种原因。

由于行数不完全匹配，我们无法使用合并来组合这两个数据集。但事实上，我们不需要这样做。我们想要的是将温度数据集中的单列添加到我们的降雨数据集中。最好的方法是在 `big_df` 和我们要添加的新列上设置相同的索引。通过这样做，当我们创建新列时，pandas 将能够确定每个行应该放置哪个值。

我们将逐步进行，以便于理解。首先，我们获取温度数据集，将索引设置为城市、年份和日的组合，然后只取平均温度列：

```
# set_temp_index.py

temperatures = (
    weather
    .set_index(["City", "Year", "Day of year"])
    ["Mean temperature"]
)
temperatures
```

```
City      Year  Day of year
Berlin  1960  1            6.4
                2            8.1
                3            5.4
                4            3.9
                5            6.0
                ...
London  2018  300          4.9
                301          7.4
                302          5.8
                303          6.6
                304          7.0
Name: Mean temperature, Length: 63716, dtype: float64
```

这为我们提供了一个新的序列，其多级索引由城市/年份/日组成。重要的是，索引值是唯一的——对于每个城市、年份和日的组合，我们只有一个测量值。

接下来，我们将处理我们的大型数据框，并将索引设置为相同：

```python
# set_rain_index.py

big_df = big_df.set_index(["City", "Year", "Day of year"])
big_df
```

| | Month | Day of month | Rainfall (mm) |
|---|---|---|---|
| (Berlin, 1960, 1) | January | 1 | 4 |
| (Berlin, 1960, 2) | January | 2 | 25 |
| (Berlin, 1960, 3) | January | 3 | 0 |
| (Berlin, 1960, 4) | January | 4 | 0 |
| (Berlin, 1960, 5) | January | 5 | 104 |
| ... | ... | ... | ... |
| (London, 2019, 208) | July | 27 | 20 |
| (London, 2019, 209) | July | 28 | 0 |
| (London, 2019, 210) | July | 29 | 0 |
| (London, 2019, 211) | July | 30 | 42 |
| (London, 2019, 212) | July | 31 | 0 |

现在我们已经完成了困难的工作：我们有了一个序列和一个数据框，它们具有相同的索引。索引的值并不完全相同——我们可以通过序列和数据框的长度不同（63716 行 vs 65286 行）来判断，或者我们可以检查一下：

```python
temperatures.index.equals(big_df.index)
```

```
False
```

要将温度添加到我们的大型数据框中，我们只需像平常一样分配一个新列即可：

```python
# add_temps.py

big_df["Temperature (°C)"] = temperatures
big_df
```

| | Month | Day of month | Rainfall (mm) | Temperature (°C) |
|---|---|---|---|---|
| (Berlin, 1960, 1) | January | 1 | 4 | 6.4 |
| (Berlin, 1960, 2) | January | 2 | 25 | 8.1 |
| (Berlin, 1960, 3) | January | 3 | 0 | 5.4 |
| (Berlin, 1960, 4) | January | 4 | 0 | 3.9 |
| (Berlin, 1960, 5) | January | 5 | 104 | 6 |
| ... | ... | ... | ... | ... |
| (London, 2019, 208) | July | 27 | 20 | NaN |
| (London, 2019, 209) | July | 28 | 0 | NaN |
| (London, 2019, 210) | July | 29 | 0 | NaN |
| (London, 2019, 211) | July | 30 | 42 | NaN |
| (London, 2019, 212) | July | 31 | 0 | NaN |

通过查看数据框的前几行和后几行，我们可以看到发生了什么。Pandas 使用匹配的索引将温度插入到正确的行中，并自动为没有匹配温度值的行填充了缺失数据。

在我们使用这个数据框进行分析之前，我们可能希望将城市/年份/日索引重新转换为列：

```python
big_df = big_df.reset_index()
big_df
```

| | City | Year | Day of year | Month | Day of month | Rainfall (mm) | Temperature (°C) |
|---|---|---|---|---|---|---|---|
| 0 | Berlin | 1960 | 1 | January | 1 | 4 | 6.4 |
| 1 | Berlin | 1960 | 2 | January | 2 | 25 | 8.1 |
| 2 | Berlin | 1960 | 3 | January | 3 | 0 | 5.4 |
| 3 | Berlin | 1960 | 4 | January | 4 | 0 | 3.9 |
| 4 | Berlin | 1960 | 5 | January | 5 | 104 | 6 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 65281 | London | 2019 | 208 | July | 27 | 20 | NaN |
| 65282 | London | 2019 | 209 | July | 28 | 0 | NaN |
| 65283 | London | 2019 | 210 | July | 29 | 0 | NaN |
| 65284 | London | 2019 | 211 | July | 30 | 42 | NaN |
| 65285 | London | 2019 | 212 | July | 31 | 0 | NaN |

我们现在可以像分析任何其他数据框一样分析这个数据框。例如，降雨量和温度之间是否存在任何相关性？

```python
# temp_and_rain.py

g = sns.lmplot(
    data=big_df,
    col="City",
    x="Rainfall (mm)",
    y="Temperature (°C)",
    scatter_kws={"s": 1, "color": "lightgrey"},
    height=4,
)
g.fig.suptitle(
    "Daily rainfall vs daily temperature since 1960 for three cities", y=1.1
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_307_0.png)

对于两个英国城市来说似乎没有相关性，但在柏林，更热的日子肯定更潮湿。
通常，在连接或添加新列之后，我们要做的最后一件事是保存我们合并后的数据框：

```python
big_df.to_csv("all_weather.csv", index=False)
```

### 16.3 合并

如果我们遇到的情况比上述两种情况更复杂，那么我们需要进行合并。与连接或添加单个列不同，合并允许我们在组合两个完整数据框的同时，对过程有更大的控制权。例如，我们可以精确指定如何找到匹配的行，当有缺失行时我们想做什么，以及当有多个匹配行时我们想做什么。

为了说明合并是如何工作的，让我们回到我们的真核生物数据集：

```python
euk.head()
```

| | Species | Kingdom | Class | ... | Number of proteins | Publication year | Assembly status |
|---|---|---|---|---|---|---|---|
| 0 | Emiliania huxleyi CCMP1516 | Protists | Other Protists | ... | 38554 | 2013 | Scaffold |
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | 48265 | 2001 | Chromosome |
| 2 | Glycine max | Plants | Land Plants | ... | 71219 | 2010 | Chromosome |
| 3 | Medicago truncatula | Plants | Land Plants | ... | 41939 | 2011 | Chromosome |
| 4 | Solanum lycopersicum | Plants | Land Plants | ... | 37660 | 2010 | Chromosome |

并尝试将其与另一个数据集合并。这是一个包含一堆物种通用名称的简单文件：

```python
names = pd.read_csv("common_names.csv")
names
```

| | scientific name | common name |
|---|---|---|
| 0 | Simonsiella muelleri | Scheibenbakterien |
| 1 | Simonsiella muelleri | Scheibenbakterien Muller 1911 |
| 2 | Escherichia coli | E. coli |
| 3 | Rickettsia akari | rickettsialpox |
| 4 | Anaplasma phagocytophilum | agent of human granulocytic ehrlichiosis |
| ... | ... | ... |
| 14436 | Riboviria | RNA viruses and viroids |
| 14437 | Neoheterocotyle quadrispinata | Yotsu-toge-iban-chu |
| 14438 | Arthroleptis lameerei | Lameere's squeaker |
| 14439 | Erebia albergana | almond-eyed ringlet butterfly |
| 14440 | Berardius minimus | Kurotsuchikujira |

我们的 `names` 数据框的结构非常简单：一列是学名，一列是通用名称。我们的目标是向我们的真核生物数据框添加一个包含通用名称的新列。

为什么我们不能像温度示例那样设置索引然后添加新列呢？答案是，我们可能在这个数据集中遇到一些以前没有遇到过的情况。在我们的温度示例中，我们知道温度序列中的每个值都与降雨数据框中的恰好一行匹配，并且降雨数据框中的每一行都有一个匹配的温度值（缺失数据除外）。对于物种名称，我们有几个额外的复杂情况。并非每个学名都有匹配的通用名称，但有些会有多个通用名称。而且我们已经知道一些物种有多个基因组，所以一个通用名称可能匹配数据集中的多行。此外，名称数据框中的大多数物种根本不在基因组数据框中。

总而言之，基因组数据框中的单个基因组可以有零个、一个或多个通用名称，而名称数据框中的一个通用名称可以属于零个、一个或多个基因组。这就是合并中大部分复杂性的所在：决定当有多个匹配项和缺失数据时该怎么做。

让我们开始吧。我们需要的方法是 `merge`。我们必须明确告诉 pandas 我们想要匹配哪些列。为此，我们将调用该方法的数据框（`df`）称为*右*数据框，将作为参数传递的数据框（`names`）称为*左*数据框。这些是约定俗成的名称，仅仅基于我们编写变量的顺序。因此，对于我们的数据集，左数据框中的 **Species** 列与右数据框中的 **scientific name** 列匹配：

```python
# simple_merge.py

merged = euk.merge(names, left_on="Species", right_on="scientific name")
merged.head()
```

| Species | Kingdom | Class | ... | Assembly status | scientific name | common name |
|---|---|---|---|---|---|---|
| 0 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress |
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | thale-cress |
| 2 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress |
| 3 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | thale-cress |
| 4 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress |

我们想要在左数据框和右数据框中匹配的列作为 `left_on` 和 `right_on` 参数传递。

从输出中我们可以看到，我们得到了预期的效果；来自名称数据框的两列已被添加到基因组数据框的末尾。我们通常会删除 **scientific name** 列，因为它只是 **Species** 列的副本。

注意合并后数据框的行数有一个有趣的现象——有 3342 行，而我们开始时有 8302 行。合并只包含了具有匹配通用名称的基因组；其他的已被排除在结果之外。如果我们查看前几行：

```python
merged.head()
```

| Species | Kingdom | Class | ... | Assembly status | scientific name | common name |
|---|---|---|---|---|---|---|
| 0 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress |
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | thale-cress |
| 2 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress |
| 3 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | thale-cress |
| 4 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress |

我们可以看到另一个有趣的现象：当一个物种有多个通用名称时，我们最终得到了每个原始行的多个副本。例如，*Arabidopsis thaliana* 有两个通用名称：

```python
names[names["scientific name"] == "Arabidopsis thaliana"]
```

| scientific name | common name |
|---|---|
| 249 | Arabidopsis thaliana | mouse-ear cress |
| 250 | Arabidopsis thaliana | thale-cress |

因此，原始数据框中的每个 *Arabidopsis thaliana* 基因组在合并后的数据框中出现了两次，每个通用名称一次。

理解这种行为非常重要，所以让我们总结一下：

- 没有匹配通用名称的基因组在合并后的数据框中**缺失**
- 有多个通用名称的基因组在合并后的数据框中**重复**

如果这是我们想要的行为，那么我们的工作就完成了。然而，如果我们想要不同的输出，我们必须进一步研究 `merge`。

首先，让我们看看如何避免合并后数据框中的重复行。避免这种情况的最简单方法是确保我们的名称数据框每个学名只包含一个通用名称，我们可以通过调用 `drop_duplicates` 并告诉 pandas 我们想要避免哪些列重复来实现：names.drop_duplicates(subset=["scientific name"])

| scientific name | common name |
|---|---|
| Simonsiella muelleri | Scheibenbakterien |
| Escherichia coli | E. coli |
| Rickettsia akari | rickettsialpox |
| Anaplasma phagocytophilum | agent of human granulocytic ehrlichiosis |
| Neorickettsia risticii | equine monocytic ehrlichiosis agent |
| ... | ... |
| Riboviria | RNA viruses |
| Neoheterocotyle quadrispinata | Yotsu-toge-iban-chu |
| Arthroleptis lameerei | Lameere's squeaker |
| Erebia albergana | almond-eyed ringlet butterfly |
| Berardius minimus | Kurotsuchikujira |

这样做将我们的名称数据集大小从14,441行减少到10,479行。如果我们使用唯一的科学名称进行合并：

```python
# unique_merge.py

euk.merge(
    names.drop_duplicates(subset=["scientific name"]),
    left_on="Species",
    right_on="scientific name",
)
```

| Species | Kingdom | Class | ... | Assembly status | scientific name | common name |
|---|---|---|---|---|---|---|
| Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress |
| Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress |
| Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress |
| Arabidopsis thaliana | Plants | Land Plants | ... | Scaffold | Arabidopsis thaliana | mouse-ear cress |
| Arabidopsis thaliana | Plants | Land Plants | ... | Scaffold | Arabidopsis thaliana | mouse-ear cress |
| ... | ... | ... | ... | ... | ... | ... |
| Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |

每个基因组在合并后的数据框中只出现一次，我们只剩下1,998行——记住，这些只是具有匹配科学名称的基因组。默认情况下，调用 `drop_duplicates` 将只保留第一个通用名称，因此这就是我们最终得到的（对于 *Arabidopsis thaliana* 来说是 "mouse-ear cress"）。

如果我们想要比简单地取第一个通用名称更复杂一点的东西，我们可能可以用 pandas 来实现。例如，我们可以通过用逗号连接通用名称来为每个科学名称创建一个新的通用名称：

```python
# list_names.py

list_common_names = (
    names.groupby("scientific name")
    .apply(lambda x: ",".join(x["common name"]))
    .to_frame("common name")
    .reset_index()
)
list_common_names
```

| | scientific name | common name |
|---|---|---|
| 0 | Abagrotis alternata | mottled gray cutworm |
| 1 | Abavorana luctuosa | Malaysian frog,purple frog |
| 2 | Abbottina rivularis | Amur false gudgeon |
| 3 | Abditibacteriota | phylum FBP |
| 4 | Abelia x grandiflora | glossy abelia |
| ... | ... | ... |
| 10474 | triploid Carassius auratus red var. x Culter a... | triploid red crucian carp x topmouth culter |
| 10475 | undetermined Cottoidei 'Lake Baikal' | Baikalian cottoid fish |
| 10476 | undetermined Sciuridae 'chipmunks' | chipmunks |
| 10477 | x Hesperotropsis leylandii | Leyland cypress,Leyland-cypress |
| 10478 | x Triticosecale | triticale |

现在当我们合并时：

```python
# list_merge.py

euk.merge(list_common_names, left_on="Species", right_on="scientific name")
```

| | Species | Kingdom | Class | ... | Assembly status | scientific name | common name |
|---|---|---|---|---|---|---|---|
| 0 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 2 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 3 | Arabidopsis thaliana | Plants | Land Plants | ... | Scaffold | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 4 | Arabidopsis thaliana | Plants | Land Plants | ... | Scaffold | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 1993 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| 1994 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| 1995 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| 1996 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| 1997 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |

我们为每个具有通用名称的基因组获得一个输出行。

要放回缺失的基因组——那些没有匹配通用名称的基因组——我们需要看看 `merge` 的 `how` 参数。到目前为止，我们进行的合并一直使用默认选项，即 `'inner'`：

```python
euk.merge(
    list_common_names,
    left_on="Species",
    right_on="scientific name",
    how="inner",
)
```

| | Species | Kingdom | Class | ... | Assembly status | scientific name | common name |
|---|---|---|---|---|---|---|---|
| 0 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 2 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 3 | Arabidopsis thaliana | Plants | Land Plants | ... | Scaffold | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 4 | Arabidopsis thaliana | Plants | Land Plants | ... | Scaffold | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 1993 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| 1994 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| 1995 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| 1996 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |
| 1997 | Oryza sativa | Plants | Land Plants | ... | Contig | Oryza sativa | red rice |

这意味着我们只想保留在两个输入数据框中都存在的行。将其更改为 'left' 意味着我们想要包含左数据框中的所有行，即使那些在右数据框中没有匹配行的行。在我们的例子中，这意味着保留所有基因组，即使那些没有通用名称的基因组：

```python
euk.merge(
    list_common_names,
    left_on="Species",
    right_on="scientific name",
    how="left",
)
```

| Species | Kingdom | Class | ... | Assembly status | scientific name | common name |
|---|---|---|---|---|---|---|
| 0 | Emiliania huxleyi CCMP1516 | Protists | Other Protists | ... | Scaffold | NaN | NaN |
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 2 | Glycine max | Plants | Land Plants | ... | Chromosome | Glycine max | soybeans |
| 3 | Medicago truncatula | Plants | Land Plants | ... | Chromosome | NaN | NaN |
| 4 | Solanum lycopersicum | Plants | Land Plants | ... | Chromosome | NaN | NaN |
| ... | ... | ... | ... | ... | ... | ... |
| 8297 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | Scaffold | Saccharomyces cerevisiae | S. cerevisiae,brewer's yeast |
| 8298 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | Chromosome | Saccharomyces cerevisiae | S. cerevisiae,brewer's yeast |
| 8299 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | Chromosome | Saccharomyces cerevisiae | S. cerevisiae,brewer's yeast |
| 8300 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | Chromosome | Saccharomyces cerevisiae | S. cerevisiae,brewer's yeast |
| 8301 | Saccharomyces cerevisiae | Fungi | Ascomycetes | ... | Chromosome | Saccharomyces cerevisiae | S. cerevisiae,brewer's yeast |

这给了我们与原始基因组文件中相同数量的行。根据我们已经看到的 pandas 处理缺失数据的方式，你可能可以猜到对于没有通用名称的基因组，**common name** 列中会出现什么——它将只是缺失。

如果我们指定 `right` 而不是 `left` 会发生什么？

```python
euk.merge(
    list_common_names,
    left_on="Species",
    right_on="scientific name",
    how="right",
)
```

| Species | Kingdom | Class | ... | Assembly status | scientific name | common name |
|---|---|---|---|---|---|---|
| 0 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 1 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 2 | Arabidopsis thaliana | Plants | Land Plants | ... | Chromosome | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 3 | Arabidopsis thaliana | Plants | Land Plants | ... | Scaffold | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| 4 | Arabidopsis thaliana | Plants | Land Plants | ... | Scaffold | Arabidopsis thaliana | mouse-ear cress,thale-cress |
| ... | ... | ... | ... | ... | ... | ... |
| 11963 | NaN | <NA> | <NA> | ... | <NA> | triploid Carassius auratus red var. x Culter a... | triploid red crucian carp x topmouth culter |
| 11964 | NaN | <NA> | <NA> | ... | <NA> | undetermined Cottidae 'Lake Baikal' | Baikalian cottoid fish |
| 11965 | NaN | <NA> | <NA> | ... | <NA> | undetermined Sciuridae 'chipmunks' | chipmunks |
| 11966 | NaN | <NA> | <NA> | ... | <NA> | x Hesperotropsis leylandii | Leyland cypress,Leyland-cypress |
| 11967 | NaN | <NA> | <NA> | ... | <NA> | x Triticosecale | triticale |

现在我们将保留右数据框中的所有行，即使它们在左数据框中没有匹配行。在我们的例子中，这意味着包括所有通用名称，包括那些根本没有出现在基因组数据框中的通用名称。注意，合并后数据框中的行数实际上大于 `list_common_names` 数据框中的行数，因为某些物种（如 *Arabidopsis thaliana*）出现了多次。

对于没有匹配基因组的通用名称（如最后几行中的那些），所有其他列都填充了缺失数据。

合并的最后一个选项是 `outer`：

```python
euk.merge(
    list_common_names,
    left_on="Species",
    right_on="scientific name",
    how="outer",
)
```

| | 物种 | 界 | 纲 | ... | 组装状态 | 学名 | 俗名 |
|---|---|---|---|---|---|---|---|
| 0 | 海洋颗石藻 CCMP1516 | 原生生物 | 其他原生生物 | ... | 脚手架 | NaN | NaN |
| 1 | 拟南芥 | 植物 | 陆生植物 | ... | 染色体 | 拟南芥 | 鼠耳芥，阿拉伯芥 |
| 2 | 拟南芥 | 植物 | 陆生植物 | ... | 染色体 | 拟南芥 | 鼠耳芥，阿拉伯芥 |
| 3 | 拟南芥 | 植物 | 陆生植物 | ... | 染色体 | 拟南芥 | 鼠耳芥，阿拉伯芥 |
| 4 | 拟南芥 | 植物 | 陆生植物 | ... | 脚手架 | 拟南芥 | 鼠耳芥，阿拉伯芥 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 18267 | NaN | <NA> | <NA> | ... | <NA> | 三倍体红鲫 x 翘嘴鲌 | 三倍体红鲫 x 翘嘴鲌 |
| 18268 | NaN | <NA> | <NA> | ... | <NA> | 未定种杜父鱼科 '贝加尔湖' | 贝加尔湖杜父鱼 |
| 18269 | NaN | <NA> | <NA> | ... | <NA> | 未定种松鼠科 '花栗鼠' | 花栗鼠 |
| 18270 | NaN | <NA> | <NA> | ... | <NA> | 杂交种莱兰柏 | 莱兰柏，莱兰柏树 |
| 18271 | NaN | <NA> | <NA> | ... | <NA> | 杂交种小黑麦 | 小黑麦 |

正如你可能猜测的那样，这个选项意味着我们希望包含两个数据框的所有行，并在必要时填充缺失数据。因此，在合并后的输出中，我们既有没有俗名的基因组，也有与基因组不匹配的俗名。

对于我们的数据集，`left`（左连接）是最有意义的。我们将包含所有基因组，然后用占位符值填充缺失的俗名。这里一个有用的技巧是传递一个字典，将列名映射到我们想要填充的值，以避免同时填充基因和蛋白质数量列中的缺失值：

```
final_merge = euk.merge(
    list_common_names,
    left_on="Species",
    right_on="scientific name",
    how="left",
).fillna({"common name": "no common name"})
final_merge
```

| | 物种 | 界 | 纲 | ... | 组装状态 | 学名 | 俗名 |
|---|---|---|---|---|---|---|---|
| 0 | 海洋颗石藻 CCMP1516 | 原生生物 | 其他原生生物 | ... | 脚手架 | NaN | 无俗名 |
| 1 | 拟南芥 | 植物 | 陆生植物 | ... | 染色体 | 拟南芥 | 鼠耳芥，阿拉伯芥 |
| 2 | 大豆 | 植物 | 陆生植物 | ... | 染色体 | 大豆 | 大豆 |
| 3 | 截形苜蓿 | 植物 | 陆生植物 | ... | 染色体 | NaN | 无俗名 |
| 4 | 番茄 | 植物 | 陆生植物 | ... | 染色体 | NaN | 无俗名 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 8297 | 酿酒酵母 | 真菌 | 子囊菌 | ... | 脚手架 | 酿酒酵母 | 酿酒酵母，啤酒酵母 |
| 8298 | 酿酒酵母 | 真菌 | 子囊菌 | ... | 染色体 | 酿酒酵母 | 酿酒酵母，啤酒酵母 |
| 8299 | 酿酒酵母 | 真菌 | 子囊菌 | ... | 染色体 | 酿酒酵母 | 酿酒酵母，啤酒酵母 |
| 8300 | 酿酒酵母 | 真菌 | 子囊菌 | ... | 染色体 | 酿酒酵母 | 酿酒酵母，啤酒酵母 |
| 8301 | 酿酒酵母 | 真菌 | 子囊菌 | ... | 染色体 | 酿酒酵母 | 酿酒酵母，啤酒酵母 |

为了更容易在标签中使用俗名，我们可以通过组合物种和俗名来创建一个特殊的显示名称列：

```
display_names = (
    final_merge["Species"] + " (" + final_merge["common name"] + ")"
)
display_names
```

```
0              Emiliania huxleyi CCMP1516 (no common name)
1        Arabidopsis thaliana (mouse-ear cress,thale-cr...
2                      Glycine max (soybeans)
3              Medicago truncatula (no common name)
4            Solanum lycopersicum (no common name)
...
8297    Saccharomyces cerevisiae (S. cerevisiae,brewer...
8298    Saccharomyces cerevisiae (S. cerevisiae,brewer...
8299    Saccharomyces cerevisiae (S. cerevisiae,brewer...
8300    Saccharomyces cerevisiae (S. cerevisiae,brewer...
8301    Saccharomyces cerevisiae (S. cerevisiae,brewer...
Length: 8302, dtype: object
```

请注意，这些显示名称中有许多非常长！为了避免将它们用作标签时出现问题，一个有用的技巧是使用 pandas 的 `wrap` 字符串方法将它们拆分成多行：

```
final_merge["display_name"] = display_names.str.wrap(20)
final_merge["display_name"]
```

```
0         Emiliania huxleyi\nCCMP1516 (no common\nname)
1         Arabidopsis thaliana\n(mouse-ear\ncress,thale-...
2                   Glycine max\n(soybeans)
3         Medicago truncatula\n(no common name)
4         Solanum lycopersicum\n(no common name)
...
8297    Saccharomyces\ncerevisiae (S.\ncerevisiae,brew...
8298    Saccharomyces\ncerevisiae (S.\ncerevisiae,brew...
8299    Saccharomyces\ncerevisiae (S.\ncerevisiae,brew...
8300    Saccharomyces\ncerevisiae (S.\ncerevisiae,brew...
8301    Saccharomyces\ncerevisiae (S.\ncerevisiae,brew...
Name: display_name, Length: 8302, dtype: object
```

此方法会在适当的位置插入换行符以分割长行。现在让我们尝试使用我们的显示名称作为标签。例如，让我们选取所有基因组序列超过30个的物种，并绘制它们的GC含量百分比。

```
# display_name_plot.py

my_data = final_merge.groupby("Species").filter(lambda x: len(x) > 30)

sns.catplot(
    data=my_data,
    x="display_name",
    y="GC%",
    kind="bar",
    aspect=3,
    height=5,
    color="lightblue",
    ci="sd",
)

plt.title(
    "Mean and standard deviation of GC% for species with >30 sequenced genomes"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_314_0.png)

这种创建特殊列用作可视化标签的技术通常很有用，当然我们可以在多个图表中重复使用它。

希望这三个例子已经清楚地表明，用于组合数据集的各种工具各有其适用场景。如果我们只想向现有数据框添加单个列，那么最简单的方法是创建一个具有匹配索引的序列并直接赋值。如果我们有一组具有相同行或相同列的数据框，那么我们可以使用 `pd.concat`。而如果我们有两个需要合并并控制输出的数据框，请使用 `merge`。

### 16.4 非常大的数据集

如上所述，我们的大多数示例数据集都经过了良好的格式化，以使示例尽可能简单。同样，我们的示例数据集大多很小，以确保我们可以在不耗尽内存的情况下读取它们。当然，在现实世界中情况并非总是如此！

为了说明在 pandas 中减少内存使用的方法，我们可以选择一个太大而无法放入内存的数据集作为示例。这种方法的问题在于它完全取决于你运行这些示例的环境！因此，我们将使用本章前面创建的 *weather.csv* 文件，并用它来研究节省内存的技术，同时理解这些技术也适用于更大的文件。

我们将从使用默认值调用 `read_csv` 得到的常规版本开始：

```
weather = pd.read_csv("all_weather.csv")
weather
```

| | 城市 | 年份 | 年内天数 | 月份 | 月内天数 | 降雨量 (mm) | 温度 (°C) |
|---|---|---|---|---|---|---|---|
| 0 | 柏林 | 1960 | 1 | 一月 | 1 | 4 | 6.4 |
| 1 | 柏林 | 1960 | 2 | 一月 | 2 | 25 | 8.1 |
| 2 | 柏林 | 1960 | 3 | 一月 | 3 | 0 | 5.4 |
| 3 | 柏林 | 1960 | 4 | 一月 | 4 | 0 | 3.9 |
| 4 | 柏林 | 1960 | 5 | 一月 | 5 | 104 | 6 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 65281 | 伦敦 | 2019 | 208 | 七月 | 27 | 20 | NaN |
| 65282 | 伦敦 | 2019 | 209 | 七月 | 28 | 0 | NaN |
| 65283 | 伦敦 | 2019 | 210 | 七月 | 29 | 0 | NaN |
| 65284 | 伦敦 | 2019 | 211 | 七月 | 30 | 42 | NaN |
| 65285 | 伦敦 | 2019 | 212 | 七月 | 31 | 0 | NaN |

在我们研究减少内存的技术之前，我们首先需要一种方法来衡量数据框使用了多少内存。这里有几个不同的选项。你可能从之前的例子中注意到，`info` 在输出末尾包含了整个数据框内存使用情况的粗略估计：

```
weather.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 65286 entries, 0 to 65285
Data columns (total 7 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   City              65286 non-null  object 
 1   Year              65286 non-null  int64  
 2   Day of year       65286 non-null  int64  
 3   Month             65286 non-null  object 
 4   Day of month      65286 non-null  int64  
 5   Rainfall (mm)     64343 non-null  float64
 6   Temperature (°C)  63716 non-null  float64
dtypes: float64(2), int64(3), object(2)
memory usage: 3.5+ MB
```

我们可以通过调用 `memory_usage` 来获取逐列信息：

```
# show_mem_usage.py

weather.memory_usage()
```

| 索引 | 128 |
|---|---|
| 城市 | 522288 |
| 年份 | 522288 |
| 年内天数 | 522288 |
| 月份 | 522288 |
| 月内天数 | 522288 |
| 降雨量 (mm) | 522288 |
| 温度 (°C) | 522288 |
| 数据类型: int64 | |

输出结果以字节为单位，这有时对我们人类来说不太直观。因为输出本身是一个 Series，我们可以轻松地将其转换为千字节来查看：

```
weather.memory_usage() / 1000
```

| 索引 | 0.128 |
|---|---|
| 城市 | 522.288 |
| 年份 | 522.288 |
| 年内天数 | 522.288 |
| 月份 | 522.288 |
| 月内天数 | 522.288 |
| 降雨量 (mm) | 522.288 |
| 温度 (°C) | 522.288 |
| 数据类型: float64 | |

或者转换为兆字节：

```
weather.memory_usage() / 1_000_000
```

| 索引 | 0.000128 |
|---|---|
| 城市 | 0.522288 |
| 年份 | 0.522288 |
| 年内天数 | 0.522288 |
| 月份 | 0.522288 |
| 月内天数 | 0.522288 |
| 降雨量 (mm) | 0.522288 |
| 温度 (°C) | 0.522288 |
| 数据类型: float64 | |

从这个输出我们可以看到，计算是正确的：我们有七列，每列占用半兆字节，总共就是 `info` 估算的 3.5 兆字节。因为 `memory_usage` 的输出是一个 Series，我们甚至可以偷个懒，让 pandas 来完成计算：

```
weather.memory_usage().sum() / 1_000_000
```

| 3.656144 |
|---|

在解读 `memory_usage` 的输出时，非常重要的一点是要注意，这些测量结果**不**包括存储任何数据类型为 `object` 的值所需的空间——在我们的例子中，就是包含字符串的 **City** 和 **Month** 列。这是因为计算对象内存使用量的过程可能计算量相当大。

为了包含存储这两个列中字符串所需的内存量，我们需要传递 `deep=True` 参数。这将使我们能够更准确地测量这些数据实际占用的内存量，但代价是计算时间更长：

```
# show_real_mem_usage.py

weather.memory_usage(deep=True) / 1_000_000
```

```
索引                0.000128
城市                 4.178304
年份                 0.522288
年内天数          0.522288
月份                4.122099
月内天数         0.522288
降雨量 (mm)        0.522288
温度 (°C)     0.522288
数据类型: float64
```

当我们包含这个参数时，我们可以看到包含字符串的 **City** 和 **Month** 列各自占用了超过 4 兆字节的内存。

`info` 函数也有一个 `memory='deep'` 参数，它会告诉我们大致相同的信息：

```
weather.info(memory_usage="deep")
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 65286 entries, 0 to 65285
Data columns (total 7 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   City              65286 non-null  object
 1   Year              65286 non-null  int64 
 2   Day of year       65286 non-null  int64 
 3   Month             65286 non-null  object
 4   Day of month      65286 non-null  int64 
 5   Rainfall (mm)     64343 non-null  float64
 6   Temperature (°C)  63716 non-null  float64
dtypes: float64(2), int64(3), object(2)
memory usage: 10.4 MB
```

尽管它不会显示具体是哪些列导致了高内存占用。

现在我们有了一个可靠的方法来测量内存使用量，我们可以开始着手减少它了。

#### 16.4.1 只包含我们需要的列

减少数据框内存占用最简单的方法就是让它变小。例如，如果我们知道我们只会查看全年的天气模式，那么我们可能会决定只使用 **Year** 和 **Day of year** 列——我们根本不需要 **Month** 和 **Day of month**。我们可以在读取数据集时通过传递 `usecols` 参数来选择要包含的列：

```
# just_some_columns.py

weather = pd.read_csv(
    "all_weather.csv",
    usecols=["City", "Year", "Day of year", "Rainfall (mm)", "Temperature (°C)"]
)

print(weather.memory_usage(deep=True))
print(weather.memory_usage(deep=True).sum() / 1_000_000)
```

```
索引                128
城市                 4178304
年份                 522288
年内天数          522288
降雨量 (mm)        522288
温度 (°C)     522288
数据类型: int64
6.267584
```

这里我们通过不存储 **Month** 列节省了大量内存，将总使用量降低到略高于 6 兆字节。

#### 16.4.2 使用分类类型

**City** 列（以及我们排除之前的 **Month** 列）占用了大量内存，因为它们存储的是字符串。但这些列中唯一字符串的数量非常少——**City** 列有三个，**Month** 列有十二个。如果我们明确告诉 pandas 将这些存储为分类类型，我们可以节省大量内存，这可以通过在读取数据文件时传递一个数据类型字典来实现：

```
# categories.py

weather = pd.read_csv(
    "all_weather.csv",
    usecols=["City", "Year", "Day of year", "Rainfall (mm)", "Temperature (°C)"],
    dtype={"City": "category"},
)

print(weather.memory_usage(deep=True))
print(weather.memory_usage(deep=True).sum() / 1_000_000)
```

```
索引              128
城市             65478
年份            522288
年内天数     522288
降雨量 (mm)   522288
温度 (°C) 522288
数据类型: int64
2.154758
```

注意这如何将 **City** 列的内存使用量减少了近 100 倍。这能节省如此多内存的原因是，它允许 pandas 只存储一次城市名称字符串，然后用整数来表示不同的分类值。

**City** 列是这种内存节省的最佳情况，因为它只存储少量唯一值。对于具有许多唯一值的列，内存节省不会那么显著。例如，让我们看看真核生物数据集中的物种名称列。正如第一章所讨论的，我们目前将其存储为 `string` 数据类型，在这种形式下它占用约 66 千字节：

```
euk["Species"].memory_usage(deep=True) / 1000
```

```
66.544
```

将该列更改为分类类型会导致大小增加约十倍：

```
euk["Species"].astype('category').memory_usage(deep=True) / 1000
```

```
575.141
```

因为唯一字符串的数量并不比字符串总数少多少：

```
euk["Species"].count(), euk["Species"].nunique()
```

```
(8302, 4936)
```

所以创建分类的开销远大于节省的内存。

顺便说一句，如果我们允许 pandas 在读取数据文件时使用其默认设置，并将物种名称存储为 object：

```
pd.read_csv('eukaryotes.tsv', sep='\t', na_values=['-']).dtypes
```

```
物种                     object
界                     object
纲                       object
大小 (Mb)                   float64
GC%                         float64
基因数量             float64
蛋白质数量          float64
发表年份            int64
组装状态             object
数据类型: object
```

那么内存使用量甚至更大：

```
pd.read_csv('eukaryotes.tsv', sep='\t', na_values=['-'])['Species'].memory_usage(deep=True) / 1000
```

```
655.867
```

在未来的 pandas 版本中，为文本列分配 `string` 数据类型可能会成为默认设置。

#### 16.4.3 降低数值精度

让我们回到天气数据集。减少内存的最后一步是更改其他列的数据类型。如果我们再次查看 `info` 的输出：

```
weather.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 65286 entries, 0 to 65285
Data columns (total 5 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   City              65286 non-null  category
 1   Year              65286 non-null  int64  
 2   Day of year       65286 non-null  int64  
 3   Rainfall (mm)     64343 non-null  float64
 4   Temperature (°C)  63716 non-null  float64
dtypes: category(1), float64(2), int64(2)
memory usage: 2.1 MB
```

我们看到 **Year** 和 **Day of year** 都以 `int64` 数据类型存储，这意味着它们被存储为 64 位整数。这允许存储非常大的数字范围。我们可以轻松检查 64 位可以存储多少不同的数字——就是 2 的 64 次方：

```
2 ** 64
```

```
18446744073709551616
```

尽管我们必须除以二才能得到最大数字，因为整数也可以是负数：

```
2 ** 64 / 2
```

```
9.223372036854776e+18
```

鉴于我们知道我们的 **Year** 列只到 2019 年，我们绝对不需要如此宽的数字范围。事实上，一个 16 位整数有足够的空间来存储年份和年内天数：

```
2 ** 16 / 2
```

```
32768.0
```

所以让我们尝试将其设置为数据类型：

## reduced_precision.py

```python
weather = pd.read_csv(
    "all_weather.csv",
    usecols=["City", "Year", "Day of year", "Rainfall (mm)", "Temperature (°C)"],
    dtype={"City": "category", "Year": "int16", "Day of year": "int16"},
)

print(weather.memory_usage(deep=True))
print(weather.memory_usage(deep=True).sum() / 1_000_000)
```

```
Index                     128
City                    65478
Year                   130572
Day of year            130572
Rainfall (mm)          522288
Temperature (°C)       522288
dtype: int64
1.371326
```

如我们所见，这将内存使用量从大约 520 千字节减少到了大约 130 千字节。

找到列最高效类别的一种简单方法是使用 `astype` 将其转换为各种数据类型，然后使用 `memory_usage` 显示其占用的空间。看看当我们再次使用默认值读取天气数据，然后将 **Year** 列更改为各种不同类型时会发生什么：

```python
weather = pd.read_csv("all_weather.csv")
for data_type in ["category", "int64", "int32", "int16", "int8"]:
    usage = weather["Year"].astype(data_type).memory_usage(deep=True)
    print(data_type, usage)
```

```
category 68454
int64 522416
int32 261272
int16 130700
int8 65414
```

从输出中注意指定数据类型的一个危险：如果我们指定的数据类型太小而无法容纳我们的值，它们会被更改。在这种情况下，如果我们尝试将年份存储为 8 位整数，它们会溢出而没有警告，并留下负数年份：

```python
weather["Year"].astype("int8").head()
```

```
0   -88
1   -88
2   -88
3   -88
4   -88
Name: Year, dtype: int8
```

因为年份数量较少，将它们存储为类别比存储为 16 位整数更节省内存。对于存储一年中的天数：

```python
weather = pd.read_csv("all_weather.csv")
for data_type in ["category", "int64", "int32", "int16", "int8"]:
    usage = weather["Day of year"].astype(data_type).memory_usage(deep=True)
    print(data_type, usage)
```

```
category 143868
int64 522416
int32 261272
int16 130700
int8 65414
```

唯一值更多，因此类别没有内存优势。

所有数据类型中最节省内存的是布尔类型（在 numpy 中的名称是 `bool`）。如果我们看看本章开头那个棘手输入的例子：

```python
df = pd.read_csv(
    "awkward_input.csv",
    skiprows=11,
    na_values=["-", "missing"],
    names=my_columns,
    usecols=my_columns,
    skipfooter=1,
    decimal=",",
    thousands="_",
    comment="#",
    true_values=["True", "1", "yes", "'t'"],
    false_values=["False", "0", "no", "'f'"],
    dtype={"Is animal": np.bool, "Is plant": np.bool},
)
df.memory_usage(deep=True)
```

```
Index              128
Species         230907
Genome size      24408
GC%              24408
Genes            24408
Year             24408
Status          198320
Is animal         3051
Is plant          3051
dtype: int64
```

我们可以看到最后两列的内存使用量远低于其他列。

选择类型时的一个小复杂情况涉及缺失数据。注意 **Rainfall (mm)** 列的默认类型是 `float64` 而不是 `int64`：

```python
weather.dtypes
```

```
City                    object
Year                     int64
Day of year              int64
Month                   object
Day of month             int64
Rainfall (mm)          float64
Temperature (°C)       float64
dtype: object
```

尽管所有值都是整数：

```python
weather["Rainfall (mm)"].head()
```

```
0      4.0
1     25.0
2      0.0
3      0.0
4    104.0
Name: Rainfall (mm), dtype: float64
```

pandas 为此列选择浮点数据类型的原因是，与 **Year** 列不同，**Rainfall (mm)** 列包含缺失数据。因此，如果我们想将其存储为整数，我们必须明确选择 `Int64` 数据类型。如果我们这样做，内存使用量实际上会增加：

```python
print(weather["Rainfall (mm)"].memory_usage(deep=True) / 1_000)
print(weather["Rainfall (mm)"].astype("Int64").memory_usage(deep=True) / 1_000)
```

```
522.416
587.702
```

但如果我们使用较低精度的整数数据类型：

```python
print(weather["Rainfall (mm)"].astype("Int16").memory_usage(deep=True) / 1_000)
```

```
195.986
```

我们会得到改进。检查我们是否仍在存储相同值的一种便捷方法是获取该序列，删除缺失数据，然后使用新数据类型比较元素，并使用 Python 内置的 `all` 函数检查它们是否全部相同：

```python
all(
    weather["Rainfall (mm)"].dropna().astype("Int16")
    == weather["Rainfall (mm)"].dropna()
)
```

```
True
```

如果该表达式的输出为 `True`，我们就知道转换为新数据类型没有影响值。

#### 16.4.4 浮点数的精度

最后，我们可以对浮点数使用相同的方法。我们天气数据框中的温度列存储为 `float64`：

```python
weather["Temperature (°C)"].dtype
```

```
dtype('float64')
```

具有高精度。然而，如果我们查看实际值：

```python
weather["Temperature (°C)"].head()
```

```
0    6.4
1    8.1
2    5.4
3    3.9
4    6.0
Name: Temperature (°C), dtype: float64
```

我们看到它们只有一位小数。让我们看看是否可以通过转换为较低精度来实现，并使用与之前相同的方法测试相等性：

```python
all(
    weather["Temperature (°C)"].dropna().astype("float32")
    == weather["Temperature (°C)"].dropna()
)
```

```
False
```

`False` 输出表明转换为 `float32` 会改变值。但改变多少？我们可以通过取两种数据类型的差值，使用 `np.abs` 将其转换为绝对值，然后取最大值来检查：

```python
max(
    np.abs(
        weather["Temperature (°C)"]
        - weather["Temperature (°C)"].astype("float32")
    )
)
```

```
7.629394538355427e-07
```

这告诉我们，通过将温度从 `float64` 转换为 `float32`，我们最多会改变 0.0000007 度。考虑到原始测量的精度水平，这可能是一个很好的权衡！即使将温度转换为最低浮点精度级别：

```python
max(
    np.abs(
        weather["Temperature (°C)"]
        - weather["Temperature (°C)"].astype("float16")
    )
)
```

```
0.006250000000001421
```

最大不准确度为 0.006 度，这可能是可以接受的。内存节省是显著的：

```python
print(weather["Temperature (°C)"].memory_usage(deep=True) / 1_000)
print(
    weather["Temperature (°C)"].astype("float16").memory_usage(deep=True)
    / 1_000
)
```

```
522.416
130.7
```

当我们确定了合适的列及其数据类型后，我们可以将这些值插入到 `read_csv` 的最终版本中：

```python
# final_memory_save.py

weather = pd.read_csv(
    "all_weather.csv",
    usecols=[
        "City",
        "Year",
        "Day of year",
        "Rainfall (mm)",
        "Temperature (°C)",
    ],
    dtype={
        "City": "category",
        "Year": "int16",
        "Day of year": "int16",
        "Rainfall (mm)": "Int16",
        "Temperature (°C)": "float16",
    },
)

weather.info(memory_usage="deep")
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 65286 entries, 0 to 65285
Data columns (total 5 columns):
 #   Column            Non-Null Count  Dtype     
---  ------            --------------  -----     
 0   City              65286 non-null  category  
 1   Year              65286 non-null  int16     
 2   Day of year       65286 non-null  int16     
 3   Rainfall (mm)     64343 non-null  Int16     
 4   Temperature (°C)  63716 non-null  float16   
dtypes: Int16(1), category(1), float16(1), int16(2)
memory usage: 637.9 KB
```

数据集占用的总内存从大约十兆字节减少到了刚刚超过 600 千字节。

#### 16.4.5 最终内存与峰值内存

在讨论内存使用时，我们必须记住的一个因素是，峰值内存需求可能远大于数据框在内存中的最终大小。精确测量很困难，但无论最终数据框的大小如何，pandas 使用的内存是数据文件大小的五到十倍并不罕见。因此，不要陷入这样的陷阱：认为因为你有足够的内存来存储完整的数据框，所以你一开始就有足够的内存来读取它！峰值内存问题最好通过分块处理输入文件来解决。

#### 16.4.6 分块输入数据

处理太大而无法放入内存的文件的最后一个选项是分块读取，而不是一次性全部读取。这种方法并非适用于所有问题，但如果我们能以某种方式构建代码，使其独立处理输入文件的每个部分，那么我们就可以有效地读取任意大的输入文件。

一个经典的例子是过滤。让我们想象一下，我们想找到数据集中所有非常潮湿的日子——降雨量大于 100mm 的行。将整个数据集放在内存中，问题很容易：

```python
weather = pd.read_csv("all_weather.csv")
rainy_days = weather[weather["Rainfall (mm)"] > 100]
```

毫不奇怪，仅存储潮湿日子所需的内存量：

```python
rainy_days.info(memory_usage="deep", verbose=False)
```

```
<class 'pandas.core.frame.DataFrame'>
Int64Index: 2413 entries, 4 to 65280
Columns: 7 entries, City to Temperature (°C)
dtypes: float64(2), int64(3), object(2)
memory usage: 412.7 KB
```

远小于存储整个数据集所需的内存（400 KB 对比 10 MB）：

```python
weather.info(memory_usage="deep", verbose=False)
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 65286 entries, 0 to 65285
Columns: 7 entries, City to Temperature (°C)
dtypes: float64(2), int64(3), object(2)
memory usage: 10.4 MB
```

假设我们正在一台内存足以存储潮湿日子但不足以存储完整数据集的机器上工作（想象数据集大一千倍，而我们有一台 8GB 内存的笔记本电脑）。我们需要一种方法来找到过滤后的行，而无需将整个数据集保存在内存中。解决方案是使用 `read_csv` 的 `chunksize` 参数，它将给我们一个迭代器，一次读取那么多行。让我们尝试使用10,000行的块大小。我们将打印每个块中的行数，以及以兆字节为单位的总内存使用量：

```python
# chunk_mem.py

for chunk in pd.read_csv("all_weather.csv", chunksize=10000):
    print(len(chunk), chunk.memory_usage(deep=True).sum() / 1_000_000)
```

```
10000 1.661572
10000 1.661536
10000 1.686056
10000 1.691777
10000 1.671863
10000 1.661825
5286 0.878134
```

我们看到每个块是10,000行，占用约1.6兆字节。例外的是最后一个块；因为文件中的总行数不能被10,000整除，所以我们在末尾得到一个较小的部分块。如果我们将数据集和块大小都扩大一千倍，那么这个过程将只需要大约1.7千兆字节的RAM——我们的理论8千兆字节笔记本电脑可以轻松处理。

现在我们可以进行实际处理了。在循环内部，我们处理的数据框与完整数据集具有完全相同的结构，因此我们可以简单地重复我们的过滤操作：

```python
# chunk_filter.py

for chunk in pd.read_csv("all_weather.csv", chunksize=10000):
    chunk_rainy_days = chunk[chunk["Rainfall (mm)"] > 100]
    print(f"found {len(chunk_rainy_days)} rainy days")
```

```
found 330 rainy days
found 346 rainy days
found 343 rainy days
found 450 rainy days
found 372 rainy days
found 367 rainy days
found 205 rainy days
```

为了最终获得完整的雨天集合，我们所要做的就是将所有过滤后的块附加到一个列表中，然后在最后使用`pd.concat`将它们连接在一起：

```python
# chunk_concat.py

chunk_rainy_days_list = []

for chunk in pd.read_csv("all_weather.csv", chunksize=10000):
    chunk_rainy_days = chunk[chunk["Rainfall (mm)"] > 100]
    chunk_rainy_days_list.append(chunk_rainy_days)

all_chunk_rainy_days = pd.concat(chunk_rainy_days_list)
all_chunk_rainy_days.head()
```

| | City | Year | Day of year | Month | Day of month | Rainfall (mm) | Temperature (°C) |
|---|---|---|---|---|---|---|---|
| 4 | Berlin | 1960 | 5 | January | 5 | 104.0 | 6.0 |
| 164 | Berlin | 1960 | 165 | June | 13 | 164.0 | 19.2 |
| 169 | Berlin | 1960 | 170 | June | 18 | 144.0 | 20.2 |
| 184 | Berlin | 1960 | 185 | July | 3 | 159.0 | 11.5 |
| 189 | Berlin | 1960 | 190 | July | 8 | 164.0 | 18.4 |

最后，我们可以检查使用这种方法得到的数据框是否与过滤整个数据集得到的结果完全相同：

```python
rainy_days.equals(all_chunk_rainy_days)
```

```
True
```

对于某些分块处理操作，我们需要稍微复杂一些的代码。假设我们想统计每个月发生多少个雨天。我们可以对雨天数据的**Month**列使用`value_counts`，然后将结果转换为字典：

```python
# chunk_months.py

for chunk in pd.read_csv("all_weather.csv", chunksize=10000):
    chunk_rainy_days = chunk[chunk["Rainfall (mm)"] > 100]
    print(chunk_rainy_days["Month"].value_counts().to_dict())
```

```
{'August': 52, 'June': 51, 'May': 39, 'July': 32, 'September': 29, 'November': 26, 'April': 23, 'December': 20, 'March': 17, 'October': 15, 'February': 14, 'January': 12}
{'July': 58, 'August': 45, 'June': 44, 'May': 43, 'September': 28, 'November': 22, 'October': 22, 'December': 22, 'January': 20, 'March': 18, 'February': 14, 'April': 10}
{'July': 44, 'August': 44, 'October': 37, 'September': 33, 'June': 33, 'November': 32, 'May': 24, 'January': 22, 'December': 21, 'March': 19, 'February': 19, 'April': 15}
{'August': 53, 'October': 51, 'July': 49, 'September': 46, 'January': 42, 'December': 41, 'November': 37, 'June': 35, 'May': 27, 'March': 25, 'February': 24, 'April': 20}
{'July': 45, 'November': 43, 'June': 42, 'September': 38, 'August': 36, 'October': 34, 'December': 34, 'March': 24, 'May': 21, 'February': 20, 'April': 19, 'January': 16}
{'October': 50, 'May': 36, 'August': 35, 'September': 35, 'January': 34, 'November': 31, 'June': 31, 'December': 30, 'July': 28, 'April': 27, 'March': 17, 'February': 13}
{'November': 30, 'August': 21, 'January': 20, 'May': 20, 'June': 18, 'July': 16, 'October': 16, 'December': 16, 'September': 15, 'April': 12, 'February': 11, 'March': 10}
```

但是，为了存储所有块的总计数，我们需要一个存在于循环外部的数据结构，我们可以用它来累加计数。对于我们的示例，最简单的方法是创建一个空字典，然后用它来存储所有计数的运行总计：

```python
# chunk_dict.py

month_counts = {}

for chunk in pd.read_csv("all_weather.csv", chunksize=10000):
    chunk_rainy_days = chunk[chunk["Rainfall (mm)"] > 100]
    for month, count in (
        chunk_rainy_days["Month"].value_counts().to_dict().items()
    ):

        # 查找该月份的当前计数，如果是我们第一次看到该月份，则默认为零
        current_month_count = month_counts.get(month, 0)

        # 存储更新后的计数，即当前计数加上此块的计数
        month_counts[month] = current_month_count + count
month_counts
```

```
{'August': 286,
 'June': 254,
 'May': 210,
 'July': 272,
 'September': 224,
 'November': 221,
 'April': 126,
 'December': 184,
 'March': 130,
 'October': 225,
 'February': 115,
 'January': 166}
```

通常，依赖分块的代码总会在循环外部有某种数据结构来累积我们正在寻找的结果。在我们之前的过滤示例中，它是保存过滤行的列表；这里它是一个字典。对于其他问题，它可能是从输出文件到单个整数的任何东西。

#### 16.4.7 其他选项

如果你经常处理大到无法放入内存的数据文件，那么可能是时候考虑使用另一个工具了。适当的讨论超出了本书的范围，但有两个这样的工具值得一提。**Dask**是一个并行计算库，它提供与pandas相同的接口，但用于存储在磁盘上而非内存中的数据集，并且通常是并行处理的。如果你已经熟悉pandas，这是一个不错的选择，因为你不必学习一套新的方法。这是数据科学中一个活跃的研究领域，因此可以期待快速发展。

一个更彻底的选择是完全脱离Python生态系统，转而使用数据库（例如**postgresql**）。数据库系统旨在处理真正庞大的数据集，一种通常效果很好的方法是将我们的数据存储在关系数据库中，然后编写Python代码来查询数据库以找到我们所需的信息。

## 17 使用FacetGrid布局小多图

在本书的第二部分，我们相当全面地浏览了seaborn，并看到了各种可用的不同图表类型。在本章中，我们将探讨一些特定情况，在这些情况下，我们之前看到的技术将不太适用。

### 17.1 使用任意图表类型的小多图

在涵盖seaborn的章节中，我们看到了两个能够通过使用`row`、`col`和`hue`参数来表示数据框中的不同列来创建多个图表的函数。为了便于讨论，我们将`hue`视为绘制多个碰巧共享相同轴的数据集的另一个例子。回顾一下：`relplot`可以绘制多个散点图和折线图：

```python
g = sns.relplot(
    data=euk[euk["Class"].isin(["Birds", "Fishes"])].dropna(),
    x="Number of genes",
    y="Number of proteins",
    col="Class",
    hue="Assembly status",
)
g.fig.suptitle(
    "Number of genes vs. Number of proteins for bird and fish genomes\nin different assembly status",
    y=1.1,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_328_0.png)

而`catplot`可以绘制多个条形图、小提琴图、箱线图、箱线图、箱线图、条形图和点图（所有显示类别之间分布的图表）：

```python
g = sns.catplot(
    data=euk[euk["Class"].isin(["Birds", "Fishes"])].dropna(),
    x="Assembly status",
    y="Number of genes",
    kind="box",
    col="Class",
)
g.fig.suptitle(
    "Distribution of number of genes in bird and fish genomes\nin different assembly status",
    y=1.1,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_329_0.png)

#### 17.1.1 直接使用`FacetGrid`

如果我们想使用一个不理解`row`、`col`和`hue`的绘图函数来制作小多图，会发生什么？例如，让我们以我们讨论的第一个函数`distplot`为例，尝试为每个动物类别绘制一个单独的GC直方图。尝试传递`col`和`col_wrap`参数，就像我们为`relplot`所做的那样：

```python
sns.distplot(
    euk[euk["Class"].isin(["Roundworms", "Flatworms", "Insects"])]["GC%"],
    col="Class",
    col_wrap=3,
)
```

这行不通。我们得到一个错误：`distplot() got an unexpected keyword argument 'col'`。

相反，我们需要利用seaborn的`FacetGrid`对象。这是一个出色的API设计，它允许我们将制作小多图所涉及的两个过程分开：**将数据分成组**和**绘制每个组**。

使用`FacetGrid`绘制小多图是一个两步过程。首先，我们使用`row`、`col`和`hue`参数调用`FacetGrid`。`FacetGrid`函数也是我们设置图表各种方面的地方，这些方面不限于单一图表类型——我们使用`height`和`aspect`设置大小和形状，设置`palette`参数，并决定我们希望行、列和颜色的排列顺序。这实际上会生成一个没有任何实际绘图的空网格：

```python
# make_grid.py

sns.FacetGrid(
    data=euk[euk["Class"].isin(["Roundworms", "Flatworms", "Insects"])],
    col="Class",
    col_wrap=3,
    aspect=1,
    height=4,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_330_0.png)

接下来，我们在生成的对象上调用 `map` 函数。`map` 的第一个参数是我们想要用来绘制每个图的函数名称。接下来的参数是我们想要使用的值的列，任何关键字参数都会传递给绘图函数。

让我们看看当我们要求网格为每个组运行 `distplot`，使用 `gc` 列的值并添加一个样式参数时会发生什么：

```python
# grid_histogram.py

# 首先布局网格
g = sns.FacetGrid(
    data=euk[euk["Class"].isin(["Roundworms", "Flatworms", "Insects"])],
    col="Class",
    aspect=1,
    height=4,
)

# 然后绘制图表
g.map(
    sns.distplot,  # 这是将绘制每个图表的函数
    "GC%",  # 这是我们想要绘制的列
    color="purple",  # 这是传递给 distplot 的额外参数
)
g.fig.suptitle("Distribution of GC% for each animal class", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_331_0.png)

尽管这个两步过程起初可能看起来有点笨拙，但它实际上非常灵活，因为这意味着我们的网格布局逻辑是完全可重用的。如果我们现在想为每个动物类绘制一个显示 GC 与基因数量的 KDE 图，我们可以保持 `FacetGrid` 调用完全不变，只需更改 `map` 的调用：

```python
# grid_kdeplot.py

# 首先布局网格
g = sns.FacetGrid(
    data=euk[euk["Class"].isin(["Roundworms", "Flatworms", "Insects"])],
    col="Class",
    aspect=1,
    height=4,
)

# 然后绘制图表
g.map(
    sns.kdeplot,
    "GC%",
    "Number of genes",
    cmap="OrRd",
    shade=True,
    shade_lowest=False,
)

g.fig.suptitle(
    "Density plot of GC% versus number of predicted genes for different animal classes",
    y=1.05,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_332_0.png)

为了实际绘制 KDE 图，我们直接使用 `kdeplot` 而不是像之前那样使用 `jointplot`，因为我们不想绘制边际直方图。请注意，在上面的代码中，我们需要传递 X 和 Y 列名，以及一些美学参数。

#### 17.1.2 使用自定义函数进行映射

对于非常简单的情况，像上面那样使用 `map` 并将绘图函数所需的参数直接传递给 `map` 是可以的。但正如你在上面的例子中看到的，当我们想要对图表有更多控制时，它就变得有点笨拙了。

除了非常简单的例子，通常最好编写一个函数，该函数接收单个图表的数据并实际进行绘图。数据框将始终通过一个名为 `data` 的关键字参数传递，颜色通过一个名为 `color` 的关键字参数传递。如果我们使用了 `FacetGrid` 的 `hue` 参数，那么我们的函数还需要接受一个名为 `label` 的关键字参数。

让我们看看这是如何工作的。首先，我们将编写一个函数，该函数接收一个数据框和一个颜色，并绘制单个图表：

```python
# plot_single.py

def plot_gc_genes_contourmap(data, color):
    sns.kdeplot(
        data.dropna()["GC%"],
        data.dropna()["Number of genes"],
        cmap="OrRd",
        shade=True,
        shade_lowest=False,
    )
```

请注意，尽管我们的函数接受一个 `color` 参数，但在绘制图表时它实际上并没有使用它。

现在我们可以尝试在整个数据集上调用我们的函数。由于我们知道 `color` 参数永远不会被使用，我们可以直接传递 `None`：

```python
plot_gc_genes_contourmap(euk, None)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_333_0.png)

一旦我们对图表的外观感到满意，我们就可以像以前一样设置 `FacetGrid`，但不是调用 `map`，而是调用 `map_dataframe` 并给出我们的函数名：

```python
# grid_function.py

# 首先布局网格
g = sns.FacetGrid(
    data=euk[euk["Class"].isin(["Roundworms", "Flatworms", "Insects"])],
    col="Class",
    aspect=1,
    height=4,
)

g.map_dataframe(plot_gc_genes_contourmap)
g.set_axis_labels("GC%", "Number of genes")

g.fig.suptitle(
    "Density plot of GC% versus number of predicted genes for different animal classes",
    y=1.05,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_333_1.png)

请注意，`map_dataframe` 会移除各个图表的轴标签，因为我们只需要在边缘显示它们，所以我们必须使用 `set_axis_labels` 显式设置它们。

这看起来像是为了获得我们之前看到的相同图表而做了很多额外的工作！但现在我们用一个函数控制了一切，我们可以做一些仅使用 `map` 很难做到的事情。我们可以有效地为每个单独的图表运行任意代码。

例如，假设我们想在每个等高线图上叠加一条回归线。我们可以回到我们的函数定义，添加一个调用 `regplot` 来绘制回归线，并在单个图表上进行测试：

```python
# custom_regression.py

def plot_gc_genes_contourmap(data, color):

    # 首先绘制等高线图
    sns.kdeplot(
        data.dropna()["GC%"],
        data.dropna()["Number of genes"],
        cmap="OrRd",
        shade=True,
        shade_lowest=False,
    )

    # 然后只绘制回归线
    # 没有置信区间
    sns.regplot(
        data=data,
        x="GC%",
        y="Number of genes",
        scatter=None,
        ci=None,
        color="lightblue",
    )

plot_gc_genes_contourmap(euk, None)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_334_0.png)

尽管两个绘图函数 - `kdeplot` 和 `regplot` - 具有完全不同的参数和选项，但这都能工作，因为我们可以在函数内部分别调用它们。现在，当我们将函数映射到 FacetGrid 时：

```python
# grid_custom_regression.py

# 首先布局网格
g = sns.FacetGrid(
    data=euk[euk["Class"].isin(["Roundworms", "Flatworms", "Insects"])],
    col="Class",
    aspect=1,
    height=4,
)

g.map_dataframe(plot_gc_genes_contourmap)
g.set_axis_labels("GC%", "Number of genes")

g.fig.suptitle(
    "Density plot and linear regression of GC% versus number of predicted genes\n for different animal classes",
    y=1.1,
)
None
```

![](img/60e99b1546ef4b03aa6b756179ce8661_335_0.png)

我们得到了自定义的等高线加回归图，在数据的每个子集中重复出现。

再举一个例子，只是为了强调这一点。因为在我们的函数中，我们可以访问整个数据框，而不仅仅是正在绘制的值，所以我们可以使用我们已经知道的所有 pandas 工具。让我们在函数中添加一些代码，通过按大小排序找到 5 个最大的基因组，然后只绘制这 5 个的散点图：

```python
# custom_overlay.py

def plot_gc_genes_contourmap(data, color):
    sns.kdeplot(
        data.dropna()["GC%"],
        data.dropna()["Number of genes"],
        cmap="OrRd",
        shade=True,
        shade_lowest=False,
    )

    biggest = data.dropna().sort_values("Size (Mb)").tail(5)

    sns.scatterplot(
        data=biggest, x="GC%", y="Number of genes", color="darkgreen"
    )

plot_gc_genes_contourmap(euk, None)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_336_0.png)

我们再次设计了一种自定义的等高线加最大基因组图，使用 FacetGrid 让我们能够轻松地绘制它的小倍数图：

```python
# grid_custom_overlay.py

# 首先布局网格
g = sns.FacetGrid(
    data=euk[euk["Class"].isin(["Roundworms", "Flatworms", "Insects"])],
    col="Class",
    aspect=1,
    height=4,
)

g.map_dataframe(plot_gc_genes_contourmap)
g.set_axis_labels("GC%", "Number of genes")

g.fig.suptitle(
    "Density plot of GC% versus number of predicted genes plus 5 largest genomes\n for different animal classes",
    y=1.1,
)
None
```

![](img/60e99b1546ef4b03aa6b756179ce8661_336_1.png)

这种 API 设计的美妙之处在于代码中的职责分离。`FacetGrid` 负责将数据集拆分成组，确定图表的布局、尺寸和宽高比，并设置调色板。绘图函数负责接收数据的一个子集并绘制相应的图表。这种方法非常适合代码重用。例如，通过更改 `FacetGrid`，我们可以轻松地将相同的自定义图表类型应用于数据的不同子集：

```python
# large_grid_overlay.py

# 首先布局网格
g = sns.FacetGrid(
    data=euk[
        (euk["Class"].isin(["Ascomycetes", "Basidiomycetes"]))
        & (euk["Publication year"].between(2010, 2013))
    ].dropna(),
    row="Class",
    col="Publication year",
    aspect=1,
    height=3,
)

g.map_dataframe(plot_gc_genes_contourmap)
g.set_axis_labels("GC%", "Number of genes")

# 我们需要带换行符的标题，否则它们会太长
g.set_titles("{row_name}\n{col_name}")

g.fig.suptitle(
    """2010年至2015年间发表的真菌纲的
预测基因数量加5个最大基因组的GC%密度图""",
    y=1.15,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_337_0.png)

#### 17.1.3 使用色调进行映射

在上面的例子中，我们的绘图函数实际上从未使用过 `color` 参数，尽管它必须接受该参数。现在让我们看一个确实使用颜色的例子。回想一下我们用 seaborn 制作的最早的复杂图表之一——一个显示每个界基因组中 GC% 分布的 KDE 图。为了绘制该图，我们不得不在循环中调用绘图函数 `distplot`，并使用 pandas 进行一些过滤：

```python
plt.figure(figsize=(8, 4))

for kingdom in euk["Kingdom"].unique():
    one_kingdom = euk[euk["Kingdom"] == kingdom]
    sns.distplot(one_kingdom["GC%"].dropna(), hist=False, label=kingdom)

plt.title(
    "Distribution of GC percentage for genomes\nbelonging to different kingdoms"
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_338_0.png)

现在我们了解了 `FacetGrid`，就可以更轻松地绘制此图了。就像我们之前的例子一样，我们将首先编写一个函数，该函数接收一个数据框、一个颜色和一个标签，并生成单个图表，然后进行测试：

```python
# draw_one_distribution.py

def draw_distribution(data, color, label):
    sns.distplot(data["GC%"].dropna(), hist=False, label=label, color=color)

draw_distribution(euk, "red", "all genomes")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_339_0.png)

这里的代码相当简单：我们需要做的就是提取要绘制的列并将其传递给 `distplot`，传递 `color` 和 `label` 参数，并添加 `hist=False` 以抑制柱状图。
现在，为了创建我们之前的图表，我们仅使用 `hue` 设置 `FacetGrid`，并使用 `map_dataframe` 调用我们的函数：

```python
# grid_distribution.py

g = sns.FacetGrid(data=euk, hue="Kingdom", aspect=2, height=4)

g.map_dataframe(draw_distribution)
g.set_axis_labels("GC%")
g.add_legend()
g.fig.suptitle(
    "Distribution of GC percentage for genomes\nbelonging to different kingdoms",
    y=1.1,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_340_0.png)

因为我们没有使用 `row` 或 `col`，所以我们得到一个图表，因此将其视为网格可能看起来有些奇怪。但它仍然在绘制多个数据集——只是它们恰好是通过颜色而不是行或列来分隔的。请注意，我们必须使用 `add_legend` 手动向图表添加图例，因为颜色现在很重要。

一旦我们设置好了绘图函数，我们只需更改对 `FacetGrid` 的调用，就可以将其用于许多不同类型的图表。例如，我们可以过滤数据以仅查看真菌基因组，为每年制作单独的图表，并更改调色板：

```python
# complex_grid_distribution.py

data = euk[
    (euk["Kingdom"] == "Fungi") & (euk["Publication year"].between(2010, 2017))
]

g = sns.FacetGrid(
    data=data,
    hue="Class",
    col="Publication year",
    col_wrap=4,
    aspect=1,
    height=3,
    palette="Set2",
)

g.map_dataframe(draw_distribution)
g.set_axis_labels("GC%")
g.add_legend()
g.fig.suptitle(
    "Distribution of GC percentage for fungal genomes in different classes\nfor years between 2010 and 2017",
    y=1.1,
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_341_0.png)

最终得到一个非常不同的图表。但请注意，它使用的是完全相同的 `draw_distribution` 函数来进行实际绘图。

#### 17.1.4 使用热力图进行映射

在 `FacetGrid` 中使用的最棘手的图表类型是热力图或聚类图。举个例子，让我们使用上一章中整理的天气数据，并设置分类月份：

```python
# set_up_weather.py

weather = pd.read_csv("all_weather.csv")

from pandas.api.types import CategoricalDtype

months = ["January", "February", "March", "April", "May", "June", "July",
          "August", "September", "October", "November", "December"]

weather["Month"] = weather["Month"].astype(
    CategoricalDtype(categories=months, ordered=True)
)
weather.head()
```

| | City | Year | Day of year | Month | Day of month | Rainfall (mm) | Temperature (°C) |
|---|---|---|---|---|---|---|---|
| 0 | Berlin | 1960 | 1 | January | 1 | 4.0 | 6.4 |
| 1 | Berlin | 1960 | 2 | January | 2 | 25.0 | 8.1 |
| 2 | Berlin | 1960 | 3 | January | 3 | 0.0 | 5.4 |
| 3 | Berlin | 1960 | 4 | January | 4 | 0.0 | 3.9 |
| 4 | Berlin | 1960 | 5 | January | 5 | 104.0 | 6.0 |

假设我们想生成一个热力图网格，每个月一个。每个单独的热力图将显示每个城市每年的平均温度。我们将分三个步骤来解决这个问题。首先，我们必须弄清楚如何将数据转换为适合绘图的正确宽格式：

```python
(weather.groupby(["City", "Year"])["Temperature (°C)"].mean().unstack(1))
```

| Year | 1960 | 1961 | 1962 | ... | 2017 | 2018 | 2019 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **City** | | | | | | | |
| Berlin | 9.366120 | 9.829041 | 8.222192 | ... | 10.712055 | 13.064474 | NaN |
| Edinburgh | 8.916944 | 9.002192 | 8.158333 | ... | NaN | NaN | NaN |
| London | 10.617760 | 10.989041 | 9.396712 | ... | 12.343562 | 13.392434 | NaN |

接下来，我们编写一个函数，该函数接收一个数据框，将其转换为宽格式，然后绘制单个热力图。像往常一样，我们可以通过绘制整个数据框来测试该函数，即使生成的图表没有意义，因为它混合了所有十二个月的测量值：

```python
# plot_single_heatmap.py

def plot_temperature(data, color):
    sns.heatmap(
        data.groupby(["City", "Year"])["Temperature (°C)"]
        .mean()
        .unstack(1)
        .sort_index(ascending=False),
        cmap="hot",
    )

plot_temperature(weather, None)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_342_0.png)

请注意，数据转换必须在函数内部进行，因为 `FacetGrid` 只能处理长格式的数据。我们不会在函数中担心热力图的大小或形状——这些最终都将由 `FacetGrid` 控制。

现在让我们看看当使用月份作为列创建 `FacetGrid` 并映射我们的函数时会发生什么：

```python
# grid_heatmap.py

g = sns.FacetGrid(weather, col="Month", col_wrap=4, aspect=2, height=2)

g.map_dataframe(plot_temperature)

g.fig.suptitle("Mean monthly temperature for three cities by year", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_343_0.png)

正如我们想要的，我们得到了一个热力图网格。这里出现的一个问题是，因为温度刻度是使用颜色条而不是坐标轴设置的，seaborn 无法在图表之间同步它们。在我们的图中，每个热力图都有不同的颜色比例，使得比较月份变得非常困难。解决方案是在函数中显式设置最小值和最大值：

```python
# grid_heatmap_scale.py

def plot_temperature(data, color):
    sns.heatmap(
        data.groupby(["City", "Year"])["Temperature (°C)"]
        .mean()
        .unstack(1)
        .sort_index(ascending=False),
        vmin=-10,
        vmax=30,
        cmap="hot",
    )

g = sns.FacetGrid(weather, col="Month", col_wrap=4, aspect=2, height=1.5)

g.map_dataframe(plot_temperature)

g.fig.suptitle("Mean monthly temperature for three cities by year", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_343_1.png)

具备一定编程经验的读者可能会不喜欢函数中硬编码的最低和最高温度值。使用上面的代码，如果我们想尝试不同的最低和最高温度值，就必须编辑函数。更优雅的做法是将最小值和最大值作为函数的参数：

```python
# plot_with_args.py

def plot_temperature(data, color, vmin, vmax):
    sns.heatmap(
        data.groupby(["City", "Year"])["Temperature (°C)"]
        .mean()
        .unstack(1)
        .sort_index(ascending=False),
        vmin=vmin,
        vmax=vmax,
        cmap="hot",
    )
```

我们可以通过将它们作为关键字参数传递给 `map_dataframe` 来传入这些值。这使我们能够，例如，直接从数据中确定最小值和最大值：

```python
# grid_with_args.py

g = sns.FacetGrid(weather, col="Month", col_wrap=4, aspect=2, height=1.5)

g.map_dataframe(
    plot_temperature,
    vmin=weather["Temperature (°C)"].min(),
    vmax=weather["Temperature (°C)"].max(),
)

g.fig.suptitle("Mean monthly temperature for three cities by year", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_344_0.png)

最后，我们可能希望避免为每个图重复颜色标尺，而只显示一次。这需要做一点额外的工作。我们必须为函数添加一个颜色条轴参数，该参数将传递给 `heatmap` 以确定颜色条的绘制位置：

```python
# plot_with_cbar.py

def plot_temperature(data, color, vmin, vmax, cbar_axis):
    sns.heatmap(
        data.groupby(["City", "Year"])["Temperature (°C)"]
        .mean()
        .unstack(1)
        .sort_index(ascending=False),
        vmin=vmin,
        vmax=vmax,
        cmap="hot",
        cbar_ax=cbar_axis,
    )
```

然后在设置网格的代码部分，我们必须显式地为颜色条创建一个新的轴。`add_axes` 的参数是一个坐标列表，分别设置轴距离左边的距离、距离底部的距离、宽度和高度，所有值都以整个图形尺寸的分数表示。

我们将把颜色条放在热图的右侧，将其放置在距离左边 1.05 个单位处，并使其宽度为整个图形宽度的 0.02。我们将使其高度为整个图形高度的 0.6，并通过将其放置在距离底部 0.2 个单位处来使其垂直居中。

```python
# grid_with_cbar.py

g = sns.FacetGrid(weather, col="Month", col_wrap=4, aspect=2, height=1.5)

cbar_ax = g.fig.add_axes(
    [
        1.05,  # 距离图形左边的距离
        0.2,   # 距离图形底部的距离
        0.02,  # 轴的宽度
        0.6,   # 轴的高度
    ]
)

g.map_dataframe(
    plot_temperature,
    vmin=weather["Temperature (°C)"].min(),
    vmax=weather["Temperature (°C)"].max(),
    cbar_axis=cbar_ax,
)

g.fig.suptitle(
    "Mean daily temperature in three cities between 1960 and 2017", y=1.1
)
g.fig.suptitle("Mean monthly temperature for three cities by year", y=1.05)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_345_0.png)

生成此图所需的代码无疑是我们见过的最复杂的代码之一，但它并不太难理解，因为每个部分都有明确的职责。

## 18 意外行为

在本书中，我们依赖 pandas、seaborn、numpy 和 matplotlib 等包来完成数据处理和绘制图表的工作。由于这些包是大型、复杂的代码，并且处于持续开发中，因此存在不少它们不按我们预期工作的情况。我们不会将这些称为“错误”——这实际上是包维护者需要做出的决定——而是将它们称为“意外行为”。

在本章中，我们将探讨在工作中使用这些包时最可能遇到的意外行为。我们将依次考虑每个包，并针对每个示例研究其原因并尝试找到解决方法。我们将考虑的所有包都有公开可用的问题跟踪器，因此在可能的情况下，我们会找到描述该问题的 issue 链接，以便我们可以监控修复进展。

如果你发现这些问题影响了你的代码，订阅关于它们的通知可能会很有用。在撰写本文时，我们将讨论的四个包的问题跟踪器都托管在 Github 上，因此订阅只需点击 issue 页面右侧的“Subscribe”按钮即可。

### 18.1 groupby 中缺失的组

这是我们在处理分类数据时最常遇到的问题，也是最难解释的问题之一。让我们先回顾一下 groupby 的工作原理。如果我们按列名分组，那么 groupby 会通过获取该列中的唯一值来确定组标签。因此，如果我们按 kingdom 分组，我们将为 kingdom 列中的每个唯一值获得一个组：

```python
euk.groupby("Kingdom").size()
```

```
Kingdom
Animals    2181
Fungi      4494
Other        30
Plants      870
Protists    727
dtype: int64
```

如果我们过滤数据框，使得某些 kingdom 值不出现，它们也会从组列表中消失：

```python
# missing_groups.py

# 唯一大于 2Gb 的基因组是植物和动物
euk[euk["Size (Mb)"] > 2000].groupby("Kingdom").size()
```

```
Kingdom
Animals    560
Plants      66
dtype: int64
```

这是组直接由数据决定的自然结果。
然而，当我们分组的列具有分类数据类型时，pandas 使用类别标签来确定组，因此即使某些计数为零，组仍然会显示：

```python
# 创建 kingdom 列的分类版本
euk["Kingdom category"] = euk["Kingdom"].astype("category")

# 重复过滤和计数
euk[euk["Size (Mb)"] > 2000].groupby("Kingdom category").size()
```

```
Kingdom category
Animals    560
Fungi        0
Other        0
Plants      66
Protists     0
dtype: int64
```

在大多数情况下，这正是我们想要的行为（如果我们不想要，可以通过 `observed=True` 参数来覆盖它）。要理解为什么这很有用，想象一下获取我们的天气数据，选择一个城市和一个十年：

```python
# filter_berlin.py

# 读取天气数据并将月份转换为分类类型

weather = pd.read_csv("all_weather.csv")

from pandas.api.types import CategoricalDtype

months = ["January", "February", "March", "April", "May", "June", "July", "August",
          "September", "October", "November", "December"]

weather["Month"] = weather["Month"].astype(
    CategoricalDtype(categories=months, ordered=True)
)

# 仅获取 1960 年代柏林的天气数据
berlin = weather[
    (weather["City"] == "Berlin") & (weather["Year"].between(1960, 1969))
]
```

然后找出非常炎热的日子。在本次讨论中，我们定义非常炎热的日子为平均温度大于 24 度的日子：

```python
# filter_warm_days

warm_days = berlin[berlin["Temperature (°C)"] > 24]
warm_days.head()
```

| | City | Year | Day of year | Month | Day of month | Rainfall (mm) | Temperature (°C) |
|---|---|---|---|---|---|---|---|
| 212 | Berlin | 1960 | 213 | July | 31 | 0.0 | 25.0 |
| 238 | Berlin | 1960 | 239 | August | 26 | 0.0 | 24.8 |
| 239 | Berlin | 1960 | 240 | August | 27 | 5.0 | 24.2 |
| 542 | Berlin | 1961 | 177 | June | 26 | 0.0 | 25.1 |
| 547 | Berlin | 1961 | 182 | July | 1 | 0.0 | 24.8 |

一旦我们有了非常炎热的日子，我们就可以统计每年有多少天：

```python
# count_warm_days.py

year_count = warm_days.groupby("Year").size()
year_count
```

```
Year
1960     3
1961     3
1963     8
1964    10
1966     5
1967     5
1968     4
1969    14
dtype: int64
```

这很容易解释，并让我们看到 1964 年和 1969 年比该十年中的其他年份温暖得多。但如果我们仔细观察索引，会发现有些年份缺失了。1962 年和 1965 年没有出现在输出中，因为那些年份没有非常炎热的日子，所以它们没有出现在过滤后的数据中。

如果我们没有注意到这些缺失的零计数组，它们可能会导致我们得出错误的结论。例如，我们可能试图统计有多少年的炎热天数少于四天：

```python
len(year_count[year_count < 4])
```

```
2
```

正确答案实际上是 4（1960、1961、1962 和 1965），但我们只得到 2，因为 1962 和 1965 在计数中缺失了。这种行为并非 `size` 独有——对于任何类型的聚合，我们都会得到相同的结果。

当我们试图可视化数据时，同样的问题也可能出现。我们可能决定使用 seaborn 而不是 `groupby` 来绘制炎热天数的年份计数图：

```python
# plot_warm_days.py

g = sns.catplot(data=warm_days, x="Year", kind="count", color="red", aspect=2)

g.fig.suptitle(
    "Number of warm days in Berlin for each year between 1960 and 1969", y=1.1
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_349_0.png)

与表格输出一样，这清楚地显示了炎热的年份，但查看 X 轴标签，我们发现 1962 年和 1965 年缺失了。原因与我们上面看到的完全相同：`catplot` 内部使用 `groupby` 来确定要绘制哪些条形。

对于小型数据集，这并不太难发现，但随着数据集大小的增加，难度会逐渐增大。例如，如果我们对所有年份重复此分析：

#### 18.1.1 修复问题

一旦我们意识到这个问题，有几种方法可以避免它。对于单个序列，我们可以使用 `reindex` 强制指定一组特定的索引值。在这种情况下，我们知道想要的年份范围，所以可以直接使用 `range`：

```python
warm_days.groupby("Year").size().reindex(range(1960, 1970))
```

```
Year
1960     3.0
1961     3.0
1962     NaN
1963     8.0
1964    10.0
1965     NaN
1966     5.0
1967     5.0
1968     4.0
1969    14.0
dtype: float64
```

这会将缺失的年份添加回来，其值为缺失数据，我们可以轻松地填充它：

```python
warm_days.groupby("Year").size().reindex(range(1960, 1970)).fillna(0)
```

```
Year
1960     3.0
1961     3.0
1962     0.0
1963     8.0
1964    10.0
1965     0.0
1966     5.0
1967     5.0
1968     4.0
1969    14.0
dtype: float64
```

注意这里一个恼人的副作用：由于缺失数据，pandas 已将计数转换为浮点数，我们必须显式地修复它：

```python
(
    warm_days.groupby("Year")
    .size()
    .reindex(range(1960, 1970))
    .fillna(0)
    .astype("Int64")
)
```

```
Year
1960     3
1961     3
1962     0
1963     8
1964    10
1965     0
1966     5
1967     5
1968     4
1969    14
dtype: Int64
```

一个更好的修复方法是将年份设为类别型：

```python
# year_to_category.py

berlin["Year"] = berlin["Year"].astype("category")
berlin["Year"]
```

```
0        1960
1        1960
2        1960
3        1960
4        1960
        ...
3648     1969
3649     1969
3650     1969
3651     1969
3652     1969
Name: Year, Length: 3653, dtype: category
Categories (10, int64): [1960, 1961, 1962, 1963, ..., 1966, 1967, 1968, 1969]
```

注意，与月份不同，pandas 可以推断出年份的正确顺序，因此我们不需要指定它。

现在，当我们再次运行温暖天数的年份计数代码时：

```python
# filter_with_category.py

warm_days = berlin[berlin["Temperature (°C)"] > 24]

warm_days.groupby("Year").size()
```

```
Year
1960     3
1961     3
1962     0
1963     8
1964    10
1965     0
1966     5
1967     5
1968     4
1969    14
dtype: int64
```

1962 和 1965 年被包含在计数中。与涉及 `reindex` 的解决方案不同，我们不需要显式地填充零。

这也修复了 `catplot` 的行为：

```python
# plot_with_category.py

g = sns.catplot(data=warm_days, x="Year", kind="count", color="red", aspect=2)

g.fig.suptitle(
    "Number of warm days in Berlin for each year between 1960 and 1970", y=1.1
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_352_0.png)

### 18.2 如果所有值都缺失，求和默认返回 0

如果我们取一个数字序列并要求其和，答案通常正如我们所预期的：

```python
pd.Series([1, 2, 3, 4]).sum()
```

```
10
```

然而，当序列中的所有值都未知时，正确的答案应该是什么？

```python
# make_missing.py

# 一个包含四个缺失值的序列
missing = pd.Series([pd.NA] * 4)
missing
```

```
0    <NA>
1    <NA>
2    <NA>
3    <NA>
dtype: object
```

考虑到 pandas 通常传播缺失数据的方式，很自然地假设任何所有输入值都未知的聚合都会导致缺失数据值，事实上几乎所有聚合方法都是这样工作的：

```python
missing.mean(), missing.max(), missing.min(), missing.std()
```

```
(nan, nan, nan, nan)
```

例外是 `sum()`，它对未知值的序列返回零：

```python
missing.sum()
```

这可能导致数据分析中的一些微妙错误。为了探索它们，我们将使用我们的真核生物基因组数据集，并仅选择那些至少有三个已测序基因组的哺乳动物物种：

```python
# select_genomes.py

mammals = (
    euk[euk["Class"] == "Mammals"]
    .groupby("Species")
    .filter(lambda x: len(x) >= 3)
)
mammals
```

| | Species | Kingdom | Class | ... | Publication year | Assembly status | Kingdom category |
|---|---|---|---|---|---|---|---|
| 44 | Homo sapiens | Animals | Mammals | ... | 2002 | Chromosome | Animals |
| 45 | Mus musculus | Animals | Mammals | ... | 2004 | Chromosome | Animals |
| 65 | Rattus norvegicus | Animals | Mammals | ... | 2002 | Chromosome | Animals |
| 74 | Bos taurus | Animals | Mammals | ... | 2017 | Chromosome | Animals |
| 75 | Ovis aries | Animals | Mammals | ... | 2017 | Chromosome | Animals |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 7783 | Homo sapiens | Animals | Mammals | ... | 2017 | Scaffold | Animals |
| 7784 | Homo sapiens | Animals | Mammals | ... | 2017 | Scaffold | Animals |
| 7789 | Homo sapiens | Animals | Mammals | ... | 2017 | Scaffold | Animals |
| 7790 | Homo sapiens | Animals | Mammals | ... | 2017 | Scaffold | Animals |
| 7793 | Homo sapiens | Animals | Mammals | ... | 2017 | Scaffold | Animals |

现在让我们计算每个物种所有基因组中预测基因的总数：

```python
# sum_predicted_genes.py
mammals.groupby("Species")["Number of genes"].sum()
```

```
Species
Bos taurus                    61343
Bubalus bubalis               33931
Callithrix jacchus            35188
Camelus dromedarius           24470
Canis lupus familiaris        36809
...
Pongo abelii                  34030
Rattus norvegicus             75738
Rhinolophus ferrumequinum         0
Sus scrofa                    30173
Tursiops truncatus            23994
Name: Number of genes, Length: 27, dtype: Int64
```

其中一个值显然很突出：*Rhinolophus ferrumequinum* 的预测基因总数似乎为零。如果我们查看数据框中该物种的行：

```python
mammals[mammals["Species"] == "Rhinolophus ferrumequinum"][
    ["Species", "Size (Mb)", "Number of genes"]
]
```

| Species | Size (Mb) | Number of genes |
| :--- | :--- | :--- |
| 768 Rhinolophus ferrumequinum | 1514.62 | <NA> |
| 4696 Rhinolophus ferrumequinum | 2075.77 | <NA> |
| 5214 Rhinolophus ferrumequinum | 1926.44 | <NA> |

我们看到有三个基因组，它们的预测基因数量都是未知的。更准确地说，预测基因的总数是未知的，而不是零。

在这种情况下，问题很容易发现。但一旦我们开始以不显示确切结果的方式使用 `sum`，就更难发现了。例如，让我们取所有至少有三个基因组的哺乳动物，并找出哪些物种的预测基因总数少于 30,000：

```python
(
    mammals.groupby("Species")
    .filter(lambda x: x["Number of genes"].sum() < 30000)["Species"]
    .unique()
)
```

```
<StringArray>
[ 'Ornithorhynchus anatinus', 'Ictidomys tridecemlineatus',
  'Tursiops truncatus', 'Eschrichtius robustus',
  'Castor canadensis', 'Capra hircus',
  'Camelus dromedarius', 'Rhinolophus ferrumequinum',
  'Lycaon pictus']
Length: 9, dtype: string
```

因为在这个表达式中我们从未直接看到 `sum` 的结果，所以很难发现其中三个物种的总数为零：

```python
(
    mammals.groupby("Species")
    .filter(lambda x: x["Number of genes"].sum() < 30000)
    .groupby("Species")["Number of genes"]
    .sum()
)
```

| Species | Number of genes |
|---|---|
| Camelus dromedarius | 24470 |
| Capra hircus | 28404 |
| Castor canadensis | 27186 |
| Eschrichtius robustus | 0 |
| Ictidomys tridecemlineatus | 25998 |
| Lycaon pictus | 0 |
| Ornithorhynchus anatinus | 22225 |
| Rhinolophus ferrumequinum | 0 |
| Tursiops truncatus | 23994 |
| Name: Number of genes, dtype: Int64 |

而它为零的原因是这些物种的预测基因数量全部缺失：

```python
(
    mammals.groupby("Species")
    .filter(lambda x: x["Number of genes"].sum() < 30000)
    .groupby("Species")["Number of genes"]
    .count()  # count 返回序列中非缺失值的数量
)
```

| Species | Number of genes |
|---|---|
| Camelus dromedarius | 1 |
| Capra hircus | 1 |
| Castor canadensis | 1 |
| Eschrichtius robustus | 0 |
| Ictidomys tridecemlineatus | 1 |
| Lycaon pictus | 0 |
| Ornithorhynchus anatinus | 1 |
| Rhinolophus ferrumequinum | 0 |
| Tursiops truncatus | 1 |
| Name: Number of genes, dtype: int64 |

#### 18.2.1 修复问题

修复此行为最简单的方法是在进行任何类型的聚合之前，直接删除任何基因数量缺失的行。我们不会仅仅使用 `dropna`（它会删除任何列中存在缺失数据的行），而是会更精确一些，使用 `subset` 来确保我们只删除我们感兴趣的列中存在缺失数据的行：

```python
(
    mammals.dropna(subset=["Number of genes"])
    .groupby("Species")
    .filter(lambda x: x["Number of genes"].sum() < 30000)
    .groupby("Species")["Number of genes"]
    .sum()
)
```

| Species | Number of genes |
|---|---|
| Camelus dromedarius | 24470 |
| Capra hircus | 28404 |
| Castor canadensis | 27186 |
| Ictidomys tridecemlineatus | 25998 |
| Ornithorhynchus anatinus | 22225 |
| Tursiops truncatus | 23994 |
| Name: Number of genes, dtype: Int64 |

现在，当我们取所有至少有三个基因组的哺乳动物，并找出哪些物种的预测基因总数少于 30,000 时：

### 18.3 缺失值会影响 seaborn 中的点大小和色调

这种奇怪的行为会影响 seaborn 中的散点图，当部分数据缺失时。为了解释这一点，让我们看一个小数据集——仅包含两栖动物基因组：

```python
# get_amphibians.py

amphibians = euk[euk["Class"] == "Amphibians"][
    ["Species", "Size (Mb)", "GC%", "Number of genes"]
]
amphibians
```

| | Species | Size (Mb) | GC% | Number of genes |
|---|---|---|---|---|
| 72 | Xenopus tropicalis | 1440.400 | 40.5404 | 26496 |
| 73 | Xenopus laevis | 2718.430 | 40.2325 | 36776 |
| 210 | Ambystoma mexicanum | 32396.400 | 46.5211 | <NA> |
| 1089 | Rhinella marina | 2551.760 | NaN | <NA> |
| 1599 | Rana catesbeiana | 6250.350 | 43.6998 | 22238 |
| 1947 | Nanorana parkeri | 2053.870 | 42.7000 | 21171 |
| 4903 | Ambystoma mexicanum | 353.835 | 31.3000 | <NA> |

正如我们之前对该数据集的调查所预期的那样，一些值是缺失的。特别要注意的是，*Ambystoma mexicanum* 的基因组非常大，并且没有预测的基因数量。

现在，当我们绘制这七个基因组的散点图以显示 GC% 和基因数量之间的关系时，我们预期会发生什么？基因数量缺失的三个基因组会直接从图表中省略，只绘制剩下的四个基因组：

```python
g = sns.relplot(data=amphibians, x="Number of genes", y="GC%", height=7)

g.fig.suptitle("GC% vs number of genes for amphibians", y=1.1)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_357_0.png)

现在看看当我们加入基因组大小作为因子时会发生什么。我们将大小列映射到点的大小：

```python
# amphibian_scale.py

g = sns.relplot(
    data=amphibians, x="Number of genes", y="GC%", size="Size (Mb)", height=7
)

g.fig.suptitle("GC% vs number of genes for amphibians", y=1.1)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_358_0.png)

注意图例上显示的大小比图表上的大得多。原因是 seaborn 使用所有大小来计算图例的范围——包括像 *Ambystoma mexicanum* 这样实际上不会被绘制的基因组。因此，对于这个数据集，图例被缩放以适应超过 30,000 兆碱基的大小，尽管实际上要绘制的最大基因组只有 6,000 兆碱基。

如果我们把大小列映射到色调，我们会看到同样的现象：

```python
# amphibian_hue.py

g = sns.relplot(
    data=amphibians, x="Number of genes", y="GC%", hue="Size (Mb)", height=7
)

g.fig.suptitle("GC% vs number of genes for amphibians", y=1.1)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_359_0.png)

颜色范围被选择为显示高达 30,000，因此实际绘制的点都被挤压到刻度的低端，使得颜色变得无用。

#### 18.3.1 修复问题

解决方法是显式地删除我们计划在绘图中使用的任何列中包含缺失数据的行：

```python
# skip_missing.py

non_missing = amphibians.dropna(subset=["Number of genes", "GC%", "Size (Mb)"])

g = sns.relplot(
    data=non_missing, x="Number of genes", y="GC%", size="Size (Mb)", height=7
)

g.fig.suptitle("GC% vs number of genes for amphibians", y=1.1)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_360_0.png)

这使得大小能够被适当地缩放。
此行为在此处有记录：
https://github.com/mwaskom/seaborn/issues/1761

## 19 高性能 Pandas

使用像 pandas + seaborn 这样的数据分析栈的主要原因之一是为了快速获得答案。正如我们所看到的，一旦我们熟悉了这些工具，我们就能用少量的代码非常快速地探索大型数据集。你可能已经注意到，在前面的章节中，我们一直小心翼翼地避免提及性能问题。这有几个原因。

首先，在介绍新工具和概念时，我们通常希望优先考虑清晰度而不是性能。换句话说，我们希望专注于编写尽可能清晰的代码，而不是运行尽可能快的代码。其次，我们使用的工具已经得到了很好的优化。由于 pandas 对大多数数值计算使用 numpy，我们通常不需要付出任何巨大的努力就能获得良好的性能。

最后，在我们遇到的许多生物数据问题中，数据集非常小，即使低效的代码也能运行得足够快。考虑我们的每日温度数据集：

```python
# read_weather.py

weather = pd.read_csv("weather.csv")

from pandas.api.types import CategoricalDtype

months = ["January", "February", "March", "April", "May", "June", "July",
          "August", "September", "October", "November", "December"]

weather["Month"] = weather["Month"].astype(
    CategoricalDtype(categories=months, ordered=True)
)

weather
```

| | City | Year | Month | Day of year | Day of month | Mean temperature |
|---|---|---|---|---|---|---|
| 0 | Berlin | 1960 | January | 1 | 1 | 6.4 |
| 1 | Berlin | 1960 | January | 2 | 2 | 8.1 |
| 2 | Berlin | 1960 | January | 3 | 3 | 5.4 |
| 3 | Berlin | 1960 | January | 4 | 4 | 3.9 |
| 4 | Berlin | 1960 | January | 5 | 5 | 6 |
| ... | ... | ... | ... | ... | ... | ... |
| 63711 | London | 2018 | October | 300 | 27 | 4.9 |
| 63712 | London | 2018 | October | 301 | 28 | 7.4 |
| 63713 | London | 2018 | October | 302 | 29 | 5.8 |
| 63714 | London | 2018 | October | 303 | 30 | 6.6 |
| 63715 | London | 2018 | October | 304 | 31 | 7 |

这是我们使用过的最大的数据集，大约有六万行。假设我们想找出柏林每年最暖和的一天。我们在本书中一直使用的方法——过滤数据框，然后按年份分组并取每组的最大温度——在我的台式机上大约需要 3 毫秒：

```python
# quick_filter.py

weather[weather["City"] == "Berlin"].groupby("Year")["Mean temperature"].max()
```

```
Year
1960    25.0
1961    27.2
1962    23.1
1963    28.4
1964    27.4
...
2014    27.6
2015    30.1
2016    28.2
2017    25.6
2018    28.9
Name: Mean temperature, Length: 59, dtype: float64
```

一种效率较低的方法，使用显式循环处理年份——因此最终会多次过滤数据集——大约需要 70 毫秒：

```python
# slow_filter.py

maxes = {}

for year in weather["Year"].unique():
    this_year = weather[weather["Year"] == year]
    just_berlin = this_year[this_year["City"] == "Berlin"]
    year_max = just_berlin["Mean temperature"].max()
    maxes[year] = year_max
```

相对而言，这是一个很大的差异；更高效的代码快了二十多倍。但从人类体验的角度来看，这种差异并不明显。两段代码都几乎瞬间运行，并且无论哪种情况，编写代码所需的时间肯定比运行它长得多！

因此，在许多情况下，使用 pandas 时担心性能是不必要的。需要担心的情况往往分为几类：当我们有非常大的数据集时，当我们有一段需要非常频繁运行的代码时，或者当我们有非常计算密集型的工作要做时。在本章中，我们将探讨一些性能注意事项，以确保我们的代码尽可能快。

### 19.0.1 关于计时的说明

对于本章的示例，我们将使用 python `timeit` 模块，我们可以在 Jupyter notebook 或 iPython 中通过在代码开头添加 `%%timeit` 代码来使用它。如果你最终在不同的环境中运行这些示例，只需省略 `%%timeit` 行。在示例文件中，导入模块和加载文件的前导代码首先出现，因此要在 iPython 中运行这些示例，请将该代码放在单独的单元格中。

如果你尝试自己运行这些示例，显然会得到不同的绝对测量值，这取决于许多因素：最重要的是你运行的硬件。因此，在文本中，我们将专注于相对时间而不是绝对时间。

### 19.1 循环与向量化

考虑 pandas 性能时最重要的规则是，如果你遵循了本书中的示例，这应该感觉很自然：避免编写 `for` 循环。举一个我们之前见过的例子——通过乘以 1,000,000 将我们所有的基因组大小转换为碱基——对整个列执行表达式：

```python
%%timeit
# fast_broadcast.py

sizes = euk["Size (Mb)"] * 1_000_000
```

> 71 µs ± 664 ns per loop (mean ± std. dev. of 7 runs, 10000 loops each)

比使用循环一次处理一个元素快得多：

## 19.2 循环与 apply

有时，我们会遇到无法进行向量化操作的情况。这通常是因为我们需要使用一个只能处理单个输入的现有函数。这类情况很可能与我们正在处理的问题高度相关，因此我们不会尝试构造一个令人信服的例子，而是直接看一个明显人为设计的例子。假设我们想检查我们的基因组是否发表于闰年。判断给定年份是否为闰年的数学计算并不复杂，但方便的是，Python 标准库中已经实现了这个功能：

```python
import calendar
calendar.isleap(1992)
```

True

由于 `calendar.isleap` 不是一个向量化函数，我们不能简单地将一个值列表传递给它。我们必须显式地对每个值运行该函数。我们可以遍历该列：

```python
%%timeit
# leap_with_loop.py
leaps = []
for year in euk["Publication year"]:
    leaps.append(calendar.isleap(year))
```

1.54 ms ± 10.4 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)

或者使用 `iterrows` 遍历整个数据框：

```python
%%timeit
# leap_with_rows.py
leaps = []
for index, row in euk.iterrows():
    leaps.append(calendar.isleap(row["Publication year"]))
```

469 ms ± 2.37 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)

对于这个计算，遍历列是最快的，因为它不需要 pandas 将每一行打包成一个新的临时 Series 对象。更快的方法是在 Series 上使用 `apply`：

```python
%%timeit
# leap_with_apply.py

euk["Publication year"].apply(calendar.isleap)
```

1.11 ms ± 7.15 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)

## 19.3 多列应用

对于某些计算，我们需要多列数据，因此使用循环的唯一方法是使用 `iterrows`。这里再举一个简单的例子；我们想找出基因和蛋白质数量都是质数的基因组。为了实现这一点，我们需要一个函数，它能接收一个数字并告诉我们它是否是质数。这是最简单的一个：

```python
# check_prime.py

def is_prime_number(x):
    x = int(x)
    if x >= 2:
        for y in range(2, x):
            if not (x % y):
                return False
    else:
        return False
    return True
```

逻辑不难理解：对于大于 2 的数字，一旦我们找到一个能整除该数字的较小整数，就立即返回 `False`。如果找不到，则返回 `True`。对于小于 2 的数字（即 0 和 1），返回 `False`。因为这个函数不是一个简单的表达式，而是包含一个循环和一些逻辑，所以不容易向量化，因此我们必须为每个基因组运行一次它。

让我们比较一下我们可能用来为基因组创建布尔值列表的各种方法。由于我们的一些基因组没有预测的基因和蛋白质数量，我们将在处理之前使用 `dropna`：

```python
# drop_missing.py

both_present = euk.dropna(subset=["Number of genes", "Number of proteins"])
```

使用 `iterrows`：

```python
%%timeit
# prime_rows.py

result = []
for index, row in both_present.iterrows():
    result.append(
        is_prime_number(row["Number of genes"])
        and is_prime_number(row["Number of genes"])
    )
```

372 ms ± 2.96 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)

比在数据框上使用 `apply` 慢得多：

```python
%%timeit
# prime_apply.py

both_present.apply(
    lambda row: is_prime_number(row["Number of genes"])
    and is_prime_number(row["Number of proteins"]),
    axis=1,
)
```

296 ms ± 5.41 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)

注意，我们必须使用 lambda 表达式来对每一行的两个数字运行该函数。
另一种方法是将函数分别 **应用** 到每一列，然后使用 **&** 将它们组合起来，就像我们执行复杂条件时所做的那样：

```python
%%timeit
# prime_lambda.py
(
    both_present["Number of genes"].apply(is_prime_number)
    & both_present["Number of proteins"].apply(is_prime_number)
)
```

256 ms ± 1.68 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)

在这种情况下，这种方法反而更慢——运行两次 **apply** 的开销超过了创建 **Series** 对象的开销。

## 19.4 缓存慢速函数

特别是对于分类数据的计算，我们通常可以利用数据集结构的知识来帮助提高性能。考虑这样一种情况：我们想基于一个具有少量唯一值的输入添加一个新列。例如，让我们尝试添加一个新列，该列统计 pubmed 中引用我们数据集中每个类别的论文数量。
我们可以从一个函数开始，该函数接收一个类别名称并返回提及该类别的论文数量：

```python
# count_papers.py

from urllib.request import urlopen
import re
import time

def count_papers(classname):
    link = f"https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term={classname.replace(' ', '+')}&rettype=count"
    f = urlopen(link)
    myfile = f.read()
    count = re.search(r"<Count>(\d+)</Count>", str(myfile)).group(1)
    time.sleep(1)
    return int(count)
```

这个函数如何工作的细节并不重要。它使用 EUtils 系统根据类别名称构建搜索 URL，然后使用正则表达式解析结果。就我们的目的而言，有两点需要注意。首先是函数签名：我们传入一个类别名称作为参数，并返回一个整数：

```python
count_papers("Ascomycetes")
```

211322

其次是计时——这个函数运行需要很长时间。它不仅需要等待 pubmed 服务器响应，而且我们还调用了 **time.sleep** 以确保该函数不会被调用得比每秒一次更频繁。当我们通过网络使用 API 时，这是一种常见的情况。

因此，与之前的例子相比，我们不太可能注意到在类名上运行此函数的各种方法在性能上存在任何系统性差异。我们可以用前5行做一个实验：

```
%%timeit
# count_papers_loop.py

counts = []
for classname in euk.head()["Class"]:
    counts.append(count_papers(classname))
```

7.3 s ± 99.9 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)

```
%%timeit
# count_papers_apply.py

euk.head()["Class"].apply(count_papers)
```

7.48 s ± 515 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)

运行时间主要由函数本身决定，因此循环方面的任何改进都将微乎其微。在上述实验中，在五行数据上运行该函数大约需要7秒，因此要在整个数据集上运行它：

```
(7 / 5) * len(euk)
```

11622.8

预计需要超过一万秒，即两个多小时。

这时我们对数据的了解就能派上用场了。从之前的探索中我们知道，唯一的类值数量很少：

```
euk["Class"].nunique()
```

19

而且由于函数对于相同的输入总是给出相同的输出，因此没有必要为同一个类多次计算论文数量。相反，我们可以通过对每个唯一的类名调用函数来构建一个字典：

```
# build_dict.py

count_dict = {}
for classname in euk["Class"].unique():
    count_dict[classname] = count_papers(classname)
```

这大约需要半分钟时间，最终得到一个字典，其中键是类名，值是论文数量：

```
print(count_dict)
```

{'Other Protists': 1051, 'Land Plants': 617340, 'Ascomycetes': 211322, 'Basidiomycetes': 28713, 'Kinetoplasts': 162, 'Apicomplexans': 558, 'Other Fungi': 296231, 'Roundworms': 77936, 'Insects': 314535, 'Fishes': 194406, 'Other Animals': 947042, 'Mammals': 22163609, 'Other': 3619716, 'Amphibians': 111971, 'Birds': 240683, 'Green Algae': 24957, 'Flatworms': 51131, 'Reptiles': 43198, 'Other Plants': 153801}

现在我们可以简单地使用 `replace` 来查找每一行的计数：

```
%%timeit

euk["Class"].replace(count_dict)
```

```
4.89 ms ± 15 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

即使包括构建字典所用的30秒，与我们2小时的基线相比，这也节省了大量时间！

对于大型数据集，`replace` 本身效率不高。使用 `apply` 并传入我们字典的 `get` 方法，可以将速度提高四倍：

```
%%timeit

euk["Class"].apply(count_dict.get)
```

```
1.27 ms ± 8.28 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

在最近版本的Python中，我们实际上可以更懒惰一些；`functools` 模块有一个名为 `lru_cache` 的装饰器，如果我们将其应用于一个函数，它会负责在函数以相同的输入运行时“记住”输出。所以这样：

```
# cache_decorator.py

from functools import lru_cache

@lru_cache(maxsize=None)
def count_papers(classname):
    link = f"https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term={classname.replace(' ', '+')}&rettype=count"
    f = urlopen(link)
    myfile = f.read()
    count = re.search(r"<Count>(\d+)</Count>", str(myfile)).group(1)
    time.sleep(1)
    return int(count)

euk["Class"].apply(count_papers)
```

```
0          1051
1         617340
2         617340
3         617340
4         617340
...
8297      211322
8298      211322
8299      211322
8300      211322
8301      211322
Name: Class, Length: 8302, dtype: int64
```

其效率与使用字典相当，而且编写起来肯定更省事。

### 19.5 在分析整个数据集之前使用 `sample`

请记住，使用 `sample` 从 pandas 数据框中抓取行子集非常容易。这个技巧在我们想在少量行上运行一个操作以检查其是否有效，然后再在整个数据集上运行时非常有用。上面的论文计数函数就是一个很好的例子。假设我们不是为每个类名计算论文数，而是想为每个物种名计算论文数？与类不同，大多数物种名是唯一的，因此我们需要在许多输入上运行该函数，这将花费很长时间。

但函数本身有很多出错的机会，因此在我们开始在所有四千个唯一物种名上运行它之前，我们会先在一个子集上运行它以确保其有效。一种方法是简单地使用 `head` 取前几行：

```
euk["Species"].head().apply(count_papers)
```

```
0          6
1      74830
2      27253
3       2474
4      14927
Name: Species, dtype: int64
```

但在许多数据集中，这会遇到结构问题。如果数据以任何方式排序，那么取前几行可能不是一个好的测试。使用 `sample`，我们可以从整个数据框中获取随机行：

```
# random_samply.py

euk["Species"].sample(10).apply(count_papers)
```

```
2978        113
3987         47
1995          1
320           4
1400          8
5087      41977
5498         15
2510         21
6731        184
3549          1
Name: Species, dtype: int64
```

并获得更具代表性的物种名样本，将其输入我们的函数。

`sample` 有用的另一种情况是绘制复杂图表时。让我们读入我们在合并章节中创建的组合天气数据集：

```
# read_weather.py

all_weather = pd.read_csv("all_weather.csv")
all_weather
```

| | City | Year | Day of year | Month | Day of month | Rainfall (mm) | Temperature (°C) |
|---|---|---|---|---|---|---|---|
| 0 | Berlin | 1960 | 1 | January | 1 | 4 | 6.4 |
| 1 | Berlin | 1960 | 2 | January | 2 | 25 | 8.1 |
| 2 | Berlin | 1960 | 3 | January | 3 | 0 | 5.4 |
| 3 | Berlin | 1960 | 4 | January | 4 | 0 | 3.9 |
| 4 | Berlin | 1960 | 5 | January | 5 | 104 | 6 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 65281 | London | 2019 | 208 | July | 27 | 20 | NaN |
| 65282 | London | 2019 | 209 | July | 28 | 0 | NaN |
| 65283 | London | 2019 | 210 | July | 29 | 0 | NaN |
| 65284 | London | 2019 | 211 | July | 30 | 42 | NaN |
| 65285 | London | 2019 | 212 | July | 31 | 0 | NaN |

我们将尝试绘制一个等高线图，显示每个城市温度和降雨量之间的关系。这样做的代码相当复杂，但我们可以或多或少地复制我们在使用 facet grids 章节中看到的示例。为了便于可视化，我们将排除任何降雨量超过100毫米的异常天数：

```
# kde_grid_weather.py

# 首先布局网格
g = sns.FacetGrid(
    data=all_weather[all_weather["Rainfall (mm)"] < 100],
    col="City",
    aspect=1,
    height=4,
)

# 然后绘制图表
g.map(
    sns.kdeplot,
    "Temperature (°C)",
    "Rainfall (mm)",
    shade=True,
    shade_lowest=False,
    cmap="OrRd",
)

g.fig.suptitle(
    "三个城市温度与降雨量的密度图", y=1.05
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_370_0.png)

因为绘制等高线图涉及大量的重采样，所以生成这个图形需要很长时间。为了调整图表的各种属性，我们希望有一种更快的绘制方法。在这种情况下，使用 `head` 的问题显而易见：

```
# kde_grid_head.py

# 首先布局网格
g = sns.FacetGrid(
    data=all_weather[all_weather["Rainfall (mm)"] < 100].head(1000),
    col="City",
    aspect=1,
    height=4,
)

# 然后绘制图表
g.map(
    sns.kdeplot,
    "Temperature (°C)",
    "Rainfall (mm)",
    shade=True,
    shade_lowest=False,
    cmap="OrRd",
)

g.fig.suptitle(
    "三个城市温度与降雨量的密度图", y=1.05
)
```

# 三个城市温度与降雨量的密度图

![](img/60e99b1546ef4b03aa6b756179ce8661_371_0.png)

因为数据集是有序的，柏林的所有数据都排在前面，所以即使绘制前1000行也只给我们一个图。相比之下，使用 `sample`：

## kde_grid_sample.py

```python
# first lay out the grid
g = sns.FacetGrid(
    data=all_weather[all_weather["Rainfall (mm)"] < 100].sample(1000),
    col="City",
    aspect=1,
    height=4,
)

# then plot the charts
g.map(
    sns.kdeplot,
    "Temperature (°C)",
    "Rainfall (mm)",
    shade=True,
    shade_lowest=False,
    cmap="OrRd",
)

g.fig.suptitle(
    "Density plot of temperature vs. rainfall for three cities", y=1.05
)
```

![](img/60e99b1546ef4b03aa6b756179ce8661_372_0.png)

这为我们随机选择了一些行，因此三个城市的数据都得到了体现，我们的图形看起来更接近使用整个数据集生成的图形。

## 19.6 类别与性能

我们在前面的章节中已经看到，将列的数据类型更改为类别类型在内存方面会产生很大差异。它也可能对性能产生适度的影响。当城市列是字符串类型时，从我们的天气数据集中仅选择柏林的行大约需要 3 毫秒：

```python
%%timeit
weather[weather["City"] == "Berlin"]
```

```
3.2 ms ± 14.3 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

但在更改为类别类型后：

```python
weather["City category"] = weather["City"].astype("category")
```

相同的操作耗时不到 1 毫秒。

```python
%%timeit
weather[weather["City category"] == "Berlin"]
```

```
1.05 ms ± 22.1 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

## 19.7 索引与性能

如果我们知道计划频繁地根据特定列筛选行，那么将该列转换为索引可能是值得的。如果该列（如我们的天气数据）是类别型——即包含少量值——那么我们必须对索引进行排序才能获得任何性能优势：

```python
# city_index_weather.py

weather = weather.set_index("City").sort_index()
weather
```

| City | Year | Month | Day of year | Day of month | Mean temperature | City category |
|---|---|---|---|---|---|---|
| Berlin | 1960 | January | 1 | 1 | 6.4 | Berlin |
| Berlin | 1960 | January | 2 | 2 | 8.1 | Berlin |
| Berlin | 1960 | January | 3 | 3 | 5.4 | Berlin |
| Berlin | 1960 | January | 4 | 4 | 3.9 | Berlin |
| Berlin | 1960 | January | 5 | 5 | 6 | Berlin |
| ... | ... | ... | ... | ... | ... | ... |
| London | 2018 | October | 300 | 27 | 4.9 | London |
| London | 2018 | October | 301 | 28 | 7.4 | London |
| London | 2018 | October | 302 | 29 | 5.8 | London |
| London | 2018 | October | 303 | 30 | 6.6 | London |
| London | 2018 | October | 304 | 31 | 7 | London |

完成此操作后，查找柏林行所需的时间降至 200 微秒以下：

```python
%%timeit
weather.loc["Berlin"]
```

```
219 µs ± 1.88 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

这种改进是否会被最初构建和排序索引所需的时间所抵消，将取决于我们需要运行此类筛选的次数。

对于我们可以提供具有唯一值的索引的情况，性能提升可能是显著的。让我们再次读取天气数据，看看在特定城市中查找特定日期的行需要多长时间：

```python
weather = pd.read_csv("weather.csv")
```

```python
%%timeit
# weather_complex_filter.py

weather[
    (weather["City"] == "Berlin")
    & (weather["Year"] == 1989)
    & (weather["Month"] == "November")
    & (weather["Day of month"] == 9)
]
```

```
5.38 ms ± 14 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

这是一个相当慢的操作，因为它涉及逐个检查 60,000 行中的每一行。但是，如果我们用想要的四列创建一个多级索引：

```python
# weather_complex_index.py

weather = weather.set_index(["City", "Year", "Month", "Day of month"])
```

那么查找同一天（使用 `loc` 按索引选择行）的速度将提高近 10 倍：

```python
%%timeit
# weather_filter_index.py

weather.loc["Berlin", 1989, "November", 9]
```

```
150 µs ± 1.18 µs per loop (mean ± std. dev. of 7 runs, 10000 loops each)
```

请注意，在这种情况下，我们不必对索引进行排序，因为值是唯一的。
唯一索引有一个非常有用的特性：选择单行所需的时间与数据集的大小无关。为了说明这一点，我们将读取两个版本的天气数据集：一个小数据集，仅包含前 6000 行；一个大数据集，包含十倍多的行。我们将在两个数据集上设置与上面相同的索引：

```python
# small_large_weather.py

small_weather = pd.read_csv(
    "weather.csv",
    nrows=6000,
    index_col=["City", "Year", "Month", "Day of month"],
)
large_weather = pd.read_csv(
    "weather.csv",
    nrows=60000,
    index_col=["City", "Year", "Month", "Day of month"],
)
```

现在我们将使用索引在两个数据集中查找单个日期（注意选择靠近开头的日期，以便它在两个数据集中都存在）：

```python
%%timeit

small_weather.loc["Berlin", 1965, "November", 9]
```

```
150 µs ± 1.12 µs per loop (mean ± std. dev. of 7 runs, 10000 loops each)
```

```python
%%timeit

large_weather.loc["Berlin", 1965, "November", 9]
```

```
149 µs ± 1.32 µs per loop (mean ± std. dev. of 7 runs, 10000 loops each)
```

请注意，即使大数据集大了十倍，此查询的性能也没有差异。

## 20 延伸阅读

正如本书希望已经阐明的那样，我们一直在探索的包——主要是 pandas、seaborn 和 matplotlib——既庞大又复杂。试图全面讨论它们将导致一本长得无法阅读的书，因此我们试图只专注于最有用的部分。像 pandas 这样的复杂工具通常遵循某种帕累托原则，即 20% 的功能占据了我们完成工作所需内容的 80%，而这 20% 正是我们关注的重点。

更广泛的数据可视化领域也是如此——有一个完整的学科致力于理解我们看到和处理视觉信息的方式。我们选取了最有用的见解——例如，使用颜色时的最佳实践——作为本书的主题。

有几个主题，虽然我们没有空间进行全面讨论，但值得作为进一步阅读的起点提及。本章的目的是为一些较少需要但可能对特定问题非常有用的技术提供一些指引。

### 20.1 日期与时间

在某种程度上，我们整本书都在处理日期。每次我们引用真核生物基因组数据集中的 **Publication year** 列，或天气数据集中的任何年/月/日列时，我们显然都在处理日期。然而，我们一直将这些值作为整数而不是实际日期来操作。Pandas 有直接处理日期和时间的工具，并提供了一套丰富的函数。

天气数据集中的几个例子将说明这一点。让我们从天气数据集中只选择伦敦开始：

```python
london = weather[weather["City"] == "London"]
```

如果我们现在获取筛选后的数据集，并通过连接日期列创建一个新的序列：

```python
dates = (
    london["Day of month"].astype(str)
    + " "
    + london["Month"]
    + " "
    + london["Year"].astype(str)
)
dates.head()
```

```
42227    1 January 1960
42228    2 January 1960
42229    3 January 1960
42230    4 January 1960
42231    5 January 1960
dtype: object
```

我们得到一个包含日期字符串的序列，格式相当易于人类阅读。

然后我们将该序列传递给 `pd.to_datetime`：

```python
pd.to_datetime(dates).head()
```

```
42227    1960-01-01
42228    1960-01-02
42229    1960-01-03
42230    1960-01-04
42231    1960-01-05
dtype: datetime64[ns]
```

我们得到一个具有新数据类型的序列，这是我们以前没见过的：日期/时间。我们可以将其存储为新列：

```python
london["date"] = pd.to_datetime(dates)
london.head()
```

| City | Year | Month | Day of year | Day of month | Mean temperature | date |
|---|---|---|---|---|---|---|
| 42227 | London | 1960 | January | 1 | 1 | 10.6 | 1960-01-01 |
| 42228 | London | 1960 | January | 2 | 2 | 6.1 | 1960-01-02 |
| 42229 | London | 1960 | January | 3 | 3 | 8.4 | 1960-01-03 |
| 42230 | London | 1960 | January | 4 | 4 | 9.4 | 1960-01-04 |
| 42231 | London | 1960 | January | 5 | 5 | 8.9 | 1960-01-05 |

然后使用它来回答使用原始列难以处理的问题。例如，使用 `dt` 访问器（让我们想起字符串列的 `str` 访问器）可以轻松获取星期几：

```python
london["date"].dt.dayofweek
```

```
42227    4
42228    5
42229    6
42230    0
42231    1
      ..
63711    5
63712    6
63713    0
63714    1
63715    2
Name: date, Length: 21489, dtype: int64
```

然后我们可以验证工作日和周末的温度之间没有真正的差异，即使看起来可能如此：

```python
(london.groupby(london["date"].dt.dayofweek)["Mean temperature"].mean())
```

```
date
0    11.141075
1    11.100326
2    11.140717
3    11.154383
4    11.158762
5    11.115765
6    11.129870
Name: Mean temperature, dtype: float64
```

请注意，pandas 为我们处理了所有繁琐的计算来确定星期几。
我们还可以以使用原始列难以实现的方式进行分组。例如，使用原始列可以轻松找到每个月最暖和的一天：

```python
london.groupby(["Year", "Month"])["Mean temperature"].max()
```

### 20.2 Pandas 替代语法

我们在本书中一直刻意避免提及 pandas 的一个特性，那就是实现同一目标往往有多种不同的语法。最基本的例子就是从数据框中选择一列。我们一直使用方括号：

```
weather["Year"].head()
```

```
0    1960
1    1960
2    1960
3    1960
4    1960
Name: Year, dtype: int64
```

但对于有效的 Python 标识符列名，我们可以直接使用点号：

```
weather.Year.head()
```

```
0    1960
1    1960
2    1960
3    1960
4    1960
Name: Year, dtype: int64
```

我们选择使用方括号方式的原因是，点号简写仅适用于不含空格的列名，而且一旦需要选择多列，无论如何都需要使用方括号。不过，了解点号表示法还是有价值的，因为它有时会出现在文档中。

另一个例子出现在我们想要筛选数据框以选择某些行，然后选择某些列时。在本书中，我们通常这样做：

```
weather[weather["City"] == "Berlin"]["Mean temperature"]
```

```
0          6.4
1          8.1
2          5.4
3          3.9
4          6.0
...
21484      7.9
21485      6.1
21486      4.6
21487     13.3
21488      9.0
Name: Mean temperature, Length: 21489, dtype: float64
```

但也可以使用 `loc` 访问器来实现：

```
weather.loc[weather["City"] == "Berlin", "Mean temperature"]
```

```
0          6.4
1          8.1
2          5.4
3          3.9
4          6.0
...
21484      7.9
21485      6.1
21486      4.6
21487     13.3
21488      9.0
Name: Mean temperature, Length: 21489, dtype: float64
```

你可能还记得，当我们需要更新某些单元格时，偶尔会使用 `loc` 语法。
甚至筛选过程本身也有替代方法。有一个 `query` 方法，我们向其传递一个字符串，该字符串包含一个将在每一行上求值的表达式：

```
weather.query('City == "Berlin"').head()
```

| | City | Year | Month | Day of year | Day of month | Mean temperature |
|---|---|---|---|---|---|---|
| 0 | Berlin | 1960 | January | 1 | 1 | 6.4 |
| 1 | Berlin | 1960 | January | 2 | 2 | 8.1 |
| 2 | Berlin | 1960 | January | 3 | 3 | 5.4 |
| 3 | Berlin | 1960 | January | 4 | 4 | 3.9 |
| 4 | Berlin | 1960 | January | 5 | 5 | 6.0 |

这对于简单的筛选效果很好；然而我们在本书中避免使用它，因为对于更复杂的筛选，它会变得笨拙。
所有这些替代语法形式都在 pandas 用户指南中有详细描述：
https://pandas.pydata.org/docs/user_guide/index.html
如果你在示例或实际代码中看到任何本书未涉及的语法，应该能在该指南中找到描述。

### 20.3 Pandas 绘图函数

我们在本书中完全忽略的 pandas 另一个特性是其内置的绘图功能。希望原因显而易见：我们专注于使用 seaborn 进行绘图，因此学习两个不同的绘图系统会令人困惑。然而，对于非常简单的绘图，知道我们可以获取一个 pandas 序列并在其上调用 `plot` 可能很有用：

```
# pandas_plot.py

(
    weather[(weather["City"] == "Edinburgh") & (weather["Year"] == 1990)]
    .set_index("Day of year")["Mean temperature"]
    .plot()
)

plt.title("Mean daily temperature in Edinburgh in 1990")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_381_0.png)

对于宽格式数据：

```
year_summary = (
    weather[weather["Year"] == 1990]
    .groupby(["Day of year", "City"])["Mean temperature"]
    .mean()
    .unstack()
)

year_summary.head()
```

| City | Berlin | Edinburgh | London |
|---|---|---|---|
| Day of year | | | |
| 1 | -1.7 | 3.1 | 4.5 |
| 2 | -1.4 | 2.6 | 5.2 |
| 3 | -0.4 | 3.4 | 4.0 |
| 4 | -1.4 | 6.2 | 5.3 |
| 5 | -0.2 | 6.4 | 6.6 |

我们甚至可以制作稍微复杂一些的图表：

```
year_summary.plot()
plt.title("Mean daily temperature in three cities in 1990")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_382_0.png)

但正如我们已经看到的，使用 seaborn 更容易，因为它不需要重塑数据，并且作为额外好处，生成的图表更好看：

```
sns.relplot(
    data=weather,
    x="Day of year",
    y="Mean temperature",
    hue="City",
    kind="line",
    ci=None,
    aspect=3,
    height=3,
)

plt.title("Mean daily temperature in three cities in 1990")
```

![](img/60e99b1546ef4b03aa6b756179ce8661_382_1.png)

如果你想全面了解 pandas 的内置绘图工具，请查看此页面：
https://pandas.pydata.org/docs/user_guide/visualization.html

### 20.4 Jupyter widgets 和交互式图表

如果你在 Jupyter notebook 中运行 pandas/seaborn 代码（强烈推荐），那么了解一下 **Jupyter widgets** 可能很有用：
https://ipywidgets.readthedocs.io/en/latest/#

这是一个用于向 Jupyter notebook 添加小型交互控件的系统，允许用户使用熟悉的界面元素（如滑块、下拉菜单和文本框）来更改参数。虽然 Jupyter widgets 与我们一直使用的任何包都没有关联，但在实践中，它们非常适合制作交互式图表。例如，我们可以实现一个滑块让用户选择绘制天气数据的年份范围，或者一个文本框按物种名称筛选我们的真核生物基因组。

要获得更高程度的交互性，请查看 **Bokeh** 包：
https://docs.bokeh.org/en/latest/index.html
这目前是使用 Python 构建交互式可视化的最佳方式之一。它远超本书范围，但快速浏览用户指南应该能帮助你判断它是否可能对你的工作有用。

### 20.5 机器学习与统计学

现代对机器学习兴趣的爆炸式增长正在稳步渗透到生物学主题中。如果你有兴趣在 Python 中使用机器学习，你的首要访问对象应该是 **scikit-learn**：
https://scikit-learn.org/stable/

这是一个非常适合入门各种机器学习任务的优秀包。如果事实证明你想在 Python 中构建深度神经网络，请查看 **PyTorch**：
https://pytorch.org/

关于统计检验，我们在本书中涉及了一些例子，但许多其他检验在 `scipy.stats` 模块中实现：
https://docs.scipy.org/doc/scipy/reference/stats.html
当然，机器学习和统计学都是巨大的领域，远超本书范围。