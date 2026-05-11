

# 量子信息理论

约翰·沃特勒斯
量子计算研究所
滑铁卢大学

本作品采用知识共享署名-相同方式共享 3.0 未本地化许可协议。访问 http://creativecommons.org/licenses/by-sa/3.0/ 查看此许可协议的副本。

## 目录

- 1 数学预备知识
    - 1.1 线性代数
        - 1.1.1 复欧几里得空间
        - 1.1.2 线性算子
        - 1.1.3 算子分解和范数
    - 1.2 分析、凸性和概率论
        - 1.2.1 分析和凸性
        - 1.2.2 半定规划
        - 1.2.3 概率论
    - 1.3 推荐参考资料

- 2 量子信息的基本概念
    - 2.1 寄存器和态
        - 2.1.1 寄存器和经典态集合
        - 2.1.2 寄存器的量子态
        - 2.1.3 量子态的约化和纯化
    - 2.2 量子通道
        - 2.2.1 通道的定义和基本概念
        - 2.2.2 通道的表示和特征
        - 2.2.3 通道和其他映射的示例
        - 2.2.4 极端通道
    - 2.3 测量
        - 2.3.1 测量的两个等价定义
        - 2.3.2 测量的基本概念
        - 2.3.3 极端测量和系列
    - 2.4 练习
    - 2.5 参考文献备注

- 3 状态和通道之间的相似性和距离
    - 3.1 量子状态辨别
        - 3.1.1 辨别量子状态对
        - 3.1.2 辨别系列的量子状态
    - 3.2 保真度函数
        - 3.2.1 保真度函数的基本性质
        - 3.2.2 保真度函数的替代特征
        - 3.2.3 进一步的保真度函数性质
    - 3.3 信道距离和区分度
        - 3.3.1 信道区分度
        - 3.3.2 完全有界迹范数
        - 3.3.3 信道之间的距离
        - 3.3.4 完全有界迹范数的性质
    - 3.4 练习
    - 3.5 参考文献备注

- 4 单位信道和主导关系
    - 4.1 单位信道的子类
        - 4.1.1 混合酉信道
        - 4.1.2 Weyl 协变信道
        - 4.1.3 Schur 信道
    - 4.2 单位信道的一般性质
        - 4.2.1 单位信道集合的极端点
        - 4.2.2 单位信道的不动点、谱和范数
    - 4.3 主导关系
        - 4.3.1 实向量的主导关系
        - 4.3.2 Hermite 算子的主导关系
    - 4.4 练习题
    - 4.5 参考文献备注

- 5 量子熵和源编码
    - 5.1 经典熵
        - 5.1.1 经典熵函数的定义
        - 5.1.2 经典熵函数的性质
    - 5.2 量子熵
        - 5.2.1 量子熵函数的定义
        - 5.2.2 量子熵函数的基本性质
        - 5.2.3 量子相对熵的联合凸性
    - 5.3 源编码
        - 5.3.1 经典源编码
        - 5.3.2 量子源编码
        - 5.3.3 将经典信息编码为量子态
    - 5.4 练习题
    - 5.5 参考文献备注

- 6 二分纠缠
    - 6.1 可分性
        - 6.1.1 可分算子和态
        - 6.1.2 可分映射和 LOCC 范式
        - 6.1.3 可分和 LOCC 测量
    - 6.2 纠缠的操作
        - 6.2.1 纠缠转换
        - 6.2.2 可提取纠缠和纠缠成本
        - 6.2.3 有界纠缠和偏转置
    - 6.3 与纠缠相关的现象
        - 6.3.1 量子隐形传态和密集编码
        - 6.3.2 非经典相关性
    - 6.4 练习题
    - 6.5 参考文献备注

- 7 排列不变性和么正不变测度
    - 7.1 排列不变向量和算子
        - 7.1.1 排列不变向量的子空间
        - 7.1.2 排列不变算子的代数
    - 7.2 么正不变概率测度
        - 7.2.1 均匀球面测度和哈尔测度基础
        - 7.2.2 么正不变测度的应用
    - 7.3 测度集中及其应用
        - 7.3.1 莱维引理和德沃雷茨基定理
        - 7.3.2 测度集中的应用
    - 7.4 练习
    - 7.5 参考文献备注

## 8 量子信道容量

## 8.1 量子信道上的经典信息

### 8.1.1 量子信道的经典容量

### 8.1.2 Holevo-Schumacher-Westmoreland 定理

#### 8.1.3 辅助纠缠的经典容量定理

## 8.2 量子信道上的量子信息

### 8.2.1 量子容量及相关概念的定义

### 8.2.2 量子容量定理

## 8.3 非可加性和超激活

### 8.3.1 Holevo 容量的非可加性

#### 8.3.2 量子信道容量的超激活

## 8.4 练习

## 8.5 参考文献备注

# 前言

这是一本书的草稿，最初是我在滑铁卢大学教授的一门关于量子信息理论的研究生课程的课堂笔记。

本书主要面向具有一定量子信息和计算背景的研究生和研究人员，这些内容可以在介绍性的本科或研究生课程中涵盖。本书的重点是量子信息的数学方面，强调证明过程。本书不关注研究量子信息理论的动机，因为假定读者已经有了动机，并且可能对证明自己的新定理感兴趣。需要说明的是，本书不是一本物理学书籍：其中不包含薛定谔方程，并且对于构建量子信息处理设备的困难技术挑战也没有涉及。

本书所涵盖的主题选择并不意味着完全代表了量子信息科学这一多样化学科。例如，本书没有讨论量子密码学、量子纠错码和容错性、量子算法和复杂性理论，以及拓扑量子计算等在量子信息科学理论分支中具有基本重要性的主题。然而，在学习这些和其他主题时，读者可能会遇到本书中讨论的一些核心数学概念。

正如那些参加过我关于量子信息理论的课程的学生所证明的，我有时选择偏离量子信息和计算的标准惯例，特别是在符号和术语方面。在撰写本书时，我再次展示了这种行为。例如，我避免使用了常用的狄拉克符号，并且在某些情况下，我根据需要改变了与概念相关联的名称和符号。我希望那些之前熟悉我所选择不遵循的量子信息符号和惯例的读者能够原谅我，并希望他们仍然能够从本书中获得价值。

除第一章外，每章都包含一系列练习，其中一些可以被合理地视为直接的，而另一些则更加困难。在某些情况下，这些练习是从明确揭示解决方案的研究论文中衍生出来的，我没有试图掩饰这一事实或隐藏它们的来源。虽然这些练习可能对课程教师有用，但它们的真正目的是对学科的学生有用；在与（理想情况下解决）一个困难的问题搏斗中，没有什么能替代学习经验。

我感谢 Debbie Leung、Ashwin Nayak、Marco Piani 和 Patrick Hayden 对本书涵盖的一些主题进行的有益讨论，也感谢 Sascha Agne 对德语翻译的协助。我还要感谢以下人员对我的课程笔记和本书之前版本的评论、修正和建议：Alessandro Cosentino, Mohammad Derakhshani, Olivia Di Matteo, Edward Effros, Chris Ferrie, Mirmojtaba Gharibi, Gus Gutoski, Guiyang Han, Anirudh Krishna, Leung Ming Lam, Alexey Rastegin, Alexandre Laplante, John Rinehart, Ansis Rosmanis, Anthony Leverrier, Vincent Russo, Ben Lovitz, Fred Shultz, Abel Molina, Yuan Su, Adam Meikle, Le Phuc Thinh, Maris Ozols, Chunhao Wang, Dan Puzzuoli, Nengkun Yu。滑铁卢大学量子计算研究所和计算机科学学院为我提供了写这本书的机会和环境，我非常感激。我还要感谢加拿大自然科学和工程研究委员会以及加拿大高级研究所对我的研究项目的财务支持。

最后，我要感谢 Christiane Lemieux 在无数次鼓励我写这本书的过程中。

约翰·沃特勒斯
john.watrous@uwaterloo.ca
滑铁卢，2016年9月

# 第一章 数学预备知识

本章旨在回顾本书中将要使用的数学概念，并作为后续章节学习时的参考。如果需要，读者可以查阅本章末尾提供的参考资料。第一节重点介绍线性代数，第二节介绍分析学和相关主题。

与本书中的其他章节不同，本章不包含证明，并且不打算作为材料的主要来源。对于对于这一内容的深入发展感兴趣的读者，可以在本章末尾提供的参考文献中查阅。

## 1.1 线性代数

量子信息理论在有限维空间中严重依赖于线性代数。接下来的小节概述了在量子信息理论中最相关的主题。假设读者已经熟悉线性代数的最基本概念，包括线性相关性和线性无关性、子空间、生成集、基和维数。

### 1.1.1 复欧几里得空间

复欧几里得空间的概念在本书中被使用。人们将复欧几里得空间与每个离散且有限的系统相关联；而系统的状态和测量等基本概念则用线性代数的术语表示。

#### 复欧几里得空间的定义

字母表是一个有限且非空的集合，其元素可以被视为符号。字母表通常用大写希腊字母表示，包括 $\Sigma$、$\Gamma$ 和 $\Delta$，而字母表中的符号通常用小写罗马字母表示，包括 $a$、$b$、$c$ 和 $d$。字母表的例子包括二进制字母表 $\{0, 1\}$。

字母表的例子还包括二进制字母表的 $n$ 次笛卡尔积 $\{0, 1\}^n$，以及字母表 $\{1, \dots, n\}$，其中 $n$ 是一个固定的正整数。

对于任意字母表 $\Sigma$，记 $\mathbb{C}^\Sigma$ 为从 $\Sigma$ 到复数 $\mathbb{C}$ 的所有函数的集合。集合 $\mathbb{C}^\Sigma$ 形成一个维度为 $|\Sigma|$ 的复数向量空间，当定义了以下标准方式的加法和标量乘法时：

- 1. 加法：对于向量 $u, v \in \mathbb{C}^\Sigma$，向量 $u+v \in \mathbb{C}^\Sigma$ 由方程 $(u+v)(a) = u(a) + v(a)$ 对于所有 $a \in \Sigma$ 定义。
- 2. 标量乘法：对于向量 $u \in \mathbb{C}^\Sigma$ 和标量 $\alpha \in \mathbb{C}$，向量 $\alpha u \in \mathbb{C}^\Sigma$ 由方程 $(\alpha u)(a) = \alpha u(a)$ 对于所有 $a \in \Sigma$ 定义。

以这种方式定义的向量空间将被称为复欧几里得空间。¹ 对于每个 $u \in \mathbb{C}^\Sigma$，$u(a)$ 的值被称为由 $a$ 索引的 $u$ 的条目，其中 $a \in \Sigma$。所有条目都为零的向量简单地表示为 $0$。

复欧几里得空间将用希腊字母末尾的大写字母表示，例如 $\mathcal{W, X, Y}$ 和 $\mathcal{Z}$。这些空间的子集也将用希腊字母的大写字母表示，当可能时，本书将遵循一种约定，即在这些子集不一定是向量空间时，使用字母如 $\mathcal{A, B}$ 和 $\mathcal{C}$ 等字母。向量将用小写罗马字母表示，同样是在字母末尾，例如 $u, v, w, x, y$ 和 $z$。

当 $n$ 是一个正整数时，通常写作 $\mathbb{C}^n$ 而不是 $\mathbb{C}^{\{1, \dots, n\}}$，并且通常将向量 $u \in \mathbb{C}^n$ 视为形式为 $u = (\alpha_1, \dots, \alpha_n)$ 的 $n$ 元组，或者视为形式为行向量的 $u = (\alpha_1, \dots, \alpha_n)$，或者视为形式为列向量的

$$u = \begin{pmatrix} \alpha_1 \\ \vdots \\ \alpha_n \end{pmatrix}, \qquad (1.1)$$

对于复数 $\alpha_1, \dots, \alpha_n$。

对于任意字母表 $\Sigma$, 复欧几里得空间 $\mathbb{C}^\Sigma$ 可以被视为与 $\mathbb{C}^n$ 等价；只需确定一个双射映射

$$f : \{1, \dots, n\} \to \Sigma \qquad (1.2)$$

并将每个向量 $u \in \mathbb{C}^\Sigma$ 与 $\mathbb{C}^n$ 中的向量相关联，其第 $k$ 个条目为 $u(f(k))$，对于每个 $k \in \{1, \dots, n\}$。当存在自然或明显首选的双射 $f$ 时，可以隐式地进行此操作。例如，字母表 $\Sigma = \{0, 1\}^2$ 的元素自然按照以下顺序排列：00, 01, 10, 11。因此，每个向量 $u \in \mathbb{C}^\Sigma$ 可以与4元组相关联

$$(u(00), u(01), u(10), u(11)), \qquad (1.3)$$

或与列向量相关联

$$\begin{pmatrix} u(00) \\ u(01) \\ u(10) \\ u(11) \end{pmatrix}, \qquad (1.4)$$

当方便时。虽然在将注意力限制在形式为 $\mathbb{C}^n$ 的复欧几里得空间上几乎不会丧失一般性，但在计算和信息理论环境中，允许复欧几里得空间以任意字母表索引是自然且方便的。

#### 向量的内积和范数

两个向量 $u, v \in \mathbb{C}^\Sigma$ 的内积 $\langle u, v \rangle$ 被定义为

$$\langle u, v \rangle = \sum_{a \in \Sigma} \overline{u(a)} v(a). \qquad (1.5)$$

可以验证内积满足以下性质:

- 1. 对第二个参数的线性性：
$$\langle u, \alpha v + \beta w \rangle = \alpha \langle u, v \rangle + \beta \langle u, w \rangle \qquad (1.6)$$
对于所有 $u, v, w \in \mathbb{C}^\Sigma$ 和 $\alpha, \beta \in \mathbb{C}$。
- 2. 共轭对称性：
$$\langle u, v \rangle = \overline{\langle v, u \rangle} \qquad (1.7)$$
对于所有 $u, v \in \mathbb{C}^{\Sigma}$。
- 3. 正定性：
$$\langle u, u \rangle \ge 0 \qquad (1.8)$$
对于所有 $u \in \mathbb{C}^{\Sigma}$，当且仅当 $u = 0$ 时等号成立。

通常情况下，满足这三个性质的任何函数都被称为内积，但这是本书中考虑的唯一的复欧几里得空间中的内积。

向量 $u \in \mathbb{C}^{\Sigma}$ 的欧几里得范数定义为
$$\|u\| = \sqrt{\langle u, u \rangle} = \sqrt{\sum_{a \in \Sigma} |u(a)|^2} \qquad (1.9)$$

欧几里得范数具有以下性质，这些性质定义了范数的更一般概念:

- 1. 正定性：$\|u\| \ge 0$ 对于所有 $u \in \mathbb{C}^{\Sigma}$，当且仅当 $u = 0$ 时，$\|u\| = 0$。
- 2. 正比例性：$\|\alpha u\| = |\alpha|\|u\|$ 对于所有 $u \in \mathbb{C}^{\Sigma}$ 和 $\alpha \in \mathbb{C}$。
- 3. 三角不等式：$\|u + v\| \le \|u\| + \|v\|$ 对于所有 $u, v \in \mathbb{C}^{\Sigma}$。

柯西-施瓦茨不等式表明
$$|\langle u, v \rangle| \le \|u\| \|v\| \qquad (1.10)$$
对于所有 $u, v \in \mathbb{C}^{\Sigma}$，当且仅当 $u$ 和 $v$ 线性相关时，等式成立。

复欧几里得空间 $\mathcal{X}$ 中所有单位向量的集合称为该空间中的单位球，并表示为 $\mathcal{S}(\mathcal{X}) = \left\{ u \in \mathcal{X} : \|u\| = 1 \right\}$。

欧几里得范数表示了 $p = 2$ 的 $p$-范数类的情况，对于每个 $u \in \mathbb{C}^{\Sigma}$，$p$-范数定义如下：
$$\|u\|_p = \left( \sum_{a \in \Sigma} |u(a)|^p \right)^{\frac{1}{p}} \qquad (1.12)$$
对于 $p < \infty$，以及
$$\|u\|_{\infty} = \max\{|u(a)| : a \in \Sigma\}. \qquad (1.13)$$

上述三个范数性质（正定性、正比例性和三角不等式）对于 $\| \cdot \|_p$ 的任何选择 $p \in [1, \infty]$ 都成立。

#### 正交性和标准正交性

如果且仅如果 $\langle u, v \rangle = 0$，那么两个向量 $u$ 和 $v \in \mathbb{C}^{\Sigma}$ 被称为正交的。符号 $u \perp v$ 也用于表示 $u$ 和 $v$ 正交。更一般地，对于任意集合 $\mathcal{A} \subseteq \mathbb{C}^{\Sigma}$，符号 $u \perp \mathcal{A}$ 表示对于所有向量 $v \in \mathcal{A}$，都有 $\langle u, v \rangle = 0$。

一套向量集合 $\{u_a : a \in \Gamma\} \subset \mathbb{C}^{\Sigma}$ 被称为正交集合，如果对于所有 $a, b \in \Gamma$ 且 $a \neq b$，满足
$$\langle u_a, u_b \rangle = 0 \qquad (1.14)$$
一组非零正交向量必定线性无关。一组正交的单位向量被称为正交归一集，当这样的集合形成一个基时，它被称为正交归一基。一个正交归一集
$$\{u_a : a \in \Gamma\} \subset \mathbb{C}^{\Sigma} \qquad (1.15)$$
是 $\mathbb{C}^{\Sigma}$ 的正交归一基，当且仅当 $|\Gamma| = |\Sigma|$。$\mathbb{C}^{\Sigma}$ 的标准基是由 $\{e_a : a \in \Sigma\}$ 给出的正交归一基，其中
$$e_a(b) = \begin{cases} 1 & \text{如果 } a = b \\ 0 & \text{如果 } a \neq b \end{cases} \qquad (1.16)$$
对于所有的 $a, b \in \Sigma$。

#### 复欧几里得空间的直和

复欧几里得空间 $\mathcal{X}_1 = \mathbb{C}^{\Sigma_1}, \dots, \mathcal{X}_n = \mathbb{C}^{\Sigma_n}$ 的直和是复欧几里得空间
$$\mathcal{X}_1 \oplus \dots \oplus \mathcal{X}_n = \mathbb{C}^{\Sigma_1 \sqcup \dots \sqcup \Sigma_n}, \qquad (1.17)$$
其中 $\Sigma_1 \sqcup \dots \sqcup \Sigma_n$ 表示字母表 $\Sigma_1, \dots, \Sigma_n$ 的不相交并，定义为
$$\Sigma_1 \sqcup \dots \sqcup \Sigma_n = \bigcup_{k \in \{1, \dots, n\}} \{(k, a) : a \in \Sigma_k\}. \qquad (1.18)$$

对于向量 $u_1 \in \mathcal{X}_1, \dots, u_n \in \mathcal{X}_n$, 记号 $u_1 \oplus \dots \oplus u_n \in \mathcal{X}_1 \oplus \dots \oplus \mathcal{X}_n$ 表示向量
$$(u_1 \oplus \dots \oplus u_n)(k, a) = u_k(a), \qquad (1.19)$$
对于每个 $k \in \{1, \dots, n\}$ 和 $a \in \Sigma_k$。如果每个 $u_k$ 被视为一个维度为 $|\Sigma_k|$ 的列向量，那么向量 $u_1 \oplus \dots \oplus u_n$ 可以被视为一个列向量
$$\begin{pmatrix} u_1 \\ \vdots \\ u_n \end{pmatrix} \qquad (1.20)$$
具有维度 $|\Sigma_1| + \dots + |\Sigma_n|$。

空间 $\mathcal{X}_1 \oplus \dots \oplus \mathcal{X}_n$ 的每个元素都可以写成 $u_1 \oplus \dots \oplus u_n$ 对于唯一的向量选择 $u_1, \dots, u_n$。对于每个选择的 $u_1, v_1 \in \mathcal{X}_1, \dots, u_n, v_n \in \mathcal{X}_n$，以及 $\alpha \in \mathbb{C}$，以下等式成立：
$$u_1 \oplus \dots \oplus u_n + v_1 \oplus \dots \oplus v_n = (u_1 + v_1) \oplus \dots \oplus (u_n + v_n), \qquad (1.21)$$
$$\alpha(u_1 \oplus \dots \oplus u_n) = (\alpha u_1) \oplus \dots \oplus (\alpha u_n), \qquad (1.22)$$
$$\langle u_1 \oplus \dots \oplus u_n, v_1 \oplus \dots \oplus v_n \rangle = \langle u_1, v_1 \rangle + \dots + \langle u_n, v_n \rangle. \qquad (1.23)$$

#### 复欧几里得空间的张量积

复欧几里得空间 $\mathcal{X}_1 = \mathbb{C}^{\Sigma_1}, \dots, \mathcal{X}_n = \mathbb{C}^{\Sigma_n}$ 的张量积是复欧几里得空间
$$\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n = \mathbb{C}^{\Sigma_1 \times \dots \times \Sigma_n}. \qquad (1.24)$$

对于向量 $u_1 \in \mathcal{X}_1, \dots, u_n \in \mathcal{X}_n$，符号 $u_1 \otimes \dots \otimes u_n \in \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n$ 表示该向量
$$(u_1 \otimes \dots \otimes u_n)(a_1, \dots, a_n) = u_1(a_1) \cdots u_n(a_n). \qquad (1.25)$$

形如 $u_1 \otimes \dots \otimes u_n$ 的向量被称为基本张量。它们张成了空间 $\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n$，但并不是 $\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n$ 的每个元素都是基本张量。

---
¹ 许多量子信息理论家更喜欢使用术语希尔伯特空间。然而，在本书中，将更倾向于使用术语复欧几里得空间，因为术语希尔伯特空间指的是允许无限指标集的更一般的概念。

以下等式对于所有向量 $u_1, v_1 \in X_1, \dots, u_n, v_n \in X_n,$ 标量 $\alpha, \beta \in \mathbb{C}$, 和指标 $k \in \{1, \dots, n\}$ 成立：

$$
\begin{aligned}
&u_1 \otimes \dots \otimes u_{k-1} \otimes (\alpha u_k + \beta v_k) \otimes u_{k+1} \otimes \dots \otimes u_n \\
&= \alpha (u_1 \otimes \dots \otimes u_{k-1} \otimes u_k \otimes u_{k+1} \otimes \dots \otimes u_n) \\
&+ \beta (u_1 \otimes \dots \otimes u_{k-1} \otimes v_k \otimes u_{k+1} \otimes \dots \otimes u_n),
\end{aligned} \tag{1.26}
$$

$$ \langle u_1 \otimes \dots \otimes u_n, v_1 \otimes \dots \otimes v_n \rangle = \langle u_1, v_1 \rangle \dots \langle u_n, v_n \rangle. \tag{1.27} $$

张量积通常以比上述定义更抽象（并且更普遍适用）的方式来定义，有时更具体地称为 Kronecker 乘积。下面的命题是对更抽象定义的一种反映。

**命题 1.1** 令 $X_1, \dots, X_n$ 和 $\mathcal{Y}$ 是复欧几里得空间，

$$ \phi: X_1 \times \dots \times X_n \to \mathcal{Y} \tag{1.28} $$

是一个多线性函数，即映射

$$ u_k \to \phi(u_1, \dots, u_n) \tag{1.29} $$

对于所有的 $k \in \{1, \dots, n\}$ 和所有固定的 $u_1, \dots, u_{k-1}, u_{k+1}, \dots, u_n$, 它是线性的。存在唯一的线性映射

$$ A: X_1 \otimes \dots \otimes X_n \to \mathcal{Y} \tag{1.30} $$

使得

$$ \phi(u_1, \dots, u_n) = A(u_1 \otimes \dots \otimes u_n) \tag{1.31} $$

对于所有的 $u_1 \in X_1, \dots, u_n \in X_n$ 的选择成立。

如果 $X$ 是一个复欧几里得空间，$x \in X$ 是一个向量，$n$ 是一个正整数，则符号 $X^{\otimes n}$ 和 $x^{\otimes n}$ 分别指代 $X$ 或 $x$ 与自身的 $n$ 次张量积。

## 实欧几里得空间

实欧几里得空间的定义与复欧几里得空间类似，只是在每个定义和概念中，复数域 $\mathbb{C}$ 被实数域 $\mathbb{R}$ 所取代。在实数情况下，复共轭作用平凡，因此可以省略。

在本书中，复欧几里得空间将发挥比实欧几里得空间更重要的作用。在使用凸性理论的情况下，实欧几里得空间仍然非常重要。作用于给定复欧几里得空间的埃尔米特算子空间是一个重要的实向量空间的例子，可以与实欧几里得空间等同，这在本节的后续部分中讨论。

### 1.1.2 线性算子

给定复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，我们用 $\text{L}(\mathcal{X}, \mathcal{Y})$ 表示所有形式的线性映射的集合：

$$ A : \mathcal{X} \to \mathcal{Y} \tag{1.32} $$

这本书中，这样的映射将被称为线性算子，或者简称为算子，从 $\mathcal{X}$ 到 $\mathcal{Y}$。当没有混淆时，在表示线性算子对向量的作用时，可以省略括号。例如，用 $Au$ 表示应用算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$ 到向量 $u \in \mathcal{X}$ 所得到的向量。集合 $\text{L}(\mathcal{X}, \mathcal{Y})$ 在以下定义的加法和标量乘法下形成一个复向量空间：

- **1. 加法：** 对于算子 $A, B \in \text{L}(\mathcal{X}, \mathcal{Y})$，算子 $A + B \in \text{L}(\mathcal{X}, \mathcal{Y})$ 由以下等式定义：
  $$ (A + B)u = Au + Bu \tag{1.33} $$
  对于所有 $u \in \mathcal{X}$。
- **2. 标量乘法：** 对于一个算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$ 和一个标量 $\alpha \in \mathbb{C}$，算子 $\alpha A \in \text{L}(\mathcal{X}, \mathcal{Y})$ 由以下方程定义：
  $$ (\alpha A)u = \alpha Au \tag{1.34} $$
  对于所有 $u \in \mathcal{X}$。

### 矩阵及其与算子的对应关系

复数上的矩阵是以下形式的映射：

$$ M: \Gamma \times \Sigma \to \mathbb{C} \tag{1.35} $$

对于字母表 $\Sigma$ 和 $\Gamma$。对于 $\Gamma$ 中的一个元素 $a$ 和 $\Sigma$ 中的一个元素 $b$, 值 $M(a, b)$ 被称为矩阵 $M$ 的 $(a, b)$ 入口，元素 $a$ 和 $b$ 在这个上下文中被称为索引：$a$ 是行索引，$b$ 是列索引。矩阵的加法和标量乘法与复数欧几里得空间中的向量类似定义：

- **1. 加法：** 对于矩阵 $M: \Gamma \times \Sigma \to \mathbb{C}$ 和 $N: \Gamma \times \Sigma \to \mathbb{C}$, 矩阵 $M + N$ 的定义为
  $$ (M + N)(a, b) = M(a, b) + N(a, b) \tag{1.36} $$
  对于所有的 $a \in \Gamma$ 和 $b \in \Sigma$。
- **2. 标量乘法：** 对于矩阵 $M: \Gamma \times \Sigma \to \mathbb{C}$ 和标量 $\alpha \in \mathbb{C}$, 矩阵 $\alpha M$ 的定义为
  $$ (\alpha M)(a, b) = \alpha M(a, b) \tag{1.37} $$
  对于所有的 $a \in \Gamma$ 和 $b \in \Sigma$。

此外，还定义了矩阵乘法如下：

- **3. 矩阵乘法：** 对于矩阵 $M: \Gamma \times \Delta \to \mathbb{C}$ 和 $N: \Delta \times \Sigma \to \mathbb{C}$, 矩阵 $MN: \Gamma \times \Sigma \to \mathbb{C}$ 的定义为
  $$ (MN)(a, b) = \sum_{c \in \Delta} M(a, c) N(c, b) \tag{1.38} $$
  对于所有的 $a \in \Gamma$ 和 $b \in \Sigma$。

对于任意选择的复数欧几里得空间 $\mathcal{X} = \mathbb{C}^\Sigma$ 和 $\mathcal{Y} = \mathbb{C}^\Gamma$, 存在一个双射线性对应关系，存在于 $\text{L}(\mathcal{X}, \mathcal{Y})$ 的算子集合和形式为 $M: \Gamma \times \Sigma \to \mathbb{C}$ 的所有矩阵的集合之间。对于每个算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$, 可以关联一个定义为 $M$ 的矩阵：

$$ M(a, b) = \langle e_a, A e_b \rangle \tag{1.39} $$

算子 $A$ 由 $M$ 唯一确定，并且可以通过方程式从 $M$ 恢复：

$$ (Au)(a) = \sum_{b \in \Sigma} M(a,b)u(b) \tag{1.40} $$

对于所有的 $a \in \Gamma$。关于这个对应，矩阵乘法等价于算子组合。

在本书中，线性算子将隐式地与矩阵相关联，而不引入区分矩阵与其相关联算子的名称。考虑到这一点，引入记号

$$ A(a,b) = \langle e_a, A e_b \rangle \tag{1.41} $$

来表示每个 $A \in \text{L}(\mathcal{X}, \mathcal{Y}), a \in \Gamma$, 和 $b \in \Sigma$（在此之前，假设 $\mathcal{X} = \mathbb{C}^\Sigma$ 和 $\mathcal{Y} = \mathbb{C}^\Gamma$）。

### 算子空间的标准基

对于每个复欧几里得空间 $\mathcal{X} = \mathbb{C}^\Sigma$ 和 $\mathcal{Y} = \mathbb{C}^\Gamma$ 的选择，以及每个符号 $a \in \Gamma$ 和 $b \in \Sigma$，算子 $E_{a,b} \in \text{L}(\mathcal{X}, \mathcal{Y})$ 被定义为：

$$ E_{a,b}u = u(b)e_a \tag{1.42} $$

对于每个 $u \in \mathcal{X}$。等价地，$E_{a,b}$ 由方程定义：

$$ E_{a,b}(c,d) = \begin{cases} 1 & \text{如果 } (c,d) = (a,b) \\ 0 & \text{否则} \end{cases} \tag{1.43} $$

对于所有 $c \in \Gamma$ 和 $d \in \Sigma$ 成立。该集合

$$ \{E_{a,b} : a \in \Gamma, b \in \Sigma\} \tag{1.44} $$

形成了 $\text{L}(\mathcal{X}, \mathcal{Y})$ 的基，被称为该空间的标准基。这个基中的元素数量与 $\text{L}(\mathcal{X}, \mathcal{Y})$ 的维度一致，即 $\text{dim}(\text{L}(\mathcal{X}, \mathcal{Y})) = \text{dim}(\mathcal{X}) \text{dim}(\mathcal{Y})$。

### 逐个元素的共轭、转置和伴随

对于每个算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$，对于复欧几里得空间 $\mathcal{X} = \mathbb{C}^\Sigma$ 和 $\mathcal{Y} = \mathbb{C}^\Gamma$，定义了三个额外的算子：

$$ \bar{A} \in \text{L}(\mathcal{X}, \mathcal{Y}) \text{ 和 } A^{\top}, A^{*} \in \text{L}(\mathcal{Y}, \mathcal{X}), \tag{1.45} $$

如下所示：

- **1. 算子 $\bar{A} \in \text{L}(\mathcal{X}, \mathcal{Y})$：** 是其矩阵表示的逐元素复共轭矩阵：
  $$\overline{A}(a, b) = \overline{A(a, b)} \tag{1.46}$$
  对于所有的 $a \in \Gamma$ 和 $b \in \Sigma$。
- **2. 算子 $A^\top \in \text{L}(\mathcal{Y}, \mathcal{X})$：** 是其矩阵表示的转置矩阵：
  $$A^\top(b, a) = A(a, b) \tag{1.47}$$
  对于所有的 $a \in \Gamma$ 和 $b \in \Sigma$。
- **3. 算子 $A^* \in \text{L}(\mathcal{Y}, \mathcal{X})$：** 是唯一确定的算子，满足方程
  $$\langle v, Au \rangle = \langle A^*v, u \rangle \tag{1.48}$$
  对于所有的 $u \in \mathcal{X}$ 和 $v \in \mathcal{Y}$。可以通过执行 1 和 2 中描述的操作来获得
  $$A^* = \overline{A^\top}. \tag{1.49}$$

算子 $\bar{A}, A^\top$ 和 $A^*$ 分别被称为逐元共轭、转置和伴随算子。

映射 $A \to \overline{A}$ 和 $A \to A^*$ 是共轭线性的，而 $A \to A^\top$ 是线性的：

$$
\begin{aligned}
\overline{\alpha A + \beta B} &= \bar{\alpha} \overline{A} + \bar{\beta} \overline{B}, \\
(\alpha A + \beta B)^* &= \bar{\alpha} A^* + \bar{\beta} B^*, \\
(\alpha A + \beta B)^\top &= \alpha A^\top + \beta B^\top.
\end{aligned}
$$

这些映射是双射，每个映射都是它自己的逆映射。

复欧几里得空间 $\mathcal{X}$ 中的每个向量 $u \in \mathcal{X}$ 可以被认为是在 $\text{L}(\mathbb{C}, \mathcal{X})$ 中定义的线性算子 $\alpha \to \alpha u$，其中 $\alpha \in \mathbb{C}$。通过这种认同，线性映射 $u \in \text{L}(\mathbb{C}, \mathcal{X})$ 和 $u^\top, u^* \in \text{L}(\mathcal{X}, \mathbb{C})$ 如上所定义。作为 $\mathcal{X}$ 的一个元素，向量 $\bar{u}$ 只是向量 $u$ 的逐个复共轭，即如果 $\mathcal{X} = \mathbb{C}^\Sigma$，那么

$$\bar{u}(a) = \overline{u(a)} \tag{1.50}$$

对于每个 $a \in \Sigma$。对于每个向量 $u \in \mathcal{X}$，映射 $u^* \in \text{L}(\mathcal{X}, \mathbb{C})$ 满足对于所有 $v \in \mathcal{X}$，有 $u^* v = \langle u, v \rangle$。

### 核、像和秩

一个算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$ 的核是 $\mathcal{X}$ 的子空间，定义为

$$\text{ker}(A) = \{u \in \mathcal{X} : Au = 0\}, \tag{1.51}$$ 

而 $A$ 的像是 $\mathcal{Y}$ 的子空间，定义为

$$\text{im}(A) = \{Au : u \in \mathcal{X}\}. \tag{1.52}$$ 

对于每个算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$，有

$$\text{ker}(A) = \text{ker}(A^* A) \quad \text{和} \quad \text{im}(A) = \text{im}(AA^*), \tag{1.53}$$ 

以及方程

$$\text{dim}(\text{ker}(A)) + \text{dim}(\text{im}(A)) = \text{dim}(\mathcal{X}). \tag{1.54}$$ 

一个算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$ 的秩，记作 $\text{rank}(A)$，是 $A$ 的像的维度：

$$\text{rank}(A) = \text{dim}(\text{im}(A)). \tag{1.55}$$ 

根据 (1.53) 的第二个方程，得到 $\text{rank}(A) = \text{rank}(AA^*)$ 对于任意 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$ 成立。

对于任意选择的向量 $u \in \mathcal{X}$ 和 $v \in \mathcal{Y}$，算子 $vu^* \in \text{L}(\mathcal{X}, \mathcal{Y})$ 满足

$$(vu^*) w = v(u^* w) = \langle u, w \rangle v \tag{1.56}$$ 

对于所有 $w \in \mathcal{X}$。假设 $u$ 和 $v$ 都是非零向量，算子 $vu^*$ 的秩等于一，并且在 $\text{L}(\mathcal{X}, \mathcal{Y})$ 中，每个秩一算子都可以用这种形式表示，其中向量 $u$ 和 $v$ 是唯一的，只差一个标量倍数。

### 涉及复欧几里得空间直和的算子

假设 $\mathcal{X}_1 = \mathbb{C}^{\Sigma_1}, \dots, \mathcal{X}_n = \mathbb{C}^{\Sigma_n}$ 和 $\mathcal{Y}_1 = \mathbb{C}^{\Gamma_1}, \dots, \mathcal{Y}_m = \mathbb{C}^{\Gamma_m}$ 是复欧几里得空间，对于任意选择的字母表 $\Sigma_1, \dots, \Sigma_n$ 和 $\Gamma_1, \dots, \Gamma_m$。对于给定的算子

$$A \in \text{L}(\mathcal{X}_1 \oplus \dots \oplus \mathcal{X}_n, \mathcal{Y}_1 \oplus \dots \oplus \mathcal{Y}_m), \tag{1.57}$$ 

存在唯一的算子集合

$$\{A_{j,k} \in \text{L}(\mathcal{X}_k, \mathcal{Y}_j) : 1 \leq j \leq m, 1 \leq k \leq n\} \tag{1.58}$$使得方程成立

$$A_{j,k}(a,b) = A\left((j,a),(k,b)\right) \eqno(1.59)$$

对于所有的 $j \in \{1, \dots, m\}, k \in \{1, \dots, n\}, a \in \Gamma_j$, 以及 $b \in \Sigma_k$，成立 $u_1 \in \mathcal{X}_1, \dots, u_n \in \mathcal{X}_n$，有

$$A(u_1 \oplus \dots \oplus u_n) = v_1 \oplus \dots \oplus v_m \eqno(1.60)$$

对于 $v_1 \in \mathcal{Y}_1, \dots, v_m \in \mathcal{Y}_m$ 被定义为

$$v_j = \sum_{k=1}^n A_{j,k} u_k \eqno(1.61)$$

对于每个 $j \in \{1, \dots, m\}$。反之，对于任意形式为(1.58)的算子集合，存在一个形式为(1.57)的唯一算子 $A$ 满足方程(1.60)和(1.61)对于所有向量 $u_1 \in \mathcal{X}_1, \dots, u_n \in \mathcal{X}_n$。因此，形式为(1.57)的算子与形式为(1.58)的算子集合之间存在双射对应关系。关于这些算子的矩阵表示，这个对应关系可以简洁地表达为

$$A = \begin{pmatrix} A_{1,1} & \dots & A_{1,n} \\ \vdots & \ddots & \vdots \\ A_{m,1} & \dots & A_{m,n} \end{pmatrix}. \eqno(1.62)$$

人们将(1.62)的右侧解释为以(1.57)形式定义的由(1.58)集合确定的算子。

## 算子的张量积

假设 $\mathcal{X}_1 = \mathbb{C}^{\Sigma_1}, \dots, \mathcal{Y}_n = \mathbb{C}^{\Gamma_n}$ 是复欧几里得空间，对于字母 $\Sigma_1, \dots, \Sigma_n$ 和 $\Gamma_1, \dots, \Gamma_n$。对于任意的算子选择

$$A_1 \in \mathrm{L}(\mathcal{X}_1, \mathcal{Y}_1), \dots, A_n \in \mathrm{L}(\mathcal{X}_n, \mathcal{Y}_n), \eqno(1.63)$$

定义张量积

$$A_1 \otimes \dots \otimes A_n \in \mathrm{L}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n, \mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_n) \eqno(1.64)$$

这些算子的张量积是满足以下方程的唯一算子

$$(A_1 \otimes \cdots \otimes A_n)(u_1 \otimes \cdots \otimes u_n) = (A_1 u_1) \otimes \cdots \otimes (A_n u_n) \quad (1.65)$$

对于所有的选择 $u_1 \in \mathcal{X}_1, \dots, u_n \in \mathcal{X}_n$。这个算子也可以通过其矩阵表示来定义

$$(A_1 \otimes \cdots \otimes A_n)((a_1, \dots, a_n), (b_1, \dots, b_n)) = A_1(a_1, b_1) \cdots A_n(a_n, b_n) \quad (1.66)$$

对于所有的 $a_1 \in \Gamma_1, \dots, a_n \in \Gamma_n$ 和 $b_1 \in \Sigma_1, \dots, b_n \in \Sigma_n$。

对于每个复欧几里得空间的选择 $\mathcal{X}_1, \dots, \mathcal{X}_n, \mathcal{Y}_1, \dots, \mathcal{Y}_n$, 和 $\mathcal{Z}_1, \dots, \mathcal{Z}_n$, 运算符

$$A_1 \in \text{L}(\mathcal{X}_1, \mathcal{Y}_1), \dots, A_n, B_n \in \text{L}(\mathcal{X}_n, \mathcal{Y}_n), \ C_1 \in \text{L}(\mathcal{Y}_1, \mathcal{Z}_1), \dots, C_n \in \text{L}(\mathcal{Y}_n, \mathcal{Z}_n), \quad (1.67)$$

以及标量 $\alpha, \beta \in \mathbb{C}$, 满足以下方程:

$$A_1 \otimes \cdots \otimes A_{k-1} \otimes (\alpha A_k + \beta B_k) \otimes A_{k+1} \otimes \cdots \otimes A_n = \alpha (A_1 \otimes \cdots \otimes A_n) + \beta (A_1 \otimes \cdots \otimes B_k \otimes \cdots \otimes A_n), \quad (1.68)$$

$$(C_1 \otimes \cdots \otimes C_n)(A_1 \otimes \cdots \otimes A_n) = (C_1 A_1) \otimes \cdots \otimes (C_n A_n), \quad (1.69)$$

$$(A_1 \otimes \cdots \otimes A_n)^{\text{T}} = A_1^{\text{T}} \otimes \cdots \otimes A_n^{\text{T}}, \quad (1.70)$$

$$\overline{A_1 \otimes \cdots \otimes A_n} = \overline{A_1} \otimes \cdots \otimes \overline{A_n}, \quad (1.71)$$

$$(A_1 \otimes \cdots \otimes A_n)^* = A_1^* \otimes \cdots \otimes A_n^*. \quad (1.72)$$

类似于向量，对于一个算子 $A$ 和一个整数 $n$，记号 $A^{\otimes n}$ 表示 $A$ 与自身的 $n$ 次张量积。

## 平方算子

对于每个复欧几里得空间 $\mathcal{X}$，记号 $\text{L}(\mathcal{X})$ 被理解为 $\text{L}(\mathcal{X}, \mathcal{X})$ 的简写。空间 $\text{L}(\mathcal{X})$ 中的算子被称为平方算子，因为它们的矩阵表示是方阵，行和列由相同的集合索引。

空间 $\text{L}(\mathcal{X})$ 是一个关联代数；除了是一个向量空间外，平方算子的组合是一个关联和双线性运算：

$$\begin{aligned} (XY)Z &= X(YZ), \\ Z(\alpha X + \beta Y) &= \alpha ZX + \beta ZY, \\ (\alpha X + \beta Y)Z &= \alpha XZ + \beta YZ, \end{aligned} \quad (1.73)$$

对于每个选择的 $X, Y, Z \in \text{L}(\mathcal{X})$ 和 $\alpha, \beta \in \mathbb{C}$。

单位算子 $\mathbb{1} \in \text{L}(\mathcal{X})$ 被定义为 $\mathbb{1}u = u$ 对于所有 $u \in \mathcal{X}$。它也可以通过其矩阵表示来定义

$$\mathbb{1}(a, b) = \begin{cases} 1 & \text{如果 } a = b \\ 0 & \text{如果 } a \neq b \end{cases} \quad (1.74)$$

对于所有的 $a, b \in \Sigma$，假设 $\mathcal{X} = \mathbb{C}^{\Sigma}$。当需要明确表示这个算子作用在 $\mathcal{X}$ 上时，我们写作 $\mathbb{1}_{\mathcal{X}}$ 而不是 $\mathbb{1}$。

对于复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，一个算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$ 是可逆的，如果存在一个算子 $B \in \text{L}(\mathcal{Y}, \mathcal{X})$ 使得 $BA = \mathbb{1}_{\mathcal{X}}$。当存在这样的算子 $B$ 时，它是唯一的，并且用 $A^{-1}$ 表示。

## 迹和行列式

对于一个方阵算子 $X \in \text{L}(\mathcal{X})$，对于 $\mathcal{X} = \mathbb{C}^{\Sigma}$，其对角线元素是 $X(a, a)$，其中 $a \in \Sigma$。一个方阵算子 $X \in \text{L}(\mathcal{X})$ 的迹被定义为其对角线元素的和：

$$\text{Tr}(X) = \sum_{a \in \Sigma} X(a, a). \quad (1.75)$$

或者，迹是唯一的线性函数 $\text{Tr}: \text{L}(\mathcal{X}) \to \mathbb{C}$，满足以下条件

$$\text{Tr}\left( uv^* \right) = \langle v, u \rangle \quad (1.76)$$

对于所有向量 $u, v \in \mathcal{X}$。

对于每个复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 以及算子的选择 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$ 和 $B \in \text{L}(\mathcal{Y}, \mathcal{X})$，有

$$\text{Tr}(AB) = \text{Tr}(BA). \quad (1.77)$$

这个性质被称为迹的循环性质。通过迹，可以定义空间 $\text{L}(\mathcal{X}, \mathcal{Y})$ 上的内积如下：

$$\langle A, B \rangle = \text{Tr}(A^* B) \qquad (1.78)$$

对于所有 $A, B \in \text{L}(\mathcal{X}, \mathcal{Y})$ 成立。可以验证这个内积满足内积的必要属性：

- 1. 对第二个参数的线性性：
$$\langle A, \alpha B + \beta C \rangle = \alpha \langle A, B \rangle + \beta \langle A, C \rangle \qquad (1.79)$$
对于所有 $A, B, C \in \text{L}(\mathcal{X}, \mathcal{Y})$ 和 $\alpha, \beta \in \mathbb{C}$。
- 2. 共轭对称性：
$$\langle A, B \rangle = \overline{\langle B, A \rangle} \qquad (1.80)$$
对于所有 $A, B \in \text{L}(\mathcal{X}, \mathcal{Y})$。
- 3. 正定性：$\langle A, A \rangle \ge 0$ 对于所有 $A \in \text{L}(\mathcal{X}, \mathcal{Y})$，当且仅当 $A=0$ 时等号成立。

对于一个方阵算子 $X \in \text{L}(\mathcal{X})$，它的行列式被定义为方程

$$\text{Det}(X) = \sum_{\pi \in \text{Sym}(\Sigma)} \text{sign}(\pi) \prod_{a \in \Sigma} X(a, \pi(a)). \qquad (1.81)$$

这里，集合 $\text{Sym}(\Sigma)$ 表示所有排列 $\pi : \Sigma \to \Sigma$ 的集合，而 $\text{sign}(\pi) \in \{-1, +1\}$ 表示排列 $\pi$ 的符号（或奇偶性）。

行列式是可乘性的，
$$\text{Det}(XY) = \text{Det}(X) \text{Det}(Y) \qquad (1.82)$$
对于所有的 $X, Y \in \text{L}(\mathcal{X})$，$\text{Det}(X) \neq 0$ 当且仅当 $X$ 可逆。

## 特征向量和特征值

如果 $X \in \text{L}(\mathcal{X})$ 是一个算子，$u \in \mathcal{X}$ 是一个非零向量，满足以下条件

$$Xu = \lambda u \qquad (1.83)$$

对于某个选择的 $\lambda \in \mathbb{C}$，$u$ 被称为 $X$ 的特征向量，$\lambda$ 是其对应的特征值。对于每个算子 $X \in \text{L}(\mathcal{X})$，有

$$p_X(\alpha) = \text{Det}(\alpha \mathbb{1}_{\mathcal{X}} - X) \tag{1.84}$$

是一个关于变量 $\alpha$ 的首一多项式，其次数为 $\text{dim}(\mathcal{X})$，称为 $X$ 的特征多项式。算子 $X$ 的谱，表示为 $\text{spec}(X)$，是多项式 $p_X$ 的根的多重集合，每个根出现的次数等于其重数。由于 $p_X$ 是首一多项式，因此有

$$p_X(\alpha) = \prod_{\lambda \in \text{spec}(X)} (\alpha - \lambda). \tag{1.85}$$

每个元素 $\lambda \in \text{spec}(X)$ 都必然是 $X$ 的特征值，并且 $X$ 的每个特征值都包含在 $\text{spec}(X)$ 中。

迹和行列式可以用谱表示如下：

$$\text{Tr}(X) = \sum_{\lambda \in \text{spec}(X)} \lambda \quad \text{和} \quad \text{Det}(X) = \prod_{\lambda \in \text{spec}(X)} \lambda \tag{1.86}$$

对于每个 $X \in \text{L}(\mathcal{X})$ 都成立。算子 $X \in \text{L}(\mathcal{X})$ 的谱半径是取 $X$ 的所有特征值 $\lambda$ 的最大绝对值 $|\lambda|$。对于每个选择的算子 $X$ 和 $Y \in \text{L}(\mathcal{X})$，有 $\text{spec}(XY) = \text{spec}(YX)$ 成立。

## 李括号和交换子

如果集合 $\mathcal{A} \subseteq \text{L}(\mathcal{X})$ 在加法、标量乘法和算子组合下都是封闭的，则它是 $\text{L}(\mathcal{X})$ 的子代数。

$$X + Y \in \mathcal{A}, \quad \alpha X \in \mathcal{A}, \text{并且} \quad XY \in \mathcal{A} \tag{1.87}$$

对于所有的 $X, Y \in \mathcal{A}$ 和 $\alpha \in \mathbb{C}$，$\text{L}(\mathcal{X})$ 的一个子代数 $\mathcal{A}$ 被称为自伴的，如果对于每个 $X \in \mathcal{A}$ 都有 $X^* \in \mathcal{A}$，并且被称为单位的，如果对于每个 $X \in \mathcal{A}$ 都有 $\mathbb{1} \in \mathcal{A}$。

对于任意的 $X, Y \in \text{L}(\mathcal{X})$，Lie 括号 $[X, Y] \in \text{L}(\mathcal{X})$ 被定义为

$$[X, Y] = XY - YX. \tag{1.88}$$

当且仅当 $X$ 和 $Y$ 交换时，$[X, Y] = 0$: $XY = YX$。对于 $\mathcal{A} \subseteq \text{L}(\mathcal{X})$ 的任意子集，定义 $\mathcal{A}$ 的交换子集为

$$\text{comm}(\mathcal{A}) = \left\{ Y \in \text{L}(\mathcal{X}) : [X, Y] = 0 \text{ 对于所有的 } X \in \mathcal{A} \right\}. \tag{1.89}$$

$\text{L}(\mathcal{X})$ 的每个子集的交换子是 $\text{L}(\mathcal{X})$ 的单位子代数。

## 重要的算子类

以下算子类在量子信息理论中具有特殊重要性。

- 1.正规算子。如果算子 $X \in \mathrm{L}(\mathcal{X})$ 与其伴随算子交换：$[X, X^*]=0$，或者等价地 $XX^* = X^*X$，则算子 $X$ 是正规算子。对于本书而言，这些算子类的重要性主要源于两个事实：(1) 正规算子是满足谱定理（稍后在1.1.3节讨论）的算子，(2) 下面讨论的大多数特殊算子类都是正规算子的子集。

- 2.厄米算子。如果且仅如果一个算子 $X \in \mathrm{L}(\mathcal{X})$ 满足 $X = X^*$，那么它是厄米的。在本书中，复欧几里得空间 $\mathcal{X}$ 上作用的厄米算子集合将被记为 $\mathrm{Herm}(\mathcal{X})$：
$$\mathrm{Herm}(\mathcal{X}) = \{X \in \mathrm{L}(\mathcal{X}) : X = X^*\}。 \tag{1.90}$$
每个厄米算子都是正规算子。

- 3.正半定算子。如果且仅如果一个算子 $X \in \mathrm{L}(\mathcal{X})$ 可以表示为 $X=Y^*Y$（其中 $Y \in \mathrm{L}(\mathcal{X})$），那么它是正半定的。在本书中，正半定算子通常用字母 $P, Q,$ 和 $R$ 表示。作用在 $\mathcal{X}$ 上的正半定算子的集合被记为 $\mathrm{Pos}(\mathcal{X})$，即 $\mathrm{Pos}(\mathcal{X}) = \{Y^*Y : Y \in \mathrm{L}(\mathcal{X})\}。 \tag{1.91}$$
每个正半定算子都是厄米算子。

- 4.正定算子。一个正半定算子 $P \in \mathrm{Pos}(\mathcal{X})$ 如果除了是正半定的，还是可逆的，则被称为正定算子。记号
$$\mathrm{Pd}(\mathcal{X}) = \{P \in \mathrm{Pos}(\mathcal{X}) : \mathrm{Det}(P) > 0\} \tag{1.92}$$
将用来表示复欧几里得空间 $\mathcal{X}$ 中这样的算子集合。

- 5.密度算子。迹等于1的正半定算子被称为密度算子。小写希腊字母，如 $\rho, \xi,$ 和 $\sigma$，通常用来表示密度算子。记号
$$\mathrm{D}(\mathcal{X}) = \{\rho \in \mathrm{Pos}(\mathcal{X}) : \mathrm{Tr}(\rho) = 1\} \tag{1.93}$$将用来表示作用在复欧几里得空间 $\mathcal{X}$ 上的密度算子的集合。

- **6. 投影算子**：一个正半定算子 $\Pi \in \operatorname{Pos}(\mathcal{X})$ 被称为是一个投影算子，如果除了正半定之外，它还满足方程 $\Pi^2 = \Pi$。等价地，一个投影算子是一个仅有 0 和 1 作为特征值的厄米算子。形如 $\Pi \in \operatorname{Pos}(\mathcal{X})$ 的所有投影算子的集合被表示为 $\operatorname{Proj}(\mathcal{X})$。对于每个子空间 $\mathcal{V} \subseteq \mathcal{X}$，存在一个唯一定义的投影算子 $\Pi \in \operatorname{Proj}(\mathcal{X})$ 满足 $\operatorname{im}(\Pi) = \mathcal{V}$；方便起见，使用符号 $\Pi_{\mathcal{V}}$ 用来指代这个投影算子。

- **7. 线性等距变换**：一个算子 $A \in \operatorname{L}(\mathcal{X}, \mathcal{Y})$ 是一个线性等距变换（简称为等距变换），当且仅当它保持欧几里德范数不变：对于所有 $u \in \mathcal{X}$，$\|Au\| = \|u\|$ 的条件等价于 $A^*A = \mathbb{1}_{\mathcal{X}}$。这个符号
$$\operatorname{U}(\mathcal{X}, \mathcal{Y}) = \left\{ A \in \operatorname{L}(\mathcal{X}, \mathcal{Y}) : A^*A = \mathbb{1}_{\mathcal{X}} \right\} \tag{1.94}$$
用来表示这个算子类。为了使形如 $A \in \operatorname{U}(\mathcal{X}, \mathcal{Y})$ 的线性等距变换存在，必须满足 $\operatorname{dim}(\mathcal{Y}) \geq \operatorname{dim}(\mathcal{X})$。每个线性等距映射不仅保持欧几里德范数，还保持内积：$\langle Au, Av \rangle = \langle u, v \rangle$ 对于所有 $u, v \in \mathcal{X}$。

- **8. 酉算子**：将复欧几里得空间 $\mathcal{X}$ 映射到自身的等距映射集合被表示为 $\operatorname{U}(\mathcal{X})$，该集合中的算子被称为酉算子。在本书中，字母 $U, V$ 和 $W$ 经常用来表示酉算子（有时也表示更一般的线性等距映射）。每个酉算子 $U \in \operatorname{U}(\mathcal{X})$ 都是可逆的，并且满足方程 $UU^* = U^*U = \mathbb{1}_{\mathcal{X}}$，因此是正规的。

- **9. 对角算子**：对于形式为 $\mathcal{X} = \mathbb{C}^{\Sigma}$ 的复欧几里得空间中的算子 $X \in \operatorname{L}(\mathcal{X})$，如果对于所有 $a \neq b$ 有 $X(a, b) = 0$，则它是一个对角算子。对于给定的向量 $u \in \mathcal{X}$，可以写作 $\operatorname{Diag}(u) \in \operatorname{L}(\mathcal{X})$ 来表示定义在对角线上的算子：
$$\operatorname{Diag}(u)(a, b) = \begin{cases} u(a) & \text{如果 } a = b \\ 0 & \text{如果 } a \neq b \end{cases} \tag{1.95}$$

> 有时候，“投影算子”这个术语指的是一个满足方程 $X^2 = X$ 的算子 $X \in \operatorname{L}(\mathcal{X})$，但它可能不是厄米的。这不是本书中与此术语相关的含义。

## 关于厄米和正半定算子的进一步说明

两个厄米算子的和是厄米的，一个厄米算子的实数倍也是厄米的。两个厄米算子的内积也是实数。对于每个复欧几里得空间 $\mathcal{X}$ 的选择，因此 $\operatorname{Herm}(\mathcal{X})$ 形成了一个定义了内积的实数向量空间。

事实上，在假设 $\mathcal{X} = \mathbb{C}^{\Sigma}$ 的情况下，空间 $\operatorname{Herm}(\mathcal{X})$ 和实欧几里得空间 $\mathbb{R}^{\Sigma \times \Sigma}$ 之间存在等距同构关系：存在一个线性双射
$$\phi: \mathbb{R}^{\Sigma \times \Sigma} \to \operatorname{Herm}(\mathcal{X}) \tag{1.96}$$
具有以下性质：
$$\langle\phi(u), \phi(v)\rangle = \langle u, v \rangle \tag{1.97}$$
对于所有 $u, v \in \mathbb{R}^{\Sigma \times \Sigma}$。这样的线性双射的存在使得可以直接将关于实欧几里得空间的许多陈述转化为作用于复欧几里得空间上的厄米算子空间中的陈述。

定义如上所述的映射 $\phi$ 的一种方法如下。首先，假设已经确定了 $\Sigma$ 的全序，并定义一个集合 $\{H_{a,b} : (a,b) \in \Sigma \times \Sigma\} \subset \operatorname{Herm}(\mathcal{X})$ 如下：
$$H_{a,b} = \begin{cases} E_{a,a} & \text{如果 } a = b \\ \frac{1}{\sqrt{2}}(E_{a,b} + E_{b,a}) & \text{如果 } a < b \\ \frac{1}{\sqrt{2}}(iE_{a,b} - iE_{b,a}) & \text{如果 } a > b \end{cases} \tag{1.99}$$
对于每一对 $(a, b) \in \Sigma \times \Sigma$。可以证明集合 (1.98) 是一个正交集合（关于在 $\operatorname{L}(\mathcal{X})$ 上定义的通常内积），并且此外 $\operatorname{Herm}(\mathcal{X})$ 的每个元素都可以唯一地表示为该集合中的算子的实线性组合。映射 $\phi$ 定义为：
$$\phi(e_{(a,b)}) = H_{a,b} \tag{1.100}$$
并通过线性扩展到所有的 $\mathbb{R}^{\Sigma \times \Sigma}$，满足要求 (1.97)。

厄米算子的特征值必须是实数，因此可以按从大到小的顺序排序。对于每个复数欧几里得空间 $\mathcal{X}$ 和每个厄米算子 $H \in \operatorname{Herm}(\mathcal{X})$，向量 $\lambda(H) = (\lambda_1(H), \lambda_2(H), \dots, \lambda_n(H)) \in \mathbb{R}^n$ 被定义为：
$$\operatorname{spec}(H) = \{\lambda_1(H), \lambda_2(H), \dots, \lambda_n(H)\} \tag{1.102}$$
和
$$\lambda_1(H) \geq \lambda_2(H) \geq \dots \geq \lambda_n(H) \tag{1.103}$$
当需要时，符号 $\lambda_k(H)$ 也可以单独用来表示 $H$ 的第 $k$ 个最大特征值。厄米算子的特征值可以通过被称为 Courant-Fischer 定理的定理来描述。

## 定理 1.2 (Courant-Fischer 定理)

设 $H \in \operatorname{Herm}(\mathcal{X})$ 是一个厄米算子，其中 $\mathcal{X}$ 是一个维度为 $n$ 的复欧几里得空间。对于每个指标 $k \in \{1,\dots,n\}$，有：
$$\begin{aligned} \lambda_k(H) &= \max_{u_1, \dots, u_{n-k} \in \mathbb{S}(\mathcal{X})} \min_{\substack{v \in \mathbb{S}(\mathcal{X}) \\ v \perp \{u_1, \dots, u_{n-k}\}}} v^* H v \\ &= \min_{u_1, \dots, u_{k-1} \in \mathbb{S}(\mathcal{X})} \max_{\substack{v \in \mathbb{S}(\mathcal{X}) \\ v \perp \{u_1, \dots, u_{k-1}\}}} v^* H v \end{aligned} \tag{1.104}$$
(如果要对一组空向量进行最大或最小值运算，则可以简单地省略，对于所有向量 $v$，$v \perp \emptyset$ 均成立。)

有多种描述正半定算子的替代方法，在不同情况下都很有用。特别是，对于每个算子 $P \in \operatorname{L}(\mathcal{X})$，以下陈述等价：

1. $P$ 是正半定的。
2. $P = A^*A$，其中 $A \in \operatorname{L}(\mathcal{X}, \mathcal{Y})$，$\mathcal{Y}$ 是某个复欧几里得空间。
3. $P$ 是厄米算子，且 $P$ 的每个特征值都是非负的。
4. 对于 $\mathcal{X}$ 中的每个向量 $u$，$\langle u, Pu \rangle$ 都是非负实数。
5. 对于每个正半定算子 $Q \in \operatorname{Pos}(\mathcal{X})$，$\langle Q, P \rangle$ 都是非负实数。
6. 存在一个向量集合 $\{u_a : a \in \Sigma\} \subset \mathcal{Y}$，对于某个复欧几里得空间 $\mathcal{Y}$ 的选择，满足 $P(a, b) = \langle u_a, u_b \rangle$ 对于所有的 $a, b \in \Sigma$。

沿着类似的思路，对于给定的算子 $P \in \operatorname{L}(\mathcal{X})$，以下陈述等价：

1. $P$ 是正定的。
2. $P$ 是厄米的，且 $P$ 的每个特征值都是正的。
3. 对于每个非零向量 $u \in \mathcal{X}$，$\langle u, P u \rangle$ 是一个正实数。
4. 对于每个非零正半定算子 $Q \in \operatorname{Pos}(\mathcal{X})$，$\langle Q, P \rangle$ 是一个正实数。
5. 存在一个正实数 $\varepsilon > 0$，使得 $P - \varepsilon \mathbb{1} \in \operatorname{Pos}(\mathcal{X})$。

记号 $P \geq 0$ 和 $0 \leq P$ 表示 $P$ 是正半定的，而 $P > 0$ 和 $0 < P$ 表示 $P$ 是正定的。更一般地说，对于厄米算子 $X$ 和 $Y$，可以写作 $X \geq Y$ 或 $Y \leq X$ 来表示 $X - Y$ 是正半定的，以及 $X > Y$ 或 $Y < X$ 来表示 $X - Y$ 是正定的。

## 方阵算子上的线性映射

形式为线性映射
$$\Phi: \operatorname{L}(\mathcal{X}) \to \operatorname{L}(\mathcal{Y}) \tag{1.105}$$
对于复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，它在量子信息理论中起着基础性的作用。所有这类映射的集合记为 $\operatorname{T}(\mathcal{X}, \mathcal{Y})$。当定义加法和标量乘法时，它本身是一个复向量空间：

1. **加法**：给定两个映射 $\Phi, \Psi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$，映射 $\Phi+\Psi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$ 被定义为 $(\Phi+\Psi)(X) = \Phi(X) + \Psi(X)$ 对于所有 $X \in \operatorname{L}(\mathcal{X})$。
2. **标量乘法**：给定一个映射 $\Phi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$ 和一个标量 $\alpha \in \mathbb{C}$，映射 $\alpha \Phi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$ 被定义为 $(\alpha \Phi)(X) = \alpha \Phi(X)$ 对于所有 $X \in \operatorname{L}(\mathcal{X})$。

对于给定的映射 $\Phi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$，其伴随映射 $\Phi^*$ 被定义为满足条件的唯一映射 $\Phi^* \in \operatorname{T}(\mathcal{Y}, \mathcal{X})$：
$$\langle \Phi^*(Y), X \rangle = \langle Y, \Phi(X) \rangle \tag{1.108}$$
对于所有 $X \in \operatorname{L}(\mathcal{X})$ 和 $Y \in \operatorname{L}(\mathcal{Y})$。

形式如 (1.105) 的映射的张量积定义方式与算子的张量积类似。更具体地说，对于任意选择的复欧几里得空间 $\mathcal{X}_1, \dots, \mathcal{X}_n$ 和 $\mathcal{Y}_1, \dots, \mathcal{Y}_n$ 以及线性映射 $\Phi_i \in \operatorname{T}(\mathcal{X}_i, \mathcal{Y}_i)$，定义这些映射的张量积
$$\Phi_1 \otimes \dots \otimes \Phi_n \in \operatorname{T}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n, \mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_n) \tag{1.110}$$
作为满足方程的唯一线性映射：
$$(\Phi_1 \otimes \dots \otimes \Phi_n)(X_1 \otimes \dots \otimes X_n) = \Phi_1(X_1) \otimes \dots \otimes \Phi_n(X_n) \tag{1.111}$$
对于所有的算子 $X_i \in \operatorname{L}(\mathcal{X}_i)$。类似向量和算子，符号 $\Phi^{\otimes n}$ 表示映射 $\Phi$ 与自身的 $n$ 次张量积。

符号 $\operatorname{T}(\mathcal{X})$ 是 $\operatorname{T}(\mathcal{X}, \mathcal{X})$ 的简写。恒等映射 $\mathbb{1}_{\operatorname{L}(\mathcal{X})} \in \operatorname{T}(\mathcal{X})$ 定义为 $\mathbb{1}_{\operatorname{L}(\mathcal{X})}(X) = X$ 对于所有的 $X \in \operatorname{L}(\mathcal{X})$。

对于作用在 $\mathcal{X}$ 上的方阵算子，迹函数被定义为一个线性映射 $\operatorname{Tr} : \operatorname{L}(\mathcal{X}) \to \mathbb{C}$。通过将 $\operatorname{L}(\mathbb{C})$ 与 $\mathbb{C}$ 等同，迹函数可以看作 $\operatorname{Tr} \in \operatorname{T}(\mathcal{X}, \mathbb{C})$。对于第二个复欧几里得空间 $\mathcal{Y}$，可以考虑映射：
$$\operatorname{Tr} \otimes \mathbb{1}_{\operatorname{L}(\mathcal{Y})} \in \operatorname{T}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{Y}) \tag{1.115}$$
根据映射张量积的定义，这是满足以下方程的唯一映射：
$$(\operatorname{Tr} \otimes \mathbb{1}_{\operatorname{L}(\mathcal{Y})})(X \otimes Y) = \operatorname{Tr}(X)Y \tag{1.116}$$
对于所有的算子 $X \in \operatorname{L}(\mathcal{X})$ 和 $Y \in \operatorname{L}(\mathcal{Y})$。这个映射被称为**偏迹**，通常表示为 $\operatorname{Tr}_{\mathcal{X}}$。类似地，映射 $\operatorname{Tr}_{\mathcal{Y}} \in \operatorname{T}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{X})$ 被定义为：
$$\operatorname{Tr}_{\mathcal{Y}} = \mathbb{1}_{\operatorname{L}(\mathcal{X})} \otimes \operatorname{Tr} \tag{1.117}$$
这些映射的推广也可以定义在三个或更多个复欧几里德空间的张量积上。

形式如 (1.105) 的映射的以下类别将在本书后面更详细地讨论：

1. **保持厄米性的映射**：当且仅当对于每个厄米算子 $H \in \operatorname{Herm}(\mathcal{X})$，均有 $\Phi(H) \in \operatorname{Herm}(\mathcal{Y})$ 时，映射 $\Phi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$ 保持厄米性。
2. **正映射**：当且仅当对于每个正半定算子 $P \in \operatorname{Pos}(\mathcal{X})$，均有 $\Phi(P) \in \operatorname{Pos}(\mathcal{Y})$ 时，映射 $\Phi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$ 是正映射。
3. **完全正映射**：如果一个映射 $\Phi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$ 满足对于每个复欧几里得空间 $\mathcal{Z}$，$\Phi \otimes \mathbb{1}_{\operatorname{L}(\mathcal{Z})}$ 都是一个正映射，则称其为完全正映射。所有此类映射的集合记为 $\operatorname{CP}(\mathcal{X}, \mathcal{Y})$。
4. **保迹映射**：如果一个映射 $\Phi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$ 满足对于所有 $X \in \operatorname{L}(\mathcal{X})$，均有 $\operatorname{Tr}(\Phi(X)) = \operatorname{Tr}(X)$，则称其为保迹映射。
5. **保单位映射**：如果一个映射 $\Phi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$ 满足 $\Phi(\mathbb{1}_{\mathcal{X}}) = \mathbb{1}_{\mathcal{Y}}$，则称其为保单位映射。

这些类型的映射在第 2 章和第 4 章中有更详细的讨论。

## 算子-向量对应

对于任意选择的复欧几里得空间 $X = \mathbb{C}^\Sigma$ 和 $Y = \mathbb{C}^\Gamma$，空间 $L(Y, X)$ 和 $X \otimes Y$ 之间存在一种对应关系，在本书中将会反复使用。这种对应关系由线性映射给出：

$$ \text{vec} : L(Y, X) \rightarrow X \otimes Y, \quad (1.123) $$

通过如下定义：

$$ \text{vec}(E_{a,b}) = e_a \otimes e_b \quad (1.124) $$

对于所有的 $a \in \Sigma$ 和 $b \in \Gamma$。换句话说，这个映射是从 $L(Y, X)$ 的标准基到 $X \otimes Y$ 的标准基的基变换。根据线性性质，它成立：

$$ \text{vec}(uv^*) = u \otimes \overline{v} \quad (1.125) $$

对于 $u \in X$ 和 $v \in Y$。这包括特殊情况：

$$ \text{vec}(u) = u \quad \text{和} \quad \text{vec}(v^*) = \overline{v}, \quad (1.126) $$

通过分别设置 $v = 1$ 和 $u = 1$ 获得。

向量映射是一个线性双射，这意味着每个向量 $u \in X \otimes Y$ 唯一确定一个满足条件的算子 $A \in L(Y, X)$，使得 $\text{vec}(A) = u$。它还是一个等距映射，即：

$$ \langle A, B \rangle = \langle \text{vec}(A), \text{vec}(B) \rangle \quad (1.127) $$

对于所有的 $A, B \in L(Y, X)$。

关于向量映射的一些具体恒等式特别有用，在本书中将会特别使用。其中一个恒等式是：

$$ (A_0 \otimes A_1) \text{vec}(B) = \text{vec}(A_0 B A_1^T) \quad (1.128) $$

对于所有的算子 $A_0 \in L(X_0, Y_0), A_1 \in L(X_1, Y_1)$ 和 $B \in L(X_1, X_0)$，以及所有复欧几里得空间 $X_0, X_1, Y_0$ 和 $Y_1$。另外两个类似的恒等式是：

$$ 
\begin{aligned} 
\text{vec}(\text{vec}(A)\text{vec}(B)^*) &= AB^*, & (1.129) \\ 
\text{Tr}_X(\text{vec}(A)\text{vec}(B)^*) &= (B^* A)^T, & (1.130) 
\end{aligned} 
$$

对于所有的算子 $A, B \in L(Y, X)$，以及所有的复欧几里得空间 $X$ 和 $Y$，这些都成立。

### 1.1.3 算子分解和范数

本节讨论了两种算子分解——谱分解和奇异值分解，以及与这些分解相关的各种概念。在这些相关概念中，有一类算子范数被称为 Schatten 范数，其中包括迹范数、Frobenius 范数和谱范数。这三个范数将在本书中广泛使用。

### 谱定理

谱定理确立了每个正规算子都可以表示为投影到两两正交子空间上的线性组合。谱定理的一个正式陈述如下。

**定理 1.3 (谱定理)**。设 $X \in L(\mathcal{X})$ 为一个正规算子，其中 $\mathcal{X}$ 是一个复欧几里得空间。存在一个正整数 $m$，非零的投影算子 $\Pi_1, \dots, \Pi_m \in \text{Proj}(\mathcal{X})$ 满足 $\Pi_1 + \dots + \Pi_m = \mathbb{1}_{\mathcal{X}}$，以及不同的复数 $\lambda_1, \dots, \lambda_m \in \mathbb{C}$ 使得

$$X = \sum_{k=1}^m \lambda_k \Pi_k. \quad (1.131)$$ 

此外，投影算子 $\Pi_1, \dots, \Pi_m$ 和标量 $\lambda_1, \dots, \lambda_m$ 是唯一的（不考虑它们的顺序）：每个值 $\lambda_k$ 是 $X$ 的特征值，其重数等于 $\Pi_k$ 的秩，并且 $\Pi_k$ 是投影到由具有相应特征值 $\lambda_k$ 的特征向量张成的空间的投影算子。

一个正规算子 $X$ 的表达式可以用上述方程 (1.131) 的形式表示，这被称为 $X$ 的谱分解。谱定理的一个简单推论如下。它实质上表达了与谱定理相同的事实，但以稍微不同的形式呈现，这在本书中有时会更方便引用。

**推论 1.4**。设 $\mathcal{X}$ 是一个维度为 $n$ 的复欧几里得空间，$X \in L(\mathcal{X})$ 是一个正规算子，并且假设 $\text{spec}(X) = \{\lambda_1, \dots, \lambda_n\}$。存在一个 $\mathcal{X}$ 的正交归一基 $\{x_1, \dots, x_n\}$，使得

$$X = \sum_{k=1}^n \lambda_k x_k x_k^*. \quad (1.132)$$

从表达式 (1.132) 和集合 $\{x_1, \dots, x_n\}$ 是正交归一基的要求可以明显看出，每个 $x_k$ 都是 $X$ 的特征向量，其对应的特征值为 $\lambda_k$。很明显，任何算子 $X$ 如果可以表示为 (1.132) 的形式，那么它是正规的，这意味着正规性的条件等价于存在一个由特征向量组成的正交基。

在本书的后面几个场合中，用字母表 $\Sigma$ 的符号而不是集合 $\{1, \dots, n\}$ 来索引给定正规算子 $X \in L(\mathbb{C}^{\Sigma})$ 的特征向量和特征值会更方便。根据推论 1.4，正规算子 $X \in L(\mathbb{C}^{\Sigma})$ 可以表示为

$$X = \sum_{a \in \Sigma} \lambda_a x_a x_a^* \quad (1.133)$$ 

其中 $\{x_a : a \in \Sigma\}$ 是 $\mathbb{C}^{\Sigma}$ 的一个正交基，$\{\lambda_a : a \in \Sigma\}$ 是一组复数。事实上，可以通过将字母表 $\Sigma$ 中的符号与集合 $\{1, \dots, n\}$ 中的整数关联起来，根据任意选择的双射来推导出这样的表达式。

尽管这些算子的表达式可能与 (1.131) 的形式略有不同，但是将具有形式 (1.132) 或 (1.133) 的算子表达式称为谱分解是方便的。与形式 (1.131) 不同，形式 (1.132) 和 (1.133) 通常不是唯一的。类似地，有时候术语“谱定理”用于指代推论 1.4 的陈述，而不是定理 1.3 的陈述。在本书中，当使用这些术语不会引起任何混淆时，遵循这些约定。

关于交换正规算子的谱分解的一个重要定理如下。该定理指出，在它们交换的假设下，可以为任意两个正规算子选择相同的正交归一基 $\{x_1, \dots, x_n\}$ 作为特征向量。

**定理 1.5**。设 $\mathcal{X}$ 是一个维度为 $n$ 的复欧几里得空间，且 $X, Y \in L(\mathcal{X})$ 是满足 $[X, Y] = 0$ 的正规算子。存在一个 $\mathcal{X}$ 的正交归一基 $\{x_1, \dots, x_n\}$，使得

$$X = \sum_{k=1}^n \alpha_k x_k x_k^* \quad \text{和} \quad Y = \sum_{k=1}^n \beta_k x_k x_k^*, \quad (1.134)$$ 

对于复数 $\alpha_1, \dots, \alpha_n$ 和 $\beta_1, \dots, \beta_n$，满足 $\text{spec}(X) = \{\alpha_1, \dots, \alpha_n\}$ 且 $\text{spec}(Y) = \{\beta_1, \dots, \beta_n\}$。

### Jordan-Hahn 分解

每个厄米算子都是正规的，并且具有实特征值。因此，根据谱定理（定理 1.3），对于每个厄米算子 $H \in \text{Herm}(\mathcal{X})$，存在一个正整数 $m$，非零投影算子 $\Pi_1, \dots, \Pi_m$ 满足

$$\Pi_1 + \dots + \Pi_m = \mathbb{1}_{\mathcal{X}}, \quad (1.135)$$

和实数 $\lambda_1, \dots, \lambda_m$ 使得

$$H = \sum_{k=1}^m \lambda_k \Pi_k. \quad (1.136)$$

通过定义算子

$$P = \sum_{k=1}^m \max\{\lambda_k, 0\} \Pi_k \quad \text{和} \quad Q = \sum_{k=1}^m \max\{-\lambda_k, 0\} \Pi_k, \quad (1.137)$$

可以得到

$$H = P - Q \quad (1.138)$$

对于 $P, Q \in \text{Pos}(\mathcal{X})$ 满足 $PQ = 0$。给定的厄米算子 $H$ 的表达式 (1.138)，对于满足 $PQ=0$ 的正半定算子 $P$ 和 $Q$，被称为 Jordan-Hahn 分解。对于给定的算子 $H \in \text{Herm}(\mathcal{X})$，只有一个这样的表达式；算子 $P$ 和 $Q$ 由要求 $P, Q \in \text{Pos}(\mathcal{X}), PQ=0$ 以及 $H=P-Q$ 唯一确定。

### 正规算子的函数

对于给定的复欧几里得空间 $\mathcal{X}$，形如 $f: \mathbb{C} \to \mathbb{C}$ 的每个函数都可以通过谱定理（定理 1.3）扩展到 $L(\mathcal{X})$ 中的正规算子集合上。特别地，如果 $X \in L(\mathcal{X})$ 是正规的并且具有谱分解 (1.131)，那么可以定义

$$f(X) = \sum_{k=1}^m f(\lambda_k) \Pi_k. \quad (1.139)$$

自然地，仅在标量子集上定义的函数可以扩展到相应限制了特征值的正规算子上。下面这些将标量函数扩展到算子的例子在本书中将会很重要：

- 1. 对于 $r > 0$，函数 $\lambda \to \lambda^r$ 在非负实数 $\lambda \in [0, \infty)$ 上有定义。对于一个正半定算子 $P \in \text{Pos}(\mathcal{X})$，其谱分解为 $P = \sum_{k=1}^m \lambda_k \Pi_k$ (1.140)，由于 $\lambda_k \ge 0$，定义 $P^r = \sum_{k=1}^m \lambda_k^r \Pi_k$ (1.141)。对于正整数值的 $r$，$P^r$ 与算子乘法给出的常规含义相符。特别常见的情况是当 $r = 1/2$ 时，记作 $\sqrt{P}$。该算子 $\sqrt{P}$ 是满足方程 $\sqrt{P} \sqrt{P} = P$ (1.142) 的唯一正半定算子。
- 2. 类似地，对于任意实数 $r \in \mathbb{R}$，在正实数 $\lambda \in (0, \infty)$ 上定义函数 $\lambda \to \lambda^r$。对于给定的正定算子 $P \in \text{Pd}(\mathcal{X})$，类似地定义 $P^r$。
- 3. 对于每个正实数，定义函数 $\lambda \to \log(\lambda)$。对于给定的正定算子 $P \in \text{Pd}(\mathcal{X})$，具有如前所述的谱分解 (1.140)，定义如下：$\log(P) = \sum_{k=1}^m \log(\lambda_k) \Pi_k$ (1.143)。

### 奇异值定理

奇异值定理与谱定理有密切关系。与谱定理不同，奇异值定理适用于任意（非零）算子，而不仅仅是正规算子。

**定理 1.6 (奇异值定理)**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$A \in L(\mathcal{X}, \mathcal{Y})$ 为一个非零算子，其秩等于 $r$。存在正实数 $s_1, \dots, s_r$ 和正交归一集合 $\{x_1, \dots, x_r\} \subset \mathcal{X}$ 以及 $\{y_1, \dots, y_r\} \subset \mathcal{Y}$ 使得

$$A = \sum_{k=1}^r s_k y_k x_k^*. \quad (1.144)$$

给定算子 $A$ 的形式为 (1.144) 的表达式被称为 $A$ 的奇异值分解。这些数字 $s_1, \dots, s_r$ 被称为奇异值，向量 $x_1, \dots, x_r$ 和 $y_1, \dots, y_r$ 分别被称为右奇异向量和左奇异向量。

算子 $A$ 的奇异值 $s_1, \dots, s_r$ 是唯一确定的（不考虑顺序）。我们假设奇异值总是按照从大到小的顺序排列：$s_1 \ge \dots \ge s_r$。当需要指明这些奇异值与算子 $A$ 的依赖关系时，它们被表示为 $s_1(A), \dots, s_r(A)$。虽然 0 在形式上不被认为是任何算子的奇异值，但也方便定义 $s_k(A) = 0$（当 $k > \text{rank}(A)$），并且当 $A = 0$ 时，对于所有 $k \ge 1$ 取 $s_k(A) = 0$。符号 $s(A)$ 用来表示奇异值向量：

$$s(A) = (s_1(A), \dots, s_r(A)), \quad (1.145)$$

或者是该向量的扩展 $s(A) = (s_1(A), \dots, s_m(A))$ (1.146)，其中 $m > \text{rank}(A)$，当将该向量视为 $\mathbb{R}^m$ 的元素时这样做很方便。

如上所述，奇异值定理与谱定理之间存在着密切的关系。特别地，算子 $A$ 的奇异值分解与算子 $A^*A$ 和 $AA^*$ 的谱分解有以下关系：必然成立

$$s_k(A) = \sqrt{\lambda_k(AA^*)} = \sqrt{\lambda_k(A^*A)} \quad (1.147)$$

对于 $1 \le k \le \text{rank}(A)$，而且 $A$ 的右奇异向量是 $A^*A$ 的特征向量，$A$ 的左奇异向量是 $AA^*$ 的特征向量。实际上，可以自由选择 $A$ 的左奇异向量为 $AA^*$ 的任意正交特征向量集合，只要对应的特征值不为零。一旦这样做了，右奇异向量就会被唯一确定。或者，可以选择 $A$ 的右奇异向量为 $A^*A$ 的任意正交特征向量集合，只要对应的特征值不为零，这将唯一确定左奇异向量。

在 $X \in L(\mathcal{X})$ 是正规算子的特殊情况下，可以直接从谱分解得到 $X$ 的奇异值分解形式：

$$X = \sum_{k=1}^n \lambda_k x_k x_k^*. \quad (1.148)$$

特别地，可以定义 $S = \{k \in \{1, \dots, n\} : \lambda_k \neq 0\}$，并设置

$$s_k = |\lambda_k| \quad \text{和} \quad y_k = \frac{\lambda_k}{|\lambda_k|} x_k \quad (1.149)$$

对于每个 $k \in S$。表达式

$$X = \sum_{k \in S} s_k y_k x_k^* \quad (1.150)$$

则表示 $X$ 的奇异值分解（除了对和式中的项进行重新排序之外）。

以下推论是奇异值定理的一个重述，在某些情况下很有用。

**推论 1.7**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $A \in L(\mathcal{X}, \mathcal{Y})$ 为一个非零算子，设 $r = \text{rank}(A)$。存在一个正定的对角算子 $D \in \text{Pd}(\mathbb{C}^r)$ 和线性等距映射 $U \in U(\mathbb{C}^r, \mathcal{X})$ 以及 $V \in U(\mathbb{C}^r, \mathcal{Y})$ 使得 $A = V D U^*$。

### 极分解

对于每个方阵算子 $X \in L(\mathcal{X})$，可以选择一个正半定算子 $P \in \text{Pos}(\mathcal{X})$ 和一个酉算子 $W \in U(\mathcal{X})$，使得方程式

$$X = WP \quad (1.151)$$

成立；这是根据推论 1.7，取 $W = V U^*$ 和 $P = U D U^*$ 得到的。或者，通过类似的推理，可以写成

$$X = PW \quad (1.152)$$

对于一组（通常不同的）算子 $P \in \text{Pos}(\mathcal{X})$ 和 $W \in U(\mathcal{X})$。方程式 (1.151) 和 (1.152) 被称为 $X$ 的极分解。

### 施密特分解

设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，假设 $u \in \mathcal{X} \otimes \mathcal{Y}$ 是一个非零向量。由于向量映射是双射，存在一个唯一的算子 $A \in L(\mathcal{Y}, \mathcal{X})$ 使得 $u = \text{vec}(A)$。对于任意奇异值分解

$$A = \sum_{k=1}^r s_k x_k y_k^*, \quad (1.153)$$ 

它成立

$$u = \text{vec}(A) = \text{vec}\left(\sum_{k=1}^r s_k x_k y_k^*\right) = \sum_{k=1}^r s_k x_k \otimes \overline{y_k}. \quad (1.154)$$ 

$\{y_1, \dots, y_r\}$ 的正交性意味着 $\{\overline{y_1}, \dots, \overline{y_r}\}$ 也是正交的。由此可知，每个非零向量 $u \in \mathcal{X} \otimes \mathcal{Y}$ 都可以表示为以下形式：

$$u = \sum_{k=1}^r s_k x_k \otimes z_k \quad (1.155)$$ 

对于正实数 $s_1, \dots, s_r$ 和正交归一集合 $\{x_1, \dots, x_r\} \subset \mathcal{X}$ 以及 $\{z_1, \dots, z_r\} \subset \mathcal{Y}$。具有这种形式的 $u$ 的表达式被称为 $u$ 的 Schmidt 分解。

### Moore-Penrose 伪逆

对于给定的算子 $A \in L(\mathcal{X}, \mathcal{Y})$，定义一个算子 $A^+ \in L(\mathcal{Y}, \mathcal{X})$，称为 $A$ 的 Moore-Penrose 伪逆。它是具有以下性质的唯一算子：

- 1. $AA^+A = A$，
- 2. $A^+AA^+ = A^+$，以及
- 3. $AA^+$ 和 $A^+A$ 都是厄米算子。

显然，至少存在一个这样的 $A^+$ 的选择。如果

$$A = \sum_{k=1}^r s_k y_k x_k^* \quad (1.156)$$ 

是一个非零算子 $A$ 的奇异值分解，那么

$$A^+ = \sum_{k=1}^r \frac{1}{s_k} x_k y_k^*. \quad (1.157)$$

具有上述三个性质。可以观察到 $AA^+$ 和 $A^+A$ 是投影算子，分别投影到 $A$ 的左奇异向量和右奇异向量所张成的空间。

上述方程唯一确定了 $A^+$ 的事实可以通过以下方式验证。假设 $B, C \in L(\mathcal{Y}, \mathcal{X})$ 都具有上述属性：

1. $ABA = A = ACA,$
2. $BAB = B$ 且 $CAC = C$, 以及
3. $AB, BA, AC$ 和 $CA$ 都是厄米的。

因此：

$$\begin{aligned} B & = BAB = (BA)^* B = A^* B^* B = (ACA)^* B^* B \\ & = A^* C^* A^* B^* B = (CA)^* (BA)^* B = CABAB \\ & = CAB = CACAB = C(AC)^* (AB)^* = CC^* A^* B^* A^* \\ & = CC^* (ABA)^* = CC^* A^* = C(AC)^* = CAC = C, \end{aligned} \eqno(1.158)$$

这表明 $B = C$。

## 算子的范数

对于复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，算子空间 $L(\mathcal{X}, \mathcal{Y})$ 上的范数是满足以下性质的函数 $\|\cdot\|$：

1. **正定性**：对于所有 $A \in L(\mathcal{X}, \mathcal{Y})$，有 $\|A\| \ge 0$, 且当且仅当 $A=0$ 时, $\|A\|=0.$
2. **正比例缩放性**：对于所有 $A \in L(\mathcal{X}, \mathcal{Y})$ 和 $\alpha \in \mathbb{C}$，有 $\|\alpha A\| = |\alpha| \|A\|$。
3. **三角不等式**：对于所有 $A, B \in L(\mathcal{X}, \mathcal{Y})$，有 $\|A + B\| \le \|A\| + \|B\|$。

许多有趣且有用的范数可以定义在算子空间上，但本书主要关注一类称为 Schatten $p$-范数的范数。这个范数族包括量子信息理论中最常用的三个范数：谱范数、Frobenius 范数和迹范数。

对于任意算子 $A \in L(\mathcal{X}, \mathcal{Y})$ 和任意实数 $p \ge 1$，定义算子 $A$ 的 Schatten $p$-范数为：

$$\|A\|_p = \left( \text{Tr} \left( (A^* A)^{\frac{p}{2}} \right) \right)^{\frac{1}{p}}. \eqno(1.159)$$

Schatten $\infty$-范数定义为：

$$\| A \|_{\infty} = \max \{ \| A u \| : u \in \mathcal{X}, \| u \| = 1 \}, \eqno(1.160)$$

这与 $\lim_{p \to \infty} \| A \|_p$ 相符，解释了为什么使用下标 $\infty$。算子 $A$ 的 Schatten $p$-范数与算子 $A$ 的奇异值向量的普通 $p$-范数相符：

$$\| A \|_p = \| s(A) \|_p. \eqno(1.161)$$

Schatten $p$-范数具有多种性质，包括以下总结的性质：

1. Schatten $p$-范数在 $p$ 中是非递增的：对于每个 $A \in L(\mathcal{X}, \mathcal{Y})$ 和对于 $1 \le p \le q \le \infty$, 有以下关系成立：
   $$\| A \|_p \ge \| A \|_q. \eqno(1.162)$$
   对于每个非零算子 $A$，都有：
   $$\| A \|_p \le \text{rank}(A)^{\frac{1}{p} - \frac{1}{q}} \| A \|_q. \eqno(1.163)$$
   特别地，有：
   $$\| A \|_1 \le \sqrt{\text{rank}(A)} \| A \|_2 \quad \text{and} \quad \| A \|_2 \le \sqrt{\text{rank}(A)} \| A \|_{\infty}. \eqno(1.164)$$

2. 对于每个 $p \in [1, \infty]$, Schatten $p$-范数是等距不变的（因此也是等幺正不变的）：对于每个 $A \in L(\mathcal{X}, \mathcal{Y}), \ U \in U(\mathcal{Y}, \mathcal{Z}),$ 以及 $V \in U(\mathcal{X}, \mathcal{W})$ 成立：
   $$\| A \|_p = \| U A V^* \|_p. \eqno(1.165)$$

3. 对于每个 $p \in [1, \infty]$, 通过方程定义 $p^* \in [1, \infty]$：
   $$\frac{1}{p} + \frac{1}{p^*} = 1. \eqno(1.166)$$
   对于每个算子 $A \in L(\mathcal{X}, \mathcal{Y})$, Schatten $p$-范数和 $p^*$-范数是对偶的，即：
   $$\| A \|_p = \max \left\{ |\langle B, A \rangle| : B \in L(\mathcal{X}, \mathcal{Y}), \| B \|_{p^*} \le 1 \right\}. \eqno(1.167)$$
   (1.167) 的一个推论是不等式：
   $$|\langle B, A \rangle| \le \|A\|_p \|B\|_{p^*}, \quad (1.168)$$
   这被称为 Schatten 范数的 Hölder 不等式。

4. 对于任意选择的算子 $A \in \mathrm{L}(\mathcal{Z}, \mathcal{W}), B \in \mathrm{L}(\mathcal{Y}, \mathcal{Z}),$ 和 $C \in \mathrm{L}(\mathcal{X}, \mathcal{Y}),$ 以及任意选择的 $p \in [1, \infty],$ 有：
   $$\|ABC\|_p \le \|A\|_\infty \|B\|_p \|C\|_\infty. \quad (1.169)$$
   由此可知, Schatten 范数是次可乘的:
   $$\|AB\|_p \le \|A\|_p \|B\|_p. \quad (1.170)$$

5. 对于任意的 $p \in [1, \infty]$ 和任意的 $A \in \mathrm{L}(\mathcal{X}, \mathcal{Y}),$ 有：
   $$\|A\|_p = \|A^*\|_p = \|A^\top\|_p = \|\bar{A}\|_p. \quad (1.171)$$

Schatten 1-范数通常被称为迹范数, Schatten 2-范数也被称为 Frobenius 范数, 而 Schatten $\infty$-范数被称为谱范数或者算子范数。这三个范数的一些附加性质如下：

1. **谱范数**：谱范数 $\|\cdot\|_\infty$ 在几个方面都是特殊的。它是由欧几里得范数诱导出的范数, 这是它的定义特性 (1.160)。它还满足以下性质：
   $$\|A^* A\|_\infty = \|AA^*\|_\infty = \|A\|_\infty^2 \quad (1.172)$$
   对于每个 $A \in \mathrm{L}(\mathcal{X}, \mathcal{Y})$。在本书中, 运算符 $A$ 的谱范数将被写作 $\|A\|$ 而不是 $\|A\|_\infty$, 这反映了这个范数的基本性质。

2. **Frobenius 范数**：将 $p = 2$ 代入 $\|\cdot\|_p$ 的定义中, 可以看到 Frobenius 范数 $\|\cdot\|_2$ 为：
   $$\|A\|_2 = \left(\text{Tr}(A^* A)\right)^{\frac{1}{2}} = \sqrt{\langle A, A \rangle}, \quad (1.173)$$
   因此, 它类似于向量的欧几里得范数, 但是是由 $\mathrm{L}(\mathcal{X}, \mathcal{Y})$ 上的内积定义的。本质上，Frobenius 范数对应于将运算符视为向量的欧几里得范数：
   $$ \|A\|_{2}=\|\operatorname{vec}(A)\|=\sqrt{\sum_{a, b}|A(a, b)|^{2}}, \tag{1.174} $$
   其中 $a$ 和 $b$ 遍历矩阵 $A$ 的索引。

3. **迹范数**：将 $p=1$ 代入 $\|\cdot\|_{p}$ 的定义中，可以得到迹范数 $\|\cdot\|_{1}$ 为：
   $$ \|A\|_{1}=\operatorname{Tr}\left(\sqrt{A^{*} A}\right), \tag{1.175} $$
   它等于 $A$ 的奇异值之和。对于任意的方阵 $X \in \mathrm{L}(\mathcal{X})$，一个有用的表达式为：
   $$ \|X\|_{1}=\max \{|\langle U, X\rangle|: U \in \mathrm{U}(\mathcal{X})\}, \tag{1.176} $$
   这个结论可以从 (1.161) 和奇异值定理（定理 1.6）推导出来。因此，对于每个 $X \in \mathrm{L}(\mathcal{X} \otimes \mathcal{Y})$，迹范数是非减的，即：
   $$ \begin{aligned} \left\|\operatorname{Tr}_{\mathcal{Y}}(X)\right\|_{1} &=\max \left\{\left\langle U \otimes \mathbb{1}_{\mathcal{Y}}, X\right\rangle: U \in \mathrm{U}(\mathcal{X})\right\} \\ &\leq \max \{\langle V, X\rangle: V \in \mathrm{U}(\mathcal{X} \otimes \mathcal{Y})\}=\|X\|_{1} . \end{aligned} \tag{1.177} $$
   恒等式：
   $$ \left\|\alpha u u^{*}-\beta v v^{*}\right\|_{1}=\sqrt{(\alpha+\beta)^{2}-4 \alpha \beta|\langle u, v\rangle|^{2}}, \tag{1.178} $$
   对于任意选择的单位向量 $u, v$ 和非负实数 $\alpha, \beta$ 都成立，在本书中被多次使用。可以通过考虑 $\alpha u u^{*}-\beta v v^{*}$ 的谱来证明；这个算子是厄米的，并且最多有两个非零特征值，由下式表示：
   $$ \frac{\alpha-\beta}{2} \pm \frac{1}{2} \sqrt{(\alpha+\beta)^{2}-4 \alpha \beta|\langle u, v\rangle|^{2}} . \tag{1.179} $$
   特别地，对于单位向量 $u$ 和 $v$，有：
   $$ \left\|u u^{*}-v v^{*}\right\|_{1}=2 \sqrt{1-|\langle u, v\rangle|^{2}} . \tag{1.180} $$

## 1.2 分析、凸性和概率论

本书中将要介绍的一些证明将使用分析、凸性和概率论的概念。下面的总结提供了这些概念的概述，重点关注本书的需求。

### 1.2.1 分析和凸性

在与前一节线性代数相同的精神下，假设读者熟悉数学分析的最基本概念，包括实数集合的上确界和下确界、数列和极限，以及实数上的标准单变量微积分。

下面的讨论仅限于有限维实数和复数向量空间，并且读者应注意到一些陈述的事实依赖于有限维空间的假设。在本小节的其余部分，$\mathcal{V}$ 和 $\mathcal{W}$ 将表示有限维实数或复数向量空间，其中已经确定了某个特定的范数（可以任意选择）。这些范数用常规的范数符号 $\|\cdot\|$ 表示，在这个上下文中不一定指欧几里得范数或谱范数。

#### 开集和闭集

一个集合 $\mathcal{A} \subseteq \mathcal{V}$ 是开集，如果对于每个 $u \in \mathcal{A}$，存在 $\varepsilon > 0$，使得：
$$\{v \in \mathcal{V} : \|u - v\| < \varepsilon\} \subseteq \mathcal{A}. \quad (1.181)$$
一个集合 $\mathcal{A} \subseteq \mathcal{V}$ 是闭集，当且仅当 $\mathcal{A}$ 的补集 $\mathcal{V} \setminus \mathcal{A} = \{v \in \mathcal{V} : v \notin \mathcal{A}\}$ 是开集。

给定子集 $\mathcal{A} \subseteq \mathcal{B} \subseteq \mathcal{V}$，如果 $\mathcal{A}$ 是 $\mathcal{B}$ 与 $\mathcal{V}$ 中某个开集或闭集的交集，则 $\mathcal{A}$ 相对于 $\mathcal{B}$ 是开集或闭集。等价地，对于每个 $u \in \mathcal{A}$，存在一个选择的 $\varepsilon > 0$，使得：
$$\{v \in \mathcal{B} : \|u - v\| < \varepsilon\} \subseteq \mathcal{A}; \quad (1.183)$$
如果且仅如果 $\mathcal{A}$ 是 $\mathcal{B}$ 的子集且在 $\mathcal{V}$ 中是闭的，那么 $\mathcal{A}$ 是 $\mathcal{B}$ 的闭集。

对于子集 $\mathcal{A} \subseteq \mathcal{B} \subseteq \mathcal{V}$，定义 $\mathcal{A}$ 相对于 $\mathcal{B}$ 的闭包为所有满足 $\mathcal{A} \subseteq \mathcal{C} \subseteq \mathcal{B}$ 且 $\mathcal{C}$ 是 $\mathcal{B}$ 的闭集的交集。换句话说，这是包含 $\mathcal{A}$ 且相对于 $\mathcal{B}$ 的最小闭集。如果 $\mathcal{A}$ 相对于 $\mathcal{B}$ 的闭包是 $\mathcal{B}$ 本身，则 $\mathcal{A}$ 在 $\mathcal{B}$ 中是稠密的。

### 连续函数

设 $f : \mathcal{A} \rightarrow \mathcal{W}$ 是定义在某个子集 $\mathcal{A} \subseteq \mathcal{V}$ 上的函数。对于任意点 $u \in \mathcal{A}$，如果满足以下条件，则函数 $f$ 在 $u$ 处连续：对于每个 $\epsilon > 0$，存在 $\delta > 0$，使得：
$$\|f(v) - f(u)\| < \epsilon \eqno(1.184)$$
对于所有 $v \in \mathcal{A}$ 满足 $\|u - v\| < \delta$。如果 $f$ 在 $\mathcal{A}$ 的每个点上连续，那么就简单地说 $f$ 在 $\mathcal{A}$ 上连续。

对于一个定义在某个子集 $\mathcal{A} \subseteq \mathcal{V}$ 上的函数 $f : \mathcal{A} \rightarrow \mathcal{W}$，集合 $\mathcal{B} \subseteq \mathcal{W}$ 的原像定义为：
$$f^{-1}(\mathcal{B}) = \{ u \in \mathcal{A} : f(u) \in \mathcal{B} \}. \eqno(1.185)$$
函数 $f$ 在 $\mathcal{A}$ 上连续，当且仅当 $\mathcal{W}$ 中每个开集的原像相对于 $\mathcal{A}$ 是开集。

对于一个正实数 $\kappa$，定义在子集 $\mathcal{A} \subseteq \mathcal{V}$ 上的函数 $f : \mathcal{A} \rightarrow \mathcal{W}$ 是 $\kappa$-Lipschitz 函数，如果满足：
$$\|f(u) - f(v)\| \le \kappa \|u - v\| \eqno(1.186)$$
对于所有的 $u, v \in \mathcal{A}$。每个 $\kappa$-Lipschitz 函数必然连续。

### 紧致集合

一个集合 $\mathcal{A} \subseteq \mathcal{V}$ 是紧致的，当且仅当 $\mathcal{A}$ 中的每个序列都有一个收敛于向量 $u \in \mathcal{A}$ 的子序列。由于假设 $\mathcal{V}$ 是有限维的，根据 Heine-Borel 定理，一个集合 $\mathcal{A} \subseteq \mathcal{V}$ 是紧致的，当且仅当它既是闭的又是有界的。

对于本书的目的，关于连续函数和紧致集合的两个性质特别值得注意：

1. 如果 $\mathcal{A}$ 是紧致的，且 $f : \mathcal{A} \rightarrow \mathbb{R}$ 在 $\mathcal{A}$ 上连续，那么 $f$ 在 $\mathcal{A}$ 上同时取得最大值和最小值。
2. 如果 $\mathcal{A} \subset \mathcal{V}$ 是紧致的，且 $f : \mathcal{V} \to \mathcal{W}$ 在 $\mathcal{A}$ 上连续，那么其像集：
   $$f(\mathcal{A}) = \{f(u) : u \in \mathcal{A}\} \eqno(1.187)$$
   也是紧致的。换句话说，连续函数总是将紧致集映射到紧致集。

### 多元实函数的微分

在本书的后面几个场合中，将使用基本的多元微积分，而在这些情况下，只需考虑实值函数即可。

假设 $f : \mathbb{R}^n \to \mathbb{R}$，$x \in \mathbb{R}^n$ 是一个向量。若偏导数：
$$\partial_k f(x) = \lim_{\alpha \to 0} \frac{f(x + \alpha e_k) - f(x)}{\alpha} \eqno(1.188)$$
对于每个 $k \in \{1, \dots, n\}$ 都存在且有限，则定义梯度向量 $\nabla f(x)$ 为：
$$\nabla f(x) = (\partial_1 f(x), \dots, \partial_n f(x)) \eqno(1.189)$$
如果 $f$ 是 $\kappa$-Lipschitz 函数，则在梯度 $\nabla f(x)$ 有定义的 $x$ 处，必须满足：
$$\|\nabla f(x)\| \le \kappa. \quad (1.190)$$

函数 $f : \mathbb{R}^n \to \mathbb{R}$ 在向量 $x \in \mathbb{R}^n$ 处可微，当且仅当存在向量 $y \in \mathbb{R}^n$ 满足以下性质：对于每个收敛于 0 的向量序列 $(v_1, v_2, \dots)$，有：
$$\lim_{k \to \infty} \frac{|f(x + v_k) - f(x) - \langle y, v_k \rangle|}{\|v_k\|} = 0. \eqno(1.191)$$
在这种情况下，向量 $y$ 必定是唯一的，且可以写作 $y = (Df)(x)$。如果 $f$ 在 $x$ 处可微，则有：
$$(Df)(x) = \nabla f(x). \eqno(1.192)$$
可能存在梯度向量 $\nabla f(x)$ 在不可微点 $x$ 处有定义的情况，但如果函数 $x \to \nabla f(x)$ 在 $x$ 处连续，则 $f$ 必定在 $x$ 处可微。

最后，假设 $f: \mathbb{R}^n \rightarrow \mathbb{R}$ 是一个在向量 $x \in \mathbb{R}^n$ 处可导的函数，$g_1, \dots, g_n: \mathbb{R} \rightarrow \mathbb{R}$ 是在实数 $\alpha \in \mathbb{R}$ 处可导的函数，并且假设
$$x = (g_1(\alpha), \dots, g_n(\alpha)). \eqno(1.193)$$
对于微分的链式法则意味着函数 $h: \mathbb{R} \rightarrow \mathbb{R}$ 定义为
$$h(\eta) = f(g_1(\eta), \dots, g_n(\eta)) \eqno(1.194)$$
在 $\alpha$ 处可微分，其导数为
$$h'(\alpha) = \left\langle \nabla f(x), (g_1'(\alpha), \dots, g_n'(\alpha)) \right\rangle \eqno(1.195)$$

## 网络

设 $\mathcal{V}$ 为实数或复数向量空间，设 $\mathcal{A} \subseteq \mathcal{V}$ 为 $\mathcal{V}$ 的子集，设 $\|\cdot\|$ 为 $\mathcal{V}$ 上的范数，设 $\varepsilon > 0$ 为正实数。向量集合 $\mathcal{N} \subseteq \mathcal{V}$ 是 $\mathcal{A}$ 的 $\varepsilon$-网络，当且仅当对于每个向量 $u \in \mathcal{A}$，存在一个向量 $v \in \mathcal{N}$ 使得 $\|u - v\| \le \varepsilon$。对于 $\mathcal{A}$ 的一个 $\varepsilon$-网 $\mathcal{N}$ 来说，它是最小的当且仅当 $\mathcal{N}$ 是有限的，并且每个 $\varepsilon$-网都至少包含 $|\mathcal{N}|$ 个向量。

下面的定理给出了单位球的一个最小 $\varepsilon$-网中元素的上界
$$\mathcal{B}(\mathcal{X}) = \{x \in \mathcal{X} : \|x\| \le 1\} \eqno(1.196)$$
在复欧几里得空间中，相对于欧几里得范数。

**定理1.8 (Pisier).** 设 $\mathcal{X}$ 是一个复欧几里得空间，$n$ 是 $\mathcal{X}$ 的维数，$\varepsilon > 0$ 是一个正实数。相对于 $\mathcal{X}$ 上的欧几里得范数，存在一个 $\varepsilon$-网 $\mathcal{N} \subset \mathcal{B}(\mathcal{X})$ 使得单位球 $\mathcal{B}(\mathcal{X})$ 中
$$| \mathcal{N} | \le \left( 1 + \frac{2}{\varepsilon} \right)^{2n}. \eqno(1.197)$$

这个定理的证明不需要复杂的构造；可以将 $\mathcal{N}$ 选择为从单位球中选择的任意最大向量集合，对于其中的任意 $u, v \in \mathcal{N}$，满足 $\|u - v\| \ge \varepsilon$。这样的集合必然是 $\mathcal{B}(\mathcal{X})$ 的一个 $\varepsilon$-网，而 $|\mathcal{N}|$ 的上界是通过比较 $\mathcal{B}(\mathcal{X})$ 的体积和 $\mathcal{N}$ 中向量周围 $\varepsilon/2$ 球的并集的体积得到的（这些球是不相交的集合）。

## Borel集合和函数

在本小节中，$\mathcal{A} \subseteq \mathcal{V}$ 和 $\mathcal{B} \subseteq \mathcal{W}$ 将表示（不一定相等的）有限维实数或复数向量空间 $\mathcal{V}$ 和 $\mathcal{W}$ 的固定子集。

如果一个集合 $\mathcal{C} \subseteq \mathcal{A}$ 满足以下递归定义的一个或多个性质，则称 $\mathcal{C}$ 是 $\mathcal{A}$ 的一个 Borel 子集：

- 1. $\mathcal{C}$ 相对于 $\mathcal{A}$ 是一个开集。
- 2. $\mathcal{C}$ 是 $\mathcal{A}$ 的一个 Borel 子集的补集。
- 3. $\mathcal{C}$ 是 $\mathcal{A}$ 的可数个 Borel 子集的并集：
$$\mathcal{C} = \bigcup_{k=1}^{\infty} \mathcal{C}_k \eqno(1.198)$$ 
对于 $\{\mathcal{C}_1, \mathcal{C}_2, \dots\}$ 是 $\mathcal{A}$ 的可数个 Borel 子集的任意可数集合。

$\mathcal{A}$ 的所有 Borel 子集的集合记为 $\text{Borel}(\mathcal{A})$。一般来说，$\mathcal{A}$ 的 Borel 子集代表了一个丰富的集合。例如，相对于 $\mathcal{A}$ 的任何开集或闭集都是 Borel 集，任何可以通过选取可数个开集、闭集的并集、交集和补集得到的集合也是 Borel 集。

如果 $f : \mathcal{A} \rightarrow \mathcal{B}$ 是一个函数，那么 $f$ 是一个 Borel 函数当且仅当 $\mathcal{B}$ 的每个 Borel 子集的原像是 $\mathcal{A}$ 的一个 Borel 子集，即对于所有 $\mathcal{C} \in \text{Borel}(\mathcal{B})$，有 $f^{-1}(\mathcal{C}) \in \text{Borel}(\mathcal{A})$。如果 $f$ 是一个连续函数，那么 $f$ 也一定是一个 Borel 函数。另一种重要的 Borel 函数是任何形式的函数
$$f(x) = \chi_{\mathcal{C}}(x) y \eqno(1.199)$$ 
对于任意选择的 $y \in \mathcal{B}$ 和
$$\chi_{\mathcal{C}}(x) = \begin{cases} 1 & \text{如果 } x \in \mathcal{C} \\ 0 & \text{如果 } x \notin \mathcal{C} \end{cases} \eqno(1.200)$$ 
作为任意 Borel 子集 $\mathcal{C} \in \text{Borel}(\mathcal{A})$ 的特征函数。所有 Borel 函数 $f : \mathcal{A} \rightarrow \mathcal{B}$ 的集合具有各种封闭性质，包括以下性质：

- 1. 如果 $\mathcal{B}$ 是一个向量空间，$f, g : \mathcal{A} \rightarrow \mathcal{B}$ 是 Borel 函数，$\alpha$ 是一个标量（实数或复数，取决于 $\mathcal{B}$ 是实数空间还是复数空间），那么函数 $\alpha f$ 和 $f+g$ 也是 Borel 函数。
- 2. 如果 $\mathcal{B}$ 是 $\mathbb{L}(\mathcal{Z})$ 的子代数，其中 $\mathcal{Z}$ 是实数或复数的欧几里得空间，$f, g : \mathcal{A} \rightarrow \mathcal{B}$ 是 Borel 函数，那么函数 $h : \mathcal{A} \to \mathcal{B}$ 定义为 $h(x) = f(x)g(x)$ 对于所有 $x \in \mathcal{A}$ 也是 Borel 函数。（这包括特殊情况 $f, g : \mathcal{A} \to \mathbb{R}$ 和 $f, g : \mathcal{A} \to \mathbb{C}$。）

### Borel集合上的测度

Borel 测度（或简称为测度）是定义在 $\text{Borel}(\mathcal{A})$ 上的函数
$$\mu : \text{Borel}(\mathcal{A}) \to [0, \infty] \eqno(1.201)$$
且具有以下两个性质：

- 1. $\mu(\varnothing) = 0$。
- 2. 对于任意可数集合 $\{\mathcal{C}_1, \mathcal{C}_2, \dots\} \subseteq \text{Borel}(\mathcal{A})$ 的两两不相交的 Borel 子集，有
$$\mu \left( \bigcup_{k=1}^\infty \mathcal{C}_k \right) = \sum_{k=1}^\infty \mu(\mathcal{C}_k). \eqno(1.202)$$ 

术语概率测度也用来指代一个归一化的测度。存在一个定义在 $\text{Borel}(\mathbb{R})$ 上的测度 $\nu$，称为标准 Borel 测度[^3]，具有以下性质：
$$\nu([\alpha, \beta]) = \beta - \alpha \eqno(1.203)$$ 
对于所有的选择 $\alpha, \beta \in \mathbb{R}$ 且 $\alpha \le \beta$。

如果 $\mathcal{A}_1, \dots, \mathcal{A}_n$ 是（不一定相等的）有限维实数或复数向量空间的子集，并且
$$\mu_k : \text{Borel}(\mathcal{A}_k) \to [0, \infty] \eqno(1.204)$$ 
对于每个 $k \in \{1, \dots, n\}$，存在唯一确定的乘积测度
$$\mu_1 \times \dots \times \mu_n : \text{Borel}(\mathcal{A}_1 \times \dots \times \mathcal{A}_n) \to [0, \infty] \eqno(1.205)$$ 
使得
$$(\mu_1 \times \dots \times \mu_n)(\mathcal{B}_1 \times \dots \times \mathcal{B}_n) = \mu_1(\mathcal{B}_1) \dots \mu_n(\mathcal{B}_n) \tag{1.206}$$
对于所有 $\mathcal{B}_1 \in \text{Borel}(\mathcal{A}_1), \dots, \mathcal{B}_n \in \text{Borel}(\mathcal{A}_n)$。

[^3]: 标准 Borel 测度与众所周知的 Lebesgue 测度在每个 Borel 子集上一致。Lebesgue 测度也可以定义在一些不是 Borel 子集的 $\mathbb{R}$ 的子集上，这赋予它额外的性质，但在本书的上下文中不相关。

### Borel函数的积分

对于一些（但不是全部）Borel 函数 $f: \mathcal{A} \rightarrow \mathcal{B}$，以及 $\mu$ 是形式为 $\mu: \text{Borel}(\mathcal{A}) \rightarrow [0, \infty]$ 的 Borel 测度，可以定义积分
$$\int f(x) \mathrm{d}\mu(x), \tag{1.207}$$
当定义时，它是 $\mathcal{B}$ 的一个元素。

在本书的背景下，不需要详细了解定义的细节，但是一些读者可能会发现对定义的高级概述有助于将积分与直观意义联系起来。简而言之，通过对越来越多的函数进行积分的定义，首先从取非负实值的函数开始，然后通过取线性组合来处理向量（或算子）值函数。

- 1. **非负简单函数**。一个函数 $g: \mathcal{A} \rightarrow [0, \infty]$ 是一个非负简单函数，当且仅当它可以写成
$$g(x) = \sum_{k=1}^m \alpha_k \chi_k(x) \tag{1.208}$$
对于一个非负整数 $m$，不同的正实数 $\alpha_1, \dots, \alpha_m$，和特征函数 $\chi_1, \dots, \chi_k$ 给定为
$$\chi_k(x) = \begin{cases} 1 & \text{如果 } x \in \mathcal{C}_k \\ 0 & \text{如果 } x \notin \mathcal{C}_k \end{cases} \tag{1.209}$$
对于不相交的 Borel 集合 $\mathcal{C}_1, \dots, \mathcal{C}_m \in \text{Borel}(\mathcal{A})$。（当 $m=0$ 时，求和为空，这对应于 $g$ 恒等于零。）一个形式为 (1.208) 的非负简单函数 $g$ 对于一个测度 $\mu: \text{Borel}(\mathcal{A}) \rightarrow [0, \infty]$ 是可积的，当且仅当 $\mu(\mathcal{C}_k)$ 是有限的。对于每个 $k \in \{1, \dots, m\}$，在这种情况下，关于 $g$ 的积分 $\mu$ 被定义为
$$\int g(x) \mathrm{d} \mu(x) = \sum_{k=1}^{m} \alpha_k \mu(\mathcal{C}_k). \eqno(1.210)$$ 
这是一个明确定义的量，因为表达式 (1.208) 对于给定的简单函数 $g$ 是唯一的。

- 2. **非负的 Borel 函数**。对于给定的测度 $\mu: \text{Borel}(\mathcal{A}) \rightarrow [0, \infty]$，函数 $f: \mathcal{A} \rightarrow [0, \infty)$ 的积分被定义为
$$\int f(x) \mathrm{d} \mu(x) = \sup \int g(x) \mathrm{d} \mu(x), \quad (1.211)$$
其中上确界取自所有形式为 $g: \mathcal{A} \rightarrow [0, \infty)$ 的非负简单函数，满足对于所有 $x \in \mathcal{A}$，都有 $g(x) \leq f(x)$。如果且仅如果 (1.211) 中的值是有限的，则称 $f$ 是可积的。

- 3. **实数和复数的 Borel 函数**。对于一个测度 $\mu: \text{Borel}(\mathcal{A}) \rightarrow [0, \infty]$，一个 Borel 函数 $g: \mathcal{A} \rightarrow \mathbb{R}$ 是可积的，当且仅当存在可积的 Borel 函数 $f_0, f_1: \mathcal{A} \rightarrow [0, \infty)$，使得 $g = f_0 - f_1$，在这种情况下，对于 $\mu$，$g$ 的积分被定义为
$$\int g(x) \mathrm{d} \mu(x) = \int f_0(x) \mathrm{d} \mu(x) - \int f_1(x) \mathrm{d} \mu(x). \eqno(1.212)$$
类似地，对于一个测度 $\mu: \text{Borel}(\mathcal{A}) \rightarrow [0, \infty]$，一个 Borel 函数 $h: \mathcal{A} \rightarrow \mathbb{C}$ 是可积的，当且仅当存在可积的 Borel 函数 $g_0, g_1: \mathcal{A} \rightarrow \mathbb{R}$，使得 $h = g_0 + i g_1$，在这种情况下，对于 $\mu$，$h$ 的积分被定义为
$$\int h(x) \mathrm{d} \mu(x) = \int g_0(x) \mathrm{d} \mu(x) + i \int g_1(x) \mathrm{d} \mu(x). \eqno(1.213)$$ 

- 4. **任意的 Borel 函数**。对于给定的测度 $\mu: \text{Borel}(\mathcal{A}) \rightarrow [0, \infty]$，如果存在一组基 $\{w_1, \dots, w_m\}$ 属于 $\mathcal{W}$，使得 $\mathcal{B} \subseteq \mathcal{W}$，并且存在可积函数 $g_1, \dots, g_m : \mathcal{A} \rightarrow \mathbb{R}$ 或 $g_1, \dots, g_m : \mathcal{A} \rightarrow \mathbb{C}$ (取决于 $\mathcal{W}$ 是实数还是复数向量空间)，使得
$$f(x) = \sum_{k=1}^m g_k(x) w_k. \eqno(1.214)$$
在这种情况下，对于 $\mu, f$ 的积分被定义为
$$\int f(x) \mathrm{d} \mu(x) = \sum_{k=1}^{m} \left( \int g_k(x) \mathrm{d} \mu(x) \right) w_k. \quad (1.215)$$

这个列表中的第三和第四项导致唯一定义的积分并不是立即显然的，需要证明。关于以这种方式定义的积分的一些属性和约定的选择，针对本书的特定需求如下：

- 1. **线性性**。对于可积函数 $f$ 和 $g$，以及标量值 $\alpha$ 和 $\beta$，有
$$\int (\alpha f(x) + \beta g(x)) \mathrm{d}\mu(x) = \alpha \int f(x) \mathrm{d}\mu(x) + \beta \int g(x) \mathrm{d}\mu(x). \quad (1.216)$$

- 2. **标准 Borel 测度作为默认值**。在本书中，每当 $f : \mathbb{R} \to \mathbb{R}$ 是一个可积函数，$v$ 表示 $\mathbb{R}$ 上的标准 Borel 测度时，使用简写符号
$$\int f(\alpha) \mathrm{d}\alpha = \int f(\alpha) \mathrm{d}v(\alpha) \quad (1.217)$$
将被使用。事实上，每当 $f$ 是一个可积函数，对于通常研究的 Riemann 积分定义而言，Riemann 积分将与上述标准 Borel 测度定义的积分一致，因此这种简写符号不太可能导致混淆或歧义。

- 3. **子集的积分**。对于可积函数 $f : \mathcal{A} \to \mathcal{B}$ 和 Borel 子集 $\mathcal{C} \in \text{Borel}(\mathcal{A})$，定义如下
$$\int_{\mathcal{C}} f(x) \mathrm{d}\mu(x) = \int f(x) \chi_{\mathcal{C}}(x) \mathrm{d}\mu(x), \quad (1.218)$$
其中 $\chi_{\mathcal{C}}$ 是 $\mathcal{C}$ 的特征函数。符号
$$\int_{\beta}^{\gamma} f(\alpha) \mathrm{d}\alpha = \int_{[\beta,\gamma]} f(\alpha) \mathrm{d}\alpha \quad (1.219)$$
也用于 $f: \mathbb{R} \to \mathcal{B}$ 和 $\beta, \gamma \in \mathbb{R}$ 满足 $\beta \le \gamma$ 的情况。

4. 积分的顺序。假设 $\mathcal{A}_0 \subseteq \mathcal{V}_0$，$\mathcal{A}_1 \subseteq \mathcal{V}_1$，以及 $\mathcal{B} \subseteq \mathcal{W}$ 是有限维实数或复数向量空间的子集，为了简单起见，假设 $\mathcal{V}_0$ 和 $\mathcal{V}_1$ 要么都是实数，要么都是复数。如果 $\mu_0: \operatorname{Borel}\left(\mathcal{A}_0\right) \rightarrow[0, \infty]$ 和 $\mu_1: \operatorname{Borel}\left(\mathcal{A}_1\right) \rightarrow[0, \infty]$ 是 Borel 测度，$f: \mathcal{A}_0 \times \mathcal{A}_1 \rightarrow \mathcal{B}$ 是 Borel 函数，并且 $f$ 相对于乘积测度 $\mu_0 \times \mu_1$ 是可积的，那么根据 Fubini 定理，有

$$
\begin{aligned}
\int\left(\int f(x, y) \mathrm{d} \mu_0(x)\right) \mathrm{d} \mu_1(y) & =\int f(x, y) \mathrm{d}\left(\mu_0 \times \mu_1\right)(x, y) \\
& =\int\left(\int f(x, y) \mathrm{d} \mu_1(y)\right) \mathrm{d} \mu_0(x) .
\end{aligned}
\quad (1.220)
$$

## 凸集、锥体和函数

设 $\mathcal{V}$ 为实数或复数上的向量空间。如果对于所有向量 $u, v \in \mathcal{C}$ 和标量 $\lambda \in[0,1]$，都有

$$ \lambda u+(1-\lambda) v \in \mathcal{C} . \quad (1.221) $$

直观地说，这意味着对于集合 $\mathcal{C}$ 中的任意两个不同元素 $u$ 和 $v$，连接 $u$ 和 $v$ 的线段完全位于 $\mathcal{C}$ 内。任意凸集的交集也是凸集。

如果 $\mathcal{V}$ 和 $\mathcal{W}$ 是向量空间，都是实数或复数上的，且 $\mathcal{A} \subseteq \mathcal{V}$ 和 $\mathcal{B} \subseteq \mathcal{W}$ 是凸集，则集合

$$ \{u \oplus v: u \in \mathcal{A}, v \in \mathcal{B}\} \subseteq \mathcal{V} \oplus \mathcal{W} \quad (1.222) $$

也是凸集。此外，如果 $A \in \mathrm{L}(\mathcal{V}, \mathcal{W})$ 是一个算子，则集合

$$ \{A u: u \in \mathcal{A}\} \subseteq \mathcal{W} \quad (1.223) $$

同样是凸的。

如果对于 $u \in \mathcal{K}$ 和 $\lambda \geq 0$ 的所有选择，集合 $\mathcal{K} \subseteq \mathcal{V}$ 是一个锥体，那么由集合 $\mathcal{A} \subseteq \mathcal{V}$ 生成的锥体被定义为

$$ \operatorname{cone}(\mathcal{A})=\{\lambda u: u \in \mathcal{A}, \lambda \geq 0\} . \quad (1.224) $$

如果 $\mathcal{A}$ 是一个不包含 0 的紧致集合，那么 $\operatorname{cone}(\mathcal{A})$ 必然是一个闭集。一个凸锥体就是一个同时是凸的锥体。一个锥体 $\mathcal{K}$ 是凸的当且仅当它对加法封闭，也就是说对于每个选择的 $u, v \in \mathcal{K}$，都有 $u+v \in \mathcal{K}$。

一个函数 $f: \mathcal{C} \rightarrow \mathbb{R}$ 在一个凸集 $\mathcal{C} \subseteq \mathcal{V}$ 上定义，如果不等式成立，则它是一个凸函数

$$ f(\lambda u+(1-\lambda) v) \leq \lambda f(u)+(1-\lambda) f(v) \quad (1.225) $$

对于所有的 $u, v \in \mathcal{C}$ 和 $\lambda \in[0,1]$。一个函数 $f: \mathcal{C} \rightarrow \mathbb{R}$ 在一个凸集 $\mathcal{C} \subseteq \mathcal{V}$ 上定义，如果不等式成立，则它是一个中点凸函数

$$ f\left(\frac{u+v}{2}\right) \leq \frac{f(u)+f(v)}{2} \quad (1.226) $$

对于所有的 $u, v \in \mathcal{C}$。每一个连续的中点凸函数都是凸函数。

一个函数 $f: \mathcal{C} \rightarrow \mathbb{R}$ 在一个凸集 $\mathcal{C} \subseteq \mathcal{V}$ 上定义，如果 $-f$ 是凸函数，则它是一个凹函数。等价地，如果对于所有的 $u, v \in \mathcal{C}$ 和 $\lambda \in[0,1]$，不等式 (1.225) 的反向成立，则 $f$ 是凹函数。类似地，一个函数 $f: \mathcal{C} \rightarrow \mathbb{R}$ 在一个凸集 $\mathcal{C} \subseteq \mathcal{V}$ 上定义，如果 $-f$ 是一个中点凸函数，则它是一个中点凹函数，因此每一个连续的中点凹函数都是凹函数。

### 凸包

对于任意字母表 $\Sigma$，向量 $p \in \mathbb{R}^{\Sigma}$ 被称为概率向量，如果它满足对于所有的 $a \in \Sigma$，都有 $p(a) \geq 0$，并且

$$ \sum_{a \in \Sigma} p(a)=1. \quad (1.227) $$

所有这样的向量的集合将被表示为 $\mathcal{P}(\Sigma)$。

对于任意向量空间 $\mathcal{V}$ 和任意子集 $\mathcal{A} \subseteq \mathcal{V}$，$\mathcal{A}$ 中向量的凸组合是指形如

$$ \sum_{a \in \Sigma} p(a) u_{a}, \quad (1.228) $$

其中选择了一个字母表 $\Sigma$，一个概率向量 $p \in \mathcal{P}(\Sigma)$，以及一个集合

$$ \left\{u_{a}: a \in \Sigma\right\} \subseteq \mathcal{A} \quad (1.229) $$

中的向量的表达式。

集合 $A$ 的凸包，表示为 $\operatorname{conv}(A)$，是包含 $A$ 的所有凸集的交集。集合 $\operatorname{conv}(A)$ 等于所有可以表示为 $A$ 中元素的凸组合的向量的集合。（即使 $A$ 是无限集合，这也是成立的。）集合 $A$ 的凸包 $\operatorname{conv}(A)$ 本身不一定是闭集。然而，如果 $A$ 是紧致的，则 $\operatorname{conv}(A)$ 也是紧致的。

下面的定理给出了一个上界，用于确定在生成给定集合的凸包中的每个点时，必须对多少个元素进行凸组合。该定理涉及到仿射子空间的概念：如果存在一个维度为 $n$ 的子空间 $W \subseteq \mathcal{V}$ 和一个向量 $u \in \mathcal{V}$，那么集合 $\mathcal{U}=\{u+v:v \in W\}$ 是 $\mathcal{V}$ 的一个维度为 $n$ 的仿射子空间。

$$ \mathcal{U} = \{u+v : v \in W\} . \quad (1.230) $$

**定理1.9（Carathéodory定理）**。设 $\mathcal{V}$ 为一个实数向量空间，$A$ 为 $\mathcal{V}$ 的一个子集。假设 $A$ 还包含在一个维度为 $n$ 的仿射子空间中。对于凸包 $\operatorname{conv}(A)$ 中的每个向量 $v \in \operatorname{conv}(A)$，存在 $m \le n+1$ 个向量 $u_1, \dots, u_m \in A$ 使得 $v \in \operatorname{conv} \{u_1, \dots, u_m\}$。

### 极点

对于凸集 $\mathcal{C}$ 中的点 $w \in \mathcal{C}$，如果对于每个表达式

$$ w = \lambda u + (1 - \lambda)v \quad (1.231) $$

其中 $u, v \in \mathcal{C}$ 且 $\lambda \in (0, 1)$，有 $u = v = w$。换句话说，极点是那些不在 $\mathcal{C}$ 的两个不同点之间的元素。

以下定理说明了每个凸且紧致的子集在实数或复数上的有限维向量空间中都等于其极点的凸包。

**定理1.10（明可夫斯基）**。设 $\mathcal{V}$ 是实数或复数上的有限维向量空间， $\mathcal{C} \subseteq \mathcal{V}$ 是一个紧致且凸的集合，$A \subset \mathcal{C}$ 是 $\mathcal{C}$ 的极点集。则有 $\mathcal{C} = \operatorname{conv}(A)$。

凸集和紧致集的几个例子，以及它们的极点的鉴定：

- 1. 谱范数单位球。对于任意复欧几里得空间 $\mathcal{X}$，集合
   $$\{X \in \mathrm{L}(\mathcal{X}) : \|X\| \le 1\} \quad (1.232)$$
   是一个凸集和紧致集。这个集合的极点是 $\mathcal{X}$ 的酉算子 $\mathrm{U}(\mathcal{X})$。
- 2. 迹范数单位球。对于任意复欧几里得空间 $\mathcal{X}$，集合
   $$\{X \in \mathrm{L}(\mathcal{X}) : \|X\|_1 \le 1\} \quad (1.233)$$
   是一个凸集和紧致集。这个集合的极点是那些形如 $uv^*$ 的算子，其中 $u, v \in \mathcal{X}$ 是单位向量。
- 3. 密度算子。对于任意复欧几里得空间 $\mathcal{X}$，作用于 $\mathcal{X}$ 的密度算子集合 $\mathrm{D}(\mathcal{X})$ 是凸集和紧致集。$\mathrm{D}(\mathcal{X})$ 的极点与秩一投影算子重合。这些算子是形如 $uu^*$ 的算子，其中 $u \in \mathcal{X}$ 是单位向量。
- 4. 概率向量。对于任意字母表 $\Sigma$，概率向量集合 $\mathcal{P}(\Sigma)$ 是凸的且紧致的。该集合的极端点是标准基 $\{e_a : a \in \Sigma\}$ of $\mathbb{R}^\Sigma$ 的元素。

## 超平面分离和极小极大定理

实欧几里得空间中的凸集具有一个基本重要的性质：在实欧几里得空间中，每个位于给定凸集之外的向量都可以通过一个超平面与该凸集分离。也就是说，如果底层的实欧几里得空间的维度为 $n$，则存在一个维度为 $n-1$ 的仿射子空间将整个空间分成两个半空间，一个包含凸集，另一个包含位于凸集之外的选择点。以下定理表示了这个事实的一个具体表述。

**定理 1.11（超平面分离定理）**。设 $\mathcal{V}$ 为实欧几里得空间，设 $\mathcal{C} \subset \mathcal{V}$ 为 $\mathcal{V}$ 的闭凸子集，设 $u \in \mathcal{V}$ 为一个向量，满足 $u \in \mathcal{C}^c$。存在一个向量 $v \in \mathcal{V}$ 和一个标量 $\alpha \in \mathbb{R}$，使得
$$\langle v, u\rangle < \alpha \leq \langle v, w\rangle \quad (1.234)$$
对于所有的 $w \in \mathcal{C}$。如果 $\mathcal{C}$ 是一个锥体，那么可以选择 $v$ 使得 (1.234) 成立，其中 $\alpha = 0$。

在量子信息理论中，还有一个关于凸集的定理。

**定理 1.12 (Sion的极小极大定理)**。 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为实数或复数欧几里得空间，设 $\mathcal{A} \subseteq \mathcal{X}$ 和 $\mathcal{B} \subseteq \mathcal{Y}$ 为凸集，其中 $\mathcal{B}$ 是紧致的，且设 $f : \mathcal{A} \times \mathcal{B} \rightarrow \mathbb{R}$ 为一个连续函数，满足：

- 1. $x \mapsto f(x, y)$ 在 $\mathcal{A}$ 上是一个凹函数，对于所有的 $y \in \mathcal{B}$，且
- 2. $y \mapsto f(x, y)$ 在 $\mathcal{B}$ 上是一个凸函数，对于所有的 $x \in \mathcal{A}$。

有以下关系：

$$\inf_{x \in \mathcal{A}} \max_{y \in \mathcal{B}} f(x, y) = \max_{y \in \mathcal{B}} \inf_{x \in \mathcal{A}} f(x, y). \quad (1.235)$$ 

### 1.2.2 半定规划

半定规划的范式在量子信息理论中有许多应用，包括分析和计算。本节描述了一个适用于本书中主要应用的半定规划的表述。

### 与半定规划相关的定义

设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为一个保持共轭的映射，$A \in \mathrm{Herm}(\mathcal{X})$ 和 $B \in \mathrm{Herm}(\mathcal{Y})$ 为厄米算子。半定规划是一个三元组 $(\Phi, A, B)$，与以下一对优化问题相关：

| 原始问题 | 对偶问题 |
| :--- | :--- |
| 最大化： $\langle A, X \rangle$ | 最小化： $\langle B, Y \rangle$ |
| 约束条件： $\Phi(X) = B$ | 约束条件： $\Phi^*(Y) \ge A$ |
| $X \in \mathrm{Pos}(\mathcal{X})$ | $Y \in \mathrm{Herm}(\mathcal{Y})$ |

考虑到这些问题，我们定义了原始可行集 $\mathcal{A}$ 和对偶可行集 $\mathcal{B}$ 如下：

$$ \mathcal{A} = \{ X \in \mathrm{Pos}(\mathcal{X}) : \Phi(X) = B \}, \quad \mathcal{B} = \{ Y \in \mathrm{Herm}(\mathcal{Y}) : \Phi^*(Y) \ge A \}. \quad (1.236) $$

算子 $X \in \mathcal{A}$ 和 $Y \in \mathcal{B}$ 分别被称为原始可行和对偶可行。

从 $\mathrm{Herm}(\mathcal{X})$ 到 $\mathbb{R}$ 的函数 $X \mapsto \langle A, X \rangle$ 被称为原始目标函数，从 $\mathrm{Herm}(\mathcal{Y})$ 到 $\mathbb{R}$ 的函数 $Y \mapsto \langle B, Y \rangle$ 被称为对偶目标函数。与原始问题和对偶问题相关的最优值被定义为

$$ \alpha = \sup \{ \langle A, X \rangle : X \in \mathcal{A} \} \text{ 和 } \beta = \inf \{ \langle B, Y \rangle : Y \in \mathcal{B} \}, \quad (1.237) $$

分别。（如果 $\mathcal{A} = \emptyset$ 或 $\mathcal{B} = \emptyset$，则分别定义 $\alpha = -\infty$ 和 $\beta = \infty$。）

### 半定规划的对偶性

半定规划与之相关的是一种对偶性的概念，它指的是原始问题和对偶问题之间的特殊关系。

对于所有的半定规划，弱对偶性是成立的，即原始最优解永远不会超过对偶最优解。更简洁地说，必然成立 $\alpha \le \beta$。这意味着每个对偶可行算子 $Y \in \mathcal{B}$ 都提供了对值 $\langle A, X \rangle$ 的一个上界，这个值是在所有原始可行算子 $X \in \mathcal{A}$ 的选择中可以实现的。同样地，每个原始可行算子 $X \in \mathcal{A}$ 都提供了对值 $\langle B, Y \rangle$ 的一个下界，这个值是在所有对偶可行算子 $Y \in \mathcal{B}$ 的选择中可以实现的。

原始问题和对偶问题的最优解并不总是相等的，但对于许多在应用中自然产生的半定规划问题，原始问题和对偶问题的最优解是相等的。这种情况被称为强对偶性。下面的定理给出了保证强对偶性的一组条件。

**定理 1.13（半定规划的斯莱特定理）**。 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为一个保持共轭对称性的映射，设 $A \in \mathrm{Herm}(\mathcal{X})$ 和 $B \in \mathrm{Herm}(\mathcal{Y})$ 为厄米算子。设 $\mathcal{A}, \mathcal{B}, \alpha$ 和 $\beta$ 如上所述，对于半定规划问题 $(\Phi, A, B)$，有以下两个蕴含关系：

- 1. 如果 $\alpha$ 是有限的，并且存在一个算子 $Y \in \mathrm{Herm}(\mathcal{Y})$ 使得 $\Phi^*(Y) > A$, 那么 $\alpha = \beta$ 并且存在一个算子 $X \in \mathcal{A}$ 使得 $\langle A, X \rangle = \alpha$。
- 2. 如果 $\beta$ 是有限的，并且存在一个算子 $X \in \mathrm{Pd}(\mathcal{X})$ 使得 $\Phi(X) = B$, 那么 $\alpha = \beta$ 并且存在一个算子 $Y \in \mathcal{B}$ 使得 $\langle B, Y \rangle = \beta$。

在原始问题和对偶问题的最优值相等，并且在某些可行算子的选择下都能达到的情况下，这些算子之间必须存在一个简单的关系。这个关系被称为互补松弛条件，并且可以通过以下命题来表达。

**命题1.14（半定规划的互补松弛性）。** 让 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，让 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 是一个保持共轭对称性的映射，让 $A \in \text{Herm}(\mathcal{X})$ 和 $B \in \text{Herm}(\mathcal{Y})$ 是厄米算子。让 $\mathcal{A}$ 和 $\mathcal{B}$ 是与半定规划 $(\Phi, A, B)$ 相关的原始可行集和对偶可行集，并假设 $X \in \mathcal{A}$ 和 $Y \in \mathcal{B}$ 满足 $\langle A, X \rangle = \langle B, Y \rangle$。有以下关系：

$$\Phi^*(Y)X = AX. \qquad (1.238)$$

## 半定规划的简化形式和替代表达式

半定规划通常以比 $(\Phi, A, B)$ 的精确规范稍微不正式的方式呈现，其中 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 是一个保持共轭对称性的映射，$A \in \text{Herm}(\mathcal{X})$ 和 $B \in \text{Herm}(\mathcal{Y})$ 是厄米算子。相反，原始问题和对偶问题直接陈述，通常以简化形式呈现，有时留给读者来制定与简化问题相对应的 $(\Phi, A, B)$ 三元组。

以下是两个半定规划的示例，两种情况下都包括它们的正式规范和简化形式。

**例1.15（迹范数的半定规划）。** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$K \in \text{L}(\mathcal{X}, \mathcal{Y})$ 为任意算子。定义一个保持共轭对称性的映射 $\Phi \in \text{T}(\mathcal{X} \oplus \mathcal{Y})$ 作为：

$$ \Phi \begin{pmatrix} X & \cdot \\ \cdot & Y \end{pmatrix} = \begin{pmatrix} X & 0 \\ 0 & Y \end{pmatrix} \qquad (1.239) $$

对于所有的 $X \in \text{L}(\mathcal{X})$ 和 $Y \in \text{L}(\mathcal{Y})$，其中点表示 $\text{L}(\mathcal{X}, \mathcal{Y})$ 和 $\text{L}(\mathcal{Y}, \mathcal{X})$ 中被 $\Phi$ 有效清零的元素。映射 $\Phi$ 是自伴的。同时定义 $A, B \in \text{Herm}(\mathcal{X} \oplus \mathcal{Y})$ 为：

$$ A = \frac{1}{2} \begin{pmatrix} 0 & K^* \\ K & 0 \end{pmatrix} \quad \text{和} \quad B = \begin{pmatrix} 1_{\mathcal{X}} & 0 \\ 0 & 1_{\mathcal{Y}} \end{pmatrix} . \qquad (1.240) $$

### 与半定规划相关的原始问题和对偶问题

$(\Phi, A, B)$ 经过一些简化后，可以表示如下：

| 原始问题 | 对偶问题 |
| :--- | :--- |
| 最大化: $\frac{1}{2}\langle K, Z \rangle + \frac{1}{2}\langle K^*, Z^* \rangle$ | 最小化: $\frac{1}{2}\text{Tr}(X) + \frac{1}{2}\text{Tr}(Y)$ |
| 受限于: $\begin{pmatrix} 1_{\mathcal{X}} & Z^* \\ Z & 1_{\mathcal{Y}} \end{pmatrix} \geq 0$, | 受限于: $\begin{pmatrix} X & -K^* \\ -K & Y \end{pmatrix} \geq 0$, |
| $Z \in \mathrm{L}(\mathcal{X}, \mathcal{Y}).$ | $X \in \text{Pos}(\mathcal{X})$, $Y \in \text{Pos}(\mathcal{Y}).$ |

对于所有的 $K$ 选择，原始和对偶最优解都相等，且由以下给出（给定 $K$ 的奇异值分解，可以构造一个实现该值的原始可行点和对偶可行点）。一种表达这个半定规划的标准方法是仅列出上述简化的原始和对偶问题，让三元组 $(\Phi, A, B)$ 被隐式指定。

**例1.16（带不等式约束的半定规划）。** 设 $\mathcal{X}$, $\mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间，设 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 和 $\Psi \in \mathrm{T}(\mathcal{X}, \mathcal{Z})$ 为厄米保持映射，设 $A \in \text{Herm}(\mathcal{X}), B \in \text{Herm}(\mathcal{Y})$, 和 $C \in \text{Herm}(\mathcal{Z})$ 是厄米算子。定义一个映射：

$$\Xi \in \mathrm{T}(\mathcal{X} \oplus \mathcal{Z}, \mathcal{Y} \oplus \mathcal{Z}) \qquad (1.241)$$

为：

$$\Xi\begin{pmatrix} X & \cdot \\ \cdot & Z \end{pmatrix} = \begin{pmatrix} \Phi(X) & 0 \\ 0 & \Psi(X) + Z \end{pmatrix} \qquad (1.242)$$

（类似于前面的例子，$\Xi$ 的参数中的点表示 $\mathrm{L}(\mathcal{X}, \mathcal{Z})$ 和 $\mathrm{L}(\mathcal{Z}, \mathcal{X})$ 中的任意元素，$\Xi$ 不依赖于这些元素。）对于 $\Xi$，其共轭映射 $\Xi^* \in \mathrm{T}(\mathcal{Y} \oplus \mathcal{Z}, \mathcal{X} \oplus \mathcal{Z})$ 为：

$$\Xi^*\begin{pmatrix} Y & \cdot \\ \cdot & Z \end{pmatrix} = \begin{pmatrix} \Phi^*(Y) + \Psi^*(Z) & 0 \\ 0 & Z \end{pmatrix}. \qquad (1.244)$$

由映射 $\Xi$ 指定的半定规划的原始问题和对偶问题，以及厄米算子

$$\begin{pmatrix} A & 0 \\ 0 & 0 \end{pmatrix} \in \operatorname{Herm}(\mathcal{X} \oplus \mathcal{Z}) \quad \text{和} \quad \begin{pmatrix} B & 0 \\ 0 & C \end{pmatrix} \in \operatorname{Herm}(\mathcal{Y} \oplus \mathcal{Z}), \qquad (1.245)$$

可以简化如下：

| 原始问题 | 对偶问题 |
| :--- | :--- |
| 最大化： $\langle A, X \rangle$ | 最小化： $\langle B, Y \rangle + \langle C, Z \rangle$ |
| 约束条件： $\Phi(X) = B$,<br>$\Psi(X) \le C$,<br>$X \in \operatorname{Pos}(\mathcal{X})$. | 约束条件： $\Phi^*(Y) + \Psi^*(Z) \ge A$,<br>$Y \in \operatorname{Herm}(\mathcal{Y})$,<br>$Z \in \operatorname{Pos}(\mathcal{Z})$. |

有时候，考虑这种形式的半定规划问题是方便的，这种问题在原始问题中包括了等式和不等式约束，而不仅仅是等式约束。

### 1.2.3 概率论

概率论中的概念将在本书的大部分内容中起重要作用。对于字母表或其他有限集合上的概率分布被视为具有基本重要性；当考虑信息论任务和设置时，它们自然而然地出现。假设读者对于具有有限个元素的集合上的基本概率论有所了解。使用概率论的语言来讨论 Borel 测度的性质也是方便的。

### 随机变量相对于概率测度分布

假设 $\mathcal{A}$ 是一个有限维实数或复数向量空间 $\mathcal{V}$ 的子集，$\mu: \operatorname{Borel}(\mathcal{A}) \to [0, 1]$ 是一个概率测度（即 $\mu$ 是一个归一化的 Borel 测度）。相对于 $\mu$ 分布的随机变量 $X$ 是一个形式为实值、可积的 Borel 函数：

$$X : \mathcal{A} \to \mathbb{R}, \qquad (1.246)$$

通常被视为表示某种随机过程的结果。对于实数的每个 Borel 子集 $\mathcal{B} \subseteq \mathbb{R}$，$X$ 取值在 $\mathcal{B}$ 的概率被定义为：

$$\operatorname{Pr}(X \in \mathcal{B})=\mu\left(\left\{u \in \mathcal{A}: X(u) \in \mathcal{B}\right\}\right). \qquad (1.247)$$

为了方便表示，人们经常写出如下表达式：

$$\operatorname{Pr}(X \geq \beta) \quad \text{和} \quad \operatorname{Pr}(|X-\beta| \geq \varepsilon), \qquad (1.248)$$

这些表达式的含义是 $\operatorname{Pr}(X \in \mathcal{B})$，其中

$$\mathcal{B}=\{\alpha \in \mathbb{R}: \alpha \geq \beta\} \quad \text{和} \quad \mathcal{B}=\{\alpha \in \mathbb{R}:|\alpha-\beta| \geq \varepsilon\} \qquad (1.249)$$

分别。其他类似形式的表达式以类似的方式解释。

随机变量 $X$ 的期望值（或均值），相对于概率测度 $\mu: \text{Borel}(\mathcal{A}) \rightarrow [0, 1]$，定义为：

$$\mathrm{E}(X)=\int X(v) \mathrm{d} \mu(v). \qquad (1.250)$$

如果 $X$ 是一个取非负实值的随机变量，则有：

$$\mathrm{E}(X)=\int_{0}^{\infty} \operatorname{Pr}(X \geq \lambda) \mathrm{d} \lambda. \qquad (1.251)$$

### 离散分布的随机变量

对于给定的字母表 $\Sigma$ 和概率向量 $p \in \mathcal{P}(\Sigma)$，可以类似地定义一个相对于 $p$ 分布的随机变量 $X$，就像相对于 Borel 测度分布的随机变量一样。特别地，这样的随机变量是以下形式的函数：

$$X: \Sigma \rightarrow \mathbb{R}, \qquad (1.252)$$

对于每个子集 $\Gamma \subseteq \Sigma$，我们写：

$$\operatorname{Pr}(X \in \Gamma)=\sum_{a \in \Gamma} p(a). \qquad (1.253)$$

在这种情况下，$X$ 的期望值（或平均值）是：

$$\mathrm{E}(X)=\sum_{a \in \Sigma} p(a) X(a). \qquad (1.254)$$

从某种意义上说，分布在概率向量形式的随机变量与分布在 Borel 概率测度的随机变量之间并没有根本上的区别。事实上，可以考虑集合 $\{1, \dots, n\} \subset \mathbb{R}$ 对于某个正整数 $n$ 的选择，并观察每个子集也是这个集合的 Borel 子集。Borel 概率测度 $\mu : \text{Borel}(\{1, \dots, n\}) \to [0, 1]$ 通过以下方程式与所有概率向量 $p \in \mathcal{P}(\{1, \dots, n\})$ 完全一致：

$$ \mu(B) = \sum_{b \in B} p(b) \quad \text{和} \quad p(a) = \mu(\{a\}), \qquad (1.257) $$

对于每个 $B \in \text{Borel}(\{1, \dots, n\})$ 和 $a \in \{1, \dots, n\}$。因此，通过将任意字母表 $\Sigma$ 与集合 $\{1, \dots, n\}$ 相关联，一个分布在概率向量 $p \in \mathcal{P}(\Sigma)$ 上的随机变量可以由一个分布在 Borel 概率测度上的随机变量表示。

### 向量和算子值随机变量

有时候定义取向量或算子值而不是实数值的随机变量更加方便。这种类型的随机变量在本书中总是明确地以普通随机变量（即取实数值的变量）的形式给出。例如，给定随机变量 $X_1, \dots, X_n$ 和 $Y_1, \dots, Y_n$，对于某个正整数 $n$，可以称之为向量值随机变量：

$$ (X_1, \dots, X_n) \in \mathbb{R}^n \quad \text{且} \quad (X_1 + iY_1, \dots, X_n + iY_n) \in \mathbb{C}^n \qquad (1.258) $$

术语“随机变量”的默认含义应理解为指实值随机变量，而在刚才描述的方式中获得的随机变量则称为向量值随机变量。

### 独立同分布的随机变量

如果且仅如果，对于每个 Borel 子集 $\mathcal{A, B} \subseteq \mathbb{R}$ 的选择，有：
$$\Pr((X, Y) \in \mathcal{A} \times \mathcal{B}) = \Pr(X \in \mathcal{A}) \Pr(Y \in \mathcal{B}) \qquad (1.259)$$
则称两个随机变量 $X$ 和 $Y$ 是独立的。如果且仅如果，对于每个 Borel 子集 $\mathcal{A} \subseteq \mathbb{R}$，有：
$$\Pr(X \in \mathcal{A}) = \Pr(Y \in \mathcal{A}) \qquad (1.260)$$
则称它们是相同分布的。

一般地，这些条件不要求 $X$ 和 $Y$ 相对于相同的 Borel 测度定义。在这两种情况下，这些概念可以直接推广到多于两个随机变量，以及向量值随机变量。假设 $\mathcal{A}$ 是有限维实数或复数向量空间的子集，$\mu: \text{Borel}(\mathcal{A}) \to [0, 1]$ 是一个概率测度，$Y: \mathcal{A} \to \mathbb{R}$ 是一个相对于 $\mu$ 分布的随机变量。对于任意选择的正整数 $n$，可以考虑独立同分布的随机变量 $X_1, \dots, X_n$，每个都以与 $Y$ 相同的方式分布。

为了本书的目的，可以假设没有损失一般性，这意味着 $X_1, \dots, X_n$ 是形式为 $X_k : \mathcal{A}^n \to \mathbb{R}$ 的 Borel 函数，并且被定义为：
$$X_k(u_1, \dots, u_n) = Y(u_k) \qquad (1.262)$$
对于每个 $k$ 和每个 $(u_1, \dots, u_n) \in \mathcal{A}^n$。此外，每个 $X_k$ 被理解为相对于 $\mathcal{A}^n$ 上的 $n$ 重乘积测度 $\mu \times \dots \times \mu$ 定义。本质上，这个形式化规范代表了简单而直观的概念，即 $X_1, \dots, X_n$ 是随机变量 $Y$ 的不相关副本。

## 一些基本定理

一些关于随机变量的基本定理将在本书后面使用。虽然这些定理适用于更一般的随机变量概念，但下面的定理陈述应该被理解为适用于相对于 Borel 概率测度分布的随机变量（包括相对于概率向量 $p \in \mathcal{P}(\Sigma)$ 分布的随机变量这种特殊情况）。

本小节中要阐述的第一个定理是马尔可夫不等式，它提供了一个有时粗糙的上界，用于描述非负随机变量超过给定阈值的概率。

**定理 1.17（马尔可夫不等式）。** 设 $X$ 是一个取非负实值的随机变量，$\epsilon > 0$ 是一个正实数。有以下关系成立：
$$ \operatorname{Pr}(X \ge \epsilon) \le \frac{\mathrm{E}(X)}{\epsilon} \qquad (1.263) $$

下一个定理被称为詹森不等式，它涉及到一个凸函数应用于随机变量的期望值。

**定理 1.18（詹森不等式）。** 假设 $X$ 是一个随机变量，$f : \mathbb{R} \to \mathbb{R}$ 是一个凸函数。有以下关系成立：
$$ f(\mathrm{E}(X)) \le \mathrm{E}(f(X)) \qquad (1.264) $$

另外两个定理——被称为大数定律和霍夫丁不等式——提供了关于独立同分布随机变量集合的平均值与其均值之间偏差的界限。

**定理 1.19（大数定律）。** 对于每个正整数 $n$，令 $X_1, \dots, X_n$ 是独立同分布的随机变量，且具有均值 $\alpha$。对于每个正实数 $\epsilon > 0$，有：
$$ \lim_{n \to \infty} \operatorname{Pr} \left( \left| \frac{X_1 + \dots + X_n}{n} - \alpha \right| \ge \epsilon \right) = 0. \qquad (1.265) $$

**定理 1.20（Hoeffding 不等式）。** 令 $X_1, \dots, X_n$ 是独立同分布的随机变量，取值在区间 $[0, 1]$ 之间，并且具有均值 $\alpha$。对于每个正实数 $\epsilon > 0$，有：
$$ \operatorname{Pr} \left( \left| \frac{X_1 + \dots + X_n}{n} - \alpha \right| \ge \epsilon \right) \le 2 \exp(-2n\epsilon^2). \qquad (1.266) $$

## 高斯测度和正态分布随机变量

标准高斯测度在 $\mathbb{R}$ 上是 Borel 概率测度
$$\gamma : \operatorname{Borel}(\mathbb{R}) \to [0, 1] \tag{1.267}$$
被定义为
$$\gamma(\mathcal{A}) = \frac{1}{\sqrt{2\pi}} \int_{\mathcal{A}} \exp \left( -\frac{\alpha^{2}}{2} \right) d\alpha \tag{1.268}$$
对于每个 $\mathcal{A} \in \operatorname{Borel}(\mathbb{R})$，其中积分是相对于标准 Borel 测度在 $\mathbb{R}$ 上进行的。这是一个良定义的测度的事实是由于观察到的函数
$$\alpha \to \begin{cases} \frac{1}{\sqrt{2\pi}} \exp \left( -\frac{\alpha^{2}}{2} \right) & \text{if } \alpha \in \mathcal{A} \\ 0 & \text{否则} \end{cases} \tag{1.269}$$
对于每个 Borel 子集 $\mathcal{A} \subset \mathbb{R}$，函数是可积的 Borel 函数，并且它是概率测度的事实是由高斯积分得出的
$$\int_{-\infty}^{\infty} \exp \left( -\frac{\alpha^{2}}{2} \right) d\alpha = \sqrt{2\pi}. \tag{1.270}$$
如果随机变量 $X$ 是由恒等函数 $X(\alpha) = \alpha$ 给出，并且相对于标准高斯测度 $\gamma$ 在 $\mathbb{R}$ 上分布，则它是一个标准正态随机变量。

以下积分是关于标准正态随机变量推理时有用的许多类似积分之一：

- 1. 对于每个正实数 $\lambda > 0$ 和每个实数 $\beta \in \mathbb{R}$，有
$$\int_{-\infty}^{\infty} \exp \left( -\lambda \alpha^{2} + \beta \alpha \right) d\alpha = \sqrt{\frac{\pi}{\lambda}} \exp \left( \frac{\beta^{2}}{4\lambda} \right). \tag{1.271}$$
- 2. 对于每个正整数 $n$，它成立
$$\int_{0}^{\infty} \alpha^{n} d\gamma(\alpha) = \frac{2^{\frac{n}{2}} \Gamma \left( \frac{n+1}{2} \right)}{2 \sqrt{\pi}}, \tag{1.272}$$
其中 $\Gamma$-函数可以在正半整数点上定义如下：
$$\Gamma\left(\frac{n+1}{2}\right) = \begin{cases} \sqrt{\pi} & \text{if } n=0 \\ 1 & \text{if } n=1 \\ \frac{n-1}{2} \Gamma\left(\frac{n-1}{2}\right) & \text{如果 } n \ge 2。 \end{cases} \tag{1.273}$$
- 3. 对于每个正实数 $\lambda > 0$ 和每对实数 $\beta_0, \beta_1 \in \mathbb{R}$，满足
$$\int_{\beta_0}^{\beta_1} \alpha \exp(-\lambda \alpha^2) \, d\alpha = \frac{1}{2\lambda} \exp\left(-\lambda \beta_0^2\right) - \frac{1}{2\lambda} \exp\left(-\lambda \beta_1^2\right). \tag{1.274}$$
这个公式也适用于 $\beta_0$ 和 $\beta_1$ 的无穷大值，自然解释为 $\exp(-\infty) = 0$。

对于每个正整数 $n$，$\mathbb{R}^n$ 上的标准高斯测度 Borel 概率测度
$$\gamma_n : \text{Borel}(\mathbb{R}^n) \to [0, 1] \tag{1.275}$$
通过将 $\gamma$ 的 $n$ 次乘积测度与自身相乘获得。等价地说，
$$\gamma_n(\mathcal{A}) = (2\pi)^{-\frac{n}{2}} \int_{\mathcal{A}} \exp\left(-\frac{\|v\|^2}{2}\right) \, d\nu_n(v), \tag{1.276}$$
其中 $\nu$ 和 $\nu_n$ 表示标准 Borel 测度 $\nu$ 的 $n$ 重复乘积测度。

标准高斯测度在正交变换下是不变的（包括旋转）：
$$\gamma_n(U\mathcal{A}) = \gamma_n(\mathcal{A}) \tag{1.277}$$
对于每个 Borel 集 $\mathcal{A} \subseteq \mathbb{R}^n$ 和每个正交算子 $U \in L(\mathbb{R}^n)$，即满足 $UU^\top = \mathbb{1}$。因此，对于独立同分布的标准正态随机变量 $X_1, \dots, X_n$，向量随机变量 $(X_1, \dots, X_n)$ 与通过定义得到的向量随机变量 $(Y_1, \dots, Y_n)$ 具有相同的分布
$$Y_k = \sum_{j=1}^n U(k, j) X_j \tag{1.278}$$
对于每个 $k \in \{1, \dots, n\}$, 其中 $U \in \mathrm{L}(\mathbb{R}^n)$ 是任意正交算子。作为这个事实的结果，如果标准高斯测度被投影到一个子空间上，它等价于该子空间上的标准高斯测度。

**命题1.21**。设 $m$ 和 $n$ 是满足 $m < n$ 的正整数，且对于每个 Borel 集合 $\mathcal{A} \subseteq \mathbb{R}^m$，有
$$\gamma_m(\mathcal{A}) = \gamma_n \left( \left\{ u \in \mathbb{R}^n : V^{\mathsf{T}}u \in \mathcal{A} \right\} \right). \tag{1.279}$$
由此命题可知，任何真子空间 $\mathcal{V}$ of $\mathbb{R}^n$ 的标准高斯测度 $\gamma_n(\mathcal{V})$ 为零。

最后，设 $X_1, \dots, X_n$ 是独立同分布的标准正态随机变量，并定义一个随机变量
$$Y = \sqrt{X_1^2 + \dots + X_n^2}. \tag{1.280}$$
$Y$ 的分布被称为 $\chi$-分布。$Y$ 的均值具有以下闭式表达式：
$$\mathrm{E}(Y) = \frac{\sqrt{2}\Gamma\left(\frac{n+1}{2}\right)}{\Gamma\left(\frac{n}{2}\right)}. \tag{1.281}$$
从这个表达式可以证明
$$\mathrm{E}(Y) = \upsilon_n \sqrt{n}, \tag{1.282}$$
其中 $(\upsilon_1, \upsilon_2, \dots)$ 是一个严格递增的序列，从
$$\upsilon_1 = \sqrt{\frac{2}{\pi}}, \quad \upsilon_2 = \frac{\sqrt{\pi}}{2}, \quad \upsilon_3 = \sqrt{\frac{8}{3\pi}}, \quad \dots \tag{1.283}$$
并在极限情况下收敛于1。

## 1.3 推荐参考资料

有几本教材涵盖了本章总结的线性代数材料；Halmos [89] 和 Hoffman 和 Kunze [103] 的经典书籍是两个例子。对于有限维空间的线性代数的更现代发展，读者可以参考 Axler [19] 的书籍。

Horn 和 Johnson [114] 以及 Bhatia [41] 的书籍也涵盖了本章总结的线性代数材料（以及更多内容），重点放在矩阵理论方面。

数学分析也有很多教材，包括 Rudin [178] 和 Apostol [11] 的经典著作，以及 Bartle [24] 和 Halmos [88] 的关于测度论的书籍。Rockafellar [175] 的书是凸分析的标准参考书，Wolkowicz、Saigal 和 Vandenberge [231] 的书中讨论了半定规划。

Feller [72, 73] 的两卷集是概率论的标准参考书。

# 第2章 量子信息的基本概念

本章介绍了量子信息理论的基本概念，包括寄存器、状态、通道和测量，这些概念构成了量子信息理论的基础。

## 2.1 寄存器和态

本章的第一节涉及寄存器和状态。寄存器是一个抽象的物理设备，用于存储量子信息，寄存器的状态表示其在特定时刻的内容描述。

### 2.1.1 寄存器和经典态集合

术语寄存器意在暗示计算机组件，其中可以存储和操作一定量的数据。虽然这是一个合理的概念，但应理解任何可以存储有限量数据并且其状态随时间变化的物理系统都可以被建模为寄存器。例如，寄存器可以表示用于从发送者传输信息到接收者的介质。在直观层面上，最重要的是寄存器代表物理对象或物理对象的一部分的数学抽象，用于存储信息。

### 寄存器的定义

下面对寄存器的正式定义旨在捕捉一个基本但重要的概念，即多个寄存器可以被视为一个单一的寄存器。出于这个原因，选择归纳定义是自然的。

**定义2.1.** 一个寄存器 $\mathsf{X}$ 可以是以下两个对象之一：
- 1. 一个字母表 $\Sigma$。
- 2. 一个 $n$-元组 $\mathsf{X} = (\mathsf{Y}_1, \dots, \mathsf{Y}_n)$，其中 $n$ 是一个正整数，$\mathsf{Y}_1, \dots, \mathsf{Y}_n$ 是寄存器。

第一类寄存器称为简单寄存器，当需要区分它们时，第二类寄存器称为复合寄存器。

对于一个简单寄存器 $\mathsf{X} = \Sigma$，字母表 $\Sigma$ 表示寄存器可以存储的经典状态集合。与复合寄存器相关联的经典状态集合将很快被指定。如定义所示，寄存器将用无衬线字母表示，如 $\mathsf{X}, \mathsf{Y}$ 和 $\mathsf{Z}$。有时寄存器会带下标，如 $\mathsf{X}_1, \dots, \mathsf{X}_n$，当需要引用可变数量的寄存器或为其他原因方便地以这种方式命名时。

根据定义2.1，可以自然地将给定的寄存器与树结构进行对应，其中每个叶节点对应一个简单寄存器。如果与 $\mathsf{Y}$ 相关联的树是与 $\mathsf{X}$ 相关联的树的子树，则称寄存器 $\mathsf{Y}$ 是寄存器 $\mathsf{X}$ 的子寄存器。

**例2.2.** 可以定义寄存器 $\mathsf{X}$，$\mathsf{Y}_0$，$\mathsf{Y}_1$，$\mathsf{Z}_1$，$\mathsf{Z}_2$ 和 $\mathsf{Z}_3$ 如下：
$$\begin{aligned} \mathsf{X} = (\mathsf{Y}_0, \mathsf{Y}_1), \quad & \mathsf{Y}_0 = \{1, 2, 3, 4\}, \quad & \mathsf{Z}_1 = \{0, 1\}, \\ \mathsf{Y}_1 = (\mathsf{Z}_1, \mathsf{Z}_2, \mathsf{Z}_3), \quad & \mathsf{Z}_2 = \{0, 1\}, \quad & \\ & \mathsf{Z}_3 = \{0, 1\}. \end{aligned} \tag{2.1}$$

与寄存器 $\mathsf{X}$ 相关联的树如图2.1所示。寄存器 $\mathsf{X}$ 的子寄存器包括 $\mathsf{Y}_0$，$\mathsf{Y}_1$，$\mathsf{Z}_1$，$\mathsf{Z}_2$，$\mathsf{Z}_3$，以及（平凡地）$\mathsf{X}$ 本身。

（此处插入图2.1：与示例2.2中描述的寄存器相关联的树）

### 一个寄存器的经典状态集

每个寄存器都有一个与之相关联的经典状态集，如下定义所示。

**定义2.3.** 寄存器 $\mathsf{X}$ 的经典状态集是一个字母表，由以下方式确定：
- 1. 如果 $\mathsf{X} = \Sigma$ 是一个简单寄存器，则 $\mathsf{X}$ 的经典状态集是 $\Sigma$。
- 2. 如果 $\mathsf{X} = (\mathsf{Y}_1, \dots, \mathsf{Y}_n)$ 是一个复合寄存器，则 $\mathsf{X}$ 的经典状态集是笛卡尔积：
$$\Sigma = \Gamma_1 \times \cdots \times \Gamma_n, \tag{2.2}$$
其中 $\Gamma_k$ 表示与寄存器 $\mathsf{Y}_k$ 相关联的经典状态集，对于每个 $k \in \{1, \dots, n\}$。

寄存器的经典状态集的元素被称为该寄存器的经典状态。

术语经典状态意在暗示计算机科学中经典状态的概念。直观地说，寄存器的经典状态可以被明确地识别，就像单个位内存组件存储的值 0 和 1 一样。术语经典状态不应与术语状态混淆，本书中默认情况下状态将指量子状态而不是经典状态。

如果一个寄存器的经典状态集只包含一个元素，则称其为平凡的。从信息处理的角度来看，平凡的寄存器是无用的，但在数学上允许这种可能性是方便的。然而，读者会注意到，根据定义，不允许具有空经典状态集的寄存器。这与寄存器代表物理系统的直觉一致；虽然一个物理系统可能只有一个可能的经典状态，但一个系统没有任何状态是荒谬的。

### 经典状态的简化

每个经典寄存器的经典状态都可以唯一确定其子寄存器的经典状态。更准确地说，假设
$$\mathsf{X} = (\mathsf{Y}_1, \dots, \mathsf{Y}_n) \tag{2.3}$$
是一个复合寄存器。让 $\Gamma_1, \dots, \Gamma_n$ 表示寄存器 $\mathsf{Y}_1, \dots, \mathsf{Y}_n$ 的经典状态集合，那么 $\mathsf{X}$ 的经典状态集合等于 $\Sigma = \Gamma_1 \times \dots \times \Gamma_n$。给定的 $\mathsf{X}$ 的经典状态 $a = (b_1, \dots, b_n)$ 确定了 $\mathsf{Y}_k$ 的经典状态为 $b_k \in \Gamma_k$，对于每个 $k \in \{1, \dots, n\}$。通过递归应用这个定义，可以定义 $\mathsf{X}$ 的每个子寄存器的唯一经典状态。

相反地，任何寄存器的经典状态都由其简单子寄存器的经典状态唯一确定。给定寄存器 $\mathsf{X}$ 的每个经典状态因此唯一确定了任何其简单子寄存器构成 $\mathsf{X}$ 的子集的寄存器的经典状态。例如，如果 $\mathsf{X}$ 采取形式 (2.3)，那么可以考虑一个新的寄存器
$$\mathsf{Z} = (\mathsf{Y}_{k_1}, \dots, \mathsf{Y}_{k_m}) \tag{2.4}$$
对于某些索引选择 $1 \le k_1 < \dots < k_m \le n$。如果 $a = (b_1, \dots, b_n)$ 是 $\mathsf{X}$ 在特定时刻的经典状态，则 $\mathsf{Z}$ 的相应状态是 $(b_{k_1}, \dots, b_{k_m})$。

### 2.1.2 寄存器的量子态

量子态，如本书所述，可以被视为类似于概率态，读者应该对此有一定的了解。

一个寄存器 $\mathsf{X}$ 的概率状态是指该寄存器的经典状态的随机混合，或者概率分布。假设 $\mathsf{X}$ 的经典状态集合是 $\Sigma$，$\mathsf{X}$ 的概率状态可以用概率向量 $p \in \mathcal{P}(\Sigma)$ 来表示，其中 $p(a)$ 表示与每个经典状态 $a \in \Sigma$ 相关联的概率。通常情况下，人们将概率状态视为寄存器内容的数学表示，或者是对寄存器内容的假设个体知识的表示，表示特定时刻的内容。

概率状态和量子状态的区别在于，概率状态由概率向量表示，而量子状态由密度算符（详见 1.1.2 节）表示。与概率状态的概念相比，量子状态的概念可能显得不直观。虽然自然界在某些情况下似乎很好地由量子状态建模，这是自然而然且有趣的，但本书不会试图提供这样的理解：量子状态将被视为数学对象。

#### 与寄存器相关的复欧几里得空间

为了以数学术语讨论量子状态，引入以下术语是有帮助的：与寄存器 $\mathsf{X}$ 相关的复欧几里得空间被定义为 $\mathcal{X} = \mathbb{C}^{\Sigma}$，其中 $\Sigma$ 是 $\mathsf{X}$ 的经典状态集合。与给定寄存器相关的复欧几里得空间通常用与寄存器本身相同的字母表示，但使用带有 *scripted* 字体而不是 *sans serif* 字体。例如，与寄存器 $\mathsf{X}$ 相关的复欧几里得空间将被表示为 $\mathcal{X}$，与寄存器 $\mathsf{Y}_1, \dots, \mathsf{Y}_n$ 相关的空间将被表示为 $\mathcal{Y}_1, \dots, \mathcal{Y}_n$。在进行默认假设时，应将此关联视为默认假设，并且通常不会明确提及。

读者将注意到，与复合寄存器 $\mathsf{X} = (\mathsf{Y}_1, \dots, \mathsf{Y}_n)$ 相关的复欧几里得空间由张量积给出
$$\mathcal{X} = \mathcal{Y}_1 \otimes \cdots \otimes \mathcal{Y}_n. \tag{2.5}$$
这个事实直接来自于定义，即 $\mathsf{X}$ 的经典状态集合由 $\Sigma = \Gamma_1 \times \cdots \times \Gamma_n$ 给出，假设 $\mathsf{Y}_1, \dots, \mathsf{Y}_n$ 的经典状态集合分别为 $\Gamma_1, \dots, \Gamma_n$；复欧几里得空间与 $\mathsf{X}$ 相关：
$$\mathcal{X} = \mathbb{C}^{\Sigma} = \mathbb{C}^{\Gamma_1 \times \dots \times \Gamma_n} = \mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_n \tag{2.6}$$
对于 $\mathcal{Y}_1 = \mathbb{C}^{\Gamma_1}, \dots, \mathcal{Y}_n = \mathbb{C}^{\Gamma_n}$。

#### 量子态的定义

如上所述，量子态由密度算符表示。下面的定义明确了这一点。

**定义 2.4.** 量子态是形式为 $\rho \in \text{D}(\mathcal{X})$ 的密度算子，其中 $\mathcal{X}$ 是复欧几里得空间的选择。

当提到一个寄存器 $\mathsf{X}$ 的量子态时，应理解为该态的形式为 $\rho \in \text{D}(\mathcal{X})$，其中 $\mathcal{X}$ 是与 $\mathsf{X}$ 相关联的复欧几里得空间。在量子信息的背景下，通常用术语“状态”来代替“量子态”，因为默认假设主要关注的是量子态（而不是经典态和概率态）。

#### 量子态的凸组合

对于每个复欧几里得空间 $\mathcal{X} = \mathbb{C}^{\Sigma}$，集合 $\text{D}(\mathcal{X})$ 是一个凸集。对于任何字母表 $\Gamma$ 的选择，一个量子态集合
$$\{\rho_a : a \in \Gamma\} \subseteq \text{D}(\mathcal{X}) \tag{2.7}$$
以及概率向量 $p \in \mathcal{P}(\Gamma)$，因此成立凸组合
$$\rho = \sum_{a \in \Gamma} p(a) \rho_a \tag{2.8}$$
是 $\text{D}(\mathcal{X})$ 的一个元素。由方程 (2.8) 定义的状态 $\rho$ 被称为根据概率向量 $p$ 对状态 $\{\rho_a : a \in \Gamma\}$ 进行的混合。

假设 $\mathsf{X}$ 是一个关联复欧几里得空间为 $\mathcal{X}$ 的寄存器，将其作为一个公理：如果根据概率向量 $p$ 随机选择 $a$，然后准备 $\mathsf{X}$ 处于状态 $\rho_a$，结果是 $\mathsf{X}$ 处于 (2.8) 中定义的状态 $\rho$。更简洁地说，随机选择的量子态被表示为密度算子的凸组合。

在量子信息理论中，概率分布的概念经常出现在有限量子态的集合上。上述形式的分布可以通过满足约束条件的函数 $\eta: \Gamma \to \operatorname{Pos}(\mathcal{X})$ 来简洁地表示：

$$\operatorname{Tr}\left(\sum_{a \in \Gamma} \eta(a)\right)=1. \tag{2.9}$$

这种类型的函数 $\eta$ 被称为一个态的集合。一个态的集合 $\eta: \Gamma \to \operatorname{Pos}(\mathcal{X})$ 的解释是，对于每个元素 $a \in \Gamma$，算子 $\eta(a)$ 表示一个带有相关概率的态：概率为 $\operatorname{Tr}(\eta(a))$，而态为

$$\rho_a = \frac{\eta(a)}{\operatorname{Tr}(\eta(a))}. \tag{2.10}$$

（当 $\eta(a)=0$ 时，算子 $\rho_a$ 当然只有一个确定的值。在 $\eta(a)=0$ 的情况下，通常不需要指定一个具体的密度算子 $\rho_a$，因为它对应于以概率零发生的离散事件。）

### 纯态

如果一个状态 $\rho \in \mathrm{D}(\mathcal{X})$ 的秩等于 1，则称其为纯态。等价地，如果存在一个单位向量 $u \in \mathcal{X}$ 使得 $\rho = uu^*$，则 $\rho$ 是纯态：

$$\rho = uu^*. \tag{2.11}$$

根据谱定理（推论 1.4），每个量子态都是纯量子态的混合，而且集合 $\mathrm{D}(\mathcal{X})$ 的极端点恰好是 $\mathcal{X}$ 的纯态。

通常，人们简单地将纯态 (2.11) 称为 $u$，而不是 $uu^*$。按照这种约定，存在一个歧义：如果考虑两个单位向量 $u$ 和 $v = \alpha u$，其中 $\alpha \in \mathbb{C}$ 且 $|\alpha| = 1$，则它们对应的纯态 $uu^*$ 和 $vv^*$ 是相等的，因为

$$vv^* = |\alpha|^2 uu^* = uu^*. \tag{2.12}$$

幸运的是，这个约定通常不会引起混淆，只需要记住每个纯态对应一个单位向量的等价类，其中 $u$ 和 $v$ 等价当且仅当 $v = \alpha u$，其中 $\alpha \in \mathbb{C}$ 且 $|\alpha| = 1$，而且任何特定的单位向量都可以看作是该等价类中纯态的代表。

### 平坦态

密度算符 $\rho \in \mathrm{D}(\mathcal{X})$ 被称为是一个平坦态当且仅当满足以下条件：

$$\rho = \frac{\Pi}{\operatorname{Tr}(\Pi)} \tag{2.13}$$

对于 $\Pi \in \operatorname{Proj}(\mathcal{X})$ 是一个非零投影算符。符号 $\omega$ 经常用来表示一个平坦态，记作

$$\omega_{\mathcal{V}} = \frac{\Pi_{\mathcal{V}}}{\operatorname{Tr}(\Pi_{\mathcal{V}})} \tag{2.14}$$

有时用来表示与投影 $\Pi_{\mathcal{V}}$ 成比例的平坦态，其中投影 $\Pi_{\mathcal{V}}$ 在非零子空间 $\mathcal{V} \subseteq \mathcal{X}$ 上。平坦态的具体例子包括纯态（对应于投影 $\Pi$ 是秩为一的投影的情况），以及完全混合态：

$$\omega = \frac{\mathbb{1}_{\mathcal{X}}}{\operatorname{dim}(\mathcal{X})} \tag{2.15}$$

直观地说，完全混合态表示一种未知的状态，类似于给定经典状态集合上的均匀概率分布。

### 经典状态和概率态作为量子态

假设 $\mathsf{X}$ 是一个具有经典状态集合 $\Sigma$ 的寄存器，使得与 $\mathsf{X}$ 相关联的复欧几里得空间是 $\mathcal{X} = \mathbb{C}^{\Sigma}$。在状态集合 $\mathrm{D}(\mathcal{X})$ 中，可以选择以下简单的方式来表示寄存器 $\mathsf{X}$ 的可能经典状态 $\Sigma$：对于每个 $\Sigma$ 中的 $a$，将算子 $E_{a,a}$ 作为表示寄存器 $\mathcal{X}$ 处于经典状态 $a$ 的表示。通过这种关联，寄存器的概率态对应于对角密度算符，其中每个概率分布 $p \in \mathcal{P}(\Sigma)$ 由密度算符表示：

$$\sum_{a \in \Sigma} p(a) E_{a,a} = \operatorname{Diag}(p). \tag{2.16}$$

这样一来，给定寄存器的概率态集合是该寄存器的所有量子态的一个子集（除非寄存器是平凡的），其中包含关系是适当的。$^1$

在某些情况下，有必要或适当地指定一个或多个寄存器是经典寄存器。非正式地说，经典寄存器是其状态始终是对角密度算子，对应于经典（概率）态。这个术语的更正式和精确的含义必须推迟到本节之后的量子通道部分。

### 乘积态

假设 $X = (Y_1, \dots, Y_n)$ 是一个复合寄存器。如果一个状态 $\rho \in \mathrm{D}(\mathcal{X})$ 是 $X$ 的乘积态，那么它具有以下形式：

$$\rho = \sigma_1 \otimes \cdots \otimes \sigma_n \tag{2.17}$$

对于 $\sigma_1 \in \mathrm{D}(\mathcal{Y}_1), \dots, \sigma_n \in \mathrm{D}(\mathcal{Y}_n)$ 分别是 $Y_1, \dots, Y_n$ 的状态。乘积态表示寄存器状态之间的独立性。有时候说寄存器 $Y_1, \dots, Y_n$ 是独立的，当复合寄存器 $X = (Y_1, \dots, Y_n)$ 处于形式为 (2.17) 的乘积态 $\rho$ 时。当 $Y_1, \dots, Y_n$ 不独立时，它们被称为相关的。

**例子 2.5.** 考虑一个形式为 $X = (Y, Z)$ 的复合寄存器，其中 $Y$ 和 $Z$ 是共享经典状态集合 $\{0, 1\}$ 的寄存器。（具有经典状态集合 $\{0, 1\}$ 的寄存器通常被称为 *qubits*，这是量子位的缩写。）

状态 $\rho \in \mathrm{D}(\mathcal{Y} \otimes \mathcal{Z})$ 定义为

$$\rho = \frac{1}{4} E_{0,0} \otimes E_{0,0} + \frac{1}{4} E_{0,0} \otimes E_{1,1} + \frac{1}{4} E_{1,1} \otimes E_{0,0} + \frac{1}{4} E_{1,1} \otimes E_{1,1} \tag{2.18}$$

是一个乘积态的例子，可以写成

$$\rho = \left( \frac{1}{2} E_{0,0} + \frac{1}{2} E_{1,1} \right) \otimes \left( \frac{1}{2} E_{0,0} + \frac{1}{2} E_{1,1} \right). \tag{2.19}$$

等价地，以矩阵形式表示，有

$$\rho = \begin{pmatrix} \frac{1}{4} & 0 & 0 & 0 \\ 0 & \frac{1}{4} & 0 & 0 \\ 0 & 0 & \frac{1}{4} & 0 \\ 0 & 0 & 0 & \frac{1}{4} \end{pmatrix} = \begin{pmatrix} \frac{1}{2} & 0 \\ 0 & \frac{1}{2} \end{pmatrix} \otimes \begin{pmatrix} \frac{1}{2} & 0 \\ 0 & \frac{1}{2} \end{pmatrix}. \tag{2.20}$$

状态 $\sigma, \tau \in \mathrm{D}(\mathcal{Y} \otimes \mathcal{Z})$ 定义为

$$\sigma = \frac{1}{2} E_{0,0} \otimes E_{0,0} + \frac{1}{2} E_{1,1} \otimes E_{1,1} \tag{2.21}$$

和

$$\tau = \frac{1}{2} E_{0,0} \otimes E_{0,0} + \frac{1}{2} E_{0,1} \otimes E_{0,1} + \frac{1}{2} E_{1,0} \otimes E_{1,0} + \frac{1}{2} E_{1,1} \otimes E_{1,1} \tag{2.22}$$

都不是乘积态的例子，因为它们不能被写成张量积的形式，因此表示了寄存器 $Y$ 和 $Z$ 之间的相关性。在矩阵形式中，这些状态如下：

$$\sigma = \begin{pmatrix} \frac{1}{2} & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & \frac{1}{2} \end{pmatrix} \text{ 和 } \tau = \begin{pmatrix} \frac{1}{2} & 0 & 0 & \frac{1}{2} \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ \frac{1}{2} & 0 & 0 & \frac{1}{2} \end{pmatrix}. \tag{2.23}$$

状态 $\rho$ 和 $\sigma$ 是对角的，因此对应于概率性状态；$\rho$ 表示 $Y$ 和 $Z$ 存储独立随机位的情况，而 $\sigma$ 表示 $Y$ 和 $Z$ 存储完全相关的随机位的情况。状态 $\tau$ 不代表概率性状态，更具体地说，它是一个纠缠态的例子。纠缠是量子信息理论中具有重要意义的一种特殊相关性，是第 6 章的主要焦点。

### 密度算子的基础

一个基本但仍然有用的事实是，对于每个复欧几里得空间 $\mathcal{X}$，存在仅由密度算子组成的空间 $\mathrm{L}(\mathcal{X})$ 的张成集。这个事实的一个推论是，形如

$$\phi : \mathrm{L}(\mathcal{X}) \to \mathbb{C} \tag{2.24}$$

的线性映射由其在 $\mathrm{D}(\mathcal{X})$ 的元素上的作用唯一确定。（例如，这意味着通道和测量由它们在密度算子上的作用唯一确定。）下面的例子描述了构造这样一个张成集的一种方法。

**例 2.6.** 设 $\Sigma$ 为一个字母表，并假设在 $\Sigma$ 上已经定义了一个全序。对于每对 $(a, b) \in \Sigma \times \Sigma$，定义一个密度算子 $\rho_{a,b} \in \mathrm{D}(\mathbb{C}^{\Sigma})$ 如下：

$$\rho_{a,b} = \begin{cases} E_{a,a} & \text{如果 } a = b \\ \frac{1}{2}(e_a + e_b)(e_a + e_b)^* & \text{如果 } a < b \\ \frac{1}{2}(e_a + i e_b)(e_a + i e_b)^* & \text{如果 } a > b. \end{cases} \tag{2.25}$$

对于每对 $(a, b) \in \Sigma \times \Sigma$，其中 $a < b$，有

$$\begin{aligned} \left(\rho_{a,b} - \frac{1}{2}\rho_{a,a} - \frac{1}{2}\rho_{b,b}\right) - i \left(\rho_{b,a} - \frac{1}{2}\rho_{a,a} - \frac{1}{2}\rho_{b,b}\right) &= E_{a,b}, \\ \left(\rho_{a,b} - \frac{1}{2}\rho_{a,a} - \frac{1}{2}\rho_{b,b}\right) + i \left(\rho_{b,a} - \frac{1}{2}\rho_{a,a} - \frac{1}{2}\rho_{b,b}\right) &= E_{b,a}, \end{aligned} \tag{2.26}$$

并且从这些方程可以得出结论，$\text{span}\{\rho_{a,b} : (a,b) \in \Sigma \times \Sigma\} = \mathrm{L}(\mathcal{X})$。

### 2.1.3 量子态的约化和纯化

可以考虑通过从给定的复合寄存器中移除一个或多个子寄存器来形成一个寄存器。任何由此过程产生的寄存器的量子态，从被移除的子寄存器中隔离出来，总是由原始复合寄存器的状态唯一确定。本节描述了如何确定这些状态，并进一步发展了一个重要的特殊情况，即原始复合寄存器的状态是纯态。

### 量子态的偏迹和约化

令 $X = (\mathsf{Y}_1, \dots, \mathsf{Y}_n)$ 为一个复合寄存器，对于 $n \ge 2$。对于任意选择的 $k \in \{1, \dots, n\}$，可以形成一个新的寄存器

$$(\mathsf{Y}_1, \dots, \mathsf{Y}_{k-1}, \mathsf{Y}_{k+1}, \dots, \mathsf{Y}_n) \tag{2.27}$$

通过从 $X$ 中移除寄存器 $\mathsf{Y}_k$ 并保留其余寄存器不变。对于 $X$ 的每个状态 $\rho \in \mathrm{D}(\mathcal{X})$，由此过程确定的寄存器 (2.27) 的状态称为 $\rho$ 对寄存器 (2.27) 的约化，并表示为 $\rho[\mathsf{Y}_1, \dots, \mathsf{Y}_{k-1}, \mathsf{Y}_{k+1}, \dots, \mathsf{Y}_n]$。

具体而言，这个状态被定义为

$$\rho[\mathsf{Y}_1, \dots, \mathsf{Y}_{k-1}, \mathsf{Y}_{k+1}, \dots, \mathsf{Y}_n] = \operatorname{Tr}_{\mathsf{Y}_k}(\rho), \tag{2.28}$$

其中

$$\operatorname{Tr}_k \in \mathrm{T}(\mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_n, \mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_{k-1} \otimes \mathcal{Y}_{k+1} \otimes \dots \otimes \mathcal{Y}_n) \tag{2.29}$$

表示 partial trace（偏迹）映射（见第 1.1.2 节）。$^2$这是满足方程的唯一线性映射：

$$\operatorname{Tr}_k(Y_1 \otimes \dots \otimes Y_n) = \operatorname{Tr}(Y_k) Y_1 \otimes \dots \otimes Y_{k-1} \otimes Y_{k+1} \otimes \dots \otimes Y_n \tag{2.30}$$

对于所有的算子 $Y_1 \in \mathrm{L}(\mathcal{Y}_1), \dots, Y_n \in \mathrm{L}(\mathcal{Y}_n)$。或者，可以定义

$$\operatorname{Tr}_k = \mathbb{1}_{\mathrm{L}(\mathcal{Y}_1)} \otimes \dots \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Y}_{k-1})} \otimes \operatorname{Tr} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Y}_{k+1})} \otimes \dots \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Y}_n)}, \tag{2.31}$$

在这个方程的右侧，要理解迹映射作用于 $\mathrm{L}(\mathcal{Y}_k)$。

在假设 $\mathsf{Y}_1, \dots, \mathsf{Y}_n$ 的经典态集合分别等于 $\Gamma_1, \dots, \Gamma_n$ 的情况下，可以明确地定义 $\sigma = \rho[\mathsf{Y}_1, \dots, \mathsf{Y}_{k-1}, \mathsf{Y}_{k+1}, \dots, \mathsf{Y}_n]$：

$$\begin{aligned} & \sigma((a_1, \dots, a_{k-1}, a_{k+1}, \dots, a_n), (b_1, \dots, b_{k-1}, b_{k+1}, \dots, b_n)) \\ & = \sum_{c \in \Gamma_k} \rho((a_1, \dots, a_{k-1}, c, a_{k+1}, \dots, a_n), (b_1, \dots, b_{k-1}, c, b_{k+1}, \dots, b_n)) \end{aligned} \tag{2.32}$$

对于每个选择的 $a_j, b_j \in \Gamma_j$，其中 $j$ 在集合 $\{1, \dots, n\} \setminus \{k\}$ 上变化。

**例子 2.7.** 令 $\mathsf{Y}$ 和 $\mathsf{Z}$ 是寄存器，都具有经典状态集 $\Sigma$，让 $X = (\mathsf{Y}, \mathsf{Z})$，并且让 $u \in \mathcal{X} = \mathcal{Y} \otimes \mathcal{Z}$ 定义为

$$u = \frac{1}{\sqrt{|\Sigma|}} \sum_{a \in \Sigma} e_a \otimes e_a \tag{2.33}$$

---
$^1$本章还将讨论量子信息的其他基本概念，这些概念具有类似的特性，可以作为特殊情况下的类似概率概念。一般来说，量子信息理论可以看作是经典信息理论的扩展，包括随机过程、协议和计算的研究。

$^2$值得注意的是，通过部分追踪确定状态的缩减是必要的：没有其他选择与关于信道和测量的基本概念一致，这些概念将在本节后面讨论。

以便

$$uu^* = \frac{1}{|\Sigma|} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{a,b} \qquad (2.34)$$

有以下关系

$$\text{Tr}_1(uu^*) = \frac{1}{|\Sigma|} \sum_{a,b \in \Sigma} \text{Tr}(E_{a,b}) E_{a,b} = \frac{1}{|\Sigma|} \mathbb{1}_{\mathcal{Y}}. \qquad (2.35)$$

状态 $uu^*$ 是两个共享经典状态集合 $\Sigma$ 的最大纠缠状态的典型示例。

通过迭代应用这个定义，可以找到每个寄存器 $(Y_1, \dots, Y_n)$ 的状态 $\rho$ 唯一确定的状态

$$(Y_{k_1}, \dots, Y_{k_m}) \qquad (2.36)$$

对于 $k \in \{1, \dots, n\}$，对于 $k_m$ 是满足 $1 \leq k_1 < \dots < k_m \leq n$ 的任意选择的指标。这个过程确定的状态被表示为 $\rho[Y_{k_1}, \dots, Y_{k_m}]$ 并且再次被称为 $\rho$ 到 $(Y_{k_1}, \dots, Y_{k_m})$ 的约化。

上述定义可以自然地推广，以便可以指定从给定复合寄存器中删除任意子寄存器所得到的状态（假设此删除结果是有效的寄存器）。例如，在示例 2.2 中描述的寄存器中，从状态为 $\rho$ 的 $X$ 中删除子寄存器 $Z_3$ 会使得结果寄存器处于状态

$$\left( \mathbb{1}_{\text{L}(\mathcal{Y}_1)} \otimes (\mathbb{1}_{\text{L}(\mathcal{Z}_1)} \otimes \mathbb{1}_{\text{L}(\mathcal{Z}_2)} \otimes \text{Tr}_{\mathcal{Z}_3}) \right)(\rho), \qquad (2.37)$$

在理解迹映射是相对于 $Z_3$ 定义的情况下，这个例子所表示的模式，其中恒等映射和迹映射根据寄存器的结构进行张量乘法，可以直接推广到其他例子。虽然可以以完全的普遍性来形式化这个定义，但是对于本书的目的来说，这样做没有多大意义：所有遇到的状态约简实例都是约简采用形式 $\rho[Y_{k_1}, \dots, Y_{k_m}]$，如上所述，或者像刚提到的例子 (2.37) 一样明确地指定。

### 纯化态和算子

在量子信息理论中出现的各种情况中，考虑到给定的寄存器 $X$，假设（或者简单地想象）$X$ 是一个复合寄存器 $(\mathcal{X}, \mathcal{Y})$ 的子寄存器，并将给定的状态 $\rho \in \text{D}(\mathcal{X})$ 视为约简得到的结果

$$\rho = (uu^*)[\mathcal{X}] = \text{Tr}_{\mathcal{Y}}(uu^*) \qquad (2.38)$$

其中 $uu^*$ 是 $(\mathcal{X}, \mathcal{Y})$ 的一些纯态。自然而然地问，以纯态 $(\mathcal{X}, \mathcal{Y})$ 得到的 $X$ 的可能状态是什么。这个问题有一个简单的答案（不久将证明）：如果 $\rho$ 的秩不超过从寄存器 $\mathcal{Y}$ 中移除的经典状态的数量，则 $X$ 可以以这种方式得到一个状态 $\rho \in \text{D}(\mathcal{X})$。

以下定义代表了刚才描述的情况。这个定义所定义的纯化的概念在本书的其余部分中被广泛使用。

**定义 2.8.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$P \in \text{Pos}(\mathcal{X})$ 为一个正半定算子，$u \in \mathcal{X} \otimes \mathcal{Y}$ 为一个向量。当且仅当向量 $u$ 是 $P$ 的纯化，有

$$\text{Tr}_{\mathcal{Y}}(uu^*) = P. \qquad (2.39)$$

这个定义在两个方面略有偏差，与上述情况描述的不同。一个是算子 $P$ 不需要是密度算子，另一个是向量 $u$ 被视为纯化 $P$ 的对象，而不是算子 $uu^*$。允许 $P$ 是任意正半定算子是一个有用的推广，在发展纯化概念时不会引起困难，而将 $u$ 而不是 $uu^*$ 作为 $P$ 的纯化只是基于概念最常用的具体方式的方便之一。

纯化概念的推广是直接的。例如，可以考虑 $X$ 是通过从任意复合寄存器 $Z$ 中移除一个或多个子寄存器得到的寄存器的情况。在这种情况下，给定状态 $\rho \in \text{D}(\mathcal{X})$ 的纯化将指任何纯态 $uu^*$，其在 $X$ 上的约化等于 $\rho$。然而，为了简单起见，有助于将注意力限制在定义 2.8 给出的特定纯化概念上。在这个受限制的情况下，纯化的所有有趣方面都可以轻松直接地扩展到这个更一般的纯化概念上。

### 纯化存在的条件

通过在第 1.1.2 节中定义的 vec 映射的使用，纯化的研究变得简化。鉴于 vec 映射是从 $\text{L}(\mathcal{Y}, \mathcal{X})$ 到 $\mathcal{X} \otimes \mathcal{Y}$，每个向量 $u \in \mathcal{X} \otimes \mathcal{Y}$ 都可以写成 $u = \text{vec}(A)$ 的形式，其中选择一个算子 $A \in \text{L}(\mathcal{Y}, \mathcal{X})$。根据恒等式 (1.129)，有

$$\text{Tr}_{\mathcal{Y}}(uu^*) = \text{Tr}_{\mathcal{Y}}(\text{vec}(A) \text{vec}(A)^*) = AA^*, \qquad (2.40)$$

这为给定的选择 $P \in \text{Pos}(\mathcal{X})$ 建立以下陈述之间的等价关系：

- 1. 存在一个纯化态 $u \in \mathcal{X} \otimes \mathcal{Y}$ 使得 $\text{Tr}_{\mathcal{Y}}(uu^*) = P$。
- 2. 存在一个算子 $A \in \text{L}(\mathcal{Y}, \mathcal{X})$ 使得 $P = AA^*$。

下一个定理的证明基于这个观察结果，证明了上述问题的必要和充分条件存在给定算子的纯化态。

**定理 2.9.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$P \in \text{Pos}(\mathcal{X})$ 为正半定算子。存在一个向量 $u \in \mathcal{X} \otimes \mathcal{Y}$ 使得 $\text{Tr}_{\mathcal{Y}}(uu^*) = P$ 当且仅当 $\text{dim}(\mathcal{Y}) \geq \text{rank}(P)$。

**证明。** 如上所述，存在一个向量 $u \in \mathcal{X} \otimes \mathcal{Y}$，使得 $\text{Tr}_{\mathcal{Y}}(uu^*) = P$ 等价于存在一个算子 $A \in \text{L}(\mathcal{Y}, \mathcal{X})$ 满足 $P = AA^*$。在假设存在这样一个算子 $A$ 的情况下，必须满足 $\text{rank}(P) = \text{rank}(A)$，因此 $\text{dim}(\mathcal{Y}) \geq \text{rank}(P)$。

反之，在假设 $\text{dim}(\mathcal{Y}) \geq \text{rank}(P)$ 的情况下，可以证明存在一个算子 $A \in \text{L}(\mathcal{Y}, \mathcal{X})$ 满足 $P = AA^*$，方法如下。设 $r = \text{rank}(P)$，并使用谱定理（推论 1.4）写成

$$P = \sum_{k=1}^r \lambda_k(P) x_k x_k^* \qquad (2.41)$$

对于 $\{x_1, \dots, x_r\} \subset \mathcal{X}$ 是一个正交集合。对于 $\{y_1, \dots, y_r\} \subset \mathcal{Y}$ 是 $\mathcal{Y}$ 中的一个任意选择的正交集合，根据假设 $\mathcal{Y}$ 的维度 $\geq P$ 的秩，这个算子

$$A = \sum_{k=1}^r \sqrt{\lambda_k(P)} x_k y_k^* \qquad (2.42)$$

满足 $AA^* = P$。 $\square$

**推论 2.10.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，满足 $\text{dim}(\mathcal{Y}) \geq \text{dim}(\mathcal{X})$。对于每个正半定算子 $P \in \text{Pos}(\mathcal{X})$，存在一个向量 $u \in \mathcal{X} \otimes \mathcal{Y}$ 使得 $\text{Tr}_{\mathcal{Y}}(uu^*) = P$。

### 纯化的酉等价性

在建立了一个简单的条件下，使得给定的正半定算子存在一个纯化之后，自然而然地考虑不同纯化之间的可能关系。下面的定理建立了一种在纯化之间必然成立的有用关系。

**定理 2.11 (纯化的酉等价性).** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，假设向量 $u, v \in \mathcal{X} \otimes \mathcal{Y}$ 满足
$$\text{Tr}_{\mathcal{Y}}(uu^*) = \text{Tr}_{\mathcal{Y}}(vv^*). \qquad (2.43)$$
存在一个酉算子 $U \in \text{U}(\mathcal{Y})$，使得 $v = (\mathbb{1}_{\mathcal{X}} \otimes U)u$。

**证明。** 设 $A, B \in \text{L}(\mathcal{Y}, \mathcal{X})$ 是满足 $u = \text{vec}(A)$ 和 $v = \text{vec}(B)$ 的唯一算子，设 $P \in \text{Pos}(\mathcal{X})$ 满足
$$\text{Tr}_{\mathcal{Y}}(uu^*) = P = \text{Tr}_{\mathcal{Y}}(vv^*). \qquad (2.44)$$

因此有 $AA^* = P = BB^*$。令 $r = \text{rank}(P)$，则有 $\text{rank}(A) = r = \text{rank}(B)$。

现在，令 $x_1, \dots, x_r \in \mathcal{X}$ 为 $P$ 的一组正交特征向量，对应的特征值为 $\lambda_1(P), \dots, \lambda_r(P)$。由于 $AA^* = P = BB^*$，可以（如 1.1.3 节所讨论的）选择奇异值分解

$$A = \sum_{k=1}^r \sqrt{\lambda_k(P)} x_k y_k^* \quad \text{和} \quad B = \sum_{k=1}^r \sqrt{\lambda_k(P)} x_k w_k^* \qquad (2.45)$$

其中 $\{y_1, \dots, y_r\}$ 和 $\{w_1, \dots, w_r\}$ 是 $\mathcal{Y}$ 中的正交向量集合。

最后，让 $V \in \text{U}(\mathcal{Y})$ 是满足 $Vw_k = y_k$ 对于每个 $k \in \{1, \dots, r\}$ 的任意酉算子。由此可得 $AV = B$，并且通过取 $U = V^T$ 得到
$$(\mathbb{1}_{\mathcal{X}} \otimes U)u = (\mathbb{1}_{\mathcal{X}} \otimes V^T) \text{vec}(A) = \text{vec}(AV) = \text{vec}(B) = v, \qquad (2.46)$$
如所需。 $\square$

## 2.2 量子通道

量子通道表示寄存器状态的离散变化，这些变化在物理上是可以实现的（在理想化的意义上）。例如，量子计算的步骤，或者对量子寄存器进行的任何其他处理，以及错误和噪声对量子寄存器的影响，都被建模为量子通道。

### 2.2.1 通道的定义和基本概念

从数学角度来看，量子通道是一个线性映射，从一个平方算子空间到另一个空间，满足完全正性和迹保持的两个条件。

**定义 2.12.** 量子通道（或简称为通道）是一个线性映射

$$\Phi : \text{L}(\mathcal{X}) \to \text{L}(\mathcal{Y}) \qquad (2.47)$$

（即 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$），对于某个复欧几里得空间的选择 $\mathcal{X}$ 和 $\mathcal{Y}$，满足两个性质：

- 1. $\Phi$ 是完全正性的。
- 2. $\Phi$ 是迹保持的。

形式为 (2.47) 的所有通道的集合被表示为 $\text{C}(\mathcal{X}, \mathcal{Y})$，并且 $\text{C}(\mathcal{X}, \mathcal{X})$ 被简写为 $\text{C}(\mathcal{X})$。

对于给定的寄存器 $X$ 和 $Y$ 的选择，可以将形式为 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 的通道视为从 $X$ 到 $Y$ 的转换。也就是说，当这样的转换发生时，应该视为寄存器 $X$ 停止存在，而在其位置上形成了 $Y$。此外，$Y$ 的状态是通过将映射 $\Phi$ 应用于 $X$ 的状态 $\rho \in \text{D}(\mathcal{X})$ 得到的，产生 $\Phi(\rho) \in \text{D}(\mathcal{Y})$。当 $X=Y$ 时，可以简单地视为寄存器 $X$ 的状态根据映射 $\Phi$ 发生了变化。

**例子 2.13.** 让 $\mathcal{X}$ 是一个复欧几里得空间，让 $U \in \text{U}(\mathcal{X})$ 是一个幺正算子。映射 $\Phi \in \text{C}(\mathcal{X})$ 定义为

$$\Phi(X) = UXU^* \qquad (2.48)$$

对于每个 $X \in \text{L}(\mathcal{X})$，这是一个通道的例子。这种形式的通道被称为幺正通道。恒等通道 $\mathbb{1}_{\text{L}(\mathcal{X})}$ 是一个幺正通道的例子，通过设置 $U = \mathbb{1}_{\mathcal{X}}$ 获得。直观地说，这个通道代表了一个理想的通信信道或者一个量子计算内存中的完美组件，在作用于寄存器 $X$ 时不会改变其状态。

**例子 2.14.** 让 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，让 $\sigma \in \text{D}(\mathcal{Y})$ 是一个密度算子。映射 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 定义为

$$\Phi(X) = \text{Tr}(X)\sigma \qquad (2.49)$$

对于每个 $X \in \text{L}(\mathcal{X})$ 都是一个通道。对于每个 $\rho \in \text{D}(\mathcal{X})$，它成立 $\Phi(\rho) = \sigma$；实际上，通道 $\Phi$ 表示丢弃给定的寄存器 $X$，并用状态 $\sigma$ 初始化的寄存器 $Y$ 替换它。这种形式的通道将被称为替换通道。

在第 2.2.3 节中将更详细地讨论前两个示例中描述的通道（以及其他通道示例）。虽然可以直接证明这些映射确实是通道，但这些事实将立即从第 2.2 节中将要介绍的更一般的结果中得出。

### 乘积通道

假设 $X_1, \dots, X_n$ 和 $Y_1, \dots, Y_n$ 是具有关联复欧几里得空间 $\mathcal{X}_1, \dots, \mathcal{X}_n$ 和 $\mathcal{Y}_1, \dots, \mathcal{Y}_n$ 的寄存器。一个通道

$$\Phi \in \text{C}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n, \mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_n) \qquad (2.50)$$

将 $(X_1, \dots, X_n)$ 转化为 $(Y_1, \dots, Y_n)$ 被称为乘积通道当且仅当

$$\Phi = \Psi_1 \otimes \dots \otimes \Psi_n \qquad (2.51)$$

对于一些通道选择 $\Psi_1 \in \text{C}(\mathcal{X}_1, \mathcal{Y}_1), \dots, \Psi_n \in \text{C}(\mathcal{X}_n, \mathcal{Y}_n)$。乘积通道表示对一系列寄存器的独立应用一系列通道，类似于乘积态表示寄存器状态之间的独立性。

一个涉及独立通道的重要特例是在一个寄存器上执行给定通道的情况，而在考虑中的一个或多个其他寄存器上什么都不做。在考虑中的一个或多个其他寄存器上什么都不做等同于在该寄存器上执行恒等通道。正如例 2.13 中建议的，什么都不做等同于在寄存器上执行恒等通道。

**例 2.15.** 假设 $X$、$Y$ 和 $Z$ 是寄存器，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 是一个将 $X$ 转化为 $Y$ 的量子通道。还假设复合寄存器 $(X, Z)$ 在某个特定状态 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Z})$ 下，在某一时刻应用通道 $\Phi$ 到 $X$，将其转化为 $Y$。然后，对于配对 $(Y, Z)$ 的结果状态为

$$(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(\rho) \in \text{D}(\mathcal{Y} \otimes \mathcal{Z}), \qquad (2.52)$$

正如人们所看到的，恒等通道 $\mathbb{1}_{\text{L}(\mathcal{Z})}$ 已经独立应用于寄存器 $Z$。

例 2.15 说明了完全正定性对于量子通道的重要性要求。也就是说，对于每个选择的 $\mathcal{Z}$ 和每个密度算子 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Z})$，必须满足 $(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(\rho)$ 是一个密度算子，这与 $\Phi$ 的线性性一起意味着 $\Phi$ 是完全正定的（除了是迹保持的）。

### 状态准备作为量子通道

如 2.1.1 节所述，如果一个寄存器的经典状态集只包含一个元素，则该寄存器是平凡的。与一个平凡寄存器相关联的复欧几里得空间是一维的：它必须采取形式 $\mathbb{C}^{\{a\}}$，其中 $\{a\}$ 是寄存器的单一经典状态集。在将这样的空间与复数域 $\mathbb{C}$ 相关联并等同 $\text{L}(\mathbb{C}) = \mathbb{C}$ 的情况下，我们发现标量 1 是平凡寄存器的唯一可能状态。正如预期的那样，这样的寄存器在信息处理的角度上完全无用；平凡寄存器的存在只是将标量 1 张量到考虑的任何其他寄存器的状态上。

然而，考虑涉及平凡寄存器的通道的特性是有益的。特别是，假设 $X$ 是一个平凡寄存器，$Y$ 是任意的，并考虑形式为 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 的通道，将 $X$ 转化为 $Y$。必须满足 $\Phi$ 的给定条件

$$\Phi(\alpha) = \alpha \rho \qquad (2.53)$$对于所有 $\alpha \in \mathbb{C}$，对于某个选择的 $\rho \in \mathrm{D}(\mathcal{Y})$，由于 $\Phi$ 必须是线性的，并且必须满足 $\Phi(1)$ 是半正定的且迹等于一。通道 $\Phi$ 由 (2.53) 定义，可以看作是在新的寄存器 $Y$ 中的量子状态 $\rho$ 的准备。平凡寄存器 $X$ 可以被视为这种准备的本质占位符，该准备将在通道 $\Phi$ 执行的任何时刻发生。通过这种方式，状态准备可以被看作是这种形式的通道的应用。

为了看到每个形式为 (2.53) 的映射确实是一个信道，对于任意选择的密度算子 $\rho \in \mathrm{D}(\mathcal{Y})$，可以检查完全正定性和迹保持的条件。该映射由 (2.53) 给出的 $\Phi$ 在 $\operatorname{Tr}(\rho)=1$ 时显然是保持迹的，而 $\Phi$ 的完全正定性由以下简单命题隐含。

**命题2.16.** 设 $\mathcal{Y}$ 是一个复欧几里得空间，$P \in \operatorname{Pos}(\mathcal{Y})$ 是一个正半定算子。定义为 $\Phi(\alpha)=\alpha P$ 的映射 $\Phi \in \mathrm{T}(\mathbb{C}, \mathcal{Y})$ 是完全正定的。

证明：设 $\mathcal{Z}$ 是任意复欧几里得空间。映射的作用 $\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}$ 在一个算子 $Z \in \mathrm{L}(\mathcal{Z}) = \mathrm{L}(\mathbb{C} \otimes \mathcal{Z})$ 上的作用是
$$(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(Z) = P \otimes Z. \tag{2.54}$$
如果 $Z$ 是半正定的，那么 $P \otimes Z$ 也是半正定的，并且因此 $\Phi$ 是完全正定的。 $\square$

## 迹映射作为一个通道

涉及一个平凡寄存器的通道的另一种情况是一个通道 $\Phi$ 将任意寄存器 $X$ 转化为一个平凡寄存器 $Y$。通过将复欧几里得空间 $\mathcal{Y}$ 与复数 $\mathbb{C}$ 进行等同，可以得到通道 $\Phi$ 必须采取的形式 $\Phi \in \mathrm{C}(\mathcal{X}, \mathbb{C})$。可能保持迹的唯一一种形式的映射是迹映射本身，因此必须成立
$$\Phi(X) = \operatorname{Tr}(X) \tag{2.55}$$
说一个寄存器 $X$ 已经转化为一个平凡的寄存器 $Y$ 等同于说 $X$ 已经被销毁、丢弃或简单地被忽略（假设平凡的寄存器 $Y$ 没有被提及）。这个信道实际上是在第2.1.3节中引入的，当时定义了量子态的缩减。

为了得出迹映射确实是一个有效的信道的结论，有必要验证它是完全正定的。证明这个简单事实的一种方法是将以下命题与命题2.16结合起来。

**命题2.17.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为一个正态映射。则 $\Phi^*$ 是正态的。

证明：由于 $\Phi$ 的正态性，对于每个正半定算子 $P \in \text{Pos}(\mathcal{X})$，成立
$$\Phi(P) \in \text{Pos}(\mathcal{Y}) \tag{2.56}$$
这等价于条件
$$\langle Q, \Phi(P) \rangle \ge 0 \tag{2.57}$$
对于所有 $P \in \text{Pos}(\mathcal{X})$ 和 $Q \in \text{Pos}(\mathcal{Y})$。由此得到
$$\langle \Phi^*(Q), P \rangle = \langle Q, \Phi(P) \rangle \ge 0 \tag{2.58}$$
对于所有 $P \in \text{Pos}(\mathcal{X})$ 和 $Q \in \text{Pos}(\mathcal{Y})$，这等价于
$$\Phi^*(Q) \in \text{Pos}(\mathcal{X}) \tag{2.59}$$
对于每个 $Q \in \text{Pos}(\mathcal{Y})$。因此，映射 $\Phi^*$ 是正态的。 $\square$

**注2.18.** 命题2.17意味着，对于每个完全正的映射 $\Phi \in \text{CP}(\mathcal{X}, \mathcal{Y})$，其伴随映射 $\Phi^*$ 也是完全正的；因为如果 $\Phi$ 是完全正的，则对于每个复欧几里得空间 $\mathcal{Z}$，$\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}$ 是正的，因此 $(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})^* = \Phi^* \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}$ 也是正的。

**推论2.19.** 迹映射 $\text{Tr} \in \text{T}(\mathcal{X}, \mathbb{C})$，对于任意复数欧几里得空间 $\mathcal{X}$ 的选择，是完全正定的。

证明：迹的伴随由 $\text{Tr}^*(\alpha) = \alpha \mathbb{1}_{\mathcal{X}}$ 给出，对于每个 $\alpha \in \mathbb{C}$。根据命题2.16，这个映射是完全正定的，因此根据注记2.18到命题2.17，迹映射是完全正定的。 $\square$

### 2.2.2 通道的表示和特征

假设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 是一个通道，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复数欧几里得空间。在某些情况下，将这样的通道抽象地视为一个完全正定且保持迹的线性映射 $\Phi: \mathrm{L}(\mathcal{X}) \rightarrow \mathrm{L}(\mathcal{Y})$ 可能足够了，不需要更多。在其他情况下，考虑这样一个通道的更具体的表示可能会有用。

本节讨论了通道的四种具体表示（以及复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的任意映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 的形式），这些不同的表示揭示了通道的有趣性质，并将在本书的不同情境中发挥作用。表示之间的简单关系通常允许我们从一种表示转换为另一种表示，因此可以选择最适合给定情境的表示。

#### 自然表示

对于任意选择的复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，以及每个线性映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$，显然有
$$\operatorname{vec}(X) \rightarrow \operatorname{vec}(\Phi(X)) \tag{2.60}$$
是线性的，因为它可以表示为线性映射的组合。因此，必然存在一个线性算子 $K(\Phi) \in \mathrm{L}(\mathcal{X} \otimes \mathcal{X}, \mathcal{Y} \otimes \mathcal{Y})$，满足
$$K(\Phi) \operatorname{vec}(X)=\operatorname{vec}(\Phi(X)) \tag{2.61}$$
算子 $K(\Phi)$ 是 $\Phi$ 的自然表示，它通过要求对于所有 $X \in \mathrm{L}(\mathcal{X})$ 都满足式(2.61)来唯一确定。$K(\Phi)$ 直接表示 $\Phi$ 作为线性映射的作用（相对于算子-向量对应关系）。

值得注意的是，映射 $K: \mathrm{T}(\mathcal{X}, \mathcal{Y}) \rightarrow \mathrm{L}(\mathcal{X} \otimes \mathcal{X}, \mathcal{Y} \otimes \mathcal{Y})$ 是线性的：
$$K(\alpha \Phi+\beta \Psi)=\alpha K(\Phi)+\beta K(\Psi) \tag{2.62}$$
对于所有的 $\alpha, \beta \in \mathbb{C}$ 和 $\Phi, \Psi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 的选择。此外，$K$ 是一个双射，因为给定映射 $\Phi$ 的作用可以从 $K(\Phi)$ 中恢复出来；对于每个算子 $X \in \mathrm{L}(\mathcal{X})$，满足 $Y=\Phi(X)$ 的唯一算子是 $\operatorname{vec}(Y)=K(\Phi) \operatorname{vec}(X)$。

自然表示尊重共轭的概念，意味着
$$K(\Phi^*) = (K(\Phi))^* \tag{2.63}$$
对于每个映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$（此处理解为 $K$ 是从 $\text{T}(\mathcal{Y}, \mathcal{X})$ 到 $\text{L}(\mathcal{Y} \otimes \mathcal{Y}, \mathcal{X} \otimes \mathcal{X})$ 的映射，在等式的左边通过颠倒上述定义中 $\mathcal{X}$ 和 $\mathcal{Y}$ 的角色获得）。尽管自然表示 $K(\Phi)$ 是映射 $\Phi$ 作为线性映射的直接表示，但这种表示是本节将要讨论的四种表示中与完全正定性和迹保持性最不直接相关的一种。因此，从本书的角度来看，它将是这四种表示中最不实用的一种。其中一个解释是，与映射 $\Phi$ 的输入和输出参数的算符结构相关的方面在 $K(\Phi)$ 中没有以方便或容易访问的形式表示。算符-向量对应关系会忽略这种结构。

#### Choi表示

对于任意选择的复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，可以定义一个映射 $J: \text{T}(\mathcal{X}, \mathcal{Y}) \to \text{L}(\mathcal{Y} \otimes \mathcal{X})$ 为
$$J(\Phi) = \left( \Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})} \right) \operatorname{vec}(\mathbb{1}_{\mathcal{X}}) \operatorname{vec}(\mathbb{1}_{\mathcal{X}})^* \tag{2.64}$$
或者，在假设 $\mathcal{X} = \mathbb{C}^{\Sigma}$ 的情况下，可以写成
$$J(\Phi) = \sum_{a,b \in \Sigma} \Phi(E_{a,b}) \otimes E_{a,b}. \tag{2.65)$$
算子 $J(\Phi)$ 被称为 $\Phi$ 的 Choi表示（或Choi算子）。从方程式 (2.65) 可以明显看出，映射 $J$ 是一个线性双射。证明映射 $J$ 是一个双射的另一种方法是观察到映射 $\Phi$ 的作用可以通过算子 $J(\Phi)$ 来恢复，通过以下方程式：
$$\Phi(X) = \text{Tr}_{\mathcal{X}} \left( J(\Phi) \left( \mathbb{1}_{\mathcal{Y}} \otimes X^\text{T} \right) \right). \tag{2.66}$$
算符结构 $J(\Phi)$ 与 $\Phi$ 的输入和输出参数的算符结构之间存在密切联系。这种联系的核心组成部分是给定映射的一个关键特性：$\Phi$ 是完全正的当且仅当 $J(\Phi)$ 是半正定的（如下面的定理2.22所证明的）。

对于给定的映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$，Choi表示 $J(\Phi)$ 的秩被称为 $\Phi$ 的 Choi秩。

#### Kraus表示

对于任意选择的复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，字母表 $\Sigma$，以及集合
$$\left\{A_{a}: a \in \Sigma\right\} \text{ 和 } \left\{B_{a}: a \in \Sigma\right\} \tag{2.67}$$
从空间 $\mathrm{L}(\mathcal{X}, \mathcal{Y})$ 中选择的算子中，可以定义一个线性映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为
$$\Phi(X)=\sum_{a \in \Sigma} A_{a} X B_{a}^{*} \tag{2.68}$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。表达式 (2.68) 是映射 $\Phi$ 的 Kraus表示。不久将证明，对于形式为 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 的每个映射，存在一个 Kraus表示。然而，与自然表示和 Choi表示不同，Kraus表示不是唯一的。

在假设 $\Phi$ 由上述方程 (2.68) 确定的情况下，成立
$$\Phi^{*}(Y)=\sum_{a \in \Sigma} A_{a}^{*} Y B_{a}, \tag{2.69}$$
这是根据迹的循环性质进行计算得出的结果：
$$\begin{aligned} \left\langle Y, \sum_{a \in \Sigma} A_{a} X B_{a}^{*}\right\rangle & =\sum_{a \in \Sigma} \operatorname{Tr}\left(Y^{*} A_{a} X B_{a}^{*}\right) \\ & =\sum_{a \in \Sigma} \operatorname{Tr}\left(B_{a}^{*} Y^{*} A_{a} X\right)=\left\langle\sum_{a \in \Sigma} A_{a}^{*} Y B_{a}, X\right\rangle \end{aligned} \tag{2.70}$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$ 和 $Y \in \mathrm{L}(\mathcal{Y})$。

在量子信息理论中，经常会遇到对于每个 $a \in \Sigma$，使得 $A_{a}=B_{a}$ 的 Kraus表示。正如下面的定理2.22所证明的那样，当考虑的映射是完全正定时，这样的表示存在。

#### Stinespring表示

假设 $\mathcal{X}$、$\mathcal{Y}$ 和 $\mathcal{Z}$ 是复欧几里得空间，$A$、$B \in \mathrm{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 是算子。然后可以定义一个映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为
$$\Phi(X) = \mathrm{Tr}_{\mathcal{Z}} (AXB^*) \tag{2.71}$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。表达式 (2.71) 是映射 $\Phi$ 的一个 Stinespring表示。类似于 Kraus表示，给定映射 $\Phi$，总是存在 Stinespring表示，并且不唯一。

如果一个映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 有一个 Stinespring表示形式为 (2.71)，那么它成立
$$\Phi^*(Y) = A^*(Y \otimes \mathbb{1}_{\mathcal{Z}}) B \tag{2.72}$$
这个观察结果来自于一个计算：
$$\begin{aligned} \langle Y, \Phi(X) \rangle &= \langle Y, \mathrm{Tr}_{\mathcal{Z}}(AXB^*) \rangle = \langle Y \otimes \mathbb{1}_{\mathcal{Z}}, AXB^* \rangle \\ &= \mathrm{Tr}\left( (Y \otimes \mathbb{1}_{\mathcal{Z}})^* AXB^* \right) = \mathrm{Tr}\left( B^*(Y \otimes \mathbb{1}_{\mathcal{Z}})^* AX \right) \\ &= \langle A^*(Y \otimes \mathbb{1}_{\mathcal{Z}}) B, X \rangle \end{aligned} \tag{2.73}$$
形式为 (2.72) 的表达式有时也被称为 Stinespring表示，尽管在本书中不会以这种方式使用术语。

与 Kraus表示类似，在量子信息理论中，人们常常遇到 $A = B$ 的 Stinespring表示。与 Kraus表示类似，只有当 $\Phi$ 是完全正定时，才存在这样的表示。

### 表示之间的关系

以下命题将上述四种表示相互关联，并（隐含地）展示了如何将任何一种表示转换为另一种表示。

**命题2.20.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，$\Sigma$ 是一个字母表，$\{A_a : a \in \Sigma\}, \{B_a : a \in \Sigma\} \subset \mathrm{L}(\mathcal{X}, \mathcal{Y})$ 是由 $\Sigma$ 索引的算子集合，$\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$。以下四个陈述与上述引入的四种表示相对应，并且是等价的：1. (自然表示。) 它成立
   $$K(\Phi) = \sum_{a \in \Sigma} A_a \otimes \overline{B_a}. \hfill (2.74)$$

2. (Choi表示。) 它成立
   $$J(\Phi) = \sum_{a \in \Sigma} \text{vec}(A_a) \text{vec}(B_a)^*. \hfill (2.75)$$

3. (Kraus表示。) 它成立
   $$\Phi(X) = \sum_{a \in \Sigma} A_a X B_a^* \hfill (2.76)$$
   对于所有 $X \in \text{L}(\mathcal{X})$。

4. (Stinespring表示。) 对于 $\mathcal{Z} = \mathbb{C}^{\Sigma}$ 和 $A, B \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 定义为
   $$A = \sum_{a \in \Sigma} A_a \otimes e_a \quad \text{和} \quad B = \sum_{a \in \Sigma} B_a \otimes e_a, \hfill (2.77)$$
   它成立
   $$\Phi(X) = \text{Tr}_{\mathcal{Z}} \left( A X B^* \right) \hfill (2.78)$$
   对于所有 $X \in \text{L}(\mathcal{X})$。

**证明。** 陈述3和4之间的等价性是一个直接的计算。陈述1和3之间的等价性可以从恒等式
$$\text{vec}(A_a X B_a^*) = (A_a \otimes \overline{B_a}) \text{vec}(X) \hfill (2.79)$$
对于所有的选择 $a \in \Sigma$ 和 $X \in \text{L}(\mathcal{X})$。最后，由方程式可得出2和3的等价性
$$\begin{aligned} (A_a \otimes \mathbb{1}_{\mathcal{X}}) \text{vec}(\mathbb{1}_{\mathcal{X}}) &= \text{vec}(A_a), \\ \text{vec}(\mathbb{1}_{\mathcal{X}})^* (B_a^* \otimes \mathbb{1}_{\mathcal{X}}) &= \text{vec}(B_a)^*, \end{aligned} \hfill (2.80)$$
对于每一个 $a \in \Sigma$ 都成立。 □

### 推论 2.21
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，设 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 是一个非零线性映射，设 $r = \text{rank}(J(\Phi))$ 是 $\Phi$ 的 Choi 秩。以下两个事实成立：

- 1. 对于 $\Sigma$ 是任意字母表，满足 $|\Sigma| = r$，存在一个 Kraus 表示 $\Phi$ 的形式为
  $$\Phi(X) = \sum_{a \in \Sigma} A_a X B_a^*, \quad (2.81)$$
  对于一些选择的 $\{A_a : a \in \Sigma\}, \{B_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Y})$。
- 2. 对于 $\mathcal{Z}$ 是任意复欧几里得空间，满足 $\dim(\mathcal{Z}) = r$，存在一个 Stinespring 表示的 $\Phi$ 的形式为
  $$\Phi(X) = \text{Tr}_{\mathcal{Z}} \left( AXB^* \right), \quad (2.82)$$
  对于一些选择的算子 $A, B \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$。

**证明。** 对于 $\Sigma$ 是任意字母表，满足 $|\Sigma| = r$，可以写成
$$J(\Phi) = \sum_{a \in \Sigma} u_a v_a^* \quad (2.83)$$
对于一些向量的选择
$$\{u_a : a \in \Sigma\}, \{v_a : a \in \Sigma\} \subset \mathcal{Y} \otimes \mathcal{X}. \quad (2.84)$$
特别地，可以选择 $\{u_a : a \in \Sigma\}$ 作为子空间 $\text{im}(J(\Phi))$ 的任意一组基，这唯一确定了一组 $\{v_a : a \in \Sigma\}$，满足式(2.83)。取 $\{A_a : a \in \Sigma\}$ 和 $\{B_a : a \in \Sigma\}$ 为定义的算子，满足以下方程
$$\text{vec}(A_a) = u_a \quad \text{和} \quad \text{vec}(B_a) = v_a \quad (2.85)$$
对于每个 $a \in \Sigma$，根据命题2.20可知(2.81)是 $\Phi$ 的 Kraus 表示。此外，对于 $A, B \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 定义的算子，式(2.82)是 $\Phi$ 的 Stinespring 表示：
$$A = \sum_{a \in \Sigma} A_a \otimes e_a \quad \text{和} \quad B = \sum_{a \in \Sigma} B_a \otimes e_a, \quad (2.86)$$
这证明完成了。 □

## 完全正性映射的特征

基于它们的 Choi、Kraus 和 Stinespring 表示，现在将介绍完全正性映射的特征。

### 定理 2.22
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 是一个非零映射。以下陈述等价：

- 1. $\Phi$ 是完全正性的。
- 2. $\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})}$ 是正的。
- 3. $J(\Phi) \in \text{Pos}(\mathcal{Y} \otimes \mathcal{X})$。
- 4. 存在一个字母表 $\Sigma$ 和一个集合 $\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Y})$，使得
  $$\Phi(X) = \sum_{a \in \Sigma} A_a X A_a^* \tag{2.87}$$
  对于所有 $X \in \text{L}(\mathcal{X})$。
- 5. 对于满足 $|\Sigma| = \text{rank}(J(\Phi))$ 的字母表 $\Sigma$，陈述4成立。
- 6. 存在一个复欧几里得空间 $\mathcal{Z}$ 和一个算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 使得
  $$\Phi(X) = \text{Tr}_{\mathcal{Z}} (AXA^*) \tag{2.88}$$
  对于所有的 $X \in \text{L}(\mathcal{X})$ 成立。
- 7. 对于维度等于 $\text{rank}(J(\Phi))$ 的 $\mathcal{Z}$，命题6成立。

**证明。** 通过建立这七个陈述之间的蕴含关系来证明定理的等价性。将要证明的蕴含关系总结如下：
(1) $\Rightarrow$ (2) $\Rightarrow$ (3) $\Rightarrow$ (5) $\Rightarrow$ (4) $\Rightarrow$ (1)
(5) $\Rightarrow$ (7) $\Rightarrow$ (6) $\Rightarrow$ (1)

注意，其中一些蕴含关系是显然的：陈述1通过完全正性性的定义蕴含陈述2，陈述5显然蕴含陈述4，陈述7显然蕴含陈述6，陈述5通过命题2.20蕴含陈述7。假设 $\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})}$ 是正的。鉴于
$$\text{vec}(\mathbb{1}_{\mathcal{X}}) \text{vec}(\mathbb{1}_{\mathcal{X}})^* \in \text{Pos}(\mathcal{X} \otimes \mathcal{X}) \tag{2.89}$$
和
$$J(\Phi) = (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})})(\text{vec}(\mathbb{1}_{\mathcal{X}}) \text{vec}(\mathbb{1}_{\mathcal{X}})^*), \hfill (2.90)$$
由此可知 $J(\Phi) \in \text{Pos}(\mathcal{Y} \otimes \mathcal{X})$。因此，陈述2暗示了陈述3。

接下来，假设 $J(\Phi) \in \text{Pos}(\mathcal{Y} \otimes \mathcal{X})$。根据谱定理（推论1.4），再加上正半定算子的每个特征值都是非负的事实，可以写成
$$J(\Phi) = \sum_{a \in \Sigma} u_a u_a^*, \hfill (2.91)$$
对于某个字母表 $\Sigma$ 的选择，使得 $|\Sigma| = \text{rank}(J(\Phi))$ 和一个集合
$$\{u_a : a \in \Sigma\} \subset \mathcal{Y} \otimes \mathcal{X} \hfill (2.92)$$
的向量。将 $A_a \in \text{L}(\mathcal{X}, \mathcal{Y})$ 定义为方程 $\text{vec}(A_a) = u_a$ 对于每个 $a \in \Sigma$ 成立，那么有 $J(\Phi) =$
$$\sum_{a \in \Sigma} \text{vec}(A_a) \text{vec}(A_a)^*. \hfill (2.93)$$
根据命题2.20，方程(2.87)对于每个 $X \in \text{L}(\mathcal{X})$ 都成立，从而证明了命题3蕴含命题5。

现在假设对于某个字母表 $\Sigma$ 和一个集合
$$\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Y}) \hfill (2.94)$$
的算子，方程(2.87)对于每个 $X \in \text{L}(\mathcal{X})$ 都成立。对于一个复欧几里得空间 $\mathcal{W}$ 和一个正半定算子 $P \in \text{Pos}(\mathcal{X} \otimes \mathcal{W})$，很明显
$$(A_a \otimes \mathbb{1}_{\mathcal{W}}) P (A_a \otimes \mathbb{1}_{\mathcal{W}})^* \in \text{Pos}(\mathcal{Y} \otimes \mathcal{W}) \hfill (2.95)$$
对于每个 $a \in \Sigma$，因此
$$\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{W})} (P) \in \text{Pos}(\mathcal{Y} \otimes \mathcal{W}) \hfill (2.96)$$
由于 $\text{Pos}(\mathcal{Y} \otimes \mathcal{W})$ 的凸性。由此可知 $\Phi$ 是完全正的，因此命题4蕴含命题1。

最后，假设对于每个 $X \in \text{L}(\mathcal{X})$，存在一个复欧几里得空间 $\mathcal{Z}$ 和一个算子 $A \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$，使得(2.88)成立。对于任意的复欧几里得空间 $\mathcal{W}$ 和任意的正半定算子 $P \in \text{Pos}(\mathcal{X} \otimes \mathcal{W})$，很明显
$$(A \otimes \mathbb{1}_{\mathcal{W}}) P (A \otimes \mathbb{1}_{\mathcal{W}})^* \in \text{Pos}(\mathcal{Y} \otimes \mathcal{Z} \otimes \mathcal{W}), \hfill (2.97)$$
因此
$$\left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{W})}\right)(P) = \text{Tr}_{\mathcal{Z}}\left(\left(A \otimes \mathbb{1}_{\mathcal{W}}\right) P\left(A \otimes \mathbb{1}_{\mathcal{W}}\right)^*\right) \in \text{Pos}(\mathcal{Y} \otimes \mathcal{W}) \quad (2.98)$$
由于迹的完全正定性（推论2.19），映射 $\Phi$ 因此是完全正定的，因此命题6 蕴含命题1，从而完成了证明。 □

该定理的一个推论是以下推论，它涉及给定完全正定映射的 Kraus 表示。

### 推论 2.23
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Sigma$ 为一个字母表，并假设 $\{A_a : a \in \Sigma\}, \{B_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Y})$ 是一组算子，其中
$$\sum_{a \in \Sigma} A_a X A_a^* = \sum_{a \in \Sigma} B_a X B_a^* \quad (2.99)$$
对于所有的 $X \in \text{L}(\mathcal{X})$。存在一个酉算子 $U \in \text{U}(\mathbb{C}^{\Sigma})$ 使得
$$B_a = \sum_{b \in \Sigma} U(a, b) A_b \quad (2.100)$$
对于所有的 $a \in \Sigma$。

**证明。** 这些映射
$$X \to \sum_{a \in \Sigma} A_a X A_a^* \quad \text{和} \quad X \to \sum_{a \in \Sigma} B_a X B_a^* \quad (2.101)$$
对于所有的 $X \in \text{L}(\mathcal{X})$，它们的 Choi 表示必须相等：
$$\sum_{a \in \Sigma} \text{vec}(A_a) \text{vec}(A_a)^* = \sum_{a \in \Sigma} \text{vec}(B_a) \text{vec}(B_a)^* \quad (2.102)$$
令 $\mathcal{Z} = \mathbb{C}^{\Sigma}$，并定义向量 $u, v \in \mathcal{Y} \otimes \mathcal{X} \otimes \mathcal{Z}$ 为
$$u = \sum_{a \in \Sigma} \text{vec}(A_a) \otimes e_a \quad \text{和} \quad v = \sum_{a \in \Sigma} \text{vec}(B_a) \otimes e_a, \quad (2.103)$$
以便
$$\begin{aligned} \text{Tr}_{\mathcal{Z}}(uu^*) &= \sum_{a \in \Sigma} \text{vec}(A_a) \text{vec}(A_a)^* \\ &= \sum_{a \in \Sigma} \text{vec}(B_a) \text{vec}(B_a)^* = \text{Tr}_{\mathcal{Z}}(vv^*). \end{aligned} \quad (2.104)$$
根据纯化的酉等价性（定理2.11），必然存在一个酉算符 $U \in \text{U}(\mathcal{Z})$ 使得
$$v = (\mathbb{1}_{\mathcal{Y} \otimes \mathcal{X}} \otimes U)u. \quad (2.105)$$
因此，对于每个 $a \in \Sigma$ 都有
$$\text{vec}(B_a) = (\mathbb{1}_{\mathcal{Y} \otimes \mathcal{X}} \otimes e_a^*)v = (\mathbb{1}_{\mathcal{Y} \otimes \mathcal{X}} \otimes e_a^* U)u = \sum_{b \in \Sigma} U(a, b) \text{vec}(A_b), \quad (2.106)$$
这相当于(2.100)。 □

### 推论 2.24
设 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 是复欧几里得空间，让算子 $A, B \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 满足方程
$$\text{Tr}_{\mathcal{Z}} (A X A^*) = \text{Tr}_{\mathcal{Z}} (B X B^*) \quad (2.107)$$
对于每个 $X \in \text{L}(\mathcal{X})$ 成立。存在一个酉算符 $U \in \text{U}(\mathcal{Z})$ 使得
$$B = (\mathbb{1}_{\mathcal{Y}} \otimes U)A. \quad (2.108)$$

**证明。** 令 $\Sigma$ 为字母表，使得 $\mathcal{Z} = \mathbb{C}^{\Sigma}$，并定义两个集合 $\{A_a : a \in \Sigma\}, \{B_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Y})$ 的算子
$$A_a = (\mathbb{1}_{\mathcal{Y}} \otimes e_a^*)A \quad \text{和} \quad B_a = (\mathbb{1}_{\mathcal{Y}} \otimes e_a*)B, \quad (2.109)$$
对于每个 $a \in \Sigma$，所以
$$A = \sum_{a \in \Sigma} A_a \otimes e_a \quad \text{和} \quad B = \sum_{a \in \Sigma} B_a \otimes e_a. \quad (2.110)$$
方程式 (2.107) 等价于推论 2.23 中的 (2.99)。根据那个推论，存在一个酉算子 $U \in \text{U}(\mathcal{Z})$ 使得 (2.100) 成立，这等价于 $B = (\mathbb{1}_{\mathcal{Y}} \otimes U)A$。 □

如果一个映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 保持共轭对称性，那么它满足以下条件：对于所有的 $H \in \text{Herm}(\mathcal{X})$，都有 $\Phi(H) \in \text{Herm}(\mathcal{Y})$。通过使用定理2.22，证明了以下定理，提供了这类映射的四种替代特征。

## 定理 2.25
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为一个映射。以下陈述等价：

1. $\Phi$ 保持厄米性（共轭对称性）。
2. 对于每个 $X \in \text{L}(\mathcal{X})$，都有 $(\Phi(X))^* = \Phi(X^*)$ 成立。
3. $J(\Phi) \in \text{Herm}(\mathcal{Y} \otimes \mathcal{X})$。
4. 存在完全正映射 $\Phi_0, \Phi_1 \in \text{CP}(\mathcal{X}, \mathcal{Y})$，使得 $\Phi = \Phi_0 - \Phi_1$。
5. 存在正映射 $\Phi_0, \Phi_1 \in \text{T}(\mathcal{X}, \mathcal{Y})$，使得 $\Phi = \Phi_0 - \Phi_1$。

证明：首先假设 $\Phi$ 是保持厄米性的。对于任意的算符 $X \in \text{L}(\mathcal{X})$，可以写成 $X = H + iK$，其中 $H, K \in \text{Herm}(\mathcal{X})$ 被定义为
$$H = \frac{X + X^*}{2} \quad \text{和} \quad K = \frac{X - X^*}{2i}. \quad (2.111)$$

由于 $\Phi(H)$ 和 $\Phi(K)$ 都是厄米算符且 $\Phi$ 是线性的，因此
$$\begin{aligned} (\Phi(X))^* &= (\Phi(H) + i\Phi(K))^* \\ &= \Phi(H)^* - i\Phi(K)^* \\ &= \Phi(H) - i\Phi(K) = \Phi(H - iK) = \Phi(X^*). \end{aligned} \quad (2.112)$$
因此，命题 1 蕴含命题 2。

接下来，假设命题 2 成立，并且 $\Sigma$ 是基准字母表，则有
$$\begin{aligned} J(\Phi)^* &= \sum_{a,b \in \Sigma} (\Phi(E_{a,b}) \otimes E_{a,b})^* = \sum_{a,b \in \Sigma} \Phi(E_{a,b})^* \otimes E_{a,b}^* \\ &= \sum_{a,b \in \Sigma} \Phi(E_{a,b}^*) \otimes E_{b,a} = \sum_{a,b \in \Sigma} \Phi(E_{b,a}) \otimes E_{b,a} = J(\Phi). \end{aligned} \quad (2.113)$$
由此可知 $J(\Phi)$ 是厄米算符，因此命题 3 成立。

现在假设命题 3 成立。令 $J(\Phi) = P_0 - P_1$ 为 $J(\Phi)$ 的 Jordan-Hahn 分解，令 $\Phi_0, \Phi_1 \in \text{CP}(\mathcal{X}, \mathcal{Y})$ 为满足 $J(\Phi_0) = P_0$ 和 $J(\Phi_1) = P_1$ 的映射。由于 $P_0$ 和 $P_1$ 是半正定的，根据定理 2.22，$\Phi_0$ 和 $\Phi_1$ 是完全正映射。通过与 Choi 表示相关联的映射的线性性，可以得出 $J(\Phi) = J(\Phi_0 - \Phi_1)$ 的结论，因此 $\Phi = \Phi_0 - \Phi_1$，从而得出了第 4 个陈述的结论。

第 4 个陈述显然蕴含了第 5 个陈述。

最后，假设第 5 个陈述成立。设 $H \in \text{Herm}(\mathcal{X})$ 为一个厄米算子，且 $H = P_0 - P_1$，其中 $P_0, P_1 \in \text{Pos}(\mathcal{X})$ 为 Jordan-Hahn 分解的结果。根据 $\Phi_0$ 和 $\Phi_1$ 的正性，对于所有的 $a,b \in \{0,1\}$，有 $\Phi_a(P_b) \in \text{Pos}(\mathcal{Y})$。因此，可以得出
$$\Phi(H) = \left(\Phi_0(P_0) + \Phi_1(P_1)\right) - \left(\Phi_0(P_1) + \Phi_1(P_0)\right) \quad (2.114)$$
即 $\Phi(H)$ 是两个正半定算子之差，因此是厄米的。由此陈述 1 成立。

由于陈述 (1) $\Rightarrow$ (2) $\Rightarrow$ (3) $\Rightarrow$ (4) $\Rightarrow$ (5) $\Rightarrow$ (1) 之间的推论已经建立，定理得证。 $\square$

## 迹保持映射的特征

下一个定理提供了迹保持映射类的多个特征，以类似于定理 2.22 的方式呈现。

## 定理 2.26
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为一个映射。以下陈述等价：

1. $\Phi$ 是迹保持的。
2. $\Phi^*$ 是幺正的（Unital）。
3. $\operatorname{Tr}_{\mathcal{Y}}(J(\Phi)) = \mathbb{1}_{\mathcal{X}}$。
4. 存在一个 Kraus 表示
   $$\Phi(X) = \sum_{a \in \Sigma} A_a X B_a^* \quad (2.115)$$
   对于其中的算子 $\{A_a : a \in \Sigma\}$ 和 $\{B_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Y})$ 满足
   $$\sum_{a \in \Sigma} A_a^* B_a = \mathbb{1}_{\mathcal{X}}. \quad (2.116)$$
5. 对于 $\Phi$ 的所有形式的 Kraus 表示，算子 $\{A_a : a \in \Sigma\}$ 和 $\{B_a : a \in \Sigma\}$ 均满足方程 (2.116)。
6. 存在一个 Stinespring 表示
   $$\Phi(X) = \text{Tr}_{\mathcal{Z}}(AXB^*) \quad (2.117)$$
   对于其中的算子 $A, B \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 满足 $A^* B = \mathbb{1}_{\mathcal{X}}$。
7. 对于 $\Phi$ 的所有形式的 Stinespring 表示，算子 $A$ 和 $B$ 满足 $A^* B = \mathbb{1}_{\mathcal{X}}$。

证明：在假设 $\Phi$ 是迹保持的情况下，有
$$\langle \mathbb{1}_{\mathcal{X}}, X \rangle = \operatorname{Tr}(X) = \operatorname{Tr}(\Phi(X)) = \langle \mathbb{1}_{\mathcal{Y}}, \Phi(X) \rangle = \langle \Phi^*(\mathbb{1}_{\mathcal{Y}}), X \rangle, \quad (2.118)$$
所以
$$\langle \mathbb{1}_{\mathcal{X}} - \Phi^*(\mathbb{1}_{\mathcal{Y}}), X \rangle = 0 \quad (2.119)$$
对于所有 $X \in \operatorname{L}(\mathcal{X})$ 成立。由此可得 $\Phi^*(\mathbb{1}_{\mathcal{Y}}) = \mathbb{1}_{\mathcal{X}}$，因此 $\Phi^*$ 是幺正的。类似地，假设 $\Phi^*$ 是幺正的，则有
$$\operatorname{Tr}(\Phi(X)) = \langle \mathbb{1}_{\mathcal{Y}}, \Phi(X) \rangle = \langle \Phi^*(\mathbb{1}_{\mathcal{Y}}), X \rangle = \langle \mathbb{1}_{\mathcal{X}}, X \rangle = \operatorname{Tr}(X) \quad (2.120)$$
对于每个 $X \in \operatorname{L}(\mathcal{X})$，因此 $\Phi$ 是迹保持的。已经证明了陈述 1 和 2 的等价性。

接下来，假设
$$\Phi(X) = \sum_{a \in \Sigma} A_a X B_a^* \quad (2.121)$$
是一个 Kraus 表示。由此可得
$$\Phi^*(Y) = \sum_{a \in \Sigma} A_a^* Y B_a \quad (2.122)$$
对于每个 $Y \in \operatorname{L}(\mathcal{Y})$，特别地有
$$\Phi^*(\mathbb{1}_{\mathcal{Y}}) = \sum_{a \in \Sigma} A_a^* B_a. \quad (2.123)$$
因此，如果 $\Phi^*$ 是幺正的，那么
$$\sum_{a \in \Sigma} A_a^* B_a = \mathbb{1}_{\mathcal{X}}, \quad (2.124)$$
证明了陈述 2 蕴含陈述 5。另一方面，如果 (2.124) 成立，则有 $\Phi^*(\mathbb{1}_{\mathcal{Y}}) = \mathbb{1}_{\mathcal{X}}$，因此 $\Phi^*$ 是幺正的，陈述 4 蕴含陈述 2。由于陈述 5 显然蕴含陈述 4，已经证明了陈述 2、4 和 5 的等价性。

现在假设 $\Phi(X) = \operatorname{Tr}_{\mathcal{Z}} (A X B^*)$ 是 $\Phi$ 的 Stinespring 表示。由此可得
$$\Phi^*(Y) = A^* (Y \otimes \mathbb{1}_{\mathcal{Z}}) B \quad (2.125)$$
对于所有 $Y \in \operatorname{L}(\mathcal{Y})$，特别地 $\Phi^*(\mathbb{1}_{\mathcal{Y}}) = A^* B$。陈述 2、6 和 7 的等价性推理与陈述 2、4 和 5 的情况相同。

最后，设 $\Gamma$ 是字母表使得 $\mathcal{X} = \mathbb{C}^\Gamma$，并考虑算子
$$\text{Tr}_{\mathcal{Y}}(J(\Phi)) = \sum_{a,b \in \Gamma} \text{Tr}(\Phi(E_{a,b}))E_{a,b}. \quad (2.126)$$ 

如果 $\Phi$ 是迹保持的，则有
$$\text{Tr}(\Phi(E_{a,b})) = \begin{cases} 1 & \text{当 } a = b \text{ 时} \\ 0 & \text{当 } a \neq b \text{ 时} \end{cases} \quad (2.127)$$ 
因此
$$\text{Tr}_{\mathcal{Y}}(J(\Phi)) = \sum_{a \in \Gamma} E_{a,a} = \mathbb{1}_{\mathcal{X}}. \quad (2.128)$$ 

相反地，如果 $\text{Tr}_{\mathcal{Y}}(J(\Phi)) = \mathbb{1}_{\mathcal{X}}$，考虑表达式 (2.126) 可知 (2.127) 必须成立。通过线性性以及 $\{E_{a,b} : a,b \in \Gamma\}$ 是 $\text{L}(\mathcal{X})$ 的一组基，可知映射 $\Phi$ 是保持迹的。因此，陈述 1 和 3 是等价的，证明完成。 $\square$

### 通道的特征描述

定理 2.22 和 2.26 可以结合起来，基于它们的 Choi、Kraus 和 Stinespring 表示提供通道的特征描述。

**推论 2.27.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为映射。以下陈述等价：

1. $\Phi$ 是一个通道。
2. $J(\Phi) \in \text{Pos}(\mathcal{Y} \otimes \mathcal{X})$ 且 $\text{Tr}_{\mathcal{Y}}(J(\Phi)) = \mathbb{1}_{\mathcal{X}}$。
3. 存在一个字母表 $\Sigma$ 和一个集合 $\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Y})$ 满足
   $$\sum_{a \in \Sigma} A_a^* A_a = \mathbb{1}_{\mathcal{X}} \quad \text{且} \quad \Phi(X) = \sum_{a \in \Sigma} A_a X A_a^* \quad (2.129)$$
   对于所有 $X \in \text{L}(\mathcal{X})$。
4. 对于 $|\Sigma| = \text{rank}(J(\Phi))$，命题 3 成立。
5. 存在一个复欧几里得空间 $\mathcal{Z}$ 和一个等距映射 $A \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$，使得
   $$\Phi(X) = \text{Tr}_{\mathcal{Z}} \left( AXA^* \right) \quad (2.130)$$
   对于所有的 $X \in \text{L}(\mathcal{X})$ 成立。
6. 在额外要求 $\text{dim}(\mathcal{Z}) = \text{rank}(J(\Phi))$ 下，命题 5 成立。

对于每个复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，通道集合 $\mathrm{C}(\mathcal{X}, \mathcal{Y})$ 是紧致且凸的。证明这个事实的一种方法利用了前面的推论。

## 命题 2.28
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间。集合 $\mathrm{C}(\mathcal{X}, \mathcal{Y})$ 是紧致且凸的。

证明：定义 Choi 表示的映射 $J : \mathrm{T}(\mathcal{X}, \mathcal{Y}) \to \mathrm{L}(\mathcal{Y} \otimes \mathcal{X})$ 是线性且可逆的。根据推论 2.27，有 $J(\mathrm{C}(\mathcal{X}, \mathcal{Y})) = \mathcal{A}$，其中
$$\mathcal{A} = \left\{ X \in \text{Pos}(\mathcal{Y} \otimes \mathcal{X}) : \text{Tr}_{\mathcal{Y}}(X) = \mathbb{1}_{\mathcal{X}} \right\}. \quad (2.131)$$
因此，只需证明 $\mathcal{A}$ 是紧致且凸的。显然，$\mathcal{A}$ 是闭合且凸的，因为它是正半定锥体 $\text{Pos}(\mathcal{Y} \otimes \mathcal{X})$ 与仿射子空间
$$\left\{ X \in \mathrm{L}(\mathcal{Y} \otimes \mathcal{X}) : \text{Tr}_{\mathcal{Y}}(X) = \mathbb{1}_{\mathcal{X}} \right\} \quad (2.132)$$
的交集，这两者都是闭合且凸的。为了完成证明，只需证明 $\mathcal{A}$ 是有界的。对于每个 $X \in \mathcal{A}$，有
$$\|X\|_1 = \text{Tr}(X) = \text{Tr}\left(\text{Tr}_{\mathcal{Y}}(X)\right) = \text{Tr}(\mathbb{1}_{\mathcal{X}}) = \dim(\mathcal{X}), \quad (2.133)$$
因此 $\mathcal{A}$ 是有界的。 $\square$

推论 2.27 在本书中经常被使用。下一个命题建立在纯化的酉等价性（定理 2.11）的基础上，将给定正半定算子的纯化与该算子的任何扩展联系起来。

## 命题 2.29
让 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 是复欧几里得空间，并假设 $u \in \mathcal{X} \otimes \mathcal{Y}$ 和 $P \in \text{Pos}(\mathcal{X} \otimes \mathcal{Z})$ 满足
$$\text{Tr}_{\mathcal{Y}}\left(u u^*\right) = \text{Tr}_{\mathcal{Z}}(P). \quad (2.134)$$
存在一个通道 $\Phi \in \mathrm{C}(\mathcal{Y}, \mathcal{Z})$ 使得
$$\left(\mathbb{1}_{\mathrm{L}(\mathcal{X})} \otimes \Phi\right)\left(u u^*\right) = P. \quad (2.135)$$

证明：设 $\mathcal{W}$ 是一个维度足够大的复欧几里得空间，满足
$$\dim(\mathcal{W}) \geq \text{rank}(P) \quad \text{且} \quad \dim(\mathcal{Z} \otimes \mathcal{W}) \geq \dim(\mathcal{Y}), \quad (2.136)$$
并且让 $A \in \text{L}(\mathcal{Y}, \mathcal{Z} \otimes \mathcal{W})$ 是任意的等距变换。同时让 $v \in \mathcal{X} \otimes \mathcal{Z} \otimes \mathcal{W}$ 满足 $\text{Tr}_{\mathcal{W}}(vv^*) = P$。由此可得
$$\operatorname{Tr}_{\mathcal{Z} \otimes \mathcal{W}} \left( (\mathbb{1}_{\mathcal{X}} \otimes A) uu^* (\mathbb{1}_{\mathcal{X}} \otimes A)^* \right) = \text{Tr}_{\mathcal{Y}}(uu^*) = \text{Tr}_{\mathcal{Z}}(P) = \text{Tr}_{\mathcal{Z} \otimes \mathcal{W}}(vv^*). \quad (2.137)$$
根据定理 2.11，必然存在一个酉算子 $U \in \text{U}(\mathcal{Z} \otimes \mathcal{W})$ 使得
$$(\mathbb{1}_{\mathcal{X}} \otimes UA) u = v. \quad (2.138)$$
将 $\Phi \in \text{T}(\mathcal{Y}, \mathcal{Z})$ 定义为
$$\Phi(Y) = \text{Tr}_{\mathcal{W}} ((UA) Y (UA)^*) \quad (2.139)$$
根据推论 2.27，可以得出 $\Phi$ 是一个通道。且有
$$(\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \Phi)(uu^*) = \text{Tr}_{\mathcal{W}} ((\mathbb{1}_{\mathcal{X}} \otimes UA) uu^* (\mathbb{1}_{\mathcal{X}} \otimes UA)^*) = \text{Tr}_{\mathcal{W}}(vv^*) = P, \quad (2.140)$$
如所需。 $\square$

### 2.2.3 通道和其他映射的示例

本节描述了通道和其他映射的示例，以及根据上述四种表示的规范。本书中将遇到许多其他示例和通道的一般分类。

### 等距和酉通道

设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $A, B \in \text{L}(\mathcal{X}, \mathcal{Y})$ 为算子，并考虑由映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 定义的情况
$$\Phi(X) = AXB^* \quad (2.141)$$
对于所有 $X \in \text{L}(\mathcal{X})$。

在 $A = B$ 的情况下，并且假设这个算子是从 $\mathcal{X}$ 到 $\mathcal{Y}$ 的线性等距映射，根据推论 2.27 可知 $\Phi$ 是一个信道。这样的信道被称为等距信道。如果 $\mathcal{Y} = \mathcal{X}$ 且 $A = B$ 是一个酉算子，那么 $\Phi$ 被称为一个酉信道。酉信道以及酉信道的凸组合在第 4 章中有更详细的讨论。

映射 $\Phi$ 的自然表示如式 (2.141) 所定义：

$$K(\Phi) = A \otimes \bar{B} \tag{2.142}$$

而 $\Phi$ 的 Choi 表示为：

$$J(\Phi) = \operatorname{vec}(A) \operatorname{vec}(B)^*. \tag{2.143}$$

式 (2.141) 是 $\Phi$ 的 Kraus 表示，也可以看作是 Stinespring 表示的一个简单例子，如果取 $\mathcal{Z} = \mathbb{C}$ 并观察到迹在 $\mathbb{C}$ 上的作用是恒等映射。恒等映射 $\mathbb{1}_{\text{L}(\mathcal{X})}$ 是一个酉信道的简单例子。这个信道的自然表示是恒等算子 $\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{X}}$，而它的 Choi 表示由秩为一的算子 $\operatorname{vec}(\mathbb{1}_{\mathcal{X}})\operatorname{vec}(\mathbb{1}_{\mathcal{X}})^*$ 给出。

### 替代信道和完全去极化信道

设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $A \in \text{L}(\mathcal{X})$ 和 $B \in \text{L}(\mathcal{Y})$ 为算子，并考虑映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 定义为：

$$\Phi(X) = \langle A, X \rangle B \tag{2.144}$$

映射 $\Phi$ 的自然表示为：

$$K(\Phi) = \operatorname{vec}(B) \operatorname{vec}(A)^*, \tag{2.145}$$

而 $\Phi$ 的 Choi 表示为：

$$J(\Phi) = B \otimes \bar{A}. \tag{2.146}$$

可以构造 $\Phi$ 的 Kraus 和 Stinespring 表示，尽管在这种特殊情况下它们不一定具有启发性。获得 $\Phi$ 的 Kraus 表示的一种方法是首先写出：

$$A = \sum_{a \in \Sigma} u_a x_a^* \text{ 和 } B = \sum_{b \in \Gamma} v_b y_b^*, \tag{2.147}$$

对于一些字母表选择 $\Sigma$ 和 $\Gamma$ 以及四组向量：$\{u_a : a \in \Sigma\}, \{x_a : a \in \Sigma\} \subset \mathcal{X}$ 和 $\{v_b : b \in \Gamma\}, \{y_b : b \in \Gamma\} \subset \mathcal{Y}$。

因此，$\Phi$ 的一个 Kraus 表示为：

$$\Phi(X) = \sum_{(a,b) \in \Sigma \times \Gamma} C_{a,b} X D_{a,b}^* \tag{2.149}$$

其中 $C_{a,b} = v_b u_a^*$ 和 $D_{a,b} = y_b x_a^*$ 对于每个 $a \in \Sigma$ 和 $b \in \Gamma$，以及一个 Stinespring 表示为：

$$\Phi(X) = \text{Tr}_{\mathcal{Z}}(CXD^*), \tag{2.150}$$

其中：

$$C = \sum_{(a,b) \in \Sigma \times \Gamma} C_{a,b} \otimes e_{(a,b)}, \quad D = \sum_{(a,b) \in \Sigma \times \Gamma} D_{a,b} \otimes e_{(a,b)}, \tag{2.151}$$

且 $\mathcal{Z} = \mathbb{C}^{\Sigma \times \Gamma}$。

如果 $A$ 和 $B$ 是半正定算子，并且映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 由 (2.144) 定义，对于所有 $X \in \text{L}(\mathcal{X})$，$J(\Phi) = B \otimes \bar{A}$ 是半正定的，因此根据定理 2.22，$\Phi$ 是完全正映射。在 $A = \mathbb{1}_{\mathcal{X}}$ 和 $B = \sigma$ 的情况下，其中 $\sigma \in \text{D}(\mathcal{Y})$，映射 $\Phi$ 也是迹保持的，因此是一个信道。正如之前所指出的，这样的信道是一个替代信道——它有效地丢弃其输入，并用状态 $\sigma$ 替换它。

完全去极化信道 $\Omega \in \text{C}(\mathcal{X})$ 是一个重要的替代信道。该信道的定义为：

$$\Omega(X) = \text{Tr}(X) \omega \tag{2.152}$$

对于所有 $X \in \text{L}(\mathcal{X})$，其中：

$$\omega = \frac{\mathbb{1}_{\mathcal{X}}}{\text{dim}(\mathcal{X})} \tag{2.153}$$

表示与空间 $\mathcal{X}$ 相关的完全混合态。符号 $\Omega$ 是唯一的信道，将每个密度算子转化为这个完全混合态：$\Omega(\rho) = \omega$ 对于所有 $\rho \in \text{D}(\mathcal{X})$。从方程式 (2.145) 和 (2.146) 可以得出，完全去极化信道 $\Omega \in \text{C}(\mathcal{X})$ 的自然表示是：

$$K(\Omega) = \frac{\text{vec}(\mathbb{1}_{\mathcal{X}}) \text{vec}(\mathbb{1}_{\mathcal{X}})^*}{\text{dim}(\mathcal{X})}, \tag{2.154}$$

而该信道的 Choi 表示是：

$$J(\Omega) = \frac{\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{X}}}{\text{dim}(\mathcal{X})}. \tag{2.155}$$

### 转置映射

设 $\Sigma$ 为一个字母表，令 $\mathcal{X} = \mathbb{C}^\Sigma$，令 $T \in \text{T}(\mathcal{X})$ 表示转置映射，定义如下：

$$T(X) = X^T \tag{2.156}$$

对于所有 $X \in \text{L}(\mathcal{X})$ 成立。由于与纠缠态的性质有关，这个映射在第 6 章中起着重要作用。根据定义，$T$ 的自然表示 $K(T)$ 必须满足：

$$K(T) \text{vec}(X) = \text{vec}(X^T) \tag{2.157}$$

对于所有 $X \in \text{L}(\mathcal{X})$ 成立。通过考虑形如 $X = uv^T$ 的算子，其中向量 $u, v \in \mathcal{X}$，可以得到：

$$K(T)(u \otimes v) = v \otimes u. \tag{2.158}$$

由此可得 $K(T) = W$，其中 $W \in \text{L}(\mathcal{X} \otimes \mathcal{X})$ 是交换算子，其定义为 $W(u \otimes v) = v \otimes u$，对于所有向量 $u, v \in \mathcal{X}$。$T$ 的 Choi 表示也等于交换算子，因为：

$$J(T) = \sum_{a,b \in \Sigma} E_{b,a} \otimes E_{a,b} = W. \tag{2.159}$$

在假设 $|\Sigma| \ge 2$ 的情况下，根据定理 2.22 可知 $T$ 不是一个完全正映射，因为在这种情况下 $W$ 不是一个正半定算子。

$T$ 的一个 Kraus 表示的例子是：

$$T(X) = \sum_{a,b \in \Sigma} E_{a,b} X E_{b,a}^* \tag{2.160}$$

对于所有 $X \in \text{L}(\mathcal{X})$，由此可得 $T(X) = \text{Tr}_{\mathcal{Z}}(AXB^*)$ 是 $T$ 的 Stinespring 表示，其中 $\mathcal{Z} = \mathbb{C}^{\Sigma \times \Sigma}$，

$$A = \sum_{a,b \in \Sigma} E_{a,b} \otimes e_{(a,b)}, \quad \text{且 } B = \sum_{a,b \in \Sigma} E_{b,a} \otimes e_{(a,b)}. \tag{2.161}$$

## 完全退相干信道

设 $\Sigma$ 为一个字母表，令 $\mathcal{X} = \mathbb{C}^{\Sigma}$。映射 $\Delta \in \text{T}(\mathcal{X})$ 定义为：

$$\Delta(X) = \sum_{a \in \Sigma} X(a, a) E_{a, a} \tag{2.162}$$

对于每个 $X \in \text{L}(\mathcal{X})$，都是一个被称为完全退相干信道的示例。该信道的效果是将给定算子 $X \in \text{L}(\mathcal{X})$ 的每个非对角线元素替换为 0，并保持对角线元素不变。

鉴于对角密度算子与经典概率态的关联，如第 2.1.2 节所讨论的，人们可以将信道 $\Delta$ 视为理想的经典信道：它在每个对角密度算子上都作为恒等映射，因此有效地传输经典概率态而不产生错误，而其他所有态都被映射到由它们的对角元素给出的概率态。

$\Delta$ 的自然表示必须满足方程：

$$K(\Delta) \operatorname{vec}(E_{a,b}) = \begin{cases} \operatorname{vec}(E_{a,b}) & \text{如果 } a=b \\ 0 & \text{如果 } a \neq b \end{cases} \tag{2.163}$$

这等价于：

$$K(\Delta)(e_a \otimes e_b) = \begin{cases} e_a \otimes e_b & \text{如果 } a=b \\ 0 & \text{如果 } a \neq b \end{cases} \tag{2.164}$$

对于每个 $a, b \in \Sigma$，有：

$$K(\Delta) = \sum_{a \in \Sigma} E_{a,a} \otimes E_{a,a}. \tag{2.165}$$

与转置映射类似，$\Delta$ 的 Choi 表示恰好与其自然表示重合，由计算 $J(\Delta) = \sum_{a,b \in \Sigma} \Delta(E_{a,b}) \otimes E_{a,b} = \sum_{a \in \Sigma} E_{a,a} \otimes E_{a,a}$ 揭示。从这个表达式和推论 2.27 可以明显看出 $\Delta$ 确实是一个信道。

一个 $\Delta$ 的 Kraus 表示的例子是：

$$\Delta(X) = \sum_{a \in \Sigma} E_{a,a} X E_{a,a}^* \tag{2.167}$$

一个 $\Delta$ 的 Stinespring 表示的例子是：

$$\Delta(X) = \text{Tr}_{\mathcal{Z}} (A X A^*) \tag{2.168}$$

对于 $\mathcal{Z} = \mathbb{C}^\Sigma$ 和

$$A = \sum_{a \in \Sigma} (e_a \otimes e_a) e_a^*. \tag{2.169}$$

## 关于经典寄存器的离题

寄存器的经典概率态可以与对角线密度算子相关联，如 2.1.2 节中所讨论的。术语“经典寄存器”在那个讨论中提到，但没有完全解释，因为在那个时候还没有引入信道。现在引入了信道（特别是完全退相干信道），因此更准确地阐述这个概念是合适的。

从数学角度来看，经典寄存器并没有以与普通（量子）寄存器不同的方式进行定义。相反，术语“经典寄存器”将用于指代任何寄存器，在考虑的过程的性质下，在其存在期间的任何时刻受到完全退相干信道 $\Delta$ 的作用。

经典寄存器的每个状态必然是一个对角密度算符，对应于一个概率性状态，因为这些是在信道 $\Delta$ 的作用下不变的密度算符。此外，经典寄存器与一个或多个其他寄存器之间可能存在的相关性是有限的。例如，对于一个经典寄存器 X 和一个任意的寄存器 Y，与术语“经典寄存器”应用于 X 一致的复合寄存器 (X, Y) 的唯一状态是那些采取以下形式的状态：

$$\sum_{a \in \Sigma} p(a) E_{a,a} \otimes \rho_a, \tag{2.170}$$

其中 $\Sigma$ 为 X 的经典态集合，$\{\rho_a : a \in \Sigma\} \subset \text{D}(\mathcal{Y})$ 是 Y 的任意状态的集合，且 $p \in \mathcal{P}(\Sigma)$ 是一个概率向量。

这种形式的状态通常被称为经典-量子态（classical-quantum states）。在某些情况下，定义 $\eta : \Sigma \to \text{Pos}(\mathcal{Y})$ 为 $\eta(a) = p(a) \rho_a$ 对于每个 $a \in \Sigma$ 是自然且方便的。

### 2.2.4 极端信道

对于任意复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，量子信道集合 $\text{C}(\mathcal{X}, \mathcal{Y})$ 是紧致且凸的（根据命题 2.28）。该集合的极点（extreme points）特征由下面的定理 2.31 给出。以下引理将在该定理的证明中使用。

**引理 2.30.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$A \in \text{L}(\mathcal{Y}, \mathcal{X})$ 为一个算子。则有：

$$\{P \in \text{Pos}(\mathcal{X}) : \text{im}(P) \subseteq \text{im}(A)\} = \{A Q A^* : Q \in \text{Pos}(\mathcal{Y})\}. \tag{2.171}$$

**证明.** 对于每个 $Q \in \text{Pos}(\mathcal{Y})$，$AQA^*$ 是半正定的且满足 $\text{im}(AQA^*) \subseteq \text{im}(A)$。因此，右侧的集合包含在左侧的集合中。对于逆向包含，如果 $P \in \text{Pos}(\mathcal{X})$ 满足 $\text{im}(P) \subseteq \text{im}(A)$，则通过设置 $Q = A^+ P (A^+)^*$（其中 $A^+$ 表示 $A$ 的 Moore-Penrose 伪逆），得到 $AQA^* = (AA^+)P(AA^+)^* = \Pi_{\text{im}(A)} P \Pi_{\text{im}(A)} = P$，这完成了证明。 $\square$

**定理 2.31 (Choi).** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道，设 $\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Y})$ 为一个线性无关的算子集合，满足：

$$\Phi(X) = \sum_{a \in \Sigma} A_a X A_a^* \tag{2.174}$$

对于所有的 $X \in \text{L}(\mathcal{X})$。$\Phi$ 是 $\text{C}(\mathcal{X}, \mathcal{Y})$ 的极端点，当且仅当集合

$$\{A_b^* A_a : (a, b) \in \Sigma \times \Sigma\} \subset \text{L}(\mathcal{X}) \tag{2.175}$$

是线性无关的。

**证明.** 设 $\mathcal{Z} = \mathbb{C}^\Sigma$，定义算子 $M \in \text{L}(\mathcal{Z}, \mathcal{Y} \otimes \mathcal{X})$ 为：

$$M = \sum_{a \in \Sigma} \text{vec}(A_a) e_a^*, \tag{2.176}$$

观察到：

$$MM^* = \sum_{a \in \Sigma} \text{vec}(A_a) \text{vec}(A_a)^* = J(\Phi). \tag{2.177}$$

由于 $\{A_a : a \in \Sigma\}$ 是一组线性无关的算子，必须满足 $\text{ker}(M) = \{0\}$。

首先假设 $\Phi$ 不是 $\text{C}(\mathcal{X}, \mathcal{Y})$ 的极端点。由此可知存在信道 $\Psi_0, \Psi_1 \in \text{C}(\mathcal{X}, \mathcal{Y})$，使得 $\Psi_0 \neq \Psi_1$，以及一个标量 $\lambda \in (0, 1)$，使得：

$$\Phi = \lambda \Psi_0 + (1 - \lambda) \Psi_1. \tag{2.178}$$

令 $P = J(\Phi), Q_0 = J(\Psi_0)$，以及 $Q_1 = J(\Psi_1)$，这样：

$$P = \lambda Q_0 + (1 - \lambda) Q_1. \tag{2.179}$$

由于 $\Phi, \Psi_0, \text{和} \Psi_1$ 是信道，算符 $P, Q_0, Q_1 \in \text{Pos}(\mathcal{Y} \otimes \mathcal{X})$ 是半正定的，并且满足：

$$\text{Tr}_{\mathcal{Y}}(P) = \text{Tr}_{\mathcal{Y}}(Q_0) = \text{Tr}_{\mathcal{Y}}(Q_1) = \mathbb{1}_{\mathcal{X}}, \tag{2.180}$$

根据推论 2.27。因为 $\lambda$ 是正的，算符 $Q_0$ 和 $Q_1$ 是半正定的，方程 (2.179) 暗示着：

$$\text{im}(Q_0) \subseteq \text{im}(P) = \text{im}(M). \tag{2.181}$$

根据引理 2.30，存在一个正半定算子 $R_0 \in \text{Pos}(\mathcal{Z})$ 使得 $Q_0 = M R_0 M^*$。通过类似的推理，存在一个正半定算子 $R_1 \in \text{Pos}(\mathcal{Z})$ 使得 $Q_1 = M R_1 M^*$。令 $H = R_0 - R_1$，则有：

$$0 = \text{Tr}_{\mathcal{Y}}(Q_0) - \text{Tr}_{\mathcal{Y}}(Q_1) = \text{Tr}_{\mathcal{Y}}\left(MHM^*\right) = \sum_{a,b \in \Sigma} H(a,b) \left(A_b^* A_a\right)^\top, \tag{2.182}$$

因此：

$$\sum_{a,b \in \Sigma} H(a,b) A_b^* A_a = 0. \tag{2.183}$$

因为 $\Psi_0 \neq \Psi_1$，所以 $Q_0 \neq Q_1$，因此 $R_0 \neq R_1$，从而 $H \neq 0$。因此已经证明 $\{A_b^* A_a : (a, b) \in \Sigma \times \Sigma\}$ 是一组线性相关的算子。

现在假设集合 (2.175) 是线性相关的：

$$\sum_{a,b \in \Sigma} Z(a,b) A_b^* A_a = 0 \tag{2.184}$$

对于某个非零算子 $Z \in \mathrm{L}(\mathcal{Z})$，有

$$\sum_{a,b \in \Sigma} H(a,b) A_b^* A_a = 0 \tag{2.185}$$

考虑这两个厄米算子

$$H_1 = \frac{Z + Z^*}{2} \quad \text{和} \quad H_2 = \frac{Z - Z^*}{2i} \tag{2.186}$$

这两个算子中至少有一个非零，这意味着对于某个非零厄米算子 $H$，必须满足 (2.185)。选择一个固定的 $H$，并定义 $K = H / \|H\|$。

设 $\Psi_0, \Psi_1 \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为由以下方程定义的映射：

$$J(\Psi_0) = M(\mathbb{1} + K) M^* \quad \text{和} \quad J(\Psi_1) = M(\mathbb{1} - K) M^* \tag{2.187}$$

由于 $K$ 是厄米算子且满足 $\|K\| \le 1$，所以算子 $\mathbb{1} + K$ 和 $\mathbb{1} - K$ 都是半正定的。因此算符 $M(\mathbb{1} + K) M^*$ 和 $M(\mathbb{1} - K) M^*$ 也是半正定的，这意味着根据定理 2.22，$\Psi_0$ 和 $\Psi_1$ 是完全正定的。有

$$\begin{aligned} \mathrm{Tr}_{\mathcal{Y}}(MHM^*) &= \sum_{a,b \in \Sigma} H(a,b) (A_b^* A_a)^{\mathsf{T}} \\ &= \left( \sum_{a,b \in \Sigma} H(a,b) A_b^* A_a \right)^{\mathsf{T}} = 0 \end{aligned} \tag{2.188}$$

因此，以下两个方程成立：

$$\begin{aligned} \mathrm{Tr}_{\mathcal{Y}}(J(\Psi_0)) &= \mathrm{Tr}_{\mathcal{Y}}(MM^*) + \mathrm{Tr}_{\mathcal{Y}}(MHM^*) = \mathrm{Tr}_{\mathcal{Y}}(J(\Phi)) = \mathbb{1}_{\mathcal{X}}, \\ \mathrm{Tr}_{\mathcal{Y}}(J(\Psi_1)) &= \mathrm{Tr}_{\mathcal{Y}}(MM^*) - \mathrm{Tr}_{\mathcal{Y}}(MHM^*) = \mathrm{Tr}_{\mathcal{Y}}(J(\Phi)) = \mathbb{1}_{\mathcal{X}}. \end{aligned} \tag{2.189}$$

因此，根据定理 2.26，$\Psi_0$ 和 $\Psi_1$ 是保持迹的，并且是通道。

最后，考虑到 $H \neq 0$ 和 $\ker(M) = \{0\}$，有 $J(\Psi_0) \neq J(\Psi_1)$，因此 $\Psi_0 \neq \Psi_1$。由于

$$\frac{1}{2} J(\Psi_0) + \frac{1}{2} J(\Psi_1) = MM^* = J(\Phi) \tag{2.190}$$

从而有

$$\Phi = \frac{1}{2} \Psi_0 + \frac{1}{2} \Psi_1 \tag{2.191}$$

这证明了 $\Phi$ 不是 $\mathrm{C}(\mathcal{X}, \mathcal{Y})$ 的极点。 $\square$

## 例子 2.32
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，假设 $\dim(\mathcal{X}) \le \dim(\mathcal{Y})$，设 $A \in \mathrm{U}(\mathcal{X}, \mathcal{Y})$ 是一个等距映射，设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 是由该等距映射定义的信道：

$$\Phi(X) = AXA^* \tag{2.192}$$

对于所有的 $X \in \mathrm{L}(\mathcal{X})$。集合 $\{A^* A\}$ 包含一个非零算子，并且是线性无关的。根据定理 2.31，$\Phi$ 是集合 $\mathrm{C}(\mathcal{X}, \mathcal{Y})$ 的极点。

## 例子 2.33
让 $\Sigma = \{0, 1\}$ 表示二进制字母表，让 $\mathcal{X} = \mathbb{C}^\Sigma$ 和 $\mathcal{Y} = \mathbb{C}^{\Sigma \times \Sigma}$。还定义算子 $A_0, A_1 \in \mathrm{L}(\mathcal{X}, \mathcal{Y})$ 为：

$$\begin{aligned} A_0 &= \frac{1}{\sqrt{6}} (2E_{00,0} + E_{01,1} + E_{10,1}) \\ A_1 &= \frac{1}{\sqrt{6}} (2E_{11,1} + E_{01,0} + E_{10,0}) \end{aligned} \tag{2.193}$$

（其中形式为 $(a,b) \in \Sigma \times \Sigma$ 的元素为了清晰起见写作 $ab$。）用矩阵表示（相对于 $\Sigma$ 和 $\Sigma \times \Sigma$ 的自然顺序），这些算子如下所示：

$$A_0 = \frac{1}{\sqrt{6}} \begin{pmatrix} 2 & 0 \\ 0 & 1 \\ 0 & 1 \\ 0 & 0 \end{pmatrix} \quad \text{和} \quad A_1 = \frac{1}{\sqrt{6}} \begin{pmatrix} 0 & 0 \\ 1 & 0 \\ 1 & 0 \\ 0 & 2 \end{pmatrix} \tag{2.194}$$

现在，定义一个通道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为：

$$\Phi(X) = A_0 X A_0^* + A_1 X A_1^* \tag{2.195}$$

对于每个 $X \in \mathrm{L}(\mathcal{X})$。其满足：

$$\begin{aligned} A_0^* A_0 &= \frac{1}{3} \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}, & A_0^* A_1 &= \frac{1}{3} \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}, \\ A_1^* A_0 &= \frac{1}{3} \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, & A_1^* A_1 &= \frac{1}{3} \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}. \end{aligned} \tag{2.196}$$

集合 $\{A_0^* A_0, A_0^* A_1, A_1^* A_0, A_1^* A_1\}$ 是线性无关的，因此定理 2.31 暗示 $\Phi$ 是 $\mathrm{C}(\mathcal{X}, \mathcal{Y})$ 的一个极点。

## 2.3 测量

测量提供了从量子态中提取经典信息的机制。本节定义了测量，以及与测量相关的各种概念，并提供了基本的数学发展。

### 2.3.1 测量的两个等价定义

当一个假设的观察者测量一个寄存器时，观察者并看不到该寄存器的量子态描述作为一个密度算子，而是得到一个经典测量结果。一般来说，这个结果是根据某个概率分布随机抽样的，这个概率分布由测量和测量之前寄存器的量子态决定。通过测量，可以将密度算子描述的量子态赋予一种含义，至少在密度算子决定每个可能测量的不同经典结果发生的概率时如此。

测量可以用两种不同但等价的数学方式来定义。这一节将描述这两种方式，并解释它们的等价性。

#### 由测量算子定义的测量

以下定义代表了本书中将要描述的测量的第一种形式。本书中使用术语“测量”的精确数学含义与此定义相符。

**定义 2.34.** 测量是一个形式如下的函数：

$$\mu : \Sigma \to \mathrm{Pos}(\mathcal{X}) \tag{2.197}$$

对于某个字母表 $\Sigma$ 和复欧几里得空间 $\mathcal{X}$ 的选择，满足约束条件：

$$\sum_{a \in \Sigma} \mu(a) = \mathbb{1}_{\mathcal{X}} \tag{2.198}$$

集合 $\Sigma$ 是这个测量的测量结果的集合，每个操作符 $\mu(a)$ 是与相应的结果 $a \in \Sigma$ 相关联的测量算符。

当对给定的寄存器 X 进行测量 $\mu$ 时，必须假设 $\mu$ 采用形式 (2.197)，对于任意选择的字母表 $\Sigma$ 和与 $\mathcal{X}$ 相关联的复欧几里得空间 $\mathcal{X}$。当进行这样的测量时，假设在测量之前的 X 的状态是 $\rho \in \mathrm{D}(\mathcal{X})$，会发生两件事情：

- 1. 从 $\Sigma$ 中随机选择一个元素。描述这个随机选择的概率分布由概率向量 $p \in \mathcal{P}(\Sigma)$ 表示，定义为：
  $$p(a) = \langle \mu(a), \rho \rangle \tag{2.199}$$
  对于每个 $a \in \Sigma$。
- 2. 寄存器 X 不再存在，也就是说它不再有一个定义的状态，并且不能在进一步的计算中考虑。

从第一项可以看出，给定测量结果的概率与被测量的状态呈线性关系。从 (2.199) 定义的概率向量 $p \in \mathcal{P}(\Sigma)$ 可以看出，它确实是一个概率向量：由于 $\rho$ 和 $\mu(a)$ 都是正半定的，它们的内积 $p(a) = \langle \mu(a), \rho \rangle$ 是非负的，并且将这些值相加得到：

$$\sum_{a \in \Sigma} p(a) = \sum_{a \in \Sigma} \langle \mu(a), \rho \rangle = \langle \mathbb{1}_{\mathcal{X}}, \rho \rangle = \mathrm{Tr}(\rho) = 1 \tag{2.200}$$

在量子信息理论中，假设寄存器在被测量后停止存在并不是普遍适用的，另一种定义中，测量后寄存器的状态是被指定的，并不需要满足这个要求。本书中称之为非破坏性测量的这种替代类型的测量，在第 2.3.2 节中有更详细的讨论。非破坏性测量可以被描述为普通（破坏性）测量和通道的组合，并且由于这个原因不需要将其视为理论中的基本对象。

有时候，通过描述其测量算子作为其测量结果集合的索引集合来指定一个测量是很方便的。特别是，当提到一个测量作为一个集合时：

$$\{P_a : a \in \Sigma\} \subset \mathrm{Pos}(\mathcal{X}) \tag{2.201}$$

应理解为测量由 $\mu : \Sigma \to \mathrm{Pos}(\mathcal{X})$ 给出，其中对于每个 $a \in \Sigma, \mu(a) = P_a$。

#### 测量作为通道

测量的第二个表述与第一个等价，本质上将测量描述为通道，其输出存储在经典寄存器中。以下对量子到经典通道的定义使这个概念更加明确。

**定义 2.35.** 设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。它被称为量子到经典通道，当且仅当对于相对于空间 $\mathcal{Y}$ 定义的完全退相干通道 $\Delta \in \mathrm{C}(\mathcal{Y})$，有：

$$\Phi = \Delta \Phi \tag{2.202}$$

一个通道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 是量子到经典通道的等价条件是对于每个密度算符 $\rho$，$\Phi(\rho)$ 是对角密度算符。以下简单命题证明了这一点。

**命题 2.36.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道。若对于每个 $\rho \in \mathrm{D}(\mathcal{X})$，$\Phi(\rho)$ 是对角的，则 $\Phi$ 是一个从量子到经典的通道。

证明：如果 $\Phi$ 是一个从量子到经典的通道，那么
$$\Phi(\rho) = \Delta(\Phi(\rho)) \tag{2.203}$$
因此，对于每个密度算符 $\rho \in \mathrm{D}(\mathcal{X})$，$\Phi(\rho)$ 是对角的。
反之，如果 $\Phi(\rho)$ 是对角的，那么 $\Phi(\rho) = \Delta(\Phi(\rho))$，因此
$$(\Phi - \Delta \Phi)(\rho) = 0 \tag{2.204}$$
对于每个 $\rho \in \mathrm{D}(\mathcal{X})$。由于密度算符 $\mathrm{D}(\mathcal{X})$ 张成了 $\mathrm{L}(\mathcal{X})$，因此 $\Phi = \Delta \Phi$，从而 $\Phi$ 是一个从量子到经典的通道。 $\square$

通过以下定理揭示了测量和量子到经典通道之间的等价性。本质上，形式为 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 的量子到经典通道恰好表示那些可以通过对寄存器 X 进行某种测量 $\mu : \Sigma \to \mathrm{Pos}(\mathcal{X})$，然后将测量结果存储在具有经典状态集 $\Sigma$ 的寄存器 Y 中的通道。

**定理 2.37.** 设 $\mathcal{X}$ 是一个复欧几里得空间，设 $\Sigma$ 是一个字母表，令 $\mathcal{Y} = \mathbb{C}^\Sigma$。以下两个互补事实成立：

- 1. 对于每个量子到经典通道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$，存在一个唯一确定的测量 $\mu : \Sigma \to \mathrm{Pos}(\mathcal{X})$，满足以下方程式：
$$\Phi(X) = \sum_{a \in \Sigma} \langle \mu(a), X \rangle E_{a,a} \tag{2.205}$$
对于所有的 $X \in \mathrm{L}(\mathcal{X})$ 成立。
- 2. 对于每个测量 $\mu : \Sigma \to \mathrm{Pos}(\mathcal{X})$，映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 定义如 (2.205)，对于所有的 $X \in \mathrm{L}(\mathcal{X})$，它是一个从量子到经典的通道。

证明：首先假设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 是一个从量子到经典的通道。因此有：
$$\Phi(X) = \Delta(\Phi(X)) = \sum_{a \in \Sigma} \langle E_{a,a}, \Phi(X) \rangle E_{a,a} = \sum_{a \in \Sigma} \langle \Phi^*(E_{a,a}), X \rangle E_{a,a} \tag{2.206}$$

定义一个函数 $\mu : \Sigma \to \mathrm{L}(\mathcal{X})$ 为：
$$\mu(a) = \Phi^*(E_{a,a}) \tag{2.207}$$

对于每个 $a \in \Sigma$。由于 $\Phi$ 是完全正的，所以 $\Phi^*$ 也是完全正的（如备注 2.18 所解释的），因此对于每个 $a \in \Sigma$，$\mu(a) \in \mathrm{Pos}(\mathcal{X})$。此外，由于 $\Phi$ 是保迹的，根据定理 2.26，$\Phi^*$ 是保单位的，因此：
$$\sum_{a \in \Sigma} \mu(a) = \sum_{a \in \Sigma} \Phi^*(E_{a,a}) = \Phi^*(\mathbb{1}_{\mathcal{Y}}) = \mathbb{1}_{\mathcal{X}} \tag{2.208}$$

由此可知，$\mu$ 是一个测量，对于所有 $X \in \mathrm{L}(\mathcal{X})$ 都满足 (2.205)。为了证明满足 (2.205) 的测量 $\mu$ 的唯一性，假设 $\nu : \Sigma \to \mathrm{Pos}(\mathcal{X})$ 是一个任意的测量，满足方程：
$$\Phi(X) = \sum_{a \in \Sigma} \langle \nu(a), X \rangle E_{a,a} \tag{2.209}$$

对于所有 $X \in \mathrm{L}(\mathcal{X})$ 成立。然后有：
$$\sum_{a \in \Sigma} \langle \mu(a) - \nu(a), X \rangle E_{a,a} = 0 \tag{2.210}$$

对于所有 $X \in \mathrm{L}(\mathcal{X})$，这意味着对于每个 $a \in \Sigma$，有 $\nu(a) = \mu(a)$，并且完成了第一个事实的证明。

现在假设 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 是一个测量，让 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 通过 (2.205) 定义。这个映射的 Choi 表示是

$$J(\Phi) = \sum_{a \in \Sigma} E_{a,a} \otimes \overline{\mu(a)}. \eqno (2.211)$$

这是一个正半定算子，并且成立

$$\text{Tr}_\mathcal{Y}(J(\Phi)) = \sum_{a \in \Sigma} \overline{\mu(a)} = \overline{\mathbb{1}_\mathcal{X}} = \mathbb{1}_\mathcal{X}. \eqno (2.212)$$

根据推论 2.27，成立 $\Phi$ 是一个信道。通过检验很明显，对于每个 $\rho \in \text{D}(\mathcal{X})$，$\Phi(\rho)$ 是对角的，因此根据命题 2.36，$\Phi$ 是一个量子到经典的信道，这完成了第二个陈述的证明。$\square$

正如以下命题所证明的那样，形式为 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 的量子到经典通道的集合既是紧致的又是凸的。

### 命题 2.38
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间。形式为 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 的量子到经典通道的集合是紧致的和凸的。

**证明**。首先可以观察到，形式为 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 的所有量子到经典通道由以下表示：

$$\{\Delta \Psi : \Psi \in \text{C}(\mathcal{X}, \mathcal{Y})\}, \eqno (2.213)$$

其中 $\Delta \in \text{C}(\mathcal{Y})$ 是相对于空间 $\mathcal{Y}$ 定义的完全退相干通道。事实上，对于每个通道 $\Psi \in \text{C}(\mathcal{X}, \mathcal{Y})$，根据通道 $\Delta$ 是幂等的事实（即 $\Delta\Delta = \Delta$），有 $\Delta\Psi$ 是一个量子到经典通道。另一方面，每个量子到经典通道 $\Phi$ 都满足 $\Phi = \Delta\Phi$ 的定义，因此通过取 $\Psi = \Phi$，可以在集合 (2.213) 中表示它。

根据命题 2.28，集合 $\text{C}(\mathcal{X}, \mathcal{Y})$ 是紧致且凸的。由于映射 $\Psi \to \Delta\Psi$ 在 $\text{C}(\mathcal{X}, \mathcal{Y})$ 上是线性的（因此连续，因为 $\text{T}(\mathcal{X}, \mathcal{Y})$ 的维度是有限的），它必须将 $\text{C}(\mathcal{X}, \mathcal{Y})$ 映射到一个紧致且凸的集合。该映射下 $\text{C}(\mathcal{X}, \mathcal{Y})$ 的图像正是集合 (2.213)，它与量子到经典信道的形式 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 的集合完全一致，因此证明完成。$\square$

### 2.3.2 测量的基本概念

接下来的小节介绍与测量相关的各种概念和事实。

#### 乘积测量

假设 $X = (Y_1, \dots, Y_n)$ 是一个复合寄存器。然后可以考虑一组测量：

$$\begin{aligned} \mu_1 & : \Sigma_1 \to \text{Pos}(\mathcal{Y}_1) \\ \vdots & \\ \mu_n & : \Sigma_n \to \text{Pos}(\mathcal{Y}_n) \end{aligned} \eqno (2.214)$$

在寄存器 $Y_1, \dots, Y_n$ 上独立执行这样的过程可以看作是一次测量 $\mu : \Sigma_1 \times \dots \times \Sigma_n \to \text{Pos}(\mathcal{X})$，在 $X$ 上定义为：

$$\mu(a_1, \dots, a_n) = \mu_1(a_1) \otimes \dots \otimes \mu_n(a_n) \eqno (2.216)$$

对于每个元组 $(a_1, \dots, a_n) \in \Sigma_1 \times \dots \times \Sigma_n$，这种测量 $\mu$ 被称为在 $X$ 上的乘积测量。可以验证，当对一个乘积态进行乘积测量时，由各个测量得到的测量结果是独立分布的。

#### 部分测量

假设 $X = (Y_1, \dots, Y_n)$ 是一个复合寄存器，并进行一次测量 $\mu : \Sigma \to \text{Pos}(\mathcal{Y}_k)$ 仅对寄存器 $Y_k$ 进行测量，对于一个单一的选择 $k \in \{1, \dots, n\}$。这样的测量不仅必须产生一个测量结果 $a \in \Sigma$，还必须确定寄存器的结果状态 $(Y_1, \dots, Y_{k-1}, Y_{k+1}, \dots, Y_n)$ 在获得的测量结果的条件下。

对于给定的状态 $\rho \in \text{D}(\mathcal{X})$ 的寄存器 $X$，可以通过考虑与测量 $\mu$ 对应的量子到经典信道来计算每个测量结果出现的概率，以及相应的测量后的寄存器状态。让这个量子到信道的映射记为 $\Phi \in \text{C}(\mathcal{Y}_k, \mathcal{Z})$，其中 $\mathcal{Z} = \mathbb{C}^{\Sigma}$，这样对于每个 $Y \in \text{L}(\mathcal{Y}_k)$：

$$\Phi(Y) = \sum_{a \in \Sigma} \langle \mu(a), Y \rangle E_{a,a} \eqno (2.219)$$

考虑复合寄存器的状态 $(Z, Y_1, \dots, Y_{k-1}, Y_{k+1}, \dots, Y_n)$ 通过应用通道 $\Phi$ 到 $Y_k$，然后应用一个执行寄存器排列的通道获得：

$$(Y_1, \dots, Y_{k-1}, Z, Y_{k+1}, \dots, Y_n) \to (Z, Y_1, \dots, Y_{k-1}, Y_{k+1}, \dots, Y_n) \eqno (2.221)$$

而不改变这些单独寄存器的内容。所得到的寄存器状态可以明确地写为：

$$\sum_{a \in \Sigma} E_{a,a} \otimes \text{Tr}_{\mathcal{Y}_k} \left( (\mathbb{1}_{\mathcal{Y}_1} \otimes \dots \otimes \mathbb{1}_{\mathcal{Y}_{k-1}} \otimes \mu(a) \otimes \mathbb{1}_{\mathcal{Y}_{k+1}} \otimes \dots \otimes \mathbb{1}_{\mathcal{Y}_n}) \rho \right) \eqno (2.222)$$

该状态是一个经典-量子态，并且与集合 $\eta : \Sigma \to \text{Pos}(\mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_{k-1} \otimes \mathcal{Y}_{k+1} \otimes \dots \otimes \mathcal{Y}_n)$ 自然相关联，定义为：

$$\eta(a) = \text{Tr}_{\mathcal{Y}_k} \left( (\mathbb{1}_{\mathcal{Y}_1} \otimes \dots \otimes \mathbb{1}_{\mathcal{Y}_{k-1}} \otimes \mu(a) \otimes \mathbb{1}_{\mathcal{Y}_{k+1}} \otimes \dots \otimes \mathbb{1}_{\mathcal{Y}_n}) \rho \right) \eqno (2.224)$$

对于每个测量结果 $a \in \Sigma$。该集合描述了测量 $\mu$ 的测量结果的分布，以及剩余寄存器的结果状态。等价地，每个测量结果 $a \in \Sigma$ 以概率 $p(a) = \text{Tr}(\eta(a)) = \langle \mu(a), \rho[\mathcal{Y}_k] \rangle$ 出现，并且在每个结果 $a \in \Sigma$ 出现的非零概率条件下，$(Y_1, \dots, Y_{k-1}, Y_{k+1}, \dots, Y_n)$ 的结果状态变为：

$$\text{Tr}_k \left( \frac{(\mathbb{1}_{\mathcal{Y}_1} \otimes \dots \otimes \mathbb{1}_{\mathcal{Y}_{k-1}} \otimes \mu(a) \otimes \mathbb{1}_{\mathcal{Y}_{k+1}} \otimes \dots \otimes \mathbb{1}_{\mathcal{Y}_n}) \rho}{\langle \mu(a), \rho[\mathcal{Y}_k] \rangle} \right) \eqno (2.226)$$

**例子 2.39**。让 $\Sigma$ 是一个字母表，让 $Y$ 和 $Z$ 是其经典状态集给出的寄存器，所以 $\mathcal{Y} = \mathbb{C}^{\Sigma}$ 和 $\mathcal{Z} = \mathbb{C}^{\Sigma}$。定义一个状态 $\tau \in \text{D}(\mathcal{Y} \otimes \mathcal{Z})$ 为：

$$\tau = \frac{1}{|\Sigma|} \sum_{b,c \in \Sigma} E_{b,c} \otimes E_{b,c}, \eqno (2.227)$$

并考虑一个任意的测量 $\mu : \Gamma \to \text{Pos}(\mathcal{Y})$ 在 $\mathcal{Y}$ 上。如果在状态 $\tau$ 下对 $Y$ 进行这个测量，则每个结果 $a \in \Gamma$ 出现的概率为：

$$p(a) = \langle \mu(a), \tau[Y] \rangle = \frac{\text{Tr}(\mu(a))}{|\Sigma|}. \eqno (2.228)$$

在测量结果 $a$ 出现的条件下，$Z$ 的状态变为：

$$\frac{1}{p(a)} \text{Tr}_{\mathcal{Y}} ((\mu(a) \otimes \mathbb{1}_{\mathcal{Z}}) \tau) = \frac{|\Sigma|}{\text{Tr}(\mu(a))} \frac{1}{|\Sigma|} \sum_{b,c \in \Sigma} \langle \mu(a), E_{b,c} \rangle E_{b,c} = \frac{\overline{\mu(a)}}{\text{Tr}(\mu(a))}. \eqno (2.229)$$

### 投影测量和奈马克定理

测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 被称为投影测量，当且仅当它的每个测量算子都是投影算子：$\mu(a) \in \text{Proj}(\mathcal{X})$ 对于每个 $a \in \Sigma$。

以下简单命题证明了投影测量的测量算子必须两两正交，因此必须投影到正交子空间上。对于给定的投影测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$，因此 $a \in \Sigma$ 的非零值不能超过维度 $\text{dim}(\mathcal{X})$ 个。

**命题 2.40**。设 $\mathcal{X}$ 为一个复欧几里得空间，$\Sigma$ 为一个字母表，$\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 为一个投影测量。集合 $\{\mu(a) : a \in \Sigma\}$ 是一个正交集。

**证明**。由于 $\mu$ 是一个测量，它满足 $\sum_{a \in \Sigma} \mu(a) = \mathbb{1}_{\mathcal{X}}$，因此这个和必须等于自身的平方：

$$\sum_{a,b \in \Sigma} \mu(a)\mu(b) = \left(\sum_{a \in \Sigma} \mu(a)\right)^2 = \sum_{a \in \Sigma} \mu(a). \eqno (2.231)$$

因为每个算子 $\mu(a)$ 是一个投影算子，所以有

$$\sum_{a,b \in \Sigma} \mu(a)\mu(b) = \sum_{a \in \Sigma} \mu(a) + \sum_{a \neq b} \mu(a)\mu(b), \eqno (2.232)$$

因此 $\sum_{a \neq b} \mu(a)\mu(b) = 0$。对这个方程的两边取迹得到 $\sum_{a \neq b} \langle \mu(a), \mu(b) \rangle = 0$。任意两个半正定算子的内积是非负的，因此对于所有的 $a, b \in \Sigma$ 且 $a \neq b$，有 $\langle \mu(a), \mu(b) \rangle = 0$，这完成了证明。$\square$

对于任意正交基 $\{x_a : a \in \Sigma\}$ 在复欧几里得空间 $\mathcal{X} = \mathbb{C}^\Sigma$ 中，测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 定义为 $\mu(a) = x_a x_a^*$ 对于每个 $a \in \Sigma$ 都是一个投影测量的例子。这样的测量，更具体地说，被称为完全投影测量。这是常被称为基于 $\{x_a : a \in \Sigma\}$ 的测量。

**例子 2.41**。让 $\Sigma$ 是一个字母表，令 $\mathcal{X} = \mathbb{C}^\Sigma$。基于标准基的测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 定义为 $\mu(a) = E_{a,a}$ 对于每个 $a \in \Sigma$。对于给定的状态 $\rho \in \text{D}(\mathcal{X})$，如果按照 $\mu$ 测量，与每个测量结果 $a \in \Sigma$ 相关的概率等于相应的对角线元素 $\rho(a, a)$。我们还可以观察到，与这个测量相关的量子到经典信道是完全退相干信道 $\Delta \in \text{C}(\mathcal{X})$。

下面的定理，即奈马克定理，建立了任意测量和投影测量之间的联系。它暗示着任何测量都可以看作是一个包含原始寄存器作为子寄存器的投影测量。

### 定理 2.42（奈马克定理）
设 $\mathcal{X}$ 为复欧几里得空间，$\Sigma$ 为字母表，$\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 为一个测量，$Y = \mathbb{C}^{\Sigma}$。存在一个等距映射 $A \in \text{U}(\mathcal{X}, \mathcal{X} \otimes Y)$ 使得

$$\mu(a) = A^* (\mathbb{1}_{\mathcal{X}} \otimes E_{a,a}) A \tag{2.237}$$

对于每个 $a \in \Sigma$。

**证明**。定义一个算子 $A \in \text{L}(\mathcal{X}, \mathcal{X} \otimes Y)$ 为 $A = \sum_{a \in \Sigma} \sqrt{\mu(a)} \otimes e_a$。有以下关系：

$$A^* A = \sum_{a \in \Sigma} \mu(a) = \mathbb{1}_{\mathcal{X}}, \tag{2.239}$$

因此 $A$ 是一个等距映射。对于每个方程式 (2.237) 都成立，所以证明完成。$\square$

### 推论 2.43
设 $\mathcal{X}$ 为一个复欧几里得空间，设 $\Sigma$ 为一个字母表，设 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 为一个测量。同时设 $Y = \mathbb{C}^{\Sigma}$，设 $u \in Y$ 为一个单位向量。存在一个投影测量 $\nu : \Sigma \to \text{Pos}(\mathcal{X} \otimes Y)$ 使得

$$\langle \nu(a), X \otimes uu^* \rangle = \langle \mu(a), X \rangle \tag{2.240}$$

对于每个 $X \in \text{L}(\mathcal{X})$ 成立。

**证明**。设 $A \in \text{U}(\mathcal{X}, \mathcal{X} \otimes Y)$ 是由定理 2.42 暗示存在的等距映射。选择 $U \in \text{U}(\mathcal{X} \otimes Y)$ 为任意满足 $U(\mathbb{1}_{\mathcal{X}} \otimes u) = A$ 的酉算子，并定义 $\nu : \Sigma \to \text{Pos}(\mathcal{X} \otimes Y)$ 为：

$$\nu(a) = U^* (\mathbb{1}_{\mathcal{X}} \otimes E_{a,a}) U \tag{2.242}$$

对于每个 $a \in \Sigma$。则 $\nu$ 是一个投影测量，而且

$$\begin{aligned} \langle \nu(a), X \otimes uu^* \rangle &= \langle (\mathbb{1}_{\mathcal{X}} \otimes u)^* U^* (\mathbb{1}_{\mathcal{X}} \otimes E_{a,a}) U (\mathbb{1}_{\mathcal{X}} \otimes u), X \rangle \\ &= \langle A^* (\mathbb{1}_{\mathcal{X}} \otimes E_{a,a}) A, X \rangle = \langle \mu(a), X \rangle \end{aligned} \tag{2.243}$$

对于每个 $a \in \Sigma$，如所需。$\square$

### 信息完备测量

寄存器的状态由其生成的测量统计唯一确定。更准确地说，对于给定寄存器上可能进行的每次测量的每个结果相关的概率的知识足以获得该寄存器状态的描述。事实上，可以说更强的是，存在一种测量选择，仅通过它们生成的测量统计唯一确定寄存器的每个可能状态。这种测量被称为信息完备测量，其特征是它们的测量算子跨越了它们所绘制的算子空间。

更明确地说，对于复欧几里得空间 $\mathcal{X}$ 上的一个测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$，如果满足以下条件，则称其为信息完备测量：
$$\text{span} \{\mu(a) : a \in \Sigma\} = \text{L}(\mathcal{X}). \tag{2.244}$$
对于任何这样的测量，对于任何选择的 $\rho \in \text{D}(\mathcal{X})$，它成立由 $\rho$ 唯一确定的概率向量 $p \in \mathcal{P}(\Sigma)$ 由 $p(a) = \langle\mu(a), \rho\rangle$ 确定。这个事实从以下命题中显而易见。

**命题 2.44.** 让 $\mathcal{X}$ 是一个复欧几里得空间，让 $\Sigma$ 是一个字母表，让 $\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X})$ 是一个生成 $\text{L}(\mathcal{X})$ 的算子集合。映射 $\phi : \text{L}(\mathcal{X}) \to \mathbb{C}^{\Sigma}$ 定义为
$$(\phi(X))(a) = \langle A_a, X \rangle, \tag{2.245}$$
对于每个 $X \in \text{L}(\mathcal{X})$ 和一个 $a \in \Sigma$，是一个单射映射。

证明。设 $X, Y \in \text{L}(\mathcal{X})$ 满足 $\phi(X) = \phi(Y)$，因此
$$\langle A_a, X - Y \rangle = 0 \tag{2.246}$$
对于每个 $a \in \Sigma$。由于 $\{A_a : a \in \Sigma\}$ 张成 $\text{L}(\mathcal{X})$，因此
$$\langle Z, X - Y \rangle = 0 \tag{2.247}$$
对于每个 $Z \in \text{L}(\mathcal{X})$，因此 $X - Y = 0$，从而完成了证明。$\square$

以下示例提供了一种构建信息完备测量的方法，对于任何复欧几里得空间的选择。

**例子 2.45.** 让 $\Sigma$ 是一个字母表，让 $\mathcal{X} = \mathbb{C}^{\Sigma}$，并且让
$$\{ \rho_{a,b} : (a,b) \in \Sigma \times \Sigma \} \subset \mathrm{D}(\mathcal{X}) \tag{2.248}$$
是一个包含所有 $\mathrm{L}(\mathcal{X})$ 的密度算子的集合。一个这样的集合在例子 2.6 中被构建。同时定义
$$Q = \sum_{(a,b) \in \Sigma \times \Sigma} \rho_{a,b} \tag{2.249}$$
并且观察到 $Q$ 必定是正定的；如果不是这样的话，那么存在一个非零向量 $u \in \mathcal{X}$ 满足 $\langle \rho_{a,b}, uu^* \rangle = 0$ 对于每一对 $(a,b) \in \Sigma \times \Sigma$，这与命题 2.44 矛盾。可以验证函数 $\mu : \Sigma \times \Sigma \to \mathrm{Pos}(\mathcal{X})$，定义为
$$\mu(a,b) = Q^{-\frac{1}{2}} \rho_{a,b} Q^{-\frac{1}{2}} \tag{2.250}$$
对于每一个 $(a,b) \in \Sigma \times \Sigma$，都是一个信息完备的测量。

### 非破坏性测量和量子仪器

在某些情况下，考虑一种替代的测量定义是方便的，该定义不要求在测量后寄存器被销毁。相反，被测量的寄存器保留在某个特定状态中，该状态既取决于其初始状态，也取决于所获得的测量结果。

更一般地，可以考虑被测量的寄存器作为测量过程的结果而转化为另一个寄存器。

一个具体的替代定义，经常被其他作者作为测量的定义，通过一个集合来描述这样的过程
$$\{ M_a : a \in \Sigma \} \subset \mathrm{L}(\mathcal{X}), \tag{2.251}$$
其中 $\Sigma$ 是测量结果的字母表，$\mathcal{X}$ 是对应于被测量寄存器的复欧几里得空间，满足约束条件
$$\sum_{a \in \Sigma} M_a^* M_a = \mathbb{1}_{\mathcal{X}} \tag{2.252}$$
被满足。当这种测量形式应用于一个寄存器 X 处于给定状态 $\rho \in \mathrm{D}(\mathcal{X})$ 时，会发生两件事情：

- 1. 随机选择 $\Sigma$ 中的一个元素，每个结果 $a \in \Sigma$ 以概率 $\langle M_a^* M_a, \rho \rangle$ 获得。
- 2. 在测量结果 $a \in \Sigma$ 已经获得的条件下，寄存器 X 的状态变为
$$\frac{M_a \rho M_a^*}{\langle M_a^* M_a, \rho \rangle} \tag{2.253}$$

本书中将这种测量称为非破坏性测量。

测量的一个更一般的概念由一个集合
$$\{\Phi_a : a \in \Sigma\} \subset \text{CP}(\mathcal{X}, \mathcal{Y}), \tag{2.254}$$
其中 $\Sigma$ 是测量结果字母表，$\mathcal{X}$ 是对应于被测量的寄存器的复欧几里得空间，$\mathcal{Y}$ 是任意的复欧几里得空间。在这种情况下，这些映射必须必然地总和为一个信道：
$$\sum_{a \in \Sigma} \Phi_a \in \text{C}(\mathcal{X}, \mathcal{Y}). \tag{2.255}$$

与非破坏性测量类似，当这种形式的测量应用于处于给定状态 $\rho \in \text{D}(\mathcal{X})$ 的寄存器 $\mathcal{X}$ 时，会发生两件事情：

- 1. 随机选择 $\Sigma$ 中的一个元素，每个结果 $a \in \Sigma$ 以概率 $\text{Tr}(\Phi_a(\rho))$ 获得。
- 2. 在测量结果 $a \in \Sigma$ 已经获得的条件下，X 被转化为一个新的寄存器 Y，其状态为
$$\frac{\Phi_a(\rho)}{\text{Tr}(\Phi_a(\rho))}. \tag{2.256}$$

以这种方式获得的广义测量概念被称为仪器。通过定义，形式为 (2.251) 的非破坏性测量可以用形式为 (2.254) 的仪器表示：
$$\Phi_a(X) = M_a X M_a^* \tag{2.257}$$
对于每个 $a \in \Sigma$。

可表达为仪器的过程，包括非破坏性测量，可以用通道的组合和（普通的）测量来描述。具体而言，对于给定的形式为 (2.254) 的仪器，可以引入一个（经典的）寄存器 Z 具有经典状态集 $\Sigma$，并定义一个通道 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Z} \otimes \mathcal{Y})$ 为
$$\Phi(X) = \sum_{a \in \Sigma} E_{a,a} \otimes \Phi_a(X) \tag{2.258}$$
对于每个 $X \in \text{L}(\mathcal{X})$。事实上，$\Phi$ 确实是一个通道，直接来自于对于形式为 (2.254) 的函数所施加的约束，这个函数必须满足以下条件才能被认为是一个仪器：映射集合 $\{\Phi_a : a \in \Sigma\}$ 的完全正定性意味着 $\Phi$ 是完全正定的，而条件 (2.255) 意味着 $\Phi$ 保持迹不变。

现在，如果这样的信道 $\Phi$ 应用于一个寄存器 X，然后寄存器 Z 相对于 $\mathcal{Z}$ 的标准基进行测量，测量结果的分布以及与之对应的 Y 的状态在每个可能的结果上都与上述过程中与仪器 (2.254) 相关的过程完全相同。

### 2.3.3 极端测量和系综

测量和集合可以被看作是凸集的元素，这种看法相当直观。下面给出了这些集合的极点的特征描述。

### 测量的凸组合

对于 $\mathcal{X}$ 是一个复欧几里得空间，$\Sigma$ 是一个字母表，可以以以下方式对形式为 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 的测量进行凸组合。对于一个字母表 $\Gamma$，一个概率向量 $p \in \mathcal{P}(\Gamma)$，以及一组测量 $\{\mu_b : b \in \Gamma\}$，每个测量的形式为 $\mu_b : \Sigma \to \text{Pos}(\mathcal{X})$，定义测量
$$\mu = \sum_{b \in \Gamma} p(b) \mu_b \tag{2.259}$$
通过方程
$$\mu(a) = \sum_{b \in \Gamma} p(b) \mu_b(a) \tag{2.260}$$
对于所有的 $a \in \Sigma$ 成立。等价地，这样的凸组合是根据将所有形式为 $\theta : \Sigma \to \text{Herm}(\mathcal{X})$ 的函数集合视为实数上的向量空间来进行的。

通过将每个测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 与其相应的量子到经典信道进行等同，可以得到这个概念的另一个等价描述：
$$\Phi_\mu(X) = \sum_{a \in \Sigma} \langle \mu(a), X \rangle E_{a, a} \tag{2.261}$$
测量的凸组合对应于它们关联的信道的普通凸组合。

由凸组合 (2.259) 描述的测量可以被视为根据概率向量 $p$ 选择 $b \in \Gamma$，并对所选择的符号 $b \in \Gamma$ 执行测量 $\mu_b$ 的过程。测量 $\mu_b$ 的结果被视为新测量的输出，而符号 $b \in \Gamma$ 被丢弃。

### 极端测量

正如命题 2.38 所证明的那样，所有量子到经典的通道的集合是紧致且凸的。如果一个测量的相应量子到经典通道对应于该集合的一个极端点，那么该测量被称为极端测量。

下面的定义以更具体的方式陈述了这个条件。定理提供了极端测量的一个表征。

**定义 2.46.** 让 $\Sigma$ 是一个字母表，$\mathcal{X}$ 是一个复欧几里得空间。如果对于所有满足 $\mu = \lambda\mu_0 + (1 - \lambda)\mu_1$ 的测量 $\mu_0$ 和 $\mu_1$（其中 $\lambda$ 是一个实数，属于 $(0, 1)$），都有 $\mu_0 = \mu_1$，则测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 是一个极端测量。

**定理 2.47.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\Sigma$ 为一个字母表，且 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 为一个测量。当且仅当对于每个函数 $\theta : \Sigma \to \text{Herm}(\mathcal{X})$ 满足
$$\sum_{a \in \Sigma} \theta(a) = 0 \tag{2.262}$$
且 $\text{im}(\theta(a)) \subseteq \text{im}(\mu(a))$ 对于每个 $a \in \Sigma$，必然有 $\theta$ 恒等于零：$\theta(a) = 0$ 对于每个 $a \in \Sigma$。

证明。该定理将以反证法证明。首先假设 $\mu$ 不是一个极端测量，因此存在不同的测量 $\mu_0, \mu_1 : \Sigma \rightarrow \text{Pos}(\mathcal{X})$ 和一个标量值 $\lambda \in (0, 1)$ 使得
$$\mu = \lambda \mu_0 + (1 - \lambda) \mu_1. \tag{2.263}$$
由此可得，存在不同的测量 $\nu_0, \nu_1 : \Sigma \rightarrow \text{Pos}(\mathcal{X})$，满足
$$\mu = \frac{\nu_0 + \nu_1}{2}. \tag{2.264}$$
这些测量的一个合适选择是
$$\begin{aligned} \nu_0 &= 2\lambda\mu_0 + (1 - 2\lambda)\mu_1 \text{ 和 } \nu_1 = \mu_1, &\text{如果 } \lambda \le 1/2; \\ \nu_0 &= \mu_0 \text{ 和 } \nu_1 = (2\lambda - 1)\mu_0 + (2 - 2\lambda)\mu_1, &\text{如果 } \lambda \ge 1/2. \end{aligned} \tag{2.265}$$
定义 $\theta : \Sigma \rightarrow \text{Herm}(\mathcal{X})$ 为 $\theta(a) = \nu_0(a) - \nu_1(a)$ 对于每个 $a \in \Sigma$ 成立。
$$\sum_{a \in \Sigma} \theta(a) = \sum_{a \in \Sigma} \nu_0(a) - \sum_{a \in \Sigma} \nu_1(a) = \mathbb{1}_{\mathcal{X}} - \mathbb{1}_{\mathcal{X}} = 0. \tag{2.266}$$
此外，
$$\text{im}(\theta(a)) \subseteq \text{im}(\nu_0(a)) + \text{im}(\nu_1(a)) = \text{im}(\mu(a)) \tag{2.267}$$
对于每个 $a \in \Sigma$，其中等号是由于 $\nu_0(a)$ 和 $\nu_1(a)$ 是半正定的事实以及 $\mu(a) = (\nu_0(a) + \nu_1(a))/2$。最后，鉴于 $\nu_0$ 和 $\nu_1$ 是不同的，$\theta$ 不是恒等于零的情况。

现在假设 $\theta : \Sigma \rightarrow \text{Herm}(\mathcal{X})$ 是一个不恒等于零的函数，并且满足
$$\sum_{a \in \Sigma} \theta(a) = 0 \tag{2.268}$$
对于每个 $a \in \Sigma$，必须存在一个正实数 $\varepsilon_a > 0$，使得
$$\mu(a) + \varepsilon_a \theta(a) \ge 0 \quad \text{and} \quad \mu(a) - \varepsilon_a \theta(a) \ge 0, \tag{2.269}$$
由于 $\mu(a)$ 是半正定的且 $\theta(a)$ 是一个厄米算符，使得 $\text{im}(\theta(a)) \subseteq \text{im}(\mu(a))$。

令 $\varepsilon = \min\{\varepsilon_a : a \in \Sigma\}$ 并定义
$$\mu_0 = \mu - \varepsilon \theta \quad \text{and} \quad \mu_1 = \mu + \varepsilon \theta. \tag{2.270}$$
显然有 $\mu = (\mu_0 + \mu_1) / 2$。由于 $\theta$ 不恒为零且 $\varepsilon$ 为正数，可知 $\mu_0$ 和 $\mu_1$ 是不同的。最后，由于 $\mu_0$ 和 $\mu_1$ 是测量；假设 (2.268) 暗示着
$$\sum_{a \in \Sigma} \mu_0(a) = \sum_{a \in \Sigma} \mu_1(a) = \sum_{a \in \Sigma} \mu(a) = \mathbb{1}_{\mathcal{X}} \tag{2.271}$$
不等式 (2.269) 意味着测量算子 $\mu_0(a)$ 和 $\mu_1(a)$ 对于每个 $a \in \Sigma$ 都是半正定的。因此已经证明 $\mu$ 不是一个极值测量，这完成了证明。$\square$

定理 2.47 有各种含义，包括以下推论。第一个推论观察到极值测量最多可以有 $\operatorname{dim}(\mathcal{X})^2$ 个非零测量算子。

**推论 2.48.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\Sigma$ 为一个字母表，且 $\mu : \Sigma \rightarrow \operatorname{Pos}(\mathcal{X})$ 为一个测量。如果 $\mu$ 是一个极值测量，则
$$| \{a \in \Sigma: \mu(a) \neq 0\} | \leq \operatorname{dim}(\mathcal{X})^2 . \tag{2.272}$$

证明。该推论将以反证法形式证明。令
$$\Gamma = \{a \in \Sigma: \mu(a) \neq 0\}, \tag{2.273}$$
假设 $|\Gamma| > \operatorname{dim}(\mathcal{X})^2$，并考虑测量的算子集合 $\{\mu(a): a \in \Gamma\}$ 作为实向量空间 $\operatorname{Herm}(\mathcal{X})$ 的子集。根据假设 $|\Gamma| > \operatorname{dim}(\mathcal{X})^2$，必须成立的是集合 $\{\mu(a): a \in \Gamma\}$ 是线性相关的，因此存在实数 $\{\alpha_a: a \in \Gamma\}$，其中不全是为零，使得
$$\sum_{a \in \Gamma} \alpha_a \mu(a) = 0 . \tag{2.274}$$
定义一个函数 $\theta: \Sigma \rightarrow \operatorname{Herm}(\mathcal{X})$ 为
$$\theta(a) = \begin{cases} \alpha_a \mu(a) & \text{if } a \in \Gamma \\ 0 & \text{if } a \notin \Gamma \end{cases} \tag{2.275}$$
它成立 $\theta$ 不是恒等于零，并且满足
$$\sum_{a \in \Sigma} \theta(a) = 0 \tag{2.276}$$
根据定理 2.47，测量 $\mu$ 因此不是一个极端的测量，这完成了证明。 $\square$

推论 2.48，连同命题 2.38 和定理 1.10，暗示以下推论。

**推论 2.49.** 让 $\mathcal{X}$ 是一个复欧几里得空间，让 $\Sigma$ 是一个字母表，让 $\mu : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 是一个测量。存在一个字母表 $\Gamma$，一个概率向量 $p \in \mathcal{P}(\Gamma)$，和一组测量 $\{\mu_b : b \in \Gamma\}$，采取以下形式 $\mu_b : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 并满足
$$|\{a \in \Sigma : \mu_b(a) \neq 0\}| \le \operatorname{dim}(\mathcal{X})^2 \qquad (2.277)$$
对于每个 $b \in \Gamma$，使得
$$\mu = \sum_{b \in \Gamma} p(b) \mu_b. \qquad (2.278)$$

对于所有测量算子的测量，其秩都等于一，定理 2.47 给出了一个简单的极值准则，如下推论所示。

**推论 2.50.** 设 $\mathcal{X}$ 为复欧几里得空间，$\Sigma$ 为一个字母表，且 $\{x_a : a \in \Sigma\} \subset \mathcal{X}$ 为一组非零向量，满足
$$\sum_{a \in \Sigma} x_a x_a^* = \mathbb{1}_{\mathcal{X}}. \qquad (2.279)$$
由 $\mu : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 定义的测量 $\mu(a) = x_a x_a^*$ 对于每个 $a \in \Sigma$ 是一个极值测量，当且仅当 $\{x_a x_a^* : a \in \Sigma\} \subset \operatorname{Herm}(\mathcal{X})$ 是一个线性独立集合。

**证明。** 推论来自定理 2.47 以及观察到的事实：即集合 $\{x_a x_a^* : a \in \Sigma\}$ 是线性相关的，当且仅当存在一个函数 $\theta : \Sigma \to \operatorname{Herm}(\mathcal{X})$，不恒为零，满足
$$\sum_{a \in \Sigma} \theta(a) = 0 \qquad (2.280)$$
并且 $\operatorname{im}(\theta(a)) \subseteq \operatorname{im}(\mu(a))$ 对于每个 $a \in \Sigma$ 成立。 $\square$

定理 2.47 的另一个推论是投影测量必然是极端的。

**推论 2.51.** 设 $\mathcal{X}$ 为复欧几里得空间，$\Sigma$ 为字母表，$\mu : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 为一个投影测量。则 $\mu$ 是一个极端的测量。

**证明。** 设 $\theta : \Sigma \to \operatorname{Herm}(\mathcal{X})$ 是一个满足
$$\sum_{a \in \Sigma} \theta(a) = 0 \qquad (2.281)$$
的函数。对于每个 $b \in \Sigma$，因此有
$$\sum_{a \in \Sigma} \mu(b) \theta(a) = 0. \qquad (2.282)$$
根据命题 2.40，投影的集合 $\{\mu(b) : b \in \Sigma\}$ 是一个正交集合，因此
$$\mu(b)\theta(a) = \begin{cases} \theta(a) & \text{如果 } a=b \\ 0 & \text{如果 } a \neq b. \end{cases} \qquad (2.283)$$
根据 (2.282)，对于每个 $b \in \Sigma$，有 $\theta(b) = 0$，因此函数 $\theta$ 是恒等于零的。由于对于上述的每个 $\theta$ 的选择都是如此，根据定理 2.47，$\mu$ 是一个极端测量。 $\square$

## 态的集合的凸组合

态的集合的凸组合可以用与测量的凸组合本质上相同的方式来定义。也就是说，如果 $\mathcal{X}$ 是一个复欧几里得空间，$\Sigma$ 和 $\Gamma$ 是字母表，$p \in \mathcal{P}(\Gamma)$ 是一个概率向量，对于每个 $b \in \Gamma, \eta_b : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 是一个态的集合。

对于每个 $b \in \Gamma$，定义函数 $\eta : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 如下
$$\eta(a) = \sum_{b \in \Gamma} p(b) \eta_b(a) \qquad (2.284)$$
对于每个 $a \in \Sigma$，它也是一个集合。在这种情况下可以写成
$$\eta = \sum_{b \in \Gamma} p(b) \eta_b \qquad (2.285)$$
如果表示集合 $\eta_b$ 的平均态的密度算符 $\rho_b \in \operatorname{D}(\mathcal{X})$ 定义为
$$\rho_b = \sum_{a \in \Sigma} \eta_b(a) \qquad (2.286)$$
对于每个 $b \in \Gamma$，则必须满足整体 $\eta$ 的平均状态为
$$\sum_{a \in \Sigma} \eta(a) = \sum_{b \in \Gamma} p(b) \rho_b. \qquad (2.287)$$

这是谱定理（如推论 1.4 所示）的直接推论，即所有形式为 $\eta : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 的集合的极点具有简单的形式；它们是定义为 $\eta$ 的集合，其中
$$\eta(a) = \begin{cases} u u^* & \text{如果 } a = b \\ 0 & \text{如果 } a \neq b \end{cases} \qquad (2.288)$$
对于某个选择的单位向量 $u \in \mathcal{X}$ 和符号 $b \in \Sigma$。

然而，在某些情况下，只考虑形式为 $\eta : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 的集合的子集是合适的，这些集合具有特定的平均状态 $\rho_{\circ}$。这个集合与相同形式的测量具有基本相同的凸结构。以下命题建立了一个有用的事实。

### 命题 2.52.

设 $\mathcal{X}$ 为一个复欧几里得空间，设 $\Sigma$ 为一个字母表，设 $\eta : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 为一个集合，设
$$\rho = \sum_{a \in \Sigma} \eta(a) \qquad (2.289)$$
为该集合的平均状态。存在一个字母表 $\Gamma$ 和一个集合 $\{\eta_b : b \in \Gamma\}$ 使得 $\eta_b : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 具有以下性质：

- 1. 对于每个 $b \in \Gamma$，$\eta_b$ 的平均状态是 $\rho$：
$$\sum_{a \in \Sigma} \eta_b(a) = \rho. \qquad (2.290)$$
- 2. 对于每个 $b \in \Gamma$，有
$$|\{a \in \Sigma \text{ 使得 } \eta_b(a) \neq 0\}| \leq \operatorname{rank}(\rho)^2. \qquad (2.291)$$
- 3. 集合 $\eta$ 是集合 $\{\eta_b : b \in \Gamma\}$ 的凸组合。等价地，它成立
$$\eta = \sum_{b \in \Gamma} p(b) \eta_b \qquad (2.292)$$
对于某个概率向量 $p \in \mathcal{P}(\Gamma)$ 的选择。

**证明。** 设 $\mathcal{Y}$ 是一个满足 $\operatorname{dim}(\mathcal{Y}) = \operatorname{rank}(\rho)$ 的复欧几里得空间，并且设 $A \in \operatorname{L}(\mathcal{Y}, \mathcal{X})$ 是一个满足 $AA^* = \rho$ 的算子。这样的算子 $A$ 在其值域上是可逆的。对于每个 $a \in \Sigma$，它成立
$$\operatorname{im}(\eta(a)) \subseteq \operatorname{im}(\rho) = \operatorname{im}(A). \qquad (2.293)$$
根据引理 2.30，因此可以得出存在一个正半定算子 $Q_a \in \operatorname{Pos}(\mathcal{Y})$，使得
$$\eta(a) = AQ_aA^*, \qquad (2.294)$$
对于每个 $a \in \Sigma$。

现在定义 $\mu : \Sigma \to \operatorname{Pos}(\mathcal{Y})$ 为 $\mu(a) = Q_a$ 对于每个 $a \in \Sigma$。由于
$$AA^* = \rho = \sum_{a \in \Sigma} \eta(a) = A \left( \sum_{a \in \Sigma} \mu(a) \right) A^*, \qquad (2.295)$$
$A$ 的性质意味着
$$\sum_{a \in \Sigma} \mu(a) = \mathbb{1}_{\mathcal{Y}}, \qquad (2.296)$$
因此 $\mu$ 是一个测量。

根据推论 2.49，存在一个字母表 $\Gamma$，一个测量集合 $\{ \mu_b : b \in \Gamma \}$ 采取形式 $\mu_b : \Sigma \to \operatorname{Pos}(\mathcal{Y})$ 并满足
$$|\{ a \in \Sigma : \mu_b(a) \neq 0 \}| \le \operatorname{dim}(\mathcal{Y})^2 \qquad (2.297)$$
对于每个 $b \in \Gamma$，以及一个概率向量 $p \in \mathcal{P}(\Gamma)$，使得
$$\mu = \sum_{b \in \Gamma} p(b) \mu_b. \qquad (2.298)$$

为每个 $b \in \Gamma$ 定义一个函数 $\eta_b : \Sigma \to \operatorname{Pos}(\mathcal{X})$
$$\eta_b(a) = A\mu_b(a)A^* \qquad (2.299)$$
对于每个 $a \in \Sigma$。很明显，每个 $\eta_b$ 都是一个平均状态为 $\rho$ 的集合，因为每个 $\mu_b$ 都是一个测量，而要求 (2.291) 直接由 (2.297) 得出。最后，有
$$\sum_{b \in \Gamma} p(b) \eta_b(a) = A \left( \sum_{b \in \Gamma} p(b) \mu_b(a) \right) A^* = A \mu(a) A^* = \eta(a) \qquad (2.300)$$
对于每个 $a \in \Sigma$，因此 (2.292) 成立，证明完成。 $\square$

## 2.4 练习

- 2.1. 设 $\Sigma$ 为一个字母表， $\mathcal{X}$ 为一个复欧几里得空间，且
$$\phi: \operatorname{Herm}(\mathcal{X}) \to \mathbb{R}^{\Sigma} \qquad (2.301)$$
为一个线性函数。证明以下两个陈述等价：
    - 1. 对于每个密度算子 $\rho \in \operatorname{D}(\mathcal{X})$，都有 $\phi(\rho) \in \mathcal{P}(\Sigma)$。
    - 2. 存在一个测量 $\mu: \Sigma \to \operatorname{Pos}(\mathcal{X})$ 使得
    $$(\phi(H))(a) = \langle \mu(a), H \rangle \qquad (2.302)$$
    对于每个 $H \in \operatorname{Herm}(\mathcal{X})$ 和 $a \in \Sigma$。

- 2.2. 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间， $\Sigma$ 为字母表，且 $\eta: \Sigma \to \operatorname{Pos}(\mathcal{X})$ 为一个态集合。进一步假设 $u \in \mathcal{X} \otimes \mathcal{Y}$ 是一个向量，使得
$$\operatorname{Tr}_{\mathcal{Y}}(uu^*) = \sum_{a \in \Sigma} \eta(a).$$
证明存在一个测量 $\mu: \Sigma \to \operatorname{Pos}(\mathcal{Y})$ 满足以下条件
$$\eta(a) = \operatorname{Tr}_{\mathcal{Y}} \left( (\mathbb{1}_{\mathcal{X}} \otimes \mu(a)) uu^* \right)$$
对于所有的 $a \in \Sigma$。

- 2.3. 设 $\Phi \in \operatorname{CP}(\mathcal{X}, \mathcal{Y})$ 为一个非零完全正映射，对于复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ ， $r = \operatorname{rank}(J(\Phi))$ 为 $\Phi$ 的 Choi 秩。
证明存在一个复欧几里得空间 $\mathcal{Z}$ 具有维度 $r$，以及一个算子 $A \in \operatorname{L}(\mathcal{X} \otimes \mathcal{Z}, \mathcal{Y})$，使得
$$\Phi(X) = A(X \otimes \mathbb{1}_{\mathcal{Z}})A^* \qquad (2.303)$$
提供一个包含运算符 $A$ 的闭合形式方程，该方程等价于 $\Phi$ 是保迹的。

- 2.4. 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in \operatorname{T}(\mathcal{X}, \mathcal{Y})$ 为一个正映射，设 $\Delta \in \operatorname{C}(\mathcal{Y})$ 表示相对于空间 $\mathcal{Y}$ 的完全退相干通道。证明 $\Delta\Phi$ 是完全正的。

- 2.5. 设 $\Phi \in \operatorname{C}(\mathcal{X} \otimes \mathcal{Z}, \mathcal{Y} \otimes \mathcal{W})$ 为一个通道，对于复欧几里得空间证明以下两个陈述等价：
    - 1. 存在一个通道 $\Psi \in \operatorname{C}(\mathcal{X}, \mathcal{Y})$ 使得
    $$\operatorname{Tr}_{\mathcal{W}}\left(J(\Phi)\right) = J(\Psi) \otimes \mathbb{1}_{\mathcal{Z}}.\qquad (2.304)$$
    - 2. 存在一个复欧几里得空间 $\mathcal{V}$，以及通道 $\Phi_0 \in \operatorname{C}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{V})$ 和 $\Phi_1 \in \operatorname{C}(\mathcal{V} \otimes \mathcal{Z}, \mathcal{W})$，使得
    $$\Phi = \left(\mathbb{1}_{\operatorname{L}(\mathcal{Y})} \otimes \Phi_1\right)\left(\Phi_0 \otimes \mathbb{1}_{\operatorname{L}(\mathcal{Z})}\right).\qquad (2.305)$$

- 2.6. 设 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$ 为复欧几里得空间。
    - (a) 证明每个满足方程式的算子 $P \in \operatorname{Pos}(\mathcal{Y} \otimes \mathcal{X})$
    $$\langle P, J(\Phi) \rangle = 1 \qquad (2.306)$$
    对于每个通道 $\Phi \in \operatorname{C}(\mathcal{X}, \mathcal{Y})$ 必须具有形式
    $$P = \mathbb{1}_{\mathcal{Y}} \otimes \rho \qquad (2.307)$$
    对于某个选择的 $\rho \in \operatorname{D}(\mathcal{X})$.
    - (b) 设 $\Xi \in \operatorname{CP}(\mathcal{Y} \otimes \mathcal{X}, \mathcal{W} \otimes \mathcal{Z})$ 是一个完全正映射，满足以下条件：对于每个通道 $\Phi \in \operatorname{C}(\mathcal{X}, \mathcal{Y})$，存在一个通道 $\Psi \in \operatorname{C}(\mathcal{Z}, \mathcal{W})$ 使得
    $$\Xi(J(\Phi)) = J(\Psi). \qquad (2.308)$$
    证明必然存在一个保迹算子 $\Lambda \in \operatorname{CP}(\mathcal{X}, \mathcal{Z})$ 使得
    $$\operatorname{Tr}_{\mathcal{W}}\left(\Xi(X)\right) = \Lambda\left(\operatorname{Tr}_{\mathcal{Y}}(X)\right) \qquad (2.309)$$
    对于所有的 $X \in \operatorname{L}(\mathcal{Y} \otimes \mathcal{X})$.
    - (c) 设 $\Xi \in \operatorname{CP}(\mathcal{Y} \otimes \mathcal{X}, \mathcal{W} \otimes \mathcal{Z})$ 是一个满足与部分 (b) 相同要求的完全正映射。证明存在一个复欧几里得空间 $\mathcal{V}$，以及通道 $\Xi_0 \in \operatorname{C}(\mathcal{Z}, \mathcal{X} \otimes \mathcal{V})$ 和 $\Xi_1 \in \operatorname{C}(\mathcal{Y} \otimes \mathcal{V}, \mathcal{W})$，使得对于满足性质的通道 $\Phi \in \operatorname{C}(\mathcal{X}, \mathcal{Y})$，通过 (2.308) 唯一确定的通道 $\Psi \in \operatorname{C}(\mathcal{Z}, \mathcal{W})$ 如下所示：
    $$\Psi = \Xi_1(\Phi \otimes \mathbb{1}_{\operatorname{L}(\mathcal{V})})\Xi_0. \qquad (2.310)$$

## 2.5 参考文献备注

量子信息理论代表了量子物理学的某些方面的数学表述，特别是与抽象物理系统中信息的存储和处理相关的方面。虽然量子物理学的历史不在本书的范围之内，但值得一提的是，本书讨论的数学理论根源于最早发展该领域的许多物理学家的工作，包括普朗克、爱因斯坦、玻尔、海森堡、薛定谔、伯恩、狄拉克和泡利。冯·诺伊曼的书《量子力学的数学基础》[217]为这项工作奠定了坚实的数学基础。量子态的密度算符描述是由冯·诺伊曼[214]和兰道[141]在1927年独立提出的，与量子通道的概念等价的概念是由哈格和卡斯特勒[86]在1964年提出的，本书中采用的测量定义是由戴维斯和刘易斯[55]在1970年提出的。霍列沃[104, 106, 107, 108]明确阐述了这种测量定义的相关性；在该理论的早期形式中，只考虑了投影测量。1976年的Helstrom [101]和1983年的Kraus [135]的著作进一步完善了量子信息理论的这些关键基础方面。

有关量子信息历史的更多信息可以在Peres [169]、Nielsen和Chuang [165]以及Wilde [229]的书中找到，这些书也是关于该理论本身不可或缺的参考资料。Kitaev、Shen和Vyalyi [130]以及Bengtsson和 Życzkowski [29]也描述了本章中所介绍的基本形式主义，并讨论了与量子信息相关的各种专题。

映射的Choi表示是以Choi 1975年的论文 [50] 命名的，该论文表征了完全正态映射（如定理2.22中的陈述1和陈述3的等价性）。定理2.31也在同一篇论文中证明了。与Choi表示类似的表示法早在de Pillis [57]和Jamiołkowski [125]的论文中就被使用过，有理由认为这种表示法本身可以被视为民间传说。

定理2.22是一些结果的综合，通常归因于Stinespring [197], Kraus [134, 135]和Choi [50]。Stinespring和Kraus证明了无限维空间的更一般的结果；定理2.22只呈现了他们证明的有限维结果的类比。

（本书中将介绍几个类似的定理，通常最初是在 $C^*$-代数的背景下证明的，与复欧几里德空间的简单背景相比。）定理2.25和2.26包括可以从de Pillis [57]和Jamiołkowski [125]的工作中推导出的等价性。

定理2.42是一个简化的变体，通常被称为Naimark定理（或Naimark扩张定理）。这个定理的更一般形式适用于某些无限维空间和测度论形式的测量，其结果有无限多个，由Naimark（有时也被称为Neumark）在1943年证明[159]。现在通常将这个定理描述为是Stinespring上述工作的直接结果。

定理2.47给出的极端测量的表征与Parthasarathy [167]得到的表征等价。与推论2.48、2.50和2.51等价的结果在同一篇论文中观察到。投影测量是极端的事实（推论2.51）也由Holevo [108]早先证明。

练习2.2代表了Hughston、Jozsa和Wootters [123]首次证明的一个事实。练习2.5所代表的事实归功于Eggeling、Schlingemann和Werner [67]，回答了Beckman、Gottesman、Nielsen和Preskill [25]提出的问题（他们归功于DiVincenzo提出了这个问题）。Gutoski和Watrous [85]以及Chiribella、D’Ariano和Perinotti [48]将这一结果推广到具有多个步骤的输入和输出交替的量子过程。练习2.6代表了Chiribella、D’Ariano和Perinotti [47]的一个相关结果。

## 第三章 状态和通道之间的相似性和距离

本章的主要重点是量子态之间的可量化相似性和距离的概念，以及在两个或多个量子态之间进行区分的任务，以及涉及通道的相关概念。

本章分为三个主要部分，第一部分讨论了在两个量子态之间进行区分的任务，它与迹范数的关系以及将此任务推广到多个态的情况。

第二部分介绍了保真度函数，并描述了一些基本属性、公式和与其他概念的关系。第三部分讨论了完全有界迹范数，它是算子空间之间映射的迹范数的自然类比，并建立了这个范数与量子通道之间区分任务的关系。

## 3.1 量子状态辨别

通过测量，我们可以问一个给定的量子态集合能够被区分得有多好。状态区分的假设任务作为一个抽象，可以用来考虑这个问题。

在状态辨别任务的最简单形式中，两个已知的量子态中的一个会被随机选择，并且一个准备好的寄存器会提供给一个假设的个体。这个个体的目标是通过对给定寄存器进行测量来确定选择了哪个态。一种被称为Holevo-Helstrom定理的定理给出了一个闭式表达式，该表达式基于两个可能态之间的加权差异的迹范数，用于最优选择的测量正确地识别所选择的态的概率。可以从该定理的证明中获得对最优测量的明确描述。

状态辨别也可以在需要辨别超过两个态的情况下进行考虑。对于这个任务的分析比两态情况更加复杂，并且一般情况下并不知道最优成功概率的简单闭式表达式。然而，通过使用半定规划，可以表示最优成功概率，这提供了一种有价值的分析工具，通过该工具可以分析状态辨别。还考虑了近似解以及它们性能的界限。

### 3.1.1 量子态对的区分

状态区分任务的最简单表述涉及给定寄存器 $\mathcal{X}$ 的两个固定量子态 $\rho_0$ 和 $\rho_1 \in \mathrm{D}(\mathcal{X})$ 之间的区分。这个表述及其分析的一个关键方面是它建立了追踪范数与状态区分任务之间的密切联系。更一般地说，人们发现追踪范数提供了一种自然的量化两个量子态之间的“可测量差异”。

#### 概率态对的区分

在讨论量子态对的区分任务之前，考虑一下概率态的类似问题是合适的。为此，考虑以下涉及两个假设个体：爱丽丝和鲍勃的情景。

**情景3.1.** 让 $\Sigma$ 是一个字母表，让 $\mathrm{X}$ 是一个具有经典状态集 $\Sigma$ 的经典寄存器，让 $\mathrm{Y}$ 是一个具有经典状态集 $\{0, 1\}$ 的经典寄存器。还让 $p_0, p_1 \in \mathcal{P}(\Sigma)$ 是概率向量，表示 $\mathrm{X}$ 的概率态，让 $\lambda \in [0, 1]$ 是一个实数。向量 $p_0$ 和 $p_1$，以及数字 $\lambda$，被假设为爱丽丝和鲍勃都已知的。

爱丽丝以概率状态准备 $Y$，使其值以概率 $\lambda$ 为 0，以概率 $1-\lambda$ 为 1。在 $Y$ 中存储的值的条件下，爱丽丝执行以下操作之一：

- 1. 如果 $Y=0$，爱丽丝以概率状态 $p_0$ 准备 $X$，并将 $X$ 发送给鲍勃。
- 2. 如果 $Y=1$，爱丽丝以概率状态 $p_1$ 准备 $X$，并将 $X$ 发送给鲍勃。

鲍勃的目标是仅通过观察 $X$ 收集到的信息来正确确定 $Y$ 中存储的位的值。在这种情况下，对于鲍勃来说，一种最优策略是假设他希望最大化正确猜测 $Y$ 值的概率，这可以从贝叶斯定理推导出来，即

$$ \begin{aligned} \text{概率}(Y=0 \mid X=b) &= \frac{\lambda p_0(b)}{\lambda p_0(b) + (1-\lambda) p_1(b)} \\ \text{概率}(Y=1 \mid X=b) &= \frac{(1-\lambda) p_1(b)}{\lambda p_0(b) + (1-\lambda) p_1(b)} \end{aligned} \quad (3.1) $$

对于每个 $b \in \Sigma$，鉴于 $X=b$ 的知识，鲍勃应该选择更可能的值 $Y$：如果 $\lambda p_0(b) > (1-\lambda) p_1(b)$ 成立，则鲍勃应该猜测 $Y=0$，而如果 $\lambda p_0(b) < (1-\lambda) p_1(b)$，则鲍勃应该猜测 $Y=1$。在 $\lambda p_0(b) = (1-\lambda) p_1(b)$ 的情况下，鲍勃可以任意猜测 $Y=0$ 或 $Y=1$，而不会影响他猜对的概率，因为在这种情况下这两个值是等可能的。

使用这种策略，鲍勃正确识别 $Y$ 的概率可以通过首先考虑他正确的概率减去他错误的概率来理解。这些概率的差异由数量表示

$$ \sum_{b \in \Sigma} |\lambda p_0(b) - (1-\lambda) p_1(b)| = \|\lambda p_0 - (1-\lambda) p_1\|_1. \quad (3.2) $$

由此可知，鲍勃正确的概率由该数量给出

$$ \frac{1}{2} + \frac{1}{2} \|\lambda p_0 - (1-\lambda) p_1\|_1. \quad (3.3) $$

这个表达式清楚地表明了概率态区分和向量 1-范数之间的密切联系。

注意

$$0 \le \| \lambda p_0 - (1 - \lambda) p_1 \|_1 \le 1, \quad (3.4)$$

其中第二个不等式是由三角不等式得出的。这与表达式(3.3)作为概率的解释一致。在极端情况下

$$\| \lambda p_0 - (1 - \lambda) p_1 \|_1 = 0, \quad (3.5)$$

这要求 $\lambda = 1/2$ 和 $p_0 = p_1$，鲍勃基本上是盲目猜测，概率为1/2。在另一个极端情况下，

$$\| \lambda p_0 - (1 - \lambda) p_1 \|_1 = 1, \quad (3.6)$$

必须满足 $\lambda p_0$ 和 $(1 - \lambda) p_1$ 具有不相交的支撑集，因此鲍勃可以无误地确定 Y 的值。中间值，即(3.4)中两个不等式严格成立的情况，对应于鲍勃猜测的不同程度的确定性。

#### 区分量子态对

区分量子态对的任务由以下情景表示，这是情景3.1的自然量子推广。

**情景3.2**. 让 $\mathcal{X}$ 是任意寄存器，让 $Y$ 是一个经典寄存器具有经典状态集 $\{0, 1\}$。还让 $\rho_0, \rho_1 \in \text{D}(\mathcal{X})$ 是 $\mathcal{X}$ 的状态，让 $\lambda \in [0, 1]$ 是一个实数。假设 $\rho_0$ 和 $\rho_1$ 的状态，以及数字 $\lambda$，对于 Alice 和 Bob 都是已知的。

爱丽丝以概率状态准备 $Y$，使其值以概率 $\lambda$ 为 0，以概率 $1 - \lambda$ 为 1。在 $Y$ 中存储的值的条件下，爱丽丝执行以下操作之一：

- 1. 如果 $Y = 0$，Alice 将 $\mathcal{X}$ 准备为状态 $\rho_0$，并将 $\mathcal{X}$ 发送给 Bob。
- 2. 如果 $Y = 1$，Alice 将 $\mathcal{X}$ 准备为状态 $\rho_1$，并将 $\mathcal{X}$ 发送给 Bob。

鲍勃的目标是通过对 $\mathcal{X}$ 的测量来正确确定存储在 $Y$ 中的比特值。

以下讨论的主要目标是建立这种情况与迹范数之间的类比关系，类似于上面在情况3.1和向量1-范数之间建立的关系。

以下引理与迹范数而不是谱范数有关，对于建立这种关系非常有用。该引理的陈述比本节的目的所需的更一般，但更一般的形式将在本书的其他地方找到用途。

**引理3.3.** 设 $\mathcal{X}$ 为复欧几里得空间，$\Sigma$ 为字母表，$u \in \mathbb{C}^\Sigma$ 为向量，$\{P_a : a \in \Sigma\} \subset \text{Pos}(\mathcal{X})$ 为一组半正定算子。则有

$$\left\| \sum_{a \in \Sigma} u(a) P_a \right\| \le \|u\|_\infty \left\| \sum_{a \in \Sigma} P_a \right\|. \quad (3.7)$$ 

证明。定义一个算子 $A \in L(\mathcal{X}, \mathcal{X} \otimes \mathbb{C}^\Sigma)$ 作为

$$A = \sum_{a \in \Sigma} \sqrt{P_a} \otimes e_a. \quad (3.8)$$ 

谱范数对于组合是次可乘的，对于张量积是乘法的，因此

$$\begin{aligned} \left\| \sum_{a \in \Sigma} u(a) P_a \right\| &= \left\| \sum_{a \in \Sigma} u(a) A^* (\mathbb{1}_\mathcal{X} \otimes E_{a, a}) A \right\| \\ &\le \|A^*\| \left\| \sum_{a \in \Sigma} u(a) E_{a, a} \right\| \|A\| = \|u\|_\infty \|A\|^2. \end{aligned} \quad (3.9)$$ 

最后，根据谱范数性质（1.172），有

$$\|A\|^2 = \|A^* A\| = \left\| \sum_{a \in \Sigma} P_a \right\|, \quad (3.10)$$ 

这证明完成了。 □

现在可以建立起第3.2情景和迹范数之间的直接联系。下一个定理，即Holevo-Helstrom定理，用数学术语表达了这种联系。

### 定理3.4 (Holevo-Helstrom定理)

设 $\mathcal{X}$ 为复欧几里得空间, 设 $\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})$ 为密度算子, $\lambda \in [0, 1]$。对于每个测量 $\mu: \{0, 1\} \to \mathrm{Pos}(\mathcal{X})$ 的选择, 有

$$\lambda \langle \mu(0), \rho_0 \rangle + (1 - \lambda) \langle \mu(1), \rho_1 \rangle \le \frac{1}{2} + \frac{1}{2} \| \lambda \rho_0 - (1 - \lambda) \rho_1 \|_1. \quad (3.11)$$

此外, 存在一个投影测量 $\mu: \{0, 1\} \to \mathrm{Pos}(\mathcal{X})$ 使得在 (3.11) 中达到了相等。

证明。定义

$$\rho = \lambda \rho_0 + (1 - \lambda) \rho_1 \text{ 和 } X = \lambda \rho_0 - (1 - \lambda) \rho_1, \quad (3.12)$$

因此

$$\lambda \rho_0 = \frac{\rho + X}{2} \quad \text{以及} \quad (1 - \lambda) \rho_1 = \frac{\rho - X}{2}, \quad (3.13)$$

因此

$$\lambda \langle \mu(0), \rho_0 \rangle + (1 - \lambda) \langle \mu(1), \rho_1 \rangle = \frac{1}{2} + \frac{1}{2} \langle \mu(0) - \mu(1), X \rangle. \quad (3.14)$$

根据引理3.3和Schatten范数的Hölder不等式，可以得出

$$\begin{aligned} \frac{1}{2} + \frac{1}{2} \langle \mu(0) - \mu(1), X \rangle &\le \frac{1}{2} + \frac{1}{2} \| \mu(0) - \mu(1) \| \| X \|_1 \\ &\le \frac{1}{2} + \frac{1}{2} \| X \|_1. \end{aligned} \quad (3.15)$$

将(3.14)和(3.15)结合起来得到了(3.11)。为了证明在投影测量中达到了(3.11)的相等。可以考虑Jordan-Hahn分解

$$X = P - Q, \quad (3.16)$$

对于 $P, Q \in \mathrm{Pos}(\mathcal{X})$。定义 $\mu : \{0, 1\} \to \mathrm{Pos}(\mathcal{X})$ 为

$$\mu(0) = \Pi_{\text{im}(P)} \text{ 且 } \mu(1) = \mathbb{1} - \Pi_{\text{im}(P)}, \quad (3.17)$$

这是一个投影测量。它成立

$$\langle \mu(0) - \mu(1), X \rangle = \text{Tr}(P) + \text{Tr}(Q) = \|X\|_1, \quad (3.18)$$

因此

$$\lambda \langle \mu(0), \rho_0 \rangle + (1 - \lambda) \langle \mu(1), \rho_1 \rangle = \frac{1}{2} + \frac{1}{2} \|X\|_1, \quad (3.19)$$

这完成了证明。 $\square$

根据定理3.4，对于场景3.2中的Bob来说，最佳选择的测量可以正确确定 $Y$ 的值，概率为

$$\frac{1}{2}+\frac{1}{2}\left\|\lambda \rho_{0}-(1-\lambda) \rho_{1}\right\|_{1}, \quad (3.20)$$

而且，这个最佳概率可以通过投影测量来实现。

有人可能质疑隐含的观点，即在考虑只有0和1作为可能结果的测量时，鲍勃在场景3.2中的可能策略是否已经用尽。例如，鲍勃可以使用具有三个或更多结果的测量来测量 $X$，并且然后基于测量结果的某种后处理来猜测 $Y$ 的值。然而，这种类型的策略，或者任何其他只能访问寄存器 $X$ 的策略，并没有引入任何普遍性。鲍勃用于最终产生关于 $Y$ 的经典状态的二进制猜测的任何过程都必须定义一个二进制值测量，而定理3.4可以应用于该测量。

下面的命题，其证明与定理3.4的证明有一些重叠，建立了一个有用的关系，该关系是通过测量算子与任何测量的测量算子的内积得到的向量的迹范数和 1-范数之间的关系。

**命题3.5.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\Sigma$ 为一个字母表，设 $\mu: \Sigma \rightarrow \operatorname{Pos}(\mathcal{X})$ 为一个测量，$X \in L(\mathcal{X})$ 为一个算子。定义一个向量 $v \in \mathbb{C}^{\Sigma}$ 为

$$v(a)=\langle\mu(a), X\rangle \quad (3.21)$$

对于每个 $a \in \Sigma$。有 $\|v\|_{1} \leq\|X\|_{1}$ 成立。

**证明.** 有

$$\|v\|_{1}=\sum_{a \in \Sigma}|\langle\mu(a), X\rangle|=\sum_{a \in \Sigma} u(a)\langle\mu(a), X\rangle=\left\langle\sum_{a \in \Sigma} \overline{u(a)} \mu(a), X\right\rangle \quad (3.22)$$

对于某个向量 $u \in \mathbb{C}^{\Sigma}$ 满足 $|u(a)|=1$ 对于每个 $a \in \Sigma$。根据引理3.3，再结合 Schatten 范数的 Hölder 不等式，可以得出

$$\|v\|_{1} \leq\left\|\sum_{a \in \Sigma} \overline{u(a)} \mu(a)\right\|\|X\|_{1} \leq\|X\|_{1}, \quad (3.23)$$

如所需。 $\square$

## 区分量子态的凸集

在量子态的配对之间进行态区分的任务可以推广为在两个凸集的量子态之间进行区分。以下情景更准确地描述了这个任务。

**情景 3.6.** 让 $\mathcal{X}$ 是一个任意的寄存器，让 $\mathcal{Y}$ 是一个经典寄存器，具有经典状态集 $\{0, 1\}$。让 $\mathcal{C}_0, \mathcal{C}_1 \subseteq \text{D}(\mathcal{X})$ 是非空的凸态集合，让 $\lambda \in [0, 1]$ 是一个实数。集合 $\mathcal{C}_0$ 和 $\mathcal{C}_1$，以及数 $\lambda$，被假定为 Alice 和 Bob 都知道。Alice 以概率状态准备 $\mathcal{Y}$，使其值为 0 的概率为 $\lambda$，值为 1 的概率为 $1-\lambda$。在 $\mathcal{Y}$ 中存储的值的条件下，Alice 执行以下操作之一：

- 1. 如果 $\mathcal{Y}=0$，Alice 可以选择任意状态 $\rho_0 \in \mathcal{C}_0$，并将 $\mathcal{X}$ 发送给 Bob。
- 2. 如果 $\mathcal{Y}=1$，Alice 可以选择任意状态 $\rho_1 \in \mathcal{C}_1$，并将 $\mathcal{X}$ 发送给 Bob。

Bob 的目标是通过对 $\mathcal{X}$ 的测量来预测存储在 $\mathcal{Y}$ 中的位的值。

第 3.6 场景的描述没有明确说明 Alice 如何选择 $\rho_0$ 或 $\rho_1$，除了要求 $\rho_0 \in \mathcal{C}_0$ 和 $\rho_1 \in \mathcal{C}_1$。例如，Alice 可以根据固定的分布随机选择这些状态，或者她可以根据 Bob 打算使用的测量来敌对地选择这些状态。重要的是 Bob 不能对 Alice 选择的 $\rho_0$ 和 $\rho_1$ 做任何假设，除了要求她选择 $\rho_0 \in \mathcal{C}_0$ 和 $\rho_1 \in \mathcal{C}_1$。可以注意到，第 3.2 场景是第 3.6 场景的特例，其中 $\mathcal{C}_0$ 和 $\mathcal{C}_1$ 分别是单例集合 $\{\rho_0\}$ 和 $\{\rho_1\}$。

根据 Holevo-Helstrom 定理（定理 3.4），Bob 在场景 3.6 中不能希望以更高的概率成功完成任务：

$$\frac{1}{2} + \frac{1}{2} \left\| \lambda \rho_0 - (1 - \lambda) \rho_1 \right\|_1, \tag{3.24}$$

对于 Alice 选择的任何状态 $\rho_0 \in \mathcal{C}_0$ 和 $\rho_1 \in \mathcal{C}_1$，这是他在拥有额外知识时选择 $\rho_0$ 或 $\rho_1$ 时的最佳成功概率。以下命题意味着 Bob 至少可以以概率成功：

$$\frac{1}{2}+\frac{1}{2} \inf _{\rho_0, \rho_1}\left\|\lambda \rho_0-(1-\lambda) \rho_1\right\|_1, \tag{3.25}$$

其中下确界取自所有选择的 $\rho_0 \in \mathcal{C}_0$ 和 $\rho_1 \in \mathcal{C}_1$。考虑到 Holevo-Helstrom 定理的限制，这必然是最坏情况下的最佳成功概率。

### 定理 3.7
对于 $\mathcal{X}$ 为复欧几里得空间，$\mathcal{C}_0, \mathcal{C}_1 \subseteq \mathrm{D}(\mathcal{X})$ 为非空凸集，$\lambda \in[0,1]$ 成立：

$$\begin{aligned} \max _\mu \inf _{\rho_0, \rho_1} & \left(\lambda\left\langle\mu(0), \rho_0\right\rangle+(1-\lambda)\left\langle\mu(1), \rho_1\right\rangle\right) \\ & =\inf _{\rho_0, \rho_1} \max _\mu\left(\lambda\left\langle\mu(0), \rho_0\right\rangle+(1-\lambda)\left\langle\mu(1), \rho_1\right\rangle\right) \\ & =\frac{1}{2}+\frac{1}{2} \inf _{\rho_0, \rho_1}\left\|\lambda \rho_0-(1-\lambda) \rho_1\right\|_1, \end{aligned} \tag{3.26}$$

其中，*infima* 是在所有选择的 $\rho_0 \in \mathcal{C}_0$ 和 $\rho_1 \in \mathcal{C}_1$ 上取得的，而 *maxima* 是在所有二进制测量 $\mu:\{0,1\} \rightarrow \operatorname{Pos}(\mathcal{X})$ 的选择上取得的。

**证明。** 定义集合 $\mathcal{A}, \mathcal{B} \subset \operatorname{Pos}(\mathcal{X} \oplus \mathcal{X})$ 为

$$\mathcal{A}=\left\{\begin{pmatrix} \rho_0 & 0 \\ 0 & \rho_1 \end{pmatrix}: \rho_0 \in \mathcal{C}_0, \rho_1 \in \mathcal{C}_1\right\} \tag{3.27}$$

和

$$\mathcal{B}=\left\{\begin{pmatrix} \lambda P_0 & 0 \\ 0 & (1-\lambda) P_1 \end{pmatrix}: P_0, P_1 \in \operatorname{Pos}(\mathcal{X}), P_0+P_1=\mathbb{1}_{\mathcal{X}}\right\}, \tag{3.28}$$

以及一个函数 $f: \mathcal{A} \times \mathcal{B} \rightarrow \mathbb{R}$，其中 $f(A, B)=\langle A, B\rangle$。由于 $\mathcal{A}$ 和 $\mathcal{B}$ 是凸的，$\mathcal{B}$ 是紧致的，并且 $f$ 是双线性的，所以

$$\max _{B \in \mathcal{B}} \inf _{A \in \mathcal{A}} f(A, B) = \inf _{A \in \mathcal{A}} \max _{B \in \mathcal{B}} f(A, B) \tag{3.29}$$

由 Sion 的极小极大定理 (定理 1.12) 得出。方程 (3.29) 等价于 (3.26) 的第一个等式，而 (3.26) 中的第二个等式由定理 3.4 得出。 $\square$

### 3.1.2 辨别系列的量子状态

本章讨论的剩余量子态判别变体与情景 3.2 所代表的情况类似，只是要判别来自给定系列的多个可能态。以下情景更详细地描述了这个任务。

**情景 3.8.** 让 $\mathcal{X}$ 是任意寄存器，让 $\Sigma$ 是一个字母表，让 $\mathcal{Y}$ 是一个具有 $\Sigma$ 为经典状态集的经典寄存器，让 $\eta : \Sigma \to \text{Pos}(\mathcal{X})$ 是一个态的系列。Alice 在经典-量子态中准备了一对 $(\mathcal{Y},\mathcal{X})$：

$$\sigma = \sum_{a \in \Sigma} E_{a,a} \otimes \eta(a) \tag{3.30}$$

由集合 $\eta$ 决定。等价地，寄存器 $\mathcal{Y}$ 对于每个 $a \in \Sigma$，以概率 $p(a) = \text{Tr}(\eta(a))$ 取值，且在事件 $\mathcal{Y}=a$ 的条件下，$\mathcal{X}$ 的状态被设置为 $\eta(a)/ \text{Tr}(\eta(a))$。寄存器 $\mathcal{X}$ 被发送给 Bob，Bob 的目标是仅通过对 $\mathcal{X}$ 的测量所获得的信息来预测 $\mathcal{Y}$ 的经典状态。

对于 Bob 在这种情况下选择的任何测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$，他正确预测 $\mathcal{Y}$ 的经典状态的概率由以下表达式给出：

$$\sum_{a \in \Sigma} \langle \mu(a), \eta(a) \rangle \tag{3.31}$$

因此，自然地考虑在所有测量 $\mu$ 的选择中最大化这个量。

更一般地，可以用形式为 $\phi : \Sigma \to \text{Herm}(\mathcal{X})$ 的任意函数替代集合 $\eta : \Sigma \to \text{Pos}(\mathcal{X})$，并考虑数量的最大化：

$$\sum_{a \in \Sigma} \langle \mu(a), \phi(a) \rangle \tag{3.32}$$

对于所有测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 来说。这种更一般的优化问题有意义的一种情况是在场景 3.8 的变体中，每对 $(a, b)$ 关联了不同的收益值，表示 Alice 的寄存器 $\mathcal{Y}$ 的状态 $a$ 和 Bob 的测量结果 $b$。如果 Bob 在 Alice 的寄存器 $\mathcal{Y}$ 中持有符号 $a$ 时，收到了 $K(a,b)$ 的收益值，那么 Bob 对于给定的测量 $\mu: \Sigma \to \text{Pos}(\mathcal{X})$ 的预期收益为：

$$\sum_{a \in \Sigma} \sum_{b \in \Sigma} K(a, b)\langle\mu(b), \eta(a)\rangle=\sum_{b \in \Sigma}\langle\mu(b), \phi(b)\rangle \tag{3.33}$$

对于

$$\phi(b)=\sum_{a \in \Sigma} K(a, b) \eta(a) . \tag{3.34}$$

这种假设情况可以进一步推广，允许 Alice 的经典状态集合 $\mathcal{Y}$ 和 Bob 的测量结果集合不一致。

### 用于最优测量的半定规划

对于任意选择的复欧几里得空间 $\mathcal{X}$，字母表 $\Sigma$ 和函数 $\phi: \Sigma \rightarrow \operatorname{Herm}(\mathcal{X})$，定义

$$\operatorname{opt}(\phi)=\max _\mu \sum_{a \in \Sigma}\langle\mu(a), \phi(a)\rangle, \tag{3.35}$$

其中最大值是对所有测量 $\mu: \Sigma \rightarrow \operatorname{Pos}(\mathcal{X})$ 的取值。这个最优值必然在某个测量的选择下达到，因为它是连续函数在测量形式 $\mu: \Sigma \rightarrow \operatorname{Pos}(\mathcal{X})$ 的紧致集合上的最大化，这就证明了使用最大值而不是上确界的合理性。也可以说，对于 $\phi$ 的特定测量选择，如果上述表达式 (3.32) 与值 $\operatorname{opt}(\phi)$ 相等，则该测量是最优的。

目前没有已知的闭式表达式能够表示值 $\operatorname{opt}(\phi)$ 对于任意选择的函数 $\phi: \Sigma \rightarrow \operatorname{Herm}(\mathcal{X})$。然而，可以通过半定规划来表达值 $\operatorname{opt}(\phi)$，从而可以使用计算机进行数值计算。与这样一个半定规划相关的原始问题和对偶问题的简化描述如下：

| 原始问题（简化） | 对偶问题（简化） |
| :--- | :--- |
| 最大化： $\sum_{a \in \Sigma}\langle\mu(a), \phi(a)\rangle$ | 最小化： $\operatorname{Tr}(Y)$ |
| 约束条件： $\mu: \Sigma \rightarrow \operatorname{Pos}(\mathcal{X}),$ <br> $\sum_{a \in \Sigma} \mu(a)=\mathbb{1}_{\mathcal{X}}.$ | 受限于： $Y \geq \phi(a)$ (对于所有的 $a \in \Sigma$), <br> $Y \in \operatorname{Herm}(\mathcal{X}) .$ |

这个半定规划的形式表达符合第 1.2.2 节中给出的半定规划定义，由三元组 $(\Phi, A, \mathbb{1}_{\mathcal{X}})$ 给出，其中映射 $\Phi \in \text{T}(\mathcal{Y} \otimes \mathcal{X}, \mathcal{X})$ 被定义为偏迹 $\Phi = \text{Tr}_{\mathcal{Y}}$，对于 $\mathcal{Y} = \mathbb{C}^\Sigma$，操作符 $A$ 被定义为

$$A = \sum_{a \in \Sigma} E_{a,a} \otimes \phi(a). \tag{3.36}$$

与三元组 $(\Phi, A, \mathbb{1}_{\mathcal{X}})$ 相关的原始问题和对偶问题如下：

| 原始问题（正式） | 对偶问题（形式化） |
| :--- | :--- |
| 最大化：$\langle A, X \rangle$ | 最小化：$\text{Tr}(Y)$ |
| 受限于：$\text{Tr}_{\mathcal{Y}}(X) = \mathbb{1}_{\mathcal{X}},$ <br> $X \in \text{Pos}(\mathcal{Y} \otimes \mathcal{X}).$ | 约束条件：$\mathbb{1}_{\mathcal{Y}} \otimes Y \geq A,$ <br> $Y \in \operatorname{Herm}(\mathcal{X}).$ |

这些问题等价于上述简化的原始问题和对偶问题的形式化描述。更详细地说，任何可行解 $\mu$ 对上述简化的原始问题都会导致形式化原始问题的可行解

$$X = \sum_{a \in \Sigma} E_{a,a} \otimes \mu(a) \tag{3.37}$$

具有相同目标值 $\langle A, X \rangle = \sum_{a \in \Sigma} \langle \mu(a), \phi(a) \rangle$ 被实现。虽然形式化原始问题的可行解 $X$ 通常不需要采用 (3.37) 的形式，但是可以通过这样的算子 $X$ 获得简化原始问题的可行解 $\mu$，设置

$$\mu(a) = \left( e_a^* \otimes \mathbb{1}_{\mathcal{X}} \right) X \left( e_a \otimes \mathbb{1}_{\mathcal{X}} \right) \tag{3.39}$$

对于每个 $a \in \Sigma$。等式 (3.38) 再次成立，因此两个原始问题具有相同的最优值。两个对偶问题等价的事实可以从以下观察得出，即不等式 $\mathbb{1}_{\mathcal{Y}} \otimes Y \geq \sum_{a \in \Sigma} E_{a,a} \otimes \phi(a)$ 等价于不等式 $Y \geq \phi(a)$ 对于每个 $a \in \Sigma$ 成立。

这个半定规划满足强对偶性。

$$X = \frac{1}{|\Sigma|} \mathbb{1}_{\mathcal{Y}} \otimes \mathbb{1}_{\mathcal{X}} \tag{3.41}$$

是一个严格可行的原始解，而 $Y = \gamma\mathbb{1}_{\mathcal{X}}$ 是一个严格可行的对偶解，对于任何实数 $\gamma > \lambda_1(A)$。根据斯莱特定理（定理 1.13），半定规划的最优原始和对偶值相等，并且最优值在原始和对偶问题中都可以实现。

## 测量最优性的标准

获得测量的解析描述可能很困难，即寻找对于给定函数 $\phi : \Sigma \to \text{Herm}(\mathcal{X})$ 而言最优的测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$，鉴于这种测量的已知闭合形式表达式的缺乏。相比之下，通过以下定理可以直接验证测量是否确实是最优的。

**定理 3.9 (Holevo–Yuen–Kennedy–Lax)。** 设 $\phi : \Sigma \to \text{Herm}(\mathcal{X})$ 为一个函数，设 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 为一个测量，其中 $\mathcal{X}$ 是一个复欧几里得空间，$\Sigma$ 是一个字母表。则有

$$\sum_{a \in \Sigma} \langle \mu(a), \phi(a) \rangle = \text{opt}(\phi) \tag{3.42}$$

（即，测量 $\mu$ 对于函数 $\phi$ 是最优的）当且仅当算子

$$\sum_{a \in \Sigma} \phi(a)\mu(a) \tag{3.43}$$

是厄米的并且满足

$$\sum_{a \in \Sigma} \phi(a)\mu(a) \ge \phi(b) \tag{3.44}$$

对于每个 $b \in \Sigma$。

**证明。** 定义一个算子 $X \in \text{Herm}(\mathcal{Y} \otimes \mathcal{X})$ 作为

$$X = \sum_{a \in \Sigma} E_{a,a} \otimes \mu(a). \tag{3.45}$$

首先假设 $\mu$ 是 $\phi$ 的最优测量，因此 $X$ 是半定规划 $(\Phi, A, \mathbb{1}_{\mathcal{X}})$ 的最优原始解。由于这个半定规划的对偶最优解总是可以实现的，可以选择 $Y \in \text{Herm}(\mathcal{X})$ 作为这样一个对偶最优解。根据半定规划的互补松弛性质（命题 1.14），必然成立

$$(\mathbb{1}_{\mathcal{Y}} \otimes Y)X = AX. \tag{3.46}$$ 

对 (3.46) 两边关于 $\mathcal{Y}$ 进行偏迹操作，可以得到

$$Y = Y \text{Tr}_{\mathcal{Y}}(X) = \text{Tr}_{\mathcal{Y}}(AX) = \sum_{a \in \Sigma} \phi(a)\mu(a). \tag{3.47}$$ 

因此，$Y$ 的对偶可行性意味着算符 (3.43) 是厄米的，并且满足 (3.44)。

要证明逆向蕴含关系，注意到如果算符 (3.43) 对于每个 $b \in \Sigma$ 都是厄米的，并且满足 (3.44)，那么 $Y = \sum_{a \in \Sigma} \phi(a) \mu(a)$ 是半定规划 $(\Phi, A, \mathbb{1}_{\mathcal{X}})$ 的对偶可行解。算符 $X$ 在 (3.45) 中的定义是这个半定规划的原始可行解，仅仅因为 $\mu$ 是一个测量。原始问题中 $X$ 的目标值和对偶问题中 $Y$ 的目标值都等于 $\sum_{a \in \Sigma} \langle \mu(a), \phi(a) \rangle$。这些值之间的相等意味着两者都是半定规划根据弱对偶性质的最优解。因此，测量 $\mu$ 对于 $\phi$ 是最优的。 $\square$

### 很好的测量

回到 Bob 的任务，如 3.8 情景所描述的。给定一个映射 $\eta: \Sigma \to \text{Pos}(\mathcal{X})$，以及一个最大化概率的测量 $\mu: \Sigma \to \text{Pos}(\mathcal{X})$，其成功概率为：

$$\sum_{a \in \Sigma} \langle \mu(a), \eta(a) \rangle \tag{3.50}$$

寻求正确确定爱丽丝经典寄存器 Y 状态的概率。

在一个具体的设置中，已知 $\eta$ 的显式描述，半定规划的优化 $\text{opt}(\eta)$ 的数值近似允许得到一个对 $\eta$ 最优的测量 $\mu_o$。然而，在更抽象的情况下，这种方法可能不令人满意，例如在需要将 $\eta$ 视为不确定的情况下。尽管定理 3.9 允许验证给定的最优测量是否确实是最优的，但它并没有提供一种找到最优测量的方法。

寻找最优测量的一个替代方法是考虑由闭式表达式确定的测量，但可能是次优的。所谓的“相当好的测量”（Pretty Good Measurement）就是这样一种测量的例子。

为了为给定的集合 $\eta$ 定义相当好的测量，首先考虑 $\eta$ 的平均态：

$$\rho = \sum_{a \in \Sigma} \eta(a) \qquad (3.51)$$

在 $\rho$ 为正定的情况下，与 $\eta$ 相关的相当好的测量是测量 $\mu : \Sigma \rightarrow \text{Pos}(\mathcal{X})$，其定义如下：

$$\mu(a) = \rho^{-\frac{1}{2}} \eta(a) \rho^{-\frac{1}{2}}. \qquad (3.52)$$

一般来说，当 $\rho$ 不一定可逆时，可以使用 $\rho$ 的 Moore-Penrose 伪逆代替 $\rho$ 的逆来定义与 $\eta$ 相关的相当好的测量：

$$\mu(a) = \sqrt{\rho^+} \eta(a) \sqrt{\rho^+} + \frac{1}{|\Sigma|} \Pi_{\text{ker}(\rho)} \qquad (3.54)$$

对于每个 $a \in \Sigma$。

注：值得注意的是，尽管方程 (3.54) 在这里被视为较好的测量的定义，但在 $\rho$ 不可逆的情况下，它在某种程度上是任意的。任何满足 $\mu : \Sigma \rightarrow \text{Pos}(\mathcal{X})$ 且对于所有的 $a \in \Sigma$ 满足

$$\mu(a) \geq \sqrt{\rho^+} \eta(a) \sqrt{\rho^+} \qquad (3.53)$$

的测量，在接下来的讨论中都是等价的。

较好的测量通常不会对给定的集合最优。然而，它确实实现了正确预测的概率至少是最优成功概率的平方，正如以下定理所述。

**定理 3.10 (Barnum-Knill)**. 设 $\mathcal{X}$ 为复欧几里得空间，$\Sigma$ 为一个字母表，$\eta: \Sigma \to \text{Pos}(\mathcal{X})$ 为一个状态集合，$\mu: \Sigma \to \text{Pos}(\mathcal{X})$ 表示与 $\eta$ 相关的较好的测量。它成立：

$$\sum_{a \in \Sigma} \langle \mu(a), \eta(a) \rangle \geq \text{opt}(\eta)^2. \qquad (3.55)$$

证明。令 $\rho = \sum_{a \in \Sigma} \eta(a)$，令 $v: \Sigma \to \text{Pos}(\mathcal{X})$ 为任意测量。对于每个 $a \in \Sigma$，有 $\text{im}(\eta(a)) \subseteq \text{im}(\rho)$，因此：

$$\langle v(a), \eta(a) \rangle = \left\langle \rho^{\frac{1}{4}} v(a) \rho^{\frac{1}{4}}, \left( \rho^+ \right)^{\frac{1}{4}} \eta(a) \left( \rho^+ \right)^{\frac{1}{4}} \right\rangle. \qquad (3.56)$$

根据柯西-施瓦茨不等式，可得：

$$\langle v(a), \eta(a) \rangle \leq \left\| \rho^{\frac{1}{4}} v(a) \rho^{\frac{1}{4}} \right\|_2 \left\| \left( \rho^+ \right)^{\frac{1}{4}} \eta(a) \left( \rho^+ \right)^{\frac{1}{4}} \right\|_2 \qquad (3.57)$$

对于每个 $a \in \Sigma$。再次应用柯西-施瓦茨不等式，这次是对实数向量而不是对算子，可以得到：

$$\sum_{a \in \Sigma} \langle v(a), \eta(a) \rangle \leq \sqrt{\sum_{a \in \Sigma} \left\| \rho^{\frac{1}{4}} v(a) \rho^{\frac{1}{4}} \right\|_2^2} \sqrt{\sum_{a \in \Sigma} \left\| \left( \rho^+ \right)^{\frac{1}{4}} \eta(a) \left( \rho^+ \right)^{\frac{1}{4}} \right\|_2^2}. \qquad (3.58)$$

等式 (3.58) 右侧的第一项至多为 1。为了验证这一点，可以首先使用 Frobenius 范数的定义得到表达式：

$$\left\| \rho^{\frac{1}{4}} v(a) \rho^{\frac{1}{4}} \right\|_2^2 = \left\langle \rho^{\frac{1}{4}} v(a) \rho^{\frac{1}{4}}, \rho^{\frac{1}{4}} v(a) \rho^{\frac{1}{4}} \right\rangle = \langle v(a), \sqrt{\rho} v(a) \sqrt{\rho} \rangle \qquad (3.59)$$

对于每个 $a \in \Sigma$，由此可得：

$$\left\| \rho^{\frac{1}{4}} v(a) \rho^{\frac{1}{4}} \right\|_2^2 \leq \text{Tr} \left( \sqrt{\rho} v(a) \sqrt{\rho} \right) \qquad (3.60)$$

由于 $v(a) \leq \mathbb{1}_{\mathcal{X}}$ 和 $\sqrt{\rho} v(a) \sqrt{\rho} \geq 0$，对所有的 $a \in \Sigma$ 求和得到：

$$\sum_{a \in \Sigma} \left\| \rho^{\frac{1}{4}} v(a) \rho^{\frac{1}{4}} \right\|_2^2 \leq \sum_{a \in \Sigma} \text{Tr} \left( \sqrt{\rho} v(a) \sqrt{\rho} \right) = \text{Tr}(\rho) = 1. \qquad (3.61)$$

根据良好测量的定义，结合类似于 (3.59) 所表示的计算，可以得到：

$$\left\| \left( \rho^+ \right)^{\frac{1}{4}} \eta(a) \left( \rho^+ \right)^{\frac{1}{4}} \right\|_2^2 = \left\langle \sqrt{\rho^+} \eta(a) \sqrt{\rho^+}, \eta(a) \right\rangle \le \langle \mu(a), \eta(a) \rangle \qquad (3.62)$$

对于每个 $a \in \Sigma$，因此：

$$\sum_{a \in \Sigma} \left\| \left( \rho^+ \right)^{\frac{1}{4}} \eta(a) \left( \rho^+ \right)^{\frac{1}{4}} \right\|_2^2 \le \sum_{a \in \Sigma} \langle \mu(a), \eta(a) \rangle. \qquad (3.63)$$

根据 (3.58)，(3.61) 和 (3.63)，可以得到：

$$\left( \sum_{a \in \Sigma} \langle v(a), \eta(a) \rangle \right)^2 \le \sum_{a \in \Sigma} \langle \mu(a), \eta(a) \rangle. \qquad (3.64)$$

由于这个不等式对于所有的测量 $v: \Sigma \to \text{Pos}(\mathcal{X})$ 都成立，包括那些对于 $\eta$ 最优的测量，证明完成。 $\square$

## 3.2 保真度函数

本节介绍了保真度函数（Fidelity function），它提供了量子态（以及更一般的正半定算子）之间的相似性或“重叠”的度量，这在整本书中都会广泛使用。它的定义如下。

**定义 3.11.** 设 $\mathcal{X}$ 为复欧几里得空间，$P, Q \in \text{Pos}(\mathcal{X})$ 为正半定算子。$P$ 和 $Q$ 之间的保真度 $F(P, Q)$ 被定义为：
$$F(P, Q) = \left\| \sqrt{P} \sqrt{Q} \right\|_1. \qquad (3.65)$$
函数 $F$ 被称为保真度函数。

保真度函数通常用于密度算子输入，但更一般地定义它，允许其参数范围为任意正半定算子。根据迹范数的定义，可以通过展开式 (3.65) 得到保真度函数的另一种表达式：
$$F(P, Q) = \text{Tr}\left( \sqrt{\sqrt{P} Q \sqrt{P}} \right). \qquad (3.66)$$

### 3.2.1 保真度函数的基本性质

以下命题建立了保真度函数的几个基本性质。

**命题 3.12.** 设 $\mathcal{X}$ 为一个复欧几里得空间, $P, Q \in \text{Pos}(\mathcal{X})$ 为半正定算子。以下事实成立:

- 1. 保真度函数 $F$ 在 $(P, Q)$ 处连续。
- 2. $F(P, Q) = F(Q, P)$。
- 3. $F(\lambda P, Q) = \sqrt{\lambda} F(P, Q) = F(P, \lambda Q)$ 对于每个非负实数 $\lambda$ 成立。
- 4. $F(P, Q) = F(P, \Pi_{\text{im}(P)} Q \Pi_{\text{im}(P)}) = F(\Pi_{\text{im}(Q)} P \Pi_{\text{im}(Q)}, Q)$。
- 5. $F(P, Q) \ge 0$, 当且仅当 $PQ = 0$ 时取等。
- 6. $F(P, Q)^2 \le \text{Tr}(P) \text{Tr}(Q)$, 当且仅当 $P$ 和 $Q$ 线性相关时等号成立。
- 7. 对于每个复欧几里得空间 $\mathcal{Y}$ 满足 $\text{dim}(\mathcal{Y}) \ge \text{dim}(\mathcal{X})$ 和每个等距映射 $V \in \text{U}(\mathcal{X}, \mathcal{Y})$, 有 $F(P, Q) = F(VPV^*, VQV^*)$。

**证明.** 前三个陈述直接由保真度函数的定义得出：保真度函数被定义为连续函数的复合，因此在其定义域的每个点上都是连续的；对于任意选择的算子 $A$，有 $\|A\|_1 = \|A^*\|_1$，因此：
$$\|\sqrt{P} \sqrt{Q}\|_1 = \|(\sqrt{P} \sqrt{Q})^*\|_1 = \|\sqrt{Q} \sqrt{P}\|_1; \qquad (3.67)$$
通过迹范数的正齐次性，可以得出：
$$\|\sqrt{\lambda P} \sqrt{Q}\|_1 = \sqrt{\lambda} \|\sqrt{P} \sqrt{Q}\|_1 = \|\sqrt{P} \sqrt{\lambda Q}\|_1 . \qquad (3.68)$$

接下来是第四个陈述，可以从如下观察得出：
$$\sqrt{P} = \sqrt{P} \Pi_{\text{im}(P)} = \Pi_{\text{im}(P)} \sqrt{P} \qquad (3.69)$$
那么
$$\sqrt{P} Q \sqrt{P} = \sqrt{P} \Pi_{\text{im}(P)} Q \Pi_{\text{im}(P)} \sqrt{P}. \qquad (3.70)$$
通过使用表达式 (3.66)，可以得出：
$$F(P, Q) = F(P, \Pi_{\text{im}(P)} Q \Pi_{\text{im}(P)}) \qquad (3.71)$$
这证明了陈述 4 中的第一个等式，而第二个等式则通过第一个等式和陈述 2 的组合得出。

陈述 5 是由迹范数是非负的事实得出的：
$$\left\| \sqrt{P} \sqrt{Q} \right\|_1 \geq 0, \qquad (3.72)$$
当且仅当 $\sqrt{P} \sqrt{Q}=0$ 时取等，这等价于 $PQ=0$。

为了证明第六个陈述，首先观察到，根据 (1.176)，必须存在一个幺正算子 $U \in \text{U}(\mathcal{X})$ 使得：
$$F(P, Q)^2 = \left\| \sqrt{P} \sqrt{Q} \right\|_1^2 = \left| \left\langle U, \sqrt{P} \sqrt{Q} \right\rangle \right|^2 = \left| \left\langle \sqrt{P}U^*, \sqrt{Q} \right\rangle \right|^2. \qquad (3.73)$$
根据柯西-施瓦茨不等式，它成立：
$$\left| \left\langle \sqrt{P}U^*, \sqrt{Q} \right\rangle \right|^2 \leq \left\| \sqrt{P}U^* \right\|_2^2 \left\| \sqrt{Q} \right\|_2^2 = \text{Tr}(P) \text{Tr}(Q), \qquad (3.74)$$
这证实了陈述 6 中的不等式。如果 $P$ 和 $Q$ 线性相关，那么必须成立 $P = \lambda Q$ 或 $Q = \lambda P$ 对于某个非负实数 $\lambda$。无论哪种情况，都可以很容易地验证：
$$F(P, Q)^2 = \text{Tr}(P) \text{Tr}(Q). \qquad (3.75)$$
另一方面，如果 $P$ 和 $Q$ 线性无关，那么 $\sqrt{P}U^*$ 和 $\sqrt{Q}$ 对于所有幺正算符 $U$ 也是线性无关的；因为如果成立 $\alpha \sqrt{P}U^* + \beta \sqrt{Q} = 0$ 对于标量 $\alpha, \beta \in \mathbb{C}$，则有 $|\alpha|^2 P = |\beta|^2 Q$。假设 $P$ 和 $Q$ 是线性无关的，因此在 Cauchy-Schwarz 不等式的应用中存在严格的不等式 (3.74)，从而完成了陈述 6 的证明。

最后，为了证明陈述 7，可以首先观察到对于每个等距映射 $V \in \text{U}(\mathcal{X}, \mathcal{Y})$：
$$\sqrt{VPV^*} = V\sqrt{P}V^* \quad \text{和} \quad \sqrt{VQV^*} = V\sqrt{Q}V^* \qquad (3.77)$$
由于迹范数的等距不变性，可以得出：
$$F(VPV^*, VQV^*) = \left\| V\sqrt{P}V^*V\sqrt{Q}V^* \right\|_1 = \left\| V\sqrt{P}\sqrt{Q}V^* \right\|_1 = \left\| \sqrt{P} \sqrt{Q} \right\|_1, \qquad (3.78)$$
这证明了命题 7。 $\square$

命题 3.12 的陈述 5 和 6 意味着：
$$0 \le F(\rho, \sigma) \le 1 \qquad (3.79)$$
对于所有的密度算子 $\rho, \sigma \in \text{D}(\mathcal{X})$。此外，$F(\rho, \sigma) = 0$ 当且仅当 $\rho$ 和 $\sigma$ 具有正交的像；而 $F(\rho, \sigma) = 1$ 当且仅当 $\rho = \sigma$。

当保真度函数的一个输入算子的秩等于 1 时，其输出由一个简单的公式给出，如下命题所述。

**命题 3.13.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$v \in \mathcal{X}$ 为一个向量，$P \in \text{Pos}(\mathcal{X})$ 为一个正半定算子。有：
$$F(P, vv^*) = \sqrt{v^* Pv}. \qquad (3.80)$$
特别地，对于向量 $u, v \in \mathcal{X}$ 的任意选择，有：
$$F\left(uu^*, vv^*\right) = |\langle u, v \rangle|. \qquad (3.81)$$

证明。算子 $\sqrt{P} vv^* \sqrt{P}$ 是正半定的且秩至多为 1，这使得其特征值的计算变得直接：
$$\lambda_1\left(\sqrt{P} vv^* \sqrt{P}\right) = \text{Tr}\left(\sqrt{P} vv^* \sqrt{P}\right) = v^* P v \qquad (3.83)$$
和 $\lambda_k\left(\sqrt{P} vv^* \sqrt{P}\right) = 0$ 对于 $k \ge 2$。由此可得：
$$F(P, vv^*) = \text{Tr}\left(\sqrt{\sqrt{P} vv^* \sqrt{P}}\right) = \sqrt{\lambda_1\left(\sqrt{P} vv^* \sqrt{P}\right)} = \sqrt{v^* P v}, \qquad (3.85)$$
正如所述。 $\square$

以下命题代表了另一种情况，其中保真度函数具有简单的公式。这个命题的一个推论，被称为 Winter 的温和测量引理（Gentle Measurement Lemma），在某些情况下很有用。

---
$_2$ 术语“温和测量”反映了这样的观察结果：如果对一个特定状态进行测量，以非常高的概率得到一个特定的结果，那么在获得该结果时，对该状态进行非破坏性的测量只会引起微小的扰动。

## 命题 3.14
设 $\mathcal{X}$ 为一个复欧几里得空间，$P, Q \in \operatorname{Pos}(\mathcal{X})$ 为正半定算子。则有
$$\mathrm{F}(P, Q P Q)=\langle P, Q\rangle. \tag{3.86}$$

**证明**。等式成立：
$$\sqrt{\sqrt{P} Q P Q \sqrt{P}}=\sqrt{(\sqrt{P} Q \sqrt{P})^{2}}=\sqrt{P} Q \sqrt{P}, \tag{3.87}$$
因此
$$\mathrm{F}(P, Q P Q)=\operatorname{Tr}\left(\sqrt{\sqrt{P} Q P Q \sqrt{P}}\right)=\operatorname{Tr}(\sqrt{P} Q \sqrt{P})=\langle P, Q\rangle, \tag{3.88}$$
正如所述。 $\square$

## 推论 3.15 (温特的温和测量引理)
设 $\mathcal{X}$ 为一个复数欧几里得空间，设 $\rho \in \mathrm{D}(\mathcal{X})$ 为一个密度算子，设 $P \in \operatorname{Pos}(\mathcal{X})$ 为一个正半定算子，满足 $P \leq \mathbb{1}_{\mathcal{X}}$ 和 $\langle P, \rho\rangle>0$。它成立
$$\mathrm{F}\left(\rho, \frac{\sqrt{P} \rho \sqrt{P}}{\langle P, \rho\rangle}\right) \geq \sqrt{\langle P, \rho\rangle}. \tag{3.89}$$

**证明**。根据命题 3.14，以及命题 3.12 的陈述 3，有
$$\mathrm{F}\left(\rho, \frac{\sqrt{P} \rho \sqrt{P}}{\langle P, \rho\rangle}\right)=\frac{1}{\sqrt{\langle P, \rho\rangle}} \mathrm{F}(\rho, \sqrt{P} \rho \sqrt{P})=\frac{\langle\sqrt{P}, \rho\rangle}{\sqrt{\langle P, \rho\rangle}}. \tag{3.90}$$
在假设 $0 \leq P \leq \mathbb{1}$ 的情况下，有 $\sqrt{P} \geq P$，因此 $\langle\sqrt{P}, \rho\rangle \geq\langle P, \rho\rangle$，由此推论得出。 $\square$

fidelity 函数的另一个简单但非常实用的性质是，它对于张量积是乘法的。

## 命题 3.16
设 $P_{0}, Q_{0} \in \operatorname{Pos}\left(\mathcal{X}_{0}\right)$ 且 $P_{1}, Q_{1} \in \operatorname{Pos}\left(\mathcal{X}_{1}\right)$ 为正半定算子，其中 $\mathcal{X}_{0}$ 和 $\mathcal{X}_{1}$ 为复欧几里得空间。则有
$$\mathrm{F}\left(P_{0} \otimes P_{1}, Q_{0} \otimes Q_{1}\right)=\mathrm{F}\left(P_{0}, Q_{0}\right) \mathrm{F}\left(P_{1}, Q_{1}\right). \tag{3.91}$$

**证明**。算子的平方根和组合与张量积保持一致，迹范数在张量积下是乘法的，所以
$$
\begin{aligned}
\mathrm{F}(P_0 \otimes P_1, Q_0 \otimes Q_1) &= \left\| \sqrt{P_0 \otimes P_1} \sqrt{Q_0 \otimes Q_1} \right\|_1 \\
&= \left\| \sqrt{P_0} \sqrt{Q_0} \otimes \sqrt{P_1} \sqrt{Q_1} \right\|_1 \\
&= \left\| \sqrt{P_0} \sqrt{Q_0} \right\|_1 \left\| \sqrt{P_1} \sqrt{Q_1} \right\|_1 \\
&= \mathrm{F}(P_0, Q_0) \mathrm{F}(P_1, Q_1),
\end{aligned} \tag{3.92}
$$
正如所述。 $\square$

### 3.2.2 fidelity 函数的替代特征

已知 fidelity 函数的多种替代特征；下面是其中一些替代特征的选择。其中一些特征将有助于建立 fidelity 函数的其他性质，或在本书的其他地方发现其他用途。

#### 块算子特征

首先介绍的 fidelity 函数的替代特征是以下定理给出的。这个特征特别有助于建立 fidelity 函数的相关性质，包括其参数的联合凹性和在通道作用下的单调性，将在本节之后的部分中描述。

## 定理 3.17
设 $\mathcal{X}$ 为一个复欧几里得空间，$P, Q \in \operatorname{Pos}(\mathcal{X})$ 为正半定算子。有以下结论：
$$ \mathrm{F}(P, Q) = \max \left\{ |\operatorname{Tr}(X)| : X \in \operatorname{L}(\mathcal{X}), \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \in \operatorname{Pos}(\mathcal{X} \oplus \mathcal{X}) \right\}. \tag{3.93} $$

以下引理在本书的其他地方也会有其他用途，用于证明定理 3.17。该引理的陈述比当前情况所需的更一般，因为它不要求 $P$ 和 $Q$ 作用于相同的空间，但在证明时没有增加难度。

## 引理 3.18
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$P \in \operatorname{Pos}(\mathcal{X})$ 和 $Q \in \operatorname{Pos}(\mathcal{Y})$ 为正半定算子，$X \in \operatorname{L}(\mathcal{Y}, \mathcal{X})$ 为一个算子。有以下关系：
$$\begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \in \operatorname{Pos}(\mathcal{X} \oplus \mathcal{Y}) \tag{3.94}$$
当且仅当 $X = \sqrt{P} K \sqrt{Q}$ 对于满足 $K \in \operatorname{L}(\mathcal{Y}, \mathcal{X})$ 且 $\|K\| \le 1$ 的某个算子 $K$ 成立。

**证明**。首先假设 $X = \sqrt{P} K \sqrt{Q}$ 对于 $K \in \operatorname{L}(\mathcal{Y}, \mathcal{X})$ 是一个算子且 $\|K\| \le 1$。由此可得 $K K^* \le \mathbb{1}_{\mathcal{X}}$，因此
$$0 \le \begin{pmatrix} \sqrt{P} K \\ \sqrt{Q} \end{pmatrix} \begin{pmatrix} K^* \sqrt{P} & \sqrt{Q} \end{pmatrix} = \begin{pmatrix} \sqrt{P} K K^* \sqrt{P} & X \\ X^* & Q \end{pmatrix} \le \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix}. \tag{3.95}$$
对于逆向推论，假设
$$\begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \in \operatorname{Pos}(\mathcal{X} \oplus \mathcal{Y}), \tag{3.96}$$
并定义
$$K = \sqrt{P^+} X \sqrt{Q^+}. \tag{3.97}$$
将证明 $X = \sqrt{P} K \sqrt{Q}$ 且 $\|K\| \le 1$。首先观察到，对于每个厄米算子 $H \in \operatorname{Herm}(\mathcal{X})$，块算子
$$\begin{pmatrix} H & 0 \\ 0 & \mathbb{1} \end{pmatrix} \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \begin{pmatrix} H & 0 \\ 0 & \mathbb{1} \end{pmatrix} = \begin{pmatrix} H P H & H X \\ X^* H & Q \end{pmatrix} \tag{3.98}$$
是正半定的。特别地，对于 $H = \Pi_{\operatorname{ker}(P)}$ 是 $P$ 的核投影，我们有以下的算子
$$\begin{pmatrix} 0 & \Pi_{\operatorname{ker}(P)} X \\ X^* \Pi_{\operatorname{ker}(P)} & Q \end{pmatrix} \tag{3.99}$$
是正半定的，这意味着 $\Pi_{\operatorname{ker}(P)} X = 0$，因此通过类似的论证，我们可以得到 $X \Pi_{\operatorname{im}(Q)} = X$。因此，我们可以得到
$$\sqrt{P} K \sqrt{Q} = \Pi_{\operatorname{im}(P)} X \Pi_{\operatorname{im}(Q)} = X. \tag{3.100}$$
接下来，注意到
$$\begin{pmatrix} x^* P x & x^* X y \\ y^* X^* x & y^* Q y \end{pmatrix} = \begin{pmatrix} x^* & 0 \\ 0 & y^* \end{pmatrix} \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \begin{pmatrix} x & 0 \\ 0 & y \end{pmatrix} \ge 0 \tag{3.101}$$
对于每个向量选择 $x \in \mathcal{X}$ 和 $y \in \mathcal{Y}$。设定
$$x = \sqrt{P^+}u \text{ 和 } y = \sqrt{Q^+}v \tag{3.102}$$
对于任意选择的单位向量 $u \in \mathcal{X}$ 和 $v \in \mathcal{Y}$，有
$$\begin{pmatrix} 1 & u^*Kv \\ v^*K^*u & 1 \end{pmatrix} \geq \begin{pmatrix} u^* \Pi_{\operatorname{im}(P)} u & u^*Kv \\ v^*K^*u & v^* \Pi_{\operatorname{im}(Q)} v \end{pmatrix} \geq 0 \tag{3.103}$$
因此 $|u^*Kv| \leq 1$。由于这个不等式对于所有单位向量 $u$ 和 $v$ 成立，所以 $\|K\| \leq 1$，符合要求。 $\square$

## 定理 3.17 的证明
根据引理 3.18，方程 (3.93) 右侧的表达式可以写成
$$\max \left\{ \left| \operatorname{Tr}(\sqrt{P}K\sqrt{Q}) \right| : K \in \operatorname{L}(\mathcal{X}), \|K\| \leq 1 \right\}, \tag{3.104}$$
这相当于
$$\max \left\{ \left| \langle K, \sqrt{P}\sqrt{Q} \rangle \right| : K \in \operatorname{L}(\mathcal{X}), \|K\| \leq 1 \right\}. \tag{3.105}$$
通过迹和谱范数的对偶性，如 (1.167) 所示，有
$$ \|\sqrt{P}\sqrt{Q}\|_1 = \mathrm{F}(P, Q), \tag{3.106} $$
这完成了证明。 $\square$

## 注 3.19
对于任意选择的算子 $P, Q \in \operatorname{Pos}(\mathcal{X})$ 和 $X \in \operatorname{L}(\mathcal{X})$，以及一个满足 $|\alpha|=1$ 的复数 $\alpha$，有
$$\begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \in \operatorname{Pos}(\mathcal{X} \oplus \mathcal{X}) \tag{3.107}$$
当且仅当
$$\begin{pmatrix} P & \alpha X \\ \bar{\alpha} X^* & Q \end{pmatrix} \in \operatorname{Pos}(\mathcal{X} \oplus \mathcal{X}). \tag{3.108}$$
这个事实可以从引理 3.18 得出。或者，可以通过以下等式推出 (3.107) 蕴含 (3.108)：
$$\begin{pmatrix} 1 & 0 \\ 0 & \bar{\alpha} \mathbb{1} \end{pmatrix} \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & \alpha \mathbb{1} \end{pmatrix} = \begin{pmatrix} P & \alpha X \\ \bar{\alpha} X^* & Q \end{pmatrix}, \tag{3.109}$$
反向蕴含同样可以通过以下等式得到：
$$\begin{pmatrix} 1 & 0 \\ 0 & \alpha \mathbb{1} \end{pmatrix} \begin{pmatrix} P & \alpha X \\ \bar{\alpha} X^* & Q \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & \bar{\alpha} \mathbb{1} \end{pmatrix} = \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix}. \tag{3.110}$$

对于任意两个正半定算子 $P, Q \in \operatorname{Pos}(\mathcal{X})$，它满足以下表达式：
$$\max \left\{ \Re(\operatorname{Tr}(X)) : X \in \operatorname{L}(\mathcal{X}), \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \in \operatorname{Pos}(\mathcal{X} \oplus \mathcal{X}) \right\}. \tag{3.111}$$
此外，必须存在一个算子 $X \in \operatorname{L}(\mathcal{X})$ 使得
$$\begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \in \operatorname{Pos}(\mathcal{X} \oplus \mathcal{X}) \tag{3.112}$$
且 $\mathrm{F}(P, Q) = \operatorname{Tr}(X)$。

定理 3.17 所建立的 fidelity 函数的特征提供了一个与半定规划的最优值对应的 fidelity $\mathrm{F}(P, Q)$ 的表达式。首先，定义一个映射 $\Phi \in \operatorname{T}(\mathcal{X} \oplus \mathcal{X})$ 为
$$\Phi \begin{pmatrix} X_0 & \cdot \\ \cdot & X_1 \end{pmatrix} = \frac{1}{2} \begin{pmatrix} X_0 & 0 \\ 0 & X_1 \end{pmatrix} \tag{3.113}$$
对于每个 $X_0, X_1 \in \operatorname{L}(\mathcal{X})$，其中的点表示 $\operatorname{L}(\mathcal{X})$ 的元素对该映射的输出没有影响。可以验证该映射 $\Phi$ 是自伴的：$\Phi = \Phi^*$。然后，对于给定的 $P, Q \in \operatorname{Pos}(\mathcal{X})$，定义厄米算符 $A, B \in \operatorname{Herm}(\mathcal{X} \oplus \mathcal{X})$ 为
$$A = \frac{1}{2} \begin{pmatrix} 0 & \mathbb{1} \\ \mathbb{1} & 0 \end{pmatrix} \text{ 和 } B = \frac{1}{2} \begin{pmatrix} P & 0 \\ 0 & Q \end{pmatrix}. \tag{3.114}$$

与半定规划 $(\Phi, A, B)$ 相关的原始问题和对偶问题，在进行了一些简化后，如下所示：

| 原始问题 | 对偶问题 |
| :--- | :--- |
| **最大化:** $\frac{1}{2} \operatorname{Tr}(X) + \frac{1}{2} \operatorname{Tr}(X^*)$ | **最小化:** $\frac{1}{2} \langle P, Y_0 \rangle + \frac{1}{2} \langle Q, Y_1 \rangle$ |
| **受限于:** $\begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \geq 0$, | **受限于:** $\begin{pmatrix} Y_0 & -\mathbb{1} \\ -\mathbb{1} & Y_1 \end{pmatrix} \geq 0$, |
| $X \in \operatorname{L}(\mathcal{X})$. | $Y_0, Y_1 \in \operatorname{Herm}(\mathcal{X})$. |

这个半定规划的最优原始值等于 $\mathrm{F}(P,Q)$，与表达式 (3.111) 一致。

原始问题显然是可行的，因为可以简单地取 $X = 0$ 来获得一个原始可行解。对偶问题是严格可行的：对于任意选择 $Y_0 > \mathbb{1}$ 和 $Y_1 > \mathbb{1}$，有一个算子
$$ \begin{pmatrix} Y_0 & -\mathbb{1} \\ -\mathbb{1} & Y_1 \end{pmatrix} \tag{3.115} $$
是正定的。因此，根据斯莱特定理（定理 1.13），强对偶性成立。

## 阿尔贝蒂定理

鉴于上述关于保真度的半定规划具有强对偶性的性质，其对偶最优解必须等于原始最优解 $\mathrm{F}(P,Q)$。以下定理是这一观察的结果。

## 定理 3.20
设 $\mathcal{X}$ 为复欧几里得空间，$P, Q \in \operatorname{Pos}(\mathcal{X})$ 为正半定算子。则有
$$ \mathrm{F}(P,Q) = \inf \left\{ \frac{1}{2} \langle P, Y \rangle + \frac{1}{2} \langle Q, Y^{-1} \rangle : Y \in \operatorname{Pd}(\mathcal{X}) \right\}. \tag{3.116} $$

**证明**。通过使用引理 3.18，可以轻松验证该分块算子
$$ \begin{pmatrix} Y_0 & -\mathbb{1} \\ -\mathbb{1} & Y_1 \end{pmatrix} \tag{3.117} $$
对于给定的选择 $Y_0, Y_1 \in \operatorname{Herm}(\mathcal{X})$，如果且仅当 $Y_0$ 和 $Y_1$ 都是正定的且满足 $Y_1 \ge Y_0^{-1}$ 时，它是半正定的。因为 $Q$ 是半正定的，所以它满足 $\langle Q, Y_1 \rangle \ge \langle Q, Y_0^{-1} \rangle$，只要 $Y_0 > 0$ 且 $Y_1 \ge Y_0^{-1}$，因此与半定程序相关的对偶问题为从 $P$ 和 $Q$ 定义的 $(\Phi, A, B)$ 等价于最小化
$$ \frac{1}{2} \langle P, Y \rangle + \frac{1}{2} \langle Q, Y^{-1} \rangle \tag{3.118} $$
在所有正定算子 $Y \in \operatorname{Pd}(\mathcal{X})$ 上。由于这个问题的最优解等于 $\mathrm{F}(P,Q)$，所以定理成立。 $\square$

定理3.20暗示了以下推论，它陈述了一个被称为阿尔贝蒂定理的事实。³

### 推论3.21 (阿尔贝蒂定理)
设 $\mathcal{X}$ 为一个复欧几里得空间，且 $P, Q \in \text{Pos}(\mathcal{X})$ 为正半定算子。有
$$\text{F}(P,Q)^2 = \inf \left\{ \langle P, Y \rangle \langle Q, Y^{-1} \rangle : Y \in \text{Pd}(\mathcal{X}) \right\}. \quad (3.119)$$

**证明。** 如果 $P$ 或 $Q$ 中的任何一个为零，那么推论是平凡的，因此可以假设在证明的剩余部分中，$P$ 和 $Q$ 都不为零。

算术几何平均不等式暗示了
$$\frac{1}{2} \langle P, Y \rangle + \frac{1}{2} \langle Q, Y^{-1} \rangle \geq \sqrt{\langle P, Y \rangle \langle Q, Y^{-1} \rangle} \quad (3.120)$$
对于每个算子 $Y \in \text{Pd}(\mathcal{X})$，根据定理3.20，可以得出结论
$$\inf \left\{ \langle P, Y \rangle \langle Q, Y^{-1} \rangle : Y \in \text{Pd}(\mathcal{X}) \right\} \leq \text{F}(P,Q)^2. \quad (3.121)$$

另一方面，对于任意选择的 $Y \in \text{Pd}(\mathcal{X})$，有
$$\sqrt{\langle P, Y \rangle \langle Q, Y^{-1} \rangle} = \sqrt{\langle P, \alpha Y \rangle \langle Q, (\alpha Y)^{-1} \rangle} \quad (3.122)$$
对于每个非零实数 $\alpha \in \mathbb{R}$。特别地，对于
$$\alpha = \sqrt{\frac{\langle Q, Y^{-1} \rangle}{\langle P, Y \rangle}}, \quad (3.123)$$
在选择了 $\langle P, \alpha Y \rangle = \langle Q, (\alpha Y)^{-1} \rangle$ 的情况下，有
$$\begin{aligned} \sqrt{\langle P, Y \rangle \langle Q, Y^{-1} \rangle} &= \sqrt{\langle P, \alpha Y \rangle \langle Q, (\alpha Y)^{-1} \rangle} \\ &= \frac{1}{2} \langle P, \alpha Y \rangle + \frac{1}{2} \langle Q, (\alpha Y)^{-1} \rangle \geq \text{F}(P,Q), \quad (3.124) \end{aligned}$$
因此
$$\inf \left\{ \langle P, Y \rangle \langle Q, Y^{-1} \rangle : Y \in \text{Pd}(\mathcal{X}) \right\} \geq \text{F}(P,Q)^2, \quad (3.125)$$
这完成了证明。 $\square$

> ³ 还可以证明推论3.21蕴含定理3.20，因此这两个事实实际上是等价的。

可以直接证明推论3.21，而不需要使用半定规划对偶性，如下证明所示。

### 推论3.21的另一种证明
首先考虑特殊情况 $P=Q$。在这种情况下，目标是证明
$$\inf \left\{\frac{1}{2}\langle Y, P\rangle+\frac{1}{2}\left\langle Y^{-1}, P\right\rangle: Y \in \operatorname{Pd}(\mathcal{X})\right\}=\operatorname{Tr}(P) . \quad (3.126)$$
由于 $Y = \mathbb{1}$ 是正定的，很明显在(3.126)中的下确界最多为 $\operatorname{Tr}(P)$，因此只需证明
$$\frac{1}{2}\langle Y, P\rangle+\frac{1}{2}\left\langle Y^{-1}, P\right\rangle \geq \operatorname{Tr}(P) \quad (3.127)$$
对于任意选择的 $Y \in \operatorname{Pd}(\mathcal{X})$。由于算子
$$\frac{Y+Y^{-1}}{2}-\mathbb{1}=\frac{1}{2}\left(Y^{\frac{1}{2}}-Y^{-\frac{1}{2}}\right)^{2} \quad (3.128)$$
是一个厄米算子的平方，它必须是半正定的，因此
$$\frac{1}{2}\left\langle Y+Y^{-1}, P\right\rangle \geq\langle\mathbb{1}, P\rangle=\operatorname{Tr}(P) \quad (3.129)$$
对于每个半正定算子 $P$ 都成立。这证明了方程(3.126)成立，从而证明了特殊情况 $P=Q$ 下的结论。

为了证明一般情况，假设 $P$ 和 $Q$ 是正定算子。让
$$R=\sqrt{\sqrt{P} Q \sqrt{P}}, \quad (3.130)$$
并定义一个映射 $\Phi \in \operatorname{CP}(\mathcal{X})$ 为
$$\Phi(X)=R^{-\frac{1}{2}} \sqrt{P} X \sqrt{P} R^{-\frac{1}{2}} \quad (3.131)$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。对于任何正定算子 $Y \in \operatorname{Pd}(\mathcal{X})$，有
$$\langle\Phi(Y), R\rangle=\langle Y, P\rangle \text{ 和 } \langle\Phi(Y)^{-1}, R\rangle=\langle Y^{-1}, Q\rangle, \quad (3.132)$$
因此
$$\inf _{Y \in \operatorname{Pd}(\mathcal{X})} \frac{\langle Y, P\rangle+\left\langle Y^{-1}, Q\right\rangle}{2}=\inf _{Y \in \operatorname{Pd}(\mathcal{X})} \frac{\langle\Phi(Y), R\rangle+\left\langle\Phi(Y)^{-1}, R\right\rangle}{2} . \quad (3.133)$$
观察到，当 $Y$ 遍历所有正定算子时，$\Phi(Y)$ 同样遍历所有正定算子，我们有
$$\inf_{Y \in \text{Pd}(\mathcal{X})} \frac{\langle Y, P \rangle + \langle Y^{-1}, Q \rangle}{2} = \text{Tr}(R) = F(P, Q) \quad (3.134)$$
通过证明初始部分的特殊情况得出。

最后，在 $P, Q \in \text{Pos}(\mathcal{X})$ 可能不可逆的最一般情况下，该定理由连续性论证得出。更详细地说，对于每个正实数 $\varepsilon > 0$，对于每个选择的 $Y \in \text{Pd}(\mathcal{X})$，我们有
$$\frac{1}{2} \langle Y, P \rangle + \frac{1}{2} \langle Y^{-1}, Q \rangle \leq \frac{1}{2} \langle Y, P + \varepsilon \mathbb{1} \rangle + \frac{1}{2} \langle Y^{-1}, Q + \varepsilon \mathbb{1} \rangle \quad (3.135)$$
取所有正定算子 $Y \in \text{Pd}(\mathcal{X})$ 的下确界，得到不等式
$$\inf_{Y \in \text{Pd}(\mathcal{X})} \frac{\langle Y, P \rangle + \langle Y^{-1}, Q \rangle}{2} \leq F(P + \varepsilon \mathbb{1}, Q + \varepsilon \mathbb{1}), \quad (3.136)$$
这是因为 $P + \varepsilon \mathbb{1}$ 和 $Q + \varepsilon \mathbb{1}$ 必定是正定的。由于这个不等式对于所有 $\varepsilon > 0$ 成立，根据保真度（fidelity）函数的连续性可知
$$\inf_{Y \in \text{Pd}(\mathcal{X})} \frac{\langle Y, P \rangle + \langle Y^{-1}, Q \rangle}{2} \leq F(P, Q). \quad (3.137)$$

另一方面，对于每个选择的 $Y \in \text{Pd}(\mathcal{X})$，有
$$\frac{1}{2} \langle Y, P + \varepsilon \mathbb{1} \rangle + \frac{1}{2} \langle Y^{-1}, Q + \varepsilon \mathbb{1} \rangle \geq F(P + \varepsilon \mathbb{1}, Q + \varepsilon \mathbb{1}) \quad (3.138)$$
对于所有 $\varepsilon > 0$ 成立。由于该不等式两边的表达式关于 $\varepsilon$ 连续，令 $\varepsilon \to 0$ 得到
$$\frac{1}{2} \langle Y, P \rangle + \frac{1}{2} \langle Y^{-1}, Q \rangle \geq F(P, Q) \quad (3.139)$$
对于所有 $Y \in \text{Pd}(\mathcal{X})$ 成立，因此
$$\inf_{Y \in \text{Pd}(\mathcal{X})} \frac{\langle Y, P \rangle + \langle Y^{-1}, Q \rangle}{2} \geq F(P, Q), \quad (3.140)$$
证明完成。 $\square$

## 乌尔曼定理

乌尔曼定理建立了保真度函数与纯化态（或更一般地，正半定算子）概念之间的联系，为量子信息理论中的保真度函数提供了一个特征。接下来将使用以下基本引理证明该定理。

### 引理 3.22
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间, $A, B \in \mathrm{L}(\mathcal{Y}, \mathcal{X})$ 为算子。有
$$\mathrm{F}\left(A A^{*}, B B^{*}\right)=\left\|A^{*} B\right\|_{1} . \quad (3.141)$$

**证明。** 利用极分解，可以写成
$$A=P U \quad \text{and} \quad B=Q V, \quad (3.142)$$
其中 $P, Q \in \operatorname{Pos}(\mathcal{X})$ 为正半定算子, $U, V \in \mathrm{U}(\mathcal{Y}, \mathcal{X})$ 为等距算子。将保真度函数的定义应用于追踪范数的酉不变性，可以得到
$$\mathrm{F}\left(A A^{*}, B B^{*}\right)=\mathrm{F}\left(P^{2}, Q^{2}\right)=\|P Q\|_{1}=\left\|U P Q V^{*}\right\|_{1}=\left\|A^{*} B\right\|_{1}, \quad (3.143)$$
如所需。 $\square$

### 定理 3.23（乌尔曼定理）
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间, 设 $P, Q \in \operatorname{Pos}(\mathcal{X})$ 为秩不超过 $\operatorname{dim}(\mathcal{Y})$ 的正半定算子, 设 $u \in \mathcal{X} \otimes \mathcal{Y}$ 满足 $\operatorname{Tr}_{\mathcal{Y}}\left(u u^{*}\right)=P$。则有
$$\mathrm{F}(P, Q)=\max \left\{|\langle u, v\rangle|: v \in \mathcal{X} \otimes \mathcal{Y}, \operatorname{Tr}_{\mathcal{Y}}\left(v v^{*}\right)=Q\right\} . \quad (3.144)$$

**证明。** 设 $A \in \mathrm{L}(\mathcal{Y}, \mathcal{X})$ 为使 $u=\operatorname{vec}(A)$ 的算子, 设 $w \in \mathcal{X} \otimes \mathcal{Y}$ 为满足 $Q=\operatorname{Tr}_{\mathcal{Y}}(w w^{*})$ 的向量, 设 $B \in \mathrm{L}(\mathcal{Y}, \mathcal{X})$ 为使 $w=\operatorname{vec}(B)$ 的算子。根据纯化的等价性（定理 2.11），得到
$$\begin{aligned} \max \{|\langle u, v\rangle| &: v \in \mathcal{X} \otimes \mathcal{Y}, \operatorname{Tr}_{\mathcal{Y}}\left(v v^{*}\right)=Q\} \\ &= \max \{|\langle u,(1_{\mathcal{X}} \otimes U) w\rangle| : U \in \mathrm{U}(\mathcal{Y})\} \\ &= \max \{|\langle A, B U^{\intercal}\rangle| : U \in \mathrm{U}(\mathcal{Y})\} \\ &= \max \{|\langle\bar{U}, A^{*} B\rangle| : U \in \mathrm{U}(\mathcal{Y})\} \\ &= \|A^{*} B\|_{1}. \end{aligned} \quad (3.145)$$
根据引理3.22, 它成立
$$\left\|A^{*} B\right\|_{1}=\mathrm{F}\left(A A^{*}, B B^{*}\right)=\mathrm{F}(P, Q), \quad (3.146)$$
这完成了证明。 $\square$

在本章后面使用以下推论会更方便，这本质上是引理3.22的重新表述。

### 推论3.24
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$u, v \in \mathcal{X} \otimes \mathcal{Y}$ 为向量。它成立
$$\mathrm{F}\left(\operatorname{Tr}_{\mathcal{Y}}\left(u u^{*}\right), \operatorname{Tr}_{\mathcal{Y}}\left(v v^{*}\right)\right)=\left\|\operatorname{Tr}_{\mathcal{X}}\left(v u^{*}\right)\right\|_{1} . \quad (3.147)$$

**注 3.25。** 注意到(3.147)左边的偏迹是在空间 $\mathcal{Y}$ 上取的，而右边的偏迹是在空间 $\mathcal{X}$ 上取的。

**推论 3.24 的证明。** 设 $A, B \in \mathrm{L}(\mathcal{Y}, \mathcal{X})$ 是满足 $u=\operatorname{vec}(A)$ 和 $v=\operatorname{vec}(B)$ 的算子。根据引理 3.22，有
$$\mathrm{F}(\operatorname{Tr}_{\mathcal{Y}}(uu^*), \operatorname{Tr}_{\mathcal{Y}}(vv^*)) = \mathrm{F}(A A^*, B B^*) = \|A^* B\|_1 = \|(A^* B)^{\top}\|_1 = \|\operatorname{Tr}_{\mathcal{X}}(v u^*)\|_1 \quad (3.148)$$
如所需。 $\square$

## Bhattacharyya 系数的特征

本节将描述的最后一个关于保真度函数的特征是基于一种称为 Bhattacharyya 系数的量。对于任意字母表 $\Sigma$，对于具有非负实数元素的向量 $u, v \in[0, \infty)^{\Sigma}$，Bhattacharyya 系数 $\mathrm{B}(u, v)$ 定义为
$$\mathrm{B}(u, v)=\sum_{a \in \Sigma} \sqrt{u(a)} \sqrt{v(a)} . \quad (3.149)$$
巴塔查里亚系数以一种直接的方式与交换算子之间的保真度相关，如下命题所述。

### 命题3.26
设 $\mathcal{X}$ 为一个复欧几里得空间，$P, Q \in \operatorname{Pos}(\mathcal{X})$ 为正半定算子，满足 $[P, Q]=0$。则有
$$\mathrm{F}(P, Q)=\mathrm{B}(\lambda(P), \lambda(Q)) . \quad (3.150)$$

证明. 设 $n = \dim(\mathcal{X})$。鉴于 $P$ 和 $Q$ 是可交换的，并且是正半定（因此是正规）算子，定理 1.5 暗示着必须存在一个正交基 $\{x_1, \dots, x_n\}$ 属于 $\mathcal{X}$，使得

$$ P = \sum_{k=1}^n \lambda_k(P) x_k x_k^* \quad \text{和} \quad Q = \sum_{k=1}^n \lambda_k(Q) x_k x_k^*. \quad (3.151) $$

因此成立

$$ \sqrt{P} \sqrt{Q} = \sum_{k=1}^n \sqrt{\lambda_k(P)} \sqrt{\lambda_k(Q)} x_k x_k^*, \quad (3.152) $$

以便

$$ F(P, Q) = \left\| \sqrt{P} \sqrt{Q} \right\|_1 = \sum_{k=1}^n \sqrt{\lambda_k(P)} \sqrt{\lambda_k(Q)} = B(\lambda(P), \lambda(Q)), \quad (3.153) $$

如所需。 $\square$

存在着一个更有趣的关联，它涉及到从任意一对状态生成的测量统计和巴氏系数之间的关系。在解释这个关联时，以下符号是有帮助的：对于一个测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 和正半定算子 $P, Q \in \text{Pos}(\mathcal{X})$，定义 $B(P, Q | \mu)$ 为：

$$ B(P, Q | \mu) = \sum_{a \in \Sigma} \sqrt{\langle \mu(a), P \rangle} \sqrt{\langle \mu(a), Q \rangle}. \quad (3.154) $$

等价地，

$$ B(P, Q | \mu) = B(u, v) \quad (3.155) $$

对于 $u, v \in [0, \infty)^\Sigma$ 定义为向量

$$ u(a) = \langle \mu(a), P \rangle \quad \text{和} \quad v(a) = \langle \mu(a), Q \rangle \quad (3.156) $$

对于每个 $a \in \Sigma$。

**定理 3.27.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\Sigma$ 为一个字母表，且 $P, Q \in \text{Pos}(\mathcal{X})$ 为正半定算子。对于每个测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$ 的选择，有

$$ F(P, Q) \leq B(P, Q | \mu). \quad (3.157) $$

此外，如果 $|\Sigma| \geq \dim(\mathcal{X})$ 成立，则存在一种测量 $\mu : \Sigma \to \text{Pos}(\mathcal{X})$，使得等式在 (3.157) 中成立。

证明。首先假设 $\mu: \Sigma \to \operatorname{Pos}(\mathcal{X})$ 是任意的测量，并且让 $U \in \mathrm{U}(\mathcal{X})$ 是满足以下条件的一个酉算符：

$$ F(P, Q) = \|\sqrt{P} \sqrt{Q}\|_1 = \langle U, \sqrt{P} \sqrt{Q} \rangle. \quad (3.158) $$

通过三角不等式和柯西-施瓦茨不等式，可以得到

$$ \begin{aligned} F(P, Q) & = \langle U, \sqrt{P} \sqrt{Q} \rangle = \sum_{a \in \Sigma} \langle U, \sqrt{P} \mu(a) \sqrt{Q} \rangle \\ & \leq \sum_{a \in \Sigma} \left| \left\langle \sqrt{\mu(a)} \sqrt{P} U, \sqrt{\mu(a)} \sqrt{Q} \right\rangle \right| \\ & \leq \sum_{a \in \Sigma} \sqrt{\langle \mu(a), P \rangle} \sqrt{\langle \mu(a), Q \rangle} = B(P, Q \mid \mu). \end{aligned} \quad (3.159) $$

接下来，将在假设 $|\Sigma| \geq \dim(\mathcal{X})$ 的条件下证明，存在一个测量 $\mu: \Sigma \to \operatorname{Pos}(\mathcal{X})$ 使得 $F(P, Q) = B(P, Q \mid \mu)$。只需证明存在一个测量 $\mu: \{1, \dots, n\} \to \operatorname{Pos}(\mathcal{X})$ 使得 $F(P, Q) = B(P, Q \mid \mu)$，其中 $n = \dim(\mathcal{X})$。

首先考虑 $P$ 可逆的情况。定义

$$ R = P^{-\frac{1}{2}}(\sqrt{P} Q \sqrt{P})^{\frac{1}{2}} P^{-\frac{1}{2}}, \quad (3.160) $$

并且让

$$ R = \sum_{k=1}^n \lambda_k(R) u_k u_k^* \quad (3.161) $$

成为 $R$ 的谱分解。可以验证 $Q = RPR$，由此可得

$$ \begin{aligned} & \sum_{k=1}^n \sqrt{\langle u_k u_k^*, P \rangle} \sqrt{\langle u_k u_k^*, Q \rangle} = \sum_{k=1}^n \sqrt{\langle u_k u_k^*, P \rangle} \sqrt{\langle u_k u_k^*, RPR \rangle} \\ & \quad = \sum_{k=1}^n \lambda_k(R) \langle u_k u_k^*, P \rangle = \langle R, P \rangle = \operatorname{Tr} \left( \sqrt{\sqrt{P} Q \sqrt{P}} \right) = F(P, Q). \end{aligned} \quad (3.162) $$

由以下定义的测量 $\mu: \{1, \dots, n\} \to \operatorname{Pos}(\mathcal{X})$

$$ \mu(k) = u_k u_k^* \quad (3.163) $$

对于每个 $k \in \{1, \dots, n\}$，因此满足 $F(P, Q) = B(P, Q \mid \mu)$。

最后，将考虑 $r = \text{秩}(P) < n$ 的情况。$\Pi = \Pi_{\text{im}(P)}$ 表示对 $P$ 的值域的投影。通过将注意力限制在这个子空间上，可以看出上面的论证暗示了存在一个正交基 $\{u_1, \dots, u_r\}$ 使得 $\text{im}(P)$ 满足

$$ F(P, \Pi Q \Pi) = \sum_{k=1}^r \sqrt{\langle u_k u_k^*, P \rangle} \sqrt{\langle u_k u_k^*, \Pi Q \Pi \rangle}. \quad (3.164) $$

设 $\{u_1, \dots, u_n\}$ 是 $\mathcal{X}$ 的任意正交基，通过补充正交集合 $\{u_1, \dots, u_r\}$ 得到对于 $k > r$，有 $\langle u_k u_k^*, P \rangle = 0$。由于 $\langle u_k u_k^*, \Pi Q \Pi \rangle = \langle u_k u_k^*, Q \rangle$ 对于 $k \le r$ 成立，因此

$$ \begin{aligned} & \sum_{k=1}^n \sqrt{\langle u_k u_k^*, P \rangle} \sqrt{\langle u_k u_k^*, Q \rangle} \\ & = \sum_{k=1}^r \sqrt{\langle u_k u_k^*, P \rangle} \sqrt{\langle u_k u_k^*, \Pi Q \Pi \rangle} = F(P, \Pi Q \Pi) = F(P, Q), \end{aligned} \quad (3.165) $$

最后的等式由命题 3.12 的陈述 4 得到。再次强调，对于每个 $k \in \{1, \dots, n\}$，由 (3.163) 定义的测量 $\mu: \{1, \dots, n\} \to \text{Pos}(\mathcal{X})$ 满足 $F(P, Q) = B(P, Q \mid \mu)$，这完成了证明。 $\square$

## 3.2.3 进一步的 fidelity 函数性质

通过在 3.2.2 节中提出的替代特征，可以建立 fidelity 函数的各种性质。

### 在通道作用下的联合凹性和单调性

下一个定理可以使用 fidelity 函数的块算子特征（定理 3.17）来证明。作为该定理的推论，可以得出 fidelity 函数在其参数中是联合凹的。

**定理 3.28.** 设 $P_0, P_1, Q_0, Q_1 \in \text{Pos}(\mathcal{X})$ 为正半定算子，其中 $\mathcal{X}$ 为复欧几里得空间。有

$$ F(P_0 + P_1, Q_0 + Q_1) \ge F(P_0, Q_0) + F(P_1, Q_1). \quad (3.166) $$

证明。根据定理 3.17（连同备注 3.19），可以选择算子 $X_0, X_1 \in L(\mathcal{X})$ 使得块算子

$$ \begin{pmatrix} P_0 & X_0 \\ X_0^* & Q_0 \end{pmatrix} \quad \text{和} \quad \begin{pmatrix} P_1 & X_1 \\ X_1^* & Q_1 \end{pmatrix} \quad (3.167) $$

都是正半定的，并且满足

$$ \text{Tr}(X_0) = F(P_0, Q_0) \quad \text{和} \quad \text{Tr}(X_1) = F(P_1, Q_1). \quad (3.168) $$

两个正半定算子的和是正半定的，因此

$$ \begin{pmatrix} P_0 + P_1 & X_0 + X_1 \\ (X_0 + X_1)^* & Q_0 + Q_1 \end{pmatrix} = \begin{pmatrix} P_0 & X_0 \\ X_0^* & Q_0 \end{pmatrix} + \begin{pmatrix} P_1 & X_1 \\ X_1^* & Q_1 \end{pmatrix} \quad (3.169) $$

是正半定的。再次应用定理 3.17，可以得到

$$ F(P_0 + P_1, Q_0 + Q_1) \ge |\text{Tr}(X_0 + X_1)| = F(P_0, Q_0) + F(P_1, Q_1), \quad (3.170) $$

如所需。 $\square$

**推论 3.29 (fidelity 函数的联合凹性).** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\rho_0, \rho_1, \sigma_0, \sigma_1 \in D(\mathcal{X})$ 是密度算子，让 $\lambda \in [0, 1].$ 有以下关系：

$$ F(\lambda \rho_0 + (1 - \lambda) \rho_1, \lambda \sigma_0 + (1 - \lambda) \sigma_1) \ge \lambda F(\rho_0, \sigma_0) + (1 - \lambda) F(\rho_1, \sigma_1). \quad (3.171) $$

证明。根据定理 3.28，再加上命题 3.12 的陈述，我们有

$$ \begin{aligned} F(\lambda \rho_0 + (1 - \lambda) \rho_1, \lambda \sigma_0 + (1 - \lambda) \sigma_1) & \ge F(\lambda \rho_0, \lambda \sigma_0) + F((1 - \lambda) \rho_1, (1 - \lambda) \sigma_1) \\ & = \lambda F(\rho_0, \sigma_0) + (1 - \lambda) F(\rho_1, \sigma_1), \end{aligned} \quad (3.172) $$

正如所述。 $\square$

fidelity 函数的联合凹性意味着 fidelity 函数在每个参数上都是凹的：

$$ F(\lambda \rho_0 + (1 - \lambda) \rho_1, \sigma) \ge \lambda F(\rho_0, \sigma) + (1 - \lambda) F(\rho_1, \sigma) \quad (3.173) $$

对于所有的 $\rho_0, \rho_1, \sigma \in D(\mathcal{X})$ 和 $\lambda \in [0, 1]$，以及对于第二个参数而不是第一个参数的凹性也是类似的。

在通道作用下，fidelity 函数的单调性是另一个可以使用块算子特征来建立的基本性质。

**定理 3.30.** 让 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，让 $P, Q \in \text{Pos}(\mathcal{X})$，以及让 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 是一个通道。成立：

$$ F(P, Q) \le F(\Phi(P), \Phi(Q)). \quad (3.174) $$

证明。根据定理 3.17，可以选择 $X \in \text{L}(\mathcal{X})$ 使得

$$ \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \quad (3.175) $$

是正半定的，并且满足 $|\text{Tr}(X)| = F(P, Q)$。由于 $\Phi$ 是完全正的，所以块算子

$$ \begin{pmatrix} \Phi(P) & \Phi(X) \\ \Phi(X)^* & \Phi(Q) \end{pmatrix} \quad (3.176) $$

也是正半定的。再次引用定理 3.17，并利用 $\Phi$ 是保迹的事实，可以得出

$$ F(\Phi(P), \Phi(Q)) \ge |\text{Tr}(\Phi(X))| = |\text{Tr}(X)| = F(P, Q), \quad (3.177) $$

如所需。 $\square$

### 算子扩展之间的保真度

假设对于给定的复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，有 $P_0, P_1 \in \text{Pos}(\mathcal{X})$ 是正半定算子，$Q_0 \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 是扩展了 $P_0$ 的正半定算子，即 $\text{Tr}_{\mathcal{Y}}(Q_0) = P_0$。对于每个满足 $\text{Tr}_{\mathcal{Y}}(Q_1) = P_1$ 的算子 $Q_1 \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$，根据定理 3.30，可以得出

$$ F(Q_0, Q_1) \le F(\text{Tr}_{\mathcal{Y}}(Q_0), \text{Tr}_{\mathcal{Y}}(Q_1)) = F(P_0, P_1). \quad (3.178) $$

在某些情况下，考虑 fidelity $F(Q_0, Q_1)$ 可能取得的最大值是很自然的，对于所有扩展 $P_1$ 的算子 $Q_1 \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$。正如下面的定理所证明的那样，这个最大值必然等于 $F(P_0, P_1)$，不论 $Q_0$ 的选择如何。

**定理 3.31.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，设 $P_0, P_1 \in \text{Pos}(\mathcal{X})$ 是正半定算子，设 $Q_0 \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 满足 $\text{Tr}_{\mathcal{Y}}(Q_0) = P_0$。则有

$$ \max \left\{ F(Q_0, Q_1) : Q_1 \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y}), \text{Tr}_{\mathcal{Y}}(Q_1) = P_1 \right\} = F(P_0, P_1). \quad (3.179) $$

证明。设 $\mathcal{Z}$ 为一个复欧几里得空间，其维度为 $\dim(\mathcal{Z}) = \dim(\mathcal{X} \otimes \mathcal{Y})$，并选择任意满足条件的向量 $u_0 \in \mathcal{X} \otimes \mathcal{Y} \otimes \mathcal{Z}$

$$ \text{Tr}_{\mathcal{Z}}(u_0 u_0^*) = Q_0. \quad (3.180) $$

由于 $Q_0$ 是 $P_0$ 的扩展，因此

$$ \text{Tr}_{\mathcal{Y} \otimes \mathcal{Z}}(u_0 u_0^*) = P_0. \quad (3.181) $$

根据 Uhlmann 定理（定理 3.23），存在一个向量 $u_1 \in \mathcal{X} \otimes \mathcal{Y} \otimes \mathcal{Z}$ 使得

$$ \text{Tr}_{\mathcal{Y} \otimes \mathcal{Z}}(u_1 u_1^*) = P_1 \quad \text{且} \quad |\langle u_0, u_1 \rangle| = F(P_0, P_1). \quad (3.182) $$

通过设置

$$ Q_1 = \text{Tr}_{\mathcal{Z}}(u_1 u_1^*) \quad (3.183) $$

并应用定理 3.30（对于通道是对 $\mathcal{Z}$ 的部分迹），可以得到

$$ \begin{aligned} F(Q_0, Q_1) & = F(\text{Tr}_{\mathcal{Z}}(u_0 u_0^*), \text{Tr}_{\mathcal{Z}}(u_1 u_1^*)) \\ & \geq F(u_0 u_0^*, u_1 u_1^*) = |\langle u_0, u_1 \rangle| = F(P_0, P_1). \end{aligned} \quad (3.184) $$

这证明了 (3.179) 的最大值至少在 $F(P_0, P_1)$ 处。根据 (3.178)，最大值至多在 $F(P_0, P_1)$ 处，因此证明完成。 $\square$

### 关于保真度的平方和关系

下一个定理陈述了两个固定状态之间的保真度与这两个状态及第三个状态的平方保真度之和之间的有用关系。

**定理 3.32.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\rho_0, \rho_1 \in D(\mathcal{X})$ 为密度算子。则有

$$ \max_{\sigma \in D(\mathcal{X})} (F(\rho_0, \sigma)^2 + F(\rho_1, \sigma)^2) = 1 + F(\rho_0, \rho_1). \quad (3.185) $$

证明。证明将利用以下事实：对于任意两个单位向量 $u_0$ 和 $u_1$，从任意复欧几里得空间中选择，存在一个简单的闭式表达式来计算与这些向量对应的秩一投影之和的最大特征值：

$$\lambda_1(u_0 u_0^* + u_1 u_1^*) = 1 + |\langle u_0, u_1 \rangle| . \tag{3.186}$$

证明分为两个步骤，两个步骤都将表达式 (3.186) 与 Uhlmann 定理（定理 3.23）结合起来。第一步证明了存在一个密度算子 $\sigma \in \text{D}(\mathcal{X})$，使得

$$\text{F}(\rho_0, \sigma)^2 + \text{F}(\rho_1, \sigma)^2 \geq 1 + \text{F}(\rho_0, \rho_1) . \tag{3.187}$$

设 $\mathcal{Y}$ 是一个维度为 $\dim(\mathcal{Y}) = \dim(\mathcal{X})$ 的空间，$u_0, u_1 \in \mathcal{X} \otimes \mathcal{Y}$ 是满足以下方程的向量：

$$\begin{aligned} \text{Tr}_{\mathcal{Y}}(u_0 u_0^*) &= \rho_0, \\ \text{Tr}_{\mathcal{Y}}(u_1 u_1^*) &= \rho_1, \\ |\langle u_0, u_1 \rangle| &= \text{F}(\rho_0, \rho_1) . \end{aligned} \tag{3.188}$$

这样的向量选择存在是由 Uhlmann 定理得出的。

设 $v \in \mathcal{X} \otimes \mathcal{Y}$ 是算子 $u_0 u_0^* + u_1 u_1^*$ 对应于最大特征值的单位特征向量，因此

$$v^*(u_0 u_0^* + u_1 u_1^*) v = 1 + |\langle u_0, u_1 \rangle|, \tag{3.189}$$

并且令

$$\sigma = \text{Tr}_{\mathcal{Y}}(v v^*) . \tag{3.190}$$

再次使用 Uhlmann 定理，得到

$$\text{F}(\rho_0, \sigma) \geq |\langle u_0, v \rangle| \quad \text{且} \quad \text{F}(\rho_1, \sigma) \geq |\langle u_1, v \rangle|, \tag{3.191}$$

于是

$$\begin{aligned} \text{F}(\rho_0, \sigma)^2 + \text{F}(\rho_1, \sigma)^2 &\geq |\langle u_0, v \rangle|^2 + |\langle u_1, v \rangle|^2 \\ &= v^*(u_0 u_0^* + u_1 u_1^*) v \\ &= 1 + |\langle u_0, u_1 \rangle| = 1 + \text{F}(\rho_0, \rho_1), \end{aligned} \tag{3.192}$$

这证明了所需的不等式。

证明的第二步是证明不等式

$$\text{F}(\rho_0, \sigma)^2 + \text{F}(\rho_1, \sigma)^2 \leq 1 + \text{F}(\rho_0, \rho_1) \tag{3.193}$$

对于每个 $\sigma \in \text{D}(\mathcal{X})$ 都成立。同样，让 $\mathcal{Y}$ 是一个复欧几里得空间，$\dim(\mathcal{Y}) = \dim(\mathcal{X})$，任意选择 $\sigma \in \text{D}(\mathcal{X})$，并选择满足条件的任意单位向量 $v \in \mathcal{X} \otimes \mathcal{Y}$：

$$\text{Tr}_{\mathcal{Y}}(vv^*) = \sigma. \tag{3.194}$$

同时，让 $u_0, u_1 \in \mathcal{X} \otimes \mathcal{Y}$ 成为满足以下方程的单位向量：

$$\begin{aligned} \text{Tr}_{\mathcal{Y}}(u_0u_0^*) &= \rho_0, \\ \text{Tr}_{\mathcal{Y}}(u_1u_1^*) &= \rho_1, \\ |\langle u_0, v \rangle| &= \text{F}(\rho_0, \sigma), \\ |\langle u_1, v \rangle| &= \text{F}(\rho_1, \sigma). \end{aligned} \tag{3.195}$$

正如证明的第一步，这样的向量的存在性是由 Uhlmann 定理隐含的。由于 $v$ 是一个单位向量，它满足

$$\begin{aligned} v^*(u_0u_0^* + u_1u_1^*)v &\le \lambda_1(u_0u_0^* + u_1u_1^*) \\ &= 1 + |\langle u_0, u_1 \rangle| \le 1 + \text{F}(\rho_0, \rho_1), \end{aligned} \tag{3.196}$$

最后一个不等式再次是由 Uhlmann 定理隐含的。因此，有

$$\text{F}(\rho_0, \sigma)^2 + \text{F}(\rho_1, \sigma)^2 = v^*(u_0u_0^* + u_1u_1^*)v \le 1 + \text{F}(\rho_0, \rho_1), \tag{3.197}$$

如所需。 $\square$

## 完全正态映射的输入和输出之间的保真度

关于量子信息的存储和传输，恒等映射代表了一个理想的量子通道，因为这个通道对其作用的量子态没有干扰。因此，可能希望测量给定形式的通道与恒等通道 $\mathbb{1}_{\text{L}(\mathcal{X})}$ 之间的相似性。

在与量子源编码相关的情况下（将在第 5.3.2 节中讨论），这种比较的一个设置出现了。在这里，我们对于给定通道 $\Phi \in \text{C}(\mathcal{X})$ 的输入和输出状态之间的保真度感兴趣，假设该通道作用于一个状态 $\sigma \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$，该状态扩展了一个已知固定状态 $\rho \in \text{D}(\mathcal{X})$。映射保真度由以下定义指定，代表了当 $\sigma$ 被视为状态 $\rho$ 的纯化时的情况。

### 定义 3.33
设 $\mathcal{X}$ 为复欧几里得空间，设 $\Phi \in \text{CP}(\mathcal{X})$ 为完全正映射，设 $P \in \text{Pos}(\mathcal{X})$ 为正半定算子。$\Phi$ 相对于 $P$ 的映射保真度定义为

$$\text{F}(\Phi, P) = \text{F}\left(uu^*, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})})(uu^*)\right) \tag{3.198}$$

对于 $u = \text{vec}(\sqrt{P})$。

当 $\Phi$ 是一个通道且 $P = \rho$ 是一个密度算子时，映射保真度也被称为通道保真度。（在这种情况下，它也常被称为纠缠保真度，尽管这个术语在本书中不会使用。）从任何映射 $\Phi$ 的 Kraus 表示到映射保真度 $\text{F}(\Phi, P)$ 的显式公式如下所示。

### 命题 3.34
设 $\mathcal{X}$ 是一个复欧几里得空间，$\Phi \in \text{CP}(\mathcal{X})$ 是一个完全正映射，并假设 $\Phi$ 的 Kraus 表示如下：

$$\Phi(X) = \sum_{a \in \Sigma} A_a X A_a^* \tag{3.199}$$

对于所有的 $X \in \text{L}(\mathcal{X})$，其中 $\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X})$ 是一个由某个字母表 $\Sigma$ 索引的算子集合。对于每个算子 $P \in \text{Pos}(\mathcal{X})$，有

$$\text{F}(\Phi, P) = \sqrt{\sum_{a \in \Sigma} |\langle P, A_a \rangle|^2} . \tag{3.200}$$

证明。使用命题 3.13，可以计算表达式 (3.198) 以获得

$$\begin{aligned} \text{F}(\Phi, P) &= \sqrt{\sum_{a \in \Sigma} \left| \text{vec}(\sqrt{P})^* (A_a \otimes \mathbb{1}_{\mathcal{X}}) \text{vec}(\sqrt{P}) \right|^2} \\ &= \sqrt{\sum_{a \in \Sigma} | \langle \sqrt{P}, A_a \sqrt{P} \rangle |^2} = \sqrt{\sum_{a \in \Sigma} | \langle P, A_a \rangle |^2} \end{aligned} \tag{3.201}$$

如所需。 $\square$

正如下一个命题所暗示的，在映射保真度的定义中采用纯化 $u = \text{vec}(\sqrt{P})$ 代表了最坏情况的情景。也就是说，对于扩展了一个已知固定状态 $\rho \in \text{D}(\mathcal{X})$ 的任意状态 $\sigma \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$，其保真度

$$\text{F} \left( \sigma, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(\sigma) \right) \tag{3.202}$$

不能小于映射保真度 $\text{F}(\Phi, \rho)$。

### 命题 3.35
设 $\mathcal{X}$ 为一个复欧几里得空间，设 $\Phi \in \text{CP}(\mathcal{X})$ 为一个完全正映射，设 $\mathbf{P} \in \text{Pos}(\mathcal{X})$ 为一个正半定算子。进一步假设 $\mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间，$u \in \mathcal{X} \otimes \mathcal{Y}$ 是一个满足 $\text{Tr}_{\mathcal{Y}}(uu^*) = \mathbf{P}$ 的向量，$Q \in \text{Pos}(\mathcal{X} \otimes \mathcal{Z})$ 是一个满足 $\text{Tr}_{\mathcal{Z}}(Q) = \mathbf{P}$ 的算子。有

$$\text{F}(Q, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(Q)) \geq \text{F}(uu^*, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(uu^*)). \tag{3.203}$$

证明。根据命题 2.29，必然存在一个信道 $\Psi \in \text{C}(\mathcal{Y}, \mathcal{Z})$ 使得

$$(\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \Psi)(uu^*) = Q. \tag{3.204}$$

根据定理 3.30，有

$$\begin{aligned} \text{F}(uu^*, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(uu^*)) &\leq \text{F}((\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \Psi)(uu^*), (\Phi \otimes \Psi)(uu^*)) \\ &= \text{F}(Q, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(Q)), \end{aligned} \tag{3.205}$$

证明完成。 $\square$

从这个命题中也可以看出，在定义 3.33 中使用任何其他的纯化代替 $u = \text{vec}(\sqrt{P})$ 都会得到完全相同的结果。

## Fuchs–van de Graaf 不等式

在本节中，要建立的是保真度（fidelity）函数与量子态之间迹距离（trace distance）的关系。这是一个重要的关系，因为它允许在给定一对态的情况下，将更具操作性的迹距离与通常更具分析稳健性的保真度函数进行近似转换。

### 定理 3.36 (Fuchs–van de Graaf 不等式)
设 $\mathcal{X}$ 为复欧几里得空间，$\rho, \sigma \in \text{D}(\mathcal{X})$ 为密度算子。有

$$1 - \frac{1}{2} \|\rho - \sigma\|_1 \leq \text{F}(\rho, \sigma) \leq \sqrt{1 - \frac{1}{4} \|\rho - \sigma\|_1^2}. \tag{3.206}$$

等价地，

$$2 - 2\text{F}(\rho, \sigma) \leq \|\rho - \sigma\|_1 \leq 2 \sqrt{1 - \text{F}(\rho, \sigma)^2}. \tag{3.207}$$

证明。式 (3.207) 中的两个不等式将分别被证明。首先证明第一个。根据定理 3.27，存在一个字母表 $\Sigma$ 和一个测量 $\mu : \Sigma \rightarrow \text{Pos}(\mathcal{X})$，使得

$$\text{F}(\rho, \sigma) = \text{B}(\rho, \sigma \mid \mu) . \tag{3.208}$$

固定这样的测量，并定义概率向量 $p, q \in \mathcal{P}(\Sigma)$ 为

$$p(a) = \langle \mu(a), \rho \rangle \quad \text{和} \quad q(a) = \langle \mu(a), \sigma \rangle \tag{3.209}$$

对于每个 $a \in \Sigma$，使得 $\text{B}(p, q) = \text{F}(\rho, \sigma)$。根据命题 3.5，再加上观察到

$$(\sqrt{\alpha} - \sqrt{\beta})^2 \leq |\alpha - \beta| \tag{3.210}$$

对于任意非负实数 $\alpha, \beta \geq 0$ 成立，可以得出

$$\begin{aligned} \| \rho - \sigma \|_1 &\geq \| p - q \|_1 = \sum_{a \in \Sigma} | p(a) - q(a) | \\ &\geq \sum_{a \in \Sigma} (\sqrt{p(a)} - \sqrt{q(a)})^2 = 2 - 2 \text{B}(p, q) = 2 - 2 \text{F}(\rho, \sigma) . \end{aligned} \tag{3.211}$$

因此，(3.207) 中的第一个不等式得到证明。

接下来，证明 (3.207) 中的第二个不等式。设 $\mathcal{Y}$ 为一个复欧几里得空间，其中 $\dim(\mathcal{Y}) = \dim(\mathcal{X})$。根据 Uhlmann 定理（定理 3.23），存在一组单位向量 $u, v \in \mathcal{X} \otimes \mathcal{Y}$ 满足以下方程：

$$\text{Tr}_{\mathcal{Y}}(u u^*) = \rho, \quad \text{Tr}_{\mathcal{Y}}(v v^*) = \sigma, \tag{3.212}$$

和

$$| \langle u, v \rangle | = \text{F}(\rho, \sigma) . \tag{3.213}$$

根据恒等式 (1.180)，有

$$\| u u^* - v v^* \|_1 = 2 \sqrt{1 - |\langle u, v \rangle|^2} = 2 \sqrt{1 - \text{F}(\rho, \sigma)^2} . \tag{3.214}$$

因此，根据迹范数在偏迹下的单调性 (1.177)，得到

$$\| \rho - \sigma \|_1 \leq \| u u^* - v v^* \|_1 = 2 \sqrt{1 - \text{F}(\rho, \sigma)^2} . \tag{3.215}$$

第二个不等式 (3.207) 得到证明，证明完成。 $\square$

在上述证明中，可以用以下的算子范数不等式来替代使用Bhattacharyya系数来描述保真度的方法（定理3.27），这是一种有用的不等式。

**引理3.37.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$P_0, P_1 \in \text{Pos}(\mathcal{X})$ 为正半定算子。有以下关系成立：
$$\left\|P_0 - P_1\right\|_1 \geq \left\| \sqrt{P_0} - \sqrt{P_1} \right\|_2^2 . \tag{3.216}$$

证明：设 $\sqrt{P_0} - \sqrt{P_1} = Q_0 - Q_1 \tag{3.217}$，对于 $Q_0, Q_1 \in \text{Pos}(\mathcal{X})$，是 $\sqrt{P_0} - \sqrt{P_1}$ 的 Jordan-Hahn 分解。设 $\Pi_0 - \Pi_1$ 为该算子的符号算子，其谱范数不超过 1，因此
$$\left\|P_0 - P_1\right\|_1 \geq \langle \Pi_0 - \Pi_1, P_0 - P_1 \rangle. \tag{3.218}$$
通过使用算子恒等式
$$A^2 - B^2 = \frac{1}{2}(A - B)(A + B) + \frac{1}{2}(A + B)(A - B), \tag{3.219}$$
可以得到
$$\begin{aligned} \langle \Pi_0 - \Pi_1, P_0 - P_1 \rangle &= \frac{1}{2} \left\langle \Pi_0 - \Pi_1, \left( \sqrt{P_0} - \sqrt{P_1} \right) \left( \sqrt{P_0} + \sqrt{P_1} \right) + \left( \sqrt{P_0} + \sqrt{P_1} \right) \left( \sqrt{P_0} - \sqrt{P_1} \right) \right\rangle \\ &= \frac{1}{2} \text{Tr} \left( (Q_0 + Q_1) \left( \sqrt{P_0} + \sqrt{P_1} \right) \right) + \frac{1}{2} \text{Tr} \left( \left( \sqrt{P_0} + \sqrt{P_1} \right) (Q_0 + Q_1) \right) \\ &= \langle Q_0 + Q_1, \sqrt{P_0} + \sqrt{P_1} \rangle . \end{aligned} \tag{3.220}$$
最后，由于 $Q_0, Q_1, \sqrt{P_0}$ 和 $\sqrt{P_1}$ 是半正定的，因此有
$$\begin{aligned} \langle Q_0 + Q_1, \sqrt{P_0} + \sqrt{P_1} \rangle \geq \langle Q_0 - Q_1, \sqrt{P_0} - \sqrt{P_1} \rangle = \left\| \sqrt{P_0} - \sqrt{P_1} \right\|_2^2, \end{aligned} \tag{3.221}$$
证明完成。 $\square$

定理3.36的另一种证明：对于(3.207)中的第一个不等式，通过引理3.37证明，有
$$\begin{aligned} \|\rho-\sigma\|_1 & \geq\|\sqrt{\rho}-\sqrt{\sigma}\|_{2}^{2}=\operatorname{Tr}(\sqrt{\rho}-\sqrt{\sigma})^{2} \\ & =2-2 \operatorname{Tr}(\sqrt{\rho} \sqrt{\sigma}) \geq 2-2 F(\rho, \sigma) \end{aligned} \tag{3.222}$$
(3.207)中的第二个不等式与之前一样证明。 $\square$

## 3.3 信道距离和区分度

迹范数引入了量子态之间的距离概念，与态辨别任务密切相关，这是由Holevo-Helstrom定理（定理3.4）所证实的。本节讨论了一种类似的距离概念，用完全有界迹范数表示，以及与信道辨别任务的类似关系。

### 3.3.1 信道区分度

区分通道对的任务由以下情景表示。

**情景3.38**：让 $\mathcal{X}$ 和 $\mathcal{Y}$ 为寄存器，让 $\mathcal{Z}$ 为一个具有经典状态集 $\{0,1\}$ 的经典寄存器，让 $\Phi_0, \Phi_1 \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为通道，让 $\lambda \in [0,1]$ 为一个实数。通道 $\Phi_0$ 和 $\Phi_1$，以及数字 $\lambda$，被假设为艾丽斯和鲍勃都知道的。

艾丽斯根据概率准备 $\mathcal{Z}$，使其状态为 0 的概率为 $\lambda$，为 1 的概率为 $1-\lambda$。在 $\mathcal{Z}$ 的状态条件下，艾丽斯以以下两种方式之一与鲍勃进行交互：

- 1. 如果 $Z=0$，艾丽斯从鲍勃接收 $\mathcal{X}$，根据 $\Phi_0$ 的作用将 $\mathcal{X}$ 转换为 $\mathcal{Y}$，并将 $\mathcal{Y}$ 发送给鲍勃。
- 2. 如果 $Z=1$，艾丽斯从鲍勃接收 $\mathcal{X}$，根据 $\Phi_1$ 的作用将 $\mathcal{X}$ 转换为 $\mathcal{Y}$，并将 $\mathcal{Y}$ 发送给鲍勃。

鲍勃的目标是通过与艾丽斯的互动来确定 $\mathcal{Z}$ 的经典状态。

鲍勃在这种情况下可以选择的一种方法是选择一个状态 $\sigma \in \mathrm{D}(\mathcal{X})$，使得该数量最大化：
$$\| \lambda \rho_0 - (1 - \lambda) \rho_1 \|_1, \tag{3.223}$$
如果他将寄存器 $\mathcal{X}$ 准备成状态 $\sigma$ 并将其发送给艾丽斯，他将以 $\rho_0$ 或 $\rho_1$ 的状态之一收到 $\mathcal{Y}$，并且可以使用最佳测量来区分 $\rho_0$ 和 $\rho_1$，分别给出概率 $\lambda$ 和 $1 - \lambda$。

然而，这并不是最一般的方法。更一般地，鲍勃可以利用一个辅助寄存器 $\mathcal{W}$ 来进行操作。首先，他将寄存器对 $(\mathcal{X}, \mathcal{W})$ 准备成某个选择的状态 $\sigma \in \mathrm{D}(\mathcal{X} \otimes \mathcal{W})$，然后允许艾丽斯根据 $\Phi_0$ 或 $\Phi_1$ 将 $\mathcal{X}$ 转化为 $\mathcal{Y}$。这导致对 $(\mathcal{Y}, \mathcal{W})$ 的两种状态之一：
$$\rho_0 = (\Phi_0 \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(\sigma) \text{ 和 } \rho_1 = (\Phi_1 \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(\sigma), \tag{3.224}$$
分别具有概率 $\lambda$ 和 $1 - \lambda$。最后，他测量寄存器对 $(\mathcal{Y}, \mathcal{W})$ 以区分这两种状态。这种更一般的方法在某些情况下可以显著提高区分 $\Phi_0$ 和 $\Phi_1$ 的概率，如下面的例子所示。

**例子 3.39.** 让 $n \ge 2$，让 $\Sigma$ 是一个字母表，其大小为 $|\Sigma| = n$，让 $\mathcal{X}$ 是一个具有经典状态集合 $\Sigma$ 的寄存器。定义两个通道 $\Phi_0, \Phi_1 \in \mathrm{C}(\mathcal{X})$ 如下：
$$\begin{aligned} \Phi_0(X) &= \frac{1}{n+1} ((\text{Tr} X) \mathbb{1} + X^\top) \\ \Phi_1(X) &= \frac{1}{n-1} ((\text{Tr} X) \mathbb{1} - X^\top) \end{aligned} \tag{3.225}$$
对于所有 $X \in \mathrm{L}(\mathcal{X})$。

这些映射 $\Phi_0$ 和 $\Phi_1$，有时被称为 Werner-Holevo 通道，确实是通道。这些映射显然是保持迹的，而它们是完全正的事实可以通过计算它们的 Choi 表示得到：
$$J(\Phi_0) = \frac{\mathbb{1} \otimes \mathbb{1} + W}{n+1} \text{ 和 } J(\Phi_1) = \frac{\mathbb{1} \otimes \mathbb{1} - W}{n-1}. \tag{3.226}$$
在这里，$W \in \text{L}(\mathcal{X} \otimes \mathcal{X})$ 是交换算符，满足 $W(u \otimes v) = v \otimes u$ 对于每个 $u,v \in \mathcal{X}$。由于 $W$ 是幺正的和厄米的，算符 $J(\Phi_0)$ 和 $J(\Phi_1)$ 都是半正定的。

现在，考虑通道 $\Phi_0$ 和 $\Phi_1$，以及标量值
$$\lambda = \frac{n + 1}{2n} \tag{3.227}$$
在情景 3.38 中，它成立
$$\lambda \Phi_0(X) - (1 - \lambda) \Phi_1(X) = \frac{1}{n} X^\top \tag{3.228}$$
对于每个 $X \in \text{L}(\mathcal{X})$，因此
$$\|\lambda \Phi_0(\sigma) - (1 - \lambda) \Phi_1(\sigma)\|_1 = \frac{1}{n} \tag{3.229}$$
对于每个密度算子 $\sigma \in \text{D}(\mathcal{X})$ 的选择。当 $n$ 很大时，这个数量相对较小，这与观察到的 $\Phi_0(\sigma)$ 和 $\Phi_1(\sigma)$ 对于任意选择的输入 $\sigma \in \text{D}(\mathcal{X})$ 都接近完全混合态一致。如果 Bob 以某个状态 $\sigma$ 准备 $\mathcal{X}$，并且选择不使用辅助寄存器 $\mathcal{W}$，那么他正确识别 $\mathcal{Z}$ 的经典状态的概率最多为
$$\frac{1}{2} + \frac{1}{2n} \tag{3.230}$$
另一方面，如果 Bob 使用辅助寄存器，情况就完全不同了。特别地，假设 $\mathcal{W}$ 是一个与 $\mathcal{X}$ 具有相同经典状态集 $\Sigma$ 的寄存器，并且假设 Bob 以 $(\mathcal{X}, \mathcal{W})$ 对的形式在状态 $\tau \in \text{D}(\mathcal{X} \otimes \mathcal{W})$ 中准备：
$$\tau = \frac{1}{n} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{a,b} \tag{3.231}$$
通道 $\Phi_0$ 和 $\Phi_1$ 对该状态的作用如下：
$$\begin{aligned} (\Phi_0 \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(\tau) &= \frac{\mathbb{1} \otimes \mathbb{1} + W}{n^2 + n}, \\ (\Phi_1 \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(\tau) &= \frac{\mathbb{1} \otimes \mathbb{1} - W}{n^2 - n}. \end{aligned} \tag{3.232}$$
这些是正交的密度算子，可以从计算中得出
$$\langle \mathbb{1} \otimes \mathbb{1} + W, \mathbb{1} \otimes \mathbb{1} - W \rangle = \text{Tr}(\mathbb{1} \otimes \mathbb{1} + W - W - W^2) = 0. \tag{3.233}$$
因此，这些状态 $(\Phi_0 \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(\tau)$ 和 $(\Phi_1 \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(\tau)$ 可以无误差地区分：对于每个 $\lambda \in [0, 1]$，都有
$$\|\lambda(\Phi_0 \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(\tau) - (1 - \lambda)(\Phi_1 \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(\tau)\|_1 = 1. \tag{3.234}$$
通过这种方式利用辅助寄存器 $\mathcal{W}$，Bob 可以无误差地区分通道 $\Phi_0$ 和 $\Phi_1$。

这个例子清楚地表明，在考虑通道可以被区分的最佳概率时，必须考虑辅助寄存器。

### 3.3.2 完全有界迹范数

本节定义了空间 $\text{T}(\mathcal{X}, \mathcal{Y})$ 上的一种范数，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是任意两个复欧几里得空间，被称为完全有界迹范数，并建立了一些其性质。这个范数与信道区分任务之间的精确联系将在本节之后的部分中解释，但从其定义可以明显看出，这个范数在一定程度上受到了前一节中讨论辅助系统在信道区分任务中的重要性的影响。

#### 诱导迹范数

在介绍完全有界迹范数时，适当地从定义一个相关范数开始，称为诱导迹范数。

**定义 3.40.** 让 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间。对于每个映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$，定义 $\Phi$ 的诱导迹范数为
$$\|\Phi\|_1 = \max \left\{ \|\Phi(X)\|_1 : X \in \text{L}(\mathcal{X}), \ \|X\|_1 \le 1 \right\}. \tag{3.235}$$
顾名思义，这个范数是一个诱导迹范数的例子；一般来说，可以考虑用在 $\text{L}(\mathcal{X})$ 上定义的任何其他范数替换这个定义中的两个迹范数得到的范数。在这个上下文中，使用最大值而不是上确界是有道理的，因为在 $\text{L}(\mathcal{Y})$ 上定义的范数是连续的，而在 $\text{L}(\mathcal{X})$ 上定义的范数的单位球是紧致的。

一般来说，诱导迹范数不能提供一个在物理上有意义的通道之间的距离度量。然而，考虑一些这个范数的基本性质是有用的，因为这些性质中的许多性质将被完全有界迹范数所继承。

被观察到的诱导迹范数的第一个性质是，在定义 3.40 中的最大值总是由一个秩为一的算子 $X$ 实现的。

**命题 3.41.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为一个映射。它成立
$$\|\Phi\|_1 = \max_{u,v \in \mathcal{S}(\mathcal{X})} \|\Phi(uv^*)\|_1. \tag{3.236}$$ 

证明：对于满足 $\|X\|_1 \le 1$ 的 $X \in \text{L}(\mathcal{X})$ 中的每个算子，都可以写成 $uv^*$ 的凸组合形式，其中 $u, v \in \mathcal{S}(\mathcal{X})$ 是单位向量。方程(3.236)的推导来自于迹范数是凸函数的事实。 $\square$

在额外假设映射是正的情况下，根据以下定理，定义 3.40 中的最大值由一个秩为一的投影实现。

**定理 3.42 (Russo-Dye).** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，且 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为正态映射。它满足
$$\|\Phi\|_1 = \max_{u \in \mathcal{S}(\mathcal{X})} \text{Tr}\left(\Phi(uu^*)\right). \tag{3.237}$$ 

证明：利用迹和谱范数的对偶性，以及恒等式 (1.176)，可以得到
$$\|\Phi\|_1 = \max_{U \in \text{U}(\mathcal{Y})} \|\Phi^*(U)\|. \tag{3.238}$$ 
考虑任意的酉算子 $U \in \text{U}(\mathcal{Y})$，令 $U = \sum_{k=1}^m \lambda_k \Pi_k \tag{3.239}$ 为 $U$ 的谱分解。对于每个指标 $k \in \{1, \dots, m\}$，定义算子 $P_k = \Phi^* (\Pi_k)$。由于 $\Phi$ 是正态的，根据命题 2.17， $\Phi^*$ 也是正态的，因此 $P_1, \dots, P_m \in \text{Pos}(\mathcal{X})$。由于特征值 $\lambda_1, \dots, \lambda_m$ 都位于单位圆上，因此
$$ \|\Phi^*(U)\| = \left\| \sum_{k=1}^m \lambda_k P_k \right\| \le \left\| \sum_{k=1}^m P_k \right\| = \|\Phi^*(\mathbb{1}_{\mathcal{Y}})\|. \tag{3.240} $$
因此，由于 $\mathbb{1}_{\mathcal{Y}}$ 本身是一个酉算子，所以有
$$ \|\Phi\|_1 = \|\Phi^*(\mathbb{1}_{\mathcal{Y}})\|. \tag{3.241} $$
最后，由于 $\Phi^*(\mathbb{1}_{\mathcal{Y}})$ 必定是半正定的，因此
$$ \|\Phi^*(\mathbb{1}_{\mathcal{Y}})\| = \max_{u \in \mathcal{S}(\mathcal{X})} \langle uu^*, \Phi^*(\mathbb{1}_{\mathcal{Y}}) \rangle = \max_{u \in \mathcal{S}(\mathcal{X})} \operatorname{Tr} \left( \Phi(uu^*) \right) \tag{3.242} $$
证明完成。 $\square$

**推论 3.43.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为一个正的并且保迹的映射。则有 $\|\Phi\|_1 = 1$。

下一个命题证明了诱导迹范数的三个基本性质：在组合下的次乘性，组合下的通道差异的可加性和酉不变性。

**命题 3.44.** 对于任意选择的复欧几里得空间 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$，关于诱导迹范数的以下事实成立：

- 1. 对于所有映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 和 $\Psi \in \text{T}(\mathcal{Y}, \mathcal{Z})$, 有 $\|\Psi\Phi\|_1 \le \|\Psi\|_1 \|\Phi\|_1. \tag{3.243}$
- 2. 对于所有通道 $\Phi_0, \Psi_0 \in \text{C}(\mathcal{X}, \mathcal{Y})$ 和 $\Phi_1, \Psi_1 \in \text{C}(\mathcal{Y}, \mathcal{Z})$, 它成立 $\|\Psi_1\Psi_0 - \Phi_1\Phi_0\|_1 \le \|\Psi_0 - \Phi_0\|_1 + \|\Psi_1 - \Phi_1\|_1. \tag{3.244}$
- 3. 设 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 是一个映射, 设 $U_0, V_0 \in \text{U}(\mathcal{X})$ 和 $U_1, V_1 \in \text{U}(\mathcal{Y})$ 是酉算子, 设 $\Psi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 定义为 $\Psi(X) = U_1 \Phi(U_0 X V_0) V_1 \tag{3.245}$ 对于所有 $X \in \text{L}(\mathcal{X})$ 成立。则有 $\|\Psi\|_1 = \|\Phi\|_1$。

证明。为了证明第一个事实，可以观察到 $\|\Psi(Y)\|_1 \leq\|\Psi\|_1\|Y\|_1$ 对于每个 $Y \in \mathrm{L}(\mathcal{Y})$，因此

$$ \|\Psi(\Phi(X))\|_1 \leq\|\Psi\|_1\|\Phi(X)\|_1 \quad (3.246) $$

对于每个 $X \in \mathrm{L}(\mathcal{X})$。对于所有 $X \in \mathrm{L}(\mathcal{X})$，取最大值 $\|X\|_1 \leq 1$ 得到不等式 (3.243)。

为了证明第二个事实，可以应用三角不等式，不等式 (3.243) 和推论 3.43，得到

$$ 
\begin{aligned}
\|\Psi_1\Psi_0 - \Phi_1\Phi_0\|_1 &\leq \|\Psi_1\Psi_0 - \Psi_1\Phi_0\|_1 + \|\Psi_1\Phi_0 - \Phi_1\Phi_0\|_1 \\
&= \|\Psi_1(\Psi_0 - \Phi_0)\|_1 + \|(\Psi_1 - \Phi_1)\Phi_0\|_1 \\
&\leq \|\Psi_1\|_1 \|\Psi_0 - \Phi_0\|_1 + \|\Psi_1 - \Phi_1\|_1 \|\Phi_0\|_1 \\
&= \|\Psi_0 - \Phi_0\|_1 + \|\Psi_1 - \Phi_1\|_1.
\end{aligned}
\quad (3.247)
$$

最后，由于迹范数的酉不变性，可以得出

$$ 
\begin{aligned}
\|\Psi(X)\|_1 &= \|U_1\Phi(U_0XV_0)V_1\|_1 = \|\Phi(U_0XV_0)\|_1 \\
&\leq \|\Phi\|_1 \|U_0XV_0\|_1 = \|\Phi\|_1 \|X\|_1 
\end{aligned}
\quad (3.248)
$$

对于所有 $X \in \mathrm{L}(\mathcal{X})$，因此 $\|\Psi\|_{\diamond} \leq\|\Phi\|_{\diamond}$。通过观察

$$ \Phi(X) = U_1^* \Psi(U_0^* X V_0^*) V_1^* \quad (3.249) $$

对于所有 $X \in \mathrm{L}(\mathcal{X})$，通过类似的论证可以得到 $\|\Phi\|_{\diamond} \leq\|\Psi\|_{\diamond}$，这证明了第三个事实。 □

诱导迹范数的一个不理想的性质是它在张量积方面不具备乘性，如下面的例子所示（与例 3.39 密切相关）。

**例子 3.45**。设 $n \geq 2$，$\Sigma$ 是一个包含 $|\Sigma| = n$ 个字母的字母表，$\mathcal{X} = \mathbb{C}^\Sigma$，考虑转置映射 $T \in \mathrm{L}(\mathcal{X})$，定义为对所有的 $X$，有 $T(X) = X^T$。显然，$\|T\|_1 = 1$，因为对于每个算子 $X$，都有 $\|X\|_1 = \|X^T\|_1$。对于 $X \in \mathrm{L}(\mathcal{X})$，有 $\|\mathbb{1}_{\mathrm{L}(\mathcal{X})}\|_1 = 1$。另一方面，有

$$ \|T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})}\|_1 = n. \quad (3.250) $$

为了验证这个论断，可以首先考虑密度算符

$$ \tau = \frac{1}{n} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{a,b} \in \mathrm{D}(\mathcal{X} \otimes \mathcal{X}), \quad (3.251) $$

其迹范数等于 1。它成立

$$ \|(T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(\tau)\|_1 = \frac{1}{n}\|W\|_1 = n \quad (3.252) $$

对于 $W \in \mathrm{U}(\mathcal{X} \otimes \mathcal{X})$ 表示交换算符，因此

$$ \|T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})}\|_1 \geq n. \quad (3.253) $$

为了证明 $\|T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})}\|_1$ 不大于 $n$，可以首先观察迹范数和 Frobenius 范数之间的关系 (1.162) 暗示

$$ \|(T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(X)\|_1 \leq n \|(T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(X)\|_2 \quad (3.254) $$

对于每个算子 $X \in \mathrm{L}(\mathcal{X} \otimes \mathcal{X})$。由于算子 $X$ 和 $(T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(X)$ 的条目相等，只是通过转置映射进行了重新排序，其中之一有

$$ \|(T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(X)\|_2 = \|X\|_2. \quad (3.255) $$

最后，根据 (1.163)，有 $\|X\|_2 \leq \|X\|_1$，由此可得

$$ \|T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})}\|_1 \leq n. \quad (3.256) $$

## 完全有界迹范数的定义

完全有界迹范数的定义如下。简而言之，给定一个映射，它的值就是该映射与相同输入空间上的恒等映射的张量积映射的诱导迹范数。

**定义 3.46**。对于任意复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 的完全有界迹范数 $\|\Phi\|_1$ 的定义如下：

$$ |||\Phi|||_1 = \|\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})}\|_1. \quad (3.257) $$

正如第 3.3.1 节的讨论所建议的那样，在信道判别任务的背景下，这是更相关的范数，与诱导迹范数相比。本质上，完全有界迹范数刻画了映射在张量积空间的一个张量因子（或者更物理地说，一个复合系统的一部分）上的作用，而不仅仅是在其输入空间上的作用。事实证明，这个定义不仅产生了一个范数，更相关于信道判别任务，同时也具有许多有趣和理想的特性（包括对张量积的乘性）。

简单来说，空间 $\mathcal{X}$ 足够大，并且在最坏情况下刚好足够大。下面将详细解释：如果在 $\mathrm{L}(\mathcal{X})$ 上的恒等映射被替换为 $\mathrm{L}(\mathcal{Z})$ 上的恒等映射，对于任何维数至少与 $\mathcal{X}$ 相同的复欧几里得空间 $\mathcal{Z}$，值 (3.257) 不会改变。

## 完全有界迹范数的基本性质

下面的命题根据命题 3.41 和 3.44 以及推论 3.43，总结了完全有界迹范数从诱导迹范数继承的一些基本性质。

**命题 3.47**。对于任意复欧几里得空间 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 的选择，关于完全有界迹范数的以下事实成立：

- 1. 对于所有映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$，有
$$ |||\Phi|||_1 = \max \{ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(uv^*) \|_1 : u, v \in \mathcal{S}(\mathcal{X} \otimes \mathcal{X}) \}. \quad (3.258) $$

- 2. 对于所有通道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$，有 $|||\Phi|||_1 = 1$.

- 3. 对于所有映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 和 $\Psi \in \mathrm{T}(\mathcal{Y}, \mathcal{Z})$，有
$$ |||\Psi\Phi|||_1 \leq |||\Psi|||_1 |||\Phi|||_1. \quad (3.259) $$

- 4. 对于所有通道 $\Phi_0, \Psi_0 \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 和 $\Phi_1, \Psi_1 \in \mathrm{C}(\mathcal{Y}, \mathcal{Z})$，成立
$$ |||\Psi_1 \Psi_0 - \Phi_1 \Phi_0|||_1 \leq |||\Psi_0 - \Phi_0|||_1 + |||\Psi_1 - \Phi_1|||_1. \quad (3.260) $$

- 5. 设 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 是一个映射，设 $U_0, V_0 \in \mathrm{U}(\mathcal{X})$ 和 $U_1, V_1 \in \mathrm{U}(\mathcal{Y})$ 是幺正算子，设 $\Psi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 定义为
$$ \Psi(X) = U_1 \Phi(U_0 X V_0) V_1 \quad (3.261) $$
对于所有 $X \in \mathrm{L}(\mathcal{X})$ 成立。则 $|||\Psi|||_1 = |||\Phi|||_1$。

下一个引理将被多次使用以建立完全有界迹范数的进一步性质。

**引理 3.48**。设 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间，$\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为一个映射。对于任意选择的单位向量 $x, y \in \mathcal{X} \otimes \mathcal{Z}$，存在单位向量 $u, v \in \mathcal{X} \otimes \mathcal{X}$ 使得

$$ \|(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(xy^*)\|_1 = \|(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(uv^*)\|_1. \quad (3.262) $$

如果 $x = y$，那么在额外的条件下等式 (3.262) 成立，即 $u = v$。

证明。当 $\dim(\mathcal{Z}) \leq \dim(\mathcal{X})$ 时，引理是直接的：对于任意线性等距映射 $U \in \mathrm{U}(\mathcal{Z}, \mathcal{X})$，向量 $u = (\mathbb{1}_{\mathcal{X}} \otimes U)x$ 和 $v = (\mathbb{1}_{\mathcal{X}} \otimes U)y$ 满足所需条件。

在 $\dim(\mathcal{Z}) > \dim(\mathcal{X})$ 的情况下，可以考虑 Schmidt 分解

$$ x = \sum_{k=1}^n \sqrt{p_k} x_k \otimes z_k \quad \text{和} \quad y = \sum_{k=1}^n \sqrt{q_k} y_k \otimes w_k \quad (3.263) $$

对于 $x$ 和 $y$，其中 $n = \dim(\mathcal{X})$。适当的向量选择 $u$ 和 $v$ 给出

$$ u = \sum_{k=1}^n \sqrt{p_k} x_k \otimes x_k \quad \text{和} \quad v = \sum_{k=1}^n \sqrt{q_k} y_k \otimes y_k. \quad (3.264) $$

对于线性等距映射 $U$ 和 $V \in \mathrm{U}(\mathcal{X}, \mathcal{Z})$ 定义为

$$ U = \sum_{k=1}^n z_k x_k^* \quad \text{和} \quad V = \sum_{k=1}^n w_k y_k^*, \quad (3.265) $$

由此可知 $x = (\mathbb{1}_{\mathcal{X}} \otimes U)u$ 和 $y = (\mathbb{1}_{\mathcal{X}} \otimes V)v$，因此

$$ 
\begin{aligned}
\|(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(xy^*)\|_1 &= \|(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})((\mathbb{1} \otimes U)uv^*(\mathbb{1} \otimes V^*))\|_1 \\
&= \|(\mathbb{1} \otimes U)(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(uv^*)(\mathbb{1} \otimes V^*)\|_1 \\
&= \|(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(uv^*)\|_1,
\end{aligned}
\quad (3.266)
$$

按要求。如果 $x = y$，则可以在 (3.263) 中对 $x$ 和 $y$ 采用相同的 Schmidt 分解，意味着 $u = v$。 □

有了引理 3.48，可以证明以下定理。该定理暗示了之前提出的一个主张：在定义 3.46 中，$\mathrm{L}(\mathcal{X})$ 上的恒等映射可以被 $\mathrm{L}(\mathcal{Z})$ 上的恒等映射替换，对于任何维数至少与 $\mathcal{X}$ 相同的空间 $\mathcal{Z}$，而不改变范数的值。

## 定理 3.49
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为一个映射，$\mathcal{Z}$ 为复欧几里得空间。成立

$$ \|\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\|_1 \leq |||\Phi|||_1, \quad (3.267) $$

在假设 $\dim(\mathcal{Z}) \geq \dim(\mathcal{X})$ 的条件下，等式成立。

证明。根据命题 3.41，存在单位向量 $x, y \in \mathcal{X} \otimes \mathcal{Z}$ 使得

$$ \|\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\|_1 = \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(xy^*) \|_1. \quad (3.268) $$

因此，根据引理 3.48，存在单位向量 $u, v \in \mathcal{X} \otimes \mathcal{X}$ 使得

$$ \|\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\|_1 = \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(uv^*) \|_1, \quad (3.269) $$

这意味着

$$ \|\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\|_1 \leq |||\Phi|||_1. \quad (3.270) $$

为了证明在假设 $\dim(\mathcal{Z}) \geq \dim(\mathcal{X})$ 的条件下等式成立，可以取 $V \in \mathrm{U}(\mathcal{X}, \mathcal{Z})$ 为任意等距映射，并观察到

$$ 
\begin{aligned}
\| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(X) \|_1 &= \| (\mathbb{1}_{\mathcal{Y}} \otimes V) (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(X) (\mathbb{1}_{\mathcal{Y}} \otimes V)^* \|_1 \\
&= \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}) ((\mathbb{1}_{\mathcal{X}} \otimes V) X (\mathbb{1}_{\mathcal{X}} \otimes V)^*) \|_1 \\
&\leq \| \Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})} \|_1 \| (\mathbb{1}_{\mathcal{X}} \otimes V) X (\mathbb{1}_{\mathcal{X}} \otimes V)^* \|_1 \\
&= \| \Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})} \|_1 \|X\|_1 \\
&\leq \| \Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})} \|_1,
\end{aligned}
\quad (3.271)
$$

对于每个算子 $X \in \mathrm{L}(\mathcal{X} \otimes \mathcal{X})$ 满足 $\|X\|_1 \leq 1$，由迹范数的等变性可知。因此成立

$$ |||\Phi|||_1 \leq \|\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\|_1 \quad (3.272) $$

如所需。 □

**推论 3.50.** 设 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间, $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为一个映射。成立
$$ \left\| \Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})} \right\|_1 = \|\Phi\|_1 . \tag{3.273} $$

现在可以证明完全有界迹范数对于张量积是乘性的。

**定理 3.51.** 设 $\Phi_0 \in \mathrm{T}(\mathcal{X}_0, \mathcal{Y}_0)$ 和 $\Phi_1 \in \mathrm{T}(\mathcal{X}_1, \mathcal{Y}_1)$ 为映射, 其中 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0$ 和 $\mathcal{Y}_1$ 为复欧几里得空间。成立
$$ \left\| \Phi_0 \otimes \Phi_1 \right\|_1 = \|\Phi_0\|_1 \|\Phi_1\|_1 . \tag{3.274} $$

**证明。** 根据命题 3.47 和推论 3.50, 可以得出
$$ \begin{aligned} \left\| \Phi_0 \otimes \Phi_1 \right\|_1 &= \left\| (\Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Y}_1)})(\mathbb{1}_{\mathrm{L}(\mathcal{X}_0)} \otimes \Phi_1) \right\|_1 \\ &\le \left\| \Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Y}_1)} \right\|_1 \left\| \mathbb{1}_{\mathrm{L}(\mathcal{X}_0)} \otimes \Phi_1 \right\|_1 = \|\Phi_0\|_1 \|\Phi_1\|_1 . \end{aligned} \tag{3.275} $$

剩下的是证明逆不等式。

首先, 选择一个算子 $X_0 \in \mathrm{L}(\mathcal{X}_0 \otimes \mathcal{X}_0)$ 使得 $\|X_0\|_1 = 1$, 并且
$$ \|\Phi_0\|_1 = \left\| \left( \Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X}_0)} \right)(X_0) \right\|_1, \tag{3.276} $$
以及一个算子 $X_1 \in \mathrm{L}(\mathcal{X}_1 \otimes \mathcal{X}_1)$ 使得 $\|X_1\|_1 = 1$, 并且
$$ \|\Phi_1\|_1 = \left\| \left( \Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X}_1)} \right)(X_1) \right\|_1. \tag{3.277} $$

迹范数对张量积是乘性的, 因此 $\|X_0 \otimes X_1\|_1 = 1$。接下来, 观察到
$$ \begin{aligned} \left\| \Phi_0 \otimes \Phi_1 \right\|_1 &= \left\| \Phi_0 \otimes \Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X}_0 \otimes \mathcal{X}_1)} \right\|_1 \\ &= \left\| \Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X}_0)} \otimes \Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X}_1)} \right\|_1. \end{aligned} \tag{3.278} $$
第二个等式是由诱导迹范数的酉不变性 (命题 3.44 的第三个陈述) 得到的, 这意味着这个范数在置换张量因子的顺序时是不变的。

再次使用迹范数的乘性, 可以得出
$$ \begin{aligned} \left\| \Phi_0 \otimes \Phi_1 \right\|_1 &\ge \left\| \left( \Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X}_0)} \otimes \Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X}_1)} \right)(X_0 \otimes X_1) \right\|_1 \\ &= \left\| \left( \Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X}_0)} \right)(X_0) \otimes \left( \Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X}_1)} \right)(X_1) \right\|_1 \\ &= \|\Phi_0\|_1 \|\Phi_1\|_1, \end{aligned} \tag{3.279} $$
这证明完成了。 $\square$

### 3.3.3 信道之间的距离

本节解释了完全有界迹范数与信道区分任务之间的联系，并讨论了完全有界迹范数之间的距离概念的其他方面。

### 厄米保持映射的完全有界迹范数

对于给定的映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$，有
$$ ||| \Phi |||_1 = \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(uv^*) \|_1 \tag{3.280} $$
对于某些选择的单位向量 $u, v \in \mathcal{X} \otimes \mathcal{X}$。更强的条件是
$$ ||| \Phi |||_1 = \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(uu^*) \|_1 \tag{3.281} $$
对于单个单位向量 $u \in \mathcal{X} \otimes \mathcal{X}$ 通常不成立；在没有对 $\Phi$ 施加任何限制的情况下，这是不合理的。

然而，当映射 $\Phi$ 是厄米保持的时候，总是存在一个单位向量 $u \in \mathcal{X} \otimes \mathcal{X}$ 使得式 (3.281) 成立。这个事实在下面的定理 3.53 中陈述，其证明使用了以下引理。

**引理 3.52.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为保持共轭对称性的映射，$\mathcal{Z}$ 为任意复欧几里得空间，满足 $\dim(\mathcal{Z}) \geq 2$。存在一个单位向量 $u \in \mathcal{X} \otimes \mathcal{Z}$ 使得
$$ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(uu^*) \|_1 \geq ||| \Phi |||_1. \tag{3.282} $$

**证明.** 设 $X \in \mathrm{L}(\mathcal{X})$ 为一个算子，满足 $\|X\|_1 = 1$ 并且设 $z_0, z_1 \in \mathcal{Z}$ 为正交单位向量，定义一个厄米算子 $H \in \mathrm{Herm}(\mathcal{X} \otimes \mathcal{Z})$ 为
$$ H = \frac{1}{2} X \otimes z_0 z_1^* + \frac{1}{2} X^* \otimes z_1 z_0^*, \tag{3.283} $$
并观察到 $\|H\|_1 = \|X\|_1 = 1$。此外，还有
$$ \begin{aligned} (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(H) &= \frac{1}{2} \Phi(X) \otimes z_0 z_1^* + \frac{1}{2} \Phi(X^*) \otimes z_1 z_0^* \\ &= \frac{1}{2} \Phi(X) \otimes z_0 z_1^* + \frac{1}{2} \Phi(X)^* \otimes z_1 z_0^*, \end{aligned} \tag{3.284} $$
其中第二个等式来自定理 2.25，结合了假设 $\Phi$ 是一个保持共轭对称性的映射。因此，有
$$ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(H) \|_1 = \| \Phi(X) \|_1 = \| \Phi \|_1. \tag{3.285} $$

现在考虑一个谱分解
$$ H = \sum_{k=1}^n \lambda_k u_k u_k^* \tag{3.286} $$
根据三角不等式，有
$$ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(H) \|_1 \leq \sum_{k=1}^n |\lambda_k| \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(u_k u_k^*) \|_1. \tag{3.287} $$
由于 $\| H \|_1 = 1$，不等式 (3.287) 右侧的表达式是这些值 $\{ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(u_k u_k^*) \|_1 \}$ 的凸组合，范围为 $k \in \{1, \dots, n\}$。因此必须存在某个 $k \in \{1, \dots, n\}$ 使得不等式
$$ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(u_k u_k^*) \|_1 \geq \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(H) \|_1 = \| \Phi \|_1 \tag{3.289} $$
成立。令 $u = u_k$ 即可完成证明。 $\square$

**定理 3.53.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为保持共轭对称性的映射。则有
$$ \| \Phi \|_1 = \max_{u \in \mathrm{S}(\mathcal{X} \otimes \mathcal{X})} \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(u u^*) \|_1. \tag{3.290} $$

**证明.** 对于每个单位向量 $u \in \mathrm{S}(\mathcal{X} \otimes \mathcal{X})$，有
$$ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(u u^*) \|_1 \leq \| \Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})} \|_1 = \| \Phi \|_1, \tag{3.291} $$
因此只需证明存在一个单位向量 $u \in \mathcal{X} \otimes \mathcal{X}$ 使得
$$ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(u u^*) \|_1 \geq \| \Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})} \|_1 = \| \Phi \|_1. \tag{3.292} $$

令 $\mathcal{Z} = \mathbb{C}^2$。根据引理 3.52，存在一个单位向量 $x \in \mathcal{X} \otimes \mathcal{X} \otimes \mathcal{Z}$ 使得
$$ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(x x^*) \|_1 \geq \| \Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})} \|_1, \tag{3.293} $$
根据引理 3.48，必然存在一个单位向量 $u \in \mathcal{X} \otimes \mathcal{X}$，使得
$$ \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(u u^*) \|_1 = \| (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(x x^*) \|_1. \tag{3.294} $$
对于这样选择的 $u$，有 (3.292) 成立，从而完成了证明。 $\square$

### Holevo-Helstrom 定理的通道模拟

下一个定理代表了 Holevo-Helstrom 定理的通道模拟（定理 3.4），其中完全有界的迹范数相应地取代了迹范数。

**定理 3.54.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi_0, \Phi_1 \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为通道，设 $\lambda \in [0, 1]$。对于任意选择的复欧几里得空间 $\mathcal{Z}$，密度算子 $\sigma \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Z})$，以及测量 $\mu: \{0, 1\} \rightarrow \mathrm{Pos}(\mathcal{Y} \otimes \mathcal{Z})$，有
$$ \begin{aligned} \lambda\langle\mu(0),(\Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(\sigma)\rangle & +(1-\lambda)\langle\mu(1),(\Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(\sigma)\rangle \\ & \leq \frac{1}{2}+\frac{1}{2} ||| \lambda \Phi_0-(1-\lambda) \Phi_1 |||_1 . \end{aligned} \tag{3.295} $$
此外，对于任意选择的 $\mathcal{Z}$ 满足 $\dim(\mathcal{Z}) \geq \dim(\mathcal{X})$，存在某个纯态 $\sigma$ 和一个投影测量 $\mu$ 使得等式在 (3.295) 中成立。

**证明.** 根据 Holevo-Helstrom 定理（定理 3.4），(3.295) 式左边的量至多为
$$ \frac{1}{2}+\frac{1}{2}\|\lambda(\Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(\sigma)-(1-\lambda)(\Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(\sigma)\|_1 . \tag{3.296} $$
这个值上界为
$$ \frac{1}{2}+\frac{1}{2}\|(\lambda \Phi_0-(1-\lambda) \Phi_1) \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\|_1, \tag{3.297} $$
至多为
$$ \frac{1}{2}+\frac{1}{2} ||| \lambda \Phi_0-(1-\lambda) \Phi_1 |||_1 . \tag{3.298} $$

映射 $\lambda \Phi_0-(1-\lambda) \Phi_1$ 保持厄米性，因为 $\Phi_0$ 和 $\Phi_1$ 是完全正的，且 $\lambda$ 是实数。根据定理 3.53，因此必然存在一个单位向量 $u \in \mathcal{X} \otimes \mathcal{X}$，使得
$$ \begin{aligned} \|\lambda(\Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(u u^*)-(1-\lambda)(\Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(u u^*)\|_1 = ||| \lambda \Phi_0-(1-\lambda) \Phi_1 |||_1 . \end{aligned} \tag{3.299} $$
在假设 $\dim(\mathcal{Z}) \geq \dim(\mathcal{X})$ 的情况下，因此有
$$ \begin{aligned} \|\lambda(\Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(\sigma)-(1-\lambda)(\Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(\sigma)\|_1 = ||| \lambda \Phi_0-(1-\lambda) \Phi_1 |||_1 \end{aligned} \tag{3.300} $$
得证。 $\square$

对于

$$\sigma = (\mathbb{1}_X \otimes V) uu^* (\mathbb{1}_X \otimes V^*), \quad (3.301)$$

对于任意选择的等距变换 $V \in \text{U}(\mathcal{X}, \mathcal{Z})$。

最后，根据 Holevo-Helstrom 定理，必须存在一个投影测量 $\mu : \{0, 1\} \to \text{Pos}(\mathcal{Y} \otimes \mathcal{Z})$，使得

$$\begin{aligned} \lambda \langle \mu(0), (\Phi_0 \otimes \mathbb{1}_{L(\mathcal{Z})})(\sigma) \rangle &+ (1 - \lambda) \langle \mu(1), (\Phi_1 \otimes \mathbb{1}_{L(\mathcal{Z})})(\sigma) \rangle \\ &= \frac{1}{2} + \frac{1}{2} \| \lambda (\Phi_0 \otimes \mathbb{1}_{L(\mathcal{Z})})(\sigma) - (1 - \lambda) (\Phi_1 \otimes \mathbb{1}_{L(\mathcal{Z})})(\sigma) \|_1 \quad (3.302) \\ &= \frac{1}{2} + \frac{1}{2} \| \lambda \Phi_0 - (1 - \lambda) \Phi_1 \|_{\diamond}, \end{aligned}$$

这证明完成了。 $\square$

## 信道网络之间的距离

在量子信息和计算的研究中，许多计算和交互可以表示为信道网络。

在这里，假设一组具有不同输入和输出空间的信道 $\Phi_1, \dots, \Phi_N$ 按照无环网络的方式排列，如图 3.1 所示的示例所建议的。完全有界迹范数非常适合分析在这样的网络中可能发生的错误、不准确性和噪声。

通过以与网络一致的方式组合通道 $\Phi_1, \dots, \Phi_N$，得到一个单一的通道 $\Phi$。在假设寄存器 $\mathcal{X}_1, \dots, \mathcal{X}_n$ 被视为网络的输入，寄存器 $\mathcal{Y}_1, \dots, \mathcal{Y}_m$ 被视为输出，表示通道 $\Phi$ 的组合 $\Phi_1, \dots, \Phi_N$ 的形式如下：

$$\Phi \in \text{C}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n, \mathcal{Y}_1 \otimes \cdots \otimes \mathcal{Y}_m)。 \quad (3.303)$$

现在假设 $\Psi_1, \dots, \Psi_N$ 是输入空间和输出空间与 $\Phi_1, \dots, \Phi_N$ 相同的通道，并且对于所有 $k = 1, \dots, N$，将 $\Psi_k$ 替换为 $\Phi_k$。等价地，通道 $\Psi_1, \dots, \Psi_N$ 以与网络描述一致的方式组合，得到一个单一的通道：

$$\Psi \in \text{C}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n, \mathcal{Y}_1 \otimes \cdots \otimes \mathcal{Y}_m) \quad (3.304)$$

图 3.1 展示了一个无环通道网络的假设示例。箭头表示寄存器，假设通道的输入和输出空间（在图中用矩形表示）与箭头表示的寄存器兼容。例如，通道 $\Phi_1$ 将寄存器 $\mathcal{X}_1$ 转换为另一个寄存器（在图中未明确命名），该寄存器是通道 $\Phi_4$ 的三个输入之一。通过组合通道 $\Phi_1, \dots, \Phi_6$，可以得到一个单一的通道 $\Phi \in \text{C}(\mathcal{X}_1 \otimes \mathcal{X}_2 \otimes \mathcal{X}_3, \mathcal{Y}_1 \otimes \mathcal{Y}_2)$。

自然而然地会问 $\Phi$ 和 $\Psi$ 之间的差异有多大，作为 $\Phi_k$ 和 $\Psi_k$（对于 $k=1, \dots, N$）之间的差异的函数。可能是，例如，$\Phi_1, \dots, \Phi_N$ 表示由协议或算法指定的理想通道，而 $\Psi_1, \dots, \Psi_N$ 表示略微有噪音或损坏的 $\Phi_1, \dots, \Phi_N$ 的变体。

通过对命题 3.47 的陈述 4 和推论 3.50 的归纳，得到了以下关于 $\Phi$ 和 $\Psi$ 之间差异的上界，作为 $\Phi_k$ 和 $\Psi_k$（对于 $k=1, \dots, N$）之间的差异的函数：

$$\|\Phi - \Psi\|_\diamond \le \sum_{k=1}^N \|\Phi_k - \Psi_k\|_\diamond. \quad (3.305)$$

因此，无论考虑的网络具有何种特性，通道 $\Phi_k$ 和 $\Psi_k$ 之间的差异在组合成网络时只能按加法累积。

## 等距通道对的区分

正如示例 3.39 所示，在某些情况下，鲍勃需要使用辅助寄存器 $\mathcal{W}$ 来最优地区分给定的一对通道。一个有趣的情况是，当两个通道是等距通道时，鲍勃在这个场景中不需要使用辅助寄存器。等距通道定义为：

$$\Phi_0(X) = V_0XV_0^* \quad \text{和} \quad \Phi_1(X) = V_1XV_1^* \quad (3.306)$$

对于所有 $X \in \text{L}(\mathcal{X})$，存在一些等距映射 $V_0, V_1 \in \text{U}(\mathcal{X}, \mathcal{Y})$。在这种情况下，不需要辅助寄存器来进行最优判别。证明利用了算子的数值范围的概念。

**定义 3.55**. 设 $\mathcal{X}$ 为复欧几里得空间，$A \in \text{L}(\mathcal{X})$ 为一个算子。算子 $A$ 的数值范围是集合 $\mathcal{N}(A) \subset \mathbb{C}$，定义如下：

$$\mathcal{N}(A) = \left\{ u^* Au : u \in S(\mathcal{X}) \right\}。 \quad (3.307)$$

一般来说，给定算子 $A$ 的每个特征值都包含在 $\mathcal{N}(A)$ 中。如果算子 $A$ 是正规的，可以证明 $\mathcal{N}(A)$ 等于算子 $A$ 的特征值的凸包。然而，对于非正规算符，通常不是这种情况。尽管如此，$\mathcal{N}(A)$ 总是紧致且凸的。

**定理 3.56 (Toeplitz-Hausdorff 定理)**。对于任意复欧几里得空间 $\mathcal{X}$ 和任意算符 $A \in \text{L}(\mathcal{X})$，集合 $\mathcal{N}(A)$ 是紧致且凸的。

证明。函数 $f : S(\mathcal{X}) \to \mathbb{C}$ 定义为 $f(u) = u^* Au$ 是连续的，并且单位球面 $S(\mathcal{X})$ 是紧致的。连续函数将紧致集映射到紧致集，这意味着 $\mathcal{N}(A) = f(S(\mathcal{X}))$ 是紧致的。

仍然需要证明 $\mathcal{N}(A)$ 是凸的。固定任意选择的 $\alpha, \beta \in \mathcal{N}(A)$ 和实数 $\lambda \in [0, 1]$。将证明 $\lambda\alpha + (1 - \lambda)\beta \in \mathcal{N}(A)$，这足以证明定理。假设 $\alpha \neq \beta$，因为在 $\alpha = \beta$ 的情况下，这个断言是平凡的。根据数值范围的定义，可以选择单位向量 $u, v$，由于 $\alpha \neq \beta$，向量 $u$ 和 $v$ 是线性无关的。接下来，定义

$$B = \frac{-\beta}{\alpha - \beta} \mathbb{1}_{\mathcal{X}} + \frac{1}{\alpha - \beta} A \quad (3.309)$$

使得 $u^* B u=1$ 和 $v^* B v=0$。令

$$X=\frac{B+B^*}{2} \quad \text{和} \quad Y=\frac{B-B^*}{2 i} \quad (3.310)$$

表示 $B$ 的厄米和反厄米部分。由此可得

$$\begin{aligned} u^* X u & =1, & v^* X v & =0, \\ u^* Y u & =0, & v^* Y v & =0. \end{aligned} \quad (3.311)$$

不失一般性，可以假设 $u^* Y v$ 是纯虚数，否则可以通过选择适当的 $\theta$ 将 $v$ 替换为 $e^{i \theta} v$ 而不改变先前观察到的性质。由于 $u$ 和 $v$ 线性无关，对于每个 $t \in [0, 1]$，可以定义一个单位向量

$$z(t)=\frac{t u+(1-t) v}{\|t u+(1-t) v\|} . \quad (3.312)$$

因为 $u^* Y u=v^* Y v=0$，而 $u^* Y v$ 是纯虚数，所以对于每个 $t \in[0,1]$，都有 $z(t)^* Y z(t)=0$，因此

$$z(t)^* B z(t)=z(t)^* X z(t)=\frac{t^2+2 t(1-t) \Re(v^* X u)}{\|t u+(1-t) v\|^2} . \quad (3.313)$$

方程 (3.313) 右侧的表达式是一个连续的实值函数，将 0 映射到 0，将 1 映射到 1。因此，必然存在至少一个 $t \in[0,1]$ 的选择，使得 $z(t)^* B z(t)=\lambda$。令 $w=z(t)$ 为这样的选择，使得 $w^* B w=\lambda$。显然 $w$ 是一个单位向量，并且

$$\begin{aligned} w^* A w & =(\alpha-\beta)\left(\frac{\beta}{\alpha-\beta}+w^* B w\right) \\ & =\beta+\lambda(\alpha-\beta)=\lambda \alpha+(1-\lambda) \beta . \end{aligned} \quad (3.314)$$

因此证明了 $\lambda \alpha+(1-\lambda) \beta \in \mathcal{N}(A)$。 $\square$

**定理 3.57**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，设 $V_0, V_1 \in \text{U}(\mathcal{X}, \mathcal{Y})$ 是等距映射，设 $\Phi_0, \Phi_1 \in \text{C}(\mathcal{X}, \mathcal{Y})$ 是定义为：

$$\Phi_0(X)=V_0 X V_0^* \quad \text{和} \quad \Phi_1(X)=V_1 X V_1^* \quad (3.315)$$

对于所有的 $X \in \text{L}(\mathcal{X})$。存在一个单位向量 $u \in \mathcal{X}$，使得

$$\left\|\lambda \Phi_{0}(u u^*)-(1-\lambda) \Phi_{1}(u u^*)\right\|_{1}=\left\|\lambda \Phi_{0}-(1-\lambda) \Phi_{1}\right\|_{\diamond} \quad (3.316)$$

对于每个 $\lambda \in [0, 1]$。

证明。使用恒等式 (1.178)，可以得到

$$\left\|\lambda \Phi_{0}(u u^*)-(1-\lambda) \Phi_{1}(u u^*)\right\|_{1} = \sqrt{1-4 \lambda(1-\lambda)|u^* V_0^* V_1 u|^2}, \quad (3.317)$$

对于每个单位向量 $u \in \mathcal{X}$。同样地，

$$\left\|\lambda(\Phi_0 \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(v v^*) - (1-\lambda)(\Phi_1 \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(v v^*)\right\|_1 = \sqrt{1-4 \lambda(1-\lambda)|v^*(V_0^* V_1 \otimes \mathbb{1}_{\mathcal{Z}}) v|^2} \quad (3.318)$$

对于每个复欧几里得空间 $\mathcal{Z}$ 和单位向量 $v \in \mathcal{X} \otimes \mathcal{Z}$。取 $\text{dim}(\mathcal{Z}) = \text{dim}(\mathcal{X})$，根据定理 3.53，存在一个单位向量 $v \in \mathcal{X} \otimes \mathcal{Z}$，使得

$$\left\|\lambda \Phi_{0}-(1-\lambda) \Phi_{1}\right\|_{\diamond}=\sqrt{1-4 \lambda(1-\lambda)|v^*(V_0^* V_1 \otimes \mathbb{1}_{\mathcal{Z}}) v|^2} \quad (3.319)$$

现在，我们可以观察到

$$v^*(V_0^* V_1 \otimes \mathbb{1}_{\mathcal{Z}}) v = \langle \rho, V_0^* V_1 \rangle \quad (3.320)$$

对于 $\rho = \text{Tr}_{\mathcal{Z}}(vv^*)$。通过考虑密度算符 $\rho$ 的谱分解，可以发现 (3.320) 表示的值是形式为 $w^* V_0^* V_1 w$ 的凸组合。这些值中的每一个都包含在 $V_0^* V_1$ 的数值范围内，因此根据 Toeplitz-Hausdorff 定理，必然存在一个单位向量 $u \in \mathcal{X}$ 使得

$$u^* V_0^* V_1 u = \langle \rho, V_0^* V_1 \rangle \quad (3.322)$$

根据 (3.317)，可以得出

$$\left\|\lambda \Phi_0(u u^*) - (1-\lambda) \Phi_1(u u^*)\right\|_1 = \left\|\lambda \Phi_0 - (1-\lambda) \Phi_1\right\|_{\diamond}. \quad (3.323)$$

观察到向量 $u$ 不依赖于 $\lambda$，证明完成。 $\square$

## 从信道到恒等映射的完全有界迹距离

再次回到示例 3.39，可以发现 Werner-Holevo 信道可以通过使用足够大的辅助寄存器完美地区分，但在没有使用辅助寄存器的情况下（当信道本身相对于足够大的寄存器定义时），它们几乎无法区分。Werner-Holevo 信道恰好具有另一个特点，即它们是高噪声信道：它们的输出对于每个可能的输入状态都接近完全混合态。

有人可能会问，当一个辅助寄存器对成功区分通道的最优概率产生戏剧性影响时，是否会发生类似的现象，其中一个通道是恒等通道。这是一个自然的问题，因为一个给定通道与恒等通道的接近程度可能在某些情况下是一个非常相关的优势指标。下面的定理证明了在这个设置中上述现象的局限性。特别地，该定理证明了在区分给定通道与恒等通道时使用辅助寄存器的潜在优势是与维度无关的。

**定理 3.58**。让 $\mathcal{X}$ 为一个复欧几里得空间，让 $\Phi \in \text{C}(\mathcal{X})$ 为一个通道，让 $\varepsilon \in [0, 1]$，并假设

$$\|\Phi(\rho)-\rho\|_1 \leq \varepsilon \quad (3.324)$$

对于每个密度算子 $\rho \in \text{D}(\mathcal{X})$，则成立

$$\|\Phi-\mathbb{1}_{\text{L}(\mathcal{X})}\|_\diamond \leq 2 \sqrt{\varepsilon} . \quad (3.325)$$

证明。从定理的假设可知，对于每个单位向量 $u \in \mathcal{X}$，有

$$\|\Phi(u u^*)-u u^*\|_1 \leq \varepsilon \quad (3.326)$$

因此

$$|\langle u u^*, \Phi(u u^*)-u u^* \rangle| \leq \varepsilon . \quad (3.327)$$

证明的第一主要步骤是建立类似的界限：

$$|\langle u v^*, \Phi(u v^*)-u v^* \rangle| \leq \varepsilon, \quad (3.328)$$

对于每对正交单位向量 $u, v \in \mathcal{X}$。为了实现这个目标，假设 $u, v \in \mathcal{X}$ 是正交单位向量，并定义一个单位向量

$$w_k=\frac{u+i^k v}{\sqrt{2}} \quad (3.329)$$对于每个 $k \in \{0, 1, 2, 3\}$。根据观察到的事实

$$uv^* = \frac{1}{2} \sum_{k=0}^3 i^k w_k w_k^*, \tag{3.330}$$

由此可见

$$\Phi(uv^*) - uv^* = \frac{1}{2} \sum_{k=0}^3 i^k \left( \Phi(w_k w_k^*) - w_k w_k^* \right). \tag{3.331}$$

因为一个无迹厄米算子的谱范数最多为其迹范数的一半，所以

$$\begin{aligned} \| \Phi(uv^*) - uv^* \| &\le \frac{1}{2} \sum_{k=0}^3 \| \Phi(w_k w_k^*) - w_k w_k^* \| \\ &\le \frac{1}{4} \sum_{k=0}^3 \| \Phi(w_k w_k^*) - w_k w_k^* \|_1 \le \varepsilon. \end{aligned} \tag{3.332}$$

这意味着所需的界限 (3.328)。现在，让 $z \in \mathcal{X} \otimes \mathcal{X}$ 是一个单位向量，表示为 Schmidt 分解的形式

$$z = \sum_{a \in \Sigma} \sqrt{p(a)} x_a \otimes y_a, \tag{3.333}$$

对于 $\Sigma$ 是一个字母表，$\{x_a : a \in \Sigma\}$ 和 $\{y_a : a \in \Sigma\}$ 是 $\mathcal{X}$ 的正交子集，且 $p \in \mathcal{P}(\Sigma)$ 是一个概率向量。它成立

$$\left\langle zz^*, \left( \Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})} \right)(zz^*) \right\rangle = \sum_{a,b \in \Sigma} p(a) p(b) \left\langle x_a x_b^*, \Phi(x_a x_b^*) \right\rangle, \tag{3.334}$$

因此，根据三角不等式和上述界限 (3.327) 和 (3.328)，

$$\begin{aligned} 1 - \left\langle zz^*, \left( \Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})} \right)(zz^*) \right\rangle &= \left| \left\langle zz^*, \left( \Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})} \right)(zz^*) - zz^* \right\rangle \right| \\ &\le \sum_{a,b \in \Sigma} p(a) p(b) \left| \left\langle x_a x_b^*, \Phi(x_a x_b^*) - x_a x_b^* \right\rangle \right| \le \varepsilon. \end{aligned} \tag{3.335}$$

使用命题 3.13 给出的当其中一个参数的秩等于一时的保真度函数表达式，可以得出

$$F\left( \left( \Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})} \right)(zz^*), zz^* \right) \ge \sqrt{1 - \varepsilon}. \tag{3.336}$$

因此，根据 Fuchs-van de Graaf 不等式之一（定理 3.36），可得

$$\begin{aligned} \left\| (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})})(zz^*) - zz^* \right\|_1 &\leq 2 \sqrt{1 - F\left( (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})})(zz^*), zz^* \right)^2} \leq 2 \sqrt{\varepsilon}. \end{aligned} \tag{3.337}$$

因为 $\Phi - \mathbb{1}_{\text{L}(\mathcal{X})}$ 是一个保持共轭对称性的映射，根据定理 3.53，得出结论。 $\square$

### 3.3.4 完全有界迹范数的性质

本节讨论完全有界迹范数的其他性质。介绍了完全有界迹范数的几种替代特征，以及关于具有有界 Choi 秩的映射的完全有界迹范数的定理。

#### 完全正态映射之间的最大输出保真度

可以通过两个从给定映射派生的完全正态映射之间的最大输出保真度来表征映射的完全有界迹范数。最大输出保真度定义如下。

**定义 3.59.** 让 $\Psi_0, \Psi_1 \in \text{CP}(\mathcal{X}, \mathcal{Y})$ 为完全正态映射，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。$\Psi_0$ 和 $\Psi_1$ 之间的最大输出保真度被定义为

$$F_{\max}(\Psi_0, \Psi_1) = \max_{\rho_0, \rho_1 \in \text{D}(\mathcal{X})} F\left( \Psi_0(\rho_0), \Psi_1(\rho_1) \right). \tag{3.338}$$

对于任意选择形式为 $u, v \in \mathcal{X} \otimes \mathcal{Y}$ 的向量，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是任意复欧几里得空间，推论 3.24 表明

$$\left\| \text{Tr}_{\mathcal{Y}}(uv^*) \right\|_1 = F\left( \text{Tr}_{\mathcal{X}}(uu^*), \text{Tr}_{\mathcal{X}}(vv^*) \right). \tag{3.339}$$

这个事实的扩展提供了最大输出保真度和完全有界迹范数之间的联系。在考虑这个扩展时，将下面引理所代表的事实隔离出来是方便的。

**引理 3.60.** 设 $A_0, A_1 \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 为算子，其中 $\mathcal{X}, \mathcal{Y},$ 和 $\mathcal{Z}$ 是复欧几里得空间，设 $\Psi_0, \Psi_1 \in \text{CP}(\mathcal{X}, \mathcal{Z})$ 和 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为定义的映射：

$$\begin{aligned} \Psi_0(X) &= \text{Tr}_{\mathcal{Y}}(A_0 X A_0^*) \\ \Psi_1(X) &= \text{Tr}_{\mathcal{Y}}(A_1 X A_1^*) \end{aligned} \tag{3.340}$$

和

$$\Phi(X) = \text{Tr}_{\mathcal{Z}}(A_0 X A_1^*) \tag{3.341}$$

对于每个算子 $X \in \text{L}(\mathcal{X})$。同时让 $\mathcal{W}$ 作为一个复欧几里得空间，并且让 $u_0, u_1 \in \mathcal{X} \otimes \mathcal{W}$ 成为单位向量。它满足

$$\|(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(u_0 u_1^*)\|_1 = F\left(\Psi_0\left(\text{Tr}_{\mathcal{W}}(u_0 u_0^*)\right), \Psi_1\left(\text{Tr}_{\mathcal{W}}(u_1 u_1^*)\right)\right). \tag{3.342}$$

证明：让 $W \in \text{U}(\mathcal{Y} \otimes \mathcal{Z} \otimes \mathcal{W}, \mathcal{Z} \otimes \mathcal{Y} \otimes \mathcal{W})$ 成为由下式定义的算子：

$$W(y \otimes z \otimes w) = z \otimes y \otimes w, \tag{3.343}$$

对于所有的 $y \in \mathcal{Y}, z \in \mathcal{Z},$ 和 $w \in \mathcal{W}$ 成立。换句话说，$W$ 表示了张量因子的重新排序，从 $\mathcal{Y} \otimes \mathcal{Z} \otimes \mathcal{W}$ 到 $\mathcal{Z} \otimes \mathcal{Y} \otimes \mathcal{W}$。很明显，有

$$\begin{aligned} \left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{W})}\right)(u_0 u_1^*) &= \text{Tr}_{\mathcal{Z}}\left((A_0 \otimes \mathbb{1}_{\mathcal{W}})u_0 u_1^*(A_1^* \otimes \mathbb{1}_{\mathcal{W}})\right) \\ &= \text{Tr}_{\mathcal{Z}}\left(W(A_0 \otimes \mathbb{1}_{\mathcal{W}})u_0 u_1^*(A_1^* \otimes \mathbb{1}_{\mathcal{W}})W^*\right). \end{aligned} \tag{3.344}$$

应用推论 3.24，得到

$$\begin{aligned} \|(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(u_0 u_1^*)\|_1 &= F\left(\text{Tr}_{\mathcal{Y} \otimes \mathcal{W}}(W(A_0 \otimes \mathbb{1}_{\mathcal{W}})u_0 u_0^*(A_0^* \otimes \mathbb{1}_{\mathcal{W}})W^*), \text{Tr}_{\mathcal{Y} \otimes \mathcal{W}}(W(A_1 \otimes \mathbb{1}_{\mathcal{W}})u_1 u_1^*(A_1^* \otimes \mathbb{1}_{\mathcal{W}})W^*)\right) \\ &= F(\text{Tr}_{\mathcal{Y}}(A_0 \text{Tr}_{\mathcal{W}}(u_0 u_0^*) A_0^*), \text{Tr}_{\mathcal{Y}}(A_1 \text{Tr}_{\mathcal{W}}(u_1 u_1^*) A_1^*)) \\ &= F(\Psi_0(\text{Tr}_{\mathcal{W}}(u_0 u_0^*)), \Psi_1(\text{Tr}_{\mathcal{W}}(u_1 u_1^*))) \end{aligned} \tag{3.345}$$

如所需。 $\square$

**定理 3.61.** 设 $A_0, A_1 \in \mathrm{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 为算子，其中 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间，且 $\Psi_0, \Psi_1 \in \mathrm{CP}(\mathcal{X}, \mathcal{Z})$ 以及 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 为定义的映射

$$\begin{aligned} \Psi_0(X) &= \mathrm{Tr}_{\mathcal{Y}}(A_0 X A_0^*) \\ \Psi_1(X) &= \mathrm{Tr}_{\mathcal{Y}}(A_1 X A_1^*) \end{aligned} \tag{3.346}$$

和

$$\Phi(X) = \mathrm{Tr}_{\mathcal{Z}}(A_0 X A_1^*) \tag{3.347}$$

对于每个算子 $X \in \mathrm{L}(\mathcal{X})$，都成立

$$\||\Phi|\|_1 = F_{\max}(\Psi_0, \Psi_1). \tag{3.348}$$

证明：设 $\mathcal{W}$ 为一个复欧几里得空间，其维度为 $\text{dim}(\mathcal{W}) = \text{dim}(\mathcal{X})$。根据命题 3.47 和引理 3.60，有

$$\begin{aligned} \||\Phi|\|_1 &= \max_{u_0, u_1 \in \mathcal{S}(\mathcal{X} \otimes \mathcal{W})} \|(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})})(u_0 u_1^*)\|_1 \\ &= \max_{u_0, u_1 \in \mathcal{S}(\mathcal{X} \otimes \mathcal{W})} F\left(\Psi_0\left(\mathrm{Tr}_{\mathcal{W}}(u_0 u_0^*)\right), \Psi_1\left(\mathrm{Tr}_{\mathcal{W}}(u_1 u_1^*)\right)\right) \\ &= \max_{\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})} F(\Psi_0(\rho_0), \Psi_1(\rho_1)) \\ &= F_{\max}(\Psi_0, \Psi_1), \end{aligned} \tag{3.349}$$

如所需。 $\square$

**注 3.62.** 定理 3.61 的证明建立了一种连接，这种连接存在于在下述表达式中达到最大值的密度算子 $\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})$ 的选择

$$F_{\max}(\Psi_0, \Psi_1) = \max_{\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})} F(\Psi_0(\rho_0), \Psi_1(\rho_1)) \tag{3.350}$$

以及在下述表达式中达到最大值的向量 $u_0, u_1 \in \mathcal{S}(\mathcal{X} \otimes \mathcal{W})$ 的选择之间

$$\||\Phi|\|_1 = \max_{u_0, u_1 \in \mathcal{S}(\mathcal{X} \otimes \mathcal{W})} \|(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})})(u_0 u_1^*)\|_1. \tag{3.351}$$

具体来说，对于任意选择的单位向量 $u_0, u_1 \in \mathcal{S}(\mathcal{X} \otimes \mathcal{W})$，可以取

$$\rho_0 = \mathrm{Tr}_{\mathcal{W}}(u_0 u_0^*) \quad \text{和} \quad \rho_1 = \mathrm{Tr}_{\mathcal{W}}(u_1 u_1^*), \tag{3.352}$$

而且，对于任意选择的密度算符 $\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})$，可以取 $u_0, u_1 \in \mathcal{S}(\mathcal{X} \otimes \mathcal{W})$ 分别作为 $\rho_0, \rho_1$ 的任意纯化，两种情况下上述表达式得到相等的值。

通过将定理 3.61 与完全有界迹范数关于张量积的乘性（定理 3.51）结合起来，可以得出最大输出保真度也具有关于张量积的乘性。

**推论 3.63.** 设 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0$ 和 $\mathcal{Y}_1$ 为复欧几里得空间，且 $\Phi_0, \Psi_0 \in \text{CP}(\mathcal{X}_0, \mathcal{Y}_0)$ 且 $\Phi_1, \Psi_1 \in \text{CP}(\mathcal{X}_1, \mathcal{Y}_1)$ 为完全正态映射。有以下关系

$$F_{\max}(\Phi_0 \otimes \Phi_1, \Psi_0 \otimes \Psi_1) = F_{\max}(\Phi_0, \Psi_0) F_{\max}(\Phi_1, \Psi_1). \tag{3.353}$$

这个推论陈述了一个简单但不一定明显的事实：两个完全正态乘积映射之间的最大输出保真度是在乘积态输入下实现的。这与其他一些感兴趣的量（如量子通道的最小输出熵，在第 7 章中讨论）相比有所不同，那些量通常不满足张量积的这种简单乘性。

### 用于最大输出保真度的半定规划

自然而然地会问，给定映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 的完全有界迹范数的值 $\||\Phi|\|_1$ 是否可以高效计算。虽然没有已知闭式表达式能表示这个值，但它等于一个半定规划的最优值，该半定规划在映射 $\Phi$ 的简单描述下有一个简单的形式。特别地，当定理 3.61 与第 3.1.2 节中讨论的用于保真度函数的半定规划相结合时，可以得到一个用于完全有界迹范数的半定规划。

这使得可以使用计算机高效计算值 $\||\Phi|\|_1$，并且通过半定规划对偶性的使用进行高效的验证。

更详细地说，假设 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 是一个映射，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，并且假设 $\Phi$ 的 Stinespring 表示已知：

$$\Phi(X) = \text{Tr}_{\mathcal{Z}}(A_0 X A_1^*) \tag{3.354}$$

对于所有的算子 $X \in \text{L}(\mathcal{X})$，其中 $\mathcal{Z}$ 是一个复欧几里得空间，$A_0, A_1 \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 是算子。定义完全正态映射 $\Psi_0, \Psi_1 \in \text{CP}(\mathcal{X}, \mathcal{Z})$ 为

$$\Psi_0(X) = \text{Tr}_{\mathcal{Y}}(A_0 X A_0^*) \quad \text{和} \quad \Psi_1(X) = \text{Tr}_{\mathcal{Y}}(A_1 X A_1^*) \tag{3.355}$$

对于所有的 $X \in \mathrm{L}(\mathcal{X})$，考虑以下原始问题的半定规划：

### 原始问题

**最大化：** $\frac{1}{2} \operatorname{Tr}(Y) + \frac{1}{2} \operatorname{Tr}(Y^*)$
**受限于：** $\begin{pmatrix} \Psi_0(\rho_0) & Y \\ Y^* & \Psi_1(\rho_1) \end{pmatrix} \ge 0$
$\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X}), Y \in \mathrm{L}(\mathcal{Z})$。

这样的半定规划可以用更正式的方式表达，根据第1.2.2节中给出的半定规划的定义，可以如下表示。首先，定义一个保持厄米性的映射：
$$\Xi: \mathrm{L}(\mathcal{X} \oplus \mathcal{X} \oplus \mathcal{Z} \oplus \mathcal{Z}) \rightarrow \mathrm{L}(\mathbb{C} \oplus \mathbb{C} \oplus \mathcal{Z} \oplus \mathcal{Z}) \qquad (3.356)$$
作为：
$$\begin{aligned} \Xi & \begin{pmatrix} X_0 & \cdot & \cdot & \cdot \\ \cdot & X_1 & \cdot & \cdot \\ \cdot & \cdot & Z_0 & \cdot \\ \cdot & \cdot & \cdot & Z_1 \end{pmatrix} \\ &= \frac{1}{2} \begin{pmatrix} \operatorname{Tr}(X_0) & 0 & 0 & 0 \\ 0 & \operatorname{Tr}(X_1) & 0 & 0 \\ 0 & 0 & Z_0 - \Psi_0(X_0) & 0 \\ 0 & 0 & 0 & Z_1 - \Psi_1(X_1) \end{pmatrix} \end{aligned} \qquad (3.357)$$
对于所有的 $X_0, X_1 \in \mathrm{L}(\mathcal{X})$ 和 $Z_0, Z_1 \in \mathrm{L}(\mathcal{Z})$，其中的点表示 $\Xi$ 不依赖于适当选择的空间上的运算符。

然后，可以定义 $A \in \operatorname{Herm}(\mathcal{X} \oplus \mathcal{X} \oplus \mathcal{Z} \oplus \mathcal{Z})$ 和 $B \in \operatorname{Herm}(\mathbb{C} \oplus \mathbb{C} \oplus \mathcal{Z} \oplus \mathcal{Z})$ 为：
$$A = \frac{1}{2} \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & \mathbb{1} \\ 0 & 0 & \mathbb{1} & 0 \end{pmatrix} \text{ 和 } B = \frac{1}{2} \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}. \qquad (3.358)$$

很明显，上述原始问题等价于在所有满足约束条件 $\Xi(X) = B$ 的选择中最大化数量 $\langle A, X \rangle$：
$$X = \begin{pmatrix} X_0 & \cdot & \cdot & \cdot \\ \cdot & X_1 & \cdot & \cdot \\ \cdot & \cdot & Z_0 & Y \\ \cdot & \cdot & Y^* & Z_1 \end{pmatrix} \in \text{Pos}(\mathcal{X} \oplus \mathcal{X} \oplus \mathcal{Z} \oplus \mathcal{Z}) \quad (3.359)$$
其对偶映射 $\Xi^*$ 为：
$$\begin{aligned} \Xi^* \begin{pmatrix} \lambda_0 & \cdot & \cdot & \cdot \\ \cdot & \lambda_1 & \cdot & \cdot \\ \cdot & \cdot & Z_0 & \cdot \\ \cdot & \cdot & \cdot & Z_1 \end{pmatrix} \\ &= \frac{1}{2} \begin{pmatrix} \lambda_0 \mathbb{1}_{\mathcal{X}} - \Psi_0^*(Z_0) & 0 & 0 & 0 \\ 0 & \lambda_1 \mathbb{1}_{\mathcal{X}} - \Psi_1^*(Z_1) & 0 & 0 \\ 0 & 0 & Z_0 & 0 \\ 0 & 0 & 0 & Z_1 \end{pmatrix}, \end{aligned} \quad (3.360)$$
因此，对应于半定规划 $(\Xi, A, B)$ 的对偶问题是在条件下最小化数量 $(\lambda_0 + \lambda_1)/2$：
$$\lambda_0 \mathbb{1}_{\mathcal{X}} \geq \Psi_0^*(Z_0) \text{ 和 } \lambda_1 \mathbb{1}_{\mathcal{X}} \geq \Psi_1^*(Z_1), \quad (3.361)$$
其中 $Z_0, Z_1 \in \text{Herm}(\mathcal{Z})$ 是满足以下条件的厄米算子：
$$\begin{pmatrix} Z_0 & \mathbb{1} \\ \mathbb{1} & Z_1 \end{pmatrix} \geq 0. \quad (3.362)$$

观察到 $Z_0$ 和 $Z_1$ 必须是正定的以满足 (3.362)，且 $\Psi_0^*$ 和 $\Psi_1^*$ 是正算子映射，可以得到以下对偶问题的陈述：

### 对偶问题

**最小化：** $\frac{1}{2} \|\Psi_0^*(Z_0)\| + \frac{1}{2} \|\Psi_1^*(Z_1)\|$
**受限于：** $\begin{pmatrix} Z_0 & -\mathbb{1}_{\mathcal{Z}} \\ -\mathbb{1}_{\mathcal{Z}} & Z_1 \end{pmatrix} \geq 0$
$Z_0, Z_1 \in \text{Pd}(\mathcal{Z})$。

为了证明这个半定规划的强对偶性成立，可以观察到原始问题是可行的，对偶问题是严格可行的。关于刚刚描述的半定规划的形式规范，可以得到算符：
$$\begin{pmatrix} \rho_0 & 0 & 0 & 0 \\ 0 & \rho_1 & 0 & 0 \\ 0 & 0 & \Psi_0(\rho_0) & 0 \\ 0 & 0 & 0 & \Psi_1(\rho_1) \end{pmatrix} \qquad (3.363)$$
对于任意选择的密度算符 $\rho_0, \rho_1 \in \text{D}(\mathcal{X})$，原始问题是原始可行的。同时，对偶问题是严格可行的：算符
$$\begin{pmatrix} \lambda_0 & 0 & 0 & 0 \\ 0 & \lambda_1 & 0 & 0 \\ 0 & 0 & \mathbb{1}_{\mathcal{Z}} & 0 \\ 0 & 0 & 0 & \mathbb{1}_{\mathcal{Z}} \end{pmatrix} \qquad (3.364)$$
只要 $\lambda_0 > \|\Psi_0^*(\mathbb{1}_{\mathcal{Z}})\|$ 且 $\lambda_1 > \|\Psi_1^*(\mathbb{1}_{\mathcal{Z}})\|$，对偶问题就是严格对偶可行的。根据斯莱特定理（定理1.13），原始问题和对偶问题的最优值相等，并且原始问题的最优值可以通过选择一个原始可行算符来实现。

半定规划的最优值与完全有界迹范数 $\|\Phi\|_{\diamond}$ 一致，这是根据定理3.61和定理3.17得出的结论。需要注意的是，上述的对偶问题可以进一步简化为：

### 对偶问题（简化）

**最小化：** $\frac{1}{2} \|\Psi_0^*(Z)\| + \frac{1}{2} \|\Psi_1^*(Z^{-1})\|$
**约束条件：** $Z \in \text{Pd}(\mathcal{Z})$。

为了验证这个问题与上述对偶问题具有相同的最优值，可以首先观察到
$$\begin{pmatrix} Z_0 & -\mathbb{1} \\ -\mathbb{1} & Z_1 \end{pmatrix} \qquad (3.365)$$
是正半定的当且仅当 $Z_0$ 和 $Z_1$ 都是正定的，并且满足 $Z_1 \ge Z_0^{-1}$。对于任何这样选择的 $Z_0$ 和 $Z_1$，不等式
$$\| \Psi_1^*(Z_1) \| \ge \| \Psi_1^*(Z_0^{-1}) \| \tag{3.366}$$
由于 $\Psi_1^*$ 的正性而成立，这意味着将注意力限制在 $Z_0 = Z$ 和 $Z_1 = Z^{-1}$ 的算子 $Z \in \text{Pd}(\mathcal{Z})$ 上没有损失。上述简化的对偶问题具有最优值 $\|\Phi\|_{\diamond}$，可以以下定理的形式陈述。

**定理3.64.** 设 $A_0, A_1 \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 为算子，其中 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 是复欧几里得空间，$\Psi_0, \Psi_1 \in \text{CP}(\mathcal{X}, \mathcal{Z})$ 且 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为定义的映射：
$$\begin{aligned} \Psi_0(X) &= \text{Tr}_{\mathcal{Y}} \left( A_0 X A_0^* \right) \\ \Psi_1(X) &= \text{Tr}_{\mathcal{Y}} \left( A_1 X A_1^* \right) \end{aligned} \tag{3.367}$$
和
$$\Phi(X) = \text{Tr}_{\mathcal{Z}} \left( A_0 X A_1^* \right) \tag{3.368}$$
对于每个算子 $X \in \text{L}(\mathcal{X})$，它成立：
$$\| \Phi \|_{\diamond} = \inf_{Z \in \text{Pd}(\mathcal{Z})} \left( \frac{1}{2} \| \Psi_0^*(Z) \| + \frac{1}{2} \| \Psi_1^*(Z^{-1}) \| \right). \tag{3.369}$$

## 完全有界迹范数的谱范数表征

考虑一个映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。根据定理2.22，对于给定的复欧几里得空间 $\mathcal{Z}$，$\Phi$ 具有 Stinespring 表示：
$$\Phi(X) = \text{Tr}_{\mathcal{Z}} \left( A_0 X A_1^* \right) \tag{3.370}$$
当且仅当 $\mathcal{Z}$ 的维度至少与 $\Phi$ 的 Choi 秩一样大。对于所有算子 $X \in \text{L}(\mathcal{X})$，一个等价条件是：
$$J(\Phi) = \text{Tr}_{\mathcal{Z}} \left( \text{vec}(A_0) \text{vec}(A_1)^* \right). \tag{3.371}$$
正如下一个定理所述，$\Phi$ 的完全有界迹范数等于所有这样的 $A_0$ 和 $A_1$ 的乘积 $\| A_0 \| \| A_1 \|$ 的下确界。

**定理3.65 (Smith).** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为一个映射，$\mathcal{Z}$ 为一个满足 $\text{dim}(\mathcal{Z}) \ge \text{rank}(J(\Phi))$ 的复欧几里得空间，且
$$\mathcal{K}_\Phi = \left\{ (A_0, A_1) \in \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z}) \times \text{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z}) : J(\Phi) = \text{Tr}_{\mathcal{Z}} \left( \text{vec}(A_0) \text{vec}(A_1)^* \right) \right\} \quad (3.372)$$
有以下关系：
$$\| \Phi \|_{\diamond} = \inf_{(A_0, A_1) \in \mathcal{K}_\Phi} \| A_0 \| \| A_1 \|. \quad (3.373)$$

**证明。** 存在一对单位向量 $u, v \in \mathcal{X} \otimes \mathcal{X}$ 使得，对于任意一对算子 $(A_0, A_1) \in \mathcal{K}_\Phi$，有
$$\| \Phi \|_{\diamond} = \left\| \text{Tr}_{\mathcal{Z}} \left( (A_0 \otimes \mathbb{1}_{\mathcal{X}}) uv^* (A_1 \otimes \mathbb{1}_{\mathcal{X}})^* \right) \right\|_1. \quad (3.374)$$
根据迹范数在部分迹下的单调性 (1.177) 和谱范数关于张量积的乘性，可得
$$\begin{aligned} \| \Phi \|_{\diamond} &\le \| (A_0 \otimes \mathbb{1}_{\mathcal{X}}) uv^* (A_1 \otimes \mathbb{1}_{\mathcal{X}})^* \|_1 \\ &= \| (A_0 \otimes \mathbb{1}_{\mathcal{X}}) u \| \| (A_1 \otimes \mathbb{1}_{\mathcal{X}}) v \| \\ &\le \| A_0 \otimes \mathbb{1}_{\mathcal{X}} \| \| A_1 \otimes \mathbb{1}_{\mathcal{X}} \| \\ &= \| A_0 \| \| A_1 \|. \end{aligned} \quad (3.375)$$
由于这个不等式对于每一对 $(A_0, A_1) \in \mathcal{K}_\Phi$ 都成立，因此
$$\| \Phi \|_{\diamond} \le \inf_{(A_0, A_1) \in \mathcal{K}_\Phi} \| A_0 \| \| A_1 \|. \quad (3.376)$$

剩下的是证明逆不等式。为此，固定任意一对算子 $(B_0, B_1) \in \mathcal{K}_\Phi$，并定义 $\Psi_0, \Psi_1 \in \text{CP}(\mathcal{X}, \mathcal{Z})$ 为
$$\Psi_0(X) = \text{Tr}_{\mathcal{Y}} (B_0 X B_0^*) \quad \text{和} \quad \Psi_1(X) = \text{Tr}_{\mathcal{Y}} (B_1 X B_1^*) \quad (3.377)$$
对于所有 $X \in \text{L}(\mathcal{X})$，使得
$$\Psi_0^*(Z) = B_0^* (\mathbb{1}_{\mathcal{Y}} \otimes Z) B_0 \quad \text{和} \quad \Psi_1^*(Z) = B_1^* (\mathbb{1}_{\mathcal{Y}} \otimes Z) B_1 \quad (3.378)$$
对于每个 $Z \in \text{L}(\mathcal{Z})$。根据定理 3.64，表达式 (3.369) 成立。对于任意选择的正实数 $\varepsilon > 0$，必然存在一个正定算子 $Z \in \text{Pd}(\mathcal{Z})$ 使得
$$\frac{1}{2} \| \Psi_0^*(Z) \| + \frac{1}{2} \| \Psi_1^*(Z^{-1}) \| < \| \Phi \|_{\diamond} + \varepsilon. \quad (3.379)$$
根据算术-几何平均不等式，可以得出
$$\sqrt{\left\|\Psi_{0}^{*}(Z)\right\|} \sqrt{\left\|\Psi_{1}^{*}\left(Z^{-1}\right)\right\|} < \|\Phi\|_{\diamond} + \varepsilon. \quad (3.380)$$
设置
$$A_{0}=\left(\mathbb{1}_{\mathcal{Y}} \otimes Z^{\frac{1}{2}}\right) B_{0} \text { 和 } A_{1}=\left(\mathbb{1}_{\mathcal{Y}} \otimes Z^{-\frac{1}{2}}\right) B_{1}, \quad (3.381)$$
根据迹的循环性质，可以得出 $(A_0, A_1) \in \mathcal{K}_{\Phi}$。此外，还有
$$\begin{aligned} \left\|A_{0}\right\|\left\|A_{1}\right\| &=\sqrt{\left\|A_{0}^{*} A_{0}\right\|} \sqrt{\left\|A_{1}^{*} A_{1}\right\|} \\ &=\sqrt{\left\|\Psi_{0}^{*}(Z)\right\|} \sqrt{\left\|\Psi_{1}^{*}\left(Z^{-1}\right)\right\|} < \|\Phi\|_{\diamond} + \varepsilon \end{aligned} \quad (3.382)$$
由于证明了对于任意选择的 $\varepsilon > 0$，都存在一对算子 $(A_0, A_1) \in \mathcal{K}_{\Phi}$ 满足不等式 (3.382)，因此
$$\inf _{\left(A_{0}, A_{1}\right) \in \mathcal{K}_{\Phi}}\left\|A_{0}\right\|\left\|A_{1}\right\| \leq \|\Phi\|_{\diamond}, \quad (3.383)$$
证明完成。 $\square$

## 具有有界 Choi 秩的映射的完全有界迹范数

对于给定的映射 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 和一个复欧几里得空间 $\mathcal{Z}$，根据定理3.49，有
$$\left\|\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\right\|_{1} \leq \|\Phi\|_{\diamond}, \quad (3.384)$$
在 $\text{dim}(\mathcal{Z}) \geq \text{dim}(\mathcal{X})$ 的条件下，等式成立。如果 $\text{dim}(\mathcal{Z}) < \text{dim}(\mathcal{X})$，则等式可能不成立。例如，对于任意复欧几里得空间 $\mathcal{X}$ 上的转置映射 $\mathrm{T}(\mathcal{X}) = \mathcal{X}^{\mathrm{T}}$，有
$$\left\|\mathrm{T} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\right\|_{1} = \min \{ \text{dim}(\mathcal{X}), \text{dim}(\mathcal{Z}) \} \quad (3.385)$$
对于每个复欧几里得空间 $\mathcal{Z}$，等式成立。

然而，在一个不同且通常不可比较的假设下，即 $\mathcal{Z}$ 的维度至少与 $\Phi$ 的 Choi 秩一样大，等式 (3.384) 依然成立，如下定理所述。

## 定理 3.66 (Timoney)
设 $\mathcal{X}$, $\mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间，假设 $\Phi \in \text{T} (\mathcal{X}, \mathcal{Y})$ 为一个映射，并且假设 $\dim(\mathcal{Z}) \ge \text{rank} (J(\Phi))$。则成立
$$ \|\| \Phi \|\|_1 = \| \Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})} \|_1. \quad (3.386) $$

下面将介绍定理 3.66 的证明，使用以下引理。

### 引理 3.67
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{T} (\mathcal{X}, \mathcal{Y})$ 为一个正定映射，$P \in \text{Pos} (\mathcal{Y})$ 为一个非零正半定算子，满足对于某个密度算子 $\rho \in \text{D} (\mathcal{X})$，有 $P = \Phi(\rho)$。存在一个密度算子 $\sigma \in \text{D} (\mathcal{X})$，满足 $\text{rank} (\sigma) \le \text{rank} (P)$，并且满足 $P = \Phi(\sigma)$。

**证明。** 定义一个集合
$$ \mathcal{C} = \{ \tilde{\zeta} \in \text{D}(\mathcal{X}) : \Phi(\tilde{\zeta}) = P \}. \quad (3.387) $$
根据引理的假设，集合 $\mathcal{C}$ 是非空的，而且显然是紧致且凸的。因此，必然存在一个 $\mathcal{C}$ 的极点。设 $\sigma$ 为这样的极点，设 $r = \text{rank}(\sigma)$。我们将证明 $r \le \text{rank}(P)$，这足以证明引理。

设 $m = \text{rank}(P)$，$\Pi$ 为投影到 $\text{im}(P)$ 的投影算子。定义一个线性映射 $\Psi: \text{Herm}(\mathcal{X}) \to \text{Herm}(\text{im}(P) \oplus \mathbb{C})$ 为
$$ \Psi(H) = \begin{pmatrix} \Pi \Phi(H) \Pi & 0 \\ 0 & \langle \mathbb{1}_{\mathcal{Y}} - \Pi, \Phi(H) \rangle \end{pmatrix} \quad (3.388) $$
对于所有 $H \in \text{Herm}(\mathcal{X})$。映射 $\Psi$ 的像的维数最多为 $m^2 + 1$，因此 $\Psi$ 的核 $\ker(\Psi)$ 是 $\text{Herm}(\mathcal{X})$ 的子空间，其维数至少为 $n^2 - m^2 - 1$（其中 $n = \dim(\mathcal{X})$）。还定义一个子空间 $\mathcal{W} \subseteq \text{Herm}(\mathcal{X})$ 为
$$ \mathcal{W} = \left\{ H \in \text{Herm}(\mathcal{X}) : \text{im} (H) \subseteq \text{im}(\sigma) \text{ 且 } \text{Tr} (H) = 0 \right\}. \quad (3.389) $$
$\mathcal{W}$ 的维度等于 $r^2 - 1$。

现在考虑任意的算符 $H \in \ker(\Psi) \cap \mathcal{W}$。由于 $\text{im}(H) \subseteq \text{im}(\sigma)$ 且 $\sigma$ 是半正定的，因此存在一个正实数 $\varepsilon > 0$，使得 $\sigma + \varepsilon H$ 和 $\sigma - \varepsilon H$ 都是半正定的。由于 $H$ 是无迹的，所以 $\sigma + \varepsilon H$ 和 $\sigma - \varepsilon H$ 都是密度算符。根据假设 $H \in \ker(\Psi)$，有 $\langle \mathbb{1}_{\mathcal{Y}} - \Pi, \Phi(H) \rangle = 0$，因此
$$ \langle \mathbb{1}_{\mathcal{Y}} - \Pi, \Phi(\sigma + \varepsilon H) \rangle = \langle \mathbb{1}_{\mathcal{Y}} - \Pi, P + \varepsilon \Phi(H) \rangle = 0. \quad (3.390) $$
通过 $\Phi$ 的正性，可以得出
$$\Phi(\sigma+\varepsilon H)=\Pi \Phi(\sigma+\varepsilon H) \Pi=P+\varepsilon \Pi \Phi(H) \Pi=P. \quad(3.391)$$
通过类似的推理，$\Phi(\sigma-\varepsilon H)=P$。因此，已经证明了 $\sigma+\varepsilon H$ 和 $\sigma-\varepsilon H$ 都是 $\mathcal{C}$ 的元素；但是鉴于 $\sigma$ 被选择为 $\mathcal{C}$ 的极点，并且
$$\frac{1}{2}(\sigma+\varepsilon H)+\frac{1}{2}(\sigma-\varepsilon H)=\sigma, \quad(3.392)$$
可以得出 $H=0$。因此，子空间 $\ker(\Psi) \cap \mathcal{W}$ 的维度必须为 $0$。

最后，鉴于 $\text{Herm}(\mathcal{X})$ 的维度为 $n^2$, $\ker(\Psi)$ 的维度至少为 $n^2-m^2-1$, $\mathcal{W}$ 的维度为 $r^2-1$, 并且 $\ker(\Psi) \cap \mathcal{W}$ 的维度为 $0$, 可以得出
$$\left(n^2-m^2-1\right)+\left(r^2-1\right) \leq n^2, \quad(3.393)$$
因此
$$r^2 \leq m^2+2. \quad(3.394)$$
由于 $r$ 和 $m$ 是正整数，可得 $r \leq m$，从而完成了证明。 $\square$

**定理 3.66 的证明。** 可以选择算子 $A_0, A_1 \in \mathrm{L}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 使得
$$\Phi(X)=\operatorname{Tr}_{\mathcal{Z}}\left(A_0 X A_1^*\right) \quad(3.395)$$
对于所有 $X \in \mathrm{L}(\mathcal{X})$。根据定理 2.22，由定理 3.61 可得
$$\|\|\| \Phi \|\|\|_1 = \mathrm{F}_{\max}\left(\Psi_0, \Psi_1\right) \quad(3.396)$$
对于 $\Psi_0, \Psi_1 \in \operatorname{CP}(\mathcal{X}, \mathcal{Z})$，它们是由完全正映射定义的
$$\Psi_0(X)=\operatorname{Tr}_{\mathcal{Y}}\left(A_0 X A_0^*\right) \quad \text{ 和 } \quad \Psi_1(X)=\operatorname{Tr}_{\mathcal{Y}}\left(A_1 X A_1^*\right) \quad(3.397)$$
对于所有 $X \in \mathrm{L}(\mathcal{X})$。设 $\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})$ 为满足条件的密度算子
$$\mathrm{F}\left(\Psi_0\left(\rho_0\right), \Psi_1\left(\rho_1\right)\right)=\mathrm{F}_{\max}\left(\Psi_0, \Psi_1\right)=\|\|\| \Phi \|\|\|_1. \quad(3.398)$$
算子 $P_0=\Psi_0\left(\rho_0\right)$ 和 $P_1=\Psi_1\left(\rho_1\right)$ 是 $\operatorname{Pos}(\mathcal{Z})$ 的元素，因此它们的秩不超过 $\mathcal{Z}$ 的维度。由引理 3.67 可知，存在密度算子 $\sigma_0, \sigma_1 \in \mathrm{D}(\mathcal{X})$，其秩均不超过 $\mathcal{Z}$ 的维度，并且满足
$$\Psi_0(\sigma_0) = P_0 \text{ 和 } \Psi_1(\sigma_1) = P_1. \quad (3.399)$$
因此，可以得到
$$\mathrm{F}(\Psi_0(\sigma_0), \Psi_1(\sigma_1)) = \|\| \Phi \|\|_1. \quad (3.400)$$
因为 $\sigma_0$ 和 $\sigma_1$ 的秩最多为 $\mathcal{Z}$ 的维度，所以必然存在单位向量 $u_0, u_1 \in \mathcal{X} \otimes \mathcal{Z}$ 满足
$$\sigma_0 = \mathrm{Tr}_{\mathcal{Z}}\left(u_0 u_0^*\right) \quad \text{且} \quad \sigma_1 = \mathrm{Tr}_{\mathcal{Z}}\left(u_1 u_1^*\right). \quad (3.401)$$
根据引理 3.60，可以得到
$$\left\|\left(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\right)\left(u_0 u_1^*\right)\right\|_1 = \mathrm{F}\left(\Psi_0(\sigma_0), \Psi_1(\sigma_1)\right) = \|\| \Phi \|\|_1, \quad (3.402)$$
从而证明了
$$\left\|\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}\right\|_1 \geq \|\| \Phi \|\|_1. \quad (3.403)$$
由定理 3.49 可知，逆不等式成立，证毕。 $\square$

### 推论 3.68
设 $\Phi_0, \Phi_1 \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为通道，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，且 $\mathcal{Z}$ 为任意复欧几里得空间，满足
$$\dim(\mathcal{Z}) \geq 2 \operatorname{rank}(J(\Phi_0 - \Phi_1)), \quad (3.404)$$
存在一个单位向量 $u \in \mathcal{X} \otimes \mathcal{Z}$ 使得
$$\left\|(\Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(uu^*) - (\Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})})(uu^*)\right\|_1 = \|\Phi_0 - \Phi_1\|_1. \quad (3.405)$$

**证明。** 当 $\Phi_0 = \Phi_1$ 时，结论是平凡的，因此假设两者不等。设 $\mathcal{W}$ 为一个复欧几里得空间，其维数等于 $\operatorname{rank}(J(\Phi_0 - \Phi_1))$。根据定理 3.66，成立
$$\left\|\Phi_0 - \Phi_1\right\|_1 = \left\|\Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})} - \Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right\|_1 \quad (3.406)$$
根据引理 3.52，存在一个单位向量 $v \in \mathcal{X} \otimes \mathcal{W} \otimes \mathcal{V}$，其中 $\mathcal{V}$ 是任意维数为 2 的复欧几里得空间，使得
$$\left\|\left(\Phi_0 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W} \otimes \mathcal{V})}\right)(vv^*) - \left(\Phi_1 \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W} \otimes \mathcal{V})}\right)(vv^*)\right\|_1 \geq \|\Phi_0 - \Phi_1\|_1. \quad (3.407)$$
现在，在假设 $\dim(\mathcal{Z}) \geq 2 \operatorname{rank}(J(\Phi_0 - \Phi_1))$ 的情况下，必然存在一个形如 $V \in \mathrm{U}(\mathcal{W} \otimes \mathcal{V}, \mathcal{Z})$ 的线性等距映射。可以设定
$$u = (\mathbb{1}_{\mathcal{X}} \otimes V)v \quad (3.408)$$
获得
$$\begin{aligned} & \left\| \left( \Phi_0 \otimes \mathbb{1}_{\text{L}(\mathcal{Z})} \right)(u u^*) - \left( \Phi_1 \otimes \mathbb{1}_{\text{L}(\mathcal{Z})} \right)(u u^*) \right\|_1 \\ & \quad = \left\| (\mathbb{1}_{\mathcal{Y}} \otimes V) \left( \Phi_0 \otimes \mathbb{1}_{\text{L}(\mathcal{W} \otimes \mathcal{V})} \right)(v v^*) (\mathbb{1}_{\mathcal{Y}} \otimes V^*) \right. \\ & \qquad \quad \left. - (\mathbb{1}_{\mathcal{Y}} \otimes V) \left( \Phi_1 \otimes \mathbb{1}_{\text{L}(\mathcal{W} \otimes \mathcal{V})} \right)(v v^*) (\mathbb{1}_{\mathcal{Y}} \otimes V^*) \right\|_1 \\ & \quad = \left\| \left( \Phi_0 \otimes \mathbb{1}_{\text{L}(\mathcal{W} \otimes \mathcal{V})} \right)(v v^*) - \left( \Phi_1 \otimes \mathbb{1}_{\text{L}(\mathcal{W} \otimes \mathcal{V})} \right)(v v^*) \right\|_1 \\ & \quad \geq \| \Phi_0 - \Phi_1 \|_1 \quad (3.409) \end{aligned}$$
通过迹范数的等变性和 (3.407)，由定理 3.49 可知，对于所有单位向量 $u \in \mathcal{X} \otimes \mathcal{Z}$，逆不等式成立，证明完成。 $\square$

## 3.4 练习

**3.1.** 设 $\mathcal{X}$ 为复欧几里得空间，$\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})$ 为态，$\delta = \text{F}(\rho_0, \rho_1)$。同时设 $n$ 为正整数，并定义两个新的密度算符如下：
$$\begin{aligned} \sigma_0 &= \frac{1}{2^{n-1}} \sum_{\substack{a_1, \dots, a_n \in \{0, 1\} \\ a_1 + \dots + a_n \text{ 偶数}}} \rho_{a_1} \otimes \dots \otimes \rho_{a_n}, \\ \sigma_1 &= \frac{1}{2^{n-1}} \sum_{\substack{a_1, \dots, a_n \in \{0, 1\} \\ a_1 + \dots + a_n \text{ 奇数}}} \rho_{a_1} \otimes \dots \otimes \rho_{a_n}. \end{aligned} \tag{3.410}$$
证明
$$\text{F}(\sigma_0, \sigma_1) \geq 1 - \exp\left( -\frac{n \delta^2}{2} \right). \tag{3.411}$$

**3.2.** 假设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，$P, Q \in \operatorname{Pos}(\mathcal{X})$ 是正半定算子，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 是一个保迹且正的（但不一定是完全正的）映射。证明
$$\text{F}(P, Q) \leq \text{F}(\Phi(P), \Phi(Q)). \tag{3.412}$$

- 3.3. 找到两个通道 $\Phi_0, \Phi_1 \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$，对于某个选择的复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，使得
    $$\|\Phi_0(\rho) - \Phi_1(\rho)\|_1 < \|\Phi_0 - \Phi_1\|_1 \quad (3.413)$$
    对于每个密度算子 $\rho \in \mathrm{D}(\mathcal{X})$。

- 3.4. 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，$\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$ 是一个映射。证明
    $$\|\Phi\|_1 = \max_{\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})} \|\left(\mathbb{1}_\mathcal{Y} \otimes \sqrt{\rho_0}\right) J(\Phi) \left(\mathbb{1}_\mathcal{Y} \otimes \sqrt{\rho_1}\right)\|_1. \quad (3.414)$$

- 3.5. 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，其中 $\dim(\mathcal{X}) = n$，且 $\Phi \in \mathrm{T}(\mathcal{X}, \mathcal{Y})$。证明
    $$\|\Phi\|_1 \leq \|J(\Phi)\|_1 \leq n\|\Phi\|_1. \quad (3.415)$$

- 3.6. 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，且 $H \in \text{Herm}(\mathcal{Y} \otimes \mathcal{X})$ 为一个厄米算子。考虑最大化该值的问题
    $$\langle H, J(\Phi) \rangle \quad (3.416)$$
    在所有选择的信道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 上。证明信道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 满足
    $$\langle H, J(\Phi) \rangle = \sup\{ \langle H, J(\Psi) \rangle : \Psi \in \mathrm{C}(\mathcal{X}, \mathcal{Y}) \} \quad (3.417)$$
    当且仅当算子 $\text{Tr}_\mathcal{Y}(H J(\Phi))$ 是厄米的并且满足
    $$\mathbb{1}_\mathcal{X} \otimes \text{Tr}_\mathcal{Y}(H J(\Phi)) \geq H. \quad (3.418)$$

## 3.5 参考文献备注

量子态判别问题显然是由 Helstrom [100] 首次提出的（以抽象的方式），尽管在早期已经考虑了特定量子物理系统的问题。定理 3.4 由 Helstrom [100] 证明了投影测量的受限情况，Holevo [104] 证明了一般测量的情况。

Gutoski 和 Watrous [84] 证明了定理 3.7，而 Jain [124] 在同一时间使用 Sion 的 minmax 定理证明了定理的一个稍微较弱的形式（对于有限状态集）。Jain 的证明可以轻松推广到更一般的情况，这是本章的证明。

定理 3.9 归功于 Holevo [104, 105] 和 Yuen, Kennedy, and Lax [234, 235]。在证明这个定理中使用的半定规划形式是由 Yuen, Kennedy, and Lax 提出的，尽管在他们的工作中并没有将其认定为半定规划（因为他们的工作早于半定规划的发展）。Eldar, Megretski 和 Verghese [70] 将这个优化问题认定为半定规划。美好的测量是由 Hausladen 和 Wootters [93] 命名和推广的——它是 Belavkin [26] 引入的一系列测量中的一种，也在其他作品中考虑过（如 Eldar 和 Forney [69]）。定理 3.10 归功于 Barnum 和 Knill [20]。

fidelity 函数是由 Uhlmann [209] 引入的，他将其称为过渡概率。（Uhlmann 将过渡概率定义为 fidelity 函数的平方，正如本书中所定义的。）许多作者遵循将 fidelity 函数的平方称为 fidelity 函数的惯例。Uhlmann 还证明了定理 3.23，并在同一篇论文中观察到 fidelity 函数的几个基本性质。推论 3.21 是由 Alberti [5] 提出的，定理 3.30 是由 Alberti 和 Uhlmann [7] 提出的。术语 fidelity 首先由 Jozsa [127] 引入，他提出了 Uhlmann 定理的简化证明。

Winter 在 [230] 中证明了推论 3.15 的一个变体，以迹距离而不是 fidelity 来陈述。定理 3.27 是由 Fuchs 和 Caves [74] 提出的，定理 3.32 是由 Spekkens 和 Rudolph [196] 提出的，定理 3.36 是由 Fuchs 和 van de Graaf [75] 提出的。定理 3.17 和与该定理相关的半定规划是由 Killoran [128] 和 Watrous [223] 独立发现的。

信道保真度是由舒马赫 [186] 引入的，他将其命名为纠缠保真度，并建立了一些关于它的基本结果，包括根据命题 3.34 的表达式的推导以及它在定义中使用的纯化选择下的不变性。命题 3.35 的证明出现在尼尔森 [166] 中。

完全有界迹范数与量子信息和计算理论的相关性似乎首先被基塔耶夫 [129] 意识到，他将其谱范数特征（定理 3.65）作为定义，并证明了它与定义 3.46 的等价性。几个完全有界迹范数的基本性质，包括在命题 3.47 中总结的性质，在同一篇论文中以及 Aharonov、Kitaev 和 Nisan [3] 的工作中都有提到。Kitaev 在提到完全有界迹范数时使用了符号 $\|\cdot\|_{\diamond}$ 而不是 $\|\cdot\|_1$，这导致它被称为“钻石范数”。这个范数与在算子代数研究中使用的完全有界范数之间有着密切的关系；在有限维情况下，被称为完全有界范数的范数与完全有界迹范数基本上是等价的，其定义是基于谱范数而不是迹范数。Paulsen 的书 [168] 对这个范数在算子代数学科中的性质、用途和历史进行了概述。

例子 3.39 似乎是一种民间传说的结果。这个例子的一个变种出现在 Kretschmann, Schlingemann 和 Werner [136] 中，并且其他人（包括本作者）在几年前也认识到了这一点。另一个具有类似特征但没有给出如此明显分离的例子出现在 Kitaev, Shen 和 Vyalyi [130] 中。（见该书中的例子 11.1 和紧随其后的文本。）所有这些例子的基础是观察到转置映射提供了诱导迹范数和完全有界迹范数之间的分离；一个等价的例子至少可以追溯到 Arveson [14]。

定理 3.42 等价于 Russo 和 Dye [179] 的一个定理。类似于引理 3.48 的结果出现在 Gilchrist, Langford 和 Nielsen [78] 以及 Watrous [219] 中，类似于引理 3.52 的事实出现在 Rosgen 和 Watrous [177] 中。定理 3.57 在 Aharonov, Kitaev 和 Nisan [3] 中针对酉通道的情况下进行了陈述，并且 Childs, Preskill 和 Renes [46] 证明了一个等价的陈述。通过 Toeplitz-Hausdorff 定理将这个陈述推广到等距通道可以合理地描述为例行公事。与定理 3.58 中的一个类似的界限出现在 Kretschmann 和 Werner [137] 中。

定理 3.61 出现在 Kitaev, Shen 和 Vyalyi [130] 中（作为一个练习，连同解决方案一起）。定理 3.65 是由 Smith [195] 提出的。定理 3.66 是由 Timoney [201] 提出的，本章中给出的该定理的证明来自 Watrous [220]。

完全有界迹范数可以用几种不同的方式表示为半定规划，这是由 Watrous [222, 223] 证明的。Ben-Aroya 和 Ta-Shma [28] 独立证明了完全有界迹范数可以通过使用凸规划技术进行高效计算。Gilchrist, Langford 和 Nielsen [78] 指出，完全有界迹范数的差异通道也可以通过使用凸规划技术进行高效计算。Zarikian [236] 和 Johnston, Kribs 和 Paulsen [126] 提出了其他计算完全有界迹范数的方法，但没有附带计算效率的证明。

## 第四章：单态通道和主导关系

本章研究了单态通道类，以及与之相关的厄米算子的主导关系概念。本章将使用以下对单态通道的定义。

**定义 4.1.** 设 $\mathcal{X}$ 为复欧几里得空间。通道 $\Phi \in \mathrm{C}(\mathcal{X})$ 是一个单态通道，当且仅当 $\Phi(\mathbb{1}_\mathcal{X}) = \mathbb{1}_\mathcal{X}$。$^1$

本章的第一节介绍了各种单态通道的子类，第二节研究了单态通道的一般性质。第三节讨论了厄米算子的主导关系，以及实向量的类似概念。

## 4.1 单位信道的子类

在接下来的小节中，介绍了三种单态通道的子类：混合酉通道，Weyl 协变通道和 Schur 通道。讨论了这些类的各种属性以及它们之间的关系，以及对一般的幺正通道的讨论。

---
$^1$ 幺正通道采取形式 $\Phi \in \mathrm{C}(\mathcal{X})$，对于某个复欧几里得空间 $\mathcal{X}$ 的选择，这既是自然的，也是方便的，与本章要讨论的具体主题相关。更一般地，如果满足条件 $\Phi(\mathbb{1}_\mathcal{X}) = \mathbb{1}_\mathcal{Y}$，可以认为任何形式为 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 的通道都是幺正通道。为了满足这个要求，必须满足 $\text{dim}(\mathcal{Y}) = \text{dim}(\mathcal{X})$；因此，在将幺正通道的定义限制为 $\Phi \in \mathrm{C}(\mathcal{X})$ 时，几乎没有丧失一般性。

### 4.1.1 混合酉信道

每个酉通道显然是单位的，任何酉通道的凸组合也是单位的。后一种类型的通道将被称为混合酉通道，如下定义所示。

**定义 4.2.** 设 $\mathcal{X}$ 为复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X})$ 为一个通道。如果且仅如果存在一个字母表 $\Sigma$，一个概率向量 $p \in \mathcal{P}(\Sigma)$，以及一个酉算子的集合 $\{U_a : a \in \Sigma\} \subset \mathrm{U}(\mathcal{X})$，使得
$$\Phi(X) = \sum_{a \in \Sigma} p(a) U_a X U_a^* \quad (4.1)$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。等价地，一个映射 $\Phi \in \mathrm{C}(\mathcal{X})$ 是一个混合酉通道，如果且仅如果它是酉通道的凸组合。

#### 一个不是混合酉的单位信道的例子

虽然每个混合酉通道必然是单位的，但这个陈述的逆命题并不成立，正如下面的例子所说明的那样。

**例子 4.3.** 令 $\mathcal{X} = \mathbb{C}^3$ 并定义 $\Phi \in \mathrm{C}(\mathcal{X})$ 为
$$\Phi(X) = \frac{1}{2} \text{Tr}(X)\mathbb{1} - \frac{1}{2} X^{\mathrm{T}} \quad (4.2)$$
例子 3.39 已经证明 $\Phi$ 是一个通道，并且很明显 $\Phi$ 是单位的。然而，通道 $\Phi$ 并不是一个混合酉通道。为了看到这一点，首先观察到
$$\Phi(X) = A_1 X A_1^* + A_2 X A_2^* + A_3 X A_3^* \quad (4.3)$$
对于所有 $X \in \mathrm{L}(\mathcal{X})$，其中
$$A_1 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & \frac{1}{\sqrt{2}} \\ 0 & -\frac{1}{\sqrt{2}} & 0 \end{pmatrix}, A_2 = \begin{pmatrix} 0 & 0 & \frac{1}{\sqrt{2}} \\ 0 & 0 & 0 \\ -\frac{1}{\sqrt{2}} & 0 & 0 \end{pmatrix}, A_3 = \begin{pmatrix} 0 & \frac{1}{\sqrt{2}} & 0 \\ -\frac{1}{\sqrt{2}} & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}. \quad (4.4)$$
表达式 (4.3) 确实对于所有的 $X \in \mathrm{L}(\mathcal{X})$ 成立，这是因为由该定义的映射的 Choi 表示满足：
$$\frac{1}{2} \mathbb{1} \otimes \mathbb{1} - \frac{1}{2} W = \sum_{k=1}^{3} \text{vec}(A_k) \text{vec}(A_k)^*. \quad (4.5)$$
集合 $\{A_j^* A_k : 1 \leq j, k \leq 3\}$ 包括以下算子：
$$A_1^* A_1 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & \frac{1}{2} & 0 \\ 0 & 0 & \frac{1}{2} \end{pmatrix}, A_1^* A_2 = \begin{pmatrix} 0 & 0 & 0 \\ \frac{1}{2} & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}, A_1^* A_3 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ -\frac{1}{2} & 0 & 0 \end{pmatrix},$$
$$A_2^* A_1 = \begin{pmatrix} 0 & \frac{1}{2} & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}, A_2^* A_2 = \begin{pmatrix} \frac{1}{2} & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & \frac{1}{2} \end{pmatrix}, A_2^* A_3 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & \frac{1}{2} & 0 \end{pmatrix}, \quad (4.6)$$
$$A_3^* A_1 = \begin{pmatrix} 0 & 0 & -\frac{1}{2} \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}, A_3^* A_2 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & \frac{1}{2} \\ 0 & 0 & 0 \end{pmatrix}, A_3^* A_3 = \begin{pmatrix} \frac{1}{2} & 0 & 0 \\ 0 & \frac{1}{2} & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$
这是一个线性无关的集合，经过检查可以发现。根据定理 2.31，可以得出 $\Phi$ 是通道集合 $\mathrm{C}(\mathcal{X})$ 的一个极端点。由于 $\Phi$ 本身不是一个酉通道，所以它不能表示为酉通道的凸组合。

### 捏住通道

已知许多有趣的混合酉通道的例子。一种称为捏住通道（pinching channel）的通道类型提供了一系列的例子。

**定义 4.4.** 设 $\mathcal{X}$ 为一个复欧几里得空间。如果存在一组投影算子的集合 $\{\Pi_a : a \in \Sigma\}$，则通道 $\Phi \in \mathrm{C}(\mathcal{X})$ 被称为捏住通道，或简称为捏住。满足条件的投影算子集合 $\{\Pi_a : a \in \Sigma\}$ 满足
$$\sum_{a \in \Sigma} \Pi_a = \mathbb{1}_{\mathcal{X}} \quad (4.7)$$
（即，使得集合 $\{\Pi_a : a \in \Sigma\}$ 表示一个投影测量），对于这样的通道有
$$\Phi(X) = \sum_{a \in \Sigma} \Pi_a X \Pi_a \quad (4.8)$$
对于所有 $X \in \mathrm{L}(\mathcal{X})$。

通道由 (4.8) 定义的作用于寄存器 X 上等效于 X 相对于一个非破坏性测量进行测量，然后丢弃测量结果。

**例子 4.5.** 通道 $\Phi \in \mathrm{C}(\mathbb{C}^5)$ 定义如下
$$\Phi(X) = \Pi_0 X \Pi_0 + \Pi_1 X \Pi_1 \quad (4.9)$$
对于
$$\Pi_0 = E_{1,1} + E_{2,2} \quad \text{和} \quad \Pi_1 = E_{3,3} + E_{4,4} + E_{5,5} \quad (4.10)$$
是一个捏住通道的例子。这个通道对于 $\mathrm{L}(\mathcal{X})$ 中的一个一般算子的作用，以矩阵形式表示为：
$$\Phi \begin{pmatrix} \alpha_{1,1} & \alpha_{1,2} & \alpha_{1,3} & \alpha_{1,4} & \alpha_{1,5} \\ \alpha_{2,1} & \alpha_{2,2} & \alpha_{2,3} & \alpha_{2,4} & \alpha_{2,5} \\ \alpha_{3,1} & \alpha_{3,2} & \alpha_{3,3} & \alpha_{3,4} & \alpha_{3,5} \\ \alpha_{4,1} & \alpha_{4,2} & \alpha_{4,3} & \alpha_{4,4} & \alpha_{4,5} \\ \alpha_{5,1} & \alpha_{5,2} & \alpha_{5,3} & \alpha_{5,4} & \alpha_{5,5} \end{pmatrix} = \begin{pmatrix} \alpha_{1,1} & \alpha_{1,2} & 0 & 0 & 0 \\ \alpha_{2,1} & \alpha_{2,2} & 0 & 0 & 0 \\ 0 & 0 & \alpha_{3,3} & \alpha_{3,4} & \alpha_{3,5} \\ 0 & 0 & \alpha_{4,3} & \alpha_{4,4} & \alpha_{4,5} \\ 0 & 0 & \alpha_{5,3} & \alpha_{5,4} & \alpha_{5,5} \end{pmatrix}. \quad (4.11)$$
这个通道的作用暗示了表示输入算子的矩阵被“捏住”，导致一定模式的非对角元素变为 0，这解释了描述这种映射的术语的原因。当一个捏住通道由一组在标准基下不对角的投影算子定义时，这个术语虽然不那么直观，但仍然被使用。

虽然从定义上并不立即得出每个捏住通道都是混合酉通道，但通过以下命题的证明相当直接地可以得出这一点。

**命题 4.6.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\Sigma$ 为一个字母表，且设 $\{\Pi_a : a \in \Sigma\}$ 为 $\mathcal{X}$ 上的一组投影算子，满足
$$\sum_{a \in \Sigma} \Pi_a = \mathbb{1}_{\mathcal{X}}. \quad (4.12)$$
通道 $\Phi \in \mathrm{C}(\mathcal{X})$ 定义为
$$\Phi(X) = \sum_{a \in \Sigma} \Pi_a X \Pi_a \quad (4.13)$$
对于所有的 $X \in \mathrm{L}(\mathcal{X})$ 是一个混合酉通道。

证明。考虑集合 $\{-1,1\}^\Sigma$ 中包含那些条目来自集合 $\{-1,1\}$ 的向量，并对于每个这样的向量 $w \in \{-1,1\}^\Sigma$，定义一个酉算子

$$U_w = \sum_{a \in \Sigma} w(a)\Pi_a \eqno (4.14)$$

对于每个 $X \in \text{L}(\mathcal{X})$，成立

$$\frac{1}{2^{|\Sigma|}} \sum_{w \in \{-1,1\}^\Sigma} U_w X U_w^* = \frac{1}{2^{|\Sigma|}} \sum_{a,b \in \Sigma} \sum_{w \in \{-1,1\}^\Sigma} w(a)w(b) \Pi_a X \Pi_b \eqno (4.15)$$

为了简化这个表达式，可以观察到对于每个选择的 $a, b \in \Sigma$：

$$\frac{1}{2^{|\Sigma|}} \sum_{w \in \{-1,1\}^\Sigma} w(a)w(b) = \begin{cases} 1 & \text{当 } a=b \text{ 时} \\ 0 & \text{当 } a \neq b \text{ 时} \end{cases} \eqno (4.16)$$

因此

$$\frac{1}{2^{|\Sigma|}} \sum_{w \in \{-1,1\}^\Sigma} U_w X U_w^* = \sum_{a \in \Sigma} \Pi_a X \Pi_a = \Phi(X) \eqno (4.17)$$

对于每个 $X \in \text{L}(\mathcal{X})$。这证明了 $\Phi$ 是一个混合酉通道，如所需。 □

### 例子 4.7
完全退相干通道 $\Delta \in \text{C}(\mathcal{X})$ 在任意复欧几里得空间 $\mathcal{X} = \mathbb{C}^\Sigma$ 上定义，是一个收缩通道的例子，根据定义 4.4 由投影算子的集合 $\{E_a : a \in \Sigma\}$ 定义。根据命题 4.6，可以得出 $\Delta$ 是一个混合酉通道。

## 环境辅助通道校正

混合酉通道可以基于环境辅助通道校正的概念进行另一种表征。设 $\Phi \in \text{C}(\mathcal{X})$ 是一个通道，以 Stinespring 形式表示为

$$\Phi(X) = \text{Tr}_{\mathcal{Z}}(AXA^*) \eqno (4.18)$$

对于所有 $X \in \text{L}(\mathcal{X})$，存在某个复欧几里得空间 $\mathcal{Z}$ 和一个等距映射 $A \in \text{U}(\mathcal{X}, \mathcal{X} \otimes \mathcal{Z})$，使得上式成立。环境辅助通道校正指的是存在一个字母表 $\Sigma$ 和一组通道 $\{\Psi_a : a \in \Sigma\} \subset \text{C}(\mathcal{X})$，以及一个测量 $\mu: \Sigma \rightarrow \operatorname{Pos}(\mathcal{Z})$，使得方程

$$X = \sum_{a \in \Sigma} \Psi_a\left(\operatorname{Tr}_{\mathcal{Z}}\left(\left(\mathbb{1}_{\mathcal{X}} \otimes \mu(a)\right) AXA^*\right)\right) \eqno (4.20)$$

对于所有的 $X \in \mathrm{L}(\mathcal{X})$ 都成立。

方程式 (4.20) 的一种解释如下：人们可以想象一个寄存器 $X$ 包含一个量子态 $\rho \in \mathrm{D}(\mathcal{X})$。映射的作用 $X \rightarrow AXA^*$ 将这个态编码成一对寄存器的态 $(X, \mathcal{Z})$，其中 $\mathcal{Z}$ 是第二个寄存器。通过丢弃寄存器 $\mathcal{Z}$，寄存器 $X$ 保留在状态 $\Phi(\rho)$ 中，这个态可能与 $\rho$ 非常不同。实质上，寄存器 $\mathcal{Z}$ 代表了一个“环境”，可能有一部分 $\rho$ 的编码逃逸或泄漏到这个环境中。测量 $\mu$ 在寄存器 $\mathcal{Z}$ 上，然后在寄存器 $X$ 上应用 $\Psi_a$（对于测量结果为 $a \in \Sigma$ 的任何情况），被视为对 $X$ 进行纠正的尝试，使其转化回 $\rho$。方程式 (4.20) 表示这种完美纠正的情况。

以下定理表明，当且仅当 $\Phi$ 是一个混合酉通道时，可以实现刚才描述的完美纠正。

### 定理 4.8
设 $\mathcal{X}$ 和 $\mathcal{Z}$ 为复欧几里得空间，设 $A \in \mathrm{U}(\mathcal{X}, \mathcal{X} \otimes \mathcal{Z})$ 为一个等距映射，设 $\Phi \in \mathrm{C}(\mathcal{X})$ 为定义的通道 $\Phi(X) = \operatorname{Tr}_{\mathcal{Z}}(AXA^*)$ 对于所有的 $X \in \mathrm{L}(\mathcal{X})$。以下两个陈述等价：

- 1. $\Phi$ 是一个混合酉通道。
- 2. 存在一个字母表 $\Sigma$，一组通道 $\{\Psi_a : a \in \Sigma\} \subset \mathrm{C}(\mathcal{X})$，以及一个测量 $\mu: \Sigma \rightarrow \operatorname{Pos}(\mathcal{Z})$，满足
$$X = \sum_{a \in \Sigma} \Psi_a\left(\operatorname{Tr}_{\mathcal{Z}}\left(\left(\mathbb{1}_{\mathcal{X}} \otimes \mu(a)\right) AXA^*\right)\right) \eqno (4.22)$$
对于所有 $X \in \mathrm{L}(\mathcal{X})$。

### 证明
首先假设陈述 1 成立，即

$$\Phi(X) = \sum_{a \in \Sigma} p(a) U_a X U_a^* \eqno (4.23)$$

对于每个 $X \in \mathrm{L}(\mathcal{X})$，对于某个字母表 $\Sigma$ 的选择，存在一组酉算子 $\{U_a : a \in \Sigma\} \subset \mathrm{U}(\mathcal{X})$ 和一个概率向量 $p \in \mathcal{P}(\Sigma)$。

假设 $|\Sigma| \ge \dim(\mathcal{Z})$ 并不失一般性；可以向 $\Sigma$ 中添加任意有限个元素，取 $p(a) = 0$，并任意选择 $U_a \in \text{U}(\mathcal{X})$ 来处理添加的元素，仍然保持表达式 (4.23) 的有效性。根据这个假设，必然存在一组向量 $\{v_a : a \in \Sigma\} \subset \mathcal{Z}$，满足

$$\sum_{a \in \Sigma} v_a v_a^* = \mathbb{1}_{\mathcal{Z}} . \quad (4.24)$$

固定这样的集合，并定义算子 $\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X})$ 为

$$A_a = (\mathbb{1}_{\mathcal{X}} \otimes v_a^*) A \quad (4.25)$$

对于每个 $a \in \Sigma$，它成立

$$\Phi(X) = \text{Tr}_{\mathcal{Z}} \left( A X A^* \right) = \sum_{a \in \Sigma} A_a X A_a^* \quad (4.26)$$

对于每个 $X \in \text{L}(\mathcal{X})$。因此，根据推论 2.23，必然存在一个酉算子 $W \in \text{U}(\mathbb{C}^{\Sigma})$ 使得

$$\sqrt{p(a)} U_a = \sum_{b \in \Sigma} W(a,b) A_b \quad (4.27)$$

对于每个 $a \in \Sigma$。

对于每个符号 $a \in \Sigma$，定义一个向量 $u_a \in \mathcal{Z}$ 为

$$u_a = \sum_{b \in \Sigma} \overline{W(a,b)} v_b, \quad (4.28)$$

因为 $W$ 是一个酉算子，它成立

$$\sum_{a \in \Sigma} u_a u_a^* = \sum_{a,b,c \in \Sigma} \overline{W(a,b)} W(a,c) v_b v_c^* = \sum_{b \in \Sigma} v_b v_b^* = \mathbb{1}_{\mathcal{Z}}, \quad (4.29)$$

因此 $\mu(a) = u_a u_a^*$ 定义了一个测量。还定义了一个通道集合 $\{\Psi_a : a \in \Sigma\}$ 为

$$\Psi_a(X) = U_a^* X U_a \quad (4.30)$$

对于每个 $X \in \text{L}(\mathcal{X})$ 和 $a \in \Sigma$。

现在，它成立

$$(\mathbb{1}_{\mathcal{X}} \otimes u_a^*) A = \sum_{b \in \Sigma} W(a,b) A_b = \sqrt{p(a)} U_a, \quad (4.31)$$

因此

$$\operatorname{Tr}_{\mathcal{Z}}\left(\left(\mathbb{1}_{\mathcal{X}} \otimes \mu(a)\right) A X A^{*}\right) = p(a) U_{a} X U_{a}^{*}, \quad(4.32)$$

对于每个 $a \in \Sigma$。由此可得

$$\sum_{a \in \Sigma} \Psi_{a}\left(\operatorname{Tr}_{\mathcal{Z}}\left(\left(\mathbb{1}_{\mathcal{X}} \otimes \mu(a)\right) A X A^{*}\right)\right) = \sum_{a \in \Sigma} p(a) U_{a}^{*} U_{a} X U_{a}^{*} U_{a} = X \quad(4.33)$$

陈述 1 因此暗示陈述 2。

接下来，假设陈述 2 成立。对于每个 $a \in \Sigma$，定义 $\Phi_{a} \in \mathrm{CP}(\mathcal{X})$ 为

$$\Phi_{a}(X) = \operatorname{Tr}_{\mathcal{Z}}\left(\left(\mathbb{1}_{\mathcal{X}} \otimes \mu(a)\right) A X A^{*}\right) \quad(4.34)$$

对于所有 $X \in \mathrm{L}(\mathcal{X})$，也让 $\{A_{a, b} : a \in \Sigma, b \in \Gamma\}$ 和 $\{B_{a, c} : a \in \Sigma, c \in \Gamma\}$ 为 $\mathrm{L}(\mathcal{X})$ 中的算子集合，对于适当选择的字母表 $\Gamma$，产生 Kraus 表示

$$\Psi_{a}(X) = \sum_{b \in \Gamma} A_{a, b} X A_{a, b}^{*} \quad \text{和} \quad \Phi_{a}(X) = \sum_{c \in \Gamma} B_{a, c} X B_{a, c}^{*} \quad(4.36)$$

对于所有的 $a \in \Sigma$ 和 $X \in \mathrm{L}(\mathcal{X})$。（将一个共同的字母表 $\Gamma$ 作为索引集合用于这些表示仅仅是为了简化符号，不会导致任何泛化的损失；可以自由地在两个映射的 Kraus 算子中任意次数地包含零算子。）根据假设 2 成立，有

$$\sum_{a \in \Sigma} \Psi_{a} \Phi_{a} = \mathbb{1}_{\mathrm{L}(\mathcal{X})}, \quad(4.37)$$

因此，方程 (4.37) 的 Choi 表示必须相等：

$$\sum_{a \in \Sigma} \sum_{b, c \in \Gamma} \operatorname{vec}\left(A_{a, b} B_{a, c}\right) \operatorname{vec}\left(A_{a, b} B_{a, c}\right)^{*} = \operatorname{vec}\left(\mathbb{1}_{\mathcal{X}}\right) \operatorname{vec}\left(\mathbb{1}_{\mathcal{X}}\right)^{*} . \quad(4.38)$$

因此必须存在一个复数集合 $\{\alpha_{a, b, c} : a \in \Sigma, b, c \in \Gamma\}$ 满足方程

$$A_{a, b} B_{a, c} = \alpha_{a, b, c} \mathbb{1}_{\mathcal{X}} \quad(4.39)$$

对于所有的 $a \in \Sigma$ 和 $b, c \in \Gamma$。这个集合显然还必须满足约束条件

$$\sum_{a \in \Sigma} \sum_{b, c \in \Gamma} |\alpha_{a,b,c}|^2 = 1. \eqno(4.40)$$

因此，有

$$\sum_{b \in \Gamma} |\alpha_{a,b,c}|^2 \mathbb{1}_{\mathcal{X}} = \sum_{b \in \Gamma} B_{a,c}^* A_{a,b}^* A_{a,b} B_{a,c} = B_{a,c}^* \left( \sum_{b \in \Gamma} A_{a,b}^* A_{a,b} \right) B_{a,c} = B_{a,c}^* B_{a,c} \eqno(4.41)$$

对于每个 $a \in \Sigma$ 和 $c \in \Gamma$，由于每个映射 $\Psi_a$ 是一个通道，因此上述等式必须成立。由此可知

$$B_{a,c} = \eta_{a,c} U_{a,c} \eqno(4.42)$$

对于某个选择的酉算子 $U_{a,c} \in \text{U}(\mathcal{X})$ 和一个复数 $\eta_{a,c} \in \mathbb{C}$ 满足

$$|\eta_{a,c}|^2 = \sum_{b \in \Gamma} |\alpha_{a,b,c}|^2. \eqno(4.43)$$

由此可得

$$\Phi(X) = \sum_{a \in \Sigma} \Phi_a(X) = \sum_{a \in \Sigma} \sum_{c \in \Gamma} p(a,c) U_{a,c} X U_{a,c}^*, \eqno(4.44)$$

对于 $p \in \mathcal{P}(\Sigma \times \Gamma)$ 作为概率向量定义为

$$p(a,c) = |\eta_{a,c}|^2 \eqno(4.45)$$

对于每个 $a \in \Sigma$ 和 $c \in \Gamma$。因此，信道 $\Phi$ 是混合酉的，由此证明了陈述 2 蕴含陈述 1。 $\square$

## 混合酉通道和 Carathéodory 定理

每个混合酉通道 $\Phi \in \text{C}(\mathcal{X})$，根据定义，都是酉通道集合的凸包中的一个元素。使用 Carathéodory 定理（定理 1.9），可以得到任何混合酉通道所需平均的酉通道数量的上界。以下命题证明了这些方面的一个界限。

### 命题 4.9
设 $\mathcal{X}$ 为复欧几里得空间，令 $n = \text{dim}(\mathcal{X})$，且 $\Phi \in \text{C}(\mathcal{X})$ 为混合酉通道。存在一个正整数 $m$，满足

$$m \le n^4 - 2n^2 + 2, \eqno(4.46)$$

一个酉算子集合 $\{U_{1}, \dots, U_{m}\} \subset \text{U}(\mathcal{X})$，以及一个概率向量 $(p_{1}, \dots, p_{m})$ 使得

$$\Phi(X) = \sum_{k=1}^{m} p_{k} U_{k} X U_{k}^* \qquad (4.47)$$

对于所有 $X \in \text{L}(\mathcal{X})$。

### 证明
考虑线性映射 $\Xi: \text{Herm}(\mathcal{X} \otimes \mathcal{X}) \to \text{Herm}(\mathcal{X} \oplus \mathcal{X})$ 定义如下方程所示：

$$\Xi(X \otimes Y) = \begin{pmatrix} \text{Tr}(X)Y & 0 \\ 0 & \text{Tr}(Y)X \end{pmatrix} \qquad (4.48)$$

对于所有的 $X, Y \in \text{Herm}(\mathcal{X})$，并固定任意正交基 $\{1, H_{1}, \dots, H_{n^{2}-1}\}$ 在 $\text{Herm}(\mathcal{X})$ 中包含单位算子的情况下，有

$$\Xi(H_{j} \otimes H_{k}) = 0 \qquad (4.50)$$

对于任意选择的 $j, k \in \{1, \dots, n^{2}-1\}$。算子

$$\Xi(1 \otimes H_{k}), \quad \Xi(H_{k} \otimes 1), \quad \text{和} \quad \Xi(1 \otimes 1), \qquad (4.51)$$

对于所有选择的 $k \in \{1, \dots, n^{2}-1\}$，都是非零且两两正交的。因此，$\Xi$ 的核等于由正交集合 $\{H_{j} \otimes H_{k} : 1 \leq j, k \leq n^{2}-1\}$ 张成的子空间。特别地，映射 $\Xi$ 的核的维度是

$$(n^{2}-1)^{2} = n^{4}-2 n^{2}+1. \qquad (4.53)$$

接下来，考虑任意的酉算符 $U \in \text{U}(\mathcal{X})$，并且令 $\Psi_{U} \in \text{C}(\mathcal{X})$ 为定义的酉通道 $\Psi_{U}(X) = U X U^*$。对于上述定义的映射 $\Xi$ 在 $\Psi_{U}$ 的 Choi 表示上的评估结果为

$$\Xi(J(\Psi_{U})) = \Xi(\text{vec}(U) \text{vec}(U)^*) = \begin{pmatrix} \mathbb{1}_{\mathcal{X}} & 0 \\ 0 & \mathbb{1}_{\mathcal{X}} \end{pmatrix}. \qquad (4.55)$$

因此，$\Psi_U$ 的 Choi 表示来自于一个 $\text{Herm}(\mathcal{X} \otimes \mathcal{X})$ 的仿射子空间，其维度为 $n^4 - 2n^2 + 1$。

由于 $\Phi$ 是一个混合酉通道，Choi 表示 $J(\Phi)$ 为 $\Phi$ 等于具有形式 $J(\Psi_U)$ 的算子的凸组合，其中 $U$ 遍历一个有限的酉算子集合。因此，根据 Carathéodory 定理可知

$$J(\Phi) = \sum_{k=1}^m p_k J(\Psi_{U_k}) \tag{4.56}$$

对于某个正整数的选择

$$m \le n^4 - 2n^2 + 2, \tag{4.57}$$

酉算子 $U_1, \dots, U_m \in \text{U}(\mathcal{X})$，以及一个概率向量 $(p_1, \dots, p_m)$。等价地，

$$\Phi(X) = \sum_{k=1}^m p_k U_k X U_k^* \tag{4.58}$$

对于所有的 $X \in \text{L}(\mathcal{X})$，对于相同的选择 $m, U_1, \dots, U_m$ 和 $(p_1, \dots, p_m)$，这完成了证明。 $\square$

与上面证明中使用的技术类似，可以用来得到通道的上界，这些通道来自于任意集合，必须进行平均以得到该集合的凸包中的一个元素。作为推论，可以得到一个不同的上界（几乎总是比前一个命题中的上界更好），这个上界是必须进行平均以得到给定的混合酉通道的酉通道的数量。

## 定理 4.10

设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\mathcal{A} \subseteq \text{C}(\mathcal{X}, \mathcal{Y})$ 为任意非空通道集合，设 $\Phi \in \text{conv}(\mathcal{A})$ 为凸包中的通道。存在一个正整数

$$m \le \text{rank}(J(\Phi))^2, \tag{4.59}$$

一个概率向量 $(p_1, \dots, p_m)$，以及通道的选择 $\Psi_1, \dots, \Psi_m \in \mathcal{A}$ 使得

$$\Phi = p_1 \Psi_1 + \dots + p_m \Psi_m. \tag{4.60}$$

证明。设 $r = \text{rank}(J(\Phi))$ 并取 $\Pi$ 为投影到 $J(\Phi)$ 的像上的投影算子。定义线性映射

$$\Xi : \text{Herm}(\mathcal{Y} \otimes \mathcal{X}) \rightarrow \text{Herm}(\mathbb{C} \oplus (\mathcal{Y} \otimes \mathcal{X}) \oplus (\mathcal{Y} \otimes \mathcal{X})) \tag{4.61}$$

为

$$\Xi(H) = \begin{pmatrix} \text{Tr}(H) & 0 & 0 \\ 0 & (\mathbb{1} - \Pi)H(\mathbb{1} - \Pi) & (\mathbb{1} - \Pi)H\Pi \\ 0 & \Pi H(\mathbb{1} - \Pi) & 0 \end{pmatrix} \tag{4.62}$$

对于每个 $H \in \text{Herm}(\mathcal{Y} \otimes \mathcal{X})$。成立 $\Xi(H) = 0$ 精确地对于那些满足以下条件的厄米算子 $H$：

$$H = \Pi H \Pi \quad \text{且} \quad \text{Tr}(H) = 0, \tag{4.63}$$

因此 $\Xi$ 的核的维度为 $r^2 - 1$。

令

$$\mathcal{B} = \{ \Psi \in \mathcal{A} : \text{im}(J(\Psi)) \subseteq \text{im}(J(\Phi)) \}, \tag{4.64}$$

并观察到由于 $\Phi \in \text{conv}(\mathcal{A})$，则 $\Phi \in \text{conv}(\mathcal{B})$。对于每个信道 $\Psi \in \mathcal{B}$，它成立

$$\Xi(J(\Psi)) = \begin{pmatrix} \text{dim}(\mathcal{X}) & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}. \tag{4.65}$$

因此，存在一个维度为 $r^2 - 1$ 的 $\text{Herm}(\mathcal{Y} \otimes \mathcal{X})$ 的仿射子空间，它包含所有 $\Psi \in \mathcal{B}$ 的 $J(\Psi)$。由于 $J(\Phi)$ 是这个仿射子空间中算子的凸组合，根据 Carathéodory 定理，存在一个整数 $m \leq (r^2 - 1) + 1 = r^2$，一组信道的选择 $\Psi_1, \dots, \Psi_m \in \mathcal{B} \subseteq \mathcal{A}$，并且存在一个概率向量 $(p_1, \dots, p_m)$，使得

$$J(\Phi) = p_1 J(\Psi_1) + \dots + p_m J(\Psi_m). \tag{4.66}$$

方程式 (4.66) 等价于 (4.60)，从而完成了证明。 $\square$

## 推论 4.11

设 $\mathcal{X}$ 为一个复欧几里得空间，$\Phi \in \text{C}(\mathcal{X})$ 为一个混合酉通道。存在一个正整数 $m \leq \text{rank}(J(\Phi))^2$，一组选择的酉算子 $U_1, \dots, U_m \in \text{U}(\mathcal{X})$，以及一个概率向量 $(p_1, \dots, p_m)$，使得

$$\Phi(X) = \sum_{k=1}^m p_k U_k X U_k^* \tag{4.67}$$

对于所有 $X \in \text{L}(\mathcal{X})$。

### 4.1.2 Weyl 协变信道

本节涉及 Weyl 协变通道，它们是一类（以多种方式）与一组称为离散 Weyl 算子相关的信道。

### 离散 Weyl 算子

对于每个正整数 $n$，集合 $\mathbb{Z}_n$ 被定义为

$$\mathbb{Z}_n = \{0, \dots, n-1\}. \tag{4.68}$$

这个集合构成一个关于加法和乘法取模 $n$ 的环，并且每当 $\mathbb{Z}_n$ 的元素出现在本书中的算术表达式中时，默认假设是进行取模 $n$ 运算。

现在，假设一个正整数 $n$ 已经确定，令 $\mathcal{X} = \mathbb{C}^{\mathbb{Z}_n}$。离散 Weyl 算子是作用于 $\mathcal{X}$ 的一组酉算子，定义如下[^2]。首先定义一个标量值

$$\zeta = \exp\left(\frac{2\pi i}{n}\right), \tag{4.69}$$

以及酉算子

$$U = \sum_{c \in \mathbb{Z}_n} E_{c+1, c} \quad \text{和} \quad V = \sum_{c \in \mathbb{Z}_n} \zeta^c E_{c,c}. \tag{4.70}$$

对于每对 $(a, b) \in \mathbb{Z}_n \times \mathbb{Z}_n$，离散 Weyl 算子 $W_{a,b} \in \text{U}(\mathcal{X})$ 则被定义为

$$W_{a,b} = U^a V^b, \tag{4.71}$$

或等价地

$$W_{a,b} = \sum_{c \in \mathbb{Z}_n} \zeta^{bc} E_{a+c, c}. \tag{4.72}$$

[^2]: 有时候，将离散 Weyl 算子的定义从复欧几里得空间 $\mathcal{X} = \mathbb{C}^{\mathbb{Z}_n}$ 扩展到任意复欧几里得空间 $\mathcal{X} = \mathbb{C}^{\Sigma}$ 是方便的，只需将 $\Sigma$ 与 $\mathbb{Z}_n$ 以某种固定但任意的方式对应起来，其中 $n = |\Sigma|$。

**例子 4.12.** 对于 $n=2$，离散 Weyl 算子（矩阵形式）为

$$W_{0,0} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad W_{0,1} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}, \tag{4.73}$$
$$W_{1,0} = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad W_{1,1} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}.$$

等价地，

$$W_{0,0} = \mathbb{1}, \quad W_{0,1} = \sigma_z, \quad W_{1,0} = \sigma_x, \quad W_{1,1} = -i\sigma_y, \tag{4.74}$$ 

其中

$$\sigma_x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad \sigma_y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \quad \text{且 } \sigma_z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \tag{4.75}$$ 

是 Pauli 算符。

有以下关系

$$UV = \sum_{c \in \mathbb{Z}_n} \zeta^c E_{c+1,c} \quad \text{和} \quad VU = \sum_{c \in \mathbb{Z}_n} \zeta^{c+1} E_{c+1,c}, \tag{4.76}$$ 

由此得到的对易关系如下：

$$VU = \zeta UV \tag{4.77}$$ 

使用这个关系可以推导出的恒等式，以及直接计算结果，包括

$$\overline{W_{a,b}} = W_{a,-b}, \quad W_{a,b}^{\intercal} = \zeta^{-ab} W_{-a,b}, \quad \text{和} \quad W_{a,b}^* = \zeta^{ab} W_{-a,-b} \tag{4.78}$$ 

对于所有 $a, b \in \mathbb{Z}_n$，和

$$W_{a,b} W_{c,d} = \zeta^{bc} W_{a+c,b+d} = \zeta^{bc-ad} W_{c,d} W_{a,b} \tag{4.79}$$ 

对于所有的 $a, b, c, d \in \mathbb{Z}_n$。

从方程式

$$\sum_{c \in \mathbb{Z}_n} \zeta^{ac} = \begin{cases} n & \text{若 } a = 0 \\ 0 & \text{若 } a \in \{1, \dots, n-1\} \end{cases} \tag{4.80}$$

由此可见

$$\text{Tr}(W_{a,b}) = \begin{cases} n & \text{若 } (a,b) = (0,0) \\ 0 & \text{否则} \end{cases} \tag{4.81}$$

结合这个观察和 (4.79) 得到

$$\langle W_{a,b}, W_{c,d} \rangle = \begin{cases} n & \text{若 } (a,b) = (c,d) \\ 0 & \text{若 } (a,b) \neq (c,d) \end{cases} \tag{4.82}$$

对于所有的 $a, b, c, d \in \mathbb{Z}_n$。这个集合

$$\left\{ \frac{1}{\sqrt{n}} W_{a,b} : (a,b) \in \mathbb{Z}_n \times \mathbb{Z}_n \right\} \tag{4.83}$$

因此形成一个正交归一集。因为这个集合的基数等于 $\text{L}(\mathcal{X})$ 的维度，所以它形成了这个空间的正交基。

离散傅里叶变换算子 $F \in \text{U}(\mathcal{X})$ 定义为

$$F = \frac{1}{\sqrt{n}} \sum_{a,b \in \mathbb{Z}_n} \zeta^{ab} E_{a,b} , \tag{4.84}$$

与离散 Weyl 算子有特殊联系。$F$ 是酉算子的事实可以通过直接计算验证：

$$F^* F = \frac{1}{n} \sum_{a,b,c \in \mathbb{Z}_n} \zeta^{a(b-c)} E_{c,b} = \sum_{b \in \mathbb{Z}_n} E_{b,b} = \mathbb{1}. \tag{4.85}$$

还可以验证 $FU = VF$ 和 $FV = U^*F$，由此可得

$$FW_{a,b} = \zeta^{-ab} W_{-b,a} F \tag{4.86}$$

对于所有的 $a, b \in \mathbb{Z}_n$。

### Weyl 协变映射和通道

对于 $\mathcal{X} = \mathbb{C}^{\mathbb{Z}_n}$ 如上所述，映射 $\Phi \in \text{T}(\mathcal{X})$ 是一个 Weyl 协变映射，当且仅当它与每个离散 Weyl 算子的共轭作用相交换，如下定义所示。

## 定义 4.13
令 $\mathcal{X}=\mathbb{C}^{\mathbb{Z}_n}$，其中 $n$ 是一个正整数。对于 $\mathcal{X}=\mathbb{C}^{\mathbb{Z}_n}$，映射 $\Phi \in \mathrm{T}(\mathcal{X})$ 是一个 Weyl 协变映射，当且仅当

$$\Phi\left(W_{a, b} X W_{a, b}^*\right)=W_{a, b} \Phi(X) W_{a, b}^* \tag{4.87}$$ 

如果除了是一个 Weyl 协变映射外，$\Phi$ 还是一个通道，则 $\Phi$ 被称为 Weyl 协变通道。

从这个定义可以得出结论，Weyl 协变映射的集合 $\Phi \in \mathrm{T}(\mathcal{X})$ 是 $\mathrm{T}(\mathcal{X})$ 的线性子空间；对于任意两个 Weyl 协变映射 $\Phi, \Psi \in \mathrm{T}(\mathcal{X})$ 和标量 $\alpha, \beta \in \mathbb{C}$，映射 $\alpha \Phi + \beta \Psi$ 也是 Weyl 协变的。根据这个观察，Weyl 协变通道的集合 $\Phi \in \mathrm{C}(\mathcal{X})$ 是 $\mathrm{C}(\mathcal{X})$ 的凸子集。下一个定理提供了 Weyl 协变映射的两种替代特征。一种特征表明，如果一个映射是 Weyl 协变的，那么每个离散 Weyl 算子都是该映射的特征算子[^3]。另一种特征表明，如果一个映射是 Weyl 协变的，那么它是由离散 Weyl 算子的共轭线性组合得到的。这两种特征由离散傅里叶变换算子相关联。

## 定理 4.14
设 $\mathcal{X}=\mathbb{C}^{\mathbb{Z}_n}$，其中 $n$ 是正整数，$\Phi \in \mathrm{T}(\mathcal{X})$ 是一个映射。以下陈述等价：

1. $\Phi$ 是一个 Weyl 协变映射。
2. 存在一个算子 $A \in \mathrm{L}(\mathcal{X})$，使得
   $$\Phi(W_{a,b}) = A(a,b) W_{a,b} \tag{4.88}$$
   对于所有 $(a,b) \in \mathbb{Z}_n \times \mathbb{Z}_n$。
3. 存在一个算子 $B \in \mathrm{L}(\mathcal{X})$，使得
   $$\Phi(X) = \sum_{a,b \in \mathbb{Z}_n} B(a,b) W_{a,b} X W_{a,b}^* \tag{4.89}$$
   对于所有 $X \in \mathrm{L}(\mathcal{X})$。

在假设这三个陈述成立的情况下，陈述 2 和 3 中的算子 $A$ 和 $B$ 之间满足以下方程：

$$A^{\top} = n F^* B F. \tag{4.90}$$ 

[^3]: 术语特征算子应该按照自然方式解释——作为定义在算子空间上的线性映射的特征向量的算子模拟。

证明。假设 $\Phi$ 是一个 Weyl 协变映射，并考虑算子

$$W_{a,b}^*\Phi(W_{a,b}), \tag{4.91}$$ 

对于 $(a, b) \in \mathbb{Z}_n \times \mathbb{Z}_n$ 任意选择。对于每个选择的 $(c, d) \in \mathbb{Z}_n \times \mathbb{Z}_n$，有

$$\begin{aligned} W_{a,b}^* \Phi(W_{a,b}) W_{c,d}^* &= W_{a,b}^* W_{c,d}^* W_{c,d} \Phi(W_{a,b}) W_{c,d}^* \\ &= W_{a,b}^* W_{c,d}^* \Phi(W_{c,d} W_{a,b} W_{c,d}^*) \\ &= W_{c,d}^* W_{a,b}^* \Phi(W_{a,b} W_{c,d} W_{c,d}^*) \tag{4.92} \\ &= W_{c,d}^* W_{a,b}^* \Phi(W_{a,b}), \end{aligned}$$

其中第二个等式使用了 $\Phi$ 的 Weyl 协变性，第三个等式使用了

$$W_{c,d} W_{a,b} = \alpha W_{a,b} W_{c,d} \quad \text{和} \quad W_{a,b}^* W_{c,d}^* = \bar{\alpha} W_{c,d}^* W_{a,b}^* \tag{4.93}$$ 

对于 $\alpha = \zeta^{ad-bc}$。由此可得

$$[W_{a,b}^* \Phi(W_{a,b}), W_{c,d}^*] = 0 \tag{4.94}$$ 

由于所有离散 Weyl 算子的集合构成 $\text{L}(\mathcal{X})$ 的一组基，因此必须成立 $W^*_{a,b} \Phi(W_{a,b})$ 与 $\text{L}(\mathcal{X})$ 中的所有算子都交换，并且等于标量倍的单位算子。

由于对于每个选择的 $(a, b) \in \mathbb{Z}_n \times \mathbb{Z}_n$ 都成立，因此可以选择一个算子 $A \in \text{L}(\mathcal{X})$，使得

$$W^*_{a,b} \Phi(W_{a,b}) = A(a,b)\mathbb{1}, \tag{4.95}$$ 

因此

$$\Phi(W_{a,b}) = A(a,b) W_{a,b}, \tag{4.96}$$ 

对于所有 $(a, b) \in \mathbb{Z}_n \times \mathbb{Z}_n$。因此，陈述 1 暗示了陈述 2。

反过来，陈述 2 暗示了陈述 1，这是由交换关系 (4.79) 暗示的。更详细地说，假设陈述 2 成立，并且让 $(a, b) \in \mathbb{Z}_n \times \mathbb{Z}_n$。对于每对 $(c, d) \in \mathbb{Z}_n \times \mathbb{Z}_n$，有

$$\begin{aligned} \Phi(W_{a,b} W_{c,d} W_{a,b}^*) &= \zeta^{bc-ad} \Phi(W_{c,d}) = A(c,d) \zeta^{bc-ad} W_{c,d} \tag{4.97} \\ &= A(c,d) W_{a,b} W_{c,d} W_{a,b}^* = W_{a,b} \Phi(W_{c,d}) W_{a,b}^*, \end{aligned}$$因此，再次利用离散Weyl算子构成 $L(\mathcal{X})$ 的基的事实，有

$$\Phi(W_{a,b} X W_{a,b}^*) = W_{a,b} \Phi(X) W_{a,b}^* \eqno(4.98)$$

对于所有 $X \in L(\mathcal{X})$，根据线性性质成立。

现在假设对于某个选择的 $B \in L(\mathcal{X})$，命题3成立。利用交换关系(4.79)，可以得出

$$\Phi(W_{c,d}) = \sum_{a,b \in \mathbb{Z}_n} B(a,b) W_{a,b} W_{c,d} W_{a,b}^* = \sum_{a,b \in \mathbb{Z}_n} \zeta^{bc-ad} B(a,b) W_{c,d} \eqno(4.99)$$

对于每一对 $(c,d) \in \mathbb{Z}_n \times \mathbb{Z}_n$，选择 $A \in L(\mathcal{X})$ 使得

$$A(c,d) = \sum_{a,b \in \mathbb{Z}_n} \zeta^{bc-ad} B(a,b) \eqno(4.100)$$

对于所有 $(c,d) \in \mathbb{Z}_n \times \mathbb{Z}_n$，等价于 $A = (nF^* B F)^T$，有

$$\Phi(W_{c,d}) = A(c,d) W_{c,d} \eqno(4.101)$$

对于所有 $(c,d) \in \mathbb{Z}_n \times \mathbb{Z}_n$。因此，命题3蕴含命题2，其中运算符 $A$ 和 $B$ 如所述相关。

最后，假设对于某个选择的 $A \in L(\mathcal{X})$，命题2成立，并且定义 $B = \frac{1}{n} F A^T F^*$。通过类似于建立前一个蕴含关系的计算，可以得到

$$\begin{aligned} \Phi(W_{c,d}) &= A(c,d) W_{c,d} \\ &= \sum_{a,b \in \mathbb{Z}_n} \zeta^{bc-ad} B(a,b) W_{c,d} = \sum_{a,b \in \mathbb{Z}_n} B(a,b) W_{a,b} W_{c,d} W_{a,b}^* \end{aligned} \eqno(4.102)$$

对于每一对 $(c,d) \in \mathbb{Z}_n \times \mathbb{Z}_n$，因此

$$\Phi(X) = \sum_{a,b \in \mathbb{Z}_n} B(a,b) W_{a,b} X W_{a,b}^* \eqno(4.103)$$

对于所有 $X \in L(\mathcal{X})$ 通过线性。因此，命题2暗示了命题3，其中再次 $A$ 和 $B$ 如所述相关。 $\square$

## 推论 4.15

设 $\mathcal{X} = \mathbb{C}^{\mathbb{Z}_n}$，其中 $n$ 是正整数，且 $\Phi \in \mathrm{C}(\mathcal{X})$ 是一个 Weyl 协变通道。存在一个概率向量 $p \in \mathcal{P}(\mathbb{Z}_n \times \mathbb{Z}_n)$ 使得

$$\Phi(X) = \sum_{a,b \in \mathbb{Z}_n} p(a,b) W_{a,b} X W_{a,b}^* \eqno(4.104)$$

对于所有的 $X \in L(\mathcal{X})$，特别地，它成立 $\Phi$ 是一个混合 Weyl 通道。

证明：根据定理4.14，存在一个算子 $B \in L(\mathcal{X})$ 使得

$$\Phi(X) = \sum_{a,b \in \mathbb{Z}_n} B(a,b) W_{a,b} X W_{a,b}^* \eqno(4.105)$$

由此可得

$$J(\Phi) = \sum_{a,b \in \mathbb{Z}_n} B(a,b) \mathrm{vec}(W_{a,b}) \mathrm{vec}(W_{a,b})^* \eqno(4.106)$$

在 $\Phi$ 是完全正的假设下，这是一个半正定算子。这意味着对于每一对 $(a,b) \in \mathbb{Z}_n \times \mathbb{Z}_n$，由于向量 $\{\mathrm{vec}(W_{a,b}) : a,b \in \mathbb{Z}_n\}$ 形成正交集。它成立

$$\mathrm{Tr}(\Phi(X)) = \sum_{a,b \in \mathbb{Z}_n} B(a,b) \mathrm{Tr}(W_{a,b} X W_{a,b}^*) = \sum_{a,b \in \mathbb{Z}_n} B(a,b) \mathrm{Tr}(X) \eqno(4.108)$$

对于每个 $X \in L(\mathcal{X})$，因此

$$\sum_{a,b \in \mathbb{Z}_n} B(a,b) = 1 \eqno(4.109)$$

根据假设 $\Phi$ 保持迹。定义 $p(a,b) = B(a,b)$ 对于每对 $(a,b) \in \mathbb{Z}_n \times \mathbb{Z}_n$，有 $p$ 是一个概率向量，这完成了证明。 $\square$

## 完全去极化和去相干通道

完全去极化通道 $\Omega \in \mathrm{C}(\mathcal{X})$ 和完全去相干通道 $\Delta \in \mathrm{C}(\mathcal{X})$ 被定义为，对于任意选择的复欧几里得空间 $\mathcal{X} = \mathbb{C}^\Sigma$，如下所示：

$$\Omega(X) = \frac{\mathrm{Tr}(X)}{\mathrm{dim}(\mathcal{X})} \mathbb{1}_{\mathcal{X}} \quad \text{and} \quad \Delta(X) = \sum_{a \in \Sigma} X(a,a) E_{a,a} \eqno(4.110)$$

对于所有的 $X \in L(\mathcal{X})$ (见第2.2.3节)。在复欧几里得空间 $\mathcal{X}$ 采用 $\mathcal{X} = \mathbb{C}^{\mathbb{Z}_n}$ 的情况下，这些通道都是韦尔协变通道的例子。

完全去极化通道是韦尔协变通道的一个例子，这是因为观察到

$$ \Omega(W_{a,b}) = \begin{cases} W_{a,b} & \text{if } (a, b) = (0, 0) \\ 0 & \text{如果 } (a, b) \neq (0, 0), \end{cases} \quad (4.111) $$

因此，根据定理4.14，再结合观察到的事实

$$ \frac{1}{n}FE_{0,0}F^* = \frac{1}{n^2} \sum_{a,b \in \mathbb{Z}_n} E_{a,b}, \quad (4.112) $$

可以得到

$$ \Omega(X) = \frac{1}{n^2} \sum_{a,b \in \mathbb{Z}_n} W_{a,b} X W_{a,b}^* \quad (4.113) $$

建立方程(4.113)有效性的另一种方法是观察由该方程右侧定义的映射的Choi算子与 $\Omega$ 的Choi算子一致：

$$ \frac{1}{n^2} \sum_{a,b \in \mathbb{Z}_n} \text{vec}(W_{a,b}) \text{vec}(W_{a,b})^* = \frac{1}{n} \mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{X}} = J(\Omega). \quad (4.114) $$

如第231页的脚注中所提到的，可以通过任意固定的 $\Sigma$ 和 $\mathbb{Z}_n$ 之间的对应将离散Weyl算子的概念从形如 $\mathbb{C}^{\mathbb{Z}_n}$ 的空间翻译到任意欧几里得空间 $\mathbb{C}^\Sigma$ 中（假设 $n = |\Sigma|$）。由此可知，对于任意选择的复欧几里得空间 $\mathcal{X} = \mathbb{C}^{\Sigma}$，完全去极化信道 $\Omega \in \text{C}(\mathcal{X})$ 是一个混合酉信道，因为它等于上述定义的与任意选择的 $\Sigma$ 和 $\mathbb{Z}_n$ 对应相关的Weyl协变信道。

完全退相干通道是韦尔协变通道，这从观察到的事实中可以看出

$$ \Delta(W_{a,b}) = \begin{cases} W_{a,b} & \text{if } a = 0 \\ 0 & \text{如果 } a \neq 0, \end{cases} \quad (4.115) $$

或者等价地 $\Delta(W_{a,b}) = A(a,b)W_{a,b}$，其中

$$ A = \sum_{c \in \mathbb{Z}_n} E_{0,c}, \quad (4.116) $$

根据定理4.14, 再加上观察到的事实 $FA^{\text{T}}F^* = A$, 可以得出

$$\Delta(X) = \frac{1}{n} \sum_{c \in \mathbb{Z}_n} W_{0,c} X W_{0,c}^* \quad (4.117)$$

对于所有 $X \in L(\mathcal{X})$。

### 4.1.3 Schur信道

舒尔通道定义如下，代表了另一个有趣的子类通道。

**定义 4.16.** 令 $\mathcal{X} = \mathbb{C}^{\Sigma}$ 为由给定字母表 $\Sigma$ 索引的复欧几里得空间。映射 $\Phi \in T(\mathcal{X})$ 被称为舒尔映射，当且仅当存在一个算子 $A \in L(\mathcal{X})$ 满足

$$\Phi(X) = A \odot X, \quad (4.118)$$

其中 $A \odot X$ 表示 $A$ 和 $X$ 的逐元素乘积（Hadamard积）:

$$(A \odot X)(a,b) = A(a,b)X(a,b) \quad (4.119)$$

对于所有的 $a,b \in \Sigma$。如果此外映射 $\Phi$ 是一个信道，则称其为 *Schur* 信道。

以下命题给出了一个简单的条件，使得给定的Schur映射是完全正定的（或等价地，是正的）。

**命题 4.17.** 设 $\Sigma$ 是一个字母表，令 $\mathcal{X} = \mathbb{C}^{\Sigma}$，令 $A \in L(\mathcal{X})$ 是一个算子，并且令 $\Phi \in T(\mathcal{X})$ 是定义为Schur映射的映射：

$$\Phi(X) = A \odot X \quad (4.120)$$

对于所有的 $X \in L(\mathcal{X})$。以下陈述是等价的:

- 1. $A$ 是半正定的。
- 2. $\Phi$ 是正的。
- 3. $\Phi$ 是完全正定的。

证明：假设 $A$ 是半正定的。有

$$J(\Phi) = \sum_{a,b \in \Sigma} \Phi(E_{a,b}) \otimes E_{a,b} = \sum_{a,b \in \Sigma} A(a,b) E_{a,b} \otimes E_{a,b} = VAV^* \quad (4.121)$$

对于 $V \in \mathrm{U}(\mathcal{X}, \mathcal{X} \otimes \mathcal{X})$ 作为等距映射定义为

$$V = \sum_{a \in \Sigma} (e_a \otimes e_a) e_a^*. \quad (4.122)$$

这意味着 $J(\Phi)$ 是半正定的，所以 $\Phi$ 是完全正的，根据定理2.22。已经证明了陈述1蕴含陈述3。陈述3显然蕴含陈述2，因为每个完全正的映射都是正的。

最后，假设 $\Phi$ 是正的。算子 $X \in L(\mathcal{X})$ 定义为 $X(a,b) = 1$ 对于所有的 $a,b \in \Sigma$ 是半正定的。由于 $\Phi$ 的正性，因此有 $\Phi(X) = A$ 是半正定的。因此，陈述2暗示了陈述1，从而完成了证明。 $\square$

与前一个命题类似，下面的命题给出了一个简单的条件，使得给定的舒尔映射保持迹（或等价地，是幺元的）。

**命题 4.18.** 设 $\Sigma$ 是一个字母表，令 $\mathcal{X} = \mathbb{C}^\Sigma$，令 $A \in L(\mathcal{X})$ 是一个算子，并且令 $\Phi \in T(\mathcal{X})$ 是定义为舒尔映射的映射：

$$\Phi(X) = A \odot X \quad (4.124)$$

对于所有的 $X \in L(\mathcal{X})$。以下陈述是等价的：

- 1. 对于每个 $a \in \Sigma$，有 $A(a,a) = 1$。
- 2. $\Phi$ 是保持迹的。
- 3. $\Phi$ 是幺元的。

证明：假设对于每个 $a \in \Sigma$，有 $A(a,a) = 1$。由此可知 $\Phi$ 是幺元的，因为

$$\Phi(\mathbb{1}) = A \odot \mathbb{1} = \sum_{a \in \Sigma} A(a,a) E_{a,a} = \sum_{a \in \Sigma} E_{a,a} = \mathbb{1}. \quad (4.125)$$

由此还可知 $\Phi$ 是保迹的，因为

$$\begin{aligned} \operatorname{Tr}(\Phi(X)) & = \sum_{a \in \Sigma}(A \odot X)(a, a) \\ & = \sum_{a \in \Sigma} A(a, a) X(a, a) = \sum_{a \in \Sigma} X(a, a) = \operatorname{Tr}(X) \end{aligned} \quad (4.126)$$

对于所有 $X \in L(\mathcal{X})$。假设 $\Phi$ 是保迹的，则有

$$A(a, a) = \operatorname{Tr}(A(a, a) E_{a, a}) = \operatorname{Tr}(\Phi(E_{a, a})) = \operatorname{Tr}(E_{a, a}) = 1 \quad (4.127)$$

对于所有 $a \in \Sigma$。因此，陈述1和2是等价的。最后，假设 $\Phi$ 是幺元的意味着

$$\sum_{a \in \Sigma} A(a, a) E_{a, a} = \Phi(\mathbb{1}) = \mathbb{1} = \sum_{a \in \Sigma} E_{a, a} \quad (4.128)$$

因此 $A(a, a) = 1$ 对于每个 $a \in \Sigma$。因此，语句1和3是等价的。 $\square$

完全正的 Schur 映射也可以被描述为具有只包含对角算子的 Kraus 表示的映射类，正如以下定理所述。

**定理 4.19.** 让 $\Sigma$ 是一个字母表，让 $\mathcal{X} = \mathbb{C}^{\Sigma}$ 是由 $\Sigma$ 索引的复欧几里得空间，让 $\Phi \in \mathrm{CP}(\mathcal{X})$ 是一个完全正的映射。以下陈述是等价的：

- 1. $\Phi$ 是一个 Schur 映射。
- 2. 存在一个具有以下形式的 $\Phi$ 的 Kraus 表示
   $$\Phi(X) = \sum_{a \in \Gamma} A_a X A_a^*, \quad (4.129)$$
   对于某个字母表 $\Gamma$，使得对于每个 $a \in \Gamma$，$A_a$ 是对角算子。
- 3. 对于每个具有形式 (4.129) 的 Kraus 表示的 $\Phi$，对于每个 $a \in \Gamma$，$A_a$ 是一个对角算子。

证明：首先假设 $\Phi$ 是一个 Schur 映射，给定为 $\Phi(X) = P \odot X$ 对于所有 $X \in L(\mathcal{X})$，对于某个算子 $P \in L(\mathcal{X})$。根据 $\Phi$ 是完全正的假设，命题 4.17 暗示 $P$ 是半正定的。正如在该命题的证明中计算的那样，$\Phi$ 的 Choi 表示由以下给出

$$J(\Phi) = VPV^* \quad (4.131)$$

对于 $V = \sum_{b \in \Sigma} (e_b \otimes e_b) e_b^*$。考虑一个任意的具有形式(4.129)的 Kraus 表示，对于某个字母表 $\Gamma$ 和一组算子 $\{A_a : a \in \Gamma\} \subset L(\mathcal{X})$。由于由该方程右侧定义的映射的 Choi 表示必须与(4.131)相等，因此有

$$\sum_{a \in \Gamma} \operatorname{vec}(A_a) \operatorname{vec}(A_a)^* = VPV^*, \quad (4.133)$$

因此

$$\operatorname{vec}(A_a) \in \operatorname{im}(V) = \operatorname{span}\{e_b \otimes e_b : b \in \Sigma\} \quad (4.134)$$

对于每个 $a \in \Gamma$。这等价于对于每个 $a \in \Gamma$，$A_a$ 都是对角的条件，因此已经证明了陈述 1 蕴含陈述 3。

陈述 3 显然蕴含陈述 2，因此还需要证明陈述 2 蕴含陈述 1。对于具有形式(4.129)的 $\Phi$ 的 Kraus 表示，其中 $\Gamma$ 是一个字母表，$\{A_a : a \in \Gamma\}$ 是一组对角算子，让 $\{v_a : a \in \Gamma\} \subset \mathcal{X}$ 是满足 $A_a = \operatorname{Diag}(v_a)$ 对于每个 $a \in \Gamma$ 的向量集合，并定义 $P = \sum_{a \in \Gamma} v_a v_a^*$。通过计算发现

$$P \odot X = \sum_{a \in \Gamma} \sum_{b,c \in \Sigma} X(b,c) v_a(b) \overline{v_a(c)} E_{b,c} = \sum_{a \in \Gamma} A_a X A_a^* \quad (4.136)$$

对于每个 $X \in L(\mathcal{X})$。因此已经证明 $\Phi$ 是一个舒尔映射，所以陈述 2 蕴含所需的陈述 1。$\square$

## 4.2 单位信道的一般性质

本节证明了一些适用于一般单位信道的基本事实。特别地，对于给定空间的所有单位信道的极点进行了表征，并建立了与单位信道的不动点和范数相关的性质。

### 4.2.1 单位信道集合的极端点

定理 2.31 提供了一个判据，通过该判据可以确定给定信道 $\Phi \in \text{C}(\mathcal{X})$ 是否是所有信道 $\text{C}(\mathcal{X})$ 的一个极点，基于 $\Phi$ 的任意线性独立的 Kraus 算子集合。下面的定理 4.21 将证明当集合 $\text{C}(\mathcal{X})$ 被所有单位信道的集合所替代时，类似的判据仍然成立：

$$
\{\Phi \in \text{C}(\mathcal{X}) : \Phi(\mathbb{1}_{\mathcal{X}}) = \mathbb{1}_{\mathcal{X}}\}. \tag{4.137}
$$

事实上，对于单位信道的类似定理将直接从定理 2.31 得出，以及将集合 (4.137) 嵌入到形式为 $\text{C}(\mathcal{X} \oplus \mathcal{X})$ 的所有信道的集合中。

假设一个复欧几里得空间 $\mathcal{X}$ 已经确定，并定义一个算子

$$
V \in \text{L}(\mathcal{X} \otimes \mathcal{X}, (\mathcal{X} \oplus \mathcal{X}) \otimes (\mathcal{X} \oplus \mathcal{X})) \tag{4.138}
$$

由方程得到

$$
V \text{vec}(X) = \text{vec} \begin{pmatrix} X & 0 \\ 0 & X^\top \end{pmatrix} \tag{4.139}
$$

对于所有算子 $X \in \text{L}(\mathcal{X})$ 成立。可以验证 $V^*V = 2\mathbb{1}_{\mathcal{X}}$。对于每个映射 $\Phi \in \text{T}(\mathcal{X})$，定义 $\phi(\Phi) \in \text{T}(\mathcal{X} \oplus \mathcal{X})$ 为满足方程

$$
J(\phi(\Phi)) = V J(\Phi) V^* \tag{4.140}
$$

的唯一映射，并观察到在这种方式下定义的映射 $\phi: \text{T}(\mathcal{X}) \to \text{T}(\mathcal{X} \oplus \mathcal{X})$ 是单射和线性的。如果 $\Phi \in \text{T}(\mathcal{X})$ 由 Kraus 表示定义

$$
\Phi(X) = \sum_{a \in \Sigma} A_a X B_a^*, \tag{4.141}
$$

那么成立

$$
\phi(\Phi) \begin{pmatrix} X_{0,0} & X_{0,1} \\ X_{1,0} & X_{1,1} \end{pmatrix} = \sum_{a \in \Sigma} \begin{pmatrix} A_a & 0 \\ 0 & A_a^\top \end{pmatrix} \begin{pmatrix} X_{0,0} & X_{0,1} \\ X_{1,0} & X_{1,1} \end{pmatrix} \begin{pmatrix} B_a & 0 \\ 0 & B_a^\top \end{pmatrix}^* \tag{4.142}
$$

是 $\phi(\Phi)$ 的 Kraus 表示。以下关于映射 $\phi: \text{T}(\mathcal{X}) \to \text{T}(\mathcal{X} \oplus \mathcal{X})$ 的观察可以验证：

- 1. 如果映射 $\Phi \in \text{T}(\mathcal{X})$ 是完全正的，那么 $\phi(\Phi) \in \text{T}(\mathcal{X} \oplus \mathcal{X})$ 也是完全正的。
- 2. 一个映射 $\Phi \in \text{T}(\mathcal{X})$ 当且仅当是保迹且单位的， $\phi(\Phi) \in \text{T}(\mathcal{X} \oplus \mathcal{X})$ 才是保迹的。

特别地，$\Phi \in \text{C}(\mathcal{X})$ 是一个单位信道，当且仅当 $\phi(\Phi) \in \text{C}(\mathcal{X} \oplus \mathcal{X})$ 是一个信道。（在这种情况下，$\phi(\Phi)$ 也将是单位的。）

### 引理 4.20
设 $\mathcal{X}$ 是一个复欧几里得空间，$\Phi \in \text{C}(\mathcal{X})$ 是一个单位信道，$\phi(\Phi) \in \text{C}(\mathcal{X} \oplus \mathcal{X})$ 是由方程 (4.140) 定义的信道。当且仅当 $\Phi$ 是 $\text{C}(\mathcal{X})$ 中所有单位信道集合中的极点时，$\phi(\Phi)$ 是 $\text{C}(\mathcal{X} \oplus \mathcal{X})$ 中信道集合的极点。

**证明。** 首先假设 $\Phi$ 不是所有单位信道集合中的极点，即

$$
\Phi = \lambda \Psi_0 + (1 - \lambda) \Psi_1 \tag{4.143}
$$

对于不同的单位信道 $\Psi_0, \Psi_1 \in \text{C}(\mathcal{X})$ 和标量 $\lambda \in (0, 1)$。由于映射 $\phi$ 是线性且单射的，因此有

$$
\phi(\Phi) = \lambda \phi(\Psi_0) + (1 - \lambda) \phi(\Psi_1), \tag{4.144}
$$

这是不同信道的一个适当凸组合。这意味着 $\phi(\Phi)$ 不是信道集合 $\text{C}(\mathcal{X} \oplus \mathcal{X})$ 的极点。

另一方面，假设 $\phi(\Phi)$ 不是信道集合 $\text{C}(\mathcal{X} \oplus \mathcal{X})$ 的极点，即

$$
\phi(\Phi) = \lambda \Xi_0 + (1 - \lambda) \Xi_1 \tag{4.145}
$$

对于不同的信道 $\Xi_0, \Xi_1 \in \text{C}(\mathcal{X} \oplus \mathcal{X})$ 和一个标量 $\lambda \in (0, 1)$。对这个方程的两边进行 Choi 表示得到

$$
V J(\Phi) V^* = \lambda J(\Xi_0) + (1 - \lambda) J(\Xi_1). \tag{4.146}
$$

因此，根据引理 2.30，可以得出

$$
J(\Xi_0) = V Q_0 V^* \text{ 且 } J(\Xi_1) = V Q_1 V^* \tag{4.147}
$$

对于一些正半定算子 $Q_0, Q_1 \in \text{Pos}(\mathcal{X})$ 的选择。令 $\Psi_0, \Psi_1 \in \text{T}(\mathcal{X})$ 是由 $J(\Psi_0) = Q_0$ 和 $J(\Psi_1) = Q_1$ 定义的映射，那么由于 $\phi(\Psi_0) = \Xi_0$ 和 $\phi(\Psi_1) = \Xi_1$ 是不同的信道，因此 $\Psi_0$ 和 $\Psi_1$ 是不同的单位信道。有

$$
\phi(\Phi) = \lambda \phi(\Psi_0) + (1 - \lambda) \phi(\Psi_1) \tag{4.148}
$$

因此

$$
\Phi = \lambda \Psi_0 + (1 - \lambda) \Psi_1, \tag{4.149}
$$

这意味着 $\Phi$ 不是 $\text{C}(\mathcal{X})$ 中所有单位信道集合中的极点。 $\square$

### 定理 4.21
设 $\mathcal{X}$ 是一个复欧几里得空间，$\Phi \in \text{C}(\mathcal{X})$ 是一个单位信道，$\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X})$ 是一个线性无关的算子集合满足

$$
\Phi(X) = \sum_{a \in \Sigma} A_a X A_a^* \tag{4.150}
$$

对于所有 $X \in \text{L}(\mathcal{X})$。如果信道 $\Phi$ 是 $\text{C}(\mathcal{X})$ 中所有单位信道集合中的极点，那么算子集合

$$
\left\{ \begin{pmatrix} A_b^* A_a & 0 \\ 0 & A_a A_b^* \end{pmatrix} : (a, b) \in \Sigma \times \Sigma \right\} \tag{4.151}
$$

是线性无关的。

**证明。** 根据引理 4.20，信道 $\Phi$ 是 $\text{C}(\mathcal{X})$ 中单位信道集合中的极点，当且仅当信道 $\phi(\Phi)$ 是集合 $\text{C}(\mathcal{X} \oplus \mathcal{X})$ 中的极点，其中 $\phi : \text{T}(\mathcal{X}) \to \text{T}(\mathcal{X} \oplus \mathcal{X})$ 是由方程 (4.140) 定义的映射。根据定理 2.31，得出结论 $\phi(\Phi)$ 是集合 $\text{C}(\mathcal{X} \oplus \mathcal{X})$ 中的极点当且仅当

$$
\left\{ \begin{pmatrix} A_b^* A_a & 0 \\ 0 & \overline{A_b} A_a^{\text{T}} \end{pmatrix} : (a, b) \in \Sigma \times \Sigma \right\} \tag{4.152}
$$

是一组线性无关的算子。对于右下角的块取转置，这不改变集合是否线性无关，因此 $\phi(\Phi)$ 是集合的一个极端点当且仅当集合 (4.151) 线性无关。 $\square$

### 单位量子比特信道是混合幺正信道

存在非混合幺正单位信道，如示例 4.3 所示。然而，这种信道的存在要求底层空间的维度至少为 3；当定理 4.21 与以下引理结合时，可以得出每个单位量子比特信道都是混合幺正的结论。

### 引理 4.22
设 $\mathcal{X}$ 为复欧几里得空间，$A_0, A_1 \in \text{L}(\mathcal{X})$ 为算子，满足

$$
A_0^* A_0 + A_1^* A_1 = \mathbb{1}_{\mathcal{X}} = A_0 A_0^* + A_1 A_1^*. \tag{4.153}
$$

存在幺正算子 $U, V \in \text{U}(\mathcal{X})$ 使得 $VA_0U^*$ 和 $VA_1U^*$ 是对角算子。

**证明。** 只需证明存在幺正算子 $W \in \text{U}(\mathcal{X})$ 使得算子 $WA_0$ 和 $WA_1$ 都是正常的并且满足

$$
[WA_0, WA_1] = 0, \tag{4.154}
$$

因此根据定理 1.5，可以选择 $U$ 使得 $UWA_0U^*$ 和 $UWA_1U^*$ 是对角的，然后取 $V = UW.$

令 $U_0, U_1 \in \text{U}(\mathcal{X})$ 且 $P_0, P_1 \in \text{Pos}(\mathcal{X})$ 为提供极分解的算子

$$
A_0 = U_0 P_0 \text{ 且 } A_1 = U_1 P_1, \tag{4.155}
$$

并且令 $W = U_0^*.$ 有 $WA_0 = P_0,$ 它是半正定的，因此是正常的。要验证 $WA_1$ 是正常的，观察假设 (4.153) 可得

$$
U_1 P_1^2 U_1^* = \mathbb{1} - U_0 P_0^2 U_0^* \text{ 且 } P_1^2 = \mathbb{1} - P_0^2, \tag{4.156}
$$

因此

$$
\begin{aligned} (WA_1)(WA_1)^* &= U_0^* U_1 P_1^2 U_1^* U_0 = U_0^* (\mathbb{1} - U_0 P_0^2 U_0^*) U_0 \\ &= \mathbb{1} - P_0^2 = P_1^2 = P_1 U_1^* U_0 U_0^* U_1 P_1 = (WA_1)^*(WA_1). \end{aligned} \tag{4.157}
$$

剩下的是要证明算符 $WA_0$ 和 $WA_1$ 是可交换的。根据方程 $P_1^2 = \mathbb{1} - P_0^2$ 可知 $P_0^2$ 和 $P_1^2$ 是可交换的。由于 $P_0^2$ 和 $P_1^2$ 是可交换的正半定算符，因此 $P_0$ 和 $P_1$ 是可交换的。将方程 $P_1^2 = \mathbb{1} - P_0^2$ 代入 $U_1 P_1^2 U_1^* = \mathbb{1} - U_0 P_0^2 U_0^*,$ 可以得到

$$
U_0 P_0^2 U_0^* = U_1 P_0^2 U_1^*, \tag{4.159}
$$

因此，通过对方程两边取平方根，

$$
U_0 P_0 U_0^* = U_1 P_0 U_1^*. \tag{4.160}
$$

这意味着

$$
P_0 U_0^* U_1 = U_0^* U_1 P_0, \tag{4.161}
$$

因此 $P_0$ 和 $U_0^* U_1$ 是可交换的。由此可得

$$
\begin{aligned} (W A_0)(W A_1) &= P_0 U_0^* U_1 P_1 = U_0^* U_1 P_0 P_1 \\ &= U_0^* U_1 P_1 P_0 = (W A_1)(W A_0), \end{aligned} \tag{4.162}
$$

所以 $W A_0$ 和 $W A_1$ 按要求交换。 $\square$

### 定理 4.23
设 $\mathcal{X}$ 是一个复欧几里得空间，其维度为 2。每个单位信道 $\Phi \in \text{C}(\mathcal{X})$ 都是一个混合幺正信道。

**证明。** 集合

$$
\{\Phi \in \text{C}(\mathcal{X}) : \Phi(\mathbb{1}_{\mathcal{X}}) = \mathbb{1}_{\mathcal{X}}\} \tag{4.163}
$$

关于空间 $\mathcal{X}$ 定义的单位信道是紧致且凸的——这两个性质都是由于该集合等于紧致且凸的集合 $\text{C}(\mathcal{X})$ 与所有满足 $\Phi(\mathbb{1}_{\mathcal{X}}) = \mathbb{1}_{\mathcal{X}}$ 的映射 $\Phi \in \text{T}(\mathcal{X})$ 的（闭）仿射子空间的交集。由于该集合是紧致且凸的，定理 1.10 暗示它等于其极点的凸包。为了完成证明，只需证明每个非幺正单位信道 $\Phi \in \text{C}(\mathcal{X})$ 都不是集合 (4.163) 的极点。

为了实现这个目标，让 $\Phi \in \text{C}(\mathcal{X})$ 是一个任意的单位信道，且 $\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X})$ 是一个线性无关的算子集合满足

$$
\Phi(X) = \sum_{a \in \Sigma} A_a X A_a^* \tag{4.164}
$$

当且仅当 $|\Sigma| = 1$ 时，$\Phi$ 是一个幺正信道，因此只需证明当 $|\Sigma| \ge 2$ 时的情况。

根据定理 4.21，信道 $\Phi$ 是集合 (4.163) 的一个极点，当且仅当

$$
\left\{ \begin{pmatrix} A_b^* A_a & 0 \\ 0 & A_a A_b^* \end{pmatrix} : (a, b) \in \Sigma \times \Sigma \right\} \subset \text{L}(\mathcal{X} \oplus \mathcal{X}) \tag{4.165}
$$

是一个线性无关的算子集合。必须考虑两种情况：第一种情况是 $|\Sigma| \geq 3$，第二种情况是 $|\Sigma| = 2$。

对于第一种情况，至少有 9 个算子来自于 8 维子空间

$$
\left\{ \begin{pmatrix} X & 0 \\ 0 & Y \end{pmatrix} : X, Y \in \text{L}(\mathcal{X}) \right\}. \tag{4.166}
$$

因此，如果 $|\Sigma| \geq 3$，那么集合 (4.165) 不能线性独立，因此 $\Phi$ 不是集合 (4.163) 的极点。

剩下的情况是 $|\Sigma| = 2$。假设 $\Sigma = \{0, 1\}$ 和 $\mathcal{X} = \mathbb{C}^\Sigma$ 没有损失一般性。根据引理 4.22，必然存在幺正算子 $U, V \in \text{U}(\mathcal{X})$ 使得 $VA_0U^*$ 和 $VA_1U^*$ 是对角算子：

$$
\begin{aligned} VA_0U^* &= \alpha_0 E_{0,0} + \beta_0 E_{1,1}, \\ VA_1U^* &= \alpha_1 E_{0,0} + \beta_1 E_{1,1}. \end{aligned} \tag{4.167}
$$

因此，对于任意选择的 $a$ 和 $b \in \Sigma$，以下方程式成立：

$$
\begin{aligned} A_b^* A_a &= \alpha_a \overline{\alpha_b} U^* E_{0,0} U + \beta_a \overline{\beta_b} U^* E_{1,1} U, \\ A_a A_b^* &= \alpha_a \overline{\alpha_b} V^* E_{0,0} V + \beta_a \overline{\beta_b} V^* E_{1,1} V. \end{aligned} \tag{4.168}
$$

因此，集合 (4.165) 包含在由一组算子张成的子空间中：

$$
\left\{ \begin{pmatrix} U^* E_{0,0} U & 0 \\ 0 & V^* E_{0,0} V \end{pmatrix}, \begin{pmatrix} U^* E_{1,1} U & 0 \\ 0 & V^* E_{1,1} V \end{pmatrix} \right\}. \tag{4.169}
$$

集合 (4.165) 包含了从二维空间中选取的 4 个算子，因此它们不是线性独立的。这意味着信道 $\Phi$ 不是集合 (4.163) 的极点，从而完成了证明。 $\square$

### 4.2.2 不变点、谱和幺正通道的范数

形如 $\Phi \in \mathrm{C}(\mathcal{X})$ 的每个通道必须至少有一个密度算子的不动点，即存在一个密度算子 $\rho \in \mathrm{D}(\mathcal{X})$ 满足

$$\Phi(\rho) = \rho. \tag{4.170}$$

这个事实可以看作是布劳尔不动点定理的结果，该定理指出将一个紧凸集映射到自身的连续函数必定有一个不动点。然而，在这种情况下，实际上并不需要布劳尔不动点定理的全部威力；通道是线性映射的事实使得证明更加简单。下面的定理在稍微更一般的情况下，对于任何正的、保迹的映射 $\Phi \in \mathrm{T}(\mathcal{X})$，证明了这个事实。

**定理 4.24.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\Phi \in \mathrm{T}(\mathcal{X})$ 为一个正的且保持迹的映射。存在一个密度算子 $\rho \in \mathrm{D}(\mathcal{X})$ 使得 $\Phi(\rho) = \rho$。

**证明：** 对于每个非负整数 $n \in \mathbb{N}$，定义一个映射 $\Psi_n \in \mathrm{T}(\mathcal{X})$ 为

$$\Psi_n(X) = \frac{1}{2^n} \sum_{k=0}^{2^n-1} \Phi^k(X). \tag{4.171}$$

对于每个 $X \in \mathrm{L}(\mathcal{X})$，定义一个集合

$$\mathcal{C}_n = \{ \Psi_n(\rho) : \rho \in \mathrm{D}(\mathcal{X}) \}. \tag{4.172}$$

由于 $\Phi$ 是线性的、正的和保持迹的，$\Psi_n$ 也是如此，因此对于每个 $n \in \mathbb{N}$，$\mathcal{C}_n$ 是 $\mathrm{D}(\mathcal{X})$ 的一个紧凸子集。由于集合 $\mathcal{C}_n$ 的凸性，有

$$\Psi_{n+1}(\rho) = \frac{1}{2} \Psi_n(\rho) + \frac{1}{2} \Psi_n \left( \Phi^{2^n}(\rho) \right) \in \mathcal{C}_n \tag{4.173}$$

对于每个 $\rho \in \mathrm{D}(\mathcal{X})$，因此对于每个 $n \in \mathbb{N}$，$\mathcal{C}_{n+1} \subseteq \mathcal{C}_n$。由于每个 $\mathcal{C}_n$ 是紧的且 $\mathcal{C}_{n+1} \subseteq \mathcal{C}_n$ 对于所有 $n \in \mathbb{N}$，因此必然存在一个元素

$$\rho \in \bigcap_{n \in \mathbb{N}} \mathcal{C}_n \tag{4.174}$$

包含在所有这些集合的交集中。

现在，固定满足 (4.174) 的任意选择 $\rho$。对于任意选择的 $n \in \mathbb{N}$，有 $\rho = \Psi_n (\sigma)$，因此

$$\Phi(\rho) - \rho = \Phi(\Psi_n(\sigma)) - \Psi_n(\sigma) = \frac{\Phi^{2^n}(\sigma) - \sigma}{2^n}. \tag{4.175}$$

由于两个密度算符之间的迹距离不能超过 2，因此

$$\|\Phi(\rho) - \rho\|_1 \le \frac{1}{2^{n-1}}. \tag{4.176}$$

这个界限对于每个 $n \in \mathbb{N}$ 都成立，这意味着 $\|\Phi(\rho) - \rho\|_1 = 0$，因此 $\Phi(\rho) = \rho$，符合要求。 $\square$

当然，证明单位通道（unital channel）的密度算符不动点的存在没有困难：如果 $\Phi \in \mathrm{C}(\mathcal{X})$ 是一个单位通道，那么 $\omega = \mathbb{1}_{\mathcal{X}} / \mathrm{dim}(\mathcal{X})$ 是 $\Phi$ 的一个密度算符不动点。更有趣的是所有满足 $\Phi(X) = X$ 的算符 $X \in \mathrm{L}(\mathcal{X})$ 的集合形成了 $\mathrm{L}(\mathcal{X})$ 的一个单位子代数，正如下面的定理所暗示的那样。

**定理 4.25.** 设 $\mathcal{X}$ 是一个复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X})$ 是一个单位通道。进一步假设 $\Sigma$ 是一个字母表，$\{A_a : a \in \Sigma\} \subset \mathrm{L}(\mathcal{X})$ 是一个算子集合，给出了 $\Phi$ 的 Kraus 表示：

$$\Phi(X) = \sum_{a \in \Sigma} A_a X A_a^* \tag{4.177}$$

对于所有的 $X \in \mathrm{L}(\mathcal{X})$。对于每个 $X \in \mathrm{L}(\mathcal{X})$，如果 $\Phi(X) = X$，则对于每个 $a \in \Sigma$ 都有 $[X, A_a] = 0$ 成立。

**证明：** 如果 $X \in \mathrm{L}(\mathcal{X})$ 是一个算子，满足对于每个 $a \in \Sigma$ 都有 $[X, A_a] = 0$，则

$$\Phi(X) = \sum_{a \in \Sigma} A_a X A_a^* = \sum_{a \in \Sigma} X A_a A_a^* = X \Phi(\mathbb{1}) = X, \tag{4.178}$$

其中最后一个等式是基于假设 $\Phi$ 是单位的。现在假设 $X \in \mathrm{L}(\mathcal{X})$ 是一个满足 $\Phi(X) = X$ 的算子，并且考虑这个正半定算子

$$\sum_{a \in \Sigma} [X, A_a] [X, A_a]^*. \tag{4.179}$$

展开这个算子并使用 $\Phi$ 是单位的假设和 $\Phi(X) = X$（因此 $\Phi(X^*) = X^*$），得到

$$\begin{aligned} \sum_{a \in \Sigma} [X, A_a] [X, A_a]^* &= \sum_{a \in \Sigma} (X A_a - A_a X)(A_a^* X^* - X^* A_a^*) \\ &= \sum_{a \in \Sigma} (X A_a A_a^* X^* - A_a X A_a^* X^* - X A_a X^* A_a^* + A_a X X^* A_a^*) \\ &= X X^* - \Phi(X) X^* - X \Phi(X^*) + \Phi(X X^*) \\ &= \Phi(X X^*) - X X^*. \end{aligned} \tag{4.180}$$

由于 $\Phi$ 是一个通道，并且是保持迹的，因此前一个方程表示的算子的迹为零。唯一的无迹正半定算子是零算子，因此

$$\sum_{a \in \Sigma} [X, A_a] [X, A_a]^* = 0. \tag{4.181}$$

这意味着每个项 $[X, A_a][X, A_a]^*$ 都是零，因此每个算子 $[X, A_a]$ 都是零。 $\square$

对于任意形式为 $\Phi \in \mathrm{C}(\mathcal{X})$ 的通道，其中 $\mathcal{X}$ 是一个复欧几里得空间，其自然表示为一个形如 $K(\Phi) \in \mathrm{L}(\mathcal{X} \otimes \mathcal{X})$ 的方阵。以下命题证明了 $K(\Phi)$ 的谱半径必然等于 1。

**命题 4.26.** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X})$ 为一个通道。$K(\Phi)$ 的谱半径等于 1。

**证明：** 根据定理 4.24，必然存在一个密度算子 $\rho \in \mathrm{D}(\mathcal{X})$ 使得 $\Phi(\rho) = \rho$，这意味着 $K(\Phi)$ 有一个特征值等于 1。剩下的则是证明 $K(\Phi)$ 的每个特征值的绝对值都不超过 1，这等价于对于每个非零算子 $X \in \mathrm{L}(\mathcal{X})$ 和复数 $\lambda \in \mathbb{C}$ 满足：

$$\Phi(X) = \lambda X, \tag{4.182}$$

有 $|\lambda| \le 1$。假设 $X \in \mathrm{L}(\mathcal{X})$ 和 $\lambda \in \mathbb{C}$ 满足 (4.182)。根据推论 3.43，有 $\|\Phi\|_1 = 1$，因此

$$1 \ge \frac{\|\Phi(X)\|_1}{\|X\|_1} = \frac{\|\lambda X\|_1}{\|X\|_1} = |\lambda|. \tag{4.183}$$

所需的 $\lambda$ 的界限成立，从而完成了证明。 $\square$

尽管每个通道 $\Phi \in \mathrm{C}(\mathcal{X})$ 的自然表示 $K(\Phi)$ 的谱半径必须等于 1，但一般情况下 $K(\Phi)$ 的谱范数不会等于 1。正如下面的定理所证明的，只有当 $\Phi$ 是幺正通道时才会发生这种情况。与定理 4.24 类似，在证明这个事实时不需要完全正定性的性质，因此它不仅适用于通道，还适用于所有正的和保迹的映射。

**定理 4.27.** 设 $\mathcal{X}$ 是一个复欧几里得空间，$\Phi \in \mathrm{T}(\mathcal{X})$ 是一个正的和保迹的映射。则 $\Phi$ 是幺正的当且仅当 $\|K(\Phi)\| = 1$。

**证明：** 首先假设 $\Phi$ 是一个幺正通道。很明显，$\|K(\Phi)\| \ge 1$，根据定理 4.24 可知 $K(\Phi) \mathrm{vec}(\rho) = \mathrm{vec}(\rho)$ 对于某个密度算符 $\rho \in \mathrm{D}(\mathcal{X})$ 成立。因此只需证明 $\|K(\Phi)\| \le 1$，即等价于条件

$$\|\Phi(X)\|_2 \le \|X\|_2 \tag{4.185}$$

对于所有 $X \in \mathrm{L}(\mathcal{X})$ 成立。

首先考虑任意的厄米算符 $H \in \mathrm{Herm}(\mathcal{X})$。令 $H = \sum_{k=1}^n \lambda_k x_k x_k^*$ 为 $H$ 的谱分解，其中 $n = \mathrm{dim}(\mathcal{X})$，并且令 $\rho_k = \Phi(x_k x_k^*)$ 对于每个 $k \in \{1, \dots, n\}$。由于 $\Phi$ 是正的且保迹的，$\rho_1, \dots, \rho_n$ 是密度算子。此外，由于 $\Phi$ 是幺正的，所以 $\rho_1 + \dots + \rho_n = \mathbb{1}$。有

$$\|\Phi(H)\|_2^2 = \left\| \sum_{k=1}^n \lambda_k \rho_k \right\|_2^2 = \sum_{1 \le j,k \le n} \lambda_j \lambda_k \langle \rho_j, \rho_k \rangle. \tag{4.188}$$

柯西-施瓦茨不等式暗示了

$$\begin{aligned} \sum_{1 \le j,k \le n} \lambda_j \lambda_k \langle \rho_j, \rho_k \rangle &\le \sqrt{\sum_{1 \le j,k \le n} \lambda_j^2 \langle \rho_j, \rho_k \rangle} \sqrt{\sum_{1 \le j,k \le n} \lambda_k^2 \langle \rho_j, \rho_k \rangle} \\ &= \sum_{k=1}^n \lambda_k^2 = \|H\|_2^2, \end{aligned} \tag{4.189}$$

其中第一个等式是由于 $\sum \rho_j = \mathbb{1}$ 的事实得到的。因此已经证明对于所有厄米算符 $H \in \mathrm{Herm}(\mathcal{X})$，有 $\|\Phi(H)\|_2 \le \|H\|_2$。

现在考虑任意算符 $X \in \mathrm{L}(\mathcal{X})$，可以写成 $X = H + iK$，其中 $H = \frac{X+X^*}{2}$ 和 $K = \frac{X-X^*}{2i}$ 为厄米算符。观察到 $\|X\|_2^2 = \|H\|_2^2 + \|K\|_2^2$。由于 $\Phi$ 必须保持厄米性，因此可以得到

$$\|\Phi(X)\|_2^2 = \|\Phi(H) + i\Phi(K)\|_2^2 = \|\Phi(H)\|_2^2 + \|\Phi(K)\|_2^2. \tag{4.192}$$

因此

$$\|\Phi(X)\|_2^2 = \|\Phi(H)\|_2^2 + \|\Phi(K)\|_2^2 \le \|H\|_2^2 + \|K\|_2^2 = \|X\|_2^2, \tag{4.193}$$

所以 $\|\Phi(X)\|_2 \le \|X\|_2$，符合要求。

现在假设 $\Phi$ 是一个正的并且保持迹的映射，满足 $\|K(\Phi)\| = 1$，这等价于条件 $\|\Phi(X)\|_2 \le \|X\|_2$ 对于每个 $X \in \mathrm{L}(\mathcal{X})$ 成立。特别地，必须满足

$$\|\Phi(\mathbb{1})\|_2 \le \|\mathbb{1}\|_2 = \sqrt{n}. \tag{4.194}$$

由于 $\Phi$ 是正的且保持迹不变，因此 $\Phi(\mathbb{1})$ 是半正定的且迹等于 $n$。当这些观察结果与柯西-施瓦茨不等式结合时，可以得出

$$n = \mathrm{Tr}(\Phi(\mathbb{1})) = \langle \mathbb{1}, \Phi(\mathbb{1}) \rangle \le \|\mathbb{1}\|_2 \|\Phi(\mathbb{1})\|_2 \le n. \tag{4.195}$$

因此，在柯西-施瓦茨不等式中取等号，可以推导出 $\Phi(\mathbb{1})$ 和 $\mathbb{1}$ 是线性相关的。由于 $\mathrm{Tr}(\mathbb{1}) = \mathrm{Tr}(\Phi(\mathbb{1}))$，因此可以得出 $\Phi(\mathbb{1})$ 和 $\mathbb{1}$ 实际上是相等的，从而证明 $\Phi$ 是幺正（unital）的。 $\square$

## 4.3 主导关系

本节介绍了埃尔米特算子的主导关系（Majorization），这是对实向量类似概念的一种推广。直观地说，主导关系形式化了一个对象通过“随机混合过程”从另一个对象获得的概念。可以用多种等价的方式形式化主导关系，无论是对于实向量还是对于埃尔米特算子。一旦形式化，它就是一个非常有用的数学概念。

在量子信息理论中，主导关系在尼尔森定理（第 6 章定理 6.37）中有一个特别引人注目的应用，该定理给出了受限于经典信息传输的两个个体之间可能进行的双分纯态之间转换的精确描述。

### 4.3.1 实向量的主导关系

本书中对实向量的主导关系的定义基于双随机算子的类。在讨论这类算子之后，定义了实向量的主导关系。

#### 双随机算子

设 $\Sigma$ 为一个字母表，并考虑实欧几里得空间 $\mathbb{R}^\Sigma$。作用在这个向量空间上的算子 $A \in \mathrm{L}(\mathbb{R}^\Sigma)$ 被称为随机的，当且仅当：

- 1. 对于每个 $(a, b) \in \Sigma \times \Sigma$， $A(a, b) \ge 0$。
- 2. 对于每个 $b$， $\sum_{a \in \Sigma} A(a, b) = 1$。

这个条件等价于对于每个 $b \in \Sigma$，$Ae_b$ 是一个概率向量，或者等价地说，$A$ 将概率向量映射为概率向量。一个 $A \in \mathrm{L}(\mathbb{R}^\Sigma)$ 被称为双随机（doubly stochastic）的，当且仅当：

- 1. 对于每个 $(a, b) \in \Sigma \times \Sigma$，$A(a, b) \ge 0$。
- 2. 对于每个 $b \in \Sigma$，$\sum_{a \in \Sigma} A(a, b) = 1$。
- 3. 对于每个 $a \in \Sigma$，$\sum_{b \in \Sigma} A(a, b) = 1$。

也就是说，一个算子 $A$ 是双随机的，当且仅当 $A$ 和 $A^{\top}$ (或者等价地，$A$ 和 $A^*$) 都是随机的，这等价于矩阵表示的每一行和每一列都形成一个概率向量。

双随机算子与排列算子有密切的关系。对于每个排列 $\pi \in \mathrm{Sym}(\Sigma)$，定义排列算子 $V_{\pi} \in \mathrm{L}(\mathbb{R}^{\Sigma})$ 为

$$V_{\pi}(a, b) = \begin{cases} 1 & \text{if } a = \pi(b) \\ 0 & \text{否则} \end{cases} \tag{4.196}$$

等价地，$V_{\pi}$ 是满足方程 $V_{\pi} e_{b} = e_{\pi(b)}$ 对于每个 $b \in \Sigma$ 的唯一算子。很明显，排列算子是双随机的。下一个定理证明了所有双随机算子的集合实际上等于排列算子的凸包。

**定理 4.28 (Birkhoff-von Neumann 定理).** 设 $\Sigma$ 为一个字母表，且设 $A \in \mathrm{L}(\mathbb{R}^{\Sigma})$ 为一个算子。当且仅当 $A$ 是双随机的时候，存在一个概率向量 $p \in \mathcal{P}(\mathrm{Sym}(\Sigma))$ 使得

$$A = \sum_{\pi \in \mathrm{Sym}(\Sigma)} p(\pi) V_{\pi}. \tag{4.197}$$

**证明：** 作用于 $\mathbb{R}^{\Sigma}$ 上的所有双随机算子的集合是凸的且紧致的，因此根据定理 1.10，它等于其极点的凸包。因此，定理将从证明中得出结论，即该集合中的每个极点都是一个置换算子。考虑到这个事实，设 $A$ 是一个双随机算子，但不是一个置换算子。将证明 $A$ 不是双随机算子集合的一个极点，这足以完成证明。

假设 $A$ 是双随机但不是置换算子，那么必然存在至少一对 $(a_1, b_1) \in \Sigma \times \Sigma$，使得 $A(a_1, b_1) \in (0,1)$。由于 $\sum_b A(a_1, b) = 1$ 且 $A(a_1, b_1) \in (0,1)$，可以得出结论存在一个索引 $b_2 \neq b_1$ 使得 $A(a_1, b_2) \in (0,1)$。应用类似的推理，但是针对第一个索引而不是第二个，可以得出结论必然存在一个索引 $a_2 \neq a_1$ 使得 $A(a_2, b_2) \in (0,1)$。重复这个论证，最终可以找到一个偶数长度的闭环，其中包含在区间 $(0,1)$ 中的 $A$ 的条目，交替出现在第一个和

图4.1：一个由 $A$ 的条目组成的闭环示例，这些条目包含在区间 $(0, 1)$ 内。虚线表示闭环。

第二个索引（即行和列之间）。必须最终形成一个闭环，因为矩阵 $A$ 中的条目只有有限多个；通过适当选择关闭闭环的条目，可以避免出现奇数长度的闭环。图4.1说明了这个过程。设 $\varepsilon \in (0, 1)$ 为刚才描述的闭环中条目的最小值，并定义 $B$ 为通过将闭环中的每个条目设置为 $\pm\varepsilon$（如图4.2所示，交替正负号）而获得的算子。将 $B$ 中的所有其他条目设置为0。

最后，考虑算符 $A + B$ 和 $A - B$。由于 $A$ 是双随机的，而 $B$ 的行和列之和都为0，因此 $A + B$ 和 $A - B$ 的行和列之和也都等于1。由于 $\varepsilon$ 被选择为不大于所选闭环中的最小元素，$A + B$ 和 $A - B$ 的所有元素都不为负，因此 $A + B$ 和 $A - B$ 都是双随机的。由于 $B$ 非零，所以 $A + B$ 和 $A - B$ 是不同的。因此，
$$A = \frac{1}{2}(A + B) + \frac{1}{2}(A - B) \qquad (4.198)$$
是双随机算符的一个适当凸组合，因此不是双随机算符集合中的极点。 $\square$

## 对于实向量的主导性的定义和特征

基于双随机算子的作用，对于实数向量的主导关系的定义如下。

定义4.29：让 $\Sigma$ 是一个字母表，让 $u, v \in \mathbb{R}^\Sigma$ 是向量。如果且仅如果存在一个双随机算子 $A \in L(\mathbb{R}^\Sigma)$，使得 $v=Au$，则称 $u$ 主导 $v$，记作 $v \prec u$。

一个算子 $A$ 是双随机的当且仅当它等于排列算子的凸组合，因此关系 $v \prec u$ 恰好在 $v$ 可以通过随机选择一个排列 $\pi \in \text{Sym}(\Sigma)$，相对于一个选择的分布 $p \in \mathcal{P}(\text{Sym}(\Sigma))$ 来获得时成立。根据选择的排列 $\pi$ 对 $u$ 的条目进行洗牌，并在 $p$ 方面对结果向量进行平均。以下定理提供了实向量主导关系的两种替代描述。定理的陈述使用了以下符号：对于每个向量 $u \in \mathbb{R}^\Sigma$ 和 $|\Sigma|=n$，有
$$r(u) = (r_1(u), \dots, r_n(u)) \qquad (4.199)$$
表示通过按降序对 $u$ 的条目进行排序而获得的向量。换句话说，有
$$\{u(a) : a \in \Sigma\} = \{r_1(u), \dots, r_n(u)\}, \qquad (4.200)$$
其中等式将方程的两边视为多重集合，并且
$$r_1(u) \ge \dots \ge r_n(u). \qquad (4.201)$$

定理4.30：设 $\Sigma$ 为一个字母表，$u, v \in \mathbb{R}^\Sigma$。以下陈述等价：
1. $v \prec u$。
2. 对于 $n = |\Sigma|$，有
   $$r_1(u) + \dots + r_m(u) \ge r_1(v) + \dots + r_m(v) \qquad (4.202)$$
   对于每个选择的 $m \in \{1, \dots, n-1\}$，以及
   $$r_1(u) + \dots + r_n(u) = r_1(v) + \dots + r_n(v). \qquad (4.203)$$
3. 存在一个酉算子 $U \in \text{U}(\mathbb{C}^\Sigma)$ 使得对于双随机算子 $A \in L(\mathbb{R}^\Sigma)$ 定义为
   $$A(a, b) = |U(a, b)|^2 \qquad (4.204)$$
   对于每个 $(a, b) \in \Sigma \times \Sigma$，有 $v = Au$。

证明：首先假设命题1成立，即存在一个双随机算子 $A \in L(\mathbb{R}^\Sigma)$ 使得 $Au = v$。我们将证明
$$\sum_{a \in \Sigma} u(a) = \sum_{a \in \Sigma} v(a), \qquad (4.205)$$
并且对于每个子集 $S \subseteq \Sigma$，存在一个子集 $T \subseteq \Sigma$ 使得 $|S| = |T|$ 和
$$\sum_{a \in T} u(a) \ge \sum_{a \in S} v(a). \qquad (4.206)$$
这将意味着陈述2；条件 (4.205) 等价于 (4.203) ，而 (4.206) 在考虑 $S$ 包含 $v$ 的前 $m$ 个最大条目的情况下暗示了 (4.202) ，其中 $m \in \{1, \dots, n-1\}$。第一个条件 (4.205) 是由假设 $A$ 是随机的立即得到的：
$$\sum_{a \in \Sigma} v(a) = \sum_{a \in \Sigma} (Au)(a) = \sum_{a, b \in \Sigma} A(a,b)u(b) = \sum_{b \in \Sigma} u(b). \qquad (4.207)$$

为了证明第二个条件，首先观察到 Birkhoff–von Neumann 定理（定理4.28）暗示了
$$A = \sum_{\pi \in \text{Sym}(\Sigma)} p(\pi) V_{\pi} \qquad (4.208)$$
对于某个概率向量的选择 $p \in \mathcal{P}(\text{Sym}(\Sigma))$。对于任意选择的子集 $S \subseteq \Sigma$，表达式 (4.208) 意味着
$$\sum_{a \in S} v(a) = \sum_{a \in S} (Au)(a) = \sum_{\pi \in \text{Sym}(\Sigma)} p(\pi) \sum_{a \in S} u(\pi^{-1}(a)) \qquad (4.209)$$
一个实数集合的凸组合不能超过该集合中的最大元素，因此必然存在一个置换 $\pi \in \text{Sym}(\Sigma)$ 使得
$$\sum_{a \in T_{\pi}} u(a) = \sum_{a \in S} u(\pi^{-1}(a)) \ge \sum_{a \in S} v(a) \qquad (4.210)$$
对于 $T_{\pi} = \{\pi^{-1}(a) : a \in S\}$。由于 $|T_{\pi}| = |S|$，不等式 (4.206) 已经被证明对于一个合适的指标集 $T$ 成立。因此已经证明了陈述1蕴含陈述2。

接下来将证明陈述2蕴含陈述3，这是证明中最困难的蕴含关系。这个蕴含关系将通过对 $|\Sigma|$ 的归纳证明来证明，其中基本情况 $|\Sigma| = 1$ 是平凡的。因此，在证明的剩余部分将假设 $|\Sigma| \ge 2$。由于主导关系在重命名和独立重新排序考虑的向量的索引下是不变的，因此假设 $\Sigma = \{1, \dots, n\}$，$u = (u_1, \dots, u_n)$ 满足 $u_1 \ge \dots \ge u_n$，且 $v = (v_1, \dots, v_n)$ 满足 $v_1 \ge \dots \ge v_n$。

在假设2成立的情况下，必须是这样的情况：对于某个选择的 $k \in \{1, \dots, n\}$，有 $u_1 \ge v_1 \ge u_k$。将 $k$ 固定为所有这些指数中最小的。有两种情况：$k=1$ 和 $k>1$。

如果 $k=1$，那么 $u_1 = v_1$，由此可得
$$u_2 + \dots + u_m \ge v_2 + \dots + v_m \qquad (4.211)$$
对于每个 $m \in \{2, \dots, n-1\}$，以及
$$u_2 + \dots + u_n = v_2 + \dots + v_n. \qquad (4.212)$$
定义向量 $x = (u_2, \dots, u_n)$ 和 $y = (v_2, \dots, v_n)$。根据归纳假设，因此必须存在一个酉算子 $V$，其条目由集合 $\{2, \dots, n\}$ 索引，并具有定义双随机算子 $B$ 的性质：
$$B(a,b) = |V(a,b)|^2 \qquad (4.213)$$
对于所有的 $a,b \in \{2, \dots, n\}$ 满足 $y = Bx$。将 $U$ 取为酉算子
$$U = \begin{pmatrix} 1 & 0 \\ 0 & V \end{pmatrix} \qquad (4.214)$$
并且令 $A$ 定义为
$$A(a,b) = |U(a,b)|^2 \qquad (4.215)$$
对于所有的 $a,b \in \{1, \dots, n\}$，有 $v = Au$，如所需。

如果 $k > 1$，那么 $u_1 > v_1 \ge u_k$，因此必定存在一个实数 $\lambda \in [0, 1)$ 使得 $v_1 = \lambda u_1 + (1 - \lambda) u_k$。定义向量 $x = (x_2, \dots, x_n)$ 和 $y = (y_2, \dots, y_n)$ 为
$$x = (u_2, \dots, u_{k-1}, (1-\lambda)u_1 + \lambda u_k, u_{k+1}, \dots, u_n),$$
$$y = (v_2, \dots, v_n). \qquad (4.216)$$
对于 $m \in \{2, \dots, k-1\}$ 成立
$$x_2 + \dots + x_m = u_2 + \dots + u_m > (m-1)v_1 \ge v_2 + \dots + v_m, \qquad (4.217)$$
由于 $k$ 是最小的指标，使得 $v_1 \ge u_k$。对于 $m \in \{k, \dots, n\}$ 成立
$$x_2 + \dots + x_m = (1-\lambda)u_1 + u_2 + \dots + u_{k-1} + \lambda u_k + u_{k+1} + \dots + u_m \qquad (4.218)$$
$$= u_1 + \dots + u_m - v_1 \ge v_1 + \dots + v_m - v_1 = v_2 + \dots + v_m.$$

根据归纳假设，必然存在一个酉算子 $V$，其元素由集合 $\{2, \dots, n\}$ 索引，由其定义的双随机算子 $B$ 满足
$$B(a, b) = |V(a, b)|^2 \qquad (4.219)$$
对于任意的 $a, b \in \{2, \dots, n\}$，满足 $y = Bx$。令 $W$ 为酉算子，定义如下：
$$\begin{aligned} W e_1 &= \sqrt{\lambda}e_1 - \sqrt{1 - \lambda}e_k, \\ W e_k &= \sqrt{1 - \lambda}e_1 + \sqrt{\lambda}e_k, \end{aligned} \qquad (4.220)$$
并且 $W e_a = e_a$ 对于 $a \in \{2, \dots, n\} \setminus \{k\}$，并且让
$$U = \begin{pmatrix} 1 & 0 \\ 0 & V \end{pmatrix} W. \qquad (4.221)$$
矩阵 $U$ 的元素可以明确计算得到，它们由以下给出：
$$\begin{aligned} U(1, 1) &= \sqrt{\lambda} & U(a, 1) &= -\sqrt{1 - \lambda} V(a, k) \\ U(1, k) &= \sqrt{1 - \lambda} & U(a, k) &= \sqrt{\lambda} V(a, k) \\ U(1, b) &= 0 & U(a, b) &= V(a, b) \end{aligned} \qquad (4.222)$$
对于 $a \in \{2, \dots, n\}$ 和 $b \in \{2, \dots, n\} \setminus \{k\}$。令 $A$ 为双随机算子定义为
$$A(a, b) = |U(a, b)|^2 \qquad (4.223)$$
对于每一个 $a, b \in \{1, \dots, n\}$，得到一个矩阵，其元素由以下给出：
$$\begin{aligned} A(1, 1) &= \lambda & A(a, 1) &= (1 - \lambda) B(a, k) \\ A(1, k) &= 1 - \lambda & A(a, k) &= \lambda B(a, k) \\ A(1, b) &= 0 & A(a, b) &= B(a, b) \end{aligned} \qquad (4.224)$$
对于 $a \in \{2, \dots, n\}$ 和 $b \in \{2, \dots, n\} \setminus \{k\}$。等价地，
$$A = \begin{pmatrix} 1 & 0 \\ 0 & B \end{pmatrix} D, \qquad (4.225)$$
其中 $D$ 是由以下方式定义的双随机算子：
$$\begin{aligned} D e_1 &= \lambda e_1 + (1 - \lambda) e_k, \\ D e_k &= (1 - \lambda) e_1 + \lambda e_k, \end{aligned} \qquad (4.226)$$
并且 $D e_a = e_a$ 对于 $a \in \{2, \dots, n\} \setminus \{k\}$。它成立
$$Du = \begin{pmatrix} v_1 \\ x \end{pmatrix} \qquad (4.227)$$
因此
$$Au = \begin{pmatrix} v_1 \\ Bx \end{pmatrix} = v. \qquad (4.228)$$
因此已经证明了陈述2蕴含陈述3。

最后一步是观察到陈述3蕴含陈述1，这是显然的，因为由陈述3确定的算子 $A$ 必须是双随机的。 $\square$

注记4.31：根据定理4.30中第一和第三陈述的等价性，自然而然地问是否每个双随机算子 $A \in L(\mathbb{R}^{\Sigma})$ 都可以表示为某个选择的酉算子 $U \in \text{U}(\mathbb{C}^{\Sigma})$ 的 $A(a, b) = |U(a, b)|^2$。这并不是真的：算子
$$A = \frac{1}{2} \begin{pmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{pmatrix} \qquad (4.229)$$
在 $L(\mathbb{R}^3)$ 中是一个不能通过这种方式从酉算子推导出来的双随机算子的例子。实际上，如果 $A$ 是从酉算子 $U \in \text{U}(\mathbb{C}^3)$ 推导出来的，那么 $U$ 必须具有以下形式：
$$U = \frac{1}{\sqrt{2}} \begin{pmatrix} 0 & \alpha_2 & \alpha_1 \\ \alpha_3 & 0 & \beta_1 \\ \beta_3 & \beta_2 & 0 \end{pmatrix} \qquad (4.230)$$
其中 $\alpha_1, \alpha_2, \alpha_3, \beta_1, \beta_2$ 和 $\beta_3$ 是单位圆上的复数。然而，如果 $U$ 是酉的，那么它必须成立
$$I = UU^* = \frac{1}{2} \begin{pmatrix} |\alpha_1|^2 + |\alpha_2|^2 & \alpha_1 \overline{\beta_1} & \alpha_2 \overline{\beta_2} \\ \overline{\alpha_1} \beta_1 & |\alpha_3|^2 + |\beta_1|^2 & \alpha_3 \overline{\beta_3} \\ \overline{\alpha_2} \beta_2 & \overline{\alpha_3} \beta_3 & |\beta_2|^2 + |\beta_3|^2 \end{pmatrix}. \qquad (4.231)$$
然而，这是不可能的，因为右边算符的非对角线条目中没有一个可以等于零，对于单位圆上的复数 $\alpha_j, \beta_j$ 而言。

### 4.3.2 Hermite算子的主导关系

现在将为厄米算符定义主导关系。这个关系继承了其实向量类似物的基本特征；并且类似于其实向量类似物，它可以用多种方式来描述。在讨论其替代特征之后，将介绍两个Hermitian算子的主导应用。

### 对Hermitian算子的主导定义和特征

类似于先前对实向量主导关系的直观描述，可以认为一个Hermitian算子 $X$ 主导另一个Hermitian算子 $Y$ 当且仅当 $Y$ 可以通过“随机混合”过程从 $X$ 获得。在量子环境中，自然地将“随机混合”的概念形式化为考虑混合酉通道作为代表性过程。下面给出了Hermitian算子主导关系的定义，采用了这个观点。

定义4.32：设 $X, Y \in \text{Herm}(\mathcal{X})$ 为Hermitian算子，其中 $\mathcal{X}$ 是一个复欧几里得空间。如果存在一个混合酉通道 $\Phi \in \text{C}(\mathcal{X})$，使得 $\Phi(X) = Y$，则称 $X$ 主导 $Y$，记作 $Y \prec X$。

没有理由优先选择定义4.32而不是一种可能的替代方案，在这种替代方案中，$\Phi$ 的条件被替换为 $\Phi$ 是一个双随机通道（unital channel）。这确实是一种自然的替代方案，因为双随机通道在某种意义上类似于作用在实欧几里得空间上的双随机算子，而混合酉通道类似于排列算子的凸组合。直接的量子模拟 Birkhoff-von Neumann 定理不成立，这导致了两种可能的 Hermitian 算子主导定义之间的明显差异。

以下定理证明了这两种替代方案实际上是等价的。该定理还为 Hermitian 算子的主导关系提供了另外两种表征，其中第二种表征建立了 Hermitian 算子的主导关系与实向量的主导关系之间的直接联系（应用于所考虑的 Hermitian 算子的特征值向量）。

## 定理4.33（乌尔曼）

设 $X, Y \in \text{Herm}(\mathcal{X})$ 为厄米算子，其中 $\mathcal{X}$ 为复欧几里得空间。以下陈述等价：

- 1. $Y \prec X$。
- 2. 存在一个单位通道 $\Phi \in \text{C}(\mathcal{X})$ 使得 $Y = \Phi(X)$。
- 3. 存在一个正的、保迹的、单位的映射 $\Phi \in \text{T}(\mathcal{X})$ 使得 $Y = \Phi(X)$。
- 4. $\lambda(Y) \prec \lambda(X)$。

**证明。** 在假设陈述1成立的情况下，存在一个混合-幺正通道 $\Phi \in \text{C}(\mathcal{X})$ 使得 $Y = \Phi(X)$。任何这样的通道必然是单位的，因此陈述1显然蕴含陈述2。由于每个单位通道都是正的、保迹的和单位的，陈述2显然蕴含陈述3。

现在假设陈述3成立。令 $n = \dim(\mathcal{X})$，并且令
$$X = \sum_{j=1}^{n} \lambda_{j}(X) x_{j} x_{j}^{*} \quad \text{和} \quad Y = \sum_{k=1}^{n} \lambda_{k}(Y) y_{k} y_{k}^{*} \quad (4.232)$$
分别是 $X$ 和 $Y$ 的谱分解。由于 $\Phi(X) = Y$，可以得出结论
$$\lambda_{k}(Y) = \sum_{j=1}^{n} \lambda_{j}(X) y_{k}^{*} \Phi(x_{j} x_{j}^{*}) y_{k} \quad (4.233)$$
对于每个 $k \in \{1, \dots, n\}$。等价地，$\lambda(Y) = A \lambda(X)$ 对于 $A \in \text{L}(\mathbb{R}^{n})$ 是成立的，其中 $A$ 是如下定义的算子：
$$A(k, j) = y_{k}^{*} \Phi(x_{j} x_{j}^{*}) y_{k} \quad (4.234)$$
对于每个 $j, k \in \{1, \dots, n\}$。由于 $\Phi$ 的正定性，矩阵 $A$ 的每个元素都是非负的；由于 $\Phi$ 是迹保持的事实，有
$$\sum_{k=1}^{n} A(k, j) = 1 \quad (4.235)$$
对于每个 $j \in \{1, \dots, n\}$；由于 $\Phi$ 是单位（unital）的事实，有
$$\sum_{j=1}^{n} A(k, j) = 1 \quad (4.236)$$
对于每个 $k \in \{1, \dots, n\}$。因此，算子 $A$ 是双随机的，所以 $\lambda(Y) \prec \lambda(X)$。因此，已经证明了陈述3蕴含了陈述4。

最后，假设 $\lambda(Y) \prec \lambda(X)$，并再次考虑 $X$ 和 $Y$ 的谱分解（如式 (4.232) 所示）。由于 $\lambda(Y) \prec \lambda(X)$，根据定理4.28，存在一个概率向量 $p \in \mathcal{P}(S_n)$，使得
$$\lambda_k(Y) = \sum_{\pi \in S_n} p(\pi) \lambda_{\pi(k)}(X) \quad (4.237)$$
对于所有 $k \in \{1, \dots, n\}$。通过定义一个酉算子
$$U_\pi = \sum_{k=1}^n y_k x_{\pi(k)}^* \quad (4.238)$$
对于每个排列 $\pi \in S_n$，都有
$$\begin{aligned} \sum_{\pi \in S_n} p(\pi) U_\pi X U_\pi^* &= \sum_{k=1}^n \sum_{\pi \in S_n} p(\pi) \lambda_{\pi(k)}(X) y_k y_k^* \\ &= \sum_{k=1}^n \lambda_k(Y) y_k y_k^* = Y. \end{aligned} \quad (4.239)$$
因此成立 $Y \prec X$，所以陈述4蕴含陈述1，从而完成了证明。 $\square$

## 厄米算符主导的两个应用

接下来的定理提供了厄米算符主导的一些应用示例。第一个定理的证明基于定理4.33，它提供了一个精确的描述，即哪些实向量可以作为给定厄米算符的对角元素，相对于任意选择的正交基。

**定理4.34 (Schur-Horn定理)。** 设 $\mathcal{X}$ 为一个复欧几里得空间，令 $n = \text{dim}(\mathcal{X})$，且 $X \in \text{Herm}(\mathcal{X})$ 为一个厄米算子。以下两个逆命题相互成立：

- 1. 对于每个正交基 $\{x_1, \dots, x_n\} \subset \mathcal{X}$，由向量 $v \in \mathbb{R}^n$ 定义的 $v(k) = x_k^* X x_k$ 对于每个 $k \in \{1, \dots, n\}$ 满足 $v \prec \lambda(X)$。
- 2. 对于每个满足 $v \prec \lambda(X)$ 的向量 $v \in \mathbb{R}^n$，存在一个正交基 $\{x_1, \dots, x_n\} \subset \mathcal{X}$，使得对于每个 $k \in \{1, \dots, n\}$ 有 $v(k) = x_k^* X x_k$。

**证明。** 假设 $\{x_1, \dots, x_n\}$ 是 $\mathcal{X}$ 的正交归一基，并且 $v \in \mathbb{R}^n$ 被定义为 $v(k) = x_k^* X x_k$ 对于每个 $k \in \{1, \dots, n\}$。定义一个映射 $\Phi \in \text{T}(\mathcal{X})$ 为
$$\Phi(Y) = \sum_{k=1}^n x_k x_k^* Y x_k x_k^* \quad (4.240)$$
对于每个算子 $Y \in \text{L}(\mathcal{X})$，观察到 $\Phi$ 是一个压缩通道（pinching channel）。根据命题4.6，可以得出 $\Phi$ 是一个混合酉通道。因此，有 $\Phi(X) \prec X$，这意味着根据定理4.33，有 $\lambda(\Phi(X)) \prec \lambda(X)$。由于
$$\Phi(X) = \sum_{k=1}^n v(k) x_k x_k^*, \quad (4.241)$$
很明显
$$\text{spec}(\Phi(X)) = \{v(1), \dots, v(n)\}, \quad (4.242)$$
或者等价地
$$\lambda(\Phi(X)) = W_\pi v \quad (4.243)$$
对于一个排列算子 $W_\pi$，其效果是对条目进行排序，使 $v$ 从大到小排列：
$$(W_\pi v)(1) \ge \dots \ge (W_\pi v)(n). \quad (4.244)$$
由此可知 $v \prec \lambda(X)$，这是需要证明的第一个推论。

现在假设 $v \in \mathbb{R}^n$ 是一个满足 $v \prec \lambda(X)$ 的向量，令
$$X = \sum_{k=1}^n \lambda_k(X) u_k u_k^* \quad (4.245)$$
是 $\mathcal{X}$ 的谱分解。根据定理4.30，假设 $v \prec \lambda(X)$ 意味着存在一个单位（unitary）算子 $U \in \text{U}(\mathbb{C}^n)$ 使得，对于 $A \in \text{L}(\mathbb{R}^n)$ 定义为
$$A(j, k) = |U(j, k)|^2 \quad (4.246)$$
对于 $j, k \in \{1, \dots, n\}$，有 $v = A \lambda(X)$。定义 $V \in \text{U}(\mathcal{X}, \mathbb{C}^n)$ 为
$$V = \sum_{k=1}^n e_k u_k^* \quad (4.247)$$
并且让
$$x_k = V^* U^* V u_k \quad (4.248)$$
对于每个 $k \in \{1, \dots, n\}$。算子 $V^* U^* V \in \text{U}(\mathcal{X})$ 是一个酉算子，从而 $\{x_1, \dots, x_n\}$ 是 $\mathcal{X}$ 的一个正交归一基。有
$$x_k^* X x_k = \sum_{j=1}^n |U(k, j)|^2 \lambda_j(X) = (A \lambda(X))(k) = v(k), \quad (4.249)$$
建立了第二个蕴含关系。 □

下一个定理是主导性在厄米算符上的第二个应用，它描述了与给定密度算符表示为纯态混合的概率向量集合的特征。

**定理4.35。** 设 $\mathcal{X}$ 为一个复欧几里得空间，$\rho \in \text{D}(\mathcal{X})$ 为一个密度算符，$n = \dim(\mathcal{X})$，$p = (p_1, \dots, p_n)$ 为一个概率向量。存在一个（不一定正交的）单位向量集合 $\{u_1, \dots, u_n\} \subset \mathcal{X}$ 使得
$$\rho = \sum_{k=1}^n p_k u_k u_k^* \quad (4.250)$$
当且仅当 $p \prec \lambda(\rho)$ 时成立。

**证明。** 首先假设
$$\rho = \sum_{k=1}^n p_k u_k u_k^* \quad (4.251)$$
对于一个单位向量集合 $\{u_1, \dots, u_n\} \subset \mathcal{X}$。定义 $A \in \text{L}(\mathbb{C}^n, \mathcal{X})$ 为
$$A = \sum_{k=1}^n \sqrt{p_k} u_k e_k^*, \quad (4.252)$$
观察到 $AA^* = \rho$。它成立
$$A^* A = \sum_{j=1}^n \sum_{k=1}^n \sqrt{p_j p_k} \langle u_k, u_j \rangle E_{k,j}, \quad (4.253)$$
因此
$$e_k^* A^* A e_k = p_k \quad (4.254)$$
对于每个 $k \in \{1, \dots, n\}$。根据定理4.34，这意味着 $p \prec \lambda(A^* A)$。由于
$$\lambda(A^* A) = \lambda(AA^*) = \lambda(\rho), \quad (4.255)$$
由此可得 $p \prec \lambda(\rho)$。定理的一个要求的推论已经被证明。

现在假设 $p \prec \lambda(\rho)$。根据定理4.34，存在一个正交基 $\{x_1, \dots, x_n\}$ 属于 $\mathcal{X}$，具有以下性质：
$$p_k = x_k^* \rho x_k \tag{4.256}$$
对于每个 $k \in \{1, \dots, n\}$。令
$$y_k = \sqrt{\rho} x_k \tag{4.257}$$
并定义
$$u_k = \begin{cases} \frac{y_k}{\|y_k\|} & \text{如果 } y_k \neq 0 \\ z & \text{如果 } y_k = 0 \end{cases} \tag{4.258}$$
对于每个 $k \in \{1, \dots, n\}$，其中 $z \in \mathcal{X}$ 是任意选择的单位向量。有以下结果：
$$\|y_k\|^2 = \langle \sqrt{\rho}x_k, \sqrt{\rho}x_k \rangle = x_k^* \rho x_k = p_k, \tag{4.259}$$
对于每个 $k \in \{1, \dots, n\}$，因此
$$\sum_{k=1}^n p_k u_k u_k^* = \sum_{k=1}^n y_k y_k^* = \sum_{k=1}^n \sqrt{\rho} x_k x_k^* \sqrt{\rho} = \rho. \tag{4.260}$$
这证明了定理的另一个必要条件。 $\square$

## 4.4 练习题

- 4.1. 设 $\mathcal{X}$ 为一个维度为3的复欧几里得空间， $\Phi \in \text{C}(\mathcal{X})$ 为一个舒尔信道。证明 $\Phi$ 是一个混合酉信道。
- 4.2. 对于每个大于等于2的正整数 $n$，定义一个单位信道 $\Phi_n \in \text{C}(\mathbb{C}^n)$ 为
  $$\Phi_n(X) = \frac{\text{Tr}(X) \mathbb{1}_n - X^\top}{n - 1} \tag{4.261}$$
  对于每个 $X \in \text{L}(\mathbb{C}^n)$，其中 $\mathbb{1}_n$ 表示 $\mathbb{C}^n$ 上的单位算子。证明当 $n$ 为奇数时， $\Phi_n$ 不是混合酉信道。这个练习的正确解法推广了例子4.3，但当 $n \ge 5$ 时，需要使用不同的论证方法。
- 4.3. 设 $n$ 为正整数，令 $\mathcal{X} = \mathbb{C}^{\mathbb{Z}_n}$，令 $\{W_{a,b} : a,b \in \mathbb{Z}_n\} \subset \text{U}(\mathcal{X})$ 为作用在 $\mathcal{X}$ 上的离散 Weyl 算子集合，令 $\Phi \in \text{C}(\mathcal{X})$ 为一个通道。证明以下两个陈述等价：
  - 1. $\Phi$ 既是 Schur 通道又是 Weyl 协变通道。
  - 2. 存在一个概率向量 $p \in \mathcal{P}(\mathbb{Z}_n)$ 使得
    $$\Phi(X) = \sum_{a \in \mathbb{Z}_n} p(a) W_{0,a} X W_{0,a}^* \tag{4.262}$$
    对于所有 $X \in \text{L}(\mathcal{X})$。
- 4.4. 设 $\mathcal{X}$ 为一个复欧几里得空间，$\Phi \in \text{T}(\mathcal{X})$ 为一个保持厄米性的映射。证明以下两个陈述等价：
  - 1. $\Phi$ 是正的、保迹、单位的。
  - 2. $\Phi(H) \prec H$ 对于每个厄米算子 $H \in \text{Herm}(\mathcal{X})$。
- 4.5. 设 $\mathcal{X}$ 为复欧几里得空间，$\rho \in \text{D}(\mathcal{X})$ 为密度算子，设 $p = (p_1, \dots, p_m)$ 为概率向量，且假设 $p_1 \geq p_2 \geq \dots \geq p_m$。证明存在单位向量 $u_1, \dots, u_m \in \mathcal{X}$ 满足
  $$\rho = \sum_{k=1}^m p_k u_k u_k^* \tag{4.263}$$
  当且仅当
  $$p_1 + \dots + p_k \leq \lambda_1(\rho) + \dots + \lambda_k(\rho) \tag{4.264}$$
  对于所有满足 $1 \leq k \leq \text{rank}(\rho)$ 的 $k$。对于这个问题的一个正确解决方案是将定理 4.35 推广，因为 $m$ 不需要与 $\mathcal{X}$ 的维度相同。
- 4.6. 设 $\mathcal{X}$ 为一个复欧几里得空间，设 $n = \dim(\mathcal{X})$，设 $\Phi \in \text{C}(\mathcal{X})$ 为一个单位（unital）通道。根据第 1.1.3 节中讨论的约定，设 $s_1(Y) \geq \dots \geq s_n(Y)$ 表示给定算子 $Y \in \text{L}(\mathcal{X})$ 的奇异值，按从大到小的顺序排列，并且当 $k > \text{rank}(Y)$ 时，取 $s_k(Y) = 0$。证明，对于每个算子 $X \in \text{L}(\mathcal{X})$，有
  $$s_1(X) + \dots + s_m(X) \geq s_1(\Phi(X)) + \dots + s_m(\Phi(X)) \tag{4.265}$$
  对于每个 $m \in \{1, \dots, n\}$。

## 4.5 参考文献备注

在数学文献中，单位通道（unital channel）有时被称为双重随机映射，尽管这个术语也被用来指代正（但不一定完全正）的、保迹的和单位的映射。Landau和Streater [142]研究了单位通道集合的极端点；定理4.21、例4.3和定理4.23中的事实出现在他们的论文中。Tregub [202]之前就已经发现了与正、保迹和单位映射相关的结果，他还给出了一个不是混合酉的单位通道的不同例子（也是一个Schur通道）。这种类型的另一类例子出现在Kümmerer和Maassen [140]的工作中。

混合酉通道通常被称为随机酉通道，如Audenaert和Scheel [18]的情况。这种术语的一个缺点是它与不同概念相关的术语冲突，即从给定分布中随机选择酉算子的考虑（通常是与Haar测度相关的分布，如第7章后面将讨论的）。

Alber、Beth、Charnes、Delgado、Grassl和Mussinger [4]提出了环境辅助通道校正的概念。基于这个概念，混合酉通道的特征化，如定理4.8所证明的，是由Gregoratti和Werner [80]的稍微更一般的结果得出的。Bussemi [43]通过使用这个特征化和推论2.48证明了推论4.11。

离散的Weyl算子出现在Weyl对量子力学群论方面的研究中。（例如，请参见[228]第IV章的第14和15节。）协变性的概念不仅适用于离散的Weyl算子和量子通道，还适用于其他一些集合的酉算子和代数对象。例如，在[228]中有关于这个概念的一些讨论，并且Davies [54]更明确地考虑了量子仪器的情况。关于离散的Weyl算子的通道协变性是由Holevo [109, 110]考虑的，定理4.14所表示的事实可以从那项工作中推导出来。

Schur [190]证明了正半定锥在逐元素乘积下是封闭的，这个事实现在被称为Schur乘积定理。算子的逐元素乘积被称为Schur乘积，而Schur映射因此而得名。术语Hadamard乘积是有时也用于指代逐元素乘积，并且相应的舒尔映射有时被称为哈达玛映射。舒尔映射有时也被一些作者称为对角映射，因为它们对应于具有对角Kraus算子的映射（正如定理4.19中所述）。定理4.25是由Kribs [138]提出的，他的证明使用了Lindblad [149]的论文中的论证。量子通道的不动点、单态通道和其他类别的完全正态映射也已经被其他研究者研究过，包括Bratteli、Jorgensen、Kishimoto和Werner [42]，Arias、Gheondea和Gutter [13]等人。

定理4.27是Perez-García、Wolf、Petz和Ruskai [172]的一个定理的特例。（该定理适用于更一般的范数类，而不仅仅是谱范数。）

对于实向量的主导概念是在二十世纪上半叶由几位数学家（包括Hardy、Littlewood、Pólya、Schur、Rado和Horn）发展起来的。关于这一历史的详细信息可以在Marshall、Olkin和Arnold [154]中找到。将这一概念推广到Hermitian算子是由Uhlmann [206, 207, 208]完成的，定理4.33也是由他提出的。（另见Alberti和Uhlmann [6]的书。）定理4.34的两个推论分别由Schur [189]和Horn [113]证明，定理4.35是由Nielsen [164]提出的。

## 第5章 量子熵和源编码

量子态的*von Neumann*熵是一个信息论上的度量，用于衡量该态固有的随机性或不确定性，而一个量子态相对于另一个量子态的量子相对熵是衡量第一个态与第二个态之间差异程度的相关度量。本章定义了这些函数，建立了它们的一些基本性质，并解释了它们与源编码任务的关系。

## 5.1 经典熵

冯·诺伊曼熵和量子相对熵函数是经典信息论概念的量子对应物：Shannon熵和（经典）相对熵函数。从这些经典概念开始讨论冯·诺伊曼熵和量子相对熵函数的数学性质是合适的，因为对它们的研究自然地建立在它们的经典对应物之上。

### 5.1.1 经典熵函数的定义

关于下面的定义，香农熵被指定为对于任何具有非负元素的向量，在任何实欧几里得空间上。虽然最常见的情况是考虑这个函数其参数是一个概率向量的情况，但将其定义域以这种方式扩展是方便的。

定义5.1. 设 $\Sigma$ 为一个字母表，设 $u \in [0, \infty)^{\Sigma}$ 为一个由 $\Sigma$ 索引的非负实数向量。定义向量 $u$ 的Shannon熵为
$$H(u) = - \sum_{a \in \Sigma, u(a)>0} u(a) \log(u(a)). \eqno (5.1)$$

香农熵 $H(p)$ 是一个概率向量 $p \in \mathcal{P}(\Sigma)$ 的一种度量，表示分布中固有的随机性，以比特为单位。另外，$H(p)$ 也可以描述为在结果被学习之前，对由 $p$ 描述的随机过程的结果存在的不确定性的比特数，或者是作为学习哪个元素 $a \in \Sigma$ 由这样一个过程产生而获得的信息量的比特数。

例如，在简单情况下，当 $\Sigma = \{0, 1\}$ 且 $p(0) = p(1) = 1/2$ 时，有 $H(p) = 1$。这是自然的，因为人们期望均匀生成的随机比特的不确定性量，以比特为单位，应为1比特。相反，对于完全确定性的过程，即 $p$ 是一个基本单位向量的情况，没有随机性或不确定性，也没有在选择被学习时获得的信息增益。相应地，在这种情况下，熵 $H(p)$ 为零。

然而，重要的是要认识到，对于香农熵的直观描述，作为随机性、不确定性或信息增益的度量，必须被视为代表期望而不是绝对或确定的度量。以下示例说明了这一点。

例5.2. 令 $m$ 为正整数，令
$$\Sigma = \{0, 1, \dots, 2^{m^2}\}, \eqno (5.2)$$
并定义一个概率向量 $p \in \mathcal{P}(\Sigma)$ 如下：
$$p(a) = \begin{cases} 1 - \frac{1}{m} & \text{如果 } a = 0 \\ \frac{1}{m} 2^{-m^2} & \text{如果 } 1 \le a \le 2^{m^2}. \end{cases} \eqno (5.3)$$

计算表明 $H(p) > m$，然而在由 $p$ 描述的随机选择中，结果0出现的概率为 $1 - 1/m$。因此，随着 $m$ 的增长，一个人变得越来越“确定”结果将为0，然而“不确定性”（由熵测量）却增加。

这个例子并不代表一个悖论，也不表明香农熵不合理地被视为不确定性的度量。如果考虑一个实验，其中独立地选择了非常大数量的 $\Sigma$ 元素，每个元素根据概率向量 $p$ 选择，那么值 $H(p)$ 确实更直观地对应于每个随机选择的平均或预期不确定性的量。

有时候人们谈论一个经典寄存器 X 的香农熵，使用符号 $H(X)$ 来表示这个目的。这是一个方便的简写，解释为指的是概率向量 $p$ 的熵，描述了在考虑的时刻 X 的概率性状态。

当涉及到复合寄存器的香农熵时，会使用类似的符号 $H(X, Y)$ 和 $H(X_1, \dots, X_n)$ 来代替 $H((X, Y))$ 和 $H((X_1, \dots, X_n))$。在类似的情况下，当方便地引用一个以 $(a_1, \dots, a_n)$ 形式写的向量的熵时，会使用符号 $H(a_1, \dots, a_n)$ 来代替 $H((a_1, \dots, a_n))$。

相对熵函数，也被称为库尔巴克-莱布勒散度（Kullback-Leibler divergence），与香农熵密切相关。对于本书而言，引入相对熵的主要动机是它作为关于香农熵的有用分析工具。

**定义 5.3.** 让 $\Sigma$ 是一个字母表，让 $u, v \in [0, \infty)^{\Sigma}$ 是由 $\Sigma$ 索引的非负实数向量。相对熵 $D(u\|v)$ 是指 $u$ 相对于 $v$ 的定义如下。如果 $\text{supp}(u) \subseteq \text{supp}(v)$（即 $u(a) > 0$ 意味着 $v(a) > 0$ 对于所有 $a \in \Sigma$），那么 $D(u\|v)$ 被定义为
$$D(u\|v) = \sum_{a \in \Sigma, u(a) > 0} u(a) \log \left( \frac{u(a)}{v(a)} \right) . \quad (5.4)$$
对于其他选择的 $u$ 和 $v$，定义 $D(u\|v) = \infty$。

与香农熵函数类似，相对熵在其参数为概率向量的情况下最常见，但是再次将其定义域扩展到任意非负实数向量是方便的。对于给定的概率向量 $p, q \in \mathcal{P}(\Sigma)$，相对熵 $D(p\|q)$ 可以被视为 $p$ 与 $q$ 在某种信息论意义上的差异度量。从分析角度来看，它不满足成为真正度量的要求：它不对称，对于某些输入对取无限值，并且不满足三角不等式。当扩展到形式为 $u, v \in [0, \infty)^\Sigma$ 的任意向量时，它也可能取负值。尽管存在这些明显的缺点，相对熵是一种不可或缺的信息论工具。

从香农熵函数中衍生出的两个附加函数是条件香农熵和互信息。两者都涉及到两个经典寄存器 X 和 Y 之间的相关性，并且是对该对的联合概率状态的函数。给定 Y 的条件下，X 的条件香农熵被定义为
$$H(X | Y) = H(X, Y) - H(Y). \qquad (5.5)$$

直观地说，这个量表示在了解 Y 的经典状态后，关于 X 的经典状态的预期不确定性的量。X 和 Y 之间的互信息被定义为
$$I(X : Y) = H(X) + H(Y) - H(X, Y). \qquad (5.6)$$

这个量也可以用另一种方式表示：
$$I(X : Y) = H(Y) - H(Y | X) = H(X) - H(X | Y). \qquad (5.7)$$

通常，人们将这个量视为通过学习 Y 的经典状态而获得的关于 X 的期望信息量，或者（等价地）通过学习 X 的经典状态而获得的关于 Y 的信息量。

### 5.1.2 经典熵函数的性质

Shannon熵和相对熵函数具有各种有用和有趣的性质。本节介绍了这些函数的几个基本性质。

**Shannon熵和相对熵的标量类比**

为了建立Shannon熵和相对熵函数的基本分析性质，有助于定义表示这些函数的标量类比函数。这些标量函数的定义是基于自然对数而不是以2为底的对数，这将简化后续的一些计算，特别是在使用微分计算时。

第一个函数 $\eta: [0, \infty) \to \mathbb{R}$，它表示了 Shannon 熵的标量类比，定义如下：
$$\eta(\alpha) = \begin{cases} -\alpha \ln(\alpha) & \alpha > 0 \\ 0 & \alpha = 0. \end{cases} \eqno(5.8)$$ 

函数 $\eta$ 在其定义域上处处连续，并且对于所有正实数，存在所有阶数的导数。特别地，
$$\eta'(\alpha) = -(1 + \ln(\alpha)) \eqno(5.9)$$ 
和
$$\eta^{(n+1)}(\alpha) = \frac{(-1)^n}{\alpha^n} \eqno(5.10)$$ 
对于所有 $\alpha > 0$。函数 $\eta$ 及其一阶导数 $\eta'$ 的图像如图 5.1 所示。由于 $\eta$ 的二阶导数对于所有 $\alpha > 0$ 都是负的，因此 $\eta$ 是一个凹函数：
$$\eta(\lambda \alpha + (1-\lambda) \beta) \geq \lambda \eta(\alpha) + (1-\lambda) \eta(\beta) \eqno(5.11)$$ 
对于所有 $\alpha, \beta \geq 0$ 和 $\lambda \in [0, 1]$ 成立。

第二个函数 $\theta : [0, \infty)^2 \to (-\infty, \infty]$，表示相对熵的标量类比，定义如下：
$$\theta(\alpha, \beta) = \begin{cases} 0 & \text{if } \alpha = 0 \\ \infty & \text{如果 } \alpha > 0 \text{ 并且 } \beta = 0 \\ \alpha \ln(\alpha) - \alpha \ln(\beta) & \text{如果 } \alpha > 0 \text{ 并且 } \beta > 0. \end{cases} \eqno(5.12)$$

从这个定义可以明显看出，当限制为正实数参数 $\alpha$ 时，值 $\theta(\alpha, \beta)$ 在 $\alpha < \beta$ 时为负，在 $\alpha = \beta$ 时为零，当 $\alpha > \beta$ 时为正。

值得注意的是，函数 $\theta$ 和 $\eta$ 之间存在着关系
$$\theta(\alpha, \beta) = -\beta \eta \left( \frac{\alpha}{\beta} \right), \eqno(5.13)$$
对于所有的 $\alpha \in [0, \infty)$ 和 $\beta \in (0, \infty)$。函数 $\theta$ 在每个点 $(\alpha, \beta)$ 处连续（当 $\beta > 0$ 时）。然而，它在任何点 $(\alpha, 0)$ 处都不连续，因为这样的点的任何邻域都包含有限值和无限值。

关于函数 $\theta$ 的以下有用引理等价于一个常被称为对数和不等式的事实。

**引理 5.4.** 设 $\alpha_0, \alpha_1, \beta_0, \beta_1 \in [0, \infty)$ 为非负实数。它成立：
$$\theta(\alpha_0 + \alpha_1, \beta_0 + \beta_1) \le \theta(\alpha_0, \beta_0) + \theta(\alpha_1, \beta_1). \eqno(5.14)$$

证明。如果 $\beta_0$ 或 $\beta_1$ 之一为零，不等式是显然的。更具体地说，如果 $\beta_0 = 0$ 和 $\alpha_0 = 0$，不等式等价于 $\theta(\alpha_1, \beta_1) \le \theta(\alpha_1, \beta_1)$，这是平凡的；而如果 $\beta_0 = 0$ 和 $\alpha_0 > 0$，(5.14) 的右边是无穷大的。通过对称性，当 $\beta_1 = 0$ 时，类似的论证成立。

在 $\beta_0$ 和 $\beta_1$ 都是正数的情况下，可以通过将恒等式 (5.13) 与 $\eta$ 的凹性结合来证明不等式：
$$\begin{aligned} \theta(\alpha_0, \beta_0) + \theta(\alpha_1, \beta_1) &= -(\beta_0 + \beta_1) \left[ \frac{\beta_0}{\beta_0 + \beta_1} \eta \left( \frac{\alpha_0}{\beta_0} \right) + \frac{\beta_1}{\beta_0 + \beta_1} \eta \left( \frac{\alpha_1}{\beta_1} \right) \right] \\ &\ge -(\beta_0 + \beta_1) \eta \left( \frac{\alpha_0 + \alpha_1}{\beta_0 + \beta_1} \right) \\ &= \theta(\alpha_0 + \alpha_1, \beta_0 + \beta_1), \end{aligned} \eqno(5.16)$$
正如所述。 $\square$

**Shannon熵和相对熵的基本性质**

Shannon熵函数可以用 $\eta$ 函数表示如下：
$$H(u) = \frac{1}{\ln(2)} \sum_{a \in \Sigma} \eta(u(a)), \eqno(5.17)$$
对于任意选择的字母表 $\Sigma$ 和向量 $u \in [0, \infty)^\Sigma$。由于函数 $\eta$ 在其定义域上处处连续，香农熵函数也在其定义域上处处连续。$\eta$ 的凹性暗示了香农熵的凹性，正如以下命题所述。

**命题5.5（香农熵的凹性）。** 设 $\Sigma$ 为一个字母表，设 $u, v \in [0, \infty)^\Sigma$ 为向量，设 $\lambda \in [0, 1]$。则有
$$H(\lambda u + (1 - \lambda)v) \ge \lambda H(u) + (1 - \lambda) H(v). \eqno(5.18)$$

证明。由于函数 $\eta$ 的凹性，有
$$\begin{aligned} H(\lambda u + (1 - \lambda)v) &= \frac{1}{\ln(2)} \sum_{a \in \Sigma} \eta(\lambda u(a) + (1 - \lambda)v(a)) \\ &\ge \frac{\lambda}{\ln(2)} \sum_{a \in \Sigma} \eta(u(a)) + \frac{1 - \lambda}{\ln(2)} \sum_{a \in \Sigma} \eta(v(a)) \\ &= \lambda H(u) + (1 - \lambda) H(v), \end{aligned} \quad (5.19)$$
如所需。 $\square$

下一个命题陈述了涉及向量的直和和张量积的香农熵的两个恒等式。这两个恒等式可以通过直接计算来验证。

**命题5.6。** 设 $\Sigma$ 和 $\Gamma$ 为字母表，设 $u \in [0, \infty)^\Sigma$ 和 $v \in [0, \infty)^\Gamma$ 为向量。则有
$$H(u \oplus v) = H(u) + H(v) \eqno(5.20)$$
和
$$H(u \otimes v) = H(u) \sum_{b \in \Gamma} v(b) + H(v) \sum_{a \in \Sigma} u(a). \eqno(5.21)$$

可以观察到，对于任意选择的概率向量 $p \in \mathcal{P}(\Sigma)$ 和 $q \in \mathcal{P}(\Gamma)$，恒等式 (5.21) 意味着
$$H(p \otimes q) = H(p) + H(q). \quad (5.22)$$
作为同一恒等式的特殊情况，可以得到
$$H(\alpha p) = \alpha H(p) - \alpha \log(\alpha) \quad (5.23)$$
对于每个标量 $\alpha > 0$ 和每个概率向量 $p \in \mathcal{P}(\Sigma)$。相对熵函数可以使用 $\theta$ 函数表示如下：
$$D(u \| v) = \frac{1}{\ln(2)} \sum_{a \in \Sigma} \theta(u(a), v(a)), \quad (5.24)$$
对于任意选择的字母表 $\Sigma$ 和两个向量 $u, v \in [0, \infty)^\Sigma$。因此，相对熵函数在其定义域限制为满足 $\text{supp}(v) = \Sigma$ 的选择时是连续的，但在任何满足 $\text{supp}(v) \neq \Sigma$ 的点 $(u, v)$ 上不连续。

下一个命题表明，任意两个概率向量之间的相对熵都是非负的，这是引理 5.4 的一个应用。

**命题 5.7.** 设 $\Sigma$ 为一个字母表，$u, v \in [0, \infty)^\Sigma$ 为向量。如果满足以下条件
$$\sum_{a \in \Sigma} u(a) \geq \sum_{a \in \Sigma} v(a), \quad (5.25)$$
则 $D(u \| v) \geq 0$。特别地，对于所有概率向量的选择 $p, q \in \mathcal{P}(\Sigma)$，有 $D(p \| q) \geq 0$。

证明. 根据引理 5.4，有
$$D(u \| v) = \frac{1}{\ln(2)} \sum_{a \in \Sigma} \theta(u(a), v(a)) \geq \frac{1}{\ln(2)} \theta \left( \sum_{a \in \Sigma} u(a), \sum_{a \in \Sigma} v(a) \right). \quad (5.26)$$
该命题得出的结论是，对于每个满足 $\alpha \geq \beta$ 的非负实数 $\alpha, \beta \in [0, \infty)$，有 $\theta(\alpha, \beta) \geq 0$。 $\square$

**注记 5.8.** 定理 5.17 建立了相对熵 $D(p \| q)$ 与 1-范数距离 $\|p - q\|_1$ 之间的定量下界，其中 $p$ 和 $q$ 是任意两个概率向量。

命题5.7可以用来证明关于香农熵的上下界，就像以下命题的证明一样。

## 命题 5.9
让 $\Sigma$ 是一个字母表，让 $u \in [0, \infty)^{\Sigma}$ 是一个向量，让

$$\alpha = \sum_{a \in \Sigma} u(a). \quad (5.27)$$

有以下关系

$$0 \leq \mathrm{H}(u) + \alpha \log(\alpha) \leq \alpha \log(|\Sigma|). \quad (5.28)$$

特别地，对于每个概率向量 $p \in \mathcal{P}(\Sigma)$，有 $0 \leq \mathrm{H}(p) \leq \log(|\Sigma|)$。

**证明：** 首先，假设 $p \in \mathcal{P}(\Sigma)$ 是一个概率向量。香农熵 $\mathrm{H}(p)$ 可以写成

$$\mathrm{H}(p) = \sum_{\substack{a \in \Sigma \\ p(a) > 0}} p(a) \log \left( \frac{1}{p(a)} \right), \quad (5.29)$$

这是非负实数的凸组合，因为对于每个 $a \in \Sigma$，有 $p(a) \leq 1$。由此可得 $\mathrm{H}(p) \geq 0$。

接下来，让 $q \in \mathcal{P}(\Sigma)$ 是由 $q(a) = 1/|\Sigma|$ 定义的概率向量，其中 $a \in \Sigma$。可以直接从其定义中计算相对熵 $\mathrm{D}(p\|q)$：

$$\begin{aligned} \mathrm{D}(p\|q) &= \sum_{a \in \Sigma} p(a) \log(p(a)) - \sum_{a \in \Sigma} p(a) \log \left( \frac{1}{|\Sigma|} \right) \\ &= -\mathrm{H}(p) + \log(|\Sigma|). \end{aligned} \quad (5.30)$$

由于 $p$ 和 $q$ 是概率向量，命题5.7表明相对熵 $\mathrm{D}(p\|q)$ 是非负的，因此 $\mathrm{H}(p) \leq \log(|\Sigma|)$。

现在考虑 $u \in [0, \infty)^\Sigma$ 和 $\alpha$，如命题所述。如果 $\alpha = 0$，则必须成立 $u$ 是零向量，此时命题可以直接验证。否则，让 $p \in \mathcal{P}(\Sigma)$ 是由方程 $\alpha p = u$ 定义的概率向量。根据 (5.23)，有

$$\mathrm{H}(u) = \mathrm{H}(\alpha p) = \alpha \mathrm{H}(p) - \alpha \log(\alpha). \quad (5.31)$$

给定 $0 \leq \mathrm{H}(p) \leq \log(|\Sigma|)$，由此可得

$$-\alpha \log(\alpha) \leq \mathrm{H}(u) \leq \alpha \log(|\Sigma|) - \alpha \log(\alpha), \quad (5.32)$$

这完成了证明。 $\square$

命题5.7还导致了一个证明，即香农熵是次可加的，如下命题所述。直观地说，这个性质反映了一个复合寄存器的不确定性不能大于对其各个寄存器的总不确定性的思想。

## 命题 5.10 (香农熵的次可加性)
设 $X$ 和 $Y$ 为经典寄存器。对于这些寄存器的任意概率状态，有

$$H(X, Y) \leq H(X) + H(Y). \quad (5.33)$$

**证明：** 设 $p \in \mathcal{P}(\Sigma \times \Gamma)$ 表示一对 $(X, Y)$ 的任意概率状态，$\Sigma$ 和 $\Gamma$ 分别为 $X$ 和 $Y$ 的经典状态集。基于相对熵的定义和对数的基本性质的计算揭示了相等关系：

$$D(p \| p[X] \otimes p[Y]) = H(X) + H(Y) - H(X, Y). \quad (5.34)$$

根据命题5.7，一个概率向量相对于另一个的相对熵是非负的，因此得到所需的不等式。 $\square$

可以观察到命题5.10等价于两个寄存器之间的互信息 $I(X:Y)$ 必定是非负的，或者等价地说，给定另一个寄存器 $X$ 时，条件香农熵 $H(Y|X)$ 不会大于（无条件的）寄存器 $Y$ 的香农熵 $H(Y)$。下一个命题证明了一个相关事实：一对经典寄存器 $(X,Y)$ 的香农熵不能小于任一寄存器在隔离状态下的香农熵。等价地，对于一对 $(X,Y)$ 的所有可能的概率状态，条件香农熵 $H(X|Y)$ 是非负的。

## 命题 5.11
设 $X$ 和 $Y$ 为经典寄存器。对于这些寄存器的任意概率状态，有

$$H(X) \leq H(X, Y). \quad (5.35)$$

**证明：** 设 $\Sigma$ 和 $\Gamma$ 分别表示 $X$ 和 $Y$ 的经典态集合，设 $p \in \mathcal{P}(\Sigma \times \Gamma)$ 为 $(X, Y)$ 的任意概率态。对数是一个增函数，因此

$$\log(p(a, b)) \le \log\left(\sum_{c \in \Gamma} p(a, c)\right) \quad (5.36)$$

对于每对 $(a, b) \in \Sigma \times \Gamma$，有

$$\begin{aligned} H(X, Y) &= -\sum_{a \in \Sigma} \sum_{b \in \Gamma} p(a, b) \log(p(a, b)) \\ &\ge -\sum_{a \in \Sigma} \left(\sum_{b \in \Gamma} p(a, b)\right) \log\left(\sum_{c \in \Gamma} p(a, c)\right) = H(X), \end{aligned} \quad (5.37)$$

如所需。 $\square$

**注 5.12.** 值得注意的是，命题5.11不适用于量子态的冯・诺伊曼熵（参见定理5.27）。下一个定理是引理5.4的一个直接而简单的应用。关于这个定理的量子类比，已在第5.2.3节中陈述和证明，但其证明并不像这么直接。

## 定理 5.13
设 $\Sigma$ 为一个字母表，$u_0, u_1, v_0, v_1 \in [0, \infty)^{\Sigma}$ 为由 $\Sigma$ 索引的非负实数向量。有

$$D(u_0 + u_1 \| v_0 + v_1) \le D(u_0 \| v_0) + D(u_1 \| v_1). \quad (5.38)$$

**证明：** 根据引理5.4，它成立

$$\begin{aligned} D(u_0 + u_1 \| v_0 + v_1) &= \frac{1}{\ln(2)} \sum_{a \in \Sigma} \theta(u_0(a) + u_1(a), v_0(a) + v_1(a)) \\ &\le \frac{1}{\ln(2)} \sum_{a \in \Sigma} (\theta(u_0(a), v_0(a)) + \theta(u_1(a), v_1(a))) \\ &= D(u_0 \| v_0) + D(u_1 \| v_1), \end{aligned} \quad (5.39)$$

正如所述。 $\square$

对于所有的向量 $u, v \in [0, \infty)^{\Sigma}$ 和标量 $\alpha, \beta \in [0, \infty)$，它成立

$$D(\alpha u \| \beta v) = \alpha D(u \| v) + \frac{1}{\ln(2)} \theta(\alpha, \beta) \sum_{a \in \Sigma} u(a), \quad (5.40)$$

只要在 $\alpha=0$ 的情况下，将 $0 \cdot \infty=0$ 的解释加进去 $D(u \| v)=\infty$，或者在 $\theta(\alpha, \beta)=\infty$ 和 $u=0$ 的情况下。这可以通过直接计算来验证。由于对于所有的 $\alpha \in[0, \infty)$，有 $\theta(\alpha, \alpha)=0$，因此得到了恒等式

$$D(\alpha u \| \alpha v) = \alpha D(u \| v), \quad (5.41)$$

其中再次解释 $0 \cdot \infty=0$。或者，可以通过观察来验证这个恒等式成立

$$\theta(\alpha \beta, \alpha \gamma) = \alpha \theta(\beta, \gamma) \quad (5.42)$$

对于所有非负实数 $\alpha, \beta, \gamma \in[0, \infty)$，通过这个恒等式，可以得到以下推论：

## 推论 5.14 (相对熵的联合凸性)
设 $\Sigma$ 是一个字母表，设 $u_{0}, u_{1}, v_{0}, v_{1} \in[0, \infty)^{\Sigma}$ 是由 $\Sigma$ 索引的非负实数向量，并且设 $\lambda \in[0, 1]$。它成立

$$D(\lambda u_0 + (1-\lambda) u_1 \| \lambda v_0 + (1-\lambda) v_1) \leq \lambda D(u_0 \| v_0) + (1-\lambda) D(u_1 \| v_1). \quad (5.43)$$

通过类似的论证，可以证明在两个向量上同时执行任何随机操作时，一个向量相对于另一个向量的相对熵不会增加。

## 定理 5.15
设 $\Sigma$ 和 $\Gamma$ 为字母表，$u, v \in[0, \infty)^{\Sigma}$ 为向量，且 $A \in L(\mathbb{R}^{\Sigma}, \mathbb{R}^{\Gamma})$ 是一个随机算子。它满足

$$D(Au \| Av) \leq D(u \| v). \quad (5.44)$$

**证明：** 根据引理5.4和恒等式(5.42)，它成立

$$\begin{aligned} D(Au \| Av) &= \frac{1}{\ln(2)} \sum_{a \in \Gamma} \theta\left(\sum_{b \in \Sigma} A(a,b)u(b), \sum_{b \in \Sigma} A(a,b)v(b)\right) \\ &\leq \frac{1}{\ln(2)} \sum_{a \in \Gamma} \sum_{b \in \Sigma} A(a,b) \theta(u(b), v(b)) \\ &= \frac{1}{\ln(2)} \sum_{b \in \Sigma} \theta(u(b), v(b)) \\ &= D(u \| v), \end{aligned} \quad (5.45)$$

如所需。 $\square$

## 关于香农熵和相对熵的定量界限

现在将证明两个界限，一个涉及香农熵，一个涉及相对熵。第一个界限是关于香农熵函数在所有概率向量集合上连续的定量形式。

### 定理 5.16 (奥登纳特)
设 $p_0, p_1 \in \mathcal{P} (\Sigma)$ 为概率向量，其中 $\Sigma$ 是一个字母表，满足 $|\Sigma| \ge 2$。则有

$$ |H(p_0) - H(p_1)| \le \lambda \log(|\Sigma| - 1) + H(\lambda, 1 - \lambda) \quad (5.46) $$

对于 $\lambda = \frac{1}{2} \| p_0 - p_1 \|_1$。

**证明：** 当 $p_0 = p_1$ 时，定理显然成立，因此假设这不是情况。设 $\Sigma_0, \Sigma_1 \subseteq \Sigma$ 为不相交的集合，定义如下：

$$\begin{aligned} \Sigma_0 &= \{ a \in \Sigma : p_0(a) > p_1(a) \} \\ \Sigma_1 &= \{ a \in \Sigma : p_0(a) < p_1(a) \} \end{aligned} \quad (5.47) $$

并且向量 $u_0, u_1 \in [0, 1]^\Sigma$ 定义如下：

$$ u_0(a) = \begin{cases} p_0(a) - p_1(a) & \text{if } a \in \Sigma_0 \\ 0 & \text{否则,} \end{cases} \quad (5.48) $$

$$ u_1(a) = \begin{cases} p_1(a) - p_0(a) & \text{if } a \in \Sigma_1 \\ 0 & \text{否则。} \end{cases} \quad (5.49) $$

对于每个 $a \in \Sigma$，成立：$p_0 - p_1 = u_0 - u_1$ 和 $u_0(a)u_1(a) = 0$ 对于所有 $a \in \Sigma$，并且此外

$$ \sum_{a \in \Sigma} u_0(a) = \lambda = \sum_{a \in \Sigma} u_1(a). \quad (5.50) $$

取 $w \in [0, 1]^\Sigma$ 定义为

$$ w(a) = \min\{ p_0(a), p_1(a) \} \quad (5.51) $$

对于每个 $a \in \Sigma$，有 $p_0 = u_0 + w, p_1 = u_1 + w$，并且

$$ \sum_{a \in \Sigma} w(a) = 1 - \lambda. \quad (5.52) $$

接下来，观察到以下恒等式

$$ (\alpha+\beta) \log (\alpha+\beta)-\alpha \log (\alpha)-\beta \log (\beta) = (\alpha+\beta) \mathrm{H}\left(\frac{\alpha}{\alpha+\beta}, \frac{\beta}{\alpha+\beta}\right) \quad (5.53) $$

对于每个非负实数 $\alpha$ 和 $\beta$ 的选择，假设至少其中一个是正数（如果 $\alpha$ 或 $\beta$ 为0，则将 $0 \log(0)$ 解释为0）。通过这个恒等式，得到以下两个表达式：

$$ \mathrm{H}\left(u_{0}\right)+\mathrm{H}(w)-\mathrm{H}\left(p_{0}\right) = \sum_{a \in \Sigma_{0}} p_{0}(a) \mathrm{H}\left(\frac{u_{0}(a)}{p_{0}(a)}, \frac{w(a)}{p_{0}(a)}\right), \quad (5.54) $$
$$ \mathrm{H}\left(u_{1}\right)+\mathrm{H}(w)-\mathrm{H}\left(p_{1}\right) = \sum_{a \in \Sigma_{1}} p_{1}(a) \mathrm{H}\left(\frac{u_{1}(a)}{p_{1}(a)}, \frac{w(a)}{p_{1}(a)}\right) . \quad (5.55) $$

在这两种情况下，对于集合 $\Sigma_0$ 和 $\Sigma_1$ 的限制反映了排除了0个加数。这两个求和式只包括非负的加数，因此

$$ \mathrm{H}\left(p_{0}\right) \leq \mathrm{H}\left(u_{0}\right)+\mathrm{H}(w) \text{ 和 } \mathrm{H}\left(p_{1}\right) \leq \mathrm{H}\left(u_{1}\right)+\mathrm{H}(w) . \quad (5.56) $$

此外，通过设置

$$ \alpha_{0}=\sum_{a \in \Sigma_{0}} p_{0}(a) \text{ 和 } \alpha_{1}=\sum_{a \in \Sigma_{1}} p_{1}(a), \quad (5.57) $$

可以得到 $\alpha_0, \alpha_1 \in [\lambda, 1]$，并且从香农熵的凹性（命题5.5）得到以下两个不等式：

$$ \mathrm{H}\left(u_{0}\right)+\mathrm{H}(w)-\mathrm{H}\left(p_{0}\right) \leq \alpha_{0} \mathrm{H}\left(\frac{\lambda}{\alpha_{0}}, 1-\frac{\lambda}{\alpha_{0}}\right), \quad (5.58) $$
$$ \mathrm{H}\left(u_{1}\right)+\mathrm{H}(w)-\mathrm{H}\left(p_{1}\right) \leq \alpha_{1} \mathrm{H}\left(\frac{\lambda}{\alpha_{1}}, 1-\frac{\lambda}{\alpha_{1}}\right) . \quad (5.59) $$

鉴于函数

$$ f_{\lambda}(\alpha)=\alpha \mathrm{H}\left(\frac{\lambda}{\alpha}, 1-\frac{\lambda}{\alpha}\right) \quad (5.60) $$

在区间 $[\lambda, 1]$ 上严格增加，因此

$$ \begin{aligned} 0 &\leq \mathrm{H}\left(u_{0}\right)+\mathrm{H}(w)-\mathrm{H}\left(p_{0}\right) \leq \mathrm{H}(\lambda, 1-\lambda), \\ 0 &\leq \mathrm{H}\left(u_{1}\right)+\mathrm{H}(w)-\mathrm{H}\left(p_{1}\right) \leq \mathrm{H}(\lambda, 1-\lambda) . \end{aligned} \quad (5.61) $$

根据三角不等式和 (5.61)，可以得出结论：

$$\begin{aligned} & |H(p_0) - H(p_1)| - |H(u_0) - H(u_1)| \\ & \quad \le |(H(p_0) - H(u_0) - H(w)) - (H(p_1) - H(u_1) - H(w))| \quad (5.62) \\ & \quad \le H(\lambda, 1 - \lambda). \end{aligned}$$

为了完成证明，只需证明：

$$|H(u_0) - H(u_1)| \le \lambda \log(|\Sigma| - 1). \quad (5.63)$$ 

对于任意字母表 $\Gamma$ 和任意向量 $v \in [0, \infty)^\Gamma$, 有 $\sum_{b \in \Gamma} v(b) = \lambda$ (5.64)，它成立：

$$- \lambda \log(\lambda) \le H(v) \le \lambda \log(|\Gamma|) - \lambda \log(\lambda), \quad (5.65)$$ 

正如命题 5.9 所证明的那样。假设 $u_0$ 和 $u_1$ 是 $\Sigma$ 的不相交子集上的支撑点，且它们的元素之和等于相同的值 $\lambda$，那么：

$$|H(u_0) - H(u_1)| \le \lambda \log(|\Gamma|) - \lambda \log(\lambda) + \lambda \log(\lambda) = \lambda \log(|\Gamma|), \quad (5.66)$$ 

对于 $\Gamma$ 是 $\Sigma$ 的真子集。当 $\Gamma$ 比 $\Sigma$ 少一个元素时，上界取得最大值，从而得到所需的不等式 (5.63)，证明完成。 $\square$

第二个界限，涉及相对熵函数，是命题 5.7 的一个定量形式。它下界了相对熵：对于概率向量 $p_0$ 和 $p_1$, $D(p_0 \parallel p_1)$ 通过它们的 1-范数距离 $\|p_0 - p_1\|_1$ 确定一个数量。

## 定理 5.17（Pinsker 不等式）
设 $\Sigma$ 为一个字母表，$p_0$ 和 $p_1 \in \mathcal{P}(\Sigma)$ 为以 $\Sigma$ 为索引的概率向量。它成立：

$$D(p_0 \parallel p_1) \ge \frac{1}{2 \ln(2)} \|p_0 - p_1\|_1^2. \quad (5.67)$$ 

定理 5.17 的证明将使用以下引理，它等价于 $|\Sigma| = 2$ 的特殊情况。

### 引理 5.18
对于所有实数 $\alpha, \beta \in [0, 1]$ 成立：

$$\theta(\alpha, \beta) + \theta(1 - \alpha, 1 - \beta) \geq 2(\alpha - \beta)^2. \quad (5.68)$$

证明：在引理的陈述中，不等式在 $\beta \in \{0, 1\}$ 的情况下是显然的。在 $\alpha \in \{0, 1\}$ 且 $\beta \in (0, 1)$ 的情况下，引理的陈述中的不等式等价于：

$$-\ln(\beta) \geq 2(1 - \beta)^2, \quad (5.69)$$

这可以通过基本微积分来验证。剩下的情况是 $\alpha, \beta \in (0, 1)$。在这个假设下，可以验证：

$$\begin{aligned} \theta(\alpha, \beta) &+ \theta(1 - \alpha, 1 - \beta) \\ &= (\eta(\beta) + \eta(1 - \beta)) - (\eta(\alpha) + \eta(1 - \alpha)) \\ &\quad + (\alpha - \beta)(\eta'(\beta) - \eta'(1 - \beta)) \\ &= f(\beta) - f(\alpha) + (\alpha - \beta)f'(\beta) \end{aligned} \quad (5.70)$$

根据泰勒定理，它成立：

$$f(\alpha) = f(\beta) + (\alpha - \beta)f'(\beta) + \frac{1}{2}(\alpha - \beta)^2 f''(\gamma) \quad (5.71)$$

对于某些选择的 $\gamma$ 作为 $\alpha$ 和 $\beta$ 的凸组合。方程 (5.71) 因此对于某些选择的 $\gamma \in (0, 1)$ 成立。求解 $f$ 的二阶导数得到：

$$f''(\gamma) = -\left(\frac{1}{\gamma} + \frac{1}{1 - \gamma}\right), \quad (5.72)$$

由此可得对于所有 $\gamma \in (0, 1), f''(\gamma) \leq -4$。这意味着不等式 (5.68) 成立，从而完成了证明。 $\square$

### 定理 5.17 的证明
定义不相交的集合 $\Sigma_0, \Sigma_1, \Gamma \subseteq \Sigma$ 为：

$$\begin{aligned} \Sigma_0 &= \{a \in \Sigma : p_0(a) > p_1(a)\}, \quad (5.73) \\ \Sigma_1 &= \{a \in \Sigma : p_0(a) < p_1(a)\}, \quad (5.74) \\ \Gamma &= \{a \in \Sigma : p_0(a) = p_1(a)\}, \quad (5.75) \end{aligned}$$

并定义一个随机算子 $A \in \mathcal{L}(\mathbb{R}^{\Sigma}, \mathbb{R}^{\{0,1\}})$ 为：

$$A = \sum_{a \in \Sigma_0} E_{0,a} + \sum_{a \in \Sigma_1} E_{1,a} + \frac{1}{2} \sum_{a \in \Gamma} (E_{0,a} + E_{1,a}). \quad (5.76)$$

让 $\alpha = (A p_0)(0)$ 和 $\beta = (A p_1)(0)$，并注意到 $(A p_0)(1) = 1 - \alpha$ 和 $(A p_1)(1) = 1 - \beta$，因为 $p_0$ 和 $p_1$ 是概率向量，$A$ 是随机的。有以下关系：

$$\alpha - \beta = \sum_{a \in \Sigma_0} (p_0(a) - p_1(a)) = \sum_{a \in \Sigma_1} (p_1(a) - p_0(a)) = \frac{1}{2} \|p_0 - p_1\|_1. \quad (5.77)$$ 

根据定理 5.15 和引理 5.18，可以得出：

$$\begin{aligned} \text{D}(p_0 \| p_1) \geq \text{D}(A p_0 \| A p_1) &= \frac{1}{\ln(2)} (\theta(\alpha, \beta) + \theta(1 - \alpha, 1 - \beta)) \\ &\geq \frac{2}{\ln(2)} (\alpha - \beta)^2 = \frac{1}{2 \ln(2)} \|p_0 - p_1\|_1^2, \end{aligned} \quad (5.78)$$ 

如所需。 $\square$

## 5.2 量子熵

冯·诺依曼熵和量子相对熵函数在本节中定义，它们将香农熵和相对熵函数从非负向量扩展到正半定算子。

这些函数的基本性质已经建立，包括量子相对熵的联合凸性和冯·诺依曼熵的强次可加性。

### 5.2.1 量子熵函数的定义

冯·诺依曼熵函数是从非负向量到正半定算子的香农熵函数的自然扩展；正如下面的定义所述，冯·诺依曼熵被定义为给定正半定算子的特征值向量的香农熵。

#### 定义 5.19
让 $\mathcal{X}$ 是一个复欧几里得空间，$P \in \text{Pos}(\mathcal{X})$ 是一个正半定算子。$P$ 的冯·诺依曼熵被定义为：

$$\text{H}(P) = \text{H}(\lambda(P)), \quad (5.79)$$ 

其中 $\lambda(P)$ 是 $P$ 的特征值向量。冯·诺依曼熵也可以表示为：

$$H(P) = -\text{Tr}(P \log(P)). \quad (5.80)$$

从形式上讲，这个表达式假设算子 $P \log(P)$ 对于所有正半定算子 $P \in \text{Pos}(\mathcal{X})$ 是定义的，尽管事实上只有对于正定算子 $P$ 才有定义。自然解释是 $P \log(P)$ 是通过扩展标量函数得到的算子：

$$\alpha \to \begin{cases} \alpha \log(\alpha) & \text{if } \alpha > 0 \\ 0 & \text{if } \alpha = 0 \end{cases} \quad (5.81)$$

以通常的方式（参见第 1.1.3 节）对正半定算子进行扩展。类似于通常用于概率向量的香农熵，最常见的是考虑对密度算子输入的冯·诺依曼熵函数。与香农熵类似，方便地讨论寄存器 $\mathcal{X}$ 的冯·诺依曼熵 $H(\mathcal{X})$，这意味着对于表示 $\mathcal{X}$ 状态的 $\rho \in \text{D}(\mathcal{X})$ 的数量 $H(\rho)$。再次强调，符号 $H(\mathcal{X}, \mathcal{Y})$ 表示 $H((\mathcal{X}, \mathcal{Y}))$，其他形式的复合寄存器也是如此。

冯·诺依曼熵的研究受到了对量子相对熵的考虑的帮助，这是普通相对熵从向量扩展到正半定算子的一种扩展。

#### 定义 5.20
让 $\mathcal{X}$ 是一个复欧几里得空间，$P, Q \in \text{Pos}(\mathcal{X})$ 是正半定算子。对于 $P$ 相对于 $Q$ 的量子相对熵，记作 $\text{D}(P \| Q)$，定义如下：

$$\text{D}(P \| Q) = \begin{cases} \text{Tr}(P \log(P)) - \text{Tr}(P \log(Q)) & \text{if } \text{im}(P) \subseteq \text{im}(Q) \\ \infty & \text{否则。} \end{cases} \quad (5.82)$$

这个定义值得简要解释，因为和以前一样，对于正定算子，对数是真正定义的。然而，对于满足 $\text{im}(P) \subseteq \text{im}(Q)$ 的正半定算子 $P$ 和 $Q$，算子 $P \log(Q)$ 有一个自然的解释。这个算子在子空间 $\text{im}(Q)$ 上的作用是良定义的，因为当限制在这个子空间上时，$Q$ 是一个正定算子，而在子空间 $\text{ker}(Q)$ 上的作用被认为是零算子。这个解释等同于将 $0 \log(0)$ 等同于 0，因为条件 $\text{im}(P) \subseteq \text{im}(Q)$ 意味着 $P$ 作用为零映射在 $\text{ker}(Q)$ 上。算子 $P \log (P)$ 对于所有正半定算子 $P$ 都有定义，正如之前讨论的那样。

方便起见，我们记下一个具体表达式的值。设 $n = \text{维度}(\mathcal{X})$, 并假设：

$$P=\sum_{j=1}^{n} \lambda_{j}(P) x_{j} x_{j}^{*} \quad \text{和} \quad Q=\sum_{k=1}^{n} \lambda_{k}(Q) y_{k} y_{k}^{*} \quad (5.83)$$

是 $P$ 和 $Q$ 的谱分解。设 $r = \text{秩}(P)$ 和 $s = \text{秩}(Q)$, 观察到在式 (5.83) 中 $P$ 和 $Q$ 的表达式可以截断为 $r$ 和 $s$ 项。因此有：

$$D(P \| Q)=\sum_{j=1}^{r} \sum_{k=1}^{s}\left|\left\langle x_{j}, y_{k}\right\rangle\right|^{2} \lambda_{j}(P)\left(\log \left(\lambda_{j}(P)\right)-\log \left(\lambda_{k}(Q)\right)\right) . \quad (5.84)$$

省略指标 $j \in\{r+1, \ldots, n\}$ 和 $k \in\{s+1, \ldots, n\}$ 在求和中是与上述建议的 $0 \log (0)=0$ 一致的。特别地，如果 $k$ 满足 $\lambda_{k}(Q)=0$, 则必须成立 $\left|\left\langle x_{j}, y_{k}\right\rangle\right|^{2} \lambda_{j}(P)=0$ (5.85) 对于所有 $j \in\{1, \ldots, n\}$, 根据假设 $\operatorname{im}(P) \subseteq \operatorname{im}(Q)$ 成立。量子相对熵 $D(P \| Q)$ 的另一种表达式，对于具有谱分解 (5.83) 的 $P$ 和 $Q$ 的所有选择都有效，为：

$$D(P \| Q)=\frac{1}{\ln (2)} \sum_{j=1}^{n} \sum_{k=1}^{n} \theta\left(\left|\left\langle x_{j}, y_{k}\right\rangle\right|^{2} \lambda_{j}(P),\left|\left\langle x_{j}, y_{k}\right\rangle\right|^{2} \lambda_{k}(Q)\right) . \quad (5.86)$$

条件冯·诺依曼熵和量子互信息的定义方式与条件香农熵和互信息类似。更准确地说，对于给定感兴趣的两个寄存器 X 和 Y，定义了给定 Y 的条件冯·诺依曼熵为：

$$\mathrm{H}(\mathrm{X} \mid \mathrm{Y})=\mathrm{H}(\mathrm{X}, \mathrm{Y})-\mathrm{H}(\mathrm{Y}), \quad (5.87)$$

并且定义了 X 和 Y 之间的量子互信息为：

$$\mathrm{I}(\mathrm{X}: \mathrm{Y})=\mathrm{H}(\mathrm{X})+\mathrm{H}(\mathrm{Y})-\mathrm{H}(\mathrm{X}, \mathrm{Y}). \quad (5.88)$$

### 5.2.2 量子熵函数的基本性质

本节讨论冯·诺依曼熵和量子相对熵函数的基本性质。具体来说，这些性质可以在不必要使用量子相对熵的联合凸性的情况下建立，该凸性在本节之后的部分中证明，或者其他等价的陈述。

#### 冯·诺依曼熵的连续性
冯·诺依曼熵函数是连续的，这是因为它是连续函数的组合：香农熵函数在其定义域的每一点都是连续的，就像函数 $\lambda : \text{Herm}(\mathcal{X}) \to \mathbb{R}^n$ (5.89) 对于 $n = \dim(\mathcal{X})$ 一样。

#### 关于量子熵的简单等式
下面的三个命题是为了方便起见而陈述的。它们可以通过冯·诺依曼熵和量子相对熵函数的定义直接验证。

**命题 5.21** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，满足 $\dim(\mathcal{X}) \le \dim(\mathcal{Y})$，设 $P, Q \in \text{Pos}(\mathcal{X})$ 为正半定算子，设 $V \in \text{U}(\mathcal{X}, \mathcal{Y})$ 为等距映射。它成立：
$$\text{H}(VPV^*) = \text{H}(P) \quad \text{和} \quad \text{D}(VPV^* \Vert VQV^*) = \text{D}(P \Vert Q). \quad (5.90)$$

**命题 5.22** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$P \in \text{Pos}(\mathcal{X})$ 和 $Q \in \text{Pos}(\mathcal{Y})$ 为正半定算子。则有：
$$\text{H}\left( \begin{pmatrix} P & 0 \\ 0 & Q \end{pmatrix} \right) = \text{H}(P) + \text{H}(Q) \quad (5.91)$$
和
$$\text{H}(P \otimes Q) = \text{Tr}(Q)\text{H}(P) + \text{Tr}(P)\text{H}(Q). \quad (5.92)$$
特别地，有 $\text{H}(\rho \otimes \sigma) = \text{H}(\rho) + \text{H}(\sigma)$ (5.93) 对于所有密度算子 $\rho \in \text{D}(\mathcal{X})$ 和 $\sigma \in \text{D}(\mathcal{Y})$ 的选择成立。

**命题 5.23** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间, $P_0, Q_0 \in \text{Pos}(\mathcal{X})$ 和 $P_1, Q_1 \in \text{Pos}(\mathcal{Y})$ 为正半定算子, 并假设 $P_0$ 和 $P_1$ 非零。则有：
$$\text{D}(P_0 \otimes P_1 \| Q_0 \otimes Q_1) = \text{Tr}(P_1) \, \text{D}(P_0 \| Q_0) + \text{Tr}(P_0) \, \text{D}(P_1 \| Q_1). \quad (5.94)$$

作为第二和第三个命题中张量积恒等式的结果, 可以得到以下两个恒等式对于所有复欧几里得空间 $\mathcal{X}$ 和正半定算子的选择都成立，对于 $P, Q \in \text{Pos}(\mathcal{X})$ 以及标量 $\alpha, \beta \in (0, \infty)$:

$$\begin{aligned} \text{H}(\alpha P) &= \alpha \text{H}(P) - \alpha \log(\alpha) \text{Tr}(P), \quad (5.95) \\ \text{D}(\alpha P \| \beta Q) &= \alpha \text{D}(P \| Q) + \alpha \log(\alpha/\beta) \text{Tr}(P). \quad (5.96) \end{aligned}$$

### 克莱因不等式
在量子情境中, 类似于命题 5.7 的陈述被称为克莱因不等式。这意味着量子相对熵函数对于密度算子输入是非负的。

**命题 5.24 (克莱因不等式)** 设 $\mathcal{X}$ 为一个复欧几里得空间, 设 $P, Q \in \text{Pos}(\mathcal{X})$ 为满足 $\text{Tr}(P) \ge \text{Tr}(Q)$ 的正半定算子。则 $\text{D}(P \| Q) \ge 0$。特别地, 对于每个密度算子 $\rho, \sigma \in \text{D}(\mathcal{X})$, 都有 $\text{D}(\rho \| \sigma) \ge 0$。

证明：设 $n = \dim(\mathcal{X})$, 并设：
$$P = \sum_{j=1}^n \lambda_j(P) x_j x_j^* \quad \text{和} \quad Q = \sum_{k=1}^n \lambda_k(Q) y_k y_k^* \quad (5.97)$$
为 $P$ 和 $Q$ 的谱分解。根据引理 5.4, 有：
$$\begin{aligned} \text{D}(P \| Q) &= \frac{1}{\ln(2)} \sum_{j,k} \theta\left(|\langle x_j, y_k \rangle|^2 \lambda_j(P), |\langle x_j, y_k \rangle|^2 \lambda_k(Q)\right) \\ &\ge \frac{1}{\ln(2)} \theta\left(\sum_{j,k} |\langle x_j, y_k \rangle|^2 \lambda_j(P), \sum_{j,k} |\langle x_j, y_k \rangle|^2 \lambda_k(Q)\right) \quad (5.98) \\ &= \frac{1}{\ln(2)} \theta(\text{Tr}(P), \text{Tr}(Q)), \end{aligned}$$
其中求和是在所有 $j, k \in \{1, \dots, n\}$ 上进行的。如果成立 $\text{Tr}(P) \ge \text{Tr}(Q)$，那么 $\theta(\text{Tr}(P), \text{Tr}(Q)) \ge 0$, 这完成了证明。 $\square$

## 冯·诺伊曼熵的凹性和次可加性

与香农熵类似，冯·诺伊曼熵是凹的和次可加的，正如以下两个定理所证明的。

### 定理 5.25（冯·诺伊曼熵的凹性）
设 $\mathcal{X}$ 是一个复欧几里得空间，设 $P, Q \in \operatorname{Pos}(\mathcal{X})$ 是正半定算子，且设 $\lambda \in [0, 1]$。它成立：

$$H(\lambda P + (1-\lambda) Q) \geq \lambda H(P) + (1-\lambda) H(Q). \quad (5.99)$$

**证明。** 一个直接的计算揭示出：

$$D\left(\begin{pmatrix} P & 0 \\ 0 & Q \end{pmatrix} \bigg\| \begin{pmatrix} \frac{P+Q}{2} & 0 \\ 0 & \frac{P+Q}{2} \end{pmatrix}\right) = 2 H\left(\frac{P+Q}{2}\right) - H(P) - H(Q). \quad (5.100)$$

由于这些算子

$$\begin{pmatrix} P & 0 \\ 0 & Q \end{pmatrix} \text{ 和 } \begin{pmatrix} \frac{P+Q}{2} & 0 \\ 0 & \frac{P+Q}{2} \end{pmatrix} \quad (5.101)$$

具有相同的迹，根据克莱因不等式（命题 5.24），式 (5.100) 表示的量是非负的。因此，它成立：

$$H\left(\frac{P+Q}{2}\right) \geq \frac{1}{2} H(P) + \frac{1}{2} H(Q) \quad (5.102)$$

这意味着冯·诺伊曼熵在域 $\operatorname{Pos}(\mathcal{X})$ 上是中点凹的。由于冯·诺伊曼熵函数在 $\operatorname{Pos}(\mathcal{X})$ 的所有点上连续，因此它实际上是该域上的一个凹函数，这完成了证明。 $\square$

### 定理 5.26（冯·诺伊曼熵的次可加性）
设 $X$ 和 $Y$ 为寄存器。对于寄存器 $(X, Y)$ 的每个状态，它成立：

$$H(X, Y) \leq H(X) + H(Y). \quad (5.103)$$

**证明。** 命题中的不等式可以等价地写成：

$$H(\rho) \leq H(\rho[X]) + H(\rho[Y]) \quad (5.104)$$

对于 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y})$ 表示一对 $(X, Y)$ 的任意状态。使用公式

$$\log(P \otimes Q) = \log(P) \otimes \mathbb{1} + \mathbb{1} \otimes \log(Q), \quad (5.105)$$

结合事实 $\operatorname{im}(\rho) \subseteq \operatorname{im}(\rho[X] \otimes \rho[Y])$，可以观察到：

$$D(\rho \| \rho[X] \otimes \rho[Y]) = -H(\rho) + H(\rho[X]) + H(\rho[Y]). \quad (5.106)$$

根据克莱因不等式（命题 5.24），(5.106) 是非负的，因此不等式 (5.104) 成立。 $\square$

## 冯·诺伊曼熵和纯化

设 $X$ 和 $Y$ 为寄存器，并假设复合寄存器 $(X, Y)$ 处于纯态 $uu^*$，其中 $u \in \mathcal{X} \otimes \mathcal{Y}$ 为单位向量。通过 Schmidt 分解，可以写成：

$$u = \sum_{a \in \Sigma} \sqrt{p(a)} x_a \otimes y_a \quad (5.107)$$

对于某个字母表 $\Sigma$ 的选择，概率向量 $p \in \mathcal{P}(\Sigma)$ 和正交集合

$$\{x_a : a \in \Sigma\} \subset \mathcal{X} \quad \text{and} \quad \{y_a : a \in \Sigma\} \subset \mathcal{Y}. \quad (5.108)$$

它成立：

$$(uu^*)[X] = \sum_{a \in \Sigma} p(a) x_a x_a^* \quad \text{and} \quad (uu^*)[Y] = \sum_{a \in \Sigma} p(a) y_a y_a^*, \quad (5.109)$$

因此

$$H(X) = H(p) = H(Y). \quad (5.110)$$

这个简单的观察结合了纯态的概念，为推理关于冯·诺伊曼熵的寄存器集合提供了一个有用的工具。以下定理的证明提供了一个例子。

### 定理 5.27
设 $X$ 和 $Y$ 是寄存器。对于寄存器 $(X, Y)$ 的每个状态，有：

$$H(X) \le H(Y) + H(X, Y). \quad (5.111)$$

**证明。** 设 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y})$ 是一对 $(X, Y)$ 的状态，并引入一个新的寄存器 $Z$，其关联的复欧几里得空间 $\mathcal{Z}$ 的维度至少为 $\operatorname{r}(\rho)$。根据定理 2.9，必然存在一个单位向量 $u \in \mathcal{X} \otimes \mathcal{Y} \otimes \mathcal{Z}$，使得：

$$\rho = \operatorname{Tr}_{\mathcal{Z}}(uu^*). \quad (5.112)$$

现在，考虑复合寄存器 $(X, Y, Z)$ 处于纯态 $uu^*$ 的情况，这与 $(X, Y)$ 的状态为 $\rho$ 是一致的，根据要求 (5.112)。通过上面提出的论证，可以得出：

$$H(X) = H(Y, Z) \text{ 且 } H(X, Y) = H(Z). \quad (5.113)$$

根据冯·诺伊曼熵的次可加性（定理 5.26），可以得到：

$$H(Y, Z) \leq H(Y) + H(Z), \quad (5.114)$$

因此

$$H(X) \leq H(Y) + H(X, Y). \quad (5.115)$$

所以，对于所有选择的状态 $\rho$，所需的不等式已经得到证明。 $\square$

## Fannes-Audenaert 不等式

下一个定理建立了两个密度算子的冯·诺伊曼熵函数值之间的上界差异。它可以被看作是冯·诺伊曼熵在密度算子输入上的连续性的定量形式。它本质上是定理 5.16 的量子推广，其证明基于该定理。

### 定理 5.28（Fannes-Audenaert 不等式）
设 $\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})$ 为密度算子，其中 $\mathcal{X}$ 是一个维度为 $n \geq 2$ 的复欧几里德空间，且

$$\delta = \frac{1}{2} \| \rho_0 - \rho_1 \|_1. \quad (5.116)$$

有以下关系：

$$|H(\rho_0) - H(\rho_1)| \leq \delta \log(n-1) + H(\delta, 1-\delta). \quad (5.117)$$

下面的引理将两个厄米算子之间的迹距离与其特征值向量的 1-范数距离联系起来，用于将定理 5.28 简化为定理 5.16。

### 引理 5.29
设 $X, Y \in \mathrm{Herm}(\mathcal{X})$ 为厄米算子，其中 $\mathcal{X}$ 是一个维度为 $n$ 的复欧几里德空间。它成立：

$$\sum_{k=1}^n |\lambda_k(X) - \lambda_k(Y)| \leq \| X - Y \|_1 \leq \sum_{k=1}^n |\lambda_k(X) - \lambda_{n-k+1}(Y)|. \quad (5.118)$$

**证明。** 为了证明第一个不等式，设 $P, Q \in \operatorname{Pos}(\mathcal{X})$ 是提供 Jordan-Hahn 分解 $X - Y = P - Q$ 的算子，令 $Z = P + Y$（等价于 $Z = Q + X$）。由于 $Z \ge X$，根据 Courant-Fischer 定理（定理 1.2），对于所有 $k \in \{1, \dots, n\}$，有 $\lambda_k(Z) \ge \lambda_k(X)$。因此，

$$\begin{aligned} \lambda_k(X) - \lambda_k(Y) &\le (\lambda_k(X) - \lambda_k(Y)) + 2 (\lambda_k(Z) - \lambda_k(X)) \\ &= 2\lambda_k(Z) - (\lambda_k(X) + \lambda_k(Y)). \end{aligned} \quad (5.119)$$

通过类似的推理，可以得出

$$\lambda_k(Y) - \lambda_k(X) \le 2\lambda_k(Z) - (\lambda_k(X) + \lambda_k(Y)), \quad (5.120)$$

因此

$$|\lambda_k(X) - \lambda_k(Y)| \le 2\lambda_k(Z) - (\lambda_k(X) + \lambda_k(Y)). \quad (5.121)$$

因此，有

$$\begin{aligned} \sum_{k=1}^n |\lambda_k(X) - \lambda_k(Y)| &\le \sum_{k=1}^n \left( 2\lambda_k(Z) - (\lambda_k(X) + \lambda_k(Y)) \right) \\ &= 2 \operatorname{Tr}(Z) - \operatorname{Tr}(X) - \operatorname{Tr}(Y) = \operatorname{Tr}(P) + \operatorname{Tr}(Q) = \|X - Y\|_1. \end{aligned} \quad (5.122)$$

为了证明第二个不等式，观察到

$$\|X - Y\|_1 = \langle 2\Pi - \mathbb{1}, X - Y \rangle \quad (5.123)$$

对于某个选择的投影算子 $\Pi$。令 $r = \operatorname{rank}(\Pi)$，并注意以下两个不等式：

$$\begin{aligned} \langle \Pi, X \rangle &\le \lambda_1(X) + \dots + \lambda_r(X), \\ \langle \Pi, Y \rangle &\ge \lambda_{n-r+1}(Y) + \dots + \lambda_n(Y). \end{aligned} \quad (5.124)$$

由此可得

$$\begin{aligned} \|X - Y\|_1 &\le 2 \left( \lambda_1(X) + \dots + \lambda_r(X) \right) - 2 \left( \lambda_{n-r+1}(Y) + \dots + \lambda_n(Y) \right) \\ &\quad - \operatorname{Tr}(X) + \operatorname{Tr}(Y) \\ &= \sum_{k=1}^r (\lambda_k(X) - \lambda_{n-k+1}(Y)) + \sum_{k=r+1}^n (\lambda_{n-k+1}(Y) - \lambda_k(X)) \\ &\le \sum_{k=1}^n |\lambda_k(X) - \lambda_{n-k+1}(Y)|, \end{aligned} \quad (5.125)$$

如所需。 $\square$

**定理 5.28 的证明。** 定义 $\delta_0, \delta_1 \in [0, 1]$ 为：

$$\delta_0 = \sum_{k=1}^n |\lambda_k(\rho_0) - \lambda_k(\rho_1)| \text{ 和 } \delta_1 = \sum_{k=1}^n |\lambda_k(\rho_0) - \lambda_{n-k+1}(\rho_1)|. \quad (5.126)$$

根据引理 5.29，有 $\delta_0 \leq 2\delta \leq \delta_1$，因此 $\delta = \alpha (\delta_0/2) + (1 - \alpha) (\delta_1/2)$ 对于某个选择的 $\alpha \in [0, 1]$。根据定理 5.16，有：

$$\begin{aligned} |H(\rho_0) - H(\rho_1)| &= |H(\lambda_1(\rho_0), \dots, \lambda_n(\rho_0)) - H(\lambda_1(\rho_1), \dots, \lambda_n(\rho_1))| \\ &\leq \delta_1 \log(n-1) + H(\delta_1, 1-\delta_1) \end{aligned} \quad (5.127)$$

和

$$\begin{aligned} |H(\rho_0) - H(\rho_1)| &= |H(\lambda_1(\rho_0), \dots, \lambda_n(\rho_0)) - H(\lambda_n(\rho_1), \dots, \lambda_1(\rho_1))| \\ &\leq \delta_0 \log(n-1) + H(\delta_0, 1-\delta_0). \end{aligned} \quad (5.128)$$

因此，根据香农熵函数的凹性（命题 5.5），可得：

$$\begin{aligned} |H(\rho_0) - H(\rho_1)| &\leq (\alpha \delta_0 + (1 - \alpha) \delta_1) \log(n-1) \\ & \quad + \alpha H(\delta_0, 1 - \delta_0) + (1 - \alpha) H(\delta_1, 1 - \delta_1) \\ &\leq \delta \log(n-1) + H(\delta, 1 - \delta), \end{aligned} \quad (5.129)$$

如所需。 $\square$

对于所有的 $\delta \in [0, 1]$ 和 $n \geq 2$，Fannes-Audenaert 不等式都是饱和的。例如，对于任意选择的 $n \geq 2$ 和 $\Sigma = \{1, \dots, n\}$，可以考虑密度算子：

$$\rho_0 = E_{1,1} \text{ 和 } \rho_1 = (1-\delta)E_{1,1} + \frac{\delta}{n-1} \sum_{k=2}^n E_{k,k}. \quad (5.130)$$

有以下关系：

$$\delta = \frac{1}{2} \|\rho_0 - \rho_1\|_1 \quad (5.131)$$

和

$$|H(\rho_0) - H(\rho_1)| = H(\rho_1) = H(\delta, 1-\delta) + \delta \log(n-1), \quad (5.132)$$

这使得 Fannes-Audenaert 不等式达到饱和。

## 量子相对熵作为差商的极限

正如以下命题所述，量子相对熵可以表示为其参数的一个简单表达式的极限。这个事实在 5.2.3 节中将会有用，用于证明量子相对熵是联合凸的任务。

### 命题 5.30
设 $\mathcal{X}$ 为一个复欧几里得空间，$P, Q \in \operatorname{Pos}(\mathcal{X})$ 为正半定算子。则有：

$$D(P \| Q) = \frac{1}{\ln(2)} \lim_{\epsilon \downarrow 0} \frac{\operatorname{Tr}(P) - \langle P^{1-\epsilon}, Q^\epsilon \rangle}{\epsilon}. \quad (5.133)$$

**证明。** 在 $\operatorname{im}(P) \not\subseteq \operatorname{im}(Q)$ 的情况下，命题是显然的，因为在这种情况下，极限

$$\lim_{\epsilon \downarrow 0} \left(\operatorname{Tr}(P) - \langle P^{1-\epsilon}, Q^\epsilon \rangle\right) = \langle P, \mathbb{1} - \Pi_{\operatorname{im}(Q)} \rangle \quad (5.134)$$

是一个正实数。这意味着在 (5.133) 中的极限为正无穷大，这与量子相对熵的一致性相符。在 $P=0$ 的情况下，命题也是显然成立的。因此，仍需考虑 $P$ 是一个非零算子且 $\operatorname{im}(P) \subseteq \operatorname{im}(Q)$ 的情况，这将作为证明的剩余部分的假设。

根据谱定理（如推论 1.4 所述），可以写成：

$$P = \sum_{j=1}^r \lambda_j(P) x_j x_j^* \text{ 和 } Q = \sum_{k=1}^s \lambda_k(Q) y_k y_k^* \quad (5.135)$$

对于正交向量集合 $\{x_1, \dots, x_r\}$ 和 $\{y_1, \dots, y_s\}$，定义一个函数 $f: \mathbb{R} \to \mathbb{R}$ 为：

$$f(\alpha) = \sum_{j=1}^r \sum_{k=1}^s |\langle x_j, y_k \rangle|^2 \lambda_j(P)^{1-\alpha} \lambda_k(Q)^\alpha \quad (5.136)$$

对于所有 $\alpha \in \mathbb{R}$。这个函数在每个点 $\alpha \in \mathbb{R}$ 处可导，其导数为：

$$f'(\alpha) = - \sum_{j=1}^r \sum_{k=1}^s |\langle x_j, y_k \rangle|^2 \lambda_j(P)^{1-\alpha} \lambda_k(Q)^\alpha \ln \left( \frac{\lambda_j(P)}{\lambda_k(Q)} \right). \quad (5.137)$$

现在，它成立
$$f(\alpha)=\left\langle P^{1-\alpha}, Q^\alpha\right\rangle \qquad (5.138)$$

对于每个 $\alpha \in(0,1)$，当
$$f(0)=\left\langle P, \Pi_{\mathrm{im}(Q)}\right\rangle=\operatorname{Tr}(P). \qquad (5.139)$$

计算 $f$ 在 0 处的导数得到
$$f^{\prime}(0)=-\ln (2) \mathrm{D}(P \| Q), \qquad (5.140)$$

而导数的定义，作为差商的极限，得到
$$f^{\prime}(0)=\lim_{\varepsilon \downarrow 0} \frac{f(\varepsilon)-f(0)}{\varepsilon}=\lim_{\varepsilon \downarrow 0} \frac{\left\langle P^{1-\varepsilon}, Q^\varepsilon\right\rangle-\operatorname{Tr}(P)}{\varepsilon}. \qquad (5.141)$$

通过结合方程 (5.141)和 (5.140)，得出命题。 $\square$

### 5.2.3 量子相对熵的联合凸性

本节包含了关于量子相对熵的一个基本事实的证明，即它是一个联合凸函数。通过利用这个关键事实，可以证明冯·诺依曼熵和量子相对熵函数的几个其他重要性质成立。

### 量子相对熵的共凸性证明

已知有多种关于量子相对熵的共凸性的证明。下面将介绍一个与任意 $2 \times 2$ 正半定块算子的对角线和非对角线块之间关系的技术引理的证明，假设块是厄米的且对角线块是可交换的。

### 引理 5.31
设 $\mathcal{X}$ 为复欧几里得空间，设 $P, Q \in \operatorname{Pos}(\mathcal{X})$ 为正半定算子，满足 $[P, Q]=0$，设 $H \in \operatorname{Herm}(\mathcal{X})$ 为厄米算子，满足
$$\begin{pmatrix} P & H \\ H & Q \end{pmatrix} \in \operatorname{Pos}(\mathcal{X} \oplus \mathcal{X}). \qquad (5.142)$$
它成立 $H \le \sqrt{P} \sqrt{Q}$。

**证明。** 首先证明引理对于 $P$ 和 $Q$ 为正定算子的情况。根据引理 3.18，可以得出
$$\left\|P^{-\frac{1}{2}} H Q^{-\frac{1}{2}}\right\| \leq 1, \qquad (5.143)$$
这意味着算子 $P^{-\frac{1}{2}} H Q^{-\frac{1}{2}}$ 的每个特征值的绝对值都不超过 1。由于 $P$ 和 $Q$ 是可交换的，所以 $P^{-\frac{1}{4}} Q^{-\frac{1}{4}} H Q^{-\frac{1}{4}} P^{-\frac{1}{4}}$ 的特征值与 $P^{-\frac{1}{2}} H Q^{-\frac{1}{2}}$ 的特征值相同，因此
$$\lambda_1\left(P^{-\frac{1}{4}} Q^{-\frac{1}{4}} H Q^{-\frac{1}{4}} P^{-\frac{1}{4}}\right) \leq 1 . \qquad (5.144)$$
不等式 (5.144) 等价于
$$P^{-\frac{1}{4}} Q^{-\frac{1}{4}} H Q^{-\frac{1}{4}} P^{-\frac{1}{4}} \leq \mathbb{1}, \qquad (5.145)$$
再次由于 $P$ 和 $Q$ 的可交换性，可以得出 $H \leq \sqrt{P} \sqrt{Q}$ 。

在一般情况下，$P$ 和 $Q$ 不一定是正定的，上述论证可以应用于 $P+\varepsilon \mathbb{1}$ 和 $Q+\varepsilon \mathbb{1}$ 代替 $P$ 和 $Q$，分别得到
$$H \leq \sqrt{P+\varepsilon \mathbb{1}} \sqrt{Q+\varepsilon \mathbb{1}} \qquad (5.146)$$
对于所有 $\varepsilon > 0$，函数 $\varepsilon \to \sqrt{P+\varepsilon \mathbb{1}} \sqrt{Q+\varepsilon \mathbb{1}} - H$ 在定义域 $[0, \infty)$ 上连续，因此该函数在闭集 $\operatorname{Pos}(\mathcal{X})$ 的原像也是闭集。由于每个 $\varepsilon > 0$ 都包含在该原像中，因此 0 也包含在原像中：$\sqrt{P} \sqrt{Q}-H$ 是正半定的，这证明了引理。 $\square$

迈向量子相对熵的联合凸性的下一步是证明以下定理。这是一个被称为 Lieb 凹性定理的事实的一个表述。

### 定理 5.32 (Lieb 凹性定理)
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$A_0, A_1 \in \operatorname{Pos}(\mathcal{X})$ 且 $B_0, B_1 \in \operatorname{Pos}(\mathcal{Y})$ 为正半定算子。对于任意实数 $\alpha \in [0, 1]$ 都成立
$$(A_0 + A_1)^{\alpha} \otimes (B_0 + B_1)^{1-\alpha} \geq A_0^{\alpha} \otimes B_0^{1-\alpha} + A_1^{\alpha} \otimes B_1^{1-\alpha}. \qquad (5.147)$$

### 注释 5.33
在这个定理以及它的证明的背景下，应该解释 $P^0 = \Pi_{\operatorname{im}(P)}$ 对于每个正半定算子 $P$ 的含义。

**定理 5.32 的证明。** 对于每个实数 $\alpha \in [0, 1]$，定义如下运算符：
$$\begin{aligned} X(\alpha) &= A_0^\alpha \otimes B_0^{1-\alpha}, \\ Y(\alpha) &= A_1^\alpha \otimes B_1^{1-\alpha}, \\ Z(\alpha) &= (A_0 + A_1)^\alpha \otimes (B_0 + B_1)^{1-\alpha}. \end{aligned} \qquad (5.148)$$

这三个独立集合中的运算符是可交换的，即
$[X(\alpha), X(\beta)] = 0, [Y(\alpha), Y(\beta)] = 0, \text{ 以及 } [Z(\alpha), Z(\beta)] = 0 \qquad (5.149)$
对于任意选择的 $\alpha, \beta \in [0, 1]$，且还有
$$\begin{aligned} \sqrt{X(\alpha)} \sqrt{X(\beta)} &= X\left(\frac{\alpha+\beta}{2}\right), \qquad (5.150) \\ \sqrt{Y(\alpha)} \sqrt{Y(\beta)} &= Y\left(\frac{\alpha+\beta}{2}\right), \qquad (5.151) \\ \sqrt{Z(\alpha)} \sqrt{Z(\beta)} &= Z\left(\frac{\alpha+\beta}{2}\right). \qquad (5.152) \end{aligned}$$

关于这些运算符，定理的陈述等价于以下断言
$Z(\alpha) \ge X(\alpha) + Y(\alpha) \qquad (5.153)$
对于每个 $\alpha \in [0, 1]$。函数
$\alpha \to Z(\alpha) - (X(\alpha) + Y(\alpha)) \qquad (5.154)$
在区间 $[0, 1]$ 上定义且连续，因此该函数在闭集合 $\operatorname{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 的原像是闭集合。因此，只需证明所有 $\alpha \in [0, 1]$ 使得 (5.153) 成立的集合在 $[0, 1]$ 中是稠密的。

现在，假设已经证明了
$Z(\alpha) \ge X(\alpha) + Y(\alpha) \text{ 和 } Z(\beta) \ge X(\beta) + Y(\beta) \qquad (5.155)$
对于某些特定的实数选择 $\alpha, \beta \in [0, 1]$。它成立
$$\left( \begin{matrix} \sqrt{X(\alpha)} \\ \sqrt{X(\beta)} \end{matrix} \right) \left( \begin{matrix} \sqrt{X(\alpha)} & \sqrt{X(\beta)} \end{matrix} \right) = \left( \begin{matrix} X(\alpha) & X\left(\frac{\alpha+\beta}{2}\right) \\ X\left(\frac{\alpha+\beta}{2}\right) & X(\beta) \end{matrix} \right) \qquad (5.156)$$
是正半定的，同样
$$\left(\begin{array}{c} \sqrt{Y(\alpha)} \\ \sqrt{Y(\beta)} \end{array}\right)\left(\begin{array}{cc} \sqrt{Y(\alpha)} & \sqrt{Y(\beta)} \end{array}\right)=\left(\begin{array}{cc} Y(\alpha) & Y\left(\frac{\alpha+\beta}{2}\right) \\ Y\left(\frac{\alpha+\beta}{2}\right) & Y(\beta) \end{array}\right) \qquad (5.157)$$
是正半定的。这两个矩阵的和因此是正半定的，并且根据不等式 (5.155)，可以得出
$$\left(\begin{array}{cc} Z(\alpha) & X\left(\frac{\alpha+\beta}{2}\right)+Y\left(\frac{\alpha+\beta}{2}\right) \\ X\left(\frac{\alpha+\beta}{2}\right)+Y\left(\frac{\alpha+\beta}{2}\right) & Z(\beta) \end{array}\right) \qquad (5.158)$$
是正半定的。根据引理 5.31，可以得出
$$X\left(\frac{\alpha+\beta}{2}\right)+Y\left(\frac{\alpha+\beta}{2}\right) \leq \sqrt{Z(\alpha)} \sqrt{Z(\beta)}=Z\left(\frac{\alpha+\beta}{2}\right) . \qquad (5.159)$$

显然有 $Z(0) \geq X(0)+Y(0)$ 和 $Z(1) \geq X(1)+Y(1)$。对于任意选择的 $\alpha, \beta \in[0,1]$, 不等式 (5.155) 一起暗示着
$$Z\left(\frac{\alpha+\beta}{2}\right) \geq X\left(\frac{\alpha+\beta}{2}\right)+Y\left(\frac{\alpha+\beta}{2}\right) . \qquad (5.160)$$
因此，不等式 (5.153) 必须对于每个 $\alpha \in[0,1]$ 成立，取形式 $\alpha=k / 2^{n}$，其中 $k$ 和 $n$ 是非负整数，且 $k \leq 2^{n}$。所有这样的 $\alpha$ 构成 $[0,1]$ 中的稠密集，因此定理得证。 $\square$

### 推论 5.34
设 $P_{0}, P_{1}, Q_{0}, Q_{1} \in \operatorname{Pos}(\mathcal{X})$ 是正半定算子，其中 $\mathcal{X}$ 是任意复欧几里得空间。则有
$$\left\langle\left(P_{0}+P_{1}\right)^{\alpha},\left(Q_{0}+Q_{1}\right)^{1-\alpha}\right\rangle \geq\left\langle P_{0}^{\alpha}, Q_{0}^{1-\alpha}\right\rangle+\left\langle P_{1}^{\alpha}, Q_{1}^{1-\alpha}\right\rangle \qquad (5.161)$$
对于每个 $\alpha \in[0,1]$ 成立。

**证明。** 通过将 $A_{0}=P_{0}, A_{1}=P_{1}, B_{0}=Q_{0}^{\top}$, 和 $B_{1}=Q_{1}^{\top}$ 代入定理 5.32，可以得到
$$\left(P_{0}+P_{1}\right)^{\alpha} \otimes\left(Q_{0}^{\top}+Q_{1}^{\top}\right)^{1-\alpha} \geq P_{0}^{\alpha} \otimes\left(Q_{0}^{\top}\right)^{1-\alpha}+P_{1}^{\alpha} \otimes\left(Q_{1}^{\top}\right)^{1-\alpha}, \qquad (5.162)$$
因此
$$\begin{aligned} & \operatorname{vec}(\mathbb{1}_{\mathcal{X}})^{*}\left(\left(P_{0}+P_{1}\right)^{\alpha} \otimes\left(Q_{0}^{\top}+Q_{1}^{\top}\right)^{1-\alpha}\right) \operatorname{vec}(\mathbb{1}_{\mathcal{X}}) \\ & \geq \operatorname{vec}(\mathbb{1}_{\mathcal{X}})^{*}\left(P_{0}^{\alpha} \otimes\left(Q_{0}^{\top}\right)^{1-\alpha}+P_{1}^{\alpha} \otimes\left(Q_{1}^{\top}\right)^{1-\alpha}\right) \operatorname{vec}(\mathbb{1}_{\mathcal{X}}) . \end{aligned} \qquad (5.163)$$
简化这个不等式的两边得到 (5.161)，如所需。 $\square$

量子相对熵的联合凸性现在可以通过推论 5.34 和命题 5.30 的组合得到。

### 定理 5.35
设 $P_0, P_1, Q_0, Q_1 \in \operatorname{Pos}(\mathcal{X})$ 为正半定算子，其中 $\mathcal{X}$ 为任意复欧几里得空间。则有
$$D(P_0 + P_1 \| Q_0 + Q_1) \le D(P_0 \| Q_0) + D(P_1 \| Q_1). \qquad (5.164)$$

**证明。** 根据命题 5.30 和推论 5.34，有
$$\begin{aligned} & D(P_0 + P_1 \| Q_0 + Q_1) \\ & = \frac{1}{\ln(2)} \lim_{\varepsilon \downarrow 0} \frac{\operatorname{Tr}(P_0 + P_1) - \langle (P_0 + P_1)^{1-\varepsilon}, (Q_0 + Q_1)^\varepsilon \rangle}{\varepsilon} \\ & \le \frac{1}{\ln(2)} \lim_{\varepsilon \downarrow 0} \frac{\operatorname{Tr}(P_0 + P_1) - \langle P_0^{1-\varepsilon}, Q_0^\varepsilon \rangle - \langle P_1^{1-\varepsilon}, Q_1^\varepsilon \rangle}{\varepsilon} \\ & = \frac{1}{\ln(2)} \lim_{\varepsilon \downarrow 0} \frac{\operatorname{Tr}(P_0) - \langle P_0^{1-\varepsilon}, Q_0^\varepsilon \rangle}{\varepsilon} + \frac{1}{\ln(2)} \lim_{\varepsilon \downarrow 0} \frac{\operatorname{Tr}(P_1) - \langle P_1^{1-\varepsilon}, Q_1^\varepsilon \rangle}{\varepsilon} \\ & = D(P_0 \| Q_0) + D(P_1 \| Q_1), \end{aligned} \qquad (5.165)$$
这证明了定理。 $\square$

### 推论 5.36 (量子相对熵的联合凸性)
设 $\mathcal{X}$ 为一个复欧几里得空间，设 $P_0, P_1, Q_0, Q_1 \in \operatorname{Pos}(\mathcal{X})$ 为正半定算子，设 $\lambda \in [0, 1]$。则有
$$\begin{aligned} & D(\lambda P_0 + (1 - \lambda) P_1 \| \lambda Q_0 + (1 - \lambda) Q_1) \\ & \quad \le \lambda D(P_0 \| Q_0) + (1 - \lambda) D(P_1 \| Q_1). \end{aligned} \qquad (5.166)$$

**证明。** 将定理 5.35 与恒等式 (5.96) 结合起来得到
$$\begin{aligned} & D(\lambda P_0 + (1 - \lambda) P_1 \| \lambda Q_0 + (1 - \lambda) Q_1) \\ & \quad \le D(\lambda P_0 \| \lambda Q_0) + D((1 - \lambda) P_1 \| (1 - \lambda) Q_1) \\ & \quad = \lambda D(P_0 \| Q_0) + (1 - \lambda) D(P_1 \| Q_1), \end{aligned} \qquad (5.167)$$
如所需。 $\square$

### 量子相对熵的单调性

正如上面所建议的，量子相对熵函数的联合凸性具有一些有趣的含义。其中一个含义是量子相对熵函数在任何信道作用下都是单调递减的。下一个命题证明了这一点对于混合-酉信道是成立的，而随后的定理证明了对于所有信道也是成立的。

**命题 5.37**。设 $\mathcal{X}$ 为复欧几里得空间，设 $\Phi \in \mathrm{C}(\mathcal{X})$ 为混合-酉信道，设 $P, Q \in \mathrm{Pos}(\mathcal{X})$ 为正半定算子。则有
$$D(\Phi(P) \| \Phi(Q)) \leq D(P \| Q). \eqno(5.168)$$

证明。由于 $\Phi$ 是混合-酉信道，必然存在一个字母表 $\Sigma$，一个单位算子集合 $\{U_a : a \in \Sigma\} \subset \mathrm{U}(\mathcal{X})$，以及一个概率向量 $p \in \mathcal{P}(\Sigma)$，使得
$$\Phi(X) = \sum_{a \in \Sigma} p(a) U_a X U_a^* \eqno(5.169)$$
应用推论 5.36 以及命题 5.21，我们有
$$\begin{aligned} D(\Phi(P) \| \Phi(Q)) &= D\left(\sum_{a \in \Sigma} p(a) U_a P U_a^* \middle\| \sum_{a \in \Sigma} p(a) U_a Q U_a^*\right) \\ &\leq \sum_{a \in \Sigma} p(a) D\left(U_a P U_a^* \| U_a Q U_a^*\right) \\ &= \sum_{a \in \Sigma} p(a) D(P \| Q) \\ &= D(P \| Q), \end{aligned} \eqno(5.170)$$
如所需。 $\square$

**定理 5.38（量子相对熵的单调性）**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道，设 $P, Q \in \mathrm{Pos}(\mathcal{X})$ 为正半定算子。它成立
$$D(\Phi(P) \| \Phi(Q)) \leq D(P \| Q). \eqno(5.171)$$

证明。根据推论 2.27，必然存在一个复欧几里得空间 $\mathcal{Z}$ 和一个线性等距映射 $A \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 使得
$$\Phi(X) = \mathrm{Tr}_{\mathcal{Z}}(AXA^*) \eqno(5.172)$$
让 $\Omega \in \mathrm{C}(\mathcal{Z})$ 表示完全去极化通道，定义如下
$$\Omega(Z) = \mathrm{Tr}(Z)\omega \eqno(5.173)$$
对于所有 $Z \in \mathrm{L}(\mathcal{Z})$，其中
$$\omega = \frac{\mathbb{1}_{\mathcal{Z}}}{\mathrm{dim}(\mathcal{Z})} \eqno(5.174)$$
表示相对于空间 $\mathcal{Z}$ 的完全混合态。正如在 4.1.1 节中所证明的那样，通道 $\Omega$ 是一个混合么正通道，由此可知 $\mathbb{1}_{\mathrm{L}(\mathcal{Y})} \otimes \Omega$ 也是一个混合么正通道。根据命题 5.37 和命题 5.21，因此有
$$\mathrm{D}\left( (\mathbb{1}_{\mathrm{L}(\mathcal{Y})} \otimes \Omega)(APA^*) \parallel (\mathbb{1}_{\mathrm{L}(\mathcal{Y})} \otimes \Omega)(AQA^*) \right) \le \mathrm{D}(APA^* \parallel AQA^*) = \mathrm{D}(P \parallel Q). \eqno(5.175)$$
由于
$$(\mathbb{1}_{\mathrm{L}(\mathcal{Y})} \otimes \Omega)(AXA^*) = \mathrm{Tr}_{\mathcal{Z}}(AXA^*) \otimes \omega = \Phi(X) \otimes \omega \eqno(5.176)$$
对于所有 $X \in \mathrm{L}(\mathcal{X})$，根据命题 5.23 可得
$$\mathrm{D}(\Phi(P) \parallel \Phi(Q)) = \mathrm{D}\left(\Phi(P) \otimes \omega \parallel \Phi(Q) \otimes \omega \right) \le \mathrm{D}(P \parallel Q), \eqno(5.177)$$
证明完成。 $\square$

## 冯·诺伊曼熵的强次可加性

量子相对熵的联合凸性的另一个推论是，冯·诺伊曼熵具有强次可加性的性质。

**定理 5.39（冯·诺伊曼熵的强次可加性）**。设 X, Y 和 Z 为寄存器。对于寄存器 (X, Y, Z) 的每个状态，都成立
$$\mathrm{H}(X,Y,Z) + \mathrm{H}(Z) \le \mathrm{H}(X,Z) + \mathrm{H}(Y,Z). \eqno(5.178)$$

证明。设 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y} \otimes \mathcal{Z})$ 是任意选择的状态，设
$$\omega = \frac{\mathbb{1}_{\mathcal{X}}}{\mathrm{dim}(\mathcal{X})} \eqno(5.179)$$ 
表示关于空间 $\mathcal{X}$ 的完全混合态。这两个等式成立：
$$\mathrm{D}\left(\rho[X, Y, Z] \parallel \omega \otimes \rho[Y, Z]\right) = -\mathrm{H}(\rho[X, Y, Z]) + \mathrm{H}(\rho[Y, Z]) + \log(\mathrm{dim}(\mathcal{X})) \eqno(5.180)$$ 
和
$$\mathrm{D}\left(\rho[X, Z] \parallel \omega \otimes \rho[Z]\right) = -\mathrm{H}(\rho[X, Z]) + \mathrm{H}(\rho[Z]) + \log(\mathrm{dim}(\mathcal{X})). \eqno(5.181)$$ 
根据定理 5.38，取通道 $\Phi \in \mathrm{C}(\mathcal{X} \otimes \mathcal{Y} \otimes \mathcal{Z}, \mathcal{X} \otimes \mathcal{Z})$ 为对 $\mathcal{Y}$ 的偏迹，可以得到
$$\mathrm{D}\left(\rho[X, Z] \parallel \omega \otimes \rho[Z]\right) \leq \mathrm{D}\left(\rho[X, Y, Z] \parallel \omega \otimes \rho[Y, Z]\right) \eqno(5.182)$$ 
因此
$$\mathrm{H}(\rho[X, Y, Z]) + \mathrm{H}(\rho[Z]) \leq \mathrm{H}(\rho[X, Z]) + \mathrm{H}(\rho[Y, Z]), \eqno(5.183)$$ 
这证明了定理。 $\square$

随之而来的推论给出了一个等价的陈述，即关于量子互信息的强次可加性。

**推论 5.40**。设 X, Y 和 Z 为寄存器。对于寄存器 (X, Y, Z) 的每个状态，成立
$$\mathrm{I}(X : Y) \leq \mathrm{I}(X : Y, Z). \eqno(5.184)$$ 

证明。根据定理 5.39，成立
$$\mathrm{H}(X, Y, Z) + \mathrm{H}(Y) \leq \mathrm{H}(X, Y) + \mathrm{H}(Y, Z), \eqno(5.185)$$ 
这等价于
$$\mathrm{H}(Y) - \mathrm{H}(X, Y) \leq \mathrm{H}(Y, Z) - \mathrm{H}(X, Y, Z). \eqno(5.186)$$ 
将 $\mathrm{H}(X)$ 添加到两边得到
$$\mathrm{H}(X) + \mathrm{H}(Y) - \mathrm{H}(X, Y) \leq \mathrm{H}(X) + \mathrm{H}(Y, Z) - \mathrm{H}(X, Y, Z). \eqno(5.187)$$ 
这个不等式等价于 (5.184)，从而完成了证明。 $\square$

### 量子Pinsker不等式

本节将介绍量子相对熵的联合凸性的最终推论，它是定理 5.17 的量子模拟，通过迹距离在两个密度算子之间建立了一个下界。

**定理 5.41（量子Pinsker不等式）**。设 $\mathcal{X}$ 为复欧几里得空间，$\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})$ 为密度算子。则有
$$\mathrm{D}(\rho_0 \| \rho_1) \ge \frac{1}{2 \ln(2)} \| \rho_0 - \rho_1 \|_1^2. \tag{5.188}$$

证明。令 $\Sigma = \{0, 1\}$，令 $P_0, P_1 \in \mathrm{Pos}(\mathcal{X})$ 为提供 Jordan-Hahn 分解 $\rho_0 - \rho_1 = P_0 - P_1$ 的正半定算子，并定义一个测量 $\mu : \Sigma \to \mathrm{Pos}(\mathcal{X})$ 为
$$\mu(0) = \Pi_{\mathrm{im}(P_0)} \quad \text{和} \quad \mu(1) = \mathbb{1} - \Pi_{\mathrm{im}(P_0)}. \tag{5.189}$$
这个测量对于区分在相等概率下给出的状态 $\rho_0$ 和 $\rho_1$ 是最优的，如第 3.1.1 节所讨论。对于概率向量 $p_0, p_1 \in \mathcal{P}(\Sigma)$ 定义为
$$p_0(a) = \langle \mu(a), \rho_0 \rangle \quad \text{和} \quad p_1(a) = \langle \mu(a), \rho_1 \rangle \tag{5.190}$$
对于每个 $a \in \Sigma$，有
$$\|p_0 - p_1\|_1 = \|\rho_0 - \rho_1\|_1. \tag{5.191}$$
现在让 $\Phi \in \mathrm{C}(\mathcal{X}, \mathbb{C}^{\Sigma})$ 是与 $\mu$ 相关的量子到经典的通道，满足
$$\Phi(X) = \langle \mu(0), X \rangle E_{0,0} + \langle \mu(1), X \rangle E_{1,1} \tag{5.192}$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。根据推论 5.36，有
$$\mathrm{D}(\rho_0 \| \rho_1) \ge \mathrm{D}(\Phi(\rho_0) \| \Phi(\rho_1)) \tag{5.193}$$
根据定理 5.17，有
$$\begin{aligned} \mathrm{D}(\Phi(\rho_0) \| \Phi(\rho_1)) & = \mathrm{D}(\mathrm{Diag}(p_0) \| \mathrm{Diag}(p_1)) = \mathrm{D}(p_0 \| p_1) \\ & \ge \frac{1}{2 \ln(2)} \| p_0 - p_1 \|_1^2 = \frac{1}{2 \ln(2)} \| \rho_0 - \rho_1 \|_1^2, \end{aligned} \tag{5.194}$$
证明完成。 $\square$

## 5.3 源编码

本节讨论了与量子信息相关的源编码概念，特别是与冯·诺依曼熵函数相关的内容。这里所解释的“源编码”一词是指将给定源产生的信息以一种方式进行编码，以便以后可以解码。这种过程的一个自然目标是压缩源产生的信息，以减少存储或传输成本。

将讨论三种主要的源编码变体。

第一种是纯经典变体，其中来自给定经典源的信息被编码为固定长度的二进制字符串，以便以高概率解码源产生的信息。一种被称为香农源编码定理的定理在这个任务中建立了可实现的压缩率的渐近界限，给定了对源的标准假设。

第二种源编码变体是第一种的量子类比；源产生量子信息，需要将其编码为一系列量子比特，然后解码。一种由舒马赫（Schumacher）提出的定理代表了香农源编码定理的量子类比，建立了可实现的压缩率的渐近界限。

第三种源编码变体是一个源产生经典信息，该信息被编码成一组寄存器的量子状态，然后通过对这些寄存器进行测量来解码。Holevo 和 Nayak 的定理确定了对这个任务的两个具体表述的基本限制。

### 5.3.1 经典源编码

在本节中要考虑的源编码的第一个变体是一个经典源产生一个符号序列，这些符号是独立地从已知的概率分布中选择的。这个序列需要以一种方式编码成一个二进制字符串，以便以高概率解码，揭示源产生的原始序列。

这次讨论的主要目的是引入关于经典源编码的基本概念和技术，这些概念和技术将延续到类似的量子变体任务中。为此目的，讨论仅限于固定长度的编码方案。这些方案中，每个编码的长度仅由源产生的符号数量确定，而不是由符号本身确定。设计这种方案的一个典型目标是在高概率下最小化二进制字符串编码的长度，同时允许对原始序列进行恢复。

香农的源编码定理建立了这种方案可以实现的压缩速率与描述源的概率向量的香农熵之间的基本联系。虽然香农的源编码定理通常是以可变长度编码方案来表述的，其中目标是完美恢复源产生的符号，并最小化二进制字符串编码的期望长度，但下面介绍的固定长度变体更直接地适用于量子环境。

**编码方案和香农的源编码定理的陈述**

设 $\Sigma$ 为一个字母表，设 $p \in \mathcal{P}(\Sigma)$ 为一个概率向量，设 $\Gamma = \{0, 1\}$ 为二进制字母表。对于任意选择的正整数 $n$ 和实数 $\alpha > 0$ 以及 $\delta \in (0, 1)$，以及 $m = \lfloor \alpha n \rfloor$，一对映射
$$ \begin{aligned} f &: \Sigma^n \to \Gamma^m \\ g &: \Gamma^m \to \Sigma^n \end{aligned} \eqno(5.195) $$
如果且仅如果它满足以下条件，就说它是一个 $(n, \alpha, \delta)$ 编码方案 for $p$：
$$ \sum_{a_1 \cdots a_n \in G} p(a_1) \cdots p(a_n) > 1 - \delta, \eqno(5.196) $$
对于
$$ G = \{ a_1 \cdots a_n \in \Sigma^n : g(f(a_1 \cdots a_n)) = a_1 \cdots a_n \}. \eqno(5.197) $$
（在本章剩余部分以及后续章节中，形如 $\Sigma^n$ 的集合元素被写成字符串 $a_1 \cdots a_n$ 而不是 $(a_1, \dots, a_n)$ 的元组，其他字母表的笛卡尔积同理。）

公式 (5.196) 的左侧表达式表示了一个随机选择符号序列的概率，其中每个符号独立地根据概率向量 $p$ 选择，得到一个满足条件 $g(f(a_1 \cdots a_n)) = a_1 \cdots a_n$ 的序列。

以下情景描述了一个抽象的环境，在这个环境中可以考虑这样的编码方案。

**情景 5.42**。爱丽丝有一个设备（源），它按顺序从字母表 $\Sigma$ 中随机生成符号。每个随机生成的符号都独立地根据一个概率向量 $p$ 分布。爱丽丝允许设备产生一个由 $n$ 个符号 $a_1 \cdots a_n$ 组成的字符串，并且希望用尽可能少的通信比特将这个字符串传达给鲍勃。

为了做到这一点，爱丽丝和鲍勃将使用一个编码方案，其形式为 (5.195)，假设在随机生成符号之前已经达成一致。爱丽丝将 $a_1 \cdots a_n$ 编码成一个长度为 $m = \lfloor \alpha n \rfloor$ 的二进制字符串 $f(a_1 \cdots a_n)$，并将结果发送给鲍勃。鲍勃通过应用函数 $g$ 解码字符串，得到 $g(f(a_1 \cdots a_n))$。如果编码方案满足 (5.198)，即等价于 $a_1 \cdots a_n \in G$，则该编码过程是正确的，因为鲍勃将获得正确的字符串 $a_1 \cdots a_n$。

如果对于一对 $(f,g)$ 是 $p$ 的一个 $(n, \alpha, \delta)$ 编码方案，则数 $\delta$ 是编码方案出错概率的上界，即鲍勃无法恢复爱丽丝获得的字符串的概率；而 $\alpha$ 表示每个符号编码所需的平均比特数（随着 $n$ 的增加）。

对于给定的概率向量 $p$，很明显对于某些参数 $n, \alpha$ 和 $\delta$，存在一个 $(n, \alpha, \delta)$ 编码方案，而对于其他参数则不存在。存在编码方案的 $\alpha$ 值的范围与香农熵 $H(p)$ 密切相关，如下定理所证明。

**定理 5.43（香农源编码定理）**。设 $\Sigma$ 为一个字母表，让 $p \in \mathcal{P}(\Sigma)$ 是一个概率向量，让 $\alpha > 0$ 和 $\delta \in (0, 1)$ 是实数。以下陈述成立：

1. 如果 $\alpha > H(p)$，则存在一个 $(n, \alpha, \delta)$ 编码方案，对于除了有限多个选择的 $n \in \mathbb{N}$ 之外的所有情况。
2. 如果 $\alpha < H(p)$，则存在一个 $(n, \alpha, \delta)$ 编码方案，对于至多有限多个选择的 $n \in \mathbb{N}$。

下面给出了该定理的证明，以及对典型字符串概念的讨论，该概念对证明至关重要。

典型性，在各种具体方式中可以形式化，也将会在第8章中起到重要作用，该章节专门讨论量子信道容量的主题。

## 典型字符串

对于给定的符号分布、字符串长度和误差参数，典型字符串的概念定义如下。

**定义 5.44.** 设 $\Sigma$ 为一个字母表，设 $p \in \mathcal{P}(\Sigma)$ 为一个概率向量，设 $n$ 为一个正整数，设 $\varepsilon > 0$ 为一个正实数。一个字符串 $a_1 \dots a_n \in \Sigma^n$ 被称为是 $\varepsilon$-典型的（相对于 $p$），当且仅当

$$2^{-n(H(p)+\varepsilon)} < p(a_1) \dots p(a_n) < 2^{-n(H(p)-\varepsilon)} . \quad (5.199)$$

符号 $T_{n,\varepsilon}(p)$ 表示所有满足不等式 (5.199) 的字符串 $a_1 \dots a_n \in \Sigma^n$。当概率向量 $p$ 可以隐含时，可以写作 $T_{n,\varepsilon}$，而不是 $T_{n,\varepsilon}(p)$。随机选择一个字符串 $a_1 \dots a_n \in \Sigma^n$，每个符号都是独立分布的，符合概率分布 $p \in \mathcal{P}(\Sigma)$，随着 $n$ 的增长，其成为 $\varepsilon$-典型的可能性越来越大，正如以下命题所证明的。

**命题 5.45.** 设 $\Sigma$ 为一个字母表，$p \in \mathcal{P}(\Sigma)$ 为一个概率向量，$\varepsilon > 0$。有

$$\lim_{n \to \infty} \sum_{a_1 \dots a_n \in T_{n,\varepsilon}(p)} p(a_1) \dots p(a_n) = 1. \quad (5.200)$$ 

**证明.** 设 $Y_1, \dots, Y_n$ 是独立同分布的随机变量，定义如下：首先根据概率向量 $p$ 随机选择一个值 $a \in \Sigma$，然后将随机变量的值设置为 $-\log(p(a))$。每个 $Y_k$ 的期望值为

$$E(Y_k) = - \sum_{a \in \Sigma} p(a) \log(p(a)) = H(p). \quad (5.201)$$

命题的结论现在可以写成

$$\lim_{n \to \infty} \text{Pr} \left( \left| \frac{1}{n} \sum_{k=1}^n Y_k - H(p) \right| \ge \varepsilon \right) = 0, \quad (5.202)$$

这是根据大数定律（定理 1.19）成立的。 $\square$

下面的命题建立了给定长度的 $\varepsilon$-典型字符串数量的上界。

**命题 5.46.** 设 $\Sigma$ 为一个字母表，$p \in \mathcal{P}(\Sigma)$ 为一个概率向量，$\varepsilon > 0$ 为一个正实数，$n$ 为一个正整数。有以下结论：

$$|T_{n,\varepsilon}(p)| < 2^{n(H(p)+\varepsilon)}. \tag{5.203}$$

**证明.** 根据 $\varepsilon$-典型性的定义，有

$$1 \geq \sum_{a_1 \dots a_n \in T_{n,\varepsilon}(p)} p(a_1) \dots p(a_n) > 2^{-n(H(p)+\varepsilon)} |T_{n,\varepsilon}(p)|, \tag{5.204}$$

因此 $|T_{n,\varepsilon}(p)| < 2^{n(H(p)+\varepsilon)}。 \square$

### Shannon 源编码定理的证明

通过一个概念上简单的论证，可以证明香农的源编码定理（定理 5.43）—— 对于足够大的 $n$，可以通过为每个典型字符串分配一个唯一的二进制字符串，并对其他字符串进行任意编码来获得一个合适的编码方案。相反，任何不能覆盖大部分典型字符串的编码方案都可以被证明在高概率下失败。

**定理 5.43 的证明.** 首先假设 $\alpha > H(p)$，并选择 $\varepsilon > 0$ 使得 $\alpha > H(p) + 2\varepsilon$。形式为

$$f_n : \Sigma^n \to \Gamma^m, \quad g_n : \Gamma^m \to \Sigma^n \tag{5.205}$$

的编码方案对于 $m = \lfloor \alpha n \rfloor$ 将为每个满足 $n > 1/\varepsilon$ 的 $n$ 定义。观察到，对于每个 $n > 1/\varepsilon$，有

$$m = \lfloor \alpha n \rfloor > n(H(p) + \varepsilon). \tag{5.206}$$

根据命题 5.46，成立

$$|T_{n,\varepsilon}| < 2^{n(H(p)+\varepsilon)} < 2^m, \tag{5.207}$$

因此，可以定义一个函数 $f_n : \Sigma^n \to \Gamma^m$，当其限制在 $T_{n,\varepsilon}$ 上时是单射的，同时还有一个函数 $g_n : \Gamma^m \to \Sigma^n$，使得对于每个 $a_1 \dots a_n \in T_{n,\varepsilon}$，都有 $g_n(f_n(a_1 \dots a_n)) = a_1 \dots a_n$。因此，对于

$$G_n = \{ a_1 \dots a_n \in \Sigma^n : g_n(f_n(a_1 \dots a_n)) = a_1 \dots a_n\}, \tag{5.208}$$

成立 $T_{n, \varepsilon} \subseteq G_{n}$，因此

$$ \sum_{a_{1} \dots a_{n} \in G_{n}} p(a_{1}) \dots p(a_{n}) \geq \sum_{a_{1} \dots a_{n} \in T_{n, \varepsilon}} p(a_{1}) \dots p(a_{n}). \quad (5.209) $$

根据命题 5.45，对于足够大的 $n$ 值，(5.209) 式右侧的数量大于 $1-\delta$。因此，对于足够大的 $n$ 值，编码方案 $(f_{n}, g_{n})$ 是一个 $(n, \alpha, \delta)$-编码方案，这证明了定理的第一个陈述。

现在假设 $\alpha < H(p)$，对于每个 $n$，固定一个形式为 (5.205) 的编码方案，并且令 $G_{n} \subseteq \Sigma^{n}$ 如 (5.208) 所定义。必须满足

$$ |G_{n}| \leq 2^{m} = 2^{\lfloor \alpha n \rfloor} \quad (5.210) $$

对于每个 $n$，由于编码方案不能正确地对应于两个或更多不同的字符串。为了完成证明，只需证明

$$ \lim_{n \to \infty} \sum_{a_{1} \dots a_{n} \in G_{n}} p(a_{1}) \dots p(a_{n}) = 0. \quad (5.211) $$

为了达到这个目标，观察到对于每个 $n \in \mathbb{N}$ 和 $\varepsilon > 0$，都成立

$$ G_{n} \subseteq (\Sigma^{n} \setminus T_{n, \varepsilon}) \cup (G_{n} \cap T_{n, \varepsilon}), \quad (5.212) $$

因此，根据并集界限，有

$$ \begin{aligned} & \sum_{a_{1} \dots a_{n} \in G_{n}} p(a_{1}) \dots p(a_{n}) \\ & \leq \left( 1 - \sum_{a_{1} \dots a_{n} \in T_{n, \varepsilon}} p(a_{1}) \dots p(a_{n}) \right) + 2^{-n(H(p) - \varepsilon)} |G_{n}|. \end{aligned} \quad (5.213) $$

选择 $\varepsilon > 0$ 使得 $\alpha < H(p) - \varepsilon$，那么有

$$ \lim_{n \to \infty} 2^{-n(H(p) - \varepsilon)} |G_{n}| = 0. \quad (5.214) $$

根据命题 5.45，可以得出

$$ \lim_{n \to \infty} \sum_{a_{1} \dots a_{n} \in T_{n, \varepsilon}} p(a_{1}) \dots p(a_{n}) = 1, \quad (5.215) $$

由此可知 (5.211) 成立，从而完成了证明。 $\square$

### 5.3.2 量子源编码

有一种自然的方式来构建经典源的量子模拟编码。假设一个源产生一系列寄存器 $X_1, \dots, X_n$，其中 $n$ 为正整数，所有这些寄存器共享一个公共的经典状态集 $\Sigma$。此外，对于某个密度算符 $\rho \in \text{D}(\mathbb{C}^\Sigma)$，假设源产生的复合寄存器 $(X_1, \dots, X_n)$ 的状态为

$$\rho^{\otimes n} = \rho \otimes \dots \otimes \rho \quad (n \text{次}). \quad (5.216)$$ 

也就是说，寄存器 $X_1, \dots, X_n$ 是独立的，并且每个寄存器都处于由 $\rho$ 描述的状态中。存储在这些寄存器中的量子信息需要通过量子通道进行编码和解码，而不是通过确定性编码和解码函数。

### 量子编码方案

一个量子编码方案由一对通道 $(\Phi, \Psi)$ 组成；其中通道 $\Phi$ 表示编码过程，$\Psi$ 表示解码过程。编码通道 $\Phi$ 将 $(X_1, \dots, X_n)$ 转换为 $(Y_1, \dots, Y_m)$，其中 $m = \lfloor \alpha n \rfloor$，且 $Y_1, \dots, Y_m$ 是具有二进制字母表 $\Gamma = \{0, 1\}$ 的寄存器。换句话说，每个寄存器 $Y_k$ 表示一个量子比特。解码通道 $\Psi$ 将 $(Y_1, \dots, Y_m)$ 转换回 $(X_1, \dots, X_n)$。

这种方案的理想属性是：在复合寄存器 $(X_1, \dots, X_n)$ 上，组合变换 $\Psi\Phi$ 的作用是平凡的（即恒等变换），或者在假设寄存器 $X_1, \dots, X_n$ 独立且处于状态 $\rho$ 时接近平凡。必须强调的是，仅要求解码后的状态接近 $\rho^{\otimes n}$ 是不够的，因为这无法体现 $X_1, \dots, X_n$ 与其他寄存器之间可能存在的相关性。事实上，对于任何复欧几里得空间 $\mathcal{Z}$ 和一个满足 $\sigma[X_1, \dots, X_n] = \rho^{\otimes n}$ 的状态 $\sigma \in \text{D}(X_1 \otimes \dots \otimes X_n \otimes \mathcal{Z})$，一个好的编码方案需要满足状态 $(\Psi\Phi \otimes \mathbb{1}_{\mathcal{Z}})(\sigma)$ 大致等于 $\sigma$。

考虑这种近似相等的特定概念通常基于保真度函数。这是一个方便的选择，因为它允许使用通道保真度的闭式表达式（根据命题 3.34）。也可以选择使用迹距离，但这不会改变本节中量子编码方案的渐近行为，因为 Fuchs-van de Graaf 不等式（定理 3.36）暗示了两者的一致性。

量子编码方案可以更准确地定义如下：设 $\Sigma$ 为一个字母表，$\rho \in \text{D}(\mathbb{C}^\Sigma)$ 为一个密度算子，$n$ 为一个正整数。设 $\Gamma = \{0, 1\}$ 表示二进制字母表，$\alpha > 0$ 和 $\delta \in (0, 1)$ 为实数，$m = \lfloor \alpha n \rfloor$。设 $\mathcal{X}_1, \dots, \mathcal{X}_n$ 为 $\mathbb{C}^\Sigma$，$\mathcal{Y}_1, \dots, \mathcal{Y}_m$ 为 $\mathbb{C}^\Gamma$。一对信道

$$ \begin{aligned} \Phi &\in \text{C}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n, \mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_m) \\ \Psi &\in \text{C}(\mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_m, \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n) \end{aligned} \quad (5.218) $$

如果满足以下条件，则它是关于 $\rho$ 的一个 $(n, \alpha, \delta)$-量子编码方案：

$$F(\Psi\Phi, \rho^{\otimes n}) > 1 - \delta, \quad (5.219)$$

其中 $F(\Psi\Phi, \rho^{\otimes n})$ 表示 $\Psi\Phi$ 相对于 $\rho^{\otimes n}$ 的信道保真度。

### 舒马赫的量子源编码定理

以下定理是 Shannon 源编码定理的量子类比，建立了关于速率 $\alpha$ 的条件。

**定理 5.47（舒马赫）。** 设 $\Sigma$ 为一个字母表，$\rho \in \text{D}(\mathbb{C}^\Sigma)$ 为一个密度算子，$\alpha > 0$ 和 $\delta \in (0, 1)$ 为实数。以下陈述成立：

- 1. 如果 $\alpha > H(\rho)$，则除了有限个 $n \in \mathbb{N}$ 外，对于所有的 $n$ 都存在一个用于 $\rho$ 的 $(n, \alpha, \delta)$-量子编码方案。
- 2. 如果 $\alpha < H(\rho)$，则对于至多有限个 $n \in \mathbb{N}$，存在用于 $\rho$ 的 $(n, \alpha, \delta)$-量子编码方案。

**证明.** 根据谱定理，可以写成

$$\rho = \sum_{a \in \Sigma} p(a) u_a u_a^*, \tag{5.220}$$

其中 $p \in \mathcal{P}(\Sigma)$ 是概率向量，$\{u_a\}$ 是正交基。特征向量与 $\Sigma$ 中元素的关联可以任意选择。根据 von Neumann 熵的定义，有 $H(\rho) = H(p)$。

首先假设 $\alpha > H(\rho)$，并选择足够的 $\varepsilon > 0$ 使得 $\alpha > H(\rho) + 2\varepsilon$。类似于定理 5.43 的证明，我们将为每个 $n > 1/\varepsilon$ 定义一个形式如下的量子编码方案 $(\Phi_n, \Psi_n)$：

$$ \begin{aligned} \Phi_n &\in \text{C}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n, \mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_m) \\ \Psi_n &\in \text{C}(\mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_m, \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n) \end{aligned} \tag{5.221} $$

其中 $m = \lfloor \alpha n \rfloor$。然后证明其对于足够大的 $n$ 是一个 $(n, \alpha, \delta)$-量子编码方案。

对于给定的 $n > 1/\varepsilon$，定义如下：首先，考虑 $\varepsilon$-典型字符串集合 $T_{n,\varepsilon} = T_{n,\varepsilon}(p) \subseteq \Sigma^n$，并定义典型子空间的投影算子 $\Pi_{n,\varepsilon} \in \text{Proj}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n)$ 为：

$$\Pi_{n,\varepsilon} = \sum_{a_1 \dots a_n \in T_{n,\varepsilon}} u_{a_1} u_{a_1}^* \otimes \dots \otimes u_{a_n} u_{a_n}^* \tag{5.223}$$

该子空间与 $\rho^{\otimes n}$ 的重叠为：

$$\langle \Pi_{n,\varepsilon}, \rho^{\otimes n} \rangle = \sum_{a_1 \dots a_n \in T_{n,\varepsilon}} p(a_1) \dots p(a_n) \tag{5.224}$$

根据 Shannon 源编码定理，存在一个经典编码方案 $(f_n, g_n)$ 满足对于所有的典型字符串 $a_1 \dots a_n \in T_{n,\varepsilon}$，有 $g_n(f_n(a_1 \dots a_n)) = a_1 \dots a_n$。

$$\tag{5.225}$$

对于每个 $\varepsilon$-典型字符串 $a_1 \cdots a_n \in T_{n, \varepsilon}$。定义一个形式如下的线性算子：

$$A_n \in \mathrm{L}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n, \mathcal{Y}_1 \otimes \cdots \otimes \mathcal{Y}_m) \quad (5.226)$$

如下所示：

$$A_n = \sum_{a_1 \cdots a_n \in T_{n, \varepsilon}} e_{f_n(a_1 \cdots a_n)} (u_{a_1} \otimes \cdots \otimes u_{a_n})^*. \quad (5.227)$$

最后，定义形式为 (5.221) 的通道 $\Phi_n$ 和 $\Psi_n$：

$$\begin{aligned} \Phi_n(X) &= A_n X A_n^* + \langle \mathbb{1} - A_n^* A_n, X \rangle \sigma & (5.228) \\ \Psi_n(Y) &= A_n^* Y A_n + \langle \mathbb{1} - A_n A_n^*, Y \rangle \xi & (5.229) \end{aligned}$$

对于所有 $X \in \mathrm{L}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n)$ 和 $Y \in \mathrm{L}(\mathcal{Y}_1 \otimes \cdots \otimes \mathcal{Y}_m)$，其中密度算子 $\sigma \in \mathrm{D}(\mathcal{Y}_1 \otimes \cdots \otimes \mathcal{Y}_m)$ 和 $\xi \in \mathrm{D}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n)$ 是任意选择的。

剩下的是证明 $(\Phi_n, \Psi_n)$ 是一个 $(n, \alpha, \delta)$-量子编码方案（对于足够大的 $n$ 值）。从表达式 (5.228) 和 (5.229) 可以得出，复合通道 $\Psi_n \Phi_n$ 存在一个具有如下形式的 Kraus 表示：

$$(\Psi_n \Phi_n)(X) = (A_n^* A_n) X (A_n^* A_n)^* + \sum_{k=1}^N C_{n,k} X C_{n,k}^* \quad (5.230)$$

对于某个整数 $N$ 和一组算子 $C_{n,1}, \dots, C_{n,N}$，这对后续的分析没有影响。根据命题 3.34，因此成立：

$$F\left(\Psi_n \Phi_n, \rho^{\otimes n}\right) \ge \left\langle \rho^{\otimes n}, A_n^* A_n \right\rangle = \left\langle \rho^{\otimes n}, \Pi_{n, \varepsilon} \right\rangle. \quad (5.231)$$

因为

$$\lim_{n \to \infty} \langle \Pi_{n, \varepsilon}, \rho^{\otimes n} \rangle = 1, \quad (5.232)$$

由此可得 $(\Phi_n, \Psi_n)$ 是一个 $(n, \alpha, \delta)$-量子编码方案，对于所有足够大的 $n$，这证明了定理中的第一个陈述。

现在假设 $\alpha < H(\rho)$，并且假设 $\Phi_n$ 和 $\Psi_n$ 是任意的形如 (5.221) 的通道（对于每个 $n \in \mathbb{N}$）。我们将证明，对于任何选择的 $\delta \in (0, 1)$，对于所有足够大的 $n$ 值，$(\Phi_n, \Psi_n)$ 都不是一个 $(n, \alpha, \delta)$ 量子编码方案。

固定任意选择的 $n \in \mathbb{N}$，并且令

$$\Phi_n(X) = \sum_{k=1}^N A_k X A_k^* \quad \text{和} \quad \Psi_n(Y) = \sum_{k=1}^N B_k Y B_k^* \quad (5.233)$$

是 $\Phi_n$ 和 $\Psi_n$ 的 Kraus 表示，其中

$$\begin{aligned} A_1, \dots, A_N &\in \mathrm{L}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n, \mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_m), \\ B_1, \dots, B_N &\in \mathrm{L}(\mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_m, \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n). \end{aligned} \quad (5.234)$$

(假设两个表示具有相同数量的 Kraus 算子仅仅是为了符号上的方便。这个假设不会导致任何损失；可以将零算子作为 Kraus 算子任意次数地包含在任何一个通道中。) 由此可得

$$(\Psi_n \Phi_n)(X) = \sum_{1 \leq j, k \leq N} (B_k A_j) X (B_k A_j)^* \quad (5.235)$$

是合成通道 $\Psi_n \Phi_n$ 的 Kraus 表示。在这个分析中，该 Kraus 表示的关键在于 $\mathrm{rank}(B_k A_j) \leq \dim(\mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_m) = 2^m$。对于所有选择的 $j, k \in \{1, \dots, N\}$，事实上，对于每个 $k \in \{1, \dots, N\}$，可以选择一个秩为 $\mathrm{rank}(\Pi_k) \leq 2^m$ 的投影算符 $\Pi_k \in \mathrm{Proj}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n)$，使得 $\Pi_k B_k = B_k$。因此，

$$\begin{aligned} \mathrm{F}\left(\Psi_n \Phi_n, \rho^{\otimes n}\right)^2 &= \sum_{1 \leq j, k \leq N} \left| \left\langle B_k A_j, \rho^{\otimes n} \right\rangle \right|^2 \\ &= \sum_{1 \leq j, k \leq N} \left| \left\langle \Pi_k B_k A_j, \rho^{\otimes n} \right\rangle \right|^2 \\ &= \sum_{1 \leq j, k \leq N} \left| \left\langle B_k A_j \sqrt{\rho^{\otimes n}}, \Pi_k \sqrt{\rho^{\otimes n}} \right\rangle \right|^2 \\ &\leq \sum_{1 \leq j, k \leq N} \mathrm{Tr}\left(B_k A_j \rho^{\otimes n} A_j^* B_k^*\right) \left\langle \Pi_k, \rho^{\otimes n} \right\rangle \end{aligned} \quad (5.237)$$

不等式由柯西-施瓦茨不等式得出。由于每个 $\Pi_k$ 的秩被限制在 $2^m$ 以内，所以

$$\left\langle \Pi_k, \rho^{\otimes n} \right\rangle \leq \sum_{i=1}^{2^m} \lambda_i(\rho^{\otimes n}) = \sum_{a_1 \dots a_n \in G_n} p(a_1) \dots p(a_n) \quad (5.238)$$

对于某个子集 $G_n \subseteq \Sigma^n$，其大小最多为 $2^m$。由于信道 $\Psi_n \Phi_n$ 是迹保持的，因此有

$$\sum_{1 \leq j, k \leq N} \mathrm{Tr}\left(B_k A_j \rho^{\otimes n} A_j^* B_k^*\right) = 1, \quad (5.239)$$

而且，此求和中的每一项都是非负的。因此，(5.237) 的最终表达式等于一组值的凸组合，每个值都像 (5.238) 中那样有界，这意味着

$$F\left(\Psi_{n} \Phi_{n}, \rho^{\otimes n}\right)^{2} \leq \sum_{a_{1} \cdots a_{n} \in G_{n}} p\left(a_{1}\right) \cdots p\left(a_{n}\right) \quad (5.240)$$

对于某个子集 $G_{n} \subseteq \Sigma^{n}$，其大小最多为 $2^{m}$。

最后，按照定理 5.43 的证明中的推理，由 $\alpha < \mathrm{H}(\rho) = \mathrm{H}(p)$ 推出：

$$\lim _{n \rightarrow \infty} \sum_{a_{1} \cdots a_{n} \in G_{n}} p\left(a_{1}\right) \cdots p\left(a_{n}\right) = 0 \quad (5.241)$$

对于任意选择的集合 $G_{n} \subseteq \Sigma^n$，其大小受到 $2^{m}$ 的限制。这意味着，对于任意固定的选择 $\delta \in(0,1)$，对于除了有限多个值的 $n$ 以外，$(\Phi_{n}, \Psi_{n})$ 都不是一个 $(n, \alpha, \delta)$ 量子编码方案。 $\square$

### 5.3.3 将经典信息编码为量子态

本节将讨论的最后一种源编码类型是将经典信息编码为量子态，然后通过测量进行解码。以下情景代表了这个任务的一个抽象。

**情景 5.48**。让 $X$ 和 $Z$ 是具有经典状态集合分别为 $\Sigma$ 和 $\Gamma$ 的经典寄存器，并让 $Y$ 成为一个量子寄存器。还让 $p \in \mathcal{P}(\Sigma)$ 成为一个概率向量，让 $\{\rho_{a}: a \in \Sigma\} \subset \mathrm{D}(\mathcal{Y})$ 成为一组密度算子，并让 $\mu: \Gamma \rightarrow \operatorname{Pos}(\mathcal{Y})$ 成为一个测量。

爱丽丝获得了一个存储在寄存器 $X$ 中的元素 $a \in \Sigma$，该元素是根据概率向量 $p$ 随机生成的。她将 $Y$ 准备成状态 $\rho_{a}$ 并将 $Y$ 发送给鲍勃。鲍勃根据测量 $\mu$ 对 $Y$ 进行测量，并将测量结果存储在经典寄存器 $Z$ 中。这个测量结果代表了鲍勃关于 $X$ 的经典状态所获得的信息。

在这种情况下，考虑 $\Gamma=\Sigma$，并想象鲍勃的目标是恢复存储在爱丽丝寄存器 $X$ 中的符号；这实质上是第 3.1.2 节中讨论的状态区分问题。然而，在接下来的讨论中，并不会将其视为必然是鲍勃的策略。

假设艾丽斯和鲍勃按照 5.48 情景中描述的方式操作，那么对偶 $(X, Z)$ 将处于概率状态 $q \in \mathcal{P}(\Sigma \times \Gamma)$，定义为：

$$q(a,b) = p(a)\langle\mu(b), \rho_a \rangle \quad (5.242)$$

对于每一对 $(a, b) \in \Sigma \times \Gamma$。对于一个定义为 $\eta : \Sigma \rightarrow \text{Pos}(\mathcal{Y})$ 的集合 $\eta$，可以等价地表示为：

$$\eta(a) = p(a)\rho_a \quad (5.243)$$

对于每个 $a \in \Sigma$，概率向量 $q$ 也可以表示为：

$$q(a,b) = \langle\mu(b), \eta(a) \rangle \quad (5.244)$$

对于每一对 $(a, b) \in \Sigma \times \Gamma$。

关于这种情况的一个基本问题是：鲍勃的寄存器 $Z$ 能够包含关于艾丽斯的状态的多少信息？一个被称为霍列沃定理的定理建立了关于这种信息量的上界，即艾丽斯的寄存器 $X$ 和鲍勃的寄存器 $Z$ 之间的互信息。霍列沃定理是用集合 $\eta$ 的两个函数来表述的，即可访问信息和霍列沃信息，下面将介绍这两个函数。

### 可访问信息

在考虑到第 5.48 个场景和上述讨论的情况下，让 $\eta : \Sigma \rightarrow \text{Pos}(\mathcal{Y})$ 为一个集合，让 $\mu : \Gamma \rightarrow \text{Pos}(\mathcal{Y})$ 为一个测量，让 $q \in \mathcal{P}(\Sigma \times \Gamma)$ 为概率向量（如 (5.244) 中所定义的），表示一对经典寄存器 $(X, Z)$ 的概率状态。符号 $I_\mu(\eta)$ 将表示根据这种方式定义的概率状态下 $X$ 和 $Z$ 之间的互信息。

$$I_\mu(\eta) = H(q[X]) + H(q[Z]) - H(q) = D(q \| q[X] \otimes q[Z]) \quad (5.245)$$

现在假设集合 $\eta$ 固定，而测量 $\mu$ 是不受限制的。集合 $\eta$ 的可访问信息 $I_{\text{acc}}(\eta)$ 被定义为在所有可能的测量选择 $\mu$ 中，可以通过这种方式获得的最大值。也就是说，

$$I_{\text{acc}}(\eta) = \sup_{\mu} I_\mu(\eta), \quad (5.246)$$

其中最大值是在所有字母表 $\Gamma$ 和测量选择 $\mu : \Gamma \rightarrow \text{Pos}(\mathcal{Y})$ 中取得的。

尽管从定义上来看，集合 $\eta$ 的可访问信息 $I_{\text{acc}}(\eta)$ 不一定是通过某个字母表 $\Gamma$ 和测量 $\mu : \Gamma \rightarrow \text{Pos}(\mathcal{Y})$ 来实现的。下面的引理对于证明这一事实很有用。

### 引理 5.49
设 $\Sigma$ 和 $\Gamma$ 为字母表，设 $\mathcal{Y}$ 为复欧几里得空间，设 $\eta : \Sigma \rightarrow \text{Pos}(\mathcal{Y})$ 为一个态集合。同时设 $\mu_0, \mu_1 : \Gamma \rightarrow \text{Pos}(\mathcal{Y})$ 为测量，设 $\lambda \in [0, 1]$ 为实数。有以下结论：

$$I_{\lambda\mu_0+(1-\lambda)\mu_1}(\eta) \leq \lambda I_{\mu_0}(\eta) + (1-\lambda) I_{\mu_1}(\eta). \quad (5.247)$$

**证明.** 设 $X$ 和 $Z$ 为具有经典状态集合 $\Sigma$ 和 $\Gamma$ 的经典寄存器，定义概率向量 $p \in \mathcal{P}(\Sigma)$ 为

$$p(a) = \text{Tr}(\eta(a)) \quad (5.248)$$

对于所有的 $a \in \Sigma$。同时定义概率向量 $q_0, q_1 \in \mathcal{P}(\Sigma \times \Gamma)$，表示对偶 $(X, Z)$ 的概率态：

$$q_0(a, b) = \langle \mu_0(b), \eta(a) \rangle \quad \text{和} \quad q_1(a, b) = \langle \mu_1(b), \eta(a) \rangle \quad (5.249)$$

由于相对熵函数的联合凸性，成立：

$$\begin{aligned} I_{\lambda\mu_0+(1-\lambda)\mu_1}(\eta) &= D(\lambda q_0 + (1-\lambda)q_1 \parallel p \otimes (\lambda q_0[Z] + (1-\lambda)q_1[Z])) \\ &\leq \lambda D(q_0 \parallel p \otimes q_0[Z]) + (1-\lambda) D(q_1 \parallel p \otimes q_1[Z]) \\ &= \lambda I_{\mu_0}(\eta) + (1-\lambda) I_{\mu_1}(\eta), \end{aligned} \quad (5.250)$$

如所需。 $\square$

### 定理 5.50
设 $\Sigma$ 为一个字母表， $\mathcal{Y}$ 为一个复欧几里得空间， $\eta : \Sigma \rightarrow \text{Pos}(\mathcal{Y})$ 为一个态集合。存在一个字母表 $\Gamma$ 满足 $|\Gamma| \leq \text{dim}(\mathcal{Y})^2$ 并且存在一个测量 $\mu : \Gamma \rightarrow \text{Pos}(\mathcal{Y})$ 使得 $I_{\mu}(\eta) = I_{\text{acc}}(\eta)$。

**证明.** 设 $v : \Delta \rightarrow \text{Pos}(\mathcal{Y})$ 为一个测量，对于任意选择的字母表 $\Delta$。根据引理 5.49，函数 $\mu \rightarrow I_{\mu}(\eta)$ 在所有形式为 $\mu : \Delta \rightarrow \text{Pos}(\mathcal{Y})$ 的测量集合上是凸的。由于每个形式为这种形式的测量可以写成同一形式的极端测量的凸组合，因此必定存在一个极端测量。根据推论 2.48，假设 $\mu: \Delta \to \text{Pos}(\mathcal{Y})$ 是极端的，则

$$|\{a \in \Delta : \mu(a) \neq 0\}| \leq \text{dim}(\mathcal{Y})^2 \tag{5.251}$$

如果 $\mu$ 被限制在字母表 $\Gamma = \{a \in \Delta : \mu(a) \neq 0\}$，那么 $I_\mu(\eta)$ 的值不会改变。

因此，必须存在一个测量 $\mu : \Gamma \to \text{Pos}(\mathcal{Y})$，对于 $\Gamma$ 满足 $|\Gamma| \leq \text{dim}(\mathcal{Y})^2$，使得 $I_\mu(\eta) \geq I_\nu(\eta)$。由此可知，$I_{\text{acc}}(\eta)$ 等于 $I_\mu(\eta)$ 的最大值，其中 $\mu$ 是具有至多 $\text{dim}(\mathcal{Y})^2$ 个测量结果的所有测量的上确界值。量 $I_\mu(\eta)$ 在重新命名测量结果下是不变的，所以在限制这个上确界到一个单一集合 $\Gamma$ 的测量结果时，不失一般性。

因此，上确界是在一个紧致集合上取的，由此可知存在一个测量 $\mu : \Gamma \to \text{Pos}(\mathcal{Y})$ 使得上确界值得到了实现，从而完成了证明。 $\square$

## 霍列沃信息

再次考虑到 5.48 情景，设 $X$ 是一个经典寄存器，设 $\Sigma$ 是 $X$ 的经典状态集合，设 $Y$ 是一个量子寄存器，设 $\eta : \Sigma \to \text{Pos}(\mathcal{Y})$ 是一个集合。如 2.2.3 节所述，一个关联的经典-量子状态

$$\sigma = \sum_{a \in \Sigma} E_{a,a} \otimes \eta(a) \tag{5.253}$$

对于配对 $(X, Y)$ 和集合 $\eta$，其 Holevo 信息（也称为 Holevo $\chi$-量）表示为 $\chi(\eta)$，定义为寄存器 $X$ 和 $Y$ 之间的量子互信息 $I(X : Y)$ 关于状态 $\sigma$。

在假设集合 $\eta$ 可以写成

$$\eta(a) = p(a) \rho_a \tag{5.254}$$

对于每个 $a \in \Sigma$，概率向量 $p \in \mathcal{P}(\Sigma)$ 和一组状态

$$\{\rho_a : a \in \Sigma\} \subseteq \text{D}(\mathcal{Y}) \tag{5.255}$$

可以通过以下方式计算 $\eta$ 的 Holevo 信息：

$$\begin{aligned} \chi(\eta) &= I(X:Y) \\ &= \text{H}(X) + \text{H}(Y) - \text{H}(X, Y) \\ &= \text{H}(p) + \text{H}\left(\sum_{a \in \Sigma} p(a) \rho_a\right) - \text{H}\left(\sum_{a \in \Sigma} p(a) E_{a,a} \otimes \rho_a\right) \\ &= \text{H}\left(\sum_{a \in \Sigma} p(a) \rho_a\right) - \sum_{a \in \Sigma} p(a) \text{H}(\rho_a) \end{aligned} \tag{5.256}$$

最后一个等式使用了恒等式 (5.95)。或者，可以写成

$$\chi(\eta) = \text{H}\left(\sum_{a \in \Sigma} \eta(a)\right) - \sum_{a \in \Sigma, \eta(a) \neq 0} \text{Tr}(\eta(a)) \text{H}\left(\frac{\eta(a)}{\text{Tr}(\eta(a))}\right), \tag{5.257}$$

或者等价地，

$$\chi(\eta) = \text{H}\left(\sum_{a \in \Sigma} \eta(a)\right) - \sum_{a \in \Sigma} \text{H}(\eta(a)) + \text{H}(p). \tag{5.258}$$

根据冯·诺依曼熵的凹性（定理 5.25），或者根据冯·诺依曼熵的次可加性（命题 5.10），对于每个集合 $\eta$，Holevo 信息 $\chi(\eta)$ 都是非负的。

从直观上讲，Holevo 信息可以这样解释。当寄存器对 $(X, Y)$ 处于经典-量子状态 $\sigma$ 时，如果只考虑寄存器 $Y$，它的冯·诺依曼熵为

$$\text{H}(Y) = \text{H}\left(\sum_{a \in \Sigma} p(a) \rho_a\right). \tag{5.259}$$

如果我们得知了 $X$ 的经典状态 $a \in \Sigma$，那么从这个角度来看，$Y$ 的冯·诺依曼熵下降到了 $\text{H}(\rho_a)$。Holevo 信息 $\chi(\eta)$ 因此可以被视为表示当人们了解 $X$ 的经典状态时，预期的 $Y$ 的冯·诺依曼熵的平均减少。

一般来说，不能说 Holevo 信息是凸的，但以下命题提供了两个条件，在这些条件下它是凸的。证明类似于引理 5.49 的证明。

### 命题 5.51
设 $\mathcal{Y}$ 是一个复欧几里得空间，设 $\Sigma$ 是一个字母表，设 $\eta_0 : \Sigma \to \text{Pos}(\mathcal{Y})$ 和 $\eta_1 : \Sigma \to \text{Pos}(\mathcal{Y})$ 是状态集合。进一步假设至少满足以下两个条件之一：

- 1. 集合 $\eta_0$ 和 $\eta_1$ 具有相同的平均状态：
$$\sum_{a \in \Sigma} \eta_0(a) = \rho = \sum_{a \in \Sigma} \eta_1(a), \tag{5.260}$$
对于某个选择的 $\rho \in \text{D}(\mathcal{Y})$。

- 2. 集合 $\eta_0$ 和 $\eta_1$ 产生可能不同状态的等概率分布：
$$\text{Tr}(\eta_0(a)) = p(a) = \text{Tr}(\eta_1(a)) \tag{5.261}$$
对于每个元素 $a \in \Sigma$，存在一个概率向量 $p \in \mathcal{P}(\Sigma)$。

那么：
$$\chi(\lambda \eta_0 + (1 - \lambda) \eta_1) \leq \lambda \chi(\eta_0) + (1 - \lambda) \chi(\eta_1). \tag{5.262}$$

**证明**：令 $\mathcal{X} = \mathbb{C}^{\Sigma}$，令 $X$ 和 $Y$ 为对应的寄存器，定义经典-量子态 $\sigma_0, \sigma_1 \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 为

$$\sigma_0 = \sum_{a \in \Sigma} E_{a,a} \otimes \eta_0(a) \quad \text{和} \quad \sigma_1 = \sum_{a \in \Sigma} E_{a,a} \otimes \eta_1(a). \tag{5.263}$$

对于给定的 $\lambda \in [0, 1]$，定义 $\sigma = \lambda \sigma_0 + (1 - \lambda) \sigma_1$。集合 $\eta_0, \eta_1$ 和 $\lambda \eta_0 + (1 - \lambda) \eta_1$ 的霍列沃信息可以表示为：

$$\begin{aligned} \chi(\eta_0) &= \text{D}(\sigma_0 \| \sigma_0[X] \otimes \sigma_0[Y]) \\ \chi(\eta_1) &= \text{D}(\sigma_1 \| \sigma_1[X] \otimes \sigma_1[Y]) \end{aligned} \tag{5.264}$$

和

$$\chi(\lambda \eta_0 + (1 - \lambda) \eta_1) = \text{D}(\sigma \| \sigma[X] \otimes \sigma[Y]). \tag{5.265}$$

在命题陈述的第一个条件下，不等式 (5.262) 等价于

$$\text{D}(\sigma \| \sigma[X] \otimes \rho) \leq \lambda \text{D}(\sigma_0 \| \sigma_0[X] \otimes \rho) + (1 - \lambda) \text{D}(\sigma_1 \| \sigma_1[X] \otimes \rho), \tag{5.266}$$

这是由于量子相对熵的联合凸性（推论 5.36）得到的。在命题陈述的第二个条件下，有 $\sigma_0[X] = \sigma_1[X] = \sigma[X] = \text{Diag}(p)$。通过类似的推理，从第一个条件中交换 $X$ 和 $Y$ 的角色，可以得出证明。

## 霍列沃定理

下一个定理，即霍列沃定理，证明了对于所有态集合，可访问信息都被霍列沃信息上界限制。

### 定理 5.52 (霍列沃定理)
设 $\Sigma$ 为一个字母表，设 $\mathcal{Y}$ 为一个复欧几里得空间，设 $\eta: \Sigma \to \text{Pos}(\mathcal{Y})$ 为一个状态集合。有 $I_{\text{acc}}(\eta) \leq \chi(\eta)$。

**证明**：设 $X$ 为一个具有经典状态集合 $\Sigma$ 的经典寄存器，设 $Y$ 为一个与之相关的复欧几里得空间 $\mathcal{Y}$。定义一个状态 $\sigma \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 为

$$\sigma = \sum_{a \in \Sigma} E_{a,a} \otimes \eta(a), \tag{5.267}$$

假设对 $(X, Y)$ 的配对处于状态 $\sigma$。有

$$\chi(\eta) = \text{D}\left(\sigma \big\| \sigma[X] \otimes \sigma[Y]\right), \tag{5.268}$$

接下来，设 $\Gamma$ 为一个字母表，设 $Z$ 为一个具有经典状态集合 $\Gamma$ 的经典寄存器，设 $\mu: \Gamma \to \text{Pos}(\mathcal{Y})$ 为一个测量。定义一个信道 $\Phi \in \text{C}(\mathcal{Y}, \mathcal{Z})$ 为

$$\Phi(Y) = \sum_{b \in \Gamma} \langle \mu(b), Y \rangle E_{b,b} \tag{5.269}$$

对于所有 $Y \in \text{L}(\mathcal{Y})$，这是与测量 $\mu$ 相关的量子到经典的信道，并考虑 $Y$ 通过 $\Phi$ 转化为 $Z$ 的情况。有

$$(\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \Phi)(\sigma) = \sum_{a \in \Sigma} \sum_{b \in \Gamma} \langle \mu(b), \eta(a) \rangle E_{a,a} \otimes E_{b,b} = \text{Diag}(q), \tag{5.270}$$

对于 $q \in \mathcal{P}(\Sigma \times \Gamma)$，作为概率向量定义为

$$q(a,b) = \langle \mu(b), \eta(a) \rangle \tag{5.271}$$

对于所有的 $a \in \Sigma$ 和 $b \in \Gamma$，由此可得

$$I_\mu(\eta) = \text{D}(q \| q[X] \otimes q[Z]) = \text{D}\left((\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \Phi)(\sigma) \big\| (\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \Phi)(\sigma[X] \otimes \sigma[Y])\right) \tag{5.272}$$

因此，根据定理 5.38，量子相对熵在信道作用下不会增加。由于这个界限对所有测量 $\mu$ 都成立，因此定理成立。 □

对于每个密度算子集合 $\{\rho_a : a \in \Sigma\} \subset \text{D}(\mathcal{Y})$ 和每个概率向量 $p \in \mathcal{P}(\Sigma)$，有

$$\text{H}\left(\sum_{a \in \Sigma} p(a) \rho_a\right) - \sum_{a \in \Sigma} p(a) \text{H}(\rho_a) \le \text{H}\left(\sum_{a \in \Sigma} p(a) \rho_a\right) \le \log(\dim(\mathcal{Y})), \tag{5.273}$$

因此，每个集合 $\eta : \Sigma \to \text{Pos}(\mathcal{Y})$ 的 Holevo 信息都被 $\log(\dim(\mathcal{Y}))$ 上界限制。定理 5.52 的以下推论是这个观察的结果。

### 推论 5.53
让 $\Sigma$ 是一个字母表，让 $\mathcal{Y}$ 是一个复欧几里得空间，让 $\eta : \Sigma \to \text{Pos}(\mathcal{Y})$ 是一个状态集合。成立 $I_{\text{acc}}(\eta) \le \log(\dim(\mathcal{Y}))$。

尽管这确实是定理 5.52 的一个简单推论，但它仍然建立了以下概念上重要的事实：如果两个个体没有先前的相关性或共享资源，并且一个个体向另一个个体发送一个给定维度的量子寄存器，那么通过这个过程传输的经典信息不会超过 $\log(\dim(\mathcal{Y}))$ 比特。

## 量子随机访问码

源编码的一个有趣变体涉及到一个量子随机访问码的概念。这是一种编码方案，其中一系列经典符号被编码成量子态，以便可以获取关于由解码操作执行的符号中的一个的信息，该符号是任意选择的。以下情景提供了这种类型方案的一个抽象。

### 场景 5.54
让 $\Sigma$ 和 $\Gamma$ 是字母表，让 $n$ 是一个正整数，让 $X_1, \dots, X_n$ 是经典寄存器，每个寄存器具有经典状态集 $\Sigma$，让 $Z$ 是一个具有经典状态集 $\Gamma$ 的经典寄存器，让 $Y$ 是一个量子寄存器。还让 $p \in \mathcal{P}(\Sigma)$ 是一个概率向量，让

$$\left\{\rho_{a_1 \dots a_n} : a_1 \dots a_n \in \Sigma^n\right\} \subset \text{D}(\mathcal{Y}) \tag{5.274}$$

是一个由 $\Sigma^n$ 索引的状态集合，让 $\mu_1, \dots, \mu_n : \Gamma \to \text{Pos}(\mathcal{Y})$ 是测量。

爱丽丝获得了寄存器 $X_1, \dots, X_n$，这些寄存器是由一个源独立准备的，其中 $p$ 是每个寄存器的概率状态。她观察到了经典状态 $a_1 \cdots a_n \in \Sigma^n$ 的 $(X_1, \dots, X_n)$，并准备了处于状态 $\rho_{a_1 \cdots a_n}$ 的寄存器 $Y$，然后发送给鲍勃。鲍勃选择他想要的索引 $k \in \{1, \dots, n\}$ 进行测量 $Y$，然后将结果存储在经典寄存器 $Z$ 中。寄存器 $Z$ 的经典状态表示鲍勃获取的关于 $X_k$ 的经典状态的信息。

以下示例描述了这种情况的一个实例，其中爱丽丝以一种使鲍勃能够以相当高的成功概率恢复所选择的编码位的方式将两个经典位编码为一个量子位。

### 例子 5.55
让 $\Sigma = \{0, 1\}$ 表示二进制字母表。对于每个实数 $\theta$，定义一个密度算子 $\sigma(\theta) \in \text{D}(\mathbb{C}^\Sigma)$ 为

$$ \sigma(\theta) = \begin{pmatrix} \cos^2(\theta) & \cos(\theta) \sin(\theta) \\ \cos(\theta) \sin(\theta) & \sin^2(\theta) \end{pmatrix}, \tag{5.275} $$

并观察到这些算子都是秩为一的投影算子。

Alice 获得了两个经典寄存器 $X_1$ 和 $X_2$，它们都具有经典状态集合 $\Sigma$。假设这些寄存器的概率态是独立且均匀分布的。她将经典状态 $(a_1, a_2) \in \Sigma \times \Sigma$ 到量子态 $\rho_{a_1 a_2} \in \text{D}(\mathbb{C}^{\Sigma})$ 的映射定义为：

| 经典状态 $(a_1, a_2)$ | 量子态 $\rho_{a_1 a_2}$ |
| :--- | :--- |
| (0, 0) | $\rho_{00} = \sigma(\pi/8)$ |
| (1, 0) | $\rho_{10} = \sigma(3\pi/8)$ |
| (0, 1) | $\rho_{01} = \sigma(7\pi/8)$ |
| (1, 1) | $\rho_{11} = \sigma(5\pi/8)$ |

Bob 从 Alice 那里接收到量子比特 $\rho_a$。Bob 决定是否想要了解 $X_1$ 的经典状态 $a_1$ 还是 $X_2$ 的经典状态 $a_2$。如果他想要了解 $a_1$，他将根据测量 $\mu_1$ 进行测量，该测量定义为

$$\mu_1(0) = \sigma(0) \text{ 且 } \mu_1(1) = \sigma(\pi/2). \tag{5.277}$$ 

如果他想学习 $a_2$，他会根据所定义的测量 $\mu_2$ 来测量量子比特

$$\mu_2(0) = \sigma(\pi/4) \text{ 和 } \mu_2(1) = \sigma(3\pi/4). \tag{5.278}$$

使用公式

$$\langle\sigma(\phi), \sigma(\theta)\rangle = \cos^2(\phi - \theta), \quad (5.279)$$

通过案例分析可以得出结论，如果Bob测量 $\rho_{a_k}$ 与 $\mu_k$，他将以概率

$$\cos^2(\pi/8) \approx 0.85 \quad (5.280)$$

在所有情况下获得测量结果 $a_k$。

考虑到情景 5.54，可以根据给定的正整数 $n$ 和概率向量 $p \in \mathcal{P}(\Sigma)$ 来定义一个量子随机访问码，其中包括两个对象：第一个是密度算子的集合

$$\{\rho_{a_1 \cdots a_n} : a_1 \cdots a_n \in \Sigma^n\} \subseteq \mathrm{D}(\mathcal{Y}) \quad (5.281)$$

表示可能序列 $a_1 \cdots a_n \in \Sigma^n$ 的编码，第二个是测量序列

$$\mu_1, \dots, \mu_n : \Gamma \to \mathrm{Pos}(\mathcal{Y}) \quad (5.282)$$

这些揭示了关于初始寄存器之一 $X_1, \dots, X_n$ 的信息。

这样的量子随机访问码所揭示的信息量可以用向量 $(\alpha_1, \dots, \alpha_n)$ 表示，其中 $\alpha_k$ 表示在执行测量 $\mu_k$ 并将该测量结果存储在 $Z$ 中的情况下，$X_k$ 和 $Z$ 之间的互信息。向量 $(\alpha_1, \dots, \alpha_n)$ 可以更精确地定义如下。

首先，定义一个集合 $\eta : \Sigma^n \to \mathrm{Pos}(\mathcal{Y})$ 为

$$\eta(a_1 \cdots a_n) = p(a_1) \cdots p(a_n) \rho_{a_1 \cdots a_n} \quad (5.283)$$

对于每个 $a_1 \cdots a_n \in \Sigma^n$。然后，对于每个 $k \in \{1, \dots, n\}$，定义

$$\alpha_k = \mathrm{I}(X_k : Z), \quad (5.284)$$

其中互信息是相对于复合寄存器 $(X_1, \dots, X_n, Z)$ 的概率状态 $q_k \in \mathcal{P}(\Sigma^n \times \Gamma)$ 定义的，该状态由下式给出：

$$q_k(a_1 \cdots a_n, b) = \langle \mu_k(b), \eta(a_1 \cdots a_n) \rangle \quad (5.285)$$

对于每个 $a_1 \cdots a_n \in \Sigma^n$ 和 $b \in \Gamma$。

## Nayak的定理

尽管例子 5.55 表明量子随机访问码在提供比经典编码方案更大优势方面具有潜力，但这是一个错误的印象。以下定理证明了量子随机访问码在其能力方面受到严格限制。

**定理 5.56（Nayak的定理）**。设 $\Sigma$ 为一个字母表，$p \in \mathcal{P}(\Sigma)$ 为一个概率向量，$n$ 为一个正整数。还设 $\mathcal{Y}$ 为一个复欧几里得空间，$\Gamma$ 为一个字母表，且设

$$\{ \rho_{a_1 \dots a_n} : a_1 \dots a_n \in \Sigma^n \} \subset \mathrm{D}(\mathcal{Y}) \text{ 且 } \mu_1, \dots, \mu_n : \Gamma \to \mathrm{Pos}(\mathcal{Y}) \quad (5.286)$$

对于概率分布 $p$，如果 $(\alpha_1, \dots, \alpha_n)$ 是表示此代码揭示的信息量的向量（按上述方式定义），则必须成立

$$\sum_{k=1}^n \alpha_k \le \chi(\eta) \quad (5.287)$$

其中 $\eta : \Sigma^n \to \mathrm{Pos}(\mathcal{Y})$ 是由下式定义的集合：

$$\eta(a_1 \dots a_n) = p(a_1) \dots p(a_n) \rho_{a_1 \dots a_n} \quad (5.288)$$

对于每个 $a_1 \dots a_n \in \Sigma^n$。

**证明**。让 $X_1, \dots, X_n$ 是具有经典状态集 $\Sigma$ 的经典寄存器，让 $Y$ 是一个与之关联的复欧几里得空间为 $\mathcal{Y}$（如在情景 5.54 中所示）。让

$$\sigma = \sum_{a_1 \dots a_n \in \Sigma^n} p(a_1) \dots p(a_n) E_{a_1, a_1} \otimes \dots \otimes E_{a_n, a_n} \otimes \rho_{a_1 \dots a_n} \quad (5.289)$$

设为对应于集合 $\eta$ 的复合寄存器 $(X_1, \dots, X_n, Y)$ 的经典-量子态。关于态 $\sigma$，有

$$\mathrm{I}(X_1, \dots, X_n : Y) = \chi(\eta) \text{。} \quad (5.290)$$

现在，下式成立：

$$\begin{aligned} \mathrm{I}(X_1, \dots, X_n : Y) &= \mathrm{I}(X_n : Y) + \mathrm{I}(X_1, \dots, X_{n-1} : X_n, Y) - \mathrm{I}(X_1, \dots, X_{n-1} : X_n) \end{aligned} \quad (5.291)$$

这个等式（等价于量子互信息的链式法则）不依赖于这些寄存器的状态，并且可以通过展开量子互信息的定义来验证。在特定情况下，对于态 $\sigma$，有

$$I(X_1, \dots, X_{n-1} : X_n) = 0, \quad (5.292)$$

因为寄存器 $X_1, \dots, X_n$ 对于这个状态是独立的。因此，

$$\begin{aligned} I(X_1, \dots, X_n : Y) &= I(X_n : Y) + I(X_1, \dots, X_{n-1} : X_n, Y) \\ &\geq I(X_n : Y) + I(X_1, \dots, X_{n-1} : Y), \end{aligned} \quad (5.293)$$

其中不等式由推论 5.53 成立。通过递归应用这个不等式，可以得到

$$I(X_1, \dots, X_n : Y) \geq \sum_{k=1}^n I(X_k : Y). \quad (5.294)$$

最后，可以观察到 $\alpha_k \leq I(X_k : Y)$ 对于每个 $k \in \{1, \dots, n\}$ 成立，这是由 Holevo 定理（定理 5.52）的推论得出的。因此，

$$\sum_{k=1}^n \alpha_k \leq I(X_1, \dots, X_n : Y) = \chi(\eta), \quad (5.295)$$

如所需。 $\square$

一种有趣的量子随机访问码类型中，$\Sigma$ 和 $\Gamma$ 等于二进制字母表，并且目标是使寄存器 $Z$ 的经典状态与测量的任何索引 $k \in \{1, \dots, n\}$ 的 $X_k$ 相符。定理 5.56 对这类方案有着强限制。下面的引理是 Fano 不等式的一个特例，对于分析这个特殊情况很有用。

**引理 5.57**。设 $X$ 和 $Y$ 是共享相同经典状态集 $\Sigma = \{0, 1\}$ 的经典寄存器，并假设对于概率状态 $q \in \mathcal{P}(\Sigma \times \Sigma)$ 有 $q[X](0) = q[X](1) = 1/2$ 和

$$q(0, 0) + q(1, 1) = \lambda \quad (5.296)$$

对于 $\lambda \in [0, 1]$。（换句话说，$X$ 的状态是均匀分布的，$Y$ 和 $X$ 以概率 $\lambda$ 一致。）有 $I(X:Y) \geq 1 - H(\lambda, 1 - \lambda)$。

**证明**。定义 $Z$ 为具有经典状态集 $\Sigma$ 的经典寄存器，并且让 $p \in \mathcal{P}(\Sigma \times \Sigma \times \Sigma)$ 为定义的概率向量：

$$p(a, b, c) = \begin{cases} q(a, b) & \text{if } c = a \oplus b \\ 0 & \text{否则,} \end{cases} \quad (5.297)$$

其中 $a \oplus b$ 表示二进制值 $a$ 和 $b$ 的异或。换句话说，$p$ 描述了 $(X, Y, Z)$ 的概率状态，其中 $(X, Y)$ 按照 $q$ 分布，$Z$ 设置为 $X$ 和 $Y$ 的异或。关于这个状态，有

$$H(Z) = H(\lambda, 1 - \lambda). \quad (5.298)$$

此外，有

$$H(X|Y) = H(Z|Y), \quad (5.299)$$

因为 $X$ 和 $Z$ 的经典状态对于每个固定的 $Y$ 的经典状态是唯一确定的。最后，根据香农熵的次可加性（命题 5.10），有

$$H(Z|Y) \le H(Z). \quad (5.300)$$

因此，

$$\begin{aligned} I(X : Y) &= H(X) - H(X|Y) = 1 - H(Z|Y) \\ &\ge 1 - H(Z) = 1 - H(\lambda, 1 - \lambda), \end{aligned} \quad (5.301)$$

如所需。 $\square$

## 推论 5.58

让 $\Sigma = \{0, 1\}$ 表示二进制字母表，让 $n$ 是一个正整数，让 $\mathcal{Y}$ 是一个复欧几里得空间，让 $\lambda \in [1/2, 1]$ 是一个实数。

同时让

$$\{\rho_{a_1 \dots a_n} : a_1 \dots a_n \in \Sigma^n\} \subset \mathrm{D}(\mathcal{Y}) \quad (5.302)$$

成为密度算子的集合，并且让

$$\mu_1, \dots, \mu_n : \Sigma \to \mathrm{Pos}(\mathcal{Y}) \quad (5.303)$$

成为测量。如果满足以下条件：

$$\langle \mu_k(a_k), \rho_{a_1 \dots a_n} \rangle \ge \lambda \quad (5.304)$$

对于任意选择的 $a_1 \dots a_n \in \Sigma^n$，那么

$$\log(\dim(\mathcal{Y})) \ge (1 - H(\lambda, 1 - \lambda))n. \quad (5.305)$$

**证明**。令 $p \in \mathcal{P}(\Sigma)$ 为均匀分布，并定义一个集合 $\eta : \Sigma^n \to \mathrm{Pos}(\mathcal{Y})$ 为

$$\eta(a_1 \cdots a_n) = p(a_1) \cdots p(a_n) \rho_{a_1\cdots a_n} = \frac{1}{2^n} \rho_{a_1\cdots a_n} \quad (5.306)$$

对于每个字符串 $a_1 \cdots a_n \in \Sigma^n$。让 $(\alpha_1, \dots, \alpha_n)$ 表示由量子随机访问码定义的信息量。

通过结合引理 5.57 和事实 $H(\alpha, 1-\alpha)$ 是在区间 $[1/2, 1]$ 上的递减函数，因此

$$\alpha_k \geq 1 - H(\lambda, 1 - \lambda) \quad (5.307)$$

对于每个 $k \in \{1, \dots, n\}$。因此，根据定理 5.56，成立

$$\chi(\eta) \geq (1 - H(\lambda, 1 - \lambda)) n. \quad (5.308)$$

由于 $\eta$ 的 Holevo 信息上界为 $\log(\dim(\mathcal{Y}))$，证明完成。 $\square$

因此，在考虑的特殊类型的随机访问码下，编码长度为 $n$ 的二进制字符串所需的量子比特数与 $n$ 成线性比例，比例常数随着误差容忍度的减小趋于 1。

## 5.4 练习题

5.1. 设 $X$、$Y$ 和 $Z$ 为寄存器。证明以下不等式对于所有状态 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y} \otimes \mathcal{Z})$ 成立：
- (a) $\mathrm{I}(X, Y : Z) + \mathrm{I}(Y : Z) \geq \mathrm{I}(X : Z)$。
- (b) $\mathrm{H}(X, Y | Z) + \mathrm{H}(Y | Z) \geq \mathrm{H}(X | Z) - 2 \mathrm{H}(Z)$。

5.2. 让 $X$、$Y$ 和 $Z$ 为寄存器。
- (a) 证明对于这些寄存器的每个状态 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y} \otimes \mathcal{Z})$，都成立
$$\mathrm{I} (X, Y : Z) \leq \mathrm{I} (Y : X, Z) + 2 \mathrm{H} (X) \text{。} \quad (5.309)$$
- (b) 让 $\Sigma$ 为 $X$ 的经典状态集，让
$$\{\sigma_a : a \in \Sigma\} \subseteq \mathrm{D}(\mathcal{Y} \otimes \mathcal{Z}) \quad (5.310)$$
为密度算子的集合，让 $p \in \mathcal{P}(\Sigma)$ 为概率向量，并且让
$$\rho = \sum_{a \in \Sigma} p(a) E_{a, a} \otimes \sigma_a \quad (5.311)$$
为 $(X, Y, Z)$ 的状态。证明对于状态 $\rho$，有
$$\mathrm{I}(X : Y : Z) \le \mathrm{I}(Y : X, Z) + \mathrm{H}(X) \text{。} \quad (5.312)$$

5.3. 让 $\Sigma$ 是一个字母表，让 $X$，$Y$ 和 $Z$ 是复欧几里得空间，让 $\rho \in \mathrm{D}(X \otimes Z)$ 是一个密度算子，让 $p \in \mathcal{P}(\Sigma)$ 是一个概率向量，并且让
$$\{\Phi_a : a \in \Sigma\} \subseteq \mathrm{C}(X, Y)$$
是一组信道。定义一个集合 $\eta : \Sigma \to \mathrm{Pos}(\mathcal{Y} \otimes \mathcal{Z})$ 为
$$\eta(a) = p(a) (\Phi_a \otimes 1_{\mathrm{L}(Z)})(\rho) \quad (5.314)$$
对于每个 $a \in \Sigma$。证明
$$\chi(\eta) \le \mathrm{H}\left( \sum_{a \in \Sigma} p(a) \Phi_a (\mathrm{Tr}_Z(\rho)) \right) + \sum_{a \in \Sigma} p(a) \mathrm{H}(\Phi_a (\mathrm{Tr}_Z(\rho))) \text{。} \quad (5.315)$$

5.4. 让 $\Sigma$ 是一个字母表，让 $X$ 和 $Y$ 是复欧几里得空间。同时让 $\Phi \in \mathrm{C}(X, Y)$ 是一个信道，让 $\eta : \Sigma \to \mathrm{Pos}(X)$ 是一个集合，并定义一个集合 $(\Phi(\eta)) : \Sigma \to \mathrm{Pos}(Y)$ 为
$$(\Phi(\eta))(a) = \Phi(\eta(a)) \quad (5.316)$$
对于每个 $a \in \Sigma$，证明
$$\chi(\Phi(\eta)) \le \chi(\eta) \text{。} \quad (5.317)$$

5.5. 设 $X$ 和 $Y$ 为寄存器，$\rho_0, \rho_1 \in \mathrm{D}(X \otimes Y)$ 为这些寄存器的状态。证明，对于任意选择的 $\lambda \in [0, 1]$，都有
$$\begin{aligned} & \mathrm{H}(\lambda \rho_0 + (1 - \lambda) \rho_1) - \mathrm{H}(\lambda \rho_0[Y] + (1 - \lambda) \rho_1[Y]) \\ & \ge \lambda (\mathrm{H}(\rho_0) - \mathrm{H}(\rho_0[Y])) + (1 - \lambda) (\mathrm{H}(\rho_1) - \mathrm{H}(\rho_1[Y])) \text{。} \end{aligned} \quad (5.318)$$
(或者等价地，证明给定这些寄存器的状态时，$X$ 给定 $Y$ 的条件冯·诺依曼熵是一个凹函数。)

5.6. 设 X 和 Y 为寄存器， $\rho \in \mathcal{D}(\mathcal{X} \otimes \mathcal{Y})$ 为这些寄存器的状态，满足

$$\rho = \sum_{a \in \Sigma} p(a) \sigma_a \otimes \tilde{\zeta}_a,$$

对于某个字母表 $\Sigma$ 的选择，概率向量 $p \in \mathcal{P}(\Sigma)$，以及两个状态集合 $\{\sigma_a : a \in \Sigma\} \subseteq \mathrm{D}(\mathcal{X})$ 和 $\{\tilde{\zeta}_a : a \in \Sigma\} \subseteq \mathrm{D}(\mathcal{Y})$。

- (a) 证明对于状态 $\rho$, 有 $\mathrm{I}(\mathrm{X} : \mathrm{Y}) \le \mathrm{H}(p)$。
- (b) 证明
$$\mathrm{H}(\rho) \ge \sum_{a \in \Sigma} p(a) \mathrm{H}(\sigma_a) + \mathrm{H}\left(\sum_{a \in \Sigma} p(a) \tilde{\zeta}_a\right). \quad (5.319)$$

## 5.5 参考文献备注

香农熵函数是在香农1948年的论文 [191] 中定义的，通常被认为代表了信息论的诞生。

在那篇论文中，证明了几个基本事实，包括香农的源编码定理（其中定理5.43是一个变种）和香农的信道编码定理。香农在同一篇论文中还定义了条件熵，考虑了互信息（虽然没有用这个名字），并证明了现在以他的名字命名的熵函数是概率向量的唯一函数，除了归一化之外，满足一些衡量信息和不确定性的简单公理。香农在他1948年的论文中观察到他的熵函数与统计力学中的熵概念的形式相似，并且后来引用冯·诺依曼的建议使用了“熵”这个名字 [203]。几位研究人员考虑了这些不同概念之间的更深入的联系（例如，参见 Jaynes [176]）。

相对熵函数由 Kullback 和 Leibler 在 1951 年 [139] 定义。定理 5.16 是由 Audenaert [17] 提出的。Pinsker 的一个变种不等式（定理 5.17，但具有较小的常数因子）由 Pinsker [173] 证明，并在之后被其他人，包括 Csiszár 和 Kullback，进一步改进。关于经典信息理论的更多信息可以在该领域的书籍中找到，包括 Ash [15] 和 Cover 和 Thomas [53] 的书籍，以及其他许多书籍。

冯·诺伊曼熵首先由冯·诺伊曼在 1927 年的一篇论文 [213] 中定义，然后在他 1932 年的书籍 [217] 中进行了更详细的研究，这两种情况都是在量子统计力学的背景下进行的。尽管 Shannon 据报道与冯·诺伊曼讨论了 Shannon 熵，但没有已知的证据表明冯·诺伊曼曾经考虑过冯·诺伊曼熵函数的信息论方面。

量子相对熵是由 Umegaki [211] 在 1962 年定义的。Klein 不等式的一个事实（如命题 5.24 所述）可以通过 Klein [131] 多年前证明。定理 5.27 由 Araki 和 Lieb [12] 证明，他们还在同一篇论文中介绍了纯化方法。Fannes-Audenaert 不等式的一个较弱版本（定理 5.28）由 Fannes [71] 证明，并且后来被 Audenaert [17] 加强（通过将其归约到定理 5.16 中陈述的经典结果，该结果也在同一篇论文中证明）。

Lieb 的凹性定理由 Lieb [146] 在 1973 年证明。定理 5.32 所代表的这个定理的精确表述归功于 Ando [10]。这个定理有多个证明方法；本书中提出的证明是根据 Simon [193] 书中的一个证明方法进行改编的，其中还借鉴了 Ando 在 [10] 中的简化方法。Simon 将他的证明的核心思想归功于 Uhlmann [210]。冯·诺伊曼熵的强次可加性首先由 Lanford 和 Robinson [143] 猜想，并由 Lieb 和 Ruskai [147] 使用 Lieb 的凹性定理证明。量子相对熵的联合凸性由 Lindblad [148] 证明，也是通过使用 Lieb 的凹性定理。量子 Pinsker 不等式（定理 5.41）出现在 Hiai，Ohya 和 Tsukada [102] 的一篇论文中，并且可以作为 Uhlmann [210] 的一个更一般定理的特例得到。

定理 5.47 是由 Schumacher [185] 在 1995 年证明的。Holevo [105] 在 1973 年证明了他的同名定理（定理 5.52），通过了与本章不同的证明方法 —— Holevo 的证明没有使用 von Neumann 熵的强次可加性或 Lieb 的凹性定理。

量子随机访问码是由 Ambainis，Nayak，Ta-Shma 和 Vazirani [8] 提出的；他们证明了对量子随机访问码的某种较弱限制，而 Corollary 5.58 所建立的限制更强，后来不久由 Nayak [162] 证明。（之前引用的两篇论文出现在会议论文集中，并作为一篇期刊论文 [9] 进行了整合。）Nayak 的定理，如定理 5.56 所述，是从与 Nayak 的博士论文 [161] 中出现的一个密切相关的定理的证明中得出的。

## 第六章：二分纠缠

纠缠是量子信息理论中的一个基本概念，被许多人认为是区分量子系统与经典对应物的一个典型特征。简单来说，当一个寄存器集合 $X_1, \dots, X_n$ 的状态不可能用经典术语来描述存在于寄存器之间的相关性时，称其为纠缠状态。当可以用经典术语来描述这些相关性时，寄存器被称为处于可分离状态。因此，两个或多个寄存器之间的纠缠等同于它们状态的不可分离性。

本章介绍与二分纠缠相关的概念，考虑了仅涉及两个寄存器（或两个寄存器集合）之间的相关性。将讨论适用于状态、通道和测量的可分离性属性；纠缠操作和量化的方面；以及与纠缠相关的操作现象，包括传送、密集编码和分离系统上的非经典相关性。

## 6.1 可分性

本节介绍了可适用于双分系统上的状态、通道和测量的可分性概念。可以定义这个概念的多分系统变体，但本书只考虑双分可分性。

### 6.1.1 可分算子和态

对于作用于双分张量积空间的算子，可分性属性定义如下。

**定义 6.1.** 对于任意复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，集合 $\text{Sep}(\mathcal{X} : \mathcal{Y})$ 被定义为包含所有正半定算子 $R \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 的集合，其中存在一个字母表 $\Sigma$ 和两个正半定算子集合，
$$\{P_a : a \in \Sigma\} \subset \text{Pos}(\mathcal{X}) \quad \text{and} \quad \{Q_a : a \in \Sigma\} \subset \text{Pos}(\mathcal{Y}), \quad (6.1)$$
使得
$$R = \sum_{a \in \Sigma} P_a \otimes Q_a. \quad (6.2)$$
集合 $\text{Sep}(\mathcal{X} : \mathcal{Y})$ 的元素被称为可分离算子。

**注 6.2.** 正如前面的定义所反映的那样，可分离性是根据给定算子的底层复欧几里得空间的特定张量积结构来定义的。因此，当使用可分离算子这个术语时，必须明确这个张量积结构（如果它不是隐含的）。例如，一个算子 $R \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y} \otimes \mathcal{Z})$ 可能是 $\text{Sep}(\mathcal{X} : \mathcal{Y} \otimes \mathcal{Z})$ 的元素，但不是 $\text{Sep}(\mathcal{X} \otimes \mathcal{Y} : \mathcal{Z})$ 的元素。

通过将上述定义限制为密度算子，可以得到可分离态的定义。

**定义 6.3.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间。定义
$$\text{SepD}(\mathcal{X} : \mathcal{Y}) = \text{Sep}(\mathcal{X} : \mathcal{Y}) \cap \text{D}(\mathcal{X} \otimes \mathcal{Y}). \quad (6.3)$$
集合 $\text{SepD}(\mathcal{X} : \mathcal{Y})$ 的元素被称为可分离态（或可分离密度算子）。

### 可分离算子和态的凸性质

集合 $\text{Sep}(\mathcal{X} : \mathcal{Y})$ 和 $\text{SepD}(\mathcal{X} : \mathcal{Y})$ 具有与凸性相关的各种性质，现在将观察其中的一些。

**命题 6.4.** 对于任意复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，集合 $\text{SepD}(\mathcal{X} : \mathcal{Y})$ 是凸的，而集合 $\text{Sep}(\mathcal{X} : \mathcal{Y})$ 是一个凸锥。

**证明：** 首先证明 $\text{Sep}(\mathcal{X} : \mathcal{Y})$ 是一个凸锥。只需证明 $\text{Sep}(\mathcal{X} : \mathcal{Y})$ 对于任何非负实数的加法和乘法也是封闭的。为此，假设 $R_0, R_1 \in \text{Sep}(\mathcal{X} : \mathcal{Y})$ 是可分离算子，$\lambda \ge 0$ 是非负实数。可以写成
$$R_0 = \sum_{a \in \Sigma_0} P_a \otimes Q_a \quad \text{和} \quad R_1 = \sum_{a \in \Sigma_1} P_a \otimes Q_a \quad (6.4)$$
对于不相交的字母表 $\Sigma_0$ 和 $\Sigma_1$，其中
$$\{P_a : a \in \Sigma_0 \cup \Sigma_1\} \subset \text{Pos}(\mathcal{X}) \quad \text{和} \quad \{Q_a : a \in \Sigma_0 \cup \Sigma_1\} \subset \text{Pos}(\mathcal{Y}) \quad (6.5)$$
是一组正半定算子。有
$$R_0 + R_1 = \sum_{a \in \Sigma_0 \cup \Sigma_1} P_a \otimes Q_a, \quad (6.6)$$
因此 $R_0 + R_1 \in \text{Sep}(\mathcal{X} : \mathcal{Y})$。此外，它还满足
$$\lambda R_0 = \sum_{a \in \Sigma_0} (\lambda P_a) \otimes Q_a. \quad (6.7)$$
对于每个正半定算子 $P \in \text{Pos}(\mathcal{X})$，有 $\lambda P \in \text{Sep}(\mathcal{X} : \mathcal{Y})$。

$\text{SepD}(\mathcal{X} : \mathcal{Y})$ 是凸集的事实来自于它等于两个凸集的交集，$\text{Sep}(\mathcal{X} : \mathcal{Y})$ 和 $\text{D}(\mathcal{X} \otimes \mathcal{Y})$。下一个命题与前一个命题结合起来，暗示了 $\text{Sep}(\mathcal{X} : \mathcal{Y})$ 等于由 $\text{SepD}(\mathcal{X} : \mathcal{Y})$ 生成的锥体。 $\square$

**命题 6.5.** 设 $\mathcal{Z}$ 是一个复欧几里得空间，$\mathcal{A} \subseteq \text{Pos}(\mathcal{Z})$ 是一个锥体，假设 $\mathcal{B} = \mathcal{A} \cap \text{D}(\mathcal{Z})$ 非空。有
$$\mathcal{A} = \left\{ \lambda \rho : \lambda \ge 0, \rho \in \mathcal{B} \right\} \quad (6.8)$$

**证明：** 为了简洁起见，可以写成
$$\text{cone}(\mathcal{B}) = \left\{ \lambda \rho : \lambda \ge 0, \rho \in \mathcal{B} \right\} \quad (6.9)$$
首先假设 $\rho \in \mathcal{B}$ 且 $\lambda \ge 0$。由于 $\mathcal{B} \subseteq \mathcal{A}$ 且 $\mathcal{A}$ 是一个圆锥，因此 $\lambda \rho \in \mathcal{A}$。因此 $\text{cone}(\mathcal{B}) \subseteq \mathcal{A}$。现在假设 $P \in \mathcal{A}$。如果 $P = 0$，则有 $P = \lambda \rho$，其中 $\lambda = 0$ 且 $\rho \in \mathcal{B}$ 是任意选择的。如果 $P \ne 0$，则考虑密度算子 $\rho = P / \text{Tr}(P)$。由于 $1 / \text{Tr}(P) > 0$ 且 $\mathcal{A}$ 是一个圆锥，因此 $\rho \in \mathcal{A}$ 且 $\rho \in \mathcal{B}$。由于 $P = \lambda \rho$，其中 $\lambda = \text{Tr}(P) > 0$，因此 $\mathcal{A} \subseteq \text{cone}(\mathcal{B})$，这完成了证明。 $\square$

**命题 6.6.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\tilde{\xi} \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 为一个密度算子。以下陈述是等价的：

- 1. $\tilde{\xi} \in \text{SepD}(\mathcal{X} : \mathcal{Y})$。
- 2. 存在一个字母表 $\Sigma$，两个状态集合 $\{\rho_a : a \in \Sigma\} \subseteq \text{D}(\mathcal{X})$ 和 $\{\sigma_a : a \in \Sigma\} \subseteq \text{D}(\mathcal{Y})$，以及一个概率向量 $p \in \mathcal{P}(\Sigma)$，使得
$$\tilde{\xi} = \sum_{a \in \Sigma} p(a) \rho_a \otimes \sigma_a. \quad (6.10)$$
- 3. 存在一个字母表 $\Sigma$，两个单位向量集合 $\{x_a : a \in \Sigma\} \subset \mathcal{X}$ 和 $\{y_a : a \in \Sigma\} \subset \mathcal{Y}$，以及一个概率向量 $p \in \mathcal{P}(\Sigma)$，使得
$$\tilde{\xi} = \sum_{a \in \Sigma} p(a) x_a x_a^* \otimes y_a y_a^*. \quad (6.11)$$

**证明：** 第三个陈述显然蕴含第二个，而且很明显第二个陈述蕴含第一个，因为 $\text{SepD}(\mathcal{X} : \mathcal{Y})$ 是凸的。剩下的证明第一个陈述蕴含第三个。

作为 $\tilde{\xi} \in \text{SepD}(\mathcal{X} : \mathcal{Y})$，可以写作
$$\tilde{\xi} = \sum_{b \in \Gamma} P_b \otimes Q_b \quad (6.12)$$
对于某个字母表 $\Gamma$ 和集合 $\{P_b : b \in \Gamma\} \subseteq \text{Pos}(\mathcal{X})$ 和 $\{Q_b : b \in \Gamma\} \subseteq \text{Pos}(\mathcal{Y})$ 的正半定算子。设 $n = \text{dim}(\mathcal{X})$，设 $m = \text{dim}(\mathcal{Y})$，并考虑这些算子的谱分解如下：
$$P_b = \sum_{j=1}^n \lambda_j(P_b) u_{b,j} u_{b,j}^* \quad \text{和} \quad Q_b = \sum_{k=1}^m \lambda_k(Q_b) v_{b,k} v_{b,k}^* \quad (6.13)$$
对于每个 $b \in \Gamma$。定义 $\Sigma = \Gamma \times \{1, \dots, n\} \times \{1, \dots, m\}$，并定义
$$p((b, j, k)) = \lambda_j(P_b) \lambda_k(Q_b),$$
$$x_{(b, j, k)} = u_{b, j}, \quad (6.14)$$
$$y_{(b, j, k)} = v_{b, k},$$
一个直接的计算揭示了
$$\sum_{a \in \Sigma} p(a) x_{a} x_{a}^{*} \otimes y_{a} y_{a}^{*}=\sum_{b \in \Gamma} P_{b} \otimes Q_{b}=\tilde{\xi} . \quad (6.15)$$
此外，每个值 $p(a)$ 都是非负的，因为
$$\sum_{a \in \Sigma} p(a)=\operatorname{Tr}(\tilde{\xi})=1, \quad (6.16)$$
由此可知，$p$ 是一个概率向量。因此，已经证明了陈述 1 蕴含陈述 3。 $\square$

根据前一个命题中第一和第二陈述的等价性，给定一个可分离态 $\tilde{\xi} \in \operatorname{SepD}(\mathcal{X}: \mathcal{Y})$ 表示了一对寄存器 $(X, Y)$ 上独立量子态的经典概率分布；从这个意义上说，寄存器 $X$ 和 $Y$ 的可能态，在被单独考虑时，是经典相关的。

对于一个可分离态 $\tilde{\xi} \in \operatorname{SepD}(\mathcal{X}: \mathcal{Y})$，表达式 (6.11) 通常是不唯一的——可能有许多不等价的方式可以用来表示 $\tilde{\xi}$ 这种形式。重要的是要注意，这种形式的表达式不能直接从 $\tilde{\xi}$ 的谱分解中获得。实际上，对于某些选择的 $\tilde{\xi} \in \operatorname{SepD}(\mathcal{X}: \mathcal{Y})$，可能成立的是，$\tilde{\xi}$ 的每个形式为 (6.11) 的表达式都要求 $\Sigma$ 的基数严格大于 $\operatorname{rank}(\tilde{\xi})$。

然而，可以从 Carathéodory 的定理（定理 1.9）中获得一个上界，该上界限制了表达式（6.11）存在所需的字母表 $\Sigma$ 的大小。

**命题 6.7.** 对于复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，设 $\tilde{\xi} \in \operatorname{SepD}(\mathcal{X}: \mathcal{Y})$。存在一个字母表 $\Sigma$，$|\Sigma| \leq \operatorname{rank}(\tilde{\xi})^{2}$，以及两个单位向量集合 $\{x_{a}: a \in \Sigma\} \subset \mathcal{X}$ 和 $\{y_{a}: a \in \Sigma\} \subset \mathcal{Y}$，以及一个概率向量 $p \in \mathcal{P}(\Sigma)$ 使得
$$\tilde{\xi}=\sum_{a \in \Sigma} p(a) x_{a} x_{a}^{*} \otimes y_{a} y_{a}^{*} . \quad (6.17)$$

**证明：** 根据命题 6.6，有
$$\operatorname{SepD}(\mathcal{X}: \mathcal{Y})=\operatorname{conv}\left\{x x^{*} \otimes y y^{*}: x \in \mathcal{S}(\mathcal{X}), y \in \mathcal{S}(\mathcal{Y})\right\}, \quad (6.18)$$
由此可得 $\tilde{\xi}$ 包含在集合中
$$\text{conv}\left\{x x^{*} \otimes y y^{*}: x \in \mathcal{S}(\mathcal{X}), y \in \mathcal{S}(\mathcal{Y}), \operatorname{im}(x x^{*} \otimes y y^{*}) \subseteq \operatorname{im}(\tilde{\xi})\right\} . \quad (6.19)$$

每个密度算子 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y})$ 满足 $\operatorname{im}(\rho) \subseteq \operatorname{im}(\xi)$ 都包含在实仿射子空间中

$$\left\{H \in \operatorname{Herm}(\mathcal{X} \otimes \mathcal{Y}): \operatorname{im}(H) \subseteq \operatorname{im}(\xi), \operatorname{Tr}(H)=1\right\} \tag{6.20}$$

其维度为 $\operatorname{rank}(\xi)^2-1$，因此命题直接由 Carathéodory 定理得出。 $\square$

通过将前一个命题与命题 6.5 结合起来，可以得到以下推论。

## 推论 6.8
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$R \in \operatorname{Sep}(\mathcal{X} : \mathcal{Y})$ 为非零算子。存在一个字母表 $\Sigma$，使得 $|\Sigma| \le \operatorname{rank}(R)^2$，以及两个向量集合 $\{x_a : a \in \Sigma\} \subset \mathcal{X}$ 和 $\{y_a : a \in \Sigma\} \subset \mathcal{Y}$，满足

$$R = \sum_{a \in \Sigma} x_a x_a^* \otimes y_a y_a^*. \tag{6.21}$$

在本小节中，关于可分离算子和态的最后一个观察是以下命题，它建立了集合 $\operatorname{Sep}(\mathcal{X} : \mathcal{Y})$ 和 $\operatorname{SepD}(\mathcal{X} : \mathcal{Y})$ 的一个基本拓扑性质。

## 命题 6.9
对于任意复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，集合 $\operatorname{SepD}(\mathcal{X} : \mathcal{Y})$ 是紧致的，集合 $\operatorname{Sep}(\mathcal{X} : \mathcal{Y})$ 是闭合的。

**证明。** 单位球 $\mathcal{S}(\mathcal{X})$ 和 $\mathcal{S}(\mathcal{Y})$ 是紧致的，这意味着它们的笛卡尔积 $\mathcal{S}(\mathcal{X}) \times \mathcal{S}(\mathcal{Y})$ 也是紧致的。函数

$$\phi : \mathcal{S}(\mathcal{X}) \times \mathcal{S}(\mathcal{Y}) \to \operatorname{Pos}(\mathcal{X} \otimes \mathcal{Y}) : (x, y) \to x x^* \otimes y y^* \tag{6.22}$$

是连续的，因此集合

$$\phi(\mathcal{S}(\mathcal{X}) \times \mathcal{S}(\mathcal{Y})) = \left\{ x x^* \otimes y y^* : x \in \mathcal{S}(\mathcal{X}), y \in \mathcal{S}(\mathcal{Y}) \right\} \tag{6.23}$$

是紧致的。因为紧致集的凸包必然是紧致的，所以 $\operatorname{SepD}(\mathcal{X} : \mathcal{Y})$ 是紧致的。

由于 $\operatorname{SepD}(\mathcal{X} : \mathcal{Y})$ 是紧致的，并且不包含 0，它生成的锥体必须是闭合的，因此 $\operatorname{Sep}(\mathcal{X} : \mathcal{Y})$ 是闭合的。 $\square$

## Horodecki 准则

下一个定理提供了可分性的另一种表征，证明了算子的可分性与映射的正性性质之间有着密切的联系。

### 定理 6.10 (Horodecki 准则)
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$R \in \operatorname{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 为正半定算子。以下三个陈述等价：

- 1. $R \in \operatorname{Sep}(\mathcal{X} : \mathcal{Y})$。
- 2. 对于每个复欧几里得空间 $\mathcal{Z}$ 和每个正映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Z})$，有
$$\left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(R) \in \operatorname{Pos}(\mathcal{Z} \otimes \mathcal{Y}). \tag{6.24}$$
- 3. 对于每个正且单位映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$，有
$$\left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(R) \in \operatorname{Pos}(\mathcal{Y} \otimes \mathcal{Y}). \tag{6.25}$$

**证明。** 首先假设 $R \in \operatorname{Sep}(\mathcal{X} : \mathcal{Y})$，因此对于某个字母表 $\Sigma$ 和集合 $\{P_a : a \in \Sigma\} \subset \operatorname{Pos}(\mathcal{X})$ 和 $\{Q_a : a \in \Sigma\} \subset \operatorname{Pos}(\mathcal{Y})$，成立：

$$R = \sum_{a \in \Sigma} P_a \otimes Q_a \tag{6.26}$$

对于每个复欧几里得空间 $\mathcal{Z}$ 和每个正映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Z})$，有

$$\left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(R) = \sum_{a \in \Sigma} \Phi(P_a) \otimes Q_a \in \operatorname{Pos}(\mathcal{Z} \otimes \mathcal{Y}), \tag{6.27}$$

由于 $\Phi(P_a)$ 对于每个 $a \in \Sigma$ 都是正半定算子。因此，命题 1 暗示着命题 2。

显然，命题 2 暗示着命题 3。

最后，事实上命题 3 暗示着命题 1 将以反证法证明。为此，假设 $R \in \operatorname{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 不是可分的算子。由于 $\operatorname{Sep}(\mathcal{X} : \mathcal{Y})$ 是实向量空间 $\operatorname{Herm}(\mathcal{X} \otimes \mathcal{Y})$ 中的一个闭凸锥体，超平面分离定理（定理 1.11）暗示必然存在一个厄米算子 $H \in \operatorname{Herm}(\mathcal{X} \otimes \mathcal{Y})$ 使得对于所有 $S \in \operatorname{Sep}(\mathcal{X} : \mathcal{Y})$ 有 $\langle H, S \rangle \ge 0$，但 $\langle H, R \rangle < 0$。

算子 $H$ 将被用来定义一个正的和单位的映射 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$，其中 $(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(R) \notin \operatorname{Pos}(\mathcal{Y} \otimes \mathcal{Y})$。首先，令 $\Psi \in \text{T}(\mathcal{Y}, \mathcal{X})$ 为唯一的映射，使得 $J(\Psi) = H$，选择 $\varepsilon > 0$ 为足够小的正实数，使得不等式 $\langle H, R \rangle + \varepsilon \operatorname{Tr}(R) < 0$ 满足，并定义 $\Xi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为

$$\Xi(X) = \Psi^*(X) + \varepsilon \operatorname{Tr}(X) \mathbb{1}_{\mathcal{Y}} \tag{6.30}$$

对于每个 $X \in \text{L}(\mathcal{X})$。对于任意选择的正半定算子 $P \in \operatorname{Pos}(\mathcal{X})$ 和 $Q \in \operatorname{Pos}(\mathcal{Y})$，有 $P \otimes \overline{Q} \in \operatorname{Sep}(\mathcal{X} : \mathcal{Y})$，因此

$$0 \leq \langle H, P \otimes \overline{Q} \rangle = \langle \overline{P \otimes Q}, J(\Psi) \rangle = \langle P, \Psi(Q) \rangle. \tag{6.32}$$

这个不等式对于每个选择的 $P \in \operatorname{Pos}(\mathcal{X})$ 和 $Q \in \operatorname{Pos}(\mathcal{Y})$ 成立，意味着对于每个选择的 $Q \in \operatorname{Pos}(\mathcal{Y})$，$\Psi(Q) \in \operatorname{Pos}(\mathcal{X})$，因此 $\Psi$ 是一个正映射。根据命题 2.17，$\Psi^*$ 也是一个正映射。对于每个非零的正半定算子 $P \in \operatorname{Pos}(\mathcal{X})$，算子 $\Xi(P)$ 等于一个正半定算子 $\Psi^*(P)$ 加上一个正倍数的单位算子。

现在令 $A = \Xi(\mathbb{1}_{\mathcal{X}})$，它必然是一个正定算子，并定义 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为

$$\Phi(X) = A^{-\frac{1}{2}} \Xi(X) A^{-\frac{1}{2}} \tag{6.33}$$

对于每个 $X \in \operatorname{L}(\mathcal{X})$。剩下的是要验证 $\Phi$ 确实是一个正的且单位的映射，满足上述性质。由于 $\Xi$ 是正的，$\Phi$ 的正性成立，并且有

$$\Phi(\mathbb{1}_{\mathcal{X}}) = A^{-\frac{1}{2}} \Xi(\mathbb{1}_{\mathcal{X}}) A^{-\frac{1}{2}} = A^{-\frac{1}{2}} A A^{-\frac{1}{2}} = \mathbb{1}_{\mathcal{Y}}, \tag{6.34}$$

证明 $\Phi$ 是单位的。最后，通过以下计算可以验证该算子 $(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(R)$ 不是正半定的：

$$\begin{aligned} & \left\langle \operatorname{vec}\left(\sqrt{A}\right) \operatorname{vec}\left(\sqrt{A}\right)^*, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(R) \right\rangle \\ & = \left\langle \operatorname{vec}\left(\mathbb{1}_{\mathcal{Y}}\right) \operatorname{vec}\left(\mathbb{1}_{\mathcal{Y}}\right)^*, (\Xi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(R) \right\rangle \\ & = \langle J(\Xi^*), R \rangle \\ & = \langle J(\Psi) + \varepsilon \mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}}, R \rangle \\ & = \langle H, R \rangle + \varepsilon \operatorname{Tr}(R) \\ & < 0. \end{aligned} \tag{6.35}$$

证明完成。 \hfill $\square$

定理 6.10 的一个直接应用是它提供了一种方法来证明某些正半定算子不可分。下面的例子演示了这种方法对于两类状态的应用，分别称为 Werner 态和各向同性态 (isotropic states)。

### 例子 6.11
设 $\Sigma$ 是一个字母表，$\mathcal{X}$ 和 $\mathcal{Y}$ 是形如 $\mathcal{X} = \mathbb{C}^{\Sigma}$ 和 $\mathcal{Y} = \mathbb{C}^{\Sigma}$ 的复欧几里得空间。交换算子 $W \in \text{L}(\mathcal{X} \otimes \mathcal{Y})$ 是满足以下条件的唯一算子

$$W(x \otimes y) = y \otimes x \tag{6.36}$$

对于所有向量 $x, y \in \mathbb{C}^{\Sigma}$。等价地，这个算子可以表示为

$$W = \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{b,a}. \tag{6.37}$$

算子 $W$ 既是酉算子又是厄米算子，它具有特征值 1 和 $-1$。对应于特征值 1 的特征子空间由正交集合所张成：

$$\left\{ \frac{e_a \otimes e_b + e_b \otimes e_a}{\sqrt{2}} : a, b \in \Sigma, a < b \right\} \cup \{ e_a \otimes e_a : a \in \Sigma \}, \tag{6.38}$$

在这里假设字母表 $\Sigma$ 的总排序已经被确定，而对应于特征值 $-1$ 的特征子空间由正交集合所张成：

$$\left\{ \frac{e_a \otimes e_b - e_b \otimes e_a}{\sqrt{2}} : a, b \in \Sigma, a < b \right\}. \tag{6.39}$$

令 $n = |\Sigma|$，并定义投影算子 $\Delta_0, \Delta_1, \Pi_0, \Pi_1 \in \operatorname{Proj}(\mathcal{X} \otimes \mathcal{Y})$，如下所示：

$$\Delta_0 = \frac{1}{n} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{a,b}, \quad \Pi_0 = \frac{1}{2} \mathbb{1} \otimes \mathbb{1} + \frac{1}{2} W, \tag{6.40}$$
$$\Delta_1 = \mathbb{1} \otimes \mathbb{1} - \Delta_0, \quad \Pi_1 = \mathbb{1} \otimes \mathbb{1} - \Pi_0. \tag{6.41}$$

这些算子确实是投影算子，因为它们是自共轭的并且平方等于自身。或者，我们可以观察到 $\Delta_0 = uu^*$ 是 $\mathcal{X} \otimes \mathcal{Y}$ 的一维子空间的投影，该子空间由单位向量

$$u = \frac{1}{\sqrt{n}} \sum_{a \in \Sigma} e_a \otimes e_a \tag{6.42}$$

张成。$\Delta_1$ 是该子空间的正交补的投影，而 $\Pi_0$ 和 $\Pi_1$ 是分别投影到集合 (6.38) 和 (6.39) 所张成的子空间的投影算子。（$\Pi_0$ 和 $\Pi_1$ 的像也被称为 $\mathbb{C}^\Sigma \otimes \mathbb{C}^\Sigma$ 的对称子空间和反对称子空间，在第 7 章中将更详细地讨论和推广。）其秩满足：

| 算子 | 秩 (Rank) | 算子 | 秩 (Rank) |
| :--- | :--- | :--- | :--- |
| $\Delta_0$ | $1$ | $\Pi_0$ | $\binom{n+1}{2}$ |
| $\Delta_1$ | $n^2 - 1$ | $\Pi_1$ | $\binom{n}{2}$ |

形式为
$$\lambda \Delta_0 + (1 - \lambda) \frac{\Delta_1}{n^2 - 1} \tag{6.44}$$
的状态被称为各向同性态，以及形式为
$$\lambda \frac{\Pi_0}{\binom{n+1}{2}} + (1 - \lambda) \frac{\Pi_1}{\binom{n}{2}} \tag{6.45}$$
的状态被称为 Werner 态（对于 $\lambda \in [0, 1]$ 在两种情况下）。

现在，让 $\mathrm{T} \in \text{T}(\mathcal{X})$ 表示转置映射，定义为 $\mathrm{T}(X) = X^\top$ 对于所有 $X \in \text{L}(\mathcal{X})$。映射 $\mathrm{T}$ 是一个正映射。利用观察到 $(\mathrm{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(\Delta_0) = \frac{1}{n} W$，这可以直接验证，以及 $\mathrm{T}(\mathbb{1}_{\mathcal{X}}) = \mathbb{1}_{\mathcal{X}}$ 和 $\mathrm{T}^{2} = \mathbb{1}_{\text{L}(\mathcal{X})}$，可以得到以下关系：

$$\begin{aligned} (\mathrm{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(\Delta_{0}) &= \frac{1}{n} \Pi_{0} - \frac{1}{n} \Pi_{1}, \tag{6.47} \\ (\mathrm{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(\Delta_{1}) &= \frac{n-1}{n} \Pi_{0} + \frac{n+1}{n} \Pi_{1}, \tag{6.48} \\ (\mathrm{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(\Pi_{0}) &= \frac{n+1}{2} \Delta_{0} + \frac{1}{2} \Delta_{1}, \tag{6.49} \\ (\mathrm{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(\Pi_{1}) &= -\frac{n-1}{2} \Delta_{0} + \frac{1}{2} \Delta_{1}. \tag{6.50} \end{aligned}$$

对于 $\lambda \in [0, 1]$，上述方程暗示：

$$(\mathrm{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}) \left( \lambda \Delta_{0} + (1 - \lambda) \frac{\Delta_{1}}{n^{2} - 1} \right) = \left( \frac{1 + \lambda n}{2} \right) \frac{\Pi_{0}}{\binom{n+1}{2}} + \left( \frac{1 - \lambda n}{2} \right) \frac{\Pi_{1}}{\binom{n}{2}} \tag{6.51}$$

和

$$(\mathrm{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}) \left( \lambda \frac{\Pi_{0}}{\binom{n+1}{2}} + (1 - \lambda) \frac{\Pi_{1}}{\binom{n}{2}} \right) = \left( \frac{2 \lambda - 1}{n} \right) \Delta_{0} + \left( 1 - \frac{2 \lambda - 1}{n} \right) \frac{\Delta_{1}}{n^{2} - 1} \tag{6.52}$$

因此，对于 $\lambda \in (1/n, 1]$，各向同性态 (6.44) 是纠缠的（即不可分离的），而 Werner 态 (6.45) 在 $\lambda \in [0, 1/2)$ 时是纠缠的。$^1$

## 单位算符的可分离邻域

通过 Horodecki 准则（定理 6.10），可以证明存在一个单位算符 $\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}}$ 的邻域，对于任意选择的复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，在该邻域中每个正半定算符都是可分离的。因此，每个足够接近完全混合态的密度算符 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y})$ 都是可分离的。

---
$^1$ 确实成立的是，各向同性态对于 $\lambda \in [0, 1/n]$ 是可分离的，而 Werner 态对于 $\lambda \in [1/2, 1]$ 是可分离的。这些事实在第 7 章中得到证明（参见例子 7.26）。

为了证明这个事实，在下面的定理 6.14 中给出了更精确的表述，将使用以下引理。

### 引理 6.12
设 $\Sigma$ 是一个字母表，设 $\mathcal{X}$ 和 $\mathcal{Y} = \mathbb{C}^{\Sigma}$ 是复欧几里得空间，并设 $\{A_{a,b} : a,b \in \Sigma\} \subset L(\mathcal{X})$ 是一组算子。对于 $A \in L(\mathcal{X} \otimes \mathcal{Y})$，定义算子为
$$A = \sum_{a,b \in \Sigma} A_{a,b} \otimes E_{a,b} \tag{6.53}$$
则有
$$\|A\|^2 \le \sum_{a,b \in \Sigma} \|A_{a,b}\|^2. \tag{6.54}$$

**证明**：对于每个 $a \in \Sigma$，定义一个算子 $B_a \in L(\mathcal{X} \otimes \mathcal{Y})$ 为
$$B_a = \sum_{b \in \Sigma} A_{a,b} \otimes E_{a,b} \tag{6.55}$$
通过展开乘积 $B_a B_a^*$ 并应用三角不等式、张量积下谱范数的乘性，以及谱范数恒等式 (1.172)，可以得到
$$\|B_a B_a^*\| = \left\| \sum_{b \in \Sigma} A_{a,b} A_{a,b}^* \otimes E_{a,a} \right\| \le \sum_{b \in \Sigma} \|A_{a,b} A_{a,b}^* \otimes E_{a,a}\| = \sum_{b \in \Sigma} \|A_{a,b}\|^2. \tag{6.56}$$
有以下关系
$$A^* A = \sum_{a \in \Sigma} B_a^* B_a, \tag{6.57}$$
因此，根据 (6.56) 以及三角不等式和谱范数恒等式，
$$\|A\|^2 = \|A^* A\| \le \sum_{a \in \Sigma} \|B_a^* B_a\| \le \sum_{a,b \in \Sigma} \|A_{a,b}\|^2, \tag{6.58}$$
如所需。 $\square$

此外，还需要以下定理（与定理 3.42 等价）。

### 定理 6.13
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为一个正的和单位的映射。有
$$\|\Phi(X)\| \le \|X\| \tag{6.59}$$
对于每个算子 $X \in L(\mathcal{X})$ 成立。

**证明**：根据 $\Phi$ 是正的和单位的假设，命题 2.17 和定理 2.26 暗示 $\Phi^*$ 是正的和保迹的。对于算子 $X \in \text{L}(\mathcal{X})$ 和 $Y \in \text{L}(\mathcal{Y})$，因此有
$$\begin{aligned} | \langle Y, \Phi(X) \rangle | & = | \langle \Phi^*(Y), X \rangle | \le \| X \| \| \Phi^*(Y) \|_1 \\ & \le \| X \| \| Y \|_1 \| \Phi^* \|_{\infty} = \| X \| \| Y \|_1, \end{aligned} \tag{6.60}$$
其中最后一个等式是根据推论 3.43（对于定理 3.42）得出的。通过对所有满足 $\| Y \|_1 \le 1$ 的算子 $Y \in \text{L}(\mathcal{Y})$ 进行最大化，可以得到对于每个 $X \in \text{L}(\mathcal{X})$，有 $\| \Phi(X) \| \le \| X \|$，这是必要的。 $\square$

## 定理 6.14
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $H \in \text{Herm}(\mathcal{X} \otimes \mathcal{Y})$ 为一个厄米算子，并且假设 $\| H \|_2 \le 1$。则有
$$\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - H \in \text{Sep}(\mathcal{X} : \mathcal{Y}). \tag{6.61}$$

**证明**：设 $\Phi \in \text{T}(\mathcal{X}, \mathcal{Y})$ 为任意选择的正的和单位的映射。设 $\Sigma$ 为字母表，使得 $\mathcal{Y} = \mathbb{C}^{\Sigma}$，并写作
$$H = \sum_{a, b \in \Sigma} H_{a, b} \otimes E_{a, b}. \tag{6.62}$$
有以下关系
$$(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(H) = \sum_{a, b \in \Sigma} \Phi(H_{a, b}) \otimes E_{a, b}, \tag{6.63}$$
因此
$$\begin{aligned} \| (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(H) \|^2 & \le \sum_{a, b \in \Sigma} \| \Phi(H_{a, b}) \|^2 \\ & \le \sum_{a, b \in \Sigma} \| H_{a, b} \|^2 \\ & \le \sum_{a, b \in \Sigma} \| H_{a, b} \|_2^2 = \| H \|_2^2 \le 1. \end{aligned} \tag{6.64}$$
（第一个不等式由引理 6.12 暗示，第二个不等式由定理 6.13 暗示。）$\Phi$ 的正性意味着 $(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(H)$ 是厄米的，因此 $(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(H) \le \mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}}$。由此可得
$$(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - H) = \mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(H) \ge 0. \tag{6.65}$$
因为对于所有正的和单位的映射 $\Phi$，从定理 6.10 可以得出结论 $\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - H$ 是可分离的。 $\square$

## 双分体算子纠缠秩

设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，并考虑所有正半定算子 $R \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$，其中存在一个字母表 $\Sigma$ 和一组算子 $\{X_a : a \in \Sigma\} \subset \text{L}(\mathcal{Y}, \mathcal{X})$，使得
$$R = \sum_{a \in \Sigma} \text{vec}(X_a) \text{vec}(X_a)^* \tag{6.66}$$
对于每个 $a \in \Sigma$，$\text{rank}(X_a) \leq 1$。如果算子 $X \in \text{L}(\mathcal{Y}, \mathcal{X})$ 的秩最多为 1，则存在向量 $u \in \mathcal{X}$ 和 $v \in \mathcal{Y}$，使得 $\text{vec}(X) = u \otimes v$。根据这个观察，可以得出刚刚描述的算子 $R$ 的集合与 $\text{Sep}(\mathcal{X} : \mathcal{Y})$ 相等。

将这个概念推广到任意上界对于算子的秩 $\{X_a : a \in \Sigma\}$ 是有用的，按照以下定义的思路。

**定义 6.15**：设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$r \geq 1$ 为正整数。集合 $\text{Ent}_r(\mathcal{X} : \mathcal{Y})$ 被定义为所有算子的集合 $R \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$，其中存在一个字母表 $\Sigma$ 和一组算子
$$\{X_a : a \in \Sigma\} \subset \text{L}(\mathcal{Y}, \mathcal{X}) \tag{6.67}$$
满足 $\text{rank}(X_a) \leq r$ 对于每个 $a \in \Sigma$ 的情况下，使得
$$R = \sum_{a \in \Sigma} \text{vec}(X_a) \text{vec}(X_a)^*. \tag{6.68}$$
一个元素 $R \in \text{Ent}_r(\mathcal{X} : \mathcal{Y})$ 被称为具有 *entanglement rank* 被限制在 $r$ 之内。对于在 $\mathcal{X}$ 和 $\mathcal{Y}$ 之间的双分割，元素 $R \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 的 entanglement rank 是 $r \geq 1$ 的最小值，使得 $R \in \text{Ent}_r(\mathcal{X} : \mathcal{Y})$。

如上所示，它成立
$$\text{Sep}(\mathcal{X} : \mathcal{Y}) = \text{Ent}_1(\mathcal{X} : \mathcal{Y}), \tag{6.69}$$
并且从定义 6.15 可以立即得出
$$\text{Ent}_{r-1}(\mathcal{X} : \mathcal{Y}) \subseteq \text{Ent}_r(\mathcal{X} : \mathcal{Y}) \tag{6.70}$$
对于每个整数 $r \geq 2$。

如果 $r \le \min\{\dim(\mathcal{X}), \dim(\mathcal{Y})\}$，则包含关系 (6.70) 是真包含。为了证明这一点，考虑任意满秩的算子 $Y \in \text{L}(\mathcal{Y}, \mathcal{X})$，假设
$$\text{vec}(Y) \text{vec}(Y)^* = \sum_{a \in \Sigma} \text{vec}(X_a) \text{vec}(X_a)^* \tag{6.71}$$
对于一些算子集合 $\{X_a : a \in \Sigma\} \subset \text{L}(\mathcal{Y}, \mathcal{X})$。由于这个方程表示的算子的秩为 1，因此对于每个 $a \in \Sigma$，必须成立 $X_a = \alpha_a Y$，其中 $\{\alpha_a : a \in \Sigma\}$ 是一组满足条件的复数集合：
$$\sum_{a \in \Sigma} |\alpha_a|^2 = 1. \tag{6.72}$$
因此，当每个算子 $X_a$ 的秩严格小于 $r$ 时，不可能满足式子 (6.71)，因此
$$\text{vec}(Y) \text{vec}(Y)^* \notin \text{Ent}_{r-1}(\mathcal{X} : \mathcal{Y}). \tag{6.73}$$
另一方面，很明显有 $\text{vec}(Y) \text{vec}(Y)^* \in \text{Ent}_r(\mathcal{X} : \mathcal{Y})$。最后，我们可以观察到
$$\text{Ent}_n(\mathcal{X} : \mathcal{Y}) = \text{Pos}(\mathcal{X} \otimes \mathcal{Y}) \tag{6.74}$$
对于 $n \ge \min\{\dim(\mathcal{X}), \dim(\mathcal{Y})\}$，因为每个算子 $A \in \text{L}(\mathcal{Y}, \mathcal{X})$ 在这种情况下的秩都受到 $n$ 的限制。下面关于纠缠秩的简单命题在本章的后续部分中将会有用。

**命题 6.16**：设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，$Y \in \text{L}(\mathcal{Y}, \mathcal{X})$，且假设 $\|Y\| \le 1$。对于每个正整数 $r$ 和每个算子
$$P \in \text{Ent}_r(\mathcal{X} : \mathcal{Y}) \tag{6.75}$$
具有由 $r$ 限制的纠缠秩，有
$$\langle \text{vec}(Y) \text{vec}(Y)^*, P \rangle \le r \text{Tr}(P). \tag{6.76}$$

**证明**：在假设 $P$ 的纠缠秩受到限制的情况下，可以写成
$$P = \sum_{a \in \Sigma} \text{vec}(X_a) \text{vec}(X_a)^* \tag{6.77}$$
对于某个字母表 $\Sigma$ 和一组算子 $\{X_a : a \in \Sigma\} \subset L(\mathcal{Y}, \mathcal{X})$，其中对于每个 $a \in \Sigma$，有 $\text{rank}(X_a) \le r$。对于每个算子 $X \in L(\mathcal{Y}, \mathcal{X})$，有
$$ |\langle Y, X \rangle|^2 \le \|X\|_1^2 \le \text{rank}(X) \|X\|_2^2, \tag{6.78} $$
以便在命题的陈述中计算内积产生
$$ \begin{aligned} \langle \text{vec}(Y) \text{vec}(Y)^*, P \rangle &= \sum_{a \in \Sigma} |\langle Y, X_a \rangle|^2 \\ &\le \sum_{a \in \Sigma} \text{rank}(X_a) \|X_a\|_2^2 \le r \sum_{a \in \Sigma} \|X_a\|_2^2 = r \text{Tr}(P), \end{aligned} \tag{6.79} $$
如所需。 $\square$

**例 6.17**：
让 $\Sigma$ 是一个字母表，让 $n = |\Sigma|$，让 $\mathcal{X} = \mathbb{C}^{\Sigma}$ 和 $\mathcal{Y} = \mathbb{C}^{\Sigma}$，并定义一个密度算子 $\tau \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 如下：
$$ \tau = \frac{1}{n} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{a,b} \tag{6.80} $$
密度算子 $\tau$，与例 6.11 中定义的各向同性态 $\Delta_0$ 相一致，是关于空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的最大纠缠态的典型例子。可以观察到
$$ \tau = \frac{1}{n} \text{vec}(\mathbb{1}) \text{vec}(\mathbb{1})^* \tag{6.81} $$
用 $\mathbb{1}$ 表示 $\mathbb{C}^{\Sigma}$ 上的恒等算子，可以直观地将其视为集合 $L(\mathcal{Y}, \mathcal{X})$ 中的一个元素。对于每个正整数 $r$ 和每个密度算子
$$ \rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y}) \cap \text{Ent}_r(\mathcal{X} : \mathcal{Y}) \tag{6.82} $$
其纠缠秩受到 $r$ 的限制，命题 6.16 暗示着
$$ \langle \tau, \rho \rangle = \frac{1}{n} \langle \text{vec}(\mathbb{1}) \text{vec}(\mathbb{1})^*, \rho \rangle \le \frac{r}{n}. \tag{6.83} $$
因此，有界纠缠秩的每个态与态 $\tau$ 的内积成比例地很小。

### 6.1.2 可分映射和LOCC范式

可分映射的定义与可分算子类似，反映了完全正定映射和正半定算子之间的自然对应关系。对于映射，包括信道，得到的可分性概念是代数性质的；不能说它是直接从物理或操作视角得到的。

然而，这种关于通道可分离性的概念与通过本地操作和经典通信（或 LOCC 简称）实现的通道的概念密切相关。LOCC 通道是一种可以由两个个体实施的通道，他们的本地行动没有限制（对应于任意通道或测量），但他们之间的通信受到限制，只能是经典的。这个范式为研究纠缠的性质提供了基础，特别是在将纠缠视为信息处理资源的情况下。

#### 可分离映射和通道

如上所述，对于映射的可分离性的概念与算子的可分离性类似地定义。以下定义更加明确地说明了这一点。

**定义 6.18**：设 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$ 为复欧几里得空间。集合
$$\text{SepCP}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W}) \tag{6.84}$$
被定义为所有形式的完全正态映射的集合
$$\Xi \in \text{CP}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{W}) \tag{6.85}$$
其中存在一个字母表 $\Sigma$ 和完全正态映射的集合
$$\{\Phi_a : a \in \Sigma\} \subset \text{CP}(\mathcal{X}, \mathcal{Z}) \quad \text{and} \quad \{\Psi_a : a \in \Sigma\} \subset \text{CP}(\mathcal{Y}, \mathcal{W}) \tag{6.86}$$
使得
$$\Xi = \sum_{a \in \Sigma} \Phi_a \otimes \Psi_a. \tag{6.87}$$
集合 $\text{SepCP}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$ 的元素被称为可分离映射。

正如以下简单命题所述，可分离映射恰好是那些具有Kraus表示的完全正映射，其中每个Kraus算子都是算子的张量积。通过考虑定义6.18中映射 $\Phi_a$ 和 $\Psi_a$ 的Kraus表示，以及与命题6.6的证明相同的思路，可以直接证明这个命题。

## 命题 6.19
设 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$ 为复欧几里得空间，且

$$\Xi \in \text{CP}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{W}) \tag{6.88}$$

是一个完全正映射。如果 $\Xi \in \text{SepCP}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$，那么当且仅当存在一个字母表 $\Sigma$ 和一组算子集合

$$\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Z}) \text{ 且 } \{B_a : a \in \Sigma\} \subset \text{L}(\mathcal{Y}, \mathcal{W}) \tag{6.89}$$

使得

$$\Xi(X) = \sum_{a \in \Sigma} (A_a \otimes B_a) X (A_a \otimes B_a)^* \tag{6.90}$$

对于每个算子 $X \in \text{L}(\mathcal{X} \otimes \mathcal{Y})$。

关于可分离映射的另一个直接命题是下面的命题，它暗示了所有可分离映射的集合在组合下是封闭的。和前面的命题一样，可以直接验证。

## 命题 6.20
设 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}, \mathcal{W}, \mathcal{U}$ 和 $\mathcal{V}$ 为复欧几里得空间，并且假设 $\Phi$ 和 $\Psi$ 是如下形式的可分离映射：

$$\Phi \in \text{SepCP}(\mathcal{X}, \mathcal{U} : \mathcal{Y}, \mathcal{V}) \text{ 且 } \Psi \in \text{SepCP}(\mathcal{U}, \mathcal{Z} : \mathcal{V}, \mathcal{W}). \tag{6.91}$$

则 $\Psi \Phi$ 是可分离的：

$$\Psi \Phi \in \text{SepCP}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W}). \tag{6.92}$$

类似于状态的情况，将完全正映射的可分离定义简单地限制为通道的可分离定义。

## 定义 6.21
对于复欧几里得空间 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$，定义

$$\text{SepC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W}) = \text{SepCP}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W}) \cap \text{C}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{W}). \tag{6.93}$$

集合 $\text{SepC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$ 的元素被称为可分离通道。

需要注意的是，与状态的情况不同，可分离通道不一定等于乘积通道的凸组合，如下面的例子所示。

## 例子 6.22
让 $\Sigma = \{0, 1\}$ 表示二进制字母表，让 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$ 都等于 $\mathbb{C}^\Sigma$，并通过方程定义一个通道 $\Xi \in \text{C}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{W})$：

$$\Xi(E_{a,b} \otimes E_{c,d}) = \begin{cases} E_{a,a} \otimes E_{a,a} & \text{如果 } a = b \text{ 且 } c = d \\ 0 & \text{如果 } a \neq b \text{ 或 } c \neq d, \end{cases} \tag{6.94}$$

对于所有的 $a,b,c,d \in \Sigma$ 成立。事实上，$\Xi$ 是一个可分离通道，即 $\Xi \in \text{SepC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$。确实，可以写成

$$\Xi = \Phi_0 \otimes \Psi_0 + \Phi_1 \otimes \Psi_1 \tag{6.95}$$

其中完全正映射定义如下：

$$\begin{aligned} \Phi_0(X) &= \langle E_{0,0}, X \rangle E_{0,0}, \quad \Psi_0(X) = \text{Tr}(X) E_{0,0}, \\ \Phi_1(X) &= \langle E_{1,1}, X \rangle E_{1,1}, \quad \Psi_1(X) = \text{Tr}(X) E_{1,1}, \end{aligned} \tag{6.96}$$

对于每个 $X \in \text{L}(\mathbb{C}^\Sigma)$。

然而，不可能以这种形式表达通道 $\Xi$：

$$\Xi = \sum_{a \in \Gamma} p(a) \Phi_a \otimes \Psi_a \tag{6.97}$$

对于任意选择的字母表 $\Gamma$，概率向量 $p \in \mathcal{P}(\Gamma)$，以及两个通道集合

$$\{\Phi_a : a \in \Gamma\} \subseteq \text{C}(\mathcal{X}, \mathcal{Z}) \text{ 且 } \{\Psi_a : a \in \Gamma\} \subseteq \text{C}(\mathcal{Y}, \mathcal{W}). \tag{6.98}$$

为了验证这个说法，考虑到

$$\Xi(E_{0,0} \otimes \rho) = E_{0,0} \otimes E_{0,0} \text{ 且 } \Xi(E_{1,1} \otimes \rho) = E_{1,1} \otimes E_{1,1} \tag{6.99}$$

对于每个密度算子 $\rho \in \text{D}(\mathcal{Y})$。如果 (6.97) 对于每个 $\Phi_a$ 和 $\Psi_a$ 都成立，那么必然有

$$\sum_{a \in \Gamma} p(a) \Phi_a(E_{0,0}) \otimes \Psi_a(\rho) = E_{0,0} \otimes E_{0,0}, \tag{6.100}$$

因此，通过对空间 $\mathcal{Z}$ 进行部分追踪，

$$\sum_{a \in \Gamma} p(a) \Psi_a(\rho) = E_{0,0} \tag{6.101}$$

对于每个 $\rho \in \text{D}(\mathcal{Y})$。通过类似的推理，同时也成立

$$\sum_{a \in \Gamma} p(a) \Phi_a(E_{1,1}) \otimes \Psi_a(\rho) = E_{1,1} \otimes E_{1,1}, \tag{6.102}$$

因此

$$\sum_{a \in \Gamma} p(a) \Psi_a(\rho) = E_{1,1} \tag{6.103}$$

对于每个 $\rho \in \text{D}(\mathcal{Y})$。方程式 (6.101) 和 (6.103) 相互矛盾，这意味着 $\Xi$ 不等于乘积通道的凸组合。

直观地说，前面例子所表示的情况非常简单。可以表示为乘积通道的通道对应于可以通过本地操作和共享随机性来实现的转换——不需要通信来实现它们，并且这样的通道不允许在双分区的输入和输出系统之间建立直接因果关系。另一方面，通道 $\Xi$ 引发了这种形式的直接因果关系。

正如以下命题所述，给定的完全正映射是可分的，当且仅当其 Choi 表示是可分的（相对于它所定义的张量积空间的自然双分区）。

## 命题 6.23
设 $\Xi \in \text{CP}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{W})$ 为一个完全正映射，对于复欧几里得空间 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$，并定义一个等距映射

$$V \in \text{U}(\mathcal{Z} \otimes \mathcal{W} \otimes \mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{X} \otimes \mathcal{W} \otimes \mathcal{Y}) \tag{6.104}$$

通过方程

$$V \operatorname{vec}(A \otimes B) = \operatorname{vec}(A) \otimes \operatorname{vec}(B) \tag{6.105}$$

对于所有算子 $A \in \text{L}(\mathcal{X}, \mathcal{Z})$ 和 $B \in \text{L}(\mathcal{Y}, \mathcal{W})$ 成立。则

$$\Xi \in \text{SepCP}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W}) \tag{6.106}$$

当且仅当

$$V J(\Xi) V^* \in \text{Sep}(\mathcal{Z} \otimes \mathcal{X} : \mathcal{W} \otimes \mathcal{Y}). \tag{6.107}$$

**证明**：首先假设 $\Xi$ 是一个可分离的映射。根据命题 6.19，必须存在一个字母表 $\Sigma$ 和两个算子集合：

$$\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Z}) \quad \text{and} \quad \{B_a : a \in \Sigma\} \subset \text{L}(\mathcal{Y}, \mathcal{W}), \tag{6.108}$$

使得

$$\Xi(X) = \sum_{a \in \Sigma} (A_a \otimes B_a)X(A_a \otimes B_a)^* \tag{6.109}$$

对于每个算子 $X \in \text{L}(\mathcal{X} \otimes \mathcal{Y})$。因此，$\Xi$ 的 Choi 表示为

$$J(\Xi) = \sum_{a \in \Sigma} \operatorname{vec}(A_a \otimes B_a) \operatorname{vec}(A_a \otimes B_a)^*, \tag{6.110}$$

以便

$$VJ(\Xi)V^* = \sum_{a \in \Sigma} \operatorname{vec}(A_a) \operatorname{vec}(A_a)^* \otimes \operatorname{vec}(B_a) \operatorname{vec}(B_a)^*, \tag{6.111}$$

这明显包含在 $\text{Sep}(\mathcal{Z} \otimes \mathcal{X} : \mathcal{W} \otimes \mathcal{Y})$ 中。

反过来，如果 $VJ(\Xi)V^*$ 是可分的，那么必须能够以某种字母表 $\Sigma$ 和两个操作符集合的形式（如 (6.108) 中所示）表示这个算子。因此，(6.110) 是 $\Xi$ 的 Choi 表示，所以对于所有 $X \in \text{L}(\mathcal{X} \otimes \mathcal{Y})$，(6.109) 成立。因此，映射 $\Xi$ 是可分的，证毕。 $\square$

## 注 6.24
命题 6.23 中定义的等距变换 $V$ 也可以通过以下方式定义：

$$V(z \otimes w \otimes x \otimes y) = z \otimes x \otimes w \otimes y, \tag{6.112}$$

对于每个向量的选择 $x \in \mathcal{X}, y \in \mathcal{Y}, z \in \mathcal{Z}$ 和 $w \in \mathcal{W}$。换句话说，这个等距变换表示了张量因子的排列，允许关于特定二分的可分离性关系被准确地陈述。

在量子信息理论文献中，这种性质的陈述通常没有明确提及这样的等距变换，并不罕见。这有时可以简化表达式，并且通常不会导致任何混淆——等距变换通常可以被视为隐含的，特别是在底层的复欧几里得空间具有不同名称的情况下。然而，为了清晰和形式上的规范，本书将始终明确地表示这种张量因子的排列。

可分离通道无法产生纠缠；当应用可分离通道到可分离态时，输出必然是另一个可分离态。更一般地，可分离映射不能导致纠缠秩的增加，正如以下定理所证明的。

## 定理 6.25
设 $\Xi \in \text{SepCP}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$ 为一个可分离映射，对于复欧几里得空间 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$。对于每个正整数 $r$ 和每个算子 $P \in \text{Ent}_r(\mathcal{X} : \mathcal{Y})$，有 $\Xi(P) \in \text{Ent}_r(\mathcal{Z} : \mathcal{W})$ 成立。

**证明**：对于一个纠缠秩受限于 $r$ 的算子 $P \in \text{Ent}_r(\mathcal{X} : \mathcal{Y})$，必然存在一个字母表 $\Gamma$ 和一组算子

$$\{X_{b} : b \in \Gamma\} \subset \text{L}(\mathcal{Y}, \mathcal{X}), \tag{6.113}$$

满足 $\operatorname{rank}(X_{b}) \leq r$ 对于每个 $b \in \Gamma$，使得

$$P = \sum_{b \in \Gamma} \operatorname{vec}(X_{b}) \operatorname{vec}(X_{b})^* . \tag{6.114}$$

根据命题 6.19，可以得出

$$\begin{aligned} \Xi(P) & = \sum_{a \in \Sigma} \sum_{b \in \Gamma} (A_a \otimes B_a) \operatorname{vec}(X_b) \operatorname{vec}(X_b)^* (A_a \otimes B_a)^* \\ & = \sum_{a \in \Sigma} \sum_{b \in \Gamma} \operatorname{vec}(A_a X_b B_a^\top) \operatorname{vec}(A_a X_b B_a^\top)^* \end{aligned} \tag{6.115}$$

对于某个字母表 $\Sigma$ 和两个算子集合的选择

$$\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Z}) \text{ 且 } \{B_a : a \in \Sigma\} \subset \text{L}(\mathcal{Y}, \mathcal{W}). \tag{6.116}$$

对于每个 $a \in \Sigma$ 和 $b \in \Gamma$，有

$$\operatorname{rank}(A_a X_b B_a^\top) \leq \operatorname{rank}(X_b) \leq r, \tag{6.117}$$

因此 $\Xi(P) \in \text{Ent}_r(\mathcal{Z} : \mathcal{W})$，如所需。 $\square$

## 推论 6.26
设 $\Xi \in \text{SepCP}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$ 是一个可分离映射，对于复欧几里得空间 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$。对于每个可分离算子 $P \in \text{Sep}(\mathcal{X} : \mathcal{Y})$，它成立 $\Xi(P)$ 也是可分离的：$\Xi(P) \in \text{Sep}(\mathcal{Z} : \mathcal{W})$。

## LOCC通道

正如本小节开始时所述，LOCC通道表示可以由彼此通过经典通信并在本地持有的寄存器上执行量子通道和测量的两个个体实现的量子态转换。

例如，一个人可以对他们拥有的一组寄存器应用一组通道和测量，并将测量结果传输给另一个人。在接收到这个传输后，另一个人可以根据通信的测量结果对他们拥有的寄存器应用通道和测量。一般来说，LOCC通道可以表示组合任意有限次$^2$这种类型变换的累积效果。

下面的定义形式化了这个概念。当然，可以将这个定义推广到三个或更多的个体，但本书不会这样做。

**定义 6.27.** 让 $\mathcal{X}$、$\mathcal{Y}$、$\mathcal{Z}$ 和 $\mathcal{W}$ 为复欧几里得空间，

$$\Xi \in \text{C}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{W}) \tag{6.118}$$

为一个通道。在以下条件下，通道 $\Xi$ 是一个LOCC通道：

- 1. 当且仅当存在一个字母表 $\Sigma$ 和一个集合 $\{\Phi_a : a \in \Sigma\} \subset \text{CP}(\mathcal{X}, \mathcal{Z})$ 满足完全正定映射的 $\sum_{a \in \Sigma} \Phi_a \in \text{C}(\mathcal{X}, \mathcal{Z})$，以及一组 $\{\Psi_a : a \in \Sigma\} \subseteq \text{C}(\mathcal{Y}, \mathcal{W})$ 通道，使得
$$\Xi = \sum_{a \in \Sigma} \Phi_a \otimes \Psi_a, \tag{6.122}$$
那么通道 $\Xi$ 是一个单向右 LOCC 通道。

- 2. 当且仅当存在一个字母表 $\Sigma$ 和一组 $\{\Psi_a : a \in \Sigma\} \subset \text{CP}(\mathcal{Y}, \mathcal{W})$ 满足完全正定映射的 $\sum_{a \in \Sigma} \Psi_a \in \text{C}(\mathcal{Y}, \mathcal{W})$，以及一组 $\{\Phi_a : a \in \Sigma\} \subseteq \text{C}(\mathcal{X}, \mathcal{Z})$ 通道的集合，使得 (6.122) 成立，那么通道 $\Xi$ 是一个单向左 LOCC 通道。

- 3. 当且仅当通道 $\Xi$ 是一个有限的由单向左 LOCC 通道和单向右 LOCC 通道组成的复合通道，则该通道 $\Xi$ 是一个 LOCC 通道。也就是说，要么通道 $\Xi$ 是一个单向左 LOCC 通道，一个单向右 LOCC 通道，要么存在一个整数 $m \ge 2$，复欧几里得空间 $\mathcal{U}_1, \dots, \mathcal{U}_{m-1}$ 和 $\mathcal{V}_1, \dots, \mathcal{V}_{m-1}$，以及通道
$$\begin{aligned} \Xi_1 &\in \text{C}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{U}_1 \otimes \mathcal{V}_1), \\ \Xi_2 &\in \text{C}(\mathcal{U}_1 \otimes \mathcal{V}_1, \mathcal{U}_2 \otimes \mathcal{V}_2), \\ &\vdots \\ \Xi_m &\in \text{C}(\mathcal{U}_{m-1} \otimes \mathcal{V}_{m-1}, \mathcal{Z} \otimes \mathcal{W}), \end{aligned} \tag{6.126}$$
每个都是单向左 LOCC 通道或单向右 LOCC 通道，使得 $\Xi$ 等于组合 $\Xi = \Xi_m \cdots \Xi_1$。

所有这些 LOCC 通道的集合被表示为 $\text{LOCC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$。

$^2$ 可以考虑允许无限数量的经典传输，并根据选择的停止规则以概率 1 终止的定义的变体。出于简单起见，本书只考虑有限情况。

**备注 6.28.** 在上述定义中，单向左和单向右 LOCC 通道表示可以通过本地操作和单向经典通信来实现的通道。在这两种情况下，通道 $\Xi$ 可以被看作是由两个个体，爱丽丝和鲍勃，执行的操作的结果。爱丽丝从寄存器 $X$ 开始，鲍勃从 $Y$ 开始，作为他们的行动的结果，这些寄存器分别转化为 $Z$ 和 $W$。

在单向右 LOCC 通道 $\Xi$ 的情况下，通信是从爱丽丝到鲍勃（向右移动，假设爱丽丝在左边，鲍勃在右边），字母表 $\Sigma$ 表示可能传输的经典消息集合。爱丽丝的行动由一组完全正定映射描述
$$\{\Phi_a : a \in \Sigma\} \subset \text{CP}(\mathcal{X}, \mathcal{Z}) \tag{6.127}$$
满足约束条件
$$\sum_{a \in \Sigma} \Phi_a \in \text{C}(\mathcal{X}, \mathcal{Z}). \tag{6.128}$$
本质上，这个集合指定了一个量子仪器（见第 2.3.2 节）。

假设经典通信由一个经典寄存器 $V$ 表示，其关联的复欧几里得空间 $\mathcal{V} = \mathbb{C}^\Sigma$，爱丽丝的动作将由通道 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Z} \otimes \mathcal{V})$ 定义
$$\Phi(X) = \sum_{a \in \Sigma} \Phi_a(X) \otimes E_{a,a} \tag{6.129}$$
寄存器 $V$ 被发送给 Bob，他观察它的经典状态（或者等价地，用标准基进行测量 $V$），并根据通道 $\Psi_a \in \text{C}(\mathcal{Y}, \mathcal{W})$ 将他的寄存器 $Y$ 转换为 $W$，其中 $a \in \Sigma$ 是观察到的 $V$ 的经典状态。假设在 Bob 应用适当的通道后，寄存器 $V$ 被丢弃，Alice 和 Bob 的联合行动由 $\Xi$ 描述。

对于单向左 LOCC 通道 $\Xi$，情况类似，只是 Alice 和 Bob 的角色互换了。

从定义 6.27 和可分离通道在组合下是封闭的事实（命题 6.20）可以看出，每个 LOCC 通道都是可分离通道。

**命题 6.29.** 对于复欧几里得空间 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$ 的任意选择，成立
$$\text{LOCC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W}) \subseteq \text{SepC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W}). \tag{6.130}$$

### 6.1.3 可分和 LOCC 测量

正如在第 2.3.1 节中解释的那样，可以将每个测量与一个量子到经典的通道相关联，通道的经典输出表示测量的结果。通过这种方式的识别，可分离和 LOCC 通道的概念可以扩展到测量。

### 可分离和 LOCC 测量的定义

下面的可分离和 LOCC 测量的定义是指将量子到经典通道与测量相结合，已经适应了双分体的情况。

**定义 6.30.** 设 $\Sigma$ 是一个字母表，$\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，$\mu : \Sigma \to \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 是一个测量。定义复欧几里得空间 $\mathcal{Z} = \mathbb{C}^\Sigma$ 和 $\mathcal{W} = \mathbb{C}^\Sigma$，并定义一个通道
$$\Phi_{\mu} \in \text{C}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{W}) \tag{6.131}$$
作为
$$\Phi_{\mu}(X) = \sum_{a \in \Sigma} \langle \mu(a), X \rangle E_{a,a} \otimes E_{a,a} \tag{6.132}$$
对于每个 $X \in \text{L}(\mathcal{X} \otimes \mathcal{Y})$。测量 $\mu$ 是一个可分离的测量当且仅当
$$\Phi_{\mu} \in \text{SepC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W}), \tag{6.133}$$
并且 $\mu$ 是一个 LOCC 测量当且仅当
$$\Phi_{\mu} \in \text{LOCC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W}). \tag{6.134}$$

对于给定的测量 $\mu$，根据定义 6.30 指定的通道 $\Phi_{\mu}$ 与通常关联的从量子到经典的通道类似，只是产生了两个测量结果的副本而不是一个。在双部分设置中，这是将量子到经典通道与测量关联的自然方式。如果这个测量是由两个人，爱丽丝和鲍勃，在一对寄存器 $(X, Y)$ 上执行的，假设爱丽丝持有 $X$，鲍勃持有 $Y$，通道 $\Phi_{\mu}$ 表示测量 $\mu$ 在测量执行后两个人都得知测量结果的假设下的情况。

对于定义 6.30 的一个替代方案是用量子到经典通道来替换通道 $\Phi_{\mu}$，以及与测量 $\mu$ 相关的双分区中测量结果应该落在哪一侧的具体规定（要求该通道是可分离的或 LOCC，就像所述的定义中一样）。本质上，关于 Alice 和 Bob 执行上述测量 $\mu$ 的情况，这样的定义指定了两个人中的哪一个获得测量结果。这种替代方案在定义中创建了人为的不对称性，但与定义 6.30 等效。

关于定义 6.30，给定测量的可分离性等效于每个测量算子是可分离的约束，正如以下命题所述。

**命题 6.31.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Sigma$ 为一个字母表，设 $\mu$ 为形式为 $\mu : \Sigma \rightarrow \operatorname{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 的测量。当且仅当对于每个 $a \in \Sigma$， $\mu(a) \in \operatorname{Sep}(\mathcal{X} : \mathcal{Y})$ 时， $\mu$ 是一个可分离测量。

**证明.** 考虑映射 $\Phi_\mu$ 的 Choi 表示，如定义 6.30 所述，其表示为
$$J(\Phi_\mu) = \sum_{a \in \Sigma} E_{a,a} \otimes E_{a,a} \otimes \overline{\mu(a)}. \tag{6.135}$$
类似于命题 6.23 的陈述，设
$$V \in \operatorname{U}(\mathcal{Z} \otimes \mathcal{W} \otimes \mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{X} \otimes \mathcal{W} \otimes \mathcal{Y}) \tag{6.136}$$
为由方程定义的等距映射
$$V \operatorname{vec}(A \otimes B) = \operatorname{vec}(A) \otimes \operatorname{vec}(B) \tag{6.137}$$
对于所有的算子 $A \in \operatorname{L}(\mathcal{X}, \mathcal{Z})$ 和 $B \in \operatorname{L}(\mathcal{Y}, \mathcal{W})$ 成立。如果是这种情况对于每个 $a \in \Sigma$，都有 $\mu(a) \in \operatorname{Sep}(\mathcal{X} : \mathcal{Y})$，那么直接得出
$$V J(\Phi_\mu) V^* \in \operatorname{Sep}(\mathcal{Z} \otimes \mathcal{X} : \mathcal{W} \otimes \mathcal{Y}), \tag{6.138}$$
这意味着 $\mu$ 是一个可分离的测量，根据命题 6.23。

现在假设 $\mu$ 是一个可分离的测量，使得 (6.138) 成立。对于每个 $a \in \Sigma$，定义一个映射 $\Xi_a \in \operatorname{T}(\mathcal{Z} \otimes \mathcal{X} \otimes \mathcal{W} \otimes \mathcal{Y}, \mathcal{X} \otimes \mathcal{Y})$，如下
$$\Xi_a(X) = \left( (e_a^* \otimes 1_{\mathcal{X}}) \otimes (e_a^* \otimes 1_{\mathcal{Y}}) \right) X \left( (e_a \otimes 1_{\mathcal{X}}) \otimes (e_a \otimes 1_{\mathcal{Y}}) \right) \tag{6.139}$$
对于所有 $X \in \operatorname{L}(\mathcal{Z} \otimes \mathcal{X} \otimes \mathcal{W} \otimes \mathcal{Y})$。从这个定义可以明显看出，对于每个 $a \in \Sigma$， $\Xi_a$ 是一个可分离映射
$$\Xi_a \in \operatorname{SepCP}(\mathcal{Z} \otimes \mathcal{X}, \mathcal{X} : \mathcal{W} \otimes \mathcal{Y}, \mathcal{Y}). \tag{6.140}$$
它成立
$$\overline{\mu(a)} = \Xi_a \left( V J(\Phi_\mu) V^* \right) \tag{6.141}$$
对于每个 $a \in \Sigma$, 由此可得
$$\overline{\mu(a)} \in \text{Sep}(\mathcal{X} : \mathcal{Y}) \tag{6.142}$$
根据推论 6.26, 这等价于 $\mu(a) \in \text{Sep}(\mathcal{X} : \mathcal{Y})$ 对于每个 $a \in \Sigma$, 因为每个可分离算子的逐元复共轭显然是可分离的, 从而完成了证明。 $\square$

对于两个复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$, 以及一个字母表 $\Sigma$, 所有形式为可分离测量的集合 $\mu : \Sigma \to \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 是所有相同形式的测量的真子集 (除了维度 $(\mathcal{X})$, 维度 $(\mathcal{Y})$ 或 $|\Sigma|$ 等于 1 的平凡情况)。由于每个 LOCC 通道都是可分离的, 因此每个 LOCC 测量都是可分离测量。

### 单向 LOCC 测量

一种有趣的限制型 LOCC 测量是只允许单向通信的测量。以下定义形式化了这种测量类型。

**定义 6.32.** 让 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间, 让 $\Sigma$ 为字母表, 让 $\mu : \Sigma \to \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 为测量。如果满足以下两个条件之一, 则测量 $\mu$ 是一种单向 LOCC 测量:

- 1. 存在字母表 $\Gamma$ 和测量 $\nu : \Gamma \to \text{Pos}(\mathcal{X})$, 以及对于每个 $b \in \Gamma$, 存在测量 $\pi_b : \Sigma \to \text{Pos}(\mathcal{Y})$, 使得方程
$$\mu(a) = \sum_{b \in \Gamma} \nu(b) \otimes \pi_b(a) \tag{6.145}$$
对于每个 $a \in \Sigma$ 成立。在这种情况下, 测量 $\mu$ 被称为单向右 LOCC 测量。

- 2. 存在一个字母表 $\Gamma$ 和一个测量 $\nu: \Gamma \rightarrow \operatorname{Pos}(\mathcal{Y})$, 以及每个 $b \in \Gamma$ 的测量 $\pi_{b}: \Sigma \rightarrow \operatorname{Pos}(\mathcal{X})$, 使得方程式
$$\mu(a)=\sum_{b \in \Gamma} \pi_{b}(a) \otimes \nu(b) \tag{6.146}$$
对于每个 $a \in \Sigma$ 都成立。在这种情况下，测量 $\mu$ 被称为单向左 LOCC 测量。

### 可分离测量对状态辨别的限制

可以考虑状态辨别问题，就像第 3 章中讨论的那样，其中测量被限制为可分离或 LOCC 测量。已知许多无法通过可分离或 LOCC 测量无误辨别的正交纯态集的示例。以下定理提供了一个示例类，并暗示着存在具有这种特性的相对较小的正交纯态集。

**定理 6.33.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是相等维度 $n$ 的复欧几里得空间，让 $\{U_{1}, \ldots, U_{m}\} \in \mathrm{U}(\mathcal{Y}, \mathcal{X})$ 是一组两两正交的等距映射，即 $\left\langle U_{j}, U_{k}\right\rangle=0$ 对于 $j \neq k$ 成立，并且令 $u_{k} \in \mathcal{X} \otimes \mathcal{Y}$ 为定义的向量
$$u_{k}=\frac{1}{\sqrt{n}} \operatorname{vec}\left(U_{k}\right) \tag{6.148}$$
对于每个 $k \in\{1, \dots, m\}$。对于形式为的可分离测量 $\mu:\{1, \dots, m\} \rightarrow \operatorname{Sep}(\mathcal{X}: \mathcal{Y})$，它成立
$$\sum_{k=1}^{m}\left\langle\mu(k), u_{k} u_{k}^{*}\right\rangle \leq n. \tag{6.150}$$

**证明.** 在假设 $\mu$ 是可分离测量的情况下，可以写成
$$\mu(k)=\sum_{a \in \Sigma} P_{k, a} \otimes Q_{k, a} \tag{6.151}$$对于每个 $k \in \{1, \dots, m\}$, 对于某个字母表 $\Sigma$ 的选择和一些字母表和集合

$$
\{P_{k,a} : k \in \{1, \dots, m\}, a \in \Sigma\} \subset \text{Pos}(\mathcal{X}), \quad \{Q_{k,a} : k \in \{1, \dots, m\}, a \in \Sigma\} \subset \text{Pos}(\mathcal{Y}) \tag{6.152}
$$

正半定算子。(在使用表达式 (6.151) 时, 对于每个选择的 $k$, 使用相同的字母表 $\Sigma$ 不会失去一般性, 因为可以自由选择 $\Sigma$ 的大小, 以及根据需要设置 $P_{k,a} = 0$ 或 $Q_{k,a}$ 的一些选择的 $k$ 和 $a$。) 它成立

$$
\begin{aligned}
\langle \mu(k), \text{vec}(U_k) \text{vec}(U_k)^* \rangle &= \sum_{a \in \Sigma} \langle U_k, P_{k,a} U_k Q_{k,a}^{\top} \rangle \\
&\leq \sum_{a \in \Sigma} \| P_{k,a} U_k Q_{k,a}^{\top} \|_1 \leq \sum_{a \in \Sigma} \| P_{k,a} \|_1 \| U_k Q_{k,a}^{\top} \|_1 \\
&= \sum_{a \in \Sigma} \text{Tr}(P_{k,a}) \text{Tr}(Q_{k,a}) = \text{Tr}(\mu(k)),
\end{aligned} \tag{6.153}
$$

因此

$$ \sum_{k=1}^m \langle \mu(k), \text{vec}(U_k) \text{vec}(U_k)^* \rangle \leq \sum_{k=1}^m \text{Tr}(\mu(k)) = n^2. \tag{6.154} $$

根据这个不等式的两边除以 $n$, 定理得证。根据该定理描述的任何一组纯态 $\{u_1, \dots, u_m\}$, 其中 $m > n$, 因此有

$$ \frac{1}{m} \sum_{k=1}^m \langle \mu(k), u_k u_k^* \rangle \leq \frac{n}{m} < 1. \tag{6.155} $$

因此, 对于这些 $m$ 状态中的一个被随机均匀选择的情况, 任何旨在区分这些状态的可分离测量必定会出错, 错误概率严格大于 0。

## LOCC 判别任意一对正交纯态

尽管定理 6.33 证明了存在一些相对较小的正交纯态集合, 不能通过可分离测量完美地区分, 但对于正交纯态对来说, 情况并非如此。事实上, 任意一对正交纯态可以通过单向 LOCC 测量无误地区分。以下引理用于证明这一事实。

### 引理 6.34

设 $\mathcal{X}$ 为一个复欧几里得空间，设 $X \in \mathrm{L}(\mathcal{X})$ 为一个满足 $\mathrm{Tr}(X) = 0$ 的算子，设 $n = \dim(\mathcal{X})$。存在一个正交基 $\{x_1, \dots, x_n\}$ of $\mathcal{X}$ 使得对于所有 $k \in \{1, \dots, n\}$，$x_k^* X x_k = 0$。

证明。证明通过对 $n$ 进行归纳来完成。基本情况 $n = 1$ 很明显，因此在证明的其余部分中将假设 $n \geq 2$。还将假设 $\mathcal{X} = \mathbb{C}^n$, 这不会造成任何损失。

对于每个整数 $k \in \{1, \dots, n\}$, 都有 $\lambda_k(X) \in N(X)$, 其中 $N(X)$ 表示 $X$ 的数值范围。根据 Toeplitz-Hausdorff 定理（定理 3.56），数值范围是凸的，因此

$$0 = \frac{1}{n} \mathrm{Tr}(X) = \frac{1}{n} \sum_{k=1}^n \lambda_k(X) \in N(X). \tag{6.156}$$

根据数值范围的定义，必然存在一个单位向量 $x_n \in \mathcal{X}$ 使得 $x_n^* X x_n = 0$。

设 $V \in \mathrm{U}(\mathbb{C}^{n-1}, \mathbb{C}^n)$ 是满足 $x_n \perp \mathrm{im}(V)$ 的任意等距变换，即 $VV^* = \mathbb{1} - x_n x_n^*$ 成立。有

$$\mathrm{Tr}(V^* XV) = \mathrm{Tr}((\mathbb{1} - x_n x_n^*)X) = \mathrm{Tr}(X) - x_n^* X x_n = 0. \tag{6.157}$$

由于 $V^* XV \in \mathrm{L}(\mathbb{C}^{n-1})$, 归纳假设表明存在一组正交基 $\{u_1, \dots, u_{n-1}\}$ of $\mathbb{C}^{n-1}$ 使得

$$u_k^*(V^* XV)u_k = 0 \tag{6.158}$$

对于所有 $k \in \{1, \dots, n-1\}$。定义 $x_k = V u_k$ 对于每个 $k \in \{1, \dots, n-1\}$, 并且观察到 $\{x_1, \dots, x_{n-1}\}$ 是一个正交集合，其中每个元素 $x_k$ 满足 $x_k^* X x_k = 0$。由于 $V$ 是一个等距映射且 $x_n \perp \mathrm{im}(V)$, 根据引理， $\{x_1, \dots, x_n\}$ 是 $\mathcal{X}$ 的一个正交基，具有所述性质。 □

### 定理 6.35

设 $u_0, u_1 \in \mathcal{X} \otimes \mathcal{Y}$ 是正交单位向量，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。存在一种单向 LOCC 测量

$$\mu : \{0, 1\} \rightarrow \mathrm{Pos}(\mathcal{X} \otimes \mathcal{Y}) \tag{6.159}$$

使得

$$\langle \mu(0), u_0 u_0^* \rangle = 1 = \langle \mu(1), u_1 u_1^* \rangle. \tag{6.160}$$

证明。令 $n = \dim(\mathcal{Y})$ 的维度，并且令 $A_0, A_1 \in \mathrm{L}(\mathcal{Y}, \mathcal{X})$ 是满足 $u_0 = \text{vec}(A_0)$ 和 $u_1 = \text{vec}(A_1)$ 的唯一算子。向量 $u_0$ 和 $u_1$ 的正交性等价于条件 $\text{Tr}(A_0^* A_1) = 0$。根据引理 6.34，存在一个正交基 $\{x_1, \dots, x_n\}$ 使得 $x_k^* A_0^* A_1 x_k = 0$，这等价于条件

$$\left\langle A_0 x_k x_k^* A_0^*, A_1 x_k x_k^* A_1^* \right\rangle = 0, \tag{6.161}$$

对于每个 $k \in \{1, \dots, n\}$。

定义一个测量 $v : \{1, \dots, n\} \to \text{Pos}(\mathcal{Y})$ 作为

$$v(k) = \overline{x_k} x_k^{\top} \tag{6.162}$$

对于每个 $k \in \{1, \dots, n\}$。根据方程式 (6.161)，必须存在一个测量 $\pi_k : \{0, 1\} \to \text{Pos}(\mathcal{X})$，对于每个 $k \in \{1, \dots, n\}$，使得

$$\left\langle \pi_k(0), A_1 x_k x_k^* A_1^* \right\rangle = 0 = \left\langle \pi_k(1), A_0 x_k x_k^* A_0^* \right\rangle. \tag{6.163}$$

最后，定义 $\mu : \{0, 1\} \to \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 为

$$\mu(a) = \sum_{k=1}^n \pi_k(a) \otimes v(k) \tag{6.164}$$

对于每个 $a \in \{0, 1\}$，它是关于定义 6.32 的第二个条件的单向测量。它成立

$$\begin{aligned} \left\langle \mu(0), u_1 u_1^* \right\rangle &= \sum_{k=1}^n \left\langle \pi_k(0), (\mathbb{1} \otimes x_k^{\top}) \text{vec}(A_1) \text{vec}(A_1)^* (\mathbb{1} \otimes \overline{x_k}) \right\rangle \\ &= \sum_{k=1}^n \left\langle \pi_k(0), A_1 x_k x_k^* A_1^* \right\rangle = 0, \end{aligned} \tag{6.165}$$

通过类似的计算，可以得出 $\left\langle \mu(1), u_0 u_0^* \right\rangle = 0$，这完成了证明。 $\square$

**注 6.36.** 前面的证明可以直接改编成一种满足定理要求的、尊重 Definition 6.32 第一个条件的单向 LOCC 测量方法，而不是第二个条件。

## 6.2 纠缠的操作

如前一节所述，纠缠被定义为两个复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 之间的不可分离性，即一个二分态 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y})$ 不属于 $\mathrm{SepD}(\mathcal{X}: \mathcal{Y})$ 集合的态在 $\mathcal{X}$ 和 $\mathcal{Y}$ 之间的二分上是纠缠的。这个定义是定性的，即它不提供给定态中存在多少纠缠的度量，也不提供两个纠缠态如何相互关联的建议。本节讨论这些概念，并发展与纠缠的定量方面相关的基本概念和技术。

### 6.2.1 纠缠转换

下一个定理建立了一个必要且充分的条件，在这个条件下，两个个体可以通过本地操作和经典通信将一个纯态转化为另一个纯态。该条件涉及到将初始纯态和最终纯态分别约化为两个个体之一的约化过程，要求初始态的约化要被最终态的约化所主导。这个条件不仅等价于存在一个 LOCC（甚至是可分离的）通道将初始态转化为最终态，而且还意味着转化可以通过单向经典通信从两个个体中的任意一个传递给另一个个体。该定理提供了一种工具，可以分析给定态中存在的两种量化纠缠程度的基本方法，称为纠缠成本和可提取纠缠，对于纯态进行分析。

### 定理 6.37（尼尔森定理）

设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $u$ 和 $v \in \mathcal{X} \otimes \mathcal{Y}$ 为单位向量。以下陈述等价：

1. $\mathrm{Tr}_{\mathcal{Y}}(u u^*) \prec \mathrm{Tr}_{\mathcal{Y}}(v v^*)$。
2. 存在一个字母表 $\Sigma$，一个操作符集合 $\{B_a : a \in \Sigma\} \subset \mathrm{L}(\mathcal{Y})$ 满足
   $$\sum_{a \in \Sigma} B_a^* B_a = \mathbb{1}_{\mathcal{Y}}, \tag{6.166}$$
   以及一个酉操作符集合 $\{U_a : a \in \Sigma\} \subset \mathrm{U}(\mathcal{X})$ 使得
   $$v v^* = \sum_{a \in \Sigma} (U_a \otimes B_a) u u^* (U_a \otimes B_a)^*. \tag{6.167}$$
3. 存在一个字母表 $\Sigma$，一个操作符集合 $\{A_a : a \in \Sigma\} \subset \mathrm{L}(\mathcal{X})$ 满足
   $$\sum_{a \in \Sigma} A_a^* A_a = \mathbb{1}_{\mathcal{X}}, \tag{6.168}$$
   以及一个酉操作符集合 $\{V_a : a \in \Sigma\} \subset \mathrm{U}(\mathcal{Y})$ 使得
   $$v v^* = \sum_{a \in \Sigma} (A_a \otimes V_a) u u^* (A_a \otimes V_a)^*. \tag{6.169}$$
4. 存在一个可分离通道 $^3 \Phi \in \mathrm{SepC}(\mathcal{X} : \mathcal{Y})$ 使得 $v v^* = \Phi(u u^*)$。

证明. 设 $X, Y \in \mathrm{L}(\mathcal{Y}, \mathcal{X})$ 是唯一的运算符，使得 $u = \text{vec}(X)$ 和 $v = \text{vec}(Y)$，并且

$$X = \sum_{k=1}^r s_k x_k y_k^* \tag{6.170}$$

是 $X$ 的奇异值分解，其中 $r = \text{rank}(X)$。

首先假设命题 1 成立，即 $X X^* \prec Y Y^*$。因此必然存在一个字母表 $\Sigma$，一个概率向量 $p \in \mathcal{P}(\Sigma)$，和一个单位算符集合 $\{W_a : a \in \Sigma\} \subset \mathrm{U}(\mathcal{X})$，使得

$$X X^* = \sum_{a \in \Sigma} p(a) W_a Y Y^* W_a^*. \tag{6.171}$$

令 $\mathcal{Z} = \mathbb{C}^\Sigma$ 并定义一个算子 $Z \in \mathrm{L}(\mathcal{Y} \otimes \mathcal{Z}, \mathcal{X})$ 为

$$Z = \sum_{a \in \Sigma} \sqrt{p(a)} W_a Y \otimes e_a^*. \tag{6.172}$$

有以下关系

$$Z Z^* = \sum_{a \in \Sigma} p(a) W_a Y Y^* W_a^* = X X^*, \tag{6.173}$$

因此 $Z$ 和 $X$ 在奇异值和左奇异向量的可能选择上达成一致。由此可得

$$Z = \sum_{k=1}^r s_k x_k w_k^* \tag{6.174}$$

对于 $\{w_1, \dots, w_r\} \subset \mathcal{Y} \otimes \mathcal{Z}$ 是一组正交向量。令 $V \in \mathrm{U}(\mathcal{Y}, \mathcal{Y} \otimes \mathcal{Z})$ 是一个等距映射，满足对于所有 $k \in \{1, \dots, r\}$，有 $V y_k = w_k$，因此 $X V^* = Z$。

$^3$正如人们所期望的那样，符号 $\mathrm{SepC}(\mathcal{X} : \mathcal{Y})$ 是 $\mathrm{SepC}(\mathcal{X}, \mathcal{X} : \mathcal{Y}, \mathcal{Y})$ 的简写。

现在，定义运算符

$$U_a = W_a^* \text{ 和 } B_a = (\mathbb{1}_{\mathcal{Y}} \otimes e_a^*) \overline{V} \tag{6.175}$$

对于每个 $a \in \Sigma$。由于 $V$ 是等距映射，所以 $\overline{V}$ 也是，因此

$$\sum_{a \in \Sigma} B_a^* B_a = \sum_{a \in \Sigma} V^{\top} (\mathbb{1}_{\mathcal{Y}} \otimes E_{a,a}) \overline{V} = V^{\top} \overline{V} = \mathbb{1}_{\mathcal{Y}} \tag{6.176}$$

有以下关系

$$W_a^* X B_a^{\top} = W_a^* X V^* (\mathbb{1}_{\mathcal{Y}} \otimes e_a) = W_a^* Z (\mathbb{1}_{\mathcal{Y}} \otimes e_a) = \sqrt{p(a)} Y \tag{6.177}$$

对于每个 $a \in \Sigma$，因此

$$\begin{aligned} \sum_{a \in \Sigma} (U_a \otimes B_a) u u^* (U_a \otimes B_a)^* &= \sum_{a \in \Sigma} \text{vec}(W_a X B_a^{\top}) \text{vec}(W_a X B_a^{\top})^* \\ &= \sum_{a \in \Sigma} p(a) \text{vec}(Y) \text{vec}(Y)^* = v v^*. \end{aligned} \tag{6.178}$$

已经证明了陈述 1 蕴含陈述 2。

陈述 1 蕴含陈述 3 的事实是通过类似的论证得到的，只需将 $\mathcal{X}$ 和 $\mathcal{Y}$ 的角色互换，并观察到 $\text{Tr}_{\mathcal{Y}}(u u^*) \prec \text{Tr}_{\mathcal{Y}}(v v^*)$ 等价于 $\text{Tr}_{\mathcal{X}}(u u^*) \prec \text{Tr}_{\mathcal{X}}(v v^*)$。陈述 2 和陈述 3 直接蕴含陈述 4，因为由操作定义的映射

$$\begin{aligned} u u^* &\to \sum_{a \in \Sigma} (U_a \otimes B_a) u u^* (U_a \otimes B_a)^*, \\ u u^* &\to \sum_{a \in \Sigma} (A_a \otimes V_a) u u^* (A_a \otimes V_a)^* \end{aligned} \tag{6.179}$$

都是可分离通道。

最后，假设命题 4 成立，令 $\Phi \in \text{SepC}(\mathcal{X} : \mathcal{Y})$ 为一个固定的可分离通道，使得 $\Phi(u u^*) = v v^*$。将证明

$$\lambda(X X^*) \prec \lambda(Y Y^*). \tag{6.180}$$

根据定理4.33，这个关系等价于 $X X^{*} \prec Y Y^{*}$，进而等价于命题1。观察到 $\operatorname{rank}(X) = \operatorname{dim}(\mathcal{X})$，并且

$$\sum_{k=1}^{n} \lambda_{k}\left(X X^{*}\right)=\operatorname{Tr}\left(X X^{*}\right)=1=\operatorname{Tr}\left(Y Y^{*}\right)=\sum_{k=1}^{n} \lambda_{k}\left(Y Y^{*}\right), \quad (6.181)$$

根据 $u$ 和 $v$ 是单位向量的假设。根据定理4.30，可以得出结论，关系 (6.180) 将从不等式中推导出来：

$$\sum_{k=m}^{n} \lambda_{k}\left(Y Y^{*}\right) \leq \sum_{k=m}^{n} \lambda_{k}\left(X X^{*}\right) \quad (6.182)$$

对于每个选择的 $m \in\{1, \dots, n\}$ 成立。

由于信道 $\Phi$ 的可分性，必然存在一个字母表 $\Sigma$ 和两个算子集合

$$\left\{A_{a}: a \in \Sigma\right\} \subset \mathrm{L}(\mathcal{X}) \quad \text{且} \quad \left\{B_{a}: a \in \Sigma\right\} \subset \mathrm{L}(\mathcal{Y}), \quad (6.183)$$

其中 $\left\{A_{a} \otimes B_{a}: a \in \Sigma\right\}$ 是 $\Phi$ 的一组 Kraus 算子，满足

$$v v^{*}=\sum_{a \in \Sigma}\left(A_{a} \otimes B_{a}\right) u u^{*}\left(A_{a} \otimes B_{a}\right)^{*} . \quad (6.184)$$

由于 $v v^{*}$ 是一个秩为一的算子，因此必然存在一个概率向量 $p \in \mathcal{P}(\Sigma)$ 使得

$$\left(A_{a} \otimes B_{a}\right) u u^{*}\left(A_{a} \otimes B_{a}\right)^{*}=p(a) v v^{*}, \quad (6.185)$$

等价于

$$\operatorname{vec}\left(A_{a} X B_{a}^{\mathrm{T}}\right) \operatorname{vec}\left(A_{a} X B_{a}^{\mathrm{T}}\right)^{*}=p(a) \operatorname{vec}(Y) \operatorname{vec}(Y)^{*}, \quad (6.186)$$

对于每个 $a \in \Sigma$。通过对 $\mathcal{Y}$ 进行偏迹，可以得到

$$A_{a} X B_{a}^{\mathrm{T}} \overline{B_{a}} X^{*} A_{a}^{*}=p(a) Y Y^{*} \quad (6.187)$$

对于每个 $a \in \Sigma$，因此

$$\sum_{k=m}^{n} \lambda_{k}\left(Y Y^{*}\right)=\sum_{k=m}^{n} \sum_{a \in \Sigma} \lambda_{k}\left(A_{a} X B_{a}^{\mathrm{T}} \overline{B_{a}} X^{*} A_{a}^{*}\right) \quad (6.188)$$

对于每个 $m \in\{1, \dots, n\}$。

接下来，对于每个选择的 $a \in \Sigma$ 和 $m \in \{1, \dots, n\}$，令 $\Pi_{a, m} \in \operatorname{Proj}(\mathcal{X})$ 是投影到由集合 $\left\{A_a x_1, \dots, A_a x_{m-1}\right\}$ 生成的子空间的正交补空间的投影算子，其中假设对于 $k>r$ 有 $x_k=0$。根据这些投影算子的定义，很明显

$$\left\langle\Pi_{a, m}, A_a X B_a^{\top} \bar{B}_a X^* A_a^*\right\rangle=\left\langle\Pi_{a, m}, A_a X_m B_a^{\top} \bar{B}_a X_m^* A_a^*\right\rangle \quad (6.189)$$

对于每个 $a \in \Sigma$ 和 $m \in\{1, \dots, n\}$，其中

$$X_m=\sum_{k=m}^r s_k x_k y_k^*, \quad (6.190)$$

且约定对于 $m>r$，有 $X_m=0$。因为每个算子 $\Pi_{a, m}$ 是一个投影，而算子 $A_a X_m B_a^{\top} \bar{B}_a X_m^* A_a^*$ 是半正定的，所以

$$\left\langle\Pi_{a, m}, A_a X_m B_a^{\top} \bar{B}_a X_m^* A_a^*\right\rangle \leq \operatorname{Tr}\left(A_a X_m B_a^{\top} \bar{B}_a X_m^* A_a^*\right) . \quad (6.191)$$

利用 $\Phi$ 是一个信道且保持迹的事实，可以得到

$$\begin{aligned} \sum_{a \in \Sigma} \operatorname{Tr}\left(A_a X_m B_a^{\top} \bar{B}_a X_m^* A_a^*\right) &= \operatorname{Tr}\left(\Phi\left(\operatorname{vec}\left(X_m\right) \operatorname{vec}\left(X_m\right)^*\right)\right) \\ &= \operatorname{Tr}\left(\operatorname{vec}\left(X_m\right) \operatorname{vec}\left(X_m\right)^*\right) \\ &= \operatorname{Tr}\left(X_m X_m^*\right) \\ &= \sum_{k=m}^n \lambda_k\left(X X^*\right) \end{aligned} \quad (6.192)$$

对于每个 $m \in\{1, \dots, n\}$。

最后，由于对于每个 $a \in \Sigma$ 和 $m \in\{1, \dots, n\}$，$\Pi_{a, m}$ 的秩满足 $\operatorname{rank}(\Pi_{a, m}) \geq n-m+1$，可以得出

$$\left\langle\Pi_{a, m}, A_a X B_a^{\top} \bar{B}_a X^* A_a^*\right\rangle \geq \sum_{k=m}^n \lambda_k\left(A_a X B_a^{\top} \bar{B}_a X^* A_a^*\right) . \quad (6.193)$$

通过结合 (6.188), (6.189), (6.191), (6.192), 和 (6.193)，可以发现

$$\sum_{k=m}^n \lambda_k\left(Y Y^*\right) \leq \sum_{k=m}^n \lambda_k\left(X X^*\right), \quad (6.194)$$

这证实了 (6.180)，因此完成了证明。 $\square$

定理 6.37 暗示了以下推论，描述了从一个张量积空间到可能不同的张量积空间的纯态变换，可以通过 LOCC 信道实现。

### 推论 6.38
设 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$ 为复欧几里得空间，且 $x \in \mathcal{X} \otimes \mathcal{Y}$ 和 $y \in \mathcal{Z} \otimes \mathcal{W}$ 为单位向量。以下陈述是等价的：

- 1. 对于 $\rho = \operatorname{Tr}_{\mathcal{Y}}(x x^*), \sigma = \operatorname{Tr}_{\mathcal{W}}(y y^*),$ 和 $r = \min\{\operatorname{rank}(\rho), \operatorname{rank}(\sigma)\},$ 有
  $$\lambda_1(\rho) + \cdots + \lambda_m(\rho) \leq \lambda_1(\sigma) + \cdots + \lambda_m(\sigma) \qquad (6.195)$$
  对于每个 $m \in \{1, \dots, r\}$。
- 2. 存在一个单向右 LOCC 信道 $\Phi \in \operatorname{LOCC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$ 满足 $\Phi(x x^*) = y y^*$。
- 3. 存在一个单向左 LOCC 信道 $\Phi \in \operatorname{LOCC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$ 满足 $\Phi(x x^*) = y y^*$。
- 4. 存在一个可分信道 $\Phi \in \operatorname{SepC}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$ 满足 $\Phi(x x^*) = y y^*$。

**证明.** 定义四个线性等距映射，$A_0 \in \mathrm{U}(\mathcal{X}, \mathcal{X} \oplus \mathcal{Z}), B_0 \in \mathrm{U}(\mathcal{Y}, \mathcal{Y} \oplus \mathcal{W}), A_1 \in \mathrm{U}(\mathcal{Z}, \mathcal{X} \oplus \mathcal{Z}),$ 和 $B_1 \in \mathrm{U}(\mathcal{W}, \mathcal{Y} \oplus \mathcal{W}),$ 如下所示：

$$\begin{aligned} A_0 x &= x \oplus 0, & A_1 z &= 0 \oplus z, \\ B_0 y &= y \oplus 0, & B_1 w &= 0 \oplus w, \end{aligned} \qquad (6.196)$$

对于任意选择的向量 $x \in \mathcal{X}, y \in \mathcal{Y}, z \in \mathcal{Z},$ 和 $w \in \mathcal{W},$ 还定义了四个信道 $\Psi_0 \in \mathrm{C}(\mathcal{X} \oplus \mathcal{Z}, \mathcal{X}), \Lambda_0 \in \mathrm{C}(\mathcal{Y} \oplus \mathcal{W}, \mathcal{Y}), \Psi_1 \in \mathrm{C}(\mathcal{X} \oplus \mathcal{Z}, \mathcal{Z}),$ 和 $\Lambda_1 \in \mathrm{C}(\mathcal{Y} \oplus \mathcal{W}, \mathcal{W}),$ 如：

$$\begin{aligned} \Psi_0(X) &= A_0^* X A_0 + \left\langle \mathbb{1}_{\mathcal{X} \oplus \mathcal{Z}} - A_0 A_0^*, X \right\rangle \tau_0, \\ \Lambda_0(Y) &= B_0^* Y B_0 + \left\langle \mathbb{1}_{\mathcal{Y} \oplus \mathcal{W}} - B_0 B_0^*, Y \right\rangle \xi_0, \\ \Psi_1(X) &= A_1^* X A_1 + \left\langle \mathbb{1}_{\mathcal{X} \oplus \mathcal{Z}} - A_1 A_1^*, X \right\rangle \tau_1, \\ \Lambda_1(Y) &= B_1^* Y B_1 + \left\langle \mathbb{1}_{\mathcal{Y} \oplus \mathcal{W}} - B_1 B_1^*, Y \right\rangle \xi_1, \end{aligned} \qquad (6.197)$$

对于所有 $X \in \mathrm{L}(\mathcal{X} \oplus \mathcal{Z})$ 和 $Y \in \mathrm{L}(\mathcal{Y} \oplus \mathcal{W}),$ 其中 $\tau_0 \in \mathrm{D}(\mathcal{X}), \xi_0 \in \mathrm{D}(\mathcal{Y}), \tau_1 \in \mathrm{D}(\mathcal{Z}),$ 以及 $\xi_1 \in \mathrm{D}(\mathcal{W})$ 是固定且任意选择的密度算子。

首先假设语句 1 成立。可以得出结论

$$A_0\rho A_0^* \prec A_1\sigma A_1^*, \quad (6.198)$$

因此，定理 6.37 的四个等价语句对于向量

$$u = (A_0 \otimes B_0)x \text{ 和 } v = (A_1 \otimes B_1)y \quad (6.199)$$

成立。因此必须存在一个单向右 LOCC 信道 $\Xi$，形式为定理 6.37 中指定的形式，使得 $\Xi(uu^*) = vv^*$。定义 $\Phi \in \mathrm{C}(\mathcal{X} \otimes \mathcal{Y}, \mathcal{Z} \otimes \mathcal{W})$ 为

$$\Phi(X) = \left( (\Psi_1 \otimes \Lambda_1)\Xi \right) \left( (A_0 \otimes B_0)X(A_0 \otimes B_0)^* \right) \quad (6.200)$$

可知 $\Phi$ 是一个单向右 LOCC 信道，满足 $\Phi(xx^*) = yy^*$，因此语句 1 蕴含语句 2。语句 1 蕴含语句 3 的证明类似。

2 和 3 的陈述显然意味着陈述 4 成立。

最后，假设陈述 4 成立。将信道 $\Xi$ 定义为

$$\Xi(Z) = (A_1 \otimes B_1) \left( \Phi(\Psi_0 \otimes \Lambda_0)(Z) \right) (A_1 \otimes B_1)^* \quad (6.201)$$

信道 $\Xi$ 是可分离的，并且满足

$$\Xi(uu^*) = vv^* \quad (6.202)$$

对于向量 $u$ 和 $v$（如式 (6.199) 中所示）。因此，定理 6.37 中列出的四个等价陈述对于 $u$ 和 $v$ 成立，这意味着

$$\operatorname{Tr}_{\mathcal{Y} \oplus \mathcal{W}} \left( (A_0 \otimes B_0) xx^* (A_0 \otimes B_0)^* \right) \prec \operatorname{Tr}_{\mathcal{Y} \oplus \mathcal{W}} \left( (A_1 \otimes B_1) yy^* (A_1 \otimes B_1)^* \right) \quad (6.203)$$

这个关系等价于

$$A_0\rho A_0^* \prec A_1\sigma A_1^*, \quad (6.204)$$

这意味着命题 1 成立，并完成了证明。 $\square$

### 6.2.2 可提取纠缠和纠缠成本

假设 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y})$ 是一个状态，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。有多种方法可以量化 $\rho$ 中存在的纠缠量，这与 $\mathcal{X}$ 和 $\mathcal{Y}$ 之间的二分关系有关。可提取纠缠和纠缠成本表示这两种度量。

可提取纠缠涉及通过 LOCC 信道以高精度将 $\rho$ 的副本转换为最大纠缠的双量子比特状态的速率：

$$\tau = \frac{1}{2} \sum_{a,b \in \{0, 1\}} E_{a,b} \otimes E_{a,b} \quad (6.205)$$

纠缠成本是指相反的过程：通过 LOCC 信道，从 $\tau$ 的副本中可以产生近似 $\rho$ 的速率。在这两种情况下，随着状态副本数量的增加，这些过程的渐近行为被视为纠缠的度量。

对于每个二分态，可提取纠缠被纠缠成本上界所限制。对于纯态，这两个度量是一致的。然而，在一般情况下，这两个量可能不同，在某些情况下，纠缠成本严格大于可提取纠缠。

### 与可提取纠缠和纠缠成本相关的符号

在讨论二分态 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y})$ 的可提取纠缠和纠缠成本时，以下符号将会有用。对于每个 $n \in \mathbb{N}$，表示要操作的 $\rho$ 的副本数量，复欧几里得空间 $\mathcal{X}_1, \dots, \mathcal{X}_n$ 和 $\mathcal{Y}_1, \dots, \mathcal{Y}_n$ 将分别表示 $\mathcal{X}$ 和 $\mathcal{Y}$ 的同构副本，并假设 $\rho$ 的各个副本已经定义。因此，$\rho$ 的 $n$ 个不同副本可以用算子表示为：

$$\rho^{\otimes n} \in \mathrm{D} \left( (\mathcal{X}_1 \otimes \mathcal{Y}_1) \otimes \cdots \otimes (\mathcal{X}_n \otimes \mathcal{Y}_n) \right) \quad (6.206)$$

方便起见，将使用符号：

$$\mathcal{X}^{\otimes n} = \mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n \quad \text{和} \quad \mathcal{Y}^{\otimes n} = \mathcal{Y}_1 \otimes \cdots \otimes \mathcal{Y}_n \quad (6.207)$$

以及

$$(\mathcal{X} \otimes \mathcal{Y})^{\otimes n} = (\mathcal{X}_1 \otimes \mathcal{Y}_1) \otimes \cdots \otimes (\mathcal{X}_n \otimes \mathcal{Y}_n). \quad (6.208)$$

可以定义一个等距映射
$$U_n \in \text{U}\left((\mathcal{X} \otimes \mathcal{Y})^{\otimes n}, \mathcal{X}^{\otimes n} \otimes \mathcal{Y}^{\otimes n}\right) \eqno(6.209)$$
通过以下作用定义：
$$U_n\left(\text{vec}(A_1) \otimes \cdots \otimes \text{vec}(A_n)\right) = \text{vec}(A_1 \otimes \cdots \otimes A_n) \eqno(6.210)$$
对于所有的算子 $A_1, \dots, A_n$。等价地，$U_n$ 通过以下作用来定义：
$$\begin{aligned} U_n((x_1 \otimes y_1) \otimes \cdots \otimes (x_n \otimes y_n)) = (x_1 \otimes \cdots \otimes x_n) \otimes (y_1 \otimes \cdots \otimes y_n) \end{aligned} \eqno(6.211)$$
对于所有的向量 $x_1, \dots, x_n \in \mathcal{X}$ 和 $y_1, \dots, y_n \in \mathcal{Y}$。这个等距变换的效果是重新排列张量空间 $(\mathcal{X} \otimes \mathcal{Y})^{\otimes n}$ 的因子，使其变为一个二分张量积空间 $\mathcal{X}^{\otimes n} \otimes \mathcal{Y}^{\otimes n}$，从而方便地表达关于纠缠和可分离性的概念。

二进制字母表将被表示为 $\Gamma = \{0, 1\}$，并且状态 $\tau$ 定义如上，被视为集合 $\text{D}(\mathcal{Z} \otimes \mathcal{W})$ 的一个元素，其中 $\mathcal{Z} = \mathbb{C}^\Gamma$ 和 $\mathcal{W} = \mathbb{C}^\Gamma$。按照上述约定，复欧几里得空间 $\mathcal{Z}_1, \dots, \mathcal{Z}_m$ 和 $\mathcal{W}_1, \dots, \mathcal{W}_m$ 对于每个 $m \in \mathbb{N}$ 将表示 $\mathcal{Z}$ 和 $\mathcal{W}$ 的同构副本，在其上定义了状态 $\tau$ 的不同副本。

与上述类似，可以定义一个等距映射
$$V_m \in \text{U}\left((\mathcal{Z} \otimes \mathcal{W})^{\otimes m}, \mathcal{Z}^{\otimes m} \otimes \mathcal{W}^{\otimes m}\right) \eqno(6.212)$$
在空间 $\mathcal{Z}_1, \dots, \mathcal{Z}_m$ 和 $\mathcal{W}_1, \dots, \mathcal{W}_m$ 中扮演类似于等距变换 $U_n$ 的角色。这个等距变换由以下操作定义：
$$V_m\left(\text{vec}(B_1) \otimes \cdots \otimes \text{vec}(B_m)\right) = \text{vec}(B_1 \otimes \cdots \otimes B_m) \eqno(6.213)$$
对于所有算子 $B_1, \dots, B_m$。等价地，$V_m$ 由以下操作定义：
$$\begin{aligned} V_m((z_1 \otimes w_1) \otimes \cdots \otimes (z_m \otimes w_m)) = (z_1 \otimes \cdots \otimes z_m) \otimes (w_1 \otimes \cdots \otimes w_m) \end{aligned} \eqno(6.214)$$
对于所有向量 $z_1, \dots, z_m \in \mathcal{Z}$ 和 $w_1, \dots, w_m \in \mathcal{W}$。

## 可提取纠缠和纠缠成本的定义

根据上述引入的符号，可提取纠缠和纠缠成本的定义如下。

**定义 6.39.** 设 $\text{X}$ 和 $\text{Y}$ 是具有相关复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的寄存器，让 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 是 $(\text{X, Y})$ 的状态。关于状态 $\rho$，对于配对 $(\text{X : Y})$ 的可提取纠缠 $E_D(\text{X : Y})$ 被定义为所有满足以下陈述的非负实数 $\alpha \geq 0$ 的上确界：存在一系列 LOCC 通道 $\{\Psi_n : n \in \mathbb{N}\}$，其中
$$\Psi_n \in \text{LOCC}\left(\mathcal{X}^{\otimes n}, \mathcal{Z}^{\otimes m} : \mathcal{Y}^{\otimes n}, \mathcal{W}^{\otimes m}\right) \quad (6.215)$$
对于 $m = \lfloor \alpha n \rfloor$，使得
$$\lim_{n \to \infty} F(V_m \tau^{\otimes m} V_m^*, \Psi_n(U_n \rho^{\otimes n} U_n^*)) = 1. \quad (6.216)$$

**定义 6.40.** 设 $\text{X}$ 和 $\text{Y}$ 是具有相关复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的寄存器，并且 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 是 $(\text{X, Y})$ 的状态。关于状态 $\rho$，对于配对 $(\text{X:Y})$ 的纠缠成本 $E_C(\text{X:Y})$ 是指满足以下条件的所有非负实数 $\alpha \geq 0$ 的下确界：存在一系列 LOCC 通道 $\{\Phi_n : n \in \mathbb{N}\}$，其中
$$\Phi_n \in \text{LOCC}\left(\mathcal{Z}^{\otimes m}, \mathcal{X}^{\otimes n} : \mathcal{W}^{\otimes m}, \mathcal{Y}^{\otimes n}\right) \quad (6.217)$$
对于 $m = \lceil \alpha n \rceil$，使得
$$\lim_{n \to \infty} F(U_n \rho^{\otimes n} U_n^*, \Phi_n(V_m \tau^{\otimes m} V_m^*)) = 1. \quad (6.218)$$

直观上，无论选择何种 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$，纠缠成本都应该至少与可提取的纠缠量一样大，否则可以从给定状态的副本中重复提取状态 $\tau$ 的副本，使用 $\rho$ 产生更多的 $\rho$ 的副本，并无限重复这个过程，最终从有限数量的 $\rho$ 的副本中产生任意数量的 $\tau$ 的副本。这样的“纠缠工厂”肯定不能仅通过局部操作和经典通信实现。下面的命题证实了这种直觉。

**命题 6.41.** 设 $\text{X}$ 和 $\text{Y}$ 是寄存器。对于每对状态 $(\text{X, Y})$，成立 $E_D(\text{X : Y}) \leq E_C(\text{X : Y})$。

证明：假设 $k > m$，且 $k, m$ 和 $n$ 是非负整数，则
$$\begin{aligned} \Phi_{n} & \in \operatorname{LOCC}\left(\mathcal{Z}^{\otimes m}, \mathcal{X}^{\otimes n}: \mathcal{W}^{\otimes m}, \mathcal{Y}^{\otimes n}\right) \\ \Psi_{n} & \in \operatorname{LOCC}\left(\mathcal{X}^{\otimes n}, \mathcal{Z}^{\otimes k}: \mathcal{Y}^{\otimes n}, \mathcal{W}^{\otimes k}\right) \end{aligned} \quad (6.219)$$
是 LOCC 通道。成立
$$V_{m} \tau^{\otimes m} V_{m}^{*} \in \text{Ent}\left(\mathcal{Z}^{\otimes m}: \mathcal{W}^{\otimes m}\right) \quad (6.220)$$
因此，考虑到组合 $\Psi_{n} \Phi_{n}$ 是一个 LOCC（因此是可分离的）通道，定理 6.25 暗示
$$\left(\Psi_{n} \Phi_{n}\right)\left(V_{m} \tau^{\otimes m} V_{m}^{*}\right) \in \text{Ent}\left(\mathcal{Z}^{\otimes k}: \mathcal{W}^{\otimes k}\right) \quad (6.221)$$
根据命题 6.16，成立
$$\begin{aligned} F\left(\left(\Psi_{n} \Phi_{n}\right)\left(V_{m} \tau^{\otimes m} V_{m}^{*}\right), V_{k} \tau^{\otimes k} V_{k}^{*}\right)^{2} &= \left\langle\left(\Psi_{n} \Phi_{n}\right)\left(V_{m} \tau^{\otimes m} V_{m}^{*}\right), V_{k} \tau^{\otimes k} V_{k}^{*}\right\rangle \\ &\leq 2^{m-k} \leq \frac{1}{2} . \end{aligned} \quad (6.222)$$
现在，让 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y})$ 是对 $(\mathcal{X}, \mathcal{Y})$ 的任意状态，并假设 $\alpha$ 和 $\beta$ 分别是满足态 $\rho$ 的纠缠成本和可提取纠缠的非负实数。对于所有 $\varepsilon>0$，必须存在一个足够大的值 $n \in \mathbb{N}$，使得对于 $m=\lceil\alpha n\rceil$ 和 $k=\lfloor\beta n\rfloor$，存在形式为 (6.219) 的 LOCC 通道，满足以下界限：
$$\begin{aligned} F\left(\Phi_{n}\left(V_{m} \tau^{\otimes m} V_{m}^{*}\right), U_{n} \rho^{\otimes n} U_{n}^{*}\right) & >1-\varepsilon, \\ F\left(\Psi_{n}\left(U_{n} \rho^{\otimes n} U_{n}^{*}\right), V_{k} \tau^{\otimes k} V_{k}^{*}\right) & >1-\varepsilon . \end{aligned} \quad (6.223)$$
因此，根据定理 3.32，可以得出结论
$$F\left(\left(\Psi_{n} \Phi_{n}\right)\left(V_{m} \tau^{\otimes m} V_{m}^{*}\right), V_{k} \tau^{\otimes k} V_{k}^{*}\right)>1-4 \varepsilon. \quad (6.224)$$
取 $\varepsilon<1 / 8$，从上述界限可得 $k \leq m$（对于足够大的 $n$），因此 $\alpha \geq \beta$，由此可推出 $E_D(\text{X} : \text{Y}) \leq E_C(\text{X} : \text{Y})$。 $\square$

## 纯态纠缠

下一个定理证明了对于双分纯态，纠缠成本和可提取纠缠是相等的；在这两种情况下，这些度量的值与将给定纯态限制在其双分割的任一部分上得到的冯·诺伊曼熵一致。

**定理 6.42.** 设 $\text{X}$ 和 $\text{Y}$ 为寄存器。对于 $(\text{X, Y})$ 的每个纯态，有
$$E_D(\text{X} : \text{Y}) = H(\text{X}) = H(\text{Y}) = E_C(\text{X} : \text{Y}). \qquad (6.225)$$

证明：设 $u \in \mathcal{X} \otimes \mathcal{Y}$ 为一个单位向量，并考虑对 $(\text{X, Y})$ 的纯态 $uu^*$。通过 Schmidt 分解，可以写成
$$u = \sum_{a \in \Sigma} \sqrt{p(a)} x_a \otimes y_a \qquad (6.226)$$
对于某个字母表 $\Sigma$ 的选择，一个概率向量 $p \in \mathcal{P}(\Sigma)$，以及两个正交集合 $\{x_a : a \in \Sigma\} \subset \mathcal{X}$ 和 $\{y_a : a \in \Sigma\} \subset \mathcal{Y}$。有
$$\text{Tr}_{\mathcal{Y}}(uu^*) = \sum_{a \in \Sigma} p(a)x_a x_a^* \quad \text{和} \quad \text{Tr}_{\mathcal{X}}(uu^*) = \sum_{a \in \Sigma} p(a)y_a y_a^*, \qquad (6.227)$$
这意味着 $H(\text{X}) = H(p) = H(\text{Y})$。

接下来，回想一下，对于每个选择的 $\epsilon > 0$ 和 $n \in \mathbb{N}$，与 $p$ 相关的 $\epsilon$-典型字符串集合 $T_{n,\epsilon}$ 包含那些字符串 $a_1 \cdots a_n \in \Sigma^n$，满足：
$$2^{-n(H(p)+\epsilon)} < p(a_1) \cdots p(a_n) < 2^{-n(H(p)-\epsilon)}. \qquad (6.228)$$
有了这个集合，可以为每个选择的 $\epsilon > 0$ 和 $n \in \mathbb{N}$ 定义一个向量 $v_{n,\epsilon} \in \mathcal{X}^{\otimes n} \otimes \mathcal{Y}^{\otimes n}$，如下所示：
$$v_{n,\epsilon} = \sum_{a_1 \cdots a_n \in T_{n,\epsilon}} \sqrt{p(a_1) \cdots p(a_n)} x_{a_1 \cdots a_n} \otimes y_{a_1 \cdots a_n}, \qquad (6.229)$$
其中使用了简写表示：
$$x_{a_1 \cdots a_n} = x_{a_1} \otimes \cdots \otimes x_{a_n} \quad \text{和} \quad y_{a_1 \cdots a_n} = y_{a_1} \otimes \cdots \otimes y_{a_n}. \qquad (6.230)$$
为了简洁起见，还定义了一个归一化版本的向量 $v_{n,\epsilon}$：
$$w_{n,\epsilon} = \frac{v_{n,\epsilon}}{\|v_{n,\epsilon}\|}. \qquad (6.231)$$

观察到
$$2^{-n(H(p)+\varepsilon)} < \lambda_{k}\left(\operatorname{Tr}_{\mathcal{Y}^{\otimes n}}\left(v_{n, \varepsilon} v_{n, \varepsilon}^{*}\right)\right) < 2^{-n(H(p)-\varepsilon)}, \quad (6.232)$$
因此
$$\frac{2^{-n(H(p)+\varepsilon)}}{\left\|v_{n, \varepsilon}\right\|^{2}} < \lambda_{k}\left(\operatorname{Tr}_{\mathcal{Y}^{\otimes n}}\left(w_{n, \varepsilon} w_{n, \varepsilon}^{*}\right)\right) < \frac{2^{-n(H(p)-\varepsilon)}}{\left\|v_{n, \varepsilon}\right\|^{2}}, \quad (6.233)$$
对于 $k=1, \dots, |T_{n, \varepsilon}|$，而其余的特征值都为零。

现在，考虑状态 $uu^*$ 对于配对 $(\text{X}, \text{Y})$ 的纠缠成本。设 $\alpha$ 为任意实数满足 $\alpha > H(p)$，设 $\varepsilon > 0$ 足够小使得 $\alpha > H(p) + 2\varepsilon$。
记 $m = \lfloor \alpha n \rfloor$，则有 $m \geq n(H(p) + \varepsilon)$。此外，有
$$\lambda_{k}\left(\operatorname{Tr}_{\mathcal{W}^{\otimes m}}\left(V_{m} \tau^{\otimes m} V_{m}^{*}\right)\right) = 2^{-m} \quad (6.234)$$
对于 $k=1, \dots, 2^{m}$。因为
$$2^{-m} \leq 2^{-n(H(p)+\varepsilon)} \leq \frac{2^{-n(H(p)+\varepsilon)}}{\left\|v_{n, \varepsilon}\right\|^{2}}, \quad (6.235)$$
由此可见
$$\sum_{j=1}^{k} \lambda_{j}\left(\operatorname{Tr}_{\mathcal{W}^{\otimes m}}\left(V_{m} \tau^{\otimes m} V_{m}^{*}\right)\right) \leq \sum_{j=1}^{k} \lambda_{j}\left(\operatorname{Tr}_{\mathcal{Y}^{\otimes n}}\left(w_{n, \varepsilon} w_{n, \varepsilon}^{*}\right)\right) \quad (6.236)$$
对于每个 $k \in \{1, \dots, 2^{m}\}$。根据 Nielsen 定理的推论 6.38（或定理 6.37），存在一个 LOCC 通道
$$\Phi_{n} \in \operatorname{LOCC}\left(\mathcal{Z}^{\otimes m}, \mathcal{X}^{\otimes n} : \mathcal{W}^{\otimes m}, \mathcal{Y}^{\otimes n}\right) \quad (6.237)$$
使得
$$\Phi_{n}\left(V_{m} \tau^{\otimes m} V_{m}^{*}\right) = w_{n, \varepsilon} w_{n, \varepsilon}^{*}. \quad (6.238)$$
由于
$$F\left(U_{n} (uu^*)^{\otimes n} U_{n}^{*}, w_{n, \varepsilon} w_{n, \varepsilon}^{*}\right)^{2} = \sum_{a_{1} \cdots a_{n} \in T_{n, \varepsilon}} p(a_{1}) \cdots p(a_{n}), \quad (6.239)$$
当 $n$ 趋近于无穷大时，它趋近于 1，因此 $E_c(\text{X} : \text{Y}) \leq \alpha$，由此推得 $E_c(\text{X} : \text{Y}) \leq H(p)$。

接下来，考虑关于状态 $uu^*$ 的 $(\mathcal{X}, \mathcal{Y})$ 的可提取纠缠度。如果 $\text{H}(p) = 0$，则没有什么需要证明的，因为可提取纠缠度是平凡非负的，因此在此之后将假设 $\text{H}(p) > 0$。

设 $\alpha$ 为一个小于 $\text{H}(p)$ 的实数，$\varepsilon \in (0, 1)$ 足够小，使得 $\alpha < \text{H}(p) - 2\varepsilon$。对于除了有限多个值之外的所有值 $n \in \mathbb{N}$，有 $-\varepsilon n < \log(1 - \varepsilon)$，由此可得

$$m = \lfloor \alpha n \rfloor \leq n(\text{H}(p) - \varepsilon) + \log(1 - \varepsilon), \quad (6.240)$$

因此

$$\frac{2^{-n(\text{H}(p) - \varepsilon)}}{1 - \varepsilon} \leq 2^{-m}。 \quad (6.241)$$

当数量

$$\| v_{n, \varepsilon} \|^2 = \sum_{a_1 \cdots a_n \in T_{n, \varepsilon}} p(a_1) \cdots p(a_n) \quad (6.242)$$

在极限情况下趋近于 1 时，可以得出

$$\frac{2^{-n(\text{H}(p) - \varepsilon)}}{\| v_{n, \varepsilon} \|^2} \leq 2^{-m} \quad (6.243)$$

对于除了有限多个选择的 $n \in \mathbb{N}$。

现在，考虑任意满足 (6.243) 的 $n$ 的选择（其中 $m = \lfloor \alpha n \rfloor$ 像往常一样）。因此有

$$\sum_{j=1}^k \lambda_j \left( \text{Tr}_{\mathcal{Y}^{\otimes n}} \left( w_{n, \varepsilon} w_{n, \varepsilon}^* \right) \right) \leq \sum_{j=1}^k \lambda_j \left( \text{Tr}_{\mathcal{W}^{\otimes m}} \left( V_m \tau^{\otimes m} V_m^* \right) \right) \quad (6.244)$$

对于每个 $k \in \{1, \dots, 2^m\}$。再次使用推论 6.38，可以得出必须存在一个 LOCC 通道

$$\Phi_n \in \text{LOCC} \left( \mathcal{X}^{\otimes n}, \mathcal{Z}^{\otimes m} : \mathcal{Y}^{\otimes n}, \mathcal{W}^{\otimes m} \right) \quad (6.245)$$

使得

$$\Phi_n \left( w_{n, \varepsilon} w_{n, \varepsilon}^* \right) = V_m \tau^{\otimes m} V_m^*。 \quad (6.246)$$

利用 fidelity 函数在通道作用下的单调性（定理 3.30），可以得出

$$\begin{aligned} & F\left(\Phi_{n}\left(\mathcal{U}_{n}\left(u u^{*}\right)^{\otimes n} \mathcal{U}_{n}^{*}\right), V_{m} \tau^{\otimes m} V_{m}^{*}\right)^{2} \\ & =F\left(\Phi_{n}\left(\mathcal{U}_{n}\left(u u^{*}\right)^{\otimes n} \mathcal{U}_{n}^{*}\right), \Phi_{n}\left(w_{n, \varepsilon} w_{n, \varepsilon}^{*}\right)\right)^{2} \\ & \geq F\left(\mathcal{U}_{n}\left(u u^{*}\right)^{\otimes n} \mathcal{U}_{n}^{*}, w_{n, \varepsilon} w_{n, \varepsilon}^{*}\right)^{2} \\ & =\sum_{a_{1} \cdots a_{n} \in T_{n, \varepsilon}} p\left(a_{1}\right) \cdots p\left(a_{n}\right) . \end{aligned} \eqno (6.247)$$

不等式右侧的量在极限情况下趋近于 1，由此可得 $E_{D}(\mathcal{X} : \mathcal{Y}) \geq \alpha$，因此 $E_{D}(\mathcal{X} : \mathcal{Y}) \geq \text{H}(p)$。

已经证明

$$E_{C}(\mathcal{X} : \mathcal{Y}) \leq \text{H}(p) \leq E_{D}(\mathcal{X} : \mathcal{Y}) \text{。} \eqno (6.248)$$

不等式 $E_{D}(\mathcal{X} : \mathcal{Y}) \leq E_{C}(\mathcal{X} : \mathcal{Y})$ 由命题 6.41 成立，因此证明完成。 $\square$

**注释 6.43.** 对于给定的单位向量 $u \in \mathcal{X} \otimes \mathcal{Y}$，对于复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，(6.225) 中的量被称为纯态 $u u^*$ 的纠缠熵 (entanglement entropy of the pure state $u u^*$)。

### 6.2.3 有界纠缠和偏转置

非正式地说，定理 6.42 意味着在二分体系中所有纯态的纠缠是等价的。一个二分纯态是纠缠的，当且仅当它具有正的纠缠熵。此外，对于任意两个纠缠的纯态，必然存在一个从第一个态到第二个态的大量近似转换，这可以通过使用 LOCC 通道实现，速率由两个态的纠缠熵的比率确定。

对于混合态来说，情况更加复杂。其中一个方面是，存在着不能提取纠缠的纠缠态。这种状态中的纠缠被称为有界纠缠，不能通过 LOCC 通道将其转化为纯态纠缠。这种状态存在的事实可以通过转置映射的性质来证明。

### 偏转置和可分离性

对于任意复欧几里得空间 $\mathcal{X}$，转置映射 $T \in \text{T}(\mathcal{X})$ 被定义为

$$T(X) = X^T \tag{6.249}$$

对于所有 $X \in \text{L}(\mathcal{X})$。由于这是一个正算子映射，根据 Horodecki 准则（定理 6.10），有

$$ \left(T \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(R) \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y}) \tag{6.250} $$

对于每个可分离算子 $R \in \text{Sep}(\mathcal{X} : \mathcal{Y})$。如果 $P \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 是一个正半定算子，满足

$$ \left(T \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(P) \notin \text{Pos}(\mathcal{X} \otimes \mathcal{Y}), \tag{6.251} $$

那么可以得出结论 $P$ 不可分离。

然而，一般情况下，这个陈述的逆命题不成立。给定一个正半定算子 $P \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$，满足

$$ \left(T \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(P) \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y}), \tag{6.252} $$

不能得出结论 $P$ 可分离；下面描述了一个具有性质 (6.252) 的不可分离算子的例子。

然而，对于满足条件 (6.252) 的算子 $P \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 来说，它在某种意义上受到了很大的约束。基于这个想法，定义了 PPT 算子和 PPT 态（即 positive partial transpose 算子和态）如下。

**定义 6.44.** 对于任意复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，集合 $\text{PPT}(\mathcal{X} : \mathcal{Y})$ 被定义为满足以下条件的所有算子 $P \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$:

$$ \left(T \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(P) \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y}). \tag{6.253} $$

集合 $\text{PPT}(\mathcal{X} : \mathcal{Y})$ 的元素被称为 PPT 算子，而集合 $\text{PPT}(\mathcal{X} : \mathcal{Y}) \cap \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 的元素被称为 PPT 态。

### 不可扩展的乘积集合和不可分离的 PPT 算子

构造不可分离的 PPT 算子的一种方法涉及到不可扩展的乘积集合的概念。对于复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，形式为 $\mathcal{A} = \{u_1 \otimes v_1, \dots, u_m \otimes v_m\}$ 的正交单位向量集合 $\mathcal{A}$，如果满足以下两个条件，则为不可扩展的乘积集合：

- 1. $\mathcal{A}$ 是 $\mathcal{X} \otimes \mathcal{Y}$ 的一个真子空间（等价地，$m < \dim(\mathcal{X} \otimes \mathcal{Y})$）。
- 2. 对于每个满足 $x \in \mathcal{X}$ 和 $y \in \mathcal{Y}$ 且 $x \otimes y \perp \mathcal{A}$ 的向量选择，必须满足 $x \otimes y = 0$。

**例子 6.45.** 定义单位向量 $u_1, \dots, u_5 \in \mathcal{X}$ 和 $v_1, \dots, v_5 \in \mathcal{Y}$，其中 $\mathcal{X} = \mathbb{C}^{\mathbb{Z}_3}$，$\mathcal{Y} = \mathbb{C}^{\mathbb{Z}_3}$，定义如下：

$$\begin{aligned} u_1 &= |0\rangle, & v_1 &= \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle), \\ u_2 &= |2\rangle, & v_2 &= \frac{1}{\sqrt{2}}(|1\rangle - |2\rangle), \\ u_3 &= \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle), & v_3 &= |2\rangle, \\ u_4 &= \frac{1}{\sqrt{2}}(|1\rangle - |2\rangle), & v_4 &= |0\rangle, \\ u_5 &= \frac{1}{\sqrt{3}}(|0\rangle + |1\rangle + |2\rangle), & v_5 &= \frac{1}{\sqrt{3}}(|0\rangle + |1\rangle + |2\rangle). \end{aligned} \quad (6.255)$$

因此成立

$$\begin{aligned} u_1 \otimes v_1 &= \frac{1}{\sqrt{2}} |0\rangle \otimes (|0\rangle - |1\rangle), \\ u_2 \otimes v_2 &= \frac{1}{\sqrt{2}} |2\rangle \otimes (|1\rangle - |2\rangle), \\ u_3 \otimes v_3 &= \frac{1}{\sqrt{2}} (|0\rangle - |1\rangle) \otimes |2\rangle, \\ u_4 \otimes v_4 &= \frac{1}{\sqrt{2}} (|1\rangle - |2\rangle) \otimes |0\rangle, \\ u_5 \otimes v_5 &= \frac{1}{3} (|0\rangle + |1\rangle + |2\rangle) \otimes (|0\rangle + |1\rangle + |2\rangle). \end{aligned} \quad (6.256)$$

通过检查，集合 $\{ u_1 \otimes v_1, \dots, u_5 \otimes v_5 \}$ 是正交的。如果 $x \in \mathcal{X}$ 且 $y \in \mathcal{Y}$ 满足

$$\langle x \otimes y, u_k \otimes v_k \rangle = \langle x, u_k \rangle \langle y, v_k \rangle = 0 \quad (6.257)$$

对于 $k=1, \dots, 5$，那么必须至少有 3 个不同的选择使得 $\langle x, u_k \rangle = 0$ 或者至少有 3 个不同的选择使得 $\langle y, v_k \rangle = 0$。由于每 3 个不同的 $u_k$ 选择都张成了整个 $\mathcal{X}$，每 3 个不同的 $v_k$ 选择都张成了整个 $\mathcal{Y}$，因此有 $x \otimes y = 0$。因此集合 $\{ u_1 \otimes v_1, \dots, u_5 \otimes v_5 \}$ 是一个不可扩展的乘积集。

投影到正交于不可扩展乘积集的子空间上必须同时是 PPT 和纠缠的，正如以下定理所述。

**定理 6.46.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，令
$$\{ u_1 \otimes v_1, \dots, u_m \otimes v_m \} \quad (6.258)$$
为 $\mathcal{X} \otimes \mathcal{Y}$ 中的不可扩展乘积集，并定义
$$\Pi = \sum_{k=1}^m u_k u_k^* \otimes v_k v_k^* \quad (6.259)$$
有以下关系
$$\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - \Pi \in \text{PPT}(\mathcal{X} : \mathcal{Y}) \setminus \text{Sep}(\mathcal{X} : \mathcal{Y}). \quad (6.260)$$

**证明.** 根据 $\{ u_1 \otimes v_1, \dots, u_m \otimes v_m \}$ 是正交集的假设，可以得出结论 $\{ \overline{u}_1 \otimes v_1, \dots, \overline{u}_m \otimes v_m \}$ 也是一个正交归一集合。由此可得

$$(T \otimes \mathbb{1}_{L(\mathcal{Y})})(\Pi) = \sum_{k=1}^m \overline{u}_k u_k^\top \otimes v_k v_k^* \quad (6.261)$$

是一个投影算子，因此

$$(T \otimes \mathbb{1}_{L(\mathcal{Y})})(\Pi) \le \mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}}. \quad (6.262)$$

因为

$$(T \otimes \mathbb{1}_{L(\mathcal{Y})})(\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}}) = \mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}}, \quad (6.263)$$

可以得到包含关系

$$(T \otimes \mathbb{1}_{L(\mathcal{Y})})(\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - \Pi) \in \text{Pos}(\mathcal{X} \otimes \mathcal{Y}). \quad (6.264)$$

现在，为了得出矛盾，假设

$$\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - \Pi \in \text{Sep}(\mathcal{X} : \mathcal{Y}), \eqno (6.265)$$

这意味着

$$\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - \Pi = \sum_{a \in \Sigma} x_a x_a^* \otimes y_a y_a^* \eqno (6.266)$$

对于某个字母表 $\Sigma$ 和集合 $\{x_a : a \in \Sigma\} \subset \mathcal{X}$ 以及 $\{y_a : a \in \Sigma\} \subset \mathcal{Y}$。它成立

$$\begin{aligned} \sum_{k=1}^m & \sum_{a \in \Sigma} |\langle x_a \otimes y_a, u_k \otimes v_k \rangle|^2 \\ &= \sum_{k=1}^m (u_k \otimes v_k)^* (\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - \Pi) (u_k \otimes v_k) = 0, \end{aligned} \eqno (6.267)$$

因此 $\langle x_a \otimes y_a, u_k \otimes v_k \rangle = 0$ 对于每个 $a \in \Sigma$ 和 $k \in \{1, \dots, m\}$。根据 $\{u_1 \otimes v_1, \dots, u_m \otimes v_m\}$ 是一个不可扩展的乘积集的假设，得出对于每个 $a \in \Sigma, x_a \otimes y_a = 0$，因此

$$\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - \Pi = 0. \eqno (6.268)$$

然而，这与假设 $m < \text{dim}(\mathcal{X} \otimes \mathcal{Y})$ 相矛盾。因此

$$\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{Y}} - \Pi \notin \text{Sep}(\mathcal{X} : \mathcal{Y}), \eqno (6.269)$$

这完成了证明。 $\square$

### PPT 态没有可提取的纠缠

PPT 态可能并不总是可分离的，但在某些方面表现出类似可分离态的性质。其中一种性质是它们与每个最大纠缠态的重叠很小。下一个命题，类似于命题 6.16，揭示了这一事实。

**命题 6.47.** 设 $Y \in \text{L}(\mathcal{Y}, \mathcal{X})$ 是一个满足 $\|Y\| \le 1$ 的算子，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。对于每个算子 $P \in \text{PPT}(\mathcal{X} : \mathcal{Y})$，有

$$\langle \text{vec}(Y) \text{vec}(Y)^*, P \rangle \le \text{Tr}(P). \eqno (6.270)$$

证明。观察到可以写成
$$\text{vec}(Y) = (\mathbb{1}_{\mathcal{X}} \otimes Y^{\text{T}}) \text{vec}(\mathbb{1}_{\mathcal{X}}), \quad (6.271)$$
这意味着
$$(\text{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(\text{vec}(Y) \text{vec}(Y)^*) = (\mathbb{1}_{\mathcal{X}} \otimes Y^{\text{T}}) W (\mathbb{1}_{\mathcal{X}} \otimes Y^{\text{T}})^* \quad (6.272)$$
对于 $W \in \text{U}(\mathcal{X} \otimes \mathcal{X})$ 表示 $\mathcal{X} \otimes \mathcal{X}$ 上的交换算子。它成立
$$\begin{aligned} \langle \text{vec}(Y) \text{vec}(Y)^*, P \rangle &= \langle (\text{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(\text{vec}(Y) \text{vec}(Y)^*), (\text{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(P) \rangle \\ &\le \| (\text{T} \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(P) \|_1 \\ &= \text{Tr}(P); \end{aligned} \quad (6.273)$$
第一个等式是因为转置映射是它自己的伴随和逆映射，不等式是因为算子 (6.272) 的谱范数最多为 1，第二个等式是根据假设 $P \in \text{PPT}(\mathcal{X}: \mathcal{Y})$ 以及观察到转置映射保持迹。

$\square$

**例子 6.48.** 类似于例子 6.17，让 $\Sigma$ 是一个字母表，令 $n = |\Sigma|$，令 $\mathcal{X} = \mathbb{C}^\Sigma$ 和 $\mathcal{Y} = \mathbb{C}^\Sigma$。定义一个密度算子 $\tau \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 作为
$$\tau = \frac{1}{n} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{a,b} = \frac{1}{n} \text{vec}(\mathbb{1}) \text{vec}(\mathbb{1})^*, \quad (6.274)$$
其中 $\mathbb{1}$ 表示在 $\mathbb{C}^\Sigma$ 上的单位算子，可以看作是集合 $\text{L}(\mathcal{Y}, \mathcal{X})$ 的一个元素。对于每个 PPT 密度算子
$$\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y}) \cap \text{PPT}(\mathcal{X}: \mathcal{Y}), \quad (6.275)$$
成立
$$\langle \tau, \rho \rangle = \frac{1}{n} \langle \text{vec}(\mathbb{1}) \text{vec}(\mathbb{1})^*, \rho \rangle \le \frac{1}{n} \quad (6.276)$$
根据命题 6.47，对于它们与最大纠缠态 $\tau$ 的重叠，PPT 算子以类似的方式受到限制，与可分离算子相似。

命题 6.47 与以下命题的结合，该命题陈述可分离映射（因此也是 LOCC 通道）将 PPT 算子映射为 PPT 算子，导致了 PPT 态的可提取纠缠等于零的证明。

## 命题 6.49
设 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$ 为复欧几里得空间，假设 $P \in \text{PPT}(\mathcal{X} : \mathcal{Y})$ 是一个 PPT 算子，$\Phi \in \text{SepCP}(\mathcal{X}, \mathcal{Z} : \mathcal{Y}, \mathcal{W})$ 是一个可分离映射。则 $\Phi(P) \in \text{PPT}(\mathcal{Z} : \mathcal{W})$。

证明。对于任意选择的算子 $A \in \text{L}(\mathcal{X}, \mathcal{Z})$ 和 $B \in \text{L}(\mathcal{Y}, \mathcal{W})$，有
$$(\Gamma \otimes \mathbb{1}_{\text{L}(\mathcal{W})}) \left( (A \otimes B) P (A \otimes B)^* \right) = (A \otimes \bar{B}) \left( (\Gamma \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}) (P) \right) (A \otimes \bar{B})^* \in \text{Pos}(\mathcal{Z} \otimes \mathcal{W}), \quad (6.277)$$
由于 $P \in \text{PPT}(\mathcal{X} : \mathcal{Y})$。由于 $\Phi$ 是可分离的，因此有
$$\Phi(X) = \sum_{a \in \Sigma} (A_a \otimes B_a) X (A_a \otimes B_a)^* \quad (6.278)$$
对于所有 $X \in \text{L}(\mathcal{X} \otimes \mathcal{Y})$，对于某个字母表 $\Sigma$ 和一组算子
$$\{A_a : a \in \Sigma\} \subset \text{L}(\mathcal{X}, \mathcal{Z}) \text{ 且 } \{B_a : a \in \Sigma\} \subset \text{L}(\mathcal{Y}, \mathcal{W}). \quad (6.279)$$
因此，有
$$(\Gamma \otimes \mathbb{1}_{\text{L}(\mathcal{W})}) (\Phi(P)) = \sum_{a \in \Sigma} (A_a \otimes \bar{B}_a) \left( \Gamma \otimes \mathbb{1}_{\text{L}(\mathcal{Y})} \right) (P) (A_a \otimes \bar{B}_a)^* \quad (6.280)$$
是一个正半定算子，因此 $\Phi(P) \in \text{PPT}(\mathcal{Z} : \mathcal{W})$，如所需。 $\square$

## 定理 6.50
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为寄存器，并考虑一个 PPT 态
$$\rho \in \text{PPT}(\mathcal{X} : \mathcal{Y}) \cap \text{D}(\mathcal{X} \otimes \mathcal{Y}) \quad (6.281)$$
对于配对 $(\mathcal{X}, \mathcal{Y})$，关于态 $\rho$，有 $E_{\text{D}}(\mathcal{X} : \mathcal{Y}) = 0$。

证明。设 $\Gamma = \{0, 1\}$，设 $\mathcal{Z} = \mathbb{C}^\Gamma$ 和 $\mathcal{W} = \mathbb{C}^\Gamma$，设 $\tau \in \text{D}(\mathcal{Z} \otimes \mathcal{W})$ 被定义为
$$\tau = \frac{1}{2} \sum_{a,b \in \Gamma} E_{a,a} \otimes E_{b,b} \quad (6.282)$$
设 $n$ 和 $m$ 为任意正整数，考虑任意 LOCC 通道
$$\Phi \in \text{LOCC} \left( \mathcal{X}^{\otimes n}, \mathcal{Z}^{\otimes m} : \mathcal{Y}^{\otimes n}, \mathcal{W}^{\otimes m} \right) \quad (6.283)$$
并回忆起算子 $U_n$ 和 $V_m$ 的定义如 (6.211) 和 (6.213) 所示。它成立这样
$$U_n \rho^{\otimes n} U_n^* \in \text{PPT}\left(\mathcal{X}^{\otimes n} : \mathcal{Y}^{\otimes n}\right) \quad (6.284)$$
因此
$$\Phi(U_n \rho^{\otimes n} U_n^*) \in \text{PPT}\left(\mathcal{Z}^{\otimes m} : \mathcal{W}^{\otimes m}\right) \quad (6.285)$$
根据命题 6.49，可以得出结论
$$F\left(V_m \tau^{\otimes m} V_m^*, \Phi(U_n \rho^{\otimes n} U_n^*)\right) \leq 2^{-\frac{m}{2}} \leq \frac{1}{\sqrt{2}} . \quad (6.286)$$
由此可得 $E_D(X : Y) = 0. \hfill \square$

## 6.3 与纠缠相关的现象

本节讨论了两个概念——传送（以及相关的密集编码概念）和非经典相关性——这些概念通常与纠缠相关，并作为纠缠可能引起的操作效应的代表。

### 6.3.1 量子隐形传态和密集编码

在量子信息的背景下，传送通常指的是通过使用一个最大纠缠的量子比特对和两个经典比特的通信来实现单比特量子通道的协议。非正式地说，传送意味着转换：

- 1 对最大纠缠的量子比特
- 2 比特的经典通信
- $\rightarrow$ 1 个量子通信比特。

传送通常与密集编码协议相关联，密集编码提供了资源之间的互补权衡；密集编码传统上指的是通过使用一个最大纠缠的量子比特对和一个单比特量子通道来实现两比特经典通道的协议。在这种情况下，建议的转换是：

- 1 对最大纠缠的量子比特
- 1 个量子通信比特
- $\rightarrow$ 2 比特的经典通信。

在这两种情况下，最大纠缠的量子比特对被用于两个经典比特和一个量子通信比特之间的转换；实质上，纠缠的量子比特对作为一种资源，允许进行这种转换。

在接下来的讨论中，将更广泛地考虑传送和密集编码。上述传统协议将作为更一般类别协议的具体实例出现。

### 传送

考虑以下情景，两个人，爱丽丝和鲍勃，通过使用纠缠和经典通信来实现理想的量子通道。

**情景 6.51 (传送).** 爱丽丝持有一个寄存器 X，鲍勃持有 Y。两个寄存器具有相同的经典状态集 $\Sigma$，而对偶态 (X, Y) 的状态是最大纠缠态
$$\tau = \frac{1}{|\Sigma|} \sum_{b,c \in \Sigma} E_{b,c} \otimes E_{b,c}. \quad (6.287)$$
爱丽丝获得一个新的寄存器 Z，其经典状态集也是 $\Sigma$，她希望将 Z 传输给鲍勃。爱丽丝和鲍勃试图通过经典通信和共享的纠缠态 $\tau$ 来完成这个任务，具体协议如下：

- 1. Alice 对这对 (Z, X) 进行测量 $\mu : \Gamma \to \text{Pos}(Z \otimes X)$，并将测量结果 $a \in \Gamma$ 发送给 Bob。
- 2. 对于 $\{\Psi_a : a \in \Gamma\} \subseteq \text{C}(Y, Z)$ 作为以 $\Gamma$ 为索引的一组通道，Bob 将通道 $\Psi_a$ 应用于 Y，对于 Alice 发送给他的任何符号 $a \in \Gamma$，将该寄存器转换为一个新的寄存器 Z。

分析表明，对于 Alice 的测量和 Bob 的通道集合的适当选择，该协议可以完成所需的任务。

**注 6.52.** 可以考虑类似于情景 6.51 的更一般的情况。例如，X, Y 和 Z 可能不共享相同的经典状态集，对 (X, Y) 的初始状态可能与 $\tau$ 不同，Alice 和 Bob 可能旨在实现一个不同于恒等通道的通道。然而，接下来的讨论将集中在情景 6.51 中描述的设置上，以简化问题。

对于给定的 Alice 的测量选择 $\mu$ 和 Bob 的通道集合 $\{\Psi_a : a \in \Gamma\}$，通过在情景 6.51 中描述的协议实现的通道 $\Phi \in \text{C}(\mathcal{Z})$ 可以表示为
$$\Phi(Z) = \frac{1}{|\Sigma|} \sum_{a \in \Gamma} \sum_{b,c \in \Sigma} \langle \mu(a), Z \otimes E_{b,c} \rangle \Psi_a(E_{b,c}) \quad (6.288)$$

以下定理提供了那些测量和通道集合的特征，使得通道 $\Phi$ 等于恒等通道，这代表了从 Alice 到 Bob 的理想量子信息传输。（定理的陈述包括了假设 $\mu$ 的测量算符都不是完全为零，这样可以更清晰地陈述特征。）

## 定理 6.53
让 $\Sigma$ 和 $\Gamma$ 为字母表，让 $\mathcal{X} = \mathbb{C}^\Sigma, \mathcal{Y} = \mathbb{C}^\Sigma$, 且 $\mathcal{Z} = \mathbb{C}^\Sigma$ 为复欧几里得空间，让 $\mu : \Gamma \to \text{Pos}(\mathcal{Z} \otimes \mathcal{X})$ 为一个测量，满足 $\mu(a) \neq 0$ 对于每个 $a \in \Gamma$，并且让 $\{\Psi_a : a \in \Gamma\} \subseteq \text{C}(\mathcal{Y}, \mathcal{Z})$ 成为一个通道的集合。以下两个陈述是等价的：

1. 对于每个 $Z \in \text{L}(\mathcal{Z})$，它成立
   $$Z = \frac{1}{|\Sigma|} \sum_{a \in \Gamma} \sum_{b,c \in \Sigma} \langle \mu(a), Z \otimes E_{b,c} \rangle \Psi_a(E_{b,c}) \quad (6.289)$$
2. 存在一个集合 $\{U_a : a \in \Gamma\} \subset \text{U}(\mathbb{C}^\Sigma)$ 的酉算子和一个概率向量 $p \in \mathcal{P}(\Gamma)$，使得
   $$\mu(a) = p(a) |\Sigma| \text{vec}(U_a) \text{vec}(U_a)^* \text{ 和 } \Psi_a(Y) = U_a Y U_a^* \quad (6.290)$$
   对于每个选择的 $a \in \Gamma$ 和 $Y \in \text{L}(\mathcal{Y})$。

定理 6.53 的证明将使用以下命题，该命题建立了形式为 $\Phi \in \text{C}(\mathcal{X})$ 的通道，对于任何复数欧几里得空间 $\mathcal{X}$，只有当 $\Phi$ 是一个酉通道时，它具有完全正的逆。

## 命题 6.54
设 $\mathcal{X}$ 是一个复数欧几里得空间，设 $\Phi \in \text{C}(\mathcal{X})$ 是一个通道，设 $\Psi \in \text{CP}(\mathcal{X})$ 是一个完全正的映射，满足 $\Phi\Psi = \mathbb{1}_{\text{L}(\mathcal{X})}$。存在一个酉算子 $U \in \text{U}(\mathcal{X})$ 使得
$$\Phi(X) = U^*XU \text{ 和 } \Psi(X) = UXU^* \quad (6.291)$$
对于所有 $X \in \text{L}(\mathcal{X})$。

证明。由于 $\Psi$ 是完全正的，并且显然非零，它的 Choi 算子 $J(\Psi)$ 是一个非零的正半定算子。根据谱定理 (推论 1.4)，因此可以写成
$$J(\Psi) = \sum_{k=1}^r \text{vec}(A_k) \text{vec}(A_k)^* \quad (6.292)$$
对于 $r = \text{rank}(J(\Psi))$ 和 $\{A_1, \dots, A_r\} \subset \text{L}(\mathcal{X})$ 是一个正交集合非零算子。因此，有
$$\sum_{k=1}^r (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})}) (\text{vec}(A_k) \text{vec}(A_k)^*) = (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})})(J(\Psi)) = J(\Phi\Psi) = \text{vec}(\mathbb{1}_{\mathcal{X}}) \text{vec}(\mathbb{1}_{\mathcal{X}})^*. \quad (6.293)$$
由于 $\text{vec}(\mathbb{1}_{\mathcal{X}}) \text{vec}(\mathbb{1}_{\mathcal{X}})^*$ 的秩为一，且每个算子
$$(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})}) (\text{vec}(A_k) \text{vec}(A_k)^*) \quad (6.294)$$
由于 $\Phi$ 的完全正定性，它是半正定的，因此必然存在一个概率向量 $(p_1, \dots, p_r)$ 使得
$$(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})}) (\text{vec}(A_k) \text{vec}(A_k)^*) = p_k \text{vec}(\mathbb{1}_{\mathcal{X}}) \text{vec}(\mathbb{1}_{\mathcal{X}})^* \quad (6.295)$$
对于每个 $k \in \{1, \dots, r\}$。由于 $\Phi$ 保持迹，因此
$$(A_k^* A_k)^{\text{T}} = (\text{Tr} \otimes \mathbb{1}_{\text{L}(\mathcal{X})}) (\text{vec}(A_k) \text{vec}(A_k)^*) = p_k \mathbb{1}_{\mathcal{X}}, \quad (6.296)$$
因此 $A_k = \sqrt{p_k} U_k$ 对于某个选择的幺正算符 $U_k \in \text{U}(\mathcal{X})$，对于每个 $k \in \{1, \dots, r\}$。这意味着
$$(\mathbb{1}_{\mathcal{X}} \otimes U_k^{\text{T}}) J(\Phi) (\mathbb{1}_{\mathcal{X}} \otimes U_k^{\text{T}})^* = (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})}) (\text{vec}(U_k) \text{vec}(U_k)^*) = \text{vec}(\mathbb{1}_{\mathcal{X}}) \text{vec}(\mathbb{1}_{\mathcal{X}})^*, \quad (6.297)$$因此

$$J(\Phi) = \operatorname{vec}(U^*_k) \operatorname{vec}(U^*_k)^*, \quad (6.298)$$

对于每个 $k \in \{1, \dots, r\}$。由于 $\{A_1, \dots, A_r\}$ 是一组非零、正交的算子，因此它们线性无关，可以得出结论 $r = 1$ 且 $p_1 = 1$；通过设置 $U = U_1$, 命题得到证明。 $\square$

### 定理 6.53 的证明

首先假设陈述 1 成立。对于每个 $a \in \Gamma$, 定义映射 $\Xi_a \in \mathrm{T}(\mathbb{C}^{\Sigma})$ 为

$$\Xi_a(Z) = \frac{1}{|\Sigma|} \sum_{b,c \in \Sigma} \langle \mu(a), Z \otimes E_{b,c} \rangle E_{b,c}, \quad (6.299)$$

$\Xi_a$ 的 Choi 算子为

$$J(\Xi_a) = \frac{1}{|\Sigma|} W \overline{\mu(a)} W, \quad (6.300)$$

其中 $W \in \mathrm{U}(\mathbb{C}^{\Sigma} \otimes \mathbb{C}^{\Sigma})$ 表示交换算子。由于对于每个 $a \in \Gamma, J(\Xi_a)$ 是正半定的，因此 $\Xi_a$ 是完全正定的，并且根据 $\mu(a)$ 非零的假设，它还是非零的。现在第 1 个陈述可以表达为

$$\sum_{a \in \Gamma} \Psi_a \Xi_a = \mathbb{1}_{\mathrm{L}(\mathcal{Z})}, \quad (6.301)$$

这等价于

$$\sum_{a \in \Gamma} J(\Psi_a \Xi_a) = \operatorname{vec}(\mathbb{1}_{\mathcal{Z}}) \operatorname{vec}(\mathbb{1}_{\mathcal{Z}})^*. \quad (6.302)$$

由于对于每个 $a \in \Gamma$，组合 $\Psi_a \Xi_a$ 必定是完全正定且非零的，并且算子 $\operatorname{vec}(\mathbb{1}_{\mathcal{Z}}) \operatorname{vec}(\mathbb{1}_{\mathcal{Z}})^*$ 的秩为 1，因此必定存在一个概率向量 $p \in \mathcal{P}(\Gamma)$ 使得

$$J(\Psi_a \Xi_a) = p(a) \operatorname{vec}(\mathbb{1}_{\mathcal{Z}}) \operatorname{vec}(\mathbb{1}_{\mathcal{Z}})^* \quad (6.303)$$

对于每个 $a \in \Gamma$。因此，

$$\frac{(\Psi_a \Xi_a)(Z)}{p(a)} = Z \quad (6.304)$$

对于每个 $Z \in \mathrm{L}(\mathcal{Z})$。根据命题 6.54, 必然存在一个幺正算子集合 $\{U_a : a \in \Sigma\} \subset \mathrm{U}(\mathbb{C}^\Sigma)$ 使得

$$\Psi_a(Z) = U_a Z U_a^* \quad \text{和} \quad \frac{1}{p(a)} \Xi_a(Z) = U_a^* Z U_a \quad (6.305)$$

对于每个 $a \in \Gamma$ 和 $Z \in \mathrm{L}(\mathbb{C}^\Sigma)$。因此，

$$\frac{1}{|\Sigma|} W \overline{\mu(a)} W = J(\Xi_a) = p(a) \operatorname{vec}(U_a^*) \operatorname{vec}(U_a^*)^* \quad (6.306)$$

因为 $W \operatorname{vec}(A) = \operatorname{vec}(A^\top)$ 对于每个 $A \in \mathrm{L}(\mathbb{C}^\Sigma)$, 所以

$$\mu(a) = p(a) |\Sigma| \operatorname{vec}(U_a) \operatorname{vec}(U_a)^* \quad (6.307)$$

对于每个 $a \in \Gamma$。因此，陈述 1 蕴含陈述 2。

现在假设陈述 2 成立。由于 $\mu$ 被假设为一个测量，必须满足

$$|\Sigma| \sum_{a \in \Gamma} p(a) \operatorname{vec}(U_a) \operatorname{vec}(U_a)^* = \mathbb{1}_\Sigma \otimes \mathbb{1}_\Sigma \quad (6.308)$$

因此

$$\sum_{a \in \Gamma} p(a) \operatorname{vec}(U_a) \operatorname{vec}(U_a)^* = \frac{1}{|\Sigma|} \mathbb{1}_\Sigma \otimes \mathbb{1}_\Sigma \quad (6.309)$$

方程 (6.309) 所代表的算子与完全去极化通道 $\Omega \in \mathrm{C}(\mathbb{C}^\Sigma)$ 的 Choi 算子 $J(\Omega)$ 相一致。由此可得

$$\Omega(X) = \sum_{a \in \Gamma} p(a) U_a X U_a^* \quad (6.310)$$

对于每个 $X \in \mathrm{L}(\mathbb{C}^\Sigma)$。由于完全去极化通道的自然表示 $\mathrm{K}(\Omega)$ 等于算子 $\tau$ , 因此有

$$\sum_{a \in \Gamma} p(a) U_a \otimes \overline{U_a} = \mathrm{K}(\Omega) = \tau \quad (6.311)$$

根据命题 2.20, 由于 $\tau$ 在逐个取共轭的情况下不变, 因此得出

$$\sum_{a \in \Gamma} p(a) \overline{U_a} \otimes U_a = \tau \quad (6.312)$$

现在考虑通道 $\Phi \in \mathrm{C}(\mathbb{C}^{\Sigma})$ 的定义为

$$\Phi(Z) = \frac{1}{|\Sigma|} \sum_{a \in \Gamma} \sum_{b, c \in \Sigma} \langle \mu(a), Z \otimes E_{b,c} \rangle \Psi_a(E_{b,c}) \quad (6.313)$$

对于每个 $Z \in \mathrm{L}(\mathcal{Z})$。利用表达式 (6.312)，可以写成

$$\Phi(Z) = \sum_{a,b \in \Gamma} p(b) \langle \mu(a), Z \otimes \overline{U_b} \rangle \Psi_a(U_b) \quad (6.314)$$

对于每个 $Z \in \mathrm{L}(\mathcal{Z})$。通过根据 (6.290) 进行替换，得到

$$\begin{aligned} \Phi(Z) &= |\Sigma| \sum_{a,b \in \Gamma} p(a)p(b) \operatorname{vec}(U_a)^* (Z \otimes \overline{U_b}) \operatorname{vec}(U_a) U_a U_b U_a^* \\ &= |\Sigma| \sum_{a,b \in \Gamma} p(a)p(b) \langle U_a U_b U_a^*, Z \rangle U_a U_b U_a^* \end{aligned} \quad (6.315)$$

因此，通道 $\Phi$ 的自然表示 $\mathrm{K}(\Phi)$ 为

$$\begin{aligned} & |\Sigma| \sum_{a,b \in \Gamma} p(a)p(b) \operatorname{vec}(U_a U_b U_a^*) \operatorname{vec}(U_a U_b U_a^*)^* \\ &= \sum_{a \in \Gamma} p(a) (U_a \otimes \overline{U_a}) \left( |\Sigma| \sum_{b \in \Gamma} p(b) \operatorname{vec}(U_b) \operatorname{vec}(U_b)^* \right) (U_a \otimes \overline{U_a})^* \\ &= \mathbb{1}_{\Sigma} \otimes \mathbb{1}_{\Sigma} \end{aligned} \quad (6.316)$$

最后一个等式使用了 (6.309)。由此可知，$\Phi$ 等于恒等通道，因此语句 2 蕴含语句 1。 $\square$

定理 6.53 表明，每个完全去极化通道的混合酉表示都会产生一个传送协议，如下推论所述。

**推论 6.55.** 设 $\Sigma$ 和 $\Gamma$ 为字母表，设 $\{U_a : a \in \Gamma\} \subset \mathrm{U}(\mathbb{C}^{\Sigma})$ 为一组酉算子，设 $p \in \mathcal{P}(\Gamma)$ 为一个概率向量，并假设

$$\Omega(X) = \sum_{a \in \Gamma} p(a) U_a X U_a^* \quad (6.317)$$

对于每个 $X \in \mathrm{L}(\mathbb{C}^{\Sigma})$，其中 $\Omega \in \mathrm{C}(\mathbb{C}^{\Sigma})$ 表示相对于空间 $\mathbb{C}^{\Sigma}$ 的完全去极化通道。对于 $\mu : \Gamma \to \mathrm{Pos}(\mathbb{C}^{\Sigma} \otimes \mathbb{C}^{\Sigma})$ 的定义为

$$\mu(a) = p(a) |\Sigma| \operatorname{vec}(U_a) \operatorname{vec}(U_a)^* \quad (6.318)$$

对于每个 $a \in \Gamma$, 有 $\mu$ 是一个测量，而且

$$X = \frac{1}{|\Sigma|} \sum_{a \in \Gamma} \sum_{b, c \in \Sigma} \langle\mu(a), X \otimes E_{b, c}\rangle U_a E_{b, c} U_a^* \quad (6.319)$$

对于所有 $X \in \mathrm{L}(\mathbb{C}^\Sigma)$。

证明：假设对于每个 $a \in \Gamma$, 有 $p(a) > 0$, 不失一般性。否则可以定义一个字母表 $\Gamma_0 = \{a \in \Gamma : p(a) > 0\}$, 验证在这种情况下推论成立，并观察到当 $\Gamma$ 被 $\Gamma_0$ 替换时，推论的陈述等价。显然 $\mu$ 是一个测量，因为每个 $\mu(a)$ 是半正定的，并且满足

$$\sum_{a \in \Gamma} \mu(a) = \sum_{a \in \Gamma} p(a)|\Sigma| \operatorname{vec}(U_a) \operatorname{vec}(U_a)^* = |\Sigma| J(\Omega) = \mathbb{1}_\Sigma \otimes \mathbb{1}_\Sigma. \quad (6.320)$$

通过定义 $\Psi_a(X) = U_a X U_a^*$ 对于每个 $X \in \mathrm{L}(\mathbb{C}^\Sigma)$ 和 $a \in \Gamma$, 可以得出定理 6.53 的第 2 个陈述是成立的。这意味着该定理的第 1 个陈述成立，这等价于 (6.319), 从而完成了证明。 $\square$

### 例子 6.56
让 $\Sigma = \{0, 1\}$ 表示二进制字母表，让 $\Gamma = \Sigma \times \Sigma$。为了方便起见，将 $\Gamma$ 的元素视为长度为 2 的二进制字符串。

定义 $p \in \mathcal{P}(\Gamma)$ 为 $p(00)=p(01)=p(10)=p(11)=1/4$, 并定义 $U_{00}, U_{01}, U_{10}, U_{11}$ 为单位算子 $\mathrm{U}(\mathbb{C}^\Sigma)$ 如下：

$$\begin{aligned} U_{00} &= \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad U_{01} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}, \\ U_{10} &= \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad U_{11} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}. \end{aligned} \quad (6.321)$$

算子 $U_{00}, U_{01}, U_{10}, U_{11}$ 与作用在空间 $\mathbb{C}^\Sigma$ 上的离散 Weyl 算子相一致（如第 4.1.2 节所解释），并提供了完全去极化信道 $\Omega \in \mathrm{C}(\mathbb{C}^\Sigma)$ 的混合-单位实现：

$$\frac{1}{4} \sum_{a, b \in \Sigma} U_{ab} X U_{ab}^* = \frac{\operatorname{Tr}(X)}{2} \mathbb{1} \quad (6.322)$$

对于每个 $X \in \mathrm{L}(\mathbb{C}^{\Sigma})$。因此，通过将 $\mu : \Gamma \to \operatorname{Pos}(\mathbb{C}^{\Sigma} \otimes \mathbb{C}^{\Sigma})$ 定义为测量：

$$\begin{aligned} \mu(00) &= \frac{\operatorname{vec}(U_{00}) \operatorname{vec}(U_{00})^*}{2} = u_{00} u_{00}^*, \\ \mu(01) &= \frac{\operatorname{vec}(U_{01}) \operatorname{vec}(U_{01})^*}{2} = u_{01} u_{01}^*, \\ \mu(10) &= \frac{\operatorname{vec}(U_{10}) \operatorname{vec}(U_{10})^*}{2} = u_{10} u_{10}^*, \\ \mu(11) &= \frac{\operatorname{vec}(U_{11}) \operatorname{vec}(U_{11})^*}{2} = u_{11} u_{11}^*, \end{aligned} \quad (6.323)$$

其中

$$\begin{aligned} u_{00} &= \frac{e_{00} + e_{11}}{\sqrt{2}}, \quad u_{01} = \frac{e_{00} - e_{11}}{\sqrt{2}}, \\ u_{10} &= \frac{e_{01} + e_{10}}{\sqrt{2}}, \quad u_{11} = \frac{e_{01} - e_{10}}{\sqrt{2}}, \end{aligned} \quad (6.324)$$

并设置 $\Psi_{ab}(X) = U_{ab} X U_{ab}^*$ 对于每个 $X \in \mathrm{L}(\mathbb{C}^{\Sigma})$ 和 $a, b \in \Sigma$，可以得到一个如情景 6.51 所描述的传送协议。实际上，得到的协议等同于传统的传送概念，其中使用一个理想的单量子比特通道通过一个最大纠缠的量子比特对和两个经典比特的通信来实现。

### 例子 6.57
前面的例子可以按以下方式推广。对于任何正整数 $n$，令 $\Sigma = \mathbb{Z}_n$，令 $\Gamma = \Sigma \times \Sigma$，以及集合 $\{U_{ab} : a, b \in \Sigma\} \subset \mathrm{U}(\mathbb{C}^{\Sigma})$ 为离散 Weyl 算子在 $\mathbb{C}^{\Sigma}$ 上作用。通过将 $\mu : \Gamma \to \operatorname{Pos}(\mathbb{C}^{\Sigma} \otimes \mathbb{C}^{\Sigma})$ 定义为测量：

$$\mu(ab) = \frac{\operatorname{vec}(U_{ab}) \operatorname{vec}(U_{ab})^*}{n} \quad (6.327)$$

对于每个 $a, b \in \Sigma$，设置 $\Psi_{ab}(X) = U_{ab} X U_{ab}^*$ 对于每个 $X \in \mathrm{L}(\mathbb{C}^{\Sigma})$，再次获得一个如情景 6.51 中描述的传送协议。

在前两个示例中描述的传送协议中，必须传输的不同经典符号的数量等于被传送的量子系统中经典状态的平方。这是最优的，如下推论所述。

**推论 6.58.** 假设 $\Sigma$ 和 $\Gamma$ 是字母表，$\mu : \Gamma \to \operatorname{Pos}(\mathbb{C}^\Sigma \otimes \mathbb{C}^\Sigma)$ 是一个测量，而 $\{\Psi_a : a \in \Gamma\} \subseteq \operatorname{C}(\mathbb{C}^\Sigma)$ 是一组通道，使得

$$X = \frac{1}{|\Sigma|} \sum_{a \in \Gamma} \sum_{b,c \in \Sigma} \langle \mu(a), X \otimes E_{b,c} \rangle \Psi_a(E_{b,c}) \quad (6.329)$$

对于每个 $X \in \mathrm{L}(\mathbb{C}^\Sigma)$。则成立 $|\Gamma| \ge |\Sigma|^2$。

证明：根据定理 6.53，可以得出

$$\mu(a) = p(a) |\Sigma| \operatorname{vec}(U_a) \operatorname{vec}(U_a)^* \quad (6.330)$$

对于每个 $a \in \Gamma$，对于某个概率向量 $p \in \mathcal{P}(\Gamma)$ 和一组幺正算子 $\{U_a : a \in \Gamma\} \subset \mathrm{U}(\mathbb{C}^\Sigma)$。每个算子 $\mu(a)$ 的秩最多为一，而

$$\sum_{a \in \Gamma} \mu(a) = \mathbb{1}_\Sigma \otimes \mathbb{1}_\Sigma \quad (6.331)$$

具有秩 $|\Sigma|^2$。由此可得 $|\Gamma| \ge |\Sigma|^2$，如所需。 $\square$

## 密集编码

与上面的传送讨论类似，可以考虑一个情景，即爱丽丝和鲍勃通过共享纠缠态和量子通信来实现一个理想的经典信道。

**情景 6.59（密集编码）。** 爱丽丝持有一个寄存器 X，鲍勃持有 Y。两个寄存器具有相同的经典状态集 $\Sigma$，而对偶态 (X, Y) 的状态是最大纠缠态：

$$\tau = \frac{1}{|\Sigma|} \sum_{b,c \in \Sigma} E_{b,c} \otimes E_{b,c}. \quad (6.332)$$

假设爱丽丝获得一个经典寄存器 Z，其状态集由某个字母表 $\Gamma$ 给出。她希望通过以下协议将经典状态 $a \in \Gamma$ 的 Z 传输给鲍勃：1. 对于 $\{\Psi_a : a \in \Gamma\} \subset \text{C}(\mathcal{X})$，其中 $\Gamma$ 是索引集合，爱丽丝在 $\mathcal{X}$ 上执行 $\Psi_a$ 并将该寄存器发送给鲍勃。
2. 鲍勃在对偶态 $(\mathcal{X}, \mathcal{Y})$ 上应用测量 $\mu : \Gamma \to \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$，并将得到的测量结果 $b \in \Gamma$ 解释为爱丽丝传输的结果。

并不奇怪，存在这样的协议，可以按预期工作——当 $\Gamma$ 不大于 $\Sigma$ 时，任务就变得非常简单。更有趣的是，在 $\Gamma$ 等于 $\Sigma \times \Sigma$ 的情况下，存在这种形式的协议可以完美地工作。

以下命题证明了，只要单位算子是从 $\Sigma \times \Sigma$ 的索引集合中均匀选择的，就可以从任意的混合单元实现完全去极化信道中导出一种密集编码协议。

## 命题 6.60

设 $\Sigma$ 是一个字母表，$\Gamma = \Sigma \times \Sigma$，$\mathcal{X} = \mathbb{C}^{\Sigma}$，且

$$\tau = \frac{1}{|\Sigma|} \sum_{c, d \in \Sigma} E_{c,d} \otimes E_{c,d} \eqno (6.333)$$

假设 $\{U_a : a \in \Gamma\} \subset \text{U}(\mathcal{X})$ 是一组单位算子。

$$\Omega(X) = \frac{1}{|\Sigma|^2} \sum_{a \in \Gamma} U_a X U_a^* \eqno (6.334)$$

对于所有的 $X \in \text{L}(\mathcal{X})$，其中 $\Omega \in \text{C}(\mathcal{X})$ 是完全去极化通道，关于空间 $\mathcal{X}$。
对于 $\{\Psi_a : a \in \Gamma\} \subset \text{C}(\mathcal{X})$ 作为一组通道的定义

$$\Psi_a(X) = U_a X U_a^* \eqno (6.335)$$

对于每个 $a \in \Gamma$ 和 $X \in \text{L}(\mathcal{X})$，以及 $\mu : \Gamma \to \text{Pos}(\mathcal{X} \otimes \mathcal{X})$ 的定义

$$\mu(a) = \frac{\text{vec}(U_a) \text{vec}(U_a)^*}{|\Sigma|} \eqno (6.336)$$

对于每个 $a \in \Gamma$，它成立 $\mu$ 是一个测量和

$$\langle \mu(a), (\Psi_b \otimes \mathbb{1}_{\text{L}(\mathcal{X})})(\tau) \rangle = \begin{cases} 1 & \text{如果 } a = b \\ 0 & \text{如果 } a \neq b \end{cases} \eqno (6.337)$$

对于所有的 $a, b \in \Gamma$。

证明：它成立

$$\sum_{a \in \Gamma} \mu(a) = \frac{1}{|\Sigma|} \sum_{a \in \Gamma} \operatorname{vec}(U_a) \operatorname{vec}(U_a)^* = |\Sigma|J(\Omega) = \mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{X}}. \quad (6.338)$$ 

由于每个算子 $\mu(a)$ 显然是半正定的，所以 $\mu$ 是一个测量。对于每个 $a \in \Gamma$, 有

$$\begin{aligned} & \langle \mu(a), (\Psi_a \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(\tau) \rangle \\ & \quad = \frac{1}{|\Sigma|^2} \langle \operatorname{vec}(U_a) \operatorname{vec}(U_a)^*, \operatorname{vec}(U_a) \operatorname{vec}(U_a)^* \rangle = 1. \end{aligned} \quad (6.339)$$ 

因为 $(\Psi_b \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(\tau)$ 对于每个 $b \in \Gamma$, 是一个密度算子，所以

$$\langle \mu(a), (\Psi_b \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(\tau) \rangle = 0 \quad (6.340)$$ 

对于 $a \neq b$，这完成了证明。 $\square$

## 例子 6.61

如同例子 6.56，让 $\Sigma = \{0, 1\}$，让 $\Gamma = \Sigma \times \Sigma$，并定义幺正算子 $U_{00}, U_{01}, U_{10}, U_{11} \in \mathrm{U}(\mathbb{C}^\Sigma)$ 如下：

$$\begin{aligned} U_{00} &= \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, & U_{01} &= \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}, \\ U_{10} &= \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, & U_{11} &= \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}. \end{aligned} \quad (6.341)$$ 

由于算子 $U_{00}, U_{01}, U_{10}, U_{11}$ 提供了完全去极化信道的混合幺正实现，通过取 $\mu : \Gamma \to \operatorname{Pos}(\mathbb{C}^\Sigma \otimes \mathbb{C}^\Sigma)$ 为所定义的测量

$$\begin{aligned} \mu(00) &= \frac{\operatorname{vec}(U_{00}) \operatorname{vec}(U_{00})^*}{2}, & \mu(01) &= \frac{\operatorname{vec}(U_{01}) \operatorname{vec}(U_{01})^*}{2}, \\ \mu(10) &= \frac{\operatorname{vec}(U_{10}) \operatorname{vec}(U_{10})^*}{2}, & \mu(11) &= \frac{\operatorname{vec}(U_{11}) \operatorname{vec}(U_{11})^*}{2}, \end{aligned} \quad (6.342)$$ 

并且对于每个 $X \in \mathrm{L}(\mathbb{C}^\Sigma)$，设置 $\Psi_{ab}(X) = U_{ab} X U_{ab}^*$，如示例 6.56 中所述，可以得到一种密集编码协议，如场景 6.59 中所述。所得到的协议等效于传统的密集编码概念，其中使用一个最大纠缠的双比特（ebit）和一个比特的通信来实现一个理想的两比特经典信道。

类比于先前描述的更一般类型的传送协议，可以考虑对于任意选择的字母表 $\Gamma$，而不是 $\Gamma = \Sigma \times \Sigma$，密集编码协议的能力。特别地，假设 Alice 的信道由集合 $\{\Psi_a : a \in \Gamma\}$ 给出，对于任意字母表 $\Gamma$，并且 Alice 希望发送给 Bob 的符号 $a \in \Gamma$ 是根据概率向量 $p \in \mathcal{P}(\Gamma)$ 随机选择的。在 Bob 进行测量之前，对于对 (X, Y) 的状态，可以用集合来描述 $\eta : \Gamma \to \text{Pos}(\mathcal{X} \otimes \mathcal{X})$ 定义为

$$\eta(a) = \frac{p(a)}{|\Sigma|} \sum_{b,c \in \Sigma} \Psi_a(E_{b,c}) \otimes E_{b,c} \qquad (6.343)$$

对于所有的 $a \in \Gamma$。以下定理给出了当集合的 Holevo 信息 $\chi(\eta)$ 达到其可能的最大值 $2 \log(|\Sigma|)$ 时的特征。

## 定理 6.62

设 $\Sigma$ 和 $\Gamma$ 为字母表，设 $p \in \mathcal{P}(\Gamma)$ 为概率向量，使得对于所有的 $a \in \Gamma, p(a) > 0$，并设 $\{\Psi_a : a \in \Gamma\} \subseteq \text{C}(\mathbb{C}^{\Sigma})$ 为一组通道。以下两个陈述等价：

1. 对于集合 $\eta : \Gamma \to \text{Pos}(\mathbb{C}^\Sigma \otimes \mathbb{C}^\Sigma)$ 定义为
   $$\eta(a) = \frac{p(a)}{|\Sigma|} \sum_{b,c \in \Sigma} \Psi_a(E_{b,c}) \otimes E_{b,c} \qquad (6.344)$$
   对于所有的 $a \in \Gamma$，有 $\chi(\eta) = 2 \log(|\Sigma|)$。
2. 存在一个集合 $\{U_a : a \in \Gamma\} \subset \text{U}(\mathbb{C}^\Sigma)$，其中
   $$\Omega(Y) = \sum_{a \in \Gamma} p(a) U_a Y U_a^* \qquad (6.345)$$
   对于所有的 $Y \in \text{L}(\mathbb{C}^\Sigma)$，其中 $\Omega \in \text{C}(\mathbb{C}^\Sigma)$ 表示相对于空间 $\mathbb{C}^\Sigma$ 的完全去极化通道，使得对于每个选择的 $a \in \Gamma$ 和 $X \in \text{L}(\mathbb{C}^\Sigma)$，有 $\Psi_a(X) = U_a X U_a^*$。

证明：由 (6.344) 定义的集合 $\eta$ 的霍列沃信息是

$$\begin{aligned} \chi(\eta) &= \text{H}\left( \sum_{a \in \Gamma} \frac{p(a)}{|\Sigma|} \sum_{b,c \in \Sigma} \Psi_a(E_{b,c}) \otimes E_{b,c} \right) \\ &\quad - \sum_{a \in \Gamma} p(a) \text{H}\left( \frac{1}{|\Sigma|} \sum_{b,c \in \Sigma} \Psi_a(E_{b,c}) \otimes E_{b,c} \right) \end{aligned} \qquad (6.346)$$

也可以写成

$$\chi(\eta) = \text{H}\left( \sum_{a \in \Gamma} p(a) \frac{\text{J}(\Psi_a)}{|\Sigma|} \right) - \sum_{a \in \Gamma} p(a) \text{H}\left( \frac{\text{J}(\Psi_a)}{|\Sigma|} \right). \quad (6.347)$$

在假设 $\chi(\eta) = 2 \log(|\Sigma|)$ 的情况下, 必须成立

$$\text{H}\left( \sum_{a \in \Gamma} p(a) \frac{\text{J}(\Psi_a)}{|\Sigma|} \right) = 2 \log(|\Sigma|) \quad \text{和} \quad \text{H} \left( \frac{\text{J}(\Psi_a)}{|\Sigma|} \right) = 0 \quad (6.348)$$

对于每个 $a \in \Gamma$。对于每个 $a \in \Sigma$, $\text{J}(\Psi_a)$ 的秩都等于 1, 并且由于每个 $\Psi_a$ 都是一个通道, 因此必然存在一个集合 $\{U_a : a \in \Gamma\} \subset \text{U}(\mathbb{C}^\Sigma)$, 使得对于每个 $X \in \text{L}(\mathbb{C}^\Sigma)$ 和每个 $a \in \Gamma, \Psi_a(X) = U_a X U_a^*$ 成立。(6.348)的左边等价于

$$\sum_{a \in \Gamma} p(a) \frac{\text{J}(\Psi_a)}{|\Sigma|} = \frac{\mathbb{1} \otimes \mathbb{1}}{|\Sigma|^2}, \quad (6.349)$$

这意味着

$$\sum_{a \in \Gamma} p(a) \text{vec}(U_a) \text{vec}(U_a)^* = \frac{\mathbb{1} \otimes \mathbb{1}}{|\Sigma|} = \text{J}(\Omega), \quad (6.350)$$

因此

$$\sum_{a \in \Gamma} p(a) U_a Y U_a^* = \Omega(Y) \quad (6.351)$$

对于所有 $Y \in \text{L}(\mathbb{C}^\Sigma)$。因此, 陈述 1 暗示了陈述 2。

在假设陈述 2 成立的情况下, 霍列沃信息 $\chi(\eta)$ 可以直接计算如下:

$$\begin{aligned} \chi(\eta) & = \text{H}\left( \sum_{a \in \Gamma} \frac{p(a)}{|\Sigma|} \sum_{b, c \in \Sigma} \Psi_a(E_{b, c}) \otimes E_{b, c} \right) \\ & \quad - \sum_{a \in \Gamma} p(a) \text{H}\left( \frac{1}{|\Sigma|} \sum_{b, c \in \Sigma} \Psi_a(E_{b, c}) \otimes E_{b, c} \right) \\ & = \text{H}\left( \frac{\mathbb{1} \otimes \mathbb{1}}{|\Sigma|^2} \right) - \sum_{a \in \Gamma} p(a) \text{H}\left( \frac{\text{vec}(U_a) \text{vec}(U_a)^*}{|\Sigma|} \right) \\ & = 2 \log(|\Sigma|). \end{aligned} \quad (6.352)$$

因此, 陈述 2 暗示了陈述 1, 从而完成了证明。 $\square$

### 6.3.2 非经典相关性

纠缠的定义，作为不可分离性的缺失，并不直接通过可观察的物理现象来表示。然而，纠缠与可能存在于两个或多个物理系统的分离部分上进行的测量结果之间的相关性之间存在着根本的联系。在考虑这种联系时，参考以下情景会很有帮助。

**场景 6.63.** 两个个体，爱丽丝和鲍勃，共享一个复合寄存器 (X, Y)，爱丽丝持有 X，鲍勃持有 Y。两个事件同时发生：

1. 爱丽丝接收一个输入符号，来自一个固定字母表 $\Sigma_A$，她必须从一个固定字母表 $\Gamma_A$ 中产生一个输出符号。
2. 鲍勃接收一个输入符号，来自一个固定字母表 $\Sigma_B$，他必须从一个固定字母表 $\Gamma_B$ 中产生一个输出符号。

爱丽丝和鲍勃在接收到输入符号后不能相互通信。他们产生的输出符号可能是概率性的，可能是通过对 X 或 Y 中的一个寄存器进行测量得到的。

下面的讨论主要涉及通过对共享纠缠态进行测量所产生的爱丽丝和鲍勃的输出分布集合，与可能由初始状态产生的相关性进行比较。在这种情况下，(X, Y) 是可分离的。

### 相关算子

在特定情况下，艾丽斯和鲍勃产生的输出分布，涵盖所有输入符号对，可以由一个单一算子来描述

$$C \in \text{L}(\mathbb{R}^{\Sigma_A \times \Gamma_A}, \mathbb{R}^{\Sigma_B \times \Gamma_B}) \eqno(6.353)$$

定义为 $C((a,c), (b,d))$ 是艾丽斯和鲍勃输出的概率 $(c,d) \in \Gamma_A \times \Gamma_B$, 假设给定输入对 $(a,b) \in \Sigma_A \times \Sigma_B$。

这样的算子必须满足一定的约束条件。例如，为了使 C 表示一组概率分布，每个条目必须是非负实数，并且必须满足

$$\sum_{(c, d) \in \Gamma_A \times \Gamma_B} C((a, c), (b, d))=1 \quad (6.354)$$

对于每一对 $(a, b) \in \Sigma_A \times \Sigma_B$, 附加的限制是由于假设艾丽斯和鲍勃是分开的并且不能通信。

## 定义 6.64

让 $\Sigma_A, \Sigma_B, \Gamma_A$, 和 $\Gamma_B$ 是字母表，且

$$C \in \text{L}\left(\mathbb{R}^{\Sigma_A \times \Gamma_A}, \mathbb{R}^{\Sigma_B \times \Gamma_B}\right) \quad (6.355)$$

是一个算子。

1. 如果且仅当它采取以下形式时，称 C 是一个**确定性相关性算子**：
   $$C=\sum_{(a, b) \in \Sigma_A \times \Sigma_B} E_{a, b} \otimes E_{f(a), g(b)}, \quad (6.356)$$
   或者等价地
   $$C((a, c), (b, d))=\begin{cases} 1 & \text{如果 } c=f(a) \text{ 且 } d=g(b) \\ 0 & \text{否则} \end{cases} \quad (6.357)$$
   对于某些函数 $f: \Sigma_A \to \Gamma_A$ 和 $g: \Sigma_B \to \Gamma_B$。如果且仅如果 C 是确定性相关算子的凸组合，那么 C 是**概率相关算子**。

2. 如果存在复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，一个状态 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$，以及两个测量集合 $\{\mu_a: a \in \Sigma_A\}$ 和 $\{\nu_b: b \in \Sigma_B\}$, 则算子 C 是**量子相关算子**，形式如下：
   $$\mu_a: \Gamma_A \to \operatorname{Pos}(\mathcal{X}) \text{ 和 } \nu_b: \Gamma_B \to \operatorname{Pos}(\mathcal{Y}), \quad (6.358)$$
   使得
   $$C((a, c), (b, d))=\langle \mu_a(c) \otimes \nu_b(d), \rho \rangle \quad (6.359)$$
   对于每个 $a \in \Sigma_A, b \in \Sigma_B, c \in \Gamma_A$ 和 $d \in \Gamma_B$。

### 例子 6.65
让 $\Sigma_{\mathrm{A}}, \Sigma_{\mathrm{B}}, \Gamma_{\mathrm{A}}$, 和 $\Gamma_{\mathrm{B}}$ 都等于二进制字母表 $\Sigma=\{0,1\}$, 让 $\mathcal{X}=\mathbb{C}^{\Sigma}$ 和 $\mathcal{Y}=\mathbb{C}^{\Sigma}$, 定义 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{Y})$ 为最大纠缠态

$$\rho=\frac{1}{2} \sum_{a, b \in \Sigma} E_{a, b} \otimes E_{a, b}, \quad (6.360)$$

并定义测量 $\mu_{0}, \mu_{1}: \Gamma_{\mathrm{A}} \rightarrow \operatorname{Pos}(\mathcal{X})$ 和 $\nu_{0}, \nu_{1}: \Gamma_{\mathrm{B}} \rightarrow \operatorname{Pos}(\mathcal{Y})$ 作为

$$\begin{aligned} \mu_{0}(0)&=\Pi_{0}, & \mu_{0}(1)&=\Pi_{\pi / 2}, \\ \mu_{1}(0)&=\Pi_{\pi / 4}, & \mu_{1}(1)&=\Pi_{3 \pi / 4}, \\ \nu_{0}(0)&=\Pi_{\pi / 8}, & \nu_{0}(1)&=\Pi_{5 \pi / 8}, \\ \nu_{1}(0)&=\Pi_{7 \pi / 8}, & \nu_{1}(1)&=\Pi_{3 \pi / 8}, \end{aligned} \quad (6.361)$$

对于

$$\Pi_{\theta}=\begin{pmatrix} \cos ^{2}(\theta) & \cos (\theta) \sin (\theta) \\ \cos (\theta) \sin (\theta) & \sin ^{2}(\theta) \end{pmatrix}. \quad (6.362)$$

等价地, 这些测量算子如下所示:

$$\begin{aligned} \mu_{0}(0)&=\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}, & \mu_{0}(1)&=\begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}, \\ \mu_{1}(0)&=\frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}, & \mu_{1}(1)&=\frac{1}{2}\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}, \\ \nu_{0}(0)&=\frac{1}{4}\begin{pmatrix} 2+\sqrt{2} & \sqrt{2} \\ \sqrt{2} & 2-\sqrt{2} \end{pmatrix}, & \nu_{0}(1)&=\frac{1}{4}\begin{pmatrix} 2-\sqrt{2} & -\sqrt{2} \\ -\sqrt{2} & 2+\sqrt{2} \end{pmatrix}, \\ \nu_{1}(0)&=\frac{1}{4}\begin{pmatrix} 2+\sqrt{2} & -\sqrt{2} \\ -\sqrt{2} & 2-\sqrt{2} \end{pmatrix}, & \nu_{1}(1)&=\frac{1}{4}\begin{pmatrix} 2-\sqrt{2} & \sqrt{2} \\ \sqrt{2} & 2+\sqrt{2} \end{pmatrix}. \end{aligned} \quad (6.363)$$

对于这个选择的 $\rho$, 并且因为上述每个测量算子都有实数项, 有

$$\left\langle\mu_{a}(c) \otimes \nu_{b}(d), \rho\right\rangle=\frac{1}{2}\left\langle\mu_{a}(c), \nu_{b}(d)\right\rangle \quad (6.364)$$

一个计算显示由 (6.359) 定义的量子相关算子为

$$C = \frac{1}{8} \begin{pmatrix} 2+\sqrt{2} & 2-\sqrt{2} & 2+\sqrt{2} & 2-\sqrt{2} \\ 2-\sqrt{2} & 2+\sqrt{2} & 2-\sqrt{2} & 2+\sqrt{2} \\ 2+\sqrt{2} & 2-\sqrt{2} & 2-\sqrt{2} & 2+\sqrt{2} \\ 2-\sqrt{2} & 2+\sqrt{2} & 2+\sqrt{2} & 2-\sqrt{2} \end{pmatrix}. \quad (6.365)$$

很快将证明算子 $C$ 不是一个概率相关算子。

### 例子 6.66
让 $\Sigma_{\rm A}, \Sigma_{\rm B}, \Gamma_{\rm A}$ 和 $\Gamma_{\rm B}$ 都等于二进制字母表。有 16 个确定性相关算子，与 16 个可能的函数对 $(f, g)$ 相对应，这些函数具有形式 $f : \Sigma_{\rm A} \to \Gamma_{\rm A}$ 和 $g : \Sigma_{\rm B} \to \Gamma_{\rm B}$。作为矩阵，这些算子如下：

$$\begin{pmatrix} 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}, \begin{pmatrix} 1 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 1 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{pmatrix},$$
$$\begin{pmatrix} 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 \end{pmatrix}, \begin{pmatrix} 1 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 \end{pmatrix}, \begin{pmatrix} 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 1 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 \end{pmatrix}, \quad (6.366)$$
$$\begin{pmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 \\ 1 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{pmatrix},$$
$$\begin{pmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 \end{pmatrix}, \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 \end{pmatrix}.$$

## 贝尔不等式

根据其定义，所有形式的概率相关算子的集合

$$C \in L\left(\mathbb{R}^{\Sigma_{\rm A} \times \Gamma_{\rm A}}, \mathbb{R}^{\Sigma_{\rm B} \times \Gamma_{\rm B}}\right) \quad (6.367)$$

是凸的。实际上，这个集合由一个有限集的凸包给出，因为有有限多个相同形式的确定性相关算子。由于这个事实，所有形式为 (6.367) 的概率相关算子的集合是紧致的。因此，根据分离超平面定理（定理 1.11），如果一个算子

$$D \in L\left(\mathbb{R}^{\Sigma_A \times \Gamma_A}, \mathbb{R}^{\Sigma_B \times \Gamma_B}\right) \quad (6.368)$$

不是概率相关算子，那么必定存在一个算子

$$K \in L\left(\mathbb{R}^{\Sigma_A \times \Gamma_A}, \mathbb{R}^{\Sigma_B \times \Gamma_B}\right) \quad (6.369)$$

和一个实数 $\alpha$，使得

$$\langle K, D \rangle > \alpha \text{ 且 } \langle K, C \rangle \leq \alpha \quad (6.370)$$

对于所有形式为 (6.367) 的概率相关算子 $C$。对于固定的算子 $K$ 和实数 $\alpha$，不等式 $\langle K, C \rangle \leq \alpha$ 传统上被称为贝尔不等式，假设对于每个形式为 (6.367) 的概率相关算子 $C$ 都成立。当这种情况发生时，不等式 $\langle K, D \rangle > \alpha$ 被称为贝尔不等式的违反，如果对于某个选择的量子相关算子 $D$ 成立。贝尔不等式违反的示例可以方便地证明某些相关算子不是概率相关的，正如下面的例子所说明的。

### 例子 6.67（克劳泽-霍恩-西蒙-霍尔特不等式）
令 $\Sigma_A, \Sigma_B, \Gamma_A$ 和 $\Gamma_B$ 都等于二进制字母表 $\Sigma = \{0, 1\}$, 并定义

$$K \in L\left(\mathbb{R}^{\Sigma_A \times \Gamma_A}, \mathbb{R}^{\Sigma_B \times \Gamma_B}\right) \quad (6.371)$$

作为

$$K = \begin{pmatrix} 1 & -1 & 1 & -1 \\ -1 & 1 & -1 & 1 \\ 1 & -1 & -1 & 1 \\ -1 & 1 & 1 & -1 \end{pmatrix}. \quad (6.372)$$

对于每个确定性相关性算子

$$C \in L\left(\mathbb{R}^{\Sigma_A \times \Gamma_A}, \mathbb{R}^{\Sigma_B \times \Gamma_B}\right) \quad (6.373)$$

它成立

$$\langle K, C \rangle \leq 2, \quad (6.374)$$ 

这可以通过检查例子 6.66 中的 16 个确定性相关性算子来验证。由线性性可知，对于 $C$ 为任意概率相关性算子，同样的不等式成立。另一方面，量子相关性算子

$$D = \frac{1}{8} \begin{pmatrix} 2+\sqrt{2} & 2-\sqrt{2} & 2+\sqrt{2} & 2-\sqrt{2} \\ 2-\sqrt{2} & 2+\sqrt{2} & 2-\sqrt{2} & 2+\sqrt{2} \\ 2+\sqrt{2} & 2-\sqrt{2} & 2-\sqrt{2} & 2+\sqrt{2} \\ 2-\sqrt{2} & 2+\sqrt{2} & 2+\sqrt{2} & 2-\sqrt{2} \end{pmatrix} \quad (6.375)$$ 

在例子 6.65 中描述的满足

$$\langle K, D \rangle = 2\sqrt{2}. \quad (6.376)$$ 

这证明了 $D$ 不是一个概率相关性算子。

## 二值测量之间的相关性

对于给定的字母选择 $\Sigma_A, \Sigma_B, \Gamma_A$ 和 $\Gamma_B$，以及一个算子

$$K \in L \left( \mathbb{R}^{\Sigma_A \times \Gamma_A}, \mathbb{R}^{\Sigma_B \times \Gamma_B} \right) \quad (6.377)$$ 

在某些情况下，确定形式为 $\langle K, C \rangle$ 的所有量子相关性算子上优化的最大值显然非常困难

$$C \in L \left( \mathbb{R}^{\Sigma_A \times \Gamma_A}, \mathbb{R}^{\Sigma_B \times \Gamma_B} \right). \quad (6.378)$$ 

然而，有一类有趣的算子 $K$ 可以解决这个问题。这是一类输出字母 $\Gamma_A$ 和 $\Gamma_B$ 都等于二值字母 $\Sigma = \{0, 1\}$ 的算子，$K$ 的形式为

$$K = M \otimes \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix} \quad (6.379)$$ 

对于某个算子的选择

$$M \in L \left( \mathbb{R}^{\Sigma_B}, \mathbb{R}^{\Sigma_A} \right). \quad (6.380)$$

当考虑到贝尔不等式和违背时，形式为 (6.379) 的算子有一个简单的解释——它们有效地将值 $M(a, b)$ 分配给爱丽丝和鲍勃输出相等的二值答案事件，并将值 $-M(a, b)$ 分配给他们的输出不同的事件，对于每对可能的问题 $(a, b)$。

以下定理，即 Tsirelson 定理，为考虑中的问题提供了基础。

### 定理 6.68 (Tsirelson定理)
设 $X \in L\left(\mathbb{R}^{\Sigma_B}, \mathbb{R}^{\Sigma_A}\right)$ 为一个算子，对于字母 $\Sigma_A$ 和 $\Sigma_B$。以下陈述是等价的:

- 1. 存在复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，一个状态 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$，以及两个集合 $\{A_a : a \in \Sigma_A\} \subset \text{Herm}(\mathcal{X})$ 和 $\{B_b : b \in \Sigma_B\} \subset \text{Herm}(\mathcal{Y})$ 的算子，满足 $\|A_a\| \leq 1, \|B_b\| \leq 1$，使得
$$X(a, b) = \langle A_a \otimes B_b, \rho \rangle \qquad (6.381)$$
对于每个 $a \in \Sigma_A$ 和 $b \in \Sigma_{B}$。

- 2. 在额外要求下，命题 1 成立，即对于某个字母表 $\Gamma$，有 $\mathcal{X} = \mathbb{C}^{\Gamma}, \mathcal{Y} = \mathbb{C}^{\Gamma}$，以及
$$\rho = \frac{1}{|\Gamma|} \sum_{c,d \in \Gamma} E_{c,d} \otimes E_{c,d}, \qquad (6.382)$$
并且进一步要求集合中的算符
$$\{A_a : a \in \Sigma_A\} \text{ 和 } \{B_b : b \in \Sigma_B\} \qquad (6.383)$$
是幺正的（除了是厄米的）。

- 3. 存在算符
$$P \in \text{Pos}(\mathbb{C}^{\Sigma_A}) \text{ 和 } Q \in \text{Pos}(\mathbb{C}^{\Sigma_B}) \qquad (6.384)$$
满足 $P(a, a) = 1$ 和 $Q(b, b) = 1$ 对于每个 $a \in \Sigma_A$ 和 $b \in \Sigma_B$，且
$$\begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \in \text{Pos}(\mathbb{C}^{\Sigma_A} \oplus \mathbb{C}^{\Sigma_B}). \qquad (6.385)$$ 

- 4. 存在两个集合 $\{u_a : a \in \Sigma_A\}$ 和 $\{v_b : b \in \Sigma_B\}$ 的单位向量，其元素来自于空间 $\mathbb{R}^{\Sigma_A} \oplus \mathbb{R}^{\Sigma_B}$，使得
$$X(a, b) = \langle u_a, v_b \rangle \qquad (6.386)$$
对于每个 $a \in \Sigma_A$ 和 $b \in \Sigma_B$。

这个定理的证明将使用一组称为Weyl-Brauer运算符的酉和厄米算符。

**定义 6.69**。令 $m$ 为正整数，令 $\Gamma = \{0, 1\}$ 表示二进制字母表，令 $\mathcal{Z} = \mathbb{C}^{\Gamma}$。Weyl-Brauer 运算符 $V_0, \ldots, V_{2m} \in \mathcal{L}(\mathcal{Z}^{\otimes m})$ 关于阶数 $m$ 的定义如下：

$$V_0 = \sigma_z^{\otimes m} \quad (6.387)$$

和

$$\begin{aligned} V_{2k-1} &= \sigma_z^{\otimes(k-1)} \otimes \sigma_x \otimes \mathbb{1}^{\otimes(m-k)}, \\ V_{2k} &= \sigma_z^{\otimes(k-1)} \otimes \sigma_y \otimes \mathbb{1}^{\otimes(m-k)}, \end{aligned} \quad (6.388)$$

对于 $k = 1, \ldots, m$，其中 $\mathbb{1}$ 表示 $\mathcal{Z}$ 上的单位算子，$\sigma_x, \sigma_y$ 和 $\sigma_z$ 由Pauli算子给出。以矩阵形式，这些算子如下：

$$\mathbb{1} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \sigma_x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \sigma_y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \sigma_z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}. \quad (6.389)$$

**例 6.70**。在 $m=3$ 的情况下，Weyl-Brauer算子 $V_0, \ldots, V_6$ 是

$$\begin{aligned} V_0 &= \sigma_z \otimes \sigma_z \otimes \sigma_z \\ V_1 &= \sigma_x \otimes \mathbb{1} \otimes \mathbb{1} \\ V_2 &= \sigma_y \otimes \mathbb{1} \otimes \mathbb{1} \\ V_3 &= \sigma_z \otimes \sigma_x \otimes \mathbb{1} \quad (6.390) \\ V_4 &= \sigma_z \otimes \sigma_y \otimes \mathbb{1} \\ V_5 &= \sigma_z \otimes \sigma_z \otimes \sigma_x \\ V_6 &= \sigma_z \otimes \sigma_z \otimes \sigma_y. \end{aligned}$$

一个总结Weyl-Brauer算子性质的命题，与Tsirelson定理的证明相关。

**命题 6.71**。设 $m$ 是一个正整数，$V_0, \ldots, V_{2m}$ 表示阶数为 $m$ 的Weyl-Brauer算子，$(\alpha_0, \ldots, \alpha_{2m}), (\beta_0, \ldots, \beta_{2m}) \in \mathbb{R}^{2m+1}$ 是实数向量。有以下结论：

$$\left( \sum_{k=0}^{2m} \alpha_k V_k \right)^2 = \left( \sum_{k=0}^{2m} \alpha_k^2 \right) \mathbb{1}^{\otimes m} \quad (6.391)$$

和

$$\frac{1}{2^m}\left\langle\sum_{j=0}^{2m} \alpha_j V_j, \sum_{k=0}^{2m} \beta_k V_k\right\rangle=\sum_{k=0}^{2m} \alpha_k \beta_k . \tag{6.392}$$

**证明**。Pauli算子成对反对易：

$$\sigma_x \sigma_y=-\sigma_y \sigma_x, \quad \sigma_x \sigma_z=-\sigma_z \sigma_x, \text{ 以及 } \sigma_y \sigma_z=-\sigma_z \sigma_y. \tag{6.393}$$

通过检查Weyl-Brauer算子的定义，可以得出结论 $V_0, \ldots, V_{2m}$ 也成对反对易：

$$V_j V_k=-V_k V_j \tag{6.394}$$

对于不同的选择 $j, k \in\{0, \ldots, 2 m\}$。此外，每个 $V_k$ 既是酉的又是厄米的，因此 $V_k^2=\mathbb{1}^{\otimes m}$。由此可得

$$\begin{aligned} \left(\sum_{k=0}^{2 m} \alpha_k V_k\right)^2 & =\sum_{k=0}^{2 m} \alpha_k^2 V_k^2+\sum_{0 \leq j<k \leq 2 m} \alpha_j \alpha_k\left(V_j V_k+V_k V_j\right) \\ & =\left(\sum_{k=0}^{2 m} \alpha_k^2\right) \mathbb{1}^{\otimes m} . \end{aligned} \tag{6.395}$$

此外，

$$\left\langle V_j, V_k\right\rangle= \begin{cases}2^m & \text { 如果 } j=k \\ 0 & \text { 如果 } j \neq k,\end{cases} \tag{6.396}$$

因此

$$\frac{1}{2^m}\left\langle\sum_{j=0}^{2 m} \alpha_j V_j, \sum_{k=0}^{2 m} \beta_k V_k\right\rangle=\frac{1}{2^m} \sum_{j=0}^{2 m} \sum_{k=0}^{2 m} \alpha_j \beta_k\left\langle V_j, V_k\right\rangle=\sum_{k=0}^{2 m} \alpha_k \beta_k, \tag{6.397}$$

如所需。 $\square$

### 定理 6.68 的证明

需要证明的陈述之间的蕴含关系，足以证明该定理，可以总结如下：

$$(2) \Rightarrow(1) \Rightarrow(3) \Rightarrow(4) \Rightarrow(2) . \tag{6.398}$$

显然，陈述 (2) 蕴含陈述 (1)。

假设陈述 (1) 成立，定义一个算子

$$K=\sum_{a \in \Sigma_{\mathrm{A}}} e_a \operatorname{vec}\left(\left(A_a \otimes \mathbb{1}\right) \sqrt{\rho}\right)^*+\sum_{b \in \Sigma_{\mathrm{B}}} e_b \operatorname{vec}\left(\left(\mathbb{1} \otimes B_b\right) \sqrt{\rho}\right)^*, \tag{6.399}$$

并考虑算子 $KK^* \in \text{Pos}\left(\mathbb{C}^{\Sigma_A \sqcup \Sigma_B}\right)$，可以用分块形式表示为

$$KK^* = \begin{pmatrix} P & Y \\ Y^* & Q \end{pmatrix} \tag{6.400}$$

其中 $P \in \text{Pos}(\mathbb{C}^{\Sigma_A})$，$Q \in \text{Pos}(\mathbb{C}^{\Sigma_B})$，并且 $Y \in \text{L}(\mathbb{C}^{\Sigma_B}, \mathbb{C}^{\Sigma_A})$。它成立

$$Y(a, b) = \left\langle (A_a \otimes \mathbb{1})\sqrt{\rho}, (\mathbb{1} \otimes B_b)\sqrt{\rho} \right\rangle = \langle A_a \otimes B_b, \rho \rangle = X(a, b) \tag{6.401}$$

对于每个 $a \in \Sigma_A$ 和 $b \in \Sigma_B$，因此 $Y = X$。此外，对于每个 $a \in \Sigma_A$，有

$$P(a, a) = \left\langle (A_a \otimes \mathbb{1})\sqrt{\rho}, (A_a \otimes \mathbb{1})\sqrt{\rho} \right\rangle = \langle A_a^2 \otimes \mathbb{1}, \rho \rangle \tag{6.402}$$

它必然是一个非负实数，位于区间 $[0, 1]$；通过类似的计算，可以发现对于每个 $b \in \Sigma_B$，$Q(b, b)$ 也是一个非负实数，位于区间 $[0, 1]$。可以在这个算子的每个对角线元素上加上一个非负实数，得到另一个正半定算子，使其对角线元素全为1，因此可以得出结论 (3) 成立。因此，已经证明了结论 (1) 蕴含结论 (3)。

接下来，假设结论 (3) 成立，并观察到

$$\frac{1}{2} \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} + \frac{1}{2} \begin{pmatrix} P & X \\ X^* & Q \end{pmatrix}^{\mathrm{T}} = \begin{pmatrix} \frac{P+\overline{P}}{2} & X \\ X^* & \frac{Q+\overline{Q}}{2} \end{pmatrix} \tag{6.403}$$

是一个具有实数元素的正半定算子，其所有对角线元素都等于1。定义

$$u_a = \begin{pmatrix} \frac{P+\overline{P}}{2} & X \\ X^* & \frac{Q+\overline{Q}}{2} \end{pmatrix}^{\frac{1}{2}} \begin{pmatrix} e_a \\ 0 \end{pmatrix} \text{ 和 } v_b = \begin{pmatrix} \frac{P+\overline{P}}{2} & X \\ X^* & \frac{Q+\overline{Q}}{2} \end{pmatrix}^{\frac{1}{2}} \begin{pmatrix} 0 \\ e_b \end{pmatrix} \tag{6.404}$$

由于具有实数元素的正半定算子的平方根也具有实数元素，因此可以得出 $u_a$ 和 $v_b$ 是具有实数元素的单位向量，并且还有以下关系

$$\langle u_a, v_b \rangle = X(a, b) \tag{6.405}$$

对于所有的 $a \in \Sigma_A$ 和 $b \in \Sigma_B$。因此已经证明了陈述 (3) 蕴含陈述 (4)。

最后，假设陈述 (4) 成立。令

$$m = \left\lceil \frac{|\Sigma_A| + |\Sigma_B| - 1}{2} \right\rceil, \quad (6.406)$$

使得 $2m+1 \geq |\Sigma_A| + |\Sigma_B|$, 并且让 $f : \Sigma_A \sqcup \Sigma_B \rightarrow \{0, \dots, 2m\}$ 是一个固定但任意选择的一对一函数。令 $\Gamma = \{0, 1\}$, 让 $\mathcal{Z} = \mathbb{C}^\Gamma$, 并且定义

$$A_a = \sum_{c \in \Sigma_A \sqcup \Sigma_B} u_a(c) V_{f(c)} \quad \text{和} \quad B_b = \sum_{c \in \Sigma_A \sqcup \Sigma_B} v_b(c) V_{f(c)}^\top \quad (6.407)$$

对于每个 $a \in \Sigma_A$ 和 $b \in \Sigma_B$, 其中 $V_0, \dots, V_{2m}$ 是阶数为 $m$ 的 Weyl–Brauer 算子，被视为作用于 $\mathcal{Z}^{\otimes m}$ 的算子。由于向量

$$\{u_a : a \in \Sigma_A\} \text{ 和 } \{v_b : b \in \Sigma_B\} \quad (6.408)$$

是具有实数元素的单位向量，根据命题 6.71，可以得出这些算子

$$\{A_a : a \in \Sigma_A\} \text{ 和 } \{B_b : b \in \Sigma_B\} \quad (6.409)$$

是幺正的，并且显然它们也是厄米的。定义状态

$$\tau = \frac{1}{2^m} \operatorname{vec}\left( \mathbb{1}_{\mathcal{Z}}^{\otimes m} \right) \operatorname{vec} \left( \mathbb{1}_{\mathcal{Z}}^{\otimes m} \right)^* \quad (6.410)$$

对于每个选择的 $a \in \Sigma_A$ 和 $b \in \Sigma_B$, 成立

$$\begin{aligned} \left\langle A_a \otimes B_b, \tau \right\rangle &= \frac{1}{2^m} \operatorname{Tr} \left( A_a B_b^\top \right) \\ &= \frac{1}{2^m} \sum_{c,d \in \Sigma_A \sqcup \Sigma_B} u_a(c)v_b(d) \operatorname{Tr} \left( V_{f(c)} V_{f(d)} \right) = \langle u_a, v_b \rangle, \end{aligned} \quad (6.411)$$

再次根据命题 6.71。这等价于陈述 (2)（以 $\Gamma^m$ 代替 $\Gamma$）。因此已经证明了陈述 (4) 蕴含陈述 (2)，从而完成了证明。 $\square$

作为 Tsirelson 定理（定理 6.68）的结果，存在一个半定程序用于计算内积 $\langle K, C \rangle$ 的最大值，其中 $K$ 采用形式 (6.379), $C$ 遍历所有形式的量子相关算子

$$C \in \text{L}\left( \mathbb{R}^{\Sigma_A \times \Gamma_A}, \mathbb{R}^{\Sigma_B \times \Gamma_B} \right) \quad (6.412)$$

对于 $\Sigma_{\text{A}}$ 和 $\Sigma_{\text{B}}$ 是任意字母表，且 $\Gamma_{\text{A}}$ 和 $\Gamma_{\text{B}}$ 都等于二进制字母表 $\Gamma = \{0, 1\}$。

为了理解为什么是这样的，考虑一个任意的量子相关性算子 $C$，它必须由下式给出：

$$C\begin{pmatrix} (a, c), (b, d) \end{pmatrix} = \langle \mu_a(c) \otimes \nu_b(d), \rho \rangle \tag{6.413}$$

对于每个 $a \in \Sigma_{\text{A}}$，$b \in \Sigma_{\text{B}}$，以及 $c, d \in \Gamma$，对于某些复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，一个状态 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$，以及两个测量集合 $\{\mu_a : a \in \Sigma_{\text{A}}\}$ 和 $\{\nu_b : b \in \Sigma_{\text{B}}\}$，其形式为

$$\mu_a : \Gamma \to \text{Pos}(\mathcal{X}) \text{ 和 } \nu_b : \Gamma \to \text{Pos}(\mathcal{Y})。 \tag{6.414}$$

对于形式为 (6.379) 的算子 $K$ 的某个选择 $M \in \text{L}\left(\mathbb{R}^{\Sigma_{\text{B}}}, \mathbb{R}^{\Sigma_{\text{A}}}\right)$，内积 $\langle K, C \rangle$ 的值为

$$\sum_{(a,b) \in \Sigma_{\text{A}} \times \Sigma_{\text{B}}} M(a, b) \left\langle (\mu_a(0) - \mu_a(1)) \otimes (\nu_b(0) - \nu_b(1)), \rho \right\rangle \tag{6.415}$$

现在，作用于任意复欧几里得空间的算子 $H$ 可以写成 $H = \mu(0) - \mu(1)$ 对于某个二值测量 $\mu$，当且仅当 $H$ 是厄米算子且满足 $\|H\| \leq 1$。因此，对于所有测量 $\{\mu_a : a \in \Sigma_{\text{A}}\}$ 和 $\{\nu_b : b \in \Sigma_{\text{B}}\}$，表达式 (6.415) 的优化等价于

$$\sum_{(a,b) \in \Sigma_{\text{A}} \times \Sigma_{\text{B}}} M(a, b) \langle A_a \otimes B_b, \rho \rangle \tag{6.417}$$

在所有厄米算子集合上的优化：

$$\{A_a : a \in \Sigma_{\text{A}}\} \subset \text{Herm}(\mathcal{X}) \quad \text{和} \quad \{B_b : b \in \Sigma_{\text{B}}\} \subset \text{Herm}(\mathcal{Y}) \tag{6.418}$$

且满足 $\|A_a\| \leq 1$ 和 $\|B_b\| \leq 1$，分别对于每个 $a \in \Sigma_{\text{A}}$ 和 $b \in \Sigma_{\text{B}}$。

通过对所有复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 以及密度算符 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 进行优化，可以根据定理 6.68 找到所有量子相关性算符 $C$ 的内积 $\langle K, C \rangle$ 的上确界值。

通过选择算符的所有内积 $\langle M, X\rangle$ 的上确界值 $X \in \mathrm{L}\left(\mathbb{C}^{\Sigma_{\mathrm{B}}}, \mathbb{C}^{\Sigma_{\mathrm{A}}}\right)$，对于以下式子成立：

$$\begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \in \operatorname{Pos}\left(\mathbb{C}^{\Sigma_{\mathrm{A}}} \oplus \mathbb{C}^{\Sigma_{\mathrm{B}}}\right) \tag{6.419}$$

其中 $P \in \operatorname{Pos}\left(\mathbb{C}^{\Sigma_{\mathrm{A}}}\right)$ 和 $Q \in \operatorname{Pos}\left(\mathbb{C}^{\Sigma_{\mathrm{B}}}\right)$ 满足 $P(a, a)=1$ 和 $Q(b, b)=1$ 对于每一个 $a \in \Sigma_{\mathrm{A}}$ 和 $b \in \Sigma_{\mathrm{B}}$。这样的优化直接对应于半定规划的以下原始问题：

### 原始问题

最大化：$\frac{1}{2}\langle M, X\rangle+\frac{1}{2}\langle M^*, X^*\rangle$
受限于：
$$\begin{pmatrix} P & X \\ X^* & Q \end{pmatrix} \geq 0,$$
$$\Delta(P) = \mathbb{1},$$
$$\Delta(Q) = \mathbb{1},$$
$$P \in \operatorname{Pos}\left(\mathbb{C}^{\Sigma_{\mathrm{A}}}\right),$$
$$Q \in \operatorname{Pos}\left(\mathbb{C}^{\Sigma_{\mathrm{B}}}\right),$$
$$X \in \mathrm{L}\left(\mathbb{C}^{\Sigma_{\mathrm{B}}}, \mathbb{C}^{\Sigma_{\mathrm{A}}}\right).$$

在这个问题中，$\Delta$ 指的是完全退相干通道，定义相对于 $\mathbb{C}^{\Sigma_{\mathrm{A}}}$ 或 $\mathbb{C}^{\Sigma_{\mathrm{B}}}$，并且 $\mathbb{1}$ 表示这些空间中的恒等算子，根据上下文而不产生歧义。

这个半定规划的对偶问题如下：

### 对偶问题

最小化：$\frac{1}{2} \operatorname{Tr}(Y)+\frac{1}{2} \operatorname{Tr}(Z)$
受限于：
$$\begin{pmatrix} \Delta(Y) & -M \\ -M^* & \Delta(Z) \end{pmatrix} \geq 0,$$
$$Y \in \operatorname{Herm}\left(\mathbb{C}^{\Sigma_{\mathrm{A}}}\right),$$
$$Z \in \operatorname{Herm}\left(\mathbb{C}^{\Sigma_{\mathrm{B}}}\right).$$

根据斯莱特定理（定理1.13），这个半定规划的强对偶性成立——原始问题和对偶问题都具有严格可行性。

**例子 6.72（Tsirelson 的界限）**。考虑算子

$$K = \begin{pmatrix} 1 & -1 & 1 & -1 \\ -1 & 1 & -1 & 1 \\ 1 & -1 & -1 & 1 \\ -1 & 1 & 1 & -1 \end{pmatrix} = M \otimes \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix} \tag{6.420}$$

对于

$$M = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \tag{6.421}$$

这在例子 6.67 中已经被检验过。已知 $\|M\| = \sqrt{2}$，所以

$$\begin{pmatrix} \sqrt{2}\mathbb{1} & -M \\ -M^* & \sqrt{2}\mathbb{1} \end{pmatrix} \geq 0. \tag{6.422}$$

通过在上述对偶问题中取 $Y = \sqrt{2}\mathbb{1}$ 和 $Z = \sqrt{2}\mathbb{1}$，可以得到一个可行的对偶解，其目标值为 $2\sqrt{2}$。因此，对于每个量子相关算子 $C$，得到：

$$\langle K, C \rangle \leq 2\sqrt{2} \tag{6.423}$$ 

在例子 6.67 中展示的贝尔不等式违背对于这个 $K$ 的选择是最优的。

## 6.4 练习题

**6.1.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道。证明以下三个陈述是等价的：

1. 对于每个复欧几里得空间 $\mathcal{Z}$ 和每个状态 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Z})$，都成立
   $$(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(\rho) \in \text{SepD}(\mathcal{Y} : \mathcal{Z}). \tag{6.424}$$
2. $J(\Phi) \in \text{Sep}(\mathcal{Y} : \mathcal{X})$。
3. 存在一个字母表 $\Sigma$，一个测量 $\mu : \Sigma \rightarrow \operatorname{Pos}(\mathcal{X})$，以及一个状态集合 $\{\sigma_a : a \in \Sigma\} \subseteq \text{D}(\mathcal{Y})$，使得
   $$\Phi(X) = \sum_{a \in \Sigma} \langle \mu(a), X \rangle \sigma_a \tag{6.425}$$
   对于所有 $X \in \text{L}(\mathcal{X})$。

满足这些条件的信道被称为纠缠破坏信道（Entanglement-breaking channels）。

**6.2.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，维度均为 $n$，设 $\{U_1, \dots, U_m\} \in \text{U}(\mathcal{Y}, \mathcal{X})$ 是一组两两正交的等距映射，设 $u_k \in \mathcal{X} \otimes \mathcal{Y}$ 是定义的向量
$$u_k = \frac{1}{\sqrt{n}} \operatorname{vec}(U_k) \tag{6.426}$$
对于每个 $k \in \{1, \dots, m\}$。令 $\mu : \{1, \dots, m\} \to \operatorname{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 是一个测量使得对于每个 $k \in \{1, \dots, m\}$，都有 $\mu(k) \in \text{PPT}(\mathcal{X} : \mathcal{Y})$。证明
$$\sum_{k=1}^m \langle \mu(k), u_k u_k^* \rangle \leq n. \tag{6.427}$$
(观察到这个练习的正确解推广了定理 6.33。)

**6.3.** 令 $\mathcal{X}$ 和 $\mathcal{Y}$ 是至少维数为 2 的复欧几里得空间。证明存在定义在练习 6.1 中的纠缠破坏通道 $\Phi_0, \Phi_1 \in \text{C}(\mathcal{X}, \mathcal{Y})$，使得
$$\|\Phi_0 - \Phi_1\|_1 > \|\Phi_0(\rho) - \Phi_1(\rho)\|_1 \tag{6.428}$$
对于每个 $\rho \in \text{D}(\mathcal{X})$。这样的通道具有看似奇怪的特性，即它们破坏了纠缠，然而在纠缠态上对它们进行评估有助于区分它们。

**6.4.** 设 X 和 Y 为寄存器，设 $\rho \in \text{D}(\mathcal{X} \otimes \mathcal{Y})$ 为该对寄存器的状态。关于 $\rho$，定义了该对 (X, Y) 之间的纠缠形成度（Entanglement of formation）：
$$\text{E}_{\text{F}}(\text{X} : \text{Y}) = \inf \left\{ \sum_{a \in \Sigma} p(a) \text{H} \left( \operatorname{Tr}_{\mathcal{Y}}(u_a u_a^*) \right) : \sum_{a \in \Sigma} p(a) u_a u_a^* = \rho \right\}, \tag{6.429}$$
其中下确界是在所有字母表 $\Sigma$、概率向量 $p \in \mathcal{P}(\Sigma)$ 和一组单位向量 $\{ u_a : a \in \Sigma \} \subset \mathcal{X} \otimes \mathcal{Y}$ 的选择中进行的，需满足
$$\sum_{a \in \Sigma} p(a) u_a u_a^* = \rho. \tag{6.430}$$

(a) 证明在 (6.429) 中的下确界对于某些选择的 $\Sigma, p$ 和 $\{ u_a : a \in \Sigma \}$，当 $|\Sigma| \leq \operatorname{dim}(\mathcal{X} \otimes \mathcal{Y})^2$ 时可以达到。

(b) 证明 $\mathrm{E}_{\mathrm{D}}(X:Y) \le \mathrm{E}_{\mathrm{F}}(X:Y) \le \mathrm{E}_{\mathrm{C}}(X:Y)$。

(c) 假设 $Z$ 和 $W$ 是寄存器，$\Phi \in \mathrm{LOCC}(\mathcal{X}, \mathcal{Z}:\mathcal{Y}, \mathcal{W})$ 是一个 LOCC 通道。证明
$$\mathrm{E}_{\mathrm{F}}(Z:W)_\sigma \le \mathrm{E}_{\mathrm{F}}(X:Y)_\rho \tag{6.431}$$
其中 $\sigma = \Phi(\rho)$ 且 $\mathrm{E}_{\mathrm{F}}(X:Y)_\rho$ 和 $\mathrm{E}_{\mathrm{F}}(Z:W)_\sigma$ 分别表示状态 $\rho$ 和 $\sigma$ 对于 $(X,Y)$ 和 $(Z,W)$ 的纠缠形成度。

(d) 证明一个比 (c) 部分要求的更一般的陈述，即结论不仅适用于所有 LOCC 通道，还适用于所有形式为 $\Phi \in \mathrm{SepC}(\mathcal{X}, \mathcal{Z}:\mathcal{Y}, \mathcal{W})$ 的可分通道。

**6.5.** 设 $\Sigma$ 是一个字母表，设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，形式为 $\mathcal{X}=\mathbb{C}^\Sigma$ 和 $\mathcal{Y}=\mathbb{C}^\Sigma$，令 $n=|\Sigma|$，并考虑在例子 6.11 中定义的投影算子 $\Delta_0, \Delta_1, \Pi_0$ 和 $\Pi_1$。以下态
$$\rho_0 = \frac{\Pi_0}{\binom{n+1}{2}} \text{ 和 } \rho_1 = \frac{\Pi_1}{\binom{n}{2}} \tag{6.432}$$
是 Werner 态，而
$$\sigma_0 = \frac{\Delta_0}{n} \text{ 和 } \sigma_1 = \frac{\Delta_1}{n^2 - 1} \tag{6.433}$$
是各向同性态。

(a) 证明如果 $\mu : \{0,1\} \to \operatorname{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 是满足条件 $\mu(0), \mu(1) \in \mathrm{PPT}(\mathcal{X}:\mathcal{Y})$ 的测量，那么
$$\frac{1}{2} \langle \mu(0), \rho_0 \rangle + \frac{1}{2} \langle \mu(1), \rho_1 \rangle \le \frac{1}{2} + \frac{1}{n+1}. \tag{6.434}$$
证明存在一个 LOCC 测量 $\mu$ 满足 (6.434) 等式成立。

(b) 证明如果 $\nu : \{0,1\} \to \operatorname{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 是满足条件 $\nu(0), \nu(1) \in \mathrm{PPT}(\mathcal{X}:\mathcal{Y})$ 的测量，那么
$$\frac{1}{2} \langle \nu(0), \sigma_0 \rangle + \frac{1}{2} \langle \nu(1), \sigma_1 \rangle \le 1 - \frac{1}{2n+2}. \tag{6.435}$$
证明存在一个 LOCC 测量 $\nu$ 满足 (6.435) 等式成立。

**6.6.** 设 $N$ 和 $m$ 为正整数，并假设存在么正和厄米算子 $U_0, \dots, U_{2m} \in \mathrm{L}(\mathbb{C}^N)$ 两两反对易：对于不同的 $j, k \in \{0, \dots, 2m\}$，有 $U_j U_k = -U_k U_j$。证明集合
$$\left\{ U_0^{a_0} \cdots U_{2m}^{a_{2m}} : a_0, \dots, a_{2m} \in \{0, 1\}, a_0 + \cdots + a_{2m} \text{ 是偶数} \right\} \tag{6.436}$$
是一个正交集合，并得出结论 $N \geq 2^m$。

观察到对这个练习的正确解答意味着 Weyl-Brauer 算子具有满足上述性质所需的最小可能维度。

## 6.5 参考文献备注

纠缠现象最早在 1935 年爱因斯坦、波多尔斯基和罗森的一篇论文中被认识到 [68]，尽管在那篇论文中并没有正式定义或称之为纠缠。爱因斯坦、波多尔斯基和罗森的工作启发了薛定谔对纠缠现象的研究，并赋予了它名称；他发表了一篇德文的三部分论文 [180, 181, 182]，以及两篇相关的英文论文 [183, 184]，讨论了纠缠和其他与当时量子物理性质有关的问题。（薛定谔的德文三部分论文的英文翻译后来出版 [204]。）将纠缠与不可分离性的认同归功于 Werner [225]，他使用了“经典相关”和“EPR相关”这两个术语，而不是“可分离”和“纠缠”。

定理 6.10 中的前两个陈述的等价性由 M. Horodecki、P. Horodecki 和 R. Horodecki [116] 证明，命题 6.7 由 P. Horodecki [119] 证明。关于可分离态集合的几个基本分析事实在第 6.1.1 节中已经讨论过，在证明这些事实的论文中也有观察到。定理 6.10 中的第三个陈述与前两个的等价性在几年后由 P. Horodecki [120] 证明。一般来说，对于二分密度算子的可分离性进行计算上的困难测试是可能的，正如 Gurvits [82] 的难度结果所建议的那样。

在二分张量积空间中，任何与单位算子足够接近的算子都是可分离的，这是由 Zyczkowski、P. Horodecki、Sanpera 和 Lewenstein [237] 首次证明的。定理 6.14 是由 Gurvits 和 Barnum [83] 提出的。

局部操作和经典通信（LOCC）范式，也被称为远程实验室范式，在量子信息理论中自然产生，因为考虑了各种量子信息处理任务。最早考虑这一范式的研究者是 Peres 和 Wootters [171]，他们比较了 LOCC 测量与一般测量在信息编码为二分态的情况下的能力。Bennett、Brassard、Crépeau、Jozsa、Peres 和 Wootters [31] 提出的传送过程是最重要的 LOCC 过程之一，无论是从历史上还是从理论上来看，都是如此。

本章未讨论 LOCC 通道定义的自然扩展。特别地，本章中 LOCC 通道的定义要求 LOCC 通道是一系列单向 LOCC 通道的有限组合，对应于两个实施通道的个体之间的固定数量的经典消息传输，但也可以考虑由潜在无限数量的消息传输实现的通道。众所周知，LOCC 通道的集合，如本章中所定义的，通常对于固定的空间选择来说并不是封闭的；这是由 Chitambar、Leung、Mančinska、Ozols 和 Winter [49] 证明的（对于二分通道）。本章中所介绍的 LOCC 通道的定义是基于这些作者考虑的定义之一。

可分离通道的类别由 Vedral、Plenio、Rippin 和 Knight [212] 确定，尽管他们没有提出（首次由 Rains [174] 建议）一些可分离通道可能不是 LOCC 通道的可能性。Bennett、DiVincenzo、Fuchs、Mor、Rains、Shor、Smolin 和 Wootters [33] 证明了存在一些可分离测量不是 LOCC 测量（事实上，甚至在极限情况下也不能通过一系列 LOCC 测量逼近）。Childs、Leung、Mančinska 和 Ozols [45] 给出了这个事实的简化证明，以及一些推广。Bennett、Bernstein、Popescu 和 Schumacher [30] 定义了可提取纠缠和纠缠成本，并通过 LOCC 通道的设计和分析证明了定理 6.42，用于纠缠提取及其纯态的逆过程。（Bennett、Bernstein、Popescu 和 Schumacher 使用了“形成纠缠”而不是“纠缠成本”这个术语，但这个术语现在已经用来指代一个相关但不同的纠缠度量。）

关于一般量子态的纠缠提纯是由 Bennett、Brassard、Popescu、Schumacher、Smolin 和 Wootters [32] 以及 Bennett、DiVincenzo、Smolin 和 Wootters [36] 在同一时间内考虑的。已知每个二分纠缠态的纠缠成本都不为零 [233]。

Terhal 和 P. Horodecki 首次定义了纠缠秩 [200]，他们将其称为密度算符的 Schmidt 数（因为它推广了给定纯态的矢量表示的 Schmidt 分解中的非零项数）。他们还证明了在 LOCC 通道的作用下，一个态的纠缠秩不会增加，这是基于 Lo 和 Popescu [151] 关于纯态的相关观察，而且它通常不是关于张量积的乘性的。

定理 6.33 由 Nathanson [160] 证明，定理 6.35 由 Walgate、Short、Hardy 和 Vedral [218] 证明。

在定理 6.37 中，语句 1、2 和 3 的等价性，以及对于 LOCC 通道而不是不可分离通道的语句 4，由 Nielsen [163] 证明。Nielsen 的证明利用了每个双分体纯态变换由 LOCC 通道诱导的事实，这个事实早在 Lo 和 Popescu [151] 之前就被证明了。Gheorghiu 和 Griffiths [77] 证明了 Nielsen 定理的语句 4 与前三个语句的等价性。关于纯态的纠缠提取和成本的定理 6.42 的证明也出现在 Nielsen 的同一篇论文中。

Peres [170] 提出了计算效率高的部分转置测试用于判别可分离双分体密度算符；他观察到可分离状态必然是 PPT，而有趣的纠缠态通过这个测试被揭示出来。根据 Horodecki 准则（定理 6.10）在不久之后证明，部分转置测试能够正确地识别出所有纠缠态在两个复欧几里得空间的张量积中，维度均为 2 或者一个维度为 2 另一个维度为 3，这是基于 Størmer [198] 和 Woronowicz [232] 的工作，但是在更高维度中存在纠缠的 PPT 态 [116]。第一个明确的纠缠的 PPT 态的例子是由 P. Horodecki [119] 给出的；Bennett, DiVincenzo, Mor, Shor, Smolin 和 Terhal [34] 提出了不可扩展的乘积集构造，以及给出的具体例子。

本章节的文献注记：命题 6.49 和 定理 6.50 由 M. Horodecki、P. Horodecki 和 R. Horodecki [117] 证明。

在例子 6.56 中描述的传送过程，正如上面提到的，归功于 Bennett、Brassard、Crepeau、Josza、Peres 和 Wootters [31]。在例子 6.61 中描述的密集编码过程归功于 Bennett 和 Wiesner [40]。这些过程的各种推广已经被发现——本章中传送和密集编码的一般介绍基于 Werner 的工作 [227]。

纠缠态可能引发非经典相关性的事实是由 Bell 在一篇高度有影响力的 1964 年论文中发现的 [27]。在例子 6.67 中描述的贝尔不等式归功于 Clauser、Horn、Shimony 和 Holt [52]。一些纠缠态无法引起非经典相关性——这在特殊情况下已经被 Werner [225] 证明，即只对双分体态的两个部分进行投影测量；而对于一般测量，Barrett [23] 也进行了证明。Werner 构造的具有这种性质的纠缠态是例子 6.11 中描述的一部分。定理 6.68 是 Tsirelson [205] 提出的。

本章只介绍了关于纠缠的广泛研究中的一小部分。对于对这个主题更感兴趣的读者，可以参考 R. Horodecki, P. Horodecki, M. Horodecki, and K. Horodecki [121] 的调查报告。

## 第7章 置换不变性和酉不变测度

本章介绍了两个概念——置换不变性和酉不变测度——在量子信息理论中具有有趣的应用。对于一组相同寄存器的状态，如果在寄存器的内容进行任意置换后保持不变，则称其为置换不变的状态。酉不变测度是 Borel 测度，对于向量或算符的集合，在底层空间上的所有酉算符作用下保持不变。这两个概念是不同的，但它们之间存在联系，它们之间的相互作用在两种情况下进行计算提供了有用的工具。

### 7.1 排列不变向量和算子

本章节讨论了相同寄存器的置换不变态的性质。更一般地，可以考虑置换不变的正半定算子，以及具有任意范数的置换不变向量。

在本节的整个过程中，假设已经确定了一个字母表 $\Sigma$ 和一个正整数 $N \ge 2$，并且 $X_1, \dots, X_N$ 是共享相同经典状态集 $\Sigma$ 的寄存器序列。与复合寄存器 $(X_1, \dots, X_N)$ 相关的状态的代数性质，涉及到个别寄存器之间的置换和对称性，将是主要关注的内容。

#### 7.1.1 排列不变向量的子空间

在张量积空间中
$$X_1 \otimes \cdots \otimes X_N, \quad (7.1)$$
它等于空间 $\mathbb{C}^\Sigma$ 与自身的 $N$ 次张量积，一些向量在所有可能的张量因子 $X_1, \dots, X_N$ 之间的置换下保持不变。所有这些向量的集合形成了一个子空间，称为对称子空间。稍后将给出这个子空间的更正式的描述，在此之前，对表示空间 (7.1) 中张量因子之间的置换的算子进行简短的讨论。

**张量因子的排列**

对于每个选择的 $k \in \{1, \dots, n\}$, 与寄存器 $X_k$ 相关的复欧几里得空间 $X_k$, 如上所述，等于 $\mathbb{C}^\Sigma$, 因此任意向量 $u \in \mathbb{C}^\Sigma$ 可以被看作是任意一个空间中的元素 $X_1, \dots, X_n$。有了这个事实，可以定义一个酉算子
$$W_\pi \in U(X_1 \otimes \cdots \otimes X_n), \quad (7.2)$$
对于每个排列 $\pi \in S_n$, 通过以下操作
$$W_\pi(x_1 \otimes \cdots \otimes x_n) = x_{\pi^{-1}(1)} \otimes \cdots \otimes x_{\pi^{-1}(n)} \quad (7.3)$$
对于每个向量选择 $x_1, \dots, x_n \in \mathbb{C}^\Sigma$。当作为通道作用于状态 $\rho$ 时，算符 $W_\pi$ 的作用
$$\rho \to W_\pi \rho W_\pi^*, \quad (7.4)$$
对应于重新排列寄存器 $X_1, \dots, X_n$ 的内容按 $\pi$ 描述的方式。图 7.1 描述了这种作用的一个例子。

可以观察到
$$W_\pi W_\sigma = W_{\pi \sigma} \text{ 和 } W_\pi^{-1} = W_\pi^* = W_{\pi^{-1}} \quad (7.5)$$
对于所有置换 $\pi, \sigma \in S_n$ 成立。每个算符 $W_\pi$ 都是一个置换算符，即它是一个从集合 $\{0, 1\}$ 中取值的酉算符，因此有
$$\overline{W_\pi} = W_\pi \quad \text{and} \quad W_\pi^T = W_\pi^* \quad (7.6)$$
对于每个 $\pi \in S_n$。

图 7.1: 算子 $W_{\pi}$ 对寄存器 $(X_1, X_2, X_3, X_4)$ 的作用，当 $\pi = (1\ 2\ 3\ 4)$ 时。如果寄存器 $(X_1, X_2, X_3, X_4)$ 最初处于乘积态 $\rho = \rho_1 \otimes \rho_2 \otimes \rho_3 \otimes \rho_4$, 并且这些寄存器的内容按照 $\pi$ 所示进行了排列，则得到的状态将由 $W_\pi \rho W_\pi^*$ 给出。对于非乘积态, 算子 $W_{\pi}$ 的作用由线性性决定。

**对称子空间**

如上所述, 对于每个 $\pi \in S_n$ 的选择, $X_1 \otimes \cdots \otimes X_n$ 中的一些向量在 $W_{\pi}$ 的作用下是不变的, 并且所有这样的向量构成了一个被称为对称子空间的子空间。这个子空间将被表示为 $X_1 \textcircled{\vee} \cdots \textcircled{\vee} X_n$, 更精确地定义为
$$X_1 \textcircled{\vee} \cdots \textcircled{\vee} X_n = \left\{ x \in X_1 \otimes \cdots \otimes X_n : x = W_{\pi} x \text{ 对于每个 } \pi \in S_n \right\}. \quad (7.7)$$

以下命题说明了对称子空间的投影是 $W_{\pi}$ 的均匀线性组合, 其中 $\pi \in S_n$。这为推导关于对称子空间的其他事实提供了一个方便的起点。

**命题 7.1.** 设 $\Sigma$ 为一个字母表, 令 $X_k = \mathbb{C}^{\Sigma}$，其中 $k = 1, \dots, n$。对称子空间 $X_1 \textcircled{\vee} \cdots \textcircled{\vee} X_n$ 的投影为
$$\Pi_{X_1 \textcircled{\vee} \cdots \textcircled{\vee} X_n} = \frac{1}{n!} \sum_{\pi \in S_n} W_{\pi}. \quad (7.8)$$

证明。使用方程式 (7.5), 可以直接验证该算子
$$\Pi = \frac{1}{n!} \sum_{\pi \in S_n} W_{\pi} \quad (7.9)$$
是厄米算子且平方等于自身，说明它是一个投影算子。对于每个 $\pi \in S_n$，有 $W_\pi \Pi = \Pi$ 成立，这意味着
$$\text{im}(\Pi) \subseteq X_1 \textcircled{\vee} \dots \textcircled{\vee} X_n. \quad (7.10)$$
另一方面，对于每个 $x \in X_1 \textcircled{\vee} \dots \textcircled{\vee} X_n$，很明显有 $\Pi x = x$，因此
$$X_1 \textcircled{\vee} \dots \textcircled{\vee} X_n \subseteq \text{im}(\Pi). \quad (7.11)$$
由于 $\Pi$ 是一个投影算子，其像空间为 $X_1 \textcircled{\vee} \dots \textcircled{\vee} X_n$，命题得证。 □

接下来，将确定对称子空间 $X_1 \textcircled{\vee} \dots \textcircled{\vee} X_n$ 的一组正交基，并在此过程中确定该空间的维度。为此，使用基本组合概念会很有帮助。

首先，对于任意字母表 $\Sigma$ 和任意正整数 $n$，定义集合 $\text{Bag}(n, \Sigma)$ 为所有形如 $\phi : \Sigma \to \mathbb{N}$ (其中 $\mathbb{N} = \{0, 1, 2, \dots\}$) 且满足以下性质的函数的集合：
$$\sum_{a \in \Sigma} \phi(a) = n. \quad (7.12)$$

每个函数 $\phi \in \text{Bag}(n, \Sigma)$ 可以被看作描述一个包含总共 $n$ 个对象的袋子，每个对象都由字母表 $\Sigma$ 中的一个符号标记。对于 $\Sigma$ 中的每一个符号 $a \in \Sigma$，值 $\phi(a)$ 指定了袋子中被标记为 $a$ 的对象的数量。袋子中的对象不考虑顺序——只有每个可能标记的对象数量被函数 $\phi$ 指示。等价地，函数 $\phi \in \text{Bag}(n, \Sigma)$ 可以被解释为一个大小为 $n$ 的多重集合，其中的元素来自 $\Sigma$。

一个 $n$ 元组 $(a_1, \dots, a_n) \in \Sigma^n$ 与函数 $\phi \in \text{Bag}(n, \Sigma)$ 一致，当且仅当
$$\phi(a) = |\{k \in \{1, \dots, n\} : a = a_k\}| \quad (7.13)$$
对于每个 $a \in \Sigma$。换句话说，$(a_1, \dots, a_n)$ 与 $\phi$ 一致，当且仅当 $(a_1, \dots, a_n)$ 表示了由 $\phi$ 指定的多重集合中的一个可能的排序。对于每个 $\phi \in \text{Bag}(n, \Sigma)$，集合 $\Sigma_{\phi}^n$ 被定义为 $\Sigma^n$ 的子集，其中包含那些与 $\phi$ 一致的元素 $(a_1, \dots, a_n) \in \Sigma^n$。

这导致了 $\Sigma^n$ 的一个划分，因为每个 $n$ 元组 $(a_1, \dots, a_n) \in \Sigma^n$ 与唯一的函数 $\phi \in \text{Bag}(n, \Sigma)$ 一致。对于任意两个属于同一集合 $\Sigma_{\phi}^n$ 的 $n$ 元组
$$(a_1, \dots, a_n), (b_1, \dots, b_n) \in \Sigma_{\phi}^n \quad (7.14)$$
必须存在至少一个排列 $\pi \in S_n$ 使得
$$(a_1, \dots, a_n) = (b_{\pi(1)}, \dots, b_{\pi(n)}) \quad (7.15)$$
不同函数 $\phi \in \text{Bag}(n, \Sigma)$ 的数量由以下公式给出
$$|\text{Bag}(n, \Sigma)| = \binom{|\Sigma| + n - 1}{|\Sigma| - 1} \quad (7.16)$$
而在子集 $\Sigma_{\phi}^n$ 中，不同数组的数量由以下公式给出
$$|\Sigma_{\phi}^n| = \frac{n!}{\prod_{a \in \Sigma} (\phi(a)!)} \quad (7.17)$$
对于每个 $\phi \in \text{Bag}(n, \Sigma)$。

通过刚刚介绍的概念，可以得到对称子空间 $X_1 \textcircled{\vee} \dots \textcircled{\vee} X_n$ 的正交归一基。具体而言，对于每个 $\phi \in \text{Bag}(n, \Sigma)$，定义一个单位向量
$$u_{\phi} = |\Sigma_{\phi}^n|^{-\frac{1}{2}} \sum_{(a_1, \dots, a_n) \in \Sigma_{\phi}^n} e_{a_1} \otimes \dots \otimes e_{a_n}. \quad (7.18)$$
正如下面的命题所证明的那样，所有这些向量的集合是对称子空间的正交基。

**命题 7.2.** 设 $\Sigma$ 为一个字母表，$n$ 为一个正整数，对于每个 $k = 1, \dots, n$，定义 $X_k = \mathbb{C}^{\Sigma}$。对于每个 $\phi \in \text{Bag}(n, \Sigma)$，根据 (7.18) 定义 $u_{\phi} \in X_1 \otimes \dots \otimes X_n$。集合
$$\{u_{\phi} : \phi \in \text{Bag}(n, \Sigma)\} \quad (7.19)$$
是 $X_1 \textcircled{\vee} \cdots \textcircled{\vee} X_n$ 的正交归一基。

证明。很明显，每个向量 $u_{\phi}$ 都是单位向量。此外，对于每个选择的 $\phi, \psi \in \text{Bag}(n, \Sigma)$ 且 $\phi \neq \psi$，有
$$\Sigma_{\phi}^n \cap \Sigma_{\psi}^n = \emptyset, \quad (7.20)$$
因此 $\langle u_{\phi}, u_{\psi} \rangle = 0$。由于每个 $u_{\phi}$ 在 $W_{\pi}$ 的作用下是不变的，因此有
$$u_{\phi} \in X_{1} \textcircled{\vee} \cdots \textcircled{\vee} X_{n} \quad (7.21)$$
对于每个 $\phi \in \text{Bag}(n, \Sigma)$ 成立。

为了完成证明, 还需要证明集合 $\{u_{\phi} : \phi \in \text{Bag}(n, \Sigma)\}$ 张成了 $X_{1} \textcircled{\vee} \cdots \textcircled{\vee} X_{n}$。这个事实可以从以下观察得出：对于每个 $n$ 元组 $(a_1, \dots, a_n) \in \Sigma^n$, 都成立
$$\Pi_{X_1 \textcircled{\vee} \cdots \textcircled{\vee} X_n}\left(e_{a_1} \otimes \cdots \otimes e_{a_n}\right) = \frac{1}{n!} \sum_{\pi \in S_n} W_\pi\left(e_{a_1} \otimes \cdots \otimes e_{a_n}\right) = \left|\Sigma_\phi^n\right|^{-\frac{1}{2}} u_\phi \quad (7.23)$$
对于与该 $n$ 元组一致的唯一元素 $\phi \in \text{Bag}(n, \Sigma)$ 成立。 □

**推论 7.3.** 设 $\Sigma$ 为一个字母表, $n$ 为一个正整数, 令 $X_k = \mathbb{C}^\Sigma$ 对于 $k=1, \dots, n$。则
$$\text{dim}\left(X_{1} \textcircled{\vee} \cdots \textcircled{\vee} X_{n}\right) = \binom{|\Sigma|+n-1}{|\Sigma|-1} \quad (7.24)$$

**例子 7.4.** 假设 $n=3, \Sigma=\{0, 1\}$。以下四个向量构成 $X_1 \textcircled{\vee} X_2 \textcircled{\vee} X_3$ 的正交归一基:
$$\begin{aligned} u_0 &= e_0 \otimes e_0 \otimes e_0 \\ u_1 &= \frac{1}{\sqrt{3}}(e_0 \otimes e_0 \otimes e_1 + e_0 \otimes e_1 \otimes e_0 + e_1 \otimes e_0 \otimes e_0) \\ u_2 &= \frac{1}{\sqrt{3}}(e_0 \otimes e_1 \otimes e_1 + e_1 \otimes e_0 \otimes e_1 + e_1 \otimes e_1 \otimes e_0) \\ u_3 &= e_1 \otimes e_1 \otimes e_1 \end{aligned} \quad (7.25)$$

### 对称子空间的张量幂集

很明显, 包含关系
$$v^{\otimes n} \in X_1 \textcircled{\vee} \cdots \textcircled{\vee} X_n \quad (7.26)$$对于每个向量 $v \in \mathbb{C}^{\Sigma}$，都成立。下面的定理证明了对称子空间 $X_{1} \otimes \cdots \otimes X_{n}$ 实际上是由所有具有这种形式的向量所张成的。当 $v$ 的元素被限制在 $\mathbb{C}$ 的有限子集上时，这个事实仍然成立，只要这些集合足够大。

## 定理 7.5
设 $n$ 是一个正整数，$\Sigma$ 是一个字母表，$X_{k}=\mathbb{C}^{\Sigma}$ 对于 $k=1, \dots, n$。对于任意满足 $|\mathcal{A}| \geq n+1$ 的集合 $\mathcal{A}$，有
$$ \operatorname{span} \left\{v^{\otimes n}: v \in \mathcal{A}^{\Sigma}\right\}=X_{1} \otimes \cdots \otimes X_{n}. \tag{7.27} $$

定理 7.5 可以通过多种方式证明。其中一种证明利用了以下关于多元多项式的基本事实。

### 引理 7.6 (施瓦茨-齐皮尔)
设 $P$ 是一个多元复多项式，变量为 $Z_{1}, \ldots, Z_{m}$，它不恒为零且总次数不超过 $n$，并且 $\mathcal{A}$ 是一个非空有限复数集。有
$$ |\{(\alpha_{1}, \ldots, \alpha_{m}) \in \mathcal{A}^{m}: P(\alpha_{1}, \ldots, \alpha_{m})=0\}| \leq n|\mathcal{A}|^{m-1}. \tag{7.28} $$

证明：在 $|\mathcal{A}| \leq n$ 的情况下，引理是平凡的。因此在证明的其余部分中将假设 $|\mathcal{A}| \geq n+1$，这是对 $m$ 的归纳。当 $m=1$ 时，引理是由以下事实得出的：一个非零一元多项式最多具有 $n$ 个根。

在假设 $m \geq 2$ 的情况下，可以写成
$$ P(Z_{1}, \ldots, Z_{m})=\sum_{k=0}^{n} Q_{k}(Z_{1}, \ldots, Z_{m-1}) Z_{m}^{k}, \tag{7.29} $$
其中 $Q_{0}, \ldots, Q_{n}$ 是变量 $Z_{1}, \ldots, Z_{m-1}$ 的复数多项式，并且 $Q_{k}$ 的总次数最多为 $n-k$（对于每个 $k \in \{0, \ldots, n\}$）。固定 $k$ 为集合 $\{0, \ldots, n\}$ 中的最大值，使得 $Q_{k}$ 非零。假设 $P$ 非零，则必然存在这样的 $k$。

由于 $Q_{k}$ 的总次数最多为 $n-k$，根据归纳假设可知：
$$ |\{(\alpha_{1}, \ldots, \alpha_{m-1}) \in \mathcal{A}^{m-1}: Q_{k}(\alpha_{1}, \ldots, \alpha_{m-1}) \neq 0\}| \geq |\mathcal{A}|^{m-1}-(n-k)|\mathcal{A}|^{m-2}. \tag{7.30} $$

对于每个选择 $(\alpha_{1}, \ldots, \alpha_{m-1}) \in \mathcal{A}^{m-1}$，其中 $Q_{k}(\alpha_{1}, \ldots, \alpha_{m-1}) \neq 0$，成立
$$ P(\alpha_{1}, \ldots, \alpha_{m-1}, Z_{m})=\sum_{j=0}^{k} Q_{j}(\alpha_{1}, \ldots, \alpha_{m-1}) Z_{m}^{j} \tag{7.31} $$
是关于变量 $Z_m$ 的 $k$ 次单变量多项式，这意味着必须至少存在 $|\mathcal{A}| - k$ 个选择 $\alpha_m \in \mathcal{A}$，使得 $P(\alpha_1, \dots, \alpha_m) \neq 0$。

由此可知，至少存在
$$ (|\mathcal{A}|^{m-1} - (n-k)|\mathcal{A}|^{m-2})(|\mathcal{A}|-k) \geq |\mathcal{A}|^m - n|\mathcal{A}|^{m-1} \tag{7.33} $$
个不同的 $m$ 元组 $(\alpha_1, \dots, \alpha_m) \in \mathcal{A}^m$，使得 $P(\alpha_1, \dots, \alpha_m) \neq 0$，这完成了引理的证明。 $\square$

备注 7.7. 虽然这与证明定理 7.5 无关，但可以观察到引理 7.6 对于 $P$ 是一个在任何域上的多元多项式都成立，而不仅仅是复数域。这个事实是通过上面的证明建立的，该证明没有使用任何不适用于任意域的复数性质。

**定理 7.5 的证明**：对于每个排列 $\pi \in S_n$ 和向量 $v \in \mathbb{C}^\Sigma$，成立
$$ W_\pi(v^{\otimes n}) = v^{\otimes n}. \tag{7.34} $$
由此可得 $v^{\otimes n} \in X_1 \otimes \dots \otimes X_n$，因此，
$$ \operatorname{span} \{v^{\otimes n} : v \in \mathcal{A}^\Sigma\} \subseteq X_1 \otimes \dots \otimes X_n. \tag{7.35} $$

为了证明逆包含关系，假设 $w \in X_1 \otimes \dots \otimes X_n$ 是任意的非零向量，并写成
$$ w = \sum_{\phi \in \text{Bag}(n, \Sigma)} \alpha_\phi u_\phi, \tag{7.36} $$
对于一些系数集合 $\{\alpha_\phi : \phi \in \text{Bag}(n, \Sigma)\} \subset \mathbb{C}$，其中每个向量 $u_\phi$ 的定义如式(7.18)。我们将证明
$$ \langle w, v^{\otimes n} \rangle \neq 0 \tag{7.38} $$
对于至少一个向量 $v \in \mathcal{A}^\Sigma$ 的选择。所需的包含关系可以从这个事实推出，因为如果包含关系 (7.35) 是真包含，那么就可以选择一个非零向量 $w \in X_1 \otimes \dots \otimes X_n$，使其与 $\operatorname{span} \{v^{\otimes n} : v \in \mathcal{A}^\Sigma\}$ 正交。

在证明的剩余部分中，假设 $\mathcal{A}$ 是一个有限集，这不会造成任何损失，因为如果 $\mathcal{A}$ 是无限的，可以将注意力限制在 $\mathcal{A}$ 的任意大小至少为 $n+1$ 的有限子集上。

定义一个多元多项式
$$ Q = \sum_{\phi \in \text{Bag}(n, \Sigma)} \overline{\alpha_\phi} \sqrt{\frac{n!}{\prod_{a \in \Sigma} \phi_a!}} \prod_{a \in \Sigma} Z_a^{\phi(a)} \tag{7.39} $$
在变量集合 $\{Z_a : a \in \Sigma\}$ 中。由于 $\phi$ 在 $\text{Bag}(n, \Sigma)$ 的元素上变化，且每个单项式 $\prod_{a \in \Sigma} Z_a^{\phi(a)}$ 的总次数为 $n$，因此 $Q$ 是一个总次数为 $n$ 且不恒为零的多项式。计算表明，对于每个向量 $v \in \mathbb{C}^\Sigma$：
$$ Q(v) = \langle w, v^{\otimes n} \rangle \tag{7.41} $$
其中 $Q(v)$ 表示将值 $v(a)$ 代入 $Q$ 中的变量 $Z_a$。

由于 $Q$ 是一个总次数为 $n$ 的非零多元多项式，根据引理 7.6，在 $\mathcal{A}^\Sigma$ 中至多有 $n|\mathcal{A}|^{|\Sigma|-1} < |\mathcal{A}|^{|\Sigma|}$ 个向量 $v$ 使得 $Q(v) = 0$。这意味着至少存在一个向量 $v \in \mathcal{A}^\Sigma$，使得 $\langle w, v^{\otimes n} \rangle \neq 0$，证明完成。 $\square$

## 反对称子空间

类似于张量积空间 $X_1 \otimes_s \dots \otimes_s X_n$ 的对称子空间，可以定义相同张量积空间的反对称子空间：
$$ X_1 \otimes_a \dots \otimes_a X_n = \left\{x \in X_1 \otimes \dots \otimes X_n : W_\pi x = \operatorname{sign}(\pi)x \text{ 对于每个 } \pi \in S_n \right\}. \tag{7.43} $$

下面对反对称子空间进行简短讨论。大部分内容可以视为附带内容，除了以下情况：当 $n=2$ 时，反对称子空间在本书其他地方并不起重要作用。然而，自然地考虑这个子空间与对称子空间并存。以下命题建立了关于反对称子空间的一些基本事实。

### 命题 7.8
令 $\Sigma$ 为一个字母表，令 $X_k = \mathbb{C}^{\Sigma}$ 对于 $k=1, \dots, n$。投影到反对称子空间 $X_1 \otimes \dots \otimes X_n$ 的算子为：
$$ \Pi = \frac{1}{n!} \sum_{\pi \in S_n} \operatorname{sign}(\pi) W_{\pi}. \tag{7.44} $$

证明：证明与命题 7.1 的证明类似。使用 (7.5) 和对于每个选择的 $\pi, \sigma \in S_n$，有 $\operatorname{sign}(\pi) \operatorname{sign}(\sigma) = \operatorname{sign}(\pi \sigma)$，可以验证算子
$$ \Pi = \frac{1}{n!} \sum_{\pi \in S_n} \operatorname{sign}(\pi) W_{\pi} \tag{7.45} $$
是厄米算子且平方等于自身，说明它是一个投影算子。对于每个 $\pi \in S_n$ 都成立
$$ W_{\pi} \Pi = \operatorname{sign}(\pi) \Pi, \tag{7.46} $$
由此可得 $\operatorname{im}(\Pi) \subseteq X_1 \otimes \dots \otimes X_n$。反之，对于每个向量 $x \in X_1 \otimes \dots \otimes X_n$，由定义有 $\Pi x = x$，这意味着 $X_1 \otimes \dots \otimes X_n \subseteq \operatorname{im}(\Pi)$。由于 $\Pi$ 是投影算子且 $\operatorname{im}(\Pi) = X_1 \otimes \dots \otimes X_n$，命题得证。 $\square$

在构建反对称子空间 $X_1 \otimes \dots \otimes X_n$ 的正交基时，假设已经确定了 $\Sigma$ 的一个全序。对于每个 $n$ 元组 $(a_1, \dots, a_n) \in \Sigma^n$，其中 $a_1 < \cdots < a_n$，定义向量：
$$ u_{a_1, \dots, a_n} = \frac{1}{\sqrt{n!}} \sum_{\pi \in S_n} \operatorname{sign}(\pi) W_{\pi}(e_{a_1} \otimes \cdots \otimes e_{a_n}). \tag{7.49} $$

### 命题 7.9
设 $n$ 是一个大于等于 2 的正整数，$\Sigma$ 是一个字母表，对于 $k = 1, \dots, n$，定义 $X_k = \mathbb{C}^{\Sigma}$。按 (7.49) 定义的集合
$$ \{u_{a_1, \dots, a_n} : (a_1, \dots, a_n) \in \Sigma^n, a_1 < \dots < a_n\} \tag{7.50} $$
是反对称子空间的一个正交归一基。

证明：每个向量 $u_{a_1, \dots, a_n}$ 显然是一个单位向量，并且包含在空间 $X_1 \otimes \dots \otimes X_n$ 中。对于不同的满足递增条件的 $n$ 元组 $(a_1, \dots, a_n)$ 和 $(b_1, \dots, b_n)$，成立
$$ \langle u_{a_1, \dots, a_n}, u_{b_1, \dots, b_n} \rangle = 0, \tag{7.51} $$
因为这些向量是标准基向量不相交集合的线性组合。因此，仍需证明该集合覆盖了全部反对称子空间。

对于任意选择的不同索引 $j, k \in \{1, \dots, n\}$，令 $(jk) \in S_n$ 是交换 $j$ 和 $k$、保持其他元素不变的置换。对于 $\{1, \dots, n\}$，有一个
$$ W_{(j k)} \Pi = -\Pi = \Pi W_{(j k)}. \tag{7.52} $$
因此，对于任何选择的 $n$ 元组 $(a_1, \dots, a_n) \in \Sigma^n$，其中存在不同的指数 $j, k$ 使得 $a_j = a_k$，有
$$ \Pi(e_{a_1} \otimes \dots \otimes e_{a_n}) = \Pi W_{(jk)}(e_{a_1} \otimes \dots \otimes e_{a_n}) = -\Pi(e_{a_1} \otimes \dots \otimes e_{a_n}), \tag{7.53} $$
因此 $\Pi(e_{a_1} \otimes \dots \otimes e_{a_n}) = 0$。

另一方面，对于各元素不同的 $n$ 元组 $(a_1, \dots, a_n) \in \Sigma^n$，必须满足
$$ (a_{\pi(1)}, \dots, a_{\pi(n)}) = (b_1, \dots, b_n) \tag{7.55} $$
对于某个排列 $\pi \in S_n$ 和满足 $b_1 < \dots < b_n$ 的 $n$ 元组。因此有
$$ \Pi(e_{a_1} \otimes \dots \otimes e_{a_n}) = \Pi W_{\pi}(e_{b_1} \otimes \dots \otimes e_{b_n}) = \operatorname{sign}(\pi) \Pi(e_{b_1} \otimes \dots \otimes e_{b_n}) = \frac{\operatorname{sign}(\pi)}{\sqrt{n!}} u_{b_1, \dots, b_n}. \tag{7.56} $$
由此可知：
$$ \operatorname{im}(\Pi) \subseteq \operatorname{span} \{ u_{a_1, \dots, a_n} : (a_1, \dots, a_n) \in \Sigma^n, a_1 < \dots < a_n \} \tag{7.57} $$
证明完成。 $\square$

根据前面的命题，反对称子空间的维度等于满足 $a_1 < \dots < a_n$ 的 $n$ 元组的数量。这个数量等于具有 $n$ 个元素的 $\Sigma$ 子集的数量。

**推论 7.10**：设 $n$ 是一个正整数，$\Sigma$ 是一个字母表，$X_k = \mathbb{C}^\Sigma$。成立
$$ \operatorname{dim}(X_1 \otimes \dots \otimes X_n \text{ 的反对称子空间}) = \binom{|\Sigma|}{n}. \tag{7.58} $$

## 7.1.2 排列不变算子的代数

如上所述，对称子空间包括那些在 $W_\pi$ 作用下不变的向量。人们可以考虑类似的概念，对于算子，其作用 $x \to W_\pi x$ 被替换为作用：
$$ X \to W_\pi X W_\pi^* \tag{7.59} $$
对于每个 $X \in \text{L}(X_1 \otimes \dots \otimes X_n)$。记号 $\mathcal{A}(X_1, \dots, X_n)$（或类似记号）将用于表示在此作用下不变的算子 $X$ 的集合：
$$ \mathcal{A}(X_1, \dots, X_n) = \{ X \in \text{L}(X_1 \otimes \dots \otimes X_n) : X = W_\pi X W_\pi^* \text{ 对于所有 } \pi \in S_n \}. \tag{7.60} $$

集合中的密度算子元素表示复合寄存器 $(X_1, \dots, X_n)$ 的状态，这些状态在寄存器排列下是不变的。这些状态被称为可交换状态。在接下来的小节中，描述了该集合的代数性质，以及可交换状态和排列不变向量之间的关系。

## 排列不变算子的向量空间结构

记号 $\mathrm{L}(\mathcal{X}_1) \otimes \cdots \otimes \mathrm{L}(\mathcal{X}_n)$ 是对所有排列不变算子的自然选择——如果将 $\mathrm{L}(\mathcal{X}_1), \dots, \mathrm{L}(\mathcal{X}_n)$ 视为向量空间，忽略在这些集合上定义的算子结构，那么 $\mathrm{L}(\mathcal{X}_1) \otimes \cdots \otimes \mathrm{L}(\mathcal{X}_n)$ 确实与张量积空间 $\mathrm{L}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n)$ 的对称子空间相一致。下一个命题将形式化这种联系，并从前一节的结果中得出一些直接的推论。

### 命题 7.11
设 $n$ 是一个正整数，$\Sigma$ 是一个字母表，对于 $k=1, \dots, n$，令 $\mathcal{X}_k = \mathbb{C}^\Sigma$。对于 $X \in \mathrm{L}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n)$，以下陈述是等价的：

- 1. $X \in \mathrm{L}(\mathcal{X}_1) \otimes \cdots \otimes \mathrm{L}(\mathcal{X}_n)$。
- 2. 令 $V \in \mathrm{U}((\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n) \otimes (\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n), (\mathcal{X}_1 \otimes \mathcal{X}_1) \otimes \cdots \otimes (\mathcal{X}_n \otimes \mathcal{X}_n))$ 是由以下方程定义的等距映射：
  $$V \operatorname{vec}(Y_1 \otimes \cdots \otimes Y_n) = \operatorname{vec}(Y_1) \otimes \cdots \otimes \operatorname{vec}(Y_n) \quad (7.61)$$
  对于所有的 $Y_1 \in \mathrm{L}(\mathcal{X}_1), \dots, Y_n \in \mathrm{L}(\mathcal{X}_n)$，有
  $$V \operatorname{vec}(X) \in \mathcal{V}_{\text{sym}}((\mathcal{X}_1 \otimes \mathcal{X}_1) \otimes \cdots \otimes (\mathcal{X}_n \otimes \mathcal{X}_n)) \quad (7.62)$$
- 3. $X \in \operatorname{span} \left\{ Y^{\otimes n} : Y \in \mathrm{L}(\mathbb{C}^\Sigma) \right\}$。

**证明**：对于每个排列 $\pi \in S_n$，令
$$U_\pi \in \mathrm{U}\left( (\mathcal{X}_1 \otimes \mathcal{X}_1) \otimes \cdots \otimes (\mathcal{X}_n \otimes \mathcal{X}_n) \right) \quad (7.63)$$
是由方程定义的酉算子
$$U_\pi(w_1 \otimes \cdots \otimes w_n) = w_{\pi^{-1}(1)} \otimes \cdots \otimes w_{\pi^{-1}(n)} \quad (7.64)$$
对于所有向量 $w_1 \in \mathcal{X}_1 \otimes \mathcal{X}_1, \dots, w_n \in \mathcal{X}_n \otimes \mathcal{X}_n$ 成立。每个算子 $U_\pi$ 类似于 $W_\pi$，如 (7.3) 中所定义，但空间 $\mathcal{X}_k$ 被替换为 $\mathcal{X}_k \otimes \mathcal{X}_k$。对于每个 $k \in \{1, \dots, n\}$，都有
$$U_\pi = V(W_\pi \otimes W_\pi)V^* \quad (7.65)$$
对于每个 $\pi \in S_n$，可以得出第一个和第二个陈述是等价的结论。

定理 7.5 暗示着
$$V \operatorname{vec}(X) \in (\mathcal{X}_1 \otimes \mathcal{X}_1) \otimes \cdots \otimes (\mathcal{X}_n \otimes \mathcal{X}_n) \quad (7.66)$$
当且仅当
$$V \operatorname{vec}(X) \in \operatorname{span}\left\{\operatorname{vec}(Y)^{\otimes n}: Y \in \mathrm{L}\left(\mathbb{C}^{\Sigma}\right)\right\} \quad (7.67)$$
包含关系 (7.67) 等价于
$$\operatorname{vec}(X) \in \operatorname{span}\left\{ \operatorname{vec}(Y^{\otimes n}) : Y \in \mathrm{L}\left(\mathbb{C}^{\Sigma}\right)\right\} \quad (7.68)$$
这又等价于
$$X \in \operatorname{span}\left\{Y^{\otimes n}: Y \in \mathrm{L}\left(\mathbb{C}^{\Sigma}\right)\right\} \quad (7.69)$$
因此，第二个和第三个陈述是等价的。 $\square$

### 定理 7.12
设 $n$ 是一个正整数，$\Sigma$ 是一个字母表，$\mathcal{X}_k = \mathbb{C}^\Sigma$ ($k=1, \dots, n$)。则有
$$\mathrm{L}\left(\mathcal{X}_1\right) \otimes \cdots \otimes \mathrm{L}\left(\mathcal{X}_n\right) = \operatorname{span}\left\{U^{\otimes n}: U \in \mathrm{U}\left(\mathbb{C}^{\Sigma}\right)\right\} \quad (7.70)$$

**证明**：设
$$D = \sum_{a \in \Sigma} u(a) E_{a, a} \quad (7.71)$$
是一个对角算子，对于任意选择的 $u \in \mathbb{C}^{\Sigma}$。根据定理 7.5，我们得到
$$u^{\otimes n} \in \operatorname{span}\left\{v^{\otimes n}: v \in \mathbb{T}^{\Sigma}\right\} \quad (7.72)$$
其中 $\mathbb{T}=\{\alpha \in \mathbb{C}:|\alpha|=1\}$ 表示复数单位圆群，因此
$$u^{\otimes n} = \sum_{b \in \Gamma} \beta_b v_b^{\otimes n} \quad (7.73)$$
对于某个字母表选择 $\Gamma$，向量 $\left\{v_b: b \in \Gamma\right\} \subset \mathbb{T}^{\Sigma}$，以及复数 $\left\{\beta_b: b \in \Gamma\right\} \subset \mathbb{C}$。由此可得
$$D^{\otimes n} = \sum_{b \in \Gamma} \beta_b U_b^{\otimes n} \quad (7.74)$$
对于 $U_b \in \mathrm{U}\left(\mathbb{C}^{\Sigma}\right)$，作为定义的对角酉算子
$$U_b = \sum_{a \in \Sigma} v_b(a) E_{a, a} \quad (7.75)$$
对于每个 $b \in \Gamma$。

现在，对于任意的算子 $A \in \mathrm{L}(\mathbb{C}^\Sigma)$，根据奇异值定理（定理 1.6），可以写成 $A = VDW$，其中 $V, W \in \mathrm{U}(\mathbb{C}^\Sigma)$ 是酉算子，$D \in \mathrm{L}(\mathbb{C}^\Sigma)$ 是一个对角算子。根据上述论证，可以假设 (7.74) 成立，因此
$$A^{\otimes n} = \sum_{b \in \Gamma} \beta_b(V U_b W)^{\otimes n} \quad (7.76)$$
对于某个字母表选择 $\Gamma$，复数 $\{\beta_b : b \in \Gamma\} \subset \mathbb{C}$，以及对角酉算子 $\{U_b : b \in \Gamma\}$。由于对于每个 $b \in \Gamma$，$V U_b W$ 也是酉算子，成立
$$A^{\otimes n} \in \operatorname{span} \{ U^{\otimes n} : U \in \mathrm{U}(\mathbb{C}^\Sigma) \} \quad (7.77)$$
因此
$$\mathrm{L}(\mathcal{X}_1) \otimes \dots \otimes \mathrm{L}(\mathcal{X}_n) \subseteq \operatorname{span} \{ U^{\otimes n} : U \in \mathrm{U}(\mathbb{C}^\Sigma) \} \quad (7.78)$$
反向包含关系是显然的，因此定理得证。 $\square$

## 可交换密度算子的对称纯化

一个密度算符 $\rho \in \mathrm{D}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n)$ 当且仅当它是可交换的（即 $\rho \in \mathrm{L}(\mathcal{X}_1) \otimes \dots \otimes \mathrm{L}(\mathcal{X}_n)$），这等价于
$$\rho = W_\pi \rho W_\pi^* \quad (7.79)$$
对于每个置换 $\pi \in S_n$。在操作术语中，如果一个复合寄存器 $(\mathcal{X}_1, \dots, \mathcal{X}_n)$ 的密度算符 $\rho$ 在这些寄存器的内容以任意方式进行排列时保持不变，则称该状态是可交换的。

对于每个对称单位向量 $u \in \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n$，纯态 $u u^*$ 是可交换的。自然地，任何这样的态的凸组合也必须是可交换的。一般来说，这并不能穷尽所有可能的可交换态。例如，完全混合态在 $\mathrm{D}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n)$ 中是可交换的，但与该态对应的密度算符的像通常不包含在对称子空间中。

然而，可交换态和对称纯态之间存在一个有趣的关系，即每个可交换态都可以以一种方式被纯化，使得其纯化位于一个更大的对称子空间中，如下定理所描述的那样。

### 定理 7.13
设 $n$ 是一个正整数，设 $\mathcal{X}_1, \dots, \mathcal{X}_n$ 是具有相同经典状态集 $\Sigma$ 的寄存器，设 $\mathcal{Y}_1, \dots, \mathcal{Y}_n$ 是具有相同经典状态集 $\Gamma$ 的寄存器，并且假设 $|\Gamma| \ge |\Sigma|$。进一步假设 $\rho \in \mathrm{D}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n)$ 是一个可交换的密度算子。存在一个单位向量
$$u \in \mathcal{V}_{\text{sym}}((\mathcal{X}_1 \otimes \mathcal{Y}_1) \otimes \dots \otimes (\mathcal{X}_n \otimes \mathcal{Y}_n)) \quad (7.80)$$
使得
$$\operatorname{Tr}_{\mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_n}(u u^*) = \rho \quad (7.81)$$

**证明**：设 $A \in \mathrm{U}(\mathbb{C}^{\Sigma}, \mathbb{C}^{\Gamma})$ 为任意选择的等距映射，可以将其视为 $\mathrm{U}(\mathcal{X}_k, \mathcal{Y}_k)$ 的元素。同时，让
$$V \in \mathrm{U} \left( (\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n) \otimes (\mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_n), (\mathcal{X}_1 \otimes \mathcal{Y}_1) \otimes \dots \otimes (\mathcal{X}_n \otimes \mathcal{Y}_n) \right) \quad (7.82)$$
是由方程定义的等距映射
$$V \operatorname{vec}(B_1 \otimes \dots \otimes B_n) = \operatorname{vec}(B_1) \otimes \dots \otimes \operatorname{vec}(B_n) \quad (7.83)$$
对于每个选择的 $B_1 \in \mathrm{L}(\mathcal{Y}_1, \mathcal{X}_1), \dots, B_n \in \mathrm{L}(\mathcal{Y}_n, \mathcal{X}_n)$。等价地，这个等距变换由下式定义：
$$V((x_1 \otimes \dots \otimes x_n) \otimes (y_1 \otimes \dots \otimes y_n)) = (x_1 \otimes y_1) \otimes \dots \otimes (x_n \otimes y_n) \quad (7.84)$$
对于所有向量 $x_1 \in \mathcal{X}_1, \dots, y_n \in \mathcal{Y}_n$。考虑向量
$$u = V \operatorname{vec}(\sqrt{\rho} A^{* \otimes n}) \quad (7.85)$$
计算表明
$$\operatorname{Tr}_{\mathcal{Y}_1 \otimes \dots \otimes \mathcal{Y}_n}(u u^*) = \rho \quad (7.86)$$
因此，仍然需要证明 $u$ 是对称的。因为 $\rho$ 是可交换的，所以
$$(W_\pi \sqrt{\rho} W_\pi^*)^2 = W_\pi \rho W_\pi^* = \rho \quad (7.87)$$
对于每个置换 $\pi \in S_n$，根据平方根的唯一性，有
$$W_\pi \sqrt{\rho} W_\pi^* = \sqrt{\rho} \quad (7.88)$$
根据命题 7.11，因此成立
$$\sqrt{\rho} \in \operatorname{span}\left\{Y^{\otimes n}: Y \in \mathrm{L}\left(\mathbb{C}^{\Sigma}\right)\right\} \quad (7.89)$$
由此有
$$u \in \operatorname{span}\left\{V \operatorname{vec}\left(\left(Y A^{*}\right)^{\otimes n}\right): Y \in \mathrm{L}\left(\mathbb{C}^{\Sigma}\right)\right\} \quad (7.90)$$
因此
$$u \in \operatorname{span}\left\{\operatorname{vec}(Y A^{*})^{\otimes n}: Y \in \mathrm{L}\left(\mathbb{C}^{\Sigma}\right)\right\} \quad (7.91)$$
从这个包含关系可以看出
$$u \in \mathcal{V}_{\text{sym}}((\mathcal{X}_{1} \otimes \mathcal{Y}_{1}) \otimes \cdots \otimes(\mathcal{X}_{n} \otimes \mathcal{Y}_{n})) \quad (7.92)$$
这完成了证明。 $\square$

## 冯·诺伊曼的双交换定理

为了进一步确定集合 $\mathrm{L}\left(\mathcal{X}_{1}\right) \otimes \cdots \otimes \mathrm{L}\left(\mathcal{X}_{n}\right)$ 的性质，特别是与其元素的运算结构相关的性质，使用冯·诺伊曼的双交换定理是方便的。该定理如下所述，其证明将使用以下引理。

### 引理 7.14
设 $\mathcal{X}$ 为一个复欧几里得空间，$\mathcal{V} \subseteq \mathcal{X}$ 为 $\mathcal{X}$ 的子空间，$A \in \mathrm{L}(\mathcal{X})$ 为一个算子。以下两个陈述是等价的：

- 1. 成立 $A \mathcal{V} \subseteq \mathcal{V}$ 且 $A^{*} \mathcal{V} \subseteq \mathcal{V}$。
- 2. 成立 $\left[A, \Pi_{\mathcal{V}}\right] = 0$。

**证明**：首先假设陈述 2 成立。如果两个算子可交换，那么它们的伴随算子也必须可交换，因此对于每个向量 $v \in \mathcal{V}$，有以下关系：
$$\begin{aligned} A v &= A \Pi_{\mathcal{V}} v = \Pi_{\mathcal{V}} A v \in \mathcal{V}, \\ A^{*} v &= A^{*} \Pi_{\mathcal{V}} v = \Pi_{\mathcal{V}} A^{*} v \in \mathcal{V}. \end{aligned} \quad (7.93)$$
已经证明陈述 2 蕴含陈述 1。

现在假设陈述 1 成立。对于每个 $v \in \mathcal{V}$，有
$$\Pi_{\mathcal{V}} A v = A v = A \Pi_{\mathcal{V}} v \quad (7.94)$$
由于 $Av \in \mathcal{V}$，上式成立。对于每个 $w \in \mathcal{V}^{\perp}$，必须成立
$$\langle v, Aw \rangle = \langle A^*v, w \rangle = 0 \quad (7.95)$$
对于每个 $v \in \mathcal{V}$，根据假设 $A^*v \in \mathcal{V}$，因此 $Aw \in \mathcal{V}^{\perp}$。因此，
$$\Pi_{\mathcal{V}} Aw = 0 = A \Pi_{\mathcal{V}} w \quad (7.96)$$
由于每个向量 $u \in \mathcal{X}$ 都可以写成 $u = v + w$ 的形式，其中 $v \in \mathcal{V}$ 且 $w \in \mathcal{V}^{\perp}$，方程 (7.94) 和 (7.96) 暗示
$$\Pi_{\mathcal{V}} Au = A \Pi_{\mathcal{V}} u \quad (7.97)$$
对于每个向量 $u \in \mathcal{X}$，因此 $\Pi_{\mathcal{V}} A = A\Pi_{\mathcal{V}}$。已经证明了陈述 1 蕴含陈述 2，从而完成了证明。 $\square$

### 定理 7.15（冯·诺依曼双交换定理）
设 $\mathcal{A} \subseteq \mathrm{L}(\mathcal{X})$ 为复欧几里得空间 $\mathcal{X}$ 上的自伴含幺子代数。有以下关系：
$$\operatorname{comm}(\operatorname{comm}(\mathcal{A})) = \mathcal{A} \quad (7.98)$$

**证明**：根据交换子的定义，立即可得
$$\mathcal{A} \subseteq \operatorname{comm}(\operatorname{comm}(\mathcal{A})) \quad (7.99)$$
因此，还需要证明逆向包含关系。证明的关键思想是考虑代数 $\mathrm{L}(\mathcal{X} \otimes \mathcal{X})$，并利用它与 $\mathrm{L}(\mathcal{X})$ 的关系。定义 $\mathcal{B} \subseteq \mathrm{L}(\mathcal{X} \otimes \mathcal{X})$ 为
$$\mathcal{B} = \{ X \otimes \mathbb{1} : X \in \mathcal{A} \} \quad (7.100)$$
令 $\Sigma$ 为字母表，使得 $\mathcal{X} = \mathbb{C}^{\Sigma}$。每个算子 $Y \in \mathrm{L}(\mathcal{X} \otimes \mathcal{X})$ 都可以写成
$$Y = \sum_{a,b \in \Sigma} Y_{a,b} \otimes E_{a,b} \quad (7.101)$$
对于一组唯一的算子 $\{ Y_{a,b} : a,b \in \Sigma \} \subset \mathrm{L}(\mathcal{X})$。条件
$$Y(X \otimes \mathbb{1}) = (X \otimes \mathbb{1})Y \quad (7.102)$$对于任意算子 $X \in \mathrm{L}(\mathcal{X})$ 和任意形式为 (7.101) 的算子 $Y$，等价于 $[Y_{a,b}, X]=0$，对于任意选择的 $a, b \in \Sigma$，因此

$$\operatorname{comm}(\mathcal{B})=\left\{\sum_{a,b \in \Sigma} Y_{a,b} \otimes E_{a,b}:\left\{Y_{a,b}: a, b \in \Sigma\right\} \subset \operatorname{comm}(\mathcal{A})\right\} . \quad (7.103)$$

对于给定的算子 $X \in \operatorname{comm}(\operatorname{comm}(\mathcal{A}))$，因此很明显

$$X \otimes \mathbb{1} \in \operatorname{comm}\left(\operatorname{comm}\left(\mathcal{B}\right)\right) \quad (7.104)$$

现在，定义一个子空间 $\mathcal{V} \subseteq \mathcal{X} \otimes \mathcal{X}$ 为

$$\mathcal{V}=\{\operatorname{vec}(X): X \in \mathcal{A}\}, \quad (7.105)$$

并且任意选择 $X \in \mathcal{A}$。它成立

$$(X \otimes \mathbb{1}) \mathcal{V} \subseteq \mathcal{V}, \quad (7.106)$$

由于 $\mathcal{A}$ 是一个代数且是自伴的，所以 $X^* \in \mathcal{A}$，因此

$$\left(X^* \otimes \mathbb{1}\right) \mathcal{V} \subseteq \mathcal{V} . \quad (7.107)$$

引理 7.14 因此暗示着

$$\left[X \otimes \mathbb{1}, \Pi_{\mathcal{V}}\right]=0 . \quad (7.108)$$

由于 $X \in \mathcal{A}$ 是任意选择的，因此 $\Pi_{\mathcal{V}} \in \operatorname{comm}(\mathcal{B})$ 成立。

最后，任意选择 $X \in \operatorname{comm}(\operatorname{comm}(\mathcal{A}))$。如上所述，包含关系 (7.104) 成立，从而得到交换关系 (7.108)。引理 7.14 的逆推导得到包含关系 (7.106)。特别地，考虑到 $\mathcal{A}$ 是包含单位元的代数，有 $\operatorname{vec}(\mathbb{1}) \in \mathcal{V}$，因此

$$\operatorname{vec}(X)=(X \otimes \mathbb{1}) \operatorname{vec}(\mathbb{1}) \in \mathcal{V}, \quad (7.109)$$

由此可得 $X \in \mathcal{A}$。包含关系

$$\operatorname{comm}(\operatorname{comm}(\mathcal{A})) \subseteq \mathcal{A} \quad (7.110)$$

因此，证明完成。 $\square$

## 置换不变算子的结构

凭借冯·诺依曼的双交换定理，人们准备好证明以下基本定理，该定理涉及集合 $\mathrm{L}(\mathcal{X}_1) \otimes \cdots \otimes \mathrm{L}(\mathcal{X}_n)$ 的算子结构。

### 定理 7.16
设 $n$ 是一个正整数，$\Sigma$ 是一个字母表。对于 $k = 1, \dots, n$，令 $\mathcal{X}_k = \mathbb{C}^\Sigma$。令 $X \in \mathrm{L}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n)$ 是一个算子。以下陈述是等价的：

- 1. 对于所有的 $Y \in \mathrm{L}(\mathbb{C}^\Sigma)$，都有 $[X, Y^{\otimes n}] = 0$ 成立。
- 2. 对于所有的 $U \in \mathrm{U}(\mathbb{C}^\Sigma)$，都有 $[X, U^{\otimes n}] = 0$ 成立。
- 3. 成立 $X = \sum_{\pi \in S_n} u(\pi)W_\pi$ 对于某个向量 $u \in \mathbb{C}^{S_n}$ 的选择。 (7.111)

证明：根据命题 7.11 和定理 7.12，再加上交换子（李括号）的双线性性质，可以得出第一和第二个陈述等价于包含关系 $X \in \operatorname{comm}(\mathcal{A})$，其中 $\mathcal{A} = \{ Y^{\otimes n} : Y \in \mathrm{L}(\mathcal{X}) \}$。对于定义为

$$\mathcal{A} = \left\{ \sum_{\pi \in S_n} u(\pi)W_\pi : u \in \mathbb{C}^{S_n} \right\}, \quad (7.113)$$

可以得出第三个陈述等价于包含关系 $X \in \mathcal{A}$。为了证明定理，只需证明 $\mathcal{A} = \operatorname{comm}(\mathrm{L}(\mathcal{X}_1) \otimes \cdots \otimes \mathrm{L}(\mathcal{X}_n))$。对于任意算子 $Z \in \mathrm{L}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n)$，从 (7.60) 的检验可以明显看出 $Z \in \mathrm{L}(\mathcal{X}_1) \otimes \cdots \otimes \mathrm{L}(\mathcal{X}_n)$ 当且仅当对于每个 $\pi \in S_n$，都有 $[Z, W_\pi] = 0$。再次利用交换子的双线性性质，可以得出

$$\mathrm{L}(\mathcal{X}_1) \otimes \cdots \otimes \mathrm{L}(\mathcal{X}_n) = \operatorname{comm}(\mathcal{A}). \quad (7.115)$$

最后，我们观察到集合 $\mathcal{A}$ 形成了一个自伴的含幺子代数 $\mathrm{L}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n)$。根据定理 7.15，我们有

$$\operatorname{comm}(\mathrm{L}(\mathcal{X}_1) \otimes \cdots \otimes \mathrm{L}(\mathcal{X}_n)) = \operatorname{comm}(\operatorname{comm}(\mathcal{A})) = \mathcal{A}, \quad (7.116)$$

这建立了关系 (7.114)，从而完成了证明。 $\square$

## 7.2 幺正不变概率测度

在本节中，介绍了量子信息理论中具有基本重要性的两个概率测度：均匀球面测度，定义在单位球面 $\mathcal{S}(\mathcal{X})$ 上；和哈尔（Haar）测度，定义在幺正算子集合 $\mathrm{U}(\mathcal{X})$ 上。这些测度密切相关，并且可以基于标准高斯测度在实数轴上的简单具体术语进行定义（参见第 1.2.1 节）。

### 7.2.1 均匀球面测度和哈尔测度基础

下面讨论了均匀球面测度和哈尔测度的定义和基本性质，从均匀球面测度开始。

### 均匀球面测度

直观地说，均匀球面测度提供了一种形式化的方法，通过这种方法可以考虑复欧几里得空间中向量的概率分布，该分布在单位球面上是均匀的。更准确地说，均匀球面测度是一个概率测度 $\mu$，定义在复欧几里得空间 $\mathcal{X}$ 的单位球面 $\mathcal{S}(\mathcal{X})$ 的 Borel 子集上，对每个幺正算子的作用都是不变的：

$$\mu(\mathcal{A}) = \mu(U \mathcal{A}) \quad (7.117)$$

对于每个 $\mathcal{A} \in \operatorname{Borel}(\mathcal{S}(\mathcal{X}))$ 和 $U \in \mathrm{U}(\mathcal{X})$。[^1] 一种具体定义这样的测度的方法如下：

**定义 7.17.** 设 $\Sigma$ 是一个字母表，设 $\{X_a : a \in \Sigma\} \cup \{Y_a : a \in \Sigma\}$ 是一组独立同分布的标准正态随机变量，设 $\mathcal{X} = \mathbb{C}^{\Sigma}$。定义一个取值在 $\mathcal{X}$ 中的向量值随机变量 $Z$ 如下：

$$Z = \sum_{a \in \Sigma} (X_a + i Y_a) e_a. \quad (7.118)$$

[^1]: 事实上，测度 $\mu$ 是由这些要求唯一确定的。这一事实将通过下面介绍的哈尔测度来验证。

均匀球面测度 $\mu$ 在 $\mathcal{S}(\mathcal{X})$ 上是 Borel 概率测度

$$\mu: \operatorname{Borel}(\mathcal{S}(\mathcal{X})) \to [0, 1] \quad (7.119)$$

被定义为

$$\mu(\mathcal{A}) = \operatorname{Pr} \left( \alpha Z \in \mathcal{A} \text{ 对于某些 } \alpha > 0 \right) \quad (7.120)$$

对于每个 $\mathcal{A} \in \operatorname{Borel}(\mathcal{S}(\mathcal{X}))$。

均匀球面测度 $\mu$ 确实是一个良定义的 Borel 概率测度的事实可以从三个简单的观察得出。首先，有

$$\left\{ x \in \mathcal{X} : \alpha x \in \mathcal{A} \text{ 对于某些 } \alpha > 0 \right\} = \operatorname{cone}(\mathcal{A}) \setminus \{0\} \quad (7.121)$$

对于每个 $\mathcal{S}(\mathcal{X})$ 的 Borel 子集 $\mathcal{A}$，它是 $\mathcal{X}$ 的 Borel 子集，因此 $\mu$ 是一个良定义的函数。其次，如果 $\mathcal{A}$ 和 $\mathcal{B}$ 是 $\mathcal{S}(\mathcal{X})$ 的不相交 Borel 子集，那么 $\operatorname{cone}(\mathcal{A}) \setminus \{0\}$ 和 $\operatorname{cone}(\mathcal{B}) \setminus \{0\}$ 也是不相交的，由此可得 $\mu$ 是一个测度。最后，它成立

$$\mu(\mathcal{S}(\mathcal{X})) = \operatorname{Pr}(Z \neq 0) = 1, \quad (7.122)$$

因此 $\mu$ 是一个概率测度。

很明显，这个定义与如何选择字母表 $\Sigma$ 的元素的顺序无关。因此，定义在 $\mathcal{S}(\mathcal{X})$ 上的均匀球面测度的性质将与定义在 $\mathcal{S}(\mathbb{C}^n)$ 上的均匀球面测度的相同性质一致。在某些情况下，将注意力限制在复欧几里得空间形式 $\mathbb{C}^n$ 上会带来符号简洁性的方便，且不会造成一般性的损失。

均匀球面测度的幺正不变性直接来自标准高斯测度的旋转不变性，如下命题所示。

### 命题 7.18
对于每个复欧几里得空间 $\mathcal{X}$，均匀球面测度 $\mu$ 在 $\mathcal{S}(\mathcal{X})$ 上是幺正不变的：

$$\mu(U\mathcal{A}) = \mu(\mathcal{A}) \quad (7.123)$$

对于每个 $\mathcal{A} \in \operatorname{Borel}(\mathcal{S}(\mathcal{X}))$ 和 $U \in \mathrm{U}(\mathcal{X})$。

证明：假设 $\Sigma$ 是字母表，使得 $\mathcal{X} = \mathbb{C}^\Sigma$，并且 $\{X_a : a \in \Sigma\} \cup \{Y_a : a \in \Sigma\}$ 是一组独立同分布的标准正态随机变量。定义取值在 $\mathbb{R}^\Sigma$ 的向量值随机变量 $X$ 和 $Y$ 如下：

$$X = \sum_{a \in \Sigma} X_a e_a \quad \text{和} \quad Y = \sum_{a \in \Sigma} Y_a e_a, \quad (7.125)$$

这样，定义 7.17 中提到的向量值随机变量 $Z$ 可以表示为 $Z = X + iY$。为了证明这个命题，只需观察到对于每个幺正算子 $U \in \mathrm{U}(\mathcal{X})$，$Z$ 和 $UZ$ 具有相同的分布，因此有

$$ \begin{aligned} \mu(U^{-1} \mathcal{A}) &= \operatorname{Pr}(\text{对于某个 } \alpha > 0, \alpha UZ \in \mathcal{A}) \\ &= \operatorname{Pr}(\alpha Z \in \mathcal{A} \text{ 对于某个 } \alpha > 0) = \mu(\mathcal{A}) \end{aligned} \quad (7.126) $$

对于每个 $\mathcal{S}(\mathcal{X})$ 的 Borel 子集 $\mathcal{A}$ 都成立。为了验证 $Z$ 和 $UZ$ 具有相同的分布，注意到

$$ \begin{pmatrix} \operatorname{Re}(UZ) \\ \operatorname{Im}(UZ) \end{pmatrix} = \begin{pmatrix} \operatorname{Re}(U) & -\operatorname{Im}(U) \\ \operatorname{Im}(U) & \operatorname{Re}(U) \end{pmatrix} \begin{pmatrix} \operatorname{Re}(Z) \\ \operatorname{Im}(Z) \end{pmatrix} = \begin{pmatrix} \operatorname{Re}(U) & -\operatorname{Im}(U) \\ \operatorname{Im}(U) & \operatorname{Re}(U) \end{pmatrix} \begin{pmatrix} X \\ Y \end{pmatrix}, \quad (7.127) $$

其中 $\operatorname{Re}(\cdot)$ 和 $\operatorname{Im}(\cdot)$ 表示算子和向量的实部和虚部。该算子

$$ \begin{pmatrix} \operatorname{Re}(U) & -\operatorname{Im}(U) \\ \operatorname{Im}(U) & \operatorname{Re}(U) \end{pmatrix} \quad (7.128) $$

是向量空间 $\mathbb{R}^\Sigma \oplus \mathbb{R}^\Sigma$ 上的正交算子，而向量值随机变量 $X \oplus Y$ 相对于标准高斯测度在 $\mathbb{R}^\Sigma \oplus \mathbb{R}^\Sigma$ 上分布，在正交变换下是不变的。因此，$X \oplus Y$ 和 $\operatorname{Re}(UZ) \oplus \operatorname{Im}(UZ)$ 具有相同的分布，这意味着 $Z$ 和 $UZ$ 也具有相同的分布。 $\square$

### 哈尔测度

与均匀球面测度类似，一个具有幺正不变性的 Borel 概率测度 $\eta$ 被称为哈尔（Haar）测度 [^2]，它可以被定义在作用于给定复欧几里得空间 $\mathcal{X}$ 的幺正算子集合 $\mathrm{U}(\mathcal{X})$ 上。更具体地说，这个测度对于每个幺正算子的左乘和右乘都是不变的：

$$\eta(U\mathcal{A}) = \eta(\mathcal{A}) = \eta(\mathcal{A}U) \quad (7.129)$$

对于每个选择的 $\mathcal{A} \in \operatorname{Borel}(\mathrm{U}(\mathcal{X}))$ 和 $U \in \mathrm{U}(\mathcal{X})$。

**定义 7.19.** 设 $\mathcal{X}$ 是一个复欧几里得空间，设 $\Sigma$ 是字母表使得 $\mathcal{X} = \mathbb{C}^\Sigma$，并且设 $\{X_{a,b} : a,b \in \Sigma\} \cup \{Y_{a,b} : a,b \in \Sigma\}$ 是一组独立同分布的标准正态分布随机变量的集合。定义一个取值于 $\mathrm{L}(\mathcal{X})$ 的算子值随机变量 $Z$ 表示为：

$$Z = \sum_{a,b \in \Sigma} (X_{a,b} + iY_{a,b})E_{a,b}. \quad (7.131)$$

在 $\mathrm{U}(\mathcal{X})$ 上的 Haar 测度 $\eta$ 是 Borel 概率测度

$$\eta : \operatorname{Borel}(\mathrm{U}(\mathcal{X})) \to [0, 1] \quad (7.132)$$

被定义为

$$\eta(\mathcal{A}) = \operatorname{Pr}\left( PZ \in \mathcal{A} \text{ 对于某个 } P \in \operatorname{Pd}(\mathcal{X}) \right) \quad (7.133)$$

对于每个 $\mathcal{A} \in \operatorname{Borel}(\mathrm{U}(\mathcal{X}))$。其中 $\operatorname{Pd}(\mathcal{X})$ 表示正定算子集合。

正如下面的定理所述，刚刚定义的 Haar 测度确实是一个 Borel 概率测度。

**定理 7.20.** 设 $\eta: \operatorname{Borel}(\mathrm{U}(\mathcal{X})) \to [0, 1]$ 是根据定义 7.19 给出的特定函数，对于任意复欧几里得空间 $\mathcal{X}$ 的选择，$\eta$ 是一个 Borel 概率测度。

[^2]: 术语 *Haar 测度* 通常指的是一个更一般的概念，即在拓扑群上定义的一种测度，该测度对于群作用是不变的。这里给出的定义是将这个概念应用在复欧几里得空间上的幺正算子群上。

证明。对于每个 Borel 子集 $\mathcal{A} \subseteq \mathrm{U}(\mathcal{X})$，定义集合 $\mathcal{R}(\mathcal{A}) \subseteq \mathrm{L}(\mathcal{X})$ 为

$$\mathcal{R}(\mathcal{A}) = \left\{ Q U : Q \in \operatorname{Pd}(\mathcal{X}) \text{ and } U \in \mathcal{A} \right\}. \tag{7.134}$$

对于任意算子 $X \in \mathrm{L}(\mathcal{X})$，如果且仅如果存在 $P \in \operatorname{Pd}(\mathcal{X})$ 使得 $PX \in \mathcal{A}$，则 $X \in \mathcal{R}(\mathcal{A})$。为了证明 $\eta$ 是一个 Borel 测度，只需证明对于每个 $\mathcal{A} \in \operatorname{Borel}(\mathrm{U}(\mathcal{X}))$，$\mathcal{R}(\mathcal{A})$ 是 $\mathrm{L}(\mathcal{X})$ 的一个 Borel 子集，且当 $\mathcal{A}$ 和 $\mathcal{B}$ 不相交时 $\mathcal{R}(\mathcal{A})$ 和 $\mathcal{R}(\mathcal{B})$ 是不相交的。

这些要求中的第一个可以从观察到的事实得到，即集合 $\operatorname{Pd}(\mathcal{X}) \times \mathcal{A}$ 是 $\operatorname{Pd}(\mathcal{X}) \times \mathrm{U}(\mathcal{X})$ 的一个 Borel 子集，相对于这些集合的笛卡尔积上的乘积拓扑，再加上算子乘法是一个连续映射的事实。

对于第二个要求，人们观察到如果

$$Q_0 U_0 = Q_1 U_1 \tag{7.135}$$

对于某些选择的 $Q_0, Q_1 \in \operatorname{Pd}(\mathcal{X})$ 和 $U_0, U_1 \in \mathrm{U}(\mathcal{X})$，那么它必须成立 $Q_0 = Q_1 V$ 对于某个 $V \in \mathrm{U}(\mathcal{X})$。因此

$$Q_0^2 = Q_1 V V^* Q_1 = Q_1^2, \tag{7.136}$$

这意味着根据正半定算子的唯一平方根的事实，$Q_0 = Q_1$。因此，它成立 $U_0 = U_1$。因此，如果 $\mathcal{R}(\mathcal{A}) \cap \mathcal{R}(\mathcal{B})$ 是非空的，则 $\mathcal{A} \cap \mathcal{B}$ 也是如此。

仍需证明 $\eta$ 是一个概率测度。假设 $\Sigma$ 是字母表，其中 $\mathcal{X} = \mathbb{C}^{\Sigma}$，让

$$\{X_{a,b} : a, b \in \Sigma\} \cup \{Y_{a,b} : a, b \in \Sigma\} \tag{7.137}$$

是一组独立同分布的标准正态分布随机变量的集合，并定义一个值为算子的随机变量

$$Z = \sum_{a,b \in \Sigma} (X_{a,b} + i Y_{a,b}) E_{a,b}, \tag{7.138}$$

如定义 7.19 所示。当且仅当 $Z$ 是非奇异的时候，对于某个正定算子 $P \in \operatorname{Pd}(\mathcal{X})$，成立 $P Z \in \mathrm{U}(\mathcal{X})$，因此

$$\eta(\mathrm{U}(\mathcal{X})) = \operatorname{Pr}(\operatorname{Det}(Z) \neq 0). \tag{7.139}$$

当且仅当其列向量构成一个线性相关集时，算子是奇异的，因此当且仅当存在一个符号 $b \in \Sigma$ 使得

$$\sum_{a \in \Sigma} (X_{a,b} + iY_{a,b})e_a \in \text{span} \left\{ \sum_{a \in \Sigma} (X_{a,c} + iY_{a,c})e_a : c \in \Sigma \setminus \{b\} \right\}. \quad (7.140)$$

这个方程中提到的子空间必然是一个真子空间 $\mathcal{X}$，因为它的维度最多为 $|\Sigma| - 1$，因此事件 (7.140) 发生的概率为零。根据并集界，有

$$\operatorname{Pr} (\operatorname{Det}(Z) = 0) = 0, \quad (7.141)$$

正如命题 1.21 所暗示的那样，因此 $\eta(\mathrm{U}(\mathcal{X})) = 1$。 $\square$

以下命题证明了 Haar 测度在 (7.129) 中指定的意义上是酉不变的。

## 命题 7.21
设 $\mathcal{X}$ 是一个复欧几里得空间。Haar 测度 $\eta$ 在 $\mathrm{U}(\mathcal{X})$ 上满足

$$\eta(U\mathcal{A}) = \eta(\mathcal{A}) = \eta(\mathcal{A}U) \quad (7.142)$$

对于每个 $\mathcal{A} \in \operatorname{Borel}(\mathrm{U}(\mathcal{X}))$ 和 $U \in \mathrm{U}(\mathcal{X})$，都有。

证明。假设 $\Sigma$ 是字母表，使得 $\mathcal{X} = \mathbb{C}^{\Sigma}$，让

$$\{X_{a,b} : a,b \in \Sigma\} \cup \{Y_{a,b} : a,b \in \Sigma\} \quad (7.143)$$

是一组独立同分布的标准正态随机变量，让

$$Z = \sum_{a,b \in \Sigma} (X_{a,b} + iY_{a,b})E_{a,b}, \quad (7.144)$$

如定义 7.19 中所述。

假设 $\mathcal{A}$ 是 $\mathrm{U}(\mathcal{X})$ 的 Borel 子集，$U \in \mathrm{U}(\mathcal{X})$ 是任意酉算子。为了证明 $\eta$ 的左酉不变性，只需证明 $Z$ 和 $UZ$ 具有相同的分布；为了证明 $\eta$ 的右酉不变性，只需证明 $Z$ 和 $ZU$ 具有相同的分布，因为这样就有

$$\begin{aligned} \eta(U\mathcal{A}) &= \operatorname{Pr} \left( U^{-1}PZ \in \mathcal{A} \text{ for some } P \in \operatorname{Pd}(\mathcal{X}) \right) \\ &= \operatorname{Pr} \left( \left( U^{-1}PU \right) Z \in \mathcal{A} \text{ for some } P \in \operatorname{Pd}(\mathcal{X}) \right) = \eta(\mathcal{A}) \end{aligned} \quad (7.145)$$

和

$$\begin{aligned} \eta(\mathcal{A}U) &= \operatorname{Pr}\left(PZU^{-1} \in \mathcal{A} \text{ for some } P \in \operatorname{Pd}(\mathcal{X})\right) \\ &= \operatorname{Pr}\left(PZ \in \mathcal{A} \text{ for some } P \in \operatorname{Pd}(\mathcal{X})\right) = \eta(\mathcal{A}). \end{aligned} \quad (7.146)$$

事实上，$UZ$, $Z$ 和 $ZU$ 的分布是相同的，通过与证明命题 7.18 相同的论证过程可以得到，这是由于标准高斯测度在正交变换下的不变性。

对于每个复欧几里得空间，Haar 测度 $\eta$ 在 $\mathrm{U}(\mathcal{X})$ 上是唯一的 Borel 概率测度，既是左不变的也是右不变的。事实上，对于 $\mathrm{U}(\mathcal{X})$ 上的任何 Borel 概率测度，如果其是左不变的或者右不变的，那么必然等于 Haar 测度，正如以下定理所揭示的那样。

## 定理 7.22
设 $\mathcal{X}$ 为一个复欧几里得空间，且

$$\nu : \operatorname{Borel}(\mathrm{U}(\mathcal{X})) \to [0, 1] \quad (7.147)$$

为一个具有以下两个性质之一的 Borel 概率测度：

- 1. 左么正不变性：对于每个 Borel 子集 $\mathcal{A} \subseteq \mathrm{U}(\mathcal{X})$ 和每个么正算子 $U \in \mathrm{U}(\mathcal{X})$，有 $\nu(U\mathcal{A}) = \nu(\mathcal{A})$。
- 2. 右么正不变性：对于每个 Borel 子集 $\mathcal{A} \subseteq \mathrm{U}(\mathcal{X})$ 和每个么正算子 $U \in \mathrm{U}(\mathcal{X})$，有 $\nu(\mathcal{A}U) = \nu(\mathcal{A})$。

则 $\nu$ 等于 Haar 测度 $\eta: \operatorname{Borel}(\mathrm{U}(\mathcal{X})) \to [0, 1]$。

证明。假设 $\nu$ 是左单位不变的；类似的论证可以证明 $\nu$ 是右单位不变的。设 $\mathcal{A}$ 是 $\mathrm{U}(\mathcal{X})$ 的任意 Borel 子集，记 $f$ 为 $\mathcal{A}$ 的特征函数：

$$f(U) = \begin{cases} 1 & \text{如果 } U \in \mathcal{A} \\ 0 & \text{如果 } U \notin \mathcal{A} \end{cases} \quad (7.148)$$

对于每个 $U \in \mathrm{U}(\mathcal{X})$，有

$$\nu(\mathcal{A}) = \int f(U) \, \mathrm{d}\nu(U) = \int f(VU) \, \mathrm{d}\nu(U) \quad (7.149)$$

对于每个酉算子 $V \in \mathrm{U}(\mathcal{X})$，根据 $\nu$ 的左单位不变性。对于所有酉算子 $V$，关于 Haar 测度 $\eta$ 的积分得到

$$\nu(\mathcal{A})=\iint f(V U) \mathrm{d} \nu(U) \mathrm{d} \eta(V)=\iint f(V U) \mathrm{d} \eta(V) \mathrm{d} \nu(U), \quad(7.150)$$

这里通过 Fubini 定理实现了积分顺序的改变。根据 Haar 测度的右单位不变性，可以得到

$$\nu(\mathcal{A})=\iint f(V) \mathrm{d} \eta(V) \mathrm{d} \nu(U)=\int f(V) \mathrm{d} \eta(V)=\eta(\mathcal{A}) . \quad(7.151)$$

由于 $\mathcal{A}$ 的任意性，得到 $\nu=\eta$，证毕。 $\square$

哈尔测度和均匀球面测度密切相关，正如下面的定理所示。证明使用与前一个定理相同的方法论。

## 定理 7.23
设 $\mathcal{X}$ 为一个复欧几里德空间，设 $\mu$ 表示 $\mathcal{S}(\mathcal{X})$ 上的均匀球面测度，设 $\eta$ 表示 $\mathrm{U}(\mathcal{X})$ 上的哈尔测度。对于每个 $\mathcal{A} \in \operatorname{Borel}(\mathcal{S}(\mathcal{X}))$ 和每个 $x \in \mathcal{S}(\mathcal{X})$，有

$$\mu(\mathcal{A})=\eta(\{U \in \mathrm{U}(\mathcal{X}): U x \in \mathcal{A}\}) . \quad(7.152)$$

证明。设 $\mathcal{A}$ 为 $\mathcal{S}(\mathcal{X})$ 的任意 Borel 子集，设 $f$ 表示 $\mathcal{A}$ 的特征函数：

$$f(y)=\begin{cases} 1 & \text{如果 } y \in \mathcal{A} \\ 0 & \text{如果 } y \notin \mathcal{A} \end{cases} \quad(7.153)$$

对于每个 $y \in \mathcal{S}(\mathcal{X})$，有

$$\mu(\mathcal{A})=\int f(y) \mathrm{d} \mu(y)=\int f(U y) \mathrm{d} \mu(y) \quad(7.154)$$

对于每个 $U \in \mathrm{U}(\mathcal{X})$，根据均匀球面测度的酉不变性成立。对于所有 $U \in \mathrm{U}(\mathcal{X})$，关于哈尔测度积分并通过 Fubini 定理改变积分顺序得到

$$\mu(\mathcal{A})=\iint f(U y) \mathrm{d} \mu(y) \mathrm{d} \eta(U)=\iint f(U y) \mathrm{d} \eta(U) \mathrm{d} \mu(y) . \quad(7.155)$$

现在，对于任意固定的单位向量 $x, y \in \mathcal{S}(\mathcal{X})$，可以选择一个么正算子 $V \in \mathrm{U}(\mathcal{X})$，使得 $Vy = x$。根据哈尔测度的右么正不变性，有

$$\int f(Uy) \mathrm{d}\eta(U) = \int f(UV y) \mathrm{d}\eta(U) = \int f(Ux) \mathrm{d}\eta(U). \quad (7.156)$$

因此，

$$\begin{aligned} \mu(\mathcal{A}) &= \iint f(Uy) \mathrm{d}\eta(U) \mathrm{d}\mu(y) = \iint f(Ux) \mathrm{d}\eta(U) \mathrm{d}\mu(y) \\ &= \int f(Ux) \mathrm{d}\eta(U) = \eta\left(\left\{U \in \mathrm{U}(\mathcal{X}) : Ux \in \mathcal{A}\right\}\right) \end{aligned} \quad (7.157)$$

如所需。 $\square$

注意到前一个定理的证明没有使用测度 $\mu$ 的任何性质，除了它是归一化和么正不变的事实，可以得到以下推论。

## 推论 7.24
设 $\mathcal{X}$ 是一个复欧几里德空间，$v: \operatorname{Borel}(\mathcal{S}(\mathcal{X})) \to [0, 1]$ 是一个么正不变的 Borel 概率测度：$v(U\mathcal{A}) = v(\mathcal{A})$ 对于每个 Borel 子集 $\mathcal{A} \subseteq \mathcal{S}(\mathcal{X})$。则 $v$ 等于均匀球面测度 $\mu: \operatorname{Borel}(\mathcal{S}(\mathcal{X})) \to [0, 1]$。

## 通过对称性评估积分

一些关于均匀球面测度或者哈尔测度的积分可以通过考虑积分中的对称性来求解。例如，对于任意字母表 $\Sigma$ 和均匀球面测度 $\mu$ 在 $\mathbb{C}^\Sigma$ 上的表示，我们有

$$\int uu^* \mathrm{d}\mu(u) = \frac{\mathbb{1}}{|\Sigma|} \quad (7.159)$$

这是因为由积分表示的算子必然是正半定的，具有单位迹，并且对于每个酉算子的共轭变换都是不变的——而具有这些性质的算子只有 $\mathbb{1}/|\Sigma|$。

下面的引理给出了这个事实的一个推广，提供了对称子空间投影的另一种描述，该子空间在第 7.1.1 节中定义。

## 引理 7.25
设 $n$ 是一个正整数，$\Sigma$ 是一个字母表，$X_k = \mathbb{C}^{\Sigma}$ 表示 $k=1, \dots, n$，并且让 $\mu$ 表示 $\mathcal{S}(\mathcal{X})$ 上的均匀球面测度。它成立

$$\Pi_{X_1 \otimes \dots \otimes X_n} = \binom{|\Sigma|+n-1}{n} \int \left( u u^* \right)^{\otimes n} d\mu(u). \quad (7.160)$$

证明。让

$$P = \binom{|\Sigma|+n-1}{n} \int \left( u u^* \right)^{\otimes n} d\mu(u), \quad (7.161)$$

并且首先注意到

$$\operatorname{Tr}(P) = \binom{|\Sigma|+n-1}{n} = \operatorname{Tr} \left( \Pi_{X_1 \otimes \dots \otimes X_n} \right) \quad (7.162)$$

因为 $\mu$ 是一个归一化的测度。

接下来，由于均匀球面测度的酉不变性，对于每个 $U \in \mathrm{U}(\mathbb{C}^{\Sigma})$，有 $[P, U^{\otimes n}] = 0$。根据定理 7.16，可以得出

$$P = \sum_{\pi \in S_n} u(\pi) W_\pi \quad (7.163)$$

对于某个向量 $u \in \mathbb{C}^{S_n}$ 的选择。利用以下事实

$$u^{\otimes n} \in X_1 \otimes \dots \otimes X_n \quad (7.164)$$

对于每个单位向量 $u \in \mathbb{C}^{\Sigma}$，必然有

$$\Pi_{X_1 \otimes \dots \otimes X_n} P = P, \quad (7.165)$$

这意味着

$$\begin{aligned} P &= \frac{1}{n!} \sum_{\sigma \in S_n} W_\sigma \sum_{\pi \in S_n} u(\pi) W_\pi = \frac{1}{n!} \sum_{\pi \in S_n} \sum_{\sigma \in S_n} u(\sigma^{-1} \pi) W_\pi \\ &= \frac{1}{n!} \sum_{\sigma \in S_n} u(\sigma) \sum_{\pi \in S_n} W_\pi = \sum_{\sigma \in S_n} u(\sigma) \Pi_{X_1 \otimes \dots \otimes X_n} \end{aligned} \quad (7.166)$$

根据命题 7.1，由 (7.162) 可知

$$\sum_{\sigma \in S_n} u(\sigma) = 1, \quad (7.167)$$

因此 $P = \Pi_{X_1 \otimes \dots \otimes X_n}$，符合要求。 $\square$

下面的例子是对例子 6.11 的延续。基于它们的对称性质，分析了与 Werner 态和各向同性态类相关的两个信道。

## 例子 7.26

与例子 6.11 一样，令 $\Sigma$ 为一个字母表，令 $n = |\Sigma|$，令 $\mathcal{X} = \mathbb{C}^{\Sigma}$，并回忆起四个投影算子[^3]：

$$\Delta_0, \Delta_1, \Pi_0, \Pi_1 \in \text{Proj}(\mathcal{X} \otimes \mathcal{X}) \tag{7.168}$$

在那个例子中定义：

$$\begin{aligned} \Delta_0 &= \frac{1}{n} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{a,b}, \\ \Delta_1 &= \mathbb{1} \otimes \mathbb{1} - \frac{1}{n} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{a,b}, \\ \Pi_0 &= \frac{1}{2} \mathbb{1} \otimes \mathbb{1} + \frac{1}{2} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{b,a}, \\ \Pi_1 &= \frac{1}{2} \mathbb{1} \otimes \mathbb{1} - \frac{1}{2} \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{b,a}. \end{aligned} \tag{7.169-7.172}$$

等价地，可以写成：

$$\begin{aligned} \Delta_0 &= \frac{1}{n} (T \otimes \mathbb{1}_{\text{L}(\mathcal{X})})(W), & \Pi_0 = \frac{1}{2} \mathbb{1} \otimes \mathbb{1} + \frac{1}{2} W, \\ \Delta_1 &= \mathbb{1} \otimes \mathbb{1} - \frac{1}{n} (T \otimes \mathbb{1}_{\text{L}(\mathcal{X})})(W), & \Pi_1 = \frac{1}{2} \mathbb{1} \otimes \mathbb{1} - \frac{1}{2} W, \end{aligned} \tag{7.173-7.174}$$

对于 $T(X) = X^\top$ 表示 $\text{L}(\mathcal{X})$ 上的转置映射和

$$W = \sum_{a,b \in \Sigma} E_{a,b} \otimes E_{b,a}, \tag{7.175}$$

这是 $\mathcal{X} \otimes \mathcal{X}$ 上的交换算符。形式为

$$\lambda \Delta_0 + (1 - \lambda) \frac{\Delta_1}{n^2 - 1} \text{ 和 } \lambda \frac{\Pi_0}{\binom{n+1}{2}} + (1 - \lambda) \frac{\Pi_1}{\binom{n}{2}} \tag{7.176}$$

对于 $\lambda \in [0, 1]$，它们在例子 6.11 中被引入为各向同性态和 Werner 态。

[^3]: 使用第 7.1.1 节中引入的符号，可以交替写成 $\Pi_0 = \Pi_{\mathcal{X} \textcircled{\vee} \mathcal{X}}$ 和 $\Pi_1 = \Pi_{\mathcal{X} \textcircled{\wedge} \mathcal{X}}$。在这个例子中，符号 $\Pi_0$ 和 $\Pi_1$ 将用于保持与例子 6.11 的一致性。

现在，考虑信道 $\Xi \in \text{C}(\mathcal{X} \otimes \mathcal{X})$ 定义为

$$\Xi(X) = \int (U \otimes U) X (U \otimes U)^* \mathrm{d}\eta(U) \tag{7.177}$$

对于所有的 $X \in \text{L}(\mathcal{X} \otimes \mathcal{X})$，其中 $\eta$ 表示 $\text{U}(\mathcal{X})$ 上的 Haar 测度。根据 Haar 测度的酉不变性，对于每个 $X \in \text{L}(\mathcal{X} \otimes \mathcal{X})$ 和 $U \in \text{U}(\mathcal{X})$，有 $[\Xi(X), U \otimes U] = 0$。根据定理 7.16，它成立：

$$\Xi(X) \in \text{span}\{\mathbb{1} \otimes \mathbb{1}, W\} = \text{span}\{\Pi_0, \Pi_1\}, \tag{7.178}$$

因此必须成立

$$\Xi(X) = \alpha(X) \Pi_0 + \beta(X) \Pi_1 \tag{7.179}$$

对于 $\alpha(X), \beta(X) \in \mathbb{C}$，它们是依赖于 $X$ 的复数，并且线性相关。信道 $\Xi$ 是自伴的，并且满足 $\Xi(\mathbb{1} \otimes \mathbb{1}) = \mathbb{1} \otimes \mathbb{1}$ 和 $\Xi(W) = W$，因此 $\Xi(\Pi_0) = \Pi_0$ 和 $\Xi(\Pi_1) = \Pi_1$。下面两个方程成立：

$$\begin{aligned} \alpha(X) &= \frac{1}{\binom{n+1}{2}} \langle \Pi_0, \Xi(X) \rangle = \frac{1}{\binom{n+1}{2}} \langle \Xi(\Pi_0), X \rangle = \frac{1}{\binom{n+1}{2}} \langle \Pi_0, X \rangle \\ \beta(X) &= \frac{1}{\binom{n}{2}} \langle \Pi_1, \Xi(X) \rangle = \frac{1}{\binom{n}{2}} \langle \Xi(\Pi_1), X \rangle = \frac{1}{\binom{n}{2}} \langle \Pi_1, X \rangle. \end{aligned} \tag{7.180}$$

因此可以得出结论

$$\Xi(X) = \frac{1}{\binom{n+1}{2}} \langle \Pi_0, X \rangle \Pi_0 + \frac{1}{\binom{n}{2}} \langle \Pi_1, X \rangle \Pi_1. \tag{7.181}$$

从这个表达式可以明显看出，对于任何密度算子输入，信道 $\Xi$ 的输出是一个 Werner 态，而且每个 Werner 态都被这个信道固定。这个信道有时被称为 Werner 旋转信道。

一个不同但密切相关的信道 $\Lambda \in \text{C}(\mathcal{X} \otimes \mathcal{X})$ 被定义为

$$\Lambda(X) = \int (U \otimes \bar{U}) X (U \otimes \bar{U})^* \mathrm{d}\eta(U) \tag{7.182}$$

对于所有 $X \in \text{L}(\mathcal{X} \otimes \mathcal{X})$，其中 $\eta$ 再次表示 $\text{U}(\mathcal{X})$ 上的 Haar 测度。通过利用上述信道 $\Xi$ 的分析，可以得到该信道的另一种表达式。这个过程的第一步是观察到 $\Lambda$ 可以通过以下方式将信道 $\Xi$ 与偏转置组合得到：

$$\Lambda = (\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \text{T}) \Xi (\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \text{T}). \tag{7.183}$$

然后，使用以下恒等式

$$\begin{aligned} (\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \text{T})(\Pi_0) &= \frac{n + 1}{2} \Delta_0 + \frac{1}{2} \Delta_1, \\ (\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \text{T})(\Pi_1) &= -\frac{n - 1}{2} \Delta_0 + \frac{1}{2} \Delta_1, \end{aligned} \tag{7.184}$$

可以得到

$$\Lambda(X) = \langle\Delta_0, X\rangle \Delta_0 + \frac{1}{n^2 - 1} \langle\Delta_1, X\rangle \Delta_1. \tag{7.185}$$

在任何密度算子输入上，信道 $\Lambda$ 的输出是一个各向同性的态，而且每个各向同性的态都被 $\Lambda$ 固定。信道 $\Lambda$ 有时被称为各向同性旋转信道。

从信道 $\Xi$ 和 $\Lambda$ 的规范可以明显看出，以下表达式成立，其中 $\Phi_U$ 表示由 $\Phi_U(X) = UXU^*$ 定义的酉信道，对于每个 $X \in \text{L}(\mathcal{X})$：

$$\begin{aligned} \Xi &\in \text{conv} \left\{ \Phi_U \otimes \Phi_U : U \in \text{U}(\mathcal{X}) \right\}, \\ \Lambda &\in \text{conv} \left\{ \Phi_U \otimes \Phi_{\bar{U}} : U \in \text{U}(\mathcal{X}) \right\}. \end{aligned} \tag{7.186}$$

由此可知，$\Xi$ 和 $\Lambda$ 都是混合酉信道，也是 LOCC 信道。事实上，这两个信道可以在没有通信的情况下实现——只需要本地操作和共享随机性即可。

最后，对于任意选择的正交单位向量 $x, y \in \mathcal{X}$，可以观察到以下不等式：

$$\begin{aligned} \langle\Pi_0, xx^* \otimes yy^*\rangle = \frac{1}{2}, & \quad \langle\Pi_1, xx^* \otimes yy^*\rangle = \frac{1}{2}, \\ \langle\Pi_0, xx^* \otimes xx^*\rangle = 1, & \quad \langle\Pi_1, xx^* \otimes xx^*\rangle = 0. \end{aligned} \tag{7.187}$$

因此，对于每个 $\alpha \in [0, 1]$ 的选择，有

$$\Xi(xx^* \otimes (\alpha xx^* + (1 - \alpha)yy^*)) = \frac{1 + \alpha}{2} \frac{\Pi_0}{\binom{n+1}{2}} + \frac{1 - \alpha}{2} \frac{\Pi_1}{\binom{n}{2}}. \tag{7.188}$$

由于 $\Xi$ 是一个可分离信道，并且

$$xx^* \otimes (\alpha xx^* + (1 - \alpha)yy^*) \in \text{SepD}(\mathcal{X} : \mathcal{X}) \tag{7.189}$$

是一个可分离态，对于每个 $\alpha \in [0, 1]$，由此可知状态 (7.188) 也是可分离的。等价地，Werner 态

$$\lambda \frac{\Pi_0}{\binom{n+1}{2}} + (1 - \lambda) \frac{\Pi_1}{\binom{n}{2}} \tag{7.190}$$

对于所有 $\lambda \in [1/2, 1]$ 是可分离的。状态 (7.190) 的偏转置是

$$\frac{2\lambda - 1}{n} \Delta_0 + \left(1 - \frac{2\lambda - 1}{n}\right) \frac{\Delta_1}{n^2 - 1}. \tag{7.191}$$

在假设 $\lambda \in [1/2, 1]$ 的情况下，状态 (7.190) 是可分离的，因此它的偏转置也是可分离的。由此可知，各向同性状态

$$\lambda \Delta_0 + (1 - \lambda) \frac{\Delta_1}{n^2 - 1} \tag{7.192}$$

对于所有 $\lambda \in [0, 1/n]$ 都是可分离的。

## 7.2.2 单位不变测度的应用

对于均匀球面测度和 Haar 测度的积分在量子信息理论中是有用的工具，并且存在许多依赖它们的有趣应用的例子。下面介绍三个例子，并在第 7.3.2 节中介绍涉及测度集中现象的更多例子。

### 量子 de Finetti 定理

直观地说，量子 de Finetti 定理指出，如果一组相同寄存器的状态是可交换的，那么其中任意数量的寄存器的约化态必须接近于相同乘积态的凸组合。首先，这个定理将被陈述和证明对于对称纯态，然后使用定理 7.13 可以得出关于任意可交换态的更一般的陈述。

**定理 7.27.** 设 $n$ 是一个正整数，$\Sigma$ 是一个字母表，$X_1, \ldots, X_n$ 是共享相同经典状态集 $\Sigma$ 的寄存器。对于每个对称单位向量 $v \in \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n$ 和每个正整数 $k \in \{1, \ldots, n\}$，存在一个密度算子

$$ \tau \in \text{conv} \left\{ (u u^*)^{\otimes k} : u \in \mathcal{S}(\mathbb{C}^{\Sigma}) \right\} \tag{7.193} $$

使得

$$ \left\| (v v^*)[X_1, \ldots, X_k] - \tau \right\|_1 \leq \frac{4k(|\Sigma| - 1)}{n + 1}. \tag{7.194} $$

**证明.** 将证明该定理的要求由运算符号满足

$$ \tau = \binom{n + |\Sigma| - 1}{|\Sigma| - 1} \int \langle (u u^*)^{\otimes n}, v v^* \rangle (u u^*)^{\otimes k} \, \mathrm{d}\mu(u), \tag{7.195} $$

用 $\mu$ 表示在 $\mathcal{S}(\mathbb{C}^{\Sigma})$ 上的均匀球面测度。从其定义可以明显看出 $\tau$ 是正半定的，再结合引理 7.25 和假设 $v \in \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n$，可以得到 $\text{Tr}(\tau) = 1$。

为了建立不等式 (7.194)，定义如下会更方便

$$ N_m = \binom{m + |\Sigma| - 1}{|\Sigma| - 1} \tag{7.196} $$

对于每个非负整数 $m$。下面是关于比值 $N_{n-k}$ 和 $N_n$ 的界限：

$$ \begin{aligned} 1 \geq \frac{N_{n-k}}{N_n} &= \frac{n-k+|\Sigma|-1}{n+|\Sigma|-1} \cdots \frac{n-k+1}{n+1} \\ &\geq \left( \frac{n-k+1}{n+1} \right)^{|\Sigma|-1} \geq 1 - \frac{k(|\Sigma|-1)}{n+1}. \end{aligned} \tag{7.197} $$

对于每个单位向量 $u \in \mathcal{S}(\mathbb{C}^\Sigma)$ 和每个正整数 $m$，定义一个投影算子 $\Delta_{m,u}$ 等于 $(u u^*)^{\otimes m}$ 并且定义一个算子 $P_u \in \text{Pos}(X_1 \otimes \dots \otimes X_k)$ 作为

$$ P_u = \text{Tr}_{X_{k+1} \otimes \dots \otimes X_n} \left( (\mathbb{1}_{X_1 \otimes \dots \otimes X_k} \otimes \Delta_{n-k, u}) v v^* \right). \tag{7.199} $$

根据引理 7.25，再加上假设 $v \in \mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n$，我们有

$$vv^* = N_{n-k} \int \left(\mathbb{1}_{X_1 \otimes \cdots \otimes X_k} \otimes \Delta_{n-k,u} \right) vv^* \mathrm{d}\mu(u), \tag{7.200}$$

因此

$$(vv^*)[X_1, \dots, X_k] = N_{n-k} \int P_u \mathrm{d}\mu(u). \tag{7.201}$$

这个密度算子可以与 $\tau$ 进行比较，它可以表示为

$$\tau = N_n \int \Delta_{k,u} P_u \Delta_{k,u} \mathrm{d}\mu(u). \tag{7.202}$$

证明的剩余部分的主要目标是限制算子的迹范数

$$\frac{1}{N_{n-k}} (vv^*)[X_1, \dots, X_k] - \frac{1}{N_n} \tau = \int (P_u - \Delta_{k,u} P_u \Delta_{k,u}) \mathrm{d}\mu(u), \tag{7.203}$$

因为这样的限制将直接导致迹范数的限制

$$\left\| (vv^*)[X_1, \dots, X_k] - \tau \right\|_1. \tag{7.204}$$

算子恒等式

$$A - BAB = A(\mathbb{1} - B) + (\mathbb{1} - B)A - (\mathbb{1} - B)A(\mathbb{1} - B), \tag{7.205}$$

对于给定空间上的任意两个方阵算子 $A$ 和 $B$，这个恒等式将会很有用。它成立

$$\int P_u(\mathbb{1} - \Delta_{k,u}) \mathrm{d}\mu(u) = \left( \frac{1}{N_{n-k}} - \frac{1}{N_n} \right) (vv^*)[X_1, \dots, X_k] \tag{7.206}$$

因此

$$\left\| \int P_u(\mathbb{1} - \Delta_{k,u}) \mathrm{d}\mu(u) \right\|_1 = \left| \frac{1}{N_{n-k}} - \frac{1}{N_n} \right|. \tag{7.207}$$

通过类似的推理，可以得出

$$\left\| \int (\mathbb{1} - \Delta_{k,u}) P_u \mathrm{d}\mu(u) \right\|_1 = \left| \frac{1}{N_{n-k}} - \frac{1}{N_n} \right|. \tag{7.208}$$

此外，还有一个关系式：

$$\begin{aligned} \left\|\int(\mathbb{1}-\Delta_{k,u})P_u(\mathbb{1}-\Delta_{k,u}) \mathrm{d}\mu(u)\right\|_1 &= \operatorname{Tr}\left(\int(\mathbb{1}-\Delta_{k,u})P_u(\mathbb{1}-\Delta_{k,u}) \mathrm{d}\mu(u)\right) \\ &= \operatorname{Tr}\left(\int P_u(\mathbb{1}-\Delta_{k,u}) \mathrm{d}\mu(u)\right) = \left(\frac{1}{N_{n-k}}-\frac{1}{N_n}\right), \end{aligned} \tag{7.209}$$

因此，根据三角不等式和恒等式（7.205），可以得出

$$\left\|\frac{1}{N_{n-k}}\left(v v^*\right)\left[X_1, \ldots, X_k\right]-\frac{1}{N_n} \tau\right\|_1 \leq 3\left(\frac{1}{N_{n-k}}-\frac{1}{N_n}\right). \tag{7.210}$$

在确定算子（7.203）的迹范数上界之后，定理得证：

$$\begin{aligned} \left\|\left(v v^*\right)\left[X_1, \ldots, X_k\right]-\tau\right\|_1 &\leq N_{n-k}\left\|\frac{1}{N_{n-k}}\left(v v^*\right)\left[X_1, \ldots, X_k\right]-\frac{1}{N_n} \tau\right\|_1 \\ &\quad +N_{n-k}\left\|\frac{1}{N_n} \tau-\frac{1}{N_{n-k}} \tau\right\|_1 \tag{7.211} \\ &\leq 4\left(1-\frac{N_{n-k}}{N_n}\right) \\ &\leq \frac{4 k(|\Sigma|-1)}{n+1}, \end{aligned}$$

如所需。 $\square$

## 推论 7.28（量子 de Finetti 定理）

设 $n$ 是一个正整数，$\Sigma$ 是一个字母表，$X_1, \dots, X_n$ 是共享相同经典状态集合 $\Sigma$ 的寄存器。对于每个可交换的密度算子 $\rho \in \mathrm{D}\left(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n\right)$ 和每个正整数 $k \in \{1, \dots, n\}$, 存在一个密度算子

$$\tau \in \operatorname{conv}\left\{\sigma^{\otimes k}: \sigma \in \mathrm{D}\left(\mathbb{C}^{\Sigma}\right)\right\} \tag{7.212}$$

使得

$$\left\|\rho[X_1, \dots, X_k]-\tau\right\|_1 \leq \frac{4 k\left(|\Sigma|^2-1\right)}{n+1}. \tag{7.213}$$

**证明**。设 $Y_1, \ldots, Y_n$ 是寄存器，它们共享经典状态集合 $\Sigma$。根据定理 7.13，存在一个对称的单位向量

$$v \in (\mathcal{X}_1 \otimes \mathcal{Y}_1) \otimes \cdots \otimes (\mathcal{X}_n \otimes \mathcal{Y}_n), \tag{7.214}$$

表示复合寄存器 $((\mathcal{X}_1, \mathcal{Y}_1), \ldots, (\mathcal{X}_n, \mathcal{Y}_n))$ 的纯态，具有以下性质

$$(v v^*) [\mathcal{X}_1, \ldots, \mathcal{X}_n] = \rho. \tag{7.215}$$

根据定理 7.27，存在一个密度算符

$$\tilde{\xi} \in \operatorname{conv} \left\{ (u u^*)^{\otimes k} : u \in \mathcal{S}\left(\mathbb{C}^{\Sigma} \otimes \mathbb{C}^{\Sigma}\right) \right\} \tag{7.216}$$

表示复合寄存器的状态 $((\mathcal{X}_1, \mathcal{Y}_1), \ldots, (\mathcal{X}_k, \mathcal{Y}_k))$，使得

$$\left\| (v v^*)[(\mathcal{X}_1, \mathcal{Y}_1), \ldots, (\mathcal{X}_k, \mathcal{Y}_k)] - \tilde{\xi} \right\|_1 \le \frac{4k (|\Sigma|^2 - 1)}{n+1}. \tag{7.217}$$

取 $\tau = \tilde{\xi}[\mathcal{X}_1, \ldots, \mathcal{X}_k]$，则有 $\tau \in \operatorname{conv} \left\{ \sigma^{\otimes k} : \sigma \in \operatorname{D}(\mathbb{C}^{\Sigma}) \right\}$ (7.218) 和所需的界

$$\begin{aligned} \| \rho [\mathcal{X}_1, \ldots, \mathcal{X}_k] - \tau \|_1 &\le \left\| (v v^*) [(\mathcal{X}_1, \mathcal{Y}_1), \ldots, (\mathcal{X}_k, \mathcal{Y}_k)] - \tilde{\xi} \right\|_1 \\ &\le \frac{4k (|\Sigma|^2 - 1)}{n+1} \end{aligned} \tag{7.219}$$

由于在部分追踪下迹范数的单调性，得到 $\square$

## 纯量子态的最优克隆

设 $\Sigma$ 为一个字母表，$n$ 和 $m$ 为正整数，且 $n \le m$，$\mathcal{X}_1, \ldots, \mathcal{X}_m$ 为寄存器，它们都共享相同的经典状态 $\Sigma$。在克隆任务中，假设 $(\mathcal{X}_1, \ldots, \mathcal{X}_n)$ 的状态为

$$\rho^{\otimes n} \in \operatorname{D}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_n), \tag{7.220}$$

对于某个选择的 $\rho \in \operatorname{D}(\mathbb{C}^{\Sigma})$，目标是将 $(\mathcal{X}_1, \ldots, \mathcal{X}_n)$ 转化为 $(\mathcal{X}_1, \ldots, \mathcal{X}_m)$ 以使得该寄存器的结果状态尽可能接近

$$\rho^{\otimes m} \in \operatorname{D}(\mathcal{X}_1 \otimes \cdots \otimes \mathcal{X}_m). \tag{7.221}$$

可以考虑给定信道的质量 $\Phi \in \mathrm{C}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n, \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_m)$ (7.222) 以各种具体方式执行此任务。例如，可以通过测量 $\Phi(\rho^{\otimes n})$ 与 $\rho^{\otimes m}$ 之间的接近程度来衡量，可以使用迹范数、其他范数或保真度函数；可以考虑在可能的 $\rho$ 选择上的平均接近程度，或者考虑在所有 $\rho$ 或某些 $\rho$ 可能选择的子集上的最坏情况。最典型的情况是假设 $\rho$ 是纯态——混合态情况比纯态情况更加复杂且具有非常不同的特性。

在这里考虑的克隆任务的具体变体是选择一个形式为 (7.222) 的通道，以便最大化最小保真度

$$\alpha(\Phi) = \inf_{u \in \mathrm{S}(\mathbb{C}^\Sigma)} \mathrm{F}\left( \Phi\left( (uu^*)^{\otimes n} \right), (uu^*)^{\otimes m} \right) \tag{7.223}$$

对于所有纯态 $\rho = uu^*$，以下定理确定了这个数量的上界，并且说明这个上界在某些通道 $\Phi$ 的选择下可以实现。

### 定理 7.29 (Werner)
设 $\Sigma$ 为一个字母表，设 $n$ 和 $m$ 为正整数，其中 $n \le m$，并且设 $\mathcal{X}_1, \dots, \mathcal{X}_m$ 为复欧几里得空间。对于所有 $k=1, \dots, m$，对于每个通道 $\Phi \in \mathrm{C}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n, \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_m)$，有

$$\inf_{u \in \mathrm{S}(\mathbb{C}^\Sigma)} \left\langle \Phi\left( (uu^*)^{\otimes n} \right), (uu^*)^{\otimes m} \right\rangle \le \frac{N_n}{N_m}, \tag{7.224}$$

其中

$$N_k = \binom{k + |\Sigma| - 1}{|\Sigma| - 1} \tag{7.225}$$

对于每个正整数 $k$，还存在一个通道 $\Phi$，其形式如上所示，在 (7.224) 中达到了相等。

**证明**。在 $\mathrm{S}(\mathbb{C}^\Sigma)$ 上均匀球面测度方面，(7.224) 中的下确界不会超过平均值：

$$\inf_{u \in \mathrm{S}(\mathbb{C}^\Sigma)} \left\langle \Phi\left( (uu^*)^{\otimes n} \right), (uu^*)^{\otimes m} \right\rangle \le \int \left\langle \Phi\left( (uu^*)^{\otimes n} \right), (uu^*)^{\otimes m} \right\rangle \mathrm{d}\mu(u). \tag{7.226}$$

由于 $(uu^*)^{\otimes n} \le \Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n}$ 对于每个 $u \in S(\mathbb{C}^{\Sigma})$ 成立，因此

$$\begin{aligned} \int \langle \Phi \left( (uu^*)^{\otimes n} \right), (uu^*)^{\otimes m} \rangle d\mu(u) &\le \int \langle \Phi \left( \Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n} \right), (uu^*)^{\otimes m} \rangle d\mu(u) \\ &= \frac{1}{N_m} \langle \Phi \left( \Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n} \right), \Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_m} \rangle \tag{7.227} \\ &\le \frac{1}{N_m} \operatorname{Tr} \left( \Phi \left( \Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n} \right) \right) \\ &= \frac{N_n}{N_m}. \end{aligned}$$

这证实了所需的界限 (7.224)。

还需要证明存在一个通道 $\Phi \in \mathcal{C}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n, \mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_m)$ (7.228) 在 (7.224) 中达到了相等。定义

$$\begin{aligned} \Phi(X) &= \frac{N_n}{N_m} \Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_m} (X \otimes \mathbb{1}_{\mathcal{X}_{n+1} \otimes \dots \otimes \mathcal{X}_m}) \Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_m} \\ &\quad + \langle \mathbb{1}_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n} - \Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n}, X \rangle \sigma \end{aligned} \tag{7.229}$$

对于所有 $X \in \mathrm{L}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n)$, 其中 $\sigma \in \mathrm{D}(\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_m)$ 是任意的密度算子。观察到 $\Phi$ 是完全正的，且由下式可知 $\Phi$ 是保迹的：

$$\operatorname{Tr}_{\mathcal{X}_{n+1} \otimes \dots \otimes \mathcal{X}_m} (\Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_m}) = \frac{N_m}{N_n} \Pi_{\mathcal{X}_1 \otimes \dots \otimes \mathcal{X}_n}. \tag{7.230}$$

直接计算表明

$$\langle (uu^*)^{\otimes m}, \Phi \left( (uu^*)^{\otimes n} \right) \rangle = \frac{N_n}{N_m} \tag{7.231}$$

对于每个单位向量 $u \in \mathbb{C}^{\Sigma}$, 这完成了证明。 $\square$

### 例 7.30
例 2.33 中描述的信道是最优克隆信道，在 $\Sigma = \{0, 1\}, n = 1$ 的情况下实现了 (7.224) 中的等式，并且 $m = 2$。

## 完全去极化信道附近的单态信道

本节中在量子信息理论中应用单元不变变量的最后一个示例表明，所有足够接近完全去极化信道的单态信道必须是混合单元信道。以下引理将用于证明这个事实。

### 引理 7.31
设 $\mathcal{X}$ 为具有维度 $n \ge 2$ 的复欧几里得空间，设 $\eta$ 表示 $\mathrm{U}(\mathcal{X})$ 上的哈尔测度，设 $\Omega \in \mathrm{C}(\mathcal{X})$ 表示相对于空间 $\mathcal{X}$ 的完全去极化信道。映射 $\Xi \in \mathrm{CP}(\mathcal{X} \otimes \mathcal{X})$ 定义为

$$\Xi(X) = \int \langle \operatorname{vec}(U) \operatorname{vec}(U)^*, X \rangle \operatorname{vec}(U) \operatorname{vec}(U)^* \mathrm{d}\eta(U) \tag{7.232}$$

对于每个 $X \in \mathrm{L}(\mathcal{X} \otimes \mathcal{X})$ 给出

$$\Xi = \frac{1}{n^2 - 1} \left( \mathbb{1}_{\mathrm{L}(\mathcal{X})} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})} - \Omega \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})} - \mathbb{1}_{\mathrm{L}(\mathcal{X})} \otimes \Omega + n^2 \Omega \otimes \Omega \right) \tag{7.233}$$

**证明**。设 $V \in \mathrm{U}(\mathcal{X} \otimes \mathcal{X} \otimes \mathcal{X} \otimes \mathcal{X})$ 是由方程定义的置换算子

$$V \operatorname{vec}(Y \otimes Z) = \operatorname{vec}(Y) \otimes \operatorname{vec}(Z), \tag{7.234}$$

对于所有 $Y, Z \in \mathrm{L}(\mathcal{X})$ 成立。或者，这个算子可以由方程定义

$$V(x_1 \otimes x_2 \otimes x_3 \otimes x_4) = x_1 \otimes x_3 \otimes x_2 \otimes x_4 \tag{7.235}$$

对于所有的 $x_1, x_2, x_3, x_4 \in \mathcal{X}$ 成立。由于 $V$ 是其自身的逆，因此有

$$V(\operatorname{vec}(Y) \otimes \operatorname{vec}(Z)) = \operatorname{vec}(Y \otimes Z) \tag{7.236}$$

对于所有的 $Y, Z \in \mathrm{L}(\mathcal{X})$ 成立。对于每个 $\Phi_0, \Phi_1 \in \mathrm{T}(\mathcal{X})$ 的选择，有

$$V J(\Phi_0 \otimes \Phi_1) V^* = J(\Phi_0) \otimes J(\Phi_1). \tag{7.237}$$

现在，$\Xi$ 的 Choi 表示为

$$J(\Xi) = \int \operatorname{vec}(U) \operatorname{vec}(U)^* \otimes \operatorname{vec}(\overline{U}) \operatorname{vec}(\overline{U})^* \mathrm{d}\eta(U), \tag{7.238}$$

因此

$$V J(\Xi) V^* = \int \operatorname{vec}(U \otimes \overline{U}) \operatorname{vec}(U \otimes \overline{U})^* \mathrm{d}\eta(U). \tag{7.239}$$

这个算子是各向同性扭曲通道的Choi表示

$$\Lambda(X) = \int \left( U \otimes \bar{U} \right) X \left( U \otimes \bar{U} \right)^* d\eta(U) \tag{7.240}$$

在例7.26中定义。从该例子中提出的分析可以得出结论，

$$\begin{aligned} V J(\Xi) V^* &= \frac{1}{n^2} J(\mathbb{1}_{\text{L}(\mathcal{X})}) \otimes J(\mathbb{1}_{\text{L}(\mathcal{X})}) \\ &+ \frac{1}{n^2-1} \left( n J(\Omega) - \frac{1}{n} J(\mathbb{1}_{\text{L}(\mathcal{X})}) \right) \otimes \left( n J(\Omega) - \frac{1}{n} J(\mathbb{1}_{\text{L}(\mathcal{X})}) \right). \end{aligned} \tag{7.241}$$

通过展开表达式(7.241)并利用恒等式(7.237)，可以得到所需的(7.233)。 $\square$

**定理7.32.** 设 $\mathcal{X}$ 为一个维度为 $n \ge 2$ 的复欧几里得空间，对于每个单位通道 $\Phi \in \text{C}(\mathcal{X})$，有

$$\frac{n^2-2}{n^2-1} \Omega + \frac{1}{n^2-1} \Phi \tag{7.242}$$

是一个混合么正通道。

**证明.** 设 $\Psi \in \text{CP}(\mathcal{X})$ 为定义的映射：

$$\Psi(X) = \int \langle \text{vec}(U) \text{vec}(U)^*, J(\Phi) \rangle UXU^* d\eta(U), \tag{7.243}$$

对于 $\eta$ 是 $\text{U}(\mathcal{X})$ 上的 Haar 测度。它成立

$$\int \text{vec}(U) \text{vec}(U)^* d\eta(U) = \frac{1}{n} \mathbb{1}_{\mathcal{X} \otimes \mathcal{X}}, \tag{7.244}$$

因此

$$\int \langle \text{vec}(U) \text{vec}(U)^*, J(\Phi) \rangle d\eta(U) = \frac{1}{n} \text{Tr}(J(\Phi)) = 1. \tag{7.245}$$

由此可知，映射 $\Psi$ 是一个混合酉通道。根据引理7.31，有 $J(\Psi) = \Xi(J(\Phi))$，其中 $\Xi \in \text{CP}(\mathcal{X} \otimes \mathcal{X})$ 被定义为

$$\Xi = \frac{1}{n^2-1} \left( \mathbb{1}_{\text{L}(\mathcal{X})} \otimes \mathbb{1}_{\text{L}(\mathcal{X})} - \Omega \otimes \mathbb{1}_{\text{L}(\mathcal{X})} - \mathbb{1}_{\text{L}(\mathcal{X})} \otimes \Omega + n^2 \Omega \otimes \Omega \right). \tag{7.246}$$

根据 $\Phi$ 是一个单位通道的假设，有

$$(\Omega \otimes \mathbb{1}_{\text{L}(\mathcal{X})})(J(\Phi)) = (\mathbb{1}_{\text{L}(\mathcal{X})} \otimes \Omega)(J(\Phi)) = (\Omega \otimes \Omega)(J(\Phi)) = \frac{\mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{X}}}{n}, \tag{7.247}$$

因此

$$J(\Psi) = \frac{1}{n^2 - 1} J(\Phi) + \frac{n^2 - 2}{n(n^2 - 1)} \mathbb{1}_{\mathcal{X}} \otimes \mathbb{1}_{\mathcal{X}}. \tag{7.248}$$

这相当于 $\Psi$ 等于(7.242)，从而完成了证明。 $\square$

**推论7.33.** 设 $\mathcal{X}$ 为一个复欧几里得空间，维度为 $n \ge 2$，设 $\Omega \in \text{C}(\mathcal{X})$ 表示 $\mathcal{X}$ 上的完全去极化通道，设 $\Phi \in \text{T}(\mathcal{X})$ 为一个保迹且幺正的映射，满足

$$\|J(\Omega) - J(\Phi)\| \le \frac{1}{n(n^2 - 1)}. \tag{7.249}$$

它成立 $\Phi$ 是一个混合幺正通道。

**证明.** 定义一个映射 $\Psi \in \text{T}(\mathcal{X})$ 为

$$\Psi = (n^2 - 1)\Phi - (n^2 - 2)\Omega. \tag{7.250}$$

它成立 $\Psi$ 是保迹且幺正的。此外，有

$$J(\Psi) = (n^2 - 1)(J(\Phi) - J(\Omega)) + J(\Omega) = (n^2 - 1)(J(\Phi) - J(\Omega)) + \frac{1}{n} \mathbb{1}_{\mathcal{X} \otimes \mathcal{X}}, \tag{7.251}$$

根据推论的假设，这意味着 $\Psi$ 是完全正的。根据定理7.32，可以得出

$$\frac{n^2 - 2}{n^2 - 1} \Omega + \frac{1}{n^2 - 1} \Psi = \Phi \tag{7.252}$$

是一个混合酉通道，完成了证明。 $\square$

## 7.3 测度集中及其应用

前一节介绍的酉不变测度展示了一种被称为测度集中的现象[^4]。在复欧几里得空间 $\mathcal{X}$ 的单位球面上定义的均匀球面测度 $\mu$ 的情况下，这种现象表现为对于每个 Lipschitz 连续函数 $f : \mathcal{S}(\mathcal{X}) \to \mathbb{R}$，$\mathcal{S}(\mathcal{X})$ 上 $f$ 与其平均值（或者中位数值）显著不同的子集的测度相对较小。随着 $\mathcal{X}$ 的维度增加，这种现象变得越来越明显。

在量子信息理论中，测度集中在概率方法的背景下特别有用。通过考虑这些对象的随机选择（通常基于均匀球面测度或哈尔测度），然后进行分析，证明了具有某些属性的通道的存在。感兴趣的各种对象可以通过考虑这些对象的随机选择，然后证明具有某些属性的随机选择的对象具有非零概率。这种方法已成功地用于证明存在一些有趣的对象类，而这些对象的显式构造是未知的。

本节将解释这种方法论，其主要目标是证明量子通道的最小输出熵是非可加的。为了实现这个目标，建立了关于均匀球面测度的浓度界限，从而得到了一个被称为 Dvoretzky 定理的渐近强形式。

### 7.3.1 莱维引理和德沃雷茨基定理

本小节为前一节中定义的测度的浓度现象提供了相关事实的证明。将介绍一些界限，主要针对 Dvoretzky 定理的证明，该定理涉及给定复欧几里得空间 $\mathcal{X}$ 的一个相对较大子空间 $\mathcal{V}$，其中给定的 Lipschitz 函数 $f : \mathcal{S}(\mathcal{X}) \to \mathbb{R}$ 从其均匀球面测度的平均值或中位数值上不会明显偏离。

[^4]: 测度浓度不仅限于前一节介绍的测度，它是一种更普遍的现象。然而，对于本书的目的，仅考虑相对于那些特定测度的测度浓度就足够了。

### 高斯测度的集中界限

为了证明关于均匀球面测度的集中界限，对于给定的复欧几里得空间 $\mathcal{X}$，开始时证明标准高斯测度在 $\mathbb{R}^n$ 上的类似结果是有帮助的。定理7.34在下面陈述和证明了这样一个结果，它作为后续集中界限的起点。

在下面陈述的表示集中界限的定理中，包括定理7.34，需要引用某些普遍的实数常数。作为一般约定，这些常数将被表示为 $\delta, \delta_1, \delta_2$ 等等，并且必须选择足够小以使各个定理成立。尽管优化这些绝对常数不一定是无趣或不重要的，但在本书中，这个目标将被视为次要的。对于这些常数的合适值将在每种情况下给出，但在某些情况下，选择这些值是为了简化表达式和证明，而不是优化它们的值。

**定理7.34.** 存在一个正实数 $\delta_1 > 0$，满足以下条件。对于任意正整数 $n$ 的选择，一个 $\kappa$-Lipschitz 函数 $f : \mathbb{R}^n \to \mathbb{R}$ 和一个正实数 $\varepsilon > 0$，有以下结论：

$$\text{Pr} \left( f(X_1, \dots, X_n) - \mathbb{E}(f(X_1, \dots, X_n)) \ge \varepsilon \right) \le \exp \left( - \frac{\delta_1 \varepsilon^2}{\kappa^2} \right), \tag{7.253}$$

其中 $X_1, \dots, X_n$ 是独立同分布的标准正态随机变量。

**备注7.35.** 可以取 $\delta_1 = 2 / \pi^2$。

定理7.34的证明将使用接下来的两个引理。第一个引理是一个相当标准的平滑论证，将允许在定理的证明中应用基本的多元微积分。

**引理7.36.** 让 $n$ 是一个正整数，让 $f : \mathbb{R}^n \to \mathbb{R}$ 是一个 $\kappa$-Lipschitz 函数，并且让 $\varepsilon > 0$ 是一个正实数。存在一个可微的 $\kappa$-Lipschitz 函数 $g : \mathbb{R}^n \to \mathbb{R}$，使得对于每个 $x \in \mathbb{R}^n$，都有 $|f(x) - g(x)| \le \varepsilon$ 成立。

**证明.** 对于每个 $\delta > 0$，定义一个函数 $g_\delta : \mathbb{R}^n \to \mathbb{R}$ 为
$$g_{\delta}(x) = \int f(x + \delta z) \, \mathrm{d}\gamma_n(z) \tag{7.254}$$
对于所有的 $x \in \mathbb{R}^n$，其中 $\gamma_n$ 表示 $\mathbb{R}^n$ 上的标准高斯测度。将证明通过选择适当的 $\delta$，设置 $g = g_\delta$ 满足引理的要求。

首先，通过假设 $f$ 是 $\kappa$-Lipschitz，我们有
$$|f(x) - g_\delta(x)| \le \int |f(x) - f(x+\delta z)| \mathrm{d}\gamma_n(z) \le \delta \kappa \int \|z\| \mathrm{d}\gamma_n(z) \le \delta \kappa \sqrt{n} \tag{7.255}$$
对于所有的 $x \in \mathbb{R}^n$ 和 $\delta > 0$。在第1章中，(7.255) 中的最后一个不等式使用了 (1.282)。此时，可以固定
$$\delta = \frac{\varepsilon}{\kappa \sqrt{n}} \tag{7.256}$$
并且 $g = g_\delta$，使得对于每个 $x \in \mathbb{R}^n$，$|f(x) - g(x)| \le \varepsilon$ 成立。

接下来，我们证明 $g$ 是 $\kappa$-Lipschitz，如下计算所示：
$$|g(x) - g(y)| \le \int |f(x + \delta z) - f(y + \delta z)| \mathrm{d}\gamma_n(z) \le \int \kappa \|x - y\| \mathrm{d}\gamma_n(z) = \kappa \|x - y\|, \tag{7.257}$$
对于每个 $x, y \in \mathbb{R}^n$ 成立。

仍需证明 $g$ 是可微的。利用标准高斯测度的定义，可以计算出 $g$ 在任意点 $x \in \mathbb{R}^n$ 的梯度为
$$\nabla g(x) = \frac{1}{\delta} \int f(x + \delta z) z \mathrm{d}\gamma_n(z). \tag{7.258}$$
不等式保证了 (7.258) 式右侧的积分存在：
$$\int \|f(x + \delta z) z \| \mathrm{d}\gamma_n(z) \le \kappa \int (\|x\| + |f(0)| + \delta \|z\|) \|z\| \mathrm{d}\gamma_n(z) \le \kappa (\|x\| + |f(0)|) \sqrt{n} + \kappa \delta n. \tag{7.259}$$
此外，$\nabla g(x)$ 是 $x$ 的连续函数（事实上是 Lipschitz 连续的），因为
$$\begin{aligned} \|\nabla g(x) - \nabla g(y)\| &\le \frac{1}{\delta} \int |f(x + \delta z) - f(y + \delta z)| \|z\| \mathrm{d}\gamma_n(z) \\ &\le \frac{\kappa}{\delta} \|x - y\| \sqrt{n}. \end{aligned} \tag{7.260}$$
由于 $\nabla g(x)$ 是 $x$ 的连续函数，因此 $g$ 是可微的，这完成了证明。 $\square$

第二个引理证明了随机变量 $f(X_1, \dots, X_n)$，对于独立且正态分布的随机变量 $X_1, \dots, X_n$ 和一个可微的 $\kappa$-Lipschitz 函数 $f$，与其独立副本相比，不会有太大偏差。

**引理7.37.** 设 $n$ 是一个正整数，$f: \mathbb{R}^n \to \mathbb{R}$ 是一个满足 $\|\nabla f(x)\| \leq \kappa$ 的可微函数，且
$$X = (X_1, \dots, X_n) \text{ 和 } Y = (Y_1, \dots, Y_n) \tag{7.261}$$
是向量值随机变量，其中 $X_1, \dots, X_n, Y_1, \dots, Y_n$ 是独立同分布的标准正态随机变量。它满足
$$\mathbb{E} \left( \exp(\lambda f(X) - \lambda f(Y)) \right) \leq \exp \left( \frac{\lambda^2 \pi^2 \kappa^2}{8} \right) \tag{7.262}$$
对于每个实数 $\lambda \in \mathbb{R}$。

**证明.** 首先，对于每个向量的选择，定义一个函数 $g_{x,y} : \mathbb{R} \to \mathbb{R}$ 如下：
$$g_{x,y}(\theta) = f(\sin(\theta)x + \cos(\theta)y). \tag{7.263}$$
对于每个 $x,y \in \mathbb{R}^n$，应用链式法则进行微分，可以得到
$$g'_{x,y}(\theta) = \langle \nabla f(\sin(\theta)x+\cos(\theta)y), \cos(\theta)x-\sin(\theta)y \rangle. \tag{7.264}$$
根据微积分基本定理，可以得出
$$f(x) - f(y) = g_{x,y}(\pi/2) - g_{x,y}(0) = \int_0^{\pi/2} g'_{x,y}(\theta) d\theta = \int_0^{\pi/2} \langle \nabla f(\sin(\theta)x+\cos(\theta)y), \cos(\theta)x-\sin(\theta)y \rangle d\theta. \tag{7.265}$$
接下来，对于每个 $\theta \in [0, \pi/2]$，定义一个随机变量 $Z_\theta$ 如下：
$$Z_\theta = \langle \nabla f(\sin(\theta)X + \cos(\theta)Y), \cos(\theta)X - \sin(\theta)Y \rangle. \tag{7.266}$$
根据 (7.265)，可以得出
$$\mathbb{E}\left(\exp(\lambda f(X) - \lambda f(Y))\right) = \mathbb{E}\left(\exp\left(\lambda \int_0^{\frac{\pi}{2}} Z_\theta d\theta\right)\right). \tag{7.267}$$
根据 Jensen 不等式，可以得出
$$\mathbb{E}\left(\exp\left(\lambda \int_0^{\frac{\pi}{2}} Z_\theta d\theta\right)\right) \leq \frac{2}{\pi} \int_0^{\frac{\pi}{2}} \mathbb{E}\left(\exp\left(\frac{\pi\lambda}{2} Z_\theta\right)\right) d\theta. \tag{7.268}$$
最后，证明的一个关键步骤是观察到每个随机变量 $Z_\theta$ 都具有相同的分布，这是由于高斯测度在正交变换下的不变性所导致的。也就是说，下面的向量值随机变量等式成立：
$$\begin{pmatrix} \sin(\theta)X + \cos(\theta)Y \\ \cos(\theta)X - \sin(\theta)Y \end{pmatrix} = \begin{pmatrix} \sin(\theta)\mathbb{1} & \cos(\theta)\mathbb{1} \\ \cos(\theta)\mathbb{1} & -\sin(\theta)\mathbb{1} \end{pmatrix} \begin{pmatrix} X \\ Y \end{pmatrix}. \tag{7.269}$$
由于 $(X, Y) = (X_1, \dots, X_n, Y_1, \dots, Y_n)$ 的分布在正交变换下保持不变，因此 $Z_\theta$ 的分布不依赖于 $\theta$。因此，
$$\frac{2}{\pi} \int_0^{\frac{\pi}{2}} \mathbb{E}\left(\exp\left(\frac{\pi\lambda}{2} Z_\theta\right)\right) d\theta = \mathbb{E}\left(\exp\left(\frac{\pi\lambda}{2} Z_0\right)\right). \tag{7.270}$$
可以使用高斯积分方程 (1.271) 计算该数量，得到
$$\mathbb{E}\left(\exp\left(\frac{\pi\lambda}{2} Z_0\right)\right) = \mathbb{E}\left(\exp\left(\frac{\pi^2\lambda^2}{8} \|\nabla f(Y)\|^2\right)\right). \tag{7.271}$$
由于假设对于所有的 $x \in \mathbb{R}^n$，有 $\|\nabla f(x)\| \leq \kappa$，所以通过 (7.267)、(7.268)、(7.270) 和 (7.271) 得到所需的界限。 $\square$

**定理7.34的证明.** 设 $X$ 为一个向量值随机变量，定义为 $X = (X_1, \dots, X_n)$，并且让 $\lambda > 0$ 为一个正实数。根据马尔可夫不等式，有
$$\begin{aligned} \text{Pr} (f(X) - \mathbb{E}(f(X)) \geq \varepsilon) &= \text{Pr} \left( \exp(\lambda f(X) - \lambda \mathbb{E}(f(X))) \geq \exp(\lambda \varepsilon) \right) \\ &\leq \exp(-\lambda \varepsilon) \mathbb{E} \left( \exp(\lambda f(X) - \lambda \mathbb{E}(f(X))) \right). \end{aligned} \tag{7.272}$$

通过引入一个新的随机变量 $Y = (Y_1, \dots, Y_n)$，它独立且与 $X$ 同分布，根据詹森不等式，可以得到
$$E \left( \exp (\lambda f(X) - \lambda E(f(X))) \right) \leq E \left( \exp (\lambda f(X) - \lambda f(Y)) \right) \quad (7.273)$$

将前两个方程组合起来得到
$$\text{Pr} \left( f(X) - E(f(X)) \geq \epsilon \right) \leq \exp(-\lambda \epsilon) E \left( \exp (\lambda f(X) - \lambda f(Y)) \right) \quad (7.274)$$

首先假设 $f$ 是可微的，因此对于所有的 $x \in \mathbb{R}^n$，根据 $f$ 是 $\kappa$-Lipschitz 的假设，有 $\|\nabla f(x)\| \leq \kappa$。根据引理 7.37，可以得到
$$\exp(-\lambda \epsilon) E \left( \exp (\lambda f(X) - \lambda f(Y)) \right) \leq \exp \left( -\lambda \epsilon + \frac{\lambda^2 \pi^2 \kappa^2}{8} \right) \quad (7.275)$$

设定 $\lambda = 4\epsilon / (\pi^2 \kappa^2)$，并将 (7.274) 和 (7.275) 结合起来，得到
$$\text{Pr} \left( f(X) - E(f(X)) \geq \epsilon \right) \leq \exp \left( -\frac{2\epsilon^2}{\pi^2 \kappa^2} \right) \quad (7.276)$$

这是定理陈述中所声称的界限（对于 $\delta_1 = 2 / \pi^2$）。

最后，假设 $f$ 是 $\kappa$-Lipschitz 函数，但不一定可微。根据引理 7.36，对于每个选择的 $\zeta \in (0, \epsilon)$，存在一个可微的 $\kappa$-Lipschitz 函数 $g: \mathbb{R}^n \to \mathbb{R}$ 满足 $|f(x) - g(x)| \leq \zeta$ 对于每个 $x \in \mathbb{R}^n$，因此
$$\text{Pr} \left( f(X) - E(f(X)) \geq \epsilon \right) \leq \text{Pr} \left( g(X) - E(g(X)) \geq \epsilon - 2\zeta \right) \quad (7.277)$$

将上述分析应用于 $g$ 代替 $f$，因此得到
$$\text{Pr} \left( f(X) - E(f(X)) \geq \epsilon \right) \leq \exp \left( -\frac{2(\epsilon - 2\zeta)^2}{\pi^2 \kappa^2} \right) \quad (7.278)$$

由于这个不等式对于每个 $\zeta \in (0, \epsilon)$ 都成立，所以定理成立。 $\square$

下面的例子说明了定理 7.34 在欧几里得范数中的应用。本例中要介绍的分析与即将讨论的均匀球面测度相关。

## 例子 7.38
设 $n$ 为正整数，并定义 $f(x) = \|x\|$ 对于每个 $x \in \mathbb{R}^n$。根据三角不等式，可以立即得出 $f$ 是 1-Lipschitz 的：
$$|f(x) - f(y)| = |\|x\| - \|y\|| \leq \|x - y\| \quad (7.279)$$

对于 $X_1, \dots, X_n$ 为独立同分布的标准正态随机变量，其欧几里得范数 $f(X_1, \dots, X_n)$ 的均值具有以下闭式表达式（参见第 1.2.3 节）：
$$ E(f(X_1, \dots, X_n)) = \frac{\sqrt{2}\Gamma(\frac{n+1}{2})}{\Gamma(\frac{n}{2})} \quad (7.280) $$

从这个表达式中，分析可以得出
$$ E(f(X_1, \dots, X_n)) = v_n \sqrt{n} \quad (7.281) $$

其中 $v_1, v_2, v_3, \dots$ 是一个严格递增的序列，起始于
$$ v_1 = \sqrt{\frac{2}{\pi}}, \quad v_2 = \frac{\sqrt{\pi}}{2}, \quad v_3 = \sqrt{\frac{8}{3\pi}}, \dots \quad (7.282) $$
并在极限情况下收敛于 1。

对于任意正实数 $\varepsilon > 0$，根据定理 7.34，可以得出以下两个界限：
$$ \begin{aligned} \operatorname{Pr}(\|(X_1, \dots, X_n)\| \le (v_n - \varepsilon)\sqrt{n}) \le \exp(-\delta_1 \varepsilon^2 n) \\ \operatorname{Pr}(\|(X_1, \dots, X_n)\| \ge (v_n + \varepsilon)\sqrt{n}) \le \exp(-\delta_1 \varepsilon^2 n) \end{aligned} \quad (7.283) $$

因此，有
$$ \text{Pr} ( |\|(X_1, \dots, X_n)\| - v_n \sqrt{n}| \ge \varepsilon \sqrt{n} ) \le 2 \exp(-\delta_1 \varepsilon^2 n) \quad (7.284) $$

这个界限说明了向量 $x \in \mathbb{R}^n$ 的欧几里得范数紧密地集中在其均值 $v_n \sqrt{n}$ 周围。

## 均匀球面测度的集中界限

考虑到均匀球面测度是从标准高斯测度导出的，如第 7.2.1 节所述，可以合理地期望定理 7.34 可能导致类似的事实适用于均匀球面测度。事实上，正如下面要介绍的定理所证明的那样。

第一个定理涉及到一个利普希茨随机变量相对于均匀球面测度的偏差与其均值之间的关系。

### 定理 7.39（莱维引理，均值形式）
存在一个正实数 $\delta_2 > 0$，满足以下条件。对于每个欧几里得空间 $\mathcal{X}$，每个 $\kappa$-利普希茨随机变量 $X : \mathcal{S}(\mathcal{X}) \to \mathbb{R}$，相对于均匀球面测度 $\mu$ 在 $\mathcal{S}(\mathcal{X})$ 上分布，以及每个正实数 $\varepsilon > 0$，有以下结论
$$ \begin{aligned} \text{Pr} \left( X - \text{E}(X) \ge \varepsilon \right) &\le 2 \exp \left( -\frac{\delta_2 \varepsilon^2 n}{\kappa^2} \right) \\ \text{Pr} \left( X - \text{E}(X) \le -\varepsilon \right) &\le 2 \exp \left( -\frac{\delta_2 \varepsilon^2 n}{\kappa^2} \right) \end{aligned} \quad (7.285) $$
和
$$ \text{Pr} \left( |X - \text{E}(X)| \ge \varepsilon \right) \le 3 \exp \left( -\frac{\delta_2 \varepsilon^2 n}{\kappa^2} \right) \quad (7.286) $$
对于 $n = \text{dim}(\mathcal{X})$。

**注 7.40.** 可以取 $\delta_2 = 1 / (25\pi)$。

引理 7.39 的证明将使用以下引理，该引理提供了一个简单的机制，用于将在 $\mathcal{S}(\mathbb{C}^n)$ 的单位球面上定义的 Lipschitz 函数扩展到在 $\mathbb{R}^{2n}$ 上定义的 Lipschitz 函数。

### 引理 7.41
设 $n$ 是一个正整数，$f : \mathcal{S}(\mathbb{C}^n) \to \mathbb{R}$ 是一个既不严格为正也不严格为负的 $\kappa$-Lipschitz 函数。定义一个函数 $g : \mathbb{R}^{2n} \to \mathbb{R}$ 为
$$ g(x, y) = \begin{cases} \|x + iy\| f \left( \frac{x+iy}{\|x+iy\|} \right) & \text{if } x + iy \neq 0 \\ 0 & \text{if } x + iy = 0 \end{cases} \quad (7.287) $$
对于所有的 $x, y \in \mathbb{R}^n$。则 $g$ 是一个 $(3\kappa)$-Lipschitz 函数。

**证明.** 假设 $f$ 既不严格为正也不严格为负。对于每个单位向量 $u \in \mathbb{C}^n$，必然存在一个单位向量 $v \in \mathbb{C}^n$ 使得 $f(u)f(v) \le 0$，进而意味着
$$ |f(u)| \le |f(u) - f(v)| \le \kappa \|u - v\| \le 2\kappa \quad (7.288) $$
根据 $f$ 是 $\kappa$-Lipschitz 的假设。现在假设 $x_0, y_0, x_1, y_1 \in \mathbb{R}^n$ 是向量。如果 $x_0 + iy_0 = 0$ 且 $x_1 + iy_1 = 0$，则立即可得
$$ |g(x_0, y_0) - g(x_1, y_1)| = 0 \quad (7.289) $$

如果 $x_0 + iy_0 = 0$ 且 $x_1 + iy_1 \neq 0$，则 (7.288) 意味着
$$ |g(x_0, y_0) - g(x_1, y_1)| = \|x_1 + iy_1\| \left| f\left(\frac{x_1 + iy_1}{\|x_1 + iy_1\|}\right) \right| \le 2\kappa \|x_1 + iy_1\| \quad (7.290) $$
对于 $x_0 + iy_0 \neq 0$ 且 $x_1 + iy_1 = 0$ 的情况，类似的界限成立。

最后，假设 $x_0 + iy_0$ 和 $x_1 + iy_1$ 都不为零。写成
$$ z_0 = x_0 + iy_0 \quad \text{和} \quad z_1 = x_1 + iy_1 \quad (7.291) $$
并设定
$$ \alpha_0 = \frac{1}{\|z_0\|} \quad \text{和} \quad \alpha_1 = \frac{1}{\|z_1\|} \quad (7.292) $$
这意味着 $\alpha_0 z_0$ 和 $\alpha_1 z_1$ 是单位向量。假设 $\alpha_0 \le \alpha_1$ 没有损失一般性；当 $\alpha_1 \le \alpha_0$ 时，可以对称地处理。根据三角不等式，有
$$ \begin{aligned} |g(x_0, y_0) - g(x_1, y_1)| &= |\|z_0\| f(\alpha_0 z_0) - \|z_1\| f(\alpha_1 z_1)| \\ &\le |f(\alpha_0 z_0)| \|z_0 - z_1\| + \|z_1\| |f(\alpha_0 z_0) - f(\alpha_1 z_1)| \end{aligned} \quad (7.293) $$

使用 (7.288)，可以得到 (7.293) 最终表达式中的第一项有以下简单的界限：
$$ |f(\alpha_0 z_0)| \|z_0 - z_1\| \le 2\kappa \|z_0 - z_1\| = 2\kappa \|(x_0, y_0) - (x_1, y_1)\| \quad (7.294) $$

为了界定第二项，首先可以注意到
$$ \|z_1\| |f(\alpha_0 z_0) - f(\alpha_1 z_1)| \le \kappa \|z_1\| \|\alpha_0 z_0 - \alpha_1 z_1\| \quad (7.295) $$
再次根据 $f$ 是 $\kappa$-Lipschitz 的假设。考虑到 $0 < \alpha_0 \le \alpha_1$，以及 $\alpha_0 z_0$ 和 $\alpha_1 z_1$ 是单位向量，可以得到
$$ \|\alpha_0 z_0 - \alpha_1 z_1\| \le \|\alpha_1 z_0 - \alpha_1 z_1\| = \frac{\|z_0 - z_1\|}{\|z_1\|} \quad (7.296) $$
因此
$$ \kappa \|z_1\| \|\alpha_0 z_0 - \alpha_1 z_1\| \le \kappa \|z_0 - z_1\| = \kappa \|(x_0, y_0) - (x_1, y_1)\| \quad (7.297) $$
由此可得
$$ |g(x_0, y_0) - g(x_1, y_1)| \le 3\kappa \|(x_0, y_0) - (x_1, y_1)\| \quad (7.298) $$
因此已经证明 $g$ 是 $(3\kappa)$-Lipschitz。 $\square$

**定理 7.39 的证明.** 随机变量 $X - \text{E}(X)$ 的均值为 0，因此既不严格为正也不严格为负。由于 $X$ 是 $\kappa$-Lipschitz，$X - \text{E}(X)$ 也是，因此可得
$$ |X - \text{E}(X)| \le 2\kappa \quad (7.299) $$
如在引理 7.41 证明的第一段所述。因此，当 $\varepsilon > 2\kappa$ 时，不等式 (7.285) 和 (7.286) 显然成立。因此，在证明的剩余部分将假设 $\varepsilon \le 2\kappa$。还将假设 $\mathcal{X} = \mathbb{C}^n$，其中 $n$ 是任意正整数，这将简化证明中使用的符号，并且不会造成任何普遍性的损失。

定义一个函数 $g : \mathbb{R}^{2n} \to \mathbb{R}$ 为
$$ g(y, z) = \begin{cases} \|y + iz\| \left( X \left( \frac{y + iz}{\|y + iz\|} \right) - \text{E}(X) \right) & \text{如果 } y + iz \neq 0 \\ 0 & \text{如果 } y + iz = 0 \end{cases} \quad (7.300) $$
对于所有的 $y, z \in \mathbb{R}^n$，根据引理 7.41，这是一个 $(3\kappa)$-Lipschitz 函数。令 $Y = (Y_1, \dots, Y_n)$ 和 $Z = (Z_1, \dots, Z_n)$ 为向量值随机变量，其中 $Y_1, \dots, Y_n$ 和 $Z_1, \dots, Z_n$ 是独立同分布的标准正态随机变量，并定义一个随机变量
$$ W = g(Y, Z) \quad (7.301) $$

由于 $X - \text{E}(X)$ 的均值为 0，显然有 $\text{E}(W) = 0$。最后，通过考虑均匀球面测度的定义，可以得到
$$ \text{Pr}(X - \text{E}(X) \ge \varepsilon) = \text{Pr} \left( W \ge \varepsilon \|Y + iZ\| \right) \quad (7.302) $$

通过使用并集界，可以对概率 (7.302) 进行上界估计：
$$ \text{Pr} \left( X - \text{E}(X) \ge \varepsilon \right) \le \text{Pr} \left( W \ge \varepsilon \lambda \sqrt{2n} \right) + \text{Pr} \left( \|Y + iZ\| \le \lambda \sqrt{2n} \right) \quad (7.303) $$
对于每个 $\lambda > 0$ 的选择。根据定理 7.34，它成立
$$ \text{Pr} \left( W \ge \varepsilon \lambda \sqrt{2n} \right) \le \exp \left( - \frac{2 \delta_1 \varepsilon^2 \lambda^2 n}{9 \kappa^2} \right) \quad (7.304) $$
并且，根据例子 7.38 的结果，它成立
$$ \text{Pr}(\|Y+i Z\| \leq \lambda \sqrt{2 n}) \leq \exp \left(-2 \delta_{1}\left(v_{2 n}-\lambda\right)^{2} n\right) \quad (7.305) $$

设置
$$ \lambda=\frac{3 \kappa v_{2 n}}{3 \kappa+\varepsilon} \quad (7.306) $$
得到
$$ \text{Pr}(X \geq \text{E}(X)+\varepsilon) \leq 2 \exp \left(-\frac{2 \delta_{1} \varepsilon^{2} v_{2 n}^{2} n}{(3 \kappa+\varepsilon)^{2}}\right) \leq 2 \exp \left(-\frac{\delta_{1} \pi \varepsilon^{2} n}{50 \kappa^{2}}\right) \quad (7.307) $$
其中第二个不等式利用了假设 $\varepsilon \leq 2 \kappa$，以及观察到 $v_{2 n} \geq v_{2}=\sqrt{\pi} / 2$。由于在定理 7.34 中可以取 $\delta_{1}=2 / \pi^{2}$，因此对于 $\delta_{2}=1 /(25 \pi)$，第一个不等式得到证明。

第二个和第三个不等式本质上是以相同的方式证明的。特别地，有
$$ \text{Pr}(X-\text{E}(X) \leq-\varepsilon) \le \text{Pr}(W \leq-\varepsilon \lambda \sqrt{2 n})+\text{Pr}(\|Y+i Z\| \leq \lambda \sqrt{2 n}) \quad (7.308) $$
和
$$ \begin{aligned} \operatorname{Pr}(|X-\text{E}(X)| \geq \varepsilon) \le &\operatorname{Pr}(W \geq \varepsilon \lambda \sqrt{2 n})+\operatorname{Pr}(W \leq-\varepsilon \lambda \sqrt{2 n}) \\ &+\operatorname{Pr}(\|Y+i Z\| \leq \lambda \sqrt{2 n}) \end{aligned} \quad (7.309) $$
再次设置 $\lambda=3 \kappa v_{2 n} /(3 \kappa+\varepsilon)$ 即可得到所需的界限。 $\square$

关于均匀球面测度的测度集中的第二个定理，如下所述并证明，与定理 7.39 在精神上类似，但是它关注的是一个 Lipschitz 随机变量与其中值——或者更一般地，与其任何一个中心值——的偏差，而不是其均值。下一个定义明确了随机变量的中值和中心值的概念，之后陈述并证明了定理。

## 定义 7.42
设 $X$ 是一个随机变量，$\beta$ 是一个实数。如果满足以下条件，则称 $\beta$ 是 $X$ 的**中值**（median）：
$$\operatorname{Pr}(X \geq \beta) \geq \frac{1}{2} \text{ 和 } \operatorname{Pr} (X \leq \beta) \geq \frac{1}{2}, \quad (7.310)$$

称 $\beta$ 是 $X$ 的**中心值**（levy mean/center value），当且仅当
$$\operatorname{Pr}(X \geq \beta) \geq \frac{1}{4} \text{ 和 } \operatorname{Pr} (X \leq \beta) \geq \frac{1}{4}. \quad (7.311)$$

## 定理 7.43 (莱维引理，中心值形式)
存在一个正实数 $\delta_3 > 0$，满足以下条件。对于每个复欧几里得空间 $\mathcal{X}$，每个 $\kappa$-Lipschitz 随机变量 $X: \mathcal{S}(\mathcal{X}) \rightarrow \mathbb{R}$，相对于均匀球面测度 $\mu$ 在 $\mathcal{S}(\mathcal{X})$ 上分布，每个 $X$ 的中心值 $\beta$，以及每个正实数 $\varepsilon > 0$，有
$$\text{Pr}\left(|X-\beta| \geq \varepsilon\right) \leq 8 \exp \left(-\frac{\delta_{3} \varepsilon^{2} n}{\kappa^{2}}\right), \quad (7.312)$$
其中 $n = \dim(\mathcal{X})$。

### 注 7.44
可以取 $\delta_{3}=1 /(100 \pi)$。

### 证明
设
$$\zeta=\sqrt{\frac{\ln (8) \kappa^{2}}{\delta_{2} n}}, \quad (7.313)$$
对于 $\delta_{2}$ 为满足定理 7.39 的任意正实数。根据那个定理，可以得出以下两个不等式成立：
$$\operatorname{Pr}(X-\mathrm{E}(X)>\zeta)<2 \exp \left(-\frac{\delta_{2} \zeta^{2} n}{\kappa^{2}}\right)=\frac{1}{4}, \quad (7.314)$$
$$\operatorname{Pr}(X-\mathrm{E}(X)<-\zeta)<2 \exp \left(-\frac{\delta_{2} \zeta^{2} n}{\kappa^{2}}\right)=\frac{1}{4}. \quad (7.315)$$
由这些不等式可以得出 $|\mathrm{E}(X)-\beta| \leq \zeta$。

现在，在 $\varepsilon \geq 2 \zeta$ 的情况下，根据定理 7.39 可以推导出
$$\begin{aligned} \operatorname{Pr}(|X-\beta| \geq \varepsilon) & \leq \operatorname{Pr}(|X-\mathrm{E}(X)| \geq \varepsilon-\zeta) \\ & \leq \operatorname{Pr}\left(|X-\mathrm{E}(X)| \geq \frac{\varepsilon}{2}\right) \leq 3 \exp \left(-\frac{\delta_{2} \varepsilon^{2} n}{4 \kappa^{2}}\right). \end{aligned} \quad (7.316)$$

另一方面，如果 $\varepsilon < 2\zeta$，则有
$$\exp\left(-\frac{\delta_2\varepsilon^2n}{4\kappa^2}\right) > \exp\left(-\frac{\delta_2\zeta^2n}{\kappa^2}\right) = \frac{1}{8}, \quad (7.317)$$
由于概率始终小于等于 1，所以它显然成立：
$$\text{Pr}\left(|X - \beta| \ge \varepsilon\right) \le 8\exp\left(-\frac{\delta_2\varepsilon^2n}{4\kappa^2}\right). \quad (7.318)$$

因此，只要取 $\delta_3 \le \delta_2/4$，所需的界限 (7.312) 在两种情况下都成立。由于定理 7.39 对于 $\delta_2 = 1/(25\pi)$ 成立，所以界限 (7.312) 对于 $\delta_3 = 1/(100\pi)$ 也成立。 $\square$

## 多弗雷茨基定理
多弗雷茨基定理（Dvoretzky's Theorem）在本节之后的部分起着关键作用，它确立了对于给定复欧几里得空间 $\mathcal{X}$ 的均匀球面测度，与之相关的利普希茨随机变量必须在单位球面 $S(\mathcal{V})$ 上的每个位置都保持接近其中心值，其中选择了一个维度相对较大的子空间 $\mathcal{V} \subseteq \mathcal{X}$。事实上，多弗雷茨基定理有多个变体和推广；本书要考虑的变体是特定于本章前面定义的具有单位不变测度的相位不变函数，并适用于相位不变函数的情况。

### 定义 7.45
设 $\mathcal{X}$ 为一个复欧几里得空间，$f : S(\mathcal{X}) \to \mathbb{R}$ 为一个函数。如果函数 $f$ 满足 $f(x) = f(e^{i\theta}x)$ 对于所有的 $x \in S(\mathcal{X})$ 和 $\theta \in \mathbb{R}$，则称 $f$ 为一个**相位不变函数**。

### 定理 7.46 (Dvoretzky 定理)
对于每个实数 $\zeta \in (0, 1)$，存在一个实数 $\delta = \delta(\zeta) \in (0, 1)$ 满足以下条件。设 $\mathcal{X}$ 为一个复欧几里得空间，$X : S(\mathcal{X}) \to \mathbb{R}$ 是一个 $\kappa$-Lipschitz、相位不变的随机变量，其分布与 $S(\mathcal{X})$ 上的均匀球面测度相关，$\beta$ 是 $X$ 的中心值，$\varepsilon > 0$ 是一个正实数，$\mathcal{V} \subseteq \mathcal{X}$ 是一个子空间，满足：
$$1 \le \dim(\mathcal{V}) \le \frac{\delta\varepsilon^2}{\kappa^2} \dim(\mathcal{X}). \quad (7.320)$$

对于每个单位向量 $v \in S(\mathcal{V})$，定义一个随机变量 $Y_v : \mathrm{U}(\mathcal{X}) \to \mathbb{R}$，按照 $\mathrm{U}(\mathcal{X})$ 上的哈尔测度分布，有 $Y_v(U) = X(Uv)$。对于每个 $U \in \mathrm{U}(\mathcal{X})$，有：
$$\Pr \left( \text{对于每个 } v \in S(\mathcal{V}), \text{ 有 } |Y_v - \beta| \le \varepsilon \right) \ge 1 - \zeta. \quad (7.323)$$

定理 7.46 的证明将使用以下两个引理。

### 引理 7.47
设 $\mathcal{X}$ 是一个维度为 $n \ge 2$ 的复欧几里得空间，且 $f : S(\mathcal{X}) \to \mathbb{R}$ 是一个 $\kappa$-Lipschitz、相位不变的函数。对于任意的 $u \in S(\mathcal{X})$，定义一个随机变量 $X_u : \mathrm{U}(\mathcal{X}) \to \mathbb{R}$，其分布满足哈尔测度 $\eta$ 在 $\mathrm{U}(\mathcal{X})$ 上，即 $X_u(U) = f(Uu)$。对于任意线性独立的单位向量 $u, v \in \mathcal{X}$ 和任意正实数 $\varepsilon > 0$，有
$$\text{Pr} \left( |X_u - X_v| \ge \varepsilon \right) \le 3 \exp \left( - \frac{\delta_2 \varepsilon^2 (n-1)}{\kappa^2 \|u - v\|^2} \right), \quad (7.325)$$
对于满足定理 7.39 要求的任意正实数 $\delta_2$。

### 证明
首先，引入一个特殊情况，即 $\langle u, v \rangle$ 是一个非负实数。定义
$$\lambda = \frac{1 + \langle u, v \rangle}{2}, \quad (7.326)$$
在 $\langle u, v \rangle$ 是非负且 $u$ 和 $v$ 线性无关的假设下，满足 $1/2 \le \lambda < 1$。设定
$$x = \frac{u+v}{2\sqrt{\lambda}} \text{ 和 } y = \frac{u-v}{2\sqrt{1-\lambda}}, \quad (7.327)$$
这样，$x$ 和 $y$ 是正交归一的单位向量，满足
$$\begin{aligned} u &= \sqrt{\lambda}x + \sqrt{1-\lambda}y, \\ v &= \sqrt{\lambda}x - \sqrt{1-\lambda}y. \end{aligned} \quad (7.328)$$

接下来，让 $\mathcal{Y}$ 是任意维度为 $n-1$ 的复欧几里得空间，让 $V \in \text{U}(\mathcal{Y}, \mathcal{X})$ 是任意满足 $\text{im}(V) \perp x$ 的等距映射。对于每个 $U \in \text{U}(\mathcal{X})$，定义一个随机变量 $Y_U : S(\mathcal{Y}) \to \mathbb{R}$，其分布遵循均匀球面测度 $\mu$ 在 $S(\mathcal{Y})$ 上，如下所示：
$$Y_U(w) = f\left(U\left(\sqrt{\lambda}x + \sqrt{1-\lambda}Vw\right)\right) - f\left(U\left(\sqrt{\lambda}x - \sqrt{1-\lambda}Vw\right)\right) \quad (7.329)$$
对于每个 $w \in S(\mathcal{Y})$。使用三角不等式，以及
$$\|u - v\| = 2\sqrt{1-\lambda}, \quad (7.330)$$
可以验证每个 $Y_U$ 是 $(\kappa\|u - v\|)$-Lipschitz 并且满足 $\mathrm{E}(Y_U) = 0$。

根据 Lévy 引理（定理 7.39），因此成立：
$$\text{Pr} \left( |Y_U| \ge \varepsilon \right) \le 3 \exp \left( - \frac{\delta_2 \varepsilon^2 (n - 1)}{\kappa^2 \|u - v\|^2} \right), \quad (7.331)$$
对于每个 $U \in \text{U}(\mathcal{X})$。

最后，定义一个随机变量 $Z : \text{U}(\mathcal{X}) \times S(\mathcal{Y}) \to \mathbb{R}$，根据乘积测度 $\eta \times \mu$ 分布，如下 $Z(U, w) = Y_U(w)$。由于均匀球面测度和哈尔测度都具有酉不变性，因此 $Z$ 和 $X_u - X_v$ 具有相同的分布。因此成立：
$$\begin{aligned} \text{Pr} (|X_u - X_v| \ge \varepsilon) &= \text{Pr} (|Z| \ge \varepsilon) \\ &= \int \text{Pr} (|Y_U| \ge \varepsilon) d\eta(U) \le 3 \exp \left( - \frac{\delta_2 \varepsilon^2 (n - 1)}{\kappa^2 \|u - v\|^2} \right), \end{aligned} \quad (7.333)$$
这证明了引理在 $\langle u, v \rangle$ 是非负实数的情况下成立。

在 $\langle u, v \rangle$ 不是非负实数的情况下，可以选择 $\alpha \in \mathbb{C}$ 使得 $|\alpha| = 1$，使得 $\langle u, \alpha v \rangle$ 是非负实数。根据 $f$ 是相位不变的假设，有 $X_v = X_{\alpha v}$，因此：
$$\begin{aligned} \text{Pr} \left( |X_u - X_v| \ge \varepsilon \right) &= \text{Pr} \left( |X_u - X_{\alpha v}| \ge \varepsilon \right) \\ &\le 3 \exp \left( - \frac{\delta_2 \varepsilon^2 (n - 1)}{\kappa^2 \|u - \alpha v\|^2} \right). \end{aligned} \quad (7.334)$$
由于必然成立 $\|u-\alpha v\| \leq\|u-v\|$，因此：
$$\text{Pr}\left(\left|X_{u}-X_{v}\right| \geq \varepsilon\right) \leq 3 \exp \left(-\frac{\delta_{2} \varepsilon^{2}(n-1)}{\kappa^{2}\|u-v\|^{2}}\right) \quad (7.335)$$
对于每个 $\varepsilon>0$，这完成了证明。 $\square$

### 引理 7.48
令 $N \geq 2$ 为正整数，$K$ 和 $\theta$ 为正实数，并且令 $Y_{1}, \ldots, Y_{N}$ 为非负随机变量，满足
$$\operatorname{Pr}\left(Y_{k} \geq \lambda\right) \leq K \exp \left(-\theta \lambda^{2}\right) \quad (7.336)$$
对于每个 $k \in\{1, \ldots, N\}$ 和每个 $\lambda \geq 0$，成立
$$\mathrm{E}\left(\max \left\{Y_{1}, \ldots, Y_{N}\right\}\right) \leq \sqrt{\frac{\ln (N)}{\theta}}+\frac{K}{\sqrt{2 \theta}}. \quad (7.337)$$

### 证明
由于随机变量 $Y_{1}, \ldots, Y_{N}$ 只取非负值，可以写成
$$\mathrm{E}\left(\max \left\{Y_{1}, \ldots, Y_{N}\right\}\right)=\int_{0}^{\infty} \text{Pr}\left(\max \left\{Y_{1}, \ldots, Y_{N}\right\} \geq \lambda\right) \mathrm{d} \lambda \quad (7.338)$$
将积分分为两部分，并利用任何事件的概率最大为 1 的事实，得到
$$\mathrm{E}\left(\max \left\{Y_{1}, \ldots, Y_{N}\right\}\right) \leq \sqrt{\frac{\ln (N)}{\theta}}+\int_{\sqrt{\frac{\ln (N)}{\theta}}}^{\infty} \text{Pr}\left(\max \left\{Y_{1}, \ldots, Y_{N}\right\} \geq \lambda\right) \mathrm{d} \lambda. \quad (7.339)$$
根据联合概率界限以及对 $Y_{1}, \ldots, Y_{N}$ 的假设 (7.336)，有
$$\int_{\sqrt{\frac{\ln (N)}{\theta}}}^{\infty} \text{Pr}\left(\max \left\{Y_{1}, \ldots, Y_{N}\right\} \geq \lambda\right) \mathrm{d} \lambda \leq K N \int_{\sqrt{\frac{\ln (N)}{\theta}}}^{\infty} \exp \left(-\theta \lambda^{2}\right) \mathrm{d} \lambda \quad (7.340)$$
由于对于满足 $\lambda \ge \sqrt{\frac{\ln(N)}{\theta}}$ 的 $\lambda$，有 $\lambda\sqrt{2\theta} \ge 1$（在 $N$ 足够大时），我们可以得到：
$$\int_{\sqrt{\frac{\ln(N)}{\theta}}}^{\infty} \exp(-\theta \lambda^2) \mathrm{d}\lambda \le \int_{\sqrt{\frac{\ln(N)}{\theta}}}^{\infty} \lambda \sqrt{2\theta} \exp(-\theta \lambda^2) \mathrm{d}\lambda = \frac{1}{N\sqrt{2\theta}}. \quad (7.342)$$
所需的不等式现在可以从 (7.339), (7.340) 和 (7.342) 推导出来。 $\square$

### 定理 7.46 的证明
将证明对于任何满足以下条件的 $\delta > 0$：
$$\delta < \zeta^2 \left( \frac{8}{\sqrt{\delta_3}} + \frac{90}{\sqrt{\delta_2}} \right)^{-2}, \quad (7.343)$$
其中 $\delta_2$ 和 $\delta_3$ 分别为满足定理 7.39 和定理 7.43 的正实数。当 $n=1$ 时，定理是平凡的，因为 $X$ 的相位不变性意味着在这种情况下 $X$ 是常数，因此假设 $n \ge 2$ 在证明的剩余部分成立。

假设已经给定了 $X: S(\mathcal{X}) \to \mathbb{R}$，$\beta, \varepsilon$ 和 $\mathcal{V}$。根据马尔可夫不等式，有
$$\text{Pr} \left( \sup \{ |Y_v - \beta| : v \in S(\mathcal{V}) \} \le \varepsilon \right) \ge 1 - \frac{\mathrm{E} \left( \sup \{ |Y_v - \beta| : v \in S(\mathcal{V}) \} \right)}{\varepsilon}, \quad (7.344)$$
因此，定理将从证明以下不等式中得出：
$$\mathrm{E} \left( \sup \{ |Y_v - \beta| : v \in S(\mathcal{V}) \} \right) \le \zeta \varepsilon. \quad (7.345)$$

令 $m = \dim(\mathcal{V})$。对于每个非负整数 $k \in \mathbb{N}$，令 $\mathcal{N}_k$ 为 $S(\mathcal{V})$ 的最小 $(2^{-k+1})$-网。很明显 $|\mathcal{N}_0| = 1$，对于每个 $k \in \mathbb{N}$，由定理 1.8 可知：
$$|\mathcal{N}_k| \le \left( 1 + 2^k \right)^{2m} \le 4^{(k+1)m} \quad (7.346)$$
对于每个 $v \in S(\mathcal{V})$ 和 $k \in \mathbb{N}$，固定 $z_k(v) \in \mathcal{N}_k$ 为距离 $v$ 最小的任意元素，这意味着：
$$\|v - z_k(v)\| \le 2^{-k+1}. \quad (7.347)$$

可以观察到 $z_0 = z_0(v)$ 与 $v$ 无关，因为集合 $\mathcal{N}_0$ 中只有一个元素，并且

$$\lim_{k \to \infty} z_k(v) = v \eqno(7.348)$$

对于每个 $v \in \mathcal{S}(\mathcal{V})$。接下来，观察到

$$X(Uv) = X(Uz_0) + \sum_{k=0}^{\infty} \left( X(Uz_{k+1}(v)) - X(Uz_k(v)) \right), \eqno(7.349)$$

对于每个 $v \in \mathcal{S}(\mathcal{V})$ 和 $U \in \mathbf{U}(\mathbb{X})$；这个事实可以通过伸缩求和并利用 (7.348) 以及 $X$ 的连续性来验证。由此可得

$$Y_v = Y_{z_0} + \sum_{k=0}^{\infty} \left( Y_{z_{k+1}(v)} - Y_{z_k(v)} \right) \eqno(7.350)$$

对于每个 $v \in \mathcal{S}(\mathcal{V})$。根据三角不等式，因此有

$$\begin{aligned} \sup \left\{ |Y_v - \beta| : v \in \mathcal{S}(\mathcal{V}) \right\} \leq |Y_{z_0} - \beta| + \sup \left\{ \sum_{k=0}^{\infty} |Y_{z_{k+1}(v)} - Y_{z_k(v)}| : v \in \mathcal{S}(\mathcal{V}) \right\}. \end{aligned} \eqno(7.351)$$

这个不等式右边的两项的期望值将分别被限制。

第一项的期望值 $|Y_{z_0} - \beta|$ 将首先被考虑。根据定理 7.23, 随机变量 $Y_{z_0}$ 与 $X$ 相同分布。根据定理 7.43, 可以得出

$$\operatorname{Pr} \left( |Y_{z_0} - \beta| \geq \lambda \right) = \operatorname{Pr} \left( |X - \beta| \geq \lambda \right) \leq 8 \exp \left( -\frac{\delta_3 \lambda^2 n}{\kappa^2} \right) \eqno(7.352)$$

对于每个 $\lambda \geq 0$，这意味着

$$\begin{aligned} \operatorname{E} \left( |Y_{z_0} - \beta| \right) &= \int_0^{\infty} \operatorname{Pr} \left( |Y_{z_0} - \beta| \geq \lambda \right) d\lambda \\ &\leq 8 \int_0^{\infty} \exp \left( -\frac{\delta_3 \lambda^2 n}{\kappa^2} \right) d\lambda = 4 \sqrt{\frac{\pi \kappa^2}{\delta_3 n}} < \frac{8 \kappa}{\sqrt{\delta_3 n}}. \end{aligned} \eqno(7.353)$$

需要限制 (7.351) 右侧第二项的期望值。它成立

$$\|z_{k+1}(v) - z_k(v)\| \leq \|z_{k+1}(v) - v\| + \|v - z_k(v)\| < 2^{-k+2} \eqno(7.354)$$

对于所有 $v \in \mathcal{S}(\mathcal{V})$ 和所有 $k \in \mathbb{N}$，因此

$$\begin{aligned} \sup \left\{\sum_{k=0}^{\infty}\left|Y_{z_{k+1}(v)}-Y_{z_{k}(v)}\right| : v \in \mathcal{S}(\mathcal{V})\right\} \leq \sum_{k=0}^{\infty} \max \left\{\left|Y_{x}-Y_{y}\right|:(x, y) \in \mathcal{M}_{k}\right\} \end{aligned} \eqno(7.355)$$

其中

$$\mathcal{M}_{k}=\left\{(x, y) \in N_{k+1} \times N_{k}, \|x-y\|<2^{-k+2}\right\} . \eqno(7.356)$$

根据引理 7.47，它成立

$$\operatorname{Pr}\left(\left|Y_{x}-Y_{y}\right| \geq \varepsilon\right) \leq 3 \exp \left(-\frac{\delta_{2} \varepsilon^{2}(n-1)}{\kappa^{2}\|x-y\|^{2}}\right) \eqno(7.357)$$

对于每一对线性无关的向量 $x, y \in \mathcal{S}(\mathcal{V})$，对于任意正实数 $\delta_2$ 满足定理 7.39 的条件。

由于 $X$ 是相位不变的，如果 $x, y \in \mathcal{S}(\mathcal{V})$ 是线性相关的，则 $Y_x = Y_y$。对于每个 $k \in \mathbb{N}$ 的选择，根据引理 7.48，因此有

$$\mathbb{E}\left(\max \left\{\left|Y_{x}-Y_{y}\right|:(x, y) \in \mathcal{M}_{k}\right\}\right) \leq \sqrt{\frac{\ln (N)}{\theta}}+\frac{3}{\sqrt{2 \theta}} \eqno(7.358)$$

对于

$$\theta=\frac{4^{k} \delta_{2}(n-1)}{16 \kappa^{2}} \text{ 且 } N=|\mathcal{M}_{k}|<16^{(k+2) m_0} 。 \eqno(7.359)$$

证明的其余部分是例行计算，证明所需的界限得以实现。使用界限

$$\sqrt{\ln (N)} \leq \sqrt{\log (N)} < 2 \sqrt{(k+2) m_0}, \eqno(7.360)$$

对所有 $k \in \mathbb{N}$ 求和，并利用求和公式

$$\sum_{k=0}^{\infty} 2^{-k} \sqrt{k+2}<\frac{7}{2} \text { 和 } \quad \sum_{k=0}^{\infty} 2^{-k}=2, \eqno(7.361)$$

由此可得

$$\sum_{k=0}^{\infty} \mathbb{E}\left(\max \left\{\left|Y_{x}-Y_{y}\right|:(x, y) \in \mathcal{M}_{k}\right\}\right)<\frac{90 \kappa}{\sqrt{\delta_{2}}} \sqrt{\frac{m}{n_0}} \eqno(7.362)$$

根据 (7.351), (7.353), 和 (7.362), 可得

$$ E\left(\sup \left\{\left|Y_v-\beta\right| : v \in \mathcal{S}(\mathcal{V})\right\}\right)<\left(\frac{8}{\sqrt{\delta_3}}+\frac{90}{\sqrt{\delta_2}}\right) \kappa \sqrt{\frac{m}{n_0}} \quad (7.363) $$

在假设下

$$ m \leq \frac{\delta \varepsilon^2 n}{\kappa^2}, \quad (7.364) $$

对于满足 (7.343) 的 $\delta$, 因此成立

$$ E\left(\sup \left\{\left|Y_v-\beta\right| : v \in \mathcal{S}(\mathcal{V})\right\}\right)<\zeta \varepsilon, \quad (7.365) $$

这证明完成了。 $\square$

### 7.3.2 测度集中的应用

现在将展示两个在前一小节中讨论的测量集中结果的应用。第一个应用是证明一对寄存器的大多数纯态是高度纠缠的，第二个应用是证明通道的最小输出熵在一般情况下是非可加的。这两个应用是相关的，第二个应用依赖于第一个应用。

### 大多数纯态是高度纠缠的

假设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，并且进一步假设这些空间的维度 $n=\dim(\mathcal{X})$ 和 $m=\dim(\mathcal{Y})$ 满足 $n \leq m$。对于一些选择的单位向量 $u \in \mathcal{X} \otimes \mathcal{Y}$，它成立

$$ \mathrm{Tr}_{\mathcal{Y}}\left(u u^*\right)=\omega, \quad (7.366) $$

对于 $\omega=1 / n$ 表示相对于 $\mathcal{X}$ 的完全混合态。当然，并不是每个单位向量 $u \in \mathcal{X} \otimes \mathcal{Y}$ 都满足这个方程（除非 $n=1$）；但是随着 $n$ 的增长，该方程近似成立的比例越来越大，对于集合 $\mathcal{S}(\mathcal{X} \otimes \mathcal{Y})$ 来说。

以下引理在这方面建立了一个具体的事实，考虑到状态之间的 2-范数距离的近似。证明使用了 Lévy 的引理（定理 7.39），以及涉及均匀球面测度的积分计算。

**引理 7.49**。存在一个正实数 $K_{0}$，具有以下性质：对于任意的复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$，其维度分别为 $n=\operatorname{dim}(\mathcal{X})$ 和 $m=\operatorname{dim}(\mathcal{Y})$，且对于 $X: \mathcal{S}(\mathcal{X} \otimes \mathcal{Y}) \rightarrow \mathbb{R}$ 是一个随机变量，其分布符合在 $\mathcal{S}(\mathcal{X} \otimes \mathcal{Y})$ 上的均匀球面测度，定义为
$$X(u)=\left\|\operatorname{Tr}_{\mathcal{Y}}\left(u u^{*}\right)-\omega\right\|_{2} \quad (7.367)$$
对于 $\omega=1 / n$，有
$$\operatorname{Pr}\left(X \geq \frac{K_{0}}{\sqrt{m}}\right)<4^{-n} . \quad (7.368)$$

证明。将证明引理对于 $K_{0}=\sqrt{12 / \delta_{2}}+1$，其中 $\delta_{2}$ 是满足 Lévy 引理（定理 7.39）均值形式要求的任意正实数。$X$ 这个随机变量也可以被定义为
$$X(\operatorname{vec}(A))=\left\|A A^{*}-\omega\right\|_{2} \quad (7.369)$$
对于每个满足 $\|A\|_{2}=1$ 的算子 $A \in \mathrm{L}(\mathcal{Y}, \mathcal{X})$，三角不等式意味着
$$|X(\operatorname{vec}(A))-X(\operatorname{vec}(B))| \leq\left\|A A^{*}-B B^{*}\right\|_{2} . \quad (7.370)$$
再次使用三角不等式，以及 2-范数是次可乘的事实，得到
$$\begin{aligned} \left\|A A^{*}-B B^{*}\right\|_{2} & \leq\left\|A A^{*}-A B^{*}\right\|_{2}+\left\|A B^{*}-B B^{*}\right\|_{2} \\ & \leq\left(\|A\|_{2}+\|B\|_{2}\right)\|A-B\|_{2} \leq 2\|A-B\|_{2} . \end{aligned} \quad (7.371)$$
因此，它成立 $X$ 是 2-Lipschitz。

接下来，将证明
$$\mathrm{E}(X) \leq \frac{1}{\sqrt{n}} . \quad (7.372)$$
这个界限来自于 Jensen 不等式，
$$\mathrm{E}(X)^{2} \leq \mathrm{E}\left(X^{2}\right) \quad (7.373)$$
以及对 $\mathrm{E}\left(X^{2}\right)$ 进行评估。为了评估这个期望值，首先观察到
$$\left\|\operatorname{Tr}_{\mathcal{Y}}\left(u u^{*}\right)-\omega\right\|_{2}^{2}=\operatorname{Tr}\left(\left(\operatorname{Tr}_{\mathcal{Y}}\left(u u^{*}\right)\right)^{2}\right)-\frac{1}{n} \quad (7.374)$$

对于每个向量 $u \in \mathcal{X} \otimes \mathcal{Y}$，它成立
$$ \left(\operatorname{Tr}_{\mathcal{Y}}\left(u u^{*}\right)\right)^{2}=\left\langle V, u u^{*} \otimes u u^{*}\right\rangle \tag{7.375} $$
对于 $V \in L(\mathcal{X} \otimes \mathcal{Y} \otimes \mathcal{X} \otimes \mathcal{Y})$，它被定义为
$$ V\left(x_{0} \otimes y_{0} \otimes x_{1} \otimes y_{1}\right)=x_{1} \otimes y_{0} \otimes x_{0} \otimes y_{1} \tag{7.376} $$
对于所有向量 $x_{0}, x_{1} \in \mathcal{X}$ 和 $y_{0}, y_{1} \in \mathcal{Y}$。等价地，对于 $\Sigma$ 和 $\Gamma$ 表示的字母表，其中 $\mathcal{X}=\mathbb{C}^{\Sigma}$ 和 $\mathcal{Y}=\mathbb{C}^{\Gamma}$，可以写成
$$ V=\sum_{\substack{a, b \in \Sigma \\ c, d \in \Gamma}} E_{a, b} \otimes E_{c, c} \otimes E_{b, a} \otimes E_{d, d} . \tag{7.377} $$
对于均匀球面测度进行积分得到
$$ \begin{aligned} \mathrm{E}\left(X^{2}\right) & =\int\left\langle V, u u^{*} \otimes u u^{*}\right\rangle \mathrm{d} \mu(u)-\frac{1}{n} \\ & =\frac{1}{\binom{n m+1}{2}}\left\langle V, \Pi_{(\mathcal{X} \otimes \mathcal{Y}) \otimes(\mathcal{X} \otimes \mathcal{Y})}\right\rangle-\frac{1}{n} \end{aligned} \tag{7.378} $$
通过案例分析可以发现
$$ \begin{aligned} & \left\langle E_{a, b} \otimes E_{c, c} \otimes E_{b, a} \otimes E_{d, d}, \Pi_{(\mathcal{X} \otimes \mathcal{Y}) \otimes(\mathcal{X} \otimes \mathcal{Y})}\right\rangle \\ = & \begin{cases} 1 & \text{如果 } a=b \text{ 且 } c=d \\ \frac{1}{2} & \text{如果 } (a=b \text{ 且 } c=d) \text{ 或者 } (a=b \text{ 且 } c=d) \\ 0 & \text{其他情形} \end{cases} \end{aligned} \tag{7.379} $$
执行所需的算术运算得到
$$ \mathrm{E}\left(X^{2}\right)=\frac{n+m}{nm+1}-\frac{1}{n}<\frac{1}{m} \tag{7.380} $$
因此已经确定了 (7.372)。

最后，根据 Lévy 引理的均值形式（定理 7.39），有
$$ \operatorname{Pr} \left(X \geq \frac{K_{0}}{\sqrt{m}}\right) \leq 2 \exp \left(-\frac{\delta_{2}\left(K_{0}-1\right)^{2} n}{4}\right) . \tag{7.381} $$
对于 $K_{0}=\sqrt{12 / \delta_{2}}+1$，有
$$ 2 \exp \left(-\frac{\delta_{2}\left(K_{0}-1\right)^{2} n}{4}\right)=2 \exp (-3 n)<4^{-n}, \tag{7.382} $$
这证明完成了。 $\square$

如果对于给定的单位向量 $u \in \mathcal{X} \otimes \mathcal{Y}$, $\operatorname{Tr}_{\mathcal{Y}}(uu^*)$ 近似等于完全混合态 $\omega$, 则可以合理地期望纠缠熵 $\operatorname{H}(\operatorname{Tr}_{\mathcal{Y}}(uu^*))$ 的值大致等于其最大可能值 $\log(n)$, 具体取决于所考虑的近似相等的概念。下一个引理建立了冯·诺伊曼熵的下界, 当与引理 7.49 结合使用时, 可以得出一个精确的推论。

**引理 7.50.** 设 $\mathcal{X}$ 为一个复欧几里得空间, 令 $n = \dim(\mathcal{X})$。对于每个密度算子 $\rho \in \operatorname{D}(\mathcal{X})$, 有
$$\operatorname{H}(\rho) \ge \log(n) - \frac{n}{\ln(2)} \|\rho - \omega\|_2^2, \tag{7.383}$$
其中 $\omega = 1/n$ 表示相对于 $\mathcal{X}$ 的完全混合态。

证明。对于所有 $\alpha > 0$, 有 $\ln(\alpha) \le \alpha - 1$, 因此
$$\begin{aligned} \frac{n}{\ln(2)} \|\rho - \omega\|_2^2 &= \frac{n \operatorname{Tr}(\rho^2) - 1}{\ln(2)} \\ &\ge \log(n \operatorname{Tr}(\rho^2)) = \log(n) + \log(\operatorname{Tr}(\rho^2)). \end{aligned} \tag{7.384}$$
对数函数是凹函数, 因此有
$$-\operatorname{H}(p) = \sum_{a \in \Sigma} p(a) \log(p(a)) \le \log \left( \sum_{a \in \Sigma} p(a)^2 \right) \tag{7.385}$$
对于每个字母表 $\Sigma$ 和每个概率向量 $p \in \mathcal{P}(\Sigma)$。因此,
$$-\operatorname{H}(\rho) \le \log(\operatorname{Tr}(\rho^2)) \tag{7.386}$$
因此
$$\frac{n}{\ln(2)} \|\rho - \omega\|_2^2 \ge \log(n) - \operatorname{H}(\rho), \tag{7.387}$$
这等价于所需的不等式。 $\square$

根据引理 7.49 和 7.50 的推论, 大多数双分体纯态的纠缠熵接近于该数量的最大可能值。

**定理 7.51**。存在一个正实数 $K$，满足以下条件：对于每个复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，以及 $X : \mathcal{S}(\mathcal{X} \otimes \mathcal{Y}) \rightarrow \mathbb{R}$ 作为一个随机变量，根据均匀球面测度在 $\mathcal{S}(\mathcal{X} \otimes \mathcal{Y})$ 上分布，并定义为
$$X(u) = \mathrm{H}\left(\mathrm{Tr}_{\mathcal{Y}}(u u^*)\right) \quad (7.388)$$
对于每个 $u \in \mathcal{S}(\mathcal{X} \otimes \mathcal{Y})$，它成立
$$\text{Pr}\left(X \leq \log (n)-\frac{K n}{m}\right)<4^{-n} \quad (7.389)$$
其中 $n=\operatorname{dim}(\mathcal{X})$，$m=\operatorname{dim}(\mathcal{Y})$。

**证明**。将证明定理对于 $K=K_{0}^{2} / \ln (2)$ 成立，其中 $K_{0}$ 是满足引理 7.49 要求的任意正实数。定义一个随机变量 $Y: \mathcal{S}(\mathcal{X} \otimes \mathcal{Y}) \rightarrow \mathbb{R}$，其分布服从均匀球面测度，如下所示：
$$Y(u)=\left\|\operatorname{Tr}_{\mathcal{Y}}\left(u u^{*}\right)-\omega\right\|_{2} \quad (7.390)$$
对于每个 $u \in \mathcal{S}(\mathcal{X} \otimes \mathcal{Y})$。如果给定的单位向量 $u \in \mathcal{X} \otimes \mathcal{Y}$ 满足
$$Y(u)<\frac{K_{0}}{\sqrt{m}}, \quad (7.391)$$
则
$$X(u)>\log(n)-\frac{n}{\ln (2)} \frac{K_{0}^{2}}{m}=\log(n)-\frac{K n}{m} \quad (7.392)$$
根据引理 7.50，因此有
$$\text{Pr}\left(X>\log(n)-\frac{K n}{m}\right) \geq \text{Pr}\left(Y<\frac{K_{0}}{\sqrt{m}}\right)>1-4^{-n} \quad (7.393)$$
根据引理 7.49，这个界限等价于 (7.389)，从而完成了证明。 $\square$

## 最小输出熵的反例

通道的最小输出熵，如下定义所明确说明的那样，是通过对量子态输入进行评估而可以获得的 von Neumann 熵的最小值。

**定义 7.52**。设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 是一个通道，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。$\Phi$ 的最小输出熵被定义为
$$\mathrm{H}_{\min}(\Phi) = \min \left\{ \mathrm{H}(\Phi(\rho)) : \rho \in \mathrm{D}(\mathcal{X}) \right\}. \quad (7.394)$$
根据冯・诺依曼熵函数的凹性，对于给定的信道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$，最小输出熵 $\mathrm{H}_{\min}(\Phi)$ 是由纯态实现的：
$$\mathrm{H}_{\min}(\Phi) = \min \left\{ \mathrm{H}(\Phi(uu^*)) : u \in \mathcal{S}(\mathcal{X}) \right\}. \quad (7.395)$$
长期以来有一个猜想，即最小输出熵对于信道的张量积是可加的。下面的定理证明了事实并非如此。

**定理 7.53 (Hastings)**。存在复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 以及信道 $\Phi, \Psi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$，使得
$$\mathrm{H}_{\min}(\Phi \otimes \Psi) < \mathrm{H}_{\min}(\Phi) + \mathrm{H}_{\min}(\Psi). \quad (7.396)$$

定理 7.53 证明的高级概述如下。对于每个正整数 $n$，可以考虑复欧几里得空间 $\mathcal{X}$，$\mathcal{Y}$ 和 $\mathcal{Z}$，其中
$$\dim(\mathcal{X}) = n^2, \quad \dim(\mathcal{Y}) = n, \quad \dim(\mathcal{Z}) = n^2. \quad (7.397)$$
将会被证明，对于足够大的 $n$ 选择，存在一个等距变换 $V \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$，使得通道 $\Phi, \Psi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 定义为
$$\Phi(X) = \mathrm{Tr}_{\mathcal{Z}} \left( VXV^* \right) \quad \text{和} \quad \Psi(X) = \mathrm{Tr}_{\mathcal{Z}} \left( \overline{V}XV^{\top} \right) \quad (7.398)$$
对于所有 $X \in \mathrm{L}(\mathcal{X})$，得到严格不等式 (7.396)。通过概率方法证明了存在一个合适的等距变换 $V$：对于任意固定的等距变换 $V_0 \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$，所有满足条件 $V = UV_0$ 的 $U \in \mathrm{U}(\mathcal{Y} \otimes \mathcal{Z})$ 的集合具有正测度（相对于 $\mathrm{U}(\mathcal{Y} \otimes \mathcal{Z})$ 上的哈尔测度）。定理 7.53 的证明将使用以下引理。第一个引理给出了两个通道 $\Phi$ 和 $\Psi$ 的张量积 $\Phi \otimes \Psi$ 的最小输出熵的上界，如式 (7.398) 所定义。

**引理 7.54**。设 $n$ 是一个正整数，且 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 是复欧几里得空间，其中 $\dim(\mathcal{X}) = n^2, \dim(\mathcal{Y}) = n, \dim(\mathcal{Z}) = n^2$。设 $V \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 是一个线性等距映射，定义通道 $\Phi, \Psi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为
$$\Phi(X) = \mathrm{Tr}_{\mathcal{Z}}(VXV^*) \quad \text{和} \quad \Psi(X) = \mathrm{Tr}_{\mathcal{Z}}(\overline{V}XV^{\text{T}}) \quad (7.399)$$
对于所有 $X \in \mathrm{L}(\mathcal{X})$ 都成立，则有
$$\mathrm{H}_{\min}(\Phi \otimes \Psi) \le 2 \log(n) - \frac{\log(n) - 2}{n}. \quad (7.400)$$

**证明**。定义纯态 $\tau \in \mathrm{D}(\mathcal{X} \otimes \mathcal{X})$ 和 $\sigma \in \mathrm{D}(\mathcal{Y} \otimes \mathcal{Y})$ 如下：
$$\tau = \frac{\text{vec}(1_{\mathcal{X}})\text{vec}(1_{\mathcal{X}})^*}{n^2} \quad \text{和} \quad \sigma = \frac{\text{vec}(1_{\mathcal{Y}})\text{vec}(1_{\mathcal{Y}})^*}{n}. \quad (7.401)$$
通过计算可以得知
$$\langle \sigma, (\Phi \otimes \Psi)(\tau) \rangle = \frac{1}{n^3} \|\mathrm{Tr}_{\mathcal{Y}}(VV^*) \|_2^2. \quad (7.402)$$
更详细地说，假设 $\mathcal{Y} = \mathbb{C}^{\Sigma}$，那么有
$$\begin{aligned} \langle \sigma, (\Phi \otimes \Psi)(\tau) \rangle &= \frac{1}{n} \sum_{a,b \in \Sigma} \left\langle V^* (E_{a,b} \otimes 1_{\mathcal{Z}}) V \otimes V^{\text{T}} (E_{a,b} \otimes 1_{\mathcal{Z}}) \overline{V}, \tau \right\rangle \\ &= \frac{1}{n^3} \sum_{a,b \in \Sigma} \text{Tr} \left( \left( V^* (E_{b,a} \otimes 1_{\mathcal{Z}}) V \right) \left( V^* (E_{a,b} \otimes 1_{\mathcal{Z}}) V \right) \right) \\ &= \frac{1}{n^3} \|\text{Tr}_{\mathcal{Y}}(VV^*) \|_2^2. \end{aligned} \quad (7.403)$$
算子 $\text{Tr}_{\mathcal{Y}}(VV^*)$ 是半正定的，且其迹等于 $n^2$ 且秩最多为 $n^2$，因此其 2-范数的平方必须至少为 $n^2$。因此，有
$$\lambda_1 ((\Phi \otimes \Psi)(\tau)) \ge \langle \sigma, (\Phi \otimes \Psi)(\tau) \rangle \ge \frac{1}{n}. \quad (7.404)$$
现在，在给定密度算子 $\rho \in \mathrm{D}(\mathcal{Y} \otimes \mathcal{Y})$ 具有最大特征值至少为 $1/n$ 的约束条件下，当最大特征值等于 $1/n$ 且所有其他特征值相等时，von Neumann 熵 $\mathrm{H}(\rho)$ 被最大化：
$$\mathrm{H}(\rho) \le (1 - \frac{1}{n}) \log(n^2 - 1) + \mathrm{H}\left(\frac{1}{n}, 1 - \frac{1}{n}\right). \quad (7.405)$$
利用不等式 $\ln(\alpha) \geq 1 - 1/\alpha$ （对于所有正 $\alpha$ 成立），可以得到
$$\mathrm{H}(\lambda, 1 - \lambda) \leq -\lambda \log(\lambda) + \frac{\lambda}{\ln(2)} \leq -\lambda \log(\lambda) + 2\lambda \quad (7.406)$$
对于所有 $\lambda \in [0, 1]$，因此
$$\mathrm{H}(\rho) \leq 2 \log(n) - \frac{\log(n) - 2}{n} . \quad (7.407)$$
特别地，对于 $\rho = (\Phi \otimes \Psi)(\tau)$，这个不等式成立，证明完成。 $\square$

证明定理 7.53 所需的剩余引理用于建立 $\mathrm{H}_{\min}(\Phi) + \mathrm{H}_{\min}(\Psi)$ 的下界。第一个引理涉及在紧致子集上是 Lipschitz 的随机变量的修改，从而得到一个在任何地方都是 Lipschitz 的随机变量。

**引理 7.55**。设 $\mathcal{X}$ 为复欧几里得空间，设 $\mathcal{A} \subseteq \mathcal{S}(\mathcal{X})$ 为 $\mathcal{S}(\mathcal{X})$ 的紧致子集，满足 $\mu(\mathcal{A}) \geq 3/4$，并且设 $X : \mathcal{S}(\mathcal{X}) \to \mathbb{R}$ 为连续的随机变量，相对于均匀球面测度 $\mu$ 在 $\mathcal{S}(\mathcal{X})$ 上分布。设 $\kappa$ 为正实数，满足对于所有的 $x, y \in \mathcal{A}$，有 $|X(x) - X(y)| \leq \kappa \|x - y\|$，并且定义一个新的随机变量 $Y : \mathcal{S}(\mathcal{X}) \to \mathbb{R}$ 如下：
$$Y(x) = \min_{y \in \mathcal{A}} \left( X(y) + \kappa \|x - y\| \right) \quad (7.408)$$
对于所有的 $x \in \mathcal{S}(\mathcal{X})$，以下陈述成立：

- 1. $Y$ 是 $\kappa$-Lipschitz。
- 2. 对于每个 $x \in \mathcal{A}$，有 $X(x) = Y(x)$。
- 3. $Y$ 的每个中值都是 $X$ 的中心值。

**证明**。第一个陈述不受 $X$ 在 $\mathcal{A}$ 中点的行为影响。考虑任意两个向量 $x_0, x_1 \in \mathcal{S}(\mathcal{X})$，并且令 $y_0, y_1 \in \mathcal{A}$ 满足
$$Y(x_0) = X(y_0) + \kappa \|x_0 - y_0\| \quad \text{和} \quad Y(x_1) = X(y_1) + \kappa \|x_1 - y_1\| . \quad (7.409)$$
也就是说，$y_0$ 和 $y_1$ 分别达到定义函数 $Y$ 在 $x_0$ 和 $x_1$ 处的最小值。因此必须成立
$$X(y_0) + \kappa \|x_0 - y_0\| \leq X(y_1) + \kappa \|x_0 - y_1\| , \quad (7.410)$$
这意味着
$$Y(x_0) - Y(x_1) \le \kappa \|x_0 - y_1\| - \kappa \|x_1 - y_1\| \le \kappa \|x_0 - x_1\|. \quad (7.411)$$
不等式 $Y(x_1) - Y(x_0) \le \kappa \|x_0 - x_1\|$ 通过交换指数 0 和 1 的方式同理可证。因此成立
$$|Y(x_0) - Y(x_1)| \le \kappa \|x_0 - x_1\|, \quad (7.413)$$
所以 $Y$ 是 $\kappa$-Lipschitz。

接下来，考虑任意向量 $x \in \mathcal{A}$。根据引理的假设，有
$$X(x) - X(y) \le \kappa \|x - y\| \quad (7.414)$$
对于每一个 $y \in \mathcal{A}$，因此
$$Y(x) = \min_{y \in \mathcal{A}} (X(y) + \kappa \|x - y\|) \ge X(x). \quad (7.415)$$
另一方面，因为在考虑最小值时可以选择 $y = x$，所以有 $Y(x) \le X(x)$。由此可得 $X(x) = Y(x)$，从而证明了第二个陈述。

最后，让 $\alpha \in \mathbb{R}$ 成为 $Y$ 的中位数值，使得
$$\Pr(Y \ge \alpha) \ge \frac{1}{2} \quad \text{和} \quad \Pr(Y \le \alpha) \ge \frac{1}{2}. \quad (7.416)$$
再次定义一个随机变量 $Z : \mathcal{S}(\mathcal{X}) \to \{0, 1\}$：
$$Z(x) = \begin{cases} 1 & \text{若 } x \in \mathcal{A} \\ 0 & \text{若 } x \notin \mathcal{A} \end{cases} \quad (7.417)$$
由题意 $\Pr(Z = 0) \le 1/4$。根据并集界，有
$$\Pr(Y < \alpha \text{ 或 } Z = 0) \le \frac{3}{4}, \quad (7.418)$$
因此
$$\Pr(X \ge \alpha) \ge \Pr(Y \ge \alpha \text{ 且 } Z = 1) \ge \frac{1}{4}. \quad (7.419)$$
通过类似的推理，
$$\operatorname{Pr}(X \leq \alpha) \geq \operatorname{Pr}(Y \leq \alpha \text{ 且 } Z=1) \geq \frac{1}{4} . \quad (7.420)$$
这意味着 $\alpha$ 是 $X$ 的一个中心值，从而完成了证明。 $\square$

下一个引理是定理 7.53 证明的核心。它建立了一个等距映射 $V \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$，可以用于通道 $\Phi$ 和 $\Psi$ 的定义 (7.398)，以在足够大的 $n$ 时获得不等式 (7.396)。其证明使用了 Dvoretzky 定理。

**引理 7.56**。存在一个实数 $K>0$，使得以下陈述成立：对于任意正整数 $n$ 的选择，以及 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 作为复欧几里得空间，满足
$$\operatorname{dim}(\mathcal{X})=n^2, \quad \operatorname{dim}(\mathcal{Y})=n, \quad \text{和} \quad \operatorname{dim}(\mathcal{Z})=n^2, \quad (7.421)$$
存在一个等距映射 $V \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 使得
$$\left\|\operatorname{Tr}_{\mathcal{Z}}\left(V x x^* V^*\right)-\omega\right\|_2 \leq \frac{K}{n} \quad (7.422)$$
对于每个单位向量 $x \in \mathcal{S}(\mathcal{X})$ 成立，其中 $\omega=I / n$ 表示 $\mathcal{Y}$ 上的完全混合态。

**证明**。设 $\delta$ 是满足 Dvoretzky 定理（定理 7.46）对于 $\zeta=1/3$ 的正实数，设 $K_0$ 是满足引理 7.49 的正实数。将证明引理对于
$$K=K_0+2 \sqrt{\frac{K_0+1}{\delta}}+\frac{2}{\delta} \quad (7.423)$$
成立。在证明的剩余部分，假设已经确定了一个正整数 $n$ 和复欧几里得空间 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 满足 (7.421)。设 $\mathcal{V}$ 为 $\mathcal{Y} \otimes \mathcal{Z}$ 的任意子空间，其维度为 $n^2$。在证明过程中，$\mu$ 表示 $\mathcal{S}(\mathcal{Y} \otimes \mathcal{Z})$ 上的均匀球面测度，$\eta$ 表示 $\mathrm{U}(\mathcal{Y} \otimes \mathcal{Z})$ 上的哈尔测度。

证明的第一步是指定一组随机变量；随后对这些随机变量进行分析。

首先，设 $X$ 和 $Y$ 为随机变量，定义域为 $\mathcal{S}(\mathcal{Y} \otimes \mathcal{Z})$，值域为 $\mathbb{R}$，其分布遵循均匀球面测度 $\mu$，定义如下：

$$X(u)=\sqrt{\left\|\operatorname{Tr}_{\mathcal{Z}}\left(u u^{*}\right)\right\|} \quad \text{以及} \quad Y(u)=\left\|\operatorname{Tr}_{\mathcal{Z}}\left(u u^{*}\right)-\omega\right\|_{2} \quad (7.424)$$

对于所有 $u \in \mathcal{S}(\mathcal{Y} \otimes \mathcal{Z})$。接下来，

$$K_{1}=\sqrt{K_{0}+1+\frac{1}{\sqrt{\delta}}} \quad \text{和} \quad \kappa=\frac{2 K_{1}}{\sqrt{n}} \quad (7.425)$$

定义一个集合

$$\mathcal{A}=\left\{u \in \mathcal{S}(\mathcal{Y} \otimes \mathcal{Z}): X(u) \leq \frac{K_{1}}{\sqrt{n}}\right\}, \quad (7.426)$$

并定义一个随机变量 $Z: \mathcal{S}(\mathcal{Y} \otimes \mathcal{Z}) \rightarrow \mathbb{R}$，也按照均匀球面测度 $\mu$ 分布：

$$Z(u)=\min _{v \in \mathcal{A}}(Y(v)+\kappa\|u-v\|) \quad (7.427)$$

对于每个 $u \in \mathcal{S}(\mathcal{Y} \otimes \mathcal{Z})$。从它们的规范可以明显看出 $X, Y$ 和 $Z$ 是相位不变的随机变量。最后，对于任意的单位向量 $v \in \mathcal{S}(\mathcal{V})$，定义随机变量 $P_{v}, Q_{v}, R_{v}: \mathrm{U}(\mathcal{Y} \otimes \mathcal{Z}) \rightarrow \mathbb{R}$，其在 $\mathrm{U}(\mathcal{Y} \otimes \mathcal{Z})$ 上服从哈尔测度 $\eta$ 分布：

$$P_{v}(U)=X(U v), \quad Q_{v}(U)=Y(U v), \quad \text{且} \quad R_{v}(U)=Z(U v) \quad (7.428)$$

对于任意的 $U \in \mathrm{U}(\mathcal{Y} \otimes \mathcal{Z})$。

在分析刚刚定义的随机变量时，从以下观察开始会很有帮助：

$$X(\operatorname{vec}(A))=\|A\| \quad \text{且} \quad Y(\operatorname{vec}(A))=\left\|A A^{*}-\omega\right\|_{2} \quad (7.429)$$

对于每个算子 $A \in L(\mathcal{Z}, \mathcal{Y})$ 满足 $\|A\|_{2}=1$。从这些表达式的第一个式子以及不等式 $\|A\| \leq\|A\|_{2}$ 可以立即得出 $X$ 是 1-Lipschitz 的。此外，鉴于

$$\|A\|^{2}=\left\|A A^{*}\right\| \leq\left\|A A^{*}-\omega\right\|+\|\omega\| \leq\left\|A A^{*}-\omega\right\|_{2}+\frac{1}{n} \quad (7.430)$$

对于每个算子 $A \in L(\mathcal{Z}, \mathcal{Y})$，必然有

$$X^{2} \leq Y+\frac{1}{n} \quad (7.431)$$

根据引理 7.49，因此可以得出结论

$$\text{概率} \left( X \le \sqrt{\frac{K_0 + 1}{n}} \right) \ge \text{概率} \left( Y \le \frac{K_0}{n} \right) > \frac{3}{4}. \quad (7.432)$$

Dvoretzky 定理（定理 7.46）在证明中将被应用两次。第一次应用涉及随机变量 $X$ 和 $P_v$。根据 (7.432)，可以得出 $X$ 的每个中心值都不超过

$$\sqrt{\frac{K_0 + 1}{n}}. \quad (7.433)$$

设定

$$\varepsilon = \frac{1}{\sqrt{\delta n}} \quad (7.434)$$

在 Dvoretzky 定理中得出

$$\text{概率} \left( P_v \le \frac{K_1}{\sqrt{n}} \text{ 对于每个 } v \in \mathcal{S}(\mathcal{V}) \right) \ge \frac{2}{3}, \quad (7.435)$$

由于 $\dim(\mathcal{V}) = \delta \varepsilon^2 \dim(\mathcal{Y} \otimes \mathcal{Z})$。Dvoretzky 定理的第二个应用涉及每个 $v \in \mathcal{S}(\mathcal{V})$ 的随机变量 $Z$ 和 $R_v$。然而，在应用 Dvoretzky 定理之前，将考虑引理 7.55 对随机变量 $Y$ 和 $Z$ 的影响。

首先，注意到

$$\mu(\mathcal{A}) = \operatorname{Pr} \left( X \le \frac{K_1}{\sqrt{n}} \right) \ge \text{概率} \left( X \le \sqrt{\frac{K_0 + 1}{n}} \right) > \frac{3}{4}. \quad (7.436)$$

其次，对于任意选择的向量 $u, v \in \mathcal{A}$，可以写成 $u = \operatorname{vec}(A)$ 和 $v = \operatorname{vec}(B)$，其中 $A, B \in \operatorname{L}(\mathcal{Z}, \mathcal{Y})$ 满足 $\|A\|_2 = \|B\|_2 = 1$，因此

$$\|A\| = X(\operatorname{vec}(A)) \le \frac{K_1}{\sqrt{n}} \quad \text{和} \quad \|B\| = X(\operatorname{vec}(B)) \le \frac{K_1}{\sqrt{n}}. \quad (7.437)$$

这意味着

$$\begin{aligned} |Y(u) - Y(v)| &= \left| \|AA^* - \omega\|_2 - \|BB^* - \omega\|_2 \right| \\ &\le \|AA^* - BB^*\|_2 \\ &\le (\|A\| + \|B\|) \|A - B\|_2 \le \kappa \|u - v\|. \end{aligned} \quad (7.438)$$

因此，根据引理 7.55，$Z$ 是 $\kappa$-Lipschitz，$Z$ 和 $Y$ 在 $\mathcal{A}$ 上的每个中值都是 $Y$ 的中心值。根据 (7.432)，$Y$ 的每个中心值都不超过 $K_0/n$，因此对于 $Z$ 的每个中值也适用相同的上界。设定

$$\varepsilon = \frac{\kappa}{\sqrt{\delta n}} \quad (7.439)$$

并应用 Dvoretzky 定理，因此得到

$$\operatorname{Pr}\left(R_v \leq \frac{K}{n} \text{ 对于所有的 } v \in \mathcal{S}(\mathcal{V})\right) \geq \frac{2}{3}, \quad (7.440)$$

由于事实 $\operatorname{dim}(\mathcal{V}) = \frac{\delta \varepsilon^2}{\kappa^2} \operatorname{dim}(\mathcal{Y} \otimes \mathcal{Z})$。最后，考虑随机变量 $Y$ 和 $Q_v$ 对于每个 $v \in \mathcal{S}(\mathcal{V})$。对于每个向量 $u \in \mathcal{S}(\mathcal{Y} \otimes \mathcal{Z})$，要么 $u \in \mathcal{A}$，要么 $u \notin \mathcal{A}$；如果 $u \in \mathcal{A}$，则 $Y(u) = Z(u)$。因此如果对于给定的 $u \in \mathcal{S}(\mathcal{Y} \otimes \mathcal{Z})$，成立 $Y(u) > K/n$，则必须成立 $Z(u) > K/n$ 或者 $X(u) \geq \frac{K_1}{\sqrt{n}}$（或者两者都有）。通过并集边界，可以得出

$$\begin{aligned} \operatorname{Pr}\left(Q_v > \frac{K}{n} \text{ 对于某个 } v \in \mathcal{S}(\mathcal{V})\right) \leq & \operatorname{Pr}\left(R_v > \frac{K}{n} \text{ 对于某个 } v \in \mathcal{S}(\mathcal{V})\right) \\ & + \operatorname{Pr}\left(P_v > \frac{K_1}{\sqrt{n}} \text{ 对于某个 } v \in \mathcal{S}(\mathcal{V})\right). \end{aligned} \quad (7.443)$$

通过 (7.435) 和 (7.440)，可以得出

$$\operatorname{Pr}\left(Q_v \leq \frac{K}{n} \text{ 对于所有的 } v \in \mathcal{S}(\mathcal{V})\right) \geq \frac{1}{3} > 0. \quad (7.444)$$

通过 (7.444)，可以得出存在一个酉算子 $U$ 使得 $Q_v(U) \leq K/n$ 对于所有 $v \in \mathcal{S}(\mathcal{V})$。选择 $V_0 \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 作为任意的线性等距映射，满足 $\operatorname{im}(V_0) = \mathcal{V}$，因此有

$$\left\| \operatorname{Tr}_{\mathcal{Z}} \left( U V_0 x x^* V_0^* U^* \right) - \omega \right\|_2 \leq \frac{K}{n} \quad (7.445)$$

对于每个单位向量 $x \in \mathcal{S}(\mathcal{X})$。取 $V = U V_0$，引理得证。 $\square$

最后，将给出定理 7.53 的证明。通过引用引理 7.54 和 7.56，证明变得非常简单。

### 定理 7.53 的证明
设 $K > 0$ 是一个满足引理 7.56 的实数，选择正整数 $n$ 满足

$$\log(n) > \frac{2K^2}{\ln(2)} + 2. \quad (7.446)$$

对于复欧几里得空间 $\mathcal{X}$、$\mathcal{Y}$ 和 $\mathcal{Z}$，其中 $\dim(\mathcal{X}) = n^2$、$\dim(\mathcal{Y}) = n$、$\dim(\mathcal{Z}) = n^2$，根据引理 7.56，存在一个等距映射 $V \in \text{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 使得

$$\left\| \operatorname{Tr}_{\mathcal{Z}} (Vxx^* V^*) - \frac{\mathbb{1}_{\mathcal{Y}}}{n} \right\|_2 \leq \frac{K}{n} \quad (7.447)$$

对于每个单位向量 $x \in \mathcal{S}(\mathcal{X})$。根据引理 7.50，因此有

$$\text{H} \left( \operatorname{Tr}_{\mathcal{Z}} (Vxx^* V^*) \right) \geq \log(n) - \frac{K^2}{n \ln(2)} \quad (7.448)$$

对于每个 $x \in \mathcal{S}(\mathcal{X})$。用 $V$ 的逐元素复共轭替换 $V$ 会得到相同的界限：

$$\text{H} \left( \operatorname{Tr}_{\mathcal{Z}} \left( \overline{V}xx^* \overline{V}^\top \right) \right) \geq \log(n) - \frac{K^2}{n \ln(2)} \quad (7.449)$$

对于每个 $x \in \mathcal{S}(\mathcal{X})$。现在，定义通道 $\Phi, \Psi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为

$$\Phi(X) = \operatorname{Tr}_{\mathcal{Z}}(VXV^*) \quad \text{和} \quad \Psi(X) = \operatorname{Tr}_{\mathcal{Z}}(\overline{V}X\overline{V}^\top) \quad (7.450)$$

对于所有 $X \in \text{L}(\mathcal{X})$。有

$$\text{H}_{\min}(\Phi) = \text{H}_{\min}(\Psi) \geq \log(n) - \frac{K^2}{n \ln(2)}, \quad (7.451)$$

因此

$$\text{H}_{\min}(\Phi) + \text{H}_{\min}(\Psi) \geq 2 \log(n) - \frac{2K^2}{n \ln(2)}. \quad (7.452)$$

另一方面，引理 7.54 暗示着

$$H_{\min}(\Phi \otimes \Psi) \le 2 \log(n) - \frac{\log(n)-2}{n}. \quad (7.453)$$

因此，

$$H_{\min}(\Phi \otimes \Psi) - (H_{\min}(\Phi) + H_{\min}(\Psi)) = \frac{2K^2}{n \ln(2)} - \frac{\log(n)-2}{n} < 0, \quad (7.454)$$

证明完成。 $\square$

## 7.4 练习

- **7.1.** 对于每个正整数 $n \ge 2$，定义一个单位通道 $\Phi_n \in \text{C}(\mathbb{C}^n)$ 为
  $$\Phi_n(X) = \frac{1}{n-1} \operatorname{Tr}(X) \mathbb{1}_n - \frac{1}{n-1} X^T \quad (7.455)$$
  对于每个 $X \in \text{L}(\mathbb{C}^n)$，其中 $\mathbb{1}_n$ 表示 $\mathbb{C}^n$ 上的单位算子。证明当 $n$ 为偶数时 $\Phi_n$ 是一个混合酉通道。观察到这个练习与练习 4.2 相关。

- **7.2.** 互补。令 $n$ 和 $m$ 是正整数，其中 $n < m$，并考虑集合 $\text{U}(\mathbb{C}^n, \mathbb{C}^m)$ 为所有从 $\mathbb{C}^n$ 到 $\mathbb{C}^m$ 的等距映射。
  - (a) 证明存在一个概率测度 $v : \text{Borel}(\text{U}(\mathbb{C}^n, \mathbb{C}^m)) \to [0, 1]$ 使得 $v(A) = v(UAV)$ 对于每个选择的酉算子 $U \in \text{U}(\mathbb{C}^m)$ 和 $V \in \text{U}(\mathbb{C}^n)$ 成立。
  - (b) 证明如果 $\mu : \text{Borel}(\text{U}(\mathbb{C}^n, \mathbb{C}^m)) \to [0, 1]$ 是一个满足 $\mu(A) = \mu(UA)$ 对于每个酉算子 $U \in \text{U}(\mathbb{C}^m)$ 的概率测度，则必须成立 $\mu = v$，其中 $v$ 是由 (a) 部分定义的测度。

- **7.3.** 令 $\mathcal{X}$ 是一个复欧几里得空间，令 $n = \dim(\mathcal{X})$，并定义一个映射 $\Phi \in \text{CP}(\mathcal{X})$ 为
  $$\Phi(X) = n \int \langle u u^*, X \rangle u u^* \mathrm{d}\mu(u) \quad (7.460)$$
  对于所有的 $X \in \text{L}(\mathcal{X})$，其中 $\mu$ 表示 $\mathcal{S}(\mathcal{X})$ 上的均匀球面测度。给出 $\Phi$ 的一个简单的、闭式的表达式。

- **7.4.** 令 $\mathcal{X}$ 是一个复欧几里得空间，令 $n = \dim(\mathcal{X})$，并定义一个通道 $\Phi \in \text{C}(\mathcal{X}, \mathcal{X} \otimes \mathcal{X})$ 为
  $$\Phi(X) = n \int \langle u u^*, X \rangle u u^* \otimes u u^* \mathrm{d}\mu(u) \quad (7.461)$$
  对于所有的 $X \in \text{L}(\mathcal{X})$，其中 $\mu$ 表示 $\mathcal{S}(\mathcal{X})$ 上的均匀球面测度。给出通过使用 $\Phi$ 获得的最小克隆保真度的一个闭式表达式：
  $$\alpha(\Phi) = \inf_{v \in \mathcal{S}(\mathcal{X})} \text{F}\left( \Phi(vv^*), vv^* \otimes vv^* \right) \quad (7.462)$$
  观察到 $\Phi$ 是一个次优克隆通道（除了维度 $\dim(\mathcal{X}) = 1$ 的平凡情况外）。

- **7.5.** 证明存在一个实数 $K > 0$，具有以下性质：对于每个整数 $n \ge 1$ 和每个非负 $\kappa$-Lipschitz 随机变量 $X : \mathcal{S}(\mathbb{C}^n) \to [0, \infty)$，在均匀球面测度下分布于 $\mathcal{S}(\mathbb{C}^n)$ 的情况下，有
  $$\text{E}(X^2) - \text{E}(X)^2 \le \frac{K \kappa^2}{n}. \quad (7.464)$$

- **7.6.** 证明存在正实数 $K, \delta > 0$，使得以下陈述成立：对于每个复欧几里得空间 $\mathcal{X}$ 的选择，一个 $\kappa$-Lipschitz 非负随机变量 $X : \mathcal{S}(\mathcal{X}) \to [0, \infty)$，相对于均匀球面测度 $\mu$ 在 $\mathcal{S}(\mathcal{X})$ 上分布，并且对于每个正实数 $\varepsilon > 0$，有
  $$\text{概率} \left( \left| X - \sqrt{\text{E}(X^2)} \right| \ge \varepsilon \right) \le K \exp\left( - \frac{\delta \varepsilon^2 n}{\kappa^2} \right). \quad (7.466)$$

通过正确解决练习7.5得出的事实对证明这个结果很有用。

观察到对这个问题的正确解决建立了一个变种的Lévy引理，其中浓度发生在非负随机变量的均方根值周围，而不是其均值或中心值。

## 7.5 参考文献备注

置换不变的向量和算子是多线性代数中常研究的对象，这是Greub [81]和Marcus [152, 153]等书籍的主题。这些概念及其推广对表示论的主题也是相关的，如Goodman和Wallach [79]的书中所解释的那样。定理7.15是双交换定理的有限维形式，也被称为双交换定理，由冯·诺伊曼于1930年证明[215]。

通过Haar [87]的更一般的构造，可以推导出复欧几里德空间中的单位球面和unitary算子集上存在单位不变测度。Von Neumann [216]证明了Haar构造的测度的唯一性，他们的两篇论文连续发表在同一期刊上。这项工作还被Weil [224]和其他人进一步推广。由于这些概念的广泛性，许多包含Haar测度讨论的书籍并不考虑统一球面测度或Haar测度（对于有限维度的unitary算子）的专门定义，这在本章中已经介绍过。然而，这种类型的定义在随机矩阵理论中是相当标准的。这些定义源于Dyson [64, 65, 66]和Diaconis和Shahshahani [60]的工作，随机矩阵理论的更广泛概述可在Mehta [156]的书中找到。

Werner扭曲通道，在例7.26中定义，由Werner [225]在同一篇论文中引入，该论文在前一章中提到，现在被称为Werner态。最优纯态克隆定理7.29也归功于Werner [226]。

已知量子de Finetti定理有多个版本。这些定理之所以被命名为de Finetti定理，是因为它们推广了组合数学和概率论中的定理，最初由de Finetti [56]提出。de Finetti的名义定理的量子信息理论变体首次由Hudson和Moody [122]在1976年证明。Caves，Fuchs和Schack [44]后来对这个定理给出了一个更简单的证明。与原始的de Finetti定理一样，这是关于无限数量相同系统行为的定性结果。König和Renner [133]证明了de Finetti定理的有限量子形式，更接近于Diaconis和Freedman [59]的经典结果。Christandl，König，Mitchison和Renner [51]证明了定理7.13和7.27以及推论7.28，他们改进了误差界限并推广了König和Renner的结果。

定理7.32和推论7.33是由Watrous [221]提出的。

对于对测量集中现象更感兴趣的读者，可以参考Ledoux [144]和Milman和Schechtman [158]的书籍。定理7.39和7.43是由Lévy [145]提出的定理的变体。本章中出现的这些定理的证明大多数都遵循Milman和Schechtman的附录V中的证明（这些证明部分基于Maurey和Pisier [155]的技术）。

Dvoretsky的定理有多种表述方式，最初是由Dvoretsky在1960年左右证明的[63]。Milman [157]在1971年给出了Dvoretsky的定理的证明，该证明基于测量集中现象，他是第一个明确指出这一现象的人。

为了证明最小输出熵的非可加性定理7.53，显然需要Dvoretsky定理（如定理7.46所述）的一个特别尖锐的版本。这个定理的证明以及其在定理7.53中的应用归功于Aubrun，Szarek和Werner [16]。该证明必须基于Talagrand的链方法 [199]。

测度集中现象在量子信息理论中有几个已知的应用，其中第一个是由Hayden, Leung, Shor和Winter [96]提出的，第二个是由Bennett, Hayden, Leung, Shor和Winter [37]提出的，第三个是由Harrow, Hayden和Leung [90]提出的。定理7.51是Hayden, Leung和Winter [97]提出的一个变体定理。定理7.53是Hastings [91]证明的，部分基于Hayden和Winter在此之前对所谓的最大$p$-范数乘性猜想的证伪[99]。

正如上面所建议的，本章中呈现的定理7.53的证明归功于Aubrun、Szarek和Werner [16]。Hastings的发现对于信道容量的研究有着重要的影响，这将在下一章中讨论。

## 第8章 量子信道容量

本章重点讨论了量子信道传输信息的容量。在量子环境中，信道容量的概念有多种不同的表述。例如，可以考虑通过信道传输经典或量子信息的容量，信息传输之前可能有不同的资源可用或不可用，如发送方和接收方之间的纠缠。

本章介绍了三个基本定理，描述了量子信道传输经典或量子信息的容量，无论是否有先前共享的纠缠资源。当发送方和接收方之间没有先前共享的纠缠时，这些描述具有一种不太理想的特性：它们需要对给定信道的使用次数进行正则化或平均化，并且由于这个原因无法提供明确或高效计算的容量公式。本章最后一节讨论了这种正则化的必要性，以及量子容量的超激活现象。

## 8.1 量子信道上的经典信息

本章要考虑的一般情况涉及两个假设的个体：发送者和接收者。发送者希望传输信息，无论是经典的还是量子的，给接收者，并且可以通过给定信道 $\Phi$ 的多次独立使用来实现这一点。

设计一种方案，使发送者准备这些信道的输入，并且接收者以一种能够以高度准确性传输信息的方式处理它们的输出。与信息论中的标准一样，本章主要处理渐近情况，并利用熵的概念来分析在独立信道使用次数越来越多的极限情况下的信息传输速率。

本节的主题是量子信道传输经典信息的能力，包括发送者和接收者共享先前纠缠和不共享先前纠缠的情况。下面的第一小节介绍了与信道容量相关的概念和术语，这些概念和术语将在本节以及本章后面的部分中需要使用。第二小节专门证明了Holevo-Schumacher-Westmoreland定理，该定理刻画了信道在没有使用先前共享纠缠的情况下传输经典信息的能力。最后一小节证明了纠缠辅助容量定理，该定理刻画了信道在使用先前共享纠缠的情况下传输经典信息的能力。

### 8.1.1 量子信道的经典容量

与信息传输能力相关的五个量在下面定义。前两个量是关于量子信道容量主题的基本量：经典容量和辅助纠缠经典容量。剩下的三个量是霍列沃容量、辅助纠缠霍列沃容量和相干信息，它们在主要结果中起着重要作用。

### 信道的经典容量

直观地说（并且有些不正式地说），信道的经典容量描述了通过每次使用该信道可以传输的平均经典信息位数，且具有高度准确性。与信息理论概念一样，信道容量在渐近行为方面更加形式化地定义，考虑到信道使用次数的增加极限。

当给出经典容量的精确数学定义时，方便起见，可以引用一个通道对另一个通道的模拟，以及一个通道对另一个通道的近似，其中近似是相对于完全有界迹范数定义的。

**定义8.1.** 让 $\Phi \in C(\mathcal{X}, \mathcal{Y})$ 和 $\Psi \in C(\mathcal{Z})$ 为通道，其中 $\mathcal{X}$, $\mathcal{Y}$ 和 $\mathcal{Z}$ 是复欧几里得空间。如果存在通道 $\Xi_E \in C(\mathcal{Z}, \mathcal{X})$ 和 $\Xi_D \in C(\mathcal{Y}, \mathcal{Z})$，则称通道 $\Phi$ 模拟 $\Psi$：
$$\Psi = \Xi_D \Phi \Xi_E. \tag{8.1}$$
当这种关系成立时，通道 $\Xi_E$ 被称为编码通道，$\Xi_D$ 被称为解码通道。

**定义8.2.** 设 $\mathcal{Z}$ 为一个复欧几里得空间，设 $\Psi_0, \Psi_1 \in C(\mathcal{Z})$ 为通道，设 $\varepsilon > 0$ 为一个正实数。通道 $\Psi_0$ 是一个 $\varepsilon$-近似于 $\Psi_1$ (或者等价地，$\Psi_1$ 是一个 $\varepsilon$-近似于 $\Psi_0$) 当且仅当
$$|||\Psi_0 - \Psi_1|||_1 < \varepsilon. \tag{8.2}$$

量子通道的经典容量的定义如下，它利用了前两个定义。

**定义8.3 (通道的经典容量).** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in C(\mathcal{X}, \mathcal{Y})$ 为一个通道。设 $\Gamma = \{0, 1\}$ 表示二进制字母表，设 $\mathcal{Z} = \mathbb{C}^\Gamma$，并设 $\Delta \in C(\mathcal{Z})$ 表示相对于空间 $\mathcal{Z}$ 的完全退相干通道。

- 1. 对于经典信息传输而言，一个值 $\alpha \ge 0$ 是一个可实现的速率，当且仅当 (i) $\alpha = 0$，或者 (ii) $\alpha > 0$ 并且对于每个正实数 $\varepsilon > 0$，以下条件成立：对于除了有限多个正整数 $n$ 之外的所有正整数 $m \le \alpha n$，通道 $\Phi^{\otimes n}$ 模拟了通道 $\Delta^{\otimes m}$ 的 $\varepsilon$-近似。
- 2. 对于通道 $\Phi$，经典容量 $C(\Phi)$ 是所有可实现的经典信息传输速率的最大值。

在定义8.3的背景下，完全退相干通道 $\Delta$ 被视为传输单个经典信息位的理想通道。在考虑通过通道 $\Phi^{\otimes n}$ 对理想经典通道 $\Delta^{\otimes m}$ 进行 $m$ 次张量积的仿真时，将注意力限制在经典到量子编码通道 $\Xi_E$ 和量子到经典解码通道 $\Xi_D$ 不会丧失一般性。也就是说，可以假设满足条件：
$$\Xi_E = \Xi_E \Delta^{\otimes m} \quad \text{和} \quad \Xi_D = \Delta^{\otimes m} \Xi_D \tag{8.3}$$
这是因为
$$\left\| \left( \Delta^{\otimes m} \Xi_D \right) \Phi^{\otimes n} \left( \Xi_E \Delta^{\otimes m} \right) - \Delta^{\otimes m} \right\|_1 = \left\| \Delta^{\otimes m} \left( \Xi_D \Phi^{\otimes n} \Xi_E - \Delta^{\otimes m} \right) \Delta^{\otimes m} \right\|_1 \le \left\| \Xi_D \Phi^{\otimes n} \Xi_E - \Delta^{\otimes m} \right\|_1, \tag{8.4}$$
这意味着替换给定的选择 $\Xi_E$ 和 $\Xi_D$ 为 $\Xi_E \Delta^{\otimes m}$ 和 $\Delta^{\otimes m} \Xi_D$ 不能降低所实现的仿真质量。

根据这一观察，在定义 8.3 中隐含地使用完全有界的迹范数可能显得有些过于严格；通过要求 $\Phi^{\otimes n}$ 模拟任何满足 $C(\mathcal{Z}^{\otimes m})$ 中的通道 $\Psi$ 的等效定义可以得到：
$$\left\| \left( \Delta^{\otimes m} \Psi \right) (E_{a_1 \dots a_m}) - E_{a_1 \dots a_m} \right\|_1 < \varepsilon, \tag{8.5}$$
这等价于
$$\left\langle E_{a_1 \dots a_m}, \Psi(E_{a_1 \dots a_m}) \right\rangle > 1 - \frac{\varepsilon}{2}, \tag{8.6}$$
对于所有的 $a_1 \dots a_m \in \Gamma^m$。对于每一个字符串 $a_1 \dots a_m \in \Gamma^m$，$\Psi$ 以小于 $\varepsilon/2$ 的错误概率传输。

另一方面，使用完全有界迹范数在定义 8.3 中定义的更一般的信道逼近概念有一个好处，即它允许类似于经典容量的量子容量的定义——将退相干信道 $\Delta$ 替换为恒等信道 $\mathbb{1}_{L(\mathcal{Z})}$。（对于量子容量，稍后在第 8.2 节中讨论，完全有界迹范数提供了一种自然的信道逼近概念。）

以下命题可能是不言自明的，但还是值得明确陈述一下。用于证明它的相同论证也可以应用于其他容量概念——证明并没有特定要求经典容量。

**命题8.4.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间, 设 $\Phi \in C(\mathcal{X}, \mathcal{Y})$ 是一个通道, $k$ 是一个正整数。有 $C(\Phi^{\otimes k}) = k C(\Phi)$。

**证明。** 首先假设 $\alpha \ge 0$ 是通过 $\Phi$ 进行经典信息传输的可实现速率。立即可以得出 $\alpha k$ 是通过 $\Phi^{\otimes k}$ 进行信息传输的可实现速率, 因此
$$C(\Phi^{\otimes k}) \ge k C(\Phi). \tag{8.7}$$

接下来, 假设 $\alpha$ 是通过 $\Phi^{\otimes k}$ 进行信息传输的可实现速率。如果 $\alpha = 0$, 则 $\alpha/k$ 显然是通过 $\Phi$ 进行经典信息传输的可实现速率, 因此可以专注于 $\alpha > 0$ 的情况。对于任意选择的正整数 $n \ge k$, 通道 $\Phi^{\otimes n}$ 显然模拟了由该通道模拟的每个通道 $\Phi^{\otimes k \lfloor n/k \rfloor}$。

对于每个选择的 $\varepsilon > 0$, 除了有限多个正整数 $n$ 和所有正整数 $m \le \alpha \lfloor n/k \rfloor$, 通道 $\Phi^{\otimes n}$ 因此模拟了一个 $\varepsilon$-近似于 $\Delta^{\otimes m}$。对于所有 $\delta \in (0, \alpha/k)$, 有
$$\alpha \lfloor n/k \rfloor \ge (\alpha/k - \delta)n \tag{8.9}$$
对于除了有限多个正整数 $n$, 这意味着 $\alpha/k - \delta$ 是通过 $\Phi$ 进行经典信息传输的可实现速率。取所有可实现速率的上确界, 可以得到
$$C(\Phi) \ge \frac{1}{k} C(\Phi^{\otimes k}) \tag{8.10}$$
证明完成。 $\square$

### 通道的纠缠辅助经典容量

通道的纠缠辅助经典容量的定义方式与经典容量类似, 只是假设发送方和接收方在信息通过通道传输之前可以共享任意纠缠态。与发送方和接收方无法共享纠缠态的情况相比, 共享纠缠态可以显著增加经典容量。量子通道。例如，通过使用密集编码（在第6.3.1节中讨论），共享纠缠可以使恒等通道的经典容量翻倍，而对于其他通道的选择，可以实现任意（常数倍）的增加。

对于通道的纠缠辅助经典容量的正式定义只需要对普通经典容量的定义进行微小的改变。特别地，将一个通道的仿真定义修改为允许存在共享纠缠态的情况。

**定义8.5.** 让 $\Phi \in C(\mathcal{X}, \mathcal{Y})$ 和 $\Psi \in C(\mathcal{Z})$ 为通道，其中 $\mathcal{X}$、$\mathcal{Y}$ 和 $\mathcal{Z}$ 是复欧几里得空间。如果存在复欧几里得空间 $\mathcal{V}$ 和 $\mathcal{W}$，一个状态 $\zeta \in D(\mathcal{V} \otimes \mathcal{W})$，以及通道 $\Xi_E \in C(\mathcal{Z} \otimes \mathcal{V}, \mathcal{X})$ 和 $\Xi_D \in C(\mathcal{Y} \otimes \mathcal{W}, \mathcal{Z})$ 使得
$$\Psi(Z) = \left(\Xi_D \left(\Phi \Xi_E \otimes \mathbb{1}_{L(\mathcal{W})}\right)\right)(Z \otimes \zeta) \tag{8.11}$$
（图8.1显示了满足此方程的通道 $\Psi$ 的示意图，其中 $Z \in L(\mathcal{Z})$。）当满足这种关系时，通道 $\Xi_E$ 被称为编码通道，$\Xi_D$ 被称为解码通道，而 $\zeta$ 被称为共享纠缠态，它有助于这种仿真。

除了前面定义所表示的修改外，纠缠辅助经典容量以类似的方式定义为普通经典容量。

**定义8.6 (通道的纠缠辅助经典容量).** 让 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，让 $\Phi \in C(\mathcal{X}, \mathcal{Y})$ 是一个通道。让 $\Gamma = \{0, 1\}$ 表示二进制字母表，让 $\mathcal{Z} = \mathbb{C}^\Gamma$，并且让 $\Delta \in C(\mathcal{Z})$ 表示相对于空间 $\mathcal{Z}$ 的完全退相干通道。

1. 对于通过 $\Phi$ 进行辅助纠缠的经典信息传输，一个值 $\alpha \ge 0$ 是一个可实现的速率，当且仅当 (i) $\alpha=0$，或者 (ii) $\alpha>0$ 并且对于每个正实数 $\epsilon>0$，以下条件对于除了有限多个正整数 $n$ 以外的所有正整数都成立：对于所有小于等于 $\alpha n$ 的正整数 $m$，通道 $\Phi^{\otimes n}$ 在纠缠辅助下模拟了一个 $m$ 量子比特的 $\epsilon$-近似通道。
2. $\Phi$ 的纠缠辅助经典容量，记为 $C_{\text{E}}(\Phi)$，被定义为通过 $\Phi$ 进行纠缠辅助经典信息传输的所有可实现速率的上确界。

通过证明命题 8.4 使用的相同论证，可以得到以下简单命题的成立。

**命题 8.7.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道，$k$ 为正整数。则有 $C_{\text{E}}(\Phi^{\otimes k}) = k C_{\text{E}}(\Phi)$。

## 通道的霍列沃容量

假设 $\mathcal{X}$ 是一个复欧几里得空间，$\Sigma$ 是一个字母表，$p \in \mathcal{P}(\Sigma)$ 是一个概率向量，$\{\rho_a : a \in \Sigma\} \subseteq \text{D}(\mathcal{X})$ 是一个状态集合。集合 $\eta : \Sigma \to \text{Pos}(\mathcal{X})$ 给定为
$$\eta(a) = p(a)\rho_a \tag{8.12}$$
对于每个 $a \in \Sigma$，其霍列沃信息 $\chi(\eta)$ 定义为
$$\chi(\eta) = \text{H}\left(\sum_{a \in \Sigma} p(a)\rho_a\right) - \sum_{a \in \Sigma} p(a)\text{H}(\rho_a). \tag{8.13}$$

基于这个数量，可以按照下面定义 8.8 的方式定义信道的霍列沃容量。这个定义将使用以下符号：对于任何集合 $\eta : \Sigma \to \text{Pos}(\mathcal{X})$ 和任何信道 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$，定义集合 $\Phi(\eta) : \Sigma \to \text{Pos}(\mathcal{Y})$ 如下
$$(\Phi(\eta))(a) = \Phi(\eta(a)) \tag{8.14}$$
对于每个 $a \in \Sigma$。也就是说，$\Phi(\eta)$ 是通过最自然的方式对集合 $\eta$ 进行 $\Phi$ 的评估得到的集合。

**定义 8.8.** 设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 是一个信道，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。信道 $\Phi$ 的霍列沃容量定义如下
$$\chi(\Phi) = \sup_{\eta} \chi(\Phi(\eta)), \tag{8.15}$$
其中最大值是在所有字母表 $\Sigma$ 和一个形式为 $\eta: \Sigma \to \mathrm{Pos}(\mathcal{X})$ 的集合的选择中取得的。

在不降低给定通道定义的值的情况下，可以对定义 8.8 中的最大值 (8.15) 进行两个限制。第一个限制是最大值可以替换为所有形式为 $\eta: \Sigma \to \mathrm{Pos}(\mathcal{X})$ 的集合的最大值，其中 $\Sigma$ 是一个大小为 $|\Sigma| = \dim(\mathcal{X})^2$ 的字母表 (8.16)。第二个限制是可以将注意力限制在每个 $a \in \Sigma$ 的 $\eta(a)$ 的秩 $\mathrm{rank}(\eta(a)) \leq 1$ 的集合 $\eta$ 上。以下命题将在证明中使用。

**命题 8.9.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道，设 $\Sigma$ 为一个字母表，设 $\eta: \Sigma \to \mathrm{Pos}(\mathcal{X})$ 为一个集合。存在一个字母表 $\Gamma$ 和一个集合 $\tau: \Gamma \to \mathrm{Pos}(\mathcal{X})$ 使得：
1. 对于每个 $b \in \Gamma$，有 $\mathrm{rank}(\tau(b)) \leq 1$；
2. $\chi(\Phi(\eta)) \leq \chi(\Phi(\tau))$。

**证明：** 假设 $\Delta$ 是使得 $\mathcal{X} = \mathbb{C}^\Delta$ 的字母表，并且设
$$\eta(a) = \sum_{c \in \Delta} \lambda_{a,c} x_{a,c} x_{a,c}^* \tag{8.17}$$
对于每个 $a \in \Sigma$，$\eta(a)$ 的谱分解为 $\lambda_{a, c}$。命题的要求对于集合 $\tau: \Sigma \times \Delta \to \mathrm{Pos}(\mathcal{X})$ 成立，该集合定义为
$$\tau(a,c) = \lambda_{a,c} x_{a,c} x_{a,c}^* \tag{8.18}$$
对于每个 $(a, c) \in \Sigma \times \Delta$。很明显第一个属性成立，所以需要验证第二个。

定义 $\mathcal{Z} = \mathbb{C}^\Sigma$ 和 $\mathcal{W} = \mathbb{C}^\Delta$，并考虑三个寄存器 $\mathsf{Y}, \mathsf{Z},$ 和 $\mathsf{W}$ 分别对应于空间 $\mathcal{Y}, \mathcal{Z},$ 和 $\mathcal{W}$。对于密度算子 $\rho \in \mathrm{D}(\mathcal{Y} \otimes \mathcal{Z} \otimes \mathcal{W})$ 的定义为
$$\rho = \sum_{(a,c) \in \Sigma \times \Delta} \lambda_{a,c} \Phi\left(x_{a,c} x_{a,c}^*\right) \otimes E_{a,a} \otimes E_{c,c}, \tag{8.19}$$
有一个结论是以下两个等式成立：
$$
\begin{aligned}
\chi(\Phi(\tau)) &= \mathrm{D}\left(\rho[Y, Z, W] \| \rho[Y] \otimes \rho[Z, W]\right) \\
\chi(\Phi(\eta)) &= \mathrm{D}\left(\rho[Y, Z] \| \rho[Y] \otimes \rho[Z]\right)
\end{aligned} \tag{8.20}
$$
由于量子相对熵函数在部分追踪下的单调性（这是定理 5.38 的一个特例），不等式 $\chi(\Phi(\eta)) \leq \chi(\Phi(\tau))$ 成立。 $\square$

**定理 8.10.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道，$\Sigma$ 为一个大小为 $|\Sigma| = \mathrm{dim}(\mathcal{X})^2$ 的字母表。存在一个概率分布 $\eta : \Sigma \to \mathrm{Pos}(\mathcal{X})$，使得
$$\chi(\Phi(\eta)) = \chi(\Phi). \tag{8.21}$$
此外，对于每个 $a \in \Sigma$，可以假设 $\mathrm{rank}(\eta(a)) \leq 1$。

**证明：** 考虑一个任意形式的集合 $\tau : \Gamma \to \mathrm{Pos}(\mathcal{X})$，其中 $\Gamma$ 是任意字母表，并且
$$\sigma = \sum_{a \in \Gamma} \tau(a) \tag{8.22}$$
表示集合 $\tau$ 的平均状态。根据命题 2.52，存在一个字母表 $\Delta$，一个概率向量 $p \in \mathcal{P}(\Delta)$，以及一组集合 $\{\tau_b : b \in \Delta\}$，满足以下形式的约束条件 $\tau_b : \Gamma \to \mathrm{Pos}(\mathcal{X})$，
$$\sum_{a \in \Gamma} \tau_b(a) = \sigma \tag{8.23}$$
并且具有以下性质
$$|\{a \in \Gamma : \tau_b(a) \neq 0\}| \leq \mathrm{dim}(\mathcal{X})^2, \tag{8.24}$$
因此 $\tau$ 可以表示为凸组合
$$\tau = \sum_{b \in \Delta} p(b) \tau_b. \tag{8.25}$$
根据命题 5.51，可以得出
$$\chi(\Phi(\tau)) \leq \sum_{b \in \Delta} p(b) \chi(\Phi(\tau_b)), \tag{8.26}$$
因此至少存在一个符号 $b \in \Delta$，满足 $p(b) > 0$ 和
$$\chi(\Phi(\tau)) \leq \chi(\Phi(\tau_b)). \tag{8.27}$$

固定任意选择的 $b \in \Delta$，并且让
$$\Gamma_0 = \{a \in \Gamma : \tau_b(a) \neq 0\}. \tag{8.28}$$
对于任意选择的一对一映射 $f : \Gamma_0 \to \Sigma$，可以得到一个集合 $\eta : \Sigma \to \text{Pos}(\mathcal{X})$，使得
$$\chi(\Phi(\eta)) \geq \chi(\Phi(\tau)) \tag{8.29}$$
通过设置 $\eta(f(a)) = \tau_b(a)$ 对于每个 $a \in \Gamma_0$ 和 $\eta(c) = 0$ 对于 $c \notin f(\Gamma_0)$。

因为刚刚提出的论证对于任意选择的集合 $\tau$ 都成立，所以可以得出
$$\chi(\Phi) = \sup_{\eta} \chi(\Phi(\eta)), \tag{8.30}$$
其中最大值是在所有形式为 $\eta : \Sigma \to \text{Pos}(\mathcal{X})$ 的集合上取得的。由于所有这样的集合是紧致的，必然存在一个具有相同形式的集合，使得等式 (8.21) 成立。

对于每个 $a \in \Sigma$，可以首先使用命题 8.9 将给定的集合 $\tau$ 替换为满足约束条件 $\text{rank}(\tau(a)) \leq 1$ 的集合，然后继续上述论证。这导致了一个集合 $\eta : \Sigma \to \text{Pos}(\mathcal{X})$，对于每个 $a \in \Sigma$，满足 $\text{rank}(\eta(a)) \leq 1$，并且满足 (8.21)，从而完成了证明。 $\square$

## 通道的纠缠辅助霍利沃容量

与纠缠辅助经典容量类似，该容量在发送方和接收方最初共享一个选择的纠缠态的情况下，反映了经典容量的定义，可以定义通道的纠缠辅助霍利沃容量。在形式化这个概念时，以下定义是有帮助的。

**定义 8.11.** 让 $\Sigma$ 是一个字母表，让 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，让 $\eta : \Sigma \to \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 是一个集合，让
$$\rho = \sum_{a \in \Sigma} \eta(a) \tag{8.31}$$
表示 $\eta$ 的平均状态。如果 $\eta$ 相对于 $\mathcal{Y}$ 是恒定的，那么当且仅当存在一个概率向量 $p \in \mathcal{P}(\Sigma)$ 使得
$$\text{Tr}_{\mathcal{X}}(\eta(a)) = p(a) \text{Tr}_{\mathcal{X}}(\rho) \tag{8.32}$$
对于每个 $a \in \Sigma$。

对于给定的复欧几里得空间，集合恒定的一个简单操作特征由以下命题给出。本质上，它表明这种集合是通过将随机选择的信道应用于一个固定的双部分态而获得的。

**命题 8.12.** 让 $\Sigma$ 是一个字母表，让 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，让 $\eta: \Sigma \to \text{Pos}(\mathcal{X} \otimes \mathcal{Y})$ 是一个集合。以下三个陈述是等价的：
1. 集合 $\eta$ 相对于 $\mathcal{Y}$ 是常数。
2. 存在一个复欧几里得空间 $\mathcal{Z}$，一个状态 $\sigma \in \text{D}(\mathcal{Z} \otimes \mathcal{Y})$，一个概率向量 $p \in \mathcal{P}(\Sigma)$，以及一个通道集合 $\{\Phi_a : a \in \Sigma\} \subseteq \text{C}(\mathcal{Z}, \mathcal{X})$，使得
$$\eta(a) = p(a) \left(\Phi_a \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(\sigma) \tag{8.33}$$
对于每个 $a \in \Sigma$。
3. 在额外假设 $\sigma = uu^*$ 的情况下，命题 2 成立，其中 $u \in \mathcal{Z} \otimes \mathcal{Y}$ 是一个单位向量。

**证明：** 第二个命题蕴含第一个是显然的，第三个命题显然蕴含第二个。因此，仍需证明第一个命题蕴含第三个命题。

假设 $\eta$ 相对于 $\mathcal{Y}$ 是常数，用 $\rho$ 表示集合 $\eta$ 的平均状态，如定义 8.11 所述，且
$$\tilde{\zeta} = \text{Tr}_{\mathcal{X}}(\rho). \tag{8.34}$$
设 $\mathcal{Z}$ 为一个具有维度 $\text{dim}(\mathcal{Z}) = \text{rank}(\tilde{\zeta})$ 的复欧几里得空间，并且设 $u \in \mathcal{Z} \otimes \mathcal{Y}$ 为一个纯化 $\tilde{\zeta}$ 的单位向量：
$$\text{Tr}_{\mathcal{Z}}(uu^*) = \tilde{\zeta}. \tag{8.35}$$
由于 $\eta$ 相对于 $\mathcal{Y}$ 是常数，因此有
$$p(a) \text{Tr}_{\mathcal{Z}}(uu^*) = \text{Tr}_{\mathcal{X}}(\eta(a)) \tag{8.36}$$
对于每个 $\Sigma$ 中的 $a$。根据命题 2.29，可以得出存在一个通道 $\Phi_a \in \mathrm{C}(\mathcal{Z}, \mathcal{X})$ 使得
$$\eta(a)=p(a)\left(\Phi_a \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)\left(u u^*\right) \tag{8.37}$$
对于每个 $\Sigma$ 中的 $a$。令 $\sigma=u u^*$ 完成证明。 $\square$

**定义 8.13.** 设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。定义 $\Phi$ 的纠缠辅助 Holevo 容量为
$$\chi_E(\Phi)=\sup _\eta \chi\left(\left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{W})}\right)(\eta)\right) \tag{8.38}$$
其中上限是在所有字母选择 $\Sigma$、复数欧几里得空间 $\mathcal{W}$ 和关于 $\mathcal{W}$ 的常数集合 $\eta: \Sigma \rightarrow \operatorname{Pos}(\mathcal{X} \otimes \mathcal{W})$ 上取的。

在下面的第 8.1.3 节中讨论了纠缠辅助的经典容量和纠缠辅助的霍列沃容量之间的关系。在这个背景下，对于一个与 $\mathcal{W}$ 相关的给定集合，由命题 8.12 暗示的固定的二分态代表了发送方和接收方之间共享的（可能是纠缠的）态。

## 相干信息

在本小节中，与给定信道相关的最终量，即相干信息，将被定义。

**定义 8.14.** 设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道，$\sigma \in \mathrm{D}(\mathcal{X})$ 为一个状态，其中 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间。通过 $\Phi$ 的 $\sigma$ 的相干信息定义为
$$I_{\mathrm{c}}(\sigma ; \Phi)=\mathrm{H}(\Phi(\sigma))-\mathrm{H}\left(\left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{X})}\right)\left(\text{vec}(\sqrt{\sigma}) \text{vec}(\sqrt{\sigma})^*\right)\right) . \tag{8.39}$$
通过 $\Phi$ 的最大相干信息定义为
$$I_{\mathrm{c}}(\Phi)=\max _{\sigma \in \mathrm{D}(\mathcal{X})} I_{\mathrm{c}}(\sigma ; \Phi) . \tag{8.40}$$

一般来说，状态 $\sigma$ 通过通道 $\Phi$ 的相干信息量化了在 $\Phi$ 作用于纯化后存在的相关性。的 $\sigma$。该定义隐含地将纯化取为 $\text{vec}(\sqrt{\sigma})$，以简化和具体化，但任何其他纯化都会得到相同的量。

考虑状态
$$\rho = (\Phi \otimes \mathbb{1}_{L(\mathcal{X})}) \left( \text{vec}(\sqrt{\sigma}) \text{vec}(\sqrt{\sigma})^* \right) \in D(\mathcal{Y} \otimes \mathcal{X}) \quad (8.41)$$
对应于上述建议的空间 $\mathcal{Y}$ 和 $\mathcal{X}$。一个对寄存器对 $(\mathcal{Y}, \mathcal{X})$ 的描述中，一个重要的结论是相干信息 $I_c$ 通过 $\Phi$ 对 $\sigma$ 的传输，相干信息等于 $H(\mathcal{Y}) - H(\mathcal{Y}, \mathcal{X})$。因此，相互信息 $H(\mathcal{Y} : \mathcal{X})$ 的关系为
$$H(\mathcal{Y} : \mathcal{X}) = I_c(\sigma; \Phi) + H(\sigma). \quad (8.42)$$
虽然相干信息与信道容量的概念之间的关系并不立即清楚，但在本章后面将证明这个量在关于纠缠辅助的经典容量和量子容量（在8.2节中将定义）方面具有根本重要性。

以下命题建立了一个直观的事实，即将信道的输出馈入第二个信道不会增加相对于给定状态的第一个信道的相干信息。

## 命题 8.15
设 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间，设 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 和 $\Psi \in \text{C}(\mathcal{Y}, \mathcal{Z})$ 为通道，设 $\sigma \in D(\mathcal{X})$ 为状态。则有
$$I_c(\sigma; \Psi\Phi) \le I_c(\sigma; \Phi). \quad (8.43)$$

**证明**：选择复欧几里得空间 $\mathcal{W}$ 和 $\mathcal{V}$，以及等距映射 $A \in \text{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{W})$ 和 $B \in \text{U}(\mathcal{Y}, \mathcal{Z} \otimes \mathcal{V})$，从而得到 Stinespring 表示的 $\Phi$ 和 $\Psi$：
$$\Phi(X) = \text{Tr}_W(AXA^*) \text{ 和 } \Psi(Y) = \text{Tr}_V(BYB^*) \quad (8.44)$$
对于所有 $X \in L(\mathcal{X})$ 和 $Y \in L(\mathcal{Y})$。定义一个单位向量 $u \in \mathcal{Z} \otimes \mathcal{V} \otimes \mathcal{W} \otimes \mathcal{X}$ 为
$$u = (B \otimes \mathbb{1}_W \otimes \mathbb{1}_X)(A \otimes \mathbb{1}_X) \text{vec}(\sqrt{\sigma}). \quad (8.45)$$
现在，考虑四个寄存器 $Z, V, W$ 和 $X$，分别对应于空间 $\mathcal{Z, V, W}$ 和 $\mathcal{X}$。假设复合寄存器 $(Z, V, W, X)$ 处于纯态 $uu^*$，有以下表达式：
$$\begin{aligned} I_c(\sigma; \Phi) &= H(Z, V) - H(Z, V, X), \\ I_c(\sigma; \Psi\Phi) &= H(Z) - H(Z, X). \end{aligned} \quad (8.46)$$
该命题由冯·诺依曼熵的强次可加性（定理5.39）得出。$\square$

在本章中，涉及相干信息的一些证明中，方便引用互补通道的概念。该概念定义如下。

## 定义 8.16
对于某些复欧几里得空间 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$，设 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 和 $\Psi \in \text{C}(\mathcal{X}, \mathcal{Z})$。称 $\Phi$ 和 $\Psi$ 是互补的通道，当且仅当存在一个等距变换 $A \in \text{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$，满足以下条件：
$$\Phi(X) = \text{Tr}_{\mathcal{Z}}(AXA^*) \text{ 且 } \Psi(X) = \text{Tr}_{\mathcal{Y}}(AXA^*) \quad (8.47)$$
对于每个 $X \in L(\mathcal{X})$。

根据推论2.27，对于每个通道 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$，必须存在一个复欧几里得空间 $\mathcal{Z}$ 和一个通道 $\Psi \in \text{C}(\mathcal{X}, \mathcal{Z})$ 是 $\Phi$ 的补充；这样的通道 $\Psi$ 可以从任意选择的 $\Phi$ 的 Stinespring 表示中获得。

## 命题 8.17
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 是一个通道，$\sigma \in D(\mathcal{X})$ 是一个密度算子。如果 $\mathcal{Z}$ 是一个复欧几里得空间且 $\Psi \in \text{C}(\mathcal{X}, \mathcal{Z})$ 是 $\Phi$ 的补充通道，则
$$I_c(\sigma; \Phi) = H(\Phi(\sigma)) - H(\Psi(\sigma)). \quad (8.48)$$

**证明**：在假设 $\Psi \in \text{C}(\mathcal{X}, \mathcal{Z})$ 是 $\Phi$ 的补集的情况下，必然存在一个等距映射 $A \in \text{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$，使得方程式 (8.47) 对于每个 $X \in L(\mathcal{X})$ 都成立。让 $X, Y$ 和 $Z$ 分别对应于空间 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 的寄存器，定义一个单位向量 $u \in \mathcal{Y} \otimes \mathcal{Z} \otimes \mathcal{X}$ 为
$$u = \left(A \otimes \mathbb{1}_{L(\mathcal{X})}\right) \text{vec}(\sqrt{\sigma}) \quad (8.49)$$
并考虑复合寄存器 $(Y, Z, X)$。关于这个复合寄存器的纯态 $uu^*$，有 $H(Z) = H(Y, X)$，因此
$$H\left(\left(\Phi \otimes \mathbb{1}_{L(\mathcal{X})}\right)\left(\text{vec}(\sqrt{\sigma})\text{vec}(\sqrt{\sigma})^*\right)\right) = H(\Psi(\sigma)), \quad (8.50)$$
由此命题得出。$\square$

### 8.1.2 Holevo-Schumacher-Westmoreland 定理

本节陈述并证明了 Holevo-Schumacher-Westmoreland 定理，该定理建立了量子通道的经典容量不低于其 Holevo 容量，并且通过对 Holevo 容量的正则化，可以得到经典容量的表征。

在陈述和证明 Holevo-Schumacher-Westmoreland 定理之前，将介绍一种经典到量子乘积态通道编码的概念，以及用于分析这些编码的一些数学结果。

#### 经典到量子乘积态通道编码

在研究量子通道的经典容量时，考虑使用固定的量子态集合对经典信息进行编码是有益的。当将这个任务与给定通道的经典容量的概念联系起来时，必须建立该特定通道与用于编码经典信息的态之间的联系，但从孤立地研究将经典信息编码为量子态的任务开始是合理的。

在接下来的讨论中，$\Gamma = \{0, 1\}$ 将表示二进制字母表，而
$$\{\sigma_a : a \in \Sigma\} \subseteq D(\mathcal{X}) \quad (8.51)$$
将表示一个固定的状态集合，对于 $\mathcal{X}$ 是一个复欧几里得空间，$\Sigma$ 是一个字母表。$^1$ 要考虑的情况是，二进制字符串（表示经典信息）将被编码为从集合 (8.51) 中选择的量子态的张量积，以便每个二进制字符串可以以高概率从其编码中恢复出来。

更加精确地说，假设已经选择了正整数 $n$ 和 $m$，并且每个长度为 $m$ 的二进制字符串 $b_1 \dots b_m \in \Gamma^m$ 将被编码为具有以下形式的乘积态
$$\sigma_{a_1} \otimes \dots \otimes \sigma_{a_n} \in D(\mathcal{X}^{\otimes n}) \quad (8.52)$$
对于某个字符串选择 $a_1 \dots a_n \in \Sigma^n$。也就是说，选择一个函数 $f: \Gamma^m \rightarrow \Sigma^n$，并且每个字符串 $b_1 \dots b_m \in \Gamma^m$ 都要被状态 (8.52) 编码为 $a_1 \dots a_n = f(b_1 \dots b_m)$。在讨论这种类型的编码时，使用简写符号很方便：
$$\sigma_{a_1 \dots a_n} = \sigma_{a_1} \otimes \dots \otimes \sigma_{a_n} \quad (8.53)$$
对于每个字符串 $a_1 \dots a_n \in \Sigma^n$，根据这个符号，有
$$\sigma_{f(b_1 \dots b_m)} \in D(\mathcal{X}^{\otimes n}) \quad (8.54)$$
表示编码了字符串 $b_1 \dots b_m \in \Gamma^m$ 的状态。

通过测量，可以希望从给定的二进制字符串的编码中恢复（或解码）该字符串。这样的测量采用形式 $\mu: \Gamma^m \rightarrow \text{Pos}(\mathcal{X}^{\otimes n})$，并且成功地以一定概率从其编码中恢复一个特定的字符串 $b_1 \dots b_m$：
$$\langle \mu(b_1 \dots b_m), \sigma_{f(b_1 \dots b_m)} \rangle \quad (8.55)$$
作为一般准则，通常对于编码方案感兴趣的是成功解码的概率接近 1 且比率 $m/n$（表示经典信息有效传输的速率）尽可能大。以下定义总结了这些概念。

## 定义 8.18
设 $\mathcal{X}$ 为复欧几里得空间，设 $\Sigma$ 为字母表，设
$$\{\sigma_a: a \in \Sigma\} \subseteq D(\mathcal{X}) \quad (8.56)$$
为状态的集合，设 $\Gamma=\{0,1\}$ 表示二进制字母表，设 $n$ 和 $m$ 为正整数。对于状态集合 (8.56)，一个经典到量子的乘积态信道编码是一个由函数和测量组成的二元组 $(f, \mu)$，其中
$$f: \Gamma^m \rightarrow \Sigma^n \quad \text{和} \quad \mu: \Gamma^m \rightarrow \text{Pos}(\mathcal{X}^{\otimes n}) \quad (8.57)$$
这种编码的速率等于 $m/n$ 的比值，并且该编码的误差被 $\delta$ 所限制：
$$\langle \mu(b_1 \dots b_m), \sigma_{f(b_1 \dots b_m)} \rangle > 1 - \delta \quad (8.58)$$
对于每个字符串 $b_1 \dots b_m \in \Gamma^m$。

**注 8.19**：在这个定义中，术语“信道编码”用来区分这种编码与源编码的类型（如第 5 章所讨论的）。这两个概念在某种意义上是互补的。信道编码表示将信息编码成具有一定程度的噪声或随机性的状态，而源编码表示将由嘈杂或随机源产生的信息编码成任意选择的状态的情况。

很明显，某些集合 $\{\sigma_{a} : a \in \Sigma\}$ 更适合构建经典到量子乘积态信道编码，假设希望最大化该编码的速率并最小化错误概率。在大部分情况下，接下来的分析将集中在已经固定了一组状态的情况下，并且人们对于这个特定集合在经典到量子乘积态信道编码方面的能力感兴趣。

### 态集合的典型性

“典型性”的概念对于本章中多个定理的证明至关重要，包括关于具有特定速率和误差界限的经典到量子乘积态信道编码存在性的基本定理。

在 5.3.1 节中引入了典型性的标准定义，但在信道编码的背景下，我们需要将这个定义推广到态集合上。下面的定义是讨论这个概念的起点，提供了联合概率分布的典型性概念。

## 定义 8.20
让 $\Sigma$ 和 $\Gamma$ 为字母表，让 $p \in \mathcal{P}(\Sigma \times \Gamma)$ 为概率向量，让 $q \in \mathcal{P}(\Sigma)$ 为边缘概率向量，定义为
$$q(a) = \sum_{b \in \Gamma} p(a,b) \quad (8.59)$$
对于每个 $a \in \Sigma$。对于每个正实数选择 $\epsilon > 0$，正整数 $n$，和字符串 $a_1 \dots a_n \in \Sigma^n$ 满足 $q(a_1) \dots q(a_n) > 0$，一个字符串 $b_1 \dots b_n \in \Gamma^n$ 在给定 $a_1 \dots a_n \in \Sigma^n$ 的条件下被称为 $\epsilon$-典型，当且仅当
$$2^{-n(H(p)-H(q)+\epsilon)} < \frac{p(a_1,b_1)\dots p(a_n,b_n)}{q(a_1)\dots q(a_n)} < 2^{-n(H(p)-H(q)-\epsilon)}. \quad (8.60)$$
记 $K_{a_1\dots a_n,\epsilon}(p)$ 表示所有这样的字符串 $b_1 \dots b_n \in \Gamma^n$ 的集合。当一个联合概率向量 $p \in \mathcal{P}(\Sigma \times \Gamma)$ 被固定，或者可以安全地被视为隐含的时候，记号 $K_{a_{1\dots n}, \epsilon}$ 可以用来代替 $K_{a_1\dots a_n, \epsilon}(p)$。定义 $K_{a_1\dots a_n, \epsilon}(p) = \varnothing$ 对于任何满足 $q(a_1) \dots q(a_n) = 0$ 的字符串 $a_1 \dots a_n \in \Sigma^n$。

直观地说，如果选择字符串 $a_1 \dots a_n \in \Sigma^n$ 和 $b_1 \dots b_n \in \Gamma^n$ 是通过独立随机地选择对 $(a_1, b_1), \dots, (a_n, b_n)$（根据概率向量 $p \in \mathcal{P}(\Sigma \times \Gamma)$），那么合理地期望 $b_1 \dots b_n$ 将包含在 $K_{a_1 \dots a_n, \epsilon}(p)$ 中，随着 $n$ 变大，这一事件的概率趋于 1。这个事实是通过以下命题建立的，基于大数定律（定理 1.19）——方法基本上与在第 5.3.1 节中讨论的标准典型性定义相关的事实（命题 5.45）是相同的。

## 命题 8.21
设 $\Sigma$ 和 $\Gamma$ 为字母表，设 $p \in \mathcal{P}(\Sigma \times \Gamma)$ 为概率向量，设 $q \in \mathcal{P}(\Sigma)$ 为边缘概率向量定义为
$$q(a) = \sum_{b \in \Gamma} p(a, b) \quad (8.61)$$
对于每个 $a \in \Sigma$。对于每个 $\epsilon > 0$ 成立
$$\lim_{n \to \infty} \sum_{a_1 \dots a_n \in \Sigma^n} \sum_{b_1 \dots b_n \in K_{a_1 \dots a_n, \epsilon}} p(a_1, b_1) \dots p(a_n, b_n) = 1. \quad (8.62)$$

**证明**：设 $n$ 为正整数，设 $X_1, \dots, X_n$ 为独立同分布的随机变量，定义为
$$X_k(a, b) = -\log(p(a, b)) + \log(q(a)) \quad (8.63)$$
对于每一对 $(a, b) \in \Sigma \times \Gamma$，并且相对于 $p$ 分布。这些随机变量的期望值 $\alpha = E[X_k]$ 是由 $\alpha = H(p) - H(q)$ 给出的，并且进一步有：
$$\text{概率}\left( \left| \frac{X_1 + \dots + X_n}{n} - \alpha \right| < \epsilon \right) = \sum_{a_1 \dots a_n \in \Sigma^n} \sum_{b_1 \dots b_n \in K_{a_1 \dots a_n, \epsilon}} p(a_1, b_1) \dots p(a_n, b_n). \quad (8.64)$$
因此，命题的结论可以从大数定律（定理 1.19）得出。$\square$

下一个命题对它类似于标准定义下的命题5.46。

### 命题8.22
让 $\Sigma$ 和 $\Gamma$ 为字母表，让 $p \in \mathcal{P}(\Sigma \times \Gamma)$ 为概率向量，让 $q \in \mathcal{P}(\Sigma)$ 为边际概率向量，定义如下：

$$q(a) = \sum_{b \in \Gamma} p(a, b) \eqno(8.65)$$

对于每个 $a \in \Sigma$。对于每个正整数 $n$ 和每个正实数 $\varepsilon > 0$，它成立：

$$\sum_{a_1 \dots a_n \in \Sigma^n} q(a_1) \dots q(a_n) |K_{a_1 \dots a_n, \epsilon}| < 2^{n(\mathrm{H}(p)-\mathrm{H}(q)+\varepsilon)}. \eqno(8.66)$$

**证明**。对于每个字符串 $a_1 \dots a_n \in \Sigma^n$ satisfying $q(a_1) \dots q(a_n) > 0$ 和每个字符串 $b_1 \dots b_n \in K_{a_1 \dots a_n, \epsilon}$，有

$$2^{-n(\mathrm{H}(p)-\mathrm{H}(q)+\varepsilon)} < \frac{p(a_1, b_1) \dots p(a_n, b_n)}{q(a_1) \dots q(a_n)}, \eqno(8.67)$$

因此

$$\begin{aligned} &2^{-n(\mathrm{H}(p)-\mathrm{H}(q)+\varepsilon)} \sum_{a_1 \dots a_n \in \Sigma^n} q(a_1) \dots q(a_n) |K_{a_1 \dots a_n, \epsilon}| \\ &< \sum_{a_1 \dots a_n \in \Sigma^n} \sum_{b_1 \dots b_n \in K_{a_1 \dots a_n, \epsilon}} p(a_1, b_1) \dots p(a_n, b_n) \le 1, \end{aligned} \eqno(8.68)$$

由此命题得出。 $\square$

典型性的概念对于由定义8.20建立的联合概率分布可以以相当直接的方式扩展到量子态的集合中，使用集合中态的谱分解。

### 定义8.23
设 $\mathcal{X}$ 为复欧几里得空间，设 $\Sigma$ 为字母表，设 $\eta : \Sigma \to \mathrm{Pos}(\mathcal{X})$ 为一个态的集合，设 $\Gamma$ 为一个字母表，使得 $|\Gamma| = \mathcal{X}$ 的维度。根据谱定理（如推论1.4所述），可以写成

$$\eta(a) = \sum_{b \in \Gamma} p(a, b) u_{a,b} u_{a,b}^* \eqno(8.69)$$

对于 $p \in \mathcal{P}(\Sigma \times \Gamma)$ 是一个概率向量，$\{u_{a,b} : b \in \Gamma\}$ 是 $\mathcal{X}$ 的正交基，对于每个 $a \in \Sigma$。关于集合 $\eta$，对于每个正实数 $\varepsilon > 0$，每个正整数 $n$，和每个字符串 $a_1 \cdots a_n \in \Sigma^n$，对于 $\mathcal{X}^{\otimes n}$ 的 $\varepsilon$-典型子空间的投影 $a_1 \cdots a_n$ 的定义为

$$\Lambda_{a_1 \cdots a_n, \varepsilon} = \sum_{b_1 \cdots b_n \in K_{a_1 \cdots a_n, \varepsilon}} u_{a_1, b_1} u_{a_1, b_1}^* \otimes \cdots \otimes u_{a_n, b_n} u_{a_n, b_n}^* \eqno(8.70)$$

**注8.24**。对于固定的字符串 $a_1 \cdots a_n \in \Sigma^n$，每个字符串 $b_1 \cdots b_n$ 在 $K_{a_1 \cdots a_n, \varepsilon}$ 中的包含关系由值的多重集合 $\{p(a_1, b_1), \dots, p(a_n, b_n)\}$ 唯一确定。因此，对于求和式(8.70)中每个秩一投影的包含关系也是如此。由此可知，投影 $\Lambda_{a_1 \cdots a_n, \varepsilon}$ 由定义8.23唯一确定，与谱分解(8.69)的具体选择无关。

与前两个命题类似的事实，对于集合而不是联合概率分布，可以直接得出。

### 命题8.25
设 $\Sigma$ 为一个字母表，$\mathcal{X}$ 为一个复欧几里得空间，$\eta : \Sigma \to \operatorname{Pos}(\mathcal{X})$ 为一个态集合。对于每个 $\varepsilon > 0$，有

$$\lim_{n \to \infty} \sum_{a_1 \cdots a_n \in \Sigma^n} \langle \Lambda_{a_1 \cdots a_n, \varepsilon}, \eta(a_1) \otimes \cdots \otimes \eta(a_n) \rangle = 1, \eqno(8.71)$$

其中，对于每个正整数 $n$ 和每个字符串 $a_1 \cdots a_n \in \Sigma^n$，$\Lambda_{a_1 \cdots a_n, \varepsilon}$ 是 $\mathcal{X}^{\otimes n}$ 的 $\varepsilon$-典型子空间上的投影，条件是 $a_1 \cdots a_n$ 关于 $\eta$ 的集合。此外，还有

$$\sum_{a_1 \cdots a_n \in \Sigma^n} \operatorname{Tr}(\eta(a_1)) \cdots \operatorname{Tr}(\eta(a_n)) \operatorname{Tr}(\Lambda_{a_1 \cdots a_n, \varepsilon}) < 2^{n(\beta + \varepsilon)} \eqno(8.72)$$

对于

$$\beta = \sum_{\substack{a \in \Sigma \\ \eta(a) \neq 0}} \operatorname{Tr}(\eta(a)) H\left(\frac{\eta(a)}{\operatorname{Tr}(\eta(a))}\right). \eqno(8.73)$$

**证明**。假设

$$\eta(a) = \sum_{b \in \Gamma} p(a, b) u_{a,b} u_{a,b}^* \eqno(8.74)$$

是 $\eta(a)$ 的谱分解，对于每个 $a \in \Sigma$，并定义 $q \in \mathcal{P}(\Sigma)$ 为 $q(a) = \sum_{b \in \Gamma} p(a,b)$ 对于每个 $a \in \Sigma$（这等价于 $q(a) = \text{Tr}(\eta(a))$ 对于每个 $a \in \Sigma$）。对于每个正整数 $n$，每个正实数 $\varepsilon > 0$，和每个字符串 $a_1 \cdots a_n \in \Sigma^n$，有

$$\begin{aligned} \langle \Lambda_{a_1 \cdots a_n, \varepsilon}, \eta(a_1) \otimes \cdots \otimes \eta(a_n) \rangle = \sum_{b_1 \cdots b_n \in K_{a_1 \cdots a_n, \varepsilon}} p(a_1, b_1) \cdots p(a_n, b_n), \end{aligned} \eqno(8.75)$$

而且

$$\beta = \text{H}(p) - \text{H}(q) \quad \text{and} \quad \text{Tr} \left( \Lambda_{a_1 \cdots a_n, \varepsilon} \right) = |K_{a_1 \cdots a_n, \varepsilon}|. \eqno(8.76)$$

因此，命题由命题8.21和8.22得出。 $\square$

## 一个有用的算子不等式

在分析经典到量子乘积态信道编码的性能时，使用下面的算子不等式作为引理8.28是有帮助的。这个不等式的证明将利用以下关于正半定算子的平方根的事实。

**引理8.26（平方根的算子单调性）**。设 $\mathcal{X}$ 为一个复欧几里得空间，$P, Q \in \text{Pos}(\mathcal{X})$ 为正半定算子。它成立

$$\sqrt{P} \leq \sqrt{P + Q}. \eqno(8.77)$$

**证明**。这个分块算子

$$\begin{pmatrix} P & \sqrt{P} \\ \sqrt{P} & \mathbb{1} \end{pmatrix} + \begin{pmatrix} Q & 0 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} P + Q & \sqrt{P} \\ \sqrt{P} & \mathbb{1} \end{pmatrix} \eqno(8.78)$$

是正半定的。由于 $[P + Q, \mathbb{1}] = 0$ 和 $\sqrt{P}$ 是厄米算子，根据引理5.31，可以得出

$$\sqrt{P} \leq \sqrt{P + Q}. \eqno(8.79)$$

如所需。 $\square$

**注8.27**。可以直接证明引理8.26，而不依赖于引理5.31，使用算子的谱性质，这也是证明该引理时使用的。

**引理8.28（Hayashi–Nagaoka）**。设 $P, Q \in \text{Pos}(\mathcal{X})$ 为正半定算子，其中 $\mathcal{X}$ 是复欧几里得空间，且 $P \le \mathbb{1}$。有

$$\mathbb{1} - \sqrt{(P+Q)^+} P \sqrt{(P+Q)^+} \le 2(\mathbb{1} - P) + 4Q. \eqno(8.80)$$

**证明**。对于任意选择的算子 $A$ 和 $B \in \text{L}(\mathcal{X})$，有

$$0 \le (A-B)(A-B)^* = AA^* + BB^* - (AB^* + BA^*), \eqno(8.81)$$

因此 $AB^* + BA^* \le AA^* + BB^*$。设定

$$A = X \sqrt{Q} \quad \text{和} \quad B = (\mathbb{1} - X) \sqrt{Q}, \eqno(8.82)$$

对于给定的算子 $X \in \text{L}(\mathcal{X})$，得到

$$XQ(\mathbb{1}-X)^* + (\mathbb{1}-X)QX^* \le XQX^* + (\mathbb{1}-X)Q(\mathbb{1}-X)^*, \eqno(8.83)$$

因此

$$\begin{aligned} Q &= XQX^* + XQ(\mathbb{1}-X)^* + (\mathbb{1}-X)QX^* + (\mathbb{1}-X)Q(\mathbb{1}-X)^* \\ &\le 2XQX^* + 2(\mathbb{1}-X)Q(\mathbb{1}-X)^*. \end{aligned} \eqno(8.84)$$

对于具体的选择 $X = \sqrt{P+Q}$，得到

$$Q \le 2\sqrt{P+Q} Q \sqrt{P+Q} + 2(\mathbb{1} - \sqrt{P+Q}) Q (\mathbb{1} - \sqrt{P+Q}), \eqno(8.85)$$

从观察到 $Q \le P+Q$ 可以得出

$$\begin{aligned} Q &\le 2\sqrt{P+Q} Q \sqrt{P+Q} + 2(\mathbb{1} - \sqrt{P+Q}) (P+Q) (\mathbb{1} - \sqrt{P+Q}) \\ &= \sqrt{P+Q}(2\mathbb{1} + 4Q - 4\sqrt{P+Q} + 2P)\sqrt{P+Q}. \end{aligned} \eqno(8.86)$$

利用 $P \le \mathbb{1}$ 和引理8.26，得到

$$P \le \sqrt{P} \le \sqrt{P+Q}, \eqno(8.87)$$

因此

$$Q \le \sqrt{P+Q} (2\mathbb{1} - 2P + 4Q) \sqrt{P+Q}. \eqno(8.88)$$

通过Moore-Penrose伪逆共轭两边不等式

$$\sqrt{(P+Q)^{+}} Q \sqrt{(P+Q)^{+}} \leq 2 \Pi_{\operatorname{im}(P+Q)}-2 \sqrt{(P+Q)^{+}} P \sqrt{(P+Q)^{+}} + 4 \sqrt{(P+Q)^{+}} Q \sqrt{(P+Q)^{+}}. \quad (8.89)$$

由此可得

$$\begin{aligned} \mathbb{1} & -\sqrt{(P+Q)^{+}} P \sqrt{(P+Q)^{+}} \\ & = \mathbb{1} - \Pi_{\operatorname{im}(P+Q)} + \Pi_{\operatorname{im}(P+Q)} - \sqrt{(P+Q)^{+}} P \sqrt{(P+Q)^{+}} \\ & \leq \mathbb{1} - \Pi_{\operatorname{im}(P+Q)} + 2(\Pi_{\operatorname{im}(P+Q)} - P) + 4Q \quad (8.90) \\ & \leq 2(\mathbb{1}-P)+4 Q, \end{aligned}$$

如所需。 $\square$

## 经典到量子产品态信道编码的存在性证明

回到经典到量子产品态信道编码的讨论中，假设字母表 $\Sigma$，复欧几里得空间 $\mathcal{X}$ 和一组状态已经确定：

$$\left\{\sigma_{a}: a \in \Sigma\right\} \subseteq \mathrm{D}(\mathcal{X}) \quad (8.91)$$

并且令 $\Gamma=\{0, 1\}$ 表示二进制字母表。对于任意选择的正实数 $\delta>0$ 和正整数 $m$ 和 $n$，无论是否存在一个经典到量子的乘积态通道编码 $(f, \mu)$ 采用以下形式：

$$f: \Gamma^{m} \rightarrow \Sigma^{n} \text{ 和 } \mu: \Gamma^{m} \rightarrow \operatorname{Pos}\left(\mathcal{X}^{\otimes n}\right) \quad (8.92)$$

并且误差受到 $\delta$ 的限制。

一般来说，从计算的角度来看，我们不可能期望做出这样的决定是可行的。然而，通过概率方法，可以证明存在相当好的经典到量子的乘积态通道编码：对于适当选择的 $n, m$ 和 $\delta$，随机选择一个函数 $f: \Gamma^{m} \rightarrow \Sigma^{n}$ 和一个精心选择的测量 $\mu: \Gamma^{m} \rightarrow \operatorname{Pos}\left(\mathcal{X}^{\otimes n}\right)$，以非零概率获得一个误差受 $\delta$ 限制的编码方案。下一个定理给出了关于参数 $n, m$ 和 $\delta$ 的精确陈述，通过这些参数，该方法证明了量子到经典乘积态通道编码的存在。

### 定理8.29
设 $\Sigma$ 为一个字母表，设 $\mathcal{X}$ 为一个复欧几里得空间，设

$$\{\sigma_a : a \in \Sigma\} \subseteq \text{D}(\mathcal{X}) \quad (8.93)$$

为一个状态集合，设 $\Gamma = \{0, 1\}$ 表示二进制字母表。同时设 $p \in \mathcal{P}(\Sigma)$ 为一个概率向量，设 $\eta : \Sigma \to \text{Pos}(\mathcal{X})$ 为定义为

$$\eta(a) = p(a)\sigma_a \quad (8.94)$$

对于每个 $a \in \Sigma$，设 $\alpha$ 为一个小于 $\chi(\eta)$ 的正实数，设 $\delta > 0$ 为一个正实数。对于除了有限多个正整数 $n$ 以外的所有正整数 $m \leq \alpha n$，存在一个函数 $f : \Gamma^m \to \Sigma^n$ 和一个测量 $\mu : \Gamma^m \to \text{Pos}(\mathcal{X}^{\otimes n})$ 使得

$$\langle \mu(b_1 \dots b_m), \sigma_{f(b_1 \dots b_m)} \rangle > 1 - \delta \quad (8.95)$$

对于每个 $b_1 \dots b_m \in \Gamma^m$。

**证明**。首先假设 $n$ 和 $m$ 是任意的正整数。如前所述，证明使用了概率方法：从特定的概率分布中选择一个随机函数 $g : \Gamma^{m+1} \to \Sigma^n$，为每个可能的选择定义一个解码测量 $\mu$，并分析对于配对 $(g, \mu)$ 的解码错误的预期概率。正如后面在证明中将要解释的那样，这个分析暗示了存在一个信道编码方案 $(f, \mu)$，其中 $f : \Gamma^m \to \Sigma^n$ 是从 $g$ 导出的，满足除有限多个 $n$ 和 $m \leq \alpha n$ 之外的所有要求定理。

从中选择 $g$ 的特定分布是一个每个独立输出符号根据概率向量 $p$ 独立选择的分布。等价地，对于根据所描述的分布进行随机选择的 $g$，有

$$\text{概率} \left( g(b_1 \dots b_{m+1}) = a_1 \dots a_n \right) = p(a_1) \dots p(a_n) \quad (8.96)$$

对于每个选择的 $b_1 \dots b_{m+1} \in \Gamma^{m+1}$ 和 $a_1 \dots a_n \in \Sigma^n$，而且在不同输入字符串的随机选择的 $g$ 的输出是不相关的。与给定的 $g$ 相关联的解码测量 $\mu$ 的具体规范不是随机选择的一个唯一的测量被定义对于每个 $g$ 以一种依赖于集合 $\eta$ 的方式。首先，让 $\epsilon > 0$ 是一个足够小的正实数，使得不等式

$$\alpha < \chi(\eta) - 3\epsilon \eqno(8.97)$$

成立。对于每个字符串 $a_1 \cdots a_n \in \Sigma^n$，让 $\Lambda_{a_1 \cdots a_n}$ 表示在给定集合 $\eta$ 的条件下，对 $\mathcal{X}^{\otimes n}$ 的 $\epsilon$-典型子空间的投影，并且让 $\Pi_n$ 表示对 $\mathcal{X}^{\otimes n}$ 的 $\epsilon$-典型子空间的投影与集合 $\eta$ 的平均态

$$\sigma = \sum_{a \in \Sigma} p(a) \sigma_a \eqno(8.98)$$

有关。（由于 $\epsilon$ 已经固定，$\Lambda_{a_1 \cdots a_n}$ 和 $\Pi_n$ 对 $\epsilon$ 的依赖没有明确写出，从而使方程稍微简洁一些。）

接下来，对于给定的 $g: \Gamma^{m+1} \to \Sigma^n$，定义

$$Q = \sum_{b_1 \cdots b_{m+1} \in \Gamma^{m+1}} \Pi_n \Lambda_{g(b_1 \cdots b_{m+1})} \Pi_n, \eqno(8.99)$$

对于每个二进制字符串 $b_1 \cdots b_{m+1} \in \Gamma^{m+1}$，定义

$$Q_{b_1 \cdots b_{m+1}} = \sqrt{Q^+} \Pi_n \Lambda_{g(b_1 \cdots b_{m+1})} \Pi_n \sqrt{Q^+}. \eqno(8.100)$$

每个算子 $Q_{b_1 \cdots b_{m+1}}$ 是半正定的，而且

$$\sum_{b_1 \cdots b_{m+1} \in \Gamma^{m+1}} Q_{b_1 \cdots b_{m+1}} = \Pi_{\text{im}(Q)}. \eqno(8.101)$$

最后，测量 $\mu : \Gamma^{m+1} \to \text{Pos}(\mathcal{X}^{\otimes n})$ 与 $g$ 相关联的定义为

$$\mu(b_1 \cdots b_{m+1}) = Q_{b_1 \cdots b_{m+1}} + \frac{1}{2^{m+1}} \left( \mathbb{1} - \Pi_{\text{im}(Q)} \right) \eqno(8.102)$$

对于每个 $b_1 \cdots b_{m+1} \in \Gamma^{m+1}$。对于每个选择的 $g$，测量 $\mu$ 与 $g$ 相关的概率在恢复字符串 $b_1 \cdots b_{m+1} \in \Gamma^{m+1}$ 时出错等于

$$\langle \mathbb{1} - \mu(b_1 \cdots b_{m+1}), \sigma_{g(b_1 \cdots b_{m+1})} \rangle. \eqno(8.103)$$

证明的下一阶段是对平均错误概率的下界的建立

$$\frac{1}{2^{m+1}} \sum_{b_{1} \cdots b_{m+1} \in \Gamma^{m+1}}\left\langle\mathbb{1}-\mu\left(b_{1} \cdots b_{m+1}\right), \sigma_{g\left(b_{1} \cdots b_{m+1}\right)}\right\rangle \quad(8.104)$$

对于均匀选择的字符串 $b_1 \cdots b_{m+1} \in \Gamma^{m+1}$。为了限制这个平均错误概率，可以首先观察引理 8.28 暗示了

$$1 - Q_{b_{1} \cdots b_{m+1}} \leq 2\left(\mathbb{1}-\Pi_{n} \Lambda_{g\left(b_{1} \cdots b_{m+1}\right)} \Pi_{n}\right)+4\left(Q-\Pi_{n} \Lambda_{g\left(b_{1} \cdots b_{m+1}\right)} \Pi_{n}\right) \quad(8.105)$$

对于固定选择的 $g$，恢复给定字符串 $b_1 \cdots b_{m+1}$ 的错误概率因此被上界限制

$$2\left\langle\mathbb{1}-\Pi_{n} \Lambda_{g\left(b_{1} \cdots b_{m+1}\right)} \Pi_{n}, \sigma_{g\left(b_{1} \cdots b_{m+1}\right)}\right\rangle + 4\left\langle Q-\Pi_{n} \Lambda_{g\left(b_{1} \cdots b_{m+1}\right)} \Pi_{n}, \sigma_{g\left(b_{1} \cdots b_{m+1}\right)}\right\rangle \quad(8.106)$$

在附加假设 $m \leq \alpha n$ 的情况下，这个表达式的期望值将被证明很小，当均匀选择 $b_1 \cdots b_{m+1} \in \Gamma^{m+1}$ 并且 $g$ 根据上述分布选择时。

首先考虑表达式 (8.106) 中的第一项。为了证明这个数量的期望值的上界，使用算子恒等式是方便的：

$$ABA=AB+BA-B+(\mathbb{1}-A) B(\mathbb{1}-A). \quad(8.107)$$

特别地，对于任意选择的字符串 $a_1 \cdots a_n \in \Sigma^n$，这个等式意味着

$$\begin{aligned} & \left\langle\Pi_{n} \Lambda_{a_{1} \cdots a_{n}} \Pi_{n}, \sigma_{a_{1} \cdots a_{n}}\right\rangle \\ & \quad=\left\langle\Pi_{n} \Lambda_{a_{1} \cdots a_{n}}, \sigma_{a_{1} \cdots a_{n}}\right\rangle+\left\langle\Lambda_{a_{1} \cdots a_{n}} \Pi_{n}, \sigma_{a_{1} \cdots a_{n}}\right\rangle-\left\langle\Lambda_{a_{1} \cdots a_{n}}, \sigma_{a_{1} \cdots a_{n}}\right\rangle \\ & \qquad+\left\langle\left(\mathbb{1}-\Pi_{n}\right) \Lambda_{a_{1} \cdots a_{n}}\left(\mathbb{1}-\Pi_{n}\right), \sigma_{a_{1} \cdots a_{n}}\right\rangle \\ & \quad \geq\left\langle\Pi_{n} \Lambda_{a_{1} \cdots a_{n}}, \sigma_{a_{1} \cdots a_{n}}\right\rangle+\left\langle\Lambda_{a_{1} \cdots a_{n}} \Pi_{n}, \sigma_{a_{1} \cdots a_{n}}\right\rangle-\left\langle\Lambda_{a_{1} \cdots a_{n}}, \sigma_{a_{1} \cdots a_{n}}\right\rangle \end{aligned} \quad(8.108)$$

由于 $\Lambda_{a_1 \cdots a_n}$ 是一个投影算子，并且与 $\sigma_{a_1 \cdots a_n}$ 交换，由此可知

$$\begin{aligned} & \left\langle\Pi_{n} \Lambda_{a_{1} \cdots a_{n}} \Pi_{n}, \sigma_{a_{1} \cdots a_{n}}\right\rangle \\ & \quad \geq\left\langle 2 \Pi_{n}-\mathbb{1}, \Lambda_{a_{1} \cdots a_{n}} \sigma_{a_{1} \cdots a_{n}}\right\rangle \\ & \quad=\left\langle 2 \Pi_{n}-\mathbb{1}, \sigma_{a_{1} \cdots a_{n}}\right\rangle+\left\langle\mathbb{1}-2 \Pi_{n},\left(\mathbb{1}-\Lambda_{a_{1} \cdots a_{n}}\right) \sigma_{a_{1} \cdots a_{n}}\right\rangle \\ & \quad \geq\left\langle 2 \Pi_{n}-\mathbb{1}, \sigma_{a_{1} \cdots a_{n}}\right\rangle-\left\langle\mathbb{1}-\Lambda_{a_{1} \cdots a_{n}}, \sigma_{a_{1} \cdots a_{n}}\right\rangle \\ & \quad=2\left\langle\Pi_{n}, \sigma_{a_{1} \cdots a_{n}}\right\rangle+\left\langle\Lambda_{a_{1} \cdots a_{n}}, \sigma_{a_{1} \cdots a_{n}}\right\rangle-2. \end{aligned} \quad(8.109)$$

对于所有选择的 $a_1 \cdots a_n \in \Sigma^n$ 的平均，每个 $a_k$ 都是根据概率向量 $p$ 独立选择的，有

$$\begin{aligned} \sum_{a_1 \cdots a_n \in \Sigma^n} & p(a_1) \cdots p(a_n) \langle \Pi_n \Lambda_{a_1 \cdots a_n} \Pi_n, \sigma_{a_1 \cdots a_n} \rangle \\ & \geq 2 \langle \Pi_n, \sigma^{\otimes n} \rangle + \sum_{a_1 \cdots a_n \in \Sigma^n} p(a_1) \cdots p(a_n) \langle \Lambda_{a_1 \cdots a_n}, \sigma_{a_1 \cdots a_n} \rangle - 2. \end{aligned} \quad (8.110)$$

在表达式 (8.110) 中，根据命题 5.45 和 8.21，当 $n$ 趋向于无穷大时，右侧趋近于 1，由此可得

$$\sum_{a_1 \cdots a_n \in \Sigma^n} p(a_1) \cdots p(a_n) \langle \mathbb{1} - \Pi_n \Lambda_{a_1 \cdots a_n} \Pi_n, \sigma_{a_1 \cdots a_n} \rangle < \frac{\delta}{8} \quad (8.111)$$

对于除了有限多个正整数选择 $n$ 之外的所有情况。对于任意满足不等式 (8.111) 的 $n$，并且对于随机选择的 $g: \Gamma^{m+1} \to \Sigma^n$，如上所述，期望值的表达式

$$2 \langle \mathbb{1} - \Pi_n \Lambda_{g(b_1 \cdots b_{m+1})} \Pi_n, \sigma_{g(b_1 \cdots b_{m+1})} \rangle \quad (8.112)$$

对于任意选择的 $b_1 \cdots b_{m+1}$，因此对于一个均匀选择的二进制字符串 $b_1 \cdots b_{m+1} \in \Gamma^{m+1}$，上述不等式的上界至多为 $\delta/4$。

接下来将考虑表达式 (8.106) 中的第二项。首先可以观察到

$$Q - \Pi_n \Lambda_{g(b_1 \cdots b_{m+1})} \Pi_n = \sum_{\substack{c_1 \cdots c_{m+1} \in \Gamma^{m+1} \\ c_1 \cdots c_{m+1} \neq b_1 \cdots b_{m+1}}} \Pi_n \Lambda_{g(c_1 \cdots c_{m+1})} \Pi_n, \quad (8.113)$$

以便

$$\begin{aligned} & \langle Q - \Pi_n \Lambda_{g(b_1 \cdots b_{m+1})} \Pi_n, \sigma_{g(b_1 \cdots b_{m+1})} \rangle \\ &= \sum_{\substack{c_1 \cdots c_{m+1} \in \Gamma^{m+1} \\ c_1 \cdots c_{m+1} \neq b_1 \cdots b_{m+1}}} \langle \Pi_n \Lambda_{g(c_1 \cdots c_{m+1})} \Pi_n, \sigma_{g(b_1 \cdots b_{m+1})} \rangle. \end{aligned} \quad (8.114)$$

函数 $g$ 在每个输入字符串上的值是根据概率向量 $p^{\otimes n}$ 独立选择的，因此当 $b_1 \cdots b_{m+1} \neq c_1 \cdots c_{m+1}$ 时，$g(b_1 \cdots b_{m+1})$ 和 $g(c_1 \cdots c_{m+1})$ 之间没有相关性。由此可得上述表达式的期望值为

$$(2^{m+1} - 1) \sum_{a_1 \cdots a_n \in \Sigma^n} p(a_1) \cdots p(a_n) \langle \Lambda_{a_1 \cdots a_n}, \Pi_n \sigma^{\otimes n} \Pi_n \rangle. \quad (8.115)$$

根据命题 8.25，它成立

$$\sum_{a_{1} \cdots a_{n} \in \Sigma^{n}} p(a_{1}) \cdots p(a_{n}) \operatorname{Tr}\left(\Lambda_{a_{1} \cdots a_{n}}\right) \leq 2^{n(\beta+\varepsilon)} \quad (8.116)$$

对于

$$\beta=\sum_{a \in \Sigma} p(a) \mathrm{H}\left(\sigma_{a}\right), \quad (8.117)$$

根据 $\Pi_{n}$ 的定义，有

$$\lambda_{1}\left(\Pi_{n} \sigma^{\otimes n} \Pi_{n}\right) \leq 2^{-n(\mathrm{H}(\sigma)-\varepsilon)} . \quad (8.118)$$

由此可得

$$(2^{m+1}-1) \sum_{a_{1} \cdots a_{n} \in \Sigma^{n}} p(a_{1}) \cdots p(a_{n})\left\langle\Lambda_{a_{1} \cdots a_{n}}, \Pi_{n} \sigma^{\otimes n} \Pi_{n}\right\rangle \leq 2^{m+1-n(\chi(\eta)-2 \varepsilon)}, \quad (8.119)$$

因此，在表达式 (8.106) 中，第二项的期望值被上界限制为

$$2^{m-n(\chi(\eta)-2 \varepsilon)+3} . \quad (8.120)$$

现在假设 $m \leq \alpha n$。对于根据之前指定的分布选择的 $g: \Gamma^{m+1} \to \Sigma^{n}$ 和均匀选择的 $b_{1} \cdots b_{m+1} \in \Gamma^{m+1}$，错误概率 (8.104) 的期望值至多为

$$\frac{\delta}{4}+2^{\alpha n-n(\chi(\eta)-2 \varepsilon)+3} \leq \frac{\delta}{4}+2^{-\varepsilon n+3} \quad (8.121)$$

对于除有限多个选择的 $n$ 之外的所有选择，如当足够大的 $n$ 满足

$$2^{-\varepsilon n}<\frac{\delta}{32} \quad (8.122)$$

时，错误概率 (8.104) 的期望值小于 $\delta / 2$。对于除有限多个选择的 $n$ 之外，因此必然存在至少一个函数 $g: \Gamma^{m+1} \to \Sigma^{n}$，使得与 $g$ 相关的测量 $\mu$ 满足

$$\frac{1}{2^{m+1}} \sum_{b_{1} \cdots b_{m+1} \in \Gamma^{m+1}}\left\langle\mathbb{1}-\mu\left(b_{1} \cdots b_{m+1}\right), \sigma_{g\left(b_{1} \cdots b_{m+1}\right)}\right\rangle<\frac{\delta}{2} . \quad (8.123)$$

最后，对于给定的选择 $n, m \leq \alpha n, g,$ 和 $\mu$, 使得不等式 (8.123) 成立，考虑集合

$$B = \left\{ b_1 \cdots b_{m+1} \in \Gamma^{m+1} : \left\langle \mathbb{1} - \mu(b_1 \cdots b_{m+1}), \sigma_{g(b_1 \cdots b_{m+1})} \right\rangle \ge \delta \right\} \quad (8.124)$$

即所有编码产生的字符串中，至少有 $\delta$ 的概率出现解码错误。有下式成立

$$\frac{\delta|B|}{2^{m+1}} < \frac{\delta}{2}, \quad (8.125)$$

因此 $|B| \le 2^m$。通过定义一个函数 $f : \Gamma^m \to \Sigma^n$, 其中 $f = gh$, 对于任意的一对一函数 $h : \Gamma^m \to \Gamma^{m+1} \setminus B$, 有

$$\left\langle \mu(b_1 \cdots b_m), \sigma_{f(b_1 \cdots b_m)} \right\rangle > 1 - \delta \quad (8.126)$$

对于每个选择的 $b_1 \cdots b_m \in \Gamma^m$, 证明完成。 $\square$

## Holevo-Schumacher-Westmoreland定理的陈述和证明

现在将陈述 Holevo-Schumacher-Westmoreland 定理，并通过定理 8.29 进行证明。

### 定理 8.30（Holevo-Schumacher-Westmoreland定理）
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道。它成立，$\Phi$ 的经典容量等于其正则化 Holevo 容量：

$$\text{C}(\Phi) = \lim_{n \to \infty} \left( \frac{\chi(\Phi^{\otimes n})}{n} \right). \quad (8.127)$$

证明。首先观察到不等式

$$\text{C}(\Phi) \ge \chi(\Phi) \quad (8.128)$$

来自定理 8.29。设 $\Sigma$ 为任意字母表，设

$$\{\rho_a : a \in \Sigma\} \subseteq \text{D}(\mathcal{X}) \quad (8.129)$$

为一组状态，设 $p \in \mathcal{P}(\Sigma)$ 为一个概率向量，并定义一个集合 $\eta : \Sigma \to \text{Pos}(\mathcal{X})$ 为

$$\eta(a) = p(a)\rho_a \quad (8.130)$$对于每个 $a \in \Sigma$，同时设置 $\mathcal{Z} = \mathbb{C}^{\Gamma}$ 为 $\Gamma = \{0, 1\}$ 的二进制字母表。由于 $\eta$ 是任意选择的集合，不等式 (8.128) 将证明每个小于 $\chi(\Phi(\eta))$ 的正实数都是通过 $\Phi$ 进行经典信息传输的可实现速率。

固定任意选择的 $\alpha > 0$ 满足
$$\alpha < \chi(\Phi(\eta)), \tag{8.131}$$

并定义 $\sigma_{a} = \Phi(\rho_{a})$ 对于每个 $a \in \Sigma$。根据定理 8.29，以下陈述成立：对于每个正实数 $\varepsilon > 0$，对于除有限个正整数选择外的所有选择的正整数 $n$，以及对于所有正整数 $m \le \alpha n$，存在一个经典到量子的乘积态信道编码 $(f, \mu)$ 用于集合的收集
$$\{\sigma_{a} : a \in \Sigma\} \subseteq \mathrm{D}(\mathcal{Y}) \tag{8.132}$$
对于每个长度为 $m$ 的二进制字符串，错误概率严格小于 $\varepsilon/2$。

考虑到这个事实，对于任意固定的正整数 $m$ 和 $m \le \alpha n$ 的选择，可以定义编码和解码信道
$$\Xi_{\mathrm{E}} \in \mathrm{C} \begin{pmatrix} \mathcal{Z}^{\otimes m}, \mathcal{X}^{\otimes n} \end{pmatrix} \quad \text{和} \quad \Xi_{\mathrm{D}} \in \mathrm{C} \begin{pmatrix} \mathcal{Y}^{\otimes n}, \mathcal{Z}^{\otimes m} \end{pmatrix} \tag{8.133}$$
如下：
$$\Xi_{\mathrm{E}}(Z) = \sum_{b_{1} \dots b_{m} \in \Gamma^{m}} \langle E_{b_{1} \dots b_{m}, b_{1} \dots b_{m}}, Z \rangle \rho_{f(b_{1} \dots b_{m})},$$
$$\Xi_{\mathrm{D}}(Y) = \sum_{b_{1} \dots b_{m} \in \Gamma^{m}} \langle \mu(b_{1} \dots b_{m}), Y \rangle E_{b_{1} \dots b_{m}, b_{1} \dots b_{m}}, \tag{8.134}$$
对于足够大的 $n$，有
$$\left\langle E_{b_{1} \dots b_{m}, b_{1} \dots b_{m}}, (\Xi_{\mathrm{D}} \Phi^{\otimes n} \Xi_{\mathrm{E}}) (E_{b_{1} \dots b_{m}, b_{1} \dots b_{m}}) \right\rangle > 1 - \frac{\varepsilon}{2} \tag{8.135}$$
对于每个 $b_{1} \dots b_{m} \in \Gamma^{m}$。如果 $\Xi_{\mathrm{E}}$ 是一个经典到量子的信道，而 $\Xi_{\mathrm{D}}$ 是一个量子到经典的信道，因此 $\Xi_{\mathrm{D}} \Phi^{\otimes n} \Xi_{\mathrm{E}}$ 是完全退相干信道 $\Delta^{\otimes m} \in \mathrm{C}(\mathcal{Z}^{\otimes m})$ 的 $\varepsilon$-近似。已经证明 $\alpha$ 是通过 $\Phi$ 进行经典信息传输的可实现速率。

按照相同的推理，只是将信道 $\Phi$ 替换为信道 $\Phi^{\otimes n}$，我们可以得到
$$\chi(\Phi^{\otimes n}) \le \mathrm{C}(\Phi^{\otimes n}) = n \mathrm{C}(\Phi) \tag{8.136}$$
对于每个正整数 $n$, 因此
$$\mathrm{C}(\Phi) \geq \lim_{n \rightarrow \infty} \frac{\chi\left(\Phi^{\otimes n}\right)}{n} . \tag{8.137}$$

剩下的是证明 $\Phi$ 的经典容量不会超过其正则化霍列沃容量。如果 $\mathrm{C}(\Phi)=0$, 则没有什么需要证明，因此假设 $\mathrm{C}(\Phi)>0$。假设 $\alpha>0$ 是通过 $\Phi$ 进行经典信息传输的可达速率，并选择 $\varepsilon>0$ 任意。因此，对于除有限多个正整数 $n$ 之外的所有情况，对于所有 $m \leq \alpha n, \Phi^{\otimes n}$ 模拟了完全去相位信道 $\Delta^{\otimes m} \in \mathrm{C}\left(\mathcal{Z}^{\otimes m}\right)$ 的 $\varepsilon$-近似。

设 $n$ 为满足该性质的任意正整数，并且对于 $\lfloor \alpha n \rfloor \geq 2$，令 $m=\lfloor \alpha n \rfloor$。考虑发送方随机生成长度为 $m$ 的二进制字符串，并通过 $\Phi^{\otimes n}$ 模拟的 $\varepsilon$-近似到 $\Delta^{\otimes m}$ 的情况。

设 X 和 Z 为具有状态集 $\Gamma^m$ 的经典寄存器，其中 X 表示发送方随机生成的字符串， Z 表示接收方通过 $\varepsilon$-近似到 $\Delta^{\otimes m}$ 模拟的 $\Phi^{\otimes n}$ 时获得的字符串。由于 $\Phi^{\otimes n}$ 模拟了 $\varepsilon$-近似到 $\Delta^{\otimes m}$，因此必然存在一组状态
$$\left\{\rho_{b_{1} \cdots b_{m}}: b_{1} \cdots b_{m} \in \Gamma^{m}\right\} \subseteq \mathrm{D}\left( \mathcal{X}^{\otimes n} \right) \tag{8.138}$$
与测量 $\mu: \Gamma^{m} \rightarrow \mathrm{Pos}(\mathcal{Y}^{\otimes n})$ 一起使得
$$\left\langle\mu\left(b_{1} \cdots b_{m}\right), \Phi^{\otimes n}\left(\rho_{b_{1} \cdots b_{m}}\right)\right\rangle \geq 1-\frac{\varepsilon}{2} \tag{8.139}$$
对于每个二进制字符串 $b_{1} \cdots b_{m} \in \Gamma^{m}$。关于概率向量 $p \in \mathcal{P}\left(\Gamma^{m} \times \Gamma^{m}\right)$ 定义为
$$p\left(b_{1} \cdots b_{m}, c_{1} \cdots c_{m}\right)=\frac{1}{2^{m}}\left\langle\mu\left(c_{1} \cdots c_{m}\right), \Phi^{\otimes n}\left(\rho_{b_{1} \cdots b_{m}}\right)\right\rangle \tag{8.140}$$
这里提出的 $(\mathrm{X}, \mathrm{Z})$ 的概率态，根据霍列沃定理（定理5.52），可以得出
$$\mathrm{I}(\mathrm{X} : \mathrm{Z}) \leq \chi\left(\Phi^{\otimes n}(\eta)\right), \tag{8.141}$$
其中 $\eta: \Gamma^{m} \rightarrow \mathrm{Pos}\left(\mathcal{X}^{\otimes n}\right)$ 是定义为的集合
$$\eta\left(b_{1} \cdots b_{m}\right)=\frac{1}{2^{m}} \rho_{b_{1} \cdots b_{m}} \tag{8.142}$$
对于每个 $b_{1} \cdots b_{m} \in \Gamma^{m}$。

互信息 $\mathrm{I}(\mathrm{X} : \mathrm{Z})$ 的下界可以如下推导得到。由边缘概率向量表示的分布 $p[\mathrm{X}]$ 是均匀的，因此 $\mathrm{H}(p[\mathrm{X}])=m$。根据 (8.139)，概率向量 $p[\mathrm{Z}]$ 的每个元素都有下界 $(1-\varepsilon / 2) 2^{-m}$，因此下界为
$$\mathrm{H}(p[\mathrm{Z}]) \geq\left(1-\frac{\varepsilon}{2}\right) m \tag{8.143}$$
由 Shannon 熵函数的凹性可得（命题 5.5）。最后，再次利用 (8.139)，可以得出结论
$$\begin{aligned} \mathrm{H}(p) & \leq-\left(1-\frac{\varepsilon}{2}\right) \log \left(\frac{1-\varepsilon / 2}{2^{m}}\right)-\frac{\varepsilon}{2} \log \left(\frac{\varepsilon / 2}{2^{2 m}-2^{m}}\right) \\ & <\left(1+\frac{\varepsilon}{2}\right) m+\mathrm{H}\left(1-\frac{\varepsilon}{2}, \frac{\varepsilon}{2}\right) . \end{aligned} \tag{8.144}$$
由此可得
$$\begin{aligned} \chi\left(\Phi^{\otimes n}\right) & \geq \mathrm{I}(\mathrm{X} : \mathrm{Z})=\mathrm{H}(p[\mathrm{X}])+\mathrm{H}(p[\mathrm{Z}])-\mathrm{H}(p) \\ & \geq(1-\varepsilon) m-\mathrm{H}\left(1-\frac{\varepsilon}{2}, \frac{\varepsilon}{2}\right) . \end{aligned} \tag{8.145}$$
现在，鉴于 $\varepsilon>0$ 是任意选择的，可以得出结论
$$\chi\left(\Phi^{\otimes n}\right) \geq m=\lfloor\alpha n \rfloor, \tag{8.146}$$
对于除有限多个正整数 $n$ 之外的所有情况都成立。因此有
$$\alpha \leq \lim _{n \rightarrow \infty} \frac{\chi\left(\Phi^{\otimes n}\right)}{n} . \tag{8.147}$$
由于 $\mathrm{C}(\Phi)$ 等于通过 $\Phi$ 进行经典信息传输的所有可实现速率 $\alpha$ 的最大值，因此有
$$\mathrm{C}(\Phi) \leq \lim _{n \rightarrow \infty} \frac{\chi\left(\Phi^{\otimes n}\right)}{n}, \tag{8.148}$$
如所需。 $\square$

### 8.1.3 量子纠缠辅助的经典容量定理

本节重点讨论了量子纠缠辅助的经典容量定理，该定理描述了给定信道的量子纠缠辅助的经典容量。该定理在本章介绍的容量定理中独树一帜，因为它提供的特征无需正则化。

#### 带有纠缠辅助的Holevo-Schumacher-Westmoreland定理

证明量子纠缠辅助的经典容量定理的一个初步步骤是观察到，当经典容量和Holevo容量都被它们的纠缠辅助形式所取代时，Holevo-Schumacher-Westmoreland定理的类似语句成立。

**定理8.31.** 让 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道。信道 $\Phi$ 的量子纠缠辅助经典容量等于 $\Phi$ 的正则化量子纠缠辅助Holevo容量：
$$\mathrm{C}_{\mathrm{E}}(\Phi)=\lim _{n \rightarrow \infty} \frac{\chi_{\mathrm{E}}\left(\Phi^{\otimes n}\right)}{n}. \tag{8.149}$$

证明。该定理的证明基本上与Holevo-Schumacher-Westmoreland定理（定理8.30）的证明方式相同，每一步都被修改以允许纠缠辅助的可能性。

更详细地说，让 $\mathcal{W}$ 是一个复欧几里得空间，让 $\eta$ 是一个形式为集合的集合
$$\eta: \Sigma \rightarrow \operatorname{Pos}(\mathcal{X} \otimes \mathcal{W}) \tag{8.150}$$
这是关于 $\mathcal{W}$ 恒定的。根据命题8.12，可以选择一个复欧几里得空间 $\mathcal{V}$，一个状态 $\xi \in \mathrm{D}(\mathcal{V} \otimes \mathcal{W})$，一个概率向量 $p \in \mathcal{P}(\Sigma)$，和一组信道
$$\left\{\Psi_a: a \in \Sigma\right\} \subseteq \mathrm{C}(\mathcal{V}, \mathcal{X}) \tag{8.151}$$
使得
$$\eta(a)=p(a)\left(\Psi_a \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\xi) \tag{8.152}$$
对于每一个 $a \in \Sigma$。将证明每个正实数 $\alpha$ 满足
$$\alpha < \chi\left(\left(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\eta)\right) \tag{8.153}$$
是通过 $\Phi$ 进行辅助纠缠经典信息传输的可实现速率。

定义
$$\sigma_a = \left(\Phi\Psi_a \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\xi) \tag{8.154}$$
对于每个 $a \in \Sigma$。

根据定理8.29，对于每个正实数 $\varepsilon > 0$，对于除了有限多个正整数选择以外的所有情况，对于所有正整数 $m \leq \alpha n$，存在一个经典到量子的乘积态信道编码 $(f, \mu)$ 用于集合
$$\{\sigma_a : a \in \Sigma\} \subseteq \mathrm{D}(\mathcal{Y} \otimes \mathcal{W}) \tag{8.155}$$
其误差被限制在 $\varepsilon/2$ 以内。从现在开始假设这样一个编码，采用以下形式
$$f: \Gamma^m \to \Sigma^n \quad \text{和} \quad \mu: \Gamma^m \to \mathrm{Pos}\left((\mathcal{Y} \otimes \mathcal{W})^{\otimes n}\right) \tag{8.156}$$
已经被选择。

将证明信道 $\Phi^{\otimes n}$ 模拟了一个与完全退相干信道 $\Delta^{\otimes m} \in \mathrm{C}(\mathcal{Z}^{\otimes m})$ 的 $\varepsilon$-近似，借助于纠缠。用于辅助这种模拟的纠缠态是
$$V \xi^{\otimes n} V^* \in \mathrm{D}(\mathcal{V}^{\otimes n} \otimes \mathcal{W}^{\otimes n}) \tag{8.157}$$
其中 $V \in \mathrm{U}((\mathcal{V} \otimes \mathcal{W})^{\otimes n}, \mathcal{V}^{\otimes n} \otimes \mathcal{W}^{\otimes n})$ 表示张量因子的置换：
$$\begin{aligned} V((v_1 \otimes w_1) \otimes \dots \otimes (v_n \otimes w_n)) = (v_1 \otimes \dots \otimes v_n) \otimes (w_1 \otimes \dots \otimes w_n) \end{aligned} \tag{8.158}$$
对于每个向量 $v_1, \dots, v_n \in \mathcal{V}$ 和 $w_1, \dots, w_n \in \mathcal{W}$ 的选择。定义一个编码信道 $\Xi_{\mathrm{E}} \in \mathrm{C}(\mathcal{Z}^{\otimes m} \otimes \mathcal{V}^{\otimes n}, \mathcal{X}^{\otimes n})$ 作为
$$\Xi_{\mathrm{E}} = \sum_{b_1 \dots b_m \in \Gamma^m} \Theta_{b_1 \dots b_m} \otimes \Psi_{f(b_1 \dots b_m)} \tag{8.159}$$
其中定义为
$$\Psi_{a_1 \dots a_n} = \Psi_{a_1} \otimes \dots \otimes \Psi_{a_n} \tag{8.160}$$
对于每个 $a_1 \dots a_n \in \Sigma^n$，其中 $\Theta_{b_1 \dots b_m} \in \mathrm{CP}(\mathcal{Z}^{\otimes m}, \mathbb{C})$ 由以下给出
$$\Theta_{b_1 \dots b_m}(Z) = Z(b_1 \dots b_m, b_1 \dots b_m) \tag{8.161}$$

用文字描述，编码映射 $\Xi_{\text{E}}$ 以复合寄存器 $(Z_1, \dots, Z_m, V_1, \dots, V_n)$ 作为输入，相对于标准基测量 $(Z_1, \dots, Z_m)$，并应用通道 $\Psi_{f(b_1 \cdots b_m)}$。对于从 $(Z_1, \dots, Z_m)$ 的标准基测量获得的字符串 $(b_1 \cdots b_m)$，应用于 $(V_1, \dots, V_n)$ 的解码通道 $\Xi_{\text{D}} \in \text{C}(\mathcal{Y}^{\otimes n} \otimes \mathcal{W}^{\otimes n}, \mathcal{Z}^{\otimes m})$ 为

$$\Xi_{\text{D}}(Y) = \sum_{b_1 \cdots b_m \in \Gamma^m} \langle W \mu(b_1 \cdots b_m)W^*, Y \rangle E_{b_1 \cdots b_m, b_1 \cdots b_m} \quad (8.162)$$

对于所有 $Y \in \text{L}(\mathcal{Y}^{\otimes n} \otimes \mathcal{W}^{\otimes n})$，其中 $W : (\mathcal{Y} \otimes \mathcal{W})^{\otimes n} \to \mathcal{Y}^{\otimes n} \otimes \mathcal{W}^{\otimes n}$ 是一个表示张量因子置换的等距映射，类似于 $V$，但 $\mathcal{V}$ 被 $\mathcal{Y}$ 替换：

$$W(y_1 \otimes w_1 \otimes \dots \otimes y_n \otimes w_n) = (y_1 \otimes \dots \otimes y_n) \otimes (w_1 \otimes \dots \otimes w_n) \quad (8.163)$$

对于所有向量选择 $y_1, \dots, y_n \in \mathcal{Y}$ 和 $w_1, \dots, w_n \in \mathcal{W}$。现在，让 $\Psi \in \text{C}(\mathcal{Z}^{\otimes m})$ 表示通过上述构造使用纠缠来模拟的信道：

$$\Psi(Z) = \Xi_{\text{D}} \left( \left( \Phi^{\otimes n} \Xi_{\text{E}} \otimes \mathbb{1}_{\text{L}(\mathcal{W})}^{\otimes n} \right) \left( Z \otimes V \zeta^{\otimes n} V^* \right) \right) \quad (8.164)$$

对于每个二进制字符串 $b_1 \cdots b_m \in \Gamma^m$，都成立

$$\left( \Xi_{\text{E}} \otimes \mathbb{1}_{\text{L}(\mathcal{W})}^{\otimes n} \right) \left( E_{b_1 \dots b_m, b_1 \dots b_m} \otimes V \zeta^{\otimes n} V^* \right) = W \rho_{f(b_1 \dots b_m)} W^*, \quad (8.165)$$

由此可得

$$\langle E_{b_1 \dots b_m, b_1 \dots b_m}, \Psi(E_{b_1 \dots b_m, b_1 \dots b_m}) \rangle \ge 1 - \frac{\varepsilon}{2}. \quad (8.166)$$

由于 $\Psi = \Delta^{\otimes m} \Psi \Delta^{\otimes m}$，因此 $\Psi$ 是 $\varepsilon$-近似于 $\Delta^{\otimes m}$ 的。

由于 $\varepsilon > 0$ 被任意选择，并且上述分析可以应用于除有限多个 $n$ 和所有 $m \le \alpha n$ 之外的所有情况，可以得出结论 $\alpha$ 是通过 $\Phi$ 进行纠缠辅助经典信息传输的可达速率。假设字母表 $\Sigma$，复欧几里得空间 $\mathcal{W}$ 和集合 $\eta$ 是任意选择的，但 $\eta$ 相对于 $\mathcal{W}$ 是常数，那么可以得出结论

$$\chi_{\text{E}}(\Phi) \le C_{\text{E}}(\Phi). \quad (8.167)$$

将相同的论证应用于通道 $\Phi^{\otimes n}$ 代替 $\Phi$，对于任意正整数 $n$ 的选择，得到

$$\chi_{\text{E}}(\Phi^{\otimes n}) \le C_{\text{E}}(\Phi^{\otimes n}) = n C_{\text{E}}(\Phi), \quad (8.168)$$

因此

$$C_{\text{E}}(\Phi) \ge \lim_{n \to \infty} \frac{\chi_{\text{E}}(\Phi^{\otimes n})}{n}. \quad (8.169)$$

仍需证明 $\Phi$ 的纠缠辅助经典容量不能超过其规范化的纠缠辅助 Holevo 容量。与定理 8.30 的证明类似，可以假设 $C_{\text{E}}(\Phi) > 0$，并且只需考虑发送者将均匀生成的长度为 $m$ 的二进制字符串传输给接收者的情况。

假设 $\alpha > 0$ 是通过 $\Phi$ 进行辅助纠缠的经典信息传输的可实现速率，并选择任意的 $\varepsilon > 0$。因此，对于除有限多个正整数 $n$ 之外的所有情况，都必须成立，并且对于所有当 $m \le \alpha n$ 时，$\Phi^{\otimes n}$ 通过纠缠模拟 $\Delta^{\otimes m}$ 的 $\varepsilon$-近似。选择任意满足此属性的正整数 $n$，并且满足 $\lfloor \alpha n \rfloor \ge 2$，则令 $m = \lfloor \alpha n \rfloor$。

根据 $\Phi^{\otimes n}$ 通过纠缠模拟 $\Delta^{\otimes m}$ 的 $\varepsilon$-近似的假设，可以得出存在一种选择

$$\begin{cases} \{ \Psi_{b_1 \dots b_m} : b_1 \dots b_m \in \Gamma^m \} \subseteq \text{C}(\mathcal{V}, \mathcal{X}^{\otimes n}) \\ \mu : \Gamma^m \to \text{Pos}(\mathcal{Y}^{\otimes n} \otimes \mathcal{W}) \end{cases} \quad (8.170)$$

使得

$$\left\langle \mu(b_1 \dots b_m), \left(\Phi^{\otimes n} \Psi_{b_1 \dots b_m} \otimes \mathbb{1}_{\text{L}(\mathcal{W})}\right)(\xi) \right\rangle \ge 1 - \frac{\varepsilon}{2} \quad (8.171)$$

对于每个字符串 $b_1 \dots b_m \in \Gamma^m$。

设 $X$ 和 $Z$ 为具有状态集 $\Gamma^m$ 的经典寄存器，其中 $X$ 表示发送方随机生成的字符串，$Z$ 表示接收方通过 $\varepsilon$-近似到 $\Delta^{\otimes m}$ 通过 $\Phi^{\otimes n}$ 的辅助来模拟。关于概率向量 $p \in \mathcal{P}(\Gamma^m \times \Gamma^m)$ 的定义为

$$p(b_1 \dots b_m, c_1 \dots c_m) = \frac{1}{2^m} \left\langle \mu(c_1 \dots c_m), \left(\Phi^{\otimes n} \Psi_{b_1 \dots b_m} \otimes \mathbb{1}_{\text{L}(\mathcal{W})}\right)(\xi) \right\rangle \quad (8.172)$$

表示一个概率状态 $(X, Z)$，根据霍列沃定理（定理 5.52），可以得出

$$I(X: Z) \leq \chi\left(\Phi^{\otimes n} \otimes \mathbb{1}_{\text{L}(\mathcal{W})}\right)(\eta), \quad (8.173)$$

对于 $\eta: \Gamma^m \rightarrow \text{Pos}(\mathcal{X}^{\otimes n} \otimes \mathcal{W})$ 作为定义的集合

$$\eta(b_1 \cdots b_m) = \frac{1}{2^m} \left(\Psi_{b_1 \cdots b_m} \otimes \mathbb{1}_{\text{L}(\mathcal{W})}\right)(\xi). \quad (8.174)$$

在证明中得出的关于数量 $I(X: Z)$ 的相同下界在当前情况下仍然成立，由此可得

$$\chi_{\text{E}}\left(\Phi^{\otimes n}\right) \geq I(X: Z) \geq(1-\varepsilon) m - H\left(1-\frac{\varepsilon}{2}, \frac{\varepsilon}{2}\right). \quad (8.175)$$

假设 $\varepsilon > 0$ 是任意选择的，那么有

$$\chi_{\text{E}}\left(\Phi^{\otimes n}\right) \geq m = \lfloor \alpha n \rfloor, \quad (8.176)$$

对于除了有限多个正整数 $n$ 之外的所有情况，

$$\alpha \leq \lim _{n \rightarrow \infty} \frac{\chi_{\text{E}}\left(\Phi^{\otimes n}\right)}{n} . \quad (8.177)$$

作为 $C_{\text{E}}(\Phi)$ 被定义为通过 $\Phi$ 辅助纠缠实现的所有可达速率 $\alpha$ 的最大值，由此可得

$$C_{\text{E}}(\Phi) \leq \lim _{n \rightarrow \infty} \frac{\chi_{\text{E}}\left(\Phi^{\otimes n}\right)}{n}, \quad (8.178)$$

这完成了证明。 $\square$

## 强典型字符串和投影

本书中提出的辅助纠缠经典容量定理的证明将使用一种典型性的概念，称为强典型性，它与之前在第 5.3.1 节中讨论的标准概念有所不同。顾名思义，强典型性是这两种概念中更为严格的；每个强典型字符串必然是一个典型字符串，只需简单地改变参数，而有些典型字符串则不是强典型的。

类似于典型性的标准概念，可以根据给定状态的谱分解来定义一个 $\varepsilon$-强典型子空间。与标准典型子空间不同，强典型子空间可能不是由给定状态唯一确定的——当谱分解不唯一时，强典型子空间可能取决于它所定义的特定谱分解。尽管存在这个明显的缺点，但 $\varepsilon$-强典型子空间的概念将证明在证明辅助纠缠经典容量定理中是一个重要的概念。

下面给出了强典型性的定义，使用以下符号：假设 $\Sigma$ 是一个字母表，$n$ 是一个正整数。对于每个字符串 $a_1 \cdots a_n \in \Sigma^n$ 和符号 $a \in \Sigma$，我们写作

$$N(a | a_1 \cdots a_n) = |\{k \in \{1, \dots, n\} : a_k = a\}|, \quad (8.179)$$

这是符号 $a$ 在字符串 $a_1 \cdots a_n$ 中出现的次数。

**定义 8.32。** 让 $\Sigma$ 是一个字母表，$p \in \mathcal{P}(\Sigma)$ 是一个概率向量，让 $n$ 是一个正整数，$\varepsilon > 0$ 是一个正实数。一个字符串 $a_1 \cdots a_n \in \Sigma^n$ 是关于 $p$ 的 $\varepsilon$-强典型字符串，当且仅当

$$\left| \frac{N(a | a_1 \cdots a_n)}{n} - p(a) \right| \leq p(a)\varepsilon \quad (8.180)$$

对于每个 $a \in \Sigma$。关于 $p$ 的长度为 $n$ 的所有 $\varepsilon$-强典型字符串的集合被表示为 $S_{n,\varepsilon}(p)$（或者简写为 $S_{n,\varepsilon}$，当 $p$ 是隐含的且可以安全地省略时）。

对于强典型字符串的每个单个符号上定义的非负实值函数的平均行为可以使用以下基本命题进行分析。

**命题 8.33。** 让 $\Sigma$ 是一个字母表，让 $p \in \mathcal{P}(\Sigma)$ 是一个概率向量，让 $n$ 是一个正整数，让 $\varepsilon > 0$ 是一个正实数，让 $a_1 \cdots a_n \in S_{n,\varepsilon}(p)$ 是关于 $p$ 的 $\varepsilon$-强典型字符串，让 $\phi : \Sigma \to [0, \infty)$ 是一个非负实值函数。它成立：

$$\left| \frac{\phi(a_1) + \cdots + \phi(a_n)}{n} - \sum_{a \in \Sigma} p(a)\phi(a) \right| \leq \varepsilon \sum_{a \in \Sigma} p(a)\phi(a). \quad (8.181)$$

证明。不等式 (8.181) 是根据强典型性的定义和三角不等式得出的：

$$
\begin{aligned}
\left| \frac{\phi(a_1) + \dots + \phi(a_n)}{n} - \sum_{a \in \Sigma} p(a)\phi(a) \right| &= \left| \sum_{a \in \Sigma} \left( \frac{N(a | a_1 \dots a_n) \phi(a)}{n} - p(a)\phi(a) \right) \right| \\
&\le \sum_{a \in \Sigma} \phi(a) \left| \frac{N(a | a_1 \dots a_n)}{n} - p(a) \right| \\
&\le \varepsilon \sum_{a \in \Sigma} p(a)\phi(a),
\end{aligned}
\quad (8.182)
$$

如所需。 $\square$

作为命题 8.33 的推论，对于给定概率向量 $p$，每个 $\varepsilon$-强典型字符串必然是 $\delta$-典型的，其中 $\delta > \varepsilon H(p)$。

**推论 8.34。** 设 $\Sigma$ 为一个字母表，$p \in \mathcal{P}(\Sigma)$ 为一个概率向量，$n$ 为一个正整数，$a_1 \dots a_n \in S_{n,\varepsilon}$ 是相对于 $p$ 的 $\varepsilon$-强典型字符串。有以下结论：

$$2^{-n(1+\varepsilon) H(p)} \le p(a_1) \dots p(a_n) \le 2^{-n(1-\varepsilon) H(p)}. \quad (8.183)$$

证明。定义一个函数 $\phi: \Sigma \to [0, \infty)$ 为

$$
\phi(a) = \begin{cases} -\log(p(a)) & \text{if } p(a) \neq 0 \\ 0 & \text{if } p(a) = 0. \end{cases}
\quad (8.184)
$$

关于这个函数，命题 8.33 提供的蕴含式等价于 (8.183)。 $\square$

根据给定的概率向量，独立选择符号得到的字符串不仅可能是典型的，而且可能是强典型的，强典型性的概率随着字符串长度的增加而增加。下面的引理对这个概率给出了一个定量的界限。

**引理 8.35。** 设 $\Sigma$ 为一个字母表，设 $p \in \mathcal{P}(\Sigma)$ 为一个概率向量，设 $n$ 是一个正整数，设 $\varepsilon > 0$ 为一个正实数。有以下结论：

$$\sum_{a_1 \cdots a_n \in S_{n,\varepsilon}(p)} p(a_1) \cdots p(a_n) \ge 1 - \zeta_{n,\varepsilon}(p) \quad (8.185)$$

对于

$$\zeta_{n,\varepsilon}(p) = 2 \sum_{a \in \text{supp}(p)} \exp \left(-n \varepsilon^2 p(a)^2 \right). \quad (8.186)$$

证明。首先假设 $a \in \Sigma$ 是固定的，并考虑根据概率向量随机选择的字符串 $a_1 \cdots a_n \in \Sigma^n$ 的概率 $p^{\otimes n}$，满足以下条件

$$\left| \frac{N(a \mid a_1 \cdots a_n)}{n} - p(a) \right| > p(a) \varepsilon. \quad (8.187)$$

为了限制这个概率，可以定义 $X_1, \dots, X_n$ 为独立同分布的随机变量，以概率 $p(a)$ 取值为 1，以概率 $1-p(a)$ 取值为 0，因此事件 (8.187) 的概率等于

$$\text{Pr} \left( \left| \frac{X_1 + \dots + X_n}{n} - p(a) \right| > p(a) \varepsilon \right). \quad (8.188)$$

如果情况是 $p(a) > 0$，那么 Hoeffding 不等式（定理 1.20）暗示着

$$\text{Pr} \left( \left| \frac{X_1 + \dots + X_n}{n} - p(a) \right| > p(a) \varepsilon \right) \le 2 \exp \left(-n \varepsilon^2 p(a)^2 \right) \quad (8.189)$$

而当 $p(a) = 0$ 时，

$$\text{Pr} \left( \left| \frac{X_1 + \dots + X_n}{n} - p(a) \right| > p(a) \varepsilon \right) = 0. \quad (8.190)$$

引理由并集界推导得出。 $\square$

下一个命题为给定长度的 $\varepsilon$-强典型集合中的字符串数量建立了上下界。

**命题 8.36。** 让 $\Sigma$ 为一个字母表，$p \in \mathcal{P}(\Sigma)$ 为一个概率向量，$n$ 为正整数，$\varepsilon > 0$ 为一个正实数。它成立：

$$(1 - \zeta_{n,\varepsilon}(p)) 2^{n(1-\varepsilon)H(p)} \le |S_{n,\varepsilon}(p)| \le 2^{n(1+\varepsilon)H(p)}, \quad (8.191)$$

对于在引理 8.35 中定义的 $\zeta_{n,\varepsilon}(p)$。

证明。根据推论 8.34，有

$$p(a_1) \cdots p(a_n) \ge 2^{-n(1+\varepsilon) H(p)} \tag{8.192}$$

对于每个字符串 $a_1 \cdots a_n \in S_{n,\varepsilon}(p)$ 成立。因此，

$$1 \ge \sum_{a_1 \cdots a_n \in S_{n,\varepsilon}(p)} p(a_1) \cdots p(a_n) \ge |S_{n,\varepsilon}(p)| 2^{-n(1+\varepsilon) H(p)}, \tag{8.193}$$

因此

$$|S_{n,\varepsilon}(p)| \le 2^{n(1+\varepsilon) H(p)}. \tag{8.194}$$

类似地，有

$$p(a_1) \cdots p(a_n) \le 2^{-n(1-\varepsilon) H(p)} \tag{8.195}$$

对于每个字符串 $a_1 \cdots a_n \in S_{n,\varepsilon}(p)$ 成立。根据引理 8.35，可以得出

$$1 - \zeta_{n,\varepsilon}(p) \le \sum_{a_1 \cdots a_n \in S_{n,\varepsilon}(p)} p(a_1) \cdots p(a_n) \le |S_{n,\varepsilon}(p)| 2^{-n(1-\varepsilon) H(p)}, \tag{8.196}$$

因此

$$|S_{n,\varepsilon}(p)| \ge (1 - \zeta_{n,\varepsilon}(p)) 2^{n(1-\varepsilon) H(p)}, \tag{8.197}$$

得证。 $\square$

最后，与给定密度算符相关的 $\varepsilon$-典型子空间定义如下。

**定义 8.37**。设 $\mathcal{X}$ 是一个复欧几里得空间，$\rho \in \mathrm{D}(\mathcal{X})$ 是一个密度算符，$\varepsilon > 0$ 是一个正实数，$n$ 是一个正整数。同时，让

$$\rho = \sum_{a \in \Sigma} p(a) x_a x_a^* \tag{8.198}$$

是 $\rho$ 的谱分解，对于 $\Sigma$ 是一个字母表，$p \in \mathcal{P}(\Sigma)$ 是一个概率向量，$\{x_a : a \in \Sigma\} \subset \mathcal{X}$ 是一组正交向量。对于谱分解 (8.198)，在 $\mathcal{X}^{\otimes n}$ 上的 $\varepsilon$-典型子空间的投影算符定义如下：

$$\Lambda = \sum_{a_1 \cdots a_n \in S_{n,\varepsilon}(p)} x_{a_1} x_{a_1}^* \otimes \cdots \otimes x_{a_n} x_{a_n}^* . \tag{8.199}$$

关于分解 (8.198)，$\mathcal{X}^{\otimes n}$ 的 $\varepsilon$-典型子空间被定义为 $\Lambda$ 的图像。

**例子 8.38**。设 $\Sigma = \{0,1\}$，设 $\mathcal{X} = \mathbb{C}^\Sigma$，设 $\rho = \mathbb{1}/2 \in \mathrm{D}(\mathcal{X})$。关于谱分解

$$\rho = \frac{1}{2} e_0 e_0^* + \frac{1}{2} e_1 e_1^*, \tag{8.200}$$

对于 $n = 2$ 和任意选择的 $\varepsilon \in (0, 1)$，相应的投影算子到 $\varepsilon$-强典型子空间的表达式为

$$\Lambda_0 = E_{0,0} \otimes E_{1,1} + E_{1,1} \otimes E_{0,0}. \tag{8.201}$$

用谱分解替换

$$\rho = \frac{1}{2} x_0 x_0^* + \frac{1}{2} x_1 x_1^*, \tag{8.202}$$

对于
$$x_0 = \frac{e_0 + e_1}{\sqrt{2}} \quad \text{以及} \quad x_1 = \frac{e_0 - e_1}{\sqrt{2}}, \tag{8.203}$$

得到相应的投影算子

$$\Lambda_1 = x_0 x_0^* \otimes x_1 x_1^* + x_1 x_1^* \otimes x_0 x_0^* = \Lambda_0. \tag{8.204}$$

### 关于信道输出熵的两个引理

本节末尾给出的辅助纠缠经典容量定理的证明将使用多个引理。接下来的两个引理涉及信道的输出熵。这两个引理中的第一个也将在本章的下一节中使用，用来证明相干信息是信道量子容量的下界。

**引理 8.39**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道，设 $\rho \in \mathrm{D}(\mathcal{X})$ 为一个密度算子，设 $\varepsilon > 0$ 为一个正实数。设

$$\rho = \sum_{a \in \Sigma} p(a) x_a x_a^* \tag{8.205}$$

为 $\rho$ 的谱分解，$\Sigma$ 为字母表，$\{x_a : a \in \Sigma\} \subset \mathcal{X}$ 为正交集合，且 $p \in \mathcal{P}(\Sigma)$ 为概率向量。对于每个正整数 $n$，让 $\Lambda_{n, \varepsilon}$ 表示对于分解 (8.205) 的 $\mathcal{X}^{\otimes n}$ 的 $\varepsilon$-强典型子空间的投影算子，并且让

$$\omega_{n, \varepsilon} = \frac{\Lambda_{n, \varepsilon}}{\text{Tr}(\Lambda_{n, \varepsilon})}. \tag{8.206}$$

有以下关系

$$\left| \lim_{n \to \infty} \frac{\mathrm{H}\left(\Phi^{\otimes n}(\omega_{n,\varepsilon})\right)}{n} - \mathrm{H}(\Phi(\rho)) \right| \le \left( 2 \mathrm{H}(\rho) + \mathrm{H}(\Phi(\rho)) \right) \varepsilon. \tag{8.207}$$

证明。可以验证方程

$$\begin{aligned} \mathrm{H}(\Phi(\rho)) &- \frac{1}{n} \mathrm{H}\left(\Phi^{\otimes n}(\omega_{n,\varepsilon})\right) \\ &= \frac{1}{n} \mathrm{D}\left(\Phi^{\otimes n}(\omega_{n,\varepsilon}) \| \Phi^{\otimes n}\left(\rho^{\otimes n}\right)\right) \\ &\quad + \frac{1}{n} \mathrm{Tr}\left(\left(\Phi^{\otimes n}(\omega_{n,\varepsilon}) - \Phi(\rho)^{\otimes n}\right) \log \left(\Phi(\rho)^{\otimes n}\right)\right) \end{aligned} \tag{8.208}$$

对于每个正整数 $n$ 成立。将等式右侧的两个项的绝对值的上界分别确定下来。

等式 (8.208) 右侧的第一项是非负的，并且可以通过量子相对熵在通道作用下的单调性（定理 5.38）得到上界。具体来说，根据推论 8.34 和命题 8.36，有

$$\begin{aligned} \frac{1}{n} \mathrm{D}\left(\Phi^{\otimes n}(\omega_{n,\varepsilon}) \| \Phi^{\otimes n}\left(\rho^{\otimes n}\right)\right) &\le \frac{1}{n} \mathrm{D}\left(\omega_{n,\varepsilon} \| \rho^{\otimes n}\right) \\ = -\frac{1}{n} \log (|S_{n,\varepsilon}|) - \frac{1}{n |S_{n,\varepsilon}|} \sum_{a_1 \cdots a_n \in S_{n,\varepsilon}} &\log (p(a_1) \cdots p(a_n)) \tag{8.209} \\ \le 2\varepsilon \mathrm{H}(\rho) &- \frac{\log (1 - \zeta_{n,\varepsilon})}{n} \end{aligned}$$

对于每个正整数 $n$，其中 $S_{n, \varepsilon}$ 表示长度为 $n$ 的 $\varepsilon$-强典型字符串的集合，$\zeta_{n, \varepsilon}$ 表示引理 8.35 中定义的数量。

为了限制等式 (8.208) 右侧第二项的绝对值，可以首先定义一个函数 $\phi : \Sigma \to [0, \infty)$ 如下：

$$\phi(a) = \begin{cases} -\mathrm{Tr}(\Phi(x_a x_a^*) \log(\Phi(\rho))) & \text{如果 } p(a) > 0 \\ 0 & \text{如果 } p(a) = 0 \end{cases} \tag{8.210}$$

对于每个 $a \in \Sigma$。从其规范中可以看出，对于每个 $a \in \Sigma$，$\phi(a)$ 是非负的，并且由于以下事实，它是有限的：

$$\mathrm{im}(\Phi(x_a x_a^*)) \subseteq \mathrm{im}(\Phi(\rho)) \tag{8.211}$$

对于每个 $a \in \operatorname{supp}(p)$。使用恒等式

$$\log \left(\rho^{\otimes n}\right)=\sum_{k=1}^n \mathbb{1}^{\otimes(k-1)} \otimes \log (\rho) \otimes \mathbb{1}^{\otimes(n-k)}, \tag{8.212}$$

可以验证

$$\begin{aligned} & \operatorname{Tr}\left(\Phi^{\otimes n}\left(\omega_{n, \varepsilon}\right) \log \left(\Phi(\rho)^{\otimes n}\right)\right) \\ & \quad = -\frac{1}{\left|S_{n, \varepsilon}\right|} \sum_{a_1 \cdots a_n \in S_{n, \varepsilon}}\left(\phi\left(a_1\right)+\cdots+\phi\left(a_n\right)\right), \end{aligned} \tag{8.213}$$

很明显

$$\mathrm{H}(\Phi(\rho))=\sum_{a \in \Sigma} p(a) \phi(a) . \tag{8.214}$$

因此成立

$$\begin{aligned} & \left|\frac{1}{n} \operatorname{Tr}\left(\left(\Phi^{\otimes n}\left(\omega_{n, \varepsilon}\right)-\Phi(\rho)^{\otimes n}\right) \log \left(\Phi(\rho)^{\otimes n}\right)\right)\right| \\ & \quad \le \left|\frac{1}{\left|S_{n, \varepsilon}\right|} \sum_{a_1 \cdots a_n \in S_{n, \varepsilon}} \frac{\phi\left(a_1\right)+\cdots+\phi\left(a_n\right)}{n}-\sum_{a \in \Sigma} p(a) \phi(a)\right| \\ & \quad \le \varepsilon \sum_{a \in \Sigma} p(a) \phi(a) \\ & \quad =\varepsilon \mathrm{H}(\Phi(\rho)) . \end{aligned} \tag{8.215}$$

结合不等式 (8.209) 和 (8.215)，可以得到

$$\begin{aligned} & \left|\frac{1}{n} \mathrm{H}\left(\Phi^{\otimes n}\left(\omega_{n, \varepsilon}\right)\right)-\mathrm{H}(\Phi(\rho))\right| \\ & \quad \le 2 \varepsilon \mathrm{H}(\rho)-\frac{\log \left(1-\zeta_{n, \varepsilon}\right)}{n}+\varepsilon \mathrm{H}(\Phi(\rho)), \end{aligned} \tag{8.216}$$

由此得出引理。 □

**引理 8.40**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道。函数 $f: \mathrm{D}(\mathcal{X}) \to \mathbb{R}$ 的定义如下：

$$f(\rho)=\mathrm{H}(\rho)-\mathrm{H}(\Phi(\rho)) \tag{8.217}$$

是凹函数。

证明。设 $\mathcal{Z}$ 为任意复欧几里得空间，首先考虑函数 $g: \mathrm{D}(\mathcal{Y} \otimes \mathcal{Z}) \to \mathbb{R}$ 的定义如下：

$$g(\sigma) = \mathrm{H}(\sigma) - \mathrm{H}(\mathrm{Tr}_\mathcal{Z}(\sigma)) \tag{8.218}$$

函数 $g$ 的另一种表达式为

$$g(\sigma) = -\mathrm{D}(\sigma \| \mathrm{Tr}_\mathcal{Z}(\sigma) \otimes \mathbb{1}_\mathcal{Z}), \tag{8.219}$$

因此，函数 $g$ 的凹性由量子相对熵的联合凸性（推论 5.36）得出。

对于适当选择的复欧几里得空间 $\mathcal{Z}$，设 $A \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 是一个等距映射，它给出了 $\Phi$ 的 Stinespring 表示：

$$\Phi(X) = \mathrm{Tr}_\mathcal{Z}(AXA^*) \tag{8.220}$$

对于每个 $X \in \mathrm{L}(\mathcal{X})$，函数 $f$ 由 $f(\rho) = g(A\rho A^*)$ 给出，对于每个 $\rho \in \mathrm{D}(\mathcal{X})$，因此 $g$ 的凹性意味着 $f$ 也是凹的。 $\square$

### 关于相干信息的可加性引理

在证明辅助纠缠容量定理中将使用的下一个引理是以下引理，它说明了该数量

$$\max_{\sigma \in \mathrm{D}(\mathcal{X})} \left( \mathrm{H}(\sigma) + \mathrm{I}_c(\sigma; \Phi) \right) \tag{8.221}$$

对于每个通道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$，关于张量积是可加的。（实际上，这是辅助纠缠经典容量定理所确定的等于辅助纠缠经典容量的数量。）

**引理 8.41 (Adami-Cerf)**。设 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0$ 和 $\mathcal{Y}_1$ 为复欧几里得空间，$\Phi_0 \in \mathrm{C}(\mathcal{X}_0, \mathcal{Y}_0)$ 和 $\Phi_1 \in \mathrm{C}(\mathcal{X}_1, \mathcal{Y}_1)$ 为通道。它成立：

$$\begin{aligned} & \max_{\sigma \in \mathrm{D}(\mathcal{X}_0 \otimes \mathcal{X}_1)} \left( \mathrm{H}(\sigma) + \mathrm{I}_c(\sigma; \Phi_0 \otimes \Phi_1) \right) \\ & \quad = \max_{\sigma_0 \in \mathrm{D}(\mathcal{X}_0)} \left( \mathrm{H}(\sigma_0) + \mathrm{I}_c(\sigma_0; \Phi_0) \right) + \max_{\sigma_1 \in \mathrm{D}(\mathcal{X}_1)} \left( \mathrm{H}(\sigma_1) + \mathrm{I}_c(\sigma_1; \Phi_1) \right) \end{aligned} \tag{8.222}$$

证明。选择等距映射 $A_0 \in \mathrm{U}(\mathcal{X}_0, \mathcal{Y}_0 \otimes \mathcal{Z}_0)$ 和 $A_1 \in \mathrm{U}(\mathcal{X}_1, \mathcal{Y}_1 \otimes \mathcal{Z}_1)$, 对于适当选择的复欧几里得空间 $\mathcal{Z}_0$ 和 $\mathcal{Z}_1$, 使得 $\Phi_0$ 和 $\Phi_1$ 的 Stinespring 表示得到：

$$\Phi_0(X_0) = \mathrm{Tr}_{\mathcal{Z}_0}(A_0 X_0 A_0^*) \quad \text{和} \quad \Phi_1(X_1) = \mathrm{Tr}_{\mathcal{Z}_1}(A_1 X_1 A_1^*) \tag{8.223}$$

对于所有 $X_0 \in \mathrm{L}(\mathcal{X}_0)$ 和 $X_1 \in \mathrm{L}(\mathcal{X}_1)$。通道 $\Psi_0 \in \mathrm{C}(\mathcal{X}_0, \mathcal{Z}_0)$ 和 $\Psi_1 \in \mathrm{C}(\mathcal{X}_1, \mathcal{Z}_1)$ 的定义如下：

$$\Psi_0(X_0) = \mathrm{Tr}_{\mathcal{Y}_0}(A_0 X_0 A_0^*) \quad \text{和} \quad \Psi_1(X_1) = \mathrm{Tr}_{\mathcal{Y}_1}(A_1 X_1 A_1^*) \tag{8.224}$$

对于所有 $X_0 \in \mathrm{L}(\mathcal{X}_0)$ 和 $X_1 \in \mathrm{L}(\mathcal{X}_1)$，因此它们与 $\Phi_0$ 和 $\Phi_1$ 互补。

现在，考虑寄存器 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0, \mathcal{Y}_1, \mathcal{Z}_0$ 和 $\mathcal{Z}_1$ 分别对应于空间 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0, \mathcal{Y}_1, \mathcal{Z}_0$ 和 $\mathcal{Z}_1$。让 $\sigma \in \mathrm{D}(\mathcal{X}_0 \otimes \mathcal{X}_1)$ 是一个任意的密度算子。关于状态

$$(A_0 \otimes A_1)\sigma(A_0 \otimes A_1)^* \in \mathrm{D}(\mathcal{Y}_0 \otimes \mathcal{Z}_0 \otimes \mathcal{Y}_1 \otimes \mathcal{Z}_1) \tag{8.225}$$

的寄存器 $(\mathcal{Y}_0, \mathcal{Z}_0, \mathcal{Y}_1, \mathcal{Z}_1)$，有

$$\mathrm{H}(\sigma) + \mathrm{I}_c(\sigma; \Phi_0 \otimes \Phi_1) = \mathrm{H}(\mathcal{Y}_0, \mathcal{Z}_0, \mathcal{Y}_1, \mathcal{Z}_1) + \mathrm{H}(\mathcal{Y}_0, \mathcal{Y}_1) - \mathrm{H}(\mathcal{Z}_0, \mathcal{Z}_1). \tag{8.226}$$

对于每个状态 $(\mathcal{Y}_0, \mathcal{Z}_0, \mathcal{Y}_1, \mathcal{Z}_1)$，包括状态 (8.225)，都成立

$$\mathrm{H}(\mathcal{Y}_0, \mathcal{Z}_0, \mathcal{Y}_1, \mathcal{Z}_1) - \mathrm{H}(\mathcal{Z}_0, \mathcal{Z}_1) \le \mathrm{H}(\mathcal{Y}_0, \mathcal{Z}_0) - \mathrm{H}(\mathcal{Z}_0) + \mathrm{H}(\mathcal{Y}_1, \mathcal{Z}_1) - \mathrm{H}(\mathcal{Z}_1); \tag{8.227}$$

这是 von Neumann 熵的强次可加性 (定理 5.39) 的应用。由 von Neumann 熵的次可加性 (定理 5.26) 可得：

$$\mathrm{H}(\mathcal{Y}_0, \mathcal{Y}_1) \le \mathrm{H}(\mathcal{Y}_0) + \mathrm{H}(\mathcal{Y}_1). \tag{8.228}$$

因此，

$$\begin{aligned} \mathrm{H}(\mathcal{Y}_0, \mathcal{Z}_0, \mathcal{Y}_1, \mathcal{Z}_1) &+ \mathrm{H}(\mathcal{Y}_0, \mathcal{Y}_1) - \mathrm{H}(\mathcal{Z}_0, \mathcal{Z}_1) \\ \le & \left( \mathrm{H}(\mathcal{Y}_0, \mathcal{Z}_0) + \mathrm{H}(\mathcal{Y}_0) - \mathrm{H}(\mathcal{Z}_0) \right) \\ & + \left( \mathrm{H}(\mathcal{Y}_1, \mathcal{Z}_1) + \mathrm{H}(\mathcal{Y}_1) - \mathrm{H}(\mathcal{Z}_1) \right). \end{aligned} \tag{8.229}$$

对于 $\sigma_0 = \sigma_{\mathcal{X}_0}$ 和 $\sigma_1 = \sigma_{\mathcal{X}_1}$, 有以下方程

$$\begin{aligned} \mathrm{H}(\mathcal{Y}_0, \mathcal{Z}_0) + \mathrm{H}(\mathcal{Y}_0) - \mathrm{H}(\mathcal{Z}_0) &= \mathrm{H}(\sigma_0) + \mathrm{I}_c(\sigma_0; \Phi_0), \\ \mathrm{H}(\mathcal{Y}_1, \mathcal{Z}_1) + \mathrm{H}(\mathcal{Y}_1) - \mathrm{H}(\mathcal{Z}_1) &= \mathrm{H}(\sigma_1) + \mathrm{I}_c(\sigma_1; \Phi_1). \end{aligned} \tag{8.230}$$

由此可得

$$\mathrm{H}(\sigma) + \mathrm{I}_c(\sigma; \Phi_0 \otimes \Phi_1) \le \left( \mathrm{H}(\sigma_0) + \mathrm{I}_c(\sigma_0; \Phi_0) \right) + \left( \mathrm{H}(\sigma_1) + \mathrm{I}_c(\sigma_1; \Phi_1) \right). \tag{8.231}$$

在所有 $\sigma \in \mathrm{D}(\mathcal{X}_0 \otimes \mathcal{X}_1)$ 上取最大值, 得到不等式

$$\begin{aligned} \max_{\sigma \in \mathrm{D}(\mathcal{X}_0 \otimes \mathcal{X}_1)} \left( \mathrm{H}(\sigma) + \mathrm{I}_c(\sigma; \Phi_0 \otimes \Phi_1) \right) \le & \max_{\sigma_0 \in \mathrm{D}(\mathcal{X}_0)} \left( \mathrm{H}(\sigma_0) + \mathrm{I}_c(\sigma_0; \Phi_0) \right) \\ & + \max_{\sigma_1 \in \mathrm{D}(\mathcal{X}_1)} \left( \mathrm{H}(\sigma_1) + \mathrm{I}_c(\sigma_1; \Phi_1) \right). \end{aligned} \tag{8.232}$$

对于逆不等式, 只需观察到对于每个选择的 $\sigma_0 \in \mathrm{D}(\mathcal{X}_0)$ 和 $\sigma_1 \in \mathrm{D}(\mathcal{X}_1)$, 有

$$\mathrm{H}(\sigma_0 \otimes \sigma_1) + \mathrm{I}_c(\sigma_0 \otimes \sigma_1; \Phi_0 \otimes \Phi_1) = \mathrm{H}(\sigma_0) + \mathrm{I}_c(\sigma_0; \Phi_0) + \mathrm{H}(\sigma_1) + \mathrm{I}_c(\sigma_1; \Phi_1) \tag{8.233}$$

因此

$$\begin{aligned} \max_{\sigma \in \mathrm{D}(\mathcal{X}_0 \otimes \mathcal{X}_1)} \left( \mathrm{H}(\sigma) + \mathrm{I}_c(\sigma; \Phi_0 \otimes \Phi_1) \right) \ge & \max_{\sigma_0 \in \mathrm{D}(\mathcal{X}_0)} \left( \mathrm{H}(\sigma_0) + \mathrm{I}_c(\sigma_0; \Phi_0) \right) \\ & + \max_{\sigma_1 \in \mathrm{D}(\mathcal{X}_1)} \left( \mathrm{H}(\sigma_1) + \mathrm{I}_c(\sigma_1; \Phi_1) \right) \end{aligned} \tag{8.234}$$

证明完成。 □

### 通过密集编码对平坦态的霍列沃容量下界

证明辅助纠缠经典容量定理所需的引理序列中的下一个引理是以下引理, 它建立了给定信道的辅助纠缠霍列沃容量的下界。它的证明可以看作是密集编码的应用（见第 6.3.1 节）。

**引理 8.42**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间, 设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道, 设 $\Pi \in \mathrm{Proj}(\mathcal{X})$ 为一个非零投影算子, 设 $\omega = \Pi / \mathrm{Tr}(\Pi)$。它成立：
$$\chi_E(\Phi) \ge \mathrm{H}(\omega) + \mathrm{I}_c(\omega; \Phi). \tag{8.235}$$

证明。令 $m = \mathrm{rank}(\Pi)$, 令 $\mathcal{W} = \mathbb{C}^{\mathbb{Z}_m}$, 令 $V \in \mathrm{U}(\mathcal{W}, \mathcal{X})$ 为任意等距映射, 满足 $VV^* = \Pi$, 并且令
$$\tau = \frac{1}{m} \mathrm{vec}(V) \mathrm{vec}(V)^* \in \mathrm{D}(\mathcal{X} \otimes \mathcal{W}). \tag{8.236}$$ 

回顾离散 Weyl 算子的集合
$$\{W_{a,b} : a, b \in \mathbb{Z}_m\} \subset \mathrm{U}(\mathcal{W}), \tag{8.237}$$ 
如第 4 章 4.1.2 节中所定义, 并定义一组酉通道 $\{ \Psi_{a,b} : a, b \in \mathbb{Z}_m \} \subseteq \mathrm{C}(\mathcal{W})$ 与这些算子对应:
$$\Psi_{a,b}(Y) = W_{a,b} Y W_{a,b}^* \tag{8.239}$$ 
对于每个 $Y \in \mathrm{L}(\mathcal{W})$。最后, 考虑这个集合 $\eta : \mathbb{Z}_m \times \mathbb{Z}_m \to \mathrm{Pos}(\mathcal{X} \otimes \mathcal{W})$ 定义如下
$$\eta(a,b) = \frac{1}{m^2} (\mathbb{1}_{\mathrm{L}(\mathcal{X})} \otimes \Psi_{a,b})(\tau), \tag{8.241}$$ 
对于所有的 $(a, b) \in \mathbb{Z}_m \times \mathbb{Z}_m$。

有以下关系
$$\mathrm{H}\left( \frac{1}{m^2} \sum_{a,b \in \mathbb{Z}_m} (\Phi \otimes \Psi_{a,b})(\tau) \right) = \mathrm{H}\left( \Phi(\omega) \otimes \frac{\mathbb{1}_{\mathcal{W}}}{m} \right) = \mathrm{H}(\Phi(\omega)) + \mathrm{H}(\omega) \tag{8.242}$$ 
和
$$\begin{aligned} \frac{1}{m^2} \sum_{a,b \in \mathbb{Z}_m} \mathrm{H}((\Phi \otimes \Psi_{a,b})(\tau)) &= \mathrm{H}((\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})})(\tau)) \\ &= \mathrm{H} \left( (\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})}) \left( \mathrm{vec} \left( \sqrt{\omega} \right) \mathrm{vec} \left( \sqrt{\omega} \right)^* \right) \right) \end{aligned} \tag{8.243}$$ 
由此可得
$$\chi((\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})})(\eta)) = \mathrm{H}(\omega) + \mathrm{I}_c(\omega; \Phi). \tag{8.244}$$

此外，$\eta$ 对于 $\mathcal{W}$ 是常数，这从以下事实可以看出
$$\mathrm{Tr}_{\mathcal{X}}(\eta(a, b))=\frac{1}{m^{3}} \mathbb{1}_{\mathcal{W}} \tag{8.245}$$ 
对于每个选择的 $(a, b) \in \mathbb{Z}_{m} \times \mathbb{Z}_{m}$，因此成立
$$\chi_{\mathrm{E}}(\Phi) \ge \chi\left(\left(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\eta)\right)=\mathrm{H}(\omega)+\mathrm{I}_{c}(\omega ; \Phi), \tag{8.246}$$ 
这完成了证明。 $\square$

### Holevo容量的上界

证明辅助纠缠经典容量定理所需的最后一个引理建立了信道辅助的 Holevo 容量的上界。

**引理 8.43**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道。同时，设 $\mathcal{W}$ 为复欧几里得空间，$\Sigma$ 为一个字母表，设 $\eta: \Sigma \to \mathrm{Pos}(\mathcal{X} \otimes \mathcal{W})$ 为一个关于 $\mathcal{W}$ 恒定的集合，且设
$$\sigma=\sum_{a \in \Sigma} \mathrm{Tr}_{\mathcal{W}}(\eta(a)). \tag{8.247}$$ 
有以下关系
$$\chi\left(\left(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\eta)\right) \le \mathrm{H}(\sigma)+\mathrm{I}_{c}(\sigma ; \Phi). \tag{8.248}$$ 

证明。假设 $\mathcal{Z}$ 为复欧几里得空间，$A \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 是一个等距映射，满足
$$\Phi(X)=\mathrm{Tr}_{\mathcal{Z}}(A X A^*) \tag{8.249}$$ 
对于所有 $X \in \mathrm{L}(\mathcal{X})$。通道 $\Psi \in \mathrm{C}(\mathcal{X}, \mathcal{Z})$ 的定义为
$$\Psi(X)=\mathrm{Tr}_{\mathcal{Y}}(A X A^*) \tag{8.250}$$ 
对于所有 $X \in \mathrm{L}(\mathcal{X})$，它是 $\Phi$ 的补充。根据命题 8.17，可以得出
$$\mathrm{I}_{c}(\sigma ; \Phi)=\mathrm{H}(\Phi(\sigma))-\mathrm{H}(\Psi(\sigma)). \tag{8.251}$$ 
因此，只需证明
$$\chi\left(\left(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\eta)\right) \le \mathrm{H}(\sigma)+\mathrm{H}(\Phi(\sigma))-\mathrm{H}(\Psi(\sigma)). \tag{8.252}$$

根据 $\eta$ 对 $\mathcal{W}$ 恒定的假设，命题 8.12 暗示着必须存在一个复欧几里得空间 $\mathcal{V}$，一组信道

$$\{\Xi_a : a \in \Sigma\} \subseteq \text{C}(\mathcal{V}, \mathcal{X}), \tag{8.253}$$

一个单位向量 $u \in \mathcal{V} \otimes \mathcal{W}$，以及一个概率向量 $p \in \mathcal{P}(\Sigma)$，使得

$$\eta(a) = (\Xi_a \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(uu^*) \tag{8.254}$$

对于每个 $a \in \Sigma$。在此之后假设这些对象的选择已经固定，并定义状态 $\tau \in \text{D}(\mathcal{W})$ 和 $\check{\xi} \in \text{D}(\mathcal{V})$ 为

$$\tau = \text{Tr}_{\mathcal{V}}(uu^*) \text{ 和 } \check{\xi} = \text{Tr}_{\mathcal{W}}(uu^*). \tag{8.255}$$

值得注意的是

$$\sigma = \sum_{a \in \Sigma} p(a) \Xi_a(\check{\xi}). \tag{8.256}$$

设 $\mathcal{U}$ 为一个复欧几里得空间，使得 $\dim(\mathcal{U}) = \dim(\mathcal{V} \otimes \mathcal{X})$，并且选择一组等距映射

$$\{B_a : a \in \Sigma\} \subset \text{U}(\mathcal{V}, \mathcal{X} \otimes \mathcal{U}) \tag{8.257}$$

满足

$$\Xi_a(V) = \text{Tr}_{\mathcal{U}}(B_a V B_a^*) \tag{8.258}$$

对于每个 $V \in \text{L}(\mathcal{V})$。假设暂时假定 $a \in \Sigma$ 已经固定，并定义一个单位向量

$$v_b = (\mathbb{1}_{\mathcal{Y}} \otimes \mathbb{1}_{\mathcal{Z}} \otimes \mathbb{1}_{\mathcal{U}} \otimes \mathbb{1}_{\mathcal{W}})(B_a \otimes \mathbb{1}_{\mathcal{W}})u \in \mathcal{Y} \otimes \mathcal{Z} \otimes \mathcal{U} \otimes \mathcal{W}. \tag{8.259}$$

让 $\mathcal{Y}, \mathcal{Z}, \mathcal{U}$ 和 $\mathcal{W}$ 是具有相应复欧几里得空间 $\mathcal{Y}, \mathcal{Z}, \mathcal{U}$ 和 $\mathcal{W}$ 的寄存器，并考虑复合寄存器 $(\mathcal{Y}, \mathcal{Z}, \mathcal{U}, \mathcal{W})$ 处于纯态 $v_b v_b^*$ 的情况。以下等式可以被验证：

$$\begin{aligned} \text{H}(\mathcal{W}) &= \text{H}(\tau), \\ \text{H}(\mathcal{Y}, \mathcal{W}) &= \text{H}((\Phi \circ \Xi_a \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(uu^*)), \\ \text{H}(\mathcal{U}, \mathcal{W}) &= \text{H}(\mathcal{Y}, \mathcal{Z}) = \text{H}(\Xi_a(\check{\xi})), \\ \text{H}(\mathcal{Y}, \mathcal{U}, \mathcal{W}) &= \text{H}(\mathcal{Z}) = \text{H}(\Psi \circ \Xi_a(\check{\xi})). \end{aligned} \tag{8.260}$$

根据冯・诺依曼熵的强次可加性（定理 5.39），有

$$\text{H}(\mathcal{W}) - \text{H}(\mathcal{Y}, \mathcal{W}) \leq \text{H}(\mathcal{U}, \mathcal{W}) - \text{H}(\mathcal{Y}, \mathcal{U}, \mathcal{W}), \tag{8.261}$$

因此

$$\text{H}(\tau) - \text{H} \left( (\Phi \circ \Xi_a \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(uu^*) \right) \le \text{H} \left( \Xi_a(\check{\xi}) \right) - \text{H} \left( (\Psi \circ \Xi_a)(\check{\xi}) \right) \quad (8.262)$$

最后，根据概率向量 $p$，可以对(8.262)的两边进行平均，得到

$$\text{H}(\tau) - \sum_{a \in \Sigma} p(a) \text{H} \left( (\Phi \circ \Xi_a \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(uu^*) \right) \le \sum_{a \in \Sigma} p(a) \left( \text{H} \left( \Xi_a(\check{\xi}) \right) - \text{H} \left( (\Psi \circ \Xi_a)(\check{\xi}) \right) \right) \quad (8.263)$$

引理 8.40 因此暗示着

$$\text{H}(\tau) - \sum_{a \in \Sigma} p(a) \text{H} \left( (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(\rho_a) \right) \le \text{H}(\sigma) - \text{H}(\Psi(\sigma)). \quad (8.264)$$

通过冯・诺依曼熵的次可加性（命题 5.10），我们有

$$\text{H} \left( \sum_{a \in \Sigma} p(a) (\Phi \circ \Xi_a \otimes \mathbb{1}_{\text{L}(\mathcal{W})})(uu^*) \right) \le \text{H}(\Phi(\sigma)) + \text{H}(\tau). \quad (8.265)$$

不等式 (8.252) 可以从 (8.264) 和 (8.265) 推出，从而完成了证明。 $\square$

## 纠缠辅助的经典容量定理

最后，将陈述纠缠辅助的经典容量定理，并通过上述引理进行证明。

### 定理 8.44（纠缠辅助的经典容量定理）
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间， $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道。则有

$$\text{C}_{\text{E}}(\Phi) = \max_{\sigma \in \text{D}(\mathcal{X})} \left( \text{H}(\sigma) + \text{I}_{\text{c}}(\sigma; \Phi) \right) \quad (8.266)$$

证明。通过引理 8.41 和 8.43，可以得出结论

$$\begin{aligned} \chi_{\text{E}}(\Phi^{\otimes n}) &\le \max_{\sigma \in \text{D}(\mathcal{X}^{\otimes n})} \left( \text{H}(\sigma) + \text{I}_{\text{c}}(\sigma; \Phi^{\otimes n}) \right) \\ &= n \max_{\sigma \in \text{D}(\mathcal{X})} \left( \text{H}(\sigma) + \text{I}_{\text{c}}(\sigma; \Phi) \right) \end{aligned} \tag{8.267}$$

对于每个正整数 $n$。根据定理 8.31，因此可以得出

$$C_{\text{E}}(\Phi) = \lim_{n \to \infty} \frac{\chi_{\text{E}}\left(\Phi^{\otimes n}\right)}{n} \le \max_{\sigma \in \text{D}(\mathcal{X})} \left( \mathrm{H}(\sigma) + \mathrm{I}_{\text{C}}(\sigma; \Phi) \right). \quad (8.268)$$

对于逆不等式，可以首先选择一个复欧几里得空间 $\mathcal{Z}$ 和一个等距映射 $A \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$，使得

$$\Phi(X) = \text{Tr}_{\mathcal{Z}}(AXA^*) \quad (8.269)$$

对于所有 $X \in \text{L}(\mathcal{X})$ 成立。信道 $\Psi \in \text{C}(\mathcal{X}, \mathcal{Z})$ 定义如下

$$\Psi(X) = \text{Tr}_{\mathcal{Y}}(AXA^*) \quad (8.270)$$

对于所有 $X \in \text{L}(\mathcal{X})$，它与 $\Phi$ 互补，因此命题 8.17 暗示

$$\mathrm{I}_{\text{C}}(\sigma; \Phi) = \mathrm{H}(\Phi(\sigma)) - \mathrm{H}(\Psi(\sigma)) \quad (8.271)$$

对于所有 $\sigma \in \text{D}(\mathcal{X})$ 成立。

设 $\sigma \in \text{D}(\mathcal{X})$ 是任意的密度算子，选择 $\delta > 0$ 任意，选择足够小的 $\varepsilon > 0$ 使得

$$(7 \mathrm{H}(\sigma) + \mathrm{H}(\Phi(\sigma)) + \mathrm{H}(\Psi(\sigma))) \varepsilon < \delta. \quad (8.272)$$

根据引理 8.39，可以得出不等式

$$\frac{1}{n} \left( \mathrm{H}(\omega_{n,\varepsilon}) + \mathrm{H}(\Phi^{\otimes n}(\omega_{n,\varepsilon})) - \mathrm{H}(\Psi^{\otimes n}(\omega_{n,\varepsilon})) \right) \ge \mathrm{H}(\sigma) + \mathrm{H}(\Phi(\sigma)) - \mathrm{H}(\Psi(\sigma)) - \delta \quad (8.273)$$

对于除有限多个正整数 $n$ 之外的所有情况成立，其中

$$\omega_{n,\varepsilon} = \frac{\Lambda_{n,\varepsilon}}{\text{Tr}(\Lambda_{n,\varepsilon})} \quad (8.274)$$

并且 $\Lambda_{n,\varepsilon}$ 表示对于任意固定的 $\sigma$ 的谱分解，$\varepsilon$-强典型投影。根据引理 8.42，可以得出

$$\frac{\chi_{\text{E}}\left(\Phi^{\otimes n}\right)}{n} \ge \mathrm{H}(\sigma) + \mathrm{H}(\Phi(\sigma)) - \mathrm{H}(\Psi(\sigma)) - \delta \quad (8.275)$$

对于除了有限多个正整数 $n$ 之外的所有情况，因此

$$C_{\text{E}}(\Phi) = \lim_{n \to \infty} \frac{\chi_{\text{E}}\left(\Phi^{\otimes n}\right)}{n} \ge \mathrm{H}(\sigma) + \mathrm{H}(\Phi(\sigma)) - \mathrm{H}(\Psi(\sigma)) - \delta. \quad (8.276)$$

由于这个不等式对于所有 $\delta > 0$ 都成立，所以

$$C_{\text{E}}(\Phi) \ge \mathrm{H}(\sigma) + \mathrm{H}(\Phi(\sigma)) - \mathrm{H}(\Psi(\sigma)) = \mathrm{H}(\sigma) + \mathrm{I}_{\text{C}}(\sigma; \Phi) \quad (8.277)$$

并且对于所有 $\sigma \in \text{D}(\mathcal{X})$ 的最大化完成了证明。 $\square$

## 8.2 量子信道上的量子信息

本节关注的是量子信道从发送方传输量子信息到接收方的能力。与前一节考虑的经典容量类似，可以考虑在发送方和接收方共享先验纠缠的情况下，信道的量子容量，以帮助信息传输，以及在没有共享先验纠缠的情况下。

事实证明，量子信道传输量子信息的能力，在所有情况下，都是相同信道的纠缠辅助经典容量的一半。通过在第 6.3.1 节讨论的量子隐形传态和密集编码协议的组合，下面证明了这个事实。由于定理 8.44 已经刻画了纠缠辅助经典容量，因此可以直接得到量子信道传输量子信息的能力的刻画。因此，本节的主要重点是分析量子信道在没有纠缠辅助的情况下传输量子信息的能力。

下面的第一个小节介绍了信道的量子容量的定义，以及信道生成共享纠缠的能力。第二个小节介绍了量子容量定理的证明，该定理刻画了给定信道传输量子信息的能力。

### 8.2.1 量子容量及相关概念的定义

下面介绍了量子信道的量子容量和纠缠生成容量的定义，并证明了这两个量是相等的。还定义了量子信道的纠缠辅助量子容量，并阐明了它与信道的纠缠辅助经典容量之间的相对简单的关系。

### 信道的量子容量

简单来说，信道的量子容量是每次使用该信道时平均能够准确传输的量子比特数。与前一节讨论的容量类似，信道的量子容量是以信息论的术语来定义的，涉及到在可能纠缠的寄存器集合上作用的信道使用的渐近大数量的情况下。

下面给出的量子容量定义使用了一个信道对另一个信道的仿真（定义 8.1）和一个信道对另一个信道的 $\varepsilon$-近似（定义 8.2）的概念。在前一节中使用了使用了一个信道对另一个信道的 $\varepsilon$-近似（定义 8.2）的概念。

**定义 8.45 (信道的量子容量)**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道。还设 $\Gamma = \{0, 1\}$ 表示二进制字母表，$\mathcal{Z} = \mathbb{C}^{\Gamma}$。

- 1. 对于量子信息传输通过 $\Phi$ 的可实现速率 $\alpha \geq 0$, 当且仅当 (i) $\alpha = 0$, 或 (ii) $\alpha > 0$, 并且对于每个正实数 $\varepsilon > 0$, 对于除有限多个正整数 $n$ 之外的所有正整数 $m \leq \alpha n$, 信道 $\Phi^{\otimes n}$ 对恒等信道 $\mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m}$ 的 $\varepsilon$-近似成立。
- 2. $\Phi$ 的量子容量，表示为 $Q(\Phi)$, 被定义为通过 $\Phi$ 进行量子信息传输的所有可实现速率的上确界。

与前一节中考虑的经典容量类似，证明命题 8.4 的论证方式也可以得到量子容量的类似命题。

**命题 8.46**。让 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，让 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道，$k$ 为正整数。有 $Q(\Phi^{\otimes k}) = k Q(\Phi)$。

### 信道的纠缠生成容量

信道的纠缠生成容量与量子容量类似，只是相关任务更加狭窄——通过多次独立使用信道，发送方和接收方旨在建立一个与最大纠缠态具有高保真度的状态，这个状态在他们之间共享。

**定义 8.47 (信道的纠缠生成能力)**。设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道。同时，设 $\Gamma = \{0, 1\}$ 表示二进制字母表，$\mathcal{Z} = \mathbb{C}^{\Gamma}$。

- 1. 对于通过 $\Phi$ 生成纠缠的可实现速率 $\alpha \geq 0$, 当且仅当 (i) $\alpha = 0$, 或 (ii) $\alpha > 0$, 并且对于每个 $\varepsilon > 0$, 对于除有限多个正整数 $n$ 之外的所有正整数 $m \leq \alpha n$, 存在一个状态 $\rho \in \text{D}(\mathcal{X}^{\otimes n} \otimes \mathcal{Z}^{\otimes m})$ 和一个信道 $\Xi \in \text{C}(\mathcal{Y}^{\otimes n}, \mathcal{Z}^{\otimes m})$ 使得
$$F\left(2^{-m} \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m}) \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m})^*, (\Xi \circ \Phi^{\otimes n} \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m})(\rho)\right) \geq 1-\varepsilon . \quad (8.278)$$
- 2. $\Phi$ 的纠缠生成能力，记为 $Q_{\text{EG}}(\Phi)$，定义为通过 $\Phi$ 生成纠缠的所有可实现速率的上确界。

**注 8.48**。对于任意复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，一个单位向量 $y \in \mathcal{Y}$，以及一个信道 $\Psi \in \text{C}(\mathcal{X}, \mathcal{Y})$，当 $\rho$ 是纯态时，保真度 $F(yy^*, \Psi(\rho))$ 对 $\rho \in \text{D}(\mathcal{X})$ 的最大值被实现。由此观察可得，量子信息理论中的量 $Q_{\text{EG}}(\Phi)$ 如果在可实现速率的定义 8.47 中考虑的状态 $\rho \in \text{D}(\mathcal{X}^{\otimes n} \otimes \mathcal{Z}^{\otimes m})$ 被限制为纯态，那么它不会改变。

### 量子容量和纠缠生成容量的等价性

与量子容量相关的任务似乎比与纠缠生成容量相关的任务更加专门化；显然，模拟接近恒等信道的近似允许发送方和接收方生成具有高保真度的共享态与最大纠缠态，但不清楚反过来是否成立。以下定理提供的纠缠生成和恒等信道模拟之间的关系证明了反向蕴含确实成立：任何给定信道的量子容量和纠缠生成容量总是相等的。

**定理 8.49**。设 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间，设 $n$ 为 $\mathcal{Y}$ 的维度，并假设 $\mathcal{Z}$ 的维度 $\leq n/2$。设 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道，设 $u \in \mathcal{X} \otimes \mathcal{Y}$ 为一个单位向量，设 $\varepsilon \geq 0$ 为一个非负实数，并假设不等式

$$F\left(\frac{1}{n} \text{vec}(\mathbb{1}_{\mathcal{Y}}) \text{vec}(\mathbb{1}_{\mathcal{Y}})^*, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(uu^*)\right) \geq 1-\varepsilon \quad (8.279)$$

被满足。则信道 $\Phi$ 模拟了一个 $\delta$-近似于单位信道 $\mathbb{1}_{\text{L}(\mathcal{Z})}$，其中 $\delta=(4 \sqrt{2}) \varepsilon^{1/4}$。

证明。设 $A \in \text{L}(\mathcal{Y}, \mathcal{X})$ 为由方程 $\text{vec}(A) = u$ 定义的算子，并且设

$$A = \sum_{k=1}^r \sqrt{p_k} x_k y_k^* \eqno(8.280)$$

设 $A$ 的奇异值分解为 $U\Sigma V^*$，其中 $U$ 和 $V$ 是酉矩阵，$\Sigma$ 是对角矩阵，$\Sigma$ 的非零元素个数为 $k$，$A$ 的秩为 $k$。设 $\{x_1, \dots, x_r\} \subset \mathcal{X}$ 和 $\{y_1, \dots, y_r\} \subset \mathcal{Y}$ 是正交归一集合，$(p_1, \dots, p_r)$ 是概率向量。定义 $W \in \text{L}(\mathcal{Y}, \mathcal{X})$ 为

$$W = \sum_{k=1}^r x_k y_k^*, \eqno(8.281)$$

定义单位向量 $v \in \mathcal{X} \otimes \mathcal{Y}$ 为

$$v = \frac{1}{\sqrt{r}} \text{vec}(W). \eqno(8.282)$$

根据 fidelity 函数在部分追踪下的单调性，有

$$\begin{aligned} F(u u^*, v v^*) &= \frac{1}{\sqrt{r}} \sum_{k=1}^r \sqrt{p_k} \geq \frac{1}{\sqrt{n}} \sum_{k=1}^r \sqrt{p_k} = F\left(\frac{1}{n} \mathbb{1}_{\mathcal{Y}}, \text{Tr}_{\mathcal{X}}(u u^*)\right) \\ &\geq F\left(\frac{1}{n} \text{vec}(\mathbb{1}_{\mathcal{Y}}) \text{vec}(\mathbb{1}_{\mathcal{Y}})^*, \left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(u u^*)\right) \geq 1 - \varepsilon. \end{aligned} \eqno(8.283)$$

因此，根据定理 3.30 和 3.32，有

$$\begin{aligned} &F\left(\frac{1}{n} \text{vec}(\mathbb{1}_{\mathcal{Y}}) \text{vec}(\mathbb{1}_{\mathcal{Y}})^*, \left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(v v^*)\right) + 1 \\ &\quad \geq F\left(\frac{1}{n} \text{vec}(\mathbb{1}_{\mathcal{Y}}) \text{vec}(\mathbb{1}_{\mathcal{Y}})^*, \left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(u u^*)\right)^2 + F(v v^*, u u^*)^2 \\ &\quad \geq 2(1 - \varepsilon)^2, \end{aligned} \eqno(8.284)$$

因此

$$F\left(\frac{1}{n} \text{vec}(\mathbb{1}_{\mathcal{Y}}) \text{vec}(\mathbb{1}_{\mathcal{Y}})^*, \left(\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})}\right)(v v^*)\right) \geq 1 - 4\varepsilon. \eqno(8.285)$$

接下来，定义一个投影算子 $\Pi_r = W^*W \in \text{Proj}(\mathcal{Y})$ 并定义 $\mathcal{V}_r = \text{im}(\Pi_r)$。对于每个从 $r$ 开始递减到 1 的 $k$ 的选择，选择 $w_k \in \mathcal{V}_k$ 作为使得下列数量最小的单位向量：

$$\alpha_k = \langle w_k w_k^*, \Phi(W w_k w_k^* W^*) \rangle \eqno(8.286)$$

并定义

$$\mathcal{V}_{k-1} = \{z \in \mathcal{V}_k : \langle w_k, z \rangle = 0\}. \eqno(8.287)$$

观察到 $\alpha_1 \ge \alpha_2 \ge \cdots \ge \alpha_r$ 并且 $\{w_1, \dots, w_k\}$ 是一个正交归一基底。对于每个 $k \in \{1, \dots, r\}$，成立：

$$v = \frac{1}{\sqrt{r}} (W \otimes \mathbb{1}_{\mathcal{Y}}) \text{vec}(\Pi_r) = \frac{1}{\sqrt{r}} \sum_{k=1}^r Ww_k \otimes \overline{w_k}. \eqno(8.288)$$

在这一点上，计算表明：

$$\begin{aligned} &F\left(\frac{1}{n} \text{vec}(\mathbb{1}_{\mathcal{Y}}) \text{vec}(\mathbb{1}_{\mathcal{Y}})^*, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(vv^*)\right)^2 \\ &\quad = \frac{1}{nr} \sum_{j,k \in \{1, \dots, r\}} \langle w_jw_k^*, \Phi(Ww_jw_k^*W^*) \rangle. \end{aligned} \eqno(8.289)$$

通过 $\Phi$ 的完全正定性，可以得出结论：

$$\begin{aligned} |\langle w_jw_k^*, \Phi(Ww_jw_k^*W^*) \rangle| &\le \sqrt{\langle w_jw_j^*, \Phi(Ww_jw_j^*W^*) \rangle} \sqrt{\langle w_kw_k^*, \Phi(Ww_kw_k^*W^*) \rangle} \\ &= \sqrt{\alpha_j \alpha_k}, \end{aligned} \eqno(8.290)$$

对于每个选择的 $j,k \in \{1, \dots, r\}$。因此，根据三角不等式，可以得出结论：

$$F\left(\frac{1}{n} \text{vec}(\mathbb{1}_{\mathcal{Y}}) \text{vec}(\mathbb{1}_{\mathcal{Y}})^*, (\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Y})})(vv^*)\right) \le \frac{1}{\sqrt{nr}} \sum_{k=1}^r \sqrt{\alpha_k}. \eqno(8.291)$$

应用柯西-施瓦茨不等式，可以得到：

$$\frac{1}{\sqrt{nr}} \sum_{k=1}^r \sqrt{\alpha_k} \le \sqrt{\frac{1}{n} \sum_{k=1}^r \alpha_k}, \eqno(8.292)$$

因此

$$\frac{1}{n} \sum_{k=1}^r \alpha_k \ge (1-4\varepsilon)^2 \ge 1-8\varepsilon. \eqno(8.293)$$

现在选择 $m \in \{0, \dots, r\}$ 使得它满足 $\alpha_k \ge 1 - 16\varepsilon$ 对于所有 $k \le m$。根据 (8.293)，必然成立 $m \ge n/2$。根据值 $\alpha_1, \dots, \alpha_r$ 的定义，可以得出结论：

$$\langle ww^*, \Phi(Www^*W^*) \rangle \ge 1-16\varepsilon \eqno(8.294)$$

对于每个单位向量 $w \in \mathcal{V}_m$。最后，设 $V \in \text{U}(\mathcal{Z}, \mathcal{Y})$ 是任意满足 $\text{im}(V) \subseteq \mathcal{V}_m$ 的等距映射。这样的等距映射存在是因为假设 $\dim(\mathcal{Z}) \leq n/2$ 以及 $n/2 \leq m = \dim(\mathcal{V}_m)$。$\Xi_{\text{E}} \in \text{C}(\mathcal{Z}, \mathcal{X})$ 和 $\Xi_{\text{D}} \in \text{C}(\mathcal{Y}, \mathcal{Z})$ 是形式如下的通道：

$$\Xi_{\text{E}}(Z) = WVZV^*W^* + \Psi_{\text{E}}(Z) \text{ 和 } \Xi_{\text{D}}(Y) = V^*YV + \Psi_{\text{D}}(Y), \eqno(8.295)$$

对于所有 $Z \in \text{L}(\mathcal{Z})$ 和 $Y \in \text{L}(\mathcal{Y})$，其中 $\Psi_{\text{E}} \in \text{CP}(\mathcal{Z}, \mathcal{X})$ 和 $\Psi_{\text{D}} \in \text{CP}(\mathcal{Y}, \mathcal{Z})$ 是完全正映射，使得 $\Xi_{\text{E}}$ 和 $\Xi_{\text{D}}$ 是保迹的。对于每个单位向量 $z \in \mathcal{Z}$，有

$$\langle zz^*, (\Xi_{\text{D}} \Phi \Xi_{\text{E}})(zz^*) \rangle \geq \langle Vzz^*V^*, \Phi(WVzz^*V^*W^*) \rangle \geq 1 - 16\varepsilon, \eqno(8.296)$$

因此有

$$\|zz^* - (\Xi_{\text{D}} \Phi \Xi_{\text{E}})(zz^*)\|_1 \leq 8\sqrt{\varepsilon} \eqno(8.297)$$

根据 Fuchs–van de Graaf 不等式之一（定理 3.36），应用定理 3.58，可以得出

$$\|\Xi_{\text{D}} \Phi \Xi_{\text{E}} - \mathbb{1}_{\text{L}(\mathcal{Z})}\|_1 \leq (4\sqrt{2})\varepsilon^{\frac{1}{4}}, \eqno(8.298)$$

证明完成。$\square$

## 定理 8.50
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道。通道 $\Phi$ 的量子容量和纠缠生成容量相等：$\text{Q}(\Phi) = \text{Q}_{\text{E}}(\Phi)$。

证明。首先证明 $\text{Q}(\Phi) \leq \text{Q}_{\text{E}}(\Phi)$，这是直接的。如果 $\Phi$ 的量子容量为零，则没有什么可证明的，因此假设 $\text{Q}(\Phi) > 0$。设 $\alpha > 0$ 为通过 $\Phi$ 进行量子信息传输的可实现速率，并选择任意 $\varepsilon > 0$。

设置 $\Gamma = \{0, 1\}$ 和 $\mathcal{Z} = \mathbb{C}^\Gamma$，因此通道 $\Phi^{\otimes n}$ 模拟了一个 $\varepsilon$-近似于单位通道 $\mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m}$。对于除有限多个正整数 $n$ 和所有正整数 $m \leq \alpha n$ 之外的所有情况，必须存在通道 $\Xi_{\text{E}} \in \text{C}(\mathcal{Z}^{\otimes m}, \mathcal{X}^{\otimes n})$ 和 $\Xi_{\text{D}} \in \text{C}(\mathcal{Y}^{\otimes n}, \mathcal{Z}^{\otimes m})$ 使得

$$\|\Xi_{\text{D}} \Phi^{\otimes n} \Xi_{\text{E}} - \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m}\|_1 < \varepsilon. \eqno(8.299)$$

假设 $n$ 和 $m$ 是正整数，存在这样的通道，可以考虑密度算子

$$\tau = 2^{-m} \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m}) \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m})^* \text{ 和 } \rho = (\Xi_{\text{E}} \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m})(\tau), \eqno(8.300)$$

以及通道 $\Xi = \Xi_{\text{D}}$。Fuchs–van de Graaf 不等式之一（定理 3.36）暗示

$$\begin{aligned} F\left(\tau, (\Xi \Phi^{\otimes n} \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m})(\rho)\right) &= F\left(\tau, (\Xi_{\text{D}} \Phi^{\otimes n} \Xi_{\text{E}} \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m})(\tau)\right) \\ &\geq 1 - \frac{1}{2} \left\| (\Xi_{\text{D}} \Phi^{\otimes n} \Xi_{\text{E}} \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m})(\tau) - \tau \right\|_1 \geq 1 - \frac{\varepsilon}{2}. \end{aligned} \eqno(8.301)$$

由于对于除有限多个正整数 $n$ 和所有正整数 $m \leq \alpha n$ 以外的所有情况都成立，因此 $\alpha$ 是通过 $\Phi$ 生成纠缠的可达速率。对于通过 $\Phi$ 进行量子通信的所有可达速率 $\alpha$ 取上确界，得到 $Q(\Phi) \leq Q_{\text{E}}(\Phi)$。

还需要证明 $Q_{\text{E}}(\Phi) \leq Q(\Phi)$。至于刚刚证明的逆不等式，如果 $Q_{\text{E}}(\Phi) = 0$ 成立，则没有什么需要证明的，因此假设 $Q_{\text{E}}(\Phi) > 0$ 成立。设 $\alpha > 0$ 为通过 $\Phi$ 实现纠缠生成的可达速率，并任意选择 $\beta \in (0, \alpha)$。将证明 $\beta$ 是通过 $\Phi$ 进行量子通信的可达速率。所需的关系 $Q_{\text{E}}(\Phi) \leq Q(\Phi)$ 通过对通过 $\Phi$ 实现纠缠生成的所有可达速率 $\alpha$ 和所有 $\beta \in (0, \alpha)$ 取上确界，得到 $Q_{\text{E}}(\Phi) \leq Q(\Phi)$。

任意选择 $\varepsilon > 0$，并选择 $\delta = \varepsilon^4/1024$，使得 $(4\sqrt{2})\delta^{\frac{1}{4}} = \varepsilon$。对于除了有限多个正整数 $n$ 和所有正整数 $m \leq \alpha n$ 之外，存在一个状态 $\rho \in \text{D}(\mathcal{X}^{\otimes n} \otimes \mathcal{Z}^{\otimes m})$ 和一个通道 $\Xi \in \text{C}(\mathcal{Y}^{\otimes n}, \mathcal{Z}^{\otimes m})$，使得

$$F(2^{-m} \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m}) \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m})^*, (\Xi \Phi^{\otimes n} \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m})(\rho)) \geq 1 - \delta. \eqno(8.302)$$

固定 $n$ 和 $m \leq \alpha n$ 为满足此条件的正整数，并观察函数

$$\begin{aligned} \rho \to F(2^{-m} \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m}) \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m})^*, (\Xi \Phi^{\otimes n} \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m})(\rho))^2 \\ = \langle 2^{-m} \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m}) \text{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m})^*, (\Xi \Phi^{\otimes n} \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m})(\rho) \rangle \end{aligned} \eqno(8.303)$$

必须在纯态上达到其最大值（对于所有密度算子）。

因此，必须存在一个单位向量 $u \in \mathcal{X}^{\otimes n} \otimes \mathcal{Z}^{\otimes m}$，使得不等式 (8.302) 在 $\rho = uu^*$ 时成立。根据定理 8.49，可以得出 $\Phi^{\otimes n}$ 模拟一个 $\epsilon$-逼近恒等通道 $\mathbb{1}_{\mathcal{L}(\mathcal{Z})}^{\otimes K}$ 对于每个正整数 $K \le M - 1$。在假设 $n \ge 1/(\alpha - \beta)$ 下，有 $\beta n \le \alpha n - 1$。因此，对于除了有限多个正整数 $n$ 和所有正整数 $K \le \beta n$ 之外的所有情况，$\Phi^{\otimes n}$ 模拟一个 $\epsilon$-逼近恒等通道 $\mathbb{1}_{\mathcal{L}(\mathcal{Z})}^{\otimes K}$。由于 $\epsilon > 0$ 是任意选择的，因此可以得出 $\beta$ 是通过 $\Phi$ 进行量子通信的可实现速率，这完成了证明。 $\square$

## 信道的纠缠辅助量子容量

信道的纠缠辅助量子容量，将会被证明等于其纠缠辅助经典容量的一半，可以形式化地定义如下。

### 定义 8.51 (通道的纠缠辅助量子容量)

设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道。同时，设 $\Gamma = \{0, 1\}$ 表示二进制字母表，$\mathcal{Z} = \mathbb{C}^{\Gamma}$。

- 1. 对于通过 $\Phi$ 进行纠缠辅助量子信息传输的可实现速率 $\alpha \ge 0$，当且仅当 (i) $\alpha = 0$，或 (ii) $\alpha > 0$ 并且对于每个正实数 $\epsilon > 0$，对于除有限多个正整数 $n$ 之外的所有正整数 $m \le \alpha n$，通道 $\Phi^{\otimes n}$ 在纠缠的帮助下模拟了一个 $\epsilon$-近似于单位通道 $\mathbb{1}_{\mathcal{L}(\mathcal{Z})}^{\otimes m}$。
- 2. 纠缠辅助的量子容量 $\Phi$，记为 $Q_{\text{E}}(\Phi)$，是通过 $\Phi$ 进行纠缠辅助量子信息传输的所有可实现速率的上确界。

### 命题 8.52

设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道。则有
$$Q_{\text{E}}(\Phi) = \frac{1}{2} C_{\text{E}}(\Phi). \eqno{(8.304)}$$

证明。假设 $\alpha$ 是通过 $\Phi$ 进行纠缠辅助经典通信的可实现速率。如果 $\alpha = 0$，则 $\alpha / 2$ 显然是通过 $\Phi$ 进行纠缠辅助量子信息传输的可实现速率。观察到，如果 $\alpha > 0$，则对于所有实数 $\delta \in (0, \alpha/2)$，$\alpha/2 - \delta$ 是一个可实现速率。对于所有可实现速率 $\alpha$ 取上确界，通过 $\Phi$ 和在所有 $\delta \in(0, \alpha / 2)$ 上的下确界，可以获得通过纠缠辅助的经典通信
$$Q_{\mathrm{E}}(\Phi) \geq \frac{1}{2} C_{\mathrm{E}}(\Phi) . \quad (8.305)$$

假设 $n$ 和 $m \leq \alpha n$ 是正整数，$\varepsilon>0$ 是正实数，使得 $\Phi^{\otimes n}$ 对通道 $\Delta^{\otimes m}$ 进行 $\varepsilon$-近似模拟，其中 $\Delta \in \mathrm{C}(\mathcal{Z})$ 表示通常的完全退相干通道。让 $k=\lfloor m / 2\rfloor$，并考虑最大纠缠态
$$\tau=2^{-k} \operatorname{vec}\left(\mathbb{1}_{\mathcal{Z}}^{\otimes k}\right) \operatorname{vec}\left(\mathbb{1}_{\mathcal{Z}}^{\otimes k}\right)^* . \quad (8.306)$$

通过将用于模拟 $\Delta^{\otimes m}$ 的 $\Phi^{\otimes n}$ 与状态 $\zeta$ 进行张量乘积，可以通过传统的传送协议（参见第 6.3.1 节的例子 6.56）定义一个新的通道 $\Psi \in \mathrm{C}\left(\mathcal{Z}^{\otimes k}\right)$，但是传送所需的经典通信通道被替换为由 $\Phi^{\otimes n}$ 模拟的 $\Delta^{\otimes m}$ 的 $\varepsilon$-近似。成立的是 $\Psi$ 是对恒等通道 $\mathbb{1}_{\mathcal{Z}}^{\otimes k}$ 的 $\varepsilon$-近似。

因此，对于所有 $\varepsilon>0$，对于除有限多个值之外的所有值 $n$，并且对于所有 $k \leq(\alpha n-1) / 2$，$\Phi^{\otimes n}$ 通过纠缠的帮助模拟了一个 $\varepsilon$-近似于恒等通道 $\mathbb{1}_{\mathrm{L}(\mathcal{Z})}^{\otimes k}$。对于每个 $\delta \in(0, \alpha / 2)$，因此 $\alpha / 2-\delta$ 是通过 $\Phi$ 实现的纠缠辅助量子通信的可达速率，如所需。

现在假设 $\alpha$ 是通过 $\Phi$ 实现的纠缠辅助量子通信的可达速率。将证明 $2 \alpha$ 是通过 $\Phi$ 实现的纠缠辅助经典通信的可达速率。在 $\alpha=0$ 的情况下，这个陈述是平凡的，因此假设 $\alpha>0$。证明基本上与刚才考虑的逆方向相同，只是用密集编码替换了远程传输。

假设 $n$ 和 $m \leq \alpha n$ 是正整数，$\varepsilon>0$ 是正实数，使得 $\Phi^{\otimes n}$ 近似于 $\mathbb{1}_{\mathrm{L}(\mathcal{Z})}^{\otimes m}$ 的 $\varepsilon$-近似，使用最大纠缠态
$$\tau=2^{-m} \operatorname{vec}\left(\mathbb{1}_{\mathcal{Z}}^{\otimes m}\right) \operatorname{vec}\left(\mathbb{1}_{\mathcal{Z}}^{\otimes m}\right)^*, \quad (8.307)$$
与用于模拟 $\mathbb{1}_{\mathrm{L}(\mathcal{Z})}^{\otimes m}$ 的状态 $\zeta$ 进行张量积。通过传统的密集编码协议（参见第 6.3.1 节的例子 6.61），可以定义一个新的通道 $\Psi \in \mathrm{C}\left(\mathcal{Z}^{\otimes 2 m}\right)$，其中量子通道所需的密集编码被替换为由 $\Phi^{\otimes n}$ 模拟的通道 $\mathbb{1}_{\mathrm{L}(\mathcal{Z})}^{\otimes m}$ 的 $\varepsilon$-近似。成立的是 $\Psi$ 是 $\Delta^{\otimes 2m}$ 的 $\varepsilon$-近似。

因此，对于所有 $\varepsilon > 0$，对于除了有限多个值的所有 $n$，以及对于所有 $m \le \alpha n$，$\Phi^{\otimes n}$ 模拟了一个 $\varepsilon$-近似的信道 $\Delta^{\otimes 2m}$，这意味着 $2\alpha$ 是通过 $\Phi$ 进行辅助纠缠的经典通信的可实现速率。不等式
$$C_{\mathrm{E}}(\Phi) \ge 2 Q_{\mathrm{E}}(\Phi) \qquad (8.308)$$
是通过对所有可实现速率 $\alpha$ 进行极大化得到的。因此，等式 (8.304) 成立，证明完成。 $\square$

### 8.2.2 量子容量定理

本小节的目的是陈述并证明量子容量定理，该定理给出了给定信道的量子容量的表达式。类似于 Holevo-Schumacher-Westmoreland 定理（定理 8.30），从量子容量定理得到的表达式包括对给定信道使用次数逐渐增加的正则化。

接下来的小节包括了各种引理的陈述和证明，这些引理将用于证明量子容量定理，以及该定理本身的陈述和证明。

## 解耦引理

用于证明量子容量定理的几个引理中的第一个涉及一种被称为解耦的现象。简单来说，这是一种现象，即足够嘈杂的信道对其输入空间的随机选取的子空间的作用不仅会破坏与辅助系统的纠缠，还会破坏经典相关性。下面的引理证明了一个与此类似的事实，该事实专门针对手头的任务。

### 引理 8.53

让 $\mathcal{X}, \mathcal{Y}, \mathcal{W}$ 和 $\mathcal{Z}$ 为复欧几里得空间，令 $n = \dim(\mathcal{X})$ 和 $m = \dim(\mathcal{Z})$，且 $m \le n \le \dim(\mathcal{Y} \otimes \mathcal{W})$。此外，假设 $V \in \mathrm{U}(\mathcal{Z}, \mathcal{X})$ 和 $A \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{W})$ 是等距映射，并且对于每个酉算子 $U \in \mathrm{U}(\mathcal{X})$，密度算子 $\tilde{\xi} \in \mathrm{D}(\mathcal{W} \otimes \mathcal{X})$ 和 $\rho_U \in \mathrm{D}(\mathcal{W} \otimes \mathcal{Z})$ 定义如下：
$$
\begin{aligned}
\tilde{\xi} & = \frac{1}{n} \operatorname{Tr}_{\mathcal{Y}}\left(\operatorname{vec}(A) \operatorname{vec}(A)^*\right) \\
\rho_U & = \frac{1}{m} \operatorname{Tr}_{\mathcal{Y}}\left(\operatorname{vec}(A U V) \operatorname{vec}(A U V)^*\right)
\end{aligned} \eqno(8.309)
$$
有以下关系
$$
\int\left\|\rho_U-\operatorname{Tr}_{\mathcal{Z}}\left(\rho_U\right) \otimes \omega\right\|_2^2 \mathrm{d} \eta(U) \leq \operatorname{Tr}\left(\tilde{\xi}^2\right), \eqno(8.310)
$$
其中 $\eta$ 表示 $\mathrm{U}(\mathcal{X})$ 上的哈尔测度，$\omega \in \mathrm{D}(\mathcal{Z})$ 表示完全混合态。

证明。首先观察到
$$
\left\|\rho_U-\operatorname{Tr}_{\mathcal{Z}}\left(\rho_U\right) \otimes \omega\right\|_2^2=\operatorname{Tr}\left(\rho_U^2\right)-\frac{1}{m} \operatorname{Tr}\left(\left(\operatorname{Tr}_{\mathcal{Z}}\left(\rho_U\right)\right)^2\right) . \eqno(8.311)
$$
引理要求对表示为 (8.311) 的表达式的积分进行界限，并为了实现这个目标，方程右边的两个项将分别进行积分。

为了对 (8.311) 右边的第一项进行积分，让 $\Gamma$ 为字母表，$y = \mathbb{C}^{\Gamma}$，定义 $B_a = e_a^* \otimes \mathbb{1}_{\mathcal{W}}$ 对于每个 $a \in \Gamma$，观察到
$$
\rho_U = \frac{1}{m} \sum_{a \in \Gamma} \operatorname{vec}(B_a U V) \operatorname{vec}(B_a U V)^* . \eqno(8.312)
$$
因此成立
$$
\begin{aligned}
\operatorname{Tr}\left(\rho_U^2\right) & = \frac{1}{m^2} \sum_{a, b \in \Gamma}\left|\operatorname{Tr}\left(V^* U^* B_a^* B_b U V\right)\right|^2 \\
& = \frac{1}{m^2} \sum_{a, b \in \Gamma} \operatorname{Tr}\left(V^* U^* B_a^* B_b U V \otimes V^* U^* B_b^* B_a U V\right) \\
& = \left\langle U V V^* U^* \otimes U V V^* U^*, \frac{1}{m^2} \sum_{a, b \in \Gamma} B_b B_a^* \otimes B_a B_b^* \right\rangle .
\end{aligned} \eqno(8.313)
$$
对于所有 $U \in \mathrm{U}(\mathcal{X})$ 积分得到
$$
\int \operatorname{Tr}\left(\rho_U^2\right) \mathrm{d} \eta(U) = \left\langle \Xi(V V^* \otimes V V^*), \frac{1}{m^2} \sum_{a, b \in \Gamma} B_b B_a^* \otimes B_a B_b^* \right\rangle, \eqno(8.314)
$$
对于 $\Xi \in \text{C}(\mathcal{X} \otimes \mathcal{X})$ 表示 Werner 扭曲通道（见前一章第 7.26 例）。利用表达式
$$\Xi(X) = \frac{2}{n(n+1)} \langle \Pi_{\mathcal{X} \text{\textcircled{s}} \mathcal{X}}, X \rangle \Pi_{\mathcal{X} \text{\textcircled{s}} \mathcal{X}} + \frac{2}{n(n-1)} \langle \Pi_{\mathcal{X} \text{\textcircled{a}} \mathcal{X}}, X \rangle \Pi_{\mathcal{X} \text{\textcircled{a}} \mathcal{X}}, \quad (8.315)$$
对于每个 $X \in \text{L}(\mathcal{X} \otimes \mathcal{X})$ 成立，并观察方程
$$\begin{aligned} \langle \Pi_{\mathcal{X} \text{\textcircled{s}} \mathcal{X}}, VV^* \otimes VV^* \rangle &= \frac{m(m+1)}{2}, & (8.316) \\ \langle \Pi_{\mathcal{X} \text{\textcircled{a}} \mathcal{X}}, VV^* \otimes VV^* \rangle &= \frac{m(m-1)}{2}, & (8.317) \end{aligned}$$
由此可得
$$ \int \text{Tr}(\rho_U^2) d\eta(U) = \left\langle \frac{m(m+1)}{n(n+1)} \Pi_{\mathcal{X} \text{\textcircled{s}} \mathcal{X}} + \frac{m(m-1)}{n(n-1)} \Pi_{\mathcal{X} \text{\textcircled{a}} \mathcal{X}}, \frac{1}{m^2} \sum_{a,b \in \Gamma} B_b B_a^* \otimes B_a B_b^* \right\rangle. \quad (8.318)$$

可以使用类似的方法来计算 (8.311) 右侧的第二项。特别地，有 $\text{Tr}_{\mathcal{Z}}(\rho_U) =$
$$\frac{1}{m} \sum_{a \in \Gamma} B_a UVV^* U^* B_a^*, \quad (8.319)$$
因此
$$\begin{aligned} \text{Tr}\left(\left(\text{Tr}_{\mathcal{Z}}(\rho_U)\right)^2\right) &= \frac{1}{m^2} \sum_{a,b \in \Gamma} \text{Tr}\left(V^* U^* B_a^* B_b UVV^* U^* B_b^* B_a UV\right) \\ &= \left\langle W_{\mathcal{Z}}, \frac{1}{m^2} \sum_{a,b \in \Gamma} V^* U^* B_a^* B_b UV \otimes V^* U^* B_b^* B_a UV \right\rangle \\ &= \left\langle (UV \otimes UV) W_{\mathcal{Z}} (UV \otimes UV)^*, \frac{1}{m^2} \sum_{a,b \in \Gamma} B_b B_a^* \otimes B_a B_b^* \right\rangle, \end{aligned} \quad (8.320)$$
其中 $W_{\mathcal{Z}} \in \text{U}(\mathcal{Z} \otimes \mathcal{Z})$ 表示 $\mathcal{Z} \otimes \mathcal{Z}$ 上的交换算符，第二个等式使用了 $\langle W_{\mathcal{Z}}, X \otimes Y \rangle = \text{Tr}(XY)$。对所有 $U \in \text{U}(\mathcal{X})$ 进行积分产生
$$ \int \text{Tr}\left(\left(\text{Tr}_{\mathcal{Z}}(\rho_U)\right)^2\right) d\eta(U) = \left\langle \Xi\left((V \otimes V) W_{\mathcal{Z}} (V \otimes V)^*\right), \frac{1}{m^2} \sum_{a,b \in \Gamma} B_b B_a^* \otimes B_a B_b^* \right\rangle. \quad (8.321)$$

通过利用方程

$$\begin{aligned} \left\langle\Pi_{\mathfrak{X} \vee \mathfrak{X}},(V \otimes V) W_{\mathbb{Z}}(V \otimes V)^{*}\right\rangle & =\frac{m(m+1)}{2}, \\ \left\langle\Pi_{\mathfrak{X} \wedge \mathfrak{X}},(V \otimes V) W_{\mathbb{Z}}(V \otimes V)^{*}\right\rangle & =-\frac{m(m-1)}{2}, \end{aligned} \quad (8.322)$$

通过进行类似的计算，可以得到

$$\begin{aligned} & \int \operatorname{Tr}\left(\left(\operatorname{Tr}_{\mathbb{Z}}\left(\rho_{U}\right)\right)^{2}\right) \mathrm{d} \eta(U) \\ & \quad=\left\langle\frac{m(m+1)}{n(n+1)} \Pi_{\mathfrak{X} \vee \mathfrak{X}}-\frac{m(m-1)}{n(n-1)} \Pi_{\mathfrak{X} \wedge \mathfrak{X}}, \frac{1}{m^{2}} \sum_{a, b \in \Gamma} B_{a} \otimes B_{b}^{*} B_{a}\right\rangle . \end{aligned} \quad (8.323)$$

结合 (8.318) 和 (8.323)，再加上一些代数运算，可以得出

$$\begin{aligned} & \int\left\|\rho_{U}-\operatorname{Tr}_{\mathbb{Z}}\left(\rho_{U}\right) \otimes \omega\right\|_{2}^{2} \mathrm{~d} \eta(U) \\ & \quad=\frac{m^{2}-1}{n^{2}-1}\left\langle\mathbb{1}_{\mathfrak{X}} \otimes \mathbb{1}_{\mathfrak{X}}-\frac{1}{n} W_{\mathfrak{X}}, \frac{1}{m^{2}} \sum_{a, b \in \Gamma} B_{a} \otimes B_{b}^{*} B_{a}\right\rangle, \end{aligned} \quad (8.324)$$

其中 $W_{\mathfrak{X}}$ 表示对 $\mathfrak{X} \otimes \mathfrak{X}$ 进行交换的算符。通过类似于上面的 (8.313) 和 (8.320) 的计算，但是将 $U$ 和 $V$ 替换为 $\mathbb{1}_{\mathfrak{X}}$，可以验证

$$\operatorname{Tr}\left(\tilde{\zeta}^{2}\right)=\frac{1}{n^{2}} \operatorname{Tr}\left(\sum_{a, b \in \Gamma} B_{a} \otimes B_{b}^{*} B_{a}\right) \quad (8.325)$$

和

$$\operatorname{Tr}\left(\left(\operatorname{Tr}_{\mathfrak{X}}(\tilde{\zeta})\right)^{2}\right)=\frac{1}{n^{2}}\left\langle W_{\mathfrak{X}}, \sum_{a, b \in \Gamma} B_{a} \otimes B_{b}^{*} B_{a}\right\rangle . \quad (8.326)$$

因此，

$$\begin{aligned} & \int\left\|\rho_{U}-\operatorname{Tr}_{\mathbb{Z}}\left(\rho_{U}\right) \otimes \omega\right\|_{2}^{2} \mathrm{~d} \eta(U) \\ & \quad=\frac{1-m^{-2}}{1-n^{-2}}\left(\operatorname{Tr}\left(\tilde{\zeta}^{2}\right)-\frac{1}{n} \operatorname{Tr}\left(\left(\operatorname{Tr}_{\mathfrak{X}}(\tilde{\zeta})\right)^{2}\right)\right) \leq \operatorname{Tr}\left(\tilde{\zeta}^{2}\right), \end{aligned} \quad (8.327)$$

如所需。 $\square$

## 关于纠缠生成解码保真度的下界

在量子容量定理的证明中，使用了下一个引理，用于推断纠缠生成任务的解码通道的存在。这个推断基于一个涉及纠缠生成通道的 Stinespring 表示的计算。

**引理 8.54.** 设 $\mathcal{X}, \mathcal{Y}, \mathcal{W}$ 和 $\mathcal{Z}$ 为复欧几里得空间，设 $m = \dim(\mathcal{Z})$，且假设 $m \le \dim(\mathcal{X}) \le \dim(\mathcal{Y} \otimes \mathcal{W})$。还设 $A \in \text{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{W})$ 和 $V \in \text{U}(\mathcal{Z}, \mathcal{X})$ 为等距映射，设 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为定义的通道：

$$\Phi(X) = \operatorname{Tr}_{\mathcal{W}} (AXA^*) \quad (8.328)$$

对于所有 $X \in \text{L}(\mathcal{X})$，让 $\rho \in \text{D}(\mathcal{W} \otimes \mathcal{Z})$ 表示定义为的状态

$$\rho = \frac{1}{m} \operatorname{Tr}_{\mathcal{Y}} \left( \operatorname{vec}(AV) \operatorname{vec}(AV)^* \right) \quad (8.329)$$

并且让 $\omega \in \text{D}(\mathcal{Z})$ 表示在 $\mathcal{Z}$ 上的完全混合态。存在一个通道 $\Xi \in \text{C}(\mathcal{Y}, \mathcal{Z})$ 使得

$$F \left( \frac{1}{m} \operatorname{vec}(\mathbb{1}_{\mathcal{Z}}) \operatorname{vec}(\mathbb{1}_{\mathcal{Z}})^*, \frac{1}{m} (\Xi\Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(\operatorname{vec}(V) \operatorname{vec}(V)^*) \right) \ge F(\rho, \operatorname{Tr}_{\mathcal{Z}}(\rho) \otimes \omega) \quad (8.330)$$

证明。让 $\mathcal{V}$ 是一个足够大维度的复欧几里得空间，满足不等式 $\dim(\mathcal{V}) \ge \dim(\mathcal{W})$ 和 $\dim(\mathcal{V} \otimes \mathcal{Z}) \ge \dim(\mathcal{Y})$，并且让 $B \in \text{L}(\mathcal{W}, \mathcal{V})$ 是一个算子，使得 $\operatorname{Tr}_{\mathcal{V}}(\operatorname{vec}(B) \operatorname{vec}(B)^*) = \operatorname{Tr}_{\mathcal{Z}}(\rho)$。对于向量

$$u = \frac{1}{\sqrt{m}} \operatorname{vec}(B \otimes \mathbb{1}_{\mathcal{Z}}) \in (\mathcal{V} \otimes \mathcal{Z}) \otimes (\mathcal{W} \otimes \mathcal{Z}), \quad (8.331)$$

则有 $\operatorname{Tr}_{\mathcal{V} \otimes \mathcal{Z}}(uu^*) = \operatorname{Tr}_{\mathcal{Z}}(\rho) \otimes \omega$。很明显，该向量

$$v = \frac{1}{\sqrt{m}} \operatorname{vec}(AV) \in \mathcal{Y} \otimes \mathcal{W} \otimes \mathcal{Z} \quad (8.332)$$

满足 $\operatorname{Tr}_{\mathcal{Y}}(vv^*) = \rho$，因此根据 Uhlmann 定理（定理 3.23），存在一个等距映射 $W \in \text{U}(\mathcal{Y}, \mathcal{V} \otimes \mathcal{Z})$ 使得

$$F(\rho, \operatorname{Tr}_{\mathcal{Z}}(\rho) \otimes \omega) = | \langle u, (W \otimes \mathbb{1}_{\mathcal{W} \otimes \mathcal{Z}}) v \rangle | \quad (8.333)$$

现在定义一个通道 $\Xi \in \text{C}(\mathcal{Y}, \mathcal{Z})$ 为

$$\Xi(Y) = \operatorname{Tr}_{\mathcal{V}}(WYW^*) \quad (8.334)$$

对于每个 $Y \in \text{L}(\mathcal{Y})$。根据偏迹下保真度的单调性（这是定理 3.30 的特例），有

$$\begin{aligned} & F\left(\rho, \operatorname{Tr}_{\mathcal{Z}}(\rho) \otimes \omega\right) \\ &= F\left(uu^*, (W \otimes \mathbb{1}_{\mathcal{W} \otimes \mathcal{Z}}) vv^* (W \otimes \mathbb{1}_{\mathcal{W} \otimes \mathcal{Z}})^*\right) \\ &\leq F\left(\operatorname{Tr}_{\mathcal{V}}\left(\operatorname{Tr}_{\mathcal{W}}(uu^*)\right), \frac{1}{m} (\Xi \Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(\operatorname{vec}(V)\operatorname{vec}(V)^*)\right) \\ &= F\left(\frac{1}{m} \operatorname{vec}(\mathbb{1}_{\mathcal{Z}})\operatorname{vec}(\mathbb{1}_{\mathcal{Z}})^*, \frac{1}{m} (\Xi \Phi \otimes \mathbb{1}_{\text{L}(\mathcal{Z})})(\operatorname{vec}(V)\operatorname{vec}(V)^*)\right) . \end{aligned} \quad (8.335)$$

该通道 $\Xi$ 因此满足引理的要求。 $\square$

## 量子容量定理所需的两个附加引理

接下来的两个引理是技术事实，将在量子容量定理的证明中使用。第一个引理涉及将一个满足特定条件的等距映射近似为另一个等距映射，第二个引理是关于哈尔测度的一般事实。

**引理 8.55.** 设 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{W}$ 为复欧几里得空间，设 $A \in \text{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{W})$ 为等距映射，设 $\Lambda \in \operatorname{Proj}(\mathcal{Y})$ 和 $\Pi \in \operatorname{Proj}(\mathcal{W})$ 为投影算子，且设 $\varepsilon \in (0, 1/4)$ 为正实数。还设 $n = \dim(\mathcal{X})$，并假设满足以下约束条件：

$$\langle \Lambda \otimes \Pi, AA^* \rangle \geq (1 - \varepsilon)n \quad (8.336)$$

和

$$2\operatorname{rank}(\Pi) \leq \dim(\mathcal{W}) \quad (8.337)$$

存在一个等距映射 $B \in \text{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{W})$ 使得：

- 1. $\|A - B\|_2 < 3\varepsilon^{1/4}\sqrt{n}$,
- 2. $\operatorname{Tr}_{\mathcal{W}}(BB^*) \leq 4\Lambda \operatorname{Tr}_{\mathcal{W}}(AA^*)\Lambda$, 并且
- 3. $\operatorname{rank}(\operatorname{Tr}_{\mathcal{Y}}(BB^*)) \leq 2\operatorname{rank}(\Pi)$.

证明。通过奇异值分解，可以写成

$$(\Lambda \otimes \Pi) A = \sum_{k=1}^n s_k u_k x_k^* \quad (8.338)$$ 

对于 $\mathcal{X}$ 的正交基 $\{x_1, \dots, x_n\}$，$\mathcal{Y} \otimes \mathcal{W}$ 的正交向量集合 $\{u_1, \dots, u_n\}$，以及一个非负实数集合 $\{s_1, \dots, s_n\} \subset [0, 1]$。有以下关系成立：

$$\sum_{k=1}^n s_k^2 = \left\langle \Lambda \otimes \Pi, AA^* \right\rangle \ge (1 - \varepsilon)n. \quad (8.339)$$ 

定义 $\Gamma \subseteq \{1, \dots, n\}$ 为

$$\Gamma = \left\{ k \in \{1, \dots, n\} : s_k^2 \ge 1 - \sqrt{\varepsilon} \right\}, \quad (8.340)$$ 

并观察不等式

$$\begin{aligned} (1 - \varepsilon)n &\le \sum_{k=1}^n s_k^2 \\ &\le |\Gamma| + (n - |\Gamma|)(1 - \sqrt{\varepsilon}) = (1 - \sqrt{\varepsilon})n + \sqrt{\varepsilon}|\Gamma|, \end{aligned} \quad (8.341)$$ 

由此可得

$$|\Gamma| \ge \left( 1 - \sqrt{\varepsilon} \right) n > \frac{n}{2}. \quad (8.342)$$ 

设 $f: \{1, \dots, n\} \setminus \Gamma \to \Gamma$ 为任意一对一函数，且 $W \in \mathrm{U}(\mathcal{W})$ 为任意满足 $\Pi W \Pi = 0$ 的酉算子；根据假设 (8.337)，即 $2\operatorname{rank}(\Pi) \le \dim(\mathcal{W})$，这样的算子存在。最后，定义一个等距映射 $B \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{W})$ 如下：

$$B = \sum_{k \in \Gamma} u_k x_k^* + \sum_{k \in \{1, \dots, n\} \setminus \Gamma} (\mathbb{1}_{\mathcal{Y}} \otimes W) u_{f(k)} x_k^*. \quad (8.343)$$ 

剩下的是要证明 $B$ 具有引理陈述所要求的性质。

首先，将验证 $B$ 确实是一个等距映射。集合 $\{u_k : k \in \Gamma\}$ 显然是正交的，就像集合

$$\{(\mathbb{1}_{\mathcal{Y}} \otimes W) u_{f(k)} : k \in \{1, \dots, n\} \setminus \Gamma\} \quad (8.344)$$

也是正交的一样。此外，对于每个 $k \in \Gamma$，必须满足 $s_k > 0$，因此

$$u_k \in \operatorname{im}((\Lambda \otimes \Pi) A) \subseteq \operatorname{im}(\Lambda \otimes \Pi) \quad (8.345)$$

这意味着 $u_k = (\mathbb{1}_{\mathcal{Y}} \otimes \Pi) u_k$。对于任意选择的 $j, k \in \Gamma$，因此有

$$\langle u_j, (\mathbb{1}_{\mathcal{Y}} \otimes W) u_k \rangle = \langle (\mathbb{1}_{\mathcal{Y}} \otimes \Pi) u_j, (\mathbb{1}_{\mathcal{Y}} \otimes W \Pi) u_k \rangle = \langle u_j, (\mathbb{1}_{\mathcal{Y}} \otimes \Pi W \Pi) u_k \rangle = 0, \quad (8.346)$$

这意味着该集合

$$\{u_k : k \in \Gamma\} \cup \{(\mathbb{1}_{\mathcal{Y}} \otimes W) u_{f(k)} : k \in \{1, \dots, n\} \setminus \Gamma\} \quad (8.347)$$

是一个正交归一集。这意味着 $B$ 是一个等距映射。

接下来，观察到

$$\|A - B\|_2 \leq \|A - (\Lambda \otimes \Pi) A\|_2 + \|(\Lambda \otimes \Pi) A - B\|_2. \quad (8.348)$$

这个表达式中的第一项是有界的：

$$\|A - (\Lambda \otimes \Pi) A\|_2 = \sqrt{\langle \mathbb{1} - \Lambda \otimes \Pi, AA^* \rangle} \leq \sqrt{\varepsilon n}. \quad (8.349)$$

对于第二项，它成立：

$$\begin{aligned} \|(\Lambda \otimes \Pi) A - B\|_2^2 &= \sum_{k \in \Gamma} (s_k - 1)^2 + \sum_{k \in \{1, \dots, n\} \setminus \Gamma} (s_k^2 + 1) \\ &= n + \sum_{k=1}^n s_k^2 - 2 \sum_{k \in \Gamma} s_k. \end{aligned} \quad (8.350)$$

因此，我们发现

$$\|(\Lambda \otimes \Pi) A - B\|_2^2 \leq 2n - 2 (1 - \sqrt{\varepsilon})^{\frac{2}{3}} n < 4n \sqrt{\varepsilon}. \quad (8.351)$$

由此可得

$$\|A - B\|_2 < 3 \varepsilon^{1/4} \sqrt{n}, \quad (8.352)$$

因此，对于 $B$ 的第一个要求已经满足。

对于 $B$ 的第二个要求，可以通过以下方式验证：

$$\begin{aligned} \operatorname{Tr}_{\mathcal{W}}(BB^*) &\leq 2 \sum_{k \in \Gamma} \operatorname{Tr}_{\mathcal{W}}(u_k u_k^*) \\ &\leq \frac{2}{1 - \sqrt{\varepsilon}} \operatorname{Tr}_{\mathcal{W}} ((\Lambda \otimes \Pi) AA^* (\Lambda \otimes \Pi)) \leq 4 \Lambda \operatorname{Tr}_{\mathcal{W}}(AA^*) \Lambda. \end{aligned} \quad (8.353)$$

最后，为了验证 $B$ 的第三个要求是否满足，可以再次使用观察到的 $(1 \otimes \Pi)u_k = u_k$，这意味着
$$\text{im}(\text{Tr}_{\mathcal{Y}}(u_k u_k^*)) \subseteq \text{im}(\Pi), \tag{8.354}$$
对于每个 $k \in \Gamma$。如
$$\text{Tr}_{\mathcal{Y}}(BB^*) = \sum_{k \in \Gamma} \text{Tr}_{\mathcal{Y}}(u_k u_k^*) + \sum_{k \in \{1, \dots, n\} \setminus \Gamma} W(\text{Tr}_{\mathcal{Y}}(u_{f(k)} u_{f(k)}^*))W^*, \tag{8.355}$$
由此可见
$$\text{im}\left(\text{Tr}_{\mathcal{Y}}(BB^*)\right) \subseteq \text{im}(\Pi) + \text{im}(W\Pi) \tag{8.356}$$
因此
$$\text{rank}\left(\text{Tr}_{\mathcal{Y}}(BB^*)\right) \le 2 \text{ rank}(\Pi), \tag{8.357}$$
如所需。 $\square$

**引理 8.56.** 设 $\mathcal{X}$、 $\mathcal{W}$ 和 $\mathcal{Z}$ 为复欧几里得空间，令 $m = \text{dim}(\mathcal{Z})$，$n = \text{dim}(\mathcal{X})$，且假设 $m \le n$。对于每个选择的等距映射 $V \in \text{U}(\mathcal{Z}, \mathcal{X})$ 和每个算子 $Z \in \text{L}(\mathcal{W} \otimes \mathcal{X})$，有
$$\int \| (\mathbb{1}_{\mathcal{W}} \otimes V^* U^*) Z (\mathbb{1}_{\mathcal{W}} \otimes UV) \|_1 \, d\eta(U) \le \frac{m}{n} \|Z\|_1 \tag{8.358}$$
对于 $\eta$ 表示 $\text{U}(\mathcal{X})$ 上的哈尔测度。

**证明.** 设
$$\{W_1, \dots, W_{n^2}\} \subset \text{U}(\mathcal{X}) \tag{8.359}$$
是任意一组满足完全去极化通道 $\Omega \in \text{C}(\mathcal{X})$ 的幺正算子集合
$$\Omega(X) = \frac{1}{n^2} \sum_{k=1}^{n^2} W_k X W_k^* \tag{8.360}$$
（这样的集合可以从第 4.1.2 节中定义的离散 Weyl 算子中得到。）定义 $\mathcal{Y} = \mathbb{C}^{n^2}$，并定义一个通道 $\Phi \in \text{C}(\mathcal{X}, \mathcal{Z} \otimes \mathcal{Y})$ 为
$$\Phi(X) = \frac{1}{nm} \sum_{k=1}^{n^2} V^* W_k^* X W_k V \otimes E_{k,k} \tag{8.361}$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。$\Phi$ 是一个通道的事实是由推论 2.27 和计算得出的
$$\frac{1}{nm} \sum_{k=1}^{n^{2}} W_{k} V V^{*} W_{k}^{*}=\frac{n}{m} \Omega\left(V V^{*}\right)=\mathbb{1}_{\mathcal{X}} . \tag{8.362}$$
接下来，由于 Haar 测度的右不变性，它成立
$$\begin{aligned} \int & \left\|\left(\mathbb{1}_{\mathcal{W}} \otimes V^{*} U^{*}\right) Z\left(\mathbb{1}_{\mathcal{W}} \otimes U V\right)\right\|_{1} \mathrm{~d} \eta(U) \\ & =\int\left\|\left(\mathbb{1}_{\mathcal{W}} \otimes V^{*} W_{k}^{*} U^{*}\right) Z\left(\mathbb{1}_{\mathcal{W}} \otimes U W_{k} V\right)\right\|_{1} \mathrm{~d} \eta(U) \end{aligned} \tag{8.363}$$
对于每个选择的 $k \in\left\{1, \dots, n^{2}\right\}$，因此
$$\begin{aligned} & \int\left\|\left(\mathbb{1}_{\mathcal{W}} \otimes U V\right)^{*} Z\left(\mathbb{1}_{\mathcal{W}} \otimes U V\right)\right\|_{1} \mathrm{~d} \eta(U) \\ & =\frac{1}{n^{2}} \sum_{k=1}^{n^{2}} \int\left\|\left(\mathbb{1}_{\mathcal{W}} \otimes U W_{k} V\right)^{*} Z\left(\mathbb{1}_{\mathcal{W}} \otimes U W_{k} V\right)\right\|_{1} \mathrm{~d} \eta(U) \\ & =\frac{1}{n^{2}} \int\left\|\sum_{k=1}^{n^{2}}\left(\mathbb{1}_{\mathcal{W}} \otimes U W_{k} V\right)^{*} Z\left(\mathbb{1}_{\mathcal{W}} \otimes U W_{k} V\right) \otimes E_{k, k}\right\|_{1} \mathrm{~d} \eta(U) \\ & =\frac{m}{n} \int\left\|\left(\mathbb{1}_{\mathrm{L}(\mathcal{W})} \otimes \Phi\right)\left(\left(\mathbb{1}_{\mathcal{W}} \otimes U\right) Z\left(\mathbb{1}_{\mathcal{W}} \otimes U^{*}\right)\right)\right\|_{1} \mathrm{~d} \eta(U) . \end{aligned} \tag{8.364}$$
由于迹范数在通道作用下是非递增的，同时也是酉不变的，因此
$$\begin{aligned} & \int \left\|\left(\mathbb{1}_{\mathcal{W}} \otimes U V\right)^{*} Z\left(\mathbb{1}_{\mathcal{W}} \otimes U V\right)\right\|_{1} \mathrm{~d} \eta(U) \\ & \leq \frac{m}{n} \int\left\|\left(\mathbb{1}_{\mathcal{W}} \otimes U\right) Z\left(\mathbb{1}_{\mathcal{W}} \otimes U^{*}\right)\right\|_{1} \mathrm{~d} \eta(U)=\frac{m}{n}\|Z\|_{1}, \end{aligned} \tag{8.365}$$
这证明完成了。 $\square$

## 量子容量定理

正如下面的定理所证明的那样，给定通道的纠缠生成容量总是至少与通过该通道的完全混合态的相干信息一样大。这个事实，将在定理的推论中将完全混合态替换为任意态，是量子容量定理证明的核心。

**定理 8.57.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \text{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道。通过 $\Phi$ 的纠缠生成容量下界是通过 $\Phi$ 的完全混合态 $\omega \in \text{D}(\mathcal{X})$ 的相干信息：
$$\text{I}_c(\omega; \Phi) \leq \text{Q}_{\text{EG}}(\Phi). \tag{8.366}$$

**证明.** 设 $\mathcal{W}$ 为一个复欧几里得空间，使得
$$\text{dim}(\mathcal{W}) = 2 \text{dim}(\mathcal{X} \otimes \mathcal{Y}), \tag{8.367}$$
并且设 $A \in \text{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{W})$ 为一个等距映射，满足
$$\Phi(X) = \text{Tr}_{\mathcal{W}} \left( AXA^* \right) \tag{8.368}$$
定义一个通道 $\Psi \in \text{C}(\mathcal{X}, \mathcal{W})$ 为
$$\Psi(X) = \text{Tr}_{\mathcal{Y}} \left( AXA^* \right) \tag{8.369}$$
对于所有的 $X \in \text{L}(\mathcal{X})$，使得 $\Psi$ 是 $\Phi$ 的补充。因此有
$$\text{I}_c(\omega; \Phi) = \text{H}(\Phi(\omega)) - \text{H}(\Psi(\omega)). \tag{8.370}$$

在 $\text{I}_{c}(\omega; \Phi) \leq 0$ 的情况下，定理是无意义的，因此在此之后假设 $\text{I}_{c}(\omega; \Phi)$ 是正的。为了证明定理，只需证明比 $\text{I}_{c}(\omega; \Phi)$ 小的每个正实数是通过 $\Phi$ 实现纠缠生成的可达速率。为了实现这个目标，假设存在一个任意的正实数 $\alpha$ 满足 $\alpha < \text{I}_{c}(\omega; \Phi)$ 已经固定，且 $\epsilon > 0$ 是一个足够小的正实数，使得不等式
$$\alpha < \text{I}_c(\omega; \Phi) - 2\epsilon(\text{H}(\Phi(\omega)) + \text{H}(\Psi(\omega))) \tag{8.371}$$
成立。证明的剩余部分致力于证明 $\alpha$ 是通过 $\Phi$ 实现纠缠生成的可达速率。

考虑一个任意的正整数 $n \ge 1/\alpha$，并且令 $m$ 是任意满足 $m \le \alpha n$ 的正整数。同时，令 $\Gamma = \{0, 1\}$ 表示二进制字母表，并且令 $\mathcal{Z} = \mathbb{C}^{\Gamma}$。任务是获得与最大纠缠态具有高保真度的态：
$$2^{-m} \text{vec} \left( \mathbb{1}_{\mathcal{Z}}^{\otimes m} \right) \text{vec} \left( \mathbb{1}_{\mathcal{Z}}^{\otimes m} \right)^* \tag{8.372}$$
这一过程需被考虑在发送者和接收者之间通过信道 $\Phi^{\otimes n}$ 建立。对于任意选择的等距映射 $W \in \text{U}(\mathcal{Z}^{\otimes m}, \mathcal{X}^{\otimes n})$ 和一个信道 $\Xi \in \text{C}(\mathcal{Y}^{\otimes n}, \mathcal{Z}^{\otimes m})$, 状态
$$2^{-m}\left(\Xi \Phi^{\otimes n} \otimes \mathbb{1}_{\text{L}(\mathcal{Z})}^{\otimes m}\right)\left(\text{vec}(W) \text{vec}(W)^*\right) \tag{8.373}$$
可以通过信道 $\Phi^{\otimes n}$ 建立起来，因此可以尝试证明存在一种选择的 $\Xi$ 和 $W$ 使得状态 (8.372) 和 (8.373) 的保真度很高。

在这一点上, 让 $A_n \in \text{U}(\mathcal{X}^{\otimes n}, \mathcal{Y}^{\otimes n} \otimes \mathcal{W}^{\otimes n})$ 是由以下方程定义的等距映射：
$$\begin{aligned} (y_1 \otimes \cdots \otimes y_n \otimes w_1 \otimes \cdots \otimes w_n)^* A_n(x_1 \otimes \cdots \otimes x_n) = \prod_{k=1}^n(y_k \otimes w_k)^* Ax_k \end{aligned} \tag{8.374}$$
对于每个向量选择 $x_1, \dots, x_n \in \mathcal{X}, y_1, \dots, y_n \in \mathcal{Y}$, 和 $w_1, \dots, w_n \in \mathcal{W}$。实际上，$A_n$ 等价于 $A^{\otimes n}$，只是其输出空间中的张量因子被重新排列，使得输出空间变为 $\mathcal{Y}^{\otimes n} \otimes \mathcal{W}^{\otimes n}$ 而不是 $(\mathcal{Y} \otimes \mathcal{W})^{\otimes n}$。值得注意的是
$$\Phi^{\otimes n}(X) = \text{Tr}_{\mathcal{W}^{\otimes n}}(A_n X A_n^*) \text{ 和 } \Psi^{\otimes n}(X) = \text{Tr}_{\mathcal{Y}^{\otimes n}}\left(A_n X A_n^*\right) \tag{8.375}$$
对于每个 $X \in \text{L}(\mathcal{X}^{\otimes n})$。在解码通道被选择为最优的假设下 $\Xi \in \text{C}(\mathcal{Y}^{\otimes n}, \mathcal{Z}^{\otimes m})$，根据引理 8.54，可以推导出 (8.372) 和 (8.373) 之间的保真度下界为
$$\text{F}\left(\rho, \text{Tr}_{\mathcal{Z}^{\otimes m}}(\rho) \otimes \omega_{\mathcal{Z}}^{\otimes m}\right) \tag{8.376}$$
其中 $\rho \in \text{D}(\mathcal{W}^{\otimes n} \otimes \mathcal{Z}^{\otimes m})$ 的定义为
$$\rho = 2^{-m} \text{Tr}_{\mathcal{Y}^{\otimes n}}\left(\text{vec}(A_n W) \text{vec}(A_n W)^*\right) \tag{8.377}$$
对于 $\omega_{\mathcal{Z}} \in \text{D}(\mathcal{Z})$ 表示完全混合态。概率方法将被用来证明存在一个等距变换 $W$，使得表达式 (8.376) 接近于 1，只要 $n$ 足够大。特别地，可以固定 $V \in \text{U}(\mathcal{Z}^{\otimes m}, \mathcal{X}^{\otimes n})$ 为任意等距变换，然后取 $U$ 随机选择，遵循 $\text{U}(\mathcal{X}^{\otimes n})$ 上的哈尔测度，得到 $W = UV$。接下来的分析表明，对于以这种方式选择的算子 $W$，预期量 (8.376) 将会随 $n$ 足够大而接近于 1，从而证明了存在一种选择使得这个条件成立。

令 $k = \text{dim}(\mathcal{X})$ 并定义 $\xi \in \text{D}(\mathcal{W}^{\otimes n} \otimes \mathcal{X}^{\otimes n})$ 为
$$\xi = \frac{1}{k^{n}} \text{Tr}_{\mathcal{Y}^{\otimes n}}\left(\text{vec}\left(A_{n}\right) \text{vec}\left(A_{n}\right)^{*}\right) \tag{8.378}$$
还定义 $\rho_{U} \in \text{D}\left(\mathcal{W}^{\otimes n} \otimes \mathcal{Z}^{\otimes m}\right)$ 为
$$\rho_{U} = \frac{1}{2^{m}} \text{Tr}_{\mathcal{Y}^{\otimes n}}\left(\text{vec}\left(A_{n} U V\right) \text{vec}\left(A_{n} U V\right)^{*}\right) \tag{8.379}$$
对于每个 $U \in \text{U}\left(\mathcal{X}^{\otimes n}\right)$ 的酉算子 $U$, 观察到
$$\rho_{U} = \frac{k^{n}}{2^{m}}\left(\mathbb{1}_{\mathcal{W}}^{\otimes n} \otimes V^{\text{T}} U^{\text{T}}\right) \xi\left(\mathbb{1}_{\mathcal{W}}^{\otimes n} \otimes V^{\text{T}} U^{\text{T}}\right)^{*} \tag{8.380}$$
对于等距变换 $W = UV$, 状态 (8.372) 和 (8.373) 之间的保真度具有下界
$$\text{F}\left(\rho_{U}, \text{Tr}_{\mathcal{Z}^{\otimes m}}\left(\rho_{U}\right) \otimes \omega_{\mathcal{Z}}^{\otimes m}\right) \tag{8.381}$$
对于适当选择的解码通道 $\Xi$。

设 $\Lambda_{n, \varepsilon} \in \text{Proj}\left(\mathcal{Y}^{\otimes n}\right)$ 和 $\Pi_{n, \varepsilon} \in \text{Proj}\left(\mathcal{W}^{\otimes n}\right)$ 是投影算子，分别对应于 $\mathcal{Y}^{\otimes n}$ 和 $\mathcal{W}^{\otimes n}$ 的 $\varepsilon$-强典型子空间, 相对于任意固定的算子 $\Phi(\omega)$ 和 $\Psi(\omega)$ 的谱分解选择。根据引理 8.35, 可以得到不等式
$$\begin{aligned} \frac{1}{k^n}\left\langle \Lambda_{n, \varepsilon} \otimes \mathbb{1}_{\mathcal{W}}^{\otimes n} \otimes \mathbb{1}_{\mathcal{X}}^{\otimes n}, \text{vec}\left(A_{n}\right) \text{vec}\left(A_{n}\right)^{*}\right\rangle = \left\langle\Lambda_{n, \varepsilon},(\Phi(\omega))^{\otimes n}\right\rangle > 1-\zeta_{n, \varepsilon}, \\ \frac{1}{k^n}\left\langle \mathbb{1}_{\mathcal{Y}}^{\otimes n} \otimes \Pi_{n, \varepsilon} \otimes \mathbb{1}_{\mathcal{X}}^{\otimes n}, \text{vec}\left(A_{n}\right) \text{vec}\left(A_{n}\right)^{*}\right\rangle = \left\langle\Pi_{n, \varepsilon},(\Psi(\omega))^{\otimes n}\right\rangle > 1-\zeta_{n, \varepsilon} \end{aligned} \tag{8.382}$$
对于
$$\zeta_{n, \varepsilon}=K \exp \left(-\delta n \varepsilon^{2}\right), \tag{8.383}$$
其中 $K \geq 1$ 和 $\delta>0$ 是与 $n$ 和 $\varepsilon$ 无关的正实数, 由此可得
$$\frac{1}{k^n}\left\langle\Lambda_{n, \varepsilon} \otimes \Pi_{n, \varepsilon} \otimes \mathbb{1}_{\mathcal{X}}^{\otimes n}, \text{vec}\left(A_{n}\right) \text{vec}\left(A_{n}\right)^{*}\right\rangle > 1-2 \zeta_{n, \varepsilon}. \tag{8.384}$$

这等价于

$$\langle\Lambda_{n, \varepsilon} \otimes \Pi_{n, \varepsilon}, A_n A_n^*\rangle \geq\left(1-2 \zeta_{n, \varepsilon}\right) k^n . \quad (8.385)$$

如果 $n$ 足够大，使得 $\zeta_{n, \varepsilon}<1 / 4$，根据引理 8.55 可知，存在一个等距映射 $B_n \in \mathrm{U}(\mathcal{X}^{\otimes n}, \mathcal{Y}^{\otimes n} \otimes \mathcal{W}^{\otimes n})$，满足以下条件：

$$\begin{aligned} \left\|A_n-B_n\right\|_2 & \leq 3 \zeta_{n, \varepsilon}^{1 / 4} k^{n / 2}, \\ \operatorname{Tr}_{\mathcal{W}^{\otimes n}}\left(B_n B_n^*\right) & \leq 4 \Lambda_{n, \varepsilon} \operatorname{Tr}_{\mathcal{W}^{\otimes n}}\left(A_n A_n^*\right) \Lambda_{n, \varepsilon}, \end{aligned} \quad (8.386)$$

和

$$\operatorname{rank}\left(\operatorname{Tr}_{\mathcal{Y}^{\otimes n}}\left(B_n B_n^*\right)\right) \leq 2 \operatorname{rank}\left(\Pi_{n, \varepsilon}\right) . \quad (8.387)$$

根据命题 8.36，第三个条件意味着

$$\operatorname{rank}\left(\operatorname{Tr}_{\mathcal{Y}^{\otimes n}}\left(B_n B_n^*\right)\right) \leq 2^{n(1+\varepsilon) \mathrm{H}(\Psi(\omega))+1} . \quad (8.388)$$

利用第二个条件和推论 8.34，可以得到

$$\begin{aligned} \operatorname{Tr} \left(\left(\frac{1}{k^n} \operatorname{Tr}_{\mathcal{W}^{\otimes n}}\left(B_n B_n^*\right)\right)^2\right) & \leq \operatorname{Tr}\left(\left(\frac{4}{k^n} \Lambda_{n, \varepsilon} \operatorname{Tr}_{\mathcal{W}^{\otimes n}}\left(A_n A_n^*\right) \Lambda_{n, \varepsilon}\right)^2\right) \\ & =16 \operatorname{Tr}\left(\left(\Lambda_{n, \varepsilon} \Phi(\omega)^{\otimes n} \Lambda_{n, \varepsilon}\right)^2\right) \\ & \leq 2^{-n(1-\varepsilon) \mathrm{H}(\Phi(\omega))+4} . \end{aligned} \quad (8.389)$$

最后，定义

$$\sigma=\frac{1}{k^n} \operatorname{Tr}_{\mathcal{Y}^{\otimes n}}\left(\operatorname{vec}\left(B_n\right) \operatorname{vec}\left(B_n\right)^*\right) \quad (8.390)$$

并且定义

$$\begin{aligned} \tau_U & =\frac{1}{2^m} \operatorname{Tr}_{\mathcal{Y}^{\otimes n}}\left(\operatorname{vec}\left(B_n U V\right) \operatorname{vec}\left(B_n U V\right)^*\right) \\ & =\frac{k^n}{2^m}\left(\mathbb{1}_{\mathcal{W}}^{\otimes n} \otimes V^\top U^\top\right) \sigma\left(\mathbb{1}_{\mathcal{W}}^{\otimes n} \otimes V^\top U^\top\right)^* \end{aligned} \quad (8.391)$$

对于每个 $U \in \mathrm{U}(\mathcal{X}^{\otimes n})$，成立

$$\begin{aligned} \left\|\rho_U-\operatorname{Tr}_z\left(\rho_U\right) \otimes \omega_z^{\otimes m}\right\|_1 & \leq\left\|\rho_U-\tau_U\right\|_1+\left\|\tau_U-\operatorname{Tr}_{z^{\otimes m}}\left(\tau_U\right) \otimes \omega_z^{\otimes m}\right\|_1 \\ & \quad +\left\|\left(\operatorname{Tr}_{z^{\otimes m}}\left(\tau_U\right)-\operatorname{Tr}_{z^{\otimes m}}\left(\rho_U\right)\right) \otimes \omega_z^{\otimes m}\right\|_1 \\ & \leq\left\|\tau_U-\operatorname{Tr}_{z^{\otimes m}}\left(\tau_U\right) \otimes \omega_z^{\otimes m}\right\|_1+2\left\|\rho_U-\tau_U\right\|_1, \end{aligned} \quad (8.392)$$

并且仍然需要考虑不等式最终表达式中两项的平均值。在考虑 (8.392) 最终表达式中第一项的平均值时，可以注意到

$$\begin{aligned} \operatorname{rank}\left(\tau_U-\operatorname{Tr}_{z^{\otimes m}}\left(\tau_U\right) \otimes \omega_z^{\otimes m}\right) & \leq \operatorname{rank}\left(\operatorname{Tr}_{z^{\otimes m}}\left(\tau_U\right) \otimes \omega_z^{\otimes m}\right) \\ & \leq 2^m \operatorname{rank}\left(\operatorname{Tr}_{\mathcal{W}^{\otimes n}}\left(B_n B_n^*\right)\right) \leq 2^{n(1+\varepsilon) \mathrm{H}(\Psi(\omega))+m+1} \end{aligned} \quad (8.393)$$

和

$$\operatorname{Tr}\left(\sigma^2\right)=\operatorname{Tr}\left(\left(\frac{1}{k^n} \operatorname{Tr}_{\mathcal{W}^{\otimes n}}\left(B_n B_n^*\right)\right)^2\right) \leq 2^{-n(1-\varepsilon) \mathrm{H}(\Phi(\omega))+4} . \quad (8.394)$$

利用引理 8.53，因此得出

$$\begin{aligned} & \int\left\|\tau_U-\operatorname{Tr}_{z^{\otimes m}}\left(\tau_U\right) \otimes \omega_z^{\otimes m}\right\|_1^2 \mathrm{~d} \eta(U) \\ & \quad \leq 2^{n(1+\varepsilon) \mathrm{H}(\Psi(\omega))+m+1} \int\left\|\tau_U-\operatorname{Tr}_{z^{\otimes m}}\left(\tau_U\right) \otimes \omega_z^{\otimes m}\right\|_2^2 \mathrm{~d} \eta(U) \\ & \quad \leq 2^{n((1+\varepsilon) \mathrm{H}(\Psi(\omega))-(1-\varepsilon) \mathrm{H}(\Phi(\omega)))+m+5} \\ & \quad =2^{-n\left(\mathrm{I}_{\mathrm{c}}(\omega ; \Phi)-2 \varepsilon(\mathrm{H}(\Phi(\omega))+\mathrm{H}(\Psi(\omega)))\right)+m+5} . \end{aligned} \quad (8.395)$$

根据假设 (8.371)，以及假设 $m \leq \alpha n$，可以得出当 $n$ 趋近于无穷大时，这个量趋近于 0。因此，根据 Jensen 不等式，这个量

$$\int\left\|\tau_U-\operatorname{Tr}_{z^{\otimes m}}\left(\tau_U\right) \otimes \omega_z^{\otimes m}\right\|_1 \mathrm{~d} \eta(U) \quad (8.396)$$

当 $n$ 趋近于无穷大时，也趋近于 0。在 (8.392) 的最终表达式中，第二项的平均值可以上界为

$$\begin{aligned} \int\left\|\rho_U-\tau_U\right\|_1 \mathrm{~d} \eta(U) & = \frac{k^n}{2^m} \int\left\|\left(\mathbb{1}_{\mathcal{Y}^{\otimes n}} \otimes V^{\top} U^{\top}\right)(\tilde{\xi}-\sigma)\left(\mathbb{1}_{\mathcal{Y}^{\otimes n}} \otimes V^{\top} U^{\top}\right)^*\right\|_1 \mathrm{~d} \eta(U) \\ & \leq \|\tilde{\xi}-\sigma\|_1 \leq \frac{1}{k^n}\left\|\operatorname{vec}\left(A_n\right) \operatorname{vec}\left(A_n\right)^*-\operatorname{vec}\left(B_n\right) \operatorname{vec}\left(B_n\right)^*\right\|_1 \\ & \leq \frac{2}{k^{n / 2}}\left\|A_n-B_n\right\|_2 \leq 6 \zeta_{n, \varepsilon}^{1 / 4} \quad (8.397) \end{aligned}$$

根据引理 8.56，这个数量在极限情况下趋近于 0，当 $n$ 趋近于无穷大时。由此可知，纠缠生成能力为 $\Phi$ 至少为 $\alpha$，证毕。 $\square$

### 推论 8.58
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，设 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道，设 $\sigma \in \mathrm{D}(\mathcal{X})$ 为一个密度算子。$\Phi$ 的量子容量下界为通过 $\Phi$ 的 $\sigma$ 的相干信息：

$$\mathrm{I}_{\mathrm{c}}(\sigma ; \Phi) \leq \mathrm{Q}(\Phi) . \quad (8.398)$$

证明。首先观察到这是定理 8.57 的一个推论，即

$$\mathrm{I}_{\mathrm{c}}\left(\omega_{\mathcal{V}} ; \Phi\right) \leq \mathrm{Q}(\Phi) \quad (8.399)$$

对于每个非平凡子空间 $\mathcal{V} \subseteq \mathcal{X}$，其中

$$\omega_{\mathcal{V}}=\frac{\Pi_{\mathcal{V}}}{\operatorname{dim}(\mathcal{V})} \quad (8.400)$$

是在子空间 $\mathcal{V}$ 上最大混合的状态。为了验证这一点，设 $\mathcal{Z}$ 为任意的维数为 $\operatorname{dim}(\mathcal{V})$ 的复欧几里得空间，设 $V \in \mathrm{U}(\mathcal{Z}, \mathcal{X})$ 是一个等距映射，满足 $V V^*=\Pi_{\mathcal{V}}$，并定义一个通道 $\Xi \in \mathrm{C}(\mathcal{Z}, \mathcal{Y})$ 为

$$\Xi(Z)=\Phi\left(V Z V^*\right) \quad (8.401)$$

对于所有 $Z \in \mathrm{L}(\mathcal{Z})$ 成立。显然有 $\mathrm{Q}(\Xi) \leq \mathrm{Q}(\Phi)$；通道 $\Phi$ 模拟 $\Xi$，因此对于每个正整数 $n$，有 $\Phi^{\otimes n}$ 模拟可以被 $\Xi^{\otimes n}$ 模拟的每个通道。由此可得 $\mathrm{Q}(\Phi) \geq \mathrm{Q}(\Xi) = \mathrm{Q}_{\mathrm{G}}(\Xi) \geq \mathrm{I}_{\mathrm{c}}\left(\omega_{\mathcal{Z}} ; \Xi\right) = \mathrm{I}_{\mathrm{c}}\left(V \omega_{\mathcal{Z}} V^* ; \Phi\right) = \mathrm{I}_{\mathrm{c}}\left(\omega_{\mathcal{V}} ; \Phi\right)$，正如所述：

$$\begin{aligned} \mathrm{I}_{\mathrm{G}}(\Xi) & \geq \mathrm{I}_{\mathrm{c}}\left(\omega_{\mathcal{Z}} ; \Xi\right) \\ & =\mathrm{I}_{\mathrm{c}}\left(V \omega_{\mathcal{Z}} V^* ; \Phi\right)=\mathrm{I}_{\mathrm{c}}\left(\omega_{\mathcal{V}} ; \Phi\right), \end{aligned} \quad (8.402)$$

现在，让 $A \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{W})$ 是一个等距映射，满足

$$\Phi(X) = \operatorname{Tr}_{\mathcal{W}}(A X A^*) \quad (8.403)$$

对于所有 $X \in \mathrm{L}(\mathcal{X})$，对于一个合适的复欧几里得空间 $\mathcal{W}$，定义一个通道 $\Psi \in \mathrm{C}(\mathcal{X}, \mathcal{W})$ 为

$$\Psi(X) = \operatorname{Tr}_{\mathcal{Y}}(A X A^*) \quad (8.404)$$

对于所有 $X \in \mathrm{L}(\mathcal{X})$。因此，$\Psi$ 是 $\Phi$ 的补充，即

$$\mathrm{I}_{\mathrm{c}}(\sigma; \Phi) = \mathrm{H}(\Phi(\sigma)) - \mathrm{H}(\Psi(\sigma)). \quad (8.405)$$

令

$$\sigma = \sum_{a \in \Sigma} p(a) x_a x_a^* \quad (8.406)$$

为 $\sigma$ 的谱分解，并且令

$$\omega_{n, \varepsilon} = \frac{\Lambda_{n, \varepsilon}}{\operatorname{Tr}(\Lambda_{n, \varepsilon})} \in \mathrm{D}(\mathcal{X}^{\otimes n}) \quad (8.407)$$

对于每个正整数 $n$ 和每个正实数 $\varepsilon > 0$，其中 $\Lambda_{n, \varepsilon}$ 表示 $\mathcal{X}^{\otimes n}$ 的 $\varepsilon$-强典型子空间，关于谱分解 (8.406)。

接下来，让 $\varepsilon > 0$ 是一个任意选择的正实数。根据引理 8.39，它成立

$$\left| \lim_{n \to \infty} \frac{\mathrm{H}(\Phi^{\otimes n}(\omega_{n, \varepsilon}))}{n} - \mathrm{H}(\Phi(\sigma)) \right| \le (2\mathrm{H}(\sigma) + \mathrm{H}(\Phi(\sigma))) \varepsilon, \quad (8.408)$$

因此必然存在一个正整数 $n_0$，对于所有 $n \ge n_0$，有

$$\left| \frac{1}{n} \mathrm{H}\left(\Phi^{\otimes n}(\omega_{n, \varepsilon})\right) - \mathrm{H}(\Phi(\sigma)) \right| \le (2\mathrm{H}(\sigma) + \mathrm{H}(\Phi(\sigma)) + 1) \varepsilon. \quad (8.409)$$

类似地，必然存在一个正整数 $n_1$，对于所有 $n \ge n_1$，有

$$\left| \frac{1}{n} \mathrm{H}\left(\Psi^{\otimes n}(\omega_{n, \varepsilon})\right) - \mathrm{H}(\Psi(\sigma)) \right| \le (2\mathrm{H}(\sigma) + \mathrm{H}(\Psi(\sigma)) + 1) \varepsilon. \quad (8.410)$$

因此必然存在一个正整数 $n$, 使得

$$ \left|\frac{1}{n} \mathrm{I}_{\mathrm{c}}\left(\omega_{n, \varepsilon} ; \Phi^{\otimes n}\right)-\mathrm{I}_{\mathrm{c}}(\sigma ; \Phi)\right| \leq(4 \mathrm{H}(\sigma)+\mathrm{H}(\Phi(\sigma))+\mathrm{H}(\Psi(\sigma))+2) \varepsilon . \quad (8.411) $$

根据证明开始时的论证，它成立

$$ \frac{\mathrm{I}_{\mathrm{c}}\left(\omega_{n, \varepsilon} ; \Phi^{\otimes n}\right)}{n} \leq \frac{\mathrm{Q}\left(\Phi^{\otimes n}\right)}{n}=\mathrm{Q}(\Phi), \quad (8.412) $$

因此

$$ \mathrm{Q}(\Phi) \geq \mathrm{I}_{\mathrm{c}}(\sigma ; \Phi)-(4 \mathrm{H}(\sigma)+\mathrm{H}(\Phi(\sigma))+\mathrm{H}(\Psi(\sigma))+2) \varepsilon . \quad (8.413) $$

由于 $\varepsilon$ 被选择为任意正实数，因此得出

$$ \mathrm{Q}(\Phi) \geq \mathrm{I}_{\mathrm{c}}(\sigma ; \Phi) \quad (8.414) $$

这完成了证明。 $\square$

最后，可以陈述和证明量子容量定理。

## 定理 8.59 (量子容量定理)
设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个信道。有

$$ \mathrm{Q}(\Phi)=\lim _{n \rightarrow \infty} \frac{\mathrm{I}_{\mathrm{c}}\left(\Phi^{\otimes n}\right)}{n} \quad (8.415) $$

证明：对于每个正整数 $n$ 和每个密度算子 $\sigma \in \mathrm{D}\left(\mathcal{X}^{\otimes n}\right)$，有

$$ \mathrm{I}_{\mathrm{c}}\left(\sigma ; \Phi^{\otimes n}\right) \leq \mathrm{Q}\left(\Phi^{\otimes n}\right)=n \mathrm{Q}(\Phi) \quad (8.416) $$

根据推论 8.58，因此有

$$ \mathrm{Q}(\Phi) \geq \lim _{n \rightarrow \infty} \frac{\mathrm{I}_{\mathrm{c}}\left(\Phi^{\otimes n}\right)}{n} . \quad (8.417) $$

现在假设 $\alpha$ 是通过 $\Phi$ 实现的纠缠生成的可达速率，将证明

$$ \lim _{n \rightarrow \infty} \frac{\mathrm{I}_{\mathrm{c}}\left(\Phi^{\otimes n}\right)}{n} \geq \alpha . \quad (8.418) $$

如果 $\alpha=0$，则此不等式显然成立，因此在此之后将假设 $\alpha>0$。

任意选择 $\varepsilon \in(0, 1/2)$，令 $\Gamma=\{0, 1\}$ 和 $\mathcal{Z}=\mathbb{C}^{\Gamma}$。由于 $\alpha$ 是通过 $\Phi$ 实现的纠缠生成的可达速率，对于除有限多个正整数 $n$ 外，对于所有正整数 $m \le \alpha n$ 必须存在一个单位向量 $u \in \mathcal{X}^{\otimes n} \otimes \mathcal{Z}^{\otimes m}$ 和一个通道 $\Xi \in \mathrm{C}\left(\mathcal{Y}^{\otimes n}, \mathcal{Z}^{\otimes m}\right)$，使得

$$ F\left(2^{-m} \operatorname{vec}\left(\mathbb{1}_{\mathcal{Z}}^{\otimes m}\right) \operatorname{vec}\left(\mathbb{1}_{\mathcal{Z}}^{\otimes m}\right)^{*}, \left(\Xi \Phi^{\otimes n} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}^{\otimes m}\right)\left(u u^{*}\right)\right) > 1-\varepsilon, \quad (8.419) $$

因此

$$ \left\|2^{-m} \operatorname{vec}\left(\mathbb{1}_{\mathcal{Z}}^{\otimes m}\right) \operatorname{vec}\left(\mathbb{1}_{\mathcal{Z}}^{\otimes m}\right)^{*}-\left(\Xi \Phi^{\otimes n} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}^{\otimes m}\right)\left(u u^{*}\right)\right\|_{1} < 2 \sqrt{2 \varepsilon} \quad (8.420) $$

通过 Fuchs-van de Graaf 不等式之一（定理 3.36），对于任意单位向量 $u \in \mathcal{X}^{\otimes n} \otimes \mathcal{Z}^{\otimes m}$ 满足不等式 (8.420)，根据 Fannes-Audenaert 不等式（定理 5.28），可以得出结论

$$ \mathrm{H}\left(\left(\Xi \Phi^{\otimes n} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}^{\otimes m}\right)\left(u u^{*}\right)\right) \leq 2 \delta m + \mathrm{H}(\delta, 1-\delta) \quad (8.421) $$

和

$$ m - \mathrm{H}\left(\Xi \Phi^{\otimes n}(\rho)\right) \leq \delta m + \mathrm{H}(\delta, 1-\delta), \quad (8.422) $$

对于

$$ \rho = \operatorname{Tr}_{\mathcal{Z}^{\otimes m}}\left(u u^{*}\right) \text{ 和 } \delta = \sqrt{2 \varepsilon} . \quad (8.423) $$

综上所述，这些不等式意味着

$$ \mathrm{I}_{\mathrm{c}}\left(\rho ; \Xi \Phi^{\otimes n}\right) \geq (1-3 \delta) m - 2 \mathrm{H}(\delta, 1-\delta), \quad (8.424) $$

因此

$$ \mathrm{I}_{\mathrm{c}}\left(\rho ; \Phi^{\otimes n}\right) \geq (1-3 \delta) m - 2 \mathrm{H}(\delta, 1-\delta) \geq (1-3 \delta) m - 2 \quad (8.425) $$

根据命题 8.15 选择 $m = \lfloor \alpha n \rfloor \geq \alpha n - 1$，得出

$$ \frac{\mathrm{I}_{\mathrm{c}}\left(\rho ; \Phi^{\otimes n}\right)}{n} \geq (1-3 \delta) \alpha - \frac{3}{n} \quad (8.426) $$

以便

$$ \lim_{n \rightarrow \infty} \frac{\mathrm{I}_{\mathrm{c}}\left(\Phi^{\otimes n}\right)}{n} \geq (1-3 \delta) \alpha . \quad (8.427) $$

因为通过适当选择 $\varepsilon$，可以使 $\delta$ 任意小，所以不等式 (8.418) 成立，从而完成了证明。 $\square$

## 8.3 非可加性和超激活

量子信道的经典和量子容量的表达式是 Holevo 容量和最大相干信息的正则化结果：

$$ C(\Phi) = \lim_{n \to \infty} \frac{\chi(\Phi^{\otimes n})}{n} \quad \text{而} \quad Q(\Psi) = \lim_{n \to \infty} \frac{I_c(\Psi^{\otimes n})}{n}, \quad (8.428) $$

根据 Holevo-Schumacher-Westmoreland 定理和量子容量定理（定理 8.30 和 8.59），这些公式已经得到证实。一般情况下，这些公式的非正则化版本不成立。特别地，严格不等式

$$ \chi(\Phi \otimes \Phi) > 2\chi(\Phi) \quad \text{和} \quad I_c(\Psi \otimes \Psi) > 2I_c(\Psi) \quad (8.429) $$

对于合适的信道选择 $\Phi$ 和 $\Psi$，如下面的小节所示，可以保持不变。这些例子揭示了霍列沃容量与经典容量不直接相等，最大相干信息和量子容量也是如此。

关于霍列沃容量，严格不等式可能对于某些信道 $\Phi$ 在 (8.429) 中成立，这将在第 8.3.1 节中通过使用前一章的定理 7.53 来证明。这样的信道的存在远非显而易见，在本书撰写时还没有明确的例子，只知道这样的信道的存在。现在已经被证明为错误的猜想是：

$$ \chi(\Phi_0 \otimes \Phi_1) = \chi(\Phi_0) + \chi(\Phi_1) \quad (8.430) $$

对于所有信道 $\Phi_0$ 和 $\Phi_1$ 的选择都应该成立，这个猜想已经提出了一段时间，被称为可加性猜想。

相比之下，很容易找到一个信道 $\Psi$ 的例子，使得 (8.429) 中的严格不等式成立。事实上，有一些非常引人注目的信道的例子超越了最大相干信息的非可加性证明。特别是，可以找到信道 $\Psi_0$ 和 $\Psi_1$，使得 $\Psi_0$ 和 $\Psi_1$ 的量子容量都为零，因此

$$ I_c(\Psi_0) = I_c(\Psi_1) = 0, \quad (8.431) $$

但是对于这个

$$ I_c(\Psi_0 \otimes \Psi_1) > 0, \quad (8.432) $$

因此 $\Psi_0 \otimes \Psi_1$ 具有非零的量子容量。这种现象被称为超激活，并在第 8.3.2 节中讨论。通过这样的信道选择 $\Psi_0$ 和 $\Psi_1$，可以构造一个满足严格不等式 (8.429) 的信道 $\Psi$。

### 8.3.1 Holevo 容量的非可加性

存在一个信道 $\Phi$，使得

$$ \chi(\Phi \otimes \Phi) > 2\chi(\Phi) \quad (8.433) $$

如下所示。证明使用了定理 7.53，以及两个基本思想：一个涉及两个信道的直和，另一个是将给定信道的最小输出熵与构造的信道的霍列沃容量相关联的构造。

### 信道的直和及其最小输出熵

两个映射的直和定义如下。（也可以考虑多于两个映射的直和，但对于本节的需要来说，只考虑两个映射的情况就足够了。）

**定义 8.60**。令 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0$ 和 $\mathcal{Y}_1$ 是复欧几里得空间，$\Phi_0$ 和 $\Phi_1$ 的直和是如下映射：

$$ \Phi_0 \oplus \Phi_1 \in \mathrm{T}(\mathcal{X}_0 \oplus \mathcal{X}_1, \mathcal{Y}_0 \oplus \mathcal{Y}_1) \quad (8.434) $$

定义为

$$ (\Phi_0 \oplus \Phi_1) \begin{pmatrix} X_0 & \cdot \\ \cdot & X_1 \end{pmatrix} = \begin{pmatrix} \Phi_0(X_0) & 0 \\ 0 & \Phi_1(X_1) \end{pmatrix} \quad (8.435) $$

(8.435) 中的点表示 $\mathrm{L}(\mathcal{X}_1, \mathcal{X}_0)$ 和 $\mathrm{L}(\mathcal{X}_0, \mathcal{X}_1)$ 中的任意算子，它们对映射 $\Phi_0 \oplus \Phi_1$ 的输出没有影响。

两个通道的直和也是一个通道，正如以下直接命题所证明的那样。

**命题 8.61**。令 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0$ 和 $\mathcal{Y}_1$ 是复欧几里得空间，且 $\Phi_0$ 和 $\Phi_1$ 的直和是一个通道：$\Phi_0 \oplus \Phi_1 \in \mathrm{C}(\mathcal{X}_0 \oplus \mathcal{X}_1, \mathcal{Y}_0 \oplus \mathcal{Y}_1)$。

证明：根据 $\Phi_0$ 和 $\Phi_1$ 的直和的定义，立即可得 $\Phi_0 \oplus \Phi_1$ 是保迹的，因此只需证明 $\Phi_0 \oplus \Phi_1$ 是完全正定的。由于 $\Phi_0$ 和 $\Phi_1$ 是完全正定的，存在 Kraus 表示

$$ \Phi_0(X_0) = \sum_{a \in \Sigma} A_a X_0 A_a^* \quad \text{和} \quad \Phi_1(X_1) = \sum_{b \in \Gamma} B_b X_1 B_b^* \quad (8.436) $$

这些映射中的每一个都存在。通过直接计算，可以验证

$$ (\Phi_0 \oplus \Phi_1)(X) = \sum_{a \in \Sigma} \begin{pmatrix} A_a & 0 \\ 0 & 0 \end{pmatrix} X \begin{pmatrix} A_a & 0 \\ 0 & 0 \end{pmatrix}^* + \sum_{b \in \Gamma} \begin{pmatrix} 0 & 0 \\ 0 & B_b \end{pmatrix} X \begin{pmatrix} 0 & 0 \\ 0 & B_b \end{pmatrix}^* \quad (8.437) $$

由此可知 $\Phi_0 \oplus \Phi_1$ 是完全正定的，如所需。 $\square$

根据定理 7.53，存在通道 $\Phi_0$ 和 $\Phi_1$，使得

$$ \mathrm{H}_{\mathrm{min}}(\Phi_0 \otimes \Phi_1) < \mathrm{H}_{\mathrm{min}}(\Phi_0) + \mathrm{H}_{\mathrm{min}}(\Phi_1). \quad (8.438) $$

可以从这个事实中得到一个单一通道 $\Phi$ 的例子，使得

$$ \mathrm{H}_{\mathrm{min}}(\Phi \otimes \Phi) < 2 \mathrm{H}_{\mathrm{min}}(\Phi). \quad (8.439) $$

以下推论（根据定理 7.53）证明了这一点。

**推论 8.62**。存在一个通道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$，对于某个复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 的选择，使得

$$ \mathrm{H}_{\mathrm{min}}(\Phi \otimes \Phi) < 2 \mathrm{H}_{\mathrm{min}}(\Phi). \quad (8.440) $$

证明：根据定理 7.53，存在复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 以及通道 $\Phi_0, \Phi_1 \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 使得

$$ \mathrm{H}_{\mathrm{min}}(\Phi_0 \otimes \Phi_1) < \mathrm{H}_{\mathrm{min}}(\Phi_0) + \mathrm{H}_{\mathrm{min}}(\Phi_1). \quad (8.441) $$

假设在证明的剩余部分中已经固定了这样的通道选择。设 $\sigma_0, \sigma_1 \in \mathrm{D}(\mathcal{X})$ 为满足以下条件的密度算子

$$ \mathrm{H}(\Phi_0(\sigma_0)) = \mathrm{H}_{\mathrm{min}}(\Phi_0) \quad \text{且} \quad \mathrm{H}(\Phi_1(\sigma_1)) = \mathrm{H}_{\mathrm{min}}(\Phi_1)。 \quad (8.442) $$

定义通道 $\Psi_0, \Psi_1 \in \mathrm{C}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Y})$ 如下

$$ \Psi_0(X) = \Phi_0(X) \otimes \Phi_1(\sigma_1) \quad \text{且} \quad \Psi_1(X) = \Phi_0(\sigma_0) \otimes \Phi_1(X) \quad (8.443) $$

对于所有 $X \in \mathrm{L}(\mathcal{X})$，定义

$$ \Phi = \Psi_0 \oplus \Psi_1 \in \mathrm{C}(\mathcal{X} \oplus \mathcal{X}, (\mathcal{Y} \otimes \mathcal{Y}) \oplus (\mathcal{Y} \otimes \mathcal{Y})). \quad (8.444) $$

仍需验证 $\mathrm{H}_{\min}(\Phi \otimes \Phi) < 2 \, \mathrm{H}_{\min}(\Phi)$。对于任意状态 $\rho \in \mathrm{D}(\mathcal{X} \oplus \mathcal{X})$，可以写成

$$ \rho = \begin{pmatrix} \lambda\rho_0 & X \\ X^* & (1-\lambda)\rho_1 \end{pmatrix} \quad (8.445) $$

对于某个选择的 $\lambda \in [0, 1]$，$\rho_0, \rho_1 \in \mathrm{D}(\mathcal{X})$，以及 $X \in \mathrm{L}(\mathcal{X})$。对 $\Phi$ 的评估得到 $\rho$ 为

$$ \Phi(\rho) = \begin{pmatrix} \lambda\Phi_0(\rho_0) \otimes \Phi_1(\sigma_1) & 0 \\ 0 & (1-\lambda)\Phi_0(\sigma_0) \otimes \Phi_1(\rho_1) \end{pmatrix}, \quad (8.446) $$

以便

$$ \mathrm{H}(\Phi(\rho)) = \left( \lambda (\mathrm{H}(\Phi_0(\rho_0)) + \mathrm{H}(\Phi_1(\sigma_1))) + (1-\lambda) (\mathrm{H}(\Phi_0(\sigma_0)) + \mathrm{H}(\Phi_1(\rho_1))) \right) + \mathrm{H}(\lambda, 1-\lambda). \quad (8.447) $$

可以得出

$$ \mathrm{H}_{\min}(\Phi) = \mathrm{H}_{\min}(\Phi_0) + \mathrm{H}_{\min}(\Phi_1). \quad (8.448) $$

最后，通过以下方程定义一个等距变换 $V \in \mathrm{U}(\mathcal{X} \oplus \mathcal{X}, (\mathcal{X} \oplus \mathcal{X}) \otimes (\mathcal{X} \oplus \mathcal{X}))$:

$$ V(x_0 \otimes x_1) = (x_0 \oplus 0) \otimes (0 \oplus x_1) \quad (8.449) $$

对于所有的 $x_0, x_1 \in \mathcal{X}$ 成立。通过计算可以得出

$$ \mathrm{H}((\Phi \otimes \Phi)(V \xi V^*)) = \mathrm{H}((\Phi_0 \otimes \Phi_1)(\xi)) + \mathrm{H}(\Phi_0(\sigma_0)) + \mathrm{H}(\Phi_1(\sigma_1)) \quad (8.450) $$

对于每个密度算子 $\xi \in \mathrm{D}(\mathcal{X} \otimes \mathcal{X})$。特别地，对于任意选择的 $\xi \in \mathrm{D}(\mathcal{X} \otimes \mathcal{X})$ 满足

$$ \mathrm{H}((\Phi_0 \otimes \Phi_1)(\xi)) = \mathrm{H}_{\min}(\Phi_0 \otimes \Phi_1), \quad (8.451) $$

有一个

$$ \mathrm{H}((\Phi \otimes \Phi)(V \xi V^*)) = \mathrm{H}_{\min}(\Phi_0 \otimes \Phi_1) + \mathrm{H}_{\min}(\Phi_0) + \mathrm{H}_{\min}(\Phi_1), \quad (8.452) $$

因此 $\mathrm{H}_{\min}(\Phi \otimes \Phi) < 2 \, \mathrm{H}_{\min}(\Phi)$ 如所述。 $\square$

## 从最小输出熵到最大霍勒沃容量

下面将描述的构造使得可以得出存在一个通道 $\Psi$，其霍勒沃容量是超加性的，即

$$\chi(\Psi \otimes \Psi) > 2\chi(\Psi), \tag{8.453}$$

通过推论 8.62 得出。

假设 $\mathcal{X}$ 和 $\mathcal{Y}$ 是复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 是一个任意的通道。进一步假设 $\Sigma$ 是一个字母表，

$$\{U_a : a \in \Sigma\} \subset \mathrm{U}(\mathcal{Y}) \tag{8.454}$$

是一组具有完全去极化通道性质的酉算符集合 $\Omega \in \mathrm{C}(\mathcal{Y})$，由以下给出：

$$\Omega(Y) = \frac{1}{|\Sigma|} \sum_{a \in \Sigma} U_a Y U_a^* \tag{8.455}$$

（这样的集合可以从第 4.1.2 节中定义的离散 Weyl 算符中得到。）让 $\mathcal{Z} = \mathbb{C}^\Sigma$ 并通过以下方程定义一个新的通道 $\Psi \in \mathrm{C}(\mathcal{Z} \otimes \mathcal{X}, \mathcal{Y})$：

$$\Psi(E_{a,b} \otimes X) = \begin{cases} U_a \Phi(X) U_a^* & \text{如果 } a = b \\ 0 & \text{否则} \end{cases} \tag{8.456}$$

对于所有 $a, b \in \Sigma$ 和 $X \in \mathrm{L}(\mathcal{X})$ 成立。

更直观地说，通道 $\Psi$ 的作用可以描述为：将一对寄存器 $(Z, X)$ 作为输入，并对寄存器 $Z$ 进行测量，使用标准基底 $\mathcal{Z}$，得到一个符号 $a \in \Sigma$。通道 $\Phi$ 应用于 $X$，得到一个寄存器 $Y$，并且使用由 $U_a$ 描述的酉通道对 $Y$ 进行应用。测量结果 $a$ 被丢弃，$Y$ 被视为通道的输出。

如下命题所示，以这种方式构建的通道 $\Psi$ 的霍勒沃容量由通道 $\Phi$ 的最小输出熵确定。

**命题 8.63.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道。还有一个字母表 $\Sigma$，设 $\{U_a : a \in \Sigma\} \subset \mathrm{U}(\mathcal{Y})$ 为一组酉算子集合，对于所有的 $Y \in \mathrm{L}(\mathcal{Y})$，使得方程 (8.455) 成立。设 $\mathcal{Z}=\mathbb{C}^{\Sigma}$，对于所有的 $a, b \in \Sigma$ 和 $X \in \mathrm{L}(\mathcal{X})$，使得方程 (8.456) 成立的通道 $\Psi \in \mathrm{C}(\mathcal{Z} \otimes \mathcal{X}, \mathcal{Y})$ 满足：

$$\chi(\Psi)=\log (\operatorname{dim}(\mathcal{Y}))-\mathrm{H}_{\min }(\Phi). \tag{8.458}$$

证明。首先考虑集合 $\eta: \Sigma \to \operatorname{Pos}(\mathcal{Z} \otimes \mathcal{X})$ 的系列定义为

$$\eta(a)=\frac{1}{|\Sigma|} E_{a, a} \otimes \rho \tag{8.459}$$

对于所有的 $a \in \Sigma$，其中 $\rho \in \mathrm{D}(\mathcal{X})$ 是任意满足 $\mathrm{H}_{\min }(\Phi)=\mathrm{H}(\Phi(\rho))$ 的状态。则有

$$\begin{aligned} \chi(\Psi(\eta)) & =\mathrm{H}\left(\frac{1}{|\Sigma|} \sum_{a \in \Sigma} U_{a} \Phi(\rho) U_{a}^{*}\right)-\frac{1}{|\Sigma|} \sum_{a \in \Sigma} \mathrm{H}\left(U_{a} \Phi(\rho) U_{a}^{*}\right) \\ & =\mathrm{H}(\Omega(\Phi(\rho)))-\mathrm{H}(\Phi(\rho)) \\ & =\log (\operatorname{dim}(\mathcal{Y}))-\mathrm{H}_{\min }(\Phi). \end{aligned} \tag{8.461}$$

因此成立

$$\chi(\Psi) \geq \log (\operatorname{dim}(\mathcal{Y}))-\mathrm{H}_{\min }(\Phi). \tag{8.462}$$

接下来，考虑任意的状态 $\sigma \in \mathrm{D}(\mathcal{Z} \otimes \mathcal{X})$。对于 $\Delta \in \mathrm{C}(\mathcal{Z})$ 表示完全退相干通道，可以写成

$$(\Delta \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(\sigma)=\sum_{a \in \Sigma} q(a) E_{a, a} \otimes \tilde{\varsigma}_{a}, \tag{8.463}$$

对于某个概率向量 $q \in \mathcal{P}(\Sigma)$ 和一组状态 $\{\tilde{\varsigma}_{a}: a \in \Sigma\} \subseteq \mathrm{D}(\mathcal{X})$。成立

$$\Psi(\sigma)=\sum_{a \in \Sigma} q(a) U_{a} \Phi\left(\tilde{\varsigma}_{a}\right) U_{a}^* \tag{8.465}$$

因此

$$\mathrm{H}(\Psi(\sigma)) \geq \sum_{a \in \Sigma} q(a) \mathrm{H}\left(\Phi\left(\tilde{\varsigma}_{a}\right)\right) \geq \mathrm{H}_{\min }(\Phi) \tag{8.466}$$

通过冯·诺依曼熵函数的凹性（定理 5.25），最后考虑一个任意的集合 $\eta : \Gamma \to \operatorname{Pos}(\mathcal{Z} \otimes \mathcal{X})$，写作

$$\eta(b) = p(b) \sigma_b \tag{8.467}$$

对于每个 $b \in \Gamma$，其中 $p \in \mathcal{P}(\Gamma)$ 是一个概率向量，且 $\{\sigma_b : b \in \Gamma\} \subseteq \mathrm{D}(\mathcal{Z} \otimes \mathcal{X})$ 是一组状态。它成立

$$\begin{aligned} \chi(\Psi(\eta)) &= \mathrm{H}\left(\sum_{b \in \Gamma} p(b) \Psi(\sigma_b)\right) - \sum_{b \in \Gamma} p(b) \mathrm{H}(\Psi(\sigma_b)) \\ &\leq \log(\operatorname{dim}(\mathcal{Y})) - \mathrm{H}_{\min}(\Phi). \end{aligned} \tag{8.469}$$

由于集合 $\eta$ 是任意选择的，因此

$$\chi(\Psi) \leq \log(\operatorname{dim}(\mathcal{Y})) - \mathrm{H}_{\min}(\Phi), \tag{8.470}$$

这完成了证明。 $\square$

**定理 8.64.** 存在一个通道 $\Psi \in \mathrm{C}(\mathcal{W}, \mathcal{Y})$，对于某个复欧几里得空间 $\mathcal{W}$ 和 $\mathcal{Y}$ 的选择，使得

$$\chi(\Psi \otimes \Psi) > 2\chi(\Psi). \tag{8.471}$$

证明。根据推论 8.62，存在复欧几里得空间 $\mathcal{X}$ 和 $\mathcal{Y}$ 以及一个通道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 使得不等式

$$\mathrm{H}_{\min}(\Phi \otimes \Phi) < 2 \mathrm{H}_{\min}(\Phi) \tag{8.472}$$

成立。设 $\Sigma$ 为一个字母表，且 $\{U_a : a \in \Sigma\} \subset \mathrm{U}(\mathcal{Y})$ 是一组酉算子，满足

$$\Omega(Y) = \frac{1}{|\Sigma|} \sum_{a \in \Sigma} U_a Y U_a^* \tag{8.474}$$

对于所有 $Y \in \mathrm{L}(\mathcal{Y})$。同时，设 $\mathcal{Z} = \mathbb{C}^{\Sigma}$，且 $\Psi \in \mathrm{C}(\mathcal{Z} \otimes \mathcal{X}, \mathcal{Y})$ 是一个通道，根据上面的方程 (8.456) 对于所有的 $a, b \in \Sigma$ 和 $X \in \mathrm{L}(\mathcal{X})$ 定义。

在输入空间的张量因子的排列变换下，$\Psi \otimes \Psi$ 等价于通道 $\Xi \in \mathrm{C}((\mathcal{Z} \otimes \mathcal{Z}) \otimes (\mathcal{X} \otimes \mathcal{X}), \mathcal{Y} \otimes \mathcal{Y})$，该通道可以通过类似的构造从通道 $\Phi \otimes \Phi$ 获得，使用一组酉算子：

$$\{U_a \otimes U_b : (a, b) \in \Sigma \times \Sigma\} \subset \mathrm{U}(\mathcal{Y} \otimes \mathcal{Y}). \tag{8.475}$$

因此，根据命题 8.63 可得

$$\chi(\Psi) = \log(\operatorname{dim}(\mathcal{Y})) - \mathrm{H}_{\min}(\Phi) \tag{8.476}$$

而

$$\chi(\Psi \otimes \Psi) = \log(\operatorname{dim}(\mathcal{Y} \otimes \mathcal{Y})) - \mathrm{H}_{\min}(\Phi \otimes \Phi) > 2\chi(\Psi). \tag{8.477}$$

取 $\mathcal{W} = \mathcal{Z} \otimes \mathcal{X}$，因此定理得证。 $\square$

这个定理的一个结果是，类似于 Holevo-Schumacher-Westmoreland 定理（定理 8.30），但没有正则化的陈述在一般情况下不成立；因为

$$\mathrm{C}(\Phi) \ge \frac{\chi(\Phi \otimes \Phi)}{2}, \tag{8.478}$$

对于某些选择的通道 $\Phi$，有 $\mathrm{C}(\Phi) > \chi(\Phi)$ 成立。

### 8.3.2 量子信道容量的超激活

本小节的目的是展示超激活现象，即两个零容量通道的张量积具有正的量子容量。作为副产品，我们得到了一个满足条件的通道 $\Psi$ 的例子：

$$\mathrm{I}_c(\Psi \otimes \Psi) > 2 \mathrm{I}_c(\Psi). \tag{8.479}$$

#### 两类零容量通道

可以证明某些类别的通道具有零量子容量。其 Choi 算子为 PPT 和自补通道的通道属于这一类别。以下命题证明了 Choi 算子为 PPT 的通道必定具有零容量。

**命题 8.65.** 设 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，$\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道，使得 $J(\Phi) \in \mathrm{PPT}(\mathcal{Y} : \mathcal{X})$ 成立。则有 $\mathrm{Q}(\Phi) = 0$ 成立。

证明。证明的第一步是建立对于每个选择的复欧几里得空间 $\mathcal{W}$ 和密度算子 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{W})$，有

$$(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})})(\rho) \in \mathrm{PPT}(\mathcal{Y} : \mathcal{W}). \tag{8.480}$$

为了达到这个目标，观察到对于任意选择的复欧几里得空间 $\mathcal{W}$ 和半正定算子 $P \in \mathrm{Pos}(\mathcal{X} \otimes \mathcal{W})$，必须存在一个完全正映射 $\Psi_P \in \mathrm{CP}(\mathcal{X}, \mathcal{W})$ 满足

$$P = (\mathbb{1}_{\mathrm{L}(\mathcal{X})} \otimes \Psi_P) \left(\mathrm{vec}(\mathbb{1}_{\mathcal{X}}) \mathrm{vec}(\mathbb{1}_{\mathcal{X}})^*\right). \tag{8.481}$$

（映射 $\Psi_P$ 通过交换 $P$ 的张量因子来唯一确定。）由此可知，对于任意复欧几里得空间 $\mathcal{W}$ 和任意密度算子 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{W})$，必须有

$$\begin{aligned} &(T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})})(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})})(\rho) \\ &= (\mathbb{1}_{\mathrm{L}(\mathcal{Y})} \otimes \Psi_{\rho})(T \otimes \mathbb{1}_{\mathrm{L}(\mathcal{X})})(J(\Phi)) \in \mathrm{Pos}(\mathcal{Y} : \mathcal{W}) \end{aligned} \tag{8.482}$$

由于 $\Psi_{\rho}$ 是完全正的且 $J(\Phi) \in \mathrm{PPT}(\mathcal{Y} : \mathcal{X})$，这建立了 (8.480)。

现在，根据假设 $J(\Phi) \in \mathrm{PPT}(\mathcal{Y} : \mathcal{X})$，对于每个正整数 $n$，有

$$J(\Phi^{\otimes n}) \in \mathrm{PPT}(\mathcal{Y}^{\otimes n} : \mathcal{X}^{\otimes n}) \tag{8.483}$$

对于每个正整数 $n$ 和 $m$ 的选择，对于 $\mathcal{Z} = \mathbb{C}^{\Gamma}$，其中 $\Gamma = \{0, 1\}$，以及任意通道 $\Xi \in \mathrm{C}(\mathcal{Y}^{\otimes n}, \mathcal{Z}^{\otimes m})$，因此成立

$$(\Xi\Phi^{\otimes n} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}^{\otimes m})(\rho) \in \mathrm{PPT}(\mathcal{Z}^{\otimes m} : \mathcal{Z}^{\otimes m}) \tag{8.484}$$

对于每个密度算子 $\rho \in \mathrm{D}(\mathcal{X}^{\otimes n} \otimes \mathcal{Z}^{\otimes m})$。根据命题 6.47，因此有

$$F\left(2^{-m} \mathrm{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m}) \mathrm{vec}(\mathbb{1}_{\mathcal{Z}}^{\otimes m})^*, (\Xi\Phi^{\otimes n} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Z})}^{\otimes m})(\rho)\right) \leq 2^{-m/2}. \tag{8.485}$$

对于每个正实数 $\alpha > 0$，必须有 $\alpha$ 不能被 $\Phi$ 实现纠缠生成。因此，$\Phi$ 对于纠缠生成的容量为零，根据定理 8.50，有 $\mathrm{Q}(\Phi) = 0$。 $\square$

上述提到的第二类具有零量子容量的信道是自补信道。这些是信道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$，使得存在一个等距映射 $A \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Y})$，使得
$$\Phi(X) = \left( \mathbb{1}_{\mathrm{L}(\mathcal{Y})} \otimes \mathrm{Tr} \right)(AXA^*) = \left( \mathrm{Tr} \otimes \mathbb{1}_{\mathrm{L}(\mathcal{Y})} \right)(AXA^*) \eqno(8.486)$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。

根据命题 8.17，对于每个状态 $\sigma \in \mathrm{D}(\mathcal{X})$，通过自补信道 $\Phi$ 的相干信息必须为零：
$$\mathrm{I}_c(\sigma; \Phi) = \mathrm{H}(\Phi(\sigma)) - \mathrm{H}(\Phi(\sigma)) = 0. \eqno(8.487)$$
由于每个自补信道的张量幂必然是自补的，量子容量定理（定理 8.59）暗示了自补信道的量子容量为零。以下命题陈述了这一观察的更一般变体。

**命题 8.66.** 让 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间，让 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 和 $\Psi \in \mathrm{C}(\mathcal{X}, \mathcal{Z})$ 为互补信道，并假设存在一个信道 $\Xi \in \mathrm{C}(\mathcal{Z}, \mathcal{Y})$ 使得 $\Phi = \Xi\Psi$。则 $\Phi$ 具有零量子容量：$\mathrm{Q}(\Phi) = 0$。

证明：对于每个正整数 $n$，有
$$\mathrm{I}_c(\sigma; \Phi^{\otimes n}) = \mathrm{I}_c(\sigma; \Xi^{\otimes n} \Psi^{\otimes n}) \leq \mathrm{I}_c(\sigma; \Psi^{\otimes n}) \eqno(8.488)$$
根据命题 8.15。因为 $\Psi$ 是 $\Phi$ 的互补信道，所以对于每个正整数 $n$，$\Psi^{\otimes n}$ 是 $\Phi^{\otimes n}$ 的互补信道，因此
$$\begin{aligned} \mathrm{I}_c(\sigma; \Phi^{\otimes n}) &= \mathrm{H}(\Phi^{\otimes n}(\sigma)) - \mathrm{H}(\Psi^{\otimes n}(\sigma)) \\ &= -\mathrm{I}_c(\sigma; \Psi^{\otimes n}) \leq -\mathrm{I}_c(\sigma; \Phi^{\otimes n}), \end{aligned} \eqno(8.489)$$
这意味着 $\mathrm{I}_c(\sigma; \Phi^{\otimes n}) \leq 0$。根据定理 8.59，由此得 $\mathrm{Q}(\Phi) = 0$，证明完成。 $\square$

**注 8.67.** 形式为 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 的信道，若存在一个信道 $\Psi \in \mathrm{C}(\mathcal{X}, \mathcal{Z})$ 与 $\Phi$ 互补，以及一个信道 $\Xi \in \mathrm{C}(\mathcal{Z}, \mathcal{Y})$ 使得 $\Phi = \Xi\Psi$，则该信道被称为反可降解信道（anti-degradable channels）。

## 50%擦除通道

一个 50% 擦除通道是一种在下面将要介绍的超激活示例中起特殊作用的简单的自补信道。

对于任意选择的复欧几里得空间 $\mathcal{X}$, 相对于 $\mathcal{X}$ 定义的 50% 擦除通道是信道 $\Xi \in \mathrm{C}(\mathcal{X}, \mathbb{C} \oplus \mathcal{X})$，定义为
$$\Xi(X) = \frac{1}{2} \begin{pmatrix} \text{Tr}(X) & 0 \\ 0 & X \end{pmatrix} \eqno(8.490)$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。

直观地说，50% 擦除通道以 1/2 的概率作为恒等信道，否则其输入将丢失（或擦除）。在假设 $\mathcal{X} = \mathbb{C}^\Sigma$ 的情况下，对于给定的字母表 $\Sigma$，可以将复欧几里得空间 $\mathbb{C} \oplus \mathcal{X}$ 与 $\mathbb{C}^{\{\#\} \cup \Sigma}$ 相关联，其中 # 是一个特殊的空白符号，不包含在 $\Sigma$ 中。根据这种解释，输入被擦除的事件可以与产生空白符号 # 相关联，因此
$$\Xi(X) = \frac{1}{2} X + \frac{1}{2} \text{Tr}(X) E_{\#, \#} \eqno(8.491)$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。值得注意的是，对于这个信道是否发生了擦除没有任何歧义。情况类似于通过邮政系统发送信件：以 1/2 的概率，信件被收到，否则收到一个空信封（而不是信件在接收者不知情的情况下丢失）。对于每个选择的 $\mathcal{X}$，50% 擦除信道 $\Xi \in \mathrm{C}(\mathcal{X}, \mathbb{C} \oplus \mathcal{X})$ 是自补的：使用 $\mathbb{C} \oplus \mathcal{X}$ 与 $\mathbb{C}^{\{\#\} \cup \Sigma}$ 的关联，其中 $\Sigma$ 是不包含空白符号 # 的给定字母表，有
$$\Xi(X) = (\text{Tr} \otimes \mathbb{1}) (A X A^*) = (\mathbb{1} \otimes \text{Tr}) (A X A^*) \eqno(8.492)$$
对于 $A \in \mathrm{U}(\mathcal{X}, (\mathbb{C} \oplus \mathcal{X}) \otimes (\mathbb{C} \oplus \mathcal{X}))$ 作为等距映射定义为
$$A = \frac{1}{\sqrt{2}} \sum_{a \in \Sigma} (e_a \otimes e_{\#} + e_{\#} \otimes e_a) e_a^* . \eqno(8.493)$$
由此可得 $\mathrm{Q}(\Xi) = 0$。

## Smith和Yard的一个定理

以下定理允许我们对信道与一个 50% 擦除信道的最大相干信息进行下界证明，前提是空间足够大。对于一个适当选择的零容量信道与一个 50% 擦除信道的张量积，该定理导致了超激活现象的证明。

**定理 8.68 (Smith-Yard).** 设 $\mathcal{X}, \mathcal{Y}$ 和 $\mathcal{Z}$ 为复欧几里得空间，设 $A \in \mathrm{U}(\mathcal{X}, \mathcal{Y} \otimes \mathcal{Z})$ 为一个等距映射，且 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 和 $\Psi \in \mathrm{C}(\mathcal{X}, \mathcal{Z})$ 为互补信道，定义如下：
$$\Phi(X) = \text{Tr}_{\mathcal{Z}}(AXA^*) \quad \text{且} \quad \Psi(X) = \text{Tr}_{\mathcal{Y}}(AXA^*) \eqno(8.494)$$
对于每个 $X \in \mathrm{L}(\mathcal{X})$。同时设 $\Sigma$ 为一个字母表，$\eta : \Sigma \to \text{Pos}(\mathcal{X})$ 为一个态集合，$\mathcal{W}$ 为一个满足维度条件的复欧几里得空间，即 $\dim(\mathcal{W}) \geq \sum_{a \in \Sigma} \text{rank}(\eta(a))$。则存在一个状态 $\rho \in \mathrm{D}(\mathcal{X} \otimes \mathcal{W})$ 使得对于 $\Xi \in \mathrm{C}(\mathcal{W}, \mathbb{C} \oplus \mathcal{W})$ 表示 $\mathcal{W}$ 上的 50% 擦除信道，成立：
$$\mathrm{I}_{\mathrm{c}}(\rho; \Phi \otimes \Xi) = \frac{1}{2} \chi(\Phi(\eta)) - \frac{1}{2} \chi(\Psi(\eta)). \eqno(8.496)$$

证明：根据假设，有 $\dim(\mathcal{W}) \geq \sum_{a \in \Sigma} \text{rank}(\eta(a))$，可以选择一个向量集合 $\{u_a : a \in \Sigma\} \subset \mathcal{X} \otimes \mathcal{W}$, 使得它满足
$$\text{Tr}_{\mathcal{W}}(u_a u_a^*) = \eta(a) \eqno(8.498)$$
对于每个 $a \in \Sigma$, 且满足
$$\{\text{Tr}_{\mathcal{X}}(u_a u_a^*) : a \in \Sigma\} \eqno(8.499)$$
是一组正交的算子。设 $\mathcal{V} = \mathbb{C}^\Sigma$, 定义一个单位向量
$$u = \sum_{a \in \Sigma} e_a \otimes u_a \in \mathcal{V} \otimes \mathcal{X} \otimes \mathcal{W}, \eqno(8.500)$$
可以观察到，由于 (8.499) 是一组正交集，它满足
$$\operatorname{Tr}_{\mathcal{W}}(u u^{*}) = \sum_{a \in \Sigma} E_{a, a} \otimes \eta(a). \eqno(8.501)$$
对于单位向量 $v \in \mathcal{V} \otimes \mathcal{Y} \otimes \mathcal{Z} \otimes \mathcal{W}$ 的定义为 $v = (\mathbb{1}_{\mathcal{V}} \otimes A \otimes \mathbb{1}_{\mathcal{W}})u$, 因此成立
$$\operatorname{Tr}_{\mathcal{W}}(v v^{*}) = \sum_{a \in \Sigma} E_{a, a} \otimes A \eta(a) A^{*}. \eqno(8.502)$$
50% 擦除信道 $\Xi$ 具有以下特性：
$$\mathrm{H}((\Phi \otimes \Xi)(\rho)) = \frac{1}{2} \mathrm{H}\left((\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})})(\rho)\right) + \frac{1}{2} \mathrm{H}\left(\Phi(\operatorname{Tr}_{\mathcal{W}}(\rho))\right) + 1, \eqno(8.503)$$
同样，对于信道 $\Psi$ 而言，可以用 $\Psi$ 来替代 $\Phi$。由于 $\Psi$ 是 $\Phi$ 的互补信道，$\Xi$ 是自补信道，因此有
$$\begin{aligned} \mathrm{I}_{\mathrm{c}}(\rho ; \Phi \otimes \Xi) & =\mathrm{H}((\Phi \otimes \Xi)(\rho))-\mathrm{H}((\Psi \otimes \Xi)(\rho)) \\ & =\frac{1}{2}\left(\mathrm{H}\left(\left(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\rho)\right)-\mathrm{H}\left(\left(\Psi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\rho)\right)\right) \\ & \quad +\frac{1}{2}\left(\mathrm{H}\left(\Phi\left(\operatorname{Tr}_{\mathcal{W}}(\rho)\right)\right)-\mathrm{H}\left(\Psi\left(\operatorname{Tr}_{\mathcal{W}}(\rho)\right)\right)\right) . \end{aligned} \eqno(8.504)$$
现在，让 $V, Y, Z$ 和 $W$ 分别对应于空间 $\mathcal{V}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$ 的寄存器，并考虑复合寄存器 $(V, Y, Z, W)$ 处于纯态 $vv^{*}$。成立
$$\begin{aligned} \mathrm{H}\left(\left(\Phi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\rho)\right) & =\mathrm{H}(Y, W)=\mathrm{H}(V, Z), \\ \mathrm{H}\left(\left(\Psi \otimes \mathbb{1}_{\mathrm{L}(\mathcal{W})}\right)(\rho)\right) & =\mathrm{H}(Z, W)=\mathrm{H}(V, Y), \\ \mathrm{H}\left(\Phi\left(\operatorname{Tr}_{\mathcal{W}}(\rho)\right)\right) & =\mathrm{H}(Y), \\ \mathrm{H}\left(\Psi\left(\operatorname{Tr}_{\mathcal{W}}(\rho)\right)\right) & =\mathrm{H}(Z), \end{aligned} \eqno(8.505)$$
因此
$$\mathrm{I}_{\mathrm{c}}(\rho ; \Phi \otimes \Xi) = \frac{1}{2} (\mathrm{H}(V, Z) - \mathrm{H}(V, Y)) + \frac{1}{2} (\mathrm{H}(Y) - \mathrm{H}(Z)) = \frac{1}{2} \mathrm{I}(V : Y) - \frac{1}{2} \mathrm{I}(V : Z) = \frac{1}{2} \chi(\Phi(\eta)) - \frac{1}{2} \chi(\Psi(\eta)), \eqno(8.506)$$
如所需。 $\square$

## 超激活的明确例子

基于定理 8.68, 现在将描述超激活现象的一个例子。第一步是定义一个零容量信道 $\Phi$ 如下。让
$$\alpha = \sqrt{\sqrt{2}-1}, \quad \beta = \sqrt{1 - \frac{1}{\sqrt{2}}}, \quad \text{和} \quad \gamma = \sqrt{\frac{1}{\sqrt{2}} - \frac{1}{2}}, \eqno(8.507)$$
定义 $A_1, \dots, A_6 \in \mathrm{L}(\mathbb{C}^4)$ 为
$$A_{1}=\begin{pmatrix} 0 & 0 & \alpha & 0 \\ 0 & 0 & 0 & 0 \\ \gamma & 0 & 0 & 0 \\ 0 & \gamma & 0 & 0 \end{pmatrix}, \quad A_{2}=\begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & \alpha \\ -\gamma & 0 & 0 & 0 \\ 0 & \gamma & 0 & 0 \end{pmatrix},$$
$$A_{3}=\begin{pmatrix} \beta & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & \beta & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}, \quad A_{4}=\begin{pmatrix} 0 & 0 & 0 & 0 \\ \beta & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & \beta \end{pmatrix}, \eqno(8.508)$$
$$A_{5}=\begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & \beta & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & -\beta \end{pmatrix}, \quad A_{6}=\begin{pmatrix} 0 & \beta & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & \beta & 0 \end{pmatrix},$$
并定义 $\Phi \in \mathrm{C}(\mathbb{C}^4)$ 为
$$\Phi(X) = \sum_{k=1}^6 A_k X A_k^* \eqno(8.509)$$
对于每个 $X \in \mathrm{L}(\mathbb{C}^4)$。

事实上，$\Phi$ 是一个零容量信道，这是因为 $\Phi$ 的 Choi 表示是一个 PPT 算子。验证这个断言的一种方法是检查
$$(\mathcal{T} \otimes \mathbb{1}_{\mathrm{L}(\mathbb{C}^4)})(J(\Phi)) = J(\Theta) \eqno(8.510)$$
对于 $\Theta \in \mathrm{C}(\mathbb{C}^4)$，即定义为
$$\Theta(X) = \sum_{k=1}^6 B_k X B_k^* \eqno(8.511)$$对于每个 $X \in L(\mathbb{C}^4)$, 其中 $B_1, \dots, B_6 \in L(\mathbb{C}^4)$ 如下所示:

$$\begin{aligned} B_1 &= \begin{pmatrix} 0 & 0 & \alpha & 0 \\ 0 & 0 & 0 & 0 \\ \gamma & 0 & 0 & 0 \\ 0 & \gamma & 0 & 0 \end{pmatrix}, & B_2 &= \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & \alpha \\ \gamma & 0 & 0 & 0 \\ 0 & -\gamma & 0 & 0 \end{pmatrix}, \\ B_3 &= \begin{pmatrix} \beta & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & \beta & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}, & B_4 &= \begin{pmatrix} 0 & 0 & 0 & 0 \\ \beta & 0 & 0 & 0 \\ 0 & 0 & 0 & -\beta \\ 0 & 0 & 0 & 0 \end{pmatrix}, \quad (8.512) \\ B_5 &= \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & \beta & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & \beta \end{pmatrix}, & B_6 &= \begin{pmatrix} 0 & \beta & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & \beta & 0 \end{pmatrix}. \end{aligned}$$

因此，根据命题 8.65，$\Phi$ 的量子容量为零。

与 $\Phi$ 互补的信道是由 $\Psi \in \mathrm{C}(\mathbb{C}^4, \mathbb{C}^6)$ 定义的。

$$\Psi(X) = \sum_{k=1}^4 C_k X C_k^* \quad (8.513)$$

对于每个 $X \in L(\mathbb{C}^4)$, 其中

$$\begin{aligned} C_1 &= \begin{pmatrix} 0 & 0 & \alpha & 0 \\ 0 & 0 & 0 & 0 \\ \beta & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & \beta & 0 & 0 \end{pmatrix}, & C_2 &= \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & \alpha \\ 0 & 0 & 0 & 0 \\ \beta & 0 & 0 & 0 \\ 0 & \beta & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}, \\ & & & \quad (8.514) \\ C_3 &= \begin{pmatrix} \gamma & 0 & 0 & 0 \\ -\gamma & 0 & 0 & 0 \\ 0 & 0 & \beta & 0 \\ 0 & 0 & 0 & \beta \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}, & C_4 &= \begin{pmatrix} 0 & \gamma & 0 & 0 \\ 0 & \gamma & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & -\beta \\ 0 & 0 & \beta & 0 \end{pmatrix}. \end{aligned}$$

最后，定义 $\Sigma = \{0, 1\}$，定义密度算子

$$\sigma_0 = \frac{1}{2} \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix} \text{ 和 } \sigma_1 = \frac{1}{2} \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}, \quad (8.515)$$

并定义一个集合 $\eta : \Sigma \rightarrow \text{Pos}(\mathbb{C}^4)$ 为 $\eta(0) = \sigma_0/2$ 和 $\eta(1) = \sigma_1/2$。
有以下关系

$$\Phi(\sigma_0) = \begin{pmatrix} \frac{2-\sqrt{2}}{2} & 0 & 0 & 0 \\ 0 & \frac{2-\sqrt{2}}{2} & 0 & 0 \\ 0 & 0 & \frac{\sqrt{2}-1}{2} & 0 \\ 0 & 0 & 0 & \frac{\sqrt{2}-1}{2} \end{pmatrix} \quad (8.516)$$

和

$$\Phi(\sigma_1) = \begin{pmatrix} \frac{\sqrt{2}-1}{2} & 0 & 0 & 0 \\ 0 & \frac{\sqrt{2}-1}{2} & 0 & 0 \\ 0 & 0 & \frac{2-\sqrt{2}}{2} & 0 \\ 0 & 0 & 0 & \frac{2-\sqrt{2}}{2} \end{pmatrix}, \quad (8.517)$$

而

$$\Psi(\sigma_0) = \Psi(\sigma_1) = \begin{pmatrix} \frac{\sqrt{2}-1}{2} & 0 & 0 & 0 & 0 & 0 \\ 0 & \frac{\sqrt{2}-1}{2} & 0 & 0 & 0 & 0 \\ 0 & 0 & \frac{2-\sqrt{2}}{4} & 0 & 0 & 0 \\ 0 & 0 & 0 & \frac{2-\sqrt{2}}{4} & 0 & 0 \\ 0 & 0 & 0 & 0 & \frac{2-\sqrt{2}}{4} & 0 \\ 0 & 0 & 0 & 0 & 0 & \frac{2-\sqrt{2}}{4} \end{pmatrix}. \quad (8.518)$$

因此有

$$\chi(\Phi(\eta)) = \text{H}\left(\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4}\right) - \text{H}\left(\frac{2-\sqrt{2}}{2}, \frac{2-\sqrt{2}}{2}, \frac{\sqrt{2}-1}{2}, \frac{\sqrt{2}-1}{2}\right) > \frac{1}{50}, \quad (8.519)$$

而

$$\chi(\Psi(\eta)) = 0. \quad (8.520)$$

根据定理 8.68，必然存在一个密度算子 $\rho \in \text{D}(\mathbb{C}^4 \otimes \mathbb{C}^4)$ 使得

$$\text{I}_{\text{c}}(\rho; \Phi \otimes \Xi) > \frac{1}{100}, \quad (8.521)$$

对于 $\Xi \in \text{C}(\mathbb{C}^4, \mathbb{C} \oplus \mathbb{C}^4)$ 是一个 50% 擦除通道。因此有 $Q(\Phi) = Q(\Xi) = 0$，而 $Q(\Phi \otimes \Xi) > 0$。

## 量子容量定理中的正则化需求

上述超激活示例说明了最大相干信息不是可加的；有

$$I_c(\Phi \otimes \Xi) > I_c(\Phi) + I_c(\Xi) \quad (8.522)$$

对于在该示例中指定的通道 $\Phi$ 和 $\Xi$。由于这些通道是不同的，不能立即得出形如

$$I_c(\Psi^{\otimes n}) > n I_c(\Psi) \quad (8.523)$$

的严格不等式对于任意选择的信道 $\Psi$ 和正整数 $n$ 成立。然而，可以得出这样的不等式成立（对于 $n = 2$），通过使用类似于在 Holevo 容量和最小输出熵的上下文中使用的直和构造。以下三个关于信道直和的命题将用于得出这个结论。

**命题 8.69**。让 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0, \mathcal{Y}_1, \mathcal{Z}_0,$ 和 $\mathcal{Z}_1$ 为复欧几里得空间，并且让 $\Phi_0 \in \mathrm{C}(\mathcal{X}_0, \mathcal{Y}_0), \Phi_1 \in \mathrm{C}(\mathcal{X}_1, \mathcal{Y}_1), \Psi_0 \in \mathrm{C}(\mathcal{X}_0, \mathcal{Z}_0),$ 并且 $\Psi_1 \in \mathrm{C}(\mathcal{X}_1, \mathcal{Z}_1)$ 是互补的信道，其中 $\Psi_0$ 是对 $\Phi_0$ 的互补，$\Psi_1$ 是对 $\Phi_1$ 的互补。信道 $\Psi_0 \oplus \Psi_1$ 是与 $\Phi_0 \oplus \Phi_1$ 互补的。

**证明**。设 $A_0 \in \mathrm{U}(\mathcal{X}_0, \mathcal{Y}_0 \otimes \mathcal{Z}_0)$ 且 $A_1 \in \mathrm{U}(\mathcal{X}_1, \mathcal{Y}_1 \otimes \mathcal{Z}_1)$ 是等距映射，满足以下方程对于所有 $X_0 \in \mathrm{L}(\mathcal{X}_0)$ 且 $X_1 \in \mathrm{L}(\mathcal{X}_1)$：

$$\begin{aligned} \Phi_0(X_0) &= \mathrm{Tr}_{\mathcal{Z}_0}(A_0 X_0 A_0^*) & \Psi_0(X_0) &= \mathrm{Tr}_{\mathcal{Y}_0}(A_0 X_0 A_0^*) \\ \Phi_1(X_1) &= \mathrm{Tr}_{\mathcal{Z}_1}(A_1 X_1 A_1^*) & \Psi_1(X_1) &= \mathrm{Tr}_{\mathcal{Y}_1}(A_1 X_1 A_1^*) \end{aligned} \quad (8.524)$$

设 $W \in \mathrm{U}((\mathcal{Y}_0 \otimes \mathcal{Z}_0) \oplus (\mathcal{Y}_1 \otimes \mathcal{Z}_1), (\mathcal{Y}_0 \oplus \mathcal{Y}_1) \otimes (\mathcal{Z}_0 \oplus \mathcal{Z}_1))$ 由方程定义的等距变换

$$\begin{aligned} W( & (y_0 \otimes z_0) \oplus (y_1 \otimes z_1)) \\ &= (y_0 \oplus 0) \otimes (z_0 \oplus 0) + (0 \oplus y_1) \otimes (0 \oplus z_1) \end{aligned} \quad (8.525)$$

对于每个 $y_0 \in \mathcal{Y}_0, y_1 \in \mathcal{Y}_1, z_0 \in \mathcal{Z}_0,$ 和 $z_1 \in \mathcal{Z}_1.$ 这些方程

$$\begin{aligned} (\Phi_0 \oplus \Phi_1)(X) &= \mathrm{Tr}_{\mathcal{Z}_0 \oplus \mathcal{Z}_1} \left( W \begin{pmatrix} A_0 & 0 \\ 0 & A_1 \end{pmatrix} X \begin{pmatrix} A_0^* & 0 \\ 0 & A_1^* \end{pmatrix} W^* \right) \\ (\Psi_0 \oplus \Psi_1)(X) &= \mathrm{Tr}_{\mathcal{Y}_0 \oplus \mathcal{Y}_1} \left( W \begin{pmatrix} A_0 & 0 \\ 0 & A_1 \end{pmatrix} X \begin{pmatrix} A_0^* & 0 \\ 0 & A_1^* \end{pmatrix} W^* \right) \end{aligned} \quad (8.526)$$

对于所有 $X \in \mathrm{L}(\mathcal{X}_0 \oplus \mathcal{X}_1)$ 成立，这意味着 $\Psi_0 \oplus \Psi_1$ 与 $\Phi_0 \oplus \Phi_1$ 是互补的，如所需。 $\square$

**命题 8.70**。设 $\Phi_0 \in \mathrm{C}(\mathcal{X}_0, \mathcal{Y}_0)$ 且 $\Phi_1 \in \mathrm{C}(\mathcal{X}_1, \mathcal{Y}_1)$ 为通道，对于 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0$ 和 $\mathcal{Y}_1$ 为复欧几里得空间，并且设 $\sigma \in \mathrm{D}(\mathcal{X}_0 \oplus \mathcal{X}_1)$ 为任意密度算子，写作

$$\sigma = \begin{pmatrix} \lambda\sigma_0 & X \\ X^* & (1 - \lambda)\sigma_1 \end{pmatrix} \quad (8.527)$$

对于 $\lambda \in [0, 1], \sigma_0 \in \mathrm{D}(\mathcal{X}_0), \sigma_1 \in \mathrm{D}(\mathcal{X}_1)$, 以及 $X \in \mathrm{L}(\mathcal{X}_1, \mathcal{X}_0)$ 成立。则有

$$\mathrm{I}_c(\sigma; \Phi_0 \oplus \Phi_1) = \lambda \mathrm{I}_c(\sigma_0; \Phi_0) + (1 - \lambda) \mathrm{I}_c(\sigma_1; \Phi_1). \quad (8.528)$$

**证明**。首先观察到

$$\begin{aligned} \mathrm{H}((\Phi_0 \oplus \Phi_1)(\sigma)) &= \mathrm{H} \begin{pmatrix} \lambda\Phi_0(\sigma_0) & 0 \\ 0 & (1-\lambda)\Phi_1(\sigma_1) \end{pmatrix} \\ &= \lambda \mathrm{H}(\Phi_0(\sigma_0)) + (1 - \lambda) \mathrm{H}(\Phi_1(\sigma_1)) + \mathrm{H}(\lambda, 1 - \lambda). \quad (8.529) \end{aligned}$$

假设 $\mathcal{Z}_0$ 和 $\mathcal{Z}_1$ 是复欧几里得空间，$\Psi_0 \in \mathrm{C}(\mathcal{X}_0, \mathcal{Z}_0)$ 和 $\Psi_1 \in \mathrm{C}(\mathcal{X}_1, \mathcal{Z}_1)$ 是与 $\Phi_0$ 和 $\Phi_1$ 互补的信道，那么有

$$\begin{aligned} \mathrm{H}((\Psi_0 \oplus \Psi_1)(\sigma)) &= \lambda \mathrm{H}(\Psi_0(\sigma_0)) + (1 - \lambda) \mathrm{H}(\Psi_1(\sigma_1)) + \mathrm{H}(\lambda, 1 - \lambda) \quad (8.530) \end{aligned}$$

通过类似于 (8.529) 的计算，由于 $\Psi_0 \oplus \Psi_1$ 与 $\Phi_0 \oplus \Phi_1$ 是互补的，正如命题 8.69 所证明的，因此有

$$\begin{aligned} \mathrm{I}_c(\sigma; \Phi_0 \oplus \Phi_1) &= \mathrm{H}((\Phi_0 \oplus \Phi_1)(\sigma)) - \mathrm{H}((\Psi_0 \oplus \Psi_1)(\sigma)) \\ &= \lambda (\mathrm{H}(\Phi_0(\sigma_0)) - \mathrm{H}(\Psi_0(\sigma_0))) + (1 - \lambda) (\mathrm{H}(\Phi_1(\sigma_1)) - \mathrm{H}(\Psi_1(\sigma_1))) \quad (8.531) \\ &= \lambda \mathrm{I}_c(\sigma_0; \Phi_0) + (1 - \lambda) \mathrm{I}_c(\sigma_1; \Phi_1) \end{aligned}$$

如所需。 $\square$

**命题 8.71**。设 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0$ 和 $\mathcal{Y}_1$ 是复欧几里得空间, 且 $\Phi_0 \in \mathrm{C}(\mathcal{X}_0, \mathcal{Y}_0)$ 和 $\Phi_1 \in \mathrm{C}(\mathcal{X}_1, \mathcal{Y}_1)$ 是信道。则有

$$\mathrm{I}_{\mathrm{c}}((\Phi_0 \oplus \Phi_1) \otimes (\Phi_0 \oplus \Phi_1)) \geq \mathrm{I}_{\mathrm{c}}(\Phi_0 \otimes \Phi_1). \quad (8.532)$$

**证明**。定义一个等距变换 $W \in \mathrm{U}\left(\mathcal{X}_0 \otimes \mathcal{X}_1, (\mathcal{X}_0 \oplus \mathcal{X}_1) \otimes (\mathcal{X}_0 \oplus \mathcal{X}_1)\right)$ 通过方程

$$W(x_0 \otimes x_1) = (x_0 \oplus 0) \otimes (0 \oplus x_1) \quad (8.533)$$

对于所有的 $x_0 \in \mathcal{X}_0$ 和 $x_1 \in \mathcal{X}_1$ 成立, 并且类似地, 定义一个等距变换 $V \in \mathrm{U}\left(\mathcal{Y}_0 \otimes \mathcal{Y}_1, (\mathcal{Y}_0 \oplus \mathcal{Y}_1) \otimes (\mathcal{Y}_0 \oplus \mathcal{Y}_1)\right)$ 通过方程

$$V(y_0 \otimes y_1) = (y_0 \oplus 0) \otimes (0 \oplus y_1) \quad (8.534)$$

对于所有 $y_0 \in \mathcal{Y}_0$ 和 $y_1 \in \mathcal{Y}_1$。有

$$\begin{aligned} & ((\Phi_0 \oplus \Phi_1) \otimes (\Phi_0 \oplus \Phi_1))(W(\mathcal{X}_0 \otimes \mathcal{X}_1)W^*) \\ & \qquad = \left( \begin{pmatrix} \Phi_0(\mathcal{X}_0) & 0 \\ 0 & 0 \end{pmatrix} \otimes \begin{pmatrix} 0 & 0 \\ 0 & \Phi_1(\mathcal{X}_1) \end{pmatrix} \right) \quad (8.535) \\ & \qquad = V(\Phi_0(\mathcal{X}_0) \otimes \Phi_1(\mathcal{X}_1))V^* \end{aligned}$$

对于每个密度算符的选择 $\sigma \in \mathrm{D}(\mathcal{X}_0 \otimes \mathcal{X}_1)$, 得出

$$\mathrm{I}_{\mathrm{c}}(W\sigma W^*; (\Phi_0 \oplus \Phi_1) \otimes (\Phi_0 \oplus \Phi_1)) = \mathrm{I}_{\mathrm{c}}(\sigma; \Phi_0 \otimes \Phi_1), \quad (8.536)$$

这意味着命题成立。 $\square$

最后，考虑通道 $\Psi = \Phi \oplus \Xi$，其中 $\Phi$ 和 $\Xi$ 如上述超激活示例中所描述。根据命题 8.70，可以得出结论 $\mathrm{I}_{\mathrm{c}}(\Phi \oplus \Xi) = 0$，而命题 8.71 暗示

$$\mathrm{I}_{\mathrm{c}}((\Phi \oplus \Xi) \otimes (\Phi \oplus \Xi)) \geq \mathrm{I}_{\mathrm{c}}(\Phi \otimes \Xi) > 0. \quad (8.537)$$

因此，通道 $\Psi = \Phi \oplus \Xi$ 满足严格不等式 (8.523) 对于 $n = 2$。

由于这个事实，某些通道的量子容量和最大相干信息不同。从这个意义上讲，量子容量定理 (定理 8.59) 中的正则化与 Holevo-Schumacher-Westmoreland 定理 (定理 8.30) 中的正则化类似，一般情况下不能去除。

## 8.4 练习

8.1. 设 $\Phi_0 \in \mathrm{C}(\mathcal{X}_0, \mathcal{Y}_0)$ 和 $\Phi_1 \in \mathrm{C}(\mathcal{X}_1, \mathcal{Y}_1)$ 为通道，对于任意的复欧几里得空间 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0$ 和 $\mathcal{Y}_1$。

(a) 证明
$$\mathrm{I}_c(\Phi_0 \oplus \Phi_1) = \max \{ \mathrm{I}_c(\Phi_0), \mathrm{I}_c(\Phi_1) \}. \tag{8.538}$$

(b) 证明
$$\chi(\Phi_0 \oplus \Phi_1) = \max_{\lambda \in [0,1]} \left( \lambda \chi(\Phi_0) + (1-\lambda)\chi(\Phi_1) + \mathrm{H}(\lambda, 1-\lambda) \right). \tag{8.539}$$

8.2. 让 $\mathcal{X}, \mathcal{Y}, \mathcal{Z}$ 和 $\mathcal{W}$ 为复欧几里得空间，让 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 并且 $\Psi \in \mathrm{C}(\mathcal{Z}, \mathcal{W})$ 为通道，并假设 $\Phi$ 是一个纠缠破坏通道（参见练习6.1）。证明以下恒等式成立：

- (a) $\mathrm{H}_{\min}(\Phi \otimes \Psi) = \mathrm{H}_{\min}(\Phi) + \mathrm{H}_{\min}(\Psi).$
- (b) $\chi(\Phi \otimes \Psi) = \chi(\Phi) + \chi(\Psi).$
- (c) $\mathrm{I}_c(\Phi \otimes \Psi) = \mathrm{I}_c(\Psi).$

通过正确回答练习5.6得到的不等式对解决这个练习很有用。

8.3. 让 $\mathcal{X}$ 和 $\mathcal{Y}$ 为复欧几里得空间，让 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$ 为一个通道。如果且仅如果存在一个复欧几里得空间 $\mathcal{Z}$ 和一个通道 $\Psi \in \mathrm{C}(\mathcal{Y}, \mathcal{Z})$，使得 $\Psi\Phi$ 是 $\Phi$ 的互补通道，则称 $\Phi$ 是可退化的。

(a) 证明对于任意选择的可退化信道 $\Phi \in \mathrm{C}(\mathcal{X}, \mathcal{Y})$，状态 $\sigma_0, \sigma_1 \in \mathrm{D}(\mathcal{X})$，和实数 $\lambda \in [0,1]$，以下不等式成立：
$$\mathrm{I}_c(\lambda\sigma_0 + (1-\lambda)\sigma_1; \Phi) \ge \lambda \mathrm{I}_c(\sigma_0; \Phi) + (1-\lambda) \mathrm{I}_c(\sigma_1; \Phi). \tag{8.540}$$
(等价地，函数 $\sigma \to \mathrm{I}_c(\sigma; \Phi)$ 在 $\mathrm{D}(\mathcal{X})$ 上是凹的。)

(b) 让 $\mathcal{X}_0, \mathcal{X}_1, \mathcal{Y}_0$ 和 $\mathcal{Y}_1$ 是寄存器，让 $\sigma \in \mathrm{D}(\mathcal{X}_0 \otimes \mathcal{X}_1)$ 是一对的任意状态 ($\mathcal{X}_0, \mathcal{X}_1$)，让 $\Phi_0 \in \mathrm{C}(\mathcal{X}_0, \mathcal{Y}_0)$ 和 $\Phi_1 \in \mathrm{C}(\mathcal{X}_1, \mathcal{Y}_1)$ 是可退化信道。证明
$$\mathrm{I}_c(\sigma; \Phi_0 \otimes \Phi_1) = \mathrm{I}_c(\sigma[\mathcal{X}_0]; \Phi_0) + \mathrm{I}_c(\sigma[\mathcal{X}_1]; \Phi_1). \tag{8.541}$$

8.4. 设 $\mathfrak{X}$ 为复欧几里得空间，设 $\lambda \in [0, 1]$，并定义一个信道 $\Xi \in \mathrm{C}(\mathfrak{X}, \mathfrak{X} \oplus \mathfrak{X})$ 为
$$\Xi(X) = \begin{pmatrix} \lambda \mathrm{Tr}(X) & 0 \\ 0 & (1 - \lambda)X \end{pmatrix} \quad (8.542)$$
对于所有 $X \in \mathrm{L}(\mathfrak{X})$。

(a) 给出相干信息 $\mathrm{I}_c$ 的闭式表达式 $\mathrm{I}_c(\sigma; \Xi)$，通过 $\Xi$ 对于任意状态 $\sigma \in \mathrm{D}(\mathfrak{X})$ 的闭式表达式。
(b) 给出经纠缠辅助的经典容量 $\mathrm{C}_E$ 的闭式表达式 $\mathrm{C}_E(\Xi)$。
(c) 给出量子容量 $\mathrm{Q}(\Xi)$ 的闭式表达式。

练习8.3的结果在解决这个问题时可能会有帮助。闭式表达式应该只是 $\lambda$ 和 $n = \dim(\mathfrak{X})$ 的函数。

8.5. 设 $n$ 为正整数，令 $\mathfrak{X} = \mathbb{C}^{\mathbb{Z}_n}$，并且令 $\{W_{a,b} : a,b \in \mathbb{Z}_n\}$ 表示作用于 $\mathfrak{X}$ 的离散Weyl算子集合（参见第4.1.2节）。同时，令 $p \in \mathcal{P}(\mathbb{Z}_n)$ 为概率向量，并定义一个信道 $\Phi \in \mathrm{C}(\mathfrak{X})$ 为
$$\Phi(X) = \sum_{a \in \mathbb{Z}_n} p(a) W_{0,a} X W_{0,a}^* \quad (8.543)$$
对于所有 $X \in \mathrm{L}(\mathfrak{X})$。证明
$$\mathrm{I}_c(\Phi) = \log(n) - \mathrm{H}(p). \quad (8.544)$$

像前面的问题一样，练习8.3的结果在解决这个练习时可能会有帮助。

8.6. 对于每个正整数 $n$ 和每个实数 $\varepsilon \in [0, 1]$，定义一个通道 $\Phi_{n,\varepsilon} \in \mathrm{C}(\mathbb{C}^n)$ 为
$$\Phi_{n,\varepsilon} = \varepsilon \mathbb{1}_n + (1 - \varepsilon)\Omega_n, \quad (8.545)$$
其中 $\mathbb{1}_n \in \mathrm{C}(\mathbb{C}^n)$ 和 $\Omega_n \in \mathrm{C}(\mathbb{C}^n)$ 分别表示与空间 $\mathbb{C}^n$ 相关的恒等和完全去极化通道。证明，对于每个正实数 $K$ 的选择，存在 $n$ 和 $\varepsilon$ 的选择，使得
$$\mathrm{C}_E(\Phi_{n,\varepsilon}) \ge K \mathrm{C}(\Phi_{n,\varepsilon}) > 0. \quad (8.546)$$

## 8.5 参考文献备注

量子通道容量的研究在很大程度上受到了香农的信道编码定理 [191] 的启发，目标是获得类似的量子通道的陈述。然而，很快就意识到量子通道不会有一个单一的容量，而是有几个不等价但基本上有趣的容量。Bennett 和 Shor 在 1998 年的调查 [38] 总结了他们研究的一个相对早期阶段关于信道容量的已知情况。

Holevo [111] 和 Schumacher 和 Westmoreland [188] 分别证明了 Holevo-Schumacher-Westmoreland 定理 (定理 8.30)，在这两种情况下都基于 Hausladen、Jozsa、Schumacher、Westmoreland 和 Wootters [92] 的工作。现在称为 Holevo 容量 (或信道的 Holevo 信息) 的定义起源于 Holevo、Schumacher 和 Westmoreland 的工作。引理 8.28 是由 Hayashi 和 Nagaoka [94] 证明的，他们在 Holevo-Schumacher-Westmoreland 定理的推广分析中使用了它。

辅助纠缠经典容量定理 (定理 8.44) 是由 Bennett、Shor、Smolin 和 Thapliyal [39] 证明的。本章中呈现的这个定理的证明归功于 Holevo [112]。引理 8.41 归功于 Adami 和 Cerf [2]。

通过量子通道传输量子信息的任务，以及与此类任务相关的基本定义，在几篇论文中进行了研究，包括 Schumacher [186]、Schumacher 和 Nielsen [187]、Adami 和 Cerf [2] 以及 Barnum、Nielsen 和 Schumacher [22] 的论文。通道的纠缠生成能力由 Devetak [58] 明确定义，定理 8.49 和 8.50 是由 Barnum、Knill 和 Nielsen [21] 证明的结果。

通过通道的状态的相干信息由 Schumacher 和 Nielsen [187] 定义。Lloyd [150] 认识到通道的最大相干信息与其量子容量之间的基本联系，并提供了支持量子容量定理（定理 8.59）的启发式论证。第一个发表的量子容量定理的严格证明是由 Devetak [58] 完成的。Shor 在 Devetak 之前提出了一个不同的证明，尽管没有发表。在 Hayden 的后续论文中出现了一个证明。据报道，Shor 和 Winter [98] 的证明与 Shor 的原始证明相似。

本章介绍的量子容量定理的证明归功于 Hayden，M. Horodecki，Winter 和 Yard [95]，其中融入了 Klesse [132] 的一些简化思想，后者基于类似的技术独立证明了相同的定理。解耦现象（如引理 8.53 所示）在这个证明中起到了关键作用；这个基本技术由 Devetak [58] 使用，并由 M. Horodecki，Oppenheim 和 Winter [118] 以及 Abeyesinghe，Devetak，Hayden 和 Winter [1] 更明确地确定。有关这种技术的更多信息可以参考 Dupuis [62] 的博士论文。

Shor [192] 证明了 Holevo 容量的非可加性是由于最小输出熵的非可加性。在同一篇论文中，Shor 还证明了反向蕴含关系，在 Hastings 证明最小输出熵是非可加性以及这两个非可加性陈述与形成的纠缠有关之前，这自然具有更大的相关性。Fukuda 和 Wolf [76] 研究了直和构造通道及其对通道容量可加性的影响。

DiVincenzo、Shor 和 Smolin [61] 在 1998 年证明了相干信息是非可加的。Bennett、DiVincenzo 和 Smolin [35] 建立了量子抹除通道的各种性质。定理 8.68，以及它展示的超激活现象的例子，归功于 Smith 和 Yard [194]。在本章中描述的通道 $\Phi$ 产生了超激活的例子，这也出现在 Smith 和 Yard 的论文中，由 K. Horodecki、Pankowski、M. Horodecki 和 P. Horodecki [115] 确定，因为它涉及到一个不同的容量即私密容量。

# 索引

- 可访问信息, 321–323
- Adami–Cerf引理, 553–555
- 伴随, 10–11
- 仿射子空间, 48
- Alberti定理, 160–163
- 代数, 14, 17
- 反可退化通道, 599
- 反对称子空间, 348, 435–438
- 袋子, 430–431
- 贝尔不等式, 409–411
- 巴塔查里亚系数, 165
- 波雷尔函数, 41–42
- 波雷尔测度, 42–43
- 波雷尔集合, 41
- 卡拉西奥多里定理, 48
- 柯西-施瓦茨不等式, 4
- 链式法则, 40
- 信道, 79–108
    - 经典的, 103
    - 完全退相干, 103–104, 237–239
    - 完全去极化, 101, 237–238, 467–469
    - 纠缠破坏, 419
    - 擦除, 599–600
    - 极值, 105–108
    - 等距, 100
    - LOCC, 355, 361–363
    - 混合酉, 220–230, 467–469
    - 收缩, 221–223
    - 乘积, 80
    - 量子到经典, 111–113
    - 替换, 80, 101
    - 表示, 84–89
    - 舒尔, 239–242
    - 自补, 598–599
    - 可分离, 355–360
    - 单元, 219–253, 467–469
    - 幺正, 80, 100
    - Werner–Holevo, 179–181
    - Weyl协变, 231–239
- 信道区分, 178–181, 190–197
    - 等距信道, 194–197
    - 幺正信道, 194–197
- 信道保真度, 见 映射保真度
- $\chi$分布, 61
- Choi秩, 86
- Choi表示, 85–86
- 经典容量, 510–513
- 经典到量子信道编码, 523–525, 531–537
- 纯态克隆, 464–466
- 闭集, 37
- 集合闭包, 37
- 相干信息, 520–522
- 对易子, 17
- 紧致集, 38–39
- 互补信道, 522
- 完全有界迹范数, 181–213
    - 基本性质, 186–189
    - 保持厄米性的映射, 190–191
    - 张量积映射, 189
    - 半定规划, 203–207
    - 谱范数特征, 207–209
- 复欧几里得空间, 1-7, 67
- 凹函数, 47
- 条件香农熵, 276
- 条件冯·诺依曼熵, 291
- 锥体, 46
- 共轭, 10-11
- 连续函数, 38
- 凸组合, 47
- 凸函数, 47
- 凸包, 47-48
- 凸集, 46
- 相关算子, 406-409
- 解码信道, 511
- 解耦, 570-573
- 密集编码, 392-393, 401-405
- 密集集合, 38
- 行列式, 16, 17
- 可微函数, 39
- 直和, 5-6
    - 通道的直和, 590-593
- 离散傅里叶变换, 233
- 离散韦伊尔算子, 231-233
- 双共轭定理, 443-445
- 德沃雷茨基定理, 482-489
- 特征值, 16-17
- 特征向量, 16-17
- 仿真（通道）, 510
- 编码通道, 511
- 状态集合, 69
- 纠缠, 72, 339, 371-406
    - 成本, 378-385
    - 可提取, 378-392
    - 熵, 385
    - 秩, 352-354, 360
    - 转换, 371-377
- 纠缠熵, 492-493
- 纠缠保真度, 见 映射保真度
- 纠缠生成能力, 562-568
- 纠缠辅助经典容量, 513-515
- 纠缠辅助经典容量定理, 541-560
- 纠缠辅助Holevo容量, 518-520, 557-559
- 纠缠辅助量子容量, 568-570
- 环境辅助通道校正, 223-227
- ε-网, 40
- 期望值, 55
- 极值点, 48-49
- Fannes–Audenaert不等式, 296–298
- 保真度, 151–178
    - 扩展之间, 170–171
    - Bhattacharyya系数特征化, 165–168
    - 块算子特征化, 156–160
    - 特征化, 156–168
    - 联合凸性, 168–170
    - 单调性, 170
    - 半定规划, 159–160
    - 平方和, 171–173
- Fubini定理, 46
- Fuchs–van de Graaf不等式, 175–178
- 梯度向量, 39
- Haar测度, 450–455
- Hayashi–Nagaoka算子不等式, 530–531
- Hoeffding不等式, 58
- Holevo容量, 515–518
- Holevo信息, 323–324, 404
- Holevo定理, 326–327
- Holevo–Helstrom定理, 139–141
- Holevo–Schumacher–Westmoreland定理, 523–540
    - 纠缠辅助形式, 541–545
- Horodecki准则, 345–349
- 超平面分离定理, 49
- 独立同分布的随机变量, 57
- 图像, 12
- 独立随机变量, 57
- 诱导迹范数, 181–185
- 内积
    - 算子, 15–16
    - 向量, 3–4
- 仪器, 121
- 积分, 43–46
- 各向同性态, 347–349, 457–460
- 各向同性扭曲通道, 459
- Jensen不等式, 58
- Jordan–Hahn分解, 28
- 核, 12
- Klein不等式, 293
- Kraus表示, 86
    - 等价的酉, 92
- Kullback–Leibler散度, 参见相对熵
- Lévy引理, 476–482
- 李括号, 17
- Lieb凹性定理, 301
- Lipschitz函数, 38
- 主导关系, 254–268
- 映射
    - 完全正定, 24, 90
    - 保厄米性, 24, 93
    - 非方阵算子, 22–24
    - 正定, 24
    - 可分离, 355–360, 363
    - 保迹, 24, 95–97
    - 幺正, 24, 95
    - Weyl协变, 231–239
- 映射保真度, 173–175
- Markov不等式, 58
- 最大输出保真度, 200–207
    - 半定规划, 203–207
- 均值, 55
- 测量, 109–127
    - 极值, 122–127
    - 信息完备, 119–120
    - LOCC, 363–370
    - 非破坏性, 110, 120–122
    - 单向LOCC, 366
    - 部分, 114–116
    - 相当不错, 148–151
- 投影, 116–118
    - 可分离, 363–368
    - 相对于基, 117
- 测量算子, 109
- 中点凹函数, 47
- 中点凸函数, 47
- 最小输出熵, 494–503
- 混合态, 68
- Moore–Penrose伪逆, 32–33
- 互信息, 276
- Naimark定理, 118
- 自然表示, 84–85
- Nayak定理, 330–333
- 信道网络, 193–194
- Nielsen定理, 371–377
- Holevo容量的非可加性, 590–596
- 非经典相关性, 406–419
- 范数
    - 欧几里得, 4
    - Frobenius, 35–36
    - $p$-范数, 4
    - Schatten, 33–36
    - 谱, 35
    - 迹, 36
- 数值范围, 195
- 开集, 37
- 算子, 8–36
    - 密度, 18
    - 对角线, 19
    - 厄米, 18, 20–21
    - 单位元, 15
    - 可逆, 15
    - 等距, 19
    - 矩阵表示, 9–10
    - 正规, 18
    - 置换不变, 438–443, 446
    - 正定, 18
    - 正半定, 18, 21–22
- PPT, 386–392

投影，19
可分离，340-351
平方，14
交换，102，347
酉，19
算子平方根，29
算子-向量对应，25
最优测量，141，144-148
- 准则，147-148
- 半定规划，145-147

正交，5
正交集，5
标准正交基，5
标准正交集，5

偏迹，23-24，74
Pauli算符，232，413
Pinsker不等式，287-289
极化分解，31
PPT算符，见算符，PPT
概率测度，42
概率向量，47
乘积测度，42
纯化，75-78
- 酉等价性，78

量子容量，561-568
量子容量定理，570-589
量子信道，见信道
量子 de Finetti 定理，460-464
量子互信息，291
量子 Pinsker 不等式，308
量子随机访问码，327-333
量子相对熵，290-293，299-306，308
- 联合凸性，300-308
- 单调性，305-306
量子比特，71

随机变量，54-61
秩，12
实欧几里得空间，7-8
寄存器，63-68
- 经典的，71，104
- 平凡，66，81-83
相对熵，275-289
- 联合凸性，284

Schumacher的量子源编码定理，316-320
Schmidt分解，32
Schur映射，239-242
Schwartz-Zippel引理，433
半定规划，50-54
Shannon熵，273-289
- 凹性，279
- 次可加性，282
Shannon的源编码定理，311-314

奇异值分解，29-31
奇异值定理，29-31
Sion的最小最大定理，50
源编码，309-333
- 经典的，309-314
- 经典到量子的，320-333
- 量子的，315-320
源编码方案
- 经典的，310
- 量子的，315
谱半径，17
谱定理，26-28

标准基
- 算子，10
- 向量，5

标准波雷尔测度，42
标准高斯测度，59-61
标准正态随机变量，59

状态
- 经典的，65
- 经典-量子的，104
- 完全混合的，70
- 可交换的，438，441-443
- 平坦的，70
- 各向同性，347-349，457-460
- 最大纠缠，75
- 置换不变，427-435，441-443
- PPT，386-392
- 概率性，67
- 乘积，71
- 纯态，69
- 量子，66-78
- 降维，73-78
- 可分离，340-344
- Werner，347-349，457-460

态区分，135-151
- 通过LOCC测量，368-370
- 通过可分离测量，367-368
凸集的态，142-143
态集合，144-151
态对，138-141
概率态，136-138

Stinespring表示，87
- 幺正等价，93
强典型字符串，545-549
超激活，589-590，597-608
交换算符，102，347
对称子空间，348，428-435
传送，392-401

张量积
- 映射，23
- 算子，13-14
- 向量，6-7
Toeplitz-Hausdorff 定理，195-196
迹，15-17
转置，10-11，102，184
Tsirelson 不等式，418
Tsirelson 定理，412-419
典型字符串，312
联合分布，525-527
Uhlmann 定理，164-165
不可扩展的乘积集合，387-389
均匀球面测度，447-449，454-455
单位球，4
vec 映射，参见 算子-向量 对应

冯·诺伊曼熵，289-298，306-307
- 凹性，294
- 连续性，292
- 纯化技术，295
- 强次可加性，306-307
- 次可加性，294-295

大数定律，58
Werner态，347-349，457-460
Werner旋转通道，458
Weyl-Brauer算子，413
Winter温和测量引理，154-156

# 参考文献

- [1] A. Abeyesinghe, I. Devetak, P. Hayden, and A. Winter. 所有协议的母亲：重构量子信息的家族树。《皇家学会A刊》, 465(2108): 2537–2563, 2009.
- [2] C. Adami and N. Cerf. 有噪声量子通道的冯·诺伊曼容量。《物理评论A》, 56(5): 3470–3483, 1997.
- [3] D. Aharonov, A. Kitaev, and N. Nisan. 混合态量子电路。在《第30届ACM计算理论研讨会论文集》中, 页码 20–30, 1998.
- [4] G. Alber, T. Beth, C. Charnes, A. Delgado, M. Grassl, and M. Mussinger. 通过检测跳跃纠正量子码，稳定不可区分的量子比特免受自发衰变的影响。《物理评论快报》, 86(19): 4402–4405, 2001年。
- [5] P. Alberti. 关于C*-代数上的转移概率的注记。《数学物理学快报》, 7(1): 25–32, 1983年。
- [6] P. Alberti and A. Uhlmann. 随机性和偏序, 数学及其应用第9卷。D. Reidel Publishing Company, 1982年。
- [7] P. Alberti and A. Uhlmann. 随机线性映射和转移概率。《数学物理学快报》, 7(2): 107–112, 1983年。
- [8] A. Ambainis, A. Nayak, A. Ta-Shma, and U. Vazirani. 密集量子编码和一向量自动机的下界。在《第三十一届ACM计算理论研讨会论文集》, 第376-383页, 1999年。
- [9] A. Ambainis, A. Nayak, A. Ta-Shma, and U. Vazirani. 密集量子编码和量子有限自动机。《ACM期刊》, 49(4): 496-511, 2002年。
- [10] T. Ando. 正定矩阵上某些映射的凹性及其在Hadamard乘积中的应用。《线性代数及其应用》, 26: 203-241, 1979年。
- [11] T. Apostol. 《数学分析》. Addison-Wesley, 第二版, 1974年。
- [12] H. Araki 和 E. Lieb. 熵不等式。《数学物理通讯》, 18(2): 160–170, 1970.
- [13] A. Arias, A. Gheondea, 和 S. Gudder. 量子操作的不动点。《数学物理杂志》, 43(12): 5872–5881, 2002.
- [14] W. Arveson. C*-代数的子代数。*Acta Mathematica*, 123(1): 141–224, 1969.
- [15] R. Ash. 《信息理论》. *Dover*, 1990. 最初由 *Interscience Publishers* 于 1965 年出版。
- [16] G. Aubrun, S. Szarek, 和 E. Werner. 通过 Dvoretzky 定理的 Hastings 可加性反例。《数学物理通讯》, 305(1): 85–97, 2011.
- [17] K. Audenaert. 一个关于冯·诺依曼熵的尖锐的 Fannes 不等式。*Journal of Physics A: Mathematical and Theoretical*, 40(28): 8127–8136, 2007.
- [18] K. Audenaert and S. Scheel. 关于随机酉通道。*New Journal of Physics*, 10: 023011, 2008.
- [19] S. Axler. 《线性代数应该这样学》. *Springer*, 第二版, 1997.
- [20] H. Barnum and E. Knill. 用近乎最优的量子和经典保真度来逆转量子动力学。*Journal of Mathematical Physics*, 43(5): 2097–2106, 2002.
- [21] H. Barnum, E. Knill, and M. Nielsen. 关于量子保真度和通道容量。*IEEE Transactions on Information Theory*, 46(4): 1317–1329, 2000.
- [22] H. Barnum, M. Nielsen, and B. Schumacher. 通过一个嘈杂的量子信道传输信息。《物理评论 A》, 57(6): 4153–4175, 1998年。
- [23] J. Barrett. 对纠缠混合态的非顺序正算子值测量并不总是违反贝尔不等式。《物理评论 A》, 65(4): 042302, 2002年。
- [24] R. Bartle. 《积分的要素》. John Wiley & Sons, Inc., 1966年。
- [25] D. Beckman, D. Gottesman, M. Nielsen, and J. Preskill. 因果和可定位的量子操作。《物理评论 A》, 64(5): 052309, 2001年。
- [26] V. Belavkin. 最优的多重量子统计假设检验。《随机过程》, 1: 315–345, 1975年。
- [27] J. Bell. 关于爱因斯坦-波多尔斯基-罗森悖论。《物理学》, 1(3): 195-200, 1964年。
- [28] A. Ben-Aroya 和 A. Ta-Shma. 关于近似钻石范数的复杂性。《量子信息与计算》, 10(1): 77-86, 2010年。
- [29] I. Bengtsson 和 K. Życzkowski. 《量子态的几何》. 剑桥大学出版社, 2006年。
- [30] C. Bennett, H. Bernstein, S. Popescu 和 B. Schumacher. 通过局部操作集中部分纠缠。《物理评论 A》, 53(4): 2046-2052, 1996年。
- [31] C. Bennett, G. Brassard, C. Crépeau, R. Jozsa, A. Peres 和 W. Wootters. 通过双重经典和EPR通道传送未知量子态。《物理评论快报》, 70(12): 1895-1899, 1993年。
- [32] C. Bennett, G. Brassard, S. Popescu, B. Schumacher, J. Smolin, and W. Wootters. 通过噪声信道的纯化噪声纠缠和忠实的量子隐形传态。《物理评论快报》, 76(5): 722-725, 1996.
- [33] C. Bennett, D. DiVincenzo, C. Fuchs, T. Mor, E. Rains, P. Shor, J. Smolin, and W. Wootters. 量子非局域性而无需纠缠。《物理评论 A》, 59: 1070-1091, 1999.
- [34] C. Bennett, D. DiVincenzo, T. Mor, P. Shor, J. Smolin, and B. Terhal. 不可扩展的乘积基和有界纠缠。《物理评论快报》, 82(26): 5385-5388, 1999.
- [35] C. Bennett, D. DiVincenzo, 和 J. Smolin. 量子抹去通道的容量。《物理评论快报》, 78(16): 3217-3220, 1997.
- [36] C. Bennett, D. DiVincenzo, J. Smolin, 和 W. Wootters. 混合态纠缠和量子纠错。《物理评论 A》, 54(5): 3824-3851, 1996.
- [37] C. Bennett, P. Hayden, D. Leung, P. Shor, 和 A. Winter. 远程制备量子态。《IEEE信息理论交易》, 51(1): 56-74, 2005.
- [38] C. Bennett 和 P. Shor. 量子信息理论。《IEEE信息理论交易》, 44(6): 2724-2742, 1998.
- [39] C. Bennett, P. Shor, J. Smolin, and A. Thapliyal. 噪声量子通道的纠缠辅助经典容量。《物理评论快报》, 83(15): 3081-3084, 1999.
- [40] C. Bennett and S. Wiesner. 通过爱因斯坦-波多尔斯基-罗森态的一粒子和两粒子算子进行通信。《物理评论快报》, 69(20): 2881-2884, 1992.
- [41] R. Bhatia. 《矩阵分析》. Springer, 1997.
- [42] O. Bratteli, P. Jorgensen, A. Kishimoto, and R. Werner. 关于 $\mathcal{O}_d$ 上的纯态。《算子理论杂志》, 43(1): 97-143, 2000.
- [43] F. Buscemi. 描述随机单量子通道所需的最小幺正数。《物理学快报》, 360(2): 256-258, 2006.
- [44] C. Caves, C. Fuchs, and R. Schack. 未知的量子态：量子 de Finetti 表示。《数学物理学杂志》, 43(9): 4537-4559, 2002年。
- [45] A. Childs, D. Leung, L. Mančinska, and M. Ozols. 限制状态区分的非局域性框架。《数学物理学通讯》, 323(3): 1121–1153, 2013年。
- [46] A. Childs, J. Preskill, and J. Renes. 量子信息与精密测量。《现代光学杂志》, 47(2–3): 155–176, 2000年。
- [47] G. Chiribella, G. D’Ariano, and P. Perinotti. 转换量子操作：量子超映射。《欧洲物理学报》, 83(3): 30004, 2008年。
- [48] G. Chiribella, G. D’Ariano, and P. Perinotti. 量子网络的理论框架。《物理评论 A》, 80(2): 022339, 2009.
- [49] E. Chitambar, D. Leung, L. Mančinska, M. Ozols, and A. Winter. 关于 LOCC 的一切你想知道的事情 (但是害怕问)。《数学物理通讯》, 328(1): 303–326, 2014.
- [50] M.-D. Choi. 复矩阵上的完全正线性映射。《线性代数及其应用》, 10(3): 285–290, 1975.
- [51] M. Christandl, R. König, G. Mitchison, and R. Renner. 一个半量子 de Finetti 定理。《数学物理通讯》, 273(2): 473–498, 2007.
- [52] J. Clauser, M. Horne, A. Shimony, and R. Holt. 提出了一个测试局部隐藏变量理论的实验。《物理评论快报》, 23(15): 880–884, 1969.
- [53] T. Cover and J. Thomas. 《信息论要素》. Wiley Interscience, 第二版, 2006.
- [54] E. Davies. 关于在量子力学中重复测量连续可观测量的问题。《函数分析杂志》, 6(2): 318–346, 1970.
- [55] E. Davies and J. Lewis. 一种操作性的量子概率方法。《数学物理通讯》, 17: 239–260, 1970.
- [56] B. de Finetti. 预测：其逻辑规律，主观来源。《Annales de l'Institut Henri Poincaré》, 7(1): 1–68, 1937.
- [57] J. de Pillis. 保持厄米和正半定算子的线性变换。《太平洋数学杂志》, 23(1): 129–137, 1967年。
- [58] I. Devetak. 量子信道的私有经典容量和量子容量。《IEEE信息论杂志》, 51(1): 44–55, 2005年。
- [59] P. Diaconis and D. Freedman. 有限可交换序列。《概率学年鉴》, 8(4): 745–764, 1980年。
- [60] P. Diaconis and M. Shahshahani. 生成均匀随机变量的子群算法。《工程与信息科学中的概率》，1(1): 15–32, 1987年。
- [61] D. DiVincenzo, P. Shor, and J. Smolin. 非常嘈杂信道的量子信道容量。《物理评论 A》，57(2): 830–839, 1998年。
- [62] F. Dupuis. 量子信息理论的解耦方法. 博士论文, 蒙特利尔大学, 2009年。
- [63] A. Dvoretzky. 凸体和 Banach 空间的一些结果。在《线性空间国际研讨会论文集》（于耶路撒冷希伯来大学举办, 1960年7月）, 页码 123-160, 1961年。
- [64] F. Dyson. 复杂系统能级的统计理论。I. 《数学物理学杂志》, 3(1): 140-156, 1962年。
- [65] F. Dyson. 复杂系统能级的统计理论。II. 《数学物理学杂志》, 3(1): 157-165, 1962年。
- [66] F. Dyson. 复杂系统能级的统计理论。III. 《数学物理学杂志》, 3(1): 166-175, 1962年。
- [67] T. Eggeling, D. Schlingemann, and R. Werner. 半因果操作是半局部化的。《欧洲物理学快报》, 57(6): 782–788, 2002.
- [68] A. Einstein, B. Podolsky, and N. Rosen. 量子力学对物理现实的描述是否完备？《物理评论》, 47(10): 777–780, 1935.
- [69] Y. Eldar and D. Forney. 关于量子检测和平方根测量。*IEEE Transactions on Information Theory*, 47(3): 858–872, 2001.
- [70] Y. Eldar, A. Megretski, and G. Verghese. 通过半定规划设计最优量子检测器。*IEEE Transactions on Information Theory*, 49(4): 1007–1012, 2003.
- [71] M. Fannes. 自旋晶格系统的熵密度的连续性属性。《数学物理通讯》, 31(4): 291–294, 1973.
- [72] W. Feller. 《概率论及其应用导论》, 卷 I. 约翰威利和儿子有限公司, 第三版, 1968.
- [73] W. Feller. 《概率论及其应用导论》, 卷 II. 约翰威利和儿子有限公司, 第二版, 1971.
- [74] C. Fuchs 和 C. Caves. 量子通信数学技术。《开放系统与信息动力学》, 3(3): 345–356, 1995.

- [75] C. Fuchs 和 J. van de Graaf. 量子力学状态的加密可区分度度量. IEEE信息理论汇刊, 45(4):1216–1227, 1999.
- [76] M. Fukuda 和 M. Wolf. 使用直和构造简化可加性问题. 数学物理学杂志, 48(7):072101, 2007.
- [77] V. Gheorghiu 和 R. Griffiths. 纯态的可分离操作. 物理评论 A, 78(2):020304, 2008年。
- [78] A. Gilchrist, N. Langford 和 M. Nielsen. 比较真实和理想量子过程的距离度量. 物理评论A, 71(6):062310, 2005年。
- [79] R. Goodman 和 N. Wallach. 古典群的表示和不变量, 《数学及其应用百科全书》第68卷. 剑桥大学出版社, 1998年。
- [80] M. Gregoratti 和 R. Werner. 量子的丢失与找回. 《现代光学杂志》, 50(6-7):915–933, 2003年。
- [81] W. Greub. 多线性代数. Springer-Verlag, 第二版, 1978年。
- [82] L. Gurvits. Edmonds问题的经典确定性复杂度和量子纠缠. 在《第35届ACM计算理论年会论文集》中, 页码1-19, 2003年。
- [83] L. Gurvits 和 H. Barnum. 最大可分离球围绕最大混合的双分量量子态. 物理评论A, 66(6):062311, 2002年。
- [84] G. Gutoski 和 J. Watrous. 具有竞争证明者的量子交互证明. 在《第22届理论计算机科学研讨会论文集》中, 卷号3404, 页码605-616. Springer, 2005年。
- [85] G. Gutoski 和 J. Watrous. 迈向量子博弈的一般理论. 在《第39届ACM计算理论年会论文集》中, 页码565-574, 2007年。
- [86] R. Haag 和 D. Kastler. 量子场论的代数方法. 《数学物理学杂志》, 5(7):848–861, 1964年。
- [87] A. Haar. 连续群理论中的质量概念. 《数学年刊 (第二系列)》, 34(1):147–169, 1933年。
- [88] P. Halmos. 测度论. Springer-Verlag, 1974年. 最初由Litton Educational Publishing, Inc.于1950年出版。
- [89] P. Halmos. 有限维向量空间. Springer-Verlag, 1978年. 最初由普林斯顿大学出版社于1942年出版。
- [90] A. Harrow, P. Hayden, 和 D. Leung. 量子态的超密编码. 《物理评论快报》, 92(18):187901, 2004年。
- [91] M. Hastings. 使用纠缠输入的通信容量的超加性. 自然物理, 5(4):255-257, 2009年。
- [92] P. Hausladen, R. Jozsa, B. Schumacher, M. Westmoreland 和 W. Wootters. 量子通道的经典信息容量. 物理评论A, 54(3):1869-1876, 1996年。
- [93] P. Hausladen 和 W. Wootters. 用于区分量子态的“相当不错”的测量. 现代光学杂志, 41(12):2385-2390, 1994年。
- [94] M. Hayashi 和 H. Nagaoka. 经典-量子通道容量的一般公式. IEEE信息论汇刊, 49(7):1753-1768, 2003年。
- [95] P. Hayden, M. Horodecki, A. Winter 和 J. Yard. 一种解耦方法用于量子容量. 开放系统与信息动力学, 15(1):7-19, 2008年。
- [96] P. Hayden, D. Leung, P. Shor, and A. Winter. 随机化量子态：构造和应用. 数学物理通讯, 250(2):371–391, 2004.
- [97] P. Hayden, D. Leung, and A. Winter. 通用纠缠的方面. 数学物理通讯, 265(1):95–117, 2006.
- [98] P. Hayden, P. Shor, and A. Winter. 从高斯集合中获得随机量子码和不确定性关系. 开放系统与信息动力学, 15(1):71–89, 2008.
- [99] P. Hayden and A. Winter. 对于所有 $p > 1$, 最大 $p$-范数乘性猜想的反例. 数学物理通讯, 284(1):263–280, 2008.
- [100] C. Helstrom. 检测理论和量子力学. 信息与控制, 1967年, 10:254–291。
- [101] C. Helstrom. 量子检测和估计理论. 学术出版社, 1976年。
- [102] F. Hiai, M. Ohya, and M. Tsukada. 充分性, KMS条件和相对熵在von Neumann代数中. 太平洋数学杂志, 1981年, 96(1):99–109。
- [103] K. Hoffman and R. Kunze. 线性代数. Prentice-Hall, Inc., 第二版, 1971年。
- [104] A. Holevo. 统计决策理论和非交换概率论的类比. 莫斯科数学学会论文, 1972年, 26:133–149。
- [105] A. Holevo. 量子通信渠道传输信息的界限. 信息传输问题, 9(3):3–11, 1973.
- [106] A. Holevo. 量子测量的信息理论方面. 信息传输问题, 9(2):31–42, 1973.
- [107] A. Holevo. 量子系统的统计决策理论. 多元分析杂志, 3:337–394, 1973.
- [108] A. Holevo. 量子物理中的统计问题. 在《第二届日本-苏联概率论研讨会论文集》, 卷330的数学讲义, 页码104–119. Springer, 1973.
- [109] A. Holevo. 关于协变动力学半群的注记. 数学物理报告, 32(2):211–216, 1993.
- [110] A. Holevo. 协变量量子马尔可夫演化. 《数学物理学杂志》, 37(4):1812–1832, 1996年。
- [111] A. Holevo. 具有一般信号态的量子信道容量. 《IEEE信息论汇刊》, 44(1):269–273, 1998年。
- [112] A. Holevo. 关于纠缠辅助的经典容量. 《数学物理学杂志》, 43(9):4326–4333, 2002年。
- [113] A. Horn. 双随机矩阵和旋转矩阵的对角线. 《美国数学杂志》, 76(3):620–630, 1954年。
- [114] R. Horn and C. Johnson. 《矩阵分析》. 剑桥大学出版社, 1985年。
- [115] K. Horodecki, Ł. Pankowski, M. Horodecki, and P. Horodecki. 具有单向可提取加密密钥的低维界限纠缠. 《IEEE信息论汇刊》, 54(6):2621–2625, 2008年。
- [116] M. Horodecki, P. Horodecki, and R. Horodecki. 混合态的可分离性: 必要和充分条件. 物理学快报, 223(1):1–8, 1996.
- [117] M. Horodecki, P. Horodecki, and R. Horodecki. 混合态的纠缠和提纯: 自然界中存在“界限”纠缠吗？物理评论快报, 80(24):5239–5242, 1998.
- [118] M. Horodecki, J. Oppenheim, and A. Winter. 量子态合并和负信息. 数学物理通讯, 269(1):107–136, 2007.
- [119] P. Horodecki. 可分离性准则和具有正偏转的不可分离混合态. 物理学快报, 232(5):333–339, 1997.
- [120] P. Horodecki. 从纠缠证人到正态映射：走向分离性的最优表征. 在A. Gonis和P. Turchi编辑, 《量子计算和信息传输中的退相干及其影响》, 第182卷NATO科学系列III: 计算机和系统科学, 页码299-307. IOS Press, 2001年。
- [121] R. Horodecki, P. Horodecki, M. Horodecki 和 K. Horodecki. 量子纠缠. 现代物理评论, 81(2):865-942, 2009年。
- [122] R. Hudson 和 G. Moody. 局部正态对称态和 de Finetti 定理的类比. *Zeitschrift für Wahrscheinlichkeitstheorie und Verwandte Gebiete*, 33(4):343-351, 1976年。
- [123] L. Hughston, R. Jozsa, and W. Wootters. 给定密度矩阵的量子集合的完全分类. 物理学快报, 183(1):14–18, 1993.
- [124] R. Jain. 区分量子态的集合. 未发表的手稿. 可在 arXiv:quant-ph/0506205 上获得, 2005年。
- [125] A. Jamiołkowski. 保持算子的迹和正半定性的线性变换. 数学物理报告, 3(4):275–278, 1972.
- [126] N. Johnston, D. Kribs, and V. Paulsen. 计算量子操作的稳定范数. 量子信息与计算, 9(1):16–35, 2009.
- [127] R. Jozsa. 混合量子态的保真度. 现代光学杂志, 41(12):2315–2323, 1994.
- [128] N. Killoran. 光通信设备的纠缠量化和量子基准测试. 滑铁卢大学博士论文, 2012年。
- [129] A. Kitaev. 量子计算：算法和错误纠正. 俄罗斯数学调查, 52(6):1191–1249, 1997年。
- [130] A. Kitaev, A. Shen, and M. Vyalyi. 经典和量子计算, 研究生数学系列47卷. 美国数学学会, 2002年。
- [131] O. Klein. 关于热力学第二定律的量子力学解释. 物理杂志, 72(11–12):767–775, 1931年。
- [132] R. Klesse. 基于随机编码的量子编码定理证明. 开放系统与信息动力学, 15(1):21–45, 2008年。
- [133] R. König 和 R. Renner. 有限对称量子态的 de Finetti 表示. 《数学物理学杂志》, 46(12):122108, 2005年。
- [134] K. Kraus. 量子理论中的一般态变化. 《物理学年鉴》, 64:311–335, 1971年。
- [135] K. Kraus. 态、效应和操作: 量子理论的基本概念. Springer-Verlag, 1983年。
- [136] D. Kretschmann, D. Schlingemann 和 R. Werner. 信息干扰权衡和 Stinespring 表示的连续性. 《IEEE信息论汇刊》, 54(4):1708–1717, 2008年。
- [137] D. Kretschmann 和 R. Werner. 主题与变奏: 量子信道容量. 新物理学杂志, 6(1):26, 2004.
- [138] D. Kribs. 量子通道, 小波, 扩张和 $\mathcal{O}_n$ 的表示. 爱丁堡数学学会论文集（第二系列）, 46:421–433, 2003.
- [139] S. Kullback 和 R. Leibler. 关于信息和充分性. 数理统计学年鉴, 22(1):79–86, 1951.
- [140] B. Kümmerer 和 H. Maassen. 动力学半群在 $M_n$ 上的本质上可交换的扩张. 数学物理通讯, 109(1):1–22, 1987.
- [141] L. Landau. Das Dämpfungsproblem in der Wellenmechanik. 物理学杂志, 45:430–441, 1927.
- [142] L. Landau 和 R. Streater. 关于双重随机完全正态映射的 Birkhoff 定理. 线性代数及其应用, 193:107–127, 1993年。
- [143] O. Lanford 和 D. Robinson. 量子统计力学中的状态平均熵. 数学物理学杂志, 9(7):1120–1125, 1968年。
- [144] M. Ledoux. 测度集中现象, 数学调查与专题89卷. 美国数学学会, 2001年。
- [145] P. Lévy. 具体函数分析问题. Gauthier Villars, 1951年。
- [146] E. Lieb. 凸迹函数和 Wigner–Yanase–Dyson 猜想. 数学进展, 11(3):267–288, 1973年。
- [147] E. Lieb 和 M. Ruskai. 量子力学熵的强次可加性证明. 数学物理学杂志, 14(12):1938–1941, 1973年。
- [148] G. Lindblad. 有限量子系统的期望和熵不等式. 数学物理学通讯, 39(2):111–119, 1974年。
- [149] G. Lindblad. 一般的无克隆定理. 数学物理学快报, 47(2):189–196, 1999年。
- [150] S. Lloyd. 噪声量子通道的容量. 物理评论A, 55(3):1613–1622, 1997年。
- [151] H.-K. Lo 和 S. Popescu. 通过局部操作集中纠缠：超越均值. 物理评论A, 63(2):022301, 2001年。
- [152] M. Marcus. 有限维多线性代数, 卷1. Marcel Dekker, 1973年。
- [153] M. Marcus. 有限维多线性代数, 卷2. Marcel Dekker, 1975年。
- [154] A. Marshall, I. Olkin, and B. Arnold. 不等式：主导理论及其应用. Springer, 第二版, 2011年。
- [155] B. Maurey and G. Pisier. Séries de variables aléatoires vectorielles indépendantes et propriétés géométriques des espaces de Banach. *Studia Mathematica*, 58(1):45–90, 1976年。
- [156] M. Mehta. 随机矩阵. Elsevier, 2004年。
- [157] V. Mil’man. A. Dvoretzky 关于凸体交集的新证明. *Functional Analysis and Its Applications*, 5(4):288–295, 1971年。
- [158] V. Milman 和 G. Schechtman. 渐近理论有限维度巴拿赫空间, 卷1200数学讲义. Springer, 1986.
- [159] M. Naimark. 关于加性算子子集函数的表示. *Doklady Akademii Nauk SSSR*, 41:359–361, 1943.
- [160] M. Nathanson. 使用 LOCC 区分二分正交态：最好和最坏情况. *Journal of Mathematical Physics*, 46(6):062103, 2005.
- [161] A. Nayak. 量子计算和通信的下界. 博士论文, 加利福尼亚大学伯克利分校, 1999年。
- [162] A. Nayak. 量子自动机和随机访问码的最优下界. 在《第40届IEEE计算机科学基础研讨会》中, 页码369–376, 1999年。
- [163] M. Nielsen. 一类纠缠转换的条件. 物理评论快报, 83(2):436–439, 1999.
- [164] M. Nielsen. 与混合态一致的概率分布. 物理评论A, 62(5):052308, 2000.
- [165] M. Nielsen and I. Chuang. 量子计算与量子信息. 剑桥大学出版社, 2000.
- [166] M. Nielsen. 量子信息理论. 博士论文, 新墨西哥大学, 1998.
- [167] K. Parthasarathy. 量子假设检验中的极值决策规则. 无限维分析, 量子概率和相关主题, 2(4):557–568, 1999.
- [168] V. Paulsen. 完全有界映射和算子代数. 剑桥高级数学研究. 剑桥大学出版社, 2002.
- [169] A. Peres. 量子理论：概念与方法. Kluwer Academic Publishers, 1993年。
- [170] A. Peres. 密度矩阵的可分离性准则. 物理评论快报, 77(8):1413–1415, 1996年。
- [171] A. Peres 和 W. Wootters. 量子信息的最优检测. 物理评论快报, 66(9):1119–1122, 1991年。
- [172] D. Perez-Garcia, M. Wolf, D. Petz 和 M. Ruskai. 正和保持迹的映射在 $L_p$ 范数下的收缩性. 数学物理学杂志, 47(8):083506, 2006年。
- [173] M. Pinsker. 随机变量和过程的信息和信息稳定性. Holden–Day, 1964年。
- [174] E. Rains. 通过可分离的超算子进行纯化的纠缠. 未发表的手稿. 可在 arXiv:quant-ph/9707002 找到, 1997.
- [175] R. T. Rockafellar. 凸分析. 普林斯顿大学出版社, 1970.
- [176] R. Rosenkrantz, 编辑. *E. T. Jaynes*: 概率、统计和统计物理论文. Kluwer学术出版社, 1989.
- [177] B. Rosgen 和 J. Watrous. 区分混合态量子计算的困难性. 在《第20届计算复杂性年会论文集》中, 页码344–354, 2005.
- [178] W. Rudin. 数学分析原理. McGraw–Hill, 1964.
- [179] B. Russo 和 H. Dye. 关于 $C^*$-代数中的酉算子的注记. 杜克数学杂志, 33(2):413–416, 1966.
- [180] E. Schrödinger. Die gegenwärtige Situation in der Quantenmechanik. *Die Naturwissenschaften*, 23(48):807–812, 1935.
- [181] E. Schrödinger. Die gegenwärtige Situation in der Quantenmechanik. *Die Naturwissenschaften*, 23(49):823–828, 1935.
- [182] E. Schrödinger. Die gegenwärtige Situation in der Quantenmechanik. *Die Naturwissenschaften*, 23(50):844–849, 1935.
- [183] E. Schrödinger. Discussion of probability relations between separated systems. *Mathematical Proceedings of the Cambridge Philosophical Society*, 31(4):555–563, 1935.
- [184] E. Schrödinger. Probability relations between separated systems. *Mathematical Proceedings of the Cambridge Philosophical Society*, 32(3):446–452, 1936.
- [185] B. Schumacher. 量子编码. 物理评论A, 51(4):2738–2747, 1995年。
- [186] B. Schumacher. 通过嘈杂的量子信道发送纠缠. 物理评论A, 54(4):2614–2628, 1996年。
- [187] B. Schumacher 和 M. Nielsen. 量子数据处理和错误纠正. 物理评论A, 54(4):2629–2635, 1996年。

[188] B. Schumacher 和 M. Westmoreland. 通过嘈杂的量子信道发送经典信息。《物理评论 A》，56(1): 131–138, 1997年。

[189] I. Schur. 关于一类应用于行列式理论的中间形式。《柏林数学学会会议记录》，22: 9–20, 1923年。

[190] J. Schur. Bemerkungen zur Theorie der beschränkten Bilinearformen mit unendlich vielen Veränderlichen. *Journal für die reine und angewandte Mathematik*, 140:1–28, 1911.

[191] C. Shannon. A mathematical theory of communication. *The Bell System Technical Journal*, 27:379–423, 1948.

[192] P. Shor. Equivalence of additivity questions in quantum information theory. *Communications in Mathematical Physics*, 246(3):453–472, 2004.

[193] B. Simon. Trace ideals and their applications, volume 35 of *London Mathematical Society Lecture Note Series*. Cambridge University Press, 1979.

[194] G. Smith and J. Yard. Quantum communication with zero-capacity channels. *Science*, 321(5897):1812–1815, 2008.

[195] R. Smith. C*-代数之间的完全有界映射。《伦敦数学学会杂志》，2(1): 157–166, 1983年。

[196] R. Spekkens 和 T. Rudolph. 量子比特承诺协议中的隐藏度和约束度。《物理评论 A》，65(1): 012310, 2001年。

[197] W. F. Stinespring. C*-代数上的正函数。《美国数学学会会议记录》，6(2): 211–216, 1955年。

[198] E. Størmer. 算子代数的正线性映射。《数学学报》，110(1): 233–278, 1963年。

[199] M. Talagrand. 《通用链：随机过程的上下界》。Springer, 2006年。

[200] B. Terhal 和 P. Horodecki. 密度矩阵的 Schmidt 数。《物理评论 A》，61(4): 040301, 2000年。

[201] R. Timoney. 计算基本算子的范数。《伊利诺伊数学杂志》，47(4): 1207–1226, 2003年。

[202] S. Tregub. 有限维冯·诺伊曼代数上的双随机算子。《高等教育学报：数学》，30(3): 75–77, 1986年。

[203] M. Tribus 和 E. McIrvine. 能量和信息。《科学美国人》，225(3): 179–188, 1971年。

[204] J. Trimmer. 量子力学的现状：Schrödinger 的“猫悖论”论文的翻译。《美国哲学学会会议记录》，124(5): 323–338, 1980年。

[205] B. Tsirel’son. 贝尔不等式的量子类比：在两个空间上分离的情况下。《苏联数学杂志》，36: 557–570, 1987年。

[206] A. Uhlmann. 密度矩阵定理。《卡尔-马克思-莱比锡大学学报：数学与自然科学系》，20(4/5): 633–653, 1971年。

[207] A. Uhlmann. 有限维密度矩阵 I。《卡尔-马克思-莱比锡大学学报：数学与自然科学系》，21(4): 421–452, 1972年。

[208] A. Uhlmann. 有限维密度矩阵 II。《卡尔-马克思-莱比锡大学学报：数学与自然科学系》，22(2): 139–177, 1973年。

[209] A. Uhlmann. 在一个 *-代数的状态空间中的“过渡概率”。《数学物理报告》，9(2): 273–279, 1976年。

[210] A. Uhlmann. 相对熵和 Wigner–Yanase–Dyson–Lieb 凹性在一个插值理论中。《数学物理通讯》，54(1): 21–32, 1977年。

[211] H. Umegaki. 在一个算子代数中的条件期望 IV (熵和信息)。《小田数学研究报告》，14(2): 59–85, 1962年。

[212] V. Vedral, M. Plenio, M. Rippin, and P. Knight. 量化纠缠。《物理评论快报》，78(12): 2275–2278, 1997年。

[213] J. von Neumann. 热力学量子力学整体。《哥廷根科学协会新闻》，1(11): 273–291, 1927.

[214] J. von Neumann. 概率论机械构造。《哥廷根科学协会新闻》，1(11): 245–272, 1927.

[215] J. von Neumann. 函数操作代数和正常操作理论。《数学年鉴》，102(1): 370–427, 1930.

[216] J. von Neumann. 在拓扑群中引入解析参数。《数学年鉴 (第二系列)》，34(1): 170–179, 1933.

[217] J. von Neumann. 《量子力学的数学基础》。普林斯顿大学出版社, 1955年。最初于1932年以德语出版，标题为 *Mathematische Grundlagen der Quantenmechanik*。

[218] J. Walgate, A. Short, L. Hardy 和 V. Vedral. 多部分正交量子态的局部可区分性。《物理评论快报》，85(23): 4972–4975, 2000年。

[219] J. Watrous. 由 Schatten 范数引起的超算子范数笔记。《量子信息与计算》，5(1): 58–68, 2005年。

[220] J. Watrous. 区分具有少量 Kraus 算子的量子操作。《量子信息与计算》，8(9): 819–833, 2008年。

[221] J. Watrous. 将完全去极化通道与混合双重随机量子通道混合。《量子信息与计算》，9(5/6): 406–413, 2009年。

[222] J. Watrous. 完全有界范数的半定规划。《计算理论》，5(11), 2009年。

[223] J. Watrous. 更简单的完全有界范数的半定规划。《芝加哥理论计算机科学杂志》，2013:8, 2013年。

[224] A. Weil. *L'intégration dans les groupes topologiques et ses applications*. Hermann, 第二版, 1979年。最初发表于1940年。

[225] R. Werner. 具有爱因斯坦-波多尔斯基-罗森相关性并允许隐藏变量模型的量子态。《物理评论 A》，40(8): 4277–4281, 1989年。

[226] R. Werner. 纯态的最优克隆。《物理评论 A》，58(3): 1827–1832, 1998年。

[227] R. Werner. 所有的传送和密集编码方案。《物理学报 A：数学和一般》，34(35): 7081–7094, 2001.

[228] H. Weyl. 《群论和量子力学》。多佛出版社, 1950. 最初于1929年以德语出版。

[229] M. Wilde. 《量子信息理论》。剑桥大学出版社, 2013.

[230] A. Winter. 量子信道的编码定理和强对偶定理。《IEEE 信息论汇刊》，45(7): 2481–2485, 1999.

[231] H. Wolkowicz, R. Saigal, and L. Vandenberge, 编辑。《半定规划手册：理论、算法和应用》。Kluwer 学术出版社, 2000.

[232] S. Woronowicz. 低维矩阵代数的正态映射。《数学物理报告》，10(2): 165–183, 1976.

[233] D. Yang, M. Horodecki, R. Horodecki, and B. Synak-Radtke. 所有边缘纠缠态的不可逆性。《物理评论快报》，95(19): 190501, 2005.

[234] H. Yuen, R. Kennedy, and M. Lax. 关于数字信号检测的最优量子接收机。《IEEE 会刊》，58(10): 1770–1773, 1970.

[235] H. Yuen, R. Kennedy, and M. Lax. 在量子检测理论中的多重假设最优测试。《IEEE 信息论汇刊》，21(2): 125–134, 1975.

[236] V. Zarikian. 用于算子理论计算的交替投影算法。《线性代数及其应用》，419(2–3): 710–734, 2006.

[237] K. Życzkowski, P. Horodecki, A. Sanpera, and M. Lewenstein. 可分离态集合的体积。《物理评论 A》，58(2): 883–892, 1998.