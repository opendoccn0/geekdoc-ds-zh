
![](img/978-3-030-61541-3_CoverFigure.jpg)

谢尔盖·库尔加林
沃罗涅日国立大学数字技术系，沃罗涅日，俄罗斯

谢尔盖·博尔祖诺夫
沃罗涅日国立大学数字技术系，沃罗涅日，俄罗斯

ISBN 978-3-030-61540-6
电子书 ISBN 978-3-030-61541-3
[`doi.org/10.1007/978-3-030-61541-3`](https://doi.org/10.1007/978-3-030-61541-3)

© Springer Nature Switzerland AG 2021

本作品受版权保护。无论涉及材料的全部还是部分，所有权利均由出版商保留，特别是翻译权、转载权、插图重用权、朗诵权、广播权、以缩微胶片或任何其他物理方式复制的权利，以及信息存储和检索、电子改编、计算机软件的传输权，或以目前已知或未来开发的类似或不同方法进行的传输权。

在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也并不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。

出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。无论是出版商还是作者或编辑，均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的担保。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本 Springer 印记由注册公司 Springer Nature Switzerland AG 出版。

注册公司地址为：Gewerbestrasse 11, 6330 Cham, Switzerland

## 前言

计算技术的快速发展对本领域年轻专业人员的培养提出了特殊要求。随着现代计算机系统能力的快速增长，为满足科学、技术、工业和经济需求而必须解决的问题的复杂性也在同步增长。因此，我们认为，计算专业人员必须具备关于相关数学框架发展以及如何创建解决上述问题方法的基础知识。

代数和几何被认为是重要的领域，其思想和成果在信息系统开发以及为商业项目开发的软件中得到积极应用。代数的基本概念是数值矩阵和处理矩阵算法的方法。它们可广泛应用于科学技术问题和游戏行业。游戏技术以及增强现实和替代现实技术的快速发展，意味着我们必须特别关注大学课程中的解析几何和线性代数、三维空间中的模式特性以及处理二维和三维对象的快速算法。

线性代数算法的另一个有前景的应用领域是近年来快速发展的大数据。对超大规模数据集的分析不仅需要知识和运用已知方法，还提出了开发新方法和高性能算法的挑战。

本教材是为高等教育自然科学专业学生编写的线性代数和解析几何入门教材。它基于沃罗涅日国立大学计算机科学系一年级学生所学的《代数与几何》、《解析几何》以及《基础与计算机代数》课程。该教材旨在用于理论培训，作为现有教科书的补充，用于实践和实验课程，也用于自学。今后，“代数”和“线性代数”将被视为等同，“几何”和“解析几何”亦然。

作者试图以最易于理解的形式呈现材料，同时不牺牲定义和定理的严谨性。陈述（定理、性质）附有证明，或引用专业文献以供深入学习材料。

代数和几何的基础以最适合未来计算专业人员的形式呈现。我们考虑了处理矩阵、向量和线性方程组的基本算法。理论材料包含大多数类型问题的解答，并辅以大量分析示例。示例的结尾由符号 ![ $$\square $$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq1.png) 标示。每章末尾都附有自学问题。其中许多问题不仅提供完整答案，还提供详细解答。星号（*****）标记的是高级（难度增强）问题。

除了传统上包含在代数和几何课程中的章节外，其中一章专门介绍现代密码学分支的数学基础，即椭圆曲线密码学。本章的存在将成为数学课程与应用软件开发者在实践中应用的方法之间的连接纽带。

关于量子计算的部分是代数应用的一个例子。它展示了线性代数的概念如何用于构建新算法，这些算法的计算能力大大超过了现有算法。

让我们简要总结一下本教材的内容。前四章致力于线性代数的经典分支；它们讨论了矩阵和行列式，以及线性方程组；给出了向量空间概念和齐次系统基本解的定义。接下来的几章介绍了向量代数的基础以及平面和三维空间中的坐标方法。以下主题被考虑：三维空间中的向量、平面上的直线方程、空间中的平面方程以及空间中的直线方程。分析了二次曲线。椭圆曲线的材料通常不包含在“传统”的代数和几何课程中。然而，在我们看来，本书中包含这些内容有助于更深入地理解线性代数和解析几何的方法，并为在理论和实践密码学中解决此类问题提供了方法实现的示例。

我们使用 Python 编程语言来说明所讨论的算法。这使我们能够在学习的初始阶段让读者熟悉实现过程。选择 Python 是因为它是一种通用且广泛使用的通用编程语言，适合成功实现数值算法；Python 是一种不断发展的语言；并且它的许多实现是开源的。Python 拥有必要的工具，可以自动检查在程序代码创建过程中可能出现的错误。大量额外库（如 `NumPy`、`SciPy`、`pandas`）的可用性极大地扩展了程序员的能力。因此，这种语言非常适合用于教授线性代数和解析几何算法。



截至撰写本文时，被称为“Python 2”的 Python 版本仍在许多重要项目和文献中使用。然而，Python 2 的官方支持正在减少，并计划终止。因此，本书使用最新的主要版本“Python 3”。请注意，Python 2 和 Python 3 之间存在显著差异；不过，有扩展支持文档和工具可用于在两个主要版本之间进行转换。更多详情请参考 Python 官方网站（[`www.python.org/`](https://www.python.org/)）。

本书提供了一份关于线性代数和解析几何的培训文献清单，可用于更详细地研究本教材涉及的问题。

附录包含参考信息，包括 Python 和 C 中的基本运算符、三角函数公式以及希腊字母表。这减少了查阅参考文献的必要性。

下图以有向图的形式展示了章节信息依赖关系图，反映了学习学术材料的优先顺序。例如，在学习了第 1、2 和 3 章之后，你可以继续学习第 4 章或第 6 章，这两章的内容相对独立。在学习完第 9 章之后，我们认为第 11 章和第 12 章可以按任意顺序掌握。

![../images/480021_1_En_BookFrontmatter_Figb_HTML.png](img/480021_1_En_BookFrontmatter_Figb_HTML.png)

## 致谢

作者衷心感谢同事们有益的讨论和批评性意见。Artem Atanov、Alexey Bukhovets、Tatiana Churakova、Andrei Fediakov、Evgenii Kiselev、Alexander Loboda、Pavel Lukin、Peter Meleshenko、Leonid Minin、Mikhail Semenov 和 Sergei Zapryagaev 的宝贵意见对改进文本非常有帮助。

Springer 的专家在本书工作的所有阶段都提供了巨大帮助。我们特别感谢编辑 Aliaksandr Birukou、Ronan Nugent 和 Wayne Wheeler，我们与他们合作，成功完成了本书和我们之前的书籍。程序代码的检查是在沃罗涅日国立大学计算机科学系学生的协助下完成的——Anna Danilova、Artem Konovskoy、Nikolai Paukov、Margarita Tepliakova、Vladimir Ushakov 和 Sergei Zaitsev。

本书的手稿在沃罗涅日国立大学作为基础教材使用了几个学期。他们的兴趣和热情对培训课程的内容产生了积极影响。我们感谢所有参加代数和几何课程的学生，感谢他们帮助纠正手稿初稿中发现的一些印刷错误和错误。Pavel Burdyug、Dmitry Demianov、Kirill Ganigin、Elizaveta Koroteyeva、Zakhar Korsakov、Denis Makushin、Pavel Nekrasov、Natalya Salova、Anna Tsybulskaia、Dmitry Tynyanyy 和 Anna Yankevich 等学生在检查问题和练习的解答与答案方面提供了巨大帮助。

当然，文本中所有其他错误完全由作者负责。

Sergei Kurgalin 特别感谢 Olga Kurgalina 和 Alexander Shirokov 在本书撰写过程中给予的持续支持。

Sergei KurgalinSergei Borzunov 沃罗涅日，俄罗斯沃罗涅日，俄罗斯 2019 年 7 月符号表

![ $$\mathbb {N}$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq2.png)

自然数集

![ $$\mathbb {Z}$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq3.png)

整数集

![ $$\mathbb {Q}$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq4.png)

有理数集

![ $$\mathbb {R}$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq5.png)

实数集

![ $$\mathbb {C}$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq6.png)

复数集

![ $$\mathbb {R}^n$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq7.png)

*n*维向量空间

![ $$\varnothing $$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq8.png)

空集

*A* ⇒ *B*

逻辑蕴含或蕴涵

*A* ⇔ *B*

逻辑等价

∀*x*(*P*(*x*))

对所有*x*，命题*P*(*x*)为真

∃*x*(*P*(*x*))

存在*x*使得命题*P*(*x*)为真

*A* **and**  *B*

逻辑表达式*A*和*B*的合取

*A* **or**  *B*

逻辑表达式*A*和*B*的析取

*A* ≡ *B*

等价

{*a* [1] ,  *a* [2] ,  … ,  *a* [*n*]  }

由元素*a* [1], *a* [2], …, *a* [*n*]组成的集合

![ $$\sum \limits _{i=1}^n a_i$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq9.png)

和*a* [1] + *a* [2] + ⋯ + *a* [*n*]

![ $$\prod \limits _{i=1}^n a_i$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq10.png)

积*a* [1] *a* [2]…*a* [*n*]

*A* = (*a* [*ij*]  )

由元素*a* [*ij*]构成的矩阵

*A* ^(*T*)  

矩阵*A*的转置矩阵

*I*

单位矩阵

*O*

零矩阵

*δ* [*ij*]  

克罗内克δ函数

[*A*,  *B*]

矩阵*A*和*B*的交换子

tr *A*

矩阵*A*的迹

*O*(*g*(*n*))

增长速度不快于函数*g*(*n*)的函数类

*G*(*V*,  *E*)

*G*是具有顶点集*V*和边集*E*的图

*d*(*v*)

图中顶点*v*的度

*D*(*V*,  *E*)

*D*是具有顶点集*V*和边集*E*的有向图

*d* ^+ (*v*)

有向图中顶点*v*的出度

*d* ^− (*v*)

有向图中顶点*v*的入度

⌊*x*⌋

*x*的下取整函数，即小于或等于实数*x*的最大整数（定义见第 78 页）

*M* [*ij*]  

位于第*i*行和第*j*列交叉处的矩阵元素的附加子式

*A* [*ij*]  = (−1) ^(*i*+*j*)  *M* [*ij*]  

元素*a* [*ij*]的代数余子式

*A* ^(−1) 

矩阵*A*的逆矩阵

![ $$M_{j_1,j_2,\dots ,j_k}^{i_1,i_2,\dots ,i_k}$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq11.png)

*k*阶子式（见第 59 页）

rk *A*

矩阵*A*的秩

*e* ^(*A*)   或 ![ $$\exp A$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq12.png)

矩阵*A*的指数

![ $$\ln A$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq13.png)

矩阵*A*的对数

![ $$i = \sqrt {-1}$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq14.png)

虚数单位

*z* ^∗ 

复数*z*的共轭复数

|*z*|

复数*z*的模

![ $$\arg z$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq15.png)

复数的辐角

*Z* ^(*H*)  

厄米共轭矩阵

|*ψ*〉

量子态

|0〉, |1〉

量子比特的基本量子态

*σ* [1] ,  *σ* [2] ,  *σ* [3] 

泡利矩阵

***x***= [*x* [1] , … , *x* [*n*] ] ^(*T*)

*n*维空间![ $$\mathbb {R}^n$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq16.png)中的向量

***0***

零向量

∥***x*** ∥

向量***x***的欧几里得范数

*X* [gen.] 

齐次线性方程组的通解

*X* [spec.] 

非齐次线性方程组的特解

Pr [*L*] ***a***

向量***a***在直线*L*上的投影（见第 256 页）

***i***,    ***j*** ,    ***k*** 

笛卡尔坐标系的单位向量

***a***⊥ ***b*** 

向量***a***和***b***正交

(***a*** ⋅ ***b*** )

向量的标量积或内积

***a***× ***b*** 

向量的向量积或外积

(***a*** ,  ***b*** ,  ***c*** )

标量三重积

***a*** × (***b***   ×   ***c*** )

向量三重积

abs(*x*)

实数*x*的绝对值

sgn(*x*)



实数 `x` 的符号

`μ`

归一化因子（参见第 285 页和第 311 页）

`δ`

点到直线或平面的偏差

![ $$\mathcal {A}(\boldsymbol {x},\boldsymbol {y})$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq17.png)

双线性形式

`ω`(`x`)

二次形式

`ε`

二阶曲线的离心率

`Γ`

具有实数点的椭圆曲线

`Ξ`

具有有理数点的椭圆曲线

![ $$\mathcal {O}$$ ](img/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq18.png)

椭圆曲线的无穷远点

`A` ⊕ `B`

椭圆曲线上两点 `A` 和 `B` 的和

© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[`doi.org/10.1007/978-3-030-61541-3_1`](https://doi.org/10.1007/978-3-030-61541-3_1)

# 1. 矩阵与矩阵算法

Sergei Kurgalin^(1  ) 和 Sergei Borzunov^(1  )(1)数字技术系，沃罗涅日国立大学，沃罗涅日，俄罗斯

## 1.1 矩阵及其运算

大小为 `m` × `n` 的**矩阵**是一个包含 `m` 行和 `n` 列的数字矩形表格。

矩阵通常写成如下形式![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ1_HTML.png](img/480021_1_En_1_Equ1_HTML.png)(1.1)

矩阵通常用大写拉丁字母表示，例如 `A`、`B`、`U`、…

包含在矩阵中的数字 `a` [`ij`] 是其**元素**。矩阵 `A` 中具有相同第一个索引 `i` 的元素 `a` [`i1`]、`a` [`i2`]、…、`a` [`in`] 的有序集合称为矩阵的第 `i` 个**行**，而具有相同第二个索引 `j` 的元素 `a` [`1j`]、`a` [`2j`]、…、`a` [`mj`] 的有序集合称为第 `j` 个**列**。因此，任意元素 `a` [`ij`] 的第一个索引表示行号，第二个索引表示列号，该元素位于它们的交点处。

广泛使用矩阵的简写形式：![ $$\displaystyle \begin{aligned} A = (a_{ij}), \;\; i = 1,2,\dots,m; \;\; j=1,2,\dots,n. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ2.png)(1.2)

`n` 个数字的列也称为 `n` 维**向量**，或简称**向量**。因此，1 维向量表示单个数字，或者换句话说，是**标量**。

注意

矩阵最初是为了紧凑地记录线性方程组而引入的。现在，它们被用于数学和物理学的各个分支及其应用中，以便更简单地表示对矩阵元素的各种数学运算。

示例 1.1 计算机屏幕上以 RGB 格式表示的点是一个 3 维向量，其分量为![ $$\displaystyle \begin{aligned} P = \begin{bmatrix} p_R\\ p_G\\ p_B \end{bmatrix} , \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ3.png)(1.3)其中 `p` [`R`]、`p` [`G`]、`p` [`B`] 是区间 [0, 1] 内的实数，它们分别表征红色、绿色和蓝色颜色分量的强度。分量值的各种组合允许获得任何颜色。特别是，向量![ $$\displaystyle \begin{aligned} P_1 = \begin{bmatrix} \;1\;\;\\ \;0\;\;\\ \;0\;\; \end{bmatrix}\text{ 和 }\; P_2 = \begin{bmatrix} \;0{.}2\;\;\\ \;0{.}2\;\;\\ \;0{.}6\;\; \end{bmatrix} \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ4.png)(1.4)分别确定红色和深蓝色。 ![ $$\square $$ ](img/480021_1_En_1_Chapter_TeX_IEq1.png)

如果满足条件 `m` = `n`，则该矩阵称为 `n` 阶**方阵**。如果行数不等于列数，即满足不等式 `m`≠`n`，则这样的矩阵是**矩形**矩阵。

注意对于矩阵的表示，也使用以下符号：![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ5_HTML.png](img/480021_1_En_1_Equ5_HTML.png)(1.5)

**实**矩阵的元素是集合 ![ $$\mathbb {R}=(-\infty ,\infty )$$ ](img/480021_1_En_1_Chapter_TeX_IEq2.png) 中的实数，而**复**矩阵的元素是复数。

注意

在标准数学符号中，元素的索引从 1 开始：`i`、`j` = 1, 2, … 在许多编程语言中，包括 Python 和 C，行和列分别从 0 编号到 `m` − 1 和 `n` − 1。在用这些语言实现矩阵算法时，应注意这一差异。

对于矩阵 `A`，我们将构建一个新矩阵 `B`，其中我们转置行和列：![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ6_HTML.png](img/480021_1_En_1_Equ6_HTML.png)(1.6)这样的矩阵 `B` 称为相对于 `A` 的**转置**矩阵，记为 `A` ^(`T`)。很容易看出，再次应用转置操作会返回到初始矩阵：(`A` ^(`T`))^(`T`) = `A`。示例 1.2

相对于矩阵 ![ $$A=\begin {bmatrix}5 &amp; 0 &amp; -4\\ 2 &amp; -1 &amp; 3\\ \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq3.png) 的转置矩阵是 ![ $$A^T=\begin {bmatrix} 5 &amp; 2\\ 0 &amp; -1\\ -4 &amp; 3\\ \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq4.png)。 ![ $$\square $$ ](img/480021_1_En_1_Chapter_TeX_IEq5.png)

设 `A` 是一个方阵。其**主对角线**是具有相同索引的元素 `a` [11]、`a` [22]、…、`a` [`nn`] 的集合，而**副对角线**或**交叉对角线**是矩阵的元素 `a` [`n1`]、`a` [(`n`−1)2]、…、`a` [1`n`] 的集合。

如果一个方阵的所有位于主对角线之外的元素都等于零，则称其为**对角矩阵**：![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ7_HTML.png](img/480021_1_En_1_Equ7_HTML.png)(1.7)如果在形式为 (1.7) 的对角矩阵中，对于所有值 `i` = 1, 2, …, `n`，等式 `d` [`i`] = 1 成立，则该矩阵称为**单位矩阵**或**幺矩阵**，并记为 `I`；如果所有元素 `d` [`i`] = 0，则称为**零矩阵**或**空矩阵**，并记为 `O`：![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ8_HTML.png](img/480021_1_En_1_Equ8_HTML.png)(1.8)为了表示单位矩阵的元素，使用**克罗内克** ^(¹) **符号**，其定义如下：![ $$\displaystyle \begin{aligned} \delta_{ij}= \begin{cases} 1,\;\text{ if }i=j,\\ 0,\;\text{ if }i\neq j. \end{cases} \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ9.png)(1.9)因此，在符号表示中，我们有 `I` = (`δ` [`ij`])，其中 `i`、`j` = 1, 2…, `n`。注意

通常，在克罗内克符号的表示中，索引用逗号分隔：`δ` [`i`,`j`]。

如果当 `i` > `j` 时 `a` [`ij`] = 0，即所有位于主对角线下方的元素都等于零，则矩阵 `A` = (`a` [`ij`]) 称为**上三角矩阵**。类似地，如果当 `i` < `j` 时 `b` [`ij`] = 0，即所有位于主对角线上方的元素都等于 0，则矩阵 `B` = (`b` [`ij`]) 称为**下三角矩阵**。

上三角矩阵和下三角矩阵可以如图 1.1 所示进行示意性表示。![../images/480021_1_En_1_Chapter/480021_1_En_1_Fig1_HTML.png](img/480021_1_En_1_Fig1_HTML.png)

图 1.1

上三角矩阵 `A` 和下三角矩阵 `B` 的示意图。高亮显示了非零元素的位置

如果对于所有值 `i`、`j` = 1, 2, …, `n`，元素 `a` [`ij`] = `a` [`ji`]，换句话说，所有关于主对角线对称的元素彼此相等，则方阵 `A` = (`a` [`ij`]) 称为**对称矩阵**。



考虑到转置矩阵的概念，对称性条件可以写成等式 `A = A^(T)` 的形式。

对于**反对称**矩阵，其元素满足 `a[ij] = -a[ji]`，其中 `i, j = 1, 2, …, n`。

现在我们来讨论矩阵相等的概念。两个大小为 `m × n` 的矩阵 `A = (a[ij])` 和 `B = (b[ij])` 是**相等**的，当且仅当对于所有的 `i` 和 `j`，都有 `a[ij] = b[ij]`。因此，相等性这一性质只能在大小相同的矩阵之间成立。

例 1.3
考虑两个矩阵 `C` 和 `D`：
![ $$\displaystyle \begin{aligned} C= \begin{bmatrix} 1 &amp; c²\\ -c² &amp; c⁴ \end{bmatrix},\quad D= \begin{bmatrix} d² &amp; -d\\ d &amp; d² \end{bmatrix}, \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ10.png)
(1.10)
其中 `c` 和 `d` 是某些实数。
矩阵相等 `C = D` 等价于反映各元素相等的方程组：
![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ11_HTML.png](img/480021_1_En_1_Equ11_HTML.png)
(1.11)

那么，矩阵 `C` 和 `D` 相等，当且仅当满足等式 `c = ±1` 和 `d = -1`。 ![ $$\square $$ ](img/480021_1_En_1_Chapter_TeX_IEq6.png)

例 1.4
**二元矩阵**或 (0, 1)-**矩阵**是指元素取值为 0 或 1 的矩阵。让我们计算一下大小为 `m × n` 的二元矩阵有多少个。

这样的矩阵的每个元素只能取两个值。由于一个由 `m` 行和 `n` 列组成的矩阵总共有 `mn` 个元素，因此我们得到 `2^(mn)` 种为元素赋值的方式。所以，大小为 `m × n` 的二元矩阵的数量是 `2^(mn)`。 ![ $$\square $$ ](img/480021_1_En_1_Chapter_TeX_IEq7.png)

考虑矩阵的基本运算。矩阵的运算是通过对其元素进行众所周知的算术运算来引入的。实数的加法和乘法自然地推广到矩阵上，并构成了**矩阵代数**的基本运算。

两个大小相同（均为 `m × n`）的矩阵 `A = (a[ij])` 和 `B = (b[ij])` 的**和**是一个相同大小的矩阵 `C = (c[ij])`，其元素为 `c[ij] = a[ij] + b[ij]`。矩阵的和记作 `C = A + B`。

注意，只能对大小相同的方阵或矩形矩阵进行加法运算。

例 1.5
给定两个矩阵 `A` 和 `B`：
![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 2 &amp; 0 &amp; -1\\ 1 &amp; 3 &amp; 4 \end{bmatrix},\quad B= \begin{bmatrix} 0 &amp; 5 &amp; 3\\ 2 &amp; 1 &amp; 4 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ12.png)
(1.12)
通过执行对应元素的加法运算，求它们的和 `A + B`：
![ $$\displaystyle \begin{aligned} A+B= \begin{bmatrix} 2+0 &amp; 0+5 &amp; -1+3\\ 1+2 &amp; 3+1 &amp; 4+4 \end{bmatrix}= \begin{bmatrix} 2 &amp; 5 &amp; 2\\ 3 &amp; 4 &amp; 8 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ13.png)
(1.13)
![ $$\square $$ ](img/480021_1_En_1_Chapter_TeX_IEq8.png)

实数 `α` 与矩阵 `A = (a[ij])` 的**乘积** `αA` 是一个矩阵 `C = (c[ij])`，其元素为 `c[ij] = α ⋅ a[ij]`。

例 1.6
假设给定实数 `α = 2`，`β = -3`，以及矩阵
![ $$A=\begin {bmatrix} 0 &amp; -1 &amp; 2\\ -2 &amp; 3 &amp; 4 \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq9.png)。
那么
![ $$\alpha A = 2A =\begin {bmatrix} 0 &amp; -2 &amp; 4\\ -4 &amp; 6 &amp; 8\end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq10.png),
![ $$\beta A = (-3)A =\begin {bmatrix}0 &amp; 3 &amp; -6\\ 6 &amp; -9 &amp; -12\end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq11.png).

![ $$\square $$ ](img/480021_1_En_1_Chapter_TeX_IEq12.png)

基于引入的运算，我们可以根据定义构成矩阵的差：`A - B = A + (-1)B`。因此，矩阵的差不过是第一个加项与乘以数 (-1) 的第二个加项的和。

注意，对于反对称矩阵 `A`，等式 `A^(T) = -A` 成立。

例 1.7
求例 1.5 中定义的矩阵的差：
![ $$\displaystyle \begin{aligned} A-B= &amp;\begin{bmatrix} 2 &amp; 0 &amp; -1\\ 1 &amp; 3 &amp; 4 \end{bmatrix} - \begin{bmatrix} 0 &amp; 5 &amp; 3\\ 2 &amp; 1 &amp; 4 \end{bmatrix} = \begin{bmatrix} 2 &amp; 0 &amp; -1\\ 1 &amp; 3 &amp; 4 \end{bmatrix} +(-1) \begin{bmatrix} 0 &amp; 5 &amp; 3\\ 2 &amp; 1 &amp; 4 \end{bmatrix}\\= &amp;\begin{bmatrix} 2+(-1)0 &amp; 0+(-1)5 &amp; -1+(-1)3\\ 1+(-1)2 &amp; 3+(-1)1 &amp; 4+(-1)4 \end{bmatrix}= \begin{bmatrix} 2 &amp; -5 &amp; -4\\ -1 &amp; 2 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equc.png)

![ $$\square $$ ](img/480021_1_En_1_Chapter_TeX_IEq13.png)

引入的运算具有以下性质，这些性质对于任意矩阵 `A`、`B` 和 `C` 以及所有
![ $$\lambda ,\mu \in \mathbb {R}$$ ](img/480021_1_En_1_Chapter_TeX_IEq14.png) 都成立：

1.  `A + B = B + A`（加法交换律）；
2.  `(A + B) + C = A + (B + C)`（加法结合律）；
3.  `λ(μA) = (λ ⋅ μ)A`；
4.  `λ(A ± B) = λA ± λB`；
5.  `(λ ± μ)A = λA ± μA`；
6.  `A + O = O + A = A`。

线性代数的主要运算是矩阵的乘法。它基于两个初始矩阵，允许构造一个新的矩阵。

为了引入这个概念，让我们首先考虑一个特殊情况。一个包含 `n` 个元素的行与一个包含 `n` 个元素的列的乘积是一个元素，它等于行和列对应元素乘积之和：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} a_1 &amp; a_2 &amp; \dots &amp; a_n \end{bmatrix} \begin{bmatrix} b_1 \\ b_2 \\ \vdots \\ b_n \end{bmatrix} = a_1b_1 + a_2b_2 + \dots + a_nb_n. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ14.png)
(1.14)
例 1.8
计算行 `[1, 2, 4, 8, 16]` 与列 `[16, 8, 4, 2, 1]^(T)` 的乘积：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 2 &amp; 4 &amp; 8 &amp; 16 \end{bmatrix} \begin{bmatrix} 16 \\ 8 \\ 4 \\ 2 \\ 1 \end{bmatrix} = 1\cdot 16 + 2\cdot 8 + 4\cdot 4 + 2\cdot 8 + 1\cdot 16=80\. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ15.png)
(1.15)

![ $$\square $$ ](img/480021_1_En_1_Chapter_TeX_IEq15.png)

现在让我们考虑任意大小矩阵的一般情况。

大小为 `m × n` 的矩阵 `A = (a[ij])` 与大小为 `n × p` 的矩阵 `B = (b[ij])` 的**乘积**是一个大小为 `m × p` 的矩阵 `C = (c[ij])`，其元素根据以下规则表示：
![ $$\displaystyle \begin{aligned} c_{ij}=\sum^{n}_{k=1}a_{ik}b_{kj}.{} \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ16.png)
(1.16)
矩阵的乘积记作 `C = A ⋅ B` 或 `C = AB`。
因此，矩阵 `C = AB` 的元素 `c[ij]` 是矩阵 `A` 的第 `i` 行元素与矩阵 `B` 的第 `j` 列对应元素乘积之和（图 1.2）。
![../images/480021_1_En_1_Chapter/480021_1_En_1_Fig2_HTML.png](img/480021_1_En_1_Fig2_HTML.png)

图 1.2
矩阵 `(a[ij])` 和 `(b[ij])` 的乘法



示例 1.9 执行矩阵乘法运算
$$
\begin{bmatrix} 1 & 2 \\ -3 & 4 \end{bmatrix}
$$
与
$$
\begin{bmatrix} -3 & 6 \\ 5 & -4 \end{bmatrix}
$$
：
$$
\begin{aligned}
\begin{bmatrix} 1 & 2 \\ -3 & 4 \end{bmatrix} \begin{bmatrix} -3 & 6 \\ 5 & -4 \end{bmatrix}
&= \begin{bmatrix} 1\cdot (-3)+2\cdot 5 & 1\cdot 6 + 2\cdot(-4) \\ (-3)\cdot (-3)+4\cdot 5 & (-3)\cdot 6 + 4\cdot(-4) \end{bmatrix} \\
&= \begin{bmatrix} 7 & -2 \\ 29 & -34 \end{bmatrix}.
\end{aligned}
$$
(1.17)
$$
\square
$$
注

上述引入的矩阵乘积定义看起来不如加法定义自然。然而，正是这种引入乘法运算的方法，使得在矩阵代数中能够保留许多实数乘积所具有的典型性质。

满足以下性质：

1.  `A(B + C) = AB + AC`，`(B + C)A = BA + CA`（乘法对加法的分配律）；
2.  `(AB)C = A(BC)`（乘法的结合律）；
3.  `OA = AO = O`（零矩阵的性质）；
4.  `IA = AI = A`（单位矩阵的性质）。

在一般情况下，矩阵乘积中，它们的顺序至关重要，以下示例将予以说明。

示例 1.10

令
$$
A=\begin{bmatrix}2 & -1 \\ 1 & 0\end{bmatrix}
$$
与
$$
B=\begin{bmatrix}3 & 0\\ 1 & -1\end{bmatrix}.
$$

则我们有
$$
\begin{aligned}
A\,B= \begin{bmatrix} 2 & -1 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} 3 & 0\\ 1 & -1 \end{bmatrix}= \begin{bmatrix} 2\cdot 3 + (-1)\cdot 1 & 2\cdot 0 + (-1)\cdot (-1) \\ 1\cdot 3 + 0\cdot 1 & 1\cdot 0 + 0\cdot (-1) \\ \end{bmatrix}= \begin{bmatrix} 5 & 1\\ 3 & 0 \end{bmatrix},
\end{aligned}
$$
(1.18)
同时，以不同顺序执行的矩阵乘积等于
$$
\begin{aligned}
B\,A= \begin{bmatrix} 3 & 0\\ 1 & -1 \end{bmatrix} \begin{bmatrix} 2 & -1 \\ 1 & 0 \end{bmatrix}= \begin{bmatrix} 3\cdot 2 + 0\cdot 1 & 3\cdot (-1) + 0\cdot 0 \\ 1\cdot 2 + (-1)\cdot 1 & 1\cdot (-1) + (-1)\cdot 0 \\ \end{bmatrix}= \begin{bmatrix} 6 & -3\\ 1 & -1 \end{bmatrix}.
\end{aligned}
$$
(1.19)
$$
\square
$$

因此，矩阵乘法是**非交换的**，即当乘数顺序交换时，结果可能改变。

正如矩阵乘积定义直接表明的那样，它们可以相乘当且仅当第一个乘数——矩阵 `A` 的行数与第二个乘数——矩阵 `B` 的行数相同。我们还应注意，乘积 `AB` 的存在并不意味着乘积 `BA` 的存在。

### 矩阵换位子与矩阵迹

如果 `AB = BA`，则称矩阵 `A` 和 `B` 是**可交换的**（或**可置换的**）。可交换矩阵必然是方阵且具有相同的阶数。两个同阶方阵的**换位子**是值
$$
[A,B] = AB - BA.
$$
(1.20)
根据定义，对于可交换矩阵，满足条件 `[A, B] = O`。

*示例 1.11*

计算 `[A, B]`，如果
$$
A= \begin{bmatrix} -1 & 2 & -2\\ 2 & 1 & -1\\ -1 & -1 & -1 \end{bmatrix},\quad B= \begin{bmatrix} 1 & 0 & -1\\ -1 & 1 & 1\\ 2 & 0 & 0 \end{bmatrix}.
$$
(1.21)
解
$$
\begin{aligned}
AB= \begin{bmatrix} -1 & 2 & -2\\ 2 & 1 & -1\\ -1 & -1 & -1 \end{bmatrix} \; \begin{bmatrix} 1 & 0 & -1\\ -1 & 1 & 1\\ 2 & 0 & 0 \end{bmatrix}= \begin{bmatrix} -7 & 2 & 3\\ -1 & 1 & -1\\ -2 & -1 & 0 \end{bmatrix},
\end{aligned}
$$
(1.22)
$$
\begin{aligned}
BA= \begin{bmatrix} 1 & 0 & -1\\ -1 & 1 & 1\\ 2 & 0 & 0 \end{bmatrix} \, \begin{bmatrix} -1 & 2 & -2\\ 2 & 1 & -1\\ -1 & -1 & -1 \end{bmatrix}= \begin{bmatrix} 0 & 3 & -1\\ 2 & -2 & 0\\ -2 & 4 & -4 \end{bmatrix},
\end{aligned}
$$
(1.23)
$$
\begin{aligned}
[A,B]= AB-BA= \begin{bmatrix} -7 & -1 & 4\\ -3 & 3 & -1\\ 0 & -5 & 4 \end{bmatrix}.
\end{aligned}
$$
(1.24)

$$
\square
$$

示例 1.12 证明**雅可比恒等式**，该恒等式对任意 `n × n` 矩阵的换位子成立：
$$
[[P,Q],R] + [[Q,R],P] + [[R,P],Q] \equiv O.
$$
(1.25)
证明 使用换位子的定义 `[P, Q] = PQ − QP`，则
$$
\begin{aligned}
[[P,Q],R] & = [PQ-QP,R] = (PQ-QP)R-R(PQ-QP) \notag\\
& = PQR-QPR-RPQ+RQP.
\end{aligned}
$$
(1.26)
然后，以类似方式，我们将和中的其余项表示为：
$$
\begin{aligned}
[[Q,R],P] &= QRP - RQP - PQR + PRQ,
\end{aligned}
$$
(1.27)
$$
\begin{aligned}
[[R,P],Q] &= RPQ - PRQ - QRP + QPR.
\end{aligned}
$$
(1.28)

值 (1.26)、(1.27) 和 (1.28) 的和，经过化简后容易看出，等于零。因此，雅可比恒等式得证。

$$
\square
$$

方阵 `A = (a_{ij})` 的**迹** `tr A`，其中 `1 ≤ i, j ≤ n`，是其对角元素之和：
$$
\mathrm{tr}\,A=\sum_{i=1}^n a_{ii}.
$$
(1.29)
矩阵 `A` 迹的另一种表示是 `Sp A`，源自德语单词“spur”。

示例 1.13

`n × n` 单位矩阵 `I` 的迹等于其阶数：`tr I = n`。
$$
\square
$$

### 矩阵乘法中乘法运算次数的估计

为了估计计算算法的工作时间，需要知道程序中执行的乘法运算次数。让我们确定矩阵乘法运算的这个次数。



假设两个乘积矩阵均为方阵且具有相同的阶数 *n*。那么 *AB* 是一个 *n* × *n* 矩阵。为了计算所有结果元素，我们需要进行 *n* ² 次行与列的乘法。行与列的乘法恰好包含 *n* 次实数乘法。因此，为了确定乘积 *AB*，我们需要进行 *n* ³ 次实数乘法。

**注意**

存在非初等算法，允许以更少的操作次数进行矩阵乘法。其中最著名的此类算法是 `Strassen` 算法。请注意，使用 `Strassen` 算法和类似的非初等矩阵乘法方法的优势，只有在矩阵尺寸足够大时才会显现出来 [20]。

现代科学技术任务、游戏产业项目以及增强现实和替代现实技术，都要求在海量数据上快速执行矩阵运算。这就是为什么矩阵的转置、乘法等操作目前都使用并行编程方法来执行。在高性能并行系统上处理矩阵有其自身的特殊性，这与计算机内存中的数据表示方法以及处理器间通信方法有关。在文献 [5, 27, 56] 中，介绍了适用于高性能计算系统的基本矩阵代数算法。此类算法的实现示例在 [42] 中提供。

**注意**

如上所述，矩阵元素是实数和复数。除此之外，元素也可以是能够执行代数运算的函数。在这种情况下，我们称之为**函数矩阵**。除非另有说明，后续仅考虑数值矩阵。

## 1.2 算法的概念，算法的正确性

在第 1.4 节中，将展示使用 Python 语言处理矩阵的算法。因此，下面我们将初步考虑算法的概念和算法的正确性，并展示如何评估其效率。**算法**是一种精确的指令，定义了从变化的源数据到所寻求结果的计算过程（数据是符号的有序集合）[48, 49]。换句话说，算法描述了某种计算过程，通过该过程来解决计算问题。通常，算法用于解决某类问题，而不是某个特定问题 [16, 69]。术语“算法”源自中世纪数学家花拉子米的名字。

算法的概念属于数学的基本概念。许多研究者使用各种彼此不同的算法定义。然而，所有定义都表达或隐含了以下**算法性质** [48, 49]。

1.  *离散性*。算法必须将问题解决过程表示为一系列独立步骤的顺序执行。执行每个算法步骤需要一定时间，并且每个操作只能完全执行，不能部分执行。
2.  *步骤的初等性*。每个命令的执行方法应该是已知的且足够简单。
3.  *确定性*（源自拉丁语 *dētermināre*——确定）。算法操作的每个后续步骤都是唯一确定的。对于相同的源数据，结果应该是相同的。
4.  *定向性*。应该知道什么被视为算法操作的结果。
5.  *批量性*。必须能够将算法应用于某个预先固定集合中的所有源数据集合。

### 算法的正确性

考虑解决某个计算问题的算法 `A`。在计算机程序中应用此算法的可能性，需要证明对于所有输入数据都能正确解决问题，即我们应该进行**算法 `A` 正确性的证明**。为此，我们需要追踪算法操作导致的所有变量值的变化。从数学角度来看，我们讨论的是建立描述变量的某些谓词的真实值。

假设 `P` 是对算法 `A` 的输入数据为真的谓词，`Q` 是在 `A` 完成后取真值的谓词。引入的谓词分别称为**前置条件**和**后置条件**。

命题 `{P}A{Q}` 意味着：“如果算法 `A` 的操作从谓词 `P` 的真值开始，那么它将在 `Q` 的真值结束”。我们得出，算法 `A` 正确性的证明等价于 `{P}A{Q}` 真实性的证明。前置条件和后置条件与算法本身一起被称为**霍尔三元组**。霍尔三元组描述了计算机程序给定片段的执行如何改变计算状态 [59]。

*示例 1.14*

让我们证明交换两个变量值的算法的正确性。

*代码清单 1.1*

```
# 交换变量 a 和 b 的值
temp = a
a = b
b = temp
```

*证明*

假设变量 `a` 和 `b` 取以下值：`a = a0`，`b = b0`。

前置条件：`P = {a = a0, b = b0}`，后置条件：`Q = {a = b0, b = a0}`。

将变量 `a` 和 `b` 的值代入算法 `A` 的主体，将得到以下值：`temp = a0`，`a = b0`，`b = a0`。因此，谓词 `{P}A{Q}` 取真值，从而证明了算法 `swap(a, b)` 的正确性。`□`

## 1.3 算法效率的估计

算法分析的一个重要任务是估计算法在某类输入数据上执行的操作次数。这里，精确的初等操作次数并不重要，因为它取决于算法的软件实现、计算机架构和其他因素。因此，算法的性能指标是该值随输入数据量增长的增长率 [16, 51]。



为了分析算法效率，有必要估算计算机解决给定问题所需的运行时间以及所使用的内存容量。计算系统运行时间的估算通常通过计算计算过程中执行的基本操作次数来获得（此类操作称为**基本操作**）。假设每个基本操作都在严格规定的时间内执行，那么函数 `f(n)` 被定义为在输入数据规模为 `n` 时计算过程中的操作次数，称为**时间复杂度函数** [51]。

在算法分析中，我们估算**基本操作**的数量，并假设执行以下每种操作所需的时间是恒定的，且不依赖于 `n` [52]。

1.  二进制算术运算（`+`、`-`、`*`、`/`）和实数比较运算（`<`、`<=`、`>`、`>=`、`=`、`!=`）。
2.  逻辑运算（`and`、`or`）。
3.  分支操作。
4.  计算相对较小参数值的初等函数值。

在实现矩阵算法时，大多数情况下基本操作被视为两个实数的乘法运算。

让我们考虑函数 `f, g: N -> (0, ∞)`。假设 `g(n)` 描述了已知算法的时间复杂度。

如果函数 `f(n)` 的增长率不超过函数 `g(n)` 的增长率，则称函数 `f(n)` 属于类 `O(g(n))`（读作“`g` 的大 O”）。我们给出一个严格定义：如果对于所有参数值 `n`，从某个阈值 `n = n0` 开始，不等式 `f(n) <= c*g(n)` 对某个正数 `c` 成立，则 `f(n) = O(g(n))`：

```
O(g(n)) = {f(n) : ∃ c > 0, n0 ∈ N such that for all n >= n0, f(n) <= c*g(n) is valid}.
```
(1.30)

符号 `f(n) ∈ O(g(n))` 可以读作“函数 `g` **控制**函数 `f`”。

由于 `O(g(n))` 表示增长速度不快于函数 `g(n)` 的函数集合，因此为了表示一个函数属于该集合，使用符号 `f(n) ∈ O(g(n))`。另一种符号在文献中相当常见：`f(n) = O(g(n))`，其中等号按惯例理解，即表示属于该集合。类 `O(g(n))` 也被称为**“大 O 表示法”**。

### 示例 1.15

证明渐近估计 `3n³ ∈ O(n⁴)` 成立。

**证明**

根据定义 (1.30)，我们需要证明存在一个正常数 `c`，使得从某个数 `n0` 开始，不等式 `3n³ <= c*n⁴` 成立，或者 `(c*n - 3)*n³ >= 0`。

假设 `c = 3`，那么从 `n0 = 1` 开始，最后一个不等式成立。因此，`3n³ ∈ O(n⁴)`。`□`

**注意：** 符号 `O(f(t))` 不仅用于 `t -> ∞`，也可以推广到参数 `t` 趋于任意极限值 `t -> t0` 的情况。例如，表达式

```
f(t) = O(g(t)) at t -> t0
```
(1.31)

意味着在点 `t = t0` 处取函数 `f(t)` 和 `g(t)` 比值的极限：

```
lim_{t->t0} f(t)/g(t) = const >= 0.
```
(1.32)

## 1.4 Python 中的基本矩阵操作

在 Python 语言的程序中，矩阵以二维数组的形式表示 [62]。对于 Python 中的数组，使用一个特殊术语“*列表*”。列表是数字或其他可在计算系统内存中表示的对象的有序序列。因此，矩阵被指定为一个列表，其元素是相同长度的列表。特别是，矩阵

```
A = [[11, 13, 15, 17],
     [-9, -8, -7, -6],
     [-1, -2, 12, 14]]
```
(1.33)

在 Python 程序中将表示为 `A=[[11, 13, 15, 17], [-9, -8, -7, -6], [-1, -2, 12, 14]]`。如所见，为了形成一个列表，使用了以逗号分隔的元素枚举。为了访问矩阵元素，使用方括号，例如 `A[i, j]`。

请注意，Python 中数组的索引从零开始，而不是从一开始。例如，对于矩阵 (1.33)，我们有以下等式：

`A[0, 0] = 11`
`A[2, 1] = -2`

**注意：** 关于索引从零开始的约定也用于 C 和 Java 等编程语言 [39]。然而，在 Fortran 和 Pascal 语言中，索引默认从一开始 [12, 74]。

让我们展示用于从控制台输入矩阵元素并将矩阵输出到控制台的程序代码（参见清单 1.2）。

### 清单 1.2

```python
def read_matrix_from_console():
    n = int(input())  # Number of rows
    m = int(input())  # Number of columns
    A = []

    for i in range(n):
        row = input().split()
        for j in range(m):
            row[j] = int(row[j])
        A.append(row)
    return A


def print_matrix_to_console(A):
    for row in A:
        for elem in row:
            print(elem, end=' ')
        print()
```

函数 `read_matrix_from_console()` 和 `print_matrix_to_console()` 的调用示例：

```python
A = read_matrix_from_console()
print_matrix_to_console(A)
```

清单 1.3 中展示的以下函数执行矩阵的标准操作：加法、数乘和转置。

### 清单 1.3

```python
def matrix_add(A, B):
    if len(A) == len(B) and \
       len(A[0]) == len(B[0]):
        C = [[0 for j in range(len(A[0]))] \
             for i in range(len(A))]

        for i in range(len(A)):
            for j in range(len(A[0])):
                C[i][j] = A[i][j] + B[i][j]

        return C


def matrix_mult_by_scalar(A, alpha):
    C = [[0 for j in range(len(A[0]))] \
         for i in range(len(A))]

    for i in range(len(A)):
        for j in range(len(A[0])):
            C[i][j] = alpha * A[i][j]

    return C


def matrix_subtract(A, B):
    if len(A) == len(B) and \
       len(A[0]) == len(B[0]):
        C = [[0 for j in range(len(A[0]))] \
             for i in range(len(A))]

        for i in range(len(A)):
            for j in range(len(A[0])):
                C[i][j] = A[i][j] - B[i][j]

        return C


def matrix_transpose(A):
    C = [[0 for j in range(len(A))] \
         for i in range(len(A[0]))]

    for i in range(len(A)):
        for j in range(len(A[0])):
            C[j][i] = A[i][j]

    return C
```

清单 1.4 中展示了一个重要的函数，它根据公式 (1.16) 计算矩阵乘积。

### 清单 1.4



# 1.4 矩阵乘法

```python
def matrix_mult(A, B):
    C = [[0 for j in range(len(B[0]))] \
         for i in range(len(A))]

    for i in range(len(A)):
        for j in range(len(B[0])):
            s = 0

            for k in range(len(B)):
                s += A[i][k] * B[k][j]

            C[i][j] = s

    return C
```

## 1.4.1 NumPy 库

对于高性能计算，开源代码库 NumPy 被广泛使用 [46, 57]。在此包中，为了在内存中表示矩阵，引入了数据类型 `array`。此外，使用命令 `from numpy import *` 包含 NumPy 后，大量矩阵函数和过程变得可用。最重要的函数列于表 1.1。

**表 1.1 矩阵函数和 NumPy 过程**

| 名称 | 说明 |
| --- | --- |
| `dot(A, B)` | 矩阵 A 和 B 的乘积 |
| `trace(A)` | 矩阵的迹 |
| `linalg.inv(A)` | 矩阵的逆 |
| `linalg.det(A)` | 矩阵的行列式 |
| `linalg.matrix_power(A, n)` | 矩阵 A 的 n 次幂 |
| `linalg.eigvals(A)` | 计算矩阵的特征值 |
| `linalg.eig(A)` | 求解特征值和特征向量问题，该函数返回系统 `AX = λX` 的所有解 (`λ`, `X`) |
| `linalg.solve(A, B)` | 求解右侧向量为 B 的线性方程组 `AX = B` |

特别是，任意矩形矩阵的转置是使用方法 `.T` 执行的：

```python
A = array([[11, 13, 15, 17], [-9, -8, -7, -6], [-1, -2, 12, 14]])
A.T
```

控制台（更具体地说，是标准输出流）将发送：
![../images/480021_1_En_1_Chapter/480021_1_En_1_Figa_HTML.png](img/480021_1_En_1_Figa_HTML.png)

# 1.5 图论中的矩阵算法

作为矩阵算法操作的一个例子，让我们考虑图论中一个重要的算法——Warshall^(⁶) 算法 [1, 61]，它用于计算指定有向图 `D(V, E)` 的可达性矩阵。

首先，我们将回顾图论的基本概念。在下文中，乘法运算符“⋅”和“×”将被视为等价。在某些情况下，当清楚我们正在处理乘法时，它们可以被省略。

**图**是一对 `G = (V, E)`，其中 `V` 是顶点集，而 `E` 是连接某些顶点对的边集 [22, 31, 55, 73]。在**有向图**中，边是顶点的*有序*对，即哪个顶点是边的起点，哪个是终点，这一点很重要。有向图也被称为**有向图**。

将图顶点显示为点，边显示为线段或弧的绘图称为**图示**。

图的两个顶点 `u` 和 `v` 是**相邻的**，如果它们由边 `r = uv` 连接。在这种情况下，顶点 `u` 和 `v` 被称为边 `r` 的**端点**。如果顶点 `v` 是边 `r` 的端点，则 `v` 和 `r` 被认为是**关联的**（来自拉丁语 *incēdere*——分配）。

任何集合（例如 `V`）的元素数量（**基数**）表示为 `|V|`。

**邻接矩阵** `M` 是图 `G(V, E)` 的顶点集上关系的二进制矩阵，由其边指定。邻接矩阵的大小为 `|V| × |V|`，其元素根据以下规则确定：
![ $$\displaystyle \begin{aligned} M(i,j)= \begin{cases} 1, & \text{if edge } ij\in E, \\ 0, & \text{if edge } ij\notin E. \end{cases} \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ34.png) (1.34)

图 `G` 中长度为 `k` 的**路径**是顶点序列 `v[0], v[1], …, v[k]`，使得对于所有 `i = 1, …, k`，顶点 `v[i-1]` 和 `v[i]` 是相邻的。也考虑形式为 `v[i], v[i]` 的**平凡**路径。对于无向图，路径也称为**路线**。

路径的**长度**是其中的边数，考虑迭代。

**示例 1.16**
考虑一个有向图 `D(V, E)`，其顶点集 `V` 和边集 `E` 指定如下：
![ $$\displaystyle \begin{aligned} V=\{a,b,c,d,e\},\quad E=\{ab,ae,bc,bd,dc,de,ec\}. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equd.png)
图 `D(V, E)` 如图 1.3 所示。
![../images/480021_1_En_1_Chapter/480021_1_En_1_Fig3_HTML.png](img/480021_1_En_1_Fig3_HTML.png)

**图 1.3** 示例 1.3 的有向图 `D(V, E)`

有向图 `D` 的邻接矩阵 `M` 的形式为：
![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ35_HTML.png](img/480021_1_En_1_Equ35_HTML.png) (1.35)

有向图 `D(V, E)` 的**可达性矩阵** `M*` 是通过传递关系 `E` 的逻辑闭包矩阵。可达性矩阵存储有关有向图顶点之间存在路径的信息：在第 `i` 行和第 `j` 列的交点处为 1，当且仅当存在从顶点 `v[i]` 到 `v[j]` 的路径。`M*` 可以使用逻辑运算 **or** 通过公式计算 [29]
![ $$\displaystyle \begin{aligned} M^* = M\,\mathbf{ or }\,M²\,\mathbf{ or }\,\dots\mathbf{ or }\,M^n,{} \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ36.png) (1.36)
其中 `n` 是有向图的顶点数，即 `n = |V|`。注意，通过公式 (1.36) 确定矩阵 `M*` 的元素涉及大量的计算，这就是为什么对于具有大量顶点的有向图，使用 **Warshall 算法**，也称为 **Roy^(⁷)–Warshall 算法** [61]。

Warshall 算法基于形成一系列辅助二进制矩阵 `W^((0)), W^((1)), …, W^((n))`，其中 `n = |V|`。第一个矩阵设置为等于有向图的邻接矩阵 `M`。元素 `W^((k))_{ij}`，其中 `1 ≤ i, j, k ≤ n`，根据以下规则计算：`W^((k))_{ij} = 1`，如果存在连接顶点 `v[i]` 和 `v[j]` 的路径，使得所有内部顶点属于集合 `V[k] = {v[1], v[2], …, v[k]}`，否则 `W^((k))_{ij} = 0`。注意，路径 `P = v[i], …, v[l], …, v[j]` 的内部顶点是任何属于 `P` 的顶点 `v[l]`，`1 ≤ l ≤ n`，除了第一个 `v[i]` 和最后一个 `v[j]`。最终矩阵 `W^((n))` 等于 `W^((n)) = M*`，因为 `M*_{ij} = 1` 当且仅当存在路径 `v[i], …, v[j]`，其所有内部顶点都包含在 `V = {v[1], v[2], …, v[n]}` 中。



关键点在于，矩阵 `W^((k))` 可以从 `W^((k-1))` 按如下方式获得。路径 `v[i], …, v[j]`（其内部顶点仅来自集合 `V[k]`）存在，当且仅当满足以下条件之一：

1.  存在一条路径 `v[i], …, v[j]`，其内部顶点仅来自 `V[k-1] = {v[1], v[2], …, v[k-1]}`；
2.  存在路径 `v[1], …, v[k]` 和 `v[k], …, v[j]`，它们的内部顶点也仅来自 `V[k-1]`。

我们得到两种情况：要么 `W^{(k-1)}_{ij}=1`（如果 `v[k]` 被包含在当前阶段允许的顶点集中），要么 `W^{(k-1)}_{ik}=1` 且 `W^{(k-1)}_{kj}=1`。因此，使用逻辑运算 `or`（析取）和 `and`（合取），我们可以写成：
```
W^{(k)}_{ij} = W^{(0)}_{ij} or (W^{(k-1)}_{ik} and W^{(k-1)}_{kj}).
```
(1.37)

下面展示一个相应的算法，用于根据给定的 `n × n`（其中 `n > 1`）邻接矩阵 `M` 构造 `M^*`。中间矩阵 `W^((k))`（其中 `0 ≤ k ≤ n-1`）不一定需要在算法运行结束前一直存储在内存中，因此，在建议的实现中，元素 `W^((k-1))` 被后续矩阵 `W^((k))` 的元素所替换。

*代码清单 1.5*
```python
def Warshall_algorithm(M):
    n = len(M)
    W = [[0 for j in range(n)] \
         for i in range(n)]
    for i in range(n):
        for j in range(n):
            W[i][j] = M[i][j]
    for k in range(n):
        for i in range(n):
            for j in range(n):
                W[i][j] = W[i][j] or \
                           (W[i][k] and W[k][j])
    return W
```

算法 `WarshallAlgo` 的正确性可以通过数学归纳法证明（参见下文第 53 页对该方法的描述）[61]。寻找 `M^*` 的问题的解也在习题 **1.39** 和 [61] 中进行了研究。

**示例 1.17**
给定一个有向图 `D`（图 1.4）。使用 Warshall 算法构造可达性矩阵 `M^*`。
![../images/480021_1_En_1_Chapter/480021_1_En_1_Fig4_HTML.png](img/480021_1_En_1_Fig4_HTML.png)
图 1.4
有向图 `D`

**解**
矩阵 `W^((0))` 与有向图的邻接矩阵一致，其形式为
![../images/480021_1_En_1_Chapter/480021_1_En_1_Eque_HTML.png](img/480021_1_En_1_Eque_HTML.png)
计算 `W^((1))`。如果 `W^{(0)}_{ij}=1`，则相应的元素 `W^{(1)}_{ij}` 也等于 1：`W^{(1)}_{ij}=1`。如果 `W^{(0)}_{ij}=0`，则应关注第一行和第一列中与第 `j` 列和第 `i` 行相交处的元素：如果 `W^{(0)}_{1j}=W^{(0)}_{i1}=1`，则 `W^{(1)}_{ij}=1`。条件 `W^{(0)}_{1j}=W^{(0)}_{i1}=1` 对于两对（`i`, `j`）成立，即 `i = j = 2` 和 `i = 4, j = 2`。于是，`W^{(1)}_{22}=W^{(1)}_{42}=1`，而 `W^((1))` 的所有其余元素与矩阵 `W^((0))` 的相应元素一致。为了说明，在矩阵表示中，我们将在此步骤中值发生变化的元素 `W^((1))` 用粗体和下划线标出：
![../images/480021_1_En_1_Chapter/480021_1_En_1_Equf_HTML.png](img/480021_1_En_1_Equf_HTML.png)
然后我们计算 `W^((2))`。考虑矩阵 `W^((1))` 的第二行和第二列。那些与第二列中 `W^{(1)}_{i2}=1` 的元素处于同一行，并且与第二行中 `W^{(1)}_{2j}=1` 的元素处于同一列的 `W^((1))` 元素，将在 `W^((1))` 中将其值更改为 1。这样的元素是 `W^{(1)}_{11}` 和 `W^{(1)}_{13}`。`W^((2))` 的其余元素与矩阵 `W^((1))` 的相应元素一致。
![../images/480021_1_En_1_Chapter/480021_1_En_1_Equg_HTML.png](img/480021_1_En_1_Equg_HTML.png)
在下一步中，顶点 `c` 被添加到顶点集中。这不会导致出现新的值为 1 的元素。
![../images/480021_1_En_1_Chapter/480021_1_En_1_Equh_HTML.png](img/480021_1_En_1_Equh_HTML.png)
在最后一步，我们得到 `W^((4)) = W^((3))`，有向图 `D` 的可达性矩阵将具有以下形式
![../images/480021_1_En_1_Chapter/480021_1_En_1_Equi_HTML.png](img/480021_1_En_1_Equi_HTML.png)
`□`

## 复习题

1.  定义对角矩阵、上三角矩阵、下三角矩阵、对称矩阵和二元矩阵。
2.  矩阵转置运算如何执行？
3.  克罗内克δ函数如何确定？
4.  什么矩阵称为对称矩阵？反对称矩阵？
5.  阐述大小为 `m × n` 和 `n × p` 的两个矩阵乘积的定义。
6.  矩阵 `A` 和 `B` 的交换子是什么？
7.  定义方阵的迹。
8.  什么是算法？
9.  列举算法的性质。
10. 如何估计算法效率？
11. 解释符号 `O(f(n))` 的含义。
12. 描述矩阵在 Python 中的表示。
13. 列举 NumPy 库的基本矩阵函数和过程。
14. 图在计算机内存中如何表示？
15. Warshall 算法用于解决什么问题？

## 习题

1.  **1.1.** 计算 `3*A + 2*B`，其中
    ```
    A = [[2, 1, -1], [0, 1, 4]], B = [[-2, 1, 0], [-3, 2, 2]]
    ```
2.  **1.2.** 计算 `AB`，其中
    ```
    A = [[1, -1, 0], [2, 3, 4]], B = [[1, 1], [2, -1], [3, 0]]
    ```
    求 `B^T A^T` 和 `(A B)^T`。
3.  **1.3.** 设矩阵 `A = (a_{ij})` 的大小为 `n_1 × n_2`，矩阵 `B = (b_{ij})` 的大小为 `n_2 × n_1`。证明以下等式成立：
    ```
    (AB)^T = B^T A^T
    ```
    (1.38)



即两个矩阵的转置乘积等于转置矩阵以相反顺序相乘的乘积。

## 1.4.

写出大小为 3 × 3 的矩阵，其元素由以下公式确定：

1.  (1)

    `a[ij]` = (-1)^(i+j-1);

2.  (2)

    ![ $$b_{ij} = \dfrac {i+j+|i-j|}{2}$$ ](img/480021_1_En_1_Chapter_TeX_IEq70.png);

3.  (3)

    `c[ij]` = (i - 2)² + (j - 2)²;

4.  (4)

    ![ $$d_{ij} = \sin {}(|i-j|)$$ ](img/480021_1_En_1_Chapter_TeX_IEq71.png).

计算每个矩阵所有元素的和 `S`。

## 1.5.

设 `A` = (`a[ij]`) 是一个阶为 ![ $$n\geqslant 3$$ ](img/480021_1_En_1_Chapter_TeX_IEq72.png) 的方阵。使用求和符号 ![ $$\sum $$ ](img/480021_1_En_1_Chapter_TeX_IEq73.png)，写出以下值：

1.  (1)

    第三行元素的和；

2.  (2)

    第二列元素的和；

3.  (3)

    对角线元素的平方和；

4.  (4)

    位于副对角线上的元素之和的模。

## 1.6.

如何使用求和符号写出方阵中位于主对角线上方的元素之和？对于位于主对角线下方的元素，又该如何表示？

## 1.7.

一名在化学实验室进行实验的学生不小心将试剂洒在了一页代数笔记上，笔记上写着一个反对称矩阵。结果，它的一些元素无法辨认。如果我们用符号“?”表示这些元素，记法将如下所示：

![ $$\displaystyle \begin{aligned} \begin{bmatrix} 0 &amp; 1 &amp; -1 &amp; ? \\ ? &amp; 0 &amp; 2 &amp; 2 \\ ? &amp; ? &amp; ? &amp; ? \\ 7 &amp; ? &amp; 0 &amp; ? \\ \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equj.png)

恢复未知元素并写出原始矩阵。

## 1.8.

确定 `n` 行 `n` 列的二元矩阵的数量，这些矩阵相对于主对角线是

1.  (1)

    对称的，以及

2.  (2)

    反对称的。

## 1.9.

计算

![ $$\displaystyle \begin{aligned} \mbox{a)} \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 1 &amp; 1 &amp; 2\\ 2 &amp; 2 &amp; 3\\ 3 &amp; 3 &amp; 4 \end{bmatrix} \begin{bmatrix} -1 &amp; -1\\ 2 &amp; 2\\ 1 &amp; 1\\ \end{bmatrix} \begin{bmatrix} 4\\ 1 \end{bmatrix};\quad \mbox{b)} \begin{bmatrix} 1 &amp; -2\\ 3 &amp; -4 \end{bmatrix}³\. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equk.png)

## 1.10.

考虑二元矩阵

![ $$\displaystyle \begin{aligned} Q_1= \begin{bmatrix} 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 1 \end{bmatrix},\quad Q_2= \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equl.png)

计算 `Q[1]Q[2]`、`Q[2]Q[1]`、![ $$Q_1²$$ ](img/480021_1_En_1_Chapter_TeX_IEq74.png) 和 ![ $$Q_2²$$ ](img/480021_1_En_1_Chapter_TeX_IEq75.png)。

## 1.11.

对于什么样的二阶矩阵 `D`，其平方 `D`² 等于零矩阵？

## 1.12.

给定矩阵 `L` = [-2, -1, 0, 1, 2]，`M` = [0, 2, 4, 6, 8]。计算 `LM^(T)` 和 `M^(T)L` 的乘积。

## 1.13.

矩阵 `G` = (`g[ij]`) 的元素根据以下规则确定：

![ $$\displaystyle \begin{aligned} g_{ij}= \begin{cases} 1, \text{ if }i\geqslant j,\\ 0, \text{ if }i &lt; j. \end{cases} \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equm.png)

矩阵 `G`² 的元素等于什么？

## 1.14.

在一次线性代数考试中，一名学生说两个非零矩阵的乘积必然得到一个非零矩阵。这名学生说得对吗？

## ∗1.15.

让我们用 `x[i]` 表示某工厂从年初开始生产的处理器数量。特别地，该工厂第一个月的运营由向量 `X` = [`x[1]`，`x[2]`，…，`x[31]`]^(T) 描述。确定矩阵 `D`，它应该作用于 `X`，以获得向量 `Y` = [`x[2]` - `x[1]`，`x[3]` - `x[2]`，…，`x[n]` - `x[n-1]`]^(T)：`Y` = `D` ⋅ `X`。向量 `Y` 反映了工厂每日产能的增长。

## 1.16.

计算函数矩阵 `A(ψ)B(θ)A(φ)` 的乘积，如果

![ $$\displaystyle \begin{aligned} A(\varphi) = \begin{bmatrix} \cos\varphi &amp; \sin\varphi &amp; 0\\ -\sin\varphi &amp; \cos\varphi &amp; 0\\ 0 &amp; 0 &amp; 1 \end{bmatrix},\quad B(\theta)= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; \cos\theta &amp; \sin\theta \\ 0 &amp; -\sin\theta &amp; \cos\theta \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equn.png)

## 1.17.

计算对易子 [`A`, `B`]，如果

![ $$A=\begin {bmatrix}7 &amp; 5 &amp; 3\\ 1 &amp; 3 &amp; 2\\ 2 &amp; 2 &amp; 7\end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq76.png)，![ $$B=\begin {bmatrix}6 &amp; 2 &amp; 3\\ 5 &amp; 2 &amp; 1\\ 1 &amp; 1 &amp; 6\end {bmatrix}.$$ ](img/480021_1_En_1_Chapter_TeX_IEq77.png)

## 1.18.

计算对易子 [`A`, `B`]，如果 `A` 是任意矩阵，`B` = `I` 是与 `A` 同阶的单位矩阵。

## 1.19.

考虑矩阵

![ $$\displaystyle \begin{aligned} P_1= \begin{bmatrix} 0 &amp; -1 &amp; 0\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 \end{bmatrix},\quad P_2= \begin{bmatrix} 0 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; -1\\ 0 &amp; 1 &amp; 0 \end{bmatrix},\quad P_3= \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0\\ -1 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equ39.png) (1.39)

计算对易子 [`P[1]`, `P[2]`]、[`P[2]`, `P[3]`] 和 [`P[3]`, `P[1]`]。

## 1.20.

对于任意同尺寸的方阵 `A`、`B` 和 `C`，等式 [`A` + `B`, `C`] = [`A`, `C`] + [`B`, `C`] 是否成立？

## 1.21.

证明对于任意同尺寸的矩阵 `A`、`B` 和 `C`，以下恒等式成立：

![ $$\displaystyle \begin{aligned}{}[AB,C]\equiv A[B,C]+[A,C]B.{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ40.png) (1.40)

## 1.22.

对于任意同尺寸的方阵 `A`、`B` 和 `C`，等式 [`A`, [`B`, `C`]] = [[`A`, `B`], `C`] 是否成立？

## 1.23.

给定同阶的方阵 `A` 和 `B`。在什么情况下等式 (`A` + `B`)² = `A`² + 2`AB` + `B`² 成立？

## 1.24.

如果 [`A`, `B`] = `O` 且 [`A`, `C`] = `O`，那么矩阵 `B` 和 `C` 是否可交换？

## 1.25.

假设矩阵 `A`、`B` 和 `C` 的尺寸分别为 `n[1]` × `n[2]`、`n[2]` × `n[3]` 和 `n[3]` × `n[4]`。为了计算乘积 `ABC`，乘法运算可以以两种方式执行：(`A` ⋅ `B`) ⋅ `C` 或 `A` ⋅ (`B` ⋅ `C`)。在变量 `n[1]`、`n[2]`、`n[3]` 和 `n[4]` 之间满足什么关系时，使用第一种方法——即 (`A` ⋅ `B`) ⋅ `C`——比第二种方法需要更少的实数乘法运算？

## 1.26.

证明不使用辅助变量交换两个变量值的算法的正确性。

*代码清单 1.6*

```
# 不使用辅助变量交换变量 a 和 b 的值
a = a + b
b = a - b
a = a - b
```

## 1.27.

证明方阵加法算法的正确性。

*代码清单 1.7*

```
# 矩阵 A 和 B 的加法
```




## 2 `matrix_add(A, B)`

```python
def matrix_add(A, B):
    if len(A) == len(B) and \
       len(A[0]) == len(B[0]):
        C = [[0 for j in range(len(A[0]))] \
             for i in range(len(A))]

        for i in range(len(A)):
            for j in range(len(A[0])):
                C[i][j] = A[i][j] + B[i][j]

        return C
```

## 28. 1.28.

证明方阵乘法算法的正确性。

*代码清单 1.8*

```python
# 矩阵 A 和 B 的乘法
def matrix_mult(A, B):
    C = [[0 for j in range(len(B[0]))] \
         for i in range(len(A))]

    for i in range(len(A)):
        for j in range(len(B[0])):
            s = 0

            for k in range(len(B)):
                s += A[i][k] * B[k][j]

            C[i][j] = s

    return C
```

## 29. 1.29.

证明优化矩阵乘法算法的正确性。

*代码清单 1.9*

```python
# 优化的矩阵 a 和 b 乘法
def matrix_mult2(A, B):
    n = len(A)

    C = [[0 for i in range(n)] \
         for j in range(n)]

    D = [0 for i in range(n)]

    for i in range(n):
        for j in range(n):
            s = 0

            for k in range(n):
                D[k] = B[k][j]

            for k in range(n):
                s += A[i][k] * D[k]

            C[i][j] = s

    return C
```

**注意**

所考虑的矩阵乘法选项经过优化，预先将列 `b(k, j)` 的元素选择到中间数组 `d` 中，该数组可以完全放入快速缓存内存中。

## 30. 1.30.

确定算法 `matrix_add` 对大小为 `N × N` 的矩阵执行的加法操作次数。

## 31. 1.31.

确定算法 `matrix_mult` 对大小为 `N × N` 的矩阵执行的加法和乘法操作次数。

## 32. 1.32.

提出一种减少算法 `matrix_mult` 执行的加法操作次数的方法。

## 33. 1.33.

设 `A[1]`、`A[2]` 和 `A[3]` 分别是大小为 `50 × 25`、`25 × 30` 和 `30 × 10` 的数值矩阵。确定使用标准算法 `matrix_mult`（其针对方阵的实现在问题 **1.28** 中给出）计算乘积 `A[1]A[2]A[3]` 所需的最小乘法操作次数。

## 34. 1.34.

设 `A[1]`、`A[2]`、`A[3]` 和 `A[4]` 分别是大小为 `25 × 10`、`10 × 50`、`50 × 5` 和 `5 × 30` 的数值矩阵。确定使用标准算法 `matrix_mult` 计算乘积 `A[1]A[2]A[3]A[4]` 所需的最小乘法操作次数。

## 35. 1.35.

设 `A[1]`、`A[2]`、`A[3]` 和 `A[4]` 分别是大小为 `100 × 20`、`20 × 15`、`15 × 50` 和 `50 × 100` 的数值矩阵。确定使用标准算法 `matrix_mult` 计算乘积 `A[1]A[2]A[3]A[4]` 所需的最小乘法操作次数。

## 36. ∗1.36.

证明计算矩阵乘积 `A[1]A[2]…A[m+1]`（其中 `m ≥ 1`）的方法数，或者换句话说，在此乘积中放置括号的方法数（其中 `A[1]`、`A[2]`、…、`A[m+1]` 分别是大小为 `n[1] × n[2]`、`n[2] × n[3]`、…、`n[m+1] × n[m+2]` 的数值矩阵）等于 **Catalan** 数 `C_m`，由公式 (1.41) 确定：

$$
\mathcal{C}_m = \dfrac{1}{m+1}C(2m, m) \quad \text{for all } m \geqslant 1
$$

其中 `C(2m, m)` 是二项式系数。

## 37. 1.37.

估算 Warshall 算法用于获取有向图 `G` 的可达性矩阵 `W` 所执行的操作次数。

## 38. 1.38.

使用 Warshall 算法计算图 1.5 所示有向图 `D` 的可达性矩阵。

![图 1.5](img/480021_1_En_1_Fig5_HTML.png)

图 1.5

## 39. 1.39.

修改 Warshall 算法的一种方法是将二进制矩阵的行表示为位串。在这种情况下，对于 `1 ≤ i ≤ N`，计算矩阵 `W^(k)` 的元素时使用按位 **or** 操作。求该 Warshall 算法实现在位串中执行的操作数。

## 40. 1.40.

写出由以下算法表示的函数 `f(n)` 的解析表达式：

*代码清单 1.10*

```python
def f(n: int):
    temp = 0

    for i in range(1, n + 1):
        for j in range(1, n + 1):
            for k in range(j, n + 1):
                temp += 1

    return temp
```

## 41. ∗1.41.

写出由以下算法表示的函数 `g(n)` 的解析表达式：

*代码清单 1.11*

```python
def g(n: int):
    temp = 0

    for i in range(1, n + 1):
        for j in range(n, i - 1, -1):
            for k in range(1, j + 1):
                temp += 1

    return temp
```

## 42. ∗1.42.

写出由以下算法表示的函数 `h(n)` 的解析表达式：

*代码清单 1.12*

```python
def h(n: int):
    temp = 0

    for i in range(1, n + 1):
        for j in range(1, i + 1):
            for k in range(1, j + 1):
                for l in range(1, k + 1):
                    temp += 1

    return temp
```

## 43. 1.43.

计算矩阵 `A = (a[ij])`（其中 `1 ≤ i, j ≤ n`）的迹，其元素由以下公式指定：

1.  (1) `a[ij] = i + j`;
2.  (2) `a[ij] = i − j`;
3.  (3) `a[ij] = ln(i² + j²)`;
4.  (4) `a[ij] = max(i, n − j)`;
5.  (5) `a[ij] = min(1/i, 1/j)`;
6.  (6) `a[ij] = sin(π(i + 2j))`;
7.  (7) `a[ij] = n/2 − (i + j)`;
8.  (8) `a[ij] = i + 1/j`.

## 44. 1.44.

证明方阵乘积的迹不依赖于乘数的顺序：`tr(AB) = tr(BA)`。

## 答案与解答

### 1. 1.1

*解答.*

我们计算和中的加数：`3A = [[6, 3, -3], [0, 3, 12]]`，`2B = [[-4, 2, 0], [-6, 4, 4]]`。

我们执行矩阵加法运算：`3A + 2B = [[2, 5, -3], [-6, 7, 16]]`。

### 1. 1.2

*解答.*




我们将依据第 7 页的公式（1.16）来计算乘积 `AB`：

![ $$\displaystyle \begin{aligned} A \cdot B &amp;= \begin{bmatrix} 1 &amp; -1 &amp; 0\\ 2 &amp; 3 &amp; 4 \end{bmatrix} \begin{bmatrix} 1 &amp; 1\\ 2 &amp; -1\\ 3 &amp; 0 \end{bmatrix} \\ &amp;=\begin{bmatrix} 1 \cdot 1 + (-1) \cdot 2 + 0 \cdot 3 &amp; 1 \cdot 1 + (-1) \cdot (-1) + 0 \cdot 0\\ 2 \cdot 1 + 3 \cdot 2 + 4 \cdot 3 &amp; 2 \cdot 1 + 3 \cdot (-1) + 4 \cdot 0 \end{bmatrix}= \begin{bmatrix} -1 &amp; 2\\ 20 &amp; -1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equo.png)

我们执行矩阵转置运算：

`A` ^(`T`) =  [ 1 2−1 3 0 4 ], `B` ^(`T`) =  [ 1 2 3 1 −1 0 ];

![ $$\displaystyle \begin{aligned} B^T \cdot A^T&amp;= \begin{bmatrix} 1 \cdot 1 + 2 \cdot (-1) + 3 \cdot 0 &amp; 1 \cdot 2 + 2 \cdot 3 + 3 \cdot 4\\ 1 \cdot 1 + (-1) \cdot (-1) + 0 \cdot 0 &amp; 1 \cdot 2 + (-1) \cdot 3 + 0 \cdot 4\\ \end{bmatrix}\\ &amp;=\begin{bmatrix} -1 &amp; 20 \\ 2 &amp; -1 \\ \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equp.png)

![ $$(A \cdot B)^T= \begin {bmatrix} -1 &amp; 20\\ 2 &amp; -1 \end {bmatrix}.$$ ](img/480021_1_En_1_Chapter_TeX_IEq91.png)

请注意，对于任何乘积 `AB` 有定义的矩阵 `A` 和 `B`，等式 (`AB`)^(`T`) = `B` ^(`T`) `A` ^(`T`) 都成立。

## 1.3

*证明。*

根据矩阵转置的定义和公式（1.16），等式（1.38）的左边由以下元素组成：

![ $$\displaystyle \begin{aligned} \big ((AB)^T\big )_{ij} = (AB)_{ji} = \sum _{k=1}^{n_1} a_{jk}b_{ki}, \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equq.png)

其中 ![ $$1\leqslant i\leqslant n_3$$ ](img/480021_1_En_1_Chapter_TeX_IEq92.png), ![ $$1\leqslant j\leqslant n_1$$ ](img/480021_1_En_1_Chapter_TeX_IEq93.png)。

接下来，我们将等式（1.38）右边的元素表示为

![ $$\displaystyle \begin{aligned} (B^T A^T)_{ij} = \sum _{k=1}^{n_2} (B^T)_{ik}(A^T)_{kj} = \sum _{k=1}^{n_2} b_{ki}a_{jk} = \sum _{k=1}^{n_2} a_{jk}b_{ki}, \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equr.png)

其中 ![ $$1\leqslant i\leqslant n_3$$ ](img/480021_1_En_1_Chapter_TeX_IEq94.png), ![ $$1\leqslant j\leqslant n_1$$ ](img/480021_1_En_1_Chapter_TeX_IEq95.png)。

由此证明，对于所有可能的 `i` 和 `j` 值，矩阵 (`AB`)^(`T`) 和 `B` ^(`T`) `A` ^(`T`) 的元素都相同。根据第 4 页矩阵相等的定义，我们得到

![ $$\displaystyle \begin{aligned} (AB)^T = B^T A^T. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equs.png)

## 1.4

*解答。*

通过指定公式计算矩阵元素，我们得到

1.  (1)

    ![ $$\begin {bmatrix} -1 &amp; 1 &amp; -1\\ 1 &amp; -1 &amp; 1\\ -1 &amp; 1 &amp; -1 \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq96.png)，所有元素之和 `S` = −1；

2.  (2)

    [ 123 2 2 3 3 33 ]，`S` = 22；

3.  (3)

    [ 212 1 0 1 2 12 ]，`S` = 12；

4.  (4)

    ![ $$\begin {bmatrix} 0 &amp; \sin 1 &amp; \sin 2 \\ \sin 1 &amp; 0 &amp; \sin 1 \\ \sin 2 &amp; \sin 1 &amp; 0 \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq97.png)，![ $$S = 4\sin 1 + 2\sin 2$$ ](img/480021_1_En_1_Chapter_TeX_IEq98.png)。

## 1.5

*解答。*

1.  (1)

    对于第三行的元素，我们有 `i` = 3，`j` = 1, 2, …, `n`。因此，第三行元素之和表示为 ![ $$\sum \limits _{j=1}^n a_{3j}$$ ](img/480021_1_En_1_Chapter_TeX_IEq99.png)。

2.  (2)

    第二列的元素可以写成 `a` [`i`2]，其中 `i` = 1, 2, …, `n`。那么，它们的和等于 ![ $$\sum \limits _{i=1}^n a_{i2}$$ ](img/480021_1_En_1_Chapter_TeX_IEq100.png)。

3.  (3)

    对于对角线元素，索引 `i` 和 `j` 相同：`a` [`ii`]。这些元素的平方和为 ![ $$\sum \limits _{i=1}^n a_{ii}²$$ ](img/480021_1_En_1_Chapter_TeX_IEq101.png)。

4.  (4)

    副对角线由索引之和比矩阵阶数大一的元素组成：`i` + `j` = `n` + 1。因此，`j` = (`n` + 1) − `i`，这些元素之和的模也等于 ![ $$\mathrm {abs}\left (\sum \limits _{i=1}^n a_{i(n+1-i)}\right )$$ ](img/480021_1_En_1_Chapter_TeX_IEq102.png)。

## 1.6

*解答。*

让我们写出位于主对角线上方的方阵元素之和。随着行号增加，主对角线上方各行中需要求和的元素数量减少一个。因此，第 `i` 行的求和从 `i` + 1 开始，那么一行的和将是 ![ $$\sum \limits _{j=i+1}^n a_{ij}$$ ](img/480021_1_En_1_Chapter_TeX_IEq103.png)。对所有行执行求和操作，我们得到 ![ $$\sum \limits _{i=1}^n\sum \limits _{j=i+1}^n a_{ij}$$ ](img/480021_1_En_1_Chapter_TeX_IEq104.png)。

现在让我们写出位于主对角线下方的元素之和。随着行号增加，主对角线下方需要求和的元素数量增加一个。那么，求和的上限应等于 `i` − 1，一行的和计算为 ![ $$\sum \limits _{j=1}^{i-1} a_{ij}$$ ](img/480021_1_En_1_Chapter_TeX_IEq105.png)。对于位于主对角线下方的元素之和，我们得到 ![ $$\sum \limits _{i=1}^n\sum \limits _{j=1}^{i-1} a_{ij}$$ ](img/480021_1_En_1_Chapter_TeX_IEq106.png)。

## 1.7

*解答。*

根据反对称矩阵的定义，`A` ^(`T`) = −`A`，那么

![ $$\displaystyle \begin{aligned} A^T= \begin{bmatrix} 0 &amp; a_{21} &amp; a_{31} &amp; 7 \\ 1 &amp; 0 &amp; a_{32} &amp; a_{42} \\ -1 &amp; 2 &amp; a_{33} &amp; 0 \\ a_{14} &amp; 2 &amp; a_{34} &amp; a_{44} \\ \end{bmatrix},\quad -A= \begin{bmatrix} 0 &amp; -1 &amp; 1 &amp; -a_{14} \\ -a_{21} &amp; 0 &amp; -2 &amp; -2 \\ -a_{31} &amp; -a_{32} &amp; -a_{33} &amp; -a_{34} \\ -7 &amp; -a_{42} &amp; 0 &amp; -a_{44} \\ \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equt.png)

令对应的矩阵元素相等，我们得到

![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 0 &amp; 1 &amp; -1 &amp; -7 \\ -1 &amp; 0 &amp; 2 &amp; 2 \\ 1 &amp; -2 &amp; 0 &amp; 0 \\ 7 &amp; -2 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equu.png)

## 1.8

*解答。*

首先我们应当注意，矩阵主对角线上的元素数量为 `n`，而位于其上方的元素数量为 `n`(`n` − 1)∕2。

1.  (1)

    对称矩阵中位于主对角线下方的元素由矩阵的上三角部分唯一确定；这可以通过 2^(`n`(`n`−1)∕2) 种方法完成。选择对角线元素有 2^(`n`) 种方法。我们得出，`n` 行 `n` 列的对称矩阵的数量等于 2^(`n`(`n`−1)∕2) ⋅ 2^(`n`) = 2^(`n`(`n`+1)∕2)。

2.  (2)



反对称矩阵的主对角线元素全为零。要确定这样一个矩阵，只需指定主对角线上方的元素；这可以通过`2^(n(n-1)/2)`种方法完成。因此，总共有`2^(n(n-1)/2)`个大小为`n × n`的反对称矩阵。

## 1.9

*解答。*

![ $$\displaystyle \begin{aligned} \mbox{a)} \begin{bmatrix} 0 & 0 & 1\\ 1 & 1 & 2\\ 2 & 2 & 3\\ 3 & 3 & 4 \end{bmatrix} \begin{bmatrix} -1 & -1\\ 2 & 2\\ 1 & 1\\ \end{bmatrix} \begin{bmatrix} 4\\ 1 \end{bmatrix}= \begin{bmatrix} 1 & 1\\ 3 & 3\\ 5 & 5\\ 7 & 7\\ \end{bmatrix} \begin{bmatrix} 4\\ 1 \end{bmatrix}= \begin{bmatrix} 5 \\ 15\\ 25\\ 35 \end{bmatrix}; \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equv.png)

![ $$\displaystyle \begin{aligned} \mbox{b)} \begin{bmatrix} 1 & -2\\ 3 & -4 \end{bmatrix}³&= \begin{bmatrix} 1 & -2\\ 3 & -4 \end{bmatrix} \begin{bmatrix} 1 & -2\\ 3 & -4 \end{bmatrix} \begin{bmatrix} 1 & -2\\ 3 & -4 \end{bmatrix}= \begin{bmatrix} -5 & 6\\ -9 & 10 \end{bmatrix} \begin{bmatrix} 1 & -2\\ 3 & -4 \end{bmatrix}{}\\{}&= \begin{bmatrix} 13 & -14\\ 21 & -22 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equw.png)

## 1.10

*解答。*

![ $$Q_1Q_2= \begin {bmatrix} 0 & 1 & 0\\ 1 & 0 & 0\\ 0 & 0 & 1 \end {bmatrix} \begin {bmatrix} 0 & 0 & 1\\ 0 & 1 & 0\\ 1 & 0 & 0 \end {bmatrix}= \begin {bmatrix} 0 & 1 & 0\\ 0 & 0 & 1\\ 1 & 0 & 0 \end {bmatrix} $$ ](img/480021_1_En_1_Chapter_TeX_IEq107.png);

![ $$Q_2Q_1= \begin {bmatrix} 0 & 0 & 1\\ 0 & 1 & 0\\ 1 & 0 & 0 \end {bmatrix} \begin {bmatrix} 0 & 1 & 0\\ 1 & 0 & 0\\ 0 & 0 & 1 \end {bmatrix}= \begin {bmatrix} 0 & 0 & 1\\ 1 & 0 & 0\\ 0 & 1 & 0 \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq108.png);

![ $$Q_1²= \begin {bmatrix} 0 & 1 & 0\\ 1 & 0 & 0\\ 0 & 0 & 1 \end {bmatrix} \begin {bmatrix} 0 & 1 & 0\\ 1 & 0 & 0\\ 0 & 0 & 1 \end {bmatrix}= \begin {bmatrix} 1 & 0 & 0\\ 0 & 1 & 0\\ 0 & 0 & 1 \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq109.png);

![ $$Q_2²= \begin {bmatrix} 0 & 0 & 1\\ 0 & 1 & 0\\ 1 & 0 & 0 \end {bmatrix} \begin {bmatrix} 0 & 0 & 1\\ 0 & 1 & 0\\ 1 & 0 & 0 \end {bmatrix}= \begin {bmatrix} 1 & 0 & 0\\ 0 & 1 & 0\\ 0 & 0 & 1 \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq110.png).

## 1.11

*解答。*

设矩阵`D`的形式为`[ a b; c d ]`，其中`a`、`b`、`c`、`d`是未知的实数。

我们将`D`平方，并将所得结果等于零矩阵。

![ $$\begin {bmatrix} a & b\\ c & d\\ \end {bmatrix} \begin {bmatrix} a & b\\ c & d\\ \end {bmatrix} = \begin {bmatrix} a²+bc & ab + bd\\ ac+dc & bc + d²\\ \end {bmatrix}= \begin {bmatrix} 0 & 0\\ 0 & 0\\ \end {bmatrix}.$$ ](img/480021_1_En_1_Chapter_TeX_IEq111.png)

我们写出关于未知数`a`、`b`、`c`、`d`的方程组：

![ $$\left \{ \begin {array}{rcl} a² + bc & = & 0,\\ c(a+d) & = & 0,\\ b(a+d) & = & 0,\\ bc + d² & = & 0.\\ \end {array} \right .\;$$ ](img/480021_1_En_1_Chapter_TeX_IEq112.png)

由所得方程组可知，矩阵`D`应具有形式![ $$\begin {bmatrix} a & b \\ c & -a \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq113.png)，且变量`a`、`b`和`c`满足条件`a² + bc = 0`。

## 1.12

*答案：*

矩阵`L`的大小为`1 × 5`，矩阵`M^T`的大小为`5 × 1`。因此，矩阵`LM^T`和`M^T L`的大小分别为`1 × 1`（这是一个标量）和`5 × 5`。执行乘法运算后，我们得到

![ $$\displaystyle \begin{aligned} LM^T = [-2,-1,0,1,2]\, \begin{bmatrix} 0\\ 2\\ 4\\ 6\\ 8 \end{bmatrix} =(-2)\cdot 0+(-1)\cdot 2+0\cdot 4+1\cdot 6+2\cdot 8=20; \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equx.png)

![ $$\displaystyle \begin{aligned} M^T L = \begin{bmatrix} 0\\ 2\\ 4\\ 6\\ 8 \end{bmatrix}\, [-2,-1,0,1,2] = \begin{bmatrix} 0 & 0 & 0 & 0 & 0\\ -4 & -2 & 0 & 2 & 4\\ -8 & -4 & 0 & 4 & 8\\ -12 & -6 & 0 & 6 & 12\\ -16 & -8 & 0 & 8 & 16 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equy.png)

## 1.13

*答案：*

设`H = G²`，则

![../images/480021_1_En_1_Chapter/480021_1_En_1_Equz_HTML.png](img/480021_1_En_1_Equz_HTML.png)

## 1.14

*解答。*

设`A = [ t 0 0 ]`，![ $$B= \begin {bmatrix} 0 & 0\\ t & 0 \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq114.png)，其中![ $$t\in \mathbb {R}$$ ](img/480021_1_En_1_Chapter_TeX_IEq115.png)。

容易看出，这里满足等式`AB = O`，因此，两个非零矩阵的乘积可能等于零矩阵。该学生是错误的。

## 1.16

*解答。*

![ $$\displaystyle \begin{aligned} A(\psi ) B(\theta ) & = \begin{bmatrix} \cos \psi & \sin \psi & 0\\ -\sin \psi & \cos \psi & 0\\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 0 & \cos \theta & \sin \theta \\ 0 & -\sin \theta & \cos \theta \end{bmatrix} {}\\ {}&= \begin{bmatrix} \cos \psi & \sin \psi \cos \theta & \sin \psi \sin \theta \\ -\sin \psi & \cos \psi \cos \theta & \cos \psi \sin \theta \\ 0 & -\sin \theta & \cos \theta \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_1_Chapter_TeX_Equaa.png)

![ $$\displaystyle \begin{aligned}\displaystyle A(\psi )B(\theta )A(\varphi ) {}\\\displaystyle {}= \begin{bmatrix} \cos \psi & \sin \psi \cos \theta & \sin \psi \sin \theta \\ -\sin \psi & \cos \psi \cos \theta & \cos \psi \sin \theta \\ 0 & -\sin \theta & \cos \theta \end{bmatrix} \begin{bmatrix} \cos \varphi & \sin \varphi & 0\\ -\sin \varphi & \cos \varphi & 0\\ 0 & 0 & 1 \end{bmatrix} {}\\{}= \begin{bmatrix} \cos \psi \cos \varphi -\sin \psi \cos \theta \sin \varphi & \cos \psi \sin \varphi +\sin \psi \cos \theta \cos \varphi & \sin \psi \sin \theta \\ -\sin \psi \cos \varphi -\cos \psi \cos \theta \sin \varphi & -\sin \psi \sin \varphi +\cos \psi \cos \theta \cos \varphi & \cos \psi \sin \theta \\ \sin \theta \sin \varphi & -\sin \theta \cos \varphi & \cos \theta \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equab.png)

## 1.17

*解答。*

![ $$AB= \begin {bmatrix} 7 & 5 & 3\\ 1 & 3 & 2\\ 2 & 2 & 7 \end {bmatrix} \, \begin {bmatrix} 6 & 2 & 3\\ 5 & 2 & 1\\ 1 & 1 & 6 \end {bmatrix}= \begin {bmatrix} 70 & 27 & 44\\ 23 & 10 & 18\\ 29 & 15 & 50 \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq116.png),

![ $$BA= \begin {bmatrix} 6 & 2 & 3\\ 5 & 2 & 1\\ 1 & 1 & 6 \end {bmatrix} \, \begin {bmatrix} 7 & 5 & 3\\ 1 & 3 & 2\\ 2 & 2 & 7 \end {bmatrix}= \begin {bmatrix} 50 & 42 & 43\\ 39 & 33 & 26\\ 20 & 20 & 47 \end {bmatrix}$$ ](img/480021_1_En_1_Chapter_TeX_IEq117.png),



![ $$[A,B]= AB-BA= \begin {bmatrix} 20 &amp; -15 &amp; 1\\ -16 &amp; -23 &amp; -8\\ 9 &amp; -5 &amp; 3 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq118.png).

## 1.18

*答案:* `[*A*, *I*] = *O*`.

## 1.19

*答案:*

`[*P* [1], *P* [2]] = *P* [3]`, `[*P* [2], *P* [3]] = *P* [1]` 以及 `[*P* [3], *P* [1]] = *P* [2]`.

## 1.20

*解.*

是的，对于任意相同大小的方阵 `*A*`、`*B*` 和 `*C*`，等式 `[*A* + *B*, *C*] = [*A*, *C*] + [*B*, *C*]` 成立。简单的计算表明

![ $$\displaystyle \begin{aligned}{}[(A+B), C] = (A+B)C-C(A+B)= AC-CA+BC-CB =[A,C]+[B,C]. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equac.png)

## 1.21

*证明.*

变换等式 (1.40) 的右边，依据 (1.20) 的定义：

![ $$\displaystyle \begin{aligned} A[B,C]+[A,C]B = A(BC-CB) + (AC-CA)B. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equad.png)

然后，去掉括号并合并同类项，之后再次使用对易子的定义：

![ $$\displaystyle \begin{aligned} A[B,C]+[A,C]B = ABC - ACB + ACB - CAB = ABC - CAB = [AB,C]. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equae.png)

因此，恒等式 (1.40) 得证。

## 1.22

*解.*

不，等式 `[*A*, [*B*, *C*]] = [[*A*, *B*], *C*]` 并非对所有 `*A*`、`*B*` 和 `*C*` 都成立，如下反例所示：

![ $$\displaystyle \begin{aligned} &amp;A= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 0 \end{bmatrix},\; B= \begin{bmatrix} 0 &amp; 1 \\ 0 &amp; 0 \end{bmatrix},\; C= \begin{bmatrix} 0 &amp; 0 \\ 1 &amp; 0 \end{bmatrix},\\ &amp;[A,[B,C]]= \begin{bmatrix} 0 &amp; 0 \\ 0 &amp; 0 \end{bmatrix},\; [[A,B],C]= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equaf.png)

因此，对于任意矩阵，`[*A*, [*B*, *C*]] ≠ [[*A*, *B*], *C*]`。

## 1.23

*答案:* 当 `*AB* = *BA*` 时，即矩阵可交换时，该等式成立。

## 1.24

*解.*

这不成立。对于问题情境中的命题，可以给出以下反例：

![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix},\quad B= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix},\quad C= \begin{bmatrix} 0 &amp; 1 \\ 1 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equag.png)

在这种情况下，等式 `[*A*, *B*] = [*A*, *C*] = *O*` 成立，而

![ $$\displaystyle \begin{aligned}{}[B,C]= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix} \begin{bmatrix} 0 &amp; 1 \\ 1 &amp; 0 \end{bmatrix}- \begin{bmatrix} 0 &amp; 1 \\ 1 &amp; 0 \end{bmatrix} \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix}= \begin{bmatrix} 0 &amp; -2 \\ -2 &amp; 0 \end{bmatrix}\neq O. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equah.png)

因此，矩阵 `*B*` 和 `*C*` 不一定可交换。

## 1.25

*解.*

计算两种方法的乘法运算次数。

1.  (1)

    在矩阵 `*A*` 的每一行与矩阵 `*B*` 的每一列相乘时，执行 `*n* [2]` 次乘法运算。由于行数为 `*n* [1]`，列数为 `*n* [3]`，因此我们得到 `*n* [1] *n* [2] *n* [3]` 次运算。矩阵 `*AB*` 的大小为 `*n* [1] × *n* [3]`；那么，要从 `*AB*` 和 `*C*` 得到矩阵 `*ABC*`，我们需要 `*n* [1] *n* [3] *n* [4]` 次实数乘法运算。因此，计算 `(*AB*)*C*` 需要 `*n* [1] *n* 3` 次乘法运算。

2.  (2)

    类似地推理，我们得到按方案 `*A*(*BC*)` 计算所需的乘法运算次数为 `*n* [2] *n* 4`。

结果，当满足条件 `*n* [1] *n* 3 < *n* [2] *n* 4` 时，按第一种方法——即 `(*AB*)*C*`——计算所需的实数乘法运算更少。

## 1.30

*答案:* 计算两个矩阵 `*A*` 和 `*B*` 的和，我们需要为确定 `*A* + *B*` 的每个 `*N* ²` 个元素进行 `*N* ²` 次加法。

## 1.31

*解.*

矩阵 `*AB*` 的每个 `*N* ²` 个元素都计算为两个大小为 `*N*` 的向量的标量积，这分别需要 `*N*` 次加法和 `*N*` 次乘法。加法和乘法的总次数等于 `*N* ⋅ *N* ² = *N* ³`。

## 1.32

*解.*

变量 `*k*` 的循环体可以改写为

```
C[i][j] = A[i][0] * B[0][j]
for k in range(1, len(B)):
    C[i][j] = C[i][j] + A[i][k] * B[k][j]
```

那么加法次数减少到 `*N* ³ − *N* ²`，而乘法次数保持不变。

## 1.33

*解.*

众所周知，计算大小为 `*n* [1] × *n* [2]` 和 `*n* [2] × *n* [3]` 的矩阵乘积所需的乘法运算次数等于 `*n* [1] *n* [2] *n* [3]`。（回想一下，两个矩阵的乘积在第一个矩阵的列数与第二个矩阵的行数相同时才有定义。）由于乘法运算的结合律，乘积 `*A* [1] *A* [2] *A* [3]` 可以用两种方式计算：`(*A* [1] *A* [2])*A* [3]` 和 `*A* 1`。

在第一种情况下，我们需要 `50 ⋅ 25 ⋅ 30 + 50 ⋅ 30 ⋅ 10 = 52 500` 次乘法，在第二种情况下—— `25 ⋅ 30 ⋅ 10 + 50 ⋅ 25 ⋅ 10 = 20 000` 次。因此，使用标准算法计算矩阵 `*A* [1] *A* [2] *A* [3]` 的元素所需的最小乘法运算次数等于 20 000。

**注意**

存在一种高效算法，用于在乘积 `*A* [1] *A* [2]…*A* [*n*]`（`*n* > 2`）中找到运算次数最少的乘法顺序 [16]。

## 1.34

*答案:* 7500.

## 1.35

*答案:* 255,000.

## 1.37

*解.*

为了计算第 14-15 行（参见第 21 页的算法）中的 `*W*[*i*, *j*]`，需要两个逻辑运算。由于该行执行 `*N* × *N* × *N* = *N* ³` 次，其中 `*N*` 是有向图邻接矩阵的大小，因此获得 `*M* ^∗` 的总操作次数等于 `2*N* ³`。

## 1.38

*答案:*

![ $$\displaystyle \begin{aligned} M^*= \begin{bmatrix} 0 &amp; 1 &amp; 1 &amp; 1 &amp; 1 \\ 0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_1_Chapter_TeX_Equai.png)

## 1.40

*答案:* ![ $$f(N)=\dfrac {N²(N+1)}{2}$$ ](img/480021_1_En_1_Chapter_TeX_IEq119.png).

## 1.41

*答案:* ![ $$g(N)=\dfrac {N(N+1)(2N+1)}{6}$$ ](img/480021_1_En_1_Chapter_TeX_IEq120.png).

## 1.42

*答案:* ![ $$h(N)=\dfrac {N(N+1)(N+2)(N+3)}{24}$$ ](img/480021_1_En_1_Chapter_TeX_IEq121.png).

## 1.43

*答案:*

1.  (1)

    `tr *A* = *n*(*n* + 1)`;

2.  (2)

    `tr *A* = 0`;

3.  (3)

    ![ $$\mathrm {tr}\,A = n\ln 2+2\ln (n!)$$ ](img/480021_1_En_1_Chapter_TeX_IEq122.png)，其中 ![ $$n!=\prod \limits _{i=1}^n i$$ ](img/480021_1_En_1_Chapter_TeX_IEq123.png) 是数字 `*n*` 的阶乘;

4.  (4)

    ![../images/480021_1_En_1_Chapter/480021_1_En_1_IEq124_HTML.gif](img/480021_1_En_1_IEq124_HTML.gif) 其中 ![ $$k\in \mathbb {N}$$ ](img/480021_1_En_1_Chapter_TeX_IEq125.png);

5.  (5)



# 2. 矩阵代数

谢尔盖·库尔加林^(1) 和 谢尔盖·博尔祖诺夫^(1)
(1) 沃罗涅日国立大学数字技术系，沃罗涅日，俄罗斯

## 2.1 矩阵的行列式：二阶与三阶行列式

线性代数的基本概念之一是**方阵的行列式**。让我们从二阶和三阶行列式开始探讨这个概念。

我们将大小为 2 × 2 的矩阵 `A = [[a_{11}, a_{12}], [a_{21}, a_{22}]]` 与一个数
`a_{11}a_{22} - a_{21}a_{12}` (2.1)
相关联，这个数被称为矩阵 `A` 的**二阶行列式**，并记为
`Δ ≡ det A ≡ |A| ≡ |a_{11} a_{12}; a_{21} a_{22}|` (2.2)

**例 2.1**
若 `A = [[3, 2], [1, 5]]`，则 `Δ = |3 2; 1 5| = 3 * 5 - 1 * 2 = 13`。`□`

大小为 3 × 3 的矩阵 `A` 的**三阶行列式**是一个由以下公式得到的数：
`Δ ≡ det A ≡ |A| ≡ |a_{11} a_{12} a_{13}; a_{21} a_{22} a_{23}; a_{31} a_{32} a_{33}| = a_{11}a_{22}a_{33} + a_{12}a_{23}a_{31} + a_{13}a_{21}a_{32} - a_{13}a_{22}a_{31} - a_{12}a_{21}a_{33} - a_{11}a_{23}a_{32}` (2.3)
公式 (2.3) 可以借助**三角形法则**轻松记忆：三阶行列式的值等于六项的代数和，每一项都是矩阵 `A` 中每行每列各取一个元素的乘积。位于主对角线上的元素乘积，以及在矩阵内形成底边平行于主对角线的三角形的两个元素乘积，取正号“+”。位于副对角线上的元素乘积，以及形成底边平行于副对角线的三角形的两个元素乘积，取负号“−”（见图 2.1）。遗憾的是，三角形法则仅适用于计算 3 × 3 大小矩阵的行列式。下一节 2.2 将描述如何处理更大尺寸的矩阵。

![../images/480021_1_En_2_Chapter/480021_1_En_2_Fig1_HTML.png](img/480021_1_En_2_Fig1_HTML.png)
图 2.1：计算三阶行列式的“三角形法则”示意图

**例 2.2**
`det A = |A| = |4 2 2; -4 -3 1; 3 0 3| = 4 * (-3) * 3 + 2 * 1 * 3 + 2 * (-4) * 0 - 2 * (-3) * 3 - 2 * (-4) * 3 - 4 * 1 * 0 = -36 + 6 + 0 + 18 + 24 - 0 = 12`。`□`

请注意，对于由单个元素组成的矩阵 `A = [a_{11}]`，其一阶行列式等于该元素的值：`det [a_{11}] = a_{11}`。

## 2.2 *n* 阶行列式：子式

*n* 阶行列式（其中 `n ≥ 2`）的形式为
`Δ = |a_{11} a_{12} ... a_{1n}; a_{21} a_{22} ... a_{2n}; ... ... ... ...; a_{n1} a_{n2} ... a_{nn}|` (2.4)

类比于 (2.3)，它是一个多项式，其每一项都是矩阵 `(a_{ij})` 中恰好 `n` 个元素的乘积，并且该矩阵的每一行和每一列中只有一个乘数被包含在乘积中。

现在让我们转向严格的定义。

令有序索引集 `(k_1, k_2, …, k_n)` 构成数字 1, 2, …, `n` 的一个排列。对于前 `n` 个自然数，容易看出存在 `n!` 个两两不同的排列。

**排列中的逆序**，或简称**逆序**，是满足较大数出现在较小数之前的一对 `(k_1, k_2)`：`k_1 > k_2`。

**例 2.3**
在排列 (4, 3, 2, 1) 中有六个逆序：(4, 3), (4, 2), (4, 1), (3, 2), (3, 1), (2, 1)；此排列中没有其他逆序。`□`

**注**
唯一不包含逆序的排列是恒等排列 (1, 2, …, `n`)。

矩阵 `(a_{ij})` 的 *n* 阶**行列式**是和式
`det A = Σ_{perm} (-1)^{σ} a_{1k_1}a_{2k_2}…a_{nk_n}` (2.5)
其中求和遍历所有排列，`σ` 是排列 `(k_1, k_2, …, k_n)` 中的逆序数。行列式包含 `n!` 项，其中一半取正号，一半取负号。

**例 2.4**
让我们针对 `n = 2` 的情况展开定义 (2.5)。



**解** 对于 `n` = 2，我们有 2! = 1 ⋅ 2 = 2 个排列，即 `k[1]` = 1, `k[2]` = 2 和 `k[1]` = 2, `k[2]` = 1。`det A` 中的求和将包含两项：`a[11]a[22]` 和 `a[12]a[21]`，它们分别带有正号和负号：

```
det A = Σ_{perm} (-1)^σ a_{1k_1}a_{2k_2} = (-1)⁰ a_{11}a_{22} + (-1)¹ a_{12}a_{21}.
```

(2.6)

所得公式与第 2.1 节中给出的定义 (2.1) 完全一致。∎

如果从 `n` 阶矩阵 `A` 中移除第 `i` 行和第 `j` 列，我们将得到一个 (`n` − 1) 阶矩阵，其行列式称为矩阵 `A` 的元素 `a[ij]` 的**余子式**，并记为 `M[ij]`。

变量 `A[ij]` = (−1)^(i+j) `M[ij]` 称为矩阵 `A` 的元素 `a[ij]` 的**代数余子式**（**余因子**）。

### 示例 2.5

给定行列式

```
Δ = | 2   1  -2 |
    | 3  -1   4 |
    |-3   5   0 |
```

(2.7)

则矩阵元素 `a[23]` 和 `a[31]` 的余子式及其代数余子式等于

```
M_{23} = | 2   1 | = 10 + 3 = 13,   A_{23} = (-1)^{2+3} M_{23} = (-1) · 13 = -13,
         |-3   5 |
```

(2.8)

```
M_{31} = | 1  -2 | = 4 - 2 = 2,     A_{31} = (-1)^{3+1} M_{31} = 2.
         |-1   4 |
```

(2.9)

∎

### 定理 2.1 (拉普拉斯⁹)

*对于矩阵 `A` = (`a[ij]`) 的行列式，以下公式成立：*

```
det A = Σ_{j=1}^n a_{ij} A_{ij},   i = 1, 2, …, n,
```

(2.10)

```
det A = Σ_{i=1}^n a_{ij} A_{ij},   j = 1, 2, …, n.
```

(2.11)

*即行列式可以按任意行或任意列展开，使用矩阵元素的代数余子式。*

公式 (2.10) 和 (2.11) 允许将 `n` 阶行列式的计算简化为 (`n` − 1) 阶行列式的计算。降阶过程持续进行，直到我们得到相对容易计算的二阶和三阶行列式。

关系式 (2.10) 和 (2.11) 被称为**拉普拉斯展开**。

### 示例 2.6

让我们计算一个四阶行列式，按第一列展开：

```
Δ = | 2   3  -3   4 |     | 1  -1   2 |     | 3  -3   4 |     | 3  -3   4 |
    | 2   1  -1   2 | = 2 | 2   1   0 | - 2 | 2   1   0 | + 6 | 1  -1   2 |
    | 6   2   1   0 |     | 3   0  -5 |     | 3   0  -5 |     | 3   0  -5 |
    | 2   3   0  -5 |     | 3  -3   4 |     | 1  -1   2 |     | 2   1   0 |
```

```
    - 2 | 3  -3   4 |
        | 1  -1   2 |
        | 2   1   0 |
```

```
    = 2(-5 + 0 + 0 - 6 - 0 - 10)
    - 2(-15 + 0 + 0 - 12 - 0 - 30)
    + 6(15 - 18 + 0 + 12 - 0 - 15)
    - 2(0 - 12 + 4 + 8 - 6 - 0)
    = -42 + 114 - 36 + 12 = 48.
```

∎

## 2.3 行列式的一般性质：矩阵的初等变换

让我们列举行列式的一般性质 [43, 63]。

**性质 1**
矩阵转置时，其行列式不变：

```
det A^T = det A.
```

(2.12)

**性质 2**
交换矩阵的两行（列）后，行列式改变符号。

**性质 3**
具有两行（列）相同的矩阵的行列式等于零。

**性质 4**
具有两行（列）成比例的矩阵的行列式等于零。

**性质 5**
如果将另一行（列）的对应元素乘以同一个数后加到矩阵的某一行（列）的所有元素上，行列式不变。

**性质 6**
矩阵乘积的行列式等于行列式的乘积，即

```
det (A · B) = det A · det B.
```

(2.13)

**性质 7**
三角矩阵的行列式等于其主对角线上元素的乘积。

**性质 8**
如果矩阵某一行（列）的所有元素乘以同一个数，其行列式将乘以该数。

**性质 9**
如果行列式的第 `i` 行所有元素表示为两项之和 `a[ij]` = `u[j]` + `v[j]`，其中 `j` = 1, …, `n`，则该行列式等于以下形式的两个行列式之和：

```
| u_1+v_1  u_2+v_2  ...  u_n+v_n |
| a_21     a_22     ...  a_2n     |
| ...        ...    ...  ...      |
| a_n1     a_n2     ...  a_nn     |
```

```
= | u_1  u_2  ...  u_n |   | v_1  v_2  ...  v_n |
  | a_21 a_22 ...  a_2n | + | a_21 a_22 ...  a_2n |
  | ...  ...  ...  ...  |   | ...  ...  ...  ...  |
  | a_n1 a_n2 ...  a_nn |   | a_n1 a_n2 ...  a_nn |
```

(2.14)

**性质 10**
如果矩阵的某一行或列的所有元素都等于零，则其行列式等于零。

矩阵的**初等变换**是与性质 2、5、8 相关的变换：交换两行（列）；将一行（列）乘以一个非零数；将另一行（列）乘以任意非零数后加到矩阵的一行（列）上（列变换同理）。

借助初等变换，矩阵可以化为三角形式，然后可以使用性质 7 轻松得到其行列式。

### 示例 2.7

计算行列式

```
| 2   3  -3   4 |
| 2   1  -1   2 |
| 6   2   1   0 |
| 2   3   0  -5 |
```

(2.15)

使用与此行列式对应的矩阵的初等变换。

**解**

1.  从第二行和第四行减去第一行，从第三行减去第一行乘以 3。

    结果得到

```
| 2   3  -3   4 |     | 2   3  -3   4 |
| 2   1  -1   2 |  =  | 0  -2   2  -2 |
| 6   2   1   0 |     | 0  -7  10 -12 |
| 2   3   0  -5 |     | 0   0   3  -9 |
```

(2.16)



2.  (2)将第二行乘以 `$$-\dfrac {7}{2}$$` 后加到第三行：
    $$
    \begin{vmatrix} 2 & 3 & -3 & 4\\ 0 & -2 & 2 & -2\\ 0 & 0 & 3 & -5\\ 0 & 0 & 3 & -9 \end{vmatrix};
    $$
    (2.17)

3.  (3)从第四行减去第三行：
    $$
    \begin{vmatrix} 2 & 3 & -3 & 4\\ 0 & -2 & 2 & -2\\ 0 & 0 & 3 & -5\\ 0 & 0 & 0 & -4 \end{vmatrix}.
    $$
    (2.18)

由此我们得到了上三角矩阵的行列式，它等于主对角线上元素的乘积：
$$
2 \cdot (-2) \cdot 3 \cdot (-4) = 48.
$$
(2.19)
$$
\square
$$
注意

请注意，线性代数中存在其他求解变量 `$$\det A$$` 的方法，特别是公理化定义 [63]。

## 2.4 逆矩阵

设 `A` 是一个 `n × n` 的方阵，`I` 是同阶的单位矩阵。

如果满足以下等式，则矩阵 `B` 称为矩阵 `A` 的**逆矩阵**：
$$
A\cdot B = B\cdot A = I.
$$

矩阵 `A` 的逆矩阵记为 `A^(−1)`。

请注意，并非每个矩阵都存在逆矩阵。

### 定理 2.2

*如果矩阵 A 的行列式等于零，即* `$$\det \,A=0$$` *，那么矩阵 A 的逆矩阵* `(−1)` *不存在。*

如果一个方阵存在逆矩阵，则称其为**非奇异**（或**非退化**）矩阵。否则，`A` 是**奇异**（**退化**）矩阵。已知非奇异矩阵的逆矩阵是唯一的。

### 定理 2.3

*如果矩阵 A *= (`a` `[ij]`) *的行列式不为零，即* `$$\Delta =\det \,A \ne 0$$` *，那么逆矩阵存在：*
$$
A^{-1}=\dfrac{1}{\Delta} \left( A_{ij} \right)^T,
$$
(2.20)

*其中* (`A` `[ij]`) *是由矩阵 A 的元素 a* `[ij]` *的代数余子式构成的矩阵（余子式矩阵）*。

注意

相对于原矩阵，矩阵 (`A` `[ij]`) 的转置矩阵称为**伴随矩阵**，或**经典伴随矩阵** [15, 35, 64, 65]。

以下陈述成立：

1.  如果矩阵 `A` 可逆，那么 `A^(T)` 也可逆，且 `(A^(T))^(−1) = (A^(−1))^(T)`。
2.  如果矩阵 `A` 和 `B` 可逆，那么 `(A B)^(−1) = B^(−1) A^(−1)`。
3.  上（下）三角矩阵的逆矩阵也是上（下）三角矩阵。
4.  如果 `A^(−1)` 存在，那么 `$$\det (A^{-1}) = \dfrac {1}{\det \,A}$$`。

### 示例 2.8

求矩阵的逆矩阵：
$$
A= \begin{bmatrix} 2 & 5 & 7\\ 6 & 3 & 4\\ 5 & -2 & -3 \end{bmatrix}.
$$
(2.21)

### 解

矩阵的行列式等于
$$
\begin{aligned}
\det A &= 2 \begin{vmatrix} 3 & 4\\ -2 & -3 \end{vmatrix}- 5 \begin{vmatrix} 6 & 4\\ 5 & -3 \end{vmatrix}+ 7 \begin{vmatrix} 6 & 3\\ 5 & -2 \end{vmatrix}\notag\\
&=2(-9+8)-5(-18-20)+7(-12-15)=-1.
\end{aligned}
$$
(2.22)

计算代数余子式：
$$
\begin{aligned}
A_{11}=(-1)^{1+1} \begin{vmatrix} 3 & 4\\ -2 & -3 \end{vmatrix}=-1,\; A_{12}=(-1)^{1+2} \begin{vmatrix} 6 & 4\\ 5 & -3 \end{vmatrix}=38,
\end{aligned}
$$
(2.23)
$$
\begin{aligned}
A_{13}=(-1)^{1+3} \begin{vmatrix} 6 & 3\\ 5 & -2 \end{vmatrix}=-27,\; A_{21}=(-1)^{2+1} \begin{vmatrix} 5 & 7\\ -2 & -3 \end{vmatrix}=1,
\end{aligned}
$$
(2.24)
$$
\begin{aligned}
A_{22}=(-1)^{2+2} \begin{vmatrix} 2 & 7\\ 5 & -3 \end{vmatrix}=-41,\; A_{23}=(-1)^{2+3} \begin{vmatrix} 2 & 5\\ 5 & -2 \end{vmatrix}=29,
\end{aligned}
$$
(2.25)
$$
\begin{aligned}
A_{31}=(-1)^{3+1} \begin{vmatrix} 5 & 7\\ 3 & 4 \end{vmatrix}=-1,\; A_{32}=(-1)^{3+2} \begin{vmatrix} 2 & 7\\ 6 & 4 \end{vmatrix}=34,
\end{aligned}
$$
(2.26)
$$
\begin{aligned}
A_{33}=(-1)^{3+3} \begin{vmatrix} 2 & 5\\ 6 & 3 \end{vmatrix}=-24.
\end{aligned}
$$
(2.27)

写出由代数余子式构成的矩阵：
$$
\begin{bmatrix} -1 & 38 & -27\\ 1 & -41 & 29\\ -1 & 34 & -24 \end{bmatrix}.
$$
(2.28)

因此，所求的逆矩阵形式为：
$$
A^{-1}= \dfrac{1}{(-1)} \begin{bmatrix} -1 & 1 & -1\\ 38 & -41 & 34\\ -27 & 29 & -24 \end{bmatrix}= \begin{bmatrix} 1 & -1 & 1\\ -38 & 41 & -34\\ 27 & -29 & 24 \end{bmatrix}.
$$
(2.29)
$$
\square
$$

## 2.5 矩阵的整数次幂

在矩阵代数中，将数提升到整数次幂的概念很容易推广。根据定义，我们有
$$
A⁰=I,\quad A¹=A,\quad A²=AA,\quad A³=AAA,\quad \dots,
$$
(2.30)
如果 `A` 是一个非退化矩阵，那么
$$
A^{-p}=(A^{-1})^p = (A^p)^{-1}.
$$
(2.31)

对于对角矩阵，它们的 `p` 次幂保持对角性：
![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ32_HTML.png](img/480021_1_En_2_Equ32_HTML.png)
(2.32)
对于所有整数 `p` 成立。

为了解决以下问题，我们需要数学归纳法。

### 2.5.1 数学归纳法

为了证明依赖于自然数的命题，数学上广泛使用**数学归纳法** [1, 17, 66]（源自拉丁语 *inductio*——推导）。

#### 数学归纳法原理

*设 P*(*n*) *是为所有自然数 n 定义的命题，并且满足以下条件：*

1.  (1) *P*(1) *成立；*
2.  (2) `$$\forall k\geqslant 1\;$$` *逻辑蕴含 P*(*k*) ⇒* P*(*k *+ 1) *成立。*



*那么* `P(n)` *对于任意自然数 n 都成立。*

命题 *1* 通常被称为**基础步骤**，命题 *2*——**归纳步骤**。

为了使用数学归纳法证明等式，需要执行以下步骤。令命题 `P(k)` 在所考虑的等式对某个自然数 `k` 成立时取真值。然后，证明两个命题：

1.  (1)

    基础步骤，即 `P(1)`；

2.  (2)

    归纳步骤，即对于任意 `k ≥ 1`，`P(k) ⇒ P(k + 1)`。

根据数学归纳法，可以得出结论：所考虑的等式对于所有自然数 `n` 都成立。

请注意，在数学逻辑中，形如 `P(n)` 的命题被称为**谓词**。

## 示例 2.9

使用数学归纳法，我们将证明以下命题：

对于所有自然数 `n`，`1 + 3 + 5 + ⋯ + (2n − 1) = n²`。

### 证明

令 `P(n)` 为谓词“`1 + 3 + 5 + ⋯ + (2n − 1) = n²`”。

### 基础步骤

当 `n = 1` 时，我们得到 `1 = 1²`，即 `P(1)` 成立。

### 归纳步骤

假设当 `n = k` 时，命题 `1 + 3 + 5 + ⋯ + (2k − 1) = k²` 成立。证明 `P(k + 1)` 的真实性：

```
1+3+5+\dots + (2k-1) + \left(2(k+1)-1\right) 
\quad = k²+(2(k+1)-1) = k²+2k+1=(k+1)²
```

因此，对于任意自然数 `k`，蕴含关系 `P(k) ⇒ P(k + 1)` 成立。那么，根据数学归纳法原理，谓词 `P(n)` 对于所有自然数 `n` 都取真值。`□`

## 示例 2.10

基于数学归纳法，证明对于所有自然数 `n`，`n² + n` 是偶数。

### 证明

记 `f(n) = n² + n`，`P(n)` 为谓词“`f(n)` 能被 2 整除”。

### 基础步骤

当 `n = 1` 时，我们得到 `f(1) = 1² + 1 = 2`——偶数，因此 `P(1)` 成立。

### 归纳步骤

假设对于自然数 `k ≥ 1`，`f(k)` 是偶数。让我们证明这蕴含 `f(k + 1)` 也是偶数：

```
f(k+1) = (k+1)²+(k+1)=k²+2k+1+k+1
= (k²+k)+2k+2=f(k)+2(k+1)
```

由于所得关系式的右边是两个偶数之和，因此 `f(k + 1)` 能被 2 整除。

*注*

如果我们将表达式 `k² + k` 表示为 `k² + k = k(k + 1)` 的形式，该示例的命题就变得显而易见。在两个连续的自然数中，必有一个是偶数，它们的乘积能被二整除。`□`

## 示例 2.11

计算矩阵 `A = [[a, c], [0, a]]` 的一百次幂。

让我们求出该矩阵的几个较低次幂：

```
A¹ = \begin{bmatrix} a & c\\ 0 & a \end{bmatrix}\!,\; A² = \begin{bmatrix} a & c\\ 0 & a \end{bmatrix} \begin{bmatrix} a & c\\ 0 & a \end{bmatrix}= \begin{bmatrix} a² & 2ac\\ 0 & a² \end{bmatrix}\!,\; A³ = \begin{bmatrix} a³ & 3a²c\\ 0 & a³ \end{bmatrix}\!,\;\dots
```

(2.33)

由此产生一个假设：对于所有自然数 `n`，以下等式成立：`[[a, c], [0, a]]^n = [[a^n, na^{n-1}c], [0, a^n]]`。

为了验证这个假设，让我们使用数学归纳法。

证明对于所有自然数 `n`，以下等式成立：

```
A^n = \begin{bmatrix} a^n & na^{n-1}c\\ 0 & a^n \end{bmatrix}
```

(2.34)

### 证明

将谓词“`A^n = [[a^n, n a^{n-1} c], [0, a^n]]`”记为 `P(n)`。

### 基础步骤

考虑 `n = 1` 的情况。等式变为 `A¹ = A`，这是一个真命题。

### 归纳步骤

假设对于某个 `k = 1, 2, …`，`P(k)` 取真值，即 `A^k = [[a^k, ka^{k-1}c], [0, a^k]]`。证明 `P(k + 1)` 为真。

将谓词 `P(k + 1)` 写成以下形式：

```
A^{k+1} = \begin{bmatrix} a^{k+1} & (k+1) a^k c\\ 0 & a^{k+1} \end{bmatrix}
```

(2.35)

让我们使用归纳假设，并将 `A^(k+1)` 重写为 `A^(k) A`：

```
A^{k+1} = \begin{bmatrix} a^k & ka^{k-1}c\\ 0 & a^k \end{bmatrix} \begin{bmatrix} a & c\\ 0 & a \end{bmatrix}= \begin{bmatrix} a^k\cdot a & a^k c + ka^{k-1}c\cdot a\\ 0 & a^k\cdot a \end{bmatrix}
```

经过代数变换，我们得到

```
A^{k+1} = \begin{bmatrix} a^{k+1} & (k+1)a^k c\\ 0 & a^{k+1} \end{bmatrix}
```

该表达式与 (2.35) 一致。那么，对于任意 `k = 1, 2, …`，蕴含关系 `P(k) ⇒ P(k + 1)` 成立，并且数学归纳法已证明对于所有自然数 `n`，`A^n = [[a^n, n a^{n-1} c], [0, a^n]]`。

在 (2.34) 中代入 `n = 100`，我们最终得到 `A^{100} = [[a^{100}, 100a^{99} c], [0, a^{100}]]`。`□`



如果原始矩阵可以表示为以下形式，则矩阵的幂运算可以通过相对较少的计算来执行：
![ $$\displaystyle \begin{aligned} B= U^{-1}D U,{} \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ38.png)
(2.36)
其中 `D` 是对角矩阵，`U` 是非奇异矩阵：`UU^(−1) = I`。我们将利用乘法运算的结合律（见第 8 页）来计算 `B^p = (U^(−1)DU)^p`：
![ $$\displaystyle \begin{aligned} B^p&amp;= (U^{-1}D U)^p = \underbrace{(U^{-1}D U)(U^{-1}D U)(U^{-1}D U)\dots(U^{-1}D U)(U^{-1}D U)}_{p\text{ times}}\notag\\ &amp;=U^{-1}D (UU^{-1})D (UU^{-1})D (U\dots U^{-1})D (UU^{-1})D U\notag\\ &amp;=U^{-1}DIDID\dots DIDU=U^{-1}\underbrace{(DD\dots D)}_{p\text{ times}}U=U^{-1}D^p U. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ39.png)
(2.37)
矩阵 `B` 的幂运算规则在整数负指数 `p = −abs(p)` 的情况下可以推广为：
![ $$\displaystyle \begin{aligned} B^{-\mathrm{abs}(p)} &amp;= (U^{-1}B U)^{-\mathrm{abs}(p)} = ((U^{-1}B U)^{-1})^{\mathrm{abs}(p)} \notag\\ &amp;=(U^{-1}B^{-1}(U^{-1})^{-1})^{\mathrm{abs}(p)}=(U^{-1}B^{-1}U)^{\mathrm{abs}(p)}\notag\\ &amp;=U^{-1}B^{-\mathrm{abs}(p)}U = B^p. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ40.png)
(2.38)

因此，上述推理证明了特殊形式矩阵 `B`（2.36）的整数幂定理。

**定理 2.4（矩阵幂定理）**
*对于任意可表示为 `B = U^(−1)DU` 形式的矩阵 `B` 和整数 `p`，以下等式成立：*
![ $$\displaystyle \begin{aligned} B^p = U^{-1}D^p U.{} \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ41.png)
(2.39)

**例 2.12**
证明矩阵的不同整数幂是可交换的
![ $$\displaystyle \begin{aligned} A^{p_1} A^{p_2} = A^{p_2} A^{p_1}{} \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ42.png)
(2.40)

**证明**
事实上，根据幂运算的性质，我们有
![ $$A^{p_1} A^{p_2} = A^{p_1+p_2}=A^{p_2+p_1}=A^{p_2}A^{p_1}$$ ](img/480021_1_En_2_Chapter_TeX_IEq32.png)。
![ $$\square $$ ](img/480021_1_En_2_Chapter_TeX_IEq33.png)

## 2.6 矩阵函数

矩阵可以作为某些函数的参数。让我们从矩阵的多项式开始讨论。众所周知，变量 `x` 的 `p` 次多项式是形如 `f(x)` 的和：
![ $$\displaystyle \begin{aligned} f(x) = c_0 + c_1x + c_2x² + \dots + c_px^p, \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ43.png)
(2.41)
其中 `c[i] (i = 0, 1, …, p)` 是任意数值系数。

矩阵 `A` 的 `p` 次**多项式** `f(A)` 我们理解为以下表达式：
![ $$\displaystyle \begin{aligned} f(A) = c_0I + c_1A + c_2A² + \dots + c_pA^p. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ44.png)
(2.42)
不难看出，函数 `f(A)` 的值本身也是一个矩阵。其元素由以下公式表示：
![ $$\displaystyle \begin{aligned} (f(A))_{ij} = c_0\delta_{ij}+c_1(A)_{ij}+c_2(A²)_{ij}+\dots+c_p(A^p)_{ij}. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ45.png)
(2.43)
利用特殊形式矩阵幂的定理（2.39），我们可以写出关系式
![ $$\displaystyle \begin{aligned} f(U^{-1}AU) = U^{-1}f(A)U, \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ46.png)
(2.44)
该式对于任意正交矩阵 `U` 都成立。

矩阵的**分式有理函数**是值
![ $$\displaystyle \begin{aligned} \dfrac{f_1(A)}{f_2(A)}=f_1(A)(f_2(A))^{-1}=(f_2(A))^{-1}f_1(A){} \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ47.png)
(2.45)
如果
![ $$\det f_2(A)\neq 0$$ ](img/480021_1_En_2_Chapter_TeX_IEq34.png)。

让我们来证明所引入定义的正确性，即 (2.45) 中的两个乘积总是彼此相等。事实上，将等式 `f1(f2)^(−1) = (f2)^(−1) f1` 的两边分别右乘 `f2`，然后左乘 `f2`，我们得到
![ $$\displaystyle \begin{aligned} f_2(A)f_1(A)=f_1(A)f_2(A). \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ48.png)
(2.46)
多项式 `f1` 和 `f2` 仅依赖于矩阵 `A`，因此它们是可交换的。因此，分式
![ $$\dfrac {f_1(A)}{f_2(A)}$$ ](img/480021_1_En_2_Chapter_TeX_IEq35.png)
的定义是正确的 [53]。

### 2.6.1 指数与对数

形如以下形式的 `m × n` 大小矩阵的无穷和
![ $$\displaystyle \begin{aligned} A + B + C + \dots + Z + \cdots \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ49.png)
(2.47)
被称为**级数**。如果对于所有 `i = 1, 2, …, m` 和 `j = 1, 2, …, n`，这些矩阵相应分量的序列都收敛，则称该级数**收敛** [53]：
![ $$\displaystyle \begin{aligned} a_{ij}+b_{ij}+\dots+t_{ij}+\cdots \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ50.png)
(2.48)

根据定义，方阵 `A` 的**指数** `e^A` 定义为和
![ $$\displaystyle \begin{aligned} e^A = I + A +\dfrac{1}{2!}A² +\dfrac{1}{3!}A³+\dots+\dfrac{1}{p!}A^p+\cdots{} \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ51.png)
(2.49)
已知该级数对任何实方阵都收敛 [37]。公式 (2.49) 中的矩阵 `I` 与 `A` 同阶。

以紧凑形式，该和可以表示为
![ $$\displaystyle \begin{aligned} e^A = \sum_{p=0}^{\infty}\dfrac{A^p}{p!}. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equ52.png)
(2.50)

有时，特别是在书写带分数的公式时，矩阵指数使用另一种表示法，即
![ $$\exp A$$ ](img/480021_1_En_2_Chapter_TeX_IEq36.png)。

**例 2.13**
计算
![ $$\exp \begin {bmatrix}1 &amp; \lambda \\ 0 &amp; 1\end {bmatrix},$$ ](img/480021_1_En_2_Chapter_TeX_IEq37.png)
其中
![ $$\lambda \in \mathbb {R}$$ ](img/480021_1_En_2_Chapter_TeX_IEq38.png)。

**解**
根据例 2.11 中的公式 (2.34)，对于所有自然数 `p`，以下等式成立
![ $$\begin {bmatrix}1 &amp; \lambda \\ 0 &amp; 1\end {bmatrix}^p =\begin {bmatrix}1 &amp; p\lambda \\ 0 &amp; 1\end {bmatrix}$$ ](img/480021_1_En_2_Chapter_TeX_IEq39.png)。
记
![ $$A=\begin {bmatrix}1 &amp; \lambda \\0 &amp; 1\end {bmatrix}.$$ ](img/480021_1_En_2_Chapter_TeX_IEq40.png)



利用定义 (2.49)，我们得到
$$
\displaystyle \begin{aligned} e^A & = \sum_{p=0}^{\infty}\dfrac{A^p}{p!} = \begin{bmatrix} 1 & 0\\ 0 & 1 \end{bmatrix}+ \begin{bmatrix} 1 & \lambda\\ 0 & 1 \end{bmatrix}+ \dfrac{1}{2!} \begin{bmatrix} 1 & 2\lambda\\ 0 & 1 \end{bmatrix}+ \dfrac{1}{3!} \begin{bmatrix} 1 & 3\lambda\\ 0 & 1 \end{bmatrix}+\dots\notag\\ & = \begin{bmatrix} \sum_{p=0}^{\infty}\dfrac{1}{p!} & \lambda\sum_{p=0}^{\infty}\dfrac{p}{p!}\\ 0 & \sum_{p=0}^{\infty}\dfrac{1}{p!} \end{bmatrix}= \begin{bmatrix} e & \lambda\sum_{p=1}^{\infty}\dfrac{1}{(p-1)!}\\ 0 & e \end{bmatrix} =\begin{bmatrix} e & \lambda e\\ 0 & e \end{bmatrix}= e\begin{bmatrix} 1 & \lambda\\ 0 & 1 \end{bmatrix}. \end{aligned}
$$
(2.51)

在计算矩阵 `e^A` 的元素时，我们使用了数 `e = 2.71818…`（也称为**自然对数的底**）的定义，该定义在数学分析课程 [76] 中已知：
$$
\displaystyle \begin{aligned} e = \sum_{p=0}^{\infty}\dfrac{1}{p!} = 1+\dfrac{1}{1!}+\dfrac{1}{2!}+\dots+\dfrac{1}{p!}+\cdots \end{aligned}
$$
(2.52)

$$
\square
$$

注

矩阵指数的概念在微分方程组理论 [3] 中被广泛使用。

方阵 `A` 的**对数**是级数和
$$
\displaystyle \begin{aligned} \ln A = (A-I)-\dfrac{1}{2}(A-I)² +\dfrac{1}{3}(A-I)³-\dots+ (-1)^{p-1}\dfrac{1}{p}(A-I)^p+\cdots,{} \end{aligned}
$$
(2.53)

如果该级数收敛。与矩阵指数的情况类似，公式 (2.53) 中的单位矩阵 `I` 必须与 `A` 具有相同的阶数。级数和 (2.53) 可以紧凑地表示为：
$$
\displaystyle \begin{aligned} \ln A = \sum_{p=1}^{\infty} \dfrac{(-1)^p}{p}(A-I)^{p}. \end{aligned}
$$

### 示例 2.14

计算
$$
\ln \begin {bmatrix}1 & \lambda \\ 0 & 1\end {bmatrix},
$$
其中
$$
\lambda \in \mathbb {R}
$$
。

### 解

我们需要矩阵差
$$
(A-I)=\begin {bmatrix}0 & \lambda \\ 0 & 0\end {bmatrix}
$$
的自然幂。

由于
$$
(A-I)²=\begin {bmatrix}0 & \lambda \\ 0 & 0\end {bmatrix}\begin {bmatrix}0 & \lambda \\ 0 & 0\end {bmatrix}=\begin {bmatrix}0 & 0\\ 0 & 0\end {bmatrix}
$$
，因此在这种情况下，级数 (2.53) 中除第一项外的所有项都等于零矩阵。因此，值
$$
\ln A
$$
完全由级数的第一项定义
$$
\ln A=\begin {bmatrix}0 & \lambda \\ 0 & 0\end {bmatrix}
$$
。

$$
\square
$$

### 定理 2.5

*对于任意矩阵 `A` 的行列式，公式*
$$
\displaystyle \begin{aligned} \det A = \exp(\mathit{\text{tr }}\ln A){} \end{aligned}
$$
(2.54)

*成立。*

注

在 [34] 中讨论了许多使用矩阵各种函数解决实际问题的例子。

## 2.7 矩阵的秩

矩阵 `A`（大小为 `m × n`）的 *k* 阶**子式**
$$
M_{j_1, j_2, \dots , j_k}^{i_1, i_2, \dots , i_k}
$$
是由位于所选行（编号为 `i[1], i[2], …, i[k]`）和列（编号为 `j[1], j[2], …, j[k]`）交叉处的元素构成的矩阵的行列式，条件是
$$
1\leqslant i_1<i_2<\dots <i_k\leqslant m
$$
且
$$
1\leqslant j_1<j_2<\dots <j_k\leqslant m
$$
。

### 示例 2.15

给定方阵
$$
\displaystyle \begin{aligned} A= \begin{bmatrix} a_{11} & a_{12} & a_{13}\\ a_{21} & a_{22} & a_{23}\\ a_{31} & a_{32} & a_{33}\\ \end{bmatrix}, \end{aligned}
$$
(2.55)

其中行数 `m` 和列数 `n` 相等，即 `m = n = 3`。那么矩阵 `A` 的二阶子式具有形式
$$
\displaystyle \begin{aligned} M_{1,2}^{1,2}= \begin{vmatrix} a_{11} & a_{12}\\ a_{21} & a_{22} \end{vmatrix},\qquad M_{1,3}^{1,2}= \begin{vmatrix} a_{11} & a_{13}\\ a_{21} & a_{23} \end{vmatrix}, \end{aligned}
$$
(2.56)

$$
\displaystyle \begin{aligned} M_{1,2}^{1,3}= \begin{vmatrix} a_{11} & a_{12}\\ a_{31} & a_{32} \end{vmatrix},\qquad M_{1,3}^{1,3}= \begin{vmatrix} a_{11} & a_{13}\\ a_{31} & a_{33} \end{vmatrix} \end{aligned}
$$
(2.57)

依此类推，直到子式
$$
\displaystyle \begin{aligned} M_{2,3}^{2,3}= \begin{vmatrix} a_{22} & a_{23}\\ a_{32} & a_{33} \end{vmatrix}. \end{aligned}
$$
(2.58)

总共，对于大小为 `3 × 3` 的矩阵，可以形成九个二阶子式（任意阶矩阵子式的数量见习题 **2.18** 的解答）。

$$
\square
$$

如果存在一个非零的 `r` 阶子式，且所有更高阶的子式都等于零，则数 `r` 称为矩阵 `A` 的**秩**。

任何非零的最大阶 `r` 的子式称为**基本子式**。

矩阵 `A` 的秩用符号 `rk A` 表示。

在接下来的讨论中，我们需要矩阵行线性相关的概念。让我们给出 `k` 个形式如下的行
![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ61_HTML.png](img/480021_1_En_2_Equ61_HTML.png)
(2.59)

每行包含 `n` 个实数。我们将第一行的每个元素乘以实数 `α[1]`，第二行的每个元素乘以 `α[1]`，依此类推。然后我们将行的对应元素相加。结果形成一个新行 `W`
![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ62_HTML.png](img/480021_1_En_2_Equ62_HTML.png)
(2.60)

行 `W` 称为行 `U (i = 1, 2, …, k)` 的**线性组合**。数 `α[i]`（其中 `i = 1, 2, …, k`）称为行的**线性组合系数**。

如果存在一组实数 `α[1], α[2], …, α[k]`（其中至少有一个不等于零），使得 `W` 是零行，则称 `U[1], U[2], …, U[k]` 是**线性相关**的。否则，这些行被称为**线性无关**。

类似地，可以引入矩阵列线性相关/无关的定义。



例 2.16 行 $U_1=[1\; 0\; {-\!3}]$、$U_2=[3\; {-\!2}\; 1]$、$U_3=[5\; {-\!2}\; {-\!5}]$ 是线性相关的，因为存在它们的线性组合等于零行：
$$\displaystyle \begin{aligned} 2U_1 + U_2 - U_3 = [0\; 0\; 0]. \end{aligned} \tag{2.61}$$
$\square$

**定理 2.6（基本子式定理）**

*矩阵的线性无关行数与列数相同，且等于基本子式的阶数。包含在基本子式中的行（列）是线性无关的，其余的行（列）可由它们线性表示。*

**注**

零矩阵没有线性无关的行。因此，由零元素构成的矩阵的秩按定义被视为零 [36, 47]。

初等变换不改变矩阵的秩。

回顾一下，矩阵的**初等变换**是（参见第 2.3 节）：

1.  (a) 交换两行（列）；
2.  (b) 用一个非零数乘以某一行（列）；
3.  (c) 将另一行（列）乘以任意非零数后加到矩阵的某一行（列）上。

在计算矩阵的秩时，会删除零行（列）或两行（列）中成比例的一行（列），这不会改变矩阵的秩。

如果矩阵的每一行都比前一行以严格更多的零元素开头，则该矩阵称为**阶梯形矩阵**。

求矩阵秩的基本方法之一是初等变换法。

**初等变换法**允许通过以下算法将矩阵化为阶梯形：

1.  (1) 选择一个以非零元素开头的行。该行首先被写出，并称为**主元行**。
2.  (2) 将主元行乘以
    $$\displaystyle \begin{aligned}-\dfrac{a_{i1}}{a_{11}} \end{aligned} \tag{2.62}$$
    （这里 *i* 是主元行被加到的行号）后加到所有剩余的行上。结果，除主元行外，所有行的第一个元素都将等于零。
3.  (3) 从剩余的行中选择一个第二个元素不等于零的行。它被写为第二行，并视为主元行。
4.  (4) 将主元行乘以
    $$\displaystyle \begin{aligned}- \dfrac{a_{i2}}{a_{22}}. \end{aligned} \tag{2.63}$$
    后加到剩余的行上。结果，在第二列中，除第一行和第二行外，都形成了零元素。

此过程持续进行，直到获得阶梯形矩阵。该矩阵中非零行的数量即为其秩。

**例 2.17** 使用初等变换法求矩阵的秩：
$$\displaystyle \begin{aligned} A= \begin{bmatrix} 3 & 5 & 7\\ 1 & 2 & 3\\ 1 & 3 & 5 \end{bmatrix}. \end{aligned} \tag{2.64}$$

三阶子式是矩阵的行列式：$M_{1,2,3}^{1,2,3}=\det \,A$。

按第一列展开法计算矩阵 *A* 的行列式：
$$\displaystyle \begin{aligned} \det\,A &= 3\cdot(-1)^{1+1} \begin{vmatrix} 2 & 3\\ 3 & 5 \end{vmatrix}+ 1\cdot(-1)^{2+1} \begin{vmatrix} 5 & 7\\ 3 & 5 \end{vmatrix}+ 1\cdot(-1)^{3+1} \begin{vmatrix} 5 & 7\\ 2 & 3 \end{vmatrix}\notag\\ &=3\cdot (10-9)-1\cdot (25-21)+1\cdot (15-14)=3-4+1=0. \end{aligned}$$
考虑二阶子式
$$\displaystyle \begin{aligned} M_{1,2}^{1,2}= \begin{vmatrix} 3 & 5\\ 1 & 2 \end{vmatrix}=1\ne 0. \end{aligned} \tag{2.65}$$
由于它不等于零，因此 rk *A* = 2。$\square$

通常，根据定义计算矩阵的秩很困难，因为必须搜索大量的子式。通常，为了简化矩阵秩的计算，会使用初等变换（参见第 2.3 节）将其化为更简单的形式。

因此，以阶梯形表示的矩阵的秩等于非零行的数量。

在下文中，我们将使用以下符号表示等价变换：

*   *A* → *B*—矩阵 *B* 是通过对矩阵 *A* 进行初等变换得到的结果；
*   (*i*) + *a*(*j*)—将第 *j* 行乘以常数 *a* 后加到矩阵的第 *i* 行；
*   (*i*) − *a*(*j*)—从矩阵的第 *i* 行减去第 *j* 行乘以常数 *a* 的结果；
*   (*i*) ↔︎ (*j*)—交换两行。

类似的符号也将用于列的操作，第 *j* 列将用 [*j*] 表示。

**例 2.18** 求矩阵的秩
$$\displaystyle \begin{aligned} \begin{bmatrix} 3 & -1 & 3 & 2 & 5\\ 5 & -3 & 2 & 3 & 4\\ 1 & -3 & -5 & 0 & -7\\ 7 & -5 & 1 & 4 & 1 \end{bmatrix}. \end{aligned} \tag{2.66}$$

**解** 交换第一行和第三行：
$$\displaystyle \begin{aligned} \begin{bmatrix} 1 & -3 & -5 & 0 & -7\\ 5 & -3 & 2 & 3 & 4\\ 3 & -1 & 3 & 2 & 5\\ 7 & -5 & 1 & 4 & 1 \end{bmatrix}. \end{aligned} \tag{2.67}$$
将第一行乘以 (−5) 后加到第二行，乘以 (−3) 后加到第三行，乘以 (−7) 后加到第四行。结果我们得到
$$\displaystyle \begin{aligned} \begin{bmatrix} 1 & -3 & -5 & 0 & -7\\ 0 & 12 & 27 & 3 & 39\\ 0 & 8 & 18 & 2 & 26\\ 0 & 16 & 36 & 4 & 50 \end{bmatrix}. \end{aligned} \tag{2.68}$$
将第二行除以 3，第三行和第四行除以 2：
$$\displaystyle \begin{aligned} \begin{bmatrix} 1 & -3 & -5 & 0 & -7\\ 0 & 4 & 9 & 1 & 13\\ 0 & 4 & 9 & 1 & 13\\ 0 & 8 & 18 & 2 & 25 \end{bmatrix}. \end{aligned} \tag{2.69}$$
然后从第三行减去第二行，从第四行减去第二行的两倍：
$$\displaystyle \begin{aligned} \begin{bmatrix} 1 & -3 & -5 & 0 & -7\\ 0 & 4 & 9 & 1 & 13\\ 0 & 0 & 0 & 0 & 0\\ 0 & 0 & 0 & 0 & -1 \end{bmatrix}\to^{(3)\leftrightarrow (4)} \begin{bmatrix} 1 & -3 & -5 & 0 & -7\\ 0 & 4 & 9 & 1 & 13\\ 0 & 0 & 0 & 0 & -1\\ 0 & 0 & 0 & 0 & 0 \end{bmatrix}. \end{aligned} \tag{2.70}$$

我们已经得到了矩阵的阶梯形。非零行的数量是三，因此该矩阵的秩是三。$\square$



计算矩阵秩还有另一种方法。它被称为**加边子式法**，其步骤如下。为了计算变量 `rk *A*`，需要依次计算子式，从低阶子式过渡到高阶子式。如果已经找到一个非零的 `*r*` 阶子式![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ73_HTML.png](img/480021_1_En_2_Equ73_HTML.png)(2.71)，那么只需计算围绕该子式 `*M*` 的 `(*r* + 1)` 阶子式即可：![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ74_HTML.png](img/480021_1_En_2_Equ74_HTML.png)(2.72)。如果这些子式都等于零，那么我们就得到 `rk *A* = *r*`。

加边子式法在处理函数矩阵或元素依赖于参数的矩阵时尤其方便（例如，参见习题 **2.60**）。

## 复习题

1.  什么是二阶行列式？三阶行列式呢？

2.  阐述计算三阶行列式的三角形法则。

3.  定义逆序的概念。

4.  写出 `*n*` 阶行列式的公式。

5.  元素 `*a* [*ij*]` 的代数余子式 `*M* [*ij*]` 和它的余子式 `*A* [*ij*]` 之间有什么联系？

6.  阐述拉普拉斯定理。

7.  列举行列式的一般性质。

8.  哪些矩阵变换是初等变换？

9.  什么是逆矩阵？

10. 什么样的矩阵被称为退化矩阵？

11. 数学归纳法用于什么？

12. 如何计算矩阵的函数？

13. 定义矩阵的指数和对数。

14. 哪些行是线性相关的？

15. 阐述基子式定理。

16. 初等变换法基于什么原理？

17. 列举求矩阵秩的方法。

## 习题

1.  2.1. 将定义 (2.5) 推广到 `*n* = 3` 的情况。

2.  2.2. 求排列 `(5, 1, 4, 3, 6, 8, 7, 2)` 中的逆序数。

3.  2.3. 排列 `(*n*, *n* − 1, …, 2, 1)` 中有多少个逆序？

4.  2.4. 求 `2*n*` 个数的集合的每个排列中的逆序数：
    1.  (1) `(1, 3, 5, 7, …, 2*n* − 1, 2, 4, 6, …, 2*n*)`；
    2.  (2) `(2, 4, 6, …, 2*n*, 1, 3, 5, 7, …, 2*n* − 1)`。

5.  2.5. 在行列式 (2.5) 的表达式中，项 `*a* [*n*1] *a* [*n*−1,2]…*a* [2,*n*−1] *a* [1*n*]` 以什么符号出现？

6.  2.6. 计算三阶行列式：
    ```
    (1) \begin{vmatrix} 3 & -2 & 1\\ -2 & 1 & 3\\ 2 & 0 & -2 \end{vmatrix};\;\; (2) \begin{vmatrix} 1 & 2 & 0\\ 0 & 1 & 3\\ 5 & 0 & -1 \end{vmatrix};\;\; (3) \begin{vmatrix} 2 & 0 & 5\\ 1 & 3 & 16\\ 0 & -1 & 10 \end{vmatrix};\;\;
    ```
    ```
    (4) \begin{vmatrix} 2 & -1 & 3\\ -2 & 3 & 2\\ 0 & 2 & 5 \end{vmatrix};\;\; (5) \begin{vmatrix} 2 & 1 & 0\\ 1 & 0 & 3\\ 0 & 5 & -1 \end{vmatrix};\;\; (6) \begin{vmatrix} 2 & 0 & 0\\ 3 & 3 & 0\\ 4 & 4 & 4 \end{vmatrix}.
    ```

7.  2.7. 计算四阶行列式：
    ```
    \mbox{(a)} \begin{vmatrix} -3 & 0 & 0 & 0\\ 2 & 2 & 0 & 0\\ 1 & 3 & -1 & 0\\ -1 & 5 & 3 & 5 \end{vmatrix};\;\; \mbox{(b)} \begin{vmatrix} 2 & -1 & 3 & 4\\ 0 & -1 & 5 & -3\\ 0 & 0 & 5 & -3\\ 0 & 0 & 0 & 2 \end{vmatrix};\;\; \mbox{(c)} \begin{vmatrix} 2 & -1 & 1 & 0\\ 0 & 1 & 2 & -1\\ 3 & -1 & 2 & 3\\ 3 & 1 & 6 & 1 \end{vmatrix}.
    ```

8.  2.8. 解关于变量 `*x*` 的方程：
    ```
    \begin{vmatrix} x & 1 & 1 & 1\\ 1 & x & 1 & 1\\ 1 & 1 & x & 1\\ 1 & 1 & 1 & x \end{vmatrix}=0.
    ```

9.  2.9. 计算行列式![../images/480021_1_En_2_Chapter/480021_1_En_2_Equl_HTML.png](img/480021_1_En_2_Equl_HTML.png)，其中 `*p*` 是自然数。

10. ∗2.10. 计算大小为 `*n* × *n*` 的矩阵 `*Q*` 的行列式，其元素定义为
    1.  (a) `*q* [*ij*] = *δ* [*i*,*j*+1] + *δ* [*i*+1,*j*]`，
    2.  (b) `*q* [*ij*] = *δ* [*i*,*j*+1] − *δ* [*i*+1,*j*]`
    对于所有 `$$1\leqslant i,j\leqslant n$$`。这里 `$$\delta _{k_1,k_2}$$` 是克罗内克符号（见第 4 页）。

11. 2.11. **斐波那契** ^(¹⁰) **数列**
    ```
    F_n=1,1,2,3,5,8,13,21,34,55,\dots\quad \text{for } n=1,2,\dots
    ```
    由递推关系确定：`*F* [*n*+2] = *F* [*n*] + *F* [*n*+1]`，初始条件为 `*F* [1] = *F* [2] = 1` [28, 70]。

    证明斐波那契数列的第 `(*n* + 1)` 项等于 `*n*` 阶行列式![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ75_HTML.png](img/480021_1_En_2_Equ75_HTML.png)(2.73)

12. ∗2.12. **范德蒙德** ^(¹¹) **行列式**是由实数 `*a* [1], *a* [2], …, *a* [*n*]` 构成的 `*n* × *n*` 行列式：![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ76_HTML.png](img/480021_1_En_2_Equ76_HTML.png)(2.74)
    1.  (1) 验证当 `*n* = 2` 时，该行列式等于 `*V* [2] = *a* [2] − *a* [1]`。
    2.  (2) 用数学归纳法证明范德蒙德行列式 `*V* [*n*]` 等于所有可能的差 `*a* [*j*] − *a* [*i*]`（其中 `$$1\leqslant i<j \leqslant n$$`）的乘积：
    ```
    V_n = \prod_{i<j} (a_j-a_i).{}
    ```
    (2.75)

13. 2.13. 设 `*A*` 是一个 `*n* × *n*` 矩阵，`*m*` 是任意自然数。等式 `$$\det (mA)=m^n\det \,A$$` 是否成立？

14. 2.14. 在线性代数考试中，一名学生说两个矩阵之和的行列式总是等于这两个矩阵行列式之和：`$$\det (A+B)=\det A+\det B$$`。这名学生说得对吗？

15. 2.15. 行列式
    ```
    \begin{vmatrix} 1 & 1 & 1 & 1 & 10000 \\ 10000 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 10000 & 1 \\ 1 & 10000 & 1 & 1 & 1 \\ 1 & 1 & 10000 & 1 & 1 \end{vmatrix}
    ```
    (2.76) 是正数、负数还是零？



16. 2.16. 判断行列式
    $$
    \begin{vmatrix}
    1 & 10000 & 3 & 4 & 5 \\
    5 & 1 & 2 & 3 & 10000 \\
    4 & 5 & 1 & 10000 & 3 \\
    3 & 4 & 10000 & 1 & 2 \\
    10000 & 3 & 4 & 5 & 1
    \end{vmatrix}
    $$
    (2.77) 是正数、负数还是零？

17. 2.17.
    使用 Python，计算问题 **2.15** 和 **2.16** 中的行列式，并验证这些问题的解的正确性。

18. 2.18.
    求一个由 *m* 行和 *n* 列组成的矩阵中 *k* 阶子式的数量。

19. 2.19.
    在一个大小为 *n* × *n* 的矩阵中，有多少个 *k* 阶子式不包含原矩阵的对角线元素？

20. ∗2.20.
    一个由元素 + 1 和 − 1 组成的 3 × 3 矩阵的行列式，其最大值是多少？

21. ∗2.21.
    一个由元素 0 和 1 组成的 3 × 3 矩阵的行列式，其最大值是多少？

22. 2.22.
    如果矩阵的列按相反顺序排列，其行列式会改变吗？

23. 2.23.
    **使用 Python 计算矩阵的行列式**
    在文本文件 `input.txt` 中，按行依次写入整数方阵 *A* 的元素。使用递归计算行列式 $\det A$。将结果写入文本文件 `output.txt`。

24. 2.24.
    评估递归算法计算大小为 *n* × *n* 的矩阵行列式时执行的乘法次数（见上一个问题）。

25. ∗2.25. 证明递归算法计算大小为 *n* × *n* 的矩阵行列式时执行的精确乘法次数（见问题 **2.23** 和 **2.24**）等于
    $$
    T(n)=en\Gamma(n,1)-n!,
    $$
    其中 *e* 是自然对数的底，$\Gamma (n,x)=\int \limits _x^\infty \!e^{-t}t^{n-1}dt$ 是**不完全伽马函数**（对于自然数 $n\in \mathbb {N}$，以下等式成立 $\;\Gamma (n,x)=(n-1)!\,e^{-x}\sum \limits _{k=0}^{n-1}\dfrac {x^k}{k!}$）。

26. ∗2.26.
    求当 *N* →*∞* 时，由 *N* 个元素组成的数组中逆序数 *A*(*N*) 的平均值的渐近估计。

27. ∗2.27. 证明以下恒等式的有效性
    $$
    \det(I+\varepsilon B)=1+\varepsilon\,\mathrm{tr}\,B+O(\varepsilon²) \text{ for } \varepsilon\to 0,
    $$
    (2.78) 其中 *B* 是某个方阵，*I* 是同阶单位矩阵。

28. ∗2.28. 求变量
    $$
    \det\bigg(\dfrac{I}{(I+\varepsilon B)^p}\bigg) \text{ for } \varepsilon\to 0,
    $$
    (2.79) 的渐近估计，其中 *B* 是任意方阵，*I* 是同阶单位矩阵，$p\in \mathbb {N}$。

29. ∗2.29. 假设 *M* = *G* + *εH*，其中 *ε* 是实数，*G* 是可逆矩阵。依据等式 $\det A=\exp (\mathrm {tr}\,\ln A)$（见第 59 页定理 2.5），证明
    $$
    \begin{aligned}
    &\det M \\
    &\quad =\det G\big(1+\varepsilon \mathrm{tr}\,(G^{-1}H)+\dfrac{1}{2}\varepsilon² (\mathrm{tr}²\,(G^{-1}H)-\mathrm{tr}\,(G^{-1}H)²)+O(\varepsilon³)\big){}
    \end{aligned}
    $$
    (2.80) 对于 *ε* → 0 成立。

30. 2.30.
    假设实参数 *a*, *b*, *c* 和 *d* 满足不等式 *ad* − *bc* ≠ 0。计算矩阵 $A=\begin {bmatrix}a & b\\ c & d\end {bmatrix}$ 的逆矩阵。

31. 2.31. 求以下矩阵的逆矩阵：
    $$
    (1) \; \; \begin{bmatrix} 1 & 2\\ 3 & 4 \end{bmatrix}; \;\; (2) \; \; \begin{bmatrix} 3 & 4\\ 5 & 7 \end{bmatrix}; \;\;
    $$
    $$
    (3) \;\; \begin{bmatrix} 3 & -4 & 5\\ 2 & -3 & 1\\ 3 & -5 & -1 \end{bmatrix}; \;\; (4) \;\; \begin{bmatrix} 2 & 7 & 3\\ 3 & 9 & 4\\ 1 & 5 & 3 \end{bmatrix}; \;\; (5) \;\; \begin{bmatrix} 1 & 2 & 2\\ 2 & 1 & -2\\ 2 & -2 & 1 \end{bmatrix}.
    $$

32. 2.32. 求以下矩阵的逆矩阵：
    $$
    (1) \; \; \begin{bmatrix} 1 & 1\\ 0 & 2 \end{bmatrix}; \;\; (2) \; \; \begin{bmatrix} 1 & 1 & 1\\ 0 & 2 & 2\\ 0 & 0 & 3 \end{bmatrix}; \;\; (3) \; \; \begin{bmatrix} 1 & 1 & 1 & 1\\ 0 & 2 & 2 & 2\\ 0 & 0 & 3 & 3\\ 0 & 0 & 0 & 4\\ \end{bmatrix}.
    $$

33. 2.33.
    计算交换子 [*A*, *A* ^(−1)] 和 [*A*, *A* ^(−1)]，其中 *A* 是任意非奇异矩阵。

34. 2.34. 对于实参数 *λ* 的哪些值，矩阵没有逆矩阵？
    1. (1)
       $$
       \begin {bmatrix}-1 & \lambda & \lambda \\ \lambda & \lambda & 0 \\ 6 & 4 & \lambda \end {bmatrix};
       $$
    2. (2)
       $$
       \begin {bmatrix}3 & \lambda & \lambda \\ \lambda & \lambda & -1 \\ -1 & -1 & \lambda \end {bmatrix}.
       $$

35. 2.35. 计算矩阵 *A* 的逆矩阵：
    $$
    A= \begin{bmatrix} 1 & \alpha & 0 & 0 \\ 0 & 1 & \beta & 0 \\ 0 & 0 & 1 & \gamma \\ 0 & 0 & 0 & 1 \end{bmatrix},
    $$
    其中 $\alpha ,\beta ,\gamma \in \mathbb {R}$。矩阵 *A* ^(−1) 是否对所有可能的参数值都存在？

36. ∗2.36. 计算大小为 *n* × *n* 的矩阵 *G* [*n*] 的逆矩阵，其中 $n\geqslant 2$：
    ![](img/480021_1_En_2_Equ83_HTML.png)
    (2.81)

37. 2.37.
    **希尔伯特矩阵** *H* = (*h* [*ij*]) 的元素由规则 $h_{ij}=\dfrac {1}{i+j-1}$ 定义，其中 *i*, *j* = 1, 2, …, *n*。
    使用 Python，计算 *n* = 6, 7, 8 时的 *H* ^(−1)、*H* ⋅ *H* ^(−1) 和 *H* ^(−1) ⋅ *H*。

38. ∗2.38. 求以下矩阵的逆矩阵：
    ![](img/480021_1_En_2_Equs_HTML.png)
    其中 *λ* 是某个实数。



39. 2.39. 利用数学归纳法，证明**矩阵乘积求逆公式**：
    $$(A_1A_2\dots A_{n-1}A_n)^{-1} = A_n^{-1}A_{n-1}^{-1}\dots A_2^{-1}A_1^{-1}.$$

40. 2.40. 求解矩阵方程：
    1. (1)
       $$\begin{bmatrix}2 & 1 \\ 0 & 2\end{bmatrix}\cdot X=\begin{bmatrix}-6 & 4 \\ 2 & 1\end{bmatrix};$$
    2. (2)
       $$\begin{bmatrix}-1 & 1 & 1 \\ 0 & 2 & 2 \\ 0 & 2 & 3\end{bmatrix} \cdot X=\begin{bmatrix}-2 & 1 & 1 \\ -1 & 0 & 2\\ -1 & -2 & 0\end{bmatrix};$$
    3. (3)
       $$X\cdot \begin{bmatrix}1 & 10 & -3 \\ -3 & 6 & 2 \\ 2 & 6 & -3\end{bmatrix}=\begin{bmatrix}0 & -1 & 2 \\ -1 & -2 & -2 \\ 0 & 1 & 10\end{bmatrix};$$
    4. (4)
       $$\begin{bmatrix}2 & 3 \\ -3 & 2\end{bmatrix}\cdot X\cdot \begin{bmatrix}1 & 7\\5 & 4\end{bmatrix}=\begin{bmatrix}1 & -1\\ 0 & 1\end{bmatrix}.$$

41. 2.41. 假设 *a* 是任意实数，计算矩阵的幂：
    $$\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & a & 1 \end{bmatrix}^{256}.$$

42. ∗2.42. 计算矩阵的幂：
    $$\begin{bmatrix} 1 & 0 & 0 \\ g & 1 & 0 \\ h & 0 & 1 \end{bmatrix}^{512},$$
    其中常数 $g,h\in \mathbb{R}$。

43. 2.43. 利用数学归纳法，证明矩阵 $\mathcal{F}=\begin{bmatrix}0 & 1\\ 1 & 1\end{bmatrix}$ 的 *n* 次幂具有如下形式
    $$\mathcal{F}^n= \begin{bmatrix} F_{n-1} & F_n \\ F_n & F_{n+1} \end{bmatrix}$$
    对所有自然数 *n* > 1 成立，其中 *F* [*n*] 是斐波那契数（定义见第 67 页问题 **2.11**）。

44. 2.44. 计算上三角矩阵的 *n* 次幂
    $$A=\begin{bmatrix}1 & \alpha & \gamma \\ 0 & 1 & \beta \\ 0 & 0 & 1\end{bmatrix},$$
    其中 *α*, *β*, $\gamma \in \mathbb{R}$。

45. 2.45. 计算函数矩阵的 *q* 次幂
    $$U(\varphi)= \begin{bmatrix} \cos\varphi & \sin\varphi \\ -\sin\varphi & \cos\varphi \end{bmatrix}$$
    对所有整数 $q\in \mathbb{Z}$。

46. 2.46. 已知矩阵 *A* 和 *B* 的交换子是单位矩阵：[*A*, *B*] = *I*。计算 [*A*, *B* ^(*q*)]，其中参数 $q\in \mathbb{Z}$ 取所有整数值。

47. 2.47. 计算函数 *f*(*x*) = *x* ² − 3*x* + 2 的值，其中自变量取矩阵 *A*，且
    1. (1)
       $A=\begin{bmatrix}1 & 0 \\ 0 & 1\end{bmatrix}$;
    2. (2)
       $A=\begin{bmatrix}1 & -2 \\ -3 & 1\end{bmatrix}$。

48. 2.48. 计算函数 *g*(*x*) = *x* ³ + *x* − 3 的值，其中自变量取矩阵 *A*，且
    1. (1)
       $A=\begin{bmatrix}1 & 0 & 0\\ 1 & 1 & 0\\ 1 & 1 & 1\end{bmatrix}$;
    2. (2)
       $A=\begin{bmatrix}-2 & 1 & 0\\ 3 & -1 & 1\\ 2 & 1 & 0\end{bmatrix}$。

49. 2.49. 计算分式有理函数 *g*(*A*) 的值，其中 $g(x)=\dfrac {x³+x²-3x-5}{x³-5x-2}$，且
    1. (1)
       $A=\begin{bmatrix}2 & 0 & 0\\ 0 & -4 & 0\\ 0 & 0 & 1\end{bmatrix}$;
    2. (2)
       $A=\begin{bmatrix}1 & 1 & 0\\ 0 & 1 & 0\\ 0 & 1 & 1\end{bmatrix}$。

50. 2.50. 证明等式
    $$\exp\! \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} \cos 1 & -\sin 1 \\ \sin 1 & \cos 1 \end{bmatrix}$$
    成立。

51. 2.51. 求 *e* ^(*A*)，其中
    1. (1)
       $A=\begin{bmatrix}1 & 0 & 0\\ 0 & 1 & 0\\ 0 & 0 & 0\end{bmatrix}$;
    2. (2)
       $A=\begin{bmatrix}0 & 1 & 0\\ 0 & 0 & 1\\ 0 & 0 & 0\end{bmatrix}$。

52. ∗2.52. 求 *e* ^(*A*)，其中
    1. (1)
       $A=\begin{bmatrix}1 & 0 & 1\\ 0 & 1 & 0\\ 0 & 0 & 1\end{bmatrix}$;
    2. (2)
       $A=\begin{bmatrix}1 & 0 & 1\\ 1 & 1 & 1\\ 0 & 0 & 1\end{bmatrix}$。

53. 2.53. 对于上一题中指定的矩阵，计算 $\ln A$。

54. ∗2.54. 证明对于可交换矩阵，和的指数等于各加数指数的乘积：
    $$\exp(A+B)=\exp(A)\exp(B).$$

55. 2.55. 证明当 *t* → 0 时，$\exp (tA)=I+tA+O(t²)$。

56. 2.56. 考虑所有可能的 3 × 3 矩阵，这些矩阵不包含零列。列举此类矩阵两两不同的阶梯形。

57. 2.57. 对阶梯形矩阵的元素进行哪些初等运算能保持其阶梯形？




## 58. 2.58. 求下列矩阵的秩：

![ $$\displaystyle \begin{aligned} \mbox{(1) } A= \begin{bmatrix} 1 &amp; 2 &amp; -4 &amp; 3 &amp; -2\\ -1 &amp; 3 &amp; -6 &amp; -2 &amp; 4\\ 2 &amp; -1 &amp; 2 &amp; 5 &amp; 6 \end{bmatrix};\;\; \mbox{(2) } A= \begin{bmatrix} 2 &amp; -4 &amp; 3 &amp; 1 &amp; 0\\ 1 &amp; -2 &amp; 1 &amp; -4 &amp; 2\\ 0 &amp; 1 &amp; -1 &amp; 3 &amp; 1\\ 4 &amp; -7 &amp; 4 &amp; -4 &amp; 5 \end{bmatrix}; \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equw.png)

![ $$\displaystyle \begin{aligned} \mbox{(3) } A= \begin{bmatrix} 1 &amp; 2 &amp; 1 &amp; 3\\ 4 &amp; -1 &amp; -5 &amp; -6\\ 1 &amp; -3 &amp; -4 &amp; -7\\ 2 &amp; 1 &amp; -1 &amp; 0 \end{bmatrix};\;\; \mbox{(4) } A= \begin{bmatrix} 0 &amp; 2 &amp; -4 \\ -1 &amp; -4 &amp; -5 \\ 3 &amp; 1 &amp; 7 \\ 0 &amp; 5 &amp; -10\\ 2 &amp; 3 &amp; 0 \end{bmatrix}; \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equx.png)

![ $$\displaystyle \begin{aligned} \mbox{(5) } A= \begin{bmatrix} 3 &amp; 5 &amp; 7\\ 1 &amp; 2 &amp; 3\\ 1 &amp; 3 &amp; 5 \end{bmatrix};\;\; \mbox{(6) } A= \begin{bmatrix} 4 &amp; 3 &amp; 2 &amp; 2\\ 0 &amp; 2 &amp; 1 &amp; 1\\ 0 &amp; 0 &amp; 3 &amp; 3 \end{bmatrix}; \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equy.png)

![ $$\displaystyle \begin{aligned} \mbox{(7) } A= \begin{bmatrix} 1 &amp; -1 &amp; 2 &amp; 4 &amp; 3\\ -2 &amp; 1 &amp; 5 &amp; 2 &amp; 6\\ 2 &amp; -1 &amp; 4 &amp; 7 &amp; 2 \end{bmatrix};\;\; \mbox{(8) } A= \begin{bmatrix} 1 &amp; 3 &amp; 5 &amp; -1\\ 2 &amp; -1 &amp; -3 &amp; 4\\ 5 &amp; 1 &amp; -1 &amp; 7\\ 7 &amp; 7 &amp; 9 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equz.png)

## 59. 2.59. 利用加边子式法，求矩阵 `Λ` 的秩可能取到的最大值

![ $$\displaystyle \begin{aligned} \Lambda = \begin{bmatrix} \beta - \gamma &amp; 0 &amp; \gamma &amp; -\beta \\ \gamma - \alpha &amp; -\gamma &amp; 0 &amp; \alpha \\ \alpha - \beta &amp; \beta &amp; -\alpha &amp; 0 \end{bmatrix}, \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equaa.png)

其中 `α`、`β` 和 `γ` 是实常数。

## 60. ∗2.60. 对于实参数 `λ` 的所有可能取值，求下列矩阵的秩：

1.  (a)

    ![ $$\begin {bmatrix}1 &amp; \lambda &amp; 0\\ 1 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1\end {bmatrix};$$ ](img/480021_1_En_2_Chapter_TeX_IEq100.png)

2.  (b)

    ![ $$\begin {bmatrix}1-\lambda &amp; 0 &amp; 0\\ 0 &amp; 2-\lambda &amp; 0\\ 0 &amp; 0 &amp; 3-\lambda \end {bmatrix};$$ ](img/480021_1_En_2_Chapter_TeX_IEq101.png)

3.  (c)

    ![ $$\begin {bmatrix}1 &amp; 2 &amp; -3\\ -1 &amp; 2-\lambda &amp; 10\\ -1 &amp; 0 &amp; 3-\lambda \end {bmatrix};$$ ](img/480021_1_En_2_Chapter_TeX_IEq102.png)

4.  (d)

    ![ $$\begin {bmatrix}-\lambda &amp; 1 &amp; 1\\ 0 &amp; 1-\lambda &amp; 1\\ 0 &amp; 0 &amp; 2-\lambda \end {bmatrix};$$ ](img/480021_1_En_2_Chapter_TeX_IEq103.png)

5.  (e)

    ![ $$\begin {bmatrix}1 &amp; -6 &amp; -5\\ -1 &amp; 2-\lambda &amp; 5\\-1 &amp; 6 &amp; 1-\lambda \end {bmatrix};$$ ](img/480021_1_En_2_Chapter_TeX_IEq104.png)

6.  (f)

    ![ $$\begin {bmatrix}1-\lambda &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 2-\lambda &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 3-\lambda &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 4-\lambda \end {bmatrix};$$ ](img/480021_1_En_2_Chapter_TeX_IEq105.png)

7.  (g)

    ![ $$\begin {bmatrix}1-\lambda &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 1+\lambda &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 2-\lambda &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 2+\lambda \end {bmatrix};$$ ](img/480021_1_En_2_Chapter_TeX_IEq106.png)

8.  (h)

    ![ $$\begin {bmatrix}1+\lambda &amp; 2 &amp; 0 &amp; 4\\ 1 &amp; 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 2+\lambda &amp; -1\\ 1 &amp; 0 &amp; 2 &amp; 1\end {bmatrix};$$ ](img/480021_1_En_2_Chapter_TeX_IEq107.png)

9.  (i)

    ![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq108_HTML.gif](img/480021_1_En_2_IEq108_HTML.gif)

## 答案与解答

### 1. 2.1

*解答。*

当 `n` = 3 时，我们有 3! = 1 ⋅ 2 ⋅ 3 = 6 个排列：

![ $$\displaystyle \begin{aligned} k_1=1,k_2=2,k_3=3;&amp;\quad k_1=1,k_2=3,k_3=2;\quad k_1=2,k_2=1,k_3=3;\\ k_1=2,k_2=3,k_3=1;&amp;\quad k_1=3,k_2=1,k_3=2;\quad k_1=3,k_2=2,k_3=1\. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equab.png)

因此，`det A` 中的求和将包含 6 项，其中一半取正号，另一半取负号：

![ $$\displaystyle \begin{aligned} \det A &amp;= \sum _{\text{perm}} (-1)^{\sigma } a_{1k_1}a_{2k_2}a_{3k_3}\\ &amp;=(-1)⁰a_{11}a_{22}a_{33}+(-1)¹a_{11}a_{23}a_{32}+(-1)¹a_{12}a_{21}a_{33}\\ &amp;\quad +(-1)²a_{12}a_{23}a_{31}+(-1)²a_{13}a_{21}a_{32}+(-1)³a_{13}a_{22}a_{31}\\ &amp;=a_{11}a_{22}a_{33}+a_{12}a_{23}a_{31}+a_{13}a_{21}a_{32}\\ &amp;\quad -a_{13}a_{22}a_{31}-a_{12}a_{21}a_{33}-a_{11}a_{23}a_{32}. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equac.png)

当然，所得公式符合定义 (2.3)。

### 2. 2.2

*答案：* 逆序数等于 10。

### 3. 2.3

*解答。*

排列的第一个元素等于 `n`，它与每个元素 `n` − 1, `n` − 2, …, 1 配对形成 `n` − 1 个逆序。排列的第二个元素 `n` − 1 与剩余元素形成 `n` − 2 个逆序。容易看出，排列中等于 `k`（其中 `1 ⩽ k ⩽ n`）的元素形成 `k` − 1 个逆序。因此，排列 (`n`, `n` − 1, …, 2, 1) 中的总逆序数等于和 `∑ k=1 n k = n(n-1)/2`。

### 4. 2.4

*答案：*

1.  (1)

    `n(n-1)/2`；

2.  (2)

    `n(n+1)/2`。

### 5. 2.5

*解答。*

公式 (2.5) 中的项 `a [n1] a [n−1,2]…a [2,n−1] a [1n]` 被赋予符号 (−1)^(σ) = (−1)^(n(n−1)∕2)，因为排列 (`n`, `n` − 1, …, 2, 1) 中的逆序数等于 σ = n(n − 1)∕2（参见问题 2.3）。

*注。* 利用“向下取整”函数 ⌊x⌋——小于或等于参数 x 的最大整数，即

![ $$ \lfloor x\rfloor =\max (n\in \mathbb {Z},\; n\leqslant x), $$ ](img/480021_1_En_2_Chapter_TeX_IEq114.png)

答案可以写成更紧凑的形式：(−1)^(σ) = (−1)^(⌊n∕2⌋)。

### 6. 2.6

*解答。*

1.  (1) 使用三角形法则，根据公式 (2.3) 计算行列式。

    ![ $$\displaystyle \begin{aligned} \begin{vmatrix} 3 &amp; -2 &amp; 1\\ -2 &amp; 1 &amp; 3\\ 2 &amp; 0 &amp; -2 \end{vmatrix}&amp;= 3\cdot 1\cdot (-2) + (-2)\cdot 3\cdot 2 + 1\cdot (-2)\cdot 0 \\ &amp;\quad -1\cdot 1\cdot 2 - (-2)\cdot (-2)\cdot (-2) - 3\cdot 3\cdot 0 = -12\. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equad.png)




2.  (2)按第一行展开行列式：
    ```
    \begin{vmatrix} 1 & 2 & 0\\ 0 & 1 & 3\\ 5 & 0 & -1 \end{vmatrix}
    = 1 \begin{vmatrix} 1 & 3\\ 0 & -1 \end{vmatrix}
    -2 \begin{vmatrix} 0 & 3\\ 5 & -1 \end{vmatrix}
    +0 \begin{vmatrix} 0 & 1 \\ 5 & 0 \end{vmatrix}
    = 1\cdot (1\cdot (-1) - 0\cdot 3) - 2 \cdot (0\cdot (-1) - 3\cdot 5) + 0\cdot (0\cdot 0 - 5\cdot 1)
    = -1 + 30 = 29 .
    ```

3.  (3)按第一行展开行列式：
    ```
    \begin{vmatrix} 2 & 0 & 5\\ 1 & 3 & 16\\ 0 & -1 & 10 \end{vmatrix}
    = 2\cdot (3\cdot 10 - (-1)\cdot 16) - 0\cdot (1\cdot 10 - 0\cdot 16)
    + 5\cdot ((-1)\cdot 1 - 0\cdot 3)
    = 92 - 5 = 87 ;
    ```

4.  (4)展开行列式，例如按第三行展开：
    ```
    \begin{vmatrix} 2 & -1 & 3\\ -2 & 3 & 2\\ 0 & 2 & 5 \end{vmatrix}
    = 0\cdot (3\cdot 3 - (-1)\cdot 2) - 2\cdot (2\cdot 2 - (-2)\cdot 3)
    +5\cdot (2\cdot 3 - (-2)\cdot (-1))= -20 + 20 = 0.
    ```

5.  (5)按第一行展开行列式：
    ```
    \begin{vmatrix} 2 & 1 & 0\\ 1 & 0 & 3\\ 0 & 5 & -1 \end{vmatrix}
    = 2\cdot (0\cdot (-1) - 5\cdot 3) - 1\cdot (1\cdot (-1) - 0\cdot 3) + 0\cdot (1\cdot 5 - 0\cdot 0)
    = -30 + 1 = -29.
    ```

6.  (6)下三角矩阵的行列式等于其对角线元素的乘积：
    ```
    \begin{vmatrix} 2 & 0 & 0\\ 3 & 3 & 0\\ 4 & 4 & 4 \end{vmatrix} = 2\cdot 3\cdot 4 = 24.
    ```

## 2.7 *解答。*

(a)按第一行展开行列式：
```
\begin{vmatrix} -3 & 0 & 0 & 0\\ 2 & 2 & 0 & 0\\ 1 & 3 & -1 & 0\\ -1 & 5 & 3 & 5 \end{vmatrix}
= -3 \cdot \begin{vmatrix} 2 & 0 & 0\\ 3 & -1 & 0\\ 5 & 3 & 5 \end{vmatrix}
- 0 \cdot \begin{vmatrix} 2 & 0 & 0\\ 1 & -1 & 0\\ -1 & 3 & 5 \end{vmatrix}
+ 0 \cdot \begin{vmatrix} 2 & 2 & 0\\ 1 & 3 & 0\\ -1 & 5 & 5 \end{vmatrix}
-0 \cdot \begin{vmatrix} 2 & 2 & 0\\ 1 & 3 & -1\\ -1 & 5 & 3 \end{vmatrix}
=-3\cdot (-10+0+0-0-0-0)-0+0-0=30.
```

注意原矩阵是下三角矩阵，因此其行列式可以用更简单的方法计算，即对角线元素的乘积：Δ = (−3) ⋅ 2 ⋅ (−1) ⋅ 5 = 30。

(b)按第一列展开行列式：
```
\begin{vmatrix} 2 & -1 & 3 & 4\\ 0 & -1 & 5 & -3\\ 0 & 0 & 5 & -3\\ 0 & 0 & 0 & 2 \end{vmatrix}
= 2 \cdot \begin{vmatrix} -1 & 5 & -3\\ 0 & 5 & -3\\ 0 & 0 & 2 \end{vmatrix}
- 0 \cdot \begin{vmatrix} -1 & 3 & 4\\ 0 & 5 & -3\\ 0 & 0 & 2 \end{vmatrix}
+ 0 \cdot \begin{vmatrix} -1 & 3 & 4\\ -1 & 5 & -3\\ 0 & 0 & 2 \end{vmatrix}
-0 \cdot \begin{vmatrix} -1 & 3 & 4\\ -1 & 5 & -3\\ 0 & 5 & -3 \end{vmatrix}
=2\cdot (-10+0+0-0-0-0)-0+0-0=-20.
```

如果我们注意到该矩阵是上三角矩阵，则可以更快地得到结果。此时 Δ = 2 ⋅ (−1) ⋅ 5 ⋅ 2 = −20。

(c)按第一行展开行列式：
```
\begin{vmatrix} 2 & -1 & 1 & 0\\ 0 & 1 & 2 & -1\\ 3 & -1 & 2 & 3\\ 3 & 1 & 6 & 1 \end{vmatrix}
= 2 \cdot \begin{vmatrix} 1 & 2 & -1\\ -1 & 2 & 3\\ 1 & 6 & 1 \end{vmatrix}
- (-1) \cdot \begin{vmatrix} 0 & 2 & -1\\ 3 & 2 & 3\\ 3 & 6 & 1 \end{vmatrix}
+ 1 \cdot \begin{vmatrix} 0 & 1 & -1\\ 3 & -1 & 3\\ 3 & 1 & 1 \end{vmatrix}
-0 \cdot \begin{vmatrix} 0 & 1 & 2\\ 3 & -1 & 2\\ 3 & 1 & 6 \end{vmatrix}
=2\cdot (2+6+6+2-18+2)-(-1)\cdot (0+18-18+6-0-6)+1\cdot (0+9-3-3-0-3)-0=0.
```

## 2.8 *解答。*

将行列式记为 Δ，并按第一行展开。我们将对得到的三阶行列式按第一行或按全为 1 的行（如果存在）展开：
```
\Delta
= x \begin{vmatrix} x & 1 & 1\\ 1 & x & 1\\ 1 & 1 & x\\ \end{vmatrix}
- \begin{vmatrix} 1 & 1 & 1\\ 1 & x & 1\\ 1 & 1 & x\\ \end{vmatrix}
+ \begin{vmatrix} 1 & x & 1\\ 1 & 1 & 1\\ 1 & 1 & x\\ \end{vmatrix}
- \begin{vmatrix} 1 & x & 1\\ 1 & 1 & x\\ 1 & 1 & 1\\ \end{vmatrix}
=x\big (x(x²-1)-(x-1)+(1-x)\big )-\big ((x²-1)-(x-1)+(1-x)\big )
+\big (-(x²-1)+(x-1)-(1-x)\big )-\big ((x²-1)-(x-1)+(1-x)\big )
=x(x³-3x+2)-3(x²-2x+1)=x(x-1)(x²+x-2)-3(x-1)²
=(x-1)(x³+x²-5x+3)=(x-1)³(x+3).
```

因此，方程 Δ = 0 的根为 *x* = 1 和 *x* = −3。

## 2.9 *解答。*

对行列式施加以下等价变换：从第二行开始的每一行减去第一行。结果得到一个上三角矩阵的行列式：
```
\begin{vmatrix} 1 & 1 & 1 & \dots & 1 & 1\\ 0 & 1 & 0 & \dots & 0 & 0\\ 0 & 0 & 2 & \dots & 0 & 0\\ 0 & 0 & 0 & \dots & 0 & 0\\ 0 & 0 & 0 & \dots & p-1 & 0\\ 0 & 0 & 0 & \dots & 0 & p \end{vmatrix}.
```

这样的行列式等于矩阵对角线元素的乘积：1 ⋅ 1 ⋅ 2…(*p* − 1) ⋅ *p* = *p*!。

## 2.10 *解答。*



1.  (a)将矩阵 `Q` 的行列式记为 `$$\mathcal {Q}_n$$`，并写出其显式形式：
    ![](img/480021_1_En_2_Equao_HTML.png)
    让我们按第一行展开，随后将得到的 `(n − 1) × (n − 1)` 阶行列式按第一列展开：
    ![](img/480021_1_En_2_Equap_HTML.png)
    注意，问题已简化为计算变量 `$$\mathcal {Q}_{n-2}$$`。对于矩阵阶数的最小可能值 `n = 1` 和 `n = 2`，我们有
    `$$\displaystyle \begin{aligned} \mathcal{Q}_1 = \det [0] = 0,\quad \mathcal{Q}_2 = \det \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}=-1\. \end{aligned}$$`
    于是，得到递推关系：
    `$$\displaystyle \begin{aligned} \begin{cases} \mathcal{Q}_n = -\mathcal{Q}_{n-2},\\ \mathcal{Q}_1 = 0,\;\mathcal{Q}_2 = -1\. \end{cases} \end{aligned}$$`
    通过数学归纳法，我们可以证明其解 `$$\mathcal {Q}_n$$` 的形式为：
    `$$\displaystyle \begin{aligned} \mathcal{Q}_n= \begin{cases} (-1)^{n/2}, & \text{ if }n\text{ is even},\\ 0, & \text{ if }n\text{ is odd}. \end{cases} \end{aligned}$$`

2.  (b)使用拉普拉斯方法，类似于 (a) 项，我们得到递推关系：
    `$$\displaystyle \begin{aligned} \begin{cases} \mathcal{Q}_n = \mathcal{Q}_{n-2},\\ \mathcal{Q}_1 = 0,\;\mathcal{Q}_2 = 1\. \end{cases} \end{aligned}$$`
    其解，借助数学归纳法容易证明，形式为：
    `$$\displaystyle \begin{aligned} \mathcal{Q}_n = \dfrac{1}{2}\big (1+(-1)^n\big ). \end{aligned}$$`

## 2.11

*解。*

将谓词“`F [n+1] = D(n)`”记为 `P(n)`，其中 `D(n)` 是行列式 (2.73)。让我们使用数学归纳法。

**基础步骤**

对于 `n = 1` 和 `n = 2`，我们有
`$$\displaystyle \begin{aligned} F_2= \begin{vmatrix} 1 & 1\\ -1 & 1 \end{vmatrix}\text{---成立,}\quad F_3= \begin{vmatrix} 1 & 1 & 0\\ -1 & 1 & 1\\ 0 & -1 & 1 \end{vmatrix}\text{---成立.} \end{aligned}$$`

**归纳步骤**

假设对于 `k = 1, 2, …`，命题 `P(k)` 成立。

证明这蕴含 `P(k + 1)` 成立。

事实上，将行列式 `D(n + 1)` 按第一行展开，我们得到
`$$\displaystyle \begin{aligned} D_{n+1}=D_{n}+D_{n-1}. \end{aligned}$$`

根据归纳假设 `D(n) = F [n+1]`，`D(n − 1) = F [n]`。

因此，我们得到了真等式 `F [n+2] = F [n+1] + F [n]`。

于是，数学归纳法证明了对于所有自然数 `n`，`F [n+1] = D(n)` 成立。

## 2.12

*解。*

1.  (1)根据 (2.74) 的定义，对于 `n = 2`，我们有
    `$$\displaystyle \begin{aligned} V_n= \begin{vmatrix} 1 & 1\\ a_1 & a_2 \end{vmatrix}=a_2-a_1\. \end{aligned}$$`

2.  (2)
    让我们引入谓词“`$$ V_n = \prod \limits _{\substack {i,j\in [1,n]\\i<j}} (a_j-a_i) $$`”并将其记为 `P(n)`。

**基础步骤**

最小情况 `n = 2` 已在本题的 (1) 项中证明。

**归纳步骤**

假设对于某个自然数 `$$k\geqslant 2$$`，等式 `$$V_k = \prod \limits _{\substack {i,j\in [1,k]\\i<j}} (a_j-a_i)$$` 成立。

证明 `$$V_{k+1} = \prod \limits _{\substack {i,j\in [1,k+1]\\i<j}} (a_j-a_i)$$`。

如下变换 `V [k+1]`：从第 `(k + 1)` 行减去乘以 `a [1]` 的第 `k` 行，然后从第 `k` 行减去同样乘以 `a [1]` 的第 `(k − 1)` 行，依此类推直到第二行：
![](img/480021_1_En_2_Equay_HTML.png)
所得行列式的第一列由零组成，除了左上角等于一的元素。利用这一事实，可以轻松地按第一列展开。将公因子提取到行列式符号外后，我们得到
![](img/480021_1_En_2_Equaz_HTML.png)

最终我们得到了行列式 `V [k]`，根据归纳假设，它等于所有可能的差 `a [j] − a [i]`（其中 `$$1\leqslant i<j \leqslant k$$`）的乘积。

因此，数学归纳法证明了公式 (2.75)。

*注。* 范德蒙德矩阵，即形如
![](img/480021_1_En_2_Equba_HTML.png)
的矩阵，在函数的多项式逼近理论中广泛出现 [11, 58]。

## 2.13

*解。*

当矩阵的任意一行乘以一个实数时，该矩阵的行列式乘以该数。因此，由于矩阵 `A` 的所有元素都乘以 `m`，行列式乘以值
`$$\displaystyle \begin{aligned} \underbrace{m\times m\times \dots \times m}_{n\text{ 次}}. \end{aligned}$$`

于是，对于所有 `$$m\in \mathbb {N}$$`，等式 `$$\det (mA)=m^n\det \,A$$` 成立。

## 2.14

*解。*

该学生是错误的。两个矩阵之和的行列式并不总是等于这两个矩阵行列式之和，以下反例证实了这一点。

考虑一个 `n × n` 的单位矩阵。则不等式成立：
`$$\displaystyle \begin{aligned} \det (I+I)\neq \det \,I+\det \,I, \end{aligned}$$`
因为 `$$\det (I+I)=\det (2I)=2^n$$`（参见问题 **2.13**）。同时，`$$\det \,I+\det \,I=1+1=2\neq \det (I+I)$$`。

## 2.15

*解。*



按公式（2.5）展开行列式包含 5! = 120 个求和项。其中一个形如 `a[15]a[21]a[34]a[42]a[53]` 的求和项包含了所有五个值为 10000 的乘数，其值为 `(-1)^σ * 10000⁵ = (-1)^σ * 10²⁰`。这里 `σ` 是排列 `(5, 1, 4, 2, 3)` 中的逆序数。容易看出，`σ = 6`。

其余 `5! - 1 = 119` 个求和项包含的 10000 乘数不超过三个，因此其绝对值不超过 `10000³ * 1 * 1 = 10¹²`。由此可以得出结论，所考虑的行列式不小于差值 `10²⁰ - 119 * 10¹² > 0`。

因此，该行列式为正。

## 2.16

*解答。*

基于问题 **2.15** 解答中提供的推理，我们得到：此情况下的行列式不超过值

$$
\displaystyle \begin{aligned} (-10^{20}+119\cdot 4\cdot 5\cdot 10^{12}) &lt; 0\. \end{aligned}
$$

因此，该行列式是一个负数。

## 2.17

*答案：*

使用 Python 计算行列式得到以下结果：

$$
\displaystyle \begin{aligned} \begin{vmatrix} 1 &amp; 1 &amp; 1 &amp; 1 &amp; 10⁴ \\ 10⁴ &amp; 1 &amp; 1 &amp; 1 &amp; 1 \\ 1 &amp; 1 &amp; 1 &amp; 10⁴ &amp; 1 \\ 1 &amp; 10⁴ &amp; 1 &amp; 1 &amp; 1 \\ 1 &amp; 1 &amp; 10⁴ &amp; 1 &amp; 1 \end{vmatrix}= 99999990001999850004, \end{aligned}
$$

$$
\displaystyle \begin{aligned} \begin{vmatrix} 1 &amp; 10⁴ &amp; 3 &amp; 4 &amp; 5 \\ 5 &amp; 1 &amp; 2 &amp; 3 &amp; 10⁴ \\ 4 &amp; 5 &amp; 1 &amp; 10⁴ &amp; 3 \\ 3 &amp; 4 &amp; 10⁴ &amp; 1 &amp; 2 \\ 10⁴ &amp; 3 &amp; 4 &amp; 5 &amp; 1 \end{vmatrix}= -99999909053183731167\. \end{aligned}
$$

这些结果当然与问题 **2.15** 和 **2.16** 的解答一致。

## 2.18

*解答。*

回顾组合数学中，从 `n` 个不同元素中选取 `k` 个的组合数（无重复）记为 `C(n, k)` [1, 60]。

为了形成 `k` 阶子式，需要从矩阵中选取 `k` 行和 `k` 列。行可以通过 `C(m, k)` 种方法选取，而列可以通过 `C(n, k)` 种方法选取。应用乘法组合规则，我们得到，总共可以有 `C(m, k) * C(n, k)` 个 `k` 阶子式。

## 2.19

*答案：*

形成子式的行可以使用组合数选取，有 `C(n, k)` 种方法。然后应选取列，使得其编号与所选行的编号不重合。这可以通过 `C(n - k, k)` 种方式完成。根据乘法组合规则，我们总共得到答案：`C(n, k) * C(n - k, k)` 个子式。

## 2.20

*解答。*

考虑大小为 3 × 3 的矩阵 `A`

$$
\displaystyle \begin{aligned} A= \begin{bmatrix} a_{11} &amp; a_{12} &amp; a_{13} \\ a_{21} &amp; a_{22} &amp; a_{23} \\ a_{31} &amp; a_{32} &amp; a_{33} \end{bmatrix} \end{aligned}
$$

并将其行列式写成形式

$$
\displaystyle \begin{aligned} \det A&amp;= a_{11}a_{22}a_{33} + a_{12}a_{23}a_{31} + a_{13}a_{21}a_{32}\notag \\ &amp;\quad -a_{11}a_{23}a_{32} - a_{12}a_{21}a_{33} - a_{13}a_{22}a_{31} \notag \\ &amp;=\alpha +\beta +\gamma \\ &amp;\quad +\delta +\varepsilon +\zeta , \end{aligned}
$$

其中引入了符号 `α = a[11]a[22]a[33]`，`β = a[12]a[23]a[31]`，…，`ζ = -a[13]a[22]a[31]`。变量 `α`，`β`，…，`ζ` 中的每一个都取自集合 `{-1, 1}` 的值。

行列式的六个求和项不可能具有相同的符号。事实上，乘积 `αβγ` 可以表示为矩阵 `A` 的九个元素的乘积：

$$
\displaystyle \begin{aligned} \alpha \beta \gamma = \prod _{i,j=1}³ a_{ij}. \end{aligned}
$$

同时，存在等式

$$
\displaystyle \begin{aligned} \delta \varepsilon \zeta = (-1)³\prod _{i,j=1}³ a_{ij} = -\alpha \beta \gamma \end{aligned}
$$

因此，在 `α`，`β`，…，`ζ` 中存在负的求和项，并且

$$
\displaystyle \begin{aligned} \det A &lt; 6 \end{aligned}
$$

如果行列式的五项具有一种符号，而第六项具有不同的符号，那么

$$
\displaystyle \begin{aligned} \det A \end{aligned}
$$

是一个偶数。那么，

$$
\displaystyle \begin{aligned} \det A&lt;5 \end{aligned}
$$

通过直接计算容易找到，矩阵

![../images/480021_1_En_2_Chapter/480021_1_En_2_Equbj_HTML.png](img/480021_1_En_2_Equbj_HTML.png)

具有

$$
\displaystyle \begin{aligned} \det A = 4 \end{aligned}
$$

最终我们得到：由元素 + 1 和 − 1 组成的 3 × 3 大小矩阵的行列式的最大值等于 4。

## 2.21

*答案：* 2。

## 2.22

*答案：* 行列式将乘以 `(-1)^(⌊n/2⌋)`。

## 2.23

*解答。*

```python
# The number of multiplications
count = 0

def get_determ(A):
    global count
    size = len(A)
    if size == 1:
        return A[0][0]
    elif size == 2:
        count += 2
        return A[0][0] * A[1][1] - A[0][1] * A[1][0]
    else:
        det = 0
        # Expansion over the first row
        for col in range(size):
            minor = [row[:col] + row[col + 1:] for row in (A[1:])]
            det_sign = 1 if col % 2 == 0 else -1
            det += det_sign * A[0][col] * get_determ(minor)
            count += 1
        return det

mas = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
print("det =", get_determ(mas))
print("count =", count)
```

## 2.24

*解答。*

对于大小为 `n × n` 的矩阵，执行 `n` 次递归调用，并执行 `n` 次形如 `a[ij] × A[ij]`，`j = 1, …, n` 的乘法。递归将在 `n = 1` 时退出；此时不执行乘法。因此，总乘法次数满足递推关系：

$$
\displaystyle \begin{aligned} \begin{cases} T(n)=nT(n-1)+n,\quad n&gt;1,\\ T(1)=0\. \end{cases} \end{aligned}
$$

通过代入法求解所得关系，即依次用 `T(n - 2)` 表示 `T(n - 1)`，然后用 `T(n - 3)` 表示 `T(n - 2)`，依此类推：

$$
\displaystyle \begin{aligned} T(n)&amp;=nT(n-1)+n\\ &amp;=n[(n-1)T(n-2)+n-1]+n\\ &amp;=n(n-1)T(n-2)+n(n-1)+n\\ &amp;=n(n-1)[(n-2)T(n-3)+n-2]+n(n-1)+n\\ &amp;=n(n-1)(n-2)T(n-3)+n(n-1)(n-2)+n(n-1)+n. \end{aligned}
$$

类似地继续此过程直到 `T(1) = 0`，我们得到

$$
\displaystyle \begin{aligned} \,T(n)&amp;=n(n-1)(n-2)\dots 2\cdot T(1)\\ &amp;\quad +n(n-1)(n-2)\dots 2+n(n-1)(n-2)\dots 3+\dots +n(n-1)+n\\ &amp;=0+n!+\dfrac{n!}{2!}+\dots +\dfrac{n!}{(n-2)!}+\dfrac{n!}{(n-1)!}\\ &amp;= n!\left [1+\dfrac{1}{2!}+\dots +\dfrac{1}{(n-2)!}+\dfrac{1}{(n-1)!}\right ]= n!\sum _{k=1}^{n-1}\dfrac{1}{k!}. \end{aligned}
$$



可以通过非初等函数为 `T(n)` 写出一个解析表达式，然而，对于所提出的问题，评估函数 `T(n)` 的渐近行为就足够了。

注意当 `n → ∞` 时：
$$
\lim _{n\rightarrow \infty }\sum _{k=1}^{n-1}\dfrac{1}{k!}=\sum _{k=1}^\infty \dfrac{1}{k!}=\sum _{k=0}^\infty \dfrac{1}{k!}-1=e-1,
$$
其中 `e = 2.71828…` 是自然对数的底数。因此我们得到不等式：
$$
n!\leqslant n!\sum _{k=1}^{n-1}\dfrac{1}{k!}\leqslant (e-1)n!,
$$
最终，`T(n) = O(n!)`。

## 2.25

*解答。*

根据上一个问题的结果，`T(n) = n! \sum_{k=1}^{n-1} \frac{1}{k!}`。

让我们展开表达式 `en Γ(n, 1) - n!`，考虑不完全伽马函数的定义：
$$
en\Gamma (n,1)-n!=en\cdot (n-1)!\,e^{-1}\sum \limits _{k=0}^{n-1}\dfrac{1^k}{k!}-n!=n!\sum \limits _{k=0}^{n-1}\dfrac{1}{k!}-n!=n!\sum \limits _{k=1}^{n-1}\dfrac{1}{k!},
$$
这与 `T(n)` 一致。

## 2.26

*解答。*

让我们找出 `N` 个元素的所有排列中包含的逆序总数 `S(N)`。比值 `\frac{S(N)}{N!}` 将等于 `N` 元数组中逆序数的平均值 `A(N)`。

为了计算变量 `S(N)`，假设某个排列 `(a_{i_1}, a_{i_2}, \dots, a_{i_{n-1}}, a_{i_n})` 恰好包含 `σ` 个逆序。

注意在排列 `(a_{i_n}, a_{i_{n-1}}, \dots, a_{i_2}, a_{i_1})` 中，逆序数为 `\frac{N(N-1)}{2} - \sigma`。这意味着这对数组的逆序总数：
$$
(a_{i_1},a_{i_2},\dots ,a_{i_{n-1}},a_{i_n})\text{ 和 } (a_{i_n},a_{i_{n-1}},\dots ,a_{i_2},a_{i_1})
$$
等于 `\sigma + \left(\frac{N(N-1)}{2} - \sigma\right) = \frac{N(N-1)}{2}`。

由于 `N` 元数组只有 `N!` 种排列，因此 `S(N) = \frac{1}{2} N! \times \frac{N(N-1)}{2}`，从而得到逆序数平均值的如下估计：
$$
A(N)=\dfrac{S(N)}{N!}=\dfrac{1}{4}N²+O(N)\;\text{ 当 }\;N\to \infty .
$$

## 2.27

*证明。*

用 `b[ij]` 表示矩阵 `B` 的元素，`1 ≤ i, j ≤ n`。使用引入的符号，我们可以写出矩阵 `I + εB` 由元素 `(δ[ij] + εb[ij])` 构成。

根据定义，变量 `\det(I + εB)` 等于所有可能排列的和：
$$
\det (I+\varepsilon B) = \sum _{\text{perm}}(-1)^{\sigma } (\delta _{1i_1}+\varepsilon b_{1i_1}) (\delta _{2i_2}+\varepsilon b_{2i_2}) \dots (\delta _{ni_n}+\varepsilon b_{ni_n}).
$$
在求和符号下去掉括号，我们得到：
$$
\begin{aligned}
\det (I+\varepsilon B) & = \sum _{\text{perm}}(-1)^{\sigma } (\delta _{1i_1}\delta _{2i_2}\dots \delta _{ni_n}\\
&\quad +\varepsilon b_{1i_1}\delta _{2i_2}\delta _{3i_3}\dots \delta _{ni_n}\\
&\quad +\varepsilon b_{2i_2}\delta _{1i_1}\delta _{3i_3}\dots \delta _{ni_n}\\
&\quad +\varepsilon b_{3i_3}\delta _{1i_1}\delta _{2i_2}\dots \delta _{ni_n}+\cdots \\
&\quad +\varepsilon b_{ni_n}\delta _{1i_1}\delta _{2i_2}\dots \delta _{(n-1)i_{n-1}}\\
&\quad +\varepsilon ²(\dots )+\cdots ).
\end{aligned}
$$
乘积 `\delta_{1i_1} \delta_{2i_2} \dots \delta_{ni_n}` 在 `i[1] = 1`, `i[2] = 2`, …, `i[n] = n` 时等于一，在其他情况下等于零。

进一步，形如：
$$
\varepsilon b_{ki_k}\delta _{1i_1}\delta _{2i_2}\dots \delta _{(k-1)i_{k-1}}\delta _{(k+1)i_{k+1}}\dots \delta _{ni_n}
$$
的乘积简化为项 `εb[kk]`。

这意味着：
$$
\det (I+\varepsilon B) = (-1)^{\sigma _0} \big (1+\varepsilon b_{11}+\varepsilon b_{22}+\dots +\varepsilon b_{nn}+O(\varepsilon ²)\big ),
$$
其中 `σ[0]` 是排列 `(i[1], i[2], …, i[n]) = (1, 2, …, n)` 中的逆序数。

显然 `σ[0] = 0`。

最终我们得到：
$$
\det (I+\varepsilon B) = (-1)^{\sigma _0} \Big (1+\varepsilon \sum \limits _{k=1}^n b_{kk}+O(\varepsilon ²)\Big ) = 1+\varepsilon \,\mathrm{tr}\,B+O(\varepsilon ²).
$$

## 2.28

*答案：* `\det \left( \frac{I}{(I + \varepsilon B)^p} \right) = 1 - p\varepsilon (\mathrm{tr}\,B) + O(\varepsilon²)`。

## 2.29

*证明。*

将矩阵 `M` 表示为 `M = G(I + εG^{-1}H)` 的形式。计算行列式：
$$
\begin{aligned}
\det M & = \det G\det (I+\varepsilon G^{-1}H) \\
& = \det G\,\exp (\mathrm{tr}\,\ln (I+\varepsilon G^{-1}H))= \det G\,\exp \Big (\mathrm{tr}\,\sum _{k=1}^{\infty }\dfrac{(-1)^{k-1}}{k} (\varepsilon G^{-1}H)^k\Big )\\
& = \det G\big (1+\varepsilon \mathrm{tr}\,(G^{-1}H)+\dfrac{1}{2}\varepsilon ² (\mathrm{tr}²\,(G^{-1}H)-\mathrm{tr}\,(G^{-1}H)²)+O(\varepsilon ³)\big ).
\end{aligned}
$$
因此，公式 (2.80) 得证。

## 2.30

*解答。*

矩阵的行列式等于 `\det A = ad - bc`。

计算矩阵 `A` 每个元素的代数余子式：
$$
\begin{aligned}
A_{11}&=(-1)^{1+1}\cdot d = d,\;\; A_{12}=(-1)^{1+2}\cdot c = -c;\\
A_{21}&=(-1)^{2+1}\cdot b = -b,\;\; A_{22}=(-1)^{2+2}\cdot a = a.
\end{aligned}
$$
写出余子式矩阵：
$$
\begin{bmatrix} d & -c\\ -b & a \end{bmatrix}.
$$
那么所求的逆矩阵形式为：
$$
A^{-1}= \dfrac{1}{ad-bc} \begin{bmatrix} d & -b\\ -c & a \end{bmatrix}.
$$

## 2.31

*解答。*



1.  (1) 由于 `det A = -2 ≠ 0`，因此逆矩阵存在。计算矩阵 `A` 各元素的代数余子式：
    `A_{11}=4, A_{12}=-3, A_{21}=-2, A_{22}=1`。
    因此，代数余子式矩阵可以写为：
    `[[4, -3], [-2, 1]]`。
    转置矩阵 `(A_{ij})`：
    `[[4, -3], [-2, 1]]^T = [[4, -2], [-3, 1]]`。
    为了计算 `A^{-1}`，将得到的伴随矩阵除以行列式：
    `A^{-1} = [[4, -2], [-3, 1]] / (-2) = [[-2, 1], [3/2, -1/2]]`。

2.  (2) 由于 `det A = 1 ≠ 0`，因此逆矩阵存在。计算矩阵 `A` 各元素的代数余子式：
    `A_{11} = 7, A_{12}=-5, A_{21} = -4, A_{22}= 3`。
    转置矩阵 `(A_{ij})`：
    `[[7, -5], [-4, 3]]^T = [[7, -4], [-5, 3]]`。
    因此，`A^{-1} = (1 / det A) * [[7, -4], [-5, 3]] = [[7, -4], [-5, 3]]`。

3.  (3) 按第一列展开计算行列式：
    `det A = 3 * det([[-3, 1], [-5, -1]]) - 2 * det([[-4, 5], [-5, -1]]) + 3 * det([[-4, 5], [-3, 1]]) = 24 - 58 + 33 = -1 ≠ 0`。
    计算代数余子式：
    `A_{11} = det([[-3, 1], [-5, -1]]) = 8, A_{12}= 5, A_{13}= -1, A_{21}=-29, A_{22}=-18, A_{23}= 3, A_{31}= 11, A_{32}= 7, A_{33}=-1`。
    得到代数余子式矩阵：
    `[[8, 5, -1], [-29, -18, 3], [11, 7, -1]]`。
    执行转置操作：
    `[[8, 5, -1], [-29, -18, 3], [11, 7, -1]]^T = [[8, -29, 11], [5, -18, 7], [-1, 3, -1]]`。
    通过除以 `det A` 写出逆矩阵：
    `A^{-1} = (1 / det A) * [[8, -29, 11], [5, -18, 7], [-1, 3, -1]] = [[-8, 29, -11], [-5, 18, -7], [1, -3, 1]]`。

4.  (4) 由于 `det A = -3 ≠ 0`，因此 `A^{-1}` 存在。计算代数余子式 `A_{ij}`：
    `A_{11}= 7, A_{12}=-5, A_{13}= 6, A_{21}=-6, A_{22}= 3, A_{23}=-3, A_{31}= 1, A_{32}= 1, A_{33}=-3`。
    逆矩阵为 `A^{-1} = (1 / det A) * [[7, -6, 1], [-5, 3, 1], [6, -3, -3]] = [[-7/3, 2, -1/3], [5/3, -1, -1/3], [-2, 1, 1]]`。

5.  (5) 计算行列式：`det A = -27 ≠ 0`。代数余子式为：
    `A_{11}=-3, A_{12}=-6, A_{13}=-6, A_{21}=-6, A_{22}=-3, A_{23}= 6, A_{31}=-6, A_{32}= 6, A_{33}=-3`。
    计算逆矩阵的元素：
    `A^{-1} = (1 / det A) * [[-3, -6, -6], [-6, -3, 6], [-6, 6, -3]] = (1/9) * [[1, 2, 2], [2, 1, -2], [2, -2, 1]]`。

1.  2.32

    *答案：*
    `[[1, -1/2], [0, 1/2]]; [[1, -1/2, 0], [0, 1/2, -1/3], [0, 0, 1/3]]; [[1, -1/2, 0, 0], [0, 1/2, -1/3, 0], [0, 0, 1/3, -1/4], [0, 0, 0, 1/4]]`。

1.  2.33

    *答案：* `[A, A^{-1}] = [A, A^{-1}] = O`。

1.  2.34 *解答。*

    1.  (1)
        众所周知，当条件 `det A = 0` 满足时，矩阵 `A` 没有逆矩阵。
        计算行列式：`det([[-1, λ, λ], [λ, λ, 0], [6, 4, λ]]) = -λ³ - 3λ² = -λ²(λ + 3)`。
        因此，当 `λ ∈ {0, -3}` 时，矩阵没有逆矩阵。

    2.  (2)
        行列式等于 `-λ³ + 3λ² + λ - 3 = -(λ - 3)(λ - 1)(λ + 1)`。当 `λ ∈ {-1, 1, 3}` 时，矩阵没有逆矩阵。

1.  2.35

    *解答。*
    为了求逆矩阵，计算行列式 `det A`。
    `det A = det([[1, α, 0, 0], [0, 1, β, 0], [0, 0, 1, γ], [0, 0, 0, 1]])`。
    `det A = 1`，因为 `A` 是上三角矩阵，其行列式等于对角线元素的乘积。



求余子式：
![ $$\displaystyle \begin{gathered} A_{11}=1,\;\; A_{12}=0,\;\; A_{13}=0,\;\; A_{14}=0,\\ A_{21}=-\alpha ,\;\; A_{22}=1,\;\; A_{23}=0,\;\; A_{24}=0,\\ A_{31}=\alpha \beta ,\;\; A_{32}=-\beta ,\;\; A_{33}=1,\;\; A_{34}=0,\\ A_{41}=-\alpha \beta \gamma ,\;\; A_{42}=\beta \gamma ,\;\; A_{43}=-\gamma ,\;\; A_{44}=1\. \end{gathered} $$ ](img/480021_1_En_2_Chapter_TeX_Equcm.png)

我们进行转置，得到伴随矩阵：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ -\alpha &amp; 1 &amp; 0 &amp; 0 \\ \alpha \beta &amp; -\beta &amp; 1 &amp; 0 \\ -\alpha \beta \gamma &amp; \beta \gamma &amp; -\gamma &amp; 1 \end{bmatrix}^T = \begin{bmatrix} 1 &amp; -\alpha &amp; \alpha \beta &amp; -\alpha \beta \gamma \\ 0 &amp; 1 &amp; -\beta &amp; \beta \gamma \\ 0 &amp; 0 &amp; 1 &amp; -\gamma \\ 0 &amp; 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equcn.png)

由于行列式等于 1，因此 `A`^(−1) 与伴随矩阵重合：
![ $$\displaystyle \begin{aligned} A^{-1}= \begin{bmatrix} 1 &amp; -\alpha &amp; \alpha \beta &amp; -\alpha \beta \gamma \\ 0 &amp; 1 &amp; -\beta &amp; \beta \gamma \\ 0 &amp; 0 &amp; 1 &amp; -\gamma \\ 0 &amp; 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equco.png)

如上所示，行列式 ![ $$\det \,A$$ ](img/480021_1_En_2_Chapter_TeX_IEq160.png) 不依赖于参数 `α`、`β`、`γ`。因此，矩阵 `A`^(−1) 对于任何值的 ![ $$\alpha ,\beta ,\gamma \in \mathbb {R}$$ ](img/480021_1_En_2_Chapter_TeX_IEq161.png) 都有定义。

## 2.36

*解。*

矩阵 `G`[`n`] = (`g`[`ij`]) 的行列式等于 ![ $$\det \,G_n = (-1)^{n(n-1)/2}$$ ](img/480021_1_En_2_Chapter_TeX_IEq162.png)，因为形如 (2.5) 的求和中的非零乘积等于 `g`[1,`n`] `g`[2,`n`−1]…`g`[`n`,1] = 1，且该乘积的乘子 `σ` 取值为 `σ` = (−1)^(`n`(`n`−1)∕2)（参见问题 **2.5**）。

构造元素 `g`[`ij`] 的余子式矩阵，其中 ![ $$1\leqslant i,j\leqslant n$$ ](img/480021_1_En_2_Chapter_TeX_IEq163.png)。任何等于零的元素的余子式也将等于零。这源于以下事实：在删除非零元素时，相应的子式中会出现零行和零列，而这样的子式等于零。位于副对角线上的任何元素 `g`[`i`,(`n`+1)−`i`] 的子式将等于 ![ $$\det \,G_{n-1}=(-1)^{(n-1)(n-2)/2}$$ ](img/480021_1_En_2_Chapter_TeX_IEq164.png)，因为删除 `g`[`i`,(`n`+1)−`i`] 后，我们将得到大小为 (`n` − 1) × (`n` − 1) 的矩阵 `G`[`n`−1]。

因此，此类元素 `g`[`i`,`n`−`i`] 的余子式等于
![ $$\displaystyle \begin{aligned} (-1)^{i+(n+1-i)}\cdot \det \,G_{n-1}&amp;=(-1)^{n+1}\cdot (-1)^{(n-1)(n-2)/2}\\ &amp; =(-1)^{n(n-1)/2+2}=(-1)^{n(n-1)/2}. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equcp.png)

因此，余子式矩阵等于原始矩阵 `G`[`n`] 乘以 (−1)^(`n`(`n`−1)∕2)。

容易看出，转置不改变所得矩阵。最后一步——将伴随矩阵除以行列式 ![ $$\det \,G_n=(-1)^{n(n-1)/2}$$ ](img/480021_1_En_2_Chapter_TeX_IEq165.png)。最终我们得到 `G` 的逆矩阵与其自身重合：对于所有值的 ![ $$n\geqslant 2$$ ](img/480021_1_En_2_Chapter_TeX_IEq166.png)，`G`^(−1) ≡ `G`。

## 2.37

*解。*

让我们提供一个用 Python 解决该问题的代码。

```python
import numpy as np

def get_Hilbert_matrix(n):
    return np.matrix([[ 1 / (i + j - 1)
        for j in range(1, n + 1)] for i in range(1, n + 1)])

matrix = get_Hilbert_matrix(6)
inversed = np.linalg.inv(matrix)
hh1 = np.matmul(matrix, inversed)
h1h = np.matmul(inversed, matrix)
print(matrix)
print(inversed)
print(hh1)
print(h1h)
```

使用 Python 计算的矩阵 `H` ⋅ `H`^(−1) 和 `H`^(−1) ⋅ `H` 的元素与单位矩阵的差值，对于 `n` = 6 约为 ∼ 10^(−10)，对于 `n` = 8 约为 ∼ 10^(−7)，对于 `n` = 7 约为 ∼ 10^(−8)。（此处，符号 ∼ 表示数量级相等。）

因此，希尔伯特矩阵展示了在实数计算中机器误差的累积 [58]。这些矩阵经常用于测试数值算法。

矩阵 `H`^(−1) 可以用显式形式找到；`h`[`ij`] 的解析表示见 [40]。这个问题的一个有趣特点是逆矩阵的元素是整数。

## 2.38

*解。*

该矩阵是一个上三角矩阵，其行列式等于主对角线上元素的乘积，即等于 1。

构造余子式矩阵。主对角线上所有单位元素的余子式将等于 1。在删除除主对角线下方对角线上的所有零后，会出现具有成比例行的矩阵，因此它们的子式将等于零。那些位于主对角线下方对角线上的零，其余子式将具有值 (−`λ`)。此类元素的和 `i` + `j` 总是奇数，因为它们位于主对角线下方，并且在删除它们后，我们得到一个上三角矩阵，其主对角线上有一个元素 `λ` 和其他单位元素。删除任何次幂（零次幂除外）的 `λ` 后，我们得到一个主对角线上为零和单位元素的上三角矩阵。因此，在这种情况下，子式和余子式都等于零。

最后，执行转置操作，我们得到逆矩阵：
![../images/480021_1_En_2_Chapter/480021_1_En_2_Equcq_HTML.png](img/480021_1_En_2_Equcq_HTML.png)

## 2.39

*解。*

让我们使用数学归纳法。

### 基础步骤

对于最小的自然数 `n` = 1，我们有
![ $$\displaystyle \begin{aligned} (A_1)^{-1}=A_1^{-1}\text{ is true}. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equcr.png)

### 归纳步骤

假设对于 `n` = `k`，等式
![ $$\displaystyle \begin{aligned} (A_1A_2\dots A_{k-1}A_k)^{-1} = A_k^{-1}A_{k-1}^{-1}\dots A_2^{-1}A_1^{-1} \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equcs.png)
成立。那么我们应该证明对于 `n` = `k` + 1，以下等式成立：
![ $$\displaystyle \begin{aligned} (A_1A_2\dots A_{k+1-1}A_{k+1})^{-1} = A_{k+1}^{-1}A_{k+1-1}^{-1}\dots A_2^{-1}A_1^{-1}. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equct.png)

将表达式 ![ $$A_k^{-1}\dots A_1^{-1}$$ ](img/480021_1_En_2_Chapter_TeX_IEq167.png) 记为 `B`，则：
![ $$\displaystyle \begin{aligned} (BA_{k+1})^{-1} = A_{k+1}^{-1}B^{-1} = A_{k+1}^{-1}(A_{k}^{-1}A_{k-1}^{-1}\dots A_1^{-1}). \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equcu.png)

因此，根据数学归纳法，对于所有值的 ![ $$\forall n\in \mathbb {N}$$ ](img/480021_1_En_2_Chapter_TeX_IEq168.png)，恒等式
![ $$\displaystyle \begin{aligned} (A_1A_2\dots A_{n-1}A_n)^{-1} = A_n^{-1}A_{n-1}^{-1}\dots A_2^{-1}A_1^{-1} \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equcv.png)

成立。

## 2.40

*解。*

1.  (1)




## 矩阵求逆与矩阵方程

### 1. (1)

求矩阵 `A = [[2, 1], [0, 2]]` 的逆矩阵。

其行列式 `det A = 4`，余子式矩阵为 `[[2, 0], [-1, 2]]`，逆矩阵为 `A^{-1} = [[1/2, -1/4], [0, 1/2]]`。

通过将 `A^{-1}` 与矩阵 `B = [[-6, 4], [2, 1]]` 相乘，我们得到矩阵 `X`：

```
X = [[1/2, -1/4], [0, 1/2]] * [[-6, 4], [2, 1]] = [[-7/2, 7/4], [1, 1/2]] = (1/4) * [[-14, 7], [4, 2]].
```

### 2. (2)

求矩阵 `A = [[-1, 1, 1], [0, 2, 2], [0, 2, 3]]` 的逆矩阵。

行列式 `det A = -2`。

矩阵 `A` 的逆矩阵 `A^{-1}`：

```
A^{-1} = [[-1, 1/2, 0], [0, 3/2, -1], [0, -1, 1]].
```

将矩阵 `A` 的逆矩阵与矩阵 `B = [[-2, 1, 1], [-1, 0, 2], [-1, -2, 0]]` 相乘：

```
X = A^{-1}B = [[-1, 1/2, 0], [0, 3/2, -1], [0, -1, 1]] * [[-2, 1, 1], [-1, 0, 2], [-1, -2, 0]] = (1/2) * [[3, -2, 0], [-1, 4, 6], [0, -4, -4]].
```

### 3. (3)

通过将方程 `X * A = B` 的两边右乘 `A^{-1}`，我们得到方程的解。

为此，先求矩阵 `A` 的逆矩阵：

```
A^{-1} = (1/10) * [[-30, 12, 38], [-5, 3, 7], [-30, 14, 36]].
```

计算未知矩阵 `X = B * A^{-1}` 的元素：

```
X = [[0, -1, 2], [-1, -2, -2], [0, 1, 10]] * (1/10) * [[-30, 12, 38], [-5, 3, 7], [-30, 14, 36]] = (1/10) * [[-55, 25, 65], [100, -46, -124], [-305, 143, 367]].
```

### 4. (4)

从方程 `A * X * B = C` 中，通过公式 `X = A^{-1} * C * B^{-1}` 求未知矩阵 `X`。

我们有：

```
A^{-1} = (1/13) * [[2, -3], [3, 2]], B^{-1} = (1/31) * [[-4, 7], [5, -1]].
```

按以下顺序依次进行乘法运算：`(A^{-1} * C) * B^{-1}`。

将矩阵 `A` 的逆矩阵与矩阵 `C` 相乘：

```
A^{-1}C = (1/13) * [[2, -3], [3, 2]] * [[1, -1], [0, 1]] = (1/13) * [[2, -5], [3, -1]].
```

最后，将乘积 `A^{-1}C` 与矩阵 `B` 的逆矩阵相乘：

```
X = (1/13) * [[2, -5], [3, -1]] * (1/31) * [[-4, 7], [5, -1]] = (1/403) * [[-33, 19], [-17, 22]].
```

### 5. 2.41

*答案：* `[[1, 0, 0], [0, 1, 0], [0, 256a, 1]]`。

### 6. 2.42

*解答。*

计算矩阵 `A = [[1, 0, 0], [g, 1, 1], [h, 0, 1]]` 的前几个幂次（即第二、第三、第四和第五次幂），我们得到：

```
A² = [[1, 0, 0], [2g + h, 1, 2], [2h, 0, 1]], A³ = [[1, 0, 0], [3g + 3h, 1, 3], [3h, 0, 1]],
A⁴ = [[1, 0, 0], [4g + 6h, 1, 4], [4h, 0, 1]], A⁵ = [[1, 0, 0], [5g + 10h, 1, 5], [5h, 0, 1]].
```

基于上述等式，假设对于所有自然数 `n`，以下恒等式成立：

```
A^n = [[1, 0, 0], [ng + n(n-1)h/2, 1, n], [nh, 0, 1]].
```

将相应的谓词记为 `P(n)`。

使用数学归纳法。

**基础步骤：** `A¹ = [[1, 0, 0], [1*g + 1(1-1)h/2, 1, 1], [1*h, 0, 1]] = A` 成立。

**归纳步骤：**

假设对于 `n = k`，谓词 `P(n)` 取真值，则：

```
A^k = [[1, 0, 0], [kg + k(k-1)h/2, 1, k], [kh, 0, 1]].
```

证明对于 `n = k + 1`，等式成立：

```
A^{k+1} = [[1, 0, 0], [(k+1)g + k(k+1)h/2, 1, k+1], [(k+1)h, 0, 1]].
```

确实，

```
A^{k+1} = [[1, 0, 0], [kg + k(k-1)h/2, 1, k], [kh, 0, 1]] * [[1, 0, 0], [g, 1, 1], [h, 0, 1]]
        = [[1, 0, 0], [(k+1)g + k(k+1)h/2, 1, k+1], [(k+1)h, 0, 1]].
```




因此，对于所有 `n ∈ ℕ`，谓词 `P(n)` 得证。

将矩阵的指数设为 `n = 512`，我们得到答案：`A^{512} = \begin{bmatrix} 1 & 0 & 0 \\ 256(2g + 511h) & 1 & 512 \\ 512h & 0 & 1 \end{bmatrix}`。

## 2.43

*解。*

用 `P(n)` 表示谓词 `\mathcal{F}^n = \begin{bmatrix} F_{n-1} & F_n \\ F_n & F_{n+1} \end{bmatrix}`。

### 基础步骤

基础步骤由命题 `P(2)` 构成：

```math
\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}= \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}= \begin{bmatrix} F_1 & F_2 \\ F_2 & F_3 \end{bmatrix}
```

这对应于公式 (2.85)。

### 归纳步骤

假设当 `n = k` 时命题成立：

```math
\mathcal{F}^k= \begin{bmatrix} F_{k-1} & F_k\\ F_k & F_{k+1} \end{bmatrix}
```

计算 `n = k + 1` 时的矩阵 `F^{(n)}`：

```math
\mathcal{F}^{k+1}= \begin{bmatrix} F_{k-1} & F_k\\ F_k & F_{k+1} \end{bmatrix} \begin{bmatrix} 0 & 1\\ 1 & 1 \end{bmatrix}= \begin{bmatrix} F_k & F_{k-1} + F_k\\ F_{k+1} & F_k + F_{k+1} \end{bmatrix}
```

根据斐波那契数列的定义，该数列的每一项都等于前两项之和，且对于所有 `k > 1`，恒等式 `F[k-1] + F[k] = F[k+1]` 成立。

因此，对于所有自然数 `n > 1`，谓词 `P(n)` 得证。

## 2.44

*解。*

让我们尝试在序列 `A¹, A², A³, …` 中寻找规律。为此，将矩阵分别平方、立方和四次方：

```math
A²= \begin{bmatrix} 1 & \alpha & \gamma \\ 0 & 1 & \beta \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & \alpha & \gamma \\ 0 & 1 & \beta \\ 0 & 0 & 1 \end{bmatrix}= \begin{bmatrix} 1 & 2\alpha & 2\gamma + \alpha \beta \\ 0 & 1 & 2\beta \\ 0 & 0 & 1 \end{bmatrix}
```

```math
A³=A²\cdot A= \begin{bmatrix} 1 & 2\alpha & 2\gamma + \alpha \beta \\ 0 & 1 & 2\beta \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & \alpha & \gamma \\ 0 & 1 & \beta \\ 0 & 0 & 1 \end{bmatrix}= \begin{bmatrix} 1 & 3\alpha & 3\gamma + 3\alpha \beta \\ 0 & 1 & 3\beta \\ 0 & 0 & 1 \end{bmatrix}
```

```math
A⁴=A³\cdot A= \begin{bmatrix} 1 & 3\alpha & 3\gamma + 3\alpha \beta \\ 0 & 1 & 3\beta \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & \alpha & \gamma \\ 0 & 1 & \beta \\ 0 & 0 & 1 \end{bmatrix}= \begin{bmatrix} 1 & 4\alpha & 4\gamma + 6\alpha \beta \\ 0 & 1 & 4\beta \\ 0 & 0 & 1 \end{bmatrix}
```

对幂次序列 `A¹, A², A³, …` 的分析引出一个假设：`A^n = \begin{bmatrix} 1 & n\alpha & n\gamma + n(n-1)\alpha \beta /2 \\ 0 & 1 & n\beta \\ 0 & 0 & 1 \end{bmatrix}`。

让我们用数学归纳法证明这个假设的正确性。

用 `P(n)` 表示命题“![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq183_HTML.gif](img/480021_1_En_2_IEq183_HTML.gif)”。

### 基础步骤

命题 `P(1)` 的正确性是显然的。

### 归纳步骤

假设 `P(n)` 对于某个 `k ≥ 1` 在 `n = k` 时成立：

```math
A^k = \begin{bmatrix} 1 & k\alpha & k\gamma + k(k-1)\alpha \beta /2 \\ 0 & 1 & k\beta \\ 0 & 0 & 1 \end{bmatrix}
```

证明 `P(k) ⇒ P(k + 1)`。

```math
\begin{aligned}
A^{k+1} &= A^k\cdot A= \begin{bmatrix} 1 & k\alpha & k\gamma + k(k-1)\alpha \beta /2 \\ 0 & 1 & k\beta \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & \alpha & \gamma \\ 0 & 1 & \beta \\ 0 & 0 & 1 \end{bmatrix}\\
&= \begin{bmatrix} 1 & (k+1)\alpha & (k+1)\gamma + k(k+1)\alpha \beta /2 \\ 0 & 1 & (k+1)\beta \\ 0 & 0 & 1 \end{bmatrix}
\end{aligned}
```

因此，对于所有 `n ≥ 1`，`P(n)` 取真值。由此证明，对于所有 `n ∈ ℕ`，

```math
A^n = \begin{bmatrix} 1 & n\alpha & n\gamma + n(n-1)\alpha \beta /2 \\ 0 & 1 & n\beta \\ 0 & 0 & 1 \end{bmatrix}
```

成立。

## 2.45

*解。*

假设矩阵 `U(φ)` 的 `q` 次幂由以下公式确定：

```math
(U(\varphi ))^q= \begin{bmatrix} \cos (q\varphi ) & \sin (q\varphi ) \\ -\sin (q\varphi ) & \cos (q\varphi ) \end{bmatrix}, \text{ 其中 }q\in \mathbb{Z}
```

用 `P(q)` 表示此命题，并首先对 `q ∈ ℕ` 进行证明。让我们应用数学归纳法。

### 基础步骤

对于 `n = 1`，我们有

```math
(U(\varphi ))¹= \begin{bmatrix} \cos (\varphi ) & \sin (\varphi ) \\ -\sin (\varphi ) & \cos (\varphi ) \end{bmatrix}=U(1\cdot \varphi )\text{ 成立}
```

### 归纳步骤



假设 `P(n)` 对 `n = k` 成立：
$$
\displaystyle \begin{aligned} (U(\varphi ))^k= \begin{bmatrix} \cos (k\varphi ) & \sin (k\varphi ) \\ -\sin (k\varphi ) & \cos (k\varphi ) \end{bmatrix}. \end{aligned}
$$
证明该命题对 `n = k + 1` 成立。
$$
\displaystyle \begin{aligned} (U(\varphi ))^{k+1}&= \begin{bmatrix} \cos (k\varphi ) & \sin (k\varphi ) \\ -\sin (k\varphi ) & \cos (k\varphi ) \end{bmatrix} \begin{bmatrix} \cos \varphi & \sin \varphi \\ -\sin \varphi & \cos \varphi \end{bmatrix}\\ &= \begin{bmatrix} \cos (k\varphi )\cos \varphi - \sin (k\varphi )\sin \varphi & \cos (k\varphi )\sin \varphi + \sin (k\varphi )\cos \varphi \\ -\sin (k\varphi )\cos \varphi - \cos (k\varphi )\sin \varphi & -\sin (k\varphi )\sin \varphi + \cos (k\varphi )\cos \varphi \end{bmatrix}\\ &= \begin{bmatrix} \cos (k+1)\varphi & \sin (k+1)\varphi \\ -\sin (k+1)\varphi & \cos (k+1)\varphi \end{bmatrix}. \end{aligned}
$$
因此，对于 `q \in \mathbb {N}`，存在以下等式：
$$
\displaystyle \begin{aligned} (U(\varphi ))^q= \begin{bmatrix} \cos (q\varphi ) & \sin (q\varphi ) \\ -\sin (q\varphi ) & \cos (q\varphi ) \end{bmatrix}. \end{aligned}
$$

现在我们只需证明该等式对所有整数 `q` 成立。

事实上，`(U(\varphi))⁰ = I = U(0)`，并且对于所有 `\varphi \in \mathbb {R}`，存在逆矩阵
$$
\displaystyle \begin{aligned} U(\varphi )^{-1}=U(-\varphi ). \end{aligned}
$$

因此，对于 `q = 0, 1, 2, …`，等式 `(U(\varphi))^{(-q)} = U(-q\varphi)` 成立。

这意味着
$$
\displaystyle \begin{aligned} (U(\varphi ))^q= \begin{bmatrix} \cos (q\varphi ) & \sin (q\varphi ) \\ -\sin (q\varphi ) & \cos (q\varphi ) \end{bmatrix}\text{ 对于 } q\in \mathbb{Z}. \end{aligned}
$$

### 2.46
**答案：**
$$
\displaystyle \begin{aligned}{}[A,B^q] = qB^{q-1} \mbox{ 对于所有 } q\in \mathbb{Z}. \end{aligned}
$$

### 2.47
**解。**

依次进行代数运算：

1.  (1)
    $$
    \displaystyle \begin{aligned} f(A)&= \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} -3 \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} +2 \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}\\ &=\begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} - \begin{bmatrix} 3 & 0 \\ 0 & 3 \end{bmatrix} + \begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix} = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}. \end{aligned}
    $$

2.  (2)
    $$
    \displaystyle \begin{aligned} f(A)&= \begin{bmatrix} 1 & -2 \\ -3 & 1 \end{bmatrix} \begin{bmatrix} 1 & -2 \\ -3 & 1 \end{bmatrix} -3 \begin{bmatrix} 1 & -2 \\ -3 & 1 \end{bmatrix} +2 \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 7 & -4 \\ -6 & 7 \end{bmatrix}\\ &\quad - \begin{bmatrix} 3 & -6 \\ -9 & 3 \end{bmatrix} + \begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix} = \begin{bmatrix} 6 & 2 \\ 3 & 6 \end{bmatrix}. \end{aligned}
    $$

### 2.48
**解。**

1.  (1)
    $$
    \displaystyle \begin{aligned} g(A)&= \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 1 \end{bmatrix} + \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 1 \end{bmatrix} -3 \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \\ &= \begin{bmatrix} 1 & 0 & 0 \\ 3 & 1 & 0 \\ 6 & 3 & 1 \end{bmatrix} + \begin{bmatrix} 1 & 0 & 0\\ 1 & 1 & 0\\ 1 & 1 & 1 \end{bmatrix} - \begin{bmatrix} 3 & 0 & 0 \\ 0 & 3 & 0 \\ 0 & 0 & 3 \end{bmatrix} = \begin{bmatrix} -1 & 0 & 0 \\ 4 & -1 & 0 \\ 7 & 4 & -1 \end{bmatrix}; \end{aligned}
    $$

2.  (2)
    $$
    \displaystyle \begin{aligned} g(A)&= \begin{bmatrix} -2 & 1 & 0 \\ 3 & -1 & 1 \\ 2 & 1 & 0 \end{bmatrix} \begin{bmatrix} -2 & 1 & 0 \\ 3 & -1 & 1 \\ 2 & 1 & 0 \end{bmatrix} \begin{bmatrix} -2 & 1 & 0 \\ 3 & -1 & 1 \\ 2 & 1 & 0 \end{bmatrix}\\ &\quad + \begin{bmatrix} -2 & 1 & 0 \\ 3 & -1 & 1 \\ 2 & 1 & 0 \end{bmatrix} -3 \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}\\ &= \begin{bmatrix} -21 & 11 & -3 \\ 27 & -13 & 5 \\ 7 & -1 & 1 \end{bmatrix} + \begin{bmatrix} -2 & 1 & 0 \\ 3 & -1 & 1 \\ 2 & 1 & 0 \end{bmatrix} - \begin{bmatrix} 3 & 0 & 0\\ 0 & 3 & 0\\ 0 & 0 & 3 \end{bmatrix} = \begin{bmatrix} -26 & 12 & -3 \\ 30 & -17 & 6 \\ 9 & 0 & -2 \end{bmatrix}. \end{aligned}
    $$

### 2.49
**解。**

1.  (1) 分式的分子等于
    $$
    \displaystyle \begin{aligned} \begin{bmatrix} 1 & 0 & 0 \\ 0 & -41 & 0 \\ 0 & 0 & -6 \end{bmatrix}. \end{aligned}
    $$
    相应地，分母构成矩阵
    $$
    \displaystyle \begin{aligned} \begin{bmatrix} -4 & 0 & 0 \\ 0 & -46 & 0 \\ 0 & 0 & -6 \end{bmatrix}, \end{aligned}
    $$
    其逆矩阵等于
    $$
    \displaystyle \begin{aligned} \begin{bmatrix} -1/4 & 0 & 0 \\ 0 & -1/46 & 0 \\ 0 & 0 & -1/6 \end{bmatrix}. \end{aligned}
    $$
    执行乘法运算后，我们得到
    $$
    \displaystyle \begin{aligned} g(A)= \begin{bmatrix} 1 & 0 & 0 \\ 0 & -41 & 0 \\ 0 & 0 & -6 \end{bmatrix} \begin{bmatrix} -1/4 & 0 & 0 \\ 0 & -1/46 & 0 \\ 0 & 0 &-1/6 \end{bmatrix} =1/92 \begin{bmatrix} -23 & 0 & 0 \\ 0 & 82 & 0 \\ 0 & 0 & 92 \end{bmatrix}. \end{aligned}
    $$



(2) 该分数的分子等于
$$
\begin{bmatrix} -6 & 2 & 0 \\ 0 & -6 & 0 \\ 0 & 2 & -6 \end{bmatrix}.
$$
该分数的分母等于
$$
\begin{bmatrix} -6 & -2 & 0 \\ 0 & -6 & 0 \\ 0 & -2 & -6 \end{bmatrix}.
$$
让我们求分母的逆矩阵：
$$
\begin{bmatrix} -1/6 & 1/18 & 0 \\ 0 & -1/6 & 0 \\ 0 & 1/18 & -1/6 \end{bmatrix}.
$$
因此我们得到
$$
g(A)= \begin{bmatrix} -6 & 2& 0 \\ 0 & -6& 0 \\ 0 & 2& -6 \end{bmatrix} \begin{bmatrix} -1/6 & 1/18 & 0 \\ 0 & -1/6 & 0 \\ 0 & 1/18 & -1/6 \end{bmatrix} = \dfrac{1}{3} \begin{bmatrix} 3 & -2 & 0 \\ 0 & 3 & 0 \\ 0 & -2 & 3 \end{bmatrix}.
$$

## 2.50

*证明。*

让我们考虑矩阵 $A$ 的整数非负次幂序列：

$$
A⁰= \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} , A¹= \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix} , A²= \begin{bmatrix} -1 & 0 \\ 0 & -1 \end{bmatrix} ,\\
A³= \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix} , A⁴= \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \mbox{ 以此类推}。
$$
因此，矩阵 $\exp (A)$ 的元素由以下和式定义
$$
(e^A)_{11} = 1 + 0/1! - 1/2! + 0/3! + 1/4! + \dots = \sum \limits _{k=0}^{\infty }\dfrac{(-1)^k}{(2k)!} = \cos 1,\\
(e^A)_{12} = 0 - 1/1! - 0/2! + 1/3! + 0/4! + \dots = \sum \limits _{k=0}^{\infty }\dfrac{(-1)^{k+1}}{(2k+1)!} = -\sin 1,\\
(e^A)_{21} = 0 + 1/1! + 0/2! - 1/3! + 0/4! + \dots = \sum \limits _{k=0}^{\infty }\dfrac{(-1)^{k}}{(2k+1)!} = \sin 1,\\
(e^A)_{22} = 1 + 0/1! - 1/2! + 0/3! - 1/4! + \dots = \sum \limits _{k=0}^{\infty }\dfrac{(-1)^k}{(2k)!} = \cos 1.
$$
因此，存在等式
$$
\exp (A)= \begin{bmatrix} \cos 1 & -\sin 1 \\ \sin 1 & \cos 1 \end{bmatrix}.
$$

## 2.51

*解答。*

(1) 计算矩阵 $A$ 的低次幂：
$$
A⁰= \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix},\quad A¹= \begin{bmatrix} 1 & 0 & 0\\ 0 & 1 & 0\\ 0 & 0 & 0 \end{bmatrix},\quad A²= \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix}.
$$
显然，$\forall n\geqslant 1\;(A^n=A)$。矩阵 $\exp (A)$ 的元素等于
$$
(e^A)_{11}= (e^A)_{22} = 1 + \dfrac{1}{1!} + \dfrac{1}{2!} + \dfrac{1}{3!} + \dots = e,\;\; (e^A)_{33}=1,
$$
其余元素取零值。

因此，
$$
\exp (A)= \begin{bmatrix} e & 0 & 0 \\ 0 & e & 0 \\ 0 & 0 & 1 \end{bmatrix}.
$$

(2) 矩阵的低次幂等于
$$
A⁰= \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix},\quad A¹= \begin{bmatrix} 0 & 1 & 0\\ 0 & 0 & 1\\ 0 & 0 & 0 \end{bmatrix},\quad A²= \begin{bmatrix} 0 & 0 & 1\\ 0 & 0 & 0\\ 0 & 0 & 0 \end{bmatrix}.
$$
容易看出，$A³ = O$，且该矩阵的所有更高自然次幂都等于零。

最终我们得到
$$
\exp (A)= \begin{bmatrix} 1 & 1 & 1/2 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}.
$$

## 2.52

*解答。*

(1) 通过数学归纳法，容易证明对于所有整数非负 $n$，$A^n = A$。

根据公式 (2.49)，我们有
$$
e^A=\begin {bmatrix} \sum \limits _{k=0}^{\infty }\dfrac {1}{k!} & 0 & \sum \limits _{k=1}^{\infty }\dfrac {k}{k!} \\ 0 & \sum \limits _{k=0}^{\infty }\dfrac {1}{k!} & 0 \\ 0 & 0 & \sum \limits _{k=0}^{\infty }\dfrac {1}{k!} \end {bmatrix}.
$$
定义对角线元素的和式收敛于欧拉数 $e$。和式 $(e^A)_{13}=\sum \limits _{k=1}^{\infty }\dfrac {k}{k!}=\sum \limits _{k=1}^{\infty }\dfrac {1}{(k-1)!}=\sum \limits _{k=0}^{\infty }\dfrac {1}{k!}$ 也等于 $e$。

因此，写出答案：
$$
e^A= \begin{bmatrix} e & 0 & e \\ 0 & e & 0 \\ 0 & 0 & e \end{bmatrix}.
$$

(2) 计算矩阵 $A$ 的任意自然次幂后，我们得到
$$
A^n=\begin {bmatrix} 1 & 0 & n \\ n & 1 & n(n+1)/2 \\ 0 & 0 & 1 \end {bmatrix}.
$$
指数矩阵对角线元素以及元素 $(e^A)_{13}$ 的计算与本问题的第 (1) 部分类似。

位于第二行与第三列交叉处的元素由和式 $(e^A)_{23}=\sum \limits _{n=1}^{\infty }\dfrac {n(n+1)}{2n!}$ 定义。将此和式变换为形式
$$
\sum \limits _{n=1}^{\infty }\dfrac{(n+1)}{2(n-1)!}=\sum \limits _{n=1}^{\infty }\dfrac{(n-1)+2}{2(n-1)!}=\dfrac{1}{2}\sum \limits _{n=2}^{\infty }\dfrac{1}{(n-2)!}+\sum \limits _{n=1}^{\infty }\dfrac{2}{2(n-1)!}.
$$
因此，$(e^A)_{23}=\dfrac {3}{2}e$。

最终我们得到
$$
e^A= \begin{bmatrix} e & 0 & e \\ e & e & \dfrac{3}{2}e \\ 0 & 0 & e \end{bmatrix}.
$$

## 2.53

*解答。*



(1) 根据公式 (2.53)，我们有
$$\displaystyle \begin{aligned} \ln A = (A-I)-\dfrac{1}{2}(A-I)²+\cdots , \end{aligned}$$
或
$$\displaystyle \begin{aligned} \ln \begin{bmatrix} 1 & 0 & 1\\ 0 & 1 & 0\\ 0 & 0 & 1 \end{bmatrix}= \begin{bmatrix} 0 & 0 & 1\\ 0 & 0 & 0\\ 0 & 0 & 0 \end{bmatrix}- \dfrac{1}{2} \begin{bmatrix} 0 & 0 & 1\\ 0 & 0 & 0\\ 0 & 0 & 0 \end{bmatrix}²+\dots = \begin{bmatrix} 0 & 0 & 1\\ 0 & 0 & 0\\ 0 & 0 & 0 \end{bmatrix}. \end{aligned}$$

(2) 计算矩阵 `A - I` 的低次幂后，我们可以写出 `(A - I)^n` 的通项公式，其中 $n\geqslant 1$：
$$\displaystyle \begin{aligned} (A-I)^n= \begin{bmatrix} 0 & 0 & \delta _{n1} \\ \delta _{n1} & 0 & \delta _{n1}+\delta _{n2} \\ 0 & 0 & 0 \end{bmatrix}, \end{aligned}$$
其中 $\delta _{ij}$ 是克罗内克符号。

这意味着
$$\displaystyle \begin{aligned} \ln \begin{bmatrix} 1 & 0 & 1\\ 1 & 1 & 1\\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & \dfrac{1}{2} \\ 0 & 0 & 0 \end{bmatrix}. \end{aligned}$$

## 2.54

*提示。*

使用公式 (2.49) 并应用数学归纳法。

## 2.56

*答案：*

一个 3 × 3 的方阵，在借助初等变换化为阶梯形后，可以取以下形式之一：
$$\displaystyle \begin{aligned} \begin{bmatrix} 1 & a & b \\ 0 & 1 & c \\ 0 & 0 & 1 \end{bmatrix},\; \begin{bmatrix} 1 & a & b \\ 0 & 1 & c \\ 0 & 0 & 0 \end{bmatrix},\; \begin{bmatrix} 1 & a & b \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix},\; \begin{bmatrix} 1 & a & b \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}. \end{aligned}$$

这里，$a$, $b$ 和 $c$ 表示任意实数。

## 2.57

*答案：*

(1) 将第 $j$ 行加到第 $i$ 行，其中 $j > i$；

(2) 将第 $j$ 列加到第 $i$ 列，其中 $j < i$。

## 2.58

*解答。*

(1) 执行以下初等变换：将第一行加到第二行，从第三行减去两倍的第一行，然后将第二行加到第三行。

我们将得到阶梯形矩阵：$A\to \begin {bmatrix} 1 & 2 & -4 & 3 & -2 \\ 0 & 5 & -10 & 1 & 2 \\ 0 & 0 & 0 & 0 & 12 \end {bmatrix}$，其秩为 $\text{rk } A = 3$。

(2) 从第二行减去第一行的一半，从第四行减去两倍的第一行，交换第二行和第三行，从第四行减去第二行，交换第三行和第四行，最后从第四行减去第三行的一半。

我们得到 ![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq202_HTML.gif](img/480021_1_En_2_IEq202_HTML.gif)，因此，$\text{rk } A = 3$。

(3) 让我们使用初等变换法。从第二行减去四倍的第一行，从第三行减去第一行，从第四行减去两倍的第一行。然后，从第三行减去第二行的 5∕9 倍。最后，从第四行减去第二行的 1∕3。

然后我们得到
$$\displaystyle \begin{aligned}A=\begin{bmatrix} 1 & 2 & 1 & 3\\ 0 & -9 & -9 & -18\\ 0 & 0 & 0 & 0\\ 0 & 0 & 0 & 0 \end{bmatrix}, \end{aligned}$$
因此，$\text{rk } A = 2$。

(4) 交换第一行和第二行，将三倍的第一行加到第三行，将两倍的第一行加到第五行。然后，将第二行的 11∕2 倍加到第三行。从第四行减去第二行的 5∕2 倍。将第二行的 5∕2 倍加到第五行。最后，从第五行减去第三行的 2∕3 倍。

经过上述变换后，我们得到 ![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq203_HTML.gif](img/480021_1_En_2_IEq203_HTML.gif)，因此，该矩阵的秩等于三。

(5) 执行以下初等变换：从第二行减去第一行的 1∕3 倍。然后，从第三行减去第一行的 1∕3 倍。最后，从第三行减去四倍的第二行。

之后我们得到 $A\to \begin {bmatrix} 3 & 5 & 7 \\ 0 & 1/3 & 2/3 \\ 0 & 0 & 0 \end {bmatrix}$，该矩阵的秩等于二。

(6) 该矩阵已呈阶梯形，且容易看出，$\text{rk } A = 3$。

(7) 将两倍的第一行加到第二行，从第三行减去两倍的第一行，将第二行加到第三行。

然后我们得到
$$\displaystyle \begin{aligned} A\to \begin{bmatrix} 1 & -1 & 2 & 4 & 3 \\ 0 & -1 & 9 & 10 & 12 \\ 0 & 0 & 9 & 9 & 8 \end{bmatrix}, \end{aligned}$$
矩阵 $A$ 的秩等于三。

(8) 从第二行减去两倍的第一行，从第三行减去第一行的五倍。然后，从第四行减去第一行的七倍。从第三行减去两倍的第二行，并交换第三行和第四行。最后，从第三行减去两倍的第二行。

经过上述变换后，我们得到
$$\displaystyle \begin{aligned} A\to \begin{bmatrix} 1 & 3 & 5 & -1 \\ 0 & -7 & 13 & 6 \\ 0 & 0 & 0 & -4 \\ 0 & 0 & 0 & 0 \end{bmatrix}, \end{aligned}$$
因此，$\text{rk } A = 3$。

## 2.59

*解答。*

考虑一阶子式 $M_1¹=\beta -\gamma$。如果 $\beta \neq \gamma$，则矩阵 $\Lambda$ 的秩不小于一。

然后，考虑二阶子式 $M_{1,2}^{1,2}= \begin {vmatrix} \beta -\gamma & 0 \\ \gamma -\alpha & -\gamma \end {vmatrix}$。如果条件 $\gamma \neq 0$ 成立，则 $\mathrm {rk}\,\Lambda \geqslant 2$。



最后，计算三阶边界子式：
![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3}= \begin{vmatrix} \beta - \gamma & 0 & \gamma \\ \gamma - \alpha & -\gamma & 0 \\ \alpha - \beta & \beta & -\alpha \end{vmatrix} = 0, \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfi.png)
![ $$\displaystyle \begin{aligned} M_{1,2,4}^{1,2,3}= \begin{vmatrix} \beta - \gamma & 0 & -\beta \\ \gamma - \alpha & -\gamma & \alpha \\ \alpha - \beta & \beta & 0 \end{vmatrix}=0\. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfj.png)

因此，矩阵 `Λ` 的秩所能取的最大值等于二。

注意，借助克罗内克符号（见第 4 页），该矩阵秩的公式可以写成 `rk Λ = 2(1 − δ[α0] δ[β0] δ[γ0])` 的形式。

## 2.60 解答。

### (a)
使用边界子式法（见第 64 页）：
![ $$\displaystyle \begin{aligned} M_1¹ = 1\neq 0,\quad M_{1,2}^{1,2} = \begin{vmatrix} 1 & \lambda \\ 1 & 1 \end{vmatrix} = 1-\lambda . \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfk.png)
然后，考虑两种情况。

#### (1)
若 `λ = 1`，则矩阵等于
![ $$\begin {bmatrix} 1 & 1 & 0\\ 1 & 1 & 0\\ 0 & 0 & 1 \end {bmatrix} \to { }^{\substack {(2)-(1)\\ {}(2)\leftrightarrow (3)}} \begin {bmatrix} 1 & 1 & 0\\ 0 & 0 & 1\\ 0 & 0 & 0 \end {bmatrix} $$ ](img/480021_1_En_2_Chapter_TeX_IEq208.png)。
显然，其秩等于二。

#### (2)
若 `λ ≠ 1`，则我们计算三阶边界子式（它是唯一的）：
![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3} = \begin{vmatrix} 1 & \lambda & 0\\ 1 & 1 & 0\\ 0 & 0 & 1 \end{vmatrix} = 1-\lambda \neq 0\. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfl.png)

因此，矩阵的秩等于
![ $$\displaystyle \begin{aligned} \begin{cases} 2,\quad \text{if }\;\lambda = 1,\\ 3,\quad \text{if }\;\lambda \neq 1\. \end{cases} \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfm.png)

### (b)
低阶子式 `M_1¹ = 1-λ`。

然后，考虑两种情况。

#### (1)
若 `λ = 1`，则矩阵等于
![ $$\begin {bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end {bmatrix} $$ ](img/480021_1_En_2_Chapter_TeX_IEq210.png)，
其秩，显而易见，等于二。

#### (2)
若 `λ ≠ 1`，则我们继续计算边界子式：
![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} 1-\lambda & 0 \\ 0 & 2-\lambda \end{vmatrix} = (1-\lambda )(2-\lambda ). \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfn.png)

若 `λ = 2`，我们得到矩阵
![ $$\begin {bmatrix} -1 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end {bmatrix} $$ ](img/480021_1_En_2_Chapter_TeX_IEq211.png)，
其秩等于二。

若 `λ ≠ 2`，则我们需要计算边界子式 `M_{1,2,3}^{1,2,3}`：
![ $$ M_{1,2,3}^{1,2,3}=(1-\lambda )(2-\lambda )(3-\lambda ) $$ ](img/480021_1_En_2_Chapter_TeX_IEq213.png)。

当 `λ = 3` 时，矩阵等于
![ $$\begin {bmatrix} -2 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 0 \end {bmatrix} $$ ](img/480021_1_En_2_Chapter_TeX_IEq214.png)，
其秩等于二。否则，秩等于三。

最终，我们得出答案：
![ $$\displaystyle \begin{aligned} \begin{cases} 2,\quad \text{if }\lambda \in \{1,2,3\},\\ 3,\quad \text{otherwise}. \end{cases} \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfo.png)

### (c)
由于 `M_1¹ = 1 ≠ 0`，则矩阵的秩不小于一。

然后，考虑二阶子式：
![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} 1 & 2 \\ -1 & 2-\lambda \end{vmatrix} = 4-\lambda . \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equfp.png)
当 `λ ≠ 4` 时，此子式不等于零。对于这种情况，考虑三阶边界子式：
![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3} = \begin{vmatrix} 1 & 2 & -3\\ -1 & 2-\lambda & 10\\ -1 & 0 & 3-\lambda \end{vmatrix} = \lambda ² - 4\lambda - 14\. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equfq.png)

当 `λ = 2 ± 3√2` 时，行列式等于零。对于这样的 `λ` 值，秩等于二；对于其他值，秩等于三。

现在考虑 `λ = 4` 的情况。

此时，非零的二阶子式为：
![ $$\displaystyle \begin{aligned} M_{2,3}^{1,2} = \begin{vmatrix} 2 & -3 \\ 2-\lambda & 10 \\ \end{vmatrix} = 14\neq 0 . \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equfr.png)

因此，秩不小于二。三阶子式是唯一的，但如上所示，它仅在 `λ = 2 ± 3√2` 时等于零。那么，在这种情况下，秩等于三。

所以，当 `λ = 2 ± 3√2` 时，矩阵的秩等于二；对于其他 `λ`，矩阵的秩等于三。

### (d)
存在 `M_2¹ = 1 ≠ 0`，因此，矩阵的秩不小于一。

然后，考虑二阶子式：
![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} -\lambda & 1 \\ 0 & 1-\lambda \end{vmatrix} = \lambda (\lambda -1). \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfs.png)
当 `λ ≠ 0` 且 `λ ≠ 1` 时，此子式不等于零。对于这种情况，考虑三阶子式：
![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3}= \begin{vmatrix} -\lambda & 1 & 1\\ 0 & 1-\lambda & 1\\ 0 & 0 & 2-\lambda \end{vmatrix} = \lambda (\lambda -1)(2-\lambda ). \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equft.png)

当 `λ ≠ 2` 时（因为 `λ ≠ 1` 且 `λ ≠ 0`），`λ(λ − 1)(2 − λ) ≠ 0`。在这种情况下，秩等于三。

当 `λ = 2` 时，秩等于二。

假设现在 `λ = 0`：
![ $$\displaystyle \begin{gathered} \begin{bmatrix} 0 & 1 & 1\\ 0 & 1 & 1\\ 0 & 0 & 2 \end{bmatrix}, \\ M_{2,3}^{2,3} = \begin{vmatrix} 1 & 1 \\ 0 & 2 \end{vmatrix} = 2\neq 0\. \end{gathered} $$ ](img/480021_1_En_2_Chapter_TeX_Equfu.png)
那么，秩大于二。
![ $$\displaystyle \begin{aligned} \begin{vmatrix} 0 & 1 & 1\\ 0 & 1 & 1\\ 0 & 0 & 2 \end{vmatrix} = 0\. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equfv.png)

那么，在这种情况下，秩等于二。

现在考虑 `λ = 1`：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} -1 & 1 & 1\\ 0 & 0 & 1\\ 0 & 0 & 1 \end{bmatrix} . \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equfw.png)



秩等于二，因为
![ $$M_{2,3}^{1,2}=\begin {vmatrix} 1 &amp; 1\\ 0 &amp; 1 \end {vmatrix} = 1\neq 0, $$ ](img/480021_1_En_2_Chapter_TeX_IEq220.png)
且矩阵的行列式等于零。

因此，当 `λ` ∈ {0, 1, 2} 时，秩等于二；在其他情况下，秩等于三。

5. (e)

一阶子式为
![ $$M_1¹ = 1\neq 0$$ ](img/480021_1_En_2_Chapter_TeX_IEq221.png)，
因此，矩阵的秩不小于一。

让我们求二阶加边子式：
![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} 1 &amp; -6 \\ -1 &amp; 2-\lambda \end{vmatrix} = -4-\lambda . \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfx.png)
当 `λ` ≠ −4 时，此子式不等于零。对于这样的 `λ` 值，让我们求三阶子式：
![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3} = \begin{vmatrix} 1 &amp; -6 &amp; -5\\ -1 &amp; 2-\lambda &amp; 5\\ -1 &amp; 6 &amp; 1-\lambda \end{vmatrix} = \lambda ^{2}+8\lambda +16\. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equfy.png)

此表达式仅在 `λ` = −4 时可能等于零。因此，在这种情况下，秩等于三。

现在考虑 `λ` = −4 的情况。
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -6 &amp; -5\\ -1 &amp; 6 &amp; 5\\ -1 &amp; 6 &amp; 5 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equfz.png)

所得矩阵的秩等于一。

因此，当 `λ` = −4 时，秩等于一；当 `λ` ≠ −4 时，秩等于三。

6. (f)

存在
![ $$M_1² = 1\neq 0$$ ](img/480021_1_En_2_Chapter_TeX_IEq222.png)，
因此，秩不小于一。

让我们求二阶子式。
![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2}= \begin{vmatrix} 1-\lambda &amp; 2 \\ 1 &amp; 2-\lambda \end{vmatrix} = \lambda (\lambda -3). \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equga.png)
当 `λ` ≠ 0 且 `λ` ≠ 3 时，它不等于零。对于参数 `λ` 的这些值，让我们求三阶加边子式。
![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3} = \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0 \\ 1 &amp; 2-\lambda &amp; 0 \\ 0 &amp; 0 &amp; 3-\lambda \end{vmatrix} = \lambda (\lambda -3)(3-\lambda ). \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equgb.png)
对于本例中考虑的所有 `λ`，三阶子式均非零。让我们求四阶子式（它是唯一的）：
![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 2-\lambda &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 3-\lambda &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 4-\lambda \end{vmatrix} = \lambda (\lambda -3)(3-\lambda )(4-\lambda ). \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equgc.png)

它仅在 `λ` = 4 时等于零。对于这种情况，秩等于三。对于 `λ` ≠ 4，秩等于四。

然后，考虑 `λ` = 0 的值：
![ $$\displaystyle \begin{gathered} M_{3,4}^{3,4} = \begin{vmatrix} 3 &amp; 0 \\ 0 &amp; 4 \end{vmatrix} = 12\neq 0 ,\\ M_{2,3,4}^{2,3,4} = \begin{vmatrix} 3 &amp; 0 &amp; 0 \\ 0 &amp; 3 &amp; 0 \\ 0 &amp; 0 &amp; 4 \end{vmatrix} = 24\neq 0 . \end{gathered} $$ ](img/480021_1_En_2_Chapter_TeX_Equgd.png)

对于 `λ` = 0，初始矩阵的行列式等于零。因此，秩等于三。

对于 `λ` = 3：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} -2 &amp; 2 &amp; 0 &amp; 0 \\ 1 &amp; -1 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equge.png)

不存在不等于零的三阶子式。因此，秩等于二。

最终我们得到：当 `λ` = 3 时，秩等于二；当 `λ` ∈ {0, 4} 时，秩等于三；在其他情况下，秩等于四。

7. (g)

存在
![ $$M_1²\neq 0$$ ](img/480021_1_En_2_Chapter_TeX_IEq223.png)，
因此，秩不小于一。

让我们求二阶子式：
![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2}= \begin{vmatrix} 1-\lambda &amp; 2 \\ 1 &amp; 1+\lambda \end{vmatrix} = -(\lambda ²+1)\neq 0\. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equgf.png)
此子式始终不为零。考虑三阶加边子式：
![ $$\displaystyle \begin{gathered} \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0\\ 1 &amp; 1+\lambda &amp; 0\\ 0 &amp; 0 &amp; 2-\lambda \end{vmatrix} = (2-\lambda )(-\lambda ^{2}-1) = 0 \mbox{ 仅当 }\lambda = 2, \mbox{ 但}\\ \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0\\ 1 &amp; 1+\lambda &amp; 0\\ 0 &amp; 0 &amp; 2+\lambda \end{vmatrix} = (2+\lambda )(-\lambda ^{2}-1) = 0 \mbox{ 仅当 }\lambda = -2\. \end{gathered} $$ ](img/480021_1_En_2_Chapter_TeX_Equgg.png)

这是因为三阶子式不会同时等于零。

计算初始矩阵的行列式（换句话说，求四阶子式）：
![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 1+\lambda &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 2-\lambda &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 2+\lambda \end{vmatrix} = (2+\lambda )(2-\lambda )(-\lambda ^{2}-1). \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equgh.png)

对于 `λ` = ±2：

(2 + `λ`)(2 − `λ`)(−`λ`² − 1) = 0，因此，秩等于三。

对于其他 `λ`，秩等于四。

所以，当 `λ` = ±2 时，秩等于三；当 `λ` ≠ ±2 时，秩等于四。

8. (h)

存在
![ $$M_1²\neq 0$$ ](img/480021_1_En_2_Chapter_TeX_IEq224.png)，
因此，秩不小于一。

让我们求二阶子式：
![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} 1+\lambda &amp; 2 \\ 1 &amp; 1 \end{vmatrix} = \lambda -1\neq 0 \text{ 当 }\lambda \neq 1\. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equgi.png)
对于这种情况，求三阶子式：
![ $$\displaystyle \begin{aligned} M_{1,2,4}^{1,2,3} = \begin{vmatrix} 1+\lambda &amp; 2 &amp; 4\\ 1 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; -1 \end{vmatrix} = -(\lambda -1)\neq 0\. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equgj.png)
那么，秩大于或等于三。计算初始矩阵的行列式：
![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1+\lambda &amp; 2 &amp; 0 &amp; 4\\ 1 &amp; 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 2+\lambda &amp; -1\\ 1 &amp; 0 &amp; 2 &amp; 1 \end{vmatrix} = \lambda ^{2}-\lambda -12\. \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equgk.png)

当 `λ` = 4 或 −3 时，行列式等于零。因此，对于参数 `λ` 的这些值，秩等于三。在其他情况下，秩等于四。



现在考虑 *λ* = 1 的情况。让我们求二阶子式：
![ $$\displaystyle \begin{aligned} M_{2,3}^{2,3} = \begin{vmatrix} 1 &amp; 0 \\ 0 &amp; 3 \end{vmatrix} = 3\neq 0 . \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equgl.png)
计算三阶子式：
![ $$\displaystyle \begin{aligned} M_{1,2,4}^{1,2,3}= \begin{vmatrix} 2 &amp; 0 &amp; 4\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 3 &amp; -1 \end{vmatrix} = 12\neq 0 . \end{aligned} $$ ](img/480021_1_En_2_Chapter_TeX_Equgm.png)
那么，矩阵的秩不小于三。现在求初始矩阵的行列式。
![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; 2 &amp; 0 &amp; 4\\ 1 &amp; 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 3 &amp; -1\\ 1 &amp; 0 &amp; 2 &amp; 1 \end{vmatrix} = -12\neq 0\. \end{aligned}$$ ](img/480021_1_En_2_Chapter_TeX_Equgn.png)

这意味着在这种情况下，秩等于四。

因此，当 *λ* ∈{−3, 4} 时，秩等于三；在其他情况下，秩等于四。

9.  (i) 矩阵的大小为 (*n* + 1) × (*n* + 1)。容易看出，对于 *λ* ∈{0, 1, …, *n*}，矩阵的行列式值为零。我们还应注意，在这种情况下，存在一个非零的 *n* 阶子式。例如，当 *λ* = 0 时：
![../images/480021_1_En_2_Chapter/480021_1_En_2_Equgo_HTML.png](img/480021_1_En_2_Equgo_HTML.png)

众所周知，上三角矩阵的行列式等于其对角线元素的乘积。由于满足条件 *λ* = 0，因此该乘积不为零。因此，在这种情况下，初始矩阵的秩等于 *n*。然而，如果条件 *λ* ∈{0, 1, …, *n*} 不满足，则初始矩阵的秩等于 *n* + 1。

我们得到最终答案：当 *λ* ∈{0, 1, …, *n*} 时，矩阵的秩等于 *n*；对于其他 *λ* 值，秩等于 *n* + 1。

脚注 1234© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[`doi.org/10.1007/978-3-030-61541-3_3`](https://doi.org/10.1007/978-3-030-61541-3_3)

# 3. 线性方程组

Sergei Kurgalin^(1  ) 和 Sergei Borzunov^(1  )(1)数字技术系，沃罗涅日国立大学，沃罗涅日，俄罗斯
包含 *m* 个线性方程和 *n* 个未知数的方程组写作
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ1_HTML.png](img/480021_1_En_3_Equ1_HTML.png)(3.1)

这里，*x* [1], *x* [2], …, *x* [*n*] 表示未知数，*a* [*ij*] 和 *b* [*i*] 是给定的数，也称为方程组 (3.1) 的**系数**。变量 *b* [*i*] 称为**常数项**或方程的右端。

**方程组的解**是这样一组 *n* 个数，当用它们代替未知数 *x* [1], *x* [2], …, *x* [*n*] 代入方程组时，能使所有方程都变成恒等式。解写作向量 [*x* [1], *x* [2], …, *x* [*n*]]^(*T*)。

如果对于所有 *i* = 1, 2, …, *m*，都有 *b* [*i*] = 0，则该方程组称为**齐次**的。如果至少有一个常数项 *b* [*i*]≠0，则该方程组称为**非齐次**的。

当 *m* = *n* 时，方程组称为**方**的；当 *m*≠*n* 时，方程组称为**矩形**的。

如果一个线性方程组至少有一个解，则称为**相容**的；如果没有解，则称为**不相容**的 [65]。

如果一个相容方程组有唯一解，则称为**确定**的。如果一个相容方程组至少有两个不同的解，则称为**不确定**的。

由未知数的系数 *a* [*ij*] 组成的矩阵
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ2_HTML.png](img/480021_1_En_3_Equ2_HTML.png)(3.2)
称为**系数矩阵**。
在系数矩阵中添加一列常数项 *b* [*j*] 后得到的矩阵
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ3_HTML.png](img/480021_1_En_3_Equ3_HTML.png)(3.3)
称为**增广矩阵**。
如果将未知数和常数项写成列向量（分别为 *n* × 1 和 *m* × 1 的矩阵）：
![ $$\displaystyle \begin{aligned} X= \begin{bmatrix} x_{1}\\ x_{2}\\ \vdots\\ x_{n} \end{bmatrix},\quad B= \begin{bmatrix} b_{1}\\ b_{2}\\ \vdots\\ b_{m} \end{bmatrix}, \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ4.png)(3.4)
那么方程组 (3.1) 可以表示为简化的**矩阵形式**：
![ $$\displaystyle \begin{aligned} A\cdot X = B.{} \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ5.png)(3.5)

## 3.1 克拉默法则

考虑一个包含 *n* 个方程和 *n* 个未知数的方阵方程组：
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ6_HTML.png](img/480021_1_En_3_Equ6_HTML.png)(3.6)
定理 3.1 (克拉默^(¹³) 法则)

*如果方程组* (3.6) *的系数矩阵 A 的行列式不为零，则该方程组* (3.6) *是* ***确定*** *的，即它有* ***唯一解*** *。该解可通过以下公式计算*

![ $$\displaystyle \begin{aligned} x_i=\dfrac{\Delta_i}{\Delta},\;\; i=1,2,\dots ,n. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ7.png)(3.7)
这里，Δ[*i*] 是将初始矩阵 *A* 的第 *i* 列替换为常数项列后所得矩阵的行列式：
![ $$\displaystyle \begin{aligned} \Delta_i=\left|\begin{array}{ccccccc} a_{11} &amp; \dots &amp; a_{1\; i-1} &amp; b_1 &amp; a_{1\; i+1} &amp; \dots &amp; a_{1n}\\ a_{21} &amp; \dots &amp; a_{2\; i-1} &amp; b_2 &amp; a_{2\; i+1} &amp; \dots &amp; a_{2n}\\ \vdots &amp; \ddots &amp; \vdots &amp; \vdots &amp; \vdots &amp; \ddots &amp; \vdots\\ a_{n1} &amp; \dots &amp; a_{n\; i-1} &amp; b_n &amp; a_{n\; i+1} &amp; \dots &amp; a_{nn}\\ \end{array}\right|. \end{aligned} $$ ](img/480021_1_1_En_3_Chapter_TeX_Equ8.png)(3.8)

如果 Δ = 0 且至少有一个 Δ[*i*] 不为零，则方程组 (3.6) 无解（即不相容）。

如果 Δ = 0 且所有 Δ[*i*] = 0，则方程组 (3.6) 有无穷多解（即相容但不确定）或不相容。



## 3.1 克拉默法则

### 示例 3.1
求解方程组：
$$
\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 5x-6y & = & -8,\\ 5x+6y & = & 28.\\ \end{array} \right. \end{aligned}
$$
(3.9)

对于给定的方程组，我们有
$$
\displaystyle \begin{aligned} \Delta = \left|\begin{array}{cc} 5 & -6\\ 5 & 6\\ \end{array}\right|=60,\; \Delta_x = \left|\begin{array}{cc} -8 & -6\\ 28 & 6\\ \end{array}\right|=120,\; \Delta_y = \left|\begin{array}{cc} 5 & -8\\ 5 & 28\\ \end{array}\right|=180\. \end{aligned}
$$
(3.10)

因此，根据克拉默法则
$$
\displaystyle \begin{aligned}x=\dfrac{\Delta_x}{\Delta}=\dfrac{120}{60}=2,\;\; y=\dfrac{\Delta_y}{\Delta}=\dfrac{180}{60}=3\. \end{aligned}
$$
(3.11)

$$
\square
$$

### 示例 3.2
求解线性方程组：
$$
\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x- y+3z & = & 8,\\ x+ y-2z & = & 5,\\ 3x-2y+ z & = & 7.\\ \end{array} \right. \end{aligned}
$$
(3.12)

**解**
计算应用克拉默法则所需的行列式：
$$
\displaystyle \begin{aligned} \Delta = \left| \begin{array}{ccc} 2 & -1 & 3\\ 1 & 1 & -2\\ 3 & -2 & 1\\ \end{array} \right|= -14,\;\; \Delta_x = \left| \begin{array}{ccc} 8 & -1 & 3\\ 5 & 1 & -2\\ 7 & -2 & 1\\ \end{array} \right|= -56, \end{aligned}
$$
(3.13)

$$
\displaystyle \begin{aligned} \Delta_y = \left| \begin{array}{ccc} 2 & 8 & 3\\ 1 & 5 & -2\\ 3 & 7 & 1\\ \end{array} \right|= -42,\;\; \Delta_z = \left| \begin{array}{ccc} 2 & -1 & 8\\ 1 & 1 & 5\\ 3 & -2 & 7\\ \end{array} \right|= -14\. \end{aligned}
$$
(3.14)

因此
$$
\displaystyle \begin{aligned} x=\dfrac{\Delta_x}{\Delta}=4,\;\; y=\dfrac{\Delta_y}{\Delta}=3,\;\; z=\dfrac{\Delta_z}{\Delta}=1\. \end{aligned}
$$
(3.15)

$$
\square
$$

## 3.2 逆矩阵法

考虑方程组 (3.6)。根据 (3.5)，将该方程组写成 `A ⋅ X = B` 的形式。

设矩阵 `A` 有逆矩阵 `A^(−1)`。将等式 `A ⋅ X = B` 的两边左乘 `A^(−1)`：
$$
\displaystyle \begin{aligned} A^{-1}\cdot A \cdot X=A^{-1} \cdot B. \end{aligned}
$$
(3.16)

变换所得的矩阵方程。由于恒等式 `A^(−1) ⋅ A ≡ I` 和 `I ⋅ X ≡ X` 成立，方程组的解 `X` 可以写成
$$
\displaystyle \begin{aligned} X = A^{-1}\cdot B. \end{aligned}
$$
(3.17)

因此，如果我们求出逆矩阵 `A^(−1)`，那么方程组的解就可以通过矩阵 `A^(−1)` 和 `B` 的乘积得到。

### 示例 3.3
使用逆矩阵法求解方程组
$$
\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} -2x + 2y - 3z & = & -10,\\ 2x - y + 2z & = & 7,\\ 3x - y + 3z & = & 10\\ \end{array} \right.\end{aligned}
$$
(3.18)

**解**
所分析方程组的矩阵 `A` 形式如下：
$$
\displaystyle \begin{aligned} \begin{bmatrix} -2 & 2 & -3\\ 2 & -1 & 2\\ 3 & -1 & 3 \end{bmatrix}. \end{aligned}
$$
(3.19)

我们使用伴随矩阵来求逆矩阵。矩阵 `A` 的行列式等于
$$
\displaystyle \begin{aligned} \det A &{}= -2 \begin{vmatrix} -1 & 2\\ -1 & 3 \end{vmatrix}- 2 \begin{vmatrix} 2 & 2\\ 3 & 3 \end{vmatrix}- 3 \begin{vmatrix} 2 & -1\\ 3 & -1 \end{vmatrix}\notag\\ &{}=(-2)(-3+2)-2(6-6)-3(-2+3)=-1\. \end{aligned}
$$
(3.20)

计算代数余子式：
$$
\displaystyle \begin{aligned} A_{11}=(-1)^{1+1} \begin{vmatrix} -1 & 2\\ -1 & 3 \end{vmatrix}=-1,\; A_{12}=(-1)^{1+2} \begin{vmatrix} 2 & 2\\ 3 & 3 \end{vmatrix}=0, \end{aligned}
$$
(3.21)

$$
\displaystyle \begin{aligned} A_{13}=(-1)^{1+3} \begin{vmatrix} 2 & -1\\ 3 & -1 \end{vmatrix}=1,\; A_{21}=(-1)^{2+1} \begin{vmatrix} 2 & -3\\ -1 & 3 \end{vmatrix}=-3, \end{aligned}
$$
(3.22)

$$
\displaystyle \begin{aligned} A_{22}=(-1)^{2+2} \begin{vmatrix} -2 & -3\\ 3 & 3 \end{vmatrix}=3,\; A_{23}=(-1)^{2+3} \begin{vmatrix} -2 & 2\\ 3 & -1 \end{vmatrix}=4, \end{aligned}
$$
(3.23)

$$
\displaystyle \begin{aligned} A_{31}=(-1)^{3+1} \begin{vmatrix} 2 & -3\\ -1 & 2 \end{vmatrix}=1,\; A_{32}=(-1)^{3+2} \begin{vmatrix} -2 & -3\\ 2 & 2 \end{vmatrix}=-2, \end{aligned}
$$
(3.24)

$$
\displaystyle \begin{aligned} A_{33}=(-1)^{3+3} \begin{vmatrix} -2 & 2\\ 2 & -1 \end{vmatrix}=-2\. \end{aligned}
$$
(3.25)

写出由代数余子式构成的矩阵：
$$
\displaystyle \begin{aligned} \begin{bmatrix} -1 & 0 & 1\\ -3 & 3 & 4\\ 1 & -2 & -2 \end{bmatrix}. \end{aligned}
$$
(3.26)

因此，所求的逆矩阵形式为：
$$
\displaystyle \begin{aligned} A^{-1}= \dfrac{1}{(-1)} \begin{bmatrix} -1 & -3 & 1\\ 0 & 3 & -2\\ 1 & 4 & -2 \end{bmatrix}= \begin{bmatrix} 1 & 3 & -1\\ 0 & -3 & 2\\ -1 & -4 & 2 \end{bmatrix}. \end{aligned}
$$
(3.27)

然后，使用矩阵乘法运算求出方程组的解：
$$
\displaystyle \begin{aligned} \begin{bmatrix} x \\ y \\ z \end{bmatrix}= \begin{bmatrix} 1 & 3 & -1\\ 0 & -3 & 2\\ -1 & -4 & 2 \end{bmatrix} \begin{bmatrix} -10 \\ 7 \\ 10 \end{bmatrix}= \begin{bmatrix} -10+21-10\\ 0-21+20\\ 10-28+20 \end{bmatrix}= \begin{bmatrix} 1 \\ -1 \\ 2 \end{bmatrix}. \end{aligned}
$$
(3.28)

$$
\square
$$

## 3.3 高斯消元法

矩阵秩概念的使用可以得到线性方程组相容性的判别准则。

考虑方程组：
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ29_HTML.png](img/480021_1_En_3_Equ29_HTML.png)
(3.29)

大小为 `m × (n + 1)` 的增广矩阵形式如下：
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ30_HTML.png](img/480021_1_En_3_Equ30_HTML.png)
(3.30)

线性代数方程组的相容性准则是克罗内克-卡佩利^(¹⁴)定理（也称为鲁歇^(¹⁵)-卡佩利定理）[64]。

### 定理 3.2 (克罗内克-卡佩利定理)



*一个线性代数方程组* (3.29) *是相容的，当且仅当基本矩阵 A 的秩等于增广矩阵的秩，即* `rk A = rk B = r`。

如果 `r = n`，那么我们得到一个行列式非零的方阵。其解存在且唯一。

如果 `r < n` 且方程组相容，则存在无穷多个解。

如果 `rk B > rk A`，则方程组不相容。

在下文中，**零方程**指的是形如 `0 ⋅ x[1] + 0 ⋅ x[2] + ⋯ + 0 ⋅ x[n] = 0` 的方程。

线性方程组的**初等变换**包括：

1.  交换任意两个方程；
2.  将方程乘以任意非零数；
3.  将一个方程加上另一个方程乘以任意数；
4.  去掉零方程。

高斯^(¹⁶)方法或**高斯消元法**包括利用初等变换将增广矩阵 `B` 化为阶梯形。这些变换旨在得到如下形式的方程组：
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ31_HTML.png](img/480021_1_En_3_Equ31_HTML.png)
(3.31)
注意，为了将方程组化为上述形式，我们可能需要改变变量的编号。
方程组 (3.31) 可能包含的方程比初始方程组少，这是因为去掉了形如以下的零方程：
![ $$\displaystyle \begin{aligned} 0 \cdot x_1 + 0 \cdot x_2 + \dots + 0 \cdot x_n = 0\. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ32.png)
(3.32)
如果变换导致方程
![ $$\displaystyle \begin{aligned} 0 \cdot x_1 + 0 \cdot x_2 + \dots + 0 \cdot x_n = d \ne 0, \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ33.png)
(3.33)
则方程组不相容。
显然，子式 ![ $$M_{1, 2, \dots , r}^{1, 2, \dots , r}$$ ](img/480021_1_En_3_Chapter_TeX_IEq4.png) 是一个基本子式，假设 `x[r+1], …, x[n]` 是自由未知数，我们可以为其赋予任意值：
![ $$\displaystyle \begin{aligned} x_{r+1}=C_1,\;\dots,\; x_n=C_{n-r}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ34.png)
(3.44)

将这些变量移到等式右边；那么得到的方程组对于未知数 `x[1], x[2], …, x[r]` 必然有解。

从最后一个方程我们求出 `x[r]`，从倒数第二个方程求出 `x[r−1]`，依此类推。

**注意**

高斯方法有时被称为**逐次消元法**。

### 示例 3.4
用高斯方法解方程组：
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ35_HTML.png](img/480021_1_En_3_Equ35_HTML.png)
(3.35)

**解**
写出增广矩阵：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 0 &amp; 1 &amp; | &amp; -3\\ 3 &amp; -1 &amp; -2 &amp; 0 &amp; | &amp; 1\\ 2 &amp; 1 &amp; -2 &amp; -1 &amp; | &amp; 4\\ 1 &amp; 3 &amp; -2 &amp; -2 &amp; | &amp; 7 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ36.png)
(3.36)
将所得矩阵化为三角形。为此，从第二行减去第一行的三倍，从第三行减去第一行的两倍，从第四行减去第一行：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 0 &amp; 1 &amp; | &amp; -3\\ 0 &amp; 5 &amp; -2 &amp; -3 &amp; | &amp; 10\\ 0 &amp; 5 &amp; -2 &amp; -3 &amp; | &amp; 10\\ 0 &amp; 5 &amp; -2 &amp; -3 &amp; | &amp; 10 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ37.png)
(3.37)
下一步，从第三行和第四行减去第二行。第一行和第二行保持不变：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 0 &amp; 1 &amp; | &amp; -3\\ 0 &amp; 5 &amp; -2 &amp; -3 &amp; | &amp; 10\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; | &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; | &amp; 0 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ38.png)
(3.38)
显然，基本矩阵和增广矩阵的秩都等于二。方程组是相容的且是不定的。取 `x[1]` 和 `x[3]` 作为自由变量。令 `x[1] = C[1]`，`x[3] = C[2]`。那么我们有
![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} -2\cdot x_2+ x_4 &amp; = &amp; -3-C_1,\\ 5\cdot x_2-3\cdot x_4 &amp; = &amp; 10+2\cdot C_2.\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ39.png)
(3.39)
我们相对于变量 `x[2]` 和 `x[4]` 求解这个方程组：
![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x_2 &amp; = &amp; -1+3 \cdot C_1-2 \cdot C_2,\\ x_4 &amp; = &amp; -5+5 \cdot C_1-4 \cdot C_2.\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ40.png)
(3.40)
我们将最终答案写成如下形式：
![ $$\displaystyle \begin{aligned} X= \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix}= \begin{bmatrix} C_1 \\ -1+3C_1-2C_2 \\ C_2 \\ -5+5C_1-4C_2 \end{bmatrix}= \begin{bmatrix} 0 \\ -1 \\ 0 \\ -5 \end{bmatrix}+ C_1 \begin{bmatrix} 1 \\ 3 \\ 0 \\ 5 \\ \end{bmatrix}+ C_2 \begin{bmatrix} 0 \\ -2 \\ 1 \\ -4 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ41.png)
(3.41)
![ $$\square $$ ](img/480021_1_En_3_Chapter_TeX_IEq5.png)

### 示例 3.5
求解关于未知矩阵 `Y` 的矩阵方程：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -1 \\ -1 &amp; 2 \end{bmatrix} Y \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}= \begin{bmatrix} -2 &amp; -6 \\ 3 &amp; 9 \end{bmatrix}.{} \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ42.png)
(3.42)

注意其中一个乘子矩阵的退化性，即矩阵 ![ $$\begin {bmatrix}1 &amp; 3 \\ 1 &amp; 3\end {bmatrix}$$ ](img/480021_1_En_3_Chapter_TeX_IEq6.png)。

**解**

注意矩阵 ![ $$\begin {bmatrix}1 &amp; 3 \\ 1 &amp; 3\end {bmatrix}$$ ](img/480021_1_En_3_Chapter_TeX_IEq7.png) 的退化性不允许我们使用逆矩阵法求解方程。在这种情况下，将问题转化为线性方程组。

用 `y[1], y[2], y[3]` 和 `y[4]` 表示矩阵 `Y` 的元素：
![ $$\displaystyle \begin{aligned} Y= \begin{bmatrix} y_1 &amp; y_2 \\ y_3 &amp; y_4 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ43.png)
(3.43)
依次展开矩阵乘积：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -1 \\ -1 &amp; 2 \end{bmatrix} &amp;\begin{bmatrix} y_1 &amp; y_2 \\ y_3 &amp; y_4 \end{bmatrix} \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}= \begin{bmatrix} -2 &amp; -6 \\ 3 &amp; 9 \end{bmatrix}= \begin{bmatrix} y_1-y_3 &amp; y_2-y_4 \\ -y_1+2y_3 &amp; -y_2+2y_4 \end{bmatrix} \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}{}\notag\\{}= &amp; \begin{bmatrix} y_1+y_2-y_3-y_4 &amp; 3y_1+3y_2-3y_3-3y_4 \\ -y_1-y_2+2y_3+2y_4 &amp; -3y_1-3y_2+6y_3+6y_4 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ44.png)
(3.44)

所得矩阵等于 ![ $$\begin {bmatrix}-2 &amp; -6 \\ 3 &amp; 9\end {bmatrix}$$ ](img/480021_1_En_3_Chapter_TeX_IEq8.png)。



通过令矩阵的对应元素相等，我们得到了一个关于未知数 `y[1]`、`y[2]`、`y[3]` 和 `y[4]` 的非齐次线性方程组：

![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} y_1 + y_2 - y_3 - y_4 &amp; = &amp; -2,\\ 3y_1 + 3y_2 - 3y_3 - 3y_4 &amp; = &amp; -6,\\ -y_1 - y_2 + 2y_3 + 2y_4 &amp; = &amp; 3,\\ -3y_1 - 3y_2 + 6y_3 + 6y_4 &amp; = &amp; 9.\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ45.png) (3.45)

写出该方程组的增广矩阵：

![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 1 &amp; -1 &amp; -1 &amp; | &amp; -2 \\ 3 &amp; 3 &amp; -3 &amp; -3 &amp; | &amp; -6 \\ -1 &amp; -1 &amp; 2 &amp; 2 &amp; | &amp; 3 \\ -3 &amp; -3 &amp; 6 &amp; 6 &amp; | &amp; 9 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ46.png) (3.46)

从第二行减去第一行的 3 倍；然后，从第四行减去第三行的 3 倍：

![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 1 &amp; -1 &amp; -1 &amp; | &amp; -2 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; | &amp; 0 \\ -1 &amp; -1 &amp; 2 &amp; 2 &amp; | &amp; 3 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; | &amp; 0 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ47.png) (3.47)

然后，将第一行加到第三行。零行不影响解，因此我们得到以下等价矩阵：

![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 1 &amp; -1 &amp; -1 &amp; | &amp; -2 \\ 0 &amp; 0 &amp; 1 &amp; 1 &amp; | &amp; 1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ48.png) (3.48)

它对应于以下包含四个未知数的方程组

![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} y_1 + y_2 - y_3 - y_4 &amp; = &amp; -2,\\ y_3 + y_4 &amp; = &amp; 1\. \end{array} \right.{.}{} \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ49.png) (3.49)

系数矩阵和增广矩阵的秩都等于二。因此，我们得出结论：方程组 (3.49) 是相容的且是不定的。

选择 `y[2]` 和 `y[4]` 作为自变量：

![ $$\displaystyle \begin{aligned} y_2=C_1,\quad y_4=C_2,\;\text{ where } C_1,C_2\in\mathbb{R}. {} \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ50.png) (3.50)

将 (3.50) 代入方程组 (3.49)，我们得到

![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} y_1 + C_1 - y_3 - C_2 &amp; = &amp; -2,\\ y_3 + C_2 &amp; = &amp; 1, \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ51.png) (3.51)

或

![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} y_1 &amp; = &amp; -1-C_1,\\ y_3 &amp; = &amp; 1-C_2\. \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ52.png) (3.52)

将系数 `y[1]`–`y[4]` 写成列向量的形式：

![ $$\displaystyle \begin{aligned} \begin{bmatrix} y_1 \\ y_2 \\ y_3 \\ y_4 \end{bmatrix}= \begin{bmatrix} -1 \\ 0 \\ 1 \\ 0 \end{bmatrix}+ C_1 \begin{bmatrix} -1 \\ 1 \\ 0 \\ 0 \end{bmatrix}+ C_2 \begin{bmatrix} 0 \\ 0 \\ -1 \\ 1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ53.png) (3.53)

因此，矩阵 `Y` 等于

![ $$\displaystyle \begin{aligned} Y= \begin{bmatrix} -1-C_1 &amp; C_1 \\ 1-C_2 &amp; C_2 \end{bmatrix}, \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ54.png) (3.54)

其中 `C[1]`、`C[2]` 是任意实数。

因此，矩阵方程 (3.42) 有无穷多组解，依赖于两个实参数。

**验证**

通过将所得矩阵直接代入 (3.42)，可以轻松验证 `Y` 是正确确定的：

![ $$\displaystyle \begin{aligned} &amp;\begin{bmatrix} 1 &amp; -1 \\ -1 &amp; 2 \end{bmatrix} \begin{bmatrix} -1-C_1 &amp; C_1 \\ 1-C_2 &amp; C_2 \end{bmatrix} \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}\\ &amp;\quad = \begin{bmatrix} -2-C_1+C_2 &amp; C_1-C_2 \\ 3+C_1-2C_2 &amp; -C_1+2C_2 \end{bmatrix} \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}= \begin{bmatrix} -2 &amp; -6 \\ 3 &amp; 9 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equb.png)

![ $$\square $$ ](img/480021_1_En_3_Chapter_TeX_IEq9.png)

假设 `A` 和 `B` 是任意矩阵，尺寸分别为 `m × n` 和 `n × p`。关于矩阵 `A` 和 `B` 乘积的秩的估计由以下定理给出。

**定理 3.3** *矩阵乘积的秩满足不等式*

![ $$\displaystyle \begin{aligned} \mathrm{rk}\,AB\leqslant \min(\mathrm{rk}\,A,\mathrm{rk}\,B). \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ55.png) (3.55)

换句话说，矩阵相乘时，秩不会增加 [63, 64]。

求解线性方程组的方法有很多。

高斯法是最常用的方法之一。

考虑用 Python 实现求解线性方程组的高斯法（代码清单 3.1）。

为明确起见，我们将为方程数和未知数个数相等的方程组构建解，但所提供的算法可以轻松地转换为适用于方程和未知数之间具有任意关系的方程组。

**代码清单 3.1**

```python
import math

def gaussian_elimination(A, B):
    m = len(A)
    n = len(A[0])

    if len(B) != m:
        raise ValueError

    C = [[A[i][j] if j != n else B[i] \
          for j in range(n+1)] for i in range(m)]

    # Forward elimination
    for r in range(min(n, m)):
        max_row_pos = r

        # Pivoting strategy
        for i in range(r + 1, m):
            if abs(C[i][r]) > \
               abs(C[max_row_pos][r]):
                max_row_pos = i

        C[r], C[max_row_pos] = \
            C[max_row_pos], C[r]

        if math.isclose(C[r][r], 0):
            continue

        for i in range(r + 1, m):
            factor = C[i][r] / C[r][r]

            for j in range(r, n + 1):
                C[i][j] -= factor * C[r][j]

    # Back substitution
    answer = [0] * n

    for i in range(min(n - 1, m - 1), -1, -1):
        s = 0.0

        for j in range(i + 1, n):
            s += C[i][j] * answer[j]

        if not math.isclose(C[i][i], 0):
            answer[i] = (C[i][n] - s) / C[i][i]
        elif not math.isclose(C[i][n] - s, 0):
            return None

    for i in range(n, m):
        s = 0.0

        for j in range(n):
            s += C[i][j] * answer[j]

        if not math.isclose(C[i][n] - s, 0):
            return None

    return answer
```

该函数的输入接收两个参数：方程组中未知数的系数矩阵 `A` 和右侧矩阵 `B`。

该函数的实现包含三个主要步骤。第一步，构造矩阵 `C`，它是通过将矩阵 `B` 附加到初始矩阵 `A` 的右侧而得到的。



接着，执行所谓的前向消元，目的是将矩阵化为行阶梯形（即从左到右观察，每一行比前一行包含更多的零）。此过程通过对矩阵 `C` 应用一系列初等变换来实现，具体算法如下：依次从第一列开始扫描所有列。在当前列的元素中，找到模最大的元素，称为**主元**或**枢轴**。然后，从每一行中减去包含主元的那一行乘以一个系数，该系数等于当前行在所考虑列中的元素除以主元的值。这样，该列中除主元外的所有元素都变为零。此过程持续进行，直到矩阵剩下一行仅包含两个变量：一个未知数的系数和一个右侧的值。

在第三步，执行“回代”。所有未知数的值依次用已求出的变量表示。于是，得到唯一解，或者确定无解，或者解集是无穷的。回代从包含最少非零系数的行开始，持续进行，直到所有未知数都用已知量表示，或者确定没有唯一解。

高斯消元法的渐近复杂度，由于变量 `r`、`i`、`j` 的三重循环嵌套，等于 `O(n³)`，其中 `n` 是方程组中方程的个数。

让我们举一个例子（见代码清单 3.2），使用函数 `gaussian_elimination(A, B)` 来求解一个方程组，其 100 × 100 大小的矩阵在副对角线上为 1，其他元素为零。列 `B` 等于 `[1, 2, 3, 4, …, 100]`。

*代码清单 3.2*

```python
size = 100

A = [[0 for j in range(size)] \
 for i in range(size)]
B = [0 for i in range(size)]

for i in range(size):
 for j in range(size):
  A[i][j] = 1 if j == size - i - 1 else 0

for i in range(size):
 B[i] = float(i)

print(gaussian_elimination(A, B))
```

## 3.4 齐次方程组的基本解系

考虑一个齐次方程组，其形式为![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ56_HTML.png](img/480021_1_En_3_Equ56_HTML.png)(3.56)其中 `m` 是方程个数，`n` 是未知数个数。该方程组可以写成矩阵形式：![ $$\displaystyle \begin{aligned} A\cdot X=0, \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ57.png)(3.57)其中 `A` 是系数矩阵，`X` 表示由变量组成的列向量：![ $$\displaystyle \begin{aligned} X= \begin{bmatrix} x_1\\ x_2\\ \vdots\\ x_n \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ58.png)(3.58)

该方程组必然有解 `X = [0, 0, …, 0]^(T)`，称为**平凡解**。

我们的目标是找到所有非平凡解（如果存在的话）。

### 定理 3.4

*设齐次方程组的系数矩阵 `A` 的大小为 `m × n`，秩为 `r`。如果 `r = n`，则方程组只有平凡解。如果 `r < n`，则恰好存在 `n − r` 个线性无关的解，称为* ***基本解系***。

假设我们已经找到了一个基本子式，并且它位于左上角（否则，可以调整变量和方程的顺序）。我们只保留那些系数包含在基本子式中的方程，即从第 1 个到第 `r` 个方程。从第 `r + 1` 个到第 `n` 个未知数称为**自由变量**，并移到方程的右侧：![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ59_HTML.png](img/480021_1_En_3_Equ59_HTML.png)(3.59)引入一个方阵![ $$\displaystyle \begin{aligned} C= \begin{bmatrix} a_{11} &amp; \dots &amp; a_{1r}\\ \vdots &amp; \ddots &amp; \vdots\\ a_{r1} &amp; \dots &amp; a_{rr} \end{bmatrix}, \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ60.png)(3.60)根据基本子式的性质，以下不等式成立：![ $$\det C \ne 0$$ ](img/480021_1_En_3_Chapter_TeX_IEq10.png)。记![ $$\displaystyle \begin{aligned} Y= \begin{bmatrix} x_1\\ x_2\\ \vdots\\ x_r\\ \end{bmatrix} \in\mathbb{R}^r,\quad Z= \begin{bmatrix} x_{r+1}\\ x_{r+2}\\ \vdots\\ x_n\\ \end{bmatrix} \in\mathbb{R}^{n-r}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ61.png)(3.61)然后，选取 `n − r` 个线性无关的向量 `Z[1]`、`Z[2]`、…、`Z[n−r]`。通常，选取构成![ $$\mathbb R^{n-r}$$ ](img/480021_1_En_3_Chapter_TeX_IEq11.png)中所谓**标准基**的集合：![ $$\displaystyle \begin{aligned} Z_1= \begin{bmatrix} 1\\ 0\\ 0\\ \vdots\\ 0 \end{bmatrix},\quad Z_2= \begin{bmatrix} 0\\ 1\\ 0\\ \vdots\\ 0 \end{bmatrix},\quad \dots,\quad Z_{n-r}= \begin{bmatrix} 0\\ 0\\ 0\\ \vdots\\ 1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ62.png)(3.62)

对于给定的 `Z[1]`，我们将方程右侧的向量记为 `F[1]`，…，对于 `Z[n−r]`，记为 `F[n−r]`。

在这种情况下，我们得到矩阵形式的方程组：![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ63_HTML.png](img/480021_1_En_3_Equ63_HTML.png)(3.63)根据克拉默法则，解 `Y[1]`、`Y[2]`、…、`Y[n−r]` 是唯一确定的。那么方程组的完整解将由以下向量组成：![ $$\displaystyle \begin{aligned} X_1= \left( \begin{array}{c} Y_1\\ Z_1\\ \end{array} \right),\dots, \; X_{n-r}= \left( \begin{array}{c} Y_{n-r}\\ Z_{n-r}\\ \end{array} \right), \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ64.png)(3.64)这些向量是线性无关的，因为 `Z[1]`、…、`Z[n−r]` 是线性无关的。

解集 `X[1]`、`X[2]`、…、`X[n−r]` 构成**基本解系（FSS）**。

如果系统中只有一个自由未知数，我们将其赋值为 1。如果没有自由未知数，即 `r = n`，则这样的系统只有平凡解，因此没有基本解系。



我们将齐次方程组的通解记为 `X_gen.`：
$$
\displaystyle \begin{aligned} X_{\text{gen.}}=C_1X_1+C_2X_2+\dots +C_{n-r}X_{n-r}, \end{aligned}
$$
(3.65)
其中 `C_1`、`C_2`、…、`C_{n-r}` 是任意常数。

### 示例 3.6
求齐次方程组的基础解系
$$
\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1-4x_2+ 5x_3+ 3x_4 & = & 0, \\ 3x_1-6x_2+ 4x_3+ 2x_4 & = & 0, \\ 4x_1-8x_2+17x_3+11x_4 & = & 0\. \\ \end{array} \right. \end{aligned}
$$
(3.66)

**解**
求给定方程组系数矩阵的秩
$$
\displaystyle \begin{aligned} \begin{bmatrix} 2 & -4 & 5 & 3\\ 3 & -6 & 4 & 2\\ 4 & -8 & 17 & 11\\ \end{bmatrix}, \end{aligned}
$$
(3.67)
将其化为上三角形式。

从第三行减去第二行，得到
$$
\displaystyle \begin{aligned} \begin{bmatrix} 2 & -4 & 5 & 3\\ 3 & -6 & 4 & 2\\ 1 & -2 & 13 & 9\\ \end{bmatrix}, \end{aligned}
$$
(3.68)
交换第一行和第三行：
$$
\displaystyle \begin{aligned} \begin{bmatrix} 1 & -2 & 13 & 9\\ 3 & -6 & 4 & 2\\ 2 & -4 & 5 & 3\\ \end{bmatrix}. \end{aligned}
$$
(3.69)

从第二行减去第一行的 3 倍，从第三行减去第一行的 2 倍，得到
$$
\displaystyle \begin{aligned} \begin{bmatrix} 1 & -2 & 13 & 9\\ 0 & 0 & -35 & -25\\ 0 & 0 & -21 & -15\\ \end{bmatrix}. \end{aligned}
$$
(3.70)

将第二行除以 (−5)，第三行除以 (−3)：
$$
\displaystyle \begin{aligned} \begin{bmatrix} 1 & -2 & 13 & 9\\ 0 & 0 & 7 & 5\\ 0 & 0 & 7 & 5\\ \end{bmatrix}. \end{aligned}
$$
(3.71)

从第三行减去第二行：
$$
\displaystyle \begin{aligned} \begin{bmatrix} 1 & -2 & 13 & 9\\ 0 & 0 & 7 & 5\\ 0 & 0 & 0 & 0\\ \end{bmatrix}. \end{aligned}
$$
(3.72)

由此可知，该矩阵的秩等于二。

取一个基本非零子式，例如初始矩阵的子式 `M_{3,4}^{1,2}`：
$$
\displaystyle \begin{aligned} \begin{vmatrix} 5 & 3\\ 4 & 2 \end{vmatrix}. \end{aligned}
$$
(3.73)

然后，使用系数包含在基本子式中的前两个方程。将不包含在基本子式中的项移到方程右边，得到
$$
\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 5x_3+3x_4 & = & 4x_2-2x_1, \\ 4x_3+2x_4 & = & 6x_2-3x_1\. \\ \end{array} \right. \end{aligned}
$$
(3.74)

为自由未知数 `x_1` 和 `x_2` 赋予两组不同的值。第一种情况：
$$
\displaystyle \begin{aligned} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}= \begin{bmatrix} 1 \\ 0 \end{bmatrix}. \end{aligned}
$$
(3.75)

将这些值代入方程组，得到
$$
\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 5x_3+3x_4 & = & -2, \\ 4x_3+2x_4 & = & -3\. \\ \end{array} \right. \end{aligned}
$$
(3.76)

该方程组的解为：`x_3 = -5/2` 和 `x_4 = 7/2`。

第二种情况：
$$
\displaystyle \begin{aligned} \begin{bmatrix} x_1 \\ x_2 \\ \end{bmatrix}= \begin{bmatrix} 0 \\ 1 \\ \end{bmatrix}. \end{aligned}
$$
(3.77)

类似于第一种情况，我们得到
$$
\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 5x_3+3x_4 & = & 4, \\ 4x_3+2x_4 & = & 6\. \\ \end{array} \right. \end{aligned}
$$
(3.78)

此时 `x_3 = 5` 且 `x_4 = -7`。

最终，我们得到基础解系
$$
\displaystyle \begin{aligned} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix}\in \left\{ \begin{bmatrix} 1 \\ 0 \\ -5/2 \\ 7/2 \end{bmatrix}, \begin{bmatrix} 0 \\ 1 \\ 5 \\ -7 \end{bmatrix} \right\}. \end{aligned}
$$
(3.79)

该齐次方程组的通解可写为
$$
\displaystyle \begin{aligned} X_{\text{gen.}}=C_1 \begin{bmatrix} 2 \\ 0 \\ -5 \\ 7 \end{bmatrix}+ C_2 \begin{bmatrix} 0 \\ 1 \\ 5 \\ -7 \end{bmatrix}, \end{aligned}
$$
(3.80)
其中 `C_1` 和 `C_2` 是任意数。$\square$

## 3.5 非齐次方程组的通解



考虑一个非齐次线性方程组：
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ81_HTML.png](img/480021_1_En_3_Equ81_HTML.png)
(3.81)

**定理 3.5** *设* `X_gen.` *是齐次方程组（将所有* `b_i` *替换为零后得到）的通解，* `X_spec.` *是非齐次方程组的一个特解。那么，非齐次方程组的通解 X 等于*
![ $$\displaystyle \begin{aligned} X = X_{\mathit{\text{gen.}}}+X_{\mathit{\text{spec.}}}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ82.png)
(3.82)

**例 3.7** 求解方程组：
![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1+x_2-x_3-3x_4 &amp; = &amp; 2, \\ 4x_1+x_3-7x_4 &amp; = &amp; 3, \\ 2x_2-3x_3+x_4 &amp; = &amp; 1, \\ 2x_1+3x_2-4x_3-2x_4 &amp; = &amp; 3\. \\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ83.png)
(3.83)

**解** 写出增广矩阵：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 2 &amp; 1 &amp; -1 &amp; -3 &amp; | &amp; 2\\ 4 &amp; 0 &amp; 1 &amp; -7 &amp; | &amp; 3\\ 0 &amp; 2 &amp; -3 &amp; 1 &amp; | &amp; 1\\ 2 &amp; 3 &amp; -4 &amp; -2 &amp; | &amp; 3 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ84.png)
(3.84)

求此矩阵的秩，为此，从第二行减去第一行的两倍，从第四行减去第一行：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 2 &amp; 1 &amp; -1 &amp; -3 &amp; | &amp; 2\\ 0 &amp; -2 &amp; 3 &amp; -1 &amp; | &amp; -1\\ 0 &amp; 2 &amp; -3 &amp; 1 &amp; | &amp; 1\\ 0 &amp; 2 &amp; -3 &amp; 1 &amp; | &amp; 1\\ \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ85.png)
(3.85)

可以看出最后三行彼此成比例，只需保留其中一行即可：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 2 &amp; 1 &amp; -1 &amp; -3 &amp; | &amp; 2\\ 0 &amp; -2 &amp; 3 &amp; -1 &amp; | &amp; -1\\ \end{bmatrix}.{} \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ86.png)
(3.86)

系数矩阵和增广矩阵的秩都等于二，因此，方程组是相容的。求齐次方程组的通解，为此将 `x_3` 和 `x_4` 移到方程的右边。我们得到
![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1+x_2 &amp; = &amp; x_3+3x_4, \\ -2x_2 &amp; = &amp; -3x_3+ x_4\. \\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ87.png)
(3.87)

为自由变量选取以下值：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} x_3 \\ x_4 \end{bmatrix}= \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ88.png)
(3.88)

在这种情况下，我们得到方程组
![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} 2x_1+x_2 &amp; = &amp; 1,\\ -2x_2 &amp; = &amp; -3,\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ89.png)
(3.89)

由此解得 `x_2 = 3/2`，`x_1 = -1/4`。

现在，选取值
![ $$\displaystyle \begin{aligned} \begin{bmatrix} x_3 \\ x_4 \end{bmatrix}= \begin{bmatrix} 0 \\ 1 \end{bmatrix}, \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ90.png)
(3.90)

我们得到方程组
![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1+x_2 &amp; = &amp; 3,\\ -2x_2 &amp; = &amp; 1,\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ91.png)
(3.91)

其解为 `x_2 = -1/2` 和 `x_1 = 7/4`。

因此，齐次方程组的通解形式为：
![ $$\displaystyle \begin{aligned} X_{\text{gen.}}= C_1 \begin{bmatrix} -\dfrac{1}{4} \\ {} \dfrac{3}{2} \\ 1 \\ 0 \end{bmatrix}+ C_2 \begin{bmatrix} \dfrac{7}{4} \\ {} -\dfrac{1}{2} \\ 0 \\ 1 \end{bmatrix}, \text{ where } C_1,C_2\in\mathbb{R}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ92.png)
(3.92)

如果我们引入新的常数 `C'_1 = C_1/4`，`C'_2 = C_2/4`，那么 `X_gen.` 将写成不含分数的形式：
![ $$\displaystyle \begin{aligned} X_{\text{gen.}}= C^{\prime}_1 \begin{bmatrix} -1 \\ 6 \\ 4 \\ 0 \end{bmatrix}+ C^{\prime}_2 \begin{bmatrix} 7 \\ -2 \\ 0 \\ 4 \end{bmatrix}, \text{ where } C^{\prime}_1,C^{\prime}_2\in\mathbb{R}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ93.png)
(3.93)

为了求特解，回到增广矩阵 (3.86)。计算 `X_spec.` 的方程形式为：
![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1+x_2 &amp; = &amp; x_3+3x_4+2, \\ -2x_2 &amp; = &amp; -3x_3+ x_4-1\. \\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ94.png)
(3.94)

假设自由变量的值为零，我们求得 `x_1 = 3/4`，`x_2 = 1/2`，并且
![ $$\displaystyle \begin{aligned} X_{\text{spec.}} = \begin{bmatrix} \dfrac{3}{4} \\ \dfrac{1}{2} \\ 0 \\ 0 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ95.png)
(3.95)

因此，非齐次方程组的通解等于
![ $$\displaystyle \begin{aligned} X = X_{\text{gen.}}+X_{\text{spec.}} = C^{\prime}_1 \begin{bmatrix} -1 \\ 6 \\ 4 \\ 0 \end{bmatrix}+ C^{\prime}_2 \begin{bmatrix} 7 \\ -2 \\ 0 \\ 4 \end{bmatrix}+ \dfrac{1}{4} \begin{bmatrix} 3 \\ 2 \\ 0 \\ 0 \end{bmatrix}, \text{ where } C^{\prime}_1,C^{\prime}_2\in\mathbb{R}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ96.png)
(3.96)

![ $$\square $$ ](img/480021_1_En_3_Chapter_TeX_IEq24.png)

## 复习题

1.  定义线性方程组的解。
2.  什么样的方程组称为相容的？不相容的？
3.  何时方程组是确定的？不确定的？
4.  解释如何构造线性方程组的增广矩阵。
5.  描述求解线性方程组的方法：高斯消元法、逆矩阵法、克拉默法则。
6.  高斯消元法的复杂度是多少？
7.  任何齐次线性方程组都具有什么解？
8.  定义基础解系。
9.  如何计算非齐次方程组的通解？

## 习题

1.  3.1. 为了扩展计算机实验室，其负责人计划购买 9 台工作站和 7 台笔记本电脑。如果订购 14 台工作站和 9 台笔记本电脑，采购成本将增加 1.5 倍。求工作站比笔记本电脑贵多少倍。



## 3.2 使用克拉默法则求解线性方程组

![ $$\displaystyle \begin{aligned} {(a)}\left\{ \begin{array}{rcl} 3x-5y &amp; = &amp; 13,\\ 2x+7y &amp; = &amp; 81;\\ \end{array} \right.\;\; {(b)}\left\{ \begin{array}{rcr} 2x_1-x_2+3x_3 &amp; = &amp; 9,\\ 3x_1-5x_2-x_3 &amp; = &amp; -10,\\ 4x_1-7x_2+x_3 &amp; = &amp; -7;\\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equc.png)

![ $$\displaystyle \begin{aligned} {(c)}\left\{ \begin{array}{rcl} x + 2y + z &amp; = &amp; 4,\\ 3x - 5y + 3z &amp; = &amp; 1,\\ 2x + 7y - z &amp; = &amp; 8;\\ \end{array} \right.\;\; {(d)}\left\{ \begin{array}{rcr} 2x - 4y + 9z &amp; = &amp; 28,\\ 7x + 3y - 6z &amp; = &amp; -1,\\ 7x + 9y - 9z &amp; = &amp; 5;\\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equd.png)

![ $$\displaystyle \begin{aligned} {(e)}\left\{ \begin{array}{rcl} 7x + 2y + 3z &amp; = &amp; 15,\\ 5x - 3y + 2z &amp; = &amp; 15,\\ 10x - 11y + 5z &amp; = &amp; 36;\\ \end{array} \right.\;\; {(f)} \left\{ \begin{array}{rcr} x + y + z &amp; = &amp; 36,\\ 2x - 3z &amp; = &amp; -17,\\ 6x - 5z &amp; = &amp; 7;\\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Eque.png)

![ $$\displaystyle \begin{aligned} {(g)}\left\{ \begin{array}{rcl} 3x_1 + 2x_2 + x_3 &amp; = &amp; 5,\\ x_1 + x_2 - x_3 &amp; = &amp; 0,\\ 4x_1 - x_2 + 5x_3 &amp; = &amp; 3.\\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equf.png)

## 3.3 使用高斯消元法求解线性方程组

![ $$\displaystyle \begin{aligned} (a) \left\{ \begin{array}{rcl} 6x_1+2x_2+3x_3 &amp; = &amp; 74,\\ 7x_1+4x_2 &amp; = &amp; 91,\\ x_1+ x_2+ x_3 &amp; = &amp; 18; \end{array} \right.\;\; (b) \left\{ \begin{array}{rcr} 2x_1+5x_2-2x_3 &amp; = &amp; -6,\\ -3x_1-2x_2+ x_3 &amp; = &amp; 0,\\ 3x_2+2x_3 &amp; = &amp; -8; \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equg.png)

![ $$\displaystyle \begin{aligned} (c) \left\{ \begin{array}{rcr} 3x_1- x_2+6x_3 &amp; = &amp; -4,\\ 3x_1-7x_2 &amp; = &amp; 2,\\ -4x_1-4x_2-3x_3 &amp; = &amp; -10; \end{array} \right.\;\; (d) \left\{ \begin{array}{rcr} 5x_1+3x_2-3x_3 &amp; = &amp; 8,\\ -4x_1-3x_2-2x_3 &amp; = &amp; 1,\\ -2x_1+3x_2+6x_3 &amp; = &amp; -29\. \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equh.png)

## 3.4 使用高斯消元法求解线性方程组

![ $$\displaystyle \begin{aligned} (a) \left\{ \begin{array}{rcr} -2x_1+7x_2+4x_3 &amp; = &amp; 32,\\ 2x_1+8x_2- x_3+7x_4 &amp; = &amp; 63,\\ -6x_1+6x_2+8x_3-8x_4 &amp; = &amp; 2,\\ 6x_2-4x_3+5x_4 &amp; = &amp; 58; \end{array} \right.\;\; (b) \left\{ \begin{array}{rcr} -x_1 -2x_3- x_4 &amp; = &amp; -6,\\ -5x_1- x_2+6x_3+ x_4 &amp; = &amp; 23,\\ 5x_1-8x_2-9x_3+4x_4 &amp; = &amp; 62,\\ 6x_1-9x_2-5x_3+ x_4 &amp; = &amp; 73; \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equi.png)

![ $$\displaystyle \begin{aligned} (c) \left\{ \begin{array}{rcr} 4x_1 -9x_3- x_4 &amp; = &amp; 37,\\ 7x_1- x_2-5x_3-5x_4 &amp; = &amp; 36,\\ 8x_1-5x_2 +4x_4 &amp; = &amp; -38,\\ x_1-4x_2+9x_3-4x_4 &amp; = &amp; -25; \end{array} \right.\;\; (d) \left\{ \begin{array}{rcr} -8x_1+ x_2-4x_3-8x_4 &amp; = &amp; 7,\\ -7x_2-6x_3+7x_4 &amp; = &amp; 56,\\ -8x_1+3x_2+2x_3-2x_4 &amp; = &amp; -63,\\ -8x_1-3x_2- x_3-4x_4 &amp; = &amp; -6\. \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equj.png)

## ∗3.5 求解关于五个未知数的线性方程组

![ $$\displaystyle \begin{aligned} (a) \left\{ \begin{array}{rcr} 5x_1-8x_2-5x_3+8x_4+8x_5 &amp; = &amp; -5,\\ 2x_2+2x_3+ x_4- x_5 &amp; = &amp; 8,\\ -2x_1+4x_2+3x_3-8x_4+4x_5 &amp; = &amp; -39,\\ 5x_1+6x_2+2x_3-2x_4-4x_5 &amp; = &amp; 32,\\ x_1-2x_2- x_3+2x_4-2x_5 &amp; = &amp; 23; \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equk.png)

![ $$\displaystyle \begin{aligned} (b) \left\{ \begin{array}{rcr} 6x_1- x_2+6x_3+3x_4-7x_5 &amp; = &amp; 6,\\ -4x_1-4x_2+3x_3- x_4-8x_5 &amp; = &amp; -30,\\ -x_1+ x_2 +5x_4- x_5 &amp; = &amp; -22,\\ 4x_1+ x_2-3x_3+3x_4-5x_5 &amp; = &amp; -3,\\ 8x_2+ x_4- x_5 &amp; = &amp; -61\. \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equl.png)

## ∗3.6 求解关于六个未知数的线性方程组

![ $$\displaystyle \begin{aligned} (a) \left\{ \begin{array}{rcr} -x_1 +2x_3+5x_4-2x_5-4x_6 &amp; = &amp; 4,\\ -x_1 -x_2 +x_3-3x_4 +x_5-4x_6 &amp; = &amp; -46,\\ -x_1+5x_2+4x_3 -2x_5 -x_6 &amp; = &amp; -19,\\ x_1-2x_2+4x_3 -2x_5 -x_6 &amp; = &amp; -9,\\ -2x_1-5x_2+3x_3-2x_4-3x_5 &amp; = &amp; -20,\\ 3x_1 +x_2+3x_3 +x_6 &amp; = &amp; 4;\\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equm.png)

![ $$\displaystyle \begin{aligned} (b) \left\{ \begin{array}{rcr} -2x_1-4x_2 -4x_5+5x_6 &amp; = &amp; 2,\\ -x_1+5x_2+3x_3 +5x_5 &amp; = &amp; -12,\\ -2x_1-5x_2+5x_3-3x_4-5x_5-3x_6 &amp; = &amp; -7,\\ -4x_1-5x_2-3x_3+5x_4-2x_5+3x_6 &amp; = &amp; 10,\\ x_1+3x_2-5x_3+4x_4+3x_5+2x_6 &amp; = &amp; 8,\\ -4x_1 +x_2-4x_3+3x_4 +x_5 -x_6 &amp; = &amp; 3.\\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equn.png)

## 3.7

求满足以下性质的实系数四次多项式 `p(x)`：`p(5) = 1` 且 `p(1) = p(2) = p(3) = p(4) = 0`。

## 3.8

参数 `λ` 取何值时，以下方程组

![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x_1 + x_2 &amp; = &amp; 1,\\ \lambda x_1 + x_2 &amp; = &amp; 2,\\ x_1 + \lambda x_2 &amp; = &amp; 4.\\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equo.png)

是相容的？

## 3.9

参数 `λ` 取何值时，线性方程组

![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} x_1 + \lambda x_2 &amp; = &amp; 0, \\ -x_1 + x_2 - x_3 &amp; = &amp; 5, \\ -x_2 + x_3 &amp; = &amp; -4, \\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equp.png)

有唯一解？对于这些 `λ` 值，使用克拉默法则求解该方程组。

## ∗3.10

求解矩阵方程 `A ⋅ X ⋅ B = C`，其中

![ $$\displaystyle \begin{aligned} A = \begin{bmatrix} -3 &amp; 2 &amp; 3 \\ -2 &amp; 1 &amp; 4 \\ 6 &amp; 1 &amp; 2 \\ \end{bmatrix},\, B = \begin{bmatrix} -1 &amp; 0 \\ -1 &amp; 0 \\ \end{bmatrix},\, C = \begin{bmatrix} -13 &amp; 0 \\ -25 &amp; 0 \\ -33 &amp; 0 \\ \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_3_Chapter_TeX_Equ97.png)

(3.97)

注意其中一个乘子矩阵 `B` 的退化性。

## ∗3.11

求解矩阵方程：

1.  (1)

    ![ $$\begin {bmatrix} 6 &amp; 2 \\ 3 &amp; 1\end {bmatrix} \cdot X=\begin {bmatrix}-4 &amp; 4 \\ -2 &amp; 2\end {bmatrix};$$ ](img/480021_1_En_3_Chapter_TeX_IEq25.png)

2.  (2)

    ![ $$X\cdot \begin {bmatrix}15 &amp; -5 \\ -3 &amp; 1 \end {bmatrix}=\begin {bmatrix} 1 &amp; -1 \\ -2 &amp; 1\end {bmatrix};$$ ](img/480021_1_En_3_Chapter_TeX_IEq26.png)

3.  (3)

    ![ $$X\cdot \begin {bmatrix} 6 &amp; -1 &amp; 1 \\ -10 &amp; -5 &amp; 6 \\ 0 &amp; -20 &amp; 23\end {bmatrix}=\begin {bmatrix} 6 &amp; 19 &amp; -22 \\ 10 &amp; 5 &amp; -6 \\ -6 &amp; -19 &amp; 22 \end {bmatrix};$$ ](img/480021_1_En_3_Chapter_TeX_IEq27.png)

4.  (4)

    ![ $$\begin {bmatrix}-1 &amp; 2 &amp; 5 \\ 5 &amp; 3 &amp; -1 \\ 7 &amp; -1 &amp; -11 \end {bmatrix}\cdot X=\begin {bmatrix}-7 &amp; 8 &amp; 2 \\ 2 &amp; 7 &amp; 1 \\ 1 &amp; -1 &amp; 1\end {bmatrix}.$$ ](img/480021_1_En_3_Chapter_TeX_IEq28.png)




## 3.12.

给定一段处理由五个元素组成的一维数组 `a` 的程序代码：

```
for i in range(len(a)):
    temp = a[0]
    for j in range(len(a) - 1):
        a[j] = -2 * a[j + 1]
    a[len(a) - 1] += temp
```

执行此程序代码段后，数组 `a[]` 包含以下元素：`[-32, 32, 32, 32, 16]`。求在执行此代码段之前，数组元素 `a[i]`（其中 `i = 1, …, 5`）的值。

## 3.13.

给定一段处理由七个元素组成的一维数组 `a` 的程序代码：

```
for i in range(len(a)):
    temp = a[0]
    for j in range(len(a) - 1):
        a[j] = 3 * a[j + 1] - 1
    a[len(a) - 2] = -a[len(a) - 2] - temp
```

执行此程序代码段后，数组 `a[]` 包含以下元素：`[365, 608, -769, -499, -409, 107, 5]`。求在执行此代码段之前，数组元素 `a[i]`（`i = 1, …, 7`）的值。

## 3.14.

存在一种称为 **Gauss–Jordan** 消元法的高斯消元法的变体。在 Gauss–Jordan 方法中，系数矩阵不是化为三角形，而是化为对角形。用 Python 实现此方法，并将其渐近复杂度与标准高斯消元法的复杂度进行比较。

## 3.15.

求下列方程组的通解和基础解系：

![ $$\displaystyle \begin{aligned} \mbox{(1)}\left\{ \begin{array}{rcl} x_1-4x_2+x_3 &amp; = &amp; 0, \\ x_1+ x_2-x_3 &amp; = &amp; 0, \\ 3x_1-2x_2-x_3 &amp; = &amp; 0; \\ \end{array} \right.\; \mbox{(2)}\left\{ \begin{array}{rcl} 2x_1- x_2+3x_3+ x_4 &amp; = &amp; 0, \\ 2x_1-5x_2- x_3 &amp; = &amp; 0, \\ 4x_1-7x_2+ x_3+3x_4 &amp; = &amp; 0; \\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equq.png)

![ $$\displaystyle \begin{aligned} \mbox{(3)}\left\{ \begin{array}{rcl} x_1+2x_2 +4x_3 -3x_4 &amp; = &amp; 0, \\ 3x_1+5x_2 +6x_3 -4x_4 &amp; = &amp; 0, \\ 4x_1+5x_2 -2x_3 +3x_4 &amp; = &amp; 0, \\ 3x_1+8x_2+24x_3-19x_4 &amp; = &amp; 0; \\ \end{array} \right.\; \mbox{(4)}\left\{ \begin{array}{rcl} 3x_1+5x_2+2x_3 &amp; = &amp; 0, \\ 4x_1+7x_2+5x_3 &amp; = &amp; 0, \\ x_1+ x_2-4x_3 &amp; = &amp; 0, \\ 2x_1+9x_2+6x_3 &amp; = &amp; 0; \\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equr.png)

![ $$\displaystyle \begin{aligned} \mbox{(5)}\left\{ \begin{array}{rcl} 2x_1+4x_2+6x_3+ x_4 &amp; = &amp; 0, \\ x_1+2x_2+3x_3+ x_4 &amp; = &amp; 0, \\ 3x_1+6x_2+9x_3- x_4 &amp; = &amp; 0, \\ x_1+2x_2+3x_3+5x_4 &amp; = &amp; 0; \\ \end{array} \right.\; \mbox{(6)}\left\{ \begin{array}{rcl} x+2y+3z &amp; = &amp; 0, \\ 2x+3y+4z &amp; = &amp; 0, \\ x+y+z &amp; = &amp; 0; \\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equs.png)

![ $$\displaystyle \begin{aligned} \mbox{(7)}\left\{ \begin{array}{rcl} x_1 -2x_2 +3x_3 -4x_4 &amp; = &amp; 0, \\ 2x_1 -4x_2 +5x_3 +7x_4 &amp; = &amp; 0, \\ 6x_1-12x_2+17x_3 -9x_4 &amp; = &amp; 0, \\ 7x_1-14x_2+19x_3+17x_4 &amp; = &amp; 0\. \\ \end{array} \right. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equt.png)

## 答案与解答

### 3.1

*解答。*

设一台工作站的价格为 `x`，一台笔记本电脑的价格为 `y`。假设 9 台工作站和 7 台笔记本电脑的成本为 `a`。那么，我们得到一个关于未知数 `x` 和 `y` 的线性方程组：

![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} 9x+7y &amp; = &amp; a,\\ 14x+9y &amp; = &amp; \dfrac{3}{2}a.\\ \end{array} \right .\;\; \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equu.png)

其解为 `x = (3/34)a`，`y = (1/34)a`。因此，工作站的价格是笔记本电脑的三倍。

### 3.2

*解答。*

1.  (a)

    该方程组的增广矩阵形式为

    ```
    [ 3 -5 | 13
      2  7 | 81 ]
    ```

    计算所需的行列式：

    ![ $$\Delta = \begin {vmatrix} 3 &amp; -5 \\ 2 &amp; 7 \end {vmatrix} = 21+10 = 31$$ ](img/480021_1_En_3_Chapter_TeX_IEq31.png),

    ![ $$\Delta _x= \begin {vmatrix} 13 &amp; -5 \\ 81 &amp; 7 \end {vmatrix} = 91+405 = 496$$ ](img/480021_1_En_3_Chapter_TeX_IEq32.png).

    因此，`x = Δ_x / Δ = 496 / 31 = 16`。

    `Δ_y = | 3 13; 2 81 | = 243 - 26 = 217`,

    `y = Δ_y / Δ = 217 / 31 = 7`。

2.  (b)

    该方程组的增广矩阵形式为

    ```
    [ 2 -1  3 |  9
      3 -5 -1 | -10
      4 -7  1 | -7 ]
    ```

    `Δ = | 2 -1 3; 3 -5 -1; 4 -7 1 | = -20`,

    `Δ_1 = | 9 -1 3; -10 -5 -1; -7 -7 1 | = -20`,

    `x_1 = Δ_1 / Δ = -20 / -20 = 1`,

    `Δ_2 = | 2 9 3; 3 -10 -1; 4 -7 1 | = -40`,

    `x_2 = Δ_2 / Δ = -40 / -20 = 2`,

    `Δ_3 = | 2 -1 9; 3 -5 -10; 4 -7 -7 | = -60`,

    `x_3 = Δ_3 / Δ = -60 / -20 = 3`。

3.  (c)

    该方程组的增广矩阵形式为

    ```
    [ 1  2  1 | 4
      3 -5  3 | 1
      2  7 -1 | 8 ]
    ```

    `Δ = | 1 2 1; 3 -5 3; 2 7 -1 | = 33`,

    `Δ_x = | 4 2 1; 1 -5 3; 8 7 -1 | = 33`,

    `x = Δ_x / Δ = 33 / 33 = 1`,

    `Δ_y = | 1 4 1; 3 1 3; 2 8 -1 | = 33`,

    `y = Δ_y / Δ = 33 / 33 = 1`,

    `Δ_z = | 1 2 4; 3 -5 1; 2 7 8 | = 33`,

    `z = Δ_z / Δ = 33 / 33 = 1`。

4.  (d)

    该方程组的增广矩阵形式为

    ```
    [ 2 -4  9 | 28
      7  3 -6 | -1
      7  9 -9 |  5 ]
    ```




![ $$\Delta = \begin {vmatrix} 2 &amp; -4 &amp; 9\\ 7 &amp; 3 &amp; -6\\ 7 &amp; 9 &amp; -9 \end {vmatrix}=^{(3)-(2)} \begin {vmatrix} 2 &amp; -4 &amp; 9\\ 7 &amp; 3 &amp; -6\\ 0 &amp; 6 &amp; -3 \end {vmatrix} = 2(-9+36)-7(12-54) = 348$$ ](img/480021_1_En_3_Chapter_TeX_IEq45.png),

![ $$\Delta _x= \begin {vmatrix} 28 &amp; -4 &amp; 9\\ -1 &amp; 3 &amp; -6\\ 5 &amp; 9 &amp; -9 \end {vmatrix}=^{(1)+(3)} \begin {vmatrix} 33 &amp; 5 &amp; 0\\ -1 &amp; 3 &amp; -6\\ 5 &amp; 9 &amp; -9 \end {vmatrix} = 6(297-25)-9(99+5) = 696$$ ](img/480021_1_En_3_Chapter_TeX_IEq46.png),

![ $$x = \dfrac {696}{348} = 2$$ ](img/480021_1_En_3_Chapter_TeX_IEq47.png),

Δ[*y*] =  | 2 28 9 7 −1 −6 7 5 −9 | =^((3)−(2)) | 2 28 9 7 −1 −6 0 6 −3 | = 2(3+36)−7(−84−54) = 1044,

![ $$y = \dfrac {1044}{348} = 3$$ ](img/480021_1_En_3_Chapter_TeX_IEq48.png),

Δ[*z*] =  | 2−4 28 7 3 −1 7 9 5 | =^((3)−(2)) | 2−4 28 7 3 −1 0 6 6 | = 2(18+6)−7(−24−168) = 1392,

![ $$z = \dfrac {1392}{348} = 4$$ ](img/480021_1_En_3_Chapter_TeX_IEq49.png).

5. (e)

该方程组的增广矩阵形式为

[ 7 2 3|15 5 −3 2|15 10−115|36 ].

![ $$\Delta = \begin {vmatrix} 7 &amp; 2 &amp; 3 \\ 5 &amp; -3 &amp; 2 \\ 10 &amp; -11 &amp; 5 \end {vmatrix}=^{(3)-2(2)} \begin {vmatrix} 7 &amp; 2 &amp; 3 \\ 5 &amp; -3 &amp; 2 \\ 0 &amp; -5 &amp; 1 \end {vmatrix} = 5(14-15)+(-21-10) = -36$$ ](img/480021_1_En_3_Chapter_TeX_IEq50.png),

![ $$\Delta _x = \begin {vmatrix} 15 &amp; 2 &amp; 3 \\ 15 &amp; -3 &amp; 2 \\ 36 &amp; -11 &amp; 5 \end {vmatrix}=^{(2)-(1)} \begin {vmatrix} 15 &amp; 2 &amp; 3 \\ 0 &amp; -5 &amp; -1 \\ 36 &amp; -11 &amp; 5 \end {vmatrix} = -72$$ ](img/480021_1_En_3_Chapter_TeX_IEq51.png),

![ $$x = \dfrac {-72}{-36} = 2$$ ](img/480021_1_En_3_Chapter_TeX_IEq52.png),

Δ[*y*] =  | 7 153 5 15 2 10365 | =^((2)−(1)) | 7 15 3 −2 0 −1 10 36 5 | = 2(75−108)+(252−150) = 36,

![ $$y = \dfrac {36}{-36} = -1$$ ](img/480021_1_En_3_Chapter_TeX_IEq53.png),

Δ[*z*] =  | 7 2 15 5 −3 15 10 11 36 | = −36,

![ $$z = \dfrac {-36}{-36} = 1$$ ](img/480021_1_En_3_Chapter_TeX_IEq54.png).

6. (f)

该方程组的增广矩阵形式为

[ 11 1 | 36 2 0−3|−17 6 0−5| 7 ].

![ $$ \Delta = \begin {vmatrix} 1 &amp; 1 &amp; 1 \\ 2 &amp; 0 &amp; -3 \\ 6 &amp; 0 &amp; -5 \end {vmatrix} = -(-10+18) = -8 $$ ](img/480021_1_En_3_Chapter_TeX_IEq55.png),

![ $$ \Delta _x= \begin {vmatrix} 36 &amp; 1 &amp; 1 \\ -17 &amp; 0 &amp; -3\\ 7 &amp; 0 &amp; -5 \end {vmatrix} = -(85+21) = -106 $$ ](img/480021_1_En_3_Chapter_TeX_IEq56.png),

![ $$x = \dfrac {-106}{-8} = \dfrac {53}{4}$$ ](img/480021_1_En_3_Chapter_TeX_IEq57.png).

![../images/480021_1_En_3_Chapter/480021_1_En_3_IEq58_HTML.gif](img/480021_1_En_3_IEq58_HTML.gif),

![ $$y = \dfrac {-66}{-8} = \dfrac {33}{4}$$ ](img/480021_1_En_3_Chapter_TeX_IEq59.png),

![ $$\Delta _z= \begin {vmatrix} 1 &amp; 1 &amp; 36 \\ 2 &amp; 0 &amp; -17\\ 6 &amp; 0 &amp; 7 \end {vmatrix} = -(14+17\cdot 6) = -116 $$ ](img/480021_1_En_3_Chapter_TeX_IEq60.png),

![ $$z = \dfrac {-116}{-8} = \dfrac {29}{2}$$ ](img/480021_1_En_3_Chapter_TeX_IEq61.png).

7. (g)

该方程组的增广矩阵形式为

![ $$\begin {bmatrix} 3 &amp; 2 &amp; 1 &amp; | &amp; 5\\ 1 &amp; 1 &amp; -1 &amp; | &amp; 0\\ 4 &amp; -1 &amp; 5 &amp; | &amp; 3 \end {bmatrix}$$ ](img/480021_1_En_3_Chapter_TeX_IEq62.png).

Δ =  | 3 2 1 1 1 −1 4 −1 5 | =^([1]−[2]) | 1 2 1 0 1 −1 5 −1 4 | =^([3]+[2]) | 1 2 3 0 1 0 5 −14 | = 4−15 = −11,

![ $$\Delta _1= \begin {vmatrix} 5 &amp; 2 &amp; 1\\ 0 &amp; 1 &amp; -1\\ 3 &amp; -1 &amp; 5 \end {vmatrix}=^{[3]+[2]} \begin {vmatrix} 5 &amp; 2 &amp; 3\\ 0 &amp; 1 &amp; 0\\ 3 &amp; -1 &amp; 4 \end {vmatrix} = 20-9 = 11,$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq63.png)

![ $$x_1 = \dfrac {11}{-11} = -1$$ ](img/480021_1_En_3_Chapter_TeX_IEq64.png).

Δ[2] =  | 35 1 1 0 −1 4 3 5 | =^([1]+[3]) | 45 1 0 0 −1 9 3 5 | = 12−45 = −33,

![ $$x_2 = \dfrac {-33}{-11} = 3$$ ](img/480021_1_En_3_Chapter_TeX_IEq65.png),

Δ[3] =  | 3 2 5 1 1 0 4 −13 | =^([1]−[2]) | 1 2 5 0 1 0 5 −13 | = 3−25 = −22,

![ $$x_3 = \dfrac {-22}{-11} = 2$$ ](img/480021_1_En_3_Chapter_TeX_IEq66.png).

## 3.3 解答。

1. (a)

对增广系统矩阵执行以下初等变换：

![../images/480021_1_En_3_Chapter/480021_1_En_3_IEq67_HTML.gif](img/480021_1_En_3_IEq67_HTML.gif).

由此可得 ![ $$x_3 = \dfrac {38}{19} = 2$$ ](img/480021_1_En_3_Chapter_TeX_IEq68.png),

− 3*x* [2] = −35 + 14 = −21, *x* [2] = 7,

*x* [1] = 18 − 2 − 7 = 9.

最终答案为 [*x* [1], *x* [2], *x* [3]]^(*T*) = [9, 7, 2]^(*T*).

2. (b)

对增广系统矩阵执行以下初等变换：

![../images/480021_1_En_3_Chapter/480021_1_En_3_IEq69_HTML.gif](img/480021_1_En_3_IEq69_HTML.gif).

由此可得 ![ $$x_3 = \dfrac {-34}{34} = -1$$ ](img/480021_1_En_3_Chapter_TeX_IEq70.png),

11*x* [2] = −18 − 4 = −22, *x* [2] = −2,

2*x* [1] = −6 − 2 + 10 = 2, *x* [1] = 1.

我们得到答案：[*x* [1], *x* [2], *x* [3]]^(*T*) = [1, −2, 1]^(*T*).

3. (c)

对增广系统矩阵执行以下初等变换：

![../images/480021_1_En_3_Chapter/480021_1_En_3_IEq71_HTML.gif](img/480021_1_En_3_IEq71_HTML.gif).

由此可得 *x* [3] = −2,

− 16*x* [2] = −46 + 30 = −16, *x* [2] = 1,

− 4*x* [1] = −10 − 6 + 4 = −12, *x* [1] = 3.

我们得到答案：[*x* [1], *x* [2], *x* [3]]^(*T*) = [3, 1, −2]^(*T*).

4. (d)

对增广系统矩阵执行以下初等变换：



![ $$\begin {bmatrix} 5 &amp; 3 &amp; -3 &amp; | &amp; 8\\ -4 &amp; -3 &amp; -2 &amp; | &amp; 1\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{(2) - 2(3)} \begin {bmatrix} 5 &amp; 3 &amp; -3 &amp; | &amp; 8\\ 0 &amp; -9 &amp; -14 &amp; | &amp; 59\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{2\cdot (1)} \\ \to \begin {bmatrix} 10 &amp; 6 &amp; -6 &amp; | &amp; 16\\ 0 &amp; -9 &amp; -14 &amp; | &amp; 59\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{(1)+5(3)} \begin {bmatrix} 0 &amp; 21 &amp; 24 &amp; | &amp; -129\\ 0 &amp; -9 &amp; -14 &amp; | &amp; 59\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{\frac {1}{3}(1)}\\ \to \begin {bmatrix} 0 &amp; 7 &amp; 8 &amp; | &amp; -43\\ 0 &amp; -9 &amp; -14 &amp; | &amp; 59\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{7\cdot (2)} = \begin {bmatrix} 0 &amp; 7 &amp; 8 &amp; | &amp; -43\\ 0 &amp; -63 &amp; -98 &amp; | &amp; 413\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{(2)+9(1)} \\ \to \begin {bmatrix} 0 &amp; 7 &amp; 8 &amp; | &amp; -43\\ 0 &amp; 0 &amp; -26 &amp; | &amp; 26\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{\substack {(1)\leftrightarrow (3)\\(3)\leftrightarrow (2)}} \begin {bmatrix} -2 &amp; 3 &amp; 6 &amp; | &amp; -29\\ 0 &amp; 7 &amp; 8 &amp; | &amp; -43\\ 0 &amp; 0 &amp; -26 &amp; | &amp; 26 \end {bmatrix} $$ ](img/480021_1_En_3_Chapter_TeX_IEq72.png)。

由此可得 `x[3]` = −1，

`7*x[2]` = −43 + 8 = −35，`x[2]` = −5，

`−2*x[1]` = −29 + 6 + 15 = −8，`x[1]` = 4。

我们得到答案：`[x[1], x[2], x[3]]^(T)` = [4, −5, −1]^(T)。

## 3.4 解答。

### (a)

对增广系统矩阵执行以下初等变换：

![ $$ \begin {bmatrix} -2 &amp; 7 &amp; 4 &amp; 0 &amp; | &amp; 32 \\ 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63 \\ -3 &amp; 3 &amp; 4 &amp; -4 &amp; | &amp; 1 \\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58 \end {bmatrix}\to ^{(1)+(2)} \begin {bmatrix} 0 &amp; 15 &amp; 3 &amp; 7 &amp; | &amp; 95 \\ 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63 \\ -3 &amp; 3 &amp; 4 &amp; -4 &amp; | &amp; 1 \\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58 \end {bmatrix} \\ = \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63 \\ 0 &amp; 15 &amp; 3 &amp; 7 &amp; | &amp; 95 \\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58 \\ -3 &amp; 3 &amp; 4 &amp; -4 &amp; | &amp; 1 \end {bmatrix}\to ^{2(4)+3(1)} \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63\\ 0 &amp; 15 &amp; 3 &amp; 7 &amp; | &amp; 95\\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58\\ 0 &amp; 30 &amp; 5 &amp; 13 &amp; | &amp; 191 \end {bmatrix}\to ^{2\cdot (2)} \\ \to \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63\\ 0 &amp; 30 &amp; 6 &amp; 14 &amp; | &amp; 190\\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58\\ 0 &amp; 30 &amp; 5 &amp; 13 &amp; | &amp; 191 \end {bmatrix}\to ^{\substack {(2)-(4)\\(4)-5(3)}} \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63\\ 0 &amp; 0 &amp; 1 &amp; 1 &amp; | &amp; -1\\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58\\ 0 &amp; 0 &amp; 25 &amp; -12 &amp; | &amp; -99 \end {bmatrix}\to ^{(4)-25(2)} \\ \to \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63\\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58\\ 0 &amp; 0 &amp; 1 &amp; 1 &amp; | &amp; -1\\ 0 &amp; 0 &amp; 0 &amp; -37 &amp; | &amp; -74 \end {bmatrix} $$ ](img/480021_1_En_3_Chapter_TeX_IEq73.png)，

![ $$x_4 = \dfrac {-74}{-37} = 2$$ ](img/480021_1_En_3_Chapter_TeX_IEq74.png)，

`x[3]` = −1 − 2 = −3，

`6*x[2]` = 58 − 12 − 10 = 36，`x[2]` = 6，

`2*x[1]` = 63 − 48 − 3 − 14 = −2，`x[1]` = −1。

写出答案：`[x[1], x[2], x[3], x[4]]^(T)` = [−1, 6, −3, 2]^(T)。

### (b)

对增广系统矩阵执行以下初等变换：

![ $$ \begin {bmatrix} -1 &amp; 0 &amp; -2 &amp; -1 &amp; | &amp; -6 \\ -5 &amp; -1 &amp; 6 &amp; 1 &amp; | &amp; 23 \\ 5 &amp; -8 &amp; -9 &amp; 4 &amp; | &amp; 62 \\ 6 &amp; -9 &amp; -5 &amp; 1 &amp; | &amp; 73 \end {bmatrix}\to ^{(1)\cdot (-1)} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ -5 &amp; -1 &amp; 6 &amp; 1 &amp; | &amp; 23\\ 5 &amp; -8 &amp; -9 &amp; 4 &amp; | &amp; 62\\ 6 &amp; -9 &amp; -5 &amp; 1 &amp; | &amp; 73 \end {bmatrix}\to ^{(3)+(2)} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ -5 &amp; -1 &amp; 6 &amp; 1 &amp; | &amp; 23\\ 0 &amp; -9 &amp; -3 &amp; 5 &amp; | &amp; 85\\ 6 &amp; -9 &amp; -5 &amp; 1 &amp; | &amp; 73 \end {bmatrix}\to ^{\substack {(2)+5(1)\\(4)-6(1)}} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; -9 &amp; -3 &amp; 5 &amp; | &amp; 85\\ 0 &amp; -9 &amp; -17 &amp; -5 &amp; | &amp; 37 \end {bmatrix}\to ^{(4)-(3)}\\ \to \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; -9 &amp; -3 &amp; 5 &amp; | &amp; 85\\ 0 &amp; 0 &amp; -14 &amp; -10 &amp; | &amp; -48 \end {bmatrix}\to ^{\frac {-1}{2}(4)} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; -9 &amp; -3 &amp; 5 &amp; | &amp; 85\\ 0 &amp; 0 &amp; 7 &amp; 5 &amp; | &amp; 24 \end {bmatrix}\to ^{(3)-9(2)}\\ \to \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; 0 &amp; -147 &amp; -49 &amp; | &amp; -392\\ 0 &amp; 0 &amp; 7 &amp; 5 &amp; | &amp; 24 \end {bmatrix}\to ^{(3)+21(4)} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; 0 &amp; 0 &amp; 56 &amp; | &amp; 112\\ 0 &amp; 0 &amp; 7 &amp; 5 &amp; | &amp; 24 \end {bmatrix}\to ^{(3)\leftrightarrow (4)} \\ \to \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; 0 &amp; 7 &amp; 5 &amp; | &amp; 24\\ 0 &amp; 0 &amp; 0 &amp; 56 &amp; | &amp; 112 \end {bmatrix} $$ ](img/480021_1_En_3_Chapter_TeX_IEq75.png)，

![ $$x_4 = \dfrac {112}{56} = 2$$ ](img/480021_1_En_3_Chapter_TeX_IEq76.png)，

`7*x[3]` = 24 − 10 = 14，`x[3]` = 2，

`−x[2]` = 53 − 12 − 32，`x[2]` = −9，

`x[1]` = 6 − 2 − 4 = 0。

写出答案：`[x[1], x[2], x[3], x[4]]^(T)` = [0, −9, 2, 2]^(T)。

### (c)

对增广系统矩阵执行以下初等变换：




![ $$ \begin {bmatrix} 4 &amp; 0 &amp; -9 &amp; -1 &amp; | &amp; 37\\ 7 &amp; -1 &amp; -5 &amp; -5 &amp; | &amp; 36\\ 8 &amp; -5 &amp; 0 &amp; 4 &amp; | &amp; -38\\ 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25 \end {bmatrix}\to ^{\substack {(1)-4(4)\\(2)-7(4)\\(3)-8(4)\\ (1)\leftrightarrow (2)\\(1)\leftrightarrow (4)\\(3)\leftrightarrow (4)}}= \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 16 &amp; -45 &amp; 15 &amp; | &amp; 137\\ 0 &amp; 27 &amp; -68 &amp; 23 &amp; | &amp; 211\\ 0 &amp; 27 &amp; -72 &amp; 36 &amp; | &amp; 162 \end {bmatrix}\to ^{\frac {1}{9}\cdot (4)}\\ \to \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 16 &amp; -45 &amp; 15 &amp; | &amp; 137\\ 0 &amp; 27 &amp; -68 &amp; 23 &amp; | &amp; 211\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{(3)-9(4)} \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 16 &amp; -45 &amp; 15 &amp; | &amp; 137\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{ 3\cdot (2)}\\ \to \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 48 &amp; -135 &amp; 45 &amp; | &amp; 411\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{(2)-16(4)} \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 0 &amp; -7 &amp; -19 &amp; | &amp; 123\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{4\cdot (2)}\\ \to \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 0 &amp; -28 &amp; -76 &amp; | &amp; 492\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{\substack {(2)+7(3)\\(2)\leftrightarrow (4)}} \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 0 &amp; 0 &amp; -167 &amp; | &amp; 835 \end {bmatrix} $$ ](img/480021_1_En_3_Chapter_TeX_IEq77.png),

![ $$x_4= \dfrac {835}{-167} = -5$$ ](img/480021_1_En_3_Chapter_TeX_IEq78.png),

4`x`[3] = 49 − 65 = −16, `x`[3] = −4,

3`x`[2] = 18 − 32 + 20 = 6, `x`[2] = 2,

`x`[1] = −25 + 8 + 36 − 20 = −1.

写出答案：[`x`[1], `x`[2], `x`[3], `x`[4]]^(`T`) = [−1, 2, −4, −5]^(`T`).

4. (d)

对增广系统矩阵执行以下初等变换：

![ $$ \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; -7 &amp; -6 &amp; 7 &amp; | &amp; 56\\ -8 &amp; 3 &amp; 2 &amp; -2 &amp; | &amp; -63\\ -8 &amp; -3 &amp; -1 &amp; -4 &amp; | &amp; -6 \end {bmatrix}\to ^{\substack {(3)-(1)\\(4)-(1)}} \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; -7 &amp; -6 &amp; 7 &amp; | &amp; 56\\ 0 &amp; 2 &amp; 6 &amp; 6 &amp; | &amp; -70\\ 0 &amp; -4 &amp; 3 &amp; 4 &amp; | &amp; -13 \end {bmatrix}\to ^{\dfrac {1}{2}(3)}\\ \to \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; -7 &amp; -6 &amp; 7 &amp; | &amp; 56\\ 0 &amp; 1 &amp; 3 &amp; 3 &amp; | &amp; -35\\ 0 &amp; -4 &amp; 3 &amp; 4 &amp; | &amp; -13 \end {bmatrix}\to ^{\substack {(2)+7(3)\\(4)+4(3)}} \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; 0 &amp; 15 &amp; 28 &amp; | &amp; -189\\ 0 &amp; 1 &amp; 3 &amp; 3 &amp; | &amp; -35\\ 0 &amp; 0 &amp; 15 &amp; 16 &amp; | &amp; -153 \end {bmatrix}\to ^{(4)-(2)}\\ \to \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; 0 &amp; 15 &amp; 28 &amp; | &amp; -189\\ 0 &amp; 1 &amp; 3 &amp; 3 &amp; | &amp; -35\\ 0 &amp; 0 &amp; 0 &amp; -12 &amp; | &amp; 36 \end {bmatrix},\\ $$ ](img/480021_1_En_3_Chapter_TeX_IEq79.png)

![ $$x_4 = \dfrac {36}{-12} = -3$$ ](img/480021_1_En_3_Chapter_TeX_IEq80.png),

15`x`[3] = 84 − 189, `x`[3] = −7,

`x`[2] = −35 + 9 + 21 = −5,

−8`x`[1] = 7 − 24 − 28 + 5 = −40, `x`[1] = 5.

写出答案：[`x`[1], `x`[2], `x`[3], `x`[4]]^(`T`) = [5, −5, −7, −3]^(`T`).

1. 3.5 *答案：*

    1. (a)

        [`x`[1], `x`[2], `x`[3], `x`[4], `x`[5]]^(`T`) = [6, −6, 7, 0, −6]^(`T`);

    2. (b)

        [`x`[1], `x`[2], `x`[3], `x`[4], `x`[5]]^(`T`) = [6, −7, −1, −1, 4]^(`T`).

1. 3.6 *答案：*

    1. (a)

        [`x`[1], `x`[2], `x`[3], `x`[4], `x`[5], `x`[6]]^(`T`) = [5, 0, −5, 5, −5, 4]^(`T`);

    2. (b)

        [`x`[1], `x`[2], `x`[3], `x`[4], `x`[5], `x`[6]]^(`T`) = [1, −2, −2, 0, 1, 0]^(`T`).

1. 3.7

    *解。*

    实系数四次多项式可以表示为：
    ![ $$\displaystyle \begin{aligned} p(x) = a_4x⁴ + a_3x³ + a_2x² + a_1x + a_0, \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equv.png)
    其中 ![ $$a_0,a_1,\dots ,a_4\in \mathbb {R}$$ ](img/480021_1_En_3_Chapter_TeX_IEq81.png) 是未知系数。我们得到关于系数 `a`[`i`] 的线性方程组：
    ![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{l} 5⁴a_4+5³a_3+5²a_2+5a_1+a_0 = 1,\\ 1⁴a_4+1³a_3+1²a_2+1a_1+a_0 = 0,\\ 2⁴a_4+2³a_3+2²a_2+2a_1+a_0 = 0,\\ 3⁴a_4+3³a_3+3²a_2+3a_1+a_0 = 0,\\ 4⁴a_4+4³a_3+4²a_2+4a_1+a_0 = 0\. \end{array} \right . \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equw.png)
    写出该方程组的矩阵并化为阶梯形：
    ![ $$\displaystyle \begin{aligned} \begin{bmatrix} 625 &amp; 125 &amp; 25 &amp; 5 &amp; 1 &amp; | &amp; 1\\ 1 &amp; 1 &amp; 1 &amp; 1 &amp; 1 &amp; | &amp; 0\\ 16 &amp; 8 &amp; 4 &amp; 2 &amp; 1 &amp; | &amp; 0\\ 81 &amp; 27 &amp; 9 &amp; 3 &amp; 1 &amp; | &amp; 0\\ 256 &amp; 64 &amp; 16 &amp; 4 &amp; 1 &amp; | &amp; 0 \end{bmatrix} \to \begin{bmatrix} 1 &amp; 1 &amp; 1 &amp; 1 &amp; 1 &amp; | &amp; 0\\ 0 &amp; 8 &amp; 12 &amp; 14 &amp; 15 &amp; | &amp; 0\\ 0 &amp; 0 &amp; 6 &amp; 9 &amp; 10 &amp; | &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 24 &amp; 50 &amp; | &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; 1 &amp; | &amp; 1 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equx.png)
    我们求得 `a`[`i`] 的值：
    ![../images/480021_1_En_3_Chapter/480021_1_En_3_Equy_HTML.png](img/480021_1_En_3_Equy_HTML.png)
    因此，所求的四次多项式等于
    ![ $$\displaystyle \begin{aligned} p(x) = \dfrac{1}{24}(x⁴ - 10x³ + 35x² - 50x + 24). \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equz.png)

1. 3.8

    *解。*

    线性方程组相容的充分必要条件是系统矩阵的秩等于增广系统矩阵的秩。




求基本矩阵的秩：
![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 & 1\\ \lambda & 1\\ 1 & \lambda \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equaa.png)
![ $$\displaystyle \begin{aligned} A\rightarrow{}^{\substack{(2)-\lambda (1)\\(3)-(1)}} \begin{bmatrix} 1 & 1\\ 0 & 1-\lambda \\ 0 & \lambda -1 \end{bmatrix} \rightarrow{}^{(3)+(2)} \begin{bmatrix} 1 & 1\\ 0 & 1-\lambda \\ 0 & 0 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equab.png)
因此，
![ $$\displaystyle \begin{aligned} \mathrm{rk}\,A = \left \{ \begin{array}{l} 2,\;\text{ if }\lambda \neq 1,\\ 1,\;\text{ if }\lambda = 1\. \end{array} \right . \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equac.png)

计算增广矩阵的秩：
![ $$\displaystyle \begin{aligned} (A | B) = \begin{bmatrix} 1 & 1 & | & 1\\ \lambda & 1 & | & 2\\ 1 & \lambda & | & 4 \end{bmatrix} \rightarrow{}^{\substack{(2)-\lambda (1)\\(3)-(1)}} \begin{bmatrix} 1 & 1 & | & 1\\ 0 & 1-\lambda & | & 2-\lambda \\ 0 & \lambda -1 & | & 3 \end{bmatrix} \rightarrow{}^{(2)+(3)} \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equad.png)
![ $$\displaystyle \begin{aligned} \rightarrow \begin{bmatrix} 1 & 1 & | & 1\\ 0 & 1-\lambda & | & 2-\lambda \\ 0 & 0 & | & 5-\lambda \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equae.png)
于是，
![ $$\displaystyle \begin{aligned} \mathrm{rk}\,(A | B)= \left \{ \begin{array}{l} 2,\;\text{ if }\lambda = 5,\\ 3,\;\text{ if }\lambda \neq 5\. \end{array} \right . \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equaf.png)

当 `λ = 5` 时，满足条件 `rk A = rk (A|B)`。因此，当 `λ = 5` 时，该方程组是相容的。

## 3.9

*答案：*

当 `λ ≠ 0` 时，该方程组有唯一解。对于这样的 `λ` 值，方程组的解的形式为 `x[1] = −1`，`x[2] = λ^(−1)`，`x[3] = λ^(−1) − 4`。

## 3.10

*解。*

由于矩阵 `A` 的大小为 `3 × 3`，矩阵 `B` 的大小为 `2 × 2`，因此未知矩阵 `X` 可以表示为：
![ $$\displaystyle \begin{aligned} X= \begin{bmatrix} a & b \\ c & d \\ e & f \end{bmatrix}, \text{ where }a,b,c,d,e,f\text{ are some real numbers}. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equag.png)
将此矩阵代入方程 `A ⋅ X ⋅ B = C`，我们得到一个关于未知数 `a`、`b`、…、`f` 的线性方程组：
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equah_HTML.png](img/480021_1_En_3_Equah_HTML.png)
将增广系统矩阵化为阶梯形：
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equai_HTML.png](img/480021_1_En_3_Equai_HTML.png)
我们选择，例如，![ $$M_{1,3,5}^{1,2,3}\neq 0$$ ](img/480021_1_En_3_Chapter_TeX_IEq82.png) 作为基本子式。因此，`b`、`d`、`f` 是自变量，变量 `a`、`c`、`e` 由它们表示：
![../images/480021_1_En_3_Chapter/480021_1_En_3_Equaj_HTML.png](img/480021_1_En_3_Equaj_HTML.png)

## 3.11

*答案：*

1.  (1)
    ![ $$ X= \begin {bmatrix} a & b \\ -2-3a & 2-3b \end {bmatrix}, \text{ where } a,b\in \mathbb {R}; $$ ](img/480021_1_En_3_Chapter_TeX_IEq83.png)

2.  (2)
    ![ $$X\in \varnothing $$ ](img/480021_1_En_3_Chapter_TeX_IEq84.png)，即无解；

3.  (3)
    ![ $$ X= \dfrac {1}{5} \begin {bmatrix} 5a & 3(a-1) & -a-4\\ 5d & 3d-5 & -d\\ 5g & 3(g+1) & 4-g \end {bmatrix}, \text{ where } a,d,g\in \mathbb {R}; $$ ](img/480021_1_En_3_Chapter_TeX_IEq85.png)

4.  (4)
    ![ $$ X\in \varnothing . $$ ](img/480021_1_En_3_Chapter_TeX_IEq86.png)

## 3.12

*解。*

用 `a[1]`、`a[2]`、…、`a[5]` 表示数组 `a[]` 元素的初始值。执行程序段代码后，数组 `a[]` 将包含以下元素：

`16a[1]+16a[5]`，
`-8a[1]+16a[2]-8a[5]`，
`4a[1]-8a[2]+16a[3]+4a[5]`，
`-2a[1]+4a[2]-8a[3]+16a[4]-2a[5]`，
`a[1]-2a[2]+4a[3]-8a[4]+17a[5]`。

我们得到一个包含五个未知数的线性方程组。其解为 `a1 = −4`，`a1 = 1`，`a1 = 3`，`a1 = 3`，`a1 = 2`。因此，初始数组的形式为 `4 1 3 3 2`。

## 3.13

*答案：* `14 5 2 1 1 1 5`。

## 3.14

*解。*

```python
import math

def gauss_jordan_elimination(A, B):
    m = len(A)
    n = len(A[0])
    if len(B) != m:
        raise ValueError
    C = [[A[i][j] if j != n else B[i]
          for j in range(n+1)] for i in range(m)]
    for r in range(n):
        max_row_pos = r
        # Pivoting strategy
        for i in range(r + 1, n):
            if abs(C[i][r]) > abs(C[max_row_pos][r]):
                max_row_pos = i
        C[r], C[max_row_pos] = C[max_row_pos], C[r]
        if math.isclose(C[r][r], 0):
            continue
        for i in range(n):
            factor = C[i][r] / C[r][r]
            for j in range(n + 1):
                if i != r and j != r:
                    C[i][j] -= factor * C[r][j]
        for i in range(n):
            if i != r:
                C[i][r] = 0.0
        for j in range(n + 1):
            if j != r:
                C[r][j] /= C[r][r]
        C[r][r] = 1.0
    answer = [0] * n
    for i in range(n):
        if not math.isclose(C[i][i], 0):
            answer[i] = C[i][n] / C[i][i]
        elif not math.isclose(C[i][n], 0):
            return None
    return answer
```

让我们给出一个调用函数 `gauss_jordan_elimination()` 的示例：

```python
size = 100
A = [[0 for j in range(size)]
    for i in range(size)]
B = [0 for i in range(size)]
for i in range(size):
    for j in range(size):
        A[i][j] = 1 if j == i else 0
for i in range(size):
    B[i] = float(i)
print(A)
print(B)
print(gauss_jordan_elimination(A, B))
```

高斯-约当方法的渐近复杂度与高斯方法的复杂度相同，等于 `O(n³)`，其中 `n` 是初始方程组的方程个数 [58]。

## 3.15

*解。*

1.  (1)
    用 `A` 表示系统矩阵，并将其化为上三角形式。
    ![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 & -4 & 1 \\ 1 & 1 & -1 \\ 3 & -2 & -1 \end{bmatrix} \to{}^{\substack{(2)-(1)\\(3)-3(1)}} \begin{bmatrix} 1 & -4 & 1 \\ 0 & 5 & -2 \\ 0 & 10 & -4 \end{bmatrix} \to{}^{(3)-2(2)} \begin{bmatrix} 1 & -4 & 1 \\ 0 & 5 & -2 \\ 0 & 0 & 0 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equak.png)

    矩阵的秩等于二，变量的个数等于三。这意味着该方程组将有 `3 − 2 = 1` 个自由变量。

    写出所得方程：
    ![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1-4x_2+x_3 & = & 0, \\ 5x_2-2x_3 & = & 0\. \end{array} \right . \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equal.png)
    选择 `x[3]` 作为自变量：
    ![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1 & = & \dfrac{3}{5}x_3, \\ {} x_2 & = & \dfrac{2}{5}x_3\. \\ \end{array} \right . \end{aligned}$$ ](img/480021_1_En_3_Chapter_TeX_Equam.png)

    结果我们得到基础解系：`{[3, 2, 5]^(*)T}`。



2.  (2)写出系统矩阵 `A` 并将其化为上三角形式。
    $$
    \begin{aligned}
    A&= \begin{bmatrix} 2 & -1 & 3 & 1\\ 2 & -5 & -1 & 0\\ 4 & -7 & 1 & 3 \end{bmatrix} \to{}^{\substack{(2)-(1)\\(3)-2(1)}} \begin{bmatrix} 2 & -1 & 3 & 1\\ 0 & -4 & -4 & -1\\ 0 & -5 & -5 & 1 \end{bmatrix} \to ^{-1(2)}\\
    & \quad \to \begin{bmatrix} 2 & -1 & 3 & 1\\ 0 & 4 & 4 & 1\\ 0 & -5 & -5 & 1 \end{bmatrix} \to{}^{4(3)+5(2)} \begin{bmatrix} 2 & -1 & 3 & 1\\ 0 & 4 & 4 & 1\\ 0 & 0 & 0 & 9 \end{bmatrix}.
    \end{aligned}
    $$
    显然，矩阵的秩为 `rk A = 3`，变量个数为 4。因此，系统将有 `4 - 3 = 1` 个自由变量。写出所得方程：
    $$
    \begin{aligned}
    \left \{ \begin{array}{rcl} 2x_1- x_2+3x_3+ x_4 & = & 0, \\ 4x_2+4x_3+ x_4 & = & 0, \\ 9x_4 & = & 0. \\ \end{array} \right .
    \end{aligned}
    $$
    选择 `x[3]` 作为自变量：
    $$
    \begin{aligned}
    \left \{ \begin{array}{rcl} x_1 & = & -2x_3, \\ x_2 & = & -x_3, \\ x_4 & = & 0. \\ \end{array} \right .
    \end{aligned}
    $$
    基础解系为 `{[-2, -1, 1, 0]^(T)}`。

3.  (3)写出系统矩阵 `A` 并将其化为上三角形式。
    $$
    \begin{aligned}
    A= \begin{bmatrix} 1 & 2 & 4 & -3\\ 3 & 5 & 6 & -4\\ 4 & 5 & -2 & 3\\ 3 & 8 & 24 & -19 \end{bmatrix} \to{}^{\substack{(4)- (2)\\(2)-3(1)\\(3)-4(1)}} \begin{bmatrix} 1 & 2 & 4 & -3 \\ 0 & -1 & -6 & 5 \\ 0 & -3 & -18 & 15 \\ 0 & 3 & 18 & -15 \end{bmatrix}.
    \end{aligned}
    $$
    注意第二、第三和第四行成比例：
    $$
    \begin{aligned}
    A\to \begin{bmatrix} 1 & 2 & 4 & -3\\ 0 & -1 & -6 & 5 \end{bmatrix}.
    \end{aligned}
    $$
    矩阵的秩 `rk A = 2`，变量个数为 4。因此，系统将有 `4 - 2 = 2` 个自由变量。写出所得方程：
    $$
    \begin{aligned}
    \left \{ \begin{array}{rcl} x_1+2x_2+4x_3-3x_4 & = & 0, \\ - x_2-6x_3+5x_4 & = & 0. \end{array} \right .
    \end{aligned}
    $$
    选择 `x[3]` 和 `x[4]` 作为自变量：
    $$
    \begin{aligned}
    \left \{ \begin{array}{rcl} x_1 & = & 8x_3-7x_4, \\ x_2 & = & -6x_3+5x_4. \end{array} \right .
    \end{aligned}
    $$
    基础解系为 `{[8, -6, 1, 0]^(T), [-7, 5, 0, 1]^(T)}`。

4.  (4)写出系统矩阵 `A` 并将其化为上三角形式。
    $$
    \begin{aligned}
    A&= \begin{bmatrix} 3 & 5 & 2\\ 4 & 7 & 5\\ 1 & 1 & -4\\ 2 & 9 & 6 \end{bmatrix} \to ^{(1)\leftrightarrow (3)} \begin{bmatrix} 1 & 1 & -4\\ 4 & 7 & 5\\ 3 & 5 & 2\\ 2 & 9 & 6 \end{bmatrix} \to{}^{\substack{(2)-4(1)\\(3)-3(1)\\(4)-2(1)}} \begin{bmatrix} 1 & 1 & -4 \\ 0 & 3 & 21 \\ 0 & 2 & 14 \\ 0 & 7 & 14 \end{bmatrix} \to{}^{(4)-(3)} \\
    & \quad \to \begin{bmatrix} 1 & 1 & -4 \\ 0 & 3 & 21 \\ 0 & 2 & 14 \\ 0 & 5 & 0 \end{bmatrix} \to{}^{3(3)-2(2)} \begin{bmatrix} 1 & 1 & -4 \\ 0 & 3 & 21 \\ 0 & 0 & 0 \\ 0 & 5 & 0 \end{bmatrix}.
    \end{aligned}
    $$
    第三行完全由零元素组成，可以从系统矩阵中消去。
    $$
    \begin{aligned}
    \begin{bmatrix} 1 & 1 & -4\\ 0 & 3 & 21\\ 0 & 5 & 0 \end{bmatrix} \to ^{(2)\leftrightarrow (3)} \begin{bmatrix} 1 & 1 & -4\\ 0 & 5 & 0\\ 0 & 3 & 21 \end{bmatrix} \to{}^{5(3)-3(2)} \begin{bmatrix} 1 & 1 & -4\\ 0 & 5 & 0\\ 0 & 0 & 105 \end{bmatrix}.
    \end{aligned}
    $$
    矩阵的秩 `rk A = 3`，变量个数为 3。因此，系统没有自由变量。写出所得方程：
    $$
    \begin{aligned}
    \left \{ \begin{array}{rcl} x_1+ x_2- 4x_3 & = & 0, \\ 5x_2 & = & 0, \\ 105x_3 & = & 0. \\ \end{array} \right .
    \end{aligned}
    $$
    因此
    $$
    \begin{aligned}
    \left \{ \begin{array}{rcl} x_1 & = & 0, \\ x_2 & = & 0, \\ x_3 & = & 0. \\ \end{array} \right .
    \end{aligned}
    $$
    结果，系统只有平凡解：`[0, 0, 0]^(T)`。

5.  (5)写出系统矩阵并将其化为上三角形式。
    $$
    \begin{aligned}
    A= \begin{bmatrix} 2 & 4 & 6 & 1\\ 1 & 2 & 3 & 1\\ 3 & 6 & 9 & -1\\ 1 & 2 & 3 & 5 \end{bmatrix} \to{}^{(1)-(2)} \begin{bmatrix} 1 & 2 & 3 & 0\\ 1 & 2 & 3 & 1\\ 3 & 6 & 9 & -1\\ 1 & 2 & 3 & 5 \end{bmatrix} \to{}^{\substack{(2)- (1)\\(3)-3(1)\\(4)-(1)}} \begin{bmatrix} 1 & 2 & 3 & 0\\ 0 & 0 & 0 & 1\\ 0 & 0 & 0 & -1\\ 0 & 0 & 0 & 5 \end{bmatrix}.
    \end{aligned}
    $$
    第二、第三和第四行成比例：
    $$
    \begin{aligned}
    A\to \begin{bmatrix} 1 & 2 & 3 & 0\\ 0 & 0 & 0 & 1 \end{bmatrix}.
    \end{aligned}
    $$
    矩阵的秩 `rk A = 2`，变量个数为 4，因此，系统将有 `4 - 2 = 2` 个自由变量。写出所得方程：
    $$
    \begin{aligned}
    \left \{ \begin{array}{rcl} x_1+2x_2+3x_3 & = & 0, \\ x_4 & = & 0. \\ \end{array} \right .
    \end{aligned}
    $$
    因此
    $$
    \begin{aligned}
    \left \{ \begin{array}{rcl} x_1 & = & -2x_2-3x_3, \\ x_4 & = & 0. \\ \end{array} \right .
    \end{aligned}
    $$
    基础解系为 `{[-2, 1, 0, 0]^(T), [-3, 0, 1, 0]^(T)}`。



# 4. 复数与矩阵

谢尔盖·库尔加林 和 谢尔盖·博尔祖诺夫
(1) 沃罗涅日国立大学数字技术系，沃罗涅日，俄罗斯

正如第 1 章已经提到的，复数可以作为矩阵元素出现。此外，实矩阵的某些特征（例如特征值，参见第 5 章“向量空间”，第 226 页）在某些情况下可能是复数。因此，让我们讨论复数代数的方法。

**复数** `z` 是一个有序实数对 (`a`, `b`)，其中 `a,b ∈ ℝ`。第一个数 `a` 称为复数 `z = (a, b)` 的**实部**，用符号 `Re z` 表示，而数对中的第二个数 `b` 称为 `z` 的**虚部**，用 `Im z` 表示 [24]。

形如 (`a`, 0) 的复数，其虚部为零，等同于实数 `a`，即 (`a`, 0) ≡ `a`。这使得所有实数集 `ℝ` 可以被视为复数集 `ℂ` 的一个子集。

两个复数 `z₁ = (a₁, b₁)` 和 `z₂ = (a₂, b₂)` 被认为是相等的，当且仅当它们的实部和虚部分别相等：`z₁ = z₂ ⇔ a₁ = a₂, b₁ = b₂`。

## 4.1 复数的算术运算

在集合 `ℂ` 上定义了复数的加法和乘法运算。复数 `z₁ = (a₁, b₁)` 和 `z₂ = (a₂, b₂)` 的**和**是一个复数 `z`，等于 `z₁ + z₂ = (a₁ + a₂, b₁ + b₂)`。数 `z₁ = (a₁, b₁)` 和 `z₂ = (a₂, b₂)` 的**积**是这样一个复数 `z = (a, b)`，其中 `a = a₁a₂ − b₁b₂`，`b = a₁b₂ + a₂b₁`。

数对 (0, 1) 在复数运算中具有最重要的意义；它被记为 (0, 1) ≡ `i`，并称为**虚数单位**。虚数单位的基本性质在于 `i² = i ⋅ i = (0, 1) ⋅ (0, 1) = (−1, 0)`，或 `i² = −1`。

形如 `z = (0, b)` 的复数称为**纯虚数**。由于 (0, `b`) = (`b`, 0) ⋅ (0, 1)，因此纯虚数 `z` 可以表示为乘积 `z = bi`。

任何复数都可以表示为：
```
z = (a,b) = (a,0) + (0,b) = (a,0) + (b,0)⋅(0,1) = a + ib.
```
这种表示法称为复数的**代数形式**。这允许将 `i` 视为一个平方等于 −1 的因子，并像处理代数多项式一样进行复数运算，在中间计算中假设 `i² = −1`。

**例 4.1** 设 `z₁ = 2 + 5i`，`z₂ = −3 + 2i`。那么，这两个数的加法将得到一个复数：
```
z₁+z₂ = (2+5i) + (-3+2i) = (2-3)+(5+2)i = -1+7i.
```
(4.1)

数 `z₁` 和 `z₂` 的积通过将表达式 (2 + 5i) 和 (−3 + 2i) 视为多项式相乘来计算，并考虑等式 `i² = −1`：
```
z₁z₂ = (2+5i)(-3+2i) = 2(-3)+2(2i)-3(5i)+(5i)(2i)
     = -6+4i-15i+10i²=-6-10+(4-15)i = -16-11i.
```
(4.2)

复数 `z* = (a, −b) = a − ib` 称为复数 `z = (a, b) = a + ib` 的**共轭复数**。共轭复数还有另一种常见表示法——`z̄`。如果多项式 `p(z)` 的系数是实数，则等式 `(p(z))* = p(z*)` 成立。

---

6. (6) 写出矩阵 `A` 并将其化为上三角形式。
```
A= \begin{bmatrix} 1 & 2 & 3\\ 2 & 3 & 4\\ 1 & 1 & 1 \end{bmatrix} \to{}^{\substack{(2)-2(1)\\(3)-(1)}} \begin{bmatrix} 1 & 2 & 3\\ 0 & -1 & -2\\ 0 & -1 & -2 \end{bmatrix}.
```
第二行和第三行成比例：
```
A\to \begin{bmatrix} 1 & 2 & 3\\ 0 & -1 & -2 \end{bmatrix}.
```
矩阵的秩 `rk A = 2`，变量数等于三。因此，该方程组将有 `3 − 2 = 1` 个自由变量。写出所得方程：
```
\left \{ \begin{array}{rcl} x+2y+3z & = & 0, \\ -y-2z & = & 0\. \\ \end{array} \right .
```
因此
```
\left \{ \begin{array}{rcl} x & = & z, \\ y & = & -2z. \\ \end{array} \right .
```

基础解系为 `{[1, −2, 1]ᵀ}`。

7. (7) 写出方程组的系数矩阵 `A` 并将其化为上三角形式。
```
\begin{bmatrix} 1 & -2 & 3 & -4\\ 2 & -4 & 5 & 7\\ 6 & -12 & 17 & -9\\ 7 & -14 & 19 & 17 \end{bmatrix} \to{}^{\substack{(2)-2(1)\\(3)-6(1)\\(4)-7(1)}} \begin{bmatrix} 1 & -2 & 3 & -4\\ 0 & 0 & -1 & 15\\ 0 & 0 & -1 & 15\\ 0 & 0 & -2 & 45 \end{bmatrix}.
```
第二行和第三行成比例：
```
\begin{bmatrix} 1 & -2 & 3 & -4\\ 0 & 0 & -1 & 15\\ 0 & 0 & -2 & 45 \end{bmatrix} \to{}^{(3)-2(2)} \begin{bmatrix} 1 & -2 & 3 & -4\\ 0 & 0 & -1 & 15\\ 0 & 0 & 0 & 15 \end{bmatrix}.
```
矩阵的秩 `rk A = 3`，变量数等于四。因此，该方程组将有 `4 − 3 = 1` 个自由变量。写出所得方程：
```
\left \{ \begin{array}{rcl} x_1-2x_2+3x_3- 4x_4 & = & 0, \\ - x_3+15x_4 & = & 0, \\ 15x_4 & = & 0\. \\ \end{array} \right .
```
因此
```
\left \{ \begin{array}{rcl} x_1 & = & 2x_2, \\ x_3 & = & 0, \\ x_4 & = & 0\. \\ \end{array} \right .
```

基础解系的形式为 `{[2, 1, 0, 0]ᵀ}`。

脚注 12345© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[`doi.org/10.1007/978-3-030-61541-3_4`](https://doi.org/10.1007/978-3-030-61541-3_4)



将复数 `z = a + ib` 表示为笛卡尔坐标系 `x = a` 和 `y = b` 的平面上的点 `(x, y)` 是很方便的。将每个复数 `z` 与一个坐标为 `(x, y)` 的点（以及一个连接坐标原点与该点的位置向量）相关联。这样的平面被记为，并被称为**复平面**（参见图 4.1）。请注意，复数的几何解释有时被称为**阿甘**^(¹⁸)**图**。

![../images/480021_1_En_4_Chapter/480021_1_En_4_Fig1_HTML.png](img/480021_1_En_4_Fig1_HTML.png)

图 4.1

复数 `z` 在复平面上的表示

许多应用广泛使用复数 `z` 的**三角形式**。让我们引入极坐标系，使得极点位于笛卡尔坐标系 `(x, y)` 的原点。极坐标系的轴将沿着 `Ox` 轴的正方向。

在这种情况下，除坐标原点外的任意点的笛卡尔坐标和极坐标由以下公式关联

![../images/480021_1_En_4_Chapter/480021_1_En_4_Equb_HTML.png](img/480021_1_En_4_Equb_HTML.png)

因此，我们得到数 `z` 的三角形式

![ $$\displaystyle \begin{aligned} z = (x, y) = x + iy= \rho(\cos\varphi + i\sin\varphi). \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equc.png)

值 `ρ` 称为**模**，`φ` 称为复数 `z` 的**辐角**，记为 `ρ = |z|`，`φ = arg z`。应当注意，辐角 `φ` 的确定是多值的：我们可以取值 `φ + 2πk` 来代替值 `φ`，其中

![ $$k\in \mathbb {Z}$$ ](img/480021_1_En_4_Chapter_TeX_IEq11.png)。

如果 `arg z` 的选择满足

![ $$-\pi <\mathrm {arg}\,z\leqslant \pi $$ ](img/480021_1_En_4_Chapter_TeX_IEq12.png)，

那么这样的值称为辐角的**主值**。

对于以三角形式给出的数

![ $$z_1=\rho _1(\cos \varphi _1+i\sin \varphi _1)$$ ](img/480021_1_En_4_Chapter_TeX_IEq13.png)

和

![ $$z_2=\rho _2(\cos \varphi _2+i\sin \varphi _2)$$ ](img/480021_1_En_4_Chapter_TeX_IEq14.png)，

我们有

![ $$\displaystyle \begin{aligned} z_1 z_2&amp;=\rho_1\rho_2(\cos{}(\varphi_1+\varphi_2)+i\sin{}(\varphi_1+\varphi_2)),\\ {} \dfrac{z_1}{z_2}&amp;=\dfrac{\rho_1}{\rho_2}(\cos{}(\varphi_1-\varphi_2)+i\sin{}(\varphi_1-\varphi_2)), \;\,\rho_2\neq 0\. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equd.png)

复数的和与积的几何说明如图 4.2 所示。对于任意

![ $$z_1,z_2\in \mathbb {C}$$ ](img/480021_1_En_4_Chapter_TeX_IEq15.png)，

和 `z[1] + z[2]` 的位置向量等于加数 `z[1]` 和 `z[2]` 的位置向量之和。积 `z[1] z[2]` 的位置向量是通过将数 `z[1]` 的位置向量逆时针旋转角度

![ $$\arg z_2$$ ](img/480021_1_En_4_Chapter_TeX_IEq16.png)

并伸长 `|z[2]|` 倍而得到的。

![../images/480021_1_En_4_Chapter/480021_1_En_4_Fig2_HTML.png](img/480021_1_En_4_Fig2_HTML.png)

图 4.2

复数 `z[1]` 和 `z[2]` 的和（图 **a**）与积（图 **b**）

**欧拉**^(¹⁹)**公式**将虚自变量的指数函数与自变量虚部的三角函数联系起来：

![ $$\displaystyle \begin{aligned} e^{i\varphi}=\cos\varphi+i\sin\varphi. \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Eque.png)

这就是为什么我们可以引入复数的另一种表示法，即**指数形式**：`z = ρe^(iφ)`。指数形式对于乘法、除法、乘方和开方运算很方便。例如，数 `z` 的 `n` 次幂可以表示为

![ $$\displaystyle \begin{aligned} z^n=(\rho e^{i\varphi})^n=\rho^n e^{in\varphi}=\rho^n (\cos n\varphi+i\sin n\varphi) \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equf.png)

对于所有整数值 `n`。

所得到公式的一个重要推论

![ $$\displaystyle \begin{aligned} (\cos\varphi+i\sin\varphi)^n = \cos n\varphi+i\sin n\varphi \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equg.png)

与**棣莫弗**的名字相关联。^(²⁰)

数

![ $$z=\rho (\cos \varphi +i\sin \varphi )$$ ](img/480021_1_En_4_Chapter_TeX_IEq17.png)

的 `n` 次方根可以计算为

![ $$\displaystyle \begin{aligned} \sqrt[\leftroot{2}n]{z}\equiv z^{1/n}=\left[\rho(\cos{}(\varphi+2\pi k)+i\sin{}(\varphi+2\pi k))\right]^{1/n}\!,\quad k\in\mathbb{Z}, \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equh.png)

或者，在应用欧拉公式后，

![ $$\displaystyle \begin{aligned} \sqrt[\leftroot{2}n]{z}=\rho^{1/n}\Big(\cos\Big(\dfrac{\varphi+2\pi k}{n}\Big)+i\sin\Big(\dfrac{\varphi+2\pi k}{n}\Big)\Big),\quad k=0,1,\dots, n-1\. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equi.png)

这里我们得到 `n` 次方根的 `n` 个可能值，对应于 `k = 0, 1, …, n − 1`。其他可接受的 `k` 值不会产生新的

![ $$\sqrt [\leftroot {2}n]{z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq18.png) 值。

例如，对于 `k = n`，辐角为 `arg z = φ∕n + 2π`，与 `k = 0` 的情况相差 `2π`，这对应于一个与之相等的复数。

### 示例 4.2

将方程 `z^(n) = 1`（其中 `n` 是自然数）的根记为 `ω[k]`，`k = 0, …, n − 1`。证明在复平面上，对应于值 `ω[k]` 的点位于一个内接于单位圆的正 `n` 边形的顶点上，该单位圆的圆心位于坐标原点 [24]。

**证明**

根据引入的定义，

![ $$\displaystyle \begin{aligned} \omega_k=(e^{2\pi i})^{k/n}=e^{2\pi i k/n},\quad k=0,1,\dots,n-1\. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ3.png)

(4.3)

特别地，对于 `n = 4`，我们有以下值

![ $$\sqrt [\leftroot {2}4]{1}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq19.png)：

![ $$\displaystyle \begin{aligned} \omega_k=(e^{2\pi i})^{k/4}=e^{\pi i k/2},\quad k\in\{0,1,2,3\}, \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ4.png)

(4.4)

或者，计算复指数后：

![ $$\displaystyle \begin{aligned} \omega_k=1,\, i,\, -1,\, -i. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ5.png)

(4.5)

复数 `ω[k] = e^(2πik∕n)` 的模对于变量 `k` 的所有值都等于一，而辐角等于

![ $$\arg \omega _k\,=2\pi k/n$$ ](img/480021_1_En_4_Chapter_TeX_IEq20.png)，

`k = 0, 1, …, n − 1`。因此，我们可以得出结论：一的 `n` 次方根位于单位圆 `C` 上，并且第一个根 `ω[0]`（对应于 `k = 0`）位于实轴上，而 `ω[k]` 将圆分成 `n` 段等长的弧（参见图 4.3 中 `n = 9` 的例子）。

![ $$\square $$ ](img/480021_1_En_4_Chapter_TeX_IEq21.png)

![../images/480021_1_En_4_Chapter/480021_1_En_4_Fig3_HTML.png](img/480021_1_En_4_Fig3_HTML.png)

图 4.3

当 `n = 9` 时，一的 `n` 次方根在单位圆上的位置

## 4.2 代数基本定理

定理 4.1（代数基本定理）



该定理指出：*任何非零次数的复系数多项式都有一个复根* [43]。这就是为什么任意一个具有实数（或复数）系数的多项式总是存在某个根 `z ∈ ℂ`。

每个次数为 `n` 的多项式
`p(z) = c_n z^n + c_{n-1} z^{n-1} + ... + c_0, c_i ∈ ℂ for i = 0, 1, ..., n, c_n ≠ 0`
都可以唯一地（精确到因子的顺序）展开为乘积形式
`p(z) = c_n (z - z_1)^{m_1} (z - z_2)^{m_2} ... (z - z_k)^{m_k}`，
其中 `z_i` 是多项式 `p(z)` 的根，其重数为 `m_i`，`1 ≤ i ≤ k`。

对于次数低于五次的多项式，我们总能通过算术运算或任意重数的算术根，即**根式**，来表示并求出其根。计算三次多项式根的方法由**卡尔达诺** ^(²¹) 提出（见下文第 4.3 节），四次多项式根的方法则由**费拉里**提出。^(²²) 然而，根据以下定理，对于更高次的多项式，不存在通用的求根方法：

定理 4.2 (阿贝尔^(²³)–鲁菲尼^(²⁴) 定理)

*对于* `n ≥ 5` *的任意 n 次方程，在根式意义下是不可解的。*

## 4.3 卡尔达诺公式

为了确定三次方程
`a z³ + b z² + c z + d = 0, 其中 a, b, c, d ∈ ℂ` (4.6)
的根，可按如下步骤进行。通过变量代换 `z = y - b/(3a)`，将方程化为**标准形式**
`y³ + p y + q = 0, p, q ∈ ℂ`。 (4.7)
根据**卡尔达诺公式**，标准形式下三次方程的根 `y_1`、`y_2`、`y_3` 等于 [33]
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ8_HTML.png](img/480021_1_En_4_Equ8_HTML.png) (4.8)
`y_2 = -(α + β)/2 + i√3 · (α - β)/2,` (4.9)
`y_3 = -(α + β)/2 - i√3 · (α - β)/2,` (4.10)
其中
`α = ∛(-q/2 + √Q),`
`β = ∛(-q/2 - √Q),`
`Q = (p/3)³ + (q/2)².`

利用这些关系，对于 `α` 的立方根的每一个值，都应选取满足等式 `αβ = -p/3` 的 `β` 值。

例 4.3

使用卡尔达诺公式求方程 `z³ - 5z² + 9z - 5 = 0` 的根。

解 作变量代换 `z = y + 5/3`。我们得到标准形式的三次方程
`y³ + (2/3)y + 20/27 = 0,` (4.11)
此处 `p = 2/3`，`q = 20/27`。进一步使用卡尔达诺公式 (4.8)–(4.10)：
`Q = (p/3)³ + (q/2)² = 4/27,`
`α, β = ∛(-10/27 ± √(4/27)) = (1/3)∛(-10 ± 6√3).`
令 `α = (1/3)∛(6√3 - 10)`，则为了满足条件 `αβ = -p/3`，我们选择 `β = -(1/3)∛(6√3 + 10)`。方程的根将具有如下形式
`y_1 = (1/3)(∛(6√3 - 10) - ∛(6√3 + 10));`
`y_2 = -(1/6)(∛(6√3 - 10) - ∛(6√3 + 10)) + (i√3/6)(∛(6√3 - 10) + ∛(6√3 + 10));`
`y_3 = -(1/6)(∛(6√3 - 10) - ∛(6√3 + 10)) - (i√3/6)(∛(6√3 - 10) + ∛(6√3 + 10)).`
如果注意到等式 `6√3 ± 10 = (√3 ± 1)³` 成立，则得到的表达式可以简化。那么 `∛(6√3 ± 10) = √3 ± 1`，并且
`y_1 = (1/3)(√3 - 1 - (√3 + 1)) = -2/3;`
`y_2 = -(1/6)(√3 - 1 - (√3 + 1)) + (i√3/6)(√3 - 1 + √3 + 1) = 1/3 + i;`
`y_3 = -(1/6)(√3 - 1 - (√3 + 1)) - (i√3/6)(√3 - 1 + √3 + 1) = 1/3 - i.`

回到原始变量 `z = y + 5/3`，我们得到 `z_1 = 1`，`z_2 = 2 + i`，`z_3 = 2 - i`。`□`

## 4.4 复系数矩阵

在复系数矩阵中，埃尔米特矩阵和酉矩阵在代数及其应用中扮演着特殊角色。

### 4.4.1 埃尔米特矩阵



# 4.4 埃尔米特矩阵与酉矩阵

考虑矩阵 `Z`，其包含复数元素 `Z = (z [ij])`，其中 `i = 1, 2, …, m`，`j = 1, 2, …, n`。相对于 `Z` 的**埃尔米特共轭**矩阵是矩阵 `Z ^H`，其元素等于

$$
\displaystyle \begin{aligned} z_{ij}^H = z_{ji}^*. \end{aligned}
$$

(4.12)

为了获得埃尔米特共轭矩阵，需要对初始矩阵进行转置和复共轭运算。上述运算相互独立，可以按任意顺序执行。

## 示例 4.4

相对于

$$
Z=\begin {bmatrix}1+i & 2+3i \\ -1 & 5-4i\end {bmatrix}
$$

的埃尔米特共轭矩阵是

$$
\displaystyle \begin{aligned} Z^H = \left( \begin{bmatrix} 1+i & 2+3i \\ -1 & 5-4i \end{bmatrix}^T\right)^*= \left( \begin{bmatrix} 1+i & -1 \\ 2+3i & 5-4i \end{bmatrix}\right)^*= \begin{bmatrix} 1-i & -1 \\ 2-3i & 5+4i \end{bmatrix}. \end{aligned}
$$

(4.13)

$$
\square
$$

**注意：** 通常，为了表示埃尔米特共轭矩阵，会使用符号 `Z ^†` 或 `Z ^+`。

让我们列举埃尔米特共轭运算的主要性质：

1.  `I ^H = I`;
2.  `(Z_1+Z_2)^H=Z_1^H+Z_2^H`;
3.  `(\lambda Z)^H = \lambda ^* Z^H \quad \forall \lambda \in \mathbb {C}`;
4.  `(Z ^H)^H = Z`;
5.  如果 `A ^(-1)` 存在，则 `\left (A^{-1}\right )^H = \left (A^H\right )^{-1}`;
6.  `\det A^H = \det A^* = (\det A)^*`.

## 定理 4.3

*如果对于复数矩阵 `Z_1` 和 `Z_2`，乘积 `Z_1 Z_2` 有定义，则*

$$
\displaystyle \begin{aligned} (Z_1Z_2)^H = Z_2^H Z_1^H.{} \end{aligned}
$$

(4.14)

**证明：** 该定理的有效性源于矩阵乘积转置的性质（参见问题 1.​3）：

$$
\displaystyle \begin{aligned} (Z_1Z_2)^T = Z_2^T Z_1^T.{} \end{aligned}
$$

(4.15)

借助等式 (4.15)，我们得到一连串等式

$$
\displaystyle \begin{aligned} (Z_1Z_2)^H = ((Z_1Z_2)^T)^* = (Z_2^T Z_1^T)^* = (Z_2^T)^*(Z_1^T)^* = Z_2^H Z_1^H, \end{aligned}
$$

(4.16)

这证明了恒等式 (4.14)。

在复数矩阵中，埃尔米特矩阵应用非常广泛。**埃尔米特**矩阵是一个方阵，其中 `Z ^H = Z`。此类矩阵元素的相应条件为：`\forall i,j\; (z_{ij}=z_{ji}^*)`。换句话说，埃尔米特矩阵与其埃尔米特共轭矩阵相同。

## 示例 4.5

矩阵

$$
Z=\begin {bmatrix} 1 & -3-i \\-3+i & 1\end {bmatrix}
$$

是埃尔米特矩阵，这一点很容易看出。让我们验证一下。

$$
\displaystyle \begin{aligned} Z^H = \left( \begin{bmatrix} 1 & -3-i \\ -3+i & 1 \end{bmatrix}^T\right)^*= \left( \begin{bmatrix} 1 & -3+i \\ -3-i & 1 \end{bmatrix}\right)^*= \begin{bmatrix} 1 & -3-i \\ -3+i & 1 \end{bmatrix}. \end{aligned}
$$

(4.17)

回顾一下，对实数应用复共轭运算不会改变该实数。

$$
\square
$$

**注意：** 埃尔米特矩阵也被称为**自伴**矩阵。自伴矩阵理论在现代物理学中应用广泛 [44]。

### 4.4.2 酉矩阵

一个具有复数元素的方阵 `U` 被称为**酉矩阵**，如果满足条件 `U ^H U = I`。酉性条件可以写成其他等价形式，如下所示：

$$
\displaystyle \begin{aligned} UU^H=I\quad \text{ 或 }\quad U^H=U^{-1}. \end{aligned}
$$

(4.18)

## 示例 4.6

证明矩阵

$$
Z=\dfrac {1}{\sqrt {2}}\begin {bmatrix} 1 & 1 \\ -i & i\end {bmatrix}
$$

是酉矩阵。为此，计算乘积 `Z ^H Z`：

$$
\displaystyle \begin{aligned} Z^H Z = \dfrac{1}{\sqrt{2}} \left( \begin{bmatrix} 1 & 1 \\ -i & i \end{bmatrix}\right)^H \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 & 1 \\ -i & i \end{bmatrix}= \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 & i \\ 1 & -i \end{bmatrix} \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 & 1 \\ -i & i \end{bmatrix}= \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}. \end{aligned}
$$

(4.19)

因此，`Z` 是一个酉矩阵。

$$
\square
$$

## 定理 4.4

*酉矩阵的行列式是一个模等于一的复数。*

**证明：** 参见问题 **4.51**。

酉矩阵和埃尔米特矩阵之间存在密切联系：每个酉矩阵 `A` 都可以表示为 `A=\exp (iB)` 的形式，其中 `B` 是一个埃尔米特矩阵 [26]。

# 4.5 量子计算基础

在量子计算机中，为了实现计算，使用了量子性质的过程，这些过程在微观世界对象——基本粒子、原子、分子、分子团簇等——的实验中得以体现。此类过程的描述基于复数和复数矩阵的应用。

众所周知，经典信息论的基本概念是**比特** [18]。经典比特取值为 0 或 1（且仅此而已）。

量子比特（qubit）是量子计算机中执行信息存储功能的最小单元 [6, 54, 75]。

**量子比特**是一个允许两种状态 `|0⟩` 和 `|1⟩` 的量子系统 `|ψ⟩` [54]。根据所谓的狄拉克括号（bra-ket）符号，符号 `|0⟩` 或 `|1⟩` 分别读作“ket 0”和“ket 1”。括号 `|ψ⟩` 表示 `ψ` 是量子系统的某个状态。



经典比特与量子比特的根本区别在于，量子比特可以处于既非`|0⟩`也非`|1⟩`的状态。量子比特的任意状态由基本态的线性组合定义：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ20_HTML.png](img/480021_1_En_4_Equ20_HTML.png)
(4.20)
其中复数系数`u`和`v`满足以下条件：
![ $$\displaystyle \begin{aligned} |u|{}²+|v|{}² = 1.{} \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ21.png)
(4.21)
基本态的数学描述简化为它们的矩阵形式表示：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ22_HTML.png](img/480021_1_En_4_Equ22_HTML.png)
(4.22)
基于上述表示（4.22），量子比特的任意状态可写为
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ23_HTML.png](img/480021_1_En_4_Equ23_HTML.png)
(4.23)
两个量子比特的系统由基本态的线性组合确定
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ24_HTML.png](img/480021_1_En_4_Equ24_HTML.png)
(4.24)
类似地，可以引入多个相互作用量子比特的状态
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ25_HTML.png](img/480021_1_En_4_Equ25_HTML.png)
(4.25)
这样的量子态被称为**计算基态**，或简称**基态**。

为了改变量子系统的状态，使用被称为**门**（量子门）的量子操作。因此，门对量子比特执行逻辑操作。请注意，状态`|ψ⟩`随时间的变化也被称为量子系统的**演化**。

量子算法的一个重要步骤是**状态测量**过程。当测量量子比特状态时，它会随机跃迁到其两个状态之一：`|0⟩`或`|1⟩`。因此，量子比特定义（4.20）中的复数系数`u`和`v`与测量其状态时得到 0 或 1 值的概率相关联。根据量子理论的公设，跃迁到状态`|0⟩`和`|1⟩`的概率分别等于`|u|²`和`|v|²`。因此，等式（4.21）反映了概率守恒定律。测量后，量子比特跃迁到基本态，符合经典的测量结果。一般来说，对于量子系统的不同状态，得到结果 0 和 1 的概率是不同的。

换句话说，量子计算是对相互作用的量子比特集合进行一系列简单形式操作的过程。在量子计算过程的最后一步，测量量子系统的状态，并对计算结果做出结论。测量使得在宏观层面上获取关于量子态的信息成为可能。量子测量的特殊性在于其不可逆性，这从根本上将量子计算与经典计算区分开来。

一个由`N`个二能级元素构成的量子系统具有`Σ(N) = 2^N`个独立状态。此类系统运行的关键点在于各个量子比特之间的相互作用。状态数`Σ(N)`随着量子系统的增长呈指数增长，这使得解决具有非常高渐近复杂度的实际问题成为可能（参见第 13 页“算法效率估计”一节）。例如，已知一种高效的质因数分解量子算法，这对密码学非常重要。因此，与经典解决方法相比，量子算法为许多问题提供了指数级或多项式级的加速。

不幸的是，尽管其许多元件已在世界领先的实验室中制造并研究[72]，但全功能的量子计算机尚未被创造出来。量子计算发展的主要障碍是多量子比特系统的不稳定性。将越多的量子比特组合成一个纠缠系统，就需要付出越多的努力来确保测量误差数量足够小。尽管如此，量子计算机发展的历史展示了将量子理论与算法理论相结合所蕴含的巨大潜力。

在开始描述量子比特的基本量子操作之前，让我们先引入泡利^(²⁶)矩阵和狄拉克矩阵的概念。

### 4.5.1 泡利矩阵与狄拉克矩阵

矩阵`σ[1]`、`σ[2]`和`σ[3]`
![ $$\displaystyle \begin{aligned} \sigma_1 = \begin{bmatrix} 0 &amp; 1\\ 1 &amp; 0 \end{bmatrix},\quad \sigma_2 = \begin{bmatrix} 0 &amp; -i \\ i &amp; 0 \end{bmatrix},\quad \sigma_3 = \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix}{} \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ26.png)
(4.26)
被称为**泡利矩阵**。它们在量子理论中被广泛用于描述半整数自旋粒子，例如电子。（自旋是基本粒子的一种量子特性，即内禀角动量[44]。因此，电子、质子和中微子具有半整数自旋；光子和引力子的自旋是整数）。
泡利矩阵具有以下性质。

1.  泡利矩阵是厄米矩阵且是幺正矩阵：
![ $$\displaystyle \begin{aligned} \forall k\in\{1,2,3\}\quad \sigma_k = \sigma_k^H = \sigma_k^{-1}. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ27.png)
(4.27)

2.  `∀k ∈ {1, 2, 3}`，泡利矩阵的平方等于单位矩阵：
![ $$\displaystyle \begin{aligned} \sigma_i² = \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ28.png)
(4.28)

3.  `∀i, j ∈ {1, 2, 3}`，以下等式成立
![ $$\displaystyle \begin{aligned} \sigma_i\sigma_j+\sigma_j\sigma_i = 2\delta_{ij}\! \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ29.png)
(4.29)

有时，在线性代数及其应用中，需要使用被分割成矩形部分或块的矩阵[25, 47]。考虑矩形矩阵`A = (a[ij])`，其中`1 ≤ i ≤ m`，`1 ≤ j ≤ n`。令`m = m[1] + m[2]`，`n = n[1] + n[2]`。



让我们画出水平线和垂直线，将矩阵 `A` 分割成四个矩形块：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ30_HTML.png](img/480021_1_En_4_Equ30_HTML.png)
(4.30)

因此，矩阵 `A` 以**分块矩阵**的形式呈现，由大小分别为 `m[1] × n[1]`、`m[1] × n[2]`、`m[2] × n[1]`、`m[2] × n[2]` 的块 `B[11]`、`B[12]`、`B[21]`、`B[22]` 组成。

作为分块矩阵设置的一个例子，我们提供狄拉克矩阵的定义。四个**狄拉克矩阵** `α[1]`、`α[2]`、`α[3]`、`β` 是以他名字命名的方程 [4] 的一部分，适用于半整数自旋的相对论性粒子，并用泡利矩阵 `σ[k]`（`k = 1, 2, 3`）表示如下：
![ $$\displaystyle \begin{aligned} \alpha_k = \begin{bmatrix} O &amp; \sigma_k \\ \sigma_k &amp; O \end{bmatrix},\quad \beta = \begin{bmatrix} I &amp; O \\ O &amp; -I \end{bmatrix}, \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ31.png)
(4.31)

其中 `O` 是一个大小为 2 × 2 的非零矩阵，`I` 是相同大小的单位矩阵。（相对论性粒子是指其速度接近光速的粒子。）

每个狄拉克矩阵都具有厄米特性质和幺正性质。此外，对于所有 `l`、`m ∈ {1, 2, 3}`，以下等式成立：
![ $$\displaystyle \begin{aligned} \alpha_l \alpha_m + \alpha_m \alpha_l &amp; = 2\delta_{lm}I,{} \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ32.png)
(4.32)

![ $$\displaystyle \begin{aligned} \alpha_l \beta + \beta \alpha_l &amp; = O.{} \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ33.png)
(4.33)

请注意，公式 (4.32) 和 (4.33) 中矩阵 `I` 和 `O` 的大小为 4 × 4。

### 4.5.2 量子比特的基本操作

考虑量子比特的基本操作。

量子门对量子比特 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq62_HTML.gif](img/480021_1_En_4_IEq62_HTML.gif) 的影响是通过应用**量子力学算符**来施加的，例如，![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq63_HTML.gif](img/480021_1_En_4_IEq63_HTML.gif) [67, 72]。这些算符可以表示为幺正矩阵的形式。特别是，单个量子比特的演化由一个 2 × 2 的幺正矩阵描述。

将一系列算符 `U[1]`、`U[2]`、…、`U[n]` 连续应用于一个量子比特，等价于算符 `W` 的影响，其矩阵是矩阵 `U[1] U[2]…U[n]` 的乘积 [54]：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ34_HTML.png](img/480021_1_En_4_Equ34_HTML.png)
(4.34)

这样的算符 `W` 被称为算符 `U[1]`、`U[2]`、…、`U[n]` 的**复合**。由于矩阵乘法运算在一般情况下不满足交换律，因此应用量子门的顺序非常重要。

**示例 4.7**

让我们证明，将算符 `σ[3]`（参见定义 (4.26)）应用于处于状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq64_HTML.gif](img/480021_1_En_4_IEq64_HTML.gif) 的量子比特，会将其转移到状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq65_HTML.gif](img/480021_1_En_4_IEq65_HTML.gif)。

**证明**

将量子比特 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq66_HTML.gif](img/480021_1_En_4_IEq66_HTML.gif) 写成矩阵形式：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ35_HTML.png](img/480021_1_En_4_Equ35_HTML.png)
(4.35)

定义 `σ[3]` 对此量子态的作用：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ36_HTML.png](img/480021_1_En_4_Equ36_HTML.png)
(4.36)

![ $$\square $$ ](img/480021_1_En_4_Chapter_TeX_IEq67.png)

量子操作的图形表示，以方案或图（量子电路）的形式，被广泛使用。

某个变换单个量子比特（单量子比特门）的量子力学算符 `U` 表示如下：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equp_HTML.png](img/480021_1_En_4_Equp_HTML.png)

量子算法的步骤序列对应于图中从左到右的方向。

在表 4.1 中列举了变换一个量子比特的门，以及这些门的矩阵表示。

**表 4.1**

单量子比特操作

![../images/480021_1_En_4_Chapter/480021_1_En_4_Figa_HTML.png](img/480021_1_En_4_Figa_HTML.png)

让我们展示基于量子操作对基本向量的作用来计算其矩阵的方法。

Hadamard^(²⁷) 门按以下规则变换系统的状态：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ37_HTML.png](img/480021_1_En_4_Equ37_HTML.png)
(4.37)

![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ38_HTML.png](img/480021_1_En_4_Equ38_HTML.png)
(4.38)

因此，在这种情况下，任意状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq68_HTML.gif](img/480021_1_En_4_IEq68_HTML.gif) 将按如下方式变化：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ39_HTML.png](img/480021_1_En_4_Equ39_HTML.png)
(4.39)

因此，Hadamard 元素由矩阵 `$$\dfrac {1}{\sqrt {2}}\begin {bmatrix}1 &amp; 1 \\ 1 &amp; -1\end {bmatrix}$$` 表示。

显然，为了执行复杂的算法，量子比特必须相互作用并交换信息。因此，影响两个或更多量子比特的逻辑操作尤为重要。在表 4.2 中列举了最重要的变换两个量子比特状态的门。

**表 4.2**

双量子比特操作

![../images/480021_1_En_4_Chapter/480021_1_En_4_Figb_HTML.png](img/480021_1_En_4_Figb_HTML.png)

**示例 4.8**

让我们确定量子比特 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq70_HTML.gif](img/480021_1_En_4_IEq70_HTML.gif) 在两次应用 Hadamard 元素的作用下如何变换：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equq_HTML.png](img/480021_1_En_4_Equq_HTML.png)

**解答**

如上所示，在矩阵表示中，Hadamard 元素由矩阵描述
![ $$\displaystyle \begin{aligned} M_H = \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 &amp; 1 \\ 1 &amp; -1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ40.png)
(4.40)

计算两次应用 Hadamard 元素对应的矩阵，作为矩阵乘积（参见公式 (4.34)）：
![ $$\displaystyle \begin{aligned} M_H M_H = \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 &amp; 1 \\ 1 &amp; -1 \end{bmatrix} \cdot \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 &amp; 1 \\ 1 &amp; -1 \end{bmatrix}= \dfrac{1}{2} \begin{bmatrix} 2 &amp; 0 \\ 0 &amp; 2 \end{bmatrix}= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ41.png)
(4.41)

得到了一个单位矩阵，因此，两次应用 Hadamard 元素会使量子比特恢复到其原始状态。![ $$\square $$ ](img/480021_1_En_4_Chapter_TeX_IEq71.png)



示例 4.9 求以下量子线路的矩阵表示：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equr_HTML.png](img/480021_1_En_4_Equr_HTML.png)

## 解答

该量子线路由两个“受控非门”元素组成，也称为“CNOT”（受控非门）。

`CNOT` 元素的矩阵形式如下（参见表 4.2）：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \end{bmatrix} \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ42.png) (4.42)

根据 `CNOT` 的矩阵表示，计算任意状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq72_HTML.gif](img/480021_1_En_4_IEq72_HTML.gif) 在第一个 `CNOT` 作用后的变化：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ43_HTML.png](img/480021_1_En_4_Equ43_HTML.png) (4.43)

这等价于计算基态 (4.24) 按照以下规则进行变换：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ44_HTML.png](img/480021_1_En_4_Equ44_HTML.png) (4.44)

注意，下一个 `CNOT` 元素的输入状态顺序与第一个元素相反。在这种情况下，基态变换规则的形式为：
![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ45_HTML.png](img/480021_1_En_4_Equ45_HTML.png) (4.45)

因此，量子系统演化的下一步由矩阵描述
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ46.png) (4.46)

我们进行矩阵计算：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} u_1 \\ v_1 \\ v_2 \\ u_2 \end{bmatrix}\to \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \end{bmatrix} \begin{bmatrix} u_1 \\ v_1 \\ v_2 \\ u_2 \end{bmatrix}= \begin{bmatrix} u_1 \\ u_2 \\ v_2 \\ v_1 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ47.png) (4.47)

结果，原始状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq73_HTML.gif](img/480021_1_En_4_IEq73_HTML.gif) 变为 `[*u* [1], *u* [2], *v* [2], *v* [1]]^(*T*)`。所分析线路的矩阵表示可以写成以下形式：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \end{bmatrix} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \end{bmatrix}= \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 1 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 1 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ48.png) (4.48)

![ $$\square $$ ](img/480021_1_En_4_Chapter_TeX_IEq74.png)

## 复习题

1.  什么是复数？
2.  列举复数的算术运算。
3.  如何求给定复数的共轭数？
4.  如何从几何上表示复数？
5.  解释复数的以下形式之间的区别：代数形式、三角形式和指数形式。
6.  写出欧拉公式。
7.  如何求复数的 *n* 次方根？它有多少个值？
8.  阐述代数基本定理。
9.  卡尔达诺公式用于什么？
10. 什么样的矩阵称为厄米矩阵？幺正矩阵？
11. 定义“比特”和“量子比特”的概念。
12. 什么状态被称为计算基态？
13. 什么是门？
14. 解释如何测量量子态。
15. 写出泡利矩阵和狄拉克矩阵。
16. 列举对单个量子比特的基本操作。
17. 对两个量子比特的系统应用哪些量子操作？

## 习题

1.  4.1. 进行代数运算，并将指定的复数 *z* 表示为代数形式 *z* = Re *z* + *i* Im *z*：
    1.  (3 + *i*)(2 + 5*i*);
    2.  (3 − *i*)(3 + *i*);
    3.  (1 − *i*)⁴ + (1 + *i*)⁴;
    4.  2 − *i* ³.
2.  4.2. 进行代数运算，并将指定的复数 *z* 表示为代数形式 *z* = Re *z* + *i* Im *z*：
    1.  (2 − *i*)(−1 + *i*);
    2.  (6 + 5*i*)(4 − *i*);
    3.  (1 + 3*i*)² + (2 − *i*)²;
    4.  *i* ⁵ − *i* ³.
3.  4.3. 已知复数 *z* [1] = 5 + *i*, *z* [2] = 4 − *i*, *z* [3] = −1 + 3*i*。求 ![ $$z_1 z_3-z_2²$$ ](img/480021_1_En_4_Chapter_TeX_IEq75.png)。
4.  4.4. 已知复数 *z* [1] = 1 − 2*i*, *z* [2] = −1 + *i*, *z* [3] = −*i*。求 ![ $$z_1z_2(z_3³-z_1³)$$ ](img/480021_1_En_4_Chapter_TeX_IEq76.png)。
5.  4.5. 执行以下运算：
    1.  (1 + 4*i*)³ + (1 − 4*i*)³;
    2.  (6 − *i*)⁴ + (6 + *i*)⁴.
6.  4.6. 执行除法后，将复数 ![ $$z=\dfrac {a+ib}{c+id}$$ ](img/480021_1_En_4_Chapter_TeX_IEq77.png)（其中 ![ $$a,b,c,d\in \mathbb {R}$$ ](img/480021_1_En_4_Chapter_TeX_IEq78.png)，*c* ≠ 0, *d* ≠ 0）表示为代数形式。
7.  4.7. 化简表达式：
    1.  ![ $$\dfrac {3+i}{3-i}$$ ](img/480021_1_En_4_Chapter_TeX_IEq79.png);
    2.  ![ $$\dfrac {1+3i}{1-3i}$$ ](img/480021_1_En_4_Chapter_TeX_IEq80.png);
    3.  ![ $$\dfrac {2+i²}{3+i³}$$ ](img/480021_1_En_4_Chapter_TeX_IEq81.png);
    4.  ![ $$\dfrac {i}{1+i}+\dfrac {i}{1-i}$$ ](img/480021_1_En_4_Chapter_TeX_IEq82.png).
8.  4.8. 已知复数 *z* [1] = 2 + *i*, ![ $$z_2=z_1^*$$ ](img/480021_1_En_4_Chapter_TeX_IEq83.png), *z* [3] = *z* [1] + *z* [2]。求 (*z* [1] − *z* [3])(*z* [2] − *z* [3])∕*z* [2]。
9.  4.9. 已知复数 *z* [1] = 7 + 2*i*, *z* [2] = −*z* [1], ![ $$z_3=2-z_1^*$$ ](img/480021_1_En_4_Chapter_TeX_IEq84.png)。求 (*z* [1] *z* [2] + *z* [2] *z* [3] + *z* [1] *z* [3])∕*z* [1]。
10. 4.10. 求数 *z* 的共轭数，如果：
    1.  ![ $$z=\dfrac {1-3i}{1+3i}$$ ](img/480021_1_En_4_Chapter_TeX_IEq85.png);
    2.  ![ $$z=2i+\dfrac {1}{2+i}$$ ](img/480021_1_En_4_Chapter_TeX_IEq86.png).
11. 4.11. 求 *z*，如果 *z* − 3*z* ^∗ = 18 + 4*i*。
12. 4.12. 求 *z*，如果 3*z* ^∗− 7*z* = 10 − 10*i*。
13. 4.13. 证明对于任意 ![ $$z_1, z_2\in \mathbb {C}$$ ](img/480021_1_En_4_Chapter_TeX_IEq87.png)，以下等式成立：
    1.  ![ $$(z_1+z_2)^*=z_1^*+z_2^*$$ ](img/480021_1_En_4_Chapter_TeX_IEq88.png);
    2.  ![ $$(z_1 z_2)^*=z_1^* z_2^*$$ ](img/480021_1_En_4_Chapter_TeX_IEq89.png).
14. 4.14. 证明如果 |*z*| = 1，则 *z* ^(−1) = *z* ^∗。



## 4.15 三角不等式

证明对于任意 $z_1,z_2\in \mathbb {C}$，**三角不等式**成立：
$$
\mathrm{abs}\big(|z_1|-|z_2|\big)\leqslant |z_1+z_2| \leqslant |z_1|+|z_2|.
$$

## 4.16 求和计算

计算以下和式：

1.  (1)
    $$
    \sum \limits _{k=1}^{10} i^k
    $$

2.  (2)
    $$
    \sum \limits _{k=-49}^{49} i^k
    $$

## 4.17 简化表达式

简化表达式 $i^m$，其中 $m\in \mathbb {Z}$ 为任意整数。

## 4.18 三角形式表示

将复数表示为三角形式：

1.  (1) $2$
2.  (2) $3i$
3.  (3) $4 + 3i$
4.  (4) $-i$
5.  (5) $-3 - 6i$
6.  (6) $\sqrt {2}(1+i)$
7.  (7) $\sqrt {3}(-1+3i)$
8.  (8) $\dfrac {9+i}{9-i}$

## 4.19 代数形式表示

将以下复数表示为代数形式 $z = \operatorname{Re} z + i \operatorname{Im} z$：

1.  (1)
    $$
    z=\cos \dfrac {\pi }{3}+i\sin \dfrac {\pi }{3}
    $$

2.  (2)
    $$
    z=4\left (\cos {}(-\dfrac {\pi }{2})+i\sin {}(-\dfrac {\pi }{2})\right )
    $$

3.  (3)
    $$
    z=\dfrac {\sqrt {3}}{\cos \dfrac {3\pi }{4}+i\sin \dfrac {3\pi }{4}}
    $$

4.  (4)
    $$
    z=\cos {}(-\dfrac {\pi }{8})+i\sin {}(-\dfrac {\pi }{8})
    $$

## 4.20 指数形式证明

证明形如 $u=\dfrac {a+ib}{a-ib}$ 的复数（其中 $a,b\in \mathbb {R}$）可以表示为纯虚指数的指数形式，即：
$$
u=e^{i\delta},\quad \delta\in\mathbb{R}.
$$

## 4.21 计算 $i^i$

计算 $i^i$。

## 4.22 计算

计算以下值：

1.  (1) $\sqrt {8i}$
2.  (2) $\sqrt [6]{4096}$

## 4.23 单位根恒等式

证明单位根 $\omega_k$（其中 $0\leqslant k\leqslant n-1$）的恒等式 [24]：

1.  (1) 对于偶数 $n$ 和 $0\leqslant k\leqslant n/2-1$，有 $\omega_{k+n/2} = -\omega_k$；
2.  (2) 对于 $n > 1$，有 $\sum \limits _{k=0}^{n-1}\omega_k=0$；
3.  (3) 对于所有自然数 $n$，有 $\prod \limits _{k=0}^{n-1}\omega_k=(-1)^{n-1}$。

## 4.24 单位根恒等式

证明单位根 $\omega_k$（其中 $0\leqslant k\leqslant n-1$）对于所有自然数 $n$ 的恒等式：

1.  (1)
    $$
    \prod \limits _{k=0}^{n-1}(z-\omega_k)=z^n-1
    $$

2.  (2)
    $$
    \sum \limits _{k=0}^{n-1}(\omega_k)^d= \begin{cases} 0, & 1\leqslant d\leqslant n-1;\\ n, & d=n. \end{cases}
    $$

## 4.25 单位根恒等式

证明 $n$ 次单位根 $\omega_k$（其中 $k = 0, 1, \dots, n-1$）对于所有 $n > 2$ 的恒等式：

1.  (1)
    $$
    \sum \limits _{k=0}^{n-2}\omega_k\omega_{k+1}=-\omega_{n-1}
    $$

2.  (2)
    $$
    \sum \limits _{k=1}^{n-2}\dfrac {\omega_{k-1}\omega_{k+1}}{\omega_k}=-(1+\omega_{n-1})
    $$

3.  (3)
    $$
    \sum \limits _{\substack {k,k'=0\\ k < k'}}^{n-1} \omega_k\omega_{k'}=0
    $$

4.  (4)
    $$
    \sum \limits _{\substack {k,k'=0\\ k < k'}}^{n-1} \dfrac {\omega_k\omega_{k'}}{\omega_{k'-k}}=\dfrac {n}{1-\omega_2}
    $$

## 4.26 单位根求和

设 $\omega_k$（其中 $0\leqslant k\leqslant n-1$）是 $n$ 次单位根，$x$ 是任意复数且 $x \neq \omega_k$（对任意 $k$）。计算和式：
$$
\sum \limits _{k=0}^{n-1} \dfrac {\omega_k}{x-\omega_k}
$$

## 4.27 拉格朗日恒等式

证明对于自然数 $n\in \mathbb {N}$ 和 $\alpha \neq 2\pi k$（$k\in \mathbb {Z}$），**拉格朗日恒等式** [38] 成立：

1.  (a)
    $$
    \cos \alpha +\cos 2\alpha +\dots +\cos n\alpha =\dfrac {\sin (n\alpha /2)}{\sin \left (\alpha /2\right )}\cos [(n+1)\alpha /2]
    $$

2.  (b)
    $$
    \sin \alpha +\sin 2\alpha +\dots +\sin n\alpha =\dfrac {\sin (n\alpha /2)}{\sin \left (\alpha /2\right )}\sin [(n+1)\alpha /2]
    $$

## 4.28 棣莫弗公式证明

使用数学归纳法证明棣莫弗公式对于自然数指数 $n$ 成立。

## 4.29 三倍角公式

使用棣莫弗公式，用 $\cos \varphi$ 和 $\sin \varphi$ 表示 $\cos 3\varphi$ 和 $\sin 3\varphi$。

## 4.30 四倍角公式

用 $\cos \varphi$ 和 $\sin \varphi$ 表示 $\cos 4\varphi$ 和 $\sin 4\varphi$。




## 4.31. 韦达公式

存在用多项式的根表示其系数的关系（**韦达** 公式）。如果 `α[1]`, `α[2]`, …, `α[n]` 是多项式 `p(z) = x^n + a[1]x^(n-1) + ⋯ + a[n]` 的根，且每个根按其重数重复取值，则以下等式成立：

![ $$\displaystyle \begin{aligned} \alpha_1+\alpha_2+\dots+\alpha_n&amp;=-a_1,\\ \alpha_1\alpha_2+\alpha_2\alpha_3+\dots+\alpha_1\alpha_n+\alpha_2\alpha_3+\dots+\alpha_{n-1}\alpha_n&amp;=a_2,\\ \alpha_1\alpha_2\alpha_3+\alpha_1\alpha_2\alpha_4+\dots+\alpha_{n-2}\alpha_{n-1}\alpha_n&amp;=-a_3,\\ \dots\\ \alpha_1\alpha_2\dots\alpha_{n-1}+\alpha_1\alpha_2\alpha_{n-2}\alpha_n+\dots+\alpha_{2}\alpha_{3}\dots\alpha_n&amp;=(-1)^{n-1}a_{n-1},\\ \alpha_1\alpha_2\dots\alpha_n&amp;=(-1)^n a_n. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equu.png)

证明韦达公式的有效性。

## 4.32.

设 `z[1]`, `z[2]` 是二次三项式 `p(z) = z² + uz + v` 的根。用系数 `u` 和 `v` 表示以下值：

1.  (1)

    ![ $$z_1²+z_2²$$ ](img/480021_1_En_4_Chapter_TeX_IEq130.png);

2.  (2)

    ![ $$z_1^{-2}+z_2^{-2}$$ ](img/480021_1_En_4_Chapter_TeX_IEq131.png).

## 4.33.

设 `z[1]`, `z[2]` 是二次三项式 `p(z) = z² + uz + v` 的根。用系数 `u` 和 `v` 表示以下值：

1.  (1)

    ![ $$z_1⁴+z_2⁴$$ ](img/480021_1_En_4_Chapter_TeX_IEq132.png);

2.  (2)

    ![ $$z_1^{-4}+z_2^{-4}$$ ](img/480021_1_En_4_Chapter_TeX_IEq133.png).

## 4.34.

求以下每个方程所有根的和与积：

1.  (1)

    `z³ + 3z² + 3z + 1 = 0`;

2.  (2)

    `z⁴ + 10z² + 20 = 0`.

## 4.35.

求以下每个方程所有根的和与积：

1.  (1)

    `z¹⁰⁰ − 100z⁹⁹ + z⁹⁸ = 0`;

2.  (2)

    `z⁵ + z⁴ + 1 = 0`.

## 4.36. 计算行列式

![ $$\displaystyle \begin{aligned} \Delta = \begin{vmatrix} z_1 &amp; z_2 &amp; z_3\\ z_3 &amp; z_1 &amp; z_2\\ z_2 &amp; z_3 &amp; z_1 \end{vmatrix}, \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equv.png)

其中 `z[1]`, `z[2]` 和 `z[3]` 是三次方程 `z³ + αz + β = 0` 的根，系数为复数 `α, β ∈ ℂ`。

## 4.37.

使用卡当公式求解方程 `z³ − 3z + 2 = 0`。

## 4.38.

使用卡当公式求解方程 `2z³ − 13z² − 17z + 70 = 0`。

## 4.39.

使用克拉默法则求解以下线性方程组：

(a) ![ $$\left \{ \begin {array}{rcl} (1+i)x_1+(-2+2i)x_2+(1+i)x_3 &amp; = &amp; 1-i,\\ -x_1+ (3-i)x_2+(2+i)x_3 &amp; = &amp; -7+2i,\\ (-2-i)x_1+ (-1-i)x_3 &amp; = &amp; 3-5i;\\ \end {array} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq135.png)

(b) ![ $$\left \{ \begin {array}{rcl} (-2+2i)x_1+ (2+i)x_2+(2+2i)x_3 &amp; = &amp; 7i,\\ (-1+2i)x_1+(-2-i)x_2+ 2ix_3 &amp; = &amp; -8+2i,\\ (2+2i)x_1+ 2ix_2+ (1-i)x_3 &amp; = &amp; 2+4i;\\ \end {array} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq136.png)

(c) ![ $$\left \{ \begin {array}{rcl} (-1+i)x_3 &amp; = &amp; 1-3i,\\ (-1+i)x_1 -x_2+(-1-i)x_3 &amp; = &amp; 3-2i,\\ x_1+(4+i)x_2+ (3-i)x_3 &amp; = &amp; 4+8i;\\ \end {array} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq137.png)

(d) ![ $$\left \{ \begin {array}{rcl} (4+i)x_1-ix_2+ 3x_3 &amp; = &amp; -i,\\ 3x_1+4x_2+(1-i)x_3 &amp; = &amp; -4+9i,\\ ix_1+3x_2+ x_3 &amp; = &amp; -5+6i.\\ \end {array} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq138.png)

## 4.40.

使用高斯消元法求解以下线性方程组：

(a) ![ $$\left \{ \begin {array}{rcl} (2+i)x_1+ (1-i)x_2+ (1-i)x_3 &amp; = &amp; 8i,\\ (1-i)x_1+(-1+i)x_2+ ix_3 &amp; = &amp; -2,\\ -ix_1+ (3+i)x_2+(-1-i)x_3 &amp; = &amp; 8+4i;\\ \end {array} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq139.png)

(b) ![ $$\left \{ \begin {array}{rcl} (4-i)x_1+(4-i)x_2 -ix_3 &amp; = &amp; 2+9i,\\ 5x_1+ 3x_2 -ix_3 &amp; = &amp; 5+10i,\\ 2x_1+(2+i)x_2+(1+i)x_3 &amp; = &amp; 3+5i;\\ \end {array} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq140.png)

(c) ![ $$\left \{ \begin {array}{rcl} (1+2i)x_1+ (3+2i)x_2+(-2+2i)x_3 &amp; = &amp; 11+i,\\ (4-i)x_1+(-1+2i)x_2 -x_3 &amp; = &amp; 8+3i,\\ (1+i)x_1+ 2ix_2 &amp; = &amp; 4+8i;\\ \end {array} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq141.png)

(d) ![ $$\left \{ \begin {array}{rcl} 5x_1+(-2-i)x_2+(-3-i)x_3 &amp; = &amp; -12-i,\\ ix_1+(1+2i)x_2+ (2-i)x_3 &amp; = &amp; -3+i,\\ 2ix_2+ x_3 &amp; = &amp; -4+i.\\ \end {array} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq142.png)

## 4.41.

使用高斯消元法求解以下关于五个变量的线性方程组：

(a) ![ $$\left \{ {\begin {array}{rcl} (4-i)x_1+ ix_2+(-1+i)x_3+(4+2i)x_4+(-3+i)x_5 &amp; = &amp; -5-9i,\\ 2x_1- x_2- 3x_3+ (2-i)x_4+(-2-i)x_5 &amp; = &amp; 3-5i,\\ (1-i)x_1+(1-i)x_2+ (2-i)x_3+(-2-i)x_4+ 3x_5 &amp; = &amp; 10+11i,\\ (1+2i)x_1- 2x_2+(2+2i)x_3- 3x_4+(-2+i)x_5 &amp; = &amp; -2,\\ (-3+2i)x_1+ x_2+(-2+i)x_3- ix_4+ 2ix_5 &amp; = &amp; -11+3i;\\ \end {array}} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq143.png)

(b) ![ $$\left \{ {\begin {array}{rcl} -3x_1+(-3-i)x_2+ (2-i)x_3+(-2+i)x_4 +ix_5 &amp; = &amp; -2-i,\\ -x_1 +ix_2+(-3+2i)x_3 +(1+i)x_4+(4+2i)x_5 &amp; = &amp; 9+12i,\\ 2ix_1 +(2-i)x_2 +3x_3 +2x_4+(-2-i)x_5 &amp; = &amp; -9-5i,\\ (-3-i)x_1+(-3-i)x_2 +ix_3 +(1+i)x_4+(-1+i)x_5 &amp; = &amp; 4,\\ (2+i)x_1 +2x_2 +(1+i)x_3 {+}(3+2i)x_5 &amp; {=} &amp; -3+10i.\\ \end {array}} \right .$$ ](img/480021_1_En_4_Chapter_TeX_IEq144.png)

## 4.42.

以下哪些矩阵是埃尔米特矩阵？

1.  (1)

    ![ $$\begin {bmatrix}1 &amp; 2+10i \\ 2-10i &amp; 3\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq145.png);

2.  (2)

    ![ $$\dfrac {1}{\sqrt {2}}\begin {bmatrix} 1 &amp; -1 \\ -2 &amp; -2\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq146.png);

3.  (3)

    ![ $$\dfrac {1}{\sqrt {6}}\begin {bmatrix}2+2i &amp; 2i \\ -2i &amp; -2+2i\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq147.png);

4.  (4)

    ![ $$\begin {bmatrix} 3 &amp; -i\\-i &amp; 3\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq148.png);

5.  (5)

    ![ $$\dfrac {1}{\sqrt {10}}\begin {bmatrix}1 &amp; 0 &amp; 2 \\0 &amp; 3 &amp; 0 \\2 &amp; 0 &amp; -i\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq149.png);

6.  (6)

    ![ $$\begin {bmatrix}1 &amp; 1 &amp; 1 &amp; 1 \\ 1 &amp; i &amp; -1 &amp; -i \\ 1 &amp; -1 &amp; 1 &amp; -1 \\ 1 &amp; -i &amp; -1 &amp; i\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq150.png).

## 4.43.

埃尔米特矩阵的对角元素需要满足什么条件？

## 4.44.

证明如果 `Z[1]` 和 `Z[2]` 是同阶复矩阵，则矩阵 `½(Z[1]Z[2] + Z[2]Z[1])` 是埃尔米特矩阵。

## 4.45.

**反埃尔米特** 或 **斜埃尔米特** 矩阵是满足关系 `A^H = −A` 的矩阵 `A`。换句话说，这种矩阵的埃尔米特共轭等于将其所有元素乘以 (−1)。以下哪些矩阵是反埃尔米特矩阵？

1.  (1)




## 4.46

对反对角矩阵的对角元素施加了什么条件？

## 4.47

下列哪些矩阵是酉矩阵？

1.  (1)

    ![ $$\begin {bmatrix}1 &amp; 2 &amp; 3\\3 &amp; 2 &amp; 1\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq158.png);

2.  (2)

    ![ $$\dfrac {1}{\sqrt {2}}\begin {bmatrix} 1 &amp; -i \\-i &amp; 1\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq159.png);

3.  (3)

    ![ $$\dfrac {1}{3}\begin {bmatrix}2+i &amp; 2i \\-2i &amp; -2+i\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq160.png);

4.  (4)

    ![ $$\dfrac {1}{\sqrt {10}}\begin {bmatrix} 3 &amp; -i\\-i &amp; 3\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq161.png);

5.  (5)

    ![ $$\dfrac {1}{\sqrt {10}}\begin {bmatrix}1 &amp; 0 &amp; 0 \\0 &amp; e^{2i} &amp; 0 \\0 &amp; 0 &amp; e^{4i}\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq162.png);

6.  (6)

    ![ $$\dfrac {1}{2}\begin {bmatrix}1 &amp; 1 &amp; 1 &amp; 1 \\1 &amp; i &amp; -1 &amp; -i \\1 &amp; -1 &amp; 1 &amp; -1 \\1 &amp; -i &amp; -1 &amp; i\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq163.png).

## 4.48

为了使矩阵 ![ $$\begin {bmatrix} u_1 &amp; u_2 \\ -e^{i\varphi }u_2^* &amp; e^{i\varphi }u_1^*\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq164.png) 是酉矩阵，复数 `u[1]` 和 `u[2]` 以及实数 `φ` 必须满足什么条件？

## 4.49

在一次线性代数考试中，学生声称对于任意方阵 `A`，等式 ![ $$\ln (\exp A)=A$$ ](img/480021_1_En_4_Chapter_TeX_IEq165.png) 成立。这个学生说得对吗？

## ∗4.50

证明对于任意具有复数系数的方阵 `A`，恒等式 ![ $$\det (e^A)=e^{\mathrm {tr}\,A}$$ ](img/480021_1_En_4_Chapter_TeX_IEq166.png) 成立。

## 4.51

证明定理 4.4（见第 182 页）：酉矩阵的行列式是一个模等于一的复数。

## 4.52

计算泡利矩阵的对易子 `[σ[1], σ[2]]`、`[σ[2], σ[3]]` 和 `[σ[3], σ[1]]`。

## 4.53

计算泡利矩阵的乘积 `σ[1] σ[2] σ[3]`。

## ∗4.54

证明泡利矩阵 `σ[1]`、`σ[2]` 和 `σ[3]` 的 **欧拉恒等式** 的推广：

![ $$\displaystyle \begin{aligned} \exp(i\sigma_k\varphi)=I\cos\varphi+i\sigma_k\sin\varphi\;\text{ for }\;k=1,2,3, \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equ49.png) (4.49)

其中 ![ $$I=\begin {bmatrix}1 &amp; 0 \\0 &amp; 1\end {bmatrix}$$ ](img/480021_1_En_4_Chapter_TeX_IEq167.png) 是二阶单位矩阵。

## 4.55

狄拉克矩阵 `β` 的平方是什么？

## 4.56

计算狄拉克矩阵的乘积 `α[1] α[2] α[3] β`。

## 4.57

计算量子线路

![../images/480021_1_En_4_Chapter/480021_1_En_4_Equw_HTML.png](img/480021_1_En_4_Equw_HTML.png)

作用于初始处于状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq168_HTML.gif](img/480021_1_En_4_IEq168_HTML.gif) 的量子比特的结果。

## 4.58

计算量子线路

![../images/480021_1_En_4_Chapter/480021_1_En_4_Equx_HTML.png](img/480021_1_En_4_Equx_HTML.png)

作用于初始处于状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq169_HTML.gif](img/480021_1_En_4_IEq169_HTML.gif) 的量子比特的结果。

## 4.59

计算量子线路

![../images/480021_1_En_4_Chapter/480021_1_En_4_Equy_HTML.png](img/480021_1_En_4_Equy_HTML.png)

作用于初始处于状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq170_HTML.gif](img/480021_1_En_4_IEq170_HTML.gif) 的量子比特的结果，其中 `u,v ∈ ℂ`。

## 4.60

证明量子线路

![../images/480021_1_En_4_Chapter/480021_1_En_4_Equz_HTML.png](img/480021_1_En_4_Equz_HTML.png)

将状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq172_HTML.gif](img/480021_1_En_4_IEq172_HTML.gif) 转换为状态 ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq173_HTML.gif](img/480021_1_En_4_IEq173_HTML.gif)。

## 答案与解答

### 4.1

*解答。*

1.  (1) 复数运算应类似于代数多项式的相应运算，利用性质 `i² = -1`：

    ![ $$\displaystyle \begin{aligned} (3+i)(2+5i)&amp;=3\cdot 2+3\cdot (5i)+i\cdot 2+i\cdot (5i)\\ &amp;= 6+15i+2i+5i²=6+17i+5(-1)=1+17i; \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equaa.png)

2.  (2)

    `(3 - i)(3 + i) = 3² - i² = 10;`

3.  (3)

    `(1 - i)⁴ + (1 + i)⁴ = (1 - 4i + 6i² - 4i³ + i⁴) + (1 + 4i + 6i² + 4i³ + i⁴)`

    ![ $${=}\,2\left (1+6i²+(i²)²\right )=2\left (1+6(-1)+(-1)²\right )=-8$$ ](img/480021_1_En_4_Chapter_TeX_IEq174.png);

4.  (4)

    `2 - i³ = 2 - i ⋅ i² = 2 + i`.

### 4.2

*答案：*

1.  (1)

    `-1 + 3i;`

2.  (2)

    `29 + 14i;`

3.  (3)

    `-5 + 2i;`

4.  (4)

    `2i`.

### 4.3

*解答。*

我们进行代数变换，考虑到 `i² = -1`：

![ $$z_1 z_3 - z_2²= (5+i)(-1+3i)-(4-i)^{2}= 5\cdot (-1)+5\cdot (3i)+i\cdot (-1)+i\cdot (3i) - (16-8i+i²) = -8+14i-15+8i=-23+22i$$ ](img/480021_1_En_4_Chapter_TeX_IEq175.png).

### 4.4

*解答。*

我们进行代数运算：`z[1] z[2] = 1 + 3i`，![ $$z_3³=i$$ ](img/480021_1_En_4_Chapter_TeX_IEq176.png)，![ $$z_1³=-11+2i$$ ](img/480021_1_En_4_Chapter_TeX_IEq177.png)，![ $$z_3³-z_1³=11-i$$ ](img/480021_1_En_4_Chapter_TeX_IEq178.png)。结果为 ![ $$z_1z_2(z_3³-z_1³)=14+32i$$ ](img/480021_1_En_4_Chapter_TeX_IEq179.png)。

### 4.5

*解答。*



1.  (1) 我们进行代数变换：
    $$
    \begin{aligned}
    &(1+4i)^{3}+(1-4i)^{3} \\
    &\quad = (1+4i+1-4i)((1+4i)^{2}-(1-4i)(1+4i)+(1-4i)^{2})\\
    &\quad = 2(1+8i-16-17+1-8i-16)=-47\cdot 2=-94.
    \end{aligned}
    $$

2.  (2) 使用牛顿二项式公式：
    $$
    \begin{aligned}
    (a+b)^n = \sum _{k=0}^n C(n,k)a^{n-k}b^k,
    \end{aligned}
    $$
    该公式对所有 $a,b\in \mathbb {C}$ 和自然数 $n$ 成立：
    $$
    \begin{aligned}
    &(6-i)^{4}+(6+i)^{4} = 6⁴-4\cdot 6³\cdot i + 6\cdot 6² \cdot (-1) - 4\cdot 6i \cdot (-1) + (-1)\cdot (-1) \\
    &\quad + 6⁴ + 4\cdot 6³\cdot i + 6\cdot 6²\cdot (-1) + 4\cdot 6i\cdot (-1) + (-1)\cdot (-1) = 2162.
    \end{aligned}
    $$

## 4.6

*解答。*

记 $z_1 = a + ib$, $z_2 = c + id$。形如 $\dfrac {z_1}{z_2}$ 的分数，其中 $z_1, z_2\in \mathbb {C}$，可以通过乘以 $1\equiv \dfrac {z_2^*}{z_2^*}$ 来方便地进行变换：
$$
\begin{aligned}
\dfrac{z_1}{z_2}=\dfrac{z_1}{z_2}\cdot 1=\dfrac{z_1}{z_2}\cdot \dfrac{z_2^*}{z_2^*}=\dfrac{z_1 z_2^*}{z_2 z_2^*}=\dfrac{z_1 z_2^*}{|z_2|{}²}.
\end{aligned}
$$
这就是为什么两个复数 $z_1/z_2$（其中 $z_2 \neq 0$）相除的结果将是这个数：
$$
\begin{aligned}
\dfrac{z_1}{z_2}=\dfrac{a c+b d}{c²+d²}+i\dfrac{bc-ad}{c²+d²}.
\end{aligned}
$$

## 4.7

*解答。*

利用前一个问题中给出的提示（即 $z_1/z_2=(z_1z_2^*)/(z_2z_2^*)=(z_1z_2^*)/|z_2|{ }²$），我们得到

1.  (1)
    $\dfrac {3+i}{3-i}=\dfrac {(3+i)(3+i)}{9-i²}=\dfrac {1}{5}(4+3i)$;

2.  (2)
    $\dfrac {1+3i}{1-3i}=\dfrac {(1+3i)²}{1-9i²}=\dfrac {1}{5}(-4+3i)$;

3.  (3)
    $\dfrac {2+i²}{3+i³}=\dfrac {2-1}{3+i²\cdot i}=\dfrac {1}{10}(3+i)$;

4.  (4)
    $\dfrac {i}{1+i}+\dfrac {i}{1-i}=\dfrac {i(1-i)+i(1+i)}{(1+i)(1-i)}=i$.

## 4.8

*解答。*

求 $z_2$ 和 $z_3$：$z_2 = 2 - i$, $z_3 = (2 + i) + (2 - i) = 4$。之后，我们得到 $(z_1-z_3)(z_2-z_3)/z_2 = (2+i-4)(2-i-4)/(2-i) = -(2-i)(-2-i)/(2-i) = 2+i$。

## 4.9

*解答。*

求 $z_1$ 和 $z_2$：$z_2 = -7 - 2i$, $z_3 = -5 + 2i$。

然后，$z_1 z_2 = -45 - 28i$, $z_2 z_3 = 39 - 4i$, $z_1 z_3 = -39 + 4i$, $z_1 z_2 + z_2 z_3 + z_1 z_3 = -45 - 28i$。

最终答案是 $(z_1 z_2 + z_2 z_3 + z_1 z_3)/z_1 = -7 - 2i$。

## 4.10

*答案：*

1.  (1)
    $z=\dfrac {1}{5}(-4+3i)$;

2.  (2)
    $z=\dfrac {1}{5}(2-9i)$.

## 4.11

*解答。*

令 $z = a + ib$，则 $z - 3z^* = (a + ib) - 3(a - ib) = -2a + 4ib$。由于两个复数相等当且仅当它们的实部和虚部分别相等，我们得到
$$
\begin{aligned}
\begin{cases} -2a = 18,\\ 4b = 4; \end{cases}\Leftrightarrow \;\; \begin{cases} a = -9,\\ b = 1, \end{cases}
\end{aligned}
$$
因此 $z = -9 + i$。

## 4.12

*答案：* $z=-\dfrac {5}{2}+i$。

## 4.13

*证明。*

令 $z_1 = x_1 + iy_1$, $z_2 = x_2 + iy_2$，其中 $x_1, x_2, y_1, y_2\in \mathbb {R}$。

1.  (1) 用 $x_1$, $x_2$, $y_1$ 和 $y_2$ 表示等式的左边：
    $$
    \begin{aligned}
    (z_1+z_2)^*=[(x_1+x_2)+i(y_1+y_2)]^*=(x_1+x_2)-i(y_1+y_2).
    \end{aligned}
    $$
    现在变换其右边
    $$
    \begin{aligned}
    z_1^*+z_2^*=(x_1-iy_1)+(x_2-iy_2)=(x_1+x_2)-i(y_1+y_2).
    \end{aligned}
    $$
    因此，对于所有 $z_1, z_2\in \mathbb {C}$，$(z_1+z_2)^*=z_1^*+z_2^*$。

2.  (2) 等式的左边
    $$
    \begin{aligned}
    (z_1 z_2)^*=[(x_1+iy_1)(x_2+iy_2)]^*=(x_1x_2-y_1y_2)-i(x_1y_2+x_2y_1).
    \end{aligned}
    $$
    右边与左边一致：
    $$
    \begin{aligned}
    z_1^* z_2^*=(x_1-iy_1)(x_2-iy_2)=(x_1x_2-y_1y_2)-i(x_1y_2+x_2y_1)=(z_1 z_2)^*.
    \end{aligned}
    $$

## 4.14

*证明。*

取模为 1 的指数形式的数：$z = e^{i\varphi}$。经过代数变换
$$
\begin{aligned}
z^{-1}=(e^{i\varphi })^{-1}=e^{-i\varphi }=(e^{i\varphi })^*=z^*
\end{aligned}
$$
我们得到等式 $z^{-1} = z^*$。

## 4.15

*提示。*

利用 $z_1$ 和 $z_2$ 的几何解释。任意三角形一边的长度不大于另外两边长度之和，且不小于它们差的绝对值。

## 4.16

*解答。*

使用等比数列求和公式：
$$
\begin{aligned}
\sum _{k=1}^n q^k=q+\dots +q^n=\dfrac{q^{n+1}-q}{q-1}.
\end{aligned}
$$

1.  (1)
    $\sum \limits _{k=1}^{10} i^k=\dfrac {i^{11}-i}{i-1}=\dfrac {-i-i}{i-1}=\dfrac {-2i(-i-1)}{(i-1)(-i-1)}=-1+i$.

2.  (2)
    $\sum \limits _{k=-49}^{49} i^k=\dfrac {1}{i^{49}}\sum \limits _{k=-99}^{99} i^{(k+49)}$.

    在最后一个求和中，替换求和索引 $k' = k + 49$。那么所求的和变为以下形式：
    $$
    \begin{aligned}
    \sum _{k=-49}^{49} i^k&=i^{-49}\sum _{k'=0}^{98}i^{k'}=i^{-48-1}\dfrac{i^{99}-1}{i-1}=-i\cdot \dfrac{i^{99}-1}{i-1}\\
    &=-i\cdot \dfrac{i^{96}\cdot i³-1}{i-1}=-i\cdot \dfrac{i³-1}{i-1}=-\dfrac{i⁴-i}{i-1}=\dfrac{1-i}{i-1}=1.
    \end{aligned}
    $$

## 4.17

*解答。*

虚数单位具有性质 $i⁴ = 1$。考虑 $m$ 除以 4 的余数的四种情况：

1.  (1) $m = 4k$, $k\in \mathbb {Z}$,
    $$
    \begin{aligned}
    i^m=i^{4k}=(i⁴)^k=1^k=1;
    \end{aligned}
    $$



## 4.18 *解答。*

1.  (1) 为了将复数转换为三角形式，我们必须确定模 `ρ = |z|` 和辐角 `φ = arg z`。利用 `ρ` 和 `φ` 的公式，我们得到
    `ρ = √(x² + y²) = √(2² + 0²) = 2`,
    `φ = arctan(y/x) + 2πk = 0 + 2πk = 2πk, k ∈ ℤ`。
    因此，数字 2 的三角形式为
    `2(cos(2πk) + i sin(2πk)), 其中 k ∈ ℤ`。

2.  (2)
    `ρ = √(0 + 3²) = 3`, `φ = (π/2) sgn(3) + 2πk = π/2 + 2πk`,
    因此 `3i = 3(cos(π/2 + 2πk) + i sin(π/2 + 2πk))`, `k ∈ ℤ`。

3.  (3)
    `ρ = √(16 + 9) = 5`, `φ = arctan(3/4 + 2πk)`,
    `4 + 3i = 5(cos(arctan(3/4) + 2πk) + i sin(arctan(3/4) + 2πk))`, `k ∈ ℤ`。

4.  (4)
    `ρ = 1`, `φ = (π/2) sgn(-1) + 2πk = -π/2 + 2πk`;
    `-i = cos(π(2k - 1/2)) + i sin(π(2k - 1/2))`, `k ∈ ℤ`。

5.  (5)
    `ρ = √(9 + 36) = 3√5`, `φ = arctan(2) - π + 2πk`,
    `-3 - 6i = 3√5(cos(arctan(2) + π(2k - 1)) + i sin(arctan(2) + π(2k - 1)))`, `k ∈ ℤ`。

6.  (6)
    `ρ = 2`, `φ = π/4 + 2πk`,
    `√2 + √2 i = 2(cos(π/4 + 2πk) + i sin(π/4 + 2πk))`, `k ∈ ℤ`。

7.  (7)
    `ρ = √30`, `φ = arctan(-3) + π + 2πk`,
    `-√3 + 3√3 i = √30(cos(π - arctan(3) + 2πk) + i sin(π - arctan(3) + 2πk))`, `k ∈ ℤ`。

8.  (8) 将分数的分子和分母同时乘以 `(9 + i)`，并变换所得表达式：
    ```
    (9 + i) / (9 - i) = ((9 + i)(9 + i)) / ((9 - i)(9 - i)) = (80 + 18i) / 82 = 40/41 - (9/41)i
    ```
    `ρ = √((40/41)² + (9/41)²) = 1`, `φ = -arctan(9/41) + 2πk`。
    我们最终得到
    ```
    (9 + i) / (9 - i) = cos(2πk - arctan(9/40)) + i sin(2πk - arctan(9/40)), k ∈ ℤ
    ```

## 4.19 *解答。*

1.  (1)
    `cos(π/3) + i sin(π/3) = 1/2 + (√3/2)i`;

2.  (2)
    `4(cos(-π/2) + i sin(-π/2)) = -4i`;

3.  (3)
    `√3 / (cos(3π/4) + i sin(3π/4)) = -√6/2 i - √6/2`;

4.  (4)
    `cos(-π/8) + i sin(-π/8) = √(2 + √2)/2 - √(2 - √2)/2 i`.

## 4.20

*证明。*

考虑数字 `u` 的指数形式。令 `a + ib = ρe^(iφ)`，则 `a - ib = ρe^(-iφ)` 且
```
u = (a + ib) / (a - ib) = e^(iφ) / e^(-iφ) = e^(iφ) · e^(iφ) = e^(2iφ)
```
因此 `u = e^(iδ)`，其中 `δ = 2φ`。

## 4.21

*解答。*

虚数单位的指数表示形式为 `i = e^(iπ/2 + 2πik)`，其中 `k ∈ ℤ`。将虚数单位以指数形式写在底数位置，并利用恒等式 `(e^a)^b = e^(ab)`，我们得到
```
i^i = (e^(iπ/2 + 2πik))^i = e^(i²(π/2 + 2πk)) = e^(-π/2 + 2πk'), 其中 k, k' ∈ ℤ
```
从所考虑的例子可以看出，指数函数在复数集 `ℂ` 上是一个多值函数。

## 4.22 *答案：*

1.  (1)
    `√(8i) = ±2(1 + i)`;

2.  (2)
    `⁶√4096 ∈ {±4, ±2(1 ± i√3), ±2(1 ∓ i√3)}`。

## 4.23 *证明。*




## 1. (1) 变换数 *ω* [*k*+*n*∕2] 的指数表示

![ $$\displaystyle \begin{aligned} \omega _{k+n/2}=e^{\frac{2\pi i(k+n/2)}{n}}=e^{\frac{2\pi i k}{n}}e^{\pi i}=\omega _k e^{\pi i}. \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equba.png)

利用等式 *e* ^(*πi*) = −1，对于偶数 *n* 和 *k* = 0, 1, …, *n*∕2 − 1，我们得到 *ω* [*k*+*n*∕2] = −*ω* [*k*]。

## 2. (2) *ω* [*k*] 的值构成一个公比为 *ω* [1] = *e* ^(2*πi*∕*n*) 的等比数列

利用等比数列求和公式 ![ $$1+q+q²+\dots +q^n=\dfrac {1-q^{n+1}}{1-q}$$ ](img/480021_1_En_4_Chapter_TeX_IEq233.png)（其中 |*q*| < 1），我们得到：

![ $$\displaystyle \begin{aligned} \sum \limits _{k=0}^{n-1}\omega _k = \sum \limits _{k=0}^{n-1} e^{2\pi i k/n} = \dfrac{(e^{2\pi i/n})^n-1}{e^{2\pi i/n}-1}=0\. \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbb.png)

## 3. (3) 计算乘积

![ $$\displaystyle \begin{aligned} \prod \limits _{k=0}^{n-1}\omega _k=\prod \limits _{k=0}^{n-1} e^{2\pi i k/n}=e^{\sum \limits _{k=0}^{n-1} 2\pi i k/n}=e^{(2\pi i\sum \limits _{k=0}^{n-1} k)/n}. \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbc.png)

指数中的求和为 ![ $$\sum \limits _{k=0}^{n-1} k=\dfrac {n(n-1)}{2}$$ ](img/480021_1_En_4_Chapter_TeX_IEq234.png)，因此：

![ $$\displaystyle \begin{aligned} \prod \limits _{k=0}^{n-1}\omega _k=e^{\pi i(n-1)}=\cos{\pi (n-1)}+i\sin{\pi (n-1)}=(-1)^{n-1}. \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbd.png)

## 4.26

*答案:* ![ $$\dfrac {n}{x^n-1}$$ ](img/480021_1_En_4_Chapter_TeX_IEq235.png).

## 4.27

*证明.*

考虑求和 ![ $$\mathcal {Z}=\sum \limits _{k=1}^{n}e^{i\alpha k}$$ ](img/480021_1_En_4_Chapter_TeX_IEq236.png)。容易看出以下关系成立：

![ $$\displaystyle \begin{aligned} \cos \alpha +\cos 2\alpha +\dots +\cos n\alpha ={\mathrm{Re}\,} \mathcal{Z},\\ \sin \alpha +\sin 2\alpha +\dots +\sin n\alpha ={\mathrm{Im}\,} \mathcal{Z}. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Eqube.png)

利用等比数列求和公式计算 ![ $$\mathcal {Z}$$ ](img/480021_1_En_4_Chapter_TeX_IEq237.png)：

![ $$\displaystyle \begin{aligned} \mathcal{Z}=\sum \limits _{k=1}^{n}e^{i\alpha k}=\dfrac{e^{i\alpha (n+1)}-e^{i\alpha }}{e^{i\alpha }-1}. \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbf.png)

化简所得表达式，将分数乘以 ![ $$1=\dfrac {e^{-i\alpha /2}}{e^{-i\alpha /2}}$$ ](img/480021_1_En_4_Chapter_TeX_IEq238.png) 并进行简单变换：

![ $$\displaystyle \begin{aligned} \mathcal{Z}=\dfrac{e^{i\alpha (n+1)}-e^{i\alpha }}{e^{i\alpha }-1}\cdot \dfrac{e^{-i\alpha /2}}{e^{-i\alpha /2}}=\dfrac{e^{i\alpha (n+1/2)}-e^{i\alpha /2}}{e^{i\alpha /2}-e^{-i\alpha /2}}. \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbg.png)

所得分数的分母为 ![ $$e^{i\alpha /2}-e^{-i\alpha /2}=2i\sin {\alpha /2}$$ ](img/480021_1_En_4_Chapter_TeX_IEq239.png)。利用欧拉公式重写分子中的指数：

![ $$\displaystyle \begin{aligned} \mathcal{Z}&=\dfrac{1}{2i\sin{\alpha /2}}\Big [ \cos [(n+1/2)\alpha ]+i\sin [(n+1/2)\alpha ]-(\cos \alpha /2+i\sin \alpha /2) \Big ]\\ &= \dfrac{\sin [(n+1/2)\alpha ]-\sin \alpha /2}{2\sin \alpha /2}+\dfrac{\cos [(n+1/2)\alpha ]-\cos \alpha /2}{2i\sin \alpha /2}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbh.png)

进一步，使用已知的三角函数公式（见附录 B “三角函数公式”，公式 ([B.​16](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ16)) 和 ([B.​18](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ18))）：

![../images/480021_1_En_4_Chapter/480021_1_En_4_Equbi_HTML.png](img/480021_1_En_4_Equbi_HTML.png)

我们得到：

![ $$\displaystyle \begin{aligned} \mathcal{Z}=\dfrac{\sin (n\alpha /2)}{\sin \left (\alpha /2\right )}\cos [(n+1)\alpha /2]+i\,\dfrac{\sin (n\alpha /2)}{\sin \left (\alpha /2\right )}\sin [(n+1)\alpha /2], \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbj.png)

由此直接得到拉格朗日恒等式。

## 4.28

*证明.*

将谓词 “![ $$(\cos \varphi +i\sin \varphi )^n = \cos n\varphi +i\sin n\varphi $$ ](img/480021_1_En_4_Chapter_TeX_IEq240.png)” 记为 *P*(*n*)，并用数学归纳法证明命题 ∀*n* *P*(*n*)。

**基础步骤**

对于 *n* = 1，我们得到恒等式 ![ $$(\cos \varphi +i\sin \varphi )¹ = \cos \varphi + i\sin \varphi $$ ](img/480021_1_En_4_Chapter_TeX_IEq241.png)，因此 *P*(1) 成立。

**归纳步骤**

假设 *P*(*k*) 成立，其中 ![ $$k\in \mathbb {N}$$ ](img/480021_1_En_4_Chapter_TeX_IEq242.png)。证明命题 *P*(*k* + 1) 的真实性。我们需要证明：

![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k+1} = \cos \, (k+1)\varphi +i\sin \, (k+1)\varphi . \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbk.png)

考虑表达式 ![ $$(\cos \varphi +i\sin \varphi )^{k+1}$$ ](img/480021_1_En_4_Chapter_TeX_IEq243.png) 并将其表示为：

![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k+1}=(\cos \varphi +i\sin \varphi )^k\cdot (\cos \varphi +i\sin \varphi ). \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbl.png)

根据归纳假设，第一个因子为：

![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k}=\cos \, k\varphi +i\sin \, k\varphi . \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbm.png)

则：

![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k+1}=(\cos \, k\varphi +i\sin \, k\varphi )\cdot (\cos \varphi +i\sin \varphi ). \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbn.png)

利用附录 B 中提供的三角函数恒等式（公式 ([B.​11](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ11)) 和 ([B.​9](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ9))）：

![ $$\displaystyle \begin{aligned} \cos (a+b)=\cos a\cos b-\sin a\sin b,\\ \sin (a+b)=\sin a\cos b+\cos a\sin b, \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equbo.png)

假设 *a* = *kφ*, *b* = *φ*，我们得到：

![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k+1}&=\underbrace{(\cos k\varphi \cos \varphi -\sin k\varphi \sin \varphi )}_{\cos \,(k+1)\varphi }{}\\ &\quad +i\underbrace{(\sin k\varphi \cos \varphi +\cos k\varphi \sin \varphi )}_{\sin \,(k+1)\varphi }. \end{aligned} $$ ](img/480021_1_En_4_Chapter_TeX_Equbp.png)

因此，根据数学归纳法原理，棣莫弗公式

![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^n = \cos n\varphi +i\sin n\varphi \end{aligned}$$ ](img/480021_1_En_4_Chapter_TeX_Equbq.png)

对所有自然数 ![ $$n\in \mathbb {N}$$ ](img/480021_1_En_4_Chapter_TeX_IEq244.png) 成立。

## 4.29

*解.*

考虑问题陈述的更一般情况，用角 *φ* 的正弦和余弦表示 ![ $$\cos n\varphi $$ ](img/480021_1_En_4_Chapter_TeX_IEq245.png) 和 ![ $$\sin n\varphi $$ ](img/480021_1_En_4_Chapter_TeX_IEq246.png)。




为此，请注意棣莫弗公式（4.1）的左侧是一个可以用牛顿二项式公式（见第 192 页）展开的表达式。因此，将左侧表示为以下形式：
$$
\begin{aligned}
(\cos \varphi +i\sin \varphi )^n &= \sum _{j=0}^n C(n,j)(\cos ^{n-j} \varphi )(i\sin \varphi )^j\\
&=\sum _{j=0}^n i^j\,C(n,j)\cos ^{n-j}\!\varphi \,\sin ^j\!\varphi .
\end{aligned}
$$

将求和按 *j* 的偶数值（*j* = 2*k*）和奇数值（*j* = 2*k* + 1）分成两个和，并引入新的求和变量 $k\in \mathbb {N}$ 是方便的：

$$
\begin{aligned}
&(\cos \varphi +i\sin \varphi )^n\\
&\quad =\sum _{k=0}^{\lfloor n/2\rfloor }i^{2k}C(n,2k)\cos ^{n-2k} \varphi \,\sin ^{2k}\varphi \\
&\qquad + \sum _{k=0}^{\lfloor (n-1)/2\rfloor }i^{2k+1}C(n,2k+1)\cos ^{n-2k-1} \varphi \,\sin ^{2k+1}\varphi \\
&\quad =\sum _{k=0}^{\lfloor n/2\rfloor }(-1)^kC(n,2k)\cos ^{n-2k} \varphi \,\sin ^{2k}\varphi \\
&\qquad +i\sum _{k=0}^{\lfloor (n-1)/2\rfloor }(-1)^kC(n,2k+1)\cos ^{n-2k-1} \varphi \,\sin ^{2k+1}\varphi .
\end{aligned}
$$

现在我们只需利用 $\cos n\varphi ={\mathrm {Re}\,} (\cos \varphi +i\sin \varphi )^n$ 这一事实，

![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq249_HTML.gif](img/480021_1_En_4_IEq249_HTML.gif)。我们得到倍角的余弦和正弦公式：
$$
\begin{aligned}
&\cos n\varphi =\sum _{k=0}^{\lfloor n/2\rfloor }(-1)^kC(n,2k)\cos ^{n-2k} \varphi \,\sin ^{2k}\varphi ,\\
&\sin n\varphi =\sum _{k=0}^{\lfloor (n-1)/2\rfloor }(-1)^kC(n,2k+1)\cos ^{n-2k-1} \varphi \,\sin ^{2k+1}\varphi .
\end{aligned}
$$
对于 *n* = 3，所得公式的形式为
$$
\begin{aligned}
&\cos 3\varphi =\sum _{k=0}¹(-1)^k C(3,2k)\cos ^{3-2k} \varphi \,\sin ^{2k}\varphi =\cos ³\varphi -3\cos \varphi \sin ²\varphi ,\\
&\sin 3\varphi =\sum _{k=0}¹(-1)^k C(3,2k+1)\cos ^{3-2k-1} \varphi \,\sin ^{2k+1}\varphi =3\cos ²\varphi \sin \varphi -\sin ³\varphi .
\end{aligned}
$$

### 4.30

*答案：*

$$
\begin{aligned}
\cos 4\varphi &=\sum _{k=0}²(-1)^k C(4,2k)\cos ^{4-2k} \varphi \,\sin ^{2k}\varphi \\
&=\cos ⁴\varphi -6\cos ²\varphi \sin ²\varphi +\sin ⁴\varphi , \\
\sin 4\varphi &=\sum _{k=0}¹(-1)^k C(4,2k+1)\cos ^{4-2k-1} \varphi \,\sin ^{2k+1}\varphi \\
&=4\cos ³\varphi \sin \varphi -4\cos \varphi \sin ³\varphi .
\end{aligned}
$$

### 4.31

*提示。*

将多项式 *p*(*z*) 因式分解的右侧括号相乘，并将所得的同次幂系数与 *p*(*z*) 的系数进行比较。

### 4.32

*解答。*

1.  (1) 将 $z_1²+z_2²$ 表示为
    $$
    \begin{aligned}
    z_1²+z_2²=(z_1+z_2)²-2z_1 z_2
    \end{aligned}
    $$
    并利用前一问题中证明的韦达公式表示 *p*(*z*) 的根之和与积：
    $$
    \begin{aligned}
    z_1²+z_2²=(-u)²-2v=u²-2v.
    \end{aligned}
    $$

2.  (2)
    $$
    \dfrac {1}{z_1²}+\dfrac {1}{z_2²}=\dfrac {z_1²+z_2²}{z_1² z_2²}=\dfrac {u²-2v}{v²}
    $$

### 4.33

*答案：*

1.  (1)
    $z_1⁴+z_2⁴=(u²-2v)²-2v²$;

2.  (2)
    $\dfrac {1}{z_1⁴}+\dfrac {1}{z_2⁴}=\dfrac {(u²-2v)²-2v²}{v⁴}$.

### 4.34

*答案：*

1.  (1)
    $\sum \limits _{k=1}³ z_k=-3$, $\prod \limits _{k=1}³ z_k=-1$;

2.  (2)
    $\sum \limits _{k=1}⁴ z_k=0$, $\prod \limits _{k=1}⁴ z_k=20$.

### 4.35

*答案：*

1.  (1)
    $\sum \limits _{k=1}⁴ z_k=100$, $\prod \limits _{k=1}⁴ z_k=0$;

2.  (2)
    $\sum \limits _{k=1}⁵ z_k=-1$, $\prod \limits _{k=1}⁵ z_k=-1$.

### 4.36

*解答。*

在行列式中，将第二行和第三行加到第一行：
$$
\begin{aligned}
\Delta = \begin{vmatrix}
z_1+z_2+z_3 & z_1+z_2+z_3 & z_1+z_2+z_3 \\
z_3 & z_1 & z_2 \\
z_2 & z_3 & z_1
\end{vmatrix}.
\end{aligned}
$$

根据韦达公式（见问题 **4.31**），*z* [1] + *z* [2] + *z* [3] 的所有根之和等于二次项 *z* ² 的系数取相反数。对于方程 *z* ³ + *αz* + *β* = 0，我们有 *z* [1] + *z* [2] + *z* [3] = 0，因此，行列式 Δ 的第一行完全由零元素组成。显然，这样的行列式等于零。

### 4.37

*答案：* *z* [1] = −2, *z* [2] = *z* [3] = 1.

### 4.38

*答案：* *z* [1] = 7, $z_2=-\dfrac {5}{2}$, *z* [3] = 2.

### 4.39

*答案：*

1.  (a)
    [*x* [1], *x* [2], *x* [3]]^(*T*) = [2*i*, −2, *i*]^(*T*);

2.  (b)
    [*x* [1], *x* [2], *x* [3]]^(*T*) = [*i*, 1, 2 + 2*i*]^(*T*);

3.  (c)
    [*x* [1], *x* [2], *x* [3]]^(*T*) = [−3, 3, −2 + *i*]^(*T*);

4.  (d)
    [*x* [1], *x* [2], *x* [3]]^(*T*) = [1, −1 + 2*i*, −2 − *i*]^(*T*).

### 4.40

*答案：*

1.  (a)
    [*x* [1], *x* [2], *x* [3]]^(*T*) = [2*i*, 1 + *i*, −2 + 2*i*]^(*T*);

2.  (b)
    [*x* [1], *x* [2], *x* [3]]^(*T*) = [3 + 2*i*, −3 + *i*, 3 − *i*]^(*T*);

3.  (c)
    [*x* [1], *x* [2], *x* [3]]^(*T*) = [2, 3 − *i*, −1 + 2*i*]^(*T*);

4.  (d)
    [*x* [1], *x* [2], *x* [3]]^(*T*) = [−2 + 2*i*, 3*i*, 2 + *i*]^(*T*).

### 4.41

*答案：*

1.  (a)
    [*x* [1], *x* [2], *x* [3], *x* [4], *x* [5]]^(*T*) = [2 + *i*, *i*, −1 + *i*, −2, 1 + 2*i*]^(*T*);

2.  (b)
    [*x* [1], *x* [2], *x* [3], *x* [4], *x* [5]]^(*T*) = [*i*, −2, −1 − *i*, 1 + *i*, 2 + 2*i*]^(*T*).

### 4.42

*答案：* 厄米矩阵是 1) 和 2)。

### 4.43

*答案：* 厄米矩阵的对角元素是实数。

### 4.44

*证明。*

引入记号 $W=\dfrac {1}{2}(Z_1Z_2+Z_2Z_1)$ 并求 *W* 的厄米共轭矩阵：
$$
\begin{aligned}
W^H=\left (\dfrac{1}{2}(Z_1Z_2+Z_2Z_1)\right )^H{=}\dfrac{1}{2}((Z_1Z_2)^H+(Z_2Z_1)^H){=}\dfrac{1}{2}(Z_2Z_1+Z_1Z_2){=}W.
\end{aligned}
$$

由此证明 *W* 是一个厄米矩阵。

### 4.45



*答案：* 反厄米矩阵是矩阵 (1)、(5)、(6)。

1.  4.46

    *答案：* 反厄米矩阵的对角元素是纯虚数值。

1.  4.47

    *答案：* 酉矩阵是矩阵 (2)、(3)、(4)、(6)。

1.  4.48

    *答案：* `|u[1]|² + |u[2]|² = 1`，`φ ∈ ℝ` 是任意实数。

1.  4.49

    *解答。*

    在这种情况下，学生是错误的，因为对于 `A = 2πiI`，其中 `I` 是单位矩阵，我们有 `exp(A) = e^{2πi}I = I`，因此，`ln(exp(A)) = O ≠ A`。

1.  4.50

    *提示。*

    对于对角矩阵 `det(e^A) = e^{λ_1}e^{λ_2}...e^{λ_n} = e^{tr A}`。至于非对角矩阵，如果可能，我们将其对角化，或者，以任何预定义的精度，用一系列矩阵来近似它，其中每个矩阵都是可对角化的。

1.  4.51

    *证明。*

    设 `U` 是任意酉矩阵。利用第 181 页厄米共轭的性质 (6)，将行列式 `U` 的模表示为以下形式：
    ```
    |det U| = √((det U)(det U)*) = √((det U)(det U^H)).
    ```
    由于矩阵行列式的乘积等于其乘积的行列式，`∀ A, B (det A · det B = det(AB))`，那么
    ```
    |det U| = √(det(UU^H)) = √(det I) = 1.
    ```
    因此，酉矩阵的行列式的模等于 1。

1.  4.52

    *答案：* `[σ[1], σ[2]] = 2iσ[3]`，`[σ[2], σ[3]] = 2iσ[1]`，`[σ[3], σ[1]] = 2iσ[2]`。

1.  4.53

    *答案：* `σ[1]σ[2]σ[3] = iI`，其中 `I` 是 2 × 2 的单位矩阵。

1.  4.55

    *答案：* `β² = I`，其中 `I` 是 4 × 4 的单位矩阵。

1.  4.56

    *答案：*
    ```
    α₁α₂α₃β = [[0, 0, -i, 0],
                [0, 0, 0, -i],
                [i, 0, 0, 0],
                [0, i, 0, 0]].
    ```

1.  4.57

    *解答。*

    量子比特 `|0⟩` 的状态由矩阵 `[[1], [0]]` 描述。考虑到表 4.1 中量子元件 `H`、`S` 和 `X` 的矩阵表示，我们得到
    ```
    [[1, 0], [0, 1]] * [[1, 1], [1, -1]]/√2 * [[1, 0], [0, i]] * [[0, 1], [1, 0]] * [[1], [0]] = [[i], [1]]/√2.
    ```
    因此，作为量子电路作用于处于状态 `|0⟩` 的量子比特的结果，它转变为状态 `[[i], [1]]/√2`。

1.  4.58

    *答案：* 作为量子电路作用于处于状态 `|1⟩` 的量子比特的结果，它转变为状态 `[[-i], [1]]/√2`。

1.  4.59

    *答案：* 处于状态 `[[1], [1]]/√2` 的量子比特，转变为状态 `[[i], [1]]/√2`。

脚注 12345678910111213© Springer Nature Switzerland AG 2021S. Kurgalin, S. Borzunov《使用 Python 的代数与几何》[`doi.org/10.1007/978-3-030-61541-3_5`](https://doi.org/10.1007/978-3-030-61541-3_5)

# 5. 向量空间

谢尔盖·库尔加林^(1  ) 和谢尔盖·博尔祖诺夫^(1  )(1)数字技术系，沃罗涅日国立大学，沃罗涅日，俄罗斯

我们称 *n* **维算术向量**为 *n* 个实数的有序集合。

数字 `x[i]` (`i = 1, 2, …, n`) 称为向量 `x` 的**坐标**或**分量**。它们可以写成行形式：`x = (x[1], x[2], …, x[n])`，或列形式：
```
x = [[x₁], [x₂], [⋮], [xₙ]]。
```
(5.1)

为了表示向量并将其与标量值区分开来，使用粗体字体，例如 `a`、`b`、`c` 等。(³¹)

如果等式 `x[1] = y[1]`、`x[2] = y[2]`、…、`x[n] = y[n]` 成立，则向量 `x = (x[1], x[2], …, x[n])` 和 `y = (y[1], y[2], …, y[n])` 称为**相等向量**。

向量 `x` 和 `y` 的**和**是向量
```
x + y = (x₁ + y₁, x₂ + y₂, …, xₙ + yₙ)。
```
(5.2)

数 `α` 与向量 `x` 的**乘积**是向量
```
αx = (αx₁, αx₂, …, αxₙ)。
```
(5.3)

向量 `x` 和 `y` 的**差**是向量
```
x - y = x + (-1)y = (x₁ - y₁, x₂ - y₂, …, xₙ - yₙ)。
```
(5.4)

**零向量**，或**空向量**，是坐标为零的向量 `0 = (0, 0, …, 0)`。显然 `x + 0 = x - 0 = x`。

对于向量 `x ∈ ℝ`，用 `-x` 表示坐标为
```
(-x₁, -x₂, …, -xₙ)
```
(5.5)
的向量，这样的向量被称为相对于 `x` 的**相反向量**。

由引入的定义可知，`-x = (-1) · x` 且 `x + (-x) = 0`。

所有算术向量的集合，连同其上定义的加法和乘法运算，称为 *n* **维算术空间**，记作 `ℝⁿ` [30]。

例 5.1



![ $$\mathbb R¹$$ ](img/480021_1_En_5_Chapter_TeX_IEq6.png) 是一个一维空间（直线），![ $$\mathbb R²$$ ](img/480021_1_En_5_Chapter_TeX_IEq7.png) 是一个二维空间（平面），而 ![ $$\mathbb R³$$ ](img/480021_1_En_5_Chapter_TeX_IEq8.png) 是一个三维空间。![ $$\hfill \square $$ ](img/480021_1_En_5_Chapter_TeX_IEq9.png)

## 5.1 空间 ![ $$\mathbb R^n$$ ](img/480021_1_En_5_Chapter_TeX_IEq10.png) 中向量的线性相关性

考虑一组向量 ![ $$\boldsymbol {x}_1,\boldsymbol {x}_2, \dots , \boldsymbol {x}_k \in \mathbb R^n$$ ](img/480021_1_En_5_Chapter_TeX_IEq11.png) 和实数 ![ $$\alpha _1,\alpha _2, \dots , \alpha _k \in \mathbb R$$ ](img/480021_1_En_5_Chapter_TeX_IEq12.png)。

向量 ***x*** = *α* [1] ⋅***x*** [1] + *α* [2] ⋅***x*** [2] + ⋯ + *α* [*k*] ⋅***x*** [*k*] 被称为向量 ***x*** [1], ***x*** [2], …, ***x*** [*k*] 的**线性组合**。

例 5.2
给定向量
![ $$\displaystyle \begin{aligned} \boldsymbol{x}_1= \begin{bmatrix} 3\\ -2\\ -1 \end{bmatrix},\;\; \boldsymbol{x}_2= \begin{bmatrix} 4\\ 3\\ 0 \end{bmatrix},\;\; \boldsymbol{x}_3= \begin{bmatrix} 5\\ 3\\ 7 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ6.png) (5.6)
那么，向量 ![ $$\boldsymbol {x}=2\boldsymbol {x}_1-3\boldsymbol {x}_2+\boldsymbol {x}_3=\begin {bmatrix} -1\\-10\\ 5\end {bmatrix}$$ ](img/480021_1_En_5_Chapter_TeX_IEq13.png) 是向量 ***x*** [1], ***x*** [2], ***x*** [3] 的线性组合。![ $$\hfill \square $$ ](img/480021_1_En_5_Chapter_TeX_IEq14.png)

如果从等式 *α* [1] ⋅***x*** [1] + *α* [2] ⋅***x*** [2] + ⋯ + *α* [*k*] ⋅***x*** [*k*] = ***0*** 可以推出 *α* [1] = *α* [2] = ⋯ = *α* [*k*] = 0，则向量组 ***x*** [1], ***x*** [2], …, ***x*** [*k*] 被称为**线性无关**的。

如果存在一组实数 *α* [1], *α* [2], …, *α* [*k*]，其中至少有一个不等于零，那么该向量组被称为**线性相关**的。

例 5.3
给定向量 ***x*** [1] = (2, −3) 和 ***x*** [2] = (4, 5)。证明它们是线性无关的。

求解方程组
![ $$\displaystyle \begin{aligned} \alpha_1 \begin{bmatrix} 2\\ -3 \end{bmatrix}+ \alpha_2 \begin{bmatrix} 4\\ 5 \end{bmatrix}= \begin{bmatrix} 0\\ 0 \end{bmatrix}, \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ7.png) (5.7)
![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} \alpha_1 \cdot 2 + \alpha_2 \cdot 4 &amp; = &amp; 0,\\ \alpha_1 \cdot (-3) + \alpha_2 \cdot 5 &amp; = &amp; 0\. \end{array} \right. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ8.png) (5.8)
由于该方程组有唯一解 *α* [1] = *α* [2] = 0，因此向量 ***x*** [1] 和 ***x*** [2] 是线性无关的。![ $$\hfill \square $$ ](img/480021_1_En_5_Chapter_TeX_IEq15.png)

注
假设向量 ***x*** [1], ***x*** [2], …, ***x*** [*k*] 是线性相关的。那么，至少有一个系数 *α* [*i*] 不为零（例如，*α* [1]≠0）。在这种情况下，我们可以写成
![ $$\displaystyle \begin{aligned} \boldsymbol{x}_1=-\dfrac{\alpha_2}{\alpha_1}\boldsymbol{x}_2-\dfrac{\alpha _3}{\alpha_1}\boldsymbol{x}_3- \dots - \dfrac{\alpha_k}{\alpha_1}\boldsymbol{x}_k. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ9.png) (5.9)

因此，如果向量是线性相关的，那么其中一个向量可以由其余所有向量线性表示 [30]。反之亦然：如果向量组中的一个向量可以由其余向量线性表示，那么这些向量就是线性相关的。后一个性质可以作为向量线性相关性的定义。

## 5.2 空间 ![ $$\mathbb R^n$$ ](img/480021_1_En_5_Chapter_TeX_IEq16.png) 中的基

在引入向量空间 ![ $$\mathbb R^n$$ ](img/480021_1_En_5_Chapter_TeX_IEq17.png) 中基的概念之前，让我们先证明以下定理。

定理 5.1
*空间* ![ $$\mathbb R^n$$ ](img/480021_1_En_5_Chapter_TeX_IEq18.png) *中任意 n + 1 个向量的组都是线性相关的。*

证明
取任意 *n* + 1 个向量
![ $$\displaystyle \begin{aligned} \boldsymbol{x}_i=(x_{1i},x_{2i},\dots,x_{ni}), \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ10.png) (5.10)
其中 *i* = 1, 2, …, *n* + 1。
构造它们的线性组合并令其等于零向量：
![ $$\displaystyle \begin{aligned} \alpha_1 \cdot \boldsymbol{x}_1+\alpha_2 \cdot \boldsymbol{x}_2+\dots+\alpha _{n+1} \cdot \boldsymbol{x}_{n+1} = \boldsymbol{0}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ11.png) (5.11)
将此等式按分量写出，我们得到一个包含 *n* + 1 个未知数 *α* [1], *α* [2], …, *α* [*n*+1] 的 *n* 个方程的方程组：
![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ12_HTML.png](img/480021_1_En_5_Equ12_HTML.png) (5.12)

该方程组 (5.12) 的系数矩阵与相应的增广矩阵仅在零列上有所不同，因此它们的秩相等。因此，根据克罗内克-卡佩利定理，该方程组有无穷多解。这些解中必然包含一个非零解。因此，存在一组非零系数 *α* [1], *α* [2], …, *α* [*n*+1]，使得向量 ***x*** [1], ***x*** [2], …, ***x*** [*n*+1] 的线性组合等于一个非零向量。因此，向量 ***x*** [*i*]（其中 ![ $$1\leqslant i\leqslant n+1$$ ](img/480021_1_En_5_Chapter_TeX_IEq19.png)）是线性相关的。

任何由 *n* 个线性无关向量 ***b*** [1], ***b*** [2], …, ***b*** [*n*] 组成的组被称为向量空间的**基**。

考虑空间 ![ $$\mathbb R^n$$ ](img/480021_1_En_5_Chapter_TeX_IEq20.png) 中的向量组：
![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ13_HTML.png](img/480021_1_En_5_Equ13_HTML.png) (5.13)
这些向量是线性无关的，因为由条件
![ $$\displaystyle \begin{aligned} \alpha_1 \cdot \boldsymbol{e}_1+ \dots + \alpha_n \cdot \boldsymbol{e}_n = \boldsymbol{0} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ14.png) (5.14)
可以直接推出等式组 *α* [1] = *α* [2] = ⋯ = *α* [*n*] = 0。

向量 ***e*** [1], ***e*** [2], …, ***e*** [*n*] 被称为空间 ![ $$\mathbb R^n$$ ](img/480021_1_En_5_Chapter_TeX_IEq21.png) 的**标准基向量**；它们构成了该空间中的基。

**结论**：空间 ![ $$\mathbb R^n$$ ](img/480021_1_En_5_Chapter_TeX_IEq22.png) 中的线性无关向量组最多只能有 *n* 个向量。

考虑一个由 *n* 个向量组成的组
![ $$\displaystyle \begin{aligned} \boldsymbol{x}_i=(x_{1i},x_{2i},\dots,x_{ni}),\;\text{ where } i=1,2,\dots,n. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ15.png) (5.15)
构造向量的坐标矩阵：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} x_{11} &amp; x_{12} &amp; \dots &amp; x_{1n}\\ x_{21} &amp; x_{22} &amp; \dots &amp; x_{2n}\\ \vdots &amp; \vdots &amp; \ddots &amp; \vdots\\ x_{n1} &amp; x_{n2} &amp; \dots &amp; x_{nn} \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ16.png) (5.16)



这样的矩阵被称为**向量组的矩阵**，其行列式被称为**向量组的行列式**。

## 定理 5.2

*一个向量组构成基的充分必要条件是该向量组的行列式不为零。*

**证明**
考虑任意一个由 *n* 个向量组成的向量组
$$
\boldsymbol{x}_i=(x_{1i},x_{2i},\dots,x_{ni}),\;\; i=1,2,\dots,n.
$$
(5.17)
构造它们的线性组合并令其等于零向量：
![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ18_HTML.png](img/480021_1_En_5_Equ18_HTML.png)
(5.18)

我们将得到一个包含 *n* 个未知数的 *n* 个方程组成的齐次线性方程组，且其行列式不为零。在这种情况下，该方程组只有零解，即 `α[i] = 0`，其中 `i = 1, 2, …, n`，因此该向量组构成一个基。

## 定理 5.3

*假设向量* `x[1]`, `x[2]`, …, `x[n]` *构成一个基。那么，$\mathbb R^n$ 中的任意向量* `y` *都可以唯一地表示为这些向量* `x[i]` (`i = 1, 2, …, n`) *的线性组合：*
$$
\boldsymbol{y}=\alpha_1 \cdot \boldsymbol{x}_1 + \alpha_2 \cdot \boldsymbol{x}_2 +\dots+ \alpha_n \cdot \boldsymbol{x}_n.
$$
(5.19)

**证明**
将展开式 (5.19) 写成分量形式：
![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ20_HTML.png](img/480021_1_En_5_Equ20_HTML.png)
(5.20)

我们得到了一个包含 *n* 个未知数的 *n* 个方程组成的非齐次线性方程组。由于该方程组的行列式不为零，根据克拉默法则，该方程组有唯一解。

### 注

公式 (5.19) 被称为向量 `y` **在基** `x[i]` (`i = 1, 2, …, n`) **下的展开式**。

## 示例 5.4

证明向量 `a = (1, 1, 4)`, `b = (0, −3, 2)` 和 `c = (2, 1, −1)` 构成一个基。

构造向量组的行列式并计算：
$$
\left|\begin{array}{ccc} 1 & 0 & 2\\ 1 & -3 & 1\\ 4 & 2 & -1\\ \end{array}\right|= 1\cdot (3-2) + 2\cdot (2+12)=29.
$$
(5.21)

由于该向量组的行列式不为零，因此向量 `a`, `b` 和 `c` 构成一个基。

## 示例 5.5

将向量 `d = (6, 5, −14)` 在基 (`a`, `b`, `c`) 下展开（参见上一个示例）。

将向量 `d` 表示为展开式：
$$
\boldsymbol{d}=\alpha_1 \cdot \boldsymbol{a}+\alpha_2 \cdot \boldsymbol{b}+\alpha_3 \cdot \boldsymbol{c}.
$$
(5.22)
我们有
$$
\begin{bmatrix} 6\\ 5\\ -14 \end{bmatrix}= \alpha_1 \begin{bmatrix} 1\\ 1\\ 4 \end{bmatrix}+ \alpha_2 \begin{bmatrix} 0\\ -3\\ 2 \end{bmatrix}+ \alpha_3 \begin{bmatrix} 2\\ 1\\ -1 \end{bmatrix}.
$$
(5.23)
将此等式写成线性方程组的形式：
$$
\left\{ \begin{array}{ccccr} \alpha_1 & & +2\alpha_3 & = & 6,\\ \alpha_1 & -3\alpha_2 & + \alpha_3 & = & 5,\\ 4\alpha_1 & +2\alpha_2 & - \alpha_3 & = & -14.\\ \end{array} \right.
$$
(5.24)

所得方程组有唯一解 `α[1] = −2`, `α[2] = −1`, `α[3] = 4`。因此，`d = −2a − b + 4c`。 $\hfill \square$

## 5.3 欧几里得向量空间

在任意 *n* 维向量空间中，可以引入**标量积**（也称为**内积**或**点积**）——一种将两个向量 `a`, `b ∈ R^n` 与一个数 (`a ⋅ b`) 相关联的规则。标量积为多维向量 `R^n` 的空间排列提供了诸如正交性和共线性等类似概念。根据定义，向量 `a = (a[1], a[2], …, a[n])` 和 `b = (b[1], b[2], …, b[n])` 的标量积由以下公式计算：
$$
(\boldsymbol{a}\cdot\boldsymbol{b}) = a_1b_1+a_2b_2+\dots+a_nb_n.
$$
(5.25)

注意，借助求和符号，变量 (`a ⋅ b`) 可以紧凑地写为 $(\boldsymbol {a}\cdot \boldsymbol {b})=\sum \limits _{i=1}^n a_ib_i$。

让我们列举标量积的性质。

对于任意 `a`, `a[1]`, `a[2]`, `b ∈ R^n` 和 `α ∈ R`，以下等式成立：

1.  (`a ⋅ b`) = (`b ⋅ a`) (对称性);
2.  ((`a[1]` + `a[2]`) ⋅ `b`) = (`a[1]` ⋅ `b`) + (`a[2]` ⋅ `b`) (线性性);
3.  (`α a ⋅ b`) = `α`(`a ⋅ b`) (线性性);
4.  $(\boldsymbol {a}\cdot \boldsymbol {a})\geqslant 0$, 且 (`a ⋅ a`) = 0 ⇔ `a = 0` (非负性)。

### 注

对于向量 `a` 和 `b` 的标量积，也使用符号 (`a`, `b`), `a ⋅ b` 或 `ab`。

## 示例 5.6

设 `n = 4`，且在坐标表示下，向量形式为 `a = (10, −2, 1, 9)`, `b = (0, 3, 4, −2)` 和 `c = (−12, 2, −4, −5)`。那么，
$$
\boldsymbol{a}\cdot\boldsymbol{b} = 10\cdot 0+(-2)\cdot 3+1\cdot 4+9\cdot(-2)=-20,\\
\boldsymbol{a}\cdot\boldsymbol{c} = 10\cdot (-12)+(-2)\cdot 2+1\cdot (-4)+9\cdot(-5)=-173,\\
\boldsymbol{b}\cdot\boldsymbol{c} = 0\cdot (-12)+3\cdot 2+4\cdot (-4)+(-2)\cdot(-5)=0.
$$
$\hfill \square$

## 示例 5.7

证明如果对于所有 `t ∈ R^n`，条件 (`a ⋅ t`) = (`b ⋅ t`) 成立，那么向量 `a` 和 `b` 彼此相等。

**证明**
根据线性性质，将等式 (`a ⋅ t`) = (`b ⋅ t`) 表示为等价形式
$$
(\boldsymbol{a}\cdot\boldsymbol{t})=(\boldsymbol{b}\cdot\boldsymbol{t}) \Leftrightarrow ((\boldsymbol{a}-\boldsymbol{b})\cdot\boldsymbol{t})=0.
$$
(5.26)
将 `t = a − b` 代入所得等式。那么，根据非负性，我们有 (`a − b`) = `0` 或 `a = b`，这正是我们要证明的。 $\hfill \square$



**长度**，或**范数**，向量的值为 `$$\| \boldsymbol {a} \| = \sqrt {(\boldsymbol {a}\cdot \boldsymbol {a})}$$`。

注意以下关于范数的、易于证明的性质，它们对欧几里得空间中的任意向量 `***a***` 和 `***b***` 均成立：

1.  (1)

    `$$\| \boldsymbol {a} \|\geqslant 0$$`，且 `∥***a***∥ = 0 ⇔***a*** = 0`；

2.  (2)

    `∥*α* ***a***∥ = abs(*α*)∥***a***∥`，对于所有 `$$\alpha \in \mathbb {R}$$`；

3.  (3)

    `$$\| \boldsymbol {a}+\boldsymbol {b} \|\leqslant \| \boldsymbol {a} \|+\| \boldsymbol {b} \|$$`。

最后一个不等式被称为**三角不等式**或**闵可夫斯基** ^(³²) **不等式**。

例 5.8 对于空间 `$$\mathbb {R}⁵$$` 中的向量 `***a*** = (0, −1, −1, 3, 1)` 和 `***b*** = (5, −3, 0, −2, −1)`，我们有 `$$\displaystyle \begin{aligned} \| \boldsymbol{a} \|&=\sqrt{(\boldsymbol{a}\cdot\boldsymbol{a})}=\sqrt{0+(-1)²+(-1)²+3²+1²}=\sqrt{12};\\ \| \boldsymbol{b} \|&=\sqrt{(\boldsymbol{b}\cdot\boldsymbol{b})}=\sqrt{(-5)²+(-3)²+0²+(-2)²+(-1)²}=\sqrt{39}. \end{aligned} $$` `$$\hfill \square $$`

**正交**向量是指其标量积等于零的向量。通常，正交向量表示为 `***a*** ⊥***b***`。

一组向量，如果其中所有向量两两正交，则自然称为**正交**集。如果在此类集合中所有向量都具有单位范数，则该集合是**标准正交**集。

当然，在任意基中，向量可能不具备两两正交的性质，更不用说标准正交性了。证明存在一种可能性，可以从原始基构造一个新基，并且在新基中，所有向量都是两两正交的。这样的过程称为**格拉姆** ^(³³) **-施密特** ^(³⁴) **过程**（正交化）。

假设在具有范数的向量欧几里得空间中，给定一个基 `(***p*** [1], ***p*** [2], …, ***p*** [*n*])`。构造新的标准正交基的过程包括执行以下步骤。

根据以下公式依次计算向量 `***q*** [1], ***q*** [2], …, ***q*** [*n*]`：`$$\displaystyle \begin{aligned} \boldsymbol{t}_1&=\boldsymbol{p}_1, \quad \boldsymbol{q}_1=\dfrac{\boldsymbol{t}_1}{\|\boldsymbol{t}_1\|},\\ \boldsymbol{t}_2&=\boldsymbol{p}_2-(\boldsymbol{p}_2,\boldsymbol{q}_1)\boldsymbol{q}_1, \quad \boldsymbol{q}_2=\dfrac{\boldsymbol{t}_2}{\|\boldsymbol{t}_2\|},\\ \boldsymbol{t}_3&=\boldsymbol{p}_3-(\boldsymbol{p}_3,\boldsymbol{q}_1)\boldsymbol{q}_1-(\boldsymbol{p}_3,\boldsymbol{q}_2)\boldsymbol{q}_2, \quad \boldsymbol{q}_3=\dfrac{\boldsymbol{t}_3}{\|\boldsymbol{t}_3\|},\\ &\dots\\ \boldsymbol{t}_n&=\boldsymbol{p}_n-(\boldsymbol{p}_n,\boldsymbol{q}_1)\boldsymbol{q}_1-\dots-(\boldsymbol{p}_n,\boldsymbol{q}_{n-1})\boldsymbol{q}_{n-1}, \quad \boldsymbol{q}_n=\dfrac{\boldsymbol{t}_n}{\|\boldsymbol{t}_n\|}. \end{aligned} $$`

所得的基 `(***q*** [1], ***q*** [2], …, ***q*** [*n*])` 是标准正交的。

## 5.4 矩阵的特征值与特征向量

两个矩阵 `*A*` 和 `*A′*`，由关系式 `$$\displaystyle \begin{aligned} A'=P^{-1}AP,{} \end{aligned} $$` (5.27) 联系，其中 `*P*` 是某个可逆矩阵，则被称为**相似**的。在这种情况下，使用记号 `*A′*∼ *A*`。注意

从矩阵 `*A*` 到 `*A′*` 的转换称为**相似变换**。

例 5.9 矩阵 `$$\begin {bmatrix} 1 & -3\\-1 & 2\end {bmatrix}$$` 和 `$$\begin {bmatrix}-2 & 1\\-9 & 5\end {bmatrix}$$` 是相似的，因为以下等式成立：`$$\displaystyle \begin{aligned} \begin{bmatrix} -2 & 1\\ -9 & 5 \end{bmatrix}= \begin{bmatrix} 1 & -1\\ -2 & 1 \end{bmatrix}^{-1} \begin{bmatrix} 1 & -3\\ -1 & 2 \end{bmatrix} \begin{bmatrix} 1 & -1\\ -2 & 1 \end{bmatrix}.{} \end{aligned} $$` (5.28)

确实，`$$\begin {bmatrix} 1 & -1\\-2 & 1\end {bmatrix}^{-1}=\begin {bmatrix}-1 & -1\\-2 & -1\end {bmatrix}$$`，并且通过直接矩阵乘法可以轻松验证等式 (`5.28`)。`$$\hfill \square $$`

定理 5.4（关于矩阵相似性质）*相似性具有以下性质：*

1.  (1)

    *A *∼* A—自反性；*

2.  (2)

    *A *∼* B *⇒* B *∼* A—对称性；*

3.  (3)

    ((*A *∼* B*) ***且*** (*B *∼* C*)) ⇒ (*A *∼* C*)*—传递性。*

由矩阵相似性质定理可知，矩阵的相似性是一种等价关系 [1, 41, 53]。

两个相似矩阵的行列式相等。确实，由 (`5.27`) 的定义可知 `$$\displaystyle \begin{aligned} |A'| = |P^{-1}AP|= |P^{-1}|\,|A|\,|P| = |A|. \end{aligned} $$` (5.29)

注意，行列式相等并不意味着矩阵相似。

例 5.10

判断以下矩阵是否相似：`$$\begin {bmatrix} 0 & 1 \\ 1 & 0\end {bmatrix}$$` 和 `$$\begin {bmatrix} 1 & 0\\ 1 & 1\end {bmatrix}$$`。

这些矩阵的行列式分别等于 − 1 和 1。因此，这些矩阵不具备相似性。`$$\hfill \square $$`

如果以下等式成立，则数 `*λ*` 和非零向量 `***b***` 分别被称为矩阵 `*A*` 的**特征值**和**特征向量**：`$$\displaystyle \begin{aligned} A\boldsymbol{b} = \lambda\boldsymbol{b}.{} \end{aligned} $$` (5.30) 向量 `***b***` 被视为列向量。为了求出 `***b***` 和 `*λ*`，将方程 (`5.30`) 表示为以下形式：`$$\displaystyle \begin{aligned} (A-\lambda I)\boldsymbol{b} = 0, \end{aligned} $$` (5.31) 其中 `*I*` 是单位矩阵。我们得到了一个齐次线性方程组。为了使其有非零解，矩阵 `*A* − *λI*` 的行列式必须等于零是必要且充分的。因此，为了求出 `*λ*`，我们应该解方程 `$$\displaystyle \begin{aligned} |A-\lambda I| = 0 \end{aligned} $$` (5.32) 或者，用展开式表示 `![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ33_HTML.png](img/480021_1_En_5_Equ33_HTML.png)` (5.33)

这个方程被称为**特征方程**。



若我们展开该行列式，将得到一个关于变量 *λ* 的 *n* 次多项式：

![ $$\displaystyle \begin{aligned} p(\lambda)=(-\lambda)^n + h_1(-\lambda)^{n-1} +\dots + h_{n-1}(-\lambda) + h_n,{} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ34.png)

(5.34)

且以下性质成立：

*   系数 *h* [1] 等于矩阵 *A* 的迹：*h* [1] = tr *A* = *a* [11] + *a* [22] + ⋯ + *a* [*nn*]；

*   常数项 *h* [*n*] 与行列式一致：![ $$h_n=\det A$$ ](img/480021_1_En_5_Chapter_TeX_IEq47.png)。

多项式 (5.34) 也被称为**特征**多项式。

已知相似矩阵的特征多项式相同。

根据代数基本定理，特征方程 (5.30) 至多有 *n* 个解。对于每个解 *λ*，都关联一个特征向量 ***b***。

**注意**

尽管特征值可以为零，但根据定义，特征向量始终不同于零向量。

**例 5.11**

求矩阵

![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 &amp; 1 &amp; 3\\ 1 &amp; 5 &amp; 1\\ 3 &amp; 1 &amp; 1\\ \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ35.png)

(5.35)

的特征值和特征向量。

计算矩阵 *A* − *λI* 的行列式并令其为零：

![ $$\displaystyle \begin{aligned} |A-\lambda I|&amp;= \left| \begin{array}{ccc} 1-\lambda &amp; 1 &amp; 3\\ 1 &amp; 5-\lambda &amp; 1\\ 3 &amp; 1 &amp; 1-\lambda\\ \end{array} \right|\\ &amp;=(1-\lambda)\cdot [(5-\lambda)\cdot(1-\lambda)-1]-(1-\lambda)+3+3\cdot[1-3\cdot(5-\lambda)]\\ &amp;= (1-\lambda)\cdot(\lambda²-6\cdot\lambda+3)+9\cdot\lambda-39=-\lambda³+7\cdot\lambda²-36\\ &amp;=-(\lambda+2)\cdot(\lambda²-9\cdot\lambda+18)=0\. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equi.png)

解此方程，我们将得到三个根：*λ* [1] = −2，*λ* [2] = 6 和 *λ* [3] = 3。对于每个 *λ*，找出与之关联的特征向量。

1.  令 *λ* = −2。则，

    ![ $$\displaystyle \begin{aligned} A-\lambda_1 I= \begin{bmatrix} 3 &amp; 1 &amp; 3\\ 1 &amp; 7 &amp; 1\\ 3 &amp; 1 &amp; 3 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ36.png)

    (5.36)

    设 ***b*** = (*x*, *y*, *z*)，我们将得到方程组

    ![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 3x+y+3z &amp; = &amp; 0,\\ x+7y+z &amp; = &amp; 0,\\ 3x+y+3z &amp; = &amp; 0.\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ37.png)

    (5.37)

    写出对应于此方程组的矩阵：

    ![ $$\displaystyle \begin{aligned} \begin{bmatrix} 3 &amp; 1 &amp; 3\\ 1 &amp; 7 &amp; 1\\ 3 &amp; 1 &amp; 3\\ \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ38.png)

    (5.38)

    将此矩阵的第二行乘以 (−1) 后加到第三行：

    ![ $$\displaystyle \begin{aligned} \begin{bmatrix} 3 &amp; 1 &amp; 3\\ 1 &amp; 7 &amp; 1\\ 0 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ39.png)

    (5.39)

    去掉零行，并交换第二行和第一行的位置。于是，我们得到

    ![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 7 &amp; 1\\ 3 &amp; 1 &amp; 3 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ40.png)

    (5.40)

    将矩阵化为阶梯形；将第一行乘以 − 3 后加到第二行。我们得到

    ![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 7 &amp; 1\\ 0 &amp; -20 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ41.png)

    (5.41)

    转到方程并写出

    ![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{ccccc} x &amp; +7y &amp; +z &amp; = &amp; 0,\\ {} &amp; y &amp; {} &amp; = &amp; 0, \end{array} \right. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ42.png)

    (5.42)

    或 *x* + *z* = 0。

    选取 *z* 作为自由变量。则，假设 *z* = 1，那么 *x* = −1。

    因此，***b*** [1] = (−1, 0, 1)。

2.  对于 *λ* = 6，我们得到方程组：

    ![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} -5x+y+3z &amp; = &amp; 0,\\ x-y+z &amp; = &amp; 0,\\ 3x+y-5z &amp; = &amp; 0.\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ43.png)

    (5.43)

    为了求向量 ***b*** [2]，写出此方程组的矩阵及其变换过程：

    ![ $$\displaystyle \begin{aligned} \begin{bmatrix} -5 &amp; 1 &amp; 3\\ 1 &amp; -1 &amp; 1\\ 3 &amp; 1 &amp; -5 \end{bmatrix}\to \begin{bmatrix} 1 &amp; -1 &amp; 1\\ -5 &amp; 1 &amp; 3\\ 3 &amp; 1 &amp; -5 \end{bmatrix}\to \begin{bmatrix} 1 &amp; -1 &amp; 1\\ 0 &amp; -4 &amp; 8\\ 0 &amp; 4 &amp; -8 \end{bmatrix} \to \begin{bmatrix} 1 &amp; -1 &amp; 1\\ 0 &amp; 1 &amp; -2\\ \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equj.png)

    转到方程组：

    ![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x-y &amp; = &amp; -z,\\ y &amp; = &amp; 2z.\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ44.png)

    (5.44)

    假设 *z* = 1，我们求得 *y* = 2 且 *x* = 1。

    因此，***b*** [2] = (1, 2, 1)。

3.  对于 *λ* = 3，我们有方程组：

    ![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} -2x+y+3z &amp; = &amp; 0,\\ x+2y+z &amp; = &amp; 0,\\ 3x+y-2z &amp; = &amp; 0.\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ45.png)

    (5.45)

    为了求向量 ***b*** [3]，我们执行类似的等价变换：

    ![ $$\displaystyle \begin{aligned} \begin{bmatrix} -2 &amp; 1 &amp; 3\\ 1 &amp; 2 &amp; 1\\ 3 &amp; 1 &amp; -2 \end{bmatrix}\to \begin{bmatrix} 1 &amp; 2 &amp; 1\\ -2 &amp; 1 &amp; 3\\ 3 &amp; 1 &amp; -2 \end{bmatrix}\to \begin{bmatrix} 1 &amp; 2 &amp; 1\\ 0 &amp; 5 &amp; 5\\ 0 &amp; -5 &amp; -5 \end{bmatrix} \to \begin{bmatrix} 1 &amp; 2 &amp; 1\\ 0 &amp; 1 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equk.png)

    转到方程组：

    ![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x+2y &amp; = &amp; -z,\\ y &amp; = &amp; -z.\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ46.png)

    (5.46)

    假设 *z* = 1，我们求得 *y* = −1 且 *x* = 1。

    因此，矩阵 *A* 具有以下特征值及其对应的特征向量：

    ![ $$\displaystyle \begin{aligned} \lambda_1 &amp; {}=-2,\; \boldsymbol{b}_1=(-1, 0, 1), \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ47.png)

    (5.47)

    ![ $$\displaystyle \begin{aligned} \lambda_2 &amp; {}= 6,\; \boldsymbol{b}_2=( 1, 2, 1), \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ48.png)

    (5.48)

    ![ $$\displaystyle \begin{aligned} \lambda_3 &amp; {}= 3,\; \boldsymbol{b}_3=( 1,-1, 1). \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ49.png)

    (5.49)

    ![ $$\hfill \square $$ ](img/480021_1_En_5_Chapter_TeX_IEq48.png)

**注意**

在物理学中，特征方程有时被称为**久期方程**，因为此类方程出现在分析太阳系行星及其卫星在相当长时期内的运动时（这种运动被称为“久期”运动）[2]。

矩阵 *A* 的**零化多项式**是这样一个多项式 *p*(*x*)，其在该矩阵上的值等于零矩阵：*p*(*A*) = *O*。

**定理 5.5 (Cayley^(³⁵)–Hamilton^(³⁶) 定理)**




*对于任意方阵 A，其特征多项式是它的零化多项式。*

## 示例 5.12

让我们借助矩阵 `A = [[1, -10], [-6, 5]]` 的特征多项式来说明凯莱-哈密顿定理。

确实，`p(λ) = det|A - λI| = |[1-λ, -10], [-6, 5-λ]| = λ² - 6λ - 55`。

验证等式 `p(A) = O` 是否成立：
```
p(A) = [[1, -10], [-6, 5]]² - 6 * [[1, -10], [-6, 5]] - 55 * [[1, 0], [0, 1]]
     = [[61, -60], [-36, 85]] + [[-6, 60], [36, -30]] + [[-55, 0], [0, -55]]
     = [[0, 0], [0, 0]].
```

因此，`p(λ)` 是矩阵 `A` 的零化多项式。`\hfill \square`

回顾一下，相似矩阵 `A` 和 `B` 通过关系 `B = P^(-1) * A * P` 联系起来，其中 `P` 是某个非奇异矩阵。选择由 `A` 的特征向量（按任意顺序排列）作为列构成的矩阵 `P`，我们得到对角矩阵 `B`。这就是初始矩阵**对角化**过程的关键所在。

请注意，可对角化的充分条件是初始矩阵具有不同的特征值，且其数量应与矩阵的阶数一致。

## 复习题

1.  定义 *n* 维算术向量。
2.  列举向量的基本运算。
3.  什么是 *n* 维算术空间？
4.  如何构造向量组的线性组合？
5.  什么样的向量组被称为线性相关？
6.  定义向量空间的基。
7.  阐述任意向量组构成基的判据。
8.  解释如何在向量空间中引入向量的标量积。
9.  列举标量积的基本性质。
10. 如何求向量的范数？
11. 格拉姆-施密特正交化过程用于什么？
12. 哪两个矩阵被称为相似？
13. 列举矩阵相似的性质。
14. 定义矩阵的“特征向量”和“特征值”概念。
15. 已知矩阵元素，如何建立其特征方程？
16. 阐述凯莱-哈密顿定理。
17. 矩阵可对角化的充分条件是什么？

## 习题

1.  **5.1.** 判断向量 `p`、`q` 和 `r` 是否构成三维向量空间的一组基。如果是，请将向量 `x` 在此基下展开。
    ```
    (1) p = [2, 1, 0]^T, q = [1, 0, 1]^T, r = [4, 2, 1]^T, x = [3, 1, 3]^T. (5.50)
    (2) p = [5, 1, 0]^T, q = [2, -1, 3]^T, r = [1, 0, -1]^T, x = [13, 2, 7]^T. (5.51)
    (3) p = [4, 1, 1]^T, q = [2, 0, -3]^T, r = [-1, 2, 1]^T, x = [-9, 5, 5]^T. (5.52)
    ```

2.  **5.2.** 向量 `e[1]`、`e[2]`、`e[3]` 和 `e[4]` 由它们在某组基下的坐标给出。证明向量 `e[1]`、`e[2]`、`e[3]` 和 `e[4]` 本身构成一组基，并求向量 `x` 在此基下的坐标：
    ```
    e1 = [1, 2, -1, -2]^T, e2 = [2, 3, 0, -1]^T, e3 = [1, 2, 1, 4]^T, e4 = [1, 3, -1, 0]^T, x = [7, 14, -1, 2]^T. (5.53)
    ```

3.  **5.3.** 验证向量 `a = (1, 2, 3)`、`b = (-3, -2, 3)` 和 `c = (0, -2, -2)` 线性无关，从而构成一组基。这组基是正交的吗？是标准正交的吗？如果答案是否定的，请使用格拉姆-施密特正交化过程构造一组标准正交基。

4.  **5.4.** 验证向量 `a = (3, -1, 1, 2)`、`b = (-3, 1, 0, -2)`、`c = (0, -2, 2, -2)` 和 `d = (1, 4, 2, -7)` 构成 `R⁴` 中的一组基。这组基是正交的吗？是标准正交的吗？如果答案是否定的，请使用格拉姆-施密特正交化过程构造一组标准正交基。

5.  **5.5.** 证明集合 `{(i, 2-i, 5), (1, 2+i, -i), (1, i, -1)}` 是向量空间 `C³` 中的一组基。向量 `(1, 0, 0)`、`(1, 1, 0)` 和 `(1, 1, 1)` 在此基下的坐标是什么？

6.  **5.6.** 假设向量 `v[1] = [a[1], a[2]]^T` 和 `v[2] = [b[1], b[2]]^T` 线性无关。关于向量 `w[1] = [a[1], b[1]]^T` 和 `w[2] = [a[2], b[2]]^T` 的线性相关性或无关性，你能得出什么结论？

7.  **5.7.** 证明所有具有 `p` 行和 `q` 列的实元素矩阵的集合 `M = {M_pq}`，相对于矩阵加法和矩阵数乘运算，构成一个向量空间。

8.  **5.8.** 证明**柯西-布尼亚科夫斯基不等式**（也称为**柯西-施瓦茨不等式**）：
    对于任意向量 `x, y ∈ R^n`，以下关系成立：
    ```
    (x · y)² ≤ (x · x)(y · y), (5.54)
    ```
    当且仅当向量 `x` 和 `y` 相差一个标量因子，即成比例时，等式成立。

9.  **5.9.** 证明**勾股定理**：
    *如果向量* `x, y ∈ R^n` *正交，则等式*
    ```
    ||x + y||² = ||x||² + ||y||² (5.55)
    ```
    *成立。*




### 5.10. 检验恒等式的有效性
![ $$\displaystyle \begin{aligned} \|\boldsymbol{x}+\boldsymbol{y}\|{}²+\|\boldsymbol{x}-\boldsymbol{y}\|{}² \equiv 2(\|\boldsymbol{x}\|{}²+\|\boldsymbol{y}\|{}²){} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ56.png) (5.56)

对于`n`维向量空间`$\mathbb {R}^n$`中的任意元素，该恒等式是否成立？在空间`$\mathbb {R}²$`和`$\mathbb {R}³$`中，这个恒等式的几何意义是什么？

### 5.11.
已知等式`∥x∥ = 6`，`∥x + y∥ = 10`和`∥x − y∥ = 12`成立。变量`∥x∥`的值是多少？

### 5.12. 求线性无关向量的最大数量
1.  在平面上；
2.  在三维空间中；
3.  在`$\mathbb {R}^n$`中。

### 5.13. 检验向量组
![ $$\displaystyle \begin{aligned}{}[1,1,1,\dots,1]^T, [0,1,1,\dots,1]^T, [0,0,1,\dots,1]^T, \dots, [0,0,0,\dots,1]^T \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equm.png)

是否构成`$\mathbb {R}^n$`的一组基。

### 5.14. 向量组
![ $$\displaystyle \begin{aligned} \begin{array}{rcl} &amp;\displaystyle &amp;\displaystyle [1,1,1,\dots,1]^T,\quad [1,2,3,\dots,n]^T,\quad [1,2²,3²,\dots,n²]^T,\quad \dots,\\ &amp;\displaystyle &amp;\displaystyle \quad [1,2^{n-1},3^{n-1},\dots,n^{n-1}]^T \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ57.png)

是否是`$\mathbb {R}^n$`的一组基？

### 5.15.
证明矩阵`$\begin {bmatrix}0 &amp; 0\\a &amp; 0\end {bmatrix}$`和`$\begin {bmatrix}0 &amp; a\\0 &amp; 0\end {bmatrix},$$`（其中`$a\in \mathbb {R}$`）是相似的。

### 5.16. 判断矩阵`A`[1]和`A`[2]是否相似：
1.  `$$A_1=\begin {bmatrix}1 &amp; -1\\0 &amp; 0\end {bmatrix}$$`和`$$A_2=\begin {bmatrix}0 &amp; 0\\1 &amp; 1\end {bmatrix}$$`；
2.  `$$A_1=\begin {bmatrix}1 &amp; 0 &amp; 0\\0 &amp; 1 &amp; 0\\0 &amp; 0 &amp; 0\end {bmatrix}$$`和`$$A_2=\begin {bmatrix}1 &amp; 0 &amp; 1\\1 &amp; 0 &amp; 0\\0 &amp; 1 &amp; 0\end {bmatrix}$$`。

### 5.17.
相似矩阵的迹是否相等？

### 5.18. 求矩阵`A`的特征值和特征向量。
![ $$\displaystyle \begin{aligned} (1)\;\; A= \begin{bmatrix} 4 &amp; -5 &amp; 2\\ 5 &amp; -7 &amp; 3\\ 6 &amp; -9 &amp; 4\\ \end{bmatrix}; \;\; \mbox{(2) } A= \begin{bmatrix} 3 &amp; 1 &amp; 0\\ -4 &amp; -1 &amp; 0\\ 4 &amp; -8 &amp; -2\\ \end{bmatrix}; \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ58.png) (5.57)
![ $$\displaystyle \begin{aligned} (3)\;\; A= \begin{bmatrix} 2 &amp; -1 &amp; 2\\ 5 &amp; -3 &amp; 3\\ -1 &amp; 0 &amp; -2\\ \end{bmatrix};\;\; (4)\;\; A= \begin{bmatrix} 0 &amp; 1 &amp; 0\\ -4 &amp; 4 &amp; 0\\ -2 &amp; 1 &amp; 2\\ \end{bmatrix}; \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ59.png) (5.58)
![ $$\displaystyle \begin{aligned} \mbox{(5) } A= \begin{bmatrix} 1 &amp; -3 &amp; 3\\ -2 &amp; -6 &amp; 13\\ -1 &amp; -4 &amp; 8\\ \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ60.png) (5.59)

### 5.19. 将矩阵对角化，即化为对角形：
![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 4 &amp; 15 &amp; -3\\ 8 &amp; -3 &amp; 3\\ 0 &amp; -15 &amp; 7 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equn.png)

### 5.20. 将下列矩阵化为对角形：
1.  ![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 4 &amp; 1 &amp; 4\\ 6 &amp; 3 &amp; 6\\ -11 &amp; -5 &amp; -11 \end{bmatrix}; \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equo.png)
2.  ![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} -23 &amp; -16 &amp; -28\\ 58 &amp; 39 &amp; 64\\ -11 &amp; -7 &amp; -10 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equp.png)

### 5.21. 将依赖于实参数`a`的矩阵化为对角形：
![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} a &amp; -1 &amp; -1\\ -1 &amp; a &amp; 1\\ 1 &amp; 1 &amp; a \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equq.png)

### ∗5.22. 写出`n × n`阶矩阵`Ω`的特征方程：
![../images/480021_1_En_5_Chapter/480021_1_En_5_Equr_HTML.png](img/480021_1_En_5_Equr_HTML.png)

### ∗5.23.
利用凯莱-哈密顿定理，计算上一题中矩阵`Ω`的`n`次幂。

### ∗5.24. 求极限的值：
![ $$\displaystyle \begin{aligned} \lim_{n\to\infty} \begin{bmatrix} 1 &amp; \varphi/n \\ -\varphi/n &amp; 1 \end{bmatrix}^n. \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ61.png) (5.60)

### 5.25. 将复矩阵化为对角形：
![ $$\displaystyle \begin{aligned} Z= \begin{bmatrix} 1-2i &amp; 2i &amp; 2\\ 0 &amp; i &amp; 0\\ i &amp; -2 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equs.png)

### 5.26. 已知矩阵
![ $$\displaystyle \begin{aligned} Y= \begin{bmatrix} 910 &amp; 1013+57i &amp; -1013+57i\\ 57-899i &amp; 68-1070i &amp; 57+1013i\\ -57-899i &amp; 57-1013i &amp; 68+1070i \end{bmatrix} \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equt.png)

的三个特征值中有两个等于`11 + 57i`和`11 − 57i`。不求解特征方程，求第三个特征值。

### 5.27.
证明厄米算子的特征值是实数。

### ∗5.28.
证明酉矩阵的所有特征值都位于复平面上，且在以坐标原点为圆心的单位圆上。

### 5.29.
计算泡利矩阵`σ`[1]、`σ`[2]和`σ`[3]（见第 185 页）的特征值和特征向量。

## 答案与解答

### 5.3
*解答。*

写出由向量`a`、`b`和`c`的坐标组成的矩阵`A`：
![ $$\displaystyle \begin{aligned} A = \begin{bmatrix} 1 &amp; -3 &amp; 0\\ 2 &amp; -2 &amp; -2\\ 3 &amp; 3 &amp; -2 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equu.png)

由于`$\det A = 16\neq 0$`，因此这些向量线性无关并构成一组基。该基既不是正交的（因为例如`a · b = 2 ≠ 0`），也不是标准正交的（因为`$\|\boldsymbol {a}\|=\sqrt {14}\neq 1$`）。



为了构建一个标准正交基，应用格拉姆-施密特算法：
![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{t}_1&amp;\displaystyle =&amp;\displaystyle \boldsymbol{a}= \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix},\; \boldsymbol{q}_1=\dfrac{\boldsymbol{t}_1}{\|\boldsymbol{t}_1\|}=\dfrac{1}{\sqrt{14}}(1,2,3);\\ \boldsymbol{t}_2&amp;\displaystyle =&amp;\displaystyle \boldsymbol{b}-(\boldsymbol{b}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1\\ &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} -3\\ -2\\ 3 \end{bmatrix}-\dfrac{1}{\sqrt{14}}(1\cdot (-3)+2\cdot (-2)+3\cdot 3)\dfrac{1}{\sqrt{14}} \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix}= \dfrac{2}{7} \begin{bmatrix} -11\\ -8\\ 9 \end{bmatrix},\\ \boldsymbol{q}_2&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_2}{\|\boldsymbol{t}_2\|}= \dfrac{1}{\sqrt{266}} \begin{bmatrix} -11\\ -8\\ 9 \end{bmatrix};\\ \boldsymbol{t}_3&amp;\displaystyle =&amp;\displaystyle \boldsymbol{c}-(\boldsymbol{c}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1-(\boldsymbol{c}\cdot \boldsymbol{q}_2)\boldsymbol{q}_2\\ &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 0\\ -2\\ -2 \end{bmatrix}-\dfrac{1}{\sqrt{14}}(0\cdot 1 - 2\cdot 2 - 2\cdot 3)\dfrac{1}{\sqrt{14}} \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix}\\ &amp;\displaystyle &amp;\displaystyle -\dfrac{1}{\sqrt{266}}(0\cdot (-11)-2\cdot (-8)-2\cdot 9)\dfrac{1}{\sqrt{266}} \begin{bmatrix} -11\\ -8\\ 9 \end{bmatrix}= \dfrac{4}{19} \begin{bmatrix} 3\\ -3\\ 1 \end{bmatrix};\\ \boldsymbol{q}_3&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_3}{\| \boldsymbol{t}_3\|}=\dfrac{1}{\sqrt{19}} \begin{bmatrix} 3\\ -3\\ 1 \end{bmatrix}. \end{array} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ62.png)

因此，我们得到标准正交基：
![ $$\displaystyle \begin{aligned} \boldsymbol{q}_1=\frac{1}{\sqrt{14}} \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix},\quad \boldsymbol{q}_2=\dfrac{1}{\sqrt{266}} \begin{bmatrix} -11\\ -8\\ 9 \end{bmatrix},\quad \boldsymbol{q}_3=\dfrac{1}{\sqrt{19}} \begin{bmatrix} 3\\ -3\\ 1 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equv.png)

## 5.4

*解。*

写出由指定向量坐标组成的矩阵 `A`：
![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 3 &amp; -3 &amp; 0 &amp; 1 \\ -1 &amp; 1 &amp; -2 &amp; 4 \\ 1 &amp; 0 &amp; 2 &amp; 2 \\ 2 &amp; -2 &amp; -2 &amp; -7 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equw.png)

其行列式等于 ![ $$\det A = -72 \neq 0$$ ](img/480021_1_En_5_Chapter_TeX_IEq72.png)。

显然，`rk A` = 4；那么，根据基本子式定理，向量 `a` = (3, −1, 1, 2), `b` = (−3, 1, 0, −2), `c` = (0, −2, 2, −2) 和 `d` = (1, 4, 2, −7) 构成算术空间 ![ $$\mathbb {R}⁴$$ ](img/480021_1_En_5_Chapter_TeX_IEq73.png) 中的一个基。

这个基既不是正交的也不是标准正交的，因为，例如，(`a` ⋅ `b`) = −14 ≠ 0 且 (`a` ⋅ `a`) = 15 ≠ 1。

为了构建一个标准正交基 (`q` [1], `q` [2], `q` [3], `q` [4])，应用格拉姆-施密特算法：
![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{t}_1&amp;\displaystyle =&amp;\displaystyle \boldsymbol{a}=(3,-1,1,2),\quad \boldsymbol{q}_1=\dfrac{\boldsymbol{t}_1}{\|\boldsymbol{t}_1\|}=\dfrac{1}{\sqrt{15}}(3,-1,1,2); \\ \boldsymbol{t}_2&amp;\displaystyle =&amp;\displaystyle \boldsymbol{b}-(\boldsymbol{b}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1\\ &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 3\\ -1\\ 1\\ 2 \end{bmatrix} -\dfrac{1}{\sqrt{15}}((-3)\cdot 3+1\cdot (-1)+0\cdot 1-2\cdot 2) \dfrac{1}{\sqrt{15}} \begin{bmatrix} 3\\ -1\\ 1\\ 2 \end{bmatrix}= \dfrac{1}{15} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix},\\ \boldsymbol{q}_2&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_2}{\|\boldsymbol{t}_2\|}= \dfrac{1}{\sqrt{210}} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix}; \\ \boldsymbol{t}_3&amp;\displaystyle =&amp;\displaystyle \boldsymbol{c}-(\boldsymbol{c}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1-(\boldsymbol{c}\cdot \boldsymbol{q}_2)\boldsymbol{q}_2= \begin{bmatrix} 0\\ -2\\ 2\\ -2 \end{bmatrix}-0\cdot \boldsymbol{q}_1-\dfrac{1}{7} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix}= \dfrac{1}{7} \begin{bmatrix} 3\\ -15\\ 0\\ -12 \end{bmatrix}, \\ \boldsymbol{q}_3&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_3}{\|\boldsymbol{t}_3\|}= \dfrac{1}{\sqrt{42}} \begin{bmatrix} 1\\ -5\\ 0\\ 4 \end{bmatrix}; \\ \boldsymbol{t}_4&amp;\displaystyle =&amp;\displaystyle \boldsymbol{d}-(\boldsymbol{d}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1-(\boldsymbol{d}\cdot \boldsymbol{q}_2)\boldsymbol{q}_2-(\boldsymbol{d}\cdot \boldsymbol{q}_3)\boldsymbol{q}_3\\ &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 1\\ 4\\ 2\\ -7 \end{bmatrix} -\dfrac{3}{124} \begin{bmatrix} 1\\ -5\\ 0\\ -4 \end{bmatrix} -\dfrac{43}{210} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix} +\dfrac{13}{15} \begin{bmatrix} 3\\ -1\\ 1\\ 2 \end{bmatrix}= \begin{bmatrix} 4\\ 4\\ 0\\ -4 \end{bmatrix},\\ \boldsymbol{q}_4&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_4}{\|\boldsymbol{t}_4\|}= \dfrac{1}{\sqrt{3}} \begin{bmatrix} 1\\ 1\\ 0\\ -1 \end{bmatrix}. \end{array} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ63.png)

因此，列出标准正交基的向量：
![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{q}_1&amp;\displaystyle =&amp;\displaystyle \dfrac{1}{\sqrt{15}} \begin{bmatrix} 3\\ -1\\ 1\\ 2 \end{bmatrix},\quad \boldsymbol{q}_2= \dfrac{1}{\sqrt{210}} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix}, \\ \boldsymbol{q}_3&amp;\displaystyle =&amp;\displaystyle \dfrac{1}{\sqrt{42}} \begin{bmatrix} 1\\ -5\\ 0\\ -4 \end{bmatrix},\quad \boldsymbol{q}_4= \dfrac{1}{4\sqrt{3}} \begin{bmatrix} 4\\ 4\\ 0\\ -4 \end{bmatrix}. \end{array} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ64.png)

## 5.5

*解。*

构建指定向量坐标的矩阵 `A`：
![ $$\displaystyle \begin{aligned} A = \begin{bmatrix} i &amp; 1 &amp; 1 \\ 2-i &amp; 2+i &amp; i \\ 5 &amp; -i &amp;-1 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equx.png)

其行列式为 ![ $$\det A = -8-6i \neq 0$$ ](img/480021_1_En_5_Chapter_TeX_IEq74.png)，因此，该向量组构成空间 ![ $$\mathbb {C}³$$ ](img/480021_1_En_5_Chapter_TeX_IEq75.png) 中的一个基。

求向量 `a` = (1, 0, 0), `b` = (1, 1, 0) 和 `c` = (1, 1, 1) 在此基下的坐标。



基 (`e`[1], `e`[2], `e`[3]) 中的向量 `a` 的坐标 (`a`[1], `a`[2], `a`[3]) 满足以下方程组，其矩阵形式为：
![ $$\displaystyle \begin{aligned} \begin{bmatrix} i &amp; 1 &amp; 1\\ 2-i &amp; 2+i &amp; i\\ 5 &amp; -i &amp; -1 \end{bmatrix}\, \begin{bmatrix} a_1\\ a_2\\ a_3 \end{bmatrix} = \begin{bmatrix} 1\\ 0\\ 0 \end{bmatrix}. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equy.png)

为了求解所得的方程组，我们使用克拉默法则。根据该法则，对于 `i` ∈ {1, 2, 3}，等式 ![ $$a_i=\dfrac {\Delta _i}\Delta $$ ](img/480021_1_En_5_Chapter_TeX_IEq76.png) 成立。

![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \Delta&amp;\displaystyle =&amp;\displaystyle -8-6i,\\ \Delta _1&amp;\displaystyle = &amp;\displaystyle \begin{vmatrix} 1 &amp;\displaystyle 1 &amp;\displaystyle 1\\ 0 &amp;\displaystyle 2+i &amp;\displaystyle i\\ 0 &amp;\displaystyle -i &amp;\displaystyle -1 \end{vmatrix} = -3-i, \\ \Delta _2&amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 0 &amp;\displaystyle i\\ 5 &amp;\displaystyle 0 &amp;\displaystyle -1 \end{vmatrix} = 2+4i, \\ \Delta _3&amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle 0\\ 5 &amp;\displaystyle -i &amp;\displaystyle 0 \end{vmatrix} = -11-7i. \end{array} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ65.png)

因此，我们得到以下坐标：
![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{a}&amp;\displaystyle =&amp;\displaystyle (a_1,a_2,a_3), \mbox{where }a_1 = \dfrac{-3-i}{-8-6i} = \dfrac{1}{10}(3-i), a_2 = -\dfrac{1}{10}(4+2i) \text{ and} \\ a_3 &amp;\displaystyle =&amp;\displaystyle \dfrac{1}{10}(13-i). \end{array} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ66.png)

写出第二个向量 `b` 的坐标的方程组：
![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \begin{bmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle i\\ 5 &amp;\displaystyle -i &amp;\displaystyle -1 \end{bmatrix} \begin{bmatrix} b_1\\ b_2\\ b_3\end{bmatrix}&amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 1\\ 1\\ 0 \end{bmatrix} .\\ \Delta _1 &amp;\displaystyle = &amp;\displaystyle \begin{vmatrix} 1 &amp;\displaystyle 1 &amp;\displaystyle 1\\ 1 &amp;\displaystyle 2+i &amp;\displaystyle i\\ 0 &amp;\displaystyle -i &amp;\displaystyle -1 \end{vmatrix} = -2-2i, \\ \Delta _2 &amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 1 &amp;\displaystyle i\\ 5 &amp;\displaystyle 0 &amp;\displaystyle -1 \end{vmatrix} = -3+3i, \\ \Delta _3 &amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle 1\\ 5 &amp;\displaystyle -i &amp;\displaystyle 0 \end{vmatrix} = -7-7i. \end{array} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ67.png)

坐标的值为 ![ $$b_1 = \dfrac {1}{25}(7+i)$$ ](img/480021_1_En_5_Chapter_TeX_IEq77.png), ![ $$b_2 = \dfrac {1}{50}(3-21i)$$ ](img/480021_1_En_5_Chapter_TeX_IEq78.png) 和 ![ $$b_3 = \dfrac {1}{50}(49+7i)$$ ](img/480021_1_En_5_Chapter_TeX_IEq79.png)。

最后，向量 `c` 的坐标满足以下矩阵形式的方程组：
![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \begin{bmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle i\\ 5 &amp;\displaystyle -i &amp;\displaystyle -1 \end{bmatrix} \begin{bmatrix} a_1\\ a_2\\ a_3\end{bmatrix} &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 1\\ 1\\ 1 \end{bmatrix}. \\ \Delta _1 &amp;\displaystyle = &amp;\displaystyle \begin{vmatrix} 1 &amp;\displaystyle 1 &amp;\displaystyle 1\\ 1 &amp;\displaystyle 2+i &amp;\displaystyle i\\ 1 &amp;\displaystyle -i &amp;\displaystyle -1 \end{vmatrix} = -4-2i, \\ \Delta _2 &amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i&amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 1 &amp;\displaystyle i\\ 5 &amp;\displaystyle 1 &amp;\displaystyle -1 \end{vmatrix} = 2i, \\ \Delta _3 &amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle 1\\ 5 &amp;\displaystyle -i &amp;\displaystyle 1 \end{vmatrix} = -10-4i. \end{array} \end{aligned} $$ ](img/480021_1_En_5_Chapter_TeX_Equ68.png)

向量 `c` 的坐标等于 ![ $$c_1 = \dfrac {1}{25}(11-2i)$$ ](img/480021_1_En_5_Chapter_TeX_IEq80.png), ![ $$c_2 = -\dfrac {1}{25}( 3+4i)$$ ](img/480021_1_En_5_Chapter_TeX_IEq81.png) 和 ![ $$c_3 = \dfrac {1}{25}(26-7i)$$ ](img/480021_1_En_5_Chapter_TeX_IEq82.png)。

## 5.6

*解。*

判据，即向量组 `v`[1] 和 `v`[2] 线性无关的必要且充分条件是，由它们的坐标构成的行列式不等于零：
![ $$\displaystyle \begin{aligned} \begin{vmatrix} a_1 &amp; b_1 \\ a_2 &amp; b_2 \end{vmatrix}\neq 0\. \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equz.png)

众所周知，矩阵的转置不改变其行列式。因此，存在不等式
![ $$\displaystyle \begin{aligned} \begin{vmatrix} a_1 &amp; a_2 \\ b_1 &amp; b_2 \end{vmatrix}\neq 0, \end{aligned}$$ ](img/480021_1_En_5_Chapter_TeX_Equaa.png)

且向量 `w`[1] = [`a`[1], `b`[1]]^(`T`) 和 `w`[2] = [`a`[2], `b`[2]]^(`T`) 是线性无关的。

## 5.7

*证明。*

集合 ![ $$\mathcal {M}$$ ](img/480021_1_En_5_Chapter_TeX_IEq83.png) 中的每个矩阵都可以表示为一个长度为 `p` × `q` 的数值序列。事实上，为此，只需将矩阵元素逐行写入一个向量中，或者换句话说，写入一个大小为 `p` × `q` 的一维数组中。由于相同大小的向量构成一个算术空间，因此集合 ![ $$\mathcal {M} = \{M_{pq}\}$$ ](img/480021_1_En_5_Chapter_TeX_IEq84.png) 相对于矩阵加法和矩阵数乘运算也构成一个向量空间。

## 5.8

*证明。*

让我们引入向量 `z` = `x` − `λ` `y` 进行考虑，其中 `λ` 是某个实数。



根据标量积的第四个性质，$$(\boldsymbol {z},\boldsymbol {z})\geqslant 0$$，或
$$\displaystyle \begin{aligned} ((\boldsymbol{x}-\lambda \boldsymbol{y})\cdot (\boldsymbol{x}-\lambda \boldsymbol{y})) = (\boldsymbol{x}\cdot \boldsymbol{x})-2\lambda (\boldsymbol{x}\cdot \boldsymbol{y})+\lambda ²(\boldsymbol{y}\cdot \boldsymbol{y})\geqslant 0.{} \end{aligned}$$
(5.61)
此不等式应对任意$$\lambda \in \mathbb {R}$$成立。注意不等式(5.61)的左边是一个二次三项式。其非负性的充要条件是判别式非正：
$$\displaystyle \begin{aligned} (\boldsymbol{x}\cdot \boldsymbol{y})² - (\boldsymbol{x}\cdot \boldsymbol{x})(\boldsymbol{y}\cdot \boldsymbol{y})\leqslant 0\. \end{aligned}$$

容易看出，将项`(`**`x`**`⋅`**`x`**`)(`**`y`**`⋅`**`y`**`)`移到右边后，所得不等式与柯西-布尼亚科夫斯基不等式一致。

等号成立当且仅当**`z`**` ≡ 0`，即**`x`**和**`y`**成比例，仅相差一个标量因子。

## 5.9

*证明。*

由向量长度的定义和标量积的性质，可得等式
$$\displaystyle \begin{aligned} \|\boldsymbol{x}+\boldsymbol{y}\|{}² = ((\boldsymbol{x}+\boldsymbol{y})\cdot (\boldsymbol{x}+\boldsymbol{y})) = (\boldsymbol{x}\cdot \boldsymbol{x})+(\boldsymbol{x}\cdot \boldsymbol{y})+(\boldsymbol{y}\cdot \boldsymbol{x})+(\boldsymbol{y}\cdot \boldsymbol{y})= \|\boldsymbol{x}\|{}²+\|\boldsymbol{y}\|{}²\. \end{aligned}$$

因此，对于所有正交向量$$\boldsymbol {x},\boldsymbol {y}\in \mathbb {R}^n$$，勾股定理得证。

## 5.10

*解。*

变换恒等式左边的范数平方，我们得到
$$\displaystyle \begin{aligned} \|\boldsymbol{x}+\boldsymbol{y}\|{}² &amp;=((\boldsymbol{x}+\boldsymbol{y})\cdot (\boldsymbol{x}+\boldsymbol{y}))=\|\boldsymbol{x}\|{}²+2(\boldsymbol{x}\cdot \boldsymbol{y})+\|\boldsymbol{y}\|{}², \end{aligned}$$
(5.62)
$$\displaystyle \begin{aligned} \|\boldsymbol{x}-\boldsymbol{y}\|{}² &amp;=((\boldsymbol{x}-\boldsymbol{y})\cdot (\boldsymbol{x}-\boldsymbol{y}))=\|\boldsymbol{x}\|{}²-2(\boldsymbol{x}\cdot \boldsymbol{y})+\|\boldsymbol{y}\|{}²\. \end{aligned}$$
(5.63)

由这些关系可得等式(5.56)。此等式的几何意义在于，平行四边形对角线的平方和等于其边长的平方和。

## 5.11

*解。*

利用上一题的恒等式(5.56)表示变量`∥`**`y`**`∥`：

$$\displaystyle \begin{aligned} \|\boldsymbol{y}\|=\sqrt{(\|\boldsymbol{x}+\boldsymbol{y}\|{}²+\|\boldsymbol{x}-\boldsymbol{y}\|{}²)/2-\|\boldsymbol{x}\|{}²}. \end{aligned}$$

代入数值数据，我们得到$$\|\boldsymbol {y}\| = \sqrt {(100+144)/2-36}=\sqrt {86}$$。

## 5.12

*答案。*

1.  (1)
    线性无关向量的最大数量等于 2；
2.  (2)
    3；
3.  (3)
    `n`。

## 5.13

*解。*

所考虑向量组的矩阵具有下三角形式：![../images/480021_1_En_5_Chapter/480021_1_En_5_IEq89_HTML.gif](img/480021_1_En_5_IEq89_HTML.gif)

其行列式等于主对角线上元素的乘积。因此，这些向量线性无关，并构成向量空间$$\mathbb {R}^n$$的一组基。

## 5.14

*答案：* 是的。这很容易从范德蒙德行列式在此情况下不等于零看出（参见第 67 页的(2.​74)）。

## 5.15

*解。*

容易验证等式成立：
$$\displaystyle \begin{aligned} \begin{bmatrix} 0 &amp; a\\ 0 &amp; 0 \end{bmatrix} = P^{-1} \begin{bmatrix} 0 &amp; 0\\ a &amp; 0 \end{bmatrix} P, \end{aligned}$$

其中$$ P= \begin {bmatrix} 0 &amp; 1\\ 1 &amp; 0 \end {bmatrix} $$。因此，根据相似关系(5.27)的定义，问题陈述中提到的矩阵是相似的。

## 5.16

*答案：*

1.  (1)
    是的，$$ A_2= \begin {bmatrix} 0 &amp; 1\\ -1 &amp; 0 \end {bmatrix}^{-1} A_1 \begin {bmatrix} 0 &amp; 1\\ -1 &amp; 0 \end {bmatrix} $$；
2.  (2)
    不是，因为这些矩阵的行列式相等这一条件不满足。

## 5.17

*解。*

是的，如问题 1.​44 所示，对于任意矩阵`A`和可逆矩阵`P`，等式
$$\displaystyle \begin{aligned} \mathrm{tr}\,(P^{-1}AP)=\mathrm{tr}\,(AP^{-1}P)=\mathrm{tr}\,A \end{aligned}$$

成立。

## 5.18

*解。*

1.  (1)
    众所周知，矩阵`A`的特征向量是这样的向量**`u`**，其中`A`乘以**`u`**得到向量`λ` **`u`**，其中$$\lambda \in \mathbb {R}$$是特征值。

    写出形如`A` **`u`**` = λ` **`u`**的方程：
    $$\displaystyle \begin{aligned} \begin{bmatrix} 4 &amp; -5 &amp; 2\\ 5 &amp; -7 &amp; 3\\ 6 &amp; -9 &amp; 4 \end{bmatrix} \begin{bmatrix} u_1\\ u_2\\ u_3 \end{bmatrix}=\lambda \begin{bmatrix} u_1\\ u_2\\ u_3 \end{bmatrix}, \end{aligned}$$
    或用向量**`u`**的坐标表示：
    $$\displaystyle \begin{aligned} \begin{cases} 4u_1-5u_2+2u_3 = \lambda u_1,\\ 5u_1-7u_2+3u_3 = \lambda u_2,\\ 6u_1-9u_2+4u_3 = \lambda u_3, \end{cases} \end{aligned}$$
    $$\displaystyle \begin{aligned} \begin{cases} (4- \lambda )u_1-5u_2+2u_3 = 0,\\ 5u_1-(7+ \lambda )u_2+3u_3 = 0,\\ 6u_1-9u_2+(4- \lambda )u_3 = 0\. \end{cases}\end{aligned}$$
    注意，根据定义，特征向量不能为零：
    $$\displaystyle \begin{aligned} \begin{bmatrix} u_1\\ u_2\\ u_3\\ \end{bmatrix} \neq \begin{bmatrix} 0\\ 0\\ 0\\ \end{bmatrix}. \end{aligned}$$
    因此，这些方程线性相关，系统矩阵的行列式等于零：
    $$\displaystyle \begin{aligned} \begin{vmatrix} (4-\lambda ) &amp; 5u_2 &amp; 2u_3 \\ 5u_1 &amp; -(7+\lambda )u_2 &amp; 3u_3 \\ 6u_1 &amp; -9u_2 &amp; (4- \lambda )u_3 \end{vmatrix} = 0 .\end{aligned}$$

    计算行列式，我们得到特征方程：`λ² − λ³ = 0`。



特征值为 `λ[1,2] = 0` 和 `λ[3] = 1`，因此零是重数为二的特征值。

求相应的特征向量：

令 `λ = 0`。
```
\begin{cases} 4u_1-5u_2+2u_3 = 0,\\ 5u_1-7u_2+3u_3 = 0,\\ 6u_1-9u_2+4u_3 = 0. \end{cases}
```
解此方程组，我们得到
```
u_1=0, u_2 = 2u_1, u_3 = 3u_1, \mbox{ 或 } \begin{bmatrix} u_1\\ u_2\\ u_3 \end{bmatrix} = \begin{bmatrix} u_1\\ 2u_1\\ 3u_1 \end{bmatrix} , u_1\in \mathbb{R}.
```
特征向量为
```
\begin{bmatrix} 1\\ 2\\ 3\\ \end{bmatrix}
```

令 `λ = 1`。
```
\begin{cases} 3u_1-5u_2+2u_3 = 0,\\ 5u_1-8u_2+3u_3 = 0,\\ 6u_1-9u_2+3u_3 = 0. \end{cases}
```
解此方程组，我们得到

`u[1] = u[2]`，`0u[2] = 0u[2]`，`u[3] = u[2]` 或
```
\begin{bmatrix} u_1\\ u_2\\ u_3 \end{bmatrix} = \begin{bmatrix} u_2\\ u_2\\ u_2 \end{bmatrix}
```
，`u_2\in \mathbb{R}`。特征向量为 `[1, 1, 1]`。

2.  (2) 类比前一项的解，写出形式为 `A u = λ u` 的方程。然后，我们得到特征方程：
```
-(\lambda + 2)(\lambda - 1)² = 0.
```
特征值为 `λ[1] = -2` 和 `λ[2,3] = 1`。

让我们求特征向量。

对于 `λ = -2`，
```
\begin{cases} 5u_1 + u_2 = 0,\\ -4u_1 + u_2 = 0,\\ 4u_1 -8u_2 = 0, \end{cases}\\ u_1 = 0, u_2 = 0, u_3 \in \mathbb{R}.
```
特征向量为
```
\begin{bmatrix} 0\\ 0\\ 1\\ \end{bmatrix}
```

对于 `λ[2,3] = 1`，
```
\begin{cases} 2u_1 +u_2 = 0,\\ -4u_1-2u_2 = 0,\\ 4u_1-8u_2-3u_3 = 0, \end{cases} \\ u_2 = -2u_1, u_3 = \dfrac{20}{3}u_1,\\ \begin{bmatrix} u_1\\ u_2\\ u_3\\ \end{bmatrix} = \begin{bmatrix} u_1\\ -2u_1\\ \dfrac{20}{3}u_1 \end{bmatrix} , u_1\in \mathbb{R}.
```
特征向量为 `[3, -6, 20]`。

3.  (3)

特征方程：`-λ³ - 3λ² - 3λ - 1 = 0`。

特征值为三重根：`λ = -1`。
```
\begin{cases} 3u_1- u_2+2u_3 = 0,\\ 5u_1-2u_2+3u_3 = 0,\\ -u_1- u_3 = 0. \end{cases}
```
求非平凡解：`u[1] = -u[3]` 且 `u[2] = -u[3]`。

特征向量为
```
\begin{bmatrix} -1\\ -1\\ 1 \end{bmatrix}
```

4.  (4)

特征方程形式为：`-(λ - 2)³ = 0`。

特征值为 `λ = 2`。

求 `λ = 2` 的特征向量：
```
\begin{cases} -2u_1+ u_2 = 0,\\ -4u_1+2u_2 = 0,\\ -2u_1+ u_2 = 0, \end{cases}
```
则 `u = c[1][1/2, 1, 0]^(T) + c[2][0, 0, 1]^(T)`。

特征向量为：`[1, 2, 0]^(T)`，`[0, 0, 1]^(T)`。

5.  (5)

特征方程：`-λ³ + 3λ² - 3λ + 1 = 0`。

特征值 `λ = 1` 是三重根。
```
\begin{cases} -3u_2+ 3u_3 = 0,\\ -2u_1-7u_2+13u_3 = 0,\\ -u_1-4u_2+ 7u_3 = 0, \end{cases}
```
因此，`u[2] = u[3]` 且 `u[1] = 3u[3]`。
```
\begin{bmatrix} 3u_3\\ u_3\\ u_3 \end{bmatrix} , u_3\in \mathbb{R}.
```
特征向量为
```
\begin{bmatrix} 3\\ 1\\ 1 \end{bmatrix}
```

1.  5.19

    *解。*

构建特征方程：
```
\det \begin{bmatrix} 4-\lambda & 15 & -3\\ 8 & -3-\lambda & 3\\ 0 & -15 & 7-\lambda \end{bmatrix}=0.
```
求特征多项式，按第一列展开行列式：
```
p(\lambda ) = (4-\lambda )((-3-\lambda )(7-\lambda )+45)-8(15(7-\lambda )-45),\\ p(\lambda ) = \lambda ³-8\lambda ²-80\lambda +384.
```
求特征值：`λ[1] = 12`，`λ[2] = -8` 和 `λ[3] = 4`。

构建特征向量。

1.  (1)

    对于 `λ[1]`，
```
\begin{cases} -8x_1 +15x_2-3x_3=0,\\ 8x_1 -15x_2+3x_3=0,\\ -15x_2 - 5x_3 = 0 \end{cases} \Rightarrow \boldsymbol{a}_1 = c(3,1,-3).
```

2.  (2) 对于 `λ[2]`，
```
\begin{cases} 12x_1+15x_2- 3x_3 = 0,\\ 8x_1+ 5x_2+ 3x_3 = 0,\\ -15x_2+15x_3 = 0 \end{cases} \Rightarrow \boldsymbol{a}_2 = c(-1,1,1).
```

3.  (3) 对于 `λ[3]`，
```
\begin{cases} 15x_2-3x_3=0,\\ 8x_1-7x_2+3x_3=0,\\ -15x_2+3x_3=0 \end{cases} \Rightarrow \boldsymbol{a}_3 = c(-1,1,5).
```
写出变换矩阵及其逆矩阵：
```
P = \begin{bmatrix} 3 & -1 & -1\\ 1 & 1 & 1\\ -3 & 1 & 5 \end{bmatrix},\quad P^{-1}= \dfrac{1}{4} \begin{bmatrix} 1 & 1 & 0\\ -2 & 3 & -1\\ 1 & 0 & 1 \end{bmatrix}.
```
因此，对角化后的矩阵等于
```
B=P^{-1}AP= \begin{bmatrix} 12 & 0 & 0\\ 0 & -8 & 0\\ 0 & 0 & 4 \end{bmatrix}, \text{ 其中 } P= \begin{bmatrix} -3 & -1 & -1\\ -1 & 1 & 1\\ 3 & 1 & 5 \end{bmatrix}.
```

1.  5.20

    *解。*



(1) 特征方程的形式为：
$$
\displaystyle \begin{aligned} |A-\lambda{I}| = \begin{bmatrix} 4-\lambda & 1 & 4\\ 6 & 3-\lambda & 6\\ -11 & -5 & -11-\lambda \end{bmatrix} = 0\. \end{aligned}
$$
计算特征多项式：
$$
\displaystyle \begin{aligned} \begin{array}{rcl} p(\lambda ) &\displaystyle =&\displaystyle (4-\lambda )((3-\lambda )(-11-\lambda )+30)-(6(-11-\lambda )+30)\\ &\displaystyle &\displaystyle +4(-30-(3-\lambda )\cdot (-11)),\\ p(\lambda )&\displaystyle =&\displaystyle -\lambda ³-4\lambda ²-3\lambda . \end{array} \end{aligned}
$$

特征值为 $\lambda_1 = -3$, $\lambda_2 = -1$ 和 $\lambda_3 = 0$。

构造特征向量。

对于 $\lambda_1$，
$$
\displaystyle \begin{aligned} \begin{cases} 7x_1 + x_2 + 4x_3 = 0,\\ 6x_1 + 6x_2 + 6x_3 = 0,\\ -11x_1 - 5x_2 - 8x_3 = 0 \end{cases} \Rightarrow \boldsymbol{a}_1=c(1,1,-2) .\end{aligned}
$$
对于 $\lambda_2$，
$$
\displaystyle \begin{aligned} \begin{cases} 5x_1 + x_2 + 4x_3 = 0,\\ 6x_1 + 4x_2 + 6x_3 = 0,\\ -11x_1 - 5x_2 - 10x_3 = 0 \end{cases} \Rightarrow \boldsymbol{a}_2=c(5,3,-7) .\end{aligned}
$$

对于 $\lambda_3$，方程组为 $4x_1 + x_2 + 4x_3 = 0$, $6x_1 + 3x_2 + 6x_3 = 0$, $-11x_1 - 5x_2 - 11x_3 = 0$，解得 $\boldsymbol{a}_3 = c(-1, 0, 1)$。

变换矩阵为
$$
P = \begin {bmatrix} 1 & 5 & -1\\ 1 & 3 & 0\\ -2 & -7 & 1 \end {bmatrix}
$$
其逆矩阵为
$$
P^{-1} = \begin {bmatrix} -3 & -2 & -3\\ 1 & 1 & 1\\ 1 & 3 & 2 \end {bmatrix}
$$

对角化后的矩阵为：
$$
\displaystyle \begin{aligned} B=P^{-1}AP= \begin{bmatrix} -3 & 0 & 0\\ 0 & -1 & 0\\ 0 & 0 & 0 \end{bmatrix}, \text{ where } P= \begin{bmatrix} 1 & 5 & -1\\ 1 & 3 & 0\\ -2 & -7 & 1 \end{bmatrix}. \end{aligned}
$$

(2) 写出特征方程：
$$
\displaystyle \begin{aligned} \begin{array}{rcl} A-\lambda{I}&\displaystyle =&\displaystyle \begin{bmatrix} -23-\lambda &\displaystyle -16 &\displaystyle -28\\ 58 &\displaystyle 39-\lambda &\displaystyle 64\\ -11 &\displaystyle -7 &\displaystyle -10-\lambda \end{bmatrix}=0, \\ p(\lambda )&\displaystyle =&\displaystyle (-23-\lambda )((39-\lambda )(-10-\lambda )+64\cdot 7)+16(58(-10-\lambda )\\ &\displaystyle &\displaystyle +11\cdot 64)-28(-7\cdot 58+11(39-\lambda )),\\ p(\lambda )&\displaystyle =&\displaystyle -\lambda ³+6\lambda ²-11\lambda +6\. \end{array} \end{aligned}
$$

特征值为 $\lambda_1 = 3$, $\lambda_2 = 2$ 和 $\lambda_3 = 1$。

构造特征向量。

对于 $\lambda_1$，
$$
\displaystyle \begin{aligned} \begin{cases} -26x_1 - 16x_2 - 28x_3 = 0,\\ 58x_1 + 36x_2 + 64x_3 = 0,\\ -11x_1 - 7x_2 - 13x_3 = 0 \end{cases}\Rightarrow \boldsymbol{a}_1=c(2,-5,1) .\end{aligned}
$$
对于 $\lambda_2$，
$$
\displaystyle \begin{aligned} \begin{cases} -25x_1 - 16x_2 - 28x_3 = 0,\\ 58x_1 + 37x_2 + 64x_3 = 0,\\ -11x_1 - 7x_2 - 12x_3 = 0 \end{cases}\Rightarrow \boldsymbol{a}_2=c(4,-8,1) .\end{aligned}
$$
对于 $\lambda_3$，
$$
\displaystyle \begin{aligned} \begin{cases} -24x_1 - 16x_2 - 28x_3 = 0,\\ 58x_1 + 38x_2 + 64x_3 = 0,\\ -11x_1 - 7x_2 - 11x_3 = 0 \end{cases}\Rightarrow \boldsymbol{a}_3=c(5,-11,2) .\end{aligned}
$$

变换矩阵为
$$
P = \begin {bmatrix} 2 & 4 & 5\\ -5 & -8 & -11\\ 1 & 1 & 2 \end {bmatrix}
$$
其逆矩阵为
$$
P^{-1}= \begin {bmatrix} -5 & -3 & -4\\ -1 & -1 & -3\\ 3 & 2 & 4 \end {bmatrix}
$$

对角化后的矩阵为：
$$
\displaystyle \begin{aligned} B=P^{-1}AP= \begin{bmatrix} 3 & 0 & 0\\ 0 & 2 & 0\\ 0 & 0 & 1 \end{bmatrix}, \text{ where } P= \begin{bmatrix} 2 & 4 & 5\\ -5 & -8 & -11\\ 1 & 1 & 2 \end{bmatrix}. \end{aligned}
$$

### 5.21

*答案：*

特征多项式的形式为 $p(\lambda) = \lambda³ - 3a\lambda² + 3a²\lambda - \lambda + (a - a³)$；其根为 $\lambda_1 = a - 1$, $\lambda_2 = a$ 和 $\lambda_3 = a + 1$。

对角化后的矩阵为
$$
\displaystyle \begin{aligned} B=P^{-1}AP= \begin{bmatrix} a+1 & 0 & 0\\ 0 & a & 0\\ 0 & 0 & a-1 \end{bmatrix}, \text{ where } P= \begin{bmatrix} -1 & 1 & 0\\ 1 & -1 & -1\\ 0 & 1 & 1 \end{bmatrix}. \end{aligned}
$$

### 5.22

*解：*

写出特征方程的左侧 $\det(\Omega - \lambda I) = 0$，按第一列展开行列式：
![../images/480021_1_En_5_Chapter/480021_1_En_5_Equbh_HTML.png](img/480021_1_En_5_Equbh_HTML.png)

因此，矩阵 $\Omega$ 的特征方程形式为 $(-1)^n(\lambda^n - \omega) = 0$ 或 $(\lambda^n - \omega) = 0$。

### 5.23

*解：*

根据 Cayley-Hamilton 定理，将矩阵代入其特征方程会得到一个恒等式。如问题 **5.22** 所示，$\Omega$ 的特征方程形式为 $(\lambda^n - \omega) = 0$。因此，以下等式成立：
$$
\displaystyle \begin{aligned} \Omega ^n-\omega I = O,\text{ or }\Omega ^n=\omega I, \end{aligned}
$$
其中，$O$ 是 $n \times n$ 的零矩阵，$I$ 是同阶的单位矩阵。

### 5.24

*解：*

记 $A = \begin{bmatrix} 1 & \phi/n \\ -\phi/n & 1 \end{bmatrix}$。

该矩阵的特征值为 $\lambda_{1,2} = 1 \pm i\phi/n$；对应的特征向量为 $[1, i]^T$ 和 $[1, -i]^T$。



首先将矩阵化为对角形式 `A′`，然后计算 `A`^(`n`) 的幂：

$$
\displaystyle \begin{aligned} A'= \begin{bmatrix} 1 & 1 \\ i & -i \end{bmatrix}^{-1} \begin{bmatrix} 1 & \varphi /n \\ -\varphi /n & 1 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ i & -i \end{bmatrix}= \begin{bmatrix} 1+i\varphi /n & 0 \\ 0 & 1-i\varphi /n \end{bmatrix}, \end{aligned}
$$

因此，根据第 56 页关于特殊形式矩阵幂的定理，

$$
\displaystyle \begin{aligned} \begin{array}{rcl} A^n&\displaystyle =&\displaystyle \begin{bmatrix} 1 &\displaystyle 1 \\ i &\displaystyle -i \end{bmatrix} (A')^n \begin{bmatrix} 1 &\displaystyle 1 \\ i &\displaystyle -i \end{bmatrix}\\ &\displaystyle = &\displaystyle \begin{bmatrix} 1 &\displaystyle 1 \\ i &\displaystyle -i \end{bmatrix}^{-1} \begin{bmatrix} (1+i\varphi /n)^n &\displaystyle 0 \\ 0 &\displaystyle (1-i\varphi /n)^n \end{bmatrix} \begin{bmatrix} 1 &\displaystyle 1 \\ i &\displaystyle -i \end{bmatrix}^{-1}. \end{array} \end{aligned}
$$

经过简单计算，我们得到

$$
\displaystyle \begin{aligned} A^n= \dfrac{1}{2} \begin{bmatrix} (1+i\varphi/n)^n + (1-i\varphi/n)^n & i(-(1+i\varphi/n)^n + (1-i\varphi/n)^n) \\ i((1+i\varphi/n)^n - (1-i\varphi/n)^n) & (1+i\varphi/n)^n + (1-i\varphi/n)^n \end{bmatrix}. \end{aligned}
$$

利用数学分析中已知的关系式 [76]

$$
\displaystyle \begin{aligned} \lim _{n \to \infty }(1+t/n)^n = e^t, \end{aligned}
$$

该式对所有 $t\in \mathbb {C}$ 成立，进行极限运算：

$$
\displaystyle \begin{aligned} \lim _{n\to \infty } A^n = \dfrac{1}{2} \begin{bmatrix} e^{i\varphi/n} + e^{-i\varphi/n} & -i(e^{i\varphi/n}-e^{-i\varphi/n}) \\ -i(e^{-i\varphi/n}-e^{i\varphi/n}) & e^{i\varphi/n} + e^{-i\varphi/n} \end{bmatrix}. \end{aligned}
$$

利用欧拉公式 $\cos z+i\sin z=e^{iz}$ 表示虚数的指数，我们得到最终答案：

![../images/480021_1_En_5_Chapter/480021_1_En_5_Equbn_HTML.png](img/480021_1_En_5_Equbn_HTML.png)

1.  5.25

    *答案：*

    $$
    \displaystyle \begin{aligned} Z'=P^{-1}ZP= \begin{bmatrix} -2i & 0 & 0\\ 0 & i & 0\\ 0 & 0 & 1 \end{bmatrix}, \text{ 其中 } P= \begin{bmatrix} -2 & -2i & -i\\ 0 & 1-i & 0\\ 1 & 2 & 1 \end{bmatrix}. \end{aligned}
    $$

1.  5.26

    *解答。*

    众所周知，相同矩阵的迹相等（参见习题 **5.17**）。因此，矩阵的特征值之和等于该矩阵的迹：

    $$
    \displaystyle \begin{aligned} \mathrm{tr\,} Y=\lambda _1+\lambda _2+\lambda _3=\sum _{i=1}³ y_{ii} = 910+(68-1070i)+(68+1070i)=1046, \end{aligned}
    $$

    且第三个特征值等于

    $$
    \displaystyle \begin{aligned} \lambda _3=1046-(\lambda _1+\lambda _2)=1046-((11+57i)+(11-57i))=1024\. \end{aligned}
    $$

1.  5.27

    *证明。*

    设 `A` 是任意一个 `n` × `n` 的厄米矩阵，它具有特征向量 `b`，对应的特征值为 `λ` [0]。这意味着等式成立

    $$
    \displaystyle \begin{aligned} A\boldsymbol{b} = \lambda _0\boldsymbol{b}.{} \end{aligned}
    $$

    (5.64)

    考虑表达式 `b` ^(`H`) `A` `b`。它等于一个实数，因为根据第 181 页关于乘积厄米共轭的定理，

    $$
    \displaystyle \begin{aligned} (\boldsymbol{b}^HA\boldsymbol{b})^H = \boldsymbol{b}^HA^H(\boldsymbol{b}^H)^H=\boldsymbol{b}^HA\boldsymbol{b}.{} \end{aligned}
    $$

    (5.65)

    根据 (5.64)，等式成立

    $$
    \displaystyle \begin{aligned}\boldsymbol{b}^HA\boldsymbol{b} = \lambda _0\boldsymbol{b}^H\boldsymbol{b}=\lambda _0(|b_1|{}²+|b_2|{}²+\dots +|b_n|{}²),{} \end{aligned}
    $$

    (5.66)

    其中 `b` [1], `b` [2], …, `b` [`n`] 是向量 `b` 的分量。

    比较 (5.65) 和 (5.66)，我们得到 $\lambda _0\in \mathbb {R}$。

1.  5.28

    *证明。*

    设 `U` 是任意一个酉矩阵，它具有特征向量 `b`，对应的特征值为 `λ` [0]。这意味着等式成立

    $$
    \displaystyle \begin{aligned} U\boldsymbol{b} = \lambda _0\boldsymbol{b}.{} \end{aligned}
    $$

    (5.67)

    考虑表达式 (`U` `b`)^(`H`)(`U` `b`)。根据 (5.67)，该表达式可以表示为：

    $$
    \displaystyle \begin{aligned} (U\boldsymbol{b})^H(U\boldsymbol{b}) = (\lambda _0\boldsymbol{b})^H(\lambda _0\boldsymbol{b}) = (\lambda _0^*\boldsymbol{b}^H)(\lambda _0\boldsymbol{b}) = \lambda _0^*\lambda _0\boldsymbol{b}^H\boldsymbol{b} = |\lambda _0|{}²\boldsymbol{b}^H\boldsymbol{b}.{} \end{aligned}
    $$

    (5.68)

    注意，所使用的变换利用了厄米共轭运算的性质 (3)（参见第 181 页）。

    另一方面，依据第 181 页关于乘积厄米共轭的定理以及 `U` ^(`H`) `U` = `I` 的酉性，我们得到

    $$
    \displaystyle \begin{aligned} (U\boldsymbol{b})^H(U\boldsymbol{b}) = (\boldsymbol{b}^HU^H)(U\boldsymbol{b}) = \boldsymbol{b}^H(U^HU)\boldsymbol{b} = \boldsymbol{b}^H I \boldsymbol{b} = \boldsymbol{b}^H\boldsymbol{b}.{} \end{aligned}
    $$

    (5.69)

    比较 (5.68) 和 (5.69)，我们得出结论：|`λ` [0]|² = 1。

    因此，复数 `λ` [0] 位于复平面上，距离坐标原点的距离为 `ρ` = 1。所有这些点 `λ` [0] 的轨迹是以坐标原点为圆心的单位圆，这正是我们要证明的。

1.  5.29

    *答案：*

    对于 `σ` [1]，`λ` [1,2] = ±1，特征向量为 $\boldsymbol {b}_{1,2} = \dfrac {1}{\sqrt {2}} \begin {bmatrix} 1 \\ \pm 1 \end {bmatrix}$；

    对于 `σ` [2]，`λ` [1,2] = ±1，特征向量为 $\boldsymbol {b}_{1,2} = \dfrac {1}{\sqrt {2}} \begin {bmatrix} 1 \\ \pm i \end {bmatrix}$；

    对于 `σ` [3]，`λ` [1,2] = ±1，特征向量为 $\boldsymbol {b}_1 = \begin {bmatrix} 1 \\ 0 \end {bmatrix}$ 和 $\boldsymbol {b}_2 = \begin {bmatrix} 0 \\ 1 \end {bmatrix}$。




# 6. 三维空间中的向量

谢尔盖·库尔加林^(1) 和谢尔盖·博尔祖诺夫^(1) (1) 数字技术系，沃罗涅日国立大学，沃罗涅日，俄罗斯

**几何向量** 是一个有向线段 ![ $$\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq8.png)，起点为点 *A*，终点为点 *B*。为简洁起见，此后定义中的“几何”一词将被省略。

**零向量** 或 **空向量** 是起点和终点重合的向量。

线段 *AB* 的长度称为向量 ![ $$\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq9.png) 的模或 **大小**，记作 ![ $$|\overrightarrow {AB}|$$ ](img/480021_1_En_6_Chapter_TeX_IEq10.png)。

位于平行线上的向量称为 **共线向量**。

**单位向量** 是模等于一的向量。

如果满足以下条件，则向量 ***b*** 是数 *α* 与向量 ***a*** 的乘积：

1.  (1)

    |***b***| = abs(*α*)|***a***|;

2.  (2)

    如果 *α* > 0，则向量 ***a*** 和 ***b*** 的方向相同；如果 *α* < 0，则这两个向量方向相反。

根据定义，零与 ***a*** 的乘积等于零向量。

两个向量 ![ $$\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq11.png) 和 ![ $$\overrightarrow {CD}$$ ](img/480021_1_En_6_Chapter_TeX_IEq12.png) 被认为是 **相等的**，如果它们共线，具有相同的模，并且方向相同。

向量 ![ $$\displaystyle \begin{aligned} \boldsymbol{\varepsilon} = \dfrac{\overrightarrow{AB}}{|\overrightarrow{AB}|} \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ1.png) (6.1) 称为向量 ![ $$\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq13.png) 的 **归一化向量**。它是一个单位向量，其方向与向量 ![ $$\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq14.png) 的方向相同。
在确定向量的 **和** 时，应使用平行四边形法则（见图 6.1）。
![../images/480021_1_En_6_Chapter/480021_1_En_6_Fig1_HTML.png](img/480021_1_En_6_Fig1_HTML.png)

图 6.1

根据平行四边形法则，将向量 ***c*** 确定为向量 ***a*** 和 ***b*** 的和

设空间中给定直线 *L* 和点 *A*。通过点 *A* 作平面 *π*，使其与直线 *L* 正交。平面 *π* 与直线 *L* 的交点称为点 *A* 在直线 *L* 上的 **投影**。

考虑空间中的向量 ![ $$\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq15.png) 和直线 *L*。设 *A′* 和 *B′* 分别是点 *A* 和 *B* 在直线 *L* 上的投影。那么，向量 ![ $$\overrightarrow {A'B'}$$ ](img/480021_1_En_6_Chapter_TeX_IEq16.png) 称为向量 ![ $$\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq17.png) 在直线 *L* 上的 **投影向量**，记作 ![ $$\mathrm {Pr}_L\,\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq18.png)。

向量 ![ $$\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq19.png) 在直线 *L* 上的 **数值投影** 等于模 ![ $$|\overrightarrow {AB}|$$ ](img/480021_1_En_6_Chapter_TeX_IEq20.png) 乘以向量 ![ $$\overrightarrow {AB}$$ ](img/480021_1_En_6_Chapter_TeX_IEq21.png) 与直线 *L* 之间夹角 *α* 的余弦，即 ![ $$\mathrm {Pr}_L\,\overrightarrow {AB}=|\overrightarrow {AB}|\cos \alpha $$ ](img/480021_1_En_6_Chapter_TeX_IEq22.png)。

向量的数值投影具有以下性质：
![ $$\displaystyle \begin{aligned} \mathrm{Pr}_L\,(\boldsymbol{a} + \boldsymbol{b})=\mathrm{Pr}_L\,\boldsymbol{a} + \mathrm{Pr}_L\,\boldsymbol{b}, \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ2.png) (6.2)
![../images/480021_1_En_6_Chapter/480021_1_En_6_Equ3_HTML.png](img/480021_1_En_6_Equ3_HTML.png) (6.3)

## 6.1 笛卡尔坐标系

笛卡尔^(⁴¹) 坐标系是一个由参考点 *O*、相互垂直且交于点 *O* 的轴 *Ox*、*Oy*、*Oz* 以及一个单位长度标尺组成的系统。

设 *A* 为空间中的任意一点。向量 ![ $$\overrightarrow {OA}$$ ](img/480021_1_En_6_Chapter_TeX_IEq23.png) 称为点 *A* 的 **位置向量**。向量 ![ $$\overrightarrow {OA}$$ ](img/480021_1_En_6_Chapter_TeX_IEq24.png) 在轴 *Ox* 上的数值投影记作 *x*，称为 **横坐标**；在轴 *Oy* 上的数值投影记作 *y*，称为 **纵坐标**；在轴 *Oz* 上的数值投影记作 *z*，称为点 *A* 的 **竖坐标** [19, 23]。

相等向量的相应坐标相同。

实数 *x*、*y*、*z* 是点 *A* 和位置向量 ![ $$\overrightarrow {OA}$$ ](img/480021_1_En_6_Chapter_TeX_IEq25.png) 的坐标，可以写成 *A*(*x*, *y*, *z*) 和 ![ $$\overrightarrow {OA}=(x,y,z)$$ ](img/480021_1_En_6_Chapter_TeX_IEq26.png)。

笛卡尔坐标系的 **归一化向量（基向量）** 是单位向量 ***i***、***j***、***k***（见图 6.2）。在坐标表示中，它们的形式如下：***i*** = (1, 0, 0)，***j*** = (0, 1, 0)，***k*** = (0, 0, 1)。
![../images/480021_1_En_6_Chapter/480021_1_En_6_Fig2_HTML.png](img/480021_1_En_6_Fig2_HTML.png)

图 6.2

笛卡尔坐标系




任意向量 $\overrightarrow {AB}=(x,y,z)$ 可以表示为笛卡尔坐标系的**基展开**形式：
$$\displaystyle \begin{aligned} \overrightarrow{AB} = x\boldsymbol{i} + y\boldsymbol{j} + z\boldsymbol{k}. \end{aligned} $$ (6.4)

向量的线性运算，即向量加法和向量与数的乘法，被称为按分量或按坐标进行。这意味着如果 $\boldsymbol{a} = (a_x, a_y, a_z)$，$\boldsymbol{b} = (b_x, b_y, b_z)$ 且 $c\in \mathbb {R}$，那么
$$\displaystyle \begin{aligned} \boldsymbol{a}+\boldsymbol{b}=(a_x+b_x,a_y+b_y,a_z+b_z),\quad c\boldsymbol{a}=(ca_x,ca_y,ca_z). \end{aligned} $$ (6.5)

借助坐标系的单位向量，所得等式可以写成
$$\displaystyle \begin{aligned} \boldsymbol{a}+\boldsymbol{b}=(a_x+b_x)\boldsymbol{i}+(a_y+b_y)\boldsymbol{j}+(a_z+b_z)\boldsymbol{k},\quad c\boldsymbol{a}=ca_x\boldsymbol{i}+ca_y\boldsymbol{j}+ca_z\boldsymbol{k}. \end{aligned} $$ (6.6)

让我们通过以下示例来说明所引入定义的使用。

**示例 6.1**
对于向量 $\boldsymbol{v}_1 = (-2, -1, 7)$，$\boldsymbol{v}_2 = (0, 4, -6)$ 和标量 $t = 3$，我们有
$$\displaystyle \begin{aligned} \boldsymbol{v}_1+\boldsymbol{v}_2 & =(-2+0,-1+4,7+(-6))=(-2,3,1)=-2\boldsymbol{i}+3\boldsymbol{j}+\boldsymbol{k},\\ t\boldsymbol{v}_1 & = (3\cdot(-2),3\cdot(-1),3\cdot 7)=(-6,-3,21)=-6\boldsymbol{i}-3\boldsymbol{j}+21\boldsymbol{k}. \end{aligned} $$ □

## 6.2 向量的数量积

回顾（见第 223 页）两个向量 $\boldsymbol{a} = (x_a, y_a, z_a)$ 和 $\boldsymbol{b} = (x_b, y_b, z_b)$ 的数量积记为 $\boldsymbol{a} \cdot \boldsymbol{b}$，并通过它们的坐标确定如下：
$$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = x_a x_b + y_a y_b + z_a z_b.{} \end{aligned} $$ (6.7)

容易验证，对于基向量的数量积，以下等式成立：
$$\displaystyle \begin{aligned} \boldsymbol{i} \cdot \boldsymbol{j} = \boldsymbol{i} \cdot \boldsymbol{k} = \boldsymbol{j} \cdot \boldsymbol{k} = 0\quad \text{且}\quad \boldsymbol{i} \cdot \boldsymbol{i} = \boldsymbol{j} \cdot \boldsymbol{j} = \boldsymbol{k} \cdot \boldsymbol{k} = 1. \end{aligned} $$ (6.8)

**定理 6.1**
*两个向量 $\boldsymbol{a}$ 和 $\boldsymbol{b}$ 的数量积等于这两个向量的模的乘积乘以它们之间夹角 $\alpha$ 的余弦。*

向量在直线上的投影与向量数量积的概念密切相关。事实上，由于向量 $\boldsymbol{a}$ 在包含向量 $\boldsymbol{b}$ 的直线上的投影等于 $\mathrm {Pr}_{\boldsymbol {b}}\,\boldsymbol {a} = |\boldsymbol {a}|\cos \alpha$，另一方面，$\mathrm {Pr}_{\boldsymbol {a}}\,\boldsymbol {b}=|\boldsymbol {b}| \cos \alpha$，那么我们可以写成
$$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = |\boldsymbol{a}| |\boldsymbol{b}| \cos \alpha = |\boldsymbol{a}|\,\mathrm{Pr}_{\boldsymbol{a}}\,\boldsymbol{b} = |\boldsymbol{b}|\,\mathrm{Pr}_{\boldsymbol{b}}\,\boldsymbol{a}.{} \end{aligned} $$ (6.9)

如果 $\boldsymbol{a} \cdot \boldsymbol{b} = 0$，但 $\boldsymbol{a} \neq \boldsymbol{0}$ 且 $\boldsymbol{b} \neq \boldsymbol{0}$，那么这样的向量被称为**正交**的，因为它们之间的夹角等于 $\pi/2$。回顾（见第 224 页），符号 $\boldsymbol{a} \perp \boldsymbol{b}$ 用于表示向量的正交性。

**示例 6.2**
计算向量 $\boldsymbol{a} = (3, 2, 1)$ 和 $\boldsymbol{b} = (0, 2, 1)$ 的数量积。

**解**
$$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = 3\cdot 0 + 2\cdot 2 + 1 \cdot 1 = 5. \end{aligned} $$ (6.10) □

向量 $\boldsymbol{a} = (x_a, y_a, z_a)$ 的长度 $|\boldsymbol{a}|$ 由以下公式计算：
$$\displaystyle \begin{aligned} |\boldsymbol{a}| = \sqrt {x_a²+y_a² + z_a²}. \end{aligned} $$ (6.11)

**示例 6.3**
求向量 $\boldsymbol{a} = (5, -3, -1)$ 的长度。

**解**
长度 $|\boldsymbol{a}|$ 等于 $\sqrt {5²+(-3)²+(-1)²}=\sqrt {25+9+1}=\sqrt {35}$。 □

点 $A(x_a, y_a, z_a)$ 和 $B(x_b, y_b, z_b)$ 之间的**距离**由以下公式计算：
$$\displaystyle \begin{aligned} AB=\sqrt{(x_a-x_b)²+(y_a-y_b)²+(z_a-z_b)²}. \end{aligned} $$ (6.12)

**示例 6.4**
求点 $A(5, 3, 2)$ 和 $B(0, 3, 2)$ 之间的距离。

**解**
$$\displaystyle \begin{aligned} AB=\sqrt{(5-0)²+(3-3)²+(2-2)²}=5. \end{aligned} $$ (6.13) □

求三维向量空间中两个任意向量之间的夹角。

设向量 $\boldsymbol{a} = (x_a, y_a, z_a)$ 和 $\boldsymbol{b} = (x_b, y_b, z_b)$ 已知。用两种方式表示数量积 $\boldsymbol{a} \cdot \boldsymbol{b}$，即使用公式 (6.7) 和 (6.9)：
$$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = x_a x_b + y_a y_b + z_a z_b, \end{aligned} $$ (6.14)
$$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = |\boldsymbol{a}| |\boldsymbol{b}| \cos \alpha. \end{aligned} $$ (6.15)

因此，我们可以得出结论，夹角 $\alpha$ 的余弦等于
$$\displaystyle \begin{aligned} \cos \alpha=\dfrac{x_a x_b+y_a y_b+z_a z_b}{\sqrt{x_a²+y_a²+z_a²} \sqrt{x_b²+y_b²+z_b²}}.{} \end{aligned} $$ (6.16)

显然
$$\displaystyle \begin{aligned} \alpha=\arccos\Big(\dfrac{x_a x_b+y_a y_b+z_a z_b}{\sqrt{x_a²+y_a²+z_a²}\sqrt{x_b²+y_b²+z_b²}}\Big).{} \end{aligned} $$ (6.17)

**示例 6.5**
求向量 $\boldsymbol{a} = (1, 2, 3)$ 和 $\boldsymbol{b} = (0, 2, 1)$ 之间的夹角。

**解**
使用公式 (6.17)，我们得到
$$\displaystyle \begin{aligned} \alpha =\arccos\Big(\dfrac{1\cdot 0 + 2\cdot 2 + 3\cdot 1}{\sqrt {1+4+9}\cdot \sqrt {0+4+1}}\Big) = \arccos\dfrac {7}{\sqrt{70}}. \end{aligned} $$ (6.18) □

**示例 6.6**
给定两个向量：$\boldsymbol{a} = (5, 4, 1)$ 和 $\boldsymbol{b} = (2, -2, -2)$。这些向量是共线还是相互正交？



解：若向量共线，则存在实数 `λ` 使得条件 `a = λ b` 成立。因此，有：
![ $$\displaystyle \begin{aligned} \dfrac{x_a}{x_b}=\dfrac{y_a}{y_b}=\dfrac{z_a}{z_b}. \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ19.png)
(6.19)
但由于存在两个不等式 ![ $$\dfrac {5}{2} \ne \dfrac {4}{-2} \ne \dfrac {1}{-2}$$ ](img/480021_1_En_6_Chapter_TeX_IEq32.png)，因此向量 `a` 和 `b` 不共线。
为了检验向量的相互正交性，计算标量积 `a ⋅ b`：
![ $$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = 5\cdot 2 - 4\cdot 2 - 1\cdot 2 = 0\. \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ20.png)
(6.20)
于是，向量 `a` 和 `b` 相互正交。 □

## 6.3 向量的向量积

两个在笛卡尔坐标系中表示为 `a = (x_a, y_a, z_a)` 和 `b = (x_b, y_b, z_b)` 的向量的**向量积**，或称**叉积**，是一个记为 `a × b` 或 `[a, b]` 的向量，其按以下规则确定：
![ $$\displaystyle \begin{aligned} \boldsymbol{a}\times \boldsymbol{b}= \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k}\\ x_a &amp; y_a &amp; z_a\\ x_b &amp; y_b &amp; z_b \end{vmatrix}= (y_a\cdot z_b - z_a\cdot y_b)\boldsymbol{i}+ (z_a\cdot x_b - x_a\cdot z_b)\boldsymbol{j}+ (x_a\cdot y_b - x_b\cdot y_a)\boldsymbol{k}. \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ21.png)
(6.21)

### 6.3.1 向量积的性质

对于三维向量空间 `ℝ³` 中的任意向量，以下性质成立。

**性质 1**
![ $$\displaystyle \begin{aligned} |\boldsymbol{a} \times \boldsymbol{b}|=|\boldsymbol{a}| |\boldsymbol{b}| \sin\alpha, \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ22.png)
(6.22)
其中 `α` 是 `a` 和 `b` 之间的夹角。

**证明**
证明等式成立：
![ $$\displaystyle \begin{aligned} |\boldsymbol{a} \times \boldsymbol{b}|{}²= |\boldsymbol{a}|{}²|\boldsymbol{b}|{}² \sin² \alpha.{} \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ23.png)
(6.23)
用初始向量的坐标表示 `|a × b|²`：
![ $$\displaystyle \begin{aligned} \begin{array}{rcl} |\boldsymbol{a} \times \boldsymbol{b}|{}²&amp;\displaystyle =&amp;\displaystyle (y_a z_b - z_a y_b)²+(z_a x_b - x_a z_b)²+(x_a y_b - x_b y_a)²= y_a² z_b²\\ &amp;\displaystyle &amp;\displaystyle +z_a² y_b² + z_a² x_b² + x_a² z_b² + x_a² y_b² + x_b² y_a² - 2y_a z_b z_a y_b \\ &amp;\displaystyle &amp;\displaystyle - 2z_a x_b x_a z_b - 2x_a y_b x_b y_a. \end{array} \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ24.png)
另一方面，等式 (6.23) 的右边可以表示为：
![ $$\displaystyle \begin{aligned} \begin{array}{rcl} |\boldsymbol{a}|{}² |\boldsymbol{b}|{}² \sin² \alpha &amp;\displaystyle =&amp;\displaystyle |\boldsymbol{a}|{}² |\boldsymbol{b}|{}² (1-\cos² \alpha) = (x_a²+y_a²+z_a²)(x_b²+y_b²+z_b²)\\ &amp;\displaystyle &amp;\displaystyle -(x_ax_b + y_ay_b+z_az_b)² = x_a²x_b² + x_a²y_b² + x_a²z_b² + y_a²x_b² + y_a²y_b²\\ &amp;\displaystyle &amp;\displaystyle + y_a²z_b² + z_a²x_b²\\ &amp;\displaystyle &amp;\displaystyle + z_a²y_b² + z_a²z_b²-x_a²x_b²-y_a²y_b²-z_a²z_b²-2x_ax_by_ay_b\\ &amp;\displaystyle &amp;\displaystyle -2x_ax_b z_az_b-2y_ay_bz_az_b \\ &amp;\displaystyle =&amp;\displaystyle y_a²z_b² + z_a²y_b² + z_a²x_b² + x_a²z_b² + x_a²y_b² + x_b²y_a² - 2y_az_bz_ay_b \\ &amp;\displaystyle &amp;\displaystyle - 2z_ax_bx_az_b - 2x_ay_bx_by_a. \end{array} \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ25.png)
(6.24)

由关系式 `|a × b|² = |a|² |b|² sin² α`，我们最终得出结论 `|a × b| = |a| |b| sin α`。

因此，有：若 `a` 和 `b` 共线，则 `a × b = 0`（因为 `sin 0 = 0` 且 `sin π = 0`）。

**性质 2**
若向量 `a` 和 `b` 不共线，则向量 `c = a × b` 与向量 `a` 和 `b` 都正交。

**证明**
按坐标展开向量的标量积：
![ $$\displaystyle \begin{aligned} (\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{a}=y_az_bx_a-z_ay_bx_a-x_az_by_a+z_ax_by_a+x_ay_bz_a-y_ax_bz_a=0.{} \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ26.png)
(6.25)
类似于公式 (6.25)，我们得到 `(a × b) ⋅ b = 0`。

因此，向量 `c` 与向量 `a` 和向量 `b` 都正交。

**性质 3**
![ $$\displaystyle \begin{aligned} \boldsymbol{a} \times \boldsymbol{b} = - \boldsymbol{b} \times \boldsymbol{a}. \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ27.png)
(6.26)

**性质 4**
![ $$\displaystyle \begin{aligned} &amp;\boldsymbol{a} \times (\boldsymbol{b} + \boldsymbol{c}) = \boldsymbol{a} \times \boldsymbol{b}+ \boldsymbol{a} \times \boldsymbol{c}, \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ28.png)
(6.27)
![ $$\displaystyle \begin{aligned} &amp;(\boldsymbol{a} + \boldsymbol{b}) \times \boldsymbol{c} = \boldsymbol{a} \times \boldsymbol{c} + \boldsymbol{b} \times \boldsymbol{c}. \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ29.png)
(6.28)

**例 6.7**
已知向量 `a = (3, −1, −2)` 和 `b = (1, 2, −1)`。求向量 `(2a − b) × (2a + b)` 的坐标。

**解**
确定新向量的坐标：`2a − b = (5, −4, −3)` 和 `2a + b = (7, 0, −5)`。那么，所求向量等于
![ $$\displaystyle \begin{aligned} \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k}\\ 5 &amp; -4 &amp; -3\\ 7 &amp; 0 &amp; -5 \end{vmatrix}= 20\boldsymbol{i} + 4\boldsymbol{j} + 28\boldsymbol{k}. \end{aligned} $$ ](img/480021_1_En_6_Chapter_TeX_Equ30.png)
(6.29)

我们得到答案：`(20, 4, 28)`。 □

**例 6.8**
已知点 `A(1, 2, 0)`、`B(3, 0, −3)` 和 `C(5, 2, 6)`。计算三角形 `ABC` 的面积 `S[ΔABC]`（见图 6.3）。
![../images/480021_1_En_6_Chapter/480021_1_En_6_Fig3_HTML.png](img/480021_1_En_6_Fig3_HTML.png)

图 6.3

计算三角形 `ABC` 的面积（例 6.8）



三角形 *ABC* 的面积是平行四边形面积的一半，该平行四边形由向量 $\overrightarrow {AB}=(2,-2,-3)$ 和 $\overrightarrow {AC}=(4,0,6)$ 构成。因此，
$$
\displaystyle \begin{aligned} S_{\Delta ABC}= \dfrac{1}{2}S_{ABDC}=\dfrac{1}{2}|\overrightarrow{AB}\times\overrightarrow{AC}|. \end{aligned}
$$
(6.30)
接着，
$$
\displaystyle \begin{aligned} \overrightarrow{AB}\times\overrightarrow{AC}= \begin{vmatrix} \boldsymbol{i} & \boldsymbol{j} & \boldsymbol{k}\\ 2 & -2 & -3\\ 4 & 0 & 6 \end{vmatrix} = -12\boldsymbol{i}-24\boldsymbol{j}+8\boldsymbol{k}. \end{aligned}
$$
(6.31)
因此，
$$
\displaystyle \begin{aligned} S_{\Delta ABC}=\dfrac{1}{2}\sqrt{12²+24²+8²}=14\. \end{aligned}
$$
(6.32)

## 6.4 标量三重积

向量 ***a***、***b*** 和 ***c*** 的**标量三重积**，或称**混合积**，是通过计算表达式 (***a*** ×***b***) ⋅***c*** 得到的数 (***a***, ***b***, ***c***)。首先，向量 ***a*** 和 ***b*** 进行向量乘法，然后，所得向量与 ***c*** 进行标量乘法。

很容易验证用坐标表示标量三重积的公式：
$$
\displaystyle \begin{aligned} (\boldsymbol{a},\boldsymbol{b},\boldsymbol{c}) &\equiv& ((\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c}) = (y_az_b-z_ay_b)x_c+(z_ax_b-x_az_b)y_c+(x_ay_b-y_ax_b)z_c \!\! \\ &=& \begin{vmatrix} x_a & y_a & z_a \\ x_b & y_b & z_b \\ x_c & y_c & z_c \end{vmatrix}.{} \end{aligned}
$$
(6.33)

对于标量三重积 (***a*** ×***b***) ⋅***c*** 的表示，也使用符号 (***abc***)。

### 6.4.1 标量三重积的性质

**性质 1**
$$
\displaystyle \begin{aligned} (\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c} = \boldsymbol{a} \cdot (\boldsymbol{b} \times \boldsymbol{c}) = (\boldsymbol{c} \times \boldsymbol{a})\cdot \boldsymbol{b}. \end{aligned}
$$
(6.34)

**性质 2**
$$
\displaystyle \begin{aligned} \mathrm{abs}((\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c})=V_n, \end{aligned}
$$
(6.35)
其中 *V* [*n*] 是由向量 ***a***、***b*** 和 ***c*** 构成的平行六面体的体积（见图 6.4）。

![../images/480021_1_En_6_Chapter/480021_1_En_6_Fig4_HTML.png](img/480021_1_En_6_Fig4_HTML.png)

图 6.4

用于计算平行六面体的体积

**证明**
根据向量 ***c*** 在由向量 ***a*** ×***b*** 指定的直线上的数值投影的定义，以下等式成立：
$$
\displaystyle \begin{aligned} (\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c}= |\boldsymbol{a} \times \boldsymbol{b}|\,\mathrm{Pr}_{\boldsymbol{a} \times \boldsymbol{b}}\,\boldsymbol{c}, \end{aligned}
$$
(6.36)
其中 |***a*** ×***b***| = *S* 是位于平行六面体底面的平行四边形的面积。

向量 ***a*** ×***b*** 垂直于平行六面体的底面，因此，Pr[***a***×***b***] ***c*** 与平行六面体的高 *h* 重合。

因此，
$$
\displaystyle \begin{aligned} \mathrm{abs}((\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c}) = S \cdot h, \end{aligned}
$$
(6.37)
正如我们所要证明的。

**注**
由于四面体 *ABCA′* 构成平行六面体体积的六分之一，其体积等于
$$
\displaystyle \begin{aligned} V_{ABCA'}=\dfrac{1}{6} V_n=\dfrac{1}{6} \mathrm{abs}((\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c}). \end{aligned}
$$
(6.38)

如果三个向量都平行于同一平面，则称它们为**共面**的。

**性质 3**

向量 ***a***、***b*** 和 ***c*** 共面的充要条件是 (***a***, ***b***, ***c***) = 0。

**例 6.9**

设四面体的顶点为 *A*(2, −1, 1)、*B*(5, 5, 4)、*C*(3, 2, −1) 和 *D*(4, 1, 3)。计算其体积。

**解**
构造向量 $\overrightarrow {AB}=(3,6,3)$、$\overrightarrow {AC}=(1,3,-2)$ 和 $\overrightarrow {AD}=(2,2,2)$。那么，四面体 *ABCD* 的体积等于
$$
\displaystyle \begin{aligned} V_{ABCD}= & \dfrac{1}{6}\mathrm{abs}(\overrightarrow{AB}\times \overrightarrow{AC})\cdot\overrightarrow{AD})= \dfrac{1}{6}\mathrm{abs} \det \begin{bmatrix} 3 & 6 & 3\\ 1 & 3 & -2\\ 2 & 2 & 2 \end{bmatrix} \end{aligned}
$$
(6.39)
$$
\displaystyle \begin{aligned}= & \dfrac{1}{6} \cdot 3 \cdot 2 \cdot \mathrm{abs}\det \begin{bmatrix} 1 & 2 & 1\\ 1 & 3 & -2\\ 1 & 1 & 1 \end{bmatrix}= \mathrm{abs}(-3) = 3\. \end{aligned}
$$
(6.40)
□

**例 6.10**

判断以下向量是否共面：***a*** = (2, −1, 2)、***b*** = (1, 2, −3) 和 ***c*** = (3, −4, 7)。

**解**
计算给定向量的标量三重积：
$$
\displaystyle \begin{aligned} (\boldsymbol{a},\boldsymbol{b},\boldsymbol{c}) = \begin{vmatrix} 2 & -1 & 2\\ 1 & 2 & -3\\ 3 & -4 & 7 \end{vmatrix} = 2\cdot(14-12)+1\cdot(7+9)+2\cdot(-4-6) = 0\. \end{aligned}
$$
(6.41)

因此，向量 ***a***、***b*** 和 ***c*** 是共面的。

## 6.5 向量三重积

给定三个向量，例如 ***a***、***b*** 和 ***c***，首先对 ***b*** 和 ***c*** 应用向量积运算，然后将 ***a*** 与 ***b*** ×***c*** 进行向量乘法。结果，我们得到**向量三重积** ***a*** × (***b*** ×***c***)。

**定理 6.2**
*对于三维向量空间的任意向量* ***a***、***b*** *和* ***c***，*以下恒等式成立：*
$$
\displaystyle \begin{aligned} \boldsymbol{a}\times(\boldsymbol{b}\times\boldsymbol{c}) \equiv \boldsymbol{b}(\boldsymbol{a}\cdot\boldsymbol{c}) - \boldsymbol{c}(\boldsymbol{a}\cdot\boldsymbol{b}).{} \end{aligned}
$$
(6.42)

证明见习题 **6.12**。

**注**

关系式 (6.42) 也被称为**拉格朗日恒等式**。



**推论**。对于向量三重积的运算，雅可比恒等式成立：
$$\displaystyle \begin{aligned} \boldsymbol{a}\times(\boldsymbol{b}\times\boldsymbol{c}) + \boldsymbol{c}\times(\boldsymbol{a}\times\boldsymbol{b}) + \boldsymbol{b}\times(\boldsymbol{c}\times\boldsymbol{a}) \equiv \mathbf{0}. \end{aligned} $$ (6.43)

**证明**
对于求和中的三个加项中的每一项，使用展开式（6.42）：
$$\displaystyle \begin{aligned} &\boldsymbol{a}\times(\boldsymbol{b}\times\boldsymbol{c}) = \boldsymbol{b}(\boldsymbol{a}\cdot\boldsymbol{c}) - \boldsymbol{c}(\boldsymbol{a}\cdot\boldsymbol{b}),{} \end{aligned} $$ (6.44)
$$\displaystyle \begin{aligned} &\boldsymbol{b}\times(\boldsymbol{c}\times\boldsymbol{a}) = \boldsymbol{c}(\boldsymbol{b}\cdot\boldsymbol{a}) - \boldsymbol{a}(\boldsymbol{b}\cdot\boldsymbol{c}),{} \end{aligned} $$ (6.45)
$$\displaystyle \begin{aligned} &\boldsymbol{c}\times(\boldsymbol{a}\times\boldsymbol{b}) = \boldsymbol{a}(\boldsymbol{c}\cdot\boldsymbol{b}) - \boldsymbol{b}(\boldsymbol{c}\cdot\boldsymbol{a}).{} \end{aligned} $$ (6.46)

将三个向量积（6.44）–（6.46）相加，并合并同类项后，结果为零。推论得证。

## 复习题

1.  定义几何向量。
2.  什么是零向量和单位向量？
3.  什么样的向量称为共线向量？
4.  向量相等的条件是什么？
5.  阐述向量加法的平行四边形法则。
6.  如何确定向量 ***b*** 在向量 ***a*** 上的投影？
7.  什么是笛卡尔坐标系？
8.  列举笛卡尔坐标系的归一化向量。如何利用它们在笛卡尔基中展开任意向量？
9.  定义向量的标量积。
10. 什么样的向量称为正交向量？
11. 如何求由笛卡尔坐标指定的两点之间的距离？
12. 定义向量的向量积。
13. 列举向量积的性质。
14. 定义向量的标量三重积。
15. 列举标量三重积的性质。
16. 什么样的三个向量称为共面向量？
17. 什么是向量三重积？
18. 写出向量三重积的拉格朗日恒等式。
19. 写出雅可比恒等式。

## 习题

1.  **6.1.** 计算向量 ***c*** [1] = 2***a*** −***b*** 和 ***c*** [2] = −***a*** + 3***b*** 的标量积和向量积，如果：
    *   (a) ***a*** = (−2, 1, 1), ***b*** = (3, −2, 4);
    *   (b) ***a*** = (2, 1, −2), ***b*** = (−1, 0, −2).

2.  **6.2.** 已知三角形 *ABC* 的顶点。计算其面积和顶点 *B* 处的内角余弦值：
    *   (a) *A*(2, 1, 0), *B*(3, 0, 3), *C*(2, −3, 7);
    *   (b) *A*(4, −3, 2), *B*(−1, 4, 3), *C*(6, 3, −2).

3.  **6.3.** 判断向量 ***a***, ***b***, ***c*** 是否共面：
    *   (a) ***a*** = (1, 1, 1), ***b*** = (2, 3, 0), ***c*** = (3, −1, −1);
    *   (b) ***a*** = (−1, 0, −2), ***b*** = (0, 0, −1), ***c*** = (−1, 0, 3).

4.  **6.4.** 证明点 *A*(1, −1, 1), *B*(1, 3, 1), *C*(4, 3, 1) 和 *D*(4, −1, 1) 是一个矩形的顶点。计算其对角线的长度。

5.  **6.5.** 计算向量 ***c*** 的坐标，该向量与向量 ***a*** = 2***j*** −***k*** 和 ***b*** = −***i*** + 2***j*** − 3***k*** 正交，并且与 *Oy* 轴成钝角，如果 $|\boldsymbol {c}|=\sqrt {7}$。

6.  **6.6.** 求向量 ***a*** + ***b*** 和 ***a*** −***b*** 之间的夹角，如果 ***a*** = 3***i*** −***j*** + 2***k*** 且 ***b*** = ***i*** + ***j*** −***k***。

7.  **6.7.** 向量 ***a*** 和 ***b*** 的夹角为 *π*∕3。求向量 ***a*** − 2***b*** 的长度，如果 |***a***| = 2, |***b***| = 1。

8.  **6.8.** 实参数 *d* 取何值时，向量 ***a*** = (12, 2, *d*) 和 ***b*** = (−3, 17*d*, −1) 正交？

9.  **6.9.** 实参数 ϰ 取何值时，三维欧几里得向量空间中的向量 ***t*** [1] = ***a*** − 10***b*** 和 ***t*** [2] = ***a*** + ϰ***b*** 正交，如果 |***a***| = 5, |***b***| = 3，且向量 ***a*** 和 ***b*** 之间的夹角 *φ* 等于 $\dfrac {\pi }{6}$？

10. **6.10.** 实参数 ϰ 取何值时，三维欧几里得向量空间中的向量 ***t*** [1] = 2***a*** + ϰ***b*** 和 ***t*** [2] = ***b*** − 2***a*** 正交，如果 |***a***| = 1, |***b***| = 3∕2，且向量 ***a*** 和 ***b*** 之间的夹角 *φ* 等于 $\dfrac {2\pi }{3}$？

11. **6.11.** 向量 ***a*** 和 ***b*** 在笛卡尔基中的坐标为 ***a*** = (*a* [1], *a* [2], 0) 和 ***b*** = (*b* [1], *b* [2], 0)。求这些向量之间夹角的正弦值。

12. **6.12.** 证明向量三重积定理（6.42）。

13. **6.13.** 证明对任意向量 ***a***, ***b***, ***c*** 和 ***d*** 成立的恒等式：
    *   (1) (***a*** ×***b***) ⋅ (***c*** ×***d***) ≡ (***a*** ⋅***c***)(***b*** ⋅***d***) − (***a*** ⋅***d***)(***b*** ⋅***c***);
    *   (2) (***a*** ×***b***) × (***c*** ×***d***) ≡***c***(***abd***) −***d***(***abc***);
    *   (3) ***a*** × (***b*** × (***c*** ×***d***)) ≡ (***b*** ⋅***d***)(***a*** ×***c***) − (***b*** ⋅***c***)(***a*** ×***d***);
    *   (4) (((***a*** ×***b***) × (***b*** ×***c***))((***b*** ×***c***) × (***c*** ×***a***))((***c*** ×***a***) × (***a*** ×***b***))) ≡ (***abc***)⁴.

14. **6.14.** 证明对任意向量 ***a***, ***b***, ***c***, ***d***, ***e***, ***f*** 成立的恒等式：
    $$\displaystyle \begin{aligned} (\boldsymbol{a}\times \boldsymbol{b})\cdot ((\boldsymbol{c}\times \boldsymbol{d})\times (\boldsymbol{e}\times \boldsymbol{f})) \equiv (\boldsymbol{a}\boldsymbol{b}\boldsymbol{d})(\boldsymbol{c}\boldsymbol{e}\boldsymbol{f}) - (\boldsymbol{a}\boldsymbol{b}\boldsymbol{c})(\boldsymbol{d}\boldsymbol{e}\boldsymbol{f}). \end{aligned}$$

15. **∗6.15.** 化简依赖于自然参数 *n* 的向量表达式：
    $$\displaystyle \begin{aligned} \boldsymbol{f}_n = \underbrace{(\boldsymbol{a}\times\dots\times(\boldsymbol{a}\times(\boldsymbol{a}\times\boldsymbol{b}))\dots)}_{n\ \text{products}}. \end{aligned}$$




## 6.16. 证明

证明对于 $\boldsymbol {p}_1, \boldsymbol {p}_2, \boldsymbol {p}_3, \boldsymbol {p}_4, \boldsymbol {p}_5\in \mathbb {R}³$，以下等式成立：

$$
\displaystyle \begin{aligned} (\boldsymbol{p}_1\boldsymbol{p}_2\boldsymbol{p}_3)(\boldsymbol{p}_1\boldsymbol{p}_4\boldsymbol{p}_5)= \begin{vmatrix} (\boldsymbol{p}_1\boldsymbol{p}_2\boldsymbol{p}_4) & (\boldsymbol{p}_1\boldsymbol{p}_2\boldsymbol{p}_5)\\ (\boldsymbol{p}_1\boldsymbol{p}_3\boldsymbol{p}_4) & (\boldsymbol{p}_1\boldsymbol{p}_3\boldsymbol{p}_5) \end{vmatrix}. \end{aligned}
$$

## 6.17. 求解线性方程组

求解以下以向量形式表示的线性方程组，未知变量为 $x_1, x_2, x_3$：

$$
\displaystyle \begin{aligned} &\boldsymbol{\alpha}\cdot\boldsymbol{x} = \gamma,\\ &\boldsymbol{\alpha}\times\boldsymbol{x} + \boldsymbol{\beta} = \mathbf{0}, \end{aligned}
$$

其中 $\boldsymbol{x} = (x_1, x_2, x_3)$，向量 $\boldsymbol{\alpha} \neq \boldsymbol{0}$、$\boldsymbol{\beta}$ 和标量 $\gamma$ 不依赖于 $x_1, x_2, x_3$。

## 6.18. 求解线性方程组

求解以下以向量形式表示的线性方程组，未知变量为 $x_1, x_2, x_3$：

$$
\displaystyle \begin{aligned} \boldsymbol{\alpha}\cdot\boldsymbol{x} &= c_1,\\ \boldsymbol{\beta} \cdot\boldsymbol{x} &= c_2,\\ \boldsymbol{\gamma}\cdot\boldsymbol{x} &= c_3, \end{aligned}
$$

其中 $\boldsymbol{x} = (x_1, x_2, x_3)$，向量 $\boldsymbol{\alpha}, \boldsymbol{\beta}, \boldsymbol{\gamma}$ 和常数 $c_1, c_2, c_3$ 不依赖于 $x_1, x_2, x_3$，且 $(\boldsymbol{\alpha}, \boldsymbol{\beta}, \boldsymbol{\gamma}) \neq 0$。

## 6.19. 求解向量方程组

求解以下关于未知向量 $\boldsymbol{x}$ 和 $\boldsymbol{y}$ 的方程组：

$$
\displaystyle \begin{aligned} \begin{cases} \boldsymbol{\pi}\times\boldsymbol{x} + \boldsymbol{\rho}\times\boldsymbol{y} = \boldsymbol{\sigma},\\ \boldsymbol{\rho}\times\boldsymbol{x} - \boldsymbol{\pi}\times\boldsymbol{y} = \boldsymbol{\tau}, \end{cases} \end{aligned}
$$

其中 $\boldsymbol {\pi }, \boldsymbol {\rho }, \boldsymbol {\sigma }, \boldsymbol {\tau }\in \mathbb {R}^n$，且向量 $\boldsymbol{\pi}$ 和 $\boldsymbol{\rho}$ 不同时为零向量。

## 答案与解答

### 6.1 解答

### (a)

将向量 $\boldsymbol{c}_1$ 和 $\boldsymbol{c}_2$ 写成坐标形式：

$$
\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{c}_1 &=& 2(-2,1,1)-(3,-2,4) = (-7,4,-2), \boldsymbol{c}_2 = -(-2,1,1)\\ && +3(3,-2,4) = (11,-7,11). \end{array} \end{aligned}
$$

标量积为 $\boldsymbol{c}_1 \cdot \boldsymbol{c}_2 = -7 \cdot 11 + 4 \cdot (-7) - 2 \cdot 11 = -127$。

向量积为：

$$
\displaystyle \begin{aligned} \boldsymbol{c}_1 \times \boldsymbol{c}_2 = \begin{vmatrix} \boldsymbol{i} & \boldsymbol{j} & \boldsymbol{k}\\ -7 & 4 & -2\\ 11 & -7 & 11 \end{vmatrix} = 30\boldsymbol{i}+55\boldsymbol{j}+5\boldsymbol{k} = (30,55,5).\end{aligned}
$$

### (b)

写出向量 $\boldsymbol{c}_1$ 和 $\boldsymbol{c}_2$：$\boldsymbol{c}_1 = (5, 2, -2)$，$\boldsymbol{c}_2 = (-5, -1, -4)$。

它们的标量积为 $\boldsymbol{c}_1 \cdot \boldsymbol{c}_2 = 5 \cdot (-5) + 2 \cdot (-1) - 2 \cdot (-4) = -19$。

向量积：

$$
\displaystyle \begin{aligned} \boldsymbol{c}_1\times \boldsymbol{c}_2 = \begin{vmatrix} \boldsymbol{i} & \boldsymbol{j} & \boldsymbol{k}\\ 5 & 2 & -2\\ -5 & -1 & -4 \end{vmatrix} = -10\boldsymbol{i}+30\boldsymbol{j}+5\boldsymbol{k} = (-10,30,5). \end{aligned}
$$

### 6.2 解答

### (a)

计算向量 $\overrightarrow {BA}$ 和 $\overrightarrow {BC}$ 的坐标：

$$
\displaystyle \begin{aligned} \begin{array}{rcl} \overrightarrow{BA}&=& (2-3,1-0,0-3)=(-1,1,-3), \\ \overrightarrow{BC}&=& (2-3,-3-0,7-3)=(-1,-3,4). \end{array} \end{aligned}
$$

然后，求顶点 $B$ 处角 $\varphi$ 的余弦值：

$$
\displaystyle \begin{aligned} \begin{array}{rcl} \cos \varphi &=& \dfrac{\overrightarrow{BA}\cdot \overrightarrow{BC}}{|\overrightarrow{BA}|\cdot |\overrightarrow{BC}|} = \dfrac{-1\cdot (-1)+1\cdot (-3)+(-3)\cdot 4}{\sqrt{(-1)²+1²+(-3)²}\cdot \sqrt{(-1)²+(-3)²+4²}}\\ &=& -\dfrac{14}{\sqrt{286}}. \end{array} \end{aligned}
$$

面积可以用两种方法计算。

**第一种方法**

向量 $\overrightarrow {BA}$ 和 $\overrightarrow {BC}$ 的叉积为：

$$
\displaystyle \begin{aligned} \overrightarrow{BA}\times \overrightarrow{BC}= \begin{vmatrix} \boldsymbol{i} & \boldsymbol{j} & \boldsymbol{k} \\ -1 & 1 & -3 \\ -1 & -3 & 4 \end{vmatrix} =(4-9)\boldsymbol{i}-(-4-3)\boldsymbol{j}+(3+1)\boldsymbol{k}=-5\boldsymbol{i}+7\boldsymbol{j}+4\boldsymbol{k}. \end{aligned}
$$

将得到的坐标值代入三角形面积公式：

$$
\displaystyle \begin{aligned} S= \dfrac{1}{2}|\overrightarrow{BA}\times \overrightarrow{BC}|= \dfrac{1}{2}\sqrt{(-5)² + 7² + 4²}=\dfrac{3}{2}\sqrt{10}. \end{aligned}
$$

**第二种方法**

根据基本三角恒等式（见附录 B，公式 [B.1](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ1)），我们有：

$$
\displaystyle \begin{aligned} \sin \varphi = \sqrt{1-\cos ²\varphi }=\sqrt{1-\dfrac{14²}{286}}=\dfrac{3\sqrt{10}}{\sqrt{286}}. \end{aligned}
$$

将坐标值代入面积公式：

$$
\displaystyle \begin{aligned} \begin{array}{rcl} S&=& \dfrac{1}{2}|\overrightarrow{BA}|\cdot |\overrightarrow{BC}|\cdot \sin \varphi \\ &=& \dfrac{1}{2}\sqrt{(-1)²+1²+(-3)²}\cdot \sqrt{(-1)²+(-3)²+4²}\cdot \dfrac{3\sqrt{10}}{\sqrt{286}} =\dfrac{3}{2}\sqrt{10}. \end{array} \end{aligned}
$$

显然，两种计算三角形面积的方法得到相同的结果：

$$
\displaystyle \begin{aligned} \cos \varphi =-\dfrac{14}{\sqrt{286}},\;\; S=\dfrac{3}{2}\sqrt{10}. \end{aligned}
$$




2. (b) 向量 $\overrightarrow{BA}$ 和 $\overrightarrow{BC}$ 的坐标为：
$$\overrightarrow{BA}=(5,-7,-1),\quad \overrightarrow{BC}=(7,-1,-5).$$
计算这些向量之间夹角 $\varphi$ 的余弦值：
$$\cos \varphi = \dfrac{(\overrightarrow{BA}\cdot \overrightarrow{BC})}{|\overrightarrow{BA}|\cdot |\overrightarrow{BC}|} = \dfrac{5\cdot 7+(-7)\cdot (-1)+(-5)\cdot (-1)}{\sqrt{5²+(-7)²+(-1)²}\cdot \sqrt{7²+(-1)²+(-5)²}} = \dfrac{47}{75}.$$
然后，计算 $\overrightarrow{BA}$ 和 $\overrightarrow{BC}$ 的向量积：
$$\overrightarrow{BA}\times \overrightarrow{BC}= \begin{vmatrix} \boldsymbol{i} & \boldsymbol{j} & \boldsymbol{k} \\ 5 & -7 & -1 \\ 6 & -1 & -5 \end{vmatrix} =34\boldsymbol{i}+18\boldsymbol{j}+44\boldsymbol{k}.$$
将坐标值代入面积公式：
$$S=\dfrac{1}{2}|\overrightarrow{BA}\times \overrightarrow{BC}|=\dfrac{1}{2}\cdot \sqrt{34² + 18² + 44²}=\sqrt{854}.$$
我们最终得到：
$$\cos \varphi = \dfrac{47}{75},\quad S = \sqrt{854}.$$

## 6.3

*解答。*

1. (a) 由于由向量坐标组成的行列式不等于零：
$$\begin{vmatrix} 1 & 1 & 1\\ 2 & 3 & 0\\ 3 & -1 & -1 \end{vmatrix}=-12,$$
因此向量 $\boldsymbol{a}$、$\boldsymbol{b}$ 和 $\boldsymbol{c}$ 不共面。

2. (b) 由向量坐标组成的行列式等于零：
$$\begin{vmatrix} -1 & 0 & -2\\ 0 & 0 & 1\\ -1 & 0 & 3 \end{vmatrix}=0,$$
因此，这些向量共面。

## 6.4

*解答。*

注意点 $A$、$B$、$C$ 和 $D$ 位于同一平面，因为所有这些点的竖坐标都等于 $z=1$。

让我们证明这四个点是平行四边形的顶点。我们需要证明：
$$|\overrightarrow{AB}| = |\overrightarrow{CD}|,\quad |\overrightarrow{BC}| = |\overrightarrow{AD}|.$$
找出所引入向量的坐标：
$$\begin{array}{l} \overrightarrow{AB}=(1-1,3-(-1),1-1) = (0, 4,0), \\ \overrightarrow{CD}=(4-4,-1-3,1-1) = (0,-4,0), \\ \overrightarrow{BC}=(4-1,3-3,1-1) = (3, 0,0), \\ \overrightarrow{AD}=(4-1,-1-(-1),1-1) = (3, 0,0). \end{array}$$
因此，
$$\left \{ \begin{array}{l} \begin{array}{l} |\overrightarrow{AB}| = \sqrt{0²+4²+0²}=4,\\ |\overrightarrow{CD}| = \sqrt{0²+4²+0²}=4,\\ |\overrightarrow{BC}| = \sqrt{3²+0²+0²}=3,\\ |\overrightarrow{AD}| = \sqrt{3²+0²+0²}=3; \end{array}\\ \end{array} \right . \Rightarrow \begin{array}{l} |\overrightarrow{AB}| = |\overrightarrow{CD}|,\\ |\overrightarrow{BC}| = |\overrightarrow{AD}|. \end{array}$$

如果平行四边形的一个角等于 $\dfrac {\pi }{2}$，那么所有其他角也都等于 $\dfrac {\pi }{2}$。

证明向量 $\overrightarrow{AB}$ 和 $\overrightarrow{AD}$ 的标量积等于零：
$$\overrightarrow{AB}\cdot \overrightarrow{AD}=0\cdot 3+4\cdot 0+0\cdot 0 = 0 \Rightarrow \overrightarrow{AB}\perp \overrightarrow{AD}.$$
因此，$ABCD$ 是一个矩形。利用勾股定理求其对角线：
$$AC=\sqrt{AB²+BC²}=\sqrt{4²+3²}=5.$$

显然 $AC=BD$，因为矩形的对角线相等。

最终，我们得到 $AC=BD=5$。

## 6.5

*解答。*

设 $\boldsymbol{c}=(c_x, c_y, c_z)$，其中 $c_x$、$c_y$、$c_z$ 是向量的未知坐标。$\boldsymbol{a}$ 和 $\boldsymbol{c}$ 正交的条件为 $\boldsymbol{a}\cdot\boldsymbol{c}=0$，即 $2c_y-c_z=0$。然后，$\boldsymbol{b}$ 和 $\boldsymbol{c}$ 正交的条件是 $\boldsymbol{b}\cdot\boldsymbol{c}=0$，即 $-c_x+2c_y-3c_z=0$。由于 $|\boldsymbol{c}|=\sqrt{7}$ 且向量的长度等于其坐标平方和的平方根，$\sqrt{c_x²+c_y²+c_z²}=\sqrt{7}$，这可以写成 $c_x²+c_y²+c_z²=7$。

我们得到关于变量 $c_x$、$c_y$、$c_z$ 的三元方程组：
$$\left \{ \begin{array}{rcl} 2c_y-c_z & = & 0,\\ -c_x+2c_y-3c_z & = & 0,\\ c_x²+c_y²+c_z² & = & 7. \end{array} \right .$$

选择 $c_y$ 作为自变量，并用它表示系统中的另外两个变量：$c_z=2c_y$ 且 $c_x=2c_y-3c_z=2c_y-3(2c_y)=-4c_y$。因此，$\boldsymbol{c}=(-4c_y, c_y, 2c_y)=c_y(-4, 1, 2)$，其中 $c_y\in \mathbb{R}$。

向量 $\boldsymbol{c}$ 的长度等于 $|\boldsymbol{c}|=\sqrt{7}$，因此，
$$\mathrm{abs}(c_y)\sqrt{(-4)²+1²+2²}=\sqrt{7}, \mathrm{abs}(c_y)=\dfrac{\sqrt{7}}{\sqrt{21}}=\dfrac{1}{\sqrt{3}}, \mbox{and }c_y=\pm \dfrac{1}{\sqrt{3}}.$$
根据题目陈述，向量 $\boldsymbol{c}$ 与 $Oy$ 轴形成钝角，即 $\cos \varphi < 0$，其中 $\varphi$ 是向量 $\boldsymbol{c}$ 和 $\boldsymbol{j}$ 之间的夹角。由于
$$\cos \varphi = \dfrac{\boldsymbol{c}\cdot \boldsymbol{j}}{|\boldsymbol{c}||\boldsymbol{j}|}=\dfrac{c_y}{\sqrt{7}} < 0,$$
所以 $c_y=-\dfrac {1}{\sqrt {3}}$。



我们最终得到 $\boldsymbol {c} = \dfrac {1}{\sqrt {3}}(4,-1,-2)$。

## 6.6

*解。*

将向量 $\boldsymbol{a}$ 和 $\boldsymbol{b}$ 写成坐标形式：
$$
\begin{aligned}
\begin{array}{l}
\boldsymbol{a} = (3,-1,2),\\
\boldsymbol{b} = (1,1,-1).
\end{array}
\end{aligned}
$$
那么，这两个向量的和与差为
$$
\begin{aligned}
\begin{array}{l}
\boldsymbol{a}+\boldsymbol{b} = (3+1,-1+1,2+(-1))= (4,0,1),\\
\boldsymbol{a}-\boldsymbol{b} = (3-1,-1-1,2-(-1))= (2,-2,3).
\end{array}
\end{aligned}
$$
使用向量夹角 $\alpha$ 的余弦公式：
$$
\begin{aligned}
\cos \alpha = \dfrac{(\boldsymbol{a}\cdot \boldsymbol{b})}{|\boldsymbol{a}|\cdot |\boldsymbol{b}|}.
\end{aligned}
$$
经过简单计算，我们得到
$$
\begin{aligned}
\cos \alpha = \dfrac{(\boldsymbol{a}+\boldsymbol{b})\cdot (\boldsymbol{a}-\boldsymbol{b})}{|\boldsymbol{a}+\boldsymbol{b}|\cdot |\boldsymbol{a}-\boldsymbol{b}|}= \dfrac{4\cdot 2+0\cdot (-2)+1\cdot 3}{\sqrt{4²+0²+1²}\cdot \sqrt{2²+(-2)²+3²}}= \dfrac{11}{17}.
\end{aligned}
$$

因此，$\alpha =\arccos \dfrac {11}{17}$。

## 6.7

*解。*

计算 $|\boldsymbol{a}-2\boldsymbol{b}|²$：
$$
\begin{aligned}
|\boldsymbol{a}-2\boldsymbol{b}|²=(\boldsymbol{a}-2\boldsymbol{b})\cdot (\boldsymbol{a}-2\boldsymbol{b})= \boldsymbol{a}\cdot \boldsymbol{a}-4\boldsymbol{a}\cdot \boldsymbol{b}+4\boldsymbol{b}\cdot \boldsymbol{b}= |\boldsymbol{a}|²-4|\boldsymbol{a}||\boldsymbol{b}|\cos \varphi +4|\boldsymbol{b}|²,
\end{aligned}
$$

其中 $\varphi = \pi/3$ 是向量 $\boldsymbol{a}$ 和 $\boldsymbol{b}$ 之间的夹角。代入数值后，我们得到 $|\boldsymbol{a}-2\boldsymbol{b}|² = 1$，因此，$|\boldsymbol{a}-2\boldsymbol{b}| = 1$。

## 6.8

*解。*

众所周知，两个向量正交的充要条件是它们的标量积为零：$\boldsymbol{a} \cdot \boldsymbol{b} = 0$。将题目中的坐标值代入：
$$
\begin{aligned}
\begin{array}{l}
12\cdot (-3) + 2\cdot 17d - 1\cdot d=0,\\
d=\dfrac{12}{11}.
\end{array}
\end{aligned}
$$

因此，当参数值 $d=\dfrac {12}{11}$ 时，向量 $\boldsymbol{a}$ 和 $\boldsymbol{b}$ 正交。

## 6.9

*解。*

为了使向量正交，它们的标量积必须为零：$\boldsymbol{t}^{[1]} \cdot \boldsymbol{t}^{[2]} = 0$，

$$
\begin{aligned}
(\boldsymbol{a}-10\boldsymbol{b})\cdot (\boldsymbol{a}+\varkappa \boldsymbol{b})=0,
\end{aligned}
$$
$$
\begin{aligned}
\boldsymbol{a}\cdot \boldsymbol{a} + \varkappa \boldsymbol{a}\cdot \boldsymbol{b} - 10\boldsymbol{a}\cdot \boldsymbol{b} - 10\varkappa \boldsymbol{b}\cdot \boldsymbol{b} = 0.
\end{aligned}
$$

然后，我们求得 $\varkappa = \dfrac {10\sqrt {3}-10}{3\sqrt {3}-36}$。

## 6.10

*解。*

向量正交的必要条件：$\boldsymbol{t}^{[1]} \cdot \boldsymbol{t}^{[2]} = 0$，或
$$
\begin{aligned}
(2\boldsymbol{a}+\varkappa \boldsymbol{b})\cdot (\boldsymbol{b}-2\boldsymbol{a})=0,
\end{aligned}
$$
$$
\begin{aligned}
2\boldsymbol{a}\boldsymbol{b} - 4|\boldsymbol{a}|²+\varkappa |\boldsymbol{b}|²-2\varkappa \boldsymbol{a}\boldsymbol{b}=0.
\end{aligned}
$$

将题目中的数值代入：$-\dfrac {3}{2} - 4 + \dfrac {9\varkappa }{4} + \dfrac {3\varkappa }{2} = 0$，因此，$\varkappa =\dfrac {22}{15}$。

## 6.11

*答案：* $\sin \varphi =\dfrac {a_1b_2-a_2b_1}{\sqrt {a_1²+b_1²}\sqrt {a_2²+b_2²}}$。

## 6.15

*答案：*

$$
\begin{aligned}
\boldsymbol{f}_n = (-1)^{\lfloor n/2 \rfloor }a^{n-2} \begin{cases}
a(\boldsymbol{a}\times \boldsymbol{b}), & \text{ 若}\ n\ \text{为奇数},\\
a²\boldsymbol{b}-(\boldsymbol{a}\cdot \boldsymbol{b})\boldsymbol{a}, & \text{ 若}\ n\ \text{为偶数}.
\end{cases}
\end{aligned}
$$

## 6.17

*答案：*

$\boldsymbol {x} = \dfrac {\gamma }{\alpha ²}\boldsymbol {\alpha }+\dfrac {1}{a²}\boldsymbol {\alpha }\times \boldsymbol {\beta }$。

## 6.18

*答案：*

$\boldsymbol {x} = \dfrac {1}{(\boldsymbol {\alpha },\boldsymbol {\beta },\boldsymbol {\gamma })}\Big (c_1(\boldsymbol {\beta }\times \boldsymbol {\gamma })+c_2(\boldsymbol {\gamma }\times \boldsymbol {\alpha })+c_3(\boldsymbol {\alpha }\times \boldsymbol {\beta })\Big )$。

## 6.19

*解。*

将方程组的第一个方程右乘向量 $\boldsymbol{\rho}$ 进行标量积；将第二个方程右乘向量 $\boldsymbol{\pi}$ 进行标量积。将一个方程减去另一个方程，我们得到
$$
\begin{aligned}
\boldsymbol{x} = -\dfrac{\boldsymbol{\pi }\times \boldsymbol{\sigma }+\boldsymbol{\rho }\times \boldsymbol{\tau } }{\boldsymbol{\pi }²+\boldsymbol{\rho }²}+\gamma _1\boldsymbol{\pi }+\gamma _2\boldsymbol{\rho },
\end{aligned}
$$

其中 $\gamma^{[1]}$，$\gamma^{[2]}$ 是实数。

将得到的表达式代入方程组的第一个方程，我们求得 $\boldsymbol{y}$：
$$
\begin{aligned}
\boldsymbol{y} = \dfrac{\boldsymbol{\pi }\times \boldsymbol{\tau }-\boldsymbol{\rho }\times \boldsymbol{\sigma } }{\boldsymbol{\pi }²+\boldsymbol{\rho }²}+\gamma _2\boldsymbol{\pi }-\gamma _1\boldsymbol{\rho }.
\end{aligned}
$$

脚注 1© Springer Nature Switzerland AG 2021S. Kurgalin, S. Borzunov《使用 Python 的代数与几何》[`doi.org/10.1007/978-3-030-61541-3_7`](https://doi.org/10.1007/978-3-030-61541-3_7)

# 7. 平面上直线的方程

谢尔盖·库尔加林^(1) 和 谢尔盖·博尔祖诺夫^(1)(1)数字技术系，沃罗涅日国立大学，沃罗涅日，俄罗斯

## 7.1 直线方程的斜截式

考虑平面上的笛卡尔坐标系。

设直线 $L$ 与 $Oy$ 轴相交于点 $B$，其坐标为 $(0, b)$，并与 $Ox$ 轴形成夹角 $\alpha$（见图 7.1）。为明确起见，我们假设角 $\alpha < \dfrac {\pi }{2}$。

![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig1_HTML.png](img/480021_1_En_7_Fig1_HTML.png)

图 7.1

平面 $xOy$ 上的直线 $L$



在直线上任取一点 `A`，其坐标为 `(x, y)`。然后，从点 `A` 向轴 `Ox` 作垂线，从点 `B` 向轴 `Oy` 作垂线。考虑所得的三角形 `ABC`。显然，`BC = x`，`AC = y - b`，`∠ABC = α`。由于 `AC = BC tan α`，我们得到 `y - b = x · tan α` 或 `y = tan α · x + b`。

将角 `α` 的正切记为 `k`。变量 `k = tan α` 被称为平面上直线的**斜率**。因此，我们得到了如下形式的直线方程：
```
y = kx + b. (7.1)
```
这被称为**直线的斜截式方程**。

注意：对于形如 `y = const` 的直线，斜率等于零；对于形如 `x = const` 的直线，斜率未定义。

## 7.2 直线的一般方程

**平面上直线的一般方程**具有如下形式：
```
Ax + By + C = 0. (7.2)
```
实数 `A`、`B` 和 `C` 被称为**直线方程的系数**。

变量 `A` 和 `B` 不能同时为零，因为在这种情况下，如果 `C = 0`，那么平面上的所有点都将满足此方程。然而，如果 `C ≠ 0`，那么平面上没有任何点满足此方程。

向量 `n = [A; B]` 被称为直线的**法向量**或**法线**。法向量与相应的直线正交（见图 7.2）。

![图 7.2 构造直线的法向量 n](img/480021_1_En_7_Fig2_HTML.png)

假设不等式 `B ≠ 0` 成立。在这种情况下，项 `By` 可以移到等式右边，并且方程两边可以除以 `-B ≠ 0`。结果，我们得到
```
Ax + C = -By (7.3)
```
或
```
-(A/B)x - (C/B) = y. (7.4)
```
我们引入记号 `k = -A/B` 和 `b = -C/B`；那么，我们得到方程 `y = kx + b`，这是直线的斜截式方程（见公式 (7.1)）。

## 7.3 过给定点的直线的斜截式方程

考虑直线的斜截式方程：
```
y = kx + b. (7.5)
```
设此直线通过坐标为 `(x₀, y₀)` 的点。将这些坐标代入方程：
```
y₀ = k x₀ + b. (7.6)
```
从方程 (7.5) 中减去方程 (7.6)。我们得到所求的**过给定点的直线的斜截式方程**：
```
(y - y₀) = k(x - x₀). (7.7)
```

### 示例 7.1

求斜率 `k = 2` 且过点 `T(1, 5)` 的直线的斜截式方程。

**解**：使用公式 (7.7)。那么，我们有
```
(y - 5) = 2(x - 1), (7.8)
```
或
```
y = 2x + 3. (7.9)
```

## 7.4 过两个给定点的直线方程

求过两个给定点 `T₁(x₁, y₁)` 和 `T₂(x₂, y₂)` 的直线方程，条件是 `x₁ ≠ x₂` 且 `y₁ ≠ y₂`。为此，将直线方程写成 (7.7) 的形式，假设它通过点 `T₁`：
```
y - y₁ = k(x - x₁). (7.10)
```
由于该直线也通过点 `T₂`，我们将它的坐标代入方程 (7.10)：
```
y₂ - y₁ = k(x₂ - x₁). (7.11)
```
将方程 (7.10) 除以方程 (7.11)。我们得到
```
(y - y₁)/(y₂ - y₁) = (x - x₁)/(x₂ - x₁). (7.12)
```
这就是**过两个给定点的直线方程**。

注意：当初始点 `T₁` 和 `T₂` 的横坐标相等或纵坐标相等时，公式 (7.12) 不适用。如果 `x₁ = x₂`，则直线 `T₁T₂` 的方程为 `x = x₁`。如果满足条件 `y₁ = y₂`，则该直线的方程为 `y = y₁`。

### 示例 7.2

求过点 `T₁(a, b)` 和 `T₂(b, a)` 的直线方程，其中 `a, b ∈ ℝ`，且 `a ≠ b`。

**解**：使用公式 (7.12)。将点的坐标 `x₁ = a`，`y₁ = b`，`x₂ = b`，`y₂ = a` 代入：
```
(y - b)/(a - b) = (x - a)/(b - a). (7.13)
```
经过简单的变换，我们得到直线方程：
```
y - b = -(x - a), (7.14)
```
```
x + y - a - b = 0. (7.15)
```

## 7.5 两条直线之间的夹角

考虑由方程 `y = k₁x + b₁` 和 `y = k₂x + b₂` 指定的两条直线（见图 7.3）。

![图 7.3 两条直线之间夹角 α 的定义](img/480021_1_En_7_Fig3_HTML.png)

我们所说的两条直线之间的夹角 `α`，是指其中一条直线绕它们的交点逆时针旋转，直到与另一条直线重合时所转过的角度。



由图 7.3 可见，两直线之间的夹角*α*等于*α* [1] − *α* [2]。且满足等式 `tan α₁ = k₁` 和 `tan α₂ = k₂`。在此情况下，根据两角差的正切公式（参见附录 B 中的公式([B.​14](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ14))），我们可以写出：
```
tan α = tan(α₁ - α₂) = (tan α₁ - tan α₂) / (1 + tan α₁ · tan α₂) = (k₁ - k₂) / (1 + k₁ k₂).
```
(7.16) 因此，
```
α = arctan((k₁ - k₂) / (1 + k₁ k₂)).
```
(7.17)

交换参数 *k* [1] 和 *k* [2] 的位置，我们得到**邻补角** `φ̃ = π - φ` 的正切值。

由所得公式(7.17)可得出两个推论：

1.  (a) 斜率为 *k* [1] 和 *k* [2] 的两条直线正交的条件是 `1 + k₁ k₂ = 0`，这等价于 `k₂ = -1/k₁`。

2.  (b) 当 `k₁ = k₂` 时，两直线平行。

考虑由一般形式方程指定的直线：
```
A₁x + B₁y + C₁ = 0  and  A₂x + B₂y + C₂ = 0.
```
(7.18) 此时，`k₁ = -A₁/B₁` 且 `k₂ = -A₂/B₂`。因此，
```
tan α = (A₂B₁ - A₁B₂) / (A₁A₂ + B₁B₂).
```
(7.19)

由(7.19)可直接得出，由方程(7.18)指定的直线在 `A₁A₂ + B₁B₂ = 0` 时正交，在 `A₂B₁ - A₁B₂ = 0` 时平行。

**例 7.3**
给定一条直线 `2x - 5y + 1 = 0`。求过点 *T* 0 的直线方程：

1.  (a) 平行于该直线；
2.  (b) 垂直于该直线。

**解**

1.  (a) 求斜率 `k₀ = -A/B = -2/(-5) = 2/5`。

    写出过给定点且具有指定斜率 *k* [1] = *k* [0] 的直线方程：
    ```
    y - y₀ = k₁(x - x₀),
    ```
    (7.20)
    ```
    y - 3 = (2/5)(x - 3).
    ```
    (7.21)

    因此，所求直线的形式为：`2x - 5y + 9 = 0`。

2.  (b) 求垂直于给定直线的直线的斜率：`k₂ = -1/k₀ = -5/2`。

    写出过给定点且具有指定斜率 *k* [2] 的直线方程：
    ```
    y - y₀ = k₂(x - x₀),
    ```
    (7.22)
    ```
    y - 3 = -(5/2)(x - 3).
    ```
    (7.23)

    我们得到直线方程：`5x + 2y - 21 = 0`。 □

## 7.6 直线方程的截距式

考虑直线方程 *Ax* + *By* + *C* = 0，其中变量 *A*、*B* 和 *C* 均不为零。

让我们对其进行如下变换：
```
-(A/C)x - (B/C)y = 1.
```
(7.24)

引入记号：`a = -C/A` 和 `b = -C/B`。

于是，我们得到方程：
```
x/a + y/b = 1,
```
(7.25) 这就是**直线方程的截距式**。显然，给定直线经过坐标为 (*a*, 0) 和 (0, *b*) 的点。如图 7.4 所示。
![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig4_HTML.png](img/480021_1_En_7_Fig4_HTML.png)

图 7.4

经过点 (*a*, 0) 和 (0, *b*) 的直线

因此，该直线在坐标轴上截得长度为 `abs(a)` 和 `abs(b)` 的线段。

## 7.7 直线方程的法线式（对称式）

考虑任意一条直线 *L*。过坐标原点 *O* 作一条垂直于 *L* 的直线，并用字母 *P* 表示这两条直线的交点。

在直线 *OP* 上，取单位向量 ***n***，其方向与向量 `OP` 的方向一致。

假设 `p = |OP|`，且角 *θ* 是向量 ***n*** 与 *Ox* 轴之间的夹角（见图 7.5）。
![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig5_HTML.png](img/480021_1_En_7_Fig5_HTML.png)

图 7.5

直线方程法线式的推导



由于 `n` 是单位向量，其坐标等于该向量在坐标轴上的投影：
![ $$\displaystyle \begin{aligned} \boldsymbol{n} = (\cos\theta,\,\sin\theta).{} \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ26.png)
(7.26)

任意点 `T(x, y)` 位于所考虑的直线 `L` 上，当且仅当向量 ![ $$\overrightarrow {OT}$$ ](img/480021_1_En_7_Chapter_TeX_IEq29.png) 在由向量 `n` 确定的轴上的投影等于 `p`：
![ $$\displaystyle \begin{aligned} \mathrm{Pr}_{\boldsymbol{n}}\,\overrightarrow{OT} = p. \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ27.png)
(7.27)

众所周知，
![ $$\displaystyle \begin{aligned} \mathrm{Pr}_{\boldsymbol{n}}\,\overrightarrow{OT} = \dfrac{\overrightarrow{OT} \cdot \boldsymbol{n}}{|\boldsymbol{n}|}=\overrightarrow{OT} \cdot \boldsymbol{n}.\end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ28.png)
(7.28)

考虑到 ![ $$\overrightarrow {OT}=(x,y)$$ ](img/480021_1_En_7_Chapter_TeX_IEq30.png)，且向量 `n` 由等式 (7.26) 确定，我们得到它们的标量积的以下表达式：
![ $$\displaystyle \begin{aligned} \overrightarrow{OT} \cdot \boldsymbol{n} = x\cos\theta + y\sin\theta. \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ29.png)
(7.29)

由上述推理可知，点 `T(x, y)` 位于直线 `L` 上，当且仅当该点的坐标满足关系式：
![ $$\displaystyle \begin{aligned} x\cos\theta + y\sin\theta - p = 0.{} \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ30.png)
(7.30)

该方程被称为直线 `L` 的**法线式方程**或**赫塞**^(⁴²)**法线式**。

设直线 `L` 由一般方程指定：
![ $$\displaystyle \begin{aligned} Ax+By+C=0, \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ31.png)
(7.31)
其中 `C` ≠ 0。

为了将直线的一般方程转换为法线式，将方程两边乘以所谓的**归一化因子**：
![ $$\displaystyle \begin{aligned} \mu = -\dfrac{1}{\sqrt{A²+B²}}\mathrm{sgn}(C),{} \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ32.png)
(7.32)
其中 `sgn(C)` 是由以下规则确定的系数 `C` 的符号：
![../images/480021_1_En_7_Chapter/480021_1_En_7_Equ33_HTML.png](img/480021_1_En_7_Equ33_HTML.png)
(7.33)

结果，`x` 和 `y` 的新系数（即 `μA` 和 `μB`）将满足条件：
![ $$\displaystyle \begin{aligned} (\mu A)²+(\mu B)²=1\. \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ34.png)
(7.34)

如果我们选择角度 `θ` 使得 ![ $$\cos \theta =\mu A$$ ](img/480021_1_En_7_Chapter_TeX_IEq31.png) 且 ![ $$\sin \theta = \mu B$$ ](img/480021_1_En_7_Chapter_TeX_IEq32.png)，同时 `p` = −abs(`μC`)，那么我们将得到直线的法线式方程。

**注意**
如果条件 `C` = 0 成立，则直线通过坐标原点，归一化因子可以取任意符号：![ $$\mu =\pm \dfrac {1}{\sqrt {A²+B²}}$$ ](img/480021_1_En_7_Chapter_TeX_IEq33.png)。

我们引入任意点 `T(x, y)` 相对于给定直线 `L` 的**偏差**概念。设数 `d` 表示点 `T` 到该直线的距离。

当点 `T` 和坐标原点 `O` 位于直线 `L` 的两侧时，我们将数 + `d` 称为点 `T` 相对于直线 `L` 的偏差 `δ`；当点 `T` 和 `O` 位于 `L` 的同侧时，则称为数 − `d`。

证明直线法线式方程的左边等于点 `T(x, y)` 相对于该直线的偏差。

设 `Q` 是点 `T` 在由向量 `n` 确定的轴上的投影。

点 `T` 相对于直线 `L` 的偏差 `δ` 等于 `PQ`。

从图 7.6 可以看出，
![ $$\displaystyle \begin{aligned} \delta = PQ = OQ-OP = OQ-p.{} \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ35.png)
(7.35)

![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig6_HTML.png](img/480021_1_En_7_Fig6_HTML.png)
图 7.6 点 `T` 相对于直线 `L` 的偏差 `δ` = `PQ`

但是 ![ $$OQ=\mathrm {Pr}_{\boldsymbol {n}}\,\overrightarrow {OT}=x\cos \theta +y\sin \theta $$ ](img/480021_1_En_7_Chapter_TeX_IEq34.png)。因此，
![ $$\displaystyle \begin{aligned} OQ=x\cos\theta + y\sin\theta.{} \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ36.png)
(7.36)

将得到的公式 (7.35) 和 (7.36) 关联起来，我们得到
![ $$\displaystyle \begin{aligned} \delta = x\cos\theta + y\sin\theta - p.{} \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ37.png)
(7.37)

这引出了以下规则：为了求点 `T(x [0], y [0])` 相对于直线 `L` 的偏差 `δ`，我们应该将点 `T` 的坐标 `x [0]` 和 `y [0]` 代入直线法线式方程的左边，以替代 `x` 和 `y`。点 `T` 到直线 `L` 的距离等于偏差的绝对值。

### 示例 7.4

让我们计算点 `T(5, 4)` 到通过 `A(1, −2)` 和 `B(0, 3)` 的直线的距离。

**解**
写出通过点 `A` 和 `B` 的直线方程：
![ $$\displaystyle \begin{aligned} \dfrac{x-1}{-1}=\dfrac{y+2}{5}\; \text{ 或 }\; 5x+y-3=0\. \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ38.png)
(7.38)

将所得等式乘以 ![ $$\mu =\dfrac {1}{\sqrt {26}}$$ ](img/480021_1_En_7_Chapter_TeX_IEq35.png)，我们将方程化为法线式：
![ $$\displaystyle \begin{aligned} \dfrac{5x}{\sqrt{26}} + \dfrac{y}{\sqrt{26}} - \dfrac{3}{\sqrt{26}}=0\. \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ39.png)
(7.39)

那么，点 `T` 到直线的距离 `d` 等于
![ $$\displaystyle \begin{aligned} d= \mathrm{abs}\left( \dfrac{5\cdot 5}{\sqrt{26}}+\dfrac{4}{\sqrt{26}} - \dfrac{3}{\sqrt{26}} \right)=\dfrac{26}{\sqrt{26}}=\sqrt{26}. \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ40.png)
(7.40)
□

## 7.8 线段

**线段** `M [1] M [2]` 是直线在两点 `M 1` 和 `M 2` 之间的部分。点 `M 1` 和 `M 2` 是线段的**端点** [8]。

属于该线段的点集指定如下：
![ $$\displaystyle \begin{aligned} M_1M_2 = \{ (x,y)\colon x = (1-t)x_1+tx_2,\;y = (1-t)y_1+ty_2, t\in[0,1] \}.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ41.png)
(7.41)

`M [1] M [2]` 存在等价表示：
![ $$\displaystyle \begin{aligned} M_1M_2 = \{ (x,y)\colon x = x_1+(x_2-x_1)t,\;y = y_1+(y_2-y_1)t, t\in[0,1] \}.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ42.png)
(7.42)

公式 (7.41) 和 (7.42) 中的变量 ![ $$0\leqslant t\leqslant 1$$ ](img/480021_1_En_7_Chapter_TeX_IEq36.png) 被称为线段的**参数**。



示例 7.5 让我们编写一个 Python 程序，根据线段端点坐标确定它位于哪个坐标象限。例如，连接点 `L1` 和 `L2` 的线段 `L[1]L[2]` 位于第一、第三和第四象限。另一个例子：连接点 `M1` 和 `M2` 的线段完全属于第二象限（参见图 7.7，图中显示了线段 `L[1]L[2]` 和 `M[1]M[2]` 以及每个象限的编号）。

![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig7_HTML.png](img/480021_1_En_7_Fig7_HTML.png)

图 7.7

针对示例 7.5。线段 `L[1]L[2]` 位于第一、第三和第四象限，而线段 `M[1]M[2]` 完全属于第二象限。

## 解答

为了在计算机内存中表示笛卡尔平面点，引入一个 `Point` 类，它包含两个字段：`x` 和 `y`，即点的横坐标和纵坐标。因此，线段由边界点确定；将它们记为 `P[1]` 和 `P[2]`。

主要的计算工作由函数 `get_quadrants(p1, p2)` 执行。它返回一个列表，其中包含线段 `P[1]P[2]` 所在象限的编号。

辅助函数 `get_quadrant(p)` 用于确定其唯一参数（即点 `p`）所属象限的编号。该函数返回一个整数，取值范围为 {0, 1, 2, 3, 4}。当且仅当 `p` 位于 `Ox` 或 `Oy` 轴上，因此不属于任何平面象限时，变量 `get_quadrant(p)` 的值才为零。

函数 `get_quadrant(p1, p2)` 的执行首先检查点 `p1` 和 `p2` 是否位于相邻象限，即那些构成无序对 1–2、2–3、3–4、4–1 的象限。在此检查期间，变量 `p1_quad` 和 `p2_quad` 将被分别赋值为点 `p1` 和 `p1` 所属象限的编号。

由于相邻象限的编号模二相差一，因此布尔变量 `is_adjacent = abs(p1_quad - p2_quad) % 2 == 1` 的 `False` 值是相邻的充分条件。

然后，执行以下操作。如果点 `p1` 和 `p2` 位于相邻象限，则将值 `p1_quad` 和 `p2_quad` 写入最终列表，随后函数 `get_quadrants()` 终止。

否则，检查编号 `p1_quad` 和 `p2_quad` 是否相等。如果相等，则整个线段位于编号为 `p1_quad` 的象限内，函数 `get_quadrants()` 终止。

最后一种情况是相反的象限，即对 1–3 或 2–4。通过点 `p1` 和 `p2` 的直线与纵轴相交于坐标为 (0, b) 的点，其中

![ $$\displaystyle \begin{aligned} \mathtt{b }=\mathtt{ ( p1.y*p2.x - p1.x*p2.y) /( p2.x - p1.x) }. \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ43.png) (7.43)

如果 `p1_quad = 1` 或 `p1_quad = 3`，那么当 `b > 0` 时，需要将第二象限额外写入最终列表；当 `b < 0` 时，则写入第四象限。否则（在 `p1_quad ∈ {2, 4}` 的情况下），当 `b > 0` 时，需要将第一象限额外写入列表；当 `b < 0` 时，则写入第三象限。

这样，在假设线段端点均不在坐标轴上的条件下，穷尽了线段 `P[1]P[2]` 相对于坐标轴的所有可能位置情况。

清单 7.1 提供了根据线段端点坐标确定其所在象限的程序文本。

### 清单 7.1

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y


def get_quadrant(p):
    if p.x > 0 and p.y > 0:
        return 1
    elif p.x < 0 and p.y > 0:
        return 2
    elif p.x < 0 and p.y < 0:
        return 3
    elif p.x > 0 and p.y < 0:
        return 4
    else:
        return 0


def get_quadrants(p1, p2):
    p1_quad = get_quadrant(p1)
    p2_quad = get_quadrant(p2)

    is_adjacent = abs(p1_quad - p2_quad) % 2 == 1

    if is_adjacent:
        return [p1_quad, p2_quad]
    elif p1_quad == p2_quad:
        return [p1_quad]
    else:
        b = (p1.y * p2.x - p1.x * p2.y) \
            / (p2.x - p1.x)

        if b == 0:
            return [p1_quad, p2_quad]
        elif p1_quad == 1 or p2_quad == 3:
            quadrant = 2 if b > 0 else 4
            return [p1_quad, p2_quad, quadrant]
        else:
            quadrant = 1 if b > 0 else 3
            return [p1_quad, p2_quad, quadrant]
```

最一般的情况是 `P[1]` 或 `P[2]` 可能属于坐标轴，这在问题 **7.30** 中讨论。该问题的解包括函数 `get_quadrants_general()`，它不受上述约束。□

## 复习题

1.  平面上直线的斜率是如何确定的？
2.  写出带斜率的直线方程。
3.  平面上直线的一般方程形式是什么？
4.  什么是直线的法线？
5.  通过指定点的直线的斜率方程是什么样的？
6.  写出通过两个指定点的直线方程。
7.  如何计算两条直线之间的夹角？
8.  写出直线的截距式方程。
9.  定义任意点到给定直线的偏差。
10. 为了解决什么问题，使用直线的法线式方程是方便的？
11. 如何借助参数指定线段 `M[1]M[2]` 的点集？

## 习题

1.  7.1. 求直线 `2x − 3y + 4 = 0` 和 `4x + y − 6 = 0` 的交点。
2.  7.2. 三角形的边位于直线 `5x − y + 12 = 0`、`x + y + 3 = 0` 和 `4x + 3y − 6 = 0` 上。求该三角形顶点的坐标。
3.  7.3. 三角形顶点的坐标为 (5, −4)、(6, −6) 和 (−15, 4)。求其各边的方程。
4.  7.4. 证明顶点为 (`x[1]`, `y[1]`)、(`x[2]`, `y[2]`) 和 (`x[3]`, `y[3]`) 的三角形面积等于

    ![ $$\displaystyle \begin{aligned} S= \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} x_1 &amp; y_1 &amp; 1 \\ x_2 &amp; y_2 &amp; 1 \\ x_3 &amp; y_3 &amp; 1 \end{vmatrix}.{} \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equ44.png) (7.44)

5.  7.5. 三角形的边位于直线 `x + y + 1 = 0`、`x + 2y − 3 = 0` 和 `4x − 3y − 2 = 0` 上。计算该三角形的面积。
6.  7.6. 三角形的**中线**是连接其顶点与对边中点的线段。如果 `A(1, 2)`、`B(4, −3)`、`C(6, 6)`，求三角形 `ABC` 的中线所在直线的方程。
7.  7.7. 计算点 `T(1, 7)` 到通过 `A(−3, −20)` 和 `B(4, 17)` 的直线的距离。
8.  7.8. 计算坐标原点到由方程给出的直线的距离

    ![ $$\dfrac {x-x_0}{x_0}+\dfrac {y-y_0}{y_0}=0$$ ](img/480021_1_En_7_Chapter_TeX_IEq37.png)，其中 `x[0]`、`y[0]` 是不等于零的实数。

9.  7.9. 正方形的一条边位于直线 `x + 3y + 10 = 0` 上。如果其中一个顶点的坐标为 (−4, −4)，求该正方形的面积。
10. 7.10. 由方程 `x∕a + y∕b = 1` 和 `x∕b + y∕a = 1` 指定的直线（其中 `a`、`b ≠ 0`）在哪个点相交？
11. 7.11. 求直线 `3x + 5y − 10 = 0` 和 `− 2x + y + 4 = 0` 之间的夹角。
12. 7.12. 求参数 `λ` 和 `μ` 的值，使得直线 `λx + 6y − 2 = 0` 和 `2x + 3y − μ = 0`：
    1.  (1) 恰好有一个公共点，



## 7.13

计算由方程 `Ax + By + C = 0` 和 `Ax + By + C' = 0` 指定的平行线之间的距离，其中 `C ≠ C'`。

## 7.14

在什么条件下，直线 `A[1]x + B[1]y + C[1] = 0`、`A[2]x + B[2]y + C[2] = 0`、…、`A[n]x + B[n]y + C[n] = 0` 交于一点？

## 7.15

直线 `L` 通过点 `T(x[0], y[0])`，与横轴夹角为 `α`。写出直线 `L*` 的方程，该直线通过同一点 `T[0]`，与直线 `L` 的夹角为 `Δα`。

## 7.16

三角形的三边由方程 `A[i]x + B[i]y + C[i] = 0` 指定，其中 `i = 1, 2, 3`。求以下直线的方程：
1.  (a) 到第三边的中线，
2.  (b) 到第三边的高，
3.  (c) 到第三边的角平分线。

## 7.17

计算由直线 `Ax + By + C = 0` 从坐标角截得的三角形的面积。

## 7.18

求通过点 `T(x[0], y[0])` 的直线方程，该直线从坐标角截得一个面积等于 `S` 的三角形。变量 `x[0]` 和 `y[0]` 为正。

## 7.19

假设某条通过点 `T(x[0], y[0])` 的直线从坐标角截得一个直角三角形。这个三角形的最小面积是多少？变量 `x[0]` 和 `y[0]` 为正。

## 7.20

三角形的三边由方程 `α[i]x + β[i]y + γ[i] = 0` 指定，其中 `i = 1, 2, 3`。证明该三角形的面积可由以下公式计算：
$$
S=\dfrac{1}{2}\dfrac{\Delta²}{\mathrm{abs}(\Delta_1\Delta_2\Delta_3)}
$$
其中
$$
\Delta = \begin{vmatrix} \alpha_1 & \beta_1 & \gamma_1 \\ \alpha_2 & \beta_2 & \gamma_2 \\ \alpha_3 & \beta_3 & \gamma_3 \end{vmatrix}
$$
`Δ[i]` 是元素 `γ[i]` 的代数余子式，`i ∈ {1, 2, 3}`。

## 7.21

证明点 `T1`、`T2` 和 `T3` 在同一条直线上。

## 7.22

对于实参数 `a` 的哪些值，点 `T1`、`T2` 和 `T3` 在同一条直线上？

## 7.23

已知三角形坐标：`A(1, -1)`、`B(2, 4)`、`C(-8, -1)`。建立通过顶点 `A` 且平行于边 `BC` 的直线方程。

## 7.24

已知三角形坐标：`A(-2, 0)`、`B(2, 3)`、`C(-1, -1)`。建立通过顶点 `B` 且平行于边 `AC` 的直线方程。

## 7.25

已知点 `N` 位于纵轴上，且该点到 `N'(-2, -5/2)` 的距离等于 `d = 2√2`。求点 `N` 的坐标。

## 7.26

已知三角形面积 `S = 6`，且其两个顶点坐标为 `(1, 1)` 和 `(-2, -3)`。求第三个顶点的坐标，如果该顶点位于横轴上。

## 7.27

已知三角形面积 `S = 10`，且其两个顶点坐标为 `(-2, 3)` 和 `(-7, -1)`。求第三个顶点的坐标，如果该顶点位于纵轴上。

## 7.28

求点 `(2, -13)` 在通过点 `(0, 2)` 和 `(2, -8)` 的直线上的投影。

## 7.29

求点 `(a, a)` 在通过点 `(1, 2a)` 和 `(2, 3a)` 的直线上的投影，其中 `a` 是任意实数。

## 7.30

编写一个 Python 程序，根据线段端点坐标确定它位于哪个坐标象限。与第 287 页的示例 7.5 的解法不同，考虑所有可能的情况，包括线段端点可能属于坐标轴的情况。

## 答案与解答

### 7.1

*答案：* `(1, 2)`。

### 7.2

*答案：* `(-5/2, -1/2)`、`(-30/19, 78/19)`、`(15, -18)`。

### 7.3

*解答。*

让我们使用通过两个给定点的直线方程 (7.12)：
$$
\dfrac{y-y_1}{y_2-y_1}=\dfrac{x-x_1}{x_2-x_1}
$$
将题目陈述中的点坐标代入，我们得到三角形各边的方程：
$$
2x+y-6=0,\quad 2x+5y+10=0,\quad 10x+21y+66=0
$$

### 7.4

*解答。*

将三角形顶点 `(x[1], y[1])`、`(x[2], y[2])` 和 `(x[3], y[3])` 分别记为 `A[1]`、`A[2]` 和 `A[3]`。

众所周知（见第 262 页），任意三角形的面积可以表示为向量积 `A[1]A[2] × A[1]A[3]` 模的一半：
$$
S= \dfrac{1}{2}|\overrightarrow{A_1A_2}\times \overrightarrow{A_1A_3}|= \dfrac{1}{2} \begin{vmatrix} x_2-x_1 & y_2-y_1 \\ x_3-x_1 & y_3-y_1 \end{vmatrix}
$$
这个表达式可以改写为等价形式：
$$
S= \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} x_1 & y_1 & 1 \\ x_2 & y_2 & 1 \\ x_3 & y_3 & 1 \end{vmatrix}
$$
因此，公式 (7.44) 得证。它意味着*三点共线的充要条件是相应的三阶行列式等于零*。

### 7.5

*解答。*

求解方程组：
$$
\left\{ \begin{array}{rcl} x+y+1 & = & 0,\\ x+2y-3 & = & 0;\\ \end{array} \right .\quad \left\{ \begin{array}{rcl} x+y+1 & = & 0,\\ 4x-3y-2 & = & 0;\ \end{array} \right .\quad \left\{ \begin{array}{rcl} x+2y-3 & = & 0,\\ 4x-3y-2 & = & 0,\\ \end{array} \right .
$$
我们得到三角形顶点的坐标：`(-5, 4)`、`(-1/7, -6/7)`、`(13/11, 10/11)`。

如问题 **7.4** 所示，顶点坐标分别为 `(x[1], y[1])`、`(x[2], y[2])` 和 `(x[3], y[3])` 的任意三角形 `A[1]A[2]A[3]` 的面积等于：
$$
S= \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} x_1 & y_1 & 1 \\ x_2 & y_2 & 1 \\ x_3 & y_3 & 1 \end{vmatrix}
$$
在我们的情况下，
$$
S= \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} -5 & 4 & 1 \\ -1/7 & -6/7 & 1 \\ 13/11 & 10/11 & 1 \end{vmatrix}=\dfrac{1}{2}\mathrm{abs}\left(\dfrac{1156}{77}\right)=\dfrac{578}{77}
$$

*注。* 有关一般解法，请参见问题 **7.20**。

### 7.6

*解答。*



线段端点为(`x`[1], `y`[1])和(`x`[2], `y`[2])，其中点的横坐标和纵坐标分别由公式 `x`[`m`] = (`x`[1] + `x`[2])∕2 和 `x`[`m`] = (`y`[1] + `y`[2])∕2 确定。

求各边中点：(5∕2, −1∕2), (7∕2, 4), (5, 3∕2)。

然后，我们应用公式 (7.12)，得到三角形 `ABC` 的中线方程如下：
![ $$\displaystyle \begin{aligned} x+8y-17=0,\quad 14x+y-53=0,\quad 13x-7y-36=0\. \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equj.png)

## 7.7

*解。*

通过点 (−3, −20) 和 (4, 17) 的直线的一般方程为 37`x` − 7`y` − 29 = 0。

我们求该直线的法线方程。归一化乘子 (7.32) 等于
![ $$\displaystyle \begin{aligned} \mu =-\dfrac{1}{\sqrt{37²+7²}}\mathrm{sgn}(-29)=\dfrac{1}{\sqrt{1418}}. \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equk.png)
因此，法线形式的方程为
![ $$\displaystyle \begin{aligned} \dfrac{37}{\sqrt{1418}}x-\dfrac{7}{\sqrt{1418}}y-\dfrac{29}{\sqrt{1418}}=0, \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equl.png)
点 `T`(1, 7) 到该直线的偏差等于
![ $$\displaystyle \begin{aligned} \delta = \dfrac{37}{\sqrt{1418}}\cdot 1 - \dfrac{7}{\sqrt{1418}}\cdot 7 - \dfrac{29}{\sqrt{1418}} = -\dfrac{41}{\sqrt{1418}}. \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equm.png)

因此，所求距离等于 ![ $$\dfrac {41}{\sqrt {1418}}$$ ](img/480021_1_En_7_Chapter_TeX_IEq41.png)。

## 7.8

*解。*

将直线方程化为法线形式。

归一化乘子等于
![ $$\displaystyle \begin{aligned} \mu =-\dfrac{1}{\sqrt{x_0²+y_0²}}\mathrm{sgn}(-2x_0y_0)=\dfrac{1}{\sqrt{x_0²+y_0²}}\mathrm{sgn}(x_0y_0), \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equn.png)
因此，直线方程可以写成以下形式：
![ $$\displaystyle \begin{aligned} \left(\dfrac{x_0}{\sqrt{x_0²+y_0²}}x+\dfrac{y_0}{\sqrt{x_0²+y_0²}}y-2\dfrac{x_0y_0}{\sqrt{x_0²+y_0²}} \right)\mathrm{sgn}(x_0y_0)=0\. \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equo.png)
计算到坐标原点 (0, 0) 的偏差：
![ $$\displaystyle \begin{aligned} \delta = -2\dfrac{x_0y_0}{\sqrt{x_0²+y_0²}}\mathrm{sgn}(x_0y_0). \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equp.png)

坐标原点到该直线的距离等于偏差的绝对值：![ $$\dfrac {2\,\mathrm{abs}(x_0y_0)}{\sqrt {x_0²+y_0²}}$$ ](img/480021_1_En_7_Chapter_TeX_IEq42.png)。

## 7.9

*解。*

点 (−4, −4) 到直线 ![ $$-\dfrac {1}{\sqrt {10}}x-\dfrac {3}{\sqrt {10}}y-\dfrac {10}{\sqrt {10}}=0$$ ](img/480021_1_En_7_Chapter_TeX_IEq43.png) 的偏差等于 ![ $$\delta = -3\sqrt {\dfrac {2}{5}}$$ ](img/480021_1_En_7_Chapter_TeX_IEq44.png)。

因此，该点到此直线的距离等于 ![ $$d=3\sqrt {\dfrac {2}{5}}$$ ](img/480021_1_En_7_Chapter_TeX_IEq45.png)；它与正方形的边长相等。

正方形的面积为 `S` = `d`² = 18∕5。

## 7.10

*解。*

方程组：
![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x/a + y/b &amp; = &amp; 1,\\ x/b + y/a &amp; = &amp; 1,\\ \end{array} \right . \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equq.png)

对于 `a`, `b` ≠ 0，有唯一解 `x` = `y` = `ab`∕(`a` + `b`)。

因此，两直线相交于点 ![ $$\Big (\dfrac {ab}{a+b},\dfrac {ab}{a+b}\Big )$$ ](img/480021_1_En_7_Chapter_TeX_IEq46.png)。

## 7.11

*解。*

使用公式 (7.19) 来求一般形式指定的两直线夹角的正切值。将 `A`[1] = 3, `B`[1] = 5, `A`[2] = −2 和 `B`[2] = 1 代入，我们得到
![ $$\displaystyle \begin{aligned} \tan \alpha = \dfrac{A_2B_1-A_1B_2}{A_1A_2+B_1B_2} = 13\. \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equr.png)

因此，两直线的夹角为 ![ $$\alpha =\arctan 13$$ ](img/480021_1_En_7_Chapter_TeX_IEq47.png)。

## 7.12

*解。*

考虑方程组：
![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} \lambda x + 6y &amp; = &amp; 2,\\ 2x + 3y &amp; = &amp; \mu .\\ \end{array} \right . \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equs.png)
使用加边子式法（见第 64 页），我们求系统矩阵和增广矩阵的秩：
![ $$\displaystyle \begin{aligned} \mathrm{rk} \begin{bmatrix} \lambda &amp; 6\\ 2 &amp; 3 \end{bmatrix} = \begin{cases} 1,\text{ if }\lambda = 4,\\ 2,\text{ if }\lambda \neq 4; \end{cases} \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equt.png)
![ $$\displaystyle \begin{aligned} \mathrm{rk}\, \begin{bmatrix} \lambda &amp; 6 &amp; 2\\ 2 &amp; 3 &amp; \mu \end{bmatrix} = \mathrm{rk}\, \begin{bmatrix} 1 &amp; 6 &amp; 2\\ 0 &amp; 0 &amp; \mu -4 \end{bmatrix}= \begin{cases} 1,\text{ if }\mu = 1,\\ 2,\text{ if }\mu \neq 1\. \end{cases} \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equu.png)
因此：

1.  (a)

    当 `λ` ≠ 4, `μ` ≠ 1 时，方程组有唯一解，两直线恰好相交于一点；

2.  (b)

    当 `λ` = 4, `μ` = 1 时，方程组有无穷多解，两直线重合；

3.  (c)

    当 `λ` = 4, `μ` ≠ 1 时，方程组无解，两直线平行。

## 7.13

*解。*

求每条直线到坐标原点的偏差：
![ $$\displaystyle \begin{aligned} \delta _1 = -\dfrac{1}{\sqrt{A²+B²}}C\mathrm{sgn}(C), \delta _2 = -\dfrac{1}{\sqrt{A²+B²}}C'\mathrm{sgn}\big(C'\big). \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equv.png)
那么，容易看出，平行平面之间的距离 `d` 等于偏差之差的绝对值：
![ $$\displaystyle \begin{aligned} d &amp;= \mathrm{abs}(\delta _1-\delta _2) = \mathrm{abs} \left( -\dfrac{1}{\sqrt{A²+B²}}C\mathrm{sgn}(C)+\dfrac{1}{\sqrt{A²+B²}}C'\mathrm{sgn}\big(C'\big) \right)\\&amp;=\dfrac{\mathrm{abs}(C'-C)}{\sqrt{A²+B²}}. \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equw.png)

## 7.14

*答案：* `n` 条直线交于一点的判据是两个矩阵的秩相等：
![../images/480021_1_En_7_Chapter/480021_1_En_7_Equx_HTML.png](img/480021_1_En_7_Equx_HTML.png)

## 7.15

*解。*

通过点 `T`(`x`[0], `y`[0]) 的直线 `L`^∗ 的方程为 `y` − `y`[0] = `k`(`x` − `x`[0])。在此方程中，`k` 是未知的斜率。

为了求 `k` 的值，我们利用其性质：![ $$k=\tan \alpha ^*$$ ](img/480021_1_En_7_Chapter_TeX_IEq48.png)，其中 `α`^∗ 是 `L`^∗ 相对于横轴的倾斜角。



由于 `L` ^∗ 与直线 `L` 成 Δ`α` 角，因此出现两种可能：`α` ^∗ = `α` − Δ`α` 和 `α` ^∗ = `α` +  Δ`α`。将这些方程写成统一等式的形式：
![ $$\displaystyle \begin{aligned} \alpha ^*=\alpha \pm \Delta \alpha . \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equy.png)
根据第 412 页两角和与差的正切公式（[B.​13](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ13)）和（[B.​14](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ14)），我们有
![ $$\displaystyle \begin{aligned} k=\tan (\alpha \pm \Delta \alpha ) = \dfrac{\tan \alpha \pm \tan \Delta \alpha }{1\mp \tan \Delta \alpha \tan \alpha }. \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equz.png)
我们最终得到直线 `L` ^∗ 的方程：
![ $$\displaystyle \begin{aligned} y-y_0 = \dfrac{\tan \alpha \pm \tan \Delta \alpha }{1\mp \tan \Delta \alpha \tan \alpha }(x-x_0). \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equaa.png)

## 7.16 答案：

### (a)
![ $$(A_1x+B_1y+C_1) \begin {vmatrix} A_2 &amp; B_2\\ A_3 &amp; B_3 \end {vmatrix}= (A_2x+B_2y+C_2) \begin {vmatrix} A_3 &amp; B_3\\ A_1 &amp; B_1 \end {vmatrix}$$ ](img/480021_1_En_7_Chapter_TeX_IEq49.png);

### (b)
(`A` [1] `x` + `B` [1] `y` + `C` [1])(`A` [2] `A` [3] + `B` [2] `B` [3]) = (`A` [2] `x` + `B` [2] `y` + `C` [2])(`A` [1] `A` [3] + `B` [1] `B` [3]);

### (c)
![ $$\dfrac {A_1x+B_1y+C_1}{\sqrt {A_1²+B_1²}}=-s\dfrac {A_2x+B_2y+C_2}{\sqrt {A_2²+B_2²}}$$ ](img/480021_1_En_7_Chapter_TeX_IEq50.png),

其中
![ $$ s= \mathrm{sgn} \left ( \begin {vmatrix} A_1 &amp; B_1\\ A_3 &amp; B_3 \end {vmatrix} \begin {vmatrix} A_2 &amp; B_2\\ A_3 &amp; B_3 \end {vmatrix} \right )$$ ](img/480021_1_En_7_Chapter_TeX_IEq51.png).

## 7.17

*解答。*

设直线 `Ax` + `By` + `C` = 0 与坐标轴的交点为 `P`(`x` [0], 0) 和 `Q`(0, `y` [0])，其中
![ $$x_0 = -\dfrac {C}{A}$$ ](img/480021_1_En_7_Chapter_TeX_IEq52.png),
![ $$y_0=-\dfrac {C}{B}$$ ](img/480021_1_En_7_Chapter_TeX_IEq53.png).
坐标 `x` [0] 和 `y` [0] 的绝对值分别等于直角三角形 `POQ` 位于 `Ox` 和 `Oy` 轴上的直角边长度。该三角形的面积等于两直角边乘积的一半：
![ $$\displaystyle \begin{aligned} S = \dfrac{1}{2}x_0y_0 = \dfrac{1}{2}\left(-\dfrac{C}{A}\right)\left(-\dfrac{C}{B}\right) = \dfrac{C²}{2AB}. \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equab.png)

## 7.18

*解答。*

写出通过点 (`x` [0], `y` [0]) 的直线方程：`y` − `y` [0] = `k`(`x` − `x` [0])，其中 `k` < `∞` 是斜率。

`k` →`∞` 的情况无需单独考虑，因为此时直线不会从象限角中截取三角形。

求直线与坐标轴的交点坐标：

与 `Ox` 轴的交点：`y` = 0, − `y` [0] = `k`(`x` ^∗− `x` [0]),
![ $$x^*=x_0-\dfrac {y_0}{k}$$ ](img/480021_1_En_7_Chapter_TeX_IEq54.png),
其中 `abs`(`x` ^∗) 是位于 `Ox` 轴上的直角边长度；

与 `Oy` 轴的交点：`x` = 0, `y` ^∗− `y` [0] = −`kx` [0], `y` ^∗ = `y` [0] − `kx` [0], 其中 `abs`(`y` ^∗) 是位于 `Oy` 轴上的直角边长度。

此类三角形的面积等于两直角边乘积的一半：
![ $$S=\dfrac {1}{2}\mathrm{abs}(x^*y^*)$$ ](img/480021_1_En_7_Chapter_TeX_IEq55.png),
![ $$S=\dfrac {1}{2}\big (x_0 - \dfrac {y_0}{k}\big )(y_0-kx_0)=\dfrac {1}{2}\mathrm{abs}\big (\dfrac {(y_0-kx_0)^{2}}{-k}\big )$$ ](img/480021_1_En_7_Chapter_TeX_IEq56.png).

让我们用变量 `k` 表示：

![ $$k^{2}x_0^{2}-2k(x_0y_0-S)+y_0²=0$$ ](img/480021_1_En_7_Chapter_TeX_IEq57.png).
该二次方程的解给出 `k` 的两个可能值：

![ $$k_{1,2} = \dfrac {x_0y_0-S\pm \sqrt {S(S-2x_0y_0)}}{x_0²}$$ ](img/480021_1_En_7_Chapter_TeX_IEq58.png).

我们得到所求的直线方程：
![ $$\displaystyle \begin{aligned} y-y_0 = \left (\dfrac{x_0y_0-S\pm \sqrt{S(S-2x_0y_0)}}{x_0²}\right )(x-x_0). \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equac.png)

## 7.19

*解答。*

如前一个问题所示，三角形面积 `S` 依赖于直线斜率 `k`，关系如下：
![ $$S(k)=\dfrac {1}{2}\mathrm{abs}\Big (\dfrac {(y_0-kx_0)^{2}}{-k}\Big )$$ ](img/480021_1_En_7_Chapter_TeX_IEq59.png).

对于坐标 `x` [0] 和 `y` [0] 均为正的点 `T`(`x` [0], `y` [0])，满足 `k` < 0，即此时直线与 `Ox` 轴形成钝角。

为了找到函数的最小值，我们计算导数等于零的点：
![ $$\dfrac {d\,S(k)}{d\,k}=\dfrac {y_0²-k²x_0²}{k²}$$ ](img/480021_1_En_7_Chapter_TeX_IEq60.png).

满足 `k` < 0 条件的值为
![ $$k^*=-\dfrac {y_0}{x_0}$$ ](img/480021_1_En_7_Chapter_TeX_IEq61.png).
点 `k` ^∗ 是极小值点，因为二阶导数为
![ $$\dfrac {d²\,S(k^*)}{d\,k}=-\dfrac {2y_0²}{(k^*)³}&gt;0$$ ](img/480021_1_En_7_Chapter_TeX_IEq62.png).

因此，三角形面积的最小值为
![ $$\displaystyle \begin{aligned} S_{\text{min}}=S(k^*)=2x_0y_0\. \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equad.png)

## 7.20

*解答。*

计算直线对的交点坐标。考虑到三角形面积可以表示为从两侧形成的向量的向量形式的模的一半，我们得到
![ $$\displaystyle \begin{aligned} S&amp;=\dfrac{\beta _1\gamma _2-\beta _2\gamma _1}{\alpha _1\beta _2-\alpha _2\beta _1} \left( \dfrac{\alpha _2\gamma _3-\alpha _3\gamma _2}{\alpha _3\beta _2-\alpha _2\beta _3}- \dfrac{\alpha _3\gamma _1-\alpha _1\gamma _3}{\alpha _1\beta _3-\alpha _3\beta _1}\right)\\&amp;\quad + \dfrac{\beta _2\gamma _3-\beta _3\gamma _2}{\alpha _2\beta _3-\alpha _3\beta _2} \left( \dfrac{\alpha _3\gamma _1-\alpha _1\gamma _3}{\alpha _1\beta _3-\alpha _3\beta _1}- \dfrac{\alpha _1\gamma _2-\alpha _2\gamma _1}{\alpha _2\beta _1-\alpha _1\beta _2}\right)\\&amp;\quad + \dfrac{\beta _3\gamma _1-\beta _1\gamma _3}{\alpha _3\beta _1-\alpha _1\beta _3} \left( \dfrac{\alpha _1\gamma _2-\alpha _2\gamma _1}{\alpha _2\beta _1-\alpha _1\beta _2}- \dfrac{\alpha _2\gamma _3-\alpha _3\gamma _2}{\alpha _3\beta _2-\alpha _2\beta _3} \right). \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equae.png)
将分数通分。经过简单但有些繁琐的代数变换，我们得到公式：
![ $$\displaystyle \begin{aligned} S= \dfrac{(\alpha _1(\beta _2\gamma _3-\beta _3\gamma _2)+\alpha _2(\beta _3\gamma _1-\beta _1\gamma _3)+\alpha _3(\beta _1\gamma _2-\beta _2\gamma _1))²}{(\alpha _1\beta _2-\alpha _2\beta _1)(\alpha _2\beta _3-\alpha _3\beta _2)(\alpha _3\beta _1-\alpha _1\beta _3)}. \end{aligned}$$ ](img/480021_1_En_7_Chapter_TeX_Equaf.png)
容易看出，得到的表达式可以表示为
![ $$\displaystyle \begin{aligned} S=\dfrac{1}{2}\dfrac{\Delta ²}{\mathrm{abs}(\Delta _1\Delta _2\Delta _3)}, \end{aligned} $$ ](img/480021_1_En_7_Chapter_TeX_Equag.png)



其中 $\Delta = \begin{vmatrix} \alpha_1 & \beta_1 & \gamma_1 \\ \alpha_2 & \beta_2 & \gamma_2 \\ \alpha_3 & \beta_3 & \gamma_3 \end{vmatrix}$，$\Delta_i$ 是元素 $\gamma_i$ 的代数余子式，$i \in \{1, 2, 3\}$。

## 7.21

**解答。**

让我们过点 $T_1$ 和 $T_2$ 作一条直线（参见公式 (7.12)）。该直线的斜率为 $k = 1/2$。那么，直线 $T_1T_3$ 的斜率为 $k' = 1/2$。由于 $k = k'$，因此点 $T_1$、$T_2$ 和 $T_3$ 位于同一条直线上。

## 7.22

**解答。**

### 第一种方法

设过三点 $T_1$、$T_2$ 和 $T_3$ 的直线方程为 $y = kx + b$。将每个点的坐标代入直线方程，我们得到关于未知变量 $k$ 和 $b$ 的方程组：

$$
\left \{ \begin{array}{rcl} b & = & 1,\\ ak + b & = & 2,\\ 3k + b & = & a.\\ \end{array} \right .
$$

该方程组有确定解（即解唯一）的条件导出二次方程 $a² - a - 3 = 0$。

因此，当参数 $a$ 取两个值 $a_{1}=\dfrac {1}{2}(1+\sqrt {13})$ 和 $a_{2}=\dfrac {1}{2}(1-\sqrt {13})$ 时，点 $T_1$、$T_2$ 和 $T_3$ 位于同一条直线上。

### 第二种方法

让我们使用问题 7.4 中公式 (7.44) 的推论：三点共线的判据是三阶行列式等于零：

$$
\begin{vmatrix} 0 & 1 & 1\\ a & 2 & 1\\ 3 & a & 1 \end{vmatrix} = 0.
$$

得到的方程有两个根：$a_{1,2}=\dfrac {1}{2}(1\pm \sqrt {13})$。

**注。** 三点 $T_1$、$T_2$ 和 $T_3$ 共线的充要条件是向量 $\overrightarrow {T_1T_2}$ 和 $\overrightarrow {T_1T_3}$ 共线。基于此，还存在另一种解题方法，即检查向量积 $\overrightarrow {T_1T_2}\times \overrightarrow {T_1T_3}$ 是否等于零。当然，不同的解法会得到相同的结果。

## 7.23

**解答。**

所求直线的斜率与直线 $BC$ 的斜率相同。直线 $BC$ 的方程为 $y=\dfrac {1}{2}x+3$（参见公式 (7.12)）。然后，使用过给定点的直线公式 (7.10)：

$$
y-y_1 = k(x-x_1), \tag{7.46}
$$

其中 $k=\dfrac {1}{2}$，$x_1 = 1$，$y_1 = -1$。

代入数值，我们得到过顶点 $A$ 且平行于边 $BC$ 的直线方程：$x - 2y - 3 = 0$。

## 7.24

**答案：** $x + y - 5 = 0$。

## 7.25

**解答。**

由于点 $N$ 位于纵轴上，其坐标为 $(0, y)$，其中 $y$ 是未知值。点 $N$ 和 $N'$ 之间的距离 $d$ 等于

$$
d = \sqrt{(0-(-2))²+(y-(-5/2))²}=\sqrt{4+(y+5/2)²}.
$$

因此，我们得到关于变量 $y$ 的方程：

$$
\sqrt{(0-(-2))²+(y-(-5/2))²} = 2\sqrt{2},
$$

其解为 $y_1 = -1/2$ 和 $y_2 = -9/2$。因此，点 $N$ 的坐标为 $(0, -1/2)$ 或 $(0, -9/2)$。

## 7.26

**解答。**

根据由顶点坐标 $(1, 1)$、$(-2, -3)$ 和 $(x, 0)$ 表示的三角形面积公式（参见第 290 页的 (7.44)），我们得到 $S = \text{abs}(4x - 1)$。

根据题意，$S = 6$，因此 $\text{abs}(4x - 1) = 13/4$。

因此，三角形顶点的坐标为 $(-5/4, 0)$ 或 $(7/4, 0)$。

## 7.27

**解答。**

第三个顶点的坐标为 $(0, y)$。

三角形的面积等于

$$
S = \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} -2 & 3 & 1 \\ -7 & -1 & 1 \\ 0 & y & 1 \end{vmatrix} = \dfrac{1}{2}\mathrm{abs}(23-5y)=10,
$$

因此 $y = 13/5$ 或 $y = 33/5$。

三角形第三个顶点的坐标为 $(0, 13/5)$ 或 $(0, 33/5)$。

## 7.28

**解答。**

设 $A(0, 2)$，$B(2, -8)$。所求的点投影为 $K(2, -13)$。

点的投影是到直线 $AB$ 的垂足。那么，直线 $AB$ 和从点 $K$ 引出的垂线满足正交性质：$k_1 \cdot k_2 = -1$。

写出关于直线 $AB$ 的系数 $k_1$ 和 $b_1$ 的方程组：

$$
\left \{ \begin{array}{rcl} 2 & = & b_1,\\ 8 & = & 2k_1 + b_1,\\ \end{array} \right .
$$

由此方程组，我们得到 $b_1 = 2$，$k_1 = -5$。那么，$k_2 = 1/5$。

将 $k_2$ 代入从点 $K$ 引出的垂线方程：

$-13 = 2 \cdot 1/5 + b_2$，因此 $b_2 = -67/5$。

计算两直线交点 $(x_0, y_0)$ 的坐标：

$1/5x_0 - 67/5 = -5x_0 + 2$，$x_0 = 77/26$，$y_0 = -333/26$。

## 7.29

**解答。**

设 $A(1, 2a)$，$B(2, 3a)$，$K(a, a)$。

点的投影是到直线 $AB$ 的垂足。那么，直线 $AB$ 和从点 $K$ 引出的垂线满足等式：$k_1 \cdot k_2 = -1$。

写出关于直线 $AB$ 的系数 $k_1$ 和 $b_1$ 的方程组：

$$
\left \{ \begin{array}{rcl} 2a & = & k_1 + b_1,\\ 3a & = & 2k_1 + b_1.\\ \end{array} \right .
$$

由此方程组，我们得到 $b_1 = a$，$k_1 = a$。那么，$k_2 = -1/a$。

将 $k_2$ 代入从点 $K$ 引出的垂线方程：

$a = a(-1/a) + b_2$，因此 $b_2 = a + 1$。

点 $K$ 的投影坐标满足方程：

$ax_0 + a = -1/ax_0 + b_2$，$ax_0 + a = -x_0/a + a + 1$，$x_0(a + 1/a) = 1$，$x_0= \dfrac {a}{a²+1}$。

让我们表示投影的纵坐标：$y_0 = -\dfrac {1}{a²+1}+a+1 = a+\dfrac {a}{a²+1}$。

所求投影的坐标为 $\left (\dfrac {a}{a²+1}, a+\dfrac {a}{a²+1}\right )$。

## 7.30

**解答。**



建议的解决方案通常重复了示例 7.5 中讨论的方法。请注意，为了研究线段端点与坐标轴相互位置的所有可能情况，额外使用了整型变量 `neighbor`。它在图 7.8 所示的线段定位中起着重要作用。这里，线段的一个端点，即 `P[2]`，位于坐标轴上，变量 `neighbor` 中将写入从 `P[2]` 的小邻域出发的线段所指向的象限编号。

![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig8_HTML.png](img/480021_1_En_7_Fig8_HTML.png)

图 7.8

针对问题 **7.30**。线段 `P[1]P[2]` 位于第二和第三象限，`get_quadrant(p1) = 3`，`get_quadrant(p2) = 0`，`neighbor = 2`

执行完所有检查后，答案中将写入线段点所在象限的编号。

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

def get_quadrant(p):
    if p.x > 0 and p.y > 0:
        return 1
    elif p.x < 0 and p.y > 0:
        return 2
    elif p.x < 0 and p.y < 0:
        return 3
    elif p.x > 0 and p.y < 0:
        return 4
    else:
        return 0

def get_quadrants_general(p1, p2):
    p1_quad = get_quadrant(p1)
    p2_quad = get_quadrant(p2)
    is_adjacent = abs(p1_quad - p2_quad) % 2 == 1

    if p1_quad == 0 and p2_quad == 0:
        mid = Point((p1.x + p2.x) / 2, (p1.y + p2.y) / 2)
        mid_quad = get_quadrant(mid)
        return [] if mid_quad == 0 else [mid_quad]
    elif p1_quad == 0:
        if p1.x * p2.x < 0:
            neighbour = 3 - p2_quad \
                if p2_quad <= 2 else 7 - p2_quad
            return [p2_quad, neighbour]
        if p1.y * p2.y < 0:
            neighbour = 5 - p2_quad
            return [p2_quad, neighbour]
        return [p2_quad]
    elif p2_quad == 0:
        if p1.x * p2.x < 0:
            neighbour = 3 - p1_quad if p1_quad <= 2 \
                else 7 - p1_quad
            return [p1_quad, neighbour]
        if p1.y * p2.y < 0:
            neighbour = 7 - p1_quad
            return [p1_quad, neighbour]
        return [p1_quad]
    elif is_adjacent:
        return [p1_quad, p2_quad]
    elif p1_quad == p2_quad:
        return [p1_quad]
    else:
        b = (p1.y * p2.x - p1.x * p2.y) \
            / (p2.x - p1.x)
        if b == 0:
            return [p1_quad, p2_quad]
        elif p1_quad == 1 or p2_quad == 3:
            quadrant = 2 if b > 0 else 4
            return [p1_quad, p2_quad, quadrant]
        else:
            quadrant = 1 if b > 0 else 3
            return [p1_quad, p2_quad, quadrant]
```

脚注 1© Springer Nature Switzerland AG 2021 S. Kurgalin, S. Borzunov Algebra and Geometry with Python [`doi.org/10.1007/978-3-030-61541-3_8`](https://doi.org/10.1007/978-3-030-61541-3_8)

# 8. 空间平面方程

Sergei Kurgalin^(1) and Sergei Borzunov^(1)

(1) Digital Technologies Department, Voronezh State University, Voronezh, Russia

## 8.1 垂直于给定向量并通过给定点的平面方程

假设已知平面 `π` 垂直于向量 `n = (A, B, C)` 并通过点 `T0`。在平面 `π` 上任取一点 `T(x, y, z)`。向量 `$$\overrightarrow {T_0T}$$` 属于平面 `π`。根据平面 `π` 的法向量 `n` 的正交性条件，可得向量

![ $$\displaystyle \begin{aligned} \overrightarrow{T_0T}=(x-x_0,y-y_0,z-z_0) \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ1.png)

(8.1)

与向量 `n` 正交。根据正交向量的标量积性质，我们可以写出

![ $$\displaystyle \begin{aligned} \boldsymbol{n} \cdot \overrightarrow{T_0T} = 0\. \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ2.png)

(8.2)

这个方程被称为**平面的向量方程** [8]。

改写为坐标形式

![ $$\displaystyle \begin{aligned} A(x-x_0)+B(y-y_0)+C(z-z_0) = 0,{} \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ3.png)

(8.3)

这个方程被称为**垂直于向量** `n = (A, B, C)` **并通过点** `T0` **的平面方程**。

## 8.2 平面的一般方程

一次方程

![ $$\displaystyle \begin{aligned} Ax+By+Cz+D=0, {} \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ4.png)

(8.4)

其中 `A`、`B`、`C` 和 `D` 是任意实常数，且系数 `A`、`B` 和 `C` 中至少有一个不为零，被称为**平面的一般方程**。

如果一般方程 (8.4) 的所有系数都不为零，则称为**完全的**。如果上述系数中至少有一个等于零，则称为**不完全的**。

考虑不完全方程的可能类型。

1.  (1) 如果 `D = 0`，则方程 `Ax + By + Cz = 0` 确定通过坐标原点的平面。

2.  (2) 如果 `A = 0`，则方程 `By + Cz + D = 0` 确定平行于 `Ox` 轴的平面，因为该平面的法向量 `n = (0, B, C)` 垂直于 `Ox` 轴。

3.  (3) 如果 `B = 0`，则方程 `Ax + Cz + D = 0` 确定平行于 `Oy` 轴的平面，因为其法向量 `n = (A, 0, C)` 垂直于 `Oy` 轴。

4.  (4) 如果 `C = 0`，则方程 `Ax + By + D = 0` 确定平行于 `Oz` 轴的平面，因为对于该轴，坐标为 `(A, B, 0)` 的法向量是垂直的。

5.  (5) 如果 `A = B = 0`，则方程 `Cz + D = 0` 确定平行于坐标平面 `xOy` 的平面。

6.  (6) 如果 `A = 0` 且 `C = 0`，则方程 `By + D = 0` 确定平行于坐标平面 `xOz` 的平面。

7.  (7) 如果 `B = 0` 且 `C = 0`，则方程 `Ax + D = 0` 确定平行于坐标平面 `yOz` 的平面。

8.  (8) 如果 `A = 0`、`B = 0` 且 `D = 0`，则平面方程 `Cz = 0` 确定坐标平面 `xOy`。

9.  (9) 如果 `A = 0`、`C = 0` 且 `D = 0`，则平面方程 `By = 0` 确定坐标平面 `xOz`。

10. (10) 如果 `B = 0`、`C = 0` 且 `D = 0`，则平面方程 `Ax = 0` 确定坐标平面 `yOz`。

## 8.3 平面方程的截距式

考虑平面的一般方程 `Ax + By + Cz + D = 0`。



假设所有系数 *A*、*B*、*C* 和 *D* 均不为零。那么该方程可以写成如下形式：
![ $$\displaystyle \begin{aligned} \dfrac{x}{(-D/A)}+\dfrac{y}{(-D/B)}+\dfrac{z}{(-D/C)}=1.{} \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ5.png)
(8.5)

让我们引入记号：![ $$a=-\dfrac {D}{A}$$ ](img/480021_1_En_8_Chapter_TeX_IEq3.png)、![ $$b=-\dfrac {D}{B}$$ ](img/480021_1_En_8_Chapter_TeX_IEq4.png)、![ $$c=-\dfrac {D}{C}$$ ](img/480021_1_En_8_Chapter_TeX_IEq5.png)。那么方程 (8.5) 将简化为以下形式：
![ $$\displaystyle \begin{aligned} \dfrac{x}{a}+\dfrac{y}{b}+\dfrac{z}{c}=1.{} \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ6.png)
(8.6)

这就是**平面方程的截距式**。

在方程 (8.6) 中，数字 *a*、*b* 和 *c* 具有简单的几何意义：它们的绝对值分别等于平面在坐标轴 *Ox*、*Oy* 和 *Oz* 上所截线段（截距）的长度（见图 8.1）。该平面通过点 (*a*, 0, 0)、(0, *b*, 0) 和 (0, 0, *c*)。

![../images/480021_1_En_8_Chapter/480021_1_En_8_Fig1_HTML.png](img/480021_1_En_8_Fig1_HTML.png)

图 8.1

平面在坐标轴上所截的截距

## 8.4 平面的法线方程

考虑图 8.2 所示的平面。

![../images/480021_1_En_8_Chapter/480021_1_En_8_Fig2_HTML.png](img/480021_1_En_8_Fig2_HTML.png)

图 8.2

平面法线方程的推导

假设 *p* 是向量 ![ $$\overrightarrow {OP}$$ ](img/480021_1_En_8_Chapter_TeX_IEq6.png) 的长度；*α*、*β*、*γ* 是单位向量 ***n*** 与坐标轴之间的夹角；*Q* 是平面上的任意点，其坐标为 (*x*, *y*, *z*)。

显然，向量 ![ $$\overrightarrow {OQ}$$ ](img/480021_1_En_8_Chapter_TeX_IEq7.png) 在 ***n*** 方向上的投影等于 *p*：
![ $$\displaystyle \begin{aligned} \mathrm{Pr}_{\boldsymbol{n}}\,\overrightarrow{OQ}=p, \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ7.png)
(8.7)

![ $$\displaystyle \begin{aligned} \mathrm{Pr}_{\boldsymbol{n}}\,\overrightarrow{OQ}=\dfrac{\overrightarrow{OQ}\cdot \boldsymbol{n}}{|\boldsymbol{n}|},\quad |\boldsymbol{n}|=1\. \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ8.png)
(8.8)

因此
![ $$\displaystyle \begin{aligned} \overrightarrow{OQ}\cdot \boldsymbol{n}=x\cos\alpha + y\cos\beta + z\cos\gamma = p. \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ9.png)
(8.9)

我们得到了**平面的法线方程**。变量 ![ $$\cos \alpha $$ ](img/480021_1_En_8_Chapter_TeX_IEq8.png)、![ $$\cos \beta $$ ](img/480021_1_En_8_Chapter_TeX_IEq9.png)、![ $$\cos \gamma $$ ](img/480021_1_En_8_Chapter_TeX_IEq10.png) 称为向量 ***n*** 的**方向余弦**。

取平面的一般方程
![ $$\displaystyle \begin{aligned} Ax+By+Cz+D=0,{} \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ10.png)
(8.10)

其中 *D* ≠ 0。

归一化因子由以下公式计算：
![ $$\displaystyle \begin{aligned} \mu = -\dfrac{1}{\sqrt{A²+B²+C²}}\mathrm{sgn}(D){} \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ11.png)
(8.11)

（参见公式 (7.​32)）。

如果我们将 (8.10) 乘以归一化因子 *μ*，那么结果就是平面的法线方程：
![ $$\displaystyle \begin{aligned} \mu (Ax+By+Cz+D)=0\. \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ12.png)
(8.12)

注意

如果满足条件 *D* = 0，则平面通过坐标原点，归一化因子可以取任意符号：![ $$\mu =\pm \dfrac {1}{\sqrt {A²+B²+C²}}$$ ](img/480021_1_En_8_Chapter_TeX_IEq11.png)。

## 8.5 通过指定点且平行于两个指定向量的平面方程

设平面 *π* 平行于向量 ***a*** [1] = (*k* [1], *l* [1], *m* [1]) 和 ***a*** [2] = (*k* [2], *l* [2], *m* [2])，并通过点 *T* 0。进一步，设 *T*(*x*, *y*, *z*) 是平面上的任意点。那么向量 ***a*** [1]、***a*** [2] 和 ![ $$\overrightarrow {T_0T}$$ ](img/480021_1_En_8_Chapter_TeX_IEq12.png) 是**共面的**。因此，
![ $$\displaystyle \begin{aligned} (\overrightarrow{T_0T}\times \boldsymbol{a}_1)\cdot \boldsymbol{a}_2=0, \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ13.png)
(8.13)

![ $$\displaystyle \begin{aligned} \begin{vmatrix} x-x_0 &amp; y-y_0 &amp; z-z_0\\ k_1 &amp; l_1 &amp; m_1\\ k_2 &amp; l_2 &amp; m_2 \end{vmatrix}=0 \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ14.png)
(8.14)

或
![ $$\displaystyle \begin{aligned} (x-x_0) \begin{vmatrix} l_1 &amp; m_1\\ l_2 &amp; m_2 \end{vmatrix}- (y-y_0) \begin{vmatrix} k_1 &amp; m_1\\ k_2 &amp; m_2 \end{vmatrix}+ (z-z_0) \begin{vmatrix} k_1 &amp; l_1\\ k_2 &amp; l_2 \end{vmatrix}=0\. \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ15.png)
(8.15)

展开二阶行列式并引入适当的记号后，我们得到平面的一般方程。

## 8.6 通过三个指定点的平面方程

给定以下点：*T* 1、*T* 2 和 *T* 3。取任意点 *T*(*x*, *y*, *z*) 并构造向量 ![ $$\overrightarrow {T_1T}$$ ](img/480021_1_En_8_Chapter_TeX_IEq13.png)、![ $$\overrightarrow {T_1T_2}$$ ](img/480021_1_En_8_Chapter_TeX_IEq14.png) 和 ![ $$\overrightarrow {T_1T_3}$$ ](img/480021_1_En_8_Chapter_TeX_IEq15.png)。它们是共面的，因此
![ $$\displaystyle \begin{aligned} \begin{vmatrix} x-x_1 &amp; y-y_1 &amp; z-z_1 \\ x_2-x_1 &amp; y_2-y_1 &amp; z_2-z_1 \\ x_3-x_1 &amp; y_3-y_1 &amp; z_3-z_1 \\ \end{vmatrix}=0\. \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ16.png)
(8.16)

得到的方程就是**通过三个指定点的平面方程**。

## 8.7 两个平面之间的夹角



考虑由以下方程指定的平面：
$$
\displaystyle \begin{aligned} A_1x+B_1y+C_1z+D_1=0, \end{aligned} \tag{8.17}
$$
$$
\displaystyle \begin{aligned} A_2x+B_2y+C_2z+D_2=0. \end{aligned} \tag{8.18}
$$
对于给定的平面，构造法向量 $\boldsymbol{n}_1 = (A_1, B_1, C_1)$ 和 $\boldsymbol{n}_2 = (A_2, B_2, C_2)$。因此，平面之间的夹角 $\omega$ 将由以下关系确定：
$$
\displaystyle \begin{aligned} \cos\omega= \dfrac{\boldsymbol{n}_1\cdot\boldsymbol{n}_2}{|\boldsymbol{n}_1||\boldsymbol{n}_2|}= \dfrac{A_1A_2+B_1B_2+C_1C_2}{\sqrt{A_1²+B_1²+C_1²}\sqrt{A_2²+B_2²+C_2²}}. \end{aligned} \tag{8.19}
$$
如果 $\boldsymbol{n}_1 \cdot \boldsymbol{n}_2 = 0$，则向量 $\boldsymbol{n}_1$ 和 $\boldsymbol{n}_2$ 正交。因此，
$$
\displaystyle \begin{aligned} A_1A_2+B_1B_2+C_1C_2=0 \mbox{ 是 }\mathbf{平面正交的条件}。 \end{aligned} \tag{8.20}
$$

但如果等式 $\dfrac {A_1}{A_2}=\dfrac {B_1}{B_2}=\dfrac {C_1}{C_2}$ 成立，则向量 $\boldsymbol{n}_1$ 和 $\boldsymbol{n}_2$ 共线，这将是**平面平行的条件**。

## 8.8 点到平面的距离

**点** $T_0(x_0, y_0, z_0)$ **相对于平面** $Ax + By + Cz + D = 0$ **的偏差**概念类似于关系式 (7.37) 引入：
$$
\displaystyle \begin{aligned} \delta = -\mathrm{sgn}(D)\dfrac{Ax_0+By_0+Cz_0+D}{\sqrt{A²+B²+C²}}. \end{aligned} \tag{8.21}
$$

**点** $T_0$ **到平面的距离** $d$ 被定义为偏差的绝对值 $d = \mathrm{abs}(\delta)$。

如果平面以法线形式指定，则距离 $d$ 确定为
$$
\displaystyle \begin{aligned} d=\mathrm{abs}(\cos\alpha \cdot x_0+\cos\beta \cdot y_0+\cos\gamma \cdot z_0-p), \end{aligned} \tag{8.22}
$$
其中 $\cos \alpha$, $\cos \beta$, $\cos \gamma$ 是方向余弦。

## 8.9 平面束

假设两个平面由以下方程指定：
$$
\displaystyle \begin{aligned} \begin{cases} A_1x+B_1y+C_1z+D_1=0,\\ A_2x+B_2y+C_2z+D_2=0. \end{cases} \end{aligned} \tag{8.23}
$$
如果这些平面既不平行也不重合，则它们相交于某条直线。
显然，对于任意实数常数 $\lambda$ 和 $\mu$，由方程
$$
\displaystyle \begin{aligned} \lambda(A_1x+B_1y+C_1z+D_1)+\mu (A_2x+B_2y+C_2z+D_2)=0 \end{aligned} \tag{8.24}
$$
确定的平面也将通过这条直线，因为所有满足方程 (8.23) 的点也满足方程 (8.24)。同一个方程指定了所有通过同一条直线的平面。

通过同一条直线的平面的集合称为**平面束**。

### 示例 8.1

求通过点 $T(4, -1, 2)$ 且是平面 $x + 3y - z - 5 = 0$ 和 $-2x + y + z + 4 = 0$ 的交线的平面方程。

**解**
写出平面束的方程，并调整 $\lambda$ 和 $\mu$ 使得所求平面通过点 $T$：
$$
\displaystyle \begin{aligned} \lambda (x+3y-z-5)+\mu (-2x+y+z+4)=0, \end{aligned} \tag{8.25}
$$
$$
\displaystyle \begin{aligned} \lambda (4+3\cdot(-1)-2-5)+\mu (-2\cdot 4+(-1)+2+4)=0, \end{aligned} \tag{8.26}
$$
$$
\displaystyle \begin{aligned} -6\lambda - 3\mu = 0, \end{aligned} \tag{8.27}
$$
$$
\displaystyle \begin{aligned} 2\lambda + \mu = 0. \end{aligned} \tag{8.28}
$$
例如，取值 $\lambda = 1$ 和 $\mu = -2$。在这种情况下，我们得到答案：
$$
\displaystyle \begin{aligned} (x+3y-z-5)+(-2)(-2x+y+z+4) = 0, \text{ 或 } \end{aligned} \tag{8.29}
$$
$$
\displaystyle \begin{aligned} 5x+y-3z-13 = 0. \end{aligned} \tag{8.30}
$$
$\square$

## 复习题

1.  写出垂直于指定向量并通过指定点的平面方程。
2.  定义平面的一般方程？
3.  写出平面方程的截距式。
4.  为了解决什么问题，使用平面方程的法线形式是方便的？
5.  如何计算向量 $\boldsymbol{a}$ 的方向余弦？
6.  写出通过指定点且平行于两个指定向量的平面方程。
7.  写出通过三个指定点的平面方程。
8.  如何计算两个平面之间的夹角？
9.  定义任意点相对于给定平面的偏差。
10. 什么是平面束？

## 习题

1.  8.1. 建立通过坐标原点的平面方程，如果其法向量为 $\boldsymbol{n} = (1, 2, -3)$。
2.  8.2. 建立通过点 $T(-1, 0, 2)$ 且法向量为 $\boldsymbol{n} = (-3, -2, 0)$ 的平面方程。
3.  8.3. 求通过点 $T_1(2, -1, 0)$ 和 $T_2(-5, 1, 1)$ 且平行于向量 $\boldsymbol{a} = (0, -1, -7)$ 的平面方程。
4.  8.4. 求通过点 $T_0(2, -1, 0)$ 且平行于向量 $\boldsymbol{a}_1 = (3, 5, -8)$ 和 $\boldsymbol{a}_2 = (4, 6, -7)$ 的平面方程。
5.  8.5. 求通过点 $T_0(1/2, 1/2, 1/2)$ 且平行于向量 $\boldsymbol{a}_1 = (0, 1, -1)$ 和 $\boldsymbol{a}_2 = (1, 1, 10)$ 的平面方程。
6.  8.6. 求平面 $3x + 4y + 5z - 12 = 0$ 在坐标轴上截取的线段长度。
7.  8.7. 点 $A(1, 2, 9)$ 到平面 $x + y - 2z - 17 = 0$ 的距离是多少？
8.  8.8. 平面 $-2x + 2y - z - 1 = 0$ 是否与线段 $P_1P_2$ 相交，如果线段端点坐标如下：$P_1(-5, -5, -5)$，$P_2(8, 8, 8)$？
9.  8.9. 计算由方程 $Ax + By + Cz + D = 0$ 和 $Ax + By + Cz + D' = 0$ 指定的平行平面之间的距离，其中 $D \neq D'$。
10. ∗8.10. 在什么条件下，三个平面 $A_1x + B_1y + C_1z + D_1 = 0$、$A_2x + B_2y + C_2z + D_2 = 0$ 和 $A_3x + B_3y + C_3z + D_3 = 0$ 恰好相交于一点？求出该点的坐标。
11. 8.11. 求由平面 $Ax + By + Cz + D = 0$ 从卦限角截取的四面体的体积。
12. 8.12. 在 $Oz$ 轴上找到与两个平面 $x - y + z - 10 = 0$ 和 $x + y - z + 8 = 0$ 等距的点。
13. ∗8.13.



计算一个四面体的体积，其顶点位于坐标为（`x`[1], `y`[1], `z`[1]）、（`x`[2], `y`[2], `z`[2]）、（`x`[3], `y`[3], `z`[3]）和（`x`[4], `y`[4], `z`[4]）的点上。

## 答案与解答

### 1. 8.1

*解答。*

使用公式（8.3），该公式表示通过点 `A`[0]（`x`[0], `y`[0], `z`[0]）且垂直于向量 `n` = （`n`[1], `n`[2], `n`[3]）的平面方程：

![ $$\displaystyle \begin{aligned} n_1(x-x_0)+n_2(y-y_0)+n_3(z-z_0)=0.\end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equa.png)

将点 `O`(0, 0, 0) 的坐标代入：（`x` − 0） + 2（`y` − 0） − 3（`z` − 0） = 0。因此，所求平面的方程为 `x` + 2`y` − 3`z` = 0。

### 2. 8.2

*解答。*

将点 `T`(−1, 0, 2) 的坐标和向量 `n` = (−3, −2, 0) 代入公式（8.3）；我们得到平面的方程：

![ $$\displaystyle \begin{aligned} (-3)(x-(-1))+(-2)(y-0)+0(z-2)=0,\end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equb.png)

或

![ $$\displaystyle \begin{aligned} 3x+2y+3=0\. \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equc.png)

### 3. 8.3

*解答。*

在所求平面上任取一点 `T`（`x`, `y`, `z`）。根据题意，向量 ![ $$\overrightarrow {T_1T}$$ ](img/480021_1_En_8_Chapter_TeX_IEq21.png)、![ $$\overrightarrow {T_1T_2}$$ ](img/480021_1_En_8_Chapter_TeX_IEq22.png) 和 `a` 共面，因此它们的标量三重积等于零：

![ $$\displaystyle \begin{aligned} (\overrightarrow{T_1T},\overrightarrow{T_1T_2},\boldsymbol{a}) = 0\. \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equd.png)

使用公式（6.​33）：

![ $$\displaystyle \begin{aligned} (\overrightarrow{T_1T},\overrightarrow{T_1T_2},\boldsymbol{a})= \begin{vmatrix} x-2 &amp; y+1 &amp; z \\ -7 &amp; 2 &amp; 1 \\ 0 &amp; -1 &amp; 7 \end{vmatrix} = -13x - 49y + 7z - 23 = 0\. \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Eque.png)

于是，通过点 `T`[1] 和 `T`[2] 且平行于向量 `a` 的平面方程可以表示为 13`x` + 49`y` − 7`z` + 23 = 0。

### 4. 8.4

*解答。*

考虑所求平面上的任意一点 `T`（`x`, `y`, `z`）。由于这三个向量共面，![ $$(\boldsymbol {a}_1,\boldsymbol {a}_2,\overrightarrow {T_1T})$$ ](img/480021_1_En_8_Chapter_TeX_IEq23.png) 的标量三重积等于零。

计算标量三重积，我们得到

![ $$\displaystyle \begin{aligned} (\boldsymbol{a}_1,\boldsymbol{a}_2,\overrightarrow{T_0T})= \begin{vmatrix} 3 &amp; 5 &amp; -8\\ 4 &amp; 6 &amp; -7\\ x-2 &amp; y+1 &amp; z \end{vmatrix} = 13x-11y-2z-37 = 0\. \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equf.png)

因此，通过点 `T`[0] 且平行于向量 `a`[1] 和 `a`[2] 的平面方程可以表示为 13`x` − 11`y` − 2`z` − 37 = 0。

### 5. 8.5

*解答。*

使用一个坐标为 `T`（`x`, `y`, `z`）的辅助点 `T`，类似于前一个问题的解法，我们得到

![ $$\displaystyle \begin{aligned} (\boldsymbol{a}_1,\boldsymbol{a}_2,\overrightarrow{T_0T})=0, \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equg.png)

![ $$\displaystyle \begin{aligned} \begin{vmatrix} 0 &amp; 1 &amp; -1 \\ 1 &amp; 1 &amp; 10 \\ x-\dfrac{1}{2} &amp; y-\dfrac{1}{2} &amp; z-\dfrac{1}{2} \end{vmatrix} =11x-y-z-\frac{9}{2}=0\. \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equh.png)

结果，通过点 `T`[0] 且平行于向量 `a`[1] 和 `a`[2] 的平面方程为 22`x` − 2`y` − 2`z` − 9 = 0。

### 6. 8.6

*解答。*

假设平面的一般方程 `Ax` + `By` + `Cz` + `D` = 0 已知，且 `D` ≠ 0。将方程转换为平面的截距式，方程两边除以 − `D`：

![ $$\displaystyle \begin{aligned} -\dfrac{A}{D}x-\dfrac{B}{D}y-\dfrac{C}{D}z = 1\. \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equi.png)

变量 ![ $$a=-\dfrac {D}{A}$$ ](img/480021_1_En_8_Chapter_TeX_IEq24.png)、![ $$b=-\dfrac {D}{B}$$ ](img/480021_1_En_8_Chapter_TeX_IEq25.png) 和 ![ $$c=-\dfrac {D}{C}$$ ](img/480021_1_En_8_Chapter_TeX_IEq26.png) 的绝对值分别等于平面在坐标轴 `Ox`、`Oy` 和 `Oz` 上截取的线段长度（参见公式（8.6））。

代入系数值 `A` = 3、`B` = 4、`C` = 5、`D` = −12，我们得到 `a` = 4、`b` = 3、![ $$c=\dfrac {12}{5}$$ ](img/480021_1_En_8_Chapter_TeX_IEq27.png)。

### 7. 8.7

*解答。*

将平面方程写成法线式：

![ $$\displaystyle \begin{aligned} \dfrac{1}{\sqrt{1² + 1² + (-2)²}}(x+y-2z-17)=\dfrac{1}{\sqrt6}(x+y-2z-17)=0\. \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equj.png)

将题目中给出的点的坐标代入法线方程，求出该点到平面的距离：

![ $$\displaystyle \begin{aligned} d=\mathrm{abs}\,\left(\dfrac{1}{\sqrt{6}}(1+2-18-17)\right)=\dfrac{32}{\sqrt{6}}. \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equk.png)

### 8. 8.8

*解答。*

该平面将空间分为两部分：− 2`x` + 2`y` − `z` − 1 > 0 和 − 2`x` + 2`y` − `z` − 1 < 0。如果线段的两个端点位于空间的不同部分，那么显然该线段与平面相交。将题目中给出的点的坐标代入：

![ $$\displaystyle \begin{aligned} -2\cdot(-5)+2\cdot(-5)-(-5)-1 = 4 &gt; 0, \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equl.png)

![ $$\displaystyle \begin{aligned} -2\cdot 8 + 2\cdot 8 - 8 - 1 = -9 &lt; 0\. \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equm.png)

因此，点 `P`[1] 和 `P`[2] 位于平面的两侧，线段 `P`[1] `P`[2] 与平面 − 2`x` + 2`y` − `z` − 1 = 0 相交。

### 9. 8.9

*解答。*

求每个平面相对于坐标原点的偏差：

![ $$\displaystyle \begin{aligned} \delta_1 = -\dfrac{1}{\sqrt{A²+B²+C²}}D\mathrm{sgn}(D),\quad \delta_2 = -\dfrac{1}{\sqrt{A²+B²+C²}}D'\mathrm{sgn}(D'). \end{aligned}$$ ](img/480021_1_En_8_Chapter_TeX_Equn.png)

那么平行平面之间的距离 `d` 等于这些偏差之差的绝对值：

![ $$\displaystyle \begin{aligned} \begin{array}{rcl} d &amp;\displaystyle =&amp;\displaystyle \mathrm{abs}(\delta_1-\delta_2) \\ &amp;\displaystyle = &amp;\displaystyle \mathrm{abs}\Big(-\dfrac{1}{\sqrt{A²+B²+C²}}D\mathrm{sgn}(D)+\dfrac{1}{\sqrt{A²+B²+C²}}D'\mathrm{sgn}(D')\Big) \\ &amp;\displaystyle = &amp;\displaystyle \dfrac{\mathrm{abs}(D'-D)}{\sqrt{A²+B²+C²}}. \end{array} \end{aligned} $$ ](img/480021_1_En_8_Chapter_TeX_Equ31.png)

### 10. 8.10

*答案：*



三平面交于一点的条件是其行列式不为零：
$$
\displaystyle \begin{aligned} \Delta_1 = \begin{vmatrix} A_1 & B_1 & C_1\\ A_2 & B_2 & C_2\\ A_3 & B_3 & C_3 \end{vmatrix}\neq 0. \end{aligned}
$$
这些平面的交点坐标（`x_P`、`y_P`、`z_P`）为
$$
\displaystyle \begin{aligned} x_P = -\dfrac{1}{\Delta} \begin{vmatrix} D_1 & B_1 & C_1\\ D_2 & B_2 & C_2\\ D_3 & B_3 & C_3 \end{vmatrix},\quad y_P = -\dfrac{1}{\Delta} \begin{vmatrix} A_1 & D_1 & C_1\\ A_2 & D_2 & C_2\\ A_3 & D_3 & C_3 \end{vmatrix},\quad z_P = -\dfrac{1}{\Delta} \begin{vmatrix} A_1 & B_1 & D_1\\ A_2 & B_2 & D_2\\ A_3 & B_3 & D_3 \end{vmatrix}. \end{aligned}
$$

请注意，如果 `Δ = 0` 且矩阵
$$
\begin {bmatrix}A_1 & B_1 & C_1\\ A_2 & B_2 & C_2\\ A_3 & B_3 & C_3 \end {bmatrix}
$$
的至少一个二阶子式不为零，则所有平面平行于同一条直线。但如果所有二阶子式均为零，则这些平面有一条公共直线。

## 8.11

*解答。*

转为平面方程的截距式：
$$
\displaystyle \begin{aligned} \begin{array}{l} -\dfrac{A}{D}x-\dfrac{B}{D}y-\dfrac{C}{D}z=1,\\ {} -\dfrac{D}{A}=a,\;\;-\dfrac{D}{B}=b,\;\;-\dfrac{D}{C}=c, \end{array} \end{aligned}
$$
其中 `a`、`b` 和 `c` 的模等于平面在坐标轴上截取的线段长度，这些线段与四面体的棱重合。四面体体积 `V_tetr` 与平行六面体体积 `V_par` 的关系如下：
$$
\displaystyle \begin{aligned} V_{\text{tetr}}=\dfrac{1}{6}V_{\text{par}},\text{ 其中 }V_{\text{par}}=\mathrm{abs}(abc). \end{aligned}
$$
代入 `a`、`b` 和 `c` 的值：
$$
\displaystyle \beginaligned} V_{\text{tetr}}=\dfrac{1}{6}\mathrm{abs}\left(\dfrac{D³}{A B C}\right). \end{aligned}
$$

## 8.12

*解答。*

求出平面的法线式方程：
$$
\displaystyle \begin{aligned} \begin{array}{lcr} \dfrac{1}{\sqrt{3}}(x-y+z-10) & = & 0,\\ -\dfrac{1}{\sqrt{3}}(x+y-z+8) & = & 0. \end{array} \end{aligned}
$$
位于 `Oz` 轴上的点坐标为 `(0, 0, z_0)`，其中 `z_0 ∈ ℝ`。为求该点到平面的距离，将坐标代入方程 (8.22)：
$$
\displaystyle \begin{aligned} \left\{ \begin{array}{lcr} \dfrac{\mathrm{abs}(z_0-10)}{\sqrt{3}} & = & d_1,\\ \dfrac{\mathrm{abs}(-z_0+8)}{\sqrt{3}} & = & d_2. \end{array} \right. \end{aligned}
$$
令距离相等：
$$
\displaystyle \begin{aligned} \mathrm{abs}(z_0-10)=\mathrm{abs}(-z_0+8) \Rightarrow z_0=9. \end{aligned}
$$

因此，坐标为 `(0, 0, 9)` 的点满足题目要求。

## 8.13

*解答。*

将四面体的顶点 (`x_i`、`y_i`、`z_i`) 分别记为 `A_i`（`i = 1, 2, 3, 4`）。四面体的体积是标量三重积 `(\overrightarrow {A_1A_2},\overrightarrow {A_1A_3},\overrightarrow {A_1A_4})` 绝对值的六分之一：
$$
\displaystyle \begin{aligned} V= \dfrac{1}{6}\mathrm{abs} (\overrightarrow{A_1A_2},\overrightarrow{A_1A_3},\overrightarrow{A_1A_4})= \dfrac{1}{6}\mathrm{abs} \begin{vmatrix} x_2-x_1 & y_2-y_1 & z_2-z_1 \\ x_3-x_1 & y_3-y_1 & z_3-z_1 \\ x_4-x_1 & y_4-y_1 & z_4-z_1 \end{vmatrix}. \end{aligned}
$$
请注意，此表达式可改写为等价形式：
$$
\displaystyle \begin{aligned} V= \dfrac{1}{6}\mathrm{abs} \begin{vmatrix} x_1 & y_1 & z_1 & 1 \\ x_2 & y_2 & z_2 & 1 \\ x_3 & y_3 & z_3 & 1 \\ x_4 & y_4 & z_4 & 1 \end{vmatrix}. \end{aligned}
$$

© Springer Nature Switzerland AG 2021 S. Kurgalin, S. Borzunov 《使用 Python 的代数与几何》 [`doi.org/10.1007/978-3-030-61541-3_9`](https://doi.org/10.1007/978-3-030-61541-3_9)

# 9. 空间中的直线方程

谢尔盖·库尔加林^(1) 和 谢尔盖·博尔祖诺夫^(1)
(1) 沃罗涅日国立大学数字技术系，沃罗涅日，俄罗斯

## 9.1 过指定点平行于指定向量的直线方程

假设直线 `L` 经过点 `T_0(x_0, y_0, z_0)` 且平行于向量 `a = (k, l, m)`。在直线上任取一点 `T(x, y, z)`，构造向量 `\overrightarrow {T_0T}=(x-x_0,y-y_0,z-z_0)`，该向量平行于直线 `L` 且与向量 `a` 共线。于是，我们可以写出方程
$$
\displaystyle \begin{aligned} \dfrac{x-x_0}{k}=\dfrac{y-y_0}{l}=\dfrac{z-z_0}{m}.{} \end{aligned}
$$
(9.1)

此关系式被称为**过指定点平行于指定向量的直线的标准方程**，向量 `a = (k, l, m)` 被称为**方向**向量。

由标准方程 (9.1)，我们可以轻松推导出此类直线的**参数方程**：
$$
\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x-x_0 & = & ku,\\ y-y_0 & = & lu,\\ z-z_0 & = & mu,\\ \end{array} \right. \end{aligned}
$$
(9.2)
其中 `u ∈ ℝ` 是直线的**参数**。

### 示例 9.1

让我们求经过点 `T(3, −1, 0)` 且垂直于平面 `x − 4y + 7z − 10 = 0` 的直线方程。

**解答**
平面的法向量 `n = (1, −4, 7)` 在此情况下将与直线的方向向量重合：
$$
\displaystyle \begin{aligned} \dfrac{x-3}{1}=\dfrac{y+1}{-4}=\dfrac{z}{7}. \end{aligned}
$$
(9.3)
`□`

### 示例 9.2

让我们求由方程 `−x − y + z + 2 = 0` 和 `2x + 4y − z = 0` 所确定的平面的交线的标准方程。



解
该直线与每个平面的法向量正交：`n[1] = (-1, -1, 1)`，`n[2] = (2, 4, -1)`。因此，我们可以取 `a = n[1] × n[2]` 作为直线的方向向量。

![ $$\displaystyle \begin{aligned} \boldsymbol{a}= \begin{vmatrix} \boldsymbol{i} & \boldsymbol{j} & \boldsymbol{k}\\ -1 & -1 & 1\\ 2 & 4 & -1 \end{vmatrix}= -3\boldsymbol{i}+\boldsymbol{j}-2\boldsymbol{k},\;\;\boldsymbol{a}=(-3,1,-2). \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ4.png)
(9.4)

作为直线上点的坐标，我们选取方程组的任意一个解

![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} -x- y+ z+2 & = & 0,\\ 2x+4y- z & = & 0.\\ \end{array} \right. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ5.png)
(9.5)

令 `z = 0`，则

![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} -x- y & = & -2,\\ 2x+4y & = & 0,\\ \end{array} \right.\;\Rightarrow x=4,\;y=-2\. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ6.png)
(9.6)

因此，点 `T(4, -2, 0)` 在直线上。

所以，所求直线的方程具有如下形式：

![ $$\displaystyle \begin{aligned} \dfrac{x-4}{-3}=\dfrac{y+2}{1}=\dfrac{z}{-2}. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ7.png)
(9.7)

![ $$\square $$ ](img/480021_1_En_9_Chapter_TeX_IEq5.png)

## 9.2 过两个指定点的直线方程

假设直线 `L` 经过点 `T1` 和 `T2`。那么，向量

![ $$\boldsymbol {a}=\overrightarrow {T_1T_2}=(x_2-x_1,y_2-y_1,z_2-z_1)$$ ](img/480021_1_En_9_Chapter_TeX_IEq6.png)

平行于直线 `L`，而**过两个指定点的直线方程**的标准形式如下：

![ $$\displaystyle \begin{aligned} \dfrac{x-x_1}{x_2-x_1}=\dfrac{y-y_1}{y_2-y_1}=\dfrac{z-z_1}{z_2-z_1}. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ8.png)
(9.8)

例 9.3
过坐标为 (11, 2, -6) 和 (13, 0, 7) 两点的直线由以下方程表示：

![ $$\displaystyle \begin{aligned} \dfrac{x-11}{2}=\dfrac{y-2}{-2}=\dfrac{z+6}{13}. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ9.png)
(9.9)

![ $$\square $$ ](img/480021_1_En_9_Chapter_TeX_IEq7.png)

## 9.3 两条直线的夹角

考虑两条直线

![ $$\displaystyle \begin{aligned} \dfrac{x-x_1}{k_1}=\dfrac{y-y_1}{l_1}=\dfrac{z-z_1}{m_1}, \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ10.png)
(9.10)

![ $$\displaystyle \begin{aligned} \dfrac{x-x_2}{k_2}=\dfrac{y-y_2}{l_2}=\dfrac{z-z_2}{m_2}. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ11.png)
(9.11)

**两条直线的夹角** `ω` 等于方向向量 `a[1] = (k[1], l[1], m[1])` 和 `a[2] = (k[2], l[2], m[2])` 所成的角：

![ $$\displaystyle \begin{aligned} \omega = \arccos\dfrac{(\boldsymbol{a}_1\cdot \boldsymbol{a}_2)}{|\boldsymbol{a}_1||\boldsymbol{a}_2|}= \arccos\dfrac{k_1k_2+l_1l_2+m_1m_2}{\sqrt{k_1²+l_1²+m_1²}\sqrt{k_2²+l_2²+m_2²}}. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ12.png)
(9.12)

例 9.4
给定直线：

![ $$\displaystyle \begin{aligned} \dfrac{x-4}{6}=\dfrac{y+5}{3}=\dfrac{z+1}{-1}, \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ13.png)
(9.13)

![ $$\displaystyle \begin{aligned} \dfrac{x-2}{2}=\dfrac{y+6}{1}=\dfrac{z+2}{-1}. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ14.png)
(9.14)

证明这些直线共线，并求它们之间的夹角。

解

直线共线的充要条件是标量三重积

![ $$(\boldsymbol {a}_1,\boldsymbol {a}_2,\overrightarrow {T_1T_2})$$ ](img/480021_1_En_9_Chapter_TeX_IEq8.png)

等于零，其中 `a[1] = (6, 3, -1)`，`a[2] = (2, 1, -1)` 是直线的方向向量，点 `T[1]` 和 `T[2]` 的坐标分别为 `T1`，`T2`。

计算

![ $$(\boldsymbol {a}_1,\boldsymbol {a}_2,\overrightarrow {T_1T_2})$$ ](img/480021_1_En_9_Chapter_TeX_IEq9.png)：

![ $$\displaystyle \begin{aligned} (\boldsymbol{a}_1,\boldsymbol{a}_2,\overrightarrow{T_1T_2}) = \begin{vmatrix} 6 & 3 & -1\\ 2 & 1 & -1\\ -2 & -1 & -1 \end{vmatrix} = 0\. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ15.png)
(9.15)

因此，这些直线共线。它们之间的夹角 `ω` 由以下条件确定

![ $$\displaystyle \begin{aligned} \cos\omega = \dfrac{6\cdot 2+3\cdot 1+(-1)\cdot (-1)}{\sqrt{6²+3²+(-1)²}\sqrt{2²+1²+(-1)²}}=\dfrac{8}{\sqrt{69}}. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ16.png)
(9.16)

最终，我们得到两条直线之间的夹角

![ $$\displaystyle \begin{aligned} \omega = \arccos\dfrac{8}{\sqrt{69}}. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equ17.png)
(9.17)

![ $$\square $$ ](img/480021_1_En_9_Chapter_TeX_IEq10.png)

## 9.4 直线与平面的夹角

假设直线 `L` 和平面 `π` 相交于某点，并假设给定向量：`n = (A, B, C)` 是平面 `π` 的法向量，`a = (k, l, m)` 是方向向量（见图 9.1）。

![../images/480021_1_En_9_Chapter/480021_1_En_9_Fig1_HTML.png](img/480021_1_En_9_Fig1_HTML.png)

图 9.1

直线与平面的夹角 `α`



若直线与平面形成角 *α*，而向量 ***n*** 与 ***a*** 形成角 *β*，则 `$$\alpha +\beta =\dfrac {\pi }{2}$$`。于是，
`$$\displaystyle \begin{aligned} \cos\beta=\dfrac{(\boldsymbol{n}\cdot \boldsymbol{a})}{|\boldsymbol{n}||\boldsymbol{a}|}, \;\; \cos\beta=\cos\left( \dfrac{\pi}{2} - \alpha \right)=\sin\alpha, \end{aligned} $$` (9.18)
且**直线与平面之间的夹角** *α* 由以下条件确定：
`$$\displaystyle \begin{aligned} \sin\alpha=\dfrac{(\boldsymbol{n}\cdot\boldsymbol{a})}{|\boldsymbol{n}||\boldsymbol{a}|}= \dfrac{Ak+Bl+Cm}{\sqrt{A²+B²+C²}\sqrt{k²+l²+m²}}. \end{aligned} $$` (9.19)

**直线** *L* **与平面** *π* **平行的条件**（包括 *L* 属于 *π* 的情况）：
`$$\displaystyle \begin{aligned} Ak+Bl+Cm=0\. \end{aligned} $$` (9.20)

**直线** *L* **与平面** *π* **垂直的条件**：
`$$\displaystyle \begin{aligned} \dfrac{A}{k}=\dfrac{B}{l}=\dfrac{C}{m}. \end{aligned} $$` (9.21)
（此处，形如 `$$\dfrac {a}{b}=\dfrac {c}{d}$$` 的等式按 *ad* = *bc* 理解。）

我们得到直线
`$$\displaystyle \begin{aligned} \dfrac{x-x_1}{k}=\dfrac{y-y_1}{l}=\dfrac{z-z_1}{m} \end{aligned} $$` (9.22)
属于平面 *Ax* + *By* + *Cz* + *D* = 0 的条件。
为此，点 *T* 1 必须位于平面上，且向量 ***n*** = (*A*, *B*, *C*) 与 ***a*** = (*k*, *l*, *m*) 必须相互垂直，这是必要且充分的。因此，**直线属于平面的条件**在于满足以下等式：
`$$\displaystyle \begin{aligned} \begin{cases} Ax_1+By_1+Cz_1+D=0,\\ Ak+Bl+Cm=0\. \end{cases} \end{aligned} $$` (9.23)

## 9.5 两条直线属于同一平面的条件

空间中的两条直线：
`$$\displaystyle \begin{aligned} L_1: \dfrac{x-x_1}{k_1}=\dfrac{y-y_1}{l_1}=\dfrac{z-z_1}{m_1},\; \text{过点}\; T_1(x_1,y_1,z_1),\; \text{以及} \end{aligned}$$`
`$$\displaystyle \begin{aligned} L_2: \dfrac {x-x_2}{k_2}=\dfrac{y-y_2}{l_2}=\dfrac{z-z_2}{m_2},\; \text{过点}\; T_2(x_2,y_2,z_2), \end{aligned}$$`
可能
1. 相交；
2. 平行；
3. 异面。

在前两种情况下，它们位于同一平面内。既不相交也不平行的两条直线称为**异面直线**。

**直线** *L* [1] **和** *L* [2] **属于同一平面的必要且充分条件**在于向量 ***a*** [1] = (*k* [1], *l* [1], *m* [1])、***a*** [2] = (*k* [2], *l* [2], *m* [2]) 和 `$$\overrightarrow {T_1T_2}=(x_2-x_1,y_2-y_1,z_2-z_1)$$` 共面，即行列式必须等于零：
`$$\displaystyle \begin{aligned} \begin{vmatrix} x_2-x_1 &amp; y_2-y_1 &amp; z_2-z_1\\ k_1 &amp; l_1 &amp; m_1\\ k_2 &amp; l_2 &amp; m_2 \end{vmatrix}=0.{} \end{aligned} $$` (9.24)

**两条直线平行的条件**：
`$$\displaystyle \begin{aligned} \dfrac{k_1}{k_2}=\dfrac{l_1}{l_2}=\dfrac{m_1}{m_2}.{} \end{aligned} $$` (9.25)

对于**直线相交**，只需等式 (9.25) 中至少有一个不成立，且条件 (9.24) 成立即可。

### 示例 9.5
求通过直线
`$$\displaystyle \begin{aligned} \dfrac{x-4}{-8}=\dfrac{y-8}{-1}=\dfrac{z+1}{3} \end{aligned} $$` (9.26)
且与平面 − 3*x* + *y* + *z* + 3 = 0 正交的平面。

**解**

给定直线的方向向量 ***a*** = (−8, −1, 3) 是平面的法向量 ***n*** = (−3, 1, 1)。

点 *T* 0 属于所求平面，因为它位于该直线上（见图 9.2）。
![../images/480021_1_En_9_Chapter/480021_1_En_9_Fig2_HTML.png](img/480021_1_En_9_Fig2_HTML.png)

图 9.2

示例 9.5 的向量 ***a*** 与 `$$ \overrightarrow {T_0T}$$` 的相互位置

写出通过点 *T* 且平行于向量 ***a*** 和 ***n*** 的平面方程（向量 ***a***、***n*** 和 `$$\overrightarrow {T_0T}$$` 共面）：
`$$\displaystyle \begin{aligned} \begin{vmatrix} x-4 &amp; y-8 &amp; z+1\\ -8 &amp; -1 &amp; 3\\ -3 &amp; 1 &amp; 1 \end{vmatrix}=0, \end{aligned} $$` (9.27)
由此得：
`$$\displaystyle \begin{aligned} -4(x-4)-(y-8)-11(z+1)=0\. \end{aligned} $$` (9.28)
因此，我们得到所求的平面方程：
`$$\displaystyle \begin{aligned} 4x+y+11z-13=0\. \end{aligned} $$` (9.29)
`$$\square $$`

### 示例 9.6
求通过两条平行直线的平面方程：
`$$\displaystyle \begin{aligned} \dfrac{x-U_1}{k}=\dfrac{y-V_1}{l}=\dfrac{z-W_1}{m},\;\; \dfrac{x-U_2}{k}=\dfrac{y-V_2}{l}=\dfrac{z-W_2}{m},\;\; \end{aligned} $$` (9.30)
且至少有一个不等式成立：*U* [1] ≠ *U* [2]、*V* [1] ≠ *V* [2]、*W* [1] ≠ *W* [2]。

**解**

所求平面通过点 *T* 1 和 *T* 2，且平行于方向向量 ***a*** = (*k*, *l*, *m*)。另一方面，该平面平行于向量 `$$\overrightarrow {T_1T_2}=(U_2-U_1,V_2-V_2,W_2-W_1)$$`。

设 *T*(*x*, *y*, *z*) 为平面上的动点。

写出向量 `$$\overrightarrow {T_1T}$$`、***a*** 和 `$$\overrightarrow {T_1T_2}$$` 共面的条件：
`$$\displaystyle \begin{aligned} \begin{vmatrix} x-U_1 &amp; y-V_1 &amp; z-W_1\\ k &amp; l &amp; m\\ U_2-U_1 &amp; V_2-V_1 &amp; W_2-W_1 \end{vmatrix}=0.{} \end{aligned} $$` (9.31)

关系式 (9.31) 确定了通过两条平行直线的平面方程。
`$$\square $$`

## 复习题

1. 写出通过指定点且平行于指定向量的直线方程。
2. 通过两个指定点的空间直线方程是什么样的？
3. 写出计算空间中两条直线夹角的公式。
4. 如何计算直线与平面之间的夹角？
5.




阐述直线与平面平行的条件。

6.  6.

    写出直线与平面垂直的条件。

7.  7.

    什么样的直线称为异面直线？

8.  8.

    空间中两条直线平行的条件是什么？

## 习题

1.  9.1. 求由方程
    ```
    \begin{cases} 2x+4y+z+9=0,\\ 4x-6y-2z+1=0, \end{cases}
    ```
    指定的直线与坐标平面的交点。

2.  9.2. 求通过两条平行直线的平面方程：
    ```
    \dfrac{x-2}{2}=\dfrac{y}{3}=\dfrac{z-1}{-3},\;\; \dfrac{x}{4}=\dfrac{y+1}{6}=\dfrac{z+1}{-6}.
    ```

3.  9.3.

    求从点 `T`(0, 2, −4) 向平面 `x + y − z + 3 = 0` 所作垂线的垂足坐标。

4.  9.4.

    判断平面 `8x − 3z + 11 = 0` 与直线
    ```
    \dfrac {x-2}{2}=\dfrac {y}{3}=\dfrac {z-1}{8}
    ```
    是否平行。

5.  9.5.

    判断平面 `x + 2y − z − 2 = 0` 与直线
    ```
    \dfrac {x-1}{3}=\dfrac {y+1}{3}=\dfrac {z}{-1}
    ```
    是否平行？

6.  9.6.

    写出平面 `Ax + By + Cz + D = 0` 与直线
    ```
    \dfrac {x-x_0}{k}=\dfrac {y-y_0}{l}=\dfrac {z-z_0}{m}
    ```
    垂直的充要条件。

7.  9.7. 证明直线
    ```
    \dfrac {x-x_0}{k}=\dfrac {y-y_0}{l}=\dfrac {z-z_0}{m}
    ```
    属于平面 `Ax + By + Cz + D = 0` 的条件具有以下形式
    ```
    \begin{cases} Ax_0+By_0+Cz_0+D=0,\\ Ak+Bl+Cm=0. \end{cases}
    ```
    (9.32)

8.  ∗9.8. 证明点 `T0` 到直线
    ```
    \dfrac {x-x_1}{k}=\dfrac {y-y_1}{l}=\dfrac {z-z_1}{m}
    ```
    的距离可由公式
    ```
    d = \sqrt{\dfrac{F_1²+F_2²+F_3²}{k²+l²+m²}},
    ```
    计算，其中引入了以下记号
    ```
    F_1= \begin{vmatrix} l & m\\ y_1-y_0 & z_1-z_0 \end{vmatrix}, F_2= \begin{vmatrix} m & k\\ z_1-z_0 & x_1-x_0 \end{vmatrix}, F_3= \begin{vmatrix} k & l\\ x_1-x_0 & y_1-y_0 \end{vmatrix}.
    ```

9.  9.9.

    求由方程
    ```
    \dfrac {x+1}{2}=\dfrac {y-9}{-5}=\dfrac {z+2}{2}
    ```
    和
    ```
    \dfrac {x}{3}=\dfrac {y+1}{-6}=\dfrac {z+4}{3}
    ```
    指定的两条直线之间的锐角。

10.  9.10.

    求直线
    ```
    \dfrac {x+1}{-1}=\dfrac {y-9}{-5}=\dfrac {z+2}{7}
    ```
    和
    ```
    \dfrac {x-3}{-3}=\dfrac {y-9}{3}=\dfrac {z}{5}
    ```
    之间的钝角。

11.  9.11. 求通过直线
    ```
    \dfrac{x-10}{-7}=\dfrac{y}{3}=\dfrac{z+10}{-1}
    ```
    (9.33) 且平行于直线
    ```
    \dfrac{x+1}{2}=\dfrac{y+2}{4}=\dfrac{z-6}{8}.
    ```
    (9.34) 的平面方程。

12.  ∗9.12.

    计算异面直线
    ```
    \dfrac {x-x_1}{k_1}=\dfrac {y-y_1}{l_1}=\dfrac {z-z_1}{m_1}
    ```
    和
    ```
    \dfrac {x-x_2}{k_2}=\dfrac {y-y_2}{l_2}=\dfrac {z-z_2}{m_2}
    ```
    之间的距离。

## 答案与解

1.  9.1

    *答案：*

    ```
    \Big (-\dfrac {29}{14},-\dfrac {17}{14},0\Big )
    ```
    ,
    ```
    \Big (-\dfrac {19}{8},0,-\dfrac {17}{4},\Big )
    ```
    ,
    ```
    \Big (0,-\dfrac {19}{2},29\Big )
    ```

1.  9.2

    *答案：*

    `9x − 10y − 4z − 14 = 0`.

1.  9.3

    *解。*

    写出通过点 `T` 且垂直于平面的直线方程：
    ```
    \dfrac{x}{1}=\dfrac{y-2}{1}=\dfrac{z+4}{-1}.
    ```
    (9.35) 将此直线方程表示为参数形式：
    ```
    x=u,\; y=u+2,\; z=-u-4,
    ```
    (9.36)

    其中 `u ∈ ℝ`。

    将这些坐标代入平面方程：
    ```
    u+(u+2)-(-u-4)+3=0,
    ```
    (9.37)

    由此得到 `u = −3`。

    已知 `u`，求直线与平面的交点坐标：
    ```
    x=-3,\; y=-1,\; z=-1.
    ```
    (9.38)

    因此，从点 `T` 向平面所作垂线的垂足坐标为 (−3, −1, −1)。

1.  9.4

    *解。*

    直线
    ```
    \dfrac {x-x_0}{k}=\dfrac {y-y_0}{l}=\dfrac {z-z_0}{m}
    ```
    与平面 `Ax + By + Cz + D = 0` 平行的条件归结为等式 `Ak + Bl + Cm = 0` 成立，该等式反映了方向向量 `τ = (k, l, m)` 与平面法向量 `n = (A, B, C)` 的正交性。

    根据题设，`τ = (2, 3, 8)`，`n = (8, 0, −3)`。

    由于标量积 `(τ ⋅ n) = 0` 成立，因此直线与平面平行。

1.  9.5

    *答案：* 否，平面 `x + 2y − z − 2 = 0` 与直线
    ```
    \dfrac {x-1}{3}=\dfrac {y+1}{3}=\dfrac {z}{-1}
    ```
    不平行。

1.  9.6

    *解。*

    平面 `Ax + By + Cz + D = 0` 的法向量坐标为 `(A, B, C)`。同时，直线
    ```
    \dfrac {x-x_0}{k} = \dfrac {y-y_0}{l} = \dfrac {z-z_0}{m}
    ```
    的方向向量为 `(k, l, m)`。

    为了使直线垂直于平面，充要条件是平面的法向量与直线的方向向量共线：
    ```
    \dfrac{A}{k}=\dfrac{B}{l}=\dfrac{C}{m}.
    ```

1.  9.7

    *证明。*

    事实上，方程 (9.32) 的第一个方程意味着直线所通过的点 `(x[0], y[0], z[0])` 属于该平面。第二个方程反映了直线与平面平行的事实（见习题 9.4）。

1.  9.8

    *证明。*




从直线的方程中，我们找到其方向向量 `s` = (`l`, `m`, `n`) 的坐标。将位于该直线上的点 (`x` [1], `y` [1], `z` [1]) 记为 `T` 1。

根据向量积的性质，向量积的模等于以这些向量为邻边构成的平行四边形的面积：
![ $$\displaystyle \begin{aligned} S = |\overrightarrow{T_0T_1}\times\boldsymbol{s}|. \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equh.png)

另一方面，平行四边形的面积等于其一边与该边上高的乘积：`S` = |`s`|`d`。

在我们的情况下，平行四边形的高等于点到直线的距离 `d`，而其一边等于方向向量的模 |`s|`。

令面积的两个表达式相等，很容易得到点到直线的距离公式：
![ $$\displaystyle \begin{aligned} d = \dfrac{|\overrightarrow{T_0T_1}\times\boldsymbol{s}|}{|\boldsymbol{s}|}. \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equi.png)

由此，我们得到
![ $$\displaystyle \begin{aligned} \overrightarrow{T_0T_1}\times\boldsymbol{s} &amp;= \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k} \\ x_1-x_0 &amp; y_1-y_0 &amp; z_1-z_0 \\ k &amp; l &amp; m \end{vmatrix} \\ &amp; = (m(y_1-y_0) - l(z_1-z_0)) \boldsymbol{i} {}\\ &amp;\quad + (k(z_1-z_0) - m(x_1-x_0)) \boldsymbol{j} {}\\ &amp;\quad + (l(x_1-x_0) - k(y_1-y_0)) \boldsymbol{k}. \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equj.png)

因此，
![ $$\displaystyle \begin{aligned} &amp;|\overrightarrow{T_0T_1}\times\boldsymbol{s}| \\ &amp;\quad = \sqrt{ \begin{vmatrix} l &amp; m\\ y_1-y_0 &amp; z_1-z_0 \end{vmatrix}²+ \begin{vmatrix} m &amp; k\\ z_1-z_0 &amp; x_1-x_0 \end{vmatrix}²+ \begin{vmatrix} k &amp; l\\ x_1-x_0 &amp; y_1-y_0 \end{vmatrix}² }, \end{aligned} $$ ](img/480021_1_En_9_Chapter_TeX_Equk.png)

其中
![ $$\displaystyle \begin{aligned} |\boldsymbol{s}| = \sqrt{k²+l²+m²}. \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equl.png)

因此，
![ $$\displaystyle \begin{aligned} d = \dfrac{ \sqrt{ \begin{vmatrix} l &amp; m\\ y_1-y_0 &amp; z_1-z_0 \end{vmatrix}²+ \begin{vmatrix} m &amp; k\\ z_1-z_0 &amp; x_1-x_0 \end{vmatrix}²+ \begin{vmatrix} k &amp; l\\ x_1-x_0 &amp; y_1-y_0 \end{vmatrix}² } }{\sqrt{k²+l²+m²}}. \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equm.png)

## 9.9

*解。*

直线以标准形式给出。

求它们的方向向量 `a` = (2, −5, 2) 和 `b` = (3, −6, 3) 之间的夹角 `α`：
![ $$\displaystyle \begin{aligned} \cos\alpha= \dfrac{(\boldsymbol{a}\cdot\boldsymbol{b})}{|\boldsymbol{a}|\cdot|\boldsymbol{b}|}; \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equn.png)
![ $$\displaystyle \begin{aligned} \cos\alpha = \dfrac{2\cdot3+(-5)\cdot(-6)+2\cdot3} {\sqrt{2²+(-5)²+2²}\cdot \sqrt{3²+(-6)²+3²}}= \dfrac{14}{3\sqrt{22}}. \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equo.png)

所求的角为 ![ $$\alpha =\arccos \left (\dfrac {14}{3\sqrt {22}}\right )$$ ](img/480021_1_En_9_Chapter_TeX_IEq39.png)。

## 9.10

*解。*

求给定直线的方向向量 `a` = (−1, −5, 7) 和 `b` = (−3, 3, 5) 之间的夹角 `α`：
![ $$\displaystyle \begin{aligned} \cos\alpha = \dfrac{\boldsymbol{a}\cdot\boldsymbol{b}}{|\boldsymbol{a}||\boldsymbol{b}|}. \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equp.png)

我们将题目陈述中的数值代入此处，得到
![ $$\displaystyle \begin{aligned} \cos\alpha = \dfrac{(-1)\cdot(-3)+(-5)\cdot 3 + 7\cdot 5} {\sqrt{(-1)²+(-5)²+7²}\sqrt{(-3)²+3²+5²}} = \dfrac{23}{5\sqrt{129}}. \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equq.png)

因此，所求的角为 ![ $$\pi - \alpha = \pi - \arccos \left (\dfrac {23}{5\sqrt {129}}\right )$$ ](img/480021_1_En_9_Chapter_TeX_IEq40.png)。

## 9.11

*解。*

所求的平面平行于方向向量 `a` [1] = (−7, 3, −1) 和 `a` [2] = (2, 4, 8)，并且通过位于第一条直线上的点 `T` 0。因此，向量 `a` [1]、`a` [2] 和 ![ $$\overrightarrow {T_0T}$$ ](img/480021_1_En_9_Chapter_TeX_IEq41.png) 是共面的。

展开表示标量三重积 ![ $$(\overrightarrow {T_0T},\boldsymbol {a}_1,\boldsymbol {a}_2)$$ ](img/480021_1_En_9_Chapter_TeX_IEq42.png) 的行列式，例如按第一行展开，我们得到
![ $$\displaystyle \begin{aligned} \begin{vmatrix} x-10 &amp; y &amp; z+10\\ -7 &amp; 3 &amp; -1\\ 2 &amp; 4 &amp; 8 \end{vmatrix}= 28(x-10)+54y-34(z+10)=0, \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equr.png)

最终我们得到
![ $$\displaystyle \begin{aligned} 14x+27y-17z-310=0\. \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equs.png)

## 9.12

*解。*

引入记号 `T` 1、`T` 2、`a` [1] = (`k` [1], `l` [1], `m` [1])、`a` [2] = (`k` [2], `l` [2], `m` [2])。

考虑以向量 ![ $$\overrightarrow {T_1T_2}$$ ](img/480021_1_En_9_Chapter_TeX_IEq43.png)、`a` [1] 和 `a` [2] 为邻边构成的平行六面体，并计算其体积 `V`。

一方面，体积 `V` 等于向量积的模 |`a` [1] ×`a` [2]| 与平行六面体的高的乘积。另一方面，![ $$V=\mathrm {abs}(\overrightarrow {T_1T_2},\boldsymbol {a}_1,\boldsymbol {a}_2)$$ ](img/480021_1_En_9_Chapter_TeX_IEq44.png)。

由于所求的异面直线之间的距离 `d` 等于高，因此
![ $$\displaystyle \begin{aligned} d = \dfrac{\mathrm{abs}(\overrightarrow{T_1T_2},\boldsymbol{a}_1,\boldsymbol{a}_2)}{|\boldsymbol{a}_1\times\boldsymbol{a}_2|},\;\;\text{ 或 } \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equt.png)
![ $$\displaystyle \begin{aligned} d= \dfrac{ \mathrm{abs} \begin{vmatrix} x_2-x_1 &amp; y_2-y_1 &amp; z_2-z_1 \\ k_1 &amp; l_1 &amp; m_1 \\ k_2 &amp; l_2 &amp; m_2 \end{vmatrix} } { \sqrt{ \begin{vmatrix} k_1 &amp; l_1 \\ k_2 &amp; l_2 \end{vmatrix}²+ \begin{vmatrix} l_1 &amp; m_1 \\ l_2 &amp; m_2 \end{vmatrix}²+ \begin{vmatrix} m_1 &amp; k_1 \\ m_2 &amp; k_2 \end{vmatrix}² } }. \end{aligned}$$ ](img/480021_1_En_9_Chapter_TeX_Equu.png)

© Springer Nature Switzerland AG 2021S. Kurgalin, S. Borzunov 代数与几何及其 Python 实现[`doi.org/10.1007/978-3-030-61541-3_10`](https://doi.org/10.1007/978-3-030-61541-3_10)

# 10. 双线性型与二次型

谢尔盖·库尔加林^(1  ) 和 谢尔盖·博尔祖诺夫^(1  )(1)数字技术系，沃罗涅日国立大学，沃罗涅日，俄罗斯

## 10.1 双线性型



假设在 *n* 维向量空间 *L* [*n*] 中指定了一个基 *B* = (***e*** [1], ***e*** [2], …, ***e*** [*n*])。考虑属于空间 *L* [*n*] 的两个向量：

![ $$\displaystyle \begin{aligned} \boldsymbol{x}=\sum_{i=1}^n x_i \boldsymbol{e}_i,\quad \boldsymbol{y}=\sum_{i=1}^n y_i \boldsymbol{e}_i, \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ1.png)(10.1)

其中对于所有 *i* = 1, 2, …, *n*，有 ![ $$x_i,y_i\in \mathbb {R}$$ ](img/480021_1_En_10_Chapter_TeX_IEq11.png)。

向量 ***x*** 和 ***y*** 在基本归一化向量上的投影的所有可能乘积的线性组合

![ $$\displaystyle \begin{aligned} \sum_{i,j=1}^n a_{ij}x_i y_j, \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ2.png)(10.2)

其中 *a* [*ij*] 是任意实数，被称为在基 *B* 上定义的 **双线性形式** ![ $$\mathcal {A}(\boldsymbol {x}, \boldsymbol {y})$$ ](img/480021_1_En_10_Chapter_TeX_IEq12.png)。矩阵 *A* = (*a* [*ij*])，其中 ![ $$1\leqslant i,j\leqslant n$$ ](img/480021_1_En_10_Chapter_TeX_IEq13.png)，被称为 **双线性形式的矩阵**。容易看出，任意双线性形式都可以借助矩阵乘法运算写成

![../images/480021_1_En_10_Chapter/480021_1_En_10_Equ3_HTML.png](img/480021_1_En_10_Equ3_HTML.png)(10.3)

该形式对其每个自变量满足以下 **线性性质**：

∀***x***, ***y***, ***z*** ∈ *L* [*n*] 且 ![ $$\forall \alpha \in \mathbb {R}$$ ](img/480021_1_En_10_Chapter_TeX_IEq14.png)

1.  ![ $$\mathcal {A}(\boldsymbol {x}+\boldsymbol {y},\boldsymbol {z}) = \mathcal {A}(\boldsymbol {x},\boldsymbol {z})+\mathcal {A}(\boldsymbol {y},\boldsymbol {z})$$ ](img/480021_1_En_10_Chapter_TeX_IEq15.png),
2.  ![ $$\mathcal {A}(\alpha \boldsymbol {x},\boldsymbol {z})=\alpha \mathcal {A}(\boldsymbol {x},\boldsymbol {z})$$ ](img/480021_1_En_10_Chapter_TeX_IEq16.png),
3.  ![ $$\mathcal {A}(\boldsymbol {x},\boldsymbol {y}+\boldsymbol {z}) = \mathcal {A}(\boldsymbol {x},\boldsymbol {y})+\mathcal {A}(\boldsymbol {x},\boldsymbol {z})$$ ](img/480021_1_En_10_Chapter_TeX_IEq17.png),
4.  ![ $$\mathcal {A}(\boldsymbol {x},\alpha \boldsymbol {z})=\alpha \mathcal {A}(\boldsymbol {x},\boldsymbol {z})$$ ](img/480021_1_En_10_Chapter_TeX_IEq18.png).

如果对于任意 ***x***, ***y*** ∈ *L* [*n*]，条件 ![ $$\mathcal {A}(\boldsymbol {x}, \boldsymbol {y})=\mathcal {A}(\boldsymbol {y}, \boldsymbol {x})$$ ](img/480021_1_En_10_Chapter_TeX_IEq19.png) 成立，则称该双线性形式为 **对称的**。

如果 ∀***x*** ∈ *L* [*n*], ***x*** ≠ ***0***，不等式 ![ $$\mathcal {A}(\boldsymbol {x},\boldsymbol {x})&gt;0$$ ](img/480021_1_En_10_Chapter_TeX_IEq20.png) 成立，则称该双线性形式为 **正定的**。

### 示例 10.1

考虑某个三维向量空间中的向量 ***x*** = (*x* [1], *x* [2], *x* [3]) 和 ***y*** = (*y* [1], *y* [2], *y* [3])，以及在该空间基上定义的双线性形式 ![ $$\mathcal {A}(\boldsymbol {x}, \boldsymbol {y})=x_1y_1+3x_2y_2+8x_3y_3$$ ](img/480021_1_En_10_Chapter_TeX_IEq21.png)。在这种情况下，双线性形式的矩阵 *A* 将具有以下对角形式：

![ $$\displaystyle \begin{aligned} A = \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 0 &amp; 3 &amp; 0\\ 0 &amp; 0 &amp; 8 \end{bmatrix}. \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ4.png)(10.4)

用矩阵表示法表示 ![ $$\mathcal {A}$$ ](img/480021_1_En_10_Chapter_TeX_IEq22.png)：

![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x}, \boldsymbol{y}) &amp;= \boldsymbol{x}^T A\, \boldsymbol{y} = [x_1, x_2, x_3] \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 0 &amp; 3 &amp; 0\\ 0 &amp; 0 &amp; 8 \end{bmatrix} \begin{bmatrix} y_1 \\ y_2 \\ y_3 \end{bmatrix}\notag\\ &amp;=[x_1, 3x_2, 8x_3] \begin{bmatrix} y_1 \\ y_2 \\ y_3 \end{bmatrix}=x_1y_1+3x_2y_2+8x_3y_3\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ5.png)(10.5)

容易证明它具有对称性和正定性：

![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x}, \boldsymbol{y})&amp;=x_1y_1+3x_2y_2+8x_3y_3=y_1x_1+3y_2x_2+8y_3x_3\notag\\ &amp;=\mathcal{A}(\boldsymbol{y}, \boldsymbol{x}) \Rightarrow \text{该形式是对称的}; \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ6.png)(10.6)

![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x}, \boldsymbol{x})&amp;=x_1²+3x_2²+8x_3²\geqslant 0 \text{ 对于所有非零向量 }\boldsymbol{x}\notag\\ &amp;\Rightarrow \mathcal{A}(\boldsymbol{x}, \boldsymbol{y})\text{是一个正定形式}。 \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ7.png)(10.7)

![ $$\square $$ ](img/480021_1_En_10_Chapter_TeX_IEq23.png)

### 示例 10.2

![ $$\mathcal {M}(\boldsymbol {x},\boldsymbol {y})=x_1y_1-x_2y_2-x_3y_3-x_4y_4$$ ](img/480021_1_En_10_Chapter_TeX_IEq24.png) 是 ![ $$\mathbb {R}⁴$$ ](img/480021_1_En_10_Chapter_TeX_IEq25.png) 上的一个双线性形式。容易看出，它是对称的，但不是正定的。注意，这个形式定义了狭义相对论中的时空度量 [45]。

![ $$\square $$ ](img/480021_1_En_10_Chapter_TeX_IEq26.png)

## 10.2 二次形式



**二次型**指的是表达式
$$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = \mathcal{A}(\boldsymbol{x}, \boldsymbol{x}), \end{aligned} $$ (10.8)
其中 $\mathcal {A}(\boldsymbol {x}, \boldsymbol {x})$ 是某个双线性形式。"二次型"这个名称源于该表达式满足关于其变量的二次齐次性：$\forall \alpha \in \mathbb {R}$，以下等式成立：
$$\displaystyle \begin{aligned} \omega(\alpha\boldsymbol{x})=\alpha²\omega(\boldsymbol{x}). \end{aligned} $$ (10.9)

### 示例 10.3
在示例 10.2（第 336 页）中定义的双线性形式 $\mathcal {M}(\boldsymbol {x},\boldsymbol {y})$ 的基下，我们可以构造二次型
$$\displaystyle \begin{aligned} \mu(\boldsymbol{x})=\mathcal{M}(\boldsymbol{x}, \boldsymbol{x})=x_1²-x_2²-x_3²-x_4² \end{aligned} $$ (10.10)
它依赖于四个变量：$x_1$、$x_2$、$x_3$ 和 $x_4$。$\square$

如果在 $n$ 维向量空间 $L_n$ 中指定了基，并选取向量 $\boldsymbol{x} = [x_1, x_2, \dots, x_n]^T$，那么
$$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = \boldsymbol{x}^T A\, \boldsymbol{x} =\sum_{i,j=1}^n a_{ij}x_ix_j, \end{aligned} $$ (10.11)
这使得我们可以将二次型解释为定义在所有可能向量 $\boldsymbol{x}$ 集合上的函数。

矩阵 $A = (a_{ij})$ 被称为二次型 $\omega(\boldsymbol{x})$ 的**矩阵**。这个矩阵可以被视为对称的，因为形如 $a_{ij} x_i x_j + a_{ji} x_j x_i$ 的表达式，由于实数乘法的交换律，总可以表示为
$$\displaystyle \begin{aligned} a_{ij}x_i x_j + a_{ji}x_j x_i \equiv \widetilde{a}_{ij}x_i x_j + \widetilde{a}_{ji}x_j x_i, \end{aligned} $$ (10.12)
其中引入了记号 $\widetilde {a}_{ij} = \widetilde {a}_{ji} = (a_{ij}+a_{ji})/2$。

因此，任意二次型在某个基下可以用矩阵形式表示为：
$$\displaystyle \begin{aligned} \boldsymbol{x}^T A\,\boldsymbol{x}, \end{aligned} $$ (10.13)
其中 $\boldsymbol{x} = (x_1, x_2, \dots, x_n)$ 是由变量组成的列向量，而二次型的矩阵 $A$ 总可以写成对称形式：对所有 $i, j = 1, \dots, n$，有 $a_{ji} = a_{ij}$。

对称双线性形式 $\mathcal {A}(\boldsymbol {x},\boldsymbol {y})$ 被称为二次型 $\omega (\boldsymbol {x})=\mathcal {A}(\boldsymbol {x},\boldsymbol {x})$ 的**极化形式**。对于二次型，以下公式成立：
$$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) = \dfrac{1}{2} \big[ \omega(\boldsymbol{x}+\boldsymbol{y}) - \omega(\boldsymbol{x}) - \omega(\boldsymbol{y}) \big]. \end{aligned} $$ (10.14)

### 示例 10.4
求与 $\omega(\boldsymbol{x}) = x_1 x_2 + x_2 x_3 + x_1 x_3$ 对应的极化双线性形式。

**解**
根据极化形式的定义 (10.14)，我们得到
$$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) &= \dfrac{1}{2} \big[ (x_1+y_1)(x_2+y_2)+(x_2+y_2)(x_3+y_3)+(x_1+y_1)(x_3+y_3)\notag\\ &\quad -(x_1x_2+x_2x_3+x_1x_3)-(y_1y_2+y_2y_3+y_1y_3) \big]. \end{aligned} $$ (10.15)
经过代数变换，我们得到所求双线性形式的表达式：
$$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) = \dfrac{1}{2} (x_1y_2+x_1y_3+x_2y_1+x_2y_3+x_3y_1+x_3y_2). \end{aligned} $$ (10.16)
$\square$

当转换到新基时，即在变量 $x_1, x_2, \dots, x_n$ 的非退化变换（变换矩阵为 $C$）下，新基下的二次型矩阵 $A'$ 将变为：
$$\displaystyle \begin{aligned} A' = C^T A\, C. \end{aligned} $$ (10.17)

已知，基的变换不会改变二次型矩阵的秩。

二次型矩阵的秩被称为**二次型的秩**。如果该矩阵的秩等于向量空间的维数，即变量个数 $n$，则该二次型称为**非退化**的；如果秩小于 $n$，则称为**退化**的。

### 示例 10.5
求三个变量的二次型的矩阵：
$$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = 3x_1² + 2x_1x_2 - 5x_1x_3 - x_2² + x_3². \end{aligned} $$ (10.18)

**解**
二次型 $\omega(\boldsymbol{x})$ 的矩阵的对角元素 $a_{ii}$ 定义为二次项 $x_i²$ 的系数，而非对角元素 $a_{ij}$（其中 $i \neq j$）则比相应 $x_i x_j$ 项的系数小一半：
$$\displaystyle \begin{aligned} A = \begin{bmatrix} 3 & 1 & -5/2\\ 1 & -1 & 0\\ -5/2 & 0 & 1 \end{bmatrix}. \end{aligned} $$ (10.19)

使用任何已知的计算矩阵秩的方法，例如化为阶梯形的方法，我们求得 rk $A = 3$。由于矩阵 $A$ 的秩等于变量个数，因此该二次型是非退化的。

用矩阵记号，二次型可以表示为：
$$\displaystyle \begin{aligned} \omega(\boldsymbol{x})= [x_1,x_2,x_3] \begin{bmatrix} 3 & 1 & -5/2\\ 1 & -1 & 0\\ -5/2 & 0 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}. \end{aligned} $$ (10.20)
$\square$

## 10.3 将二次型化为标准形

如果在某个基下，二次型的矩阵取对角形式
![../images/480021_1_En_10_Chapter/480021_1_En_10_Equ21_HTML.png](img/480021_1_En_10_Equ21_HTML.png) (10.21)
那么，很容易看出，该二次型由变量 $x_1, x_2, \dots, x_n$ 的平方的线性组合构成：
$$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = \lambda_1x_1² +\lambda_2x_2²+\dots+\lambda_nx_n². \end{aligned} $$ (10.22)
在这种情况下，形如 $x_i x_j$（$i \neq j$）的交叉项不包含在 $\omega(\boldsymbol{x})$ 的表达式中。



在系数 `λ[i]`（其中 `i = 1, 2, …, n`）中，可能存在正数、负数和等于零的数。

**定理 10.1** *对于每个二次型，都存在一个基，使其具有如下标准形：*
$$
\omega(\boldsymbol{x}) = \sum_{i=1}^n \lambda_i x_i².
$$
(10.23)

需要注意的是，标准基的定义不是唯一的。

### 10.3.1 拉格朗日配方法

在应用中，我们经常遇到将二次型化为对角形的问题。已有多种方法被提出用于解决此问题。

**拉格朗日方法**将二次型化为标准形的过程如下。

假设给定二次型
$$
\omega (\boldsymbol {x})=\sum \limits _{i,j=1}^n a_{ij} x_i x_j
$$
它在空间 `L[n]` 的基中定义。

根据和式中是否存在形如 `a_{ii}x_{i}²` 的项，考虑两种情况。

1.  *二次项系数* `a[tt]` *中至少有一个不为零。*

该方法的主要思想是配平方，将所有包含变量 `x[t]` 的项合并。所得的完全平方用于变量替换，以消去 `x[t]` 的线性项。如果二次型中仍然存在形如 `x[i]x[j]` 的交叉项，则返回程序的开头。否则，二次型只包含二次项，求解完成。

可以看出，不失一般性，我们可以假设 `a[11] ≠ 0`。

更详细地考虑拉格朗日方法的第一步。

用 `S` 表示所有包含 `x[1]` 的项之和：
$$
S = a_{11}x_1²+2a_{12}x_1x_2+\dots+2a_{1n}x_1x_n,
$$
(10.24)
并对 `S` 进行配方。我们得到
$$
S = a_{11}\Big(x_1+\dfrac{a_{12}}{a_{11}}x_2+\dots+\dfrac{a_{1n}}{a_{11}}x_n\Big)²-R,
$$
(10.25)
其中表达式 `R` 的记法中不包含 `x[1]`。然后，进行变量替换
$$
\begin{cases}
x^{\prime}_1 = x_1 + \dfrac{a_{12}}{a_{11}}x_2+\dots+\dfrac{a_{1n}}{a_{11}}x_n,\\
x^{\prime}_i = x_i \quad \text{for }i=2,\dots,n.
\end{cases}
$$
(10.26)
那么，在新基下的二次型将变为：
$$
\omega(\boldsymbol{x}) = a_{11}(x^{\prime}_1)²+\sum_{i,j=2}^n a^{\prime}_{ij}x^{\prime}_ix^{\prime}_j.
$$
(10.27)
此后，可以对变量 `x[2]`、`x[3]` 等应用相同的方法，最终消去所有形如 `x[i]x[j]`（`i ≠ j`）的项。

2.  *所有系数均为* `a[ii] = 0`。

在这种情况下，选择某个 `i ≠ j` 使得 `a[ij] ≠ 0`，并进行变量替换：
$$
\begin{cases}
x_i = x^{\prime}_i+x^{\prime}_j,\\
x_j = x^{\prime}_i-x^{\prime}_j,\\
x_k = x^{\prime}_k\quad \text{for }k\neq i,j.
\end{cases}
$$
(10.28)

结果，每个乘积 `x[i]x[j]` 将表示为二次项 `x_ix_j = (x^{\prime }_i)²-(x^{\prime }_j)²` 的线性组合，从而回到第一种情况。

经过步骤 (1)，并在必要时经过步骤 (2)，将二次型化为对角形的过程即告完成。

**例 10.6** 使用拉格朗日方法，将下列二次型化为标准形
$$
\omega(\boldsymbol{x}) = 2x_1x_2-6x_1x_3-x_2²+5x_3².
$$
(10.29)

**解** 收集包含 `x[2]` 的项：
$$
\underbrace{-x_2²+2x_1x_2}_{S}-6x_1x_3+5x_3² = -\underbrace{(x_2² - 2x_1x_2 + x_1²)}_{\text{完全平方}}\underbrace{{}+x_1²}_{-R} {}-6x_1x_3+5x_3² \notag \\
= -(x_1-x_2)²+x_1²-6x_1x_3+5x_3².
$$
(10.30)
进行变量替换：
$$
\begin{cases}
y_1 = x_1,\\
y_2 = x_1-x_2,\\
y_3 = x_3.
\end{cases}
$$
(10.31)
结果，我们得到二次型
$$
\omega(\boldsymbol{y}) = -y_2²+y_1²-6y_1y_3+5y_3².
$$
(10.32)
现在收集包含 `y[1]` 的项，并对其进行配方
$$
\omega(\boldsymbol{y}) &= -y_2²+(y_1²-6y_1y_3+9y_3²)-9y_3²+5y_3²\notag\\
&=-y_2²+(y_1-3y_3)²-4y_3².
$$
(10.33)
进行第二次变量替换：
$$
\begin{cases}
z_1 = y_1-3y_3,\\
z_2 = y_2,\\
z_3 = y_3.
\end{cases}
$$
(10.34)

我们最终得到 $\omega (\boldsymbol {z}) = z_1²-z_2²-4z_3²$。 $\square$

**例 10.7** 使用拉格朗日方法，将下列二次型化为标准形
$$
\omega(\boldsymbol{x}) = x_1x_2+x_1x_3+x_2x_3.
$$
(10.35)

**解** 由于该表达式中没有形如 `x_i²` 的项，我们进行变量替换
$$
\begin{cases}
x_1 = x^{\prime}_1+x^{\prime}_2,\\
x_2 = x^{\prime}_1-x^{\prime}_2,\\
x_3 = x^{\prime}_3,
\end{cases}
$$
(10.36)
结果得到
$$
\omega(\boldsymbol{x}') = {} & \left[(x^{\prime}_1)²+2x^{\prime}_1x^{\prime}_3+(x^{\prime}_3)²\right]-(x^{\prime}_2)²-(x^{\prime}_3)²
$$
(10.37)
$$
= {} & (x^{\prime}_1+x^{\prime}_3)²-(x^{\prime}_2)²-(x^{\prime}_3)².
$$
(10.38)
新的变量替换
$$
\begin{cases}
y_1 = x^{\prime}_1+x^{\prime}_3,\\
y_2 = x^{\prime}_2,\\
y_3 = x^{\prime}_3
\end{cases}
$$
(10.39)
得到二次型
$$
\omega(\boldsymbol{y}) = y_1²-y_2²-y_3²,
$$
(10.40)
其中 $y_1=\dfrac {1}{2}(x_1+x_2)+x_3$, $y_2=\dfrac {1}{2}(x_1-x_2)$, `y[3] = x[3]`。 $\square$

### 10.3.2 雅可比方法



设二次型 `ω`(`x`) 的矩阵 `A` = (`a` [`ij`]) 的元素构成的以下行列式均不为零：

![ $$\displaystyle \begin{aligned} \Delta_1 = a_{11},\quad \Delta_2 = \begin{vmatrix} a_{11}& a_{12}\\ a_{21}& a_{22} \end{vmatrix},\quad \dots, \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ41.png) (10.41)

![ $$\displaystyle \begin{aligned} \Delta_n= \begin{vmatrix} a_{11} & a_{12} & \dots & a_{1n}\\ a_{21} & a_{22} & \dots & a_{2n}\\ \vdots & \vdots & \ddots & \vdots\\ a_{n1} & a_{n2} & \dots & a_{nn} \end{vmatrix}. \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ42.png) (10.42)

那么，存在一个基 `B` = (`e` [1], `e` [2], …, `e` [`n`])，使得 `ω`(`x`) 可表示为：

![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{z}) = \dfrac{\Delta_1}{\Delta_0}z_1²+\dfrac{\Delta_2}{\Delta_1}z_2²+\dots+\dfrac{\Delta_n}{\Delta_{n-1}}z_n², \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ43.png) (10.43)

其中 `z` [`i`], `i` = 1, 2, …, `n`，表示向量 `x` 在新基 `B` 下的坐标，并且为统一起见，我们假设 Δ[0] = 1。这就是将二次型化为标准形的**雅可比方法**的实质。

与拉格朗日方法相比，雅可比方法的优点在于，转换到基 `B` 是直接的，无需任何中间步骤。

从基 (`e` [1], `e` [2], …, `e` [`n`]) 到标准基 (`c` [1], `c` [2], …, `c` [`n`]) 的转换由以下公式完成：

![ $$\displaystyle \begin{aligned} \boldsymbol{c}_i & = \sum_{j=1}^i \eta_{ij} \boldsymbol{e}_j,\quad i=1,2,\dots,n, \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ44.png) (10.44)

![ $$\displaystyle \begin{aligned} \eta_{ij} & = (-1)^{i+j}\dfrac{\Delta_{i-1,j}}{\Delta_{i-1}}, \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ45.png) (10.45)

其中 Δ[`i`−1,`j`] 是由矩阵 (`a` [`ij`]) 中位于行号 `k` = 1, 2, …, `i` − 1 与列号 `k` = 1, 2, …, `j` − 1, `j` + 1, …, `i` 的交点处的元素所构成的子矩阵的行列式。

请注意，引入的行列式 Δ[1], Δ[2], …, Δ[`n`] 称为二次型矩阵的**角子式**。

二次型的**秩**是非零系数 `λ` [`i`] ≠ 0 的个数。

让我们引入以下记号：

*   `n` [+]—正系数 `λ` [`i`] > 0 的个数，
*   `n` [−]—负系数 `λ` [`i`] < 0 的个数，
*   `n` [0]—等于零的系数 `λ` [`i`] = 0 的个数。

有序的非负整数集 (`n` [+], `n` [−], `n` [0]) 称为二次型的**符号差**。

如果对于任意非零 `x`，不等式

![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) > 0 \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ46.png) (10.46)

成立，则二次型 `ω`(`x`) 称为**正定**的；如果 `ω`(`x`) < 0 成立，则称为**负定**的。

如果存在这样的 `x` [1] 和 `x` [2]，使得以下不等式成立

![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}_1) >0,\quad \omega(\boldsymbol{x}_2) < 0\. \end{aligned} $$ ](img/480021_1_En_10_Chapter_TeX_Equ47.png) (10.47)

则二次型 `ω`(`x`) 称为**变号**的。

### 西尔维斯特准则^(⁴³)

*对于二次型* `ω`(`x`) *的正定性，其矩阵的所有主子式均为正数是必要且充分的：* Δ[1] > 0, Δ[2] > 0, …, Δ[`n`] > 0。

*对于二次型* `ω`(`x`) *的负定性，其矩阵的角子式的符号交替且* Δ[1] < 0 *是必要且充分的。*

### 惯性定律

*将二次型化为标准形后，具有正（负）系数的项数不依赖于获得这种表示所使用的方法。*

## 复习题

1.  定义双线性型。
2.  列举双线性型的线性性质。
3.  什么样的双线性型称为对称的和正定的？
4.  定义二次型。
5.  解释为什么任意二次型的矩阵总可以认为是**对称**的。
6.  什么样的双线性型称为二次型的**极型**？
7.  如何确定二次型的**秩**？
8.  **退化**二次型与**非退化**二次型有什么区别？
9.  解释将二次型化为对角形的方法：拉格朗日方法和雅可比方法。
10. 如何确定二次型矩阵的**角子式**？
11. 阐述**西尔维斯特准则**。
12. 什么是二次型的**惯性定律**？

## 习题

1.  10.1. 对于向量 `x` = (`x` [1], `x` [2]) ∈ ℝ² 和 `y` = (`y` [1], `y` [2]) ∈ ℝ²，下列函数 `F`(`x`, `y`) 中哪些是双线性型？
    1.  (1) `F`(`x`, `y`) = `x` [1] `y` [1] + `x` [2] `y` [2];
    2.  (2) `F`(`x`, `y`) = √2;
    3.  (3) `F`(`x`, `y`) = (`x` [1] − `y` [1])² − (`x` [2] − `y` [2])²;
    4.  (4) `F`(`x`, `y`) = 4`x` [2] `y` [2].

2.  10.2. 求与下列形式极型的双线性型：
    1.  (1) `x` [1]² − 2`x` [1]`x` [2] + 3`x` [1]`x` [3] + 7`x` [3]²;
    2.  (2) −2`x` [1]² + 3`x` [1]`x` [3] + `x` [2]`x` [3];
    3.  (3) 3`x` [1]`x` [3] + `x` [2]²;
    4.  (4) `x` [1]² + 4`x` [1]`x` [2] + 4`x` [1]`x` [3] − 4`x` [2]² − 2`x` [2]`x` [3] − `x` [3]².

3.  10.3. 将下列三个变量的二次型化为标准形：
    1.  (1) `x` [1]² + 2`x` [1]`x` [2] + 4`x` [1]`x` [3] − 4`x` [3]²;
    2.  (2) `x` [1] `x` [2] + `x` [1] `x` [3] − 6`x` [2] `x` [3];
    3.  (3) −2`x` [1]² − 7`x` [1]`x` [3];
    4.  (4) `x` [1]² − 4`x` [1]`x` [2] + 12`x` [1]`x` [3] − `x` [2]² + 4`x` [2]`x` [3] + 3`x` [3]².

4.  10.4. 将下列四个变量的二次型化为标准形：
    1.  (1) `x` [1]² + 2`x` [1]`x` [2] + 2`x` [1]`x` [3] + 2`x` [1]`x` [4] + 3`x` [2]² + 6`x` [2]`x` [3] + 8`x` [2]`x` [4] + `x` [3]² + 2`x` [3]`x` [4] + `x` [4]²;
    2.  (2) `x` [1] `x` [2] + `x` [1] `x` [4] + `x` [2] `x` [3] + `x` [3] `x` [4];
    3.  (3) −5`x` [1]² + 2`x` [1]`x` [4] + 3`x` [2]² + `x` [2]`x` [3] − 2`x` [2]`x` [4] − `x` [3]² + 2`x` [3]`x` [4] + `x` [4]²;
    4.  (4) `x` [1]² + `x` [1]`x` [2] + `x` [1]`x` [3] + `x` [1]`x` [4] + `x` [2]² + `x` [2]`x` [3] + `x` [2]`x` [4] + `x` [3]² + `x` [3]`x` [4] + `x` [4]².

5.  10.5. 下列二次型中哪些是正定的、负定的和变号的？
    1.  (1) `x` [1]² + `x` [1]`x` [2] + `x` [2]²;
    2.  (2) `x` [1]² − 9`x` [1]`x` [2] + `x` [2]².




### 3. (3)

`x_1 x_2 + 2x_1 x_4 + 3x_2 x_3 + 4x_3 x_4`

### 4. (4)

`x_1 x_2 + x_3 x_4`

### 6. ∗10.6

对于实参数 `a` 取何值时，二次型：

$$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = ax_1²+2x_1x_2+(10-a)x_2² \end{aligned} $$

是正定的和负定的？

### 7. ∗10.7

证明形式 $$\sum \limits _{i,j=1}^n \dfrac {x_i x_j}{i+j-1}$$ 是正定的。

## 答案与解答

### 10.1

*答案：*

第 (1) 项和第 (4) 项中的函数是双线性形式。

### 10.2

*解答。*

使用极化形式的公式 (10.14)：

1.  (1)
    $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) & =\dfrac{1}{2}\big[ \omega(\boldsymbol{x}+\boldsymbol{y}) - \omega(\boldsymbol{x}) - \omega(\boldsymbol{y})\big]\\ & = \dfrac{1}{2}\big[ (x_1+y_1)²-2(x_1+y_1)(x_2+y_2)\\ & \quad +3(x_1+y_1)(x_3+y_3) +7(x_3+y_3)² \\ & \quad -(x_1²-2x_1x_2+3x_1x_3+7x_3²)-(y_1²-2y_1y_2+3y_1y_3+7y_3²) \big] \\ & = x_1y_1 - x_1y_2 + \dfrac{3}{2}x_1y_3 - x_2y_1 + \dfrac{3}{2}x_3y_1 + 7 x_3y_3; \end{aligned} $$

2.  (2)
    $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) & =\dfrac{1}{2}\big[ -2(x_1+y_1)²+3(x_1+y_1)(x_3+y_3)+(x_2+y_2)(x_3+y_3) \\ & \quad -(-2x_1²+3x_1x_3+x_2x_3)-(-2y_1²+3y_1y_3+y_2y_3) \big] \\ & = -2x_1y_1 + \dfrac{3}{2}x_1y_3 + \dfrac{1}{2}x_2y_3 + \dfrac{3}{2}x_3y_1 + \dfrac{1}{2}x_3y_2; \end{aligned} $$

3.  (3)
    $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) & = \dfrac{1}{2}\big[ 3(x_1+y_1)(x_3+y_3)+(x_2+y_2)² \\ & \quad -(3x_1x_3+x_2²)-(3y_1y_3+y_2²) \big] \\ & = \dfrac{3}{2}x_1y_3 + x_2y_2 + \dfrac{3}{2}x_3y_1; \end{aligned} $$

4.  (4)
    $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y})& =\dfrac{1}{2}\big[(x_1+y_1)(x_1+y_1)+4(x_1+y_1)(x_2+y_2)\\ & \quad +4(x_1+y_1)(x_3+y_3)\\ & \quad -4(x_2+y_2)²-2(x_2+y_2)(x_3+y_3)-(x_3+y_3)(x_3+y_3) \\ & \quad -(x_1²+4x_1x_2+4x_1x_3-4x_2²-2x_2x_3-x_3²) \\ & \quad -(y_1²+4y_1y_2+4y_1y_3-4y_2²-2y_2y_3-y_3²) \big] \\ & = x_1y_1 + 2x_1y_2 + 2x_1y_3 + 2x_2y_1 - x_2y_3 - 4x_2y_2\\ & \quad + 2x_3y_1 - x_3y_2 - x_3y_3\. \end{aligned} $$

### 10.3

*解答。*

1.  (1)
    变换表达式：
    $$\displaystyle \begin{aligned} & x_1²+2x_1x_2+4x_1x_3-4x_3² \\ & \quad = x_1²+2x_1(x_2+2x_3)+(x_2+2x_3)²-(x_2+2x_3)²-4x_3² \\ & \quad = (x_1+x_2+2x_3)²-(x_2+2x_3)²-(2x_3)²\. \end{aligned} $$
    更换变量：
    $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1+x_2+2x_3,\\ y_2 = x_2+2x_3,\\ y_3 = 2x_3\. \end{cases} \end{aligned}$$
    我们得到标准形式的二次型：
    $$\displaystyle \begin{aligned} y_1²-y_2²-y_3²\. \end{aligned}$$

2.  (2)
    更换变量：
    $$\displaystyle \begin{aligned} \begin{cases} x_1 = x_1^{\prime}+x_2^{\prime},\\ x_2 = x_1^{\prime}-x_2^{\prime},\\ x_3 = x_3^{\prime}. \end{cases} \end{aligned}$$
    变换表达式：
    $$\displaystyle \begin{aligned} & x_1x_2+x_1x_3-6x_2x_3 \\ & \quad = (x_1^{\prime}+x_2^{\prime})(x_1^{\prime}-x_2^{\prime})+(x_1^{\prime}+x_2^{\prime})x_3^{\prime}-6(x_1^{\prime}-x_2^{\prime})x_3^{\prime} \\ & \quad = (x_1^{\prime})²-(x_2^{\prime})²+x_1^{\prime}x_3^{\prime}+x_2^{\prime}x_3^{\prime}-6x_1^{\prime}x_3^{\prime}+6x_2^{\prime}x_3^{\prime} \\ & \quad = (x_1^{\prime})²-(x_2^{\prime})²-5x_1^{\prime}x_3^{\prime}+7x_2^{\prime}x_3^{\prime} \\ & \quad = (x_1^{\prime})²-5x_1^{\prime}x_3^{\prime}+\left(\dfrac{5}{2}x_3^{\prime}\right)²-\left(\dfrac{5}{2}x_3^{\prime}\right)²+7x_2^{\prime}x_3^{\prime}-(x_2^{\prime})² \\ & \quad = \left(x_1^{\prime}-\dfrac{5}{2}x_3^{\prime}\right)² + 7x_2^{\prime}x_3^{\prime} - (x_2^{\prime})² - \left(\dfrac{5}{2}x_3^{\prime}\right)² \\ & \quad = \left(x_1^{\prime}-\dfrac{5}{2}x_3^{\prime}\right)²-\left(x_2^{\prime}-\dfrac{7}{2}x_3^{\prime}\right)²-\left(\dfrac{5}{2}x_3^{\prime}\right)²-\left(\dfrac{7}{2}x_3^{\prime}\right)² \\ & \quad = \left(x_1^{\prime}-\dfrac{5}{2}x_3^{\prime}\right)²-\left(x_2^{\prime}-\dfrac{7}{2}x_3^{\prime}\right)²+6(x_3^{\prime})²\. \end{aligned} $$
    更换变量：
    $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1^{\prime}-\dfrac{5}{2}x_3^{\prime} = \dfrac{1}{2}(x_1+x_2-5x_3), \\ y_2 = x_2^{\prime}-\dfrac{7}{2}x_3^{\prime} = \dfrac{1}{2}(x_1-x_2-7x_3), \\ y_3 = \sqrt{6}x_3^{\prime}. \end{cases} \end{aligned}$$
    我们得到标准形式的二次型：
    $$\displaystyle \begin{aligned} y_1²-y_2²+y_3²\. \end{aligned}$$

3.  (3)
    变换表达式：
    $$\displaystyle \begin{aligned} & -2x_1²-7x_1x_3 \\ & \quad = -\left(\sqrt{2}x_1\right)²-7x_1x_3 - \left(\dfrac{7\sqrt{2}}{4}x_3\right)²+\left(\dfrac{7\sqrt{2}}{4}x_3\right)² \\ & \quad = \left(\sqrt{2}x_1+\dfrac{7\sqrt{2}}{4}x_3\right)²+\left(\dfrac{7\sqrt{2}}{4}x_3\right)²\. \end{aligned} $$
    更换变量：
    $$\displaystyle \begin{aligned} \begin{cases} y_1 = \sqrt{2x_1}+\dfrac{7\sqrt{2}}{4}x_3, \\ y_2 = \dfrac{7\sqrt{2}}{4}x_3\. \end{cases} \end{aligned}$$
    我们得到标准形式的二次型：
    $$\displaystyle \begin{aligned} -y_1²+y_2²\. \end{aligned}$$

4.  (4)
    变换表达式：
    $$\displaystyle \begin{aligned} & x_1²-4x_1x_2+12x_1x_3-x_2²+4x_2x_3+3x_3² \\ & \quad = x_1²-4x_1(x_2-3x_3)+(2x_2-6x_3)²\\ & \qquad -(2x_2-6x_3)²-x_2²+4x_2x_3+3x_3² \\ & \quad = (x_1-2x_2+6x_3)²-4x_2²+24x_2x_3-36x_3²-x_2²+4x_2x_3+3x_3² \\ & \quad = (x_1-2x_2+6x_3)²-5x_2²+28x_2x_3-33x_3² \\ & \quad = (x_1-2x_2+6x_3)²-\left(\sqrt{5}x_2\right)²+28x_2x_3\\ & \qquad -\left(\dfrac{14\sqrt{5}}{5}x_3\right)²+\left(\dfrac{14\sqrt{5}}{5}x_3\right)²-33x_3² \\ & \quad = (x_1-2x_2+6x_3)²-\left(\sqrt{5}x_2-\dfrac{14\sqrt{5}}{5}x_3\right)²+\dfrac{31}{5}x_3²\. \end{aligned} $$
    更换变量：
    $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1-2x_2+6x_3, \\ y_2 = \sqrt{5}\left(x_2-\dfrac{14}{5}x_3\right), \\ y_3 = \sqrt{\dfrac{31}{5}}x_3\. \end{cases} \end{aligned}$$
    我们得到标准形式的二次型：
    $$\displaystyle \begin{aligned} y_1²-y_2²+y_3²\. \end{aligned}$$

### 10.4

*解答。*




1.  (1)变换表达式：
    $$
    \begin{aligned}
    & x_1²+2x_1x_2+2x_1x_3+2x_1x_4+3x_2²+6x_2x_3+8x_2x_4+x_3²+2x_3x_4+x_4² \\
    &\quad = x_1²+2x_1(x_2+x_3+x_4)+(x_2+x_3+x_4)²-(x_2+x_3+x_4)²\\
    &\qquad +3x_2²+6x_2x_3+8x_2x_4+x_3²+2x_3x_4+x_4² \\
    &\quad = (x_1+x_2+x_3+x_4)²-x_2²-2x_2x_3-2x_2x_4-x_3²-2x_3x_4-x_4²\\
    &\qquad +3x_2²+6x_2x_3+8x_2x_4+x_3²+2x_3x_4+x_4² \\
    &\quad = (x_1+x_2+x_3+x_4)²+2x_2²+4x_2x_3+6x_2x_4 \\
    &\quad = (x_1+x_2+x_3+x_4)² + \left(\sqrt{2}x_2\right)²+2x_2(2x_3+3x_4)\\
    &\quad +\dfrac{1}{2}(2x_3+3x_4)²-\dfrac{1}{2}(2x_3+3x_4)² \\
    &\quad = (x_1+x_2+x_3+x_4)²+\left(\sqrt{2}x_2+\sqrt{2}x_3+\dfrac{3\sqrt{2}}{2}x_4\right)²\\
    &\qquad -\left(\sqrt{2}x_3+\dfrac{3\sqrt{2}}{2}x_4\right)².
    \end{aligned}
    $$
    作变量替换：
    $$
    \begin{cases}
    y_1 = x_1+x_2+x_3+x_4, \\
    y_2 = \sqrt{2}x_2+\sqrt{2}x_3+\dfrac{3\sqrt{2}}{2}x_4, \\
    y_3 = \sqrt{2}x_3+\dfrac{3\sqrt{2}}{2}x_4.
    \end{cases}
    $$
    我们得到规范形式的二次型：
    $$
    y_1²+y_2²-y_3².
    $$

2.  (2)作变量替换：
    $$
    \begin{cases}
    x_1 = x_1^{\prime}+x_2^{\prime}, \\
    x_2 = x_1^{\prime}-x_2^{\prime}, \\
    x_3 = x_3^{\prime}+x_4^{\prime}, \\
    x_4 = x_3^{\prime}-x_4^{\prime}.
    \end{cases}
    $$
    变换表达式：
    $$
    \begin{aligned}
    & x_1x_2+x_1x_4+x_2x_3+x_3x_4 \\
    &\quad = (x_1^{\prime}+x_2^{\prime})(x_1^{\prime}-x_2^{\prime})+(x_1^{\prime}+x_2^{\prime})(x_3^{\prime}-x_4^{\prime})\\
    &\qquad +(x_1^{\prime}-x_2^{\prime})(x_3^{\prime}+x_4^{\prime})+(x_3^{\prime}+x_4^{\prime})(x_3^{\prime}-x_4^{\prime}) \\
    &\quad = (x_1^{\prime})²-(x_2^{\prime})²+2x_1^{\prime}x_3^{\prime}-2x_2^{\prime}x_4^{\prime}+(x_3^{\prime})²-(x_4^{\prime})² \\
    &\quad = (x_1^{\prime})²+2x_1^{\prime}x_3^{\prime}+(x_3^{\prime})²-(x_2^{\prime})²-2x_2^{\prime}x_4^{\prime}-(x_4^{\prime})² \\
    &\quad = (x_1^{\prime}+x_3^{\prime})²-(x_2^{\prime}+x_4^{\prime})².
    \end{aligned}
    $$
    作变量替换：
    $$
    \begin{cases}
    y_1 = x_1^{\prime}+x_3^{\prime} = \dfrac{1}{2}(x_1+x_2+x_3+x_4), \\
    y_2 = x_2^{\prime}+x_4^{\prime} = \dfrac{1}{2}(x_1-x_2+x_3-x_4).
    \end{cases}
    $$
    我们得到规范形式的二次型：
    $$
    y_1²-y_2².
    $$

3.  (3)变换表达式：
    $$
    \begin{aligned}
    &-5x_1²+2x_1x_4+3x_2²+x_2x_3-2x_2x_4-x_3²+2x_3x_4+x_4² \\
    &\quad =x_4²+2x_4(x_1-x_2+x_3)+(x_1-x_2+x_3)²\\
    &\qquad -(x_1-x_2+x_3)²-5x_1²+3x_2²+x_2x_3-x_3² \\
    &\quad = (x_1-x_2+x_3+x_4)²-6x_1²+2x_1x_2+2x_2²-2x_1x_3+3x_2x_3-2x_3² \\
    &\quad = (x_1-x_2+x_3+x_4)²-\left(\sqrt{6}x_1\right)²+2x_1(x_2-x_3)-\left(\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)²\\
    &\qquad +\left(\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)²+2x_2²+3x_2x_3-2x_3² \\
    &\quad = (x_1-x_2+x_3+x_4)²-\left(\sqrt{6}x_1-\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)²\\
    &\qquad +\dfrac{13}{6}x_2²+\dfrac{8}{3}x_2x_3-\dfrac{11}{6}x_3² \\
    &\quad = (x_1-x_2+x_3+x_4)²-\left(\sqrt{6}x_1-\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)²\\
    &\qquad +\left(\sqrt{\dfrac{13}{6}}x_2\right)²+\dfrac{8}{3}x_2x_3+\left(\dfrac{8\sqrt{78}}{78}x_3\right)²- \left(\dfrac{8\sqrt{78}}{78}x_3\right)²-\dfrac{11}{6}x_3² \\
    &\quad = (x_1-x_2+x_3+x_4)²-\left(\sqrt{6}x_1-\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)²\\
    &\qquad +\left(\sqrt{\dfrac{13}{6}}x_2+\dfrac{8\sqrt{78}}{78}x_3\right)²-\left(\sqrt{\dfrac{69}{26}}x_3\right)².
    \end{aligned}
    $$
    作变量替换：
    $$
    \begin{cases}
    y_1 = x_1-x_2+x_3+x_4, \\
    y_2 = \sqrt{6}x_1-\dfrac{\sqrt{6}}{6}(x_2-x_3), \\
    y_3 = \sqrt{\dfrac{13}{6}}x_2+\dfrac{8\sqrt{78}}{78} x_3, \\
    y_4 = \sqrt{\dfrac{69}{26}}x_3.
    \end{cases}
    $$
    我们得到规范形式的二次型：
    $$
    y_1²-y_2²+y_3²-y_4².
    $$

4.  (4)变换表达式：
    $$
    \begin{aligned}
    & x_1²+x_1x_2+x_1x_3+x_1x_4+x_2²+x_2x_3+x_2x_4+x_3²+x_3x_4+x_4² \\
    &\quad = x_1²+x_1(x_2+x_3+x_4)+\dfrac{1}{2}(x_2+x_3+x_4)²-\dfrac{1}{2}(x_2+x_3+x_4)²\\
    &\qquad +x_2²+x_2x_3+x_2x_4+x_3²+x_3x_4+x_4² \\
    &\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)²+\dfrac{3}{4}x_2²+\dfrac{1}{2}x_2x_3+\dfrac{1}{2}x_2x_4\\
    &\qquad +\dfrac{3}{4}x_3²+\dfrac{1}{2}x_3x_4+\dfrac{3}{4}x_4² \\
    &\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)²+\left(\dfrac{\sqrt{3}}{2}x_2\right)²\\
    &\qquad +\dfrac{1}{2}x_2(x_3+x_4)+\left(\dfrac{\sqrt{3}}{6}(x_3+x_4)\right)² \\
    &\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)²+\left(\dfrac{\sqrt{3}}{2}x_2+\dfrac{\sqrt{3}}{6}(x_3+x_4)\right)²\\
    &\qquad +\dfrac{2}{3}x_3²+\dfrac{1}{3}x_3x_4+\dfrac{2}{3}x_4²\\
    &\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)²+\left(\dfrac{\sqrt{3}}{2}x_2+\dfrac{\sqrt{3}}{6}(x_3+x_4)\right)²\\
    &\qquad +\left(\sqrt{\dfrac{2}{3}}x_3\right)²+\dfrac{1}{3}x_3x_4+\left(\dfrac{\sqrt{6}}{12}x_4\right)²-\left(\dfrac{\sqrt{6}}{12}x_4\right)²+\dfrac{2}{3}x_4² \\
    &\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)²+\left(\dfrac{\sqrt{3}}{2}x_2+\dfrac{\sqrt{3}}{6}(x_3+x_4)\right)²\\
    &\quad +\left(\sqrt{\dfrac{2}{3}}x_3+\dfrac{\sqrt{6}}{12}x_4\right)²+\left(\dfrac{\sqrt{10}}{4}x_4\right)².
    \end{aligned}
    $$
    作变量替换：
    $$
    \begin{cases}
    y_1 = x_1+\dfrac{1}{2}(x_2+x_3+x_4), \\
    y_2 = \dfrac{\sqrt{3}}{2}x_2+\dfrac{\sqrt{3}}{6}(x_3+x_4), \\
    y_3 = \sqrt{\dfrac{2}{3}}x_3+\dfrac{\sqrt{6}}{12}x_4, \\
    y_4 = \dfrac{\sqrt{10}}{4}x_4.
    \end{cases}
    $$
    我们得到规范形式的二次型：
    $$
    y_1²+y_2²+y_3²+y_4².
    $$

## 10.5 解答

1.  (1)写出二次型的矩阵：
    $$
    \begin{bmatrix}
    1 & \dfrac{1}{2} \\
    \dfrac{1}{2} & 1
    \end{bmatrix}.
    $$
    使用西尔维斯特准则。为此，计算顺序主子式：
    $$
    \begin{vmatrix} 1 \end{vmatrix} = 1 > 0,\quad \begin{vmatrix} 1 & \dfrac{1}{2}\\ \dfrac{1}{2} & 1 \end{vmatrix} = 1-\left(\dfrac{1}{2}\right)² > 0.
    $$
    因此，该二次型是正定的。



## 10.6

**解。**

写出二次型的矩阵：
$$
\begin{bmatrix} a & 1\\ 1 & 10-a \end{bmatrix}.
$$
使用西尔维斯特准则。为此，计算顺序主子式：
$$
\begin{vmatrix} a \end{vmatrix} = a;\quad \begin{vmatrix} a & 1\\ 1 & 10-a \end{vmatrix} = a(10-a)-1.
$$
为了使二次型正定，当且仅当两个主子式都为正：
$$
\begin{cases} a>0,\\ a(10-a)-1>0; \end{cases}\Rightarrow \begin{cases} a>0,\\ a²-10a+1<0; \end{cases}
$$
$$
\Rightarrow \begin{cases} a>0,\\ a\in \left(5-2\sqrt{6}, 5+2\sqrt{6}\right). \end{cases}
$$
为了使二次型负定，当且仅当一阶主子式为负，且二阶主子式为正：
$$
\begin{cases} a<0,\\ a\in \left(5-2\sqrt{6}, 5+2\sqrt{6}\right). \end{cases}
$$
此方程组无解；因此，对于任何 `a` 值，该二次型都不能是负定的。

考虑主子式等于零的情况：
$$
a = 0,\quad \omega(\boldsymbol{x}) = 2x_1x_2+10x_2²;
$$
`ω(x)` 可以取负值，例如，当 `x[1] = -10`，`x[2] = 1` 时；
$$
a = 5-2\sqrt{6},
$$
$$
\begin{aligned}
\omega(\boldsymbol{x}) &= \left(5-2\sqrt{6}\right)x_1²+2x_1x_2+\left(5+2\sqrt{6}\right)x_2² \\
&= \left(\sqrt{5-2\sqrt{6}}x_1\right)²+2x_1x_2+\left(\sqrt{5+2\sqrt{6}}x_2\right)² \\
&= \left(\sqrt{5-2\sqrt{6}}x_1+\sqrt{5+2\sqrt{6}}x_2\right)².
\end{aligned}
$$
显然，对于所有 `x ≠ 0`，不等式 `ω(x) > 0` 成立。

当 `a = 5+2\sqrt{6}` 时，推理类似。

我们得到最终答案：该二次型正定当且仅当 `a ∈ [5-2\sqrt{6}, 5+2\sqrt{6}]`。

## 10.7

**解。**

通过引入辅助变量 `t` 进行积分来变换表达式：
$$
\sum_{i,j=1}^n \dfrac{x_i x_j}{i+j-1} = \sum_{i,j=1}^n \int\limits_{0}^{1}x_i x_j t^{i+j-2}dt = \int\limits_{0}^{1}\Big(\sum_{i=1}^n x_i t^{i-1}\Big)²dt.
$$
容易看出，当 `x[1], x[2], …, x[n]` 不全为零且 `t > 0` 时，表达式 `(\sum_{i=1}^n x_i t^{i-1})²` 总是大于零。

初始二次型是正定的，因为它是正定形式的积分。

---

# 11. 二次曲线

谢尔盖·库尔加林 和 谢尔盖·博尔祖诺夫

(1) 沃罗涅日国立大学数字技术系，沃罗涅日，俄罗斯

**二次曲线**的一般**方程**具有形式
$$
Ax² + 2Bxy + Cy² + 2Dx + 2Ey + F = 0,
$$
(11.1)
其中实系数 `A`、`B`、`C` 不同时为零。

表达式 `Ax² + 2Bxy + Cy²` 称为该曲线方程的**二次项**，`2Dx + 2Ey` 称为**一次项**，`F` 称为**常数项**。

在所谓的**标准坐标系**中，二次曲线的方程具有最简单的**标准**形式。

让我们根据标准形式对二次曲线进行分类。

## 11.1 椭圆

**椭圆**是一种二次曲线，在某个笛卡尔直角坐标系中由方程定义
$$
\dfrac{x²}{a²}+\dfrac{y²}{b²}=1,
$$
(11.2)
其中 `a ≥ b > 0`。数字 `a` 和 `b` 分别称为椭圆的**长半轴**和**短半轴**。

点 `(±a, 0)` 和 `(0, ±b)` 称为椭圆的**顶点**，而 `(±c, 0)`（其中 `c = \sqrt{a²-b²}`）是其**焦点**。我们将焦点记为 `F[1]` 和 `F[2]`。图 11.1 示意性地显示了标准坐标系中的椭圆。

![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig1_HTML.png](img/480021_1_En_11_Fig1_HTML.png)

图 11.1

椭圆 `\dfrac{x²}{a²}+\dfrac{y²}{b²}=1`。准线 `x = ±a/ε` 由虚线表示。

当常数 `a = b` 时，椭圆退化为**圆**。

从几何角度看，椭圆是平面上点的集合，对于其中的每个点，到两个指定点 `F[1]` 和 `F[2]`（焦点）的距离之和是常数，且等于 `2a > F[1]F[2]`。**焦距**，即 `F[1]` 和 `F[2]` 之间的距离，等于 `2c`。



非负数 `ε = c/a < 1` 定义了椭圆在横坐标轴上的“压缩”程度，被称为**离心率**。`ε` 的值越大，“压缩”越明显（见图 11.2）。显而易见，圆的离心率等于 `ε = √(a² - b²)/a = 0`。因此，我们可以说，椭圆是通过将圆在 `Ox` 轴上压缩而得到的，此时其所有点的纵坐标都按相同的比例 `b/a` 减小。

![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig2_HTML.png](img/480021_1_En_11_Fig2_HTML.png)

图 11.2

具有不同离心率的椭圆：`ε = 0`（实线），`ε = 0.7`（虚线），`ε = 0.9`（点划线）

**定理 11.1** *椭圆上任意一点 `P(x, y)` 到每个焦点的距离等于*
```
r₁ = PF₁ = a - εx,  r₂ = PF₂ = a + εx.
```
(11.3)

椭圆有两条**准线**——形式为 `x = ±a/ε` 的直线。它们在图 11.1 中以虚线表示。圆没有准线。位于 `Oy` 轴同一侧的准线和焦点将被视为相互对应。

**定理 11.2** *对于椭圆上的任意一点，其到焦点的距离与到相应准线的距离之比等于椭圆的离心率。*

让我们考虑椭圆与直线的相互位置关系。任意一条直线要么不与椭圆相交，要么与之相交于一个或两个点。如果只有一个公共点，则该直线是**切线**。椭圆上的任何一点都恰好有一条切线通过。

椭圆在点 `P₀(x₀, y₀)` 处的切线方程为：
```
xx₀/a² + yy₀/b² = 1.
```
(11.4)

椭圆具有以下**光学性质**：从一个焦点发出的光束，经椭圆镜面反射后，会通过另一个焦点，即聚焦于该点。这解释了“焦点”一词源于光学的由来。

**例 11.1**

求坐标轴与椭圆 `x²/9 + y²/4 = 1` 在点 `(3/2, √3)` 处所作切线的交点。

**解** 将切点记为 `P₀`，并验证其属于椭圆：
```
(3/2)²/9 + (√3)²/4 = 1, 即 1 = 1 --- 成立。
```
(11.5) 考虑到椭圆的半轴长为 `a = 3` 和 `b = 2`，将点 `P₀(x₀, y₀)` 的坐标代入切线方程 (11.4)：
```
(3/2)x/9 + √3 y/4 = 1.
```
(11.6) 因此，直线的一般方程为 `2x + 3√3 y - 12 = 0`（见图 11.3）。该直线与坐标轴的交点为 `(6, 0)` 和 `(0, 4/√3)`。`□`

![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig3_HTML.png](img/480021_1_En_11_Fig3_HTML.png)

图 11.3

例 11.1 图示 椭圆 `x²/9 + y²/4 = 1` 及其在点 `P₀(3/2, √3)` 处的切线

将椭圆视为压缩圆的思想，引出了另一种以**参数形式**定义椭圆的方法。

根据以下公式变换坐标
```
x' = x,  y' = (b/a)y.
```
(11.7) 经过这样的变换，圆 `x² + y² = a²` 在新坐标系下变为椭圆 `(x')²/a² + (y')²/b² = 1`。众所周知，例如从数学分析课程 [76] 中可知，任何圆都可以用参数形式表示为
```
x = a cos t,
y = a sin t,
```
(11.8) 其中实数 `t` 取属于区间 `0, 2π)` 的值。由 ([11.7) 可知，半轴为 `a` 和 `b` 的椭圆的参数表示形式为：
```
x = a cos t,
y = b sin t,  其中 0 ≤ t < 2π.
```
(11.9) 参数 `t` 被称为**离心角**。

## 11.2 双曲线

**双曲线**是一种二阶曲线，在某个笛卡尔直角坐标系中由方程定义
```
x²/a² - y²/b² = 1,
```
(11.10) 其中 `a, b > 0`（见图 11.4）。数字 `a` 和 `b` 分别称为双曲线的**实半轴**和**虚半轴**。

![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig4_HTML.png](img/480021_1_En_11_Fig4_HTML.png)

图 11.4

双曲线 `x²/a² - y²/b² = 1`。渐近线 `y = ±(b/a)x` 以细实线表示，准线 `x = ±a/ε` 以虚线表示

与作为连通曲线的椭圆不同，双曲线由两个连通分支组成：左支和右支（双曲线的叶）。

双曲线的**顶点**是点 `(±a, 0)`。双曲线的**焦点**是点 `F₁(-c, 0)` 和 `F₂(c, 0)`，其中 `c = √(a² + b²)`。

双曲线有**渐近线** `y = ±(b/a)x`，它们定义了曲线在坐标值趋于无穷大时的走向。

双曲线仅包含笛卡尔平面中那些点，这些点到两个给定点 `F₁` 和 `F₂`（焦点）的距离之差的模是常数且等于 `2a < F₁F₂`。焦距等于 `2c`。

对于双曲线，也引入了**离心率** `ε = c/a > 1` 的概念。



定理 11.3*双曲线上任意一点 P*(*x*, *y*) *到两个焦点的距离 r* [1] *, r* [2] *相等*![ $$\displaystyle \begin{aligned} r_1 = PF_1 = \mathit{\text{abs}}(a - \varepsilon x),\quad r_2 = PF_2 = \mathit{\text{abs}}(a + \varepsilon x). \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ11.png)(11.11)

双曲线的**准线**在标准坐标系中由方程![ $$x=\dfrac {a}{\varepsilon }$$ ](img/480021_1_En_11_Chapter_TeX_IEq18.png)和![ $$x=-\dfrac {a}{\varepsilon }$$ ](img/480021_1_En_11_Chapter_TeX_IEq19.png)给出（见图 11.4，其中准线用虚线表示）。位于轴 *Oy* 同一侧的准线和焦点被认为是相互对应的。

定理 11.4

*对于双曲线上任意一点，其到焦点的距离与到相应准线的距离之比等于双曲线的离心率。*

双曲线在点 *P* 0 处的切线方程为：![ $$\displaystyle \begin{aligned} \dfrac{xx_0}{a²}-\dfrac{yy_0}{b²}=1\. \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ12.png)(11.12)

**双曲线的光学性质**：从双曲线一个焦点发出的光线，经双曲线的另一支反射后，其反射光线的延长线会相交于另一个焦点。

对于椭圆和双曲线，在标准坐标系中，坐标原点 *O*(0, 0) 都是曲线的对称中心，因此椭圆和双曲线都属于**中心**曲线类。

在结束关于双曲线的这一节时，我们给出其参数形式的表示：![../images/480021_1_En_11_Chapter/480021_1_En_11_Equ13_HTML.png](img/480021_1_En_11_Equ13_HTML.png)(11.13)其中![ $$t\in \mathbb {R}$$ ](img/480021_1_En_11_Chapter_TeX_IEq20.png)，![ $$\cosh x=(e^x+e^{-x})/2$$ ](img/480021_1_En_11_Chapter_TeX_IEq21.png)是双曲余弦，![ $$\sinh x=(e^x-e^{-x})/2$$ ](img/480021_1_En_11_Chapter_TeX_IEq22.png)是双曲正弦。在此方程组的第一个方程中，符号“+ ”对应双曲线的右支，符号“−”对应左支。

## 11.3 抛物线

抛物线是二阶非中心曲线，由笛卡尔直角坐标系中的标准方程定义：![ $$\displaystyle \begin{aligned} y²=2px, \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ14.png)(11.14)其中 *p* > 0 是抛物线的**焦参数**，或简称**参数**。抛物线的**顶点**是坐标原点 (0, 0)，**焦点**是点 *F*(*p*∕2, 0)。抛物线的**准线**是方程为 *x* = −*p*∕2 的直线（见图 11.5）。![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig5_HTML.png](img/480021_1_En_11_Fig5_HTML.png)

图 11.5

抛物线 *y* ² = 2*px*。准线 *x* = −*p*∕2 用虚线表示

从几何角度看，抛物线是平面上所有点的集合，其中每个点到焦点 *F* 的距离等于到准线的距离。焦点到准线的距离等于参数。

定理 11.5*抛物线上一点 P*(*x*, *y*) *到其焦点的距离等于*![ $$\displaystyle \begin{aligned} r = x + p/2\. \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ15.png)(11.15)

抛物线的离心率被指定为一。

对于抛物线，定理 11.2 和 11.4 的类比重复了其几何性质，这允许我们表述以下推广的陈述。

定理 11.6

*对于椭圆、双曲线或抛物线上任意一点，该点到焦点的距离与到相应准线（对于抛物线是唯一的准线）的距离之比等于曲线的离心率。*

抛物线在点 *P* 0 处的切线方程为：![ $$\displaystyle \begin{aligned} yy_0=p(x+x_0). \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ16.png)(11.16)

**抛物线的光学性质**：从焦点发出的光束，经抛物线镜面反射后，将平行于其对称轴。注意，抛物线的这一性质是抛物面镜和抛物面天线设计的基础。

## 11.4 退化曲线

二阶**退化**曲线是指其标准形式不同于椭圆、抛物线或双曲线方程的曲线。此类曲线存在以下类型：虚椭圆、一对相交直线、一对虚相交直线、一对平行直线、一对虚平行直线和一对重合直线。因此，二阶**非退化**曲线是椭圆、双曲线和抛物线（且仅此而已）。

### 11.4.1 虚椭圆

虚椭圆在标准坐标系中由方程描述：![ $$\displaystyle \begin{aligned} \dfrac{x²}{a²}+\dfrac{y²}{b²}=-1, \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ17.png)(11.17)其中![ $$a\geqslant b &gt; 0$$ ](img/480021_1_En_11_Chapter_TeX_IEq23.png)。

由于实数的平方和不可能等于负数，该曲线不包含任何点。“虚椭圆”这一术语与以下事实相关：当进行变量替换 *x′* = *ix*, *y′* = *iy*（其中![ $$i=\sqrt {-1}$$ ](img/480021_1_En_11_Chapter_TeX_IEq24.png)）时，在新坐标下我们得到椭圆方程（11.2）。

### 11.4.2 一对相交直线

形如![ $$\displaystyle \begin{aligned} \dfrac{x²}{a²}-\dfrac{y²}{b²}=0{} \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ18.png)(11.18)的方程对应一对相交直线。它们的交点是坐标原点。将方程（11.18）写成形式：![ $$\displaystyle \begin{aligned} \left(\dfrac{x}{a}-\dfrac{y}{b}\right)\left(\dfrac{x}{a}+\dfrac{y}{b}\right)=0, \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ19.png)(11.19)我们得出结论：它被两条相交于坐标原点的直线 *y* = *bx*∕*a* 和 *y* = −*bx*∕*a* 上的所有点满足。

### 11.4.3 一对虚相交直线

一对虚相交直线由方程描述：![ $$\displaystyle \begin{aligned} \dfrac{x²}{a²}+\dfrac{y²}{b²}=0\. \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ20.png)(11.20)

平方和等于零当且仅当每个加数都为零：![ $$\dfrac {x}{a}=0$$ ](img/480021_1_En_11_Chapter_TeX_IEq25.png)和![ $$\dfrac {y}{b}=0$$ ](img/480021_1_En_11_Chapter_TeX_IEq26.png)，即 *x* = *y* = 0。这个条件指定了唯一的一个点，该点与坐标原点重合。

### 11.4.4 一对平行直线



方程
$$
\displaystyle \begin{aligned} x²-a²=0, \text{ 其中 }a\neq 0, \end{aligned}
$$
(11.21)
定义了两条平行的竖直线 *x* = *a* 和 *x* = −*a*。

### 11.4.5 一对虚平行线

在标准坐标系中，由方程
$$
\displaystyle \begin{aligned} x²+a²=0 \end{aligned}
$$
(11.22)
指定的二阶曲线，在条件 *a* ≠ 0 下，不包含任何实点。

### 11.4.6 一对重合直线

二阶曲线一般方程的最后一种类型是
$$
\displaystyle \begin{aligned} x²=0\. \end{aligned}
$$
(11.23)
所有位于纵坐标轴上的点的坐标都满足此方程。

因此，根据二阶曲线的标准形式，它们被细分为上述九类，其中最具实际重要性的是椭圆、双曲线和抛物线。

## 11.5 计算二阶曲线与直线切点坐标的算法

考虑一个非退化的二阶曲线，例如椭圆
$$
\dfrac {x²}{a²}+\dfrac {y²}{b²}=1
$$
，以及笛卡尔平面上的任意点 *P* 1。我们提供一个算法，用于计算该曲线与通过 *P* [1] 的直线的切点坐标（参见图 11.6）。

![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig6_HTML.png](img/480021_1_En_11_Fig6_HTML.png)

图 11.6

通过点 *P* [1] 的椭圆
$$
\dfrac {x²}{a²}+\dfrac {y²}{b²}=1
$$
的切线

我们将从推导所求点坐标的解析关系开始。将切点记为 *T* 1 和 *T* 2。在第 7 章“平面上的直线方程”中表明，通过定点 *P*(*x* [1], *y* [1]) 的直线族方程可以写成 *y* − *y* [1] = *k*(*x* − *x* [1]) 的形式，其中 *k* < *∞* 是斜率。垂直切线的情况将单独讨论。

已知椭圆的切线恰好与其相交于一点（参见第 359 页）。因此，未知斜率 *k* 取这样一个值，使得非线性方程组
$$
\displaystyle \begin{aligned} \begin{cases} y-y_1 = k(x-x_1),\\ \dfrac{x²}{a²}+\dfrac{y²}{b²}=1 \end{cases} \end{aligned}
$$
(11.24)
有唯一解。将此方程组的第一个方程代入第二个方程，我们得到二次方程
$$
\displaystyle \begin{aligned} (a²k²+b²)x² - 2a²k(kx_1-y_1)x + a²(kx_1-y_1)² - a²b² = 0\. \end{aligned}
$$
(11.25)
二次方程有唯一根的必要且充分条件是判别式等于零
$$
\displaystyle \begin{aligned} D &amp;= a⁴k²(kx_1-y_1)² + a²\left(a²k²+b²\right)\left(b²-(kx_1-y_1)²\right) \\ &amp;= a²b²\left(a²k²+b²-(kx_1-y_1)²\right) = 0\. \end{aligned}
$$
(11.26)
求解关于变量 *k* 的方程 *D* = 0，可以写出斜率的值：
$$
\displaystyle \begin{aligned} k=\dfrac{x_1y_1\pm\sqrt{b²x_1²+a²y_1²-a²b²}}{x_1²-a²}. \end{aligned}
$$
(11.27)
接下来，我们根据点 *P* [1] 与椭圆的相对位置考虑三种情况。

1.  点 *P* [1] 位于椭圆内部，即
    $$
    \dfrac {x_1²}{a²}+\dfrac {y_1²}{b²}<1
    $$
    。式 (11.27) 中的根式表达式
    $$
    x_1²b²+y_1²a²-a²b²
    $$
    为负，因此在这种情况下没有实数 *k*。因此，不可能通过位于椭圆内部的点 *P* [1] 作切线。

2.  点 *P* [1] 位于椭圆上，即
    $$
    \dfrac {x_1²}{a²}+\dfrac {y_1²}{b²}=1
    $$
    。那么方程 (11.26) 有唯一根
    $$
    k=\dfrac {x_1y_1}{x_1²-a²}
    $$
    ，且 *P* [1] 是切点。

3.  点 *P* [1] 位于椭圆外部，
    $$
    \dfrac {x_1²}{a²}+\dfrac {y_1²}{b²}>1
    $$
    。在这种情况下，有两个可能的 *k* 值满足两条切线。我们将通过将 (11.27) 代入方程 (11.25) 来求切点坐标：
    $$
    \displaystyle \begin{aligned} x_{t1,2} = \dfrac{a²k(kx_1-y_1)}{b²+a²k²},\quad y_{t1,2} = -\dfrac{b²(kx_1-y_1)}{b²+a²k²}.{} \end{aligned}
    $$
    (11.28)

现在，我们考虑一个特殊情况，当 *x* [1] = ±*a* 时，其中一条切线是垂直的（参见图 11.7）。

![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig7_HTML.png](img/480021_1_En_11_Fig7_HTML.png)

图 11.7

当其中一条切线垂直时，椭圆
$$
\dfrac {x²}{a²}+\dfrac {y²}{b²}=1
$$
的切线

在这种情况下，其中一个切点的坐标为 (*a*, 0) 或 (−*a*, 0)，第二个切点根据方程 *D* = 0 计算，这导致条件
$$
k=\pm \dfrac {y_1²-b²}{2ay_1}
$$
，从而得到坐标
$$
\Big (\!\pm {}a\dfrac {b²-y_1²}{b²+y_1²},\dfrac {2b²y_1}{b²+y_1²}\Big )
$$
（如果 *y* [1] ≠ 0），或者得到方程 *x* = ±*a*（如果 *y* [1] = 0）。

因此，我们制定了寻找直线与椭圆切点坐标的算法。

1.  如果
    $$
    \dfrac {x_1²}{a²}+\dfrac {y_1²}{b²}<1
    $$
    ，则没有切点。

2.  如果
    $$
    \dfrac {x_1²}{a²}+\dfrac {y_1²}{b²}=1
    $$
    ，则只有一个切点 (*x* [1], *y* [1])。

3.  如果 *x* [1] = ±*a*，则有两个切点
    (*x* [1], 0) 和
    $$
    \Big (\!\pm {}a\dfrac {b²-y_1²}{b²+y_1²}, \dfrac {2b²y_1}{b²+y_1²}\Big )
    $$
    。



在所有其他情况下，`k[1]` 和 `k[2]` 通过以下公式计算：
![ $$\displaystyle \begin{aligned} k_1=\dfrac{x_1y_1+\sqrt{b²x_1²+a²y_1²-a²b²}}{x_1²-a²}, k_2=\dfrac{x_1y_1-\sqrt{b²x_1²+a²y_1²-a²b²}}{x_1²-a²}, \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ29.png)
(11.29)
所求切点的坐标为：
![ $$\displaystyle \begin{aligned} \left( \dfrac{a²k_1(k_1x_1-y_1)}{b²+a²k_1²}, -\dfrac{b²(k_1x_1-y_1)}{b²+a²k_1²} \right)\!,\; \left( \dfrac{a²k_2(k_2x_1-y_1)}{b²+a²k_2²}, -\dfrac{b²(k_2x_1-y_1)}{b²+a²k_2²} \right). \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ30.png)
(11.30)

## 示例 11.2

让我们将上述算法应用于参数值 `a = 8`、`b = 5` 和 `P1`。我们得到两个切点的坐标：
![ $$T_1\bigg (\dfrac {192}{25},\dfrac {7}{5}\bigg )$$ ](img/480021_1_En_11_Chapter_TeX_IEq40.png)
和 `T2`。
![ $$\square $$ ](img/480021_1_En_11_Chapter_TeX_IEq41.png)

## 复习题

1.  写出二阶曲线的一般方程。
2.  什么曲线称为椭圆？
3.  椭圆的离心率是什么？
4.  定义椭圆的准线。
5.  论述椭圆的光学性质。
6.  什么曲线称为双曲线？
7.  双曲线的离心率是什么？
8.  定义双曲线的准线。
9.  论述双曲线的光学性质。
10. 什么曲线称为抛物线？
11. 抛物线的离心率是什么？
12. 抛物线的准线是如何定义的。
13. 论述抛物线的光学性质。
14. 写出椭圆、双曲线和抛物线的切线方程。
15. 哪些二阶曲线被称为退化曲线？

## 习题

1.  11.1. 对于椭圆
    ![ $$\dfrac {x²}{18}+\dfrac {y²}{9}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq42.png)，
    计算离心率并写出准线方程。
2.  11.2. 求椭圆
    ![ $$\dfrac {x²}{4}+\dfrac {y²}{3}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq43.png)
    到直线的最短距离：
    1.  (1) `x + 2y − 5 = 0`；
    2.  (2) `2x + y − 5 = 0`。
3.  11.3. 给定椭圆 `x² + 4y² = 5`。求在该椭圆上点 `x = 1`、`y = −1` 处的切线方程。
4.  11.4. 求从点 `(−8, 2)` 到椭圆
    ![ $$\dfrac {x²}{24}+\dfrac {y²}{12}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq44.png)
    所引切线的夹角。
5.  ∗11.5. 从笛卡尔坐标平面的哪些点看椭圆
    ![ $$\dfrac {x²}{a²}+\dfrac {y²}{b²}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq45.png)
    是直角？
6.  11.6. **等轴双曲线**的半轴相等：`a = b`。求等轴双曲线的离心率。
7.  11.7. 求双曲线
    ![ $$\dfrac {x²}{a²}-\dfrac {y²}{b²}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq46.png)
    的渐近线之间的夹角。
8.  11.8. 求点 `(4, 0)` 到曲线 `y² − 2x = 0` 的距离。
9.  11.9. 写出抛物线 `y² = 5x` 在最接近点 `M0` 的点处的切线方程。
10. 11.10. 双曲线的参数形式表示（11.13）有一个缺点，即其左右分支由具有不同符号的不同表达式描述。求没有上述缺点的双曲线的参数表示。
11. ∗11.11. 假设已知直线 `Ax + By + C = 0` 与焦距为 `2c` 的椭圆相切。建立该椭圆的方程。
12. 11.12. 求直线 `−3x + 3y − 2 = 0` 与椭圆
    ![ $$\dfrac {x²}{2}+\dfrac {y²}{4}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq47.png)
    在哪些点相交。
13. 11.13. 直线
    ![ $$x - 3y - 2 + 3\sqrt {3} = 0$$ ](img/480021_1_En_11_Chapter_TeX_IEq48.png)
    和双曲线 `x² − y² = 1` 在哪些点相交？
14. 11.14. 直线
    ![ $$x+y-5\sqrt {5}=0$$ ](img/480021_1_En_11_Chapter_TeX_IEq49.png)
    和抛物线 `y² = 6x` 在哪些点相交？
15. 11.15. 水星轨道的离心率等于 `0.2`；长半轴等于 `0.39` 天文单位（a. u.）。计算该行星与太阳的最大和最小距离。
16. 11.16. 地球轨道的离心率等于 `0.017`；长半轴等于一个天文单位。地球到太阳的最大和最小距离是多少？
17. 11.17. 假设已知椭圆的离心率为 `ε = 1∕2`。在标准坐标系中，其一条准线由方程 `x = 12` 指定。计算在该坐标系中，椭圆上横坐标为 `−1` 的点 `M[1]` 到与该准线同侧的焦点的距离。
18. 11.18. 假设已知双曲线的离心率为 `ε = 3∕2`。在标准坐标系中，其一条准线由方程 `x = −4` 指定。计算双曲线上纵坐标为 `9` 的点 `N[1]` 到与该准线同侧的焦点的距离。
19. ∗11.19. 求由椭圆
    ![ $$\dfrac {x²}{a²}+\dfrac {y²}{b²}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq50.png)
    和双曲线右支
    ![ $$\dfrac {x²}{\alpha ²}-\dfrac {y²}{\beta ²}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq51.png)
    所围成区域的面积（见图 11.8，其中所述区域已用颜色高亮显示）。
    ![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig8_HTML.png](img/480021_1_En_11_Fig8_HTML.png)
    图 11.8 由椭圆和双曲线右支围成的区域

## 答案与解答

1.  11.1
    *解答。*
    椭圆的半轴等于
    ![ $$a=\sqrt {18}$$ ](img/480021_1_En_11_Chapter_TeX_IEq52.png)
    和 `b = 3`。计算椭圆的离心率：
    ![ $$\displaystyle \begin{aligned} \varepsilon = \dfrac{c}{a} = \dfrac{\sqrt{a²-b²}}{a} = \dfrac{\sqrt{18-9}}{\sqrt{18}}=\dfrac{1}{\sqrt{2}}. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equb.png)
    写出准线方程：
    ![ $$\displaystyle \begin{aligned} x =\pm\dfrac{a}{\varepsilon}\;\text{ 或 }\; x = \pm 6\. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equc.png)

2.  11.2
    *解答。*



1.  (1)求与椭圆相切且平行于直线 `x + 2y - 5 = 0` 的两条直线的方程。为此，写出椭圆的切线方程：
    $$\displaystyle \begin{aligned}\dfrac{x_0x}{a²}+\dfrac{y_0y}{b²}=1,\end{aligned}$$
    其中 `(x_0, y_0)` 是切点，`a² = 4`，`b² = 3`。因此，切线方程的形式为：
    $$\displaystyle \begin{aligned}y = -\dfrac{3x_0x}{4y_0}+\dfrac{3}{y_0}.\end{aligned}$$
    直线 `x + 2y - 5 = 0` 的斜率等于 `k = -1/2`。众所周知，平行线的斜率相等。因此，以下等式成立：`-\dfrac {3x_0x}{4y_0}=-\dfrac {1}{2}`。此外，点 `(x_0, y_0)` 属于椭圆。由此，我们得到方程组：
    $$\displaystyle \begin{aligned} \begin{cases} -\dfrac{3x_0}{4y_0} = -\dfrac{1}{2},\\ \dfrac{x_0²}{4}+\dfrac{y_0²}{3} = 1\. \end{cases} \end{aligned}$$

    其解集的形式为 `\{\left (1, 3/2\right ),\left (-1, -3/2\right )\}`。

    我们得到切线方程：
    $$\displaystyle \begin{aligned} x+2y-2=0,\quad x+2y+2=0\. \end{aligned}$$

    注意，其中第一条切线离原直线更近，因为以下不等式成立：`abs((-2) - (-5)) < abs(2 - (-5))`（参见问题 7.​13）。

    只剩下求点 `\left (1, 3/2\right )` 到直线 `x + 2y - 5 = 0` 的距离。

    让我们使用公式 (7.​37)：
    $$\displaystyle \begin{aligned} d = \mathrm{abs}(\delta) = \dfrac{\mathrm{abs}(Ax_0+By_0+C)}{\sqrt{A²+B²}} = \dfrac{\mathrm{abs}(1\cdot 1+2\cdot \dfrac{3}{2} - 5)}{\sqrt{1²+2²}} = \dfrac{\sqrt{5}}{5}. \end{aligned}$$

    因此，椭圆 `\dfrac {x²}{4}+\dfrac {y²}{3}=1` 到直线 `x + 2y - 5 = 0` 的最短距离等于 `\dfrac {\sqrt {5}}{5}`。

2.  (2)求与给定椭圆相切且平行于直线 `2x + y - 5 = 0` 的两条直线的方程。类似于本问题的前一项，我们得到关于未知切点坐标 `x_0` 和 `y_0` 的方程组：
    $$\displaystyle \begin{aligned} \begin{cases} -\dfrac{3x_0}{4y_0} = -2,\\ \dfrac{x_0²}{4}+\dfrac{y_0²}{3}=1\. \end{cases} \end{aligned}$$
    我们得到解集 `\left \{\left (\dfrac {8}{\sqrt {19}}, \dfrac {3}{\sqrt {19}}\right ), \left (-\dfrac {8}{\sqrt {19}},-\dfrac {3}{\sqrt {19}}\right )\right \}`。求切线方程：
    $$\displaystyle \begin{aligned} y=-2x+\sqrt{19},\quad y=-2x-\sqrt{19}. \end{aligned}$$

    注意，其中第一条切线离原直线更近，因为以下不等式成立：`\mathrm {abs}(-\sqrt {19}-(-5))&lt;\mathrm {abs}(\sqrt {19}-(-5))`（参见问题 7.​13）。

    点 `\left (\dfrac {8}{\sqrt {19}}, \dfrac {3}{\sqrt {19}}\right )` 到直线 `2x + y - 5 = 0` 的距离将通过公式 (7.​37) 求得：
    $$\displaystyle \begin{aligned} d = \dfrac{\mathrm{abs}(Ax_0+By_0+C)}{\sqrt{A²+B²}} = \dfrac{\mathrm{abs}(2\cdot\dfrac{8}{\sqrt{19}}+1\cdot \dfrac{3}{\sqrt{19}} - 5)}{\sqrt{2²+1²}} = \dfrac{5\sqrt{5}-\sqrt{95}}{5}. \end{aligned}$$

    结果，椭圆 `\dfrac {x²}{4}+\dfrac {y²}{3}=1` 到直线 `2x + y - 5 = 0` 的最短距离等于 `\sqrt {5}-\dfrac {1}{5}\sqrt {95}`。

## 11.3

*解。*

使用椭圆的切线方程 (11.4)：
$$\displaystyle \begin{aligned} \dfrac{xx_0}{a²}+\dfrac{yy_0}{b²}=1\. \end{aligned}$$

在我们的情况下，`a² = 5`，`b²=\dfrac {5}{4}`，`x_0 = 1`，`y_0 = -1`，切线方程的形式为 `\dfrac {x\cdot 1}{5}+\dfrac {y\cdot (-1)}{5/4}=1`，或 `x - 4y - 5 = 0`。

## 11.4

*解。*

根据题意，通过点 `(-8, 2)` 有两条椭圆的切线。

如第 11.5 节（公式 (11.27)）所示，切线的斜率 `k_1` 和 `k_2` 通过以下公式计算：
$$\displaystyle \begin{aligned} k_{1,2}=\dfrac{x_1y_1\pm\sqrt{b²x_1²+a²y_1²-a²b²}}{x_1²-a²}. \end{aligned}$$

我们得到 `k_1 = 1/5`，`k_2 = -1`。

根据 (7.​17)，我们求出两条直线之间的夹角。
$$\displaystyle \begin{aligned} \varphi = \arctan\dfrac{k_1-k_2}{1+k_1k_2} = \arctan\dfrac{1/5-(-1)}{1+(1/5)(-1)}=\dfrac{3}{2}. \end{aligned}$$

因此，椭圆两条切线之间的夹角等于 `\varphi =\arctan \dfrac {3}{2}`。

## 11.5

*解。*

由于从某点 `M(x, y)` 看椭圆呈直角，因此从 `M` 到椭圆的两条切线之间的夹角等于 `\pi/2`。根据第 366 页的公式 (11.27)，切线的斜率 `k_1` 和 `k_2` 等于：
$$\displaystyle \begin{aligned} k_{1,2}=\dfrac{x_1y_1\pm\sqrt{b²x_1²+a²y_1²-a²b²}}{x_1²-a²}. \end{aligned}$$
使用方程 (7.​17) 计算切线之间的夹角 `\varphi`：
$$\displaystyle \begin{aligned} \tan\varphi = \dfrac{k_1-k_2}{1+k_1k_2}, \end{aligned}$$
因此，
$$\displaystyle \begin{aligned} \varphi = \arctan\dfrac{k_1-k_2}{1+k_1k_2} = \arctan \dfrac{2\sqrt{b²x_1²+a²y_1²-a²b²}}{x_1²+y_1²-a²-b²}. \end{aligned}$$

由所得方程可知，如果反正切函数下分数的分母为零：`x_1²+y_1²-a²-b²=0`，则夹角 `\varphi = \pi/2`。



因此，椭圆 $$\dfrac {x²}{a²}+\dfrac {y²}{b²}=1$$ 从平面上所有满足方程 $$\displaystyle \begin{aligned} x²+y²=a²+b²\. \end{aligned}$$ 的点看去，都呈直角。

容易看出，这些点构成一个半径为 $$\sqrt {a²+b²}$$ 的圆。

## 11.6

*解答。*

双曲线的离心率等于 $$\varepsilon =\dfrac {c}{a}$$，其中 $$c=\sqrt {b²+a²}$$ 是焦距的一半，`a`、`b` 是双曲线的半轴。

若 `a` = `b`，则 $$\displaystyle \begin{aligned} \varepsilon=\dfrac{\sqrt{b²+a²}}{a}=\dfrac{\sqrt{a²+a²}}{a}=\sqrt{2}. \end{aligned}$$

因此，我们得到等轴双曲线的离心率等于 $$\sqrt {2}$$。

## 11.7

*解答。*

双曲线 $$\dfrac {x²}{a²}-\dfrac {y²}{b²}=1$$ 的渐近线，如已知（见第 361 页），由方程 $$y=\pm \dfrac {b}{a}x$$ 定义。这些直线的斜率等于 $$\pm \dfrac {b}{a}$$。因此，渐近线夹角 `α` 一半的正切值等于 $$\tan {}(\alpha /2)=\dfrac {b}{a}$$。让我们从所得关系式中表达所求角度：$$\displaystyle \begin{aligned} \alpha=2\arctan\dfrac{b}{a}. \end{aligned}$$

注意，对于等轴双曲线（见习题 `11.6`），渐近线之间的夹角等于 `π`∕2。

## 11.8

*解答。*

为了求点 (`x` [0], `y` [0]) 到曲线 `y` ² − 2`x` = 0 的距离，需要求函数 $$\displaystyle \begin{aligned} d_1(x)&=\sqrt{(x-x_0)²+(f_1(x)-y_0)²} \text{ 和 }\\ d_2(x)&=\sqrt{(x-x_0)²+(f_2(x)-y_0)²}, \end{aligned} $$ 的最小值，

其中 `x` [0] = 4，`y` [0] = 0，且 $$f_{1,2}(x)=\pm \sqrt {2}x$$ 表示抛物线 `y` ² − 2`x` = 0 的两个分支。

首先，考虑函数 `d` 1：$$d_1(x)=\sqrt {(x-4)²+2x}$$。其导数为 $$d^{\prime }_1(x)=\dfrac {x-3}{\sqrt {(x-4)²+2x}}$$。疑似极值点是方程 $$d^{\prime }_1(x)=0$$ 的解，即 `x` − 3 = 0。这是最小值点。因此，$$\min d_1(x) = \sqrt {(3-4)²+2\cdot 3}=\sqrt {7}$$。

类似地，我们求得函数 `d` 2 的最小值：$$\min d_2(x) =\sqrt {7}$$。

因此，我们得到点 (4, 0) 到抛物线的距离等于 $$\sqrt {7}$$。

## 11.9

*答案：*

$$5x-2\sqrt {10}y+10 = 0$$。

## 11.10

*答案：*
$$\displaystyle \begin{aligned} \begin{cases} x = \dfrac{a}{\cos t},\\ y = b\tan t, \end{cases}{} \end{aligned}$$

其中 `t` ∈ (0, 2`π`)。

## 11.11

*解答。*

设切点为 `P`(`x` [0], `y` [0])。椭圆在该点的切线方程为：$$\displaystyle \begin{aligned} \dfrac{xx_0}{a²}+\dfrac{yy_0}{b²}=1, {} \end{aligned}$$ 其中 `a` 和 `b` 分别是椭圆的长半轴和短半轴。另一方面，根据题目陈述，直线的一般方程为 `Ax` + `By` + `C` = 0，可改写为 $$\displaystyle \begin{aligned} \Big(-\dfrac{A}{C}\Big)x+\Big(-\dfrac{B}{C}\Big)y=1.{} \end{aligned}$$ 比较所得方程，我们得到 $$\dfrac {x_0}{a²}=-\dfrac {A}{C}$$，$$\dfrac {y_0}{b²}=-\dfrac {B}{C}$$，因此，切点 `P` 的坐标为 $$\left (-Aa²/C, -Bb²/C\right )$$。显然，点 `P` 的坐标满足椭圆方程 $$\dfrac {x_0²}{a²}+\dfrac {y_0²}{b²}=1$$。此外，根据焦点的定义，有等式 `a` ² − `b` ² = `c` ²，其中 `c` 是焦参数。由此，我们得到关于参数 `a`、`b` 的方程组：$$\displaystyle \begin{aligned} \begin{cases} \dfrac{1}{a²}\Big(-\dfrac{Aa²}{C}\Big)² + \dfrac{1}{b²}\Big(-\dfrac{Bb²}{C}\Big)²=1,\\ a²-b²=c², \end{cases} \end{aligned}$$ 或：$$\displaystyle \begin{aligned} \begin{cases} \dfrac{a²A²}{C²}+\dfrac{b²B²}{C²}=1,\\ a²-b²=c²\. \end{cases} \end{aligned}$$

该方程组的解为：$$a=\Big (\dfrac {C²-c²B²}{A²+B²}\Big )^{1/2}$$，$$b=\Big (\dfrac {C²-c²A²}{A²+B²}\Big )^{1/2}$$。

因此，所求椭圆方程为：$$\displaystyle \begin{aligned} \dfrac{A²+B²}{C²-c²B²}x²+\dfrac{A²+B²}{C²-c²A²}y²=1\. \end{aligned}$$

## 11.12

*解答。*

从直线方程中表达 `y`：$$y=x+\dfrac {2}{3}$$。

将 `y` 代入椭圆方程：

$$\displaystyle \begin{aligned} \dfrac{x²}{2}+\dfrac{1}{4}\left(\dfrac{4}{9}+\dfrac{4}{3}\cdot x+x²\right)=1, \end{aligned}$$

或 27`x` ² + 12`x` − 32 = 0，由此，我们得到 $$x_1=\dfrac {8}{9}$$，$$y_1=\dfrac {14}{9}$$；$$x_2=-\dfrac {4}{3}$$，$$y_2=-\dfrac {2}{3}$$。

所以，直线与椭圆的交点为 (8∕9, 14∕9)，(−4∕3, −2∕3)。

## 11.13

*解答。*

表达变量 `x`：$$x = 3y + 2 - 3\sqrt {3}$$。



为了找到直线与双曲线的交点，将得到的 `x` 表达式代入双曲线方程：
![ $$\displaystyle \begin{aligned} 9y²+6y(2-3\sqrt{3})+31-12\sqrt{3}-y²-1=0, \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equac.png)
或
![ $$\displaystyle \begin{aligned} 8y²+y\left(12-18\sqrt{3}\right)+30-12\sqrt{3}=0, \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equad.png)

因此：![ $$y_1=\dfrac {5\sqrt {3}-6}{4}$$ ](img/480021_1_En_11_Chapter_TeX_IEq97.png), ![ $$x_1=\dfrac {3\sqrt {3}-10}{4}$$ ](img/480021_1_En_11_Chapter_TeX_IEq98.png); ![ $$y_2=\sqrt {3}$$ ](img/480021_1_En_11_Chapter_TeX_IEq99.png), `x` [2] = 2。

因此，所求的交点为 ![ $$\Big (\dfrac {3\sqrt {3}-10}{4}, \dfrac {5\sqrt {3}-6}{4}\Big )$$ ](img/480021_1_En_11_Chapter_TeX_IEq100.png), ![ $$(2, \sqrt {3})$$ ](img/480021_1_En_11_Chapter_TeX_IEq101.png)。

## 11.14

*解。*

为了找到直线与抛物线的交点，求解方程组：
![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{l} x+y-5\sqrt{5}=0,\\ y²=6x \end{array} \right. \Rightarrow \left\{ \begin{array}{l} x=-y+5\sqrt{5},\\ y²=-6y+30\sqrt{5} \end{array} \right. \Rightarrow y²+6y-30\sqrt{5}=0, \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equae.png)
得到的二次方程的根为
![ $$\displaystyle \begin{aligned} y_{1,2}=-3\pm\sqrt{9+30\sqrt{5}}. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equaf.png)
将 `y` [1,2] 的值代入直线方程 ![ $$x+y-5\sqrt {5}=0$$ ](img/480021_1_En_11_Chapter_TeX_IEq102.png)。我们得到
![ $$\displaystyle \begin{aligned} x_{1,2}=3\mp\sqrt{9+30\sqrt{5}}+5\sqrt{5}. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equag.png)

因此，交点的坐标为：

![ $$M_1(3-\sqrt {9+30\sqrt {5}}+5\sqrt {5},-3+\sqrt {9+30\sqrt {5}})$$ ](img/480021_1_En_11_Chapter_TeX_IEq103.png),

![ $$M_2(3+\sqrt {9+30\sqrt {5}}+5\sqrt {5},-3-\sqrt {9+30\sqrt {5}})$$ ](img/480021_1_En_11_Chapter_TeX_IEq104.png)。

## 11.15

*解。*

根据开普勒第一定律，^(⁴⁴) 太阳系的所有行星都沿着椭圆轨道运行，太阳位于其中一个焦点上 [10]。轨道上离太阳最近的点 `P` 称为近日点，离太阳最远的点 `A` 称为远日点。

为了计算水星的这些值，引入以下符号：`F` 1 是太阳的坐标，`P`(`a`, 0) 是近日点的坐标，`A`(−`a`, 0) 是远日点的坐标，`O`(0, 0) 是椭圆的对称中心。这里，`a` 是半长轴，`c` 是焦距参数。

那么：
![ $$\displaystyle \begin{aligned} \begin{array}{l} r_a=AF_1\text{ --- 水星到太阳的最大距离},\\ r_p=PF_1\text{ --- 水星到太阳的最小距离},\\ c=OF_1\. \end{array} \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equah.png)
从几何上看，我们得到
![ $$\displaystyle \begin{aligned} \begin{array}{l} a=r_p+c,\\ a=r_a-c; \end{array} \Rightarrow \begin{array}{l} r_p=a-c,\\ r_a=a+c; \end{array} \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equai.png)
椭圆的离心率 `ε` 将通过以下公式计算：
![ $$\displaystyle \begin{aligned} \varepsilon=\dfrac{\sqrt{a²-b²}}a, \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equaj.png)
其中 ![ $$\sqrt {a²-b²}=c$$ ](img/480021_1_En_11_Chapter_TeX_IEq105.png),
![ $$\displaystyle \begin{aligned} \varepsilon=\dfrac{c}{a}\Rightarrow c=a\varepsilon. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equak.png)
因此，
![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=a-a\varepsilon,\\ r_a=a+a\varepsilon; \end{array} \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equal.png)
![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=a(1-\varepsilon),\\ r_a=a(1+\varepsilon). \end{array} \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equam.png)
代入题目陈述中的数值：
![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=0{.}39\cdot(1-0{.}2)\Rightarrow r_p=0{.}312 \text{ (天文单位)},\\ r_a=0{.}39\cdot(1+0{.}2)\Rightarrow r_a=0{.}468 \text{ (天文单位)}. \end{array} \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equan.png)

因此，水星到太阳的最大距离为 0.468 天文单位，最小距离为 0.312 天文单位。

## 11.16

*解。*

将点 `F` 1 表示为太阳的坐标，`P`(`a`, 0) 表示为近日点的坐标，`A`(−`a`, 0) 表示为远日点的坐标，`O`(0, 0) 表示为椭圆的对称中心。这里，`a` 是半长轴，`c` 是地球轨道的焦距参数。那么（参见上一题）：
![ $$\displaystyle \begin{aligned} \begin{array}{l} r_a=AF_1,\\ r_p=PF_1,\\ c=OF_1; \end{array}\Rightarrow \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equao.png)
![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=a(1-\varepsilon),\\ r_a=a(1+\varepsilon); \end{array} \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equap.png)

其中 `ε` = 0.017 是地球轨道的离心率，`a` = 1 天文单位。

进行必要的计算：
![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=1\cdot(1-0{.}017)\Rightarrow r_p=0{.}983 \text{ (天文单位)},\\ r_a=1\cdot(1+0{.}017)\Rightarrow r_a=1{.}017 \text{ (天文单位)}. \end{array} \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equaq.png)

结果我们得到，地球到太阳的最大距离为 1.017 天文单位，最小距离为 0.983 天文单位。

## 11.17

*解。*

点 `M` [1] 的坐标为 (−1, `y` [1])，位于 `Oy` 轴左侧，而焦点在右侧。所求距离等于以 `F` 1、`M` 1 和 `L`(−1, 0) 为顶点的三角形的斜边 `r` 的长度。

根据勾股定理：
![ $$\displaystyle \begin{aligned} r = \sqrt{(c+1)² + y²}. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equar.png)
利用椭圆准线的定义 ![ $$x=\pm \dfrac {a}{\varepsilon }$$ ](img/480021_1_En_11_Chapter_TeX_IEq106.png)，我们找到
![ $$\displaystyle \begin{aligned} x_d = \dfrac{a}{\varepsilon},\quad \Rightarrow\quad a=\varepsilon x_d, \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equas.png)

其中，根据题目陈述，`x` [*d*] = 12。



表达椭圆的焦点参数 `c`：
![ $$\displaystyle \begin{aligned} c = a\varepsilon = \varepsilon² x_d. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equat.png)

坐标 `y_1` 将通过椭圆方程 ![ $$\dfrac {(-1)²}{a²}+\dfrac {y_1²}{b²}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq107.png) 来确定：
![ $$\displaystyle \begin{aligned} y_1 = \pm\dfrac{b}{a}\sqrt{a²-1}. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equau.png)

由于对于椭圆，以下关系成立：`b² = a² - c² = a²(1 - \varepsilon²)`，因此
![ $$\displaystyle \begin{aligned} y_1 = \pm\sqrt{(1-\varepsilon²)(a²-1)}. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equav.png)

因此，三角形 `F_1LM_1` 的斜边 `F_1M_1` 的长度等于
![ $$\displaystyle \begin{aligned} r = \sqrt{(c+1)²+y_1²} = \sqrt{(a\varepsilon+1)²+(1-\varepsilon²)(a²-1)} = a+\varepsilon = \varepsilon(x_d+1). \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equaw.png)

将题目陈述中的数值代入此处，我们得到最终答案：![ $$r=\dfrac {13}{2}$$ ](img/480021_1_En_11_Chapter_TeX_IEq108.png)。

## 11.18

*解答。*

所求距离等于以顶点 `F_2(-c, 0)`、`N_1(x_1, y_1)` 和 `L(x_1, 0)` 构成的三角形的斜边长度，其中根据题目陈述，`y_1 = 9`。根据点 `N_1(x_1, y_1)` 位于双曲线的右支还是左支，我们得到 `r` 的两个可能值：
![ $$\displaystyle \begin{aligned} r = \sqrt{(x_1\pm c)² + y_1²}. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equax.png)

根据双曲线准线的定义 ![ $$x=\pm \dfrac {a}{\varepsilon }$$ ](img/480021_1_En_11_Chapter_TeX_IEq109.png)，我们有
![ $$\displaystyle \begin{aligned} a = \varepsilon\,\mathrm{abs}(x_d),\;\text{ 其中 }\;x_d = -3\. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equay.png)

双曲线的参数 `c` 等于
![ $$\displaystyle \begin{aligned} c = a\varepsilon = \varepsilon² \mathrm{abs}(x_d). \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equaz.png)

由于 ![ $$\dfrac {(-1)²}{a²}-\dfrac {y_1²}{b²}=1$$ ](img/480021_1_En_11_Chapter_TeX_IEq110.png) 且 `c² = a² - b²`，因此
![ $$\displaystyle \begin{aligned} r² = (x_1\pm c)² + b²\big( \dfrac{x_1²}{a²}-1 \big) = (a\pm \varepsilon x_1)² = \varepsilon²(\mathrm{abs}(x_d)\pm x_1)², \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equba.png)

其中 ![ $$x_1=\dfrac {a}{b}\sqrt {y_1²+b²}=\sqrt {\dfrac {y_1²}{\varepsilon ²-1}+\varepsilon ²x_d²}$$ ](img/480021_1_En_11_Chapter_TeX_IEq111.png)。将题目陈述中的数值代入后，我们得到 ![ $$r=9\sqrt {\dfrac {14}{5}}+6$$ ](img/480021_1_En_11_Chapter_TeX_IEq112.png) 或 ![ $$r=9\sqrt {\dfrac {14}{5}}-6$$ ](img/480021_1_En_11_Chapter_TeX_IEq113.png)。

## 11.19

*解答。*

将椭圆和双曲线所围成的区域记为 `D`。由于椭圆和双曲线的对称性，所求面积表示为区域 `D_0` 面积的两倍：
![ $$\displaystyle \begin{aligned} S(D)=2S(D_0). \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equbb.png)

在图 11.8 中，区域 `D_0` 用符号“*”标记。

位于第一象限的椭圆部分的方程形式为 ![ $$y_{\text{ell}} = \dfrac {b}{a}\sqrt {a²-x²}$$ ](img/480021_1_En_11_Chapter_TeX_IEq114.png)，其中 `0 < x < a`。

位于横轴上方的双曲线右支部分的方程为：![ $$y_{\text{hyp}} = \dfrac {\beta }{\alpha }\sqrt {\alpha ²-x²}$$ ](img/480021_1_En_11_Chapter_TeX_IEq115.png)，其中 `x > \alpha`。

假设 `x_M` 是曲线 `y_{\text{ell}}` 和 `y_{\text{hyp}}` 在第一象限内的交点 `M` 的横坐标。

注意，当满足条件 ![ $$a\geqslant \alpha $$ ](img/480021_1_En_11_Chapter_TeX_IEq116.png) 时，这样的点总是存在的。否则，当 `a < \alpha` 时，区域 `D` 为空，且 `S(D) = 0`。

因此，在条件 ![ $$a\geqslant \alpha $$ ](img/480021_1_En_11_Chapter_TeX_IEq117.png) 下，以下等式成立：
![ $$\displaystyle \begin{aligned} S(D_0)=\int_{\alpha}^{x_M} y_{\text{hyp}}(x)\,dx + \int_{x_M}^a y_{\text{ell}}(x)\,dx.{} \end{aligned} $$ ](img/480021_1_En_11_Chapter_TeX_Equ31.png) (11.31)

计算坐标 `x_M`：
![ $$\displaystyle \begin{aligned} y_{\text{ell}}(x_M) = y_{\text{hyp}}(x_M)\; \Rightarrow\; \dfrac{b}{a}\sqrt{a²-x_M²}=\dfrac{\beta}{\alpha}\sqrt{x_M²-a²}. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equbc.png)

满足条件 `x > 0`、`y > 0` 的该方程的解形式为：
![ $$\displaystyle \begin{aligned} x_M=a\alpha\sqrt{\dfrac{b²+\beta²}{a²\beta²+b²\alpha²}}. \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equbd.png)

将 `x_M` 代入 `S(D_0)` 的公式 (11.31) 得到：
![../images/480021_1_En_11_Chapter/480021_1_En_11_Eqube_HTML.png](img/480021_1_En_11_Eqube_HTML.png)

最后，我们得到由椭圆和双曲线右支所围成区域的面积：
![ $$\displaystyle \begin{aligned} S(D) = \begin{cases} 0, \text{ 如果 }a\leqslant \alpha,\\ {} ab\arctan\dfrac{\beta}{\alpha}\sqrt{\dfrac{a²+\alpha²}{b²+\beta²}}-{}\\ {}-\alpha\beta\ln\left( b\sqrt{\dfrac{a²-\alpha²}{a²\beta²+\alpha² b²}} + a\sqrt{\dfrac{b²+\beta²}{a²\beta²+\alpha² b²}}\right), \text{ 如果 }a>\alpha. \end{cases} \end{aligned}$$ ](img/480021_1_En_11_Chapter_TeX_Equbf.png)

脚注 1© Springer Nature Switzerland AG 2021S. Kurgalin, S. Borzunov《使用 Python 的代数与几何》[`doi.org/10.1007/978-3-030-61541-3_12`](https://doi.org/10.1007/978-3-030-61541-3_12)

# 12. 椭圆曲线

谢尔盖·库尔加林^(1  ) 和 谢尔盖·博尔祖诺夫^(1  )(1)数字技术系，沃罗涅日国立大学，沃罗涅日，俄罗斯

**椭圆曲线**是一条没有奇点的平面曲线，由以下形式的方程定义
![ $$\displaystyle \begin{aligned} y² = x³ + ax + b, \end{aligned} $$ ](img/480021_1_En_12_Chapter_TeX_Equ1.png) (12.1)

其中 `a` 和 `b` 是实数。没有奇点的要求意味着曲线不能有任何自交点和尖点。^(⁴⁵) 当且仅当方程的**判别式**
![ $$\displaystyle \begin{aligned} \Delta = -16(4a³+27b²)\neq 0 \end{aligned} $$ ](img/480021_1_En_12_Chapter_TeX_Equ2.png) (12.2)

不为零时，此条件将得到满足。当然，常数因子 16 不影响判别式的符号；引入此因子是为了便于研究曲线更深入的性质。

![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig1_HTML.png](img/480021_1_En_12_Fig1_HTML.png)

图 12.1



参数 `a` ∈ {−4, 0, 4}、`b` ∈ {−2, 0, 2} 取值下的椭圆曲线。面板（**a**）至（**i**）上的矩形网格步长为 2。面板（**e**）上的点 (0, 0) 是曲线 `y² = x³` 的尖点。

“椭圆曲线”这一名称源于计算椭圆弧长的问题，该问题涉及计算如下形式的定积分

$$
\int_{x_1}^{x_2}\dfrac{R(x)}{\sqrt{x³ + ax + b}}\,\mathrm{d}x
$$

(12.3) 其中 `R(x)` 为某个有理函数 [7, 32]。“椭圆”与“椭圆曲线”这两个术语在形态上的相似性源于历史原因。需要强调的是，它们属于不同的数学概念。

就椭圆曲线的应用领域而言，应提及费马大定理的证明，以及一个新兴且快速发展的科学领域——关于机密数据传输方法的椭圆曲线密码学。此类曲线在数学及相关领域，特别是数论中，还有其他已知的应用 [13, 14]。

根据判别式的符号，椭圆曲线由一个或两个连通分支构成：

*   若 Δ > 0，则曲线图像由两个连通分支组成；
*   若 Δ < 0，则曲线图像由一个连通分支组成。

**注意**

若满足条件 Δ = 0 且 `a` ≠ 0，则曲线上会出现自交点；若出现 `a` = `b` = 0 的情况，则会出现尖点。

**例 12.1**

图 12.1 展示了参数 `a` ∈ {−4, 0, 4}、`b` ∈ {−2, 0, 2} 取值下的若干椭圆曲线。注意，当 `a` = `b` = 0 时，我们得到方程 `y² = x³`，其 Δ = 0，因此该曲线不属于椭圆曲线类。在图 12.1 中，它位于面板 *e*) 上，并以虚线表示。$\square$

## 12.1 椭圆曲线点的乘法运算

在任意椭圆曲线上固定两点

$$
\Gamma = \{(x,y)\in \mathbb {R}²\colon y²=x³+ax+b\}
$$

我们可以推导出构造第三点的规则。这种运算将被称为椭圆曲线上点的“加法”。

为了执行点的加法运算，需要通过引入一个**无穷远点** `∞` 来扩展笛卡尔平面 $\mathbb {R}²$。从后续讨论中将清楚看到，点 `∞` 在集合 $\mathbb {R}²\cup \{\infty \}$ 中具有零元素的性质，该集合上定义了点的乘法运算。因此，无穷远点也使用符号 $\mathcal {O}\equiv \infty$ 表示。

假设任何椭圆曲线都通过点 $\mathcal {O}$。我们可以说两条垂直线在此点相交。

因此，给定如下椭圆曲线

$$
\Gamma = \{(x,y)\in\mathbb{R}²\colon y²=x³+ax+b\}\cup\{\mathcal{O}\}.
$$

(12.4) 确定椭圆曲线上两点 `A` = (`x_A`, `y_A`) 和 `B` = (`x_B`, `y_B`) 之和 `A` ⊕ `B` 的主要思想在于计算直线 `AB` 与 Γ 的交点坐标：

$$
C' = A\oplus B = \{(x_C, y_C)\colon C\in AB \text{ and }C\in\Gamma\}
$$

(12.5) 以及随后将 `C'` 关于 `Ox` 轴进行反射：`C'` → `C`。点 `C` 被视为点 `A` 和 `B` 的和；本节的剩余部分将致力于正式定义这种求和运算。在此，我们假设

1.  形如 `x` = const 的垂直线通过无穷远点；
2.  若直线 `AB` 与曲线 Γ 相切，则切点被计算两次。

椭圆曲线上与点 `A` = (`x_A`, `y_A`) **相反**的点是点 −`A` = (`x_A`, −`y_A`)，它由初始点关于横轴反射得到。容易看出，由于定义 Γ 的代数方程对变量 `y` 是二次依赖的，因此 `A` ∈ Γ ⇒ −`A` ∈ Γ。

对于无穷远点引入一个新规则：−`∞` = `∞`，换句话说，点 `∞` 被视为其自身的相反点。

接下来讨论计算点 `A` ⊕ `B` 坐标的规则。为此，考虑四种情况：

1.  一个点与 $\mathcal {O}$ 的加法；
2.  两个不同点的加法，其中 `A` ≠ −`B`；
3.  两个相反点 `A` 和 −`A` 的加法；
4.  点的倍加，即计算形如 `A` ⊕ `A` 的和。

### 12.1.1 一个点与 $\mathcal {O}$ 的加法

我们将扩展笛卡尔平面中任意点 `A`(`x_A`, `y_A`) 与点 $\mathcal {O}$ 的和定义为

$$
A\oplus \mathcal{O} = \mathcal{O}\oplus A = A.
$$

(12.6) 这意味着与点 $\mathcal {O}$ 相加不会改变初始点的坐标值。如前所述，这一事实允许将无穷远点视为集合 $\mathbb {R}²\cup \{\infty \}$ 中的零元素，该集合上定义了加法运算。

### 12.1.2 两个不同点的加法

为了在条件 `A` ≠ −`B` 下计算和 `A` ⊕ `B`，我们需要找到直线 `AB` 与给定椭圆曲线 Γ 的交点。将相应的交点记为 `C'`。然后，我们通过将点 `C'` 关于 `Ox` 轴反射，找到与 `C'` 相反的点 `C` = −`C'`。因此，点 `C` 和 `C'` 的坐标通过关系式 $x_C=x_{C'}$, $y_C=-y_{C'}$ 相联系。

点 `A` 和 `B` 的和是按上述方式构造的点 `C`：

$$
C = A\oplus B.
$$

(12.7) 图 12.2 展示了构造点 `A` ⊕ `B` 的几何方法。

![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig2_HTML.png](img/480021_1_En_12_Fig2_HTML.png)

**图 12.2**

椭圆曲线上两个不同点 `A` 和 `B` 的加法



方程组
$$
\displaystyle \begin{aligned} \begin{cases} (-y_C)² = x_C³ + ax_C + b,\\ (-y_C)-y_A = \dfrac{y_B-y_A}{x_B-x_A}(x_C-x_A) \end{cases} \end{aligned}
$$
(12.8) 的解归结为求解一个实系数三次方程。当然，这类任意方程的根可以使用已知的卡尔达诺公式 [41] 求得；然而，在这种情况下，我们可以进行更简单的计算。

利用韦达定理（参见问题 4.​31），我们可以说所求点 *C* 的坐标由以下公式确定：
$$
\displaystyle \begin{aligned} \begin{cases} x_C = \varkappa² - x_A - x_B,\\ y_C = - y_A +\varkappa(x_A - x_C), \end{cases} \end{aligned}
$$
(12.9) 其中引入了符号
$$
\varkappa =\dfrac {y_B-y_A}{x_B-x_A}
$$
来表示直线 *AB* 的斜率。

### 12.1.3 两个相反点的加法

现在我们讨论点之和中的加数是相反点的情况，例如 *A* 和 − *A*。

过两个相反点作一条直线。如图 12.3 所示，这样的直线将是垂直的，而椭圆曲线与所作直线的第三个公共点只能位于无穷远处。基于这一事实，相反点的和定义为 *A* ⊕ (−*A*) = *∞*。图 12.3 阐明了所陈述的规则。

![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig3_HTML.png](img/480021_1_En_12_Fig3_HTML.png)

图 12.3

两个相反点 *A* 和 − *A* 的加法

### 12.1.4 点的倍加

计算形如 *A* ⊕ *A* 的点之和，即**点的倍加**，将需要进行取极限的操作：
$$
\displaystyle \begin{aligned} A\oplus A = \lim_{B\to A} A\oplus B. \end{aligned}
$$
(12.10) 从几何上看，这意味着我们过椭圆曲线上两个不同的点 *A*(*x* [*A*], *y* [*A*]) 和 *B*(*x* [*B*], *y* [*B*]) 作一条直线，且第二个点位于第一个点的微小邻域内：
$$
\displaystyle \begin{aligned} \lim_{B\to A} A\oplus B = \lim_{\substack{x_B\to x_A,\\ y_B\to y_A}} A\oplus B. \end{aligned}
$$
(12.11) 从图 12.4 可以看出，这种情况对应于在点 *A* 处作椭圆曲线的切线。

![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig4_HTML.png](img/480021_1_En_12_Fig4_HTML.png)

图 12.4

点 *A* 的倍加。面板 (**a**) 示意性地展示了 *y* [*A*] ≠ 0 的情况；面板 (**b**) 展示了 *y* [*A*] = 0 的情况

假设切线与曲线相交于点 − *C*。注意，如果点 *A* 的纵坐标为零，那么所述切线将是垂直的。基于第 12.1.3 节描述的前一种情况，我们得到 − *C* = *∞*，
$$
A\oplus A = A\oplus (-A) = \mathcal {O}
$$
。对于所有其他纵坐标值 *y* [*A*] ≠ 0，通过将点 − *C* 关于水平轴反射，将构造出点 *C* = *A* ⊕ *A*。

让我们写出相应的解析关系式：
$$
\displaystyle \begin{aligned} \begin{cases} x_C = \varkappa² - 2x_A,\\ y_C = - y_A +\varkappa(x_A - x_C), \end{cases} \end{aligned}
$$
(12.12) 其中值
$$
\varkappa = \dfrac {3x_A²+a}{2y_A}
$$
等于切线相对于水平轴的斜率的正切值。

上述讨论的另外两种点倍加情况如图 12.4a 和 b 所示。

对所陈述的加法过程的分析引出了三个点之和等于
$$
\mathcal {O}
$$
的判据。

**定理 12.1**

*三个点之和等于*
$$
\mathcal {O}
$$
*当且仅当它们位于同一条直线上。*

**例 12.2**

计算椭圆曲线 *y* ² = *x* ³ − 4*x* + 1 上两个点 (−2, −1) ⊕ (0, 1) 的和。

**解**

记 *A* = (−2, −1)，*B* = (0, 1)，*C* = *A* ⊕ *B*。验证点 *A* 和 *B* 位于曲线 *y* ² = *x* ³ − 4*x* + 1 上。

确实，
$$
\displaystyle \begin{aligned} A:\quad &{} (-1)² = (-2)³ -4\cdot (-2) + 1,\text{ 或 }1=1\text{ 成立}, \end{aligned}
$$
(12.13)
$$
\displaystyle \begin{aligned} B:\quad &{} 1² = 0³ -4\cdot 0 + 1,\text{ 或 }1=1\text{ 成立}. \end{aligned}
$$
(12.14)

根据定义，为了计算和 *A* ⊕ *B*，我们应该找到直线 *AB* 与指定椭圆曲线的交点，然后将该交点关于 *Ox* 轴反射。

写出过两点的直线方程（参见第 280 页的公式 (7.​12)）：
$$
\displaystyle \begin{aligned} y - y_A = \dfrac{y_B - y_A}{x_B - x_A}(x - x_A),{} \end{aligned}
$$
(12.15) 其中 (*x* [*A*], *y* [*A*]) 和 (*x* [*B*], *y* [*B*]) 是初始点的坐标。

将坐标的数值代入公式 (12.15)，我们得到直线方程 *y* = *x* + 1。由该方程指定的直线与椭圆曲线 *y* ² = *x* ³ − 4*x* + 1 相交于横坐标为 *x* [*C*] 的点，对于该点，以下等式成立
$$
\displaystyle \begin{aligned} (x_C+1)² = x_C³ - 4x_C + 1, \end{aligned}
$$
(12.16) 或
$$
\displaystyle \begin{aligned} x_C³ - x_C² - 6x_C =0\. \end{aligned}
$$
(12.17) 容易看出，得到的三次方程的根为
$$
\displaystyle \begin{aligned} (x_{C})_1=-2,\quad (x_{C})_2=0,\quad (x_{C})_3=3\. \end{aligned}
$$
(12.18)

前两个值对应于初始点 *A* 和 *B* 的横坐标；值 *x* [*C*] = 3 是直线 *AB* 与椭圆曲线交点的横坐标。将此点记为 *C′*：
$$
x_{C'}=3
$$
。

将
$$
x_{C'}
$$
代入方程 *y* = *x* + 1，我们得到
$$
y_{C'}=4
$$
——点 *C′* 的纵坐标。



所求点 `C = A ⊕ B` 的坐标等于
$$
\begin{cases}
x_C = x_{C'},\\
y_C = -y_{C'}.
\end{cases}
$$
(12.19)
因此，`x[C] = 3`，`y[C] = -4`，所以在曲线 `y² = x³ - 4x + 1` 上，以下等式成立
$$
(-2,-1)\oplus(0,1) = (3,-4).
$$
(12.20)

请注意，使用关系式 (12.9) 也能得到相同的结果。$\square$

### 示例 12.3

计算椭圆曲线 `y² = x³ - 7x + 3` 上两个点 `(-2, 3) ⊕ (3, -3)` 的和。

**解**

验证点 `(-2, 3)` 和 `(3, -3)` 是否在曲线上。

第一个点：`3² = (-2)³ - 7(-2) + 3`，即 `9 = 9` 成立；

第二个点：`(-3)² = 3³ - 7 ⋅ 3 + 3`，即 `9 = 9` 成立。

为了计算和，使用公式 (12.9)，将值 `x[A] = -2`，`y[A] = 3`，`x[B] = 3`，`y[B] = -3` 代入：
$$
\varkappa = \dfrac{-3-3}{3-(-2)} = -\dfrac{6}{5},
$$
(12.21)
$$
x_C = \left(-\dfrac{6}{5}\right)²-(-2)-3=\dfrac{11}{25},
$$
(12.22)
$$
y_C = -3+\left(-\dfrac{6}{5}\right)\left(-2-\dfrac{11}{25}\right)=-\dfrac{9}{125}.
$$
(12.23)

因此，通过代数方法，我们得到等式
$$
(-2,3)\oplus (3,-3)=\left (\dfrac {11}{25},-\dfrac {9}{125}\right ).
$$
$\square$

对于形如
$$
C=\underbrace {\,A\oplus A\oplus A\oplus \dots \oplus A\,}_{n\text{ 次}}
$$
的点之和，使用符号 `C = nA`。

当 `n < 0` 时，点 `nA` 定义为 `(-n)A` 的相反元素。

乘以零得到无穷远点 $\mathcal{O}$。

因此，点 `nA`（即 `n` 个点 `A` 的和）对所有整数 `n` 的定义遵循以下规则：
$$
n\,A= \begin{cases}
\underbrace{\,A\oplus A\oplus A\oplus\dots\oplus A\,}_{n\text{ 次}}, & \text{ 若 }n>0,\\
\quad \mathcal{O}, & \text{ 若 }n=0,\\
\quad -|n|A, & \text{ 若 }n<0.
\end{cases}
$$
(12.24)

### 示例 12.4

计算椭圆曲线 `y² = x³ - 2x + 6` 上四个点 `4(5, 11)` 的和。

**解**

验证点 `(5, 11)` 是否在椭圆曲线上：
$$
11² = 5³ -2\cdot 5 + 6,\text{ 即 }121=121\text{ 成立}。
$$
(12.25)
使用等式
$$
4(5,11) = (5,11)+(5,11)+(5,11)+(5,11) = 2(5,11)+2(5,11)。
$$
(12.26)
根据倍点公式 (12.12)，我们得到
$$
\varkappa=\dfrac{73}{22},\quad 2(5,11) = (489/484, 23835/10648)。
$$
(12.27)
再次应用倍点公式并使用 Python 程序进行计算，我们得到最终答案：
$$
4(5,11) = (-2\,160\,508\,643\,999 / 1\,099\,855\,587\,600, -1\,767\,794\,172\,358\,992\,751 / 1\,153\,462\,548\,939\,624\,000)。
$$
(12.28)

从所考虑的示例可以看出，椭圆曲线点的算术运算在许多情况下非常耗时，几乎不可能在不使用计算系统的情况下获得结果。$\square$

### 定理 12.2

*在集合* $\mathbb{R}²\cup \{\mathcal{O}\}$ *上定义的椭圆曲线 Γ 上的点的加法运算具有以下性质：*

1.  $A\oplus \mathcal{O} = \mathcal{O}\oplus A = A\quad \forall A\in \Gamma$；
2.  $A\oplus (-A) = \mathcal{O}\quad \forall A\in \Gamma$；
3.  `A ⊕ B = B ⊕ A` ∀`A`, `B` ∈ Γ；
4.  `(A ⊕ B) ⊕ C = A ⊕ (B ⊕ C)` ∀`A`, `B`, `C` ∈ Γ。

*运算“⊕”的结果属于同一集合* $\mathbb{R}²\cup \{\mathcal{O}\}$。

换句话说，运算“⊕”是可交换和可结合的。`A` 的相反元素由 `-A` 扮演；零（单位元）的角色由点 $\mathcal{O}=\infty$ 扮演。

## 12.2 具有有理点的椭圆曲线

在本章的前几节中，作为全集考虑的是添加了无穷远点 `∞` 的笛卡尔平面：
$$
U = \mathbb{R}²\cup\{\mathcal{O}\}。
$$
(12.29)
回顾一下，根据定义，全集包含在特定问题中变量可以取的所有值的集合 [41]。对于密码学和数论，最重要的是椭圆曲线在有理坐标点集 $\mathbb{Q}²\cup \{\infty \}$ 上的性质，其中 $\mathbb{Q}=\{p/q\colon p,q\in \mathbb{Z},\;q\neq 0\}$ 是有理数集。与标准笛卡尔平面的情况一样，引入了一个额外的点 `∞`，并认为它是有理的。

因此，让我们将全集固定为
$$
U = \mathbb{Q}²\cup\{\infty\}。
$$
(12.30)

点的乘法运算由与前一节相同的规则定义。将此规则表述为算法形式。

### 椭圆曲线上点的加法算法

*椭圆曲线上两个点 A*(`x[A]`, `y[A]`) *和 B*(`x[B]`, `y[B]`) *的和*
$$
\Xi = \{ (x,y)\in\mathbb{Q}²\colon y²=x³+ax+b \}\cup\{\mathcal{O}\}
$$
(12.31)
*是点 C*(`x[C]`, `y[C]`)*，其坐标由以下规则求得。*

1.  *若* $A=\mathcal{O}$ *，则 C = A ⊕ B = B。*
2.  *若* $B=\mathcal{O}$ *，则 C = A ⊕ B = A。*
3.  *若* $x_A \neq x_B$，*则* $\varkappa = \dfrac{y_B - y_A}{x_B - x_A}$，$x_C = \varkappa² - x_A - x_B$，$y_C = \varkappa(x_A - x_C) - y_A$。
4.  *若* $x_A = x_B$ *且* $y_A = -y_B$，*则* $C = \mathcal{O}$。
5.  *若* $x_A = x_B$ *且* $y_A = y_B \neq 0$，*则* $\varkappa = \dfrac{3x_A² + a}{2y_A}$，$x_C = \varkappa² - 2x_A$，$y_C = \varkappa(x_A - x_C) - y_A$。



若 `x` [`A`] = `x` [`B`] 且 `y` [`A`] = −`y` [`B`]，则 `C = A⊕B = \mathcal {O}`。

4. 4. 在其他情况下，参数 `ϰ` 按如下方式计算：
    ```
    \varkappa = \begin{cases} \dfrac{y_B-y_A}{x_B-x_A},\quad \mathit{\text{if }}A\neq B,\\ {} \dfrac{3x_A²+a}{2y_A},\quad \mathit{\text{if }}A = B, \end{cases}
    ```
    (12.32) 点 `C` 的坐标将等于
    ```
    x_C=\varkappa²-x_A-x_B,
    ```
    (12.33)
    ```
    y_C=\varkappa(x_A-x_C)-y_A.
    ```
    (12.34)

此处，点的加法过程被具体定义，因为它不会将结果带出扩展的有理数集。实际上，所有常规算术运算——加法、减法、乘法和除法——都在有理操作数上以算法形式执行，最终得到有理数。由于对异常情况 `B` = −`A` 进行了预处理，算法中不会发生除以零的情况。因此，一个类似于定理 12.2 的定理成立。

### 定理 12.3

在集合 `\mathbb {Q}²\cup \{\mathcal {O}\}` 上定义的椭圆曲线 `Ξ` 上的点的加法运算具有以下性质：

1.  `A\oplus \mathcal {O} = \mathcal {O}\oplus A = A\quad \forall A\in \Xi`;
2.  `A\oplus (-A) = \mathcal {O}\quad \forall A\in \Xi`;
3.  `A` ⊕ `B` = `B` ⊕ `A` ∀`A`, `B` ∈ `Ξ`;
4.  (`A` ⊕ `B`) ⊕ `C` = `A` ⊕ (`B` ⊕ `C`) ∀`A`, `B`, `C` ∈ `Ξ`.

运算“⊕”的结果属于同一个具有有理坐标的扩展点集。

如我们所见，任意椭圆曲线上有理点的加法具有有理数常规加法运算的所有性质。

## 12.3 加法算法的实现

让我们考虑一个在椭圆曲线上对有理数进行加法运算的算法的软件实现。程序的输入数据是点 `A` 和 `B` 的坐标；和 `A` ⊕ `B` 在集合 `\mathbb {Q}²\cup \{\mathcal {O}\}` 中的坐标被写入结果文件。

### 代码清单 12.1

```python
class RationalFraction(object):
    def __init__(self, n, d):
        self.n = n
        self.d = d

    def __eq__(self, other):
        return self.n == other.n and \
               self.d == other.d

    def __neg__(self):
        return RationalFraction(-self.n, self.d)


class RationalPoint(object):
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __eq__(self, other):
        return self.x == other.x and \
               self.y == other.y


# Denominators of coordinates of the point at infinity
# are equated to zero
O = RationalPoint(RationalFraction(1, 0), \
                  RationalFraction(1, 0))

# Parameter a of an elliptic curve
a = RationalFraction(-4, 1)


def add(p1, p2):
    if p1.x.d == 0 or p1.y.d == 0:
        return p2
    elif p2.x.d == 0 or p2.y.d == 0:
        return p1
    elif p1.x == p2.x and p1.y == (-p2.y):
        return O
    else:
        k = RationalFraction(0, 0)
        c = RationalPoint(RationalFraction(0, 0), \
                          RationalFraction(0, 0))

        if p1 == p2:
            k.n = p1.y.d * \
                  (3 * p1.x.n * p1.x.n * a.d + \
                   a.n * p1.x.d * p1.x.d)
            k.d = 2 * p1.y.n * p1.x.d * \
                  p1.x.d * a.d

            if k.d < 0:
                k.n = -k.n
                k.d = -k.d

            c.x.n = \
                (k.n * k.n * p1.x.d * p2.x.d - \
                 p1.x.n * k.d * k.d * p2.x.d - \
                 p2.x.n * k.d * k.d * p1.x.d)
            c.x.d = k.d * k.d * p1.x.d * p2.x.d

            c.y.n = \
                k.n * p1.y.d * \
                (p1.x.n * c.x.d - c.x.n * p1.x.d) - \
                k.d * p1.x.d * c.x.d * p1.y.n
            c.y.d = k.d * p1.x.d * c.x.d * p1.y.d

            fraction_reduce(c.x)
            fraction_reduce(c.y)

            if c.x.d < 0:
                c.x.n = -c.x.n
                c.x.d = -c.x.d

            if c.y.d < 0:
                c.y.n = -c.y.n
                c.y.d = -c.y.d

        else:
            # Points are different
            k.n = p1.x.d * p2.x.d * \
                  (p2.y.n * p1.y.d - p1.y.n * p2.y.d)
            k.d = p1.y.d * p2.y.d * \
                  (p2.x.n * p1.x.d - p1.x.n * p2.x.d)

            if k.d < 0:
                k.n = -k.n
                k.d = -k.d

            c.x.n = \
                (k.n * k.n * p1.x.d * p2.x.d - \
                 p1.x.n * k.d * k.d * p2.x.d - \
                 p2.x.n * k.d * k.d * p1.x.d)
            c.x.d = k.d * k.d * p1.x.d * p2.x.d

            c.y.n = k.n * p1.y.d * \
                    (p1.x.n * c.x.d - c.x.n * p1.x.d) - \
                    k.d * p1.x.d * c.x.d * p1.y.n
            c.y.d = k.d * p1.x.d * c.x.d * p1.y.d

            fraction_reduce(c.x)
            fraction_reduce(c.y)

            if c.x.d < 0:
                c.x.n = -c.x.n
                c.x.d = -c.x.d

            if c.y.d < 0:
                c.y.n = -c.y.n
                c.y.d = -c.y.d

        return c


def gcd(a, b):
    r = 0

    # Euclid's algorithm
    while b != 0:
        r = a % b
        a = b
        b = r

    return a


def fraction_reduce(fraction):
    temp = gcd(fraction.n, fraction.d)

    fraction.n //= temp
    fraction.d //= temp


p1 = RationalPoint(RationalFraction(0, 0), \
                   RationalFraction(0, 0))
p2 = RationalPoint(RationalFraction(0, 0), \
                   RationalFraction(0, 0))

with open('input.txt') as file:
    p1.x.n, p1.x.d, p1.y.n, p1.y.d = \
        [int(num) for num in next(file).split()]

    p2.x.n, p2.x.d, p2.y.n, p2.y.d = \
        [int(num) for num in next(file).split()]

result = add(p1, p2)

with open('output.txt', 'w+') as file:
    output = '(%d / %d, %d / %d)' % \
             (result.x.n, result.x.d, \
              result.y.n, result.y.d)

    file.write(output)
```

程序中实现了一个用于有理分数运算的类 `RationalFraction`，它由两个字段组成——分数的分子和分母。

平面上的任意有理点由其横坐标和纵坐标表征。这两个坐标中的每一个都是一个有理分数；这就是为什么类 `RationalPoint` 的描述包含两个存储 `RationalFraction` 对象的字段。

因此，椭圆曲线上的有理点在程序中由一个包含其他类对象的类来表示。

例如，笛卡尔平面上的点 `P` 1 可以写成 `\Big (\dfrac {3}{1},-\dfrac {2}{1}\Big )=\mathtt {RationalPoint( RationalFraction( 3, 1) }` 的形式，并在计算机内存中表示为

`p1 = {{3, 1}, {−2, 1}}`。

字段的引用方式如下：

*   `p1.x.n`—点 `P` [1] 横坐标的分子；
*   `p1.x.d`—点 `P` [1] 横坐标的分母；
*   `p1.y.n`—点 `P` [1] 纵坐标的分子；
*   `p1.y.d`—点 `P` [1] 纵坐标的分母。

分数的符号将是其分子的符号，而在中间计算中，分母的符号将保持为正。

我们应该单独讨论无穷远点 `\mathcal {O}` 的表示问题。在此实现中，它被引入为一个对象

`O = RationalPoint( RationalFraction( 1, 0) , RationalFraction( 1, 0) )`

即其坐标的分母被设为零。



执行点加法的主要过程称为 `add()`，其操作如下。在其代码中，直接体现了第 393 页提出的算法，并对有理分数的分子和分母分别执行算术运算。

特别地，两个分数的加法表示为：![ $$\displaystyle \begin{aligned} \dfrac{\mathtt{p1.x.n}}{\mathtt{p1.x.d}}+\dfrac{\mathtt{p2.x.n}}{\mathtt{p2.x.d}}=\dfrac{\mathtt{p1.x.n*p2.x.d}+\mathtt{p2.x.n*p1.x.d}}{\mathtt{p1.x.d*p2.x.d}}. \end{aligned} $$ ](img/480021_1_En_12_Chapter_TeX_Equ35.png)(12.35)类似地，程序中也实现了减法、乘法和除法。此类算术运算可能导致产生可约分数。例如，求和 ![ $$\dfrac {2}{3}+\dfrac {1}{3}$$ ](img/480021_1_En_12_Chapter_TeX_IEq44.png) 的执行过程如下：![ $$\displaystyle \begin{aligned} \dfrac{2}{3}+\dfrac{1}{3} = \dfrac{2\cdot 3 + 1\cdot 3}{3\cdot 3}=\dfrac{9}{9}. \end{aligned} $$ ](img/480021_1_En_12_Chapter_TeX_Equ36.png)(12.36)

因此，在返回结果之前，函数 `add()` 会将分数的分子和分母除以它们的最大公约数 `gcd`。为此，会调用一个辅助函数 `fraction_reduce()`。

计算两个整数的最大公约数基于广为人知的欧几里得^(⁴⁷)算法 [32]。

在最后阶段，程序以如下形式输出两个有理点的和：

`( c.x.n / c.x.d, c.y.n / c.y.d )`，其中 `c.x.n` 是结果横坐标的分子，`c.x.d` 是结果横坐标的分母，依此类推。

## 复习题

1.  定义椭圆曲线。
2.  如何计算椭圆曲线方程的判别式？
3.  解释如何根据椭圆曲线判别式的符号，确定其图像的连通分量数。
4.  列举无穷远点 ![ $$\mathcal {O}$$ ](img/480021_1_En_12_Chapter_TeX_IEq45.png) 的性质。
5.  解释如何计算椭圆曲线上点 `A` ⊕ `B` 的和。
6.  已知椭圆曲线上某点的坐标，如何求其对称点的坐标？
7.  阐述椭圆曲线上三个点的和等于 ![ $$\mathcal {O}$$ ](img/480021_1_En_12_Chapter_TeX_IEq46.png) 的充要条件。
8.  定义椭圆曲线上点的 `n` 倍和，其中 `n` 是整数。
9.  列举椭圆曲线上点加法运算的性质。

## 习题

1.  12.1. 下列哪些方程在扩展笛卡尔平面 ![ $$\mathbb {R}²\cup \{\mathcal {O}\}$$ ](img/480021_1_En_12_Chapter_TeX_IEq47.png) 上定义了椭圆曲线？
    1.  `y` ² = `x` ² − `x` + 1;
    2.  `y` ² = `x` ³ + `x` + 1;
    3.  `y` ² = `x` + 1;
    4.  `y` ² = `x` ³;
    5.  `y` ² = `x` ³ + 3`x` + 2;
    6.  `y` ² = `x` ³ − 3`x` + 2;
    7.  `y` ² = `x` ³ − 15`x`∕27;
    8.  `y` ² = `x` ⁴ + `x` ³.

    如果曲线属于椭圆曲线类，则计算其判别式并绘制图像。

2.  12.2. 绘制曲线 `S` = {(`x`, `y`): `y` ² = `x` ³ − 12`x` + 16} 的图像，并解释为什么它不属于椭圆曲线类。

3.  12.3. 计算以下每条椭圆曲线的判别式：
    1.  `y` ² = `x` ³ − 2`x` + 3;
    2.  `y` ² = `x` ³ − `x` − 1;
    3.  `y` ² = `x` ³ + 4`x`;
    4.  `y` ² = `x` ³ − 10`x` + 8.

    它们的图像各包含多少个连通分量？

4.  ∗12.4. 证明在曲线 `y` ² = `x` ³ + `ax` + `b` 上计算点 2`A` 横坐标的**倍点公式**可以表示为以下形式：![ $$\displaystyle \begin{aligned} x_{2A} = \left( \dfrac{3x_A²+a}{2y_A}\right)^{2}-2x_A = \dfrac{x_A⁴-2ax_A²-8bx_A+a²}{4x_A³+4ax_A+4b}. \end{aligned} $$ ](img/480021_1_En_12_Chapter_TeX_Equ37.png)(12.37)

5.  12.5. 验证点 (−2, 5), (−1, −5) 和 (103, 1045) 属于椭圆曲线 `y` ² = `x` ³ − 7`x` + 19。

6.  12.6. 验证在曲线 `y` ² = `x` ³ + 15 上，以下等式![ $$\displaystyle \begin{aligned} 2(1,4) = (-119/64, -1499/512) \end{aligned}$$ ](img/480021_1_En_12_Chapter_TeX_Equb.png) 成立。

7.  12.7. 计算以下在集合 ![ $$\mathbb {Q}²$$ ](img/480021_1_En_12_Chapter_TeX_IEq48.png) 上的椭圆曲线点的和：
    1.  (−3, 3) ⊕ (1, 3) 在曲线 `y` ² = `x` ³ − 7`x` + 15 上;
    2.  (1, 4) ⊕ (1, 4) 在曲线 `y` ² = `x` ³ + `x` + 14 上。

8.  12.8. 在椭圆曲线 `y` ² = `x` ³ − 7`x` + 10 上验证以下等式的有效性：
    1.  (5, 10) ⊕ (9, 26) = (2, 2);
    2.  (5, 10) ⊕ (2, −2) = (9, −26);
    3.  (5, 10) ⊕ (2, 2) = (1∕9, 82∕27);
    4.  (5, −10) ⊕ (1, −2) = (−2, −4).

9.  12.9. 计算曲线 `y` ² = `x` ³ − 7`x` + 10 上点![ $$\displaystyle \begin{aligned} (-2,-4) \oplus (1,2) \oplus (2,2) \oplus (-3,2) \end{aligned}$$ ](img/480021_1_En_12_Chapter_TeX_Equc.png) 的和。

10.  12.10. 在曲线 `y` ² = `x` ³ + `x` + 14 上对点 (5, 12) 进行倍点运算。

11.  12.11. 计算以下点的和
    1.  2(7, 19) 在曲线 `y` ² = `x` ³ + `x` + 11 上;
    2.  3(1, 4) 在曲线 `y` ² = `x` ³ + `x` + 14 上。

12.  ∗12.12. 计算曲线 `y` ² = `x` ³ + 5`x` − 2 上点![ $$\displaystyle \begin{aligned} 2(2,4) \oplus 2(33,190) \oplus (1,2) \end{aligned}$$ ](img/480021_1_En_12_Chapter_TeX_Equd.png) 的和。

13.  ∗12.13. 计算曲线 `y` ² = `x` ³ + 5`x` + 10 上点![ $$\displaystyle \begin{aligned} (6,16) \oplus (-1,-2) \oplus (-2)(9,-28) \end{aligned}$$ ](img/480021_1_En_12_Chapter_TeX_Eque.png) 的和。

14.  12.14. 编写一个函数，检查有理点 `P`(`x`, `y`) 是否属于椭圆曲线 `y` ² = `x` ³ + `ax` + `b`。

## 答案与解答

1.  12.1
    *解答。*
    众所周知，椭圆曲线由关系式![ $$\displaystyle \begin{aligned} y² = x³ + ax + b \end{aligned}$$ ](img/480021_1_En_12_Chapter_TeX_Equf.png)定义，其中 ![ $$a,b\in \mathbb {R}$$ ](img/480021_1_En_12_Chapter_TeX_IEq49.png)，且满足条件 4`a` ³ + 27`b` ² ≠ 0（见第 383 页）。基于此定义，我们得到
    1.  `y` ² = `x` ² − `x` + 1 不是椭圆曲线，因为右侧缺少 `x` ³ 项;
    2.  `y` ² = `x` ³ + `x` + 1 是椭圆曲线；相应的参数值为 `a` = 1, `b` = 1，判别式为 Δ = −16(4`a` ³ + 27`b` ²) = −496;
    3.  `y` ² = `x` + 1 不是椭圆曲线，因为它缺少三次项 `x` ³;
    4.  `y` ² = `x` ³ 不是椭圆曲线，因为 `a` = 0, `b` = 0，且等式 4`a` ³ + 27`b` ² = 0 成立;
    5.  `y` ² = `x` ³ + 3`x` + 2 满足椭圆曲线的定义，参数为 `a` = 3 和 `b` = 2，判别式为 Δ = −3456;
    6.  `y` ² = `x` ³ − 3`x` + 2 不是椭圆曲线，因为 `a` = −3, `b` = 2，且 4`a` ³ + 27`b` ² = 0;
    7.  (7)



*y* ² = *x* ³ − 5*x*∕27 满足椭圆曲线的定义，其中 *a* = −5∕27，*b* = 0，Δ = 8000∕19683；

8.  (8)方程 *y* ² = *x* ⁴ + *x* ³ 包含四次项 *x* ⁴，因此，对应的曲线不属于椭圆曲线类别（图 12.5）。![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig5_HTML.png](img/480021_1_En_12_Fig5_HTML.png)

    图 12.5

    问题 **12.1** 的椭圆曲线。面板 (**a**)–(**c**) 上的矩形网格步长为 2

1.  12.2

    *解答。*

    曲线 *S* 的图形如图 12.6 所示。曲线 *S* 不是椭圆曲线，因为其判别式不为零的条件不成立：Δ = −16(4*a* ³ + 27*b* ²) = −16(4(−12)³ + 27 ⋅ 16²) = 0。这一事实的几何表现是图形上存在一个坐标为 (−2, 0) 的自交点。![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig6_HTML.png](img/480021_1_En_12_Fig6_HTML.png)

    图 12.6

    问题 **12.2** 的曲线 *S*。矩形网格步长为 2。点 (2, 0) 是曲线 *y* ² = *x* ³ − 12*x* + 16 的交点

1.  12.3

    *解答。*

    使用公式 Δ = −16(4*a* ³ + 27*b* ²)，我们得到

    1.  (1)

        Δ = −3376，图形有一个连通分量；

    2.  (2)

        Δ = −368，一个连通分量；

    3.  (3)

        Δ = −4096，一个连通分量；

    4.  (4)

        Δ = 36, 352，图形由两个连通分量组成。

1.  12.4

    *解答。*

    展开表达式 ![ $$\left ( \dfrac {3x_A²+a}{2y_A} \right )²-2x_A$$ ](img/480021_1_En_12_Chapter_TeX_IEq50.png) 并合并同类项，我们得到 *x* [2*A*] 的公式：![ $$\displaystyle \begin{aligned} x_{2A} &amp;{}= \left( \dfrac{9x_A⁴+6a x_A²+a²}{4y_A²}\right)²-2x_A \\ &amp;{}= \dfrac{9x_A⁴+6a x_A²+a²-8x_Ay_A²}{4y_A²} \\ &amp;{}= \dfrac{9x_A⁴+6a x_A²+a²-8x_A(x_A³+ax_A+b)}{4(x_A³+ax_A+b)²} \\ &amp;{}= \dfrac{x_A⁴-2ax_A²-8bx_A+a²}{4x_A³+4ax_A+4b}. \end{aligned} $$ ](img/480021_1_En_12_Chapter_TeX_Equg.png)

    在代数变换中，使用了等式 ![ $$y_A²=x_A³+ax_A+b$$ ](img/480021_1_En_12_Chapter_TeX_IEq51.png)，该等式对椭圆曲线上所有点的坐标都成立。

    因此，倍点公式的代数变体得证。

1.  12.5

    *解答。*

    将每个点的坐标代入曲线方程 *y* ² = *x* ³ − 7*x* + 19：![ $$\displaystyle \begin{aligned} 5² &amp;{} = (-2)³ -7(-2) + 19, \text{ 或 }25=25;\\ (-5)² &amp;{} = (-1)³ -7(-1) + 19, \text{ 或 }25=25;\\ 1045² &amp;{} = 103³ -7(103) + 19, \text{ 或 }1\,092\,025=1\,092\,025\. \end{aligned} $$ ](img/480021_1_En_12_Chapter_TeX_Equh.png)

    在所有三种情况下，我们都得到了真实的等式，这就是为什么所考虑的点属于椭圆曲线 *y* ² = *x* ³ − 7*x* + 19。

1.  12.6

    *解答。*

    使用倍点公式 (12.12)。将题目陈述中的数值 *a* = 0, *b* = 15, *x* [*A*] = 1 和 *y* [*A*] = 4 代入其中。然后我们得到![ $$\displaystyle \begin{aligned} \begin{cases} x_{2A} = \left(\dfrac{3\cdot 1²+0}{2\cdot 4}\right)² - 2\cdot 1 = \left(\dfrac{3}{8}\right)²-2=-\dfrac{119}{64},\\ y_{2A} = -4 + \dfrac{3}{8}\left(1 - \left(-\dfrac{119}{64}\right)\right)=-\dfrac{1499}{512}. \end{cases} \end{aligned}$$ ](img/480021_1_En_12_Chapter_TeX_Equi.png)

    因此，等式 2(1, 4) = (−119∕64, −1499∕512) 在曲线 *y* ² = *x* ³ + 15 上成立。

1.  12.7*答案：*

    1.  (1)

        (2, −3)；

    2.  (2)

        (−7∕4, −21∕8)。

1.  12.9

    *答案：* (−2, −4)。

1.  12.10

    *答案：* (1∕36, 809∕216)。

1.  12.11*答案：*

    1.  (1)

        (422∕361, 25449∕6859)；

    2.  (2)

        (793∕121, −23132∕1331)。

1.  12.12

    *答案：* (33, 190)。

1.  12.13

    *答案：* ![ $$\mathcal {O}$$ ](img/480021_1_En_12_Chapter_TeX_IEq52.png)。

1.  12.14

    *解答。*

    假设有理点 *P*(*x*, *y*) 在计算机系统内存中表示为清单 12.1（程序代码第 14–21 行）中描述的 RationalPoint 类的对象。

    让我们展示函数 is_point( ) 的实现，该函数根据点 *P*(*x*, *y*) 是否属于椭圆曲线 *y* ² = *x* ³ + *ax* + *b* 返回 True 或 False 值。

    def is_point(p):    # 无穷远点    if p.x.d == 0 and p.y.d == 0:        return True    elif p.x.d == 0 or p.y.d == 0:        raise ValueError("坐标分母为零")    # 检查条件 y ∗ y = x ∗ x ∗ x + a ∗ x + b    temp1 = a.d ∗ b.d ∗ p.x.n ∗ p.x.n ∗ p.x.n + \            a.n ∗ b.d ∗ p.x.n ∗ p.x.d ∗ p.x.d + \            a.d ∗ b.n ∗ p.x.d ∗ p.x.d ∗ p.x.d    temp2 = a.d ∗ b.d ∗ p.x.d ∗ p.x.d ∗ p.x.d    temp3 = temp2 ∗ p.y.n ∗ p.y.n - temp1 ∗ p.y.d ∗ p.y.d    return temp3 == 0



脚注 123

# 索引

(0, 1)-矩阵，*参见* 矩阵，二元

阿贝尔-鲁菲尼定理，*参见* 定理，阿贝尔-鲁菲尼

横坐标

代数余子式，*参见* 余子式

复数的代数形式，*参见* 复数，代数形式

算法
- 椭圆曲线上点的加法
- 计算行列式
- 欧几里得
- 格拉姆-施密特，*参见* 格拉姆-施密特过程
- 性质
    - 确定性
    - 方向性
    - 离散性
    - 步骤的基本性
    - 批量性
- 罗伊-沃舍尔，*参见* 算法，沃舍尔
- 斯特拉森
- 沃舍尔
    - 修正版

字母表
- 希腊字母
- 拉丁字母

三角形的高

直线与平面的夹角

直线间的夹角
- 相邻

平面间的夹角

零化多项式，*参见* 多项式，零化

离心率异常

反埃尔米特矩阵，*参见* 矩阵，反埃尔米特

纵坐标

阿甘图

复数的辐角
- 主值

数组
- 二维

加法的结合律

乘法的结合律

双曲线的渐近线

渐近复杂性
- 高斯消元法的

反向传播

基本子式，*参见* 子式，基本

基本子式定理，*参见* 定理，基本子式

基本运算

向量的基展开

基态

基本步骤

大 *O* 表示法

双线性型
- 极化
- 正定
- 线性性质
- 对称

三角形的角平分线

比特

分块矩阵

加边子式法，*参见* 方法，加边子式

双曲线的分支

直线的标准方程

二次型的标准型

方程的标准型

二阶曲线方程的标准型

标准坐标系，*参见* 坐标系，标准

基数

柯西-布尼亚科夫斯基不等式，*参见* 不等式，柯西-布尼亚科夫斯基

柯西-施瓦茨不等式，*参见* 不等式，柯西-布尼亚科夫斯基

凯莱-哈密顿定理，*参见* 定理，凯莱-哈密顿

中心曲线

特征方程

特征多项式，*参见* 多项式，特征

圆

类 `O(g(n))`

线性组合的系数

方程组的系数

直线方程的系数

余子式

共线性

共线向量

矩阵的列

列
- 线性相关
- 线性无关

加法的交换律

对易子

元素的余子式

复数
- 代数形式
- 指数形式
- 虚部
- 纯虚数
- 实部
- 三角形式

向量的分量

算子的复合

计算基态

直线共面条件

直线相交条件

直线属于平面条件

平面正交条件

直线与平面平行条件

平面平行条件

两直线平行条件

直线与平面垂直条件

复数的共轭

合取

常数项

受控非门

受控相位元件

向量的坐标

坐标系
- 标准
- 笛卡尔
- 极坐标

共面向量

角子式，*参见* 子式，角

`C`，编程语言

克拉默法则，*参见* 方法，克拉默

副对角线，*参见* 次对角线

叉积，*参见* 向量积

密码学

二阶曲线
- 退化
- 非退化

尖点

多项式的次数

行列式
- 一阶
- 拉普拉斯展开
- *n* 阶
- 二阶
- 三阶
- 范德蒙德

向量组的行列式

点到平面的距离

点到直线的距离

矩阵的对角化

对角矩阵，*参见* 矩阵，方阵，对角

矩阵差

向量差

有向图，*参见* 图，有向

狄拉克矩阵

狄拉克符号

方向向量，*参见* 向量，方向

方向余弦

准线
- 椭圆的
- 双曲线的
- 抛物线的

析取

点间距离

点到平面的距离

乘法对加法的分配律

点积，*参见* 标量积

倍点公式，*参见* 公式，倍点

点的倍乘

离心率
- 双曲线的

椭圆的离心率

阶梯矩阵，*参见* 矩阵，阶梯

边

特征值

特征向量

元素 `π∕8`

初等变换

矩阵的元素

椭圆

椭圆曲线

端点

线段的端点

相等的复数

矩阵相等

相等的向量

过两点的直线方程

正交于向量的平面方程

过三点的平面方程

过两给定点的直线方程

二阶曲线方程

欧几里得空间

欧几里得算法，*参见* 算法，欧几里得

欧拉公式，*参见* 公式，复数的欧拉公式

泡利矩阵的欧拉恒等式

量子系统的演化

向量在基下的展开

复数的指数形式，*参见* 复数，指数形式

矩阵的指数

费马大定理，*参见* 定理，费马大

椭圆的焦距

抛物线的焦参数

焦点
- 椭圆的
- 双曲线的
- 抛物线的

公式
- 卡尔达诺
- 棣莫弗
- 倍点
- 复数的欧拉
- 矩阵乘积的逆

`Fortran`，编程语言

前向传播

自由未知量

函数
- 指数
- 分式有理
- 时间复杂度
- 三角

基本解组

代数基本定理，*参见* 定理，代数基本

门

高斯消元法，*参见* 方法，高斯

平面的一般方程
- 完整
- 不完整

平面上直线的一般方程

格拉姆-施密特过程

图
- 有向
- 无向

图示

图论

阿达马元素

阿达马门

埃尔米特共轭矩阵，*参见* 矩阵，埃尔米特共轭

埃尔米特矩阵，*参见* 矩阵，埃尔米特

黑塞法式，*参见* 直线方程的标准型

高性能计算

霍尔三元组

双曲线
- 等轴

恒等置换，*参见* 置换，恒等

恒等变换

复数的虚部，*参见* 复数，虚部

虚数单位

关联顶点和边

不完全伽马函数

归纳步骤

不等式
- 柯西-布尼亚科夫斯基
- 三角，*参见* 三角不等式

内积，*参见* 标量积

平面方程的截距式

直线方程的截距式

求逆

雅可比恒等式
- 对易子的
- 向量的

雅可比方法，*参见* 方法，雅可比

`Java`，编程语言

已知项

克罗内克-卡佩利定理，*参见* 定理，克罗内克-卡佩利

克罗内克符号

拉格朗日恒等式

拉格朗日方法，*参见* 方法，拉格朗日

拉普拉斯展开

惯性定律

向量的长度

行的线性组合

向量的线性组合

线性相关的向量组

线性无关的向量组

线性项

列表

矩阵的对数

下三角矩阵，*参见* 矩阵，下三角

向量的模

主对角线

矩阵
- 邻接
- 伴随
- 反埃尔米特
- 双线性型
- 二元
- 简记
- 经典伴随，*参见* 矩阵，伴随
- 余子式
- 复
- 阶梯
- 函数
- 埃尔米特
- 埃尔米特共轭
- 希尔伯特
- 逆
- 下三角
- 表示法
- 二次型
- 可达性
- 实
- 矩形
- 自伴，*参见* 矩阵，埃尔米特
- 方阵
    - 反对称
    - 退化，*参见* 矩阵，方阵，奇异
    - 对角
    - 单位
    - 非退化，*参见* 矩阵，方阵，非奇异
    - 非奇异
    - 零，*参见* 矩阵，方阵，零
    - 奇异
    - 对称
    - 单位，*参见* 矩阵，方阵，单位
    - 零
- 转置
- 酉
- 上三角

矩阵代数

方程组的矩阵形式

方程组的矩阵
- 增广

向量组的矩阵

矩阵幂定理，*参见* 定理，矩阵幂

矩阵，斜埃尔米特，*参见* 矩阵，反埃尔米特

态的测量

三角形的中位线

方法
- 加边子式
- 克拉默
- 初等变换
- 消元法，*参见* 方法，高斯
- 高斯
- 高斯-若尔当
- 求逆矩阵
- 雅可比
- 拉格朗日
- 数学归纳法

闵可夫斯基不等式，*参见* 三角不等式

子式
- 基本
- 角

混合积，*参见* 标量三重积

复数的模

向量的模

*n* 维空间

法向量，*参见* 法向量

平面的法线方程

直线方程的标准型

单位向量

归一化因子

法向量

向量的范数
- 性质

零向量，*参见* 零向量

数
- 复数
- 比例
- 斐波那契

数论

`NumPy`，库

*n* 维向量，*参见* 向量

对径点

反向向量

光学性质
- 椭圆的
- 双曲线的
- 抛物线的

纵坐标

正交性

标准正交性

平行六面体

直线的参数

抛物线的参数，*参见* 抛物线的焦参数

线段的参数

直线的参数方程

椭圆的参数形式

`Pascal`，编程语言

路径
- 平凡

泡利元素

泡利矩阵

平面束

置换
- 恒等

相位元件

主元元素

主元行

平面
- 复

无穷远点

多项式
- 零化
- 特征
- 矩阵的

位置向量

后置条件

前置条件

谓词

数学归纳法原理，*参见* 方法，数学归纳法

数与矩阵的乘积

数与向量的乘积

复数的乘积

矩阵的乘积

点在直线上的投影

向量在直线上的投影

在 `ΓA30C0B` 和 `ΓA30C1B` 上的投影

算法正确性证明

行列式的性质

单位矩阵的性质

零矩阵的性质

勾股定理，*参见* 定理，勾股

`Python`，编程语言

二次型
- 交替
- 退化
- 负定
- 非退化
- 正定

二次项

量子计算机

量子力学算子

量子系统

量子比特

秩

二次型的秩

复数的实部，*参见* 复数，实部

方程的右端项，*参见* 已知项

根
- 方程的
- 复数的 *n* 次根
- 单位根

鲁歇-卡佩利定理，*参见* 定理，克罗内克-卡佩利

路径

矩阵的行

行
- 线性相关
- 线性无关

罗伊-沃舍尔算法，*参见* 算法，沃舍尔

标量

标量积
- 性质

标量三重积
- 性质

次对角线

久期方程

久期运动

线段

自伴矩阵，*参见* 矩阵，埃尔米特

自交

半轴
- 椭圆的
    - 长轴
- 双曲线的
    - 虚轴
    - 实轴

序列
- 斐波那契，*参见* 数，斐波那契

级数

集合
- 复数集
- 实数集

二次型的符号差

相似变换

相似矩阵

斜埃尔米特矩阵，*参见* 矩阵，反埃尔米特

异面直线

直线方程的斜截式

过给定点的直线方程的斜截式

直线的斜率

方程组的解
- 平凡

空间
- *n* 维
- 一维
- 三维
- 二维

迹，*参见* 迹

斯特拉森算法，*参见* 算法，斯特拉森

复数和

矩阵和

向量和

西尔维斯特判据

线性方程组
- 相容
- 确定
- 齐次
- 不相容
- 非齐次
- 矩形
- 方
- 不定

切线
- 椭圆的
- 双曲线的
- 抛物线的

四面体

定理
- 阿贝尔-鲁菲尼
- 基本子式
- 凯莱-哈密顿
- 费马大
- 代数基本
- 克罗内克-卡佩利
- 拉普拉斯
- 矩阵幂
- 勾股
- 鲁歇-卡佩利，*参见* 定理，克罗内克-卡佩利

时间复杂度函数，*参见* 函数，时间复杂度

迹
- 单位矩阵的

转置

三角不等式

三角形法则

复数的三角形式，*参见* 复数，三角形式

三角公式

酉矩阵，*参见* 矩阵，酉

单位向量

上三角矩阵，*参见* 矩阵，上三角

向量
- 方向

平面的向量方程

向量积
- 性质

向量三重积

顶点
- 椭圆的
- 双曲线的
- 抛物线的

韦达公式

沃舍尔算法，*参见* 算法，沃舍尔

零方程

零向量




1.  利奥波德·克罗内克（1823–1891），德国数学家。↩︎

2.  卡尔·古斯塔夫·雅各布·雅可比（1804–1851），德国数学家。↩︎

3.  沃尔克·斯特拉森（生于 1936 年），德国数学家。↩︎

4.  花拉子米（穆罕默德·伊本·穆萨·花拉子米）（约 780 年–约 850 年），杰出的数学家、天文学家、地理学家和哲学家。“代数”一词源于他著作的名称，该著作包含了将问题简化为若干代数方程的通用解法 [9]。↩︎

5.  查尔斯·安东尼·理查德·霍尔（生于 1934 年），专攻计算机科学的英国科学家。↩︎

6.  斯蒂芬·沃舍尔（1935–2006），计算机科学领域的美国研究员。↩︎

7.  伯纳德·罗伊（生于 1934 年），法国数学家。↩︎

8.  欧仁·夏尔·卡塔兰（1814–1894），比利时数学家。↩︎

9.  皮埃尔-西蒙·拉普拉斯侯爵（1749–1827），法国数学家、物理学家和天文学家。↩︎

10.  以斐波那契之名为人所知的是中世纪数学家莱昂纳多·皮萨诺（约 1170 年–约 1250 年）。↩︎

11.  亚历山大-泰奥菲尔·范德蒙德（1735–1796），法国数学家和音乐家。↩︎

12.  大卫·希尔伯特（1862–1943），德国数学家。↩︎

13.  加布里埃尔·克拉默（1704–1752）是日内瓦数学家。↩︎

14.  阿尔弗雷多·卡佩利（1855–1910），意大利数学家。↩︎

15.  欧仁·鲁歇（1832–1910），法国数学家。↩︎

16.  约翰·卡尔·弗里德里希·高斯（1777–1855），杰出的德国数学家和天文学家。↩︎

17.  威廉·若尔当（1842–1899），德国大地测量学家和数学家。↩︎

18.  让-罗伯特·阿尔冈（1768–1822），法国数学家。↩︎

19.  莱昂哈德·欧拉（1707–1783），杰出的瑞士数学家。↩︎

20.  亚伯拉罕·棣莫弗（1667–1754），法国裔英国数学家。↩︎

21.  希罗尼穆斯·卡尔达诺（1501–1576），意大利数学家和哲学家。↩︎

22.  洛多维科·费拉里（1522–1565），意大利数学家。↩︎

23.  尼尔斯·亨里克·阿贝尔（1802–1829），挪威数学家。↩︎

24.  保罗·鲁菲尼（1765–1822），意大利数学家。↩︎

25.  保罗·阿德里安·莫里斯·狄拉克（1902–1984），英国物理学家。↩︎

26.  沃尔夫冈·恩斯特·泡利（1900–1958），瑞士和美国物理学家。↩︎

27.  雅克·所罗门·阿达马（1865–1963），法国数学家。↩︎

28.  约瑟夫-路易·拉格朗日（1736–1813），法国数学家、力学家和天文学家。↩︎

29.  弗朗索瓦·韦达，拉比戈蒂埃领主（1540–1603），法国数学家。↩︎

30.  艾萨克·牛顿（1643–1727），英国数学家、物理学家、力学家和天文学家。↩︎

31.  向量也使用另一种表示法，即在其符号上方放置一个箭头。例如，使用此方法，向量 `a` 和 `b` 将表示为 ![ $$\overrightarrow {a}$$ ](img/480021_1_En_5_Chapter_TeX_IEq2.png) 和 ![ $$\overrightarrow {b}$$ ](img/480021_1_En_5_Chapter_TeX_IEq3.png)。↩︎

32.  赫尔曼·闵可夫斯基（1864–1909），德国数学家。↩︎

33.  约根·佩德森·格拉姆（1850–1916），丹麦数学家。↩︎

34.  埃哈特·施密特（1876–1959），德国数学家。↩︎

35.  阿瑟·凯莱（1821–1895），英国数学家。↩︎

36.  威廉·罗恩·哈密顿（1805–1865），爱尔兰数学家和物理学家。↩︎

37.  奥古斯丁-路易·柯西（1789–1857），法国数学家和力学家。↩︎

38.  维克托·雅科夫列维奇·布尼亚科夫斯基（1804–1889），俄罗斯数学家和数学史学家。↩︎

39.  卡尔·赫尔曼·阿曼杜斯·施瓦茨（1843–1921），德国数学家。↩︎

40.  萨摩斯的毕达哥拉斯，Πυθαγόρας ὁ Σάμιος（约公元前 570 年–约公元前 495 年），古希腊哲学家和数学家。↩︎

41.  勒内·笛卡尔（1596–1650），法国哲学家、数学家、物理学家和生理学家。↩︎

42.  路德维希·奥托·黑塞（1811–1874），德国数学家。↩︎

43.  詹姆斯·约瑟夫·西尔维斯特（1814–1897），英国数学家。↩︎

44.  约翰内斯·开普勒（1571–1630），德国数学家和天文学家。↩︎

45.  自交的一个例子见第 403 页的图 12.6。尖点的一个例子见第 385 页的图 12.1e。↩︎

46.  皮埃尔·德·费马（1601–1665），法国数学家和律师。↩︎

47.  欧几里得（Εὐκλείδης）（约公元前 325 年–公元前 265 年之前），古希腊数学家。↩︎

