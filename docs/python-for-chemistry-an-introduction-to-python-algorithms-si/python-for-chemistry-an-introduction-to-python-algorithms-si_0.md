
![](img/cover.jpg)

![image](img/cover.jpg)

# Python 在化学中的应用

![](img/line.jpg)

# *面向化学的 Python 算法、模拟与编程导论*

![](img/line.jpg)

# M. Kanagasabapathy 博士

![](img/logo.jpg)

[www.bpbonline.com](http://www.bpbonline.com)

版权所有 © 2023 BPB Online

*保留所有权利。* 未经出版商事先书面许可，不得以任何形式或任何方式复制、存储于检索系统或传播本书的任何部分，除非在评论文章或综述中嵌入简短引文。

本书的编写已尽一切努力确保所呈现信息的准确性。然而，本书所含信息按"原样"出售，不附带任何明示或暗示的保证。作者、BPB Online 及其经销商和分销商均不对因本书直接或间接造成的任何损害或声称造成的损害承担责任。

BPB Online 已尽力通过适当使用大写字母提供本书中提及的所有公司和产品的商标信息。然而，BPB Online 无法保证此信息的准确性。

**首次出版：** 2023

由 BPB Online 出版

WeWork

119 Marylebone Road

London NW1 5PU

**英国 | 阿联酋 | 印度 | 新加坡**

ISBN 978-93-5551-795-1

**[www.bpbonline.com](http://www.bpbonline.com)**

# 关于作者

**M. Kanagasabapathy 博士** 现任印度泰米尔纳德邦拉贾帕拉亚姆的拉贾帕拉亚姆·拉朱斯学院（隶属马杜赖卡马拉吉大学）化学系助理教授。他在印度新德里的印度科学与工业研究委员会中央电化学研究所攻读博士学位。他的研究兴趣领域包括：通过电化学沉积技术制造用于超级电容器、电池和电化学生物传感器的新型电极材料，以及通过粉末 X 射线衍射进行晶体学数据分析。他正与国内外研究机构和大学合作开展电化学研究工作/资助研究项目。他曾获得印度大学拨款委员会和中小微企业部的资助，用于工业电化学研究项目。他在化学和化学工程学科领域拥有约 28 年的教学经验。迄今为止，他已在同行评审的研究期刊上发表了 27 篇研究论文，并设计了 23 个用`Python`、`MATLAB`、`Visual Studio`和`wxMaxima`编写的计算机模拟程序，用于电化学建模、X 射线衍射晶体数据模拟以及图形数据提取。他出版了 5 本关于可充电电池电化学、电化学超级电容器、循环伏安图模拟以及使用`wxMaxima`进行符号计算等主题的书籍。他是许多高影响力电化学研究期刊的同行评审人。他还在印度泰米尔纳德邦拉贾帕拉亚姆的 Energe Capacitors Pvt. Ltd.担任技术顾问，设计双电层超级电容器电极。他的计算机模拟程序已在研究期刊上发表，并被著名软件出版商和国际大学的网络数据库收录。

# 关于审稿人

**Sivakumar V.** 在拉贾帕拉亚姆·拉朱斯学院担任助理教授已有两年。他获得了马诺马尼亚姆·孙达拉纳尔大学的博士学位。他精通计算机网络、云计算和`Python`编程领域。他在科维尔帕蒂的国家工程学院有十二年的教学经验，在希瓦卡西的 PSR 工程学院有四年的教学经验。他参与了多个用`Python`编程开发的研究项目。他和他的团队为美国 ECRIO 公司开发了一个研发实习项目。

# 致谢

我衷心感谢拉贾帕拉亚姆·拉贾帕拉亚姆·拉朱斯学院理事会秘书**S. Singaraj 博士**和拉贾帕拉亚姆·拉贾帕拉亚姆·拉朱斯学院校长**D. Venkateswaran 博士**，感谢他们同意并持续鼓励和激励我出版我的作品。

我感谢同行评审人**Alfred Noel 博士**和**V. Sivakumar 博士**，他们的建议提升了本书的出版标准。

我诚挚地感谢整个 BPB Publications 团队，将我的作品整理成一本享有盛誉的书籍。

# 前言

`Python`是一种用途广泛且功能强大的计算机语言，学习曲线平缓。它可以用于模拟各种物理化学参数，或分析复杂的分子、生物分子和晶体结构。它可以用作图形工具，也可以作为化学交叉学科领域中数值计算和符号计算的高效计算器。

本书的目标是从化学家的角度出发，通过相关算法、迭代和基础模拟，对`Python`编程进行温和的介绍。本书概述了`Python`编码的基础知识，包括内置函数、库、模块，以及一些为物理/材料/无机/分析/有机/核化学领域选择的外部包，这些内容涉及使用默认集成开发与学习环境进行数值、符号、结构和图形数据分析。书中还概述了使用特定化学信息学模块对有机分子和无机配合物进行结构解析的方法。

书中通过插图说明了使用`Numpy`进行化学数据分析。类似地，包含了使用`SymPy`进行符号计算和计算机代数系统的内容。通过适当的示例解释了使用`Matplotlib`的绘图工具。书中以清晰的风格呈现了融合了编码的算法，这些算法基于化学多样化和基础主题中的实时计算、模拟和迭代。

*各章内容概要如下：*

**第 1 章：理解化学中的 Python 函数-** 本章涵盖基本的`Python`函数，涉及使用字典获取化学数据、从分子式估算原子百分比、读写`.csv`文件，以及确定热力学、光化学和化学动力学参数。还包括与电子转移氧化还原反应相关的错误处理。讨论了使用计时器函数记录反应速率的算法。还通过示例解释了在估算各种化学参数或进行模拟时部署循环和运算符。使用`math`模块，还可以讨论用于 pH 滴定、活化能确定和 NMR 光谱数据自旋耦合的算法。

**第 2 章：使用 NumPy 进行化学计算-** 本章从化学家的角度出发，涵盖了用于数值分析和数组函数的基本`NumPy`函数。它包括用于计算苯酚的熵、分配系数和缔合因子的数值`python`关键函数。还讨论了通过基于矩阵的行阶梯形式配平化学方程式、预测平衡反应浓度、用于甘油粘度的拉格朗日和多项式插值，以及从`.csv`文件获取氨基酸数据和其他数值分析基本工具的算法。




## 第三章：使用 SciPy 进行插值、物理化学常数与单位换算
本章涵盖科学 Python 的基础函数，包括内置的物理与化学常数、科学单位的相互转换，以及使用`quad`和龙贝格方法的积分计算函数。此外，还讨论了根据核磁共振光谱数据强度预测氢原子数的程序、使用三次样条插值预测甘油粘度、通过线性方程组求解二级反应动力学以及曲线拟合技术。同时阐述了基于矩阵的燃烧化学方程式配平算法，并列举了重要的统计函数。

## 第四章：使用 SymPy 进行化学符号计算
本章概述了 SymPy 在化学符号计算中的重要功能，涵盖高阶导数、定积分以及求解线性和非线性方程。程序示例包括发酵生成乙酸的速率计算、电化学电池中库仑电荷的估算，以及通过矩阵确定化学计量系数。本章还涉及基于二次方程根估算平衡反应中各组分浓度的方法，并介绍了矩阵运算和二项式函数。

## 第五章：使用 Matplotlib 交互式绘制物理化学数据
本章重点介绍图形绘制函数的核心内容，包括用于绘图和子图的 GUI 工具。提供了基于热力学和电化学参数的条形图与饼图绘制方法，并讲解了如何优化字体、图例、标记、刻度线等绘图样式。

## 第六章：RDKit 化学信息学入门
本章对化学信息学包`RDKit`进行了简要介绍，概述了化学化合物的关键结构特征，包括从 SMILES 数据和`.mol`文件中获取分子结构、SMILES 与`.mol`格式的相互转换，以及分子结构的绘制与导出。程序示例涵盖从化学供应商的结构数据文件（`.sdf`）中获取原子数、键性质、环大小和结构数据，以及绘制分子的立体化学符号。

## 第七章：ChemFormula 原子与分子数据
本章介绍`ChemFormula`包的重要功能，重点讲解如何以 Hill、Unicode、LaTeX 和`.html`格式打印分子式。此外，还涉及检查分子放射性、电荷以及根据分子式计算原子质量百分比等功能。

## 第八章：Chemlib 物理化学参数
本章概述`chemlib`包的基本内置函数和数据库，包括获取元素数据（如原子质量、原子半径、电负性、电离能、比热容、同位素等）。讨论了摩尔质量、原子百分比、经验式的确定，以及计算化学计量系数、限制试剂、pH、pOH 和质量摩尔浓度的编程方法。此外，还涵盖电化学参数（如电极电位、阴极电流效率）的测定，并总结了计算电磁辐射频率与波长、玻尔轨道中电子能量的代码。

## 第九章：ChemPy 化学计算
本章总结`ChemPy`包的核心功能，该包包含许多用于物理化学特定参数的内置函数，涵盖摩尔质量计算、反应物与产物的化学计量摩尔分数数据。提供了化学反应的 LaTeX、Unicode 和`.html`格式显示函数，并涉及化学方程式配平与离子平衡反应。同时总结了反应速率、活化能和阿伦尼乌斯因子的估算算法。

## 第十章：Mendeleev 原子与离子数据
本章概述`Mendeleev`包的重要功能，该包主要包含元素各种原子参数的数据库，如原子半径、相变、晶格常数、摩尔热容、电子亲和能、电负性、偶极极化率、氧化态等。程序示例包括获取元素可能的电离能、离子与晶体半径、放射性同位素参数（如质量数、半衰期、g 因子、四极矩、自旋等）的数据。同时讨论了基于斯莱特规则估算有效核电荷以及鲍林、阿尔雷德-罗乔和马利肯标度电负性的算法。

## 第十一章：pyEQL 电解质参数计算
本章简要介绍`pyEQL`包的关键功能，该包用于估算与电解质相关的各种参数。概述了不同温度和浓度下电解质溶液的密度，并提供了电导率、离子浓度、离子强度、活度系数和扩散系数的估算方法。讨论了通过引入电解质进行离子电导模拟的算法。此外，总结了电解质的迁移数、渗透压、运动粘度和动力粘度的测定方法，并包含获取电解质离子迁移率和介电常数数据的代码。

## 第十二章：STK 分子结构模块
本章总结`stk`模块的核心功能，该模块是一个用于设计、操作和查看三维复杂分子结构的 Python 库。涵盖从 SMILES 和`.mol`文件绘制带有特定官能团的分子结构并导出结构的方法。程序示例包括从单体构建聚合反应、笼状结构、共价有机分子框架以及金属-配体配合物的拓扑图。

# 代码包与彩色图片

请通过以下链接下载本书的**代码包**和**彩色图片**：

[`rebrand.ly/jejzdz8`](https://rebrand.ly/jejzdz8)

本书的代码包也托管在 GitHub 上：[`github.com/bpbpublications/Python-for-Chemistry`](https://github.com/bpbpublications/Python-for-Chemistry)。如有代码更新，将同步至现有 GitHub 仓库。

我们丰富的图书和视频目录中提供代码包，详见：[`github.com/bpbpublications`](https://github.com/bpbpublications)。欢迎查阅！

# 勘误

BPB Publications 对我们的工作深感自豪，并遵循最佳实践以确保内容的准确性，为读者提供沉浸式的阅读体验。读者是我们的镜子，我们利用他们的反馈来反思并改进出版过程中可能出现的人为错误。为了保持质量并帮助可能因任何不可预见错误而遇到困难的读者，请通过以下方式联系我们：

errata@bpbonline.com

BPB Publications 团队衷心感谢您的支持、建议和反馈。





您知道吗？BPB 为出版的每本书都提供电子书版本，包含 PDF 和 ePub 文件？您可以在 [www.bpbonline.com](http://www.bpbonline.com) 升级到电子书版本，并且作为纸质书客户，您有权享受电子书副本的折扣。详情请通过 business@bpbonline.com 联系我们。

在 [www.bpbonline.com](http://www.bpbonline.com)，您还可以阅读一系列免费技术文章，注册各种免费通讯，并获得 BPB 书籍和电子书的独家折扣和优惠。

# 盗版

如果您在互联网上以任何形式发现我们作品的任何非法副本，如果您能向我们提供位置地址或网站名称，我们将不胜感激。请通过 business@bpbonline.com 联系我们，并附上相关材料的链接。

# 如果您有兴趣成为作者

如果您在某个主题上拥有专业知识，并且有兴趣撰写或参与一本书的写作，请访问 [www.bpbonline.com](http://www.bpbonline.com/)。我们已经与成千上万的开发者和技术专业人士合作，就像您一样，帮助他们与全球技术社区分享他们的见解。您可以提交通用申请，申请我们正在招募作者的特定热门主题，或者提交您自己的想法。

# 评论

请留下评论。一旦您阅读并使用了这本书，为什么不留下评论呢？潜在读者可以看到并使用您的公正意见来做出购买决定。我们 BPB 可以了解您对我们产品的看法，我们的作者也可以看到您对他们书籍的反馈。谢谢！

有关 BPB 的更多信息，请访问 [www.bpbonline.com](http://www.bpbonline.com/)。

# 加入我们书籍的 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 1 章

# 理解用于化学的 Python 函数

# 引言

Python 是科学计算的首选语言，因为它学习曲线平缓。它由 Guido van Rossum 于 1991 年开发。它可以部署从简单的数值计算或数据分析到复杂的符号计算，以及 2D、3D 图形表示。它也可用于基于 Web 的应用程序，并且可以安装在 Windows、Linux 和 Mac 操作系统上。Python 的语法易于理解。例如，以下语法显示了两个数字的加法，所使用的语法类似于普通英语。

```python
b = 2; x = 3
print("Sum of 'b' and 'x' is", (b+x))
```

```
>>> Sum of 'b' and 'x' is 5
```

尽管 Python 语言有许多用于科学计算的内置函数，但本章概述了用于计算化学数据的基本 Python 函数，例如使用字典获取化学元素的原子质量和原子序数、从分子式估算原子百分比、读写 .csv 文件、计算热力学、光化学和化学动力学参数。本章还涵盖了与电子转移氧化还原反应相关的错误处理。还讨论了使用计时器函数记录反应速率的算法。通过示例解释了在估算各种化学参数或进行模拟时部署循环和运算符。通过使用 math 模块，还可以讨论用于 pH 滴定、活化能测定和 NMR 光谱数据自旋耦合的算法。

# 结构

*   用于原子序数和原子质量的字典

*   向字典添加元素

*   更新字典中的元素

*   从字典中删除元素

*   从分子式计算原子质量百分比

*   物理和化学常数的数据模块

*   从玻尔兹曼常数计算理想气体常数

*   估算理想气体的体积

*   光化学反应的量子效率

*   从 .csv 文件获取氨基酸的 Rf 数据

*   从 .csv 文件获取氨基酸的选择性数据

*   将 'amino_acids.csv' 转换为字典

*   使用列表数据估算速率常数

*   将速率常数数据导出到 .csv

*   math 模块

*   10 的幂 (e)

*   pH 酸碱滴定

*   理想气体分子的均方根速度和平均速度

*   从活化能计算速率常数

*   从弧度计算正弦（角度）

*   从键角估算键长

*   算术运算符的优先级

*   商和模运算符

*   赋值运算符

*   比较运算符

*   逻辑运算符

*   身份运算符

*   成员运算符

*   `cmath` 模块

*   检查用户输入数据

*   处理用户输入中的错误

*   氧化还原反应中转移的电子数

*   条件和循环

*   if … elif … else 语句

*   使用 if … else 循环进行错误处理

*   嵌套循环

*   while 循环

*   for 循环

*   range() 函数

*   获取 amino_acid.csv 文件的选择性行

*   timer() 函数

*   记录浓度随时间的变化（反应速率）

*   递归

*   预测 NMR 光谱中的自旋-自旋耦合

*   Lambda 函数

# 用于原子序数和原子质量的字典

字典是数据（str、int、float 格式）的集合，用于在花括号 { } 内以键：值对的形式存储数据。它是有序的、可更改的，并且不允许重复。可以根据键获取数据值。但是，在字典中可以添加新的键：值，或者更新和删除现有的键：值。字典可以为任何类型的数据集创建，并且可以在程序执行时部署以获取所需的值。此程序演示了基于化学元素符号作为键，创建用于原子序数和原子质量的数据字典。

**语法：** `dictionary_name = {"key": [value1, value2]}`

以下代码演示了创建化学元素字典。

```python
# dictionary_name = {"symbol": [atomic number, atomic mass]}
atomic_number_mass = {
    "H" : [1, 1.007], # "H" 是键，[1, 1.007] 是值。
    "He" : [2, 4.003],
    "Li" : [3, 6.941],
    "Be" : [4, 9.012],
    "B" : [5, 10.812],
    "C" : [6, 12.011],
    "N" : [7, 14.007],
    "O" : [8, 15.999],
    "F" : [9, 18.998],
    "Ne" : [10, 20.18],
    "Na" : [11, 22.99],
    "Mg" : [12, 24.305],
    "Al" : [13, 26.982],
    "Si" : [14, 28.086],
    "P" : [15, 30.974],
    "S" : [16, 32.066],
    "Cl" : [17, 35.453],
    "Ar" : [18, 39.948],
    "K" : [19, 39.098],
    "Ca" : [20, 40.078],
    "Sc" : [21, 44.956],
    "Ti" : [22, 47.867],
    "V" : [23, 50.942],
    "Cr" : [24, 51.996],
    "Mn" : [25, 54.938],
    "Fe" : [26, 55.845],
    "Co" : [27, 58.933],
    "Ni" : [28, 58.693],
    "Cu" : [29, 63.546],
    "Zn" : [30, 65.382],
    "Ga" : [31, 69.723],
    "Ge" : [32, 72.631],
    "As" : [33, 74.922],
    "Se" : [34, 78.963],
    "Br" : [35, 79.904],
    "Kr" : [36, 83.798],
    "Rb" : [37, 85.468],
    "Sr" : [38, 87.621],
    "Y" : [39, 88.906],
    "Zr" : [40, 91.224],
    "Nb" : [41, 92.906],
    "Mo" : [42, 95.962],
    "Tc" : [43, 98],
    "Ru" : [44, 101.072],
    "Rh" : [45, 102.906],
    "Pd" : [46, 106.421],
    "Ag" : [47, 107.868],
    "Cd" : [48, 112.412],
    "In" : [49, 114.818],
    "Sn" : [50, 118.711],
    "Sb" : [51, 121.76],
    "Te" : [52, 127.603],
    "I" : [53, 126.904],
    "Xe" : [54, 131.294],
    "Cs" : [55, 132.905],
    "Ba" : [56, 137.328],
    "La" : [57, 138.905],
    "Ce" : [58, 140.116],
    "Pr" : [59, 140.908],
    "Nd" : [60, 144.242],
    "Pm" : [61, 145],
    "Sm" : [62, 150.362],
    "Eu" : [63, 151.964],
}
```





`"Gd" : [64, 157.253],`
`"Tb" : [65, 158.925],`
`"Dy" : [66, 162.5],`
`"Ho" : [67, 164.93],`
`"Er" : [68, 167.259],`
`"Tm" : [69, 168.934],`
`"Yb" : [70, 173.055],`
`"Lu" : [71, 174.967],`
`"Hf" : [72, 178.492],`
`"Ta" : [73, 180.948],`
`"W" : [74, 183.841],`
`"Re" : [75, 186.207],`
`"Os" : [76, 190.233],`
`"Ir" : [77, 192.217],`
`"Pt" : [78, 195.085],`
`"Au" : [79, 196.967],`
`"Hg" : [80, 200.592],`
`"Tl" : [81, 204.383],`
`"Pb" : [82, 207.21],`
`"Bi" : [83, 208.98],`
`"Po" : [84, 209],`
`"At" : [85, 210],`
`"Rn" : [86, 222],`
`"Fr" : [87, 223],`
`"Ra" : [88, 226],`
`"Ac" : [89, 227],`
`"Th" : [90, 232.038],`
`"Pa" : [91, 231.036],`
`"U" : [92, 238.029],`
`"Np" : [93, 237],`
`"Pu" : [94, 244],`
`"Am" : [95, 243],`
`"Cm" : [96, 247],`
`"Bk" : [97, 247],`
`"Cf" : [98, 251],`
`"Es" : [99, 252],`
`"Fm" : [100, 257],`
`"Md" : [101, 258],`
`"No" : [102, 259],`
`"Lr" : [103, 266],`
`"Rf" : [104, 267],`
`"Db" : [105, 268],`
`"Sg" : [106, 269],`
`"Bh" : [107, 270],`
`"Hs" : [108, 277],`
`"Mt" : [109, 278],`
`"Ds" : [110, 281],`
`"Rg" : [111, 282],`
`"Cn" : [112, 285],`
`"Nh" : [113, 286],`
`"Fl" : [114, 289],`
`"Mc" : [115, 290],`
`"Lv" : [116, 293],`
`"Ts" : [117, 294],`
`"Og" : [118, 294]`
`}`

```python
x = input ("Enter symbol: ") #user input for symbol (key)
print("Atomic number for ", x, "is: ")
print(atomic_number_mass.get(x)[0]) #index[0] atomic number
print("Atomic mass for ", x, "is: ")
print(atomic_number_mass.get(x)[1]) #index[1] atomic mass
```

```
>>> 
Enter symbol: F
Atomic number for F is:
9
Atomic mass for F is:
18.998
```

通过用户输入给定的键值（作为元素的符号 `'x'`），可以获取相应的原子序数和原子质量。必须注意的是，该字典（`atomic_number_mass`）的索引值只有两个：[`0`] 对应列表的第一项，即原子序数；[`1`] 对应列表的第二项，即原子质量。此类字典可用于创建各种化学参数的数据集模块。必须注意的是，如果添加了任何重复的键，它将被移除。

## 向字典中添加元素

可以通过键 : 值的方式向字典中添加新数据，以及更新或删除现有数据。

向现有字典中添加新元素（键）。

```python
atomic_number_mass = {
"H" : [1, 1.007],
"He" : [2, 4.003],
"Li" : [3, 6.941],
"Be" : [4, 9.012],
"B" : [5, 10.812],
"C" : [6, 12.011],
"N" : [7, 14.007]    # intentionally limited to "N"
}
print(len(atomic_number_mass)) # len function to know the number of elements
atomic_number_mass["O"] = [8, 15.999] # new key : values
print(atomic_number_mass) # display new dictionary
print(len(atomic_number_mass))
```

```
>>> 
7
{'H': [1, 1.007], 'He': [2, 4.003], 'Li': [3, 6.941], 'Be': [4, 9.012], 'B': [5, 10.812], 'C': [6, 12.011], 'N': [7, 14.007], 'O': [8, 15.999]}
8
```

## 更新字典中的元素

修改字典中现有键及其值的方法如下所示：

```python
atomic_number_mass = {
"H" : [1, 1.007],
"He" : [2, 4.003],
"Li" : [3, 6.941],
"Be" : [4, 9.012],
"B" : [5, 10.812],
"C" : [6, 12.011],
"N" : [7, 14.007]    # intentionally limited to "N"
}
atomic_number_mass["C"] = [6, 13.013]  # updating the key "C" values.
print(atomic_number_mass)
```

```
>>> 
{'H': [1, 1.007], 'He': [2, 4.003], 'Li': [3, 6.941], 'Be': [4, 9.012], 'B': [5, 10.812], 'C': [6, 13.013], 'N': [7, 14.007]}
```

## 从字典中删除元素

使用 `del name_of_dictionary["key"]` 可以删除给定的键及其值。

```python
atomic_number_mass = {
"H" : [1, 1.007],
"He" : [2, 4.003],
"Li" : [3, 6.941],
"Be" : [4, 9.012],
"B" : [5, 10.812],
"C" : [6, 12.011],
"N" : [7, 14.007]    # intentionally limited to 'N'
}
del atomic_number_mass["N"]   # removes 'N' and its values
print(atomic_number_mass)
```

```
>>> 
{'H': [1, 1.007], 'He': [2, 4.003], 'Li': [3, 6.941], 'Be': [4, 9.012], 'B': [5, 10.812], 'C': [6, 12.011]}
```

删除键也可以通过 pop 命令执行，例如：`atomic_number_mass.pop ("N")` 也会产生相同的输出。使用关键字 `del` 可以删除整个字典。

```python
del atomic_number_mass # This deletes the dictionary
```

## 根据分子式计算原子质量百分比

可以从字典中获取字符串、浮点数、整数、布尔值等键:值数据集，用于各种化学参数的实时计算。因此，设计好的字典可以部署用于实时应用程序。

基于程序 #1 中的字典，可以计算各种基础数据，例如化合物的摩尔质量或摩尔数。

本程序演示了根据用户输入的分子式，计算给定化合物的摩尔质量以及各元素的原子质量百分比。

```python
# Creating a dictionary for each element with atomic numbers and atomic masses.
# With RegEx module, segregating atoms and their counts for the given compound.
# Splitting of atoms as string from the user input of molecular formula via Uppercase.
# Counting of individual atoms followed by multiplication with its atomic mass fetched from dictionary.
# Interconversion of float and string followed by summation of the individual atomic masses.
# Loop to calculate atomic mass and atomic mass % of atoms.
loop_value = 0    # for infinite loop
while loop_value == 0:   # indentation for loop
    atomic_number_mass = {   # dictionary
        "H" : [1, 1.007],
        "He" : [2, 4.003],
        "Li" : [3, 6.941],
        "Be" : [4, 9.012],
        "B" : [5, 10.812],
        "C" : [6, 12.011],
        "N" : [7, 1.007],
        # Dictionary of elements with atomic number and the relevant atomic mass:
        "O" : [8, 15.999],
        "F" : [9, 18.998],
        "Ne" : [10, 20.18],
        "Na" : [11, 22.99],
        "Mg" : [12, 24.305],
        "Al" : [13, 26.982],
        "Si" : [14, 28.086],
        "P" : [15, 30.974],
        "S" : [16, 32.066],
        "Cl" : [17, 35.453],
        "Ar" : [18, 39.948],
        "K" : [19, 39.098],
        "Ca" : [20, 40.078],
        "Sc" : [21, 44.956],
        "Ti" : [22, 47.867],
        "V" : [23, 50.942],
        "Cr" : [24, 51.996],
        "Mn" : [25, 54.938],
        "Fe" : [26, 55.845],
        "Co" : [27, 58.933],
        "Ni" : [28, 58.693],
        "Cu" : [29, 63.546],
        "Zn" : [30, 65.382],
        "Ga" : [31, 69.723],
        "Ge" : [32, 72.631],
        "As" : [33, 74.922],
        "Se" : [34, 78.963],
        "Br" : [35, 79.904],
        "Kr" : [36, 83.798],
        "Rb" : [37, 85.468],
        "Sr" : [38, 87.621],
        "Y" : [39, 88.906],
        "Zr" : [40, 91.224],
        "Nb" : [41, 92.906],
        "Mo" : [42, 95.962],
        "Tc" : [43, 98],
        "Ru" : [44, 101.072],
        "Rh" : [45, 102.906],
        "Pd" : [46, 106.421],
        "Ag" : [47, 107.868],
        "Cd" : [48, 112.412],
        "In" : [49, 114.818],
        "Sn" : [50, 118.711],
        "Sb" : [51, 121.76],
        "Te" : [52, 127.603],
        "I" : [53, 126.904],
        "Xe" : [54, 131.294],
        "Cs" : [55, 132.905],
        "Ba" : [56, 137.328],
        "La" : [57, 138.905],
        "Ce" : [58, 140.116],
        "Pr" : [59, 140.908],
        "Nd" : [60, 144.242],
        "Pm" : [61, 145],
        "Sm" : [62, 150.362],
        "Eu" : [63, 151.964],
        "Gd" : [64, 157.253],
        "Tb" : [65, 158.925],
        "Dy" : [66, 162.5],
        "Ho" : [67, 164.93],
        "Er" : [68, 167.259],
        "Tm" : [69, 168.934],
        "Yb" : [70, 173.055],
        "Lu" : [71, 174.967],
        "Hf" : [72, 178.492],
        "Ta" : [73, 180.948],
        "W" : [74, 183.841],
        "Re" : [75, 186.207],
        "Os" : [76, 190.233],
        "Ir" : [77, 192.217],
        "Pt" : [78, 195.085],
        "Au" : [79, 196.967],
        "Hg" : [80, 200.592],
        "Tl" : [81, 204.383],
        "Pb" : [82, 207.21],
        "Bi" : [83, 208.98],
        "Po" : [84, 209],
        "At" : [85, 210],
        "Rn" : [86, 222],
        "Fr" : [87, 223],
        "Ra" : [88, 226],
        "Ac" : [89, 227],
        "Th" : [90, 232.038],
        "Pa" : [91, 231.036],
        "U" : [92, 238.029],
        "Np" : [93, 237],
```




`"Pu" : [94, 244],`
`"Am" : [95, 243],`
`"Cm" : [96, 247],`
`"Bk" : [97, 247],`
`"Cf" : [98, 251],`
`"Es" : [99, 252],`
`"Fm" : [100, 257],`
`"Md" : [101, 258],`
`"No" : [102, 259],`
`"Lr" : [103, 266],`
`"Rf" : [104, 267],`
`"Db" : [105, 268],`
`"Sg" : [106, 269],`
`"Bh" : [107, 270],`
`"Hs" : [108, 277],`
`"Mt" : [109, 278],`
`"Ds" : [110, 281],`
`"Rg" : [111, 282],`
`"Cn" : [112, 285],`
`"Nh" : [113, 286],`
`"Fl" : [114, 289],`
`"Mc" : [115, 290],`
`"Lv" : [116, 293],`
`"Ts" : [117, 294],`
`"Og" : [118, 294]`
`}`

```python
x = input("\nEnter molecular formula:  ")
# 用户输入 – 化合物的分子式
import re   # 正则表达式模块
y = re.findall('[a–zA–Z][^A–Z]*', x)
# 这会按大写字母分隔分子式。
# 它用于创建键值对。
z = [re.split(r'(\d+)', s)[0:2] for s in (y)]
# 每个原子的字符串列表及其在浮点数中的计数。
# 计算每个元素的数量。
n = 0   # 用于逐个检查每个原子
molar_mass = 0
while len(z) > n:
    for formula in (z[n]):
        a = formula.split(',') # 转换为列表
        b = " ".join(str(x) for x in a)
        try:
            c = float(b)
        except ValueError: # 错误处理程序 字符串转浮点数
            atom = str(b)
            c = 1
        d = atomic_number_mass.get(atom)[1]
        molar_mass = molar_mass + (c*d)
    n = n + 1 # 转到下一个原子
    c = 1; d = 0
print("Molar mass of ", x, "is ", round(molar_mass,3))
n = 0
while len(z) > n:
    for formula in (z[n]):
        a = formula.split(',') # 转换为列表
        b = " ".join(str(x) for x in a)
        try:
            c = float(b)
        except ValueError: # 错误处理程序 字符串转浮点数
            atom = str(b)
            c = 1
        d = atomic_number_mass.get(atom)[1]
        elemental_mass =(c*d)
        elemental_mass = (elemental_mass*100/molar_mass)
        print("Atomic mass % of ", atom, "is ", round(elemental_mass,3))
    n = n + 1
    c = 1; d = 0
```

```
>>> 
Enter molecular formula:    C8H9NO2   # HOC[6]H[4]NHCOCH[3  ]         # 对乙酰氨基酚
Molar mass of  C8H9NO2 is  151.156
Atomic mass % of  C is  63.569
Atomic mass % of  H is  5.996
Atomic mass % of  N is  9.267
Atomic mass % of  O is  21.169
>>> 
Enter molecular formula:  Mo2Ti2C3  # Mo[2]Ti[2]C[3]
Molar mass of  Mo2Ti2C3 is  323.691
Atomic mass % of  Mo is  59.292
Atomic mass % of  Ti is  29.576
Atomic mass % of  C is  11.132
>>> 
Enter molecular formula:  K4FeC6N6H6O3        # K[4]Fe(CN)[6].3H[2]O
Molar mass of  K4FeC6N6H6O3 is  422.384
Atomic mass % of  K is  37.026
Atomic mass % of  Fe is  13.221
Atomic mass % of  C is  17.062
Atomic mass % of  N is  19.897
Atomic mass % of  H is  1.43
Atomic mass % of  O is  11.363
>>> 
Enter molecular formula:  C10H18N2Na2O10  # Na2EDTA.2H2O
Molar mass of  C10H18N2Na2O10 is  372.22
Atomic mass % of  C is  32.269
Atomic mass % of  H is  4.87
Atomic mass % of  N is  7.526
Atomic mass % of  Na is  12.353
Atomic mass % of  O is  42.983
>>> 
Enter molecular formula:  C17H18FN3O3       # 环丙沙星
Molar mass of  C17H18FN3O3 is  331.329
Atomic mass % of  C is  61.627
Atomic mass % of  H is  5.471
Atomic mass % of  F is  5.734
Atomic mass % of  N is  12.683
Atomic mass % of  O is  14.486
Enter molecular formula:  CoMn2CdSe3O4H6S21
>>>        # CoMn[2]CdSe[3]O[4]H[6]S[21]
Molar mass of  CoMn2CdSe3O4H6S21 is  1261.534
Atomic mass % of  Co is  4.672
Atomic mass % of  Mn is  8.71
Atomic mass % of  Cd is  8.911
Atomic mass % of  Se is  18.778
Atomic mass % of  O is  5.073
Atomic mass % of  H is  0.479
Atomic mass % of  S is  53.378
```

这演示了如何从数组中获取相关数据以进行进一步计算。这种类型的字典可用于构建更大的数据集以进行数据分析。

# 物理和化学常数的数据模块

尽管 Python 有许多内置模块，例如用于数学函数的 `math`、用于编码和解码 JSON 格式的 `json`、用于图形用户界面的 `tkinter`（Tcl/Tk）等，但也可以创建包含一堆预定义函数的用户定义模块。

这种用户定义的 `def` 模块更为方便，因为它们可以部署用于特定的数据分析或获取特定数据，并且通常以包含预结构化函数、迭代、组件等的单文件格式使用。如果它被外部程序调用，它将根据外部程序中的预定义命令执行。

这种用户定义的模块文件可以保存为带有扩展名 `.py` 的单独文件（例如 `module_name.py`），并且可以被与 `def` 模块文件位于同一目录中的外部程序调用。

与内置模块一样，用户定义的模块也通过 `import (module_name)` 命令调用。本程序演示了如何基于字典为一些重要的物理和化学常数创建一个 `def` 模块（用户定义模块）。

列表、字典或元组都可用于创建此类数据模块。字典是可变的，具有映射的数据结构，并且用户更容易通过给定的字符串键访问值集，而不是引用它们的索引（如在列表或元组中），同时不允许重复的键条目，因此在以下模块中首选字典。

```python
# def 模块的算法
# 以下模块保存为 constants.py
# 键是字符串（在 " " 内），映射到它们的值。
value = {
    "R" : 0.082057366,      # 摩尔气体常数，L⋅atm⋅K−1⋅mol.−1
    "c" : 299792458,       # 真空中的光速，m/s
    "F" : 96485.3321233,   # 法拉第常数，C/mol.
    "k" : 1.380649e-23,   # 玻尔兹曼常数，J/K
    "h" : 6.62607015e-34,  # 普朗克常数，Js
    "C" : 1.602176634e-19, # 基本电荷，C
    "N" : 6.02214076e23,   # 阿伏伽德罗常数，/mol.
    "g" : 9.80665,     # 重力加速度，m/s²
    "V" : 22.41396,    # 理想气体的标准摩尔体积，L
    "e": 9.109383e-31,     # 电子质量，kg
    "p": 1.6726219e-27,    # 质子质量，kg
    "n": 1.6749275e-27,    # 中子质量，kg
    "ep" : 8.8541878e-12,  # 真空介电常数，F/m
    "mp" : 1.2566371e-6,  # 真空磁导率，N/A²
    "a" : 5.2917721e-11,   # 玻尔半径，m
    "A" : 1e-10,          # 1 埃到米
    "mu" : 1e-6,          # 1 微米到米
    "nm" : 1e-9           # 1 纳米到米
}
```

要从此模块中获取相关常数用于计算，在单独的外部程序中使用 `import` 函数，并且可以通过 `import constants` 获取此模块（第 1.6 节）。

要通过 `import constants` 在另一个外部程序中部署此 `def` 模块（即 `constants.py`），它必须位于同一目录中。

例如：`constants.value["F"]` 获取法拉第常数。

# 从玻尔兹曼常数计算摩尔气体常数

根据阿伏伽德罗常数计算摩尔气体常数值（单位为 `J.k.mol^(–1)`）的代码：

```python
import constants   # 从第 1.6 节的 def 模块导入
R = constants.value["k"] * constants.value["N"]
print("Gas Constant = ", R, "J/(K.mol.)")
```

```
>>> 
Gas Constant =  8.31446261815324 J/(K.mol.)
```

# 理想气体体积的估算

估算理想气体体积的公式为：`v = (m/M)RT/P`

```python
# v = 理想气体的体积，L
# m/M = 摩尔数
# m = 质量，g & M = 摩尔质量，g.mol.^(–1)
# R = 摩尔气体常数，0.082057366 L⋅atm⋅K^(−1)⋅mol.^(−1)
# T = 温度，K 和 P = 压力，atm.
# n = 分子数，m/M*N（在标准条件下）
# N = 阿伏伽德罗常数，6.02214076×10²³ /mol.
import constants # 从第 1.6 节导入 def 模块
# 此文件和 constant.py 必须位于同一目录。
m = input("Enter mass of the gas, g: ")
m = float (m)
M = input("Enter molar mass of the gas, g/mol: ")
```





`M = float (M)`

`T = input("Enter temperature, K: "); T = float (T)`

`P = input("Enter pressure, atm.: "); P = float (P)`

`v = (m/M)*constants.value["R"]*T/P`

`print("\nVolume of the gas, L :",v)`

`n = (m/M)*constants.value["N"]`

`print("Number of molecules: ",n)`

`>>>`

`Enter mass of the gas, g: 88`

`Enter molar mass of the gas, g/mol: 44`

`Enter temperature, K: 298`

`Enter pressure, atm.: 3.4`

`Volume of the gas, L : 14.384173569411766`

`Number of molecules:  1.204428152e+24`

# 光化学反应的量子效率

`# 本程序基于斯塔克-爱因斯坦量子定律：`

`# 量子产率，phi = mol / E`

`# mol = 生成产物的摩尔数`

`# E = 1 爱因斯坦 = Nhc/lam`

`# N = 阿伏伽德罗常数，6.02214076×10`^(`23`) `/mol.`

`# h = 普朗克常数，6.62607015e–34 Js`

`# c = 光速，299792458 m/s`

`# lam = 辐射波长，m`

`import constants # 从第 1.6 节导入默认模块`

`# 此文件和 constant.py 必须位于同一目录。`

`mol = input("Enter number of moles of product formed: ")`

`mol = float (mol)`

`lam = input("Enter wavelength of radiation in Angstroms: ")`

`lam = float (lam)`

`lam = lam*constants.value["A"]`

`E = constants.value["N"]*constants.value["h"]* constants.value["c"]/lam`

`print("\nEinstein absorbed  (J): " ,round (E,4))`

`phi = mol*100/E`

`print("\nQuantum yield, % :" ,round (phi,4))`

`>>>`

`Enter number of moles of product formed: 1e4`

`Enter wavelength of radiation in Angstroms: 4310`

`Einstein absorbed  (J): 277555.8367`

`Quantum yield, % : 3.6029`

# [从.csv 文件中获取氨基酸的 R[f]数据](#toc.xhtml_s12a)

`.csv`文件指的是以类似文本格式存储的逗号分隔值数据，可以用 Microsoft Excel 或 Google Sheet 获取。物理或化学常数或实验结果可以存储在`.csv`文件格式中。

读取、写入或存储数据在`.csv`文件格式中更为方便，特别是对于数值数据。必须强调的是，从 IDLE 分析的数据可以存储到单独的`.csv`文件中，并可以通过`numpy`获取多维数组，或通过 Pandas 获取数据框，或通过 matplotlib 等绘图工具获取。

20 种氨基酸的分子式、质量和 R[f]值存储在`amino_acids.csv`文件中，如*表 1.1 所示：*

![](img/41.jpg)

**表 1.1：** 氨基酸的`.csv`文件内容

# 本程序演示如何从`.csv`文件中获取数据。

```python
import csv     # built-in module for csv
with open('amino_acids.csv') as file:
    reader = csv.reader(file)  # indentation space
    rows = list(reader)
    print(rows[0])    # Header values as list
    print(rows[2])    # fetching rows 2 & 7 as list
    print(rows[7])
```

`>>>`

`['No', 'Name', 'Rf ', 'Molar mass', 'Symbol', 'Letter', 'Formula', 'Structure']`

`['2', 'Arginine', '0.16', '174.2', 'Arg', 'R', 'C6H14N4O2', 'HN=C(NH2)-NH-(CH2)3-CH(NH2)-COOH']`

`['7', 'Glutamine', '0.25', '146.14', 'Gln', 'Q', 'C5H10N2O3', 'H2N-CO-(CH2)2-CH(NH2)-COOH']`

# 从.csv 文件中获取氨基酸的选择性数据

```python
import csv  # based on previous program using 'amino_acids.csv' file.
with open('amino_acids.csv', 'r') as file:
    reader = csv.reader(file)
    for row in reader:
        print(row[(1)]," ", row[(2)]) # printing columns 2 and 3 in .csv
```

`>>>`

`Name   Rf`

`Alanine   0.3`

`Arginine   0.16`

`Asparagine   0.21`

`Aspartic Acid   0.24`

`Cysteine   0.37`

`Glutamic Acid   0.31`

`Glutamine   0.25`

`Glycine   0.25`

`Histidine   0.12`

`Isoleucine   0.53`

`Leucine   0.61`

`Lysine   0.12`

`Methionine   0.51`

`Phenylalanine   0.62`

`Proline   0.24`

`Serine   0.26`

`Threonine   0.3`

`Tryptophan   0.61`

`Tyrosine   0.55`

`Valine   0.44`

# 将'amino_acids.csv'转换为字典

将数据存储为字典格式很方便，因为它具有键值，从中可以轻松获取数据，并且可以防止重复条目。以下程序从`amino_acids.csv`（来自第 1.10 节）获取氨基酸数据到字典中。

```python
import csv
d = {}
with open('amino_acids.csv', mode='r') as f:
    data = csv.reader(f)
    d = {rows[1]:rows[2] for rows in data}  # Note for braces & brackets
    # returns data from coloumns 2 and 3
    print(d)
```

`>>>`

`{'Name': 'Rf ', 'Alanine': '0.3', 'Arginine': '0.16', 'Asparagine': '0.21', 'Aspartic Acid': '0.24', 'Cysteine': '0.37', 'Glutamic Acid': '0.31', 'Glutamine': '0.25', 'Glycine': '0.25', 'Histidine': '0.12', 'Isoleucine': '0.53', 'Leucine': '0.61', 'Lysine': '0.12', 'Methionine': '0.51', 'Phenylalanine': '0.62', 'Proline': '0.24', 'Serine': '0.26', 'Threonine': '0.3', 'Tryptophan': '0.61', 'Tyrosine': '0.55', 'Valine': '0.44'}`

# 使用列表数据估算速率常数

从创建的列表索引中，更容易分离或分析数据。列表比字典具有更高的灵活性，特别是在执行时读取大量数据值时。因此，对于处理包含大量行的`.csv`数据，最好将其转换为列表。本程序说明了将`.csv`数据处理为列表的过程。

亚硝酸铵在水溶液中分解为氮气的一级动力学。测量的氮气体积（以毫升为单位）与定期时间间隔的数据在`.csv`文件中制表并保存为`rate.csv`。

`rate.csv`文件的内容在*表 1.2 中给出：*

| **编号** | **时间（分钟）** | **N[2]体积（毫升）** |
| --- | --- | --- |
| 1 | 10 | 6.28 |
| 2 | 15 | 8.99 |
| 3 | 20 | 11.44 |
| 4 | 25 | 13.65 |
| 5 | 无限 | 35.05 |

**表 1.2：** NH[4]NO[2]分解形成 N[2]（`.csv`数据）

```python
# Rate constant, k = 1/t(log`[`e`] `[V`[`inf`]`/{V`[`inf`] `– V`[`t`]`}])`
# V`[`t`] `= Observed volume at the given time, t (in min.)`
# V`[`inf`] `= Volume at infinite time (here, maximum value)`
# Algorithm for the determination of rate constant`
# Fetch the .csv file data as a list in IDLE.`
# Fetch volumes to find the maximum volume at infinite time.`
# Substitute ‘t’ and ‘V’ in formula based on their indices.`
# Estimating the rate constant for each time and volume.`
# Averaging the rate constant data`
import csv    # built-in .csv module
import math    # math module for natural logarithm
vol = []
# creating a list for volume to find volume at infinite time
with open('rate.csv','r') as file:
    for data in csv.reader(file):
        try:       # indentation tabs must be followed
            # error handler for conversion of str to float
            vol1 = (float(data[2])) # separating the volume by index
            vol.append(vol1)  # collecting volume data as a list
            print(t1)
            print(vol)
        except:
            next   # indentation tabs must be followed
print("\nObserved volumes, ml: ", vol)  # Volumes at successive time values
print("\nVolume at infinite time: ",max(vol))
k = []
# creating a list of rate constants (k), by append function
with open('rate.csv','r') as file:
    for data in csv.reader(file):
        try:
            t = 1/(float(data[1]))    # reciprocal for time values
            k1 = max(vol)/(max(vol) - float(data[2]))
            k2 = round(t* math.log(k1),6) # calculating rate constants
            # collecting rate constants, k2 in k by append
            k.append(k2)
        except: # error handler to collect string values
            next    # indentation space must be noted
print("\nRate constant values, /min: ", k)
# rate constants at successive time values
print("\nAverage rate constant, /min.: ",(sum(k)/len(k)))
```

`>>>`

`['No', 'Time (min.)', 'Volume of N2 (ml)']`

`['1', '10', '6.28']`

`['2', '15', '8.99']`

`['3', '20', '11.44']`

`['4', '25', '13.65']`

`['5', 'infinite', '35.05']`

`Observed volumes, ml:  [6.28, 8.99, 11.44, 13.65, 35.05]`

`Volume at infinite time:  35.05`




`速率常数数值，/min：[0.019744, 0.019758, 0.019755, 0.019735]`

`平均速率常数，/min：0.019748`

# 将速率常数数据导出为 .csv 文件

数据分析完成后，可能需要将其存储以供进一步处理。虽然数据可以存储为 `.txt` 文件格式，但将其保存为 `.csv` 文件更为实用，因为它可用于图形化解读或统计分析，这是因为 `.csv` 文件可以快速地在 Microsoft Excel、Google Sheets 或任何电子表格软件中打开。

```
# 将分析得到的速率常数数值以及氮气体积和时间数据导出到一个新的 .csv 文件中。
# 使用 csv.writer(file_name) 命令创建新的 .csv 文件。
# 并使用 write.writerows (zip(list1, list2)) 函数。
# zip 函数将 # 13 中创建的所有列表组合起来。
# 创建一个包含 3 列的 .csv 文件，并逐行打印数据。
# 基于先前程序的输入 .csv 数据文件。
# 输出的 .csv 文件存储在同一目录下
import csv
import math    # 用于获取自然对数
with open('rate.csv','r') as file:
    for data in csv.reader(file):
        print (data)         # 打印 .csv 文件中的给定数据
vol = []     # 创建一个用于存储体积时间的列表
with open('rate.csv','r') as file:
    for data in csv.reader(file):
        try:
            vol1 = (float(data[2])) # 字符串转浮点数的错误处理
            vol.append(vol1)  # 从数据中分离出体积
            print(t1)   # 将体积数据收集为单独的列表
            print(vol)
        except:
            next
print("\n 观测到的体积，ml：", vol)   # 连续时间点对应的体积
print("\n 无限时间时的体积：",max(vol))
time1 = []
k = [] # 创建一个速率常数列表
rate_const =[]
with open('rate.csv','r') as file:
    for data in csv.reader(file):
        try:
            t = 1/(float(data[1]))
            time1.append(1/t)  # 时间值的倒数
            k1 = max(vol)/(max(vol) - float(data[2]))
            k2 = round(t* math.log(k1),6) # 计算速率常数
            k.append(k2) # 将速率常数收集为列表
            rate_const.append([k2])
        except:   # 必须遵循缩进制表符
            next
print("\n 时间间隔，min：", time1)
print("\n 速率常数数值，/min：", k)
# 连续时间点对应的速率常数
print("\n 平均速率常数，/min：",(sum(k)/len(k)))
# 写入处理后的速率常数数据
file = open('rate_constants.csv', 'w+', newline ='')
with file:
    # 在同一目录下创建 .csv 文件 "rate_constants"。
    write = csv.writer(file)
    write.writerow(["时间 (min.)", "体积 (ml)", "速率常数"])        # 表头列表
    write.writerows(zip(time1,vol, k)) # 数据列表
    # 使用 zip 函数打印三个列表
    write.writerow([" ", " ", " "]) # 空行
    write.writerow(["", "速率常数 = ", (sum(k)/len(k))])
>>>
```

*表 1.3* 显示了文件 `rate_constants.csv` 的输出内容

| **时间 (min.)** | **体积 (ml)** | **速率常数** |
| :--- | :--- | :--- |
| `10` | `6.28` | `0.019744` |
| `15` | `8.99` | `0.019758` |
| `20` | `11.44` | `0.019755` |
| `25` | `13.65` | `0.019735` |
|  |  |  |
|  | `速率常数 =` | `0.019748` |

**表 1.3：** 通过 NH4NO2 分解形成 N2 的速率常数估算

```
>>>
['编号', '时间 (min.)', 'N2 体积 (ml)']
['1', '10', '6.28']
['2', '15', '8.99']
['3', '20', '11.44']
['4', '25', '13.65']
['5', '无限', '35.05']
观测到的体积，ml： [6.28, 8.99, 11.44, 13.65, 35.05]
无限时间时的体积： 35.05
时间间隔，min： [10.0, 15.0, 20.0, 25.0]
速率常数数值，/min： [0.019744, 0.019758, 0.019755, 0.019735]
平均速率常数，/min： 0.019748
```

# math 模块

基本算术运算无需导入此模块即可完成，但对于高级数学函数，应导入 `math` 模块，语法为 `import math.`

对数、π、平方根、弧度以及所有三角函数（如 sin、cos、tan 值）都可以通过 `import math` 模块执行，语法为：`math.(函数名)`。然而，`math` 模块仅支持浮点数，不支持复数，而 `cmath` 模块用于复数运算。

不使用 `math` 模块的函数：

```
x = 2.3; y = 8.2; z = -4.3
print(min(x,y,z)) # 返回最小值
print(max(x,y,z)) # 返回最大值
print(abs(z))  # 返回不带符号的值
print(pow(4,2))  # 返回 4 的 2 次方
>>>
-4.3
8.2
4.3
16
```

部分数学函数列表：

```
ceil(x)   # 返回大于等于 x 的最小整数。
copysign(x, y) # 返回带有 y 符号的 x 值
fabs(x)   # 返回 x 的绝对值
factorial(x)   # 返回 x 的阶乘
floor(x)   # 返回小于等于 x 的最大整数
fmod(x, y)   # 返回 x 除以 y 的余数
isfinite(x)   # 如果 x 既不是无穷大也不是 NaN（非数字），则返回 True
isinf(x)   # 如果 x 是正无穷或负无穷，则返回 True
isnan(x)   # 如果 x 是 NaN（非数字），则返回 True
ldexp(x, i)    # 返回 x * (2**i)
modf(x)   # 返回 x 的小数部分和整数部分
log(x[, b])   # 返回以 b 为底的 x 的对数（默认值为 e）
exp(x)    # 返回 e**x
log2(x)   # 返回以 2 为底的 x 的对数
log10(x)   # 返回以 10 为底的 x 的对数
pow(x, y)   # 返回 x 的 y 次方
sqrt(x)   # 返回 x 的平方根
cos(x)    # 返回 x 的余弦值
sin(x)    # 返回 x 的正弦值
tan(x)    # 返回 x 的正切值
degrees(x)   # 将角度 x 从弧度转换为度
radians(x)   # 将角度 x 从度转换为弧度
erf(x)    # 返回 x 处的误差函数值
pi    # 返回 pi 值 (22/7)
e    # 返回 e 的值 (2.71828…)
```

# 10 的幂 (e)

10 的幂用 'e' 表示。`xe2` 返回 `x × 10²`。指数函数表示为 `math.e**x`

```
import math
print(round(1.4e–3,4)) # 四舍五入到 4 位小数
print(round(math.e**–6.5711,4))
>>>
0.0014
0.0014
```

```
import math
N = 6.023e23; print(N)
k = 2.813e-27
print(N/k)
print (math.isnan(N/k)) # 如果是数字则返回 False
>>>
6.023e+23
2.1411304656949877e+50
False
```

# pH 计量酸碱滴定

## 向已知体积的酸中加入碱

*# pH = –log10 [H+]*

```
import math
a = input ("请输入酸的当量浓度 ")
a = float (a)
b = input ("请输入碱的当量浓度 ")
b = float (b)
v = input ("请输入酸的总体积 " )
v = float(v)
v2 = 0     # 用于加入碱的等分试样
pH = 0
while pH < 8:
    conc = a - (b * v2 / v) # 剩余酸的浓度
    v2 = v2 + 1
    if conc > 0:
        pH = -(math.log10(conc))
    elif round(conc,4) == 0:
        pH = 7   # 在中和点
    else:
        conc = (b * v2)/(v+v2) # 过量碱的浓度
        pH = 14 + (math.log10(conc))  # pH = 14 – pOH
        # 应使用校正因子进行修正以获得过量碱的浓度。
    print("体积 = ", (v2-1),"ml", " pH =", round(pH,2), " 浓度 = ", round(conc,4))
>>>
请输入酸的当量浓度 0.1
请输入碱的当量浓度 0.2
请输入酸的总体积 20
体积 =  0 ml  pH = 1.0  浓度 =  0.1
体积 =  1 ml  pH = 1.05  浓度 =  0.09
体积 =  2 ml  pH = 1.1  浓度 =  0.08
体积 =  3 ml  pH = 1.15  浓度 =  0.07
体积 =  4 ml  pH = 1.22  浓度 =  0.06
体积 =  5 ml  pH = 1.3  浓度 =  0.05
体积 =  6 ml  pH = 1.4  浓度 =  0.04
体积 =  7 ml  pH = 1.52  浓度 =  0.03
体积 =  8 ml  pH = 1.7  浓度 =  0.02
体积 =  9 ml  pH = 2.0  浓度 =  0.01
体积 =  10 ml  pH = 7  浓度 =  0.0
体积 =  11 ml  pH = 12.88  浓度 =  0.075
```

# 理想气体分子的均方根速度和平均速度

`平均速度 (m/s) = (8RT/πM)⁰.5`



# 均方根速度

`# 均方根速度 (m.s`^(`–1`)`) = (3RT/M)⁰.5`

`# R 是气体常数 = 8.314 kg⋅m`^(`2`)`⋅s`^(`−2`)`⋅K`^(`−1`)`⋅mol`^(`−1`)`

`# T 是开尔文温度`

`# π 是 22/7`

`# M 是气体的摩尔质量，单位为 kg/mol`

```python
import math   # 导入 math 模块

M = input ("Enter molecular weight of the gas = ")
M = float (M)/1000

T = input ("Enter the temperature = ")
T = float (T)

ave_vel = (8 * 8.314 * T) / (math.pi * M)
rms = (3 * 8.314 * T) / M

ave_vel = math.sqrt(ave_vel)
rms = math.sqrt(rms)

print("Average velocity = ", round(ave_vel, 4), " m/s")
print("R.M.S. velocity = ", round(rms, 4), " m/s")
```

```
>>>
Enter molecular weight of the gas = 32
Enter the temperature = 303
Average velocity = 447.7354  m/s
R.M.S. velocity = 485.9728  m/s
```

# 由活化能计算速率常数

`# 阿伦尼乌斯方程：速率常数, k = A e^(–Ea/RT)`

- `A`：阿伦尼乌斯（指前）因子，单位为 `M^(–1).s^(–1)`
- `E[a]`：活化能，单位为 `J.mol^(–1)`
- `R`：气体常数 = `8.314 J.K^(–1).mol^(–1)`
- `T`：温度，单位为 `K`
- `k`：速率常数，单位为 `M^(–1).s^(–1)`（二级反应的单位）

`A` 的单位取决于反应级数。

```python
import math

A = input ("Enter Arrhenius factor = "); A = float (A)
E = input ("Enter energy of activation = ")
E = float (E)
T = input ("Enter temperature = "); T = float (T)

k = A * math.e**(-E/(8.314*T))

print("\nRate constant for the reaction = ", k)
```

```
>>>
Enter Arrhenius factor = 10
Enter energy of activation = 1e5
Enter temperature = 300
Rate constant for the reaction =  3.87101163488511e-17
```

# 从弧度计算正弦值（角度）

对于三角函数，应进行弧度与度数之间的适当互换，如下所示：

```python
import math

angle = input ("Enter the angle in degrees: ")
angle = float (angle)  # 浮点数转换以避免错误
angle = math.radians(angle)  # 将弧度转换为度数
angle = math.sin(angle)  # 返回正弦值

print("Sine value of the angle = ", round (angle, 4))
```

```
>>>
Enter the angle in degrees: 72
Sine value of the angle =  0.9511
```

# 从键角估算键长

假设三个原子 `x`、`y` 和 `z` 以直角三角形方式排列。原子 `x` 与原子 `y` 和原子 `z` 均成键。原子 `x` 和 `y` 之间的键长为 5 Å，`∠xyz` 的锐角为 31°，`∟yxz` 为直角。求原子 `x` 和 `z` 之间的键长。

锐角 `∠xyz = 31°`，`∟yxz = 90°`（直角三角形）。

`tan (∠xyz) = x 和 z 之间的键长 / x 和 y 之间的键长`

`tan (31) = x 和 z 之间的键长（待计算） / 5 Å`

以下是计算 `tan (angle)` 和键长的代码：

```python
import math

angle = input ("Enter the bond angle (degrees): "); angle = float (angle)
angle = math.radians(angle)   # 将弧度转换为度数
angle = math.tan(angle)   # 返回正切值

bond_length1 = input ("Enter the bond length (between x & y in Angstroms): ")
bond_length1 = float(bond_length1)

bond_length2 = angle * bond_length1

print("\nBond length (between x & z in Angstroms): ", round(bond_length2,0))
```

```
>>>
Enter the bond angle (degrees): 31
Enter the bond length (between x & y in Angstroms): 5
Bond length (between x & z in Angstroms):  3.0
```

# 算术运算符的优先级

执行基于算术运算符的优先级，这里给出了重要算术运算符的优先级，遵循 **PEMDAS** 规则。

- **P:** 括号 `()`
- **E:** 指数（幂，`a^b` 表示为 `a**b`）
- **M:** 乘法 `*`
- **D:** 除法 `/`
- **A:** 加法 `+`
- **S:** 减法 `-`

使用多个算术运算符时，遵循优先级顺序以避免错误结果非常重要。以下示例展示了根据运算优先级的输出。

```python
print (4+3*2)
```

```
>>>
10    # 整数输出
```

```python
print (4/3*2)   # 全部为整数
```

```
>>>
2.6666666666666665  # 浮点数输出
```

```python
print (4/(3*2))
```

```
>>>
0.6666666666666666
```

```python
print (5+4*3**2)    #3**2 是 3 的平方 – 最高优先级
```

```
>>>
41
```

```python
print ((5+4)*3**2)  # (5+4) 具有最高优先级
```

```
>>>
81
```

```python
print (5+(4*3)**2)  # (4*3) 具有最高优先级
```

```
>>>
149
```

# 商和取模运算符

`//` 符号用于求商。它返回左操作数 (`a`) 除以右操作数 (`b`) 的商，语法为 `a//b`。

`%` 符号是取模运算符。它返回左操作数 (`a`) 除以右操作数 (`b`) 的余数，语法为 `a%b`。

```python
print (17.0//2)  # 浮点数和整数
```

```
>>>
8.0    # 浮点数输出
```

```python
print (17.0%2)  # 浮点数和整数
```

```
>>>
1.0    # 浮点数输出
```

# 赋值运算符

这些运算符用于赋值，以下是一些赋值运算符：

- `=`：`a = 8` 表示，`a = 8`
- `+=`：`a += 2` 表示，`a = a + 2`
- `-=`：`a -= 3` 表示，`a = a - 3`
- `*=`：`a *= 2` 表示，`a = a * 2`
- `/=`：`a /= 3` 表示，`a = a / 3`
- `%=`：`a %= 2` 表示，`a = a % 2`
- `//=`：`a //= 3` 表示，`a = a // 3`
- `**=`：`a **= 3` 表示，`a = a ** 3`
- `&=`：`a &= 3` 表示，`a = a & 3`

```python
a = 2; a += 8; print (a) # 递增 a = a+8
```

```
>>>
10
```

```python
a = 2; a *= 8; print (a)
```

```
>>>
16
```

```python
a = 3; a –= 8; print (a) #递减 a = a–8
```

```
>>>
–5
```

```python
a = 3; a //= 2; print(a)
```

```
>>>
1
```

# 比较运算符

这些运算符是布尔类型，用于比较值，返回 `True` 或 `False`。一些比较运算符如下：

- `==`：表示等于，`a == b`
- `!=`：表示不等于，`a != b`
- `>`：表示大于，`a > b`
- `<`：表示小于，`a < b`
- `>=`：表示大于或等于，`a >= b`
- `<=`：表示小于或等于，`a <= b`

```python
a = 1; b = 2; print (a == b)
```

```
>>>
False
```

```python
a = 1; b = 2; print (a != b)
```

```
>>>
True
```

```python
a = 1; b = 2; print (a <= b)
```

```
>>>
True
```

# 逻辑运算符

这些运算符用于条件语句，返回 `True` 或 `False`（布尔值）。有三种逻辑运算符。

- `and`：如果两个语句都为真，则返回 `True`。
- `or`：如果其中一个语句为真，则返回 `True`。
- `not`：如果结果为真，则返回 `False`。

```python
a = 1; b = 2; print (a < 8 and b < 5)
```

```
>>>
True
```

```python
a = 1; b = 2; print (a > 8 or b < 5)
```

```
>>>
True
```

```python
a = 1; b = 2; print (a > 8 or b < a)
```

```
>>>
False
```

```python
a = 1; b = 2; print (not (a > 8 or b < a))
```

```
>>>
True
```

```python
a = "ZnS"; b = "MnS"; c = "MnS"
print (not (a == c or b == c))
```

```
>>>
False
```

# 身份运算符

这些运算符用于比较两个对象的内存位置，特别是当两个对象具有相同名称时，可以通过其内存位置进行区分。它返回 `True` 或 `False`（布尔类型）。有两个身份运算符：`is` 和 `is not`。

- `is`：如果两个变量相同，则返回 `True`。
- `is not`：如果两个变量不同，则返回 `True`。

```python
a = ["FeO", "ZnO"]; b = ["FeO", "ZnO"]; print (a is b)
# 比较两个列表 a 和 b
```

```
>>>
False
```

```python
a = ["FeO", "ZnO"]; b = ["FeO", "ZnO"]; print (a == b)
# 与 'is' 运算符的关键区别
```

```
>>>
True
```

```python
a = ["FeO", "ZnO"]; b = a; print (a is b)
```

```
>>>
True
```

```python
a = ["FeO", "ZnO"]; b = ["FeO", "ZnO"]; print (a is not b)
```

```
>>>
True
```

# 成员运算符

这些布尔运算符用于测试某个元素是否存在于对象中。有两个成员运算符：`in` 和 `not in`。



`in` 运算符在对象中存在指定元素时返回 True，而 `not in` 运算符在对象中不存在指定元素时返回 True。

```python
a = ["FeO", "ZnO"]; print ("ZnO" in a)
```
```
>>> True
```

```python
a = ["FeO", "ZnO"]; print ("NiO" in a)
```
```
>>> False
```

```python
a = ["FeO", "ZnO"]; print ("NiO" not in a)
```
```
>>> True
```

```python
a = ["FeO", "ZnO"]; print ("ZnO" not in a)
```
```
>>> False
```

# cmath 模块

对于涉及复数的数学运算，使用 `cmath` 模块代替 `math` 模块：

```python
import cmath; import math

a = 2 + 5j; b = 3 - 1j; c = [a, b] # 转换为列表

d = a/0.5j + 2j

e = (d.real)     # 从复数中提取实部

print(type(a))   # 返回类型

print(type(c)); print(d); print(e)

print (cmath.sqrt(a))

print (cmath.phase(a))    # 返回复数的相位

print (cmath.polar(a))    # 返回极坐标

print (cmath.cos(a))

print (math.cos(a.real))   # 使用 math 模块计算余弦
```
```
>>> <class 'complex'>
<class 'list'>
(10-2j)
10.0
(1.921609326467597+1.3009928530039094j)
1.1902899496825317
(5.385164807134504, 1.1902899496825317)
(-30.88223531891674-67.47278844058752j)
-0.4161468365471424
```

# 审查用户输入数据

不同类型的用户输入数据值，如 `int`、`float`、`list` 或 `str`，在执行前必须进行验证以避免错误。例如，如果用户输入的是文本值（作为 `str`），而不是 `float`，程序会抛出错误并导致终止。

**根据分子量计算当量：**

```python
# 当量 = 分子量 / 化合价
mol_wt = input ("Enter the molecular weight:  ")

mol_wt = float(mol_wt) # 转换为浮点数格式

valence = input ("Enter the valence:  ")

valence = float(valence); equ_wt = (mol_wt)/ valence

print ("\nEquivalent weight is: ", equ_wt)
```

**无错误输出：**
```
>>> Enter the molecular weight:  126
Enter the valence:  2
>>> Equivalent weight is:  63.0
```

**有错误输出：**
```
Enter the molecular weight:  benzene
>>> Traceback (most recent call last):
  File "C:\Users\…", line 2, in <module>
    mol_wt = float(mol_wt)
ValueError: could not convert string to float: 'benzene'
```

**处理用户输入中的错误：**

验证由不当用户输入数据或无关数据执行引起的错误，可以通过错误处理器来实现。使用错误处理器，可以将错误原因显示给用户，而不是终止程序。

错误处理的语法如下：
```python
try:
… 无输入或数据错误的正常执行
except error_type:
print("错误原因")
```

基于前面的例子（根据分子量计算当量），如果用户输入了无关的值，可以通过以下代码处理错误。

在前面的程序中，如果用户输入了字符串值作为分子量，它会返回错误，必须将其显示为消息。

```python
mol_wt = input ("Enter the molecular weight:  ")

try:     # 前面给出了缩进空格。
    mol_wt = float(mol_wt)  # 转换为浮点数格式

    valence = input ("Enter the valence:  ")
    valence = float(valence)
    equ_wt = (mol_wt)/ valence
    print ("\nEquivalent weight is: ", equ_wt)

except   ValueError:  # 前面给出了缩进空格。
    print("\nYou have not entered a number for molecular weight.")
```
```
>>> Enter the molecular weight:  benzene
You have not entered a number for molecular weight.
```

在此，错误处理器部分使用 `except ValueError:` 而不是仅使用 `except:`，也可以抑制所有类型的错误，例如值除以零（如 `ZeroDivisionError`:）。

**处理化合价为零的除法错误：**

如果除以零，会抛出错误。这可以通过错误处理器 `ZeroDivisionError` 来抑制。

```python
mol_wt = input ("Enter the molecular weight:  ")

try:
    mol_wt = float(mol_wt); valence = input ("Enter the valence:  ")
    valence = float(valence) # 转换为整数格式
    equ_wt = (mol_wt)/ valence
    print ("\nEquivalent weight is: ", equ_wt)

except ZeroDivisionError:
    print("\nError. Value is divided by zero. Valence is not zero.")
```
```
>>> Enter the molecular weight:  126
Enter the valence:  0.0
Error. Value is divided by zero. Valence is not zero.
```

如果未包含错误处理器，它会抛出 `ZeroDivisionError`，如下所示：

**未处理除零错误的程序：**

```python
# 未抑制除零错误的先前程序。
mol_wt = input ("Enter the molecular weight:  ")
mol_wt = float(mol_wt)

valence = input ("Enter the valence:  ")
valence = float(valence) # 转换为整数
equ_wt = (mol_wt)/ valence
print ("\nEquivalent weight is: ", equ_wt)
```
```
>>> Enter the molecular weight:  126
Enter the valence:  0.0
Traceback (most recent call last):
  File "C:\Users\…", line 5, in <module>
    equ_wt = (mol_wt)/ valence
ZeroDivisionError: float division by zero
```

# 处理用户输入中的错误

尽管错误处理器会指出用户所犯错误的性质，但程序无法执行，结果也无法获得。在某些特定情况下，用户的输入错误可以通过逻辑方式处理，这意味着不是仅仅通过抱怨用户所犯错误的性质来避免程序的执行。简单来说，程序应该是可容错的，通过逻辑方式克服用户输入中可修正的错误。

例如，如果用户输入了一个 `float` 数字而不是所需的 `int` 数字格式，可以将其转换为整数，然后程序可以执行。这使得程序更加用户友好。

# 氧化还原反应中转移的电子数

以下示例说明了通过验证数据类型以逻辑方式处理用户输入中的错误：

```python
n1 = input("Oxidation state of the element before the reaction: = ")
n1 = float (n1); n1 = int(n1)

n2 = input("Oxidation state of the element after the reaction: = ")
n2 = float (n2); n2 = int(n2)

electrons = n2 - n1

if (n2 - n1)> 0:    # 逻辑比较
    print("\nOxidation reaction")

if (n2 - n1) < 0:
    print("\nReduction reaction")

if (n2 - n1) == 0:
    print("No change in oxidation state")

print ("\nNumber of electrons involved = ", abs(electrons))
```
```
>>> Oxidation state of the element before the reaction: = 7
Oxidation state of the element after the reaction: = 2
Reduction reaction
Number of electrons involved =  5
```

在此程序中，如果用户输入了 7.2 作为反应前元素的氧化态值，输入了 2.2 作为反应后元素的氧化态值，那么这两个值都会通过 `int()` 函数分别转换为整数 7 和 2。

必须强调的是，在某些情况下，分数氧化态也是可能的。

这里的 `abs()` 函数返回反应中涉及的电子数的绝对值，因为它应该是一个正整数。

通过将 `float` 输入转换为整数，前述程序的输出如下：
```
>>> Oxidation state of the element before the reaction: = -2.2
Oxidation state of the element after the reaction: = -5.2
Reduction reaction
Number of electrons involved =  3
```

在此，反应前元素的氧化态被转换为 –2（而不是输入的 –2.2），反应后元素的氧化态被转换为 –5（而不是输入的 –5.2）。




通过结合所需的错误处理程序来实现逻辑条件，程序可以通过逻辑分析输入来执行，而不是直接终止。

### 条件与循环

为了在逻辑条件下执行代码，或执行迭代，或通过模拟达到预期结果，需要使用不同类型的条件和循环。以下章节将简要讨论一些基本的语句、条件和循环。

# if … elif … else 语句

这是广泛用于逻辑分析、数据审查、迭代执行以及在循环和代码块中执行代码的重要条件语句之一。

```python
# 比较化合物的摩尔质量
mm1 = input("Enter the molar mass of compound #1: ")
mm1 = float(mm1); mm2 = input("Enter the molar mass of compound #2: ")
mm2 = float(mm2)
if mm1 > mm2:
    print("\nCompound #1 has higher molar mass.")
elif mm1 == mm2:
    print("\nMolar masses of both compounds are same.")
else:
    print("\nCompound #2 has higher molar mass.")
```

```
>>> 
Enter the molar mass of compound #1: 256.27
Enter the molar mass of compound #2: 286.26
Compound #2 has higher molar mass.
```

不同摩尔质量下的输出。

```
>>> 
Enter the molar mass of compound #1: 286.27
Enter the molar mass of compound #2: 286.27
Molar masses of both compounds are same.
```

# 使用 if … else 循环进行错误处理

此示例说明了如何使用 if else 循环来抑制零除错误。

```python
# 当量质量 = 摩尔质量 / 化合价
import math
mm = input("Enter the molar mass of compound #1: "); mm = float(mm)
valency = input("Enter the valency of compound #1: ")
valency = float(valency)
if valency > 0:
    print("Equivalent mass: ", mm/valency)
else:
    pass
```

```
>>> 
Enter the molar mass of compound #1: 126
Enter the valency of compound #1: 0
>>>          （无输出）
```

此程序对于化合价为零的化合物会抛出零除错误。通过使用关键字 `pass`，可以终止进一步的执行。

# 嵌套循环

嵌套循环是指一个循环包含在另一个循环内部。内层循环会针对外层循环的每次迭代执行。`if…else 或 while` 语句被嵌套在主循环内部。

```python
mm1 = input("Enter the molar mass of compound #1: ")
mm1 = float(mm1)
if mm1 <= 100:
    if mm1 >= 50: # 第二个 if 语句
        print("Molar mass is between 50 to 100")
    else:
        print("Molar mass is less than 50")
else:
    print("Molar mass is greater than 100")
```

不同摩尔质量输入下的输出。

```
>>> 
Enter the molar mass of compound #1: 113
Molar mass is greater than 100
>>> 
Enter the molar mass of compound #1: 43
Molar mass is less than 50
>>> 
Enter the molar mass of compound #1: 82
Molar mass is between 50 to 100
```

# while 循环

当条件为真时，可以使用它来执行代码。它广泛用于迭代。

```python
n = input("enter an integer less than 10: ")
n = int(n)
while n <= 10:
    print(n);   n += 1
    if n == 10:   # 嵌套循环
        break    # 停止循环执行
else:
    print("It is instructed to enter a number below 10.")
```

```
>>> 
enter an integer less than 10: -1
-1
0
1
2
3
4
5
6
7
8
9
>>> 
enter an integer less than 10: 13
It is instructed to enter a number below 10.
```

用于持续用户输入的无限循环：

```python
x = 0
while x == 0:      # 这会创建一个无限循环
    n = input("Enter a number : ")
    print ("You entered: ", n)
```

# for 循环

它用于执行迭代以及在指定条件下执行代码。

```python
list1 = ["nitrobenzene", "chlorobenzene", "phenol"]
for x in list1:    # 注意缩进空格
    print (x)
```

```
>>> 
nitrobenzene
chlorobenzene
phenol
```

以下列表包含化合物及其分子式：

```python
list1 = ["ZnS", "ZnO", "ZnSO4", "ZnCl2", "Zn(OH)2", "Zn(NO3)2"]
n=len(list1)    # n (list1 中的元素数量) = 6
for x in list1:  # 冒号后的缩进空格
    n = n-1    # 从 6–1, 5–1, 4–1 依此类推…
    if n < 0:    # (n = –1) ZnS 的索引为 0
        break
    else:     # 根据最大索引打印
        print (list1[n])
```

```
>>> 
Zn(NO3)2
Zn(OH)2
ZnCl2
ZnSO4
ZnO
ZnS
```

```python
for x in "5278":
    y = float(x); print (y*2)
```

```
>>> 
10.0
4.0
14.0
16.0
```

```python
# 从分子式中分离元素以计算摩尔质量
MF = input ("Enter molecular formula: ")    # C2H5NH2 乙胺
a =[]; b = []
for x in MF:
    try:
        y = float(x); a.append(y)     # 分离数字
    except:
        z = str(x); b.append(z)      # 分离字符串
print(a); print(b)
```

```
>>> 
Enter molecular formula: C2H5N1H2 C2H5NH2 input as C2H5N1H2
[2.0, 5.0, 1.0, 2.0]
['C', 'H', 'N', 'H']
```

```python
list1 = [-1.30, 2.87, -4.13]
for x in list1:
    print (x+0.004)
```

```
>>> 
-1.296
2.874
-4.126
```

```python
list1 = [-3.1, -1.4, -4.4, -3.3, -1.1]
for x in list1:
    print(x)
    if x == -4.4:
        break    # 停止执行
```

```
>>> 
-3.1
-1.4
-4.4
```

# range() 函数

它也是一种循环函数，通过指定次数执行。它返回给定值之间带增量的数字序列。它也可以与 `for 循环` 和 `if…else` 条件一起使用。默认起始值为 0，增量值为 1。

语法：`range (from, to, increment)`

```python
for x in range(8):
    print(x)
    if x == 6:   # 从 0 到 6
        break
```

```
>>> 
0
1
2
3
4
5
6
```

```python
for x in range(-3, 3):
    print(x) from –3
```

```
>>> 
-3
-2
-1
0
1
2
```

```python
for x in range(-4, 3, 2): # 从 –4 开始，增量为 2，直到 3
    print(x)
```

```
>>> 
-4   # –4 + 2 = –2
-2   # –2 + 2 = 0
0   # 0 + 2 =2
2
```

但 `for 循环` 迭代中仅使用整数，如果使用浮点数则会报错。

```python
for x in range(0.2,8,2):
    print(x)
# 预期输出 0.2, 2.2, 6.2。
# 但由于浮点数 0.2，它会给出以下错误。
```

```
>>> 
Traceback (most recent call last):
  File "C:\Users\… file_name.py", line 1, in <module>
    for x in range(0.2,8,2):
TypeError: 'float' object cannot be interpreted as an integer
```

但可以通过对前面的代码进行微小修改来实现浮点数增量。

```python
for x in range(0,8,2):
    # 使用整数 0 代替浮点数 0.2
    print(x + 0.2)  # 加上 0.2
```

```
>>> 
0.2
2.2
4.2
6.2
```

# 获取 amino_acid.csv 文件的选定行

此示例基于第 1.10 节中的数据 `'amino_acids.csv'`：

```python
n = input ("Number of rows: ")   # 返回行数
n = float(n); n = int(n)    # 将浮点数转换为整数
for x in range(n):
    import csv     # 来自第 1.10 节
    with open('amino_acids.csv') as file:
        reader = csv.reader(file)
        rows = list(reader)
        print(rows[x])
```

```
>>> 
Number of rows: 6.5  # 注意：故意输入小数
['No', 'Name', 'Rf ', 'Molar mass', 'Symbol', 'Letter', 'Formula', 'Structure']
['1', 'Alanine', '0.3', '89.09', 'Ala', 'A', 'C3H7NO2', 'CH3-CH(NH2)-COOH']
['2', 'Arginine', '0.16', '174.2', 'Arg', 'R', 'C6H14N4O2', 'HN=C(NH2)-NH-(CH2)3-CH(NH2)-COOH']
['3', 'Asparagine', '0.21', '132.12', 'Asn', 'N', 'C4H8N2O3', 'H2N-CO-CH2-CH(NH2)-COOH']
['4', 'Aspartic Acid', '0.24', '133.1', 'Asp', 'D', 'C4H7NO4', 'HOOC-CH2-CH(NH2)-COOH']
['5', 'Cysteine', '0.37', '121.16', 'Cys', 'C', 'C3H7NO2S', 'HS-CH2-CH(NH2)-COOH']
```

打印了 `'amino_acids.csv'` 的前 6 行。需要注意的是，输入的浮点数值 6.5 被转换为整数 6。这种循环组合在第 1.5 节（从分子式计算元素的原子质量百分比）的程序中用于字典。




# timer() 函数

为实现倒计时功能（以秒、分钟或小时为单位），特别是在模拟反应速率或模拟电池电极材料在充放电反应过程中的性能时，会使用 `timer()` 函数。以下程序将讨论带有倒计时功能的 `timer()` 基础函数。

```python
import time     # importing time function

for x in range(3):    # 3 counts using for loop
    time.sleep(20)     # wait for 20 seconds to process
    print(x+1)    # 3 counts in 1 min. duration
```

```
>>> 
1
2
3
```

```python
# timer function with for and if statements
n = 0
list1 = ["CH4", "C2H6", "C3H8", "C4H10", "C5H12","C6H14"]
import time     # importing time function
for y in list1:
    time.sleep(2)    # wait for 2 s to process and to print
    if n < 3:        # 3 counts using, if condition (3 values only)
        print(n+1, y) # if condition to break >3
        n = n + 1
    else:
        break
print("First ", n, "alkanes printed.")
```

```
>>> 
1 CH4
2 C2H6
3 C3H8
First  3 alkanes printed.
```

# 记录浓度随时间的变化（反应速率）

以下程序演示了如何记录产物浓度随时间的变化，以确定反应的速率常数。

```python
t = input ("Enter time interval, s: ")
t = float(t); t = int(t)
n = input ("Enter number of measurements: ")
n = float(n); n = int(n)
timing = 0
interval = []
concentration = []      # values stored in a list
import time     # importing time function
for x in range(n):    # n counts using for loop
    time.sleep(t)      # wait for t seconds to process
    conc = input("Enter concentration: ")
    conc = float(conc)
    timing = t + timing
    interval.append(timing)
    concentration.append(conc)   # adding to list
print (interval, concentration)    # returns the list
```

```
>>> 
Enter time interval, s: 3
Enter number of measurements: 4
Enter concentration: 0.11
Enter concentration: 0.13
Enter concentration: 0.14
Enter concentration: 0.21
[3, 6, 9, 12] [0.11, 0.13, 0.14, 0.21]
```

# 递归

递归是代码中预定义的一种函数，它调用自身而非调用其他函数，并执行所指示的代码。通过递归函数，复杂的代码可以被分解为更简单的子代码。但对于更复杂的递归函数，可能会出现性能滞后和内存使用增加的情况。

使用递归计算阶乘的代码如下：

需要注意的是，`def fact1(x)` 函数不会再次被其他函数调用。

**递归返回阶乘：**

```python
def fact1(x):
    if x == 1:
        return 1
    elif x == 0:
        return 1
    else:
        return (x * fact1(x-1))

int1 = input("Enter an integer:  ")
int1 = float (int1)    # converting to float
int1 = int(int1)    # converting to integer
int1 = abs(int1)   # converting to positive integer
print("Factorial of", int1, "=", fact1(int1))
```

```
>>> 
Enter an integer:  –5.7   # entered negative float
Factorial of 5 = 120  # –5.7 converted to 5
```

然而，使用 `math` 模块可以轻松返回阶乘，例如 `math.factorial(int).`

```python
import math
int1 = input("Enter an integer:  ") # int1 is chosen since int is a keyword
int1 = float (int1)     # converting to float
int1 = int(int1)     # converting to integer
int1 = abs(int1)    # converting to positive integer
print("Factorial of", int1, "=", math.factorial(int1))
```

```
>>> 
Enter an integer:  -5.7
Factorial of 5 = 120
```

# 预测 NMR 谱图中的自旋-自旋耦合

在 NMR 谱图中观察到的多重峰的相对峰强度，是由一个核与 'N' 个自旋为 ½ 的等价核发生自旋-自旋耦合引起的，可以使用帕斯卡三角形来确定。以下程序演示了基于相邻 'N' 个自旋为 ½ 的等价核，在 NMR 谱图中观察到的峰的数量及其相对强度。

```python
def pascal(n):
    if n == 1:
        return [1]
    else:
        line = [1]
        previous_line = pascal(n-1)
        for i in range(len(previous_line)-1):
            line.append(previous_line[i] + previous_line[i+1])
        line += [1]
        return line

N = int(input("Enter number of equivalent nuclei (N): "))
N = N+1
print(pascal(N))
print("Number of peaks observed :", len(pascal(N)))
```

```
>>> 
Enter number of equivalent nuclei (N): 5
[1, 5, 10, 10, 5, 1]
Number of peaks observed : 6
```

虽然由自旋-自旋耦合产生的峰多重性可以通过 `2NI+1` 快速确定（其中 'N' 是核的数量，'I' 是自旋值），但前面的程序演示了递归的用法。

# Lambda 函数

`lambda` 函数是一个匿名函数，可以有任意数量的参数/命令，但只能有一个表达式。与多行代码块相比，它具有相对更好的性能。它使用关键字 `lambda` 而不是 `def` 关键字，语法为：`lambda arguments: expression.`

```python
list1 = [13,16, 9,2,11,3,4,5,6, 7, 1]
y = list (x for x in list1 if x % 2 != 0)
print(y)
y.sort()  # sorting
print(y)
```

```
>>> 
[13, 9, 11, 3, 5, 7, 1]
[1, 3, 5, 7, 9, 11, 13]
```

**lambda 与 map 函数结合：**

```python
# Combining two lists
list1 = [1.0, 2.0, 3.0]; list2 = [-3.0, 8.0, -4.0]
print(list(map(lambda x, y: [x , y], list1, list2)))
```

```
>>> 
[[1.0, -3.0], [2.0, 8.0], [3.0, -4.0]]
```

# 结论

本章概述了部署、获取和分析动力学或热力学参数所需的基本内置函数，如字典、列表和循环，并附有示例说明。通过示例解释了数学模块中用于实时科学计算的重要组件。还简要介绍了使用递归和 lambda 函数计算光谱数据的方法。

# 加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 2 章

# 使用 NumPy 进行化学计算

# 引言

本节从化学家的角度，涵盖了用于数值分析和数组函数的基本 NumPy 函数。它包括用于计算熵、分配系数和苯酚缔合因子的数值 Python 关键函数。还讨论了通过基于矩阵的行阶梯形式配平化学方程式、预测平衡反应浓度、用于甘油粘度的拉格朗日和多项式插值，以及从 .csv 文件中获取氨基酸数据的算法和其他数值分析的重要工具。

# 结构

*   为什么使用 NumPy

*   数组的维度

*   数组的索引

*   数组的形状

*   重塑数组

*   数组的切片

*   迭代数组

*   铍化合物的熵计算

*   连接数组

*   `np.stack()` 函数与轴 0 和 1

*   沿行、列和高度堆叠数组

*   数组的转置

*   苯酚的分配系数

*   苯酚在 H2O 和 CHCl3 中的缔合因子

*   NumPy 中的重要函数

*   通过矩阵行阶梯形式配平方程式

*   求解线性方程组

*   平衡反应与二次方程

*   三阶多项式方程的系数

*   未知变量的插值

*   读写 .csv 文件

*   拉格朗日插值 – 甘油的粘度

# 为什么使用 NumPy



NumPy 是 Numerical Python 的缩写，用于处理高维数组，并内置了线性代数、矩阵、傅里叶变换等领域的众多函数。与列表相比，它在处理数组数据时具有更好的性能。与列表不同，在 NumPy 中，数组将存储在内存中的一个连续位置，因此在数据处理方面的效率和性能优于传统列表。在数据量相对较小的情况下，特别是对于基本计算，NumPy 比 Pandas 更高效。NumPy 通过 `np` 别名导入，即 `import numpy as np`。

# 数组中的维度

NumPy 可以创建多维数组。以下示例说明了 0 维（或标量）、1 维、2 维和 3 维数组的创建。`dtype` 函数用于指定字符串、浮点数、整数或复数值。数组的维度值可以通过 `.ndim` 命令获知。

```python
import numpy as np

zero_d = np.array(0)
print("\n",zero_d)
print("\n Zero Dim.: ", zero_d.ndim)

one_d = np.array([0, 1])
print("\n",one_d)
print("\n One Dim.: ", one_d.ndim)

two_d = np.array([[0, 1], [2, 3]] , dtype = float)
print("\n",two_d)  # Note: dtype is given as float
print("\n Two Dim.: ", two_d.ndim)

three_d = np.array([[[0, 1], [2, 3]], [[4, 5], [6,7]]])
print("\n",three_d)
print("\n Three Dim.: ",three_d.ndim)
```

```
0
Zero Dim.:  0
[0 1]
One Dim.:  1
[[0. 1.]
 [2. 3.]]
Two Dim.:  2
[[[0 1]
  [2 3]]
 [[4 5]
  [6 7]]]
Three Dim.:  3
```

# 数组的索引

与列表类似，NumPy 数组中第一个元素的索引是 0，第二个元素是 1，依此类推……负索引也是可用的。

```python
import numpy as np

sample = np.array([[(0,1), (2,3)], [(4,5), (6, 7)]], dtype = float)  
# dtype = float refers floating values
print(sample); print(sample.ndim); print(sample[1, 1, 0])
```

```
[[[0. 1.]
  [2. 3.]]
 [[4. 5.]
  [6. 7.]]]
3
6.0
```

```python
import numpy as np

sample = np.array(
[
[[0.1, 0.2, 0.3 ], [0.4, 0.5, 0.6 ],[0.7, 0.8, 0.9 ]],
[[1.0, 2.0, 3.0 ], [4.0, 5.0, 6.0],[7.0, 8.0, 9.0]],
[[10.0, 20.0, 30.0 ],[40.0, 50.0, 60.0 ],[70.0, 80.0, 90.0]]
])

print(sample); print ("Dimension: ", sample.ndim)
print (sample[0, 1, 0])
print (sample[2, 1, 1])
print (sample[1, 1, 0])
print (sample[1, 1, 1])
print (sample[2, 0, 1])
print (sample[2, 1, 2])
```

```
[[[ 0.1  0.2  0.3]
  [ 0.4  0.5  0.6]
  [ 0.7  0.8  0.9]]
 [[ 1.   2.   3. ]
  [ 4.   5.   6. ]
  [ 7.   8.   9. ]]
 [[10.  20.  30. ]
  [40.  50.  60. ]
  [70.  80.  90. ]]]
Dimension:  3
0.4
50.0
4.0
5.0
20.0
60.0
```

在此，对于 3 维数组的索引，第一个数字表示维度，即 0 表示第一维度，1 表示第二维度，2 表示第三维度。第二个数字表示该维度中的行，即 0 表示第一行，1 表示第二行，2 表示第三行。第三个数字表示该维度中的列，即 0 表示第一列，1 表示第二列，2 表示第三列。

**3 维数组：**

以下程序说明了 3 维数组的构成。

```python
import numpy as np

sample = np.array(
[
[[0.1, 0.2, 0.3 ],[0.4, 0.5, 0.6 ],[0.7, 0.8, 0.9 ]],
[[1.0, 2.0, 3.0 ],[4.0, 5.0, 6.0],[7.0, 8.0, 9.0]],
[[10.0, 20.0, 30.0 ],[40.0, 50.0, 60.0 ],[70.0, 80.0, 90.0]]
])

print(sample); print("Dimension: ", sample.ndim)
print("\n",sample[2, 1, 1])
print("\n",sample[2, 1])
print("\n",sample[2])
```

```
[[[ 0.1  0.2  0.3]
  [ 0.4  0.5  0.6]
  [ 0.7  0.8  0.9]]
 [[ 1.   2.   3. ]
  [ 4.   5.   6. ]
  [ 7.   8.   9. ]]
 [[10.  20.  30. ]
  [40.  50.  60. ]
  [70.  80.  90. ]]]
Dimension:  3
50.0
[40. 50. 60.]
[[10. 20. 30.]
 [40. 50. 60.]
 [70. 80. 90.]]
```

**2 维数组：**

以下程序说明了 2 维数组的构成：

```python
import numpy as np

sample = np.array(
[
[0.1, 0.2, 0.3 ],[0.4, 0.5, 0.6 ],[0.7, 0.8, 0.9],
[1.0, 2.0, 3.0 ],[4.0, 5.0, 6.0],[7.0, 8.0, 9.0]
])

print(sample); print("Dimension: ", sample.ndim)
print("\n",sample[0, 2])
print("\n",sample[2]);  print("\n",sample[5,2])
```

```
[[0.1 0.2 0.3]
 [0.4 0.5 0.6]
 [0.7 0.8 0.9]
 [1.  2.  3. ]
 [4.  5.  6. ]
 [7.  8.  9. ]]
Dimension:  2
0.3
[0.7 0.8 0.9]
9.0
```

# 负索引

与列表类似，也可以使用负索引，并且从最后一个元素开始。-1 表示最后一个元素。

```python
import numpy as np

sample = np.array(
[
[0.1, 0.2, 0.3 ],[0.4, 0.5, 0.6 ],[0.7, 0.8, 0.9],
[1.0, 2.0, 3.0 ],[4.0, 5.0, 6.0],[7.0, 8.0, 9.0]
])

print(sample); print("Dimension: ", sample.ndim)
print("\n",sample[0, -1]);print("\n",sample[2])
print("\n",sample[5,-3])
```

```
[[0.1 0.2 0.3]
 [0.4 0.5 0.6]
 [0.7 0.8 0.9]
 [1.  2.  3. ]
 [4.  5.  6. ]
 [7.  8.  9. ]]
Dimension:  2
0.3
[0.7 0.8 0.9]
7.0
```

# 数组的形状

数组的形状可以通过 `array_name.shape` 返回。

*图 2.1* 展示了三种数组维度类型：

![](img/Figure-2.1.jpg)

**图 2.1：** 数组的形状

```python
import numpy as np

sample = np.array(
[
[[0.1, 0.2, 0.3 ],[0.4, 0.5, 0.6 ],[0.7, 0.8, 0.9 ]],
[[1.0, 2.0, 3.0 ],[4.0, 5.0, 6.0],[7.0, 8.0, 9.0]],
[[10.0, 20.0, 30.0 ],[40.0, 50.0, 60.0 ],[70.0, 80.0, 90.0]]
])

print(sample); print("\nShape: ", sample.shape)
```

```
[[[ 0.1  0.2  0.3]
  [ 0.4  0.5  0.6]
  [ 0.7  0.8  0.9]]
 [[ 1.   2.   3. ]
  [ 4.   5.   6. ]
  [ 7.   8.   9. ]]
 [[10.  20.  30. ]
  [40.  50.  60. ]
  [70.  80.  90. ]]]
Shape:  (3, 3, 3)
```

```python
import numpy as np

sample = np.array ([
[0.1, 0.2, 0.3 ], [0.4, 0.5, 0.6 ], [0.7, 0.8, 0.9],
[1.0, 2.0, 3.0 ], [4.0, 5.0, 6.0], [7.0, 8.0, 9.0],
])

print(sample); print("\nShape: ", sample.shape)
```

```
[[0.1 0.2 0.3]
 [0.4 0.5 0.6]
 [0.7 0.8 0.9]
 [1.  2.  3. ]
 [4.  5.  6. ]
 [7.  8.  9. ]]
Shape:  (6, 3)
```

# 重塑数组

数组可以通过函数 `name.reshape()` 进行重塑。

```python
import numpy as np

sample = np.array(([1, 2, 3, 4], [5, 6, 7, 8]))
print(sample)

sample1 = sample.reshape(4, 2); print("\n",sample1)
```

```
[[1 2 3 4]
 [5 6 7 8]]

[[1 2]
 [3 4]
 [5 6]
 [7 8]]
```

但是，不正确的重塑维度会返回错误。

以下示例演示了由于重塑维度值不正确而导致的错误。

```python
import numpy as np;

sample = np.array([1, 2, 3, 4, 5, 6, 7, 8])
sample1 = sample.reshape(3, 3); print(sample1)
```

```
Traceback (most recent call last):
  File "C:\Users\…\file_name.py", line 3, in <module>
    sample1 = sample.reshape(3, 3); print(sample1)
ValueError: cannot reshape array of size 8 into shape (3,3)
```

因为 8 个元素无法放入 3 × 3 的数组中。

# 数组的切片

数组可以根据其索引值进行切片或分离。

```python
import numpy as np

sample = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9])
sample1 = sample.reshape(3, 3)
print(sample1)

print("\nSliced values with [1:]")
print(sample1[1:])

print("\nSliced values with [0:1]")
print(sample1[0:1])

print("\nSliced values with [1:2:2]")
print(sample1[1:2:2])
```

```
[[1 2 3]
 [4 5 6]
 [7 8 9]]

Sliced values with [1:]
[[4 5 6]
 [7 8 9]]

Sliced values with [0:1]
[[1 2 3]]

Sliced values with [1:2:2]
[[4 5 6]]
```

# 遍历数组

可以通过 for 循环遍历数组以获取元素。它基于维度或索引值，用于分析矩阵中的指定元素。

```python
import numpy as np

sample = np.array([
[[0.1, 0.2]],
[[1.0, 2.0]],
[[10.0, 20.0]]
])

print(sample);  print("Dimension: ",  sample.ndim)
print("\n")
```




`for x in sample: # 迭代`

`for y in x:`

`for z in y:`

`print(z)`

`>>>`

`[[[ 0.1  0.2]]`

`[[ 1.   2\.` `]]`

`[[10.  20\.` `]]]`

`维度:  3`

`0.1`

`0.2`

`1.0`

`2.0`

`10.0`

`20.0`

# 铍化合物的熵计算

以下程序演示了铍化合物基本热力学参数的计算。

## 标准温度 T 下的熵变 dS 为：dS = (dH – dG)/T

dG 是自由能变化，dH 是焓变。

标准温度 T = 298 K

G 和 H 的单位为 kJ/mol，S 的单位为 kJ/mol·K。

## 根据 dG 和 dH 估算 dS 的算法

将 dH 和 dG 的值分离为浮点数。

将每个化合物的 dH 和 dG 组合成一个列表。

根据 dH 和 dG 的索引计算 dS。

```python
import numpy as np
sample = np.array([
    ["Name", "Formula","Enthalpy", "Free energy"],
    ["Beryllium chloride","BeCl2", -490.4, 445.6],
    ["Beryllium fluoride","BeF2", -1026.8, -979.4],
    ["Beryllium oxide","BeO", -609.4, -580.1],
    ["Beryllium sulfate","BeSO4", -1205.2, -1093.8]
])
print(sample); print("\t");
print("Dimension: ",  sample.ndim)
t = []; y1 = []; z1 = []  # 创建独立的列表
for x in sample:
    try:
        y = float(x[2]) # 获取 dH 值，索引为 2
        y1.append(y)    # 创建一个列表
        z = float(x[3]) # 获取 dG 值，索引为 3
        z1.append(z)
        t.append(x[1])
    except:  # 避免字符串转浮点数时出错
        next    # 跳过字符串值，如 "Name"
print("\n")
print("从给定数据中获取的 dH 和 dG 值")
a = list(map(lambda y1, z1: [y1 , z1], y1, z1))
# 形成一个单一列表
print(a)
print("\n")
print("各元素的 dH 和 dG 列表")
for x in a:
    print(x)   # 缩进空格
print("\n")
print("各元素的 dS")
n = 0
for x in a:
    print(t[n], ": ",round((x[0]-x[1])/298,3))
    n = n+1   # 此演示基于二维数组。
```

```
>>> [['Name' 'Formula' 'Enthalpy' 'Free energy']
['Beryllium chloride' 'BeCl2' '-490.4' '445.6']
['Beryllium fluoride' 'BeF2' '-1026.8' '-979.4']
['Beryllium oxide' 'BeO' '-609.4' '-580.1']
['Beryllium sulfate' 'BeSO4' '-1205.2' '-1093.8']]
维度:  2
从给定数据中获取的 dH 和 dG 值
[[-490.4, 445.6], [-1026.8, -979.4], [-609.4, -580.1], [-1205.2, -1093.8]]
各元素的 dH 和 dG 列表
[-490.4, 445.6]
[-1026.8, -979.4]
[-609.4, -580.1]
[-1205.2, -1093.8]
各元素的 dS
BeCl2 :  -3.141
BeF2 :  -0.159
BeO :  -0.098
BeSO4 :  -0.374
```

# 数组的连接

两个或多个数组可以连接在一起，以根据其索引获取元素集合。有许多函数可用于沿行或沿列连接。这里介绍几种连接方法。

## 连接一维数组

以下代码演示了基于列表维度的连接：

```python
import numpy as np
sample1 = np.array(["Beryllium chloride", "Beryllium fluoride", "Beryllium oxide",
                    "Beryllium sulfate"])
print(sample1)
print("Dimension: ",  sample1.ndim)
sample2 = np.array(["BeCl2","BeF2", "BeO","BeSO4"])
print(sample2)
print("Dimension: ",  sample2.ndim)
print("\n")
sample3 = np.concatenate(([sample1],[sample2]), axis=0)
print(sample3)
print("Dimension: ",  sample3.ndim)
print("\n")
```

```
>>> ['Beryllium chloride' 'Beryllium fluoride' 'Beryllium oxide' 'Beryllium sulfate']
维度:  1
['BeCl2' 'BeF2' 'BeO' 'BeSO4']
维度:  1
[['Beryllium chloride' 'Beryllium fluoride' 'Beryllium oxide' 'Beryllium sulfate']
 ['BeCl2' 'BeF2' 'BeO' 'BeSO4']]
维度:  2
```

## 基于轴值进行连接

以下程序演示了基于列表轴值的连接，默认轴值为零。

```python
import numpy as np
sample1 = np.array(["Beryllium chloride""Beryllium fluoride", "Beryllium oxide",
                    "Beryllium sulfate"])
sample2 = np.array(["BeCl2","BeF2", "BeO","BeSO4"])
sample3 = np.concatenate(([sample1],[sample2]), axis=1)
print(sample3)
print ("Dimension: ", sample3.ndim)
```

```
>>> [['Beryllium chloride' 'Beryllium fluoride' 'Beryllium oxide' 'Beryllium sulfate' 'BeCl2' 'BeF2' 'BeO' 'BeSO4']]
维度:  2
```

## `np.stack()` 函数，轴为 0 和 1

通过改变轴值，可以重新排列给定数组中的元素。

语法：`np.vstack((arrays) axis value)`

```python
import numpy as np
sample1 = np.array(["Beryllium chloride", "Beryllium fluoride", "Beryllium oxide",
                    "Beryllium sulfate"])
sample2 = np.array(["BeCl2","BeF2", "BeO","BeSO4"])
sample3 = np.stack((sample1, sample2), axis=0) # axis = 0
print(sample3)
print("Dimension: ",  sample3.ndim)
print("\n")
sample3 = np.stack((sample1, sample2), axis=1) # axis = 1
print(sample3)
print("Dimension: ",  sample3.ndim)
```

```
>>> [['Beryllium chloride' 'Beryllium fluoride' 'Beryllium oxide'
  'Beryllium sulfate']
 ['BeCl2' 'BeF2' 'BeO' 'BeSO4']]
维度:  2
[['Beryllium chloride' 'BeCl2']
 ['Beryllium fluoride' 'BeF2']
 ['Beryllium oxide' 'BeO']
 ['Beryllium sulfate' 'BeSO4']]
维度:  2  # 此语法基于 axis = 1，对于重新排列很有用。
```

## 沿行、列和高度堆叠数组

语法：`np.hstack()`

```python
import numpy as np
sample1 = np.array(["Beryllium chloride", "Beryllium fluoride", "Beryllium oxide",
                    "Beryllium sulfate"])
sample2 = np.array(["BeCl2","BeF2", "BeO","BeSO4"])
sample3 = np.hstack((sample1, sample2))
print("\n",sample3)
print("\nDimension: ",  sample3.ndim)
```

```
>>> ['Beryllium chloride' 'Beryllium fluoride' 'Beryllium oxide' 'Beryllium sulfate' 'BeCl2' 'BeF2' 'BeO' 'BeSO4']
维度:  1
```

以下程序展示了沿列和高度堆叠数组

使用 `np.vstack()` 沿列堆叠数组

```python
import numpy as np
sample1 = np.array(["Beryllium chloride","Beryllium fluoride", "Beryllium oxide", "Beryllium sulfate"])
sample2 = np.array(["BeCl2","BeF2", "BeO","BeSO4"])
sample3 = np.vstack((sample1, sample2))
print(sample3)
print("Dimension: ",  sample3.ndim)
```

```
>>> [['Beryllium chloride' 'Beryllium fluoride' 'Beryllium oxide' 'Beryllium sulfate']
 ['BeCl2' 'BeF2' 'BeO' 'BeSO4']]
维度:  2
```

使用 `np.dstack()` 沿高度堆叠数组

语法：`np.dstack()`

```python
import numpy as np
sample1 = np.array(["Beryllium chloride","Beryllium fluoride", "Beryllium oxide",
                    "Beryllium sulfate"])
sample2 = np.array(["BeCl2","BeF2", "BeO","BeSO4"])
sample3 = np.dstack((sample1, sample2))
print(sample3)
print("Dimension: ",  sample3.ndim)
```

```
>>> [[['Beryllium chloride' 'BeCl2']
  ['Beryllium fluoride' 'BeF2']
  ['Beryllium oxide' 'BeO']
  ['Beryllium sulfate' 'BeSO4']]]
维度:  3
```

# 数组的转置

数组（1）中行和列的数据通过函数 `np.transpose()` 转置为一个新数组（2），形式为：`array 2 = np.transpose(array 1)` 或 `array 2 = array1.T`

```python
import numpy as np
sample = np.array((["BeCl2","BeF2"], ["BeO","BeSO4"]))
sample1 = np.transpose(sample)
print(sample)
print("sample 的维度: ",  sample.ndim)
print("\n", sample1)
print("sample1 的维度: ",  sample1.ndim)
```

```
>>> [['BeCl2' 'BeF2']
 ['BeO' 'BeSO4']]
sample 的维度:  2
[['BeCl2' 'BeO']
 ['BeF2' 'BeSO4']]
sample1 的维度:  2
```

# 苯酚的分配系数

关于测定苯酚在 H[2]O 和 CHCl[3] 之间分配系数的实验结果见 表 2.1。不同浓度下 H[2]O 和 CHCl[3] 中苯酚的浓度已制表，该结果已保存为 csv 文件 `part_coeff.csv` 以供参考：

| **实验编号** | **1** | **2** | **3** | **4** |





| H[2]O | 0.094 | 0.162 | 0.255 | 0.436 |
| CHCl[3] | 0.254 | 0.753 | 1.872 | 5.462 |

**表 2.1：** 苯酚在 H[2]O 和 CHCl[3] 中的浓度

要确定苯酚的分配系数，应取苯酚在 H[2]O 和 CHCl[3] 中的浓度比值。通过获取此 `.csv` 文件，这些数据将以表格形式打印出来。为了确定浓度之间的比值，需要对获取的数据进行转置。

```python
import csv
import numpy as np

with open('part_coeff.csv') as file:
    reader = csv.reader(file)
    rows = list(reader)
    print(rows)
    print("")
    a = np.transpose(rows) # rows & columns transposed
    print(a)
```

```
>>> [['Expt. #', '1', '2', '3', '4'], ['H2O', '0.094', '0.162', '0.255', '0.436'], ['CHCl3', '0.254', '0.753', '1.872', '5.462']]
[['Expt. #' 'H2O' 'CHCl3']
 ['1' '0.094' '0.254']
 ['2' '0.162' '0.753']
 ['3' '0.255' '1.872']
 ['4' '0.436' '5.462']]
```

## 苯酚在 H[2]O 和 CHCl[3] 中的缔合因子

基于前面的程序，苯酚在 H[2]O (`C[1]`) 和 CHCl[3] (`C[2]`) 中的浓度比值估算如下：

若 `[C[1] / C[2]]` = 常数   （无缔合）

若 `[√C[1] / C[2]]` = 常数  （在 H[2]O 中缔合）

若 `[C[1] / √C[2]]` = 常数  （在 CHCl[3] 中缔合）

要从显示的数据中获取苯酚在 H[2]O 和 CHCl[3] 中的浓度，必须给出适当的索引。

虽然这样的索引可以很容易地迭代，但在这个程序中，索引是手动输入的（仅针对 4 个数据）。但对于大量数据，这很费力，在这种情况下必须使用迭代。

```python
import csv
import numpy as np

with open('part_coeff.csv') as file:
    reader = csv.reader(file)
    rows = list(reader)
    a=np.transpose(rows)
    print(a)     # from previous program
    y = a.shape[0]
    z = a.shape[1]
    print(y)
    print(z)
    # Note: Try to iterate the following indices from y & z
    print(a[1, 1], a[1, 2])
    print(a[2, 1], a[2, 2])
    print(a[3, 1], a[3, 2])
    print(a[4, 1], a[4, 2])
```

```
>>> [['Expt. #' 'H2O' 'CHCl3']
 ['1' '0.094' '0.254']
 ['2' '0.162' '0.753']
 ['3' '0.255' '1.872']
 ['4' '0.436' '5.462']]
5
3
0.094 0.254
0.162 0.753
0.255 1.872
0.436 5.462
```

## 为确定缔合因子，取苯酚在 H[2]O (C[1]) 和 CHCl[3] (C[2]) 中浓度比值的平均值和标准差。

```python
import csv
import numpy as np
import math

with open('part_coeff.csv') as file:
    reader = csv.reader(file)
    rows = list(reader)
    a = np.transpose(rows)   # refer previous program
    k1 = round(float(a[1, 1])/ float(a[1, 2]),4)
    k2 = round(float(a[2, 1])/ float(a[2, 2]),4)
    k3 = round(float(a[3, 1])/ float(a[3, 2]),4)
    k4 = round(float(a[4, 1])/ float(a[4, 2]),4)
    list1 = list((k1, k2, k3, k4))
    print(list1)
    # Average and Standard deviation for the list.
    print("Average: ", round(np.average(list1),4))
    print("Standard Deviation: ", round(np.std(list1),4))
    k5 = round(math.sqrt(float(a[1, 1]))/ float(a[1, 2]),4)
    k6 = round(math.sqrt(float(a[2, 1]))/ float(a[2, 2]),4)
    k7 = round(math.sqrt(float(a[3, 1]))/ float(a[3, 2]),4)
    k8 = round(math.sqrt(float(a[4, 1]))/ float(a[4, 2]),4)
    list2 = list((k5, k6, k7, k8))
    print("\n",list2)
    print("Average: ", round(np.average(list2),4))
    print("Standard Deviation: ", round(np.std(list2),4))
    k9 = round(float(a[1, 1])/ math.sqrt(float(a[1, 2])),4)
    k10 = round(float(a[2, 1])/ math.sqrt(float(a[2, 2])),4)
    k11 = round(float(a[3, 1])/ math.sqrt(float(a[3, 2])),4)
    k12 = round(float(a[4, 1])/ math.sqrt(float(a[4, 2])),4)
    list3 = list((k9, k10, k11, k12))
    print("\n",list3)
    print("Average: ", round(np.average(list3),4))
    print("Standard Deviation: ", round(np.std(list3),4))
```

```
>>> [0.3701, 0.2151, 0.1362, 0.0798]
Average:  0.2003
Standard Deviation:  0.1092
[1.2071, 0.5345, 0.2698, 0.1209]
Average:  0.5331
Standard Deviation:  0.4164
[0.1865, 0.1867, 0.1864, 0.1866]
Average:  0.1866
Standard Deviation:  0.0001
```

估算的标准差对于 `[C[1] / √C[2]]` 非常低，且缔合因子为 2。因此，苯酚在氯仿中以双分子 (2) 形式存在。

为简单起见，未包含用于迭代索引以获取不同实验中苯酚在 H[2]O 和 CHCl[3] 中浓度的算法。但实现迭代以从数组的长度和形状自动获取索引值更容易，特别是对于较大的数据。

## NumPy 中的重要函数

以下概述了用于化学数据分析的 NumPy 选择性函数：

`a = np.array1;  b = np.array2`

加法  `a+b`  或  `np.add(b, a)`

减法   `a–b`  或  `np.subtract(b,a)`

除法   `a/b`  或  `np.divide(b,a)`

乘法  `a*b`  或 `np.multiply(b,a)`

指数运算 `np.exp(array)`

平方根 `np.sqrt(array)`

以 10 为底的对数      `np.log10(a)`

自然对数      `np.log(a)`

正弦      `np.sin(array)` # 余弦和正切也类似

绝对值      `abs(array)`  # 用于绝对值

**比较运算符：** 数组可以使用比较运算符进行比较。

```python
import numpy as np

a = np.array([(2,10,100)], dtype = float)
b = np.array([(16,16,16)], dtype = float)
print (a == b)
print (a > b)
print (a < b)
```

```
>>> [[False False False]]
[[False False  True]]
[[ True True False]]
```

**平均值：** 可以通过 `array.mean(axis value)` 返回数组在特定轴上的平均值。

```python
import numpy as np

a = np.array([(1,2),(3,4),(5,6),(7,8)], dtype = float)
print (a.mean(axis = 0)); print(a.mean(axis=1))
```

```
>>> [4. 5.]
[1.5 3.5 5.5 7.5]
```

**最小值和最大值：** 可以通过 `array.min` 和 `array.max` 返回数组的最小值和最大值。

```python
import numpy as np

a = np.array([(1,2), (3,4), (5,6), (7,8)], dtype = float)
print (a.min(axis = 0)); print (a.max(axis = 1)) # along axes 1
```

```
>>> [1. 2.]
[2. 4. 6. 8.]
```

**标准差：** 统计函数标准差可以通过 `np.std(array)` 返回。

```python
import numpy as np

a = np.array([(1,2),(3,4),(5,6),(7,8)], dtype = float)
print (a.ndim); print (np.std(a))
```

```
>>> 2
2.29128784747792
```

**分割数组：** 使用 `np.split()` 可以分割数组。

```python
import numpy as np

a = np.array([(1,2),(3,4),(5,6),(7,8)], dtype = float)
print(a); b = np.split(a,2); print(b)
```

```
>>> [[1. 2.]
 [3. 4.]
 [5. 6.]
 [7. 8.]]
[array([[1., 2.],[3., 4.]]),
 array([[5., 6.],[7., 8.]])]
```

前面的程序如所述将数组分成 2 份，但如果给定 3，由于分布不均会抛出错误，而如果给定 4 则会分割。

```python
import numpy as np

a = np.array([(1,2),(3,4),(5,6),(7,8)], dtype = float)
print(a); b = np.split(a,3); print(b)
```

```
>>> [[1. 2.]
 [3. 4.]
 [5. 6.]
 [7. 8.]]
Traceback (most recent call last):
  File "C:\Users\… file_name.py", line 3, in <module>
    print(a); b = np.split(a,3); print(b)
  File "<__array_function__ internals>", line 180, in split
  File "C:\Users\…\AppData\Local\Programs\Python\Python310\lib\site-packages\numpy\lib\shape_base.py", line 872, in split
    raise ValueError(
ValueError: array split does not result in an equal division
```

```python
import numpy as np

a = np.array([(1,2),(3,4),(5,6),(7,8)], dtype = float)
print(a); b = np.split(a,4); print(b)
```

```
>>> [[1. 2.]
 [3. 4.]
 [5. 6.]
 [7. 8.]]
[array([[1., 2.]]), array([[3., 4.]]), array([[5., 6.]]), array([[7., 8.]])]
```

**获取等间距数组：** 使用 `np.arange()` 函数创建等间距数组。

```python
import numpy as np

print(np.arange(2, 21, 3)) # from 2 with a space of 3 to 20
```

```
>>> [ 2  5  8 11 14 17 20]
```




**删除数组元素**：使用 `np.delete()` 函数，可以通过索引值删除特定元素。

```python
import numpy as np

a = np.array([(1,2), (3,4), (5,6), (7,8)], dtype = float)

print (np.delete(a, 1, axis = 0))   # delete index 1
```

```
[[1. 2.]
 [5. 6.]
 [7. 8.]]
```

**追加到数组**：使用 `np.append()` 函数可以向数组中添加元素。

```python
import numpy as np

a = np.array([(1,2),(3,4),(5,6)], dtype = float)

print(a); b = np.append(a,[(10,11)]); print(b)
```

```
[[1. 2.]
 [3. 4.]
 [5. 6.]]
[ 1.  2.  3.  4.  5.  6. 10. 11.]
```

使用 `np.insert()` 函数可以在特定索引处插入新元素。

```python
import numpy as np

a = np.array([(1,2),(3,4),(5,6)], dtype = float)

print(a); b = np.insert(a,1,(10,11)); print(b) # at index  = 1
```

```
[[1. 2.]
 [3. 4.]
 [5. 6.]]
[ 1. 10. 11.  2.  3.  4.  5.  6.]
```

`array.tolist()`

函数 `array.tolist()` 将数组转换为列表。

```python
import numpy as np

a = np.array([[(1,2),(3,4)],[(5,6),(7,8)]], dtype = float)

print(a); b = a.tolist(); print("\n",b)
```

```
[[[1. 2.]
  [3. 4.]]
 [[5. 6.]
  [7. 8.]]]
[[[1.0, 2.0], [3.0, 4.0]], [[5.0, 6.0], [7.0, 8.0]]]
```

**将二维、三维数组展平为一维**：使用函数 `array.flatten` 可以返回一个一维列表。

```python
import numpy as np

a = np.array([[(1,2),(3,4)],[(5,6),(7,8)]], dtype = float)

print(a)
print(a.ndim)
b = a.flatten()
print(b)
print(b.ndim)
```

```
[[[1. 2.]
  [3. 4.]]
 [[5. 6.]
  [7. 8.]]]
3
[1. 2. 3. 4. 5. 6. 7. 8.]
1
```

**通过索引修改元素**：可以根据索引值轻松修改数组元素。

```python
import numpy as np

a = np.array([(1,2), (3,4), (5,6), (7,8)], dtype = float)

print(a); a[0] = 27, 58;  print("\n",a)  # at index 0
```

```
[[1. 2.]
 [3. 4.]
 [5. 6.]
 [7. 8.]]
[[27. 58.]
 [ 3.  4.]
 [ 5.  6.]
 [ 7.  8.]]
```

**使用特定值对数组进行算术运算：**

```python
import numpy as np

a = np.array([(1,2), (3,4), (5,6), (7,8)], dtype = float)

print(a); print("\n",np.multiply(a,(2,3)))  # multiplication
# np.divide()  for division;
# np.power()   for raising powers
# np.add()   for addition
# np.subtract()  for subtraction
```

```
[[1. 2.]
 [3. 4.]
 [5. 6.]
 [7. 8.]]
[[ 2.  6.]
 [ 6. 12.]
 [10. 18.]
 [14. 24.]]
```

```python
import numpy as np

a = np.array([(1,2),(3,4),(5,6),(7,8)], dtype = float)

print(a); print("\n",np.power(a,(3,2)))      # power function for arrays
```

```
[[1. 2.]
 [3. 4.]
 [5. 6.]
 [7. 8.]]
[[  1.   4.]
 [ 27.  16.]
 [125.  36.]
 [343.  64.]]
```

**累积求和：** 可以使用函数 `array.cumsum` 沿特定轴执行求和。

```python
import numpy as np

a = np.array([(1,2), (3,4), (5,6), (7,8)], dtype = float)

print(a.cumsum(axis = 0))
print(a.cumsum(axis = 1))
```

```
[[ 1.  2.]
 [ 4.  6.]
 [ 9. 12.]
 [16. 20.]]
[[ 1.  3.]
 [ 3.  7.]
 [ 5. 11.]
 [ 7. 15.]]
```

NumPy 拥有众多函数，在处理较少量数据时，比 Pandas 稍快且内存效率更高。因此，它可以用于简单的数据分析。

# 通过矩阵行阶梯形平衡方程

本节简要介绍 NumPy 中基于矩阵的计算，通过建立线性方程组并使用矩阵形式简化来平衡化学方程式。

本示例采用过量 O[2] 中噻吩的燃烧方程式。从噻吩未配平的原始燃烧方程式出发，建立线性方程组。根据 C、H、S 和 O 等元素，从线性方程组中形成矩阵。使用高斯-约旦消元法得到简化行阶梯形。噻吩 *(C[6]H[12]S)* 在过量 *O[2]* 中于密闭容器内燃烧的方程式如下：

*C[6]H[12]S + O[2]* → *H[2]CO[3] + SO[2]*

假设化学计量系数为：x[1]、x[2]、x[3] 和 x[4]。

*x[1] (C[6]H[12]S) + x[2] (O[2])* → *x[3] (H[2]CO[3]) + x[4] (SO[2])*

**矩阵表达式：** 根据元素为此原始方程式构建 4 × 4 矩阵。

元素顺序：1. C  2. H   3. O   4. S

![](img/c02eq-1.jpg)

各元素的线性方程为：

C: 6 x[1] = x[3]    或  6 x[1] – x[3] = 0

H: 12 x[1] = 2 x[3]    或  12 x[1] – 2 x[3] = 0

O: 2 x[2] = 3 x[3] + 2 x[4]   或  2 x[2] – 3 x[3] – 2 x[4] = 0

S: x[1] = x[4]    或  x[1] – x[4] = 0

因此，线性方程组为：

6 x[1] + 0 x[2] – x[3] – 0 x[4] = 0

12 x[1] + 0 x[2] – 2 x[3] – 0 x[4] = 0

0 x[1] + 2 x[2] – 3 x[3] – 2 x[4] = 0

x[1] + 0 x[2] – 0 x[3] – x[4] = 0

矩阵形式如下：

![](img/c02eq-2.jpg)

**步骤 I**：将第 I 行除以 6：R[1]/6

![](img/c02eq-3.jpg)

**步骤 II**：从第 II 行减去第 I 行乘以 12：R[2] = R[2] – 12 R[1]

![](img/c02eq-4.jpg)

**步骤 III**：从第 4 行减去第 I 行：R[4] = R[4] – R[1]

![](img/c02eq-5.jpg)

由于第 II 行第 II 列的元素（主元）等于 0，交换行。在主元下方的第 II 列中查找第一个非零元素。第一个非零元素位于第 III 行。

**步骤 IV**：交换第 II 行和第 III 行：

![](img/c02eq-6.jpg)

**步骤 V**：将第 II 行除以 2：R[2] = R[2]/2

![](img/c02eq-7.jpg)

由于第 III 行第 III 列的元素（主元）等于零，交换行。在主元下方的第 III 列中查找第一个非零元素。第一个非零元素位于第 IV 行。

**步骤 VI**：交换第 III 行和第 IV 行：

![](img/c02eq-8.jpg)

**步骤 VII**：将第 III 行乘以 6：R[3] = R[3]/6

![](img/c02eq-9.jpg)

**步骤 VIII**：将第 3 行乘以 1/6 加到第 I 行：R[1] = R[1] + R[3]/6

![](img/c02eq-10.jpg)

**步骤 IX**：将第 III 行乘以 3/2 加到第 II 行：R[2] = R[2] + (3R[3]/2)

![](img/c02eq-11.jpg)

由于第 IV 行第 IV 列的元素（主元）等于零，交换行。在主元下方的第 IV 列中查找第一个非零元素，但没有这样的元素。

因此，简化行阶梯形为：

![](img/c02eq-12.jpg)

现在将此解代入原始方程式：

*x[1] (C[6]H[12]S) + x[2] (O[2])* → *x[3] (H[2]CO[3]) + x[4] (SO[2])*

*x[1] = 1; x[2] = 10; x[3] = 6*

根据线性方程组，可以计算出 x[4]。

*2 x[2] – 3 x[3] = 2 x[4]     且     x[1] = x[4]*

因此，配平后的方程式为：C[6]H[12]S + 10 O[2] → 6 H[2]CO[3] + SO[2]

如前所述，此算法已使用 NumPy 实现，用于计算噻吩 (*C[6]H[12]S*) 完全燃烧的简化行阶梯形。

```python
import numpy as np

def re(M, v=0):
    a, b = M.shape
    x, y = 0, 0
    M1 = []
    while x < a and y < b:
        # Index of largest element in the remainder of column y
        k = np.argmax(np.abs(M[x:a, y])) + x
        p = np.abs(M[k, y])
        if p <= v:
            # The column is negligible, zero it out
            M[x:a, y] = 0.0
            y += 1
        else:
            M1.append(y)
            if x != k:
                # exchange x & y rows
                M[[x, k], y:b] = M[[k, x], y:b]
            # Divide row x by the element M[x, y]
            M[x, y:b] = M[x, y:b] / M[x, y]
            # Subtracting multiples of pivot row from all other rows
            for k in range(a):
                if k != x:
                    M[k, y:b] -= M[k, y] * M[x, y:b]
            x += 1
            y += 1
    return M, M1 # at the indent of while:

M = np.array([
    [6, 0, -1, 0],
    [12, 0, -2, 0],
    [0, 2, -3, -2],
    [1, 0, 0, -1]
], dtype=np.float_)

Mred, M1 = re(M)
print(Mred)
```

```
[[  1.   0.   0.  -1.]
 [  0.   1.   0. -10.]
 [  0.   0.   1.  -6.]
 [  0.   0.   0.   0.]]
```

# 求解线性方程组

诸如 ax + by = cz 的联立线性方程可以使用逆函数 `np.linalg.inv(array)` 求解。以下程序演示了如何使用逆函数求解联立线性方程组。



在两种不同温度 `T[1]` 和 `T[2]` 下，化合物的浓度变化（`dC`）是恒定的。它在 `T[1]` 和 `T[2]` 下符合以下线性方程：

在 `0.35 × 10³ K` 时，`dC[1] = (0.15 – m T[1])/0.25`

在 `0.15 × 10³ K` 时，`dC[2] = (1.1 – m T[2])/-0.1`

确定 `dC/dT`（`m`，斜率）以及在给定温度下的浓度变化 `dC`。

重新整理这些方程：

`m T[1] + 0.25 dC[1] = 0.15`

`m T[2] – 0.1 dC[2] = 1.1`

（或）

`0.35 m + 0.25 dC[1] = 0.15`

`0.15 m – 0.1 dC[2] = 1.1`

以矩阵形式表示这些方程为：

![](img/109.jpg)

从系数矩阵（`CoM`），![](img/109a.jpg) 和常数矩阵（`CM`），![](img/109b.jpg) 中，可以计算变量矩阵（`VM`），![](img/109c.jpg) 中的元素。

算法的简要概述如下：

**步骤 1**：求 `CoM` 的逆矩阵，记为 `CoM^(–1)`。

**步骤 2**：将两个矩阵与 `CoM^(–1)` 相乘。

`[CoM] [VM] [CoM^(–1)] = [CM] [CoM^(–1)]`

矩阵乘法不满足交换律。

```python
import numpy as np
CoM = np.array([[0.35, 0.25], [0.15,-0.1]])
CoMi = np.linalg.inv(CoM)
# 系数矩阵的逆
CM = np.array([[0.15, 1.1]])
VM = CoMi * CM
print(VM.round())
```

```
[[ 0.  4.]
 [ 0. -5.]]
```

因此，斜率 `dC/dT` 为 `4 mol.K^(–1)`，化合物在这两种温度下的浓度减少量为 `5 mol`。

# 平衡反应与二次方程

二次方程的形式为：

`ax² + bx + c = 0`，

其中 ‘a’、‘b’ 和 ‘c’ 是常数，且 `a ≠ 0`。

该二次方程的解表示为：

![](img/110.jpg)

这里 `b² – 4ac` 称为判别式。

如果 `b² – 4ac > 0`，则有两个解。

如果 `b² – 4ac = 0`，则有一个解。

如果 `b² – 4ac < 0`，则没有实数解。

使用二次公式，当 `y = 0` 时，如果系数 ‘a’、‘b’ 和 ‘c’ 已知，则可以求出 ‘x’ 的值。

通过将此二次方程应用于平衡反应，可以估算达到平衡后反应物和产物的摩尔数或平衡常数。

以下酯化反应的平衡常数为：

`CH[3]COOH + C[2]H[5]OH = CH[3]COOC[2]H[5] + H[2]O` `K = 4.0`。

如果 `CH[3]COOH` 和 `C[2]H[5]OH` 的初始浓度分别为 `1` 和 `8` 摩尔，估算平衡时 `CH[3]COOH`、`C[2]H[5]OH` 和 `CH[3]COOC[2]H[5]` 的组成。

根据给定的初始浓度，平衡浓度可以通过 表 2.2 中所示的以下关系建立：

| 浓度 摩尔 | `CH[3]COOH` | `C[2]H[5]OH` | `CH[3]COOC[2]H[5]` | `H[2]O` |
| :--- | :--- | :--- | :--- | :--- |
| 初始 | `a` | `b` | `0` | `0` |
| 平衡时 | `(a–x)` | `(b–x)` | `x` | `x` |

**表 2.2：** `CH[3]COOC[2]H[5]` 形成后的平衡浓度

基于此，平衡常数 `K` 表示为：

![](img/111.jpg)

`CH[3]COOH` 和 `C[2]H[5]OH` 的初始浓度分别为 `1` 和 `8` 摩尔，因此 ‘a’ 和 ‘b’ 分别为 `1` 和 `8` 摩尔。

![](img/111a.jpg)

转换为 `ax² + bx + c = 0` 的二次形式：

![](img/111b.jpg)

因此，平衡浓度 ‘x’ 可以取两个值 `0.967` 或 `11.03`。

但 `11.03` 摩尔的 ‘x’ 值在此上下文中非常高且不相关，因此 ‘x’ 的可能值为 `0.967`。

因此，在平衡时，

`[CH[3]COOC[2]H[5]] = x = 0.967 摩尔，`

`[CH[3]COOH] = (a – x) = (1 – x) = 0.033 摩尔，`

`[C[2]H[5]OH] = (b – x) = (8 – x) = 7.033 摩尔。`

使用函数 `np.roots([coefficients])` 或 `np.roots([a,b,c])`，可以计算 ‘x’。

```python
import numpy as np
coeff = []
n = 1
if n == 1:     # 基于用户输入的 a, b 和 c 的 3 个值
    coeff1 = input ("Enter a: ")
    coeff1 = float(coeff1)
    coeff.append(coeff1)
    n = n+1
if n == 2:
    coeff1 = input ("Enter b: ")
    coeff1 = float(coeff1)
    coeff.append(coeff1)
    n = n + 1
if n == 3:    # 嵌套循环
    coeff1 = input ("Enter c: ")
    coeff1= float(coeff1)
    coeff.append(coeff1)
print(coeff)    # 注意 print() 的缩进
roots = np.array([coeff])
print(np.roots(coeff))  # 返回 ‘x’ 值
```

```
Enter a: 3
Enter b: -36
Enter c: 32
[3.0, -36.0, 32.0]
[11.03322296  0.96677704]
```

# 三阶多项式方程的系数

三阶多项式方程的形式为：`y = ax³ + bx² + cx + d`，其中 ‘a’、‘b’、‘c’ 和 ‘d’ 是系数。其中 ‘x’ 值是已知变量，而 ‘y’ 值是未知变量。这个三阶多项式方程可以从可用的 ‘n’ 组 ‘x’ 和 ‘y’ 数据中推导出来，使用以下最小二乘拟合方程：

`a Σx⁵ + b Σx⁴ + c Σx³ + d Σx² = Σx²y` → 1

`a Σx⁴ + b Σx³ + c Σx² + d Σx = Σxy` → 2

`a Σx³ + b Σx² + c Σx + d n = Σy` → 3

平衡反应中反应物浓度（`y`，单位毫摩尔）随时间（`x`，单位小时）的变化在 表 2.3 中给出。将此数据拟合到三阶多项式方程中。

| **x (小时)** | 1 | 4 | 6 | 7 | 8 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **y (毫摩尔)** | 39.2 | 129.2 | 131.2 | 96.8 | 30.8 |

**表 2.3：** 反应物浓度随时间的变化

为了通过三阶（次）最小二乘拟合获得系数，使用 `numpy.polynomial` 和 `poly.Polynomial.fit` 函数。

```python
import numpy.polynomial as poly
import numpy as np
x = [1, 4, 6, 7, 8]     # 时间（小时）
y = [39.2, 129.2, 131.2, 96.8, 30.8]  # 浓度
c = poly.Polynomial.fit(x, y, deg = 3) # 阶数 = 3
c = c.convert().coef
print(np.flip(c)) # 翻转数组为 a, b, c, d
```

```
[-1.   5.2   25.  10. ]
```

因此，三阶拟合为：`y = –x³ + 5.2x² + 25x + 10`。

# 未知变量的插值

未知变量（`y`）对于已知变量（`x`）的插值可以通过多项式方程完成。由可用的 ‘x’ 和 ‘y’ 数据集形成的多项式方程可以是任意阶的，这取决于 ‘x’ 和 ‘y’ 数据集的数量。

以下示例演示了基于先前程序，在给定 ‘x’ 值下 ‘y’ 的插值。

平衡反应中反应物浓度（`y`，单位毫摩尔）随时间（`x`，单位小时）的变化在 表 2.4 中给出。将此数据拟合到三阶多项式方程中，并从中找出在 5^(th) 和 7.2 小时时的反应物浓度。

| **x (小时)** | 1 | 4 | 6 | 7 | 8 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **y (毫摩尔)** | 39.2 | 129.2 | 131.2 | 96.8 | 30.8 |

**表 2.4：** 平衡反应中反应物浓度随时间的变化

基于形成的数组，可以对给定的 ‘x’ 值执行插值。

```python
# 此程序演示了多项式拟合以及插值函数。
import numpy.polynomial as poly
import numpy as np
x = [1, 4, 6, 7, 8] # 时间（小时）
y = [39.2, 129.2, 131.2, 96.8, 30.8] # 浓度
c = poly.Polynomial.fit(x, y, deg = 3) # 阶数 = 3
print(c(5))     # 在小时 = 5 (x) 时插值
print(c(7.2))     # 在小时 = 7.2 (x) 时插值
c = c.convert().coef
print(np.flip(c))     # 翻转数组为 a, b, c, d
```

```
140.0
86.32000000000002
[-1.   5.2    25.  10. ]
```

三阶拟合为：`y = –x³ + 5.2x² + 25x + 10`。

如果 `x = 5`（小时），浓度为 `140` 毫摩尔。

如果 `x = 7.2`（小时），浓度为 `86.32` 毫摩尔。

# 读取和写入 .csv 文件

可以读取带有标题行的 `.csv` 文件，并将列中的数据排序到单个或多个数组中，可以包含或不包含字符串标题值。标题行通常是 `str` 格式，在数值分析期间应排除。

一个名为 ‘`sample.csv`’ 的 `示例 .csv` 文件用于这些说明，数据在 表 2.5 中列出。它包含一个标题行，字符串值为 ‘Temperature’ 和 ‘Enthalpy’。



| **温度** | **焓** |
| :--- | :--- |
| 20 | 124 |
| 25 | 129 |
| 30 | 131 |
| 35 | 145 |
| 40 | 182 |
| 45 | 185 |
| 50 | 198 |
| 55 | 215 |
| 60 | 218 |
| 65 | 220 |
| 70 | 221 |
| 75 | 238 |
| 80 | 268 |
| 85 | 280 |
| 90 | 289 |
| 95 | 293 |
| 100 | 300 |

**表 2.5：** 焓随温度的变化

将 `sample.csv` 数据读取为列表（不使用 NumPy）

```python
import csv

a = []
b = []

with open('sample.csv', 'r') as file:
    reader = csv.reader(file)
    for row in reader:
        try:     # to remove header file
            row[0] = float(row[0])
            row[1] = float(row[1])
            a.append(row[0])
            b.append(row[1])
        except:     # str data is skipped
            next

print(a); print("\n",a[1:5]); print("\n",b);  print("\n",b[1:5])
```

```
[20.0, 25.0, 30.0, 35.0, 40.0, 45.0, 50.0, 55.0, 60.0, 65.0, 70.0, 75.0, 80.0, 85.0, 90.0, 95.0, 100.0]
[25.0, 30.0, 35.0, 40.0]
[124.0, 129.0, 131.0, 145.0, 182.0, 185.0, 198.0, 215.0, 218.0, 220.0, 221.0, 238.0, 268.0, 280.0, 289.0, 293.0, 300.0]
[129.0, 131.0, 145.0, 182.0]
```

跳过表头值，获取为单个数组：

可以使用 `genfromtxt()` 函数跳过行或表头。

```python
from numpy import genfromtxt

data = genfromtxt('sample.csv', delimiter=',', skip_header = 1)  # skipping first row
print(data)
print("\n",data[2])     # index 2
```

```
[[ 20. 124.]
 [ 25. 129.]
 [ 30. 131.]
 [ 35. 145.]
 [ 40. 182.]
 [ 45. 185.]
 [ 50. 198.]
 [ 55. 215.]
 [ 60. 218.]
 [ 65. 220.]
 [ 70. 221.]
 [ 75. 238.]
 [ 80. 268.]
 [ 85. 280.]
 [ 90. 289.]
 [ 95. 293.]
 [100. 300.]]
[ 30. 131.]      # returns at index = 2
```

**跳过多行：**

```python
from numpy import genfromtxt

data = genfromtxt('sample.csv', delimiter=',', skip_header = 11)  # skipping 11 rows including header
print(data)
```

```
[[ 70. 221.]
 [ 75. 238.]
 [ 80. 268.]
 [ 85. 280.]
 [ 90. 289.]
 [ 95. 293.]
 [100. 300.]]
```

使用 `np.loadtxt()` 函数转换为 `str` 格式

使用 `np.loadtxt(data),` 可以将数据转换为 `str` 格式。

```python
import numpy as np

data = np.loadtxt("sample.csv", dtype = str)
print(data)
```

```
['Temperature,Enthalpy' '20,124' '25,129' '30,131' '35,145' '40,182' '45,185' '50,198' '55,215' '60,218' '65,220' '70,221' '75,238' '80,268' '85,280' '90,289' '95,293' '100,300']
```

如果表头行文件是 `str` 格式，并且使用了 `dtype = float` 命令，它会返回字符串到浮点数的转换错误。为了避免处理表头行，可以使用 `skiprows` 函数。

```python
import numpy as np

data = np.loadtxt("sample.csv", delimiter =",", dtype = float)
print(data)
```

```
Traceback (most recent call last):
  File "C:\Users\…\sample.py", line 2, in <module>
    data = np.loadtxt("sample.csv", delimiter=",", dtype=float)
  File "C:\Users\…\Python310\lib\site-packages\numpy\lib\npyio.py", line 1163, in loadtxt
    chunk.append(packer(convert_row(words)))
  File "C:\Users\…\Python310\lib\site-packages\numpy\lib\npyio.py", line 1142, in convert_row
    return [*map(_conv, vals)]
  File "C:\Users\…\Python310\lib\site-packages\numpy\lib\npyio.py", line 725, in _floatconv
    return float(x)  # The fastest path.
ValueError: could not convert string to float: 'Temperature'
```

此值错误是由于将表头值的 `str` 转换为 `float` 导致的。

以下程序使用 `skiprows = 1`，输出为无错误的 `float` 格式。

```python
import numpy as np

data = np.loadtxt ("sample.csv", delimiter=",", dtype = float, skiprows=1)  # float format with skipping row 1.
print(data)
```

```
[[ 20. 124.]
 [ 25. 129.]
 [ 30. 131.]
 [ 35. 145.]
 [ 40. 182.]
 [ 45. 185.]
 [ 50. 198.]
 [ 55. 215.]
 [ 60. 218.]
 [ 65. 220.]
 [ 70. 221.]
 [ 75. 238.]
 [ 80. 268.]
 [ 85. 280.]
 [ 90. 289.]
 [ 95. 293.]
 [100. 300.]]
```

**使用字符串表头作为字典键分隔列：**

可以参考其字符串形式的表头值，像字典的键值对一样，将每一列获取为单独的数组。

```python
import numpy as np
import csv

with open('sample.csv') as f:
    reader = csv.reader(f)
    columns = next(reader)
    colmap = dict(zip(columns, range(len(columns))))

arr = np.matrix(np.loadtxt('glycerol.csv', delimiter=",", dtype=float, skiprows=1))
x = (arr[:, colmap['Temperature']])  # header keys
y = (arr[:, colmap['Enthalpy']])    # separate columns

print(y)      # to fetch column 2, enthalpy data only
print("\nAt index = 7")
print(x [7])       # with specific index of 7
print(y [7])
```

```
[[622.]
 [509.]
 [423.]
 [353.]
 [296.]
 [248.]
 [201.]
 [163.]
 [134.]
 [113.]]
At index = 7
[[93.]]
[[163.]]
```

**将每一列打印为单独的列表：** 列表格式的数据易于处理。可以通过基于每行每列的索引来分隔每行的值来实现，并且使用 `np.array([list]),` 可以将其转换为数组以进行进一步的数据处理。

```python
from numpy import genfromtxt
import numpy as np

data = genfromtxt('sample.csv', delimiter=',',  dtype = float, skip_header = 1)
n = 0
x = []
y = []
print(len(data))
while n<len(data):
    x1 = data[n,0]
    y1 = data[n,1]
    n = n+1
    x.append(x1)
    y.append(y1)

print(x); print("\n",np.array([x]))
print("\n",np.array([x]).T); print("\n",np.array([x[2]]).T)
```

```
17
[20.0, 25.0, 30.0, 35.0, 40.0, 45.0, 50.0, 55.0, 60.0, 65.0, 70.0, 75.0, 80.0, 85.0, 90.0, 95.0, 100.0]
[[ 20.  25.  30.  35.  40.  45.  50.  55.  60.  65.  70.  75.  80.  85.
   90.  95. 100.]]
[[ 20.]
 [ 25.]
 [ 30.]
 [ 35.]
 [ 40.]
 [ 45.]
 [ 50.]
 [ 55.]
 [ 60.]
 [ 65.]
 [ 70.]
 [ 75.]
 [ 80.]
 [ 85.]
 [ 90.]
 [ 95.]
 [100.]]
[30.]
```

通过这样的逻辑函数，可以分隔列和行中的数据。

**排序最小值和最大值**：可以使用 `np.min (array)` 和 `np.max(array)` 获取数组中的最小值和最大值。

```python
from numpy import genfromtxt
import numpy as np  # sample.csv file is used

data = genfromtxt('sample.csv', delimiter=',', dtype = float, skip_header = 1)
n = 0
x = []
y = []
while n<len(data):
    x1 = data[n,0]
    y1 = data[n,1]
    n = n+1
    x.append(x1)
    y.append(y1)

print(np.max(x))
print(np.min(y))
```

```
100.0
124.0
```

**将表头打印为字符串**：如果 `.csv` 文件有表头值，可以使用 `max_rows = 1` 返回它。

```python
import numpy as np

header = np.genfromtxt('sample.csv', delimiter  = ',', dtype = str, max_rows = 1)
print(header)
```

```
['Temperature' 'Enthalpy']
# with max_rows=3:
[['Temperature' 'Enthalpy']
 ['20' '124']
 ['25' '129']]
```

# 拉格朗日插值法 – 甘油的粘度

插值是指，使用可用的‘x’和‘y’数据集，预测‘y’的未知值及其对应的‘x’值，其中‘x’值是已知变量，而‘y’值是未知且独立的变量。

尽管有许多插值方法可用，但拉格朗日插值法在根据给定的‘x’值预测‘y’的未知值时更为有用，其中‘x’值可以随机变化，彼此之间具有不规则的间隔。

# 拉格朗日插值法基础

对于可用的‘n’组‘x’和‘y’数据（其中‘n’的值变化为 1, 2, 3… (n–2), (n–1), n，对应 (x[1], y[1]), (x[2], y[2]), (x[3], y[3]), … (x[(n–2)], y[(n–2)]), (x[(n–1)], y[(n–1)]), (x[n], y[n]) 组），拉格朗日插值公式如下：

![](img/122.jpg)

其中‘y’是未知的独立变量，可以根据其对应的‘x’数据插值出‘y’的值。

下表 *表 2.6* 给出了 y = sin (x) 的相关性。



| **x** | **21** | **25** | **26** | **31** |
| --- | --- | --- | --- | --- |
| **y = sin (x)** | 0.3584 | 0.4226 | 0.4384 | 0.5150 |

**表 2.6：** 用于插值的正弦值

使用拉格朗日插值法预测 `x = 22` 时的 ‘y’ 值。

‘x’ 的间隔为：`(25 – 21) = 4`；`(26 – 25) = 1`；`(31 – 26) = 5`。

**注意：‘x’ 值的间隔不相等，分别为 4、1、5（表 2.7）。**

| n | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| x | 21 | 25 | 26 | 31 |
| sin (x) = y | 0.3584 | 0.4226 | 0.4384 | 0.5150 |

**表 2.7：** 不等间隔的拉格朗日插值

这 4 组 ‘x’ 和 ‘y’ 数据（`n = 4`）的拉格朗日公式分为四部分给出：

![](img/123.jpg)![](img/123a.jpg)

`y = 0.19354 + 0.63390 – 0.47347 + 0.02060 = 0.37457`。

因此，插值得到的 `y = sin (22) = 0.37457`。

`sin (22)` 的实际值为 `0.37461`。

此插值中存在的绝对误差为：

![](img/124.jpg)

此数据存储为 `Lagrange.csv`，用于使用 NumPy 对给定的 ‘x’ 值进行插值。

```python
from numpy import genfromtxt

data = genfromtxt('Lagrange.csv', delimiter =',',  dtype = float, skip_header = 1)
# 从 .csv 文件中获取 x 和 y 数据集
n = len(data)
xL = input ("Enter the x data for Lagrange interpolation: ")
xL = float (xL) # 用于插值的 ‘x’ 值
a = 0
x = []
y = []
yL = 0     # 在 xL 处待插值的值
while a<len(data):   # 为 x 和 y 数据集创建列表
    x.append(data[a,0])
    y.append(data[a,1])
    a =  a + 1
print("x =", x); print("y =",y)
for i in range(n):
    L = 1
    for j in range(n):
        if i != j:
            L = L * (xL - x[j])/(x[i] - x[j])
    yL = yL + L * y[i]
print("\n",yL)
```

```
>>>
Enter the x data for Lagrange interpolation: 22
x = [21.0, 25.0, 26.0, 31.0]
y = [0.3584, 0.4226, 0.4384, 0.515]
0.3745639999999998
```

30 °C 下不同浓度（重量百分比）的水溶液甘油的相对粘度（单位：`mN⋅s⋅m^(–2)`）变化数据存储在 `glycerol.csv` 文件中，并在 *表 2.8* 中描绘。

使用 `glycerol.csv` 文件，通过拉格朗日插值法插值计算 95.5 % 浓度时的粘度。

| **重量百分比** | **粘度** |
| --- | --- |
| 100 | 622 |
| 99 | 509 |
| 98 | 423 |
| 97 | 353 |
| 96 | 296 |
| 95 | 248 |
| 94 | 201 |
| 93 | 163 |
| 92 | 134 |
| 91 | 113 |

**表 2.8：** 不同重量百分比下甘油的粘度

```python
from numpy import genfromtxt

data = genfromtxt('glycerol.csv', delimiter=',',  dtype = float, skip_header = 1)
n = len(data)
xL = input ("Enter the x data for Lagrange interpolation: ")
xL = float (xL)
a = 0
x = []
y = []
yL = 0 # 待插值的值
while a<len(data):
    x.append(data[a,0])
    y.append(data[a,1])
    a =  a + 1
print("x =", x);  print("y =",y)
for i in range(n):
    L = 1
    for j in range(n):
        if i != j:
            L = L * (xL - x[j])/(x[i] - x[j])
    yL = yL + L * y[i]
print("\n",yL)
```

```
>>>
Enter the x data for Lagrange interpolation: 95.5
x = [100.0, 99.0, 98.0, 97.0, 96.0, 95.0, 94.0, 93.0, 92.0, 91.0]
y = [622.0, 509.0, 423.0, 353.0, 296.0, 248.0, 201.0, 163.0, 134.0, 113.0]
271.5978698730469
```

# 甘油粘度的 3^(rd) 阶多项式拟合

如果使用 3^(rd) 阶多项式方程拟合前述数据集（`glycerol.csv`），则可以计算插值结果：

```python
from numpy import genfromtxt
import numpy.polynomial as poly
import numpy as np

data = genfromtxt('glycerol.csv', delimiter=',',  dtype = float, skip_header = 1)
n = len(data)
xL = input ("Enter the x data for Lagrange interpolation: ")
xL = float (xL)
a = 0
x = []
y = []
yL = 0 # 待插值的值
while a<len(data):
    x.append(data[a,0])
    y.append(data[a,1])
    a =  a + 1
print("x =", x)
print("y =",y)
c = poly.Polynomial.fit(x, y, deg = 3) # 阶数 = 3
print("\nInterpolated value is:", c(xL))
c = c.convert().coef
print("coefficients: a  b  c & d")
print(np.flip(c)) # 翻转数组，顺序为 a, b, c, d
```

```
>>>
Enter the x data for Lagrange interpolation: 95.5
x = [100.0, 99.0, 98.0, 97.0, 96.0, 95.0, 94.0, 93.0, 92.0, 91.0]
y = [622.0, 509.0, 423.0, 353.0, 296.0, 248.0, 201.0, 163.0, 134.0, 113.0]
Interpolated value is: 266.4500000000007
coefficients: a  b  c & d
[ 3.37995338e-01 -9.20174825e+01  8.37718765e+03 -2.54921014e+05]
```

该数据集的 3^(rd) 阶多项式方程为：`y = 0.338x³ - 92.017x² + 8377.2x – 254921`

# 结论

本章涵盖了 NumPy 数值数据分析的基本数组函数，包括统计函数。通过示例说明了用于配平化学方程式、估算不同热力学参数以及分配系数数据的代码。讨论了通过部署二次方程计算平衡常数的程序，以及用于甘油粘度的拉格朗日算法和 3^(rd) 阶多项式插值。

# 加入我们书籍的 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/dis.jpg)

# 第 3 章

# 使用 SciPy 进行插值、物理化学常数与单位

# 引言

本章包含科学 Python 的基础函数，涉及内置的物理和化学常数、科学单位的相互转换，以及使用 `quad` 和 Romberg 方法的积分函数。还讨论了根据 NMR 光谱数据强度预测 H 原子数的程序、使用三次样条插值预测甘油粘度、从线性方程组求解二级反应动力学以及曲线拟合技术。阐述了基于矩阵的配平燃烧化学方程式的算法。列举了重要的统计函数。

# 结构

*   用于科学计算的 SciPy

*   内置科学常数

*   科学常数列表

*   物理和化学常数的默认单位

*   物理和化学常数的基本单位

*   单位的相互转换

*   SI 前缀

*   二进制前缀

*   电流密度 – 铜的电化学沉积

*   压力单位的相互转换

*   质量单位的相互转换

*   时间单位的相互转换

*   长度单位的相互转换

*   角度单位的相互转换

*   温度单位的相互转换

*   能量单位的相互转换

*   功率单位的相互转换

*   力单位的相互转换

*   不同维度单位的相互转换

*   子包

*   SciPy 积分

*   使用 `quad` 进行积分

*   使用 Romberg 进行积分

*   NMR 光谱中的积分 – H 原子数

*   方程的根

*   甘油粘度的插值

*   用于数值分析的样条插值

*   三次样条插值 – 甘油粘度

*   求解线性方程组

*   直线曲线拟合 – 二级反应

*   使用矩阵配平化学方程式 – 己烷的燃烧

*   寻找函数的最小值 – 蒸气压

*   统计函数

# 用于科学计算的 SciPy

SciPy 代表科学 Python，它拥有科学计算库并使用 NumPy 作为底层。它为高级科学计算添加了函数和工具。它具有许多数学函数，例如代数方程、常微分方程、插值工具、统计函数、特征值函数等。它比 NumPy 具有更好的优化。SciPy 的数据处理类似于 MATLAB。可以在命令提示符下使用 `pip install scipy` 通过 pip 进行安装。



Windows 操作系统中 SciPy 的安装截图如图 3.1 所示：

![](img/Figure-3.1.jpg)

**图 3.1：** SciPy 安装

尽管 SciPy 拥有众多高级数学功能，但本章特意将其范围限定并简要介绍与基础化学计算相关的特定应用。SciPy 的函数和常量可通过`from scipy import module.`导入。

# 内置科学常量

SciPy 包含许多数学和科学常量。同样，它也能执行单位和量纲的互换。

数学和科学常量可通过`from scipy import constants.`获取。

```python
from scipy import constants

print(constants.Boltzmann)   # 打印玻尔兹曼常数
print(constants.k)    # 可用 Boltzmann 或 k
print(constants.Avogadro)   # 打印阿伏伽德罗常数
print(constants.N_A)    # 可用 Avogadro 或 N_A
```

```
>>> 
1.380649e-23
1.380649e-23
6.02214076e+23
6.02214076e+23
```

# 科学常量列表

本节简要介绍特定函数和选定的物理化学常量。

`语法：constants.symbol`

表 3.1 简要列出了 SciPy 中用于基本科学常量的符号。

| **名称** | **符号** | **值** |
| --- | --- | --- |
| 圆周率 (22/7) | `pi` | 3.141592653589793 |
| 真空中的光速 | `speed_of_light` | 299792458.0 |
| `c` |  |  |
| 磁常数 | `mu_0` | 1.25663706212e-06 |
| 真空介电常数 | `epsilon_0` | 8.8541878128e-12 |
| 普朗克常数 | `h` | 6.62607015e-34 |
| `Planck` |  |  |
| 重力加速度 | `g` | 9.80665 |
| 基本电荷 | `elementary_charge` | 1.602176634e-19 |
| `e` |  |  |
| 摩尔气体常数 | `gas_constant` | 8.314462618 |
| `R` |  |  |
| 阿伏伽德罗常数 | `Avogadro` | 6.02214076e+23 |
| `N_A` |  |  |
| 玻尔兹曼常数 | `Boltzmann` | 1.380649e-23 |
| `k` |  |  |
| 斯特藩-玻尔兹曼常数 | `Stefan_Boltzmann` | 5.670374419e-08 |
| `sigma` |  |  |
| 维恩位移常数 | `Wien` | 0.002897771955 |
| 里德伯常数 | `Rydberg` | 10973731.56816 |
| 电子质量 | `electron_mass` | 9.1093837015e-31 |
| `m_e` |  |  |
| 质子质量 | `proton_mass` | 1.67262192369e-27 |
| `m_p` |  |  |
| 中子质量 | `neutron_mass` | 1.67492749804e-27 |
| `m_n` |  |  |

**表 3.1：** SciPy 中用于获取科学常量的符号

# 物理和化学常量的默认单位

常量的默认单位可通过常量的特定键值获取，这与符号不同。

`获取常量单位的语法是：constants.unit('key')`

```python
# 气体常数的值和单位
# 符号：R
# 单位的键：'molar gas constant'
from scipy import constants
print(constants.R, constants.unit('molar gas constant'))
```

```
>>> 
8.314462618 J mol^-1 K^-1
```

```python
# 基本电荷的值和单位
# 符号：e
# 单位的键：'elementary charge'
from scipy import constants
print(constants.e, constants.unit('elementary charge'))
```

```
>>> 
1.602176634e-19 C
```

```python
# 标准大气压的值和单位
# 符号：atm
# 单位的键：'standard atmosphere'
from scipy import constants
print(constants.atm, constants.unit('standard atmosphere'))
```

```
>>> 
101325.0 Pa
```

```python
# 电子伏特的值和单位 符号：eV
# 单位的键：'electron volt'
from scipy import constants
print(constants.eV, constants.unit('electron volt'))
```

```
>>> 
1.602176634e-19 J
```

```python
# 普朗克常数的值和单位
# 普朗克常数有两种可用单位
from scipy import constants
print(constants.h,constants.unit('Planck constant'))
print(constants.h,constants.unit('Planck constant in eV/Hz'))
```

```
>>> 
6.62607015e-34 J Hz^-1
6.62607015e-34 eV Hz^-1
```

SciPy 模块中提供了各种物理和化学常量。

SciPy 模块中可用常量的列表可通过以下语法返回：`dir(constants).`

```python
from scipy import constants
print(dir(constants))
```

```
>>> 
['Avogadro', 'Boltzmann', 'Btu', 'Btu_IT', 'Btu_th', 'ConstantWarning', 'G', 'Julian_year', 'N_A', 'Planck', 'R', 'Rydberg', 'Stefan_Boltzmann', 'Wien', '__all__', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__path__', '__spec__', '_codata', '_constants', '_obsolete_constants', 'acre', 'alpha', 'angstrom', 'arcmin', 'arcminute', 'arcsec', 'arcsecond', 'astronomical_unit', 'atm', 'atmosphere', 'atomic_mass', 'atto', 'au', 'bar', 'barrel', 'bbl', 'blob', 'c', 'calorie', 'calorie_IT', 'calorie_th', 'carat', 'centi', 'codata', 'constants', 'convert_temperature', 'day', 'deci', 'degree', 'degree_Fahrenheit', 'deka', 'dyn', 'dyne', 'e', 'eV', 'electron_mass', 'electron_volt', 'elementary_charge', 'epsilon_0', 'erg', 'exa', 'exbi', 'femto', 'fermi', 'find', 'fine_structure', 'fluid_ounce', 'fluid_ounce_US', 'fluid_ounce_imp', 'foot', 'g', 'gallon', 'gallon_US', 'gallon_imp', 'gas_constant', 'gibi', 'giga', 'golden', 'golden_ratio', 'grain', 'gram', 'gravitational_constant', 'h', 'hbar', 'hectare', 'hecto', 'horsepower', 'hour', 'hp', 'inch', 'k', 'kgf', 'kibi', 'kilo', 'kilogram_force', 'kmh', 'knot', 'lambda2nu', 'lb', 'lbf', 'light_year', 'liter', 'litre', 'long_ton', 'm_e', 'm_n', 'm_p', 'm_u', 'mach', 'mebi', 'mega', 'metric_ton', 'micro', 'micron', 'mil', 'mile', 'milli', 'minute', 'mmHg', 'mph', 'mu_0', 'nano', 'nautical_mile', 'neutron_mass', 'nu2lambda', 'ounce', 'oz', 'parsec', 'pebi', 'peta', 'physical_constants', 'pi', 'pico', 'point', 'pound', 'pound_force', 'precision', 'proton_mass', 'psi', 'pt', 'short_ton', 'sigma', 'slinch', 'slug', 'speed_of_light', 'speed_of_sound', 'stone', 'survey_foot', 'survey_mile', 'tebi', 'tera', 'test', 'ton_TNT', 'torr', 'troy_ounce', 'troy_pound', 'u', 'unit', 'value', 'week', 'yard', 'year', 'yobi', 'yocto', 'yotta', 'zebi', 'zepto', 'zero_Celsius', 'zetta']
```

# 物理和化学常量的基本单位

所有以下默认基本单位均基于这些基本单位：

*   长度以米为单位
*   能量以焦耳为单位
*   时间以秒为单位
*   压力以帕斯卡为单位
*   温度以开尔文为单位
*   角度以弧度为单位
*   面积以平方米为单位
*   体积以立方米为单位
*   质量以千克为单位
*   速度以米每秒为单位
*   功率以瓦特为单位
*   力以牛顿为单位

例如，如果获取质子的质量，它只返回以千克为单位的值。

```python
from scipy import constants
print(constants.m_p)    # 质子的质量
print(constants.unit('proton mass'))
```

```
>>> 
1.67262192369e-27
kg
```

如果获取真空中的光速，它只返回以米每秒为单位的值。

```python
from scipy import constants
print(constants.c)
print(constants.unit('speed of light in vacuum'))
```

```
>>> 
299792458.0
m s^-1
```

如果获取电子的电荷，它返回以库仑为单位的值。

```python
from scipy import constants
print(constants.e)
print(constants.unit('elementary charge'))
```

```
>>> 
1.602176634e-19
C
```

如果获取两个或更多单位，它们也基于默认基本单位。

```python
from scipy import constants
print(constants.k)  # 玻尔兹曼常数以焦耳每开尔文返回。
print(constants.unit('Boltzmann constant'))
```

```
>>> 
1.380649e-23
J K^-1
```

# 单位的互换

单位值可以从基本值转换为特定值。

`语法：constants.given_unit`

```python
from scipy import constants
# 米转换为英寸
print("米转换为英寸:", constants.inch)
# 米转换为埃
print("米转换为埃:", constants.angstrom)
# 帕斯卡转换为毫米汞柱
print("帕斯卡转换为毫米汞柱:", constants.mmHg)
# 帕斯卡转换为大气压
```




# 单位转换

## 基本单位转换

`print("pascal to atmosphere:", constants.atm)`

`# 立方米到升的转换`

`print("cubic meters to liter:", constants.liter)`

`print("cubic meters to litre:", constants.litre)`

`# 米每秒到英里每小时的转换`

`print("meters per second to miles per hour:", constants.mph)`

`# 米每秒到马赫数的转换`

`print("meters per second to mach:", constants.mach)`

`# 开尔文到摄氏度的转换`

`print("Kelvin to Celsius", constants.zero_Celsius)`

`# 开尔文到华氏度的转换`

`print("Kelvin to Fahrenheit:", constants.degree_Fahrenheit)`

`# 焦耳到电子伏特的转换`

`print("Joules to electron Volt:", constants.eV)`

`下面给出一些更多的单位间转换：`

`# 焦耳到卡路里的转换`

`print("Joules to calorie:", constants.calorie)`

`焦耳到英热单位的转换`

`print("Joules to British Thermal Unit:", constants.Btu)`

`# 焦耳到尔格的转换`

`print("Joules to erg:", constants.erg)`

`# 瓦特到马力的转换`

`print("watts to horsepower:", constants.hp)`

`# 牛顿到达因的转换`

`print("newton to dyn:", constants.dyn)`

```
>>>
meter to inch: 0.0254
meter to angstrom: 1e-10
pascal to mmHg: 133.32236842105263
pascal to atmosphere: 101325.0
cubic meters to liter: 0.001
cubic meters to litre: 0.001
meters per second to miles per hour: 0.44703999999999994
meters per second to mach: 340.5
Kelvin to Celsius 273.15
Kelvin to Fahrenheit: 0.5555555555555556
Joules to electron Volt: 1.602176634e-19
Joules to calorie: 4.184
Joules to British Thermal Unit: 1055.05585262
Joules to erg: 1e-07
watts to horsepower: 745.6998715822701
newton to dyn: 1e-05
```

# SI 前缀

用于单位维度相互转换的特定前缀关键字：

`from scipy import constants`

`print(constants.yotta)`

```
>>>
1e+24
```

`print(constants.zetta)`

```
>>>
1e+21
```

`print(constants.exa)`

```
>>>
1e+18
```

`print(constants.peta)`

```
>>>
1000000000000000.0
```

`print(constants.tera)`

```
>>>
1000000000000.0
```

`print(constants.giga)`

```
>>>
1000000000.0
```

`print(constants.mega)`

```
>>>
1000000.0
```

`从千米到米的转换`

`print(constants.kilo)`

```
>>>
1000.0
```

`从百米到米的转换`

`print(constants.hecto)`

```
>>>
100.0
```

`从十米到米的转换`

`print(constants.deka)`

```
>>>
10.0
```

`从分米到米的转换`

`print(constants.deci)`

```
>>>
0.1
```

`从厘米到米的转换`

`print(constants.centi)`

```
>>>
0.01
```

`从毫米到米的转换 print(constants.milli)`

```
>>>
0.001
```

从微米到米的转换

`print(constants.micro)`

```
>>>
1e-06
```

从纳米到米的转换

`print(constants.nano)`

```
>>>
1e-09
```

从皮米到米的转换

`print(constants.pico)`

```
>>>
1e-12
```

从飞米到米的转换

`print(constants.femto)`

```
>>>
1e-15
```

从阿米到米的转换

`print(constants.atto)`

```
>>>
1e-18
```

从仄米到米的转换

`print(constants.zepto)`

```
>>>
1e-21
```

# 二进制前缀

二进制单位基于基本单位 `byte` 返回。

`from scipy import constants`

`print(constants.kibi)`

```
>>>
1024
```

`print(constants.mebi)`

```
>>>
1048576
```

`print(constants.gibi)`

```
>>>
1073741824
```

`print(constants.tebi)`

```
>>>
1099511627776
```

`print(constants.pebi)`

```
>>>
1125899906842624
```

`print(constants.exbi)`

```
>>>
1152921504606846976
```

`print(constants.zebi)`

```
>>>
1180591620717411303424
```

`print(constants.yobi)`

```
>>>
1208925819614629174706176
```

# 电流密度 – 铜的电化学沉积

在从 CuSO[4] 溶液中电沉积铜的过程中，在阳极和阴极之间施加 250 mA 电流，持续 30 分钟，每个电极的面积为 12.5 cm²。求以 A.m^(–2) 和 A.inch^(–2) 为单位的电流密度值。

如果阴极沉积的铜重量为 134 mg，请报告阴极电流效率（以百分比表示）。

```
# 施加电流，I = 250 mA；转换：250/1000 = 0.25 A。
# 100 cm = 1 m；100² cm² = 1 m² = 10000 cm² = 1 m²
# 阴极面积，A = 12.5 cm²；转换：12.5/10⁴ = 0.00125 m²
# 2.54 cm = 1 inch；1 cm = 1/2.54 = 0.3937 inch
# 1 cm² = 0.3937² inch² = 0.155 inch²
# 12.5 cm2 = 12.5 × 0.155 = 1.9375 inch²
# 电流密度，i = I/A = 0.25 A / 0.00125 m² = 200 A/m²
# i = 0.25 A / 1.9375 inch² = 0.129032 A/inch²
# 沉积重量，W；转换：134 mg = 134/1000 = 0.134 g
# 1 法拉第，F = 基本电荷 × 阿伏伽德罗常数
# F = 1.602176634e-19 C × 6.02214076e+23 mol^–1
# 1 法拉第，F = 96485.3321 C.mol^–1
# 沉积时间，t = 30 min = 1800 s
# 铜的克当量，E = 原子质量 / 价态
# E = 63.55/2 = 31.775 g
# 如果施加 1 F = 96485.3321 C = 96485.3321 A/s 的电荷，则沉积 1 克当量的铜。
# 如果在 1800 秒内施加 96485.3321 A 电流 1 秒，则沉积 31.775 g 铜。
# 如果在 1800 秒内施加 9648.53321 A 电流 10 秒，则沉积 31.775 g 铜。
# 理论重量，Wt = (I × t × E)/F
# I = 0.25 A，t = 1800 s，E 31.775 g，F = 96485.332 C.mol^–1
# Wt = 0.148196 g
# 阴极电流效率，CE = W/Wt × 100
# Wt = 0.148 g；W = 0.134 g；
# CE = 0.134 / 0.148 × 100 = 90.54 %
```

`from scipy import constants`

```
# 施加电流
I = input("Enter applied current, mA: ")
I = float(I)
I = I/1000 # mA 转 A

# 沉积时间
t = input("Enter deposition, minutes: ")
t = float(t)
t = t*60 # 分钟转秒

# 沉积物重量
W = input("Enter weight of the deposit, mg: ")
W = float(W)
W = W/1000

# 电极面积
A = input("Enter area of the cathode, cm²: ")
A = float(A)
m_cm = A/10000    # cm² 转 m²
inch = constants.inch*100  # inch² 转 cm²
inch_cm = (A/inch**2)

# 电流密度，单位 A / m²
i1 = I / m_cm   # 每平方米安培数
print("\nCurrent density, A.m² ", i1)

# 电流密度，单位 A/inch²
i2 = I / inch_cm # 每平方英寸安培数
print("\nCurrent density, A.inch² ", i2)
print("\n")

# 克当量
E = input("\tEnter gram equivalent weight, g: ")
E = float (E)

# 法拉第常数，F
F = constants.e*constants.N_A
print("\n")

# 理论重量，Wt = (I × t × E)/F
Wt = (I * t * E)/F
print("\tTheoretical weight, g ", round(Wt, 4))
print("\n")

# 阴极电流效率，CE = W/Wt × 100
CE = (W/Wt) * 100
print("\tCathodic current efficiency, % ", round(CE,2))
```

```
>>>
Enter applied current, mA: 250
Enter deposition, minutes: 30
Enter weight of the deposit, mg: 134
Enter area of the cathode, cm²: 12.5
Current density, A.m²  200.0
Current density, A.inch²  0.129032
Enter gram equivalent weight, g: 31.775
Theoretical weight, g  0.1482
Cathodic current efficiency, %  90.42
```

# 压力单位的相互转换

以下代码行说明了各种压力单位之间的相互转换：

```
# 转换基于帕斯卡
from scipy import constants

# 标准大气压
print(constants.atm)
>>>
101325.0rint(constants.atmosphere)
>>>
101325.0

# 巴
print(constants.bar)
>>>
100000.0

# 托
print(constants.torr)
>>>
133.32236842105263

# 毫米汞柱
print(constants.mmHg)
>>>
133.32236842105263

# 磅每平方英寸
print(constants.psi)
>>>
6894.757293168361
```

## 3.11 质量单位的相互转换

```
# 转换基于千克
from scipy import constants

# 克
print(constants.gram)
>>>
0.001

# 吨
print(constants.metric_ton)
>>>
1000.0

# 格令
```





`print(constants.grain)`

`>>>`

`6.479891e-05`

`# 以磅为单位`

`print(constants.lb)`

`>>>`

`0.45359236999999997`

`# 以盎司为单位`

`print(constants.oz)`

`>>>`

`0.028349523124999998`

`# 以原子质量单位为单位`

`print(constants.m_u)`

`>>>`

`1.66053904e-27`

`# 以原子质量单位为单位`

`print(constants.u)`

`>>>`

`1.66053904e-27`

# 时间单位的相互转换

以下代码行展示了不同时间单位之间的相互转换：

```
# 转换基于秒
from scipy import constants

# 以分钟为单位
print(constants.minute)
>>> 60.0

# 以小时为单位
print(constants.hour)
>>> 3600.0

# 以天为单位
print(constants.day)
>>> 86400.0

# 以周为单位
print(constants.week)
>>> 604800.0

# 以年为单位
print(constants.year)
>>> 31536000.0
```

# 长度单位的相互转换

以下代码行展示了不同长度单位之间的相互转换：

```
# 转换基于米
from scipy import constants

# 以英寸为单位
print(constants.inch)
>>> 0.0254

# 以英尺为单位
print(constants.foot)
>>> 0.30479999999999996

# 以码为单位
print(constants.yard)
>>> 0.9143999999999999

# 以英里为单位
print(constants.mile)
>>> 1609.3439999999998

# 以密耳为单位
print(constants.mil)
>>> 2.5399999999999997e-05

# 以海里为单位
print(constants.nautical_mile)
>>> 1852.0

# 以费米为单位
print(constants.fermi)
>>> 1e-15

# 以埃为单位
print(constants.angstrom)
>>> 1e-10

# 以微米为单位
print(constants.micron)
>>> 1e-06

# 以光年为单位
print(constants.light_year)
>>> 9460730472580800.0
```

# 角度单位的相互转换

以下代码行展示了角度单位之间的相互转换：

```
# 转换基于弧度
from scipy import constants

# 以度为单位
print(constants.degree)
>>> 0.017453292519943295

# 以角分为单位
print(constants.arcmin)
>>> 0.0002908882086657216
print(constants.arcminute)
>>> 0.0002908882086657216

# 以角秒为单位
print(constants.arcsec)
>>> 4.84813681109536e-06
print(constants.arcsecond)
>>> 4.84813681109536e-06
```

# 温度单位的相互转换

以下代码行展示了不同温度单位之间的相互转换：

```
# 转换基于开尔文
from scipy import constants

# 以摄氏度为单位
print(constants.zero_Celsius)
>>> 273.15

# 以华氏度为单位
print(constants.degree_Fahrenheit)
>>> 0.5555555555555556
```

# 能量单位的相互转换

以下代码行展示了不同能量单位之间的相互转换：

```
# 转换基于焦耳
from scipy import constants

# 以电子伏特为单位
print(constants.eV)
>>> 1.6021766208e-19

# 以卡路里为单位
print(constants.calorie)
>>> 4.184

# 以尔格为单位
print(constants.erg)
>>> 1e-07

# 以英热单位为单位
print(constants.Btu)
>>> 1055.05585262

# 以吨 TNT 为单位
print(constants.ton_TNT)
>>> 4184000000.0
```

# 功率单位的相互转换

以下代码展示了马力到瓦特的相互转换：

```
# 转换基于瓦特（焦耳每秒）
from scipy import constants

# 以马力（hp）为单位
print(constants.hp)
>>> 745.6998715822701
```

# 力单位的相互转换

以下代码行展示了不同力单位之间的相互转换：

```
# 转换基于牛顿
from scipy import constants

# 以达因为单位
print(constants.dyn)
>>> 1e-05

# 以磅力为单位
print(constants.lbf)
>>> 4.4482216152605

# 以千克力为单位
print(constants.kgf)
>>> 9.80665
```

# 不同维度单位的相互转换

基于基本单位，可以进行不同维度的相互转换：

```
# 将 5 eV 转换为卡路里
from scipy import constants
print(5*(constants.eV/constants.calorie))
>>> 1.9146470291586996e-19

# 将 2 库仑转换为安培小时 (A.h)
from scipy import constants
print(2*(constants.e/(1.602176634e-19*3600)))
# 1 库仑 = (constants.e)/1.602176634e-19
>>> 0.0005555555555555556

# 将 8.2 埃转换为纳米
from scipy import constants
print(8.2*(constants.angstrom)/1e-9)
>>> 0.82

# 将 85.2 mmHg 转换为标准大气压
from scipy import constants
print(85.2*(constants.mmHg/constants.atmosphere))
>>> 0.11210526315789474
```

对于基本单位以外的不同单位转换，可以使用相互关系作为简化公式。

```
# 示例：瓦特转换为卡路里/秒
# 将 20 瓦特转换为卡路里/秒
# 1 瓦特 = 1 焦耳/秒
# 1 卡路里 = 4.184 焦耳
# 1 焦耳 = 1/4.184 = 0.239 卡路里
# 1 瓦特 = 0.239 卡路里/秒
# 20 瓦特 = 20 * 0.239 卡路里/秒
from scipy import constants
from scipy import constants
a = input ("Enter watts:  ")
a = float (a)
print(a, "watts = ", a*(1/constants.calorie), " calorie/s")
>>> Enter watts:  20
20.0 watts = 4.780114722753346  calorie/s
```

# 温度单位的相互转换

对于摄氏度（°C）和华氏度（°F）的相互转换，无需导入 SciPy 常数，因为它需要简单的关联：

```
# 将 43.1 华氏度转换为摄氏度，无需导入 scipy constants
C = (43.1 - 32)* (5/9);  print(C)
>>> 6.166666666666668

# 将 43.1 摄氏度转换为华氏度，无需导入 scipy constants
F = 43.1 *(9/5) + 32; print(F)
>>> 109.58
```

# 子包

尽管有许多 SciPy 包可用于科学计算，但与化学计算相关的精选包总结在 *表 3.2：*

| **#** | **包** | **功能** |
| --- | --- | --- |
| 1. | `scipy.optimize` | 用于求方程的根和函数的最小值 |
| 2. | `scipy.cluster` | 用于向量量化 |
| 3. | `scipy.constants` | 用于物理、化学以及数学常数。 |
| 4. | `scipy.fftpack` | 用于傅里叶变换。 |
| 5. | `scipy.integrate` | 用于积分 |
| 6. | `scipy.interpolation` | 用于插值 |
| 7. | `scipy.linalg` | 用于线性代数。 |
| 8. | `scipy.io` | 用于数据输入和输出。 |
| 9. | `scipy.special` | 用于特殊函数 |
| 10. | `scipy.stats` | 用于统计 |

**表 3.2：** 用于化学计算的特定 SciPy 包

# SciPy 积分

不同的积分技术可以通过子包 `scipy.integrate.` 进行。

使用 `help(integrate)` 命令可以获取 SciPy 中所有可用的积分技术。给出了涉及**常微分方程**（**ODE**）的函数。

```
import scipy.integrate as integrate
help(integrate)
>>> Help on package scipy.integrate in scipy:

NAME
    scipy.integrate

DESCRIPTION
    =============================================
    Integration and ODEs (:mod:`scipy.integrate`)
    =============================================

    .. currentmodule:: scipy.integrate

    Integrating functions, given function object
    ============================================

    .. autosummary::
       :toctree: generated/

       quad          -- General purpose integration
       quad_vec      -- General purpose integration of vector-valued functions
       dblquad       -- General purpose double integration
       tplquad       -- General purpose triple integration
       nquad         -- General purpose N-D integration
       fixed_quad    -- Integrate func(x) using Gaussian quadrature of order n
       quadrature    -- Integrate with given tolerance using Gaussian quadrature
       romberg       -- Integrate func using Romberg integration
       newton_cotes  -- Weights and error coefficient for Newton-Cotes integration
```




# 使用 `quad` 进行积分

以下章节简要介绍了使用函数 `quad` 对二次方程进行积分的基础知识。例如，对二次方程 `f(x) = mx²+n` 在下限 `a` 和上限 `b` 之间进行积分，如下所示：

![](img/c03eq-1.jpg)

```python
from scipy.integrate import quad

def integrate(x, a, b):
    return m*x**2 + n
```

![](img/c03eq-1a.jpg)

该方程通过分部积分法进行积分：

∫(3x² − 1)dx = 3∫x²dx − ∫1dx

∫x²dx

应用幂次法则：∫x^ndx = (x^n+1) / n+1，其中 n = 2：= x³/3

∫1dx = x

3∫x²dx−∫1dx = ∫(3x²−1)dx = (x³ − x+C)

应用积分限 x = 4 和 x = 2：

![](img/c03eq-2.jpg)

```python
from scipy.integrate import quad

def integrate(x, a, b):
    return m*x**2 + n

m = 3; n = -1; a = 2; b = 4
result = quad(integrate, a, b, args = (m,n))
print(result)
```

```
(53.99999999999999, 5.995204332975844e-13)
```

# 使用 `romberg` 进行积分

```python
from scipy.integrate import romberg

def integrate (x, a, b):
    return m*x**2 + n

m = 3; n = -1; a = 2; b = 4
result = romberg(integrate, a, b, args = (m,n))
print(result)
```

```
54
```

# NMR 谱图中的积分 – H 原子数量

NMR 信号的积分强度反映了分子中等价氢原子的相对数量。给定的信号强度反映了其中存在的等价氢原子数量。换句话说，化合物中等价氢原子的相对数量决定了信号的强度。

例如，乙酸乙酯 `CH[3]COOCH[2]CH[3]` 给出三个信号，其积分强度比为 3:2:3，而乙醚 `CH[3]CH[2]OCH[2]CH[3]` 给出两个信号，强度比为 3:2（甲基为 3，亚甲基为 2，并且有两组 3 和 2 个等价氢原子）。`CH[3]COCH[3]` 和 `CH[2]Cl[2]`（二氯甲烷）等摩尔混合物的 NMR 谱图给出两个强度为 6:2 或 3:1 的信号，因为存在 6 个等价氢（丙酮的甲基）和 2 个等价氢（二氯甲烷的亚甲基）。

信号的强度通过积分法从曲线下面积测量得出。

单峰 NMR 光谱数据的数值提取为 x (ppm) 和 y (强度) 数据点。此 x 和 y 数据集及其信号曲线如下 表 3.3 所示：

| **x × 10^(–2)(ppm)** | **y × 10^(–2) (强度)** |
| --- | --- |
| 0.0 | 0.000 |
| 0.1 | 0.146 |
| 0.2 | 0.284 |
| 0.3 | 0.414 |
| 0.4 | 0.536 |
| 0.5 | 0.650 |
| 0.6 | 0.756 |
| 0.7 | 0.854 |
| 0.8 | 0.944 |
| 0.9 | 1.026 |
| 1.0 | 1.100 |
| 1.1 | 1.166 |
| 1.2 | 1.224 |
| 1.3 | 1.274 |
| 1.4 | 1.316 |
| 1.5 | 1.350 |
| 1.6 | 1.376 |
| 1.7 | 1.394 |
| 1.8 | 1.404 |
| 1.9 | 1.406 |
| 2.0 | 1.400 |
| 2.1 | 1.386 |
| 2.2 | 1.364 |
| 2.3 | 1.334 |
| 2.4 | 1.296 |
| 2.5 | 1.250 |
| 2.6 | 1.196 |
| 2.7 | 1.134 |
| 2.8 | 1.064 |
| 2.9 | 0.986 |
| 3.0 | 0.900 |
| 3.1 | 0.806 |
| 3.2 | 0.704 |
| 3.3 | 0.594 |
| 3.4 | 0.476 |
| 3.5 | 0.350 |
| 3.6 | 0.216 |
| 3.7 | 0.074 |
| 3.8 | -0.076 |

**表 3.3：** NMR 光谱数据

此数据保存为 `nmr.csv`，以便使用 NumPy 进行处理，相应的图形表示见 图 3.2：

![](img/Figure-3.2.jpg)

**图 3.2：** NMR 光谱数据强度

通过对 NMR 信号进行 3 阶多项式拟合，曲线拟合的相关性为：

`y = –0.4x² + 1.5x`

曲线下面积通过从 x = 0 到 3.8 的积分进行估算。

![](img/c03eq-3.jpg)

因此，曲线下面积的值为 3.51373。

## 使用 NumPy 对 `nmr.csv` 数据进行 3 阶多项式拟合

```python
from numpy import genfromtxt
import numpy.polynomial as poly
import numpy as np

data = genfromtxt('nmr.csv', delimiter=',',  dtype = float, skip_header = 0) # nmr.csv has no header values
n = len(data)
a = 0
x = []
y = []
while a<len(data):
    x.append(data[a,0]) # List for x
    y.append(data[a,1]) # List for y
    a = a + 1

print("\nx =", x)
print("\ny =",y)

c = poly.Polynomial.fit(x, y, deg = 2) # order = 3
c = c.convert().coef
print("\ncoefficients: a  b  c ")
print("\n",np.flip(c)) # flipping the array with a, b, c
```

```
x = [0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 2.0, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 3.0, 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8]
y = [0.0, 0.146, 0.284, 0.414, 0.536, 0.65, 0.756, 0.854, 0.944, 1.026, 1.1, 1.166, 1.224, 1.274, 1.316, 1.35, 1.376, 1.394, 1.404, 1.406, 1.4, 1.386, 1.364, 1.334, 1.296, 1.25, 1.196, 1.134, 1.064, 0.986, 0.9, 0.806, 0.704, 0.594, 0.476, 0.35, 0.216, 0.074, -0.076]
coefficients: a  b  c
[-4.00000000e-01  1.50000000e+00  1.11022302e-15]
```

## 基于 3 阶多项式拟合的积分

```python
from scipy.integrate import quad

def integrate(x, L, U):       # L and U are lower and upper limits
    return a*x**2 + b*x

a = -0.4; b = 1.5; L = 0; U = 3.8
result = quad(integrate, L, U, args = (a, b))
print(result)
```

```
(3.5137333333333327, 3.9042387699947916e-14)
```

```python
from scipy.integrate import romberg

def integrate(x, L, U):     # L and U are lower and upper limits
    return a*x**2 + b*x

a = -0.4; b = 1.5; L = 0; U = 3.8
result = romberg(integrate, L, U, args = (a,b))
print(result)
```

```
3.5137333333333323
```

# 方程的根

NumPy 无法求解非线性方程的根。但 SciPy 可以求解非线性方程的根。尽管有许多方法可用，但这里以 `scipy.optimize` 包为例进行说明。它需要两个必需参数：

`fun` - 表示方程的函数，以及 `x0` - 根的初始猜测值。

```python
# Equation: x2 + (x+2) = 25 and x = 4.321825…
from scipy.optimize import root

def equn(x):
    return x**2 + (x+2) - 25

a = root(equn, 0)
print(a)
```

```
fjac: array([[-1.]])
fun: array([0.])
message: 'The solution converged.'
nfev: 12
qtf: array([2.47446508e-11])
r: array([-9.64365091])
status: 1
success: True
x: array([4.32182538])
```

# 甘油粘度的插值

不同浓度（重量 %）的水溶液甘油在 30 °C 下的相对粘度（单位：mN⋅s⋅m^(–2)）变化以 `glycerol.csv` 文件形式给出，并见 表 3.4。对 95.5 % 浓度的甘油粘度进行了插值。在上一章中（参考：2.22），基于 NumPy 进行了拉格朗日插值以估算 95.5 % 浓度下的粘度。

在 SciPy 中，通过从 `scipy.interpolate` 导入模块 `interp1d`，可以进行插值。需要强调的是，NumPy 用于从 `glycerol.csv` 文件中获取列数据作为 x 和 y 数据集到单独的列表中，然后通过插入所需的 'x' 值，可以使用 `interp1d` 函数进行插值。

| **重量 %** | **粘度** |
| --- | --- |
| 100 | 622 |
| 99 | 509 |
| 98 | 423 |
| 97 | 353 |
| 96 | 296 |
| 95 | 248 |
| 94 | 201 |
| 93 | 163 |
| 92 | 134 |
| 91 | 113 |



**表 3.4：** 水溶液甘油的粘度

```python
from numpy import genfromtxt
import numpy as np
from scipy.interpolate import interp1d

data = genfromtxt('glycerol.csv', delimiter=',', dtype=float, skip_header=1)
n = len(data)
xL = input("Enter the x data for interpolation: ")
xL = float(xL)
a = 0
x = []
y = []
while a < len(data):
    x.append(data[a, 0])
    y.append(data[a, 1])
    a = a + 1

print("x =", x)
print("y =", y)
interp_func = interp1d(x, y)
ip = interp_func(xL)
print("\n", ip)
```

```
>>> Enter the x data for interpolation: 95.5
x = [100.0, 99.0, 98.0, 97.0, 96.0, 95.0, 94.0, 93.0, 92.0, 91.0]
y = [622.0, 509.0, 423.0, 353.0, 296.0, 248.0, 201.0, 163.0, 134.0, 113.0]
272.0
```

# 然而，如果外推超出边界限制，它会抛出一个错误。

```python
>>> Enter the x data for Lagrange interpolation: 89.5
x = [100.0, 99.0, 98.0, 97.0, 96.0, 95.0, 94.0, 93.0, 92.0, 91.0]
y = [622.0, 509.0, 423.0, 353.0, 296.0, 248.0, 201.0, 163.0, 134.0, 113.0]
Traceback (most recent call last):
  File "C:\Users\…", line 20, in <module>
    ip = interp_func(xL)
  File "C:\Users\…\AppData\Local\Programs\Python\Python310\lib\site-packages\scipy\interpolate\_polyint.py", line 78, in __call__
    y = self._evaluate(x)
  File "C:\Users\…\AppData\Local\Programs\Python\Python310\lib\site-packages\scipy\interpolate\_interpolate.py", line 707, in _evaluate
    below_bounds, above_bounds = self._check_bounds(x_new)
  File "C:\Users\…\AppData\Local\Programs\Python\Python310\lib\site-packages\scipy\interpolate\_interpolate.py", line 736, in _check_bounds
    raise ValueError("A value in x_new is below the interpolation "
ValueError: A value in x_new is below the interpolation range.
```

## 用于数值分析的样条插值

样条插值是通过分段多项式插值作为样条来实现的。因此，在样条插值中，不是将单个高次多项式一次性拟合到所有值，而是将许多低阶多项式函数拟合为子集，而不是将所有高阶和低阶函数拟合到单个多项式中。

因此，样条插值限制了指定的区间，而不是为给定的待插值数据选择宽泛的限制，预计绝对误差会更低。它还最小化了龙格现象带来的误差，如果使用高次多项式进行插值，数据集点之间可能会发生振荡。

例如，在形式为 `y = ax³ + bx² + cx + d` 的 3^(rd) 阶多项式方程中，系数 'a'、'b'、'c' 和 'd' 的精确值可以从样条中估计，无需任何近似。对于每个连续的 'x' 数据集，都可以获得形式为 3^(rd) 阶多项式方程的三次样条。因此，以三次样条形式形成的 3^(rd) 阶多项式可以产生更精确的插值结果。

对于给定的 'n' 个 'x' 和 'y' 数据集，可以制定 (n–1) 个三次样条方程。对于给定的连续 'x' 数据区间，例如 `x[(i–1)]` 和 `x[i]`，三次样条公式为：

![](img/c03eq-4.jpg)

对于两个连续的子区间：`1 ≤ x ≤ 2` 和 `2 ≤ x ≤ 3` …

'h' 是两个连续 'x' 值之间的差值。以下示例解释了如何用 3^(rd) 阶多项式方程形式表示连续 'x' 区间值 (i) 的三次样条。它适用于规则间隔和不规则间隔的数据集。

放射性衰变形成的同位素量每 10 年的增加量列于 *表 3.5*。求在 1¾ 到 2½ 个十年之间由放射性衰变形成的同位素量。

| **x (十年)** | 0 | 1 | 2 | 3 |
| :--- | :--- | :--- | :--- | :--- |
| **y (形成的元素质量, g)** | 1 | 2 | 33 | 244 |

**表 3.5：** 同位素的放射性衰变

'h' 是连续 'x' 值之间的差值 (`x[2] – x[1]`) 或 (`x[3] – x[2]`) 或 (`x[4] – x[3]`)，且 `h = 1`，总结于 *表 3.6*。两个样条（待插值）通过，

`1 ≤ x ≤ 2` 和 `2 ≤ x ≤ 3`；`M[1] = M[4] = 0`；

| **n** | **x** | **y** |
| :--- | :--- | :--- |
| 1 | 0 | 1 |
| 2 | 1 | 2 |
| 3 | 2 | 33 |
| 4 | 3 | 244 |

**表 3.6：** 样条插值数据

`M[1] + 4 M[2] + M[3] = 6(y[3] – 2y[2] + y[1])` 对于 `1 ≤ x ≤ 2` → 1

`M[2] + 4 M[3] + M[4] = 6(y[4] – 2y[3] + y[2])` 对于 `2 ≤ x ≤ 3` → 2

将 `y[1]`、`y[2]`、`y[3]` 和 `y[4]` 的值代入方程 1 和 2。

`M[1] + 4 M[2] + M[3] = 6(y[3] – 2y[2] + y[1])`

`M[1] + 4 M[2] + M[3] = 6(33 – (2 × 2) + 1)`

`M[1] + 4 M[2] + M[3] = 6(33 – 4 + 1) = 180`

`M[1] + 4 M[2] + M[3] = 180` → 3

`M[2] + 4 M[3] + M[4] = 6(y[4] – 2y[3] + y[2])`

`M[2] + 4 M[3] + M[4] = 6(244 – (2 × 33) + 2)`

`M[2] + 4 M[3] + M[4] = 6(244 – 66 + 2) = 1080`

`M[2] + 4 M[3] + M[4] = 1080` → 4

由于 `M[1] = M[4] = 0`

所以，从方程 3 和 4，

`4 M[2] + M[3] = 180` → 5

`M[2] + 4 M[3] = 1080` → 6

为了解这个方程组，将方程 6 乘以 4。

`4M[2] + 16 M[3] = 4320` → 7

从 7 中减去方程 5，然后，

`4M[2] + 16 M[3] = 4320` → 7

`4 M[2] + M[3] = 180` → 5

`15 M[3] = 4140` *(或)* `M[3] = 4140/15 = 276`

将 `M[3]` 代入 6 以获得 `M[2]` 的值。

`M[2] + (4 × 276) = 1080` *(或)* `M[2] = –24`

对于 'x' 数据区间 `x[(i–1)]` 和 `x[i]`，三次样条公式总结为，

![](img/c03eq-5.jpg)

对于通过 `x[1] ≤ x ≤ x[2]` 的样条，`i = 2`。

所以，`x[i] = x[2]` 且 `x[(i–1)] = x[1]`，且 `x[2] = 1` 且 `x[1] = 0`；

`y[i] = y[2]` 且 `y[(i–1)] = y[1]`，且 `y[2] = 2` 且 `y[1] = 1`；

`M[i] = M[2]` 且 `M[(i–1)] = M[1]`，且 `M[2] = –24` 且 `M[1] = 0`；且 `h = 1`。

![](img/c03eq-6.jpg)

将值代入此样条方程，然后，

![](img/c03eq-7.jpg)

类似地，对于 `x[2] ≤ x ≤ x[3]` 之间的样条，则 `i = 3`。因此，`x[i] = x[3]` 且 `x[(i–1)] = x[2]`

`x[3] = 2` 且 `x[2] = 1`；`y[i] = y[3]` 且 `y[(i–1)] = y[2]`

`y[3] = 33` 且 `y[2] = 2`

`M[i] = M[3]` 且 `M[(i–1)] = M[2]`，所以 `M[3] = 276` 且 `M[2] = –24`，且 `h = 1`。

`x[2] ≤ x ≤ x[3]` 之间在 `i = 3` 处的样条。

![](img/c03eq-9.jpg)

将这些值代入样条方程，然后，

![](img/c03eq-8.jpg)

解此方程的每一项，

![](img/c03eq-10.jpg)

类似地，对于 `x[3] ≤ x ≤ x[4]` 之间的样条，在 `i = 4` 处。

因此，`x[i] = x[4]` 且 `x[(i–1)] = x[3]`，所以 `x[4] = 3` 且 `x[3] = 2`；

`y[i] = y[4]` 且 `y[(i–1)] = y[3]`，所以 `y[4] = 244` 且 `y[3] = 33`；

`M[i] = M[4]` 且 `M[(i–1)] = M[3]`，所以 `M[4] = 0` 且 `M[3] = 276`；

且 `h = 1`。

![](img/c03eq-11.jpg)![](img/c03eq-12.jpg)

解每一项，

![](img/167.jpg)

因此，为给定数据集形成的三个三次样条方程为：

![](img/c03eq-13.jpg)

这些 3^(rd) 阶三次样条方程相对于给定 'x' 数据的有效性总结如下：

### 有效性

`y = -4x³ + 5x + 1` 在 `x = 0` 到 `1` 之间

`y = 50x³ – 162x² + 167x – 53` 在 `x = 1` 到 `2` 之间

`y = –46x³ + 414x² – 985x + 715` 在 `x = 2` 到 `3` 之间

为了求出 1.75 个十年后由放射性衰变形成的同位素量，使用在 `x = 1 ≤ x ≤ 2` 处有效的三次样条方程。

`y = 50x³ – 162x² + 167x – 53` 在 `x = 1` 到 `2` 之间

代入 `x = 1.75`，则

`y = (50 × 1.75³) – (162 × 1.75²) + (167 × 1.75) – 53` 在 `x = 1` 到 `2` 之间

`y = 11.09375 ≈ 11`

所以，在 1.75 个十年 (x) 时，同位素的量约为 11。

为了求出 2.5 个十年后的同位素量，使用有效的三次样条方程 `x = 2 ≤ x ≤ 3`，因为 `x = 2.5` 的值。

`y = –46x³ + 414x² –985x + 715` 在 `x = 2` 到 `3` 之间

代入 `x = 2.5`，则

`y = (–46 × 2.5³) + (414 × 2.5²) – (985 × 2.5) + 715` 在 `x = 2` 到 `3` 之间

`y = 121.25 ≈ 121`

所以，在 2.5 个十年 (x) 后，由放射性衰变形成的同位素量约为 121。因此，在 2.5 到 1.75 个十年之间，由放射性衰变形成的同位素量的增加量约为 (121 – 11 =) 110。

## 具有三个数据点的不规则区间的三次样条



以下数据如*表 3.7*所示，展示了使用最小数据集（仅包含 3 个值）在不规则间隔下的三次样条公式，其中 `M[1] = M[3] = 0`。求 `x = 7` 时的 ‘y’ 值。

![](img/168.jpg)

**表 3.7：** 不规则间隔的数据

该样条曲线通过点 `1 ≤ x ≤ 2`。

有两个 ‘h’ 值（因为不规则间隔中的 ‘Δx’），因此 `h[1] ≠ h[2]`。

`h[1] = (x[2] – x[1]) = (9 – 4) = 5`

`h[2] = (x[3] – x[2]) = (16 – 9) = 7`

两条样条曲线分别通过 `1 ≤ x ≤ 2` 和 `2 ≤ x ≤ 3`。

‘M’ 值与 `h[1]` 和 `h[2]` 的关系如下：

![](img/c03eq-14.jpg)

将 `h[1]`、`h[2]`、`y[1]`、`y[2]` 和 `y[3]` 代入此方程，

![](img/c03eq-14a.jpg)

由于 `M[1] = M[3] = 0` 且 `4M[2] = –0.05714`，则 `M[2] = –0.01429`。

对于通过 `x[1] ≤ x ≤ x[2]` 的样条，其中 `i = 2`。

因此，`x[i] = x[2]` 且 `x[(i–1)] = x[1]`，所以 `x[2] = 9` 且 `x[1] = 4`；

`y[i] = y[2]` 且 `y[(i–1)] = y[1]`，所以 `y[2] = 3` 且 `y[1] = 2`；

`M[i] = M[2]` 且 `M[(i–1)] = M[1]`，所以 `M[2] = –0.01429` 且 `M[1] = 0`；

`h[1] = 5`；`h[2] = 7`；由于 `x[1] ≤ x ≤ x[2]`，`h = h[1] = 5`，

`x[1] ≤ x ≤ x[2]` 之间的样条方程为：（因为 `x = 7`）

![](img/c03eq-15.jpg)

将值代入 `x[1] ≤ x ≤ x[2]` 的样条方程，

![](img/169.jpg)![](img/170.jpg)

合并同类项，

![](img/170a.jpg)

因此，最终的三阶多项式方程为，

![](img/170b.jpg)

对于 `x = 7`，它位于 `x[1] ≤ x ≤ x[2]` 之间，

`y = (-0.000476×7³) + (0.005716×7²) + (0.1651077×5) + 1.33766`

在 `x = 7` 时，`y` 的值为 `2.61023`。

# 具有更高精度的不规则间隔三次样条

为了提高不规则间隔数据点的精度，之前给出的样条方程应稍作修改。

在前面的问题中，数据点之间的样条方程在条件：

`x[1] ≤ x ≤ x[2]` 下为：（因为 `x = 7`）

![](img/c03eq-16.jpg)

由于 `M[1] = M[3] = 0` 且 `4 M[2] = –0.05714`，则 `M[2] = –0.01429`。

（参考 `M[2]` 的计算）

对于通过 `x[1] ≤ x ≤ x[2]` 的样条，其中 `i = 2`。

因此，`x[i] = x[2]` 且 `x[(i–1)] = x[1]`，所以 `x[2] = 9` 且 `x[1] = 4`；

`y[i] = y[2]` 且 `y[(i–1)] = y[1]`，所以 `y[2] = 3` 且 `y[1] = 2`；

`M[i] = M[2]` 且 `M[(i–1)] = M[1]`，所以 `M[2] = –0.01429` 且 `M[1] = 0`；

`h[1] = 5`；`h[2] = 7`；由于 `x[1] ≤ x ≤ x[2]`，`h = h[1] = 5`，

![](img/c03eq-17.jpg)

分别求解这三项，

第一项

![](img/c03eq-18.jpg)

第二项

![](img/c03eq-19.jpg)

第三项

![](img/171.jpg)

合并所有三项，

`y = –0.000476x³ + 0.005716x² -0.022984x + 0.030485 + 3.6 - 0.4x + 0.611908x-2.447634`

因此，所需的三阶多项式拟合为，

`y = –0.000476x³ + 0.005716x² + 0.188924x + 1.182851`

在 `x[1] ≤ x ≤ x[2]` 之间；

将 ‘x’ 的值代入 7，则

`y = (–0.000476 × 7³) + (0.005716 × 7²) + (0.188924 × 7) +1.182851`

`y = 2.622135，当 x = 7 时。`

# 三次样条插值 – 甘油的粘度

此插值基于样条模块，通过导入命令 `scipy.interpolate import UnivariateSpline` 获取。

*表 3.8* 列出了在不同重量百分比下观察到的水溶液甘油的粘度。

| **重量 %** | **粘度** |
| --- | --- |
| 100 | 622 |
| 99 | 509 |
| 98 | 423 |
| 97 | 353 |
| 96 | 296 |
| 95 | 248 |
| 94 | 201 |
| 93 | 163 |
| 92 | 134 |
| 91 | 113 |

**表 3.8：** 水溶液甘油粘度随重量百分比的变化

```python
# 在 95.5 重量 % 处插值粘度（参考 3.26）。
from scipy.interpolate import UnivariateSpline
from numpy import genfromtxt
import numpy as np

data = genfromtxt('glycerol.csv', delimiter=',', dtype = float, skip_header = 1)
n = len(data)
xS = input ("Enter the x data for spline interpolation: ")
xS = float (xS)
a = 0
x = []
y = []
while a < len(data):
    x.append(data[a,0])
    y.append(data[a,1])
    a = a + 1
print ("x =", x)
print ("y =",y)
x = np.flip(x)  # 升序排列
y = np.flip(y)
spline_interp = UnivariateSpline(x, y)
ip = spline_interp(xS)
print("\n",ip)
```

```
>>> Enter the x data for spline interpolation: 95.5
x = [100.0, 99.0, 98.0, 97.0, 96.0, 95.0, 94.0, 93.0, 92.0, 91.0]
y = [622.0, 509.0, 423.0, 353.0, 296.0, 248.0, 201.0, 163.0, 134.0, 113.0]
270.0954597269341
```

```python
# 基于可用数据集，样条函数中也可以进行外推，但精度有限。
```

```
>>> Enter the x data for spline interpolation: 89.5 # 外推
x = [100.0, 99.0, 98.0, 97.0, 96.0, 95.0, 94.0, 93.0, 92.0, 91.0]
y = [622.0, 509.0, 423.0, 353.0, 296.0, 248.0, 201.0, 163.0, 134.0, 113.0]
95.39851706406164
```

必须强调的是，与拉格朗日外推不同，对于 `x = 89.5` 处的外推值，不会返回误差。

# 求解线性方程组

线性方程组用于配平化学方程式以及了解反应物和产物的化学计量关系。

可以使用内置模块 `scipy.linalg` 来处理线性代数相关函数。与 NumPy 的 `numpy.linalg` 相比，这个 `scipy.linalg` 更快，并且包含更高级的函数。必须注意的是，`scipy.linalg` 总是编译了 BLAS/LAPACK 支持，而对于 NumPy，这是可选的。

# 直线曲线拟合 – 二级反应

基于最小二乘法的直线曲线拟合方程，用于将给定的 ‘x’ 和 ‘y’ 数据集拟合成形式：`y = mx + c`，其中 ‘m’ 和 ‘c’ 是常数，‘m’ 是斜率，‘c’ 是 ‘y’ 截距，当 `y = 0` 时 `c = x`，如*图 3.3*所示。使用此方程，可以根据给定的 ‘x’ 值预测未知的 ‘y’ 值。

这个直线曲线拟合方程可以推导出来。

基于最小二乘法，从可用的 ‘n’ 组 ‘x’ 和 ‘y’ 数据中得出。常数 ‘m’ 和 ‘c’ 由以下方程获得：（*图 3.3*）

`m Σx + c n = Σy    → 1`

`m Σx² + c Σx = Σxy    → 2`

![](img/Figure-3.3.jpg)

**图 3.3：** 直线曲线拟合

通常，‘x’ 数据是已知变量，它们独立于 ‘y’ 数据。但 ‘y’ 值是未知变量，应通过实验确定，并且它们依赖于 ‘x’ 值。

在反应中，记录产物浓度随时间的变化。观察到的浓度（y，单位：毫摩尔）相对于给定时间（x，单位：分钟）列于*表 3.9：*

| **x (分钟)** | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- |
| **浓度 y (毫摩尔)** | 18 | 31 | 48 | 69 | 94 |

**表 3.9：** 浓度随时间的变化

确定 2.5 分钟时产物的浓度。

这 5 组数据（`n = 5`）的直线曲线拟合方程可以根据*表 3.10*中描述的以下关系式来建立：

| **x** | **y** | **xy** | **x²** |
| --- | --- | --- | --- |
| 2 | 18 | 36 | 4 |
| 3 | 31 | 93 | 9 |
| 4 | 48 | 192 | 16 |
| 5 | 69 | 345 | 25 |
| 6 | 94 | 564 | 36 |
| Σx = 20 | Σy = 260 | Σxy = 1230 | Σx² = 90 |

**表 3.10：** 直线曲线拟合的数据关系

将这些值代入方程 1 和 2。

`m 20 + c 5 = 260    → 3   (注意：n = 5)`

`m 90 + c 20 = 1230    → 4`

应解这些方程以求出 ‘m’ 和 ‘c’ 的值。

将方程 3 乘以 ‘4’ 以消去 ‘c’ 项。

`m 80 + c 20 = 1040   → 5`

用方程 4 减去方程 5。

`m 10 = 190`，因此，`m = (190/10) = 19`

将 ‘m’ 的值代入方程 3 或 4 以得到 ‘c’ 的值。

将 ‘m’ 的值代入方程 3 得，`(19 × 20) + c 5 = 260`

`380 + c 5 = 260`

`c 5 = (260 – 380) = –120`

`c = (–120 / 5) = – 24`

因此，对于前面给定的 ‘x’ 和 ‘y’ 数据集，直线曲线拟合方程为：

`y = 19 x – 24`。



通过这条直线拟合，对于给定的'x'值（`x = 2.5`分钟），可以确定未知的'y'值。如果 `x = 2.5` 分钟，那么 `y = (19 × 2.5) – 24 = 23.5` m.mol。

通过导入 `scipy.linalg` `import` `lstsq` 函数，可以求得此类线性方程的系数 'm' 和 'c'。

使用 `linalg` 模块和 `lstsq` 函数，可以计算斜率 (m) 和 y 轴截距 'c'。

```python
from scipy import linalg
from scipy.linalg import lstsq
import numpy as np
x = np.array([2, 3, 4, 5, 6])
y = np.array([18,31,48,69,94])
M = x[:, np.newaxis]**[0, 1]       # y = mx + c
equn = lstsq(M, y)[0]
print("\n y-intercept: ", equn[0])
print("\n Slope: ", equn[1])
```

```
y-intercept:  -24.00000000000002
Slope:  19.0
```

对于较大的数据集，可以使用 `.csv` 文件。逐行读取数据，可以将 'x' 和 'y' 值收集为一个列表。`.csv` 文件是文本文件，可以与 MS Excel 或 Google Sheets 集成。以下程序演示了线性曲线拟合方程在确定二级反应动力学中反应参数的作用。该图是产物浓度的倒数（沿 y 轴）与观测时间（沿 x 轴）的线性直线拟合。

在对甲苯磺酸甲酯 (MPTS) 和碘化钠的二级反应中，记录了 MPTS 浓度随时间的降低情况，观测到的 MPTS 浓度列于 表 3.11：

预测浓度随时间的变化以及 MPTS 的初始浓度。

| **时间 (h)** | **MPTS 浓度 (mol. dm^(-3))** | **1/浓度 (mol^(–1). dm³)** |
| :--- | :--- | :--- |
| 0.5 | 0.0485 | 20.6186 |
| 1 | 0.0472 | 21.1864 |
| 2 | 0.0448 | 22.3214 |
| 3 | 0.0426 | 23.4742 |
| 4 | 0.0403 | 24.8139 |
| 5 | 0.0386 | 25.9067 |
| 6 | 0.037 | 27.0270 |
| 7 | 0.0355 | 28.1690 |
| 8 | 0.034 | 29.4118 |

**表 3.11：** MPTS 浓度随时间的变化

```python
import numpy as np
from scipy import linalg
from numpy import genfromtxt
from scipy.linalg import lstsq
data = genfromtxt('mpts.csv', delimiter=',',  dtype = float, skip_header = 1)
n = len(data)
a = 0
x = []
y = []
while a<len(data):
    x.append(data[a,0])
    y.append(data[a,2])
    a =  a + 1
x = np.array(x)
y = np.array(y)
print ("\nx: ", x)
print ("\ny: ", y)
M = x[:, np.newaxis]**[0, 1]    # y = mx+c
equn = lstsq(M, y)[0]
print("\n y-intercept: ", equn[0])
print("\n Slope: ", equn[1])
```

```
x:  [0.5 1.  2.  3.  4.  5.  6.  7.  8. ]
y:  [20.6186 21.1864 22.3214 23.4742 24.8139 25.9067 27.027  28.169  29.4118]
y-intercept:  20.017051086956524
Slope:  1.1719326086956525
```

初始浓度（以 1/浓度表示）约为 20.0 ≈ 0.05 mol. dm^(-3)。

浓度变化为 1.1719 dm³ mol.^(–1) hour^(–1)。

# 用矩阵配平化学方程式 – 己烷的燃烧

第 2.16 节介绍了使用 NumPy 模块通过矩阵行阶梯形配平化学方程式。基于此方法，使用 `import` `linalg.solve` 模块，可以计算给定反应中化学元素的化学计量数。与 NumPy 中使用的算法相比，这是一种直接且易于部署的方法。

己烯 (`C[6]H[12]`) 在密闭容器中的完全燃烧：

`C[6]H[12] + O[2] → CO[2] + H[2]O`

假设化学计量系数为：`x[1]`、`x[2]`、`x[3]` 和 `x[4]`。

`x[1] (C[6]H[12]) + x[2] (O[2]) → x[3] (CO[2]) + x[4] (H[2]O)`

根据此原始方程式构建 4 × 3 矩阵。

元素顺序：1. C；2. H；3. O

![](img/c03eq-20.jpg)

各元素的线性方程为：

C: `6 x[1] = x[3]` 或 `6 x[1] – x[3] = 0`

H: `12 x[1] = 2 x[4]` 或 `12 x[1] – 2 x[4] = 0`

O: `2 x[2] = 2 x[3] + x[4]` 或 `2 x[2] – 2 x[3] – x[4] = 0`

包含所有元素的线性方程为：

`6 x[1] + 0 x[2] – x[3] = 0 x[4]`

`12 x[1] + 0 x[2] – 0 x[3] = 2 x[4]`

`0 x[1] + 2 x[2] – 2 x[3] = x[4]`

线性方程的矩阵形式如下：

![](img/c03eq-21.jpg)

这可以用 `linalg.solve` 函数求解。

```python
import numpy as np
from scipy import linalg
a = np.array([[6, 0, -1], [12, 0, 0], [0, 2, -2]])
b = np.array([0, 2, 1])
x = linalg.solve(a, b)
print(x)
```

```
[0.16666667 1.5        1.        ]
```

因此，观测值为：`x[1] = 0.16666667`、`x[2] = 1.5` 和 `x[3] = 1`。

为了得到 `x[1]`、`x[2]` 和 `x[3]` 的整数值，将所有值除以最小值（`x[1]`）。

`x[1] = 1`；`x[2] = 9`；`x[3] = 6`

将 `x[1]`、`x[2]` 和 `x[3]` 的值代入任意一个线性方程，即可求得 `x[4]`。

`12 x[1] = 2 x[4]` 或 `6 x[1] = x[4]`（`x[1] = 1`）

因此，`x[4] = 6`。

所以，配平后的方程式为：`C[6]H[12] + 9 O[2] → 6 CO[2] + 6 H[2]O`

# 求函数的极小值 – 蒸气压

通过导入 `scipy.optimize` 模块并使用 `minimize` 函数，可以估算函数的极小值。以下程序演示了 `minimize` 函数在蒸气压方面的应用。

在 50 至 100 °C 之间研究了芳香烃混合物的蒸气压变化，数据见 图 3.4。估算蒸气压最小时的温度。

观测蒸气压随温度变化的曲线拟合为：`y = x² – 4x + 3`。

（关于使用拉格朗日、多项式或样条曲线进行曲线拟合，请参阅前面的章节。）

![](img/Figure-3.4.jpg)

**图 3.4：** 观测蒸气压随温度的变化

```python
from scipy.optimize import minimize
def fn(x):
    return x**2 -(4* x) + 3
minim = minimize(fn,0)   # minimize function is deployed
print(minim.x)
```

```
[2.00000002]
```

因此，在 2.0 °C 时，蒸气压最小（–1 Pa）。

通过模拟在较低温度下外推的蒸气压曲线见 图 3.5：

![](img/Figure-3.5.jpg)

**图 3.5：** 蒸气压的外推曲线

模拟的蒸气压数据与温度的关系列于 表 3.12。

| **温度 °C** | **蒸气压 Pa** |
| :--- | :--- |
| -20 | 483 |
| -18 | 399 |
| -16 | 323 |
| -14 | 255 |
| -12 | 195 |
| -10 | 143 |
| -8 | 99 |
| -6 | 63 |
| -4 | 35 |
| -2 | 15 |
| 0 | 3 |
| 2 | -1 |
| 4 | 3 |
| 6 | 15 |
| 8 | 35 |
| 10 | 63 |
| 12 | 99 |
| 14 | 143 |
| 16 | 195 |
| 18 | 255 |

**表 3.12：** 模拟的蒸气压数据

# 统计函数

SciPy 拥有众多用于科学计算和数据分析的统计函数。可以通过模块 `scipy.stats.` 导入统计函数。

这里仅概述了少数统计函数，并非完整列表。

```python
import scipy
from scipy.stats import randint
from scipy import stats
a = stats.uniform(-3, 28).rvs(25)      # generating 25 random data for a
# a from -3 to 28
print("a :", a)
print("\nMean: ",stats.tmean(a))   # mean
print("\nStandard deviation: ",stats.tstd(a)) # standard deviation
print("\nMinimum: ",stats.tmin(a))   # minimum
print("\nMaximum: ",stats.tmax(a))   # maximum
print("\nVariance: ",stats.tvar(a))   # variance
print("\nSkewness: ",stats.skew(a))   # skewness
print("\nCoefficient of variation: ",stats.variation(a)) # coefficient of variation
print("\nGeometric mean: ",stats.gmean(a[2])) # geometric mean
print("\nHarmonic mean: ",stats.hmean(a[2]))  # harmonic mean mean
print("\nKurtosis: ",stats.kurtosis(a))  # kurtosis – Fisher / Pearson
```

```
a : [ 6.2134837  24.94916978 12.98181473 11.43552684  3.00926118 12.08609385   15.23119028  5.76271834 -2.05900855 18.90068771  6.7504702   9.80211038    2.40724081 -2.4805944  20.12810341 -0.50442051 22.49431436 19.0964474   3.65538515 20.46878436  0.21037513  9.91359709 17.10445928 24.69371734  3.36511634]
Mean:  10.624641767828953
```




`标准差：8.645999854895896`

`最小值：-2.480594401965208`

`最大值：24.949169777385478`

`方差：74.75331349085987`

`偏度：0.13116921477416407`

`变异系数：0.7973271352940847`

`几何平均数：12.981814731812676`

`调和平均数：12.981814731812676`

`峰度：-1.2331738784345472`

# 学生 t 检验

```python
import scipy
a = (1.3, 3.1, 4.1, 4.3)
from scipy.stats import t
print("Student’s t-test: ",t.stats(a))
```

```
Student’s t-test:  (array([0., 0., 0., 0.]), array([       inf, 2.81818182, 1.95238095, 1.86956522])
```

# 结论

本章通过适当的示例，讲解了 SciPy 的核心功能，包括内置的物理和化学常数、不同维度科学单位的相互转换。讨论并图示了基于核磁共振谱强度评估氢原子的算法、通过样条插值确定粘度、从线性方程组求解反应动力学以及利用矩阵配平化学方程式。

# 加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 4 章

# 用于化学符号计算的 SymPy

# 简介

本章概述了 SymPy 在物理化学参数符号计算方面的重要功能。内容涵盖高阶导数、定积分以及求解线性和非线性方程。程序示例包括：发酵生成乙酸的速率计算、电化学电池中库仑电荷的估算，以及通过矩阵确定化学计量系数。本章还介绍了基于二次方程根估算平衡反应中各组分浓度的方法，并涵盖了矩阵运算和二项式函数。

# 结构

*   为什么选择 SymPy

*   符号计算基础

*   使用`diff()`模块进行微分求导

*   使用`integrate()`模块进行积分

*   求解方程

*   矩阵运算

*   二项式函数

*   集合

*   通过一阶导数计算 CH[3]COOH 的发酵生成速率

*   电化学电池中电荷的估算——定积分

*   反应的化学计量系数——矩阵行阶梯形

*   求解浓度的联立任意方程

*   平衡反应与二次方程

# 为什么选择 SymPy

SymPy 是一个用于符号计算的**计算机代数系统**（**CAS**）Python 库。它能够求解符号方程、代数方程，并利用微分学求导以及进行积分。

SymPy 可通过命令行安装：`pip install sympy`

可在 Python IDLE 中通过`from sympy import *`导入。

对于一般的化学问题，除了 Python 的内置函数外，NumPy 和 SciPy 是必需的，而 SymPy 的作用主要限于量子化学、群论和高级热力学。

# 符号计算基础

使用`symbols()`可以定义表达式中要使用的符号。也可以使用`from sympy import symbols`或`from sympy.abc import`代替`symbols()`。这里简要介绍一些基于符号计算的基本函数。

```python
from sympy import *
x, y, func = symbols('x y func')
a = (x**y)+func
print (a)
```

```
func + x**y
```

```python
from sympy import symbols
ɑ, β = symbols('ɑ β ')
print(ɑ/β)
```

```
ɑ/β
```

```python
from sympy.abc import a,b,c
print((a*c)**b)
```

```
(a*c)**b
```

# 使用 subs()进行替换

使用此函数`subs()`可以将一个符号替换为另一个。

```python
from sympy import *
x, y, func = symbols('x y func')
a = x/y
b = a.subs(x, func)
print(a, "\n", b)
```

```
x/y
func/y
```

`sympify(string, evaluate=True)`

用于计算字符串格式的表达式。

# evalf()

用于计算给定的表达式。

```python
from sympy.abc import x, y, z
a = x**y; print(a)
b = a.evalf(subs={x:z}) # substitution
print(b)
c = a.evalf(subs={x:5, y:2}); print(c)
```

```
x**y
z**y
25.0000000000000
```

# pprint()

为了更好的显示效果，可以使用`init_printing()`配合`pprint()`（美化打印）。

```python
from sympy import *
init_printing()
a,b = symbols('a b')
print(Integral(sqrt(b/a**2), a)) ; print("\n")
pprint(Integral(sqrt(b/a**2), a)) ;print("\n")
pprint(Integral(sqrt(b/a**2), a),use_unicode = False)
```

```
Integral(sqrt(b/a**2), a)
```

![](img/188.jpg)

# lambdify()

此函数接受单个表达式，用于从 SymPy 表达式获取 Python 函数并计算给定的函数。

```python
from sympy import *
x, y = symbols('x y')
a = x**y; print(a)
lam = lambdify([x,y],a) # single expression
print(lam(2,8))
```

```
x**y
256
```

# simplify()

用于简化方程。

**示例**：简化方程：x² + x(3x–x²)

*x² + x(3x–x²) = x² + 3x² − x³ = 4x² − x³ = x² (4 – x)*

```python
from sympy import *
x = symbols('x')
print(simplify((x**2) + (x*(3*x-x**2))))
```

```
x**2*(4 - x)
```

```python
from sympy import *
x, y = symbols('x y')
init_printing()
pprint(simplify(x**2*x**5))
```

```
7
x
```

# powsimp()

用于简化带幂的方程（如果可行）：

```python
from sympy import *
x, y, z = symbols('x y z')
print(powsimp(x**y*x**z))
print(powsimp(x**y*x**y))
```

```
x**(y + z)
x**(2*y)
```

# trigsimp()

此函数用于三角函数简化：

```python
from sympy import *
x = symbols('x')
print(trigsimp(2*cos(x)**2+sin(x)**2))
print(trigsimp(2*sin(x)**2 + 3*cos(x)**2))
```

```
cos(x)**2 + 1
cos(x)**2 + 2
```

# expand()

此函数用于展开方程：

```python
from sympy import *
a, b = symbols('a b')
print(expand((a-b)**6))
```

```
a**6 – 6*a**5*b + 15*a**4*b**2 – 20*a**3*b**3 + 15*a**2*b**4 – 6*a*b**5 + b**6
```

```python
from sympy import *
i, j, n = symbols('i j n')
print(expand((i-j+n)**3))
```

```
i**3 – 3*i**2*j + 3*i**2*n + 3*i*j**2 – 6*i*j*n + 3*i*n**2 – j**3 + 3*j**2*n – 3*j*n**2 + n**3
```

# expand_trig()

此函数用于展开三角函数表达式：

```python
from sympy import *
x, y = symbols('x y')
print(expand_trig(cos(x+y)))
```

```
-sin(x)*sin(y) + cos(x)*cos(y)
```

# factor()

将多项式方程分解为不可约形式：

a³ – 9a² + 27a – 27 = (a – 3)³

```python
from sympy import *
a = symbols('a')
print(factor(a**3-9*a**2+27*a-27))
```

```
(a - 3)**3
```

# factorial()

`返回阶乘值`

```python
from sympy import *
init_printing()
a = symbols('a')
pprint(factorial(a))
a = 5; pprint(factorial(a))
```

```
a!
120
```

# 对数

自然对数也用`ln`表示，返回结果为`log`。

```python
from sympy import *
x, a, b = symbols('x a b')
print(ln(x**a)*ln(x**b))
print(log(b**x))
```

```
log(x**a)*log(x**b)
log(b**x)
```

无需导入`math`模块，函数`ln`即可返回自然对数。

**根据 H 离子浓度计算 pH 值：**

pH = –log[10] [H^+]

log[e] = 2.303 × log[10]

```python
from sympy import *
a = input ("Enter the concentration of H ions (N): ")
a = float (a)
print (ln(a) /-2.303)
```

```
Enter the concentration of H ions (N): 0.03
1.52260438442031
```

# 使用`diff()`模块进行微分求导

要基于微分方程求导，可以导入`diff()`模块：

*(d/dx) x^n = nx^((n-1))*

```python
from sympy import *
x = symbols('x')
print(diff(x**5, x)) # differentiation of x⁵
print(diff(x**5, x, x)) # second derivative
```





`print(diff(x**5, x, x, x)) # 三阶导数`

`print(diff(x**5, x, x, x, x))`

`>>>`

`5*x**4`

`20*x**3`

`60*x**2`

`120*x`

也可以这样实现：

`from sympy import *`

`x = symbols('x')`

`for n in range(1,5):`

`print (diff(x**5,x,n))`

`>>>`

`5*x**4`

`20*x**3`

`60*x**2`

`120*x`

# 使用 `integrate()` 模块进行积分

要对表达式进行积分，可以导入 `integrate()` 模块：

![](img/c04eq-1.jpg)

`from sympy import *`

`x = symbols ('x')`

`print (integrate(x**5)) # x⁵ 的积分`

`print (integrate(x**5, (x, 1, 3))) # 积分限在 1 和 3 之间`

`print (integrate(2**5, (x, 1, 3)))`

`print (integrate(sin(x)))`

`>>>`

`x**6/6`

`364/3`

`64`

`-cos(x)`

**符号积分：**

`from sympy import *`

`x, a = symbols ('x a')`

`print (integrate(x**a, x))`

`print (integrate(x**-a, x))`

`print (integrate(x**a, a))`

`>>>`

`Piecewise((x**(a + 1)/(a + 1), Ne(a, -1)), (log(x), True))`

`Piecewise((x**(1 - a)/(1 - a), Ne(a, 1)), (log(x), True))`

`Piecewise((x**a/log(x), Ne(log(x), 0)), (a, True))`

`from sympy import *`

`x, a = symbols('x a')`

`print (integrate(x**a, (x, 1, 3))) # 积分限在 1 和 3 之间`

`>>>`

`Piecewise((3**(a + 1)/(a + 1) - 1/(a + 1), (a > -oo) & (a < oo) & Ne(a, -1)), (log(3), True))`

# 求解方程

符号方程通过函数 `Eq(expression)` 给出。

函数 `solveset()` 或 `solve()` 用于求解方程。`solveset()` 以精确的方式返回解，输入一致，对于简单表达式可以优先使用。`solve()` 用于针对变量的显式符号表达式，其解可用于其他方程。`solve()` 是一个较早且成熟的函数，用于求解多种类型的方程；`solveset()` 是用于单变量方程的新函数；`linsolve()` 用于求解线性方程组；`nonlinsolve()` 用于求解非线性方程组。

`from sympy import *`

`x, y = symbols('x y')`

`print (solveset(Eq(x**2 - 14, 2), x)) # 输出为字典`

`print (solve(Eq(x**2 - 14, 2), x)) # 输出为列表`

`print (solve(Eq(x**2 - 14, 2), x)[0]) # 索引取第一个值，0`

`print (solve(x - y, x)) # 未使用 Eq()`

`>>>`

`{-4, 4}`

`[-4, 4]`

`-4`

`[y]`

因此，在方程 x² –14 = 2 中，'x' 可以取两个值：-4 和 4。

**求解线性方程：**

联立线性方程可以通过函数 `linsolve()` 求解。

`from sympy import *`

`x, y = symbols ('x y')`

`# y - 2x = 7; 3y - 7x = 2`

`print(linsolve([(y - (2*x) - 7), (3*y - (7*x) - 2)], (x, y)))`

`>>>`

`{(19, 45)}`

'x' 和 'y' 的解分别为 19 和 45。

**求解非线性方程：**

两个方程为：3x – 4y = 0 和 9x – 8y = 12

`from sympy import *`

`x, y, z = symbols('x y z')`

`# 3x + 4y = 0; 9x – 8y = 12`

`print(nonlinsolve([Eq(3*x - 4*y,0), Eq(9*x - 8*y,12) ], (x, y)))`

`print(nonlinsolve([Eq(x - y, z), Eq(x + y, z) ], (x, y)))`

`>>>`

`{(4, 3)}`

`{(z, 0)}`

```
from sympy import *

x, y = symbols('x y')

print(nonlinsolve([x**2 + x, x - y], [x, y]))

>>>

{(-1, -1), (0, 0)}
```

## 矩阵运算

可以使用 `sympy.matrices` 模块中的 `Matrix` 来分析矩阵。

通过 `matrix.shape` 可以获取矩阵的形状（行数，列数）。

```
# 构造一个 3×2 矩阵

from sympy import *

from sympy.matrices import Matrix

init_printing() # 美化打印

a, b, c, d, e, f = symbols('a b c d e f')

mat = Matrix([[a, b],[c, d], [e, f]])

print(mat)

print("Shape: ", mat.shape) # 获取矩阵的形状

print(mat.shape[0]) # 索引 = 0

print(mat.shape[1]) # 索引 = 1

print("\n")

pprint(mat) # 美化打印

>>>

Matrix([[a, b], [c, d], [e, f]])

Shape: (3, 2)

3

2

⎡a b⎤

⎢ ⎥

⎢c d⎥

⎢ ⎥

⎣e f⎦
```

**从列表构造矩阵：**

使用列表，可以通过指定行和列来创建矩阵。

`语法: Matrix(行数, 列数, [元素列表])`

```
from sympy import *

from sympy.matrices import Matrix

a, b, c, d, e, f = symbols('a b c d e f')

mat= Matrix(2,3,[a,b,c,d,e,f]) # 2×3 矩阵

print(mat)

print(mat.shape)

>>>

Matrix([[a, b, c], [d, e, f]])

(2, 3)
```

**获取矩阵中的行和列：**

通过指定行或列的索引值来获取其值。也支持负索引：

```
from sympy import *

from sympy.matrices import Matrix

init_printing() # 美化打印

a, b, c, d, e, f = symbols('a b c d e f')

mat = Matrix([[a, b],[c, d], [e, f]])

pprint(mat.col) # 美化打印

print("\n")

print(mat.col(0)) # 索引为 0（第一列）

print(mat.row(1)) # 索引为 1（第二行）

>>>

<bound method MatrixShaping.col of Matrix([

[a, b],

[c, d],

[e, f]])>

Matrix([[a], [c], [e]])

Matrix([[c, d]])
```

```
from sympy import *

from sympy.matrices import Matrix

a, b, c, d, e, f = symbols('a b c d e f')

mat = Matrix([[a, b],[c, d], [e, f]])

print(mat.col)

print("Last column:", mat.col(-1)) # 负索引

print("Before the last row:", mat.row(-2)) # 负索引

>>>

<bound method MatrixShaping.col of Matrix([

[a, b],

[c, d],

[e, f]])>

Last column: Matrix([[b], [d], [f]])

Before the last row: Matrix([[c, d]])
```

修改矩阵的元素。可以通过元素的索引来修改其值：

```
from sympy import *

from sympy.matrices import Matrix

a, b, c, d, e, f, X, Y, Z, R = symbols('a b c d e f X Y Z R')

mat = Matrix(2,3,[a,b,c,d,e,f])

print(mat)

mat[0] = (X, Y) # 用 x 和 y 修改第一列

print(mat)

mat[0, 0] = (Z) # 用 Z 修改 (1,1) 位置的元素

print(mat)

>>>

Matrix([[a, b, c], [d, e, f]])

Matrix([[X, b, c], [Y, e, f]])

Matrix([[Z, b, c], [Y, e, f]])
```

**插入行或列：**

要插入新行，使用 `row_insert(索引, Matrix([ [元素列表] ])`。

要插入新列，使用 `col_insert(索引, Matrix([ [元素 1], [元素 2], …])`。

请注意插入函数中用于行和列的方括号。

```
from sympy import *

from sympy.matrices import Matrix

a, b, c, d, e, f = symbols('a b c d e f')

mat = Matrix([[a,b],[c,d],[e,f]])

print(mat)

print(mat.shape)

print('\n')

print(mat.row_insert(1, Matrix([[2, 1]]))) # 在索引 = 1 处插入新行 2, 1

new_mat = (mat.col_insert(0, Matrix([[-3], [-1], [-4]])))

# 在索引 = 0 处插入新列 -3, -4, -1

print('\n')

print(new_mat)

print(new_mat.shape)

>>>

Matrix([[a, b], [c, d], [e, f]])

(3, 2)

Matrix([[a, b], [2, 1], [c, d], [e, f]])

Matrix([[-3, a, b], [-1, c, d], [-4, e, f]])

(3, 3)
```

**删除行或列：**

可以通过索引值删除特定列：`matrix.col_del(索引值)。`

可以通过索引值删除特定行：`matrix.row_del(索引值)。`

```
from sympy import *

from sympy.matrices import Matrix

a, b, c, d, e, f = symbols('a b c d e f ')

mat = Matrix(2,3,[a,b,c,d,e,f])

print(mat)

mat.col_del(0) # 删除第一列

print(mat)

mat.row_del(-1) # 删除最后一行

print(mat)

>>>

Matrix([[a, b, c], [d, e, f]])

Matrix([[b, c], [e, f]])

Matrix([[b, c]])
```

**算术运算：**

可以执行基本的算术运算，但矩阵的大小和形状必须匹配，否则会返回错误。

```
from sympy import *

from sympy.matrices import Matrix

a, b, c, d, e, f = symbols('a b c d e f ')

g, h, i, j, k = symbols('g h i j k')

mat_1 = Matrix(2,3,[a, b, c, d, e, f])

mat_2 = Matrix(2,3,[a, g, h, i, j, k])

print(mat_1)

print(mat_2)

print(mat_1 - mat_2) # 从 mat_1 中减去 mat_2

>>>

Matrix([[a, b, c], [d, e, f]])

Matrix([[a, g, h], [i, j, k]]) # 注意两个矩阵的第一个元素

Matrix([[0, b - g, c - h], [d - i, e - j, f - k]])

# 矩阵乘法
```




# SymPy 矩阵与集合操作

## 矩阵基础

```python
from sympy import *
from sympy.matrices import Matrix

a, b, c, d, e, f = symbols('a b c d e f ')
g, h, i, j, k = symbols('g h i j k')

mat_1 = Matrix(2,3,[a, b, c, d, e, f]) # shape of the mat_1 is 2 x 3
mat_2 = Matrix(3,2,[a, g, h, i, j, k]) # shape of the mat_2 is 3 x 2

print(mat_1)
print(mat_2)
print(mat_1 * mat_2) # note the first element in both matrices
```

```
Matrix([[a, b, c], [d, e, f]])
Matrix([[a, g], [h, i], [j, k]])
Matrix([[a**2 + b*h + c*j, a*g + b*i + c*k], [a*d + e*h + f*j, d*g + e*i + f*k]])
```

## 矩阵运算

```python
from sympy import *
from sympy.matrices import Matrix

mat_1 = Matrix(2,3,[19, 18, 17, 16, 15, 14])
mat_2 = Matrix(2,3,[9, 8, 7, 6, 5, 4])

print(mat_1)
print(mat_2)
print(mat_1 - mat_2)
```

```
Matrix([[19, 18, 17], [16, 15, 14]])
Matrix([[9, 8, 7], [6, 5, 4]])
Matrix([[10, 10, 10], [10, 10, 10]])
```

## 矩阵求逆

对于对称矩阵，矩阵求逆可以执行为：`(matrix)**-1`。

```python
from sympy import *
from sympy.matrices import Matrix

a, b, c, d = symbols('a b c d ')
mat = Matrix(2,2,[a, b, c, d]) # 2 x 2 matrix

print(mat)
print(mat**-1)
```

```
Matrix([[a, b], [c, d]])
Matrix([[d/(a*d - b*c), -b/(a*d - b*c)], [-c/(a*d - b*c), a/(a*d - b*c)]])
```

```python
from sympy import *
from sympy.matrices import Matrix

mat = Matrix(2,2,[1, 2, 3, 4]) # 2 x 2 matrix

print(mat)
print(mat**-1)
```

```
Matrix([[1, 2], [3, 4]])
Matrix([[-2, 1], [3/2, -1/2]])
```

## 矩阵转置

矩阵转置可以通过函数 `matrix.T` 实现。

```python
from sympy import *
from sympy.matrices import Matrix

a, b, c, d, e, f = symbols('a b c d e f')
mat = Matrix(2,3,[a, b, c, d, e, f]) # shape is 2 x 3

print(mat)
print(mat.T) # shape becomes 3 x 2
```

```
Matrix([[a, b, c], [d, e, f]])
Matrix([[a, d], [b, e], [c, f]])
```

## 矩阵行列式

矩阵的行列式可以通过函数 `matrix.det()` 返回。

```python
from sympy import *
from sympy.matrices import Matrix

a, b, c, d, e, f, g, h, i = symbols ('a, b, c, d, e, f, g, h, i')
mat = Matrix(3,3,[a, b, c, d, e, f, g, h, i])

print(mat)
print(mat.det())
```

```
Matrix([[a, b, c], [d, e, f], [g, h, i]])
a*e*i - a*f*h - b*d*i + b*f*g + c*d*h - c*e*g
```

# 二项式函数

通过以下代码可以获取带有二项式函数的帕斯卡三角形：

```python
from sympy import *

for a in range(9): # 9 rows
    print ([binomial(a,b) for b in range(a+1)])
```

```
[1]
[1, 1]
[1, 2, 1]
[1, 3, 3, 1]
[1, 4, 6, 4, 1]
[1, 5, 10, 10, 5, 1]
[1, 6, 15, 20, 15, 6, 1]
[1, 7, 21, 35, 35, 21, 7, 1]
[1, 8, 28, 56, 70, 56, 28, 8, 1]
```

## 斐波那契数列

```python
from sympy import *

print ([fibonacci(a) for a in range(20)]) # 20 values
```

```
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181]
```

# 集合

集合是元素的集合，是字符串、浮点数或两者的组合。

通过函数 `FiniteSet` 可以形成集合。

```python
from sympy import FiniteSet

a = 'Chemistry'
print(FiniteSet(*a)) # return the letters in alphabetical order
print(FiniteSet(*range(1,21,3))) # from 1 to 21 with step size of 3
```

```
{C, e, h, i, m, r, s, t, y}
{1, 4, 7, 10, 13, 16, 19}
```

## 集合的并集

```python
from sympy import FiniteSet
from sympy import Union

List1 = ['ZnO', 'FeO', 'MnO', 'NiO']
List2 = ['CuO', 'MnO', 'CoO']

a = FiniteSet(*List1)
b = FiniteSet(*List2)

print(Union(a, b))
```

```
{CoO, CuO, FeO, MnO, NiO, ZnO}
```

## 集合的交集

```python
from sympy import FiniteSet
from sympy import Intersection

List1 = [-1.43, 2.13, 3.14]
List2 = [2.13, 8.27, 0.11]

a = FiniteSet(*List1)
b = FiniteSet(*List2)

print(Intersection(a, b))
```

```
{2.13}
```

## 集合的对称差

获取集合中的非共同元素（对称差值）：

```python
from sympy import FiniteSet
from sympy import SymmetricDifference

List1 = ['ZnO', 'FeO', 'MnO', 'NiO']
List2 = ['CuO', 'MnO', 'CoO']

a = FiniteSet(*List1)
b = FiniteSet(*List2)

print(SymmetricDifference(a,b))
```

```
Union(Complement({CoO, CuO}, {FeO, NiO, ZnO}), Complement({FeO, NiO, ZnO}, {CoO, CuO}))
```

## 集合的补集

```python
from sympy import FiniteSet
from sympy import Complement

List1 = ['ZnO', 'FeO', 'MnO', 'NiO']
List2 = ['CuO', 'MnO', 'CoO']

a = FiniteSet(*List1)
b = FiniteSet(*List2)

print(Complement(a,b))
print(Complement(b,a))
```

```
Complement({FeO, NiO, ZnO}, {CoO, CuO})
Complement({CoO, CuO}, {FeO, NiO, ZnO})
```

## SymPy 在化学中的应用

虽然 SymPy 用于符号计算，但它在化学中的应用有限。它可用于与微分和积分相关的计算。以下部分将讨论一些与物理化学应用相关的示例。

# 通过 I 衍生物发酵形成 CH[3]COOH 的速率

反应速率（r）衡量反应物浓度的变化（确切地说，是浓度的降低）或产物浓度的变化（浓度的增加）随时间的变化。使用一阶微分导数，可以计算反应速率。

研究了在特定醋酸菌属下，由 C[6]H[12]O[6] 在有氧条件下形成 CH[3]COOH 的过程。记录了 AcOH 浓度（以 m.mol 为单位）随时间（以小时为单位）的增加，并在 *图 4.1* 中描述。以下图表描述了浓度（C）随时间（h）的变化，并符合方程：C = 0.0011h² + 3E-16h + 0.031。

估算 AcOH 的形成速率。请参考下图：

![](img/Figure-4.1.jpg)

**图 4.1：** AcOH 浓度随时间的变化

由于多项式拟合中第二项（3E-16h）的系数可以忽略不计，为简化起见，忽略此项，确定 AcOH 形成速率的方程为：C = 0.0011 h² + 0.031。

与浓度随时间变化相关的速率方程表示为：

![](img/c04eq-2.jpg)

```python
from sympy import *

h = symbols('h')
print(diff(0.0011*h**2 + 0.031, h))
```

```
0.0022*h
```

# 电化学电池中电荷的估算——定积分

在恒定电位模式下对具有不对称电极的电化学电池进行充电。电流随时间的变化在图中给出（*图 4.2*）。大约需要 12 小时才能达到约 150 mA 的恒定电流。估算 2 到 8 小时之间施加的电荷（以库仑为单位）。请参考下图：

![](img/Figure-4.2.jpg)

**图 4.2：** 在恒定电位模式下为电化学电池充电

从图中可以看出，充电速率符合方程：*mA = h² + 2h + 3*。

*电荷（Q）= 电流 × 时间，且 1 库仑（C）= 1 安培 × 1 秒*

通过使用定积分，可以通过以下表达式估算 2 到 8 小时之间的特定电荷：

![](img/206.jpg)

解为：

![](img/206a.jpg)

应用极限后：

![](img/206b.jpg)

因此，2 到 8 小时之间的电荷为 246 mA.h。

1 C = A.s 且 1A.h = 3600 A.s = 3600 C。

1 mA.h = 3.6 A.s = 3.6 C。

2 到 8 小时之间施加的电荷（以库仑为单位）为 246 × 3.6 = 885.6 C。

通过使用 2 和 8 之间的定积分，电荷可以以 mA.h 为单位返回。

```python
from sympy import *

h, Q = symbols('h Q')
print ("Integral value :",integrate(((h**2)+(2*h)+3))) # general output
print ("\n Charge in mA.h :", integrate(((h**2)+(2*h)+3), (h, 2, 8)))
# limits between 2 and 8
Q = integrate(((h**2)+(2*h)+3), (h, 2, 8)) * 3.6
print ("\nCharge in C :", Q)
```

```
Integral value : h**3/3 + h**2 + 3*h
Charge in mA.h : 246
Charge in C : 885.600000000000
```



# 反应的化学计量系数——矩阵行阶梯形

在第 2.16 节中，解释了如何使用基于矩阵的行阶梯形和线性方程组来配平化学方程式。与 NumPy 不同，在 SymPy 中实现由线性方程组构成的矩阵的简化行阶梯形既方便又直接。使用 SymPy 函数`rref`可以返回矩阵的行阶梯形。

四氯乙烯与氢氧化钙的反应如下：

`C[2]H[2]Cl[4] + Ca(OH)[2]` → `C[2]HCl[3] + CaCl[2] + H[2]O`

假设该反应的化学计量系数为：`x[1]`、`x[2]`、`x[3]`、`x[4]`和`x[5]`。

`x[1] C[2]H[2]Cl[4] + x[2] Ca(OH)[2]` → `x[3] C[2]HCl[3] + x[4] CaCl[2] + x[5] H[2]O`

根据元素的特定顺序，为这个原始方程式构建一个 5×5 矩阵。

元素顺序：1. C 2. H 3. Cl 4. Ca 5. O

![](img/c04eq-4.jpg)

各元素的线性方程为：

C: `2 x[1] = 2x[3]`

H: `2 x[1] + 2 x[2] = x[3] + 2x[5]`

Cl: `4 x[1] = 3 x[3] + 2x[4]`

Ca: `x[2] = x[4]`

O: `2 x[2] = x[5]`

因此，线性方程组为：

`2 x[1] + 0 x[2] – 2 x[3] – 0 x[4] – 0 x[5] = 0`

`2 x[1] + 2 x[2] – x[3] – 0 x[4] – 2 x[5] = 0`

`4 x[1] + 0 x[2] – 3 x[3] – 2 x[4] – 0 x[5] = 0`

`0 x[1] + x[2] – 0 x[3] – x[4] – 0 x[5] = 0`

`0 x[1] + 2 x[2] – 0 x[3] – 0 x[4] – x[5] = 0`

矩阵形式为：

![](img/c04eq-5.jpg)

```python
from sympy import *

M = Matrix([[2,0,2,0,0], [2,2,1,0,2],[4,0,3,2,0],[ 0,1,0,1,0], [0,2,0,0,1]])

print (M.rref()[0])
```

```
>>> Matrix([[1, 0, 0, 0, 1], [0, 1, 0, 0, 1/2], [0, 0, 1, 0, -1], [0, 0, 0, 1, -1/2], [0, 0, 0, 0, 0]])
```

输出的行阶梯形为：

![](img/c04eq-5a.jpg)

因此，观察到的化学计量系数`x[1]`、`x[2]`、`x[3]`和`x[4]`为：

`x[1] = 1` `x[2] = ½` `x[3] = – 1` `x[4] = – ½`

取绝对整数值，`x[1] = 2` `x[2] = 1` `x[3] = 2` `x[4] = 1`

要得到`x[5]`，将这些值代入任意一个线性方程：

O: `2 x[2] = x[5]`，因此，`x[5] = 2`

配平后的方程式为：

`2 C[2]H[2]Cl[4] + Ca(OH)[2]` → `2 C[2]HCl[3] + CaCl[2] + 2 H[2]O`

# 求解浓度的联立任意方程

一个假设反应`A + B → C`，其关于反应物和产物浓度`[A]`、`[B]`和`[C]`的任意方程为：`3[A] + [B] = 2[C]`。

如果`[A]`减少到初始浓度的三分之一，同时`[B]`增加到初始浓度的五倍，那么`[C]`增加到初始值的 3 倍。推导出反应物浓度相对于`[C]`的关系式。

如果`[A]`变为`[A]`，`[B]`变为`5[B]`，那么`[C]`变为`3[C]`。

基于此，浓度的任意方程为：

方程 1：`3[A] + [B] = 2[C]` 方程 2：`[A] + 5 [B] = 6[C]`

可以使用`nonlinsolve`函数求解这两个方程，得到`[A]`和`[B]`关于`[C]`的表达式。

```python
from sympy import *

A, B, C = symbols('A B C')

print(nonlinsolve([Eq(3*A + B, 2*C), Eq(A + 5*B, 6*C)], (A, B)))
```

```
>>> {(2*C/7, 8*C/7)}
```

因此，拟合关系式关于`[C]`为：

![](img/c04eq-6.jpg)

# 获取[A]和[B]的数值

```python
from sympy import *

A, B = symbols('A B ')

print(nonlinsolve([Eq(3*A + B, 2), Eq(A + 5*B, 6)], (A, B)))
```

```
>>> {(2/7, 8/7)}
```

# 平衡反应与二次方程

使用二次方程，可以计算平衡常数以及平衡时反应物和产物的浓度，该概念在第 2.18 节中解释。

二次方程的形式为：`ax² + bx + c = 0`，

其中‘a’、‘b’和‘c’是常数，且`a ≠ 0`。

该二次方程的解表示为：

![](img/c04eq-7.jpg)

使用 SymPy 函数`solve`，可以像 NumPy 中使用`np.roots`一样计算二次方程的根。

在 450°C 的平衡反应`H[2] + I[2] = 2 HI`中，平衡常数`K`约为 64。如果`H[2]`的初始浓度为 6 摩尔每升，`I[2]`为 3 摩尔每升，计算平衡时`H[2]`、`I[2]`和`HI`的浓度。

给定数据汇总在表 4.1 中：

| **浓度** | `H[2]` (mol. L^(–1)) | `I[2]` (mol. L^(–1)) | `2 HI` (mol. L^(–1)) |
| :--- | :--- | :--- | :--- |
| **初始** | 6 | 3 | 0 |
| **平衡时** | `(6 – x)` | `(3 – x)` | `2 x` |

**表 4.1：** `H[2]`、`I[2]`和`HI`的平衡浓度

在平衡时，`K[C]`与`H[2]`、`I[2]`和`HI`的浓度关系为：

![](img/c04eq-8.jpg)

`4x² = 64 × (18 – 9x + x²)`

将此方程除以 4，得到`x² = 16 × (18 – 9x + x²)`

或`x² = 288 – 144x + 16x²`

整理各项后，`–15 x² = 288 – 144x`。

或，`15 x² = – 288 + 144x`

`15 x² – 144x + 288 = 0`

因此，该方程是二次形式：`ax² + bx + c = 0`；其中`a = 15`，`b = –144`，`c = 288`。

将这些值代入二次方程，

![](img/c04eq-9.jpg)

因此，有两个可能的‘x’值，即平衡时`HI`的浓度。但从逻辑上看，6.7596 这个值是不可能的，因为它相对于反应物的初始浓度来说非常高，因此‘x’的可能值是 2.8404 mol.L^(–1)。

由此，平衡时`H[2]`、`I[2]`和`HI`的浓度值为：

`[H[2]] = (6 – x) = (6 – 2.8404) = 3.1596 mol.L^(–1).`

`[I[2]] = (3 – x) = (3 – 2.8404) = 0.1596 mol.L^(–1)`

`[HI] = 2 x = 2 ×2.8404 = 5.6808 mol.L^(–1)`

```python
from sympy import Symbol, solve

from sympy import Float # To convert rational value to float

x = Symbol('x')

Q = (15*x**2)-144*x + 288

a = solve(Q, dict = False)

print(a)

print('\n x :', float(a[0])) # To separate the first value from list

print('\n x :', float(a[1]))

print('\n[H2] :', (6-float(a[0])))

print('\n[I2] :', (3-float(a[0])))

print('\n[HI] :', (2*float(a[0])))
```

```
>>> [24/5 - 4*sqrt(6)/5, 4*sqrt(6)/5 + 24/5]

x : 2.8404082057734574

x : 6.759591794226543

[H2] : 3.1595917942265426

[I2] : 0.15959179422654257

[HI] : 5.680816411546915
```

# 结论

本节总结了 SymPy 在微分和积分计算中的核心功能，用于通过二次方程形式的系数计算各种化学和电化学动力学及平衡参数。

# 加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 5 章

# 使用 Matplotlib 交互式绘制物理化学数据

# 引言

本章重点介绍图形绘制函数的核心，并包含用于绘图和子图的 GUI 工具。内容涵盖了基于热力学和电化学参数的条形图和饼图，优化了字体、图例、标记、刻度线等绘图样式以及基本的绘图函数。

# 结构

*   为什么选择 Matplotlib

*   二维线图

*   优化标记样式

*   优化线条样式

*   字体样式

*   网格线

*   刻度线

*   刻度间隔

*   子图

*   图表中的多数据集

*   数据图例

*   条形图

*   热力学参数的条形图

*   饼图——电沉积 Ni-Co 磁性合金的组成

# 为什么选择 Matplotlib

Matplotlib 是 Python 库，用于将数据点绘制为静态或交互式图形，并具有平移和缩放功能。它可以生成专业且符合出版标准的图形用户界面图像/图表。提供了不同的绘图样式，并且创建的图表可以导出为不同的文件格式，如.png、.pdf、.eps、.jpeg、.tiff、.pgf、.ps、.svg 等。

Matplotlib 可以通过 pip 命令安装：`pip install matplotlib`。conda 安装的命令是：`conda install matplotlib`。



# 二维折线图

可以在 Python IDLE 中导入 Matplotlib，方式为：`import matplotlib.pyplot as plt`，函数 `plt.plot()` 会根据输入的坐标轴数据创建一条（默认）折线图。通过 `plt.xlabel("Label x–axis")` 和 `plt.ylabel("Label y–axis")` 可以为 x 轴和 y 轴添加标签，`plt.show()` 可以打印出图表。以下代码演示了如何打印如 *图 5.1* 所示的二维折线图。

```python
import matplotlib.pyplot as plt
time = [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
Temperature = [21, 27, 33, 44, 58, 69, 72, 82, 90, 97]
plt.plot(time, Temperature); plt.xlabel("Time (s)"); plt.ylabel("Temperature (C)")
plt.show()
```

![](img/Figure-5.1.jpg)

**图 5.1：** 温度-时间图

打印出的图表可以缩放、保存，并且可以通过图表底部的工具来配置绘图区域或绘图样式（*图 5.2*）：

![](img/Figure-5.2.jpg)

**图 5.2：** Matplotlib 的工具

```python
# 如果‘x’和‘y’数据点的数量不相等，则会返回错误。
import matplotlib.pyplot as plt
time = [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]   # 10 个点
Temperature = [21, 27, 33, 44, 58, 69, 72, 82, 90]  # 9 个点
plt.plot(time, Temperature)
plt.xlabel("Time (s)"); plt.ylabel("Temperature (C)")
plt.show()
```

```
>>> Traceback (most recent call last):
  File "C:\Users\…name.py", line 4, in <module>
    plt.plot(time, Temperature)
  File "C:\Users\,,,\lib\site-packages\matplotlib\pyplot.py", line 2757, in plot
    return gca().plot(
…  File "C:\Users\…\lib\site-packages\matplotlib\axes\_base.py", line 312, in __call__
    yield from self._plot_args(this, kwargs)
  File "C:\…\lib\site-packages\matplotlib\axes\_base.py", line 498, in _plot_args
    raise ValueError(f"x and y must have same first dimension, but "
ValueError: x and y must have same first dimension, but have shapes (10,) and (9,)
```

# 优化标记样式

使用关键字 `marker`，可以用特定符号标记每个点。有不同类型的标记形状可用，并且可以通过 `markersize=value` 修改标记的大小。

这在下面的 *图 5.3* 中进行了说明：

```python
import matplotlib.pyplot as plt
time = [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]; Temperature = [21, 27, 33, 44, 58, 69, 72, 82, 90, 97]
plt.plot(time, Temperature, marker = '+', markersize = 8) # 标记 '+'，大小为 8。
# markersize = 8 也可以写成 ms = 8。
plt.xlabel("Time (s)"); plt.ylabel("Temperature (C)")
plt.show()
```

![](img/Figure-5.3.jpg)

**图 5.3：** 带数据标记的温度-时间图

一些内置的标记符号有：

`'o' '*' '.'` `',' 'x' 'X' '+' 'P' 's' 'D' 'd' 'p' 'H' 'h' 'v' '^' '<' '>' '1' '2' '3' '4' '|' '_'`

标记填充颜色和标记边缘颜色分别通过关键字 `mfc` 和 `mec` 固定。

大约有 140 种颜色名称可用，也可以使用十六进制颜色代码。

以下代码及其相应的输出如 *图 5.4* 所示：

```python
import matplotlib.pyplot as plt
time = [10, 30, 50, 70, 90, 110, 130]
Concentration = [0.11, 0.13, 0.31, 0.34, 0.41, 0.60, 0.95]
plt.plot(time, Concentration, marker = '<', ms = 11, mfc = 'yellow', mec = 'red')
# mfc – 标记填充颜色，mec – 标记边框颜色
plt.xlabel("Time (min.)"); plt.ylabel("Concentration (mol.)")
plt.show()
```

![](img/Figure-5.4.jpg)

**图 5.4：** 使用预定义标记样式的浓度与时间关系图

# 优化线条样式

线条样式（宽度）、线条颜色及其属性可以通过特定关键字进行修改。使用 `linestyle = 'dotted'`，线条样式变为点线。默认情况下是 `linestyle = 'solid'`。

可用的线条样式有：

`'solid' (默认)  '-'`

`'dotted' ':'`

`'dashed' '- -'`

`'dashdot' '- .'`

`'None'`

线条宽度可以修改为 `linewidth = 'value'`。类似地，线条颜色可以修改为 `color = 'color_name'`。有 140 种颜色可用，也可以给出十六进制代码。以下图表基于电导滴定酸碱滴定，演示了这些功能。

以下代码显示了线条和数据格式，以及 *图 5.5* 中相应的输出窗口。

```python
import matplotlib.pyplot as plt
Vol_NaOH = [2.5, 5.0, 7.5, 10.0, 12.5, 15.0, 17.5, 20.0]
Conductance = [43.1, 40.1, 33.3, 28.5, 21.4, 15.6, 27.8, 33.3]
plt.plot(Vol_NaOH, Conductance, marker = 'o', color = 'DarkRed', linestyle = 'dashed', linewidth = '7', ms = 14, mfc = 'yellow', mec = 'Blue')
plt.xlabel("Volume of NaOH (ml)"); plt.ylabel("Specific conductance (S/cm)")
plt.show()
```

![](img/Figure-5.5.jpg)

**图 5.5：** 电导滴定的绘图样式格式化

# 字体样式

字体系列、字体大小、标签和坐标轴的颜色以及图表的标题都可以从默认设置进行修改。通过为每种字体样式创建一个唯一的字典 `fontdict`，可以获取所需的字体、字体大小和颜色。通过使用 `loc = ‘center’`，标签的位置可以居中，或者对于 x 轴保持在右侧或左侧，对于 y 轴保持在顶部或底部。

```python
import matplotlib.pyplot as plt
# 用于图表中字体样式的字典。
font_1 = {'family':'Arial','color':'red','size':16}
font_2 = {'family':'Courier New','color':'blue','size':16}
font_3 = {'family':'Georgia','color':'Green','size':21}
Vol_NaOH = [2.5, 5.0, 7.5, 10.0, 12.5, 15.0, 17.5, 20.0]
Conductance = [43.1, 40.1, 33.3, 28.5, 21.4, 15.6, 27.8, 33.3]
plt.plot(Vol_NaOH, Conductance, marker = '<', color = 'blue', linestyle = 'dashdot', linewidth = '4', ms = 11, mfc = 'yellow', mec = 'Red')
# loc 用于标签的位置
plt.xlabel("Volume of NaOH (ml)", fontdict = font_1, loc = 'right');
plt.ylabel("Conductance, m.mho/cm", fontdict = font_2, loc = 'top')
# 图表的标题
plt.title("Conductometric Acid-Base Titration", fontdict = font_3, loc = 'center')
plt.show()
```

下面的 *图 5.6* 显示了图表的输出。

![](img/Figure-5.6.jpg)

**图 5.6：** 电导滴定的坐标轴样式格式化

# 网格线

与数据点的线条一样，网格线的样式、大小和颜色可以设置为与默认值不同的值。网格线可以通过 `plt.grid()` 显示。可以为‘x’和‘y’轴的网格设置不同的设置。

*图 5.7* 显示了带有网格线的图表。

```python
import matplotlib.pyplot as plt
font_1 = {'family':'Arial','color':'red','size':16}
font_2 = {'family':'Courier New','color':'blue','size':16}
font_3 = {'family':'Georgia','color':'Green','size':21}
Vol_NaOH = [2.5, 5.0, 7.5, 10.0, 12.5, 15.0, 17.5, 20.0]
Conductance = [43.1, 40.1, 33.3, 28.5, 21.4, 15.6, 27.8, 33.3]
plt.plot(Vol_NaOH, Conductance, marker = '<', color = 'blue', linestyle = 'dashdot', linewidth = '4', ms = 11, mfc = 'yellow', mec = 'Red')
plt.xlabel("Volume of NaOH (ml)", fontdict = font_1, loc = 'right');
plt.ylabel("Conductance, m.mho/cm", fontdict = font_2, loc = 'top')
plt.title("Conductometric Acid-Base Titration", fontdict = font_3, loc = 'center')
# x 轴的网格值
plt.grid(axis = 'x', color = 'brown', linestyle = 'solid', linewidth = '1')
# y 轴的网格值
plt.grid(axis = 'y', color = 'green', linestyle = 'dotted', linewidth = '2')
plt.show()
```

![](img/Figure-5.7.jpg)

**图 5.7：** 带有网格线的电导滴定图

# 刻度线



通过 `plt.tick_params()` 可以修改‘x’和‘y’轴上刻度线的默认属性。刻度标签相对于方向的位置（如旋转角度）也可以修改，刻度线的宽度和长度同样可以调整。类似地，使用 `plt.axis_ticks()` 也可以修改字体样式的默认值。特定刻度样式及其对应输出的代码示例见 *图 5.8*。

```python
import matplotlib.pyplot as plt

font_1 = {'family':'Arial','color':'red','size':16}
font_2 = {'family':'Courier New','color':'blue','size':18}
font_3 = {'family':'Georgia','color':'Green','size':21}

Vol_NaOH = [2.5, 5.0, 7.5, 10.0, 12.5, 15.0, 17.5, 20.0]
Conductance = [43.1, 40.1, 33.3, 28.5, 21.4, 15.6, 27.8, 33.3]

plt.grid(axis = 'x', color = 'brown', linestyle = 'solid', linewidth = '1')
plt.grid(axis = 'y', color = 'green', linestyle = 'dotted', linewidth = '2')

plt.plot(Vol_NaOH, Conductance, marker = '<', color = 'blue', linestyle = 'dashdot', linewidth = '4', ms = 11, mfc = 'yellow', mec = 'Red')

plt.xlabel("Volume of NaOH (ml)", fontdict = font_1, loc = 'right', fontweight = "bold");
plt.ylabel("Conductance, m.mho/cm", fontdict = font_2, loc = 'top', fontweight = "bold")
plt.title("Conductometric Acid-Base Titration", fontdict = font_3, loc = 'center', fontweight = "bold")

# Direction types in, out, inout
# in for inside the plot area. Similar to inside in MS Excel
# out for outside the plot area. Similar to outside in MS Excel
# inout is similar to cross in MS Excel
# width value, fixes the width of the tick.

plt.tick_params(axis = "x", direction = "out", length = 14, width = 8, color = "orange", labelrotation = 45)
plt.tick_params(axis = "y", direction ="inout",length = 7, width = 7, color = "black", labelrotation = 40)

# font styles can also be modified.
# Note: fontweight = "bold" is used for bold fonts.

plt.xticks(family = 'Courier New', color = 'blue', fontsize = 16, fontweight = "bold")
plt.yticks(family = 'Arial', color = 'red', fontsize = 16, fontweight = "bold")

plt.show()
```

![](img/Figure-5.8.jpg)

**图 5.8：** 指定刻度选项的电导滴定图

# 刻度间隔

Matplotlib 会自动设置坐标轴的刻度间隔，但可以通过 `axisticks(range(minimum, maximum, interval))` 进行修改。以下代码演示了刻度间隔的设置，输出结果见 *图 5.9*。

```python
import matplotlib.pyplot as plt

font_1 = {'family':'Arial','color':'red','size':16}
font_2 = {'family':'Courier New','color':'blue','size':18}
font_3 = {'family':'Georgia','color':'Green','size':21}

Vol_NaOH = [0, 2.5, 5.0, 7.5, 10.0, 12.5, 15.0, 17.5, 20.0]
Conductance = [44.1, 41.3, 40.1, 33.3, 28.5, 21.4, 15.6, 27.8, 33.3]

plt.grid(axis = 'x', color = 'brown', linestyle = 'solid', linewidth = '1')
plt.grid(axis = 'y', color = 'green', linestyle = 'dotted', linewidth = '2')

plt.plot(Vol_NaOH, Conductance, marker = '<', color = 'blue', linestyle = 'dashdot', linewidth = '4', ms = 11, mfc = 'yellow', mec = 'Red')

plt.xlabel("Volume of NaOH (ml)", fontdict = font_1, loc = 'right', fontweight = "bold");
plt.ylabel("Conductance, m.mho/cm", fontdict = font_2, loc = 'top', fontweight = "bold")
plt.title("Conductometric Acid-Base Titration", fontdict = font_3, loc = 'center', fontweight = "bold")

plt.tick_params(axis = "x", direction = "in", length = 14, width = 8, color = "orange", labelrotation = 45)  # direction kept as in
plt.tick_params(axis = "y", direction ="inout",length = 13, width = 7, color = "black", labelrotation = 40) # length is changed to 13

plt.xticks(family = 'Courier New', color = 'blue', fontsize = 16, fontweight = "bold")
plt.yticks(family = 'Arial', color = 'red', fontsize = 16, fontweight = "bold")

# x-axis tick Minimum 0 to 21 with an interval of 3.
plt.xticks(range(0,24,3))
# y-axis tick Minimum 10 to 50 with an interval of 5.
plt.yticks(range(10,55,5))

plt.show()
# Note the plot for the change in the plt.tick_params
```

![](img/Figure-5.9.jpg)

**图 5.9：** 指定刻度间隔的电导滴定图

# 子图

使用 `subplot()` 函数可以在单个图形中绘制多个子图。

基本语法为 `subplot(行数, 列数, 当前子图位置)`。

因此，`subplot(1, 2, 2)` 表示图形有 1 行 2 列，当前子图位于第 2 列。

每个子图的标题和坐标轴可以单独优化标记样式、字体样式和颜色。

使用 `suptitle()` 函数可以为所有子图添加一个共同的总标题。

以下代码演示了温度和浓度对速率常数的影响，子图的输出结果见 *图 5.10*。

```python
import matplotlib.pyplot as plt

font_1 = {'family':'Arial','color':'blue','size':10}
font_2 = {'family':'Times New Roman','color':'red','size':13}
font_3 = {'family':'Georgia','color':'brown','size':13}

# x & y data for plot 1
Temperature = [10, 20, 30, 40, 50]
Rate_constant = [0.9, 1.1, 1.3, 2.1, 2.3]

plt.subplot(1, 2, 1)
# Entire plot has 1 row, 2 columns and this is the first (1) plot in I coloumn.
plt.plot(Temperature, Rate_constant, marker = '>', color = 'blue', linestyle = 'dotted', linewidth = '3', ms = 11, mfc = 'white', mec = 'Black')

plt.grid(axis = 'x', color = 'blue', linestyle = 'dotted', linewidth = '1')
plt.grid(axis = 'y', color = 'red', linestyle = 'dotted', linewidth = '1')

plt.xlabel("Temperature (C)", fontdict = font_2, loc = 'right', fontweight = "bold");
plt.ylabel("Rate Constant (/min.)", fontdict = font_1, loc = 'center', fontweight = "bold")
plt.title("Effect of Temperature", fontdict = font_3, loc = 'center', fontweight = "bold")

plt.tick_params(axis = "x", direction = "out", length = 10, width = 7, color = "blue", labelrotation = 30)
plt.tick_params(axis = "y", direction ="in",length = 10, width = 7, color = "red", labelrotation = 30)

plt.xticks(family = 'Courier New', color = 'red', fontsize = 9, fontweight = "bold")
plt.yticks(family = 'Arial', color = 'blue', fontsize = 9, fontweight = "bold")

# x & y data for plot 2
Concentration = [0.1,0.2,0.3,0.4,0.5]
Rate_const = [2.1, 2.3, 2.8, 3.1, 3.3]

plt.subplot(1, 2, 2)
# Entire plot has 1 row, 2 columns and this is the second (2) plot in II coloumn.
plt.plot(Concentration, Rate_const, marker = 'o', color = 'red', linestyle = 'dashdot', linewidth = '4', ms = 11, mfc = 'yellow', mec = 'Red')

plt.grid(axis = 'x', color = 'red', linestyle = 'dotted', linewidth = '2')
plt.grid(axis = 'y', color = 'blue', linestyle = 'dotted', linewidth = '2')

plt.xlabel("Concentration (M)", fontdict = font_1, loc = 'center', fontweight = "bold");
plt.ylabel("Rate Constant (/min.)", fontdict = font_2, loc = 'top', fontweight = "bold")
plt.title("Effect of Concentration", fontdict = font_3, loc = 'center', fontweight = "bold")

plt.tick_params(axis = "x", direction = "inout", length = 9, width = 7, color = "red", labelrotation = 45)
plt.tick_params(axis = "y", direction ="inout",length = 9, width = 7, color = "blue", labelrotation = 45)

plt.xticks(family = 'Arial', color = 'blue', fontsize = 9, fontweight = "bold")
plt.yticks(family = 'Courier New', color = 'red', fontsize = 9, fontweight = "bold")

# Super title for the two plots
plt.suptitle("Effect of Temperature and Concentration on Rate constant",family = 'Verdana', color = 'Violet', fontsize = 14, fontweight = "bold")

plt.show()
```

![](img/Figure-5.10.jpg)

**图 5.10：** 温度和浓度对速率常数的影响



# 在单个图表中绘制多个数据集

使用 `plt.plot()` 函数，可以在单个图表中绘制多组 'x' 和 'y' 数据集。

以下代码展示了温度对速率常数的影响，并将其绘制在单个图表中（参见图 5.11）。

```python
import matplotlib.pyplot as plt

font_1 = {'family':'Courier New','color':'red','size':16}
font_2 = {'family':'Times New Roman','color':'blue','size':16}
font_3 = {'family':'Verdana','color':'brown','size':18}

# 数据集 1
Temperature1 = [10, 20, 30, 40, 50]; Rate_const1 = [0.9, 1.1, 1.3, 2.1, 2.3]
plt.plot(Temperature1, Rate_const1, marker = '>', color = 'blue', linestyle = 'dotted', linewidth = '3', ms = 15, mfc = 'white', mec = 'red')

# 数据集 2
Temperature2 = [5, 10, 15, 20, 25]; Rate_const2 = [2.1, 2.3, 2.8, 3.1, 3.3]
plt.plot(Temperature2, Rate_const1, marker = '<', color = 'green', linestyle = 'dashed', linewidth = '4', ms = 15, mfc = 'red', mec = 'white')

plt.grid(axis = 'x', color = 'blue', linestyle = 'dotted', linewidth = '1')
plt.grid(axis = 'y', color = 'red', linestyle = 'dotted', linewidth = '1')

plt.xlabel("Temperature (C)", fontdict = font_2, loc = 'right', fontweight = "bold");
plt.ylabel("Rate Constant (/min.)", fontdict = font_1, loc = 'center', fontweight = "bold")
plt.title("Effect of Temperature on Rate constants", fontdict = font_3, loc = 'center', fontweight = "bold")

plt.tick_params(axis = "x", direction = "out", length = 11, width = 6, color = "blue", labelrotation = 30)
plt.tick_params(axis = "y", direction ="inout",length = 11, width = 6, color = "red", labelrotation = 90)

plt.xticks(family = 'Courier New', color = 'red', fontsize = 14, fontweight = "bold")
plt.yticks(family = 'Arial', color = 'blue', fontsize = 14, fontweight = "bold")

plt.show()
```

![](img/Figure-5.11.jpg)

**图 5.11：** 温度对速率常数的影响

# 数据图例

可以使用 `plt.legend.` 设置图表中特定位置的图例及其字体样式。

以下代码演示了如何在图表中添加图例（参见图 5.12）。

```python
import matplotlib.pyplot as plt
import matplotlib.font_manager as font      # 导入字体管理器

# 使用字体管理器设置字体样式，而非使用字典。
font1 = font.FontProperties(family = 'Courier New', weight = 'bold', style = 'italic', size = 16)
font2 = font.FontProperties(family = 'Verdana', weight = 'bold', style = 'normal', size = 14)
font3 = font.FontProperties(family = 'Georgia', weight = 'bold', style = 'italic', size = 21)
font4 = font.FontProperties(family = 'Arial', weight = 'bold', style = 'normal', size = 13)

# 数据集 1
Temperature1 = [10, 20, 30, 40, 50]; Rate_const1 = [0.9, 1.1, 1.3, 2.1, 2.3]
# 数据集 2
Temperature2 = [5, 10, 15, 20, 25]; Rate_const2 = [2.1, 2.3, 2.8, 3.1, 3.3]

# 为每个数据集的图例指定标签。
plt.plot(Temperature1, Rate_const1,label = "Press. = 2 atm.", marker = '<', ms = 13, mfc = 'brown', mec = 'white', linestyle = 'dotted', linewidth = '2', color = 'blue')
plt.plot(Temperature2, Rate_const2,label = "Press. = 0.5 atm.", marker = 'o', ms = 10, mfc = 'yellow', mec = 'DarkRed',linestyle = 'dashed', linewidth = '3', color = 'red')

plt.grid(axis = 'x', color = 'blue', linestyle = 'dotted', linewidth = '1')
plt.grid(axis = 'y', color = 'red', linestyle = 'dashed', linewidth = '1')

# 字体属性
plt.xlabel("Temperature (C)", color = 'blue', loc = 'right', font = font1)
plt.ylabel("Rate Constant (/min.)", color = 'red', loc = 'center', font = font2)
plt.title("Effect of Temperature on Rate constants", color = 'green', loc = 'center', font = font3)

plt.tick_params(axis = "x", direction = "inout", length = 13, width = 6, color = "blue", labelrotation = 30)
plt.tick_params(axis = "y", direction = "in",length = 13, width = 6, color = "red", labelrotation = 90)

plt.xticks(family = 'Courier New', color = 'red', fontsize = 14, fontweight = "bold")
plt.yticks(family = 'Arial', color = 'blue', fontsize = 14, fontweight = "bold")

# 图例的位置和字体属性
# 位置设置为右上角，属性设置为 font4
plt.legend(loc = 'upper right', prop = font4)

plt.show()
```

![](img/Figure-5.12.jpg)

**图 5.12：** 不同压力下温度对速率常数的影响

# 柱状图

可以使用 `.bar(x, y)` 或 `.barh(x, y)` 函数绘制垂直或水平柱状图。

以下展示了不同摩尔质量化合物的蒸气压随温度变化的垂直柱状图，输出图表见图 5.13。

```python
import matplotlib.pyplot as plt
import matplotlib.font_manager as font      # 导入字体管理器

molar_mass = [111.3, 231.4, 333.1, 131.4]
vapor_pres1 = [1.34, 2.41, 1.01, 0.99]; vapor_pres2 = [2.31, 2.87, 1.43, 1.44]

# 使用字体管理器设置字体样式
font1 = font.FontProperties(family = 'Courier New', weight = 'bold', style = 'italic', size = 16)
font2 = font.FontProperties(family = 'Verdana', weight = 'bold', style = 'normal', size = 14)
font3 = font.FontProperties(family = 'Georgia', weight = 'bold', style = 'italic', size = 21)
font4 = font.FontProperties(family = 'Arial', weight = 'bold', style = 'normal', size = 13)

plt.bar(molar_mass,vapor_pres1, width = 15, color = 'b', label = "Temp. 30 C" )
plt.bar(molar_mass,vapor_pres2, width = 5, color = 'r', label = "Temp. 40 C" )

plt.xlabel("Molar mass", color = 'blue', loc = 'right', font = font1)
plt.ylabel("Vapor Pressure (atm.)", color = 'red', loc = 'top', font = font2)
plt.title("Vapor pressure data", color = 'green', loc = 'center', font = font3)
plt.legend(loc = 'upper right', prop = font4)

plt.show()
```

![](img/Figure-5.13.jpg)

**图 5.13：** 蒸气压随温度变化的垂直柱状图

如果数据集包含混合的字符串和浮点数分量，与传统的折线图相比，x 轴为字符串数据的垂直柱状图能更清晰地展示相关性。

# 热力学参数柱状图

以下代码演示了各种无机化合物的核心热力学参数（如焓变 (dH)、熵变 (dS) 和自由能变 (dG)）数据之间的相关性。

```python
import numpy as np          # 导入 NumPy
import matplotlib.pyplot as plt
import matplotlib.font_manager as font     # 导入字体管理器

font1 = font.FontProperties(family = 'Courier New', weight = 'bold', style = 'normal', size = 13)

# y 轴数据（柱子的高度）
Enthalpy = [-127.1, -635.1, -99.9, -350.9, -410.9, 7.1, -348.3]
Entropy = [96.2, 38.2, 60.3, 74.1, 72.4, 225.7, 43.6]
Free_energy = [-109.8, -603.5, -100.4, -341.6, -384.0,-24.3, -318.3]

# 柱子宽度
W = 0.2

# 沿 x 轴的柱子位置
H = np.arange(len(Enthalpy))  # H – 焓
S = H + W      # S – 熵
G = S + W      # G – 自由能

plt.bar(H, Enthalpy, color ='b', width = W, edgecolor ='w', label = 'Enthalpy')
plt.bar(S, Entropy, color ='r', width = W, edgecolor ='w', label = 'Entropy')
plt.bar(G, Free_energy, color ='g', width = W, edgecolor ='w', label ='Free Energy')

plt.title("Thermodynamic data for compounds", loc = 'center', family = 'Georgia', color = 'g', fontsize = 21, fontweight = "bold")

# 优化 x 轴刻度
plt.xlabel('Compounds', family = 'Arial',fontweight ='bold', fontsize = 20, color = 'b',)
plt.ylabel('dH, dS, dG', family = 'Arial', fontweight ='bold', fontsize = 17, color = 'r')

plt.xticks([n + W for n in range(len(Enthalpy))], ['AgCl', 'CaO', 'FeS', 'LiBr', 'NaCl','SiF', 'ZnO'])
plt.xticks(family = 'Verdana', color = 'b', fontsize = 15, fontweight = "bold")
```



`plt.yticks(family = 'Times New Roman', color = 'r', fontsize = 18, fontweight = "bold")`

`plt.tick_params(axis = "x", direction = "inout", length = 13, width = 6, color = "r", labelrotation = 45)`

`plt.tick_params(axis = "y", direction = "inout", length = 13, width = 6, color = "b", labelrotation = 90)`

`plt.legend(loc = 'lower right', prop = font1)`

`plt.show()`

`>>>`

绘图输出如 *图 5.14* 所示：

![](img/Figure-5.14.jpg)

**图 5.14：** 不同化合物的热力学参数相关性

# 饼图 – 电沉积镍钴磁性合金的组成

可以使用 `plot.pie()` 函数绘制饼图。

在制造耐腐蚀镍钴磁性合金的电化学沉积中，沉积物的组成如 *表 5.1* 所示：

| **金属** | **重量 (mg)** | **重量百分比 (Wt. %)** |
| :--- | :--- | :--- |
| Mn | 14.1 | 6.73 |
| Co | 72.8 | 34.75 |
| Ni | 78.2 | 37.33 |
| Zn | 33.3 | 15.89 |
| Fe | 11.1 | 5.3 |
| **总计** | **209.5** | **100** |

**表 5.1：** 电沉积合金中元素的重量百分比

以下代码展示了该合金组成的饼图绘制，输出结果见 *图 5.15*。

![](img/Figure-5.15.jpg)

**图 5.15：** 合金中元素的重量百分比

```python
import matplotlib.pyplot as plt

Metals = ['Mn', 'Co', 'Ni', 'Zn', 'Fe']; Wt = [14.1, 72.8, 78.2, 33.3, 11.1]
clr = ["Beige", "aqua", "pink", "SpringGreen", 'yellow']
explode1 = [0.2, 0.05, 0.15, 0.1, 0]  # explode function to separate the components
#autopct function to get the percentage values
plt.pie(Wt, labels = Metals, autopct = '%1.2f%%', textprops={'fontsize':14, 'family': 'Georgia', 'fontweight': "bold",'color' : "b"  }, colors = clr, explode = explode1, shadow = True)
plt.title("Composition of electrodeposited Ni-Co magnetic alloy", loc = 'center', family = 'Courier New', color = 'DarkRed', fontsize = 15, fontweight = "bold")
plt.show()
```

`>>>`

未使用 explode 函数的饼图输出如 *图 5.16* 所示。

![](img/Figure-5.16.jpg)

**图 5.16：** 元素重量百分比的饼图（未使用 explode 函数）

# 结论

本章介绍了绘图函数以及如何优化图表的坐标轴样式、字体、网格线、刻度标记样式以及绘图线条等。同时阐述了创建子图和饼图的基础知识。

# 加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/dis.jpg)

# 第 6 章

# RDKit 化学信息学入门

# 引言

本章简要介绍化学信息学工具包 RDKit。内容涵盖化合物的关键结构特征、从 SMILES 数据和 `.mol` 文件获取分子结构、SMILES 与 `.mol` 格式的相互转换，以及分子结构的绘制/导出。还包括从化学供应商的**结构数据文件**（`.sdf`）中获取原子数量、键的性质、环大小和结构数据的编码。同时也介绍了分子立体化学符号的绘制。

# 结构

*   RDKit 的安装与导入

*   从 SMILES 获取化学结构

*   从 .mol 文件获取分子结构

*   .mol 转换为 SMILES

*   SMILES 的 Kekule 形式

*   SMILES 转换为 .mol 块

*   将 .mol 保存到本地目录

*   获取原子数量

*   获取单个原子

*   获取键类型

*   环中的位置（布尔值）

*   环大小（布尔值）

*   处理 .sdf 格式

*   分子中的立体化学符号

*   高亮显示键和原子

# RDKit 的安装与导入

它是一个开源的化学信息学工具包，用于分析化合物的结构特征。可以通过 pip 命令安装：`pip install rdkit`，并通过命令 `from rdkit import Chem` 导入。本节讨论 rdkit 的基础知识，不涉及高级功能。本节概述了 rdkit 在默认 Python IDLE 中的基本函数。

# 从 SMILES 获取化学结构

SMILES 代表简化分子线性输入规范，它使用 ASCII 字符串以线性符号表示分子结构。SMILES 可以导入到分子结构绘制/编辑计算机程序中。一些分子的 SMILES 结构列于 *表 6.1*：

![](img/238.jpg)![](img/239.jpg)![](img/240.jpg)

**表 6.1：** 分子的 SMILES 符号

# 从 SMILES 生成结构

```python
from rdkit import Chem
from rdkit.Chem import Draw

smiles = input("Enter SMILES notation:  ")
smiles = str(smiles)
struc = Chem.MolFromSmiles(smiles)
Draw.MolToFile(struc,'molecule.png')  # saved externally as molecule.png
```

`>>>`

`Enter SMILES notation:  NC(Cc1ccccc1)C(=O)O`

`输出为苯丙氨酸结构，文件名为 'molecule.png'：`

# 分子结构输出如 *图 6.1* 所示。

![](img/Figure-6.1.jpg)

**图 6.1：** 苯丙氨酸

# 从 .mol 文件获取分子结构

`.mol` 文件是一种文本文件形式，包含分子的结构信息。由于本书不涉及 `.mol` 文件各部分和组件的详细解释，此处给出了由 ACD ChemSketch 绘制的鸟嘌呤分子的 `.mol` 文件格式。

```
ACD/Labs11012219032D
11 12  0  0  0  0  0  0  0  0  1 V2000
15.7363   -9.1498    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
15.7363  -10.4798    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
16.8882   -8.4848    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
16.8882  -11.1448    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0
18.0400   -9.1498    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0
18.0400  -10.4798    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
14.4714  -10.8909    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0
13.6897   -9.8148    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
14.4713   -8.7388    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0
19.1918  -11.1448    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0
16.8882   -7.1548    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
1  3  1  0  0  0  0
2  4  1  0  0  0  0
3  5  1  0  0  0  0
4  6  2  0  0  0  0
5  6  1  0  0  0  0
8  7  1  0  0  0  0
2  7  1  0  0  0  0
9  8  2  0  0  0  0
1  2  2  0  0  0  0
1  9  1  0  0  0  0
10  6  1  0  0  0  0
11  3  2  0  0  0  0
M  END
```

# 读取 .mol 文件以获取结构

```python
from rdkit import Chem
from rdkit.Chem import Draw

struc = Chem.MolFromMolFile('x.mol')
Draw.MolToFile(struc,'molecule.png')
```

`>>>`

# 从 `x.mol` 生成的外部输出文件 `molecule.png` 如 *图 6.2* 所示：

![](img/Figure-6.2.jpg)

**图 6.2：** 从 .mol 数据生成的分子结构 .png 输出

# .mol 转换为 SMILES

`.mol` 文件可以通过函数 `Chem.MolToSmiles(m)` 转换为 SMILES。

将精氨酸的 `.mol` 文件（*图 6.3*）转换为 SMILES。

![](img/Figure-6.3.jpg)

**图 6.3：** 精氨酸的结构

基于 ACD ChemSketch 的精氨酸 `.mol` 配置

```
ACD/Labs11022207012D
12 11  0  0  0  0  0  0  0  0  1 V2000
9.6682   -6.9264    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
16.5792   -6.9264    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
```




`8.5164   -7.5914    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0`

`16.5792   -5.5964    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0`

`10.8201   -7.5914    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0`

`15.4274   -7.5914    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0`

`9.6682   -5.5964    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0`

`15.4274   -8.9215    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0`

`11.9719   -6.9264    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0`

`14.2756   -6.9264    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0`

`13.1237   -7.5914    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0`

`17.7311   -7.5914    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0`

`1  3  2  0  0  0  0`

`1  5  1  0  0  0  0`

`1  7  1  0  0  0  0`

`2  6  1  0  0  0  0`

`2  4  2  0  0  0  0`

`5  9  1  0  0  0  0`

`6 10  1  0  0  0  0`

`6  8  1  0  0  0  0`

`9 11  1  0  0  0  0`

`10 11  1  0  0  0  0`

`12  2  1  0  0  0  0`

`M  END`

```python
from rdkit import Chem

struc = Chem.MolFromMolFile('x.mol')  # x.mol has Arginine molecule.
print(Chem.MolToSmiles(struc))
```

```
N=C(N)NCCCC(N)C(=O)O
```

必须强调的是，不正确的 SMILES 输入或无效的 `.mol` 文件会导致错误。

## SMILES 的 Kekule 形式

对于 SMILES 的 Kekule 形式，分子必须首先使用 `Chem.Kekulize` 进行 Kekulize 处理。

```python
from rdkit import Chem
from rdkit.Chem import Draw

struc = Chem.MolFromMolFile('x.mol')
# x.mol has Tyrosine (Figure 6.4) molecule.
print(Chem.MolToSmiles(struc))
Chem.Kekulize(struc)
print(Chem.MolToSmiles(struc,kekuleSmiles=True))
Draw.MolToFile(struc,'molecule.png')
```

```
NC(Cc1ccc(O)cc1)C(=O)O
NC(CC1=CC=C(O)C=C1)C(=O)O
```

请参考下图：

![](img/Figure-6.4.jpg)

**图 6.4：** 酪氨酸的结构

## SMILES 转换为 .mol 块

函数 `Chem.MolFromSmiles()` 可以从 SMILES 生成 MDL .mol 块。

3-(氯甲基)苯-1-磺酸 (图 6.5) 的 SMILES 是 `O=S(=O)(O)c1cccc(CCl)c1`

```python
from rdkit import Chem
from rdkit.Chem import Draw

smiles = input("Enter SMILES notation:  ")
smiles = str(smiles)
struc = Chem.MolFromSmiles(smiles)
Draw.MolToFile(struc,'molecule.png')
x = Chem.MolFromSmiles(smiles)
print(Chem.MolToMolBlock(x))
```

```
Enter SMILES notation:  O=S(=O)(O)c1cccc(CCl)c1
RDKit          2D
12 12  0  0  0  0  0  0  0  0999 V2000
3.0000   -1.5000    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
3.0000    0.0000    0.0000 S   0  0  0  0  0  0  0  0  0  0  0  0
3.0000    1.5000    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
4.5000    0.0000    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
1.5000    0.0000    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
0.7500   -1.2990    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-0.7500   -1.2990    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-1.5000    0.0000    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-0.7500    1.2990    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-1.5000    2.5981    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-0.7500    3.8971    0.0000 Cl  0  0  0  0  0  0  0  0  0  0  0  0
0.7500    1.2990    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
1  2  2  0
2  3  2  0
2  4  1  0
2  5  1  0
5  6  2  0
6  7  1  0
7  8  2  0
8  9  1  0
9 10  1  0
10 11  1  0
9 12  2  0
12  5  1  0
M  END
Output as molecule.png
```

请参考下图：

![](img/Figure-6.5.jpg)

**图 6.5：** 3-(氯甲基)苯-1-磺酸的结构

## 将 .mol 保存到本地目录

可以通过以下命令将 SMILES 生成的 `.mol` 数据保存到目录中：

`file = open('directory\file_name.mol','w+')).`

```python
from rdkit import Chem

smiles = input("Enter SMILES notation:  ")
smiles = str(smiles)
x = Chem.MolFromSmiles(smiles)
print(Chem.MolToMolBlock(x),file=open('x.mol','w+'))
# SMILES for 3-(chloromethyl)benzene-1-sulfonic acid
```

```
Enter SMILES notation:  O=S(=O)(O)c1cccc(CCl)c1
```

以 .mol 文件格式保存。

## 获取原子数量

通过函数 `.GetNumAtoms()` 可以获取不包括氢原子在内的原子总数。

示例：

1-氯-4-硝基苯 (图 6.6)。

SMILES 表示法：`O=N+c1ccc(Cl)cc1`

![](img/Figure-6.6.jpg)

**图 6.6：** 1-氯-4-硝基苯的结构

```python
from rdkit import Chem

smiles = input('Enter SMILES ')
smiles = str(smiles)
mol = Chem.MolFromSmiles(smiles)
print(mol.GetNumAtoms())  # excluding H
```

```
Enter SMILES O=N+c1ccc(Cl)cc1
10
```

```python
# To fetch H atoms
from rdkit import Chem

smiles = input('Enter SMILES ')
smiles = str(smiles)
mol = Chem.MolFromSmiles(smiles)
mol = Chem.AddHs(mol) # to include H
print(mol.GetNumAtoms())
```

```
Enter SMILES O=N+c1ccc(Cl)cc1
14
```

因为，1-氯-4-硝基苯有 4 个氢原子。原子编号如 图 6.7 所示。

![](img/Figure-6.7.jpg)

**图 6.7：** 1-氯-4-硝基苯分子中的原子编号

## 获取单个原子

在分子结构中，每个原子都有一个索引，可以根据索引获取单个原子。索引从 0 开始，最大值为 (n–1)，其中 'n' 是不包括氢原子在内的原子数量。通过 `.GetAtomWithIdx(n).GetSymbol()` 可以获取元素。

```python
from rdkit import Chem

smiles = input('Enter SMILES ')
smiles = str(smiles)
mol = Chem.MolFromSmiles(smiles)
n = mol.GetNumAtoms()
print(n)
while n > 0:
    n = n - 1
    print(mol.GetAtomWithIdx(n).GetSymbol())
```

```
Enter SMILES O=N+c1ccc(Cl)cc1
10
C
C
Cl
C
C
C
C
O
N
O
```

对氯硝基苯 SMILES 中原子的索引值如 图 6.8 所示：

![](img/Figure-6.8.jpg)

**图 6.8：** 对氯硝基苯中的原子编号

```python
# To get atomic number with index of the individual element
from rdkit import Chem

smiles = input('Enter SMILES ')
smiles = str(smiles)
mol = Chem.MolFromSmiles(smiles)
n = mol.GetNumAtoms()
print(n)
while n > 0:
    n = n - 1
    print(n, " ", mol.GetAtomWithIdx(n).GetSymbol(), " At. #: ",
          mol.GetAtomWithIdx(n).GetAtomicNum())
```

```
Enter SMILES O=N+c1ccc(Cl)cc1
10
9   C  At. #:  6
8   C  At. #:  6
7   Cl  At. #:  17
6   C  At. #:  6
5   C  At. #:  6
4   C  At. #:  6
3   C  At. #:  6
2   O  At. #:  8
1   N  At. #:  7
0   O  At. #:  8
```

## 获取键的类型

分子中化学键的性质，如芳香键、σ（单键）、π（双键），可以根据其索引 (n) 值通过 `GetBonds()[n].GetBondType()` 获取。

对氯硝基苯中化学键的性质如 图 6.9 所示：

```python
from rdkit import Chem

smiles = input('Enter SMILES ')
smiles = str(smiles)
mol = Chem.MolFromSmiles(smiles)
n = mol.GetNumAtoms()
print(n)
while n > 0:
    n = n - 1
    print(n, " ",mol.GetAtomWithIdx(n).GetSymbol(), mol.GetBonds()[n].GetBondType())
```

```
Enter SMILES O=N+c1ccc(Cl)cc1
10
9   C AROMATIC
8   C AROMATIC
7   Cl AROMATIC
6   C SINGLE
5   C AROMATIC
4   C AROMATIC
3   C AROMATIC
2   O SINGLE
1   N SINGLE
0   O DOUBLE
```

![](img/Figure-6.9.jpg)

**图 6.9：** 对氯硝基苯中化学键的性质

```python
# To get the nature of the bond between two adjacent atoms in a molecule.
# p-choloro nitrobenzene
from rdkit import Chem

smiles = input('Enter SMILES ')
smiles = str(smiles)
mol = Chem.MolFromSmiles(smiles)
n = mol.GetNumAtoms()
print(mol.GetBondBetweenAtoms(0,1).GetBondType())
```

```
Enter SMILES O=N+c1ccc(Cl)cc1
DOUBLE
```

```python
from rdkit import Chem
```





`smiles = input('Enter SMILES ')`
`smiles = str(smiles)`
`mol = Chem.MolFromSmiles(smiles)`
`n = mol.GetNumAtoms()`
`print(mol.GetBondBetweenAtoms(6,8).GetBondType()) #  between 6 and 8`
`>>>`
`Enter SMILES O=N+c1ccc(Cl)cc1`
`AROMATIC`

# 环中的位置（布尔值）

要定位给定原子是否在环中，可以通过其索引值（`n`）获取：`GetAtomWithIdx(5).IsInRing()`。它返回`True`或`False`。

```python
# p-choloro nitrobenzene
from rdkit import Chem
smiles = input('Enter SMILES ')
smiles = str(smiles)
mol = Chem.MolFromSmiles(smiles)
n = mol.GetNumAtoms()
print(mol.GetAtomWithIdx(5).IsInRing())
print(mol.GetAtomWithIdx(6).IsInRing())
print(mol.GetAtomWithIdx(7).IsInRing())
```
```
>>> 
Enter SMILES O=N+c1ccc(Cl)cc1
True
True
False
```

# 环的大小（布尔值）

要从原子的位置获取环的成员数，使用`IsInRingSize(x)`，其中'x'代表环中的成员数。

```python
# p-choloro nitrobenzene
from rdkit import Chem
smiles = input('Enter SMILES ')
smiles = str(smiles)
mol = Chem.MolFromSmiles(smiles)
n = mol.GetNumAtoms()
print(mol.GetAtomWithIdx(6).IsInRingSize(5))  # 5 member ring
print(mol.GetAtomWithIdx(6).IsInRingSize(6))    # 6 member ring
```
```
>>> 
Enter SMILES O=N+c1ccc(Cl)cc1
False
True
```

```python
# Molecule: furo[3,2-b]pyridine
from rdkit import Chem
from rdkit.Chem import Draw
smiles = input('Enter SMILES ')
smiles = str(smiles)
struc = Chem.MolFromSmiles(smiles)
Draw.MolToFile(struc,'molecule.png')  # saved externally as molecule.png
mol = Chem.MolFromSmiles(smiles)
n = mol.GetNumAtoms()
print(n)
while n > 0:
    n = n - 1
    print(n, " ",mol.GetAtomWithIdx(n).GetSymbol(), mol.GetBonds()[n].GetBondType())
print("Location of N")
print(mol.GetAtomWithIdx(3).IsInRingSize(5))
print(mol.GetAtomWithIdx(3).IsInRingSize(6))
print("Location of O")
print(mol.GetAtomWithIdx(7).IsInRingSize(5))
print(mol.GetAtomWithIdx(7).IsInRingSize(6))
```
```
>>> 
Enter SMILES c1ccnc2ccoc12
9
8   C AROMATIC  
7   O AROMATIC
6   C AROMATIC
5   C AROMATIC
4   C AROMATIC
3   N AROMATIC
2   C AROMATIC
1   C AROMATIC
0   C AROMATIC
Location of N
False
True
Location of O
True
False
```

分子结构的输出以`.png`文件形式返回（图 6.10）。

![](img/Figure-6.10.jpg)

**图 6.10：** 以 .png 格式输出的外部文件

# 处理 .sdf 格式

`.sdf`代表分子的**结构数据文件**（**SDF**），它基于`.mol`文件格式。

`.sdf`文件在单个文件中编码多个分子结构，而`.mol`文件仅编码单个分子。在`.sdf`文件格式中，多个分子的 2D 或 3D 结构由`$$$$`（四个美元符号）分隔，并以 ASCII 格式化。`.sdf`数据文件主要由化学供应商用于将多个分子数据编译为单个文件。

1-环己基-4-甲基哌嗪二氯化物的`.sdl`文件数据（图 6.11）。

```
F6541-4985
-MTS-   05272009262D 0   0.00000     0.00000     0
16 15  0  0  0  0  0  0  0  0999 V2000
0.0000    0.0000    0.0000 Cl  0  0  0  0  0  0  0  0  0  0  0  0
-0.0950    2.3660    0.0000 Cl  0  0  0  0  0  0  0  0  0  0  0  0
-6.8150    1.4200    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0
-8.1280    0.6860    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-8.1400   -0.8040    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-9.4530   -1.5380    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-10.7660   -0.7810    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-10.7540    0.7100    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-9.4410    1.4430    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-5.5840    0.6030    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-4.1640    1.0530    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-3.6080    2.4610    0.0000 N   0  0  0  0  0  0  0  0  0  0  0  0
-4.3770    3.7390    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-5.8440    3.9630    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-6.9450    2.9220    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
-2.1180    2.5910    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
3  4  1  0  0  0  0
4  5  1  0  0  0  0
5  6  1  0  0  0  0
6  7  1  0  0  0  0
7  8  1  0  0  0  0
8  9  1  0  0  0  0
9  4  1  0  0  0  0
3 10  1  0  0  0  0
10 11  1  0  0  0  0
11 12  1  0  0  0  0
12 13  1  0  0  0  0
13 14  1  0  0  0  0
14 15  1  0  0  0  0
15  3  1  0  0  0  0
12 16  1  0  0  0  0
M  END
>  <IDNUMBER>  (F6541-4985)
F6541-4985
>  <Chemical_Name>  (F6541-4985)
1-cyclohexyl-4-methyl-1,4-diazepane dihydrochloride
>  <CAS>  (F6541-4985)
2034353-95-0
>  <PriceCoeff>  (F6541-4985)
1.50
>  <MW>  (F6541-4985)
196.33
>  <Description>  (F6541-4985)
solid
>  <FSP3>  (F6541-4985)
1.00
>  <clogP>  (F6541-4985)
1.7400
>  <TPSA>  (F6541-4985)
6.48
>  <H-acceptors>  (F6541-4985)
2
>  <H-donors>  (F6541-4985)
2
>  <RotBonds>  (F6541-4985)
1
>  <HAC>  (F6541-4985)
14
>  <fromRegid>  (F6541-4985)
CHEMBL208588
>  <Similarity>  (F6541-4985)
0.9460
>  <Target_Name>  (F6541-4985)
Mycobacterium tuberculosis
>  <Standard_Type>  (F6541-4985)
Activity
>  <Standard_Value>  (F6541-4985)
1560.0000
>  <Standard_Units>  (F6541-4985)
nM
>  <Target_Organism>  (F6541-4985)
Mycobacterium tuberculosis
>  <Target_Type>  (F6541-4985)
ORGANISM
>  <Ro5_Compliant>  (F6541-4985)
0
$$$$
```

![](img/Figure-6.11.jpg)

**图 6.11：** 1-环己基-4-甲基哌嗪二氯化物的结构

使用`Chem.SDMolSupplier`和`AllChem.Compute2DCoords`（结构），可以将`.sdf`获取为`.png`。

本程序中使用的`sample.sdf`文件包含多个分子，可从以下链接下载：[`www.enote.page/2021/11/python-cheminformatics.html`](https://www.enote.page/2021/11/python-cheminformatics.html)

根据分子的索引值，可以将结构获取为`.png`。

```python
from rdkit import Chem
from rdkit.Chem import AllChem
from rdkit.Chem import Draw
with Chem.SDMolSupplier('sample.sdf') as molecule:
    molec = [x for x in molecule if x is not None]
    for structure in molec:
        temp = AllChem.Compute2DCoords(structure)
        Draw.MolToFile(molec[5],'6.png') # index 5 for sixth molecule
        Draw.MolToFile(molec[7],'8.png') # index 7 for eighth molecule
        Draw.MolToFile(molec[8],'9.png') # index 8 for ninth molecule
        break
```
```
>>> 
```

相应分子结构的输出见图 6.12、6.13 和 6.14。

![](img/Figure-6.12.jpg)

**图 6.12：** 输出为 6.png

![](img/Figure-6.13.jpg)

**图 6.13：** 输出为 8.png

![](img/Figure-6.14.jpg)

**图 6.14：** 从 .sdf 数据中获取特定分子结构

```python
# To get grid of images of multiple molecules
# From the sample.sdf, fetching molecules with 2 to 14 indices
# It also fetches the number for individual molecule along with its structure
from rdkit import Chem
from rdkit.Chem import AllChem
from rdkit.Chem import Draw
with Chem.SDMolSupplier('sample.sdf') as molecule:
    molec = [x for x in molecule if x is not None]
    for structure in molec:
        temp = AllChem.Compute2DCoords(structure)
        img=Draw.MolsToGridImage(molec[2:14],molsPerRow=4,subImgSize=(200,200),legends=[x.GetProp("_Name") for x in molec[2:14]])
        # images per row 4
        # each molecular struructure is in square shape with the size 200 x 200
        # 12 images 4 in each row and has 4 columns
```




# 为使通用核心与特定匹配对齐，应修改如下：

```python
# AllChem.GenerateDepictionMatching2DStructure()

print(img)   # PIL image  
img.save('multi.png') # to save in the local directory as multi.png
break
```

```
>>>
<PIL.PngImagePlugin.PngImageFile image mode=RGB size=800x600 at 0x1F6E482CDC0>
```

此代码从 `.sdf` 数据中返回分子结构，并显示在 *图 6.15* 中。

![](img/Figure-6.15.jpg)

**图 6.15：** 从 .sdf 数据中获取单个分子结构

# 分子中的立体化学标记

可以使用 `rdMolDraw2D.MolDraw2DCairo()` 获取特定的立体化学标记。原子和键可以根据其索引用特定字符串进行标记以供参考。

以下代码演示了如何基于分子 (2E)-3-[(2-氯-2-羟基丙基)(甲基)氨基]-2-苯基丙-2-烯-1-醇（如 *图 6.16* 所示）使用原子和键注释来标记立体化学。

```python
# SMILES: OC/C(=C/N@CC@@(Cl)O)c1ccccc1
from rdkit import Chem; from rdkit.Chem import Draw
from rdkit.Chem.Draw import rdMolDraw2D
mol = Chem.MolFromSmiles('OC/C(=C/N@CC@@(Cl)O)c1ccccc1')
structure = rdMolDraw2D.MolDraw2DCairo(500, 400) # or MolDraw2DSVG to get SVGs
mol.GetAtomWithIdx(2).SetProp('atomNote', 'a') # atom note
mol.GetAtomWithIdx(11).SetProp('atomNote', 'b')
mol.GetBondWithIdx(0).SetProp('bondNote', 'c') # bond note
mol.GetBondWithIdx(7).SetProp('bondNote', 'd')
structure.drawOptions().addStereoAnnotation = True # stereochemical notation
structure.drawOptions().addAtomIndices = True  # indexing the atoms
structure.DrawMolecule(mol)
structure.FinishDrawing()
structure.WriteDrawingText('molecule.png')
```

```
>>>
molecule.png
```

![](img/Figure-6.16.jpg)

**图 6.16：** (2E)-3-[(2-氯-2-羟基丙基)(甲基)氨基]-2-苯基丙-2-烯-1-醇的结构

# 高亮显示键和原子

分子中的特定原子或键可以使用纯色进行高亮显示，这基于使用 `GetSubstructMatch()` 在分子结构中查询子结构。

以下代码部分基于 *第 6.13 节*：

```python
# Molecule: (2E)-3-[(2-chloro-2-hydroxypropyl)(methyl)amino]-2-phenylprop-2-en-1-ol
# SMILES: OC/C(=C/N@CC@@(Cl)O)c1ccccc1
# With Stereo chemical notation and highlighting the sub-structure
from rdkit import Chem
from rdkit.Chem import Draw
from rdkit.Chem.Draw import rdMolDraw2D
mol = Chem.MolFromSmiles('OC/C(=C/N@CC@@(Cl)O)c1ccccc1')
structure = rdMolDraw2D.MolDraw2DCairo(500, 400)
# I part - Stereochemical notation
mol.GetAtomWithIdx(2).SetProp('atomNote', 'a')
mol.GetAtomWithIdx(11).SetProp('atomNote', 'b')
mol.GetBondWithIdx(0).SetProp('bondNote', 'c')
mol.GetBondWithIdx(7).SetProp('bondNote', 'd')
structure.drawOptions().addStereoAnnotation = True
structure.drawOptions().addAtomIndices = True
# II part (Highlight sub–structure) # SMILE for sub-structure (highlight): c1ccccc1
highlight = Chem.MolFromSmarts('c1ccccc1')
atoms = list(mol.GetSubstructMatch(highlight))
bonds = []
for bond in highlight.GetBonds():
    i = atoms[bond.GetBeginAtomIdx()]
    j = atoms[bond.GetEndAtomIdx()]
    bonds.append(mol.GetBondBetweenAtoms(i,j).GetIdx())
rdMolDraw2D.PrepareAndDrawMolecule(structure, mol,
    highlightAtoms=atoms,highlightBonds=bonds)
structure.WriteDrawingText('molecule.png')
```

```
>>>
molecule.png
```

（分子结构的输出见 *图 6.17*）

![](img/Figure-6.17.jpg)

**图 6.17：** 高亮显示子结构

# 结论

本章涵盖了 RDKit 的基础知识，它是一个化学信息学工具包。文中给出了分子 SMILES 或 SDF 文件数据相互转换的示例。还讨论了从规范 SMILES 和立体化学标记生成分子结构的代码。以及用于对分子结构中的原子进行编号和获取键的性质或环大小的 Python 编程。

# 加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 7 章

# 用于原子和分子数据的 ChemFormula

# 简介

本章涵盖了 `ChemFormula` 包的重要功能。它主要关注使用 Hill、Unicode、LaTeX 和 .html 格式打印分子式。还涵盖了诸如检查分子的放射性、电荷以及根据分子式确定原子质量百分比等功能。

# 结构

*   安装和导入 ChemFormula

*   分子式的格式

*   检查放射性（布尔值）

*   检查电荷

*   获取单个元素的数量

*   估算摩尔/原子质量

*   质量分数/原子百分比

# 安装和导入 ChemFormula

ChemFormula 是一个用于处理分子式和摩尔质量的 Python 包。它可以用于解析分子式，也可以用于生成用于网络发布的 `.html` 文件，以及不同格式的分子式，如 Unicode、LaTeX、文本、Hill 表示法等。它还可以用于原子百分比和基于摩尔质量的化学计量计算。

它通过 pip 命令安装：`pip install chemformula`，并导入到 IDLE 中：

`from chemformula import ChemFormula`。

# 分子式的格式

以下概述了一些用于打印或发布的分子式格式：

```python
# Molecule: Ciprofloxacin; Formula: C17H18FN3O3
from chemformula import ChemFormula
x = ChemFormula("C17H18FN3O3")
print("Formula:")
print(x.formula)   # or x.sum_formula or x.text_formula
print("\nUnicode:")
print(x.unicode)   # or x.sum_formula.unicode
print("\n HTML (Web publishing code):")
print(x.html)
print("\nLATEX:")
print(x.latex)
print("\nHILL:")
print(x.hill_formula)
print("\nHILL in LATEX:")
print(x.hill_formula.latex)
```

```
>>>
Formula:
C17H18FN3O3
Unicode:
C₁₇H₁₈FN₃O₃
HTML (Web publishing code):
<span class='ChemFormula'>C<sub>17</sub>H<sub>18</sub>FN<sub>3</sub>O<sub>3</sub></span>
LATEX:
\textnormal{C}_{17}\textnormal{H}_{18}\textnormal{F}\textnormal{N}_{3}\textnormal{O}_{3}
HILL:
C17H18FN3O3
HILL in LATEX:
\textnormal{C}_{17}\textnormal{H}_{18}\textnormal{F}\textnormal{N}_{3}\textnormal{O}_{3}
```

```python
from chemformula import ChemFormula
x = ChemFormula("H2C2O4.H2O") # oxalic acid monohydrate
print(x.formula); print(x.sum_formula)
print(x.unicode); print(x.sum_formula.unicode)
```

```
>>>
H2C2O4.H2O
H4C2O5
H₂C₂O₄.H₂O
H₄C₂O₅
```

# 检查放射性（布尔值）

要检查元素或分子是否具有放射性，使用 `.radioactive`，如果具有放射性则返回 `True`，否则返回 `False`。

```python
from chemformula import ChemFormula
x = ChemFormula("UO2(CH3CO2)2")  # uranyl acetate
y = ChemFormula("H2PtCl6")       # chloroplatinic acid
z = ChemFormula("GdCl3.6H2O")    # gadolinium(III) chloride hexahydrate
print(x.radioactive); print(y.radioactive); print(z.radioactive)
```

```
>>>
True
False
False
```

检查电荷使用 `.charge` 和 `.charged`（布尔值）可以了解分子上的电荷。

```python
from chemformula import ChemFormula
x = ChemFormula("[Ni(CN)4]",-2)
y = ChemFormula("[Zn(H2O)6]",+2)
z = ChemFormula("C6H12O6") # dextrose
if x.charged == True:
    print(x.charge)
    print(x.text_charge)
    print(x.unicode)
else:
    print ("Neutral")
    print(" ")
if y.charged == False:
```




`print ("中性")`

`else:`

`print(y.charge)`

`print(y.text_charge)`

`print(y.unicode)`

`print(" ")`

`if z.charged == False:`

`print ("中性")`

`print(z.unicode)`

`else:`

`print(z.charge)`

`print(z.text_charge)`

`>>>`

`-2`

`2-`

`[Ni(CN)₄]²⁻`

`2`

`2+`

`[Zn(H₂O)₆]²⁺`

`中性`

`C₆H₁₂O₆`

# 获取单个元素的数量

根据给定的分子式，可以使用 `formula.element ["symbol"]` 获取单个元素的总数。

```python
from chemformula import ChemFormula

x = ChemFormula("C6H5CH2COOCH3")

print("C: ", x.element ["C"], "  H: ", x.element["H"], "   O: ", x.element["O"])

print(x.sum_formula)
```

```
>>> C:  9   H:  10    O:  2
C9H10O2
```

# 摩尔质量 / 原子质量的估算

摩尔质量可以通过分子式使用 `formula.formula_weight` 返回。

```python
# 分子：苯乙酸甲酯
from chemformula import ChemFormula

x = ChemFormula("C6H5CH2COOCH3")

print(x.formula_weight)
```

```
>>> 150.177
```

```python
# 也可以获取单个元素的原子质量。
from chemformula import ChemFormula

x = ChemFormula("C")
print(x.formula_weight)

x = ChemFormula("H")
print(x.formula_weight)

x = ChemFormula("O")
print(x.formula_weight)
```

```
>>> 12.011
1.008
15.999
```

```python
# 分子：苯乙酸甲酯
from chemformula import ChemFormula

x = ChemFormula("C6H5CH2COOCH3")

print("摩尔质量: ",x.formula_weight)
print("C: ", x.element ["C"], "  H: ", x.element["H"], "   O: ", x.element["O"])

C = x.element ["C"]*ChemFormula("C").formula_weight
H = x.element ["H"]*ChemFormula("H").formula_weight
O = x.element ["O"]*ChemFormula("O").formula_weight

print(C + H + O)
```

```
摩尔质量:  150.177
C:  9   H:  10    O:  2
150.177
```

# 质量分数 / 原子百分比

使用 `formula.mass_fraction`，可以返回构成分子的单个元素的原子分数。它以字典形式返回。

```python
# 分子：苯乙酸甲酯
from chemformula import ChemFormula

x = ChemFormula("C6H5CH2COOCH3")

y = x.mass_fraction

print(y)
print(y.get("C"))
print(y.get("H"))
print(y.get("O"))
```

```
>>> {'C': 0.7198106234643121, 'H': 0.06712079745899839, 'O': 0.21306857907668952}
0.7198106234643121
0.06712079745899839
0.21306857907668952
```

# 计算元素百分比

分子：苯乙酸甲酯
分子式：`C6H5CH2COOCH3`

C 的原子质量：12.011 质量单位；C 的数量：9
H 的原子质量：1.008 质量单位；H 的数量：10
O 的原子质量：15.999 质量单位；O 的数量：2

C 的净质量 = 12.011 × 9 = 108.099 质量单位
H 的净质量 = 1.008 × 10 = 10.08 质量单位
O 的净质量 = 15.999 × 2 = 31.998 质量单位

`C6H5CH2COOCH3` 的摩尔质量 = 108.099 + 10.08 + 31.998 = 150.177 质量单位

% C = (108.099/150.177) × 100 = 71.98 %  (分数 0.7198)
% H = (10.08 /150.177) × 100 = 6.71 % (分数 0.0671)
% O = (31.998 /150.177) × 100 = 21.31 %  (分数 0.2131)

```python
# 分子：苯乙酸甲酯
from chemformula import ChemFormula

x = ChemFormula("C6H5CH2COOCH3")

print(x.mass_fraction)    # 字典, x
print("")
print("转换为列表")

y = x.mass_fraction.items()
z = list((y))    # 将字典 y 转换为列表 z

print(z)
print(len(z))

# 分离原子分数并转换为原子百分比
i = 0
while i < len(z):
    print("")
    print(z[i])
    print(z[i][0])   # 索引 0 对应元素
    print(round(z[i][1]*100,2)) # 转换为原子百分比
    i = i+1
```

```
>>> {'C': 0.7198106234643121, 'H': 0.06712079745899839, 'O': 0.21306857907668952}
转换为列表
[('C', 0.7198106234643121), ('H', 0.06712079745899839), ('O', 0.21306857907668952)]
3
('C', 0.7198106234643121)
C
71.98
('H', 0.06712079745899839)
H
6.71
('O', 0.21306857907668952)
O
21.31
```

# 结论

本章简要介绍了 `ChemFormula` 包的基本功能，用于估算与分子式相关的参数。通过示例说明了估算摩尔质量、分子中元素的化合态以及化合物质量分数数据的基本函数。

# 加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 8 章

# 用于物理化学参数的 Chemlib

# 引言

本章概述了 `chemlib` 包的基本内置函数和数据库。它包括获取元素数据，如原子质量、原子半径、电负性、电离能、比热、同位素等。还讨论了摩尔质量、原子百分比、经验式的确定，以及用于确定化学计量系数、限制试剂、pH、pOH 和质量摩尔浓度的编码。此外，还包含了电化学参数（如电极电位、阴极电流效率）的确定。计算电磁辐射频率和波长以及玻尔轨道中电子能量的代码也进行了总结。

# 结构

*   安装和导入 `chemlib`

*   获取元素数据

*   摩尔质量与原子百分比

*   物质的量和分子数

*   经验式

*   燃烧反应

*   配平化学方程式

*   寻找限制试剂

*   pH 和 pOH

*   摩尔浓度计算

*   电化学电池的电极电位

*   电解

*   阴极电流效率

*   电磁辐射的频率和波长

*   玻尔轨道中电子的能量

# 安装和导入 chemlib

`chemlib` 属于 Python 库，包含元素数据、化学计量计算工具、经验式、pH、物理化学常数、溶液配制、方程式配平以及燃烧和电解分析。使用 pip 命令安装：`pip install -U chemlib`，并使用 `from chemlib import function` 导入到 IDLE。

# 获取元素数据

使用 `Element('symbol').properties` 返回元素的属性字典。

单位以国际单位制返回。

```python
from chemformula import Element
from pprint import pprint   # pprint 用于更好的显示

pprint(Element('Zn').properties)
```

```
>>> {'AtomicMass': 65.38,
'AtomicNumber': 30,
'AtomicRadius': 1.5,
'BoilingPoint': 1180.0,
'Config': '[Ar] 3d10 4s2',
'Density': 7.13,
'Discoverer': 'Prehistoric',
'Electronegativity': 1.65,
'Electrons': 30,
'Element': 'Zinc',
'FirstIonization': 9.3942,
'Group': 12,
'Isotopes': 15.0,
'MassNumber': 65,
'MeltingPoint': 692.88,
'Metal': True,
'Metalloid': False,
'Natural': True,
'Neutrons': 35,
'Nonmetal': False,
'Period': 4,
'Phase': 'solid',
'Protons': 30,
'Radioactive': False,
'Shells': 4,
'SpecificHeat': 0.388,
'Symbol': 'Zn',
'Type': 'Transition Metal',
'Valence': 0,
'Year': nan}
```

```python
# 从键值获取特定属性
from chemlib import Element

O = Element('O').properties
print(O.get("Config"), O.get("SpecificHeat"))
print("")

Mn = Element('Mn').properties
print(Mn.get("MeltingPoint"), Mn.get("Electronegativity")); print("")

Es = Element('Es').properties    # 锿
print(Es.get("Type"),Es.get("Discoverer"), Es.get("Year"))
```

```
>>> [He] 2s2 2p4 0.918
1519.15 1.55
锕系元素 Ghiorso et al. 1952.0
```

# 摩尔质量与原子百分比




通过 `from chemlib import Compound` 可以根据分子式返回摩尔质量以及构成元素的原子百分比。

以下示例来自 *第 7.7 节*。

```
#Molecule: Methyl phenylacetate
#Formula: C6H5CH2COOCH3
from chemlib import Compound
x = Compound("C6H5CH2COOCH3")
print(x.formula)   # Unicode formula
print("\nMolar mass: ", x.molar_mass())
print("\nC: ", x.percentage_by_mass('C'))
print("\nH: ", x.percentage_by_mass('H'))
print("\nO: ", x.percentage_by_mass('O'))
```

```
C₉H₁₀O₂
Molar mass:  150.17699999999994
C:  71.98106234643123
H:  6.712079745899841
O:  21.30685790766896
```

# 摩尔数和分子数

可以使用 `molecule.get_amounts(kwargs)` 计算给定质量（以克为单位）的总分子数以及摩尔数，返回值为字典格式。

```
#Molecule: Methyl phenylacetate; #Formula: C6H5CH2COOCH3
from chemlib import Compound
x = Compound("C6H5CH2COOCH3")
print(x.formula)   # Unicode
print("\n1\. ", x.get_amounts(grams = 15.017))
print("\n2\. ", x.get_amounts(moles = 0.1))
print("\n3\. ", x.get_amounts(molecules = 6.02e+22))
```

```
C₉H₁₀O₂
1.  {'grams': 15.017, 'molecules': 6.019719397777292e+22, 'moles': 0.09999533883350983}
2.  {'moles': 0.1, 'grams': 15.017699999999994, 'molecules': 6.020000000000001e+22}
3.  {'molecules': 6.02e+22, 'moles': 0.09999999999999999, 'grams': 15.017699999999992}
```

# 实验式

可以使用 `import empirical_formula_by_percent_comp as x` 根据构成元素的原子百分比计算分子的实验式。

以下示例演示了分子式为 C[8]H[10]N[4]O[2] 的咖啡因分子的实验式计算，如 *图 8.1* 所示。

![](img/Figure-8.1.jpg)

**图 8.1：** 咖啡因的结构

```
# Calculating atomic percentage of elements
from chemlib import Compound
x = Compound("C8H10N4O2")   # Molecule: Caffeine
print(x.formula)            # Unicode formula
print("\nMolar mass: ", x.molar_mass())
print("\nC: ", x.percentage_by_mass('C'))
print("\nH: ", x.percentage_by_mass('H'))
print("\nO: ", x.percentage_by_mass('O'))
print("\nN: ", x.percentage_by_mass('N'))
```

```
C₈H₁₀N₄O₂
Molar mass:  194.19399999999993
C:  49.48041649072578
H:  5.190685603056739
O:  16.477337095893805
N:  28.851560810323708
```

```
# Calculating empirical formula from the atomic percentage
from chemlib import empirical_formula_by_percent_comp as x
print(x(C = 49.48, H = 5.19, O = 16.48, N = 28.85))
```

```
C₄H₅O₁N₂
```

# 燃烧反应

燃烧反应可以通过 `Combustion(compound)` 进行配平。可以使用 `.is_balanced` 检查燃烧方程式是否已配平。

```
# Combustion reaction for Ethyl ether in O2
# ether = Compound('C2H5OC2H5')   # ethyl ether
from chemlib import Compound, Combustion
x = Combustion(ether)
x.formula
print(x)
print(x.is_balanced)
```

```
1C₄H₁₀O₁ + 6O₂ --> 5H₂O₁ + 4C₁O₂
True
```

### 配平化学方程式

化学方程式可以使用内置函数 `.balance()` 进行配平，该函数基于线性代数模块。

**示例**：2 K[3]Fe(CN)[6] + 6 H[2]SO[4] → 3 K[2]SO[4] + Fe2[3] + 12 HCN

```
from chemlib import Compound, Reaction
R1 = Compound("K3Fe(CN)6")  # Potassium ferricyanide
R2 = Compound("H2SO4")
P1 = Compound("K2SO4")
P2 = Compound("Fe2S3O12")   # Fe2(SO4)3 Input as Fe2S3O12
P3 = Compound("HCN")
reaction1 = Reaction([R1, R2], [P1, P2,  P3])
print(reaction1.formula)
print(reaction1.reactant_formulas)
print(reaction1.product_formulas)
print(reaction1.is_balanced)
reaction1.balance()
print ("\nBalanced Equation 1:", reaction1)
print(reaction1.is_balanced)
```

```
1C₆N₆K₃Fe₁ + 1H₂S₁O₄ --> 1K₂S₁O₄ + 1Fe₂S₃O₁₂ + 1H₁C₁N₁
['C₆N₆K₃Fe₁', 'H₂S₁O₄']
['K₂S₁O₄', 'Fe₂S₃O₁₂', 'H₁C₁N₁']
False
Balanced Equation 1: 2C₆N₆K₃Fe₁ + 6H₂S₁O₄ --> 3K₂S₁O₄ + 1Fe₂S₃O₁₂ + 12H₁C₁N₁
True
```

```
# Returns error as ("Not a real reaction (Can't be balanced)") for the reactions that are not possible to balance stoichiometrically.
from chemlib import Compound, Reaction
R1 = Compound("K4Fe(CN)6")  # Potassium ferrocyanide (R1 is changed)
R2 = Compound("H2SO4")
P1 = Compound("K2SO4")
P2 = Compound("Fe2S3O12")   # Fe2(SO4)3
P3 = Compound("HCN")
reaction1 = Reaction([R1, R2], [P1, P2,  P3])
print(reaction1.formula)
print(reaction1.reactant_formulas)
print(reaction1.product_formulas)
print(reaction1.is_balanced)
reaction1.balance()
print ("\nBalanced Equation 1:", reaction1)
print(reaction1.is_balanced)
```

```
1C₆N₆K₄Fe₁ + 1H₂S₁O₄ --> 1K₂S₁O₄ + 1Fe₂S₃O₁₂ + 1H₁C₁N₁
['C₆N₆K₄Fe₁', 'H₂S₁O₄']
['K₂S₁O₄', 'Fe₂S₃O₁₂', 'H₁C₁N₁']
False
Traceback (most recent call last):
  File "C:\Users\…", line 13, in <module>
    reaction1.balance()
  File "C:\Users\…\Local\Programs\Python\Python310\lib\site-packages\chemlib\chemistry.py", line 220, in balance
    raise ValueError("Not a real reaction (Can't be balanced)")
ValueError: Not a real reaction (Can't be balanced)
```

# 寻找限制试剂

限制试剂是在反应过程中被完全消耗的特定反应物。简单来说，如果一个反应涉及多个反应物，并且其中一个反应物的量少于化学计量量（基于配平的方程式），那么它将在反应过程中被完全消耗，被称为限制反应物或限制试剂。因此，由于限制试剂的存在，反应会停止。要计算所需反应物的量（以克或摩尔为单位），应参考配平的方程式。

可以通过 `.limiting_reagent(reactnats)` 获取反应的限制试剂。

反应：2 K[3]Fe(CN)[6] + 6 H[2]SO[4] → 3 K[2]SO[4] + Fe2[3] + 12 HCN

理论上，1 摩尔质量的 K[3]Fe(CN)[6] 需要 3 摩尔质量的 H[2]SO[4]。

```
# In terms of number of molar mass (g)
from chemlib import Compound, Reaction
R1 = Compound("K3Fe(CN)6")  # Potassium ferrocyanide
R2 = Compound("H2SO4")
P1 = Compound("K2SO4")
P2 = Compound("Fe2S3O12")   # Fe2(SO4)3
P3 = Compound("HCN")
reaction1 = Reaction([R1, R2], [P1, P2,  P3])
reaction1.balance()
print(R1.molar_mass())
print(R2.molar_mass()); print("")
limiting_agent1 = reaction1.limiting_reagent(R1.molar_mass(), 2*R2.molar_mass())
print (limiting_agent1.formula); print("")
limiting_agent1 = reaction1.limiting_reagent(R1.molar_mass(), 4*R2.molar_mass())
print (limiting_agent1.formula)
```

```
329.24700000000007
98.07699999999998
H₂S₁O₄
C₆N₆K₃Fe₁
```

```
# In terms of number of moles
from chemlib import Compound, Reaction
R1 = Compound("K3Fe(CN)6")  # Potassium ferrocyanide
R2 = Compound("H2SO4")
P1 = Compound("K2SO4")
P2 = Compound("Fe2S3O12")   # Fe2(SO4)3
P3 = Compound("HCN")
reaction1 = Reaction([R1, R2], [P1, P2,  P3])
reaction1.balance()
limiting_agent1 = reaction1.limiting_reagent(1, 4, mode = 'moles')
print (limiting_agent1.formula)
print("")
limiting_agent1 = reaction1.limiting_reagent(1, 2, mode = 'moles')
print (limiting_agent1.formula)
```

```
C₆N₆K₃Fe₁
H₂S₁O₄
```

# pH 和 pOH

由于 pOH = –log[OH^–] 且 pH = 14 – pOH，因此可以从任何可用数据同时计算 H^+ 或 OH^– 的浓度以及 pH 或 pOH。为此，使用函数 `chemlib.pH`，它根据输入以字典形式返回其他参数。

```
import chemlib
print("1\. ", chemlib.pH(pH = 2.8))
print("\n2\. ",chemlib.pH(OH = 6.3e-12))
print("\n3\. ",chemlib.pH(pH = 7.2))
print("\n4\. ",chemlib.pH(pOH = 2.7))
print("\n5\. ",chemlib.pH(H = 5.0e-12))
```




`1.  {'pH': 2.8, 'OH': 6.309573444801943e-12, 'H': 0.001584893192461111, 'pOH': 11.2, 'acidity': '酸性'}`

`2.  {'OH': 6.3e-12, 'H': 0.0015873015873015873, 'pOH': 11.200659450546418, 'pH': 2.799340549453582, 'acidity': '酸性'}`

`3.  {'pH': 7.2, 'OH': 1.584893192461114e-07, 'H': 6.30957344480193e-08, 'pOH': 6.8, 'acidity': '碱性'}`

`4.  {'pOH': 2.7, 'pH': 11.3, 'OH': 0.001995262314968883, 'H': 5.011872336272715e-12, 'acidity': '碱性'}`

`5.  {'H': 5e-12, 'pOH': 2.6989700043360187, 'pH': 11.301029995663981, 'OH': 0.0020000000000000005, 'acidity': '碱性'}`

# 摩尔浓度计算

溶液的摩尔浓度可以通过导入 `Solution` 模块来估算，方法如下：`from chemlib import Solution`

`随后使用 Solution.by_grams_per_liters("化合物", 质量 (g), 体积(liter))。`

`# 如果将 1 摩尔质量的物质溶解在溶剂中，得到 1000 毫升最终溶液体积，则其浓度为 1 摩尔浓度 (1 M)。`

```python
from chemlib import Solution
from chemlib import Compound

x = Compound("K3Fe(CN)6").molar_mass(); print(x)

soln = Solution.by_grams_per_liters("K3Fe(CN)6", x/10, 1) # x/10 = 32.9247 g in 1 liter
print(round(soln.molarity,4))

soln = Solution.by_grams_per_liters("K3Fe(CN)6", 3.3, 0.3) # 3.3 g in 300 ml
print(round(soln.molarity,4))
```

```
>>> 329.24700000000007
0.1
0.0334
```

# 电化学电池的电极电势

由任意两种元素及其离子构成的电化学电池的标准电极电势，可以使用模块 `from chemlib import Galvanic_Cell` 来计算。电池表示法基于阳极室（左侧）、阴极室（右侧），以及基于各元素标准电极电势的电池**电动势**（**EMF**），公式为：`EMF[电池] = E^o[阴极] – E^o[阳极]`，其中 `E^o[阴极]` 指的是阴极相对于标准氢电极（S.H.E，0.0 V）或发生还原反应的半电池的标准电极还原电势，`E^o[阳极]` 指的是阳极相对于标准氢电极或发生氧化反应的半电池的标准电极还原电势。

**示例**：`Mn + 2 Ag^+ → Mn^(2+) + 2 Ag`（氧化还原反应）

氧化半电池：`Mn|Mn^(2+)` 氧化反应：`Mn → Mn^(2+) + 2 e^–`

`E^o[阳极] = –1.18 V`

还原半电池：`Ag^+|Ag` 还原反应：`Ag → Ag^+ + e^–`

`E^o[阴极] = + 0.8 V`

`EMF[电池] = E^o[阴极] – E^o[阳极] = 0.8 – (–1.18) = 1.98 V`

```python
from pprint import pprint
from chemlib import Galvanic_Cell

x = Galvanic_Cell("Ag", "Mn")
pprint(x.properties)
x.draw() # printed as .png image
x.diagram.save("x.png")
```

```
>>> {'Anode': 'Mn',
'Cathode': 'Ag',
'Cell': 'Mn | Mn2+ || Ag+ | Ag',
'Cell Potential': 1.98}
```

构建的电化学电池被保存为 `x.png` 图像文件，如 *图 8.2* 所示。

![](img/Figure-8.2.jpg)

**图 8.2：** 包含 Mn, Mn^(2+) 和 Ag, Ag^+ 半电池的电化学电池

但必须强调的是，目前仍有一些电极/还原电势尚未被纳入该模块，这会导致错误。

```python
from pprint import pprint
from chemlib import Galvanic_Cell

x = Galvanic_Cell("Hg", "Mn")   # Mercury electrode
pprint(x.properties)
x.draw()
```

```
>>> Traceback (most recent call last):
File "C:\Users\…", line 3, in <module>
x = Galvanic_Cell("Hg", "Mn")
File "C:\Users\…\Local\Programs\Python\Python310\lib\site-packages\chemlib\electrochemistry.py", line 40, in __init__
raise NotImplementedError(f"The reduction potential of {e1} is not yet implemented or {e1} is not a valid electrode.")
NotImplementedError: The reduction potential of Hg is not yet implemented or Hg is not a valid electrode.
```

# 电解

基于法拉第定律，可以使用 `electrolysis` 模块计算在施加电流下沉积的金属量，或在给定时间内沉积给定重量金属所需的电流以及电化学当量。

`电解模块可以从 chemlib import electrolysis 导入，输入参数为 electrolysis('金属', 价态, 电流 (A), 持续时间 (s))。`

电解时，若通过 1 法拉第（F）的电量，则在阴极沉积 1 当量重量的金属。

1 F (法拉第) = 96485.3321 C (库仑) 1 C = 1 A × 1 s

元素的当量重量 = 原子量 / 价态

**示例**：

估算在电解 `Zn(COOCH[3])[2]` 溶液时，若通过 3 A 电流持续 2 小时，在阴极沉积的 Zn 量。（Zn 的原子量 = 65.38）。

Zn 的原子量 = 65.38，价态 = 2。

克当量重量 = 65.38/2 = 32.69 g。

提供的电量为 3 A × 2 小时 = 3 A × 7200 s = 21600 C。

若通过 1 F (= 96485.3 C) 的电量，将沉积 32.69 g Zn。

因此，沉积的 Zn 理论重量为：(21600 / 96485.3) × 32.69 = 7.3182 g。

```python
from chemlib import electrolysis

Element1 = 'Cu'
Element2 ='Zn'
Valence = 2
g = 7.318277
A = 1
s = 3600

print(electrolysis(Element1, Valence, amps = A, seconds = 0.5*s))
print(electrolysis(Element2, Valence, amps = 3*A, seconds = 2*s))
print(electrolysis(Element2, Valence, grams = g, seconds = 2*s))
```

```
>>> {'element': 'Cu', 'n': 2, 'seconds': 1800.0, 'amps': 1, 'grams': 0.5927491319894284}
{'element': 'Zn', 'n': 2, 'seconds': 7200, 'amps': 3, 'grams': 7.318277452453749}
{'element': 'Zn', 'n': 2, 'seconds': 7200, 'amps': 2.9999998145244895, 'grams': 7.318277}
```

# 阴极电流效率 (CCE)

电解的 CCE = (实验重量 / 理论重量) × 100

估算电流效率，如果在电解 `Zn(COOCH[3])[2]` 溶液时，通过 3 A 电流持续 2 小时，阴极沉积了 5.2786 g Zn。（Zn 的原子量 = 65.38）

根据法拉第定律，沉积的 Zn 理论重量为：7.3182 g。

实验重量 = 5.2786 g

因此，CCE = (5.2786 / 7.3183) × 100 = 72.1288 %。

```python
from chemlib import electrolysis

Element = 'Zn'; Valence = 2; A = 1; s = 3600
x=(electrolysis(Element, Valence, amps = 3*A, seconds = 2*s))
Wt_Theor = round(x.get('grams'),4)   # Theoretical weight of the deposit
Wt_Exper = 5.2786         # Observed weight of the deposit
print(Wt_Theor)
CCE = (Wt_Exper *100)/Wt_Theor
print(round(CCE,4))
```

```
>>> 7.3183
72.1288
```

# 电磁辐射的频率和波长

给定电磁辐射的基本参数，如频率（赫兹）、能量（焦耳）和波长（米），可以使用 `Wave` 模块计算，导入方式为 `from chemlib import Wave.`

```python
from chemlib import Wave

x = Wave(wavelength = 0.072)    # for microwave
print(x.properties)

x = Wave(frequency = 21e17)     # for X-ray
y = x.properties; print(y)
print("\nWavelength (m): ", y.get("wavelength"))
print("\nWavenumber:", 1/y.get("wavelength"))
```

```
>>> {'wavelength': 0.072, 'frequency': 4164000000.0, 'energy': 2.759e-24}
{'wavelength': 1.428e-10, 'frequency': 2.1e+18, 'energy': 1.391e-15}
Wavelength (m):  1.428e-10
Wavenumber: 7002801120.44818
```

# 玻尔轨道中电子的能量

位于给定玻尔轨道（轨道序号）中的电子能量（焦耳），例如氢原子（原子序数 = 1），可以使用模块 `energy_of_hydrogen_orbital` 计算。

给定玻尔轨道中电子的能量 (`E[n]`) 由下式给出：`E[n] = E[o]/n²`，其中 `E[o]` 是其基态能量，‘n’ 是主量子数。

计算第 4 玻尔轨道中电子的能量，如果基态能量为 –13.6 eV。

`E[4] = E[o]/n² = –13.6 /4² = –0.85 eV.`

1 eV = 1.60218 × 10^(–19) J，因此 –0.85 eV = -1.362 × 10^(–19) J

```python
from chemlib import energy_of_hydrogen_orbital

Orbital = 4
print(energy_of_hydrogen_orbital(Orbital))
```

```
>>> -1.36247340345e-19
```

# 结论




本章涵盖了 `chemlib` 包的基础功能。内容包括获取元素数据、估算原子百分比以及经验公式。文中展示了配平化学反应的代码。同样，也包含了 pH 或 pOH 的计算以及摩尔浓度的计算。此外，还讨论了根据两个半电池计算电极电势、基于法拉第定律估算电解参数（如电流效率数据）以及电沉积物的重量。

# 加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 9 章

## 用于化学计算的 ChemPy

# 简介

本章总结了 `ChemPy` 包不可或缺的功能。它内置了许多用于物理化学特定参数的函数，涵盖了摩尔质量计算、反应物和产物的化学计量摩尔分数数据。提供了用于化学反应的 LaTeX、Unicode 和 .html 格式的显示函数。内容包括配平化学方程式和离子平衡反应。还总结了用于估算反应速率、活化能和阿伦尼乌斯因子的算法。

# 结构

*   安装和导入 `ChemPy`

*   获取化合物的摩尔质量

*   LaTeX、Unicode 和 .html 格式

*   配平化学方程式

*   化学计量摩尔质量分数

*   配平离子平衡方程

*   离子强度

*   `.chemistry.Reaction` 模块

*   在网络上发布反应

*   反应的 LaTeX 形式

*   反应的 Unicode 形式

*   相数

*   反应速率

*   按原子序数分隔元素

*   导出单位

*   `.kinetics.arrhenius` 模块

### 安装和导入 ChemPy

`ChemPy` 是一个用于分析化学动力学和平衡参数、配平化学方程式以及研究选定物理化学概念（如德拜-休克尔理论、阿伦尼乌斯方程等）的 Python 包。

pip 安装命令为：`python -m pip install --user chempy`

### 获取化合物的摩尔质量

可以通过模块 `from chempy import Substance` 后跟 `Substance.from_formula` 来获取化合物的摩尔质量。

```python
# 六水合硫酸亚铁铵的摩尔质量
from chempy import Substance
x = Substance.from_formula('FeSO4.(NH4)2SO4.6H2O')
print(x.mass)
```

```
>>> 392.12500000000006
```

### LaTeX、Unicode 和 .html 格式

函数 `.unicode_name`、`.latex_name` 和 `.html_name` 分别返回给定化合物分子式的 LaTeX、Unicode 和 .html 格式。

```python
from chempy import Substance
x = Substance.from_formula('FeSO4.(NH4)2SO4.6H2O')
print("Unicode")
print(x.unicode_name)
print("\nLaTeX")
print(x.latex_name)
print("\nhtml")
print(x.html_name)
```

```
>>> Unicode
FeSO₄·(NH₄)₂SO₄·6H₂O
LaTeX
FeSO_{4}\cdot (NH_{4})_{2}SO_{4}\cdot 6H_{2}O
html
FeSO<sub>4</sub>&sdot;(NH<sub>4</sub>)<sub>2</sub>SO<sub>4</sub>&sdot;6H<sub>2</sub>O
```

这可以用于发布网页。

### 配平化学方程式

化学方程式可以基于函数 `balance_stoichiometry({Reactants}, {Products})` 进行配平，可以通过 `from chempy import balance_stoichiometry` 导入。

**示例**：2 K[3]Fe(CN)[6] + 6 H[2]SO[4] → 3 K[2]SO[4] + Fe2[3] + 12 HCN

```python
from chempy import balance_stoichiometry
R1 = "K3Fe(CN)6"  # 铁氰化钾
R2 = "H2SO4"
P1 = "K2SO4"
P2 = "Fe2(SO4)3"   # Fe2(SO4)3
P3 = "HCN"
reactants, products = balance_stoichiometry( {R1, R2}, {P1, P2,  P3})
print(reactants)
print(products)
```

```
>>> OrderedDict([('H2SO4', 6), ('K3Fe(CN)6', 2)])
OrderedDict([('Fe2(SO4)3', 1), ('HCN', 12), ('K2SO4', 3)])
```

**请注意，反应物和产物的化学计量系数值可以作为单独的有序字典返回。**

**# 返回 ValueError**：对于无法进行化学计量配平的反应，配平失败。不真实的反应无法配平。

```python
from chempy import balance_stoichiometry
R1 = "K4Fe(CN)6"  # 亚铁氰化钾
R2 = "H2SO4"
P1 = "K2SO4"
P2 = "Fe2(SO4)3"   # Fe2(SO4)3
P3 = "HCN"
reactants, products = balance_stoichiometry( {R1, R2}, {P1, P2,  P3})
print(reactants)
print(products)
```

```
>>> Traceback (most recent call last):
File "C:\Users\…", line 7, in <module>
    reactants, products = balance_stoichiometry( {R1, R2}, {P1, P2,  P3})
File "C:\Users\…\AppData\Roaming\Python\Python310\site-packages\chempy\chemistry.py", line 1569, in balance_stoichiometry
    raise ValueError("Failed to balance reaction")
ValueError: Failed to balance reaction
```

### 化学计量摩尔质量分数

化学计量配平反应中反应物和产物的摩尔质量分数可以通过模块 `from chempy import mass_fractions` 返回。

**示例**：2 K[3]Fe(CN)[6] + 6 H[2]SO[4] → 3 K[2]SO[4] + Fe2[3] + 12 HCN

计算数据与 *表 9.1* 完全匹配：

| **化合物** | **摩尔质量 (m)** | **n × m** | **摩尔质量分数** |
| :--- | :--- | :--- | :--- |
| **反应物** | | | |
| K[3]Fe(CN)[6] | 329.25 | 2 × 329.25 =658.5 | 658.5 / (658.5 + 588.42) =0.5281 |
| H[2]SO[4] | 98.07 | 6 × 98.07 =588.42 | 588.42/ (658.5 + 588.42) =0.4719 |
| | 0.5281 +  0.4719 = 1 | | |
| **产物** | | | |
| K[2]SO[4] | 174.25 | 3 × 174.25 =522.75 | 522.75 / (522.75 + 399.86 + 324.36) = 0.4192 |
| Fe2[3] | 399.86 | 1 × 399.86 =399.86 | 399.86 / (522.75 + 399.86 + 324.36) = 0.3207 |
| HCN | 27.03 | 12 × 27.03 =324.36 | 324.36/ (522.75 + 399.86 + 324.36) = 0.2601 |
| | 0.4192 + 0.3207 + 0.2601 = 1 |

**表 9.1：** 反应物和产物的摩尔质量分数

(n = 化学计量系数)

```python
from chempy import balance_stoichiometry
R1 = "K3Fe(CN)6"  # 铁氰化钾
R2 = "H2SO4"
P1 = "K2SO4"
P2 = "Fe2(SO4)3"   # Fe2(SO4)3
P3 = "HCN"
reactants, products = balance_stoichiometry( {R1, R2}, {P1, P2,  P3})
from chempy import mass_fractions
r = mass_fractions(reactants)
p = mass_fractions(products)
print(r)
print(p)
```

```
>>> {'H2SO4': 0.471905430290350, 'K3Fe(CN)6': 0.528094569709650}
{'Fe2(SO4)3': 0.320674541060036, 'HCN': 0.260088835937413, 'K2SO4': 0.419236623002551}
```

这些摩尔质量分数也可以通过使用配平后的反应，从反应物和产物的摩尔质量以及化学计量系数中获得。# 配平方程式以获得化学计量系数 (n)。

```python
from chempy import balance_stoichiometry
R1 = "K3Fe(CN)6"  # 铁氰化钾
R2 = "H2SO4"; P1 = "K2SO4"; P2 = "Fe2(SO4)3"; P3 = "HCN"
reactants, products = balance_stoichiometry( {R1, R2}, {P1, P2,  P3})
print(reactants); print(products); print(reactants[R1])  
# 从字典的键中，可以获取 "n"。
print(reactants[R2]); print(products[P1]); print(products[P2]); print(products[P3])
# 获取反应物和产物的摩尔质量
from chempy import Substance
r1 = Substance.from_formula(R1); r2 = Substance.from_formula(R2)
p1 = Substance.from_formula(P1); p2 = Substance.from_formula(P2)
p3 = Substance.from_formula(P3); print(r1.unicode_name, r1.mass); print(r2.unicode_name, r2.mass); print(p1.unicode_name, p1.mass); print(p2.unicode_name, p2.mass); print(p3.unicode_name, p3.mass)
# 根据配平后的方程式计算每个反应物和产物的摩尔分数
```



# 离子平衡方程式的配平

涉及离子平衡的反应，特别是氧化还原反应，可以使用 `Equilibrium` 模块来解决，并通过 `from chempy import Equilibrium` 导入。

```python
# 8 H+ +  MnO4- + 5 e- = Mn2+ + 4H2O
from chempy import Equilibrium
from sympy import symbols  # SymPy is imported
x, y, z = symbols('x y z')
a = Equilibrium({'H+': 8, 'e-': 5, 'MnO4-': 1}, {'H2O': 4, 'Mn+2': 1}, x)
b = Equilibrium({'H2O': 2, 'O2': 1, 'e-': 4}, {'OH-': 4}, y)
n = Equilibrium.eliminate([a, b], 'e-')
r1 = a*n[0] + b*n[1]
print(n)
print(r1)
c = Equilibrium({'H2O': 1}, {'H+': 1, 'OH-': 1}, z)
n = r1.cancel(c)
print(n)
r2 = r1 + n*c
print(r2)
```

```
>>> [4, -5]
32 H+ + 4 MnO4- + 20 OH- = 26 H2O + 4 Mn+2 + 5 O2; x**4/y**5
20
12 H+ + 4 MnO4- = 6 H2O + 4 Mn+2 + 5 O2; x**4*z**20/y**5
```

```
4 Cd(OH)2(s) + 4 H2O = Cd4(OH)4+4 + 4 H+ + 8 OH-   7.94×10–91
H2O = H+ + OH–  10–14
4 Cd2+ + 4 H2O = Cd4(OH)4+4 + 4 H+    10–32.5
Cd(OH)2(s) = Cd2+ + OH– = 10–14.4
```

```python
from chempy import Equilibrium
a = Equilibrium({'H2O': 4, 'Cd+2': 4}, {'H+': 4, 'Cd4(OH)4+4': 1}, 10**-32.5)
b = Equilibrium({'Cd(OH)2(s)': 1}, {'OH-': 2, 'Cd+2': 1}, 10**-14.4)
Equilibrium.eliminate([a, b], 'Cd+2')
print(1*a + 4*b)
a = Equilibrium({'H2O': 4, 'Cd(OH)2(s)': 4}, {'H+': 4,'OH-': 8,'Cd4(OH)4+4': 1}, 7.94e-91)
b = Equilibrium({'H2O': 1}, {'OH-': 1, 'H+': 1}, 10**-14)
a.cancel(b)
print(a - 4*b)
```

```
>>> 4 Cd(OH)2(s) + 4 H2O = Cd4(OH)4+4 + 4 H+ + 8 OH-; 7.94e-91
4 Cd(OH)2(s) = Cd4(OH)4+4 + 4 OH-; 7.94e-35
```

# 离子强度

电解质的离子强度计算公式为：μ = ½ × ∑[C[i] × Z[i]²]，其中 C[i] 是离子的摩尔浓度，Z[i] 是离子的相应化合价。

计算 0.25 M K2SO4 的离子强度。

电离：K2SO4 → 2K+ + SO42-

K+ : 浓度 (C[K]) = 0.5 M；化合价 (Z[K]) = 1
SO42- : 浓度 (C[SO4]2-) = 0.25 M；化合价 (Z[SO4]2-) = 2

μ = ½ × ([C[K] × Z[K]²] + [C[SO4]2- × (Z[SO4]2-)²]) = ½ × ([0.5 × 1²] + [0.25 × 2²]) = ½ × ([0.5] + [1]) = 0.75.

通过导入模块 `chempy.electrolytes import ionic_strength`，可以计算 μ。

但可能会给出关于质量摩尔浓度或电荷中性的警告。

```python
from chempy.electrolytes import ionic_strength
a = ionic_strength({'K+': 0.5, 'SO42-': 1})
print(a)
```

```
>>> Warning (from warnings module):
File "C:\Users\…\AppData\Roaming\Python\Python310\site-packages\chempy\electrolytes.py", line 84
    warnings.warn("Molalities not charge neutral: %s" % str(net))
UserWarning: Molalities not charge neutral: -0.5
0.75
```

# .chemistry.Reaction 模块

此模块可以获取许多内置函数，例如反应级数（净活性反应物的化学计量值）、反应物和产物的化学计量数据、速率表达式、反应的 HTML / LaTeX 格式等。

示例：2 K3Fe(CN)6 + 6 H2SO4 → 3 K2SO4 + Fe2(SO4)3 + 12 HCN

```python
import chempy
a = chempy.chemistry.Reaction({'K3Fe(CN)6': 2, 'H2SO4': 6}, {'K2SO4': 3,'Fe2(SO4)3': 1,'HCN': 12 })
print(a)
print(a.net_stoich(['K3Fe(CN)6', 'H2SO4', 'K2SO4', 'Fe2(SO4)3', 'HCN']))
print(a.order())
```

```
>>> 6 H2SO4 + 2 K3Fe(CN)6 -> Fe2(SO4)3 + 12 HCN + 3 K2SO4
(-2, -6, 3, 1, 12)
8
```

# 反应的 Web 发布

反应的 `.html` 代码可以通过 `Reaction.from_string` 进行 Web 发布。

```python
import chempy
from chempy import Substance
from chempy import Reaction
keys_values = 'H2SO4 K3Fe(CN)6 Fe2(SO4)3 HCN K2SO4'.split()
x = {k: Substance.from_formula(k) for k in keys_values}
a = Reaction.from_string("6 H2SO4 + 2 K3Fe(CN)6 -> Fe2(SO4)3 + 12 HCN + 3 K2SO4", x)
print(a.html(x))
```

```
>>> 6 H<sub>2</sub>SO<sub>4</sub> + 2 K<sub>3</sub>Fe(CN)<sub>6</sub> &rarr; Fe<sub>2</sub>(SO<sub>4</sub>)<sub>3</sub> + 12 HCN + 3 K<sub>2</sub>SO<sub>4</sub>
```

因此，`.html` 标签为：

```html
<html>
6 H<sub>2</sub>SO<sub>4</sub>+2 K<sub>3</sub>Fe(CN)<sub>6</sub> &rarr; Fe<sub>2</sub>(SO<sub>4</sub>)<sub>3</sub>+12 HCN + 3 K<sub>2</sub>SO<sub>4 </sub></html>
```

# 反应的 LaTeX 格式

这类似于使用 `Reaction.from_string` 进行 `.html` 格式转换，但使用的是 `.latex()` 方法。

```python
import chempy
from chempy import Substance
from chempy import Reaction
keys_values = 'H2SO4 K3Fe(CN)6 Fe2(SO4)3 HCN K2SO4'.split()
x = {k: Substance.from_formula(k) for k in keys_values}
a = Reaction.from_string("6 H2SO4 + 2 K3Fe(CN)6 -> Fe2(SO4)3 + 12 HCN + 3 K2SO4", x)
print(a.latex(x))
```

```
>>> 6 H_{2}SO_{4} + 2 K_{3}Fe(CN)_{6} \rightarrow Fe_{2}(SO_{4})_{3} + 12 HCN + 3 K_{2}SO_{4}
```

# 反应的 Unicode 格式

这类似于使用 `Reaction.from_string` 进行 `.html` 格式转换，但使用的是 `.unicode()` 方法。

```python
import chempy
from chempy import Substance
from chempy import Reaction
keys_values = 'H2SO4 K3Fe(CN)6 Fe2(SO4)3 HCN K2SO4'.split()
x = {k: Substance.from_formula(k) for k in keys_values}
a = Reaction.from_string("6 H2SO4 + 2 K3Fe(CN)6 -> Fe2(SO4)3 + 12 HCN + 3 K2SO4", x)
print(a.unicode(x))
```

```
>>> 6 H₂SO₄ + 2 K₃Fe(CN)₆ → Fe₂(SO₄)₃ + 12 HCN + 3 K₂SO₄
```

# 相数

可以通过模块 `from chempy import Species` 和 `phase_idx` 方法返回可能存在的相索引数量。

```python
from chempy import Species
a = Species.from_formula('H2O')
b = Species.from_formula('H2O(l)')
c = Species.from_formula('H2O(g)')
d = Species.from_formula('NaCl(aq)', ['(aq)'],default_phase_idx=None)
print(a.phase_idx)
print(b.phase_idx)
print(c.phase_idx)
print(d.phase_idx)
```

```
>>> 0
2
3
1
```

# 反应速率

通过 `import ReactionSystem` 和 `.rates` 方法可以返回反应速率。

```python
# Reaction: 3 x -> y  k = 10
from chempy import Reaction
from chempy import ReactionSystem
a = Reaction({'x': 3}, {'y': 1}, 10.0)
r = ReactionSystem([a])
k = r.rates({'x': 2, 'y': 7})
print(abs(k['x']))
print(k['y'])
```

```
>>> 240.0
80.0
```

# 按原子序数区分元素

可以通过 `.composition` 方法（需导入 `Substance`）返回化合物中各组成原子的原子序数形式的原子组成。它以字典形式返回。

**示例**：一种沉淀化合物的化学式为：CoO2.MnO.Fe(OH)2。

该化合物含有 1 个 – Co，5 个 – O，1 个 – Mn，1 个 – Fe，1 个 – H

原子序数：Co – 27，O – 8，Mn – 25，Fe – 26，H – 1

```python
from chempy import Substance
x = Substance.from_formula('K3Fe(CN)6')
print(x.composition)
```




`x = Substance.from_formula('CoO2.MnO.Fe(OH)2')`

`print(x.composition)`

`print(x.composition.get(8)) # O has atomic number 8`

`>>>`

`{19: 3, 26: 1, 6: 6, 7: 6}`

`{27: 1, 8: 5, 25: 1, 26: 1, 1: 2}`

`5`

# 导出单位

从默认的国际单位制单位 `chempy.units.default_units`，可以推导出特定的单位。

该模块中的字典是：

```
SI_base_registry = {
    'length': default_units.metre,
    'mass': default_units.kilogram,
    'time': default_units.second,
    'current': default_units.ampere,
    'temperature': default_units.kelvin,
    'luminous_intensity': default_units.candela,
    'amount': default_units.mole
}
```

允许的导出单位的键如下所列：

`'diffusion'`

`'electrical_mobility'`

`'permittivity'`

`'charge'`

`'energy'`

`'concentration'`

`'density'`

`'radiolytic_yield'`

```
import chempy
A, s, kg = chempy.units.default_units.meter, chempy.units.default_units.second, chempy.units.default_units.kilogram
print(chempy.units.get_derived_unit(chempy.units.SI_base_registry, 'electrical_mobility'))
m, s = chempy.units.default_units.meter, chempy.units.default_units.second
print(chempy.units.get_derived_unit(chempy.units.SI_base_registry, 'diffusion'))
```

`>>>`

`1.0 s**2*A/kg`

`1.0 m**2/s`

# .kinetics.arrhenius 模块

此模块包含与化学动力学相关的各种捆绑函数。

根据阿伦尼乌斯方程计算速率常数：`k = A.e(–E[a]/RT)`，其中 'A' 是阿伦尼乌斯因子，`E[a]` 是活化能（焦耳），'R' 是摩尔气体常数（8.314 J.K^(–1).mol. ^(–1)），'T' 是温度（开尔文）。

**示例**：计算一个假设反应在 313 K 下的速率常数，如果阿伦尼乌斯因子为 3×10¹⁰，活化能为 11×10² J。

`k = A.e(–E[a]/RT) = 3×10¹⁰ × e(–11×10² / (8.314 × 313)) = 1.9658 ×10¹⁰.`

```
import chempy
k = chempy.kinetics.arrhenius.ArrheniusParam(3e10, 11e2)
print('%.5g' % k(313.3)) # % for decimals
```

`>>>`

`1.9667e+10`

ChemPy 捆绑了许多模块来模拟反应动力学参数。例如，`chempy.kinetics.ode` 和 `chempy.kinetics.rates` 模块包含许多用于构建常微分方程组的函数，这些方程组可以积分以模拟浓度数据、反应速率等。要分析离子的德拜-休克尔离子半径，可以使用 `chempy.properties.debye_huckel_radii` 模块。

同样，使用 `chempy.thermodynamics.expressions` 模块，可以模拟热力学参数。

# 结论

本章涵盖了 ChemPy 模块的基础知识。简要讨论了摩尔质量计算、LaTeX、Unicode 和用于网络发布分子结构及反应的 HTML 格式。通过示例说明了化学方程式配平、摩尔分数的化学计量计算以及离子强度的计算。还讨论了反应速率和系统中相数的计算。概述了从基本单位推导导出单位以及使用阿伦尼乌斯模块进行化学动力学的代码。

# 加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 10 章

# 用于原子和离子数据的 Mendeleev 包

# 简介

本章概述了与 Mendeleev 包相关的重要函数，该包主要包含各种元素原子参数的数据库，例如原子半径、相变、晶格常数、摩尔热容、电子亲和能、电负性、偶极极化率、氧化态等。包含了获取元素可能电离能、离子半径和晶体半径、放射性同位素参数（如质量数、半衰期、g 因子、四极矩、自旋等）的代码。还讨论了基于斯莱特规则估算有效核电荷的算法，以及鲍林、奥尔德-罗乔和马利肯标度的电负性数据。

# 结构

*   安装和导入 Mendeleev

*   获取元素属性

*   获取元素的氧化态

*   元素的电离能

*   获取同位素参数

*   获取离子半径和晶体半径

*   有效核电荷

*   电负性

*   获取元素数据

# 安装和导入 Mendeleev

Mendeleev 是一个基于元素周期表获取元素各种原子属性的 Python 包。

可以通过 `pip install mendeleev` 进行 pip 安装。

# 获取元素属性

使用函数 `from mendeleev import element`，可以根据元素的符号获取原子的属性。

```
from mendeleev import element
print (element(27))  # fetching element from atomic number
print(element('Mn').atomic_radius)
print(element('Fe').molar_heat_capacity)
print(element('C').phase_transitions)
print(element('Si').lattice_constant)
print(element('Cl').electron_affinity)
```

`>>>`

`27 Co Cobalt`

`140.0`

`25.1`

`[6 Tm=4762.15 Tb=4098.15, 6 Tm=4713.15 Tb=None]`

`5.43`

`3.612725`

可以使用 `from mendeleev import element` 获取以下属性。

`abundance_crust`

`abundance_sea`

`annotation`

`atomic_number`

`atomic_radius`

`atomic_volume`

`atomic_weight`

`block`

`cas`

`covalent_radius_bragg`

`cpk_color`

`density`

`description`

`dipole_polarizability`

`discoverers`

`discovery_location`

`discovery_year`

`ec   # Electronic Configuration`

`econf`

`electron_affinity`

`en_pauling  # electronegativity Pauling’s scale`

`evaporation_heat`

`fusion_heat`

`gas_basicity`

`geochemical_class`

`goldschmidt_class`

`group`

`group_id`

`heat_of_formation`

```
from mendeleev import element
print(element('Mn').description)
print(element('Mn').ec)
print(element('Mn').econf)
```

`>>>`

`Grey brittle metallic transition element.` `Rather electropositive, combines with some non-metals when heated.` `Discovered in 1774 by Scheele.`

`1s2 2s2 2p6 3s2 3p6 3d5 4s2`

`[Ar] 3d5 4s2`

# 获取元素的氧化态

使用 `.oxistates`，可以获取元素的可能氧化态。

```
from mendeleev import element
print(element('S').oxistates)
print(element('Mn').oxistates)
print(element('O').oxistates)
```

`>>>`

`[-2, 2, 4, 6]`

`[2, 3, 4, 6, 7]`

`[-2]`

# 元素的电离能

使用 `.ionenergies`，可以获取元素的可能电离能。值以字典形式返回。

```
from pprint import pprint
from mendeleev import element
pprint(element('He').ionenergies)
print('')
pprint(element('Ru').ionenergies)
```

`>>>`

`{1: 24.587387936, 2: 54.41776311}`

`{1: 7.3605,`

`2: 16.76,`

`3: 28.47,`

`4: 45.0,`

`5: 59.0,`

`6: 76.0,`

`7: 93.0,`

`8: 110.0,`

`9: 178.4,`

`10: 198.0,`

`11: 219.9,`

`12: 245.0,`

`13: 271.0,`

`14: 295.9,`

`15: 348.0,`

`16: 376.25,`

`17: 670.0,`

`18: 723.0,`

`19: 784.0,`

`20: 845.0,`

`21: 905.0,`

`22: 981.0,`

`23: 1048.0,`

`24: 1115.0,`

`25: 1187.0,`

`26: 1253.0,`

`27: 1447.0,`

`28: 1506.7,`

`29: 1577.0,`

`30: 1659.0,`

`31: 1743.0,`

`32: 1794.0,`

`33: 1949.0,`

`34: 2013.037,`

`35: 4758.0,`

`36: 4939.0,`

`37: 5136.0,`

`38: 5330.0,`

`39: 5647.0,`

`40: 5862.0,`

`41: 6137.0,`

`42: 6311.72,`

`43: 26229.894,`

`44: 27033.5}`

由此，可以根据键值分离出特定的电离能。

# 获取同位素参数

使用 `.isotopes`，可以获取元素的可能同位素参数。

可以获取以下参数：

`abundance`





`丰度不确定性`

`原子序数`

`发现年份`

`g 因子`

`g 因子不确定性`

`半衰期`

`半衰期不确定性`

`半衰期单位`

`是否具有放射性`

`质量`

`质量数`

`质量不确定性`

`宇称`

`电四极矩`

`电四极矩不确定性`

`自旋`

```python
from pprint import pprint
from mendeleev import element
pprint(element('U').isotopes)
```

```
>>> [<Isotope(Z=92, A=215, mass=215.0267(1), abundance=None)>,
<Isotope(Z=92, A=216, mass=216.02476(3), abundance=None)>,
<Isotope(Z=92, A=217, mass=217.02466(9), abundance=None)>,
<Isotope(Z=92, A=218, mass=218.02350(1), abundance=None)>,
<Isotope(Z=92, A=219, mass=219.02501(1), abundance=None)>,
<Isotope(Z=92, A=220, mass=220.0247(1), abundance=None)>,
<Isotope(Z=92, A=221, mass=221.02632(8), abundance=None)>,
<Isotope(Z=92, A=222, mass=222.02606(6), abundance=None)>,
<Isotope(Z=92, A=223, mass=223.02796(6), abundance=None)>,
<Isotope(Z=92, A=224, mass=224.02764(2), abundance=None)>,
<Isotope(Z=92, A=225, mass=225.02939(1), abundance=None)>,
<Isotope(Z=92, A=226, mass=226.02934(1), abundance=None)>,
<Isotope(Z=92, A=227, mass=227.031181(9), abundance=None)>,
<Isotope(Z=92, A=228, mass=228.03137(1), abundance=None)>,
<Isotope(Z=92, A=229, mass=229.033506(6), abundance=None)>,
<Isotope(Z=92, A=230, mass=230.033940(5), abundance=None)>,
<Isotope(Z=92, A=231, mass=231.036292(3), abundance=None)>,
<Isotope(Z=92, A=232, mass=232.037155(2), abundance=None)>,
<Isotope(Z=92, A=233, mass=233.039634(2), abundance=None)>,
<Isotope(Z=92, A=234, mass=234.040950(1), abundance=0.0054(5))>,
<Isotope(Z=92, A=235, mass=235.043928(1), abundance=0.7204(6))>,
<Isotope(Z=92, A=236, mass=236.045566(1), abundance=None)>,
<Isotope(Z=92, A=237, mass=237.048728(1), abundance=None)>,
<Isotope(Z=92, A=238, mass=238.050787(2), abundance=99.274(1))>,
<Isotope(Z=92, A=239, mass=239.054292(2), abundance=None)>,
<Isotope(Z=92, A=240, mass=240.056592(3), abundance=None)>,
<Isotope(Z=92, A=241, mass=241.0603(2), abundance=None)>,
<Isotope(Z=92, A=242, mass=242.0629(2), abundance=None)>,
<Isotope(Z=92, A=243, mass=243.0671(3), abundance=None)>]
```

## 获取衰变模式

```python
from pprint import pprint
from mendeleev import isotope
pprint(isotope("U", mass_number=235).decay_modes)
```

```
>>> [<IsotopeDecayMode(id=5003, isotope_id=3160, mode='A', intensity=100.0)>,
<IsotopeDecayMode(id=5004, isotope_id=3160, mode='SF', intensity=7.0)>,
<IsotopeDecayMode(id=5005, isotope_id=3160, mode='20Ne', intensity=8.0)>,
<IsotopeDecayMode(id=5006, isotope_id=3160, mode='25Ne', intensity=8.0)>,
<IsotopeDecayMode(id=5007, isotope_id=3160, mode='28Mg', intensity=8.0)>]
```

各种放射性衰变模式的 ASCII 表示法列于表 10.1：

| **ASCII** | **Unicode** | **描述** |
| --- | --- | --- |
| A | α | α衰变 |
| p | p | 质子发射 |
| 2p | 2p | 双质子发射 |
| n | n | 中子发射 |
| 2n | 2n | 双中子发射 |
| EC | ϵ | 电子俘获 |
| e+ | e^+ | 正电子发射 |
| B+ | β^+ | β^+衰变 (β^+ = ϵ + e^+) |
| B- | β^− | β衰变 |
| 2B- | 2β | 双β衰变 |
| 2B+ | 2β^+ | 双β+衰变 |
| B-n | β^−  n | β^−缓发中子发射 |
| B-2n | β^− 2n | β^−缓发双中子发射 |
| B-3n | β^− 3n | β^−缓发三中子发射 |
| B+p | β^+  p | β^+缓发质子发射 |
| B+2p | β^+  2p | β^+缓发双质子发射 |
| B+3p | β^+ 3p | β^+缓发三质子发射 |
| B-A | β^− α | β^−缓发αα发射 |
| B+A | β^+ α | β^+缓发α发射 |
| B-d | β^− d | β^−缓发氘核发射 |
| B-t | β^− t | β^−缓发氚核发射 |
| IT | IT | 内部跃迁 |
| SF | SF | 自发裂变 |
| B+SF | β+ SF | β^+缓发裂变 |
| B-SF | β^−   SF | β^−缓发裂变 |
| 24Ne | 24Ne | 重团簇发射 |

**表 10.1：** 各种衰变模式的 ASCII 表示法

```python
from mendeleev import isotope
print(isotope("U", mass_number=235))
```

```
>>> atomic_number=   92, mass_number=  235, mass=235.043928(1), abundance=0.7204(6)
```

## 获取离子半径和晶体半径

可以使用模块 `import IonicRadius` 返回基于所选元素电荷的离子半径数据。

```python
from mendeleev import element
from mendeleev import IonicRadius
for x in element('Fe').ionic_radii:
    print(x)
```

```
>>> charge=   2, coordination=IV   , crystal_radius=77.000, ionic_radius=63.000
charge=   2, coordination=IVSQ , crystal_radius=78.000, ionic_radius=64.000
charge=   2, coordination=VI   , crystal_radius=75.000, ionic_radius=61.000
charge=   2, coordination=VI   , crystal_radius=92.000, ionic_radius=78.000
charge=   2, coordination=VIII , crystal_radius=106.000, ionic_radius=92.000
charge=   3, coordination=IV   , crystal_radius=63.000, ionic_radius=49.000
charge=   3, coordination=V    , crystal_radius=72.000, ionic_radius=58.000
charge=   3, coordination=VI   , crystal_radius=69.000, ionic_radius=55.000
charge=   3, coordination=VI   , crystal_radius=78.500, ionic_radius=64.500
charge=   3, coordination=VIII , crystal_radius=92.000, ionic_radius=78.000
charge=   4, coordination=VI   , crystal_radius=72.500, ionic_radius=58.500
charge=   6, coordination=IV   , crystal_radius=39.000, ionic_radius=25.000
```

`import IonicRadius` 可以获取相关的元素属性。

```python
from pprint import pprint
from mendeleev import element
from mendeleev import IonicRadius
pprint(element('Fe').nvalence)
```

```
>>> <bound method Element.nvalence of Element(
abundance_crust=56300.0,
abundance_sea=0.002,
annotation='',
atomic_number=26,
atomic_radius=140.0,
atomic_radius_rahm=237.0,
atomic_volume=7.1,
atomic_weight=55.845,
atomic_weight_uncertainty=0.002,
block='d',
c6=482.0,
c6_gb=548.0,
cas='7439-89-6',
covalent_radius_bragg=140.0,
covalent_radius_cordero=142.0,
covalent_radius_pyykko=115.99999999999999,
covalent_radius_pyykko_double=109.0,
covalent_radius_pyykko_triple=102.0,
cpk_color='#ffa500',
density=7.87,
```

**描述**：银白色、可锻、可延展的金属过渡元素，有九种同位素，是地壳中第四丰富的元素。作为微量元素被生物体所需（用于人体血红蛋白）。化学性质相当活泼，在潮湿空气中会氧化，能从稀酸中置换出氢，并与非金属元素结合。

```
dipole_polarizability=62.0,
dipole_polarizability_unc=4.0,
discoverers='Known to the ancients.',
discovery_location=None,
discovery_year=None,
ec=<ElectronicConfiguration(conf="1s2 2s2 2p6 3s2 3p6 3d6 4s2")>,
econf='[Ar] 3d6 4s2',
electron_affinity=0.151,
en_allen=10.64,
en_ghosh=0.13925320000000002,
en_pauling=1.83,
evaporation_heat=340.0,
fusion_heat=13.8,
gas_basicity=731.1,
geochemical_class='major',
glawe_number=71,
goldschmidt_class='siderophile',
group=<Group(symbol=VIIIB, name=)>,
group_id=8,
heat_of_formation=415.5,
ionic_radii=[IonicRadius(
atomic_number=26,
charge=2,
coordination='IV',
crystal_radius=77.0,
econf='3d6',
id=149,
ionic_radius=63.0,
most_reliable=False,
origin='',
spin='HS',
), IonicRadius(
atomic_number=26,
charge=2,
coordination='IVSQ',
crystal_radius=78.0,
econf='3d6',
id=150,
ionic_radius=64.0,
most_reliable=False,
origin='',
spin='HS',
), IonicRadius(
atomic_number=26,
charge=2,
coordination='VI',
crystal_radius=75.0,
econf='3d6',
id=151,
ionic_radius=61.0,
most_reliable=False,
origin='estimated, ',
spin='LS',
), IonicRadius(
atomic_number=26,
charge=2,
coordination='VI',
crystal_radius=92.0,
econf='3d6',
id=152,
ionic_radius=78.0,
most_reliable=True,
origin='from r³ vs V plots, ',
spin='HS',
), IonicRadius(
atomic_number=26,
```





# 有效核电荷

屏蔽电子减弱了原子核与价壳层电子之间的吸引力。因此，外层电子所感受到的有效核电荷总是小于原子核中质子的净正电荷。亚层的有效核电荷可以根据斯莱特规则进行计算。

电子的有效核电荷（`Z[eff]`）表示为：`Z[eff] = Z – S`，其中“Z”指原子核中的质子数，“S”是屏蔽常数。

使用斯莱特规则，可以根据以下图示（*图 10.1*）和表格*（表 10.2）*估算“S”的值：

![](img/Figure-10.1.jpg)

**图 10.1：** s、p、d 和 f 轨道中电子的屏蔽值

| **轨道** | **n** | **(n-1)** | **(n-2), (n–3)** |
| :--- | :--- | :--- | :--- |
| 1s | 0.3 | - | - |
| ns 或 np | 0.35 | 0.85 | 1 |
| nd 或 nf | 0.35 | 1 | 1 |

**表 10.2：** 估算轨道中电子的屏蔽值

计算 S 的通用公式如下：

计算钙原子 4s 轨道中电子的有效核电荷。

钙的原子序数（Z）为 20。电子排布为：1s² 2s² 2p⁶ 3s² 3p⁶ 4s²

它有 10 个内层电子（n = 1 和 n = 2），即 n = 1 有 2 个电子，n = 2 有 8 个电子，n = 3 有 8 个电子。因此 n = 4，(n–1) = 3，(n–2) = 2…

因此，(1s)²(2s,2p)⁸(3s,3p)⁸(4s,4p)^(2-1)

`S = 1.00(#e-)[n-2] + 0.85(#e-)[n-1] + 0.35(#e-)n`

`S = (2 x 1.00) + (8 x 1.00) + (8 x 0.85) + (1 x 0.35 = 17.15)`

`Z[eff] = (Z – S) 20 - 17.15 = 2.85`

```python
from mendeleev import element
from mendeleev import IonicRadius
print(element('Ca').zeff(n = 4, o ='s'))  # o for orbital sub shell
```
```
>>> 2.849999999999998
```

铂（Z = 78）中 6s¹ 电子的 `Z[eff]`

1s² 2s² 2p⁶ 3s² 3p⁶ 4s² 3d¹⁰ 4p⁶ 5s² 4d¹⁰ 5p⁶ 6s¹ 4f¹⁴ 5d⁹

(1s)² (2s,2p)⁸ (3s,3p)⁸ (3d)¹⁰(4s, 4p)⁸ (4d)¹⁰ (4f)¹⁴ (5s,5p)⁸ (5d)⁹ (6s)^(1-1)

`S = (1.00x2) + (1.00x8) + (1.00x8) + (1.00x10) + (1.00x8) + (1.00x10) + (1.00x14) + (0.85x17) = 74.45.`

`Z[eff] = 78 - 74.45 = 3.55`

```python
from mendeleev import element
from mendeleev import IonicRadius
print(element('Pt').zeff(n = 6, o ='s'))
```
```
>>> 3.549999999999997
```

铜（Z = 29）中 3d 电子的 `Z[eff]`

1s² 2s² 2p⁶ 3s² 3p⁶ 3d¹⁰ 4s¹

(1s)²(2s,2p)⁸(3s,3p)⁸(3d)^(10-1)(4s,4p)¹

`S = (2x1.00) + (8x1.00) + (8x1.00) + (9x0.35) = 21.15`

在此，4s 的“S”值 21.15 必须忽略，因为它是外层轨道。

`Z[eff] = 29 - 21.15 = 3.55`

```python
from mendeleev import element
from mendeleev import IonicRadius
print(element('Cu').zeff(n = 3, o ='d'))
```
```
>>> 7.850000000000001
```

---

`charge=2,`

`coordination='VIII',`

`crystal_radius=106.0,`

`econf='3d6',`

`id=153,`

`ionic_radius=92.0,`

`most_reliable=False,`

`origin='calculated, ',`

`spin='HS',`

`), IonicRadius(`

`atomic_number=26,`

`charge=3,`

`coordination='IV',`

`crystal_radius=63.0,`

`econf='3d5',`

`id=154,`

`ionic_radius=49.0,`

`most_reliable=True,`

`origin='',`

`spin='HS',`

`), IonicRadius(`

`atomic_number=26,`

`charge=3,`

`coordination='V',`

`crystal_radius=72.0,`

`econf='3d5',`

`id=155,`

`ionic_radius=57.99999999999999,`

`most_reliable=False,`

`origin='',`

`spin='',`

`), IonicRadius(`

`atomic_number=26,`

`charge=3,`

`coordination='VI',`

`crystal_radius=69.0,`

`econf='3d5',`

`id=156,`

`ionic_radius=55.00000000000001,`

`most_reliable=False,`

`origin='from r³ vs V plots, ',`

`spin='LS',`

`), IonicRadius(`

`atomic_number=26,`

`charge=3,`

`coordination='VI',`

`crystal_radius=78.5,`

`econf='3d5',`

`id=157,`

`ionic_radius=64.5,`

`most_reliable=True,`

`origin='from r³ vs V plots, ',`

`spin='HS',`

`), IonicRadius(`

`atomic_number=26,`

`charge=3,`

`coordination='VIII',`

`crystal_radius=92.0,`

`econf='3d5',`

`id=158,`

`ionic_radius=78.0,`

`most_reliable=False,`

`origin='',`

`spin='HS',`

`), IonicRadius(`

`atomic_number=26,`

`charge=4,`

`coordination='VI',`

`crystal_radius=72.5,`

`econf='3d4',`

`id=159,`

`ionic_radius=58.5,`

`most_reliable=False,`

`origin='from r³ vs V plots, ',`

`spin='',`

`), IonicRadius(`

`atomic_number=26,`

`charge=6,`

`coordination='IV',`

`crystal_radius=39.0,`

`econf='3d2',`

`id=160,`

`ionic_radius=25.0,`

`most_reliable=False,`

`origin='from r³ vs V plots, ',`

`spin='',`

`)],`

`is_monoisotopic=None,`

`is_radioactive=False,`

`isotopes=[<Isotope(Z=26, A=45, mass=45.0155(3), abundance=None)>, <Isotope(Z=26, A=46, mass=46.0013(3), abundance=None)>, <Isotope(Z=26, A=47, mass=46.9923(5), abundance=None)>, <Isotope(Z=26, A=48, mass=47.98067(10), abundance=None)>, <Isotope(Z=26, A=49, mass=48.97343(3), abundance=None)>, <Isotope(Z=26, A=50, mass=49.962988(9), abundance=None)>, <Isotope(Z=26, A=51, mass=50.956855(2), abundance=None)>, <Isotope(Z=26, A=52, mass=51.9481134(2), abundance=None)>, <Isotope(Z=26, A=53, mass=52.945306(2), abundance=None)>, <Isotope(Z=26, A=54, mass=53.9396082(4), abundance=5.8(1))>, <Isotope(Z=26, A=55, mass=54.9382912(3), abundance=None)>, <Isotope(Z=26, A=56, mass=55.9349355(3), abundance=91.8(1))>, <Isotope(Z=26, A=57, mass=56.9353920(3), abundance=2.12(3))>, <Isotope(Z=26, A=58, mass=57.9332736(3), abundance=0.28(1))>, <Isotope(Z=26, A=59, mass=58.9348735(4), abundance=None)>, <Isotope(Z=26, A=60, mass=59.934070(4), abundance=None)>, <Isotope(Z=26, A=61, mass=60.936746(3), abundance=None)>, <Isotope(Z=26, A=62, mass=61.936792(3), abundance=None)>, <Isotope(Z=26, A=63, mass=62.940273(5), abundance=None)>, <Isotope(Z=26, A=64, mass=63.940988(5), abundance=None)>, <Isotope(Z=26, A=65, mass=64.945015(5), abundance=None)>, <Isotope(Z=26, A=66, mass=65.946250(4), abundance=None)>, <Isotope(Z=26, A=67, mass=66.950930(4), abundance=None)>, <Isotope(Z=26, A=68, mass=67.9529(2), abundance=None)>, <Isotope(Z=26, A=69, mass=68.9579(2), abundance=None)>, <Isotope(Z=26, A=70, mass=69.9604(3), abundance=None)>, <Isotope(Z=26, A=71, mass=70.9657(4), abundance=None)>, <Isotope(Z=26, A=72, mass=71.9686(5), abundance=None)>, <Isotope(Z=26, A=73, mass=72.9742(5), abundance=None)>, <Isotope(Z=26, A=74, mass=73.9778(5), abundance=None)>, <Isotope(Z=26, A=75, mass=74.9842(6), abundance=None)>, <Isotope(Z=26, A=76, mass=75.9886(6), abundance=None)>],`

`jmol_color='#e06633',`

`lattice_constant=2.87,`

`lattice_structure='BCC',`

`mendeleev_number=59,`

`metallic_radius=117.0,`

`metallic_radius_c12=126.0,`

`molar_heat_capacity=25.1,`

`molcas_gv_color='#e06633',`

`name='Iron',`

`name_origin='Anglo-Saxon: iron; symbol from Latin: ferrum (iron).',`

`period=4,`

`pettifor_number=61,`

`phase_transitions=[26 Tm=1811.15 Tb=3134.15],`

`proton_affinity=754.0,`

`screening_constants=[<ScreeningConstant(Z=  26, n=  1, s=s, screening=    0.6190)>, <ScreeningConstant(Z=  26, n=  2, s=p, screening=    3.9112)>, <ScreeningConstant(Z=  26, n=  2, s=s, screening=    7.4010)>, <ScreeningConstant(Z=  26, n=  3, s=d, screening=   14.8202)>, <ScreeningConstant(Z=  26, n=  3, s=p, screening=   13.2221)>, <ScreeningConstant(Z=  26, n=  3, s=s, screening=   12.3239)>, <ScreeningConstant(Z=  26, n=  4, s=s, screening=   20.5660)>],`

**来源**：从铁矿石中获得。纯金属在鼓风炉中通过分层放置石灰石、焦炭和铁矿石，并将热气体从底部吹入来生产。这使焦炭烧至红热，铁从其氧化物中还原并液化，然后流到底部。

`specific_heat_capacity=0.449,`

`symbol='Fe',`

`thermal_conductivity=80.4,`

**用途** 用于钢和其他合金。对人类至关重要。它是血红蛋白的主要成分，负责在血管中运输氧气。其氧化物用于磁带和磁盘。

`vdw_radius=204.0,`

`vdw_radius_alvarez=244.0,`

`vdw_radius_batsanov=204.99999999999997,`

`vdw_radius_bondi=None,`

`vdw_radius_dreiding=None,`

`vdw_radius_mm3=223.0,`

`vdw_radius_rt=None,`

`vdw_radius_truhlar=None,`

`vdw_radius_uff=291.2,`

`)>`




使用 `.zeff(n=n, o='orbital', method='clementi')`，可以估算基于克莱门蒂和雷蒙迪指数的 `Z[eff]` 值。

基于克莱门蒂和雷蒙迪指数，铜（Z = 29）中 3d 电子的 `Z[eff]` 值

```python
from mendeleev import element
from mendeleev import IonicRadius
print(element('Cu').zeff(n = 3, o ='d', method='clementi'))
```

```
>>> 13.2006
```

# 电负性

使用 `electronegativity` 模块可以返回基于不同类型电负性标度的电负性值。

`mendeleev` 中提供了九种电负性标度。

*   鲍林
*   阿莱-罗周
*   穆利肯
*   科特雷尔-萨顿
*   戈迪
*   李和薛
*   马丁诺夫和巴察诺夫
*   纳格尔
*   桑德森

```python
from mendeleev import element
from mendeleev import electronegativity
print("Pauling")
print("F", element('F').electronegativity(scale='pauling'))
print("Li", element('Li').electronegativity(scale='pauling'))
print("")
print("Mulliken")
print("F", element('F').electronegativity(scale='mulliken'))
print("F(-1)", element('F').electronegativity(scale='mulliken', charge = 1))
print("Li", element('Li').electronegativity(scale='mulliken'))
print("Li(+1)", element('Li').electronegativity(scale='mulliken', charge = 1))
print("")
print("Allred-Rochow")
print("F", element('F').electronegativity(scale='allred-rochow'))
print("Li", element('Li').electronegativity(scale='allred-rochow'))
```

```
>>> Pauling
F 3.98
Li 0.98
Mulliken
F 8.71141
F(-1) 17.485405
Li 2.6958573805
Li(+1) 37.82004685
Allred-Rochow
F 0.00126953125
Li 7.34920006783877e-05
```

# 获取元素数据

使用 `.fetch import fetch_table`，可以获取基本的原子参数。

```python
from mendeleev import element
from mendeleev.fetch import fetch_table
x = fetch_table('elements')
cols = ['symbol', 'specific_heat_capacity', 'lattice_structure', 'en_pauling']
#en _pauling - Pauling's scale for electronegativity
print(x[cols].head(21))   # 21 elements
```

```
>>> symbol  specific_heat_capacity lattice_structure  en_pauling
0       H                  14.304               HEX        2.20
1      He                   5.193               HEX         NaN
2      Li                   3.582               BCC        0.98
3      Be                   1.825               HEX        1.57
4       B                   1.026               TET        2.04
5       C                   0.709               DIA        2.55
6       N                   1.040               HEX        3.04
7       O                   0.918               CUB        3.44
8       F                   0.824               MCL        3.98
9      Ne                   1.030               FCC         NaN
10     Na                   1.228               BCC        0.93
11     Mg                   1.023               HEX        1.31
12     Al                   0.897               FCC        1.61
13     Si                   0.712               DIA        1.90
14      P                   0.769               CUB        2.19
15      S                   0.708               ORC        2.58
16     Cl                   0.479               ORC        3.16
17     Ar                   0.520               FCC         NaN
18      K                   0.757               BCC        0.82
19     Ca                   0.647               FCC        1.00
20     Sc                   0.568               HEX        1.36
```

`mendeleev` 能够获取许多原子参数，其中一部分及其数据类型列于 *表 10.3* 中：

![](img/321.jpg)![](img/322.jpg)![](img/323.jpg)

**表 10.3：** `Mendeleev` 获取的部分原子参数

```python
# different electronegativity scales
from mendeleev.fetch import fetch_electronegativities
x = fetch_electronegativities()
print(x.head(21))
```

```
>>> Allen Allred-Rochow  …  Pauling  Sanderson
atomic_number                                 …
1              13.610       0.000977  …     2.20   2.187771
2              24.590       0.000803  …      NaN   1.000000
3               5.392       0.000073  …     0.98   0.048868
4               9.323       0.000187  …     1.57   0.126847
5              12.130       0.000360  …     2.04   0.254627
6              15.050       0.000578  …     2.55   0.427525
7              18.130       0.000774  …     3.04   0.577482
8              21.360       0.001146  …     3.44   0.941649
9              24.800       0.001270  …     3.98   1.017681
10             28.310       0.001303  …      NaN   1.000000
11              5.140       0.000092  …     0.93   0.094598
12              7.646       0.000148  …     1.31   0.152421
13              9.539       0.000220  …     1.61   0.236093
14             11.330       0.000308  …     1.90   0.346816
15             13.330       0.000390  …     2.19   0.451027
16             15.310       0.000514  …     2.58   0.639725
17             16.970       0.000622  …     3.16   0.812377
18             19.170       0.000732  …      NaN   1.000000
19              4.340       0.000057  …     0.82   0.121838
20              6.113       0.000097  …     1.00   0.190158
21              7.042       0.000137  …     1.36   0.303867
[21 rows x 11 columns]
```

# 结论

本章总结了 Mendeleev 包的核心功能。它拥有一个广泛的内置数据库，包含重要的原子参数，如原子半径、相变、晶格常数、摩尔热容、电子亲和能、各种电负性标度、电离能、离子半径和晶体半径、放射性同位素参数、偶极极化率、氧化态。文中还说明了如何使用斯莱特规则计算有效核电荷以及电负性数据。

# 加入本书的 Discord 空间

加入本书的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 11 章

# 使用 PyEQL 计算电解质参数

# 简介

本章简要介绍了 pyEQL 包的关键功能，该包用于估算与电解质相关的各种参数。它概述了电解质溶液在不同温度和浓度下的密度。文中给出了比电导、离子浓度、离子强度、活度系数和扩散系数的估算方法。讨论了通过引入电解质来模拟离子电导的算法。此外，还总结了电解质的迁移数、渗透压、运动粘度和动力粘度的测定方法。文中也包含了获取电解质离子迁移率和介电常数数据的代码。

# 结构

*   安装和导入 pyEQL
*   溶液的密度
*   比电导
*   离子强度 离子组分的重量
*   活度系数
*   扩散系数
*   与分子式相关的函数
*   溶液参数
*   离子电导的模拟
*   迁移数
*   渗透压
*   运动粘度和动力粘度数据
*   离子浓度的单位

# 安装和导入 pyEQL

pyEQL 包用于估算与电解质相关的各种参数，它捆绑了扩散系数值和电解质活度数据的数据库。



可以通过命令行使用 `pip install pyEQL` 进行安装，并可以在 IDLE 中通过 `import pyEQL` 导入。

# 溶液的密度

`.get_density()` 返回密度值，单位为千克/升。根据输入条件，也可能给出警告。

```python
import pyEQL

print("T = 25 degC")
x = pyEQL.Solution([['K+','0.05 mol/kg'],['Cl-','0.05 mol/kg']],pH=7.2,temperature = '25 degC', volume='0.5 L')
print(x.get_density())
print("")

print("T = 40 degC")
x = pyEQL.Solution([['K+','0.05 mol/kg'],['Cl-','0.05 mol/kg']],pH=7.2,temperature = '40 degC', volume='0.5 L')
print(x.get_density())
print("")

print("High concentration of K+ & Cl-")
x = pyEQL.Solution([['K+','0.5 mol/kg'],['Cl-','0.5 mol/kg']],pH=7.2,temperature = '25 degC', volume='0.5 L')
print(x.get_density())
```

```
>>> T = 25 degC
0.9994227756116689 kg/l
T = 40 degC
(pyEQL.activity_correction) - WARNING - Debye-Huckel limiting slope for volume is approximate when T is not equal to 25 degC
0.9945812279244826 kg/l
High concentration of K+ & Cl-
1.0205716720612885 kg/l
```

# 电导率

`.get_conductivity()` 返回电导率值，单位为西门子/米。根据输入条件，也可能给出警告。

```python
import pyEQL

print("T = 25 degC")
x = pyEQL.Solution([['K+','0.05 mol/kg'],['Cl-','0.05 mol/kg']],pH=7.2,temperature = '25 degC', volume='0.5 L')
print(x.get_conductivity())
print("")

print("T = 40 degC")
x = pyEQL.Solution([['K+','0.05 mol/kg'],['Cl-','0.05 mol/kg']],pH=7.2,temperature = '40 degC', volume='0.5 L')
print(x.get_conductivity())
print("")

print("Low concentration of K+ & Cl-")
x = pyEQL.Solution([['K+','0.005 mol/kg'],['Cl-','0.005 mol/kg']],pH=7.2,temperature = '25 degC', volume='0.5 L')
print(x.get_conductivity())
```

```
>>> T = 25 degC
0.6600714987538301 S/m
T = 40 degC
(pyEQL.activity_correction) - WARNING - Debye-Huckel limiting slope for volume is approximate when T is not equal to 25 degC
0.8911500682726172 S/m
Low concentration of K+ & Cl-
0.07133804304935282 S/m
```

# 离子强度

电解质的离子强度计算公式为：μ = ½ × ∑[C[i] × Z[i]²]，其中，C[i] 是离子的摩尔浓度，Z[i] 是离子的相应化合价。

计算 0.25 M K[2]SO[4] 和 0.25 M KCl 溶液的离子强度。

电离：K[2]SO[4] → 2K^+ + SO[4]^(2–)

K^+ : 浓度 (C[K]) = 0.5 M；化合价 (Z[K]) = 1

SO[4]^(2–) : 浓度 (C [SO4]^(2–)) = 0.25 M；化合价 (Z [SO4]^(2–)) = 2

μ = ½ × ([C[K] × Z[K]²] + [C [SO4]^(2–) × (Z [SO4]^(2–))²]) = ½ × ([0.5 × 1²] + [0.25^– × 2²]) = ½ × ([0.5] + [1]) = 0.75.

电离：KCl → K^+ + Cl^–

K^+ : 浓度 (C[K]) = 0.25 M；化合价 (Z[K]) = 1

Cl^– : 浓度 (C [Cl]^–) = 0.25 M；化合价 (Z [Cl]^–) = 1

μ = ½ × ([C[K] × Z[K]²] + [C [Cl]^(––) × (Z [Cl]^–)²]) = ½ × ([0.25 × 1²] + [0.25 × 1²]) = ½ × ([0.25] + [0.25]) = 0.25.

通过导入函数 `get_ionic_strength()`，可以返回以 mol/kg 为单位的 μ 值。

```python
import pyEQL

print("K2SO4")
print("Volume = 1 L")
x = pyEQL.Solution([['K+','0.5 mol/kg'],['SO42-','0.25 mol/kg']],pH=7.2,temperature = '25 degC', volume='1.0 L')
print(x.get_ionic_strength())
print("")

print("KCl")
x = pyEQL.Solution([['K+','0.25 mol/kg'],['Cl-','0.25 mol/kg']],pH=7.2,temperature = '25 degC', volume='1.0 L')
print(x.get_ionic_strength())
```

```
>>> K2SO4
Volume = 1 L
0.3750001111212791 mol/kg
KCl
0.2500001111212791 mol/kg
```

# 离子组分的重量

根据给定的浓度，可以使用 `.get_amount('ion', unit)` 获取给定溶液中特定离子的重量，单位为 'g/l' 或 'mol/l'。

离子重量 (g/l) = (M[m] × M × V)/1000

M[m] = 摩尔质量 / 原子质量

M = 摩尔浓度 (mol/litre)

V = 溶液体积

```python
#[KCl] = 0.025 mol/L
# 获取 K 和 Cl 离子的量，单位为 g/L
import pyEQL

x = pyEQL.Solution([['K+','1 mol/l'],['Cl-', '1 mol/l']])
print("Atomic mass of K+", x.get_amount('K+','g/l'),"\nAtomic mass of Cl-",x.get_amount('Cl-','g/l'))
print("")

x = pyEQL.Solution([['K+','0.025 mol/l'],['Cl-', '0.025 mol/l']])
print("Amount of K+",x.get_amount('K+','g/l'),"\nAmount of Cl-",x.get_amount('Cl-','g/l'))
print("")
```

```
Atomic mass of K+ 39.0983 g/l
Atomic mass of Cl- 35.453 g/l
Amount of K+ 0.9774575000000001 g/l
Amount of Cl- 0.8863250000000001 g/l
```

# 活度系数

可以通过函数 `x.get_activity(ion)` 和 `x.get_activity_coefficient(ion)` 返回电解质相对于离子的活度以及活度系数值。

```python
import pyEQL

print("Activities & Activity coefficients for K and Cl ions at different concentrations")
print("")

print("Activity: 2 mol/L")
x = pyEQL.Solution([['K+','2 mol/l'],['Cl-', '2 mol/l']])
print("K+",x.get_activity('K+'),"\nCl-",x.get_activity('Cl-'))
print("")

print("Activity: 1 mol/L")
x = pyEQL.Solution([['K+','1 mol/l'],['Cl-', '1 mol/l']])
print("K+",x.get_activity('K+'),"\nCl-",x.get_activity('Cl-'))
print("")

print("Activity: 0.0025 mol/L")
x = pyEQL.Solution([['K+','0.0025 mol/l'],['Cl-', '0.0025 mol/l']])
print("K+",x.get_activity('K+'),"\nCl-",x.get_activity('Cl-'))
print("")

print("Activity: 0.00001 mol/L")
x = pyEQL.Solution([['K+','0.00001 mol/l'],['Cl-', '0.00001 mol/l']])
print("K+",x.get_activity('K+'),"\nCl-",x.get_activity('Cl-'))
print("")

print("Activity Coefficient: 2 mol/L")
x = pyEQL.Solution([['K+','2 mol/l'],['Cl-', '2 mol/l']])
print("K+",x.get_activity_coefficient('K+'),"\nCl-",x.get_activity_coefficient('Cl-'))
print("")

print("Activity Coefficient: 1 mol/L")
x = pyEQL.Solution([['K+','1 mol/l'],['Cl-', '1 mol/l']])
print("K+",x.get_activity_coefficient('K+'),"\nCl-",x.get_activity_coefficient('Cl-'))
print("")

print("Activity Coefficient: 0.0025 mol/L")
x = pyEQL.Solution([['K+','0.0025 mol/l'],['Cl-', '0.0025 mol/l']])
print("K+",x.get_activity_coefficient('K+'),"\nCl-",x.get_activity_coefficient('Cl-'))
print("")

print("Activity Coefficient: 0.00001 mol/L")
x = pyEQL.Solution([['K+','0.00001 mol/l'],['Cl-', '0.00001 mol/l']])
print("K+",x.get_activity_coefficient('K+'),"\nCl-",x.get_activity_coefficient('Cl-'))
```

```
>>> Activities & Activity coefficients for K and Cl ions at different concentrations
Activity: 2 mol/L
K+ 1.2173961666536603
Cl- 1.2173961666536603
Activity: 1 mol/L
K+ 0.6227391396211777
Cl- 0.6227391396211777
Activity: 0.0025 mol/L
K+ 0.002372614675248202
Cl- 0.002372614675248202
Activity: 0.00001 mol/L
K+ 9.992386610278437×10⁻⁶
Cl- 9.992386610278437×10⁻⁶
Activity Coefficient: 2 mol/L
K+ 0.574367557687531
Cl- 0.574367557687531
Activity Coefficient: 1 mol/L
K+ 0.6042567327994741
Cl- 0.6042567327994741
Activity Coefficient: 0.0025 mol/L
K+ 0.9461747203171886
Cl- 0.9461747203171886
Activity Coefficient: 0.00001 mol/L
K+ 0.9962821468440191
Cl- 0.9962821468440191
```

# 扩散系数

可以通过函数 `x.get_property('ion','diffusion_coefficient')` 返回电解质相对于离子的扩散系数值，单位为 cm²/m³/s。

```python
import pyEQL

print("Diffusion coefficients for K+ at different concentrations in KCl")
print("")

print("2 mol/L")
x = pyEQL.Solution([['K+','2 mol/l'], ['Cl-', '2 mol/l']])
print(x.get_property('K+','diffusion_coefficient'))
print("")

print("1 mol/L")
x = pyEQL.Solution([['K+','1 mol/l'],['Cl-', '1 mol/l']])
print(x.get_property('K+','diffusion_coefficient'))
print("")

print("0.0025 mol/L")
x = pyEQL.Solution([['K+','0.0025 mol/l'],['Cl-', '0.0025 mol/l']])
print(x.get_property('K+','diffusion_coefficient'))
print("")
```




`print("0.00001 mol/L")`

`x = pyEQL.Solution([['K+','0.00001 mol/l'],['Cl-', '0.00001 mol/l']])`

`print(x.get_property('K+','diffusion_coefficient'))`

`>>>`

`K+在不同浓度下的扩散系数（KCl 体系）`

`2 mol/L`

`0.019328780045976397 cm²·l/m³/s`

`1 mol/L`

`0.019577945453720255 cm²·l/m³/s`

`0.0025 mol/L`

`0.01957029141051373 cm²·l/m³/s`

`0.00001 mol/L`

`0.01957000108984077 cm²·l/m³/s`

# 与分子式相关的函数

基于化学计量比，从给定的分子式中获取各种原子和分子参数，可以通过函数 `pyEQL.chemical_formula` 来实现。

以下演示基于化合物 `Ni(OH)[2].MnO[2]`。

```python
import pyEQL
Formula = "Ni(OH)2.MnO2"
x=str('Ni(OH)2MnO2')
print(pyEQL.chemical_formula.get_element_names(x))
```

```
>>>
['Nickel', 'Oxygen', 'Hydrogen', 'Manganese']
```

```python
import pyEQL
Formula = "Ni(OH)2.MnO2"
x=str('Ni(OH)2MnO2')
print(pyEQL.chemical_formula.get_elements(x))
```

```
>>>
['Ni', 'O', 'H', 'Mn']
```

```python
# 获取各组成元素的原子序数
import pyEQL
Formula = "Ni(OH)2.MnO2"
x=str('Ni(OH)2MnO2')
print(pyEQL.chemical_formula.get_element_numbers(x))
```

```
>>>
[28, 8, 1, 25] # 列表中的获取顺序为：['Ni', 'O', 'H', 'Mn']
```

```python
import pyEQL
Formula = "Ni(OH)2.MnO2"
x=str('Ni(OH)2MnO2')
y = pyEQL.chemical_formula.get_elements(x) # 元素数量
print(pyEQL.chemical_formula.get_element_mole_ratio(x, "O")) # O 的数量 = 4
print(pyEQL.chemical_formula.get_element_mole_ratio(x, y[1])) # 通过列表索引 1 获取
```

```
>>>
4
4
```

```python
import pyEQL
Formula = "Ni(OH)2.MnO2"
x=str('Ni(OH)2MnO2')
y = pyEQL.chemical_formula.get_elements(x)
print(pyEQL.chemical_formula.get_element_weight(x, 'O'))
# O 的数量 = 4 # O 的原子质量 = 15.9994 # 元素质量 = 4x15.9994
print(pyEQL.chemical_formula.get_element_weight(x, y[1]))
```

```
>>>
63.9976
63.9976
```

```python
# 计算 'Ni(OH)2.MnO2' 中 O 的质量分数
import pyEQL
x=str('Ni(OH)2MnO2')
y = pyEQL.chemical_formula.get_elements(x)
print(pyEQL.chemical_formula.get_element_weight_fraction(x, 'O'))
print(pyEQL.chemical_formula.get_element_weight_fraction(x, y[1]))
print("Wt.` `% of O = ", pyEQL.chemical_formula.get_element_weight_fraction(x, y[1])*100)
```

```
>>>
0.3562449569617409
0.3562449569617409
Wt.` `% of O =  35.624495696174094
```

元素数量：
Ni – 1; O – 4; H – 2, Mn – 1

原子质量：
Ni – 58.6934; O – 15.9994; H – 1.008, Mn – 54.9380

质量：
Ni = 1 x 58.6934 = 58.6934
O = 4 x 15.994 = 63.9976
H = 2 x 1.008 =2.016
Mn – 1 x 54.9380

总质量（基于分子式） = 179.645
O 的总质量 = 63.9976

因此，O 的质量分数 = 63.9976/179.645 = 0.356244
或 O 的质量百分比为 35.6244

```python
# 分子式的希尔顺序
# 此函数可用于获取实验式
import pyEQL
Formula = "Ni(OH)2.MnO2"
x=str('Ni(OH)2MnO2')
print(pyEQL.chemical_formula.hill_order(x))
```

```
>>>
H2MnNiO4
```

```python
# LaTeX 格式化
import pyEQL
Formula = "Ni(OH)2.MnO2"
x=str('Ni(OH)2MnO2')
pyEQL.chemical_formula.print_latex(x)   # 注意：print 不在 () 内
pyEQL.chemical_formula.print_latex('NH4+')
```

```
>>>
Ni(OH)_2MnO_2
NH_4^+
```

# 溶液参数

可以使用 `pyEQL.Solution` 获取不同的溶液参数。与溶液参数相关的一些函数列于 *表 11.1*。

| **函数** | **描述** |
| --- | --- |
| `add_amount(solute, amount)` | 向母溶液中添加‘溶质’的量。 |
| `add_solute(formula, amount)` | 向 pyEQL 溶液中添加物质的方法。 |
| `add_solvent(formula, amount)` | 与 `add_solute` 相同，但省略了向 pint 传递溶剂质量的需要。 |
| `copy()` | 返回溶液的副本。 |
| `get_activity(solute[, scale, verbose])` | 返回溶液中溶质在质量摩尔浓度标度下的热力学活度。 |
| `get_activity_coefficient(solute[, scale, …])` | 返回溶液中溶质的活度系数。 |
| `get_alkalinity()` | 返回溶液的碱度或酸中和能力。 |
| `get_amount(solute, units)` | 返回母溶液中‘溶质’的量。 |
| `get_bjerrum_length()` | 返回溶液的比耶鲁姆长度。 |
| `get_charge_balance()` | 返回溶液的电荷平衡。 |
| `get_chemical_potential_energy([…])` | 返回溶液的总化学势能（不包括压力或电效应）。 |
| `get_conductivity()` | 计算溶液的电导率。 |
| `get_debye_length()` | 返回溶液的德拜长度。 |
| `get_density()` | 返回溶液的密度。 |
| `get_dielectric_constant()` | 返回溶液的介电常数。 |
| `get_hardness()` | 返回溶液的硬度。 |
| `get_ionic_strength()` | 返回溶液的离子强度。 |
| `get_lattice_distance(solute)` | 计算分子间的平均距离。 |
| `get_mass()` | 返回溶液的总质量。 |
| `get_mobility(solute)` | 计算溶质的离子迁移率。 |
| `get_molar_conductivity(solute)` | 返回溶质的摩尔（当量）电导率。 |
| `get_mole_fraction(solute)` | 返回溶液中‘溶质’的摩尔分数。 |
| `get_moles_solvent()` | 返回溶液中存在的溶剂的摩尔数。 |
| `get_osmolality([activity_correction])` | 返回溶液的渗透摩尔浓度，单位为 Osm/kg。 |
| `get_osmolarity([activity_correction])` | 返回溶液的渗透摩尔浓度，单位为 Osm/L。 |
| `get_osmotic_coefficient([scale])` | 返回水溶液的渗透系数。 |
| `get_osmotic_pressure()` | 返回溶液相对于纯水的渗透压。 |
| `get_pressure()` | 返回溶液的静水压力。 |
| `get_property(solute, name)` | 检索溶质的热力学性质（如扩散系数），并将其从参考条件调整到溶液的条件。 |
| `get_salt()` | 返回离子溶液中的主要盐。 |
| `get_salt_list()` |  |
| `get_solute(i)` | 返回指定的溶质对象。 |
| `get_solvent()` | 返回溶剂对象。 |
| `get_solvent_mass()` | 返回溶剂的质量。 |
| `get_temperature()` | 返回溶液的温度。 |
| `get_total_amount(element, units)` | 返回溶液中‘元素’的总量（跨所有溶质）。 |
| `get_total_moles_solute()` | 返回溶液中所有溶质的总摩尔数。 |
| `get_transport_number(solute[, …])` | 返回溶液中溶质的迁移数。 |
| `get_viscosity_dynamic()` | 返回溶液的动力（绝对）粘度。 |
| `get_viscosity_kinematic()` | 返回溶液的运动粘度。 |
| `get_viscosity_relative()` | 返回溶液相对于水的粘度。 |
| `get_volume()` | 返回溶液的体积。 |
| `get_water_activity()` | 返回水的活度。 |
| `list_activities([decimals])` | 返回溶液中每个物种的活度。 |
| `list_concentrations([unit, decimals, type])` | 返回溶液中每个物种的浓度。 |
| `list_solutes()` | 返回溶液中的所有溶质。 |
| `p(solute[, activity])` | 返回溶质活度的负对数。 |
| `set_amount(solute, amount)` | 设置母溶液中‘溶质’的量。 |
| `set_pressure(pressure)` | 设置溶液的静水压力。 |
| `set_temperature(temperature)` | 设置溶液温度。 |





| `set_volume(volume)` | 将总体积更改为指定体积，同时保持所有组分浓度不变。 |

**表 11.1：** pyEQL Solution 类的核心函数

# 离子电导的模拟

以下示例演示了在电解质 `KCl` 中，添加 `K+` 前后 `K+` 离子的理论比电导和摩尔电导。

```python
import pyEQL

print("[KCl] = 0.1 mol/L")

x = pyEQL.Solution([['K+','0.1 mol/L'],['Cl-','0.1 mol/L']],temperature='20 degC',volume='500 mL')

print("")
print("Initial concentration of K+")
print(x.get_amount('K+',  'mol/L'))
print("Initial Specific conductance of K+")
print(x.get_conductivity())
print("Initial Molar conductance of K+")
print(x.get_molar_conductivity('K+'))

print("")
print("Addition of K+ (0.3 mol/L)")
x.add_amount('K+', '0.3 mol/L')
print("Concentration of K+, after the addition")
print(x.get_amount('K+',  'mol/L'))
print("Specific conductance after the addition of K+")
print(x.get_conductivity())
print("Molar conductance after the addition of K+")
print(x.get_molar_conductivity('K+'))
```

```
>>> [KCl] = 0.1 mol/L
(pyEQL.activity_correction) - WARNING - Debye-Huckel limiting slope for volume is approximate when T is not equal to 25 degC
Initial concentration of K+
0.1 mol/l
Initial Specific conductance of K+
1.1394703799882002 S/m
Initial Molar conductance of K+
65.40261928836038 l·mS/cm/mol
Addition of K+ (0.3 mol/L)
Concentration of K+, after the addition
0.4 mol/l
Specific conductance after the addition of K+
(pyEQL.solution) - WARNING - No salts found that contain solute H+. Returning unit activity coefficient.
2.72320804216951 S/m
Molar conductance after the addition of K+
65.5954308820406 l·mS/cm/mol
```

# 迁移数

离子的迁移数是指在给定电解质中，该离子所携带的总电流的分数。电解质中阳离子的迁移数 `t+` 和阴离子的迁移数 `t–` 满足：`t+ + t– = 1`。它衡量的是单个离子的电导对电解质总电导的贡献比例，是一个分数值。在 pyEQL 中，离子的迁移数 (`ti`) 根据其扩散系数估算如下：

![](img/c11eq-1.jpg)

其中 `Ci` 是给定离子的浓度（单位：mol/L），
`Di` 是给定离子的扩散系数，
`zi` 是电荷数。
分母是溶液中所有离子这些值的总和。

使用 `.get_transport_number('ion')` 可以获取离子的迁移数。

```python
import pyEQL

print("[KF] = 0.72 mol/L")
x = pyEQL.Solution([['K+','0.7 mol/L'],['F-','0.7 mol/L']])

print("")
print("Transport number of K+")
print(x.get_transport_number('K+')); print("")
print("Transport number of F-"); print(x.get_transport_number('F-'))
```

```
>>> [KF] = 0.72 mol/L
Transport number of K+
(pyEQL.solution) - WARNING - Diffusion coefficient not found for species H2O. Assuming zero.
(pyEQL.solution) - WARNING - Viscosity coefficients for KF not found. Viscosity will be approximate.
0.5702210990632489
Transport number of F-
0.4297782938775125
```

# 渗透压

渗透压是阻止溶剂通过半透膜从高浓度侧向低浓度侧渗透或流动所需的压力。这是一种依数性质，因此渗透压取决于给定电解质溶液中溶质粒子的浓度、数量或摩尔分数。

理论上，其估算公式为：`π = vCiRT`

其中 ‘π’ 是溶液的渗透压。
‘v’ 是范特霍夫因子，是电解质在给定温度 T（单位：K）下解离或缔合成离子后，其最终的表观浓度 `Ci` 与解离或缔合前电解质理论浓度的比值。‘R’ 是摩尔气体常数。

在 `pyEQL` 中，它是根据水的活度估算的，公式如下：

![](img/c11eq-2.jpg)

其中 `Vw` 是 `H2O` 的偏摩尔体积，等于 18.2 cm³/mol，`aw` 是作为溶剂的 `H2O` 的活度。

电解质的渗透压由 `.get_osmotic_pressure()` 返回，单位为帕斯卡 (Pascal)。

```python
import pyEQL

print("[KF] = 0.31 mol/L")
x = pyEQL.Solution([['K+','0.31 mol/L'],['F-','0.31 mol/L']])
print(x.get_osmotic_pressure())
```

```
>>> [KF] = 0.31 mol/L
1400634.857346733 Pa
```

```python
import pyEQL

print("[KF] = 0.431 mol/L")
x = pyEQL.Solution([['K+','0.431 mol/L'],['F-','0.431 mol/L']])
print(x.get_osmotic_pressure())
```

```
>>> [KF] = 0.431 mol/L
1949355.8077209773 Pa
```

# 运动粘度和动力粘度数据

可以获取相对于 `H2O` 的相对粘度，以及给定浓度电解质的运动粘度和动力粘度（绝对粘度）数据。

动力粘度是指流体流动中的层间阻力，其单位是厘泊 (cP)。运动粘度是动力粘度与其密度的比值。运动粘度的单位是 `m²s^(-1)`。因此，动力粘度是力的度量，而运动粘度是流速的度量。

```python
import pyEQL

x = pyEQL.Solution([['K+','0.431 mol/L'],['Cl-','0.431 mol/L']])
print("Kinematic viscosity for KCl = 0.431 mol/L")
print(x.get_viscosity_kinematic())

x = pyEQL.Solution([['K+','0.13 mol/L'],['Cl-','0.13 mol/L']])
print("Kinematic viscosity for KCl = 0.13 mol/L")
print(x.get_viscosity_kinematic())
print("")

x = pyEQL.Solution([['K+','0.431 mol/L'],['Cl-','0.431 mol/L']])
print("Dynamic viscosity for KCl = 0.431 mol/L")
print(x.get_viscosity_dynamic())

x = pyEQL.Solution([['K+','0.13 mol/L'],['Cl-','0.13 mol/L']])
print("Dynamic viscosity for KCl = 0.13 mol/L")
print(x.get_viscosity_dynamic()); print("")

x = pyEQL.Solution([['K+','0.431 mol/L'],['Cl-','0.431 mol/L']])
print("Relative viscosity for KCl = 0.431 mol/L")
print(x.get_viscosity_relative())

x = pyEQL.Solution([['K+','0.13 mol/L'],['Cl-','0.13 mol/L']])
print("Relative viscosity for KCl = 0.13 mol/L")
print(x.get_viscosity_relative())
```

```
>>> Kinematic viscosity for KCl = 0.431 mol/L
8.704957125215512×10⁻⁷ m²/s
Kinematic viscosity for KCl = 0.13 mol/L
8.837888903646227×10⁻⁷ m²/s
Dynamic viscosity for KCl = 0.431 mol/L
8.85865607484187×10⁻⁷ kg·m²/l/s
Dynamic viscosity for KCl = 0.13 mol/L
8.866695813523619×10⁻⁷ kg·m²/l/s
Relative viscosity for KCl = 0.431 mol/L
0.0009984039111933672 m³/l
Relative viscosity for KCl = 0.13 mol/L
0.0009993100200294046 m³/l
```

# 离子浓度的单位

溶液中给定离子的浓度可以用不同的单位表示。

```python
import pyEQL

print("[KCl] = 0.1 mol/L; Volume: 500 mL")
x = pyEQL.Solution([['K+','0.1 mol/L'],['Cl-','0.1 mol/L']],temperature='20 degC',volume='500 mL');print("")
print("Initial concentration of K+"); print(x.get_amount('K+',  'mol/L'))
print(x.get_amount('K+',  'g/L'))
print(x.get_amount('K+',  'kg'))
print(x.get_total_amount('K',  'mol/L'));print("")
print("Addition of K+ - 0.3 mol/L")
x.add_amount('K+', '0.3 mol/L'); print("")
print("Concentration of K+ after the addition")
print(x.get_amount('K+',  'mol/L'))
print(x.get_amount('K+',  'g/L'))
print(x.get_amount('K+',  'kg'))
print(x.get_total_amount('K',  'mol/L'))
```

```
>>> [KCl] = 0.1 mol/L; Volume: 500 mL
(pyEQL.activity_correction) - WARNING - Debye-Huckel limiting slope for volume is approximate when T is not equal to 25 degC
Initial concentration of K+
0.1 mol/l
3.9098300000000004 g/l
0.001954915 kg
0.1 mol/l
Addition of K+ - 0.3 mol/L
Concentration of K+ after the addition
0.4 mol/l
15.639320000000001 g/l
0.00781966 kg
```




`0.4 mol/l`

# 结论

本章总结了 pyEQL 的核心功能，用于计算重要的溶液参数，如溶质的活度系数、电解质的酸/碱中和能力、溶液的 Bjerrum 长度、介电常数数据、化学势能、离子强度以及离子迁移率、溶液中组分的摩尔分数值、扩散系数、运动粘度和动力粘度值、迁移数、溶液的渗透压和静水压。

# 加入本书的 Discord 工作区

加入本书的 Discord 工作区，获取最新更新、优惠、全球技术动态、新发布信息以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/dis.jpg)

# 第 12 章

# 用于分子结构的 STK 模块

# 引言

本章总结了 `stk` 模块的核心功能，这是一个用于设计、操作和查看三维复杂分子结构的 Python 库。它涵盖了从 SMILES 和 `.mol` 文件绘制具有特定官能团的分子结构，然后导出这些结构。文中给出了从单体构建聚合反应、笼状结构、共价有机分子框架以及金属-配体配合物的拓扑图的代码。

# 结构

*   安装和导入 `stk`

*   从 SMILES 构建结构

*   具有多个特定官能团的分子

*   从单体构建聚合反应

*   构建笼状结构

*   使用 `rdkit` 优化分子结构

*   共价有机框架

*   金属配合物

# 安装和导入 stk

`stk` 是一个用于构建、设计、操作和查看三维复杂大分子结构、聚合物链结构、有机框架、笼状结构分子的 Python 库，也可用于分析遗传算法。它具有许多高级分子几何函数，本节将讨论 `stk` 的一些基本功能。

`stk` 可以通过命令行 `pip install stk` 安装，并可以通过 `import stk` 导入到 IDLE 中。

# 从 SMILES 构建结构

SMILES 结构可以通过函数 `stk.BuildingBlock(SMILES)` 返回为 `.mol` 文件。应使用合适的 `.mol` 查看程序来查看输出。

```python
# Getting the .mol structure of 5-chloropyridine-3-sulfonic acid
# SMILES for 5-chloropyridine-3-sulfonic acid is : OS(=O)(=O)c1cncc(Cl)c1
# Output as .mol file can be done by stk.MolWriter().write(moleucle, 'file_name.mol')
import stk
x = stk.BuildingBlock('OS(=O)(=O)c1cncc(Cl)c1')
stk.MolWriter().write(x, 'x.mol')
>>>
```

输出为 `x.mol`（在 ACD/ChemSketch 中查看，未使用清理结构功能，如 *图 12.1* 所示）：

![](img/Figure-12.1.jpg)

**图 12.1：** 5-氯吡啶-3-磺酸

# 具有多个特定官能团的分子

如果一个分子结构中某个特定官能团出现多次，则使用函数 `stk.FunctionalGroupFactory()` 来指定其在分子中的位置。

```python
# Molecule: 2-(2-hydroxyethyl)-4-(hydroxymethyl)phenol.
# It contains 3 –OH groups.
# SMILES with stk.AlcoholFactory() is used to specify the location of OH groups.
# SMILES for 2-(2-hydroxyethyl)-4-(hydroxymethyl)phenol is: Oc1ccc(cc1CCO)CO.
import stk
x = stk.BuildingBlock('Oc1ccc(cc1CCO)CO', [stk.AlcoholFactory()])
stk.MolWriter().write(x, 'x.mol')
>>>
```

输出为 `x.mol`，如 *图 12.2* 所示：

![](img/Figure-12.2.jpg)

**图 12.2：** 2-(2-羟乙基)-4-(羟甲基)苯酚

```python
# Molecule: 4-(2-methyl-3-oxopropyl)-3-(2-oxoethyl)benzaldehyde.
# It contains 3 –CHO groups.
# one –CHO in benzene ring and the other two in side chains
# SMILES for 4-(2-methyl-3-oxopropyl)-3-(2-oxoethyl)benzaldehyde is: O=CCc1cc(ccc1CC(C)C=O)C=O.
# SMILES with stk.AldehydeFactory() is used to specify the location of OH groups.
import stk
x = stk.BuildingBlock('O=CCc1cc(ccc1CC(C)C=O)C=O', [stk.AldehydeFactory()])
stk.MolWriter().write(x, 'x.mol')
>>>
```

输出为 `x.mol`，如 *图 12.3* 所示：

![](img/Figure-12.3.jpg)

**图 12.3：** 4-(2-甲基-3-氧代丙基)-3-(2-氧代乙基)苯甲醛

类似地，`stk.BromoFactory()` 可用于定位结构中的溴原子。

# 从单体构建聚合反应

函数 `stk.ConstructedMolecule()` 和 `topology_graph('conditions')` 可以构建具有指定顺序和重复单体单元数量的聚合物链反应。

```python
import stk
# Polymer chain formed by the reaction between Urea & Dihydroxylamine with three repeating units.
# Building block A - Urea, SMILES:NC(N)=O
a = stk.BuildingBlock('NC(N)=O', [stk.PrimaryAminoFactory()])
stk.MolWriter().write(a, 'a.mol')   # Output of monomer A
# Building block B - Dihydroxyamine, SMILES:ONO
b = stk.BuildingBlock('ONO', [stk.AlcoholFactory()])
stk.MolWriter().write(b, 'b.mol')   # Output of monomer B
# Constructing the polymer chain from monomers A and B
x = stk.ConstructedMolecule(topology_graph=stk.polymer.Linear(building_blocks=(a, b), repeating_unit='BA', num_repeating_units=3),) # Repeating units = 3
stk.MolWriter().write(x, 'x.mol')
>>>
```

单体 A（尿素）和单体 B（二羟胺）的输出（*图 12.4*）。

![](img/Figure-12.4.jpg)

**图 12.4：** 单体 A（尿素）和单体 B（二羟胺）

单体 B 后接 A（*图 12.5*）和单体 A 后接 B（*图 12.6*）

![](img/Figure-12.5.jpg)

**图 12.5：** 具有三个重复单元 'B' 后接 'A' 的聚合物

![](img/Figure-12.6.jpg)

**图 12.6：** 具有四个重复单元 'A' 后接 'B' 的聚合物

```python
# Polymer chain formed from single monomer.
# Building block A - methylpropanedioic acid, SMILES:O=C(O)C(C)C(=O)O
import stk
a = stk.BuildingBlock('O=C(O)C(C)C(=O)O', [stk.CarboxylicAcidFactory()])
stk.MolWriter().write(a, 'a.mol')   # Output of monomer
# Constructing the polymer chain from this monomer
x = stk.ConstructedMolecule(topology_graph=stk.polymer.Linear(building_blocks=(a, a), repeating_unit='BA', num_repeating_units=3),) # Repeating units = 3
stk.MolWriter().write(x, 'x.mol')
>>>
```

单体 `a.mol`（甲基丙二酸）见 *图 12.7*，聚合物链（`x.mol`）见 *图 12.8*：

![](img/Figure-12.7.jpg)

**图 12.7：** 甲基丙二酸的结构

![](img/Figure-12.8.jpg)

**图 12.8：** 聚合物链的结构

# 构建笼状结构

使用 `stk.ConstructedMolecule('conditions')` 和 `stk.MCHammer()` 可以构建笼状结构分子。可以通过 `stk.MCHammer()` 执行键和结构的蒙特卡洛优化。

```python
# Cage structured molecule from ethane-1,1,2-tricarbaldehyde and ethane-1,2-diamine
# SMILES: ethane-1,1,2-tricarbaldehyde: O=CC(C=O)CC=O
# SMILES: ethane-1,2-diamine: NCCN
import stk
a = stk.BuildingBlock('O=CC(C=O)CC=O', [stk.AldehydeFactory()])
b = stk.BuildingBlock(smiles='NCCN',functional_groups=[stk.PrimaryAminoFactory()],)
stk.MolWriter().write(a, 'a.mol')
stk.MolWriter().write(b, 'b.mol')
# cage structure Two Plus Three
x = stk.ConstructedMolecule(topology_graph=stk.cage.TwoPlusThree(building_blocks=(a, b),optimizer=stk.MCHammer(),),)
stk.MolWriter().write(x, 'x.mol')
>>>
```




输出结构如图 12.9 和图 12.10 所示。该笼状结构的三维表示见图 12.11。

![](img/Figure-12.9.jpg)

**图 12.9：** 乙烷-1,1,2-三甲醛（`a.mol`）和乙烷-1,2-二胺（`b.mol`）的结构

![](img/Figure-12.10.jpg)

**图 12.10：** 笼状结构（`x.mol`）

![](img/Figure-12.11.jpg)

**图 12.11：** 三维表示

# 使用 rdkit 优化分子结构

通过从 `rdkit` 库中导入 `rdkit.Chem.AllChem` 为 `rdkit`，并使用 `rdkit.MMFFOptimizeMolecule(molecule)`，可以优化分子结构。

以下程序演示了由单体尿素和 N-溴次溴酰胺形成的聚合物结构的构建与优化。

```python
import stk

# 由尿素和 N-溴次溴酰胺反应形成的聚合物链，包含四个重复单元。
# 构建单元 A - 尿素，SMILES:NC(N)=O
a = stk.BuildingBlock('NC(N)=O', [stk.PrimaryAminoFactory()])
stk.MolWriter().write(a, 'a.mol')   # 单体 A 的输出

# 构建单元 B - N-溴次溴酰胺，SMILES:BrNBr
b = stk.BuildingBlock('BrNBr', [stk.BromoFactory()])
stk.MolWriter().write(b, 'b.mol')   # 单体 B 的输出

# 从单体 A 和 B 构建聚合物链
x = stk.ConstructedMolecule(topology_graph=stk.polymer.Linear(building_blocks=(a, b), repeating_unit='BA', num_repeating_units=4),) # 重复单元 = 4
stk.MolWriter().write(x, 'x.mol')

# 使用 rdkit 优化此聚合物结构
import rdkit.Chem.AllChem as rdkit
y = x.to_rdkit_mol()  # 参考：第 6.0 章中的 rdkit 函数
rdkit.SanitizeMol(y)
rdkit.MMFFOptimizeMolecule(y)
z = x.with_position_matrix(position_matrix=y.GetConformer().GetPositions(),)
stk.MolWriter().write(z, 'z.mol')
```

尿素和 N-溴次溴酰胺的输出如图 12.12 所示。

![](img/Figure-12.12.jpg)

**图 12.12：** 尿素（`a.mol`）和 N-溴次溴酰胺（`b.mol`）的结构

形成的聚合物如图 12.13 所示，其立体化学视图见图 12.14。

![](img/Figure-12.13.jpg)

**图 12.13：** 聚合物结构（`x.mol`）

![](img/Figure-12.14.jpg)

**图 12.14：** 聚合物结构的立体化学表示

# 共价有机框架

**共价有机框架**（`COF`）的拓扑图可以使用以下结构构建，并且构建单元分子必须具有指定数量的官能团。

*   六边形

*   蜂窝状

*   Kagome

*   无连接体蜂窝状

*   正方形

*   周期性六边形

*   周期性蜂窝状

*   周期性 Kagome

*   周期性无连接体蜂窝状

*   周期性正方形

此处介绍了蜂窝状 COF 的构建。

```python
import stk

# 由 1,2-二溴乙烷和 1,3-二溴-2-(溴甲基)丙烷形成的蜂窝状 COF
# 分子 A：1,2-二溴乙烷；SMILES:BrCCBr
a = stk.BuildingBlock('BrCCBr', [stk.BromoFactory()])
stk.MolWriter().write(a, 'a.mol')

# 分子 B：1,3-二溴-2-(溴甲基)丙烷；SMILES:BrCC(CBr)CBr
b = stk.BuildingBlock('BrCC(CBr)CBr', [stk.BromoFactory()])
stk.MolWriter().write(b, 'b.mol')

x = stk.ConstructedMolecule(topology_graph=stk.cof.Honeycomb((a, b), (3, 3, 1)),)
stk.MolWriter().write(x, 'x.mol')
```

1,2-二溴乙烷和 1,3-二溴-2-(溴甲基)丙烷的输出如图 12.15 所示，形成的 COF 见图 12.16。

![](img/Figure-12.15.jpg)

**图 12.15：** 1,2-二溴乙烷（`a.mol`）和 1,3-二溴-2-(溴甲基)丙烷（`b.mol`）的结构

![](img/Figure-12.16.jpg)

**图 12.16：** 蜂窝状 COF（`x.mol`）的结构

要构建六边形 COF，需要输入具有 6 和 2 个官能团的分子作为构建单元。

要构建正方形 COF，需要输入具有 4 和 2 个官能团的分子作为构建单元。

使用具有 4 和 2 个官能团的分子构建正方形 COF 的介绍。

```python
import stk

# 由 2-(羟甲基)丙烷-1,2,3-三醇和乙烷-1,2-二醇形成的正方形 COF
# 分子 A：2-(羟甲基)丙烷-1,2,3-三醇；SMILES:OCC(O)(CO)CO
a = stk.BuildingBlock('OCC(O)(CO)CO', [stk.AlcoholFactory()])
stk.MolWriter().write(a, 'a.mol')

# 分子 B：乙烷-1,2-二醇；SMILES:OCCO
b = stk.BuildingBlock('OCCO', [stk.AlcoholFactory()])
stk.MolWriter().write(b, 'b.mol')

x = stk.ConstructedMolecule(topology_graph=stk.cof.Square((a, b), (3, 3, 3)),)
stk.MolWriter().write(x, 'x.mol')
```

`a.mol` 和 `b.mol` 的输出如图 12.17 所示，正方形 COF 结构如图 12.18 所示。

![](img/Figure-12.17.jpg)

**图 12.17：** 2-(羟甲基)丙烷-1,2,3-三醇（`a.mol`）和乙烷-1,2-二醇（`b.mol`）的结构

![](img/Figure-12.18.jpg)

**图 12.18：** 由 `a.mol` 和 `b.mol` 形成的正方形 COF

# 金属配合物

可以构建具有以下结构、指定配位数和官能团的金属-配体配合物的拓扑图：

*   桨轮状

*   卟啉

*   八面体

*   八面体 Lambda

*   八面体 Delta

*   平面正方形

*   双齿平面正方形

*   顺式保护平面正方形

使用 `stk.MCHammer()` 优化结构。

```python
# 由金属 Mn(II) 和氧代二甲胺形成的八面体配合物。
# 氧代二甲胺的 SMILES 为 NCOCN。
import stk

metal = stk.BuildingBlock(smiles='[Mn+2]', functional_groups=(stk.SingleAtom(stk.Mn(0, charge=2))for i in range(6)),
    position_matrix=[[0, 0, 0]],)
lignad = stk.BuildingBlock('NCOCN', [stk.PrimaryAminoFactory()])
stk.MolWriter().write(lignad, 'lignad.mol')

complex = stk.ConstructedMolecule(topology_graph = stk.metal_complex.OctahedralLambda (metals = metal,ligands = lignad, optimizer = stk.MCHammer(), ),)
stk.MolWriter().write(complex, 'complex.mol')
```

配体氧代二甲胺（`ligand.mol`）的输出如图 12.19 所示：

![](img/Figure-12.19.jpg)

**图 12.19：** 氧代二甲胺作为 `ligand.mol` 的结构

形成的锰配合物的结构如图 12.20 所示：

![](img/Figure-12.20.jpg)

**图 12.20：** 锰 (II) 与氧代二甲胺配合物的结构

该配合物的立体化学视图如图 12.21 所示：

![](img/Figure-12.21.jpg)

**图 12.21：** 配合物的立体化学视图

# 结论

本章涵盖了 `stk` 模块的重要功能，以阐明庞大的分子结构。阐述了从 SMILES 获取分子结构以及从单体生成聚合物结构的算法。同样，讨论了构建聚合物分子的笼状结构以及使用 `rdkit` 模块优化分子结构。通过示例说明了共价有机框架的形成和金属配合物的结构。

# 加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/dis.jpg)

# 索引

符号

1-D 数组

连接 70

2D 数组 62

2D 折线图 194

温度-时间图 195

3D 数组 61

三阶多项式方程 92

系数 92, 93

三阶多项式拟合





# 甘油粘度 106

## A

### 活度系数 310, 311

### `amino_acids.csv`

#### 转换为字典 23

### 算术运算符 34

### 数组

#### 连接 69

#### 维度 58

#### 索引 59, 61

#### 迭代 67

#### 负索引 63

#### 重塑 65, 66

#### 形状 63, 64

#### 切片 66

#### 沿行、列和高度堆叠 72

#### 转置 73

### 赋值运算符 36

### 苯酚的缔合因子

#### 在 H2O 和 CHCl3 中 75-77

### 原子质量百分比

#### 根据分子式计算 10-16

### 原子百分比 248-254

### 原子

#### 获取 226, 227

#### 高亮显示 239

#### 单个原子，获取 227, 228

## B

### 条形图 210-212

#### 用于热力学参数 212-214

### 二进制前缀 120

#### 二项式函数 181

### 玻尔轨道

#### 电子能量 265

### 键长

#### 根据键角估算 33, 34

### 键高亮显示 239

### 键类型

#### 获取 229

## C

### 笼状结构

#### 构建 330, 331

### 阴极电流效率 (CCE) 264

### `ChemFormula` 244

#### 导入 244

#### 安装 244

### 化学方程式

#### 配平 256, 269, 270

### 化学方程式

#### 使用矩阵配平 158, 159

### `.chemistry.Reaction` 模块 275

### `chemlib` 252

#### 导入 252

#### 安装 252

### `ChemPy` 268

#### 导入 268

#### 安装 268

### `cmath` 模块 39

### 己烷的燃烧 158

### 燃烧反应 256

### 比较运算符 36, 37

### 计算机代数系统 (CAS) 166

### 连接

#### 基于轴值 70

### 浓度

#### 随时间记录 53

### 条件与循环

#### `if…elif…else` 语句 44, 45

### 共价有机框架 (COF) 334

#### 六边形 COF，构建 335

#### 正方形 COF，构建 335, 336

### 晶体半径

### 获取 289-296

### `.csv` 文件

#### 读取 94-101

#### 写入 94

### 三次样条

#### 用于不规则间隔，具有更高精度 150-152

#### 用于不规则间隔，使用三个数据点 148-150

#### 插值 152

### 电流密度 121

## D

### 数据图例 209

### `data` 模块

#### 用于物理和化学常数 17, 18

### 定积分

#### 使用 185

### 溶液密度 306

### 导出单位 278, 279

### 字典 3

#### 元素，添加 8

#### 元素，删除 9

#### 元素，更新 8

#### 用于原子质量 3

#### 用于原子序数 3

#### 用于化学元素 4, 7

### `diff()` 模块

#### 微分导数，使用 172

### 扩散系数 312

### 分配系数

#### 苯酚的 74

### 动态粘度 321

## E

### 有效核电荷 296-298

### 电化学电池

#### 电荷估算 185, 186

### 电极电位 261, 262

### 电解 263

### 电磁辐射

#### 频率 264

#### 波长 264

### 电动势 (EMF) 261

### 电负性 299

### 电子

#### 在氧化还原反应中转移 43, 44

### 元素数据

#### 获取 252, 300, 301

### 元素分数

#### 以百分比计算 249

### 元素性质

#### 获取 282

### 元素

#### 添加到字典 8

#### 在字典中删除 9

#### 电离能，获取 284, 285

#### 氧化态，获取 284

#### 根据原子序数分离 278

#### 在字典中更新 8

### 实验式 255

### 电子能量，玻尔轨道 265

### 熵

#### 计算，铍化合物的 67, 68

### 平衡反应 90, 189-191

## F

### 字体样式 199, 200

### `for` 循环 47

### CH3COOH 的形成

#### 通过发酵从 I 衍生物获得 184

### 函数

#### 与分子式相关 313-315

### 函数，基于符号计算

#### `evalf()` 167

#### `expand()` 170

#### `expand_trig()` 170

#### `factor()` 170

#### `factorial()` 171

#### `lambdify()` 168

#### 对数 171

#### `powsimp()` 169

#### `prpint()` 167

#### `simplify()` 169

#### `subs()` 167

#### `trigsimp()` 169

### 函数，NumPy 77

#### 算术运算 82

#### 数组追加 80

#### 数组元素，删除 80

#### 数组，分割 79

#### 数组，等间距 80

#### 比较运算符 78

#### 累积求和 83

#### 元素，通过索引修改 82

#### 函数 `array.flatten` 81

#### 函数 `array.tolist()` 81

#### 平均值 78

#### 最小值和最大值 78, 79

#### `np.insert()` 函数 81

## G

### 网格线 200

## H

### `.html` 格式 268

## I

### 理想气体分子

#### 均方根速度和平均速度 32

### 恒等运算符 38

### `if…else` 循环

#### 使用其进行错误处理 45

### 单个元素

#### 获取 247

### `integrate()` 模块

#### 使用其进行积分 172

### 单位换算

#### 温度单位 132

#### 角度单位 128

#### 不同维度的单位 131

#### 能量单位 129

#### 力单位 130





## 长度单位 127

## 功率单位 130

## 压力单位 124

## 温度单位 129

## 时间单位 126

## 插值

### 未知变量 93, 94

## 离子组分

### 重量 309

## 离子浓度

### 单位 322

## 离子电导

### 模拟 318

## 离子平衡

### 方程式，配平 273

## 离子半径

### 获取 289-296

## 离子强度 274, 275

### 计算 308

## 同位素参数

### 获取 285-288

## K

### 凯库勒式，SMILES 223

## 运动粘度 321

## `.kinetics.arrhenius` 模块 279, 280

## L

### 拉格朗日插值 102

#### 基础 102-104

#### 甘油粘度 105

### `lambda` 函数 55, 56

### LaTeX 268

### LaTeX 形式，用于反应 276

### 限制试剂 258

#### 寻找 258

### 线性方程

#### 方程组，求解 88, 89

### 线型

#### 优化 198

### 逻辑运算符 37

## M

### 标记样式

#### 优化 196, 197

### 质量分数 248

### `math` 模块 28, 29

### Matplotlib 194

### 矩阵运算，SymPy 175

#### 算术运算 179

#### 二项式函数 181

#### 矩阵行列式 181

#### 矩阵，从列表构造 175

#### 矩阵求逆 180

#### 矩阵转置 180

#### 行和列，删除 178

#### 行和列，获取 176, 177

#### 行和列，插入 177

### 集合 182

### 矩阵行阶梯形 187

#### 方程式配平 84-87

### 成员运算符 38

### 门捷列夫 282

#### 导入 282

#### 安装 282

### 金属配合物 338, 339

### 极小值

#### 寻找，函数极小值 160, 161

### 取模运算符 35

### 摩尔 / 原子质量

#### 估算 247

### 摩尔气体常数

#### 计算，由玻尔兹曼常数 18

### 摩尔浓度

#### 计算 260

### 摩尔质量 254

### 摩尔质量，化合物的

#### 获取 268

### 分子式

#### 格式 244

### 分子结构

#### 从 `.mol` 文件 220-222

#### 优化，使用 `rdkit` 332, 333

### 分子

#### 含特定官能团 327, 328

### `.mol` 文件

#### 转换，为 SMILES 222, 223

#### 分子结构 220-222

#### 保存，在本地目录 225

### 多数据集

#### 在绘图中 207

## N

### 嵌套循环 45, 46

### `np.stack()` 函数

#### 使用轴 0 和 1 71

### 分子数

#### 计算 254

### 物质的量

#### 计算 254

### 相数 277

### NumPy 58

#### 函数 77

## O

### 渗透压 320, 321

### 氧化态，元素的

#### 获取 284

## P

### pH 260

### pH 滴定酸碱 30

### 物理和化学常数

#### 基本单位 115, 116

#### 默认单位 113, 114

### 饼图

#### 电沉积镍钴磁性合金成分 214-216

### 绘图

#### 多数据集 207

### pOH 260

### 聚合反应

#### 构建，从单体 328-330

### 10 的幂 (e) 30

### pyEQL 306

#### 导入 306

#### 安装 306

### Python 1

## Q

### 二次方程 90, 91, 189-191

### 量子效率，光化学反应的 19

### 商运算符 35

## R

### 放射性

#### 检查 245, 246

### `range()` 函数 49, 50

### 速率常数

#### 由活化能 32, 33

### 速率常数数据

#### 估算，作为列表 24-26

#### 导出，为 `.csv` 26-28

### RDKit

#### 导入 218

#### 安装 218

### 反应速率 277

### 反应

#### LaTeX 形式 276

#### Unicode 形式 277

#### 网页发布 276

### 递归 53, 54

### 相对粘度 321

### 氨基酸的 Rf 数据

#### 获取，从 `.csv` 文件 20-22

### 环

#### 位置 230

#### 大小 231

## S

### 科学常数，SciPy 111, 112

### SciPy 111

#### 用于科学计算 111

#### 插值，甘油粘度 141-148

#### 线性方程组，求解 154

#### 方程根 140

#### 科学常数 111

#### 子包 133

### SciPy 积分 133

#### 在 NMR 谱中 136-139

#### 使用 `quad` 135

#### 使用 `romberg` 136

### `.sdf` 格式

#### 使用 233-238

### 选择性数据，氨基酸的

#### 获取，从 `.csv` 文件 22

### 选择性行，`amino_acid.csv` 文件

#### 获取 51

### 集合 182

### 联立任意方程

#### 求解，浓度 188, 189

### 正弦

#### 计算，由弧度 33

### SI 前缀 118-120

### SMILES

#### 化学结构 218-220

#### 凯库勒式 223, 224

#### `.mol`，转换为 222, 223

#### 结构 326

#### 转为 `.mol` 块 224, 225

### 溶液参数 315-318

### 电导率 307

### 自旋-自旋耦合

#### 预测，在 NMR 中 55

### 样条插值 143

### 统计函数 162

### 立体化学标记

#### 在分子中 238

### stk 326





化学计量系数 187, 188

化学计量摩尔质量分数 270, 271

直线曲线拟合方程 154-158

子图 205

符号计算，SymPy

基础 166

SymPy 166

方程求解 173, 174

在化学中的应用 183

矩阵运算 175-180

符号计算 166

T

刻度线间隔 203

刻度线 202

`timer()` 函数 52

迁移数 319, 320

U

Unicode 268

Unicode 形式，用于反应式 277

单位换算 116

用户输入数据

错误处理 42, 43

数据审查 40-42

V

蒸气压 160

甘油的粘度 105

三阶多项式拟合 106

理想气体体积

估算 18

W

网络发布 276

while 循环 46, 47

