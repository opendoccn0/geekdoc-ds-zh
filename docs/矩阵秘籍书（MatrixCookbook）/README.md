

# 矩阵秘籍书（MatrixCookbook）

[ http://matrixcookbook.com ]

Kaare Brandt Petersen
Michael Syskind Pedersen

版本：2012年11月15日

## 介绍

这是什么？这些页面是关于矩阵及其相关事项的事实（身份、近似、不等式、关系等）的集合。它以这种形式收集起来，以方便任何想要快速查阅的人。

免责声明：这里介绍的身份、近似和关系显然不是发明的，而是从大量来源中收集、借用和复制的。这些来源包括在互联网上找到的类似但较短的笔记和书籍附录-请参阅参考文献以获取完整列表。

错误：很可能存在错误、拼写错误和错误，我们对此表示歉意，并将非常感谢在cookbook@2302.dk接收更正。

持续进行中：保持一个涉及矩阵的大型关系存储库的项目自然是持续进行的，版本将在标题中的日期中显示。

建议：欢迎您提供有关额外内容或某些主题的详细说明 acookbook@2302.dk。

关键词：矩阵代数，矩阵关系，矩阵恒等式，行列式的导数，逆矩阵的导数，矩阵的微分。

致谢：我们要感谢以下人员对我们的贡献和建议：Bill Baxter, Brian Temple ton, Christian Rishøj, Christian Schröppel, Dan Boley, Douglas L. The obald, Esben Hoegh-Rasmussen, Evripidis Karseras, Georg Martius, Gl ynne Casteel, Jan Larsen, Jun Bin Gao, Jürgen Struckmeier, Kamil D edecius, Karim T. Abou-Moustafa, Korbinian Strimmer, Lars Christians en, Lars Kai Hansen, Leland Wilkinson, Liguo He, Loic Thibaut, Mark us Froeb, Michael Hubatka, Miguel Barão, Ole Winther, Pavel Sakov, Stephan Hattinger, Troels Pedersen, Vasile Sima, Vincent Rabaud, Zh aoshui He。我们还要感谢奥蒂康基金会资助我们的博士研究。

## 目录

- 1 基础知识 6
  - 1.1 迹 6
  - 1.2 行列式 6
  - 1.3 特殊情况 2x2 7
- 2 导数 8
  - 2.1 行列式的导数 8
  - 2.2 逆矩阵的导数 9
  - 2.3 特征值的导数 10
  - 2.4 矩阵、向量和标量形式的导数 10
  - 2.5 迹的导数 12
  - 2.6 向量范数的导数 14
  - 2.7 矩阵范数的导数 14
  - 2.8 结构化矩阵的导数 14
- 3 逆矩阵 17
  - 3.1 基本 17
  - 3.2 精确关系 18
  - 3.3 对逆矩阵的影响 20
  - 3.4 近似 20
  - 3.5 广义逆矩阵 21
  - 3.6 伪逆矩阵 21
- 4 复数矩阵 24
  - 4.1 复数导数 24
  - 4.2 高阶和非线性导数 26
  - 4.3 复数和的逆 27
- 5 解和分解 28
  - 5.1 线性方程的解 28
  - 5.2 特征值和特征向量 30
  - 5.3 奇异值分解 31
  - 5.4 三角分解 32
  - 5.5 LU分解 32
  - 5.6 LDM分解 33
  - 5.7 LDL分解 33
- 6 统计与概率 34
  - 6.1 矩的定义 34
  - 6.2 线性组合的期望 35
  - 6.3 加权标量变量 36
- 7 多元分布 37
  - 7.1 柯西分布 37
  - 7.2 狄利克雷分布 37
  - 7.3 正态分布 37
  - 7.4 正态逆伽马分布 37
  - 7.5 高斯分布 37
  - 7.6 多项分布 37
  - 7.7 学生t分布 37
  - 7.8 Wishart 37
  - 7.9 逆Wishart分布 37
- 8 高斯分布 38
  - 8.1 基础知识 38
  - 8.2 矩的定义 38
  - 8.3 其他 38
  - 8.4 高斯混合模型 38
- 9 特殊矩阵 39
  - 9.1 块矩阵 39
  - 9.2 离散傅里叶变换矩阵 39
  - 9.3 Hermite矩阵和skew-Hermite矩阵 39
  - 9.4 幂等矩阵 39
  - 9.5 正交矩阵 39
  - 9.6 正定和半正定矩阵 39
  - 9.7 单入口矩阵 39
  - 9.8 对称矩阵，反对称矩阵 39
  - 9.9 Toeplitz矩阵 39
  - 9.10 过渡矩阵 39
  - 9.11 单位矩阵，排列和移位 39
  - 9.12 Vandermonde矩阵 39
- 10 函数和运算符 40
  - 10.1 函数和级数 40
  - 10.2 Kronecker和Vec运算符 40
  - 10.3 向量范数 40
  - 10.4 矩阵范数 40
  - 10.5 秩 40
  - 10.6 包含Dirac Delta函数的积分 40
  - 10.7 其他 40
- 一维结果 41
  - A.1 高斯分布 41
  - A.2 一维高斯混合 41
- B 证明和细节 42
  - B.1 其他证明 42

## 符号和术语

- $A$ 矩阵
- $A_{ij}$ 为某种目的而索引的矩阵
- $A_i$ 为某种目的而索引的矩阵
- $A^{ij}$ 为某种目的而索引的矩阵
- $A^{n}$ 为某种目的而索引的矩阵或一个方阵的n次幂
- $A^{-1}$ 矩阵 A的逆矩阵
- $A^{+}$ 矩阵 A的伪逆矩阵(见第3.6节)
- $A^{1/2}$ 矩阵的平方根（如果存在），不是逐元素的
- $(A)_{ij}$ 矩阵 A的 (i, j) 元素
- $A_{ij}$ 矩阵 A的 (i, j) 元素
- $[A]_{ij}$ 矩阵 A的 ij子矩阵，即删除第i行和第j列
- $a$ 向量（列向量）
- $a_i$ 为某种目的而索引的向量
- $a_i$ 向量 a的第i个元素
- $a$ 标量
- $\Re z$ 标量的实部
- $\Re \mathbf{z}$ 向量的实部
- $\Re \mathbf{Z}$ 矩阵的实部
- $\Im z$ 标量的虚部
- $\Im \mathbf{z}$ 向量的虚部
- $\Im \mathbf{Z}$ 矩阵的虚部
- $\mathrm{det}(\mathbf{A})$ 矩阵 A的行列式
- $\mathrm{Tr}(\mathbf{A})$ 矩阵 A的迹
- $\mathrm{diag}(\mathbf{A})$ 矩阵 A的对角矩阵，即 $(\mathrm{diag}(\mathbf{A}))_{ij} = \delta_{ij} A_{ij}$
- $\mathrm{eig}(\mathbf{A})$ 矩阵 A的特征值
- $\mathrm{vec}(\mathbf{A})$ 矩阵 A的向量形式（见第10.2.2节）
- $\mathrm{sup}$ 集合的上确界
- $||\mathbf{A}||$ 矩阵范数（下标表示范数类型）
- $\mathbf{A}^T$ 转置矩阵
- $\mathbf{A}^{-T}$ 转置的逆矩阵和逆的转置矩阵， $\mathbf{A}^{-T}=(\mathbf{A}^{-1})^T=(\mathbf{A}^T)^{-1}$.
- $\mathbf{A}^*$ 共轭矩阵
- $\mathbf{A}^H$ 转置共轭矩阵（厄米矩阵）
- $\mathbf{A} \circ \mathbf{B}$ 哈达玛积（逐元素乘积）
- $\mathbf{A} \otimes \mathbf{B}$ 克罗内克积
- $\mathbf{0}$ 零矩阵。所有元素都为零。
- $\mathbf{I}$ 单位矩阵
- $\mathbf{J}^{ij}$ 单元素矩阵，在(i, j)处为1，其他地方为零
- $\mathbf{\Sigma}$ 正定矩阵
- $\mathbf{\Lambda}$ 对角矩阵

# 1 基础知识

```
(AB)^{-1} = B^{-1}A^{-1} (1)
(ABC...)^{-1} = ...C^{-1}B^{-1}A^{-1} (2)
(A^T)^{-1} = (A^{-1})^T (3)
(A + B)^T = A^T + B^T (4)
(AB)^T = B^T A^T (5)
(ABC...)^T = ...C^T B^T A^T (6)
(A^H)^{-1} = (A^{-1})^H (7)
(A + B)^H = A^H + B^H (8)
(AB)^H = B^H A^H (9)
(ABC...)^H = ...C^H B^H A^H (10)
```

### 1.1 迹

```
Tr(A) = ∑_i A_ii (11)
Tr(A) = ∑_i λ_i, λ_i = eig(A) (12)
Tr(A) = Tr(A^T) (13)
Tr(AB) = Tr(BA) (14)
Tr(A + B) = Tr(A) + Tr(B) (15)
Tr(ABC) = Tr(BCA) = Tr(CAB) (16)
a^T a = Tr(aa^T) (17)
```

### 1.2 行列式

设 A为一个 n × n矩阵。

```
det(A) = ∏_i λ_i, λ_i = eig(A) (18)
det(cA) = c^n det(A), 如果 A ∈ ℝ^{n×n} (19)
det(A^T) = det(A) (20)
det(AB) = det(A) det(B) (21)
det(A^{-1}) = 1/det(A) (22)
det(A^n) = det(A)^n (23)
det(I + uv^T) = 1 + u^T v (24)
```

对于 n=2:

```
det(I + A) = 1 + det(A) + Tr(A) (25)
```

对于 n=3:

```
det(I + A) = 1 + det(A) + Tr(A) + (1/2)Tr(A)^2 - (1/2)Tr(A^2) (26)
```

对于 n=4:

```
$$\det(\mathbf{I} + \mathbf{A}) = 1 + \det(\mathbf{A}) + \operatorname{Tr}(\mathbf{A}) + \frac{1}{2} + \operatorname{Tr}(\mathbf{A})^2 - \frac{1}{2}\operatorname{Tr}(\mathbf{A}^2) + \frac{1}{6}\operatorname{Tr}(\mathbf{A})^3 - \frac{1}{2}\operatorname{Tr}(\mathbf{A})\operatorname{Tr}(\mathbf{A}^2) + \frac{1}{3}\operatorname{Tr}(\mathbf{A}^3) \quad (27)$$
```

对于小 ε，以下近似成立

```
$$\det(\mathbf{I} + \varepsilon \mathbf{A}) \cong 1 + \det(\mathbf{A}) + \varepsilon \operatorname{Tr}(\mathbf{A}) + \frac{1}{2}\varepsilon^2 \operatorname{Tr}(\mathbf{A})^2 - \frac{1}{2}\varepsilon^2 \operatorname{Tr}(\mathbf{A}^2) \quad (28)$$
```

### 1.3 特殊情况 2x2

考虑矩阵 A

```
$$\mathbf{A} = \begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix}$$
```

#### 行列式和迹

```
$$\det(\mathbf{A}) = A_{11}A_{22} - A_{12}A_{21} \quad (29)$$
$$\operatorname{Tr}(\mathbf{A}) = A_{11} + A_{22} \quad (30)$$
```

#### 特征值

```
$$\lambda^2 - \lambda \cdot \operatorname{Tr}(\mathbf{A}) + \det(\mathbf{A}) = 0$$
$$\lambda_1 = \frac{\operatorname{Tr}(\mathbf{A}) + \sqrt{\operatorname{Tr}(\mathbf{A})^2 - 4\det(\mathbf{A})}}{2} \quad \lambda_2 = \frac{\operatorname{Tr}(\mathbf{A}) - \sqrt{\operatorname{Tr}(\mathbf{A})^2 - 4\det(\mathbf{A})}}{2}$$
$$\lambda_1 + \lambda_2 = \operatorname{Tr}(\mathbf{A}) \quad \lambda_1 \lambda_2 = \det(\mathbf{A})$$
```

#### 特征向量

```
$$\mathbf{v}_1 \propto \begin{bmatrix} A_{12} \\ \lambda_1 - A_{11} \end{bmatrix} \quad \mathbf{v}_2 \propto \begin{bmatrix} A_{12} \\ \lambda_2 - A_{11} \end{bmatrix}$$
```

#### 逆

```
$$\mathbf{A}^{-1} = \frac{1}{\det(\mathbf{A})} \begin{bmatrix} A_{22} & -A_{12} \\ -A_{21} & A_{11} \end{bmatrix} \quad (31)$$
```

# 2 导数

本节涵盖了关于矩阵 X的多个表达式的微分。请注意，我们始终假设 X没有特殊结构，即 X的元素是独立的（例如不对称、Toeplitz、正定）。有关结构化矩阵的微分，请参见第2.8节。基本假设可以用以下公式表示

```
\frac{\partial X_{kl}}{\partial X_{ij}} = \delta_{ik}\delta_{lj} \qquad\qquad\qquad\qquad\qquad\qquad (32)
```

例如，向量形式如下，

```
\left[ \frac{\partial \mathbf{x}}{\partial y} \right]_i = \frac{\partial x_i}{\partial y} \quad \left[ \frac{\partial x}{\partial \mathbf{y}} \right]_i = \frac{\partial x}{\partial y_i} \quad \left[ \frac{\partial \mathbf{x}}{\partial \mathbf{y}} \right]_{ij} = \frac{\partial x_i}{\partial y_j}
```

以下规则是普遍适用的，在推导表达式的微分时非常有用（[19]）：

```
\begin{align*}
\partial \mathbf{A} &\quad= \quad 0 \qquad\qquad\qquad\qquad (\mathbf{A} \text{ 是常数}) \qquad\qquad\quad\ \ (33)\\
\partial (\alpha \mathbf{X}) &\quad= \quad \alpha \partial \mathbf{X} \qquad\qquad\qquad\qquad\qquad\qquad\qquad\ \ (34)\\
\partial (\mathbf{X} + \mathbf{Y}) &\quad= \quad \partial \mathbf{X} + \partial \mathbf{Y} \qquad\qquad\qquad\qquad\qquad\qquad\ \ (35)\\
\partial (\text{Tr}(\mathbf{X})) &\quad= \quad \text{Tr}(\partial \mathbf{X}) \qquad\qquad\qquad\qquad\qquad\qquad\quad\ \ (36)\\
\partial (\mathbf{X}\mathbf{Y}) &\quad= \quad (\partial \mathbf{X})\mathbf{Y} + \mathbf{X}(\partial \mathbf{Y}) \qquad\qquad\qquad\qquad\quad\ \ (37)\\
\partial (\mathbf{X} \circ \mathbf{Y}) &\quad= \quad (\partial \mathbf{X}) \circ \mathbf{Y} + \mathbf{X} \circ (\partial \mathbf{Y}) \qquad\qquad\qquad\quad\ \ (38)\\
\partial (\mathbf{X} \otimes \mathbf{Y}) &\quad= \quad (\partial \mathbf{X}) \otimes \mathbf{Y} + \mathbf{X} \otimes (\partial \mathbf{Y}) \qquad\qquad\quad\ \ (39)\\
\partial (\mathbf{X}^{-1}) &\quad= \quad -\mathbf{X}^{-1}(\partial \mathbf{X})\mathbf{X}^{-1} \qquad\qquad\qquad\qquad\quad\ \ (40)\\
\partial (\det(\mathbf{X})) &\quad= \quad \text{Tr}(\text{adj}(\mathbf{X})\partial \mathbf{X}) \qquad\qquad\qquad\quad\ \ (41)\\
\partial (\det(\mathbf{X})) &\quad= \quad \det(\mathbf{X})\text{Tr}(\mathbf{X}^{-1}\partial \mathbf{X}) \qquad\qquad\quad\ \ (42)\\
\partial (\ln(\det(\mathbf{X}))) &\quad= \quad \text{Tr}(\mathbf{X}^{-1}\partial \mathbf{X}) \qquad\qquad\qquad\quad\ \ (43)\\
\partial \mathbf{X}^T &\quad= \quad (\partial \mathbf{X})^T \qquad\qquad\qquad\qquad\qquad\qquad\quad\ \ (44)\\
\partial \mathbf{X}^H &\quad= \quad (\partial \mathbf{X})^H \qquad\qquad\qquad\qquad\qquad\qquad\quad\ \ (45)
\end{align*}
```

### 2.1 行列式的导数

#### 2.1.1 一般形式

```
\frac{\partial \det(\mathbf{Y})}{\partial x} \quad= \quad \det(\mathbf{Y}) \text{Tr} \left[ \mathbf{Y}^{-1} \frac{\partial \mathbf{Y}}{\partial x} \right] \qquad\qquad\qquad\ \ (46)
\sum_k \frac{\partial \det(\mathbf{X})}{\partial X_{ik}} X_{jk} \quad= \quad \delta_{ij} \det(\mathbf{X}) \qquad\qquad\qquad\ \ (47)
\frac{\partial^2 \det(\mathbf{Y})}{\partial x^2} \quad= \quad \det(\mathbf{Y}) \left[ \text{Tr} \left[ \mathbf{Y}^{-1} \frac{\partial^2 \mathbf{Y}}{\partial x^2} \right] + \text{Tr} \left[ \mathbf{Y}^{-1} \frac{\partial \mathbf{Y}}{\partial x} \right] \text{Tr} \left[ \mathbf{Y}^{-1} \frac{\partial \mathbf{Y}}{\partial x} \right] - \text{Tr} \left[ \left( \mathbf{Y}^{-1} \frac{\partial \mathbf{Y}}{\partial x} \right) \left( \mathbf{Y}^{-1} \frac{\partial \mathbf{Y}}{\partial x} \right) \right] \right] \qquad\qquad\qquad\ \ (48)
```

#### 2.1.2 线性形式

$$\frac{\partial \det(\mathbf{X})}{\partial \mathbf{X}} = \det(\mathbf{X})(\mathbf{X}^{-1})^T \quad (49)$$

$$\sum_k \frac{\partial \det(\mathbf{X})}{\partial X_{ik}} X_{jk} = \delta_{ij} \det(\mathbf{X}) \quad (50)$$

$$\frac{\partial \det(\mathbf{AXB})}{\partial \mathbf{X}} = \det(\mathbf{AXB})(\mathbf{X}^{-1})^T = \det(\mathbf{AXB})(\mathbf{X}^T)^{-1} \quad (51)$$

#### 2.1.3 方阵形式

如果 $\mathbf{X}$ 是方阵且可逆，则

$$\frac{\partial \det(\mathbf{X}^T \mathbf{A} \mathbf{X})}{\partial \mathbf{X}} = 2 \det(\mathbf{X}^T \mathbf{A} \mathbf{X}) \mathbf{X}^{-T} \quad (52)$$

如果 $\mathbf{X}$ 不是方阵但 $\mathbf{A}$ 是对称的，则

$$\frac{\partial \det(\mathbf{X}^T \mathbf{A} \mathbf{X})}{\partial \mathbf{X}} = 2 \det(\mathbf{X}^T \mathbf{A} \mathbf{X}) \mathbf{A} \mathbf{X} (\mathbf{X}^T \mathbf{A} \mathbf{X})^{-1} \quad (53)$$

如果 $\mathbf{X}$ 不是方阵且 $\mathbf{A}$ 不对称，则

$$\frac{\partial \det(\mathbf{X}^T \mathbf{A} \mathbf{X})}{\partial \mathbf{X}} = \det(\mathbf{X}^T \mathbf{A} \mathbf{X})(\mathbf{A} \mathbf{X} (\mathbf{X}^T \mathbf{A} \mathbf{X})^{-1} + \mathbf{A}^T \mathbf{X} (\mathbf{X}^T \mathbf{A}^T \mathbf{X})^{-1}) \quad (54)$$

#### 2.1.4 其他非线性形式

一些特殊情况是（见[9, 7]）

$$\frac{\partial \ln \det(\mathbf{X}^T \mathbf{X})}{\partial \mathbf{X}} = 2 (\mathbf{X}^+)^T \quad (55)$$

$$\frac{\partial \ln \det(\mathbf{X}^T \mathbf{X})}{\partial \mathbf{X}^+} = -2 \mathbf{X}^T \quad (56)$$

$$\frac{\partial \ln |\det(\mathbf{X})|}{\partial \mathbf{X}} = (\mathbf{X}^{-1})^T = (\mathbf{X}^T)^{-1} \quad (57)$$

$$\frac{\partial \det(\mathbf{X}^k)}{\partial \mathbf{X}} = k \det(\mathbf{X}^k) \mathbf{X}^{-T} \quad (58)$$

### 2.2 逆矩阵的导数

从[27]我们有基本等式

$$\frac{\partial \mathbf{Y}^{-1}}{\partial x} = -\mathbf{Y}^{-1} \frac{\partial \mathbf{Y}}{\partial x} \mathbf{Y}^{-1} \quad (59)$$

由此可见

$$\begin{aligned}
\frac{\partial (\mathbf{X}^{-1})_{kl}}{\partial X_{ij}} &= -(\mathbf{X}^{-1})_{ki} (\mathbf{X}^{-1})_{jl} & (60)\\
\frac{\partial \mathbf{a}^T \mathbf{X}^{-1} \mathbf{b}}{\partial \mathbf{X}} &= -\mathbf{X}^{-T} \mathbf{a} \mathbf{b}^T \mathbf{X}^{-T} & (61)\\
\frac{\partial \det(\mathbf{X}^{-1})}{\partial \mathbf{X}} &= -\det(\mathbf{X}^{-1})(\mathbf{X}^{-1})^T & (62)\\
\frac{\partial \mathrm{Tr}(\mathbf{A} \mathbf{X}^{-1} \mathbf{B})}{\partial \mathbf{X}} &= -(\mathbf{X}^{-1} \mathbf{B} \mathbf{A} \mathbf{X}^{-1})^T & (63)\\
\frac{\partial \mathrm{Tr}((\mathbf{X} + \mathbf{A})^{-1})}{\partial \mathbf{X}} &= -((\mathbf{X} + \mathbf{A})^{-1} (\mathbf{X} + \mathbf{A})^{-1})^T & (64)
\end{aligned}$$

从[32]我们有以下结果：设 A是一个$n \times n$可逆方阵，W是 A的逆矩阵，J(A)是一个关于 A的n元可微函数，那么 J关于 A和 W的偏导数满足

$$\frac{\partial J}{\partial \mathbf{A}} = -\mathbf{A}^{-T} \frac{\partial J}{\partial \mathbf{W}} \mathbf{A}^{-T}$$

### 2.3 特征值的导数

$$\begin{aligned}
\frac{\partial}{\partial \mathbf{X}} \sum \mathrm{eig}(\mathbf{X}) &= \frac{\partial}{\partial \mathbf{X}} \mathrm{Tr}(\mathbf{X}) = \mathbf{I} & (65)\\
\frac{\partial}{\partial \mathbf{X}} \prod \mathrm{eig}(\mathbf{X}) &= \frac{\partial}{\partial \mathbf{X}} \det(\mathbf{X}) = \det(\mathbf{X}) \mathbf{X}^{-T} & (66)
\end{aligned}$$

如果 A 是实对称矩阵，$\lambda_i$和 $\mathbf{v}_i$是 A 的不同特征值和特征向量（见(276)），则[33]$\partial \lambda_i = \mathbf{v}_i^T \partial (\mathbf{A}) \mathbf{v}_i$

$$\begin{aligned}
& & (67)\\
\partial \mathbf{v}_i &= (\lambda_i \mathbf{I} - \mathbf{A})^+ \partial (\mathbf{A}) \mathbf{v}_i & (68)
\end{aligned}$$

### 2.4 矩阵、向量和标量形式的导数

#### 2.4.1 一阶

$$\begin{aligned}
\frac{\partial \mathbf{x}^T \mathbf{a}}{\partial \mathbf{x}} &= \frac{\partial \mathbf{a}^T \mathbf{x}}{\partial \mathbf{x}} = \mathbf{a} & (69)\\
\frac{\partial \mathbf{a}^T \mathbf{X} \mathbf{b}}{\partial \mathbf{X}} &= \mathbf{a} \mathbf{b}^T & (70)\\
\frac{\partial \mathbf{a}^T \mathbf{X}^T \mathbf{b}}{\partial \mathbf{X}} &= \mathbf{b} \mathbf{a}^T & (71)\\
\frac{\partial \mathbf{a}^T \mathbf{X} \mathbf{a}}{\partial \mathbf{X}} &= \frac{\partial \mathbf{a}^T \mathbf{X}^T \mathbf{a}}{\partial \mathbf{X}} = \mathbf{a} \mathbf{a}^T & (72)\\
\frac{\partial \mathbf{X}}{\partial X_{ij}} &= \mathbf{J}^{ij} & (73)\\
\frac{\partial (\mathbf{X} \mathbf{A})_{ij}}{\partial X_{mn}} &= \delta_{im} (\mathbf{A})_{nj} = (\mathbf{J}^{mn} \mathbf{A})_{ij} & (74)\\
\frac{\partial (\mathbf{X}^T \mathbf{A})_{ij}}{\partial X_{mn}} &= \delta_{in} (\mathbf{A})_{mj} = (\mathbf{J}^{nm} \mathbf{A})_{ij} & (75)
\end{aligned}$$

#### 2.4.2 二阶

$$\frac{\partial}{\partial X_{ij}} \sum_{klmn} X_{kl} X_{mn} = 2 \sum_{kl} X_{kl} \quad (76)$$

$$\frac{\partial \mathbf{b}^T \mathbf{X}^T \mathbf{X} \mathbf{c}}{\partial \mathbf{X}} = \mathbf{X} (\mathbf{b} \mathbf{c}^T + \mathbf{c} \mathbf{b}^T) \quad (77)$$

$$\frac{\partial (\mathbf{Bx} + \mathbf{b})^T \mathbf{C} (\mathbf{Dx} + \mathbf{d})}{\partial \mathbf{x}} = \mathbf{B}^T \mathbf{C} (\mathbf{Dx} + \mathbf{d}) + \mathbf{D}^T \mathbf{C}^T (\mathbf{Bx} + \mathbf{b}) \quad (78)$$

$$\frac{\partial (\mathbf{X}^T \mathbf{B} \mathbf{X})_{kl}}{\partial X_{ij}} = \delta_{lj} (\mathbf{X}^T \mathbf{B})_{ki} + \delta_{kj} (\mathbf{B} \mathbf{X})_{il} \quad (79)$$

$$\frac{\partial (\mathbf{X}^T \mathbf{B} \mathbf{X})}{\partial X_{ij}} = \mathbf{X}^T \mathbf{B} \mathbf{J}^{ij} + \mathbf{J}^{ji} \mathbf{B} \mathbf{X} \quad (\mathbf{J}^{ij})_{kl} = \delta_{ik} \delta_{jl} \quad (80)$$

有关单入矩阵 $\mathbf{J}^{ij}$ 的有用性质，请参见第9.7节

$$\frac{\partial \mathbf{x}^T \mathbf{B} \mathbf{x}}{\partial \mathbf{x}} = (\mathbf{B} + \mathbf{B}^T) \mathbf{x} \quad (81)$$

$$\frac{\partial \mathbf{b}^T \mathbf{X}^T \mathbf{D} \mathbf{X} \mathbf{c}}{\partial \mathbf{X}} = \mathbf{D}^T \mathbf{X} \mathbf{b} \mathbf{c}^T + \mathbf{D} \mathbf{X} \mathbf{c} \mathbf{b}^T \quad (82)$$

$$\frac{\partial}{\partial \mathbf{X}} (\mathbf{Xb} + \mathbf{c})^T \mathbf{D} (\mathbf{Xb} + \mathbf{c}) = (\mathbf{D} + \mathbf{D}^T) (\mathbf{Xb} + \mathbf{c}) \mathbf{b}^T \quad (83)$$

假设 $\mathbf{W}$ 是对称的，那么

$$\frac{\partial}{\partial \mathbf{s}} (\mathbf{x} - \mathbf{As})^T \mathbf{W} (\mathbf{x} - \mathbf{As}) = -2 \mathbf{A}^T \mathbf{W} (\mathbf{x} - \mathbf{As}) \quad (84)$$

$$\frac{\partial}{\partial \mathbf{x}} (\mathbf{x} - \mathbf{s})^T \mathbf{W} (\mathbf{x} - \mathbf{s}) = 2 \mathbf{W} (\mathbf{x} - \mathbf{s}) \quad (85)$$

$$\frac{\partial}{\partial \mathbf{s}} (\mathbf{x} - \mathbf{s})^T \mathbf{W} (\mathbf{x} - \mathbf{s}) = -2 \mathbf{W} (\mathbf{x} - \mathbf{s}) \quad (86)$$

$$\frac{\partial}{\partial \mathbf{x}} (\mathbf{x} - \mathbf{As})^T \mathbf{W} (\mathbf{x} - \mathbf{As}) = 2 \mathbf{W} (\mathbf{x} - \mathbf{As}) \quad (87)$$

$$\frac{\partial}{\partial \mathbf{A}} (\mathbf{x} - \mathbf{As})^T \mathbf{W} (\mathbf{x} - \mathbf{As}) = -2 \mathbf{W} (\mathbf{x} - \mathbf{As}) \mathbf{s}^T \quad (88)$$

作为具有复数值的情况，以下成立

$$\frac{\partial (a - \mathbf{x}^H \mathbf{b})^2}{\partial \mathbf{x}} = -2 \mathbf{b} (a - \mathbf{x}^H \mathbf{b})^* \quad (89)$$

这个公式也被称为LMS算法[14]

#### 2.4.3 高阶和非线性

$$\frac{\partial (\mathbf{X}^n)_{kl}}{\partial X_{ij}} = \sum_{r=0}^{n-1} (\mathbf{X}^r \mathbf{J}^{ij} \mathbf{X}^{n-1-r})_{kl} \quad (90)$$

有关以上内容的证明，请参见B.1.3。

$$\frac{\partial}{\partial \mathbf{x}} \mathbf{a}^T \mathbf{X}^n \mathbf{b} = \sum_{r=0}^{n-1} (\mathbf{X}^r)^T \mathbf{a} \mathbf{b}^T (\mathbf{X}^{n-1-r})^T \quad (91)$$

$$\frac{\partial}{\partial \mathbf{x}} \mathbf{a}^T (\mathbf{X}^n)^T \mathbf{X}^n \mathbf{b} = \sum_{r=0}^{n-1} \left[ \mathbf{X}^{n-1-r} \mathbf{a} \mathbf{b}^T (\mathbf{X}^n)^T \mathbf{X}^r + (\mathbf{X}^r)^T \mathbf{X}^n \mathbf{a} \mathbf{b}^T (\mathbf{X}^{n-1-r})^T \right] \quad (92)$$

有关证明，请参见B.1.3。

假设 s 和 r 是 x 的函数，即 s = s(x), r = r(x)，且 A 是一个常数，那么

$$\frac{\partial}{\partial \mathbf{x}} \mathbf{s}^T \mathbf{A} \mathbf{r} = \left[ \frac{\partial \mathbf{s}}{\partial \mathbf{x}} \right]^T \mathbf{A} \mathbf{r} + \left[ \frac{\partial \mathbf{r}}{\partial \mathbf{x}} \right]^T \mathbf{A}^T \mathbf{s} \quad (93)$$

$$\begin{aligned}
\frac{\partial}{\partial \mathbf{x}} \frac{(\mathbf{A} \mathbf{x})^T (\mathbf{A} \mathbf{x})}{(\mathbf{B} \mathbf{x})^T (\mathbf{B} \mathbf{x})} &= \frac{\partial}{\partial \mathbf{x}} \frac{\mathbf{x}^T \mathbf{A}^T \mathbf{A} \mathbf{x}}{\mathbf{x}^T \mathbf{B}^T \mathbf{B} \mathbf{x}} \\
&= 2 \frac{\mathbf{A}^T \mathbf{A} \mathbf{x}}{\mathbf{x}^T \mathbf{B} \mathbf{B} \mathbf{x}} - 2 \frac{\mathbf{x}^T \mathbf{A}^T \mathbf{A} \mathbf{x} \mathbf{B}^T \mathbf{B} \mathbf{x}}{(\mathbf{x}^T \mathbf{B}^T \mathbf{B} \mathbf{x})^2} \quad (94)
\end{aligned}$$

#### 2.4.4 梯度和海森矩阵

利用上述结果，我们有梯度和海森矩阵

$$f = \mathbf{x}^T \mathbf{A} \mathbf{x} + \mathbf{b}^T \mathbf{x} \quad (95)$$

$$\nabla_{\mathbf{x}} f = \frac{\partial f}{\partial \mathbf{x}} = (\mathbf{A} + \mathbf{A}^T) \mathbf{x} + \mathbf{b} \quad (96)$$

$$\frac{\partial^2 f}{\partial \mathbf{x} \partial \mathbf{x}^T} = \mathbf{A} + \mathbf{A}^T \quad (97)$$

### 2.5 迹的导数

假设 F(\mathbf{X}) 是 \mathbf{X} 的每个元素的可微函数。那么有

$$\frac{\partial \operatorname{Tr}(F(\mathbf{X}))}{\partial \mathbf{X}} = f(\mathbf{X})^T \quad (98)$$

其中 f(\cdot) 是 F(\cdot) 的标量导数。

#### 2.5.1 一阶

$$\frac{\partial}{\partial \mathbf{X}} \operatorname{Tr}(\mathbf{X}) = \mathbf{I} \quad (99)$$

$$\frac{\partial}{\partial \mathbf{X}} \operatorname{Tr}(\mathbf{X} \mathbf{A}) = \mathbf{A}^T \quad (100)$$

$$\frac{\partial}{\partial \mathbf{X}} \operatorname{Tr}(\mathbf{A} \mathbf{X} \mathbf{B}) = \mathbf{A}^T \mathbf{B}^T \quad (101)$$

$$\frac{\partial}{\partial \mathbf{X}} \operatorname{Tr}(\mathbf{A} \mathbf{X}^T \mathbf{B}) = \mathbf{B} \mathbf{A} \quad (102)$$

$$\frac{\partial}{\partial \mathbf{X}} \operatorname{Tr}(\mathbf{X}^T \mathbf{A}) = \mathbf{A} \quad (103)$$

$$\frac{\partial}{\partial \mathbf{X}} \operatorname{Tr}(\mathbf{A} \mathbf{X}^T) = \mathbf{A} \quad (104)$$

$$\frac{\partial}{\partial \mathbf{X}} \operatorname{Tr}(\mathbf{A} \otimes \mathbf{X}) = \operatorname{Tr}(\mathbf{A}) \mathbf{I} \quad (105)$$

#### 2.5.2 二阶

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{X}^2)=2\mathbf{X}^T \tag{106}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{X}^2\mathbf{B})=(\mathbf{XB}+\mathbf{BX})^T \tag{107}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{X}^T\mathbf{BX})=\mathbf{BX}+\mathbf{B}^T\mathbf{X} \tag{108}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{BXX}^T)=\mathbf{BX}+\mathbf{B}^T\mathbf{X} \tag{109}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{XX}^T\mathbf{B})=\mathbf{BX}+\mathbf{B}^T\mathbf{X} \tag{110}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{XBX}^T)=\mathbf{XB}^T+\mathbf{XB} \tag{111}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{BX}^T\mathbf{X})=\mathbf{XB}^T+\mathbf{XB} \tag{112}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{X}^T\mathbf{XB})=\mathbf{XB}^T+\mathbf{XB} \tag{113}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{AXBX})=\mathbf{A}^T\mathbf{X}^T\mathbf{B}^T+\mathbf{B}^T\mathbf{X}^T\mathbf{A}^T \tag{114}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{X}^T\mathbf{X})=\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{XX}^T)=2\mathbf{X} \tag{115}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{B}^T\mathbf{X}^T\mathbf{CXB})=\mathbf{C}^T\mathbf{XBB}^T+\mathbf{CXBB}^T \tag{116}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}\left[\mathbf{X}^T\mathbf{BXC}\right]=\mathbf{BXC}+\mathbf{B}^T\mathbf{XC}^T \tag{117}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{AXBX}^T\mathbf{C})=\mathbf{A}^T\mathbf{C}^T\mathbf{XB}^T+\mathbf{CAXB} \tag{118}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}\left[(\mathbf{AXB}+\mathbf{C})(\mathbf{AXB}+\mathbf{C})^T\right]=2\mathbf{A}^T(\mathbf{AXB}+\mathbf{C})\mathbf{B}^T \tag{119}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{X}\otimes\mathbf{X})=\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{X})\mathrm{Tr}(\mathbf{X})=2\mathrm{Tr}(\mathbf{X})\mathbf{I} \tag{120}$$

见[7]。

#### 2.5.3 高阶

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{X}^k)=k(\mathbf{X}^{k-1})^T \tag{121}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}(\mathbf{AX}^k)=\sum_{r=0}^{k-1}(\mathbf{X}^r\mathbf{AX}^{k-r-1})^T \tag{122}$$

$$\frac{\partial}{\partial\mathbf{X}}\mathrm{Tr}\left[\mathbf{B}^T\mathbf{X}^T\mathbf{CXX}^T\mathbf{CXB}\right]=\mathbf{CXX}^T\mathbf{CXBB}^T+\mathbf{C}^T\mathbf{XBB}^T\mathbf{X}^T\mathbf{C}^T\mathbf{X}+\mathbf{CXBB}^T\mathbf{X}^T\mathbf{CX}+\mathbf{C}^T\mathbf{XX}^T\mathbf{C}^T\mathbf{XBB}^T \tag{123}$$

#### 2.5.4 其他

$$\frac{\partial}{\partial \mathbf{X}} \mathrm{Tr}(\mathbf{A}\mathbf{X}^{-1}\mathbf{B}) = -(\mathbf{X}^{-1}\mathbf{B}\mathbf{A}\mathbf{X}^{-1})^T = -\mathbf{X}^{-T}\mathbf{A}^T\mathbf{B}^T\mathbf{X}^{-T}$$

假设 B 和 C 是对称的，那么

$$\frac{\partial}{\partial \mathbf{X}} \mathrm{Tr}\left[(\mathbf{X}^T \mathbf{C}\mathbf{X})^{-1} \mathbf{A}\right]  = -(\mathbf{C}\mathbf{X}(\mathbf{X}^T\mathbf{C}\mathbf{X})^{-1})(\mathbf{A} + \mathbf{A}^T)(\mathbf{X}^T\mathbf{C}\mathbf{X})^{-1}$$

$$\frac{\partial}{\partial \mathbf{X}} \mathrm{Tr}\left[(\mathbf{X}^T\mathbf{C}\mathbf{X})^{-1}(\mathbf{X}^T\mathbf{B}\mathbf{X})\right] = -2\mathbf{C}\mathbf{X}(\mathbf{X}^T\mathbf{C}\mathbf{X})^{-1}\mathbf{X}^T\mathbf{B}\mathbf{X}(\mathbf{X}^T\mathbf{C}\mathbf{X})^{-1} + 2\mathbf{B}\mathbf{X}(\mathbf{X}^T\mathbf{C}\mathbf{X})^{-1}$$

$$\frac{\partial}{\partial \mathbf{X}} \mathrm{Tr}\left[(\mathbf{A} + \mathbf{X}^T\mathbf{C}\mathbf{X})^{-1}(\mathbf{X}^T\mathbf{B}\mathbf{X})\right] = -2\mathbf{C}\mathbf{X}(\mathbf{A} + \mathbf{X}^T\mathbf{C}\mathbf{X})^{-1}\mathbf{X}^T\mathbf{B}\mathbf{X}(\mathbf{A} + \mathbf{X}^T\mathbf{C}\mathbf{X})^{-1} + 2\mathbf{B}\mathbf{X}(\mathbf{A} + \mathbf{X}^T\mathbf{C}\mathbf{X})^{-1}$$

见[7]。

$$\frac{\partial \mathrm{Tr}(\sin(\mathbf{X}))}{\partial \mathbf{X}} = \cos(\mathbf{X})^T$$

### 2.6 向量范数的导数

#### 2.6.1 二范数

$$\frac{\partial}{\partial \mathbf{x}} \|\mathbf{x} - \mathbf{a}\|_2 = \frac{\mathbf{x} - \mathbf{a}}{\|\mathbf{x} - \mathbf{a}\|_2}$$

$$\frac{\partial}{\partial \mathbf{x}} \frac{\mathbf{x} - \mathbf{a}}{\|\mathbf{x} - \mathbf{a}\|_2} = \frac{\mathbf{I}}{\|\mathbf{x} - \mathbf{a}\|_2} - \frac{(\mathbf{x} - \mathbf{a})(\mathbf{x} - \mathbf{a})^T}{\|\mathbf{x} - \mathbf{a}\|_2^3}$$

$$\frac{\partial \|\mathbf{x}\|_2^2}{\partial \mathbf{x}} = \frac{\partial \|\mathbf{x}^T\mathbf{x}\|_2}{\partial \mathbf{x}} = 2\mathbf{x}$$

### 2.7 矩阵范数的导数

有关矩阵范数的更多信息，请参阅第10.4节。

#### 2.7.1 弗罗贝尼乌斯范数

$$\frac{\partial}{\partial \mathbf{X}} \|\mathbf{X}\|_{\mathrm{F}}^2 = \frac{\partial}{\partial \mathbf{X}} \mathrm{Tr}(\mathbf{X}\mathbf{X}^{H}) = 2\mathbf{X}$$

参见（248）。请注意，这也是方程119中结果的特殊情况。

### 2.8 结构化矩阵的导数

假设矩阵 A 具有某种结构，即对称的，Toeplitz的等等。
在这种情况下，前一节的导数通常不适用。
相反，考虑以下关于标量函数 \(f(\mathbf{A})\)

$$\frac{df}{dA_{ij}} = \sum_{kl} \frac{\partial f}{\partial A_{kl}} \frac{\partial A_{kl}}{\partial A_{ij}} = \mathrm{Tr}\left[\left[\frac{\partial f}{\partial \mathbf{A}}\right]^T \frac{\partial \mathbf{A}}{\partial A_{ij}}\right]$$

本文档中，关于自身的矩阵的矩阵差异被称为 A 的结构矩阵，并且简单地定义为

$$\frac{\partial \mathbf{A}}{\partial A_{ij}} = \mathbf{S}^{ij} \quad (134)$$

如果 A 没有特殊结构，我们只需简单地将 \(\mathbf{S}^{ij} = \mathbf{J}^{ij}\)，也就是说，结构矩阵就是单个元素的矩阵。许多结构都可以用单个元素矩阵表示，更多结构矩阵的示例请参见第9.7.6节。

#### 2.8.1 链式法则

有时候目标是找到另一个矩阵的函数的导数。设 \(\mathbf{U} = f(\mathbf{X})\)，目标是找到函数\(g(\mathbf{U})\)相对于 \(\mathbf{X}\)的导数：\(\partial g(\mathbf{U})\)

$$\frac{\partial g(f(\mathbf{X}))}{\partial \mathbf{X}} \quad (135)$$

然后链式法则可以写成以下形式：

$$\frac{\partial g(\mathbf{U})}{\partial \mathbf{X}} = \frac{\partial g(\mathbf{U})}{\partial x_{ij}} = \sum_{k=1}^{M} \sum_{l=1}^{N} \frac{\partial g(\mathbf{U})}{\partial u_{kl}} \frac{\partial u_{kl}}{\partial x_{ij}} \quad (136)$$

使用矩阵符号，可以写成：

$$\frac{\partial g(\mathbf{U})}{\partial X_{ij}} = \mathrm{Tr}\left[ \left( \frac{\partial g(\mathbf{U})}{\partial \mathbf{U}} \right)^T \frac{\partial \mathbf{U}}{\partial X_{ij}} \right] \quad (137)$$

#### 2.8.2 对称

如果 \(\mathbf{A}\) 是对称的，那么 \(\mathbf{S}^{ij} = \mathbf{J}^{ij} + \mathbf{J}^{ji} - \mathbf{J}^{ij}\mathbf{J}^{ij}\)，因此

$$\frac{df}{d\mathbf{A}} = \left[ \frac{\partial f}{\partial \mathbf{A}} \right] + \left[ \frac{\partial f}{\partial \mathbf{A}} \right]^T - \mathrm{diag}\left[ \frac{\partial f}{\partial \mathbf{A}} \right] \quad (138)$$

也就是说，例如 ([5])：

$$\frac{\partial \mathrm{Tr}(\mathbf{A}\mathbf{X})}{\partial \mathbf{X}} = \mathbf{A} + \mathbf{A}^T - (\mathbf{A} \circ \mathbf{I}), \text{ 参见 } (14) \quad (139)$$

$$\frac{\partial \mathrm{det}(\mathbf{X})}{\partial \mathbf{X}} = \mathrm{det}(\mathbf{X})(2\mathbf{X}^{-1} - (\mathbf{X}^{-1} \circ \mathbf{I})) \quad (140)$$

$$\frac{\partial \ln \mathrm{det}(\mathbf{X})}{\partial \mathbf{X}} = 2\mathbf{X}^{-1} - (\mathbf{X}^{-1} \circ \mathbf{I}) \quad (141)$$

#### 2.8.3 对角

如果 \(\mathbf{X}\) 是对角的，那么 ([19])：

$$\frac{\partial \mathrm{Tr}(\mathbf{A}\mathbf{X})}{\partial \mathbf{X}} = \mathbf{A} \circ \mathbf{I} \quad (142)$$

#### 2.8.4 Toeplitz

就像对称矩阵和对角矩阵一样，Toeplitz矩阵也具有特殊的结构，在对具有Toeplitz结构的矩阵进行导数时需要考虑这一点。

$$\frac{\partial \text{Tr}(\mathbf{AT})}{\partial \mathbf{T}} = \frac{\partial \text{Tr}(\mathbf{TA})}{\partial \mathbf{T}} = \begin{bmatrix} \text{Tr}(\mathbf{A}) & \text{Tr}([\mathbf{A}^T]_{n1}) & \text{Tr}([[\mathbf{A}^T]_{1n}]_{n-1,2}) & \cdots & A_{n1} \\ \text{Tr}([\mathbf{A}^T]_{1n}) & \text{Tr}(\mathbf{A}) & & \ddots & \vdots \\ \text{Tr}([[\mathbf{A}^T]_{1n}]_{2,n-1}) & & \ddots & & \text{Tr}([[\mathbf{A}^T]_{1n}]_{n-1,2}) \\ \vdots & & & \ddots & \text{Tr}([\mathbf{A}^T]_{n1}) \\ A_{1n} & \cdots & \text{Tr}([[\mathbf{A}^T]_{1n}]_{2,n-1}) & \text{Tr}([\mathbf{A}^T]_{1n}) & \text{Tr}(\mathbf{A}) \end{bmatrix} \equiv \alpha(\mathbf{A}) \quad (143)$$

正如可以看到的，导数 \(\alpha(\mathbf{A})\) 也具有Toeplitz结构。对角线上的每个值是 A 中对角线上的所有值的和，主对角线旁边的对角线上的值等于 A^T 中主对角线旁边的对角线上的值的和。这个结果仅对无约束的Toeplitz矩阵有效。如果Toeplitz矩阵也是对称的，同样的导数得到

$$\frac{\partial \text{Tr}(\mathbf{AT})}{\partial \mathbf{T}} = \frac{\partial \text{Tr}(\mathbf{TA})}{\partial \mathbf{T}} = \alpha(\mathbf{A}) + \alpha(\mathbf{A})^T - \alpha(\mathbf{A}) \circ \mathbf{I} \quad (144)$$

## 3 逆矩阵

### 3.1 基本

#### 3.1.1 定义

矩阵 A 的逆矩阵 $A^{-1}$ 是指满足以下条件的矩阵 $\mathbf{A} \in \mathbb{C}^{n \times n}$：

$$\mathbf{A}\mathbf{A}^{-1}=\mathbf{A}^{-1}\mathbf{A}=\mathbf{I},\qquad (145)$$

其中 $\mathbf{I}$ 是 $n \times n$ 单位矩阵。如果 $A^{-1}$ 存在，则称 $A$ 为非奇异矩阵。否则，$A$ 被称为奇异矩阵（参见例如[12]）。

#### 3.1.2 余子式和伴随矩阵

矩阵 $\mathbf{A}$ 的子矩阵，记为 $[\mathbf{A}]_{ij}$，是通过删除 $\mathbf{A}$ 的第 $i$ 行和第 $j$ 列得到的一个 $(n - 1) \times (n - 1)$ 矩阵。矩阵的 $(i, j)$ 余子式定义为

$$\text{cof}(\mathbf{A}, i, j) = (-1)^{i+j} \det([\mathbf{A}]_{ij}),\qquad (146)$$

余子式矩阵可以由余子式创建

$$\text{cof}(\mathbf{A}) = \begin{bmatrix} \text{cof}(\mathbf{A}, 1, 1) & \cdots & \text{cof}(\mathbf{A}, 1, n) \\ \vdots & \text{cof}(\mathbf{A}, i, j) & \vdots \\ \text{cof}(\mathbf{A}, n, 1) & \cdots & \text{cof}(\mathbf{A}, n, n) \end{bmatrix},\qquad (147)$$

伴随矩阵是余子式矩阵的转置

$$\text{adj}(\mathbf{A}) = (\text{cof}(\mathbf{A}))^T,\qquad (148)$$

#### 3.1.3 行列式

矩阵 $\mathbf{A} \in \mathbb{C}^{n \times n}$ 的行列式定义如下（见[12]）

$$\begin{aligned} \det(\mathbf{A}) &= \sum_{j=1}^n (-1)^{j+1} A_{1j} \det([\mathbf{A}]_{1j}) \qquad (149) \\ &= \sum_{j=1}^n A_{1j} \text{cof}(\mathbf{A}, 1, j). \qquad (150) \end{aligned}$$

#### 3.1.4 构造

逆矩阵可以通过伴随矩阵构造

$$\mathbf{A}^{-1} = \frac{1}{\det(\mathbf{A})} \cdot \text{adj}(\mathbf{A})\qquad (151)$$

对于 $2 \times 2$ 矩阵的情况，请参见第1.3节。

#### 3.1.5 条件数

矩阵 $\mathbf{A}$ 的条件数是矩阵的最大奇异值与最小奇异值之比（参见第5.3节的奇异值）

$$c(\mathbf{A}) = \frac{d_+}{d_-} \qquad (152)$$

条件数可以用来衡量矩阵的奇异性。如果条件数很大，表示矩阵接近奇异。条件数也可以从矩阵范数估计。在这里

$$c(\mathbf{A}) = \|\mathbf{A}\| \cdot \|\mathbf{A}^{-1}\|, \qquad (153)$$

其中 $\| \cdot \|$ 是一种范数，例如1-范数，2-范数，$\infty$-范数或者Frobenius范数（详见第10.4节关于矩阵范数的更多内容）。矩阵 $\mathbf{A}$ 的2-范数等于 $\sqrt{(\max(\text{eig}(\mathbf{A}^H \mathbf{A})))}$ [12, p.57]。对于对称矩阵，这可以简化为 $\|\mathbf{A}\|_2 = \max(|\text{eig}(\mathbf{A})|)$ [12, p.394]。如果矩阵是对称且正定的，$\|\mathbf{A}\|_2 = \max(\text{eig}(\mathbf{A}))$。基于2-范数的条件数因此简化为

$$\|\mathbf{A}\|_2 \|\mathbf{A}^{-1}\|_2 = \max(\text{eig}(\mathbf{A})) \max(\text{eig}(\mathbf{A}^{-1})) = \frac{\max(\text{eig}(\mathbf{A}))}{\min(\text{eig}(\mathbf{A}))} \qquad (154)$$

### 3.2 精确关系

#### 3.2.1 基础

$$(\mathbf{AB})^{-1} = \mathbf{B}^{-1}\mathbf{A}^{-1} \qquad (155)$$

#### 3.2.2 伍德伯里恒等式

伍德伯里恒等式有很多变种。其中的一种可以在[12]中找到

$$(\mathbf{A} + \mathbf{CBC}^T)^{-1} = \mathbf{A}^{-1} - \mathbf{A}^{-1}\mathbf{C}(\mathbf{B}^{-1} + \mathbf{C}^T \mathbf{A}^{-1}\mathbf{C})^{-1}\mathbf{C}^T \mathbf{A}^{-1} \qquad (156)$$

$$(\mathbf{A} + \mathbf{UBV})^{-1} = \mathbf{A}^{-1} - \mathbf{A}^{-1}\mathbf{U}(\mathbf{B}^{-1} + \mathbf{VA}^{-1}\mathbf{U})^{-1}\mathbf{VA}^{-1} \qquad (157)$$

如果 $\mathbf{P}, \mathbf{R}$ 是正定的，那么（见[30]）

$$(\mathbf{P}^{-1} + \mathbf{B}^T \mathbf{R}^{-1} \mathbf{B})^{-1} \mathbf{B}^T \mathbf{R}^{-1} = \mathbf{P}\mathbf{B}^T(\mathbf{B}\mathbf{P}\mathbf{B}^T + \mathbf{R})^{-1} \qquad (158)$$

#### 3.2.3 凯拉斯变体

$$(\mathbf{A} + \mathbf{BC})^{-1} = \mathbf{A}^{-1} - \mathbf{A}^{-1}\mathbf{B}(\mathbf{I} + \mathbf{CA}^{-1}\mathbf{B})^{-1}\mathbf{CA}^{-1} \qquad (159)$$

参见[4, 第153页]。

#### 3.2.4 谢尔曼-莫里森

$$(\mathbf{A} + \mathbf{bc}^T)^{-1} = \mathbf{A}^{-1} - \frac{\mathbf{A}^{-1}\mathbf{bc}^T \mathbf{A}^{-1}}{1 + \mathbf{c}^T \mathbf{A}^{-1}\mathbf{b}} \qquad (160)$$

#### 3.2.5 西尔尔恩恒等式集合

以下一组恒等式可在[25, 第151页]中找到，

```
$(\mathbf{I}+\mathbf{A}^{-1})^{-1} = \mathbf{A}(\mathbf{A}+\mathbf{I})^{-1} \qquad\qquad\qquad\qquad\qquad (161)$
$(\mathbf{A}+\mathbf{B}\mathbf{B}^T)^{-1}\mathbf{B} = \mathbf{A}^{-1}\mathbf{B}(\mathbf{I}+\mathbf{B}^T\mathbf{A}^{-1}\mathbf{B})^{-1} \qquad\qquad (162)$
$(\mathbf{A}^{-1}+\mathbf{B}^{-1})^{-1} = \mathbf{A}(\mathbf{A}+\mathbf{B})^{-1}\mathbf{B}=\mathbf{B}(\mathbf{A}+\mathbf{B})^{-1}\mathbf{A} \quad (163)$
$\mathbf{A} - \mathbf{A}(\mathbf{A}+\mathbf{B})^{-1}\mathbf{A} = \mathbf{B} - \mathbf{B}(\mathbf{A}+\mathbf{B})^{-1}\mathbf{B} \qquad\qquad\quad (164)$
$\mathbf{A}^{-1} + \mathbf{B}^{-1} = \mathbf{A}^{-1}(\mathbf{A}+\mathbf{B})\mathbf{B}^{-1} \qquad\qquad\qquad\qquad\quad (165)$
$(\mathbf{I}+\mathbf{A}\mathbf{B})^{-1} = \mathbf{I} - \mathbf{A}(\mathbf{I}+\mathbf{B}\mathbf{A})^{-1}\mathbf{B} \qquad\qquad\qquad\qquad (166)$
$(\mathbf{I}+\mathbf{A}\mathbf{B})^{-1}\mathbf{A} = \mathbf{A}(\mathbf{I}+\mathbf{B}\mathbf{A})^{-1} \qquad\qquad\qquad\qquad\qquad (167)$
```

#### 3.2.6 内积逆的秩-1更新

记 $\mathbf{A} = (\mathbf{X}^T\mathbf{X})^{-1}$ 并且 $\mathbf{X}$ 被扩展以包括一个新的列向量在末尾 $\tilde{\mathbf{X}} = [\mathbf{X} \quad \mathbf{v}]$。然后 [34]

```
$(\tilde{\mathbf{X}}^T \tilde{\mathbf{X}})^{-1} = \left[\begin{array}{cc} \mathbf{A} + \dfrac{\mathbf{A}\mathbf{X}^T\mathbf{v}\mathbf{v}^T\mathbf{X}\mathbf{A}^T}{\mathbf{v}^T\mathbf{v}-\mathbf{v}^T\mathbf{X}\mathbf{A}\mathbf{X}^T\mathbf{v}} & \dfrac{-\mathbf{A}\mathbf{X}^T\mathbf{v}}{\mathbf{v}^T\mathbf{v}-\mathbf{v}^T\mathbf{X}\mathbf{A}\mathbf{X}^T\mathbf{v}} \\ \dfrac{-\mathbf{v}^T\mathbf{X}\mathbf{A}^T}{\mathbf{v}^T\mathbf{v}-\mathbf{v}^T\mathbf{X}\mathbf{A}\mathbf{X}^T\mathbf{v}} & \dfrac{1}{\mathbf{v}^T\mathbf{v}-\mathbf{v}^T\mathbf{X}\mathbf{A}\mathbf{X}^T\mathbf{v}} \end{array}\right]$
```

#### 3.2.7 Moore-Penrose逆的秩-1更新

下面是实值矩阵的Moore-Penrose伪逆的秩-1更新，证明可以在[18]中找到。矩阵 $\mathbf{G}$ 定义如下:

```
$(\mathbf{A} + \mathbf{c}\mathbf{d}^T)^+ = \mathbf{A}^+ + \mathbf{G} \qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad (168)$
```

使用以下符号

```
$\beta \quad = \quad 1 + \mathbf{d}^T\mathbf{A}^+\mathbf{c} \qquad\qquad\qquad\qquad\qquad\qquad\qquad (169)$
$\mathbf{v} \quad = \quad \mathbf{A}^+\mathbf{c} \qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad (170)$
$\mathbf{n} \quad = \quad (\mathbf{A}^+)^T\mathbf{d} \qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\quad (171)$
$\mathbf{w} \quad = \quad (\mathbf{I}-\mathbf{A}\mathbf{A}^+)\mathbf{c} \qquad\qquad\qquad\qquad\qquad\qquad\qquad (172)$
$\mathbf{m} \quad = \quad (\mathbf{I}-\mathbf{A}^+\mathbf{A})^T\mathbf{d} \qquad\qquad\qquad\qquad\qquad\qquad\quad (173)$
```

解决方案分为六种不同情况，取决于实体 $\|\mathbf{w}\|$, $\|\mathbf{m}\|$, 和 $\beta$。请注意，对于任何 (列) 向量 $\mathbf{v}$, 有 $\mathbf{v}^+ = \mathbf{v}^T(\mathbf{v}^T\mathbf{v})^{-1} = \dfrac{\mathbf{v}^T}{\|\mathbf{v}\|^2}$。解决方案是:

- 第1种情况：如果 $\|\mathbf{w}\| \neq 0$ 和 $\|\mathbf{m}\| \neq 0$。那么

```
$\mathbf{G} \quad = \quad -\mathbf{v}\mathbf{w}^+ - (\mathbf{m}^+)^T\mathbf{n}^T + \beta(\mathbf{m}^+)^T\mathbf{w}^+ \qquad\qquad\qquad\qquad (174)$
$\quad \ = \quad -\dfrac{1}{\|\mathbf{w}\|^2}\mathbf{v}\mathbf{w}^T - \dfrac{1}{\|\mathbf{m}\|^2}\mathbf{m}\mathbf{n}^T + \dfrac{\beta}{\|\mathbf{m}\|^2\|\mathbf{w}\|^2}\mathbf{m}\mathbf{w}^T \qquad\quad (175)$
```

- 第2个案例中的第6个情况：如果 $\|\mathbf{w}\| = 0$ 且 $\|\mathbf{m}\| \neq 0$ 且 $\beta = 0$。那么

```
$\mathbf{G} \quad = \quad -\mathbf{v}\mathbf{v}^+\mathbf{A}^+ - (\mathbf{m}^+)^T\mathbf{n}^T \qquad\qquad\qquad\qquad\qquad\qquad (176)$
$\quad \ = \quad -\dfrac{1}{\|\mathbf{v}\|^2}\mathbf{v}\mathbf{v}^T\mathbf{A}^+ - \dfrac{1}{\|\mathbf{m}\|^2}\mathbf{m}\mathbf{n}^T \qquad\qquad\qquad\qquad\qquad (177)$
```

- 第3个案例中的第6个情况：如果 $\|\mathbf{w}\| = 0$ 且 $\beta = 0$。那么

```
$$\mathbf{G} = \frac{1}{\beta} \mathbf{m} \mathbf{v}^{T} \mathbf{A}^{+} - \frac{\beta}{\|\mathbf{v}\|^{2}\|\mathbf{m}\|^{2} + |\beta|^{2}} \left( \frac{\|\mathbf{v}\|^{2}}{\beta} \mathbf{m} + \mathbf{v} \right) \left( \frac{\|\mathbf{m}\|^{2}}{\beta} (\mathbf{A}^{+})^{T} \mathbf{v} + \mathbf{n} \right)^{T}$$ (178)
```

- 第4个案例中的第6个情况：如果 $\|\mathbf{w}\| \neq 0$ 且 $\|\mathbf{m}\| = 0$ 且 $\beta = 0$。那么

```
$$\mathbf{G} = -\mathbf{A}^{+} \mathbf{n} \mathbf{n}^{+} - \mathbf{v} \mathbf{w}^{+}$$ (179)
$$= -\frac{1}{\|\mathbf{n}\|^{2}} \mathbf{A}^{+} \mathbf{n} \mathbf{n}^{T} - \frac{1}{\|\mathbf{w}\|^{2}} \mathbf{v} \mathbf{w}^{T}$$ (180)
```

- 第5个案例：如果 $\|\mathbf{m}\| = 0$ 且 $\beta = 0$。那么

```
$$\mathbf{G} = \frac{1}{\beta} \mathbf{A}^{+} \mathbf{n} \mathbf{w}^{T} - \frac{\beta}{\|\mathbf{n}\|^{2}\|\mathbf{w}\|^{2} + |\beta|^{2}} \left( \frac{\|\mathbf{w}\|^{2}}{\beta} \mathbf{A}^{+} \mathbf{n} + \mathbf{v} \right) \left( \frac{\|\mathbf{n}\|^{2}}{\beta} \mathbf{w} + \mathbf{n} \right)^{T}$$ (181)
```

- 第6个案例：如果 $\|\mathbf{w}\| = 0$ 且 $\|\mathbf{m}\| = 0$ 且 $\beta = 0$。那么

```
$$\mathbf{G} = -\mathbf{v} \mathbf{v}^{+} \mathbf{A}^{+} - \mathbf{A}^{+} \mathbf{n} \mathbf{n}^{+} + \mathbf{v}^{+} \mathbf{A}^{+} \mathbf{n} \mathbf{v} \mathbf{n}^{+}$$ (182)
$$= -\frac{1}{\|\mathbf{v}\|^{2}} \mathbf{v} \mathbf{v}^{T} \mathbf{A}^{+} - \frac{1}{\|\mathbf{n}\|^{2}} \mathbf{A}^{+} \mathbf{n} \mathbf{n}^{T} + \frac{\mathbf{v}^{T} \mathbf{A}^{+} \mathbf{n}}{\|\mathbf{v}\|^{2}\|\mathbf{n}\|^{2}} \mathbf{v} \mathbf{n}^{T}$$ (183)
```

### 3.3 对逆矩阵的影响

如果 $(\mathbf{A} + \mathbf{B})^{-1} = \mathbf{A}^{-1} + \mathbf{B}^{-1}$，那么 $\mathbf{A} \mathbf{B}^{-1} \mathbf{A} = \mathbf{B} \mathbf{A}^{-1} \mathbf{B} \qquad (184)$

参见[25]。

#### 3.3.1 正定恒等式

假设 $\mathbf{P}$，$\mathbf{R}$ 为正定且可逆的，那么

```
$$(\mathbf{P}^{-1} + \mathbf{B}^{T} \mathbf{R}^{-1} \mathbf{B})^{-1} \mathbf{B}^{T} \mathbf{R}^{-1} = \mathbf{P} \mathbf{B}^{T} (\mathbf{B} \mathbf{P} \mathbf{B}^{T} + \mathbf{R})^{-1}$$ (185)
```

参见[30]。

### 3.4 近似

下面的恒等式被称为矩阵的Neuman级数，当 $|\lambda_i| < 1$ 对于所有特征值 $\lambda_i$ 时成立

```
$$(\mathbf{I} - \mathbf{A})^{-1} = \sum_{n=0}^{\infty} \mathbf{A}^{n}$$ (186)
```

等价于

```
$$(\mathbf{I} + \mathbf{A})^{-1} = \sum_{n=0}^{\infty} (-1)^{n} \mathbf{A}^{n}$$ (187)
```

当所有特征值 $\lambda_i$ 的绝对值都小于1时，对于 $n \rightarrow \infty$，有 $\mathbf{A}^{n} \rightarrow 0$，并且以下近似成立

```
$$(\mathbf{I} - \mathbf{A})^{-1} \cong \mathbf{I} + \mathbf{A} + \mathbf{A}^{2}$$ (188)
$$(\mathbf{I} + \mathbf{A})^{-1} \cong \mathbf{I} - \mathbf{A} + \mathbf{A}^{2}$$ (189)
```以下近似来自于[22]，在 A 大且对称时成立
$$
A - A(I + A)^{-1} A \cong I - A^{-1} \tag{190}
$$
如果 \sigma^{2} 相对于 Q 和 M 很小
$$
(Q + \sigma^{2} M)^{-1} \cong Q^{-1} - \sigma^{2} Q^{-1} M Q^{-1} \tag{191}
$$
证明:
$$
(Q + \sigma^{2} M)^{-1} = \tag{192}
$$
$$
(QQ^{-1}Q + \sigma^{2} M Q^{-1} Q)^{-1} = \tag{193}
$$
$$
((I + \sigma^{2} M Q^{-1}) Q)^{-1} = \tag{194}
$$
$$
Q^{-1} (I + \sigma^{2} M Q^{-1})^{-1} \tag{195}
$$
这可以用泰勒展开式重写:
$$
Q^{-1} (I + \sigma^{2} M Q^{-1})^{-1} = \tag{196}
$$
$$
Q^{-1} (I - \sigma^{2} M Q^{-1} + (\sigma^{2} M Q^{-1})^{2} - ...) \cong Q^{-1} - \sigma^{2} Q^{-1} M Q^{-1} \tag{197}
$$

### 3.5 广义逆矩阵

#### 3.5.1 定义
矩阵 A 的广义逆矩阵是任何满足 (见[26]) 的矩阵 A^{-}
$$
A A^{-} A = A \tag{198}
$$
A^{-} 不唯一。

### 3.6 伪逆矩阵

#### 3.6.1 定义
矩阵 A 的伪逆矩阵 (或摩尔-彭罗斯逆矩阵) 是满足的矩阵 A^{+}
- I \quad A A^{+} A = A
- II \quad A^{+} A A^{+} = A^{+}
- III \quad A A^{+} \text{ 对称}
- IV \quad A^{+} A \text{ 对称}

矩阵 A^{+} 是唯一的且总是存在的。请注意，在复数矩阵的情况下，对称条件被一个具有埃尔米特性质的条件所替代。

#### 3.6.2 属性
假设 \(\mathbf{A}^+\) 是 \(\mathbf{A}\) 的伪逆矩阵，则（见[3]中的一些性质）
-   $$\begin{aligned}
&(\mathbf{A}^+)^+ = \mathbf{A} \qquad\qquad\qquad\qquad\qquad\qquad\quad\ \ (199)\\
&(\mathbf{A}^T)^+ = (\mathbf{A}^+)^T \qquad\qquad\qquad\qquad\qquad\quad\ \ \ (200)\\
&(\mathbf{A}^H)^+ = (\mathbf{A}^+)^H \qquad\qquad\qquad\qquad\qquad\quad\ \ (201)\\
&(\mathbf{A}^*)^+ = (A^+)^* \qquad\qquad\qquad\qquad\qquad\quad\ \ (202)\\
&(\mathbf{A}^+\mathbf{A})\mathbf{A}^H = \mathbf{A}^H \qquad\qquad\qquad\qquad\qquad\qquad\ \ (203)\\
&(\mathbf{A}^+\mathbf{A})\mathbf{A}^T = \mathbf{A}^T \qquad\qquad\qquad\qquad\qquad\qquad\ \ (204)\\
&(c\mathbf{A})^+ = (1/c)\mathbf{A}^+ \qquad\qquad\qquad\qquad\qquad\quad\ \ (205)\\
&\mathbf{A}^+ = (\mathbf{A}^T\mathbf{A})^+\mathbf{A}^T \qquad\qquad\qquad\qquad\qquad\qquad\ \ (206)\\
&\mathbf{A}^+ = \mathbf{A}^T(\mathbf{A}\mathbf{A}^T)^+ \qquad\qquad\qquad\qquad\qquad\qquad\ \ (207)\\
&(\mathbf{A}^T\mathbf{A})^+ = \mathbf{A}^+(\mathbf{A}^T)^+ \qquad\qquad\qquad\qquad\qquad\quad\ \ (208)\\
&(\mathbf{A}\mathbf{A}^T)^+ = (\mathbf{A}^T)^+\mathbf{A}^+ \qquad\qquad\qquad\qquad\qquad\quad\ \ (209)\\
&\mathbf{A}^+ = (\mathbf{A}^H\mathbf{A})^+\mathbf{A}^H \qquad\qquad\qquad\qquad\qquad\qquad\ \ (210)\\
&\mathbf{A}^+ = \mathbf{A}^H(\mathbf{A}\mathbf{A}^H)^+ \qquad\qquad\qquad\qquad\qquad\qquad\ \ (211)\\
&(\mathbf{A}^H\mathbf{A})^+ = \mathbf{A}^+(\mathbf{A}^H)^+ \qquad\qquad\qquad\qquad\qquad\quad\ \ (212)\\
&(\mathbf{A}\mathbf{A}^H)^+ = (\mathbf{A}^H)^+\mathbf{A}^+ \qquad\qquad\qquad\qquad\qquad\quad\ \ (213)\\
&(\mathbf{AB})^+ = (\mathbf{A}^+\mathbf{AB})^+(\mathbf{ABB}^+)^+ \qquad\qquad\qquad\ \ (214)\\
&f(\mathbf{A}^H\mathbf{A}) - f(0)\mathbf{I} = \mathbf{A}^+[f(\mathbf{A}\mathbf{A}^H) - f(0)\mathbf{I}]\mathbf{A} \quad\ \ (215)\\
&f(\mathbf{A}\mathbf{A}^H) - f(0)\mathbf{I} = \mathbf{A}[f(\mathbf{A}^H\mathbf{A}) - f(0)\mathbf{I}]\mathbf{A}^+ \quad\ \ (216)
\end{aligned}$$
其中 \(\mathbf{A} \in \mathbb{C}^{n \times m}\)。

假设 \(\mathbf{A}\) 具有满秩，则
-   $$\begin{aligned}
&(\mathbf{AA}^+)(\mathbf{AA}^+) = \mathbf{AA}^+ \qquad\qquad\qquad\qquad\qquad\qquad\ \ (217)\\
&(\mathbf{A}^+\mathbf{A})(\mathbf{A}^+\mathbf{A}) = \mathbf{A}^+\mathbf{A} \qquad\qquad\qquad\qquad\qquad\quad\ \ (218)\\
&\text{Tr}(\mathbf{AA}^+) = \text{rank}(\mathbf{AA}^+) \quad \text{(见[26])} \qquad\qquad\qquad\ \ (219)\\
&\text{Tr}(\mathbf{A}^+\mathbf{A}) = \text{rank}(\mathbf{A}^+\mathbf{A}) \quad \text{(见[26])} \qquad\qquad\qquad\ \ (220)
\end{aligned}$$

对于两个矩阵，有
-   $$\begin{aligned}
&(\mathbf{AB})^+ = (\mathbf{A}^+\mathbf{AB})^+(\mathbf{ABB}^+)^+ \qquad\qquad\qquad\ \ (221)\\
&(\mathbf{A} \otimes \mathbf{B})^+ = \mathbf{A}^+ \otimes \mathbf{B}^+ \qquad\qquad\qquad\qquad\ \ (222)
\end{aligned}$$

#### 3.6.3 构造
假设 \(\mathbf{A}\) 具有满秩，则

| 矩阵 A 类型 | 尺寸 | 秩条件 | 伪逆 A⁺ |
| :--- | :--- | :--- | :--- |
| \(\mathbf{A}\) | \(n \times n\) 方阵 | \(\text{rank}(\mathbf{A}) = n\) | \(\Rightarrow\) \(\mathbf{A}^+ = \mathbf{A}^{-1}\) |
| \(\mathbf{A}\) | \(n \times m\) 宽 | \(\text{rank}(\mathbf{A}) = n\) | \(\Rightarrow\) \(\mathbf{A}^+ = \mathbf{A}^T(\mathbf{AA}^T)^{-1}\) |
| \(\mathbf{A}\) | \(n \times m\) 高 | \(\text{rank}(\mathbf{A}) = m\) | \(\Rightarrow\) \(\mathbf{A}^+ = (\mathbf{A}^T\mathbf{A})^{-1}\mathbf{A}^T\) |

谓的“宽版本”也被称为右逆，而“高版本”被称为左逆。

### 3.6 伪逆矩阵
假设 A没有满秩，即 A是 n × m的矩阵，且rank(A)=r <min(n, m)。伪逆矩阵 A⁺可以通过奇异值分解 A = UDVᵀ构造，即
$$
A^+ = V_r D_r^{-1} U_r^T \quad (223)
$$
其中 U_r、 D_r和 V_r是删除了退化行和列的矩阵。另一种方式是：总是存在两个满秩矩阵 C n × r和 D r × m，使得 A = CD。利用这些矩阵，有以下关系成立
$$
A^+ = D^T (DD^T)^{-1} (C^T C)^{-1} C^T \quad (224)
$$
> 参见[3]。

## 4 复数矩阵
复数标量积 r = pq可以写成
$$
\begin{bmatrix} \Re r \\ \Im r \end{bmatrix} = \begin{bmatrix} \Re p & -\Im p \\ \Im p & \Re p \end{bmatrix} \begin{bmatrix} \Re q \\ \Im q \end{bmatrix}
$$

### 4.1 复数导数
为了对复数z进行表达式 f( z ) 的微分，需要满足柯西-黎曼方程组（[7]）：
$$
\frac{df(z)}{dz} = \frac{\partial \Re(f(z))}{\partial \Re z} + i \frac{\partial \Im(f(z))}{\partial \Re z}
$$
和
$$
\frac{df(z)}{dz} = -i \frac{\partial \Re(f(z))}{\partial \Im z} + \frac{\partial \Im(f(z))}{\partial \Im z}
$$
或者更简洁地表示为：
$$
\frac{\partial f(z)}{\partial \Im z} = i \frac{\partial f(z)}{\partial \Re z}.
$$
满足区域R中点的柯西-黎曼方程的复函数被称为在该区域R中是解析的。一般来说，涉及复共轭或共轭转置的表达式不满足柯西-黎曼方程。为了避免这个问题，使用了更广义的复导数定义（[24]，[6]）：
-   广义复导数：
    $$\frac{df(z)}{dz} = \frac{1}{2}\left( \frac{\partial f(z)}{\partial \Re z} - i \frac{\partial f(z)}{\partial \Im z} \right).$$
-   共轭复导数：
    $$\frac{df(z)}{dz^*} = \frac{1}{2}\left( \frac{\partial f(z)}{\partial \Re z} + i \frac{\partial f(z)}{\partial \Im z} \right).$$

当 f 是解析函数时，广义复导数等于普通导数。对于非解析函数，如 f(z) = z*，导数等于零。当 f 是解析函数时，共轭复导数等于零。在推导复梯度时，例如[21]使用了共轭复导数。

注意：
$$
\frac{df(z)}{dz} = \frac{\partial f(z)}{\partial \Re z} + i \frac{\partial f(z)}{\partial \Im z}.
$$
-   复梯度向量：如果 f 是一个关于复向量 z 的实函数，那么复梯度向量由以下公式给出（[14, p. 798]）
    $$\nabla f(\mathbf{z}) = 2 \frac{df(\mathbf{z})}{d\mathbf{z}^*} = \frac{\partial f(\mathbf{z})}{\partial \Re \mathbf{z}} + i \frac{\partial f(\mathbf{z})}{\partial \Im \mathbf{z}}.$$
-   复梯度矩阵: 如果 $f$ 是一个关于复矩阵 $\mathbf{Z}$ 的实函数，那么复梯度矩阵由以下公式给出 ([2])
    $$
    \nabla f(\mathbf{Z}) = 2 \frac{df(\mathbf{Z})}{d\mathbf{Z}^*} = \frac{\partial f(\mathbf{Z})}{\partial \Re\mathbf{Z}} + i \frac{\partial f(\mathbf{Z})}{\partial \Im\mathbf{Z}}. \qquad (233)
    $$
这些表达式可用于梯度下降算法。

#### 4.1.1 复数的链式法则
当复数函数 $u=f(x)$ 是非解析的时候，链式法则会更加复杂。对于非解析函数，可以应用以下链式法则 ([7])
$$
\frac{\partial g}{\partial x} = \frac{\partial g}{\partial u} \frac{\partial u}{\partial x} + \frac{\partial g}{\partial u^*} \frac{\partial u^*}{\partial x} = \frac{\partial g}{\partial u} \frac{\partial u}{\partial x} + \left( \frac{\partial g^*}{\partial u} \right)^* \frac{\partial u^*}{\partial x}. \qquad (234)
$$
注意，如果函数是解析的，第二项将减少为零，函数将简化为常规的众所周知的链式法则。对于标量函数 $g(\mathbf{U})$ 的矩阵导数，链式法则可以写成以下形式:
$$
\frac{\partial g(\mathbf{U})}{\partial \mathbf{X}} = \frac{\mathrm{Tr}\left(\left(\frac{\partial g(\mathbf{U})}{\partial \mathbf{U}}\right)^T \partial \mathbf{U}\right)}{\partial \mathbf{X}} + \frac{\mathrm{Tr}\left(\left(\frac{\partial g(\mathbf{U})}{\partial \mathbf{U}^*}\right)^T \partial \mathbf{U}^*\right)}{\partial \mathbf{X}}. \qquad (235)
$$

#### 4.1.2 复数的迹导数
如果导数涉及复数，通常会涉及共轭转置。显示复数导数最有用的方法是分别显示对实部和虚部的导数。一个简单的例子是:
$$
\frac{\partial \mathrm{Tr}(\mathbf{X}^*)}{\partial \Re\mathbf{X}} = \frac{\partial \mathrm{Tr}(\mathbf{X}^H)}{\partial \Re\mathbf{X}} = \mathbf{I}. \qquad (236)
$$
$$
\frac{\partial \mathrm{Tr}(\mathbf{X}^*)}{\partial \Im\mathbf{X}} = i \frac{\partial \mathrm{Tr}(\mathbf{X}^H)}{\partial \Im\mathbf{X}} = \mathbf{I}. \qquad (237)
$$
由于这两个结果具有相同的符号，应使用共轭复数导数 (230)。
$$
\frac{\partial \mathrm{Tr}(\mathbf{X})}{\partial \Re\mathbf{X}} = \frac{\partial \mathrm{Tr}(\mathbf{X}^T)}{\partial \Re\mathbf{X}} = \mathbf{I}. \qquad (238)
$$
$$
\frac{\partial \mathrm{Tr}(\mathbf{X})}{\partial \Im\mathbf{X}} = i \frac{\partial \mathrm{Tr}(\mathbf{X}^T)}{\partial \Im\mathbf{X}} = -\mathbf{I}. \qquad (239)
$$
在这里，这两个结果具有不同的符号，应使用广义复数导数 (229)。因此，即使 $\mathbf{X}$ 是一个复数，也可以看出 (100) 成立。
$$
\frac{\partial \mathrm{Tr}(\mathbf{A}\mathbf{X}^H)}{\partial \Re\mathbf{X}} = \mathbf{A}. \qquad (240)
$$
$$
\frac{\partial \mathrm{Tr}(\mathbf{A}\mathbf{X}^H)}{\partial \Im\mathbf{X}} = \mathbf{A}. \qquad (241)
$$## 4.1.3 涉及行列式的复导数

这里提供一个计算示例。目标是找到关于 $X \in \mathbb{C}^{m \times n}$ 的 $\det(X^H A X)$ 的导数。通过对 $X$ 的实部和虚部进行求导，利用 (42) 和 (37)，可以计算出 $\det(X^H A X)$（详见附录 B.1.4）。

$$\frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \mathbf{X}} = \frac{1}{2} \left( \frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Re \mathbf{X}} - i \frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Im \mathbf{X}} \right) = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \left( (\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \mathbf{X}^H \mathbf{A} \right)^T \qquad (249)$$

和复共轭导数产生

$$\frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \mathbf{X}^*} = \frac{1}{2} \left( \frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Re \mathbf{X}} + i \frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Im \mathbf{X}} \right) = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \mathbf{A} \mathbf{X} (\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \qquad (250)$$

### 4.2 高阶和非线性导数

$$\frac{\partial}{\partial \mathbf{x}} \frac{(\mathbf{A} \mathbf{x})^H (\mathbf{A} \mathbf{x})}{(\mathbf{B} \mathbf{x})^H (\mathbf{B} \mathbf{x})} = \frac{\partial}{\partial \mathbf{x}} \frac{\mathbf{x}^H \mathbf{A}^H \mathbf{A} \mathbf{x}}{\mathbf{x}^H \mathbf{B}^H \mathbf{B} \mathbf{x}} \qquad (251)$$

$$= 2 \frac{\mathbf{A}^H \mathbf{A} \mathbf{x}}{\mathbf{x}^H \mathbf{B}^H \mathbf{B} \mathbf{x}} - 2 \frac{\mathbf{x}^H \mathbf{A}^H \mathbf{A} \mathbf{x} \mathbf{B}^H \mathbf{B} \mathbf{x}}{(\mathbf{x}^H \mathbf{B}^H \mathbf{B} \mathbf{x})^2} \qquad (252)$$

### 4.3 复数和的逆

给定实矩阵 $A, B$，找到复数和 $A + iB$ 的逆。形成辅助矩阵

$$ E = A + tB \quad (253) \\ F = B - tA, \quad (254) $$

并找到一个值为 $t$ 的 $E^{-1}$ 存在。然后

$$\begin{aligned}
(A + iB)^{-1} &= (1 - it)(E + iF)^{-1} \quad (255) \\
&= (1 - it)((E + FE^{-1}F)^{-1} - i(E + FE^{-1}F)^{-1}FE^{-1}) \quad (256) \\
&= (1 - it)(E + FE^{-1}F)^{-1}(I - iFE^{-1}) \quad (257) \\
&= (E + FE^{-1}F)^{-1}((I - tFE^{-1}) - i(tI + FE^{-1})) \quad (258) \\
&= (E + FE^{-1}F)^{-1}(I - tFE^{-1}) \\
&\quad -i(E + FE^{-1}F)^{-1}(tI + FE^{-1}) \quad (259)
\end{aligned}$$

## 5 解和分解

### 5.1 线性方程的解

#### 5.1.1 简单线性回归

假设我们有数据 $(x_n, y_n)$ for $n = 1, ..., N$ and are seeking the parameters $a, b \in \mathbb{R}$ such that $y_i \cong a x_i + b$。使用最小二乘误差函数，可以用以下符号表示最优的 $a, b$值

$$\mathbf{x} = (x_1, ..., x_N)^T \quad \mathbf{y} = (y_1, ..., y_N)^T \quad \mathbf{1} = (1, ..., 1)^T \in \mathbb{R}^{N \times 1}$$

和

$$R_{xx} = \mathbf{x}^T \mathbf{x} \quad R_{x1} = \mathbf{x}^T \mathbf{1} \quad R_{11} = \mathbf{1}^T \mathbf{1} \quad R_{yx} = \mathbf{y}^T \mathbf{x} \quad R_{y1} = \mathbf{y}^T \mathbf{1}$$

如

$$\begin{bmatrix} a \\ b \end{bmatrix} = \begin{bmatrix} R_{xx} & R_{x1} \\ R_{x1} & R_{11} \end{bmatrix}^{-1} \begin{bmatrix} R_{yx} \\ R_{y1} \end{bmatrix} \quad (260)$$

#### 5.1.2 线性系统中的存在性

假设 $\mathbf{A}$ 是 $n \times m$ 的，并考虑线性系统

$$\mathbf{A} \mathbf{x} = \mathbf{b} \quad (261)$$

构造增广矩阵 $\mathbf{B} = [\mathbf{A} \ \mathbf{b}]$，然后

| 条件 | 解 | × |
|------|-----|----|
| $\text{rank}(\mathbf{A}) = \text{rank}(\mathbf{B}) = m$ | 唯一解 | x |
| $\text{rank}(\mathbf{A}) = \text{rank}(\mathbf{B}) < m$ | 多个解 | × |
| $\text{rank}(\mathbf{A}) < \text{rank}(\mathbf{B})$ | 无解 | x |

#### 5.1.3 标准方阵

假设 $\mathbf{A}$ 是方阵且可逆，则

$$\mathbf{A} \mathbf{x} = \mathbf{b} \quad \Rightarrow \quad \mathbf{x} = \mathbf{A}^{-1} \mathbf{b} \quad (262)$$

#### 5.1.4 退化的方阵

假设 $\mathbf{A}$ 是一个 $n \times n$ 的矩阵，但是它的秩为 $r < n$。在这种情况下，方程组 $\mathbf{A} \mathbf{x} = \mathbf{b}$ 的解为

$$\mathbf{x} = \mathbf{A}^{+} \mathbf{b}$$

其中 $\mathbf{A}^{+}$ 是秩缺失矩阵的伪逆，根据第3.6.3节的描述构造。

#### 5.1.5 克莱姆法则

方程 $\mathbf{A} \mathbf{x} = \mathbf{b}, \tag{263}$ 其中 $\mathbf{A}$ 是方阵，如果 $\mathbf{x}$ 的第 $i$ 个元素可以表示为 $x_i = \frac{\det \mathbf{B}}{\det \mathbf{A}}, \tag{264}$ 其中 $\mathbf{B}$ 等于 $\mathbf{A}$，但是 $\mathbf{A}$ 的第 $i$ 列被 $\mathbf{b}$ 替换。

#### 5.1.6 过定的矩形方程组

假设 $\mathbf{A}$ 是一个 $n \times m$ 的矩阵，$n > m$（高矩阵），且 $\text{rank}(\mathbf{A}) = m$，那么方程组 $\mathbf{A} \mathbf{x} = \mathbf{b}$ 的 $\mathbf{x} = (\mathbf{A}^T \mathbf{A})^{-1} \mathbf{A}^T \mathbf{b} = \mathbf{A}^+ \mathbf{b} \tag{265}$ 也就是说如果存在解 $\mathbf{x}$ 的话！如果没有解，下面的内容可能会有用： $\mathbf{A} \mathbf{x} = \mathbf{b}$ $\Rightarrow \quad \mathbf{x}_{min} = \mathbf{A}^+ \mathbf{b} \tag{266}$ 现在，$\mathbf{x}_{min}$ 是向量 $\mathbf{x}$，它最小化了 $\|\mathbf{A} \mathbf{x} - \mathbf{b}\|^2$，也就是说，它是最“接近正确”的向量。矩阵 $\mathbf{A}^+$ 是 $\mathbf{A}$ 的伪逆矩阵。

> 参见[3]。

#### 5.1.7 欠定矩形

假设 $\mathbf{A}$ 是一个 $n \times m$ 的矩阵，且 $n < m$（“宽”），且 $\text{rank}(\mathbf{A}) = n$。 $\mathbf{A} \mathbf{x} = \mathbf{b} \quad \Rightarrow \quad \mathbf{x}_{min} = \mathbf{A}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{b} \tag{267}$ 该方程有很多解 $\mathbf{x}$。但是，$\mathbf{x}_{min}$ 是最小化了 $\|\mathbf{A} \mathbf{x} - \mathbf{b}\|^2$ 的解，也是具有最小范数 $\|\mathbf{x}\|^2$ 的解。对于矩阵版本也是一样的：假设 $\mathbf{A}$ 是一个 $n \times m$ 的矩阵，$\mathbf{X}$ 是一个 $m \times n$ 的矩阵，$\mathbf{B}$ 是一个 $n \times n$ 的矩阵，那么 $\mathbf{A} \mathbf{X} = \mathbf{B}$ $\Rightarrow \quad \mathbf{X}_{min} = \mathbf{A}^+ \mathbf{B} \tag{268}$ 方程有很多解 $\mathbf{X}$。但是 $\mathbf{X}_{min}$ 是最小化 $\|\mathbf{A} \mathbf{X} - \mathbf{B}\|^2$ 的解，也是具有最小范数 $\|\mathbf{X}\|^2$ 的解。

> 参见[3]。

类似但不同：假设 $\mathbf{A}$ 是方阵 $n \times n$，矩阵 $\mathbf{B}_0$，$\mathbf{B}_1$ 是 $n \times N$ 的矩阵，其中 $N > n$，那么如果 $\mathbf{B}_0$ 具有最大秩 $\mathbf{A} \mathbf{B}_0 = \mathbf{B}_1 \quad \Rightarrow \quad \mathbf{A}_{min} = \mathbf{B}_1 \mathbf{B}_0^T (\mathbf{B}_0 \mathbf{B}_0^T)^{-1} \tag{269}$ 其中 $\mathbf{A}_{min}$ 表示在最小二乘意义下最优的矩阵。一种解释是 $\mathbf{A}$ 是将 $\mathbf{B}_0$ 的列向量映射到 $\mathbf{B}_1$ 的列向量的线性近似。

#### 5.1.8 线性形式和零解

$\mathbf{A} \mathbf{x} = \mathbf{0}, \quad \text{对于所有的} \mathbf{x} \quad \Rightarrow \quad \mathbf{A} = \mathbf{0} \tag{270}$

#### 5.1.9 方阵形式和零

如果 $\mathbf{A}$ 是对称的，则 $\mathbf{x}^T \mathbf{A} \mathbf{x} = \mathbf{0}, \quad \forall \mathbf{x} \quad \Rightarrow \quad \mathbf{A} = \mathbf{0} \tag{271}$

#### 5.1.10 李亚普诺夫方程

$AX + XB = C \tag{272}$
$vec(X) = (I \otimes A + B^T \otimes I)^{-1} vec(C) \tag{273}$

有关克罗内克积和vec运算符的详细信息，请参见第10.2.1节和10.2.2节。

#### 5.1.11 封装求和

$\sum_n A_n X B_n = C \tag{274}$
$vec(X) = (\sum_n B_n^T \otimes A_n)^{-1} vec(C) \tag{275}$

有关克罗内克积和vec运算符的详细信息，请参见第10.2.1节和10.2.2节。

### 5.2 特征值和特征向量

#### 5.2.1 定义

特征向量 $v_i$ 和特征值 $\lambda_i$ 满足以下条件
$Av_i = \lambda_i v_i \tag{276}$

#### 5.2.2 分解

对于具有与维度相同数量的不同特征值的矩阵 $A$，以下等式成立，其中 $V$ 的列是特征向量，$(D)_{ij} = \delta_{ij}\lambda_i$，$AV = VD \tag{277}$

对于有缺陷的矩阵 $A$，即具有较少不同特征值的矩阵，以下分解称为Jordan规范形式，成立
$AV = VJ \tag{278}$

其中 $J$ 是一个块对角矩阵，块 $J_i = \lambda_i I + N$。矩阵 $J_i$ 的维度与相同特征值 $\lambda_i$ 的数量相等，$N$ 是一个大小相同的方阵，其超对角线上为1，其他位置为0。
对于所有矩阵 $A$，存在矩阵 $V$ 和 $R$ 使得
$AV = VR \quad \text{也成立} \tag{279}$
其中 $R$ 是上三角矩阵，其对角线上是特征值 $\lambda_i$。

#### 5.2.3 一般性质

假设 $A \in \mathbb{R}^{n \times m}$ 和 $B \in \mathbb{R}^{m \times n}$，则 $\text{eig}(AB) = \text{eig}(BA) \tag{280}$

$\text{rank}(A) = r \Rightarrow \text{最多有 } r \text{ 个非零特征值 } \lambda_i \tag{281}$

#### 5.2.4 对称性

假设 $A$ 是对称矩阵，则

$$
\begin{aligned}
\mathbf{V}\mathbf{V}^T &= \mathbf{I} \quad (\text{即 } \mathbf{V} \text{ 是正交矩阵}) \\
\lambda_i &\in \mathbb{R} \quad (\text{即特征值 } \lambda_i \text{ 是实数}) \\
\operatorname{Tr}(\mathbf{A}^p) &= \sum_i \lambda_i^p \\
\operatorname{eig}(\mathbf{I} + c\mathbf{A}) &= 1 + c\lambda_i \\
\operatorname{eig}(\mathbf{A} - c\mathbf{I}) &= \lambda_i - c \\
\operatorname{eig}(\mathbf{A}^{-1}) &= \lambda_i^{-1}
\end{aligned}
$$

对于一个对称的正定矩阵 $A$，

$\operatorname{eig}(\mathbf{A}^T\mathbf{A}) = \operatorname{eig}(\mathbf{A}\mathbf{A}^T) = \operatorname{eig}(\mathbf{A}) \circ \operatorname{eig}(\mathbf{A})$

#### 5.2.5 特征多项式

矩阵 $A$ 的特征多项式为

$$
\begin{aligned}
0 &= \det(\mathbf{A} - \lambda\mathbf{I}) \\
&= \lambda^n - g_1\lambda^{n-1} + g_2\lambda^{n-2} - ... + (-1)^n g_n
\end{aligned}
$$

注意，系数 $g_j$ 对于 $j=1, ..., n$ 在旋转下是不变的矩阵 $A$。因此，$g_j$ 是 $A$ 的所有子矩阵的行和列的行列式之和取 $j$ 行和列的情况下。也就是说，$g_1$ 是 $A$ 的迹，$g_2$ 是从 $A$ 中删除所有但两行和两列后可以形成的所有 $(n(n-1)/2)$ 个子矩阵的行列式之和，以此类推 – 参见[17]。

### 5.3 奇异值分解

任意 $n \times m$ 矩阵 $A$ 可以表示为

$\mathbf{A} = \mathbf{U}\mathbf{D}\mathbf{V}^T,$

其中

$$
\begin{aligned}
\mathbf{U} &= \text{矩阵 } \mathbf{A}\mathbf{A}^T \text{ 的特征向量，维度为 } n \times n \\
\mathbf{D} &= \sqrt{\operatorname{diag}(\operatorname{eig}(\mathbf{A}\mathbf{A}^T))} \quad n \times m \\
\mathbf{V} &= \text{矩阵 } \mathbf{A}^T\mathbf{A} \text{ 的特征向量，维度为 } m \times m
\end{aligned}
$$

#### 5.3.1 对称方阵分解为平方

假设 $A$ 为 $n \times n$ 的对称方阵。则

$[\mathbf{A}] = [\mathbf{V}] [\mathbf{D}] [\mathbf{V}^T],$

其中 $D$ 是 $A$ 的特征值构成的对角矩阵，$V$ 是正交矩阵，是 $A$ 的特征向量。

#### 5.3.2 方阵分解为平方

假设 $A \in \mathbb{R}^{n \times n}$。则

$[\mathbf{A}] = [\mathbf{V}] [\mathbf{D}] [\mathbf{U}^T],$## 5.3.3 方阵分解为矩形

假设 $\mathbf{V}_* \mathbf{D}_* \mathbf{U}_*^T = 0$，那么我们可以将 $\mathbf{A}$ 的奇异值分解展开为

$$\left[ \mathbf{A} \right] = \left[ \mathbf{V} \mid \mathbf{V}_* \right] \left[ \begin{array}{c|c} \mathbf{D} & \mathbf{0} \\ \hline \mathbf{0} & \mathbf{D}_* \end{array} \right] \left[ \begin{array}{c} \mathbf{U}^T \\ \hline \mathbf{U}_*^T \end{array} \right], \quad (295)$$

其中 $\mathbf{A}$ 的奇异值分解为 $\mathbf{A} = \mathbf{V} \mathbf{D} \mathbf{U}^T$。

#### 5.3.4 矩形分解 I

假设 $\mathbf{A}$ 是 $n \times m$ 的矩阵， $\mathbf{V}$ 是 $n \times n$ 的矩阵， $\mathbf{D}$ 是 $n \times n$ 的矩阵， $\mathbf{U}^T$ 是 $n \times m$，

$$\left[ \mathbf{A} \right] = \left[ \mathbf{V} \right] \left[ \mathbf{D} \right] \left[ \mathbf{U}^T \right], \quad (296)$$

其中 $\mathbf{D}$ 是对角线上的特征值的平方根 $\mathbf{A} \mathbf{A}^T$， $\mathbf{V}$ 是 $\mathbf{A} \mathbf{A}^T$ 的特征向量， $\mathbf{U}^T$ 是 $\mathbf{A}^T \mathbf{A}$ 的特征向量。

#### 5.3.5 矩形分解 II

假设 $\mathbf{A}$ 是 $n \times m$ 的矩阵， $\mathbf{V}$ 是 $n \times m$ 的矩阵， $\mathbf{D}$ 是 $m \times m$ 的矩阵， $\mathbf{U}^T$ 是 $m \times m$，

$$\left[ \mathbf{A} \right] = \left[ \mathbf{V} \right] \left[ \mathbf{D} \right] \left[ \mathbf{U}^T \right], \quad (297)$$

#### 5.3.6 矩形分解 III

假设 $\mathbf{A}$ 是 $n \times m$ 的矩阵， $\mathbf{V}$ 是 $n \times n$ 的矩阵， $\mathbf{D}$ 是 $n \times m$ 的矩阵， $\mathbf{U}^T$ 是 $m \times m$，

$$\left[ \mathbf{A} \right] = \left[ \mathbf{V} \right] \left[ \mathbf{D} \right] \left[ \mathbf{U}^T \right], \quad (298)$$

其中 $\mathbf{D}$ 是对角线上的特征值的平方根 $\mathbf{A} \mathbf{A}^T$， $\mathbf{V}$ 是 $\mathbf{A} \mathbf{A}^T$ 的特征向量， $\mathbf{U}^T$ 是 $\mathbf{A}^T \mathbf{A}$ 的特征向量。

### 5.4 三角分解

### 5.5 LU分解

假设 $\mathbf{A}$ 是一个具有非零主子式的方阵，则

$$\mathbf{A} = \mathbf{L} \mathbf{U}, \quad (299)$$

其中 $\mathbf{L}$ 是一个唯一的单位下三角矩阵， $\mathbf{U}$ 是一个唯一的上三角矩阵。

#### 5.5.1 乔列斯基分解

假设 $\mathbf{A}$ 是一个对称正定的方阵，那么

$$\mathbf{A} = \mathbf{U}^T \mathbf{U} = \mathbf{L} \mathbf{L}^T, \quad (300)$$

其中 $\mathbf{U}$ 是一个唯一的上三角矩阵， $\mathbf{L}$ 是一个下三角矩阵。

### 5.6 LDM分解

假设 $\mathbf{A}$ 是一个具有非零主子式¹的方阵，那么

$$\mathbf{A} = \mathbf{LDM}^T, \quad (301)$$

其中 $\mathbf{L}$， $\mathbf{M}$ 是唯一的单位下三角矩阵， $\mathbf{D}$ 是一个唯一的对角矩阵。

### 5.7 LDL分解

LDL分解是LDM分解的特殊情况。假设 $\mathbf{A}$ 是一个非奇异的对称正定方阵，那么

$$\mathbf{A} = \mathbf{LDL}^T = \mathbf{L}^T\mathbf{DL}, \quad (302)$$

其中 $\mathbf{L}$ 是一个单位下三角矩阵， $\mathbf{D}$ 是一个对角矩阵。如果 $\mathbf{A}$ 也是正定的，那么 $\mathbf{D}$ 的对角线元素严格为正。

¹如果与一个主子式相对应的矩阵是较大矩阵的二次上左部分（即由行和列从1到k的矩阵元素组成），则该主子式称为前导主子式。对于一个n乘n的方阵，有n个前导主子式。[31]

## 6 统计与概率

### 6.1 矩的定义

假设 $\mathbf{x} \in \mathbb{R}^{n \times 1}$ 是一个随机变量。

#### 6.1.1 均值

均值向量 $\mathbf{m}$ 的定义如下：

$$(\mathbf{m})_{i} = \langle x_{i} \rangle \qquad(303)$$

#### 6.1.2 协方差

协方差矩阵 $\mathbf{M}$ 的定义如下：

$$(\mathbf{M})_{ij} = \langle (x_{i} - \langle x_{i} \rangle)(x_{j} - \langle x_{j} \rangle)\rangle \qquad(304)$$

或者可以写成：

$$\mathbf{M} = \langle (\mathbf{x} - \mathbf{m})(\mathbf{x} - \mathbf{m})^{T}\rangle \qquad(305)$$

#### 6.1.3 第三阶矩

第三阶中心矩阵 - 在某些情况下称为共偏斜度 - 使用以下符号定义：

$$m_{ijk}^{(3)} = \langle (x_{i} - \langle x_{i}\rangle)(x_{j} - \langle x_{j}\rangle)(x_{k} - \langle x_{k}\rangle)\rangle \qquad(306)$$

如：

$$\mathbf{M}_{3} = [m_{::1}^{(3)}, m_{::2}^{(3)}, ..., m_{::n}^{(3)}] \qquad(307)$$

其中':'表示给定索引内的所有元素。$\mathbf{M}_{3}$ 也可以表示为：

$$\mathbf{M}_{3} = \langle (\mathbf{x} - \mathbf{m})(\mathbf{x} - \mathbf{m})^{T} \otimes (\mathbf{x} - \mathbf{m})^{T}\rangle \qquad(308)$$

#### 6.1.4 四阶矩

第四阶中心矩阵 - 在某些情况下也称为峰度 - 使用以下符号定义：

$$m_{ijkl}^{(4)} = \langle (x_{i} - \langle x_{i}\rangle)(x_{j} - \langle x_{j}\rangle)(x_{k} - \langle x_{k}\rangle)(x_{l} - \langle x_{l}\rangle)\rangle \qquad(309)$$

即：

$$\mathbf{M}_{4} = [m_{::11}^{(4)}, m_{::21}^{(4)}, ..., m_{::n1}^{(4)} | m_{::12}^{(4)}, m_{::22}^{(4)}, ..., m_{::n2}^{(4)} | ... | m_{::1n}^{(4)}, m_{::2n}^{(4)}, ..., m_{::nn}^{(4)}] \qquad(310)$$

或者可以表示为：

$$\mathbf{M}_{4} = \langle (\mathbf{x} - \mathbf{m})(\mathbf{x} - \mathbf{m})^{T} \otimes (\mathbf{x} - \mathbf{m})^{T} \otimes (\mathbf{x} - \mathbf{m})^{T}\rangle \qquad(311)$$

### 6.2 线性组合的期望

#### 6.2.1 线性形式

假设 $\mathbf{X}$ 和 $\mathbf{x}$ 是一个矩阵和一个随机变量向量。那么（参见[26]）

$$\begin{aligned} E[\mathbf{A}\mathbf{X}\mathbf{B} + \mathbf{C}] &= \mathbf{A}E[\mathbf{X}]\mathbf{B} + \mathbf{C} \qquad\qquad\qquad\qquad\qquad (312) \\ \operatorname{Var}[\mathbf{A}\mathbf{x}] &= \mathbf{A}\operatorname{Var}[\mathbf{x}]\mathbf{A}^T \qquad\qquad\qquad\qquad\qquad (313) \\ \operatorname{Cov}[\mathbf{A}\mathbf{x}, \mathbf{B}\mathbf{y}] &= \mathbf{A}\operatorname{Cov}[\mathbf{x}, \mathbf{y}]\mathbf{B}^T \qquad\qquad\qquad\qquad (314) \end{aligned}$$

假设 $\mathbf{x}$ 是一个具有均值 $\mathbf{m}$ 的随机向量，那么（参见[7]）

$$\begin{aligned} E[\mathbf{A}\mathbf{x} + \mathbf{b}] &= \mathbf{A}\mathbf{m} + \mathbf{b} \qquad\qquad\qquad\qquad\qquad\qquad\qquad (315) \\ E[\mathbf{A}\mathbf{x}] &= \mathbf{A}\mathbf{m} \qquad\qquad\qquad\qquad\qquad\qquad\qquad (316) \\ E[\mathbf{x} + \mathbf{b}] &= \mathbf{m} + \mathbf{b} \qquad\qquad\qquad\qquad\qquad\qquad\qquad (317) \end{aligned}$$

#### 6.2.2 二次型

假设 $\mathbf{A}$ 是对称的， $\mathbf{c} = E[\mathbf{x}]$ 和 $\mathbf{\Sigma} = \operatorname{Var}[\mathbf{x}]$。还假设所有坐标 $x_i$ 是独立的，具有相同的中心矩 $\mu_1, \mu_2, \mu_3, \mu_4$，并且记 $\mathbf{a}= \operatorname{diag}(\mathbf{A})$。那么（参见[26]）

$$\begin{aligned} E[\mathbf{x}^T\mathbf{A}\mathbf{x}] &= \operatorname{Tr}(\mathbf{A}\mathbf{\Sigma}) + \mathbf{c}^T\mathbf{A}\mathbf{c} \qquad\qquad\qquad\qquad\qquad\qquad (318) \\ \operatorname{Var}[\mathbf{x}^T\mathbf{A}\mathbf{x}] &= 2\mu_2^2\operatorname{Tr}(\mathbf{A}^2) + 4\mu_2\mathbf{c}^T\mathbf{A}^2\mathbf{c} + 4\mu_3\mathbf{c}^T\mathbf{A}\mathbf{a} + (\mu_4 - 3\mu_2^2)\mathbf{a}^T\mathbf{a} \quad (319) \end{aligned}$$

另外，假设 $\mathbf{x}$ 是一个均值为 $\mathbf{m}$，协方差为 $\mathbf{M}$ 的随机向量（参见[7]）

$$\begin{aligned} E[(\mathbf{A}\mathbf{x} + \mathbf{a})(\mathbf{B}\mathbf{x} + \mathbf{b})^T] &= \mathbf{A}\mathbf{M}\mathbf{B}^T + (\mathbf{A}\mathbf{m} + \mathbf{a})(\mathbf{B}\mathbf{m} + \mathbf{b})^T \quad (320) \\ E[\mathbf{x}\mathbf{x}^T] &= \mathbf{M} + \mathbf{m}\mathbf{m}^T \qquad\qquad\qquad\qquad\qquad\qquad (321) \\ E[\mathbf{x}\mathbf{a}^T\mathbf{x}] &= (\mathbf{M} + \mathbf{m}\mathbf{m}^T)\mathbf{a} \qquad\qquad\qquad\qquad\qquad (322) \\ E[\mathbf{x}^T\mathbf{a}\mathbf{x}^T] &= \mathbf{a}^T(\mathbf{M} + \mathbf{m}\mathbf{m}^T) \qquad\qquad\qquad\qquad\qquad (323) \\ E[(\mathbf{A}\mathbf{x})(\mathbf{A}\mathbf{x})^T] &= \mathbf{A}(\mathbf{M} + \mathbf{m}\mathbf{m}^T)\mathbf{A}^T \qquad\qquad\qquad\qquad (324) \\ E[(\mathbf{x} + \mathbf{a})(\mathbf{x} + \mathbf{a})^T] &= \mathbf{M} + (\mathbf{m} + \mathbf{a})(\mathbf{m} + \mathbf{a})^T \qquad\qquad\quad (325) \end{aligned}$$

$$\begin{aligned} E[(\mathbf{A}\mathbf{x} + \mathbf{a})^T(\mathbf{B}\mathbf{x} + \mathbf{b})] &= \operatorname{Tr}(\mathbf{A}\mathbf{M}\mathbf{B}^T) + (\mathbf{A}\mathbf{m} + \mathbf{a})^T(\mathbf{B}\mathbf{m} + \mathbf{b}) \quad (326) \\ E[\mathbf{x}^T\mathbf{x}] &= \operatorname{Tr}(\mathbf{M}) + \mathbf{m}^T\mathbf{m} \qquad\qquad\qquad\qquad\qquad (327) \\ E[\mathbf{x}^T\mathbf{A}\mathbf{x}] &= \operatorname{Tr}(\mathbf{A}\mathbf{M}) + \mathbf{m}^T\mathbf{A}\mathbf{m} \qquad\qquad\qquad\qquad (328) \\ E[(\mathbf{A}\mathbf{x})^T(\mathbf{A}\mathbf{x})] &= \operatorname{Tr}(\mathbf{A}\mathbf{M}\mathbf{A}^T) + (\mathbf{A}\mathbf{m})^T(\mathbf{A}\mathbf{m}) \qquad\quad (329) \\ E[(\mathbf{x} + \mathbf{a})^T(\mathbf{x} + \mathbf{a})] &= \operatorname{Tr}(\mathbf{M}) + (\mathbf{m} + \mathbf{a})^T(\mathbf{m} + \mathbf{a}) \qquad (330) \end{aligned}$$

（见[7]）。

#### 6.2.3 立方形式

假设 $\mathbf{x}$ 是一个具有独立坐标、均值 $\mathbf{m}$、协方差 $\mathbf{M}$ 和中心矩 $\mathbf{v}_3 = E[(\mathbf{x} - \mathbf{m})^3]$ 的随机向量。然后（参见[7]）

$$E[(\mathbf{A}\mathbf{x} + \mathbf{a})(\mathbf{B}\mathbf{x} + \mathbf{b})^T(\mathbf{C}\mathbf{x} + \mathbf{c})] = \mathbf{A}\operatorname{diag}(\mathbf{B}^T\mathbf{C})\mathbf{v}_3 + \operatorname{Tr}(\mathbf{B}\mathbf{M}\mathbf{C}^T)(\mathbf{A}\mathbf{m} + \mathbf{a}) + \mathbf{A}\mathbf{M}\mathbf{C}^T(\mathbf{B}\mathbf{m} + \mathbf{b}) + (\mathbf{A}\mathbf{M}\mathbf{B}^T + (\mathbf{A}\mathbf{m} + \mathbf{a})(\mathbf{B}\mathbf{m} + \mathbf{b})^T)(\mathbf{C}\mathbf{m} + \mathbf{c})$$

$$E[\mathbf{x}\mathbf{x}^T\mathbf{x}] = \mathbf{v}_3 + 2\mathbf{M}\mathbf{m} + (\operatorname{Tr}(\mathbf{M}) + \mathbf{m}^T\mathbf{m})\mathbf{m}$$

$$E[(\mathbf{A}\mathbf{x} + \mathbf{a})(\mathbf{A}\mathbf{x} + \mathbf{a})^T(\mathbf{A}\mathbf{x} + \mathbf{a})] = \mathbf{A}\operatorname{diag}(\mathbf{A}^T\mathbf{A})\mathbf{v}_3 + [2\mathbf{A}\mathbf{M}\mathbf{A}^T + (\mathbf{A}\mathbf{x} + \mathbf{a})(\mathbf{A}\mathbf{x} + \mathbf{a})^T](\mathbf{A}\mathbf{m} + \mathbf{a}) + \operatorname{Tr}(\mathbf{A}\mathbf{M}\mathbf{A}^T)(\mathbf{A}\mathbf{m} + \mathbf{a})$$

$$E[(\mathbf{A}\mathbf{x} + \mathbf{a})\mathbf{b}^T(\mathbf{C}\mathbf{x} + \mathbf{c})(\mathbf{D}\mathbf{x} + \mathbf{d})^T] = (\mathbf{A}\mathbf{x} + \mathbf{a})\mathbf{b}^T(\mathbf{C}\mathbf{M}\mathbf{D}^T + (\mathbf{C}\mathbf{m} + \mathbf{c})(\mathbf{D}\mathbf{m} + \mathbf{d})^T) + (\mathbf{A}\mathbf{M}\mathbf{C}^T + (\mathbf{A}\mathbf{m} + \mathbf{a})(\mathbf{C}\mathbf{m} + \mathbf{c})^T)\mathbf{b}(\mathbf{D}\mathbf{m} + \mathbf{d})^T + \mathbf{b}^T(\mathbf{C}\mathbf{m} + \mathbf{c})(\mathbf{A}\mathbf{M}\mathbf{D}^T - (\mathbf{A}\mathbf{m} + \mathbf{a})(\mathbf{D}\mathbf{m} + \mathbf{d})^T)$$

### 6.3 加权标量变量

假设 $\mathbf{x} \in \mathbb{R}^{n \times 1}$ 是一个随机变量， $\mathbf{w} \in \mathbb{R}^{n \times 1}$ 是一个常数向量， $y$ 是线性组合 $y = \mathbf{w}^T\mathbf{x}$。进一步假设 $\mathbf{m}$， $\mathbf{M}_2$， $\mathbf{M}_3$， $\mathbf{M}_4$ 表示变量 $\mathbf{x}$ 的均值、协方差和中心三阶和四阶矩阵。那么有：

$$\langle y \rangle = \mathbf{w}^T\mathbf{m} \quad (331)$$

$$\langle (y - \langle y \rangle)^2 \rangle = \mathbf{w}^T\mathbf{M}_2\mathbf{w} \quad (332)$$

$$\langle (y - \langle y \rangle)^3 \rangle = \mathbf{w}^T\mathbf{M}_3(\mathbf{w} \otimes \mathbf{w}) \quad (333)$$

$$\langle (y - \langle y \rangle)^4 \rangle = \mathbf{w}^T\mathbf{M}_4(\mathbf{w} \otimes \mathbf{w} \otimes \mathbf{w}) \quad (334)$$

## 7 多元分布

### 7.1 柯西分布

柯西分布向量的密度函数 $\mathbf{t} \in \mathbb{R}^{P \times 1}$，给定为：

$$p(\mathbf{t}|\boldsymbol{\mu}, \boldsymbol{\Sigma}) = \pi^{-P/2} \frac{\Gamma\left(\frac{1+P}{2}\right)}{\Gamma(1/2)} \frac{\det(\boldsymbol{\Sigma})^{-1/2}}{\left[1 + (\mathbf{t} - \boldsymbol{\mu})^T \boldsymbol{\Sigma}^{-1} (\mathbf{t} - \boldsymbol{\mu})\right]^{(1+P)/2}}$$

其中 $\boldsymbol{\mu}$ 是位置， $\boldsymbol{\Sigma}$ 是正定的， $\Gamma$ 表示伽玛函数。柯西分布是学生-t分布的特例。

### 7.2 狄利克雷分布

狄利克雷分布是与多项分布相比的一种“逆”分布，适用于有界连续变量 $\mathbf{x}= [x_1, ..., x_P]$ [16, p. 44]：

$$p(\mathbf{x}|\boldsymbol{\alpha}) = \frac{\Gamma\left(\sum_{p=1}^P \alpha_p\right)}{\prod_{p=1}^P \Gamma(\alpha_p)} \prod_{p=1}^P x_p^{\alpha_p - 1}$$

### 7.3 正态分布

正态分布也被称为高斯分布。见第8节。

### 7.4 正态逆伽马分布

### 7.5 高斯分布

见第8节。

### 7.6 多项分布

如果向量 $\mathbf{n}$ 包含计数，即 $(\mathbf{n})_i \in 0,1,2,...$，则离散多项式分布对于 $\mathbf{n}$ 给出：

$$P(\mathbf{n}|\mathbf{a}, n) = \frac{n!}{n_1! ... n_d!} \prod_{i=1}^d a_i^{n_i}, \quad \sum_{i=1}^d n_i = n$$

其中 $a_i$ 是概率，即 $0 \leq a_i \leq 1$，且 $\sum_i a_i = 1$。

### 7.7 学生t分布

学生-t分布向量 $\mathbf{t} \in \mathbb{R}^{P \times 1}$ 的密度由以下公式给出：

$$p(\mathbf{t}|\boldsymbol{\mu}, \boldsymbol{\Sigma}, \nu) = (\pi\nu)^{-P/2} \frac{\Gamma\left(\frac{\nu+P}{2}\right)}{\Gamma(\nu/2)} \frac{\det(\boldsymbol{\Sigma})^{-1/2}}{\left[1 + \nu^{-1}(\mathbf{t} - \boldsymbol{\mu})^T \boldsymbol{\Sigma}^{-1} (\mathbf{t} - \boldsymbol{\mu})\right]^{(\nu+P)/2}}$$

其中 $\boldsymbol{\mu}$ 是位置，比例矩阵 $\boldsymbol{\Sigma}$ 是对称的、正定的， $\nu$ 是自由度， $\Gamma$ 表示伽玛函数。对于 $\nu=1$，学生-t分布变成柯西分布（见第7.1节）。

#### 7.7.1 平均值

$$ E(\mathbf{t}) = \boldsymbol{\mu}, \quad \nu > 1 \tag{338} $$

#### 7.7.2 方差

$$ \mathrm{cov}(\mathbf{t}) = \frac{\nu}{\nu - 2} \boldsymbol{\Sigma}, \quad \nu > 2 \tag{339} $$

#### 7.7.3 众数

概念 mode 意味着最可能值的位置

$$ \mathrm{mode}(\mathbf{t}) = \boldsymbol{\mu} \tag{340} $$

#### 7.7.4 完整矩阵版本

如果不是一个向量 $\mathbf{t} \in \mathbb{R}^{P \times 1}$, 而是一个矩阵 $\mathbf{T} \in \mathbb{R}^{P \times N}$, 则对于 Student-t 分布，有

$$ p(\mathbf{T} | \mathbf{M}, \boldsymbol{\Omega}, \boldsymbol{\Sigma}, \nu) = \pi^{-NP/2} \prod_{p=1}^{P} \frac{\Gamma[(\nu + P - p + 1)/2]}{\Gamma[(\nu - p + 1)/2]} \times \nu \det(\boldsymbol{\Omega})^{-\nu/2} \det(\boldsymbol{\Sigma})^{-N/2} \times \det\left[\boldsymbol{\Omega}^{-1} + (\mathbf{T} - \mathbf{M})\boldsymbol{\Sigma}^{-1}(\mathbf{T} - \mathbf{M})^{\mathsf{T}}\right]^{-(\nu+P)/2} \tag{341} $$

其中 $\mathbf{M}$ 是位置, $\boldsymbol{\Omega}$ 是缩放矩阵, $\boldsymbol{\Sigma}$ 是正定的, $\nu$ 是自由度, $\Gamma$ 表示伽玛函数。

### 7.8 Wishart

对于 $\mathbf{M} \in \mathbb{R}^{P \times P}$ 的中心 Wishart 分布，$\mathbf{M}$ 是正定的，其中 $m$ 可以看作是自由度参数 [16, 方程 3.8.1] [8, 第 2.5 节] [11]

$$ p(\mathbf{M} | \boldsymbol{\Sigma}, m) = \frac{1}{2^{mP/2} \pi^{P(P-1)/4} \prod_{p=1}^{P} \Gamma[\frac{1}{2}(m + 1 - p)]} \times \det(\boldsymbol{\Sigma})^{-m/2} \det(\mathbf{M})^{(m-P-1)/2} \times \exp\left[-\frac{1}{2} \mathrm{Tr}(\boldsymbol{\Sigma}^{-1}\mathbf{M})\right] \tag{342} $$

#### 7.8.1 平均值

$$ E(\mathbf{M}) = m\boldsymbol{\Sigma} \tag{343} $$

### 7.9 逆 Wishart 分布

对于 $\mathbf{M} \in \mathbb{R}^{P \times P}$ 的 (正常的) 逆 Wishart 分布，$\mathbf{M}$ 是正定的，其中 $m$ 可以被视为自由度参数 [11]

$$ p(\mathbf{M} | \mathbf{\Sigma}, m) = \frac{1}{2^{mP/2} \pi^{P(P-1)/4} \prod_{p=1}^{P} \Gamma\left[\frac{1}{2}(m+1-p)\right]} \times \det(\mathbf{\Sigma})^{m/2} \det(\mathbf{M})^{-(m-P-1)/2} \times \exp\left[-\frac{1}{2} \mathrm{Tr}(\mathbf{\Sigma} \mathbf{M}^{-1})\right] \quad (344) $$

#### 7.9.1 平均值

$$ E(\mathbf{M}) = \mathbf{\Sigma} \frac{1}{m - P - 1} \quad (345) $$

## 8 高斯分布

### 8.1 基础知识

#### 8.1.1 密度和归一化

$\mathbf{x} \sim \mathcal{N}(\mathbf{m}, \boldsymbol{\Sigma})$ 的密度为

$$ p(\mathbf{x}) = \frac{1}{\sqrt{\det(2\pi\boldsymbol{\Sigma})}} \exp \left[ -\frac{1}{2} (\mathbf{x} - \mathbf{m})^T \boldsymbol{\Sigma}^{-1} (\mathbf{x} - \mathbf{m}) \right] \quad (346) $$

请注意，如果 $\mathbf{x}$ 是 $d$ 维的，则 $\det(2\pi\boldsymbol{\Sigma}) = (2\pi)^d \det(\boldsymbol{\Sigma})$。

积分和归一化

$$ \int \exp \left[ -\frac{1}{2} (\mathbf{x} - \mathbf{m})^T \boldsymbol{\Sigma}^{-1} (\mathbf{x} - \mathbf{m}) \right] d\mathbf{x} = \sqrt{\det(2\pi\boldsymbol{\Sigma})} $$

$$ \int \exp \left[ -\frac{1}{2} \mathbf{x}^T \boldsymbol{\Sigma}^{-1} \mathbf{x} + \mathbf{m}^T \boldsymbol{\Sigma}^{-1} \mathbf{x} \right] d\mathbf{x} = \sqrt{\det(2\pi\boldsymbol{\Sigma})} \exp \left[ \frac{1}{2} \mathbf{m}^T \boldsymbol{\Sigma}^{-1} \mathbf{m} \right] $$

$$ \int \exp \left[ -\frac{1}{2} \mathbf{x}^T \mathbf{A} \mathbf{x} + \mathbf{c}^T \mathbf{x} \right] d\mathbf{x} = \sqrt{\det(2\pi\mathbf{A}^{-1})} \exp \left[ \frac{1}{2} \mathbf{c}^T \mathbf{A}^{-1} \mathbf{c} \right] $$

如果 $\mathbf{X} = [\mathbf{x}_1 \mathbf{x}_2 \ldots \mathbf{x}_n]$ 和 $\mathbf{C} = [\mathbf{c}_1 \mathbf{c}_2 \ldots \mathbf{c}_n]$，那么

$$ \int \exp \left[ -\frac{1}{2} \text{Tr}(\mathbf{X}^T \mathbf{A} \mathbf{X}) + \text{Tr}(\mathbf{C}^T \mathbf{X}) \right] d\mathbf{X} = \sqrt{\det(2\pi\mathbf{A}^{-1})^n} \exp \left[ \frac{1}{2} \text{Tr}(\mathbf{C}^T \mathbf{A}^{-1} \mathbf{C}) \right] $$

密度的导数为

$$ \frac{\partial p(\mathbf{x})}{\partial \mathbf{x}} = -p(\mathbf{x}) \boldsymbol{\Sigma}^{-1} (\mathbf{x} - \mathbf{m}) \quad (347) $$

$$ \frac{\partial^2 p}{\partial \mathbf{x} \partial \mathbf{x}^T} = p(\mathbf{x}) \left( \boldsymbol{\Sigma}^{-1} (\mathbf{x} - \mathbf{m}) (\mathbf{x} - \mathbf{m})^T \boldsymbol{\Sigma}^{-1} - \boldsymbol{\Sigma}^{-1} \right) \quad (348) $$

#### 8.1.2 边缘分布

假设 $\mathbf{x} \sim \mathcal{N}_{\mathbf{x}}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ 其中

$$ \mathbf{x} = \begin{bmatrix} \mathbf{x}_a \\ \mathbf{x}_b \end{bmatrix} \quad \boldsymbol{\mu} = \begin{bmatrix} \boldsymbol{\mu}_a \\ \boldsymbol{\mu}_b \end{bmatrix} \quad \boldsymbol{\Sigma} = \begin{bmatrix} \boldsymbol{\Sigma}_a & \boldsymbol{\Sigma}_c \\ \boldsymbol{\Sigma}_c^T & \boldsymbol{\Sigma}_b \end{bmatrix} \quad (349) $$

然后

$$ p(\mathbf{x}_a) = \mathcal{N}_{\mathbf{x}_a}(\boldsymbol{\mu}_a, \boldsymbol{\Sigma}_a) \quad (350) $$

$$ p(\mathbf{x}_b) = \mathcal{N}_{\mathbf{x}_b}(\boldsymbol{\mu}_b, \boldsymbol{\Sigma}_b) \quad (351) $$

#### 8.1.3 条件分布

假设 $\mathbf{x} \sim \mathcal{N}_{\mathbf{x}}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ 其中

$$ \mathbf{x} = \begin{bmatrix} \mathbf{x}_a \\ \mathbf{x}_b \end{bmatrix} \quad \boldsymbol{\mu} = \begin{bmatrix} \boldsymbol{\mu}_a \\ \boldsymbol{\mu}_b \end{bmatrix} \quad \boldsymbol{\Sigma} = \begin{bmatrix} \boldsymbol{\Sigma}_a & \boldsymbol{\Sigma}_c \\ \boldsymbol{\Sigma}_c^T & \boldsymbol{\Sigma}_b \end{bmatrix} \quad (352) $$

然后

$$ p(\mathbf{x}_a | \mathbf{x}_b) = \mathcal{N}_{\mathbf{x}_a} (\hat{\boldsymbol{\mu}}_a, \hat{\boldsymbol{\Sigma}}_a) \quad \begin{cases} \hat{\boldsymbol{\mu}}_a = \boldsymbol{\mu}_a + \boldsymbol{\Sigma}_c \boldsymbol{\Sigma}_b^{-1} (\mathbf{x}_b - \boldsymbol{\mu}_b) \\ \hat{\boldsymbol{\Sigma}}_a = \boldsymbol{\Sigma}_a - \boldsymbol{\Sigma}_c \boldsymbol{\Sigma}_b^{-1} \boldsymbol{\Sigma}_c^T \end{cases} \quad (353) $$

$$ p(\mathbf{x}_b | \mathbf{x}_a) = \mathcal{N}_{\mathbf{x}_b} (\hat{\boldsymbol{\mu}}_b, \hat{\boldsymbol{\Sigma}}_b) \quad \begin{cases} \hat{\boldsymbol{\mu}}_b = \boldsymbol{\mu}_b + \boldsymbol{\Sigma}_c^T \boldsymbol{\Sigma}_a^{-1} (\mathbf{x}_a - \boldsymbol{\mu}_a) \\ \hat{\boldsymbol{\Sigma}}_b = \boldsymbol{\Sigma}_b - \boldsymbol{\Sigma}_c^T \boldsymbol{\Sigma}_a^{-1} \boldsymbol{\Sigma}_c \end{cases} \quad (354) $$

注意，协方差矩阵是块矩阵的舒尔补，详见 9.1.5。

#### 8.1.4 线性组合

假设 $\mathbf{x} \sim \mathcal{N}(\mathbf{m}_x, \boldsymbol{\Sigma}_x)$ 和 $\mathbf{y} \sim \mathcal{N}(\mathbf{m}_y, \boldsymbol{\Sigma}_y)$，则

$$ \mathbf{A}\mathbf{x} + \mathbf{B}\mathbf{y} + \mathbf{c} \sim \mathcal{N}(\mathbf{A}\mathbf{m}_x + \mathbf{B}\mathbf{m}_y + \mathbf{c}, \mathbf{A}\boldsymbol{\Sigma}_x\mathbf{A}^T + \mathbf{B}\boldsymbol{\Sigma}_y\mathbf{B}^T) \qquad (355) $$

#### 8.1.5 重新排列均值

$$ \mathcal{N}_{\mathbf{A}\mathbf{x}}[\mathbf{m}, \boldsymbol{\Sigma}] = \frac{\sqrt{\det(2\pi(\mathbf{A}^T \boldsymbol{\Sigma}^{-1} \mathbf{A})^{-1})}}{\sqrt{\det(2\pi \boldsymbol{\Sigma})}} \mathcal{N}_{\mathbf{x}}[\mathbf{A}^{-1}\mathbf{m}, (\mathbf{A}^T \boldsymbol{\Sigma}^{-1} \mathbf{A})^{-1}] \qquad (356) $$

如果 $\mathbf{A}$ 是方阵且可逆，简化为

$$ \mathcal{N}_{\mathbf{A}\mathbf{x}}[\mathbf{m}, \boldsymbol{\Sigma}] = \frac{1}{|\det(\mathbf{A})|} \mathcal{N}_{\mathbf{x}}[\mathbf{A}^{-1}\mathbf{m}, (\mathbf{A}^T \boldsymbol{\Sigma}^{-1} \mathbf{A})^{-1}] \qquad (357) $$

#### 8.1.6 重排成方阵形式

如果 $\mathbf{A}$ 是对称矩阵，则

$$ -\frac{1}{2} \mathbf{x}^T \mathbf{A} \mathbf{x} + \mathbf{b}^T \mathbf{x} \quad = \quad -\frac{1}{2} (\mathbf{x} - \mathbf{A}^{-1} \mathbf{b})^T \mathbf{A} (\mathbf{x} - \mathbf{A}^{-1} \mathbf{b}) + \frac{1}{2} \mathbf{b}^T \mathbf{A}^{-1} \mathbf{b} $$

$$ -\frac{1}{2} \mathrm{Tr}(\mathbf{X}^T \mathbf{A} \mathbf{X}) + \mathrm{Tr}(\mathbf{B}^T \mathbf{X}) \quad = \quad -\frac{1}{2} \mathrm{Tr}[(\mathbf{X} - \mathbf{A}^{-1} \mathbf{B})^T \mathbf{A} (\mathbf{X} - \mathbf{A}^{-1} \mathbf{B})] + \frac{1}{2} \mathrm{Tr}(\mathbf{B}^T \mathbf{A}^{-1} \mathbf{B}) $$

#### 8.1.7 两个平方形式的和

在向量形式中（假设 $\boldsymbol{\Sigma}_1, \boldsymbol{\Sigma}_2$ 是对称的）

$$ -\frac{1}{2} (\mathbf{x} - \mathbf{m}_1)^T \boldsymbol{\Sigma}_1^{-1} (\mathbf{x} - \mathbf{m}_1) \qquad (358) $$

$$ -\frac{1}{2} (\mathbf{x} - \mathbf{m}_2)^T \boldsymbol{\Sigma}_2^{-1} (\mathbf{x} - \mathbf{m}_2) \qquad (359) $$

$$ = \quad -\frac{1}{2} (\mathbf{x} - \mathbf{m}_c)^T \boldsymbol{\Sigma}_c^{-1} (\mathbf{x} - \mathbf{m}_c) + C \qquad (360) $$

$$ \boldsymbol{\Sigma}_c^{-1} \quad = \quad \boldsymbol{\Sigma}_1^{-1} + \boldsymbol{\Sigma}_2^{-1} \qquad (361) $$

$$ \mathbf{m}_c \quad = \quad (\boldsymbol{\Sigma}_1^{-1} + \boldsymbol{\Sigma}_2^{-1})^{-1} (\boldsymbol{\Sigma}_1^{-1} \mathbf{m}_1 + \boldsymbol{\Sigma}_2^{-1} \mathbf{m}_2) \qquad (362) $$

$$ C \quad = \quad \frac{1}{2} (\mathbf{m}_1^T \boldsymbol{\Sigma}_1^{-1} + \mathbf{m}_2^T \boldsymbol{\Sigma}_2^{-1}) (\boldsymbol{\Sigma}_1^{-1} + \boldsymbol{\Sigma}_2^{-1})^{-1} (\boldsymbol{\Sigma}_1^{-1} \mathbf{m}_1 + \boldsymbol{\Sigma}_2^{-1} \mathbf{m}_2) \qquad (363) $$

$$ \quad -\frac{1}{2} (\mathbf{m}_1^T \boldsymbol{\Sigma}_1^{-1} \mathbf{m}_1 + \mathbf{m}_2^T \boldsymbol{\Sigma}_2^{-1} \mathbf{m}_2) \qquad (364) $$在迹的表述中（假设 $\mathbf{\Sigma}_1, \mathbf{\Sigma}_2$ 是对称的）

$$-\frac{1}{2}\text{Tr}((\mathbf{X} - \mathbf{M}_1)^T \mathbf{\Sigma}_1^{-1} (\mathbf{X} - \mathbf{M}_1)) \quad (365)$$

$$-\frac{1}{2}\text{Tr}((\mathbf{X} - \mathbf{M}_2)^T \mathbf{\Sigma}_2^{-1} (\mathbf{X} - \mathbf{M}_2)) \quad (366)$$

$$= -\frac{1}{2}\text{Tr}[(\mathbf{X} - \mathbf{M}_c)^T \mathbf{\Sigma}_c^{-1} (\mathbf{X} - \mathbf{M}_c)] + C \quad (367)$$

$$\mathbf{\Sigma}_c^{-1} = \mathbf{\Sigma}_1^{-1} + \mathbf{\Sigma}_2^{-1} \quad (368)$$

$$\mathbf{M}_c = (\mathbf{\Sigma}_1^{-1} + \mathbf{\Sigma}_2^{-1})^{-1} (\mathbf{\Sigma}_1^{-1} \mathbf{M}_1 + \mathbf{\Sigma}_2^{-1} \mathbf{M}_2) \quad (369)$$

$$C = \frac{1}{2}\text{Tr}\left[ (\mathbf{\Sigma}_1^{-1} \mathbf{M}_1 + \mathbf{\Sigma}_2^{-1} \mathbf{M}_2)^T (\mathbf{\Sigma}_1^{-1} + \mathbf{\Sigma}_2^{-1})^{-1} (\mathbf{\Sigma}_1^{-1} \mathbf{M}_1 + \mathbf{\Sigma}_2^{-1} \mathbf{M}_2) \right] - \frac{1}{2}\text{Tr}(\mathbf{M}_1^T \mathbf{\Sigma}_1^{-1} \mathbf{M}_1 + \mathbf{M}_2^T \mathbf{\Sigma}_2^{-1} \mathbf{M}_2) \quad (370)$$

#### 8.1.8 高斯密度的乘积

设 $\mathcal{N}_{\mathbf{x}}(\mathbf{m}, \mathbf{\Sigma})$ 表示 $\mathbf{x}$ 的密度，则

$$\mathcal{N}_{\mathbf{x}}(\mathbf{m}_1, \mathbf{\Sigma}_1) \cdot \mathcal{N}_{\mathbf{x}}(\mathbf{m}_2, \mathbf{\Sigma}_2) = c_c \mathcal{N}_{\mathbf{x}}(\mathbf{m}_c, \mathbf{\Sigma}_c) \quad (371)$$

$$c_c = \mathcal{N}_{\mathbf{m}_1}(\mathbf{m}_2, (\mathbf{\Sigma}_1 + \mathbf{\Sigma}_2)) = \frac{1}{\sqrt{\det(2\pi(\mathbf{\Sigma}_1 + \mathbf{\Sigma}_2))}} \exp\left[-\frac{1}{2}(\mathbf{m}_1 - \mathbf{m}_2)^T (\mathbf{\Sigma}_1 + \mathbf{\Sigma}_2)^{-1} (\mathbf{m}_1 - \mathbf{m}_2)\right]$$

$$\mathbf{m}_c = (\mathbf{\Sigma}_1^{-1} + \mathbf{\Sigma}_2^{-1})^{-1} (\mathbf{\Sigma}_1^{-1} \mathbf{m}_1 + \mathbf{\Sigma}_2^{-1} \mathbf{m}_2)$$

$$\mathbf{\Sigma}_c = (\mathbf{\Sigma}_1^{-1} + \mathbf{\Sigma}_2^{-1})^{-1}$$

但请注意，该乘积未归一化为密度 $\mathbf{x}$。

### 8.2 矩的定义

#### 8.2.1 线性形式的均值和协方差

一阶和二阶矩。假设 $\mathbf{x} \sim \mathcal{N}(\mathbf{m}, \mathbf{\Sigma})$

$$E(\mathbf{x}) = \mathbf{m} \quad (372)$$

$$\text{Cov}(\mathbf{x}, \mathbf{x}) = \text{Var}(\mathbf{x}) = \mathbf{\Sigma} = E(\mathbf{x}\mathbf{x}^T) - E(\mathbf{x})E(\mathbf{x}^T) = E(\mathbf{x}\mathbf{x}^T) - \mathbf{m}\mathbf{m}^T \quad (373)$$

对于任何其他分布，高斯分布也成立

$$E[\mathbf{A}\mathbf{x}] = \mathbf{A} E[\mathbf{x}] \quad (374)$$

$$\text{Var}[\mathbf{A}\mathbf{x}] = \mathbf{A} \text{Var}[\mathbf{x}] \mathbf{A}^T \quad (375)$$

$$\text{Cov}[\mathbf{A}\mathbf{x}, \mathbf{B}\mathbf{y}] = \mathbf{A} \text{Cov}[\mathbf{x}, \mathbf{y}] \mathbf{B}^T \quad (376)$$

#### 8.2.2 平方形式的均值和方差

平方形式的均值和方差：假设 $\mathbf{x} \sim \mathcal{N}(\mathbf{m}, \mathbf{\Sigma})$

$$E(\mathbf{x}\mathbf{x}^T) = \mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T \quad (377)$$

$$E[\mathbf{x}^T \mathbf{A}\mathbf{x}] = \text{Tr}(\mathbf{A}\mathbf{\Sigma}) + \mathbf{m}^T \mathbf{A} \mathbf{m} \quad (378)$$

$$\text{Var}(\mathbf{x}^T \mathbf{A}\mathbf{x}) = \text{Tr}[\mathbf{A}\mathbf{\Sigma}(\mathbf{A} + \mathbf{A}^T)\mathbf{\Sigma}] + \mathbf{m}^T(\mathbf{A} + \mathbf{A}^T)\mathbf{\Sigma}(\mathbf{A} + \mathbf{A}^T)\mathbf{m} \quad (379)$$

$$E[(\mathbf{x} - \mathbf{m}')^T \mathbf{A}(\mathbf{x} - \mathbf{m}')] = (\mathbf{m} - \mathbf{m}')^T \mathbf{A}(\mathbf{m} - \mathbf{m}') + \text{Tr}(\mathbf{A}\mathbf{\Sigma}) \quad (380)$$

如果 $\mathbf{\Sigma} = \sigma^2\mathbf{I}$ 且 $\mathbf{A}$ 是对称的，则

$$\text{Var}(\mathbf{x}^T \mathbf{A}\mathbf{x}) = 2\sigma^4\text{Tr}(\mathbf{A}^2) + 4\sigma^2\mathbf{m}^T \mathbf{A}^2 \mathbf{m} \quad (381)$$

假设 $\mathbf{x} \sim \mathcal{N}(\mathbf{0}, \sigma^2\mathbf{I})$ 且 $\mathbf{A}$ 和 $\mathbf{B}$ 是对称矩阵，那么

$$\text{Cov}(\mathbf{x}^T \mathbf{A}\mathbf{x}, \mathbf{x}^T \mathbf{B}\mathbf{x}) = 2\sigma^4\text{Tr}(\mathbf{A}\mathbf{B}) \quad (382)$$

#### 8.2.3 三次形式

假设 $\mathbf{x}$ 是一个具有独立坐标、均值 $\mathbf{m}$ 和协方差 $\mathbf{M}$ 的随机向量

$$E[\mathbf{x}\mathbf{b}^T \mathbf{x}\mathbf{x}^T] = \mathbf{m}\mathbf{b}^T(\mathbf{M} + \mathbf{m}\mathbf{m}^T) + (\mathbf{M} + \mathbf{m}\mathbf{m}^T)\mathbf{b}\mathbf{m}^T + \mathbf{b}^T\mathbf{m}(\mathbf{M} - \mathbf{m}\mathbf{m}^T) \quad (383)$$

#### 8.2.4 四次形式的均值

$$E[\mathbf{x}\mathbf{x}^T \mathbf{x}\mathbf{x}^T] = 2(\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)^2 + \mathbf{m}^T \mathbf{m}(\mathbf{\Sigma} - \mathbf{m}\mathbf{m}^T) + \text{Tr}(\mathbf{\Sigma})(\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)$$

$$E[\mathbf{x}\mathbf{x}^T \mathbf{A}\mathbf{x}\mathbf{x}^T] = (\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)(\mathbf{A} + \mathbf{A}^T)(\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T) + \mathbf{m}^T \mathbf{A}\mathbf{m}(\mathbf{\Sigma} - \mathbf{m}\mathbf{m}^T) + \text{Tr}[\mathbf{A}\mathbf{\Sigma}](\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)$$

$$E[\mathbf{x}^T \mathbf{x}\mathbf{x}^T \mathbf{x}] = 2\text{Tr}(\mathbf{\Sigma}^2) + 4\mathbf{m}^T \mathbf{\Sigma}\mathbf{m} + (\text{Tr}(\mathbf{\Sigma}) + \mathbf{m}^T \mathbf{m})^2$$

$$E[\mathbf{x}^T \mathbf{A}\mathbf{x}\mathbf{x}^T \mathbf{B}\mathbf{x}] = \text{Tr}[\mathbf{A}\mathbf{\Sigma}(\mathbf{B} + \mathbf{B}^T)\mathbf{\Sigma}] + \mathbf{m}^T(\mathbf{A} + \mathbf{A}^T)\mathbf{\Sigma}(\mathbf{B} + \mathbf{B}^T)\mathbf{m} + (\text{Tr}(\mathbf{A}\mathbf{\Sigma}) + \mathbf{m}^T \mathbf{A}\mathbf{m})(\text{Tr}(\mathbf{B}\mathbf{\Sigma}) + \mathbf{m}^T \mathbf{B}\mathbf{m})$$

$$E[\mathbf{a}^T \mathbf{x}\mathbf{b}^T \mathbf{x}\mathbf{c}^T \mathbf{x}\mathbf{d}^T \mathbf{x}] = (\mathbf{a}^T(\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)\mathbf{b})(\mathbf{c}^T(\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)\mathbf{d}) + (\mathbf{a}^T(\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)\mathbf{c})(\mathbf{b}^T(\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)\mathbf{d}) + (\mathbf{a}^T(\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)\mathbf{d})(\mathbf{b}^T(\mathbf{\Sigma} + \mathbf{m}\mathbf{m}^T)\mathbf{c}) - 2\mathbf{a}^T \mathbf{m}\mathbf{b}^T \mathbf{m}\mathbf{c}^T \mathbf{m}\mathbf{d}^T \mathbf{m}$$

$$E[(\mathbf{A}\mathbf{x} + \mathbf{a})(\mathbf{B}\mathbf{x} + \mathbf{b})^T(\mathbf{C}\mathbf{x} + \mathbf{c})(\mathbf{D}\mathbf{x} + \mathbf{d})^T] = [\mathbf{A}\mathbf{\Sigma}\mathbf{B}^T + (\mathbf{A}\mathbf{m} + \mathbf{a})(\mathbf{B}\mathbf{m} + \mathbf{b})^T][\mathbf{C}\mathbf{\Sigma}\mathbf{D}^T + (\mathbf{C}\mathbf{m} + \mathbf{c})(\mathbf{D}\mathbf{m} + \mathbf{d})^T] + [\mathbf{A}\mathbf{\Sigma}\mathbf{C}^T + (\mathbf{A}\mathbf{m} + \mathbf{a})(\mathbf{C}\mathbf{m} + \mathbf{c})^T][\mathbf{B}\mathbf{\Sigma}\mathbf{D}^T + (\mathbf{B}\mathbf{m} + \mathbf{b})(\mathbf{D}\mathbf{m} + \mathbf{d})^T] + (\mathbf{B}\mathbf{m} + \mathbf{b})^T(\mathbf{C}\mathbf{m} + \mathbf{c})[\mathbf{A}\mathbf{\Sigma}\mathbf{D}^T - (\mathbf{A}\mathbf{m} + \mathbf{a})(\mathbf{D}\mathbf{m} + \mathbf{d})^T] + \text{Tr}(\mathbf{B}\mathbf{\Sigma}\mathbf{C}^T)[\mathbf{A}\mathbf{\Sigma}\mathbf{D}^T + (\mathbf{A}\mathbf{m} + \mathbf{a})(\mathbf{D}\mathbf{m} + \mathbf{d})^T]$$

$$E[(\mathbf{A} \mathbf{x}+\mathbf{a})^{T}(\mathbf{B} \mathbf{x}+\mathbf{b})(\mathbf{C} \mathbf{x}+\mathbf{c})^{T}(\mathbf{D} \mathbf{x}+\mathbf{d})] = \mathrm{Tr}[\mathbf{A} \boldsymbol{\Sigma}\left(\mathbf{C}^{T} \mathbf{D}+\mathbf{D}^{T} \mathbf{C}\right) \boldsymbol{\Sigma} \mathbf{B}^{T}] + \left[(\mathbf{A} \mathbf{m}+\mathbf{a})^{T} \mathbf{B}+(\mathbf{B} \mathbf{m}+\mathbf{b})^{T} \mathbf{A}\right] \boldsymbol{\Sigma}\left[\mathbf{C}^{T}(\mathbf{D} \mathbf{m}+\mathbf{d})+\mathbf{D}^{T}(\mathbf{C} \mathbf{m}+\mathbf{c})\right] + \left[\mathrm{Tr}\left(\mathbf{A} \boldsymbol{\Sigma} \mathbf{B}^{T}\right)+\left(\mathbf{A} \mathbf{m}+\mathbf{a}\right)^{T}(\mathbf{B} \mathbf{m}+\mathbf{b})\right]\left[\mathrm{Tr}\left(\mathbf{C} \boldsymbol{\Sigma} \mathbf{D}^{T}\right)+\left(\mathbf{C} \mathbf{m}+\mathbf{c}\right)^{T}(\mathbf{D} \mathbf{m}+\mathbf{d})\right]$$

参见 [7]。

#### 8.2.5 矩

$$E[\mathbf{x}] = \sum_{k} \rho_{k} \mathbf{m}_{k}$$

$$\operatorname{Cov}(\mathbf{x}) = \sum_{k} \sum_{k^{\prime}} \rho_{k} \rho_{k^{\prime}}\left(\boldsymbol{\Sigma}_{k}+\mathbf{m}_{k} \mathbf{m}_{k}^{T}-\mathbf{m}_{k} \mathbf{m}_{k^{\prime}}^{T}\right)$$

### 8.3 其他

#### 8.3.1 白化

假设 $\mathbf{x} \sim \mathcal{N}(\mathbf{m}, \boldsymbol{\Sigma})$ 那么

$$\mathbf{z}=\boldsymbol{\Sigma}^{-1 / 2}(\mathbf{x}-\mathbf{m}) \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$$

相反地，如果 $\mathbf{z} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$ 那么可以通过设置

$$\mathbf{x}=\boldsymbol{\Sigma}^{1 / 2} \mathbf{z}+\mathbf{m} \sim \mathcal{N}(\mathbf{m}, \boldsymbol{\Sigma})$$

来生成数据

注意 $\boldsymbol{\Sigma}^{1 / 2}$ 表示满足 $\boldsymbol{\Sigma}^{1 / 2} \boldsymbol{\Sigma}^{1 / 2}=\boldsymbol{\Sigma}$ 的矩阵，它存在且唯一，因为 $\boldsymbol{\Sigma}$ 是正定的。

#### 8.3.2 卡方连接

假设 $\mathbf{x} \sim \mathcal{N}(\mathbf{m}, \boldsymbol{\Sigma})$ 并且 $\mathbf{x}$ 是 $n$ 维的，那么

$$z=(\mathbf{x}-\mathbf{m})^{T} \boldsymbol{\Sigma}^{-1}(\mathbf{x}-\mathbf{m}) \sim \chi_{n}^{2}$$

其中 $\chi_{n}^{2}$ 表示自由度为 $n$ 的卡方分布。

#### 8.3.3 熵

$D$ 维高斯分布的熵

$$H(\mathbf{x})=-\int \mathcal{N}(\mathbf{m}, \boldsymbol{\Sigma}) \ln \mathcal{N}(\mathbf{m}, \boldsymbol{\Sigma}) d \mathbf{x}=\ln \sqrt{\operatorname{det}(2 \pi \boldsymbol{\Sigma})}+\frac{D}{2}$$

### 8.4 高斯混合模型

#### 8.4.1 密度

如果变量 $\mathbf{x}$ 服从高斯混合分布，则其密度函数为

$$p(\mathbf{x})=\sum_{k=1}^{K} \rho_{k} \frac{1}{\sqrt{\operatorname{det}\left(2 \pi \boldsymbol{\Sigma}_{k}\right)}} \exp \left[-\frac{1}{2}\left(\mathbf{x}-\mathbf{m}_{k}\right)^{T} \boldsymbol{\Sigma}_{k}^{-1}\left(\mathbf{x}-\mathbf{m}_{k}\right)\right]$$

其中 $\rho_{k}$ 之和为1，且 $\boldsymbol{\Sigma}_{k}$ 都是正定的。

#### 8.4.2 导数

定义 $p(\mathbf{s}) = \sum_k \rho_k \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$ 得到

$$\begin{aligned}
\frac{\partial \ln p(\mathbf{s})}{\partial \rho_j} &= \frac{\rho_j \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}{\sum_k \rho_k \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)} \frac{\partial}{\partial \rho_j} \ln[\rho_j \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)] \tag{391}\\
&= \frac{\rho_j \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}{\sum_k \rho_k \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)} \frac{1}{\rho_j} \tag{392}\\
\frac{\partial \ln p(\mathbf{s})}{\partial \boldsymbol{\mu}_j} &= \frac{\rho_j \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}{\sum_k \rho_k \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)} \frac{\partial}{\partial \boldsymbol{\mu}_j} \ln[\rho_j \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)] \tag{393}\\
&= \frac{\rho_j \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}{\sum_k \rho_k \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)} \left[ \boldsymbol{\Sigma}_j^{-1}(\mathbf{s} - \boldsymbol{\mu}_j) \right] \tag{394}\\
\frac{\partial \ln p(\mathbf{s})}{\partial \boldsymbol{\Sigma}_j} &= \frac{\rho_j \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}{\sum_k \rho_k \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)} \frac{\partial}{\partial \boldsymbol{\Sigma}_j} \ln[\rho_j \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)] \tag{395}\\
&= \frac{\rho_j \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}{\sum_k \rho_k \mathcal{N}_\mathbf{s}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)} \frac{1}{2} \left[ -\boldsymbol{\Sigma}_j^{-1} + \boldsymbol{\Sigma}_j^{-1}(\mathbf{s} - \boldsymbol{\mu}_j)(\mathbf{s} - \boldsymbol{\mu}_j)^T \boldsymbol{\Sigma}_j^{-1} \right] \tag{396}
\end{aligned}$$

但是 $\rho_k$ 和 $\boldsymbol{\Sigma}_k$ 需要受到限制。

## 9个特殊矩阵

### 9.1 块矩阵

设 $\mathbf{A}_{ij}$ 表示 $\mathbf{A}$ 的第 $ij$ 个块。

#### 9.1.1 乘法

假设块的维度匹配，我们有

$$
\left[\begin{array}{cc} \mathbf{A}_{11} & \mathbf{A}_{12} \\ \mathbf{A}_{21} & \mathbf{A}_{22} \end{array}\right] \left[\begin{array}{cc} \mathbf{B}_{11} & \mathbf{B}_{12} \\ \mathbf{B}_{21} & \mathbf{B}_{22} \end{array}\right] = \left[\begin{array}{cc} \mathbf{A}_{11} \mathbf{B}_{11} + \mathbf{A}_{12} \mathbf{B}_{21} & \mathbf{A}_{11} \mathbf{B}_{12} + \mathbf{A}_{12} \mathbf{B}_{22} \\ \mathbf{A}_{21} \mathbf{B}_{11} + \mathbf{A}_{22} \mathbf{B}_{21} & \mathbf{A}_{21} \mathbf{B}_{12} + \mathbf{A}_{22} \mathbf{B}_{22} \end{array}\right]
$$

#### 9.1.2 行列式

行列式可以通过以下方式表示

$$
\mathbf{C}_1 = \mathbf{A}_{11} - \mathbf{A}_{12} \mathbf{A}_{22}^{-1} \mathbf{A}_{21} \quad (397)
$$

$$
\mathbf{C}_2 = \mathbf{A}_{22} - \mathbf{A}_{21} \mathbf{A}_{11}^{-1} \mathbf{A}_{12} \quad (398)
$$

作为

$$
\det \left( \left[\begin{array}{cc} \mathbf{A}_{11} & \mathbf{A}_{12} \\ \mathbf{A}_{21} & \mathbf{A}_{22} \end{array}\right] \right) = \det(\mathbf{A}_{22}) \cdot \det(\mathbf{C}_1) = \det(\mathbf{A}_{11}) \cdot \det(\mathbf{C}_2)
$$

#### 9.1.3 逆矩阵

逆矩阵可以通过以下方式表示

$$
\mathbf{C}_1 = \mathbf{A}_{11} - \mathbf{A}_{12} \mathbf{A}_{22}^{-1} \mathbf{A}_{21} \quad (399)
$$

$$
\mathbf{C}_2 = \mathbf{A}_{22} - \mathbf{A}_{21} \mathbf{A}_{11}^{-1} \mathbf{A}_{12} \quad (400)
$$

as

$$
\left[\begin{array}{cc} \mathbf{A}_{11} & \mathbf{A}_{12} \\ \mathbf{A}_{21} & \mathbf{A}_{22} \end{array}\right]^{-1} = \left[\begin{array}{cc} \mathbf{C}_1^{-1} & -\mathbf{A}_{11}^{-1} \mathbf{A}_{12} \mathbf{C}_2^{-1} \\ -\mathbf{C}_2^{-1} \mathbf{A}_{21} \mathbf{A}_{11}^{-1} & \mathbf{C}_2^{-1} \end{array}\right]
$$

$$
= \left[\begin{array}{cc} \mathbf{A}_{11}^{-1} + \mathbf{A}_{11}^{-1} \mathbf{A}_{12} \mathbf{C}_2^{-1} \mathbf{A}_{21} \mathbf{A}_{11}^{-1} & -\mathbf{C}_1^{-1} \mathbf{A}_{12} \mathbf{A}_{22}^{-1} \\ -\mathbf{A}_{22}^{-1} \mathbf{A}_{21} \mathbf{C}_1^{-1} & \mathbf{A}_{22}^{-1} + \mathbf{A}_{22}^{-1} \mathbf{A}_{21} \mathbf{C}_1^{-1} \mathbf{A}_{12} \mathbf{A}_{22}^{-1} \end{array}\right]
$$

#### 9.1.4 块对角

对于块对角矩阵，我们有

$$
\left[\begin{array}{cc} \mathbf{A}_{11} & \mathbf{0} \\ \mathbf{0} & \mathbf{A}_{22} \end{array}\right]^{-1} = \left[\begin{array}{cc} (\mathbf{A}_{11})^{-1} & \mathbf{0} \\ \mathbf{0} & (\mathbf{A}_{22})^{-1} \end{array}\right] \quad (401)
$$

$$
\det \left( \left[\begin{array}{cc} \mathbf{A}_{11} & \mathbf{0} \\ \mathbf{0} & \mathbf{A}_{22} \end{array}\right] \right) = \det(\mathbf{A}_{11}) \cdot \det(\mathbf{A}_{22}) \quad (402)
$$

#### 9.1.5 Schur补

将矩阵视为
$$
\begin{bmatrix}
A_{11} & A_{12} \\
A_{21} & A_{22}
\end{bmatrix}
$$

上述矩阵的块 $A_{11}$ 的舒尔补是矩阵（在上文中表示为 $C_2$）
$$
A_{22} - A_{21}A_{11}^{-1}A_{12}
$$

上述矩阵的块 $A_{22}$ 的舒尔补是矩阵（在上文中表示为 $C_1$）
$$
A_{11} - A_{12}A_{22}^{-1}A_{21}
$$

使用舒尔补，可以重写块矩阵的逆
$$
\begin{bmatrix}
A_{11} & A_{12} \\
A_{21} & A_{22}
\end{bmatrix}^{-1}
=
\begin{bmatrix}
\mathbf{I} & \mathbf{0} \\
-A_{22}^{-1}A_{21} & \mathbf{I}
\end{bmatrix}
\begin{bmatrix}
(A_{11} - A_{12}A_{22}^{-1}A_{21})^{-1} & \mathbf{0} \\
\mathbf{0} & A_{22}^{-1}
\end{bmatrix}
\begin{bmatrix}
\mathbf{I} & -A_{12}A_{22}^{-1} \\
\mathbf{0} & \mathbf{I}
\end{bmatrix}
$$

舒尔补在解决以下形式的线性系统时很有用
$$
\begin{bmatrix}
A_{11} & A_{12} \\
A_{21} & A_{22}
\end{bmatrix}
\begin{bmatrix}
\mathbf{x}_1 \\
\mathbf{x}_2
\end{bmatrix}
=
\begin{bmatrix}
\mathbf{b}_1 \\
\mathbf{b}_2
\end{bmatrix}
$$

对于 $\mathbf{x}_1$，它具有以下方程
$$
(A_{11} - A_{12}A_{22}^{-1}A_{21})\mathbf{x}_1 = \mathbf{b}_1 - A_{12}A_{22}^{-1}\mathbf{b}_2
$$

当适当的逆存在时，可以解出 $\mathbf{x}_1$，然后将其插入方程中以解出 $\mathbf{x}_2$。

### 9.2 离散傅里叶变换矩阵

DFT矩阵是一个 $N \times N$ 对称矩阵 $\mathbf{W}_N$，其中 $k, n$ 元素为
$$
W_N^{kn} = e^{\frac{-j2\pi kn}{N}} \tag{403}
$$

因此，离散傅里叶变换（DFT）可以表示为
$$
X(k) = \sum_{n=0}^{N-1} x(n)W_{N}^{kn} \tag{404}
$$

同样，逆离散傅里叶变换（IDFT）可以表示为
$$
x(n) = \frac{1}{N} \sum_{k=0}^{N-1} X(k)W_{N}^{-kn} \tag{405}
$$

向量 $\mathbf{x}= [x(0), x(1), \cdots, x(N-1)]^T$ 的DFT可以以矩阵形式表示
$$
\mathbf{X} = \mathbf{W}_N \mathbf{x}, \tag{406}
$$

其中 $\mathbf{X} = [X(0), X(1), \cdots, X(N-1)]^T$。逆离散傅里叶变换（IDFT）同样给出为

$$
\mathbf{x} = \mathbf{W}_N^{-1} \mathbf{X} \quad (407)
$$

一些 $\mathbf{W}_N$ 的性质存在：

$$
\mathbf{W}_N^{-1} = \frac{1}{N} \mathbf{W}_N^* \quad (408)
$$

$$
\mathbf{W}_N \mathbf{W}_N^* = N \mathbf{I} \quad (409)
$$

$$
\mathbf{W}_N^* = \mathbf{W}_N^H \quad (410)
$$

如果 $W_N = e^{-j 2\pi / N}$，那么 [23]

$$
W_N^{m + N/2} = -W_N^m \quad (411)
$$

注意，离散傅里叶变换（DFT）矩阵是一个范德蒙德矩阵。循环矩阵和离散傅里叶变换（DFT）之间存在以下重要关系

$$
\mathbf{T}_C = \mathbf{W}_N^{-1} (\mathbf{I} \odot (\mathbf{W}_N \mathbf{t})) \mathbf{W}_N \quad (412)
$$

其中 $\mathbf{t} = [t_0, t_1, \cdots, t_{n-1}]^T$ 是 $\mathbf{T}_C$ 的第一行。

### 9.3 Hermitian矩阵和skew-Hermitian矩阵

一个矩阵 $\mathbf{A} \in \mathbb{C}^{m \times n}$ 被称为 Hermitian 如果

$$
\mathbf{A}^H = \mathbf{A}
$$

对于实值矩阵，Hermitian 和 symmetric 矩阵是等价的。

$$
\mathbf{A} \text{是 Hermitian} \iff \mathbf{x}^H \mathbf{A} \mathbf{x} \in \mathbb{R}, \quad \forall \mathbf{x} \in \mathbb{C}^{n \times 1} \quad (413)
$$

$$
\mathbf{A} \text{是 Hermitian} \iff \text{eig}(\mathbf{A}) \in \mathbb{R} \quad (414)
$$

注意

$$
\mathbf{A} = \mathbf{B} + i \mathbf{C}
$$

其中 $\mathbf{B}, \mathbf{C}$ 是 Hermitian，那么

$$
\mathbf{B} = \frac{\mathbf{A} + \mathbf{A}^H}{2}, \quad \mathbf{C} = \frac{\mathbf{A} - \mathbf{A}^H}{2i}
$$

#### 9.3.1 Skew-Hermitian

如果一个矩阵 $\mathbf{A}$ 被称为 skew-hermitian 如果

$$
\mathbf{A} = -\mathbf{A}^H
$$

对于实值矩阵，反厄米矩阵和反对称矩阵是等价的。

$$
\mathbf{A} \text{是 Hermitian} \iff i \mathbf{A} \text{是 skew-Hermitian} \quad (415)
$$

$$
\mathbf{A} \text{是 skew-Hermitian} \iff \mathbf{x}^H \mathbf{A} \mathbf{y} = -\mathbf{x}^H \mathbf{A}^H \mathbf{y}, \quad \forall \mathbf{x}, \mathbf{y} \quad (416)
$$

$$
\mathbf{A} \text{是 skew-Hermitian} \implies \text{eig}(\mathbf{A}) = i \lambda, \quad \lambda \in \mathbb{R} \quad (417)
$$

### 9.4 幂等矩阵

矩阵 A 是幂等矩阵，如果

$$
AA = A
$$

幂等矩阵 A 和 B，具有以下性质

$$
A^n = A, \text{对于 } n= 1,2,3, ... \quad (418)
$$

$$
I - A \text{ 是幂等的} \quad (419)
$$

$$
A^H \text{ 是幂等的} \quad (420)
$$

$$
I - A^H \text{ 是幂等的} \quad (421)
$$

$$
\text{如果 } AB = BA \Rightarrow AB \text{ 是幂等的} \quad (422)
$$

$$
\operatorname{rank}(A) = \operatorname{Tr}(A) \quad (423)
$$

$$
A(I - A) = 0 \quad (424)
$$

$$
(I - A)A = 0 \quad (425)
$$

$$
A^+ = A \quad (426)
$$

$$
f(sI + tA) = (I - A)f(s) + Af(s + t) \quad (427)
$$

注意 A – I 不一定是幂等的。

#### 9.4.1 零幂

如果矩阵 A 是零幂的，则

$$
A^2 = 0
$$

零幂矩阵具有以下性质：

$$
f(sI + tA) = If(s) + tAf'(s) \quad (428)
$$

#### 9.4.2 单位势

如果矩阵 A 是单位势的，则

$$
AA = I
$$

单位势矩阵具有以下性质：

$$
f(sI + tA) = [(I + A)f(s + t) + (I - A)f(s - t)]/2 \quad (429)
$$

### 9.5 正交矩阵

如果一个方阵 Q 是正交的，当且仅当，

$$
Q^T Q = QQ^T = I
$$

然后 Q 具有以下特性

- 它的特征值位于单位圆上。
- 它的特征向量是酉的，即长度为一。
- 正交矩阵的逆矩阵也是正交的。

#### 正交矩阵 Q 的基本性质

$$Q^{-1} = Q^T$$
$$Q^{-T} = Q$$
$$QQ^T = I$$
$$Q^TQ = I$$
$$\det(Q) = \pm 1$$

#### 9.5.1 正交对称

一个同时正交和对称的矩阵被称为正交对称矩阵[20]。因此，$\mathbf{Q}^T_+ \mathbf{Q}_+ = \mathbf{I}$

$$
Q_+ = Q_+^T \quad (431)
$$

正交对称矩阵的幂由以下规则给出

$$
Q_+^k = \frac{1 + (-1)^k}{2} \mathbf{I} + \frac{1 + (-1)^{k+1}}{2} \mathbf{Q}_+ \quad (432)
$$

$$
= \frac{1 + \cos(k\pi)}{2} \mathbf{I} + \frac{1 - \cos(k\pi)}{2} \mathbf{Q}_+ \quad (433)
$$

#### 9.5.2 正交斜对称

一个同时正交和反对称的矩阵被称为正交斜对称矩阵[20]。因此，$\mathbf{Q}^H_- \mathbf{Q}_- = \mathbf{I}$

$$
Q_- = -Q_-^H \quad (435)
$$

正交斜对称矩阵的幂由以下规则给出

$$
Q_-^k = \frac{i^k + (-i)^k}{2} \mathbf{I} - i \frac{i^k - (-i)^k}{2} \mathbf{Q}_- \quad (436)
$$

$$
= \cos(k \frac{\pi}{2}) \mathbf{I} + \sin(k \frac{\pi}{2}) \mathbf{Q}_- \quad (437)
$$

#### 9.5.3 分解

一个方阵 A 总是可以写成一个对称矩阵 $\mathbf{A}_+$ 和一个反对称矩阵 $\mathbf{A}_-$ 的和

$$
A = A_+ + A_- \quad (438)
$$

### 9.6 正定和半正定矩阵

#### 9.6.1 定义

矩阵 A 是正定的当且仅当

$$
\mathbf{x}^T \mathbf{A} \mathbf{x} > 0, \quad \forall \mathbf{x} \neq \mathbf{0} \quad (439)
$$

矩阵 A 是半正定的当且仅当

$$
\mathbf{x}^T \mathbf{A} \mathbf{x} \geq 0, \quad \forall \mathbf{x} \quad (440)
$$

注意，如果 A 是正定的，则 A 也是半正定的。

#### 9.6.2 特征值

以下关于特征值成立：

$$
\begin{aligned}
\textbf{A} \text{正定} & \Leftrightarrow \text{特征值} \left( \frac{\mathbf{A}+\mathbf{A}^H}{2} \right) > 0 \\
\textbf{A} \text{半正定} & \Leftrightarrow \text{特征值} \left( \frac{\mathbf{A}+\mathbf{A}^H}{2} \right) \geq 0
\end{aligned} \quad (441)
$$

#### 9.6.3 迹

以下关于迹成立：

$$
\begin{aligned}
\textbf{A} \text{正定} & \Rightarrow \operatorname{Tr}(\mathbf{A}) > 0 \\
\textbf{A} \text{半正定} & \Rightarrow \operatorname{Tr}(\mathbf{A}) \geq 0
\end{aligned} \quad (442)
$$

#### 9.6.4 逆

如果 $\mathbf{A}$ 是正定的，则 $\mathbf{A}$ 可逆且 $\mathbf{A}^{-1}$ 也是正定的。

#### 9.6.5 对角线

如果 $\mathbf{A}$ 是正定的，则 $A_{ii} > 0, \; \forall i$。

#### 9.6.6 分解 I

矩阵 $\mathbf{A}$ 是秩为 $r$ 的半正定矩阵 $\Leftrightarrow$ 存在一个秩为 $r$ 的矩阵 $\mathbf{B}$ 使得 $\mathbf{A} = \mathbf{B}\mathbf{B}^T$。

矩阵 $\mathbf{A}$ 是正定的 $\Leftrightarrow$ 存在可逆矩阵 $\mathbf{B}$ 使得 $\mathbf{A} = \mathbf{B}\mathbf{B}^T$。

#### 9.6.7 分解 II

假设 $\mathbf{A}$ 是一个 $n \times n$ 半正定矩阵，那么存在一个 $n \times r$ 秩为 $r$ 的矩阵 $\mathbf{B}$ 使得 $\mathbf{B}^T \mathbf{A} \mathbf{B} = \mathbf{I}$。

#### 9.6.8 零方程

假设 $\mathbf{A}$ 是半正定的，那么 $\mathbf{X}^T \mathbf{A} \mathbf{X} = 0 \Rightarrow \mathbf{A}\mathbf{X} = 0$。

#### 9.6.9 乘积的秩

假设 $\mathbf{A}$ 是正定的，那么 $\operatorname{rank}(\mathbf{B}\mathbf{A}\mathbf{B}^T) = \operatorname{rank}(\mathbf{B})$。

#### 9.6.10 正定性质

如果 $\mathbf{A}$ 是一个 $n \times n$ 正定矩阵， $\mathbf{B}$ 是一个 $r \times n$ 秩为 $r$ 的矩阵，那么 $\mathbf{B}\mathbf{A}\mathbf{B}^T$ 是正定的。

#### 9.6.11 外积

如果 $\mathbf{X}$ 是一个 $n \times r$ 的矩阵，其中 $n \leq r$ 且 $\operatorname{rank}(\mathbf{X}) = n$，则 $\mathbf{X}\mathbf{X}^T$ 是正定的。

#### 9.6.12 小扰动

如果 $\mathbf{A}$ 是正定的且 $\mathbf{B}$ 是对称的，则对于足够小的 $t$， $\mathbf{A} - t\mathbf{B}$ 是正定的。

#### 9.6.13 Hadamard不等式

如果 $\mathbf{A}$ 是一个正定或半正定矩阵，则

$$\det(\mathbf{A}) \leq \prod_{i} A_{ii}$$

参见[15, pp.477]

#### 9.6.14 Hadamard乘积关系

假设 $\mathbf{P} = \mathbf{A}\mathbf{A}^T$ 和 $\mathbf{Q} = \mathbf{B}\mathbf{B}^T$ 是半正定矩阵，则有

$$\mathbf{P} \circ \mathbf{Q} = \mathbf{R}\mathbf{R}^T$$

其中 $\mathbf{R}$ 的列按以下方式构造： $\mathbf{r}_{i+(j-1)N_A} = $ 一个 $i \circ$ 一个 $j$， 对于 $i = 1, 2, ..., N_A$ 和 $j = 1, 2, ..., N_B$。 结果尚未发表，但由 Pavel Sakov 和 Craig Bishop 报道。

### 9.7 单入口矩阵

#### 9.7.1 定义

单元素矩阵 $\mathbf{J}^{ij} \in \mathbb{R}^{n \times n}$ 被定义为除了在 $(i, j)$ 处为 1 之外，其他地方都为零的矩阵。在一个 $4 \times 4$ 的例子中，可能会有

$$\mathbf{J}^{23} = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix} \tag{443}$$

当处理涉及矩阵的表达式的导数时，单元素矩阵非常有用。

#### 9.7.2 交换和零

假设 $\mathbf{A}$ 为 $n \times m$， $\mathbf{J}^{ij}$ 为 $m \times p$

$$\mathbf{A}\mathbf{J}^{ij} = \begin{bmatrix} \mathbf{0} & \mathbf{0} & ... & \mathbf{A}_{i} & ... & \mathbf{0} \end{bmatrix} \tag{444}$$

即一个零矩阵，其中第 $j$ 列用 $\mathbf{A}$ 的第 $i$ 列代替。假设 $\mathbf{A}$ 是一个 $n \times m$ 的矩阵， $\mathbf{J}^{ij}$ 是一个 $p \times n$ 的矩阵

$$\mathbf{J}^{ij}\mathbf{A} = \begin{bmatrix} \mathbf{0} \\ \vdots \\ \mathbf{0} \\ \mathbf{A}_{j} \\ \mathbf{0} \\ \vdots \\ \mathbf{0} \end{bmatrix} \tag{445}$$

即一个 $p \times m$ 的零矩阵，其中第 $j$ 行用 $\mathbf{A}$ 的第 $i$ 行代替。

#### 9.7.3 重写元素的乘积

$$
\begin{aligned}
A_{ki}B_{ji} &= (\text{A的第}i\text{行乘以 B的第}j\text{列的第}ki\text{个元素} = (\mathbf{A}\mathbf{J}^{ij}\mathbf{B})\text{的第}ki\text{个元素} & (446) \\
A_{ik}B_{ji} &= (\text{A的第}i\text{行乘以 B的第}j\text{列的转置})\text{的第}ki\text{个元素} = (\text{A的转置}\mathbf{J}^{ij}\mathbf{B}\text{的}) & (447) \\
A_{ki}B_{ji} &= (\text{A的第}i\text{行乘以 B的第}j\text{列})\text{的第}ki\text{个元素} = (\text{A的转置}\mathbf{J}^{ij}\mathbf{B} & (448) \\
A_{ki}B_{lj} &= (\mathbf{A}\mathbf{e}_i\mathbf{e}_j^T\mathbf{B}^T)_{kl} = (\mathbf{A}\mathbf{J}^{ij}\mathbf{B}^T)_{kl} & (449)
\end{aligned}
$$

#### 9.7.4 单元素矩阵的性质

- 如果 $i = j$

$$
\begin{aligned}
\mathbf{J}^{ij}\mathbf{J}^{ij} &= \mathbf{J}^{ij} & (\mathbf{J}^{ij})^T(\mathbf{J}^{ij})^T &= \mathbf{J}^{ij} \\
\mathbf{J}^{ij}(\mathbf{J}^{ij})^T &= \mathbf{J}^{ij} & (\mathbf{J}^{ij})^T\mathbf{J}^{ij} &= \mathbf{J}^{ij}
\end{aligned}
$$

- 如果 $i \neq j$

$$
\begin{aligned}
\mathbf{J}^{ij}\mathbf{J}^{ij} &= \mathbf{0} & (\mathbf{J}^{ij})^T(\mathbf{J}^{ij})^T &= \mathbf{0} \\
\mathbf{J}^{ij}(\mathbf{J}^{ij})^T &= \mathbf{J}^{ii} & (\mathbf{J}^{ij})^T\mathbf{J}^{ij} &= \mathbf{J}^{jj}
\end{aligned}
$$

#### 9.7.5 标量表达式中的单元素矩阵

假设 $\mathbf{A}$ 是 $n \times m$ 的矩阵，$\mathbf{J}$ 是 $m \times n$ 的矩阵，则

$$\mathrm{Tr}(\mathbf{A}\mathbf{J}^{ij}) = \mathrm{Tr}(\mathbf{J}^{ij}\mathbf{A}) = (\mathbf{A}^T)_{ij} \qquad (450)$$

假设 $\mathbf{A}$ 是 $n \times n$ 的矩阵, $\mathbf{J}$ 是 $n \times m$ 的矩阵, $\mathbf{B}$ 是 $m \times n$ 的矩阵, 那么

$$
\begin{aligned}
\mathrm{Tr}(\mathbf{A}\mathbf{J}^{ij}\mathbf{B}) &= (\mathbf{A}^T\mathbf{B}^T)_{ij} & (451) \\
\mathrm{Tr}(\mathbf{A}\mathbf{J}^{ji}\mathbf{B}) &= (\mathbf{B}\mathbf{A})_{ij} & (452) \\
\mathrm{Tr}(\mathbf{A}\mathbf{J}^{ij}\mathbf{J}^{ji}\mathbf{B}) &= \mathrm{diag}(\mathbf{A}^T\mathbf{B}^T)_{ij} & (453)
\end{aligned}
$$

假设 $\mathbf{A}$ 是 $n \times n$ 的矩阵, $\mathbf{J}^{ij}$ 是 $n \times m$ 的矩阵, $\mathbf{B}$ 是 $m \times n$ 的矩阵, 那么

$$
\begin{aligned}
\mathbf{x}^T\mathbf{A}\mathbf{J}^{ij}\mathbf{B}\mathbf{x} &= (\mathbf{A}^T\mathbf{x}\mathbf{x}^T\mathbf{B}^T)_{ij} & (454) \\
\mathbf{x}^T\mathbf{A}\mathbf{J}^{ij}\mathbf{J}^{ji}\mathbf{B}\mathbf{x} &= \mathrm{diag}(\mathbf{A}^T\mathbf{x}\mathbf{x}^T\mathbf{B}^T)_{ij} & (455)
\end{aligned}
$$

#### 9.7.6 结构矩阵

结构矩阵的定义如下

$$\frac{\partial \mathbf{A}}{\partial A_{ij}} = \mathbf{S}^{ij} \qquad (456)$$

如果 $\mathbf{A}$ 没有特殊结构，则

$$\mathbf{S}^{ij} = \mathbf{J}^{ij} \qquad (457)$$

如果 $\mathbf{A}$ 是对称的

$$\mathbf{S}^{ij} = \mathbf{J}^{ij} + \mathbf{J}^{ji} - \mathbf{J}^{ij}\mathbf{J}^{ij} \qquad (458)$$

### 9.8 对称矩阵，反对称矩阵

#### 9.8.1 对称矩阵

如果矩阵 A是对称的

$$\mathbf{A} = \mathbf{A}^T \tag{459}$$

对称矩阵具有许多重要的性质，例如它们的特征值是实数，特征向量正交。

#### 9.8.2 反对称矩阵/斜对称矩阵

反对称矩阵也被称为斜对称矩阵。它具有以下定义的属性

$$\mathbf{A} = -\mathbf{A}^T \tag{460}$$

由此可见，反对称矩阵的对角线始终为零。n × n的反对称矩阵还具有以下属性

$$\begin{aligned}
\det(\mathbf{A}^{T}) &= \det(-\mathbf{A}) = (-1)^{n} \det(\mathbf{A}) \\
-\det(\mathbf{A}) &= \det(-\mathbf{A}) = 0, \quad \text{if } n \text{ is odd}
\end{aligned} \tag{461} \tag{462}$$

反对称矩阵的特征值位于虚轴上，而特征向量是酉的。

#### 9.8.3 分解

一个方阵 A总是可以写成一个对称矩阵 A_+和一个反对称矩阵 A_-的和

$$\mathbf{A} = \mathbf{A}_{+} + \mathbf{A}_{-} \tag{463}$$

这样的分解可以是

$$\mathbf{A} = \frac{\mathbf{A} + \mathbf{A}^{T}}{2} + \frac{\mathbf{A} - \mathbf{A}^{T}}{2} = \mathbf{A}_{+} + \mathbf{A}_{-} \tag{464}$$

### 9.9 Toeplitz矩阵

Toeplitz矩阵 T是一种每个对角线上的元素都相同的矩阵。在方阵的情况下，它具有以下结构：

$$\mathbf{T} = \left[\begin{array}{cccc}
t_{11} & t_{12} & \cdots & t_{1n} \\
t_{21} & \ddots & \ddots & \vdots \\
\vdots & \ddots & \ddots & t_{12} \\
t_{n1} & \cdots & t_{21} & t_{11}
\end{array}\right] = \left[\begin{array}{cccc}
t_{0} & t_{1} & \cdots & t_{n-1} \\
t_{-1} & \ddots & \ddots & \vdots \\
\vdots & \ddots & \ddots & t_{1} \\
t_{-(n-1)} & \cdots & t_{-1} & t_{0}
\end{array}\right] \tag{465}$$

一个Toeplitz矩阵是对称的。如果一个矩阵是对称的（或正交对称的），这意味着该矩阵关于其东北-西南对角线（反对角线）对称[12]。对称矩阵是更大的矩阵类别，因为对称矩阵不一定具有Toeplitz结构。这是一些特殊情况的Toeplitz矩阵。对称Toeplitz矩阵的表示为：

$$\mathbf{T} = \begin{bmatrix} t_0 & t_1 & \cdots & t_{n-1} \\ t_1 & \ddots & \ddots & \vdots \\ \vdots & \ddots & \ddots & t_1 \\ t_{n-1} & \cdots & t_1 & t_0 \end{bmatrix} \quad (466)$$

循环Toeplitz矩阵：

$$\mathbf{T}_C = \begin{bmatrix} t_0 & t_1 & \cdots & t_{n-1} \\ t_{n-1} & \ddots & \ddots & \vdots \\ \vdots & \ddots & \ddots & t_1 \\ t_1 & \cdots & t_{n-1} & t_0 \end{bmatrix} \quad (467)$$

上三角Toeplitz矩阵：

$$\mathbf{T}_U = \begin{bmatrix} t_0 & t_1 & \cdots & t_{n-1} \\ 0 & \ddots & \ddots & \vdots \\ \vdots & \ddots & \ddots & t_1 \\ 0 & \cdots & 0 & t_0 \end{bmatrix}, \quad (468)$$

和下三角Toeplitz矩阵：

$$\mathbf{T}_L = \begin{bmatrix} t_0 & 0 & \cdots & 0 \\ t_{-1} & \ddots & \ddots & \vdots \\ \vdots & \ddots & \ddots & 0 \\ t_{-(n-1)} & \cdots & t_{-1} & t_0 \end{bmatrix} \quad (469)$$

#### 9.9.1 Toeplitz矩阵的性质

Toeplitz矩阵具有一些计算优势。两个Toeplitz矩阵的加法可以在 $\mathcal{O}(n)$ 次浮点运算中完成，两个Toeplitz矩阵的乘法可以在 $\mathcal{O}(n \ln n)$ 次浮点运算中完成。Toeplitz方程组可以在 $\mathcal{O}(n^2)$ 次浮点运算中求解。正定Toeplitz矩阵的逆矩阵也可以在 $\mathcal{O}(n^2)$ 次浮点运算中找到。Toeplitz矩阵的逆矩阵是对称的。两个下三角Toeplitz矩阵的乘积是一个Toeplitz矩阵。有关Toeplitz矩阵和循环矩阵的更多信息可以在[13, 7]中找到。

### 9.10 过渡矩阵

一个方阵 $\mathbf{P}$ 是一个过渡矩阵，也被称为随机矩阵或概率矩阵，如果

$$0 \leq (\mathbf{P})_{ij} \leq 1, \quad \sum_j (\mathbf{P})_{ij} = 1$$

过渡矩阵通常描述了从状态 $i$ 到状态 $j$ 在一步中移动的概率，并且与马尔可夫过程密切相关。过渡矩阵具有以下属性

$$\text{Prob}[i \rightarrow j \text{ 在1步中}] = (\mathbf{P})_{ij} \tag{470}$$

$$\text{Prob}[i \rightarrow j \text{ 在2步中}] = (\mathbf{P}^2)_{ij} \tag{471}$$

$$\text{Prob}[i \rightarrow j \text{ 在} k \text{步中}] = (\mathbf{P}^k)_{ij} \tag{472}$$

$$\text{如果所有行都相同} \quad \Rightarrow \mathbf{P}^n = \mathbf{P} \tag{473}$$

$$\alpha \mathbf{P} = \alpha, \quad \alpha \text{被称为不变} \tag{474}$$

其中 \(\alpha\) 是所谓的稳态概率向量，即 \(0 \le \alpha_i \le 1\) 和 \(\sum_i \alpha_i = 1\)。

### 9.11 单位矩阵，排列和移位

#### 9.11.1 单位向量

设 \(\mathbf{e}_i \in \mathbb{R}^{n \times 1}\) 为第 \(i\) 个单位向量，即在所有条目中都为零，除了第 \(i\) 个条目为1。

#### 9.11.2 行和列

$$\mathbf{A} \text{的第}i\text{行} = \mathbf{e}_i^T \mathbf{A} \tag{475}$$

$$\mathbf{A} \text{的第}j\text{列} = \mathbf{A} \mathbf{e}_j \tag{476}$$

#### 9.11.3 排列

设 \(\mathbf{P}\) 为某个排列矩阵，例如

$$\mathbf{P} = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} \mathbf{e}_2 & \mathbf{e}_1 & \mathbf{e}_3 \end{bmatrix} = \begin{bmatrix} \mathbf{e}_2^T \\ \mathbf{e}_1^T \\ \mathbf{e}_3^T \end{bmatrix} \tag{477}$$

对于排列矩阵，有以下性质

$$\mathbf{P} \mathbf{P}^T = \mathbf{I} \tag{478}$$

以及

$$\mathbf{A} \mathbf{P} = \begin{bmatrix} \mathbf{A} \mathbf{e}_2 & \mathbf{A} \mathbf{e}_1 & \mathbf{A} \mathbf{e}_3 \end{bmatrix} \qquad \mathbf{P} \mathbf{A} = \begin{bmatrix} \mathbf{e}_2^T \mathbf{A} \\ \mathbf{e}_1^T \mathbf{A} \\ \mathbf{e}_3^T \mathbf{A} \end{bmatrix} \tag{479}$$

也就是说，第一个矩阵的列是 \(\mathbf{A}\) 的列按照排列顺序排列，而第二个矩阵的行是 \(\mathbf{A}\) 的行按照排列顺序排列。

#### 9.11.4 平移、移动或滞后算子

设 \(\mathbf{L}\) 表示 \(4 \times 4\) 示例中定义的滞后（或“平移”或“移动”）算子

$$\mathbf{L} = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{bmatrix} \tag{480}$$即一个零矩阵，其对角线上为1，$(\mathbf{L})_{ij} = \delta_{i, j+1}$。对于一些信号 $\mathbf{x}$，其中 $t=1, \ldots, N$，滞后算子的n次幂会改变索引，即

$$(\mathbf{L}^n\mathbf{x})_t = \begin{cases} 0 & \text{对于 } t = 1, \dots, n \\ x_{t-n} & \text{对于 } t = n+1, \ldots, N, \text{滞后算子的n次幂会将索引向后移动n个位置} \end{cases}$$

一个相关但略有不同的矩阵是在4x4示例中定义的 “循环平移” 算子

$$\hat{\mathbf{L}} = \begin{bmatrix} 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{bmatrix}$$

即一个矩阵，其定义为 $(\hat{\mathbf{L}})_{ij} = \delta_{i, j+1} + \delta_{i, 1}\delta_{j, \text{dim}(\mathbf{L})}$。对于一个信号 $\mathbf{x}$，它的作用是

$$(\hat{\mathbf{L}}^n\mathbf{x})_t = x_{t'}, \quad t' = [(t - n) \mod N] + 1$$

也就是说，$\hat{\mathbf{L}}$ 就像移位运算符 $\mathbf{L}$ 一样，只是它将信号 “包裹” 起来，就像周期性地移动（用信号的末尾替换零值）。请注意，$\hat{\mathbf{L}}$ 是可逆的和正交的，即

$$\hat{\mathbf{L}}^{-1} = \hat{\mathbf{L}}^T$$

### 9.12 Vandermonde矩阵

Vandermonde矩阵的形式为[15]

$$\mathbf{V} = \begin{bmatrix} 1 & v_1 & v_1^2 & \cdots & v_1^{n-1} \\ 1 & v_2 & v_2^2 & \cdots & v_2^{n-1} \\ \vdots & \vdots & \vdots & & \vdots \\ 1 & v_n & v_n^2 & \cdots & v_n^{n-1} \end{bmatrix}.$$

$\mathbf{V}$ 的转置也被称为范德蒙德矩阵。行列式由[29]给出

$$\det \mathbf{V} = \prod_{i>j}(v_i - v_j)$$

## 10 函数和运算符

### 10.1 函数和级数

#### 10.1.1 有限级数

$(X^n - I)(X - I)^{-1} = I + X + X^2 + \ldots + X^{n-1}$

#### 10.1.2 标量函数的泰勒展开

考虑一些以向量x为参数的标量函数 f( x)。

我们可以围绕 x0进行泰勒展开

$f(\mathbf{x}) \cong f(\mathbf{x}_0) + \mathbf{g}(\mathbf{x}_0)^T(\mathbf{x} - \mathbf{x}_0) + \frac{1}{2}(\mathbf{x} - \mathbf{x}_0)^T \mathbf{H}(\mathbf{x}_0)(\mathbf{x} - \mathbf{x}_0)$

其中

$\mathbf{g}(\mathbf{x}_0) = \left. \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \right|_{\mathbf{x}_0} \quad \mathbf{H}(\mathbf{x}_0) = \left. \frac{\partial^2 f(\mathbf{x})}{\partial \mathbf{x} \partial \mathbf{x}^T} \right|_{\mathbf{x}_0}$

#### 10.1.3 无穷级数矩阵函数

对于一维解析函数，可以通过无穷级数为方阵 X定义一个矩阵函数

$\mathbf{f}(\mathbf{X}) = \sum_{n=0}^{\infty} c_n \mathbf{X}^n$

假设极限存在且有限。如果系数 cn满足 $\sum_n c_n x^n < \infty$，则可以证明上述级数存在且有限，参见[1]。因此，对于任何解析函数 f(x)，都存在一个相应的矩阵函数 f(x)通过泰勒展开构造。利用这一点，可以证明以下结果：

- 1) 矩阵 A是其特征多项式的零点[1]：
$p(\lambda) = \det(\mathbf{I}\lambda - \mathbf{A}) = \sum_n c_n \lambda^n \quad \Rightarrow \quad p(\mathbf{A}) = \mathbf{0}$

- 2) 如果 A是方阵，则成立 [1]
$\mathbf{A} = \mathbf{U}\mathbf{B}\mathbf{U}^{-1} \quad \Rightarrow \quad \mathbf{f}(\mathbf{A}) = \mathbf{U}\mathbf{f}(\mathbf{B})\mathbf{U}^{-1}$

- 3) 在使用幂级数时，一个有用的事实是
$\mathbf{A}^n \rightarrow \mathbf{0} \text{当} n \rightarrow \infty \quad \text{if} \quad |\mathbf{A}| < 1$

#### 10.1.4 身份和交换

对于一个解析矩阵函数 f(X)，有以下关系成立

$\mathbf{f}(\mathbf{A}\mathbf{B})\mathbf{A} = \mathbf{A}\mathbf{f}(\mathbf{B}\mathbf{A})$

参见 B.1.2 以获取证明。

#### 10.1.5 指数矩阵函数

类似于普通标量指数函数，可以定义指数和对数矩阵函数：

$e^{\mathbf{A}} = \sum_{n=0}^{\infty} \frac{1}{n!} \mathbf{A}^n = \mathbf{I} + \mathbf{A} + \frac{1}{2} \mathbf{A}^2 + \ldots \quad (494)$

$e^{-\mathbf{A}} = \sum_{n=0}^{\infty} \frac{1}{n!} (-1)^n \mathbf{A}^n = \mathbf{I} - \mathbf{A} + \frac{1}{2} \mathbf{A}^2 - \ldots \quad (495)$

$e^{t\mathbf{A}} = \sum_{n=0}^{\infty} \frac{1}{n!} (t\mathbf{A})^n = \mathbf{I} + t\mathbf{A} + \frac{1}{2} t^2 \mathbf{A}^2 + \ldots \quad (496)$

$\ln(\mathbf{I} + \mathbf{A}) = \sum_{n=1}^{\infty} \frac{(-1)^{n-1}}{n} \mathbf{A}^n = \mathbf{A} - \frac{1}{2} \mathbf{A}^2 + \frac{1}{3} \mathbf{A}^3 - \ldots \quad (497)$

指数函数的一些性质[1]

$e^{\mathbf{A}} e^{\mathbf{B}} = e^{\mathbf{A}+\mathbf{B}} \quad \text{if} \quad \mathbf{A}\mathbf{B} = \mathbf{B}\mathbf{A} \quad (498)$

$(e^{\mathbf{A}})^{-1} = e^{-\mathbf{A}} \quad (499)$

$\frac{d}{dt} e^{t\mathbf{A}} = \mathbf{A} e^{t\mathbf{A}} = e^{t\mathbf{A}} \mathbf{A}, \quad t \in \mathbb{R} \quad (500)$

$\frac{d}{dt} \text{Tr}(e^{t\mathbf{A}}) = \text{Tr}(\mathbf{A} e^{t\mathbf{A}}) \quad (501)$

$\det(e^{\mathbf{A}}) = e^{\text{Tr}(\mathbf{A})} \quad (502)$

#### 10.1.6 三角函数

$\sin(\mathbf{A}) = \sum_{n=0}^{\infty} \frac{(-1)^n \mathbf{A}^{2n+1}}{(2n+1)!} = \mathbf{A} - \frac{1}{3!} \mathbf{A}^3 + \frac{1}{5!} \mathbf{A}^5 - \ldots \quad (503)$

$\cos(\mathbf{A}) = \sum_{n=0}^{\infty} \frac{(-1)^n \mathbf{A}^{2n}}{(2n)!} = \mathbf{I} - \frac{1}{2!} \mathbf{A}^2 + \frac{1}{4!} \mathbf{A}^4 - \ldots \quad (504)$

### 10.2 Kronecker和Vec运算符

#### 10.2.1 克罗内克积

一个 m × n矩阵 A和一个 r × q矩阵 B的克罗内克积是一个 mr × nq 矩阵， A ⊗ B 定义为

$\mathbf{A} \otimes \mathbf{B} = \begin{bmatrix} A_{11} \mathbf{B} & A_{12} \mathbf{B} & \dots & A_{1n} \mathbf{B} \\ A_{21} \mathbf{B} & A_{22} \mathbf{B} & \dots & A_{2n} \mathbf{B} \\ \vdots & \vdots & \ddots & \vdots \\ A_{m1} \mathbf{B} & A_{m2} \mathbf{B} & \dots & A_{mn} \mathbf{B} \end{bmatrix} \quad (505)$

克罗内克积具有以下性质（见[19]）

- A ⊗ (B + C) = A ⊗ B + A ⊗ C        (506)
- A ⊗ B = B ⊗ A      一般来说不成立         (507)
- A ⊗ (B ⊗ C) = (A ⊗ B) ⊗ C            (508)
- (α_A A ⊗ α_B B) = α_A α_B (A ⊗ B)    (509)
- (A ⊗ B)^T = A^T ⊗ B^T                (510)
- (A ⊗ B)(C ⊗ D) = AC ⊗ BD            (511)
- (A ⊗ B)^{-1} = A^{-1} ⊗ B^{-1}        (512)
- (A ⊗ B)^{+} = A^{+} ⊗ B^{+}            (513)
- rank(A ⊗ B) = rank(A) rank(B)        (514)
- Tr(A ⊗ B) = Tr(A) Tr(B) = Tr(Λ_A ⊗ Λ_B)  (515)
- det(A ⊗ B) = det(A)^{rank(B)} det(B)^{rank(A)}  (516)
- {eig(A ⊗ B)} = {eig(B ⊗ A)}   如果 A, B是方阵  (517)
- {eig(A ⊗ B)} = {eig(A) eig(B)^T}      (518)
- 如果 A, B是对称的方阵
- eig(A ⊗ B) = eig(A) ⊗ eig(B)          (519)

其中 {λ_i}表示值 λ_i的集合，即无特定顺序或结构的值， Λ_A表示具有特征值的对角矩阵 A。

#### 10.2.2 向量运算符

向量运算符应用于矩阵 A将列堆叠成向量，即对于一个2 ×2的矩阵

向量运算符的性质包括（参见[19]）

- vec(AXB) = (B^T ⊗ A) vec(X)        (520)
- Tr(A^T B) = vec(A)^T vec(B)          (521)
- vec(A + B) = vec(A) + vec(B)         (522)
- vec(α A) = α · vec(A)                (523)
- a^T X B X^T c = vec(X)^T (B ⊗ c a^T) vec(X)  (524)

参见 B.1.1 以证明等式 524。

### 10.3 向量范数

#### 10.3.1 例子

$||\mathbf{x}||_{1} = \sum_{i} |x_{i}|$ (525)

$||\mathbf{x}||_{2}^{2} = \mathbf{x}^{H}\mathbf{x}$ (526)

$||\mathbf{x}||_{p} = \left[ \sum_{i} |x_{i}|^{p} \right]^{1/p}$ (527)

$||\mathbf{x}||_{\infty} = \max_{i} |x_{i}|$ (528)

进一步阅读，例如 [12, p. 52]

### 10.4 矩阵范数

#### 10.4.1 定义

矩阵范数是一个满足

$||\mathbf{A}|| \geq 0$的映射 (529)

$||\mathbf{A}|| = 0 \Leftrightarrow \mathbf{A} = \mathbf{0}$ (530)

$||c\mathbf{A}|| = |c|\,||\mathbf{A}||, \quad c \in \mathbb{R}$ (531)

$||\mathbf{A} + \mathbf{B}|| \leq ||\mathbf{A}|| + ||\mathbf{B}||$ (532)

#### 10.4.2 引导范数或算子范数

引导范数是由向量范数引导的矩阵范数，由以下公式定义

$||\mathbf{A}|| = \sup\{||\mathbf{A}\mathbf{x}|| \mid ||\mathbf{x}|| = 1\}$ (533)

左边的$||\cdot||$表示引导矩阵范数，而右边的$||\cdot||$表示向量范数。对于引导范数，有$||\mathbf{I}|| = 1$

$||\mathbf{A}\mathbf{x}|| \leq ||\mathbf{A}||\cdot||\mathbf{x}||$, 对于所有 $\mathbf{A}, \mathbf{x}$ (535)

$||\mathbf{A}\mathbf{B}|| \leq ||\mathbf{A}||\cdot||\mathbf{B}||$, 对于所有 $\mathbf{A}, \mathbf{B}$ (536)

#### 10.4.3 例子

$||\mathbf{A}||_{1} = \max_{j} \sum_{i} |A_{ij}|$ (537)

$||\mathbf{A}||_{2} = \sqrt{\max\mathrm{eig}(\mathbf{A}^{H}\mathbf{A})}$ (538)

$||\mathbf{A}||_{p} = \left(\max_{||\mathbf{x}||_{p}=1} ||\mathbf{A}\mathbf{x}||_{p}\right)^{1/p}$ (539)

$||\mathbf{A}||_{\infty} = \max_{i} \sum_{j} |A_{ij}|$ (540)

$||\mathbf{A}||_{F} = \sqrt{\sum_{i,j} |A_{ij}|^{2}} = \sqrt{\mathrm{Tr}(\mathbf{A}\mathbf{A}^{H})}$ (Frobenius) (541)

$\|A\|_{\max} = \max_{ij} |A_{ij}|$ (542)
$\|A\|_{\text{KF}} = \|\text{sing}(A)\|_1$ (Ky Fan) (543)
其中 $\text{sing}(A)$ 是矩阵 $A$ 的奇异值向量。

#### 10.4.4 不等式

E. H. Rasmussen 在尚未发表的资料中推导和收集了以下不等式。它们被整理在下表中，假设 $A$ 是一个 $m \times n$ 的矩阵，$d= \text{rank}(A)$

|                  | $\|A\|_{\max}$ | $\|A\|_1$ | $\|A\|_{\infty}$ | $\|A\|_2$ | $\|A\|_F$ | $\|A\|_{\text{KF}}$ |
| :--------------- | :------------- | :-------- | :--------------- | :-------- | :-------- | :------------------ |
| $\|A\|_{\max}$   | 1              | 1         | 1                | 1         | 1         | 1                   |
| $\|A\|_1$        | $m$            | $n$       | $m$              | $\sqrt{n}$| $\sqrt{n}$| $\sqrt{n}$          |
| $\|A\|_{\infty}$ | $n$            | $n$       | $m$              | $\sqrt{m}$| $\sqrt{m}$| $\sqrt{m}$          |
| $\|A\|_2$        | $\sqrt{m}$     | $\sqrt{n}$| $\sqrt{m}$       | 1         | 1         | 1                   |
| $\|A\|_F$        | $\sqrt{m}$     | $\sqrt{n}$| $\sqrt{m}$       | $\sqrt{d}$| 1         | 1                   |
| $\|A\|_{\text{KF}}$| $m$           | $n$       | $m$              | $d$       | $\sqrt{d}$| 1                   |

这些应该被理解为，例如

$\|A\|_2 \leq \sqrt{m} \cdot \|A\|_{\infty}$ (544)

#### 10.4.5 条件数

矩阵 $A$ 的2范数等于 $\sqrt{(\max(\text{eig}(A^T A)))}$ [12, p.57]。对于对称的、正定的矩阵，这可以简化为 $\max(\text{eig}(A))$ 基于2范数的条件数因此简化为

$\|A\|_2 \|A^{-1}\|_2 = \max(\text{eig}(A)) \max(\text{eig}(A^{-1})) = \frac{\max(\text{eig}(A))}{\min(\text{eig}(A))}$ (545)

### 10.5 秩

#### 10.5.1 斯尔维斯特不等式

如果 $A$ 是 $m \times n$，$B$ 是 $n \times r$，那么

$\text{rank}(A) + \text{rank}(B) - n \leq \text{rank}(AB) \leq \min\{\text{rank}(A), \text{rank}(B)\}$ (546)

### 10.6 包含Dirac Delta函数的积分

假设 $A$ 是方阵，那么

$\int p(s)\delta(\mathbf{x} - A\mathbf{s})ds = \frac{1}{\det(A)} p(A^{-1}\mathbf{x})$ (547)

假设 $A$ 是“欠定”的，即“高瘦”的，那么

$\int p(s)\delta(\mathbf{x} - A\mathbf{s})ds = \begin{cases} \frac{1}{\sqrt{\det(A^T A)}} p(A^{+}\mathbf{x}) & \text{如果 } \mathbf{x} = A A^{+} \mathbf{x} \\ 0 & \text{其他地方} \end{cases}$ (548)

见[9]

### 10.7 其他

对于任意的 A 都成立

$$
\text{rank}(A) = \text{rank}(A^T) = \text{rank}(AA^T) = \text{rank}(A^T A) \quad (549)
$$

它成立

$$
A\text{是正定的} \iff \text{存在} B\text{可逆，使得} A = BB^T \quad (550)
$$

## A.1 高斯分布

### A.1.1 密度

$$
p(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right) \quad (551)
$$

### A.1.2 归一化

$$
\int e^{-\frac{(x-\mu)^2}{2\sigma^2}} dx = \sqrt{2\pi\sigma^2} \quad (552)
$$

$$
\int e^{-(ax^2+bx+c)}dx = \sqrt{\frac{\pi}{a}} \exp\left[\frac{b^2-4ac}{4a}\right] \quad (553)
$$

$$
\int e^{c_2 x^2 + c_1 x + c_0} dx = \sqrt{\frac{\pi}{-c_2}} \exp\left[\frac{c_1^2 - 4c_2 c_0}{-4c_2}\right] \quad (554)
$$

### A.1.3 导数

$$
\frac{\partial p(x)}{\partial \mu} = p(x) \frac{(x - \mu)}{\sigma^2} \quad (555)
$$

$$
\frac{\partial \ln p(x)}{\partial \mu} = \frac{(x - \mu)}{\sigma^2} \quad (556)
$$

$$
\frac{\partial p(x)}{\partial \sigma} = p(x) \frac{1}{\sigma} \left[ \frac{(x - \mu)^2}{\sigma^2} - 1 \right] \quad (557)
$$

$$
\frac{\partial \ln p(x)}{\partial \sigma} = \frac{1}{\sigma} \left[ \frac{(x - \mu)^2}{\sigma^2} - 1 \right] \quad (558)
$$

### A.1.4 完成平方

$$
c_2 x^2 + c_1 x + c_0 = -c_2 (x - \mu)^2 + d
$$

$$
-c_2 = c_2, \quad \mu = -\frac{1}{2} \frac{c_1}{c_2}, \quad d = \frac{1}{4} \frac{c_1^2}{c_2} + c_0
$$

或

$$
c_2 x^2 + c_1 x + c_0 = \frac{1}{2\sigma^2}(x - \mu)^2 + d
$$

$$
\mu = \frac{-c_1}{2c_2}, \quad \sigma^2 = \frac{-1}{2c_2}, \quad d = c_0 - \frac{c_1^2}{4c_2}
$$

### A.1.5 矩阵的矩

如果密度由以下方式表示

$$
p(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left[-\frac{(x-\mu)^2}{2\sigma^2}\right] \quad \text{或者} \quad p(x) = C \exp(c_2 x^2 + c_1 x) \quad (559)
$$

那么前几个基本矩为

## A.2 一维高斯混合

### A.2.1 密度和归一化

$$
p(x) = \sum_{k}^{K} \frac{\rho_k}{\sqrt{2\pi\sigma_k^2}} \exp \left[ -\frac{1}{2} \frac{(x - \mu_k)^2}{\sigma_k^2} \right] \quad (561)
$$

### A.2.2 矩

MoG 的一个有用的事实是

$$
\langle x^n \rangle = \sum_{k} \rho_k \langle x^n \rangle_k \quad (562)
$$

其中 $\langle \cdot \rangle_k$ 表示对第 $k$ 个分量的平均。我们可以从密度函数计算前四个矩

$$
p(x) = \sum_{k} \rho_k \frac{1}{\sqrt{2\pi\sigma_k^2}} \exp \left[ -\frac{1}{2} \frac{(x - \mu_k)^2}{\sigma_k^2} \right] \quad (563)
$$

$$
p(x) = \sum_{k} \rho_k \alpha_k \exp \left[ c_{k2} x^2 + c_{k1} x \right] \quad (564)
$$

如

$$
\begin{aligned}
\langle x \rangle &= \mu = \frac{-c_1}{2c_2} \\
\langle x^2 \rangle &= \sigma^2 + \mu^2 = \frac{-1}{2c_2} + \left(\frac{-c_1}{2c_2}\right)^2 \\
\langle x^3 \rangle &= 3\sigma^2 \mu + \mu^3 = \frac{c_1}{(2c_2)^2} \left[ 3 - \frac{c_1^2}{2c_2} \right] \\
\langle x^4 \rangle &= \mu^4 + 6\mu^2\sigma^2 + 3\sigma^4 = \left(\frac{c_1}{2c_2}\right)^4 + 6 \left(\frac{c_1}{2c_2}\right)^2 \left(\frac{-1}{2c_2}\right) + 3 \left(\frac{1}{2c_2}\right)^2
\end{aligned}
$$

以及中心矩是

$$
\begin{aligned}
\langle (x - \mu) \rangle &= 0 = 0 \\
\langle (x - \mu)^2 \rangle &= \sigma^2 = \left[ \frac{-1}{2c_2} \right] \\
\langle (x - \mu)^3 \rangle &= 0 = 0 \\
\langle (x - \mu)^4 \rangle &= 3\sigma^4 = 3 \left[ \frac{1}{2c_2} \right]^2
\end{aligned}
$$

一种伪矩（非归一化积分）可以很容易地推导出来

$$
\int \exp(c_2x^2 + c_1x) x^n dx = Z \langle x^n \rangle = \sqrt{\frac{\pi}{-c_2}} \exp \left[ \frac{c_1^2}{-4c_2} \right] \langle x^n \rangle \quad (560)
$$

从非中心矩可以推导出其他实体，如

$$
\langle x^2 \rangle - \langle x \rangle^2 = \sigma^2 = \frac{-1}{2c_2}
$$

$$
\langle x^3 \rangle - \langle x^2 \rangle \langle x \rangle = 2\sigma^2 \mu = \frac{2c_1}{(2c_2)^2}
$$

$$
\langle x^4 \rangle - \langle x^2 \rangle^2 = 2\sigma^4 + 4\mu^2\sigma^2 = \frac{2}{(2c_2)^2} \left[ 1 - 4 \frac{c_1^2}{2c_2} \right]
$$

$$
\begin{aligned}
\langle x \rangle &= \sum_k \rho_k \mu_k = \sum_k \rho_k \left[ \frac{-c_{k1}}{2c_{k2}} \right] \\
\langle x^2 \rangle &= \sum_k \rho_k (\sigma_k^2 + \mu_k^2) = \sum_k \rho_k \left[ \frac{-1}{2c_{k2}} + \left( \frac{-c_{k1}}{2c_{k2}} \right)^2 \right] \\
\langle x^3 \rangle &= \sum_k \rho_k (3\sigma_k^2 \mu_k + \mu_k^3) = \sum_k \rho_k \left[ \frac{c_{k1}}{(2c_{k2})^2} \left( 3 - \frac{c_{k1}^2}{2c_{k2}} \right) \right] \\
\langle x^4 \rangle &= \sum_k \rho_k (\mu_k^4 + 6\mu_k^2\sigma_k^2 + 3\sigma_k^4) = \sum_k \rho_k \left[ \left( \frac{1}{2c_{k2}} \right)^2 \left( \left( \frac{c_{k1}}{2c_{k2}} \right)^2 - 6\frac{c_{k1}^2}{2c_{k2}} + 3 \right) \right]
\end{aligned}
$$

如果所有的高斯函数都是以中心为基准的，即 $\mu_k = 0$ 对于所有的 $k$，那么

$$
\begin{aligned}
\langle x \rangle &= 0 = 0 \\
\langle x^2 \rangle &= \sum_k \rho_k \sigma_k^2 = \sum_k \rho_k \left[ \frac{-1}{2c_{k2}} \right] \\
\langle x^3 \rangle &= 0 = 0 \\
\langle x^4 \rangle &= \sum_k \rho_k 3\sigma_k^4 = \sum_k \rho_k 3 \left[ \frac{-1}{2c_{k2}} \right]^2
\end{aligned}
$$

从非中心矩可以推导出其他实体，如

$$
\begin{aligned}
\langle x^2 \rangle - \langle x \rangle^2 &= \sum_{k,k'} \rho_k \rho_{k'} \left[ \mu_k^2 + \sigma_k^2 - \mu_k \mu_{k'} \right] \\
\langle x^3 \rangle - \langle x^2 \rangle \langle x \rangle &= \sum_{k,k'} \rho_k \rho_{k'} \left[ 3\sigma_k^2 \mu_k + \mu_k^3 - (\sigma_k^2 + \mu_k^2) \mu_{k'} \right] \\
\langle x^4 \rangle - \langle x^2 \rangle^2 &= \sum_{k,k'} \rho_k \rho_{k'} \left[ \mu_k^4 + 6\mu_k^2\sigma_k^2 + 3\sigma_k^4 - (\sigma_k^2 + \mu_k^2)(\sigma_{k'}^2 + \mu_{k'}^2) \right]
\end{aligned}
$$

### A.2.3 导数

定义 $p(x) = \sum_k \rho_k \mathcal{N}_x(\mu_k, \sigma_k^2)$ 对于第 $j$ 个分量的参数 $\theta_j$，我们得到

$$
\frac{\partial \ln p(x)}{\partial \theta_j} = \frac{\rho_j \mathcal{N}_x(\mu_j, \sigma_j^2)}{\sum_k \rho_k \mathcal{N}_x(\mu_k, \sigma_k^2)} \frac{\partial \ln (\rho_j \mathcal{N}_x(\mu_j, \sigma_j^2))}{\partial \theta_j} \quad (565)
$$

$$
\frac{\partial \ln p(x)}{\partial \rho_j} = \frac{\rho_j \mathcal{N}_x(\mu_j, \sigma_j^2)}{\sum_k \rho_k \mathcal{N}_x(\mu_k, \sigma_k^2)} \frac{1}{\rho_j} \quad (566)
$$

$$
\frac{\partial \ln p(x)}{\partial \mu_j} = \frac{\rho_j \mathcal{N}_x(\mu_j, \sigma_j^2)}{\sum_k \rho_k \mathcal{N}_x(\mu_k, \sigma_k^2)} \frac{(x - \mu_j)}{\sigma_j^2} \quad (567)
$$

$$
\frac{\partial \ln p(x)}{\partial \sigma_j} = \frac{\rho_j \mathcal{N}_x(\mu_j, \sigma_j^2)}{\sum_k \rho_k \mathcal{N}_x(\mu_k, \sigma_k^2)} \frac{1}{\sigma_j} \left[ \frac{(x - \mu_j)^2}{\sigma_j^2} - 1 \right] \quad (568)
$$

注意 $\rho_k$ 必须受到约束，成为适当的比率。通过定义比率为 $\rho_j = e^{r_j} / \sum_k e^{r_k}$，我们得到

$$
\frac{\partial \ln p(x)}{\partial r_j} = \sum_l \frac{\partial \ln p(x)}{\partial \rho_l} \frac{\partial \rho_l}{\partial r_j} \quad \text{其中} \quad \frac{\partial \rho_l}{\partial r_j} = \rho_l (\delta_{lj} - \rho_j) \quad (569)
$$

## B 证明和细节

### B.1 其他证明

#### B.1.1 方程式 524 的证明

以下证明是 Florian Roemer 的工作。请注意下面的向量和矩阵可以是复数，符号 $X^H$ 用于转置和共轭，而 $X^T$ 仅用于复数矩阵的转置。

定义行向量 $\mathbf{y} = \mathbf{a}^H \mathbf{X} \mathbf{B}$ 和列向量 $\mathbf{z} = \mathbf{X}^H \mathbf{c}$。然后， $\mathbf{a}^T \mathbf{X} \mathbf{B} \mathbf{X}^T \mathbf{c} = \mathbf{y} \mathbf{z} = \mathbf{z}^T \mathbf{y}^T$。请注意，$\mathbf{y}$ 可以重写为 $\text{vec}(\mathbf{y})^T$，这与 $\text{vec}(\text{conj}(\mathbf{y}))^H = \text{vec}(\mathbf{a}^T \text{conj}(\mathbf{X}) \text{conj}(\mathbf{B}))^H$ 相同，其中“conj”表示复共轭。应用线性形式的 $\text{vec}$ 规则方程式 520，我们得到

$$
\mathbf{y}= (\mathbf{B}^H \otimes \mathbf{a}^T) \text{vec}(\text{conj}(\mathbf{X}))^H = \text{vec}(\mathbf{X})^T (\mathbf{B} \otimes \text{conj}(\mathbf{a}))
$$

其中我们还使用了 Kronecker 乘积的转置规则。对于 $\mathbf{y}^T$，这得到了 $(\mathbf{B}^T \otimes \mathbf{a}^H) \text{vec}(\mathbf{X})$。类似地，我们可以重写 $\mathbf{z}$，这与 $\text{vec}(\mathbf{z}^T) = \text{vec}(\mathbf{c}^T \text{conj}(\mathbf{X}))$ 相同。再次应用方程式 520，我们得到

$$
\mathbf{z}= (\mathbf{I} \otimes \mathbf{c}^T) \text{vec}(\text{conj}(\mathbf{X}))
$$

其中 $\mathbf{I}$ 是单位矩阵。对于 $\mathbf{z}^T$，我们得到 $\text{vec}(\mathbf{X}) (\mathbf{I} \otimes \mathbf{c})$。最后，原始表达式为 $\mathbf{z}^T \mathbf{y}^T$，现在采用以下形式 $\text{vec}(\mathbf{X})^H (\mathbf{I} \otimes \mathbf{c}) (\mathbf{B}^T \otimes \mathbf{a}^H) \text{vec}(\mathbf{X})$。

最后一步是应用 Kronecker 积的乘积规则，并通过此方式组合 Kronecker 积。这给出了 $\text{vec}(\mathbf{X})^H (\mathbf{B}^T \otimes \mathbf{c} \mathbf{a}^H) \text{vec}(\mathbf{X})$，这是所需的结果。

#### B.1.2 方程式 493 的证明

对于任何矩阵参数 $\mathbf{X}$ 的解析函数 $f(\mathbf{X})$，有

$$
\begin{aligned}
f(\mathbf{A} \mathbf{B}) \mathbf{A} &= \left( \sum_{n=0}^{\infty} c_n (\mathbf{A} \mathbf{B})^n \right) \mathbf{A} \\
&= \sum_{n=0}^{\infty} c_n (\mathbf{A} \mathbf{B})^n \mathbf{A} \\
&= \sum_{n=0}^{\infty} c_n \mathbf{A} (\mathbf{B} \mathbf{A})^n \\
&= \mathbf{A} \sum_{n=0}^{\infty} c_n (\mathbf{B} \mathbf{A})^n \\
&= \mathbf{A} f(\mathbf{B} \mathbf{A})
\end{aligned}
$$

#### B.1.3 方程 91 的证明

基本上我们需要计算$$
\frac{\partial (\mathbf{X}^n)_{kl}}{\partial X_{ij}} = \frac{\partial}{\partial X_{ij}} \sum_{u_1,\ldots,u_{n-1}} X_{k,u_1} X_{u_1,u_2} \ldots X_{u_{n-1},l} = \delta_{k,i} \delta_{u_1,j} X_{u_1,u_2} \ldots X_{u_{n-1},l} + X_{k,u_1} \delta_{u_1,i} \delta_{u_2,j} \ldots X_{u_{n-1},l} \vdots + X_{k,u_1} X_{u_1,u_2} \ldots \delta_{u_{n-1},i} \delta_{l,j} = \sum_{r=0}^{n-1} (\mathbf{X}^r)_{ki} (\mathbf{X}^{n-1-r})_{jl} = \sum_{r=0}^{n-1} (\mathbf{X}^r \mathbf{J}^{ij} \mathbf{X}^{n-1-r})_{kl}
$$

利用第 9.7.4 节中找到的单个元素矩阵的性质，结果很容易得出。

#### B.1.4 方程式 571 的详细信息

$$
\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \mathrm{Tr}[(\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \partial(\mathbf{X}^H \mathbf{A} \mathbf{X})] = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \mathrm{Tr}[(\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} (\partial(\mathbf{X}^H) \mathbf{A} \mathbf{X} + \mathbf{X}^H \partial(\mathbf{A} \mathbf{X}))] = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \left( \mathrm{Tr}[(\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \partial(\mathbf{X}^H) \mathbf{A} \mathbf{X}] + \mathrm{Tr}[(\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \mathbf{X}^H \partial(\mathbf{A} \mathbf{X})] \right) = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \left( \mathrm{Tr}[\mathbf{A} \mathbf{X} (\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \partial(\mathbf{X}^H)] + \mathrm{Tr}[(\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \mathbf{X}^H \mathbf{A} \partial(\mathbf{X})] \right)
$$

首先，找到对 X 的实部的导数

$$
\frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Re \mathbf{X}} = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \left( \frac{\mathrm{Tr}[\mathbf{A} \mathbf{X} (\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \partial(\mathbf{X}^H)]}{\partial \Re \mathbf{X}} + \frac{\mathrm{Tr}[(\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \mathbf{X}^H \mathbf{A} \partial(\mathbf{X})]}{\partial \Re \mathbf{X}} \right) = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \left( \mathbf{A} \mathbf{X} (\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} + ((\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \mathbf{X}^H \mathbf{A})^T \right)
$$

通过计算，使用了(100)和(240)。此外，通过使用(241)，找到了对 X 的虚部的导数即 ∂ det(X^H A X)

$$
\frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Im \mathbf{X}} = i \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \left( \frac{\mathrm{Tr}[\mathbf{A} \mathbf{X} (\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \partial(\mathbf{X}^H)]}{\partial \Im \mathbf{X}} + \frac{\mathrm{Tr}[(\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \mathbf{X}^H \mathbf{A} \partial(\mathbf{X})]}{\partial \Im \mathbf{X}} \right) = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \left( \mathbf{A} \mathbf{X} (\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} - ((\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \mathbf{X}^H \mathbf{A})^T \right)
$$

因此，导数为

$$
\frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \mathbf{X}} = \frac{1}{2} \left( \frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Re \mathbf{X}} - i \frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Im \mathbf{X}} \right) = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \left( (\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1} \mathbf{X}^H \mathbf{A} \right)^T
$$

而复共轭导数为

$$
\frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \mathbf{X}^*} = \frac{1}{2} \left( \frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Re \mathbf{X}} + i \frac{\partial \det(\mathbf{X}^H \mathbf{A} \mathbf{X})}{\partial \Im \mathbf{X}} \right) = \det(\mathbf{X}^H \mathbf{A} \mathbf{X}) \mathbf{A} \mathbf{X} (\mathbf{X}^H \mathbf{A} \mathbf{X})^{-1}
$$

注意，对于实数 X, A, (249)和(250)的和减少到(54)。

类似的计算产生

$$
\frac{\partial \det(\mathbf{X} \mathbf{A} \mathbf{X}^H)}{\partial \mathbf{X}} = \frac{1}{2} \left( \frac{\partial \det(\mathbf{X} \mathbf{A} \mathbf{X}^H)}{\partial \Re \mathbf{X}} - i \frac{\partial \det(\mathbf{X} \mathbf{A} \mathbf{X}^H)}{\partial \Im \mathbf{X}} \right) = \det(\mathbf{X} \mathbf{A} \mathbf{X}^H) \left( \mathbf{A} \mathbf{X}^H (\mathbf{X} \mathbf{A} \mathbf{X}^H)^{-1} \right)^T \quad (570)
$$

和

$$
\frac{\partial \det(\mathbf{X} \mathbf{A} \mathbf{X}^H)}{\partial \mathbf{X}^*} = \frac{1}{2} \left( \frac{\partial \det(\mathbf{X} \mathbf{A} \mathbf{X}^H)}{\partial \Re \mathbf{X}} + i \frac{\partial \det(\mathbf{X} \mathbf{A} \mathbf{X}^H)}{\partial \Im \mathbf{X}} \right) = \det(\mathbf{X} \mathbf{A} \mathbf{X}^H) (\mathbf{X} \mathbf{A} \mathbf{X}^H)^{-1} \mathbf{X} \mathbf{A} \quad (571)
$$

## 参考文献

-   [1] Karl Gustav Andersson and Lars-Christer Boiers. *Ordinaera differentialekvationer*. Student litteratur, 1992.
-   [2] Jörn Anemüller, Terrence J. Sejnowski, and Scott Makeig. Complex independent component analysis of frequency-domain electroencephalographic data. *Neural Networks*, 16(9):1311–1323, November 2003.
-   [3] S. Barnet. 矩阵方法和应用. 牛津应用数学与计算科学系列. 克拉伦登出版社, 1990.
-   [4] Christopher Bishop. 神经网络模式识别. 牛津大学出版社, 1995.
-   [5] Robert J. Boik. 讲义: 统计学550. 在线, 2002年4月22日. 讲义.
-   [6] D. H. Brandwood. 复杂梯度算子及其在自适应阵列理论中的应用. *IEE Proceedings*, 130(1):11–16, 1983年2月. *PTS. F和H*.
-   [7] M. Brookes. 矩阵参考手册, 2004年. 网站于2004年5月20日.
-   [8] Contradsen K., 统计学导论, IMM讲义, 1984年.
-   [9] Mads Dyrholm. 一些矩阵结果, 2004年. 网站于2004年8月23日.
-   [10] Nielsen F. A., 公式, 神经研究单位和丹麦技术大学, 2002年.
-   [11] Gelman A. B., J. S. Carlin, H. S. Stern, D. B. Rubin, 贝叶斯数据分析, Chapman and Hall / CRC, 1995年.
-   [12] Gene H. Golub and Charles F. van Loan. 矩阵计算. 巴尔的摩约翰斯霍普金斯大学出版社, 第三版, 1996年.
-   [13] Robert M. Gray. Toeplitz和循环矩阵: 一份综述. 技术报告, 信息系统实验室, 电气工程系, 斯坦福大学, 加利福尼亚州斯坦福, 94305, 2002年8月.
-   [14] Simon Haykin. 自适应滤波器理论. 普林斯顿大学出版社, 上塞德尔河, 新泽西州, 第四版, 2002年.
-   [15] 罗杰·霍恩和查尔斯·约翰逊. 矩阵分析. 剑桥大学出版社, 1985年.
-   [16] Mardia K. V., J.T. Kent和J.M. Bibby, 多元分析, 学术出版社有限公司, 1979年.
-   [17] Mathpages关于“特征值问题和矩阵不变量”的内容, http://www.mathpages.com/home/kmath128.htm
-   [18] Carl D. Meyer. 修改矩阵的广义逆. *SIAM应用数学杂志*, 24(3):315–323, 1973年5月.
-   [19] Thomas P. Minka. 对统计学有用的旧和新的矩阵代数，2000年12月。笔记。
-   [20] Daniele Mortari正交-斜对称和正交-对称矩阵三角学, John Lee Junkins天体动力学研讨会, AAS 03–265, 2003年5月。 德克萨斯州A&M大学, College Station, TX
-   [21] L. Parra 和 C. Spence. 非平稳源的卷积盲分离。 在IEEE Transactions Speech and Audio Processing, 页码 320–327, 2000年5月。
-   [22] Kaare Brandt Petersen, Jiucang Hao 和 Te-Won Lee. 用于过完备表示的生成和过滤方法。 神经信息处理-信件和评论, 卷 8(1), 2005年。
-   [23] John G. Proakis 和 Dimitris G. Manolakis. 数字信号处理。 Prentice-Hall, 1996年。
-   [24] Laurent Schwartz. Cours d'Analyse, 第二卷。 Hermann, Paris, 1967年。 如[14]中引用。
-   [25] Shayle R. Searle. 矩阵代数在统计学中的应用。 John Wiley and Sons, 1982年。
-   [26] G. Seber 和 A. Lee. 线性回归分析. John Wiley and Sons, 2002.
-   [27] S. M. Selby. 标准数学表. CRC Press, 1974.
-   [28] Inna Stainvas. 微分计算中的矩阵代数. 神经计算研究小组, 信息工程, 阿斯顿大学, 英国, 八月 2002. 笔记.
-   [29] P. P. Vaidyanathan. 多速率系统和滤波器组. Prentice Hall, 1993.
-   [30] Max Welling. 卡尔曼滤波器. 讲义.
-   [31] 维基百科关于子式: ”子式 (线性代数)”, http://en.wikipedia.org/wiki/Minor_(linear_algebra)
-   [32] Zhaoshui He, Shengli Xie, 等, ”基于稀疏表示的频域卷积盲源分离”, IEEE Transactions onAudio, Speech and Language Processing, vol.15(5):1551-1563, 2007年7月.
-   [33] Karim T. Abou-Moustafa关于广义特征值问题的特征值和特征向量的导数. 麦吉尔技术报告, 2010年10月.
-   [34] Mohammad Emtiyaz Khan当添加/删除一列时，更新矩阵的逆. Emt CS, UBC 2008年2月27日

## 索引

反对称，54
分块矩阵，46
链式法则，15
乔列斯基分解，32
共偏度，34
共偏斜度，34
条件数，62
克莱默法则，29
复矩阵的导数，24
行列式的导数，8
迹的导数，12
逆的导数，9
对称矩阵的导数，15
Toeplitz矩阵的导数，16
狄利克雷分布，37
特征值，30
特征向量，30
指数矩阵函数，59
高斯，条件，40
高斯，熵，44
高斯，线性组合，41
高斯，边际，40
高斯，密度的乘积，42
广义逆，21
哈达玛不等式，52
共轭，48
幂等，49
克罗内克积，59
LDL分解，33
LDM分解，33
线性回归，28
LU分解，32
李雅普诺夫方程，30
摩尔-彭罗斯逆，21
多项式分布，37
幂零，49
矩阵的范数，61
向量的范数，61
正态逆伽玛分布，37
正态逆威夏特分布，39
正交，49
矩阵的幂级数，58
概率矩阵，55
伪逆，21
舒尔补，41，47
单元素矩阵，52
奇异值分解 (SVD)，31
斜厄米矩阵，48
斜对称矩阵，54
随机矩阵，55
学生-t分布，37
Sylvester不等式，62
对称矩阵，54
泰勒展开，58
Toeplitz矩阵，54
过渡矩阵，55
三角函数，59
幂等矩阵，49
范德蒙矩阵，57
向量算子，59，60
Wishart分布，38
Woodbury恒等式，18