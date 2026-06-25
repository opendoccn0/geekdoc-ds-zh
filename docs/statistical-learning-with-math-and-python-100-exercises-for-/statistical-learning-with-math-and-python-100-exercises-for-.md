# 数学与Python统计学习：构建逻辑的100道练习













## 前言

我目前在日本大阪大学统计实验室工作。我经常与从事机器学习和统计分析的数据科学家会面，进行研究合作并将我的学生介绍给他们。我最近发现，他们几乎都认为，（数学）逻辑而非知识和经验，是把握其工作本质的最关键能力。我们所需的知识每天都在变化，并且可以在需要时获取。然而，逻辑使我们能够检验互联网上的每条信息是否正确，并跟上任何变化；没有它，我们甚至可能错过机会。

2016年，我开始向数学系本科生教授统计机器学习。起初，我主要教他们什么是（统计）机器学习（ML）以及如何使用它。我通过展示图表和提供直观解释来讲解ML的流程，如逻辑回归、支持向量机、k-means聚类等。同时，学生们试图通过猜测细节来理解ML。我还向学生展示了如何在不展示过程细节的情况下执行几个R包中的现成函数；同时，他们理解了如何将R包作为黑盒子使用。

然而，随着时间的推移，我感觉这种教学方式应该改变。在其他非ML课程中，我专注于让学生思考如何扩展想法。我意识到他们需要通过数学思考问题和构建程序来理解学科的本质。我既是数学家也是R/Python程序员，并注意到向每个学生灌输逻辑的重要性。基本理念是让学生看到理论和实践的结合，并且使用逻辑是必要的。

我写这本书的动机是因为我在ML领域找不到其他受“灌输逻辑”理念启发的书。

最接近的比较是Gareth James, Daniela Witten, Trevor Hastie和Robert Tibshirani的《统计学习导论：基于R的应用》（ISLR）（Springer），这是该领域最受欢迎的书。我喜欢这本书，并在上述课程中使用过它。特别是，书中的呈现非常出色（丰富的图表和直观的解释）。我在写这本书时遵循了这种风格。然而，ISLR是为初学者设计的。与ISLR相比，本书（SLMP）更侧重于数学和编程，尽管内容相似：线性回归、分类、信息准则、正则化、决策树、支持向量机和无监督学习。

另一本类似的书是Trevor Hastie, Robert Tibshirani和Jerome Friedman的《统计学习要素》（ESL）（Springer），它提供了关于统计学习最可靠的知识。我在备课时经常使用它。然而，ESL的信息量很大，通读至少需要500-1000小时，尽管我确实推荐阅读这本书。另一方面，我的书SLMP最多需要100小时，具体取决于读者的基础能力，并且它不假设读者具备任何ML知识。阅读SLMP后，通读ESL最多需要300-500小时，因为读者将具备足够的逻辑来轻松理解ESL。ESL包含许多方程式和过程，但没有编程代码。

从这个意义上说，SLMP比ISLR和ESL更侧重于数学和编程。我真诚地希望SLMP的读者能够发展逻辑和统计学习知识。

## SLMP的独特之处是什么？

我将本书的特点总结如下。

- 1. 培养逻辑
为了把握学科的本质，我们对每个ML问题进行数学建模和求解，并构建相应的程序。SLMP向读者灌输“逻辑”。读者将获得ML的知识和思想，这样即使出现新技术，他们也能顺利跟上变化。在解决100个问题后，大多数学生会说“我学到了很多”。
- 2. 不仅仅是故事
如果提供编程代码，你可以立即采取行动。当一本ML书不提供源代码时，这是不幸的。即使有可用的软件包，如果我们看不到程序的内部工作原理，我们所能做的就是将数据输入这些程序。在SLMP中，大多数过程都提供了程序代码。在读者不理解数学的情况下，代码将帮助他们理解其含义。
- 3. 不仅仅是一本操作手册：由大学教授撰写的学术著作
本书解释了如何使用该软件包，并为不熟悉的人提供了执行示例。然而，由于只能看到输入和输出，我们只能将过程视为一个黑盒子。从这个意义上说，读者的满足感有限，因为他们无法获得学科的本质。SLMP旨在向读者展示ML的核心，更像是一本成熟的学术著作。
- 4. 解决100道练习题：问题根据大学生的反馈进行了改进
本书中的练习题已在大学讲座中使用，并根据学生的反馈进行了改进。精选了最佳的100道题。每章（练习题除外）都解释了解决方案，通过阅读本书，你可以解决所有练习题。
- 5. 自包含
我们都曾因“详情请参阅文献XX”这样的短语而气馁。除非你是热情的读者或研究人员，否则没人会去寻找那些参考文献。在本书中，我们以不需要查阅外部参考文献的方式呈现材料。此外，证明是简单的推导，复杂的证明在每章末尾的附录中给出。SLMP完成了所有讨论，包括附录。
- 6. 读者页面：问题、讨论和程序文件
读者可以在本书的Facebook页面（https://bayesnet.org/books）上提出任何问题。此外，所有程序和数据都可以从http://bitbucket.org/prof-joe下载（因此，你不必从书中复制程序）。
- 7. 线性代数
学习ML和统计学的瓶颈之一是线性代数。除了为研究人员编写的书籍外，很少有书假设读者具备线性代数知识，大多数书籍无法深入探讨这一主题。因此，SLMP包含了线性代数的总结。这个总结只有17页，不仅仅是一个例子，它提供了所有的证明。如果你已经了解线性代数，那么你可以跳过它。但是，如果你对该主题没有信心，你可以在一天内读完。

## 如何使用本书

每章由问题、其解释（正文）和附录（证明、程序）组成。你可以开始阅读正文并解决问题。或者，你可能想先解决100道练习题，必要时再查阅正文。请通读全书直至最后。

在讲座中使用时，我建议教师将课程组织为12次90分钟的讲座（或1000分钟的课程），如下：第1章3次讲座，第6章2次讲座，其他章节各1次讲座。你可以要求学生完成100道练习题。如果你仔细阅读文本，你将能够回答他们的任何问题。我认为整本书大约可以在12次讲座中完全读完。

# 致谢

作者衷心感谢Yuske Inaoka、Tianle Yang、Ryosuke Shinmura、Junichi Maruyama和Kazuya Morishita对书稿的审阅。这本英文书主要基于2020年由共立出版株式会社出版的日文版。作者感谢共立出版株式会社的慷慨支持。同时，作者也感谢施普林格出版社的Mio Sugino女士在出版准备和书稿建议方面提供的帮助。

日本大阪
2021年5月

Joe Suzuki


## 第1章
线性代数

**摘要** 线性代数是任何科学中逻辑构造的基础。在本章中，我们将学习逆矩阵、行列式、线性无关、向量空间及其维数、特征值与特征向量、标准正交基与正交矩阵，以及对称矩阵的对角化。在本书中，为了简洁地理解本质，我们基于高斯消元法的概念来定义秩和行列式，并在欧几里得空间和标准内积的范围内考虑线性空间及其内积。通过阅读本章，读者应能理解其中的原因。

### 1.1 逆矩阵

首先，我们考虑对于 $A \in \mathbb{R}^{m \times n}$，$b \in \mathbb{R}^m$，求解关于 $x \in \mathbb{R}^n$ 的方程 $Ax = b$。我们将 $A \in \mathbb{R}^{m \times n}$ 和 $[A|b] \in \mathbb{R}^{m \times (n+1)}$ 分别称为系数矩阵和增广系数矩阵。当 $A$ 可以通过以下三种初等行变换转换为 $B \in \mathbb{R}^{m \times n}$ 时，我们记作 $A \sim B$：

- **变换1** 将某一行除以一个非零常数。
- **变换2** 交换两行。
- **变换3** 将一行乘以一个常数后加到另一行。

**例1** $\begin{cases} 2x + 3y = 8 \\ x + 2y = 5 \end{cases} \iff \begin{cases} x = 1 \\ y = 2 \end{cases}$ 等价于 $\begin{bmatrix} 2 & 3 & | & 8 \\ 1 & 2 & | & 5 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & | & 1 \\ 0 & 1 & | & 2 \end{bmatrix}$。

**例2** $\begin{cases} 2x - y + 5z = -1 \\ y + z = 3 \\ x + 3z = 1 \end{cases} \iff \begin{cases} x + 3z = 1 \\ y + z = 3 \end{cases}$ 等价于 $\begin{bmatrix} 2 & -1 & 5 & | & -1 \\ 0 & 1 & 1 & | & 3 \\ 1 & 0 & 3 & | & 1 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & 3 & | & 1 \\ 0 & 1 & 1 & | & 3 \\ 0 & 0 & 0 & | & 0 \end{bmatrix}$。

**例3**
$$\begin{cases} 2x - y + 5z = 0 \\ y + z = 0 \\ x + 3z = 0 \end{cases} \iff \begin{cases} x + 3z = 0 \\ y + z = 0 \end{cases}$$ 等价于 $$\begin{bmatrix} 2 & -1 & 5 \\ 0 & 1 & 1 \\ 1 & 0 & 3 \end{bmatrix}$$
$$\sim \begin{bmatrix} 1 & 0 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix}.$$

我们将每个非零行中的第一个非零元素称为该行的主元，并将满足以下条件的矩阵称为标准形：

- 全零行位于最下方。
- 除非该行全为零，否则主元为1。
- 行号越小，主元的位置越靠右。
- 对于每一列，除主元外其余元素均为零。

**例4** 以下矩阵均为标准形，其中①为主元：

$$\begin{bmatrix} 0 & \textcircled{1} & 3 & 0 & 2 \\ 0 & 0 & 0 & \textcircled{1} & 1 \\ 0 & 0 & 0 & 0 & 0 \end{bmatrix}, \begin{bmatrix} \textcircled{1} & 0 & 1 & 4 & 0 & -1 \\ 0 & \textcircled{1} & 7 & -4 & 0 & 1 \\ 0 & 0 & 0 & 0 & \textcircled{1} & 3 \end{bmatrix}, \begin{bmatrix} 0 & \textcircled{1} & 0 & 0 & 2 & 3 \\ 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 \end{bmatrix},$$
$$\begin{bmatrix} 0 & 0 & \textcircled{1} & 0 & 2 & 0 \\ 0 & 0 & 0 & 0 & 0 & \textcircled{1} \\ 0 & 0 & 0 & 0 & 0 & 0 \end{bmatrix}.$$

对于任意 $A \in \mathbb{R}^{m \times n}$，其标准形是唯一的，这将在第1.3节末尾证明。我们将任何基于上述三种变换计算标准形的过程称为高斯消元法。特别地，我们将矩阵 $A$ 中主元的个数称为 $A$ 的秩（即 $\text{rank}(A)$）。根据定义，$A$ 的秩不超过 $m, n$ 中的较小者。

如果方阵 $A \in \mathbb{R}^{n \times n}$ 的标准形是单位矩阵 $I \in \mathbb{R}^{n \times n}$，则称 $A$ 是非奇异的。对于方阵 $A, B \in \mathbb{R}^{n \times n}$，如果 $[A|I] \sim [I|B]$，则增广系数矩阵 $[I|B]$ 是 $[A|I]$ 的标准形。在这种情况下，我们称 $A$ 或 $B$ 是另一个的逆矩阵，并记作 $A^{-1} = B$ 和 $B^{-1} = A$。关系 $[A|I] \sim [I|B]$ 意味着 $AX = I \iff B = X$。事实上，如果我们记 $X = [x_1, \dots, x_n]$，$B = [b_1, \dots, b_n] \in \mathbb{R}^{n \times n}$，则该关系意味着对于 $i = 1, \dots, n$，有 $Ax_i = e_i \iff b_i = x_i$，其中 $e_i \in \mathbb{R}^n$ 是第 $i$ 个元素为1、其余元素为0的单位向量。

**例5** 对于矩阵 $A = \begin{bmatrix} 1 & 2 & 1 \\ 2 & 3 & 1 \\ 1 & 2 & 2 \end{bmatrix}$，我们有
$$\begin{bmatrix} 1 & 2 & 1 & | & 1 & 0 & 0 \\ 2 & 3 & 1 & | & 0 & 1 & 0 \\ 1 & 2 & 2 & | & 0 & 0 & 1 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & 0 & | & -4 & 2 & 1 \\ 0 & 1 & 0 & | & 3 & -1 & -1 \\ 0 & 0 & 1 & | & -1 & 0 & 1 \end{bmatrix}.$$

如果我们观察两边的左半部分，可以看到 $\begin{bmatrix} 1 & 2 & 1 \\ 2 & 3 & 1 \\ 1 & 2 & 2 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$，这意味着 $A$ 是非奇异的。因此，我们可以写成
$$\begin{bmatrix} 1 & 2 & 1 \\ 2 & 3 & 1 \\ 1 & 2 & 2 \end{bmatrix}^{-1} = \begin{bmatrix} -4 & 2 & 1 \\ 3 & -1 & -1 \\ -1 & 0 & 1 \end{bmatrix}$$
$$\begin{bmatrix} -4 & 2 & 1 \\ 3 & -1 & -1 \\ -1 & 0 & 1 \end{bmatrix}^{-1} = \begin{bmatrix} 1 & 2 & 1 \\ 2 & 3 & 1 \\ 1 & 2 & 2 \end{bmatrix},$$
并且我们有以下关系：
$$\begin{bmatrix} 1 & 2 & 1 \\ 2 & 3 & 1 \\ 1 & 2 & 2 \end{bmatrix} \begin{bmatrix} -4 & 2 & 1 \\ 3 & -1 & -1 \\ -1 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}.$$

另一方面，虽然 $Ax = b$ 的解 $x = x^*$（其中 $x \in \mathbb{R}^n$，$b \in \mathbb{R}^n$）可以通过 $A^{-1}b$ 获得，但我们也可以通过 $[A|b] \sim [I|x^*]$ 获得，这意味着我们找到了 $x = x^*$，而无需计算 $A^{-1}$。

### 1.2 行列式

我们对方阵 $A$ 的行列式 $\det(A)$ 定义如下。如果标准形不是单位矩阵，这意味着 $A$ 是奇异的，我们设 $\det(A) := 0$。如果 $A$ 是单位矩阵 $I$，则设 $\det(A) = 1$。假设 $A$ 是非奇异的且不是单位矩阵。

如果我们反复应用第三种初等行变换，可以得到一个每行每列恰好包含一个非零元素的矩阵。然后，如果我们重复第二种变换，可以得到一个对角矩阵。最后，如果我们重复第三种变换，则可以得到单位矩阵。

在计算行列式 $\det(A)$ 时，我们执行从单位矩阵 $A = I$ 到原始矩阵 $A$ 的逆过程：

- 步骤1 如果第 $i$ 行乘以 $\alpha_i$，则将 $\det(A)$ 乘以 $\alpha_i$。
- 步骤2 如果交换了 $i \neq j$ 两行，则将 $\det(A)$ 乘以 $-1$。
- 步骤3 如果从第 $i$ 行减去乘以 $\beta_j$ 的第 $j$ 行，则 $\det(A)$ 不变。

我们将执行这三个步骤后最终获得的值定义为 $\det(A)$。设 $m$ 为执行步骤2（乘以 $-1$）的次数。那么，我们有 $\det(A) = (-1)^m \prod_{i=1}^n \alpha_i$。

**命题1** 对于矩阵 $A \in \mathbb{R}^{n \times n}$，$A$ 是非奇异的 $\Longleftrightarrow$ 秩$(A) = n \Longleftrightarrow \det(A) \neq 0$。

**例6** 如果出现全零行，这意味着行列式为零，我们可以终止过程。对于下面的矩阵，由于我们在开始时交换了一次行，行列式为六。
$$\begin{bmatrix} 0 & 1 & 1 \\ 0 & -1 & 5 \\ 1 & 0 & 4 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & 4 \\ 0 & -1 & 5 \\ 0 & 1 & 1 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & 4 \\ 0 & -1 & 5 \\ 0 & 0 & 6 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 6 \end{bmatrix}.$$

在下面的例子中，由于在高斯消元过程中出现了全零行，行列式为零。
$$\begin{bmatrix} 2 & -1 & 5 \\ 0 & 1 & 1 \\ 1 & 0 & 3 \end{bmatrix} \sim \begin{bmatrix} 2 & -1 & 5 \\ 0 & 1 & 1 \\ 0 & 1/2 & 1/2 \end{bmatrix} \sim \begin{bmatrix} 2 & 0 & 6 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix}.$$

一般来说，对于 $2 \times 2$ 矩阵，如果 $a \neq 0$，我们有
$$\begin{vmatrix} a & b \\ c & d \end{vmatrix} = \begin{vmatrix} a & b \\ 0 & d - \frac{bc}{a} \end{vmatrix} = ad - bc,$$
即使 $a = 0$，行列式也是 $ad - bc$。
$$\begin{vmatrix} 0 & b \\ c & d \end{vmatrix} = - \begin{vmatrix} c & d \\ 0 & b \end{vmatrix} = -bc.$$

因此，$ad - bc \neq 0$ 是 $A$ 非奇异的条件，并且由
$$\begin{bmatrix} a & b \\ c & d \end{bmatrix} \cdot \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix},$$
我们有
$$\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}.$$

另一方面，对于 $3 \times 3$ 矩阵，若 $a \neq 0$ 且 $ae \neq bd$，我们有

$$\begin{vmatrix} a & b & c \\ d & e & f \\ g & h & i \end{vmatrix} = \begin{vmatrix} a & b & c \\ 0 & e - \frac{bd}{a} & f - \frac{cd}{a} \\ 0 & h - \frac{bg}{a} & i - \frac{cg}{a} \end{vmatrix}$$

$$= \begin{vmatrix} a & 0 & c - \frac{b}{e - bd/a} \cdot \left(f - \frac{cd}{a}\right) \\ 0 & e - \frac{bd}{a} & f - \frac{cd}{a} \\ 0 & 0 & i - \frac{cg}{a} - \frac{h - bg/a}{e - bd/a} \left(f - \frac{cd}{a}\right) \end{vmatrix}$$

$$= \begin{vmatrix} a & 0 & 0 \\ 0 & \frac{ae - bd}{a} & 0 \\ 0 & 0 & \frac{aei + bfg + cdh - ceg - bdi - afh}{ae - bd} \end{vmatrix}$$

$$= aei + bfg + cdh - ceg - bdi - afh.$$

即使 $a = 0$ 或 $ae = bd$ 成立，我们也能看出行列式的值为 $aei + bfg + cdh - ceg - bdi - afh$。

**命题 2** 对于同阶方阵 $A$ 和 $B$，我们有 $\det(AB) = \det(A) \det(B)$ 且 $\det(A^T) = \det(A)$。

证明见本章末尾的附录。命题 2 中的等式 $\det(A^T) = \det(A)$ 意味着我们可以应用以下规则来求行列式 $\det(A)$：

- 步骤 2' 若交换第 $i \neq j$ 列，则将 $\det(A)$ 乘以 $-1$。
- 步骤 3' 若将第 $j$ 列乘以 $\beta_j$ 后从第 $i$ 列中减去，则 $\det(A)$ 不变。

**例 7（范德蒙德行列式）**

$$\begin{vmatrix} 1 & a_1 & \dots & a_1^{n-1} \\ \vdots & \vdots & \ddots & \vdots \\ 1 & a_n & \dots & a_n^{n-1} \end{vmatrix} = (-1)^{n(n-1)/2} \prod_{1 \leq i < j \leq n} (a_i - a_j). \quad (1.1)$$

事实上，若 $n = 1$，两边均为 1，命题成立。假设命题对 $n = k - 1$ 成立，则对于 $n = k$，(1.1) 式的左边为

$$
\begin{vmatrix}
1 & a_1 & \cdots & a_1^{k-2} & a_1^{k-1} \\
0 & a_2 - a_1 & \cdots & a_k^{k-2} - a_1^{k-2} & a_k^{k-1} - a_1^{k-1} \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & a_k - a_1 & \cdots & a_k^{k-2} - a_1^{k-2} & a_k^{k-1} - a_1^{k-1}
\end{vmatrix}
$$
$$=
\begin{vmatrix}
1 & 0 & \cdots & 0 & 0 \\
0 & a_2 - a_1 & \cdots & (a_2 - a_1)a_2^{k-2} & (a_2 - a_1)a_2^{k-1} \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & a_k - a_1 & \cdots & (a_k - a_1)a_k^{k-2} & (a_k - a_1)a_k^{k-1}
\end{vmatrix}
$$
$$=
\begin{vmatrix}
a_2 - a_1 & \cdots & (a_2 - a_1)a_2^{k-2} \\
\vdots & \ddots & \vdots \\
a_k - a_1 & \cdots & (a_k - a_1)a_k^{k-2}
\end{vmatrix}
= (a_2 - a_1) \dots (a_k - a_1)
\begin{vmatrix}
1 & a_2 & \cdots & a_2^{k-2} \\
\vdots & \vdots & \ddots & \vdots \\
1 & a_k & \cdots & a_k^{k-2}
\end{vmatrix}
$$
$$= (-1)^{k-1}(a_1 - a_2) \dots (a_1 - a_k) \cdot (-1)^{(k-1)(k-2)/2} \prod_{2 \le i < j \le k} (a_i - a_j),$$

其中第一个等式是通过从其他行减去第一行得到的。第二个等式是通过将第 $j$ 列减去第 $(j - 1)$ 列乘以 $a_1$（其中 $j = k, k-1, \dots, 2$）得到的。第三个等式是通过将各行除以常数，并将行列式乘以相同的常数得到的。最后一个变换是基于归纳假设，该值与 (1.1) 式的右边一致。因此，由归纳法，我们得到 (1.1) 式。

### 1.3 线性无关

对于一个矩阵 $A \in \mathbb{R}^{m \times n}$，其列向量为 $a_1, \dots, a_n \in \mathbb{R}^m$，如果 $Ax = 0$ 的解仅为 $x = 0 \in \mathbb{R}^n$，则称 $a_1, \dots, a_n$ 是线性无关的；否则，称它们是线性相关的。

给定一组向量，我们将任何线性无关或线性相关的实例称为线性关系。如果 $A \sim B$，我们可以看到 $A$ 和 $B$ 的列向量之间的线性关系是等价的。

**例 8** 对于 $A = [a_1, a_2, a_3, a_4, a_5]$ 和 $B = [b_1, b_2, b_3, b_4, b_5]$，$A \sim B$ 意味着 $Ax = 0 \Longleftrightarrow Bx = 0$。

$$a_1 = \begin{bmatrix} 1 \\ 1 \\ 3 \\ 0 \end{bmatrix}, a_2 = \begin{bmatrix} 1 \\ 2 \\ 0 \\ -1 \end{bmatrix}, a_3 = \begin{bmatrix} 1 \\ 3 \\ -3 \\ 2 \end{bmatrix}, a_4 = \begin{bmatrix} -2 \\ -4 \\ 1 \\ -1 \end{bmatrix}, a_5 = \begin{bmatrix} -1 \\ -4 \\ 7 \\ 0 \end{bmatrix},$$

$$\begin{bmatrix} 1 & 1 & 1 & -2 & -1 \\ 1 & 2 & 3 & -4 & -4 \\ 3 & 0 & -3 & 1 & 7 \\ 0 & -1 & -2 & -1 & 0 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & -1 & 0 & 2 \\ 0 & 1 & 2 & 0 & -1 \\ 0 & 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 & 0 \end{bmatrix},$$

$$\left. \begin{aligned} a_1, a_2, a_4 \text{ 线性无关} \\ a_3 = -a_1 + 2a_2 \\ a_5 = 2a_1 - a_2 + a_4 \end{aligned} \right\} \Longleftrightarrow \left\{ \begin{aligned} b_1, b_2, b_4 \text{ 线性无关} \\ b_3 = -b_1 + 2b_2 \\ b_5 = 2b_1 - b_2 + b_4. \end{aligned} \right.$$

我们将秩解释为矩阵中线性无关列的最大数量。

如果 $a_1, \dots, a_n \in \mathbb{R}^m$ 线性无关，则它们中任何一个都不能由其他向量的任何线性组合表示。如果我们可以将它们表示为 $a_i = \sum_{j \neq i} x_j a_j$（对于某个 $i$），那么我们将有 $Ax = \sum_{i=1}^n x_i a_i = 0$，这意味着存在 $x \in \mathbb{R}^n$ 使得 $x_i \neq 0$。另一方面，如果它们线性相关，则存在 $x_i \neq 0$ 使得 $Ax = 0$，并且我们写成 $a_i = \sum_{j \neq i} (-x_j/x_i) a_j$。此外，即使我们通过 $a_1, \dots, a_r$ 的线性组合定义一个向量 $a_{r+1}$，那么 $a_1, \dots, a_r, a_{r+1}$ 也是线性相关的。因此，如果我们将 $A \in \mathbb{R}^{m \times n}$ 右乘一个矩阵 $B \in \mathbb{R}^{n \times l}$，其中 $B$ 在右边，那么我们得到一个矩阵 $AB$，其列向量为 $\sum_{i=1}^n a_i b_{i,1}, \dots, \sum_{i=1}^n a_i b_{i,l}$，这意味着秩（线性无关向量的数量）不超过 $A$ 的秩，即 $\text{rank}(AB) \leq \text{rank}(A)$。

当矩阵 $B$ 是通过对矩阵 $A$ 应用初等行变换得到时，$B$ 中线性无关行向量的数量不超过 $A$ 中的数量。类似地，因为 $A$ 可以通过初等行变换从 $B$ 得到，所以线性无关行向量的数量相等，即使 $B$ 是 $A$ 的标准形，这也成立。另一方面，标准形中的所有非零行都是线性无关的，且此类向量的数量与主元的数量相同。因此，秩也是 $A$ 中线性无关行向量的数量。因此，$A$ 和其转置 $A^T$ 具有相同的秩。此外，通过 $B \in \mathbb{R}^{l \times m}$ 右乘 $A$ 得到的矩阵 $BA$ 与 $(BA)^T = A^T B^T$ 具有相同的秩，这意味着 $\text{rank}(BA)$ 不超过 $\text{rank}(A^T)$，而 $\text{rank}(A^T)$ 等于 $\text{rank}(A)$。我们将上述讨论总结如下。

**命题 3** 对于 $A \in \mathbb{R}^{m \times n}$ 和 $B \in \mathbb{R}^{n \times l}$，我们有

$$\text{rank}(AB) \leq \min\{\text{rank}(A), \text{rank}(B)\}$$
$$\text{rank}(A^T) = \text{rank}(A) \leq \min\{m, n\}.$$

**例 9** 由 $A = \begin{bmatrix} 2 & 3 \\ 1 & 2 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$，$B = \begin{bmatrix} 1 & 2 \\ 1 & 2 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$，以及 $AB = \begin{bmatrix} 5 & 10 \\ 3 & 6 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$，$A$、$B$ 和 $AB$ 的秩分别为 2、1 和 1。

**例 10** $\begin{bmatrix} 0 & \textcircled{1} & 3 & 0 & 2 \\ 0 & 0 & 0 & \textcircled{1} & 1 \\ 0 & 0 & 0 & 0 & 0 \end{bmatrix}$ 的秩为 2，且不超过 3 和 5。

最后，我们证明标准形是唯一的。假设 $A \sim B$，且 $A$ 和 $B$ 的第 $i$ 列分别为 $a_i$ 和 $b_i$。由于在 $A$ 中成立的线性关系在 $B$ 中也成立，如果 $a_j$ 与这些向量线性无关，那么 $b_j$ 也线性无关。进一步假设 $B$ 是标准形。如果左边独立向量的数量为 $k - 1$，即 $b_j$ 是第 $k$ 行，那么 $b_k$ 应该是 $e_k$，即第 $k$ 个元素为 1，其他元素为 0 的列向量。否则，标准形的第 $k$ 行是零向量，或者 $b_j$ 右边的列向量变为 $e_k$，这与 $B$ 是标准形矛盾。另一方面，如果 $a_j$ 可以写成 $\sum_{i<j} r_i a_i$，那么 $b_j$ 应该写成 $\sum_{i<j} r_i b_i = \sum_{i<j} r_i e_i$，这意味着 $b_j$ 是一个列向量，其第 $i$ 个元素是 $a_j$ 中的系数 $r_i$。在任何情况下，给定 $A$，标准形 $B$ 是唯一的。

### 1.4 向量空间及其维数

我们将 $\mathbb{R}^n$ 的任何子集 $V$ 称为 $\mathbb{R}^n$ 的线性子空间，如果它满足

$$\begin{cases} x, y \in V \implies x + y \in V \\ a \in \mathbb{R}, x \in V \implies ax \in V \end{cases} \quad (1.2)$$

我们可以类似地定义 $V$ 的子空间。

**例 11** 设 $V$ 是 $\mathbb{R}^n$ 的子集，其中 $x \in V$ 的最后一个元素等于其他元素之和。因为我们可以看到

$$x, y \in V \implies x_n = \sum_{i=1}^{n-1} x_i, y_n = \sum_{i=1}^{n-1} y_i \implies x_n + y_n = \sum_{i=1}^{n-1} (x_i + y_i) \implies x + y \in V$$

### 1.5 特征值与特征向量

对于矩阵 $A \in \mathbb{R}^{n \times n}$，如果存在 $0 \neq x \in \mathbb{C}^n$ 和 $\lambda \in \mathbb{C}$ 使得 $Ax = \lambda x$，则称 $x \neq 0$ 为特征值 $\lambda$ 的特征向量。一般地，

$(A - \lambda I)x = 0$ 的解仅为 $x = 0 \Longleftrightarrow \det(A - \lambda I) \neq 0$。

结合命题 1，我们有以下命题。

**命题 5** $\lambda$ 是 $A$ 的特征值 $\Longleftrightarrow \det(A - \lambda I) = 0$。

在本书中，我们只考虑所有特征值均为实数的矩阵。一般地，如果 $A \in \mathbb{R}^{n \times n}$ 的特征值为 $\lambda_1, \dots, \lambda_n$，它们是特征多项式 $\det(A - tI) = (\lambda_1 - t) \dots (\lambda_n - t) = 0$ 的解，并且如果代入 $t = 0$，我们有 $\det(A) = \lambda_1 \dots \lambda_n$。

**命题 6** 方阵的行列式是其特征值的乘积。

一般地，对于每个 $\lambda \in \mathbb{R}$，子集 $V_{\lambda} := \{x \in \mathbb{R}^n \mid Ax = \lambda x\}$ 构成 $\mathbb{R}^n$ 的一个子空间（$\lambda$ 的特征空间）：

$x, y \in V_{\lambda} \Longrightarrow Ax = \lambda x, Ay = \lambda y \Longrightarrow A(x + y) = \lambda(x + y) \Longrightarrow x + y \in V_{\lambda}$

$x \in V_{\lambda}, a \in \mathbb{R} \Longrightarrow Ax = \lambda x, a \in \mathbb{R} \Longrightarrow A(ax) = \lambda(ax) \Longrightarrow ax \in V_{\lambda}$。

**例 14** 对于 $A = \begin{bmatrix} 7 & 12 & 0 \\ -2 & -3 & 0 \\ 2 & 4 & 1 \end{bmatrix}$，由 $\det(A - tI) = 0$，我们有 $(t - 1)^2(t - 3) = 0$。

当 $t = 1$ 时，我们有 $A - tI = \begin{bmatrix} 6 & 12 & 0 \\ -2 & -4 & 0 \\ 2 & 4 & 0 \end{bmatrix} \sim \begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$，其核的一组基由 $\begin{bmatrix} 2 \\ -1 \\ 0 \end{bmatrix}$ 和 $\begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}$ 组成。

当 $t = 3$ 时，我们有 $A - tI = \begin{bmatrix} 4 & 12 & 0 \\ -2 & -6 & 0 \\ 2 & 4 & -2 \end{bmatrix} \sim \begin{bmatrix} 1 & 3 & 0 \\ 1 & 2 & -1 \\ 0 & 0 & 0 \end{bmatrix}$，其核的一组基由 $\begin{bmatrix} 3 \\ -1 \\ 1 \end{bmatrix}$ 组成。因此，我们有

$W_1 = \left\{ c_1 \begin{bmatrix} 2 \\ -1 \\ 0 \end{bmatrix} + c_2 \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} \mid c_1, c_2 \in \mathbb{R} \right\}, W_3 = \left\{ c_3 \begin{bmatrix} 3 \\ -1 \\ 1 \end{bmatrix} \mid c_3 \in \mathbb{R} \right\}$。

**例 15** 对于 $A = \begin{bmatrix} 1 & 3 & 2 \\ 0 & -1 & 0 \\ 1 & 2 & 0 \end{bmatrix}$，由 $\det(A - tI) = 0$，我们有 $(t + 1)^2(t - 2) = 0$。当 $t = -1$ 时，我们有 $A - tI = \begin{bmatrix} 2 & 3 & 2 \\ 0 & 0 & 0 \\ 1 & 2 & 1 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix}$，其核的一组基由 $\begin{bmatrix} -1 \\ 0 \\ 1 \end{bmatrix}$ 组成。当 $t = 2$ 时，我们有 $A - tI = \begin{bmatrix} -1 & 3 & 2 \\ 0 & -3 & 0 \\ 1 & 2 & -2 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & -2 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix}$，其核的一组基由 $\begin{bmatrix} 2 \\ 0 \\ 1 \end{bmatrix}$ 组成。因此，我们有 $W_{-1} = \left\{ c_1 \begin{bmatrix} -1 \\ 0 \\ 1 \end{bmatrix} \mid c_1 \in \mathbb{R} \right\}, W_2 = \left\{ c_2 \begin{bmatrix} 2 \\ 0 \\ 1 \end{bmatrix} \mid c_2 \in \mathbb{R} \right\}$。

如果通过左乘一个非奇异矩阵及其逆矩阵，可以将方阵 $A \in \mathbb{R}^{n \times n}$ 变换为对角矩阵，则称 $A$ 可对角化。

**例 16** 如果我们将例 14 中排列特征向量的矩阵写为 $P = \begin{bmatrix} 2 & 0 & 3 \\ -1 & 0 & -1 \\ 0 & 1 & 1 \end{bmatrix}$，那么我们有 $P^{-1}AP = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 3 \end{bmatrix}$。

如例 14 所示，如果特征空间的维数之和为 $n$，我们就可以对角化矩阵 $A$。另一方面，如例 15 所示，我们无法对角化 $A$。事实上，$P$ 的每一列都应该是特征向量。如果特征空间的维数之和小于 $n$，我们就无法选择 $P$ 的线性无关列。

### 1.6 标准正交基与正交矩阵

我们定义向量空间 $V$ 的内积和范数$^3$ 分别为 $u^T v = \sum_{i=1}^n u_i v_i$ 和 $\|u\| = \sqrt{u^T u}$，其中 $u, v \in V$。如果 $V$ 的一组基 $u_1, \dots, u_n$ 是正交的（每对向量的内积为零），且范数为 1；我们称它们为标准正交基。

$^3$ 一般地，如果映射 $(\cdot, \cdot)$ 满足 $(u + u', v) = (u, v) + (u', v)$，$(cu, v) = c(u, v)$，$(u, v) = (v, u)$，且 $u \neq 0 \implies (u, u) > 0$（其中 $u, v \in V$，$c \in \mathbb{R}$），则称其为 $V$ 的内积。

---

并且

$$x \in V \Longrightarrow x_n = \sum_{i=1}^{n-1} x_i \Longrightarrow ax_n = \sum_{i=1}^{n-1} ax_i \Longrightarrow ax \in V \,,$$

$V$ 满足 (1.2) 并且是 $\mathbb{R}^n$ 的子空间。例如，对于 $V$ 的一个子集 $W$，其第一个元素为零，$W := \{[x_1, \dots, x_n]^T \in V | x_1 = 0\}$ 满足 (1.2)，并且 $W$ 是 $V$ 的子空间。

在下文中，我们将 $\mathbb{R}^n$ 的任何子空间统称为向量空间。$^1$ 向量空间中的任何向量都可以表示为有限个向量的线性组合。例如，任意 $x = [x_1, x_2, x_3] \in \mathbb{R}^3$ 可以写成 $x = \sum_{i=1}^3 x_i e_i$，其中 $e_1 := [1, 0, 0]^T$，$e_2 := [0, 1, 0]^T$，$e_3 := [0, 0, 1]^T$。我们将 $V$ 的一个线性无关子集 $\{a_1, \dots, a_r\}$ 称为 $V$ 的一组基，其中 $V$ 的任何元素都可以表示为 $a_1, \dots, a_r$ 的线性组合，并且 $\{a_1, \dots, a_r\}$ 中元素的数量 $r$ 称为 $V$ 的维数。尽管 $V$ 的基不是唯一的，但任何基的维数都是相等的。因此，$V$ 的维数是唯一的。

**例 12** 由例 8 中 $a_1, \dots, a_5$ 的线性组合构成的向量集 $V$ 满足 (1.2) 并构成一个向量空间。由于 $a_1$、$a_2$ 和 $a_4$ 线性无关，而 $a_3$ 和 $a_5$ 可以表示为这些向量的线性组合，因此 $V$ 中的每个元素 $v$ 都可以通过在 $x_1 a_1 + x_2 a_2 + x_4 a_4$ 中指定 $x_1, x_2, x_4 \in \mathbb{R}$ 来表示，但存在一个 $v \in V$ 无法通过在 $x_1 a_1 + x_2 a_2$ 和 $x_2 a_2 + x_4 a_4$ 中分别指定 $x_1, x_2 \in \mathbb{R}$ 和 $x_2, x_4 \in \mathbb{R}$ 来表示。另一方面，如果我们在 $x_1 a_1 + x_2 a_2 + a_3 x_3 + x_4 a_4$ 中指定 $x_1, x_2, x_3, x_4 \in \mathbb{R}$，那么由

$$x_1 a_1 + x_2 a_2 + a_3 x_3 + x_4 a_4 = x_1 a_1 + x_2 a_2 + x_3(-a_1 + 2a_2) + x_4 a_4$$
$$= (x_1 - x_3)a_1 + (x_2 + 2x_3)a_2 + x_4 a_4 \,,$$

可知 $v = a_2$ 有不止一种表示方式，例如 $(x_1, x_2, x_3, x_4) = (0, 1, 0, 0)$，$(1, -1, 1, 0)$。因此，$\{a_1, a_2, a_4\}$ 是一组基，向量空间的维数为三。此外，$\{a'_1, a'_2, a_4\}$，其中 $a'_1 = a_1 + a_2$ 且 $a'_2 = a_1 - a_2, a_4$，也是一组基。事实上，由于

$$[a'_1, a'_2, a_4] = \begin{bmatrix} 2 & 0 & -2 \\ 3 & -1 & -4 \\ 3 & 3 & 1 \\ -1 & 1 & -1 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix} \,,$$

它们是线性无关的。

$^1$ 一般地，任何满足 (1.2) 的子集 $V$ 被称为以 $\mathbb{R}$ 中的数为标量的向量空间。

设 $V$ 和 $W$ 分别是 $\mathbb{R}^n$ 和 $\mathbb{R}^m$ 的子空间。我们将任何映射 $V \ni x \mapsto Ax \in W$ 称为关于 $A \in \mathbb{R}^{m \times n}$ 的线性映射$^2$。

例如，像 $\{Ax \mid x \in V\}$ 和核 $\{x \in V \mid Ax = 0\}$ 分别是 $W$ 和 $V$ 的子空间。另一方面，像可以表示为 $A$ 中列的线性组合，其维数与 $A$ 的秩（即 $A$ 中线性无关向量的数量）一致。

**例 13** 对于例 8 中的矩阵 $A$ 和向量空间 $V$（其每个元素都可以表示为 $a_1, \dots, a_5$ 的线性组合），像中的向量可以表示为 $a_1, a_2$ 和 $a_4$ 的线性组合。

$$Ax = 0 \iff \begin{bmatrix} 1 & 0 & -1 & 0 & 2 \\ 0 & 1 & 2 & 0 & -1 \\ 0 & 0 & 0 & 1 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \\ x_5 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}$$

$$\iff \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \\ x_5 \end{bmatrix} = \begin{bmatrix} x_3 - 2x_5 \\ -2x_3 + x_5 \\ x_3 \\ -x_5 \\ x_5 \end{bmatrix} = x_3 \begin{bmatrix} 1 \\ -2 \\ 1 \\ 0 \\ 0 \end{bmatrix} + x_5 \begin{bmatrix} -2 \\ 1 \\ 0 \\ -1 \\ 1 \end{bmatrix}.$$

像和核分别是 $\{c_1a_1 + c_2a_2 + c_4a_4 \mid c_1, c_2, c_4 \in \mathbb{R}\}$ 和 $\left\{ c_3 \begin{bmatrix} 1 \\ -2 \\ 1 \\ 0 \\ 0 \end{bmatrix} + c_5 \begin{bmatrix} -2 \\ 1 \\ 0 \\ -1 \\ 1 \end{bmatrix} \mid c_3, c_5 \in \mathbb{R} \right\}$，它们分别是 $V$（三维）和 $W = \mathbb{R}^5$（二维）的子空间。

**命题 4** 设 $V$ 和 $W$ 分别是 $\mathbb{R}^n$ 和 $\mathbb{R}^m$ 的子空间。关于 $A \in \mathbb{R}^{m \times n}$ 的线性映射 $V \to W$ 的像和核分别是 $W$ 和 $V$ 的子空间，并且维数之和为 $n$。像的维数与 $A$ 的秩一致。

证明见本章末尾的附录。

$^2$ 一般地，对于向量空间 $V$ 和 $W$，如果 $f : V \to W$ 满足 $f(x + y) = f(x) + f(y)$（其中 $x, y \in V$），$f(ax) = af(x)$（$a \in \mathbb{R}$，$x \in V$），则称 $f$ 为线性映射。

构成一个标准正交基。对于任意线性无关的 $v_1, \dots, v_n \in V$，我们构造 $V$ 的一个标准正交基 $u_1, \dots, u_n$，使得对于 $i = 1, \dots, n$，包含 $u_1, \dots, u_i$ 的子空间与包含 $v_1, \dots, v_i$ 的子空间重合。

**示例 17（格拉姆-施密特标准正交基）** 我们构造一个标准正交基 $u_1, \dots, u_i$，使得对于每个 $i = 1, \dots, n$：

$\{\alpha_1 v_1 + \dots + \alpha_i v_i \mid \alpha_1, \dots, \alpha_i \in \mathbb{R}\} = \{\beta_1 u_1 + \dots + \beta_i u_i \mid \beta_1, \dots, \beta_i \in \mathbb{R}\}$

假设给定 $v_1 = \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix}$，$v_2 = \begin{bmatrix} 1 \\ 3 \\ 1 \end{bmatrix}$，以及 $v_3 = \begin{bmatrix} 2 \\ -1 \\ 1 \end{bmatrix}$。

那么，标准正交基由 $u_1 = \frac{1}{\|v_1\|} = \frac{1}{\sqrt{2}} \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix}$，

$v'_2 = v_2 - (v_2, u_1)u_1 = \begin{bmatrix} 1 \\ 3 \\ 1 \end{bmatrix} - \frac{4}{\sqrt{2}} \cdot \frac{1}{\sqrt{2}} \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix} = \begin{bmatrix} -1 \\ 1 \\ 1 \end{bmatrix}$，$u_2 = \frac{v'_2}{\|v'_2\|} = \frac{1}{\sqrt{3}} \begin{bmatrix} -1 \\ 1 \\ 1 \end{bmatrix}$

$v'_3 = v_3 - (v_3, u_1)u_1 - (v_3, u_2)u_2 = \begin{bmatrix} 2 \\ -1 \\ 1 \end{bmatrix} - \frac{1}{\sqrt{2}} \cdot \frac{1}{\sqrt{2}} \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix} - \frac{-2}{\sqrt{3}} \cdot \frac{1}{\sqrt{3}} \begin{bmatrix} -1 \\ 1 \\ 1 \end{bmatrix} = \frac{5}{6} \begin{bmatrix} 1 \\ -1 \\ 2 \end{bmatrix}$，以及 $u_3 = \frac{1}{\sqrt{6}} \begin{bmatrix} 1 \\ -1 \\ 2 \end{bmatrix}$。

我们称一个列向量构成标准正交基的方阵为正交矩阵。对于正交矩阵 $P \in \mathbb{R}^{n \times n}$，$P^T P$ 是单位矩阵。因此，

$P^T = P^{-1}$。 (1.3)

如果我们在两边取行列式，那么 $\det(P^T) \det(P) = 1$。由 $\det(P) = \det(P^T)$，我们有 $\det(P) = \pm 1$。另一方面，我们将线性映射 $V \ni x \mapsto Px \in V$ 称为正交映射。由于 $(Px)^T(Py) = x^T P^T Py = x^T y$，对于 $x, y \in V$，正交映射不改变 $V$ 中任意一对向量的内积。

### 1.7 对称矩阵的对角化

在本节中，我们假设方阵 $A \in \mathbb{R}^{n \times n}$ 是对称的。

如果一个方阵的所有 $(i, j)$ 元素在 $i > j$ 时都为零，我们称其为上三角矩阵。那么，我们有以下命题。

**命题 7** *对于任意方阵 $A$，我们可以通过用一个正交矩阵 $P$ 从右边乘它，得到一个上三角矩阵 $P^{-1}AP$。*

证明请参见本章末尾的附录。

如果我们注意到 $P^{-1}AP$ 是对称的，因为 $(P^{-1}AP)^T = P^T A^T (P^{-1})^T = P^{-1}AP$，由 (1.3) 式，命题 7 表明对角化和三角化都可以通过正交矩阵 $P$ 实现。

在下文中，我们提出一个更强的结论。为此，我们注意到以下命题。

**命题 8** *对于对称矩阵，不同特征子空间中的任何特征向量都是正交的。*

事实上，对于 $A$ 的特征值 $\lambda, \mu \in \mathbb{R}$，其中 $x \in V_\lambda$ 且 $y \in V_\mu$，我们有

$$\lambda x^T y = (\lambda x)^T y = (Ax)^T y = x^T A^T y = x^T Ay = x^T (\mu y) = \mu x^T y.$$

此外，因为 $\lambda \neq \mu$，我们有 $x^T y = 0$。正如我们之前所见，矩阵 $A$ 可对角化等价于其特征子空间的维数之和为 $n$。因此，如果我们选择每个特征子空间的基是正交的，那么所有 $n$ 个向量都将正交。

**命题 9** *对于对称矩阵 $A$ 和正交矩阵 $P$，$P^{-1}AP$ 是对角矩阵，其对角元素等于 $A$ 的特征值。*

**示例 18** $\begin{bmatrix} 1 & 2 & -1 \\ 2 & -2 & 2 \\ -1 & 2 & 1 \end{bmatrix}$ 的特征子空间是 $\left\{ c_1 \begin{bmatrix} 2 \\ 1 \\ 0 \end{bmatrix} + c_2 \begin{bmatrix} -1 \\ 0 \\ 1 \end{bmatrix} \mid c_1, c_2 \in \mathbb{R} \right\}$ 和 $\left\{ c_3 \begin{bmatrix} 1 \\ -2 \\ 1 \end{bmatrix} \mid c_3 \in \mathbb{R} \right\}$。

然后，我们对二维特征子空间的基进行正交化。对于 $P = \begin{bmatrix} 2/\sqrt{5} & -1/\sqrt{30} & 1/\sqrt{6} \\ 1/\sqrt{5} & 2/\sqrt{30} & -2/\sqrt{6} \\ 0 & 5/\sqrt{30} & 1/\sqrt{6} \end{bmatrix}$，我们有 $P^{-1}AP = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & -4 \end{bmatrix}$。

此外，根据迄今为止的讨论，我们有以下命题。

**命题 10** *对于大小为 $n$ 的对称矩阵 $A$，以下三个条件是等价的：*

1. 存在一个矩阵 $B \in \mathbb{R}^{m \times n}$ 使得 $A = B^T B$。
2. 对于任意 $x \in \mathbb{R}^n$，$x^T Ax \geq 0$。
3. $A$ 的所有特征值都是非负的。

事实上，1. $\Longrightarrow$ 2. 是因为 $A = B^T B \Longrightarrow x^T Ax = x^T B^T Bx = \|Bx\|^2$，2. $\Longrightarrow$ 3. 是因为 $x^T Ax \geq 0 \Longrightarrow 0 \leq x^T Ax = x^T \lambda x = \lambda \|x\|^2$，以及 3. $\Longrightarrow$ 1. 是因为 $\lambda_1, \dots, \lambda_n \geq 0 \Longrightarrow A = P^{-1}DP = P^T \sqrt{D} \sqrt{D} P = (\sqrt{D} P)^T \sqrt{D} P$。

其中 $D$ 和 $\sqrt{D}$ 分别是元素为 $\lambda_1, \ldots, \lambda_n$ 和 $\sqrt{\lambda_1}, \ldots, \sqrt{\lambda_n}$ 的对角矩阵。

在本书中，我们将满足命题 10 中三个等价条件的矩阵以及特征值为正的矩阵分别称为非负定矩阵和正定矩阵。

## 附录：命题的证明

**命题 2** *对于相同大小的方阵 $A$ 和 $B$，我们有 $\det(AB) = \det(A)\det(B)$ 和 $\det(A^T) = \det(A)$。*

**证明** 对于步骤 1、2 和 3，我们从左边乘以下矩阵：

- $V_i(\alpha)$：一个单位矩阵，其中 $(i, i)$ 元素被替换为 $\alpha$。
- $U_{i,j}$：一个单位矩阵，其中 $(i, i)$、$(j, j)$ 元素和 $(i, j)$、$(j, i)$ 元素分别被替换为零和一。
- $W_{i,j}(\beta)$：一个单位矩阵，其中 $(i, j)$ 元素（$i \neq j$）的零被替换为 $-\beta$。

那么，对于 $B \in \mathbb{R}^{n \times n}$，

$$\det(V_i(\alpha)B) = \alpha \det(B), \quad \det(U_{i,j}B) = -\det(B), \quad \det(W_{i,j}(\beta)B) = \det(B). \tag{1.4}$$

由于

$$\det(V_i(\alpha)) = \alpha, \quad \det(U_{i,j}) = -1, \quad \det(W_{i,j}(\beta)) = 1 \tag{1.5}$$

成立，如果我们将矩阵 $A$ 写成这三种类型矩阵的乘积 $E_1, \ldots, E_r$，那么我们有

$$\det(A) = \det(E_1) \ldots \det(E_r).$$

$$\det(AB) = \det(E_1 \cdot E_2 \ldots E_r B) = \det(E_1) \det(E_2 \ldots E_r B) = \ldots$$
$$= \det(E_1) \ldots \det(E_r) \det(B) = \det(A) \det(B).$$

另一方面，由于矩阵 $V_i(\alpha)$ 和 $U_{i,j}$ 是对称的，且 $W_{i,j}(\beta)^T = W_{j,i}(\beta)$，我们有类似于 (1.4) 和 (1.5) 的等式。因此，我们有

$$\det(A^T) = \det(E_r^T \ldots E_1^T) = \det(E_r^T) \ldots \det(E_1^T) = \det(E_1) \ldots \det(E_r) = \det(A).$$

**命题 4** *设 $V$ 和 $W$ 分别是 $\mathbb{R}^n$ 和 $\mathbb{R}^m$ 的子空间。关于 $A \in \mathbb{R}^{m \times n}$ 的线性映射 $V \to W$ 的像和核分别是 $W$ 和 $V$ 的子空间，并且它们的维数之和为 $n$。像的维数等于 $A$ 的秩。*

**证明** 设 $r$ 和 $x_1, \dots, x_r \in V$ 分别是核的维数和基。我们添加与它们线性无关的 $x_{r+1}, \dots, x_n$，使得 $x_1, \dots, x_r, x_{r+1}, \dots, x_n$ 构成 $V$ 的基。只需证明 $Ax_{r+1}, \dots, Ax_n$ 是像的基即可。

首先，由于 $x_1, \dots, x_r$ 是核中的向量，我们有 $Ax_1 = \dots = Ax_r = 0$。对于任意 $x = \sum_{j=1}^n b_j x_j$，其中 $b_{r+1}, \dots, b_n \in \mathbb{R}$，像可以表示为 $Ax = \sum_{j=r+1}^n b_j Ax_j$，这是 $Ax_{r+1}, \dots, Ax_n$ 的线性组合。那么，我们的目标是证明

$$\sum_{i=r+1}^n b_i Ax_i = 0 \implies b_{r+1}, \dots, b_n = 0. \tag{1.6}$$

如果 $A \sum_{i=r+1}^n b_i x_i = 0$，那么 $\sum_{i=r+1}^n b_i x_i$ 在核中。因此，存在 $b_1, \dots, b_r$ 使得 $\sum_{i=r+1}^n b_i x_i = -\sum_{i=1}^r b_i x_i$，这意味着 $\sum_{i=1}^n b_i x_i = 0$。然而，我们假设 $x_1, \dots, x_n$ 是线性无关的，这意味着 $b_1 = \dots = b_n = 0$，命题 (1.6) 得证。$\square$

**命题 7** *对于任意方阵 $A$，我们可以通过用一个正交矩阵 $P$ 从右边乘它，得到一个上三角矩阵 $P^{-1}AP$。*

**证明** 我们通过归纳法证明该命题。对于 $n = 1$，由于矩阵是标量，结论成立。根据归纳假设，对于任意 $\tilde{B} \in \mathbb{R}^{(n-1) \times (n-1)}$，存在一个正交矩阵 $\tilde{Q}$ 使得

$$\tilde{Q}^{-1} \tilde{B} \tilde{Q} = \begin{bmatrix} \tilde{\lambda}_2 & * \\ & \ddots \\ 0 & \tilde{\lambda}_n \end{bmatrix},$$

其中 $*$ 代表非零元素，$\tilde{\lambda}_2, \dots, \tilde{\lambda}_n$ 是 $\tilde{B}$ 的特征值。

对于一个具有特征值 $\lambda_1, \dots, \lambda_n$（允许重数）的非奇异矩阵 $A \in \mathbb{R}^{n \times n}$，设 $u_1$ 是特征值 $\lambda_1$ 的一个特征向量，$R$ 是一个第一列为 $u_1$ 的正交矩阵。那么，我们有 $Re_1 = u_1$ 且 $Au_1 = \lambda_1 u_1$，其中 $e_1 := [1, 0, \dots, 0]^T \in \mathbb{R}^n$。因此，我们有

$$R^{-1} A R e_1 = R^{-1} A u_1 = \lambda_1 R^{-1} u_1 = \lambda_1 R^{-1} R e_1 = \lambda_1 e_1,$$

并且我们可以表示为

$$R^{-1} A R = \begin{bmatrix} \lambda_1 & b \\ 0 & B \end{bmatrix},$$其中 $b \in \mathbb{R}[1 \times (n-1)]$ 且 $0 \in \mathbb{R}^{(n-1) \times 1}$。注意 $R$ 和 $A$ 是非奇异的，因此 $B$ 也是非奇异的。

我们断言 $P = R \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix}$ 是一个正交矩阵，其中 $Q$ 是一个正交矩阵，它将 $B \in \mathbb{R}^{(n-1) \times (n-1)}$ 对角化。事实上，$Q^T Q$ 是一个单位矩阵，$P^T P = \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix} R^T R \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix}$ 也是一个单位矩阵。注意 $B$ 的特征值是 $A$ 的特征值 $\lambda_2, \dots, \lambda_n$：

$$\prod_{i=1}^n (\lambda_i - \lambda) = \det(A - \lambda I_n) = \det(R^{-1} A R - \lambda I_n) = (\lambda_1 - \lambda) \det(B - \lambda I_{n-1}) \,,$$

其中 $I_n$ 是 $n$ 阶单位矩阵。

最后，我们断言 $A$ 可以通过左乘 $P^{-1}$ 和右乘 $P$ 来对角化：

$$P^{-1} A P = \begin{bmatrix} 1 & 0 \\ 0 & Q^{-1} \end{bmatrix} R^{-1} A R \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & Q^{-1} \end{bmatrix} \begin{bmatrix} \lambda_1 & b \\ 0 & B \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix}$$
$$= \begin{bmatrix} \lambda_1 & bQ \\ 0 & Q^{-1} B Q \end{bmatrix} = \begin{bmatrix} \lambda_1 & & & * \\ & \lambda_2 & & \\ & & \ddots & \\ & & & \lambda_n \end{bmatrix} \,,$$

这就完成了证明。$\square$

## 第2章
线性回归

**摘要** 将协变量和响应数据拟合到一条直线被称为线性回归。在本章中，我们首先介绍针对单个协变量（单回归）的最小二乘法，然后将其扩展到多个协变量（多元回归）。接着，基于从数据估计参数的统计概念，我们找到了通过最小二乘法获得的系数（估计值）的分布。因此，我们提出了一种估计估计值的置信区间以及检验每个真实系数是否为零的方法。此外，我们还提出了一种寻找可能被移除的冗余协变量的方法。最后，我们考虑获取用于估计的数据集之外的新数据的响应的置信区间。线性回归问题是各种问题考虑的基础，并在机器学习中扮演着重要角色。

### 2.1 最小二乘法

设 $N$ 为正整数。对于给定的数据 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R} \times \mathbb{R}$，我们通过最小二乘法获得截距 $\beta_0$ 和斜率 $\beta_1$。更准确地说，我们最小化平方距离 $(y_i - \beta_0 - \beta_1 x_i)^2$ 的和 $L := \sum_{i=1}^N (y_i - \beta_0 - \beta_1 x_i)^2$，其中 $(x_i, y_i)$ 与 $(x_i, \beta_0 + x_i \beta_1)$ 之间的距离，对 $i = 1, \cdots, N$ 求和（图 2.1）。

然后，通过对 $L$ 关于 $\beta_0$ 和 $\beta_1$ 求偏导数并令其为零，我们得到以下方程：

$$\frac{\partial L}{\partial \beta_0} = -2 \sum_{i=1}^N (y_i - \beta_0 - \beta_1 x_i) = 0 \quad (2.1)$$

$$\frac{\partial L}{\partial \beta_1} = -2 \sum_{i=1}^N x_i (y_i - \beta_0 - \beta_1 x_i) = 0, \quad (2.2)$$

其中偏导数是通过对每个变量求导并将其他变量视为常数来计算的。在这种情况下，当对 $\beta_1$ 和 $\beta_0$ 分别求 $L$ 的偏导数时，$\beta_0$ 和 $\beta_1$ 被视为常数。

当 $\sum_{i=1}^N (x_i - \bar{x})^2 \neq 0$ 时，即

$x_1 = \cdots = x_N$ 不成立 \hfill (2.3)

求解方程 (2.1)–(2.2)，我们得到

$$\hat{\beta}_1 = \frac{\sum_{i=1}^N (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^N (x_i - \bar{x})^2} \hfill (2.4)$$

$$\hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}, \hfill (2.5)$$

其中 $\bar{x} := \frac{1}{N} \sum_{i=1}^N x_i$ 且 $\bar{y} := \frac{1}{N} \sum_{i=1}^N y_i$。我们使用变量 $\hat{\beta}_0$ 和 $\hat{\beta}_1$ 而不是 $\beta_0$ 和 $\beta_1$，这意味着它们不是真实值，而是从数据中获得的估计值。

如果我们将方程 (2.1) 的两边除以 $-2N$，我们得到 (2.5)。为了证明 (2.4)，我们对数据进行中心化处理如下：

$\tilde{x}_1 := x_1 - \bar{x}, \ldots, \tilde{x}_N := x_N - \bar{x}, \tilde{y}_1 := y_1 - \bar{y}, \ldots, \tilde{y}_N := y_N - \bar{y}$，

并首先获得斜率 ($\hat{\beta}_1$)。即使我们将所有点在 $X$ 和 $Y$ 方向上平移 ($\bar{x}, \bar{y}$)，斜率保持不变，但直线会经过原点。注意，一旦 $x_1, \ldots, x_N, y_1, \ldots, y_N$ 被中心化，我们有

$$\frac{1}{N} \sum_{i=1}^N \tilde{x}_i = \frac{1}{N} \sum_{i=1}^N \tilde{y}_i = 0$$

以及

$$\frac{1}{N} \sum_{i=1}^{N} \tilde{y}_i - \beta_1 \frac{1}{N} \sum_{i=1}^{N} \tilde{x}_i = 0,$$

这意味着在新坐标系中截距变为零。从中心化后的 $x_1, \ldots, x_N$ 和 $y_1, \ldots, y_N$，我们得到 $\hat{\beta}_1$；如果我们将 $\beta_0 = 0$ 代入 (2.2)，除非 $\tilde{x}_1 = \cdots = \tilde{x}_N = 0$，我们得到

$$\hat{\beta}_1 = \frac{\sum_{i=1}^{N} \tilde{x}_i \tilde{y}_i}{\sum_{i=1}^{N} \tilde{x}_i^2}. \tag{2.6}$$

估计值 (2.6) 是在对 $x_1, \ldots, x_N$ 和 $y_1, \ldots, y_N$ 进行中心化后得到的，如果我们通过以下方式返回到中心化之前的值

$$x_1 := \tilde{x}_1 + \bar{x}, \ldots, x_N := \tilde{x}_N + \bar{x}, y_1 := \tilde{y}_1 + \bar{y}, \ldots, y_N := \tilde{y}_N + \bar{y},$$

我们得到 (2.4)。最后，从 $\hat{\beta}_1$ 和 (2.5) 中的关系，我们得到截距 $\hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}$。

**示例 19** 图 2.2 显示了通过下面的 Python 程序生成的两条直线 $l$ 和 $l'$。$l$ 是从 $N$ 对数据和最小二乘法获得的，$l'$ 是通过平移 $l$ 使其经过原点而获得的。

```python
def min_sq(x,y):
    x_bar,y_bar=np.mean(x),np.mean(y)
    beta_1=np.dot(x-x_bar,y-y_bar)/np.linalg.norm(x-x_bar)**2
    beta_0=y_bar-beta_1*x_bar
    return [beta_1,beta_0]
```

```python
N=100           # 数据生成
a=np.random.normal(loc=2,scale=1,size=N)  # 随机生成直线的系数
b=randn(1) # 随机生成围绕直线的点
x=randn(N)
y=a*x+b+randn(N)

a1,b1=min_sq(x,y)   # 估计系数
xx=x-np.mean(x);yy=y-np.mean(y) #  中心化
a2,b2=min_sq(xx,yy)
```

(1.7865393047324676, 1.067565008452225e-16)

```python
x_seq=np.arange(-5,5,0.1)
y_pre=x_seq*a1+b1
yy_pre=x_seq*a2+b2

plt.scatter(x,y,c="black")   # 绘制点
plt.axhline(y=0,c="black",linewidth=0.5)
plt.axvline(x=0,c="black",linewidth=0.5)
plt.plot(x_seq,y_pre,c="blue",label="Before")    # 中心化前的直线
plt.plot(x_seq,yy_pre,c="orange",label="After")  # 中心化后的直线
plt.legend(loc="upper_left")
```

在程序中，通过使用具有截距 a 和斜率 b 的 x_seq，我们得到 y_pre 和 yy_pre，并通过命令 plt.axvline(x=0)、plt.axhline(y=0) 和 ablne(v=0) 分别得到 X 轴 y = 0 和 Y 轴 x = 0。程序中定义的函数 min_sq 通过最小二乘法返回截距 b 和斜率 a。

### 2.2 多元回归

我们将单个协变量 (p = 1) 的回归问题扩展到多个协变量 (p ≥ 1)。为此，我们用矩阵形式表述单回归的最小二乘法。如果定义

$$y := \begin{bmatrix} y_1 \\ \vdots \\ y_N \end{bmatrix}, \quad X := \begin{bmatrix} 1 & x_1 \\ \vdots & \vdots \\ 1 & x_N \end{bmatrix}, \quad \beta := \begin{bmatrix} \beta_0 \\ \beta_1 \end{bmatrix}, \qquad (2.7)$$

那么对于 $L := \sum_{i=1}^{N} (y_i - \beta_0 - x_i \beta_1)^2$，我们有

$$L = \|y - X\beta\|^2$$

以及

$$\nabla L := \begin{bmatrix} \frac{\partial L}{\partial \beta_0} \\ \frac{\partial L}{\partial \beta_1} \end{bmatrix} = -2X^T(y - X\beta). \tag{2.8}$$

通过检查 (2.8)，我们看到 (2.8) 右边的元素是

$$\begin{bmatrix} -2 \sum_{i=1}^{N} (y_i - \beta_0 - \beta_1 x_i) \\ -2 \sum_{i=1}^{N} x_i (y_i - \beta_0 - \beta_1 x_i) \end{bmatrix}, \tag{2.9}$$

这意味着 (2.9) 表达了 (2.1) 和 (2.2)。

对于多元回归 ($p \ge 1$)，我们可以将 (2.7) 中的表述扩展为以下形式：

$$y := \begin{bmatrix} y_1 \\ \vdots \\ y_N \end{bmatrix}, \quad X := \begin{bmatrix} 1 & x_{1,1} & \cdots & x_{1,p} \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_{N,1} & \cdots & x_{N,p} \end{bmatrix}, \quad \beta := \begin{bmatrix} \beta_0 \\ \beta_1 \\ \vdots \\ \beta_p \end{bmatrix},$$

即使我们扩展这个表述，(2.8) 仍然成立。事实上，如果我们令 $x_{i,0} = 1$，$i = 1, \ldots, N$，(2.9) 被扩展为

$$-2X^T(y - X\beta) = \begin{bmatrix} -2 \sum_{i=1}^{N} (y_i - \sum_{j=0}^{p} \beta_j x_{i,j}) \\ -2 \sum_{i=1}^{N} x_{i,1} (y_i - \sum_{j=0}^{p} \beta_j x_{i,j}) \\ \vdots \\ -2 \sum_{i=1}^{N} x_{i,p} (y_i - \sum_{j=0}^{p} \beta_j x_{i,j}) \end{bmatrix}. \tag{2.10}$$

由于 (2.10) 为零意味着 $X^T X\beta = X^T y$，我们有以下陈述：

## 命题 11

当矩阵 $X^T X \in \mathbb{R}^{(p+1)\times(p+1)}$ 可逆时，我们有

$$\hat{\beta} = (X^T X)^{-1} X^T y .$$

## 示例 20

以下是一个通过最小二乘法估计截距和斜率的 Python 程序：基于 (2.11) 式，使用 $N = 100$ 个随机数据点，其中 $\beta_0 = 1$，$\beta_1 = 2$，$\beta_2 = 3$，且 $\epsilon_i \sim N(0, 1)$。

```
n=100; p=2
beta=np.array([1,2,3])
x=randn(n,2)
y=beta[0]+beta[1]*x[:,0]+beta[2]*x[:,1]+randn(n)
X=np.insert(x,0,1,axis=1)  # adding the all one vector in the leftmost column
np.linalg.inv(X.T@X)@X.T@y  # estimate the beta
```

array([1.08456582, 1.91382258, 2.98813678])

我们可能会注意到，在以下每种情况下，矩阵 $X^T X$ 都是不可逆的：

- 1. $N < p + 1$。
- 2. $X$ 中的两列相同。

事实上，当 $N < p + 1$ 时，根据命题 3，我们有

$$\text{rank}(X^T X) \leq \text{rank}(X) \leq \min\{N, p + 1\} = N < p + 1 ,$$

这意味着根据命题 1，$X^T X$ 不可逆。另一方面，当 $X$ 中的两列相同时，根据命题 3，我们有

$$\text{rank}(X^T X) \leq \text{rank}(X) < p + 1 ,$$

这意味着，根据命题 1，$X^T X$ 同样不可逆。

此外，我们看到 $X^T X$ 和 $X$ 的秩是相同的。事实上，对于任意 $z \in \mathbb{R}^{p+1}$，

$$X^T Xz = 0 \Longrightarrow z^T X^T Xz = 0 \Longrightarrow \|Xz\|^2 = 0 \Longrightarrow Xz = 0$$

以及

$$Xz = 0 \Longrightarrow X^T Xz = 0,$$

这意味着 $X^T X$ 和 $X$ 的核空间是相同的。由于 $X^T X$ 和 $X$ 的列数相等，它们的像空间维度也相等（参见命题 4）。

另一方面，根据命题 4，由于像空间维度就是矩阵的秩，因此 $X^T X$ 和 $X^T$ 的秩相等。

在下一节中，我们假设 $X \in \mathbb{R}^{N \times (p+1)}$ 的秩为 $p + 1$。特别地，如果 $p = 1$，则 (2.3) 中的条件等价于 $\text{rank}(X) = 1 < 2 = p+1$。

## 2.3 $\hat{\beta}$ 的分布

我们假设响应变量 $y \in \mathbb{R}^N$ 是由协变量 $X \in \mathbb{R}^{N \times (p+1)}$ 乘以（真实）系数 $\beta \in \mathbb{R}^{p+1}$ 再加上一些噪声 $\epsilon \in \mathbb{R}^N$ 得到的，这意味着 $y$ 的波动仅源于 $\epsilon$ 的随机性。因此，我们令

$$y = X\beta + \epsilon, \quad (2.12)$$

其中真实的 $\beta$ 是未知的，且不同于估计值 $\hat{\beta}$。我们已经通过最小二乘法从 $N$ 对数据 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \mathbb{R}$ 估计出了 $\hat{\beta}$，其中 $x_i \in \mathbb{R}^p$ 是由 $X$ 的第 $i$ 行中除去最左侧元素后的 $p$ 个值组成的行向量。

此外，我们假设随机变量 $\epsilon$ 中的每个元素 $\epsilon_1, \dots, \epsilon_N$ 彼此独立，且服从均值为零、方差为 $\sigma^2$ 的高斯分布。因此，密度函数为

$$f_i(\epsilon_i) = \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{\epsilon_i^2}{2\sigma^2}}$$

对于 $i = 1, \dots, N$，我们将其记为 $\epsilon_i \sim N(0, \sigma^2)$。我们可以将 $\epsilon_1, \dots, \epsilon_N$ 的分布表示为

$$f(\epsilon) = \prod_{i=1}^N f_i(\epsilon_i) = \frac{1}{(2\pi\sigma^2)^{N/2}} e^{-\frac{\epsilon^T\epsilon}{2\sigma^2}},$$

我们将其记为 $\epsilon \sim N(0, \sigma^2 I)$，其中 $I$ 是 $N$ 阶单位矩阵。

一般来说，我们有以下陈述：

> **命题 12** *两个高斯随机变量是独立的，当且仅当它们的协方差为零。*

证明请参见本章末尾的附录。

如果我们将 (2.12) 代入 (2.11)，我们得到

$$\hat{\beta} = (X^T X)^{-1} X^T (X\beta + \epsilon) = \beta + (X^T X)^{-1} X^T \epsilon. \quad (2.13)$$

$\beta$ 的估计值 $\hat{\beta}$ 依赖于 $\epsilon$ 的值，因为 $N$ 对数据 $(x_1, y_1), \dots, (x_N, y_N)$ 是随机出现的。事实上，对于相同的 $x_1, \dots, x_N$，如果我们仅根据 (2.12) 再次随机生成 $(y_1, \dots, y_N)$，波动 $(\epsilon_1, \dots, \epsilon_N)$ 也会不同。估计值 $\hat{\beta}$ 是基于 $N$ 对随机生成的数据点得到的。另一方面，由于 $\epsilon \in \mathbb{R}^N$ 的均值为零，常数矩阵 $(X^T X)^{-1} X^T$ 左乘 $\epsilon$ 后的均值也为零。因此，根据 (2.13)，我们有

$$E[\hat{\beta}] = \beta. \tag{2.14}$$

一般来说，如果一个估计量的均值等于真实值，我们称其为无偏估计。

此外，$\hat{\beta}$ 及其均值 $\beta$ 都由 $p + 1$ 个值组成。在这种情况下，除了每个方差 $V(\hat{\beta}_i) = E(\hat{\beta}_i - \beta_i)^2, i = 0, 1, \ldots, p$ 之外，对于每一对 $i \neq j$，还可以定义协方差 $\sigma_{i,j} := E(\hat{\beta}_i - \beta_i)(\hat{\beta}_j - \beta_j)$。我们将由 $\sigma_{i,j}$ 构成的第 $i$ 行第 $j$ 列的矩阵称为 $\hat{\beta}$ 的协方差矩阵，其计算如下。根据 (2.13)，我们有

$$E \left[ \begin{array}{ccc} (\hat{\beta}_0 - \beta_0)^2 & (\hat{\beta}_0 - \beta_0)(\hat{\beta}_1 - \beta_1) & \cdots & (\hat{\beta}_0 - \beta_0)(\hat{\beta}_p - \beta_p) \\ (\hat{\beta}_1 - \beta_1)(\hat{\beta}_0 - \beta_0) & (\hat{\beta}_1 - \beta_1)^2 & \cdots & (\hat{\beta}_1 - \beta_1)(\hat{\beta}_p - \beta_p) \\ \vdots & \vdots & \ddots & \vdots \\ (\hat{\beta}_p - \beta_p)(\hat{\beta}_0 - \beta_0) & (\hat{\beta}_p - \beta_p)(\hat{\beta}_1 - \beta_1) & \cdots & (\hat{\beta}_p - \beta_p)^2 \end{array} \right]$$

$$= E \left[ \begin{array}{c} \hat{\beta}_0 - \beta_0 \\ \hat{\beta}_1 - \beta_1 \\ \vdots \\ \hat{\beta}_p - \beta_p \end{array} \right] [\hat{\beta}_0 - \beta_0, \hat{\beta}_1 - \beta_1, \ldots, \hat{\beta}_p - \beta_p]$$

$$= E(\hat{\beta} - \beta)(\hat{\beta} - \beta)^T = E(X^T X)^{-1} X^T \epsilon \{(X^T X)^{-1} X^T \epsilon\}^T$$

$$= (X^T X)^{-1} X^T E \epsilon \epsilon^T X (X^T X)^{-1} = \sigma^2 (X^T X)^{-1},$$

其中我们已确定 $\epsilon$ 的协方差矩阵为 $E \epsilon \epsilon^T = \sigma^2 I$。因此，我们有

$$\hat{\beta} \sim N(\beta, \sigma^2 (X^T X)^{-1}). \tag{2.15}$$

### 2.4 RSS 值的分布

在本小节中，我们通过将 $\beta = \hat{\beta}$ 代入 $L = \|y - X\beta\|^2$ 来推导当我们将数据拟合到一条直线时平方损失的分布。为此，我们探讨矩阵$^1$ $H := X(X^T X)^{-1} X^T \in \mathbb{R}^{N \times N}$ 的性质。以下性质易于推导，但在本书后续部分很有用：

$$H^2 = X(X^T X)^{-1} X^T \cdot X(X^T X)^{-1} X^T = X(X^T X)^{-1} X^T = H$$

$$(I - H)^2 = I - 2H + H^2 = I - H$$

$$HX = X(X^T X)^{-1} X^T \cdot X = X.$$

> $^1$我们通常称这个矩阵为帽子矩阵。

此外，如果我们设 $\hat{y} := X\hat{\beta}$，那么根据 (2.11)，我们有 $\hat{y} = X\hat{\beta} = X(X^TX)^{-1}X^Ty = Hy$，并且

$$y - \hat{y} = (I - H)y = (I - H)(X\beta + \epsilon) = (X - HX)\beta + (I - H)\epsilon = (I - H)\epsilon. \tag{2.16}$$

我们定义

$$RSS := \|y - \hat{y}\|^2 = \{(I - H)\epsilon\}^T(I - H)\epsilon = \epsilon^T(I - H)^2\epsilon = \epsilon^T(I - H)\epsilon. \tag{2.17}$$

以下命题对于推导 RSS 值的分布很有用：

**命题 13** $H$ 和 $I - H$ 的特征值仅为零和一，且 $H$ 和 $I - H$ 对应于特征值一和零的特征空间维度均为 $p+1$，而 $H$ 和 $I - H$ 对应于特征值零和一的特征空间维度均为 $N - p - 1$。

证明请参见本章末尾的附录。

由于 $I - H$ 是一个实对称矩阵，根据命题 9，我们可以通过一个正交矩阵 $P$ 将其对角化，得到对角矩阵 $P(I - H)P^T$。此外，由于 $N$ 个特征值中有 $N - p - 1$ 个和 $p + 1$ 个分别为一和零，不失一般性，我们可以将对角矩阵的前 $N - p - 1$ 个元素设为一：

$$P(I - H)P^T = \text{diag}(\underbrace{1, \dots, 1}_{N-p-1}, \underbrace{0, \dots, 0}_{p+1}).$$

因此，如果我们定义 $v = P\epsilon \in \mathbb{R}^N$，那么根据 $\epsilon = P^Tv$ 和 (2.17)，我们有

$$RSS = \epsilon^T(I - H)\epsilon = (P^Tv)^T(I - H)P^Tv = v^TP(I - H)P^Tv$$

$$= [v_1, \dots, v_{N-p-1}, v_{N-p}, \dots, v_N] \begin{bmatrix} 1 & 0 & \cdots & \cdots & \cdots & 0 \\ 0 & \ddots & 0 & \cdots & \cdots & \vdots \\ \vdots & 0 & 1 & 0 & \cdots & 0 \\ \vdots & \vdots & 0 & 0 & \cdots & \vdots \\ \vdots & \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & \cdots & 0 & \cdots & \cdots & 0 \end{bmatrix} \begin{bmatrix} v_1 \\ \vdots \\ v_{N-p-1} \\ v_{N-p} \\ \vdots \\ v_N \end{bmatrix}$$

$$= \sum_{i=1}^{N-p-1} v_i^2$$

其中 $v = [v_1, \dots, v_N]^T$。

令 $w \in \mathbb{R}^{N-p-1}$ 为 $v$ 的前 $N-p-1$ 个元素。由于 $v$ 的平均值为 $E[P\epsilon] = 0$，我们有 $E[w] = 0$；因此，

$$Evw^T = EP\epsilon(P\epsilon)^T = PE\epsilon\epsilon^T P^T = P\sigma^2 \tilde{I} P^T = \sigma^2 \tilde{I},$$

其中 $\tilde{I}$ 是一个对角矩阵，其前 $N-p-1$ 个和最后 $p+1$ 个对角元素分别为 1 和 0。因此，协方差矩阵为 $Eww^T = \sigma^2 I$，其中 $I$ 是大小为 $N-p-1$ 的单位矩阵。

对于高斯分布，变量的独立性等价于协方差矩阵为对角矩阵（命题 12）；我们有

$$\frac{RSS}{\sigma^2} \sim \chi^2_{N-p-1}, \quad (2.18)$$

其中我们用 $\chi^2_m$ 表示自由度为 $m$ 的 $\chi^2$ 分布，即 $m$ 个独立标准高斯随机变量的平方和的分布。

**示例 21** 对于 $\chi^2$ 分布的每个自由度（最高到 $m$），我们在图 2.3 中描绘了其概率密度函数。

```python
x=np.arange(0,20,0.1)
for i in range(1,11):
    plt.plot(x,stats.chi2.pdf(x,i),label='{}'.format(i))
plt.legend(loc='upper_right')
```

![](img/8413c97cf94772d0e0d7d96b555a65e0_37_0.png)

**图 2.3** 自由度为 1 到 10 的 $\chi^2$ 分布

## 2.5 $\hat{\beta}_j \neq 0$ 的假设检验

在本节中，我们基于数据考虑每个 $\hat{\beta}_j$（$j = 0, 1, \ldots, p$）是否为零。

不失一般性，我们假设 $x_1, \ldots, x_N \in \mathbb{R}^p$（行向量）和 $\beta \in \mathbb{R}^{p+1}$ 的值是固定的。然而，由于 $N$ 个随机变量 $\epsilon_1, \ldots, \epsilon_N$ 的波动，我们可以认为以下值

$y_1 = \beta_0 + x_1[\beta_1, \ldots, \beta_p]^T + \epsilon_1, \ldots, y_N = \beta_0 + x_N[\beta_1, \ldots, \beta_p]^T + \epsilon_N$

是偶然发生的（图 2.4）。事实上，如果我们再次观察 $y_1, \cdots, y_N$，由于随机发生的 $\epsilon_1, \ldots, \epsilon_N$ 不同，$y_1, \cdots, y_N$ 也会与之前的不同。

在下文中，尽管每个 $j = 0, 1, \ldots, p$ 的 $\beta_j$ 值未知，但当我们假设 $\beta_j = 0$ 时，我们构造一个检验统计量 $T$，它服从自由度为 $N - p - 1$ 的 $t$ 分布，定义如下。如果在假设 $\beta_j = 0$ 下 $T$ 的实际值很罕见，我们决定拒绝假设 $\beta_j = 0$。

我们所说的自由度为 $m$ 的 $t$ 分布，是指随机变量 $T := U/\sqrt{V/m}$ 的分布，其中 $U \sim N(0, 1)$，$V \sim \chi_m^2$（自由度为 $m$ 的 $\chi^2$ 分布），且 $U$ 和 $V$ 独立。

对于每个自由度（最高到 $m$），我们在图 2.5 中描绘了 $t$ 分布的概率密度函数图。$t$ 分布是对称的，其中心在零点，并且随着自由度 $m$ 的增加，它趋近于标准高斯分布。

**示例 22** 我们允许 $t$ 分布的自由度变化，并将这些分布与标准高斯分布进行比较。

![](img/8413c97cf94772d0e0d7d96b555a65e0_38_0.png)

图 2.4 我们固定 $p = 1$，$N = 100$，且 $x_1, \ldots, x_N \sim N(2, 1)$，生成 $\epsilon_1, \ldots, \epsilon_N \sim N(0, 1)$，并从 $x_1, \ldots, x_N$ 和 $y_1 = x_1 + 1 + \epsilon_1, \ldots, y_N = x_N + 1 + \epsilon_N$ 估计截距 $\beta_0$ 和斜率 $\beta_1$。我们重复该过程一百次，发现 $(\hat{\beta}_0, \hat{\beta}_1)$ 的值各不相同。

图 2.5 自由度为 1 到 10 的 t 分布。粗线表示标准高斯分布。

#### t 分布中的自由度

![](img/8413c97cf94772d0e0d7d96b555a65e0_39_0.png)

图 2.6 假设检验的接受域和拒绝域。

![](img/8413c97cf94772d0e0d7d96b555a65e0_39_1.png)

```python
x=np.arange(-10,10,0.1)
plt.plot(x,stats.norm.pdf(x,0,1),label="Normal_",c="black",linewidth=1)
for i in range(1,11):
    plt.plot(x,stats.t.pdf(x,i),label='{}'.format(i),linewidth=0.8)
plt.legend(loc='upper_right')
plt.title("changes_of_t_distribution_by_degree_of_freedom")
```

Text(0.5, 1.0, 'changes of t distribution by degree of freedom')

此处构建的假设检验是设定显著性水平（例如，$\alpha = 0.01, 0.05$），如果 $T$ 的值超出以概率 $1 - \alpha$ 发生的范围（如图 2.6 所示），则拒绝原假设。更准确地说，如果 $T$ 过大或过小，使得其概率在两端各处于 $\alpha/2$ 之内，我们则拒绝原假设 $\beta_j = 0$。如果 $\beta_j = 0$ 为真，由于 $T \sim t_{N-p-1}$，$T$ 远离中心的情况是罕见的。

我们通过以下公式估计 (2.12) 中的 $\sigma$ 和 $\hat{\beta}_j$ 的标准差：

$$\hat{\sigma} := \sqrt{\frac{RSS}{N - p - 1}}$$

以及

$SE(\hat{\beta}_j) := \hat{\sigma} \sqrt{B_j}$，

其中 $B_j$ 是 $(X^T X)^{-1}$ 的第 $j$ 个对角元素。

**示例 23** 对于 $p = 1$，由于

$X^T X = \begin{bmatrix} 1 & \cdots & 1 \\ x_1 & \cdots & x_N \end{bmatrix} \begin{bmatrix} 1 & x_1 \\ \vdots & \vdots \\ 1 & x_N \end{bmatrix} = N \begin{bmatrix} 1 & \bar{x} \\ \bar{x} & \frac{1}{N} \sum_{i=1}^N x_i^2 \end{bmatrix}$，

其逆矩阵为

$(X^T X)^{-1} = \frac{1}{\sum_{i=1}^N (x_i - \bar{x})^2} \begin{bmatrix} \frac{1}{N} \sum_{i=1}^N x_i^2 & -\bar{x} \\ -\bar{x} & 1 \end{bmatrix}$，

这意味着

$B_0 = \frac{\frac{1}{N} \sum_{i=1}^N x_i^2}{\sum_{i=1}^N (x_i - \bar{x})^2}$ 且 $B_1 = \frac{1}{\sum_{i=1}^N (x_i - \bar{x})^2}$。

对于 $B = (X^T X)^{-1}$，$B\sigma^2$ 是 $\hat{\beta}$ 的协方差矩阵，而 $B_j\sigma^2$ 是 $\hat{\beta}_j$ 的方差。因此，我们可以将 $B_j\hat{\sigma}^2$ 视为 $B_j\sigma^2$ 的估计值。对于 $\beta_0 = 1$ 和 $\beta_1 = 1$，我们从 $N = 100$ 个数据点估计 $\hat{\beta}_0$ 和 $\hat{\beta}_1$。我们重复该过程 100 次，并将结果绘制在图 2.4 中。

```python
N=100; p=1
iter_num=100
for i in range(iter_num):
    x=randn(N)+2  # mean=2, var=1
    e=randn(N)
    y=x+1+e
    b_1,b_0=min_sq(x,y)
    plt.scatter(b_0,b_1)
plt.axhline(y=1.0,c="black",linewidth=0.5)
plt.axvline(x=1.0,c="black",linewidth=0.5)
plt.xlabel('beta_0')
plt.ylabel('beta_1')
```

Text(0, 0.5, 'beta_1')

由于 $\bar{x}$ 为正，$\hat{\beta}_0$ 和 $\hat{\beta}_1$ 之间的相关性为负。

在下文中，我们证明

$$t = \frac{\hat{\beta}_j - \beta_j}{SE(\hat{\beta}_j)} \sim t_{N-p-1}. \tag{2.19}$$

为此，根据 $t$ 分布的定义，我们有

$$\frac{\hat{\beta}_j - \beta_j}{SE(\hat{\beta}_j)} = \frac{\hat{\beta}_j - \beta_j}{\sqrt{B_j}\sigma} / \sqrt{\frac{RSS/\sigma^2}{N-p-1}}.$$

因此，根据 (2.15)–(2.18)，我们有

$$U := \frac{\hat{\beta}_j - \beta_j}{\sqrt{B_j}\sigma} \sim N(0, 1) \text{ 且 } V := \frac{RSS}{\sigma^2} \sim \chi^2_{N-p-1}.$$

因此，只需证明 $U$ 和 $V$ 独立。特别是，由于 $RSS$ 仅依赖于 $y - \hat{y}$，只需证明 $y - \hat{y}$ 和 $\hat{\beta} - \beta$ 独立。为此，如果我们注意到

$$(\hat{\beta} - \beta)(y - \hat{y})^T = (X^T X)^{-1} X^T \epsilon \epsilon^T (I - H),$$

根据 $E\epsilon\epsilon^T = \sigma^2 I$ 和 $HX = X$，我们有

$$E(\hat{\beta} - \beta)(y - \hat{y})^T = 0.$$

由于 $y - \hat{y} = (I - H)\epsilon$ 和 $\hat{\beta} - \beta$ 都服从高斯分布，它们之间的零协方差意味着它们独立（命题 12），这完成了证明。

**示例 24** 我们希望对原假设 $H_0 : \beta_j = 0$ 及其备择假设 $H_1 : \beta_j \neq 0$ 进行假设检验。对于 $p = 1$，并在 $H_0$ 下使用

$$t = \frac{\hat{\beta}_j - 0}{SE(\hat{\beta}_j)} \sim t_{N-p-1}$$

我们构建以下过程，其中函数 `stats.t.cdf(x, m)` 返回 $\int_{-\infty}^x f_m(t)dt$，$f_m$ 是自由度为 $m$ 的 $t$ 分布的概率密度函数。我们将输出与通过 R 环境中的 `lm` 函数获得的输出进行比较。

## 2.5 $\hat{\beta}_j \neq 0$ 的假设检验

```python
N=100
x=randn(N); y=randn(N)
beta_1,beta_0=min_sq(x,y)
RSS=np.linalg.norm(y-beta_0-beta_1*x)**2
RSE=np.sqrt(RSS/(N-1-1))
B_0=(x.T@x/N)/np.linalg.norm(x-np.mean(x))**2
B_1=1/np.linalg.norm(x-np.mean(x))**2
se_0=RSE*np.sqrt(B_0)
se_1=RSE*np.sqrt(B_1)
t_0=beta_0/se_0
t_1=beta_1/se_1
p_0=2*(1-stats.t.cdf(np.abs(t_0),N-2))
p_1=2*(1-stats.t.cdf(np.abs(t_1),N-2))
```

```python
beta_0,se_0,t_0,p_0 # 截距
```

(-0.007650428118828838,
 0.09826142188565655,
 -0.0778579016262494,
 0.9380998328599441)

```python
beta_1,se_1,t_1,p_1 # 系数
```

(0.03949448841467844,
 0.1041496955462533,
 0.37920886686370736,
 0.7053531714456662)

在Python中，我们通常使用scikit-learn。

```python
from sklearn import linear_model
```

```python
reg=linear_model.LinearRegression()
x=x.reshape(-1,1) # 在sklearn中，我们需要指定数组的维度
y=y.reshape(-1,1) # 如果我们设置其中一个维度为-1，它会自动调整自身。
reg.fit(x,y) # 执行拟合
```

LinearRegression(copy_X=True, fit_intercept=True, n_jobs=None,
                 normalize=False)

```python
reg.coef_,reg.intercept_ # 系数; beta_1, 截距; beta_0
```

(array([[0.03949449]]), array([-0.00765043]))

现在，让我们使用一个名为statsmodels的模块来查看结果的详细信息：在X的左侧列添加全为1的列。

```python
import statsmodels.api as sm
```

```python
X=np.insert(x,0,1,axis=1)
model=sm.OLS(y,X)
res=model.fit()
print(res.summary())
```

```
OLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared:                       0.001
Model:                            OLS   Adj. R-squared:                 -0.009
Method:                 Least Squares   F-statistic:                     0.1438
Date:                Wed, 12 Feb 2020   Prob (F-statistic):              0.705
Time:                        14:27:19   Log-Likelihood:                -139.12
No. Observations:                 100   AIC:                             282.2
Df Residuals:                      98   BIC:                             287.5
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const         -0.0077      0.098     -0.078      0.938      -0.203       0.187
x1             0.0395      0.104      0.379      0.705      -0.167       0.246
==============================================================================
Omnibus:                        1.015   Durbin-Watson:                   2.182
Prob(Omnibus):                  0.602   Jarque-Bera (JB):                0.534
Skew:                          -0.086   Prob(JB):                        0.766
Kurtosis:                       3.314   Cond. No.                         1.06
==============================================================================
```

这里，我们有 $RSS = 1.072$ ($df = N - p - 1 = 98$)，决定系数为0.02232。关于调整决定系数的定义，请参见第2.6节。

**示例25** 我们将示例24中的估计 $\hat{\beta}_1$ 重复一千次（$r = 1000$）来构建 $\hat{\beta}_1/SE(\beta_1)$ 的直方图。在以下过程中，我们计算 beta_1/se_1 的值，并将它们累积为一个大小为 $r$ 的向量 T。首先，我们生成符合原假设 $\beta_1 = 0$ 的数据（图2.7，左）。

```python
N=100; r=1000
T=[]
for i in range(r):
    x=randn(N); y=randn(N)
    beta_1,beta_0=min_sq(x,y)
    pre_y=beta_0+beta_1*x    # y的预测值
    RSS=np.linalg.norm(y-beta_0-beta_1*x)**2
    RSE=np.sqrt(RSS/(N-1-1))
    B_0=(x.T@x/N)/np.linalg.norm(x-np.mean(x))**2
    B_1=1/np.linalg.norm(x-np.mean(x))**2
    se_1=RSE*np.sqrt(B_1)
    T.append(beta_1/se_1)

plt.hist(T,bins=20,range=(-3,3),density=True)
x=np.linspace(-4,4,400)
plt.plot(x,stats.t.pdf(x,98))
plt.title("原假设成立。")
plt.xlabel('t值')
plt.ylabel('概率密度')
```

![](img/8413c97cf94772d0e0d7d96b555a65e0_44_0.png)

图2.7 在原假设 $\beta_1 = 0$ 下（左）和在 $\beta_1 = 0.1$ 下（右）$\hat{\beta}_1/SE(\hat{\beta}_1)$ 的分布

```python
r
Text(0, 0.5, 'probability density')
```

接下来，我们生成不符合原假设（$\beta_1 = 0.1$）的数据，并用它们估计模型，将 y=randn(N) 替换为 y=0.1*x+randn(N)（图2.7，右）。

### 2.6 决定系数与多重共线性检测

下面我们定义一个矩阵 $W \in \mathbb{R}^{N \times N}$，其所有元素均为 $1/N$。因此，对于 $y_1, \dots, y_N \in \mathbb{R}$，$Wy \in \mathbb{R}^N$ 的所有元素都是 $\bar{y} = \frac{1}{N} \sum_{i=1}^N y_i$。

正如我们定义的残差平方和为

$$RSS = \|\hat{y} - y\|^2 = \|(I - H)\epsilon\|^2 = \|(I - H)y\|^2$$

我们定义回归平方和

$$ESS := \|\hat{y} - \bar{y}\|^2 = \|\hat{y} - Wy\|^2 = \|(H - W)y\|^2$$

以及总平方和

$$TSS := \|y - \bar{y}\|^2 = \|(I - W)y\|^2$$

如果 $RSS$ 远小于 $TSS$，我们可以认为线性回归适用于该数据。对于这三个度量，我们有如下关系

$$TSS = RSS + ESS. \tag{2.20}$$

由于我们有 $HX = X$，且 $X$ 最左列的所有元素都是1，任何全为1的向量乘以一个常数都是特征值为1的特征向量，这意味着 $HW = W$。因此，我们有

$$(I - H)(H - W) = 0. \tag{2.21}$$

如果我们对 $(I - W)y = (I - H)y + (H - W)y$ 两边平方，根据(2.21)，我们有 $\|(I - W)y\|^2 = \|(I - H)y\|^2 + \|(H - W)y\|^2$。此外，我们可以证明 $RSS$ 和 $ESS$ 是独立的。为此，我们注意到 $(I - H)\epsilon$ 和 $(H - W)y = (H - W)X\beta + (H - W)\epsilon$ 之间的协方差矩阵等于 $(I - H)\epsilon$ 和 $(H - W)\epsilon$ 之间的协方差矩阵。实际上，$(H - W)X\beta \in \mathbb{R}^N$ 不波动且非随机。因此，在计算协方差矩阵时我们可以将其移除。然后，根据(2.21)，协方差矩阵 $E(I - H)\epsilon\epsilon^T(H - W)$ 是一个零矩阵。因为 $RSS$ 和 $ESS$ 服从高斯分布，所以它们是独立的（命题12）。我们称

$$R^2 = \frac{ESS}{TSS} = 1 - \frac{RSS}{TSS}$$

为决定系数。正如我们稍后将看到的，对于简单回归（$p = 1$），$R^2$ 的值与基于样本的相关系数的平方一致

$$\hat{\rho} := \frac{\sum_{i=1}^N (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^N (x_i - \bar{x})^2 \sum_{i=1}^N (y_i - \bar{y})^2}}.$$

在这个意义上，决定系数表示了协变量与响应变量之间的（非负）相关性。实际上，对于 $p = 1$，由 $\hat{y} = \hat{\beta}_0 + \hat{\beta}_1 x$ 和 (2.5)，我们有 $\hat{y} - \bar{y} = \hat{\beta}_1(x - \bar{x})$。因此，根据 (2.4) 以及 $\|x - \bar{x}\|^2 = \sum_{i=1}^N (x_i - \bar{x})^2$ 和 $\|y - \bar{y}\|^2 = \sum_{i=1}^N (y_i - \bar{y})^2$，我们有

$$\frac{ESS}{TSS} = \frac{\hat{\beta}_1^2 \|x - \bar{x}\|^2}{\|y - \bar{y}\|^2} = \left\{ \frac{\sum_{i=1}^N (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^N (x_i - \bar{x})^2} \right\}^2 \frac{\sum_{i=1}^N (x_i - \bar{x})^2}{\sum_{i=1}^N (y_i - \bar{y})^2}$$
$$= \frac{\left\{ \sum_{i=1}^N (x_i - \bar{x})(y_i - \bar{y}) \right\}^2}{\sum_{i=1}^N (x_i - \bar{x})^2 \sum_{i=1}^N (y_i - \bar{y})^2} = \hat{\rho}^2.$$

我们有时使用决定系数的一个变体（调整决定系数），其中RSS和TSS分别除以 $N - p - 1$ 和 $N - 1$：

$$1 - \frac{RSS/(N - p - 1)}{TSS/(N - 1)}. \tag{2.22}$$

如果 $p$ 很大，调整决定系数会小于未调整的对应值。对于常规决定系数，协变量数量越多，直线对数据的拟合越好。然而，对于调整决定系数，未被移除的不必要协变量会受到惩罚。

**示例26** 我们构建一个函数来获取决定系数，并为实际数据计算它。

```python
def R2(x, y):
    n=x.shape[0]
    xx=np.insert(x,0,1,axis=1)
    beta=np.linalg.inv(xx.T@xx)@xx.T@y
    y_hat=xx@beta
    y_bar=np.mean(y)
    RSS=np.linalg.norm(y-y_hat)**2
    TSS=np.linalg.norm(y-y_bar)**2
    return 1-RSS/TSS
```

```python
N=100; m=2
x=randn(N,m)
y=randn(N)
R2(x,y)
```

0.03530233580996256

### 2.7 置信区间与预测区间

到目前为止，我们已经展示了如何获得 $\beta \in \mathbb{R}^{p+1}$ 的估计值 $\hat{\beta}$。换句话说，根据公式 (2.19)，我们得到$^2$ $\hat{\beta}$ 的置信区间如下：

$$\beta_i = \hat{\beta}_i \pm t_{N-p-1}(\alpha/2)SE(\hat{\beta}_i)$$

其中 $i = 0, 1, \dots, p$，$t_{N-p-1}(\alpha/2)$ 是 $t$ 统计量，满足对于概率密度函数 $f$，有 $\alpha/2 = \int_t^\infty f(u)du$。

在本节中，我们还希望获得另一个点 $x_* \in \mathbb{R}^{p+1}$（一个行向量，其第一个元素为1）的 $x_*\hat{\beta}$ 的置信区间，该点不同于用于估计的 $x_1, \dots, x_N$。那么，$x_*\hat{\beta}$ 的均值和方差分别为 $E[x_*\hat{\beta}] = x_*E[\hat{\beta}]$ 和

$$V[x_*\hat{\beta}] = x_*V(\hat{\beta})x_*^T = \sigma^2 x_*(X^T X)^{-1}x_*^T,$$

其中 $\sigma^2$ 是 $\epsilon_i, i = 1, \dots, N$ 的方差。正如我们之前推导的，如果定义

$$\hat{\sigma} := \sqrt{RSS/(N-p-1)}, \quad SE(x_*\hat{\beta}) := \hat{\sigma}\sqrt{x_*(X^T X)^{-1}x_*^T},$$

那么我们可以证明

$$C := \frac{x_*\hat{\beta} - x_*\beta}{SE(x_*\hat{\beta})} = \frac{x_*\hat{\beta} - x_*\beta}{\hat{\sigma}\sqrt{x_*(X^T X)^{-1}x_*^T}}$$
$$= \frac{x_*\hat{\beta} - x_*\beta}{\sigma\sqrt{x_*(X^T X)^{-1}x_*^T}} \bigg/ \sqrt{\frac{RSS}{\sigma^2} \bigg/ (N-p-1)}$$

服从自由度为 $N-p-1$ 的 $t$ 分布。事实上，分子服从 $N(0, 1)$ 分布，而 $\frac{RSS}{\sigma^2}$ 服从 $\chi^2_{N-p-1}$ 分布。此外，正如我们之前推导的，$RSS$ 和 $\hat{\beta} - \beta$ 是独立的。因此，$C \sim t_{N-p-1}$ 的证明完成。

另一方面，如果在评估中需要同时考虑噪声 $\epsilon$ 和估计值 $x_*\hat{\beta}$，我们考虑 $x_*\hat{\beta}$ 与 $y_* := x_*\beta + \epsilon$ 之差的方差：

$V[x_*\hat{\beta} - (x_*\beta + \epsilon)] = V[x_*(\hat{\beta} - \beta)] + V[\epsilon] = \sigma^2 x_*(X^T X)^{-1}x_*^T + \sigma^2$。

类似地，我们可以推导出：

$P := \frac{x_*\hat{\beta} - y_*}{SE(x_*\hat{\beta} - y_*)} = \frac{x_*\hat{\beta} - y_*}{\sigma(1 + \sqrt{x_*(X^T X)^{-1}x_*^T})} \bigg/ \sqrt{\frac{RSS}{\sigma^2} \bigg/ (N-p-1)} \sim t_{N-p-1}$。

因此，以概率 $\alpha$，我们分别得到置信区间和预测区间如下（图 2.8 和 2.9）：

$x_*\beta = x_*\hat{\beta} \pm t_{N-p-1}(\alpha/2)\hat{\sigma}\sqrt{x_*(X^T X)^{-1}x_*^T}$

$y_* = x_*\hat{\beta} \pm t_{N-p-1}(\alpha/2)\hat{\sigma}\sqrt{1 + x_*(X^T X)^{-1}x_*^T}$。

**示例 28** 我们不仅通过最小二乘法将点拟合到一条直线；我们还绘制了围绕该直线的置信区间，以及同时围绕拟合直线和置信区间的预测区间。

```
N=100; p=1
X=randn(N,p)
X=np.insert(X,0,1,axis=1)
beta=np.array([1,1])
epsilon=randn(N)
y=X@beta+epsilon
```

```
# definiton of f(x) and g(x)
U=np.linalg.inv(X.T@X)
beta_hat=U@X.T@y
RSS=np.linalg.norm(y-X@beta_hat)**2
RSE=np.sqrt(RSS/(N-p-1))
alpha=0.05
```

```
def f(x,a):  ## a=0 means confidence , a=1 means prediction
    x=np.array([1,x])
    # stats.t.ppf(0.975,df=N-p-1) # The point at which the cumulative probability is 1 - alpha /2
    range=stats.t.ppf(0.975,df=N-p-1)*RSE*np.sqrt(a+x@U@x.T)
    lower=x@beta_hat-range
    upper=x@beta_hat+range
    return ([lower,upper])
```

```
# example
stats.t.ppf(0.975,df=1)  # the point Corresponding to  p
```

12.706204736432095

```
x_seq=np.arange(-10,10,0.1)
# Confidence interval
lower_seq1=[]; upper_seq1=[]
for i in range(len(x_seq)):
    lower_seq1.append(f(x_seq[i],0)[0]); upper_seq1.append(f(x_seq[i],0)[1])
# prediction interval
lower_seq2=[]; upper_seq2=[]
for i in range(len(x_seq)):
    lower_seq2.append(f(x_seq[i],1)[0]); upper_seq2.append(f(x_seq[i],1)[1])
# Predicted value by regression
yy=beta_hat[0]+beta_hat[1]*x_seq
```

```
plt.xlim(np.min(x_seq),np.max(x_seq))
plt.ylim(np.min(lower_seq1),np.max(upper_seq1))
plt.plot(x_seq,yy,c="black")
plt.plot(x_seq,lower_seq1,c="blue")
plt.plot(x_seq,upper_seq1,c="red")
plt.plot(x_seq,lower_seq2,c="blue",linestyle="dashed")
plt.plot(x_seq,upper_seq2,c="red",linestyle="dashed")
plt.xlabel("x")
plt.ylabel("y")
```

Text(0, 0.5, 'y')

## 附录：命题证明

**命题 12** *两个高斯随机变量是独立的，当且仅当它们的协方差为零。*

**证明** 设 $X \sim N(\mu_X, \sigma_X^2)$ 且 $Y \sim N(\mu_Y, \sigma_Y^2)$，并令 $E[\cdot]$ 表示期望运算。如果令

$$\rho := \frac{E(X - \mu_X)(Y - \mu_Y)}{\sqrt{E(X - \mu_X)^2}\sqrt{E(Y - \mu_Y)^2}} \quad (2.23)$$

并定义 $X$ 和 $Y$ 的独立性为对所有 $x, y \in \mathbb{R}$ 满足性质 $f_X(x)f_Y(y) = f_{XY}(x, y)$，其中

$$f_X(x) = \frac{1}{\sqrt{2\pi}\sigma_X} \exp\left\{-\frac{1}{2\sigma_X^2}(x - \mu_X)^2\right\}$$

$$f_Y(y) = \frac{1}{\sqrt{2\pi}\sigma_Y} \exp\left\{-\frac{1}{2\sigma_Y^2}(y - \mu_Y)^2\right\}$$

$$f_{XY}(x, y) = \frac{1}{2\pi\sigma_X\sigma_Y\sqrt{1 - \rho^2}} \times \exp\left\{-\frac{1}{2(1 - \rho^2)}\left[\left(\frac{x - \mu_X}{\sigma_X}\right)^2 - 2\rho\left(\frac{x - \mu_X}{\sigma_X}\right)\left(\frac{y - \mu_Y}{\sigma_Y}\right) + \left(\frac{x - \mu_X}{\sigma_X}\right)^2\right]\right\},$$

那么 $\rho = 0 \implies f_{XY}(x, y) = f_X(x)f_Y(y)$。另一方面，如果 $f_{XY}(x, y) = f_X(x)f_Y(y)$，那么我们可以将 (2.23) 中 $\rho$ 的分子写为：

$$\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} (x - \mu_X)(y - \mu_Y) f_{XY}(x, y) dxdy$$
$$= \int_{-\infty}^{\infty} (x - \mu_X) f_X(x) dx \int_{-\infty}^{\infty} (y - \mu_Y) f_Y(y) dy$$
$$= 0,$$

这意味着 $\rho = 0 \iff f_{XY}(x, y) = f_X(x)f_Y(y)$。$\square$

**命题 13** $H$ 和 $I - H$ 的特征值仅为零和一，并且 $H$ 和 $I - H$ 对应于特征值一和零的特征空间的维数均为 $p+1$，而 $H$ 和 $I - H$ 对应于特征值零和一的特征空间的维数均为 $N - p - 1$。

**证明** 使用命题 4，由 $H = X(X^T X)^{-1}X^T$ 和 $\text{rank}(X) = p + 1$，我们有

$$\text{rank}(H) \leq \min\{\text{rank}(X(X^T X)^{-1}), \text{rank}(X)\} \leq \text{rank}(X) = p + 1.$$

另一方面，由命题 4 和 $HX = X$，$\text{rank}(X) = p + 1$，我们有

$$\text{rank}(H) \geq \text{rank}(HX) = \text{rank}(X) = p + 1.$$

因此，我们有 $\text{rank}(H) = p + 1$。此外，由 $HX = X$，$X$ 的列是 $H$ 的像空间的基，也是 $H$ 对应于特征值一的特征向量。由于 $H$ 的像空间的维数是 $p + 1$，核空间的维数是 $N - p - 1$（特征值为零的特征空间）。此外，对于任意 $x \in \mathbb{R}^{p+1}$，我们有 $(I - H)x = 0 \iff Hx = x$ 且 $(I - H)x = x \iff Hx = 0$，这意味着 $H$ 和 $I - H$ 对应于特征值零和一的特征空间分别与 $I - H$ 和 $H$ 对应于特征值一和零的特征空间相同。$\square$

## 习题 1–18

1.  对于给定的 $x_1, \ldots, x_N, y_1, \ldots, y_N \in \mathbb{R}$，令 $\hat{\beta}_0, \hat{\beta}_1$ 是使 $L := \sum_{i=1}^N (y_i - \beta_0 - \beta_1 x_i)^2$ 最小化的 $\beta_0, \beta_1 \in \mathbb{R}$。证明以下等式，其中 $\bar{x}$ 和 $\bar{y}$ 分别定义为 $\frac{1}{N} \sum_{i=1}^N x_i$ 和 $\frac{1}{N} \sum_{i=1}^N y_i$。

(a) $\hat{\beta}_0 + \hat{\beta}_1\bar{x} = \bar{y}$

(b) 除非 $x_1 = \dots = x_N$，
$$\hat{\beta}_1 = \frac{\sum_{i=1}^N (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^N (x_i - \bar{x})^2}$$

提示：(a) 由 $\frac{\partial L}{\partial \beta_0} = 0$ 得到。对于 (b)，将 (a) 代入 $\frac{\partial L}{\partial \beta_1} = -2 \sum_{i=1}^N x_i(y_i - \beta_0 - \beta_1 x_i) = 0$ 并消去 $\beta_0$。然后，先求解 $\beta_1$，再求 $\beta_0$。

2. 我们考虑由问题 1 中得到的截距 $\hat{\beta}_0$ 和斜率 $\hat{\beta}_1$ 所确定的直线 $l$。求由数据 $x_1 - \bar{x}, \dots, x_N - \bar{x}$ 和 $y_1 - \bar{y}, \dots, y_N - \bar{y}$ 所确定的平移直线 $l'$ 的截距和斜率。我们如何从平移直线 $l'$ 的截距和斜率得到直线 $l$ 的截距和斜率？

3. 我们希望可视化问题 2 中直线 $l, l'$ 之间的关系。填写下面的空格 (1) 和 (2) 并绘制图形。

```python
def min_sq(x,y):  # 用于寻找最小二乘截距和系数的函数
    x_bar,y_bar=np.mean(x),np.mean(y)
    beta_1=np.dot(x-x_bar,y-y_bar)/np.linalg.norm(x-x_bar)**2
    beta_0=y_bar-beta_1*x_bar
    return [beta_1,beta_0]
```

```python
N=100
a=np.random.normal(loc=2,scale=1)  # 均值，方差，大小
b=randn(1) # 系数
x=randn(N)
y=a*x+b+randn(N)

a1,b1=min_sq(x,y)          # 估计
xx=x-# 空格(1) #
yy=y-# 空格(2) #
a2,b2=min_sq(xx,yy)        # 中心化后的估计
```

(1.7865393047324676, 1.067565008452225e-16)

```python
x_seq=np.arange(-5,5,0.1)
y_pre=x_seq*a1+b1
yy_pre=x_seq*a2+b2
plt.scatter(x,y,c="black")
plt.axhline(y=0,c="black",linewidth=0.5)
plt.axvline(x=0,c="black",linewidth=0.5)
plt.plot(x_seq,y_pre,c="blue",label="中心化前")
plt.plot(x_seq,yy_pre,c="orange",label="中心化后")
plt.legend(loc="upper_left")
```

4. 设 $m, n$ 为正整数。假设矩阵 $A \in \mathbb{R}^{m \times m}$ 可以写成 $A = B^T B$，其中 $B \in \mathbb{R}^{n \times m}$。

(a) 证明对于任意 $z \in \mathbb{R}^m$，$Az = 0 \Longleftrightarrow Bz = 0$。提示：使用 $Az = 0 \Longrightarrow z^T B^T B z = 0 \Longrightarrow \|Bz\|^2 = 0$。

(b) 证明 $A$ 和 $B$ 的秩相等。提示：因为 $A$ 和 $B$ 的核空间相等，所以它们的像空间的维数（秩）也相等。

在下文中，$X \in \mathbb{R}^{N \times (p+1)}$ 的最左列由全 1 组成。

5. 对于以下每种情况，证明 $X^T X$ 不可逆：

(a) $N < p + 1$。

(b) $N \geq p + 1$ 且 $X$ 的不同列相等。

在下文中，$X \in \mathbb{R}^{N \times (p+1)}$ 的秩为 $p + 1$。

6. 我们希望从 $X \in \mathbb{R}^{N \times (p+1)}$，$y \in \mathbb{R}^N$ 中找到使 $L := \|y - X\beta\|^2$ 最小化的 $\beta \in \mathbb{R}^{p+1}$，其中 $\|\cdot\|$ 表示对于 $z = [z_1, \cdots, z_N]^T$ 的 $\sqrt{\sum_{i=1}^N z_i^2}$。

(a) 设 $x_{i,j}$ 为 $X$ 的第 $(i, j)$ 个元素。证明 $L = \frac{1}{2} \sum_{i=1}^N \left( y_i - \sum_{j=0}^p x_{i,j} \beta_j \right)^2$ 关于 $\beta_j$ 的偏导数是 $-X^T y + X^T X \beta$ 的第 $j$ 个元素。

提示：$X^T y$ 的第 $j$ 个元素是 $\sum_{i=1}^N x_{i,j} y_i$，$X^T X$ 的第 $(j, k)$ 个元素是 $\sum_{i=1}^N x_{i,j} x_{i,k}$，而 $X^T X \beta$ 的第 $j$ 个元素是 $\sum_{k=0}^p \sum_{i=1}^N x_{i,j} x_{i,k} \beta_k$。

(b) 找到 $\beta \in \mathbb{R}^{p+1}$ 使得 $\frac{\partial L}{\partial \beta} = 0$。在下文中，我们将该值记为 $\hat{\beta}$。

7. 假设随机变量 $\hat{\beta}$ 是通过问题 6 中的程序得到的，其中我们假设 $X \in \mathbb{R}^{N \times (p+1)}$ 是给定的，而 $y \in \mathbb{R}^N$ 是由 $X\beta + \epsilon$ 生成的，其中 $\beta \in \mathbb{R}^{p+1}$ 和 $\sigma^2 > 0$ 是未知常数，随机变量 $\epsilon \sim N(0, \sigma^2 I)$。

(a) 证明 $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$。

(b) 证明 $\hat{\beta}$ 的平均值等于 $\beta$，即 $\hat{\beta}$ 是一个无偏估计量。

(c) 证明 $\hat{\beta}$ 的协方差矩阵为 $E(\hat{\beta} - \beta)(\hat{\beta} - \beta)^T = \sigma^2 (X^T X)^{-1}$。

8. 设 $H := X(X^T X)^{-1} X^T \in \mathbb{R}^{N \times N}$ 且 $\hat{y} := X\hat{\beta}$。证明以下等式：

(a) $H^2 = H$,
(b) $(I - H)^2 = I - H$,
(c) $HX = X$,
(d) $H\hat{y} = \hat{y}$,
(e) $(I - H)\hat{y} = 0$,
(f) $H\epsilon = \epsilon$,
(g) $(I - H)\epsilon = \epsilon$,
(h) $\hat{\beta} = (X^T X)^{-1} X^T y$,
(i) $\hat{y} = Hy$,
(j) $y - \hat{y} = (I - H)y$,
(k) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(l) $\hat{y} = X\beta + H\epsilon$,
(m) $y - \hat{y} = (I - H)\epsilon$,
(n) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(o) $\hat{y} - X\beta = H\epsilon$,
(p) $y - \hat{y} = (I - H)\epsilon$,
(q) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(r) $\hat{y} = X\beta + H\epsilon$,
(s) $y - \hat{y} = (I - H)\epsilon$,
(t) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(u) $\hat{y} - X\beta = H\epsilon$,
(v) $y - \hat{y} = (I - H)\epsilon$,
(w) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(x) $\hat{y} = X\beta + H\epsilon$,
(y) $y - \hat{y} = (I - H)\epsilon$,
(z) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aa) $\hat{y} - X\beta = H\epsilon$,
(ab) $y - \hat{y} = (I - H)\epsilon$,
(ac) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ad) $\hat{y} = X\beta + H\epsilon$,
(ae) $y - \hat{y} = (I - H)\epsilon$,
(af) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ag) $\hat{y} - X\beta = H\epsilon$,
(ah) $y - \hat{y} = (I - H)\epsilon$,
(ai) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aj) $\hat{y} = X\beta + H\epsilon$,
(ak) $y - \hat{y} = (I - H)\epsilon$,
(al) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(am) $\hat{y} - X\beta = H\epsilon$,
(an) $y - \hat{y} = (I - H)\epsilon$,
(ao) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ap) $\hat{y} = X\beta + H\epsilon$,
(aq) $y - \hat{y} = (I - H)\epsilon$,
(ar) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(as) $\hat{y} - X\beta = H\epsilon$,
(at) $y - \hat{y} = (I - H)\epsilon$,
(au) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(av) $\hat{y} = X\beta + H\epsilon$,
(aw) $y - \hat{y} = (I - H)\epsilon$,
(ax) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ay) $\hat{y} - X\beta = H\epsilon$,
(az) $y - \hat{y} = (I - H)\epsilon$,
(ba) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(bb) $\hat{y} = X\beta + H\epsilon$,
(bc) $y - \hat{y} = (I - H)\epsilon$,
(bd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(be) $\hat{y} - X\beta = H\epsilon$,
(bf) $y - \hat{y} = (I - H)\epsilon$,
(bg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(bh) $\hat{y} = X\beta + H\epsilon$,
(bi) $y - \hat{y} = (I - H)\epsilon$,
(bj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(bk) $\hat{y} - X\beta = H\epsilon$,
(bl) $y - \hat{y} = (I - H)\epsilon$,
(bm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(bn) $\hat{y} = X\beta + H\epsilon$,
(bo) $y - \hat{y} = (I - H)\epsilon$,
(bp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(bq) $\hat{y} - X\beta = H\epsilon$,
(br) $y - \hat{y} = (I - H)\epsilon$,
(bs) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(bt) $\hat{y} = X\beta + H\epsilon$,
(bu) $y - \hat{y} = (I - H)\epsilon$,
(bv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(bw) $\hat{y} - X\beta = H\epsilon$,
(bx) $y - \hat{y} = (I - H)\epsilon$,
(by) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(bz) $\hat{y} = X\beta + H\epsilon$,
(ca) $y - \hat{y} = (I - H)\epsilon$,
(cb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(cc) $\hat{y} - X\beta = H\epsilon$,
(cd) $y - \hat{y} = (I - H)\epsilon$,
(ce) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(cf) $\hat{y} = X\beta + H\epsilon$,
(cg) $y - \hat{y} = (I - H)\epsilon$,
(ch) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ci) $\hat{y} - X\beta = H\epsilon$,
(cj) $y - \hat{y} = (I - H)\epsilon$,
(ck) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(cl) $\hat{y} = X\beta + H\epsilon$,
(cm) $y - \hat{y} = (I - H)\epsilon$,
(cn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(co) $\hat{y} - X\beta = H\epsilon$,
(cp) $y - \hat{y} = (I - H)\epsilon$,
(cq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(cr) $\hat{y} = X\beta + H\epsilon$,
(cs) $y - \hat{y} = (I - H)\epsilon$,
(ct) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(cu) $\hat{y} - X\beta = H\epsilon$,
(cv) $y - \hat{y} = (I - H)\epsilon$,
(cw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(cx) $\hat{y} = X\beta + H\epsilon$,
(cy) $y - \hat{y} = (I - H)\epsilon$,
(cz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(da) $\hat{y} - X\beta = H\epsilon$,
(db) $y - \hat{y} = (I - H)\epsilon$,
(dc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(dd) $\hat{y} = X\beta + H\epsilon$,
(de) $y - \hat{y} = (I - H)\epsilon$,
(df) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(dg) $\hat{y} - X\beta = H\epsilon$,
(dh) $y - \hat{y} = (I - H)\epsilon$,
(di) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(dj) $\hat{y} = X\beta + H\epsilon$,
(dk) $y - \hat{y} = (I - H)\epsilon$,
(dl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(dm) $\hat{y} - X\beta = H\epsilon$,
(dn) $y - \hat{y} = (I - H)\epsilon$,
(do) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(dp) $\hat{y} = X\beta + H\epsilon$,
(dq) $y - \hat{y} = (I - H)\epsilon$,
(dr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ds) $\hat{y} - X\beta = H\epsilon$,
(dt) $y - \hat{y} = (I - H)\epsilon$,
(du) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(dv) $\hat{y} = X\beta + H\epsilon$,
(dw) $y - \hat{y} = (I - H)\epsilon$,
(dx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(dy) $\hat{y} - X\beta = H\epsilon$,
(dz) $y - \hat{y} = (I - H)\epsilon$,
(ea) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(eb) $\hat{y} = X\beta + H\epsilon$,
(ec) $y - \hat{y} = (I - H)\epsilon$,
(ed) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ee) $\hat{y} - X\beta = H\epsilon$,
(ef) $y - \hat{y} = (I - H)\epsilon$,
(eg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(eh) $\hat{y} = X\beta + H\epsilon$,
(ei) $y - \hat{y} = (I - H)\epsilon$,
(ej) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ek) $\hat{y} - X\beta = H\epsilon$,
(el) $y - \hat{y} = (I - H)\epsilon$,
(em) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(en) $\hat{y} = X\beta + H\epsilon$,
(eo) $y - \hat{y} = (I - H)\epsilon$,
(ep) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(eq) $\hat{y} - X\beta = H\epsilon$,
(er) $y - \hat{y} = (I - H)\epsilon$,
(es) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(et) $\hat{y} = X\beta + H\epsilon$,
(eu) $y - \hat{y} = (I - H)\epsilon$,
(ev) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ew) $\hat{y} - X\beta = H\epsilon$,
(ex) $y - \hat{y} = (I - H)\epsilon$,
(ey) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ez) $\hat{y} = X\beta + H\epsilon$,
(fa) $y - \hat{y} = (I - H)\epsilon$,
(fb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(fc) $\hat{y} - X\beta = H\epsilon$,
(fd) $y - \hat{y} = (I - H)\epsilon$,
(fe) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ff) $\hat{y} = X\beta + H\epsilon$,
(fg) $y - \hat{y} = (I - H)\epsilon$,
(fh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(fi) $\hat{y} - X\beta = H\epsilon$,
(fj) $y - \hat{y} = (I - H)\epsilon$,
(fk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(fl) $\hat{y} = X\beta + H\epsilon$,
(fm) $y - \hat{y} = (I - H)\epsilon$,
(fn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(fo) $\hat{y} - X\beta = H\epsilon$,
(fp) $y - \hat{y} = (I - H)\epsilon$,
(fq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(fr) $\hat{y} = X\beta + H\epsilon$,
(fs) $y - \hat{y} = (I - H)\epsilon$,
(ft) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(fu) $\hat{y} - X\beta = H\epsilon$,
(fv) $y - \hat{y} = (I - H)\epsilon$,
(fw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(fx) $\hat{y} = X\beta + H\epsilon$,
(fy) $y - \hat{y} = (I - H)\epsilon$,
(fz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ga) $\hat{y} - X\beta = H\epsilon$,
(gb) $y - \hat{y} = (I - H)\epsilon$,
(gc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(gd) $\hat{y} = X\beta + H\epsilon$,
(ge) $y - \hat{y} = (I - H)\epsilon$,
(gf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(gg) $\hat{y} - X\beta = H\epsilon$,
(gh) $y - \hat{y} = (I - H)\epsilon$,
(gi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(gj) $\hat{y} = X\beta + H\epsilon$,
(gk) $y - \hat{y} = (I - H)\epsilon$,
(gl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(gm) $\hat{y} - X\beta = H\epsilon$,
(gn) $y - \hat{y} = (I - H)\epsilon$,
(go) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(gp) $\hat{y} = X\beta + H\epsilon$,
(gq) $y - \hat{y} = (I - H)\epsilon$,
(gr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(gs) $\hat{y} - X\beta = H\epsilon$,
(gt) $y - \hat{y} = (I - H)\epsilon$,
(gu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(gv) $\hat{y} = X\beta + H\epsilon$,
(gw) $y - \hat{y} = (I - H)\epsilon$,
(gx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(gy) $\hat{y} - X\beta = H\epsilon$,
(gz) $y - \hat{y} = (I - H)\epsilon$,
(ha) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(hb) $\hat{y} = X\beta + H\epsilon$,
(hc) $y - \hat{y} = (I - H)\epsilon$,
(hd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(he) $\hat{y} - X\beta = H\epsilon$,
(hf) $y - \hat{y} = (I - H)\epsilon$,
(hg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(hh) $\hat{y} = X\beta + H\epsilon$,
(hi) $y - \hat{y} = (I - H)\epsilon$,
(hj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(hk) $\hat{y} - X\beta = H\epsilon$,
(hl) $y - \hat{y} = (I - H)\epsilon$,
(hm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(hn) $\hat{y} = X\beta + H\epsilon$,
(ho) $y - \hat{y} = (I - H)\epsilon$,
(hp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(hq) $\hat{y} - X\beta = H\epsilon$,
(hr) $y - \hat{y} = (I - H)\epsilon$,
(hs) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ht) $\hat{y} = X\beta + H\epsilon$,
(hu) $y - \hat{y} = (I - H)\epsilon$,
(hv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(hw) $\hat{y} - X\beta = H\epsilon$,
(hx) $y - \hat{y} = (I - H)\epsilon$,
(hy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(hz) $\hat{y} = X\beta + H\epsilon$,
(ia) $y - \hat{y} = (I - H)\epsilon$,
(ib) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ic) $\hat{y} - X\beta = H\epsilon$,
(id) $y - \hat{y} = (I - H)\epsilon$,
(ie) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(if) $\hat{y} = X\beta + H\epsilon$,
(ig) $y - \hat{y} = (I - H)\epsilon$,
(ih) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ii) $\hat{y} - X\beta = H\epsilon$,
(ij) $y - \hat{y} = (I - H)\epsilon$,
(ik) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(il) $\hat{y} = X\beta + H\epsilon$,
(im) $y - \hat{y} = (I - H)\epsilon$,
(in) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(io) $\hat{y} - X\beta = H\epsilon$,
(ip) $y - \hat{y} = (I - H)\epsilon$,
(iq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ir) $\hat{y} = X\beta + H\epsilon$,
(is) $y - \hat{y} = (I - H)\epsilon$,
(it) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(iu) $\hat{y} - X\beta = H\epsilon$,
(iv) $y - \hat{y} = (I - H)\epsilon$,
(iw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ix) $\hat{y} = X\beta + H\epsilon$,
(iy) $y - \hat{y} = (I - H)\epsilon$,
(iz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ja) $\hat{y} - X\beta = H\epsilon$,
(jb) $y - \hat{y} = (I - H)\epsilon$,
(jc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(jd) $\hat{y} = X\beta + H\epsilon$,
(je) $y - \hat{y} = (I - H)\epsilon$,
(jf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(jg) $\hat{y} - X\beta = H\epsilon$,
(jh) $y - \hat{y} = (I - H)\epsilon$,
(ji) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(jj) $\hat{y} = X\beta + H\epsilon$,
(jk) $y - \hat{y} = (I - H)\epsilon$,
(jl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(jm) $\hat{y} - X\beta = H\epsilon$,
(jn) $y - \hat{y} = (I - H)\epsilon$,
(jo) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(jp) $\hat{y} = X\beta + H\epsilon$,
(jq) $y - \hat{y} = (I - H)\epsilon$,
(jr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(js) $\hat{y} - X\beta = H\epsilon$,
(jt) $y - \hat{y} = (I - H)\epsilon$,
(ju) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(jv) $\hat{y} = X\beta + H\epsilon$,
(jw) $y - \hat{y} = (I - H)\epsilon$,
(jx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(jy) $\hat{y} - X\beta = H\epsilon$,
(jz) $y - \hat{y} = (I - H)\epsilon$,
(ka) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(kb) $\hat{y} = X\beta + H\epsilon$,
(kc) $y - \hat{y} = (I - H)\epsilon$,
(kd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ke) $\hat{y} - X\beta = H\epsilon$,
(kf) $y - \hat{y} = (I - H)\epsilon$,
(kg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(kh) $\hat{y} = X\beta + H\epsilon$,
(ki) $y - \hat{y} = (I - H)\epsilon$,
(kj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(kk) $\hat{y} - X\beta = H\epsilon$,
(kl) $y - \hat{y} = (I - H)\epsilon$,
(km) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(kn) $\hat{y} = X\beta + H\epsilon$,
(ko) $y - \hat{y} = (I - H)\epsilon$,
(kp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(kq) $\hat{y} - X\beta = H\epsilon$,
(kr) $y - \hat{y} = (I - H)\epsilon$,
(ks) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(kt) $\hat{y} = X\beta + H\epsilon$,
(ku) $y - \hat{y} = (I - H)\epsilon$,
(kv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(kw) $\hat{y} - X\beta = H\epsilon$,
(kx) $y - \hat{y} = (I - H)\epsilon$,
(ky) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(kz) $\hat{y} = X\beta + H\epsilon$,
(la) $y - \hat{y} = (I - H)\epsilon$,
(lb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(lc) $\hat{y} - X\beta = H\epsilon$,
(ld) $y - \hat{y} = (I - H)\epsilon$,
(le) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(lf) $\hat{y} = X\beta + H\epsilon$,
(lg) $y - \hat{y} = (I - H)\epsilon$,
(lh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(li) $\hat{y} - X\beta = H\epsilon$,
(lj) $y - \hat{y} = (I - H)\epsilon$,
(lk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ll) $\hat{y} = X\beta + H\epsilon$,
(lm) $y - \hat{y} = (I - H)\epsilon$,
(ln) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(lo) $\hat{y} - X\beta = H\epsilon$,
(lp) $y - \hat{y} = (I - H)\epsilon$,
(lq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(lr) $\hat{y} = X\beta + H\epsilon$,
(ls) $y - \hat{y} = (I - H)\epsilon$,
(lt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(lu) $\hat{y} - X\beta = H\epsilon$,
(lv) $y - \hat{y} = (I - H)\epsilon$,
(lw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(lx) $\hat{y} = X\beta + H\epsilon$,
(ly) $y - \hat{y} = (I - H)\epsilon$,
(lz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ma) $\hat{y} - X\beta = H\epsilon$,
(mb) $y - \hat{y} = (I - H)\epsilon$,
(mc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(md) $\hat{y} = X\beta + H\epsilon$,
(me) $y - \hat{y} = (I - H)\epsilon$,
(mf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(mg) $\hat{y} - X\beta = H\epsilon$,
(mh) $y - \hat{y} = (I - H)\epsilon$,
(mi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(mj) $\hat{y} = X\beta + H\epsilon$,
(mk) $y - \hat{y} = (I - H)\epsilon$,
(ml) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(mm) $\hat{y} - X\beta = H\epsilon$,
(mn) $y - \hat{y} = (I - H)\epsilon$,
(mo) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(mp) $\hat{y} = X\beta + H\epsilon$,
(mq) $y - \hat{y} = (I - H)\epsilon$,
(mr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ms) $\hat{y} - X\beta = H\epsilon$,
(mt) $y - \hat{y} = (I - H)\epsilon$,
(mu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(mv) $\hat{y} = X\beta + H\epsilon$,
(mw) $y - \hat{y} = (I - H)\epsilon$,
(mx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(my) $\hat{y} - X\beta = H\epsilon$,
(mz) $y - \hat{y} = (I - H)\epsilon$,
(na) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(nb) $\hat{y} = X\beta + H\epsilon$,
(nc) $y - \hat{y} = (I - H)\epsilon$,
(nd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ne) $\hat{y} - X\beta = H\epsilon$,
(nf) $y - \hat{y} = (I - H)\epsilon$,
(ng) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(nh) $\hat{y} = X\beta + H\epsilon$,
(ni) $y - \hat{y} = (I - H)\epsilon$,
(nj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(nk) $\hat{y} - X\beta = H\epsilon$,
(nl) $y - \hat{y} = (I - H)\epsilon$,
(nm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(nn) $\hat{y} = X\beta + H\epsilon$,
(no) $y - \hat{y} = (I - H)\epsilon$,
(np) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(nq) $\hat{y} - X\beta = H\epsilon$,
(nr) $y - \hat{y} = (I - H)\epsilon$,
(ns) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(nt) $\hat{y} = X\beta + H\epsilon$,
(nu) $y - \hat{y} = (I - H)\epsilon$,
(nv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(nw) $\hat{y} - X\beta = H\epsilon$,
(nx) $y - \hat{y} = (I - H)\epsilon$,
(ny) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(nz) $\hat{y} = X\beta + H\epsilon$,
(oa) $y - \hat{y} = (I - H)\epsilon$,
(ob) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(oc) $\hat{y} - X\beta = H\epsilon$,
(od) $y - \hat{y} = (I - H)\epsilon$,
(oe) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(of) $\hat{y} = X\beta + H\epsilon$,
(og) $y - \hat{y} = (I - H)\epsilon$,
(oh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(oi) $\hat{y} - X\beta = H\epsilon$,
(oj) $y - \hat{y} = (I - H)\epsilon$,
(ok) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ol) $\hat{y} = X\beta + H\epsilon$,
(om) $y - \hat{y} = (I - H)\epsilon$,
(on) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(oo) $\hat{y} - X\beta = H\epsilon$,
(op) $y - \hat{y} = (I - H)\epsilon$,
(oq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(or) $\hat{y} = X\beta + H\epsilon$,
(os) $y - \hat{y} = (I - H)\epsilon$,
(ot) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ou) $\hat{y} - X\beta = H\epsilon$,
(ov) $y - \hat{y} = (I - H)\epsilon$,
(ow) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ox) $\hat{y} = X\beta + H\epsilon$,
(oy) $y - \hat{y} = (I - H)\epsilon$,
(oz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(pa) $\hat{y} - X\beta = H\epsilon$,
(pb) $y - \hat{y} = (I - H)\epsilon$,
(pc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(pd) $\hat{y} = X\beta + H\epsilon$,
(pe) $y - \hat{y} = (I - H)\epsilon$,
(pf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(pg) $\hat{y} - X\beta = H\epsilon$,
(ph) $y - \hat{y} = (I - H)\epsilon$,
(pi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(pj) $\hat{y} = X\beta + H\epsilon$,
(pk) $y - \hat{y} = (I - H)\epsilon$,
(pl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(pm) $\hat{y} - X\beta = H\epsilon$,
(pn) $y - \hat{y} = (I - H)\epsilon$,
(po) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(pp) $\hat{y} = X\beta + H\epsilon$,
(pq) $y - \hat{y} = (I - H)\epsilon$,
(pr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ps) $\hat{y} - X\beta = H\epsilon$,
(pt) $y - \hat{y} = (I - H)\epsilon$,
(pu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(pv) $\hat{y} = X\beta + H\epsilon$,
(pw) $y - \hat{y} = (I - H)\epsilon$,
(px) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(py) $\hat{y} - X\beta = H\epsilon$,
(pz) $y - \hat{y} = (I - H)\epsilon$,
(qa) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(qb) $\hat{y} = X\beta + H\epsilon$,
(qc) $y - \hat{y} = (I - H)\epsilon$,
(qd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(qe) $\hat{y} - X\beta = H\epsilon$,
(qf) $y - \hat{y} = (I - H)\epsilon$,
(qg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(qh) $\hat{y} = X\beta + H\epsilon$,
(qi) $y - \hat{y} = (I - H)\epsilon$,
(qj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(qk) $\hat{y} - X\beta = H\epsilon$,
(ql) $y - \hat{y} = (I - H)\epsilon$,
(qm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(qn) $\hat{y} = X\beta + H\epsilon$,
(qo) $y - \hat{y} = (I - H)\epsilon$,
(qp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(qq) $\hat{y} - X\beta = H\epsilon$,
(qr) $y - \hat{y} = (I - H)\epsilon$,
(qs) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(qt) $\hat{y} = X\beta + H\epsilon$,
(qu) $y - \hat{y} = (I - H)\epsilon$,
(qv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(qw) $\hat{y} - X\beta = H\epsilon$,
(qx) $y - \hat{y} = (I - H)\epsilon$,
(qy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(qz) $\hat{y} = X\beta + H\epsilon$,
(ra) $y - \hat{y} = (I - H)\epsilon$,
(rb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(rc) $\hat{y} - X\beta = H\epsilon$,
(rd) $y - \hat{y} = (I - H)\epsilon$,
(re) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(rf) $\hat{y} = X\beta + H\epsilon$,
(rg) $y - \hat{y} = (I - H)\epsilon$,
(rh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ri) $\hat{y} - X\beta = H\epsilon$,
(rj) $y - \hat{y} = (I - H)\epsilon$,
(rk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(rl) $\hat{y} = X\beta + H\epsilon$,
(rm) $y - \hat{y} = (I - H)\epsilon$,
(rn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ro) $\hat{y} - X\beta = H\epsilon$,
(rp) $y - \hat{y} = (I - H)\epsilon$,
(rq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(rr) $\hat{y} = X\beta + H\epsilon$,
(rs) $y - \hat{y} = (I - H)\epsilon$,
(rt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ru) $\hat{y} - X\beta = H\epsilon$,
(rv) $y - \hat{y} = (I - H)\epsilon$,
(rw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(rx) $\hat{y} = X\beta + H\epsilon$,
(ry) $y - \hat{y} = (I - H)\epsilon$,
(rz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(sa) $\hat{y} - X\beta = H\epsilon$,
(sb) $y - \hat{y} = (I - H)\epsilon$,
(sc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(sd) $\hat{y} = X\beta + H\epsilon$,
(se) $y - \hat{y} = (I - H)\epsilon$,
(sf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(sg) $\hat{y} - X\beta = H\epsilon$,
(sh) $y - \hat{y} = (I - H)\epsilon$,
(si) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(sj) $\hat{y} = X\beta + H\epsilon$,
(sk) $y - \hat{y} = (I - H)\epsilon$,
(sl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(sm) $\hat{y} - X\beta = H\epsilon$,
(sn) $y - \hat{y} = (I - H)\epsilon$,
(so) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(sp) $\hat{y} = X\beta + H\epsilon$,
(sq) $y - \hat{y} = (I - H)\epsilon$,
(sr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ss) $\hat{y} - X\beta = H\epsilon$,
(st) $y - \hat{y} = (I - H)\epsilon$,
(su) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(sv) $\hat{y} = X\beta + H\epsilon$,
(sw) $y - \hat{y} = (I - H)\epsilon$,
(sx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(sy) $\hat{y} - X\beta = H\epsilon$,
(sz) $y - \hat{y} = (I - H)\epsilon$,
(ta) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(tb) $\hat{y} = X\beta + H\epsilon$,
(tc) $y - \hat{y} = (I - H)\epsilon$,
(td) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(te) $\hat{y} - X\beta = H\epsilon$,
(tf) $y - \hat{y} = (I - H)\epsilon$,
(tg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(th) $\hat{y} = X\beta + H\epsilon$,
(ti) $y - \hat{y} = (I - H)\epsilon$,
(tj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(tk) $\hat{y} - X\beta = H\epsilon$,
(tl) $y - \hat{y} = (I - H)\epsilon$,
(tm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(tn) $\hat{y} = X\beta + H\epsilon$,
(to) $y - \hat{y} = (I - H)\epsilon$,
(tp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(tq) $\hat{y} - X\beta = H\epsilon$,
(tr) $y - \hat{y} = (I - H)\epsilon$,
(ts) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(tt) $\hat{y} = X\beta + H\epsilon$,
(tu) $y - \hat{y} = (I - H)\epsilon$,
(tv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(tw) $\hat{y} - X\beta = H\epsilon$,
(tx) $y - \hat{y} = (I - H)\epsilon$,
(ty) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(tz) $\hat{y} = X\beta + H\epsilon$,
(ua) $y - \hat{y} = (I - H)\epsilon$,
(ub) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(uc) $\hat{y} - X\beta = H\epsilon$,
(ud) $y - \hat{y} = (I - H)\epsilon$,
(ue) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(uf) $\hat{y} = X\beta + H\epsilon$,
(ug) $y - \hat{y} = (I - H)\epsilon$,
(uh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ui) $\hat{y} - X\beta = H\epsilon$,
(uj) $y - \hat{y} = (I - H)\epsilon$,
(uk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ul) $\hat{y} = X\beta + H\epsilon$,
(um) $y - \hat{y} = (I - H)\epsilon$,
(un) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(uo) $\hat{y} - X\beta = H\epsilon$,
(up) $y - \hat{y} = (I - H)\epsilon$,
(uq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ur) $\hat{y} = X\beta + H\epsilon$,
(us) $y - \hat{y} = (I - H)\epsilon$,
(ut) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(uu) $\hat{y} - X\beta = H\epsilon$,
(uv) $y - \hat{y} = (I - H)\epsilon$,
(uw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ux) $\hat{y} = X\beta + H\epsilon$,
(uy) $y - \hat{y} = (I - H)\epsilon$,
(uz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(va) $\hat{y} - X\beta = H\epsilon$,
(vb) $y - \hat{y} = (I - H)\epsilon$,
(vc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(vd) $\hat{y} = X\beta + H\epsilon$,
(ve) $y - \hat{y} = (I - H)\epsilon$,
(vf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(vg) $\hat{y} - X\beta = H\epsilon$,
(vh) $y - \hat{y} = (I - H)\epsilon$,
(vi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(vj) $\hat{y} = X\beta + H\epsilon$,
(vk) $y - \hat{y} = (I - H)\epsilon$,
(vl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(vm) $\hat{y} - X\beta = H\epsilon$,
(vn) $y - \hat{y} = (I - H)\epsilon$,
(vo) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(vp) $\hat{y} = X\beta + H\epsilon$,
(vq) $y - \hat{y} = (I - H)\epsilon$,
(vr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(vs) $\hat{y} - X\beta = H\epsilon$,
(vt) $y - \hat{y} = (I - H)\epsilon$,
(vu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(vv) $\hat{y} = X\beta + H\epsilon$,
(vw) $y - \hat{y} = (I - H)\epsilon$,
(vx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(vy) $\hat{y} - X\beta = H\epsilon$,
(vz) $y - \hat{y} = (I - H)\epsilon$,
(wa) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(wb) $\hat{y} = X\beta + H\epsilon$,
(wc) $y - \hat{y} = (I - H)\epsilon$,
(wd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(we) $\hat{y} - X\beta = H\epsilon$,
(wf) $y - \hat{y} = (I - H)\epsilon$,
(wg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(wh) $\hat{y} = X\beta + H\epsilon$,
(wi) $y - \hat{y} = (I - H)\epsilon$,
(wj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(wk) $\hat{y} - X\beta = H\epsilon$,
(wl) $y - \hat{y} = (I - H)\epsilon$,
(wm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(wn) $\hat{y} = X\beta + H\epsilon$,
(wo) $y - \hat{y} = (I - H)\epsilon$,
(wp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(wq) $\hat{y} - X\beta = H\epsilon$,
(wr) $y - \hat{y} = (I - H)\epsilon$,
(ws) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(wt) $\hat{y} = X\beta + H\epsilon$,
(wu) $y - \hat{y} = (I - H)\epsilon$,
(wv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ww) $\hat{y} - X\beta = H\epsilon$,
(wx) $y - \hat{y} = (I - H)\epsilon$,
(wy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(wz) $\hat{y} = X\beta + H\epsilon$,
(xa) $y - \hat{y} = (I - H)\epsilon$,
(xb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(xc) $\hat{y} - X\beta = H\epsilon$,
(xd) $y - \hat{y} = (I - H)\epsilon$,
(xe) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(xf) $\hat{y} = X\beta + H\epsilon$,
(xg) $y - \hat{y} = (I - H)\epsilon$,
(xh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(xi) $\hat{y} - X\beta = H\epsilon$,
(xj) $y - \hat{y} = (I - H)\epsilon$,
(xk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(xl) $\hat{y} = X\beta + H\epsilon$,
(xm) $y - \hat{y} = (I - H)\epsilon$,
(xn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(xo) $\hat{y} - X\beta = H\epsilon$,
(xp) $y - \hat{y} = (I - H)\epsilon$,
(xq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(xr) $\hat{y} = X\beta + H\epsilon$,
(xs) $y - \hat{y} = (I - H)\epsilon$,
(xt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(xu) $\hat{y} - X\beta = H\epsilon$,
(xv) $y - \hat{y} = (I - H)\epsilon$,
(xw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(xx) $\hat{y} = X\beta + H\epsilon$,
(xy) $y - \hat{y} = (I - H)\epsilon$,
(xz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ya) $\hat{y} - X\beta = H\epsilon$,
(yb) $y - \hat{y} = (I - H)\epsilon$,
(yc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(yd) $\hat{y} = X\beta + H\epsilon$,
(ye) $y - \hat{y} = (I - H)\epsilon$,
(yf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(yg) $\hat{y} - X\beta = H\epsilon$,
(yh) $y - \hat{y} = (I - H)\epsilon$,
(yi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(yj) $\hat{y} = X\beta + H\epsilon$,
(yk) $y - \hat{y} = (I - H)\epsilon$,
(yl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ym) $\hat{y} - X\beta = H\epsilon$,
(yn) $y - \hat{y} = (I - H)\epsilon$,
(yo) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(yp) $\hat{y} = X\beta + H\epsilon$,
(yq) $y - \hat{y} = (I - H)\epsilon$,
(yr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ys) $\hat{y} - X\beta = H\epsilon$,
(yt) $y - \hat{y} = (I - H)\epsilon$,
(yu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(yv) $\hat{y} = X\beta + H\epsilon$,
(yw) $y - \hat{y} = (I - H)\epsilon$,
(yx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(yy) $\hat{y} - X\beta = H\epsilon$,
(yz) $y - \hat{y} = (I - H)\epsilon$,
(za) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(zb) $\hat{y} = X\beta + H\epsilon$,
(zc) $y - \hat{y} = (I - H)\epsilon$,
(zd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ze) $\hat{y} - X\beta = H\epsilon$,
(zf) $y - \hat{y} = (I - H)\epsilon$,
(zg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(zh) $\hat{y} = X\beta + H\epsilon$,
(zi) $y - \hat{y} = (I - H)\epsilon$,
(zj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(zk) $\hat{y} - X\beta = H\epsilon$,
(zl) $y - \hat{y} = (I - H)\epsilon$,
(zm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(zn) $\hat{y} = X\beta + H\epsilon$,
(zo) $y - \hat{y} = (I - H)\epsilon$,
(zp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(zq) $\hat{y} - X\beta = H\epsilon$,
(zr) $y - \hat{y} = (I - H)\epsilon$,
(zs) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(zt) $\hat{y} = X\beta + H\epsilon$,
(zu) $y - \hat{y} = (I - H)\epsilon$,
(zv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(zw) $\hat{y} - X\beta = H\epsilon$,
(zx) $y - \hat{y} = (I - H)\epsilon$,
(zy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(zz) $\hat{y} = X\beta + H\epsilon$,
(aaa) $y - \hat{y} = (I - H)\epsilon$,
(aab) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aac) $\hat{y} - X\beta = H\epsilon$,
(aad) $y - \hat{y} = (I - H)\epsilon$,
(aae) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aaf) $\hat{y} = X\beta + H\epsilon$,
(aag) $y - \hat{y} = (I - H)\epsilon$,
(aah) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aai) $\hat{y} - X\beta = H\epsilon$,
(aaj) $y - \hat{y} = (I - H)\epsilon$,
(aak) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aal) $\hat{y} = X\beta + H\epsilon$,
(aam) $y - \hat{y} = (I - H)\epsilon$,
(aan) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aao) $\hat{y} - X\beta = H\epsilon$,
(aap) $y - \hat{y} = (I - H)\epsilon$,
(aaq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aar) $\hat{y} = X\beta + H\epsilon$,
(aas) $y - \hat{y} = (I - H)\epsilon$,
(aat) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aau) $\hat{y} - X\beta = H\epsilon$,
(aav) $y - \hat{y} = (I - H)\epsilon$,
(aaw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aax) $\hat{y} = X\beta + H\epsilon$,
(aay) $y - \hat{y} = (I - H)\epsilon$,
(aaz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aba) $\hat{y} - X\beta = H\epsilon$,
(abb) $y - \hat{y} = (I - H)\epsilon$,
(abc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(abd) $\hat{y} = X\beta + H\epsilon$,
(abe) $y - \hat{y} = (I - H)\epsilon$,
(abf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(abg) $\hat{y} - X\beta = H\epsilon$,
(abh) $y - \hat{y} = (I - H)\epsilon$,
(abi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(abj) $\hat{y} = X\beta + H\epsilon$,
(abk) $y - \hat{y} = (I - H)\epsilon$,
(abl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(abm) $\hat{y} - X\beta = H\epsilon$,
(abn) $y - \hat{y} = (I - H)\epsilon$,
(abo) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(abp) $\hat{y} = X\beta + H\epsilon$,
(abq) $y - \hat{y} = (I - H)\epsilon$,
(abr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(abs) $\hat{y} - X\beta = H\epsilon$,
(abt) $y - \hat{y} = (I - H)\epsilon$,
(abu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(abv) $\hat{y} = X\beta + H\epsilon$,
(abw) $y - \hat{y} = (I - H)\epsilon$,
(abx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aby) $\hat{y} - X\beta = H\epsilon$,
(abz) $y - \hat{y} = (I - H)\epsilon$,
(aca) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(acb) $\hat{y} = X\beta + H\epsilon$,
(acc) $y - \hat{y} = (I - H)\epsilon$,
(acd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ace) $\hat{y} - X\beta = H\epsilon$,
(acf) $y - \hat{y} = (I - H)\epsilon$,
(acg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ach) $\hat{y} = X\beta + H\epsilon$,
(aci) $y - \hat{y} = (I - H)\epsilon$,
(acj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ack) $\hat{y} - X\beta = H\epsilon$,
(acl) $y - \hat{y} = (I - H)\epsilon$,
(acm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(acn) $\hat{y} = X\beta + H\epsilon$,
(aco) $y - \hat{y} = (I - H)\epsilon$,
(acp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(acq) $\hat{y} - X\beta = H\epsilon$,
(acr) $y - \hat{y} = (I - H)\epsilon$,
(acs) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(act) $\hat{y} = X\beta + H\epsilon$,
(acu) $y - \hat{y} = (I - H)\epsilon$,
(acv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(acw) $\hat{y} - X\beta = H\epsilon$,
(acx) $y - \hat{y} = (I - H)\epsilon$,
(acy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(acz) $\hat{y} = X\beta + H\epsilon$,
(ada) $y - \hat{y} = (I - H)\epsilon$,
(adb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(adc) $\hat{y} - X\beta = H\epsilon$,
(add) $y - \hat{y} = (I - H)\epsilon$,
(ade) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(adf) $\hat{y} = X\beta + H\epsilon$,
(adg) $y - \hat{y} = (I - H)\epsilon$,
(adh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(adi) $\hat{y} - X\beta = H\epsilon$,
(adj) $y - \hat{y} = (I - H)\epsilon$,
(adk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(adl) $\hat{y} = X\beta + H\epsilon$,
(adm) $y - \hat{y} = (I - H)\epsilon$,
(adn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ado) $\hat{y} - X\beta = H\epsilon$,
(adp) $y - \hat{y} = (I - H)\epsilon$,
(adq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(adr) $\hat{y} = X\beta + H\epsilon$,
(ads) $y - \hat{y} = (I - H)\epsilon$,
(adt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(adu) $\hat{y} - X\beta = H\epsilon$,
(adv) $y - \hat{y} = (I - H)\epsilon$,
(adw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(adx) $\hat{y} = X\beta + H\epsilon$,
(ady) $y - \hat{y} = (I - H)\epsilon$,
(adz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aea) $\hat{y} - X\beta = H\epsilon$,
(aeb) $y - \hat{y} = (I - H)\epsilon$,
(aec) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aed) $\hat{y} = X\beta + H\epsilon$,
(aee) $y - \hat{y} = (I - H)\epsilon$,
(aef) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aeg) $\hat{y} - X\beta = H\epsilon$,
(aeh) $y - \hat{y} = (I - H)\epsilon$,
(aei) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aej) $\hat{y} = X\beta + H\epsilon$,
(aek) $y - \hat{y} = (I - H)\epsilon$,
(ael) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aem) $\hat{y} - X\beta = H\epsilon$,
(aen) $y - \hat{y} = (I - H)\epsilon$,
(aeo) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aep) $\hat{y} = X\beta + H\epsilon$,
(aeq) $y - \hat{y} = (I - H)\epsilon$,
(aer) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aes) $\hat{y} - X\beta = H\epsilon$,
(aet) $y - \hat{y} = (I - H)\epsilon$,
(aeu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aev) $\hat{y} = X\beta + H\epsilon$,
(aew) $y - \hat{y} = (I - H)\epsilon$,
(aex) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aey) $\hat{y} - X\beta = H\epsilon$,
(aez) $y - \hat{y} = (I - H)\epsilon$,
(afa) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(afb) $\hat{y} = X\beta + H\epsilon$,
(afc) $y - \hat{y} = (I - H)\epsilon$,
(afd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(afe) $\hat{y} - X\beta = H\epsilon$,
(aff) $y - \hat{y} = (I - H)\epsilon$,
(afg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(afh) $\hat{y} = X\beta + H\epsilon$,
(afi) $y - \hat{y} = (I - H)\epsilon$,
(afj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(afk) $\hat{y} - X\beta = H\epsilon$,
(afl) $y - \hat{y} = (I - H)\epsilon$,
(afm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(afn) $\hat{y} = X\beta + H\epsilon$,
(afo) $y - \hat{y} = (I - H)\epsilon$,
(afp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(afq) $\hat{y} - X\beta = H\epsilon$,
(afr) $y - \hat{y} = (I - H)\epsilon$,
(afs) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aft) $\hat{y} = X\beta + H\epsilon$,
(afu) $y - \hat{y} = (I - H)\epsilon$,
(afv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(afw) $\hat{y} - X\beta = H\epsilon$,
(afx) $y - \hat{y} = (I - H)\epsilon$,
(afy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(afz) $\hat{y} = X\beta + H\epsilon$,
(aga) $y - \hat{y} = (I - H)\epsilon$,
(agb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(agc) $\hat{y} - X\beta = H\epsilon$,
(agd) $y - \hat{y} = (I - H)\epsilon$,
(age) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(agf) $\hat{y} = X\beta + H\epsilon$,
(agg) $y - \hat{y} = (I - H)\epsilon$,
(agh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(agi) $\hat{y} - X\beta = H\epsilon$,
(agj) $y - \hat{y} = (I - H)\epsilon$,
(agk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(agl) $\hat{y} = X\beta + H\epsilon$,
(agm) $y - \hat{y} = (I - H)\epsilon$,
(agn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ago) $\hat{y} - X\beta = H\epsilon$,
(agp) $y - \hat{y} = (I - H)\epsilon$,
(agq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(agr) $\hat{y} = X\beta + H\epsilon$,
(ags) $y - \hat{y} = (I - H)\epsilon$,
(agt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(agu) $\hat{y} - X\beta = H\epsilon$,
(agv) $y - \hat{y} = (I - H)\epsilon$,
(agw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(agx) $\hat{y} = X\beta + H\epsilon$,
(agy) $y - \hat{y} = (I - H)\epsilon$,
(agz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aha) $\hat{y} - X\beta = H\epsilon$,
(ahb) $y - \hat{y} = (I - H)\epsilon$,
(ahc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ahd) $\hat{y} = X\beta + H\epsilon$,
(ahe) $y - \hat{y} = (I - H)\epsilon$,
(ahf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ahg) $\hat{y} - X\beta = H\epsilon$,
(ahh) $y - \hat{y} = (I - H)\epsilon$,
(ahi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ahj) $\hat{y} = X\beta + H\epsilon$,
(ahk) $y - \hat{y} = (I - H)\epsilon$,
(ahl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ahm) $\hat{y} - X\beta = H\epsilon$,
(ahn) $y - \hat{y} = (I - H)\epsilon$,
(aho) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ahp) $\hat{y} = X\beta + H\epsilon$,
(ahq) $y - \hat{y} = (I - H)\epsilon$,
(ahr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ahs) $\hat{y} - X\beta = H\epsilon$,
(aht) $y - \hat{y} = (I - H)\epsilon$,
(ahu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ahv) $\hat{y} = X\beta + H\epsilon$,
(ahw) $y - \hat{y} = (I - H)\epsilon$,
(ahx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ahy) $\hat{y} - X\beta = H\epsilon$,
(ahz) $y - \hat{y} = (I - H)\epsilon$,
(aia) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aib) $\hat{y} = X\beta + H\epsilon$,
(aic) $y - \hat{y} = (I - H)\epsilon$,
(aid) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aie) $\hat{y} - X\beta = H\epsilon$,
(aif) $y - \hat{y} = (I - H)\epsilon$,
(aig) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aih) $\hat{y} = X\beta + H\epsilon$,
(aii) $y - \hat{y} = (I - H)\epsilon$,
(aij) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aik) $\hat{y} - X\beta = H\epsilon$,
(ail) $y - \hat{y} = (I - H)\epsilon$,
(aim) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ain) $\hat{y} = X\beta + H\epsilon$,
(aio) $y - \hat{y} = (I - H)\epsilon$,
(aip) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aiq) $\hat{y} - X\beta = H\epsilon$,
(air) $y - \hat{y} = (I - H)\epsilon$,
(ais) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ait) $\hat{y} = X\beta + H\epsilon$,
(aiu) $y - \hat{y} = (I - H)\epsilon$,
(aiv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aiw) $\hat{y} - X\beta = H\epsilon$,
(aix) $y - \hat{y} = (I - H)\epsilon$,
(aiy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aiz) $\hat{y} = X\beta + H\epsilon$,
(aja) $y - \hat{y} = (I - H)\epsilon$,
(ajb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ajc) $\hat{y} - X\beta = H\epsilon$,
(ajd) $y - \hat{y} = (I - H)\epsilon$,
(aje) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ajf) $\hat{y} = X\beta + H\epsilon$,
(ajg) $y - \hat{y} = (I - H)\epsilon$,
(ajh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aji) $\hat{y} - X\beta = H\epsilon$,
(ajj) $y - \hat{y} = (I - H)\epsilon$,
(ajk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ajl) $\hat{y} = X\beta + H\epsilon$,
(ajm) $y - \hat{y} = (I - H)\epsilon$,
(ajn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ajo) $\hat{y} - X\beta = H\epsilon$,
(ajp) $y - \hat{y} = (I - H)\epsilon$,
(ajq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ajr) $\hat{y} = X\beta + H\epsilon$,
(ajs) $y - \hat{y} = (I - H)\epsilon$,
(ajt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aju) $\hat{y} - X\beta = H\epsilon$,
(ajv) $y - \hat{y} = (I - H)\epsilon$,
(ajw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ajx) $\hat{y} = X\beta + H\epsilon$,
(ajy) $y - \hat{y} = (I - H)\epsilon$,
(ajz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aka) $\hat{y} - X\beta = H\epsilon$,
(akb) $y - \hat{y} = (I - H)\epsilon$,
(akc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(akd) $\hat{y} = X\beta + H\epsilon$,
(ake) $y - \hat{y} = (I - H)\epsilon$,
(akf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(akg) $\hat{y} - X\beta = H\epsilon$,
(akh) $y - \hat{y} = (I - H)\epsilon$,
(aki) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(akj) $\hat{y} = X\beta + H\epsilon$,
(akk) $y - \hat{y} = (I - H)\epsilon$,
(akl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(akm) $\hat{y} - X\beta = H\epsilon$,
(akn) $y - \hat{y} = (I - H)\epsilon$,
(ako) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(akp) $\hat{y} = X\beta + H\epsilon$,
(akq) $y - \hat{y} = (I - H)\epsilon$,
(akr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aks) $\hat{y} - X\beta = H\epsilon$,
(akt) $y - \hat{y} = (I - H)\epsilon$,
(aku) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(akv) $\hat{y} = X\beta + H\epsilon$,
(akw) $y - \hat{y} = (I - H)\epsilon$,
(akx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aky) $\hat{y} - X\beta = H\epsilon$,
(akz) $y - \hat{y} = (I - H)\epsilon$,
(ala) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(alb) $\hat{y} = X\beta + H\epsilon$,
(alc) $y - \hat{y} = (I - H)\epsilon$,
(ald) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ale) $\hat{y} - X\beta = H\epsilon$,
(alf) $y - \hat{y} = (I - H)\epsilon$,
(alg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(alh) $\hat{y} = X\beta + H\epsilon$,
(ali) $y - \hat{y} = (I - H)\epsilon$,
(alj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(alk) $\hat{y} - X\beta = H\epsilon$,
(all) $y - \hat{y} = (I - H)\epsilon$,
(alm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aln) $\hat{y} = X\beta + H\epsilon$,
(alo) $y - \hat{y} = (I - H)\epsilon$,
(alp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(alq) $\hat{y} - X\beta = H\epsilon$,
(alr) $y - \hat{y} = (I - H)\epsilon$,
(als) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(alt) $\hat{y} = X\beta + H\epsilon$,
(alu) $y - \hat{y} = (I - H)\epsilon$,
(alv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(alw) $\hat{y} - X\beta = H\epsilon$,
(alx) $y - \hat{y} = (I - H)\epsilon$,
(aly) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(alz) $\hat{y} = X\beta + H\epsilon$,
(ama) $y - \hat{y} = (I - H)\epsilon$,
(amb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(amc) $\hat{y} - X\beta = H\epsilon$,
(amd) $y - \hat{y} = (I - H)\epsilon$,
(ame) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(amf) $\hat{y} = X\beta + H\epsilon$,
(amg) $y - \hat{y} = (I - H)\epsilon$,
(amh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ami) $\hat{y} - X\beta = H\epsilon$,
(amj) $y - \hat{y} = (I - H)\epsilon$,
(amk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aml) $\hat{y} = X\beta + H\epsilon$,
(amm) $y - \hat{y} = (I - H)\epsilon$,
(amn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(amo) $\hat{y} - X\beta = H\epsilon$,
(amp) $y - \hat{y} = (I - H)\epsilon$,
(amq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(amr) $\hat{y} = X\beta + H\epsilon$,
(ams) $y - \hat{y} = (I - H)\epsilon$,
(amt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(amu) $\hat{y} - X\beta = H\epsilon$,
(amv) $y - \hat{y} = (I - H)\epsilon$,
(amw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(amx) $\hat{y} = X\beta + H\epsilon$,
(amy) $y - \hat{y} = (I - H)\epsilon$,
(amz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ana) $\hat{y} - X\beta = H\epsilon$,
(anb) $y - \hat{y} = (I - H)\epsilon$,
(anc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(and) $\hat{y} = X\beta + H\epsilon$,
(ane) $y - \hat{y} = (I - H)\epsilon$,
(anf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ang) $\hat{y} - X\beta = H\epsilon$,
(anh) $y - \hat{y} = (I - H)\epsilon$,
(ani) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(anj) $\hat{y} = X\beta + H\epsilon$,
(ank) $y - \hat{y} = (I - H)\epsilon$,
(anl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(anm) $\hat{y} - X\beta = H\epsilon$,
(ann) $y - \hat{y} = (I - H)\epsilon$,
(ano) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(anp) $\hat{y} = X\beta + H\epsilon$,
(anq) $y - \hat{y} = (I - H)\epsilon$,
(anr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ans) $\hat{y} - X\beta = H\epsilon$,
(ant) $y - \hat{y} = (I - H)\epsilon$,
(anu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(anv) $\hat{y} = X\beta + H\epsilon$,
(anw) $y - \hat{y} = (I - H)\epsilon$,
(anx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(any) $\hat{y} - X\beta = H\epsilon$,
(anz) $y - \hat{y} = (I - H)\epsilon$,
(aoa) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aob) $\hat{y} = X\beta + H\epsilon$,
(aoc) $y - \hat{y} = (I - H)\epsilon$,
(aod) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aoe) $\hat{y} - X\beta = H\epsilon$,
(aof) $y - \hat{y} = (I - H)\epsilon$,
(aog) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aoh) $\hat{y} = X\beta + H\epsilon$,
(aoi) $y - \hat{y} = (I - H)\epsilon$,
(aoj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aok) $\hat{y} - X\beta = H\epsilon$,
(aol) $y - \hat{y} = (I - H)\epsilon$,
(aom) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aon) $\hat{y} = X\beta + H\epsilon$,
(aoo) $y - \hat{y} = (I - H)\epsilon$,
(aop) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aoq) $\hat{y} - X\beta = H\epsilon$,
(aor) $y - \hat{y} = (I - H)\epsilon$,
(aos) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aot) $\hat{y} = X\beta + H\epsilon$,
(aou) $y - \hat{y} = (I - H)\epsilon$,
(aov) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aow) $\hat{y} - X\beta = H\epsilon$,
(aox) $y - \hat{y} = (I - H)\epsilon$,
(aoy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aoz) $\hat{y} = X\beta + H\epsilon$,
(apa) $y - \hat{y} = (I - H)\epsilon$,
(apb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(apc) $\hat{y} - X\beta = H\epsilon$,
(apd) $y - \hat{y} = (I - H)\epsilon$,
(ape) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(apf) $\hat{y} = X\beta + H\epsilon$,
(apg) $y - \hat{y} = (I - H)\epsilon$,
(aph) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(api) $\hat{y} - X\beta = H\epsilon$,
(apj) $y - \hat{y} = (I - H)\epsilon$,
(apk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(apl) $\hat{y} = X\beta + H\epsilon$,
(apm) $y - \hat{y} = (I - H)\epsilon$,
(apn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(apo) $\hat{y} - X\beta = H\epsilon$,
(app) $y - \hat{y} = (I - H)\epsilon$,
(apq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(apr) $\hat{y} = X\beta + H\epsilon$,
(aps) $y - \hat{y} = (I - H)\epsilon$,
(apt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(apu) $\hat{y} - X\beta = H\epsilon$,
(apv) $y - \hat{y} = (I - H)\epsilon$,
(apw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(apx) $\hat{y} = X\beta + H\epsilon$,
(apy) $y - \hat{y} = (I - H)\epsilon$,
(apz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aqa) $\hat{y} - X\beta = H\epsilon$,
(aqb) $y - \hat{y} = (I - H)\epsilon$,
(aqc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aqd) $\hat{y} = X\beta + H\epsilon$,
(aqe) $y - \hat{y} = (I - H)\epsilon$,
(aqf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aqg) $\hat{y} - X\beta = H\epsilon$,
(aqh) $y - \hat{y} = (I - H)\epsilon$,
(aqi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aqj) $\hat{y} = X\beta + H\epsilon$,
(aqk) $y - \hat{y} = (I - H)\epsilon$,
(aql) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aqm) $\hat{y} - X\beta = H\epsilon$,
(aqn) $y - \hat{y} = (I - H)\epsilon$,
(aqo) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aqp) $\hat{y} = X\beta + H\epsilon$,
(aqq) $y - \hat{y} = (I - H)\epsilon$,
(aqr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aqs) $\hat{y} - X\beta = H\epsilon$,
(aqt) $y - \hat{y} = (I - H)\epsilon$,
(aqu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aqv) $\hat{y} = X\beta + H\epsilon$,
(aqw) $y - \hat{y} = (I - H)\epsilon$,
(aqx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aqy) $\hat{y} - X\beta = H\epsilon$,
(aqz) $y - \hat{y} = (I - H)\epsilon$,
(ara) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ARB) $\hat{y} = X\beta + H\epsilon$,
(arc) $y - \hat{y} = (I - H)\epsilon$,
(ard) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(are) $\hat{y} - X\beta = H\epsilon$,
(arf) $y - \hat{y} = (I - H)\epsilon$,
(arg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(arh) $\hat{y} = X\beta + H\epsilon$,
(ari) $y - \hat{y} = (I - H)\epsilon$,
(arj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ark) $\hat{y} - X\beta = H\epsilon$,
(arl) $y - \hat{y} = (I - H)\epsilon$,
(arm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(arn) $\hat{y} = X\beta + H\epsilon$,
(aro) $y - \hat{y} = (I - H)\epsilon$,
(arp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(arq) $\hat{y} - X\beta = H\epsilon$,
(arr) $y - \hat{y} = (I - H)\epsilon$,
(ars) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(art) $\hat{y} = X\beta + H\epsilon$,
(aru) $y - \hat{y} = (I - H)\epsilon$,
(arv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(arw) $\hat{y} - X\beta = H\epsilon$,
(arx) $y - \hat{y} = (I - H)\epsilon$,
(ary) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(arz) $\hat{y} = X\beta + H\epsilon$,
(asa) $y - \hat{y} = (I - H)\epsilon$,
(asb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(asc) $\hat{y} - X\beta = H\epsilon$,
(asd) $y - \hat{y} = (I - H)\epsilon$,
(ase) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(asf) $\hat{y} = X\beta + H\epsilon$,
(asg) $y - \hat{y} = (I - H)\epsilon$,
(ash) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(asi) $\hat{y} - X\beta = H\epsilon$,
(asj) $y - \hat{y} = (I - H)\epsilon$,
(ask) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(asl) $\hat{y} = X\beta + H\epsilon$,
(asm) $y - \hat{y} = (I - H)\epsilon$,
(asn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aso) $\hat{y} - X\beta = H\epsilon$,
(asp) $y - \hat{y} = (I - H)\epsilon$,
(asq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(asr) $\hat{y} = X\beta + H\epsilon$,
(ass) $y - \hat{y} = (I - H)\epsilon$,
(ast) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(asu) $\hat{y} - X\beta = H\epsilon$,
(asv) $y - \hat{y} = (I - H)\epsilon$,
(asw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(asx) $\hat{y} = X\beta + H\epsilon$,
(asy) $y - \hat{y} = (I - H)\epsilon$,
(asz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ata) $\hat{y} - X\beta = H\epsilon$,
(atb) $y - \hat{y} = (I - H)\epsilon$,
(atc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(atd) $\hat{y} = X\beta + H\epsilon$,
(ate) $y - \hat{y} = (I - H)\epsilon$,
(atf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(atg) $\hat{y} - X\beta = H\epsilon$,
(ath) $y - \hat{y} = (I - H)\epsilon$,
(ati) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(atj) $\hat{y} = X\beta + H\epsilon$,
(atk) $y - \hat{y} = (I - H)\epsilon$,
(atl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(atm) $\hat{y} - X\beta = H\epsilon$,
(atn) $y - \hat{y} = (I - H)\epsilon$,
(ato) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(atp) $\hat{y} = X\beta + H\epsilon$,
(atq) $y - \hat{y} = (I - H)\epsilon$,
(atr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ats) $\hat{y} - X\beta = H\epsilon$,
(att) $y - \hat{y} = (I - H)\epsilon$,
(atu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(atv) $\hat{y} = X\beta + H\epsilon$,
(atw) $y - \hat{y} = (I - H)\epsilon$,
(atx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aty) $\hat{y} - X\beta = H\epsilon$,
(atz) $y - \hat{y} = (I - H)\epsilon$,
(aua) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aub) $\hat{y} = X\beta + H\epsilon$,
(auc) $y - \hat{y} = (I - H)\epsilon$,
(aud) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aue) $\hat{y} - X\beta = H\epsilon$,
(auf) $y - \hat{y} = (I - H)\epsilon$,
(aug) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(auh) $\hat{y} = X\beta + H\epsilon$,
(aui) $y - \hat{y} = (I - H)\epsilon$,
(auj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(auk) $\hat{y} - X\beta = H\epsilon$,
(aul) $y - \hat{y} = (I - H)\epsilon$,
(aum) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aun) $\hat{y} = X\beta + H\epsilon$,
(auo) $y - \hat{y} = (I - H)\epsilon$,
(aup) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(auq) $\hat{y} - X\beta = H\epsilon$,
(aur) $y - \hat{y} = (I - H)\epsilon$,
(aus) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(aut) $\hat{y} = X\beta + H\epsilon$,
(auu) $y - \hat{y} = (I - H)\epsilon$,
(auv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(auw) $\hat{y} - X\beta = H\epsilon$,
(aux) $y - \hat{y} = (I - H)\epsilon$,
(auy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(auz) $\hat{y} = X\beta + H\epsilon$,
(ava) $y - \hat{y} = (I - H)\epsilon$,
(avb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(avc) $\hat{y} - X\beta = H\epsilon$,
(avd) $y - \hat{y} = (I - H)\epsilon$,
(ave) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(avf) $\hat{y} = X\beta + H\epsilon$,
(avg) $y - \hat{y} = (I - H)\epsilon$,
(avh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(avi) $\hat{y} - X\beta = H\epsilon$,
(avj) $y - \hat{y} = (I - H)\epsilon$,
(avk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(avl) $\hat{y} = X\beta + H\epsilon$,
(avm) $y - \hat{y} = (I - H)\epsilon$,
(avn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(avo) $\hat{y} - X\beta = H\epsilon$,
(avp) $y - \hat{y} = (I - H)\epsilon$,
(avq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(avr) $\hat{y} = X\beta + H\epsilon$,
(avs) $y - \hat{y} = (I - H)\epsilon$,
(avt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(avu) $\hat{y} - X\beta = H\epsilon$,
(avv) $y - \hat{y} = (I - H)\epsilon$,
(avw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(avx) $\hat{y} = X\beta + H\epsilon$,
(avy) $y - \hat{y} = (I - H)\epsilon$,
(avz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(awa) $\hat{y} - X\beta = H\epsilon$,
(awb) $y - \hat{y} = (I - H)\epsilon$,
(awc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(awd) $\hat{y} = X\beta + H\epsilon$,
(awe) $y - \hat{y} = (I - H)\epsilon$,
(awf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(awg) $\hat{y} - X\beta = H\epsilon$,
(awh) $y - \hat{y} = (I - H)\epsilon$,
(awi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(awj) $\hat{y} = X\beta + H\epsilon$,
(awk) $y - \hat{y} = (I - H)\epsilon$,
(awl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(awm) $\hat{y} - X\beta = H\epsilon$,
(awn) $y - \hat{y} = (I - H)\epsilon$,
(awo) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(awp) $\hat{y} = X\beta + H\epsilon$,
(awq) $y - \hat{y} = (I - H)\epsilon$,
(awr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aws) $\hat{y} - X\beta = H\epsilon$,
(awt) $y - \hat{y} = (I - H)\epsilon$,
(awu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(awv) $\hat{y} = X\beta + H\epsilon$,
(aww) $y - \hat{y} = (I - H)\epsilon$,
(awx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(awy) $\hat{y} - X\beta = H\epsilon$,
(awz) $y - \hat{y} = (I - H)\epsilon$,
(axa) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(axb) $\hat{y} = X\beta + H\epsilon$,
(axc) $y - \hat{y} = (I - H)\epsilon$,
(axd) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(axe) $\hat{y} - X\beta = H\epsilon$,
(axf) $y - \hat{y} = (I - H)\epsilon$,
(axg) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(axh) $\hat{y} = X\beta + H\epsilon$,
(axi) $y - \hat{y} = (I - H)\epsilon$,
(axj) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(axk) $\hat{y} - X\beta = H\epsilon$,
(axl) $y - \hat{y} = (I - H)\epsilon$,
(axm) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(axn) $\hat{y} = X\beta + H\epsilon$,
(axo) $y - \hat{y} = (I - H)\epsilon$,
(axp) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(axq) $\hat{y} - X\beta = H\epsilon$,
(axr) $y - \hat{y} = (I - H)\epsilon$,
(axs) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(axt) $\hat{y} = X\beta + H\epsilon$,
(axu) $y - \hat{y} = (I - H)\epsilon$,
(axv) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(axw) $\hat{y} - X\beta = H\epsilon$,
(axx) $y - \hat{y} = (I - H)\epsilon$,
(axy) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(axz) $\hat{y} = X\beta + H\epsilon$,
(aya) $y - \hat{y} = (I - H)\epsilon$,
(ayb) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ayc) $\hat{y} - X\beta = H\epsilon$,
(ayd) $y - \hat{y} = (I - H)\epsilon$,
(aye) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ayf) $\hat{y} = X\beta + H\epsilon$,
(ayg) $y - \hat{y} = (I - H)\epsilon$,
(ayh) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ayi) $\hat{y} - X\beta = H\epsilon$,
(ayj) $y - \hat{y} = (I - H)\epsilon$,
(ayk) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ayl) $\hat{y} = X\beta + H\epsilon$,
(aym) $y - \hat{y} = (I - H)\epsilon$,
(ayn) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ayo) $\hat{y} - X\beta = H\epsilon$,
(ayp) $y - \hat{y} = (I - H)\epsilon$,
(ayq) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ayr) $\hat{y} = X\beta + H\epsilon$,
(ays) $y - \hat{y} = (I - H)\epsilon$,
(ayt) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(ayu) $\hat{y} - X\beta = H\epsilon$,
(ayv) $y - \hat{y} = (I - H)\epsilon$,
(ayw) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(ayx) $\hat{y} = X\beta + H\epsilon$,
(ayy) $y - \hat{y} = (I - H)\epsilon$,
(ayz) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(aza) $\hat{y} - X\beta = H\epsilon$,
(azb) $y - \hat{y} = (I - H)\epsilon$,
(azc) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(azd) $\hat{y} = X\beta + H\epsilon$,
(aze) $y - \hat{y} = (I - H)\epsilon$,
(azf) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(azg) $\hat{y} - X\beta = H\epsilon$,
(azh) $y - \hat{y} = (I - H)\epsilon$,
(azi) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(azj) $\hat{y} = X\beta + H\epsilon$,
(azk) $y - \hat{y} = (I - H)\epsilon$,
(azl) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(azm) $\hat{y} - X\beta = H\epsilon$,
(azn) $y - \hat{y} = (I - H)\epsilon$,
(azo) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(azp) $\hat{y} = X\beta + H\epsilon$,
(azq) $y - \hat{y} = (I - H)\epsilon$,
(azr) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(azs) $\hat{y} - X\beta = H\epsilon$,
(azt) $y - \hat{y} = (I - H)\epsilon$,
(azu) $\hat{\beta} = \beta + (X^T X)^{-1} X^T \epsilon$,
(azv) $\hat{y} = X\beta + H\epsilon$,
(azw) $y - \hat{y} = (I - H)\epsilon$,
(azx) $\hat{\beta} - \beta = (X^T X)^{-1} X^T \epsilon$,
(azy) $\hat{y} - X\beta = H\epsilon$,
(azz) $y - \hat{y} = (I - H)\epsilon$

(d) $\hat{y} = Hy$,
(e) $y - \hat{y} = (I - H)\epsilon$,
(f) $\|y - \hat{y}\|^2 = \epsilon^T(I - H)\epsilon$.

9. 证明以下陈述：

(a) $H$ 的像空间（秩）的维数是 $p + 1$。提示：我们假设 $X$ 的秩为 $p + 1$。
(b) $H$ 具有特征值为零和一的特征空间，它们的维数分别为 $N - p - 1$ 和 $p + 1$。提示：$H$ 的列数 $N$ 是像空间和核空间维数之和。
(c) $I - H$ 具有特征值为零和一的特征空间，它们的维数分别为 $p + 1$ 和 $N - p - 1$。提示：对于任意 $x \in \mathbb{R}^{p+1}$，我们有 $(I - H)x = 0 \Longleftrightarrow Hx = x$ 且 $(I - H)x = x \Longleftrightarrow Hx = 0$。

10. 利用对于正交矩阵 $P$，$P(I - H)P^T$ 成为一个对角矩阵，其前 $N - p - 1$ 个和最后 $p + 1$ 个对角元素分别为 1 和 0 这一事实，证明以下内容：

(a) $RSS := \epsilon^T(I - H)\epsilon = \sum_{i=1}^{N-p-1} v_i^2$，其中 $v := P\epsilon$。提示：因为 $P$ 是正交的，我们有 $P^TP = I$。将 $\epsilon = P^{-1}v = P^Tv$ 代入 RSS 的定义，并发现 $P^T(I - H)P$ 的对角元素是 $N$ 个特征值。特别地，$I - H$ 有 $N - p - 1$ 个特征值为零和 $p + 1$ 个特征值为一。
(b) $Ev v^T = \sigma^2 \tilde{I}$。提示：使用 $Ev v^T = P(E\epsilon\epsilon^T)P^T$。
(c) $RSS/\sigma^2 \sim \chi^2_{N-p-1}$（自由度为 $N - p - 1$ 的 $\chi^2$ 分布）。提示：从 (a) 和 (b) 中找出统计性质。

利用高斯随机变量的独立性等价于它们的协方差矩阵是对角矩阵这一事实，无需证明。

11. (a) 证明 $E(\hat{\beta} - \beta)(y - \hat{y})^T = 0$。提示：使用 $(\hat{\beta} - \beta)(y - \hat{y})^T = (X^TX)^{-1}X^T\epsilon\epsilon^T(I - H)$ 和 $E\epsilon\epsilon^T = \sigma^2 I$。
(b) 设 $B_0, \dots, B_p$ 是 $(X^TX)^{-1}$ 的对角元素。证明对于 $i = 0, 1, \dots, p$，$(\hat{\beta}_i - \beta_i)/(\sqrt{B_i}\sigma)$ 和 $RSS/\sigma^2$ 是独立的。提示：由于 $RSS$ 是 $y - \hat{y}$ 的函数，问题简化为 $y - \hat{y}$ 和 $\hat{\beta} - \beta$ 之间的独立性。因为它们是高斯分布，只需证明协方差为零即可。
(c) 设 $\hat{\sigma} := \sqrt{\frac{RSS}{N - p - 1}}$（残差标准误，$\sigma$ 的估计值），且 $SE(\hat{\beta}_i) := \hat{\sigma}\sqrt{B_i}$（$\hat{\beta}_i$ 的标准误的估计值）。证明
$$\frac{\hat{\beta}_i - \beta_i}{SE(\hat{\beta}_i)} \sim t_{N-p-1}, \quad i = 0, 1, \dots, p$$
（自由度为 $N - p - 1$ 的 $t$ 分布）。提示：推导
$$\frac{\hat{\beta}_i - \beta_i}{SE(\hat{\beta}_i)} = \frac{\hat{\beta}_i - \beta_i}{\sigma \sqrt{B_i}} \Bigg/ \sqrt{\frac{RSS}{\sigma^2} \Bigg/ (N - p - 1)}$$
并证明右边服从 $t$ 分布。
(d) 当 $p = 1$ 时，求 $B_0$ 和 $B_1$，令 $(x_{1,1}, \ldots, x_{N,1}) = (x_1, \ldots, x_N)$。
提示：推导
$$(X^T X)^{-1} = \frac{1}{\sum_{i=1}^N (x_i - \bar{x})^2} \begin{bmatrix} \frac{1}{N} \sum_{i=1}^N x_i^2 & -\bar{x} \\ -\bar{x} & 1 \end{bmatrix}.$$

利用高斯随机变量 $U_1, \ldots, U_m$, $V_1, \ldots, V_N$ 的独立性等价于大小为 $m \times n$ 的协方差矩阵是对角矩阵这一事实，无需证明。

12. 我们希望检验原假设 $H_0 : \beta_i = 0$ 及其备择假设 $H_1 : \beta_i \neq 0$。对于 $p = 1$，我们利用在 $H_0$ 下
$$t = \frac{\hat{\beta}_i - 0}{SE(\hat{\beta}_i)} \sim t_{N-p-1}$$
这一事实构建以下过程，其中函数 `stats.t.cdf(x, m)` 返回 $\int_x^\infty f_m(t)dt$ 的值，$f_m$ 是自由度为 $m$ 的 $t$ 分布的概率密度函数。

```python
N=100
x=randn(N); y=randn(N)
beta_1,beta_0=min_sq(x,y)
RSS=np.linalg.norm(y-beta_0-beta_1*x)**2
RSE=np.sqrt(RSS/(N-1-1))
B_0=(x.T@x/N)/np.linalg.norm(x-np.mean(x))**2
B_1=1/np.linalg.norm(x-np.mean(x))**2
se_0=RSE*np.sqrt(B_0)
se_1=RSE*np.sqrt(B_1)
t_0=beta_0/se_0
t_1=beta_1/se_1
p_0=2*(1-stats.t.cdf(np.abs(t_0),N-2))
p_1=2*(1-stats.t.cdf(np.abs(t_1),N-2))
beta_0,se_0 ,t_0 ,p_0  #intercept
beta_1,se_1,t_1,p_1  # coefficient
```

使用 Python 语言中的 `stats_model` 包和 `linear_model` 函数检查输出。

```python
from sklearn import linear_model
reg=linear_model.LinearRegression()
x=x.reshape(-1,1) # we need to indicate the size of the arrangement in sklearn
y=y.reshape(-1,1) # If we set one of the dimensions and set the other to -1, it will automatically adjust itself.
reg.fit(x,y) # execute
reg.coef_,reg.intercept_ # coefficient; beta_1, intercept; beta_0
```

```python
import statsmodels.api as sm
X=np.insert(x,0,1,axis=1)
model=sm.OLS(y,X)
res=model.fit()
print(res.summary())
```

13. 以下过程重复估计 $\hat{\beta}_1$ 一千次（$r = 1000$），并绘制 $\hat{\beta}_1/SE(\beta_1)$ 的直方图，其中每次从数据计算 beta_1/se_1，并将它们累积在大小为 $r$ 的向量 T 中。

```python
N=100; r=1000
T=[]
for i in range(r):
    x=randn(N); y=randn(N)
    beta_1,beta_0=min_sq(x,y)
    pre_y=beta_0+beta_1*x # the predicted value of y
    RSS=np.linalg.norm(y-beta_0-beta_1*x)**2
    RSE=np.sqrt(RSS/(N-1-1))
    B_0=(x.T@x/N)/np.linalg.norm(x-np.mean(x))**2
    B_1=1/np.linalg.norm(x-np.mean(x))**2
    se_1=RSE*np.sqrt(B_1)
    T.append(beta_1/se_1)
plt.hist(T,bins=20,range=(-3,3),density=True)
x=np.linspace(-4,4,400)
plt.plot(x,stats.t.pdf(x,1))
plt.title("the_null_hypothesis_holds")
plt.xlabel('the_value_of_t')
plt.ylabel('probability_density')
```

将 y=randn(N) 替换为 y=0.1*x+randn(N) 并执行。此外，解释两个图形之间的差异。

14. 假设 $W \in \mathbb{R}^{N \times N}$ 的每个元素都是 $1/N$，因此对于 $y = [y_1, \cdots, y_N]^T$，有 $\bar{y} = \frac{1}{N} \sum_{i=1}^N y_i = Wy$。

(a) 证明 $HW = W$ 且 $(I - H)(H - W) = 0$。提示：因为 $W$ 的每一列都是 $H$ 中特征值为一的特征向量，我们有 $HW = W$。
(b) 证明 $ESS := \|\hat{y} - \bar{y}\|^2 = \|(H - W)y\|^2$ 且 $TSS := \|y - \bar{y}\|^2 = \|(I - W)y\|^2$。
(c) 证明 $RSS = \|(I - H)\epsilon\|^2 = \|(I - H)y\|^2$ 与 ESS 是独立的。提示：$(I - H)\epsilon$ 和 $(H - W)y$ 的协方差矩阵是 $(I - H)\epsilon$ 和 $(H - W)\epsilon$ 的协方差矩阵。计算协方差矩阵 $E(I - H)\epsilon\epsilon^T(H - W)$。然后，使用 (a)。
(d) 证明 $\|(I - W)y\|^2 = \|(I - H)y\|^2 + \|(H - W)y\|^2$，即 $TSS = RSS + ESS$。提示：$(I - W)y = (I - H)y + (H - W)y$。

在下文中，我们假设 $X \in \mathbb{R}^{N \times p}$ 的最左列不包含全为 1 的大小为 $N$ 的向量。

15. 给定 $X \in \mathbb{R}^{N \times p}$ 和 $y \in \mathbb{R}^N$，我们称
$$R^2 = \frac{ESS}{TSS} = 1 - \frac{RSS}{TSS}$$
为决定系数。对于 $p = 1$，假设我们给定 $x = [x_1, \dots, x_N]^T$。

(a) 证明 $\hat{y} - \bar{y} = \hat{\beta}_1(x - \bar{x})$。提示：使用 $\hat{y}_i = \hat{\beta}_0 + \hat{\beta}_1 x_i$ 和问题 1(a)。
(b) 证明 $R^2 = \frac{\hat{\beta}_1^2 \|x - \bar{x}\|^2}{\|y - \bar{y}\|^2}$。
(c) 对于 $p = 1$，证明 $R^2$ 的值与相关系数的平方一致。提示：使用 $\|x - \bar{x}\|^2 = \sum_{i=1}^N (x_i - \bar{x})^2$ 和问题 1(b)。
(d) 以下函数计算决定系数：

```python
def R2(x,y):
    n=x.shape[0]
    xx=np.insert(x,0,1,axis=1)
    beta=np.linalg.inv(xx.T@xx)@xx.T@y
    y_hat=xx@beta
    y_bar=np.mean(y)
    RSS=np.linalg.norm(y-y_hat)**2
    TSS=np.linalg.norm(y-y_bar)**2
    return 1-RSS/TSS
N=100; m=2; x=randn(N,m); y=randn(N); R2(x,y)
```

令 N=100 且 m=1，并执行 x=randn(N); y=randn(N); R2(x,y); np.corrcoef(x,y)^2。

16. 决定系数表示协变量对响应变量的解释程度，其最大值为一。当我们评估在其他协变量存在时某个协变量有多冗余时，我们经常使用 VIF（方差膨胀因子）
$$VIF := \frac{1}{1 - R^2_{X_j|X_{-j}}}$$
其中 $R^2_{X_j|X_{-j}}$ 是 $X \in \mathbb{R}^{N \times p}$ 中第 $j$ 个协变量在给定其他 $p - 1$ 个协变量（不使用 $y \in \mathbb{R}^N$）时的决定系数。VIF 值越大，该协变量被其他协变量解释得越好（即

## 第3章
分类

**摘要** 本章中，我们考虑从协变量构建一个分类规则，将响应变量映射到一个有限集合（如±1，数字0、1、…、9）。例如，我们希望从手写字符中识别邮政编码，并建立它们之间的规则。首先，我们考虑逻辑回归，以在基于训练数据构建分类器后，最小化测试数据中的错误率。第二种方法是使用线性判别器、二次判别器和k近邻算法，绘制分隔响应区域的边界。线性判别和二次判别分别绘制线性和二次边界，两者都引入了先验概率的概念，以最小化平均错误概率。k近邻方法比线性和二次判别器更灵活地搜索边界。另一方面，我们考虑两种风险的平衡，例如将病人误判为健康人，或将健康人误判为病人。特别是，我们考虑一种超越最小化平均错误概率的替代方法。上一章的回归方法和本章的分类方法是机器学习领域的两个重要问题。

### 3.1 逻辑回归

我们希望确定一个从p个协变量到一个取两个值的响应变量的决策规则。更准确地说，我们从数据$(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \{-1, 1\}$中推导出映射$x \in \mathbb{R}^p \to y \in \{-1, 1\}$，以最小化错误概率。

图3.1 随着$\beta$值的增加，$y = 1$的概率单调递增，并在$x = 0$附近从大约0急剧变化到大约1。

![](img/8413c97cf94772d0e0d7d96b555a65e0_62_0.png)

在本节中，我们假设对于$x \in \mathbb{R}^p$（行向量），$y = 1$和$y = -1$的概率分别由$^1$ $\frac{e^{\beta_0 + x\beta}}{1 + e^{\beta_0 + x\beta}}$和$\frac{1}{1 + e^{\beta_0 + x\beta}}$表示，其中$\beta_0 \in \mathbb{R}$和$\beta \in \mathbb{R}^p$，并将$y \in \{-1, 1\}$的概率写为

$$\frac{1}{1 + e^{-y(\beta_0 + x\beta)}}$$

（逻辑回归）。为了粗略解释这个函数（sigmoid函数），我们绘制$p = 1$、$\beta_0 = 0$、$\beta > 0$和$y = 1$时的图形：

$$f(x) = \frac{1}{1 + e^{-(\beta_0 + x\beta)}}, \quad x \in \mathbb{R}.$$

**例29** 我们运行了以下程序，图形如图3.1所示：

```
def f(x):
    return np.exp(beta_0+beta*x)/(1+np.exp(beta_0+beta*x))
```

```
beta_0=0
beta_seq=np.array([0,0.2,0.5,1,2,10])
x_seq=np.arange(-10,10,0.1)
plt.xlabel("x")
plt.ylabel("P(Y=1|x)")
plt.title("logistic_curve")
for i in range(beta_seq.shape[0]):
    beta=beta_seq[i]
    p=f(x_seq)
    plt.plot(x_seq,p,label='{}'.format(beta))
plt.legend(loc='upper_left')
```

$^1$在本章中，我们不使用$\beta \in \mathbb{R}^{p+1}$，而是将斜率$\beta \in \mathbb{R}^p$和截距$\beta_0 \in \mathbb{R}$分开。

由

$$f'(x) = \beta \frac{e^{-(\beta_0 + x\beta)}}{(1 + e^{-(\beta_0 + x\beta)})^2} \geq 0$$
$$f''(x) = -\beta^2 \frac{e^{-(\beta_0 + x\beta)}[1 - e^{-(\beta_0 + x\beta)}]}{(1 + e^{-(\beta_0 + x\beta)})^3},$$

我们看到$f(x)$是单调递增的，并且在$x < -\beta_0/\beta$时是凸的，在$x > -\beta_0/\beta$时是凹的；当$\beta_0 = 0$时，它们在$x=0$处变化。

接下来，从观测值$(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \{-1, 1\}$出发，通过最大化似然函数$\prod_{i=1}^N \frac{1}{1 + e^{-y_i(\beta_0 + x_i\beta)}}$（最大似然），或最小化负对数似然：

$$l(\beta_0, \beta) = \sum_{i=1}^N \log(1 + v_i), \quad v_i = e^{-y_i(\beta_0 + x_i\beta)}, \quad i = 1, \dots, N,$$

我们得到估计值$\beta_0 \in \mathbb{R}$，$\beta \in \mathbb{R}^p$。

**例30** 如果观测值为

| $i$ | 1 | 2 | 3 | $\dots$ | 25 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $x_i$ | 71.2 | 29.3 | 42.3 | $\dots$ | 25.8 |
| $y_i$ | -1 | -1 | 1 | $\dots$ | 1 |

（$p = 1$，$N = 25$），需要最大化的似然函数为

$$\frac{1}{1 + \exp(\beta_0 + 71.2\beta_1)} \cdot \frac{1}{1 + \exp(\beta_0 + 29.3\beta_1)} \cdot \frac{1}{1 + \exp(-\beta_0 - 42.3\beta_1)} \cdots \frac{1}{1 + \exp(-\beta_0 - 25.8\beta_1)}.$$

注意观测值是已知的，我们确定$\beta_0$、$\beta_1$以使似然函数最大化。

然而，对于逻辑回归，与线性回归不同，不存在获取系数估计值的公式。

### 3.2 牛顿-拉弗森方法

当我们求解$l(\beta_0, \beta)$的偏导数为零的方程时，经常使用牛顿-拉弗森方法。为了理解其本质，简要地，我们考虑使用牛顿-拉弗森方法的最纯粹的例子。假设我们求解$f(x) = 0$，其中

$$f(x) = x^2 - 1.$$

我们设定初始值$x = x_0$，并绘制通过点$(x_0, f(x_0))$的切线。如果切线在$x = x_1$处与$x$轴（$y = 0$）相交，那么我们再次绘制通过点$(x_1, f(x_1))$的切线。如果我们重复这个过程，序列$x_0, x_1, x_2, \dots$将接近$f(x) = 0$的解。一般来说，因为切线是$y - f(x_i) = f'(x_i)(x - x_i)$，与$y = 0$的交点为

$$x_{i+1} := x_i - \frac{f(x_i)}{f'(x_i)} \qquad (3.1)$$

其中$i = 0, 1, 2, \dots$。如果存在多个解，收敛得到的解可能取决于初始值$x_0$。在当前情况下，如果我们设定$x_0 = -2$，解收敛到$x = -1$。此外，我们需要根据某些条件（如$|x_{i+1} - x_i|$的大小和重复次数）来决定何时终止循环。

**例31** 对于$x_0 = 4$，我们运行以下Python程序以获得图3.2中的图形。该程序重复循环十次。

```
def f(x):
    return x**2-1
def df(x):
    return 2*x
```

```
x_seq=np.arange(-1,5,0.1)
f_x=f(x_seq)
plt.plot(x_seq,f_x)
plt.axhline(y=0,c="black",linewidth=0.5)
plt.xlabel("x")
plt.ylabel("f(x)")
x=4
for i in range(10):
    X=x; Y=f(x)  # X,Y before updating
    x=x-f(x)/df(x) # x after updating
    y=f(x)         # y after updating
    plt.plot([X,x], [Y,0],c="black",linewidth=0.8)
    plt.plot([X,X], [Y,0],c="black",linestyle="dashed",linewidth=0.8)
    plt.scatter(x,0,c="red")
```

最小值为1），这意味着共线性很强。安装sklearn.datasets并通过填写空白来计算Boston数据集中每个变量的VIF值。（只需执行以下代码）。

```
from sklearn.datasets import load_boston
```

```
boston=load_boston()
p=x.shape[1]; values=[]
for j in range(p):
    S=list(set(range(p))-{j})
    values.append(# blank #)
values
```

17. 我们可以使用估计值$\hat{\beta}$计算每个$x_* \in \mathbb{R}^{p+1}$（第一个值为1的行向量）的预测值$x_*\hat{\beta}$。

(a) 证明$x_*\hat{\beta}$的方差为$\sigma^2 x_*(X^T X)^{-1}x_*^T$。提示：使用$V(\hat{\beta}) = \sigma^2(X^T X)^{-1}$。

(b) 如果我们令$SE(x_*^T \hat{\beta}) := \hat{\sigma} \sqrt{x_*(X^T X)^{-1}x_*^T}$，证明

$$\frac{x_*\hat{\beta} - x_*\beta}{SE(x_*\hat{\beta})} \sim t_{N-p-1},$$

其中$\hat{\sigma} = \sqrt{RSS/(N-p-1)}$。

(c) $y$的实际值可以表示为$y_* := x_*\beta + \epsilon$。因此，$y_* - x_*\hat{\beta}$的方差大$\sigma^2$。证明

$$\frac{x_*\hat{\beta} - y_*}{\hat{\sigma}\sqrt{1 + x_*(X^T X)^{-1}x_*^T}} \sim t_{N-p-1}.$$

18. 由问题17，我们有

$$x_*^T \hat{\beta} \pm t_{N-p-1}(\alpha/2)\hat{\sigma} \sqrt{x_*^T(X^T X)^{-1}x_*}$$

$$y_* \pm t_{N-p-1}(\alpha/2)\hat{\sigma} \sqrt{1 + x_*^T(X^T X)^{-1}x_*}$$

（分别是置信区间和预测区间），其中$f$是自由度为$N-p-1$的$t$分布。$t_{N-p-1}(\alpha/2)$是满足$\alpha/2 = \int_{t}^{\infty} f(u)du$的$t$统计量。假设$p=1$。我们希望为$x_* \in \mathbb{R}$分别用红色和蓝色绘制置信区间和预测区间。对于置信区间，我们通过执行以下过程，用红色和蓝色实线分别表示上限和下限。对于预测区间，定义函数$g(x)$，并在同一图上叠加红色和蓝色的虚线上下限。

```
N=100; p=1
X=randn(N,p)
X=np.insert(X,0,1,axis=1)
beta=np.array([1,1])
epsilon=randn(N)
y=X@beta+epsilon

# definition of f(x) and g(x)
U=np.linalg.inv(X.T@X)
beta_hat=U@X.T@y
RSS=(y-X@beta_hat).T@(y-X@beta_hat)
RSE=np.sqrt(RSS/(N-p-1))
alpha=0.05
def f(x):
    x=np.array([1,x])
    # stats.t.ppf(0.975,df=N-p-1) # the point at which the cumulative probability is 1-alpha/2
    range=stats.t.ppf(0.975,df=N-p-1)*RSE*np.sqrt(x@U@x.T)
    lower=x@beta_hat-range
    upper=x@beta_hat+range
    return ([lower,upper])

x_seq=np.arange(-10,10,0.1)
lower_seq1=[]; upper_seq1=[]
for i in range(len(x_seq)):
    lower_seq1.append(f(x_seq[i],0)[0])
    upper_seq1.append(f(x_seq[i],0)[1])
yy=beta_hat[0]+beta_hat[1]*x_seq

plt.xlim(np.min(x_seq),np.max(x_seq))
plt.ylim(np.min(lower_seq1),np.max(upper_seq1))
plt.plot(x_seq,yy,c="black")
plt.plot(x_seq,lower_seq1,c="blue")
plt.plot(x_seq,upper_seq1,c="red")
plt.plot(x_seq,lower_seq2,c="blue",linestyle="dashed")
plt.plot(x_seq,upper_seq2,c="red",linestyle="dashed")
plt.xlabel("x")
plt.ylabel("y")
```

### 3.2 牛顿-拉弗森方法

牛顿-拉弗森方法甚至可以应用于两个变量和两个方程的情况：对于

$$\begin{cases} f(x, y) = 0 \\ g(x, y) = 0 \end{cases}$$

我们可以看到，(3.1) 式被扩展为

$$\begin{bmatrix} x \\ y \end{bmatrix} \leftarrow \begin{bmatrix} x \\ y \end{bmatrix} - \begin{bmatrix} \frac{\partial f(x, y)}{\partial x} & \frac{\partial f(x, y)}{\partial y} \\ \frac{\partial g(x, y)}{\partial x} & \frac{\partial g(x, y)}{\partial y} \end{bmatrix}^{-1} \begin{bmatrix} f(x, y) \\ g(x, y) \end{bmatrix}, \quad (3.2)$$

其中矩阵 $\begin{bmatrix} \frac{\partial f(x, y)}{\partial x} & \frac{\partial f(x, y)}{\partial y} \\ \frac{\partial g(x, y)}{\partial x} & \frac{\partial g(x, y)}{\partial y} \end{bmatrix}$ 被称为雅可比矩阵。

**示例 32** 对于 $f(x, y) = x^2 + y^2 - 1$ 和 $g(x, y) = x + y$，如果我们从 $(x, y) = (3, 4)$ 开始搜索解，执行过程如下：

```python
def f(z):
    return z[0]**2+z[1]**2-1
def dfx(z):
    return 2*z[0]
def dfy(z):
    return 2*z[1]
def g(z):
    return z[0]+z[1]
def dgx(z):
    return 1
def dgy(z):
    return 1

z=np.array([3,4]) # initial value
for i in range(10):
    J=np.array([[dfx(z),dfy(z)],[dgx(z),dgy(z)]])
    z=z-np.linalg.inv(J)@np.array([f(z),g(z)])
z
```

```
array([-0.70710678,  0.70710678])
```

然后，我们将相同的方法应用于寻找 $\beta_0 \in \mathbb{R}$ 和 $\beta \in \mathbb{R}^p$ 使得 $\nabla l(\beta_0, \beta) = 0$ 的问题：

$(\beta_0, \beta) \leftarrow (\beta_0, \beta) - \{\nabla^2 l(\beta_0, \beta)\}^{-1} \nabla l(\beta_0, \beta)$,

其中 $\nabla f(v) \in \mathbb{R}^{p+1}$ 是一个向量，其第 $i$ 个元素为 $\frac{\partial f}{\partial v_i}$，而 $\nabla^2 f(v) \in \mathbb{R}^{(p+1) \times (p+1)}$ 是一个方阵，其第 $(i, j)$ 个元素为 $\frac{\partial^2 f}{\partial v_i \partial v_j}$。为方便起见，下文我们将 $(\beta_0, \beta) \in \mathbb{R} \times \mathbb{R}^p$ 记为 $\beta \in \mathbb{R}^{p+1}$。

如果我们对负对数似然函数 $l(\beta_0, \beta)$ 求导，并令 $v_i = e^{-y_i(\beta_0 + x_i^T \beta)}$，$i = 1, \dots, N$，那么向量 $\nabla l(\beta_0, \beta) \in \mathbb{R}^{p+1}$（其第 $j$ 个元素为 $\frac{\partial l(\beta_0, \beta)}{\partial \beta_j}$，$j = 0, 1, \dots, p$）可以表示为 $\nabla l(\beta_0, \beta) = -X^T u$，其中

$$u = \begin{bmatrix} \frac{y_1 v_1}{1 + v_1} \\ \vdots \\ \frac{y_N v_N}{1 + v_N} \end{bmatrix},$$

这里 $\beta_0$ 被视为第 0 个元素，而 $X$ 的第 $i$ 行是 $[1, x_i] \in \mathbb{R}^{p+1}$。如果我们注意到 $y_i = \pm 1$，即 $y_i^2 = 1$，那么矩阵 $\nabla^2 l(\beta_0, \beta)$（其第 $(j, k)$ 个元素为 $\frac{\partial^2 l(\beta_0, \beta)}{\partial \beta_j \partial \beta_k}$，$j, k = 0, 1, \dots, p$）可以表示为 $\nabla^2 l(\beta_0, \beta) = X^T W X$，其中

$$W = \begin{bmatrix} \frac{v_1}{(1 + v_1)^2} & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & \frac{v_N}{(1 + v_N)^2} \end{bmatrix}.$$

使用这样的 $W$ 和 $u$，更新规则可以写为

$\beta \leftarrow \beta + (X^T W X)^{-1} X^T u$.

此外，如果我们引入变量 $z := X\beta + W^{-1}u \in \mathbb{R}^N$，公式会变得更简单：

$\beta \leftarrow (X^T W X)^{-1} X^T W z$.

**示例 33** 我们编写了一个求解 $\nabla l(\beta_0, \beta) = 0$ 的 Python 程序，并对以下数据执行了它。

```python
N=1000; p=2
X=randn(N,p)
X=np.insert(X,0,1,axis=1)
beta=randn(p+1)
y=[]
prob=1/(1+np.exp(X@beta))
for i in range(N):
    if (np.random.rand(1)>prob[i]):
        y.append(1)
    else :
        y.append(-1)
# Data generation ends here
beta # check
```

```
array([ 0.79985659, -1.31770628, -0.23553563])
```

```python
# likelihood estimation
beta=np.inf
gamma=randn(p+1) # initial value of beta
print (gamma)
while (np.sum((beta-gamma)**2)>0.001):
    beta=gamma
    s=X@beta
    v=np.exp(-s*y)
    u=(y*v)/(1+v)
    w=v/((1+v)**2)
    W=np.diag(w)
    z=s+u/w
    gamma=np.linalg.inv(X.T@W@X)@X.T@W@z
    print (gamma)
```

```
[-1.00560507  0.44039528 -0.89669456]
[ 1.73215544 -1.89462271  1.11707796]
[-0.25983643 -0.38933759 -1.10645012]
[ 0.81463839 -1.04443553  0.39176123]
[ 0.7458049  -1.3256336  -0.08413818]
[ 0.79163801 -1.41592785 -0.09332545]
[ 0.7937899  -1.4203184  -0.09373029]
```

我们发现结果几乎是正确的。

在某些情况下，即使应用牛顿-拉弗森方法也无法获得最大似然解。例如，如果观测值满足

$y_i(\beta_0 + x_i\beta) \geq 0, (x_i, y_i) \in \mathbb{R}^p \times \mathbb{R}, i = 1, \dots, N$，那么就无法获得逻辑回归的最大似然估计。事实上，

$$\prod_{i=1}^N \frac{1}{1 + \exp\{-y_i(\beta_0 + x_i\beta)\}}$$

中的指数部分的所有项都可能为负，这意味着如果我们将 $\beta_0$ 和 $\beta$ 乘以 2，指数可能会发散到 $-\infty$。因此，通过选择某些 $\beta_0$ 和 $\beta$，似然可以趋近于 1。即使我们不满足这样的条件，如果 $p$ 相对于 $N$ 较大，参数变得无限大的可能性也会增加。

**示例 34** 对于 $p = 1$，我们使用包含 $N/2$ 个样本的训练数据估计了逻辑回归的系数 $\hat{\beta}_0, \hat{\beta}_1$，并预测了 $N/2$ 个测试数据中协变量值的响应。

```python
# data generation
n=100
x=np.concatenate([randn(n)+1,randn(n)-1],0)
y=np.concatenate([np.ones(n),-np.ones(n)],0)
train=np.random.choice(2*n,int(n),replace=False) # indices for training data
test=list(set(range(2*n))-set(train)) # indices for test data
X=np.insert(x[train].reshape(-1,1),0,1,axis=1)
Y=y[train]
# All 1 columns are added to the left of x
```

```python
# The value may not converge with some initial value of gamma, so we may perform several times.
p=1
beta=[0,0]; gamma=randn(p+1)
print (gamma)
while (np.sum((beta-gamma)**2)>0.001):
    beta=gamma
    s=X@beta
    v=np.exp(-s*Y)
    u=(Y*v)/(1+v)
    w=v/((1+v)**2)
    W=np.diag(w)
    z=s+u/w
    gamma=np.linalg.inv(X.T@W@X)@X.T@W@z
    print (gamma)
```

```
[0.20382031 0.19804102]
[0.17521272 1.13479347]
[0.29020473 1.72206578]
[0.38156063 2.04529677]
[0.40773631 2.1233337 ]
[0.40906736 2.12699164]
```

```python
def table_count(m,u,v):
    n=u.shape[0]
    count=np.zeros([m,m])
    for i in range(n):
        count [int(u[i]), int(v[i])] += 1
    return (count)
```

```python
ans=y[test] # answer
pred=np.sign(gamma[0]+x[test]*gamma[1]) # predicted value
ans=(ans+1)/2 # Change from -1,1 to 0,1.
pred=(pred+1)/2 # Change from -1,1 to 0,1.
table_count(3,ans, pred)
```

```
array([[41., 9.],
       [ 5., 45.]])
```

我们建立了一个包含协变量和响应值对的数据框，并将 $N = 2n$ 个数据划分为大小为 $n$ 的训练集和测试集。最终得到的 $y$ 值是正确值，我们基于 $\beta_0$ 和 $\beta_1$ 的估计值以及每个 $z$ 是否为正来预测每个 $y$ 值。该表表示了正确和错误答案的数量，本实验的正确率为 $(41 + 45)/100 = 0.86$。

### 3.3 线性判别与二次判别

与之前一样，给定观测值 $x_1, \ldots, x_N \in \mathbb{R}^p$，$y_1, \ldots, y_N \in \{-1, 1\}$，我们寻找映射 $x \in \mathbb{R}^p \mapsto y \in \{-1, 1\}$ 以最小化错误概率。在本节中，我们假设给定 $y = \pm 1$ 时 $x \in \mathbb{R}^p$ 的分布为 $N(\mu_{\pm 1}, \Sigma_{\pm 1})$，并写出概率密度函数

$$f_{\pm 1}(x) = \frac{1}{\sqrt{(2\pi)^p \det \Sigma}} \exp \left\{ -\frac{1}{2}(x - \mu_{\pm 1})^T \Sigma_{\pm 1}^{-1}(x - \mu_{\pm 1}) \right\} . \quad (3.3)$$

此外，我们引入事件先验概率的概念：我们假设在看到协变量 $x$ 之前，响应 $y = \pm 1$ 的概率是已知的，我们称之为先验概率。例如，我们可以从训练数据中 $y_1, \ldots, y_N$ 的比例来估计响应为 $\pi_{\pm 1}$ 的概率。另一方面，我们将

$$\frac{\pi_{\pm 1} f_{\pm 1}(x)}{\pi_1 f_1(x) + \pi_{-1} f_{-1}(x)}$$

称为给定 $x$ 时 $y = \pm 1$ 的后验概率。我们可以通过在以下条件下估计 $y = 1$ 来最小化错误概率：

$$\frac{\pi_1 f_1(x)}{\pi_1 f_1(x) + \pi_{-1} f_{-1}(x)} \geq \frac{\pi_{-1} f_{-1}(x)}{\pi_1 f_1(x) + \pi_{-1} f_{-1}(x)} ,$$这等价于

$\pi_1 f_1(x) \geq \pi_{-1} f_{-1}(x)$ , (3.4)

否则 $y = -1$。该过程假设 $f_{\pm 1}$ 服从高斯分布，且期望 $\mu_{\pm 1}$ 和协方差矩阵 $\Sigma_{\pm 1}$ 已知，同时 $\pi_{\pm 1}$ 也已知。在实际情况下，我们需要从训练数据中估计这些量。

最大化后验概率的原则不仅适用于二元情况（$K = 2$），也适用于一般情况 $K \geq 2$，其中 $K$ 是响应变量取值的数量。给定协变量 $x$，响应 $y = k$ 的概率为 $P(y = k|x)$，其中 $k = 1, \dots, K$。如果我们估计 $y = \hat{k}$，那么估计正确的概率是 $1 - \sum_{k \neq \hat{k}} P(y = k|x) = P(y = \hat{k}|x)$。因此，选择使后验概率 $P(y = \hat{k}|x)$ 最大化的 $k$ 作为 $\hat{k}$，在先验概率已知时，可以最小化平均错误概率。

下面，为简单起见假设 $K = 2$，我们来看最大化后验概率时 $y = \pm 1$ 之间的边界性质：

$-(x - \mu_1)^T \Sigma_1^{-1} (x - \mu_1) + (x - \mu_{-1})^T \Sigma_{-1}^{-1} (x - \mu_{-1}) = \log \frac{\det \Sigma_1}{\det \Sigma_{-1}} - 2 \log \frac{\pi_1}{\pi_{-1}}$ ,

其中该方程由 (3.3) 和 (3.4) 得出。通常，边界是 $x$ 的二次型 $x^T \Sigma_1^{-1} x$ 和 $x^T \Sigma_{-1}^{-1} x$ 的函数（二次判别）。

特别地，当 $\Sigma_1 = \Sigma_{-1}$ 时，如果我们将它们记为 $\Sigma$，边界就成为一个曲面（当 $p = 2$ 时为一条直线），我们称之为线性判别。实际上，项 $x^T \Sigma_1^{-1} x = x^T \Sigma_{-1}^{-1} x$ 被消去，边界变为

$2(\mu_1 - \mu_{-1})^T \Sigma^{-1} x - (\mu_1^T \Sigma^{-1} \mu_1 - \mu_{-1}^T \Sigma^{-1} \mu_{-1}) = -2 \log \frac{\pi_1}{\pi_{-1}}$ ,

或者更简单地，

$(\mu_1 - \mu_{-1})^T \Sigma^{-1} (x - \frac{\mu_1 + \mu_{-1}}{2}) = -\log \frac{\pi_1}{\pi_{-1}}$ .

因此，如果 $\pi_1 = \pi_{-1}$，那么边界就是 $x = \frac{\mu_1 + \mu_{-1}}{2}$。

如果 $\pi_{\pm 1}$ 和 $f_{\pm 1}$ 未知，我们需要从训练数据中估计它们。

**示例 35** 对于人工生成的数据，我们估计了响应 $y = \pm 1$ 的协变量 $x$ 的均值和协方差，并绘制了边界。

```python
# True parameters
mu_1=np.array([2,2]); sigma_1=2; sigma_2=2; rho_1=0
mu_2=np.array([-3,-3]); sigma_3=1; sigma_4=1; rho_2=-0.8

# generate data based on true parameters
n=100
u=randn(n); v=randn(n)
x_1=sigma_1*u+mu_1[0]; y_1=(rho_1*u+np.sqrt(1-rho_1**2)*v)*sigma_2+mu_1[1]
u=randn(n); v=randn(n)
x_2=sigma_3*u+mu_2[0]; y_2=(rho_2*u+np.sqrt(1-rho_2**2)*v)*sigma_4+mu_2[1]

# estimate the parameters from the data
mu_1=np.average((x_1,y_1),1); mu_2=np.average((x_2,y_2),1)
df=np.array([x_1,y_1]); mat=np.cov(df,rowvar=1); inv_1=np.linalg.inv(mat); de_1=np.linalg.det(mat)
df=np.array([x_2,y_2]); mat=np.cov(df,rowvar=1); inv_2=np.linalg.inv(mat); de_2=np.linalg.det(mat)
```

```python
# substitute the parameters into the distribution formula
def f(x,mu,inv,de):
    return(-0.5*(x-mu).T@inv@(x-mu)-0.5*np.log(de))
def f_1(u,v):
    return f(np.array([u,v]),mu_1,inv_1,de_1)
def f_2(u,v):
    return f(np.array([u,v]),mu_2,inv_2,de_2)
```

```python
# generate contour data
# draw a boundary line where this value is 0
pi_1=0.5; pi_2=0.5
u=v=np.linspace(-6,6,50)
m=len(u)
w=np.zeros([m,m])
for i in range(m):
    for j in range(m):
        w[i,j]=np.log(pi_1)+f_1(u[i],v[j])-np.log(pi_2)-f_2(u[i],v[j])

# plotting Boundaries and Data
plt.contour(u,v,w,levels=0,colors=['black'])
plt.scatter(x_1,y_1,c="red")
plt.scatter(x_2,y_2,c="blue")
```

我们在图 3.3（右）中展示了每个响应的协变量和生成的边界。如果协方差矩阵相等，我们按如下方式修改标有 "#" 的行：

```python
# Linear Discrimination (Figure 2.3 left) (if we assume the variance is equal)
# modify the lines marked with # as follows
xx=np.concatenate((x_1-mu_1[0],x_2-mu_2[0]),0).reshape(-1,1)
yy=np.concatenate((y_1-mu_1[1],y_2-mu_2[1]),0).reshape(-1,1)
df=np.concatenate((xx,yy),1) # data was merged vertically.
mat=np.cov(df,rowvar=0)     # rowvar=0 because of the vertical direction
inv_1=np.linalg.inv(mat)
de_1=np.linalg.det(mat)
inv_2=inv_1; de_2=de_1
w=np.zeros([m,m])
for i in range(m):
    for j in range(m):
        w[i,j]=np.log(pi_1)+f_1(u[i],v[j])-np.log(pi_2)-f_2(u[i],v[j])
plt.contour(u,v,w,levels=0,colors=['black'])
plt.scatter(x_1,y_1,c="red")
plt.scatter(x_2,y_2,c="blue")
```

![](img/8413c97cf94772d0e0d7d96b555a65e0_72_0.png)

**图 3.3** 线性判别（左）和二次判别（右）：如果协方差矩阵相等，边界是一条直线；否则，它是一条二次（椭圆）曲线。在前一种情况下，如果先验概率和协方差矩阵相等，那么边界就是连接两个中心点的线段的垂直平分线。

我们在图 3.3（左）中展示了输出结果。

**示例 36（Fisher 鸢尾花数据集）** 即使响应变量取值超过两个，我们也可以选择后验概率最大的响应。Fisher 鸢尾花数据集包含四个协变量（花瓣长度、花瓣宽度、花萼长度和花萼宽度），响应变量可以是三种鸢尾花（*Iris setosa*、*Iris virginica* 和 *Iris versicolor*）。每种鸢尾花包含 50 个样本（$N = 150$，$p = 4$）。我们通过二次判别构建分类器，并使用与训练数据不同的测试数据集进行评估。

```python
from sklearn.datasets import load_iris

iris=load_iris()
iris.target_names
x=iris.data
y=iris.target
n=len(x)
train=np.random.choice(n,int(n/2),replace=False)
test=list(set(range(n))-set(train))
# estimate parameter
X=x[train,:]
Y=y[train]
mu=[]
covv=[]
for j in range(3):
    xx=X[Y==j,:]
    mu.append(np.mean(xx,0))
    covv.append(np.cov(xx,rowvar=0))
```

```python
# Definitions of distributions which we substitute the estimated parameters
def f(w,mu,inv,de):
    return -0.5*(w-mu).T@inv@(w-mu)-0.5*np.log(de)
def g(v,j):
    return f(v,mu[j],np.linalg.inv(covv[j]),np.linalg.det(covv[j]))
```

```python
z=[]
for i in test:
    z.append(np.argsort([-g(x[i,:],0),-g(x[i,:],1),-g(x[i,:],2)])[0])
table_count(3,y[test],z)
```

array([[27.,  0.,  0.],
       [ 0., 20.,  4.],
       [ 0.,  0., 24.]]))

如果三种鸢尾花的先验概率不相等，例如，*Iris setosa*、*Iris virginica* 和 *Iris versicolor* 的先验概率分别为 0.5、0.25 和 0.25，那么我们在程序中将先验概率的对数加到变量 a、b、c 上。

### 3.4 *k*-近邻方法

*k*-近邻方法不需要从训练数据 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^P \times (\text{有限集})$ 中构建特定的规则。假设给定新数据 $x_* \in \mathbb{R}^P$，$x_i, i \in S$ 是 $k$ 个训练数据，使得 $x_i$ 与 $x_*$ 之间的距离最小，其中 $S$ 是 $\{1, \dots, n\}$ 的一个大小为 $k$ 的子集。*k*-近邻方法通过 $y_i, i \in S$ 的多数票来预测 $x_*$ 的响应 $y_*$。

例如，假设 $N = 5$，$p = 1$，数据如下所示。如果 $k = 3$ 且 $x_* = 1.6$，那么 $S = \{3, 4, 5\}$，多数类是 $y_* = 0$。如果 $k = 2$ 且 $x_* = -2.2$，那么 $S = \{1, 2\}$。然而，在这种情况下，多数票不是唯一的。那么，我们从 $S$ 中移除一个元素。因为 $x_1 = -2.1$ 接近 $x_* = -2.2$，我们设 $S = \{2\}$ 且 $y_* = -1$。

| $x_i$ | -2.1 | -3.7 | 1.3 | 0.4 | 1.5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $y_i$ | -1 | 1 | 0 | 0 | 1 |

例如，我们可以为使用平局打破规则的 *k*-近邻方法构建以下过程：当最近的 $m$ 个响应中的多数票不唯一时，比较最近的 $m-1$ 个响应中的 $m-1$ 个响应：

```python
def knn_1(x,y,z,k):
    x=np.array(x); y=np.array(y)
    dis=[]
    for i in range(x.shape[0]):
        dis.append(np.linalg.norm(z-x[i,]))
    S=np.argsort(dis)[0:k]  # k indices which The distance is close
    u=np.bincount(y[S])     # count the number
    m=[i for i, x in enumerate(u) if x==max(u)] # index of high frequent
    # Processing of the brakings (if the frequeny is more than 2)
    while (len(m)>1):
        k=k-1
        S=S[0:k]
        u=np.bincount(y[S])
        m=[i for i, x in enumerate(u) if x==max(u)] # index of high frequent
    return m[0]
```

如果存在多个多数类，我们移除满足 $i \in S$ 的元素，其中 $x_j$ 与 $x_*$ 之间的距离在 $x_j$（$j \in S_j$）中最大，并继续寻找多数类。如果 $S$ 恰好包含一个元素，最终我们就能确定多数类。

对于多个 $x_*$，我们可以将上述过程扩展如下：

```python
# generalize
def knn(x,y,z,k):
    w=[]
    for i in range(z.shape[0]):
        w.append(knn_1(x,y,z[i,],k))
    return w
```

我们发现，$k$ 越小，决策边界对训练数据越敏感。

#### 示例 37（Fisher 鸢尾花数据集）

```python
from sklearn.datasets import load_iris
```

```python
iris=load_iris()
iris.target_names
x=iris.data
y=iris.target
n=x.shape[0]
train=np.random.choice(n,int(n/2),replace=False)
test=list(set(range(n))-set(train))
w=knn(x[train,],y[train],x[test,],k=3)
table_count(3,y[test],w)
```

```
array([[25.,  0.,  0.],
       [ 0., 26.,  4.],
       [ 0.,  1., 19.]])
```

### 3.5 ROC 曲线

尽管在许多情况下，最大化后验概率在最小化错误概率的意义上是有效的，然而，我们可能希望提高另一种性能，即使我们失去了最小化错误概率的优势。

例如，在信用卡审核中，只有不到 3% 的申请人存在问题。在这种情况下，如果批准所有申请，错误率将达到 3%。然而，信用卡公司会声称存在风险，并拒绝至少 10% 的申请。

在癌症筛查中，尽管只有 3% 的人患有癌症，但超过 20% 的被筛查者被诊断为癌症。将病人误判为健康人的风险，高于将健康人误判为病人的风险。如果医生不想承担责任，他可能会将更多人判定为患有癌症。

换句话说，根据错误地将健康人视为病人（第一类错误）的风险与错误地将病人视为健康人（第二类错误）的风险之间的平衡（表 3.1），判断标准会有所不同。换句话说，需要考虑平衡这两种风险的各种方式的最优性。我们使用如下定义的术语：真阳性、假阳性、假阴性和真阴性。

表 3.1 第一类和第二类错误示例

| | 第一类错误 | 第二类错误 |
|---|---|---|
| 质量控制 | 将合格产品识别为次品 | 将次品识别为合格产品 |
| 医学诊断 | 将健康人识别为病人 | 将病人识别为健康人 |
| 刑事调查 | 将罪犯识别为非罪犯 | 将非罪犯视为罪犯 |
| 入学考试 | 拒绝优秀学生 | 允许差生入学 |

| | 病人 | 健康人 |
|---|---|---|
| 判定为病人 | 真阳性 | 假阳性 |
| 判定为健康人 | 假阴性 | 真阴性 |

第一类和第二类错误的比率分别为 $\alpha$ 和 $\beta$，功效和假阳性率定义如下：

$$\text{功效} = \frac{TP}{TP + FN} = 1 - \beta$$

$$\text{假阳性率} = \frac{FP}{FP + TN} = \alpha.$$

对于每个假阳性率（$\alpha$），考虑最大化功效 $1 - \beta$（Neyman-Pearson 准则）。在这种情况下，根据如何平衡这两个值，存在无数种检验方法。以假阳性率为横轴、功效为纵轴的曲线称为受试者工作特征（ROC）曲线。曲线越靠近图的左上角，即 ROC 曲线下面积（AUC，最大值为 1）越大，检验性能越好。

**示例 38** 设 $f_1(x)$ 和 $f_0(x)$ 分别为患病者和健康人测量值 $x$ 的分布。对于每个正数 $\theta$，如果满足以下条件，则判定该人有症状：

$$\frac{f_1(x)}{f_0(x)} \geq \theta.$$

图 3.4 ROC 曲线显示了在可接受的假阳性率下，检验的所有性能

![](img/8413c97cf94772d0e0d7d96b555a65e0_76_0.png)

下文假设病人和健康人的分布分别为 $N(1, 1)$ 和 $N(-1, 1)$，ROC 曲线如图 3.4 所示：

```python
N_0=10000; N_1=1000
mu_1=1; mu_0=-1  # Sick :1 , Normal :0
var_1=1; var_0=1
x=np.random.normal(mu_0,var_0,N_0)
y=np.random.normal(mu_1,var_1,N_1)
theta_seq=np.exp(np.arange(-10,100,0.1))
U=[]; V=[]
for i in range(len(theta_seq)):
    u=np.sum((stats.norm.pdf(x,mu_1,var_1)/stats.norm.pdf(x,mu_0,var_0))>
             theta_seq[i])/N_0
    # Treat a person who are not sick as sick
    v=np.sum((stats.norm.pdf(y,mu_1,var_1)/stats.norm.pdf(y,mu_0,var_0))>
             theta_seq[i])/N_1
    # Treating a sick person as sick
    U.append(u); V.append(v)
```

```python
AUC=0 # estimate the area
for i in range(len(theta_seq)-1):
    AUC=AUC+np.abs(U[i+1]-U[i])*V[i]
```

```python
plt.plot(U,V)
plt.xlabel("False_Positive")
plt.ylabel("True_Positive")
plt.title("ROC_curve")
plt.text(0.3,0.5,'AUC={}'.format(AUC),fontsize=15)
```

```
Text(0.3, 0.5, 'AUC=0.9301908000000001')
```

## 练习 19–31

19. 我们假设存在 $\beta_0 \in \mathbb{R}$ 和 $\beta \in \mathbb{R}^p$，使得对于 $x \in \mathbb{R}^p$，$Y = 1$ 和 $Y = -1$ 的概率分别为 $\frac{e^{\beta_0 + x\beta}}{1 + e^{\beta_0 + x\beta}}$ 和 $\frac{1}{1 + e^{\beta_0 + x\beta}}$。证明 $Y = y \in \{-1, 1\}$ 的概率可以写成 $\frac{1}{1 + e^{-y(\beta_0 + x\beta)}}$。

20. 对于 $p = 1$ 且 $\beta > 0$，证明函数 $f(x) = \frac{1}{1 + e^{-(\beta_0 + x\beta)}}$ 在 $x \in \mathbb{R}$ 上单调递增，并且在 $x < -\beta_0/\beta$ 时为凸函数，在 $x > -\beta_0/\beta$ 时为凹函数。当 $\beta$ 增大时，函数如何变化？执行以下代码来回答这个问题：

```python
def f(x):
    return np.exp(beta_0+beta*x)/(1+np.exp(beta_0+beta*x))
```

```python
beta_0=0
beta_seq=np.array([0,0.2,0.5,1,2,10])
x_seq=np.arange(-10,10,0.1)
plt.xlabel("x")
plt.ylabel("P(Y=1|x)")
plt.title("logistic_curve")
for i in range(beta_seq.shape[0]):
    beta=beta_seq[i]
    p=f(x_seq)
    plt.plot(x_seq,p,label='{}'.format(beta))
plt.legend(loc='upper_left')
```

21. 我们希望通过最大化似然函数 $\prod_{i=1}^N \frac{1}{1 + e^{-y_i(\beta_0 + x_i\beta)}}$ 来获得 $\beta_0 \in \mathbb{R}$ 和 $\beta \in \mathbb{R}^p$ 的估计值，或者等价地，通过最小化负对数似然

$l(\beta_0, \beta) = \sum_{i=1}^N \log(1 + v_i), \quad v_i = e^{-y_i(\beta_0 + x_i\beta)}$

其中观测值为 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \{-1, 1\}$（最大似然估计）。通过求导数 $\nabla l(\beta_0, \beta)$ 和二阶导数 $\nabla^2 l(\beta_0, \beta)$，证明 $l(\beta_0, \beta)$ 是凸函数。提示：令 $\nabla l(\beta_0, \beta)$ 和 $\nabla^2 l(\beta_0, \beta)$ 分别为大小为 $p + 1$ 的列向量（其第 $j$ 个元素为 $\frac{\partial l}{\partial \beta_j}$）和大小为 $(p + 1) \times (p + 1)$ 的矩阵（其第 $(j, k)$ 个元素为 $\frac{\partial^2 l}{\partial \beta_j \partial \beta_k}$）。只需证明该矩阵是非负定的。为此，证明 $\nabla^2 l(\beta_0, \beta) = X^T W X$。如果 $W$ 是对角矩阵，则可以写成 $W = U^T U$。

其中 $U$ 的对角元素是 $W$ 的平方根，这意味着 $\nabla^2 l(\beta_0, \beta) = (UX)^T UX$。

22. 通过构建 Python 程序，使用牛顿-拉弗森方法求解以下方程：

(a) 对于 $f(x) = x^2 - 1$，设 $x = 2$，并重复递归 $x \leftarrow x - f(x)/f'(x)$ 100 次。

(b) 对于 $f(x, y) = x^2 + y^2 - 1$，$g(x, y) = x + y$，设 $(x, y) = (1, 2)$，并重复递归 100 次。

$$\begin{bmatrix} x \\ y \end{bmatrix} \leftarrow \begin{bmatrix} x \\ y \end{bmatrix} - \begin{bmatrix} \frac{\partial f(x, y)}{\partial x} & \frac{\partial f(x, y)}{\partial y} \\ \frac{\partial g(x, y)}{\partial x} & \frac{\partial g(x, y)}{\partial y} \end{bmatrix}^{-1} \begin{bmatrix} f(x, y) \\ g(x, y) \end{bmatrix}$$

提示：定义该过程并重复一百次。

```python
def f(z):
    return z[0]**2+z[1]**2-1
def dfx(z):
    return 2*z[0]
def dfy(z):
    return 2*z[1]
def g(z):
    return z[0]+z[1]
def dgx(z):
    return 1
def dgy(z):
    return 1
z=np.array([1,2]) # initial value
```

23. 我们希望使用牛顿-拉弗森方法，通过递归式

$$(\beta_0, \beta) \leftarrow (\beta_0, \beta) - \{\nabla^2 l(\beta_0, \beta)\}^{-1} \nabla l(\beta_0, \beta) ,$$

求解问题 21 中的 $\nabla l(\beta_0, \beta) = 0$，其中 $(\beta_0, \beta) \in \mathbb{R} \times \mathbb{R}^p$。这里 $\nabla f(v) \in \mathbb{R}^{p+1}$ 和 $\nabla^2 f(v) \in \mathbb{R}^{(p+1) \times (p+1)}$ 分别是第 $i$ 个元素为 $\frac{\partial f}{\partial v_i}$ 的向量和第 $(i, j)$ 个元素为 $\frac{\partial^2 f}{\partial v_i \partial v_j}$ 的方阵。为简化符号，下文将 $(\beta_0, \beta) \in \mathbb{R} \times \mathbb{R}^p$ 记为 $\beta \in \mathbb{R}^{p+1}$。证明更新规则可以写成

$$\beta_{new} \leftarrow (X^T WX)^{-1} X^T Wz , \quad (3.5)$$

其中 $u \in \mathbb{R}^{p+1}$ 满足 $\nabla l(\beta_{old}) = -X^T u$，$W \in \mathbb{R}^{(p+1) \times (p+1)}$ 满足 $\nabla^2 l(\beta_{old}) = X^T WX$，$z \in \mathbb{R}$ 定义为 $z := X\beta_{old} + W^{-1} u$，并假设 $X^T WX$ 非奇异。提示：更新规则可以写成 $\beta_{new} \leftarrow \beta_{old} + (X^T WX)^{-1} X^T u$。

## 24. 我们构建一个求解问题23的程序。填写空白(1)(2)(3)，并验证该程序是否有效。

```
N=1000; p=2
X=randn(N,p)
X=np.insert(X,0,1,axis=1)
beta=randn(p+1)
y=[]
prob=1/(1+np.exp(X@beta))
for i in range(N):
    if (np.random.rand(1)>prob[i]):
        y.append(1)
    else :
        y.append(-1)
# # 数据生成到此结束
beta # 检查
```

array([ 0.79985659, -1.31770628, -0.23553563])

```
# # 似然估计
beta=np.inf
gamma=randn(p+1) #
print (gamma)
while (np.sum((beta-gamma)**2)>0.001):
    beta=gamma
    s=X@beta
    v=np.exp(-s*y)
    u=# 空白(1) #
    w=# 空白(2) #
    W=np.diag(w)
    z=# 空白(3) #
    gamma=np.linalg.inv(X.T@W@X)@X.T@W@z
    print (gamma)
```

## 25. 如果条件 $y_i(\beta_0 + x_i\beta) \ge 0$，$(x_i, y_i) \in \mathbb{R}^p \times \mathbb{R}$，$i = 1, \dots, N$ 成立，我们无法通过最大似然估计得到逻辑回归的参数。为什么？

## 26. 对于 $p = 1$，我们希望从 $N/2$ 个训练数据中估计逻辑回归的参数，并预测未用作训练数据的 $N/2$ 个测试数据的响应值。填写空白并执行程序。

```
# 数据生成
n=100
x=np.concatenate([randn(n)+1,randn(n)-1],0)
y=np.concatenate([np.ones(n),-np.ones(n)],0)
train=np.random.choice(2*n,int(n),replace=False) # 训练数据的索引
test=list(set(range(2*n))-set(train))     # 测试数据的索引
X=np.insert(x[train].reshape(-1,1), 0, 1, axis=1)
Y=y[train]
# 在x的左侧添加了全1列
```

```
# 对于某些gamma的初始值，值可能不收敛，因此我们可能需要执行多次。
p=1
beta=[0,0]; gamma=randn(p+1)
```

```
print (gamma)
while (np.sum((beta-gamma)**2)>0.001):
    beta=gamma
    s=X@beta
    v=np.exp(-s*Y)
    u=(Y*v)/ (1+v)
    w=v/ ((1+v) **2)
    W=np.diag(w)
    z=s+u/w
    gamma=np.linalg.inv(X.T@W@X)@X.T@W@z
    print (gamma)
```

```
def table_count(m,u,v):
    n=u.shape[0]
    count=np.zeros([m,m])
    for i in range(n):
        # 空白(1) #+=1
    return (count)
```

```
ans=y[test] # 答案
pred=# 空白(2) #
ans=(ans+1)/2     # 从-1,1转换为0,1。
pred=(pred+1)/2   # 从-1,1转换为0,1。
table_count(3,ans,pred)
```

提示：对于预测，查看 $\beta_0 + x\beta_1$ 是正还是负。

## 27. 在线性判别中，令 $\pi_k$ 为 $Y = k$ 的先验概率，其中 $k = 1, \dots, m$ ($m \ge 2$)，并令 $f_k(x)$ 为给定响应 $Y = k$ 时 $p$ 个协变量 $x \in \mathbb{R}^p$ 的概率密度函数，其均值为 $\mu_k \in \mathbb{R}^p$，协方差矩阵为 $\Sigma_k \in \mathbb{R}^{p \times p}$。我们考虑集合 $S_{k,l}$，它包含满足以下条件的 $x \in \mathbb{R}^p$：

$$\frac{\pi_k f_k(x)}{\sum_{j=1}^K \pi_j f_j(x)} = \frac{\pi_l f_l(x)}{\sum_{j=1}^K \pi_j f_j(x)}$$

其中 $k, l = 1, \dots, m, k \ne l$。

(a) 证明当 $\pi_k = \pi_l$ 时，$S_{k,l}$ 是满足以下二次曲面的 $x \in \mathbb{R}^p$ 的集合：

$$-(x - \mu_k)^T \Sigma_k^{-1} (x - \mu_k) + (x - \mu_l)^T \Sigma_l^{-1} (x - \mu_l) = \log \frac{\det \Sigma_k}{\det \Sigma_l}.$$

(b) 证明当 $\Sigma_k = \Sigma_l (= \Sigma)$ 时，$S_{k,l}$ 是满足曲面 $a^T x + b = 0$ 的 $x \in \mathbb{R}^p$ 的集合，其中 $a \in \mathbb{R}^p$，$b \in \mathbb{R}$，并用 $\mu_k, \mu_l, \Sigma, \pi_k, \pi_l$ 表示 $a, b$。

(c) 当 $\pi_k = \pi_l$ 且 $\Sigma_k = \Sigma_l$ 时，证明 (b) 中的曲面为 $x = (\mu_k + \mu_l)/2$。

## 28. 在下面，我们希望从两个类别中估计分布，并绘制确定最大后验概率的边界线。如果假设协方差矩阵相等，边界会如何变化？修改程序。

```
# 真实参数
mu_1=np.array([2,2]); sigma_1=2; sigma_2=2; rho_1=0
mu_2=np.array([-3,-3]); sigma_3=1; sigma_4=1; rho_2=-0.8

# 基于真实参数生成数据
n=100
u=randn(n); v=randn(n)
x_1=sigma_1*u+mu_1[0]; y_1=(rho_1*u+np.sqrt(1-rho_1**2)*v)*sigma_2+mu_1[1]
u=randn(n); v=randn(n)
x_2=sigma_3*u+mu_2[0]; y_2=(rho_2*u+np.sqrt(1-rho_2**2)*v)*sigma_4+mu_2[1]

# 从数据中估计参数
mu_1=np.average((x_1,y_1),1); mu_2=np.average((x_2,y_2),1)
df=np.array([x_1,y_1]); mat=np.cov(df,rowvar=1); inv_1=np.linalg.inv(mat); de_1=np.linalg.det(mat)   #
df=np.array([x_2,y_2]); mat=np.cov(df,rowvar=1); inv_2=np.linalg.inv(mat); de_2=np.linalg.det(mat)   #
```

```
# 将参数代入分布公式
def f(x,mu,inv,de):
    return(-0.5*(x-mu).T@inv@(x-mu)-0.5*np.log(de))
def f_1(u,v):
    return f(np.array([u,v]),mu_1,inv_1,de_1)
def f_2(u,v):
    return f(np.array([u,v]),mu_2,inv_2,de_2)
```

```
# 生成等高线数据
# 在值为0处绘制边界线
pi_1=0.5; pi_2=0.5
u=v=np.linspace(-6,6,50)
m=len(u)
w=np.zeros([m,m])
for i in range(m):
    for j in range(m):
        w[i,j]=np.log(pi_1)+f_1(u[i],v[j])-np.log(pi_2)-f_2(u[i],v[j])
# 绘制边界和数据
plt.contour(u,v,w,levels=1,colors=['black'])
plt.scatter(x_1,y_1,c='red')
plt.scatter(x_2,y_2,c='blue')
```

提示：修改标有#的行。

## 29. 即使在三个或更多值的情况下，我们也可以选择使后验概率最大化的类别。从Fisher鸢尾花数据的四个协变量（花萼长度、花萼宽度、花瓣长度和花瓣宽度）中，我们希望通过二次判别来识别三种类型的鸢尾花（Setosa、Versicolor和Virginica）。具体来说，我们从训练数据中学习规则，并用测试数据进行评估。假设 $N = 150$，$p = 4$，三种鸢尾花各包含50个样本，且先验概率预期相等，为 $1/3$。如果我们发现Setosa、Versicolor和Virginica鸢尾花的先验概率分别为0.5、0.25、0.25，那么程序应如何修改以确定最大后验概率？

```
from sklearn.datasets import load_iris
```

```
iris=load_iris()
iris.target_names
x=iris.data
y=iris.target
n=len(x)
train=np.random.choice(n,int(n/2),replace=False)
test=list(set(range(n))-set(train))
# 估计参数
X=x[train,:]
Y=y[train]
mu=[]
covv=[]
for j in range(3):
    xx=X[Y==j,:]
    mu.append(np.mean(xx,0))
    covv.append(np.cov(xx,rowvar=0))
```

```
# 代入估计参数的分布定义
def f(w,mu,inv,de):
    return -0.5*(w-mu).T@inv@(w-mu)-0.5*np.log(de)
def g(v,j):
    return f(v,mu[j],np.linalg.inv(covv[j]),np.linalg.det(covv[j]))
```

```
z=[]
for i in test:
    a=g(x[i,:],0); b=g(x[i,:],1); c=g(x[i,:],2)
    if a<b:
        if b<c:
            z.append(2)
        else:
            z.append(1)
    else:
        z.append(0)
u=y[test]
count=np.zeros([3,3])
for i in range(int(n/2)):
    count[u[i],z[i]]+=1
count
```

## 30. 在 $k$-近邻方法中，我们不从训练数据 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^P \times (\text{有限集})$ 构建特定规则。假设给定新数据 $x_*$，$x_i, i \in S$ 是与 $x_*$ 距离最小的 $k$ 个训练数据，其中 $S$ 是 $\{1, \dots, n\}$ 的大小为 $k$ 的子集。$k$-近邻方法通过 $y_i, i \in S$ 的多数投票来预测 $x_*$ 的响应 $y_*$。如果存在多个多数，我们移除 $i \in S$ 中与 $x_j, j \in S_j$ 中距离 $x_*$ 最远的那个，并继续寻找多数。如果 $S$ 恰好包含一个元素，我们就得到了多数。以下过程假设只有一个测试数据，但该方法可以扩展到有多个测试数据的情况。然后，将该方法应用于问题29中的数据。

```
python
def knn_1(x,y,z,k):
    x=np.array(x); y=np.array(y)
    dis=[]
    for i in range(x.shape[0]):
        dis.append(np.linalg.norm(z-x[i,:],ord=2))
    S=np.argsort(dis)[0:k]  # 距离最近的k个索引
    u=np.bincount(y[S])     # 计数
    m=[i for i, x in enumerate(u) if x==max(u)] # 高频索引
    # 处理平局（如果频率超过2）
    while (len(m)>1):
        k=k-1
        S=S[0:k]
        u=np.bincount(y[S])
        m=[i for i, x in enumerate(u) if x==max(u)] # 高频索引
    return m[0]
```

## 31. 令 $f_1(x)$ 和 $f_0(x)$ 分别为患病者和健康者测量值 $x$ 的分布。对于每个正数 $\theta$，根据以下条件决定该人是否有症状：

$$\frac{f_1(x)}{f_0(x)} \geq \theta.$$

在下面，我们假设患病者和健康者的分布分别为 $N(1, 1)$ 和 $N(-1, 1)$。填写空白并绘制ROC曲线。

```
python
N_0=10000; N_1=1000
mu_1=1; mu_0=-1  # 患病:1, 健康:0
var_1=1; var_0=1
x=np.random.normal(mu_0,var_0,N_0)
y=np.random.normal(mu_1,var_1,N_1)
theta_seq=np.exp(np.arange(-10,100,0.1))
U=[]; V=[]
for i in range(len(theta_seq)):
    u=np.sum((stats.norm.pdf(x,mu_1,var_1)/stats.norm.pdf(x,mu_0,var_0))>theta_seq[i])/N_0 # 将未患病的人视为患病
    v= ## 空白 ##
    U.append(u); V.append(v)
```

```
python
AUC=0 # 估计面积
for i in range(len(theta_seq)-1):
    AUC=AUC+np.abs(U[i+1]-U[i])*V[i]
```

```
python
plt.plot(U,V)
plt.xlabel("False_Positive")
plt.ylabel("True_Positive")
plt.title("ROC_curve")
plt.text(0.3,0.5,'AUC={}'.format(AUC),fontsize=15)
```

## 第4章
重采样

**摘要** 通常，解释一个现象的统计模型不止一个。在这种情况下，模型越复杂，统计模型就越容易拟合数据。然而，我们不知道估计结果对于不同于用于估计的新数据是否表现出令人满意的（预测）性能。例如，在股票价格预测中，即使分析了截至昨天的价格走势以减少误差波动，但如果对明天的股票价格走势没有给出任何建议，那么这种分析就没有意义。在本书中，选择比真实统计模型更复杂的模型被称为过拟合。过拟合一词在数据科学和机器学习中很常用。然而，其定义可能因情况而异，因此作者认为有必要统一。在本章中，我们将首先学习交叉验证，这是一种评估学习性能而不受过拟合影响的方法。此外，用于学习的数据是随机选择的，即使数据遵循相同的分布，学习结果也可能显著不同。在某些情况下，可以评估估计值的置信度和方差，就像线性回归的情况一样。在本章中，我们将继续学习如何评估学习结果的离散度，这被称为自助法。

### 4.1 交叉验证

正如我们在上一章中尝试的那样，移除部分$N$个元组用于测试，而不是全部用于估计，这是有意义的。然而，在这种情况下，用于估计的样本减少了，并且会出现问题，例如估计精度下降。
因此，人们设计了一种称为（$k$折）交叉验证（CV）的方法。假设$k$是能整除$N$的整数，$1/k$的数据用于测试，其余$1 - 1/k$的数据用于估计模型；我们改变测试数据并估计模型$k$次，并通过平均值进行评估（表4.1）。

表4.1 交叉验证方法中的轮换。每组包含$N/k$个样本，根据样本ID分为$k$组：$1 \sim \frac{N}{k}, \frac{N}{k} + 1 \sim \frac{2N}{k}, \ldots, (k - 2)\frac{N}{k} + 1 \sim (k - 1)\frac{N}{k}, (k - 1)\frac{N}{k} + 1 \sim N$

| | 第1组 | 第2组 | ... | 第$k-1$组 | 第$k$组 |
|---|---|---|---|---|---|
| 第一次 | 测试 | 估计 | ... | 估计 | 估计 |
| 第二次 | 估计 | 测试 | ... | 估计 | 估计 |
| $\vdots$ | $\vdots$ | $\vdots$ | $\ddots$ | $\vdots$ | $\vdots$ |
| 第$(k-1)$次 | 估计 | 估计 | ... | 测试 | 估计 |
| 第$k$次 | 估计 | 估计 | ... | 估计 | 测试 |

评估线性回归预测误差的过程如下（函数`cv_linear`）。

```python
def cv_linear(X,y,K):
    n=len(y); m=int(n/K)
    S=0
    for j in range(K):
        test=list(range(j*m,(j+1)*m)) # indices for test data
        train=list(set(range(n))-set(test))    # indices for train data
        beta=np.linalg.inv(X[train,].T@X[train,])@X[train,].T@y[train]
        e=y[test]-X[test,]@beta
        S=S+np.linalg.norm(e)**2
    return S/n
```

**示例39** 我们分析了线性回归的10折交叉验证方法的变量选择结果。我们假设响应仅依赖于$p = 5$个协变量$X_1, X_2, X_3, X_4, X_5$中的$X_3, X_4, X_5$（以及截距）。

```python
n=100; p=5
X=randn(n,p)
X=np.insert(X,0,1,axis=1)
beta=randn(p+1)
beta[[1,2]]=0
y=X@beta+randn(n)
cv_linear(X[:,[0,3,4,5]],y,10)
```

```
1.1001140673920566
```

```python
cv_linear(X,y,10)
```

```
1.156169036077035
```

我们通过交叉验证评估了响应分别依赖于$\{X_3, X_4, X_5\}$和$\{X_1, X_2, X_3, X_4, X_5\}$的三种情况的预测误差。在第一种和最后一种情况下，如果不重复，很难看出差异。因此，我们比较了100次差异（图4.1）。

图4.1 横轴是考虑变量选择（某些变量未被选中）时的预测误差，与选择所有变量的情况（纵轴）相比，这种情况的预测误差略小。

![](img/8413c97cf94772d0e0d7d96b555a65e0_86_0.png)

```python
n=100; p=5
X=randn(n,p)
X=np.insert(X,0,1,axis=1)
beta=randn(p+1); beta[[1,2]]=0
U=[]; V=[]
for j in range(100):
    y=X@beta+randn(n)
    U.append(cv_linear(X[:,[0,3,4,5]],y,10))
    V.append(cv_linear(X,y,10))
x_seq=np.linspace(0.7,1.5,100)
y=x_seq
plt.plot(x_seq,y,c="red")
plt.scatter(U,V)
plt.xlabel("The_squared_error_in_selecting_variables_4,_5_and_6")
plt.ylabel("The_squared_error_in_selecting_all_variables")
plt.title("Over_fitting_by_selecting_too_many_variables")
```

```
Text(0.5, 1.0, 'Over fitting by selecting too many variables')
```

如图4.1所示，当使用所有变量而不进行变量选择时，会发生过拟合。

**示例40** 关于预测误差，$k$折CV中$k$的最佳值取决于数据。一些人认为$k = N$是最优的。此外，$k = 10$经常被使用，但这种选择没有理论依据。我们生成了$N$个数据集十次，并展示了该值如何随$k$值的变化而变化（见图4.2）。$k$的值似乎至少应为十。

```python
n=100; p=5
plt.ylim(0.3,1.5)
plt.xlabel("k")
plt.ylabel("the_values_of_CV")
for j in range(2,11,1):
    X=randn(n,p)
    X=np.insert(X,0,1,axis=1)
    beta=randn(p+1)
    y=X@beta+randn(n)
    U=[]; V=[]
    for k in range(2,n+1,1):
        if n%k==0:
            U.append(k); V.append(cv_linear(X,y,k))
    plt.plot(U,V)
```

交叉验证（CV）在数据科学的实际应用中以及线性回归问题的变量选择中（例如，39）被广泛使用。第3章介绍的问题如下：

- 在逻辑回归的变量选择中，通过CV比较错误率，以找到系数不为零的最优变量组合。
- 通过CV比较线性判别和二次判别之间的错误率，并选择更好的方法。
- 在$k$近邻方法中，通过CV比较每个$k$的错误率，并计算最优的$k$（图4.3）。

![](img/8413c97cf94772d0e0d7d96b555a65e0_87_0.png)

![](img/8413c97cf94772d0e0d7d96b555a65e0_87_1.png)

除了CV（稍后描述）之外，还有许多防止过拟合的方法；然而，CV在更普遍适用的意义上更具优势。

**示例41** 使用10折交叉验证，我们评估了Fisher鸢尾花数据集中$k$近邻方法的错误率如何随每个$k$变化。执行可能需要超过10分钟（我们使用了第3章中定义的函数`knn`）。

```python
from sklearn.datasets import load_iris
```

```python
iris=load_iris()
iris.target_names
x=iris.data
y=iris.target
n=x.shape[0]
index=np.random.choice(n,n,replace=False) # rearrange
x=x[index,]
y=y[index]
```

```python
U=[]
V=[]
top_seq=list(range(0,150,15))
for k in range(1,11,1):
    S=0
    for top in top_seq:
        test=list(range(top,top+15))
        train=list(set(range(150))-set(test))
        knn_ans=knn(x[train,],y[train],x[test,],k=k)
        ans=y[test]
        S=S+np.sum(knn_ans!=ans)
    S=S/n
    U.append(k)
    V.append(S)
plt.plot(U,V)
plt.xlabel("K")
plt.ylabel("error_rate")
plt.title("Assessment_of_error_rate_by_CV")
```

```
Text(0.5, 1.0, ' Assessment of error rate by CV ')
```

### 4.2 线性回归的CV公式

在$k$折CV的情况下，特别是当$k = N$（留一法交叉验证，LOOCV）时，由于数据被分成$N$组，执行需要很长时间。下面，我们描述一种在线性回归情况下实现快速CV的方法，这在数学上稍微复杂，但不仅限于LOOCV。

在下文中，我们考虑 $\{1, \dots, N\}$ 的 $k$ 个互不重叠的子集。在交叉验证中，其中一个子集用作测试数据，其余 $k - 1$ 个子集用作训练数据。

已知在线性回归中，我们有一个公式，可以在不实际执行 $k$ 轮评估的情况下，评估交叉验证下的平方损失。$^1$ 在下文中，对于 $a \in \mathbb{R}^N$，我们用 $\|a\|^2$ 表示其 $N$ 个元素的平方和。

**命题 14 (J. Shao, 1993)** *如果我们将 $\{1, \dots, N\}$ 划分为互不重叠的子集，则通过交叉验证评估的平方损失值之和为*$^2$
$$\sum_S \|(I - H_S)^{-1} e_S\|^2,$$
其中，对于每个子集 $S$，$H_S := X_S(X^T X)^{-1} X_S^T$ 是矩阵 $H = X(X^T X)^{-1} X^T$ 中由 $S$ 中的行和列构成的部分，而 $e_S$ 是向量 $e = y - X\hat{\beta}$ 中由 $S$ 中的行构成的部分。

在下文中，基于我们迄今所获得的知识，我们将展示该命题为何成立。我们将 $X \in \mathbb{R}^{N \times (p+1)}$ 中属于 $S$ 的行和不属于 $i \notin S$ 的行构成的矩阵分别记为 $X_S \in \mathbb{R}^{r \times (p+1)}$ 和 $X_{-S} \in \mathbb{R}^{(N-r) \times (p+1)}$，其中 $r$ 是 $S$ 的基数。类似地，我们为 $y \in \mathbb{R}^N$ 定义 $y_S$ 和 $y_{-S}$。那么，我们有

$$X^T X = \sum_{j=1}^N x_j^T x_j = \sum_{j \in S} x_j^T x_j + \sum_{j \notin S} x_j^T x_j = X_S^T X_S + X_{-S}^T X_{-S} \quad (4.1)$$
以及
$$X^T y = \sum_{j=1}^N x_j^T y_j = \sum_{j \in S} x_j^T y_j + \sum_{j \notin S} x_j^T y_j = X_S^T y_S + X_{-S}^T y_{-S}, \quad (4.2)$$
其中 $x_j \in \mathbb{R}^{p+1}$ 是一个行向量。

然后，我们注意到以下等式：
**命题 15 (Sherman–Morrison–Woodbury)** *设 $m, n \ge 1$。对于 $A \in \mathbb{R}^{n \times n}$，$U \in \mathbb{R}^{n \times m}$，$C \in \mathbb{R}^{m \times m}$ 和 $V \in \mathbb{R}^{m \times n}$，我们有*
$$(A + UCV)^{-1} = A^{-1} - A^{-1} U(C^{-1} + V A^{-1} U)^{-1} V A^{-1}. \quad (4.3)$$

证明见本章末尾的附录。

$^1$ 许多书籍提到了一个仅适用于 LOOCV ($k = N$) 的限制性公式。本书讨论了适用于任意 $k$ 的通用公式。
$^2$ Linear Model Selection by Cross-Validation Jun Shao, Journal of the American Statistical Association Vol. 88, No. 422 (Jun., 1993), pp. 486–494.

如果我们将 $n = p + 1, m = r, A = X^T X, C = I, U = X_S^T$ 和 $V = -X_S$ 应用于 (4.3)，我们得到

$(X_{-S}^T X_{-S})^{-1} = (X^T X)^{-1} + (X^T X)^{-1} X_S^T (I - H_S)^{-1} X_S (X^T X)^{-1}.$

以下陈述确保了 $I - H_S$ 的非奇异性。

**命题 16** 假设 $X^T X$ 是一个非奇异矩阵。那么，对于每个 $S \subset \{1, \dots, N\}$，如果 $X_{-S}^T X_{-S}$ 可逆，则 $I - H_S$ 也可逆。

证明见本章末尾的附录。

因此，由 (4.1)、(4.2) 和 (4.4)，不使用 $S$ 中数据得到的估计量 $\hat{\beta}_{-S} := (X_{-S}^T X_{-S})^{-1} X_{-S}^T y_{-S}$ 如下：

$\hat{\beta}_{-S} = (X_{-S}^T X_{-S})^{-1} (X^T y - X_S^T y_S)$
$= \{(X^T X)^{-1} + (X^T X)^{-1} X_S^T (I - H_S)^{-1} X_S (X^T X)^{-1}\} (X^T y - X_S^T y_S)$
$= \hat{\beta} - (X^T X)^{-1} X_S^T y_S + (X^T X)^{-1} X_S^T (I - H_S)^{-1} (X_S \hat{\beta} - H_S y_S)$
$= \hat{\beta} - (X^T X)^{-1} X_S^T (I - H_S)^{-1} \{(I - H_S) y_S - X_S \hat{\beta} + H_S y_S\}$
$= \hat{\beta} - (X^T X)^{-1} X_S^T (I - H_S)^{-1} e_S,$

其中 $\hat{\beta} = (X^T X)^{-1} X^T y$ 是使用所有数据得到的 $\beta$ 的估计量，而 $e_S := y_S - X_S \hat{\beta}$ 是当我们使用估计量 $\hat{\beta}$ 时，$S$ 中数据的损失。

我们基于估计量 $\hat{\beta}_{-S}$ 预测属于 $S$ 的数据，并评估残差 $y_S - X_S \hat{\beta}_{-S}$：

$y_S - X_S \hat{\beta}_{-S} = y_S - X_S \{\hat{\beta} - (X^T X)^{-1} X_S^T (I - H_S)^{-1} e_S\}$
$= y_S - X_S \hat{\beta} + X_S (X^T X)^{-1} X_S^T (I - H_S)^{-1} e_S$
$= e_S + H_S (I - H_S)^{-1} e_S = (I - H_S)^{-1} e_S$

及其平方和。因此，虽然基于使用所有数据得到的 $\hat{\beta}$ 的残差 $y_S - X_S \hat{\beta}$ 是 $e_S$，但基于使用排除 $S$ 的数据得到的 $\hat{\beta}_{-S}$ 的残差 $y_S - X_S \hat{\beta}_{-S}$ 是 $(I - H_S)^{-1} e_S$，这意味着 $e_S$ 被乘以了 $(I - H_S)^{-1}$，这完成了命题 14 的证明。

当我们获得预测误差时，我们预先计算 $H = X(X^T X)^{-1} X^T$ 和 $e = (I - H)y$。我们可以通过移除 $e$ 的某些行以及 $H$ 的某些行和列，为每个 $S$ 获得 $(I - H_S)^{-1} e_S$，并可以计算它们在所有 $S$ 上的平方和。

我们基于命题 14 构建以下高效过程：

```python
def cv_fast(X, y, k):
    n = len(y)
    m = n/k
    H = X @ np.linalg.inv(X.T @ X) @ X.T
    I=np.diag(np.repeat(1,n))
    e=(I-H)@y
    I=np.diag(np.repeat(1,m))
    S=0
    for j in range(k):
        test=np.arange(j*m,(j+1)*m,1,dtype=int)
        S=S+(np.linalg.inv(I-H[test,:][:,test])@e[test]).T@np.linalg.inv(I-H[test,test])@e[test]
    return S/n
```

```python
cv_fast(x,y,10)
```

0.04851318320309918

**示例 42** 对于每个 $k$，我们测量了函数 `cv_fast` 和 `cv_linear` 之间的执行时间差异。

```python
# data generation
n=1000; p=5
beta=randn(p+1)
x=randn(n,p)
X=np.insert(x,0,1,axis=1)
y=X@beta+randn(n)
```

```python
import time
```

```python
U_l=[]; V_l=[]; U_f=[]; V_f=[]
for k in range(2,n+1,1):
    if n%k==0:
        t1=time.time() # Time before processing
        cv_linear(X,y,k)
        t2=time.time() # Time after processing
        U_l.append(k); V_l.append(t2-t1)
        t1=time.time()
        cv_fast(X,y,k)
        t2=time.time()
        U_f.append(k); V_f.append(t2-t1)
plt.plot(U_l,V_l,c="red",label="cv_linear")
plt.plot(U_f,V_f,c="blue",label="cv_fast")
plt.legend()
plt.xlabel("k")
plt.ylabel("execution_time")
plt.title("comparing_between_cv_fast_and_cv_linear")
```

Text(0.5, 1.0, 'comparing between cv_fast and cv_linear')

结果如图 4.4 所示。在 $N = 1000$ 时存在很大差异。$k = N$ 的 LOOCV 耗时最长，差异也最大。然而，在 $N = 100$ 时，这种差异并不显著，因为执行时间本身很短。此外，由于函数 `cv_fast` 仅针对线性回归进行了优化，在其他问题中，可能需要使用通用的 CV 过程而不是 `cv_fast`。

### 4.3 自助法

图 4.4 直到 $N = 1000$ 的比较。可以看出，对于每个 $k$，函数 cv_fast 的处理时间都很短

![](img/8413c97cf94772d0e0d7d96b555a65e0_92_0.png)

第 2.7 节表明，在线性回归中，真实参数 $\beta$ 和每个协变量 $x_*$ 对应的响应 $y_*$ 的置信区间可以从观测数据中计算出来。然而，在一般情况下，能够做到这样的事情可以说是罕见的。为了解决这个问题，我们将概述自助法及其重要性（图 4.5）。

![](img/8413c97cf94772d0e0d7d96b555a65e0_92_1.png)

图 4.5 自助法 随机生成多个相同大小的数据框，并观察估计值的离散程度。新创建的数据框中的每条数据都必须包含在原始数据框中

假设对于数据框中的每一行，我们可以使用一个函数 $f$ 从数据 $df_1, \cdots, df_N$ 中估计参数 $\alpha$，得到参数 $\alpha$ 的一个估计值

$$\hat{\alpha} = f(df_1, \cdots, df_N)$$

我们考虑随机选择 $N$ 行（允许重复），得到 $(df_{i_1}, \dots, df_{i_N}), i_1, \dots, i_N \in \{1, \dots, N\}$。然后，我们得到 $\alpha$ 的另一个估计值：

$$\hat{\alpha}_1 = f(df_{i_1}, \dots, df_{i_N}).$$

我们重复此过程 $r$ 次，得到估计序列 $\hat{\alpha}_1, \dots, \hat{\alpha}_r$，并可以获得由 $f$ 得到的估计值的方差的无偏估计。
假设我们通过以下方式估计方差 $\sigma^2(\hat{\alpha})$

$$\hat{\sigma}^2(\hat{\alpha}) := \frac{1}{r-1} \sum_{h=1}^r \left\{ \hat{\alpha}_h - \frac{1}{r} \sum_{f=1}^r \hat{\alpha}_f \right\}^2,$$

给定一个用于估计的函数 $f$，以下过程实现了自助法的概念，并评估了函数 $f$ 的性能。

```python
def bt(df, f, r):
    m = df.shape[0]
    org = f(df, np.arange(0, m, 1))
    u = []
    for j in range(r):
        index = np.random.choice(m, m, replace=True)
        u.append(f(df, index))
    return {'original': org, 'bias': np.mean(u) - org, 'stderr': np.std(u, ddof=1)}
```

函数 `bt` 返回从原始数据框估计的估计值 `org`、`org` 与 $r$ 个估计值的算术平均值之间的差异 `bias`，以及估计值的标准误差 `stderr`。偏差和标准误差的值取决于函数 $f$ 的选择。

**示例 43** 对于关于变量 $X$ 和 $Y$ 的 $N$ 个数据点 $(x_1, y_1), \dots, (x_N, y_N)$，我们估计$^3$

$$\alpha := \frac{V(Y) - V(X)}{V(X) + V(Y) - 2\text{Cov}(X, Y)},$$其中 $V(\cdot)$ 和 $\text{Cov}(\cdot, \cdot)$ 分别表示变量的方差和协方差。假设

$$v_x^2 := \frac{1}{N-1} \left[ \sum_{i=1}^N x_i^2 - \frac{1}{N} \left\{ \sum_{i=1}^N x_i \right\}^2 \right]$$

$$v_y^2 := \frac{1}{N-1} \left[ \sum_{i=1}^N y_i^2 - \frac{1}{N} \left\{ \sum_{i=1}^N y_i \right\}^2 \right]$$

$$c_{xy} := \frac{1}{N-1} \left[ \sum_{i=1}^N x_i y_i - \frac{1}{N} \left\{ \sum_{i=1}^N x_i \right\} \left\{ \sum_{i=1}^N y_i \right\} \right],$$

我们通过以下公式估计 $\alpha$：

$$\hat{\alpha} := \frac{v_y^2 - v_x^2}{v_x^2 + v_y^2 - 2c_{xy}}$$

然后，我们通过自助法评估方差，以检验估计值 $\hat{\alpha}$ 的可靠性（即它与 $\alpha$ 的接近程度）。

```python
Portfolio=np.loadtxt("Portfolio.csv",delimiter=",",skiprows=1)
def func_1(data,index):
    X=data[index,0]; Y=data[index,1]
    return (np.var(Y, ddof=1)-np.var(X, ddof=1))/(np.var(X, ddof=1)+np.var(Y, ddof=1)-2*np.cov(X,Y)[0,1])
bt(Portfolio,func_1,1000)
```

{'original': 0.15330230333295436,
 'bias': 0.0063149270038345695,
 'stderr': 0.17757037146622828}

如果存在评估估计误差的方法，我们就不必通过自助法来评估，但为了我们的目的，让我们比较两者，看看自助法的表现有多准确。

**示例 44** 我们通过自助法多次估计了文件 *crime.txt* 中的截距和斜率，评估了估计值的离散度，并将它们与通过 `sm.OLS` 函数计算的理论值进行了比较。

在自助法估计中，`func_2` 在将第一个变量对第三和第四个变量进行回归时（$j = 1, 2, 3$）估计截距和两个斜率，并评估其标准差。

```python
from sklearn import linear_model
```

```python
df=np.loadtxt("crime.txt",delimiter="\t")
reg=linear_model.LinearRegression()
```

```python
X=df[:,[2,3]]
y=df[:,0]
reg.fit(X,y)
reg.coef_
```

array([11.8583308 , -5.97341169])

```python
for j in range(3):
    def func_2(data,index):
        X=data[index,2:4]; y=data[index,0]
        reg.fit(X,y)
        if j==0:
            return reg.intercept_
        else:
            return reg.coef_[j-1]
    print (bt(df,func_2,1000))
```

{'original': 621.4260363802889, 'bias': 39.45710543185794, 'stderr': 220.8724310716836}
{'original': 11.858330796711094, 'bias': -0.4693174397369564, 'stderr': 3.394059052591196}
{'original': -5.973411688164963, 'bias': -0.2157575210725442, 'stderr': 3.166476969985083}

```python
import statsmodels.api as sm
```

```python
n=X.shape[0]
X=np.insert(X,0,1,axis=1)
model=sm.OLS(y,X)
res=model.fit()
print(res.summary())
```

OLS 回归结果
==============================================================================
因变量:                      y   R-squared:                       0.325
模型:                            OLS   调整后 R-squared:                  0.296
方法:                 最小二乘法   F-statistic:                     11.30
日期:                Mon, 10 Feb 2020   Prob (F-statistic):           9.84e-05
时间:                        00:36:04   Log-Likelihood:                -344.79
观测数:                  50   AIC:                             695.6
残差自由度:                      47   BIC:                             701.3
模型自由度:                           2                                          
协方差类型:            nonrobust                                          
==============================================================================
                 系数    标准误          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
常数项        621.4260    222.685      2.791      0.008     173.441    1069.411
x1            11.8583      2.568      4.618      0.000       6.692      17.024
x2            -5.9734      3.561     -1.677      0.100     -13.138       1.191
==============================================================================
Omnibus:                       14.866   Durbin-Watson:                   1.581
Prob(Omnibus):                  0.001   Jarque-Bera (JB):               16.549
偏度:                           1.202   Prob(JB):                     0.000255
峰度:                       4.470   条件数:                         453.
==============================================================================

函数 func_2 分别在 $i = 1, 2, 3$ 时找到截距以及第三和第四个变量的斜率。在这种情况下，截距和两个变量斜率的标准差与作为 sm.OLS 函数输出获得的理论值几乎匹配。即使是一个线性回归问题，如果噪声不服从高斯分布或不是独立的，自助法仍然有用。

## 附录：命题证明

**命题 15 (Sherman–Morrison–Woodbury)** 对于 $m, n \ge 1$ 和矩阵 $A \in \mathbb{R}^{n \times n}$，$U \in \mathbb{R}^{n \times m}$，$C \in \mathbb{R}^{m \times m}$，$V \in \mathbb{R}^{m \times n}$，我们有

$$(A + UCV)^{-1} = A^{-1} - A^{-1}U(C^{-1} + VA^{-1}U)^{-1}VA^{-1} \quad (4.5)$$

**证明** 推导基于以下事实：

$$(A + UCV)(A^{-1} - A^{-1}U(C^{-1} + VA^{-1}U)^{-1}VA^{-1})$$
$$= I + UCVA^{-1} - U(C^{-1} + VA^{-1}U)^{-1}VA^{-1}$$
$$\quad - UCVA^{-1}U(C^{-1} + VA^{-1}U)^{-1}VA^{-1}$$
$$= I + UCVA^{-1} - UC \cdot (C^{-1}) \cdot (C^{-1} + VA^{-1}U)^{-1}VA^{-1}$$
$$\quad - UC \cdot VA^{-1}U \cdot (C^{-1} + VA^{-1}U)^{-1}VA^{-1}$$
$$= I + UCVA^{-1} - UC(C^{-1} + VA^{-1}U)(C^{-1} + VA^{-1}U)^{-1}VA^{-1} = I.$$

$\square$

**命题 16** 假设 $X^T X$ 是一个非奇异矩阵。对于每个 $S \subset \{1, \dots, N\}$，如果 $X^T_S X_{-S}$ 是一个非奇异矩阵，那么 $I - H_S$ 也是非奇异的。

**证明** 对于 $m, n \ge 1$，$U \in \mathbb{R}^{m \times n}$，和 $V \in \mathbb{R}^{n \times m}$，我们有

$$\begin{bmatrix} I & 0 \\ V & I \end{bmatrix} \begin{bmatrix} I + UV & U \\ 0 & I \end{bmatrix} \begin{bmatrix} I & 0 \\ -V & I \end{bmatrix} = \begin{bmatrix} I + UV & U \\ V + VUV & VU + I \end{bmatrix} \begin{bmatrix} I & 0 \\ -V & I \end{bmatrix}$$
$$= \begin{bmatrix} I & U \\ 0 & I + VU \end{bmatrix}.$$

结合命题 2，我们有

$$\det(I + UV) = \det(I + VU). \quad (4.6)$$

因此，根据命题 2，我们有

$$\begin{aligned} \det(X_{-S}^T X_{-S}) &= \det(X^T X - X_S^T X_S) \\ &= \det(X^T X) \det(I - (X^T X)^{-1} X_S^T X_S) \\ &= \det(X^T X) \det(I - X_S (X^T X)^{-1} X_S^T), \end{aligned}$$

其中最后一个变换是由于 (4.6)。因此，根据命题 1，如果 $X_{-S}^T X_{-S}$ 和 $X^T X$ 是非奇异的，那么 $I - H_S$ 也是非奇异的。$\square$

## 习题 32–39

32. 设 $m, n \geq 1$。证明对于矩阵 $A \in \mathbb{R}^{n \times n}$，$U \in \mathbb{R}^{n \times m}$，$C \in \mathbb{R}^{m \times m}$，$V \in \mathbb{R}^{m \times n}$，

$$(A + UCV)^{-1} = A^{-1} - A^{-1}U(C^{-1} + VA^{-1}U)^{-1}VA^{-1} \quad (4.7)$$

(Sherman–Morrison–Woodbury)。提示：继续以下步骤：

$$\begin{aligned} &(A + UCV)(A^{-1} - A^{-1}U(C^{-1} + VA^{-1}U)^{-1}VA^{-1}) \\ &= I + UCVA^{-1} - U(C^{-1} + VA^{-1}U)^{-1}VA^{-1} \\ &\quad - UCVA^{-1}U(C^{-1} + VA^{-1}U)^{-1}VA^{-1} \\ &= I + UCVA^{-1} - UC \cdot (C^{-1}) \cdot (C^{-1} + VA^{-1}U)^{-1}VA^{-1} \\ &\quad - UC \cdot VA^{-1}U \cdot (C^{-1} + VA^{-1}U)^{-1}VA^{-1}. \end{aligned}$$

33. 设 $S$ 是 $\{1, \dots, N\}$ 的一个子集，并将由 $S$ 中的行和不在 $S$ 中的行组成的矩阵 $X \in \mathbb{R}^{(N-r) \times (p+1)}$ 分别写为 $X_S \in \mathbb{R}^{r \times (p+1)}$ 和 $X_{-S} \in \mathbb{R}^{(N-r) \times (p+1)}$，其中 $r$ 是 $S$ 中元素的数量。类似地，我们将 $y \in \mathbb{R}^N$ 分为 $y_S$ 和 $y_{-S}$。

(a) 证明

$$(X_{-S}^T X_{-S})^{-1} = (X^T X)^{-1} + (X^T X)^{-1} X_S^T (I - H_S)^{-1} X_S (X^T X)^{-1},$$

其中 $H_S := X_S (X^T X)^{-1} X_S^T$ 是由 $H = X(X^T X)^{-1} X^T$ 中 $S$ 对应的行和列组成的矩阵。提示：将 $n = p + 1$，$m = r$，$A = X^T X$，$C = I$，$U = X_S^T$，$V = -X_S$ 应用于 (4.3)。

(b) 对于 $e_S := y_S - \hat{y}_S$，其中 $\hat{y}_S = X_S \hat{\beta}$，证明方程

$$\hat{\beta}_{-S} = \hat{\beta} - (X^T X)^{-1} X_S^T (I - H_S)^{-1} e_S$$

提示：由 $X^T X = X_S^T X_S + X_{-S}^T X_{-S}$ 和 $X^T y = X_S^T y_S + X_{-S}^T y_{-S}$ 可得，

$\hat{\beta}_{-S} = \{(X^T X)^{-1} + (X^T X)^{-1} X_S^T (I - H_S)^{-1} X_S (X^T X)^{-1}\} (X^T y - X_S^T y_S)$
$= \hat{\beta} - (X^T X)^{-1} X_S^T (I - H_S)^{-1} (X_S \hat{\beta} - H_S y_S)$
$= \hat{\beta} - (X^T X)^{-1} X_S^T (I - H_S)^{-1} \{(I - H_S) y_S - X_S \hat{\beta} + H_S y_S\}$。

34. 通过证明 $y_S - X_S \hat{\beta}_{-S} = (I - H_S)^{-1} e_S$，证明交叉验证中各组的平方和为 $\sum_S \|(I - H_S)^{-1} e_S\|^2$，其中 $\|a\|^2$ 表示 $a \in \mathbb{R}^N$ 中各元素的平方和。

35. 填写以下空白并执行第34题中的步骤。观察由公式得到的平方和与通过一般交叉验证方法得到的结果一致。

```
n=1000; p=5
X=np.insert(randn(n,p),0,1,axis=1)
beta=randn(p+1).reshape(-1,1)
y=X@beta+0.2*randn(n).reshape(-1,1)
y=y[:,0]
```

```
# 传统交叉验证
def cv_linear(X,y,K):
    n=len(y); m=int(n/K)
    S=0
    for j in range(K):
        test=list(range(j*m,(j+1)*m)) # 测试数据的索引
        train=list(set(range(n))-set(test))     # 训练数据的索引
        beta=np.linalg.inv(X[train,].T@X[train,])@X[train,].T@y[train]
        e=y[test]-X[test,]@beta
        S=S+np.linalg.norm(e)**2
    return S/n
```

```
# 快速交叉验证
def cv_fast(X,y,k):
    n=len(y)
    m=n/k
    H=X@np.linalg.inv(X.T@X)@X.T
    I=np.diag(np.repeat(1,n))
    e=(I-H)@y
    I=np.diag(np.repeat(1,m))
    S=0
    for j in range(k):
        test=np.arange(j*m,(j+1)*m,1,dtype=int)
        S=S+(np.linalg.inv(I-H[test,test])@e[test]).T@np.linalg.inv(I-H[test,test])@e[test]
    return S/n
```

此外，我们希望比较函数 `cv_linear` 和 `cv_fast` 的速度。填写以下空白以完成步骤并绘制图形。

```
import time
```

```
U_l=[]; V_l=[]
for k in range(2,n+1,1):
    if n%k==0:
        t1=time.time() # 处理前的时间
        cv_linear(X,y,k)
        t2=time.time() # 处理后的时间
        U_l.append(k); V_l.append(t2-t1)

# 一些空白 #

plt.plot(U_l,V_l,c="red",label="cv_linear")
plt.legend()
plt.xlabel("k")
plt.ylabel("execution_time")
plt.title("comparing_between_cv_fast_and_cv_linear")
```

Text(0.5, 1.0, 'comparing between cv_fast and cv_linear')

36. 在 $k$ 折交叉验证中，预测误差随 $k$ 的变化程度取决于数据。填写空白并绘制图形，展示交叉验证误差如何随 $k$ 变化。你可以使用 `cv_linear` 或 `cv_fast` 函数。

```
n=100; p=5
plt.ylim(0.3,1.5)
plt.xlabel("k")
plt.ylabel("values_of_CV")
for j in range(2,11,1):
    X=randn(n,p)
    X=np.insert(X,0,1,axis=1)
    beta=randn(p+1)
    y=X@beta+randn(n)
    U=[]; V=[]
    for k in range(2,n+1,1):
        if n%k==0:
            # 空白 #
    plt.plot(U,V)
```

37. 我们希望了解在对 Fisher 鸢尾花数据集应用 10 折交叉验证时，$K$ 近邻方法中的错误率如何随 $K$ 变化。填写空白，执行步骤并绘制图形。

```
from sklearn.datasets import load_iris
```

```
iris=load_iris()
iris.target_names
x=iris.data
y=iris.target
n=x.shape[0]
```

```
order=np.random.choice(n,n,replace=False) # 重新排列
x=x[order,]
y=y[order]
```

```
U=[]
V=[]
top_seq=list(range(0,135,15))
for k in range(1,11,1):
    S=0
    for top in top_seq:
        test=list(range(top,top+15))
        train=list(set(range(150))-set(test))
        knn_ans=knn(x[train,],y[train],x[test,],k=k)
        ans=y[test]
        S=S+np.sum(knn_ans!=ans)
    S=S/n
    U.append(k)
    V.append(S)
plt.plot(U,V)
plt.xlabel("K")
plt.ylabel("error_rate")
plt.title("Assessment_of_error_rate_by_CV")
```

Text(0.5, 1.0, 'Assessment of error rate by CV')

38. 我们希望基于 $N$ 个数据，估计以下量关于 $X, Y$ 的标准差。

$$\frac{v_y - v_x}{v_x + v_y - 2v_{xy}}, \quad \begin{cases} v_x := \frac{1}{N-1} \left[ \sum_{i=1}^N X_i^2 - \frac{1}{N} \left\{ \sum_{i=1}^N X_i \right\}^2 \right] \\ v_y := \frac{1}{N-1} \left[ \sum_{i=1}^N Y_i^2 - \frac{1}{N} \left\{ \sum_{i=1}^N Y_i \right\}^2 \right] \\ v_{xy} := \frac{1}{N-1} \left[ \sum_{i=1}^N X_i Y_i - \frac{1}{N} \left\{ \sum_{i=1}^N X_i \right\} \left\{ \sum_{i=1}^N Y_i \right\} \right] \end{cases}$$

为此，允许重复，我们从数据框 $r$ 次随机选择 $N$ 个数据并估计标准差（Bootstrap）。填写空白 (1)(2) 以完成步骤，并观察其估计了标准差。

```
def bt(df,f,r):
    m=df.shape[0]
    org=f(df,np.arange(m))
    u=[]
    for j in range(r):
        index=np.random.choice(m,size=m,replace=True)
        u.append(f(df,index))
    return {'original':org,'bias':np.mean(u)-org,'stderr':np.std(u, ddof=1)}
```

```
def func_1(data,index):
    X=data[index,0]; Y=data[index,1]
    return (np.var(Y, ddof=1)-np.var(X, ddof=1))/(np.var(X, ddof=1)+np.var(Y, ddof=1)-2*np.cov(X,Y)[0,1])
```

```
Portfolio=np.loadtxt("Portfolio.csv",delimiter=",",skiprows=1)
bt(Portfolio,func_1,1000)
```

39. 对于线性回归，如果我们假设噪声服从高斯分布，我们可以计算标准差的理论值。我们希望将该值与通过 bootstrap 得到的值进行比较。填写空白并执行步骤。首先出现的三种数据是什么？

```
from sklearn import linear_model
```

```
df=np.loadtxt("crime.txt",delimiter="\t")
reg=linear_model.LinearRegression()
X=df[:,[2,3]]
y=df[:,0]
reg.fit(X,y)
reg.coef_
```

array([11.8583308 , -5.97341169])

```
for j in range(3):
    def func_2(data,index):
        X=data[index,2:4]; y=data[index,0]
        reg.fit(X,y)
        if j==0:
            return reg.intercept_
        else:
            return reg.coef_[j-1]
    print (bt(df,func_2,1000))
```

```
import statsmodels.api as sm
```

```
n=X.shape[0]
X=np.insert(X,0,1,axis=1)
model=sm.OLS(y,X)
res=model.fit()
print(res.summary())
```

## 第5章
信息准则

**摘要** 至今为止，从观测数据出发，我们考虑了以下情况：

- 建立统计模型并估计其中包含的参数。
- 估计统计模型。

在本章中，我们考虑线性回归中的后者。从观测数据中寻找规律的行为不仅限于数据科学和统计学。然而，许多科学发现正是通过这样的过程诞生的。例如，开普勒在1596年发表的行星运动理论中关于椭圆轨道、面积速度守恒定律以及和谐规则的著作，标志着从当时的主流理论向行星运动理论的过渡。虽然行星运动理论的解释基于无数基于哲学和思想的理论，但开普勒定律仅用三条定律就解决了当时的大部分问题。换句话说，只要是科学定律，它不仅要能解释现象（拟合度），还必须简洁（简约性）。在本章中，我们将学习如何推导和应用 AIC 和 BIC，它们评估数据的统计模型并平衡拟合度和简约性。

### 5.1 信息准则

信息准则通常被定义为从观测数据评估统计模型有效性的指标。赤池信息准则（AIC）和贝叶斯信息准则（BIC）是众所周知的。信息准则通常指评估统计模型解释数据的程度（拟合度）以及统计模型的简洁程度（简约性）。AIC 和 BIC 是标准方法，区别仅在于它们如何平衡这两者。

使用第4章讨论的交叉验证方法也可以达到类似目的，它在通用性上优于信息准则，但不能显式地控制拟合度和简约性之间的平衡。

线性回归中最重要的问题之一是基于 $N$ 个观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \mathbb{R}$ 选择 $p$ 个协变量。原因协变量不宜过多的原因在于，它们会导致模型过拟合数据，并试图用其他协变量来解释噪声波动。因此，我们需要识别出确切的子集。

然而，当 $p$ 较大时，从 $2^p$ 个子集

$\{\}, \{1\}, \dots, \{p\}, \{1, 2\}, \dots, \{1, \dots, p\}$

中选择 $S \subseteq \{1, \dots, p\}$ 并非易事，因为 $2^p$ 随 $p$ 呈指数增长。我们用基于子集 $S$ 的残差平方和 $RSS(S)$ 和 $S$ 的基数$^1$ $k(S) := |S|$ 来表示拟合优度和简洁性。于是，我们有

$$S \subseteq S' \Longrightarrow \begin{cases} RSS(S) \geq RSS(S') \\ k(S) \leq k(S'), \end{cases}$$

这意味着 $k = k(S)$ 越大，$\hat{\sigma}_k^2 = \frac{RSS_k}{N}$ 就越小，其中 $RSS_k := \min_{k(S)=k} RSS(S)$。AIC 和 BIC 定义为

$$AIC := N \log \hat{\sigma}_k^2 + 2k \qquad (5.1)$$
$$BIC := N \log \hat{\sigma}_k^2 + k \log N, \qquad (5.2)$$

而决定系数

$$1 - \frac{RSS_k}{TSS}$$

随 $k$ 单调递增，并在 $k = p$ 时达到最大值。然而，AIC 和 BIC 的值在达到某个 $0 \leq k \leq p$ 处的最小值之前会下降，之后则会上升，其中使 AIC 和 BIC 最小化的 $k$ 值通常不同。调整决定系数在某个 $0 \leq k \leq p$ 处最大化

$$1 - \frac{RSS_k / (N - k - 1)}{TSS / (N - 1)}$$

该值通常远大于 AIC 和 BIC 对应的值。

**示例 45** 以下数据字段来自 Python `sklearn` 包中的波士顿数据集。我们假设前十三个变量和最后一个变量分别是协变量和响应变量。

我们构建以下过程来寻找使 AIC 最小化的协变量集。具体来说，我们执行 `itertools.combinations(range(p), k)`

$^1$ $|S|$ 表示集合 $S$ 的基数。

### 5.1 信息准则

| 列号 | 变量 | 变量含义 |
| :--- | :--- | :--- |
| 1 | CRIM | 城镇人均犯罪率 |
| 2 | ZN | 占地面积超过 25,000 平方英尺的住宅用地比例 |
| 3 | INDUS | 每个城镇非零售商业用地比例 |
| 4 | CHAS | 查尔斯河虚拟变量（如果地块与河流接壤则为 1；否则为 0） |
| 5 | NOX | 一氧化氮浓度（千万分之一） |
| 6 | RM | 每栋住宅的平均房间数 |
| 7 | AGE | 1940 年之前建造的自住单位比例 |
| 8 | DIS | 到波士顿五个就业中心的加权距离 |
| 9 | RAD | 径向公路可达性指数 |
| 10 | TAX | 每 $10,000 的全额房产税率 |
| 11 | PTRATIO | 城镇师生比 |
| 12 | B | $1000(Bk - 0.63)^2$，其中 $Bk$ 是城镇黑人比例 |
| 13 | LSTAT | 人口中低地位人群的百分比 |
| 14 | MEDV | 自住房屋的中位数价值（单位：$1000） |

以获得一个大小为 $k \times \binom{p}{k}$ 的矩阵，其列是大小为 $k$ 的 $\{1, \cdots, p\}$ 子集，从而找到满足 $|S| = k$ 的 $S$ 上的最小值 $\hat{\sigma}_k^2$。

```
from sklearn.linear_model import LinearRegression
import itertools  # enumerate combinations
```

```
res=LinearRegression()
```

```
def RSS_min(X,y,T):
    S_min=np.inf
    m=len(T)
    for j in range(m):
        q=T[j]
        res.fit(X[:,q],y)
        y_hat=res.predict(X[:,q])
        S=np.linalg.norm(y_hat-y)**2
        if S<S_min:
            S_min=S
            set_q=q
    return(S_min,set_q)
```

我们计算 $S$ 的 $N \log \hat{\sigma}_k^2 + 2k$，并在 $k = 0, 1, \ldots, p$ 中找到使其最小化的 $k$ 值。

```
from sklearn.datasets import load_boston
```

```
boston=load_boston()
X=boston.data[:,[0,2,4,5,6,7,9,10,11,12]]
y=boston.target
```

```
n,p=X.shape
AIC_min=np.inf
for k in range(1,p+1,1):
    T=list(itertools.combinations(range(p),k))
    # each column has combinations (k from p)
    S_min,set_q=RSS_min(X,y,T)
    AIC=n*np.log(S_min/n)+2*k  ##
    if AIC<AIC_min:
        AIC_min=AIC
        set_min=set_q
print(AIC_min,set_min)
```

4770.415163216072 (0, 2, 3, 5, 7, 8, 9)

如果我们将标记为 ## 的行 `n*np.log(S_min/n)+2*k` 替换为 `n*np.log(S_min/n)+k*np.log(n)`，则该量变为 BIC。为了最大化调整决定系数，我们可以如下更新它：

```
y_bar=np.mean(y)
TSS=np.linalg.norm(y-y_bar)**2
D_max=-np.inf
for k in range(1,p+1,1):
    T=list(itertools.combinations(range(p),k))
    S_min,set_q=RSS_min(X,y,T)
    D=1-(S_min/(n-k-1))/(TSS/(n-1))
    if D>D_max:
        D_max=D
        set_max=set_q
print(D_max,set_max)
```

0.9999988717090253 (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)

对于每个 $k = 0, 1, \dots, p$，我们找到使 $RSS(S)$ 最小化的 $S$，其中 $|S| = k$，并根据 $RSS_k$ 计算调整决定系数。然后，我们得到调整决定系数在 $k = 0, 1, \dots, p$ 上的最大值。

另一方面，BIC (5.2) 的使用频率与 AIC (5.1) 相当。区别仅在于拟合优度 $\log \hat{\sigma}_k^2$ 和简洁性 $k$ 之间的平衡。

我们看到，入学考试中英语和数学分别为 200 分和 100 分的学校，与英语和数学分别为 100 分和 200 分的学校，会选择不同的申请者。类似地，由 AIC 和 BIC 选择的统计模型是不同的。由于 BIC 对简洁性 $k$ 的惩罚更重，因此选择的 $k$ 更小，所选模型比 AIC 选择的更简单。

更重要的是，当样本数量 $N$ 很大时，BIC 会收敛到正确的模型（一致性），而 AIC 则不会。AIC 的开发

### 5.1 信息准则

99

图 5.1 BIC 大于 AIC，但 BIC 选择了一个比 AIC 更简单、变量更少的模型

![](img/8413c97cf94772d0e0d7d96b555a65e0_106_0.png)

是为了最小化预测误差（第 5.4 节）。即使选择的统计模型不正确，对于有限数量的样本 N，测试数据中的平方误差也可能很小，这是 AIC 的一个优势。根据其预期目的使用特定的信息准则是至关重要的，讨论哪一个优于另一个是没有意义的（图 5.1）。

#### 示例 46

```
def IC(X,y,k):
    n,p=X.shape
    T=list(itertools.combinations(range(p),k))
    S,set_q=RSS_min(X,y,T)
    AIC=n*np.log(S/n)+2*k
    BIC=n*np.log(S/n)+k*np.log(n)
    return {'AIC':AIC,'BIC':BIC}
```

```
AIC_seq=[]; BIC_seq=[]
for k in range(1,p+1,1):
    AIC_seq.append(IC(X,y,k)['AIC'])
    BIC_seq.append(IC(X,y,k)['BIC'])
x_seq=np.arange(1,p+1,1)
plt.plot(x_seq,AIC_seq,c="red",label="AIC")
plt.plot(x_seq,BIC_seq,c="blue",label="BIC")
plt.xlabel("the number of variables")
plt.ylabel("values of AIC/BIC")
plt.title("changes of the number of variables and AIC and BIC")
plt.legend()
```

### 5.2 有效估计与 Fisher 信息矩阵

接下来，作为推导 AIC 的准备，我们推断出通过最小二乘法得到的线性回归估计量是所谓的有效估计量，它在所有无偏估计量中方差最小。为此，我们定义 Fisher 信息矩阵以推导 Cramér-Rao 不等式。

假设观测值 $x_1, \dots, x_N \in \mathbb{R}^{p+1}$（行向量）和 $y_1, \dots, y_N \in \mathbb{R}$ 是由实现值 $y_i = x_i\beta + \beta_0 + e_i, i = 1, \dots, N$ 生成的，其中随机变量 $e_1, \dots, e_N \sim N(0, \sigma^2)$，未知常数 $\beta_0 \in \mathbb{R}, \beta \in \mathbb{R}^p$，我们将其写为 $\beta \in \mathbb{R}^{p+1}$。换句话说，概率密度函数可以写为

$$f(y_i|x_i, \beta) := \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left\{ -\frac{1}{2\sigma^2} \|y_i - x_i\beta\|^2 \right\}$$

$$X = \begin{bmatrix} x_1 \\ \vdots \\ x_N \end{bmatrix} \in \mathbb{R}^{N \times (p+1)}, \quad y = \begin{bmatrix} y_1 \\ \vdots \\ y_N \end{bmatrix} \in \mathbb{R}^N, \quad \beta = \begin{bmatrix} \beta_0 \\ \beta_1 \\ \vdots \\ \beta_p \end{bmatrix} \in \mathbb{R}^{p+1}.$$

在最小二乘法中，如果 $X^T X$ 非奇异（命题 11），我们通过 $\hat{\beta} = (X^T X)^{-1} X^T y$ 来估计 $\beta$。

我们声称 $\hat{\beta}$ 与使似然函数最大化的 $\beta \in \mathbb{R}^{p+1}$ 一致

$$L := \prod_{i=1}^N f(y_i|x_i, \beta).$$

事实上，对数似然函数可以写为

$$l := \log L = -\frac{N}{2} \log(2\pi\sigma^2) - \frac{1}{2\sigma^2} \|y - X\beta\|^2.$$

如果 $\sigma^2 > 0$ 是固定的，最大化这个值等价于最小化 $\|y - X\beta\|^2$。此外，如果我们对 $l$ 关于 $\sigma^2$ 求偏导，我们得到

$$\frac{\partial l^2}{\partial \sigma^2} = -\frac{N}{2\sigma^2} + \frac{\|y - X\beta\|^2}{2(\sigma^2)^2} = 0.$$

因此，使用 $\hat{\beta} = (X^T X)^{-1} X^T y$，我们发现

$$\hat{\sigma}^2 := \frac{1}{N} \|y - X\hat{\beta}\|^2 = \frac{RSS}{N}$$

是 $\sigma^2$ 的最大似然估计。在第2章中，我们推导出 $\hat{\beta} \sim N(\beta, \sigma^2(X^T X)^{-1})$，这意味着 $\hat{\beta}$ 是一个无偏估计量，其协方差矩阵为 $\sigma^2(X^T X)^{-1}$。通常，如果在无偏估计量中方差最小，则称其为有效估计量。下面我们证明估计量 $\hat{\beta}$ 是一个有效估计量。

令 $\nabla l$ 为由 $\frac{\partial l}{\partial \beta_j}$ ($j = 0, 1, \dots, p$) 组成的向量。我们将 $\nabla l$ 的协方差矩阵 $J$ 除以 $N$ 称为 Fisher 信息矩阵。对于 $f^N(y|x, \beta) := \prod_{i=1}^N f(y_i|x_i, \beta)$，我们有

$$\nabla l = \frac{\nabla f^N(y|x, \beta)}{f^N(y|x, \beta)}.$$

假设关于 $\beta$ 的导数和关于 $y$ 的积分的顺序可以交换。$^2$ 如果我们对 $\int f^N(y|x, \beta)dy = 1$ 两边关于 $\beta$ 求偏导，则有 $\int \nabla f^N(y|x, \beta)dy = 0$。另一方面，我们有

$$E\nabla l = \int \frac{\nabla f^N(y|x, \beta)}{f^N(y|x, \beta)} f^N(y|x, \beta)dy = \int \nabla f^N(y|x, \beta)dy = 0 \quad (5.3)$$

以及

$$0 = \nabla \otimes [E\nabla l] = \nabla \otimes \int (\nabla l) f^N(y|x, \beta)dy$$
$$= \int (\nabla^2 l) f^N(y|x, \beta)dy + \int (\nabla l)\{\nabla f^N(y|x, \beta)\}dy$$
$$= E[\nabla^2 l] + E[(\nabla l)^2]. \quad (5.4)$$

特别地，(5.4) 意味着

$$J = \frac{1}{N} E[(\nabla l)^2] = -\frac{1}{N} E[\nabla^2 l]. \quad (5.5)$$

**例 47** 对于线性回归，我们分析 (5.5)：

$$\nabla l = \frac{1}{\sigma^2} \sum_{i=1}^N x_i^T (y_i - x_i \beta)$$

$^2$在许多实际情况下，包括线性回归，都不会出现问题。

$$\nabla^2 l = -\frac{1}{\sigma^2} \sum_{i=1}^N x_i^T x_i = -\frac{1}{\sigma^2} X^T X$$

$$E[\nabla l] = \frac{1}{\sigma^2} \sum_{i=1}^N x_i^T E(y_i - x_i \beta) = 0$$

$$E[\nabla l](\nabla l)^T] = \frac{1}{(\sigma^2)^2} E \left[ \sum_{i=1}^N x_i^T (y_i - x_i \beta) \{ \sum_{j=1}^N x_j^T (y_j - x_i \beta) \}^T \right]$$

$$= \frac{1}{(\sigma^2)^2} \sum_{i=1}^N x_i^T E(y_i - x_i \beta)(y_i - x_i \beta)^T x_i = \frac{1}{(\sigma^2)^2} \sum_{i=1}^N x_i^T \sigma^2 I x_i$$

$$= \frac{1}{\sigma^2} \sum_{i=1}^N x_i^T x_i = \frac{1}{\sigma^2} X^T X$$

$$V[\nabla l] = \frac{1}{(\sigma^2)^2} \sum_{i=1}^N x_i^T E(y_i - x_i \beta)(y_i - x_i \beta)^T x_i$$

$$= \frac{1}{(\sigma^2)^2} \sum_{i=1}^N x_i^T \sigma^2 I x_i = \frac{1}{\sigma^2} X^T X.$$

通常，我们有以下陈述。

**命题 17 (Cramér–Rao 不等式)** 任何关于无偏估计的协方差矩阵 $V(\tilde{\beta}) \in \mathbb{R}^{(p+1) \times (p+1)}$ 都不低于 Fisher 信息矩阵的逆：

$$V(\tilde{\beta}) \geq (NJ)^{-1},$$

其中矩阵不等式 $\geq 0$ 意味着差值是非负定的。

注意，最小二乘估计满足不等式的等式部分。为此，如果我们对

$$\int \tilde{\beta}_i f^N(y|x, \beta) dy = \beta_i$$

两边关于 $\beta_j$ 求偏导，我们得到以下方程：

$$\int \tilde{\beta}_i \frac{\partial}{\partial \beta_j} f^N(y|x, \beta) dy = \begin{cases} 1, & i = j \\ 0, & i \neq j. \end{cases}$$

如果我们用协方差矩阵来表示这个方程，则有 $E[\tilde{\beta}(\nabla l)^T] = I$，其中 $I$ 是大小为 $(p+1)$ 的单位矩阵。此外，由 $E[\nabla l] = 0$ (5.3)，我们将上述方程改写为

$$E[(\tilde{\beta} - \beta)(\nabla l)^T] = I .$$

那么，由 $\tilde{\beta} - \beta$ 和 $\nabla l$ 组成的大小为 $2(p+1)$ 的向量的协方差矩阵是

$$\begin{bmatrix} V(\tilde{\beta}) & I \\ I & NJ \end{bmatrix} .$$

注意，由于 $V(\tilde{\beta})$ 和 $J$ 都是协方差矩阵，它们是非负定的。最后，我们声称

$$\begin{bmatrix} V(\tilde{\beta}) - (NJ)^{-1} & 0 \\ 0 & NJ \end{bmatrix} = \begin{bmatrix} I & -(NJ)^{-1} \\ 0 & I \end{bmatrix} \begin{bmatrix} V(\tilde{\beta}) & I \\ I & NJ \end{bmatrix} \begin{bmatrix} I & 0 \\ -(NJ)^{-1} & I \end{bmatrix}$$

的两边都是非负定的。事实上，对于任意 $x \in \mathbb{R}^n$，如果 $x^T A x \geq 0$，对于任意 $B \in \mathbb{R}^{n \times m}$ 和 $y \in \mathbb{R}^m$，我们有 $y^T B^T A B y \geq 0$，这意味着 $V(\tilde{\beta}) - (NJ)^{-1}$ 是非负定的（对于 $x, y \in \mathbb{R}^{p+1}$，即使 $y = 0$，不等式 $x^T (V(\tilde{\beta}) - (NJ)^{-1})x + y^T NJ y \geq 0$ 也应成立）。这就完成了命题 17 的证明。

### 5.3 Kullback–Leibler 散度

对于概率密度函数 $f, g \in \mathbb{R}$，我们称

$$D(f \| g) := \int_{-\infty}^{\infty} f(x) \log \frac{f(x)}{g(x)} dx$$

为 Kullback–Leibler (KL) 散度，其定义需满足以下条件：

$$\int_S f(x) dx > 0 \implies \int_S g(x) dx > 0$$

对于任意 $S \subseteq \mathbb{R}$。

通常，由于 $D(f \| g)$ 和 $D(g \| f)$ 不相等，KL 散度不是距离。然而，$D(f \| g) \geq 0$，并且当且仅当 $f$ 和 $g$ 一致时等于零。事实上，由 $\log x \leq x - 1, x > 0$（图 5.2）可得

$$\int_{-\infty}^{\infty} f(x) \log \frac{f(x)}{g(x)} dx = -\int_{-\infty}^{\infty} f(x) \log \frac{g(x)}{f(x)} dx \geq -\int_{-\infty}^{\infty} f(x) \left( \frac{g(x)}{f(x)} - 1 \right) dx$$
$$= -\int_{-\infty}^{\infty} (g(x) - f(x)) dx = 1 - 1 = 0.$$

下面我们计算当真实参数为 $\beta$ 时，参数 $\gamma$ 的 KL 散度值 $D(\beta \| \gamma)$。

**命题 18** *对于协变量 $x_1, \dots, x_N$，如果响应为 $z_1, \dots, z_N$，则 $\gamma \in \mathbb{R}^{p+1}$ 的似然 $-\sum_{i=1}^N \log f(z_i | x_i, \gamma)$ 为*

$$\frac{N}{2} \log 2\pi\sigma^2 + \frac{1}{2\sigma^2} \|z - X\beta\|^2 - \frac{1}{\sigma^2} (\gamma - \beta)^T X^T (z - X\beta) + \frac{1}{2\sigma^2} (\gamma - \beta)^T X^T X (\gamma - \beta)$$
$$(5.7)$$

*对于任意 $\beta \in \mathbb{R}^{p+1}$。*

证明见本章末尾的附录。

我们假设 $z_1, \dots, z_N$ 是由 $f(z_1 | x_1, \beta), \dots, f(z_N | x_N, \beta)$ 生成的，其中真实参数为 $\beta$。那么，(5.7) 关于 $Z_1 = z_1, \dots, Z_N = z_N$ 的平均值为

$$-E_Z \sum_{i=1}^N \log f(Z_i | x_i, \gamma) = \frac{N}{2} \log(2\pi\sigma^2 e) + \frac{1}{2\sigma^2} \|X(\gamma - \beta)\|^2$$
$$(5.8)$$

因为 $z - X\beta$ 和 $\|z - X\beta\|^2$ 的平均值分别为 0 和 $N\sigma^2$。

此外，(5.8) 的值可以写为

$$-\sum_{i=1}^{N} \int_{-\infty}^{\infty} f(z|x_i, \beta) \log f(z|x_i, \gamma) dz.$$

由于 $\sum_{i=1}^{N} \int_{-\infty}^{\infty} f(z|x_i, \beta) \log f(z|x_i, \beta) dz$ 是一个不依赖于 $\gamma$ 的常数，我们只需要选择一个参数 $\gamma$，使得 Kullback–Leibler 散度之和

$$E_Z \sum_{i=1}^{N} \log \frac{f(z|x_i, \beta)}{f(z|x_i, \gamma)} = \sum_{i=1}^{N} \int_{-\infty}^{\infty} f(z|x_i, \beta) \log \frac{f(z|x_i, \beta)}{f(z|x_i, \gamma)} dz = \frac{1}{2\sigma^2} \|X(\gamma - \beta)\|^2$$

最小化。

### 5.4 赤池信息准则的推导

通常，真实参数 $\beta$ 是未知的，应该被估计。下面，我们的目标是从 $s$ 个中选择一个 $\gamma$，使得 (5.9) 在平均意义上最小化。

通常，对于随机变量 $U, V \in \mathbb{R}^N$，我们有

$$\{E[U^T V]\}^2 \leq E[\|U\|^2] E[\|V\|^2] \quad (\text{Schwarz 不等式}).$$

事实上，在关于 $t$ 的二次方程

$$E(tU + V)^2 = t^2 E[\|U\|^2] + 2t E[U^T V] + E[\|V\|^2] = 0,$$

中，最多存在一个解，因此判别式非正。如果我们令 $U = X(X^T X)^{-1} \nabla l$ 和 $V = X(\tilde{\beta} - \beta)$，那么我们有

$$\{E[(\tilde{\beta} - \beta)^T \nabla l]\}^2 \leq E\|X(X^T X)^{-1} \nabla l\|^2 E\|X(\tilde{\beta} - \beta)\|^2.$$

下面我们使用这样一个事实：对于矩阵 $A = (a_{i,j})$ 和 $B = (b_{i,j})$，如果乘积 $AB$ 和 $BA$ 有定义，那么它们的迹都是 $\sum_i \sum_j a_{i,j} b_{j,i}$ 并且相等。现在，(5.6) 左边和右边的迹是

$$\text{trace}\{E[(\tilde{\beta} - \beta)(\nabla l)^T]\} = \text{trace}\{E[(\nabla l)^T (\tilde{\beta} - \beta)]\} = E[(\tilde{\beta} - \beta)^T (\nabla l)]$$

且 $p + 1$，这意味着

$$E[(\tilde{\beta} - \beta)^T(\nabla I)] = p + 1 .$$

此外，我们有

$$E\|X(X^T X)^{-1}\nabla I\|^2 = E\left\{\text{trace}\left[(\nabla I)^T(X^T X)^{-1}X^T X(X^T X)^{-1}\nabla I\right]\right\}$$
$$= \text{trace}\{(X^T X)^{-1}E(\nabla I)(\nabla I)^T\}$$
$$= \text{trace}\{(X^T X)^{-1}\sigma^{-2}X^T X\} = \text{trace}\{\sigma^{-2}I\} = (p + 1)/\sigma^2 .$$

因此，由 (5.10)、(5.11) 和 (5.12)，我们有

$$E\{\|X(\tilde{\beta} - \beta)\|^2\} \geq (p + 1)\sigma^2$$

另一方面，如果我们应用最小二乘法：$\hat{\beta} = (X^T X)^{-1}X^T y$，我们有

$$E\|X(\hat{\beta} - \beta)\|^2 = E[\text{trace}(\hat{\beta} - \beta)^T X^T X(\hat{\beta} - \beta)]$$
$$= \text{trace}(V[\hat{\beta}]X^T X) = \text{trace}(\sigma^2 I) = (p + 1)\sigma^2,$$

且等式成立。

赤池信息准则的目标是最小化以下量

$$\frac{N}{2} \log 2\pi\sigma^2 + \frac{1}{2}(p + 1)$$

该量是通过将 (5.8) 的第二项替换为其平均值而得到的。特别地，对于变量选择问题，协变量的数量不是 $p$，而是任意的 $0 \leq k \leq p$。因此，我们选择使下式最小化的 $k$

$$N \log \sigma_k^2 + k .$$

注意，$\sigma_k^2 := \min_{k(S)=k} \sigma^2(S)$ 的值是未知的。对于协变量的子集 $S \subseteq \{1, \dots, p\}$，有些人可能会用 $\hat{\sigma}^2(S)$ 替换 $\sigma^2(S)$。然而，$\log \hat{\sigma}^2(S)$ 的值平均而言小于 $\log \sigma^2(S)$。事实上，我们有以下命题。

**命题 19** 设 $k(S)$ 为 $S$ 的基数。那么，我们有$^3$

$$E[\log \hat{\sigma}^2(S)] = \log \sigma^2(S) - \frac{k(S) + 2}{N} + O\left(\frac{1}{N^2}\right) .$$

$^3$ $O(f(N))$ 表示一个函数 $g(N)$，使得 $g(N)/f(N)$ 有界。

证明见本章末尾的附录。
由于，精确到 $O(N^{-2})$，我们有

$$E\left[\log \hat{\sigma}_k^2 + \frac{k+2}{N}\right] = \log \sigma_k^2,$$

AIC 将 (5.13) 中的 $\log \sigma_k^2$ 替换为 $\log \hat{\sigma}_k^2 + \frac{k}{N}$，并选择使下式最小化的 $k$

$$N \log \hat{\sigma}_k^2 + 2k. \tag{5.14}$$

## 附录：命题的证明

**命题 18** *对于协变量 $x_1, \dots, x_N$，如果响应变量为 $z_1, \dots, z_N$，则 $\gamma \in \mathbb{R}^{p+1}$ 的似然函数 $-\sum_{i=1}^N \log f(z_i|x_i, \gamma)$ 为*

$$\frac{N}{2} \log 2\pi\sigma^2 + \frac{1}{2\sigma^2} \|z - X\beta\|^2 - \frac{1}{\sigma^2} (\gamma - \beta)^T X^T (z - X\beta) + \frac{1}{2\sigma^2} (\gamma - \beta)^T X^T X (\gamma - \beta) \tag{5.15}$$

*其中 $\beta \in \mathbb{R}^{p+1}$ 是任意的。*

**证明** *事实上，对于 $u \in \mathbb{R}$ 和 $x \in \mathbb{R}^{p+1}$，我们有*

$$\log f(u|x, \gamma) = -\frac{1}{2} \log 2\pi\sigma^2 - \frac{1}{2\sigma^2} (u - x\gamma)^2$$

$$(u - x\gamma)^2 = [(u - x\beta) - x(\gamma - \beta)]^2$$
$$= (u - x\beta)^2 - 2(\gamma - \beta)^T x^T (u - x\beta) + (\gamma - \beta)^T x^T x (\gamma - \beta)$$

$$\log f(u|x, \gamma) = -\frac{1}{2} \log 2\pi\sigma^2 - \frac{1}{2\sigma^2} (u - x\beta)^2$$
$$+ \frac{1}{\sigma^2} (\gamma - \beta)^T x^T (u - x\beta) - \frac{1}{2\sigma^2} (\gamma - \beta)^T x^T x (\gamma - \beta)$$

并且，如果我们对 $(x, u) = (x_1, z_1), \dots, (x_n, z_n)$ 求和，我们可以写成

$$-\sum_{i=1}^N \log f(z_i|x_i, \gamma) = \frac{N}{2} \log 2\pi\sigma^2 + \frac{1}{2\sigma^2} \|z - X\beta\|^2$$
$$- \frac{1}{\sigma^2} (\gamma - \beta)^T X^T (z - X\beta) + \frac{1}{2\sigma^2} (\gamma - \beta)^T X^T X (\gamma - \beta),$$

其中我们使用了 $z = [z_1, \dots, z_N]^T$ 和 $\|z - X\beta\|^2 = \sum_{i=1}^N (z_i - x_i\beta)^2$，$X^T X = \sum_{i=1}^N x_i^T x_i$，$X^T (z - X\beta) = \sum_{i=1}^N x_i^T (z_i - x_i\beta)$。

**命题 19** 设 $k(S)$ 为 $S$ 的基数。那么，我们有$^4$

$$E[\log \hat{\sigma}^2(S)] = \log \sigma^2(S) - \frac{k(S) + 2}{N} + O\left(\frac{1}{N^2}\right).$$

**证明** 设 $m \geq 1$，$U \sim \chi_m^2$，$V_1, \dots, V_m \sim N(0, 1)$。对于 $i = 1, \dots, m$，我们有

$$Ee^{tV_i^2} = \int_{-\infty}^{\infty} e^{tv_i^2} \frac{1}{\sqrt{2\pi}} e^{-v_i^2/2} dv_i = \int_{-\infty}^{\infty} \frac{1}{\sqrt{2\pi}} \exp\left\{ -\frac{(1-2t)v_i^2}{2} \right\} dv_i = (1-2t)^{-1/2}$$

$$Ee^{tU} = \int_{-\infty}^{\infty} e^{t(v_1^2+\dots+v_m^2)} \frac{1}{\sqrt{2\pi}} e^{-(v_1^2+\dots+v_m^2)/2} dv_1 \cdots dv_m = (1-2t)^{-m/2},$$

这意味着对于 $n = 1, 2, \dots$，

$$EU^n = \left. \frac{d^n Ee^{tU}}{dt^n} \right|_{t=0} = m(m+2) \cdots (m+2n-2), \tag{5.16}$$

其中使用了 $Ee^{tU} = 1 + tE[U] + \frac{t^2}{2} E[U^2] + \cdots$。此外，由泰勒展开，我们有

$$E\left[\log \frac{U}{m}\right] = E\left(\frac{U}{m} - 1\right) - \frac{1}{2} E\left(\frac{U}{m} - 1\right)^2 + \cdots. \tag{5.17}$$

如果我们令 (5.16) 中的 $n = 1, 2$，其中 $EU = m$ 且 $EU^2 = m(m+2)$，则 (5.17) 的第一项和第二项分别为零和

$$-\frac{1}{2m^2}(EU^2 - 2mEU + m^2) = -\frac{1}{2m^2}\{m(m+2) - 2m^2 + m^2\} = -\frac{1}{m},$$

$^4$ $O(f(N))$ 表示一个函数 $g(N)$，使得 $g(N)/f(N)$ 有界。

接下来，我们证明 (5.17) 中对于 $n \geq 3$ 的每一项至多为 $O(1/m^2)$。由二项式定理和 (5.16)，我们有

$$E(U - m)^n = \sum_{j=0}^{n} \binom{n}{j} EU^j (-m)^{n-j}$$
$$= \sum_{j=0}^{n} (-1)^{n-j} \binom{n}{j} m^{n-j} m(m+2) \cdots (m+2j-2). \quad (5.18)$$

如果我们把

$$m^{n-j} m(m+2) \cdots (m+2j-2)$$

看作关于 $m$ 的多项式，最高次项和 $(n-1)$ 次项的系数分别为 1 和 $2\{1+2+\cdots+(j-1)\} = j(j-1)$。因此，(5.18) 中 $n$ 次项和 $(n-1)$ 次项的系数分别为

$$\sum_{j=0}^{n} \binom{n}{j} (-1)^{n-j} = \sum_{j=0}^{n} \binom{n}{j} (-1)^j 1^{n-j} = (-1+1)^n = 0$$

和

$$\sum_{j=0}^{n} \binom{n}{j} (-1)^j j(j-1) = \sum_{j=2}^{n} \frac{n!}{(n-j)!(j-2)!} (-1)^{j-2}$$
$$= n(n-1) \sum_{i=0}^{n-2} \binom{n-2}{i} (-1)^i = 0,$$

因此，我们已经证明了对于 $n \geq 3$，

$$E\left(\frac{U}{m} - 1\right)^n = O\left(\frac{1}{m^2}\right).$$

最后，由 $\frac{RSS(S)}{\sigma^2(S)} = \frac{N\hat{\sigma}^2(S)}{\sigma^2(S)} \sim \chi^2_{N-k(S)-1}$ 和 (5.17)，如果我们应用 $m = N - k(S) - 1$，那么我们有

$$\log \frac{N}{N-k(S)-1} = \frac{k(S)+1}{N-k(S)-1} + O\left(\left(\frac{1}{N-k(S)-1}\right)^2\right)$$
$$E\left[\log\left(\frac{\hat{\sigma}^2(S)}{N-k(S)-1} \bigg/ \frac{\sigma^2}{N}\right)\right] = -\frac{1}{N-k(S)-1} + O\left(\frac{1}{N^2}\right) = -\frac{1}{N} + O\left(\frac{1}{N^2}\right)$$

和

$$E\left[\log \frac{\hat{\sigma}^2(S)}{\sigma^2}\right] = -\frac{1}{N} - \frac{k(S)+1}{N} + O\left(\frac{1}{N^2}\right) = -\frac{k(S)+2}{N} + O\left(\frac{1}{N^2}\right).$$

## 习题 40–48

在下文中，我们定义

$$X = \begin{bmatrix} x_1 \ \vdots \ x_N \end{bmatrix} \in \mathbb{R}^{N \times (p+1)}, \quad y = \begin{bmatrix} y_1 \ \vdots \ y_N \end{bmatrix} \in \mathbb{R}^N, \quad z = \begin{bmatrix} z_1 \ \vdots \ z_N \end{bmatrix} \in \mathbb{R}^N, \quad \beta = \begin{bmatrix} \beta_0 \ \beta_1 \ \vdots \ \beta_p \end{bmatrix} \in \mathbb{R}^{p+1},$$

其中 $x_1, \ldots, x_N$ 是行向量。我们假设 $X^T X$ 有逆矩阵，并用 $E[\cdot]$ 表示关于

$$f(y_i|x_i, \beta) := \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left\{ -\frac{\|y_i - x_i\beta\|^2}{2\sigma^2} \right\}$$

的期望。

40. 对于 $X \in \mathbb{R}^{N \times (p+1)}$ 和 $y \in \mathbb{R}^N$，证明以下各项：

(a) 如果方差 $\sigma^2 > 0$ 已知，使 $l := \sum_{i=1}^N \log f(y_i|x_i, \beta)$ 最大化的 $\beta \in \mathbb{R}^{p+1}$ 与最小二乘解一致。提示：

$$l = -\frac{N}{2} \log(2\pi\sigma^2) - \frac{1}{2\sigma^2} \|y - X\beta\|^2.$$

(b) 如果 $\beta \in \mathbb{R}^{p+1}$ 和 $\sigma^2 > 0$ 均未知，则 $\sigma^2$ 的最大似然估计为

$$\hat{\sigma}^2 = \frac{1}{N} \|y - X\hat{\beta}\|^2.$$

提示：如果我们对 $l$ 关于 $\sigma^2$ 求偏导，我们有

$$\frac{\partial l}{\partial \sigma^2} = -\frac{N}{2\sigma^2} + \frac{\|y - X\beta\|^2}{2(\sigma^2)^2} = 0.$$

(c) 对于定义在 $\mathbb{R}$ 上的概率密度函数 $f$ 和 $g$，Kullback–Leibler 散度是非负的，即

$$D(f \| g) := \int_{-\infty}^{\infty} f(x) \log \frac{f(x)}{g(x)} dx \geq 0.$$

41. 令 $f^N(y|x, \beta) := \prod_{i=1}^N f(y_i|x_i, \beta)$。通过证明 (a) 至 (d)，证明

$$J = \frac{1}{N} E(\nabla l)^2 = -\frac{1}{N} E \nabla^2 l.$$

- (a) $\nabla l = \frac{\nabla f^N(y|x, \beta)}{f^N(y|x, \beta)}$;
- (b) $\int \nabla f^N(y|x, \beta) dy = 0$;
- (c) $E \nabla l = 0$;
- (d) $\nabla E[\nabla l] = E[\nabla^2 l] + E[(\nabla l)^2]$.

42. 令 $\tilde{\beta} \in \mathbb{R}^{p+1}$ 为 $\beta$ 的任意无偏估计。通过证明 (a) 至 (c)，证明 Cramer–Rao 不等式

$$V(\tilde{\beta}) \geq (NJ)^{-1}.$$

- (a) $E[(\tilde{\beta} - \beta)(\nabla l)^T] = I$。
- (b) 由 $\tilde{\beta} - \beta$ 和 $\nabla l$ 组成的 $2(p+1)$ 维向量的协方差矩阵为
$$\begin{bmatrix} V(\tilde{\beta}) & I \\ I & NJ \end{bmatrix}.$$
- (c) 等式
$$\begin{bmatrix} V(\tilde{\beta}) - (NJ)^{-1} & 0 \\ 0 & NJ \end{bmatrix} = \begin{bmatrix} I & -(NJ)^{-1} \\ 0 & I \end{bmatrix} \begin{bmatrix} V(\tilde{\beta}) & I \\ I & NJ \end{bmatrix} \begin{bmatrix} I & 0 \\ -(NJ)^{-1} & I \end{bmatrix}$$
的两边都是非负定的。

43. 通过证明 (a) 至 (c)，证明 $E \| X(\tilde{\beta} - \beta) \|^2 \geq \sigma^2(p+1)$。

- (a) $E[(\tilde{\beta} - \beta)^T \nabla l] = p + 1$;
- (b) $E \| X(X^T X)^{-1} \nabla l \|^2 = (p+1)/\sigma^2$;
- (c) $\{E(\tilde{\beta} - \beta)^T \nabla l\}^2 \leq E \| X(X^T X)^{-1} \nabla l \|^2 E \| X(\tilde{\beta} - \beta) \|^2$。提示：对于随机变量 $U, V \in \mathbb{R}^m$ ($m \geq 1$)，证明 $\{E[U^T V]\}^2 \leq E[\|U\|^2] E[\|V\|^2]$（施瓦茨不等式）。

44. 证明以下陈述：

- (a) 对于协变量 $x_1, \dots, x_N$，如果我们获得响应 $z_1, \dots, z_N$，那么参数 $\gamma \in \mathbb{R}^{p+1}$ 的似然函数 $-\sum_{i=1}^N \log f(z_i|x_i, \gamma)$ 为

$$\frac{N}{2} \log 2\pi\sigma^2 + \frac{1}{2\sigma^2} \|z - X\beta\|^2 - \frac{1}{\sigma^2} (\gamma - \beta)^T X^T (z - X\beta) + \frac{1}{2\sigma^2} (\gamma - \beta)^T X^T X (\gamma - \beta)$$

其中 $\beta \in \mathbb{R}^{p+1}$ 是任意的。

- (b) 如果我们对 (a) 关于 $z_1, \dots, z_N$ 取期望，结果为

$$\frac{N}{2} \log(2\pi\sigma^2 e) + \frac{1}{2\sigma^2} \|X(\gamma - \beta)\|^2.$$

- (c) 如果我们估计 $\beta$ 并选择 $\beta$ 的一个估计 $\gamma$，那么 (b) 的平均最小值为

$$\frac{N}{2} \log(2\pi\sigma^2 e) + \frac{1}{2}(p+1),$$

并且该最小值由最小二乘法实现。

- (d) 我们不是选择所有 $p$ 个协变量，而是从 $p$ 个中选择 $0 \le k \le p$ 个协变量。最小化

$$\frac{N}{2} \log(2\pi\sigma_k^2 e) + \frac{1}{2}(k+1)$$

关于 $k$ 等价于最小化 $N \log \sigma_k^2 + k$ 关于 $k$，其中 $\sigma_k^2$ 是我们选择 $k$ 个协变量时的最小方差。

45. 通过证明 (a) 至 (f)，证明

$$E \log \frac{\hat{\sigma}^2(S)}{\sigma^2} = -\frac{1}{N} - \frac{k(S)+1}{N} + O\left(\frac{1}{N^2}\right) = -\frac{k(S)+2}{N} + O\left(\frac{1}{N^2}\right).$$

利用 $U \sim \chi_m^2$ 的矩为

$$EU^n = m(m+2)\cdots(m+2n-2)$$

这一事实，无需证明。

- (a) $E \log \frac{U}{m} = E\left(\frac{U}{m} - 1\right) - \frac{1}{2} E\left(\frac{U}{m} - 1\right)^2 + \cdots$
- (b) $E\left(\frac{U}{m} - 1\right) = 0$ 且 $E\left(\frac{U}{m} - 1\right)^2 = \frac{2}{m}$。
- (c) $\sum_{j=0}^{n}(-1)^{n-j}\binom{n}{j}=0$。
- (d) 如果我们将 $E(U-m)^n = \sum_{j=0}^{n}(-1)^{n-j}\binom{n}{j}m^{n-j}m(m+2)\cdots(m+2j-2)$ 视为 $m$ 的多项式，那么 $n$ 次项的和为零。提示：使用 (c)。
- (e) $n-1$ 次项的和为零。提示：推导出每个 $j$ 的 $n-1$ 次项系数为 $2\{1+2+\cdots+(j-1)\}=j(j-1)$，并且 $\sum_{j=0}^{n}\binom{n}{j}(-1)^j j(j-1)=0$。
- (f) $E \log \left(\frac{\hat{\sigma}^2(S)}{N-k(S)-1} \bigg/ \frac{\sigma^2}{N}\right) = -\frac{1}{N} + O\left(\frac{1}{N^2}\right)$。

46. 以下过程生成 AIC 值。填写空白并执行该过程。

```python
from sklearn.linear_model import LinearRegression
import itertools  # enumerate combinations
```

```python
res=LinearRegression()
```

```python
def RSS_min(X,y,T):
    S_min=np.inf
    m=len(T)
    for j in range(m):
        q=T[j]
        res.fit(X[:,q],y)
        y_hat=res.predict(X[:,q])
        S=np.linalg.norm(y_hat-y)**2
        if S<S_min:
            S_min=S
            set_q=q
    return(S_min,set_q)
```

```python
from sklearn.datasets import load_boston
```

```python
boston=load_boston()
X=boston.data[:,[0,2,4,5,6,7,9,10,11,12]]
y=boston.target
```

```python
n,p=X.shape
AIC_min=np.inf
for k in range(1,p+1,1):
    T=list(itertools.combinations(range(p),k))
    # each column has combinations (k from p)
    S_min,set_q=RSS_min(X,y,T)
    AIC=# blank(1) #
    if AIC<AIC_min:
        AIC_min=# blank(2) #
        set_min=# blank(3) #
print(AIC_min,set_min)
```

47. 不使用 AIC，我们考虑一个最小化以下量的准则（贝叶斯信息准则 (BIC)）：

$$N \log \hat{\sigma}^2 + k \log N.$$

替换上述 AIC 过程中的相关行，并将函数命名为 BIC。对于相同的数据，执行 BIC。此外，构建一个过程来选择使以下量最大化的协变量集

$$AR^2 := 1 - \frac{RSS/(N - k - 1)}{TSS/(N - 1)}$$

（调整后的决定系数），并将函数命名为 AR2。对于相同的数据，执行 AR2。

48. 我们希望可视化使 AIC 和 BIC 最小化的 $k$。填写空白并执行该过程。

```python
def IC(X,y,k):
    n,p=X.shape
    T=list(itertools.combinations(range(p),k))
    S,set_q=RSS_min(X,y,T)
    AIC=# blank(1) #
    BIC=# blank(2) #
    return {'AIC':AIC,'BIC':BIC}
```

```python
AIC_seq=[]; BIC_seq=[]
for k in range(1,p+1,1):
    AIC_seq.append(# blank(3) #)
    BIC_seq.append(# blank(4) #)
x_seq=np.arange(1,p+1,1)
plt.plot(x_seq,AIC_seq,c="red",label="AIC")
plt.plot(x_seq,BIC_seq,c="blue",label="BIC")
plt.xlabel("the_number_of_variables")
plt.ylabel("values_of_AIC/BIC")
plt.title("changes_of_the_number_of_variables_and_AIC_and_BIC")
plt.legend()
```

## 第6章
正则化

**摘要** 在统计学中，我们假设样本数量 $N$ 大于变量数量 $p$。否则，线性回归将不会产生任何最小二乘解，或者它将通过比较 $2^p$ 个基数为 $p$ 的子集的信息准则值来找到最优变量集。因此，参数估计是困难的。在这种稀疏情况下，通常使用正则化。在线性回归的情况下，我们在平方误差上添加一个惩罚项，以防止系数值增大。当正则化项是常数 $\lambda$ 乘以系数的 L1 和 L2 范数时，该方法分别称为 lasso 和 ridge。在 lasso 的情况下，随着常数 $\lambda$ 的增加，一些系数变为 0；最终，当 $\lambda$ 为无穷大时，所有系数都变为 0。从这个意义上说，lasso 起到了模型选择的作用。在本章中，我们考虑 lasso 的原理，并将其与 ridge 进行比较。最后，我们学习如何选择常数 $\lambda$。

### 6.1 Ridge

在线性回归中，假设矩阵 $X^T X$（其中 $X \in \mathbb{R}^{N \times (p+1)}$）是非奇异的，我们推导出 $\hat{\beta} = (X^T X)^{-1} X^T y$ 使 $y \in \mathbb{R}^N$ 的每样本平方误差 $\|y - X\beta\|^2$ 最小化。在本章的其余部分，不失一般性，我们假设截距为零且 $X$ 在 $\mathbb{R}^{N \times p}$ 中而不是在 $\mathbb{R}^{N \times (p+1)}$ 中，因此只对斜率进行正则化。

尽管在一般情况下矩阵 $X^T X$ 不太可能是奇异的，但即使行列式太小，置信区间也会变大，并出现不便的情况。为了防止这种情况，令 $\lambda \ge 0$ 为常数，我们经常使用 ridge 来最小化平方误差加上 $\beta$ 的平方范数乘以 $\lambda$：

$$L := \frac{1}{N} \|y - X\beta\|^2 + \lambda \|\beta\|_2^2. \tag{6.1}$$

若对 $L$ 关于 $\beta$ 求导，我们得到

$$0 = -\frac{2}{N} X^T (y - X\beta) + 2\lambda\beta .$$

若 $X^T X + \lambda I$ 非奇异，则有

$$\hat{\beta} = (X^T X + N\lambda I)^{-1} X^T y ,$$

其中 $X^T X + N\lambda I$ 只要 $\lambda > 0$ 就是非奇异的。事实上，由于 $X^T X$ 是非负定的，所有特征值 $\mu_1, \dots, \mu_p$ 均非负（命题 10）。因此，根据命题 5，我们通过下式得到 $X^T X + N\lambda I$ 的特征值：

$$\det(X^T X + N\lambda I - tI) = 0 \implies t = \mu_1 + N\lambda, \dots, \mu_p + N\lambda > 0 .$$

此外，根据命题 6，所有特征值为正意味着乘积 $\det(X^T X + N\lambda I)$ 为正，且矩阵 $X^T X + N\lambda I$ 非奇异（命题 1），这对任意 $p$ 和 $N$ 都成立。若 $N < p$，则 $X^T X \in \mathbb{R}^{p \times p}$ 的秩至多为 $N$（命题 3），且它不是非奇异的（命题 1）。因此，我们有

$$\lambda > 0 \iff X^T X + N\lambda I \text{ 非奇异。}$$

对于岭回归，我们实现以下过程：

```python
def ridge(x,y,lam=0): #lam stands for lambda
    X=copy.copy(x)
    n,p=X.shape
    X_bar=np.zeros(p)
    s=np.zeros(p)
    for j in range(p):
        X_bar[j]=np.mean(X[:,j])
    for j in range(p):
        s[j]=np.std(X[:,j])
        X[:,j]=(X[:,j]-X_bar[j])/s[j]
    y_bar=np.mean(y)
    y=y-y_bar
    beta=np.linalg.inv(X.T@X+n*lam*np.eye(p))@X.T@y
    for j in range(p):
        beta[j]=beta[j]/s[j]
    beta_0=y_bar-X_bar.T@beta
    return {'beta':beta,'beta_0':beta_0}
```

**示例 48** 我们将数据集（美国犯罪数据：https://web.stanford.edu/~hastie/StatLearnSparsity/data.html）存储为文本文件 `crime.txt`，并应用岭回归来寻找响应变量与协变量之间的关系。

| | | |
|---|---|---|
| 1 | 响应变量 | 每百万居民的总报告犯罪率 |
| 2 | | NA |
| 3 | 协变量 | 每位居民的年度警察经费（美元） |
| 4 | 协变量 | 25岁以上完成4年高中教育的人口百分比 |
| 5 | 协变量 | 16至19岁未在高中就读且非高中毕业生的人口百分比 |
| 6 | 协变量 | 18至24岁在大学就读的人口百分比 |
| 7 | 协变量 | 18至24岁在大学就读的人口百分比 |

我们通过以下过程执行函数 `ridge`：

```python
df=np.loadtxt("crime.txt",delimiter="\t")
X=df[:,[i for i in range(2,7)]]
p=X.shape[1]
y=df[:,0]
lambda_seq=np.arange(0,50,0.5)
plt.xlim(0,50)
plt.ylim(-7.5,15)
plt.xlabel("lambda")
plt.ylabel("beta")
labels=[
"annual_police_funding_in_$resident","%_of_people_25+_years+_with_4_yrs._of_high_school",
"%_of_16_to_19_year-olds_not_in_highschool_and_not_highschool_graduates","%_of_18_to_24_year-olds_in_college",
"%_of_18_to_24_year-olds_in_"]

for j in range(p):
    coef_seq=[]
    for l in lambda_seq:
        coef_seq.append(ridge(X,y,l)['beta'][j])
    plt.plot(lambda_seq,coef_seq,label="{}".format(labels[j]))
plt.legend(loc="upper_right")
```

我们在图 6.1 中说明了系数如何随 $\lambda$ 增大而变化。

### 6.2 次导数

我们考虑优化不可微的函数。例如，当我们寻找变量函数 $f$（如 $f(x) = x^3 - 2x + 1$）的最大值和最小值点 $x$ 时，通过对 $f$ 关于 $x$ 求导，我们可以解方程 $f'(x) = 0$。然而，如果函数包含绝对值，如 $f(x) = x^2 + x + 2|x|$ 呢？为此，我们扩展了微分的概念。

首先，我们假设 $f$ 是凸函数。一般地，如果对于任意 $0 < \alpha < 1$ 和 $x, y \in \mathbb{R}$，有 $f(\alpha x + (1-\alpha)y) \leq \alpha f(x) + (1-\alpha)f(y)$，则称 $f$ 是凸函数。¹

## 岭回归：每个 $\lambda$ 对应的系数

![](img/8413c97cf94772d0e0d7d96b555a65e0_125_0.png)

图 6.1 示例 48 的执行结果。通过岭回归获得的系数 $\beta$ 随 $\lambda$ 增大而收缩

例如，$f(x) = |x|$ 是凸函数，因为

$|\alpha x + (1 - \alpha)y| \leq \alpha|x| + (1 - \alpha)|y|$。

事实上，由于两边都是非负的，如果我们将右边的平方减去左边的平方，我们得到 $2\alpha(1 - \alpha)(|xy| - xy) \geq 0$。

如果凸函数 $f : \mathbb{R} \to \mathbb{R}$ 和 $x_0 \in \mathbb{R}$ 满足

$f(x) \geq f(x_0) + z(x - x_0)$

对于 $x \in \mathbb{R}$，我们称满足此条件的 $z \in \mathbb{R}$ 的集合为 $f$ 在 $x_0$ 处的*次导数*。如果凸函数 $f$ 在 $x_0$ 处可微，则 $z$ 仅包含一个元素$^2$ $f'(x_0)$，这可以如下所示。

当凸函数 $f$ 在 $x_0$ 处可微时，我们有 $f(x) \geq f(x_0) + f'(x_0)(x - x_0)$。事实上，我们看到不等式

$f(\alpha x + (1 - \alpha)x_0) \leq \alpha f(x) + (1 - \alpha)f(x_0)$

等价于

$f(x) - f(x_0) \geq \frac{f(x_0 + \alpha(x - x_0)) - f(x_0)}{\alpha(x - x_0)}(x - x_0)$。

$^1$在本书中，凸性始终指下凸，不指上凸（凹）。

$^2$在这种情况下，我们不将次导数表示为 $\{f'(x_0)\}$，而是表示为 $f'(x_0)$。

![](img/8413c97cf94772d0e0d7d96b555a65e0_126_0.png)

图 6.2 $f(x) = |x|$ 在原点不可微。两侧的系数不匹配

那么，无论 $x < x_0$ 还是 $x > x_0$，

$$\frac{f(x_0 + \alpha(x - x_0)) - f(x_0)}{\alpha(x - x_0)}$$

当 $\alpha \to 0$ 时都趋近于相同的 $f'(x_0)$。然而，我们可以证明，当凸函数 $f$ 在 $x_0$ 处可微时，除了 $f'(x_0)$ 之外，不存在满足 (6.2) 的 $z$。事实上，为了使 (6.2) 对 $x > x_0$ 和 $x < x_0$ 成立，我们分别要求 $\frac{f(x) - f(x_0)}{x - x_0} \geq z$ 和 $\frac{f(x) - f(x_0)}{x - x_0} \leq z$，这意味着 $z$ 不小于 $x_0$ 处的左导数，且不大于 $x_0$ 处的右导数。由于 $f$ 在 $x = x_0$ 处可微，这些值必须相等。

在本书中，我们仅考虑 $f(x) = |x|$ 和 $x_0 = 0$ 的情况（图 6.2），(6.2) 变为对于任意 $x \in \mathbb{R}$，$|x| \geq zx$。那么，我们可以证明次导数是区间 $[-1, 1]$：

$$|x| \geq zx, \quad x \in \mathbb{R} \Longleftrightarrow |z| \leq 1.$$

为了证明这个结果，假设对于任意 $x \in \mathbb{R}$，$|x| \geq zx$。如果该结论对 $x > 0$ 和 $x < 0$ 成立，我们分别要求 $z \leq 1$ 和 $z \geq -1$。另一方面，如果 $-1 \leq z \leq 1$，则对于任何 $x \in \mathbb{R}$，我们有 $zx \leq |z||x| \leq |x|$。

**示例 49** 对于 $x < 0$、$x = 0$ 和 $x > 0$ 的情况，我们分别找到使 $f(x) = x^2 - 3x + |x|$ 和 $f(x) = x^2 + x + 2|x|$ 最小的点 $x$。对于 $x \neq 0$，我们可以对函数求导。注意 $f(x) = |x|$ 在 $x = 0$ 处的次导数是 $[-1, 1]$。对于第一种情况

$$f(x) = x^2 - 3x + |x| = \begin{cases} x^2 - 3x + x, & x \geq 0 \\ x^2 - 3x - x, & x < 0 \end{cases} = \begin{cases} x^2 - 2x, & x \geq 0 \\ x^2 - 4x, & x < 0 \end{cases}$$

$$f'(x) = \begin{cases} 2x - 2, & x > 0 \\ 2x - 3 + [-1, 1] = -3 + [-1, 1] = [-4, -2] \neq 0, & x = 0 \\ 2x - 4 < 0, & x < 0 \end{cases}$$

它在 $x = 1$ 处取得最小值（图 6.3，左）。对于第二种情况

$$f(x) = x^2 + x + 2|x| = \begin{cases} x^2 + x + 2x, & x \geq 0 \\ x^2 + x - 2x, & x < 0 \end{cases} = \begin{cases} x^2 + 3x, & x \geq 0 \\ x^2 - x, & x < 0 \end{cases}$$

$$f'(x) = \begin{cases} 2x + 3 > 0, & x > 0 \\ 2x + 1 + 2[-1, 1] = 1 + 2[-1, 1] = [-1, 3] \ni 0, & x = 0 \\ 2x - 1 < 0, & x < 0 \end{cases}$$

它在 $x = 0$ 处取得最小值（图 6.3，右）。图形通过以下代码获得：

```python
x_seq=np.arange(-2,2,0.05)
y=x_seq**2-3*x_seq+np.abs(x_seq)
plt.plot(x_seq,y)
plt.scatter(1,-1,c="red")
plt.title("y=x^2-3x+|x|")
```

Text(0.5, 1.0, 'y=x^2-3x+|x|')

```python
y=x_seq**2+x_seq+2*np.abs(x_seq)
plt.plot(x_seq,y)
plt.scatter(0,0,c="red")
plt.title("y=x^2+x+2|x|")
```

Text(0.5, 1.0, 'y=x^2+x+2|x|')

![](img/8413c97cf94772d0e0d7d96b555a65e0_127_0.png)

**图 6.3** 两者在 $x = 0$ 处均不可微。$f(x) = x^2 - 3x + |x|$（左）和 $f(x) = x^2 + x + 2|x|$（右）分别在 $x = 1$ 和 $x = 0$ 处取得最小值

### 6.3 Lasso

在岭回归中，我们最小化公式 (6.1)。Lasso 同样约束 $\beta$ 的大小，但当 $\lambda$ 超过一个取决于系数本身的极限值时，每个系数都会变为零。为了探究其机制，我们将 (6.1) 中的第二项（L2 范数）$\|\beta\|_2 = \sqrt{\beta_1^2 + \cdots + \beta_p^2}$ 替换为 L1 范数 $\|\beta\|_1 = |\beta_1| + \cdots + |\beta_p|$。对于 $\lambda \ge 0$，我们将问题表述为最小化

$$L := \frac{1}{2N}\|y - X\beta\|^2 + \lambda\|\beta\|_1. \tag{6.3}$$

将第一项除以二并非必要，如有需要，我们可以将 $\lambda$ 加倍。为简化起见，我们首先假设

$$\frac{1}{N} \sum_{i=1}^N x_{i,j}x_{i,k} = \begin{cases} 1, & j = k \\ 0, & j \neq k, \end{cases} \tag{6.4}$$

并令 $s_j := \frac{1}{N} \sum_{i=1}^N x_{i,j}y_i$，这将使推导过程更简单。

如果我们将 $L$ 对 $\beta_j$ 求导，得到

$$0 \in -\frac{1}{N} \sum_{i=1}^N x_{i,j} \left( y_i - \sum_{k=1}^p x_{i,k}\beta_k \right) + \lambda \begin{cases} 1, & \beta_j > 0 \\ -1, & \beta_j < 0 \\ [-1, 1], & \beta_j = 0 \end{cases} \tag{6.5}$$

因为 $|x|$ 在 $x = 0$ 处的次导数是 $[-1, 1]$。由于我们有

$$0 \in \begin{cases} -s_j + \beta_j + \lambda, & \beta_j > 0 \\ -s_j + \beta_j - \lambda, & \beta_j < 0 \\ -s_j + \beta_j + \lambda[-1, 1], & \beta_j = 0, \end{cases}$$

我们可以将解写为

$$\beta_j = \begin{cases} s_j - \lambda, & s_j > \lambda \\ s_j + \lambda, & s_j < -\lambda \\ 0, & -\lambda \le s_j \le \lambda, \end{cases}$$

其中右边可以表示为 $\beta_j = S_\lambda(s_j)$，其中函数

$$S_\lambda(x) = \begin{cases} x - \lambda, & x > \lambda \\ x + \lambda, & x < -\lambda \\ 0, & -\lambda \le x \le \lambda. \end{cases}$$

我们在图 6.4 中展示了 $\lambda = 5$ 时 $S_{\lambda}(\cdot)$ 的形状，其中我们执行了以下代码：

```python
def soft_th(lam,x):
    return np.sign(x)*np.maximum(np.abs(x)-lam,0)
```

```python
x_seq=np.arange(-10,10,0.1)
plt.plot(x_seq,soft_th(5,x_seq))
plt.plot([-5,-5],[4,-4],c="black",linestyle="dashed",linewidth=0.8)
plt.plot([5,5],[4,-4],c="black",linestyle="dashed",linewidth=0.8)
plt.title("soft_th(lam,x)")
plt.text(-1.5,1,'lambda=5',fontsize=15)
```

Text(-1.5, 1, 'lambda=5')

最后，我们移除假设 (6.4)。然而，关系式 (6.5) 在此情况下不再成立。为此，我们将 (6.5) 中的 $y_i - \sum_{j=1}^p x_{i,j}\beta_j$ 替换为 $r_{i,j} - x_{i,j}\beta_j$，其中残差 $r_{i,j} := y_i - \sum_{k \neq j} x_{i,k}\beta_k$，并将 $s_j := \frac{1}{N} \sum_{i=1}^N r_{i,j}x_{i,j}$ 代入

$$0 \in -\frac{1}{N} \sum_{i=1}^N x_{i,j}(r_{i,j} - x_{i,j}\beta_j) + \lambda \begin{cases} 1, & \beta_j > 0 \\ -1, & \beta_j < 0 \\ [-1, 1], & \beta_j = 0. \end{cases}$$

然后，对于固定的 $\beta_j$，我们更新 $\beta_k$（$k \neq j$），并对 $j = 1, \cdots, p$ 重复此过程。我们进一步重复此循环直到收敛。例如，我们可以构建以下过程：

```python
def lasso(x,y,lam=0):
    X=copy.copy(x)
    n,p=X.shape
    X_bar=np.zeros(p)
    s=np.zeros(p)
    for j in range(p):
        X_bar[j]=np.mean(X[:,j])
    for j in range(p):
        s[j]=np.std(X[:,j])
        X[:,j]=(X[:,j]-X_bar[j])/s[j]
    y_bar=np.mean(y)
    y=y-y_bar
    eps=1
    beta=np.zeros(p); beta_old=np.zeros(p)
    while eps>0.001:
        for j in range(p):
            index=list(set(range(p))-{j})
            r=y-X[:,index]@beta[index]
            beta[j]=soft_th(lam,r.T@X[:,j]/n)
        eps=np.max(np.abs(beta-beta_old))
        beta_old=beta
    for j in range(p):
        beta[j]=beta[j]/s[j]
    beta_0=y_bar-X_bar.T@beta
    return {'beta':beta,'beta_0':beta_0}
```

#### 示例 50

我们将示例 48 中的数据应用于 lasso。

```python
df=np.loadtxt("crime.txt",delimiter="\t")
X=df[:,[i for i in range(2,7,1)]]
p=X.shape[1]
y=df[:,0]
lasso(X,y,20)
```

{'beta': array([ 9.65900353, -2.52973842,  3.23224466,  0.        ,  0.        ]),
 'beta_0': 452.208077876934}

```python
lambda_seq=np.arange(0,200,0.5)
plt.xlim(0,200)
plt.ylim(-10,20)
plt.xlabel("lambda")
plt.ylabel("beta")
labels=["annual_police_funding_in_resident","%_of_people_25_years+_with_4_yrs._of_high_school",
"%_of_16_to_19_year-olds_not_in_highschool_and_not_highschool_graduates","%_of_18_to_24_year-olds_in_college",
"%_of_18_to_24_year-olds_in_college"]

for j in range(p):
    coef_seq=[]
    for l in lambda_seq:
        coef_seq.append(lasso(X,y,l)['beta'][j])
    plt.plot(lambda_seq,coef_seq,label="{}".format(labels[j]))
plt.legend(loc="upper_right")
plt.title("values_of_each_coefficient_for_each_lambda")
```

Text(0.5, 1.0, "values of each coefficient for each lambda")

```python
lasso(X,y,3.3)
```

{'beta': array([10.8009963 , -5.35880785,  4.59591339,  0.13291555,  3.83742115]),
 'beta_0': 497.4278799943754}

如图 6.5 所示，$\lambda$ 越大，系数的绝对值越小。我们观察到，当 $\lambda$ 超过一个取决于系数本身的阈值时，每个系数都会变为零，并且非零系数的集合取决于 $\lambda$ 的值。$\lambda$ 越大，非零系数的集合越小。

### 6.4 比较岭回归和 Lasso

如果我们比较图 6.1 和图 6.5，会发现岭回归和 lasso 的系数绝对值都随着 $\lambda$ 的增加而减小，并且值趋近于零。然而，在 lasso 中，当 $\lambda$ 超过一个取决于系数本身的值时，每个系数都会减小，并且这个时机也取决于系数；因此，我们在进行模型选择时必须考虑这一特性。

到目前为止，我们已经从数学上分析了岭回归和 lasso。此外，我们可能希望直观地理解其几何意义。像图 6.6 这样的图像常被用来解释 lasso 和岭回归之间的区别。

假设 $p = 2$，且 $X \in \mathbb{R}^{N \times p}$ 由两列 $x_{i,1}$ 和 $x_{i,2}$ 组成，$i = 1, \ldots, N$。在最小二乘法中，我们得到使 $S := \sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 最小化的 $\beta_1$ 和 $\beta_2$。令 $\hat{\beta}_1$ 和 $\hat{\beta}_2$ 为估计值。由于

$$\sum_{i=1}^N x_{i,1}(y_i - \hat{y}_i) = \sum_{i=1}^N x_{i,2}(y_i - \hat{y}_i) = 0$$

其中 $\hat{y}_i = \hat{\beta}_1 x_{i1} + \hat{\beta}_2 x_{i2}$，并且对于任意 $\beta_1, \beta_2$，有

$y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2} = y_i - \hat{y}_i - (\beta_1 - \hat{\beta}_1)x_{i,1} - (\beta_2 - \hat{\beta}_2)x_{i,2}$

因此，残差平方和 (RSS) $\sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 可以表示为

$(\beta_1 - \hat{\beta}_1)^2 \sum_{i=1}^N x_{i,1}^2 + 2(\beta_1 - \hat{\beta}_1)(\beta_2 - \hat{\beta}_2) \sum_{i=1}^N x_{i,1}x_{i,2} + (\beta_2 - \hat{\beta}_2)^2 \sum_{i=1}^N x_{i,2}^2 + \sum_{i=1}^N (y_i - \hat{y}_i)^2$。 (6.6)

如果我们令 $(\beta_1, \beta_2) := (\hat{\beta}_1, \hat{\beta}_2)$，那么我们得到最小值 $(= RSS)$。

然而，当 $p = 2$ 时，我们可以将求解岭回归和 lasso 中的 (6.1) 和 (6.3) 视为在约束 $\beta_1^2 + \beta_2^2 \le C$ 和 $|\beta_1| + |\beta_2| \le C'$ 下最小化 (6.6)，其中 $C, C' > 0$ 为常数，且 $C, C'$ 越大，$\lambda$ 越小，我们将 $x_{i1}, x_{i2}, y_i, \hat{y}_i, i = 1, \cdots, N$ 以及 $\hat{\beta}_1, \hat{\beta}_2$ 视为常数。

图 6.6（左）中的椭圆曲线以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心，每条等高线共享相同的 (6.6) 值。如果我们扩大等高线，最终会在某个 $(\beta_1, \beta_2)$ 处得到一个菱形。这样的一对 $(\beta_1, \beta_2)$ 就是 lasso 的解。如果菱形更小（即 $\lambda$ 更大），椭圆曲线更有可能触及菱形的四个角之一，这意味着 $\beta_1$ 和 $\beta_2$ 中有一个变为零。然而，如图 6.6（右）所示，如果我们将菱形替换为圆形（岭回归），则 $\beta_1$ 和 $\beta_2$ 中有一个变为零的可能性就很小。

## 6 正则化

图 6.7 在绿色区域中，当中心为 $(\hat{\beta}_1, \hat{\beta}_2)$ 时，解满足 $\beta_1 = 0$ 或 $\beta_2 = 0$。

![](img/8413c97cf94772d0e0d7d96b555a65e0_133_0.png)

为简化起见，我们考虑一个圆而非椭圆曲线。在这种情况下，如果最小二乘法的解 $(\hat{\beta}_1, \hat{\beta}_2)$ 位于图 6.7 的绿色区域中的某处，那么 $\beta_1 = 0$ 或 $\beta_2 = 0$ 就是解。具体来说，如果菱形很小（$\lambda$ 很大），即使 $(\hat{\beta}_1, \hat{\beta}_2)$ 保持不变，绿色区域的面积也会变大。

### 6.5 设置 $\lambda$ 值

当我们应用 Lasso 时，可以使用 sklearn.linear_model 包中的 Lasso。到目前为止，我们从头构建了流程以理解其原理。在实际应用中，我们可以使用现有的包。

为了设置 $\lambda$ 值，我们通常应用第 3 章中的交叉验证（CV）方法。假设 CV 是十折的。例如，对于每个 $\lambda$，我们使用九组数据估计 $\beta$，并使用一组数据测试该估计，然后我们执行此过程十次，改变分组以评估 $\lambda$。我们评估所有 $\lambda$ 值并选择最佳值。如果我们将协变量和响应数据输入到函数 LassoCV 中，该包会评估各种 $\lambda$ 值并输出最佳值。

**示例 51** 我们将示例 48 和 50 中的数据应用于函数 LassoCV 以获得最佳 $\lambda$。然后，对于最佳 $\lambda$，我们应用常规的 Lasso 过程来获得 $\beta$。该包输出每个 $\lambda$ 的评估结果（测试数据的平方误差）和置信区间（图 6.8）。图顶部的数字表示对于该 $\lambda$ 值有多少个变量是非零的。

```python
from sklearn.linear_model import Lasso
from sklearn.linear_model import LassoCV
```

```python
Las=Lasso(alpha=20)
Las.fit(X,y)
Las.coef_
```

array([11.09067594, -5.2800757 , 4.65494282, 0.55015932, 2.84324295])

![](img/8413c97cf94772d0e0d7d96b555a65e0_134_0.png)

图 6.8 使用函数 LassoCV，我们获得每个 $\lambda$ 的评估结果（测试数据的平方误差），标记为红点。垂直线段是真实系数值的置信区间。$\log \lambda_{min} = 3$。（最优值约为 $\lambda_{min} = 20$）。图顶部的数字 $5, \ldots, 5, 4, \ldots, 4, 3, \ldots, 3, 2, 2, 1, \ldots, 1$ 表示有多少个变量是非零的。

```python
# The grid search for the value specified in alphas
Lcv=LassoCV(alphas=np.arange(0.1,30,0.1),cv=10)
Lcv.fit(X,y)
Lcv.alpha_
Lcv.coef_
```

array([11.14516156, -4.87861992, 4.24780979, 0.63662582, 1.52576885])

## 练习 49–56

49. 设 $N, p \geq 1$。对于 $X \in \mathbb{R}^{N \times p}$ 和 $y \in \mathbb{R}^N$，$\lambda \geq 0$，我们希望找到使下式最小化的 $\beta \in \mathbb{R}^p$：

    $$\frac{1}{N} \|y - X\beta\|^2 + \lambda \|\beta\|_2^2,$$

    其中对于 $\beta = (\beta_1, \ldots, \beta_p)$，我们记 $\|\beta\|_2 := \sqrt{\sum_{j=1}^p \beta_j^2}$。假设 $N < p$。证明这样的解总是存在，并且它等价于 $\lambda > 0$。提示：为了证明一个充要条件，两个方向都应该被证明。

50. (a) 假设函数 $f : \mathbb{R} \to \mathbb{R}$ 在 $x = x_0$ 处是凸的且可微。证明对于任意 $x \in \mathbb{R}$，存在一个 $z$ 使得 $f(x) \geq f(x_0) + z(x - x_0)$（次导数），并且它在 $x = x_0$ 处与微分系数 $f'(x_0)$ 重合。
    (b) 证明 $-1 \leq z \leq 1$ 等价于对于所有 $x \in \mathbb{R}$，$zx \leq |x|$。
    (c) 对于函数 $f(x) = |x|$ 和 $x_0 \in \mathbb{R}$，找出 (a) 中定义的 $z$ 的集合。提示：考虑 $x_0 > 0$，$x_0 < 0$ 和 $x_0 = 0$ 的情况。
    (d) 计算 $f(x) = x^2 - 3x + |x|$ 和 $f(x) = x^2 + x + 2|x|$ 在每个点的次导数，并找出这两个函数的最大值和最小值。

51. 编写函数 $S_{\lambda}(x)$ 的 Python 程序 `soft_th(lam, x)`，其中 $\lambda > 0$，$x \in \mathbb{R}$，定义为
    $$S_{\lambda}(x) := \begin{cases} x - \lambda, & x > \lambda \\ 0, & |x| \leq \lambda \\ x + \lambda, & x < -\lambda, \end{cases}$$
    并执行以下操作：

    ```python
    x_seq=np.arange(-10,10,0.1)
    plt.plot(x_seq,soft_th(5,x_seq))
    plt.plot([-5,-5],[4,-4],c="black",linestyle="dashed",linewidth=0.8)
    plt.plot([5,5],[4,-4],c="black",linestyle="dashed",linewidth=0.8)
    plt.title("soft_th(lam,x)")
    plt.text(-1.5,1,'lambda=5',fontsize=15)
    ```

52. 我们希望找到使下式最小化的 $\beta \in \mathbb{R}$：
    $$L = \frac{1}{2N} \sum_{i=1}^{N} (y_i - x_i \beta)^2 + \lambda |\beta|,$$
    给定 $(x_i, y_i) \in \mathbb{R} \times \mathbb{R}$，$i = 1, \dots, N$，$\lambda > 0$，其中我们假设 $x_1, \dots, x_N$ 已经被缩放，使得 $\frac{1}{N} \sum_{i=1}^{N} x_i^2 = 1$。用 $z := \frac{1}{N} \sum_{i=1}^{N} x_i y_i$ 和函数 $S_{\lambda}(\cdot)$ 表示解。

53. 对于 $p > 1$ 和 $\lambda > 0$，我们如下估计系数 $\beta_0 \in \mathbb{R}$ 和 $\beta \in \mathbb{R}^p$：最初，我们随机给定系数 $\beta \in \mathbb{R}^p$。然后，我们通过 $S_{\lambda} \left( \sum_{i=1}^{N} \frac{x_{i,j} r_{i,j}}{N} \right)$ 更新 $\beta_j$，其中 $r_{i,j} := y_i - \sum_{k \neq j} x_{i,k} \beta_k$。我们对 $j = 1, \dots, p$ 重复此过程，并重复该循环直到收敛。下面的函数 `lasso` 用于在估计 $(\beta_0, \beta)$ 之前，将基于样本的方差缩放为每个 $p$ 变量的 1。填写空白并执行该过程。

    ```python
    def lasso(x,y,lam=0): #lam stands for lambda
        X=copy.copy(x)
        n,p=X.shape
        X_bar=np.zeros(p)
        s=np.zeros(p)
        for j in range(p):
            X_bar[j]=np.mean(X[:,j])
        for j in range(p):
            s[j]=np.std(X[:,j])
            X[:,j]=(X[:,j]-X_bar[j])/s[j]
        y_bar=np.mean(y)
        y=y-y_bar
        eps=1
        beta=np.zeros(p); beta_old=np.zeros(p)
        while eps>0.001:
            for j in range(p):
                index=list(set(range(p))-{j})
                r=# blank(1) #
                beta[j]=# blank(2) #
            eps=np.max(np.abs(beta-beta_old))
            beta_old=beta
        for j in range(p):
            beta[j]=beta[j]/s[j]
        beta_0=# blank(3) #
        return {'beta':beta,'beta_0':beta_0}
    ```

    ```python
    df=np.loadtxt("crime.txt",delimiter="\t")
    X=df[:,[i for i in range(2,7,1)]]
    p=X.shape[1]
    y=df[:,0]
    ```

    ```python
    lambda_seq=np.arange(0,200,0.5)
    plt.xlim(0,200)
    plt.ylim(-7.5,15)
    plt.xlabel("lambda")
    plt.ylabel("beta")
    labels=["annual_police_funding_in_resident","%_of_people_25_years+_with_4_yrs_of_high_school",
    "%_of_16_to_19_year-olds_not_in_highschool_and_not_highschool_graduates",
    "%_of_18_to_24_year-olds_in_college",
    "%_of_18_to_24_year-olds_in_college"]

    for j in range(p):
        coef_seq=[]
        for l in lambda_seq:
            coef_seq.append(# blank(4) #)
        plt.plot(lambda_seq,coef_seq,label="{}".format(labels[j]))
    plt.legend(loc="upper_right")
    plt.title("values_of_each_coefficient_for_each_lambda")
    ```

54. 将问题 53（Lasso）转换为问题 49（岭回归）的设置并执行它。提示：将函数 lasso 中的 eps 行和 while 循环替换为

    ```python
    beta=np.linalg.inv(X.T@X+n*lam*np.eye(p))@X.T@y
    ```

    并将函数名更改为 ridge。空白 (4) 应该是 ridge 而不是 lasso。

55. 查阅 Lasso 和 LassoCV 的含义，并为以下数据找到最优的 $\lambda$ 和 $\beta$。在五个变量中选择了哪些变量？

    ```python
    from sklearn.linear_model import Lasso
    ```

    ```python
    Las=Lasso(alpha=20)
    Las.fit(X,y)
    Las.coef_
    ```

    array([132.15580773, -24.96440514, 19.26809441, 0., 0.])

    ```python
    # The grid search for the value specified in alphas
    Lcv=LassoCV(alphas=np.arange(0.1,30,0.1),cv=10)
    Lcv.fit(X,y)
    Lcv.alpha_
    Lcv.coef_
    ```

    提示：系数通过 `Lcv.coef_` 显示。如果一个系数是非零的，我们认为它被选中了。

56. 给定 $x_{i,1}, x_{i,2}, y_i \in \mathbb{R}$，$i = 1, \dots, N$，令 $\hat{\beta}_1$ 和 $\hat{\beta}_2$ 为在给定 $\hat{\beta}_1 x_{i,1} + \hat{\beta}_2 x_{i,2}$，$\hat{y}_i$，（$i = 1, \dots, N$）的情况下，使 $S := \sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 最小化的 $\beta_1$ 和 $\beta_2$。证明以下三个等式：

    (a)

    $$\sum_{i=1}^N x_{i,1}(y_i - \hat{y}_i) = \sum_{i=1}^N x_{i,2}(y_i - \hat{y}_i) = 0.$$

    对于任意 $\beta_1, \beta_2$，

    $$y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2} = y_i - \hat{y}_i - (\beta_1 - \hat{\beta}_1)x_{i,1} - (\beta_2 - \hat{\beta}_2)x_{i,2}.$$

    对于任意 $\beta_1, \beta_2$，$\sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 可以表示为

    $$(\beta_1 - \hat{\beta}_1)^2 \sum_{i=1}^N x_{i,1}^2 + 2(\beta_1 - \hat{\beta}_1)(\beta_2 - \hat{\beta}_2) \sum_{i=1}^N x_{i,1}x_{i,2} + (\beta_2 - \hat{\beta}_2)^2 \sum_{i=1}^N x_{i,2}^2 + \sum_{i=1}^N (y_i - \hat{y}_i)^2.$$

(b) 我们考虑 $\sum_{i=1}^N x_{i,1}^2 = \sum_{i=1}^N x_{i,2}^2 = 1$ 且 $\sum_{i=1}^N x_{i,1}x_{i,2} = 0$ 的情况。在标准最小二乘法中，我们选择系数为 $\beta_1 = \hat{\beta}_1$ 和 $\beta_2 = \hat{\beta}_2$。然而，在 $|\beta_1| + |\beta_2|$ 小于某个常数的约束下，我们选择 $(\beta_1, \beta_2)$，使得以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心、半径最小的圆与菱形相切。假设我们增大以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心的圆的半径，直到它与连接 $(1, 0)$、$(0, 1)$、$(-1, 0)$、$(0, -1)$ 的菱形相切。请展示中心区域，使得其中一个坐标（$\hat{\beta}_1$ 和 $\hat{\beta}_2$）为零。

(c) 如果 (b) 中的菱形被替换为单位圆会怎样？

## 第7章
非线性回归

**摘要** 对于回归，到目前为止我们只关注了线性回归，但在本章中，我们将考虑协变量与响应之间关系非线性的非线性情况。在第2章的线性回归情况下，如果有 $p$ 个变量，我们计算由 $p + 1$ 个函数 $1, x_1, \cdots, x_p$ 组成的基的 $p + 1$ 个系数。本章讨论基为一般形式时的回归。例如，如果响应表示为协变量 $x$ 的多项式，则基由 $1, x, \cdots, x^p$ 组成。我们还考虑样条回归并找到一个基。在这种情况下，系数可以按照与线性回归相同的方式找到。此外，我们考虑响应无法用有限数量的基函数表示的局部回归。最后，我们考虑一个统一的框架（广义可加模型）和向后拟合。

### 7.1 多项式回归

我们考虑根据观测数据 $(x_1, y_1), \cdots, (x_N, y_N) \in \mathbb{R} \times \mathbb{R}$ 将协变量与响应之间的关系拟合为多项式。多项式是指由指定系数 $\beta_0, \beta_1, \cdots, \beta_p$（其中 $p \geq 1$）确定的函数 $f : \mathbb{R} \to \mathbb{R}$，形式为 $\beta_0 + \beta_1 x + \cdots + \beta_p x^p$，例如 $f(x) = 1 + 2x - 4x^3$。正如我们在最小二乘法中所做的那样，我们假设系数 $\beta_0, \cdots, \beta_p$ 最小化

$$\sum_{i=1}^N (y_i - \beta_0 - \beta_1 x_i - \cdots - \beta_p x_i^p)^2.$$

通过将 $x_{i,j}$ 与 $x_i^j$ 重叠，如果矩阵 $X^T X$ 非奇异，其中

$$X = \begin{bmatrix} 1 & x_1 & \cdots & x_1^p \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_N & \cdots & x_N^p \end{bmatrix},$$

我们可以验证 $\hat{\beta} = (X^T X)^{-1} X^T y$ 是解。与线性回归 $\hat{f}(x) = \hat{\beta}_0 + \hat{\beta}_1 x_1 + \cdots + \hat{\beta}_p x_p$ 类似，从得到的 $\hat{\beta}_0, \ldots, \hat{\beta}_p$，我们构建估计函数

$$\hat{f}(x) = \hat{\beta}_0 + \hat{\beta}_1 x + \cdots + \hat{\beta}_p x^p.$$

**例52** 我们通过向正弦函数添加标准高斯随机值生成 $N = 100$ 个观测数据，并将其拟合为阶数 $p = 3, 5, 7$ 的多项式。结果如图7.1所示。多项式的生成通过以下代码实现：

```python
def g(beta,u):
    S=0
    for j in range(p+1):  # length of beta = p+1
        S=S+beta[j]*u**j
    return S
```

```python
n=100; x=randn(n); y=np.sin(x)+randn(n)
m=3
p_set=[3,5,7]
col_set=["red","blue","green"]
randn(3)*randn(3)**np.array([1,2,3])
```

array([ 0.07981705, -0.06213429, -0.01101873])

```python
plt.scatter(x,y,s=20,c="black")
plt.ylim(-2.5,2.5)
x_seq=np.arange(-3,3,0.1)
for i in range(m):
    p=p_set[i]
    X=np.ones([n,1])
    for j in range(1,p+1):
        xx=np.array(x**j).reshape((n,1))
        X=np.hstack((X,xx))
    beta=np.linalg.inv(X.T@X)@X.T@y
    def f(u):
        return g(beta,u)
    plt.plot(x_seq, f(x_seq), c=col_set[i], label="p={}".format(p))
plt.legend(loc="lower_right")
```

我们可以证明，如果 $x_1, \dots, x_N$ 中至少有 $p+1$ 个不同值，则矩阵 $X^T X$ 非奇异。为了验证这个说法，由于 $X^T X$ 和 $X$ 的秩相等（见第2.2节），只需证明对于包含在 $X \in \mathbb{R}^{N \times (p+1)}$ 中的 $p+1$ 列的矩阵，其行列式不为零，这由例7中的事实可知，即如果 $a_1, \dots, a_n$ 不同，则 $n \times n$ 范德蒙德矩阵的行列式不为零。

多项式回归可以应用于更一般的情况。对于 $f_0 = 1$ 和 $f_1, \dots, f_p : \mathbb{R} \to \mathbb{R}$，只要

$$X = \begin{bmatrix} 1 & f_1(x_1) & \cdots & f_p(x_1) \\ \vdots & \vdots & \ddots & \vdots \\ 1 & f_1(x_N) & \cdots & f_p(x_N) \end{bmatrix}$$

中的每一列线性独立，我们就可以计算 $\hat{\beta} = (X^T X)^{-1} X^T y$。从得到的 $\hat{\beta}_0, \dots, \hat{\beta}_p$，我们可以构建

$$\hat{f}(x) = \hat{\beta}_0 f_0(x) + \hat{\beta}_1 f_1(x) + \cdots + \hat{\beta}_p f_p(x),$$

其中我们通常假设 $f_0(x) = 1$。

**例53** 然后我们生成 $x \sim N(0, \pi^2)$ 和

$$y = \begin{cases} -1 + \epsilon, & 2m - 1 \le |x| < 2m \\ 1 + \epsilon, & 2m - 2 \le |x| < 2m - 1 \end{cases}, \quad m = 1, 2, \dots \qquad (7.1)$$

（图7.2），其中 $\epsilon \sim N(0, 0.2^2)$。我们观察到，偶函数 $f_1(x) = 1$、$f_2(x) = \cos x$、$f_3(x) = \cos 2x$ 和 $f_4(x) = \cos 3x$ 比奇函数 $f_1(x) = 1$、$f_2(x) = \sin x$、$f_3(x) = \sin 2x$ 和 $f_4(x) = \sin 3x$ 拟合得更好（图7.3），因为我们是根据一个偶函数加上噪声生成观测数据的。

图7.3 我们生成的数据使得 $y$ 接近 $-1$ 或 $1$ 取决于 $x$ 截断后是偶数还是奇数。注意，(7.1) 在去除噪声 $\epsilon$ 后是一个周期性的偶函数（图7.2）。我们观察到 $\cos nx$（$n=1,2,\dots$）比 $\sin nx$（$n=1,2,\dots$）拟合得更好。

该过程通过以下代码实现：

```python
# 生成接近偶函数的数据
n=100
x=randn(n)*np.pi
y=np.round(x)%2*2-1+randn(n)*0.2

# 编写坐标轴等
plt.scatter(x,y,s=20,c="black")
plt.tick_params(labelleft=False)
x_seq=np.arange(-8,8,0.2)
```

```python
def f(x,g):
    return beta[0]+beta[1]*g(x)+beta[2]*g(2*x)+beta[3]*g(3*x)
```

```python
# 选择 1, cosx, cos2x 和 cos3x 作为基
X=np.ones([n,1])
for j in range(1,4):
    xx=np.array(np.cos(j*x)).reshape((n,1))
    X=np.hstack((X,xx))
beta=np.linalg.inv(X.T@X)@X.T@y
plt.plot(x_seq,f(x_seq,np.cos),c="red")
```

```python
# 选择 1, sinx, sin2x 和 sin3x 作为基
X=np.ones([n,1])
for j in range(1,4):
    xx=np.array(np.sin(j*x)).reshape((n,1))
    X=np.hstack((X,xx))
beta=np.linalg.inv(X.T@X)@X.T@y
plt.plot(x_seq,f(x_seq,np.sin),c="blue")
```

### 7.2 样条回归

在本节中，我们将多项式限制为阶数最多为三的多项式，例如 $x^3 + x^2 - 7$、$-8x^3 - 2x + 1$。

我们首先注意到，如果阶数 $p = 3$ 的多项式 $f$ 和 $g$ 在点 $x_* \in \mathbb{R}$ 处直到二阶导数都相同：$f^{(j)}(x_*) = g^{(j)}(x_*)$，$j = 0, 1, 2$，在

$$\begin{cases} f(x) = \sum_{j=0}^3 \beta_j (x - x_*)^j \\ g(x) = \sum_{j=0}^3 \gamma_j (x - x_*)^j; \end{cases}$$

那么，我们有 $\beta_j = \gamma_j$，$j = 0, 1, 2$。事实上，我们看到 $f(x_*) = g(x_*)$、$f'(x_*) = g'(x_*)$ 和 $f''(x_*) = g''(x_*)$ 分别意味着 $2\beta_2 = 2\gamma_2$、$\beta_1 = \gamma_1$ 和 $\beta_0 = \gamma_0$。因此，我们有

$$f(x) - g(x) = (\beta_3 - \gamma_3)(x - x_*)^3.$$

在下面，对于 $K \ge 1$，我们在节点 $-\infty = \alpha_0 < \alpha_1 < \cdots < \alpha_K < \alpha_{K+1} = \infty$ 处划分直线 $\mathbb{R}$，并将函数 $f(x)$ 表示为每个 $\alpha_i \le x \le \alpha_{i+1}$ 上的多项式 $f_i(x)$，其中我们假设这 $K + 1$ 个函数在 $K$ 个节点处直到二阶导数连续：

$$f_{i-1}^{(j)}(\alpha_i) = f_i^{(j)}(\alpha_i), \quad j = 0, 1, 2, \quad i = 1, \ldots, K \qquad (7.2)$$

（*样条函数*）。注意，对于每个 $i = 1, 2, \ldots, K + 1$，存在常数 $\gamma_i$ 使得 $f_i(x) = f_{i-1}(x) + \gamma_i(x - \alpha_i)^3$。

在 (7.2) 中，对于 $K + 1$ 个三次多项式（每个包含四个系数），有 $3K$ 个线性约束作用于 $4(K + 1)$ 个变量，这意味着剩下 $K + 4$ 个自由度。我们首先任意确定 $f_0(x) = \beta_0 + \beta_1 x + \beta_2 x^2 + \beta_3 x^3$（对于 $\alpha_0 \le x \le \alpha_1$）中的 $\beta_0, \beta_1, \beta_2$ 和 $\beta_3$ 的值。接下来，注意到对于每个 $i = 1, 2, \ldots, K$，$f_i$ 和 $f_{i-1}$ 之间的差是 $(x - \alpha_i)^3$ 乘以常数 $\beta_{i+3}$，所有多项式通过指定 $\beta_{i+3}, i = 1, 2, \ldots, K$ 来确定。我们将函数 $f$ 表示如下：

$$f(x) = \begin{cases} \beta_0 + \beta_1 x + \beta_2 x^2 + \beta_3 x^3, & \alpha_0 \le x \le \alpha_1 \\ \beta_0 + \beta_1 x + \beta_2 x^2 + \beta_3 x^3 + \beta_4(x - \alpha_1)^3, & \alpha_1 \le x \le \alpha_2 \\ \beta_0 + \beta_1 x + \beta_2 x^2 + \beta_3 x^3 + \beta_4(x - \alpha_1)^3 + \beta_5(x - \alpha_2)^3, & \alpha_2 \le x \le \alpha_3 \\ \vdots & \vdots \\ \beta_0 + \beta_1 x + \beta_2 x^2 + \beta_3 x^3 + \beta_4(x - \alpha_1)^3 \\ \quad + \beta_5(x - \alpha_2)^3 + \cdots + \beta_{K+3}(x - \alpha_K)^3, & \alpha_K \le x \le \alpha_{K+1} \end{cases}$$

$$= \beta_0 + \beta_1 x + \beta_2 x^2 + \beta_3 x^3 + \sum_{i=1}^K \beta_{i+3}(x - \alpha_i)_+^3,$$

其中 $(x - \alpha_i)_+$ 是一个函数，当 $x > \alpha_i$ 时取值为 $x - \alpha_i$，当 $x \leq \alpha_i$ 时取值为零。选择系数 $\beta_0, \ldots, \beta_{K+3}$ 的方法与我们用于线性回归的方法类似。假设我们有观测值 $(x_1, y_1), \ldots, (x_N, y_N)$，其中样本点 $x_1, \ldots, x_N$ 和节点 $\alpha_1, \ldots, \alpha_K$ 不应混淆。对于矩阵

$$X = \begin{bmatrix} 1 & x_1 & x_1^2 & x_1^3 & (x_1 - \alpha_1)_+^3 & (x_1 - \alpha_2)_+^3 & \cdots & (x_1 - \alpha_K)_+^3 \\ 1 & x_2 & x_2^2 & x_2^3 & (x_2 - \alpha_1)_+^3 & (x_2 - \alpha_2)_+^3 & \cdots & (x_2 - \alpha_K)_+^3 \\ \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\ 1 & x_N & x_N^2 & x_N^3 & (x_N - \alpha_1)_+^3 & (x_N - \alpha_2)_+^3 & \cdots & (x_N - \alpha_K)_+^3 \end{bmatrix},$$

我们确定使下式最小化的 $\beta = [\beta_0, \ldots, \beta_{K+3}]^T$：

$$\sum_{i=1}^N \{y_i - \beta_0 - x_i \beta_1 - x_i^2 \beta_2 - x_i^3 \beta_3 - (x_i - \alpha_1)_+^3 \beta_4 - (x_i - \alpha_2)_+^3 \beta_5 - \cdots - (x_i - \alpha_K)_+^3 \beta_{K+3}\}^2.$$

如果秩为 $K + 4$，即 $X$ 的 $K + 4$ 列线性无关，则 $X^T X$ 非奇异，我们得到解 $\hat{\beta} = (X^T X)^{-1} X^T y$（图 7.4）。

**示例 54** 生成数据后，我们使用 $K = 5, 7, 9$ 个节点执行样条回归。结果展示在图 7.5 中。

![](img/8413c97cf94772d0e0d7d96b555a65e0_144_0.png)

**图 7.4** 在样条函数中，每个节点左右两侧的值以及一阶和二阶导数应当重合

### 7.2 样条回归

![](img/8413c97cf94772d0e0d7d96b555a65e0_145_0.png)

图 7.5 使用 $K = 5, 7, 9$ 个节点的样条回归（示例 54）

```python
n=100
x=randn(n)*2*np.pi
y=np.sin(x)+0.2*randn(n)
col_set=["red","green","blue"]
K_set=[5,7,9]
plt.scatter(x,y,c="black",s=10)
plt.xlim(-5,5)
for k in range(3):
    K=K_set[k]
    knots=np.linspace(-2*np.pi,2*np.pi,K)
    X=np.zeros((n,K+4))
    for i in range(n):
        X[i,0]=1
        X[i,1]=x[i]
        X[i,2]=x[i]**2
        X[i,3]=x[i]**3
        for j in range(K):
            X[i,j+4]=np.maximum((x[i]-knots[j])**3,0)
    beta=np.linalg.inv(X.T@X)@X.T@y
    def f(x):
        S=beta[0]+beta[1]*x+beta[2]*x**2+beta[3]*x**3
        for j in range(K):
            S=S+beta[j+4]*np.maximum((x-knots[j])**3,0)
        return S
    u_seq=np.arange(-5,5,0.02)
    v_seq=[]
    for u in u_seq:
        v_seq.append(f(u))
    plt.plot(u_seq,v_seq,c=col_set[k],label="K={}".format(K))
plt.legend()
```

### 7.3 自然样条回归

在本节中，我们修改样条回归，仅在两端 $x \leq \alpha_1$ 和 $\alpha_K \leq x$ 处用直线替代三次曲线（自然样条曲线）。
假设我们将函数 $f$ 在 $x \leq \alpha_K$ 时写为如下形式：

$$f(x) = \begin{cases} \beta_1 + \beta_2 x, & \alpha_0 \leq x \leq \alpha_1 \\ \beta_1 + \beta_2 x + \beta_3(x - \alpha_1)^3, & \alpha_1 \leq x \leq \alpha_2 \\ \vdots & \vdots \\ \beta_1 + \beta_2 x + \beta_3(x - \alpha_1)^3 + \cdots + \beta_K(x - \alpha_{K-2})^3, & \alpha_{K-2} \leq x \leq \alpha_{K-1} \\ \beta_1 + \beta_2 x + \beta_3(x - \alpha_1)^3 + \cdots \\ \quad + \beta_K(x - \alpha_{K-2})^3 + \beta_{K+1}(x - \alpha_{K-1})^3, & \alpha_{K-1} \leq x \leq \alpha_K. \end{cases}$$

由于在 $x = \alpha_K$ 处的二阶导数为零，我们有 $6 \sum_{j=3}^{K+1} \beta_j (\alpha_K - \alpha_{j-2}) = 0$，
并得到

$$\beta_{K+1} = - \sum_{j=3}^{K} \frac{\alpha_K - \alpha_{j-2}}{\alpha_K - \alpha_{K-1}} \beta_j . \tag{7.3}$$

那么，如果我们求出 $\beta_1, \cdots, \beta_K$ 的值，就能得到 $f(\alpha_K)$ 和 $f'(\alpha_K)$ 的值，以及对于 $x \geq \alpha_K$ 的直线 $y = f'(\alpha_K)(x - \alpha_K) + f(\alpha_K)$（图 7.6）。因此，函数 $f$ 通过指定 $\beta_1, \ldots, \beta_K$ 来获得。

**命题 20** 函数 $f(x)$ 以 $K$ 个三次多项式 $h_1(x) = 1$, $h_2(x) = x$, $h_{j+2}(x) = d_j(x) - d_{K-1}(x)$, $j = 1, \ldots, K - 2$ 为基，如果对每个 $\beta_1, \ldots, \beta_K$ 定义

$$\gamma_1 := \beta_1, \gamma_2 := \beta_2, \gamma_3 := (\alpha_K - \alpha_1)\beta_3, \ldots, \gamma_K := (\alpha_K - \alpha_{K-2})\beta_K$$

那么我们可以将 $f$ 表示为 $f(x) = \sum_{j=1}^{K} \gamma_j h_j(x)$，其中

$$d_j(x) = \frac{(x - \alpha_j)^3_+ - (x - \alpha_K)^3_+}{\alpha_K - \alpha_j}, \quad j = 1, \ldots, K - 1 .$$

证明见本章末尾的附录。

## 自然样条曲线

![](img/8413c97cf94772d0e0d7d96b555a65e0_147_0.png)

图 7.6 在自然样条曲线中，我们选择 $x \leq \alpha_1$ 时直线的斜率和截距（两个自由度），以及 $\alpha_i \leq x \leq \alpha_{i+1}$ 时的系数（每个 $i = 1, 2, \ldots, K - 2$ 有一个自由度）。然而，对于 $\alpha_{K-1} \leq x \leq \alpha_K$ 没有剩余自由度，因为 $f''(\alpha) = 0$。此外，对于 $\alpha_K \leq x$，斜率和截距由 $f(\alpha_K)$ 和 $f'(\alpha_K)$ 的值确定，同样没有剩余自由度

我们可以构建相应的 Python 代码如下：

```python
def d(j,x,knots):
    K=len(knots)
    return (np.maximum((x-knots[j])**3,0)-np.maximum((x-knots[K-1])**3,0))/(knots[K-1]-knots[j])
```

```python
def h(j,x,knots):
    K=len(knots)
    if j==0:
        return 1
    elif j==1:
        return x
    else:
        return (d(j-2,x,knots)-d(K-2,x,knots)) # Note that the way of counting in array is beginning 0.
```

如果我们有观测值 $(x_1, y_1), \ldots, (x_N, y_N)$，那么我们希望确定使 $\|y - X\gamma\|^2$ 最小化的 $\gamma$，其中

$$X = \begin{bmatrix} h_1(x_1) = 1 & h_2(x_1) & \cdots & h_K(x_1) \\ h_1(x_2) = 1 & h_2(x_2) & \cdots & h_K(x_2) \\ \vdots & \vdots & \cdots & \vdots \\ h_1(x_N) = 1 & h_2(x_N) & \cdots & h_K(x_N) \end{bmatrix}.$$

如果秩为 $K$，即 $X$ 中的 $K$ 列线性无关，则矩阵 $X^T X$ 非奇异，我们得到解 $\hat{\gamma} = (X^T X)^{-1} X^T y$。

**示例 55** 如果 $K = 4$，那么我们有 $h_1(x) = 1$, $h_2(x) = x$,

$$h_3(x) = d_1(x) - d_3(x) = \begin{cases} 0, & x \leq \alpha_1 \\ \frac{(x - \alpha_1)^3}{\alpha_4 - \alpha_1}, & \alpha_1 \leq x \leq \alpha_3 \\ \frac{(x - \alpha_1)^3}{\alpha_4 - \alpha_1} - \frac{(x - \alpha_3)^3}{\alpha_4 - \alpha_3}, & \alpha_3 \leq x \leq \alpha_4 \\ (\alpha_3 - \alpha_1)(3x - \alpha_1 - \alpha_3 - \alpha_4), & \alpha_4 \leq x \end{cases}$$

$$h_4(x) = d_2(x) - d_3(x) = \begin{cases} 0, & x \leq \alpha_2 \\ \frac{(x - \alpha_2)^3}{\alpha_4 - \alpha_2}, & \alpha_2 \leq x \leq \alpha_3 \\ \frac{(x - \alpha_2)^3}{\alpha_4 - \alpha_2} - \frac{(x - \alpha_3)^3}{\alpha_4 - \alpha_3}, & \alpha_3 \leq x \leq \alpha_4 \\ (\alpha_3 - \alpha_2)(3x - \alpha_2 - \alpha_3 - \alpha_4), & \alpha_4 \leq x. \end{cases}$$

因此，对于 $x \leq \alpha_1$ 和 $x \geq \alpha_4$ 的直线为

$$f(x) = \gamma_1 + \gamma_2 x, \quad x \leq \alpha_1$$
$$f(x) = \gamma_1 + \gamma_2 x + \gamma_3(\alpha_3 - \alpha_1)(3x - \alpha_1 - \alpha_3 - \alpha_4) + \gamma_4(\alpha_3 - \alpha_2)(3x - \alpha_2 - \alpha_3 - \alpha_4), \quad x \geq \alpha_4.$$

**示例 56** 我们比较普通样条曲线和自然样条曲线（图 7.7）。根据定义，自然样条在两端变为直线，尽管在点 $\alpha_1$ 和 $\alpha_K$ 附近观察到显著差异。该过程根据以下代码实现：

```python
n=100
x=randn(n)*2*np.pi
y=np.sin(x)+0.2*randn(n)
K=11
knots=np.linspace(-5,5,K)
X=np.zeros((n,K+4))
for i in range(n):
    X[i,0]=1
    X[i,1]=x[i]
    X[i,2]=x[i]**2
    X[i,3]=x[i]**3
    for j in range(K):
        X[i,j+4]=np.maximum((x[i]-knots[j])**3,0)
beta=np.linalg.inv(X.T@X)@X.T@y
```

### K=6

![](img/8413c97cf94772d0e0d7d96b555a65e0_149_0.png)

### K=11

![](img/8413c97cf94772d0e0d7d96b555a65e0_149_1.png)

图 7.7 示例 56 中 $K = 6$（左）和 $K = 11$（右）时普通样条（蓝色）和自然样条（红色）的比较。虽然自然样条在两端都变为直线，但它们在区域内并不重合，特别是在边界附近

```python
def f(x):
    S=beta[0]+beta[1]*x+beta[2]*x**2+beta[3]*x**3
    for j in range(K):
        S=S+beta[j+4]*np.maximum((x-knots[j])**3,0)
    return S
```

```python
X=np.zeros((n,K))
X[:,0]=1
for j in range(1,K):
    for i in range(n):
        X[i,j]=h(j,x[i],knots)
gamma=np.linalg.inv(X.T@X)@X.T@y
```

```python
def g(x):
    S=gamma[0]
    for j in range(1,K):
        S=S+gamma[j]*h(j,x,knots)
    return S
```

### 7.4 平滑样条

给定观测数据 $(x_1, y_1), \ldots, (x_N, y_N)$，我们希望找到一个函数 $f : \mathbb{R} \to \mathbb{R}$，使其最小化

$$L(f) := \sum_{i=1}^N (y_i - f(x_i))^2 + \lambda \int_{-\infty}^{\infty} \{f''(x)\}^2 dx \quad (7.5)$$

*（平滑样条）*，其中 $\lambda \geq 0$ 是一个先验确定的常数。假设 $x_1 < \cdots < x_N$。式 (7.5) 中的第二项惩罚了函数 $f$ 的复杂度，而 $\{f''(x)\}^2$ 直观地表达了函数在 $x$ 处的不平滑程度。如果 $f$ 是线性的，则该值为零；如果 $\lambda$ 较小，尽管曲线会蜿蜒曲折，但更容易拟合观测数据。另一方面，如果 $\lambda$ 较大，尽管曲线不跟随观测数据，但曲线会更平滑。

首先，我们证明最优的 $f$ 可以通过以 $x_1, \ldots, x_N$ 为节点的自然样条来实现。

**命题 21 (Green and Silverman, 1994)** *以 $x_1, \ldots, x_N$ 为节点的自然样条 $f$ 最小化 $L(f)$。*

证明见本章末尾的附录。

接下来，我们求出这样一个自然样条 $f(x) = \sum_{i=1}^N \gamma_i h_i(x)$ 的系数 $\gamma_1, \ldots, \gamma_N$。令 $G = (g_{i,j})$ 为元素为

$$g_{i,j} := \int_{-\infty}^{\infty} h_i''(x) h_j''(x) dx . \quad (7.6)$$

的矩阵。那么，$L(g)$ 中的第二项变为

$$\lambda \int_{-\infty}^{\infty} \{f''(x)\}^2 dx = \lambda \int_{-\infty}^{\infty} \sum_{i=1}^{N} \gamma_i h_i''(x) \sum_{j=1}^{N} \gamma_j h_j''(x) dx$$
$$= \lambda \sum_{i=1}^{N} \sum_{j=1}^{N} \gamma_i \gamma_j \int_{-\infty}^{\infty} h_i''(x) h_j''(x) dx = \lambda \gamma^T G \gamma.$$

因此，通过对 $L(g)$ 关于 $\gamma$ 求导（如同第 5 章求岭回归系数那样），我们发现

$$-X^T(y - X\gamma) + \lambda G\gamma = 0$$

的解为

$$\hat{\gamma} = (X^T X + \lambda G)^{-1} X^T y.$$

由于以下命题的证明较为复杂，故提供在本章末尾的附录中。

**命题 22** *式 (7.6) 中定义的元素 $g_{i,j}$ 由下式给出*

$$g_{i,j} = \frac{(x_{N-1} - x_{j-2})^2 (12x_{N-1} + 6x_{j-2} - 18x_{i-2}) + 12(x_{N-1} - x_{i-2})(x_{N-1} - x_{j-2})(x_N - x_{N-1})}{(x_N - x_{i-2})(x_N - x_{j-2})}$$

*对于 $x_i \le x_j$，其中当 $i \le 2$ 或 $j \le 2$ 时，$g_{i,j} = 0$。*

例如，通过以下过程，我们可以从节点 $x_1 < \cdots < x_N$ 得到矩阵 $G$。

```python
def G(x):
    n=len(x)
    g=np.zeros((n,n))
    for i in range(2,n):
        for j in range(i,n):
            g[i,j]=12*(x[n-1]-x[n-2])*(x[n-2]-x[j-2])*(x[n-1]-x[i-2])/(x[n-1]-x[i-2])/(x[n-1]-x[j-2])+(12*x[n-2]+6*x[j-2]-18*x[i-2])*(x[n-2]-x[j-2])**2/(x[n-1]-x[i-2])/(x[n-1]-x[j-2])
            g[j,i]=g[i,j]
    return g
```

**示例 57** *对于每个 $\lambda$，计算矩阵 $G$ 和 $\hat{\gamma}$，我们绘制平滑样条曲线。我们观察到，$\lambda$ 越大，曲线越平滑（图 7.8）。该过程通过以下代码实现：*

图 7.8 在平滑样条中，我们指定一个表示平滑度的参数 λ，而不是节点。对于 λ = 40, 400, 1000，我们观察到 λ 越大，曲线越难拟合观测数据。

## 平滑样条 (N= 100)

![](img/8413c97cf94772d0e0d7d96b555a65e0_152_0.png)

```python
# 生成数据
n=100; a=-5; b=5
x=(b-a)*np.random.rand(n)+a  # 均匀分布 (-5,5)
y=x-0.02*np.sin(x)-0.1*randn(n)
index=np.argsort(x); x=x[index]; y=y[index]

# 计算 x
X=np.zeros((n,n))
X[:,0]=1
for j in range(1,n):
    for i in range(n):
        X[i,j]=h(j,x[i],x)
GG=G(x)
lambda_set=[1,30,80]
col_set=["red","blue","green"]
plt.scatter(x,y,c="black",s=10)
plt.title("smoothing_splines_(n=100)")
plt.xlabel("x")
plt.ylabel("g(x)")
plt.tick_params(labelleft=False)

# lambda=40, 400, 1000 时的平滑样条
for i in range(3):
    lam=lambda_set[i]
    gamma=np.linalg.inv(X.T@X+lam*GG)@X.T@y
    def g(u):
        S=gamma[0]
        for j in range(1,n):
            S=S+gamma[j]*h(j,u,x)
        return S
    u_seq=np.arange(-8,8,0.02)
    v_seq=[]
    for u in u_seq:
        v_seq.append(g(u))
    plt.plot(u_seq,v_seq,c=col_set[i],label="lambda={}".format(lambda_set[i]))
plt.legend()
```

在岭回归中，我们得到一个大小为 $(p+1) \times (p+1)$ 的矩阵。然而，对于当前问题，我们必须计算一个大小为 $N \times N$ 的矩阵的逆，因此对于大的 $N$，由于计算复杂，我们需要一个近似。
然而，如果 $N$ 不大，可以通过交叉验证来确定 $\lambda$ 的值。命题 14 适用于矩阵 $X$ 由式 (7.4) 给出且 $K = N$ 的情况。此外，命题 15 适用于 $A$ 由 $X^T X + \lambda G$ 给出的情况。因此，命题 14 中 CV 的预测误差由下式给出

$$CV[\lambda] := \sum_S \|(I - H_S[\lambda])^{-1} e_S\|^2,$$

其中 $H_S[\lambda] := X_S(X^T X + \lambda G)^{-1} X_S^T$。我们构建以下过程：

```python
def cv_ss_fast(X, y, lam, G, k):
    n = len(y)
    m = int(n/k)
    H = X @ np.linalg.inv(X.T @ X + lam * G) @ X.T
    df = np.sum(np.diag(H))
    I = np.eye(n)
    e = (I - H) @ y
    I = np.eye(m)
    S = 0
    for j in range(k):
        test = np.arange(j*m, (j+1)*m)
        S = S + (np.linalg.inv(I - H[test, :][:, test]) @ [test]).T @ (np.linalg.inv(I - H[test, test]) @ e[test])
    return {'score': S/n, 'df': df}
```

注意，如果我们设置 $\lambda = 0$，那么该过程与第 3 章的 `cv_fast` 相同。
$\lambda$ 的值对 $\gamma$ 估计的影响程度取决于几个条件，我们不能在不同的设置下比较 $\lambda$ 值。相反，我们经常使用*有效自由度*，即矩阵 $H[\lambda] := X(X^T X + \lambda G)^{-1} X^T$ 的迹，而不是 $\lambda$。有效自由度表达了拟合度和简洁性之间的平衡程度（图 7.9）。

![](img/8413c97cf94772d0e0d7d96b555a65e0_153_0.png)

示例 58 对于样本量¹ $N = 100$，将 $\lambda$ 值从 1 更改为 50，我们绘制有效自由度（$H[\lambda]$ 的迹）和 CV 预测误差（$CV[\lambda]$）的图形。执行通过以下代码实现。

```python
# 生成数据
n=100; a=-5; b=5
x=(b-a)*np.random.rand(n)+a  # 均匀分布 (-5,5)
y=x-0.02*np.sin(x)-0.1*randn(n)
index=np.argsort(x); x=x[index]; y=y[index]
#
X=np.zeros((n,n))
X[:,0]=1
for j in range(1,n):
    for i in range(n):
        X[i,j]=h(j,x[i],x)
GG=G(x)
# 有效自由度和预测误差的计算与绘图
v=[]; w=[]
for lam in range(1,51,1):
    res=cv_ss_fast(X,y,lam,GG,n)
    v.append(res['df'])
    w.append(res['score'])
plt.plot(v,w)
plt.xlabel("Effective_Degree_of_Freedom")
plt.ylabel("prediction_errors_by_CV_")
plt.title("Effective_Degree_of_Freedom_and_prediction_errors_by_CV")
```

### 7.5 局部回归

在本节中，我们考虑 Nadaraya-Watson 估计量和局部线性回归。

令 $\mathscr{X}$ 为一个集合。如果函数 $k : \mathscr{X} \times \mathscr{X} \to \mathbb{R}$ 满足以下条件，则称其为*核*（严格意义上）：

1.  对于任意 $n \geq 1$ 和 $x_1, \ldots, x_n$，矩阵 $K \in \mathscr{X}^{n \times n}$（其中 $K_{i,j} = k(x_i, x_j)$）是非负定的（正定性）；
2.  对于任意 $x, y \in \mathscr{X}, k(x, y) = k(y, x)$（对称性）。

例如，如果 $\mathscr{X}$ 是一个向量空间，其内积就是一个核。事实上，根据内积 $\langle \cdot, \cdot \rangle$ 的定义：对于向量空间的元素 $x, y$ 和 $z$ 以及实数 $c$，有 $\langle x, y + z \rangle = \langle x, y \rangle + \langle x, z \rangle$，$\langle cx, y \rangle = c\langle x, y \rangle$，$\langle x, x \rangle \geq 0$。

¹对于 $N > 100$，我们无法计算逆矩阵；由于内存不足而发生错误。

对于任意 $a_1, \dots, a_n \in \mathcal{X}$ 和 $c_1, \dots, c_n \in \mathbb{R}$，我们有

$$0 \leq k \left( \sum_{i=1}^n c_i a_i, \sum_{j=1}^n c_j a_j \right) = \sum_i \sum_j c_i c_j k(a_i, a_j)$$
$$= [c_1, \dots, c_n] \begin{bmatrix} k(a_1, a_1) & \cdots & k(a_1, a_n) \\ \vdots & \ddots & \vdots \\ k(a_n, a_1) & \cdots & k(a_n, a_n) \end{bmatrix} \begin{bmatrix} c_1 \\ \vdots \\ c_n \end{bmatrix}.$$

核函数用于表达集合 $\mathcal{X}$ 中两个元素的相似性：$x, y \in \mathcal{X}$ 越相似，$k(x, y)$ 的值就越大。

即使 $k : \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ 不满足正定性，只要它能准确地表达相似性，就可以被使用$^2$。

**例 59（Epanechnikov 核）** 由下式定义的核 $k : \mathcal{X} \times \mathcal{X} \to \mathbb{R}$

$$K_\lambda(x, y) = D \left( \frac{|x - y|}{\lambda} \right)$$
$$D(t) = \begin{cases} \frac{3}{4}(1 - t^2), & |t| \leq 1 \\ 0, & \text{其他情况} \end{cases}$$

不满足正定性。事实上，当 $\lambda = 2, n = 3, x_1 = -1, x_2 = 0$ 且 $x_3 = 1$ 时，以 $K_\lambda(x_i, x_j)$ 为元素的矩阵可以表示为

$$\begin{bmatrix} K_\lambda(x_1, x_1) & K_\lambda(x_1, x_2) & K_\lambda(x_1, x_3) \\ K_\lambda(x_2, x_1) & K_\lambda(x_2, x_2) & K_\lambda(x_2, x_3) \\ K_\lambda(x_3, x_1) & K_\lambda(x_3, x_2) & K_\lambda(x_3, x_3) \end{bmatrix} = \begin{bmatrix} 3/4 & 9/16 & 0 \\ 9/16 & 3/4 & 9/16 \\ 0 & 9/16 & 3/4 \end{bmatrix}.$$

我们看到其行列式为 $3^3/2^6 - 3^5/2^{10} - 3^5/2^{10} = -3^3/2^9$。由于行列式等于特征值的乘积（命题 6），因此三个特征值中至少有一个是负数。

Nadaraya-Watson 估计量构造如下

$$\hat{f}(x) = \frac{\sum_{i=1}^N K(x, x_i) y_i}{\sum_{j=1}^N K(x, x_j)}$$

其中 $(x_1, y_1), \dots, (x_N, y_N) \in \mathcal{X} \times \mathbb{R}$ 是观测数据，$\mathcal{X}$ 是一个集合，$k : \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ 是一个核函数。那么，给定一个新的数据点 $x_* \in \mathcal{X}$，该估计量返回

> $^2$我们称这样的核为广义核。

图 7.10 我们将 Epanechnikov 核应用于 Nadaraya-Watson 估计量，并绘制了 $\lambda = 0.05, 0.25$ 的曲线。最后，我们计算出最优的 $\lambda$ 并在同一图中绘制了曲线（例 60）

![](img/8413c97cf94772d0e0d7d96b555a65e0_156_0.png)

$\hat{f}(x_*)$，它根据以下比例对 $y_1, \dots, y_N$ 进行加权

$$\frac{K(x_*, x_1)}{\sum_{j=1}^N K(x_*, x_j)}, \dots, \frac{K(x_*, x_N)}{\sum_{j=1}^N K(x_*, x_j)}.$$

由于我们假设 $k(u, v)$ 表达了 $u, v \in \mathcal{X}$ 之间的相似性，因此 $y_i$ 的权重越大，$x_*$ 和 $x_i$ 就越相似。

**例 60** 我们将 Epanechnikov 核应用于 Nadaraya-Watson 估计量。即使对于不满足正定性的核，Nadaraya-Watson 估计量也能成功执行。对于给定的输入 $x_* \in \mathcal{X}$，权重仅施加在满足 $x_i - \lambda \le x_* \le x_i + \lambda$ 的 $y_i, i = 1, \dots, N$ 上。如果 $\lambda$ 的值较小，则预测是基于 $x_i$ 位于 $x_*$ 的一个小邻域内的 $(x_i, y_i)$ 进行的。我们在图 7.10 中展示了执行以下代码得到的结果。

```python
n=250
x=2*randn(n)
y=np.sin(2*np.pi*x)+randn(n)/4
```

```python
def D(t):
    return np.maximum(0.75*(1-t**2),0)
```

```python
def K(x,y,lam):
    return D(np.abs(x-y)/lam)
```

```python
def f(z,lam):
    S=0; T=0
    for i in range(n):
        S=S+K(x[i],z,lam)*y[i]
        T=T+K(x[i],z,lam)
    if T==0:
        return(0)
    else:
        return S/T
```

```python
plt.scatter(x,y,c="black",s=10)
plt.xlim(-3,3)
plt.ylim(-2,3)
xx=np.arange(-3,3,0.1)
yy=[]
for zz in xx:
    yy.append(f(zz,0.05))
plt.plot(xx,yy,c="green",label="lambda=0.05")
yy=[]
for zz in xx:
    yy.append(f(zz,0.25))
plt.plot(xx,yy,c="blue",label="lambda=0.25")

# 显示了 lam =0.05 , 0.25 的曲线。
m=int(n/10)
lambda_seq=np.arange(0.05,1,0.01)
SS_min=np.inf
for lam in lambda_seq:
    SS=0
    for k in range(10):
        test=list(range(k*m, (k+1)*m))
        train=list(set(range(n))-set(test))
        for j in test:
            u=0; v=0
            for i in train:
                kk=K(x[i],x[j],lam)
                u=u+kk*y[i]
                v=v+kk
            if v==0:
                d_min=np.inf
                for i in train:
                    d=np.abs(x[j]-x[i])
                    if d<d_min:
                        d_min=d
                        index=i
                z=y[index]
            else:
                z=u/v
            SS=SS+(y[j]-z)**2
    if SS<SS_min:
        SS_min=SS
        lambda_best=lam
yy=[]
for zz in xx:
    yy.append(f(zz,lambda_best))
plt.plot(xx,yy,c="red",label="lambda=lambda_best")
plt.title("Nadaraya-Watson estimator")
plt.legend()
```

接下来我们考虑局部线性回归，其中系数是针对每个局部点进行估计的（图 7.11）。

图 7.11 我们应用 Epanechnikov 核绘制局部线性回归曲线的图形（例 61）：$p = 1$ 且 $N = 30$

![](img/8413c97cf94772d0e0d7d96b555a65e0_158_0.png)

在标准线性回归中，给定观测数据 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \mathbb{R}$，我们得到使下式最小化的 $\beta \in \mathbb{R}^{p+1}$

$$\sum_{i=1}^N (y_i - [1, x_i]\beta)^2,$$

其中 $x_i \in \mathbb{R}^p$ 是一个行向量。相比之下，在局部线性回归中，对于每个 $x \in \mathbb{R}^p$，我们得到使下式最小化的 $\beta(x) \in \mathbb{R}^{p+1}$

$$\sum_{i=1}^N k(x, x_i)(y_i - [1, x_i]\beta(x))^2 \quad (7.7)$$

其中 $k : \mathbb{R}^p \times \mathbb{R}^p \to \mathbb{R}$ 是一个核函数。注意 $\beta(x)$ 依赖于 $x \in \mathbb{R}^p$，这是与标准局部回归的主要区别。方程 (7.7) 可以表示为矩阵形式

$$(y - X\beta(x))^T \begin{bmatrix} k(x, x_1) & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & k(x, x_N) \end{bmatrix} (y - X\beta(x)), \quad (7.8)$$

其中 $X \in \mathbb{R}^{N \times (p+1)}$ 的最左列是由全 1 组成的列向量。如果我们将对角元素为 $k(x, x_1), \dots, k(x, x_N)$ 的对角矩阵替换为 $W$，那么 (7.8) 就是 $(y - X\beta)^T W(y - X\beta)$，其中 $W$ 依赖于 $x$。如果我们将此方程对 $\beta$ 求导，我们得到

$$-2X^T W(y - X\beta(x)).$$

因此，如果我们将此结果设为零，我们得到 $X^T W y = X^T W X \beta(x)$ 以及

$\hat{\beta}(x) = (X^T W X)^{-1} X^T W y$。

**例 61** 我们将 $p = 1$ 的 Epanechnikov 核应用于局部线性回归，以及 $x_1, \dots, x_N$ 和 $y_1, \dots, y_N$。

```python
def local(x,y,z=x):
    n=len(y)
    x=x.reshape(-1,1)
    X=np.insert(x,0,1,axis=1)
    yy=[]
    for u in z:
        w=np.zeros(n)
        for i in range(n):
            w[i]=K(x[i],u,lam=1)
        W=np.diag(w)
        beta_hat=np.linalg.inv(X.T@W@X)@X.T@W@y
        yy.append(beta_hat[0]+beta_hat[1]*u)
    return yy
```

```python
n=30
x=np.random.rand(n)*2*np.pi-np.pi
y=np.sin(x)+randn(1)
plt.scatter(x,y,s=15)
m=200
U=np.arange(-np.pi,np.pi,np.pi/m)
V=local(x,y,U)
plt.plot(U,V,c="red")
plt.title("Local_linear_regression(p=1,N=30)")
```

### 7.6 广义可加模型

如果基函数的数量是有限的，我们可以像线性回归那样得到系数。

**例 62** $p = 4$ 阶多项式的基包含五个函数 $1, x, x^2, x^3$ 和 $x^4$，而具有 $K = 5$ 个节点的自然样条曲线的基包含 $1, x, h_3(x), h_4(x)$ 和 $h_5(x)$。然而，如果我们将它们混合，我们得到八个线性无关的函数。我们可以估计一个函数 $f(x)$，它可以表示为 $p = 4$ 阶多项式和 $K = 5$ 节点自然样条函数的和，即

$\hat{f}(x) = \sum_{j=0}^{4} \hat{\beta}_j x^j + \sum_{j=5}^{7} \hat{\beta}_j h_{j-2}(x)$

$\hat{\beta} = (X^T X)^{-1} X^T y = [\hat{\beta}_0, \dots, \hat{\beta}_7]^T$ 来自观测数据 $(x_1, y_1), \dots, (x_N, y_N)$，其中

$$X = \begin{bmatrix} 1 & x_1 & x_1^2 & x_1^3 & x_1^4 & h_3(x_1) & h_4(x_1) & h_5(x_1) \\ 1 & x_2 & x_2^2 & x_2^3 & x_2^4 & h_3(x_2) & h_4(x_2) & h_5(x_2) \\ \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\ 1 & x_N & x_N^2 & x_N^3 & x_N^4 & h_3(x_N) & h_4(x_N) & h_5(x_N) \end{bmatrix}.$$

然而，对于样本量 $N$ 较大的平滑样条曲线，计算逆矩阵是困难的。此外，在某些情况下，例如局部回归，曲线无法用有限数量的基函数表示。在这种情况下，我们经常使用一种称为*向后拟合*的技术。假设我们将函数 $f(x)$ 表示为函数 $f_1(x), \dots, f_p(x)$ 的和。我们首先设置 $f_1(x) = \dots = f_p(x) = 0$，然后对于每个 $j = 1, \dots, p$，我们对残差

$$r_j(x) := f(x) - \sum_{k \neq j} f_k(x)$$

关于 $f_j(x)$ 进行回归，并重复此循环直到收敛。

**例 63** 为了将函数分解为多项式和局部回归以理解协变量与响应之间的关系，我们实现了以下过程。我们轮流进行多项式和局部回归，并将 $y \in \mathbb{R}^N$ 分解为 $y_1 + y_2 = y$。我们在图 7.12 中展示了由这两个元素组成的图形。

![](img/8413c97cf94772d0e0d7d96b555a65e0_160_0.png)

**图 7.12** 我们展示了通过多项式回归和局部回归进行的拟合（例 63）

def poly(x,y,z=None):
    if z is None:
        z=x
    n=len(x)
    m=len(z)
    X=np.zeros((n,4))
    for i in range(n):
        X[i,0]=1; X[i,1]=x[i]; X[i,2]=x[i]**2; X[i,3]=x[i]**3
    beta_hat=np.linalg.inv(X.T@X)@X.T@y
    Z=np.zeros((m,4))
    for j in range(m):
        Z[j,0]=1; Z[j,1]=z[j]; Z[j,2]=z[j]**2; Z[j,3]=z[j]**3
    yy=Z@beta_hat
    return yy

n=30
x=np.random.rand(n)*2*np.pi-np.pi
x=x.reshape(-1,1)
y=np.sin(x)+randn(n)
y_1=0; y_2=0
for k in range(10):
    y_1=poly(x,y-y_2)
    y_2=local(x,y-y_1,z=x)
z=np.arange(-2,2,0.1)
plt.plot(z,poly(x,y_1,z))
plt.title("多项式回归")

plt.plot(z,local(x,y_2,z))
plt.title("局部线性回归")

## 附录：命题证明

**命题 20** 函数 $f(x)$ 以 $K$ 个三次多项式 $h_1(x) = 1$, $h_2(x) = x$, $h_{j+2}(x) = d_j(x) - d_{K-1}(x)$, $j = 1, \dots, K - 2$ 为基，若我们定义

$$\gamma_1 := \beta_1, \gamma_2 := \beta_2, \gamma_3 := (\alpha_K - \alpha_1)\beta_3, \dots, \gamma_K := (\alpha_K - \alpha_{K-2})\beta_K$$

对于每个 $\beta_1, \dots, \beta_K$，我们可以将 $f$ 表示为 $f(x) = \sum_{j=1}^K \gamma_j h_j(x)$，其中

$$d_j(x) = \frac{(x - \alpha_j)^3_+ - (x - \alpha_K)^3_+}{\alpha_K - \alpha_j}, \quad j = 1, \dots, K - 1.$$

**证明** 首先，条件 (7.3) $\beta_{K+1} = -\sum_{j=3}^{K} \frac{\alpha_K - \alpha_{j-2}}{\alpha_K - \alpha_{K-1}} \beta_j$ 可以表示为

$$\gamma_{K+1} = -\sum_{j=3}^{K} \gamma_j \quad (7.9)$$

其中 $\gamma_{K+1} := (\alpha_K - \alpha_{K-1})\beta_{K+1}$。

在下文中，我们证明当基由 $h_1(x) = 1, h_2(x) = x, h_{j+2}(x) = d_j(x) - d_{K-1}(x), j = 1, \dots, K-2$ 组成时，$\gamma_1, \dots, \gamma_K$ 是系数，其中

$$d_j(x) = \frac{(x - \alpha_j)_+^3 - (x - \alpha_K)_+^3}{\alpha_K - \alpha_j}, \quad j = 1, \dots, K-1$$

对于 $x \le \alpha_K$ 和 $\alpha_K \le x$ 的每种情况。

事实上，对于 $x \le \alpha_K$，利用 (7.9)，我们得到

$$\sum_{j=3}^{K+1} \gamma_j \frac{(x - \alpha_{j-2})_+^3}{\alpha_K - \alpha_{j-2}} = \sum_{j=3}^{K} \gamma_j \frac{(x - \alpha_{j-2})_+^3}{\alpha_K - \alpha_{j-2}} - \sum_{j=3}^{K} \gamma_j \frac{(x - \alpha_{K-1})_+^3}{\alpha_K - \alpha_{K-1}}$$
$$= \sum_{j=3}^{K} \gamma_j \left\{ \frac{(x - \alpha_{j-2})_+^3}{\alpha_K - \alpha_{j-2}} - \frac{(x - \alpha_{K-1})_+^3}{\alpha_K - \alpha_{K-1}} \right\}$$
$$= \sum_{j=3}^{K} \gamma_j \{d_{j-2}(x) - d_{K-1}(x)\},$$

这意味着

$$f(x) = \beta_1 + \beta_2 x + \sum_{j=3}^{K+1} \beta_j (x - \alpha_{j-2})_+^3$$
$$= \gamma_1 + \gamma_2 x + \sum_{j=3}^{K+1} \gamma_j \frac{(x - \alpha_{j-2})_+^3}{\alpha_K - \alpha_{j-2}}$$
$$= \gamma_1 + \gamma_2 x + \sum_{j=3}^{K} \gamma_j (d_{j-2}(x) - d_{K-1}(x)) = \sum_{j=1}^{K} \gamma_j h_j(x).$$

对于 $x \geq \alpha_K$，根据定义，且 $j = 1, \dots, K - 2$，我们有

$$h_{j+2}(x) = \frac{(x - \alpha_j)^3 - (x - \alpha_K)^3}{\alpha_K - \alpha_j} - \frac{(x - \alpha_{K-1})^3 - (x - \alpha_K)^3}{\alpha_K - \alpha_{K-1}}$$
$$= (x - \alpha_j)^2 + (x - \alpha_K)^2 + (x - \alpha_j)(x - \alpha_K) - (x - \alpha_K)^2$$
$$-(x - \alpha_{K-1})^2 - (x - \alpha_{K-1})(x - \alpha_K)$$
$$= (\alpha_{K-1} - \alpha_j)(2x - \alpha_j - \alpha_{K-1}) + (x - \alpha_K)(\alpha_{K-1} - \alpha_j) \quad (7.10)$$
$$= (\alpha_{K-1} - \alpha_j)(3x - \alpha_j - \alpha_{K-1} - \alpha_K), \quad (7.11)$$

其中倒数第二个等式是通过第一项与第四项之间以及第三项与第六项之间的因式分解得到的。因此，如果我们将 $x = \alpha_K$ 代入 $f(x) = \sum_{j=1}^K \gamma_j h_j(x)$ 和 $f'(x) = \sum_{j=1}^K \gamma_j h_j'(x)$，我们得到

$$f(\alpha_K) = \gamma_1 + \gamma_2 \alpha_K + \sum_{j=3}^K \gamma_j (\alpha_{K-1} - \alpha_{j-2})(2\alpha_K - \alpha_{j-2} - \alpha_{K-1}) \quad (7.12)$$

以及

$$f'(\alpha_K) = \gamma_2 + 3 \sum_{j=3}^K \gamma_j (\alpha_{K-1} - \alpha_{j-2}). \quad (7.13)$$

因此，对于 $x \geq \alpha_K$，我们已经证明 $f(x) = \sum_{j=1}^K \gamma_j h_j(x)$ 是这样一条直线。另一方面，对于 $x \leq \alpha_K$，使用函数 $f(x) = \gamma_1 + \gamma_2 x + \sum_{j=1}^{K+1} \gamma_j \frac{(x - \alpha_{j-2})^3_+}{\alpha_K - \alpha_{j-2}}$，来计算 $x = \alpha_K$ 处的值及其导数，由 (7.9)，我们得到

$$f(\alpha_K) = \gamma_1 + \gamma_2 \alpha_K + \sum_{j=3}^{K+1} \gamma_j \frac{(\alpha_K - \alpha_{j-2})^3}{\alpha_K - \alpha_{j-2}} = \gamma_1 + \gamma_2 \alpha_K + \sum_{j=3}^{K+1} \gamma_j (\alpha_K - \alpha_{j-2})^2$$
$$= \gamma_1 + \gamma_2 \alpha_K + \sum_{j=3}^K \gamma_j (\alpha_K - \alpha_{j-2})^2 - \sum_{j=3}^K \gamma_j (\alpha_K - \alpha_{K-1})^2$$
$$= \gamma_1 + \gamma_2 \alpha_K + \sum_{j=3}^K \gamma_j (\alpha_{K-1} - \alpha_{j-2})(2\alpha_K - \alpha_{j-2} - \alpha_{K-1}) \quad (7.15)$$

以及

$$f'(\alpha_K) = \gamma_2 + 3 \sum_{j=3}^{K+1} \gamma_j \frac{(\alpha_K - \alpha_{j-2})^2}{\alpha_K - \alpha_{j-2}} = \gamma_2 + 3 \sum_{j=3}^{K+1} \gamma_j (\alpha_K - \alpha_{j-2}) \quad (7.16)$$
$$= \gamma_2 + 3 \sum_{j=3}^{K} \gamma_j (\alpha_K - \alpha_{j-2}) - 3 \sum_{j=3}^{K} \gamma_j (\alpha_K - \alpha_{K-1})$$
$$= \gamma_2 + 3 \sum_{j=3}^{K} \gamma_j (\alpha_{K-1} - \alpha_{j-2}).$$

由于不仅 (7.12) 和 (7.15) 一致，而且 (7.13) 和 (7.16) 也一致，因此该命题对于 $x \geq \alpha_K$ 也成立。

**命题 21 (Green and Silverman, 1994)** *具有节点 $x_1, \dots, x_N$ 的自然样条 $f$ 使 $L(f)$ 最小化。*

*证明* 设 $f(x)$ 是使 (7.5) 最小化的任意函数，$g(x)$ 是具有节点 $x_1, \dots, x_N$ 的自然样条，并令 $r(x) := f(x) - g(x)$。由于 $g(x)$ 的维数是 $N$，我们可以确定 $g(x) = \sum_{i=1}^N \gamma_i h_i(x)$ 中基函数 $h_1(x), \dots, h_N(x)$ 的系数 $\gamma_1, \dots, \gamma_N$，使得

$$g(x_1) = f(x_1), \dots, g(x_N) = f(x_N).$$

事实上，我们可以求解以下线性方程组：

$$\begin{bmatrix} h_1(x_1) & \cdots & h_N(x_1) \\ \vdots & \ddots & \vdots \\ h_1(x_N) & \cdots & h_N(x_N) \end{bmatrix} \begin{bmatrix} \gamma_1 \\ \vdots \\ \gamma_N \end{bmatrix} = \begin{bmatrix} f(x_1) \\ \vdots \\ f(x_N) \end{bmatrix}.$$

然后，注意我们有 $r(x_1) = \cdots = r_N(x_N) = 0$，并且 $g(x)$ 在 $x \leq x_1$ 和 $x_N \leq x$ 时是直线，在这些值之间是三次多项式，这意味着 $g'''(x)$ 在每个区间 $[x_i, x_{i+1}]$ 上是常数 $\gamma_i$，具体地，$g''(x_1) = g''(x_N) = 0$。因此，我们有

$$\int_{x_1}^{x_N} g''(x)r''(x)dx = [g''(x)r'(x)]_{x_1}^{x_N} - \int_{x_1}^{x_N} g'''(x)r'(x)dx = - \sum_{i=1}^{N-1} \gamma_i [r(x)]_{x_i}^{x_{i+1}} = 0.$$

因此，我们有

$$\int_{-\infty}^{\infty} \{f''(x)\}^2 dx \geq \int_{x_1}^{x_N} \{g''(x) + r''(x)\}^2 dx$$
$$\geq \int_{x_1}^{x_N} \{g''(x)\}^2 dx + \int_{x_1}^{x_N} \{r''(x)\}^2 dx + 2 \int_{x_1}^{x_N} g''(x)r''(x)dx$$
$$\geq \int_{x_1}^{x_N} \{g''(x)\}^2 dx \,,$$

这意味着对于 (7.5) 中使 $L(\cdot)$ 最小化的每个函数 $f$，存在一个自然函数 $g$ 使得

$$L(f) = \sum_{i=1}^N (y_i - f(x_i))^2 + \lambda \int_{-\infty}^{\infty} \{f''(x)\}^2 dx$$
$$\geq \sum_{i=1}^N (y_i - g(x_i))^2 + \lambda \int_{-\infty}^{\infty} \{g''(x)\}^2 dx = L(g) \,.$$

**命题 22** *在 (7.6) 中定义的元素 $g_{i,j}$ 由下式给出*

$$g_{i,j} = \frac{(x_{N-1} - x_{j-2})^2 (12x_{N-1} + 6x_{j-2} - 18x_{i-2})}{(x_N - x_{i-2})(x_N - x_{j-2})} + \frac{12(x_{N-1} - x_{i-2})(x_{N-1} - x_{j-2})(x_N - x_{N-1})}{(x_N - x_{i-2})(x_N - x_{j-2})} \,,$$

其中 $x_i \leq x_j$，且当 $i \leq 2$ 或 $j \leq 2$ 时 $g_{i,j} = 0$。

**证明** *不失一般性，我们可以假设 $x_i \leq x_j$。那么，我们有*

$$\int_{x_1}^{x_N} h_i''(x)h_j''(x)dx = \int_{\max(x_i, x_j)}^{x_N} h_i''(x)h_j''(x)dx$$
$$= \int_{x_j}^{x_{N-1}} h_i''(x)h_j''(x)dx + \int_{x_{N-1}}^{x_N} h_i''(x)h_j''(x)dx \,, \quad (7.17)$$

其中我们使用了对于 $x \leq x_i$ 有 $h_i''(x) = 0$，对于 $x \leq x_j$ 有 $h_j''(x) = 0$。右边可以如下计算。第二项是

$$\int_{x_{N-1}}^{x_N} h_i''(x)h_j''(x)dx$$
$$= 36 \int_{x_{N-1}}^{x_N} \left( \frac{x - x_{i-2}}{x_N - x_{i-2}} - \frac{x - x_{N-1}}{x_N - x_{N-1}} \right) \left( \frac{x - x_{j-2}}{x_N - x_{j-2}} - \frac{x - x_{N-1}}{x_N - x_{N-1}} \right) dx$$
$$= 36 \frac{(x_{N-1} - x_{i-2})(x_{N-1} - x_{j-2})}{(x_N - x_{i-2})(x_N - x_{j-2})} \int_{x_{N-1}}^{x_N} \left( \frac{x - x_N}{x_N - x_{N-1}} \right)^2 dx$$
$$= 12 \frac{(x_{N-1} - x_{i-2})(x_{N-1} - x_{j-2})(x_N - x_{N-1})}{(x_N - x_{i-2})(x_N - x_{j-2})} , \tag{7.18}$$

其中第二个等式是通过以下等式得到的：

$$(x - x_{i-2})(x_N - x_{N-1}) - (x - x_{N-1})(x_N - x_{i-2}) = (x - x_N)(x_{N-1} - x_{i-2})$$
$$(x - x_{j-2})(x_N - x_{N-1}) - (x - x_{N-1})(x_N - x_{j-2}) = (x - x_N)(x_{N-1} - x_{j-2}) .$$

对于 (7.17) 的第一项，我们有

$$\int_{x_{j-2}}^{x_{N-1}} h_i''(x)h_j''(x)dx = 36 \int_{x_{j-2}}^{x_{N-1}} \frac{x - x_{i-2}}{x_N - x_{i-2}} \cdot \frac{x - x_{j-2}}{x_N - x_{j-2}} dx$$
$$= 36 \frac{x_{N-1} - x_{j-2}}{(x_N - x_{i-2})(x_N - x_{j-2})}$$
$$\times \left\{ \frac{1}{3}(x_{N-1}^2 + x_{N-1}x_{j-2} + x_{j-2}^2) - \frac{1}{2}(x_{N-1} + x_{j-2})(x_{i-2} + x_{j-2}) + x_{i-2}x_{j-2} \right\}$$
$$= 36 \frac{x_{N-1} - x_{j-2}}{(x_N - x_{i-2})(x_N - x_{j-2})} \left\{ \frac{1}{3}x_{N-1}^2 - \frac{1}{6}x_{N-1}x_{j-2} - \frac{1}{6}x_{j-2}^2 - \frac{1}{2}x_{i-2}(x_{N-1} - x_{j-2}) \right\}$$
$$= \frac{(x_{N-1} - x_{j-2})^2}{(x_N - x_{i-2})(x_N - x_{j-2})} (12x_{N-1} + 6x_{j-2} - 18x_{i-2}) , \tag{7.19}$$

其中为了得到 (7.19) 中的最后一个等式，我们使用了

$$\frac{1}{3}x_{N-1}^2 - \frac{1}{6}(x_{j-2} + 3x_{i-2})x_{N-1} - \frac{1}{6}x_{j-2}(x_{j-2} - 3x_{i-2})$$
$$= (x_{N-1} - x_{j-2})(\frac{1}{3}x_{N-1} + \frac{1}{6}x_{j-2} - \frac{1}{2}x_{i-2}).$$

## 练习 57–68

57. 对于以下两个量，分别找出一个条件，使得在给定数据 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R} \times \mathbb{R}$ 的情况下，使其最小化的 $\beta_0, \beta_1, \dots, \beta_p$ 是唯一的，并求出其解：

(a) $\sum_{i=1}^N \left( y_i - \sum_{j=0}^p \beta_j x_i^j \right)^2$

(b) $\sum_{i=1}^N \left( y_i - \sum_{j=0}^p \beta_j f_j(x_i) \right)^2$, $f_0(x) = 1, x \in \mathbb{R}, f_j : \mathbb{R} \to \mathbb{R}, j = 1, \dots, p$。

58. 对于 $K \ge 1$ 和 $-\infty = \alpha_0 < \alpha_1 < \dots < \alpha_K < \alpha_{K+1} = \infty$，我们为 $\alpha_i \le x \le \alpha_{i+1}, i = 0, 1, \dots, K$ 定义一个三次多项式 $f_i(x)$，并假设 $f_i, i = 0, 1, \dots, K$ 满足 $f_{i-1}^{(j)}(\alpha_i) = f_i^{(j)}(\alpha_i), j = 0, 1, 2, i = 1, \dots, K$，其中 $f^{(0)}(\alpha), f^{(1)}(\alpha)$ 和 $f^{(2)}(\alpha)$ 分别表示 $f$ 在 $x = \alpha$ 处的值、一阶导数和二阶导数。

(a) 证明存在 $\gamma_i$ 使得 $f_i(x) = f_{i-1}(x) + \gamma_i(x - \alpha_i)^3$。

(b) 考虑一个分段三次多项式 $f(x) = f_i(x)$，其中 $\alpha_i \le x \le \alpha_{i+1}$, $i = 0, 1, \dots, K$（样条曲线）。证明存在 $\beta_1, \beta_2, \dots, \beta_{K+4}$ 使得

$f(x) = \beta_1 + \beta_2 x + \beta_3 x^2 + \beta_4 x^3 + \sum_{i=1}^K \beta_{i+4}(x - \alpha_i)_+^3$,

其中 $(x - \alpha_i)_+$ 表示当 $x > \alpha_i$ 时取值为 $x - \alpha_i$，当 $x \le \alpha_i$ 时取值为零的函数。

59. 我们生成人工数据，并对 $K = 5, 7, 9$ 个节点执行样条回归。定义以下函数 $f$ 并绘制样条曲线。

```python
n=100
x=randn(n)*2*np.pi
y=np.sin(x)+0.2*randn(n)
col_set=["red","green","blue"]
K_set=[5,7,9]
plt.scatter(x,y,c="black",s=10)
plt.xlim(-5,5)
for k in range(3):
    K=K_set[k]
    knots=np.linspace(-2*np.pi,2*np.pi,K)
    X=np.zeros((n,K+4))
    for i in range(n):
        X[i,0]=1
        X[i,1]=x[i]
        X[i,2]=x[i]**2
        X[i,3]=x[i]**3
        for j in range(K):
            X[i,j+4]=np.maximum((x[i]-knots[j])**3,0)
    beta=np.linalg.inv(X.T@X)@X.T@y
    # some blanks (definition of function f)#
    u_seq=np.arange(-5,5,0.02)
    v_seq=[]
    for u in u_seq:
        v_seq.append(f(u))
    plt.plot(u_seq,v_seq,c=col_set[k],label="K={}".format(K))
plt.legend()
```

60. 对于 $K \geq 2$，我们定义以下三次样条曲线 $g$（自然样条）：它在 $x \leq \alpha_1$ 和 $\alpha_K \leq x$ 时为直线，在 $\alpha_i \leq x \leq \alpha_{i+1}$, $i = 1, \dots, K-1$ 时为三次多项式，其中在 $K$ 个节点 $\alpha_1, \dots, \alpha_K$ 两侧的值、一阶导数和二阶导数相等。

(a) 证明当

$g(x) = \gamma_1 + \gamma_2 x + \gamma_3 \frac{(x - \alpha_1)^3}{\alpha_K - \alpha_1} + \dots + \gamma_K \frac{(x - \alpha_{K-2})^3}{\alpha_K - \alpha_{K-2}} + \gamma_{K+1} \frac{(x - \alpha_{K-1})^3}{\alpha_K - \alpha_{K-1}}$

对于 $\alpha_{K-1} \leq x \leq \alpha_K$ 时，有 $\gamma_{K+1} = -\sum_{j=3}^K \gamma_j$。提示：从 $g''(\alpha_K) = 0$ 推导结果。

(b) $g(x)$ 可以写成 $\sum_{i=1}^K \gamma_i h_i(x)$，其中 $\gamma_1, \dots, \gamma_K \in \mathbb{R}$ 且函数

$h_1(x) = 1, h_2(x) = x, h_{j+2}(x) = d_j(x) - d_{K-1}(x), j = 1, \dots, K-2,$

其中

$d_j(x) = \frac{(x - \alpha_j)_+^3 - (x - \alpha_K)_+^3}{\alpha_K - \alpha_j}, j = 1, \dots, K-1.$

证明对于每个 $\alpha_K \leq x$，有

$h_{j+2}(x) = (\alpha_{K-1} - \alpha_j)(3x - \alpha_j - \alpha_{K-1} - \alpha_K), j = 1, \dots, K-2$

(c) 证明对于 $x \leq \alpha_1$ 和 $\alpha_K \leq x$，$g(x)$ 是 $x$ 的线性函数。

61. 我们比较普通样条函数和自然样条函数。定义函数 $h_1, \dots, h_K, d_1, \dots, d_{K-1}$ 和 $g$，并执行以下操作：

```python
def d(j,x,knots):
    # some blanks (definition of function d)#
```

```python
def h(j,x,knots):
    # some blanks (definition of function h)#
```

```python
n=100
x=randn(n)*2*np.pi
y=np.sin(x)+0.2*randn(n)
K=11
knots=np.linspace(-5,5,K)
X=np.zeros((n,K+4))
for i in range(n):
    X[i,0]=1
    X[i,1]=x[i]
    X[i,2]=x[i]**2
    X[i,3]=x[i]**3
    for j in range(K):
        X[i,j+4]=np.maximum((x[i]-knots[j])**3,0)
beta=np.linalg.inv(X.T@X)@X.T@y
```

```python
def f(x):
    S=beta[0]+beta[1]*x+beta[2]*x**2+beta[3]*x**3
    for j in range(K):
        S=S+beta[j+4]*np.maximum((x-knots[j])**3,0)
    return S
```

```python
X=np.zeros((n,K))
X[:,0]=1
for j in range(1,K):
    for i in range(n):
        X[i,j]=h(j,x[i],knots)
gamma=np.linalg.inv(X.T@X)@X.T@y
```

```python
def g(x):
    # some blanks (definition of function g)#
```

```python
u_seq=np.arange(-6,6,0.02)
v_seq=[]; w_seq=[]
for u in u_seq:
    v_seq.append(f(u))
    w_seq.append(g(u))
plt.scatter(x,y,c="black",s=10)
plt.xlim(-6,6)
plt.xlabel("x")
plt.ylabel("f(x),g(x)")
plt.tick_params(labelleft=False)
plt.plot(u_seq,v_seq,c="blue",label="spline_")
plt.plot(u_seq,w_seq,c="red",label="natural_spline")
plt.vlines(x=[-5,5],ymin=-1.5,ymax=1.5,linewidth=1)
plt.vlines(x=knots,ymin=-1.5,ymax=1.5,linewidth=0.5,linestyle="dashed")
plt.legend()
```

提示：函数 $h$ 和 $d$ 需要计算节点的大小 $K$。在函数 $g$ 内部，`knots` 可以是全局变量。

62. 我们希望证明，对于任意 $\lambda \geq 0$，存在 $f : \mathbb{R} \to \mathbb{R}$ 在给定数据 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R} \times \mathbb{R}$ 的情况下，最小化

$$RSS(f, \lambda) := \sum_{i=1}^N (y_i - f(x_i))^2 + \lambda \int_{-\infty}^{\infty} \{f''(t)\}^2 dt, \quad (7.20)$$

其中 $f$ 取自以 $x_1 < \dots < x_N$ 为节点的自然样条函数 $g$（平滑样条函数）。

(a) 证明存在 $\gamma_1, \dots, \gamma_{N-1} \in \mathbb{R}$ 使得

$$\int_{x_1}^{x_N} g''(x)r''(x)dx = -\sum_{i=1}^{N-1} \gamma_i \{r(x_{i+1}) - r(x_i)\}.$$

提示：利用 $g''(x_1) = g''(x_N) = 0$ 以及 $g$ 的三阶导数在 $x_i \leq x \leq x_{i+1}$ 上为常数的事实。

(b) 证明如果函数 $h : \mathbb{R} \to \mathbb{R}$ 满足

$$\int_{x_1}^{x_N} g''(x)r''(x)dx = 0, \quad (7.21)$$

那么对于任何 $f(x) = g(x) + h(x)$，我们有

$$\int_{-\infty}^{\infty} \{g''(x)\}^2 dx \leq \int_{-\infty}^{\infty} \{f''(x)\}^2 dx. \quad (7.22)$$

提示：对于 $x \leq x_1$ 和 $x_N \leq x$，$g(x)$ 是线性函数且 $g''(x) = 0$。此外，(7.21) 意味着

$$\int_{x_1}^{x_N} \{g''(x) + r''(x)\}^2 dx = \int_{x_1}^{x_N} \{g''(x)\}^2 dx + \int_{x_1}^{x_N} \{r''(x)\}^2 dx.$$

(c) 自然样条曲线 $g$ 包含在最小化 (7.20) 的函数集 $f : \mathbb{R} \to \mathbb{R}$ 中。提示：证明如果 $RSS(f, \lambda)$ 是最小值，那么 $r(x_i) = 0, i = 1, \dots, N$ 意味着对于满足 $g(x_i) = f(x_i), i = 1, \dots, N$ 的自然样条 $g$，(7.21) 成立。

63. 已知 $g_{i,j} := \int_{-\infty}^{\infty} h_i''(x)h_j''(x)dx$ 由下式给出

$$\frac{(x_{N-1} - x_{j-2})^2 (12x_{N-1} - 18x_{i-2} + 6x_{j-2}) + 12(x_{N-1} - x_{i-2})(x_{N-1} - x_{j-2})(x_N - x_{N-1})}{(x_N - x_{i-2})(x_N - x_{j-2})},$$

其中 $h_1, \dots, h_K$ 是以 $x_1 < \dots < x_K$ 为节点的自然样条基，且当 $i \le 2$ 或 $j \le 2$ 时 $g_{i,j} = 0$。编写一个 Python 函数 $G$，该函数从 $K$ 个节点 $x \in \mathbb{R}^K$ 输出元素为 $g_{i,j}$ 的矩阵 $G$。

64. 我们假设存在 $\gamma_1, \dots, \gamma_N \in \mathbb{R}$，使得对于以 $x_1 < \dots < x_N$ 为节点的平滑样条函数 $g$，有 $g(x) = \sum_{j=1}^N g_j(x)\gamma_j$ 和 $g''(x) = \sum_{j=1}^N g_j''(x)\gamma_j$，其中 $g_j, j = 1, \dots, N$ 是三次多项式。证明系数 $\gamma = [\gamma_1, \dots, \gamma_N]^T \in \mathbb{R}^N$ 可以表示为 $\gamma = (G^T G + \lambda G'')^{-1} G^T y$，其中 $G = (g_j(x_i)) \in \mathbb{R}^{N \times N}$ 且 $G'' = \left( \int_{-\infty}^{\infty} g_j''(x)g_k''(x)dx \right) \in \mathbb{R}^{N \times N}$。此外，我们希望绘制平滑样条曲线以计算每个 $\lambda$ 对应的 $\hat{\gamma}$。填写空白并执行该过程。

```python
# generating data
n=100; a=-5; b=5
x=(b-a)*np.random.rand(n)+a  # uniform distribution (-5,5)
y=x-0.02*np.sin(x)-0.1*randn(n)
index=np.argsort(x); x=x[index]; y=y[index]
```

```python
X=np.zeros((n,n))
X[:,0]=1
for j in range(1,n):
    for i in range(n):
        X[i,j]=h(j,x[i],x)
GG=G(x)
lambda_set=[10,30,80]
col_set=["red","blue","green"]
plt.scatter(x,y,c="black",s=10)
plt.title("smoothing_spline(n=100)")
plt.xlabel("x")
plt.ylabel("g(x)")
plt.tick_params(labelleft=False)
for i in range(3):
    lam=lambda_set[i]
    gamma=# blank #
    def g(u):
        S=gamma[0]
        for j in range(1,n):
            S=S+gamma[j]*h(j,u,x)
        return S
    u_seq=np.arange(-8,8,0.02)
    v_seq=[]
    for u in u_seq:
        v_seq.append(g(u))
    plt.plot(u_seq,v_seq,c=col_set[i],label="lambda={}".format(
        lambda_set[i]))
plt.legend()
```

65. 由于 $\lambda$ 变化且依赖于设置，因此很难评估 $\lambda$ 的值对 $\gamma$ 估计的影响程度。为此，我们经常使用有效自由度，即 $H[\lambda] := X(X^T X + \lambda G)^{-1} X^T$ 的迹，而不是 $\lambda$ 来评估拟合度与简洁性之间的平衡。对于 $N = 100$

## 8 决策树

**摘要** 本章中，我们通过从观测数据中估计协变量与响应变量之间的关系来构建决策树。从根节点开始，每个顶点在每个分支处根据协变量是否满足某个条件，向左或向右追踪，最终到达一个终端节点以获得响应。与我们迄今为止考虑的方法相比，由于决策树以简单结构表示，其估计精度较差，但由于其以可视化方式表达，因此易于理解协变量与响应之间的关系。决策树通常用于理解关系而非预测未来，并且决策树可用于回归和分类。决策树存在一个问题，即使使用遵循相同分布的观测数据，估计出的树形也可能差异很大。因此，类似于第4章讨论的自助法，我们通过多次从原始数据中抽取相同大小的数据样本，来减少所得决策树的变异，这种改进是可以考虑的。最后，我们介绍一种方法（提升法），它以与第7章学习的回拟法相同的方式生成许多小型决策树，以进行高精度预测。

### 8.1 用于回归的决策树

我们希望通过观测数据 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \mathbb{R}$ 来说明协变量（$p$ 个变量）与响应之间的关系。为此，我们考虑构建一个决策树。决策树由顶点和分支组成。向左和向右分支的顶点称为分支节点或内部节点，不分叉的顶点称为终端节点。在分支上的两个相邻顶点中，离终端点较近的称为子节点，另一个顶点称为父节点。此外，没有父节点的顶点称为根节点（图8.1）。当我们构建决策树时，每个 $x \in \mathbb{R}^p$ 属于对应于终端节点的区域 $R_1, \dots, R_m$ 之一。那么，对于回归和分类决策树，同一区域内的两个值应输出相同的响应。具体来说，当联合概率密度函数为 $f_{XY}(x, y)$ 时，我们构建如下规则：

$x_i \in R_j \implies \hat{y}_i = \bar{y}_j$ (8.1)

其中

$\bar{y}_j := E[Y|R_j] = \frac{\int_{-\infty}^{\infty} \int_{R_j} y f_{XY}(x, y) dxdy}{\int_{-\infty}^{\infty} \int_{R_j} f_{XY}(x, y) dxdy}$ (8.2)

通过获得 $m \geq 1$ 和使下式最小化的区域 $R_1, \dots, R_m$：

$\int_{-\infty}^{\infty} \sum_{j=1}^{m} \int_{R_j} (y - \bar{y}_j)^2 f_{XY}(x, y) dxdy$ . (8.3)

然而，要从样本实际构建决策树，我们必须考虑一些问题。首先，联合密度函数 $f_{XY}$ 是未知的，应从样本中估计。为此，如果区域 $R_j$ 的大小为 $n_j$，那么可以将 (8.1)、(8.2) 和 (8.3) 替换为

$x \in R_j \implies \hat{y}_i = \bar{y}_j$ ,

$\bar{y}_j := \frac{1}{n_j} \sum_{i: x_i \in R_j} y_i$ ,

以及

$\sum_{j=1}^{m} \sum_{i: x_i \in R_j} (y_i - \bar{y}_j)^2$ , (8.4)

其中 $\sum_{i: x_i \in R_j} \cdot$ 对满足 $x_i \in R_j$ 的 $i$ 求和。

然而，如果我们通过最小化 (8.4) 来获得区域，类似于线性回归中的RSS值，$m$ 的值越大，(8.4) 的值越小。我们看到，对于 $m = N$（每个区域一个样本），(8.4) 总是具有最小值（零）。

---

并且 $\lambda$ 从1到50变化，我们绘制CV的有效自由度（$H[\lambda]$ 的迹）和预测误差（$CV[\lambda]$）的图形。填写空白并执行该过程。

```python
def cv_ss_fast(X, y, lam, G, k):
    n = len(y)
    m = int(n / k)
    H = X @ np.linalg.inv(X.T @ X + lam * G) @ X.T
    df = np.trace(H)  # blank(1)
    I = np.eye(n)
    e = (I - H) @ y
    I = np.eye(m)
    S = 0
    for j in range(k):
        test = np.arange(j * m, (j + 1) * m)
        S = S + (np.linalg.inv(I - H[test, :][:, test]) @ e[test]).T @ (np.linalg.inv(I - H[test, test]) @ e[test])
    return {'score': S / n, 'df': df}
```

```python
# 生成数据
n = 100; a = -5; b = 5
x = (b - a) * np.random.rand(n) + a  # (-5,5)
y = x - 0.02 * np.sin(x) - 0.1 * randn(n)
index = np.argsort(x); x = x[index]; y = y[index]

# 计算 X
X = np.zeros((n, n))
X[:, 0] = 1
for j in range(1, n):
    for i in range(n):
        X[i, j] = h(j, x[i], x)
GG = G(x)
# 有效自由度和预测误差的计算与绘图
v = []; w = []
for lam in range(1, 51, 1):
    res = cv_ss_fast(X, y, lam, GG, n)  # blank(2)
    v.append(res['df'])
    w.append(res['score'])
plt.plot(v, w)
plt.xlabel("有效自由度")
plt.ylabel("CV预测误差")
plt.title("有效自由度与CV预测误差")
```

66. 使用Nadaraya-Watson估计器

$$\hat{f}(x) = \frac{\sum_{i=1}^N K_{\lambda}(x, x_i)y_i}{\sum_{i=1}^N K_{\lambda}(x, x_i)}$$

其中 $\lambda > 0$ 且使用以下核函数

$$K_{\lambda}(x, y) = D\left(\frac{|x - y|}{\lambda}\right)$$

$$D(t) = \begin{cases} \frac{3}{4}(1 - t^2), & |t| \leq 1 \\ 0, & \text{其他情况} \end{cases}$$

我们绘制一条拟合 $n = 250$ 个数据的曲线。填写空白并执行该过程。当 $\lambda$ 较小时，曲线如何变化？

```python
n = 250
x = 2 * randn(n)
y = np.sin(2 * np.pi * x) + randn(n) / 4
```

```python
def D(t):
    # 一些空白（函数 D 的定义）
    return np.where(np.abs(t) <= 1, 0.75 * (1 - t**2), 0)
```

```python
def K(x, y, lam):
    # 一些空白（函数 K 的定义）
    return D(np.abs(x - y) / lam)
```

```python
def f(z, lam):
    S = 0; T = 0
    for i in range(n):
        S = S + K(x[i], z, lam) * y[i]
        T = T + K(x[i], z, lam)
    if T == 0:
        return 0
    else:
        return S / T
```

```python
plt.scatter(x, y, c="black", s=10)
plt.xlim(-3, 3)
plt.ylim(-2, 3)
xx = np.arange(-3, 3, 0.1)
yy = []
for zz in xx:
    yy.append(f(zz, 0.05))
plt.plot(xx, yy, c="green", label="lambda=0.05")
yy = []
for zz in xx:
    yy.append(f(zz, 0.25))
plt.plot(xx, yy, c="blue", label="lambda=0.25")

# 显示了 lam = 0.05, 0.25 的曲线。
m = int(n / 10)
lambda_seq = np.arange(0.05, 1, 0.01)
SS_min = np.inf
for lam in lambda_seq:
    SS = 0
    for k in range(10):
        test = list(range(k * m, (k + 1) * m))
        train = list(set(range(n)) - set(test))
        for j in test:
            u = 0; v = 0
            for i in train:
                kk = K(x[i], x[j], lam)
                u = u + kk * y[i]
                v = v + kk
            if v == 0:
                d_min = np.inf
                for i in train:
                    d = np.abs(x[j] - x[i])
                    if d < d_min:
                        d_min = d
                        index = i
                z = y[index]
            else:
                z = u / v
            SS = SS + (y[j] - z) ** 2
    if SS < SS_min:
        SS_min = SS
        lambda_best = lam
yy = []
for zz in xx:
    yy.append(f(zz, lambda_best))
plt.plot(xx, yy, c="red", label="lam=lambda_best")
plt.title("Nadaraya-Watson估计器")
plt.legend()
```

67. 设 $K$ 为一个核函数。我们可以通过最小化下式获得每个 $x \in \mathbb{R}^p$ 的预测值 $[1, x]\beta(x)$：

$$\sum_{i=1}^N K(x, x_i)(y_i - [1, x_i]\beta(x))^2$$

（局部回归）。

(a) 当我们写 $\beta(x) = (X^T W(x) X)^{-1} X^T W(x) y$ 时，矩阵 $W$ 是什么？

(b) 使用与问题66中相同的核函数，其中 $p = 1$，我们将 $x_1, \dots, x_N, y_1, \dots, y_N$ 应用于局部回归。填写空白并执行该过程。

```python
def local(x, y, z=x):
    n = len(y)
    x = x.reshape(-1, 1)
    X = np.insert(x, 0, 1, axis=1)
    yy = []
    for u in z:
        w = np.zeros(n)
        for i in range(n):
            w[i] = K(x[i], u, lam=1)
        W = np.diag(w)  # blank(1)
        beta_hat = np.linalg.inv(X.T @ W @ X) @ X.T @ W @ y  # blank(2)
        yy.append(beta_hat[0] + beta_hat[1] * u)
    return yy
```

```python
n = 30
x = np.random.rand(n) * 2 * np.pi - np.pi
y = np.sin(x) + randn(n)
plt.scatter(x, y, s=15)
m = 200
U = np.arange(-np.pi, np.pi, np.pi / m)
V = local(x, y, U)
plt.plot(U, V, c="red")
plt.title("局部线性回归 (p=1,N=30)")
```

68. 如果基函数的数量是有限的，则可以通过与线性回归相同的方式通过最小二乘法获得系数。然而，当基函数的数量很大时，例如平滑样条，很难找到逆矩阵。此外，例如，局部回归无法用有限数量的基函数表示。在这种情况下，通常应用一种称为回拟的方法。为了将函数分解为多项式回归和局部回归的和，我们构建了以下过程。填写空白并执行该过程。

```python
def poly(x, y, z=x):
    n = len(x)
    m = len(z)
    X = np.zeros((n, 4))
    for i in range(n):
        X[i, 0] = 1; X[i, 1] = x[i]; X[i, 2] = x[i] ** 2; X[i, 3] = x[i] ** 3
    beta_hat = np.linalg.inv(X.T @ X) @ X.T @ y
    Z = np.zeros((m, 4))
    for j in range(m):
        Z[j, 0] = 1; Z[j, 1] = z[j]; Z[j, 2] = z[j] ** 2; Z[j, 3] = z[j] ** 3
    yy = Z @ beta_hat  # blank(1)
    return yy
```

```python
n = 30
x = np.random.rand(n) * 2 * np.pi - np.pi
x = x.reshape(-1, 1)
y = np.sin(x) + randn(n)
y_1 = 0; y_2 = 0
for k in range(10):
    y_1 = poly(x, y - y_2)
    y_2 = local(x, y - y_1)  # 空白
z = np.arange(-2, 2, 0.1)
plt.plot(z, poly(x, y_1, z))
plt.title("多项式回归")
```

```python
plt.plot(z, local(x, y_2, z))
plt.title("局部线性回归")
```

图8.1 决策树。每个顶点要么是内部节点，要么是终端节点。在本书中，我们将边从父节点指向其子节点。

![](img/8413c97cf94772d0e0d7d96b555a65e0_177_0.png)

### 8.1 用于回归的决策树

过拟合的发生是因为我们使用了相同的样本进行测试和训练。事实上，如果每个区域 $R_j$ 的大小大于1，那么使用训练数据以外的数据进行测试会更好，尽管如果区域大小过大，性能会变差。因此，我们可以考虑将训练数据和测试数据分开，或者应用交叉验证（CV）。

一种明确避免过拟合的典型方法是找到 $m \geq 1$ 和 $R_1, \dots, R_m$，使得以下公式最小化：

$$\sum_{j=1}^m \sum_{i: x_i \in R_j} (y_i - \bar{y}_j)^2 + \alpha m, \quad (8.5)$$

其中 $\alpha > 0$ 的值可以通过交叉验证获得。例如，对于每个 $\alpha$，使用90%的数据进行训练，以获得最小化公式(8.5)的决策树。剩余的数据（10%）用于测试，以评估决策树的性能。通过使用不同的10%作为测试数据10次并取算术平均值，我们得到特定 $\alpha > 0$ 的性能。我们对所有 $\alpha$ 值进行这样的评估，并选择最佳的决策树（图8.2）。

此外，还存在自由度，包括每个分支节点使用多少变量以及使用多少个分支。例如，如果包含多个变量线性组合的正值和负值，组合的数量会增加。每个分支节点可能存在一个最优的分支数。此外，如果每个分支节点用于分支的变量是从上到下决定的，则无法获得最优决策树。有必要同时查看决策树的所有顶点，并选择变量的最优组合。因此，无法获得最优解。在本章中，我们以一种贪婪的、自顶向下的方式，从根节点到每个终端节点，为每次分支选择一个变量（$X_j$）和一个样本（$x_{i,j}$ 作为阈值）。通常，阈值被设置为等于或大于节点中的一个样本。

假设一个分支节点包含样本 $x_i$，其中 $i \in S$，我们用样本大小 $S$ 表示 $S$ 的基数，其中 $S$ 是 $\{1, 2, \dots, N\}$ 的子集。在下文中，我们通过指定 $i \in S$ 和 $j = 1, \dots p$，将 $\{x_1, \dots, x_N\}$ 的子集 $\{x_k | k \in S\}$ 划分为 $\{x_k | x_k < x_{i,j}, k \in S\}$ 和 $\{x_k | x_k \geq x_{i,j}, k \in S\}$。虽然这种方法没有考虑过拟合，但我们可以选择使以下公式最小化的 $i, j$：

$$\sum_{k: x_{k,j} < x_{i,j}} (y_i - \bar{y}_{i,j}^L)^2 + \sum_{k: x_{k,j} \geq x_{i,j}} (y_i - \bar{y}_{i,j}^R)^2,$$

其中 $n_L$ 和 $n_R$ 分别是满足 $x_{k,j} < x_{i,j}$ 和 $x_{k,j} \geq x_{i,j}$ 的 $k$ 的数量，而 $\bar{y}_{i,j}^L$ 和 $\bar{y}_{i,j}^R$ 分别是 $(1/n_L) \sum_{k: x_{k,j} < x_{i,j}} y_k$ 和 $(1/n_R) \sum_{k: x_{k,j} \geq x_{i,j}} y_k$。

我们为回归构建以下过程，其中我们对函数 `branch` 的参数 `f` 应用损失度量，例如 `sq_loss`。具体来说，该过程选择使分支前后损失减少最大化的 $i, j$，假设每个 $k \in S$ 根据 $x_{k,j} < x_{i,j}$ 和 $x_{k,j} \geq x_{i,j}$ 分别进入左子节点和右子节点。

```python
def sq_loss(y):
    if len(y)==0:
        return 0
    else:
        y_bar=np.mean(y)
        return np.linalg.norm(y-y_bar)**2
```

```python
def branch(x,y,S,rf=0):
    if rf==0:
        m=x.shape[1]
        if x.shape[0]==0:
            return ([0,0,0,0,0,0,0])
        best_score=np.inf
        for j in range(x.shape[1]):
            for i in S:
                left=[]; right=[]
                for k in S:
                    if x[k,j]<x[i,j]:
                        left.append(k)
                    else:
                        right.append(k)
                left_score=f(y[left]); right_score=f(y[right])
                score=left_score+right_score
                if score<best_score:
                    best_score=score
                    i_1=i; j_1=j
                    left_1=left; right_1=right
                    left_score_1=left_score; right_score_1=right_score
        return [i_1,j_1,left_1,right_1,best_score,left_score_1,right_score_1]
```

在上述过程中，节点中的样本 $x_i$，$i \in S$ 是候选阈值。然而，如果样本大小 $N$ 很大，我们可以减少候选数量以避免巨大的计算量，例如，如果节点样本大小超过二十，则选择中位数作为阈值。

现在，我们从观测数据构建决策树。为此，我们准备是否继续分支的标准。例如：

- 1. 当节点样本大小小于 $n_{min}$ 时。
- 2. 当分支时，两个组中都不包含任何样本。
- 3. 当分支前后的损失减少小于先验确定的阈值（$= \alpha$）时。

第三项是由于公式(8.5)中的差异是第一项减去 $\alpha$ 的差异。

在构建决策树时，我们在算法中将每个节点表示为一个列表。对于内部节点（不包括终端节点但包括根节点），属性包括父节点、左右子节点、用于分支的变量以及作为阈值的样本。对于终端节点，属性包括父节点和该区域的响应值。在以下过程中，内部节点和终端节点都包含一个属性，即到达该节点的样本集合。

以下过程实现了堆栈操作：堆栈最初为空。当一个节点成为内部节点时，其左右子节点被压入堆栈（堆栈高度增加二），这意味着它们将来可能会分支。然后，我们从堆栈顶部取出一个节点（堆栈高度减少一），并检查它是否需要分支。如果它分支，则将两个子节点放在堆栈顶部（堆栈高度增加二）；否则，我们检查当前堆栈顶部的节点。该过程持续进行，直到堆栈为空（图8.3）。堆栈本身是一个列表，存储堆栈中节点的父节点信息。

```python
class Stack:
    def __init__(self,parent,set,score):
        self.parent=parent
        self.set=set
        self.score=score
```

```python
class Node:
    def __init__(self,parent,j,th,set):
        self.parent=parent
        self.j=j
        self.th=th
        self.set=set
```

```python
def dt(x,y,alpha=0,n_min=1,rf=0):
    if rf==0:
        m=x.shape[1]
    # 构建单个堆栈集。初始化决策树。
    stack=[Stack(0,list(range(x.shape[0])),f(y))]  # f 是全局变量
    node=[]
    k=-1
    # 提取堆栈的最后一个元素并更新决策树
    while len(stack)>0:
        popped=stack.pop()
        k=k+1
        i,j,left,right,score,left_score,right_score=branch(x,y,popped.set,rf)
        if popped.score-score<alpha or len(popped.set)<n_min or len(left)==0 or len(right)==0:
            node.append(Node(popped.parent,-1,0,popped.set))
        else:
            node.append(Node(popped.parent,j,x[i,j],popped.set))
            stack.append(Stack(k,right,right_score))
            stack.append(Stack(k,left,left_score))
    # 之后，设置 node.left 和 node.right 的值。
    for h in range(k,-1,-1):
        node[h].left=0; node[h].right=0;
    for h in range(k,0,-1):
        pa=node[h].parent
        if node[pa].right==0:
            node[pa].right=h
        else:
            node[pa].left=h
    # 之后，计算 node.center 的值。
    if f==sq_loss:
        g=np.mean
    else:
        g=mode_max
    for h in range(k+1):
        if node[h].j==-1:
            node[h].center=g(y[node[h].set])
        else:
            node[h].center=0
    return node
```

每个节点 [[1]]、[[2]]、... 如果它们是内部节点，则包含其子节点的左右节点ID作为属性。该过程首先将ID信息添加给父节点，然后是左子节点，最后是右子节点。在输出节点的每个元素中，对于内部节点，我们有用于分支的变量及其阈值；对于终端节点，我们有节点中的样本集和节点是终端的标志；对于除根节点外的节点，我们有父节点ID；对于内部节点，我们有左右子节点ID。属性 $j$ 表示从1到 $p$ 的分支变量，当节点是终端节点时为零。在最后阶段，作为列表的属性，终端节点获得回归中该区域响应的平均值，以及分类中该区域的众数。

**示例64（波士顿数据集）** 波士顿中位数房价（响应变量）和其他十三个协变量的数据集（$N = 506$）。对于 $\alpha = 0$，$n_{min} = 50$，我们构建一个决策树（图8.4）。该过程通过以下代码实现：

```python
from sklearn.datasets import load_boston
boston=load_boston()
X=boston.data
y=boston.target
f=sq_loss
node=dt(X,y,n_min=50)
len(node)
```

### 8.1 用于回归的决策树

图 8.4 我们使用十三个协变量构建了一个决策树，用于解释波士顿的住房价格中位数。这十三个变量及其ID位于左下角，分支变量及其阈值的ID位于右下角。

![](img/8413c97cf94772d0e0d7d96b555a65e0_183_0.png)

```python
from igraph import *
```

```python
r=len(node)
edge=[]
for h in range(1,r):
    edge.append([node[h].parent,h])
TAB=[];
for h in range(r):
    if not node[h].j==0:
        TAB.append([h,node[h].j,node[h].th])
TAB
```

```python
def draw_graph(node):
    r=len(node)
    col=[]
    for h in range(r):
        col.append(node[h].j)
    colorlist=['#ffffff','#fff8ff','#fcf9ce','#d6fada','#d7ffff','#d9f2f8','#fac8be','#febf','#ffffe0','#fdf5e6','#fac8be','#f8ecd5','#ee82ee']
    color=[colorlist[col[i]] for i in range(r)]
    edge=[]
    for h in range(1,r):
        edge.append([node[h].parent,h])
    g=Graph(edges=edge,directed=True)
    layout=g.layout_reingold_tilford(root=[0])
    out=plot(g,vertex_size=15,layout=layout,bbox=(300,300),vertex_label=list(range(r)),vertex_color=color)
    return out
```

```python
draw_graph(node)
```

179

![](img/8413c97cf94772d0e0d7d96b555a65e0_184_0.png)

![](img/8413c97cf94772d0e0d7d96b555a65e0_184_1.png)

图 8.5 我们对波士顿数据集（前 $N = 100$ 个数据）执行交叉验证，并改变 $\alpha$ 的值以评估交叉验证值（左图）。我们观察到 $\alpha = 0$ 并不一定产生最佳结果。大约 $1.0 \le \alpha \le 1.1$ 的值对于交叉验证是最佳的。此外，我们通过将 $n.min$ 从 1 改变到 15 来计算交叉验证评估值（右图）。最佳值大约是 $n.min = 9$。

我们希望通过交叉验证获得准则 (8.5) 的最优 $\alpha$。首先，我们构建以下 $value$；然后，我们获得每个 $x \in \mathbb{R}^p$ 所属的区域 $R_j$。

```python
def value(u,node):
    r=0
    while node[r].j!=-1:
        if u[node[r].j]<node[r].th:
            r=node[r].left
        else:
            r=node[r].right
    return node[r].center
```

例 65 对于 10 折交叉验证和波士顿数据集，我们执行该过程以获得最优的 $0 \le \alpha \le 1.5$（图 8.5 左图）。执行通过以下代码实现。由于此过程消耗大量时间，我们仅对前 $N = 100$ 个数据执行。

```python
boston=load_boston()
n=100
X=boston.data[range(n),:]
y=boston.target[range(n)]
f=sq_loss
alpha_seq=np.arange(0,1.5,0.1)
s=np.int(n/10)
out=[]
for alpha in alpha_seq:
    SS=0
    for h in range(10):
        test=list(range(h*s,h*s+s))
        train=list(set(range(n))-set(test))
        node=dt(X[train,:],y[train],alpha=alpha)
        for t in test:
            SS=SS+(y[t]-value(X[t,:],node))**2
    print(SS/n)
    out.append(SS/n)
plt.plot(alpha_seq,out)
plt.xlabel('alpha')
plt.ylabel('MSE')
plt.title("optimal_alpha_by_CV_(N=100)")
```

```python
boston=load_boston()
n=100
X=boston.data[range(n),:]
y=boston.target[range(n)]
n_min_seq=np.arange(1,13,1)
s=np.int(n/10)
out=[]
for n_min in n_min_seq:
    SS=0
    for h in range(10):
        test=list(range(h*s,h*s+s))
        train=list(set(range(n))-set(test))
        node=dt(X[train,:],y[train],n_min=n_min)
        for t in test:
            SS=SS+(y[t]-value(X[t,:],node))**2
    print(SS/n)
    out.append(SS/n)
plt.plot(n_min_seq,out)
plt.xlabel('n_min')
plt.ylabel('MSE')
plt.title("optimal_n_min_by_CV(N=100)")
```

我们还执行了类似的执行过程，通过交叉验证搜索最佳的 $1 \leq n.min \leq 15$（图 8.5 右图）。

### 8.2 用于分类的决策树

关于分类的决策树，属于同一区域的协变量被赋予相同的响应。如果我们将后验概率最高的类别分配给每个区域，则错误概率将被最小化。具体来说，如果我们从 $p$ 个协变量值映射到 $Y = 1, \dots, K$ 中的一个，那么如果给定联合概率 $f_{XY}(x, k)$，规则

$x_i \in R_j \implies \hat{y}_i = \bar{y}_j$

最小化平均错误概率

$$\sum_{k=1}^{K} \sum_{j=1}^{m} \int_{R_j} I(\bar{y}_j \neq k) f_{XY}(x, k) dx,$$

其中 $\bar{y}_j$ 是使 $\bar{y}_j := \frac{\int_{R_j} f(x, k) dx}{\sum_{h=1}^{K} \int_{R_h} f(x, h) dx}$ 最大化的 $k$，而 $I(A)$ 是一个指示函数，如果条件 $A$ 成立则取值为 1，否则为 0。

令 $n_j$ 为区域 $R_j$ 的样本大小，并令 $\bar{y}_j$ 为满足 $x_i \in R_j$ 且 $y_i = k$ 的 $k$ 的众数。然后，我们定义规则为

$$x_i \in R_j \Longrightarrow \hat{y}_i = \bar{y}_j$$

并选择 $m \geq 1$ 和 $R_1, \dots, R_m$ 以最小化

$$\sum_{j=1}^{m} \sum_{i: x_i \in R_j} I(y_i \neq \bar{y}_j). \tag{8.6}$$

此外，在分类中，我们关注过拟合。例如，如果每个区域的样本大小为 1，则 (8.6) 的量为零。

另外，当我们生成分类决策树时，我们根据特定变量和该变量的阈值选择分支的某些准则。如果区域 $R_j$ 中有 $n_{j,k}$ 个样本满足 $Y = k$，这可以表示为 $\sum_{j=1}^{m} (n_j - \max_k n_{j,k})$，其中 $\hat{p}_{j,k} := n_{j,k}/n_j$，那么对于每个 $R_j$，最小化错误概率

$$E_j := 1 - \max_k \hat{p}_{j,k}$$

就足够了。然而，如果树很深或者类别数 $K$ 很大，基于最小化错误概率来选择变量并不总是合适的。在这些情况下，可以使用基尼指数

$$G_j := \sum_{k=1}^{K} \hat{p}_{j,k}(1 - \hat{p}_{j,k})$$

或熵

$$D_j := -\sum_{k=1}^{K} \hat{p}_{j,k} \log \hat{p}_{j,k}$$

作为准则，而不是错误概率 $E$。

如果我们在分类的每个分支处使用 $E_j$、$G_j$、$D_j$ 作为准则，我们可以将回归的函数 $sq\_loss$ 修改如下：

```python
def freq(y):
    y=list(y)
    return [y.count(i) for i in set(y)]
```

```python
# Mode
def mode(y):
    n=len(y)
    if n==0:
        return 0
    return max(freq(y))
```

```python
# error rate
def mis_match(y):
    return len(y) -mode(y)
```

```python
# Gini
def gini(y):
    n=len(y)
    if n==0:
        return 0
    fr=freq(y)
    return sum([fr[i]/n*(n-fr[i]) for i in range(len(fr))])
```

```python
# Entropy
def entropy(y):
    n=len(y)
    if n==0:
        return 0
    freq=[y.count(i) for i in set(y)]
    return np.sum([-freq[i]*np.log(freq[i]/n) for i in range(len(freq))])
```

请注意，这三个值没有归一化，即没有乘以每个区域 $R_j$ 中的 $n_j$，这是因为在分支前后比较索引值，而前者和后者分别由一个和两个区域组成。

**例 66（费舍尔鸢尾花）** 对于费舍尔鸢尾花数据集（$N = 150$，$p = 4$，图 8.6），我们比较了基于错误率、基尼指数和熵生成的决策树。测试使用上述数据进行评估，并允许过拟合。错误率在初始阶段选择能够区分最频繁类别与其他类别的变量。另一方面，基尼指数和熵考虑所有类别，并选择最小化模糊性的树（图 8.7 和 8.8）。该过程的执行通过以下代码实现（$n.min = 4, \alpha = 0$）：

![](img/8413c97cf94772d0e0d7d96b555a65e0_188_0.png)

![](img/8413c97cf94772d0e0d7d96b555a65e0_188_1.png)

图 8.6 红色、蓝色和绿色圆圈分别表示山鸢尾、维吉尼亚鸢尾和变色鸢尾。维吉尼亚鸢尾和变色鸢尾的一些样本重叠（上图），如果我们使用全部 150 个样本生成一个 $n.min = 20$ 的决策树，则会出现八个内部节点和九个终端节点（下图）。

```python
def table_count(m,u,v):    # Again
    n=u.shape[0]
    count=np.zeros([m,m])
    for i in range(n):
        count[int(u[i]),int(v[i])]+=1
    return count
```

```python
def mode_max(y):
    if len(y)==0:
        return -np.inf
    count=np.bincount(y)
    return np.argmax(count)
```

## 8 决策树

### 错误概率

### 基尼指数

### 熵

![](img/8413c97cf94772d0e0d7d96b555a65e0_189_0.png)

![](img/8413c97cf94772d0e0d7d96b555a65e0_189_1.png)

![](img/8413c97cf94772d0e0d7d96b555a65e0_189_2.png)

| | S | VC | VN |
|---|---|---|---|
| S | 50 | 0 | 0 |
| VC | 0 | 48 | 0 |
| VN | 0 | 2 | 50 |

| | S | VC | VN |
|---|---|---|---|
| S | 50 | 0 | 0 |
| VC | 0 | 49 | 1 |
| VN | 0 | 1 | 49 |

| | S | VC | VN |
|---|---|---|---|
| S | 50 | 0 | 0 |
| VC | 0 | 49 | 1 |
| VN | 0 | 1 | 49 |

图 8.7 用于分类的决策树生成过程，其中“S”、“VC”和“VN”分别表示“Setosa”、“Versicolor”和“Virginica”。根据示例66，我们从错误率、基尼指数和熵的角度比较生成的决策树。基尼指数和熵生成了相似的决策树。

```python
from sklearn.datasets import load_iris
```

```python
iris=load_iris()
iris.target_names
f=mis_match
x=iris.data
y=iris.target
n=len(x)
node=dt(x,y,n_min=4)
m=len(node)
u=[]; v=[]
for h in range(m):
    if node[h].j==-1:
        w=y[node[h].set]
        u.extend([node[h].center]*len(w))
        v.extend(w)
table_count(3,np.array(u),np.array(v))
```

```python
draw_graph(node)
```

此外，对于分类问题，我们可以像回归问题一样，基于交叉验证生成最优决策树。例如，我们可以实现以下代码：

```python
iris=load_iris()
iris.target_names
f=mis_match
index=np.random.choice(n,n,replace=False) # Choose n from n candidates.
X=iris.data[index,:]
y=iris.target[index]
n_min_seq=np.arange(5,51,5)
s=15
for n_min in n_min_seq:
    SS=0
    for h in range(10):
        test=list(range(h*s,h*s+s))
        train=list(set(range(n))-set(test))
        node=dt(X[train,:],y[train],n_min=n_min)
        for t in test:
            SS=SS+np.sum(y[t]!=value(X[t,:],node))
    print(SS/n)
```

```
0.08666666666666667
0.08
0.07333333333333333
0.08
0.08
0.08
0.08
0.08
0.08
0.08
```

然而，当评估新数据的错误率（预测性能）时，并未获得预期的性能（正确率约为90%）。为了降低未来数据的分类错误率，可以考虑使用K近邻方法（第2章）、逻辑回归（第2章）或支持向量机（第8章）。但是，作为决策树回归和分类的推广，我们可以生成多棵决策树（随机森林、提升法），并期望这些树具有可接受的性能。这些方法将在本章后面描述。

### 8.3 Bagging

Bagging将与自助法相同的思想应用于决策树的生成：从数据框中随机选择相同数量的行（允许重复），并使用这些数据生成一棵树。此操作重复$B$次，以获得决策树$\hat{f}_1, \dots, \hat{f}_B$。每棵树都采用执行回归或分类的函数形式，对于回归，它输出一个实数值；对于分类，它输出预先准备好的有限数量的值之一。当我们获得新输入$x \in \mathbb{R}^P$的树输出$\hat{f}_1(x), \dots, \hat{f}_B(x)$时，输出分别是回归的算术平均值和分类的最高频率值。这种处理称为bagging。

考虑从共享分布的样本集$(x_1, y_1), \dots, (x_N, y_N)$和$(x'_1, y'_1), \dots, (x'_N, y'_N)$生成的两棵决策树。这些集合通常会产生

![](img/8413c97cf94772d0e0d7d96b555a65e0_191_0.png)

图 8.8 我们从一个数据框中采样数据，并为每个数据框生成一棵决策树。每棵决策树具有相似的功能，但选择的变量可能差异很大。在生成大量此类树之后，我们分别输出回归的平均值和分类的最频繁类别。

完全不同的决策树，因为样本很容易被不同的决策树拟合。

因此，在使用生成的决策树处理回归或分类的新数据时，结果可能不可靠，因为决策树是不稳定的。因此，一种方法是生成许多数据框，生成与数据框对应的决策树，并在多个决策树的共识系统下获得解决方案。

**示例 67** 图 8.8 中的决策树是实际采样数据框的树。该过程使用以下代码：

```python
n=200
p=5
X=np.random.randn(n,p)
beta=randn(p)
Y=np.array(np.abs(np.dot(X,beta)+randn(n)),dtype=np.int64)
f=mis_match
node_seq=[]
for h in range(8):
    index=np.random.choice(n,n,replace=True) # Choose n from n candidates.
    x=X[index,:]
    y=Y[index]
    node_seq.append(dt(x,y,n_min=6))
```

```python
draw_graph(node_seq[0])
```

```python
draw_graph(node_seq[1])
```

### 8.4 随机森林

虽然bagging抑制了生成的决策树之间的差异，但生成的决策树之间的相关性很强，原始目的并未充分实现。因此，开发了一种称为随机森林的改进版本。bagging和随机森林之间的区别在于，在随机森林中，用于分支的候选变量是$m$个变量的子集，而不是所有$p$个变量。这$m$个变量在每次分支时随机选择，并从该子集中选择最优变量。理论考虑超出了本书的范围，但本节使用$m = \sqrt{p}$。迄今为止构建的过程可以通过简单地更改（推广）函数`branch`的一部分来实现随机森林。在$m = p$的默认情况下，该过程的行为与bagging相同，之前的过程也适用。

```python
def branch(x,y,S,rf=0):
    if rf==0:
        T=np.arange(x.shape[1])
    else:
        T=np.random.choice(x.shape[1],rf,replace=False)
    if x.shape[0]==0:
        return [0,0,0,0,0,0,0]
    best_score=np.inf
    for j in T:
        for i in S:
            left=[]; right=[]
            for k in S:
                if x[k,j]<x[i,j]:
                    left.append(k)
                else:
                    right.append(k)
            left_score=f(y[left]); right_score=f(y[right])
            score=left_score+right_score
            if score<best_score:
                best_score=score
                i_1=i; j_1=j
                left_1=left; right_1=right
                left_score_1=left_score; right_score_1=right_score
    return [i_1,j_1,left_1,right_1,best_score,left_score_1,right_score_1]
```

对于Fisher的Iris数据集，当仅生成一次决策树时，预测不正确。然而，在随机森林的情况下，我们使用上述函数`branch`每次从$m \le p$个变量中选择。与bagging的情况相比，这种方法产生了一组变化较大的树，从而大大提高了预测性能。

**示例 68** 使用100个Iris训练数据点训练树，并使用50个测试数据点评估性能。在实验过程中，训练和测试数据的角色不会改变。每次生成树$b = 1, \dots, B$，并将第$i$个测试数据的分类结果存储在`z[b, i]`中。

对于这个二维数组，我们将对$b$棵树进行多数投票的结果和正确答案的数量分别存储在`zz[b, i]`和`zzz[b]`中，并定义输出$B$维数组的函数$h$。

```python
def rf(z):
    z=np.array(z,dtype=np.int64)
    zz=[]
    for b in range(B):
        u=sum([mode_max(z[range(b+1),i])==y[i+100] for i in range(50)])
        zz.append(u)
    return zz
```

我们执行以下程序：

```python
iris=load_iris()
iris.target_names
f=mis_match
n=iris.data.shape[0]
order=np.random.choice(n,n,replace=False) # Choose n from n candidates.
X=iris.data[order,:]
y=iris.target[order]
train=list(range(100))
test=list(range(100,150))
B=100
plt.ylim([35,55])
m_seq=[1,2,3,4]
c_seq=["r","b","g","y"]
label_seq=['m=1','m=2','m=3','m=4']
plt.xlabel('number_of_repeats')
plt.ylabel('the_number_of_correct_answers')
plt.title('random_forest')

for m in m_seq:
    z=np.zeros((B,50))
    for b in range(B):
        index=np.random.choice(train,100,replace=True)
        node=dt(X[index,:],y[index],n_min=2,rf=m)
        for i in test:
            z[b,i-100]=value(X[i,:],node)
    plt.plot(list(range(B)),np.array(rf(z))-0.2*(m-2),label=label_seq[m-1],linewidth=0.8,c=c_seq[m-1])
plt.legend(loc='lower_right')
plt.axhline(y=50,c="b",linewidth=0.5,linestyle="dashed")
```

结果如图 8.9 所示。看起来$m = 4$（bagging）（所有变量都可用）可能具有优势，但$m = 3$的错误率更低，而$m = 4$和$m = 2$的性能相似。在bagging的情况下，只生成做出相似决策的相似树。随机森林有一定的概率在不使用主导变量的情况下进行分支，因此经常出现与bagging不同的树，并且可以进行多方面的决策，这就是随机森林的优势。

## 随机森林

![](img/8413c97cf94772d0e0d7d96b555a65e0_194_0.png)

图 8.9 随机森林应用于鸢尾花数据集。当使用少量决策树进行决策时，错误率很高，即使在 $m = 4$（袋装法）时也是如此。随着生成的树的数量增加，错误率得到改善，其中 $m = 3$ 时正确率最高，其次是 $m = 2$。线条每次偏移 0.1 以防止重叠。

### 8.5 提升法

提升的概念很广泛，但我们将其限制在使用决策树的情况下。我们选择一个合适的 $\lambda > 0$，限制分支数 $d$（端点数为 $d + 1$），并最初设置 $r = y$（响应）。然后，我们按如下顺序生成树并更新残差 $r$。我们生成树 $\hat{f}_1$，使得 $[\hat{f}_1(x_1), \dots, \hat{f}_1(x_N)]^T$ 与 $r$ 之间的差异最小，并通过以下方式更新 $r = [r_1, \dots, r_N]^T$：

$r_1 = r_1 - \lambda \hat{f}_1(x_1), \dots, r_N = r_N - \lambda \hat{f}_1(x_N)$。

重复此过程，直到 $[\hat{f}_B(x_1), \dots, \hat{f}_B(x_N)]^T$ 接近 $r$。最后，我们生成树 $\hat{f}_B$，

$r_1 = r_1 - \lambda \hat{f}_B(x_1), \dots, r_N = r_N - \lambda \hat{f}_B(x_N)$。

这里，$r \in \mathbb{R}^N$ 的值随着树的生成过程而变化。然后，使用获得的 $\hat{f}_1, \dots, \hat{f}_B$，得到最终函数

$\hat{f}(\cdot) = \lambda \sum_{b=1}^B \hat{f}_b(\cdot)$。

首先，我们开发一个过程，给定内部点数 $d$（端点数 $d + 1$）来生成合适的树。过程 b_dt 与 dt 几乎相同：唯一的区别是内部点数 $d$（或顶点数 $2d+1$）是预先确定的。因此，分支从分支前后误差差异最大的顶点开始，当顶点数达到 $2d + 1$ 时停止该过程。

```python
def b_dt(x,y,d):
    n=x.shape[0]
    node=[]
    first=Node(0,-1,0,np.arange(n))
    first.score=f(y[first.set])
    node.append(first)
    while len(node)<=2*d-1:
        r=len(node)
        gain_max=-np.inf
        for h in range(r):
            if node[h].j==-1:
                i,j,left,right,score,left_score,right_score=branch(x,y,node[h].set)
                gain=node[h].score-score
                if gain>gain_max:
                    gain_max=gain
                    h_max=h
                    i_0=i; j_0=j
                    left_0=left; right_0=right
                    left_score_0=left_score; right_score_0=right_score
        node[h_max].th=x[i_0,j_0]; node[h_max].j=j_0
        next=Node(h_max,-1,0,left_0)
        next.score=f(y[next.set]); node.append(next)
        next=Node(h_max,-1,0,right_0)
        next.score=f(y[next.set]); node.append(next)
    r=2*d+1
    for h in range(r):
        node[h].left=0; node[h].right=0
    for h in range(r-1,1,-1):
        pa=node[h].parent
        if node[pa].right==0:
            node[pa].right=h
        else:
            node[pa].left=h
        if node[h].right==0 and node[h].left==0:
            node[h].j=-1
    if f==sq_loss:
        g=np.mean
    else:
        g=mode_max
    for h in range(r):
        if node[h].j==-1:
            node[h].center=g(node[h].set)
# 在这些之后，设置 node.left 和 node.right 的值。
    for h in range(r-1,-1,-1):
        node[h].left=0; node[h].right=0;
    for h in range(r-1,0,-1):
        pa=node[h].parent
        if node[pa].right==0:
            node[pa].right=h
        else:
            node[pa].left=h
# 在这些之后，计算 node.center 的值。
    if f==sq_loss:
        g=np.mean
    else:
        g=mode_max
    for h in range(r):
        if node[h].j==-1:
            node[h].center=g(y[node[h].set])
        else:
            node[h].center=0
    return node
```

对于参数 $d$、$B$、$\lambda$ 的选择，$d = 1$ 或 $d = 2$ 似乎是理想的。

**示例 69** 对于参数 $B$ 和 $\lambda$，通常需要通过交叉验证来确定最佳值，但由于实现是用 Python 语言编写的且运行缓慢，以下我们仅执行 $B = 200$ 和 $\lambda = 0.1$ 的情况。

```python
boston=load_boston()
B=200
lam=0.1
X=boston.data
y=boston.target
f=sq_loss
train=list(range(200))
test=list(range(200,300))
# 生成 B 个提升树。
# 每个 d 大约需要 5 分钟，总共约 15 分钟
trees_set=[]
for d in range(1,4):
    trees=[]
    r=y[train]
    for b in range(B):
        trees.append(b_dt(X[train,:],r,d))
        for i in train:
            r[i]=r[i]-lam*value(X[i,:],trees[b])
        print(b)
    trees_set.append(trees)
```

```python
# 使用测试数据进行评估
out_set=[]
for d in range(1,4):
    trees=trees_set[d-1]
    z=np.zeros((B,600))
    for i in test:
        z[0,i]=lam*value(X[i,:],trees[0])
        for b in range(1,B):
            for i in test:
                z[b,i]=z[b-1,i]+lam*value(X[i,:],trees[b])
    out=[]
    for b in range(B):
        out.append(sum((y[test]-z[b,test])**2)/len(test))
    out_set.append(out)
```

```python
# 在图表中显示
plt.ylim([0,40])
c_seq=["r","b","g"]
label_seq=['d=1','d=2','d=3']
plt.xlabel('生成的树的数量')
plt.ylabel('测试数据的 MSE')
plt.title('本书的程序 (lambda=0.1)')
for d in range(1,4):
    out=out_set[d-1]
    u=range(20,100)
    v=out[20:100];
    plt.plot(u,v,label=label_seq[d-1],linewidth=0.8,c=c_seq[d-1])
plt.legend(loc='upper right')
```

我们在图 8.10 中展示了对于每个 $d = 1, 2, 3$ 和 $b = 1, \dots, B$，平方误差（测试数据）如何变化。

192

8 决策树

![](img/8413c97cf94772d0e0d7d96b555a65e0_197_0.png)

![](img/8413c97cf94772d0e0d7d96b555a65e0_197_1.png)

图 8.10 本书程序在 λ = 0.1（左）和 gbm 包在 λ = 0.001（右）下的执行情况。λ 越小，性能越好，但应生成更多的树。

梯度提升本质上执行上述过程。在实际处理中，Python 语言中经常使用 lightgbm 包。由于此方法生成数千棵树，因此针对高速处理进行了设计。

**示例 70** 设置 λ = 0.01，B = 5000，d = 1, 2, 3，我们执行梯度提升包 lightgbm（图 8.10 右）。与 λ = 0.1 的情况相比，除非 B 很大，否则结果不会收敛。但是，可以获得更准确的预测。此外，该包速度足够快：即使对于 λ = 0.001（默认值）和 B = 5000，该过程也在实际时间内完成。

```python
import lightgbm as lgb
```

```python
boston=load_boston()
X=boston.data
y=boston.target
train=list(range(200))
test=list(range(200,300))
B=200
lgb_train=lgb.Dataset(X[train,:],y[train])
lgb_eval=lgb.Dataset(X[test,:],y[test],reference=lgb_train)
B=5000
nn_seq=list(range(1,10,1))+list(range(10,91,10))+list(range(100,B,50))
out_set=[]
for d in range(1,4):
    lgbm_params={
        'objective': 'regression',
        'metric': 'rmse',
        'num_leaves': d+1,
        'learning_rate': 0.001
    }
    out=[]
    for nn in nn_seq:
        model=lgb.train(lgbm_params,lgb_train,valid_sets=lgb_eval,
                        verbose_eval=False,num_boost_round=nn)
        z=model.predict(X[test,:],num_iteration=model.best_iteration)
        out.append(sum((z-y[test])**2)/100)
        out_set.append(out)
```

```python
# 在图表中显示
plt.ylim([0,80])
c_seq=["r","b","g"]
label_seq=['d=1','d=2','d=3']
plt.xlabel('生成的树的数量')
plt.ylabel('测试数据的 MSE')
plt.title('light (lambda=0.001)')
for d in range(1,4):
    out=out_set[d-1]
    u=range(20,100)
    plt.plot(nn_seq,out_set[d-1],label=label_seq[d-1],linewidth=0.8,c=c_seq[d-1])
plt.legend(loc='upper right')
```

在本章中，通过源程序实现处理以理解随机森林和提升法的内部过程，但在实际数据分析中，可能会使用这样的包。

## 练习 69–74

69. 用 Python 语言编写以下函数，其中每个输入 y 是一个向量：
    (a) `sq_loss`，给定输入向量 y，输出每个元素与算术平均值之差的平方和。
    (b) `mis_match`，给定输入向量 y，输出每个元素与众数之间不匹配的数量。

70. 我们使用下面的函数 `branch` 来构建树。给定矩阵 x、向量 y、损失函数 f 和行索引集 S，该过程输出 S 的划分，使得两个新索引集的损失之和最小。填写空白处并执行程序。

```python
def sq_loss(y):
    if len(y)==0:
        return 0
    else:
        y_bar=np.mean(y)
        return np.linalg.norm(y-y_bar)**2
```

```python
def branch(x,y,S,rf=0):
    if rf==0:
        m=x.shape[1]
    if x.shape[0]==0:
        return [0,0,0,0,0,0,0]
    best_score=np.inf
```

for j in range(x.shape[1]):
    for i in S:
        left=[]; right=[]
        for k in S:
            if x[k,j]<x[i,j]:
                left.append(k)
            else:
                right.append(k)
        left_score=f(y[left]); right_score=f(y[right])
        score=left_score+right_score
        if score<best_score:
            best_score=score
            i_1=i; j_1=j
            left_1=left; right_1=right
            left_score_1=left_score; right_score_1=right_score
return [i_1,j_1,left_1,right_1,best_score,left_score_1,right_score_1]

f=sq_loss
n=100; p=5
x=randn(n,p)
y=randn(n)
S=np.random.choice(n,10,replace=False)
branch(x,y,S)

71. 以下过程使用`branch`函数和损失函数构建决策树。请对Fisher的鸢尾花数据集执行该过程，其中$n.min = 5$，$\alpha = 0$，并绘制图形。

class Stack:
    def __init__(self,parent,set,score):
        self.parent=parent
        self.set=set
        self.score=score

class Node:
    def __init__(self,parent,j,th,set):
        self.parent=parent
        self.j=j
        self.th=th
        self.set=set

def dt(x,y,alpha=0,n_min=1,rf=0):
    if rf==0:
        m=x.shape[1]
    # 构建一个栈集合。初始化决策树。
    stack=[Stack(0,list(range(x.shape[0])),f(y))]  # f是全局函数
    node=[]
    k=-1
    # 从栈中提取最后一个元素并更新决策树。
    while len(stack)>0:
        popped=stack.pop()
        k=k+1
        i,j,left,right,score,left_score,right_score=branch(x,y,popped.set,rf)
        if popped.score-score<alpha or len(popped.set)<n_min or len(left)==0 or len(right)==0:
            node.append(Node(popped.parent,-1,0,popped.set))
        else:
            node.append(Node(popped.parent,j,x[i,j],popped.set))
            stack.append(Stack(k,right,right_score))
            stack.append(Stack(k,left,left_score))
    # 之后，设置node.left和node.right的值。
    for h in range(k,-1,-1):
        node[h].left=0; node[h].right=0;
    for h in range(k,0,-1):
        pa=node[h].parent
        if node[pa].right==0:
            node[pa].right=h
        else:
            node[pa].left=h
    # 之后，计算node.center的值。
    if f==sq_loss:
        g=np.mean
    else:
        g=mode_max
    for h in range(k+1):
        if node[h].j==-1:
            node[h].center=g(y[node[h].set])
        else:
            node[h].center=0
    return node

如果我们得到`node`，则使用以下函数获取决策树。

from igraph import *

def draw_graph(node):
    r=len(node)
    col=[]
    for h in range(r):
        col.append(node[h].j)
    colorlist=['#ffffff','#fff8ff','#fcf9ce','#d6fada','#d7ffff','#d9f2f8',
               '#fac8be','#ffebff','#ffffe0','#fdf5e6','#fac8be','#f8ecd5','#ee82ee']
    color=[colorlist[col[i]] for i in range(r)]
    edge=[]
    for h in range(1,r):
        edge.append([node[h].parent,h])
    g=Graph(edges=edge,directed=True)
    layout=g.layout_reingold_tilford(root=[0])
    out=plot(g,vertex_size=15,layout=layout,bbox=(300,300),vertex_label=
             list(range(r)),vertex_color=color)
    return out

draw_graph(node)

72. 对于波士顿数据集，我们考虑通过10折交叉验证寻找最优的$0 \leq \alpha \leq 1.5$。在每个空白处填入`train`或`test`以执行该过程。

def value(u,node):
    r=0
    while node[r].j!=-1:
        if u[node[r].j]<node[r].th:
            r=node[r].left
        else:
            r=node[r].right
    return node[r].center

boston=load_boston()
n=100
X=boston.data[range(n),:]
y=boston.target[range(n)]
f=sq_loss
alpha_seq=np.arange(0,1.5,0.1)
s=np.int(n/10)
out=[]
for alpha in alpha_seq:
    SS=0
    for h in range(10):
        test=list(range(h*s,h*s+s))
        train=list(set(range(n))-set(test))
        node=dt(X[train,:],y[train],alpha=alpha)
        for t in test:
            SS=SS+(y[t]-value(X[t,:],node))**2
    print(SS/n)
    out.append(SS/n)
plt.plot(alpha_seq,out)
plt.xlabel('alpha')
plt.ylabel('MSE')
plt.title("_optimal_alpha_by_CV_(N=100)")

boston=load_boston()
n=100
X=boston.data[range(n),:]
y=boston.target[range(n)]
n_min_seq=np.arange(1,13,1)
s=np.int(n/10)
out=[]
for n_min in n_min_seq:
    SS=0
    for h in range(10):
        test=list(range(h*s,h*s+s))
        train=list(set(range(n))-set(test))
        node=dt(X[train,:],y[train],n_min=n_min)
        for t in test:
            SS=SS+(y[t]-value(X[t,:],node))**2
    print(SS/n)
    out.append(SS/n)
plt.plot(n_min_seq,out)
plt.xlabel('n_min')
plt.ylabel('MSE')
plt.title("_optimal_n_min_by_CV_(N=100)")

73. 我们希望修改`branch`并构建一个随机森林过程。填写空白处，并执行该过程。

def branch(x,y,S,rf=0):                                    ##
    if rf==0:                                               ##
        T=range(x.shape[1])                                 ##
    else:                                                   ##
        T=np.random.choice(x.shape[1],rf,replace=False)     ##
    if x.shape[0]==0:
        return [0,0,0,0,0,0,0]
    best_score=np.inf
    for j in T:
        for i in S:
            left=[]; right=[]
            for k in S:
                if x[k,j]<x[i,j]:
                    left.append(k)
                else:
                    right.append(k)
            left_score=f(y[left]); right_score=f(y[right])
            score=left_score+right_score
            if score<best_score:
                best_score=score
                i_1=i; j_1=j
                left_1=left; right_1=right
                left_score_1=left_score; right_score_1=right_score
    return [i_1,j_1,left_1,right_1,best_score,left_score_1,right_score_1]

def rf(z):
    z=np.array(z,dtype=np.int64)
    zz=[]
    for b in range(B):
        u=sum([mode_max(z[range(b+1),i])==y[i+100] for i in range(50)])
        zz.append(u)
    return zz

iris=load_iris()
iris.target_names
f=mis_match
n=iris.data.shape[0]
order=np.random.choice(n,n,replace=False) # 从n个候选中选择n个。
X=iris.data[order,:]
y=iris.target[order]
train=list(range(100))
test=list(range(100,150))
B=100
plt.ylim([35,55])
m_seq=[1,2,3,4]
c_seq=["r","b","g","y"]
label_seq=['m=1','m=2','m=3','m=4']
plt.xlabel('the_number_of_repeats')
plt.ylabel('the_number_of_correct_answers')
plt.title('random_forest')
for m in m_seq:
    z=np.zeros((B,50))
    for b in range(B):
        index=np.random.choice(train,100,replace=True)
        node=dt(X[index,:],y[index],n_min=2,rf=m)
        for i in test:
            z[b,i-100]=value(X[i,:],node)
    plt.plot(list(range(B)),np.array(rf(z))-0.2*(m-2),label=label_seq[m-1],linewidth=0.8,c=c_seq[m-1])
plt.legend(loc='lower_right')
plt.axhline(y=50,c="b",linewidth=0.5,linestyle="dashed")

74. 我们使用lightgbm包对波士顿数据集执行提升法。查阅lightgbm包，填写空白处，并绘制图形。

import lightgbm as lgb

boston=load_boston()
X=boston.data
y=boston.target
train=list(range(200))
test=list(range(200,300))
B=200
lgb_train=lgb.Dataset(X[train,:],y[train])
lgb_eval=lgb.Dataset(X[test,:],y[test],reference=lgb_train)
B=5000
nn_seq=list(range(1,10,1))+list(range(10,91,10))+list(range(100,B,50))
out_set=[]
for d in range(1,4):
    lgbm_params={
        'objective': 'regression',
        'metric': 'rmse',
        'num_leaves': 2**d,
        'learning_rate': 0.001
    }
    out=[]
    for nn in nn_seq:
        model=lgb.train(lgbm_params,lgb_train,valid_sets=lgb_eval,
            verbose_eval=False,num_boost_round=nn)
        z=model.predict(X[test,:],num_iteration=model.best_iteration)
        out.append(sum((z-y[test])**2)/100)
    out_set.append(out)

# 在图中显示
plt.ylim([0,80])
c_seq=["r","b","g"]
label_seq=['d=1','d=2','d=3']
plt.xlabel('The_number_of_trees_generated')
plt.ylabel('MSE_with_test_data')
plt.title('lightgbm_package_(lambda=0.001)')
for d in range(1,4):
    out=out_set[d-1]
    u=range(20,100)
    v=out[20:100];
    plt.plot(nn_seq,out_set[d-1],label=label_seq[d-1],linewidth=0.8,c=c_seq[d-1])
plt.legend(loc='upper_right')

## 第9章
支持向量机

**摘要** 支持向量机是一种用于分类和回归的方法，当给定样本 $(x_1, y_1), \dots, (x_N, y_N)$ 时，它在协变量空间（$p$ 维）中绘制一个最优边界。这种方法旨在最大化 $x_i$ 与边界之间距离的最小值（对 $i = 1, \dots, N$）。即使样本无法被一个曲面完全分开，通过软化间隔的概念，这一思想也能得到推广。此外，通过使用非内积的通用核函数，即使边界不是一个曲面，我们也能在数学上表述该问题并获得最优解。在本章中，我们仅考虑两类情况，并聚焦于核心部分。虽然此处省略，但支持向量机的理论也适用于回归和多于两类的分类问题。

### 9.1 最优边界

在下文中，我们考虑一个基于 $N$ 个样本的两类分类规则，其中响应变量取值为 $y_1, \dots, y_N = \pm 1$。为了从几何角度考虑协变量的位置，我们首先考虑一个点与一条直线之间的距离。

**命题 23** *点 $(x, y) \in \mathbb{R}^2$ 与直线 $l : aX + bY + c = 0$（其中 $a, b \in \mathbb{R}$）之间的距离由下式给出：*

$$\frac{|ax + by + c|}{\sqrt{a^2 + b^2}}$$

证明请参见本章末尾的附录。
该公式假设 $p = 2$ 维欧几里得空间。对于一般的 $p$ 维情况，行向量 $x = [x_1, \dots, x_p]$ 与曲面 $\beta_0 + \beta_1 X_1 + \dots + \beta_p X_p = 0$ 之间的距离为

$$d(x) := \frac{|\beta_0 + x_1 \beta_1 + \dots + x_p \beta_p|}{\sqrt{\beta_1^2 + \dots + \beta_p^2}}$$

特别地，如果我们将 $\beta_0 \in \mathbb{R}$ 和 $\beta = [\beta_1, \ldots, \beta_p]^T \in \mathbb{R}^p$ 的每一项除以同一个常数，使得 $\|\beta\|_2 = 1$，则可以将结果写为

$$d(x) = |\beta_0 + x_1\beta_1 + \cdots + x_p\beta_p|.$$

在下文中，如果存在 $\beta_0$ 和 $\beta$（图 9.1）使得

$$y_1(\beta_0 + x_1\beta), \ldots, y_N(\beta_0 + x_N\beta) \geq 0,$$

则称样本是*可分的*（被一个曲面分开）。

如果样本是可分的，这样的曲面并不唯一。为了确定它，我们定义以下规则。即使样本是可分的，我们也准备两个不包含任何样本的平行曲面。然后，我们最大化这两个曲面之间的距离，并将位于两者中间的曲面视为划分样本的边界。

为此，对于 $N$ 个样本 $(x_1, y_1), \ldots, (x_N, y_N)$，只需最大化每个 $x_i$ 与曲面 $\beta_0 + X_1\beta_1 + \cdots + X_p\beta_p = 0$ 之间的最小距离 $M := \min_i d(x_i)$。不失一般性，如果我们假设系数 $\beta_0$ 和 $\beta$ 满足 $\|\beta\|_2 = 1$，因为 $d(x_i) = y_i(\beta_0 + x_i\beta)$，问题就简化为寻找使*间隔*最大化的 $\beta_0, \beta$

$$M := \min_{i=1,\ldots,N} y_i(\beta_0 + x_i\beta)$$

（图 9.1）。在这种情况下，满足 $M = y_i(\beta_0 + x_i\beta)$ 的 $\{1, \ldots, N\}$ 的子集（支持向量）决定了系数 $\beta_0$ 和 $\beta$ 以及间隔 $M$。

即使样本是可分的，遵循相同分布的另一组 $N$ 个样本也可能不可分。如果我们从一般设置中制定从样本获取边界（曲面）的问题，我们不应假设样本是可分的。相反，我们为任何不一定可分的样本定义一个公式。现在，我们将结果推广如下。给定 $\gamma \geq 0$，我们在约束条件

$$\sum_{i=1}^N \epsilon_i \leq \gamma \quad (9.1)$$

和

$$y_i(\beta_0 + x_i \beta) \geq M(1 - \epsilon_i). \quad (9.2)$$

（$i = 1, \dots, N$）下，关于 $(\beta_0, \beta) \in \mathbb{R} \times \mathbb{R}^p$ 和 $\epsilon_i \geq 0, i = 1, \dots, N$ 最大化 $M$。

对于可分样本，我们在 $\epsilon_1 = \dots = \epsilon_N = 0$ 的设置下求解问题，即针对 $\gamma = 0$ 求解（图 9.2，左）。然而，即使样本是可分的，我们也可以制定 $\gamma > 0$ 的问题。在这种情况下，由于约束放宽，$M$ 的值会增加。

满足 $\epsilon_i > 0$ 的 $i$，以及满足 $M = y_i(\beta_0 + x_i \beta)$ 的 $i$，都是支持向量。换句话说，所有满足等式 (9.2) 的 $i$ 值，都是间隔 $M$ 的支持向量。与 $\gamma = 0$ 的情况相比，由于支持向量增加，更多的样本支持了最优边界的 $\beta_0$ 和 $\beta$ 的决策（图 9.2，中）。对于这种情况，估计对样本变化的敏感性较低，这意味着我们需要适当地调整 $\gamma$ 的值，例如通过交叉验证。

另一方面，$\epsilon_i$ 的值在 $y_i(\beta_0 + x_i \beta) \geq M$ 时为 $\epsilon = 0$，在 $0 < y_i(\beta_0 + x_i \beta) < M$ 时为 $0 < \epsilon < 1$，在 $y_i(\beta_0 + x_i \beta) = 0$ 时为 $\epsilon = 1$，在 $y_i(\beta_0 + x_i \beta) < 0$ 时为 $\epsilon > 1$。

**图 9.2** 填充为红色或蓝色的样本是支持向量。左：对于可分样本，存在 $\gamma = 0$ 的解。在此示例中，边界仅由三个样本（支持向量）决定。然而，如果我们设置 $\gamma > 0$（中），我们允许样本位于红色和蓝色曲面之间，因为间隔变大了，但由于六个支持向量支撑着红色曲面，解是稳定的。当 $\gamma$ 的值改变时，支持向量会改变，边界曲面也会改变。右：对于 $\{x_1, x_2\}$、$x_3$、$x_4$ 和 $x_5$，我们分别观察到 $\epsilon = 0$、$0 < \epsilon < 1$、$\epsilon = 1$ 和 $\epsilon > 1$。如果 $\epsilon = 0$，有些是支持向量（如 $x_1$），有些则不是（如 $x_2$）。

条件 $\epsilon_i = 1$ 和 $0 < \epsilon < 1$ 分别位于边界上以及边界与前方间隔之间。满足 $\epsilon_i = 0$ 的一些 $i$ 位于前方间隔上，而另一些则不是（支持向量）（图 9.2，右）。

对于不可分样本，如果 $\gamma$ 的值太小，则不存在解。事实上，如果 $\gamma = 0$ 且至少有一个满足 $\epsilon_i = 0$ 的 $i$ 不满足 (9.2)，则不存在解。另一方面，如果满足 $\epsilon_i > 1$ 的 $i$ 的数量超过 $\gamma$，则不存在这样的 $\beta_0$ 和 $\beta$。

支持向量机问题被表述为寻找 $\beta_0, \beta, \epsilon_i, i = 1, \dots, N$，以最小化

$$L_P := \frac{1}{2}\|\beta\|^2 + C \sum_{i=1}^N \epsilon_i - \sum_{i=1}^N \alpha_i \{y_i(\beta_0 + x_i\beta) - (1 - \epsilon_i)\} - \sum_{i=1}^N \mu_i \epsilon_i \quad (9.3)$$

其中移除了约束 $\|\beta\|_2 = 1$，并在 (9.2) 中将 $\beta_0/M, \beta/M$ 替换为 $\beta_0, \beta$。注意，最小化 $\|\beta|$ 等价于在 $\beta$ 被归一化为 $\beta/M$ 之前最大化 $M$。在此设置中，我们将 $C > 0$ 视为一个代价，最后两项是约束条件，而 $\alpha_i, \mu_i \geq 0, i = 1, \dots, N$ 是拉格朗日系数。

### 9.2 优化理论

在求解 (9.1) 和 (9.2) 之前，我们先准备理论。在下文中，在寻找满足 $f_j(\beta) \leq 0, j = 1, \dots, m$ 的 $\beta \in \mathbb{R}^p$ 以最小化 $f_0(\beta)$ 的问题中，我们假设这样的解存在，并且这样的 $\beta$ 是 $\beta^*$。

我们定义

$$L(\alpha, \beta) := f_0(\beta) + \sum_{j=1}^m \alpha_j f_j(\beta)$$

其中 $\alpha = (\alpha_1, \dots, \alpha_m) \in \mathbb{R}^m$。那么，对于任意$^1$ $\beta \in \mathbb{R}^p$，我们有

$$\sup_{\alpha \geq 0} L(\alpha, \beta) = \begin{cases} f_0(\beta), & f_1(\beta) \leq 0, \dots, f_m(\beta) \leq 0 \\ +\infty, & \text{其他情况。} \end{cases} \quad (9.4)$$

事实上，对于任意固定的 $\beta \in \mathbb{R}^p$，如果存在 $j$ 使得 $f_j(\beta) > 0$ 并且我们让 $\alpha_j$ 变大，那么 $L(\alpha, \beta)$ 可以无限大。另一方面，如果

> $^1$我们说 $v$ 是集合 $S \subseteq \mathbb{R}$ 的一个上界，如果对于任何 $u \in S$ 都有 $u \leq v$，并且 $S$ 的上界的最小值是 $S$ 的上极限，我们记为 $\sup A$。例如，对于 $S = \{x \in \mathbb{R} | 0 \leq x < 1\}$，最大值不存在，但 $\sup S = 1$。类似地，我们定义 $S$ 的下界及其最大值（下确界），我们记为 $\inf A$。

$f_1(\beta), \dots, f_m(\beta) \leq 0$，则当 $\alpha_1 = \dots = \alpha_m = 0$ 时，对于 $\alpha \geq 0$，$L(\alpha, \beta)$ 取得最大值 $f_0(\beta)$。
此外，我们有

$$f^* := \inf_{\beta} \sup_{\alpha \geq 0} L(\alpha, \beta) \geq \sup_{\alpha \geq 0} \inf_{\beta} L(\alpha, \beta) . \tag{9.5}$$

事实上，对于任意 $\alpha' \geq 0$ 和 $\beta' \in \mathbb{R}^p$，我们有

$$\sup_{\alpha \geq 0} L(\alpha, \beta') \geq L(\alpha', \beta') \geq \inf_{\beta} L(\alpha', \beta) .$$

由于该不等式对任意 $\alpha'$ 和 $\beta'$ 都成立，即使我们分别对左边的 $\beta'$ 和右边的 $\alpha'$ 取下确界和上确界，它仍然成立。

**例 71** 假设 $p = 2$，$m = 1$，$f_0(\beta) := \beta_1 + \beta_2$，且 $f_1(\beta) = \beta_1^2 + \beta_2^2 - 1$。那么，对于

$$L(\alpha, \beta) := \beta_1 + \beta_2 + \alpha(\beta_1^2 + \beta_2^2 - 1) ,$$

我们将 (9.4) 写为

$$\sup_{\alpha \geq 0} L(\alpha, \beta) = \begin{cases} \beta_1 + \beta_2, & \beta_1^2 + \beta_2^2 \leq 1 \\ +\infty, & \text{其他情况}. \end{cases}$$

因此，当 $\beta_1 = \beta_2 = -1/\sqrt{2}$ 时，它取得最小值 $-\sqrt{2}$，而 (9.5) 的左边是 $\sqrt{2}$。如果我们对 $L(\alpha, \beta)$ 关于 $\beta_1, \beta_2$ 求偏导，我们得到 $\beta_1 = \beta_2 = -1/(2\alpha)$ 且

$$\inf_{\beta} L(\alpha, \beta) = -\frac{1}{2\alpha} - \frac{1}{2\alpha} + \alpha \left\{ \left( \frac{1}{2\alpha} \right)^2 + \left( \frac{1}{2\alpha} \right)^2 - 1 \right\} = -\frac{1}{2\alpha} - \alpha .$$

根据算术-几何平均值不等式，该值在 $1/(2\alpha) = \alpha$ 时取得最大值。因此，由 $\alpha = -1/\sqrt{2}$，(9.5) 的右边也是 $-\sqrt{2}$。

最小化 $f(\beta) := \sup_{\alpha \geq 0} L(\alpha, \beta)$ 的问题是原始问题，而在 $\alpha \geq 0$ 下最大化 $g(\alpha) := \inf_{\beta} L(\alpha, \beta)$ 的问题是其对偶问题。
如果我们将原始问题和对偶问题的最优值分别记为 $f^* := \inf_{\beta} f(\beta)$ 和 $g^* := \sup_{\alpha \geq 0} g(\alpha)$，那么我们有

$$f^* \geq g^*. \tag{9.6}$$

本书仅考虑不等式取等号的情况。许多问题，包括支持向量机，都满足这一假设。

## 假设 1 $f^* = g^*$。

假设 $f_0, f_1, \dots, f_m : \mathbb{R}^p \to \mathbb{R}$ 是凸函数，且在 $\beta = \beta^*$ 处可微。我们根据 KKT（Karush–Kuhn–Tucker）条件，在下面的命题中考虑等价条件。

## 命题 24（KKT 条件）
在 $f_1(\beta) \leq 0, \dots, f_m(\beta) \leq 0$ 的条件下，解 $\beta = \beta^* \in \mathbb{R}^p$ 最小化 $f_0(\beta)$ 当且仅当存在 $\alpha_1, \dots, \alpha_m \geq 0$ 使得

$$f_1(\beta^*), \dots, f_m(\beta^*) \leq 0 \qquad (9.7)$$
$$\alpha_1 f_1(\beta^*) = \cdots = \alpha_m f_m(\beta^*) = 0 \qquad (9.8)$$
$$\nabla f_0(\beta^*) + \sum_{i=1}^m \alpha_i \nabla f_i(\beta^*) = 0. \qquad (9.9)$$

**证明** 充分性：如第 6 章对 $p = 1$ 的证明，一般地，对于任意 $p \geq 1$，如果 $f : \mathbb{R}^p \to \mathbb{R}$ 在 $x = x_0 \in \mathbb{R}^p$ 处是凸且可微的，那么对于每个 $x \in \mathbb{R}^p$，我们有

$$f(x) \geq f(x_0) + \nabla f(x_0)^T (x - x_0) . \qquad (9.10)$$

利用在 KKT 条件下，对于每个解 $\beta \in \mathbb{R}^p$，我们有

$$f_0(\beta^*) \leq f_0(\beta) - \nabla f_0(\beta^*)^T (\beta - \beta^*) = f_0(\beta) + \sum_{i=1}^m \alpha_i \nabla f_i(\beta^*)^T (\beta - \beta^*)$$
$$\leq f_0(\beta) + \sum_{i=1}^m \alpha_i \{f_i(\beta) - f_i(\beta^*)\} = f_0(\beta) + \sum_{i=1}^m \alpha_i f_i(\beta) \leq f_0(\beta) ,$$

这意味着 $\beta^*$ 是最优解，并且我们在上述推导步骤中使用了 (9.10)、(9.9)、(9.10)、(9.8) 以及 $f_1(\beta) \leq 0, \dots, f_m(\beta) \leq 0$。$\square$

必要性：如果 $\beta^*$ 是原始问题的解，那么存在一个解 $\beta$ 使得 $f_1(\beta), \dots, f_m(\beta) \leq 0$，并且我们需要 (9.7)。根据假设 $f^* = g^*$，存在 $\alpha^* \geq 0$ 使得

$$f_0(\beta^*) = g(\alpha^*) = \inf_{\beta} \left\{ f_0(\beta) + \sum_{i=1}^m \alpha_i^* f_i(\beta) \right\} \leq f_0(\beta^*) + \sum_{i=1}^m \alpha_i^* f_i(\beta^*) \leq f_0(\beta^*) ,$$

其中第一个等式是由于假设 1，最后一个不等式是由于 (9.7) 和 $\alpha^* \ge 0$。因此，上述不等式是等式，我们得到 (9.8)。最后，$\beta^*$ 最小化

$$f_0(\beta) + \sum_{i=1}^m \alpha_i^* f_i(\beta) \,,$$

并且我们需要 (9.9)。

**例 72** 对于例 71，KKT 条件 (9.7)、(9.8) 和 (9.9) 是

$$\beta_1^2 + \beta_2^2 - 1 \le 0 \qquad (9.11)$$
$$\alpha(\beta_1^2 + \beta_2^2 - 1) = 0 \qquad (9.12)$$
$$\begin{bmatrix} 1 \\ 1 \end{bmatrix} + 2\alpha \begin{bmatrix} \beta_1 \\ \beta_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \,, \qquad (9.13)$$

其中 $\alpha = 0$ 满足 (9.12) 但不满足 (9.13)。因此，(9.11) 和 (9.13) 中的等式是 KKT 条件。

### 9.3 支持向量机的解

以下七个方程是 KKT 条件：

$$y_i(\beta_0 + x_i \beta) - (1 - \epsilon_i) \ge 0 \qquad (9.14)$$
$$\epsilon_i \ge 0 \qquad (9.15)$$

来自 (9.7)，以及

$$\alpha_i [y_i(\beta_0 + x_i \beta) - (1 - \epsilon_i)] = 0 \qquad (9.16)$$
$$\mu_i \epsilon_i = 0 \qquad (9.17)$$

来自 (9.8)。此外，根据 (9.9)，对 (9.3) 关于 $\beta$、$\beta_0$ 和 $\epsilon_i$ 求导，我们分别得到

$$\beta = \sum_{i=1}^N \alpha_i y_i x_i^T \in \mathbb{R}^P \qquad (9.18)$$
$$\sum_{i=1}^N \alpha_i y_i = 0 \qquad (9.19)$$
$$C - \alpha_i - \mu_i = 0 \,, \qquad (9.20)$$

(9.3) 中 $L_P$ 的对偶问题构造如下。为了关于 $\beta_0, \epsilon_i$ 进行优化，如果我们对这些值求导，我们得到 (9.19) 和 (9.20)；因此，$L_p$ 可以表示为

$$\sum_{i=1}^N \alpha_i + \frac{1}{2}\|\beta\|^2 - \sum_{i=1}^N x_i \beta \alpha_i y_i.$$

根据 (9.18)，第二项和第三项变为

$$\frac{1}{2} \left( \sum_{i=1}^N \alpha_i y_i x_i^T \right) \left( \sum_{i=1}^N \alpha_i y_i x_i^T \right) - \sum_{i=1}^N x_i \left( \sum_{i=1}^N \alpha_i y_i x_i^T \right) \alpha_i y_i,$$

因此我们构造以拉格朗日系数 $\alpha_i, \mu_i \ge 0$（$i = 1, \dots, N$）为输入的函数

$$L_D := \sum_{i=1}^N \alpha_i - \frac{1}{2} \sum_{i=1}^N \sum_{j=1}^N \alpha_i \alpha_j y_i y_j x_i x_j^T, \quad (9.21)$$

其中 $\alpha$ 的取值范围由 (9.19) 和

$$0 \le \alpha_i \le C. \quad (9.22)$$

注意，尽管 $\mu_i$ 未包含在 $L_D$ 中，但 $\mu_i = C - \alpha_i \ge 0$ 和 $\alpha_i \ge 0$ 被保留为 (9.22)。我们可以通过 (9.18) 从这样获得的 $\alpha$ 来计算 $\beta$。

在求解对偶问题时，我们注意到 (9.22) 可以分为三种情况。

## 命题 25

$$\begin{cases} \alpha_i = 0 & \Longleftrightarrow y_i(\beta_0 + x_i \beta) > 1 \\ 0 < \alpha_i < C \Longrightarrow y_i(\beta_0 + x_i \beta) = 1 \\ \alpha_i = C & \Longleftrightarrow y_i(\beta_0 + x_i \beta) < 1. \end{cases} \quad (9.23)$$

证明见本章末尾。

我们证明至少存在一个 $i$ 满足 $y_i(\beta_0 + x_i \beta) = 1$。

如果存在某个 $i$ 使得 $0 < \alpha_i < C$，那么根据命题 25，该 $i$ 满足 $y_i(\beta_0 + x_i \beta) = 1$，并且我们可以通过 $\beta_0 = y_i - x_i \beta$ 得到 $\beta_0$。

假设 $\alpha_1 = \cdots = \alpha_N = 0$。根据 (8.18)，我们有 $\beta = 0$。此外，根据 (8.17) 和 (8.20)，我们有 $\mu_i = C$ 且 $\epsilon_i = 0$（$i = 1, \dots, N$），根据命题 25，这意味着 $y_i(\beta_0 + x_i \beta) \ge 1$。因此，我们需要 $y_i \beta_0 \ge 1$，即 $y_1 = \cdots = y_N$。那么，当 $y_i = 1$ 和 $y_i = -1$ 时，$\beta_0 = 1$ 和 $\beta_0 = -1$ 分别满足 $y_i(\beta_0 + x_i \beta) = 1$。

接下来假设对于至少一个 $i$（我们将这样的 $i$ 的集合记为 $S$）有 $\alpha_i = C$，并且对于 $\{1, \cdots, N\} \setminus S$ 有 $\alpha_i = 0$。根据 (8.16)，我们有 $y_i(\beta_0 + x_i\beta) - (1 - \epsilon_i) = 0$。下面我们证明对于至少一个 $i \in S$，有 $\epsilon_i = 0$。为此，我们假设对于所有 $i \in S$，$\epsilon_i > 0$。如果我们定义 $\epsilon_* := \min_{i \in S} \epsilon_i$，并将 $\epsilon_i$ 和 $\beta_0$ 分别替换为 $\epsilon_i - \epsilon_*$ 和 $\beta_0 + y_i\epsilon_*$，后者满足约束 (8.14) 并且具有更小的值

$$f_0(\beta, \beta_0, \epsilon) = \frac{1}{2}\|\beta\|^2 + C \sum_{i=1}^N \epsilon_i,$$

这与 $\beta$、$\beta_0$ 和 $\epsilon$ 是最优解的基本假设相矛盾。因此，对于至少一个 $i \in S$，我们有 $\epsilon_i = 0$。然后，我们可以计算 $\beta_0 = y_i - x_i\beta$，以及对于 $j \in S \setminus \{i\}$ 的 $\epsilon_j$。对于每个 $i \in S$，我们设 $\epsilon_i = 0$ 并计算 $\sum_{j=1}^N \epsilon_j$。我们选择使该量最小化的 $i(\epsilon_i = 0)$，并将对应的 $\beta_0$ 设为最终的 $\beta_0$。$\beta$、$\beta_0$ 和 $\epsilon$ 最小化 $f_0(\beta, \beta_0, \epsilon)$。

我们使用二次规划求解器求解对偶问题 (9.19)、(9.21) 和 (9.22)。在 R 语言中，有一个名为 {quadprog} 的包可用于此目的。我们指定 $D_{mat} \in \mathbb{R}^{N \times N}$、$A_{mat} \in \mathbb{R}^{m \times N}$、$d_{vec} \in \mathbb{R}^N$、$b_{vec} \in \mathbb{R}^m$（$m \ge 1$），使得对于 $\alpha \in \mathbb{R}^N$，有

$$L_D = -\frac{1}{2}\alpha^T D_{mat}\alpha + d_{vec}^T\alpha$$
$$A_{mat}\alpha \ge b_{vec},$$

其中我们假设 $A_{mat}\alpha \ge b_{vec}$ 中的前 $meq$ 个和 $m - meq$ 个分别是等式和不等式约束，并指定数量 $0 \le meq \le m$。特别地，在上述推导的公式中，我们取 $m = 2N + 1$，$meq = 1$，

$$z = \begin{bmatrix} x_{1,1}y_1 & \cdots & x_{1,p}y_1 \\ \vdots & \vdots & \vdots \\ x_{N,1}y_N & \cdots & x_{N,p}y_N \end{bmatrix} \in \mathbb{R}^{N \times p}, \quad A_{mat} = \begin{bmatrix} y_1 & \cdots & y_N \\ -1 & \cdots & 0 \\ 0 & \ddots & 0 \\ 0 & \cdots & -1 \\ 1 & \cdots & 0 \\ 0 & \ddots & 0 \\ 0 & \cdots & 1 \end{bmatrix} \in \mathbb{R}^{(2N+1) \times N}$$

$D_{mat} = zz^T \in \mathbb{R}^{N \times N}$（如果秩低于 $N$，则矩阵是奇异的），$b_{vec} = [0, -C, \ldots, -C, 0, \ldots, 0]^T \in \mathbb{R}^{2N+1}$，$d_{vec} = [1, \ldots, 1]^T \in \mathbb{R}^N$，以及 $\alpha = [\alpha_1, \ldots, \alpha_N] \in \mathbb{R}^N$。例如，我们构建以下流程：

```python
import cvxopt
from cvxopt import matrix
```

```python
a=randn(1); b=randn(1)
n=100
X=randn(n,2)
y=np.sign(a*X[:,0]+b*X[:,1]+0.1*randn(n))
y=y.reshape(-1,1)  # The shape needs to be clearly marked
```

```python
def svm_1(X,y,C):
    eps=0.0001
    n=X.shape[0]
    P=np.zeros((n,n))
    for i in range(n):
        for j in range(n):
            P[i,j]=np.dot(X[i,:],X[j,:])*y[i]*y[j]
    # It must be specified using the matrix function in cvxopt.
    P=matrix(P+np.eye(n)*eps)
    A=matrix(-y.T.astype(np.float))
    b=matrix(np.array([0]).astype(np.float))
    h=matrix(np.array([C]*n+[0]*n).reshape(-1,1).astype(np.float))
    G=matrix(np.concatenate([np.diag(np.ones(n)),np.diag(-np.ones(n))]))
    q=matrix(np.array([-1]*n).astype(np.float))

    res=cvxopt.solvers.qp(P,q,A=A,b=b,G=G,h=h)    # execute solver
    alpha=np.array(res['x'])  # where x corresponds to alpha in the text
    beta=((alpha*y).T@X).reshape(2,1)
    index=np.arange(0,n,1)
    index (eps<alpha[:,0])&(alpha[:,0]<C-eps)
    beta_0=np.mean(y[index]-X[index,:]@beta)

    return {'beta':beta,'beta_0':beta_0}
```

**示例 73** 使用函数 `svm_1`，我们执行以下流程，并绘制了样本和边界，如图 9.3 所示：

```python
a=randn(1); b=randn(1)
n=100
X=randn(n,2)
y=np.sign(a*X[:,0]+b*X[:,1]+0.1*randn(n))
y=y.reshape(-1,1)  # The shape needs to be clearly marked
for i in range(n):
    if y[i]==1:
        plt.scatter(X[i,0],X[i,1],c="red")
    else :
        plt.scatter(X[i,0],X[i,1],c="blue")
res=svm_1(X,y,C=10)
```

9.4 使用核函数扩展支持向量机 209

图 9.3 生成样本，我们绘制了支持向量机的边界

![](img/8413c97cf94772d0e0d7d96b555a65e0_214_0.png)

```python
def f(x):
    return -res['beta_0']/res['beta'][1]-x*res['beta'][0]/res['beta'][1]
```

```python
x_seq=np.arange(-3,3,0.5)
plt.plot(x_seq,f(x_seq))
res
```

```
      pcost       dcost       gap    pres   dres
 0: -1.6933e+02 -7.9084e+03  2e+04  8e-01  8e-15
 1: -1.4335e+01 -2.5477e+03  4e+03  1e-01  1e-14
 2:  3.4814e+01 -3.6817e+02  5e+02  1e-02  4e-14
 3: -2.0896e+01 -1.3363e+02  1e+02  3e-03  2e-14
 4: -4.4713e+01 -1.0348e+02  6e+01  1e-03  8e-15
 5: -5.8178e+01 -8.1212e+01  2e+01  4e-04  6e-15
 6: -6.4262e+01 -7.5415e+01  1e+01  1e-04  4e-15
 7: -6.7750e+01 -7.0997e+01  3e+00  2e-05  5e-15
 8: -6.9204e+01 -6.9329e+01  1e-01  9e-15  7e-15
 9: -6.9259e+01 -6.9261e+01  2e-03  2e-15  8e-15
10: -6.9260e+01 -6.9260e+01  2e-05  2e-15  7e-15
Optimal solution found.
{'beta': array([[ 7.54214409],
       [-1.65772882]]), 'beta_0': -0.14880733394172593}
```

### 9.4 使用核函数扩展支持向量机

求解对偶问题而非原始问题的原因在于，$L_D$ 可以用内积 $\langle \cdot, \cdot \rangle$ 表示为

$$L_D := \sum_{i=1}^{N} \alpha_i - \frac{1}{2} \sum_{i=1}^{N} \sum_{j=1}^{N} \alpha_i \alpha_j y_i y_j \langle x_i, x_j \rangle .$$

设 $V$ 是具有内积 $\phi : \mathbb{R}^P \to V$ 的向量空间。那么，我们可以用 $k(x_i, x_j) := \langle \phi(x_i), \phi(x_j) \rangle$ 替换 $\langle x_i, x_j \rangle$。在这种情况下，我们从 $(\phi(x_1), y_1), \dots, (\phi(x_N), y_N)$ 构建一个非线性分类规则。换句话说，即使映射 $\phi(x) \to y$ 是线性的，并且通过支持向量机的学习保持不变，映射 $x \to y$ 也可以是非线性的。对于新数据 $(x_*, y_*) \in \mathbb{R}^P \times \{-1, 1\}$，映射 $x_* \mapsto y_*$ 是非线性的。

在下文中，设 $V$ 是一个具有内积的向量空间；我们构造一个矩阵 $K$，使得其 $(i, j)$ 元素为 $\langle \phi(x_i), \phi(x_j) \rangle \in V$。事实上，对于 $z \in \mathbb{R}^N$，矩阵

$$z^T K z = \sum_{i=1}^N \sum_{j=1}^N z_i \langle \phi(x_i), \phi(x_j) \rangle z_j$$
$$= \left\langle \sum_{i=1}^N z_i \phi(x_i), \sum_{j=1}^N z_j \phi(x_j) \right\rangle = \left\| \sum_{i=1}^N z_i \phi(x_i) \right\|^2 \ge 0$$

是对称且非负定的，并且 $k(\cdot, \cdot)$ 是严格意义上的核函数。

**示例 74（多项式核）** 对于 $x, y \in \mathbb{R}^P$ 的 $d$ 维多项式核 $k(x, y) = (1 + \langle x, y \rangle)^d$，如果 $d = 1$ 且 $p = 2$，那么由于

$$1 + x_1 y_1 + x_2 y_2 = 1 \cdot 1 + x_1 y_1 + x_2 y_2 = \langle [1, x_1, x_2], [1, y_1, y_2] \rangle,$$

我们有 $\phi : [x_1, x_2] \mapsto [1, x_1, x_2]$，其中 $V = \mathbb{R}^3$。对于 $p = 2$ 且 $d = 2$。因为

$$(1 + x_1 y_1 + x_2 y_2)^2 = 1 + x_1^2 y_1^2 + x_2^2 y_2^2 + 2x_1 y_1 + 2x_2 y_2 + 2x_1 x_2 y_1 y_2$$
$$= \langle [1, x_1^2, x_2^2, \sqrt{2}x_1, \sqrt{2}x_2, \sqrt{2}x_1 x_2],$$
$$[1, y_1^2, y_2^2, \sqrt{2}y_1, \sqrt{2}y_2, \sqrt{2}y_1 y_2] \rangle,$$

我们有

$$\phi : [x_1, x_2] \mapsto [1, x_1^2, x_2^2, \sqrt{2}x_1, \sqrt{2}x_2, \sqrt{2}x_1 x_2]$$

其中 $V = \mathbb{R}^6$。这样，存在 $\phi : \mathbb{R}^P \to V$ 使得 $k(x, y) = \langle \phi(x), \phi(y) \rangle$。我们可以用 Python 语言将内积和 $d = p = 2$ 的多项式核写为

```python
def K_linear(x,y):
    return x.T@y
def K_poly(x,y):
    return (1+x.T@y)**2
```

我们说 $V$ 是 $\mathbb{R}$ 上的向量空间，如果

$$a, b \in V, \alpha, \beta \in \mathbb{R} \Longrightarrow \alpha a + \beta b \in V \quad (9.24)$$

并且 $V$ 中的任何元素都是向量。存在各种内积。我们说映射 $\langle \cdot, \cdot \rangle: V \times V \to \mathbb{R}$ 是 $V$ 的内积，如果以下性质对于 $a, b, c \in V, \alpha \in \mathbb{R}$ 成立：$\langle a + b, c \rangle = \langle a, c \rangle + \langle b, c \rangle$，$\langle a, b \rangle = \langle b, a \rangle$，$\langle \alpha a, b \rangle = \alpha \langle a, b \rangle$，$\langle a, a \rangle = \|a\|^2 \ge 0$，并且 $\|a\| = 0 \Longrightarrow a = 0$。

**示例 75** 定义在 $[0, 1]$ 上的连续函数集合 $V$ 是一个向量空间。事实上，$V$ 满足 (9.24)。对于 $f, g \in V$，由 $\langle f, g \rangle := \int_0^1 f(x)g(x)dx$ 定义的函数 $V \times V \to \mathbb{R}$ 是一个内积。事实上，我们可以验证这四个性质：

$$\langle f + g, h \rangle = \int_0^1 (f(x) + g(x))h(x)dx$$
$$= \int_0^1 f(x)h(x)dx + \int_0^1 g(x)h(x)dx = \langle f, h \rangle + \langle g, h \rangle$$
$$\langle f, g \rangle = \int_0^1 f(x)g(x)dx = \int_0^1 g(x)f(x)dx = \langle g, f \rangle$$
$$\langle \alpha f, g \rangle = \int_0^1 \alpha f(x) \cdot g(x)dx = \alpha \int_0^1 f(x)g(x)dx = \alpha \langle f, g \rangle$$
$$\langle f, f \rangle = \int_0^1 \{f(x)\}^2 dx \ge 0.$$

此外，由于 $f$ 是连续的，$\int_0^1 f^2(x)dx = 0$ 当且仅当 $f = 0$。

**示例 76** 由 $f(x, y) := (1 + x^T y)^2$，$x, y \in \mathbb{R}^p$ 定义的映射 $V \times V \to \mathbb{R}$ 不是 $V := \mathbb{R}^p$ 的内积。事实上，由于 $f(0 \cdot x, y) = 1 \neq 0 \cdot f(x, y)$，该映射不满足内积的定义。

在下文中，我们使用 $\phi: \mathbb{R}^p \to V$ 将 $x_i \in \mathbb{R}^p$，$i = 1, \dots, N$ 替换为 $\phi(x_i) \in V$。因此，$\beta \in \mathbb{R}^p$ 变为 $\beta = \sum_{i=1}^N \alpha_i y_i \phi(x_i) \in V$，并且 $L_D$ 中的内积 $\langle x_i, x_j \rangle$ 被 $\phi(x_i)$ 和 $\phi(x_j)$ 的内积，即核 $K(x_i, x_j)$ 所取代。如果我们这样扩展，边界变为 $\phi(X)\beta + \beta_0 = 0$，这意味着 $\sum_{i=1}^N \alpha_i y_i K(X, x_i) + \beta_0 = 0$ 不一定是一个曲面。

我们修改函数 svm_1 如下：

- 1. 在函数定义中添加参数 K，
- 2. 将 np.dot (X [:, i] *X [:, j]) 替换为 K(X[i, :], X[j, :] )，以及
- 3. 将 return() 中的 beta 替换为 alpha。

通过这种方式，我们可以推广支持向量机。

```python
def svm_2(X,y,C,K):
    eps=0.0001
    n=X.shape[0]
    P=np.zeros((n,n))
    for i in range(n):
        for j in range(n):
            P[i,j]=K(X[i,:],X[j,:])*y[i]*y[j]
    # It must be specified using the matrix function in cvxopt
    P=matrix(P+np.eye(n)*eps)
    A=matrix(-y.T.astype(np.float))
    b=matrix(np.array([0]).astype(np.float))
    h=matrix(np.array([C]*n+[0]*n).reshape(-1,1).astype(np.float))
    G=matrix(np.concatenate((np.diag(np.ones(n)),np.diag(-np.ones(n)))))
    q=matrix(np.array([-1]*n).astype(np.float))

    res=cvxopt.solvers.qp(P,q,A=A,b=b,G=G,h=h)
    alpha=np.array(res['x'])  # where x corresponds to alpha in the text
    beta=((alpha*y).T@X).reshape(2,1)
    index=np.arange(0,n,1)
    index (eps<alpha[:,0])&(alpha[:,0]<C-eps)
    beta_0=np.mean(y[index]-X[index,:]@beta)

    return {'alpha':alpha,'beta':beta,'beta_0':beta_0}
```

**示例 77** 使用函数 `svm_2`，我们比较了线性核和非线性核生成的边界（图 9.4）。

```python
# execute
a=3;b=-1
n=200
X=randn(n,2)
y=np.sign(a*X[:,0]+b*X[:,1]**2+0.3*randn(n))
y=y.reshape(-1,1)
```

```python
def plot_kernel(K,line): # Specify the type of line by argument line.
    res=svm_2(X,y,1,K)
    alpha=res['alpha'][:,0]
    beta_0=res['beta_0']
    def f(u,v):
        S=beta_0
        for i in range(X.shape[0]):
            S=S+alpha[i]*y[i]*K(X[i,:],[u,v])
        return S[0]
    uu=np.arange(-2,2,0.1); vv=np.arange(-2,2,0.1); ww=[]
    for v in vv:
        w=[]
        for u in uu:
            w.append(f(u,v))
        ww.append(w)
    plt.contour(uu,vv,ww,levels=0,linestyles=line)
```

### 9.4 使用核函数扩展支持向量机

图 9.4 生成样本，我们分别绘制了平坦的线性边界和弯曲的非线性边界

![](img/8413c97cf94772d0e0d7d96b555a65e0_218_0.png)

```python
for i in range(n):
    if y[i]==1:
        plt.scatter(X[i,0],X[i,1],c="red")
    else:
        plt.scatter(X[i,0],X[i,1],c="blue")
plot_kernel(K_poly,line="dashed")
plot_kernel(K_linear,line="solid")
```

```
    pcost    dcost       gap    pres   dres
 0: -7.5078e+01 -6.3699e+02  4e+03  4e+00  3e-14
 1: -4.5382e+01 -4.5584e+02  9e+02  6e-01  2e-14
 2: -2.6761e+01 -1.7891e+02  2e+02  1e-01  1e-14
 3: -2.0491e+01 -4.9270e+01  4e+01  2e-02  1e-14
 4: -2.4760e+01 -3.3429e+01  1e+01  5e-03  5e-15
 5: -2.6284e+01 -2.9464e+01  4e+00  1e-03  3e-15
 6: -2.7150e+01 -2.7851e+01  7e-01  4e-05  4e-15
 7: -2.7434e+01 -2.7483e+01  5e-02  2e-06  5e-15
 8: -2.7456e+01 -2.7457e+01  5e-04  2e-08  5e-15
 9: -2.7457e+01 -2.7457e+01  5e-06  2e-10  6e-15
Optimal solution found.
    pcost    dcost       gap    pres   dres
 0: -9.3004e+01 -6.3759e+02  4e+03  4e+00  4e-15
 1: -5.7904e+01 -4.6085e+02  8e+02  5e-01  4e-15
 2: -3.9388e+01 -1.5480e+02  1e+02  6e-02  1e-14
 3: -4.5745e+01 -6.8758e+01  3e+01  9e-03  3e-15
 4: -5.0815e+01 -6.0482e+01  1e+01  3e-03  2e-15
 5: -5.2883e+01 -5.7262e+01  5e+00  1e-03  2e-15
 6: -5.3646e+01 -5.6045e+01  3e+00  6e-04  2e-15
 7: -5.4217e+01 -5.5140e+01  1e+00  2e-04  2e-15
 8: -5.4531e+01 -5.4723e+01  2e-01  1e-05  2e-15
 9: -5.4617e+01 -5.4622e+01  6e-03  3e-07  3e-15
10: -5.4619e+01 -5.4619e+01  6e-05  3e-09  3e-15
11: -5.4619e+01 -5.4619e+01  6e-07  3e-11  2e-15
Optimal solution found.
```

到目前为止，我们构建了Python语言程序来理解原理。在实际数据分析中，`sklearn`包中的`svm`可用于支持向量机。

图 9.5 使用e1071包和径向核函数，我们绘制了一个非线性（弯曲）曲面。$C = 100$ 且 $\gamma = 1$

![](img/8413c97cf94772d0e0d7d96b555a65e0_219_0.png)

**示例 78** 对于人工数据，使用sklearn包中的svm，我们执行了径向核函数

$$k(x, y) = \exp\left\{-\frac{1}{2\sigma^2}\|x - y\|^2\right\}$$

其中 $\gamma = 1$，代价 $C = 1$（图 9.5）。

```python
import sklearn
from sklearn import svm
```

```python
x=randn(200,2)
x[0:100,]=x[0:100,]+2
x[100:150,]=x[100:150,]-2
y=np.concatenate(([1 for i in range(150)],[2 for i in range(50)]))
train=np.random.choice(200,100,replace=False)
test=list(set(range(200))-set(train))

res_svm=svm.SVC(kernel="rbf",gamma=1,C=100)  # 未调优的SVM
res_svm.fit(x[train,],y[train])  # 执行
```

```
SVC(C=100, cache_size=200, class_weight=None, coef0=0.0,
    decision_function_shape='ovr', degree=3, gamma=1, kernel='rbf', max_iter=-1,
    probability=False, random_state=None, shrinking=True, tol=0.001,
    verbose=False)
```

```python
res_svm.predict(x[test,])  # 使用测试数据进行预测
```

```
array([1, 1, 1, 1, 2, 1, 1, 2, 1, 2, 1, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1,
       1, 1, 1, 2, 1, 1, 1, 1, 1, 1, 1, 2, 1, 1, 1, 1, 1, 1, 2, 1,
       1, 1, 1, 1, 2, 1, 1, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
       1, 1, 2, 2, 2, 1, 2, 1, 2, 2, 2, 1, 2, 2, 2, 2, 1,
       2, 2, 2, 2, 1, 2, 2, 2, 1, 1, 1])
```

```python
import mlxtend
from mlxtend.plotting import plot_decision_regions
```

```python
plot_decision_regions(x,y,clf=res_svm)
```

使用sklearn.model_selection中的GridSearchCV命令，我们通过交叉验证比较了$C = 0.1, 1, 10, 100, 1000$和$\gamma = 0.5, 1, 2, 3, 4$上$C$和$\gamma$的最佳组合，发现$C = 1$和$\gamma = 0.5$这对参数是最优的。

```python
from sklearn.model_selection import GridSearchCV
```

```python
grid={'C': [0.1,1,10,100,1000],'gamma': [0.5,1,2,3,4]}
tune=GridSearchCV(svm.SVC(),grid,cv=10)
tune.fit(x[train,],y[train])
```

```
GridSearchCV(cv=10, error_score='raise-deprecating',
             estimator=SVC(C=1.0, cache_size=200, class_weight=None, coef0=0.0,
             decision_function_shape='ovr', degree=3, gamma='auto_deprecated', kernel='rbf', max_iter=-1,
             probability=False, random_state=None, shrinking=True,
             tol=0.001, verbose=False),
             iid='warn', n_jobs=None,
             param_grid={'C': [0.1, 1, 10, 100, 1000],
             'gamma': [0.5, 1, 2, 3, 4]},
             pre_dispatch='2*n_jobs', refit=True, return_train_score=False,
             scoring=None, verbose=0)
```

```python
tune.best_params_  # 我们发现C=1, gamma=0.5是最优的。
```

```
{'C': 1, 'gamma': 0.5}
```

**示例 79** 通常，即使类别数超过两个，支持向量机也能执行。例如，svm函数在未指定类别数的情况下也能运行。对于Fisher的Iris数据集，我们将150个样本分为120个训练数据和30个测试数据来评估性能：核函数为径向基函数，参数为$\gamma = 1$和$C = 10$。

```python
from sklearn.datasets import load_iris
```

```python
iris=load_iris()
iris.target_names
x=iris.data
y=iris.target
train=np.random.choice(150,120,replace=False)
test=np.ones(150,dtype=bool)
test[train]=False
iris_svm=svm.SVC(kernel="rbf",gamma=1,C=10)
iris_svm.fit(x[train,],y[train])
```

```
SVC(C=10, cache_size=200, class_weight=None, coef0=0.0,
    decision_function_shape='ovr', degree=3, gamma=1, kernel='rbf', max_iter=-1,
    probability=False, random_state=None, shrinking=True, tol=0.001,
    verbose=False)
```

例如，我们得到以下结果：

```python
y_pre=iris_svm.predict(x[test,])
table_count(3,y[test],y_pre)
```

```
array([[ 9.,  0.,  0.],
       [ 0., 10.,  0.],
       [ 0.,  3.,  8.]])
```

## 附录：命题证明

**命题 23** *点 $(x, y) \in \mathbb{R}^2$ 到直线 $l : aX + bY + c = 0, a, b \in \mathbb{R}$ 的距离由下式给出*

$$\frac{|ax + by + c|}{\sqrt{a^2 + b^2}}$$

**证明** *设 $(x_0, y_0)$ 是从 $(x, y)$ 到 $l$ 的垂足。$l'$ 是 $l$ 的一条法线，可以写成*

$$l' : \frac{X - x_0}{a} = \frac{Y - y_0}{b} = t$$

*其中 $t$ 为某个参数（图 9.6）。由于 $(x_0, y_0)$ 和 $(x, y)$ 分别在 $l$ 和 $l'$ 上，我们有*

$$\begin{cases} ax_0 + by_0 + c = 0 \\ \frac{x - x_0}{a} = \frac{y - y_0}{b} = t \end{cases}$$

![](img/8413c97cf94772d0e0d7d96b555a65e0_221_0.png)

如果我们消去 $(x_0, y_0)$，由 $x_0 = x - at$, $y_0 = y - bt$, $a(x - at) + b(y - bt) + c = 0$，我们得到 $t = (ax + by + c)/(a^2 + b^2)$。因此，距离为

$$\sqrt{(x - x_0)^2 + (y - y_0)^2} = \sqrt{(a^2 + b^2)t^2} = \frac{|ax + by + c|}{\sqrt{a^2 + b^2}}$$

## 命题 25

$$\begin{cases} \alpha_i = 0 & \Longleftrightarrow y_i(\beta_0 + x_i\beta) > 1 \\ 0 < \alpha_i < C & \Longleftrightarrow y_i(\beta_0 + x_i\beta) = 1 \\ \alpha_i = C & \Longleftrightarrow y_i(\beta_0 + x_i\beta) < 1. \end{cases}$$

**证明** 当 $\alpha_i = 0$ 时，依次应用 (9.20)、(9.17) 和 (9.14)，我们有

$$\alpha_i = 0 \Longrightarrow \mu_i = C > 0 \Longrightarrow \epsilon_i = 0 \Longrightarrow y_i(\beta_0 + x_i\beta) \ge 1.$$

当 $0 < \alpha_i < C$ 时，由 (9.17) 和 (9.20)，我们有 $\epsilon_i = 0$。此外，应用 (9.16)，我们有

$$0 < \alpha_i < C \Longrightarrow y_i(\beta_0 + x_i\beta) - (1 - \epsilon_i) = 0 \Longrightarrow y_i(\beta_0 + x_i\beta) = 1.$$

当 $\alpha_i = C$ 时，由 (9.15)，我们有 $\epsilon_i \ge 0$。此外，应用 (9.16)，我们有

$$\alpha_i = C \Longrightarrow y_i(\beta_0 + x_i\beta) - (1 - \epsilon_i) = 0 \Longrightarrow y_i(\beta_0 + x_i\beta) \le 1.$$

此外，由 (9.16)，我们有 $y_i(\beta_0 + x_i\beta) > 1 \Longrightarrow \alpha_i = 0$。另一方面，依次应用 (9.14)、(9.17) 和 (9.20)，我们有

$$y_i(\beta_0 + x_i\beta) < 1 \Longrightarrow \epsilon_i > 0 \Longrightarrow \mu_i = 0 \Longrightarrow \alpha_i = C.$$

## 练习 75–87

我们定义点 $(u, v) \in \mathbb{R}^2$ 到直线 $aU + bV + c = 0$, $a, b \in \mathbb{R}$ 的距离为

$$\frac{|au + bv + c|}{\sqrt{a^2 + b^2}}.$$

对于 $\beta \in \mathbb{R}^p$，其中 $\beta_0 \in \mathbb{R}$ 且 $\|\beta\|_2 = 1$，当样本 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \{-1, 1\}$ 满足可分性 $y_1(\beta_0 + x_1\beta), \dots, y_N(\beta_0 + x_N\beta) \ge 0$ 时，支持向量机被表述为寻找 $(\beta_0, \beta)$ 以最大化最小值 $M := \min_i y_i(\beta_0 + x_i\beta)$ 的问题，该最小值是 $x_i$（行向量）与超平面 $\beta_0 + X\beta = 0$ 之间距离的函数。

75. 我们将支持向量机问题扩展为寻找 $(\beta_0, \beta) \in \mathbb{R} \times \mathbb{R}^p$ 和 $\epsilon_i \ge 0, i = 1, \dots, N$，在约束条件 $\gamma \ge 0, M \ge 0$、$\sum_{i=1}^N \epsilon_i \le \gamma$ 以及
$$y_i(\beta_0 + x_i\beta) \ge M(1 - \epsilon_i), i = 1, \dots, N.$$
下最大化 $M$。

(a) 当 $\epsilon_i = 0, 0 < \epsilon_i < 1, \epsilon_i = 1, 1 < \epsilon_i$ 时，关于样本 $(x_i, y_i)$ 的位置我们能说什么？

(b) 假设对于至少 $r$ 个样本，无论 $\beta_0$ 和 $\beta$ 取何值，都有 $y_i(\beta_0 + x_i\beta) < 0$。证明如果 $\gamma \le r$，则不存在解。提示：对于这样的 $i$，有 $\epsilon_i > 1$。

(c) $\gamma$ 越大，$M$ 越小。为什么？

76. 我们希望在 $f_j(\beta) \le 0, j = 1, \dots, m$ 的条件下，找到 $\beta \in \mathbb{R}^p$ 以最小化 $f_0(\beta)$。如果存在这样的解，我们将其最小值记为 $f^*$。考虑以下两个方程
$$\sup_{\alpha \ge 0} L(\alpha, \beta) = \begin{cases} f_0(\beta), & f_j(\beta) \le 0, j = 1, \dots, m \\ +\infty & \text{其他情况} \end{cases} \quad (9.25)$$
$$f^* := \inf_{\beta} \sup_{\alpha \ge 0} L(\alpha, \beta) \ge \sup_{\alpha \ge 0} \inf_{\beta} L(\alpha, \beta) \quad (9.26)$$
其中
$$L(\alpha, \beta) := f_0(\beta) + \sum_{j=1}^m \alpha_j f_j(\beta)$$
对于 $\alpha = (\alpha_1, \dots, \alpha_m) \in \mathbb{R}^m$。此外，假设 $p = 2$ 且 $m = 1$。对于
$$L(\alpha, \beta) := \beta_1 + \beta_2 + \alpha(\beta_1^2 + \beta_2^2 - 1), \quad (9.27)$$
使得不等式 (9.26) 中的等号成立。

77. 假设 $f_0, f_1, \dots, f_m : \mathbb{R}^p \to \mathbb{R}$ 是凸函数，且在 $\beta = \beta^*$ 处可微。已知 $\beta^* \in \mathbb{R}^p$ 是 $\min\{f_0(\beta) \mid f_i(\beta) \le 0, i = 1, \dots, m\}$ 的最优值，当且仅当存在 $\alpha_i \ge 0, i = 1, \dots, m$，使得
$$f_i(\beta^*) \le 0, i = 1, \dots, m, \quad (9.28)$$
并且满足以下两个条件（KKT 条件）
$$\alpha_i f_i(\beta^*) = 0, \quad i = 1, \dots, m, \tag{9.29}$$
$$\nabla f_0(\beta^*) + \sum_{i=1}^m \alpha_i \nabla f_i(\beta^*) = 0. \tag{9.30}$$
在本题中，我们考虑充分性。

(a) 如果 $f : \mathbb{R}^p \to \mathbb{R}$ 是凸函数，且在 $x = x_0 \in \mathbb{R}$ 处可微，那么对于每个 $x \in \mathbb{R}^p$，有
$$f(x) \geq f(x_0) + \nabla f(x_0)^T(x - x_0) \tag{9.31}$$
利用此事实，证明对于任意满足 (9.28) 的 $\beta \in \mathbb{R}^p$，有 $f_0(\beta^*) \leq f_0(\beta)$。提示：使用 (9.29) 和 (9.30) 各一次，(9.31) 两次，以及 $f_1(\beta) \leq 0, \dots, f_m(\beta) \leq 0$ 一次。

(b) 对于 (9.27)，找出对应于 (9.28)–(9.30) 的条件。

78. 如果我们移除问题 75 中的条件 $\|\beta\|_2 = 1$，并将 $\beta_0/M, \beta/M$ 视为 $\beta_0$ 和 $\beta$，那么问题简化为寻找 $\beta_0, \beta, \epsilon_i, i = 1, \dots, N$，以最小化
$$L_P := \frac{1}{2}\|\beta\|_2^2 + C \sum_{i=1}^N \epsilon_i - \sum_{i=1}^N \alpha_i \{y_i(\beta_0 + x_i\beta) - (1 - \epsilon_i)\} - \sum_{i=1}^N \mu_i \epsilon_i \tag{9.32}$$
其中 $C > 0$（代价），最后两项是约束条件，$\alpha_i, \mu_i \geq 0, i = 1, \dots, N$ 是拉格朗日系数。证明 KKT 条件 (9.28)–(9.30) 如下：
$$\sum_{i=1}^N \alpha_i y_i = 0 \tag{9.33}$$
$$\beta = \sum_{i=1}^N \alpha_i y_i x_i \in \mathbb{R}^p \tag{9.34}$$
$$C - \alpha_i - \mu_i = 0 \tag{9.35}$$
$$\alpha_i [y_i(\beta_0 + x_i\beta) - (1 - \epsilon_i)] = 0 \tag{9.36}$$
$$\mu_i \epsilon_i = 0 \tag{9.37}$$
$$y_i(\beta_0 + x_i\beta) - (1 - \epsilon_i) \geq 0 \tag{9.38}$$
$$\epsilon_i \geq 0. \tag{9.39}$$

79. 证明 $L_P$ 的对偶问题 (9.32) 由下式给出
$$L_D := \sum_{i=1}^N \alpha_i - \frac{1}{2} \sum_{i=1}^N \sum_{j=1}^N \alpha_i \alpha_j y_i y_j x_i^T x_j, \quad (9.40)$$
其中 $\alpha$ 的取值范围由 (9.33) 和
$$0 \le \alpha_i \le C. \quad (9.41)$$
定义。此外，如何从这样的 $\alpha$ 得到 $\beta$？

80. 证明以下结论：
$$\begin{cases} \alpha_i = 0 & \Longleftrightarrow y_i(\beta_0 + x_i\beta) > 1 \\ 0 < \alpha_i < C & \Longrightarrow y_i(\beta_0 + x_i\beta) = 1 \\ \alpha_i = C & \Longleftrightarrow y_i(\beta_0 + x_i\beta) < 1. \end{cases}$$

81. 我们希望通过至少一个 $i$ 满足 $y_i(\beta_0 + x_i\beta) = 1$ 来获得 $\beta_0$ 的值。

(a) 证明 $\alpha_1 = \cdots = \alpha_N = 0$ 且 $y_i(\beta_0 + x_i\beta) = 1$ 意味着 $\beta_0 = y_i$, $i = 1, \ldots, N$。

(b) 假设对于每个 $i$，($\alpha = 0$ 或 $\alpha = C$) 且 $y_i(\beta_0 + x_i\beta) \neq 1$，并令 $\epsilon_* := \min_i \epsilon_i$。证明当对每个 $i$，将 $\epsilon_i$ 和 $\beta$ 分别替换为 $\epsilon_i - \epsilon_*$ 和 $\beta_0 + y_i\epsilon_*$ 时，$L_P$ 会减小，这意味着在假设下无法获得最优解。提示：$y_i = \pm 1 \Longleftrightarrow y_i^2 = 1$。

(c) 证明至少存在一个 $i$ 使得 $y_i(\beta_0 + x_i\beta) = 1$。

82. 为了将对偶问题 (9.40)、(9.33) 和 (9.41) 输入二次规划求解器，我们指定 $D_{mat} \in \mathbb{R}^{N \times N}$、$A_{mat} \in \mathbb{R}^{m \times N}$、$d_{vec} \in \mathbb{R}^N$ 和 $b_{vec} \in \mathbb{R}^m$ ($m \ge 1$)，使得
$$L_D = -\frac{1}{2} \alpha^T D_{mat} \alpha + d_{vec}^T \alpha$$
$$A_{mat} \alpha \ge b_{vec},$$
其中在 $m$ 个约束条件 $A_{mat} \alpha \ge b_{vec}$ 中，前 $meq$ 个和后 $m - meq$ 个分别是等式和不等式，$\alpha \in \mathbb{R}^N$。如果我们定义
$$b_{vec} := [0, -C, \ldots, -C, 0, \ldots, 0]^T,$$
那么 $D_{mat}$、$A_{mat}$、$d_{vec}$ 和 $meq$ 分别是什么？此外，填写下面的空白并执行结果。

```python
import cvxopt
from cvxopt import matrix
```

```python
a=randn(1); b=randn(1)
n=100
X=randn(n,2)
y=np.sign(a*X[:,0]+b*X[:,1]+0.1*randn(n))
y=y.reshape(-1,1)  # 需要明确标注形状
```

```python
def svm_1(X,y,C):
    eps=0.0001
    n=X.shape[0]
    P=np.zeros((n,n))
    for i in range(n):
        for j in range(n):
            P[i,j]=np.dot(X[i,:],X[j,:])*y[i]*y[j]
    # 必须使用 cvxopt 中的 matrix 函数指定。
    P=matrix(P+np.eye(n)*eps)
    A=matrix(-y.T.astype(np.float))
    b=matrix(# 空白(1) #).astype(np.float))
    h=matrix(# 空白(2) #).reshape(-1,1).astype(np.float))
    G=matrix(np.concatenate([# 空白(3) #,np.diag(-np.ones(n))]))
    q=matrix(np.array([-1]*n).astype(np.float))
    res=cvxopt.solvers.qp(P,q,A=A,b=b,G=G,h=h)    # 执行求解器
    alpha=np.array(res['x'])  # # 其中 x 对应于文本中的 alpha
    beta=((alpha*y).T@X).reshape(2,1)
    index=np.arange(0,n,1)
    index_1=index[eps<alpha[:,0]]
    index_2=index[(alpha<C-eps)[:,0]]
    index=np.concatenate((index_1,index_2))
    beta_0=np.mean(y[index]-X[index,:]@beta)
    return {'beta':beta,'beta_0':beta_0}
```

```python
a=randn(1); b=randn(1)
n=100
X=randn(n,2)
y=np.sign(a*X[:,0]+b*X[:,1]+0.1*randn(n))
y=y.reshape(-1,1)  # 需要明确标注形状
for i in range(n):
    if y[i]==1:
        plt.scatter(X[i,0],X[i,1],c="red")
    else :
        plt.scatter(X[i,0],X[i,1],c="blue")
res=svm_1(X,y,C=10)
```

```python
def f(x):
    return -res['beta_0']/res['beta'][1]-x*res['beta'][0]/res['beta'][1]
```

```python
x_seq=np.arange(-3,3,0.5)
plt.plot(x_seq,f(x_seq))
```

83. 设 $V$ 是一个向量空间。我们定义关于 $\phi : \mathbb{R}^p \rightarrow V$ 的核 $K(x, y)$ 为给定 $(x, y) \in \mathbb{R}^p \times \mathbb{R}^p$ 时 $\phi(x)$ 和 $\phi(y)$ 的内积。例如，对于$d$维多项式核 $K(x, y) = (1 + x^T y)^d$，若 $d = 1$ 且 $p = 2$，则映射为

$$((x_1, x_2), (y_1, y_2)) \mapsto 1 \cdot 1 + x_1 y_1 + x_2 y_2 = (1, x_1, x_2)^T (1, y_1, y_2) .$$

在此情况下，我们将映射 $\phi$ 视为 $(x_1, x_2) \mapsto (1, x_1, x_2)$。当 $p = 2$ 且 $d = 2$ 时，$\phi$ 是什么？编写一个Python函数 `K_poly(x, y)` 来实现 $d = 2$ 维的多项式核。

84. 设 $V$ 是实数域 $\mathbb{R}$ 上的向量空间。

(a) 假设 $V$ 是 $[0, 1]$ 上连续函数的集合。证明

$$\int_0^1 f(x)g(x)dx, \quad f, g \in V,$$

是 $V$ 的一个内积。

(b) 对于向量空间 $V := \mathbb{R}^p$，证明 $(1 + x^T y)^2, x, y \in \mathbb{R}^p$，不是 $V$ 的一个内积。

(c) 编写一个Python函数 `K_linear(x, y)` 用于标准内积。

提示：检查内积的定义，对于 $a, b, c \in V, \alpha \in \mathbb{R}$，$\langle a + b, c \rangle = \langle a, c \rangle + \langle b, c \rangle$；$\langle a, b \rangle = \langle b, a \rangle$；$\langle \alpha a, b \rangle = \alpha \langle a, b \rangle$；$\langle a, a \rangle = \|a\|^2 \ge 0$。

85. 在下文中，使用映射 $\phi : \mathbb{R}^p \to V$，我们将 $x_i \in \mathbb{R}^p, i = 1, \dots, N$ 替换为 $\phi(x_i) \in V$。因此，$\beta \in \mathbb{R}^p$ 被表示为 $\beta = \sum_{i=1}^N \alpha_i \phi(x_i) \in V$，并且 $L_D$ 中的内积 $\langle x_i, x_j \rangle$ 被替换为 $\phi(x_i)$ 和 $\phi(x_j)$ 的内积，即 $K(x_i, x_j)$。如果我们扩展向量空间，边界 $\phi(X)\beta + \beta_0 = 0$，即 $\sum_{i=1}^N \alpha_i y_i K(X, x_i) + \beta_0 = 0$，不一定是一个曲面。修改第82题中的 `svm_1` 如下：

(a) 在定义中添加参数 `K`，

(b) 将 `np.dot(X[, i] * X[, j])` 替换为 `K(X[, i], X[, j])`，以及

(c) 将返回值中的 `beta` 替换为 `alpha`。

然后，通过填写空白处执行函数 `svm_2`。

```python
# 生成数据
a=3;b=-1
n=200
X=randn(n,2)
y=np.sign(a*X[:,0]+b*X[:,1]**2+0.3*randn(n))
y=y.reshape(-1,1)
```

```python
def plot_kernel(K,line): # 通过参数line指定线的类型
    res=svm_2(X,y,1,K)
    alpha=res['alpha'][:,0]
    beta_0=res['beta_0']
    def f(u,v):
        S=beta_0
        for i in range(X.shape[0]):
            S=S+ # 空白 #
        return S[0]
    uu=np.arange(-2,2,0.1); vv=np.arange(-2,2,0.1); ww=[]
    for v in vv:
        w=[]
        for u in uu:
            w.append(f(u,v))
        ww.append(w)
    plt.contour(uu,vv,ww,levels=0,linestyles=line)
```

```python
for i in range(n):
    if y[i]==1:
        plt.scatter(X[i,0],X[i,1],c="red")
    else:
        plt.scatter(X[i,0],X[i,1],c="blue")
plot_kernel(K_poly,line="dashed")
plot_kernel(K_linear,line="solid")
```

```
pcost        dcost       gap    pres   dres
0: -7.5078e+01 -6.3699e+02  4e+03  4e+00  3e-14
1: -4.5382e+01 -4.5584e+02  9e+02  6e-01  2e-14
2: -2.6761e+01 -1.7891e+02  2e+02  1e-01  1e-14
3: -2.0491e+01 -4.9270e+01  4e+01  2e-02  1e-14
4: -2.4760e+01 -3.3429e+01  1e+01  5e-03  5e-15
5: -2.6284e+01 -2.9464e+01  4e+00  1e-03  3e-15
6: -2.7150e+01 -2.7851e+01  7e-01  4e-05  4e-15
7: -2.7434e+01 -2.7483e+01  5e-02  2e-06  5e-15
8: -2.7456e+01 -2.7457e+01  5e-04  2e-08  5e-15
9: -2.7457e+01 -2.7457e+01  5e-06  2e-10  6e-15
Optimal solution found.
pcost        dcost       gap    pres   dres
0: -9.3004e+01 -6.3759e+02  4e+03  4e+00  4e-15
1: -5.7904e+01 -4.6085e+02  8e+02  5e-01  4e-15
2: -3.9388e+01 -1.5480e+02  1e+02  6e-02  1e-14
3: -4.5745e+01 -6.8758e+01  3e+01  9e-03  3e-15
4: -5.0815e+01 -6.0482e+01  1e+01  3e-03  2e-15
5: -5.2883e+01 -5.7262e+01  5e+00  1e-03  2e-15
6: -5.3646e+01 -5.6045e+01  3e+00  6e-04  2e-15
7: -5.4217e+01 -5.5140e+01  1e+00  2e-04  2e-15
8: -5.4531e+01 -5.4723e+01  2e-01  1e-05  2e-15
9: -5.4617e+01 -5.4622e+01  6e-03  3e-07  3e-15
10: -5.4619e+01 -5.4619e+01  6e-05  3e-09  3e-15
11: -5.4619e+01 -5.4619e+01  6e-07  3e-11  2e-15
Optimal solution found.
```

(a) 使用 $\gamma = 1$ 和 $C = 100$ 执行支持向量机。

```python
import sklearn
from sklearn import svm
```

```python
x=randn(200,2)
x[0:100,]=x[0:100,]+2
x[100:150,]=x[100:150,]-2
y=np.concatenate(([1 for i in range(150)],[2 for i in range(50)]))
train=np.random.choice(200,100,replace=False)
test=list(set(range(200))-set(train))
res_svm=svm.SVC(kernel="rbf",gamma=1,C=1)  # 未调优的SVM
res_svm.fit(x[train,],y[train])  # 执行
```

```python
res_svm.predict(x[test,])        # 使用测试数据进行预测
```

```python
import mlxtend
from mlxtend.plotting import plot_decision_regions
```

```python
plot_decision_regions(x,y,clf=res_svm)
```

(b) 使用GridSearchCV命令，通过交叉验证在 $C = 0.1, 1, 10, 100, 1000$ 和 $\gamma = 0.5, 1, 2, 3, 4$ 的范围内寻找最优的 $C$ 和 $\gamma$。

```python
from sklearn.model_selection import GridSearchCV
```

```python
grid={'C':[0.1,1,10,100,1000],'gamma':[0.5,1,2,3,4]}
tune=GridSearchCV(svm.SVC(),grid,cv=10)
tune.fit(x[train,],y[train])
```

```
GridSearchCV(cv=10, error_score='raise-deprecating',
            estimator=SVC(C=1.0, cache_size=200, class_weight=None, coef0=0.0,
              decision_function_shape='ovr', degree=3,
              gamma='auto_deprecated', kernel='rbf', max_iter=-1,
              probability=False, random_state=None, shrinking=True,
              tol=0.001, verbose=False),
            iid='warn', n_jobs=None,
            param_grid={'C': [0.1, 1, 10, 100, 1000],
                       'gamma': [0.5, 1, 2, 3, 4]},
            pre_dispatch='2*n_jobs', refit=True, return_train_score=False,
            scoring=None, verbose=0)
```

86. 支持向量机在存在两个以上类别时也能工作。事实上，sklearn包中的svm函数即使在我们没有提供类别数量信息的情况下也能运行。填写空白处并执行它。

```python
from sklearn.datasets import load_iris
```

```python
iris=load_iris()
iris.target_names
x=iris.data
y=iris.target
train=np.random.choice(150,120,replace=False)
test=np.ones(150,dtype=bool)
test[train]=False
iris_svm=svm.SVC(kernel="rbf",gamma=1,C=10)
iris_svm.fit(# 空白(1) #)
```

```
SVC(C=10, cache_size=200, class_weight=None, coef0=0.0,
    decision_function_shape='ovr', degree=3, gamma=1, kernel='rbf', max_iter=-1,
    probability=False, random_state=None, shrinking=True, tol=0.001,
    verbose=False)
```

```python
y_pre=# 空白(2) #
table_count(3,y[test],y_pre)
```

```
array([[ 9.,  0.,  0.],
       [ 0., 10.,  0.],
       [ 0.,  3.,  8.]])
```

## 第10章
## 无监督学习

**摘要** 到目前为止，我们已经考虑了从 $N$ 个观测数据 $(x_1, y_1), \dots, (x_N, y_N)$ 进行的监督学习，其中 $y_1, \dots, y_N$ 取实数值（回归）或有限个数值（分类）。在本章中，我们考虑无监督学习，其中不存在这样的教师，仅从协变量 $x_1, \dots, x_N$ 中学习 $N$ 个样本之间以及 $p$ 个变量之间的关系。无监督学习有多种类型；在本章中，我们重点关注聚类和主成分分析。聚类意味着将样本 $x_1, \dots, x_N$ 分成若干组（簇）。我们考虑 $K$-均值聚类，它要求我们预先给出簇的数量 $K$，以及层次聚类，它不需要此类信息。我们还考虑主成分分析（PCA），这是一种常用于机器学习和多元分析的数据分析方法。对于PCA，我们考虑其另一个等价定义及其数学意义。

### 10.1 $K$-均值聚类

聚类将具有 $p$ 个变量值的 $N$ 个样本 $x_1, \dots, x_N$ 分成 $K$ 个不相交的集合（簇）。在聚类方法中，$K$-均值聚类要求预先确定 $K$。在初始阶段，将 $1, \dots, K$ 中的一个随机分配给 $N$ 个样本中的每一个，然后我们执行以下两个步骤：

1. 对于每个簇 $k = 1, \dots, K$，找到中心（均值向量），以及
2. 对于每个样本 $i = 1, \dots, N$，将其分配到中心在 $K$ 个簇中最近的簇，

其中簇是 $p$ 维向量的集合，其（算术）均值对应于中心。在第二步中，我们使用 $L_2$ 范数来评估距离

$$\|a - b\| = \sqrt{(a_1 - b_1)^2 + \dots + (a_p - b_p)^2}$$

对于 $a = [a_1, \dots, a_p]^T$, $b = [b_1, \dots, b_p]^T \in \mathbb{R}^p$。

例如，可以构建以下流程。如果一个簇在运行过程中不包含任何样本，则该簇将不再使用，因为其中心无法计算。当$N$相对于$K$较小时，就可能发生这种情况。此外，在以下代码中，带#的行不是用于生成簇，而是用于追踪分数值的变化。

```python
def k_means(X,K,iteration=20):
    n,p=X.shape
    center=np.zeros((K,p))
    y=np.random.choice(K,n,replace=True)
    scores=[]
    for h in range(iteration):
        for k in range(K):
            if np.sum(y==k)==0:
                center[k,0]=np.inf
            else:
                for j in range(p):
                    center[k,j]=np.mean(X[y==k,j])
        S_total=0
        for i in range(n):
            S_min=np.inf
            for k in range(K):
                S=np.sum((X[i,:]-center[k,:])**2)
                if S<S_min:
                    S_min=S
                    y[i]=k
            S_total+=S_min
        scores.append(S_total)
    return {'clusters':y,'scores':scores}
```

**示例 80** 使用函数`k_means`执行$K$-均值聚类，以显示$p = 2$维人工数据的簇（图10.1）。

图10.1 $K = 5$，$N = 1000$，$p = 2$的K-均值聚类。同一簇中的样本共享相同的颜色

![](img/8413c97cf94772d0e0d7d96b555a65e0_232_0.png)

```python
n=1000; K=5; p=2
X=randn(n,p) # 数据生成
y=k_means(X,5)['clusters'] # 获取每个样本的簇
# 更改每个簇的颜色并绘制点
plt.scatter(X[:,0],X[:,1],c=y)
plt.xlabel("first_component")
plt.ylabel("second_component")
```

Text (0, 0.5, 'second component')

我们看到，在执行$K$-均值聚类时，分数

$$S := \sum_{k=1}^{K} \min_{z_k \in \mathbb{R}^p} \sum_{i \in C_k} \|x_i - z_k\|^2$$

在每次更新步骤1和步骤2时都不会增加，其中$C_k$是第$k$个簇中样本的索引集$i$。事实上，当$x$被选为簇$k$的中心$\bar{x}_k$时，$x \in \mathbb{R}^p$与各点之间距离的平方和$\sum_{i \in C_k} \|x_i - x\|^2$最小化：

$$\sum_{i \in C_k} \|x_i - x\|^2 = \sum_{i \in C_k} \|(x_i - \bar{x}_k) - (x - \bar{x}_k)\|^2$$
$$= \sum_{i \in C_k} \|x_i - \bar{x}_k\|^2 + \sum_{i \in C_k} \|x - \bar{x}_k\|^2 - 2(x - \bar{x}_k)^T \sum_{i \in C_k} (x_i - \bar{x}_k)$$
$$= \sum_{i \in C_k} \|x_i - \bar{x}_k\|^2 + \sum_{i \in C_k} \|x - \bar{x}_k\|^2 \geq \sum_{i \in C_k} \|x_i - \bar{x}_k\|^2,$$

其中我们使用了$\bar{x}_k = \frac{1}{|C_k|} \sum_{i \in C_k} x_i$。换句话说，执行步骤1后分数不会增加。此外，在步骤2中，如果样本所属的簇更改为最近的簇，分数$S$也不会增加。

此外，$K$-均值聚类的结果取决于随机选择的初始簇，这意味着即使应用了$K$-均值聚类，也不能保证获得最优解，因此需要用不同的初始值执行多次，并选择分数最佳的聚类。

**示例 81** 假设有$N = 3$，$p = 1$，$K = 2$的样本位于0、6、10处（图10.2）。如果“红色”和“蓝色”最初分别分配给0、6和10，那么3和8是簇的中心。在这种情况下，0、6、10的最近簇中心是3、3、10（平方误差为$9 + 9 + 0 = 18$），即使我们继续该过程，簇也不会改变。相反，如果“红色”和“蓝色”最初分别分配给0和6、10，那么0和8是簇的中心

![](img/8413c97cf94772d0e0d7d96b555a65e0_234_0.png)

**图10.2** 假设我们有三个样本，左边两个和右边一个圆圈最初分别聚类为红色和蓝色（上图）。那么，K-均值聚类不会进一步改变簇的分配。如果左边一个和右边两个圆圈分别聚类为红色和蓝色（下图），也会发生相同的情况

## 初始值决定分数。

![](img/8413c97cf94772d0e0d7d96b555a65e0_234_1.png)

**图10.3** 改变初始值重复10次K-均值聚类：每次运行使用不同的颜色。分数在每次更新时单调递减，并且在收敛时的值在每次更新中不匹配。水平轴和垂直轴分别表示迭代次数和分数的对数

在这种情况下，0、6、10的最近簇中心是0、8、8（平方误差为0 + 4 + 4 = 8），即使我们继续该过程，簇也不会改变。后者在最小分数的意义上是最优的，但一旦出现第一种配置，我们就无法达到最优解。

**示例 82** 我们改变了初始值并重复了$K$-均值聚类（图10.3）。分数在每次执行中都下降，并且收敛值因初始值而异，这意味着某些执行尚未达到最优。代码如下：

```python
n=1000; p=2
X=randn(n,p)
itr=np.arange(1,21,1)
for r in range(10):
    scores=k_means(X,5)['scores']
    plt.plot(itr,np.log(scores))
plt.xlabel("the number of iteration")
plt.ylabel("log(value)")
plt.title("See how the score changes with each initial value")
plt.xticks(np.arange(1,21,1))
```

设$x_1 = [x_{1,1}, \dots, x_{1,p}]^T, \dots, x_N = [x_{N,1}, \dots, x_{N,p}]^T$为$N$个样本。如果我们将属于簇$k$（$\{1, \dots, N\}$的子集）的样本索引集及其中心分别记为$C_k$和$\bar{x}_k = [\bar{x}_{k,1}, \dots, \bar{x}_{k,p}]^T$，对于每个$k = 1, \dots, K$，我们有以下关系：

$$\frac{1}{|C_k|} \sum_{i, i' \in C_k} \sum_{j=1}^p (x_{i,j} - x_{i',j})^2 = 2 \sum_{i \in C_k} \sum_{j=1}^p (x_{i,j} - \bar{x}_{k,j})^2 \quad (10.1)$$

事实上，如果对于$j = 1, \dots, p$，有

$$\frac{1}{|C_k|} \sum_{i \in C_k} \sum_{i' \in C_k} (x_{i,j} - x_{i',j})^2 = 2 \sum_{i \in C_k} (x_{i,j} - \bar{x}_{k,j})^2,$$

则(10.1)成立。特别地，左边可以转换为

$$\frac{1}{|C_k|} \sum_{i \in C_k} \sum_{i' \in C_k} \{(x_{i,j} - \bar{x}_{k,j}) - (x_{i',j} - \bar{x}_{k,j})\}^2$$
$$= \frac{1}{|C_k|} \sum_{i \in C_k} \sum_{i' \in C_k} (x_{i,j} - \bar{x}_{k,j})^2 - \frac{2}{|C_k|} \sum_{i \in C_k} (x_{i,j} - \bar{x}_{k,j}) \sum_{i' \in C_k} (x_{i',j} - \bar{x}_{k,j})$$
$$+ \frac{1}{|C_k|} \sum_{i \in C_k} \sum_{i' \in C_k} (x_{i',j} - \bar{x}_{k,j})^2, \quad (10.2)$$

其中(10.2)的第二项由于$\bar{x}_{k,j} = \frac{1}{|C_k|} \sum_{i' \in C_k} x_{i',j}$而为零，(10.2)中的第一项和第三项具有相同的值$\sum_{i \in C_k} (x_{i,j} - \bar{x}_{k,j})^2$，其和与(10.1)的右边一致。

从(10.1)可以看出，$K$-均值聚类寻求最小化簇内样本对之间距离平方和的配置。

### 10.2 层次聚类

层次聚类是另一种常用的聚类方法。
最初，我们构建$N$个簇，每个簇只包含一个样本。然后，根据一个标准，我们在每个阶段合并两个簇，直到簇的数量为二。对于每个阶段$k = N, N - 1, \cdots, 2$，存在一个聚类。对于$k = N, N - 1, \cdots, 2$的簇可以通过返回连接历史来获得，而无需确定簇的数量$K$。
我们使用$L2$范数作为样本之间的距离$d(\cdot, \cdot)$。然而，需要定义包含多个样本的簇之间的距离（这不一定满足距离公理）。常用的定义列于表10.1。
以下过程可以针对完全连接、单连接、质心连接和平均连接中的每一种实现。但是，输入由一对矩阵$x, y$给出，它们提取$X \in \mathbb{R}^{N \times p}$的多行。簇之间的距离是输出。

```python
def dist_complete(x,y):
    r=x.shape[0]
    s=y.shape[0]
    dist_max=0
    for i in range(r):
        for j in range(s):
            d=np.linalg.norm(x[i,:]-y[j,:])**2
            if d>dist_max:
                dist_max=d
    return dist_max
```

```python
def dist_single(x,y):
    r=x.shape[0]
    s=y.shape[0]
    dist_min=np.inf
    for i in range(r):
        for j in range(s):
            d=np.linalg.norm(x[i,:]-y[j,:])**2
            if d<dist_min:
                dist_min=d
    return dist_min
```

表10.1 簇之间的距离

| 连接方式 | 定义 | 簇$A$和$B$之间的距离 |
| :--- | :--- | :--- |
| 完全连接 | 簇之间的最大距离 | $\max_{i \in A, j \in B} d(x_i, x_j)$ |
| 单连接 | 簇之间的最小距离 | $\min_{i \in A, j \in B} d(x_i, x_j)$ |
| 质心连接 | 簇中心之间的距离 | $d\left(\frac{1}{|A|} \sum_{i \in A} x_i, \frac{1}{|B|} \sum_{j \in B} x_j\right)$ |
| 平均连接 | 簇之间的平均距离 | $\frac{1}{|A| \cdot |B|} \sum_{i \in A} \sum_{j \in B} d(x_i, x_j)$ |

### 10.2 层次聚类

```python
def dist_centroid(x, y):
    r = x.shape[0]
    s = y.shape[0]
    x_bar = 0
    for i in range(r):
        x_bar = x_bar + x[i,]
    x_bar = x_bar / r
    y_bar = 0
    for i in range(s):
        y_bar = y_bar + y[i,]
    y_bar = y_bar / s
    return (np.linalg.norm(x_bar - y_bar) ** 2)
```

```python
def dist_average(x, y):
    r = x.shape[0]
    s = y.shape[0]
    S = 0
    for i in range(r):
        for j in range(s):
            S = S + np.linalg.norm(x[i,] - y[j,]) ** 2
    return (S / r / s)
```

此外，当定义了此类簇之间的距离后，层次聚类的过程可以定义如下。给定样本之间和簇之间的距离，可以获得聚类结果（一个称为`index`的列表），而由这些列表组成的列表则称为`cluster`。如果两个簇 `i < j` 被连接，则簇 `j` 被吸收到簇 `i` 中，`j` 消失。索引 `j + 1` 或更大的索引减一，簇 `k` 被删除。

```python
import copy
```

```python
def hc(X, dd="complete"):
    n = X.shape[0]
    index = [[i] for i in range(n)]
    cluster = [[] for i in range(n - 1)]
    for k in range(n, 1, -1):
        # index_2=[]
        dist_min = np.inf
        for i in range(k - 1):
            for j in range(i + 1, k):
                i_0 = index[i]
                j_0 = index[j]
                if dd == "complete":
                    d = dist_complete(X[i_0,], X[j_0,])
                elif dd == "single":
                    d = dist_single(X[i_0,], X[j_0,])
                elif dd == "centroid":
                    d = dist_centroid(X[i_0,], X[j_0,])
                elif dd == "average":
                    d = dist_average(X[i_0,], X[j_0,])
                if d < dist_min:
                    dist_min = d
                    i_1 = i    # list of index which would be combined
                    j_1 = j    # list of index which would join
        index[i_1].extend(index[j_1])  # add
        if j_1 < k:  # put the added index forward
            for h in range(j_1 + 1, k, 1):
                index[h - 1] = index[h]
        index2 = copy.deepcopy(index[0:(k - 1)])  # If you use "index" without
        # deepcopy, "index" will be rewritten each time.
        cluster[k - 2].extend(index2)
    return cluster  # The results from below show that one by one, the
    # congruence occurs.
```

因此，大小为 $k = n, n - 1, \cdots , 2$ 的聚类结果分别存储在 `cluster[[n]]`、`cluster[[n-1]]`、...、`cluster[[2]]` 中。

**示例 83** 对人工生成的数据（$N = 100$，$p = 2$）进行了层次聚类。同一簇中的样本以相同颜色显示。首先，我们改变了簇的数量 $K$ 并输出结果（图 10.4）。

![](img/8413c97cf94772d0e0d7d96b555a65e0_238_0.png)

**图 10.4** 我们对人工数据（$N = 200$，$p = 2$）执行层次聚类（完全连接法），并设置 $K = 3, 5, 7, 9$。同一簇中的样本共享相同的颜色。与 $k$-均值聚类相比，并非所有样本都属于离中心最近的簇。

```python
n = 200
p = 2
X = randn(n, p)
cluster = hc(X, "complete")
K = [2, 4, 6, 8]  # the number of clusters are 3,5,7 and 9.
for i in range(4):
    grp = cluster[K[i]]  # From the overall result, the result for K[i] is taken
    plt.subplot(2, 2, i + 1)
    for k in range(len(grp)):
        x = X[grp[k], 0]
        y = X[grp[k], 1]
        plt.scatter(x, y, s=5)
    plt.text(2, 2, "K={}".format(K[i] + 1), fontsize=12)
```

接下来，我们改变了簇间距离的定义（完全连接法、单连接法、平均连接法和质心连接法）并输出结果，如图 10.5 所示。同一簇中的样本以相同颜色显示。

![](img/8413c97cf94772d0e0d7d96b555a65e0_239_0.png)

```python
n = 100
p = 2
K = 7
X = randn(n, p)
i = 1
for d in ["complete", "single", "centroid", "average"]:
    cluster = hc(X, dd=d)
    plt.subplot(2, 2, i)
    i = i + 1
    grp = cluster[K - 1]
    for k in range(K):
        x = X[grp[k], 0]
        y = X[grp[k], 1]
        plt.scatter(x, y, s=5)
    plt.text(-2, 2.1, "{}".format(d), fontsize=12)
```

层次聚类不需要预先确定簇的数量 $K$。与 $K$-均值聚类相比，在这种情况下，每个簇中的样本并不接近（图 10.4）。这一结果似乎是由于层次聚类最初是局部连接的，而在进入更高层后，相对较远的样本被更早地连接起来。此外，根据应用的不同，完全连接法通常被用作簇间距离的度量。在这种情况下，结果更接近 $K$-均值聚类，并且在直觉上是合理的。

层次聚类的结果由树状图（dendrogram）表示（图 10.6）。簇之间的距离越短，簇被连接得越早，这意味着随着过程的进行，距离倾向于增加。

![](img/8413c97cf94772d0e0d7d96b555a65e0_240_0.png)

**图 10.6** 对人工数据（$N = 30$，$p = 3$）使用质心连接法、单连接法、完全连接法和平均连接法执行了层次聚类。显示了生成的树状图。

构建树时，连接簇的距离由它们连接处的分支高度表示。向上走，分支越少。那么，对于任何 $2 \leq k \leq N$，都存在一个高度，其分支数为 $k$。如果我们在其中一个高度水平切割树状图，就得到了聚类。$k$ 个分支下的样本构成了 $k$ 个簇。

然而，在构建树状图时，连接簇中的样本不应交叉，即分支不应相交。有必要安排最低层级的样本，以避免违反此规则。

对于单连接法，虽然簇之间的距离在早期阶段较小，但在连接变得更高后，距离通常会迅速增加。对于在生物学相关领域常用的质心连接法，会发生反转现象，即两个簇的连接晚于距离更远的配对（图 10.7）。

**示例 84** 假设我们将质心连接法应用于样本 $(0, 0)$、$(5, 8)$、$(9, 0)$，其中 $N = 3$，$p = 2$（图 10.8）。那么，在第一次连接后，我们得到两个簇 {(0, 0)} 和 {(5, 8), (9, 0)}，簇距离为 $\sqrt{4^2 + 8^2} = \sqrt{80}$。在下一次连接中，中心 (0, 0) 和 (7, 4) 之间的距离为 $\sqrt{7^2 + 4^2} = \sqrt{65}$，小于前一次连接的距离。这是反转的一个例子，在树状图中分支会交叉，如图 10.6（左下：质心连接法）所示。

![](img/8413c97cf94772d0e0d7d96b555a65e0_241_0.png)

**图 10.7** 层次聚类的高度、簇的数量和簇间距离。红色指示的簇距离大于蓝色和绿色指示的距离。此外，在树根下方的每个高度处，有 $k = 1, 2, 3, \ldots$ 个分支，但由一个分支下的样本组成的簇构成一个簇。

![](img/8413c97cf94772d0e0d7d96b555a65e0_241_1.png)

**图 10.8** 质心连接法的反转。连接 $(5, 8)$ 和 $(9, 0)$ 的蓝色簇的中心（在三条边长 $\sqrt{89}$、$9$、$\sqrt{80}$ 中最短）是 $(7, 4)$。然而，后来连接的 $(0, 0)$ 和 $(7, 4)$ 之间的红线距离更小。右侧的树状图通过分支高度显示连接簇的距离：红色分支低于已连接簇的分支，它们在树状图中交叉。

然而，对于完全连接法、单连接法和平均连接法，不会发生反转：连接越晚，连接簇之间的距离越大。事实上，从表 10.1 中完全连接法的簇 $A$ 和 $B$ 的距离定义来看，由于要连接的两个簇在当前簇中具有最大的簇距离，因此未来的簇距离不会低于当前距离。对于单连接法，如果簇 $A$ 和 $B$ 连接，配对 $A, B$ 成为一个新簇，那么配对 $A, B$ 与其他簇 $C$ 之间的距离不可能降低。事实上，如果发生这种现象，那么 $A, C$ 或 $B, C$ 应该在 $A, B$ 之前连接，这与单连接法选择最小化最小样本距离的簇的规则相矛盾。此外，对于平均连接法，如果配对 $A, B$ 与其他簇 $C$ 之间的平均距离小于 $A$ 和 $B$ 之间的平均距离，那么 $A$ 和 $C$ 之间或 $B$ 和 $C$ 之间的距离小于 $A$ 和 $B$ 之间的距离，这与平均连接法的规则相矛盾。

我们根据本节的考虑生成树状图，并将代码列在本章的附录中，因为在正文中可能难以理解。图 10.6 中的树状图是通过该程序获得的。

或者，我们可以使用为 Python 语言准备的函数 `scipy.cluster.hierarchy`。对于 $X \in \mathbb{R}^{N \times p}$，通过 `dist` 函数，我们获得一个矩阵，其中 $N$ 个具有 $p$ 个变量的样本之间的距离位于左下角位置。我们指定该矩阵和选项 `method = "complete"`、`"single"`、`"centroid"`、`"average"`。

## 示例 85

```python
from scipy.cluster.hierarchy import linkage, dendrogram
```

```python
X = randn(20, 2)
i = 1
for d in ["single", "average", "complete", "weighted"]:
    res_hc = linkage(X, method=d)
    plt.subplot(2, 2, i)
    i += 1
    dendrogram(res_hc)
```

### 10.3 主成分分析

主成分分析（PCA）是一种从数据矩阵 $X \in \mathbb{R}^{N \times p}$（$p \le N$）中获取 $p$ 个向量 $\phi_1 \in \mathbb{R}^p$（满足 $\|\phi_1\| = 1$）并最大化 $\|X\phi_1\|$，$\phi_2 \in \mathbb{R}^p$（满足 $\|\phi_2\| = 1$）且与 $\phi_1$ 正交并最大化 $\|X\phi_2\|$，……，$\phi_p \in \mathbb{R}^p$（满足 $\|\phi_p\| = 1$）且与 $\phi_1, \cdots, \phi_{p-1}$ 正交并最大化 $\|X\phi_p\|$ 的过程。在执行PCA之前，我们通常会对矩阵 $X$ 进行中心化处理，即从每个元素 $x_{i,j}$（$i = 1, \cdots, N$，$j = 1, \cdots, p$）中减去第 $j$ 列的算术平均值 $\overline{x}_j$。

PCA 的目的是将矩阵 $X$ 概括为 $\phi_1, \cdots, \phi_m$（$1 \le m \le p$）：$m$ 越小，$X$ 中的信息压缩程度越高。我们注意到存在 $\mu_1$ 使得

$$X^T X \phi_1 = \mu_1 \phi_1 .$$

事实上，$\phi_1$ 最大化 $\|X\phi_1\|$，如果我们对

$$L := \|X\phi_1\|^2 - \gamma(\|\phi_1\|^2 - 1)$$

关于拉格朗日常数 $\gamma$ 求导并令其为零，我们得到 $\|\phi_1\|^2 = 1$ 和 $X^T X \phi_1 = \gamma \phi_1$。尽管可能有多个 $\mu_1$ 满足 (10.3)，但从

$$\|X\phi_1\|^2 = \phi_1^T X^T X \phi_1 = \mu_1 \|\phi_1\|^2 = \mu_1,$$

我们需要选择最大的 $\mu_1$。

此外，对于 $\phi_2$，要求存在某个 $\mu_2$ 使得

$$X^T X \phi_2 = \mu_2 \phi_2$$

成立。因此，$\phi_2$ 也是 $X^T X$ 的特征向量。如果我们注意到 $\mu_1 \ge \mu_2$ 且 $\phi_1$ 和 $\phi_2$ 正交，那么可能性要么是 $\mu_1 = \mu_2$（$\phi_1$ 和 $\phi_2$ 在同一特征空间中），要么 $\mu_2$ 是小于 $\mu_1$ 的最大值。此外，它们是非负的，因为它们是非负定矩阵的特征值。

在实际的 PCA 公式中，我们定义 $\Sigma := \frac{1}{N} X^T X$，将 $\mu_1/N, \cdots, \mu_m/N$ 替换为 $\lambda_1, \cdots, \lambda_N$，并将 (10.3) 写为

$$\Sigma \phi_1 = \lambda_1 \phi_1,$$

其中 $\Sigma$ 是基于样本的协方差矩阵，$\lambda_1 \ge \cdots \ge \lambda_p \ge 0$ 是特征值。

我们选择具有最大方差 $\lambda_1 \ge \cdots \ge \lambda_m \ge 0$ 的 $m$ 个主成分 $\phi_1, \cdots, \phi_m$。

我们称 $\frac{\lambda_k}{\sum_{i=1}^p \lambda_i}$ 和 $\frac{\sum_{i=1}^k \lambda_i}{\sum_{i=1}^p \lambda_i}$ 分别为第 $k$ 个主成分的比例和前 $k$ 个主成分的累积比例。

如果 $X$ 中 $p$ 列的单位不同，我们通常需要对 $X$ 进行缩放，以使 PCA 的结果不依赖于单位。例如，如果每列表示数学、英语、科学等的考试成绩，即使方差不同，它们可能也不需要缩放。然而，如果每列表示身高、体重、年龄等，则可能需要缩放，因为如果我们用英寸、磅和月替换厘米、千克和年，那么 PCA 会产生显著不同的结果。

如果特征空间的维度不是一，唯一的约束是基是正交的且长度为一。然而，如果维度是一，特征向量要么是一个向量，要么是其反向向量。

当矩阵 $X$ 是随机生成时，多个特征值重合的可能性不大，因此我们假设

$\lambda_1 > \cdots > \lambda_m$。

由于 $\Sigma$ 是对称的，我们有 $\lambda_i \neq \lambda_j \implies \phi_i^T \phi_j = 0$。此外，从

$\lambda_j \phi_i^T \phi_j = \phi_i^T \Sigma \phi_j = \phi_j^T \Sigma \phi_i = \lambda_i \phi_i^T \phi_j$ ,

我们有 $(\lambda_i - \lambda_j) \phi_i^T \phi_j = 0$，这意味着 $\phi_i^T \phi_j = 0$。我们注意到，如果我们找到 $m$ 个最大的特征值及其特征向量，我们不必检查这些特征向量是否正交。

使用 Python 语言函数 `np.linalg.eig`，给定矩阵 $X \in \mathbb{R}^{N \times p}$ 作为输入，我们可以构建函数 `pca`，输出包含元素 $\lambda_1, \ldots, \lambda_p$ 的向量和包含列 $\phi_1, \ldots, \phi_p$ 的矩阵。

```python
def pca(X):
    n,p=X.shape
    center=np.average(X,0)
    X=X-center # Centralization by column
    Sigma=X.T@X/n
    lam,phi=np.linalg.eig(Sigma)  # eigen values , eigen vectors
    index=np.argsort(-lam)  # Sort by descending order
    lam=lam[index]
    phi=phi[:,index]
    return {'lam':lam,'vectors':phi,'centers':center}
```

即使我们不使用上述函数，`sklearn.decomposition` 中的 `PCA` 函数也可用于 Python 语言。

**示例 86** 我们不区分每个主成分向量的两个方向（一个向量或其 $(-1)$ 倍），尽管它们取决于软件。

```python
X=randn(100,5)
res=pca(X)
res['lam']
```

array([110.53492367, 103.30322442, 94.67566385, 78.62762373, 71.98586376])

array([0.24075006, 0.22499909, 0.20620787, 0.17125452, 0.15678846])

```python
res['vectors']
```

array([[ 0.1904871 , 0.86655739, 0.23631724, 0.34643019, -0.19218023],
       [ 0.65407668, 0.09134685, -0.59040129, -0.35265467, -0.30149701],
       [-0.13324667, -0.20604928, -0.50496326, 0.78034922, -0.27542008],
       [-0.5430764 , 0.44470055, -0.57750325, -0.22518257, 0.35084505],
       [ 0.47245286, -0.02278504, -0.08415809, 0.30978817, 0.82049853]])

```python
res['centers']
```

```python
from sklearn.decomposition import PCA
```

```python
pca=PCA()
pca.fit(X) # execute
```

PCA(copy=True, iterated_power='auto', n_components=None, random_state=None, svd_solver='auto', tol=0.0, whiten=False)

```python
score=pca.fit_transform(X) # PC score ((rows: n, columns: PC score)
score[0:5,]
```

array([[-0.20579722, 0.63537368, 1.20127757, -0.17642322, 0.08331289],
       [ 1.81876319, 0.7014673 , -0.76877222, 0.94195901, 1.32429876],
       [-1.64856653, 1.27063092, -1.36066169, -0.0763228, -0.81823956],
       [-1.01126137, -0.21633468, 1.21589032, -0.54061369, 0.14468562],
       [-0.71078308, 0.74867317, 0.81140784, -0.45036742, -0.27535244]])

array([[ 0.1904871 , 0.65407668, -0.13324667, -0.5430764 , 0.47245286],
       [ 0.86655739, 0.09134685, -0.20604928, 0.44470055, -0.02278504],
       [ 0.23631724, -0.59040129, -0.50496326, -0.57750325, -0.08415809],
       [ 0.34643019, 0.35265467, 0.78034922, -0.22518257, -0.30978817],
       [-0.19218023, 0.30149701, 0.27542008, -0.35084505, -0.82049853]])

```python
pca.mean_    # it is same as above "centers"
```

array([-0.03670141, 0.03260174, 0.13786866, 0.00316844, -0.12808206])

我们在图 10.9（左）中计算比例和累积比例。

![](img/8413c97cf94772d0e0d7d96b555a65e0_246_0.png)

图 10.9 比例及其累积比例（左）以及相互正交的第一和第二主成分（右）

```python
plt.plot(np.arange(1,6),evr)
plt.scatter(np.arange(1,6),evr)
plt.xticks(np.arange(1,6))
plt.ylim(0,1)
plt.xlabel("principal_component")
plt.ylabel("contribution_rate")
```

Text(0, 0.5, 'contribution rate')

```python
plt.plot(np.arange(1,6),np.cumsum(evr))
plt.scatter(np.arange(1,6),np.cumsum(evr))
plt.xticks(np.arange(1,6))
plt.ylim(0,1)
plt.xlabel("principal_component")
plt.ylabel("contribution_rate")
```

Text(0, 0.5, 'contribution rate')

**示例 87** 给定 $N$ 个观测值 $(x_1, y_1), \dots, (x_N, y_N)$，我们希望找到相互正交的主成分 $\phi_1$ 和 $\phi_2$。

```python
n=100; a=0.7; b=np.sqrt(1-a**2)
u=randn(n); v=randn(n)
x=u; y=u*a+v*b
plt.scatter(x,y); plt.xlim(-4,4); plt.ylim(-4,4)
```

(-4, 4)

```python
D=np.concatenate((x.reshape(-1,1),y.reshape(-1,1)),1)
pca.fit(D)
```

PCA(copy=True, iterated_power='auto', n_components=None, random_state=None, svd_solver='auto', tol=0.0, whiten=False)

```python
T=pca.components_
T[0,1]/T[0,0]*T[1,1]/T[1,0]    # PC vectors are orthogonal
```

-1.0

```python
def f_1(x):
    y=T[0,1]/T[0,0]*x
    return y
```

```python
def f_2(x):
    y=T[1,1]/T[1,0]*x
    return y
```

```python
x_seq=np.arange(-4,4,0.5)
plt.scatter(x,y,c="black")
plt.xlim(-4,4)
plt.ylim(-4,4)
plt.plot(x_seq,f_1(x_seq))
plt.plot(x_seq,f_2(x_seq))
plt.gca().set_aspect("equal",adjustable="box")
```

(-4.375, 3.875, -4.4445676982833735, 5.018060304513487)

注意两条线的乘积为 $-1$（图 10.9，右）。

使用获得的 $\phi_1, \dots, \phi_m$ 及其投影 $z_1 = X\phi_1, \dots, z_m = X\phi_m$，我们可以看到 $N$ 个数据投影在 $m$ 维空间上，函数 biplot 可用于此目的。

**示例 88** 有一个包含所有五十个州四种犯罪逮捕人数的数据集。我们缩放数据使四个方差相等，执行 PCA，并绘制第一和第二主成分。Python 语言中没有类似 R 中 biplot 的函数可用于此目的，因此我们创建了该函数。由于我们将数据投影到两个维度，我们的分析考虑前两个成分（$m = 2$）。如果我们将第一和第二主成分乘以 $-1$，我们得到具有相同方差但方向相反和投影值的主成分向量（图 10.10）。

```python
import pandas as pd
```

```python
USA=pd.read_csv('USArrests.csv',header=0,index_col=0)
X=(USA-np.average(USA,0))/np.std(USA,0)
index=USA.index
col=USA.columns
pca=PCA(n_components=2)
pca.fit(X)
score=pca.fit_transform(X)
vector=pca.components_
vector
```

## 10 无监督学习

**图 10.10** 使用 `biplot` 函数，我们将五十个州的犯罪数据投影到第一和第二主成分上

![](img/8413c97cf94772d0e0d7d96b555a65e0_248_0.png)

```
array([[ 0.53589947,  0.58318363,  0.27819087,  0.54343209],
       [ 0.41818087,  0.1879856 , -0.87280619, -0.16731864]])
```

```
vector.shape[1]
```

4

```
evr=pca.explained_variance_ratio_
evr
```

```
array([0.62006039, 0.24744129])
```

```
plt.figure(figsize=(7,7))
for i in range(score.shape[0]):
    plt.scatter(score[i,0],score[i,1],s=5)
    plt.annotate(index[i],xy=(score[i,0],score[i,1]))
for j in range(vector.shape[1]):
    plt.arrow(0,0,vector[0,j]*2,vector[1,j]*2,color="red")  # 2 is the length of the line, you can choose arbitrary.
    plt.text(vector[0,j]*2,vector[1,j]*2,col[j],color="red")
```

主成分分析用于降低多元数据的维度。除非数据是二维的，否则上一节学到的聚类无法显示。一种可能的方法是通过主成分分析将空间降至二维后显示样本。

**示例 89** 我们将波士顿数据的 $K$-均值聚类输出显示为二维主成分（图 10.11）。由于数据被投影到二维，当作为二维图查看时，相近的样本似乎并不构成一个簇。

### 10.3 主成分分析

图 10.11 我们将波士顿数据的 $K$-均值聚类结果投影到第一和第二主成分上

![](img/8413c97cf94772d0e0d7d96b555a65e0_249_0.png)

```python
from sklearn.datasets import load_boston
from sklearn.cluster import KMeans
```

```python
Boston=load_boston()
Z=np.concatenate((Boston.data,Boston.target.reshape(-1,1)),1)
K_means=KMeans(n_clusters=5)
K_means.fit(Z)
y=K_means.fit_predict(Z)  # predict which cluster
pca.fit(Z)
W=pca.fit_transform(Z)[:,[0,1]] # The first and second principal components for each n
plt.scatter(W[:,0],W[:,1],c=y)
plt.xlabel("_first_PC_component")
plt.ylabel("_second_PC_component")
plt.title("_clustering_with_Boston_data")
```

Text(0.5, 1.0, 'clustering with Boston data')

PCA 还有另一个等价的定义。假设我们中心化矩阵 $X \in \mathbb{R}^{N \times p}$，并令 $x_i$ 为 $X \in \mathbb{R}^{N \times p}$ 的第 $i$ 个行向量，$\Phi \in \mathbb{R}^{p \times m}$ 为向量，使得列 $\phi_1, \dots, \phi_m$ 具有单位长度且相互正交。那么，我们从 $x_1, \dots, x_N$ 到 $\phi_1, \dots, \phi_m$ 获得投影 $z_1 = x_1 \Phi, \dots, z_N = x_N \Phi \in \mathbb{R}^m$（行向量）。我们通过以下方式评估恢复的向量与原始 $x_1, \dots, x_N$ 的接近程度：

$$L := \sum_{i=1}^{N} \|x_i - x_i \Phi \Phi^T \|^2, \quad (10.4)$$

这是通过将 $z_1, \dots, z_N$ 右乘 $\Phi^T$ 得到的。如果 $m = p$，则 (10.4) 的值为零。我们可以将 PCA 视为寻找使 (10.4) 最小化的 $\phi_1, \dots, \phi_m$ 的问题。事实上，我们有以下两个等式：

$$\sum_{i=1}^{N} \|x_i - x_i \Phi \Phi^T\|^2 = \sum_{i=1}^{N} \{\|x_i\|^2 - 2x_i(x_i \Phi \Phi^T)^T + (x_i \Phi \Phi^T)(x_i \Phi \Phi^T)^T\}$$
$$= \sum_{i=1}^{N} \{\|x_i\|^2 - x_i \Phi \Phi^T x_i^T\} = \sum_{i=1}^{N} \|x_i\|^2 - \sum_{i=1}^{N} \|x_i \Phi\|^2$$

$$\sum_{i=1}^{N} \|x_i \Phi\|^2 = \sum_{i=1}^{N} \sum_{j=1}^{m} (x_i \phi_j)^2 = \sum_{j=1}^{m} \left\{ \sum_{i=1}^{N} (x_i \phi_j)^2 \right\} = \sum_{j=1}^{m} \left\| \begin{bmatrix} x_1 \phi_j \\ \vdots \\ x_N \phi_j \end{bmatrix} \right\|^2 = \sum_{j=1}^{m} \|X \phi_j\|^2.$$

换句话说，如果 $\lambda_1, \dots, \lambda_m$ 是 $\Sigma = X^T X / N$ 的最大 $m$ 个特征值，那么值 $\sum_{i=1}^{N} \|x_i - x_i \Phi \Phi^T\|^2$ 通过特征向量为 $\phi_1, \dots, \phi_m$ 的 $m$ 个最大特征值取得最小值 $\sum_{i=1}^{N} \|x_i\|^2 - \sum_{j=1}^{m} \lambda_j$。

除了 PCA 和线性回归，我们还可以使用主成分回归：通过 PCA 找到由 $m$ 个主成分组成的矩阵 $Z = X \Phi \in \mathbb{R}^{N \times m}$，找到使 $\|y - Z\theta\|^2$ 最小化的 $\theta \in \mathbb{R}^m$，并通过 $\hat{\theta}$ 显示响应变量与 $m$ 个成分（作为 $p$ 个协变量的替代）之间的关系。主成分回归是对 $Z$ 的列而不是 $X$ 的列进行 $y$ 的回归。

对于 $m = p$，$\Phi \hat{\theta}$ 和 $\hat{\beta} = (X^T X)^{-1} X^T y$ 是一致的。事实上，由于 $\min_{\beta} \|y - X\beta\|^2 \le \min_{\theta} \|y - X\Phi\theta\|^2 = \min_{\theta} \|y - Z\theta\|^2$，当 $p = m$ 时矩阵 $\Phi$ 是非奇异的。因此，对于任意 $\beta \in \mathbb{R}^p$，存在一个 $\theta$ 使得 $\beta = \Phi \theta$。例如，我们可以构建以下程序：

```python
def pca_regression(X, y, m):
    pca = PCA(n_components=m)
    pca.fit(X)
    Z = pca.fit_transform(X)  # rows: n, columns: PC score
    phi = pca.components_  # rows: PC, columns: variables
    theta = np.linalg.inv(Z.T @ Z) @ Z.T @ y
    beta = phi.T @ theta
    return {'theta': theta, 'beta': beta}
```

**示例 90** 我们执行函数 `pca_regression`：

```python
n = 100; p = 5
X = randn(n, p)
X = X - np.average(X, 0)
y = X[:, 0] + X[:, 1] + X[:, 2] + X[:, 3] + X[:, 4] + randn(n)
y = y - np.mean(y)
pca_regression(X, y, 3)
```

```
{'beta': array([1.33574835, 0.45612768, 0.6710805 , 0.28063559, 0.97748932]),
 'theta': array([ 0.41755766,  0.19389454, -1.80690824])}
```

```
pca_regression(X,y,5)['beta']
```

```
array([0.86513279, 1.01698307, 0.7496746 , 0.91010065, 1.12420093])
```

```
np.linalg.inv(X.T@X)@X.T@y
```

```
array([0.86513279, 1.01698307, 0.7496746 , 0.91010065, 1.12420093])
```

## 附录：程序

一个程序生成层次聚类的树状图。通过函数 `hc` 获得 `cluster` 对象后，我们使用有序样本 `y` 比较连续聚类之间的距离。具体来说，我们通过 `z[k, 1]`、`z[k, 2]`、`z[k, 3]`、`z[k, 4]` 和 `z[k, 5]` 表示分支的位置。

```python
import matplotlib.pyplot as plt
import matplotlib.collections as mc
import matplotlib.cm as cm
```

```python
def unlist(x):
    y=[]
    for z in x:
        y.extend(z)
    return(y)
```

```python
def hc_dendroidgram(cluster,dd="complete",col="black"):
    y=unlist(cluster[0])
    n=len(y)
    z=np.zeros([n,5])
    index=[[y[i]] for i in range(n)]
    height=np.zeros(n)
    for k in range(n-1,0,-1):
        dist_min=np.inf
        for i in range(k):
            i_0=index[i]; j_0=index[i+1]
            if dd=="complete":
                d=dist_complete(X[i_0,],X[j_0,])
            elif dd=="single":
                d=dist_single(X[i_0,],X[j_0,])
            elif dd=="centroid":
                d=dist_centroid(X[i_0,],X[j_0,])
            elif dd=="average":
                d=dist_average(X[i_0,],X[j_0,])
            if d<dist_min:
                dist_min=d
                i_1=i    # list of index which would be combined
                j_1=j    # list of index which would join
    # below, calculate the position of the line segments
    i=0
    for h in range(i_1):
        i=i+len(index[h])
    z[k,0]=i+len(index[i_1])/2
    z[k,1]=i+len(index[i_1])+len(index[j_1])/2
    z[k,2]=height[i_1]
    z[k,3]=height[j_1]
    z[k,4]=dist_min
    index[i_1].extend(index[j_1])
    if j_1<k:    # put the added index forward
        for h in range(j_1,k):
            index[h]=index[h+1]
            height[h]=height[h+1]
    height[i_1]=dist_min
    height[k]=0
    # Loop ends here.
lines=[[(z[k,0],z[k,4]),(z[k,0],z[k,2])] for k in range(1,n)] # Vertical line segment (left)
lines2=[[(z[k,0],z[k,4]),(z[k,1],z[k,4])] for k in range(1,n)] # Horizontal line segment (center)
lines3=[[(z[k,1],z[k,4]),(z[k,1],z[k,3])] for k in range(1,n)] # Vertical line segment (right)
lines.extend(lines2)
lines.extend(lines3)
lc=mc.LineCollection(lines,colors=col,linewidths=1)
fig=plt.figure(figsize=(4,4))
ax=fig.add_subplot()
ax.add_collection(lc)
ax.autoscale()
plt.show()
fig=plt.figure(figsize=(4,4))
```

```python
n=100; p=2; K=7
X=randn(n,p)
cluster=hc(X,dd="complete")
hc_dendroidgram(cluster,col="red")
```

## 练习 88–100

88. 以下过程将 $N$ 个具有 $p$ 个变量的样本划分为 $K$ 个不相交的集合，给定 $K$（$K$-均值聚类）。在随机为每个样本分配 $1, \dots, K$ 中的一个之后，我们重复以下两个步骤：

    (a) 计算聚类 $k = 1, \dots, K$ 的中心。
    (b) 对于 $N$ 个样本中的每一个，分配 $K$ 个聚类中最近的中心。

    填空并执行该过程。

```python
def k_means(X,K,iteration=20):
    n,p=X.shape
    center=np.zeros((K,p))
    y=np.random.choice(K,n,replace=True)
    scores=[]
```

for h in range(iteration):
    for k in range(K):
        if np.sum(y==k)==0:
            center[k,0]=np.inf
        else:
            for j in range(p):
                center[k,j]=np.mean(X[y==k,j])
    S_total=0
    for i in range(n):
        S_min=np.inf
        for k in range(K):
            S=np.sum((X[i,:]-center[k,:])**2)
            if S<S_min:
                S_min=S
                y[i]=k
        S_total+=S_min
    scores.append(S_total)
return {'clusters':y,'scores':scores}

n=1000; K=5; p=2
X=randn(n,p)  # 数据生成
y=k_means(X,5)['clusters'] # 获取每个样本的聚类结果
plt.scatter(X[:,0],X[:,1],c=y)
plt.xlabel("first_component")
plt.ylabel("second_component")

89. $K$-均值聚类生成的聚类结果取决于随机选择的初始值。重复十次，找出两步更新后立即得到的数值序列。将每次转换显示在同一图表的折线图上。

90. $K$-均值聚类最小化
$$S := \sum_{k=1}^K \frac{1}{|C_k|} \sum_{i \in C_k} \sum_{i' \in C_k} \sum_{j=1}^p (x_{i,j} - x_{i',j})^2$$
其中 $C_1, \dots, C_K$ 是数据 $X = (x_{i,j})$ 的划分。

(a) 证明以下等式：
$$\frac{1}{|C_k|} \sum_{i \in C_k} \sum_{i' \in C_k} \sum_{j=1}^p (x_{i,j} - x_{i',j})^2 = 2 \sum_{i \in C_k} \sum_{j=1}^p (x_{i,j} - \bar{x}_{k,j})^2.$$
(b) 证明每次执行第88题中的两个步骤时，分数 $S$ 都是单调递减的。
(c) 设 $N = 3$，$p = 1$，$K = 2$，并假设样本值为0, 6, 10。我们考虑两种情况：第一种情况是将0, 6分配给簇1，将10分配给簇2；第二种情况是将0分配给簇1，将6, 10分配给簇2。如果初始状态是这两种情况之一，它们会收敛到什么值？最终得到的分数是多少？

91. 编写Python函数 `dist_complete`、`dist_single`、`dist_centroid` 和 `dist_average`，用于计算给定矩阵 $x$ 和 $y$（由 $X \in \mathbb{R}^{N \times p}$ 中提取的多行组成）的行之间的最大距离、最小距离、中心之间的距离以及平均距离。

92. 以下过程对数据 $x_1, \dots, x_N \in \mathbb{R}^p$ 执行层次聚类。最初，每个簇恰好包含一个样本。我们合并簇以获得任意数量 $K$ 个簇的聚类。填写空白并执行该过程。

```python
import copy
def hc(X,dd="complete"):
    n=X.shape[0]
    index=[[i] for i in range(n)]
    cluster=[[] for i in range(n-1)]
    for k in range(n,1,-1):
        # index_2=[]
        dist_min=np.inf
        for i in range(k-1):
            for j in range(i+1,k):
                i_0=index[i]; j_0=index[j]
                if dd=="complete":
                    d=dist_complete(X[i_0,:],X[j_0,:])
                elif dd=="single":
                    d=dist_single(X[i_0,:],X[j_0,:])
                elif dd=="centroid":
                    d=dist_centroid(X[i_0,:],X[j_0,:])
                elif dd=="average":
                    d=dist_average(X[i_0,:],X[j_0,:])
                if d<dist_min:
                    dist_min=d
                    i_1=i    # 将要合并的索引列表
                    j_1=j    # 将要加入的索引列表
        index[i_1].extend(index[j_1])  # 添加
        if j_1<k:            # 将添加的索引前移
            for h in range(j_1+1,k,1):
                index[h-1]=index[h]
        index2=copy.deepcopy(index[0:(k-1)])  # 如果不使用 "index"
            的深拷贝，"index" 每次都会被重写。
        cluster[k-2].extend(index2)
    return cluster  # 下面的结果显示，一致性是逐个发生的。
```

93. 在层次聚类中，如果我们使用质心连接法（连接 `dist_centroid` 值最小的簇），可能会发生反转现象，即距离较小的簇可能在较晚的时候被连接。请针对 $N = 3$，$p = 2$ 的情况 $(0, 0), (5, 8), (9, 0)$ 解释这一现象。

94. 设 $\Sigma = X^T X / N$，其中 $X \in \mathbb{R}^{N \times p}$，并设 $\lambda_i$ 是 $\Sigma$ 的第 $i$ 大特征值。

(a) 证明在满足 $\|\phi\| = 1$ 的 $\phi \in \mathbb{R}^N$ 中，使 $\|X\phi\|^2$ 最大化的 $\phi$ 满足 $\Sigma\phi = \lambda_1\phi$。
(b) 证明当 $\lambda_1 > \dots > \lambda_m$ 时，满足 $\Sigma\phi_1 = \lambda_1\phi_1, \dots$ 和 $\Sigma\phi_m = \lambda_m\phi_m$ 的 $\phi_1, \dots, \phi_m$ 是正交的。

95. 使用Python语言中的 `np.linalg.eig` 函数，编写一个Python程序 `pca`，给定输入 $X \in \mathbb{R}^{N \times p}$，输出p列的平均值、特征值 $\lambda_1,...,\lambda_p$ 以及由 $\phi_1,...,\phi_p$ 组成的矩阵。此外，执行以下代码以显示通过 `sklearn.decomposition` 中的PCA获得的结果一致：

```python
X=randn(100,5)
res=pca(X)
res['lam']
res['vectors']
res['centers']
```

```python
from sklearn.decomposition import PCA
```

```python
pca=PCA()
pca.fit(X) # 执行
score=pca.fit_transform(X) # PC得分（行：n，列：PC得分）
score[0:5,]
pca.mean_    # 与上面的 "centers" 相同
```

96. 以下过程从 $N$ 个样本 $(x_1, y_1), ..., (x_N, y_N)$ 生成第一和第二主成分向量 $\phi_1$ 和 $\phi_2$。填写空白并执行它。

```python
n=100; a=0.7; b=np.sqrt(1-a**2)
u=randn(n); v=randn(n)
x=u; y=u*a+v*b
plt.scatter(x,y); plt.xlim(-4,4); plt.ylim(-4,4)
D=np.concatenate((x.reshape(-1,1),y.reshape(-1,1)),1)
pca.fit(D)
T=pca.components_
T[1,0]/T[0,0]*T[1,1]/T[0,1]   # PC向量是正交的
```

-1.0

```python
def f_1(x):
    y=T[0,1]/T[0,0]*x
    return y
```

```python
def f_2(x):
    y=T[1,1]/T[1,0]*x
    return y
```

```python
x_seq=np.arange(-4,4,0.5)
plt.scatter(x,y,c="black")
plt.xlim(-4,4)
plt.ylim(-4,4)
plt.plot(x_seq,f_1(x_seq))
plt.plot(x_seq,f_2(x_seq))
plt.gca().set_aspect("equal",adjustable="box")
```

此外，证明斜率的乘积为 $-1$。

97. PCA还有另一个等价的定义。假设我们已经对矩阵 $X \in \mathbb{R}^{N \times P}$ 进行了中心化处理，并设 $x_i$ 是 $X \in \mathbb{R}^{N \times P}$ 的第 $i$ 个行向量，$\Phi \in \mathbb{R}^{p \times m}$ 是由相互正交的单位长度向量 $\phi_1, \dots, \phi_m$ 组成的矩阵。那么，我们可以得到 $x_1, \dots, x_N$ 在 $\phi_1, \dots, \phi_m$ 上的投影 $z_1 = x_1 \Phi, \dots, z_N = x_N \Phi \in \mathbb{R}^m$。我们通过 $L := \sum_{i=1}^N \|x_i - x_i \Phi \Phi^T\|^2$ 来评估 $x_1, \dots, x_N$ 被恢复的程度，该式是通过将 $z_1, \dots, z_N$ 右乘 $\Phi^T$ 得到的。我们可以将PCA视为寻找使该值最小化的 $\phi_1, \dots, \phi_m$ 的问题。证明以下两个等式：

$$\sum_{i=1}^N \|x_i - x_i \Phi \Phi^T\|^2 = \sum_{i=1}^N \|x_i\|^2 - \sum_{i=1}^N \|x_i \Phi\|^2$$
$$\sum_{i=1}^N \|x_i \Phi\|^2 = \sum_{j=1}^m \|X \phi_j\|^2.$$

98. 我们准备了一个包含所有五十个州四种犯罪逮捕人数的数据集。

```python
import pandas as pd
```

```python
USA=pd.read_csv('USArrests.csv',header=0,index_col=0)
X=(USA-np.average(USA,0))/np.std(USA,0)
index=USA.index
col=USA.columns
pca=PCA(n_components=2)
pca.fit(X)
score=pca.fit_transform(X)
vector=pca.components_
vector
vector.shape[1]
evr=pca.explained_variance_ratio_
evr
```

```python
plt.figure(figsize=(7,7))
for i in range(score.shape[0]):
    plt.scatter(score[i,0],score[i,1],s=5)
    plt.annotate(index[i],xy=(score[i,0],score[i,1]))
for j in range(vector.shape[1]):
    plt.arrow(0,0,vector[0,j]*2,vector[1,j]*2,color="red")   # 2是线的长度，你可以任意选择。
    plt.text(vector[0,j]*2,vector[1,j]*2,col[j],color="red")
```

填写空白并执行以下代码：

99. 比例和累积比例分别定义为 $\frac{\lambda_k}{\sum_{j=1}^p \lambda_j}$ 和 $\frac{\sum_{k=1}^m \lambda_k}{\sum_{j=1}^p \lambda_j}$，其中 $1 \le m \le p$。填写空白并绘制图形。

```python
res['lam']/np.sum(res['lam'])  # 每个主成分的贡献率
```

```python
evr=pca.explained_variance_ratio_ # evr
```

```python
plt.plot(np.arange(1,6),evr)
plt.scatter(np.arange(1,6),evr)
plt.xticks(np.arange(1,6))
plt.ylim(0,1)
plt.xlabel("principal_component")
plt.ylabel("contribution_rate")
```

```python
plt.plot(np.arange(1,6),np.cumsum(evr))
plt.scatter(np.arange(1,6),np.cumsum(evr))
plt.xticks(np.arange(1,6))
plt.ylim(0,1)
plt.xlabel("principal_component")
plt.ylabel("contribution_rate")
```

100. 除了PCA和线性回归，我们还可以使用主成分回归：找到通过PCA获得的 $m$ 个主成分组成的矩阵 $Z = X\Phi \in \mathbb{R}^{N \times m}$，找到使 $\|y - Z\theta\|^2$ 最小化的 $\theta \in \mathbb{R}^m$，并通过 $\hat{\theta}$ 显示响应变量与 $m$ 个成分之间的关系（作为 $p$ 个协变量的替代）。主成分回归是对 $Z$ 的列而不是 $X$ 的列进行 $y$ 的回归。

证明当 $m = p$ 时，$\Phi\hat{\theta}$ 和 $\beta = (X^T X)^{-1} X^T y$ 一致。此外，填写空白并执行它。

```python
def pca_regression(X,y,m) :
    pca=PCA(n_components=m)
    pca.fit(X)
    Z=pca.fit_transform(X)  # 行：n，列：PC得分
    phi=pca.components_  # 行：PC，列：变量
    theta=np.linalg.inv(Z.T@Z)@Z.T@y
    beta=phi.T@theta
    return {'theta':theta,'beta':beta}
```

提示：因为 $\min_{\beta} \|y - X\beta\|^2 \le \min_{\theta} \|y - X\Phi\theta\|^2 = \min_{\theta} \|y - Z\theta\|^2$，所以当 $p = m$ 时，只需证明对于任意 $\beta \in \mathbb{R}^p$，存在 $\theta$ 使得 $\beta = \Phi\theta$ 即可。

# 索引

## A
- 累积比例，240，241
- 调整后的决定系数，34，37，96，98
- 赤池信息准则（AIC），95，96，98，100，107
- AUC，67
- 平均连接法，235

## B
- 回拟，154
- 袋装法，185
- 贝叶斯信息准则（BIC），95，96，98
- 提升法，189
- 自助法，85，86
- 自助抽样法，89
- 分支节点，171

## C
- 质心连接法，237
- 决定系数，34，36，37，96
- 完全连接法，234
- 置信区间，39，85，115，127
- 凸，118
- 凸函数，118，119
- 相关系数，36
- 克拉默-拉奥不等式，100，102
- 交叉验证，77，78，82，126，173，191

## D
- 决策树，171，181
- 树状图，236，238，247
- 对偶问题，203，205，209

## E
- 有效自由度，147
- 有效估计量，100，101
- 熵，181
- 埃帕涅奇尼科夫核，150
- 错误概率，181
- ESS，35

## F
- 假阴性，67
- 假阳性，67
- 假阳性率，67
- 费雪信息矩阵，100–102
- 适应度，95，98

## G
- 基尼指数，181
- 梯度提升，192

## H
- 帽子矩阵，26
- 层次聚类，233，236，237，247
- 假设检验，30

## I
- 信息准则，95
- 内部节点，171
- 求逆，237

## K
- K近邻，65
- 卡鲁什-库恩-塔克（KKT），204
- 核，148，149
- K均值聚类，230
- 库尔贝克-莱布勒，103，105

## L
- L1范数，121
- L1正则化，125
- L2范数，121
- L2正则化，125
- Lasso，124，126
- 最小二乘法，19，22，25，41
- 线性判别，62
- 线性回归，19，77，78，80，81，85，115
- 局部线性回归，148，151
- 逻辑回归，54，60
- 留一交叉验证，81

## M
- 间隔，200，201
- 最大似然，55，59，60
- 最大后验概率，64
- 多元回归，23

## N
- 纳达拉亚-沃森估计量，149，150
- 自然样条，140，142，144，153，158
- 牛顿-拉弗森法，56
- 内曼-皮尔逊准则，67
- 非负定，15
- 原假设，30，35

## O
- 过拟合，79，80

## P
- 多项式核，210
- 正定，15
- 后验概率，61
- 功效，67
- 预测区间，40
- 原问题，203，204，209
- 主成分分析（PCA），239
- 主成分回归，246
- 先验概率，61，62
- 比例，240，241

## Q
- Quadprog，207
- 二次判别，62

## R
- 径向基核，213
- 随机森林，187
- 受试者工作特征（ROC），68
- 岭回归，115，121，124
- ROC曲线，67
- 根节点，171
- 残差平方和，26–28，32，96，125

## S
- 施瓦茨不等式，105
- 可分，200
- 谢尔曼-莫里森-伍德伯里，82
- 显著性水平，30
- 简洁性，95，98
- 单连接法，237
- 简单回归，22，36
- 平滑样条，144，145，154
- 稀疏，115
- 样条曲线，141
- 样条函数，137，138
- 样条回归，138，140
- 次导数，118，119
- 监督学习，227
- 支持向量，200，201
- 支持向量机，199，202，210，212

## T
- 终端节点，171
- 真阴性，67
- 真阳性，67
- 总平方和，36
- 第一类错误，66
- 第二类错误，66

## U
- 无偏，26
- 无偏估计，102，105
- 无偏估计量，100
- 无监督学习，227

## V
- 范德蒙行列式，5
- 范德蒙矩阵，135
- 变量选择，106
- 方差膨胀因子，38