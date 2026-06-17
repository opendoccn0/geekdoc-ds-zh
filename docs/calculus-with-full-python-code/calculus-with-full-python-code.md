

# Python 全代码微积分


## 第一章

## 实数与函数

### 实数的性质

实数集，记作 $\mathbb{R}$，被构建为一个完备的有序域。在此框架下，域公理确保了加法和乘法在 $\mathbb{R}$ 上是定义良好的运算，并分别存在单位元 0 和 1。$\mathbb{R}$ 中的每个非零元素都拥有唯一的乘法逆元，且这些运算遵循结合律、交换律和分配律。此外，$\mathbb{R}$ 上的全序与这些代数运算相容；具体来说，对于 $\mathbb{R}$ 中的任意 $a$、$b$ 和 $c$，关系 $a < b$ 保证了 $a + c < b + c$，并且如果 $0 < a$ 且 $0 < b$，则 $0 < ab$。$\mathbb{R}$ 的一个定义性特征是其完备性，这由最小上界性质所概括：$\mathbb{R}$ 的每个有上界的非空子集在 $\mathbb{R}$ 中都有一个上确界。此外，阿基米德性质断言，对于任意实数 $r$，存在一个自然数 $n$ 满足 $n > r$。这些相互关联的性质为定量分析以及微积分及更深入的研究奠定了坚实的基础。

### 集合符号

集合论的语言为表述和表达数学思想提供了一个不可或缺的框架。集合通常通过将元素列在花括号内来表示；例如，偶数集写作 $\{2n \mid n \in \mathbb{Z}\}$，其中 $\mathbb{Z}$ 表示所有整数的集合。符号 $\in$ 表示属于关系，符号 $\subseteq$ 用于表示一个集合是另一个集合的子集。基本的集合运算包括并集和交集，分别由 $\cup$ 和 $\cap$ 表示，以及集合差，记作 $\setminus$。此外，集合构造符号允许通过指定的性质来定义一个集合；例如，集合 $\{x \in \mathbb{R} \mid x^2 < 2\}$ 描述了所有平方小于二的实数。幂集的概念，通常用 $\mathcal{P}(A)$ 表示集合 $A$ 的幂集，包含了 $A$ 的所有子集。这种精确的符号不仅增强了清晰度，也为后续函数和其他数学结构的表述提供了支持。

### 作为集合间映射的函数

函数被形式化地定义为一种映射，它将定义域中的每个元素分配到值域中的一个唯一元素。这种关系记作 $f: A \to B$，其中 $A$ 是定义域，$B$ 是值域，对于每个 $a \in A$，这种关联通过 $a \mapsto f(a)$ 来表达。函数的详细结构由几个关键性质来刻画。如果对于所有 $a_1, a_2 \in A$，等式 $f(a_1) = f(a_2)$ 蕴含 $a_1 = a_2$，则称该函数是单射。如果每个 $b \in B$ 都是 $A$ 中至少一个元素的像，即对于每个 $b \in B$，存在一个 $a \in A$ 使得 $f(a) = b$，则称该函数是满射。当一个函数既是单射又是满射时，它就被称为双射，从而保证了逆函数 $f^{-1}: B \to A$ 的存在，该逆函数由关系 $f^{-1}(b) = a$ 当且仅当 $f(a) = b$ 所定义。将函数抽象为映射是数学中的一个核心概念，它支撑着众多分析学的发展，并有助于在各种数学背景下严格理解连续、可微以及其他变换行为。

## Python 代码片段

```python
# 本 Python 脚本演示了本章讨论的几个基本概念：
# 1. 实数的性质，包括序性质、域运算、
#    阿基米德性质和完备性（有限集的上确界）。
# 2. 集合符号和各种集合运算。
# 3. 作为集合间映射的函数，包括对单射性
#    和满射性的检查，
#    以及逆函数的计算。

# -------------------------
# 1. 实数及其性质
# -------------------------

def add(a, b):
    """
    返回两个实数的和。
    演示加法的域性质。
    """
    return a + b

def multiply(a, b):
    """
    返回两个实数的积。
    演示乘法的域性质。
    """
    return a * b

def order_property(a, b, c):
    """
    演示加法的保序性质：
    如果 a < b，则 a + c < b + c。
    """
    if a < b and (a + c) < (b + c):
        return True
    return False

def positive_product(a, b):
    """
    检查乘法的序性质：
    如果 0 < a 且 0 < b，则 0 < a * b。
    """
    if a > 0 and b > 0 and (a * b) > 0:
        return True
    return False

def archimedean_property(r):
    """
    对于任意实数 r，找到满足 n > r 的最小自然数 n。
    这说明了实数的阿基米德性质。
    """
    n = 1
    while n <= r:
        n += 1
    return n

def supremum(S):
    """
    给定一个假设有上界的非空实数列表 S，
    返回 S 的上确界。
    对于有最大元素的有限集，上确界等于最大值。
    """
    return max(S)

# -------------------------
# 2. 集合符号与运算
# -------------------------

def even_integers(n):
    """
    返回前 n 个偶数的集合。
    示例：当 n=5 时，返回 {2, 4, 6, 8, 10}。
    """
    return {2 * i for i in range(1, n + 1)}

def set_operations_example():
    """
    演示基本的集合运算：并集、交集和集合差。
    使用示例集合 A 和 B。
    """
    A = {1, 2, 3, 4, 5}
    B = {4, 5, 6, 7, 8}
    union_set = A | B           # A 和 B 的并集
    intersection_set = A & B    # A 和 B 的交集
    difference_set = A - B      # 属于 A 但不属于 B 的元素
    return union_set, intersection_set, difference_set

# -------------------------
# 3. 作为集合间映射的函数
# -------------------------

def f(x):
    """
    定义一个简单的线性函数 f：由 f(x) = 2x + 3 给出。
    该函数在实数集上是双射（一一对应且满射）。
    """
    return 2 * x + 3

def f_inverse(y):
    """
    计算 f 的逆函数。
    由于 f(x) = 2x + 3，逆函数为 f'(y) = (y - 3) / 2。
    """
    return (y - 3) / 2

def is_injective(func, domain):
    """
    检查函数 'func' 在给定有限定义域上是否为单射。
    如果定义域的每个元素都映射到唯一的值，则返回 True。
    """
    seen = {}
    for x in domain:
        value = func(x)
        if value in seen:
            return False
        seen[value] = x
    return True

def is_surjective(func, domain, codomain):
    """
    检查函数 'func' 从给定有限定义域到有限 '值域' 是否为满射。
    当像集等于值域时，满射性得到验证。
    """
    images = {func(x) for x in domain}
    return images == codomain

# -------------------------
# 主执行：演示
# -------------------------

if __name__ == "__main__":
    # 演示序性质：如果 a < b，则 a + c < b + c。
    a, b, c = 3, 5, 2
    print("序性质：对于 a = {}, b = {}, c = {}:".format(a, b, c))
    print("   检查 ({} < {} 且 {}+{} < {}+{}): {}".format(a, b, a,
    c, b, c, order_property(a, b, c)))

    # 演示乘法的正性：
    a, b = 4, 7
    print("\n正积：对于 a = {} 和 b = {}:".format(a, b))
    print("   检查 (0 < {} 且 0 < {} 且 0 < {}*{}): {}".format(a,
    b, a, b, positive_product(a, b)))

    # 阿基米德性质演示：
    r = 10.5
    n = archimedean_property(r)
    print("\n阿基米德性质：对于 r = {}，满足 n > r 的最小自然数 n 是: {}".format(r, n))

    # 有限列表 S 的上确界演示。
    S = [x / 10 for x in range(1, 50)]  # S 有上界（最大值 = 4.9）
    print("\n上确界：对于 S = [x/10 for x in range(1, 50)]:")
```

print("   S 的上确界为: {}".format(supremum(S)))

# 集合运算演示：
union_set, intersection_set, difference_set = set_operations_example()
print("\n集合运算：")
print("   A 与 B 的并集: {}".format(union_set))
print("   A 与 B 的交集: {}".format(intersection_set))
print("   A 与 B 的差集 (A \ B): {}".format(difference_set))

# 演示函数作为映射：
domain = set(range(-10, 11))  # 定义域：从 -10 到 10 的整数
codomain = {f(x) for x in domain}  # 值域：f 作用下的像
print("\n函数 f 的映射：")
print("   定义域 [-10, 10] 在 f(x) = 2x + 3 映射下得到：")
print("   排序后的像: {}".format(sorted(codomain)))

# 检查 f 在有限定义域上是否为单射。
print("\n单射性检查：")
print("   f 在 [-10,10] 上是单射: {}".format(is_injective(f, domain)))

# 检查 f 到其像上是否为满射。
print("\n满射性检查：")
print("   f 在 [-10,10] 上到其像是满射: {}".format(is_surjective(f, domain, codomain)))

# 演示并测试反函数 f'。
test_value = 17
x_val = f_inverse(test_value)
print("\n反函数测试：")
print("   对于 f(x)=2x+3, f'({}) = {}".format(test_value, x_val))
print("   验证: f(f'({})) = {} (应等于 {})".format(test_value, f(x_val), test_value))

## 第 2 章

## 图形的几何学

### 笛卡尔坐标系

笛卡尔坐标系为在二维环境中表示几何对象提供了一个严谨的框架。在此系统中，平面中的每个点都由一个有序对 $(x, y)$ 标识，其中 $x$ 和 $y$ 属于实数集 $\mathbb{R}$。水平线通常称为 $x$ 轴，垂直线称为 $y$ 轴，它们相交于原点 $(0, 0)$。这些轴建立了一个参考系，允许在平面中定义距离、方向和方位。该坐标系促进了代数方程与几何图形之间的转换，这种对应关系是解析几何研究的核心。任意两点 $(x_1, y_1)$ 和 $(x_2, y_2)$ 之间的距离由欧几里得度量决定，

$$d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2},$$

这对于证明和理解进一步的几何性质至关重要。

### 绘图技术

精心绘制图形涉及代数操作与几何可视化之间的相互作用。给定一个函数 $f : \mathbb{R} \to \mathbb{R}$，其图形是集合

$$\{(x, f(x)) \mid x \in \mathbb{R}\}.$$

绘制函数图形需要在精心选择的 $x$ 值处计算 $f(x)$，以便描绘函数在选定区间上的行为。所选点的密度、坐标轴的比例以及绘制曲线的分辨率共同决定了图形表示的保真度。关注函数的曲率、局部区域中斜率指示的变化率以及临界点附近的行为，都有助于进行彻底的几何分析。绘图技术不仅阐明了函数的整体形状，而且能够识别仅从代数形式可能无法立即显现的局部和全局性质。

### 截距

截距是函数图形与坐标轴相交的点，提供了关于函数行为的关键见解。$y$ 截距对应于图形与 $y$ 轴相交的点，通过在 $x = 0$ 处计算函数值得到；数学上表示为 $(0, f(0))$。相反，$x$ 截距是函数值为零的点，即点集 $\{(x, 0) \mid f(x) = 0\}$。确定截距通常需要解代数方程，这些点作为图形的锚点。它们提供了函数在坐标轴附近行为的初步近似，并且对于将更复杂的曲线分解为易于理解的段至关重要。

### 对称性

图形上下文中的对称性概念指的是图形在某些几何变换下的不变性。如果函数 $f : \mathbb{R} \to \mathbb{R}$ 满足

$$f(-x) = f(x),$$

对于所有 $x \in \mathbb{R}$，则被归类为偶函数，这在几何上对应于关于 $y$ 轴的对称性。这种对称性意味着对于图形上的每个点 $(x, f(x))$，点 $(-x, f(x))$ 也存在。相反，如果函数满足

$$f(-x) = -f(x),$$

对于所有 $x \in \mathbb{R}$，则被视为奇函数；此性质与关于原点的旋转对称性相关。对称性的存在通过减少必要的研究定义域来简化函数分析，并且通常允许在证明进一步性质时使用对称性论证。因此，图形中对称性的正式探索连接了抽象代数和几何直觉的学科。

### 函数的变换

函数的变换描述了应用于基本函数以产生修改后图形的系统性改变。这些变换可以大致分为平移、缩放、反射和旋转。水平平移通过将自变量 $x$ 替换为 $x - h$ 来实现，其中 $h \in \mathbb{R}$ 表示平移的大小和方向。垂直平移通过添加常数项 $k$ 发生，得到函数 $f(x)+k$。缩放变换通过拉伸或压缩图形来修改函数；水平缩放涉及将 $x$ 替换为 $x/c$，而垂直缩放将 $f(x)$ 乘以常数因子 $a$。反射通过否定自变量或因变量产生，生成的图形是原始图形关于其中一个轴的镜像。变换后函数的一般形式可以简洁地表示为

$$g(x) = a f\left(\frac{x - h}{c}\right) + k,$$

其中参数 $a$、$h$、$c$ 和 $k$ 控制每种变换的性质。这些变换的代数表示提供了一个强大的机制，用于预测和解释所得的几何配置，建立了代数修改与几何解释之间的清晰对应关系。

## Python 代码片段

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import optimize

def euclidean_distance(point1, point2):
    """
    计算两点之间的欧几里得距离。

    参数：
        point1 (tuple): (x1, y1)
        point2 (tuple): (x2, y2)

    返回：
        float: 计算为 sqrt((x2 - x1)^2 + (y2 - y1)^2) 的欧几里得距离
    """
    x1, y1 = point1
    x2, y2 = point2
    return np.sqrt((x2 - x1)**2 + (y2 - y1)**2)

def f(x):
    """
    示例函数 f(x) = x^2 - 4。

    参数：
        x (float or ndarray): 输入值。

    返回：
        float or ndarray: f(x)
    """
    return x**2 - 4

def graph_function(func, x_range=(-10, 10), num_points=400,
                   title="Graph of the Function"):
    """
    在笛卡尔坐标系中绘制给定函数的图形。

    参数：
        func (callable): 要绘制的函数。
        x_range (tuple): x 轴的范围，格式为 (min, max)。
        num_points (int): 绘图中的点数。
        title (str): 绘图的标题。
    """
    x = np.linspace(x_range[0], x_range[1], num_points)
    y = func(x)
    plt.figure(figsize=(8, 6))
    plt.plot(x, y, label=r'$f(x)$')

    # 绘制坐标轴。
    plt.axhline(0, color='black', linewidth=0.5)
    plt.axvline(0, color='black', linewidth=0.5)
    plt.title(title)
    plt.xlabel("x")
    plt.ylabel("f(x)")
    plt.legend()
    plt.grid(True)
    plt.show()

def y_intercept(func):
    """
    通过计算 f(0) 来计算函数的 y 截距。

    参数：
        func (callable): 要计算截距的函数。

    返回：
        tuple: (0, f(0))
    """
    return (0, func(0))

def find_x_intercepts(func, x_range=(-10, 10), num_points=1000):
    """
    通过检测符号变化来查找函数的近似 x 截距。

    参数：
        func (callable): 要计算 x 截距的函数 f(x)。
        x_range (tuple): 搜索截距的范围。
        num_points (int): 用于初始扫描的点数。

    返回：
        list: f(x) = 0 的 x 截距列表。
    """
    x_values = np.linspace(x_range[0], x_range[1], num_points)
    intercepts = []
    for i in range(len(x_values) - 1):
        if func(x_values[i]) * func(x_values[i+1]) < 0:
            # 使用 Brent 方法在区间内查找根。
            root = optimize.brentq(func, x_values[i], x_values[i+1])
            intercepts.append(root)
    return intercepts

def is_even(func, test_points=100, x_range=(0, 10)):
    """
    检查函数是否为偶函数，即 f(x) = f(-x)。

    参数：
        func (callable): 要测试的函数。
        test_points (int): 测试点的数量。
        x_range (tuple): 执行测试的 x 值范围。

    返回：
        bool: 如果函数是偶函数则为 True，否则为 False。
    """
```

```python
x = np.linspace(x_range[0], x_range[1], test_points)
return np.allclose(func(x), func(-x))
```

```python
def is_odd(func, test_points=100, x_range=(0, 10)):
    """
    检查一个函数是否为奇函数，即 f(x) = -f(-x)。

    参数：
        func (callable): 要测试的函数。
        test_points (int): 测试点的数量。
        x_range (tuple): 执行测试的 x 值范围。

    返回：
        bool: 如果函数是奇函数则返回 True，否则返回 False。
    """
    x = np.linspace(x_range[0], x_range[1], test_points)
    return np.allclose(func(x), -func(-x))
```

```python
def transformed_function(x, a=1, h=0, c=1, k=0, func=f):
    """
    使用以下变换生成函数的变换版本：

    g(x) = a * f((x - h)/c) + k

    参数：
        x (float or ndarray): 自变量。
        a (float): 垂直缩放因子。
        h (float): 水平平移。
        c (float): 水平缩放因子。
        k (float): 垂直平移。
        func (callable): 原始函数 f。

    返回：
        float or ndarray: 变换后的函数值。
    """
    return a * func((x - h) / c) + k
```

```python
if __name__ == '__main__':
    # 计算并显示两点之间的欧几里得距离。
    p1 = (1, 2)
    p2 = (4, 6)
    distance = euclidean_distance(p1, p2)
    print("Euclidean Distance between", p1, "and", p2, "is", "{:.2f}".format(distance))

    # 绘制示例函数 f(x) = x^2 - 4 的图像。
    print("Graphing the function f(x) = x^2 - 4")
    graph_function(f, x_range=(-5, 5), title=r'Graph of $f(x)=x^2-4$')

    # 计算并显示截距。
    print("Calculating intercepts for f(x) = x^2 - 4")
    y_int = y_intercept(f)
    x_ints = find_x_intercepts(f, x_range=(-5, 5))
    print("Y-intercept:", y_int)
    print("X-intercepts:", x_ints)

    # 检查并显示函数是偶函数还是奇函数。
    even_status = is_even(f)
    odd_status = is_odd(f)
    print("Is f(x) even? ", even_status)
    print("Is f(x) odd? ", odd_status)

    # 定义变换函数的参数：g(x) = 2 * f((x-1)/2) + 3。
    a, h, c, k = 2, 1, 2, 3
    def g(x):
        return transformed_function(x, a, h, c, k, func=f)

    # 绘制变换后的函数图像。
    print("Graphing the transformed function g(x) = 2 * f((x-1)/2) + 3")
    graph_function(g, x_range=(-5, 10), title=r'Graph of $g(x)=2,f\Bigl(\frac{x-1}{2}\Bigr)+3$')
```

## 第三章

## 极限及其性质

### 极限的概念

极限的概念在数学分析中占据核心地位，它是在代数表达式与函数在给定点无穷小邻域内的行为之间架起的桥梁。对于函数 $f : \mathbb{R} \to \mathbb{R}$ 和点 $a \in \mathbb{R}$，表达式

$$\lim_{x \to a} f(x) = L$$

用于表示当变量 $x$ 趋近于值 $a$ 时，函数值 $f(x)$ 趋近于实数 $L$。这个概念捕捉了趋近而不必达到的思想，即使在 $f$ 在 $a$ 点未定义的情况下，也可能得到一个有限的极限 $L$。这种表述的严谨性确保了极限的性质和后续运算可以一致且可靠地推导出来。

### 1 Epsilon-Delta 定义

极限的严格表述由 epsilon-delta 定义给出。函数 $f(x)$ 在 $x$ 趋近于 $a$ 时具有极限 $L$，即

$$\lim_{x \to a} f(x) = L,$$

当且仅当对于每个 $\epsilon > 0$，存在一个对应的 $\delta > 0$，使得只要
$$0 < |x - a| < \delta,$$
不等式
$$|f(x) - L| < \epsilon$$
就成立。这个定义包含了这样的思想：通过将 $x$ 限制在 $a$ 点附近一个适当小的去心邻域内，可以使 $f(x)$ 的值任意接近 $L$。定义中的量词，即“对于每个 $\epsilon > 0$”和“存在一个 $\delta > 0$”，建立了一个精确的框架来捕捉趋近极限的直观概念。

### 极限定律与代数性质

一旦极限的存在性被精确定义，一系列代数性质（通常称为极限定律）就为系统地计算极限提供了便利。在相关极限存在的假设下，这些性质可以表述如下：

### 1 线性与常数乘法

如果 $f$ 和 $g$ 是函数，且 $\lim_{x \to a} f(x) = L$ 和 $\lim_{x \to a} g(x) = M$，那么和法则断言
$$\lim_{x \to a} (f(x) + g(x)) = L + M.$$
此外，对于任意常数 $c \in \mathbb{R}$，常数倍法则保证
$$\lim_{x \to a} (c f(x)) = c L.$$

### 2 乘积、商与幂

乘积法则允许计算函数乘积的极限：
$$\lim_{x \to a} (f(x)g(x)) = LM.$$
对于商的情况，只要 $M \neq 0$，就有
$$\lim_{x \to a} \frac{f(x)}{g(x)} = \frac{L}{M}.$$

此外，当 $n \in \mathbb{N}$ 时，幂法则意味着

$$\lim_{x \to a} (f(x))^n = (L)^n.$$

这些法则通过将复杂表达式简化为已知或更容易计算的更简单极限的组合，从而简化了极限的计算。

### 趋近值概念的应用

极限的内在价值在于它们能够描述函数在指定点任意邻近的行为。即使在 $f(a)$ 未定义或与极限不一致的情况下，函数的周围行为也完全由极限捕获。这种局部行为在连续性、可微性和积分的研究中尤为重要。

### 1 单侧极限

在许多情况下，考虑单侧极限是有利的，它探索变量仅从大于或小于 $a$ 的值趋近于 $a$ 时函数的行为。它们分别表示为

$$\lim_{x \to a^+} f(x)$$

和

$$\lim_{x \to a^-} f(x).$$

当且仅当两个单侧极限都存在且相等时，双侧极限 $\lim_{x \to a} f(x)$ 才存在。左趋近和右趋近之间的区别在分析具有不连续性或行为突然变化的函数时尤为重要。

### 2 趋近无穷的函数极限

除了有限点处的极限外，函数在自变量无限增长时的行为由无穷远处的极限来刻画。例如，符号

$$\lim_{x \to \infty} f(x) = L$$

断言对于每个 $\epsilon > 0$，存在一个实数 $M$，使得对于所有 $x > M$，都有 $|f(x) - L| < \epsilon$。这个概念形式化了这样的思想：当自变量无限增大时，函数可能趋于一种渐近行为。

本章讨论的技术和性质为在更广泛的分析背景下进行后续操作和分析提供了必要的基础框架。每条定律和定义的表述都旨在确保与现代数学论述的严格标准兼容，从而能够精确处理趋近值及其行为中固有的微妙之处。

## Python 代码片段

```python
import sympy as sp
import numpy as np

# 定义符号
x = sp.symbols('x')

# ------------------------------
# 示例 1：符号计算极限
# ------------------------------

# (a) 使用 Sympy 计算 sin(x)/x 在 x -> 0 时的极限
f1 = sp.sin(x) / x
limit_f1 = sp.limit(f1, x, 0)
print("Limit of sin(x)/x as x -> 0:", limit_f1)

# (b) 计算 (x^2 - 1)/(x - 1) 在 x -> 1 时的极限
f2 = (x**2 - 1) / (x - 1)
limit_f2 = sp.limit(f2, x, 1)
print("Limit of (x^2 - 1)/(x-1) as x -> 1:", limit_f2)

# ------------------------------
# 示例 2：单侧极限
# ------------------------------

# 计算 1/x 在 x -> 0 时从右侧和左侧的极限
f3 = 1 / x
limit_f3_right = sp.limit(f3, x, 0, dir='+')
limit_f3_left  = sp.limit(f3, x, 0, dir='-')
print("Limit of 1/x as x -> 0^+:", limit_f3_right)
print("Limit of 1/x as x -> 0^-:", limit_f3_left)

# ------------------------------
# 示例 3：无穷远处的极限
# ------------------------------
```

## 第四章

### 极限评估技巧

### 因式分解与化简技巧

在许多情况下，将某个值直接代入函数会产生形如 0/0 的表达式，这被归类为不定式。解决此类不定性的一种经典方法涉及因式分解的代数技巧。例如，考虑如下有理表达式

$$\frac{x^2 - c^2}{x - c},$$

其中分子通过应用平方差公式分解为 $(x - c)(x + c)$。约去公因子 $(x - c)$ 是合理的，因为极限关注的是 $x$ 在 $c$ 的去心邻域内的值，这产生了一个可以直接求值的等价表达式。此类代数操作不仅简化了表达式，还揭示了函数的内在结构，从而能够后续应用极限法则。

至关重要的是要理解，约分过程是在不改变函数在极限过程中固有行为的前提下进行的。由此得到的代数化简保留了函数在不定点附近的基本特征。

### 有理化技巧

另一种特别适用于涉及根式表达式极限评估的方法是有理化。该技术通过将分子和分母乘以一个适当选择的共轭式来实现。在如下表达式中

$$\frac{\sqrt{x+h} - \sqrt{x}}{h},$$

乘以共轭式导致如下变换

$$\frac{(\sqrt{x+h} - \sqrt{x})(\sqrt{x+h} + \sqrt{x})}{h(\sqrt{x+h} + \sqrt{x})} = \frac{(x+h) - x}{h(\sqrt{x+h} + \sqrt{x})},$$

化简为

$$\frac{1}{\sqrt{x+h} + \sqrt{x}}.$$

此过程消除了分子中根式的干扰，从而将不定式化简为可以通过直接代入计算极限的形式。仔细执行有理化不仅确保了问题项的消除，而且严格遵循了潜在的代数结构，支持了极限的严格确定。

### 处理不定式

在实分析的背景下，遇到代入后产生如 $0/0$ 或 $\infty/\infty$ 表达式的极限并不少见。这些不定式需要更深入的分析洞察力，通常通过结合使用上述技术来实现。对于分子和分母同时趋于零的函数，因式分解或有理化可能暴露出可以约去的公共项，从而解决不定性。

在进一步的情况中，单个表达式中多种不定行为的相互作用需要按顺序应用代数变换。例如，假设一个表达式在求极限之前既需要提取公因子，又需要消除根式部分。在这种情况下，必须以逻辑一致的顺序应用代数程序，以使每个变换都强化后续变换的有效性。约去项时需深刻理解，所考虑的变量被限制在一个不包含其取得不定值点的定义域内。

此外，极限评估的工具不仅限于这些操作技术，还包括对渐近行为的细致分析。通过识别主导项并在必要时执行解析展开，可以得到其极限通过标准代入即可轻松确定的表达式。这些方法的严格应用体现了对数学推理精确性和代数操作优雅性的双重承诺。

总之，因式分解、有理化以及不定式的系统解决技术是极限评估中的强大工具。这些方法将复杂表达式转化为简化形式，揭示了函数在临界点无穷小邻域内的真实行为，将极限评估的直观方面与数学严谨性的严格要求相结合。

## Python 代码片段

```python
import sympy
from sympy import symbols, limit, sqrt, simplify, cos

# Define symbols for the variables
x, c, h = symbols('x c h')

# Example 1: Factoring and Simplification Techniques
# Evaluate the expression: (x^2 - c^2) / (x - c)
expr1 = (x**2 - c**2) / (x - c)
simpl_expr1 = simplify(expr1)
print("Simplified expression 1:", simpl_expr1)
# The limit as x approaches c resolves the 0/0 indeterminate form:
result1 = limit(expr1, x, c)
print("Limit of expression 1 as x approaches c:", result1)

# Example 2: Rationalization Techniques
# Evaluate the expression: (sqrt(x+h) - sqrt(x)) / h, which
# represents the derivative of sqrt(x) in the limit as h -> 0.
expr2 = (sqrt(x+h) - sqrt(x)) / h
simpl_expr2 = simplify(expr2)
```

```python
# Limit of 3 - 5/x as x -> infinity
f4 = 3 - 5/x
limit_f4 = sp.limit(f4, x, sp.oo)
print("Limit of 3 - 5/x as x -> infinity:", limit_f4)
```

```python
# -------------------------
# Example 4: Verification of Limit Laws
# -------------------------

# Let f(x) = x + 2 and g(x) = 2*x**2.
# According to the sum law:
# lim (f(x) + g(x)) = lim f(x) + lim g(x) as x -> 3.
f = x + 2
g = 2 * x**2
limit_sum = sp.limit(f + g, x, 3)
print("Limit of (x+2) + 2*x^2 as x -> 3:", limit_sum)
```

```python
# -------------------------
# Example 5: Epsilon-Delta Verification (Numerical Approximation)
# -------------------------

def check_epsilon_delta(f_func, a, L, epsilon, delta,
                       num_points=1000):
    """
    Check if for all x in (a-delta, a+delta) (excluding a),
    the inequality |f(x) - L| < epsilon holds.

    Parameters:
    f_func   : A Python function representing f(x).
    a        : The point at which limit is taken.
    L        : The proposed limit value.
    epsilon  : The tolerance in the range of f(x) values.
    delta    : The candidate delta value.
    num_points : Number of sample points to test in the interval.

    Returns:
    True if the condition holds for all sampled points; otherwise,
    False.
    """
    # Generate num_points uniformly in the interval (a-delta,
    # a+delta)
    xs = np.linspace(a - delta, a + delta, num_points)
    # Exclude the point x = a to avoid potential singularities
    xs = xs[np.abs(xs - a) > 1e-12]
    # Check if |f(x) - L| < epsilon for all x in the sample
    differences = np.abs(f_func(xs) - L)
    return np.all(differences < epsilon)

def find_delta(f_func, a, L, epsilon, initial_delta=1.0, factor=0.9,
               num_points=1000):
    """
    Iteratively search for a delta such that for all x with 0 < |x-a| < delta,
    the inequality |f(x) - L| < epsilon holds.

    Parameters:
    f_func      : The Python function representing f(x).
    a           : The point at which the limit is taken.
    L           : The limit value.
    epsilon     : The given tolerance for the epsilon-delta definition.
    initial_delta: The starting candidate value for delta.
    factor      : Multiplicative factor to decrease delta if condition fails.
    num_points  : Number of points sampled in each iteration.

    Returns:
    A delta value satisfying the condition, or None if not found.
    """
    delta = initial_delta
    while delta > 1e-12:  # Lower bound to avoid infinite loop
        if check_epsilon_delta(f_func, a, L, epsilon, delta, num_points):
            return delta
        delta *= factor  # Reduce delta if condition is not met
    return None

# Define a sample function, for example f(x) = x^2.
# We know that lim (x^2) as x -> 2 is 4.
f_lambda = lambda x: x**2
a_value = 2.0
L_value = 4.0
epsilon_value = 0.1

delta_found = find_delta(f_lambda, a_value, L_value, epsilon_value)
if delta_found is not None:
    print(f"For f(x)=x^2 at a={a_value} with limit L={L_value} and epsilon={epsilon_value},")
    print(f"a delta = {delta_found:.5f} satisfies the epsilon-delta condition.")
else:
    print("Could not find a suitable delta for the epsilon-delta condition.")

# End of Python code snippet demonstrating key equations and algorithms from the chapter.
```

print("有理化后的简化表达式 2:", simpl_expr2)
# 计算当 h 趋近于 0 时的极限：
result2 = limit(expr2, h, 0)
print("表达式 2 当 h 趋近于 0 时的极限:", result2)

# 示例 3：通过直接微分处理不定型
# 计算表达式：((x + h)**2 - x**2) / h，这是一个标准的
# 差商，表示 x^2 的导数。
expr3 = ((x + h)**2 - x**2) / h
simpl_expr3 = simplify(expr3)
print("简化表达式 3:", simpl_expr3)
result3 = limit(expr3, h, 0)
print("表达式 3 当 h 趋近于 0 时的极限:", result3)

# 示例 4：洛必达法则的应用
# 考虑表达式：(1 - cos(h)) / h**2，当 h -> 0 时为 0/0 型。
expr4 = (1 - cos(h)) / h**2
simpl_expr4 = simplify(expr4)
print("简化表达式 4:", simpl_expr4)
result4 = limit(expr4, h, 0)
print("表达式 4 当 h 趋近于 0 时的极限:", result4)

## 第 5 章

## 函数的连续性

### 点的连续性

设 $f : D \to \mathbb{R}$ 是定义在实数集子集 $D$ 上的函数。如果对于每一个 $\epsilon > 0$，都存在一个 $\delta > 0$，使得对于所有满足
$$|x - c| < \delta$$
的 $x \in D$，不等式
$$|f(x) - f(c)| < \epsilon$$
成立，则称函数 $f$ 在点 $c \in D$ 处连续。这个定义概括了这样一个思想：自变量 $x$ 的任意微小扰动会导致函数值产生相应的小变化。用形式化的语言来说，函数在点 $c$ 处的连续性表示为
$$\forall \epsilon > 0, \exists \delta > 0 \text{ 使得 } \forall x \in D, \quad |x - c| < \delta \implies |f(x) - f(c)| < \epsilon.$$
该准则旨在捕捉函数在点 $c$ 附近的局部行为，确保函数在该点附近不会出现任何值的突变。$\delta$ 对 $\epsilon$ 和特定点 $c$ 的依赖性强调了该定义固有的局部性质。

### 区间上的连续性

如果函数 $f : I \to \mathbb{R}$ 在区间 $I \subseteq \mathbb{R}$ 上的每一点 $c \in I$ 都连续，则称该函数在区间 $I$ 上连续。也就是说，对于每个 $c \in I$ 和每一个 $\epsilon > 0$，都可以找到一个对应的 $\delta = \delta(c, \epsilon) > 0$，使得

$|x - c| < \delta$ 且 $x \in I \implies |f(x) - f(c)| < \epsilon$。

这种逐点定义在整个区间上扩展后，确保了函数在整个区间内对小的局部变化保持一致的行为。在区间是闭区间或半开区间的情况下，必须特别注意端点处的行为，此时 $\delta$-邻域被适当地限制在区间 $I$ 内。

### 连续函数的内在性质与行为

连续函数固有地表现出许多对实分析至关重要的性质。其中最重要的是介值定理。如果 $f$ 在闭区间 $[a, b]$ 上连续，那么对于 $f(a)$ 和 $f(b)$ 之间的任何值 $y$，至少存在一个点 $c \in [a, b]$ 使得

$f(c) = y$。

符号化地表示，如果

$f(a) \leq y \leq f(b)$ 或 $f(b) \leq y \leq f(a)$，

那么

$\exists c \in [a, b]$ 使得 $f(c) = y$。

这个定理源于连续函数将连通集映射为连通集的事实，因此区间在连续函数下的像仍然是一个区间。

另一个显著的性质是复合连续性。如果 $f$ 在点 $c$ 处连续，且 $g$ 在 $f(c)$ 处连续，那么复合函数 $g \circ f$ 在 $c$ 处连续，这表示为

$\lim_{x \to c} g(f(x)) = g\left(\lim_{x \to c} f(x)\right)$。

此外，当函数定义在紧集上时，一种增强形式的连续性，即一致连续性，会自动得到保证。具体来说，如果函数 $f : [a, b] \to \mathbb{R}$ 在紧区间 $[a, b]$ 上连续，那么对于每一个 $\epsilon > 0$，都存在一个 $\delta > 0$，它独立于区间中点的选择，并且满足

$$\forall x, y \in [a, b], \quad |x - y| < \delta \implies |f(x) - f(y)| < \epsilon.$$

这种对考虑点的依赖性的消除，将一致连续性与逐点连续性区分开来，并为函数在整个区间上的行为提供了更强的保证。

### 不连续点的分类与分析

尽管连续函数的特征是行为上没有突变，但考察连续性失效点的性质是有启发意义的。对于函数 $f : D \to \mathbb{R}$，如果极限

$$\lim_{x \to c} f(x)$$

不存在，或者存在但不等于 $f(c)$，则点 $c \in D$ 是一个不连续点。这些不连续点可以分为几种不同的类型。当极限

$$\lim_{x \to c} f(x)$$

存在，但要么不等于 $f(c)$，要么 $f(c)$ 未定义时，就出现了可去不连续点。在这些情况下，可以在不改变函数在定义域其他区域行为的前提下，重新定义函数在 $c$ 处的值，从而恢复连续性。相比之下，跳跃不连续点的特征是存在不同的单侧极限，即

$$\lim_{x \to c^-} f(x) \quad \text{和} \quad \lim_{x \to c^+} f(x),$$

并且满足不等式

$$\lim_{x \to c^-} f(x) \neq \lim_{x \to c^+} f(x).$$

最后，那些无法通过重新定义来修复，或者与单侧极限发散相关的不连续点，被称为本质不连续点。这些分类提供了对函数在某些点不连续时结构细微差别的精细理解，并为可能的补救或分析调整提供了途径。

## Python 代码片段

```python
import numpy as np
import matplotlib.pyplot as plt
import math

def is_continuous_at(f, c, delta=1e-6, epsilon=1e-6,
                    num_samples=100):
    """
    使用 epsilon-delta 定义近似检查函数 f 在点 c 处的连续性。

    参数:
        f (callable): 要测试的函数 f: R -> R。
        c (float): 测试连续性的点。
        delta (float): 围绕 c 的邻域半径。
        epsilon (float): f 变化的容差。
        num_samples (int): 在 (c - delta, c + delta) 中等间距采样的点数。

    返回:
        bool: 如果对于所有在 (c - delta, c + delta) 中采样的 x，|f(x) - f(c)| < epsilon，则返回 True，否则返回 False。

    注意:
        这是一个数值近似，因为严格的 epsilon-delta 定义要求
        对邻域中的所有 x 进行量化。
    """
    try:
        f_c = f(c)
    except Exception as e:
        print(f"f({c}) 未定义: {e}")
        return False

    # 在区间 (c-delta, c+delta) 中创建 num_samples 个点
    x_samples = np.linspace(c - delta, c + delta, num_samples)
    for x in x_samples:
        try:
            if abs(f(x) - f_c) >= epsilon:
                return False
        except Exception as e:
            print(f"在 x={x} 处计算 f 时出错: {e}")
            return False
    return True

def bisection_method(f, a, b, tol=1e-6, max_iter=100):
    """
    使用二分法在区间 [a, b] 中寻找函数 f 的一个根。
    此方法依赖于介值定理，该定理保证如果 f 在 [a, b] 上连续
    且 f(a)*f(b) < 0，那么在 (a, b) 中至少存在一个根。

    参数:
        f (callable): 要寻找其根的连续函数。
        a, b (float): 区间 [a, b] 的端点。
        tol (float): 区间宽度的容差。
        max_iter (int): 最大迭代次数。

    返回:
        float: 根的近似值。

    抛出:
        ValueError: 如果 f(a) 和 f(b) 没有相反的符号。
    """
    if f(a) * f(b) >= 0:
        raise ValueError("二分法要求 f(a) 和 f(b) 必须具有相反的符号。")

    for i in range(max_iter):
        c = (a + b) / 2.0
        if (b - a) / 2.0 < tol:
            return c
        if abs(f(c)) < tol:
            return c
        if f(a) * f(c) < 0:
            b = c
        else:
            a = c
    return c

def compose_functions(f, g):
    """
    返回复合函数 g(f(x))。

    参数:
        f (callable): 内层函数。
        g (callable): 外层函数。

    返回:
        callable: 一个函数 h(x)，使得 h(x) = g(f(x))。
    """
    return lambda x: g(f(x))
```

def uniform_continuity_check(f, interval, num_points=1000,
    epsilon=1e-3):
    """
    对函数 f 在闭区间上的一致连续性进行近似检查。
    一致连续性意味着对于给定的 epsilon，存在一个单一的 delta 适用于区间内的每个 x。
    由于数值上无法进行穷尽检查，因此使用连续的样本点。

    参数：
        f (callable): 函数 f: R -> R。
        interval (tuple): 表示区间 [a, b] 的元组 (a, b)。
        num_points (int): 样本点的数量。
        epsilon (float): f 变化的容差。

    返回：
        bool: 如果相邻样本点的函数值最大差值小于 epsilon，则返回 True，表明一致连续。
    """
    a, b = interval
    x_vals = np.linspace(a, b, num_points)
    f_vals = np.array([f(x) for x in x_vals])
    # 使用相邻点的差值作为近似
    diff_f = np.abs(np.diff(f_vals))
    if np.max(diff_f) < epsilon:
        return True
    return False

# 示例函数：

def continuous_function(x):
    """
    一个简单的连续函数 f(x) = x^2。
    """
    return x ** 2

def discontinuous_function(x):
    """
    一个可能存在跳跃间断点的函数：
    f(x) = { -x if x < 0, x if x >= 0 }。
    """
    if x < 0:
        return -x
    else:
        return x

def f_ivt(x):
    """
    一个在 [-2, 2] 上连续的函数，为介值定理设计。
    示例：f(x) = x^3 - x - 2，它有一个实根。
    """
    return x ** 3 - x - 2

if __name__ == "__main__":
    # 在几个点检查连续性
    check_points = [1.0, 0.0, -1.0]
    print("连续函数 (f(x)=x^2) 的连续性检查：")
    for pt in check_points:
        result = is_continuous_at(continuous_function, pt)
        print(f"  f 在 {pt} 处连续：{result}")

    print("\n在临界点 0 处检查 discontinuous_function 的连续性：")
    result = is_continuous_at(discontinuous_function, 0)
    print(f"  discontinuous_function 在 0 处连续：{result}")

    # 使用 f_ivt 在区间 [1, 2] 上演示二分法
    try:
        root = bisection_method(f_ivt, 1, 2)
        print("\n二分法：")
        print(f"  f_ivt 在 [1, 2] 中的近似根：{root}")
    except ValueError as e:
        print(e)

    # 展示复合函数示例：h(x) = sin(x^2)
    h = compose_functions(continuous_function, math.sin)
    x_val = 2.0
    print("\n复合函数 (g o f)，其中 g(x)=sin(x) 且 f(x)=x^2：")
    print(f"  h({x_val}) = sin(({x_val})^2) = {h(x_val)}")

    # 检查 continuous_function 在 [0, 1] 上的一致连续性
    u_cont = uniform_continuity_check(continuous_function, (0, 1))
    print("\nf(x)=x^2 在 [0, 1] 上的一致连续性检查：")
    print(f"  f 在 [0, 1] 上一致连续：{u_cont}")

    # 绘制连续函数并标注一个点以说明连续性
    x_plot = np.linspace(-2, 2, 400)
    y_plot = continuous_function(x_plot)
    plt.figure(figsize=(8, 4))
    plt.plot(x_plot, y_plot, label="f(x) = x^2")
    plt.scatter([1], [continuous_function(1)], color="red", zorder=5, label="点 (1, f(1))")
    plt.title("f(x) = x^2 的图像")
    plt.xlabel("x")
    plt.ylabel("f(x)")
    plt.legend()
    plt.grid(True)
    plt.show()

## 第 6 章

## 介值定理及其应用

## 陈述与形式化框架

设 $f: [a, b] \to \mathbb{R}$ 是在闭区间 $[a, b]$ 上连续的函数。介值定理 (IVT) 断言，如果 $L$ 是满足以下条件的任意实数

$$f(a) \leq L \leq f(b) \quad \text{或} \quad f(b) \leq L \leq f(a),$$

那么至少存在一个点 $c \in [a, b]$ 使得

$$f(c) = L.$$

这个陈述概括了连续性的本质，即连续函数在闭区间上的像本身就是一个区间。实际上，该定理保证了当从一个端点移动到另一个端点时，$f(a)$ 和 $f(b)$ 之间的任何值都不会被“跳过”。

## 利用实数完备性进行证明

介值定理从根本上植根于实数的完备性性质。不失一般性，考虑 $f(a) < L < f(b)$ 的情况。定义集合

$$S = \{x \in [a, b] \mid f(x) \leq L\}.$$

由于 $a \in S$ 且 $S$ 有上界 $b$，根据完备性公理，最小上界 $c = \sup S$ 存在。$f$ 在 $c$ 处的连续性意味着

$$\lim_{x \to c} f(x) = f(c).$$

根据 $S$ 的构造，当 $x$ 从左侧趋近于 $c$ 时，$f(x)$ 的值满足 $f(x) \leq L$，而当 $x$ 从右侧趋近于 $c$ 时，$f(x)$ 的值满足 $f(x) \geq L$。应用极限定律，结合上确界的性质，可得等式 $f(c) = L$。这个论证严格证明了在区间内存在一个点 $c$，函数在该点取得中间值 $L$。

## 通过介值定理确定解的存在性

介值定理最著名的应用之一是确定方程根的存在性。考虑形如

$$f(x) = 0$$

的方程，其中 $f$ 在 $[a, b]$ 上连续。如果验证了

$$f(a) < 0 \quad \text{且} \quad f(b) > 0 \quad \text{或} \quad f(a) > 0 \quad \text{且} \quad f(b) < 0,$$

那么立即可知 $f(a)$ 和 $f(b)$ 异号。根据介值定理，存在一个点 $c \in [a, b]$ 使得

$$f(c) = 0.$$

这个结果不仅具有理论意义；它在数值方法（如二分法）中至关重要，在二分法中，反复应用介值定理可以缩小解所在区间的范围。因此，该定理提供了一个基础工具，用于在适当的连续性条件下保证解的存在性。

## 通过介值定理分析函数行为

除了在求根方面的用途外，介值定理还为函数的整体行为提供了重要见解。当函数在区间上连续时，其像不能由 $\mathbb{R}$ 的不相交子集组成；值域必然是一个区间。这一特性在函数的定性研究中至关重要，并有助于识别函数可能单调或趋势发生变化的区间。

举例说明，假设 $f$ 在 $[a, b]$ 上连续，且已知 $f(a)$ 和 $f(b)$。那么对于介于这两个值之间的任何 $L$，该定理保证存在相应的 $c$ 使得 $f(c) = L$。这样的见解不仅确认了方程解的存在性，还提供了约束条件，这些约束条件在构建更精细的模型或进行敏感性分析时会被利用。

此外，介值定理为实际应用中观察到的现象提供了严格的解释，即物理量不能在不违反基本守恒或连续性原理的情况下发生不连续的跳跃。无论是研究热力学中的相变，还是确保控制系统的稳定性，保证中间值被达到都是不可或缺的。

介值定理的广度和深度使其成为实分析的基石。它对连续性和实数完备性的依赖，巩固了许多进一步理论和应用研究的逻辑框架。

## Python 代码片段

```python
import math

def f(x):
    """
    定义连续函数 $f(x) = x^3 - x - 2$。

    此函数用于说明介值定理 (IVT)。
    它满足：
        $f(1) = 1^3 - 1 - 2 = -2$,
        $f(2) = 2^3 - 2 - 2 = 4$,
    从而确保在 [1,2] 中至少存在一个值 c 使得 f(c) = 0。
    """
    return x**3 - x - 2

def bisection_method(func, a, b, tol=1e-6, max_iter=100):
    """
    使用二分法数值求解方程 func(x) = 0 的根，
    从而演示介值定理的应用。

    参数：
        func    : 我们寻求其根的连续函数。
        a, b    : 区间 [a, b] 的端点，其中 func(a) 和 func(b) 符号相反。
        tol     : 收敛的容差标准（区间长度减小直到一半区间小于 tol）。
        max_iter: 允许的最大迭代次数。

    返回：
        近似根 c，使得 func(c) 接近于零。

    抛出：
        ValueError: 如果 func(a) 和 func(b) 符号不相反。
    """

    # 通过检查 func(a) 和 func(b) 符号相反来确保 [a, b] 内存在根。
    if func(a) * func(b) >= 0:
        raise ValueError("函数在端点 a 和 b 处的符号必须相反。")

    iter_count = 0
    c = a  # 初始中点（将被更新）

    # 继续迭代，直到达到所需容差或最大迭代次数。
    while (b - a) / 2.0 > tol and iter_count < max_iter:
        c = (a + b) / 2.0  # 计算区间的中点
        fc = func(c)
        print(f"迭代 {iter_count}: a = {a:.6f}, b = {b:.6f}, c = {c:.6f}, f(c) = {fc:.6f}")

        # 如果中点处的函数值足够接近零，则将 c 作为根返回。
        if abs(fc) < tol:
            break

        # 根据介值定理确定包含根的子区间。
```

如果 `func(a) * fc < 0`：
    `b = c`
否则：
    `a = c`

`iter_count += 1`

`return c`

`def main():`
    `"""`
    主函数通过使用二分法求方程 `f(x)=0` 的根，演示了**介值定理**的应用。

    对于函数 `f(x) = x^3 - x - 2`，`f(1) = -2` 且 `f(2) = 4`。
    根据介值定理，这保证了在区间 `[1, 2]` 内存在一点 `c`，使得 `f(c)=0`。
    `"""`
    `a = 1.0`
    `b = 2.0`

    `try:`
        `root = bisection_method(f, a, b)`
        `print(f"\nApproximate root found: x = {root:.7f} where f(x) = {f(root):.7f}")`
    `except ValueError as e:`
        `print("Error:", e)`

`if __name__ == "__main__":`
    `main()`

## 第7章

## 导数：概念与定义

### 定义与记号约定

设 `f : I \to \mathbb{R}` 是定义在区间 `I \subset \mathbb{R}` 上的函数。函数 `f` 在点 `x \in I` 处的导数（如果存在）定义为

$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h},$$

前提是该极限存在。这个极限被称为无穷小极限下的差商，它体现了函数在点 `x` 处的瞬时变化率的概念。其他记号如 `\frac{df}{dx}(x)` 或 `\frac{d}{dx}f(x)` 也常被互换使用来表示导数。该定义不仅仅是符号化的，它还作为一个严格的形式化表述，概括了函数 `f` 的局部线性近似。

### 差商的分析框架

表达式

$$\frac{f(x+h) - f(x)}{h}$$

表示函数 `f` 在从 `x` 到 `x+h` 区间上的平均变化率。当 `h` 趋近于零时，如果极限存在，这个平均变化率会收敛到一个唯一的值，该值即被定义为导数 `f'(x)`。这个极限过程的严格性可以在 `\epsilon`-`\delta` 框架内建立。具体来说，对于任意给定的 `\epsilon > 0`，存在一个对应的 `\delta > 0`，使得

$$\left| \frac{f(x+h) - f(x)}{h} - f'(x) \right| < \epsilon,$$

只要 `0 < |h| < \delta`。这个精确的表述确保了导数是 `f` 局部行为的一个稳健度量，它捕捉了输入的无穷小增量如何精确地产生函数值的变化。对此类极限的分析有助于将离散的平均变化概念与在无穷小尺度上观察到的连续行为联系起来。

### 几何解释与切线

从几何上看，点 `x` 处的导数对应于函数 `f` 的图形在点 `(x, f(x))` 处的切线斜率。考虑由两个不同点 `(x, f(x))` 和 `(x+h, f(x+h))` 确定的割线；这条割线的斜率由 `\frac{f(x+h)-f(x)}{h}` 给出。当 `h` 趋于零时，割线收敛到切线，其斜率趋近于 `f'(x)`。从这个意义上说，切线提供了函数在点 `x` 附近的最佳线性近似，其方程可以表示为

$$y = f(x) + f'(x)(t - x),$$

其中 `t` 表示 `f` 定义域中的一个变量。这种几何观点强化了导数作为瞬时变化度量的解释，并提供了函数在给定点附近行为的直观洞察。割线斜率收敛到切线斜率是一个基本概念，它将代数极限定义与其几何对应联系起来，从而统一了微积分的分析和视觉视角。

## Python 代码片段

```python
import numpy as np
import matplotlib.pyplot as plt
import sympy as sp

# Define the sample function f(x)
def f(x):
    return x**3 - 2*x + 1

# Derivative approximation using the limit definition (forward difference)
def derivative_limit(f, x, h=1e-7):
    return (f(x + h) - f(x)) / h

# Derivative approximation using the central difference for improved accuracy
def derivative_central(f, x, h=1e-7):
    return (f(x + h) - f(x - h)) / (2 * h)

# Epsilon-Delta simulator: Find a delta such that
# |(f(x+h) - f(x))/h - f'(x)| < epsilon for small h
def find_delta(f, x, f_prime, epsilon):
    # Generate a range of h values logarithmically spaced between 1e-8 and 1e-1
    h_values = np.logspace(-8, -1, 100)
    for h in h_values:
        approx = derivative_limit(f, x, h)
        diff = abs(approx - f_prime)
        if diff < epsilon:
            return h, diff
    return None, None

# Use sympy for symbolic differentiation to verify our numerical methods
x_sym = sp.symbols('x')
f_sym = x_sym**3 - 2*x_sym + 1  # Symbolic representation of f(x)
f_sym_diff = sp.diff(f_sym, x_sym)  # Symbolic derivative f'(x)
f_sym_diff_func = sp.lambdify(x_sym, f_sym_diff, 'numpy')

# Choose a point to evaluate the derivative and the tangent line
x0 = 2.0

# Compute derivative approximations at x0 using both methods
approx_forward = derivative_limit(f, x0)
approx_central = derivative_central(f, x0)
symbolic_deriv = f_sym_diff_func(x0)

print("Derivative at x =", x0)
print("Forward Difference Approximation:", approx_forward)
print("Central Difference Approximation:", approx_central)
print("Symbolic Derivative:", symbolic_deriv)

# Epsilon-delta simulation: Given an epsilon, find a corresponding delta
epsilon = 1e-5
delta, error = find_delta(f, x0, symbolic_deriv, epsilon)

if delta is not None:
    print(f"\nFor epsilon = {epsilon}, a delta = {delta} was found \n  with error = {error}")
else:
    print(f"\nNo suitable delta found for epsilon = {epsilon}")

# Define the tangent line at x0: y = f(x0) + f'(x0) * (x - x0)
def tangent_line(x, x0, f_x0, derivative):
    return f_x0 + derivative * (x - x0)

# Generate values for plotting the function and the tangent line
x_vals = np.linspace(x0 - 5, x0 + 5, 400)
y_vals = f(x_vals)
tangent_vals = tangent_line(x_vals, x0, f(x0), approx_central)

# Plot the function and its tangent line at x0
plt.figure(figsize=(8, 6))
plt.plot(x_vals, y_vals, label="$f(x) = x^3 - 2x + 1$")
plt.plot(x_vals, tangent_vals, 'r--', label=f"Tangent at x = {x0}")
plt.scatter([x0], [f(x0)], color='black', zorder=5)
plt.title("Graph of f(x) and its Tangent Line at x = \n  {:.1f}".format(x0))
plt.xlabel("x")
plt.ylabel("f(x)")
plt.legend()
plt.grid(True)
plt.show()
```

## 第8章

## 基本求导法则

### 和差法则

设 `f` 和 `g` 是在点 `x` 处可微的函数。根据导数的定义，和 `f + g` 的导数可以表示为

$(f + g)'(x) = \lim_{h \to 0} \frac{(f + g)(x + h) - (f + g)(x)}{h}$。

通过直接的代数运算可得

$(f + g)'(x) = \lim_{h \to 0} \left[ \frac{f(x + h) - f(x)}{h} + \frac{g(x + h) - g(x)}{h} \right]$。

假设各个极限存在，极限的线性性质确保了

$(f + g)'(x) = f'(x) + g'(x)$。

一个完全类似的论证确立了差 `f - g` 的导数由下式给出

$(f - g)'(x) = f'(x) - g'(x)$。

这对结果简洁地概括了微分中固有的加性和减性性质。

### 乘积法则

现在考虑两个在点 `x` 处可微的函数 `f` 和 `g`。乘积 `f(x)g(x)` 的导数定义为

$$\frac{d}{dx}[f(x)g(x)] = \lim_{h \to 0} \frac{f(x+h)g(x+h) - f(x)g(x)}{h}.$$

为了阐明这个极限的结构，引入中间项 `f(x+h)g(x)` 是有益的，从而将差商重写为

$$\frac{f(x+h)g(x+h) - f(x+h)g(x)}{h} + \frac{f(x+h)g(x) - f(x)g(x)}{h}.$$

将第一项表示为因式分解形式，得到

$$f(x+h)\frac{g(x+h) - g(x)}{h},$$

类似地，第二项变为

$$g(x)\frac{f(x+h) - f(x)}{h}.$$

取 `h \to 0` 的极限，并利用 `f` 和 `g` 在 `x` 处的连续性，得到

$$\lim_{h \to 0} f(x+h)\frac{g(x+h) - g(x)}{h} = f(x)g'(x),$$

以及

$$\lim_{h \to 0} g(x)\frac{f(x+h) - f(x)}{h} = g(x)f'(x).$$

因此，乘积法则被严格地建立为

$$\frac{d}{dx}[f(x)g(x)] = f'(x)g(x) + f(x)g'(x).$$

### 商法则

假设 `f` 和 `g` 是在 `x` 处可微的函数，且 `g(x) \neq 0`。商 `\frac{f(x)}{g(x)}` 的导数定义为

$$\frac{d}{dx}\left[\frac{f(x)}{g(x)}\right] = \lim_{h \to 0} \frac{\frac{f(x+h)}{g(x+h)} - \frac{f(x)}{g(x)}}{h}.$$

初始步骤是将两个项合并为一个分数：

$$\frac{f(x+h)g(x) - f(x)g(x+h)}{h g(x+h)g(x)}$$

一个巧妙的处理是在分子中加上并减去公共项 $f(x)g(x)$ 以方便因式分解。这使得分子等于

$$[f(x+h) - f(x)] g(x) - f(x) [g(x+h) - g(x)].$$

因此，差商可以写成

$$\frac{[f(x+h) - f(x)] g(x)}{h g(x+h)g(x)} - \frac{f(x) [g(x+h) - g(x)]}{h g(x+h)g(x)}.$$

当取极限 $h \to 0$ 时，极限过程涉及将 $g(x+h)$ 替换为其值 $g(x)$（由连续性保证），并推导出

$$\frac{d}{dx} \left[ \frac{f(x)}{g(x)} \right] = \frac{f'(x)g(x) - f(x)g'(x)}{[g(x)]^2}.$$

这个推导证实了商法则，并完成了基本微分技术的集合。

## Python 代码片段

```python
# Import sympy for symbolic mathematics
import sympy as sp

# Define the symbol 'x'
x = sp.symbols('x')

# Define two sample functions f(x) and g(x)
# For demonstration purposes, let:
#   f(x) = x**2
#   g(x) = sin(x)
f_expr = x**2
g_expr = sp.sin(x)

# --------------------------------------------------
# Sum and Difference Rules
# --------------------------------------------------
# Sum: f(x) + g(x)
sum_expr = f_expr + g_expr
# Difference: f(x) - g(x)
diff_expr = f_expr - g_expr

# Compute derivatives using sympy's differentiation
d_sum_expr = sp.diff(sum_expr, x)
d_diff_expr = sp.diff(diff_expr, x)

print("Sum Rule:")
print("d/dx [f(x) + g(x)] =", d_sum_expr)  # Expected output: 2*x + cos(x)

print("\nDifference Rule:")
print("d/dx [f(x) - g(x)] =", d_diff_expr)  # Expected output: 2*x - cos(x)

# --------------------------------------------------
# Product Rule
# --------------------------------------------------
# Product: f(x)*g(x)
product_expr = f_expr * g_expr

# Compute the derivative directly
d_product_expr = sp.diff(product_expr, x)

# Manual application of the product rule:
# d/dx [f(x)*g(x)] = f'(x)*g(x) + f(x)*g'(x)
manual_product_expr = sp.diff(f_expr, x) * g_expr + f_expr * sp.diff(g_expr, x)

print("\nProduct Rule:")
print("d/dx [f(x)*g(x)] =", d_product_expr)
print("Manual computation (f'(x)*g(x) + f(x)*g'(x)) =", manual_product_expr)

# --------------------------------------------------
# Quotient Rule
# --------------------------------------------------
# Quotient: f(x)/g(x) with the assumption that g(x) != 0
quotient_expr = f_expr / g_expr

# Compute the derivative directly
d_quotient_expr = sp.diff(quotient_expr, x)

# Manual application of the quotient rule:
# d/dx [f(x)/g(x)] = (f'(x)*g(x) - f(x)*g'(x)) / [g(x)]^2
manual_quotient_expr = (sp.diff(f_expr, x) * g_expr - f_expr * sp.diff(g_expr, x)) / (g_expr**2)

print("\nQuotient Rule:")
print("d/dx [f(x)/g(x)] =", d_quotient_expr)
print("Manual computation ((f'(x)*g(x) - f(x)*g'(x))/(g(x)**2)) =", manual_quotient_expr)

# --------------------------------------------------
# Additional Demonstration: Evaluation at a Specific Point
# --------------------------------------------------
# Evaluate expressions at x = pi/4
value = sp.pi / 4

print("\nEvaluation at x = pi/4:")
print("f(x) =", f_expr.subs(x, value))
print("g(x) =", g_expr.subs(x, value))
print("f(x) + g(x) =", sum_expr.subs(x, value))
print("d/dx [f(x) + g(x)] =", d_sum_expr.subs(x, value))
```

## 第 9 章

## 微分的链式法则

### 预备知识和符号约定

设 $f$ 和 $g$ 是定义在实数集适当子集上的函数，使得复合函数

$$h(x) = f(g(x))$$

有良好定义。在此上下文中，函数 $g$ 被称为内函数，$f$ 被称为外函数。假设 $f$ 和 $g$ 在其各自定义域中的点处都是可微的，并且 $g$ 的值域包含在 $f$ 的定义域中。核心目标是确定导数

$$h'(x) = \frac{d}{dx} f(g(x))$$

用 $f'$ 和 $g'$ 的导数来表示。

### 理论发展和形式推导

链式法则的推导通过对复合函数的差商进行仔细检查来进行。从 $h$ 的导数定义开始：

$$h'(x) = \lim_{h \to 0} \frac{f(g(x+h)) - f(g(x))}{h}.$$

为了便于分析，引入中间差

$$\Delta g = g(x + h) - g(x).$$

假设 $g$ 在 $x$ 处可微，$\Delta g$ 随着 $h \to 0$ 趋于零，并且可以将差商重写为

$$\frac{f(g(x + h)) - f(g(x))}{h} = \frac{f(g(x) + \Delta g) - f(g(x))}{\Delta g} \cdot \frac{\Delta g}{h}.$$

假设当 $h \to 0$ 时极限存在，并且 $f$ 在 $g(x)$ 处可微，第一个因子收敛到导数 $f'(g(x))$：

$$\lim_{\Delta g \to 0} \frac{f(g(x) + \Delta g) - f(g(x))}{\Delta g} = f'(g(x)).$$

同时，根据 $g$ 的导数定义，第二个因子收敛到 $g'(x)$：

$$\lim_{h \to 0} \frac{g(x + h) - g(x)}{h} = g'(x).$$

因此，定义 $h'(x)$ 的极限可以表示为这两个极限的乘积，从而得到链式法则：

$$\frac{d}{dx} f(g(x)) = f'(g(x)) \cdot g'(x).$$

### 说明性示例

考虑将链式法则应用于各种复合函数。

#### 示例 1：多项式函数的幂

设

$$h(x) = (3x^2 + 2)^5.$$

这里，内函数是

$$u(x) = 3x^2 + 2,$$

外函数是

$$f(u) = u^5.$$

外函数对 $u$ 的微分给出

$$f'(u) = 5u^4.$$

同时，内函数的导数是

$$u'(x) = 6x.$$

根据链式法则，有

$$h'(x) = f'(u(x)) \cdot u'(x) = 5(3x^2 + 2)^4 \cdot 6x = 30x(3x^2 + 2)^4.$$

#### 示例 2：线性函数的指数

考察复合函数

$$h(x) = e^{4x-1}.$$

在这种情况下，将内函数定义为

$$u(x) = 4x - 1,$$

外函数定义为

$$f(u) = e^u.$$

由于外函数的导数是

$$f'(u) = e^u,$$

内函数的导数是

$$u'(x) = 4,$$

链式法则意味着

$$h'(x) = e^{4x-1} \cdot 4 = 4e^{4x-1}.$$

#### 示例 3：三角函数的复合

考虑复合三角函数

$$h(x) = \sin(x^2).$$

外函数为

$$f(u) = \sin u.$$

外函数对 $u$ 的导数是

$$f'(u) = \cos u.$$

而内函数的导数是

$$u'(x) = 2x.$$

应用链式法则得到

$$h'(x) = \cos(x^2) \cdot 2x = 2x \cos(x^2).$$

#### 示例 4：有理函数的对数

最后，考虑函数

$$h(x) = \ln \left( \frac{1+x}{1-x} \right).$$

这里，复合结构固有地存在于对数的参数中。将内函数定义为

$$u(x) = \frac{1+x}{1-x}.$$

外函数定义为

$$f(u) = \ln u.$$

$f$ 对 $u$ 的导数是

$$f'(u) = \frac{1}{u}.$$

单独的计算表明

$$u'(x) = \frac{2}{(1-x)^2}.$$

因此，根据链式法则，$h(x)$ 的导数是

$$h'(x) = \frac{1}{\frac{1+x}{1-x}} \cdot \frac{2}{(1-x)^2} = \frac{1-x}{1+x} \cdot \frac{2}{(1-x)^2} = \frac{2}{(1+x)(1-x)}.$$

当用平方差表示时，可以进一步简化。

每个示例都展示了链式法则在处理各种函数形式的复合函数导数方面的有效性和多功能性。

## Python 代码片段

```python
import sympy as sp

# Define the symbol for the variable
x = sp.symbols('x')

# Define a function to compute the derivative of a composite
# function using the chain rule.
def chain_rule_composite(f, g, x):
    """
    Compute the derivative of a composite function h(x) = f(g(x))
    using the chain rule. Returns h'(x) = f'(g(x)) * g'(x)

    Parameters:
    f : sympy expression in terms of u (outer function)
    g : sympy expression in terms of x (inner function)
    x : sympy symbol representing the variable

    Returns:
    derivative: The derivative of f(g(x)) with respect to x.
    """
    # Define a new symbol for the inner variable
    u = sp.symbols('u')

    # Compute the derivative of the outer function with respect to
    # u.
    # Note: f is given in terms of u, so we differentiate with
    # respect to u.
    f_prime = sp.diff(f.subs(u, u), u)

    # Substitute g(x) into f_prime to obtain f'(g(x))
    f_prime_at_g = f_prime.subs(u, g)

    # Compute the derivative of the inner function g with respect to
    # x.
    g_prime = sp.diff(g, x)

    # Return the product as per the chain rule.
    return sp.simplify(f_prime_at_g * g_prime)

# Example 1: Power of a Polynomial Function
# h(x) = (3x^2 + 2)^5
h1 = (3*x**2 + 2)**5
h1_prime = sp.diff(h1, x)
print("Example 1: h(x) = (3x^2 + 2)^5")
print("Derivative computed using sp.diff: ", h1_prime)
# Using chain_rule_composite: f(u) = u^5, g(x) = 3x^2 + 2
u = sp.symbols('u')
f1 = u**5
g1 = 3*x**2 + 2
chain_rule_derivative1 = chain_rule_composite(f1, g1, x)
```

print("使用 chain_rule_composite 计算的导数：",
      chain_rule_derivative1)
print()

# 示例 2：线性函数的指数函数
# h(x) = exp(4x - 1)
h2 = sp.exp(4*x - 1)
h2_prime = sp.diff(h2, x)
print("示例 2：h(x) = exp(4x - 1)")
print("使用 sp.diff 计算的导数：", h2_prime)
# 使用 chain_rule_composite：f(u) = exp(u)，g(x) = 4x - 1
f2 = sp.exp(u)
g2 = 4*x - 1
chain_rule_derivative2 = chain_rule_composite(f2, g2, x)
print("使用 chain_rule_composite 计算的导数：",
      chain_rule_derivative2)
print()

# 示例 3：三角函数复合
# h(x) = sin(x^2)
h3 = sp.sin(x**2)
h3_prime = sp.diff(h3, x)
print("示例 3：h(x) = sin(x^2)")
print("使用 sp.diff 计算的导数：", h3_prime)
# 使用 chain_rule_composite：f(u) = sin(u)，g(x) = x^2
f3 = sp.sin(u)
g3 = x**2
chain_rule_derivative3 = chain_rule_composite(f3, g3, x)
print("使用 chain_rule_composite 计算的导数：",
      chain_rule_derivative3)
print()

# 示例 4：有理函数的对数函数
# h(x) = ln((1+x)/(1-x))
h4 = sp.log((1+x)/(1-x))
h4_prime = sp.diff(h4, x)
print("示例 4：h(x) = ln((1+x)/(1-x))")
print("使用 sp.diff 计算的导数：", h4_prime)
# 使用 chain_rule_composite：f(u) = log(u)，g(x) = (1+x)/(1-x)
f4 = sp.log(u)
g4 = (1+x)/(1-x)
chain_rule_derivative4 = chain_rule_composite(f4, g4, x)
print("使用 chain_rule_composite 计算的导数：",
      chain_rule_derivative4)
print()

# 示例 5：附加复合示例
# h(x) = (sin(x))^3，其中 f(u) = u^3，g(x) = sin(x)
h5 = sp.sin(x)**3
h5_prime = sp.diff(h5, x)
print("示例 5：h(x) = (sin(x))^3")
print("使用 sp.diff 计算的导数：", h5_prime)
# 使用 chain_rule_composite：f(u) = u^3，g(x) = sin(x)
f5 = u**3
g5 = sp.sin(x)
chain_rule_derivative5 = chain_rule_composite(f5, g5, x)
print("使用 chain_rule_composite 计算的导数：",
      chain_rule_derivative5)

## 第 10 章

## 隐函数微分与相关变化率

### 隐函数微分

考虑一个由方程表示的关系

$F(x, y) = 0,$

其中 $F : \mathbb{R}^2 \to \mathbb{R}$ 是连续可微的。在许多情况下，变量 $y$ 仅被隐式地定义为 $x$ 的函数。对这样的方程关于 $x$ 进行微分，需要应用链式法则来考虑 $y$ 对 $x$ 的依赖性。将恒等式两边关于 $x$ 微分得到

$\frac{\partial F}{\partial x}(x, y) + \frac{\partial F}{\partial y}(x, y) \frac{dy}{dx} = 0.$

假设 $\frac{\partial F}{\partial y}(x, y) \neq 0$，则导数 $\frac{dy}{dx}$ 由下式给出

$\frac{dy}{dx} = -\frac{\frac{\partial F}{\partial x}(x, y)}{\frac{\partial F}{\partial y}(x, y)}.$

### 1 基本原理

当关系式没有显式地解出 $y$ 时，微分过程需要将 $y$ 视为 $x$ 的隐函数。表达式中每次出现 $y$ 都需要通过链式法则进行进一步的微分。例如，当微分像 $y^n$ 这样的复合项时，关于 $x$ 的导数计算如下

$$\frac{d}{dx}(y^n) = n y^{n-1} \frac{dy}{dx}.$$

对于涉及 $y$ 的更复杂表达式的函数，也必须采取类似的谨慎态度。在每种情况下，$y$ 对 $x$ 的隐式依赖性都通过额外的因子 $\frac{dy}{dx}$ 体现出来。

### 2 隐函数微分的说明性示例

在圆锥曲线的研究中出现了一个有启发性的例子。考虑由下式定义的椭圆

$$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1,$$

其中常数 $a, b > 0$。关于 $x$ 的微分过程如下：

$$\frac{d}{dx}\left(\frac{x^2}{a^2}\right) + \frac{d}{dx}\left(\frac{y^2}{b^2}\right) = 0.$$

由于

$$\frac{d}{dx}\left(\frac{x^2}{a^2}\right) = \frac{2x}{a^2} \quad \text{且} \quad \frac{d}{dx}\left(\frac{y^2}{b^2}\right) = \frac{2y}{b^2} \frac{dy}{dx},$$

我们得到恒等式

$$\frac{2x}{a^2} + \frac{2y}{b^2} \frac{dy}{dx} = 0.$$

解出 $\frac{dy}{dx}$ 得到

$$\frac{dy}{dx} = -\frac{b^2}{a^2} \frac{x}{y},$$

这给出了椭圆上点 $(x, y)$ 处切线的斜率。

### 相关变化率

在许多应用中，由隐式关系连接的变量相对于一个独立参数（通常是时间 $t$）而变化。当变量 $x$ 和 $y$ 是 $t$ 的函数并满足方程

$$F(x, y) = 0,$$

关于 $t$ 的微分将这些变量的变化率联系起来。对该关系应用链式法则得到

$$\frac{\partial F}{\partial x} \frac{dx}{dt} + \frac{\partial F}{\partial y} \frac{dy}{dt} = 0.$$

这个表达式将导数 $\frac{dx}{dt}$ 和 $\frac{dy}{dt}$ 联系起来，概括了它们时间变化的相互依赖性。

### 1 相关变化率的一般框架

设 $x = x(t)$ 和 $y = y(t)$ 是满足关系 $F(x(t), y(t)) = 0$ 的可微函数。获得变化率 $\frac{dx}{dt}$ 和 $\frac{dy}{dt}$ 方程的过程始于将 $F$ 关于 $t$ 微分。链式法则意味着变量 $x$ 的每次出现贡献一项 $\frac{\partial F}{\partial x} \frac{dx}{dt}$，而 $y$ 的每次出现贡献 $\frac{\partial F}{\partial y} \frac{dy}{dt}$。因此，微分导致方程

$$\frac{\partial F}{\partial x}(x, y) \frac{dx}{dt} + \frac{\partial F}{\partial y}(x, y) \frac{dy}{dt} = 0.$$

已知一个微分率，上述关系可以解出另一个率，前提是 $\frac{\partial F}{\partial y}(x, y) \neq 0$（或者，如果以相反方式求解，则要求 $\frac{\partial F}{\partial x}(x, y) \neq 0$）。

### 2 典型应用：圆周运动

相关变化率的一个经典例子由圆的方程提供，

$$x^2 + y^2 = R^2,$$

其中 $R$ 是常数，$x$ 和 $y$ 都是时间 $t$ 的函数。关于 $t$ 的微分得到

$$2x \frac{dx}{dt} + 2y \frac{dy}{dt} = 0.$$

两边除以 2 得到

$$x \frac{dx}{dt} + y \frac{dy}{dt} = 0.$$

假设变化率 $\frac{dx}{dt}$ 已知，则通过分离变量确定变化率 $\frac{dy}{dt}$：

$$\frac{dy}{dt} = -\frac{x}{y} \frac{dx}{dt}.$$

这个关系对于理解沿圆周运动的点的瞬时运动至关重要。

### 3 扩展到更复杂的关系

隐函数微分及其扩展到相关变化率并不局限于简单的几何图形。在更复杂的情况下，关系 $F(x, y) = 0$ 可能涉及超越函数或高次多项式。在每种情况下，关于独立变量（$x$ 或 $t$）的微分都是通过对每个存在隐式依赖性的项应用链式法则来完成的。得到的方程，当解出所需的导数时，概括了动态变量变化率之间的瞬时关系。

这种复杂性的一个例子出现在结合代数和超越元素的方程中，例如

$$e^{xy} + \sin(y) = x^2.$$

关于 $x$ 的微分得到

$$e^{xy} \left(y + x \frac{dy}{dx}\right) + \cos(y) \frac{dy}{dx} = 2x.$$

收集包含 $\frac{dy}{dx}$ 的项得到

$$(e^{xy} x + \cos(y)) \frac{dy}{dx} = 2x - e^{xy} y.$$

因此，导数由下式给出

$$\frac{dy}{dx} = \frac{2x - e^{xy} y}{e^{xy} x + \cos(y)},$$

前提是分母不为零。在相关变化率的背景下对时间进行微分时，适用类似的程序。

本文详述的方法为解决广泛的问题提供了一个通用框架，其中变量的相互依赖性是隐式定义的，而它们的变化率是主要关注点。

## Python 代码片段

```python
# 从 sympy 导入所需模块并初始化美观打印
from sympy import symbols, Function, diff, solve, Eq, sin, cos, exp, pprint, simplify, init_printing
init_printing()

# 定义变量和参数的符号
x, y, a, b, R, t = symbols('x y a b R t', real=True, positive=True)
v = symbols('v', real=True)  # 在相关变化率问题中表示 dx/dt

#--------------------------------------------------------------
# 1. 隐函数微分
#
# 对于关系 F(x, y) = 0，其中 y 是 x 的隐函数，
# 导数 dy/dx 由下式给出：
#
#    dy/dx = - (F/x) / (F/y)
#
# 此函数为给定的表达式 F = 0 计算 dy/dx。
#--------------------------------------------------------------

def implicit_derivative(F):
    # 计算 F 关于 x 和 y 的偏导数
    F_x = diff(F, x)
    F_y = diff(F, y)
    # 使用公式 -F_x/F_y 计算 dy/dx
    dy_dx = -F_x/F_y
    return simplify(dy_dx)

# 示例 1：椭圆
# 方程：(x^2)/(a^2) + (y^2)/(b^2) = 1，可以写成：
# F(x, y) = x^2/a^2 + y^2/b^2 - 1 = 0
F_ellipse = x**2/a**2 + y**2/b**2 - 1
dy_dx_ellipse = implicit_derivative(F_ellipse)

print("椭圆 (x^2)/(a^2) + (y^2)/(b^2) = 1 的 dy/dx：")
pprint(dy_dx_ellipse)

# 示例 2：混合超越和代数表达式
# 方程：exp(x*y) + sin(y) = x^2，写成：
# F(x, y) = exp(x*y) + sin(y) - x**2 = 0
F_complex = exp(x*y) + sin(y) - x**2
dy_dx_complex = implicit_derivative(F_complex)

print("\n方程 exp(x*y) + sin(y) = x^2 的 dy/dx：")
pprint(dy_dx_complex)

#--------------------------------------------------------------
# 2. 相关变化率
```

## 第11章

## 三角函数的微分

### 正弦与余弦函数的导数

正弦与余弦函数的微分是分析周期现象的基础组成部分。正弦函数的导数首先通过导数的极限定义获得：

$$\frac{d}{dx} \sin x = \lim_{h \to 0} \frac{\sin(x + h) - \sin x}{h}.$$

利用正弦加法公式，

$$\sin(x + h) = \sin x \cos h + \cos x \sin h,$$

差商可以重写为

$$\frac{\sin x(\cos h - 1) + \cos x \sin h}{h}.$$

利用已确立的极限

$$\lim_{h \to 0} \frac{\sin h}{h} = 1 \quad \text{和} \quad \lim_{h \to 0} \frac{\cos h - 1}{h} = 0,$$

导数计算为

$$\frac{d}{dx} \sin x = \cos x.$$

类似的过程适用于余弦函数。其导数定义为

$$\frac{d}{dx} \cos x = \lim_{h \to 0} \frac{\cos(x+h) - \cos x}{h}.$$

应用余弦加法公式，

$$\cos(x+h) = \cos x \cos h - \sin x \sin h,$$

得到表达式

$$\frac{\cos x(\cos h - 1) - \sin x \sin h}{h}.$$

取极限 $h \to 0$ 并使用上述标准极限，得到

$$\frac{d}{dx} \cos x = -\sin x.$$

这些典型结果为分析更复杂的三角函数奠定了基础。

### 其他三角函数的导数

其余三角函数的微分可以通过应用商法则或利用与正弦和余弦的倒数关系进行推导。对于正切函数，定义为

$$\tan x = \frac{\sin x}{\cos x},$$

应用商法则得到

$$\frac{d}{dx} \tan x = \frac{\cos x \cdot \cos x - \sin x \cdot (-\sin x)}{\cos^2 x} = \frac{\cos^2 x + \sin^2 x}{\cos^2 x} = \frac{1}{\cos^2 x}.$$

类似地，余切函数，由

$$\cot x = \frac{\cos x}{\sin x}$$

给出，使用商法则进行微分得到

$$\frac{d}{dx} \cot x = \frac{-\sin x \cdot \sin x - \cos x \cdot \cos x}{\sin^2 x} = -\frac{\sin^2 x + \cos^2 x}{\sin^2 x} = -\csc^2 x.$$

正割和余割函数的导数自然地源于它们作为倒数的定义。对于正割函数，

$$\sec x = \frac{1}{\cos x},$$

应用倒数函数的微分法则得到

$$\frac{d}{dx} \sec x = \sec x \tan x.$$

类似地，对于余割函数，

$$\csc x = \frac{1}{\sin x},$$

其导数计算为

$$\frac{d}{dx} \csc x = -\csc x \cot x.$$

这些导数公式中的每一个都强调了三角函数之间相互依存的性质。

### 三角函数导数的应用

三角函数的微分形式在数学和物理学的各个分支中有着广泛的应用。在研究振荡行为时，正弦和余弦函数的导数对于建立模拟简谐运动的微分方程至关重要。例如，二阶线性微分方程

$$\frac{d^2 y}{dx^2} + y = 0$$

的解可以用正弦和余弦函数表示，其可微性保证了解的过程既稳健又优雅。

正切、正割和余割等函数的导数经常出现在涉及曲线几何的问题中，特别是在分析单位圆上的角度和斜率行为时，或在极坐标系中表述的问题中。正切函数的导数 $\sec^2 x$ 在斜率是分析核心的变化率问题中自然出现。同样，$\sec x$ 和 $\csc x$ 的导数有助于研究周期函数的曲率和拐点。

除了在微分方程中的直接应用外，这些导数公式在傅里叶分析和周期信号研究领域也扮演着重要角色。能够在函数的三角表示及其微分形式之间转换是一个强大的工具，它使得将复杂信号分解为其组成频率成为可能。此外，关于三角函数微分的基础结果以一种自然且连贯的方式扩展到在复平面上定义的函数。欧拉公式，

$$e^{ix} = \cos x + i \sin x,$$

提供了一个替代框架，其中微分可以通过复分析技术来处理，从而加强了经典的实变量结果，并将其适用性扩展到更广泛的函数类。

三角函数、它们的导数性质以及在理论和应用背景下的结果应用之间强大的相互关联，说明了这些概念在更广泛的数学分析结构中的核心重要性。

## Python 代码片段

```python
# 这个Python脚本说明了本章讨论的
# 与三角函数相关的关键微分公式和算法。
# 它使用sympy库进行符号微分，并使用数值近似
# 来验证基于极限的导数定义。

import sympy as sp
import numpy as np

# 定义变量的符号
x = sp.symbols('x')

# 符号化定义三角函数
sin_x = sp.sin(x)
cos_x = sp.cos(x)
tan_x = sp.tan(x)
cot_x = sp.cot(x)
sec_x = 1 / sp.cos(x)  # sec(x) = 1/cos(x)
csc_x = 1 / sp.sin(x)  # csc(x) = 1/sin(x)

# 使用sympy.diff对函数进行符号微分
d_sin = sp.diff(sin_x, x)      # d/dx sin(x) = cos(x)
d_cos = sp.diff(cos_x, x)      # d/dx cos(x) = -sin(x)
d_tan = sp.diff(tan_x, x)      # d/dx tan(x) = sec^2(x)
d_cot = sp.diff(cot_x, x)      # d/dx cot(x) = -csc^2(x)
d_sec = sp.diff(sec_x, x)      # d/dx sec(x) = sec(x) tan(x)
d_csc = sp.diff(csc_x, x)      # d/dx csc(x) = -csc(x) cot(x)

# 使用美观打印显示符号导数
print("符号导数:")
print("d/dx sin(x) =", sp.pretty(d_sin))
print("d/dx cos(x) =", sp.pretty(d_cos))
print("d/dx tan(x) =", sp.pretty(d_tan))
print("d/dx cot(x) =", sp.pretty(d_cot))
print("d/dx sec(x) =", sp.pretty(d_sec))
print("d/dx csc(x) =", sp.pretty(d_csc))

# 定义一个使用极限近似导数的函数
def numerical_derivative(func, x_val, h=1e-6):
    """
    使用导数的极限定义近似函数 'func' 在点 'x_val' 处的导数。
    """
    return (func(x_val + h) - func(x_val)) / h

# 创建用于数值计算的相应numpy函数
f_sin = np.sin
f_cos = np.cos
f_tan = np.tan

# 选择一个测试点。例如，x = pi/4。
x_val = np.pi / 4

# 通过极限定义计算数值导数
num_d_sin = numerical_derivative(f_sin, x_val)
num_d_cos = numerical_derivative(f_cos, x_val)
num_d_tan = numerical_derivative(f_tan, x_val)

# 将数值导数与已知的解析值进行比较
print("\n在 x = pi/4 处的数值导数:")
print("d/dx sin(x)  {:.6f}    预期值: cos(pi/4)  = {:.6f}".format(num_d_sin, np.cos(x_val)))
```

```python
#
# 当x和y都是时间t的函数且满足F(x, y) = 0时，
# 对t求导得到：
#
#    (F/x)*(dx/dt) + (F/y)*(dy/dt) = 0.
#
# 解出dy/dt得到：
#
#    dy/dt = - (F/x) / (F/y) * (dx/dt).
#
# 此函数在给定F(x, y) = 0和已知dx/dt的情况下计算dy/dt。
#--------------------------------------------------------------

def related_rate(F, dx_dt):
    # 对F关于x和y求导
    F_x = diff(F, x)
    F_y = diff(F, y)
    # 使用关系式 F_x*dx/dt + F_y*dy/dt = 0 解出dy/dt
    dy_dt = -F_x * dx_dt / F_y
    return simplify(dy_dt)

# 相关变化率示例：圆
# 方程：x^2 + y^2 = R^2，写为 F(x, y) = x^2 + y^2 - R^2 = 0
F_circle = x**2 + y**2 - R**2
# 假设dx/dt（记为v）已知；那么，dy/dt由下式给出：
dy_dt_circle = related_rate(F_circle, v)

print("\n对于圆 x^2 + y^2 = R^2，当 dx/dt = v 时的 dy/dt:")
pprint(dy_dt_circle)

#--------------------------------------------------------------
# 上述方法可以扩展到更复杂的关系。
# 例如，对 exp(x*y) + sin(y) = x^2 进行隐式微分，
# 以及使用链式法则确定相关变化率，是微积分中的强大工具。
#
# 这个Python代码片段演示了如何应用符号计算
# 来推导本章中的重要方程和公式。
#--------------------------------------------------------------
```

## 第12章

## 指数函数与对数函数的微分

## 指数函数

指数函数因其与自身变化率成正比的独特性质，在数学分析中占据核心地位。考虑由下式定义的一般指数函数：

$$f(x) = a^x,$$

其中 $a$ 是一个不等于1的正常数。$f$ 的微分通过导数的极限定义来处理：

$$f'(x) = \lim_{h \to 0} \frac{a^{x+h} - a^x}{h}.$$

利用熟知的性质 $a^{x+h} = a^x a^h$，可以将差商重写为：

$$f'(x) = a^x \lim_{h \to 0} \frac{a^h - 1}{h}.$$

极限

$$\lim_{h \to 0} \frac{a^h - 1}{h} = \ln a,$$

自然地源于自然对数的定义。因此，一般指数函数的导数由下式给出：

$$\frac{d}{dx} a^x = a^x \ln a.$$

当 $a = e$（自然对数的底数）时，出现一个值得注意的特例。由于 $\ln e = 1$，导数简化为简洁的形式：

$$\frac{d}{dx} e^x = e^x.$$

自然指数函数的这种自指性质凸显了其在理论和应用学科中的深远重要性。此外，当指数是一个可微函数 $g(x)$ 时，链式法则规定：

$$\frac{d}{dx} a^{g(x)} = a^{g(x)} \ln a \cdot g'(x),$$

从而展示了指数形式与复合函数之间的相互作用如何需要仔细考虑内函数的导数。

## 对数函数

对数函数本质上定义为指数函数的反函数，表现出同样重要且独特的微分性质。令 $f(x) = \ln x$ 表示自然对数，其定义域为 $x > 0$。根据定义关系 $\ln(e^x) = x$，隐函数微分是一个有效的工具。从等价方程

$$e^{\ln x} = x,$$

出发，可以对两边关于 $x$ 求导。利用链式法则对左边求导，得到：

$$e^{\ln x} \cdot \frac{d}{dx} \ln x = 1.$$

由于 $e^{\ln x} = x$，因此有：

$$x \cdot \frac{d}{dx} \ln x = 1,$$

从而得出自然对数的导数为：

$$\frac{d}{dx} \ln x = \frac{1}{x}.$$

对于以任意正数 $a$（其中 $a \neq 1$）为底的对数，换底公式可用于扩展微分结果：

$$\log_a x = \frac{\ln x}{\ln a}.$$

微分后得到：

$$\frac{d}{dx} \log_a x = \frac{1}{\ln a} \cdot \frac{d}{dx} \ln x = \frac{1}{x \ln a}.$$

这一推导突出了自然对数在对数微分理论中的关键作用，其中乘法因子 $\frac{1}{\ln a}$ 编码了对数尺度之间的转换。

## 性质与相互关系

指数函数和对数函数的微分技术通过它们的反函数关系紧密相连。函数 $e^x$ 作为微分的不动点，而 $\ln x$ 则互惠地反映了与 $x$ 本身变化率的倒数关系。它们的性质被封装在恒等式中：

$$\frac{d}{dx} e^x = e^x \quad \text{and} \quad \frac{d}{dx} \ln x = \frac{1}{x},$$

这些恒等式是研究连续增长、衰减过程以及复杂动态系统分析的基石。此外，链式法则的应用进一步强调了这些函数与其他可微函数复合时的灵活性，从而拓宽了它们在高级数学模型中的应用范围。

所呈现的冗长推导过程强调了在建立微分规则时采用严格的基于极限的方法的必要性。上述技术不仅对理论研究至关重要，而且为解决此类函数自然出现的实际问题提供了一个稳健的框架。

## Python 代码片段

```python
import math
import numpy as np
from sympy import symbols, diff, exp, log, simplify

def numerical_derivative(func, x, h=1e-7):
    """
    使用差商极限定义计算函数 'func' 在点 x 处的数值导数。
    """
    return (func(x + h) - func(x)) / h

# -------------------------
# 指数函数微分计算
# -------------------------
def exp_func(x, a):
    """
    计算指数函数 a^x。
    :param x: 指数
    :param a: 底数 (a > 0 且 a != 1)
    :return: a 的 x 次幂
    """
    return a ** x

def derivative_exp_numerical(x, a, h=1e-7):
    """
    指数函数 a^x 的数值导数。
    使用极限定义：f'(x) = a^x * (当 h->0 时 (a^h - 1)/h 的极限)
    """
    f = lambda x: exp_func(x, a)
    return numerical_derivative(f, x, h)

def derivative_exp_analytic(x, a):
    """
    a^x 的解析导数计算为 a^x * ln(a)。
    """
    return exp_func(x, a) * math.log(a)

# -------------------------
# 自然指数函数（底数为 e）
# -------------------------
def derivative_e_exp_numerical(x, h=1e-7):
    """
    自然指数函数 e^x 的数值导数。
    """
    return derivative_exp_numerical(x, math.e, h)

def derivative_e_exp_analytic(x):
    """
    e^x 的解析导数计算为 e^x。
    """
    return exp_func(x, math.e)

# -------------------------
# 对数函数微分计算
# -------------------------
def ln_func(x):
    """
    计算自然对数 ln(x)。定义域：x > 0。
    """
    return math.log(x)

def derivative_ln_numerical(x, h=1e-7):
    """
    使用定义计算 ln(x) 的数值导数。
    """
    return numerical_derivative(ln_func, x, h)

def derivative_ln_analytic(x):
    """
    ln(x) 的解析导数为 1/x。
    """
    return 1 / x

def log_base_a(x, a):
    """
    使用换底公式计算以 a 为底的 x 的对数：
    log_a(x) = ln(x) / ln(a)
    """
    return math.log(x) / math.log(a)

def derivative_log_base_a_analytic(x, a):
    """
    以 a 为底的对数函数的解析导数：d/dx log_a(x)=1/(x * ln(a))。
    """
    return 1 / (x * math.log(a))

# -------------------------
# 链式法则示例：a^(g(x)) 的微分
# -------------------------
def g(x):
    """
    链式法则示例的内函数：g(x) = 2x + 3。
    """
    return 2 * x + 3

def dg_dx(x):
    """
    内函数 g(x)=2x+3 的导数。其导数为常数 2。
    """
    return 2

def chain_rule_numerical(x, a, h=1e-7):
    """
    复合函数 f(x)=a^(g(x)) 的数值导数。
    """
    f = lambda x: a ** (g(x))
    return numerical_derivative(f, x, h)

def chain_rule_analytic(x, a):
    """
    使用链式法则计算的解析导数：
    d/dx a^(g(x)) = a^(g(x)) * ln(a) * g'(x)
    """
    return a ** (g(x)) * math.log(a) * dg_dx(x)

# -------------------------
# 主函数：演示并比较导数
# -------------------------
def main():
    # 定义示例 x 值和指数函数的底数
    x_values = [0.5, 1, 1.5, 2]
    a = 2.5  # 用于演示的任意底数 (a > 0 且 a != 1)

    print("指数函数：f(x)=a^x，其中 a =", a)
    for x in x_values:
        num_deriv = derivative_exp_numerical(x, a)
        ana_deriv = derivative_exp_analytic(x, a)
        print(f"x = {x:4.2f} -> 数值导数 = \n              {num_deriv:12.8f}, "
              f"解析导数 = {ana_deriv:12.8f}")

    print("\n自然指数函数：f(x)=e^x")
    for x in x_values:
        num_deriv = derivative_e_exp_numerical(x)
        ana_deriv = derivative_e_exp_analytic(x)
        print(f"x = {x:4.2f} -> 数值导数 = \n              {num_deriv:12.8f}, "
              f"解析导数 = {ana_deriv:12.8f}")

    print("\n对数函数：f(x)=ln(x)")
    for x in x_values:
        num_deriv = derivative_ln_numerical(x)
        ana_deriv = derivative_ln_analytic(x)
        print(f"x = {x:4.2f} -> 数值导数 = \n              {num_deriv:12.8f}, "
              f"解析导数 = {ana_deriv:12.8f}")

    print("\n以任意底数的对数函数：\n          f(x)=log_a(x)")
    for x in x_values:
        ana_deriv = derivative_log_base_a_analytic(x, a)
```

## 第13章

## 反函数的微分

### 预备知识

设 $f: I \to J$ 是定义在区间 $I \subset \mathbb{R}$ 上的连续可微函数，其值域为 $J \subset \mathbb{R}$，并假设 $f$ 是一一映射。在附加假设 $f'(x) \neq 0$ 对所有 $x \in I$ 成立的条件下，反函数 $f^{-1}: J \to I$ 存在且自身也是可微的。接下来的分析将探讨反函数微分的理论框架，同时考察函数与其反函数之间的内在联系。

### 反函数的导数

连接函数与其反函数的基本恒等式为

$$f(f^{-1}(y)) = y,$$

该式对所有 $y \in J$ 成立。对这个恒等式关于 $y$ 求导需要应用链式法则。对左边求导得到

$$\frac{d}{dy} f(f^{-1}(y)) = f'(f^{-1}(y)) \cdot \frac{d}{dy} f^{-1}(y).$$

由于右边关于 $y$ 的导数为 1，因此有

$$f'(f^{-1}(y)) \cdot \frac{d}{dy} f^{-1}(y) = 1.$$

在 $f'(f^{-1}(y))$ 非零的条件下，上述恒等式立即蕴含

$$\frac{d}{dy} f^{-1}(y) = \frac{1}{f'(f^{-1}(y))}.$$

这个公式不仅提供了计算反函数导数的直接方法，而且体现了 $f$ 和 $f^{-1}$ 变化率之间的倒数关系。

### 解析论证

考虑点 $x_0 \in I$，并令 $y_0 = f(x_0)$。$f$ 的可逆性和连续可微性，加上条件 $f'(x_0) \neq 0$，保证了在 $y_0$ 的邻域内存在局部反函数。将此局部反函数记为 $g$，其中

$$g(y) = f^{-1}(y).$$

根据反函数的定义性质，

$$f(g(y)) = y.$$

两边对 $y$ 求导得到

$$f'(g(y)) g'(y) = 1.$$

这个关系再次确认了

$$g'(y) = \frac{1}{f'(g(y))},$$

从而阐明了 $g$ 的局部线性近似由 $f$ 的局部线性近似的倒数所支配。这个推导说明了条件 $f'(x_0) \neq 0$ 是至关重要的，因为它确保了反函数在 $x_0$ 附近的存在性和可微性。

### 函数与其反函数的相互关系

函数与其反函数之间的对称联系体现在关系式

$$f'(f^{-1}(y)) \cdot (f^{-1})'(y) = 1.$$

从几何上看，如果 $f$ 的图像在点 $(x, f(x))$ 处有一条斜率为 $f'(x)$ 的切线，那么 $f^{-1}$ 的图像（它是 $f$ 的图像关于直线 $y = x$ 的反射）在点 $(f(x), x)$ 处有一条切线，其斜率为

$$(f^{-1})'(f(x)) = \frac{1}{f'(x)}.$$

切线斜率之间的这种倒数关系精确地刻画了从函数到其反函数的过程中，对变化的敏感性是如何反转的。在线性近似的背景下，函数 $f$ 的快速变化会导致其反函数 $f^{-1}$ 相应地变化缓慢，反之亦然。

反函数导数的解析表达式为研究反函数映射的各种性质提供了一个强大的工具。它强调了函数与其反函数之间固有的平衡，这种平衡是理解数学分析中变换性质的核心。

## Python 代码片段

```python
import sympy as sp

# Define symbols
x, y = sp.symbols('x y', real=True)

# Choose a one-to-one, continuously differentiable function.
# Here we use f(x) = x**3 as an example, whose inverse is f^{-1}(y)
# -> = y**(1/3).
f = x**3

# Compute the derivative f'(x)
f_prime = sp.diff(f, x)

# To find the inverse function, solve f(x) = y for x.
# For f(x) = x**3, we solve x**3 - y = 0.
inverse_solutions = sp.solve(f - y, x)

# Select the appropriate (real) branch for the inverse.
f_inv = inverse_solutions[0]

# Compute the derivative of the inverse function directly by
# differentiating f_inv with respect to y.
f_inv_prime = sp.diff(f_inv, y)

# Alternatively, compute the derivative using the reciprocal
# formula:
# (f^{-1})'(y) = 1 / f'(f^{-1}(y))
reciprocal_formula = 1 / f_prime.subs(x, f_inv)

# Simplify the expressions for clarity
f_inv = sp.simplify(f_inv)
f_inv_prime = sp.simplify(f_inv_prime)
reciprocal_formula = sp.simplify(reciprocal_formula)

# Output the function, its inverse, and the derivative details.
print("Function f(x):")
sp.pretty_print(f)
print("\nInverse function f^{-1}(y):")
sp.pretty_print(f_inv)
print("\nDerivative f'(x):")
sp.pretty_print(f_prime)
print("\nDerivative of inverse function computed directly,
(f^{-1})'(y):")
sp.pretty_print(f_inv_prime)
print("\nDerivative of inverse function using reciprocal formula, 1
/ f'(f^{-1}(y)):")
sp.pretty_print(reciprocal_formula)

# Verify that both methods give the same result.
assert sp.simplify(f_inv_prime - reciprocal_formula) == 0, "The
derivatives do not match!"

# Test evaluation at a specific value of y, for example y0 = 8.
y0 = 8
f_inv_value = f_inv.subs(y, y0)
f_inv_derivative_value = f_inv_prime.subs(y, y0)
reciprocal_value = reciprocal_formula.subs(y, y0)

print("\nEvaluation at y =", y0)
print("f^{-1}({}) = {}".format(y0, f_inv_value))
print("(f^{-1})'({}) = {}".format(y0, f_inv_derivative_value))
print("1 / f'(f^{-1}({})) = {}".format(y0, reciprocal_value))
```

## 第14章

## 高阶导数及其应用

### 定义与记号

设 $f: I \to \mathbb{R}$ 是定义在开区间 $I \subset \mathbb{R}$ 上的函数，且在 $I$ 的每一点都可微。一阶导数，记为 $f'(x)$ 或 $\frac{d}{dx}f(x)$，概括了 $f$ 在点 $x$ 处的瞬时变化率。如果函数 $f'$ 本身在 $I$ 上可微，那么 $f$ 的二阶导数，记为 $f''(x)$ 或 $f^{(2)}(x)$，定义为

$$f''(x) = \frac{d}{dx}(f'(x)).$$

更一般地，如果 $f$ 可微 $n$ 次，那么 $f$ 的 $n$ 阶导数，记为 $f^{(n)}(x)$，递归地定义为

$$f^{(n)}(x) = \frac{d}{dx}\left(f^{(n-1)}(x)\right),$$

并约定 $f^{(0)}(x) = f(x)$。这种记号和递归定义为分析函数在越来越精细尺度上的行为提供了必要的框架。

### 二阶导数：凹凸性与加速度

函数的二阶导数在分析其几何和物理性质时具有特殊意义。在纯几何设定中，点 $x \in I$ 处二阶导数的符号决定了 $f$ 图像曲率的性质。具体来说，如果

$$f''(x) > 0,$$

则 $f$ 的图像局部向上凹，表明该点处的切线位于图像下方，这通常与局部极小值相关。反之，如果

$$f''(x) < 0,$$

则图像局部向下凹，意味着该点处的切线位于图像上方，这种情况通常与局部极大值相关。

在物理情境中，当 $s(t)$ 表示粒子的位置作为时间 $t$ 的函数时，一阶导数 $s'(t)$ 对应于速度，二阶导数 $s''(t)$ 表示加速度。加速度量化了速度随时间的变化，其符号和大小为理解运动的动力学提供了关键见解。因此，二阶导数的严格解释不仅刻画了函数图像的曲率，而且作为物理现象模型中加速度的基本描述符。

### 高阶导数

将微分概念扩展到二阶导数以上的阶数，就得到了高阶导数，它们提供了对函数越来越精细的局部描述。例如，三阶导数，记为 $f^{(3)}(x)$，度量加速度的变化率（在运动学中常解释为“急动度”），而四阶导数 $f^{(4)}(x)$ 则进一步细化了这种描述。对于在 $I$ 上无限可微的函数，在点 $x_0 \in I$ 处的泰勒级数展开具有形式

$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(x_0)}{n!} (x - x_0)^n,$$

print(f"x = {x:4.2f} -> Analytic Derivative log_{a}(x) = \n    -> {ana_deriv:12.8f}")

print("\nChain Rule Example: f(x)=a^(g(x)) with g(x)=2x+3")
for x in x_values:
    num_deriv = chain_rule_numerical(x, a)
    ana_deriv = chain_rule_analytic(x, a)
    print(f"x = {x:4.2f} -> Numerical Composite Derivative = \n    -> {num_deriv:12.8f}, "
          f"Analytic Composite Derivative = {ana_deriv:12.8f}")

# -----------------------------
# Symbolic Differentiation using sympy for verification
# -----------------------------
# Define symbolic variables and expressions
x_sym, a_sym = symbols('x a', positive=True)

# Symbolic differentiation of a^x
expr_exp = a_sym ** x_sym
sym_deriv_exp = diff(expr_exp, x_sym)
print("\nSymbolic differentiation (Exponential Function):")
print("d/dx a^x =", simplify(sym_deriv_exp))

# Symbolic differentiation of ln(x)
expr_ln = log(x_sym)
sym_deriv_ln = diff(expr_ln, x_sym)
print("Symbolic differentiation (Natural Logarithm):")
print("d/dx ln(x) =", simplify(sym_deriv_ln))

if __name__ == "__main__":
    main()
```

其中每个系数 $f^{(n)}(x_0)$ 代表了第 $n$ 阶导数在 $x_0$ 邻域内逼近函数时所起的影响作用。该展开式生动地说明了高阶导数如何有助于系统而详细地理解函数的局部行为，从而在理论分析和应用分析中都具有重要应用价值。

## 在分析学与应用背景中的应用

高阶导数在纯粹数学和应用数学的各个领域中自然出现。在优化研究中，二阶导数检验是一种通过考察 $f''(x)$ 的符号来对临界点进行分类的经典方法。然而，当 $f'(x_0) = 0$ 且 $f''(x_0) = 0$ 时，研究可能需要延伸到第一个非零的 $n > 2$ 阶导数。$n$ 的奇偶性以及 $f^{(n)}(x_0)$ 的符号为确定 $x_0$ 处驻点的性质提供了关键判据。

在物理应用中，描述运动的函数的逐阶导数捕捉了动态行为越来越精细的方面。对于位置函数 $s(t)$，$s'(t)$ 表示速度，$s''(t)$ 表示加速度，而三阶导数 $s^{(3)}(t)$ 及更高阶导数则描绘了更微妙的现象，例如加速度的变化率。这种导数的层级结构对于复杂物理系统的建模至关重要，因为在这些系统中，对运动和变化的精确量化是必不可少的。

此外，在微分几何领域，二阶导数是确定曲率和分析曲线拐点的关键组成部分。高阶导数进一步有助于理解函数和曲面复杂的局部结构，通常是在多元分析中海森矩阵的背景下。这些应用凸显了抽象的微分理论与其在各种科学学科中的实际表现之间的深刻相互作用。

## Python 代码片段

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Define the symbol and example function f(x) = exp(x) * sin(x)
x = sp.symbols('x')
f = sp.exp(x) * sp.sin(x)

# Compute first, second, and third derivatives symbolically
first_derivative = sp.diff(f, x)
second_derivative = sp.diff(f, x, 2)
third_derivative = sp.diff(f, x, 3)

print("f(x) =", sp.simplify(f))
print("f'(x) =", sp.simplify(first_derivative))
print("f''(x) =", sp.simplify(second_derivative))
print("f'''(x) =", sp.simplify(third_derivative))

# Function to compute the nth derivative symbolically of a given
# function
def nth_derivative(func, var, n):
    """
    Recursively compute the nth derivative of func with respect to
    var.
    """
    return sp.diff(func, var, n)

# Function to compute the Taylor series expansion of func around a
# point x0 up to order n
def taylor_series(func, var, x0, n):
    """
    Returns the Taylor series expansion of 'func' around a point x0
    up to the nth order.
    """
    series = 0
    for i in range(n + 1):
        derivative_i = nth_derivative(func, var, i)
        term = (derivative_i.subs(var, x0) / sp.factorial(i)) * (var
        - x0)**i
        series += term
    return sp.simplify(series)

# Compute Taylor series expansion of the function f around x0 = 0 up
# to order 6.
x0 = 0
order = 6
taylor_approx = taylor_series(f, x, x0, order)
print("\nTaylor Series expansion of f(x) around x0 =", x0, "up to
# order", order, ":\n", taylor_approx)

# Convert symbolic expressions to numerical functions for further
# evaluation
f_numeric = sp.lambdify(x, f, 'numpy')
f_prime_numeric = sp.lambdify(x, first_derivative, 'numpy')
f_second_numeric = sp.lambdify(x, second_derivative, 'numpy')

# Evaluate the function and its derivatives at a specific point,
# e.g., x = 1.0
point = 1.0
print("\nEvaluation at x =", point)
print("f(1) =", f_numeric(point))
print("f'(1) =", f_prime_numeric(point))
print("f''(1) =", f_second_numeric(point))

# Define a function for performing the second derivative concavity test
def concavity_test(func_second, pt):
    """
    Checks the concavity at a point 'pt' using the second derivative.
    """
    value = func_second(pt)
    if value > 0:
        return "Concave Upward (local minimum candidate)"
    elif value < 0:
        return "Concave Downward (local maximum candidate)"
    else:
        return "Test inconclusive: possible inflection point"

print("\nConcavity test at x =", point, ":",
      concavity_test(f_second_numeric, point))

# Finite Difference Methods for numerical derivative approximations
def finite_diff_derivative(func, pt, h=1e-5):
    """
    Approximates the first derivative of 'func' at point 'pt' using
    the centered finite difference method.
    """
    return (func(pt + h) - func(pt - h)) / (2 * h)

finite_first = finite_diff_derivative(f_numeric, point)
finite_second = (f_numeric(point + 1e-5) - 2 * f_numeric(point) +
                 f_numeric(point - 1e-5)) / (1e-5**2)

print("\nFinite Difference Approximation at x =", point)
print("Approximated f'(1) =", finite_first)
print("Approximated f''(1) =", finite_second)

# Visualization: Plot the original function and its Taylor series approximation
x_vals = np.linspace(-2, 2, 400)
f_vals = f_numeric(x_vals)
# Convert the Taylor series symbolic expression to a numerical function
taylor_func = sp.lambdify(x, taylor_approx, 'numpy')
taylor_vals = taylor_func(x_vals)

plt.figure(figsize=(8, 6))
plt.plot(x_vals, f_vals, label='f(x) = exp(x)*sin(x)', color='blue')
plt.plot(x_vals, taylor_vals, label='Taylor Approximation (order -> {})'.format(order), linestyle='--', color='red')
plt.xlabel('x')
plt.ylabel('y')
plt.title('Function and its Taylor Series Approximation')
plt.legend()
plt.grid(True)
plt.show()
```

## 第15章

## 利用导数进行图形分析

### 一阶导数检验与临界点分析

设 $f: I \rightarrow \mathbb{R}$ 是定义在区间 $I \subset \mathbb{R}$ 上的函数，且在该区间内部可导。临界点出现在那些满足 $f'(x_0) = 0$ 或 $f'$ 不存在的值 $x_0 \in I$ 处。一阶导数 $f'(x)$ 概括了 $f$ 的瞬时变化率，在确定函数的单调性方面起着至关重要的作用。在 $f'(x)$ 保持恒定符号的区域，函数要么单调递增，要么单调递减。$f'(x)$ 在临界点附近符号的变化提供了关于 $f$ 局部极值性质的洞察。

更精确地说，假设存在一个 $\varepsilon > 0$，使得区间 $(x_0 - \varepsilon, x_0)$ 和 $(x_0, x_0 + \varepsilon)$ 都位于 $I$ 内。如果 $f'$ 在 $x_0$ 处连续且满足

$f'(x) > 0$ 对于 $x \in (x_0 - \varepsilon, x_0)$，且 $f'(x) < 0$ 对于 $x \in (x_0, x_0 + \varepsilon)$，

那么函数在 $x_0$ 处取得局部最大值。反之，如果

$f'(x) < 0$ 对于 $x \in (x_0 - \varepsilon, x_0)$，且 $f'(x) > 0$ 对于 $x \in (x_0, x_0 + \varepsilon)$，

则推断在该临界点处存在局部最小值。这些性质的严格验证依赖于一阶导数检验的应用，该检验系统地分析 $f'(x)$ 在临界点附近的符号变化。此类分析提供了关于 $f$ 图形结构的可靠信息，为后续的图形重构提供了关键数据基础。

### 二阶导数检验与凹凸性

对二阶导数（记为 $f''(x)$）的研究引入了凹凸性的概念，并为临界点处的行为分类提供了另一种机制。回顾二阶导数的定义为

$$f''(x) = \frac{d}{dx}(f'(x)),$$

它描述了 $f$ 的变化率本身是如何变化的。$f''(x)$ 的符号为函数的凹凸性提供了一个清晰的判据。具体来说，如果 $f''(x) > 0$ 在某个区间上成立，则称 $f$ 在该区间上是凹向上的，这意味着 $f$ 的图形向上弯曲，并且任何切线都位于图形下方。相反，如果 $f''(x) < 0$，则函数是凹向下的，图形向下弯曲，切线位于曲线之上。

在临界点 $x_0$（其中 $f'(x_0) = 0$）的背景下，考察 $f''(x_0)$ 可以进行进一步的分类。如果 $f''(x_0) > 0$，则斜率的增加表明在 $x_0$ 处存在局部最小值；如果 $f''(x_0) < 0$，则表明存在局部最大值。需要注意的是，当 $f''(x_0) = 0$ 时，该检验变得不确定，在这些情况下需要进行高阶导数分析或采用其他方法。$f'$ 和 $f''$ 之间的相互作用不仅限于对孤立点的分类；它还允许详细理解 $f$ 的整体曲率，从而丰富了函数在其定义域上行为的图景。

### 增强的图形绘制技巧

综合一阶和二阶导数检验得出的结论，可以为函数的图形结构提供广泛的洞察。通过汇编关于单调区间和凹凸区域的信息，可以勾勒出函数的图像可以被构建出来。通过识别临界点，并结合使用 $f'(x)$ 和 $f''(x)$ 的符号表，可以精确地确定局部极值点和拐点。

设 $f$ 是连续可微的，其临界点和拐点分别通过方程 $f'(x) = 0$ 和 $f''(x) = 0$（并考虑适当的符号变化）来确定。确定 $f'(x)$ 为正或为负的区间，不仅揭示了函数的递增和递减区域，还为局部极大值或极小值的出现建立了基准。同时，$f''(x)$ 保持恒定符号的区域证实了这些区段的形状——确认图像是呈现凹向上还是凹向下的形态。

从这些导数检验中得出的详细分析，形成了一幅全面的图谱，指导着手动绘制函数图像。在实践中，一旦确定了临界点，通过在这些点处计算 $f$ 的值以及确定渐近行为（如果适用）进行进一步细化，有助于提高草图的保真度。最终得到的图示不仅展示了局部极值点和拐点，还揭示了函数的内在曲率和整体全局行为。

这种方法强调了基于导数的技术在绘图中的内在价值，确保了函数的定性和定量特征被细致地呈现。这种植根于严格数学分析的方法，最终促进了对函数行为更深刻的理解，这种理解对于深入学习实分析及其在理论和应用领域的多样化应用至关重要。

## Python 代码片段

```python
# 使用导数进行图形分析的综合 Python 代码片段
# 本代码演示了一阶和二阶导数检验的实现，以及增强的图像绘制技术。
# 它计算导数、寻找临界点、分析符号变化并可视化函数。
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

def main():
    # 声明符号并定义函数 f(x)
    x = sp.symbols('x')
    # 示例函数：f(x) = x^3 - 3*x^2 + 2
    f = x**3 - 3*x**2 + 2

    # 计算一阶导数：f'(x) = df/dx
    f_prime = sp.diff(f, x)
    # 计算二阶导数：f''(x) = d^2f/dx^2
    f_double = sp.diff(f_prime, x)

    print("函数：f(x) =", f)
    print("一阶导数 f'(x) =", sp.pretty(f_prime))
    print("二阶导数 f''(x) =", sp.pretty(f_double))

    # 求解 f'(x)=0（或 f' 未定义）的临界点
    crit_points = sp.solveset(f_prime, x, domain=sp.S.Reals)
    crit_points_list = list(crit_points)
    crit_points_list.sort()  # 确保临界点顺序一致
    print("\n临界点（来自 f'(x) = 0）：", crit_points_list)

    # 设置一个小的 epsilon 用于临界点附近的数值评估
    epsilon = 1e-5

    # 使用一阶和二阶导数检验分析每个临界点
    for cp in crit_points_list:
        cp_val = float(cp)
        f_val = f.subs(x, cp)
        f_prime_val = f_prime.subs(x, cp)
        f_double_val = f_double.subs(x, cp)

        print("\n在临界点处评估：x =", cp_val)
        print("f(x) =", f_val)
        print("f'(x) =", f_prime_val)
        print("f''(x) =", f_double_val)

        # 一阶导数检验：检查 cp 两侧 f'(x) 的符号
        left_val = f_prime.subs(x, cp - epsilon)
        right_val = f_prime.subs(x, cp + epsilon)
        print("cp 左侧 (x = {}) 的 f'(x)：{}".format(cp_val - epsilon, left_val))
        print("cp 右侧 (x = {}) 的 f'(x)：{}".format(cp_val + epsilon, right_val))

        if left_val > 0 and right_val < 0:
            print("一阶导数检验：在 x =", cp_val, "处取得局部最大值")
        elif left_val < 0 and right_val > 0:
            print("一阶导数检验：在 x =", cp_val, "处取得局部最小值")
        else:
            print("一阶导数检验：在 x =", cp_val, "处无法确定")

        # 二阶导数检验：使用 f''(x) 进行进一步分类
        if f_double_val > 0:
            print("二阶导数检验：表明在 x =", cp_val, "处取得局部最小值")
        elif f_double_val < 0:
            print("二阶导数检验：表明在 x =", cp_val, "处取得局部最大值")
        else:
            print("二阶导数检验：在 x =", cp_val, "处无法确定")

    # 增强的图像绘制：绘制 f(x) 和 f'(x) 以及临界点
    f_numeric = sp.lambdify(x, f, 'numpy')
    f_prime_numeric = sp.lambdify(x, f_prime, 'numpy')

    # 使用临界点作为参考定义绘图的定义域
    x_min = float(min(crit_points_list)) - 2
    x_max = float(max(crit_points_list)) + 2
    x_vals = np.linspace(x_min, x_max, 400)
    y_vals = f_numeric(x_vals)
    y_prime_vals = f_prime_numeric(x_vals)

    plt.figure(figsize=(10, 6))
    plt.plot(x_vals, y_vals, label='$f(x)$', color='blue')
    plt.plot(x_vals, y_prime_vals, label="$f'(x)$", color='red', linestyle='--')
    plt.axhline(0, color='black', linewidth=0.5)

    # 在图上标记临界点
    crit_x = [float(cp) for cp in crit_points_list]
    crit_y = [float(f.subs(x, cp)) for cp in crit_points_list]
    plt.scatter(crit_x, crit_y, color='green', zorder=5, label='临界点')

    plt.title("图形分析：f(x) 及其一阶导数 f'(x)")
    plt.xlabel("x")
    plt.ylabel("y")
    plt.legend()
    plt.grid(True)
    plt.show()

if __name__ == "__main__":
    main()
```

## 第 16 章

## 中值定理及其推论

### 中值定理的陈述

设 $f: [a, b] \to \mathbb{R}$ 是一个在闭区间 $[a, b]$ 上连续、在开区间 $(a, b)$ 上可微的函数。在这些假设下，中值定理断言：存在至少一个点 $c \in (a, b)$，使得

$$f'(c) = \frac{f(b) - f(a)}{b - a}.$$

这个等式意味着在点 $c$ 处的瞬时变化率等于 $f$ 在区间 $[a, b]$ 上的平均变化率。$f$ 在 $[a, b]$ 上的连续性确保了函数在端点之间没有不连续点，而在 $(a, b)$ 上的可微性则保证了在每个内点处都存在定义良好的切线。这些条件不仅仅是技术性的；它们在后续的分析和证明中起着至关重要的作用。

### 中值定理的证明

定义一个辅助函数 $g: [a, b] \to \mathbb{R}$：

$$g(x) = f(x) - \left( \frac{f(b) - f(a)}{b - a} \right) (x - a).$$

函数 $g$ 在 $[a,b]$ 上连续，在 $(a,b)$ 上可微，因为它是由具有这些性质的函数构造而成的。直接计算可得

$$g(a) = f(a) - \left( \frac{f(b) - f(a)}{b - a} \right) (a - a) = f(a),$$

以及

$$g(b) = f(b) - \left( \frac{f(b) - f(a)}{b - a} \right) (b - a) = f(b) - (f(b) - f(a)) = f(a).$$

因此，$g(a) = g(b)$。根据罗尔定理，存在一个点 $c \in (a, b)$，使得导数 $g'(c)$ 为零。计算导数，得到

$$g'(x) = f'(x) - \frac{f(b) - f(a)}{b - a}.$$

在点 $c$ 处，等式 $g'(c) = 0$ 意味着

$$f'(c) = \frac{f(b) - f(a)}{b - a},$$

这就完成了中值定理的证明。

### 对函数行为和变化率的意义

中值定理是连接函数在区间上的局部行为与全局行为的基本桥梁。等式

$$f'(c) = \frac{f(b) - f(a)}{b - a}$$

确立了在 $(a, b)$ 中的某一点，瞬时变化率代表了整个区间上的平均变化。这个结果产生了几个重要的推论。

首先，如果导数 $f'$ 在 $(a, b)$ 上保持恒定的符号，那么函数 $f$ 在 $[a, b]$ 上表现出单调行为。特别地，如果对所有 $x \in (a, b)$ 都有 $f'(x) \geq 0$，则函数在该区间上是非递减的；如果在 $(a, b)$ 上 $f'(x) > 0$，则 $f$ 是严格递增的。如果 $f'$ 是非正的或严格负。此外，对于所有 $x \in (a, b)$ 都有 $f'(x) = 0$ 的特殊情况，通过反复应用中值定理，立即可得 $f$ 在 $[a, b]$ 上是常数。

其次，该定理提供了一种基于导数界限来估计函数值域的机制。假设在某个区间内，$f$ 的导数的绝对值被一个常数 $M$ 所界定，即对所有 $x \in (a, b)$，$|f'(x)| \leq M$。那么，对于任意 $x, y \in [a, b]$，中值定理保证存在某个介于 $x$ 和 $y$ 之间的 $\xi$，使得

$$|f(y) - f(x)| = |f'(\xi)||y - x| \leq M|y - x|$$

此类不等式在误差估计分析和一致连续性研究中至关重要。

最后，中值定理所建立的关系，凸显了函数的解析描述与其几何表示之间的深刻联系。存在一点 $c$，使得曲线 $f$ 在该点的切线平行于通过 $(a, f(a))$ 和 $(b, f(b))$ 的割线，这不仅展示了可微函数的一个统一性质，也为实分析中的进一步研究提供了强有力的工具。该定理是证明各种基本结果（例如带余项的泰勒定理）的核心，并且对理论和应用背景下的收敛性、稳定性和逼近研究具有深远影响。

## Python 代码片段

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import newton
import sympy as sp

# Define the function f both numerically and symbolically.
# For demonstration, we use f(x) = x^2, which is continuous and differentiable everywhere.
def f_numeric(x):
    return x**2  # Example function; you may change it to any differentiable function

# Symbolic definition for analytical operations
x = sp.symbols('x')
f_sym = x**2

# Define the interval [a, b]
a = 1.0
b = 4.0

# Compute f(a) and f(b)
fa = f_numeric(a)
fb = f_numeric(b)

# Calculate the average rate of change (slope of the secant line)
# using the Mean Value Theorem formula:
# f'(c) = (f(b) - f(a)) / (b - a)
average_slope = (fb - fa) / (b - a)
print("Average rate of change (secant slope):", average_slope)

# Symbolically compute the derivative f'(x)
f_prime_sym = sp.diff(f_sym, x)
print("Symbolic derivative f'(x):", f_prime_sym)

# Solve for c in (a,b) so that f'(c) equals the average slope.
# That is, find c such that: f'(c) = (f(b)-f(a))/(b-a)
c_solutions = sp.solve(sp.Eq(f_prime_sym, average_slope), x)
# Filter solutions that lie in the open interval (a,b)
c_symbolic = [sol for sol in c_solutions if sol > a and sol < b]
print("Symbolic solution for c in (a, b):", c_symbolic)

# Choose the first valid solution as our c value (if any)
if c_symbolic:
    c_value_sym = float(c_symbolic[0])
else:
    c_value_sym = None
print("Chosen symbolic c value:", c_value_sym)

# Define a numerical derivative using the central difference method
def numerical_derivative(func, x_val, h=1e-5):
    return (func(x_val + h) - func(x_val - h)) / (2 * h)

# Define the function h(x) = f'(x) - average_slope,
# where f'(x) is approximated numerically.
def h_func(x_val):
    return numerical_derivative(f_numeric, x_val) - average_slope

# Use Newton's method to numerically solve h(x) = 0 for c, with an
# initial guess at the midpoint.
initial_guess = (a + b) / 2.0
c_numerical = newton(h_func, initial_guess)
print("Numerical solution for c using Newton's method:",
      c_numerical)
print("f'(c) computed numerically =",
      numerical_derivative(f_numeric, c_numerical))
print("Average slope =", average_slope)

# Visualization
# Generate x values for plotting that cover a bit beyond the
# interval [a,b]
x_vals = np.linspace(a - 1, b + 1, 400)
f_vals = f_numeric(x_vals)

# Define the secant line connecting (a, f(a)) and (b, f(b))
secant_line = fa + average_slope * (x_vals - a)

plt.figure(figsize=(8, 6))
plt.plot(x_vals, f_vals, label='f(x) = x^2', color='blue')
plt.plot(x_vals, secant_line, label='Secant line from (a, f(a)) to (b, f(b))',
         color='green', linestyle='--')
plt.scatter([a, b], [fa, fb], color='red', zorder=5,
            label='Endpoints (a, f(a)) and (b, f(b))')

# Plot the tangent line at the computed c value (if available)
if c_value_sym is not None:
    tangent_line = f_numeric(c_value_sym) + numerical_derivative(f_numeric, c_value_sym) * (x_vals - c_value_sym)
    plt.plot(x_vals, tangent_line, label='Tangent at c',
             color='magenta', linestyle=':')
    plt.scatter([c_value_sym], [f_numeric(c_value_sym)],
                color='black', zorder=5,
                label="c where f'(c) = secant slope")

plt.title('Illustration of the Mean Value Theorem')
plt.xlabel('x')
plt.ylabel('f(x)')
plt.legend()
plt.grid(True)
plt.show()
```

## 第17章

## 增函数与减函数

### 预备知识与定义

设 $f: I \to \mathbb{R}$ 是定义在区间 $I \subseteq \mathbb{R}$ 上的函数。如果对于所有满足 $x < y$ 的 $x, y \in I$，都有
$$f(x) \leq f(y),$$
则称函数 $f$ 在 $I$ 上是*递增*的。如果对于所有满足 $x < y$ 的 $x, y \in I$，不等式是严格的，即 $f(x) < f(y)$，则称该函数是*严格递增*的。类似地，如果对于所有满足 $x < y$ 的 $x, y \in I$，都有
$$f(x) \geq f(y),$$
则称函数 $f$ 在 $I$ 上是*递减*的；在相同条件下，如果 $f(x) > f(y)$，则称其为*严格递减*。一个既非严格递增也非严格递减的函数可能表现出每种行为的片段，这些片段由其导数的符号（如果存在）决定。

在单调性研究中，$f$ 的*导数*至关重要。当 $f$ 在 $I$ 的一个开子集上可微时，导数 $f'(x)$ 的符号为确定单调行为区间提供了有效标准。特别地，如果在 $I$ 的一个子区间内，对所有 $x$ 都有 $f'(x) > 0$，则 $f$ 在该子区间上严格递增；如果 $f'(x) < 0$，则 $f$ 严格递减。当 $f'(x)$ 为零或不存在时，相应的点被指定为*临界点*。

### 通过导数判断单调性

对于在区间 $I$ 上可微的函数 $f$，中值定理保证导数是变化的局部指示器。更精确地说，如果在开子区间 $J \subset I$ 内，对所有 $x$ 都有 $f'(x) > 0$，那么对于任意两个满足 $x_1 < x_2$ 的点 $x_1, x_2 \in J$，存在某个 $\xi \in (x_1, x_2)$，使得

$$f(x_2) - f(x_1) = f'(\xi)(x_2 - x_1) > 0,$$

此结果是中值定理的直接推论，并强调了导数恒正意味着函数在 $J$ 上严格递增这一事实。类似地，如果在 $J$ 内对所有 $x$ 都有 $f'(x) < 0$，则 $f$ 在该子区间上严格递减。

导数 $f'(x)$ 在一个区间上恒等于零的情况值得特别关注。在此情况下，根据中值定理，函数 $f$ 在该区间上是常数。因此，导数的统一符号在确定 $f$ 的单调性方面起着决定性作用。

### 临界点及其分析

点 $c \in I$ 被定义为 $f$ 的*临界点*，如果 $f'(c) = 0$ 或 $f'(c)$ 未定义。临界点之所以引起极大兴趣，是因为它们是函数可能经历单调行为变化的候选点。*一阶导数检验*为分析此类行为提供了有力工具。假设 $c$ 是 $I$ 的一个内点，且 $f$ 在子区间 $I_1 = (a, c)$ 和 $I_2 = (c, b)$ 上可微，其中 $a, c, b \in I$ 且 $a < c < b$。如果导数 $f'(x)$ 在 $I_1$ 上为正，在 $I_2$ 上变为负，则 $c$ 是 $f$ 取得局部最大值的点。反之，如果 $f'(x)$ 在 $c$ 处由负变正，则 $c$ 处存在局部最小值。当 $f'(x)$ 在 $c$ 两侧的符号保持不变时，这样的点可能对应于一个平台，或者在具有更高阶水平接触的意义上对应于一个拐点。

临界点的分析涉及仔细验证 $f$ 在这些点附近的行为。在许多情况下，通过将定义域划分为由临界值分隔的子区间，可以促进单调性的确定。随后检查每个子区间上 $f'$ 的符号，即可对函数 $f$ 递增、递减或保持恒定的区间进行完整刻画。通过这种方式，导数为识别 $f$ 变化率的定量变化提供了精确的工具。

## 确定单调区间的标准方法

给定一个在区间 $I$ 上连续可微的函数 $f$，确定其递增和递减区间的标准方法始于确定集合

$\{x \in I \mid f'(x) = 0 \text{ 或 } f'(x) \text{ 无定义}\}$。

该集合的元素作为子区间的边界，在这些子区间上导数的符号保持不变。在每个得到的子区间上，选取一个代表点来测试 $f'(x)$ 的符号。正值表明 $f$ 在该子区间上严格递增，而负值则表明 $f$ 严格递减。这个过程不仅定位了 $f$ 的单调行为，还阐明了每个临界点与局部极值之间的关系。

上述框架与实分析的严格基础紧密相连。该方法的每一步都由经典结果支持，并强化了微分学与函数定性行为之间的联系。通过对 $f$ 的导数进行详细考察，其图像的结构得以阐明，并且函数的整体行为在数学分析的严格框架内变得易于理解。

## Python 代码片段

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# --------------------------------------------------
# 本脚本演示了关于递增和递减函数章节的关键概念。具体来说，它：
#   - 定义了一个函数 $f(x)$ 并计算其导数 $f'(x)$。
#   - 在给定定义域内找到 f'(x)=0 的临界点。
#   - 基于导数的符号分析单调性。
#   - 使用了中值定理的思想：对于区间内任意 x1, x2，若
#     f'(x) > 0 (或 < 0)，则 f(x2) - f(x1) = f'(\xi)(x2 - x1) > 0 (或 < 0)。
#   - 绘制函数及其导数的图像，并标记临界点。
#
# 说明的重要方程：
#     f(x2) - f(x1) = f'(\xi) (x2-x1)     其中 \xi 在 (x1, x2) 内
#     若 f' > 0 则 f 严格递增，若 f' < 0 则 f 严格递减。
# --------------------------------------------------

def find_critical_points(f, x, domain_interval=(-10, 10)):
    """
    计算导数 f'(x) 并在给定的定义域区间内找到临界点（f'(x)=0 的点）。
    """
    # 计算导数
    fprime = sp.diff(f, x)

    # 使用 Sympy 的 solveset 在指定区间内求解 f'(x) = 0。
    interval = sp.Interval(domain_interval[0], domain_interval[1])
    crit_set = sp.solveset(fprime, x, domain=interval)

    # 将集合转换为排序后的浮点数列表
    critical_points = list(crit_set)
    critical_points = sorted([sp.N(pt) for pt in critical_points])

    return fprime, critical_points

def analyze_monotonicity(f, x, critical_points, domain_interval=(-10, 10)):
    """
    将定义域划分为由临界点定义的子区间，并评估每个子区间内导数的符号。

    返回一个元组列表：(左端点, 右端点, 行为)，其中：
        - 若子区间内 f'(x) > 0，则行为为 "Increasing"（递增），
          若 f'(x) < 0，则为 "Decreasing"（递减），否则为 "Constant/Undetermined"（恒定/未定）。
    """
    intervals = []
    a, b = domain_interval
    # 创建分点：定义域端点和内部的临界点
    partition = [a] + critical_points + [b]

    # 获取导函数
    fprime = sp.diff(f, x)

    # 通过选择测试点（中点）来测试每个子区间内导数的符号
    for i in range(len(partition) - 1):
        left = partition[i]
        right = partition[i + 1]
        test_point = (left + right) / 2
        # 在测试点处评估导数
        sign_val = sp.N(fprime.subs(x, test_point))
        if sign_val > 0:
            behavior = "Increasing"
        elif sign_val < 0:
            behavior = "Decreasing"
        else:
            behavior = "Constant/Undetermined"

        intervals.append((left, right, behavior))
    return intervals

def plot_function_and_derivative(f, x, domain_interval=(-10, 10),
                               critical_points=[]):
    """
    在指定定义域上绘制函数 f(x) 及其导数 f'(x) 的图像。
    临界点会在图上标记出来。
    """
    # 使用 lambdify 将 sympy 表达式转换为数值函数。
    f_lambd = sp.lambdify(x, f, 'numpy')
    fprime = sp.diff(f, x)
    fprime_lambd = sp.lambdify(x, fprime, 'numpy')

    a, b = domain_interval
    x_vals = np.linspace(a, b, 400)
    f_vals = f_lambd(x_vals)
    fprime_vals = fprime_lambd(x_vals)

    plt.figure(figsize=(10, 6))
    plt.plot(x_vals, f_vals, label='f(x)', color='blue')
    plt.plot(x_vals, fprime_vals, label="f'(x)", linestyle='--',
             color='orange')

    # 在 f(x) 上标记临界点
    for cp in critical_points:
        cp_val = f_lambd(cp)
        plt.plot(cp, cp_val, 'ro')
        plt.annotate(f"({cp:.2f}, {cp_val:.2f})", (cp, cp_val),
                     textcoords="offset points", xytext=(0,10),
                     ha='center')

    plt.xlabel('x')
    plt.ylabel('y')
    plt.title("函数 f(x) 及其导数 f'(x)")
    plt.legend()
    plt.grid(True)
    plt.show()

if __name__ == "__main__":
    # 定义符号变量和示例函数：
    x = sp.symbols('x')
    # 示例函数：f(x) = x^3 - 3*x + 1
    f = x**3 - 3*x + 1

    # 定义分析的定义域
    domain_interval = (-5, 5)

    # 计算定义域内的导数和临界点
    fprime, critical_points = find_critical_points(f, x,
                                                   domain_interval)
    print("函数 f(x):", f)
    print("导数 f'(x):", sp.simplify(fprime))
    print("区间 {} 内的临界点: {}".format(domain_interval, critical_points))

    # 基于临界点和导数符号分析单调性
    intervals = analyze_monotonicity(f, x, critical_points,
                                     domain_interval)
    print("\n单调性区间分析:")
    for inter in intervals:
        left, right, behavior = inter
        print("区间 [{:.2f}, {:.2f}]: {}".format(left, right,
                                                    behavior))

    # 绘制函数及其导数以及临界点
    plot_function_and_derivative(f, x, domain_interval,
                                critical_points)
```

## 第 18 章

## 凹性、拐点与曲线描绘

### 凹性与二阶导数分析

#### 1 定义与刻画

设 $f: I \to \mathbb{R}$ 是定义在区间 $I \subseteq \mathbb{R}$ 上的函数。如果对于每个 $x \in J$（其中 $J \subseteq I$ 是一个子区间），二阶导数满足

$f''(x) > 0$，

则称该函数在子区间 $J$ 上是*凹向上*的。

这个条件意味着一阶导数 $f'(x)$ 的变化率为正，表明随着 $x$ 的增加，$f$ 图像上切线的斜率也在增加。因此，$f$ 的图像位于其切线之上，并且连接图像上两个不同点的任何弦都位于曲线下方。

反之，如果对于所有 $x \in J$，

$f''(x) < 0$，

则称函数在 $J$ 上是*凹向下*的。

在这种情况下，一阶导数在 $J$ 上递减，因此 $f$ 的图像位于其切线之下，并且连接图像上两点的任何弦都位于曲线上方。$f''(x)$ 的大小和符号是曲率的精确指标，并提供了图像弯曲程度的可量化度量。

#### 2 通过泰勒展开的解析洞察

对凹性本质的严格洞察来自于 $f$ 在点 $x_0 \in I$ 处的二阶泰勒展开，其表达式为

$$f(x_0 + h) = f(x_0) + f'(x_0)h + \frac{1}{2}f''(x_0)h^2 + o(h^2),$$

其中 $h$ 表示一个小的增量，$o(h^2)$ 代表高阶项。在 $x_0$ 附近，二次项 $\frac{1}{2}f''(x_0)h^2$ 主导了与线性近似的偏差。因此，$f''(x_0)$ 的符号决定了局部近似是向上弯曲还是向下弯曲，这直接与凹性的定义相关。这个展开强调了二阶导数与 $f$ 的曲率之间的内在联系。

### 拐点：定义与判据

拐点是 $f$ 图像上凹向上和凹向下行为发生转变的点。形式上，点 $c \in I$ 是一个拐点，如果存在一个邻域 $(c - \delta, c + \delta)$（其中 $\delta > 0$），使得当 $x$ 穿过 $c$ 时，$f''(x)$ 的符号发生变化。虽然这种变化的一个必要条件通常是

$$f''(c) = 0,$$

但仅凭这个等式并不能保证拐点的存在；决定性的是 $f''(x)$ 在 $c$ 左右区间上的实际符号变化。

确定拐点需要仔细地将定义域划分为 $f''(x)$ 符号保持不变的子区间。$f''(x)$ 为零或不存在的点必须通过测试这些点周围任意小区间内 $f''(x)$ 的行为来仔细审查。符号变化的确认验证了 $c$ 是 $f$ 的一个真正的拐点，从而丰富了对函数几何性质的理解。

## 通过二阶导数分析进行曲线绘制的技巧

综合运用一阶和二阶导数的信息，对于准确绘制函数 $f$ 的图像至关重要。该过程始于识别临界点并划分定义域，随后应用二阶导数分析来确定函数凹向上或凹向下的区间。拐点的精确位置由 $f''(x)$ 的符号变化确定，这进一步细化了图像的轮廓。

在 $f''(x)$ 保持恒定符号的每个子区间上，函数表现出一致的曲率行为。$f''(x)$ 为正的区域表明图像向上弯曲，而 $f''(x)$ 为负的区域则表示向下弯曲。当这些曲率属性与一阶导数的信息相结合时，它们就变得非常有用；例如，通过注意这些极值点是否出现在特定凹性的区域，可以极大地帮助识别局部极值。

对导数数据的协同分析，将曲线绘制的过程转变为一个既有条理又精确的过程。$f''(x)$ 所指示的曲率提供了额外的细节层次，阐明了 $f$ 的行为，特别是在一阶导数消失或发生快速变化的点附近。通过根据 $f''(x)$ 符号的恒定性来划分定义域并标记拐点，可以获得更完整、更细致的 $f$ 图像。这种方法有助于忠实地再现函数的内在几何特性，并提高了绘图的整体可靠性。

## Python 代码片段

```python
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# Define the symbolic variable and function
x = sp.symbols('x')
# Sample function: $f(x) = x^3 - 3x^2 + 2$
f_expr = x**3 - 3*x**2 + 2

# Compute the first and second derivatives symbolically
f_prime_expr = sp.diff(f_expr, x)
f_double_expr = sp.diff(f_expr, x, 2)

# Solve for inflection points where the second derivative equals zero
inflection_points = sp.solve(f_double_expr, x)

# Print the symbolic expressions and inflection point(s)
print("Function f(x):", f_expr)
print("First derivative f'(x):", f_prime_expr)
print("Second derivative f''(x):", f_double_expr)
print("Inflection Point(s):", inflection_points)

# Convert symbolic expressions to numerical functions for plotting and evaluation
f_num = sp.lambdify(x, f_expr, 'numpy')
f_prime_num = sp.lambdify(x, f_prime_expr, 'numpy')
f_double_num = sp.lambdify(x, f_double_expr, 'numpy')

def taylor_second_order(expr, a):
    """
    Compute the second-order Taylor polynomial (quadratic approximation) of a given
    symbolic expression 'expr' around the point x = a.

    The formula used is:
      T_2(x) = f(a) + f'(a)*(x - a) + 0.5 * f''(a)*(x - a)^2
    """
    f_a = expr.subs(x, a)
    f_prime_a = sp.diff(expr, x).subs(x, a)
    f_double_a = sp.diff(expr, x, 2).subs(x, a)
    T2 = f_a + f_prime_a * (x - a) + sp.Rational(1, 2) * f_double_a * (x - a)**2
    return sp.simplify(T2)

# Choose a point for the Taylor expansion; here, a = 2 (a critical point where f'(2)=0 and f''(2)>0)
a = 2
T2_expr = taylor_second_order(f_expr, a)
print("\nSecond-Order Taylor Expansion around x = {}:".format(a))
print(T2_expr)

# Lambdify the Taylor expansion for numerical evaluation
T2_num = sp.lambdify(x, T2_expr, 'numpy')

# Define a domain for numerical evaluation and plotting
x_vals = np.linspace(-1, 4, 400)
y_vals = f_num(x_vals)
y_taylor = T2_num(x_vals)
y_double = f_double_num(x_vals)

# Plot the function f(x) and its second-order Taylor approximation
plt.figure(figsize=(10, 6))
plt.plot(x_vals, y_vals, label="f(x) = x^3 - 3x^2 + 2",
        color="blue")
plt.plot(x_vals, y_taylor, label="Taylor Approximation at x = {}".format(a),
        color="red", linestyle="--")

# Mark the inflection point(s) on the graph
for pt in inflection_points:
    pt_val = float(pt)
    plt.axvline(x=pt_val, color="green", linestyle=":",
                label="Inflection Point at x = {:.2f}".format(pt_val))
    plt.plot(pt_val, f_num(pt_val), "ko",
             label="f({:.2f}) = {:.2f}".format(pt_val,
                                              f_num(pt_val)))

# Annotate concavity regions:
# For f(x) = x^3 - 3x^2 + 2, the second derivative is f''(x) = 6x - 6.
# Therefore, the function is concave downward (f''(x) < 0) when x < 1,
# and concave upward (f''(x) > 0) when x > 1.
plt.axvspan(-1, 1, color="orange", alpha=0.1, label="Concave Down (f''(x) < 0)")
plt.axvspan(1, 4, color="cyan", alpha=0.1, label="Concave Up (f''(x) > 0)")

plt.title("Curve Sketching: Concavity, Inflection Points, and Taylor Expansion")
plt.xlabel("x")
plt.ylabel("f(x)")
plt.legend(loc="best")
plt.grid(True)
plt.show()

if __name__ == "__main__":
    pass
```

## 第19章

## 优化问题

## 临界点与最优性的必要条件

设 $f: I \rightarrow \mathbb{R}$ 是一个定义在区间 $I \subseteq \mathbb{R}$ 上且满足适当光滑性条件的函数。寻找极值的过程始于识别候选点，即所谓的临界点。点 $x_0 \in I$ 被称为临界点，如果 $f'(x_0) = 0$ 或者 $f'$ 在 $x_0$ 处不存在。在可微函数的背景下，条件

$f'(x_0) = 0$

是 $x_0$ 为局部极值点的必要条件。因此，临界点自然成为局部极大值或极小值的候选点。这些候选点的确定是基于导数的优化问题分析的基础。

## 局部极值与二阶导数检验

在分离出临界点之后，下一步涉及使用二阶导数技术对这些点的性质进行分类。假设 $f$ 在临界点 $x_0$（其中 $f'(x_0) = 0$）的邻域内二阶可微。二阶导数检验断言，如果

$f''(x_0) > 0,$

则函数在 $x_0$ 附近表现出凹向上的行为，因此 $x_0$ 是一个局部最小值点。相反，如果

$$f''(x_0) < 0,$$

则函数表现出凹向下的行为，从而将 $x_0$ 指定为局部最大值点。在 $f''(x_0) = 0$ 的情况下，二阶导数检验变得不确定，需要检查高阶导数或使用替代标准。通过考虑泰勒级数展开式，可以进一步阐明 $f$ 在 $x_0$ 附近的局部行为，

$$f(x) = f(x_0) + \frac{f''(x_0)}{2}(x - x_0)^2 + \frac{f'''(x_0)}{6}(x - x_0)^3 + \cdots,$$

该展开式概括了函数在临界点周围的曲率特征。

## 全局优化与端点分析

识别全局极值需要进行超越内部临界点的全面研究。当 $f$ 定义在一个闭且有界的区间上，例如 $[a, b]$ 时，极值定理保证了绝对最大值和最小值的存在。因此，除了检查 $(a, b)$ 内的临界点外，还必须在端点 $a$ 和 $b$ 处评估函数。形式上，如果

$$f: [a, b] \to \mathbb{R}$$

是连续的，那么

$$\max\{f(x): x \in S \cup \{a, b\}\} \quad \text{and} \quad \min\{f(x): x \in S \cup \{a, b\}\},$$

其中 $S = \{x \in (a, b): f'(x) = 0\}$，分别给出全局最大值和最小值。对这些候选点进行严格的评估，这些点源于导数考虑和边界分析，对于解决紧致定义域内的优化问题至关重要。

## Python 代码片段

```python
# Import necessary libraries for symbolic computation, numerical evaluation, and plotting
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Define the symbolic variable
x = sp.symbols('x')

# Define the function f(x) for optimization.
# For demonstration, we choose f(x) = x^3 - 3*x^2 + 4.
f = x**3 - 3*x**2 + 4

# Compute the first derivative f'(x)
f_prime = sp.diff(f, x)
print("First derivative f'(x):", sp.simplify(f_prime))

# Compute the critical points by setting f'(x) = 0
critical_points = sp.solve(f_prime, x)
print("Critical Points:", critical_points)

# Compute the second derivative f''(x)
f_double_prime = sp.diff(f_prime, x)
print("Second derivative f''(x):", sp.simplify(f_double_prime))

# Evaluate the second derivative at each critical point to classify
# their nature
for cp in critical_points:
    second_deriv_value = f_double_prime.subs(x, cp)
    if second_deriv_value > 0:
        nature = "Local Minimum"
    elif second_deriv_value < 0:
        nature = "Local Maximum"
    else:
        nature = "Inconclusive (use higher-order tests or alternative criteria)"
    print(f"At x = {cp}: f''(x) = {second_deriv_value} => {nature}")

# Example of global optimization on a closed interval [a, b]
# Here we set a = 0 and b = 3 for demonstration purposes
a_val = 0
b_val = 3

# Filter critical points that lie within the interval [a, b]
critical_points_interval = [cp for cp in critical_points if cp >= a_val and cp <= b_val]
print(f"Critical Points within the interval [{a_val}, {b_val}]:",
      critical_points_interval)

# Create a list of candidates including the endpoints and critical
# points within the interval
candidates = critical_points_interval + [a_val, b_val]

# Evaluate f(x) at each candidate point
candidate_values = [(cp, sp.N(f.subs(x, cp))) for cp in candidates]
print("Candidate points and their f(x) values:")
```

for cp, val in candidate_values:
    print(f"  x = {cp}, f(x) = {val}")

# 根据候选点评估结果确定全局最小值和最大值
global_min = min(candidate_values, key=lambda t: t[1])
global_max = max(candidate_values, key=lambda t: t[1])
print(f"全局最小值位于 x = {global_min[0]}, f(x) = {global_min[1]}")
print(f"全局最大值位于 x = {global_max[0]}, f(x) = {global_max[1]}")

# 可选：绘制函数、临界点和端点以进行可视化理解
# 从符号表达式创建数值函数
f_numeric = sp.lambdify(x, f, 'numpy')

# 定义用于绘图的x值范围，略微超出区间[a, b]
x_vals = np.linspace(a_val - 1, b_val + 1, 400)
y_vals = f_numeric(x_vals)

# 绘制函数
plt.figure(figsize=(8, 6))
plt.plot(x_vals, y_vals, label="$f(x)$", color="blue")
plt.xlabel("x")
plt.ylabel("$f(x)$")
plt.title("$f(x) = x^3 - 3x^2 + 4$ 的可视化，包含临界点和端点")
plt.grid(True)

# 在图上标记候选点
for cp, val in candidate_values:
    plt.plot(cp, val, 'ro')  # 绘制为红点
    plt.annotate(f"({cp}, {np.round(val, 2)})", xy=(cp, val),
                 xytext=(5, -15),
                 textcoords="offset points",
                 arrowprops=dict(arrowstyle="->", color="red"))

plt.legend()
plt.show()

## 第20章

## 运动中的应用：速度与加速度

### 运动的数学建模

物理运动通过将一个连续可微函数 $s: I \rightarrow \mathbb{R}$ 与粒子或物体在区间 $I \subseteq \mathbb{R}$ 上的位置相关联来建模，其中自变量 $t$ 代表时间。在这个框架下，函数 $s(t)$ 编码了物体在每个时刻的空间位置。这种表述允许通过调用微积分的强大方法对运动进行严格分析。通常假设函数 $s(t)$ 具备必要的光滑性，使其导数存在并能准确捕捉物体位置的变化。

### 速度作为位置的一阶导数

速度的概念自然地源于研究位置随时间变化的速率。形式上，时间 $t$ 的瞬时速度由导数定义：

$$v(t) = \frac{ds}{dt}(t),$$

它表示位置在无穷小时间间隔上的平均变化率的极限。速度函数 $v(t)$ 包含了运动的大小和方向。当 $s(t)$ 在区间 $I$ 上可微时，值 $v(t)$ 提供了位置变化的局部线性近似，保证了在足够短的时间间隔内，位移 $\Delta s$ 近似等于 $v(t)\Delta t$。这种基于导数的方法不仅形式化了速度和方向的概念，也为进一步分析动态行为奠定了基础。

### 加速度作为速度的导数

通过考虑速度变化的速率，运动的分析得以深化。瞬时加速度定义为速度函数关于时间的导数：

$$a(t) = \frac{dv}{dt}(t) = \frac{d^2s}{dt^2}(t).$$

这个二阶导数衡量了位置函数的曲率，指示了速度随时间如何演变。$a(t)$ 的正值表示速度在增加，而负值则表示速度在减小。加速度函数 $a(t)$ 在表征粒子在变化力作用下的动态响应方面至关重要。它的计算不仅允许评估瞬时变化率，也是建立物理系统微分方程模型的关键要素。

### 现实世界运动的建模

在实际应用中，函数 $s(t)$、$v(t)$ 和 $a(t)$ 在从天体运动到车辆交通动力学等各种建模场景中扮演着重要角色。例如，在分析汽车运动时，位置函数 $s(t)$ 可能基于经验数据，其一阶和二阶导数分别提供了车辆速度和加速度变化率的见解。在此类背景下，导数 $v(t) = \frac{ds}{dt}(t)$ 被用于确定任意给定时刻的瞬时速度，这对于安全评估和性能评估至关重要。同样，加速度 $a(t) = \frac{d^2s}{dt^2}(t)$ 通过应用牛顿第二定律，有助于理解作用于车辆的力，如摩擦力和空气阻力。

在此背景下的数学分析通常伴随着对极限过程和连续性条件的研究，确保从平均测量到瞬时测量的过渡既严格又反映物理现实。这种基于导数的方法提供了一个统一的原则，将抽象的数学构造与有形的物理量联系起来。在许多问题中，速度和加速度之间的相互作用通过使用诸如中值定理等技术来研究，该定理保证了中间变化率的存在，或者通过考虑这些函数在初始条件或外力施加的各种约束下的行为来研究。

微积分所提供的精确数学表述因此有助于阐明位置、速度和加速度之间的复杂关系。通过这种方式，导数不仅量化了运动的各个方面，还促进了预测建模和对受动态刺激系统进行校准。

## Python 代码片段

```python
# 导入必要的库
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# -------------------------
# 符号定义
# -------------------------
# 定义时间符号
t = sp.symbols('t')

# 定义一个示例位置函数 s(t)
# 例如，考虑 s(t) = 3*t**3 - 5*t**2 + 2*t + 1
s = 3*t**3 - 5*t**2 + 2*t + 1

# 计算一阶导数得到速度 v(t) = ds/dt
v = sp.diff(s, t)

# 计算二阶导数得到加速度 a(t) = d^2s/dt^2
a = sp.diff(s, t, 2)

# 输出符号表达式
print("符号位置 s(t):", s)
print("符号速度 v(t):", v)
print("符号加速度 a(t):", a)

# 使用 lambdify 将符号表达式转换为数值函数
s_func = sp.lambdify(t, s, 'numpy')
v_func = sp.lambdify(t, v, 'numpy')
a_func = sp.lambdify(t, a, 'numpy')

# -----------------------------
# 数值评估和绘图
# -----------------------------
# 创建用于绘图的时间值数组
t_vals = np.linspace(0, 2, 400)  # 时间间隔从0到2秒

# 在这些时间值处评估位置、速度和加速度
s_vals = s_func(t_vals)
v_vals = v_func(t_vals)
a_vals = a_func(t_vals)

# -----------------------------
# 使用有限差分进行数值微分
# -----------------------------
def numerical_derivative(f, x, h=1e-5):
    """
    使用中心差分法计算函数 f 在点 x 处的一阶导数。
    """
    return (f(x + h) - f(x - h)) / (2 * h)

def numerical_second_derivative(f, x, h=1e-5):
    """
    使用中心差分法计算函数 f 在点 x 处的二阶导数。
    """
    return (f(x + h) - 2 * f(x) + f(x - h)) / (h ** 2)

# 定义一个特定点来评估数值导数（例如，t0 = 1.0）
t0 = 1.0
v_numeric = numerical_derivative(s_func, t0)
a_numeric = numerical_second_derivative(s_func, t0)

print("\n在 t = {:.2f} 处的数值速度: {:.5f}".format(t0, v_numeric))
print("在 t = {:.2f} 处的数值加速度: {:.5f}".format(t0, a_numeric))

# -----------------------------
# 绘制位置、速度和加速度
# -----------------------------
plt.figure(figsize=(10, 8))

# 绘制位置
```

plt.subplot(3, 1, 1)
plt.plot(t_vals, s_vals, 'b', label='位置 s(t)')
plt.title('位置随时间变化')
plt.xlabel('时间 (t)')
plt.ylabel('位置 s(t)')
plt.legend()
plt.grid(True)

# 绘制速度
plt.subplot(3, 1, 2)
plt.plot(t_vals, v_vals, 'r', label='速度 v(t)')
plt.title('速度随时间变化')
plt.xlabel('时间 (t)')
plt.ylabel('速度 v(t)')
plt.legend()
plt.grid(True)

# 绘制加速度
plt.subplot(3, 1, 3)
plt.plot(t_vals, a_vals, 'g', label='加速度 a(t)')
plt.title('加速度随时间变化')
plt.xlabel('时间 (t)')
plt.ylabel('加速度 a(t)')
plt.legend()
plt.grid(True)

plt.tight_layout()
plt.show()

# -------------------------
# 中值定理演示
# -------------------------
# 对于一个连续且可微的函数，中值定理（MVT）指出：
# 在区间 (a, b) 内存在一点 c，使得
# f'(c) = (f(b) - f(a)) / (b - a)
# 这里，我们将此应用于我们的位置函数 s(t)。

# 选择一个区间 [a_time, b_time]
a_time = 0.5
b_time = 1.5

# 计算区间上的平均变化率
avg_rate = (s_func(b_time) - s_func(a_time)) / (b_time - a_time)
print("\n在 t = {:.2f} 和 t = {:.2f} 之间的平均变化率: {:.5f}".format(a_time, b_time, avg_rate))

# 使用数值速度函数搜索满足 v(c) = avg_rate 的点 c
c_candidates = np.linspace(a_time, b_time, 1000)
v_candidates = v_func(c_candidates)
# 找到绝对差值最小的候选点
c_index = np.argmin(np.abs(v_candidates - avg_rate))
c_value = c_candidates[c_index]

print("根据中值定理，在 ({:.2f}, {:.2f}) 内存在一点 c，其近似值为: {:.5f}".format(a_time, b_time, c_value))
print("在 c 点的速度，v(c) = {:.5f}".format(v_func(c_value)))

## 第 21 章

## 洛必达法则

### 不定式的基础

当计算两个函数商的极限时，如果分子和分母各自的极限无法得出确定的结果，就会出现不定式。在许多情况下，如果

$$\lim_{x \to c} f(x) = 0 \quad \text{且} \quad \lim_{x \to c} g(x) = 0,$$

或

$$\lim_{x \to c} f(x) = \pm\infty \quad \text{且} \quad \lim_{x \to c} g(x) = \pm\infty,$$

那么表达式

$$\lim_{x \to c} \frac{f(x)}{g(x)}$$

分别被归类为 $\frac{0}{0}$ 型或 $\frac{\infty}{\infty}$ 型不定式。这些形式固有的模糊性源于函数趋近其极限时相互竞争的速率。需要一种利用微分学的精细、严谨的分析来解决这些不确定性。在许多情况下，其他形式如 $0 \cdot \infty$、$\infty - \infty$ 或 $1^\infty$ 可以通过代数运算转化为主要的商形式之一，从而允许应用更系统的方法。

### 正式陈述与理论基础

假设 $f$ 和 $g$ 是定义在包含点 $c$ 的开区间 $I$ 上的函数，可能在 $c$ 点本身除外，并且两个函数在 $I \setminus \{c\}$ 上可微。如果

$$\lim_{x \to c} f(x) = 0 \quad \text{且} \quad \lim_{x \to c} g(x) = 0,$$

或

$$\lim_{x \to c} f(x) = \pm \infty \quad \text{且} \quad \lim_{x \to c} g(x) = \pm \infty,$$

并且对于每个 $x \in I \setminus \{c\}$，$g'(x) \neq 0$，那么该法则可以陈述如下：如果极限

$$L = \lim_{x \to c} \frac{f'(x)}{g'(x)}$$

存在或等于 $+\infty$ 或 $-\infty$，那么

$$\lim_{x \to c} \frac{f(x)}{g(x)} = L.$$

这个结论通常是通过调用柯西中值定理来建立的，该定理在函数的可微性与其商的行为之间提供了必要的技术桥梁。此外，该定理自然地扩展到自变量趋于无穷大的情况，即当 $x \to \infty$ 或 $x \to -\infty$ 时。在相应的条件下，将趋近有限极限的变量替换为无穷极限仍然保持结果的有效性。

### 在求解不定式极限中的应用

利用洛必达法则求解极限的过程涉及检查那些直接代入会产生 $\frac{0}{0}$ 或 $\frac{\infty}{\infty}$ 形式的函数。在验证了可微性条件以及分母导数在所关注点附近不为零之后，计算导数 $f'(x)$ 和 $g'(x)$，然后考虑极限

$$\lim_{x \to c} \frac{f'(x)}{g'(x)}.$$

在许多情况下，新形成的极限在解析上比原始商更容易处理。有时，当连续求导仍然导致不定式时，该过程需要反复应用该法则。在整个分析过程中，必须仔细注意基本假设，确保可微性标准保持满足，并且导数不会以损害法则适用性的方式消失。

各种具有挑战性的极限，特别是涉及指数、对数、三角函数或多项式函数的极限，都可以用这种技术解决。例如，形如

$$\lim_{x \to 0} \frac{e^x - 1}{x},$$

或

$$\lim_{x \to \infty} \frac{\ln x}{x},$$

的极限，在初始代入产生必要的不定式后，证明是适合该方法的。在每种情况下，导数的精确计算阐明了函数在指定点附近的主要行为，从而揭示了真实的极限。

洛必达法则的应用不仅提供了一个有效的计算工具，而且丰富了对函数行为与微分学之间相互作用的理论理解。对其使用的严格证明，以及对所有假设的仔细验证，构成了高等数学分析的重要组成部分。

## Python 代码片段

```python
import sympy as sp

def is_indeterminate(f, g, x, limit_point):
    """
    检查 f(x) 和 g(x) 在 limit_point 处的极限是否导致
    不定式，特别是 0/0 或 inf/inf。
    """
    Lf = sp.limit(f, x, limit_point)
    Lg = sp.limit(g, x, limit_point)

    # 检查 0/0 不定式
    if Lf == 0 and Lg == 0:
        return True
    # 检查 inf/inf 不定式
    if (Lf in [sp.oo, -sp.oo]) and (Lg in [sp.oo, -sp.oo]):
        return True
    return False

def apply_lhopital(f, g, x, limit_point, max_iterations=5):
    """
    应用洛必达法则计算当 x 趋近 limit_point 时商 f(x)/g(x) 的极限。

    参数：
        f           : 分子函数（sympy 表达式）
        g           : 分母函数（sympy 表达式）
        x           : 自变量（sympy 符号）
        limit_point : 极限评估点（可以是有限数或 sp.oo/-sp.oo）
        max_iterations : 应用洛必达法则的最大迭代次数

    返回：
        迭代应用洛必达法则后 f(x)/g(x) 的极限（如果可能）。
    """
    # 如果极限最初不是不定式，则直接返回评估的极限。
    if not is_indeterminate(f, g, x, limit_point):
        return sp.limit(f / g, x, limit_point)

    iteration = 0
    while iteration < max_iterations:
        # 对分子和分母求导
        f = sp.diff(f, x)
        g = sp.diff(g, x)
        iteration += 1

        # 如果新形式不再是不定式，则评估并返回极限。
        if not is_indeterminate(f, g, x, limit_point):
            return sp.limit(f / g, x, limit_point)

    # 在 max_iterations 之后，即使仍然是不定式，也尝试最终评估。
    return sp.limit(f / g, x, limit_point)

def main():
    # 为我们的计算定义符号
    x = sp.symbols('x')

    print("使用 sympy 演示洛必达法则\n")

    # 示例 1：计算当 x -> 0 时 (exp(x) - 1) / x 的极限
    f1 = sp.exp(x) - 1
```

## 第22章

## 反导数与不定积分

## 定义与概念框架

定义在区间 $I \subseteq \mathbb{R}$ 上的函数 $f$ 的一个反导数，是定义在 $I$ 上的函数 $F$，使得对于每个 $x \in I$，都有

$$F'(x) = f(x)$$

在此背景下，寻找反导数的过程被视为微分的逆运算。不定积分的符号

$$\int f(x) \, dx$$

表示 $f$ 的所有反导数的集合，即

$$\{F(x) + C \mid C \in \mathbb{R}\}.$$

包含任意常数 $C$ 反映了这样一个事实：常函数的导数为零，因此微分过程无法唯一确定一个单一的反导数。

## 与微分的逆关系

微分算子，由极限过程定义

$$F'(x) = \lim_{h \to 0} \frac{F(x+h) - F(x)}{h},$$

将函数映射到它们的变化率。相反，积分的作用是从其导数重构一个函数，建立了一种逆关系。如果 $F$ 是 $f$ 的一个反导数，那么在 $f$ 连续的任何区间上，有

$$\frac{d}{dx} \left( \int f(x) \, dx \right) = f(x)$$

这一关系强调了积分恢复原始函数（相差一个任意常数）的概念观点，这是从 $F$ 到 $F'$ 过程中信息丢失所固有的细微差别。

## 不定积分的代数性质

反导数的结构受几个基本代数性质的支配，这些性质是积分运算所固有的。如果 $f$ 和 $g$ 是存在反导数的函数，且 $\alpha$、$\beta$ 是任意实数，那么反导数算子的线性性表示为

$$\int [\alpha f(x) + \beta g(x)] \, dx = \alpha \int f(x) \, dx + \beta \int g(x) \, dx.$$

这种线性性质是导数性质的直接结果，并作为许多积分技术的基础。该公式自然地容纳了任意常数的添加，从而确保所有反导数的集合保持仿射空间的结构。

## 积分常数及其作用

表达式

$$\int f(x) \, dx = F(x) + C$$

中积分常数的出现，是微分湮灭常函数这一事实的直接体现。对于任何常数 $C \in \mathbb{R}$，

$$\frac{d}{dx} [F(x) + C] = F'(x) = f(x).$$

因此，每个形如 $F(x)+C$ 的函数都符合 $f$ 的反导数的条件。这一方面在微分方程的更广泛背景下至关重要，其中初始条件通常用于从解族中确定一个唯一的反导数。任意常数封装了微分逆运算所导致的固有歧义，其在微积分的理论发展和实际计算中的妥善管理至关重要。

## Python 代码片段

```python
# 关于反导数和不定积分的综合 Python 代码片段
# 本代码演示了本章讨论的关键概念：
# 1. 反导数（不定积分）的计算。
# 2. 验证反导数的导数恢复原始函数。
# 3. 积分的线性性质。
# 4. 包含积分常数（C）。

import sympy as sp

# 定义符号。'x' 是变量，'C' 代表积分常数。
x, C = sp.symbols('x C')

# ----------------------------------------------------------------------
# 示例 1：多项式函数的反导数
# f(x) = x^2
# 根据定义：
#   F(x) 使得 F'(x) = f(x)
# 反导数计算为：
#   ∫ x^2 dx = x^3/3 + C
f = x**2
F = sp.integrate(f, x)
F_with_constant = F + C

print("f(x) = x^2 的反导数是：")
sp.pprint(F_with_constant)
print("\n验证（对 F(x) 求导应得到 f(x)）：")
sp.pprint(sp.diff(F_with_constant, x))
# 预期输出：对 F(x) 求导得到 x**2

# ----------------------------------------------------------------------
# 示例 2：积分的线性性
# 演示积分是线性算子：
#   ∫ [α f(x) + β g(x)] dx = α ∫ f(x) dx + β ∫ g(x) dx
# 其中 α 和 β 是任意常数。
g = sp.sin(x)  # 令 g(x) = sin(x)
alpha, beta = sp.symbols('alpha beta')

integrated_linear_combination = sp.integrate(alpha * f + beta * g, x)
# 或者，计算单个积分并求和：
linear_combination_check = alpha * sp.integrate(f, x) + beta * sp.integrate(g, x)

print("\nα*x^2 + β*sin(x) 的反导数（直接积分）：")
sp.pprint(integrated_linear_combination + C)  # 添加积分常数

print("\n线性性检查：∫ α*x^2 dx + ∫ β*sin(x) dx：")
sp.pprint(linear_combination_check + C)
# 打印的两个表达式是等价的（相差任意常数 C）

# ----------------------------------------------------------------------
# 示例 3：指数函数的反导数
# 对于 f(x) = e^x，反导数是：
#   ∫ e^x dx = e^x + C
f_exp = sp.exp(x)
F_exp = sp.integrate(f_exp, x) + C

print("\nf(x) = e^x 的反导数是：")
sp.pprint(F_exp)
# 验证自动成立，因为 d/dx[e^x + C] = e^x

# ----------------------------------------------------------------------
# 辅助函数：计算带积分常数的反导数
def compute_antiderivative(function_expr, variable):
    """
    计算给定函数表达式关于指定变量的反导数（不定积分）。
    结果包含一个任意常数 C。

    参数：
      function_expr : sympy 表达式
          要积分的函数。
      variable : sympy 符号
          积分变量。

    返回：
      表示反导数 + C 的 sympy 表达式。
    """
    constant = sp.symbols('C')
    antideriv = sp.integrate(function_expr, variable)
    return antideriv + constant

# 使用辅助函数测试 f(x) = sin(x)
f_sin = sp.sin(x)
antideriv_sin = compute_antiderivative(f_sin, x)

print("\n使用辅助函数计算 f(x) = sin(x) 的反导数是：")
sp.pprint(antideriv_sin)
print("\n验证（对 sin(x) 的反导数求导）：")
sp.pprint(sp.diff(antideriv_sin, x))
# 反导数的导数应返回 sin(x)

if __name__ == '__main__':
    # 主块，执行示例作为演示。
    print("\n--- 反导数演示代码结束 ---")
```

## 第23章

## 积分技巧：换元法

## 预备知识与理论基础

积分的换元法源于微分学中链式法则的逆应用。考虑一个被积函数，它可以表示为复合形式

$f(g(x))g'(x)$。

在这种情况下，换元法（通常称为 $u$-换元）系统地将原始积分转化为一个通常更易处理的等价形式。其基本原理是，如果一个连续可微函数

$g: I \rightarrow \mathbb{R}$

在区间 $I$ 上被指定，并且如果一个函数

$f: g(I) \rightarrow \mathbb{R}$

在 $g$ 的值域上存在反导数，那么积分

$\int f(g(x))g'(x) dx$

通过代换

$u = g(x)$

得到的简化形式

$du = g'(x) dx$。

因此，积分被转换为

$\int f(u) du$。

这一变换由反函数定理和 $g$ 的连续可微性严格证明。该方法不仅简化了计算任务，还突出了微分与积分之间固有的相互作用。

## 代换过程的正式框架

设 $g : I \to \mathbb{R}$ 是一个连续可微函数，且 $f$ 在区间 $g(I)$ 上定义，使得复合函数 $f(g(x))g'(x)$ 在 $I$ 上可积。在这些条件下，代换

$u = g(x)$

意味着

$du = g'(x) dx$。

相应地，积分

$\int f(g(x))g'(x) dx$

可以重写为

$\int f(u) du$。

此过程要求映射 $x \mapsto g(x)$ 既是单射又是满射到其像，以确保代换可逆且积分变量被正确变换。当被积函数自然分解为一个复合函数及其导数时，该技术特别有效，从而允许将标准积分方法直接应用于变量 $u$。

代换方法的另一个方面出现在定积分的背景下。如果考虑

$$\int_{a}^{b} f(g(x))g'(x)\,dx$$

则积分限必须根据代换更新如下：

$$u(a) = g(a) \quad \text{and} \quad u(b) = g(b).$$

积分变为

$$\int_{g(a)}^{g(b)} f(u)\,du.$$

这种对积分限的精确调整保持了积分在变换下的完整性，并确保在 $u$ 域的正确范围内进行计算。

## 解析结构与方法实现

代换方法建立在识别被积函数中模式的基础上，这些模式表明存在一个内函数，其导数也以乘性常数的形式出现。当检测到这种模式时，实施代换

$$u = g(x)$$

以用 $du$ 表示微分元素 $dx$。这种变化导致被积函数仅以 $u$ 表示，在许多情况下更容易积分。

该过程可以概述为一系列概念步骤。首先，识别一个函数 $g(x)$，使得被积函数包含 $g(x)$（或其函数）和导数 $g'(x)$，可能按常数缩放。一旦声明代换，微分关系

$$du = g'(x)\,dx$$

用于完全用 $u$ 重写积分。该过程利用了链式法则，因为对复合函数

$$F(g(x))$$

求导得到

$F'(g(x))g'(x)$，

展示了微分与积分之间的逆关系。至关重要的是，选择代换时不要省略任何可能损害变换有效性的变量依赖性。

这种系统方法简化了原始积分的结构，从而将可能复杂的表达式转化为易于使用基本积分技术处理的形式。在许多情况下，一旦执行变量替换，新积分

$\int f(u) \, du$

可以直接积分，然后通过反转代换将所得反导数映射回原始变量。

## 严格框架内的示例

代换方法的一个典型例子出现在计算以下形式的积分时

$\int \cos(x^3 + 1) \cdot 3x^2 \, dx$。

通过设置

$u = x^3 + 1$，

微分由下式给出

$du = 3x^2 \, dx$。

因此，原始积分转换为

$\int \cos(u) \, du$，

由于余弦函数的标准反导数，该积分可立即积分。以 $u$ 表示的反导数为

$\sin(u)$，

反转代换后，得到的反导数为

$$\sin(x^3 + 1).$$

此例概括了系统代换方法在将复杂积分简化为具有闭式反导数的形式方面的有效性。

从严格分析的角度来看，代换方法不仅仅是一种程序技巧，而是复合函数与其导数之间深层相互作用的体现。其应用超越了基本积分，在解决高等数学分析和应用数学中出现的积分方面发挥着关键作用。

## Python 代码片段

```python
# Import necessary modules from sympy for symbolic computation
from sympy import symbols, diff, integrate, cos, sin, simplify, pprint

# Define the symbols
x, u = symbols('x u')

# Define the inner function for the substitution: u = g(x) = x^3 + 1
g = x**3 + 1
# Compute the derivative of g(x)
dg = diff(g, x)  # dg/dx = 3*x**2

# Output the inner function and its derivative
print("g(x) =", g)
print("g'(x) =", dg)

# Define the outer function f(u) = cos(u)
f = cos(u)

# Construct the original integrand in terms of x: cos(g(x)) * g'(x)
integrand = cos(g) * dg
print("\nOriginal integrand (in terms of x):")
pprint(integrand)

# --------------------------------------------------
# Substitution Process:
# Step 1: Identify the substitution u = g(x) such that du = g'(x) dx.
#         This transforms the integral cos(g(x)) * g'(x) dx into cos(u) du.
#
# Step 2: Compute the antiderivative in terms of u.
antideriv_u = integrate(f, u)
print("\nAntiderivative in terms of u:")
pprint(antideriv_u)

# Step 3: Substitute back u = g(x) to express the antiderivative in
# terms of x.
antideriv_x = antideriv_u.subs(u, g)
print("\nAntiderivative expressed back in terms of x:")
pprint(antideriv_x)

# Verification: Differentiate the obtained antiderivative with
# respect to x
# to ensure it matches the original integrand.
verified_integrand = simplify(diff(antideriv_x, x))
print("\nVerification: Derivative of the antiderivative (should
# equal the original integrand):")
pprint(verified_integrand)

# ------------------------------------------------------------------
# Example: Evaluate a Definite Integral using Substitution
# Consider the definite integral:
#    from x = a to x = b of cos(x^3 + 1) * 3*x**2 dx

a = 0  # Lower limit of integration
b = 1  # Upper limit of integration

# Adjust the limits for the substitution:
# For u = g(x) = x^3 + 1, the new limits become:
ua = g.subs(x, a)  # u(a) = a^3 + 1
ub = g.subs(x, b)  # u(b) = b^3 + 1

print("\nSubstituted limits for u:")
print("u(a) =", ua)
print("u(b) =", ub)

# Evaluate the definite integral in terms of u
definite_integral_u = integrate(f, (u, ua, ub))
print("\nDefinite integral evaluated using substitution in terms of
# u:")
pprint(definite_integral_u)

# Alternatively, evaluate the definite integral directly in terms of
# x
definite_integral_x = integrate(integrand, (x, a, b))
print("\nDefinite integral evaluated directly in terms of x:")
pprint(definite_integral_x)

# End of Python code snippet demonstrating the substitution method
# in integration.
# ------------------------------------------------------------------
```

## 第 24 章

## 积分技巧：分部积分法

### 理论基础

分部积分法是计算涉及函数乘积的积分的基本技术。其理论基础源于微分的乘积法则。对于两个足够光滑的函数 $u(x)$ 和 $v(x)$，乘积法则表示为

$$\frac{d}{dx}[u(x)v(x)] = u'(x)v(x) + u(x)v'(x).$$

在适当的区间上对两边关于 $x$ 进行积分，得到一个作为该方法基础的关系。该过程依赖于微分与积分之间的逆相互作用，正如微积分基本定理所概括的那样。

### 从乘积法则的正式推导

假设 $u(x)$ 和 $v(x)$ 是在区间 $I$ 上定义的连续可微函数。对乘积的导数进行积分$u(x)v(x)$ 在区间 $I$ 上，
$$\int u'(x)v(x)\,dx + \int u(x)v'(x)\,dx = \int \frac{d}{dx}[u(x)v(x)]\,dx,$$
对右侧应用微积分基本定理可得
$$u(x)v(x) = \int u'(x)v(x)\,dx + \int u(x)v'(x)\,dx.$$
重新整理此方程，即得不定积分的分部积分公式：
$$\int u(x)v'(x)\,dx = u(x)v(x) - \int v(x)u'(x)\,dx.$$
在此背景下，通过引入微分 $du = u'(x)\,dx$ 和 $dv = v'(x)\,dx$，可简化记法，使公式简洁地表示为
$$\int u\,dv = uv - \int v\,du.$$

## 方法论实现

当遇到由函数乘积构成的积分时，分部积分法通过审慎地选择一个因子作为函数 $u$，其余部分（包括其微分）作为 $dv$ 来应用。选择的原则是：对 $u$ 求导应得到更简单的表达式，而 $dv$ 的原函数应能通过初等方法求得。

具体步骤如下。首先，设
$$u = u(x) \quad \text{且} \quad dv = v'(x)\,dx,$$
则求导得
$$du = u'(x)\,dx,$$
积分得
$$v = \int v'(x)\,dx.$$

将这些表达式代入分部积分公式
$$\int u \, dv = uv - \int v \, du,$$
可将原积分转化为通常更简单的积分。这种对积分结构的系统性改变，往往使得那些用更直接方法难以处理的积分变得可解。

## 应用示例

考虑对一个函数乘积进行积分的任务，其中一个因子的导数较简单，另一个因子的原函数易于求得。例如，计算如下形式的积分
$$\int x e^x \, dx,$$
可选择
$$u = x \quad \text{且} \quad dv = e^x \, dx.$$
则求导得
$$du = dx,$$
积分得
$$v = e^x.$$
代入分部积分公式得
$$\int x e^x \, dx = x e^x - \int e^x \, dx.$$
剩余的积分 $\int e^x \, dx$ 是初等积分，其计算结果为
$$\int x e^x \, dx = x e^x - e^x + C,$$
其中 $C$ 表示任意积分常数。

分部积分法在处理涉及对数函数、反三角函数和代数函数与超越函数相乘的积分时应用广泛。当被积函数的结构大致呈现为一个函数与另一个函数的导数的乘积时，该方法尤其有效，能确保变换简化积分过程。每一次应用都强化了其背后理论原理的稳健性和实用性。

## Python 代码片段

```python
import sympy as sp

def integration_by_parts(u, dv, x):
    """
    对被积函数执行分部积分。

    给定函数 u(x) 和微分 dv（即 v'(x) dx），
    此函数根据公式计算积分：

        u dv = u*v - v du

    其中：
        du = d(u)/dx dx  且
        v  = dv

    参数：
        u  : 表示 u(x) 的 sympy 表达式
        dv : 表示 v'(x) dx 的 sympy 表达式
        x  : sympy 符号（积分变量）

    返回：
        result : 简化后的原函数（忽略积分常数）
    """
    du = sp.diff(u, x)
    v = sp.integrate(dv, x)
    result = u * v - sp.integrate(v * du, x)
    return sp.simplify(result)

# 定义变量 x 的符号
x = sp.symbols('x')

# ------------------------------------------------------------------
# 演示 1：使用分部积分法计算 x * exp(x) dx。
#
# 理论推导基于：
#
#  1. 乘积法则（用于求导）：
#         d/dx [u(x)v(x)] = u'(x)v(x) + u(x)v'(x)
#
#  2. 对两边积分得：
#         u(x)v(x) =  u'(x)v(x) dx +  u(x)v'(x) dx
#
# 重新整理，得到分部积分公式：
#         u(x)v'(x) dx = u(x)v(x) -  v(x)u'(x) dx
#
# 在我们的例子中，选择：
#         u = x            => du = 1*dx
# dv = exp(x)dx => v = exp(x)
# --------------------------------------------------

u_expr = x
dv_expr = sp.exp(x)

# 使用 integration_by_parts 函数计算积分。
integral_result = integration_by_parts(u_expr, dv_expr, x)
print("x * exp(x) dx 的分部积分结果：")
sp.pprint(integral_result)

# 通过 sympy 的 integrate 函数直接积分进行验证。
direct_result = sp.integrate(x * sp.exp(x), x)
print("\nx * exp(x) dx 的直接积分结果：")
sp.pprint(sp.simplify(direct_result))

# --------------------------------------------------
# 演示 2：从乘积法则推导分部积分公式。
#
# 设 u(x) 和 v(x) 为任意函数。乘积法则指出：
#
#     d/dx [u(x) * v(x)] = u'(x) * v(x) + u(x) * v'(x)
#
# 对两边积分得：
#
#     u(x) * v(x) =  u'(x) * v(x) dx +  u(x) * v'(x) dx
#
# 重新整理得：
#
#     u(x) * v'(x) dx = u(x) * v(x) -  v(x) * u'(x) dx
#
# 本节使用符号函数来演示这种关系。
# --------------------------------------------------

# 将 u(x) 和 v(x) 定义为任意函数。
u = sp.Function('u')(x)
v = sp.Function('v')(x)

# 计算乘积 u(x)*v(x) 的导数
product_derivative = sp.diff(u * v, x)
print("\n乘积法则：d/dx [u(x) * v(x)] 等于：")
sp.pprint(sp.simplify(product_derivative))

# 上面打印的关系式体现了分部积分公式的理论基础。
# --------------------------------------------------
```

## 第 25 章

## 积分技巧：部分分式

### 基础知识与动机

有理函数的积分在高等微积分和数学分析中占据核心地位。在许多情况下，涉及有理表达式的积分可以通过将给定函数分解为更简单分式之和来变得可解。设 $P(x)$ 和 $Q(x)$ 为具有实系数的多项式，并考虑有理函数
$$\frac{P(x)}{Q(x)}$$
在必要时通过多项式除法确保 $\deg P(x) < \deg Q(x)$ 后，该函数可分解为更简单的组成部分。这种分解利用了代数基本定理，即每个多项式在实数域上都可以分解为线性因子或不可约二次因子的乘积。由此得到的部分分式表示，通过将积分化为初等积分之和，便于计算原函数。

### 代数基础：因式分解与分解结构

假设分母 $Q(x)$ 在实数域上可以完全因式分解。一般地，可以写成
$$Q(x) = \prod_{i=1}^{m} (x - \alpha_i)^{k_i} \prod_{j=1}^{n} (x^2 + \beta_j x + \gamma_j)^{\ell_j},$$
其中因子 $(x - \alpha_i)$ 是互异的线性因子，$(x^2 + \beta_j x + \gamma_j)$ 是在 $\mathbb{R}$ 上不可约的二次因子（即其判别式满足 $\beta_j^2 - 4\gamma_j < 0$）。在 $\deg P(x) < \deg Q(x)$ 的假设下，该有理函数可以唯一地分解为如下形式的部分分式：
$$\frac{P(x)}{Q(x)} = \sum_{i=1}^{m} \sum_{r=1}^{k_i} \frac{A_{i,r}}{(x - \alpha_i)^r} + \sum_{j=1}^{n} \sum_{s=1}^{\ell_j} \frac{B_{j,s}x + C_{j,s}}{(x^2 + \beta_j x + \gamma_j)^s},$$
其中常数 $A_{i,r}$、$B_{j,s}$ 和 $C_{j,s}$ 通过通分后比较系数来确定。这些常数的系统性确定依赖于代数中的既定技术，例如待定系数法。

### 部分分式分解的一般框架

设有理函数
$$R(x) = \frac{P(x)}{Q(x)}$$
满足次数条件 $\deg P(x) < \deg Q(x)$。$R(x)$ 的部分分式分解通过将其表示为分母为不可约因子幂次的更简单有理函数之和来实现。更精确地说，如果
$$Q(x) = \prod_{i=1}^{m} (x - \alpha_i)^{k_i} \prod_{j=1}^{n} (x^2 + \beta_j x + \gamma_j)^{\ell_j},$$
则考虑如下形式的表示：
$$\frac{P(x)}{Q(x)} = \sum_{i=1}^{m} \sum_{r=1}^{k_i} \frac{A_{i,r}}{(x - \alpha_i)^r} + \sum_{j=1}^{n} \sum_{s=1}^{\ell_j} \frac{B_{j,s}x + C_{j,s}}{(x^2 + \beta_j x + \gamma_j)^s}.$$

## 分解组件的积分

分解之后，每一项的求值都简化为标准的积分技术。对应于线性因子的项产生如下形式的积分

$$\int \frac{dx}{x - \alpha},$$

积分后得到对数表达式，

$$\int \frac{dx}{x - \alpha} = \ln |x - \alpha|.$$

对于重复的线性因子，诸如

$$\int \frac{dx}{(x - \alpha)^r}, \quad r > 1,$$

的积分，通过应用积分的幂法则获得，结果涉及 $(x - \alpha)$ 的负幂次。

对应于不可约二次因子的分解引入如下形式的积分

$$\int \frac{Bx + C}{x^2 + \beta x + \gamma} dx \quad \text{或} \quad \int \frac{Bx + C}{(x^2 + \beta x + \gamma)^s} dx.$$

对于这些积分，在二次分母中配平方是有利的。如果写成

$$x^2 + \beta x + \gamma = \left(x + \frac{\beta}{2}\right)^2 + \left(\gamma - \frac{\beta^2}{4}\right),$$

那么标准的代换以及使用已知的原函数（例如涉及反正切或对数函数的）可以得到所需的表达式。因此，积分过程将原始积分转化为更简单积分的和，这些积分的原函数以封闭形式给出。

## 部分分式积分的示例

考虑如下形式的有理函数

$$\frac{2x+3}{(x-1)(x^2+x+1)}.$$

假设分解形式为

$$\frac{2x+3}{(x-1)(x^2+x+1)} = \frac{A}{x-1} + \frac{Bx+C}{x^2+x+1}.$$

乘以公分母 $(x-1)(x^2+x+1)$ 得到一个多项式恒等式，

$$2x+3 = A(x^2+x+1) + (Bx+C)(x-1).$$

展开并随后合并 $x$ 的同次幂，得到一个线性方程组：

$$\begin{cases} A+B=0, \\ A-C=2, \\ A-C=3. \end{cases}$$

求解此方程组以确定常数 $A$、$B$ 和 $C$，从而唯一地确定系数。一旦这些常数被确定，原始积分就分裂为两部分，

$$\int \frac{A}{x-1} \, dx \quad \text{和} \quad \int \frac{Bx+C}{x^2+x+1} \, dx,$$

每一部分都适用于初等积分。第一个积分解析为对数函数，

$$\int \frac{A}{x-1} \, dx = A \ln|x-1|,$$

而第二个积分，在分母中配平方后，通过代换进行积分，得到对数函数和反三角函数的组合。

在另一个例子中，该技术适用于分母包含重复不可约二次因子的有理函数。在这种情况下，分解引入一系列如下形式的项

$$\frac{B_s x + C_s}{(x^2 + \beta x + \gamma)^s},$$

其中 $s \geq 1$，积分通过迭代应用代换方法和标准积分公式来求值。通过这些方法，将复杂有理函数分解为部分分式被证明是计算原函数不可或缺的工具，使积分过程更加系统化和易于处理。

## Python 代码片段

```python
# Import necessary functions from sympy for symbolic computation
from sympy import symbols, apart, integrate, factor, simplify, div, pprint

# Define the symbolic variable
x = symbols('x')

# Define the example rational function:
# f(x) = (2x + 3) / [(x - 1)(x^2 + x + 1)]
f = (2*x + 3) / ((x - 1) * (x**2 + x + 1))

# Perform partial fraction decomposition using sympy.apart
decomp = apart(f, x)
print("Partial Fraction Decomposition of f(x):")
pprint(decomp)
print("\n")

# Compute the indefinite integral of f(x)
integral_f = integrate(f, x)
print("Indefinite Integral of f(x):")
pprint(integral_f)
print("\n")

# Demonstrate the integration of each decomposed term individually.
print("Integration of Decomposed Terms:")
# decomp.as_ordered_terms() yields the separate terms in the decomposition.
terms = decomp.as_ordered_terms()
for term in terms:
    int_term = integrate(term, x)
    print("Integral of:")
    pprint(term)
    print("is:")
    pprint(int_term)
    print("-" * 40)

# Factorization example: Consider the quadratic denominator.
# The quadratic expression x^2 + x + 1 is irreducible over the reals.
quadratic_expr = x**2 + x + 1

print("\nFactorization of the Quadratic Expression x^2 + x + 1:")
factored_quadratic = factor(quadratic_expr)
pprint(factored_quadratic)
print("\n")

# Define a function that handles the entire process of integration
# for a rational function
# using partial fraction decomposition with polynomial division if
# necessary.
def partial_fraction_integration(numerator, denominator, var):
    """
    Given a numerator and denominator representing a rational
    function,
    this function performs polynomial division if the degree of the
    numerator
    is not less than the degree of the denominator. Then, it
    computes the partial
    fraction decomposition of the proper fraction part and returns
    the integrated result.
    """
    # Perform polynomial division to express the function as:
    # quotient + remainder/denominator, ensuring deg(remainder) <
    # deg(denominator)
    quotient, remainder = div(numerator, denominator, domain='QQ')
    integrated_result = 0

    # Integrate the polynomial part if quotient is non-zero
    if quotient != 0:
        integrated_result += integrate(quotient, var)

    # For the proper fraction, perform partial fraction
    # decomposition and integrate
    proper_fraction = remainder / denominator
    integrated_result += integrate(apart(proper_fraction, var), var)
    return simplify(integrated_result)

# Use the custom integration function on f(x), defined by its
# numerator and denominator
numerator = 2*x + 3
denominator = (x - 1) * (x**2 + x + 1)
custom_integral = partial_fraction_integration(numerator,
    denominator, x)
print("Integrated Result using custom partial_fraction_integration
    function:")
pprint(custom_integral)
```

## 第26章

## 积分技巧：三角函数积分

本章致力于系统地处理涉及三角函数幂次和混合三角表达式的函数的积分方法。此处描述的技术依赖于经典的三角恒等式、代换策略以及约化公式的推导，以将复杂的积分转化为初等形式的和。

## 三角恒等式与代换的预备知识

三角函数具有丰富的代数恒等式结构，有助于积分过程。勾股恒等式

$$\sin^2 x + \cos^2 x = 1,$$

是一个基本工具，而二倍角公式

$$\sin 2x = 2 \sin x \cos x, \quad \cos 2x = 2 \cos^2 x - 1,$$

以及半角公式提供了正弦和余弦高次幂的替代表示。适当的代换，例如设 $u = \cos x$ 或 $u = \sin x$，结合微分关系

$$du = -\sin x \, dx \quad \text{或} \quad du = \cos x \, dx,$$

分别使得三角函数积分能够转化为代数函数的积分。这些预备恒等式和代换为后续更专门的技术奠定了基础。

## 正弦和余弦幂次的积分

实践中遇到的一类广泛积分是如下形式

$$\int \sin^m x \cos^n x \, dx,$$

其中 $m$ 和 $n$ 是正整数。求值此类积分的策略在很大程度上取决于指数是奇数还是偶数。

### 1 奇数次幂与代换方法

当其中一个指数，例如 $m$，是奇数时，将

$$\sin^m x = \sin^{m-1} x \cdot \sin x,$$

表示出来，并使用恒等式

$$\sin^2 x = 1 - \cos^2 x,$$

重写偶数次幂 $\sin^{m-1} x$ 是有利的。这种表示允许被积函数被改写为 $\cos x$ 的多项式乘以单个 $\sin x$ 因子的形式。通过代换 $u = \cos x$，使得 $du = -\sin x \, dx$，原始积分被转化为 $u$ 的代数积分，这更容易求值。

### 2 偶数次幂与通过二倍角公式的变换

当 $m$ 和 $n$ 都是偶数时，直接代换不能立即简化。相反，需要应用降幂恒等式。例如，恒等式

$$\sin^2 x = \frac{1 - \cos 2x}{2}, \quad \cos^2 x = \frac{1 + \cos 2x}{2},$$

允许将正弦和余弦的幂次表示为 $2x$ 的函数。这种变换将原积分转化为涉及 $\cos 2x$ 和常数倍数的积分的线性组合，其中每一项都适用于标准的积分程序。

## 三角函数积分的降幂公式

降幂公式在处理高次幂积分时起着核心作用，它通过提供递归关系，以系统的方式降低指数。

### 1 正弦和余弦幂次降幂公式的推导

一个典型的例子是积分

$$I_n = \int \sin^n x \, dx.$$

应用分部积分法，选择

$$u = \sin^{n-1} x \quad \text{and} \quad dv = \sin x \, dx,$$

得到降幂关系

$$I_n = -\frac{\sin^{n-1} x \cos x}{n} + \frac{n-1}{n} \int \sin^{n-2} x \, dx.$$

对于

$$J_n = \int \cos^n x \, dx,$$

可以推导出类似的降幂公式。

这些递归关系将原始问题简化为计算指数更低的积分。通过迭代应用，最终可以用初等函数表示该积分。

### 2 推广到更高次三角函数幂次

降幂公式的范围自然地扩展到如下形式的积分

$$\int \sin^m x \cos^n x \, dx,$$

其中，通过勾股恒等式进行代数运算可以降低组合指数的总和。当 $m$ 和 $n$ 均为偶数时，将降幂过程与二倍角替换相结合，可以将积分简化为基本三角函数积分的和。这些方法在涉及傅里叶级数和振荡积分的问题中特别有效。

## 混合三角函数表达式的积分

涉及混合三角函数的积分需要仔细考察不同函数形式之间的相互作用，特别是当积分包含正切和正割等函数时。

### 1 涉及正弦和余弦的乘积

对于包含如下乘积的积分

$$\int \sin^m x \cos^n x \, dx,$$

当其中一个指数为奇数时，提取一个因子（$\sin x$ 或 $\cos x$）可以使用前面描述的适当替换。或者，在两个指数均为偶数的情况下，应用降幂公式将积分转化为涉及多倍角的项的和。然后，对得到的初等积分逐项积分。

### 2 涉及正切、正割和辅助函数的积分

一个相关的类别涉及如下形式的积分

$$\int \tan^m x \sec^n x \, dx.$$

恒等式

$$\tan^2 x = \sec^2 x - 1 \quad \text{and} \quad \frac{d}{dx} \tan x = \sec^2 x,$$

为这些积分提供了基本框架。通常，分离出一个 $\sec^2 x$ 因子允许进行替换 $u = \tan x$，这将原积分转化为关于 $u$ 的多项式积分。在更复杂的情况下，需要巧妙地结合替换和分部积分来处理所得表达式。这些场景中采用的方法揭示了用于三角函数积分的各种技术之间潜在的统一性。

## Python 代码片段

```python
import sympy as sp

# Initialize pretty printing for better display of expressions
sp.init_printing()

# Define the symbol for the variable x
x = sp.symbols('x', real=True)

# ---------------------------------------------------------
# 1. Preliminaries on Trigonometric Identities
# ---------------------------------------------------------

# Pythagorean Identity: sin^2(x) + cos^2(x) = 1
pythagorean = sp.sin(x)**2 + sp.cos(x)**2
print("Pythagorean Identity: sin^2(x) + cos^2(x) =", sp.simplify(pythagorean))

# Double-Angle Formulas:
# sin(2x) = 2*sin(x)*cos(x)
double_angle_sin = sp.sin(2*x)
print("Double-Angle Formula for sine: sin(2x) =", sp.simplify(double_angle_sin))
print("Verification: 2*sin(x)*cos(x) =", sp.simplify(2*sp.sin(x)*sp.cos(x)))

# cos(2x) can be written as 2*cos^2(x) - 1 and also as 1 - 2*sin^2(x)
double_angle_cos = sp.cos(2*x)
expr1 = 2*sp.cos(x)**2 - 1
expr2 = 1 - 2*sp.sin(x)**2
print("Double-Angle Formula for cosine: cos(2x) =", sp.simplify(double_angle_cos))
print("Verification: 2*cos^2(x)-1 =", sp.simplify(expr1))
print("Verification: 1-2*sin^2(x) =", sp.simplify(expr2))

# ---------------------------------------------------------
# 2. Integrals of Powers of Sine and Cosine
# ---------------------------------------------------------

# Consider the general integral:  sin^m(x)*cos^n(x) dx

# Example (a): m = 3 (odd), n = 2 using substitution.
integral_odd = sp.integrate(sp.sin(x)**3 * sp.cos(x)**2, x)
print("Integral of sin^3(x)*cos^2(x) dx =", sp.simplify(integral_odd))

# Example (b): Both m and n even, e.g., sin^2(x)*cos^2(x) dx using
# power-reducing formulas.
integral_even = sp.integrate(sp.sin(x)**2 * sp.cos(x)**2, x)
print("Integral of sin^2(x)*cos^2(x) dx =", sp.simplify(integral_even))
```

### 3. 三角函数积分的降幂公式

```python
# Reduction formula for I_n = sin^n(x) dx:
# I_n = -[sin^(n-1)(x)*cos(x)]/n + [(n-1)/n]*I_(n-2)
# Here we demonstrate the integration for specific values of n.

# For n = 3:
n = 3
I_n3 = sp.integrate(sp.sin(x)**n, x)
print("Integral of sin^3(x) dx =", sp.simplify(I_n3))

# For n = 4:
n = 4
I_n4 = sp.integrate(sp.sin(x)**n, x)
print("Integral of sin^4(x) dx =", sp.simplify(I_n4))
```

### 4. 混合三角函数表达式的积分

```python
# Example: Integral involving tangent and secant:
# tan^3(x)*sec^4(x) dx
integral_tan_sec = sp.integrate(sp.tan(x)**3 * sp.sec(x)**4, x)
print("Integral of tan^3(x)*sec^4(x) dx =", sp.simplify(integral_tan_sec))
```

### 5. 替换法演示

```python
# Manual substitution example for sin^3(x) dx when m is odd.
# Write sin^3(x) dx = sin^2(x)*sin(x) dx and use the identity
# sin^2(x) = 1 - cos^2(x).
# Substitute u = cos(x), then du = -sin(x) dx => sin(x) dx = -du.

# Define symbol u for substitution
u = sp.symbols('u', real=True)

# Expressing the integral with the substitution:
# sin^3(x) dx becomes - (1 - u**2) du
integral_sub = -sp.integrate(1 - u**2, u)
# Replace u with cos(x) to obtain the answer in terms of x
integral_substituted = sp.simplify(integral_sub.subs(u, sp.cos(x)))
print("Manual substitution: Integral of sin^3(x) dx =",
      integral_substituted)
```

## 第27章

## 积分技巧：三角函数替换

### 基本原理

三角函数替换是一种分析技术，它将包含根式表达式或二次形式的积分转化为仅用三角函数表示的积分。该方法利用经典恒等式

$\sin^2 \theta + \cos^2 \theta = 1, \quad 1 + \tan^2 \theta = \sec^2 \theta, \quad \sec^2 \theta - 1 = \tan^2 \theta,$

这些恒等式允许消除平方根，并将二次表达式重新表示为更易处理的形式。适当选择替换可以使被积函数的结构与这些恒等式对齐，从而将积分简化为涉及标准三角函数的积分。

### 涉及 $\sqrt{a^2 - x^2}$ 的积分替换

当积分包含如下形式的根式

$\sqrt{a^2 - x^2},$

替换

$$x = a \sin \theta$$

是有效的。在此替换下，微分变换为

$$dx = a \cos \theta \, d\theta,$$

根式根据以下方式简化

$$\sqrt{a^2 - x^2} = \sqrt{a^2 - a^2 \sin^2 \theta} = a \cos \theta.$$

这种替换不仅消除了根式，还将被积函数转化为关于 $\theta$ 的表达式，该表达式通常涉及正弦和余弦的幂次。由此产生的积分可以通过标准的三角函数积分技术求解。

### 涉及 $\sqrt{a^2 + x^2}$ 的积分替换

当存在如下形式的根式

$$\sqrt{a^2 + x^2},$$

使用替换

$$x = a \tan \theta.$$

微分计算为

$$dx = a \sec^2 \theta \, d\theta,$$

而根式按以下方式变换：

$$\sqrt{a^2 + x^2} = \sqrt{a^2 + a^2 \tan^2 \theta} = a \sec \theta.$$

这种替换将原始代数表达式转化为涉及正割函数的表达式，从而便于应用文献中标准的三角函数积分。

### 涉及 $\sqrt{x^2 - a^2}$ 的积分替换

对于包含如下形式根式的积分

$$\sqrt{x^2 - a^2},$$

使用替换

$$x = a \sec \theta$$

尤其具有优势。此时，微分变为

$$dx = a \sec \theta \tan \theta \, d\theta,$$

而根式简化为

$$\sqrt{x^2 - a^2} = \sqrt{a^2 \sec^2 \theta - a^2} = a \sqrt{\sec^2 \theta - 1} = a \tan \theta.$$

这种代换有效地将平方根替换为线性的三角函数，从而降低了被积函数的复杂性。这种变换使积分与高等微积分中已建立原函数的熟悉形式相一致。

每一种代换都源于二次表达式及其对应根式的内在几何解释。所应用的变换不仅使积分更易处理，还揭示了原始表达式的内在结构。

## Python 代码片段

```python
# This Python code demonstrates the key equations, formulas, and algorithms
# for trigonometric substitutions in the evaluation of integrals.
# It uses sympy for symbolic computation and verification of the substitutions.

from sympy import symbols, sin, cos, tan, sec, sqrt, diff, simplify, integrate, pprint

# Define the symbols used in the substitutions.
theta, a, x = symbols('theta a x', positive=True, real=True)

# Print Fundamental Trigonometric Identities:
print("Fundamental Trigonometric Identities:")
# Identity: sin^2(theta) + cos^2(theta) = 1
print("sin^2(theta) + cos^2(theta) =", simplify(sin(theta)**2 + cos(theta)**2))
# Identity: 1 + tan^2(theta) = sec^2(theta)
print("1 + tan^2(theta) =", simplify(1 + tan(theta)**2))
# Identity: sec^2(theta) - 1 = tan^2(theta)
print("sec^2(theta) - 1 =", simplify(sec(theta)**2 - 1))
print("\n")

# ------------------------------------------------------------------
# Case 1: Substitution for Integrals Involving (a^2 - x^2)
# Using the substitution: x = a*sin(theta)
# Therefore, dx = a*cos(theta)dtheta, and the radical becomes:
# (a² - x²) = (a² - a²*sin²(theta)) = a*cos(theta)
print("Substitution for (a² - x²):")
x_sub = a * sin(theta)
dx_sub = diff(x_sub, theta)  # Derivative of a*sin(theta) ==> a*cos(theta)
radical1 = sqrt(a**2 - x_sub**2)
radical1_simpl = simplify(radical1)
print("x substitution: x =", x_sub)
print("Differential dx/dtheta =", dx_sub)
print("Simplified radical (a² - x²) =", radical1_simpl)

# Example: Transform the integral (a² - x²) dx into the theta domain.
integral_expr1 = sqrt(a**2 - x**2)
transformed_expr1 = integral_expr1.subs(x, x_sub) * dx_sub  # Replace x and multiply by dx
transformed_expr1_simpl = simplify(transformed_expr1)
print("\nTransformed integral for (a² - x²) dx =")
print(transformed_expr1_simpl)
print("\n")

# ----------------------------------------------------------------------
# Case 2: Substitution for Integrals Involving (a² + x²)
# Using the substitution: x = a*tan(theta)
# Therefore, dx = a*sec²(theta)dtheta, and the radical becomes:
# (a² + x²) = (a² + a²*tan²(theta)) = a*sec(theta)
print("Substitution for (a² + x²):")
x_sub2 = a * tan(theta)
dx_sub2 = diff(x_sub2, theta)  # Derivative of a*tan(theta) ==> a*sec²(theta)
radical2 = sqrt(a**2 + x_sub2**2)
radical2_simpl = simplify(radical2)
print("x substitution: x =", x_sub2)
print("Differential dx/dtheta =", dx_sub2)
print("Simplified radical (a² + x²) =", radical2_simpl)

# Example: Transform the integral (a² + x²) dx into the theta domain.
integral_expr2 = sqrt(a**2 + x**2)
transformed_expr2 = integral_expr2.subs(x, x_sub2) * dx_sub2  # Replace x and multiply by dx
transformed_expr2_simpl = simplify(transformed_expr2)
print("\nTransformed integral for (a² + x²) dx =")
print(transformed_expr2_simpl)
print("\n")

# ----------------------------------------------------------------------
# Case 3: Substitution for Integrals Involving (x² - a²)
# Using the substitution: x = a*sec(theta)
# Therefore, dx = a*sec(theta)*tan(theta)dtheta, and the radical becomes:
# (x² - a²) = (a²*sec²(theta) - a²) = a*tan(theta)
print("Substitution for (x² - a²):")
x_sub3 = a * sec(theta)
dx_sub3 = diff(x_sub3, theta)  # Derivative of a*sec(theta) ==> a*sec(theta)*tan(theta)
radical3 = sqrt(x_sub3**2 - a**2)
radical3_simpl = simplify(radical3)
print("x substitution: x =", x_sub3)
print("Differential dx/dtheta =", dx_sub3)
print("Simplified radical (x² - a²) =", radical3_simpl)

# Example: Transform the integral (x² - a²) dx into the theta domain.
integral_expr3 = sqrt(x**2 - a**2)
transformed_expr3 = integral_expr3.subs(x, x_sub3) * dx_sub3  # Replace x and multiply by dx
transformed_expr3_simpl = simplify(transformed_expr3)
print("\nTransformed integral for (x² - a²) dx =")
print(transformed_expr3_simpl)
```

## 第28章

## 积分技巧：反常积分

### 反常积分的定义与分类

当积分区间的端点之一或两者均为无穷大，或者被积函数表现出奇异性（即在区间内一个或多个点处无界）时，该积分被称为*反常*积分。精确地说，形如

$$\int_{a}^{\infty} f(x) \, dx$$

或

$$\int_{-\infty}^{b} f(x) \, dx,$$

的积分，因其无界区间而被归类为反常积分。类似地，如果函数 $f$ 定义在闭区间 $[a, b]$ 上，但在点 $c$（其中 $a < c < b$）处有一条垂直渐近线，则积分

$$\int_{a}^{b} f(x) \, dx,$$

被视为两个独立积分的极限，

$$\int_a^b f(x) \, dx = \lim_{\epsilon \to 0^+} \left[ \int_a^{c-\epsilon} f(x) \, dx + \int_{c+\epsilon}^b f(x) \, dx \right],$$

前提是这些极限存在。本章将严格审视那些将这些定义转化为确定收敛性和显式计算积分的实用方法的技巧。

### 无穷限积分的计算

在处理无界区域上的积分时，基本策略是将反常积分重新表述为有限区间上定积分的极限。为此，考虑一个具有无穷上限的积分，

$$\int_a^\infty f(x) \, dx.$$

该表达式通过引入一个可变上限 $b$，然后取 $b \to \infty$ 时的极限来重新定义，

$$\int_a^\infty f(x) \, dx = \lim_{b \to \infty} \int_a^b f(x) \, dx.$$

这种方法的一个关键方面是建立极限存在且有限的条件。对于具有无穷下限的积分，存在类似的重新定义。这些积分的收敛性取决于函数 $f(x)$ 在 $x$ 趋近于无穷大时的行为，并且可以应用多种测试方法——包括启发式和严格的方法——来评估这种行为。

### 无界被积函数的积分计算

当被积函数 $f(x)$ 在积分限内变得无界时，可以通过在奇点附近进行极限过程来处理该积分。假设 $f(x)$ 在端点 $a$ 处无界。积分

$$\int_a^b f(x)\,dx,$$

被解释为

$$\lim_{\epsilon \to a^+} \int_\epsilon^b f(x)\,dx.$$

或者，如果奇点出现在 $[a, b]$ 的内部点 $c$ 处，则积分在不连续点处分割：

$$\int_a^b f(x)\,dx = \lim_{\epsilon \to 0^+} \left( \int_a^{c-\epsilon} f(x)\,dx + \int_{c+\epsilon}^b f(x)\,dx \right).$$

这些极限的存在为反常积分的收敛性提供了严格的定义。此分析的核心是精确考察 $f(x)$ 在奇点附近的渐近行为，而技巧通常涉及与已知收敛或发散的积分进行比较。

### 解析技巧与收敛判据

反常积分的计算基于几种关键技术，这些技术有助于确定收敛性以及积分的显式计算。一种常见的方法是使用代换法将积分重新表述为具有标准原函数的形式。在许多情况下，如果被积函数可以表示为两个函数的乘积，且其中一个函数的导数易于积分，则也可以实施分部积分法。

收敛性分析通常通过比较判别法来完成。如果一个非负函数 $f(x)$ 对于所有足够大的 $x$ 都被另一个函数 $g(x)$ 所界定，并且积分

$$\int_a^\infty g(x)\,dx$$

已知收敛，那么涉及 $f(x)$ 的积分也将收敛。此类技术依赖于仔细估计被积函数在 $x \to \infty$ 或 $x$ 趋近于 $f(x)$ 无界的点时的主导行为。

此外，极限比较判别法提供了一个更精细的工具。对于在相关定义域上非负的函数 $f(x)$ 和 $g(x)$，如果

$$\lim_{x \to \infty} \frac{f(x)}{g(x)} = L,$$

其中 $0 < L < \infty$，那么两个积分

$$\int_a^\infty f(x) \, dx \quad \text{和} \quad \int_a^\infty g(x) \, dx,$$

要么同时收敛，要么同时发散。此外，狄利克雷判别法和阿贝尔判别法等替代技术为处理振荡被积函数或具有更复杂渐近结构的函数提供了进一步的分析工具。

广义积分的理论基础，包括通过极限的定义以及比较、换元和分部积分等技巧，构成了该领域中遇到的大部分高级分析的基础。每种方法都解决了用有限项评估无限过程的内在挑战，从而将“无限范围”的概念转化为一个实用的计算框架。

## 处理无界行为的详细方法

对广义积分的严格考察通常需要将底层函数分解为其主要分量。例如，考虑一个被积函数 $f(x)$，其渐近行为类似于大 $x$ 时的 $x^{-p}$。那么积分

$$\int_a^\infty x^{-p} \, dx$$

的收敛性完全由 $p$ 的值决定；当且仅当 $p > 1$ 时收敛。这个典型例子强调了隔离被积函数衰减（或增长）速率以得出收敛性结论的重要性。

当奇点出现在有限区间内时，分析重点集中在无界点附近的局部行为。在这种情况下，将被积函数展开为级数表示，或调用主导平衡技术，可能得到一个与已知其广义积分的函数的比较。

然后需要仔细处理极限；积分通常在排除奇点周围任意小邻域的区间上进行，并在该邻域的大小趋近于零时取极限。

本文讨论的方法反映了经典分析与现代严谨性的综合。它们不仅便于计算收敛广义积分的定值，还为在极限过程未能产生有限结果的情况下建立发散性提供了一个框架。分析技巧与收敛准则之间的相互作用构成了广义积分研究的核心主题，并体现了在处理具有内在无限或无界特性的函数积分时遇到的更广泛挑战。

## Python 代码片段

```python
import numpy as np
from scipy.integrate import quad
import math

def improper_integral_infinite_upper(f, a):
    """
    评估具有无限上限的广义积分。
    该积分定义为：
        [a, ∞) f(x) dx = lim (b→∞) [a, b] f(x) dx

    参数：
        f : 函数
            被积函数。
        a : 浮点数
            积分的下限。

    返回：
        result : 浮点数
            计算得到的积分值。
        error : 浮点数
            估计的绝对误差。
    """
    result, error = quad(f, a, np.inf)
    return result, error

def improper_integral_infinite_lower(f, b):
    """
    评估具有无限下限的广义积分。
    该积分定义为：
        (-∞, b] f(x) dx = lim (a→-∞) [a, b] f(x) dx

    参数：
        f : 函数
            被积函数。
        b : 浮点数
            积分的上限。

    返回：
        result : 浮点数
            计算得到的积分值。
        error : 浮点数
            估计的绝对误差。
    """
    result, error = quad(f, -np.inf, b)
    return result, error

def improper_integral_singularity(f, a, c, b):
    """
    评估在内部点 c 处有奇点的广义积分。
    对于在 c 处无界的函数 f(x)（其中 a < c < b），该积分定义为：
        [a, b] f(x) dx = lim(+0){ [a, c-] f(x) dx + [c+, b] f(x) dx
        }

    参数：
        f : 函数
            在 x = c 处有奇点的被积函数。
        a : 浮点数
            积分的下限。
        c : 浮点数
            奇点位置。
        b : 浮点数
            积分的上限。

    返回：
        approx_value : 浮点数
            广义积分的近似值。
        epsilon_results : 浮点数列表
            对一系列递减的 epsilon 值获得的近似值。
    """
    # 定义一组趋近于 0 的 epsilon 值
    epsilons = [1e-1, 1e-2, 1e-3, 1e-4, 1e-5]
    epsilon_results = []

    for eps in epsilons:
        left, error_left = quad(f, a, c - eps)
        right, error_right = quad(f, c + eps, b)
        epsilon_results.append(left + right)

    # 使用对应于最小 epsilon 的最精细近似
    approx_value = epsilon_results[-1]
    return approx_value, epsilon_results

# 上述算法的演示
if __name__ == "__main__":
    # 示例 1: [1,∞) 1/x^2 dx
    # 对于 p-积分 [a,∞) 1/x^p dx，当 p > 1 时收敛。
    f1 = lambda x: 1.0 / (x**2)
    result, error = improper_integral_infinite_upper(f1, 1)
    print("[1,∞) 1/x^2 dx =", result, "误差估计为", error)

    # 示例 2: [-∞,0] exp(x) dx
    # 指数函数在负侧衰减到 0。
    f2 = lambda x: np.exp(x)
    result, error = improper_integral_infinite_lower(f2, 0)
    print("[-∞,0] exp(x) dx =", result, "误差估计为", error)

    # 示例 3: [0,1] 1/sqrt(x) dx
    # 被积函数在 x = 0 处有奇点；如果指定了奇点，quad 可以处理。
    f3 = lambda x: 1 / np.sqrt(x)
    result, error = quad(f3, 0, 1, points=[0])
    print("[0,1] 1/sqrt(x) dx =", result, "误差估计为",
          error)

    # 示例 4: [0,2] 1/(x-1) dx
    # 在 x = 1 处有一个奇点，所以我们分割积分。
    f4 = lambda x: 1 / (x - 1)
    result, eps_details = improper_integral_singularity(f4, 0, 1, 2)
    print("[0,2] 1/(x-1) dx 近似值 =", result)
    print("不同 epsilon 的中间近似值:", eps_details)
```

## 第 29 章

## 微积分基本定理，第一部分

### 预备知识与正式陈述

设 $f: [a, b] \to \mathbb{R}$ 是一个在闭区间 $[a, b]$ 上连续的函数。定义函数 $F: [a, b] \to \mathbb{R}$ 为

$$F(x) = \int_{a}^{x} f(t) \, dt.$$

该定理断言函数 $F$ 在开区间 $(a, b)$ 上可微，且其导数为

$$F'(x) = f(x) \quad \text{对所有 } x \in (a, b).$$

这一陈述建立了微分与积分之间的精确联系，从而证明了积分运算——当被视为连续函数曲线下面积的累积时——逆转了微分过程。

## 微积分基本定理第一部分的证明

对于开区间 $(a, b)$ 中的任意点 $x$，考虑由下式定义的差商

$$\frac{F(x+h) - F(x)}{h} = \frac{1}{h} \left( \int_a^{x+h} f(t) \, dt - \int_a^x f(t) \, dt \right) = \frac{1}{h} \int_x^{x+h} f(t) \, dt.$$

$f$ 在紧区间 $[x, x+h]$ 上的连续性确保了积分中值定理的适用性。因此，存在一个点 $c$ 在 $[x, x+h]$ 中（如果 $h$ 为负，则在 $[x+h, x]$ 中），使得

$$\int_x^{x+h} f(t) \, dt = f(c) \cdot h.$$

代回差商得到

$$\frac{F(x+h) - F(x)}{h} = f(c).$$

取 $h$ 趋近于 0 的极限，并利用 $f$ 的连续性，可以推导出

$$F'(x) = \lim_{h \to 0} f(c) = f(x).$$

因此，累积函数 $F$ 的导数与原始连续函数 $f$ 一致，从而严格地建立了该定理。

## 可微性分析及其推论

上述证明阐明了一个基本原理：对连续函数进行积分运算，会产生一个原函数，其局部变化率重新捕获了原始函数。推导的关键在于 $f$ 的连续性，它保证了 $f$ 在一个缩小区间上的平均值趋近于所关注点的函数值。这种内在联系不仅证明了将积分计算为原函数的过程是合理的，而且为许多进一步的分析方法奠定了基础。

## 第30章

## 微积分基本定理，第二部分

### 正式陈述与解释

设 $f: [a, b] \to \mathbb{R}$ 为连续函数，并令 $F: [a, b] \to \mathbb{R}$ 表示 $f$ 的任意一个原函数，使得对于区间 $[a, b]$ 中的所有 $x$，都有 $F'(x) = f(x)$。该定理断言

$$\int_a^b f(x) \, dx = F(b) - F(a).$$

这个等式体现了微积分两个核心运算的精妙综合。在此框架下，积分过程通过确定一个原函数来重新诠释。定积分的计算通过简单的差值 $F(b) - F(a)$ 来实现，这反映了连续函数 $f$ 在区间 $[a, b]$ 上的净累积量。这种表述不仅提供了计算效率，还揭示了微分与积分之间结构关系的深刻见解。

### 证明与论证

考虑函数 $f$ 的原函数 $F$，满足对每个 $x \in [a, b]$，$F'(x) = f(x)$。定义一个辅助函数 $G: [a, b] \to \mathbb{R}$ 如下：

$$G(x) = \int_{a}^{x} f(t) \, dt - F(x).$$

由于 $f$ 在 $[a, b]$ 上连续，函数 $G$ 在 $(a, b)$ 上可微，且求导可得

$$G'(x) = \frac{d}{dx} \int_{a}^{x} f(t) \, dt - F'(x) = f(x) - f(x) = 0.$$

导数 $G'(x)$ 在 $(a, b)$ 上恒为零，表明 $G$ 是一个常数函数。在点 $x = a$ 处计算 $G$，得到

$$G(a) = \int_{a}^{a} f(t) \, dt - F(a) = 0 - F(a) = -F(a).$$

因此，对于每个 $x \in [a, b]$，$G(x) = -F(a)$，这意味着

$$\int_{a}^{x} f(t) \, dt = F(x) - F(a).$$

特别地，在上述关系中令 $x = b$，直接得到

$$\int_{a}^{b} f(t) \, dt = F(b) - F(a).$$

这一严谨的论证证实了该定理，并强调了通过原函数计算定积分的有效性。

### 关于原函数的唯一性与定积分的计算

前面的讨论隐含地依赖于原函数的一个著名性质：同一连续函数的任意两个原函数仅相差一个常数。假设 $F$ 和 $H$ 都是函数 $f$ 在 $[a, b]$ 上的原函数，使得对于区间中的每个 $x$，$F'(x) = H'(x) = f(x)$。由此可知，函数 $K(x) = F(x) - H(x)$ 满足

$$K'(x) = F'(x) - H'(x) = 0.$$

因此，$K(x)$ 在 $[a, b]$ 上是常数，存在一个常数 $C$，使得对于每个 $x \in [a, b]$，$F(x) = H(x) + C$。在计算差值 $F(b) - F(a)$ 时，这个常数差没有影响，因为

$$F(b) - F(a) = [H(b) + C] - [H(a) + C] = H(b) - H(a).$$

因此，定积分的计算

$$\int_a^b f(x) \, dx = F(b) - F(a)$$

与所选的特定原函数无关。这种内在的唯一性确保了原函数方法在定积分的分析和计算中是一个稳健且明确的工具。

## Python 代码片段

```python
# Import necessary libraries for symbolic and numerical computations
import sympy as sp
import numpy as np
from scipy.integrate import quad
import matplotlib.pyplot as plt

# --------------------------------------------------
# Define the symbolic variable and function
# Let $f(x)$ be a continuous function; we choose $f(x) = \sin(x)$ for demonstration.
x, t = sp.symbols('x t')
f_expr = sp.sin(x)

# Compute the antiderivative $F(x)$ of $f(x)$ symbolically.
# For $f(x) = \sin(x)$, an antiderivative is $F(x) = -\cos(x)$ (up to an arbitrary constant).
F_expr = sp.integrate(f_expr, x)  # F_expr = -cos(x)

# Set up the integration limits, $a$ and $b$.
a_val = 0
b_val = sp.pi  # Using symbolic pi

# --------------------------------------------------
# Fundamental Theorem of Calculus: Evaluate the definite integral symbolically.
# According to the theorem:
#   $\int_a^b f(x) \, dx = F(b) - F(a)$
F_b = F_expr.subs(x, b_val)
F_a = F_expr.subs(x, a_val)
integral_symbolic = sp.simplify(F_b - F_a)

print("Symbolic Definite Integral of sin(x) from 0 to :")
print(integral_symbolic)

# --------------------------------------------------
# Validate the result using numerical integration with
# scipy.integrate.quad.
# Convert the symbolic function to a numerical (lambda) function.
f_numeric = sp.lambdify(x, f_expr, 'numpy')
integral_numeric, error = quad(f_numeric, float(a_val),
                               float(b_val))

print("\nNumerical Definite Integral of sin(x) from 0 to :")
print(integral_numeric)

# --------------------------------------------------
# Demonstrate the uniqueness of antiderivatives.
# If F(x) is an antiderivative of f(x), then so is F(x) = F(x) + C
# for any constant C.
constant_term = 3  # Arbitrary constant
F2_expr = F_expr + constant_term

# Compute F(b) - F(a) which should equal the original F(b) - F(a)
F2_b = F2_expr.subs(x, b_val)
F2_a = F2_expr.subs(x, a_val)
integral_F2 = sp.simplify(F2_b - F2_a)

print("\nDifference using alternative antiderivative (F(x) + 3):")
print(integral_F2)

# --------------------------------------------------
# Define an auxiliary function G(x) to illustrate the proof of the
# theorem.
# Let G(x) =  f(t) dt - F(x). Its derivative G'(x) should be zero.
G_expr = sp.integrate(f_expr, (t, a_val, x)) - F_expr
G_expr_simplified = sp.simplify(G_expr)

# The constant value should be -F(a).
constant_G = -F_expr.subs(x, a_val)

print("\nAuxiliary function G(x) simplifies to (constant):")
print(G_expr_simplified)
print("Expected constant value (-F(a)):")
print(constant_G)

# --------------------------------------------------
# Optional: Plot f(x) and its antiderivative F(x) for visualization.
# Convert F_expr to a numerical function.
F_numeric = sp.lambdify(x, F_expr, 'numpy')

# Generate x-values from a to b.
x_vals = np.linspace(float(a_val), float(b_val), 400)
```

函数 $F$（定义为 $f$ 的积分）的可微性，体现了微积分两个主要运算之间的无缝衔接。严格来说，$f$ 的连续性假设排除了振荡或不规则行为，从而使得导数定义中使用的极限过程能够产生唯一且定义良好的切线。在 $f$ 可能在零测集上表现出不连续性但仍可积的情况下，类似的结果在定义域的几乎每一点都成立，尽管需要额外注意来精确表述 $F$ 保持可微性的条件。

通过以如此明确的方式将微分与积分之间的关系加以编码，该定理成为函数分析中的概念基石，提供了一种从累积和中恢复被积函数的操作方法。连续函数的平滑行为与其积分表示之间的相互作用，揭示了实分析理论核心的结构和谐性。

## Python 代码片段

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# Define a continuous function f(t); here we choose f(t) = sin(t) as an example.
def f(t):
    return np.sin(t)

# Set the lower limit of integration 'a'
a = 0.0

# Define the accumulation function F(x) as the definite integral of f from a to x:
# F(x) = [a,x] f(t) dt
def F(x):
    # Using quad to numerically integrate f from a to x.
    result, _ = quad(f, a, x)
    return result

# Compute the derivative of F at a point x using the difference quotient.
# This approximates F'(x) (F(x+h) - F(x-h)) / (2h)
def derivative_F_center(x, h=1e-5):
    return (F(x + h) - F(x - h)) / (2 * h)

# Alternatively, one may compute the derivative using the forward
# difference quotient:
def derivative_F_forward(x, h=1e-5):
    return (F(x + h) - F(x)) / h

# Verification of the Fundamental Theorem of Calculus:
# According to the theorem, for a continuous function f and
# F(x)=[a,x] f(t) dt,
# we must have F'(x) = f(x).

# Create an array of x values over the interval of interest.
x_values = np.linspace(0, 2 * np.pi, 100)

# Compute the numerical derivative approximation at each x using the
# central difference method.
F_prime_approx = np.array([derivative_F_center(x) for x in
x_values])
# Compute the original function values f(x)
f_values = f(x_values)

# Plotting the function f(x) and its corresponding derivative F'(x)
# approximation.
plt.figure(figsize=(8, 6))
plt.plot(x_values, f_values, label="f(x)", linewidth=2)
plt.plot(x_values, F_prime_approx, '--', label="Approximation of
F'(x)", linewidth=2)
plt.title("Verification of the Fundamental Theorem of Calculus")
plt.xlabel("x")
plt.ylabel("Value")
plt.legend()
plt.grid(True)
plt.show()

# Display a sample numerical comparison at a specific x value.
test_x = np.pi / 4
print(f"For x = {test_x:.4f}:")
print(f"f(x)          = {f(test_x):.6f}")
print(f"F'(x) approx = {derivative_F_center(test_x):.6f}")

# Explanation:
# 1. The function F(x) is defined as the integral of f from a fixed
# lower limit a up to x.
# 2. The derivative of F, computed numerically as (F(x+h) - F(x-h))
# / (2h), should approach f(x)
#    as h tends to zero, which is the claim of the Fundamental
# Theorem of Calculus, Part I.
# 3. The plot visually confirms that the numerical derivative of
# F(x)-the accumulation function-matches f(x).
```

```python
f_vals = f_numeric(x_vals)       # f(x) 的数值
F_vals = F_numeric(x_vals)       # F(x) 的数值

# 创建绘图。
plt.figure(figsize=(10, 6))
plt.plot(x_vals, f_vals, label="f(x) = sin(x)", color='blue')
plt.plot(x_vals, F_vals, label="F(x) = -cos(x) (antiderivative)",
         color='red', linestyle='--')
plt.title("f(x) 及其原函数 F(x) 的可视化")
plt.xlabel("x")
plt.ylabel("函数值")
plt.legend()
plt.grid(True)
plt.show()
```

## 第 31 章

## 定积分的性质

### 定积分的线性性

设 $f$ 和 $g$ 是闭区间 $[a, b]$ 上的可积函数，$\alpha$ 和 $\beta$ 是任意实常数。定积分的线性性质由以下恒等式表示：

$$\int_a^b (\alpha f(x) + \beta g(x)) \, dx = \alpha \int_a^b f(x) \, dx + \beta \int_a^b g(x) \, dx.$$

该公式是黎曼积分定义的直接推论，其中形成黎曼和的过程保持了函数值乘以子区间宽度的线性组合。极限的基本性质应用于这些线性组合时，为上述等式的有效性提供了基础。该性质不仅简化了涉及求和与标量倍数的计算，也为积分理论的进一步发展奠定了基础。

### 可加性与区间分解

对于定义在 $[a, b]$ 上的可积函数 $f$，考虑任意一点 $c$，使得 $a \le c \le b$。可加性性质，也称为区间分解性质，断言整个区间上的定积分可以分解为子区间上积分的和。更精确地说，

$$\int_{a}^{b} f(x) \, dx = \int_{a}^{c} f(x) \, dx + \int_{c}^{b} f(x) \, dx.$$

这个等式反映了定积分内在的可加结构。在黎曼和的构造中，$[a, b]$ 上曲线下的总面积是通过划分区间并对每个子区间的贡献求和得到的。只要 $f$ 在相应子区间上的可积性得以保持，无论分点 $c$ 的位置如何，该性质都成立。这种分解在理论证明和实际计算中都特别有用，因为它允许将积分过程局部化并在较小的段中进行管理，从而便于研究在区间不同部分行为可能显著变化的函数。

### 定积分的对称性

当被积函数表现出特定的对称性时，定积分的对称性揭示了重要的结构性见解。一个主要的例子出现在偶函数和奇函数的情况下。函数 $f: [-a, a] \to \mathbb{R}$ 如果对于其定义域中的所有 $x$ 都满足 $f(-x) = f(x)$，则被称为偶函数。当 $f$ 是偶函数时，在对称区间 $[-a, a]$ 上的积分计算简化为：

$$\int_{-a}^{a} f(x) \, dx = 2 \int_{0}^{a} f(x) \, dx,$$

因为区间 $[-a, 0]$ 和 $[0, a]$ 的贡献相等。相反，如果 $f$ 是奇函数，即 $f(-x) = -f(x)$，那么在对称区间上的积分为零：

$$\int_{-a}^{a} f(x) \, dx = 0.$$

这些结果源于函数对称性所引起的固有抵消或加倍效应。定积分对称性的另一个方面涉及反转积分限的效果。对于 $[a, b]$ 上的可积函数 $f$，以下关系成立：

$$\int_{a}^{b} f(x) \, dx = - \int_{b}^{a} f(x) \, dx.$$

这个符号变化自然地源于积分定义中所用区间的定向，并且通过黎曼和的性质及相应的极限过程得到了严格证明。

对称性性质的集合不仅简化了某些积分的计算，而且通过揭示被积函数的结构如何与积分限相互作用以产生简化和抵消，为积分运算本身提供了更深入的见解。

## Python 代码片段

```python
import numpy as np
from scipy.integrate import quad

# 定义用于积分的示例函数

def f(x):
    """示例函数：f(x) = x^2"""
    return x**2

def g(x):
    """示例函数：g(x) = sin(x)"""
    return np.sin(x)

def even_func(x):
    """偶函数示例：cos(x) 是偶函数，因为 cos(-x)=cos(x)"""
    return np.cos(x)

def odd_func(x):
    """奇函数示例：sin(x) 是奇函数，因为 sin(-x) = -sin(x)"""
    return np.sin(x)

# 一个简单的黎曼和算法来近似积分
def riemann_sum(func, a, b, n=10000):
    """
    使用左黎曼和，将函数 'func' 在 [a, b] 上的定积分近似为 n 个子区间。
    """
    dx = (b - a) / n
    x = np.linspace(a, b - dx, n)
    return np.sum(func(x)) * dx

# 设置积分参数
a, b = 0, 1  # 用于演示线性性和可加性的区间
alpha, beta = 3.0, 2.0  # 任意常数

# ----------------------------------------------------------------------
# 1. 定积分线性性的演示：
#
# 线性性质指出：
#     ∫[αf(x) + βg(x)] dx = α∫f(x) dx + β∫g(x) dx
# ----------------------------------------------------------------------

# 直接计算线性组合的积分
integral_linear = quad(lambda x: alpha * f(x) + beta * g(x), a, b)[0]

# 分别计算积分然后组合
integral_f = quad(f, a, b)[0]
integral_g = quad(g, a, b)[0]
integral_linear_separated = alpha * integral_f + beta * integral_g

print("定积分的线性性：")
print("  (αf + βg) 在 [a, b] 上的积分 =", integral_linear)
print("  α*(f 的积分) + β*(g 的积分) =",
      integral_linear_separated)
print("  差值 =", abs(integral_linear -
                           integral_linear_separated))
print()

# ----------------------------------------------------------------------
# 2. 可加性与区间分解的演示：
#
# 可加性性质指出：
#     ∫_a^b f(x) dx = ∫_a^c f(x) dx + ∫_c^b f(x) dx，对于 [a, b] 中的任意 c
# ----------------------------------------------------------------------

# 在 [a, b] 中选择一个中间点 c
c = 0.5
integral_total = quad(f, a, b)[0]
integral_decomposed = quad(f, a, c)[0] + quad(f, c, b)[0]

print("可加性与区间分解：")
print("  [a, b] 上的积分 =", integral_total)
print("  [a, c] + [c, b] 上的积分 =", integral_decomposed)
print("  差值 =", abs(integral_total - integral_decomposed))
print()

# ----------------------------------------------------------------------
# 3. 定积分对称性的演示：
#
# (a) 偶函数：如果 f(-x) = f(x)，那么
#         ∫_{-a}^{a} f(x) dx = 2∫_{0}^{a} f(x) dx。
#
# (b) 奇函数：如果 f(-x) = -f(x)，那么
#         ∫_{-a}^{a} f(x) dx = 0。
#
# (c) 积分限反转：
#       ∫_a^b f(x) dx = -∫_b^a f(x) dx。
# ---------------------------------------------------------

# 偶函数示例：cos(x) 在对称区间上
sym_limit = np.pi / 3  # 定义对称限
integral_even = quad(even_func, -sym_limit, sym_limit)[0]
integral_even_half = 2 * quad(even_func, 0, sym_limit)[0]

print("对称性性质 - 偶函数 (cos)：")
print("  [-a, a] 上的积分 =", integral_even)
print("  2 * ([0, a] 上的积分) =", integral_even_half)
print("  差值 =", abs(integral_even - integral_even_half))
print()

# 奇函数示例：sin(x) 在对称区间上
sym_limit_odd = np.pi / 2
integral_odd = quad(odd_func, -sym_limit_odd, sym_limit_odd)[0]

print("对称性性质 - 奇函数 (sin)：")
print("  [-a, a] 上的积分 (应为 0) =", integral_odd)
print()

# 积分限反转：在 [a, b] 上使用 f(x) = x^2
integral_normal = quad(f, a, b)[0]
integral_reversed = quad(f, b, a)[0]

print("积分限反转：")
print("  [a, b] 上的积分 =", integral_normal)
print("  [b, a] 上的积分 =", integral_reversed)
print("  反转检查 (|I[a,b] + I[b,a]|) =", abs(integral_normal + integral_reversed))
print()

# ---------------------------------------------------------
# 4. 使用黎曼和积分的额外演示：
#
# 使用黎曼和近似 f(x) = x^2 在 [a, b] 上的积分
# ---------------------------------------------------------

riemann_integral = riemann_sum(f, a, b, n=100000)

print("f(x) = x^2 在 [0, 1] 上的黎曼和近似：")
print("  黎曼和结果 =", riemann_integral)
print("  Quad 积分结果 =", integral_f)
print("  差值 =", abs(riemann_integral - integral_f))
```

## 第32章

## 曲线下面积

### 黎曼和与极限过程

考虑一个定义在闭区间 $[a, b]$ 上的函数 $f$。当 $f$ 可积时，曲线下面积的概念通过黎曼和的构造得以严格建立。设区间 $[a, b]$ 的一个分割为

$P = \{x_0, x_1, x_2, \dots, x_n\}, \quad a = x_0 < x_1 < \dots < x_n = b.$

在每个子区间 $[x_{i-1}, x_i]$ 上，定义宽度为 $\Delta x_i = x_i - x_{i-1}$。选取一个样本点 $\xi_i \in [x_{i-1}, x_i]$，并考虑和式

$S(P, f) = \sum_{i=1}^n f(\xi_i) \Delta x_i.$

当分割的范数 $\max_{1 \le i \le n} \Delta x_i$ 趋近于零时，这些和式（在 $f$ 可积的前提下）收敛于 $f$ 在 $[a, b]$ 上的定积分：

$\int_a^b f(x) \, dx = \lim_{\max \Delta x_i \to 0} \sum_{i=1}^n f(\xi_i) \Delta x_i.$

这个极限精确地概括了通过越来越精细的矩形集合来逼近 $f$ 的图像与水平轴之间面积的概念。

### 定积分作为面积度量

当函数 $f$ 在区间 $[a, b]$ 上非负时，定积分

$$\int_{a}^{b} f(x) \, dx$$

在几何上可以解释为由 $f$ 的图像、垂直线 $x = a$ 和 $x = b$ 以及水平轴所围成区域的面积。积分的可加性确保了如果区间 $[a, b]$ 被细分为更小的区间，总面积可以通过对这些子区间上的面积求和得到。在此背景下，积分不仅代表了矩形面积和的极限，也代表了曲线下方、轴上方二维区域的精确度量。当 $f$ 在区间的部分取负值时，积分表示一个带符号的面积，其中位于轴下方的图像部分贡献负值。因此，为了度量物理面积，必须在适当的地方取这些贡献的绝对值。

### 微积分基本定理与面积计算

对于定义在 $[a, b]$ 上的连续函数，计算曲线下面积的过程通过微积分基本定理得到了极大的简化。如果存在一个函数 $F$ 使得

$$F'(x) = f(x) \quad \text{对所有 } x \in [a, b],$$

那么从 $x = a$ 到 $x = b$ 的 $f$ 下方区域所对应的面积由下式给出

$$\int_{a}^{b} f(x) \, dx = F(b) - F(a).$$

这个关系不仅证实了定积分定义中涉及的极限过程，而且提供了一个实用的计算工具。在许多情况下，找到一个原函数 $F$ 将计算积分的任务简化为将端点代入 $F$，从而得到曲线与轴之间的精确面积。当 $f$ 或其原函数具有闭式表达式时，这种方法尤其有效，允许进行优雅而简洁的面积计算。

## Python 代码片段

```python
import numpy as np
import matplotlib.pyplot as plt
import sympy as sp

def f(x):
    """
    Define the function $f(x)$ to be integrated.
    Here we use $f(x) = x**2$ as an example.
    """
    return x**2

def riemann_sum(f, a, b, n, method='midpoint'):
    """
    Compute the Riemann sum approximation of the definite integral
    $\int_a^b f(x) dx$ of $f$ on $[a, b]$
    using the specified method: 'left', 'right', or 'midpoint'.

    Parameters:
        f       : function - the function to integrate.
        a, b    : float - the integration limits.
        n       : int - number of subintervals.
        method  : str - sampling method: 'left', 'right', or 'midpoint'.

    Returns:
        sum_val : float - approximate value of the integral.
    """
    # Create a partition of $[a, b]$
    x = np.linspace(a, b, n + 1)
    dx = (b - a) / n

    if method == 'left':
        x_sample = x[:-1]
    elif method == 'right':
        x_sample = x[1:]
    elif method == 'midpoint':
        x_sample = (x[:-1] + x[1:]) / 2.0
    else:
        raise ValueError("Method must be 'left', 'right', or 'midpoint'")

    # Compute the sum $f(x_{\text{sample}}) * dx$
    sum_val = np.sum(f(x_sample)) * dx
    return sum_val

def plot_riemann(f, a, b, n, method='midpoint'):
    """
    Plot the function f and its Riemann rectangles for the
    approximate integral
    using the chosen method over the interval [a, b] with n
    subintervals.

    Parameters:
        f       : function - the function to visualize.
        a, b    : float - the endpoints of the interval.
        n       : int   - number of rectangles (subintervals).
        method  : str   - sampling method: 'left', 'right', or
                  'midpoint'.
    """
    x = np.linspace(a, b, n + 1)
    dx = (b - a) / n

    if method == 'left':
        x_sample = x[:-1]
    elif method == 'right':
        x_sample = x[1:]
    elif method == 'midpoint':
        x_sample = (x[:-1] + x[1:]) / 2.0

    # Evaluate f at the sampling points
    y_rect = f(x_sample)

    # Generate finer points for plotting the curve of f
    x_fine = np.linspace(a, b, 400)
    y_fine = f(x_fine)

    plt.figure(figsize=(8, 4))
    plt.plot(x_fine, y_fine, 'b', label='f(x)')
    plt.bar(x_sample, y_rect, width=dx, alpha=0.3, align='center',
            edgecolor='black',
            label=f'Riemann ({method}) rectangles')
    plt.xlabel('x')
    plt.ylabel('f(x)')
    plt.title(f'Riemann Sum Approximation using
              {method.capitalize()} Method (n = {n})')
    plt.legend()
    plt.grid(True)
    plt.show()

def compute_exact_integral(f_sym, a, b):
    """
    Compute the exact value of the integral of the symbolic function
    f_sym over [a, b]
    using symbolic integration (Fundamental Theorem of Calculus).

    Parameters:
        f_sym : sympy expression - symbolic representation of f(x).
        a, b : float/int or sympy expression - integration limits.

    Returns:
        exact_value : sympy expression - the exact evaluated integral.
    """
    x = sp.symbols('x')
    F = sp.integrate(f_sym, x)  # Compute the antiderivative of f_sym.
    exact_value = F.subs(x, b) - F.subs(x, a)  # Evaluate F(b) - F(a)
    return sp.simplify(exact_value)

if __name__ == "__main__":
    # Integration limits and number of subintervals
    a = 0
    b = 3
    n = 50

    # Compute Riemann sums with different sampling methods
    left_sum = riemann_sum(f, a, b, n, method='left')
    right_sum = riemann_sum(f, a, b, n, method='right')
    midpoint_sum = riemann_sum(f, a, b, n, method='midpoint')

    print("Riemann Sum Approximations for _{}^{} f(x) dx, with f(x)=x^2:".format(a, b))
    print("Left Riemann Sum   =", left_sum)
    print("Right Riemann Sum  =", right_sum)
    print("Midpoint Riemann Sum =", midpoint_sum)

    # Plot the function and the Riemann rectangles (using midpoint method)
    plot_riemann(f, a, b, n, method='midpoint')

    # Define the symbolic representation of f(x) = x^2 for exact integration
    x = sp.symbols('x')
    f_sym = x**2
    exact_integral = compute_exact_integral(f_sym, a, b)
    print("\nExact Integral (via the Fundamental Theorem of Calculus) =", exact_integral)

    # Demonstrate improvement with a larger number of intervals
    n_large = 1000
    midpoint_sum_large = riemann_sum(f, a, b, n_large, method='midpoint')
    print("\nWith n =", n_large, ": Midpoint Riemann Sum =", midpoint_sum_large)
```

## 第33章

## 旋转体的体积：圆盘法与垫圈法

### 圆盘法

设一个连续函数 $f(x)$ 定义在闭区间 $[a, b]$ 上，且对所有 $x \in [a, b]$ 满足 $f(x) \geq 0$。当曲线 $y = f(x)$ 下方的区域绕 $x$ 轴旋转时，所得的立体由一系列垂直于 $x$ 轴的连续圆形圆盘组成。考虑在点 $x$ 处的一个代表性薄片，其厚度为无穷小量 $dx$。旋转形成的圆形圆盘的半径为 $f(x)$，因此横截面积由下式给出

$A(x) = \pi [f(x)]^2$。

薄圆盘的体积因此为

$dV = \pi [f(x)]^2 \, dx$。

整个立体的体积 $V$ 是通过对区间 $[a, b]$ 上这些微分圆盘的体积求和得到的。在厚度 $dx$ 趋近于零的极限下，黎曼和变为定积分：

$V = \int_{a}^{b} \pi [f(x)]^2 \, dx$。

这一公式的合理性源于对黎曼和取极限的过程，该过程确保了近似值收敛于旋转体的精确体积。

## 垫圈法

在更复杂的情形中，待旋转的区域可能由两个不同的函数界定。假设两个连续函数 $R(x)$ 和 $r(x)$ 在区间 $[a, b]$ 上满足 $R(x) \geq r(x)$，并考虑曲线 $y = R(x)$ 和 $y = r(x)$ 之间的区域。当该区域绕 $x$ 轴旋转时，每个横截面元素都是一个环形圆盘或垫圈，其外半径为 $R(x)$，内半径为 $r(x)$。垫圈的面积计算为外圆面积与内圆面积之差：

$$A(x) = \pi \left\{ [R(x)]^2 - [r(x)]^2 \right\}.$$

一个厚度为无穷小量 $dx$ 的典型垫圈贡献的体积元素为

$$dV = \pi \left\{ [R(x)]^2 - [r(x)]^2 \right\} dx.$$

该区域旋转形成的立体总体积通过对这些微分体积在 $[a, b]$ 上积分来确定：

$$V = \int_{a}^{b} \pi \left\{ [R(x)]^2 - [r(x)]^2 \right\} dx.$$

该表达式的推导源于与圆盘法相同的极限过程，其修改之处在于，由于存在中空区域，需要减去对应于内曲线的体积。

## 解析考量

通过这些方法精确计算体积，需要精确确定定义横截面积的半径。当旋转体由区域绕 $x$ 轴旋转生成时，半径是相对于 $x$ 垂直测量的。在旋转轴偏离坐标轴的情况下，需要对半径表达式进行修改。例如，将区域绕直线 $y = k$（其中 $k$ 为常数）旋转，会导致半径表示为 $|f(x) - k|$，在垫圈情况下则为 $|R(x) - k|$ 和 $|r(x) - k|$。类似地，如果旋转轴是垂直的，则必须交换 $x$ 和 $y$ 的角色，并相应地建立关于 $y$ 的积分。

这两种方法背后的原理源于对无限多个无穷薄切片贡献求和的概念。通过将区域划分为子区间，并考虑当最大子区间宽度趋于零时的极限，黎曼和给出了精确体积。这种方法不仅提供了清晰的几何解释，而且在严格的数学框架下强化了积分与物理量计算之间的基本相互作用。

圆盘法和垫圈法之间的方法论区别反映了被旋转区域的内在几何特征。在没有内边界的情况下，圆盘法直接适用；而空腔的存在则需要使用垫圈法。这两种公式都体现了积分在解决复杂体积问题方面的多功能性和强大能力，并强调了几何直觉与解析严谨性的优雅结合。

## Python 代码片段

```python
# 导入必要的库
import numpy as np
from scipy.integrate import quad
import matplotlib.pyplot as plt

# 圆盘法：计算曲线 y = f(x) 下方区域绕 x 轴旋转形成的旋转体体积
def disk_method_volume(f, a, b):
    """
    使用圆盘法计算旋转体的体积。

    参数：
    -----------
    f : 函数
        定义曲线 y = f(x) 的函数，在 [a, b] 上非负。
    a, b : 浮点数
        积分区间的端点。

    返回：
    --------
    volume : 浮点数
        计算出的立体体积。
    """
    # 将被积函数定义为 pi * [f(x)]^2（圆盘的面积）
    integrand = lambda x: np.pi * (f(x))**2
    volume, error = quad(integrand, a, b)
    return volume
```

```python
# 垫圈法：计算两条曲线之间的区域绕 x 轴旋转时的体积。
def washer_method_volume(R, r, a, b):
    """
    使用垫圈法计算旋转体的体积。

    参数：
    -----------
    R : 函数
        定义外边界的函数，y = R(x)。
    r : 函数
        定义内边界的函数，y = r(x)，其中在 [a, b] 上 R(x) >= r(x)。
    a, b : 浮点数
        积分区间的端点。

    返回：
    --------
    volume : 浮点数
        计算出的立体体积。
    """
    # 垫圈的面积为 pi * ( [R(x)]^2 - [r(x)]^2 )
    integrand = lambda x: np.pi * ((R(x))**2 - (r(x))**2)
    volume, error = quad(integrand, a, b)
    return volume
```

```python
# 针对不同旋转轴（例如，y = k 而非 x 轴）调整后的体积计算
def adjusted_disk_volume(f, a, b, k=0):
    """
    使用调整后的圆盘法计算 f(x) 下方区域绕水平线 y = k 旋转时的旋转体体积。

    有效半径变为 |f(x) - k|。

    参数：
    -----------
    f : 函数
        定义曲线 y = f(x) 的函数。
    a, b : 浮点数
        积分区间的端点。
    k : 浮点数，可选
        旋转轴的 y 坐标（默认为 0，对应于 x 轴）。

    返回：
    --------
    volume : 浮点数
        计算出的立体体积。
    """
    integrand = lambda x: np.pi * (abs(f(x) - k))**2
    volume, error = quad(integrand, a, b)
    return volume
```

```python
# 已实现方法的示例用法
if __name__ == "__main__":
    # 示例 1：圆盘法，f(x) = sqrt(x)，区间 [0, 4]。
    f = lambda x: np.sqrt(x)
    a, b = 0, 4
    vol_disk = disk_method_volume(f, a, b)
    print("使用圆盘法计算的体积 (f(x) = sqrt(x)，绕 x 轴旋转):", vol_disk)

    # 示例 2：垫圈法，R(x) = sqrt(x)，r(x) = x/2，区间 [0, 4]。
    R = lambda x: np.sqrt(x)
    r = lambda x: x / 2
    vol_washer = washer_method_volume(R, r, a, b)
    print("使用垫圈法计算的体积 (外: sqrt(x)，内: x/2，绕 x 轴旋转):", vol_washer)

    # 示例 3：调整后的圆盘法，绕直线 y = 1 旋转，f(x) = sqrt(x)，区间 [0, 4]。
    k = 1
    vol_adjusted = adjusted_disk_volume(f, a, b, k)
    print("使用调整后圆盘法计算的体积 (f(x) = sqrt(x)，绕 y = 1 旋转):", vol_adjusted)

    # 可视化以更好地理解
    x_vals = np.linspace(a, b, 400)
    y_vals = np.array([f(x) for x in x_vals])
    y_R = np.array([R(x) for x in x_vals])
    y_r = np.array([r(x) for x in x_vals])

    plt.figure(figsize=(10, 6))
    plt.plot(x_vals, y_vals, label="f(x) = sqrt(x)")
    plt.plot(x_vals, y_R, 'r--', label="R(x) = sqrt(x)")
    plt.plot(x_vals, y_r, 'g--', label="r(x) = x/2")
    plt.axhline(0, color="black", linewidth=0.5)
    plt.axhline(1, color="purple", linestyle="--", label="y = 1")
    plt.title("圆盘法和垫圈法的函数")
    plt.xlabel("x")
    plt.ylabel("y")
    plt.legend()
    plt.grid(True)
    plt.show()
```

## 第 34 章

## 壳层法求体积

### 基本概念

壳层法为确定旋转体的体积提供了一种替代方法。与圆盘法和垫圈法（它们通过一系列垂直于旋转轴的圆盘或垫圈来组合体积）不同，壳层法通过累加细长圆柱壳的体积来构建立体。每个壳层由平面上一个无穷薄的元素绕旋转轴旋转生成。当考虑一个距离旋转轴为 $x$、厚度为无穷小量 $dx$ 的元素时，生成的壳层表现出平均半径为 $x$，高度记为 $h(x)$。这种圆柱壳的侧面积（不包括顶面和底面）由 $2\pi x h(x)$ 给出，乘以厚度 $dx$ 得到微分体积

$$dV = 2\pi x h(x) dx.$$

这一关系概括了壳层法的几何基础，并强调了其在区域更自然地划分为平行于旋转轴的元素时的实用性。

## 积分表达式的推导

推导始于考虑一个由区域窄条旋转产生的代表性圆柱壳。对于一个绕垂直轴旋转区域得到的立体，坐标 $x$ 作为壳的半径。如果区域的上边界由函数 $f(x)$ 描述，下边界与旋转轴重合，那么壳的高度恰好是 $f(x)$。这个无穷小壳的体积因此表示为

$$dV = 2\pi x f(x) dx.$$

将此推理扩展到由两条曲线界定的区域，例如在区间 $[a, b]$ 上由 $f(x)$ 和 $g(x)$ 界定且 $f(x) \geq g(x)$，壳的有效高度变为 $f(x) - g(x)$，从而得到微分体积元素

$$dV = 2\pi x [f(x) - g(x)] dx.$$

在这两种情况下，立体的总体积通过积分过程获得，得出

$$V = 2\pi \int_a^b x f(x) dx \quad \text{或} \quad V = 2\pi \int_a^b x [f(x) - g(x)] dx,$$

具体取决于区域的特定边界。从离散壳的求和到连续变量积分的过渡，由黎曼积分的极限定义严格证明。

## 积分表示与适应性

当所关注的区域是根据平行于旋转轴的变量定义时，壳法尤其具有优势。当轴是垂直时，将区域自然划分为垂直条带，直接导致一个公式，其中 $x$ 既表示每个壳的位置，也表示其相关的半径。此外，该方法能优雅地适应旋转轴偏离坐标轴的配置。例如，如果立体是通过绕由 $x = k$ 定义的垂直线旋转区域得到的，单个壳的半径需要修改为

$$r(x) = |x - k|.$$

因此，相应的微分体积被重新表述为

$$dV = 2\pi |x - k| h(x) dx,$$

立体的总体积由下式确定

$$V = 2\pi \int_{a}^{b} |x - k| h(x) dx.$$

这种适应性说明了壳法在处理各种旋转立体时的多功能性。该方法依赖于通过积分进行累积的概念，确保了其在解决各种背景下的体积问题时的严谨性和有效性。

## Python 代码片段

```python
import math
import numpy as np
from scipy.integrate import quad
import sympy as sp

def shell_volume_single(f, a, b):
    """
    Compute the volume of a solid of revolution using the shell
    method for
    a region bounded by the curve f(x) and the axis of rotation
    (assumed to be the x-axis).
    The solid is generated by revolving the region around the
    y-axis.

    The volume is calculated using:
        V = 2 * pi * [a, b] x * f(x) dx

    Parameters:
        f : function
            The function defining the upper boundary of the region.
        a : float
            The lower limit of integration.
        b : float
            The upper limit of integration.

    Returns:
        volume : float
            The computed volume.
    """
    integrand = lambda x: x * f(x)
    result, error = quad(integrand, a, b)
    volume = 2 * math.pi * result
    return volume

def shell_volume_double(f, g, a, b):
    """
    Compute the volume of a solid of revolution using the shell
    method when the region
    is bounded by two curves, f(x) (upper) and g(x) (lower), and is
    revolved around the y-axis.

    The volume is calculated using:
        V = 2 * pi * [a, b] x * (f(x) - g(x)) dx

    Parameters:
        f : function
            The function defining the upper boundary of the region.
        g : function
            The function defining the lower boundary of the region.
        a : float
            The lower limit of integration.
        b : float
            The upper limit of integration.

    Returns:
        volume : float
            The computed volume.
    """
    integrand = lambda x: x * (f(x) - g(x))
    result, error = quad(integrand, a, b)
    volume = 2 * math.pi * result
    return volume

def shell_volume_shifted(f, a, b, k=0):
    """
    Compute the volume of a solid of revolution using the shell
    method when the axis
    of rotation is a vertical line x = k (which can be different
    from the y-axis).

    The differential volume element is given by:
        dV = 2 * pi * |x - k| * f(x) dx

    and the total volume is:
        V = 2 * pi * [a, b] |x - k| * f(x) dx

    Parameters:
        f : function
            The function defining the boundary of the region.
        a : float
            The lower limit of integration.
        b : float
            The upper limit of integration.
        k : float, optional
            The x-coordinate of the vertical axis of rotation.
            Default is 0 (y-axis).

    Returns:
        volume : float
            The computed volume.
    """
    integrand = lambda x: abs(x - k) * f(x)
    result, error = quad(integrand, a, b)
    volume = 2 * math.pi * result
    return volume

if __name__ == "__main__":
    # Example 1: Single boundary function
    # Define the function f(x) = sqrt(4 - x^2) representing the
    # upper boundary
    # of a semicircular region of radius 2.
    f = lambda x: np.sqrt(4 - x**2) if x >= 0 and x <= 2 else 0
    volume_single = shell_volume_single(f, 0, 2)
    print("Volume (single boundary, y-axis rotation):",
    volume_single)

    # Example 2: Double boundary functions
    # Define f(x) = sqrt(4 - x^2) as the upper boundary and g(x) = x
    # / 2 as the lower boundary.
    # The region between these curves is revolved around the y-axis.
    f2 = lambda x: np.sqrt(4 - x**2) if x >= 0 and x <= 2 else 0
    g2 = lambda x: x / 2
    volume_double = shell_volume_double(f2, g2, 0, 2)
    print("Volume (bounded by two curves, y-axis rotation):",
    volume_double)

    # Example 3: Axis shifted by k (rotating about x = k)
    # Compute the volume when the region under f(x) = sqrt(4 - x^2)
    # (semicircular region)
    # is revolved about the vertical line x = 1.
    k = 1
    volume_shifted = shell_volume_shifted(f, 0, 2, k)
    print("Volume (rotation about vertical line x = 1):",
    volume_shifted)

    # Example 4: Verification using symbolic integration (for the
    # single function case)
    x = sp.symbols('x', real=True, positive=True)
    f_sym = sp.sqrt(4 - x**2)
    integral_sym = sp.integrate(x * f_sym, (x, 0, 2))
    volume_sym = 2 * sp.pi * integral_sym
    print("Symbolic Volume (y-axis rotation, single function):",
    volume_sym.evalf())
```

## 第 35 章

## 弧长计算

### 基本概念与微分元素

考虑欧几里得平面中的一条光滑曲线。设曲线上两个相邻点的坐标分别为 $(x, y)$ 和 $(x + dx, y + dy)$。这两点之间的无穷小距离由下式给出

$$ds = \sqrt{(dx)^2 + (dy)^2}.$$

这个量 $ds$，称为微分弧长，是总长度积分公式的基本构建块。它的推导是勾股定理在点间距趋于零的极限下应用的直接结果。

### 笛卡尔坐标系中图形的弧长

对于在区间 $[a, b]$ 上表示为连续可微函数 $y = f(x)$ 图形的曲线，垂直微分 $dy$ 与 $dx$ 的关系为

$$dy = f'(x)\,dx.$$

代入微分弧长公式得到

$$ds = \sqrt{dx^2 + (f'(x) dx)^2} = \sqrt{1 + (f'(x))^2} dx.$$

曲线的完整长度 $L$ 由黎曼积分给出

$$L = \int_a^b \sqrt{1 + (f'(x))^2} dx.$$

这个公式概括了曲线的几何性质，总结了曲线每一段的增量贡献。

### 参数定义曲线的弧长

当曲线由参数方程定义时

$$x = x(t), \quad y = y(t), \quad t \in [\alpha, \beta],$$

微分变换为 $dx = \frac{dx}{dt} dt$ 和 $dy = \frac{dy}{dt} dt$。因此，弧长的微分元素变为

$$ds = \sqrt{\left(\frac{dx}{dt}\right)^2 + \left(\frac{dy}{dt}\right)^2} dt.$$

因此，总弧长 $L$ 通过下式计算

$$L = \int_{\alpha}^{\beta} \sqrt{\left(\frac{dx}{dt}\right)^2 + \left(\frac{dy}{dt}\right)^2} dt.$$

这个结果在函数 $x(t)$ 和 $y(t)$ 在区间 $[\alpha, \beta]$ 上连续可微的假设下是有效的，从而确保了被积函数定义良好且连续。

### 极坐标中的弧长

在极坐标中描述的曲线由方程 $r = r(\theta)$ 给出，其中 $\theta$ 在区间 $[\theta_1, \theta_2]$ 内变化。与该曲线相关的笛卡尔坐标表示为

$$x = r(\theta) \cos \theta, \quad y = r(\theta) \sin \theta.$$对 $\theta$ 求导可得

$$dx = \frac{dr}{d\theta} \cos \theta - r(\theta) \sin \theta \, d\theta,$$

$$dy = \frac{dr}{d\theta} \sin \theta + r(\theta) \cos \theta \, d\theta.$$

计算 $dx^2 + dy^2$ 时，涉及 $\cos^2 \theta$ 和 $\sin^2 \theta$ 的项可依据恒等式 $\sin^2 \theta + \cos^2 \theta = 1$ 进行合并。此简化过程得到微分弧长

$$ds = \sqrt{r(\theta)^2 + \left(\frac{dr}{d\theta}\right)^2} \, d\theta.$$

因此，曲线的总长度由以下积分确定

$$L = \int_{\theta_1}^{\theta_2} \sqrt{r(\theta)^2 + \left(\frac{dr}{d\theta}\right)^2} \, d\theta.$$

该表达式优雅地捕捉了径向函数 $r(\theta)$ 与其相对于极角 $\theta$ 的变化之间的相互作用，并将弧长计算技术扩展到具有旋转对称性的曲线。

## Python 代码片段

```python
import sympy as sp

# Define the symbols used in our expressions
x = sp.symbols('x')
t = sp.symbols('t')
theta = sp.symbols('theta')

def arc_length_cartesian(f, x, a, b):
    """
    Compute the arc length of the graph of a function f = f(x) over
    the interval [a, b].
    Uses the formula:
        L = [a to b] sqrt(1 + (f'(x))^2) dx.
    """
    # Compute the derivative f'(x)
    f_prime = sp.diff(f, x)
    # Define the integrand sqrt(1 + (f'(x))^2)
    integrand = sp.sqrt(1 + f_prime**2)
    # Compute the integral from a to b
    L = sp.integrate(integrand, (x, a, b))
    return sp.simplify(L)

def arc_length_parametric(x_t, y_t, t, t1, t2):
    """
    Compute the arc length of a parametrically defined curve:
        x = x(t),  y = y(t),  for t in [t1, t2].
    Uses the formula:
        L = [t1 to t2] sqrt((dx/dt)^2 + (dy/dt)^2) dt.
    """
    # Compute the derivatives dx/dt and dy/dt
    dx_dt = sp.diff(x_t, t)
    dy_dt = sp.diff(y_t, t)
    # Define the integrand sqrt((dx/dt)^2 + (dy/dt)^2)
    integrand = sp.sqrt(dx_dt**2 + dy_dt**2)
    # Compute the integral over the parameter interval
    L = sp.integrate(integrand, (t, t1, t2))
    return sp.simplify(L)

def arc_length_polar(r_expr, theta, theta1, theta2):
    """
    Compute the arc length of a curve expressed in polar
    coordinates:
        r = r(theta), for theta in [theta1, theta2].
    Uses the formula:
        L = [theta1 to theta2] sqrt(r(theta)^2 + (dr/dtheta)^2)
            dtheta.
    """
    # Calculate the derivative dr/dtheta
    dr_dtheta = sp.diff(r_expr, theta)
    # Define the integrand sqrt(r^2 + (dr/dtheta)^2)
    integrand = sp.sqrt(r_expr**2 + dr_dtheta**2)
    # Compute the integral over the interval [theta1, theta2]
    L = sp.integrate(integrand, (theta, theta1, theta2))
    return sp.simplify(L)

if __name__ == '__main__':
    # Example 1: Cartesian Arc Length
    # Compute arc length for f(x) = sin(x) on the interval [0, pi]
    f = sp.sin(x)
    L_cartesian = arc_length_cartesian(f, x, 0, sp.pi)
    print("Cartesian Arc Length for f(x) = sin(x) from x = 0 to pi:")
    sp.pprint(L_cartesian)
    print("Numerical Approximation:", sp.N(L_cartesian))

    # Example 2: Parametric Arc Length
    # Define a circle with parametric equations: x(t) = cos(t), y(t) = sin(t) for t in [0, 2*pi]
    x_t = sp.cos(t)
    y_t = sp.sin(t)
    L_parametric = arc_length_parametric(x_t, y_t, t, 0, 2*sp.pi)
    print("\nParametric Arc Length for the circle x = cos(t), y = sin(t) from t = 0 to 2*pi:")
    sp.pprint(L_parametric)
    print("Numerical Approximation:", sp.N(L_parametric))

    # Example 3: Polar Arc Length
    # Consider the circle in polar coordinates given by r(theta) = 1 for theta in [0, 2*pi]
    r_expr = 1
    L_polar = arc_length_polar(r_expr, theta, 0, 2*sp.pi)
    print("\nPolar Arc Length for r(theta) = 1 from theta = 0 to 2*pi:")
    sp.pprint(L_polar)
    print("Numerical Approximation:", sp.N(L_polar))

    # Additional Example: Polar Arc Length of a Spiral Curve
    # Let r(theta) = theta, for theta in the interval [0, 2*pi]
    r_spiral = theta
    L_spiral = arc_length_polar(r_spiral, theta, 0, 2*sp.pi)
    print("\nPolar Arc Length for the spiral r(theta) = theta from theta = 0 to 2*pi:")
    sp.pprint(L_spiral)
    print("Numerical Approximation:", sp.N(L_spiral))
```

## 第 36 章

## 旋转体的表面积

## 表面积的微分元素

旋转体表面积的推导始于对生成曲线无穷小线段的细致分析。设光滑函数 $y = f(x)$ 定义在闭区间 $[a, b]$ 上，且 $f$ 具有连续的一阶导数。沿曲线的微分弧长可表示为

$$ds = \sqrt{1 + (f'(x))^2} \, dx.$$

将此微分元素绕 $x$ 轴旋转时，其轨迹描述出一条狭窄的带状区域。旋转的局部半径由 $f(x)$ 给出，而该纵坐标处对应的圆周路径周长为 $2\pi f(x)$。因此，对侧面积的微分贡献为

$$dS = 2\pi f(x) \, ds = 2\pi f(x) \sqrt{1 + (f'(x))^2} \, dx.$$

此公式既包含了曲线的内在几何特性，也体现了其绕轴旋转所引入的调制效应。

## 绕 $x$ 轴旋转的曲线表面积

在曲线 $y = f(x)$ 绕 $x$ 轴旋转的经典情形中，总侧面积通过对相关区间上的微分面积元素进行积分获得。表面积 $S$ 的正式表达式为

$$S = 2\pi \int_{a}^{b} f(x) \sqrt{1 + (f'(x))^2} \, dx.$$

此处，被积函数 $2\pi f(x)$ 量化了典型纵坐标处基本环带的周长，而因子 $\sqrt{1 + (f'(x))^2}$ 则考虑了因曲线斜率导致的弧元素拉伸。该积分在区间 $[a, b]$ 上综合了这些贡献，从而得到旋转体的精确表面积。

## 绕 $y$ 轴旋转的曲线表面积

对于以 $x = g(y)$ 形式表示的曲线（其中 $g$ 在区间 $[c, d]$ 上连续可微），可应用类似的推导。在此背景下，微分弧长用变量 $y$ 表示为

$$ds = \sqrt{1 + (g'(y))^2} \, dy.$$

将曲线绕 $y$ 轴旋转时，旋转的瞬时半径由 $g(y)$ 提供，相应的微分表面积变为

$$dS = 2\pi g(y) \, ds = 2\pi g(y) \sqrt{1 + (g'(y))^2} \, dy.$$

在区间 $[c, d]$ 上积分，即得总表面积

$$S = 2\pi \int_{c}^{d} g(y) \sqrt{1 + (g'(y))^2} \, dy.$$

此公式与绕 $x$ 轴旋转所采用的方法相呼应，只是变量的角色进行了适当的互换。

## 推广至参数表示

积分技术可进一步推广到由参数方程描述的曲线。设生成曲线定义为

$$x = x(t), \quad y = y(t), \quad t \in [\alpha, \beta],$$

其中函数 $x(t)$ 和 $y(t)$ 连续可微。在此框架下，微分弧长由下式给出

$$ds = \sqrt{\left(\frac{dx}{dt}\right)^2 + \left(\frac{dy}{dt}\right)^2} \, dt.$$

当曲线绕 $x$ 轴旋转时，曲线上任意点到轴的距离为 $y(t)$，微分表面积为

$$dS = 2\pi y(t) \, ds = 2\pi y(t) \sqrt{\left(\frac{dx}{dt}\right)^2 + \left(\frac{dy}{dt}\right)^2} \, dt.$$

此表达式通过以下积分给出总表面积

$$S = 2\pi \int_{\alpha}^{\beta} y(t) \sqrt{\left(\frac{dx}{dt}\right)^2 + \left(\frac{dy}{dt}\right)^2} \, dt.$$

对于绕 $y$ 轴旋转的相应推导，则需将 $y(t)$ 替换为 $x(t)$ 作为到旋转轴的距离。这些参数化公式有助于统一和扩展经典结果，适用于具有复杂几何形状的广泛曲线类别。

## Python 代码片段

```python
import numpy as np
from scipy.integrate import quad

def numerical_derivative(func, x, h=1e-6):
    """
    Computes the numerical derivative of 'func' at a point x using
    the central difference method:
    """
```

## 第37章

## 积分在物理学中的应用：功与能量

## 机械系统中的功

在经典力学中，功被定义为力在位移过程中传递的能量。当力沿一维路径作用时，使物体移动一个无穷小距离所做的微元功表示为

$$dW = F(x) dx,$$

其中 $F(x)$ 表示力作为空间坐标 $x$ 的函数。将物体从位置 $x = a$ 移动到 $x = b$ 所做的总功通过定积分获得

$$W = \int_{a}^{b} F(x) dx.$$

这种积分形式严格累积了变力沿路径的贡献，是分析施加力不均匀的系统的基础。

## 沿曲线路径的功

考虑一个粒子沿 $\mathbb{R}^n$ 中的光滑曲线 $C$ 运动，位移由微分向量 $d\mathbf{r}$ 表示。对于定义在周围空间中的力场 $\mathbf{F}$，使粒子沿曲线运动所做的功表示为线积分

$$W = \int_C \mathbf{F} \cdot d\mathbf{r}.$$

在保守力场的情况下，存在一个标量势函数 $U$，使得

$$\mathbf{F} = -\nabla U.$$

在这种情况下，功与所采取的路径无关，仅取决于初始和最终位置。它可以通过势差来计算，

$$W = U(\mathbf{r}(a)) - U(\mathbf{r}(b)),$$

从而建立了所做的功与系统势能变化之间的直接关系。

## 通过积分计算能量

物理系统中各种形式能量的计算经常利用微积分。例如，变形弹簧中储存的弹性势能可以从胡克定律推导出来，该定律指出恢复力与位移成正比：

$$F(x) = -kx,$$

其中 $k$ 表示弹簧常数。将弹簧从其平衡位置 $x = 0$ 拉伸或压缩到 $x$ 所做的功为

$$W = \int_0^x k\xi \, d\xi = \frac{1}{2}kx^2.$$

该表达式根据位移和介质的刚度量化了弹簧中储存的能量。

在引力系统中，与克服重力提升质量相关的势能也通过积分确定。如果重力的大小表示为高度 $y$ 的函数，那么将质量从高度 $y_0$ 提升到 $y_1$ 所需的功由下式给出

$$W = \int_{y_0}^{y_1} F(y) \, dy.$$

该积分包含了克服引力场所需的能量，是研究机械平衡和稳定性的基础。

## 多维能量计算中的积分

对于更复杂的分析，积分技术自然地扩展到力和位移都是向量量的情况。设粒子的轨迹由参数化曲线 $\mathbf{r}(t)$ 描述，其中 $t \in [t_0, t_1]$，相应的力场记为 $\mathbf{F}(\mathbf{r})$。沿曲线的微分位移由下式给出

$$d\mathbf{r} = \frac{d\mathbf{r}}{dt} \, dt,$$

力场做的功则表示为

$$W = \int_{t_0}^{t_1} \mathbf{F}(\mathbf{r}(t)) \cdot \frac{d\mathbf{r}}{dt} \, dt.$$

这种向量形式适用于分析受空间变化力影响的系统中的功，包括电磁场和流体动力学中遇到的情况。积分框架允许在多维环境中精确计算能量传递，是物理现象理论和应用研究的重要工具。

## Python 代码片段

```python
# 本章“积分在物理学中的应用：功与能量”中计算功和能量积分的Python代码片段。

def numerical_derivative(func, x, h=1e-8):
    """
    使用中心差分法计算函数的数值导数。
    f'(x) ≈ [func(x+h) - func(x-h)] / (2*h)
    """
    return (func(x + h) - func(x - h)) / (2 * h)

def surface_area_x_axis(f, a, b):
    """
    计算由曲线 y = f(x) 绕 x 轴旋转在区间 [a, b] 上生成的固体的侧面积。

    使用的公式是：
        S = 2π ∫[a,b] f(x) * sqrt(1 + (f'(x))^2) dx

    参数：
        f : 函数
            定义曲线 y = f(x) 的函数。
        a, b : 浮点数
            积分限（x 的定义域）。

    返回：
        侧面积 S，浮点数。
    """
    integrand = lambda x: f(x) * np.sqrt(1 + numerical_derivative(f, x)**2)
    area, error = quad(integrand, a, b)
    return 2 * np.pi * area

def surface_area_y_axis(g, c, d):
    """
    计算由曲线 x = g(y) 绕 y 轴旋转在区间 [c, d] 上生成的固体的侧面积。

    使用的公式是：
        S = 2π ∫[c,d] g(y) * sqrt(1 + (g'(y))^2) dy

    参数：
        g : 函数
            定义曲线 x = g(y) 的函数。
        c, d : 浮点数
            积分限（y 的定义域）。

    返回：
        侧面积 S，浮点数。
    """
    integrand = lambda y: g(y) * np.sqrt(1 + numerical_derivative(g, y)**2)
    area, error = quad(integrand, c, d)
    return 2 * np.pi * area

def surface_area_parametric(x_func, y_func, t0, t1, axis='x'):
    """
    计算由参数方程定义的曲线绕轴旋转生成的固体的侧面积：
        x = x_func(t),  y = y_func(t),  t 在 [t0, t1] 内

    绕 x 轴旋转的公式是：
        S = 2π ∫[t0,t1] y(t) * sqrt((dx/dt)^2 + (dy/dt)^2) dt

    绕 y 轴旋转的公式是：
        S = 2π ∫[t0,t1] x(t) * sqrt((dx/dt)^2 + (dy/dt)^2) dt

    参数：
        x_func, y_func : 函数
            定义曲线的参数函数。
        t0, t1 : 浮点数
            参数区间。
        axis : 字符串，可选
            旋转轴（'x' 或 'y'）。默认为 'x'。

    返回：
        侧面积 S，浮点数。
    """
    # 用 t 表示参数函数的导数。
    ds_dt = lambda t: np.sqrt(numerical_derivative(x_func, t)**2 +
                              numerical_derivative(y_func, t)**2)

    if axis == 'x':
        # 绕 x 轴旋转时，半径是 y(t)
        integrand = lambda t: y_func(t) * ds_dt(t)
    elif axis == 'y':
        # 绕 y 轴旋转时，半径是 x(t)
        integrand = lambda t: x_func(t) * ds_dt(t)
    else:
        raise ValueError("参数 'axis' 必须是 'x' 或 'y'。")

    area, error = quad(integrand, t0, t1)
    return 2 * np.pi * area

# ---------------------------------------------------------
# 已实现函数的演示
# ---------------------------------------------------------
if __name__ == '__main__':
    # 示例 1：显式函数 y = f(x)
    # 考虑定义在区间 [0, 1] 上的函数 f(x) = sqrt(x)。
    # 计算绕 x 轴旋转时的侧面积。
    def f(x):
        return np.sqrt(x)

    a, b = 0, 1
    area_x = surface_area_x_axis(f, a, b)
    print("y = sqrt(x) 绕 x 轴旋转的侧面积")
    print("从 x = 0 到 1：")
    print(area_x)

    # 示例 2：显式函数 x = g(y)
    # 考虑定义在区间 [0, 1] 上的函数 g(y) = y^2。
    # 计算绕 y 轴旋转时的侧面积。
    def g(y):
        return y**2

    c, d = 0, 1
    area_y = surface_area_y_axis(g, c, d)
    print("\nx = y^2 绕 y 轴旋转的侧面积")
    print("从 y = 0 到 1：")
    print(area_y)

    # 示例 3：参数表示
    # 定义参数曲线：x = t, y = sqrt(1 - t^2)，t 在 [0, 1] 内
    # 这表示圆的一段弧。计算该曲线绕 x 轴旋转生成的侧面积。
    def x_param(t):
        return t
    def y_param(t):
        return np.sqrt(1 - t**2)

    t0, t1 = 0, 1
    area_param_x = surface_area_parametric(x_param, y_param, t0, t1, axis='x')
    print("\n参数曲线 x=t, y=sqrt(1-t^2) 绕 x 轴旋转的侧面积")
    print("从 t=0 到 1：")
    print(area_param_x)
```

import numpy as np
from scipy.integrate import quad
import math

# 1. 一维机械系统中的功
def force_1d(x):
    """
    一维变力函数 F(x)。
    示例：线性力 F(x) = 2*x + 3。
    """
    return 2 * x + 3

def compute_work_1d(force_func, a, b):
    """
    计算力沿一维路径所做的功。
    功由定积分给出：
        W = ∫_a^b F(x) dx。

    参数：
        force_func : 表示 F(x) 的函数
        a, b       : 积分上下限

    返回：
        work       : 计算出的功值
        error      : 积分误差估计
    """
    work, error = quad(force_func, a, b)
    return work, error

# 2. 使用胡克定律计算弹簧的弹性势能
def spring_force(x, k):
    """
    根据胡克定律计算弹簧的恢复力。
    对于位移 x，F(x) = k * x。

    参数：
        x : 位移
        k : 弹簧常数

    返回：
        恢复力大小（忽略符号）。
    """
    return k * x

def compute_spring_energy(displacement, k):
    """
    计算变形弹簧中储存的弹性势能。
    所做的功（能量）具有积分形式：
        W = ∫_0^x k * ξ dξ，
    其解析解为 0.5 * k * x^2。

    参数：
        displacement : 距离平衡位置的最终位移 (x)
        k            : 弹簧常数

    返回：
        energy : 计算出的弹性势能
        error  : 积分误差估计
    """
    energy, error = quad(lambda xi: k * xi, 0, displacement)
    return energy, error

# 3. 重力做功：提升质量所需的能量
def gravitational_force(y, m=1.0, g=9.81):
    """
    返回作为高度 y 函数的重力。
    对于恒定 g，F(y) = m * g。

    参数：
        y : 高度（变量，尽管在此近似中力是恒定的）
        m : 物体质量
        g : 重力加速度（默认 9.81 m/s^2）

    返回：
        重力大小。
    """
    return m * g

def compute_gravitational_work(y0, y1, m=1.0, g=9.81):
    """
    计算将质量从高度 y0 提升到 y1 克服重力所做的功。
    功通过以下公式计算：
        W = ∫_{y0}^{y1} F(y) dy。

    参数：
        y0, y1 : 初始和最终高度
        m      : 物体质量
        g      : 重力加速度

    返回：
        work  : 提升质量所需的计算功
        error : 积分误差估计
    """
    work, error = quad(lambda y: gravitational_force(y, m, g), y0,
                       y1)
    return work, error

# 4. 沿矢量场中曲线路径的功
def parametric_curve(t):
    """
    参数化二维圆形路径。
    对于圆：
        x(t) = cos(t), y(t) = sin(t)，
    其中 t 是参数。

    参数：
        t : 参数值

    返回：
        表示曲线上点的 numpy 数组 [x, y]。
    """
    return np.array([np.cos(t), np.sin(t)])

def derivative_parametric_curve(t):
    """
    计算参数化定义的圆的导数。
    对于 x(t) = cos(t) 和 y(t) = sin(t)：
        dx/dt = -sin(t), dy/dt = cos(t)。

    参数：
        t : 参数值

    返回：
        numpy 数组 [dx/dt, dy/dt]。
    """
    return np.array([-np.sin(t), np.cos(t)])

def force_field(r):
    """
    定义一个二维力场。
    示例：由下式给出的旋转场：
        F(x, y) = [-y, x]。

    参数：
        r : 表示点 [x, y] 的 numpy 数组

    返回：
        表示点 r 处力矢量的 numpy 数组。
    """
    x, y = r
    return np.array([-y, x])

def line_integral_integrand(t):
    """
    计算表示功的线积分的被积函数。
    在参数 t 处，被积函数为：
        F(r(t)) · r'(t)，
    其中 r(t) 来自 parametric_curve。

    参数：
        t : 参数值

    返回：
        t 处的点积值。
    """
    r_t = parametric_curve(t)
    dr_dt = derivative_parametric_curve(t)
    F = force_field(r_t)
    return np.dot(F, dr_dt)

def compute_line_integral(t0, t1):
    """
    通过数值积分计算沿曲线路径所做的功。
    功表示为：
        W = ∫_{t0}^{t1} [F(r(t)) · r'(t)] dt。

    参数：
        t0, t1 : 参数 t 的起始和结束值。

    返回：
        work  : 计算出的线积分（功）
        error : 积分误差估计
    """
    work, error = quad(line_integral_integrand, t0, t1)
    return work, error

# 演示计算的主函数
def main():
    # 1. 计算一维功
    a, b = 1.0, 3.0
    work_1d_val, work_1d_err = compute_work_1d(force_1d, a, b)
    print("1D Work from x = {:.1f} to x = {:.1f}: {:.4f} (error: {:.4e})"
          .format(a, b, work_1d_val, work_1d_err))

    # 2. 计算弹性势能（弹簧）
    k = 10.0            # 弹簧常数
    displacement = 0.5  # 位移，单位：米
    spring_energy_val, spring_energy_err = \
        compute_spring_energy(displacement, k)
    analytic_spring_energy = 0.5 * k * displacement**2
    print("Spring Energy (Integration): {:.4f} (error: {:.4e}), "
          "Analytical: {:.4f}"
          .format(spring_energy_val, spring_energy_err,
                  analytic_spring_energy))

    # 3. 计算重力做功
    y0, y1 = 0.0, 5.0   # 高度，单位：米
    mass = 2.0          # 质量，单位：千克
    grav_work_val, grav_work_err = compute_gravitational_work(y0,
        y1, m=mass)
    analytic_grav_work = mass * 9.81 * (y1 - y0)
    print("Gravitational Work: {:.4f} (error: {:.4e}), Analytical: "
          "{:.4f}"
          .format(grav_work_val, grav_work_err, analytic_grav_work))

    # 4. 计算沿曲线路径的功
    t0, t1 = 0.0, 2 * math.pi
    line_work_val, line_work_err = compute_line_integral(t0, t1)
    print("Line Integral Work along curvilinear path: {:.4f} (error: {:.4e})"
          .format(line_work_val, line_work_err))

if __name__ == '__main__':
    main()

## 第 38 章

## 可分离微分方程

### 定义与表述

考虑一个一阶常微分方程，其形式为

$$\frac{dy}{dx} = f(x, y).$$

如果存在函数 $F(x)$ 和 $G(y)$ 使得

$$\frac{dy}{dx} = F(x) G(y),$$

则该方程被归类为可分离的。

假设 $G(y) \neq 0$，则可以重新排列方程以分离变量，

$$\frac{1}{G(y)} dy = F(x) dx.$$

这种重组建立了一个框架，其中方程的每一侧仅依赖于一个变量，从而允许独立积分。

### 分离与积分方法

对于形式为

$$\frac{dy}{dx} = F(x) G(y)$$

的可分离微分方程，变量通过代数操作分离，得到

$$\frac{1}{G(y)} dy = F(x) dx.$$

分离后，两边分别对相应的变量进行积分：

$$\int \frac{1}{G(y)} dy = \int F(x) dx.$$

此过程的有效性基于函数 $G(y)$ 在所关注区间上不为零的假设。积分通常引入一个任意常数，从而产生通解的隐式表示。当积分结果允许显式表示时，解可以写成

$$y = \Psi(x, C)$$

的形式，其中 $\Psi$ 表示由原函数导出的适当函数，$C$ 表示积分常数。

### 通解与积分技巧

分离形式的积分，

$$\int \frac{1}{G(y)} dy = \int F(x) dx,$$

自然引入一个常数 $C$，导致形式为

$$H(y) = \Phi(x) + C$$

的隐式通解，其中 $H(y)$ 和 $\Phi(x)$ 分别是 $\frac{1}{G(y)}$ 和 $F(x)$ 的原函数。在积分方程呈现对数项的情况下，通常对表达式进行指数运算以分离因变量。例如，形式为

$$\ln|h(y)| = \Theta(x) + C$$

的方程可以重新表示为其中 $e^C$ 被合并到一个新的任意常数中，通常记为 $A$，因此

$|h(y)| = A e^{\Theta(x)}$。

分离变量和随后的积分过程不仅产生了一族解，还揭示了变量之间的结构关系。

## 示例说明

一个具有启发性的例子是微分方程

$\frac{dy}{dx} = x y$。

该方程是可分离变量的，可以改写为

$\frac{1}{y} dy = x dx$。

对两边积分得到

$\int \frac{1}{y} dy = \int x dx$。

从而得到

$\ln|y| = \frac{1}{2}x^2 + C$。

对两边取指数，得到隐式形式的通解

$|y| = e^{\frac{1}{2}x^2+C} = A e^{\frac{1}{2}x^2}$。

其中 $A = e^C$ 是一个任意的正常数。

一个更复杂的例子考虑微分方程

$\frac{dy}{dx} = \frac{xy}{1+y^2}$。

通过将方程改写为

$\frac{1+y^2}{y} dy = x dx$。

可以揭示其可分离变量的结构。

将左边分解，方程可以表示为

$\left(\frac{1}{y} + y\right) dy = x dx$。

逐项积分，

$$\int \left(\frac{1}{y} + y\right) dy = \int x dx,$$

得到

$$\ln|y| + \frac{1}{2}y^2 = \frac{1}{2}x^2 + C.$$

这个隐式关系包含了与原始微分方程相关的通解，其中常数 $C$ 体现了对应于不同初始条件的解族。

分离变量法是解决具有可分离结构的一阶微分方程的一种强大且广泛适用的技术。通过系统的代数操作和积分，该过程产生的解虽然有时只是隐式的，但通常能为所考虑系统的行为提供重要的解析洞察。

## Python 代码片段

```python
# Import necessary libraries for symbolic computation and plotting
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Define symbolic variables and the constant of integration
x, y, C = sp.symbols('x y C', real=True)
# Define a generic function f, if needed
f = sp.Function('f')

def solve_separable_equation(F_expr, G_expr):
    """
    Solves a separable differential equation of the form:
        dy/dx = F(x) * G(y)
    under the assumption that G(y) ≠ 0 over the interval of interest.

    The method rearranges the equation to:
        1/G(y) dy = F(x) dx
    and integrates both sides. The general implicit solution is
    given by:
        H(y) = G(x) + C
    where H(y) and G(x) are antiderivatives of 1/G(y) and F(x),
    respectively.

    Parameters:
    F_expr : sympy expression in x (the F(x) part)
    G_expr : sympy expression in y (the G(y) part)

    Returns:
        sol : A sympy Equality object representing the implicit
              general solution.
    """
    # Separate variables: integrate 1/G(y) with respect to y and
    # F(x) with respect to x
    integral_y = sp.integrate(1/G_expr, y)
    integral_x = sp.integrate(F_expr, x)

    # Form the implicit general solution
    sol = sp.Eq(integral_y, integral_x + C)
    return sol
```

```python
# ----------------------------------------------------------------------
# Example 1: Solve the separable differential equation: dy/dx = x*y
#
# This equation can be written as:
#     (1/y) dy = x dx
# Integrating both sides yields:
#     ln|y| = (1/2)x^2 + C
# Exponentiation then gives the explicit solution:
#     y = A * exp((1/2)x^2), where A = exp(C)
# ----------------------------------------------------------------------
F_expr1 = x    # F(x) = x, from dy/dx = x*y
G_expr1 = y    # G(y) = y, so that 1/G(y) = 1/y
solution1 = solve_separable_equation(F_expr1, G_expr1)

print("General (Implicit) Solution for dy/dx = x*y:")
sp.pretty_print(solution1)

# Exponentiating to obtain the explicit solution:
# ln|y| = (1/2)x**2 + C  ->  |y| = exp((1/2)x**2 + C) =
#     A*exp((1/2)x**2)
explicit_solution1 = sp.Eq(y, sp.exp((sp.Rational(1,2))*x**2 + C))
print("\nGeneral Explicit Form (up to the absolute value and
arbitrary constant):")
sp.pretty_print(explicit_solution1)
```

```python
# ----------------------------------------------------------------------
# Example 2: Solve the separable differential equation: dy/dx =
#     (x*y)/(1+y**2)
#
# Rearranging gives:
#     (1+y**2)/y dy = x dx
# Integrating yields:
#     ln|y| + (1/2)y**2 = (1/2)x**2 + C
# This implicit equation represents the general solution.
# ----------------------------------------------------------------------
F_expr2 = x                    # F(x) = x
G_expr2 = y/(1+y**2)          # G(y) = y/(1+y**2), so that 1/G(y) =
->  (1+y**2)/y
solution2 = solve_separable_equation(F_expr2, G_expr2)

print("\nGeneral (Implicit) Solution for dy/dx = (x*y)/(1+y**2):")
sp.pretty_print(solution2)

# ------------------------------------------------------------------
# Plot the solution curve for Example 1 with an initial condition
#
# For the equation dy/dx = x*y, if we choose y(0)=1 then A = 1, and
->  the explicit
# solution is: y = exp((1/2)x^2).
# We plot this solution over a chosen interval.
# ------------------------------------------------------------------
# Set the constant A (A = exp(C)) based on the initial condition
->  y(0)=1.
A = 1

# Create a numerical function from the explicit solution
f_solution = sp.lambdify(x, A*sp.exp((sp.Rational(1,2))*x**2),
->  'numpy')

# Generate an array of x values
x_vals = np.linspace(-2, 2, 400)
# Compute the corresponding y values using the numerical function
y_vals = f_solution(x_vals)

# Plot the solution curve
plt.figure(figsize=(8, 4))
plt.plot(x_vals, y_vals, label=r'$y = e^{x^2/2}$')
plt.title('Solution Curve for dy/dx = x*y with y(0)=1')
plt.xlabel('x')
plt.ylabel('y')
plt.legend()
plt.grid(True)
plt.show()
```

## 第39章

## 一阶线性微分方程

### 一般形式与预备知识

一阶线性微分方程通常表示为

$$\frac{dy}{dx} + P(x)y = Q(x),$$

其中 $P(x)$ 和 $Q(x)$ 是定义在实数轴某个区间上的函数。因变量 $y$ 的线性结构允许分析技术的多样化应用。在此表述中，系数函数 $P(x)$ 在表征方程齐次部分的行为方面起着核心作用，而 $Q(x)$ 代表一个外部强迫项。在 $P(x)$ 和 $Q(x)$ 在所考虑区间上连续的假设下，存在性和唯一性定理保证了给定初始条件时，存在唯一解。

### 积分因子的推导与应用

积分因子法是求解线性微分方程标准形式的一种系统性技术。该方法基于这样一个观察：将整个方程乘以一个适当选择的函数 $\mu(x)$ 可以将左边转化为一个乘积的导数。令

$$\mu(x) = e^{\int P(x) dx}.$$

将微分方程乘以 $\mu(x)$ 得到

$$\mu(x) \frac{dy}{dx} + \mu(x)P(x) y = \mu(x)Q(x).$$

方程的左边可以识别为乘积 $\mu(x)y$ 关于 $x$ 的导数，因为

$$\frac{d}{dx} (\mu(x)y) = \mu(x) \frac{dy}{dx} + \mu'(x)y \quad \text{and} \quad \mu'(x) = \mu(x)P(x).$$

因此，微分方程被改写为

$$\frac{d}{dx} (\mu(x)y) = \mu(x)Q(x).$$

对 $x$ 积分得到

$$\mu(x)y = \int \mu(x)Q(x) dx + C,$$

其中 $C$ 是积分常数。分离因变量得到解的显式表示：

$$y(x) = \frac{1}{\mu(x)} \left( \int \mu(x)Q(x) dx + C \right).$$

这种方法利用了乘积法则和指数函数的性质，从而将求解微分方程的任务简化为积分的计算。

### 通过分解为齐次和特解分量求解

另一种系统方法是将解分解为其齐次分量和特解分量。与

$$\frac{dy}{dx} + P(x)y = Q(x)$$

由下式给出

$$\frac{dy}{dx} + P(x)y = 0.$$

这个可分离变量的方程具有如下形式的通解

$$y_h(x) = Ce^{-\int P(x)\,dx},$$

其中 $C$ 是任意常数。对于非齐次方程，需要寻找一个特解 $y_p(x)$，使得将其代入完整方程后满足微分关系。寻找 $y_p(x)$ 的一种方法涉及**参数变易法**。在此方法中，齐次解中的常数 $C$ 被一个函数 $u(x)$ 替换，从而得到

$$y_p(x) = u(x)e^{-\int P(x)\,dx}.$$

将 $y_p(x)$ 代入微分方程，会得到一个关于 $u(x)$ 的方程，该方程可通过分离变量和积分求解。在许多情况下，$Q(x)$ 的特定形式有助于直接确定 $u(x)$，从而得到 $y_p(x)$ 的显式表达式。

一旦确定了特解，原方程的通解即可根据**叠加原理**表示为

$$y(x) = y_h(x) + y_p(x) = Ce^{-\int P(x)\,dx} + y_p(x).$$

这种分解不仅突出了微分方程的线性性质，还为理解解空间的底层结构提供了重要见解。

上述概述的每种方法，无论是通过积分因子法，还是分解为齐次部分和特解部分，都系统地将问题简化为积分的计算。当应用于线性微分方程时，这些方法展现出相当的优雅性和强大功能，确保该过程既具有普遍适用性，又在执行上具体明确。

## Python 代码片段

```python
# Import required functions from sympy for symbolic mathematics
from sympy import symbols, Function, exp, integrate, dsolve, Eq, pprint, init_printing

# Initialize pretty printing for nice output display in the console
init_printing(use_unicode=True)

# Define the independent variable and the arbitrary constant of
# integration
x, C1 = symbols('x C1')

# Define the dependent function y as a function of x
y = Function('y')

def solve_first_order_linear_ode(P_expr, Q_expr):
    """
    Solves a first order linear differential equation of the form:
      dy/dx + P(x)*y = Q(x)
    using the integrating factor method.

    Parameters:
      P_expr : sympy expression representing P(x)
      Q_expr : sympy expression representing Q(x)

    Returns:
      mu           : The integrating factor mu(x) =
                     exp(integrate(P(x), x))
      homogeneous  : The homogeneous solution y_h(x) =
                     C1*exp(-integrate(P(x), x))
      general      : The general solution y(x) =
                     (integrate(mu*Q(x), x) + C1) / mu(x)
      dsolve_result: The solution from sympy's dsolve (for
                     verification)
    """
    # Step 1: Compute the integrating factor
    mu = exp(integrate(P_expr, x))

    # Step 2: Write the homogeneous solution:
    #         y_h(x) = C1 * exp(-integrate(P(x), x))
    homogeneous = C1 * exp(-integrate(P_expr, x))

    # Step 3: Multiply the original ODE by the integrating factor so
    #         that the left-hand side
    #         becomes the derivative of (mu(x)*y(x)). Then, integrate to
    #         obtain:
    #         mu(x)*y(x) = integrate(mu(x)*Q(x), x) + C1
    integrated_expr = integrate(mu * Q_expr, x)

    # Step 4: Solve for y(x) to get the general solution:
    general = (integrated_expr + C1) / mu

    # For verification, use sympy's dsolve on the ODE:
    #         dy/dx + P(x)*y = Q(x)
    ode = Eq(y(x).diff(x) + P_expr * y(x), Q_expr)
    dsolve_result = dsolve(ode, y(x))

    return mu, homogeneous, general, dsolve_result
```

```python
# Example usage:
# Define example functions P(x) and Q(x):
# For instance, consider the differential equation:
#       dy/dx + (2/x)*y = 1
# where P(x) = 2/x and Q(x) = 1.
P_expr = 2/x
Q_expr = 1

# Solve the ODE using the integrating factor procedure function
mu, homogeneous_solution, general_solution, dsolve_solution = \
    solve_first_order_linear_ode(P_expr, Q_expr)

# Display the computed integrating factor
print("Integrating Factor, mu(x):")
pprint(mu)

# Display the homogeneous solution
print("\nHomogeneous Solution, y_h(x) = C1*exp(-P(x)dx):")
pprint(homogeneous_solution)

# Display the general solution obtained via the integrating factor
# method
print("\nGeneral Solution, y(x):")
pprint(general_solution)

# Display the solution from sympy's dsolve for verification
print("\nVerification using dsolve:")
pprint(dsolve_solution)
```

## 第 40 章

## 恰当微分方程与积分因子

### 恰当微分方程的定义与识别

形如

$$M(x, y) dx + N(x, y) dy = 0$$

的一阶微分方程，如果存在一个连续可微的标量函数

$$\psi(x, y)$$

使得对于单连通区域内的所有 $(x, y)$，满足

$$\frac{\partial \psi}{\partial x}(x, y) = M(x, y) \quad \text{且} \quad \frac{\partial \psi}{\partial y}(x, y) = N(x, y),$$

则称该方程为*恰当*的。在这种情况下，$\psi(x, y)$ 的全微分由下式给出

$$d\psi(x, y) = \frac{\partial \psi}{\partial x} dx + \frac{\partial \psi}{\partial y} dy = M(x, y) dx + N(x, y) dy,$$

因此 $d\psi(x, y)$ 为零意味着 $\psi(x, y) = C$，其中 $C$ 是常数。在单连通区域上，恰当性的必要且充分条件是混合偏导数相等，即

$$\frac{\partial M}{\partial y}(x, y) = \frac{\partial N}{\partial x}(x, y).$$

### 确定势函数

验证恰当性条件后，下一步涉及重构势函数 $\psi(x, y)$。已知

$$\frac{\partial \psi}{\partial x}(x, y) = M(x, y),$$

在将 $y$ 视为参数的情况下，对 $M(x, y)$ 关于 $x$ 求反导数，得到

$$\psi(x, y) = \int M(x, y) \, dx + h(y),$$

其中 $h(y)$ 是一个仅依赖于 $y$ 的待定函数。将所得表达式对 $y$ 求导，得到

$$\frac{\partial \psi}{\partial y}(x, y) = \frac{\partial}{\partial y} \left( \int M(x, y) \, dx \right) + h'(y).$$

此表达式必须与 $N(x, y)$ 一致。因此，函数 $h(y)$ 通过令

$$\frac{\partial}{\partial y} \left( \int M(x, y) \, dx \right) + h'(y) = N(x, y)$$

来确定。一旦分离出 $h'(y)$ 并对其积分，即可完整确定势函数。微分方程的通解则隐含于关系式

$$\psi(x, y) = C$$

中。

### 积分因子及其在非恰当方程中的作用

未能通过恰当性检验的微分方程，可以通过乘以一个适当选择的函数 $\mu(x, y)$（称为*积分因子*）来使其变为恰当。如果存在一个函数 $\mu(x, y)$，使得修正后的微分方程

$$\mu(x, y)M(x, y) \, dx + \mu(x, y)N(x, y) \, dy = 0$$

满足条件

$$\frac{\partial}{\partial y}[\mu(x, y)M(x, y)] = \frac{\partial}{\partial x}[\mu(x, y)N(x, y)],$$

那么所得方程就是恰当的。通常，通过假设特定的依赖关系可以简化积分因子的寻找；例如，$\mu$ 可能仅依赖于 $x$ 或仅依赖于 $y$。

### 1 依赖于单个变量的积分因子

假设积分因子是仅关于 $x$ 的函数，记为 $\mu(x)$。在此假设下，乘后方程的恰当性条件变为

$$\frac{d}{dy}[\mu(x)M(x, y)] = \frac{d}{dx}[\mu(x)N(x, y)].$$

由于 $\mu(x)$ 对 $y$ 的导数为零，该条件可以重新排列并简化为一个涉及 $\mu(x)$ 及其导数 $\mu'(x)$ 的表达式。如果假设 $\mu$ 是仅关于 $y$ 的函数，类似的分析同样成立。一旦确定了适当的积分因子，其应用即可将原微分方程转化为恰当方程，从而允许应用前面章节讨论的方法。

### 2 积分因子的推导

考虑假设 $\mu = \mu(x)$ 的情形。相关的恰当性条件转化为

$$\mu(x)\frac{\partial M}{\partial y}(x, y) = \mu'(x)N(x, y) + \mu(x)\frac{\partial N}{\partial x}(x, y).$$

重新排列以求解 $\mu'(x)/\mu(x)$，通常会得到一个仅关于 $x$ 的表达式，从而便于通过积分确定 $\mu(x)$：

$$\frac{\mu'(x)}{\mu(x)} = \phi(x).$$积分后得到

$$\mu(x) = \exp \left( \int \phi(x) \, dx \right).$$

当假设 $\mu = \mu(y)$ 时，一种平行的方法是可行的。此类积分因子的存在性，无论依赖于一个变量还是两个变量，都取决于 $M$ 和 $N$ 的结构。积分因子的引入不仅仅是一种程序性的技巧，它揭示了微分方程中更深层的结构，阐明了如何通过乘以一个精心选择的函数来补救非恰当性。

## 非恰当方程的应用与求解

对于一个非恰当的微分方程，寻找一个合适的积分因子以将方程转化为恰当形式，是构建势函数之前的关键步骤。一旦确定了 $\mu(x, y)$，就应用上述针对恰当方程的步骤，得到如下表示：

$$\psi(x, y) = \int \mu(x, y) M(x, y) \, dx + H(y),$$

其中函数 $H(y)$ 被调整以满足

$$\frac{\partial \psi}{\partial y}(x, y) = \mu(x, y) N(x, y).$$

随后在隐式解中施加常数 $C$

$$\psi(x, y) = C$$

即完成了微分方程的求解。该方法阐明了微分方程的结构与平衡微分项所需调整之间的内在联系。因此，积分因子成为系统性地处理非恰当性并揭示支配方程所描述动力学的潜在势函数的强大工具。

## Python 代码片段

```python
import sympy as sp

# Define the symbolic variables
x, y = sp.symbols('x y')

# Define the functions M(x,y) and N(x,y) for the differential equation:
# M(x,y) dx + N(x,y) dy = 0
# For this example, consider the nonexact differential equation:
#     M(x,y) = x*y + y
#     N(x,y) = x**2 + x
M = x*y + y
N = x**2 + x

def is_exact(M, N):
    """
    Check if the differential equation M(x,y) dx + N(x,y) dy = 0 is exact.
    This is true if the partial derivative of M with respect to y equals
    the partial derivative of N with respect to x.
    """
    return sp.simplify(sp.diff(M, y) - sp.diff(N, x)) == 0

# Check exactness of the given differential equation
if is_exact(M, N):
    print("The differential equation is exact.")
    mu = 1  # No integrating factor is needed
else:
    print("The differential equation is not exact. Computing an integrating factor...")
    # Attempt to find an integrating factor that depends only on x.
    # An integrating factor mu(x) can be computed by:
    #     mu(x) = exp(integral((M_y - N_x) / N dx))
    expr_x = sp.simplify((sp.diff(M, y) - sp.diff(N, x)) / N)
    # Check if expr_x is a function solely of x
    if expr_x.free_symbols <= {x}:
        mu = sp.exp(sp.integrate(expr_x, x))
        print("Integrating factor mu(x) found:", mu)
    else:
        # If not, attempt an integrating factor that depends only on y:
        #     mu(y) = exp(integral((N_x - M_y) / M dy))
        expr_y = sp.simplify((sp.diff(N, x) - sp.diff(M, y)) / M)
        if expr_y.free_symbols <= {y}:
            mu = sp.exp(sp.integrate(expr_y, y))
            print("Integrating factor mu(y) found:", mu)
        else:
            print("No integrating factor depending solely on x or y could be determined.")
```

```python
mu = 1  # Fallback

# Multiply the original equation by the integrating factor mu(x,y)
M_tilde = sp.simplify(mu * M)
N_tilde = sp.simplify(mu * N)

print("\nModified functions after applying the integrating factor:")
print("M_tilde =", M_tilde)
print("N_tilde =", N_tilde)

# Verify that the modified differential equation is now exact
if sp.simplify(sp.diff(M_tilde, y) - sp.diff(N_tilde, x)) == 0:
    print("\nThe modified equation is exact.")
else:
    print("\nError: The integrating factor did not yield an exact equation.")

# Determine the potential function psi(x,y) such that:
#    psi_x = M_tilde   and   psi_y = N_tilde.
# Begin by integrating M_tilde with respect to x.
psi = sp.integrate(M_tilde, x)

# Note: The integration with respect to x may introduce an arbitrary
#    function of y.
# Denote this unknown function as h(y) and determine it by
#    differentiating psi with respect to y.
psi_y_partial = sp.diff(psi, y)

# The remaining part h'(y) is obtained by:
h_prime_expr = sp.simplify(N_tilde - psi_y_partial)

# Integrate h_prime_expr with respect to y to obtain h(y)
h_expr = sp.integrate(h_prime_expr, y)

# The full potential function psi(x,y) is then:
psi = sp.simplify(psi + h_expr)

print("\nThe potential function psi(x,y) is:")
sp.pprint(psi)
print("\nThe general solution to the differential equation is given implicitly by:")
print("psi(x,y) = C   (where C is an arbitrary constant)")
```

## 第 41 章

## 斜率场与定性分析

### 斜率场的基本概念

令 $\frac{dy}{dx} = f(x, y)$ 表示定义在区域 $\Omega \subset \mathbb{R}^2$ 上的一阶常微分方程。对于区域内的每个点 $(x, y) \in \Omega$，斜率场为其分配一个短线段，其方向反映了 $f(x, y)$ 的值。这种图形表示通过指示解曲线在每个点的切线方向，概括了其局部行为。在 $f$ 连续且满足适当 Lipschitz 条件的假设下，皮卡-林德勒夫定理保证通过 $\Omega$ 中的每一点都存在一条唯一的解曲线，其在 $(x, y)$ 处的切线与计算出的斜率 $f(x, y)$ 重合。尽管获得显式解可能难以处理，但这些无穷小方向先导的集合传达了微分系统的定性结构。

### 斜率场的图形构造

斜率场的构造始于将 $(x, y)$ 平面离散化为网格 $\{(x_i, y_j)\}$。在每个网格点，计算 $m_{ij} = f(x_i, y_j)$ 的值，以确定通过 $(x_i, y_j)$ 所画短线段的斜率。这些线段通常以统一长度绘制以强调方向信息，它们共同构成一个马赛克，近似于势解曲线的切线行为。等倾线（即 $f(x, y)$ 取常数值的曲线）的叠加，通过突出具有相似斜率特征的区域，进一步细化了图形描绘。这种表示不仅反映了局部的方向趋势，还增强了由微分方程决定的积分曲线的整体可视化。

### 斜率场的定性解释

斜率场中存在的线段集合，如同一个画布，微分方程的定性动力学被铭刻其上。在那些线段呈现一致排列的区域，相应的解轨迹被推断为以近乎均匀的方式演化。$f(x, y) = 0$ 的区域由水平线段标示，标记了平衡位置，可能表示系统的稳态。相反，斜率方向的急剧变化预示着解行为的转变，并可能暗示分岔现象或结构不稳定性的存在。识别此类模式有助于理解吸引子和排斥子的存在，并勾勒出相对于初始条件的敏感区域，从而有助于全面理解系统的定性特征。

### 斜率场模式的结构洞察

对斜率场配置的细致考察揭示了微分方程固有的结构模式。方向线段的空间分布可以揭示不变流形，并暴露与平衡点相关的吸引盆的拓扑结构。在自治方程的背景下，其依赖性可能简化为 $f(y)$，该场自然地将相平面划分为具有持续动力学行为的特征区域。此外，观察等倾线——即斜率保持不变的曲线——允许将区域划分为共享相似定性动力学的子区域。这种结构阐明有助于推断渐近行为，例如极限环的出现或轨迹随时间的发散，从而提供丰富且

## Python 代码片段

```python
import numpy as np
import matplotlib.pyplot as plt

# 定义常微分方程斜率函数：dy/dx = f(x, y)
# 在本例中，我们使用函数 f(x, y) = x - y。
def f(x, y):
    return x - y

# 在给定定义域上绘制斜率场的函数。
def plot_slope_field(f, x_range, y_range, density=20, color='gray'):
    # 在指定定义域上创建点网格
    x = np.linspace(x_range[0], x_range[1], density)
    y = np.linspace(y_range[0], y_range[1], density)
    X, Y = np.meshgrid(x, y)

    # 在每个网格点处，计算由 ODE f(x,y) 给出的斜率
    U = np.ones_like(X)      # 方向向量的 x 分量
    V = f(X, Y)              # 方向向量的 y 分量

    # 归一化方向向量，使所有箭头具有相同的长度。
    N = np.sqrt(U**2 + V**2)
    U_norm = U / N
    V_norm = V / N

    # 使用 quiver 绘制斜率场（无箭头的箭头以模拟线段）
    plt.quiver(X, Y, U_norm, V_norm, color=color, angles='xy',
               pivot='middle',
               headlength=0, headwidth=0, headaxislength=0)

# 为指定斜率值绘制等斜线的函数。
# 对于 ODE f(x,y) = x - y，令 f(x,y) = m 可得 x - y = m，
# 即 y = x - m。
def plot_isoclines(f, x_range, slopes, color='blue',
                   linestyle='--'):
    x = np.linspace(x_range[0], x_range[1], 300)
    # 为每个提供的斜率值绘制一条等斜线
    for m in slopes:
        y = x - m  # 推导：如果 x - y = m，则 y = x - m。
        plt.plot(x, y, color=color, linestyle=linestyle,
                 label=f'Isocline m={m}')
    # 为避免重复标签，使用较小字体显示图例。
    plt.legend(loc='upper right', fontsize='small')

# 用于近似微分方程解的欧拉方法。
def euler_method(f, x0, y0, x_end, h):
    """
    f   : 表示 dy/dx = f(x, y) 的函数
    x0  : 初始 x 值
    y0  : 初始 y 值
    x_end: 要近似解的 x 结束值
    h   : 数值方法的步长
    返回近似解的 x 和 y 值数组。
    """
    x_values = [x0]
    y_values = [y0]
    x, y = x0, y0
    # 迭代直到达到 x 定义域的末端。
    while x < x_end:
        y = y + h * f(x, y)  # 欧拉更新步骤
        x = x + h
        x_values.append(x)
        y_values.append(y)
    return np.array(x_values), np.array(y_values)

# 将斜率场、等斜线和数值解曲线整合在一起的主函数。
def main():
    # 绘图的关注定义域
    x_range = (-5, 5)
    y_range = (-5, 5)

    # 创建新的绘图图形
    plt.figure(figsize=(8, 6))

    # 使用函数 f(x,y) 在定义域上绘制斜率场
    plot_slope_field(f, x_range, y_range, density=20, color='gray')

    # 叠加对应于选定斜率值的等斜线。
    isocline_slopes = [-2, -1, 0, 1, 2]
    plot_isoclines(f, x_range, isocline_slopes, color='blue',
                   linestyle='--')

    # 使用欧拉方法绘制从不同初始条件出发的近似解曲线。
    initial_conditions = [(-4, 4), (0, 0), (4, -4)]
    for x0, y0 in initial_conditions:
        x_vals, y_vals = euler_method(f, x0, y0, x_end=5, h=0.1)
        plt.plot(x_vals, y_vals, label=f"Euler approx from ({x0}, {y0})")

    # 设置绘图标签、标题、限制和网格以提高可读性。
    plt.xlabel("x")
    plt.ylabel("y")
    plt.title("Slope Field, Isoclines, and Euler's Method Approximations")
    plt.xlim(x_range)
    plt.ylim(y_range)
    plt.grid(True)
    plt.legend(loc="lower left", fontsize="small")

    # 显示最终绘图。
    plt.show()

# 当脚本运行时执行主函数。
if __name__ == "__main__":
    main()
```

## 第42章

## 序列：定义与基本性质

### 序列的定义

序列被形式化地定义为一个函数，其定义域是自然数集 $\mathbb{N}$ 的一个子集，而其值域通常是实数集 $\mathbb{R}$ 的一个子集。精确地说，序列 $\{a_n\}_{n\in\mathbb{N}}$ 是一个映射

$a : \mathbb{N} \to \mathbb{R}, \quad n \mapsto a_n.$

这个定义概括了序列固有的顺序性，其中每个自然数 $n$ 都与项 $a_n$ 唯一对应，从而建立了一个有序的元素集合。

### 记法与术语

序列的常用记法是 $\{a_n\}$ 或 $(a_n)$，其中下标表示序列中对应项的索引。在序列被显式定义的情况下，形如

$a_n = f(n)$

的表达式表示控制第 $n$ 项的函数关系。相比之下，递归定义的序列的特点是提供一个初始项（或一组有限的初始项）以及一个确定后续项的递推关系。索引 $n$ 通常取自 $\mathbb{N}$，起始点指定为 $n \geq 1$ 或 $n \geq 0$，具体取决于上下文。

### 序列的基本性质

序列研究的核心是探究描述其行为的性质。其中显著的性质包括有界性、单调性以及典型例子所体现的结构特征。

#### 1 有界性

如果存在一个实数 $M$ 使得

$$a_n \leq M \quad \text{对所有 } n \in \mathbb{N} \text{ 成立},$$

则称序列 $\{a_n\}$ 是*上有界*的。

类似地，如果存在一个实数 $m$ 满足

$$a_n \geq m \quad \text{对所有 } n \in \mathbb{N} \text{ 成立},$$

则称序列是*下有界*的。

当两个条件都满足时，该序列被归类为有界；即存在实数 $m$ 和 $M$ 使得

$$m \leq a_n \leq M \quad \text{对所有 } n \in \mathbb{N} \text{ 成立}.$$

有界性是分析学中的一个基本属性，因为它限制了序列可能取的值，并且是构建进一步分析概念的基础。

#### 2 单调性

单调性提供了对序列有序进展的洞察。如果

$$a_{n+1} \geq a_n \quad \text{对所有 } n \in \mathbb{N} \text{ 成立},$$

则称序列 $\{a_n\}$ 是*递增*的；如果

$$a_{n+1} > a_n \quad \text{对所有 } n \in \mathbb{N} \text{ 成立},$$

则称其为*严格递增*的。

相反，如果

$$a_{n+1} \leq a_n \quad \text{对所有 } n \in \mathbb{N} \text{ 成立},$$

则称序列是*递减*的；而*严格递减*的概念则保留给满足

$$a_{n+1} < a_n \quad \text{对所有 } n \in \mathbb{N} \text{ 成立}$$

的序列。

单调性为序列的行为施加了一种规律性，并作为分析其长期行为的有用工具。

#### 3 典型例子

序列通常通过体现上述定义和性质的典型例子来说明。例如，由

$$a_n = c, \quad c \in \mathbb{R}$$

定义的常数序列，以最直接的方式例证了有界性，而其不变性使其同时既是递增的又是递减的。由

$$a_n = a + (n - 1)d, \quad a, d \in \mathbb{R}$$

给出的等差序列表现出单调行为，其单调性的性质由公差 $d$ 的符号决定。同样，由

$$a_n = a r^{n-1}, \quad a, r \in \mathbb{R}$$

定义的等比序列表现出一种乘法决定的模式，其中首项 $a$ 和公比 $r$ 的相互作用影响其有界性和单调性。这些例子说明了序列可以被构造的多种方式，并为理解其基本性质提供了具体的基础。

### 其他结构特征的讨论

除了有界性和单调性之外，序列还可以通过周期性、递推关系和其他结构特征等性质进行进一步审视。阐明这些特征丰富了对序列作为分析对象的理解，并为在不预设进一步发展的情况下严格处理收敛性和级数奠定了基础。

## Python 代码片段

```python
# 这段 Python 代码定义了生成和分析序列的函数，
# 展示了“序列：定义与基本性质”章节中的重要公式和算法。代码包括
# 创建常数序列、等差序列和等比序列的方法，以及一个
# 递归示例（斐波那契序列）和一个交错序列。
#
# 它还提供了检查有界性和单调性的函数，
# 包括非严格和严格的定义。

def constant_sequence(c, n_terms):
    """
    生成一个包含 n_terms 项的常数序列。
    公式：对于所有 n，a_n = c。
    """
    return [c for _ in range(n_terms)]

def arithmetic_sequence(a, d, n_terms):
    """
    生成一个包含 n_terms 项的等差序列。
    公式：a_n = a + (n-1)*d。
    """
    return [a + (n - 1) * d for n in range(1, n_terms + 1)]

def geometric_sequence(a, r, n_terms):
    """
    生成一个包含 n_terms 项的等比序列。
    公式：a_n = a * r^(n-1)。
    """
    return [a * (r ** (n - 1)) for n in range(1, n_terms + 1)]

def is_increasing(seq):
    """
    检查序列是否为非严格递增。
    如果对于每一对连续项，a_(n+1) >= a_n，则返回 True。
    """
    return all(seq[i + 1] >= seq[i] for i in range(len(seq) - 1))

def is_strictly_increasing(seq):
    """
    检查序列是否为严格递增。
    如果对于每一对连续项，a_(n+1) > a_n，则返回 True。
    """
    return all(seq[i + 1] > seq[i] for i in range(len(seq) - 1))

def is_decreasing(seq):
    """
    检查序列是否为非严格递减。
    如果对于每一对连续项，a_(n+1) <= a_n，则返回 True。
    """
    return all(seq[i + 1] <= seq[i] for i in range(len(seq) - 1))

def is_strictly_decreasing(seq):
    """
    检查序列是否为严格递减。
    如果对于每一对连续项，a_(n+1) < a_n，则返回 True。
    """
    return all(seq[i + 1] < seq[i] for i in range(len(seq) - 1))

def get_bounds(seq):
    """
    返回有限序列的下界和上界（最小值和最大值）。
    """
    if not seq:
        return None, None
    return min(seq), max(seq)

def analyze_sequence(seq, name="Sequence"):
    """
    通过打印序列的前 10 项、其
    界以及其单调性性质来分析序列。
    """
    lower, upper = get_bounds(seq)
    print(f"{name}:")
    print("前 10 项:", seq[:10])
    print("下界:", lower)
    print("上界:", upper)
    print("是否递增（非严格）:", is_increasing(seq))
    print("是否严格递增:", is_strictly_increasing(seq))
    print("是否递减（非严格）:", is_decreasing(seq))
    print("是否严格递减:", is_strictly_decreasing(seq))
    print("-" * 50)

if __name__ == "__main__":
    n_terms = 20  # 为每个序列生成的项数

    # 常数序列：a_n = c
    c = 5
    const_seq = constant_sequence(c, n_terms)
    analyze_sequence(const_seq, "常数序列 (a_n = 5)")

    # 等差序列：a_n = a + (n-1)*d
    a = 2
    d = 3
    arith_seq = arithmetic_sequence(a, d, n_terms)
    analyze_sequence(arith_seq, "等差序列 (a_n = 2 + (n-1)*3)")

    # 等比序列：a_n = a * r^(n-1)
    a_geo = 2
    r = 2
    geom_seq = geometric_sequence(a_geo, r, n_terms)
    analyze_sequence(geom_seq, "等比序列 (a_n = 2 * 2^(n-1))")

    # 交错序列：a_n = (-1)^n，它是非单调的
    alt_seq = [(-1) ** n for n in range(n_terms)]
    analyze_sequence(alt_seq, "交错序列 ((-1)^n)")

    # 递归定义的序列：斐波那契序列
    def fibonacci_sequence(n_terms):
        """
        生成包含 n_terms 项的斐波那契序列。
        初始值：F_0 = 0, F_1 = 1。
        """
        if n_terms <= 0:
            return []
        if n_terms == 1:
            return [0]
        seq = [0, 1]
        while len(seq) < n_terms:
            seq.append(seq[-1] + seq[-2])
        return seq

    fib_seq = fibonacci_sequence(n_terms)
    analyze_sequence(fib_seq, "斐波那契序列 (F_0 = 0, F_1 = 1)")
```

## 第 43 章

## 序列的收敛性

### 收敛的定义

$\mathbb{R}$ 中的序列 $\{a_n\}_{n\in\mathbb{N}}$ 被称为收敛的，如果存在一个实数 $L$，使得对于每个 $\varepsilon > 0$，都存在一个正整数 $N$，满足

$|a_n - L| < \varepsilon$ 对于所有 $n \geq N$。

在这个表述中，数 $L$ 被称为序列的极限，并记为

$\lim_{n \to \infty} a_n = L$。

这个 $\varepsilon-N$ 定义概括了这样一个概念：序列的项最终会任意接近极限 $L$。如果不存在满足此条件的 $L$，则该序列被称为发散的。

### 柯西准则

一个相关且值得注意的准则是通过柯西序列的语言来表达的。序列 $\{a_n\}_{n\in\mathbb{N}}$ 被称为柯西序列，如果对于每个 $\varepsilon > 0$，都存在一个正整数 $N$，使得

$|a_n - a_m| < \varepsilon$ 对于所有 $n, m \geq N$。

在完备度量空间 $\mathbb{R}$ 中，柯西条件对于收敛性既是必要的也是充分的。这种等价性为序列分析提供了一个强大的工具，特别是在极限不明显的情况下。

### 单调序列与单调收敛原理

单调性提供了验证序列收敛性的另一条途径。考虑一个递增序列 $\{a_n\}_{n\in\mathbb{N}}$，即

$$a_n \le a_{n+1} \quad \text{对于所有 } n \in \mathbb{N}.$$

如果这样的序列被某个 $M \in \mathbb{R}$ 上界限定，那么单调收敛定理保证

$$\lim_{n\to\infty} a_n = \sup\{a_n : n \in \mathbb{N}\}.$$

类似地，一个有下界的递减序列收敛于其下确界。因此，单调性与有界性之间的相互作用为评估收敛性提供了一个实用的准则，将问题简化为确定适当的界。

### 上极限与下极限

对于表现出振荡行为或在传统意义上不趋近于唯一极限的序列，上极限和下极限的概念提供了有价值的见解。序列 $\{a_n\}$ 的上极限定义为

$$\limsup_{n\to\infty} a_n = \lim_{n\to\infty} \sup\{a_k : k \ge n\},$$

下极限定义为

$$\liminf_{n\to\infty} a_n = \lim_{n\to\infty} \inf\{a_k : k \ge n\}.$$

当这两个量相等时，其公共值等于序列的极限。在 $\limsup_{n\to\infty} a_n \neq \liminf_{n\to\infty} a_n$ 的情况下，序列在经典意义上不收敛，但这些构造仍然捕捉了序列的基本渐近特征。

### 子序列收敛

一个重要的收敛性检验依赖于子序列的行为。如果序列 $\{a_n\}$ 收敛于极限 $L$，那么每个子序列 $\{a_{n_k}\}$ 也收敛于 $L$。反之，如果存在至少两个收敛于不同极限的子序列，那么该序列不可能有唯一的极限，因此是发散的。这个准则为证明发散性提供了一种稳健的方法，特别是在整体序列表现出振荡或不规则行为的情况下。

### 发散的判据

发散可以通过不满足收敛条件来确定。如果无法找到一个实数 $L$，使得对于每个 $\varepsilon > 0$，都存在一个整数 $N$，满足

$$|a_n - L| < \varepsilon \quad \text{对于所有 } n \geq N,$$

那么该序列是发散的。发散可能表现为无界增长（或衰减），即序列的项超过任何有限界；或者表现为不一致的振荡行为，即不同的子序列趋近于不同的聚点。$\{a_n\}$ 行为中缺乏最终的一致性构成了发散的充分证据。

## Python 代码片段

```python
import math

def approximate_limit(seq, tail_fraction=0.1):
    """
    通过平均序列最后 tail_fraction 部分来近似序列的极限。

    参数：
        seq (float 列表)：数字序列。
        tail_fraction (float)：用于近似极限的序列（从末尾开始）的比例。

    返回：
        float：序列的近似极限。
    """
    n = len(seq)
```

```python
def approximate_limit(seq, tail_fraction=0.1):
    n = len(seq)
    tail_start = int(n * (1 - tail_fraction))
    tail = seq[tail_start:]
    return sum(tail) / len(tail)

def check_epsilon_convergence(seq, tol=1e-5, tail_fraction=0.1):
    """
    使用 epsilon--N 定义检查收敛性。
    如果序列尾部（最后 tail_fraction 部分）的所有项
    都在近似极限的 tol 范围内，则认为该序列收敛。

    参数：
        seq (float 列表)：数字序列。
        tol (float)：检查收敛性的容差值。
        tail_fraction (float)：被视为“尾部”的序列比例。

    返回：
        (bool, float)：(收敛状态，近似极限) 的元组
    """
    L = approximate_limit(seq, tail_fraction)
    n = len(seq)
    tail_start = int(n * (1 - tail_fraction))
    for a in seq[tail_start:]:
        if abs(a - L) >= tol:
            return False, L
    return True, L

def check_cauchy(seq, tol=1e-5, tail_fraction=0.1):
    """
    检查序列是否满足柯西准则。
    对于序列的尾部，每一对项之间的差值应小于 tol。

    参数：
        seq (float 列表)：数字序列。
        tol (float)：柯西条件的容差值。
        tail_fraction (float)：被视为“尾部”的序列比例。

    返回：
        bool：如果序列满足柯西准则则为 True，否则为 False。
    """
    n = len(seq)
    tail = seq[int(n * (1 - tail_fraction)):]
    for i in range(len(tail)):
        for j in range(i + 1, len(tail)):
            if abs(tail[i] - tail[j]) >= tol:
                return False
    return True

def is_monotonic(seq):
    """
    检查序列是单调递增还是单调递减。

    参数：
        seq (float 列表)：数字序列。

    返回：
        tuple：(is_increasing, is_decreasing) 布尔值元组。
    """
    increasing = all(seq[i] <= seq[i + 1] for i in range(len(seq) - 1))
    decreasing = all(seq[i] >= seq[i + 1] for i in range(len(seq) - 1))
    return increasing, decreasing

def compute_limsup_liminf(seq):
    """
    计算有限序列的上极限和下极限。
    对于序列 {a_n}，上极限近似为：
        limsup = min_{n} ( sup{a_k : k >= n} )
    下极限近似为：
        liminf = max_{n} ( inf{a_k : k >= n} )。

    参数：
        seq (float 列表)：数字序列。

    返回：
        (float, float)：序列的 (limsup, liminf)。
    """
    n = len(seq)
    sup_values = []
    inf_values = []
    for i in range(n):
        tail = seq[i:]
        sup_values.append(max(tail))
        inf_values.append(min(tail))
    limsup = min(sup_values)
    liminf = max(inf_values)
    return limsup, liminf

def extract_subsequence(seq, start, step):
    """
    从给定序列中提取一个子序列，从索引 `start` 开始，
    按给定的 `step` 步长提取。

    参数：
        seq (list)：原始序列。
        start (int)：子序列的起始索引。
        step (int)：步长；每隔 step 个元素取一个。

    返回：
        list：提取的子序列。
    """
    return seq[start::step]

def test_sequence_properties(seq, name="Sequence"):
    """
    测试并打印序列的各种属性：
        - 近似极限（通过 epsilon-N 准则）
        - 柯西准则满足情况
        - 单调性（递增/递减）
        - 上极限和下极限
        - 子序列行为（如适用）

    参数：
        seq (float 列表)：数字序列。
        name (str)：用于报告的序列名称。
    """
    print("=" * 40)
    print(f"正在分析 {name}：")
    print(f"前 10 项：{seq[:10]}")
    print(f"后 10 项：{seq[-10:]}")

    # 使用尾部平均值近似极限
    approx_lim = approximate_limit(seq)
    print(f"近似极限（最后 10% 的平均值）：\n    -> {approx_lim:.6f}")

    # 使用 epsilon 定义检查收敛性
    convergent, L = check_epsilon_convergence(seq)
    status = "收敛" if convergent else "不收敛"
    print(f"收敛性检查（epsilon 定义）：{status}，\n    -> 近似极限 = {L:.6f}")

    # 检查序列是否满足柯西准则
    cauchy = check_cauchy(seq)
    print("柯西准则检查：",
          "满足柯西准则" if cauchy else "不满足\n    -> 柯西准则")

    # 检查序列的单调性
    inc, dec = is_monotonic(seq)
    if inc:
        print("该序列是单调递增的。")
    elif dec:
        print("该序列是单调递减的。")
    else:
        print("该序列不是单调的。")

    # 计算上极限和下极限
    limsup, liminf = compute_limsup_liminf(seq)
    print(f"上极限 (limsup)：{limsup:.6f}")
    print(f"下极限 (liminf)：{liminf:.6f}")
    print()

def main():
    # 示例 1：收敛序列 a_n = 1/n
    seq_convergent = [1.0 / n for n in range(1, 101)]
    test_sequence_properties(seq_convergent, "收敛序列：1/n")

    # 示例 2：振荡（发散）序列 a_n = (-1)^n
    seq_oscillatory = [(-1)**n for n in range(1, 101)]
    test_sequence_properties(seq_oscillatory, "振荡序列：(-1)^n")

    # 示例 3：单调递增但发散的序列 a_n = n
    seq_monotonic_increasing = [n for n in range(1, 101)]
    test_sequence_properties(seq_monotonic_increasing, "单调递增序列：n")

    # 示例 4：单调递减但发散的序列 a_n = -n
    seq_monotonic_decreasing = [-n for n in range(1, 101)]
    test_sequence_properties(seq_monotonic_decreasing, "单调递减序列：-n")

    # 示例 5：从振荡序列中提取子序列。
    # 从振荡序列中提取偶数索引的子序列。
    subseq_even = extract_subsequence(seq_oscillatory, start=0, step=2)
    print("子序列分析：振荡序列的偶数索引项")
    test_sequence_properties(subseq_even, "(-1)^n 的偶数索引子序列")

if __name__ == "__main__":
    main()
```

## 第 44 章

## 级数与收敛性检验简介

### 无穷级数：定义与记号

令 $\{a_n\}_{n=1}^{\infty}$ 表示一个实数或复数序列。无穷级数写作如下形式

$$\sum_{n=1}^{\infty} a_n = a_1 + a_2 + a_3 + \cdots,$$

并被理解为部分和序列的极限

$$S_N = \sum_{n=1}^{N} a_n.$$

如果存在一个有限数 $S$ 使得

$$\lim_{N \to \infty} S_N = S,$$

则称该级数收敛。否则，该级数被归类为发散。这种表述构成了分析学的基础，因为它将焦点转移到了部分和的行为上。

### 无穷级数的收敛与发散

研究无穷级数的一个核心任务是确定部分和序列 $\{S_N\}$ 是否趋近于一个有限极限。收敛性由以下条件形式化定义：对于每个 $\varepsilon > 0$，存在一个正整数 $N_0$，使得对于所有整数 $M, N \ge N_0$，不等式

$$\left| \sum_{n=1}^M a_n - \sum_{n=1}^N a_n \right| < \varepsilon$$

成立。等价地，$\{S_N\}$ 的收敛性由其柯西性质保证，这是实数（或复数）完备性的一个推论。相比之下，发散可能源于部分和无界增长，或表现出振荡行为，从而排除了极限的存在。

### 绝对收敛与条件收敛

通过区分绝对收敛和条件收敛，可以细化收敛的概念。无穷级数

$$\sum_{n=1}^\infty a_n$$

如果绝对值级数

$$\sum_{n=1}^\infty |a_n|$$

也收敛，则称其绝对收敛。绝对收敛是比收敛本身更强的条件，因为它保证了项的任何重排都不会改变和。在级数收敛但绝对值级数发散的情况下，原级数被称为条件收敛。这种区分在级数的理论处理中起着至关重要的作用，尤其是在处理项的重排以及符号变化与大小之间的相互作用等问题时。

## 比较判别法

比较判别法通过将给定级数与另一个已知行为的级数相关联，为判定收敛或发散提供了强有力的工具。在直接比较判别法中，假设 $\{a_n\}$ 和 $\{b_n\}$ 是非负项序列，使得对于所有大于某个固定指标的 $n$，有

$$0 \le a_n \le b_n$$

如果级数

$$\sum_{n=1}^{\infty} b_n$$

收敛，那么可以推出

$$\sum_{n=1}^{\infty} a_n$$

也必然收敛。反之，如果 $\sum_{n=1}^{\infty} a_n$ 发散，且对于足够大的 $n$ 有 $a_n \ge b_n \ge 0$，那么 $\sum_{n=1}^{\infty} b_n$ 也发散。

这种方法的一个扩展，称为极限比较判别法，涉及计算

$$\lim_{n \to \infty} \frac{a_n}{b_n} = L.$$

如果 $L$ 存在且是一个正有限数，那么级数 $\sum_{n=1}^{\infty} a_n$ 和 $\sum_{n=1}^{\infty} b_n$ 要么都收敛，要么都发散。当级数的项与某个基准级数的项渐近可比时，此判别法特别有用。

## 比值判别法与根值判别法

对于项涉及阶乘、指数函数或其他快速变化函数的级数，比值判别法和根值判别法为收敛性提供了决定性的判据。比值判别法考虑极限

$$\rho = \lim_{n \to \infty} \left| \frac{a_{n+1}}{a_n} \right|.$$

如果 $\rho < 1$，则级数绝对收敛；如果 $\rho > 1$，则级数发散；如果 $\rho = 1$，则判别法失效。

类似地，根值判别法考察量

$$\lambda = \lim_{n \to \infty} \sqrt[n]{|a_n|}.$$

其结论与比值判别法一致：当 $\lambda < 1$ 时绝对收敛，当 $\lambda > 1$ 时发散，如果 $\lambda = 1$ 则无法得出明确结论。这两种判别法都依赖于序列的渐近行为，并为处理复杂级数的收敛性提供了一个稳健的框架。

## 交错级数与其他收敛判别法

由交错项组成的无穷级数代表了另一类重要的级数。典型的交错级数形式为

$$\sum_{n=1}^{\infty} (-1)^{n-1} b_n,$$

其中 $\{b_n\}$ 是一个非负数序列。交错级数判别法（或莱布尼茨判别法）断言：如果序列 $\{b_n\}$ 单调递减且满足 $\lim_{n \to \infty} b_n = 0$，那么交错级数收敛。此判别法不仅确认了收敛性，还为用有限项近似求和时产生的误差提供了界限。

其他判别法，如积分判别法，用于将级数的收敛性与一个相关的反常积分的收敛性联系起来。如果 $f(x)$ 是对于 $x \geq 1$ 连续、正值且单调递减的函数，且满足 $f(n) = a_n$，那么

$$\int_{1}^{\infty} f(x) \, dx$$

的收敛性意味着级数 $\sum_{n=1}^{\infty} a_n$ 收敛，反之亦然。

这里讨论的各种收敛判别法突显了处理无穷级数可用技术的丰富性。每种判别法都利用了序列 $\{a_n\}$ 的不同性质，而选择合适的判别法则取决于项的渐近行为和结构。这些判别法建立的理论框架对于纯粹数学和应用数学背景都至关重要，为级数分析提供了严格的基础。

## Python 代码片段

```python
import math

# Function to compute the sequence of partial sums
def partial_sums(series):
    """
    Compute the sequence of partial sums for a given series (list of terms).
    That is, for a series a_n, compute S_N = a_1 + a_2 + ... + a_N.
    """
    sums = []
    current_sum = 0.0
    for term in series:
        current_sum += term
        sums.append(current_sum)
    return sums

# Function to check for convergence using the behavior of partial sums.
def check_convergence_by_partial_sums(series, tol=1e-6, min_terms=10):
    """
    Check convergence based on the difference between successive partial sums.
    Returns a tuple (converged, limit_estimate) where 'converged' is True
    if the change between successive sums becomes less than tol over a window.
    """
    sums = partial_sums(series)
    # Look for stabilization after a minimum number of terms.
    for i in range(min_terms, len(sums)):
        if abs(sums[i] - sums[i-1]) < tol:
            # Additional check: ensure stability over the previous few terms.
            if i > 10 and abs(sums[i] - sums[i-5]) < tol:
                return True, sums[i]
    return False, sums[-1]

# Ratio Test: Computes the limit of |a_{n+1}/a_n| approximately.
def ratio_test(series, start_index=10):
    """
    Implements the ratio test by evaluating:
        rho = lim_{n->infty} |a_{n+1}/a_n|.
    Returns the average ratio computed over terms starting from start_index.
    A result < 1 indicates absolute convergence, while > 1 indicates divergence.
    """
    ratios = []
    for i in range(start_index, len(series) - 1):
        if abs(series[i]) > 0:
            ratio = abs(series[i+1]) / abs(series[i])
            ratios.append(ratio)
    if not ratios:
        return None
    return sum(ratios) / len(ratios)

# Root Test: Computes the limit of |a_n|^(1/n) approximately.
def root_test(series, start_index=10):
    """
    Implements the root test by evaluating:
        lambda = lim_{n->infty} |a_n|^{1/n}.
    Returns the average n-th root computed over terms starting from
    start_index.
    A result < 1 indicates absolute convergence, while > 1
    indicates divergence.
    """
    roots = []
    for i in range(start_index, len(series)):
        n = i + 1  # because indexing starts at 0, term index is n = i+1
        roots.append(math.pow(abs(series[i]), 1.0 / n))
    if not roots:
        return None
    return sum(roots) / len(roots)

# Alternating Series Test (Leibniz criterion)
def alternating_series_test(series):
    """
    Checks conditions for the alternating series test:
      1. The sequence is alternating in sign.
      2. The sequence of absolute values is nonincreasing.
      3. The limit of the terms is zero.

    Returns a tuple: (is_alternating, is_nonincreasing, limit_zero)
    """
    # Check that the signs alternate.
    is_alternating = True
    for i in range(1, len(series)):
        if series[i] * series[i - 1] >= 0:
            is_alternating = False
            break

    # Check that the absolute values of the terms are nonincreasing.
    is_nonincreasing = True
    for i in range(1, len(series)):
        if abs(series[i]) > abs(series[i - 1]):
            is_nonincreasing = False
            break

    # Check that the limit of the terms is zero.
    limit_zero = math.isclose(series[-1], 0.0, abs_tol=1e-8)
    return is_alternating, is_nonincreasing, limit_zero

# Trapezoidal Rule: Numerical integration to approximate an
# integral.
def trapezoidal_integration(func, a, b, n_intervals=1000):
    """
    Approximate the integral of a function f(x) from a to b using
    the trapezoidal rule.
    This implements:
        int_a^b f(x) dx ≈ (h/2)[f(a) + 2*sum_{i=1}^{n-1} f(a + i*h) + f(b)]
    where h = (b - a) / n_intervals.
    """
    h = (b - a) / n_intervals
    total = 0.5 * (func(a) + func(b))
    for i in range(1, n_intervals):
        total += func(a + i * h)
    return total * h

# Integral Test: Uses numerical integration to test convergence of a
# corresponding series.
def integral_test(func, a, b, n_intervals=1000):
    """
    Applies the integral test by numerically integrating f(x) from a
    to b.
    For a series with terms a_n = f(n), if int_1^infty f(x) dx converges as b ->
    infinity,
    then the series is likely to be convergent.
    """
    return trapezoidal_integration(func, a, b, n_intervals)

# Demonstration of the tests and algorithms with example series.
if __name__ == '__main__':
    # Example 1: Harmonic Series (divergent)
    harmonic_series = [1.0 / n for n in range(1, 20000)]
    converged_harm, limit_harm = check_convergence_by_partial_sums(harmonic_series)
    print("Harmonic Series Convergence Check:")
    print("  Converged:", converged_harm)
    print("  Partial Sum Estimate:", limit_harm)

    # Example 2: Geometric Series with common ratio 0.5 (absolutely
    # convergent)
    geometric_series = [0.5 ** n for n in range(1, 200)]
    converged_geo, limit_geo = check_convergence_by_partial_sums(geometric_series)
    print("\nGeometric Series Convergence Check:")
    print("  Converged:", converged_geo)
    print("  Partial Sum Estimate:", limit_geo)

    # Ratio Test Results
    ratio_harm = ratio_test(harmonic_series)
    ratio_geo = ratio_test(geometric_series)
    print("\nRatio Test Results:")
    print("  Harmonic Series Ratio:", ratio_harm)
```

print("  几何级数比值:", ratio_geo)

# 根值判别法结果
root_harm = root_test(harmonic_series)
root_geo = root_test(geometric_series)
print("\n根值判别法结果:")
print("  调和级数根值:", root_harm)
print("  几何级数根值:", root_geo)

# 示例 3：交错调和级数（条件收敛）
alt_harmonic = [((-1) ** (n - 1)) / n for n in range(1, 20000)]
alt_conditions = alternating_series_test(alt_harmonic)
converged_alt, limit_alt = \
    check_convergence_by_partial_sums(alt_harmonic)
print("\n交错调和级数测试:")
print("  交错条件 (是否交错, 非递增, 极限为零):", alt_conditions)
print("  收敛性检查:", converged_alt)
print("  部分和估计:", limit_alt)

# 积分判别法：p-级数，其中 f(x) = 1/x^p。
# 当 p > 1 时积分收敛；当 p <= 1 时积分发散。
def f_p(x, p):
    return 1.0 / (x ** p)

p_convergent = 1.5  # p > 1：应收敛
func_p_conv = lambda x: f_p(x, p_convergent)
integral_conv = integral_test(func_p_conv, 1, 10000,
    n_intervals=10000)
print("\n积分判别法测试 p-级数，p =", p_convergent)
print("  近似积分 (1 到 10000):", integral_conv)

p_divergent = 0.9  # p <= 1：应发散
func_p_div = lambda x: f_p(x, p_divergent)
integral_div = integral_test(func_p_div, 1, 10000,
    n_intervals=10000)
print("\n积分判别法测试 p-级数，p =", p_divergent)
print("  近似积分 (1 到 10000):", integral_div)

## 第 45 章

## 比较判别法与极限比较判别法

### 直接比较判别法

设 $\{a_n\}_{n=1}^\infty$ 和 $\{b_n\}_{n=1}^\infty$ 表示非负实数序列。假设存在整数 $N_0 \in \mathbb{N}$，使得

$$0 \le a_n \le b_n \quad \text{对所有 } n \ge N_0.$$

直接比较判别法断言：如果

$$\sum_{n=N_0}^\infty b_n$$

收敛，那么级数

$$\sum_{n=N_0}^\infty a_n$$

也必然收敛。反之，如果

$$\sum_{n=N_0}^\infty a_n$$

发散，那么

$$\sum_{n=N_0}^{\infty} b_n$$

也必然发散。

该判别法的原理基于非负级数的性质。由于部分和

$$S_N^{(a)} = \sum_{n=1}^N a_n \quad \text{和} \quad S_N^{(b)} = \sum_{n=1}^N b_n$$

是单调递增序列，不等式 $a_n \leq b_n$ 对所有 $n \geq N_0$ 成立意味着

$$S_N^{(a)} \leq S_N^{(b)} \quad \text{对所有 } N \geq N_0.$$

因此，$\{S_N^{(b)}\}$ 的有界性被 $\{S_N^{(a)}\}$ 继承，从而确保级数 $\sum_{n=N_0}^{\infty} a_n$ 收敛。在观察到 $\sum_{n=N_0}^{\infty} a_n$ 发散的另一种情况下，$a_n$ 的下界保证了 $\{S_N^{(b)}\}$ 最终会超过任何指定的有限值，从而得出 $\sum_{n=N_0}^{\infty} b_n$ 发散的结论。

### 极限比较判别法

现在考虑序列 $\{a_n\}_{n=1}^{\infty}$ 和 $\{b_n\}_{n=1}^{\infty}$，其中假设对每个 $n \geq 1$，$a_n > 0$ 且 $b_n > 0$。极限比较判别法通过考察极限

$$\lim_{n \to \infty} \frac{a_n}{b_n} = L.$$

来表述。如果极限 $L$ 存在且为有限数，并满足

$$0 < L < \infty,$$

那么级数

$$\sum_{n=1}^{\infty} a_n \quad \text{和} \quad \sum_{n=1}^{\infty} b_n$$

表现出相同的收敛行为；也就是说，要么两个级数都收敛，要么两个级数都发散。

极限比较判别法背后的原理可以通过以下论证来阐明。给定任意 $\epsilon > 0$，极限 $L$ 的存在确保了存在一个整数 $N_1 \in \mathbb{N}$，使得对所有 $n \ge N_1$，

$$\left| \frac{a_n}{b_n} - L \right| < \epsilon.$$

这个不等式可以变形为

$$(L - \epsilon)b_n < a_n < (L + \epsilon)b_n,$$

对所有 $n \ge N_1$ 成立。该不等式表明，除了一个任意接近 $L$ 的乘性常数外，项 $a_n$ 在渐近意义上等价于 $b_n$。将直接比较判别法应用于由 $(L - \epsilon)b_n$ 和 $(L + \epsilon)b_n$ 构成的级数，则证明了 $\sum_{n=1}^\infty a_n$ 的收敛性与 $\sum_{n=1}^\infty b_n$ 的收敛性密不可分。

必须注意的是，如果 $L$ 的值为零或无穷大，极限比较判别法无法对级数的收敛性得出明确结论。该判别法仅在比值的极限严格介于零和无穷大之间时有效，从而确保 $a_n$ 和 $b_n$ 的渐近行为之间存在受控且成比例的关系。

## Python 代码片段

```python
import math

def is_convergent(series_func, N0, max_terms=100000, tol=1e-6):
    """
    启发式测试由 series_func 定义的级数的收敛性。

    参数:
        series_func : 函数
            返回级数第 n 项的函数。
        N0 : int
            级数的起始索引。
        max_terms : int, 可选
            要计算的最大项数（默认为 100000）。
        tol : float, 可选
            检查部分和稳定性的容差（默认为 1e-6）。

    返回:
        tuple (converges, partial_sum)
            converges : bool
                如果部分和稳定（表明收敛），则为 True，否则为 False。
            partial_sum : float
            终止时计算的部分和。
    """
    partial_sum = 0.0
    previous_sum = 0.0
    for n in range(N0, max_terms):
        term = series_func(n)
        partial_sum += term
        # 每 1000 项检查一次稳定性
        if (n - N0) % 1000 == 0:
            if abs(partial_sum - previous_sum) < tol:
                return True, partial_sum
            previous_sum = partial_sum
        # 如果部分和变得非常大，我们假设发散
        if abs(partial_sum) > 1e10:
            return False, partial_sum
    return False, partial_sum

def direct_comparison_test(a_func, b_func, N0, max_terms=100000,
    tol=1e-6):
    """
    对两个非负级数 a(n) 和 b(n) 应用直接比较判别法。

    该判别法假设存在一个索引 N0，使得：
        0 <= a(n) <= b(n)  对所有 n >= N0 成立。
    如果 b(n) 的级数收敛，那么 a(n) 的级数也收敛。
    或者，如果 a(n) 的级数发散，那么 b(n) 的级数也发散。

    参数:
        a_func : 函数
            返回第一个级数第 n 项 a(n) 的函数。
        b_func : 函数
            返回第二个级数第 n 项 b(n) 的函数。
        N0 : int
            假设不等式 a(n) <= b(n) 成立的起始索引。
        max_terms : int, 可选
            用于收敛性测试的最大项数。
        tol : float, 可选
            启发式收敛测试中使用的容差。

    返回:
        str
            包含判别法结论的消息。
    """
    # 验证从 N0 开始的若干项是否满足不等式 a(n) <= b(n)
    check_range = 1000
    for n in range(N0, N0 + check_range):
        if a_func(n) > b_func(n):
            return f"不等式条件 a(n) <= b(n) 在 n = {n} 时失败。"

    # 测试 b(n) 级数的收敛性
    converges_b, sum_b = is_convergent(b_func, N0, max_terms, tol)

    if converges_b:
        message = ("由于 b(n) 的级数收敛（部分和 "
                   f"{:.6f}），"
                   "根据直接比较判别法，a(n) 的级数也收敛。").format(sum_b)
    else:
        message = ("由于 b(n) 的级数发散（部分和增长超出合理范围），"
                   "根据直接比较判别法，a(n) 的级数被判定为发散。")
    return message

def limit_comparison_test(a_func, b_func, N0, sample_n=10000):
    """
    对两个正项级数 a(n) 和 b(n) 应用极限比较判别法。

    该判别法计算由下式定义的极限 L：
        L = lim (n -> 无穷大) (a(n) / b(n))。
    如果 0 < L < 无穷大，则判定两个级数具有相同的收敛行为。

    参数:
        a_func : 函数
            返回第一个级数第 n 项 a(n) 的函数。
        b_func : 函数
            返回第二个级数第 n 项 b(n) 的函数。
        N0 : int
            级数的起始索引（在极限近似中未直接使用，但为保持一致性而保留）。
        sample_n : int, 可选
            用于近似极限的大 n 值（默认为 10000）。

    返回:
        str
            基于近似极限比值的结论消息。
    """
    # 使用大 n 值近似极限比值
```

## 第46章

## 交错级数与比值判别法

## 交错级数

交错级数的特点是其各项的符号依次交替变化。其经典形式可表示为

$$\sum_{n=1}^{\infty} (-1)^{n-1} a_n,$$

其中 $\{a_n\}_{n=1}^{\infty}$ 是一个非负实数序列。等价地，该级数也可写作

$$\sum_{n=1}^{\infty} (-1)^{n} a_n,$$

固定符号的平移不会改变其收敛性的整体效果。这种由交错因子引起的振荡行为，在对应的绝对值级数

$$\sum_{n=1}^{\infty} a_n,$$

发散的情况下，常常有助于建立收敛性。

通常归功于莱布尼茨的交错级数判别法，提供了一个简洁的收敛性判据。具体来说，如果序列 $\{a_n\}_{n=1}^\infty$ 满足

$$a_{n+1} \leq a_n \quad \text{对所有 } n \geq N,$$

其中 $N \in \mathbb{N}$，并且

$$\lim_{n \to \infty} a_n = 0,$$

那么该交错级数收敛。值得注意的是，对此类级数的严格分析表明，用其第 $N$ 项部分和（记为

$$S_N = \sum_{n=1}^N (-1)^{n-1} a_n,$$

）来近似无穷级数和所产生的误差满足不等式

$$|S - S_N| \leq a_{N+1},$$

其中 $S$ 代表整个级数的和。这个余项估计在理论研究和实际近似中都具有相当重要的意义。

条件收敛是交错级数研究中的另一个细微之处。也就是说，虽然级数

$$\sum_{n=1}^\infty (-1)^{n-1} a_n$$

可能收敛，但由其各项绝对值构成的级数

$$\sum_{n=1}^\infty a_n,$$

可能发散。这种在非负项级数中不存在的现象，突显了项的大小与符号交替在控制整体收敛行为方面的微妙相互作用。

## 比值判别法

比值判别法是评估级数收敛性质的一种强有力的方法，尤其适用于那些项包含阶乘、指数因子或其他快速变化函数的级数。考虑如下形式的级数

$$\sum_{n=1}^{\infty} c_n.$$

引入极限

$$L = \lim_{n \to \infty} \left| \frac{c_{n+1}}{c_n} \right|,$$

比值判别法断言以下结论：

- 若 $L < 1$，则级数绝对收敛；
- 若 $L > 1$，则级数发散；
- 若 $L = 1$，则该判别法无法得出结论。

该判别法的基本直觉源于与几何级数的比较，几何级数的收敛性完全由其公比的大小决定。当极限 $L$ 小于1时，每一项的大小都比其前一项足够小，从而迫使部分和趋近于一个有限的极限。

在交错项级数的背景下，应用比值判别法总是涉及项的绝对值。这种方法必然评估的是绝对收敛性。在许多情况下，一个交错级数可能条件收敛，尽管其非交错的绝对对应级数发散。在这种情况下，将比值判别法应用于 $|c_n|$ 会得到极限为1，因此无法提供关于收敛性的决定性信息。

当第 $n$ 项 $c_n$ 以封闭解析形式给出时，比值判别法尤其有效。这种形式通常允许将比值

$$\left| \frac{c_{n+1}}{c_n} \right|$$

简化为一个易于进行标准极限运算的表达式。一个典型的例子出现在涉及阶乘表达式的级数中，阶乘的自然递归结构确保了该比值简化为 $n$ 的有理函数。随后对极限 $L$ 的评估利用了实分析中的标准技术，由此得出的关于收敛性的结论既清晰又稳健。

总而言之，比值判别法通过提供一种分析更广泛类别级数的方法，补充了交错级数判别法，从而丰富了无穷级数研究中可用的技术手段。

## Python 代码片段

```python
import math

def alternating_series_test(term_function, tol=1e-8, max_iter=10000):
    """
    使用交错级数判别法计算交错级数的和。

    假设交错级数的形式为：
        S = sum_{n=1}^{\\infty} (-1)^{n-1} * a(n)
    其中 a(n) = term_function(n) 给出一个非负实数序列。

    该算法累积各项，直到误差界（直接由 a(n+1) 给出）小于指定的容差 tol。

    参数：
        term_function: 一个接受整数 n 并返回 a_n 的函数。
        tol: 余项（误差）估计的容差水平。
        max_iter: 最大迭代次数，以避免无限循环。

    返回值：
        S: 计算得到的级数部分和近似值。
        iterations: 近似中使用的项数。
        error_est: 基于 a(n+1) 的最终误差估计。
    """
    S = 0.0
    n = 1
    while n <= max_iter:
        term = term_function(n)
        S += (-1)**(n - 1) * term  # 添加带交替符号的项
        error_est = term_function(n + 1)  # 余项界：|S - S_N| <= a(n+1)
        if error_est < tol:
            break
        n += 1
    return S, n, error_est

def ratio_test(sequence_function, start=5, end=20, step=1):
    """
    估计级数项 c(n) 的极限 L = lim_{n -> \\infty} |c(n+1)/c(n)|。

    比值判别法指出：
        - 若 L < 1，则级数绝对收敛。
        - 若 L > 1，则级数发散。
        - 若 L = 1，则该判别法无法得出结论。

    此函数计算一系列 n 值对应的比值，以展示比值的行为。

    参数：
        sequence_function: 一个接受整数 n 并返回第 n 项 c(n) 的函数。
        start: 评估比值的起始索引 n。
        end: 评估的结束索引 n。
        step: n 的增量步长。

    返回值：
        ns: 使用的 n 值列表。
        ratios: 对应的比值 |c(n+1)/c(n)| 列表。
    """
    ns = []
    ratios = []
    for n in range(start, end, step):
        c_n = sequence_function(n)
        c_next = sequence_function(n + 1)
        # 避免除以零
        if c_n == 0:
            ratio = float('inf')
        else:
            ratio = abs(c_next / c_n)
        ns.append(n)
        ratios.append(ratio)
    return ns, ratios

# -------------------------
# 示例用法：
# -------------------------

# 示例 1：交错调和级数
# 交错调和级数定义为：
# sum_{n=1}^{\\infty} (-1)^(n-1) / n
# 它条件收敛，余项估计为 |S - S_N| <= 1/(N+1)。

def a_n(n):
    """交错调和级数的项函数。"""
    return 1.0 / n

def series_a(n):
    return 1.0 / (n**2 + 1)

def series_b(n):
    return 1.0 / (n**2)

if __name__ == "__main__":
    NO = 1  # 级数的起始索引
    print("直接比较判别法：")
    result_direct = direct_comparison_test(series_a, series_b, NO)
    print(result_direct)

    print("\n极限比较判别法：")
    result_limit = limit_comparison_test(series_a, series_b, NO)
    print(result_limit)
```

## 第47章

## 级数收敛的根值判别法与积分判别法

## 根值判别法

### 1 定义与基本性质

考虑级数

$$\sum_{n=1}^{\infty} c_n,$$

其中每一项 $c_n$ 属于实数或复数。根值判别法通过引入量

$$L = \limsup_{n \to \infty} \sqrt[n]{|c_n|}$$

来考察项序列的渐近行为。当此上极限满足 $L < 1$ 时，级数绝对收敛。反之，若 $L > 1$，则级数发散。在边界情况 $L = 1$ 时，该判别法无法给出确定性结论。

### 2 理论基础

根值判别法的基本原理在于与几何级数进行比较。假设存在常数 $r$，满足 $0 \leq r < 1$，使得对于所有足够大的 $n$，不等式

$$\sqrt[n]{|c_n|} \leq r$$

成立。那么立即可得

$$|c_n| \leq r^n$$

对所有足够大的 $n$ 成立，而几何级数

$$\sum_{n=1}^{\infty} r^n$$

的收敛性保证了原级数的绝对收敛。在 $L$ 的定义中使用上极限，可以处理 $\sqrt[n]{|c_n|}$ 的极限可能不存在的序列，从而为广泛的级数提供了一个稳健的判别准则。当级数的项以涉及阶乘、指数函数或指数-多项式组合的形式表示，使得 $n$ 次根能够简化增长特性的分析时，根值判别法尤其有效。

## 积分判别法

### 1 适用条件

积分判别法适用于其项由函数 $f : [N, \infty) \to \mathbb{R}$ 生成的级数，其中 $N$ 是一个正整数，且满足 $f$ 在区间 $[N, \infty)$ 上连续、非负且单调递减。在这些假设下，可以将级数

$$\sum_{n=N}^{\infty} a_n,$$

其中 $a_n = f(n)$，与广义积分

$$\int_N^{\infty} f(x) \, dx$$

联系起来。该判别法断言，级数的收敛性等价于积分的收敛性。具体来说，如果

$$\int_N^{\infty} f(x) \, dx$$

收敛到一个有限值，那么级数也收敛；如果积分发散，那么级数同样发散。

### 2 分析框架与误差估计

为了阐明求和与积分之间的关系，可以将级数的部分和与由 $f(x)$ 定义的曲线下的面积进行比较。对于每个整数 $n \geq N$，不等式

$$\int_{n+1}^{\infty} f(x) \, dx \leq \sum_{k=n+1}^{\infty} f(k) \leq \int_{n}^{\infty} f(x) \, dx$$

成立，从而将级数的尾部置于两个仅因积分下限有限平移而不同的积分之间。这个双重不等式不仅确立了收敛准则，还为级数用其部分和近似时的余项提供了定量估计。具体来说，如果 $R_n$ 表示求和前 $n$ 项后的误差，那么

$$\int_{n+1}^{\infty} f(x) \, dx \leq R_n \leq \int_{n}^{\infty} f(x) \, dx.$$

此类估计对于评估截断级数所产生的误差至关重要，并为应用渐近分析技术提供了严格的基础。当应用于原函数已知或易于近似的函数时，积分判别法尤为有效，例如 $p$-级数，其中

$$f(x) = \frac{1}{x^p}.$$

在这种情况下，由积分判别法推导出的收敛准则依赖于条件 $p > 1$，这展示了 $f$ 的可积性与级数的可和性之间的精确对应关系。

## Python 代码片段

```python
# 级数收敛的根值判别法与积分判别法的 Python 实现

import math
from math import fabs, pow
import numpy as np
from scipy.integrate import quad

def compute_root_sequence(term_func, n_max):
    """
    计算级数各项绝对值的 n 次根序列。

    参数：
        term_func：一个接受整数 n 并返回级数第 n 项的函数。
        n_max：要考虑的最大 n 值（项数）。

    返回：
        一个列表，包含从 n=1 到 n_max 计算得到的 |c_n|^(1/n) 值。
    """
    roots = []
    for n in range(1, n_max + 1):
        term = term_func(n)
        # 避免对零项计算根；定义 0^(1/n)=0。
        if term == 0:
            roots.append(0)
        else:
            root_value = pow(abs(term), 1.0 / n)
            roots.append(root_value)
    return roots

def estimate_limsup(root_sequence, window_size=50):
    """
    估计序列的上极限 (limsup)。

    参数：
        root_sequence：计算得到的 n 次根值列表。
        window_size：用于估计上极限的末尾元素数量。

    返回：
        序列上极限的估计值。
    """
    if len(root_sequence) < window_size:
        window = root_sequence
    else:
        window = root_sequence[-window_size:]
    return max(window)

def root_test(term_func, n_max=1000, window_size=50, tol=1e-3):
    """
    执行级数收敛的根值判别法。

    该判别法考察量 L = limsup (|c_n|^(1/n))。若 L < 1，则级数绝对收敛；若 L > 1，则发散；若 L = 1（在容差范围内），则判别法无效。

    参数：
        term_func：返回级数第 n 项的函数。
        n_max：进行计算的总项数。
        window_size：用于近似上极限的末尾项数。
        tol：用于判断 L=1 附近不确定区域的容差。

    打印：
        估计的上极限以及关于收敛性的结论。
    """
    roots = compute_root_sequence(term_func, n_max)
    L = estimate_limsup(roots, window_size)
    print("估计的上极限 (L):", L)
    if L < 1 - tol:
        print("根据根值判别法，该级数绝对收敛。")
    elif L > 1 + tol:
        print("根据根值判别法，该级数发散。")
    else:
        print("根值判别法无效（L 约等于 1）。")

def integral_test(f, N):
    """
    应用积分判别法判断级数收敛性。

    函数 f 应在 [N, infinity) 上连续、非负且单调递减。
    该判别法比较广义积分 _N^() f(x) dx 与级数 _{n=N}^ f(n) 的收敛性。它还为用部分和近似级数时的误差（余项）提供了基本界限。

    参数：
        f：一个实变量函数，表示生成项的函数。
        N：级数和积分的起始索引（正整数）。

    打印：
        广义积分的值以及求和有限项后余项的误差界限。
    """
    # 计算从 N 到无穷的积分
    integral_value, integral_error = quad(f, N, float('inf'))
    print("从", N, "到无穷的积分值:", integral_value)

    # 根据积分的数值判断收敛性。
```

```python
S, iterations, error = alternating_series_test(a_n, tol=1e-8)
print("交错调和级数近似：")
print("部分和 S =", S)
print("迭代次数 =", iterations)
print("误差估计 =", error)
```

```python
# 示例 2：对包含阶乘和指数的级数进行比值判别法
# 考虑项 c(n) 定义如下的级数：
#   c(n) = n! / 10^n
# 对于该级数，比值 |c(n+1)/c(n)| 简化为 (n+1)/10。
# 随着 n 增大，如果 (n+1)/10 > 1，则级数发散。
```

```python
def c_n(n):
    """级数 c(n) = n! / 10^n 的项函数。"""
    return math.factorial(n) / (10 ** n)
```

```python
ns, ratios = ratio_test(c_n, start=5, end=20, step=1)
print("\n对级数 c(n) = n! / 10^n 进行比值判别法：")
for n_val, ratio in zip(ns, ratios):
    print(f"n = {n_val}, 比值 = {ratio:.6f}")
```

## 第48章

## 函数的幂级数表示

### 定义与收敛性质

#### 1 幂级数的定义

幂级数是形如

$$\sum_{n=0}^{\infty} a_n(x-c)^n$$

的无穷级数，其中系数 $a_n$ 是给定域中的元素，$c$ 作为级数的中心。级数的收敛性取决于 $x$ 相对于 $c$ 的值，收敛半径 $R$ 由柯西-阿达马公式确定

$$\frac{1}{R} = \limsup_{n \to \infty} \sqrt[n]{|a_n|}.$$

对于所有满足 $|x-c| < R$ 的 $x$，级数绝对收敛并定义一个解析函数；而对于 $|x-c| > R$，级数发散。在 $|x-c| = R$ 的点上的行为需要根据具体情况进行进一步分析。

#### 2 收敛性与解析性

在绝对收敛区间内，幂级数在任何闭子区间上一致收敛，并具有逐项可微和可积的显著性质。因此，由幂级数表示的解析函数在中心邻域内存在唯一的展开式，其系数由以下关系给出

$$a_n = \frac{f^{(n)}(c)}{n!},$$

前提是函数在点 $c$ 处无穷次可微。在紧子集上的一致收敛性确保了可以对级数进行逐项微分和积分等标准运算，从而巩固了函数局部行为与其整体解析结构之间的联系。

### 构造幂级数表示的技术

#### 1 泰勒级数展开

对于在某点附近光滑的函数，泰勒级数展开是构建幂级数表示的主要方法。如果函数 $f$ 在点 $c$ 处解析，则它可以表示为

$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(c)}{n!} (x - c)^n,$$

其收敛区间由 $f$ 在 $c$ 附近的性质决定。该展开式在其收敛半径内包含了函数的所有信息，并在无穷多项的极限下提供了精确表示。该方法依赖于 $f$ 在中心处的导数的存在性，所得级数通常允许进行后续的运算和分析。

#### 2 替代方法与级数操作

一种常见的方法是从已知级数出发，例如几何级数

$$\frac{1}{1-x} = \sum_{n=0}^{\infty} x^n, \quad |x| < 1,$$

然后通过代数变换、代换以及逐项微分或积分来生成新的级数表示。这些运算产生了具有修改后系数和移动中心的新级数，但其基本收敛性质与原始级数密切相关。此类操作不仅简化了广泛函数的级数表示的推导，还加强了级数运算与标准分析程序之间的内在联系。

### 级数表示的优势

#### 1 逐项运算与解析延拓

幂级数表示所提供的结构在分析运算中具有显著优势。在收敛半径内，可以逐项进行微分和积分，从而可以直接推导出复杂函数的导数和反导数。这一性质是解析函数理论的核心，并为研究局部行为提供了强大的工具。逐项运算的能力也促进了解析延拓，因为可以通过考虑重叠的收敛区域将级数扩展到更大的定义域，从而为研究最初由局部数据定义的函数的整体性质提供了一条途径。

#### 2 近似与计算效率

幂级数表示提供了一种高效机制，可以高精度地近似函数。在有限项后截断级数可得到多项式近似，其误差可以使用泰勒定理导出的余项估计进行定量界定。这一特性在数值分析中尤其有价值，因为函数值的计算或积分的评估可以在可控精度下完成。此外，幂级数的代数简单性使得通过将问题简化为对级数系数的运算来解决复杂的函数方程成为可能。通过这种方式，幂级数在抽象分析理论与实际计算应用之间架起了桥梁，既提供了对函数行为的洞察，又简化了在各种不同背景下的计算。

## Python 代码片段

```python
# 导入必要的模块
import sympy as sp
import numpy as np
import math

# 定义变量的符号
x = sp.symbols('x')

def taylor_series_coefficients(f, c, num_terms):
    """
    计算给定函数 f 关于中心 c 的泰勒级数系数。
    系数 a_n 由下式给出：
        a_n = f^(n)(c) / n!
    其中 f^(n)(c) 是 f 在 c 处的 n 阶导数。

    参数：
        f         : 表示函数 f(x) 的 sympy 表达式
        c         : 展开的中心（常数）
        num_terms : 要计算的项数

    返回：
        系数列表 [a_0, a_1, ..., a_{num_terms-1}]
    """
    coeffs = []
    for n in range(num_terms):
        # 计算 f 的 n 阶导数
        f_n = sp.diff(f, x, n)
        # 在 x = c 处求导数值
        f_n_at_c = f_n.subs(x, c)
        # 使用阶乘计算系数
        a_n = f_n_at_c / math.factorial(n)
        coeffs.append(sp.N(a_n))  # 如果可能，转换为数值近似
    return coeffs

def evaluate_series(coeffs, x_val, c):
    """
    在给定的 x 值处计算幂级数 sum_{n=0}^{N-1} a_n*(x - c)^n。

    参数：
        coeffs : 系数 a_n 的列表
        x_val  : 计算级数的 x 值
        c      : 级数的中心

    返回：
        截断级数在 x_val 处的数值。
    """
    sum_val = 0
    for n, a_n in enumerate(coeffs):
        sum_val += a_n * ((x_val - c)**n)
    return sum_val

def approximate_radius_of_convergence(coeffs):
    """
    使用柯西-阿达马公式近似计算幂级数的收敛半径：
        1/R = limsup_{n->infty} (|a_n|)^(1/n)
    对于有限系数列表，我们使用计算出的系数中观察到的最大 n 次根来近似 limsup。

    参数：
        coeffs : 系数 a_n 的列表

    返回：
        近似的收敛半径 R。
    """
    roots = []
    for n, a_n in enumerate(coeffs):
        if n == 0:
            continue  # 跳过第零项
        a_val = abs(a_n)
        if a_val == 0:
            continue  # 如果任何系数为 0，则避免除以零
        roots.append(a_val**(1.0/n))
    if len(roots) == 0:
        return sp.oo  # 如果高阶系数消失，则对所有 x 收敛
    limsup = max(roots)
    if limsup == 0:
        return sp.oo
    else:
        return 1.0 / limsup

# 示例 1：exp(x) 关于 x = 0 的泰勒级数
f_exp = sp.exp(x)
center = 0
```

```python
# 一个非常大的值或被识别为无穷大的值意味着发散。
if math.isinf(integral_value) or integral_value > 1e6:
    print("积分发散，因此根据积分判别法，级数发散。")
else:
    print("积分收敛，因此根据积分判别法，级数收敛。")

# 使用以下公式估计余项（误差界限）：
# ∫_{n+1}^{∞} f(x) dx ≤ R_n ≤ ∫_{n}^{∞} f(x) dx。
n_tail = N + 10  # 用于说明余项估计的示例索引。
R_lower, _ = quad(f, n_tail + 1, float('inf'))
R_upper, _ = quad(f, n_tail, float('inf'))
print("求和到 n =", n_tail 项后的估计误差（余项）界限")
print("余项下界：", R_lower)
print("余项上界：", R_upper)

# 用于演示目的的示例实现
if __name__ == "__main__":
    # 示例 1：对公比为 1/3 的几何级数进行根值判别法
    print("示例 1：对几何级数 a_n = (1/3)^n 进行根值判别法")
    def geo_series(n):
        return (1/3) ** n
    root_test(geo_series, n_max=1000, window_size=50)

    print("\n示例 2：对级数 a_n = 1/n!（快速收敛级数）进行根值判别法")
    def factorial_series(n):
        return 1 / math.factorial(n)
    root_test(factorial_series, n_max=100, window_size=20)

    # 示例 3：对 p = 2 的 p-级数（收敛级数）进行积分判别法
    print("\n示例 3：对 p = 2 的 p-级数 a_n = 1/n^2 进行积分判别法")
    def f_p2(x):
        return 1 / (x ** 2)
    integral_test(f_p2, 1)

    # 示例 4：对 p = 1 的 p-级数（发散的调和级数）进行积分判别法
    print("\n示例 4：对 p = 1 的 p-级数 a_n = 1/n 进行积分判别法")
    def f_p1(x):
        return 1 / x
    integral_test(f_p1, 1)
```

num_terms = 10  # 泰勒级数近似中包含的项数
coeffs_exp = taylor_series_coefficients(f_exp, center, num_terms)

print("exp(x) 在 x = 0 处的泰勒级数系数：")
print(coeffs_exp)

# 在 x = 1 处评估 exp(x) 的级数近似值
x_val = 1
approx_value = evaluate_series(coeffs_exp, x_val, center)
true_value = sp.N(sp.exp(x))
print("\n使用 {} 项泰勒级数近似的 exp(1) 值：{}".format(num_terms, approx_value))
print("exp(1) 的真实值：", true_value)

# 近似计算 exp(x) 级数的收敛半径
R_exp = approximate_radius_of_convergence(coeffs_exp)
print("\nexp(x) 泰勒级数的近似收敛半径：", R_exp)

# 示例 2：1/(1-x) 的几何级数
# 几何级数的系数是已知的：对所有 n（当 |x| < 1 时），a_n = 1。
def geometric_series_sum(x_val, num_terms):
    """
    计算几何级数的和：
        1/(1-x) = sum_{n=0}^{num_terms-1} x^n,  当 |x| < 1 时。

    参数：
        x_val     : 计算级数时的 x 值
        num_terms : 级数中的项数

    返回：
        几何级数的部分和。
    """
    s = sum([x_val**n for n in range(num_terms)])
    return s

x_val_geom = 0.5
approx_geom = geometric_series_sum(x_val_geom, 10)
true_geom = 1/(1-x_val_geom)
print("\n在 x = {} 处，使用 10 项几何级数近似的 1/(1 - x) 值：{}".format(x_val_geom, approx_geom))
print("1/(1 - x) 的真实值：", true_geom)

# 演示逐项微分：
# 对于在 0 处展开的 sin(x) 泰勒级数，逐项微分可得到 cos(x)。
f_sin = sp.sin(x)
coeffs_sin = taylor_series_coefficients(f_sin, 0, num_terms)

def differentiate_series(coeffs):
    """
    逐项微分一个幂级数。
    如果 f(x) = sum_{n=0}^{N-1} a_n * x^n，那么其导数由下式给出：
        f'(x) = sum_{n=1}^{N-1} n * a_n * x^(n-1)

    参数：
        coeffs : f(x) 的系数 a_n 的列表

    返回：
        导数级数的系数列表。
    """
    derived_coeffs = []
    for n in range(1, len(coeffs)):
        derived_coeffs.append(n * coeffs[n])
    return derived_coeffs

coeffs_cos_from_series = differentiate_series(coeffs_sin)
# 在 x = 0.5 处评估导出的级数（cos(x) 的近似值）
x_val_diff = 0.5
approx_cos = evaluate_series(coeffs_cos_from_series, x_val_diff, 0)
true_cos = sp.N(sp.cos(x_val_diff))
print("\n通过对 sin(x) 泰勒级数逐项微分近似的 cos(0.5) 值：")
print("近似的 cos(0.5)：", approx_cos)
print("cos(0.5) 的真实值：", true_cos)

# 演示逐项积分：
# 对 1/(1-x) 的幂级数逐项积分，以近似其原函数。
def integrate_series(coeffs):
    """
    逐项积分一个幂级数。
    如果 f(x) = sum_{n=0}^{N-1} a_n*x^n，那么一个原函数由下式给出：
        F(x) = C + sum_{n=0}^{N-1} (a_n/(n+1)) * x^(n+1)
    这里，我们取积分常数 C = 0。

    返回：
        一个新的系数列表，常数项作为第一个元素。
    """
    integrated_coeffs = [0]  # C = 0
    for n, a in enumerate(coeffs):
        integrated_coeffs.append(a / (n+1))
    return integrated_coeffs

# 使用几何级数的系数（全为 1）
coeffs_geom = [1] * num_terms
integrated_geom_coeffs = integrate_series(coeffs_geom)
# 这个积分后的级数近似于 -ln(1-x)
x_val_int = 0.3
approx_integral = evaluate_series(integrated_geom_coeffs, x_val_int, 0)
true_integral = -sp.log(1 - x_val_int)
print("\n在 x = {} 处，使用 10 项近似的 1/(1-x) 的积分（即 -ln(1-x)）值：{}".format(x_val_int, approx_integral))
print("-ln(1-x) 的真实值：", sp.N(true_integral))

## 第 49 章

## 确定幂级数的收敛区间

### 预备知识与基本定义

考虑一个形如以下形式的幂级数

$$\sum_{n=0}^{\infty} a_n(x-c)^n,$$

其中序列 $\{a_n\}_{n=0}^{\infty}$ 由定义在某个域上的系数组成，$c$ 表示展开的中心。该级数的收敛性质与收敛半径的概念密切相关，收敛半径记为 $R$。这个关键值由以下公式确定

$$\frac{1}{R} = \limsup_{n\to\infty} \sqrt[n]{|a_n|},$$

该公式概括了系数序列的渐近行为。对于每个满足 $|x-c| < R$ 的 $x$，级数绝对收敛；对于 $|x-c| > R$，级数必然发散。在边界点 $|x-c| = R$ 处的情况需要更精细的收敛性检验，以将其行为分类为条件收敛或发散。

### 计算收敛半径的技巧

有多种分析技巧可用于确定收敛半径。实践中常用的两种主要方法是根值判别法和比值判别法。

#### 1 根值判别法的应用

根值判别法通过上极限与收敛半径的定义自然地联系在一起。定义

$$L = \limsup_{n \to \infty} \sqrt[n]{|a_n|}.$$

那么收敛半径由下式给出

$$R = \frac{1}{L},$$

按照惯例，如果 $L = 0$，则 $R = \infty$；如果 $L = \infty$，则 $R = 0$。当系数 $\{a_n\}$ 的行为允许显式计算其 $n$ 次根时，此方法特别有效。

#### 2 比值判别法的运用

在极限

$$\lim_{n \to \infty} \left| \frac{a_{n+1}}{a_n} \right|$$

存在的情况下，比值判别法为确定收敛半径提供了另一种途径。在这种情况下，半径由下式获得

$$R = \lim_{n \to \infty} \left| \frac{a_n}{a_{n+1}} \right|,$$

假设该极限存在且有限。当系数序列涉及阶乘或指数表达式时，这种方法通常具有优势，因为这些项往往能简化极限的计算。

### 确定收敛区间

确定了收敛半径 $R$ 之后，下一步是建立收敛区间本身。由下式定义的开区间

$\{x \in \mathbb{R} : |x - c| < R\}$

是幂级数绝对收敛的定义域。然而，在端点 $|x - c| = R$ 处的收敛性质不能直接从收敛半径推断出来。每个端点必须使用适当的收敛性检验独立地进行检查。

在这些边界点处，幂级数呈现为

$\sum_{n=0}^{\infty} a_n(x - c)^n$，其中 $|x - c| = R$。

每种情况下的收敛性质可以通过交错级数判别法、比较判别法或阿贝尔判别法等检验来研究，具体取决于级数的特定结构。此类分析决定了级数在端点处是条件收敛还是完全发散。因此，如果能够建立条件收敛，端点可以包含在收敛区间内；如果检测到发散，则端点可能被排除在外。

本文所述的技巧为确定幂级数的收敛半径和完整收敛区间提供了一个全面的框架。对这些收敛性质的严格分析为后续研究由这些级数表示的解析函数奠定了基础。

## Python 代码片段

```python
import math

def compute_limsup(seq):
    """
    计算有限序列的上极限（limsup）。
    对于有限列表的实际用途，我们返回最大值。
    """
    if not seq:
        return None
    return max(seq)

def radius_via_root_test(coeffs):
    """
    使用根值判别法计算收敛半径。
    对于幂级数 a_n (x - c)^n，半径 R 满足：
        1/R = limsup (|a_n|^(1/n)) 当 n -> 无穷大时。
    如果计算出的 limsup L 为 0，则 R 被解释为无穷大。
    """
    if len(coeffs) < 2:
        return None
    nth_roots = []
    for n in range(1, len(coeffs)):
        # 通过取绝对值来避免负系数或零系数的问题。
        current = coeffs[n]
        nth_root = abs(current)**(1/n)
        nth_roots.append(nth_root)
    # 通过取计算出的 n 次根的最大值来近似 limsup。
    L = compute_limsup(nth_roots)
    if abs(L) < 1e-12:
        return float('inf')
    return 1 / L

def radius_via_ratio_test(coeffs):
    """
    使用比值判别法计算收敛半径。
    如果极限 L = lim |a_(n+1)/a_n| 存在，那么
        R = 1 / L。
    对于有限的系数集，我们通过平均序列尾部的连续项比值来近似 L。
    """
    ratios = []
    for n in range(len(coeffs) - 1):
        if abs(coeffs[n]) > 1e-12:
            ratio = abs(coeffs[n+1]) / abs(coeffs[n])
            ratios.append(ratio)
    if not ratios:
        return None
    # 使用最后几个比值（尾部）的平均值作为极限的近似值。
    tail_length = min(5, len(ratios))
    L_approx = sum(ratios[-tail_length:]) / tail_length
    if abs(L_approx) < 1e-12:
        return float('inf')
    return 1 / L_approx

def series_sum(coeffs, x, center=0, num_terms=50):
    """
    计算幂级数的部分和：
```

## 第50章

## 泰勒级数与麦克劳林级数

## 泰勒级数的推导

考虑一个在包含点 $a \in \mathbb{R}$ 的区间上解析的函数 $f$。假设该函数在 $a$ 的邻域内无穷次可微。泰勒定理断言，对于每个正整数 $N$，函数 $f(x)$ 在 $a$ 附近可以表示为

$$f(x) = \sum_{n=0}^{N} \frac{f^{(n)}(a)}{n!} (x - a)^n + R_N(x),$$

其中 $f^{(n)}(a)$ 表示 $f$ 在 $a$ 处的 $n$ 阶导数，$R_N(x)$ 是余项。其拉格朗日形式为

$$R_N(x) = \frac{f^{(N+1)}(\xi)}{(N+1)!} (x - a)^{N+1}$$

其中 $\xi$ 是 $a$ 和 $x$ 之间的某个值。这种表示阐明了截断级数后 $N$ 项所产生的误差如何依赖于 $(N + 1)$ 阶导数、阶乘项以及偏差 $(x - a)$ 的 $(N + 1)$ 次幂。该推导基于中值定理的迭代应用，并支撑了多项式逼近 $f$ 的收敛行为。

## 麦克劳林级数：零点处的特例

当展开中心选择为 $a = 0$ 时，泰勒级数特化为所谓的麦克劳林级数。此时，展开形式为

$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!} x^n.$$

当函数及其所有导数在原点处易于表达时，麦克劳林级数尤其有用。经典例子包括指数函数，其展开式为

$$e^x = \sum_{n=0}^{\infty} \frac{x^n}{n!},$$

以及正弦和余弦等三角函数，它们的级数展开提供了对所有 $x \in \mathbb{R}$ 都有效的优雅表示。这种表述不仅简化了计算，还清晰地描绘了函数在 0 附近邻域的行为，级数中的每一项都贡献了逐渐精细的修正。

## 误差分析与余项

泰勒级数框架的一个关键组成部分是估计截断级数时产生的误差。余项

$$R_N(x) = \frac{f^{(N+1)}(\xi)}{(N+1)!} (x - a)^{N+1},$$

概括了 $f(x)$ 的精确值与 $N$ 次泰勒多项式所提供的近似值之间的差异。在许多应用中，特别是当 $f^{(N+1)}(x)$ 在相关区间上可以被常数 $M$ 界定时，形如

$$|R_N(x)| \leq \frac{M}{(N+1)!} |x - a|^{N+1}$$

的不等式提供了误差的明确界限。当 $N \to \infty$ 时余项趋于零，这保证了泰勒级数收敛到实际函数值。此外，理解余项的行为对于在实际计算中估计达到所需精度所需的项数至关重要。

## 在局部函数逼近中的应用

泰勒级数和麦克劳林级数是用多项式局部逼近解析函数的强大方法。表达式

$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!} (x-a)^n$$

提供了一个在 $a$ 邻域内逼近 $f(x)$ 行为的多项式。在许多情况下，特别是当直接计算 $f(x)$ 具有挑战性时，这些级数使得可以用一个性质易于理解的多项式来替代可能复杂的函数。局部逼近在极限分析、积分计算和微分方程求解中非常有用。通过将级数截断为有限项，可以得到一个泰勒多项式，其精度由余项量化，从而便于在数值应用中进行误差估计。通过导数局部表示函数的能力概括了解析行为的本质，提供了微分性质与代数表示之间的桥梁，并为数学分析中的理论和应用研究开辟了途径。

## Python 代码片段

```python
# 实现泰勒级数和麦克劳林级数的综合 Python 示例，
# 包括泰勒多项式的推导、使用拉格朗日余项进行误差估计，
# 以及局部函数逼近的可视化。

import math
import numpy as np
import matplotlib.pyplot as plt
import sympy as sp

# 定义用于符号计算的符号
x = sp.symbols('x')

def taylor_series(f_expr, a, order):
    """
    计算给定函数 f_expr 关于点 'a' 的泰勒级数展开，
    直到指定的 'order'。函数 f_expr 应该是一个 sympy 表达式。

    参数:
        f_expr : 表示函数 f(x) 的 sympy 表达式
        a      : 展开中心 (浮点数)
        order  : 多项式的最高次数 (整数)

    返回:
        series_expr : 泰勒多项式的 sympy 表达式
    """
    series_expr = 0
    for n in range(order + 1):
        # 计算 f_expr 的 n 阶导数
        f_deriv = sp.diff(f_expr, x, n)
        # 在 x = a 处计算 n 阶导数的值
        f_deriv_at_a = f_deriv.subs(x, a)
        # 构造第 n 项: f^(n)(a)/n! * (x - a)^n
        term = f_deriv_at_a / sp.factorial(n) * (x - a)**n
        series_expr += term
    series_expr = sp.simplify(series_expr)
    return series_expr

def remainder_estimate(M, order, x_val, a):
    """
    基于拉格朗日形式的余项，估计泰勒多项式逼近中的误差（余项）。

    界限由下式给出:
        |R_N(x)| <= M/(order+1)! * |x - a|^(order+1)
    其中 M 是 |f^(order+1)()| 在 a 和 x 之间区间上的上界。

    参数:
        M      : (order+1) 阶导数绝对值的上界
        order  : 泰勒多项式的次数 (整数)
        x_val  : 被逼近的函数点 (浮点数)
        a      : 展开中心 (浮点数)

    返回:
        error_bound : 逼近的估计绝对误差 (浮点数)
    """
```

```python
def series_sum(coeffs, x, center=0, num_terms=None):
    """
    S(x) = [n=0]^(num_terms-1) a_n * (x - center)^n
    此函数可用于在给定 x 处近似级数的和。
    """
    total = 0.0
    for n in range(min(num_terms, len(coeffs))):
        total += coeffs[n] * ((x - center)**n)
    return total

def generate_exponential_series(num_terms):
    """
    生成 e^x 的幂级数表示的系数。
    对于 e^x，系数由 a_n = 1/n! 给出。
    """
    coeffs = []
    for n in range(num_terms):
        coeffs.append(1 / math.factorial(n))
    return coeffs

def generate_geometric_series(num_terms):
    """
    生成 a_n = 1 的几何级数的系数。
    幂级数为 (x - c)^n，其收敛半径 R = 1。
    """
    return [1] * num_terms

def main():
    num_terms = 50

    # 示例 1：指数级数 (e^x)
    exp_coeffs = generate_exponential_series(num_terms)
    print("指数级数 (e^x) 系数:")
    print(exp_coeffs)
    R_root_exp = radius_via_root_test(exp_coeffs)
    R_ratio_exp = radius_via_ratio_test(exp_coeffs)
    print("通过根值判别法得到的收敛半径 (e^x 级数):",
          R_root_exp)
    print("通过比值判别法得到的收敛半径 (e^x 级数):",
          R_ratio_exp)

    # 示例 2：几何级数 (a_n = 1)
    geo_coeffs = generate_geometric_series(num_terms)
    print("\n几何级数系数 (a_n = 1):")
    print(geo_coeffs)
    R_root_geo = radius_via_root_test(geo_coeffs)
    R_ratio_geo = radius_via_ratio_test(geo_coeffs)
    print("通过根值判别法得到的收敛半径 (几何级数):",
          R_root_geo)
    print("通过比值判别法得到的收敛半径 (几何级数):",
          R_ratio_geo)

    # 在特定 x 值处计算几何级数的部分和。
    # 对于中心 c = 0 的几何级数，当 |x| < 1 时收敛。
    center = 0
    x_convergent = 0.5  # 在收敛半径内。
    x_divergent = 1.5   # 在收敛半径外。

    sum_geo_convergent = series_sum(geo_coeffs, x_convergent,
                                    center=center, num_terms=num_terms)
    print("\n在 x =", x_convergent, "处的几何级数和:",
          sum_geo_convergent)

    sum_geo_divergent = series_sum(geo_coeffs, x_divergent,
                                   center=center, num_terms=num_terms)
    print("在 x =", x_divergent, "处的几何级数部分和 (级数发散):",
          sum_geo_divergent)

if __name__ == "__main__":
    main()
```

## 第51章

## 泰勒级数近似的应用

### 通过泰勒级数进行局部近似

设 $f$ 是定义在点 $a \in \mathbb{R}$ 附近区间上的解析函数。其在 $a$ 附近的行为完全由其泰勒级数展开式决定

$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!} (x - a)^n,$$

该展开式将函数表示为多项式项的无穷和。每个系数 $\frac{f^{(n)}(a)}{n!}$ 体现了 $f$ 在 $a$ 点处 $n$ 阶的局部变化率，而 $(x - a)$ 的幂次则捕捉了相对于所选中心的无穷小位移。在实践中，将此无穷级数截断为有限项后，可得到泰勒多项式

$$P_N(x) = \sum_{n=0}^{N} \frac{f^{(n)}(a)}{n!} (x - a)^n,$$

它在 $a$ 的邻域内近似 $f(x)$。级数的快速收敛性通常由分母中阶乘的增长所保证，这种增长常常超过导数 $f^{(n)}(a)$ 的任何增长。这种局部近似提供了一个强大的工具，用于分析非线性函数的行为，将复杂现象简化为对多项式形式的研究。

### 误差估计与收敛性质

泰勒多项式近似的有效性与截断误差的估计密切相关。当使用 $P_N(x)$ 来近似 $f(x)$ 时，其差异由余项 $R_N(x)$ 量化，其拉格朗日形式表示为

$$R_N(x) = \frac{f^{(N+1)}(\xi)}{(N+1)!} (x - a)^{N+1},$$

其中 $\xi$ 是介于 $a$ 和 $x$ 之间的某个值。该表达式精确地度量了忽略高阶项所引起的误差。在许多应用中，人们寻求一个上界，使得

$$|R_N(x)| \leq \frac{M}{(N+1)!} |x - a|^{N+1},$$

其中 $M$ 是 $(N+1)$ 阶导数在相关区间上的绝对值的上界。$(x - a)$ 的大小与分母中阶乘之间的相互作用对于建立收敛条件至关重要。当 $|x - a|$ 足够小，或者 $f^{(N+1)}$ 的大小保持适中时，余项变得可以忽略不计。这种严格的误差分析在确定数值和解析计算中达到指定精度所需的项数时是不可或缺的。

### 在实际问题求解中的应用

泰勒级数近似的应用延伸到各种实际问题中，在这些问题中，复杂函数被更简单的多项式形式所替代。例如，在非线性方程的分析中，原始函数可能难以直接求解，但其泰勒多项式可以更直接地进行操作，以获得近似根或构建快速收敛的迭代方案。多项式结构允许使用代数技术来求解那些原本可能难以处理的方程。

此外，泰勒级数近似是求积和求解微分方程的基础要素，尤其是在没有解析原函数的情况下。通过将函数的级数展开代入积分，可以得到一系列单项式的积分，其中每一个都可以显式计算。同样，在动力系统的研究中，平衡点附近的局部行为是通过泰勒展开的前几项来分析的，其中二次及更高阶分量揭示了函数的稳定性和曲率特性。

在许多物理和工程背景下，模型涉及的函数其精确形式可能很繁琐。通过泰勒级数进行近似不仅简化了函数表达式，还提供了系统在小扰动下行为的定量洞察。从本质上非线性的方程推导线性化模型，是基于在泰勒级数的一阶或二阶项之后进行截断，从而得到一个适用于经典求解技术的线性近似。泰勒级数在捕捉局部行为方面的深刻能力，使其成为应用数学中理论研究和实际计算的基本工具。

## Python 代码片段

```python
# This Python script demonstrates the computation of a Taylor series approximation
# for an analytic function, the estimation of the truncation error using the
# Lagrange remainder, and a graphical comparison between the Taylor polynomial
# and the actual function.
#
# The Taylor series expansion of an analytic function f(x) about a point a is given by:
#   f(x) = sum_{n=0}^{\infty} (f^{(n)}(a)/n!)*(x - a)^n,
# while the Taylor polynomial of degree N is:
#   P_N(x) = sum_{n=0}^{N} (f^{(n)}(a)/n!)*(x - a)^n.
# The remainder (error) in the Lagrange form is:
#   R_N(x) = (f^{(N+1)}(\xi)/(N+1)!)*(x - a)^{N+1}
# for some \xi between a and x. An upper bound for the error can be given by:
#   |R_N(x)| \le (M/(N+1)!)*|x - a|^{N+1},
# where M is an upper bound for |f^{(N+1)}| over the interval of interest.
#
# In this example, we use f(x) = exp(x) as a representative function since

import math
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

def taylor_series(f, a, order):
    """Compute the Taylor series expansion of f about a up to the given order."""
    return sp.series(f, x, a, order + 1).removeO()

def remainder_estimate(M, order, x_val, a):
    """Estimate the Lagrange remainder bound."""
    error_bound = M / math.factorial(order + 1) * abs(x_val - a)**(order + 1)
    return error_bound

#=============================================
# Example 1: Taylor Series for the Exponential Function (e^x)
# Using Maclaurin series (a = 0) as a special case
#=============================================

# Define the function f(x) = e^x as a sympy expression
f_expr_exp = sp.exp(x)
a_exp = 0        # Center of expansion (Maclaurin series)
order_exp = 10   # Degree of the Taylor polynomial

# Compute the Taylor series expansion for exp(x)
taylor_exp_expr = taylor_series(f_expr_exp, a_exp, order_exp)
print("Taylor series expansion of exp(x) up to order {}:".format(order_exp))
sp.pretty_print(taylor_exp_expr)

# Convert sympy expressions to numerical functions for evaluation
f_exp_numeric = sp.lambdify(x, f_expr_exp, 'numpy')
taylor_exp_numeric = sp.lambdify(x, taylor_exp_expr, 'numpy')

# Define x-values for plotting the functions
x_vals = np.linspace(-2, 2, 400)
y_true_exp = f_exp_numeric(x_vals)
y_taylor_exp = taylor_exp_numeric(x_vals)

# Plot true exp(x) and its Taylor series approximation
plt.figure(figsize=(10, 6))
plt.plot(x_vals, y_true_exp, label='exp(x) True', color='blue')
plt.plot(x_vals, y_taylor_exp, label='Taylor Approximation', color='red', linestyle='--')
plt.title('Taylor Series Approximation of exp(x)')
plt.xlabel('x')
plt.ylabel('f(x)')
plt.legend()
plt.grid(True)
plt.show()

# Perform error analysis at a specific point, for instance, x = 0.5.
# For f(x) = exp(x), all derivatives equal exp(x). For x in [0, 0.5]
# the maximum is exp(0.5).
x_point_exp = 0.5
M_exp = math.e**(x_point_exp)  # Upper bound for the (order+1)-th derivative
error_bound_exp = remainder_estimate(M_exp, order_exp, x_point_exp, a_exp)
print("\nEstimated error bound (remainder) for exp(x) at x = {}: {}".format(x_point_exp, error_bound_exp))

#=============================================
# Example 2: Taylor Series for the Sine Function (sin(x))
# Using Maclaurin series (a = 0) as the expansion point
#==================================================

# Define the function f(x) = sin(x) as a sympy expression
f_expr_sin = sp.sin(x)
a_sin = 0        # Center of expansion
order_sin = 7    # Degree of the Taylor polynomial

# Compute the Taylor series expansion for sin(x)
taylor_sin_expr = taylor_series(f_expr_sin, a_sin, order_sin)
print("\nTaylor series expansion of sin(x) up to order {}:".format(order_sin))
sp.pretty_print(taylor_sin_expr)

# Convert sympy expressions to numerical functions for evaluation
f_sin_numeric = sp.lambdify(x, f_expr_sin, 'numpy')
taylor_sin_numeric = sp.lambdify(x, taylor_sin_expr, 'numpy')

# Define x-values for plotting sin(x) and its approximation
x_vals_sin = np.linspace(-np.pi, np.pi, 400)
y_true_sin = f_sin_numeric(x_vals_sin)
y_taylor_sin = taylor_sin_numeric(x_vals_sin)

# Plot true sin(x) and its Taylor series approximation
plt.figure(figsize=(10, 6))
plt.plot(x_vals_sin, y_true_sin, label='sin(x) True', color='green')
plt.plot(x_vals_sin, y_taylor_sin, label='Taylor Approximation', color='orange', linestyle='--')
plt.title('Taylor Series Approximation of sin(x)')
plt.xlabel('x')
plt.ylabel('f(x)')
plt.legend()
plt.grid(True)
plt.show()

# Perform error analysis for sin(x) at x = 0.8.
# For sin(x), the absolute value of any derivative is bounded by 1.
x_point_sin = 0.8
M_sin = 1  # Upper bound for the (order+1)-th derivative of sin(x)
error_bound_sin = remainder_estimate(M_sin, order_sin, x_point_sin, a_sin)
print("\nEstimated error bound (remainder) for sin(x) at x = {}: {}".format(x_point_sin, error_bound_sin))
```

## 第52章

## 参数方程与微积分

## 曲线的参数表示

### 1 定义与记号

设 $I \subset \mathbb{R}$ 为一个区间，且 $x : I \to \mathbb{R}$ 和 $y : I \to \mathbb{R}$ 为连续函数。欧几里得平面中的一条曲线可由以下集合表示：

$$C = \{ (x(t), y(t)) : t \in I \}.$$

这种参数化描述为曲线的表示提供了一个灵活的框架，超越了形如 $y = f(x)$ 的普通函数的局限。特别是，通过参数 $t$ 进行表示，使得对具有垂直切线、自交点或多分支的曲线进行建模成为可能，从而为几何和解析研究提供了一种更通用、更灵活的方法。

### 2 典型示例

参数曲线的一个典型例子是半径为 $r$ 的圆，其参数化表示为：

$$x(t) = r \cos t, \quad y(t) = r \sin t, \quad t \in [0, 2\pi].$$

类似地，椭圆、摆线以及其他在纯数学和应用数学中具有重要意义的曲线，通常以参数形式表达最为自然。选择适当的参数化方法的自由度，对于揭示曲线的内在性质至关重要，而这些性质在试图用 $x$ 和 $y$ 之间的单一函数关系来表达曲线时，可能会变得模糊不清。

## 参数曲线的微分

### 1 一阶导数的计算

考虑由函数 $x(t)$ 和 $y(t)$ 给出的参数曲线，它们在区间 $I$ 上均具有连续导数。$y$ 关于 $x$ 的导数，记为 $\frac{dy}{dx}$，是通过中间变量 $t$ 应用链式法则得到的。具体来说，如果对于 $t \in I$ 有 $x'(t) \neq 0$，则

$$\frac{dy}{dx} = \frac{dy/dt}{dx/dt}.$$

这个表达式概括了 $y$ 相对于 $x$ 的瞬时变化率，并且在导数 $dx/dt$ 保持非零的任何地方都有效。该公式为研究曲线的局部行为提供了一条便捷途径，尤其是在坐标函数在经典意义上不可逆的情况下。

### 2 二阶导数的计算

参数曲线的曲率和微妙的几何特征通过二阶导数 $\frac{d^2y}{dx^2}$ 得到进一步阐明。将 $\frac{dy}{dx}$ 对 $t$ 求导，然后除以 $dx/dt$，可得表达式：

$$\frac{d^2y}{dx^2} = \frac{d}{dx}\left(\frac{dy}{dx}\right) = \frac{\frac{d}{dt}\left(\frac{dy}{dx}\right)}{dx/dt}.$$

这个公式对于分析曲率和拐点至关重要，它提供了曲线在给定点处凹凸性的度量。一阶导数和二阶导数之间的相互作用，为详细分析参数曲线的局部和全局行为奠定了基础。

## 参数微积分中的积分技术

### 1 弧长计算

对于由在区间 $[t_1, t_2]$ 上连续可微的函数 $x(t)$ 和 $y(t)$ 定义的参数曲线，弧长 $L$ 是通过沿曲线对无穷小的欧几里得距离求和来确定的。形式上，长度由下式给出：

$$L = \int_{t_1}^{t_2} \sqrt{(x'(t))^2 + (y'(t))^2} \, dt.$$

这个公式是通过对微分位移向量 $(x'(t) \, dt, y'(t) \, dt)$ 应用勾股定理推导出来的，并且只要根号内的表达式保持有定义就有效。因此，弧长积分提供了一个严格的度量，用于计算曲线在对应于 $t_1$ 和 $t_2$ 的端点之间所经过的距离。

### 2 参数曲线的面积计算

在许多情况下，计算参数曲线所围成的面积，或者曲线与某一坐标轴之间的面积，是很有意义的。当主要关注垂直位移时，曲线与 $x$ 轴所围成的面积 $A$ 可以表示为：

$$A = \int_{t_1}^{t_2} y(t) \, x'(t) \, dt,$$

前提是所涉及的函数满足必要的正则性和方向性条件。这个公式推广了图形下方面积的标准积分技术，适应了参数表示中可能出现的 $x$ 和 $y$ 之间更复杂的关系。通过适当的调整，可以推导出关于 $y$ 轴计算面积或由多条参数曲线围成区域的类似表达式。

通过这种方式，为参数曲线量身定制的积分方法不仅扩展了传统的微积分技术，而且能够对广泛的几何和物理现象进行全面分析。

## Python 代码片段

```python
import numpy as np
from scipy.integrate import quad
import matplotlib.pyplot as plt

# 参数函数：以半径为 r 的圆为例
def x(t, r=1):
    """圆的 x 坐标函数：x = r * cos(t)"""
    return r * np.cos(t)

def y(t, r=1):
    """圆的 y 坐标函数：y = r * sin(t)"""
    return r * np.sin(t)

# 对 t 的一阶导数
def dx_dt(t, r=1):
    """x(t) 对 t 的导数：dx/dt = -r * sin(t)"""
    return -r * np.sin(t)

def dy_dt(t, r=1):
    """y(t) 对 t 的导数：dy/dt = r * cos(t)"""
    return r * np.cos(t)

# 使用链式法则计算一阶导数 dy/dx
def dy_dx(t, r=1):
    """
    使用以下公式计算 y 对 x 的一阶导数：
    dy/dx = (dy/dt) / (dx/dt)
    """
    denominator = dx_dt(t, r)
    # 为避免除以零，使用 np.where，当分母为零时返回 np.inf。
    return np.where(np.abs(denominator) > 1e-8, dy_dt(t, r) / denominator, np.inf)

# 通过对 dy/dx 关于 t 求导来计算二阶导数 d^2y/dx^2
def d_dy_dx_dt(t, r=1, h=1e-5):
    """
    使用中心差分法对导数 d/dt (dy/dx) 进行数值近似。
    """
    return (dy_dx(t + h, r) - dy_dx(t - h, r)) / (2 * h)

def d2y_dx2(t, r=1):
    """
    使用以下公式计算二阶导数 d^2y/dx^2：
    d^2y/dx^2 = [d/dt(dy/dx)] / (dx/dt)
    """
    denom = dx_dt(t, r)
    deriv = d_dy_dx_dt(t, r)
    # 避免除以零
    return np.where(np.abs(denom) > 1e-8, deriv / denom, np.inf)

# 计算参数曲线在 t1 和 t2 之间的弧长
def arc_length(t1, t2, r=1):
    """
    使用以下公式计算由 x(t) 和 y(t) 定义的曲线的弧长 L：
    L = ∫_t1^t2 sqrt((dx/dt)^2 + (dy/dt)^2) dt
    """
    integrand = lambda t: np.sqrt(dx_dt(t, r)**2 + dy_dt(t, r)**2)
    L, _ = quad(integrand, t1, t2)
    return L

# 计算曲线相对于 x 轴下方的面积
def area_x_axis(t1, t2, r=1):
    """
    计算由参数曲线和 x 轴围成的面积 A：
    A = ∫_t1^t2 y(t) * (dx/dt) dt。
    面积的符号取决于曲线的方向。
    """
    integrand = lambda t: y(t, r) * dx_dt(t, r)
    A, _ = quad(integrand, t1, t2)
    return A

# 主执行部分，演示所有计算
if __name__ == "__main__":
    # 设置圆的半径并定义 t 的区间
    r = 1
    t_start = 0
    t_end = 2 * np.pi
    t_vals = np.linspace(t_start, t_end, 1000)

    # 计算参数函数的值
    x_vals = x(t_vals, r)
    y_vals = y(t_vals, r)

    # 计算 t 区间上的导数（用于潜在分析）
    dy_dx_vals = dy_dx(t_vals, r)
    d2y_dx2_vals = d2y_dx2(t_vals, r)

    # 计算弧长和曲线下方面积（相对于 x 轴）
    L = arc_length(t_start, t_end, r)
    A = area_x_axis(t_start, t_end, r)

    print("参数表示：半径为", r, "的圆")
    print("弧长 L =", L)
    print("曲线下方面积（相对于 x 轴）A =", A)

    # 绘制参数曲线
    plt.figure(figsize=(8, 6))
    plt.plot(x_vals, y_vals, label="参数曲线（圆）")
    plt.xlabel("x")
    plt.ylabel("y")
    plt.title("圆的参数表示")
    plt.legend()
    plt.axis("equal")
    plt.grid(True)
    plt.show()
```

## 第 53 章

## 极坐标与绘图

### 极坐标系

欧几里得平面上的一个点可以通过其到原点的距离以及从固定参考方向测量的角度来表征。在极坐标系中，一个点由有序对 $(r, \theta)$ 表示，其中 $r \ge 0$ 表示从原点出发的径向距离，$\theta$ 表示角位移，通常从正 $x$ 轴开始以弧度测量。极坐标与笛卡尔坐标之间的转换由以下关系式决定

$$x = r \cos \theta \quad \text{且} \quad y = r \sin \theta.$$

由于角坐标的周期性，表示 $(r, \theta)$ 等价于 $(r, \theta+2\pi k)$，其中 $k$ 为任意整数。此外，当允许负径向值时，会出现等价关系

$$(-r, \theta) = (r, \theta + \pi)$$

从而引入了笛卡尔描述中不存在的内在对称性。

### 极坐标曲线的绘图技术

极坐标系中的曲线通常由以下形式的方程描述
$$r = f(\theta),$$
其中 $f$ 是定义在 $\theta$ 指定区间上的实值函数。绘制此类曲线的过程包括在区间内的密集点集上计算函数 $f(\theta)$ 的值，然后通过关系式 $x = r \cos \theta$ 和 $y = r \sin \theta$ 将这些极坐标转换为其笛卡尔对应坐标。这种转换有助于曲线的可视化，揭示其对称性、周期性和自交点的存在等性质。

关注 $f(\theta)$ 的行为，包括其零点、极值点以及 $r$ 取负值的点，对于准确绘制曲线至关重要。$r$ 的负值意味着对应的点位于 $\theta$ 所指示方向的相反方向，这一事实可能需要细分 $\theta$ 的区间以捕捉曲线的完整几何形状。这种绘图方法在玫瑰线、心形线和螺线等曲线的绘制中特别有效，因为极坐标形式提供了比笛卡尔表示更自然、更具揭示性的描述。

### 与笛卡尔表示的比较

极坐标系和笛卡尔坐标系在表示点和曲线的方式上存在显著区别。在笛卡尔坐标系中，每个点由有序对 $(x, y)$ 唯一标识；相比之下，极坐标 $(r, \theta)$ 由于角坐标的周期性，允许同一个点有多种表示。变换
$$x = r \cos \theta \quad \text{且} \quad y = r \sin \theta$$
提供了两个系统之间的局部同构，但它也突出了极坐标表示中固有的冗余性。

极坐标方程通常能揭示在笛卡尔形式中可能被掩盖的对称性和周期性。例如，方程 $r = a \cos(k\theta)$ 或 $r = a \sin(k\theta)$ 直接展现了旋转对称性和周期性重复，从而简化了对其几何性质的分析。相反，当笛卡尔方程被重新表述为极坐标形式时，径向距离的均匀缩放和角周期性的存在等某些特征变得更加清晰。这种比较分析强调了在研究自然具有径向或角度属性的曲线时，利用极坐标的优势，为笛卡尔方法提供了互补的视角。

## Python 代码片段

```python
import numpy as np
import matplotlib.pyplot as plt

# 将极坐标 (r, theta) 转换为笛卡尔坐标 (x, y) 的函数
def polar_to_cartesian(r, theta):
    """
    将极坐标转换为笛卡尔坐标。

    参数：
        r (float 或 np.array): 径向距离。
        theta (float 或 np.array): 以弧度为单位的角坐标。

    返回：
        x, y (float 或 np.array): 笛卡尔坐标。

    使用：
        x = r * cos(theta)
        y = r * sin(theta)
    """
    x = r * np.cos(theta)
    y = r * np.sin(theta)
    return x, y

# 为给定函数 r = f(theta) 生成极坐标曲线数据的函数
def generate_polar_curve(f, theta_start, theta_end, num_points=1000):
    """
    生成 theta、r、x 和 y 数据，以说明由函数 r = f(theta) 定义的极坐标曲线。

    参数：
        f (function): 返回 r 的 theta 函数。
        theta_start (float): 起始角度（以弧度为单位）。
        theta_end (float): 结束角度（以弧度为单位）。
        num_points (int): 要生成的点数。
    """
```

返回值：
    theta, r, x, y：包含角度、径向距离以及对应的笛卡尔 x 和 y 坐标的数组。
"""
theta = np.linspace(theta_start, theta_end, num_points)
r = f(theta)
x, y = polar_to_cartesian(r, theta)
return theta, r, x, y
```

```python
# 示例极坐标函数，用于说明关键公式

def rose_curve(theta, a=2, k=3):
    """
    玫瑰曲线：r = a * cos(k * theta)

    参数：
        theta (float 或 np.array)：以弧度为单位的角度坐标。
        a (float)：振幅（控制花瓣的大小）。
        k (int)：决定花瓣数量；如果 k 是奇数，则有 k 个花瓣，
        如果 k 是偶数，则有 2k 个花瓣。

    返回值：
        r (float 或 np.array)：径向距离。
    """
    return a * np.cos(k * theta)
```

```python
def cardioid(theta):
    """
    心形线：r = 1 + cos(theta)

    表示极坐标系中的一条心形曲线。

    参数：
        theta (float 或 np.array)：以弧度为单位的角度坐标。

    返回值：
        r (float 或 np.array)：径向距离。
    """
    return 1 + np.cos(theta)
```

```python
def archimedean_spiral(theta, b=0.2):
    """
    阿基米德螺线：r = b * theta

    参数：
        theta (float 或 np.array)：以弧度为单位的角度坐标。
        b (float)：控制连续圈之间距离的常数。

    返回值：
        r (float 或 np.array)：径向距离。
    """
    return b * theta
```

```python
# 绘图函数，用于在笛卡尔坐标系和极坐标系中可视化极坐标曲线
def plot_polar_and_cartesian(f, theta_start, theta_end, title):
    """
    在两个子图中绘制由 r = f(theta) 定义的极坐标曲线：
        1. 通过将 (r, theta) 转换为 (x, y)，在笛卡尔坐标系中绘制。
        2. 直接在极坐标系中绘制。

    参数：
        f (function)：给定 theta 计算 r 的函数。
        theta_start (float)：theta 区间的起点（弧度）。
        theta_end (float)：theta 区间的终点（弧度）。
        title (str)：图表的标题。
    """
    # 生成曲线数据
    theta, r, x, y = generate_polar_curve(f, theta_start, theta_end)

    # 创建一个包含两个并排子图的新图形
    plt.figure(figsize=(12, 6))

    # 笛卡尔坐标图
    plt.subplot(1, 2, 1)
    plt.plot(x, y, 'b-', linewidth=2)
    plt.xlabel("x")
    plt.ylabel("y")
    plt.title(title + " (笛卡尔)")
    plt.axis('equal')
    plt.grid(True)

    # 使用 matplotlib 的极坐标投影绘制极坐标图
    ax = plt.subplot(1, 2, 2, projection='polar')
    ax.plot(theta, r, 'r-', linewidth=2)
    ax.set_title(title + " (极坐标)", va='bottom')
    ax.grid(True)

    # 调整布局并显示图表
    plt.tight_layout()
    plt.show()

# 主执行部分：绘制几个说明关键方程的极坐标曲线。
if __name__ == '__main__':
    # 定义典型曲线的 theta 范围（0 到 2*pi），如果需要，螺线使用扩展范围。
    theta_start = 0
    theta_end = 2 * np.pi

    # 图 1：玫瑰曲线 r = 2 * cos(3 * theta)
    plot_polar_and_cartesian(lambda theta: rose_curve(theta, a=2, k=3),
                             theta_start, theta_end,
                             "玫瑰曲线：r = 2*cos(3*theta)")

    # 图 2：心形线 r = 1 + cos(theta)
    plot_polar_and_cartesian(cardioid,
                             theta_start, theta_end,
                             "心形线：r = 1+cos(theta)")

    # 图 3：阿基米德螺线 r = 0.2 * theta；使用扩展的 theta 范围（0 到 4*pi）
    plot_polar_and_cartesian(lambda theta: archimedean_spiral(theta, b=0.2),
                             theta_start, 4 * np.pi,
                             "阿基米德螺线：r = 0.2*theta")

    # 演示极坐标中的等价性：
    # 同一个点可以用不同的角度表示。
    # 对于给定的 r 和 theta，(r, theta) 等价于 (r, theta + 2*pi)
    sample_theta = np.pi / 4  # 45 度
    sample_r = 3
    x1, y1 = polar_to_cartesian(sample_r, sample_theta)
    x2, y2 = polar_to_cartesian(sample_r, sample_theta + 2 * np.pi)

    print("极坐标等价性演示：")
    print("对于 (r, theta) = (3, π/4)：笛卡尔坐标 (x, y) =", (round(x1, 4), round(y1, 4)))
    print("对于 (r, theta + 2π) = (3, π/4 + 2π)：笛卡尔坐标 (x, y) =", (round(x2, 4), round(y2, 4)))
```

## 第 54 章

## 极坐标中的微积分：导数

### 极坐标函数的微分

以极坐标形式表示的曲线由方程给出

$r = f(\theta)$，

其中函数 $f$ 被假定在 $\theta$ 的某个区间上可微。为了研究此类曲线的行为，一种有效的技术是通过标准坐标变换将极坐标表示转换为参数形式

$x = r \cos \theta$ 和 $y = r \sin \theta$。

假设 $r = f(\theta)$ 可微，则函数 $x(\theta)$ 和 $y(\theta)$ 作为可微函数的复合函数也是可微的。对 $\theta$ 求导得到

$\frac{dx}{d\theta} = \frac{dr}{d\theta} \cos \theta - r \sin \theta$

和

$\frac{dy}{d\theta} = \frac{dr}{d\theta} \sin \theta + r \cos \theta$。

这些导数的商提供了笛卡尔坐标系中切线的斜率：

$$\frac{dy}{dx} = \frac{\frac{dy}{d\theta}}{\frac{dx}{d\theta}} = \frac{r' \sin \theta + r \cos \theta}{r' \cos \theta - r \sin \theta}$$

其中 $r'$ 表示 $\frac{dr}{d\theta}$。只要分母 $r' \cos \theta - r \sin \theta$ 不为零，此公式就成立。

### 笛卡尔斜率的计算

导数的表达式

$$\frac{dy}{dx} = \frac{r' \sin \theta + r \cos \theta}{r' \cos \theta - r \sin \theta}$$

概括了曲线径向和角度变化的综合效应。分子 $r' \sin \theta + r \cos \theta$ 和分母 $r' \cos \theta - r \sin \theta$ 源于对 $x$ 和 $y$ 的参数定义应用链式法则。在此背景下，参数 $\theta$ 控制着沿曲线的运动，而导数 $\frac{dy}{dx}$ 表示 $y$ 坐标相对于 $x$ 坐标的瞬时变化率。

值得注意的是，所得斜率可能取有限值、零值，甚至无穷大。如果分母为零而分子不为零，则切线在笛卡尔平面中变为垂直。另一方面，当分子为零而分母不为零时，切线呈水平方向。这两个量之间的相互作用揭示了曲线的关键几何特征，包括拐点或潜在奇点的识别。

### 极坐标导数的解释

在前面章节中计算的导数具有重要的几何解释。其基本公式提供了关于径向函数 $r = f(\theta)$ 和角度参数 $\theta$ 的变化如何影响笛卡尔平面中切线方向的见解。具体来说，项 $r'$ 解释了径向距离的直接变化率，而三角函数因子 $\cos \theta$ 和 $\sin \theta$ 则调节了这种变化在 $x$ 和 $y$ 轴上的投影。

在许多情况下，极坐标表示阐明了当曲线仅用笛卡尔坐标描述时不太明显的内在对称性。因此，导数 $\frac{dy}{dx}$ 不仅作为瞬时斜率的度量，而且作为理解曲线整体几何行为的工具。分子和分母中混合三角函数项的出现，强调了曲线形状的演化同时受到半径大小及其角位移的影响。

此外，$\frac{dy}{dx}$ 的公式揭示了曲线偏离径向线的速率不仅取决于径向函数 $r$ 本身，还取决于 $r$ 及其导数 $r'$ 的组合。这一观察在分析具有振荡或快速变化的径向分量的曲线时尤为重要，因为这两个贡献之间的平衡决定了任何给定点处切线的方向和曲率。

导数表达式的详细结构允许对极坐标曲线的局部和全局性质进行全面检查。因此，计算和解释极坐标导数的技术构成了在更广泛的曲线行为研究和非笛卡尔设置中的微积分的重要组成部分。

## Python 代码片段

```python
import numpy as np
import matplotlib.pyplot as plt
import sympy as sp

# 定义符号变量和极坐标函数。
theta = sp.symbols('theta', real=True)
# 示例极坐标函数：r = 1 + cos(theta) (心形线)
r_expr = 1 + sp.cos(theta)

# 计算导数 dr/dtheta。
r_prime_expr = sp.diff(r_expr, theta)

# 将极坐标函数转换为笛卡尔坐标：
# x = r*cos(theta) 和 y = r*sin(theta)
x_expr = r_expr * sp.cos(theta)
y_expr = r_expr * sp.sin(theta)

# 使用链式法则计算关于 theta 的导数。
```

# dx/dtheta = dr/dtheta * cos(theta) - r * sin(theta)
dx_dtheta_expr = r_prime_expr * sp.cos(theta) - r_expr * sp.sin(theta)
# dy/dtheta = dr/dtheta * sin(theta) + r * cos(theta)
dy_dtheta_expr = r_prime_expr * sp.sin(theta) + r_expr * sp.cos(theta)

# 计算笛卡尔坐标系下切线的斜率：
# dy/dx = (dy/dtheta)/(dx/dtheta) （假设 dx/dtheta != 0）
dy_dx_expr = sp.simplify(dy_dtheta_expr / dx_dtheta_expr)

# 显示 dy/dx 的符号表达式。
print("dy/dx 的符号表达式：")
sp.pprint(dy_dx_expr)

# 将表达式转换为用于数值计算的函数。
f_r         = sp.lambdify(theta, r_expr, 'numpy')
f_r_prime   = sp.lambdify(theta, r_prime_expr, 'numpy')
f_dx_dtheta = sp.lambdify(theta, dx_dtheta_expr, 'numpy')
f_dy_dtheta = sp.lambdify(theta, dy_dtheta_expr, 'numpy')
f_dy_dx     = sp.lambdify(theta, dy_dx_expr, 'numpy')

# 在区间 [0, 2*pi] 上生成数值化的 theta 值。
theta_vals = np.linspace(0, 2 * np.pi, 400)
r_vals     = f_r(theta_vals)
x_vals     = r_vals * np.cos(theta_vals)
y_vals     = r_vals * np.sin(theta_vals)

# 在笛卡尔坐标系中绘制极坐标曲线。
plt.figure(figsize=(8, 6))
plt.plot(x_vals, y_vals, label='极坐标曲线：r = 1 + cos(theta)')
plt.xlabel('x')
plt.ylabel('y')
plt.title('极坐标曲线及其切线')
plt.axis('equal')
plt.grid(True)

# 选择一个特定的 theta 值来计算并绘制切线。
theta0 = np.pi / 4  # 您可以更改此值以测试其他点。
r0   = f_r(theta0)
x0   = r0 * np.cos(theta0)
y0   = r0 * np.sin(theta0)

# 计算 theta0 处的斜率 dy/dx。
slope = f_dy_dx(theta0)
print("\n在 theta =", theta0, "处的切线斜率为", slope)

# 计算切线：y = slope*(x - x0) + y0。
x_tangent = np.linspace(x0 - 1, x0 + 1, 100)
y_tangent = slope * (x_tangent - x0) + y0

# 绘制切线以及原始曲线。
plt.plot(x_tangent, y_tangent, 'r--', label='在 theta = pi/4 处的切线')
plt.plot(x0, y0, 'ko', label='切点')
plt.legend()
plt.show()

## 第55章

## 极坐标系中的微积分：面积与弧长

### 极坐标系中的面积

设极坐标曲线由关系式 $r = f(\theta)$ 定义，其中 $f$ 在区间 $\theta \in [\theta_1, \theta_2]$ 上被假定为连续可微。角坐标的一个无穷小变化，记为 $d\theta$，对应一个微小的圆形扇形，其面积可近似为

$$dA = \frac{1}{2} r^2 \, d\theta.$$

该表达式源于一个几何观察：半径为 $r$、中心角为 $d\theta$（以弧度为单位）的圆扇形面积等于半径平方与角度乘积的一半。将区间 $[\theta_1, \theta_2]$ 划分为若干子区间，并对相应的面积元素求和，在划分无限细化的极限下，便得到总面积的积分表示：

$$A = \frac{1}{2} \int_{\theta_1}^{\theta_2} r^2 \, d\theta.$$

这个公式概括了径向距离与角位移之间的相互作用，并为计算那些在极坐标系中描述更为方便的区域的面积提供了一种自然的方法。

### 极坐标系中的弧长

对于以极坐标形式表示的曲线，弧长的计算需要沿曲线对无穷小的线元素进行积分。将极坐标曲线表示为 $r = f(\theta)$，转换到笛卡尔坐标系通过以下关系进行：

$$x = r \cos \theta \quad \text{和} \quad y = r \sin \theta.$$

笛卡尔坐标系中的微分弧长元素为

$$ds = \sqrt{dx^2 + dy^2}.$$

通过应用链式法则，$x$ 和 $y$ 关于 $\theta$ 的微分计算如下：

$$\frac{dx}{d\theta} = \frac{dr}{d\theta} \cos \theta - r \sin \theta, \quad \frac{dy}{d\theta} = \frac{dr}{d\theta} \sin \theta + r \cos \theta.$$

因此，微分长度 $ds$ 可以用 $\theta$ 表示为

$$ds = \sqrt{\left(\frac{dr}{d\theta} \cos \theta - r \sin \theta\right)^2 + \left(\frac{dr}{d\theta} \sin \theta + r \cos \theta\right)^2} \, d\theta.$$

仔细展开平方项，并随后应用毕达哥拉斯三角恒等式 $\cos^2 \theta + \sin^2 \theta = 1$，可得到显著的简化：

$$ds = \sqrt{\left(\frac{dr}{d\theta}\right)^2 + r^2} \, d\theta.$$

在区间 $\theta \in [\theta_1, \theta_2]$ 上对该微分元素进行积分，便得到曲线的总弧长 $L$：

$$L = \int_{\theta_1}^{\theta_2} \sqrt{\left(\frac{dr}{d\theta}\right)^2 + r^2} \, d\theta.$$

被积函数 $\sqrt{\left(\frac{dr}{d\theta}\right)^2 + r^2}$ 既包含了径向函数的变化率，也包含了半径本身的固有贡献，从而反映了径向和角向变化在确定曲线长度时的综合影响。

## Python 代码片段

```python
# 导入必要的库
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import simps  # 用于数值积分的辛普森法则

# 定义极坐标函数 r = f(theta)
# 为演示目的，我们使用 r(theta) = 1 + 0.5*cos(theta)
# 这个示例函数生成一条蚶线曲线。
def f(theta):
    return 1 + 0.5 * np.cos(theta)

# 定义 f 关于 theta 的数值导数。
# 此函数使用 numpy.gradient 通过中心差分法计算 dr/dtheta。
def compute_derivative(theta, r_values):
    # np.gradient 在计算导数时考虑了 theta 的间距。
    return np.gradient(r_values, theta)

# 设置角度区间 [theta1, theta2]
theta1 = 0
theta2 = 2 * np.pi

# 创建 theta 值的数组
N = 1000  # 用于积分的采样点数量
theta = np.linspace(theta1, theta2, N)

# 计算每个 theta 对应的 r 值
r = f(theta)

# -----------------------------
# 极坐标系中面积的计算
# -----------------------------
# 由极坐标曲线围成的区域的面积公式为：
#     dA = 1/2 * r^2 * dtheta，
# 总面积 (A) 为：
#     A = 1/2 * 从 theta1 到 theta2 对 r^2 dtheta 的积分。
area = 0.5 * simps(r**2, theta)

# -----------------------------
# 极坐标系中弧长的计算
# -----------------------------
# 极坐标曲线的弧长微分元素定义为：
#     ds = sqrt((dr/dtheta)^2 + r^2) dtheta，
# 总弧长 (L) 通过积分此元素得到：
# L = 从 theta1 到 theta2 对 sqrt((dr/dtheta)^2 + r^2) dtheta 的积分。
# 为给定的 r 值计算导数 dr/dtheta。
dr_dtheta = compute_derivative(theta, r)

# 计算弧长公式的被积函数
integrand = np.sqrt(dr_dtheta**2 + r**2)
arc_length = simps(integrand, theta)

# 打印计算出的面积和弧长
print("计算出的极坐标系面积：", area)
print("计算出的极坐标系弧长：", arc_length)

# -----------------------------
# 绘制极坐标曲线
# -----------------------------
# 我们使用 matplotlib 来绘制极坐标曲线以进行可视化。
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r, label='r = 1 + 0.5*cos(theta)', color='b')
ax.set_title("极坐标曲线：r = 1 + 0.5*cos(theta)")
ax.legend(loc='upper right')

plt.show()
```

## 第56章

## 平面向量：介绍与运算

### 定义与记法

平面向量是同时包含大小和方向的数学实体。在二维欧几里得空间（记为 $\mathbb{R}^2$）的背景下，向量表示为一个有序实数对。一个典型的向量 $\vec{v}$ 以笛卡尔形式表示为

$$\vec{v} = (v_1, v_2),$$

其中 $v_1$ 和 $v_2$ 分别是对应于水平轴和垂直轴的分量。$\mathbb{R}^2$ 的标准基由单位向量给出

$$\mathbf{i} = (1, 0) \quad \text{和} \quad \mathbf{j} = (0, 1),$$

因此任何向量 $\vec{v}$ 都可以唯一分解为

$$\vec{v} = v_1\mathbf{i} + v_2\mathbf{j}.$$

这种有序对记法精确地捕捉了平面内位移的大小和方向。

## 向量运算

向量的结构允许进行多种符合实向量空间性质的代数运算。两个向量，例如 $\vec{u} = (u_1, u_2)$ 和 $\vec{v} = (v_1, v_2)$ 的加法，是按分量定义的，规则如下：

$\vec{u} + \vec{v} = (u_1 + v_1, u_2 + v_2)$。

此运算既满足交换律也满足结合律，确保了向量在加法下构成一个阿贝尔群。

标量乘法同样基础。对于任意标量 $\lambda \in \mathbb{R}$ 和任意向量 $\vec{v} = (v_1, v_2)$，其乘积定义为：

$\lambda \vec{v} = (\lambda v_1, \lambda v_2)$。

标量乘法的规则满足分配律和结合律：

$\lambda(\vec{u} + \vec{v}) = \lambda \vec{u} + \lambda \vec{v}$ 以及 $(\lambda + \mu)\vec{v} = \lambda \vec{v} + \mu \vec{v}$，

对于所有 $\lambda, \mu \in \mathbb{R}$ 成立，从而强化了向量空间的结构。

另一个具有重要意义的运算是点积。对于向量 $\vec{u} = (u_1, u_2)$ 和 $\vec{v} = (v_1, v_2)$，点积定义为：

$\vec{u} \cdot \vec{v} = u_1 v_1 + u_2 v_2$。

此运算产生一个标量，并且对于通过以下关系量化 $\vec{u}$ 和 $\vec{v}$ 之间的夹角 $\theta$ 至关重要：

$\vec{u} \cdot \vec{v} = \|\vec{u}\| \|\vec{v}\| \cos \theta$，

其中 $\|\vec{v}\|$ 表示 $\vec{v}$ 的模。

## 模与方向

向量 $\vec{v} = (v_1, v_2)$ 的模（或范数）是其在平面中长度的度量，计算公式为：

$\|\vec{v}\| = \sqrt{v_1^2 + v_2^2}$。

此表达式源于欧几里得距离公式，量化了从原点到位向量终点的位移。

向量的方向由其与正 $x$ 轴所成的角来表征。对于给定向量 $\vec{v} = (v_1, v_2)$，角度 $\theta$ 通过以下关系确定：

$$\theta = \arctan\left(\frac{v_2}{v_1}\right),$$

并需根据向量所在的象限进行适当调整。用极坐标形式表示向量，可以同时强调其模和方向：

$$\vec{v} = \|\vec{v}\|(\cos\theta, \sin\theta).$$

这种表述突出了向量内在的几何性质，便于清晰地解释其在表示位移的大小及其在二维平面内方向的作用。

## Python 代码片段

```python
import math

class Vector:
    def __init__(self, x, y):
        """Initialize a vector in 2D space."""
        self.x = x
        self.y = y

    def __add__(self, other):
        """Add two vectors component-wise."""
        return Vector(self.x + other.x, self.y + other.y)

    def __sub__(self, other):
        """Subtract two vectors component-wise."""
        return Vector(self.x - other.x, self.y - other.y)

    def scalar_multiply(self, scalar):
        """Multiply the vector by a scalar."""
        return Vector(scalar * self.x, scalar * self.y)

    def dot(self, other):
        """Calculate the dot product of two vectors."""
        return self.x * other.x + self.y * other.y

    def magnitude(self):
        """Compute the magnitude (norm) of the vector."""
        return math.sqrt(self.x**2 + self.y**2)

    def angle(self):
        """Determine the angle (in radians) between the vector and
        the positive x-axis."""
        return math.atan2(self.y, self.x)

    def to_polar(self):
        """Return the vector's polar representation as (magnitude,
        angle_in_radians)."""
        return (self.magnitude(), self.angle())

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

def rad_to_deg(rad):
    """Convert an angle from radians to degrees."""
    return math.degrees(rad)

def main():
    # Create two example vectors in R^2
    v1 = Vector(3, 4)  # Vector represented as (3, 4)
    v2 = Vector(1, 2)  # Vector represented as (1, 2)

    # Vector addition: v1 + v2
    sum_vector = v1 + v2

    # Scalar multiplication: 2 * v1
    scalar = 2
    scaled_vector = v1.scalar_multiply(scalar)

    # Dot product: v1 . v2
    dot_product = v1.dot(v2)

    # Magnitude (norm) of v1
    mag_v1 = v1.magnitude()

    # Angle of v1 with respect to the positive x-axis (in radians
    # and degrees)
    angle_v1_rad = v1.angle()
    angle_v1_deg = rad_to_deg(angle_v1_rad)

    # Polar representation of v1 (magnitude and angle in radians)
    polar_v1 = v1.to_polar()

    # Displaying the computed results
    print("Vector v1:", v1)
    print("Vector v2:", v2)
    print("v1 + v2 =", sum_vector)
    print("2 * v1 =", scaled_vector)
    print("Dot product (v1 · v2) =", dot_product)
    print("Magnitude of v1 =", mag_v1)
    print("Angle of v1 (radians) =", angle_v1_rad)
    print("Angle of v1 (degrees) =", angle_v1_deg)
    print("Polar representation of v1 (magnitude, angle in radians) → =", polar_v1)

if __name__ == "__main__":
    main()
```

## 第 57 章

## 平面解析几何

## $\mathbb{R}^2$ 中的坐标表示与向量

欧几里得平面被等同于所有有序对 $(x, y)$ 的集合，其中 $x, y \in \mathbb{R}$。在此设定下，每个点自然地与一个位置向量相关联，记为 $\mathbf{p} = (x, y)$，它封装了相对于固定原点的位移和方向的概念。向量方法提供了一种代数结构，便于进行加法、标量乘法和内积计算等运算。这些运算分别定义为：

$\mathbf{u} + \mathbf{v} = (u_1 + v_1, u_2 + v_2) \quad \text{和} \quad \lambda \mathbf{v} = (\lambda v_1, \lambda v_2)$，

对于向量 $\mathbf{u} = (u_1, u_2)$、$\mathbf{v} = (v_1, v_2)$ 和标量 $\lambda \in \mathbb{R}$，它们支撑了从几何直觉到解析公式的过渡。点积定义为：

$\mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2$，

它允许测量向量之间的夹角，并在建立正交性和投影方面发挥核心作用，从而进一步研究平面内的几何构型。

## 平面中的直线

$\mathbb{R}^2$ 中的直线允许多种等价的表示形式，每种形式都揭示了不同的几何性质。一种常见的表述是参数表示，表达为：

$$\mathbf{r}(t) = \mathbf{r}_0 + t\mathbf{d}, \quad t \in \mathbb{R},$$

其中 $\mathbf{r}_0$ 是直线上的一个固定点，$\mathbf{d}$ 是一个非零方向向量。这个向量方程强调了平移和标量乘法在定义构成直线的点轨迹中的作用。另一种普遍的表示是笛卡尔形式：

$$Ax + By + C = 0,$$

它基于坐标的线性组合提供了一个点包含的代数判据。这些形式之间的等价性通过将方向向量 $\mathbf{d}$ 与系数 $A$ 和 $B$ 联系起来得以阐明，因为与法向量 $(A, B)$ 正交的条件意味着 $\mathbf{d}$ 满足 $Ad_1 + Bd_2 = 0$。这两种视角使得通过投影公式和点积的应用等技术，能够严格计算距离、交点和直线之间的夹角。

## 圆及其代数特征

圆因其固有的对称性和均匀曲率，在解析几何中占据核心地位。圆被定义为平面内所有与固定圆心 $\mathbf{c} = (h, k)$ 等距的点的集合。圆的标准方程形式为：

$$(x - h)^2 + (y - k)^2 = r^2,$$

其中 $r$ 表示半径。用向量符号表示，这个关系可以优雅地表达为：

$$\|\mathbf{p} - \mathbf{c}\|^2 = r^2,$$

其中 $\mathbf{p} = (x, y)$，$\|\cdot\|$ 表示欧几里得范数。这种表述不仅强调了距离的几何意义，还便于进行包括旋转在内的变换。

保留圆形形式的变换。对圆的方程进行代数运算，可以深入理解切线条件、弦长以及与其他几何实体（如直线和圆锥曲线）的交点。

## 圆锥曲线：分类与代数分析

圆锥曲线自然地产生于平面与双锥面的交线，其解析研究基于一般二次方程

$Ax^2 + Bxy + Cy^2 + Dx + Ey + F = 0$。

将其分类为抛物线、椭圆和双曲线，由判别式 $B^2 - 4AC$ 决定，该判别式决定了圆锥曲线的几何性质。

### 1 抛物线

抛物线定义为到定点（焦点）和定直线（准线）距离相等的点的轨迹。当对称轴与某一坐标轴对齐时，抛物线通常可化为形式

$y^2 = 4ax$ 或 $x^2 = 4ay$，

具体取决于其方向。这些形式的推导涉及将点 $(x, y)$ 到焦点 $\mathbf{f}$ 的欧几里得距离与其到准线的垂直距离相等。用向量术语表示，此条件为

$\|\mathbf{p} - \mathbf{f}\| = \text{dist}(\mathbf{p}, \ell)$，

其中 $\ell$ 表示对应于准线的直线。这种方法不仅给出了标准方程，还为研究抛物线的焦距、对称轴以及任意点处的切线等性质提供了框架。

### 2 椭圆与双曲线

椭圆定义为到两焦点距离之和为常数的点的集合。在椭圆中心位于 $(h, k)$ 且与坐标轴对齐的坐标系中，其方程为

$$\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1,$$

其中 $a$ 和 $b$ 分别为半长轴和半短轴。相比之下，双曲线定义为到两焦点距离之差的绝对值为常数的点的集合，其标准形式为

$$\frac{(x - h)^2}{a^2} - \frac{(y - k)^2}{b^2} = 1.$$

这些方程的推导得益于向量解释；所涉及的距离函数自然地表示为位置向量之差的范数。此外，一般二次方程中的判别式 $B^2 - 4AC$ 是一个不变量，用于区分椭圆（当 $B^2 - 4AC < 0$ 时）和双曲线（当 $B^2 - 4AC > 0$ 时）。这一代数判据，结合坐标变换，为分类圆锥曲线并分析其内在几何性质提供了严格的方法。

## Python 代码片段

```python
import math
from dataclasses import dataclass

# Vector operations in R^2
@dataclass
class Vector2D:
    x: float
    y: float

    def __add__(self, other):
        return Vector2D(self.x + other.x, self.y + other.y)

    def __sub__(self, other):
        return Vector2D(self.x - other.x, self.y - other.y)

    def __mul__(self, scalar: float):
        return Vector2D(self.x * scalar, self.y * scalar)

    def dot(self, other):
        return self.x * other.x + self.y * other.y

    def norm(self):
        return math.sqrt(self.x ** 2 + self.y ** 2)

    def __str__(self):
        return f"({self.x}, {self.y})"

# Line representation: both parametric and Cartesian forms
@dataclass
class Line:
    # Cartesian form: Ax + By + C = 0
    A: float
    B: float
    C: float

    @classmethod
    def from_point_direction(cls, point: Vector2D, direction: Vector2D):
        # A direction vector d is given; the normal vector n
        # can be chosen as (-d.y, d.x) to satisfy d · n.
        A = -direction.y
        B = direction.x
        C = -(A * point.x + B * point.y)
        return cls(A, B, C)

    def point_on_line(self, point: Vector2D, tol: float = 1e-6):
        # Check if a point satisfies the line equation
        return abs(self.A * point.x + self.B * point.y + self.C) < tol

    def parametric_form(self):
        # Convert Cartesian form to parametric form: r = r0 + t * d
        # Find one point on the line.
        if abs(self.B) > 1e-6:
            x0 = 0
            y0 = -self.C / self.B
        else:
            y0 = 0
            x0 = -self.C / self.A
        r0 = Vector2D(x0, y0)
        # Direction vector is perpendicular to the normal (A, B);
        # use d = (-B, A)
        d = Vector2D(-self.B, self.A)
        return r0, d

# Circle representation and operations
@dataclass
class Circle:
    center: Vector2D
    radius: float

    def contains_point(self, point: Vector2D, tol: float = 1e-6):
        # Check if the distance from the point to the center equals
        # the radius
        return abs((point - self.center).norm() - self.radius) < tol

    def equation(self, x: float, y: float):
        # Returns the value of (x-h)^2+(y-k)^2 - r^2; zero indicates
        # the point is on the circle
        return (x - self.center.x) ** 2 + (y - self.center.y) ** 2 - self.radius ** 2

# Conic Sections: classification using the discriminant from the
# general quadratic form
def classify_conic(A: float, B: float, C: float, D: float, E: float, F: float) -> str:
    # General quadratic: Ax^2 + Bxy + Cy^2 + Dx + Ey + F = 0
    # Discriminant: B^2 - 4AC
    discriminant = B ** 2 - 4 * A * C
    if discriminant < 0:
        # It is an ellipse, and if additionally A == C and B == 0,
        # it's a circle.
        if abs(A - C) < 1e-6 and abs(B) < 1e-6:
            return "Circle"
        return "Ellipse"
    elif abs(discriminant) < 1e-6:
        return "Parabola"
    else:
        return "Hyperbola"

# Main function demonstrating the implementation of formulas and
# algorithms
def main():
    # -------------------------
    # Vector Operations in R^2
    # -------------------------
    v1 = Vector2D(3, 4)
    v2 = Vector2D(1, 2)
    print("Vector v1:", v1)
    print("Vector v2:", v2)
    v_sum = v1 + v2
    print("v1 + v2 =", v_sum)
    print("Dot product v1 . v2 =", v1.dot(v2))
    print("Norm of v1 =", v1.norm())

    # -------------------------
    # Line Representations
    # -------------------------
    point = Vector2D(0, 0)
    direction = Vector2D(2, 3)
    line = Line.from_point_direction(point, direction)
    print("\nLine in Cartesian form: {}x + {}y + {} = 0".format(line.A, line.B, line.C))

    test_point = Vector2D(4, 6)
    print("Is point {} on the line? {}".format(test_point, line.point_on_line(test_point)))

    r0, d = line.parametric_form()
    print("Parametric form: Point =", r0, "Direction =", d)

    # -------------------------
    # Circle Operations
    # -------------------------
    circle = Circle(center=Vector2D(1, 1), radius=5)
    print("\nCircle: Center =", circle.center, "Radius =", circle.radius)
    test_point_circle = Vector2D(4, 5)
    print("Is point {} on the circle? {}".format(test_point_circle, circle.contains_point(test_point_circle)))
    # Evaluate circle equation at a sample point
    x_val, y_val = 4, 5
    print("Circle equation value at (4, 5):", circle.equation(x_val, y_val))

    # -------------------------
    # Conic Sections Classification
    # -------------------------
    # Example for an ellipse: 9x^2 + 4y^2 - 36 = 0
    A, B, C, D, E, F = 9, 0, 4, 0, 0, -36
    conic_type = classify_conic(A, B, C, D, E, F)
    print("\nConic classification for 9x^2 + 4y^2 - 36 = 0:", conic_type)

if __name__ == '__main__':
    main()
```

## 第58章

## 多元函数：导论

### 多元函数的定义

考虑一个集合 $U \subset \mathbb{R}^n$，其中 $n \geq 2$，以及一个值域 $V \subset \mathbb{R}^m$，其中 $m \geq 1$。多元函数是一个映射

$$f: U \longrightarrow V,$$

它将 $U$ 中的每个点 $\mathbf{x} = (x_1, x_2, \ldots, x_n)$ 映射到 $V$ 中的唯一元素 $f(\mathbf{x})$。在许多经典情形中，重点在于具有以下形式的函数

$$f(x_1, x_2, \ldots, x_n),$$

它将熟悉的单变量函数概念扩展到输入为实数元组的情况。这里，自变量具有内在的几何解释，因为它们指定了 $n$ 维欧几里得空间中的位置。函数本身封装了一条规则，该规则将每个点与一个值相关联，并且这条规则通常体现了代数和几何特征。

在 $V = \mathbb{R}$ 的特殊情况下，该函数被称为定义在 $U$ 上的标量场。值得强调的是，在此上下文中，函数的定义不仅依赖于公式或算法的指定，还依赖于将输出值严格分配给输入，以确保映射是定义明确。符号 $f(\mathbf{x})$ 可与 $f(x_1, x_2, \ldots, x_n)$ 互换使用，从而突出了定义域的多维特性。

## 多变量函数的定义域

多变量函数 $f : U \longrightarrow \mathbb{R}$ 的定义域 $U$ 通常是 $\mathbb{R}^n$ 的一个子集，可能具有复杂的几何结构。与单变量函数的定义域通常是 $\mathbb{R}$ 中的一个区间不同，在多变量情况下，定义域可以是任何由代数、解析或拓扑约束定义的集合。例如，函数

$$f(x, y) = \sqrt{1 - x^2 - y^2}$$

必须限制在集合

$$U = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \le 1\},$$

上，该集合表示平面上的闭单位圆盘。$U$ 的内在几何性质在确定函数的性质（如连续性、可微性和可积性）方面起着关键作用。

对定义域的精确描述对于任何多变量函数的严格分析至关重要。通常，$U$ 由一个或多个不等式或方程定义，这些不等式或方程对变量施加了必要的限制。更一般地，定义域可以表示为

$$U = \{(x_1, x_2, \ldots, x_n) \in \mathbb{R}^n : \varphi(x_1, x_2, \ldots, x_n) \ge 0\},$$

其中 $\varphi$ 是一个合适的实值函数。需要特别注意 $U$ 的边界，因为 $f$ 在这些点附近的行为通常揭示了重要的解析和几何特征。函数的代数定义与其定义域的拓扑性质之间的相互作用是多变量微积分的一个基本方面。

高维定义域的研究涉及拓扑学和实分析的概念，包括开集和闭集、内点和边界点以及连通性。这些概念不仅有助于严格理解函数本身，也为后续研究多变量背景下的极限、连续性和可微性奠定了基础。

## Python 代码片段

```python
# 多变量函数与定义域的综合 Python 代码片段

import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D  # 用于 3D 绘图
import math
import sympy as sp

# -----------------------------------------------------------------------------
# 1. 定义定义域检查和多变量函数 f(x, y)
#    示例函数：f(x, y) = sqrt(1 - x^2 - y^2)
#    定义域：U = { (x,y) in R^2 : x^2 + y^2 <= 1 }
# -----------------------------------------------------------------------------

def is_in_domain(x, y):
    """
    检查点 (x, y) 是否在定义域 U: x^2 + y^2 <= 1 内。

    参数：
        x (float): x 坐标。
        y (float): y 坐标。

    返回：
        bool: 如果 (x, y) 在闭单位圆盘内则为 True，否则为 False。
    """
    return (x**2 + y**2) <= 1

def f(x, y):
    """
    如果 (x,y) 在定义域 U 内，则计算函数 f(x, y) = sqrt(1 - x^2 - y^2) 的值。

    参数：
        x (float): x 坐标。
        y (float): y 坐标。

    返回：
        float: 如果点在定义域内，则返回 f(x, y) 的值，
               否则返回 np.nan 表示未定义的值。
    """
    if is_in_domain(x, y):
        return math.sqrt(1 - x**2 - y**2)
    else:
        return np.nan

# -----------------------------------------------------------------------------
# 2. 生成网格并在定义域 U 上计算函数值
# -----------------------------------------------------------------------------

# 在略大于单位圆盘的区域上创建点网格以进行可视化。
num_points = 100
x_vals = np.linspace(-1.2, 1.2, num_points)
y_vals = np.linspace(-1.2, 1.2, num_points)
X, Y = np.meshgrid(x_vals, y_vals)

# 通过遍历行来计算网格上的函数值。
Z = np.array([
    [f(x, y) for x, y in zip(row_x, row_y)]
    for row_x, row_y in zip(X, Y)
])

# -----------------------------------------------------------------------------
# 3. 绘制 f(x, y) = sqrt(1 - x^2 - y^2) 的曲面图
# -----------------------------------------------------------------------------

fig = plt.figure(figsize=(8, 6))
ax = fig.add_subplot(111, projection='3d')
surface = ax.plot_surface(X, Y, Z, cmap='viridis', edgecolor='none',
                          alpha=0.9)
ax.set_title('f(x,y) = sqrt(1 - x^2 - y^2) 的曲面图')
ax.set_xlabel('x')
ax.set_ylabel('y')
ax.set_zlabel('f(x,y)')
fig.colorbar(surface, shrink=0.5, aspect=5)
plt.show()

# -----------------------------------------------------------------------------
# 4. 使用 sympy 进行符号表示和验证
# -----------------------------------------------------------------------------

# 定义符号变量和函数 f(x,y)
x_sym, y_sym = sp.symbols('x y')
f_sym = sp.sqrt(1 - x_sym**2 - y_sym**2)
phi_sym = 1 - x_sym**2 - y_sym**2  # 定义定义域条件的表达式

print("f(x, y) 的符号表示：", f_sym)
print("定义域条件 (x, y) = 1 - x^2 - y^2 (必须 >= 0)")

# -----------------------------------------------------------------------------
# 5. 多变量函数的通用求值
# -----------------------------------------------------------------------------

def evaluate_multivariable_function(func, point):
    """
    在给定点计算多变量函数 'func' 的值。

    参数：
        func (callable): 接受多个参数的函数。
        point (tuple): 坐标元组 (x1, x2, ..., xn)。

    返回：
        float: 在给定点计算出的 func 值。
    """
    return func(*point)

# 示例：定义函数 g(x, y, z) = x + y + z 并计算其值。
g = lambda x, y, z: x + y + z
point = (1, 2, 3)
print("g(1, 2, 3) 的计算结果：", evaluate_multivariable_function(g, point))
```

## 第 59 章

## 偏导数及其计算

### 定义与符号

设 $f$ 是定义在 $\mathbb{R}^n$ 的一个开子集上的实值函数，即

$$f: U \subset \mathbb{R}^n \to \mathbb{R}.$$

$f$ 在点 $\mathbf{a} = (a_1, a_2, \dots, a_n)$ 处关于其第 $i^{\text{th}}$ 个变量的偏导数，是通过考虑仅改变第 $i^{\text{th}}$ 个坐标而保持其余坐标固定所获得的一维切片来定义的。形式上，如果极限存在，则关于 $x_i$ 的偏导数由下式给出

$$\frac{\partial f}{\partial x_i}(\mathbf{a}) = \lim_{h \to 0} \frac{f(a_1, \dots, a_i + h, \dots, a_n) - f(a_1, \dots, a_i, \dots, a_n)}{h}.$$

标准符号包括 $f_{x_i}(\mathbf{a})$ 和 $\partial_i f(\mathbf{a})$。这个定义包含了函数在 $x_i$ 坐标方向上的变化率的概念，其中函数在所有其他变量保持不变的点处进行求值。

### 计算技巧

#### 1 通过极限定义直接计算

计算偏导数最基本的方法涉及极限定义的应用。对于函数 $f(x_1, x_2, \ldots, x_n)$，计算

$$\frac{\partial f}{\partial x_i}(\mathbf{a}) = \lim_{h \to 0} \frac{f(a_1, \ldots, a_i + h, \ldots, a_n) - f(a_1, \ldots, a_n)}{h}$$

需要增加第 $i^{\text{th}}$ 个坐标并观察函数值的增量。在许多情况下，代数运算和极限性质可以简化计算，并提供导数的精确表达式。

#### 2 利用微分法则

在实际计算中，直接使用极限定义通常被应用熟悉的微分法则所取代。当除一个变量外的所有变量都保持不变时，类似于单变量函数的微分法则是适用的。例如，如果

$$f(x_1, x_2) = u(x_1, x_2) v(x_1, x_2),$$

那么乘积法则意味着

$$\frac{\partial f}{\partial x_1} = \frac{\partial u}{\partial x_1} v + u \frac{\partial v}{\partial x_1}.$$

类似地，如果 $f(x_1, x_2)$ 表示为两个函数的商，则可以使用商法则。此外，链式法则自然地扩展到多变量函数：如果函数 $f$ 依赖于中间变量 $g$，而 $g$ 又是 $x_1, x_2, \ldots, x_n$ 的函数，那么

$$\frac{\partial f}{\partial x_i} = \frac{df}{dg} \cdot \frac{\partial g}{\partial x_i}.$$

这些法则通过将偏导数的计算简化为在所考虑方向上对单变量函数的操作，从而简化了计算。

### 高阶偏导数

#### 1 二阶和混合偏导数

一旦计算出一阶偏导数，检查二阶导数对于理解多元函数的局部行为。二阶偏导数包括纯导数，例如

$$\frac{\partial^2 f}{\partial x_i^2},$$

以及混合导数，例如

$$\frac{\partial^2 f}{\partial x_i \partial x_j}.$$

这些导数的计算是通过对一阶偏导数关于其中一个变量求导来完成的。这些高阶导数的存在性和连续性在分析局部极值和研究函数曲率方面起着关键作用。

## 2 关于混合偏导数的克莱罗定理

只要混合偏导数在给定点的某个邻域内连续，克莱罗定理就规定求导的顺序无关紧要。更准确地说，如果混合偏导数

$$\frac{\partial^2 f}{\partial x_i \partial x_j} \quad \text{和} \quad \frac{\partial^2 f}{\partial x_j \partial x_i}$$

在包含点 $\mathbf{a}$ 的一个开集上连续，那么有

$$\frac{\partial^2 f}{\partial x_i \partial x_j}(\mathbf{a}) = \frac{\partial^2 f}{\partial x_j \partial x_i}(\mathbf{a}).$$

这种对称性不仅具有理论意义，而且简化了高维空间中的计算过程。

## 几何与解析意义

偏导数为理解多元函数的局部行为提供了一个框架。从几何上看，偏导数 $\frac{\partial f}{\partial x_i}(\mathbf{a})$ 表示由 $f$ 的图像与固定所有 $j \neq i$ 时 $x_j = a_j$ 所定义的平面相交得到的曲线的切线斜率。某点处所有一阶偏导数的集合构成了梯度向量的基础，

$$\nabla f(\mathbf{a}) = \left( \frac{\partial f}{\partial x_1}(\mathbf{a}), \frac{\partial f}{\partial x_2}(\mathbf{a}), \dots, \frac{\partial f}{\partial x_n}(\mathbf{a}) \right),$$

它封装了最陡上升方向。从解析上看，这些导数作为函数通过一阶泰勒展开进行线性近似的系数，

$$f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + o(\|\mathbf{h}\|),$$

其中 $\mathbf{h} \in \mathbb{R}^n$，$o(\|\mathbf{h}\|)$ 表示比 $\|\mathbf{h}\|$ 更快趋于零的项。这种近似在优化理论、稳定性分析和数值方法中至关重要。

因此，对偏导数的细致计算不仅是确定沿特定轴瞬时变化率的工具，也是通往多元分析更高级主题的门户。它们在建立局部线性和探索曲面曲率方面的核心作用，凸显了它们在数学理论研究和实际应用中的重要性。

## Python 代码片段

```python
import sympy as sp
import numpy as np

# Define symbols for variables
x, y, u = sp.symbols('x y u')

# Define a multivariable function f(x, y)
# Example: f(x, y) = x^2 * sin(y) + exp(x*y)
f = x**2 * sp.sin(y) + sp.exp(x*y)
print("Function f(x, y):", f)

# Compute first order partial derivatives symbolically
f_x = sp.diff(f, x)
f_y = sp.diff(f, y)

print("\nSymbolic Partial Derivatives:")
print("f/x =", sp.simplify(f_x))
print("f/y =", sp.simplify(f_y))

# Compute the gradient of f
gradient_f = [sp.simplify(f_x), sp.simplify(f_y)]
print("\nGradient of f:")
print("f =", gradient_f)

# Compute second order partial derivatives (pure and mixed)
f_xx = sp.diff(f, x, 2)
f_xy = sp.diff(f, x, y)
f_yx = sp.diff(f, y, x)
f_yy = sp.diff(f, y, 2)

print("\nSecond Order Partial Derivatives:")
print("²f/x² =", sp.simplify(f_xx))
print("²f/xy =", sp.simplify(f_xy))
print("²f/yx =", sp.simplify(f_yx))
print("²f/y² =", sp.simplify(f_yy))

# Verify Clairaut's Theorem (mixed partial derivatives equality)
claireaut_check = sp.simplify(f_xy - f_yx)
print("\nClairaut's Theorem Check (should be 0):", claireaut_check)

# Convert the symbolic function and derivatives to callable
# functions for numerical evaluation
f_np   = sp.lambdify((x, y), f, "numpy")
f_x_np = sp.lambdify((x, y), f_x, "numpy")
f_y_np = sp.lambdify((x, y), f_y, "numpy")

# Define a numerical approximation function for partial derivatives
# using the central difference method
def numerical_partial(f_func, point, var_index, h=1e-5):
    """
    Numerically approximate the partial derivative of f_func at a
    given point using the central difference formula.

    Parameters:
      f_func : function
          A function of several variables.
      point : tuple
          The evaluation point (e.g., (x, y)).
      var_index : int
          The index of the variable for differentiation (0 for the
          first variable, 1 for the second, etc.).
      h : float, optional
          A small increment for the finite difference (default is
          1e-5).

    Returns:
      derivative : float
          The numerical approximation of the partial derivative.
    """
    point = list(point)
    point_forward = point.copy()
    point_backward = point.copy()
    point_forward[var_index] += h
    point_backward[var_index] -= h
    derivative = (f_func(*point_forward) - f_func(*point_backward))
    / (2 * h)
    return derivative

# Test the numerical approximation at a specific point, for instance
# (1.0, 0.5)
test_point = (1.0, 0.5)
num_f_x = numerical_partial(f_np, test_point, 0)
num_f_y = numerical_partial(f_np, test_point, 1)

print("\nNumerical Approximation of Partial Derivatives at (1.0,
# 0.5):")
print("Numerical f/x =", num_f_x)
print("Symbolic f/x =", f_x_np(1.0, 0.5))
print("Numerical f/y =", num_f_y)
print("Symbolic f/y =", f_y_np(1.0, 0.5))

# Demonstrate the Chain Rule with a composite function
# Let g(x, y) = x * y and h(u) = sin(u)
# Then the composite function k(x, y) = sin(x * y)
k = sp.sin(x * y)
k_x = sp.diff(k, x)  # Partial derivative of k with respect to x
print("\nChain Rule Demonstration:")
print("For k(x, y) = sin(x * y), the partial derivative with respect
# to x is:")
print("k/x =", sp.simplify(k_x))
# Expected derivative: cos(x * y) * y

# Linear approximation (first order Taylor expansion) using the
# gradient
def linear_approximation(f_val, grad, h_vec):
    """
    Compute the linear approximation of a function at a nearby point
    # using its gradient.

    Parameters:
      f_val : float
          The value of the function at the base point.
      grad : list or tuple of floats
          The gradient vector of the function at the base point.
      h_vec : list or tuple of floats
          The change (perturbation) in the input variables.

    Returns:
      approx : float
          The approximated value of the function at the new point.
    """
    approx = f_val + sum(g * h for g, h in zip(grad, h_vec))
    return approx

# Evaluate the linear approximation at a nearby point.
base_point = (1.0, 0.5)
f_base = f_np(*base_point)
grad_base = [f_x_np(*base_point), f_y_np(*base_point)]
perturbation = (0.01, -0.02)  # Small changes in x and y
approx_value = linear_approximation(f_base, grad_base, perturbation)
actual_value = f_np(base_point[0] + perturbation[0], base_point[1] + perturbation[1])

print("\nLinear Approximation Using Gradient:")
print("Approximated f at (1.01, 0.48):", approx_value)
print("Actual f at (1.01, 0.48):", actual_value)
```

## 第 60 章

## 切平面与线性近似

### 曲面的切平面

设 $f: \mathbb{R}^2 \to \mathbb{R}$ 是一个在点 $(x_0, y_0)$ 的某个开邻域内可微的函数。$f$ 的图像，由

$\{(x, y, z) \in \mathbb{R}^3 : z = f(x, y)\}$

给出，可以在 $(x_0, y_0, f(x_0, y_0))$ 处被一个最能捕捉曲面行为的平面局部近似。这个平面被称为切平面，由 $f$ 在该点附近的一阶变化定义。假设偏导数 $f_x(x_0, y_0)$ 和 $f_y(x_0, y_0)$ 存在，切平面的方程表示为

$z = f(x_0, y_0) + f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0)$。

这个公式源于 $f$ 的线性化，其中增量 $f(x, y) - f(x_0, y_0)$ 被线性形式近似

$f(x, y) - f(x_0, y_0) = f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0) + E(x, y)$，

其中误差项 $E(x, y)$ 满足

$\lim_{(x,y) \to (x_0,y_0)} \frac{E(x, y)}{\sqrt{(x - x_0)^2 + (y - y_0)^2}} = 0$。

这个误差相对于 $(x, y)$ 到 $(x_0, y_0)$ 的距离的微小量级，验证了使用切平面作为曲面在给定点处最优线性近似的合理性。

## 1 切平面方程的推导

考虑函数 $f$ 在点 $(x_0, y_0)$ 处的可微性。根据定义，存在一个函数 $E(x, y)$，使得

$f(x, y) = f(x_0, y_0) + f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0) + E(x, y)$

其中

$\lim_{(x,y) \to (x_0, y_0)} \frac{E(x, y)}{\sqrt{(x - x_0)^2 + (y - y_0)^2}} = 0$。

线性部分

$L(x, y) = f(x_0, y_0) + f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0)$

捕捉了 $f$ 在点 $(x_0, y_0)$ 处沿 $x$ 和 $y$ 方向的瞬时变化率。由于余项 $E(x, y)$ 的衰减速度快于点 $(x, y)$ 偏离 $(x_0, y_0)$ 的距离，因此在点 $(x_0, y_0, f(x_0, y_0))$ 的足够小邻域内，$f$ 的图像可以被平面

$z = L(x, y)$

很好地近似。这一推导为将切平面解释为由 $f$ 定义的曲面的一阶近似提供了严格的数学基础。

## 多元函数的线性近似

对于在点 $\mathbf{a} = (a_1, a_2, \dots, a_n)$ 处可微的函数 $f: \mathbb{R}^n \to \mathbb{R}$，其在 $\mathbf{a}$ 附近的行为可以通过其线性近似来捕捉。$f$ 在 $\mathbf{a}$ 处的微分是一个线性映射 $df(\mathbf{a}): \mathbb{R}^n \to \mathbb{R}$，定义为

$df(\mathbf{a})(\mathbf{h}) = \nabla f(\mathbf{a}) \cdot \mathbf{h}$，

其中 $\mathbf{h} = (h_1, h_2, \dots, h_n)$ 是一个小扰动，梯度由下式给出

$\nabla f(\mathbf{a}) = \left( \frac{\partial f}{\partial x_1}(\mathbf{a}), \frac{\partial f}{\partial x_2}(\mathbf{a}), \dots, \frac{\partial f}{\partial x_n}(\mathbf{a}) \right)$。

因此，关于 $\mathbf{a}$ 的一阶泰勒展开具有以下形式

$f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + o(\|\mathbf{h}\|)$，

其中项 $o(\|\mathbf{h}\|)$ 表示当 $\mathbf{h}$ 趋近于零向量时，比 $\|\mathbf{h}\|$ 更快地消失的高阶贡献。

## 1 微分与一阶泰勒展开

映射 $df(\mathbf{a})$ 封装了 $f$ 在 $\mathbf{a}$ 处的最佳线性近似。用分析术语来说，函数 $f$ 在 $\mathbf{a}$ 附近被近似为

$L(\mathbf{x}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot (\mathbf{x} - \mathbf{a})$

因此

$f(\mathbf{x}) = L(\mathbf{x}) + R(\mathbf{x})$

其中余项 $R(\mathbf{x})$ 具有以下性质

$\lim_{\mathbf{x} \to \mathbf{a}} \frac{R(\mathbf{x})}{\|\mathbf{x} - \mathbf{a}\|} = 0$

这种表述不仅为局部近似提供了一种有效的机制，而且为理论和应用分析中的许多应用奠定了基础。

## 2 线性近似的几何解释

从几何上看，函数 $f: \mathbb{R}^n \to \mathbb{R}$ 的图像是 $\mathbb{R}^{n+1}$ 中的一个超曲面。在任意点 $(\mathbf{a}, f(\mathbf{a}))$ 处，由下式定义的超平面

$z = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot (\mathbf{x} - \mathbf{a})$

充当切超平面，提供了超曲面在 $\mathbf{a}$ 附近最接近的线性表示。这个局部线性模型的精度直接与 $f$ 的光滑性相关；在 $f$ 连续可微的区域，$f(\mathbf{x})$ 与其线性近似之间的偏差与 $\|\mathbf{x} - \mathbf{a}\|$ 成比例地减小。

## 3 线性近似在分析中的应用

线性近似在多元分析中起着关键作用，特别是在研究局部极值和稳定性分析时。例如，在优化问题中，$f$ 的微分用于确定临界点的必要条件，而在数值方法中，该近似为求解高维空间中方程的迭代过程提供了信息。可微性与线性模型有效性之间的内在联系，强调了在调用这些技术之前验证光滑性条件的重要性。

通过捕捉多元函数在某点附近行为的本质，切平面和线性近似构成了分析和实际计算高维局部性质的基础工具。

## Python 代码片段

```python
# Import necessary libraries
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D  # for 3D plotting

# Define symbolic variables for a function of two variables
x, y = sp.symbols('x y')

# Define the function f: R^2 -> R.
# Here we choose an example function: f(x, y) = x^2 + y^2.
f_expr = x**2 + y**2

# Compute the partial derivatives with respect to x and y.
f_x_expr = sp.diff(f_expr, x)
f_y_expr = sp.diff(f_expr, y)

# Choose a base point (x0, y0) for the tangent plane and linear
# approximation.
x0, y0 = 1, 2

# Evaluate the function and its partial derivatives at the point
# (x0, y0).
f_val    = f_expr.subs({x: x0, y: y0})
f_x_val = f_x_expr.subs({x: x0, y: y0})
f_y_val = f_y_expr.subs({x: x0, y: y0})

# Print the evaluated base values.
print("At the point (x0, y0) = ({}, {}):".format(x0, y0))
print("  f(x0, y0)   =", f_val)
print("  f_x(x0, y0) =", f_x_val)
print("  f_y(x0, y0) =", f_y_val)

# Formulate the equation of the tangent plane.
# The tangent plane is given by:
#   z = f(x0, y0) + f_x(x0, y0)*(x - x0) + f_y(x0, y0)*(y - y0)
tangent_plane_expr = f_val + f_x_val*(x - x0) + f_y_val*(y - y0)
tangent_plane_expr_simpl = sp.simplify(tangent_plane_expr)

print("\nTangent Plane Equation at (x0, y0):")
sp.pretty_print(tangent_plane_expr_simpl)

# Create lambda functions for numerical evaluations from the
# symbolic expressions.
f_numeric = sp.lambdify((x, y), f_expr, 'numpy')
tangent_plane_numeric = sp.lambdify((x, y),
    tangent_plane_expr_simpl, 'numpy')

# Define a function to compute the linear approximation (first order
# Taylor expansion)
def linear_approximation(x_input, y_input):
    """
    Computes the linear (first order Taylor) approximation of f at
    the point (x0, y0)
    for any given (x_input, y_input) using the tangent plane
    formula.
    """
    return f_val + f_x_val*(x_input - x0) + f_y_val*(y_input - y0)

# Demonstrate the linear approximation at a nearby test point.
x_test, y_test = 1.05, 2.03
approx_value = linear_approximation(x_test, y_test)
actual_value = f_numeric(x_test, y_test)
error = abs(actual_value - approx_value)

print("\nLinear Approximation at point ({}, {}):".format(x_test,
    y_test))
print("  Approximated value =", approx_value)
print("  Actual value       =", actual_value)
print("  Absolute error     =", error)

# Demonstrate the concept of the differential.
# For a small perturbation vector h = (dx, dy), the differential is
# given by:
#   df = f_x(x0, y0)*dx + f_y(x0, y0)*dy
dx, dy = 0.001, -0.002
differential = float(f_x_val)*dx + float(f_y_val)*dy
actual_change = f_numeric(x0+dx, y0+dy) - f_numeric(x0, y0)

print("\nDifferential Approximation for a perturbation (dx, dy) =
    ({}, {}):".format(dx, dy))
print("  Differential (df) =", differential)
print("  Actual change     =", actual_change)

# Visualization: Plot the original surface and the tangent plane.
fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')

# Create a grid around the point (x0, y0) for plotting.
x_range = np.linspace(x0 - 1, x0 + 1, 50)
y_range = np.linspace(y0 - 1, y0 + 1, 50)
X, Y = np.meshgrid(x_range, y_range)

Z = f_numeric(X, Y)           # The actual surface
Z_tangent = tangent_plane_numeric(X, Y)  # The tangent plane

# Plot the surface f(x, y).
ax.plot_surface(X, Y, Z, cmap='viridis', alpha=0.7,
                edgecolor='none')
# Plot the tangent plane.
ax.plot_surface(X, Y, Z_tangent, cmap='coolwarm', alpha=0.5,
                edgecolor='none')

# Highlight the point of tangency.
ax.scatter(x0, y0, f_numeric(x0, y0), color='red', s=50,
           label='Point of Tangency')

# Labeling the plot.
ax.set_title('Surface and Tangent Plane at ({}, {})'.format(x0, y0))
ax.set_xlabel('x')
ax.set_ylabel('y')
ax.set_zlabel('z')
ax.legend()

plt.show()
```

## 第61章

## 多元函数的链式法则

### 预备知识

设 $U \subset \mathbb{R}^m$ 和 $V \subset \mathbb{R}^n$ 为开子集。考虑一个映射 $g: U \to V$，它在点 $\mathbf{t} \in U$ 处可微，并设 $f: V \to \mathbb{R}^p$ 在点 $\mathbf{x} = g(\mathbf{t})$ 处可微。复合函数 $F = f \circ g: U \to \mathbb{R}^p$ 定义为 $F(\mathbf{t}) = f(g(\mathbf{t}))$。映射 $g$ 和 $f$ 的可微性保证了在各自点处存在线性近似，其导数由相应的雅可比矩阵表示。在此设定下，$g$ 在 $\mathbf{t}$ 处的导数由 $n \times m$ 雅可比矩阵 $Dg(\mathbf{t})$ 给出，而 $f$ 在 $\mathbf{x}$ 处的导数由 $p \times n$ 雅可比矩阵 $Df(\mathbf{x})$ 表示。

### 链式法则的一般表述

对于复合函数 $F = f \circ g$，链式法则断言，其导数 $DF(\mathbf{t})$ 可通过 $f$ 和 $g$ 的导数的矩阵乘积获得。即，

$D(f \circ g)(\mathbf{t}) = Df(g(\mathbf{t})) \cdot Dg(\mathbf{t})$。

在坐标形式下，假设

$f(x_1, x_2, \ldots, x_n) = (f_1(x_1, \ldots, x_n), \ldots, f_p(x_1, \ldots, x_n))$

以及

$g(t_1, t_2, \ldots, t_m) = (g_1(t_1, \ldots, t_m), \ldots, g_n(t_1, \ldots, t_m))$。

那么，对于每个 $j = 1, \ldots, m$，复合函数的导数表示为

$$\frac{\partial (f \circ g)}{\partial t_j}(\mathbf{t}) = \sum_{i=1}^n \frac{\partial f}{\partial x_i}(g(\mathbf{t})) \frac{\partial g_i}{\partial t_j}(\mathbf{t}).$$

这个公式简洁地捕捉了每个中间变量 $x_i$ 的变化率如何对复合函数沿参数 $t_j$ 的整体变化率做出贡献。

### 多元链式法则的证明

假设 $g$ 在 $\mathbf{t}$ 处可微，且 $f$ 在 $\mathbf{x} = g(\mathbf{t})$ 处可微。$g$ 的可微性意味着对于任意增量 $\mathbf{h} \in \mathbb{R}^m$，存在一个函数 $\epsilon_1 : \mathbb{R}^m \to \mathbb{R}^n$ 满足

$$g(\mathbf{t} + \mathbf{h}) = g(\mathbf{t}) + Dg(\mathbf{t}) \mathbf{h} + \epsilon_1(\mathbf{h}),$$

其中

$$\lim_{\mathbf{h} \to \mathbf{0}} \frac{\|\epsilon_1(\mathbf{h})\|}{\|\mathbf{h}\|} = 0.$$

类似地，$f$ 在 $\mathbf{x}$ 处的可微性允许表示

$$f(\mathbf{x} + \mathbf{k}) = f(\mathbf{x}) + Df(\mathbf{x}) \mathbf{k} + \epsilon_2(\mathbf{k}),$$

对于任意增量 $\mathbf{k} \in \mathbb{R}^n$，其中

$$\lim_{\mathbf{k} \to \mathbf{0}} \frac{\|\epsilon_2(\mathbf{k})\|}{\|\mathbf{k}\|} = 0.$$

通过令 $\mathbf{k} = Dg(\mathbf{t}) \mathbf{h} + \epsilon_1(\mathbf{h})$，我们得到

$$(f \circ g)(\mathbf{t} + \mathbf{h}) = f\left(g(\mathbf{t}) + Dg(\mathbf{t}) \mathbf{h} + \epsilon_1(\mathbf{h})\right)$$
$$= f(g(\mathbf{t})) + Df(g(\mathbf{t}))\left(Dg(\mathbf{t}) \mathbf{h} + \epsilon_1(\mathbf{h})\right) +$$
$$\epsilon_2\left(Dg(\mathbf{t}) \mathbf{h} + \epsilon_1(\mathbf{h})\right).$$

重新整理得到

$$(f \circ g)(\mathbf{t} + \mathbf{h}) - (f \circ g)(\mathbf{t}) =$$
$$[Df(g(\mathbf{t})) \cdot Dg(\mathbf{t})] \mathbf{h} + Df(g(\mathbf{t})) \epsilon_1(\mathbf{h}) + \epsilon_2\left(Dg(\mathbf{t}) \mathbf{h} + \epsilon_1(\mathbf{h})\right).$$

余项函数 $\epsilon_1$ 和 $\epsilon_2$ 的性质确保了项

$Df(g(\mathbf{t})) \epsilon_1(\mathbf{h})$ 和 $\epsilon_2\left(Dg(\mathbf{t}) \mathbf{h} + \epsilon_1(\mathbf{h})\right)$

是 $o(\|\mathbf{h}\|)$ 阶的。因此，复合函数的增量可以写为

$(f \circ g)(\mathbf{t} + \mathbf{h}) = (f \circ g)(\mathbf{t}) + [Df(g(\mathbf{t})) \cdot Dg(\mathbf{t})] \mathbf{h} + o(\|\mathbf{h}\|)$，

从而确立了 $f \circ g$ 在 $\mathbf{t}$ 处的导数由乘积 $Df(g(\mathbf{t})) \cdot Dg(\mathbf{t})$ 给出。

### 坐标形式与进一步含义

考虑一个实值函数 $z = f(x_1, x_2, \ldots, x_n)$，其中每个变量 $x_i$ 本身是辅助参数 $t_1, t_2, \ldots, t_m$ 的函数。记

$x_i = x_i(t_1, t_2, \ldots, t_m)$，其中 $i = 1, 2, \ldots, n$，

复合函数表示为

$z = f(x_1(t_1, \ldots, t_m), x_2(t_1, \ldots, t_m), \ldots, x_n(t_1, \ldots, t_m))$。

在此背景下，链式法则意味着对于任意索引 $j = 1, \ldots, m$，$z$ 关于 $t_j$ 的偏导数可以计算为

$\frac{\partial z}{\partial t_j} = \sum_{i=1}^{n} \frac{\partial f}{\partial x_i}(x_1, \ldots, x_n) \frac{\partial x_i}{\partial t_j}$。

这种坐标形式清晰地展示了每个中间变量 $x_i$ 的变化对 $z$ 整体变化的叠加效应。因此，链式法则通过和谐地结合外层函数的敏感性和内层函数的依赖结构，为跨多个变量的复合函数求导提供了一个系统框架。

如上所述的多元链式法则的表述和证明，对于复合函数的局部分析至关重要，并在变量变换、微分几何和应用数学分析的研究中具有广泛意义。

## Python 代码片段

```python
import sympy as sp

def main():
    # Define symbols for the independent variables (t1, t2)
    t1, t2 = sp.symbols('t1 t2')

    # Define the mapping g: R^2 -> R^2.
    # Let g1(t1, t2) = t1**2 + sin(t2) and g2(t1, t2) = exp(t1)*t2.
    g1 = t1**2 + sp.sin(t2)
    g2 = sp.exp(t1) * t2
    g = sp.Matrix([g1, g2])

    # Define symbols for the intermediate variables (x1, x2) for the
    # function f.
    x1, x2 = sp.symbols('x1 x2')

    # Define the outer function f: R^2 -> R^2.
    # Here we choose f1(x1, x2) = x1 + sin(x2) and f2(x1, x2) = x1 *
    # x2.
    f1 = x1 + sp.sin(x2)
    f2 = x1 * x2
    f = sp.Matrix([f1, f2])

    # Compute the Jacobian matrix Dg of the function g with respect
    # to (t1, t2).
    Dg = g.jacobian([t1, t2])

    # Compute the Jacobian matrix Df of the function f with respect
    # to (x1, x2).
    Df = f.jacobian([x1, x2])

    # Substitute the expressions for x1 and x2 from g into Df to
    # obtain Df(g(t)).
    Df_g = Df.subs({x1: g1, x2: g2})

    # Apply the multivariable chain rule:
    # The derivative (Jacobian) of the composite function F = f o g
    # is DF = Df(g(t)) * Dg(t)
    DF = sp.simplify(Df_g * Dg)

    # Print results
    print("Jacobian matrix Dg (derivative of g):")
    sp.pprint(Dg)
    print("\nJacobian matrix Df (derivative of f):")
    sp.pprint(Df)
    print("\nJacobian Df evaluated at g(t), i.e., Df(g(t)):")
    sp.pprint(Df_g)
    print("\nComposite derivative DF = Df(g(t)) * Dg(t) (chain rule result):")
    sp.pprint(DF)

    # Demonstrate the coordinate form of the chain rule:
    # For a given component, say the first component of f, the
    # partial derivative
    # with respect to t_j is given by:
    # (f o g)/t_j = sum_{i=1}^{2} (f/x_i)(g(t)) * (g_i/t_j)
    partial_f1_t1 = sp.simplify(sp.diff(f1.subs({x1: g1, x2: g2}), t1))
    partial_f1_t2 = sp.simplify(sp.diff(f1.subs({x1: g1, x2: g2}), t2))

    print("\nCoordinate form: Partial derivative of f(g(t)) with respect to t1:")
    sp.pprint(partial_f1_t1)
    print("\nCoordinate form: Partial derivative of f(g(t)) with respect to t2:")
    sp.pprint(partial_f1_t2)

    # Evaluate the composite derivative at a specific point, for
    # example t1 = 1 and t2 = 0.
    point = {t1: 1, t2: 0}
    DF_numeric = DF.subs(point)
    print("\nComposite derivative DF evaluated at t1 = 1, t2 = 0:")
    sp.pprint(DF_numeric)

if __name__ == "__main__":
    main()
```

## 第62章

## 多元函数的优化

### 临界点与必要条件

设 $f: \mathbb{R}^n \to \mathbb{R}$ 表示一个在开集 $\Omega \subset \mathbb{R}^n$ 上连续可微的函数。点 $\mathbf{a} \in \Omega$ 被称为 $f$ 的*临界点*，如果 $f$ 的梯度在 $\mathbf{a}$ 处为零，即，

$$\nabla f(\mathbf{a}) = \left( \frac{\partial f}{\partial x_1}(\mathbf{a}), \frac{\partial f}{\partial x_2}(\mathbf{a}), \dots, \frac{\partial f}{\partial x_n}(\mathbf{a}) \right) = \mathbf{0}.$$

明确地说，$\mathbf{a}$ 成为局部极值点的必要条件是

$$\frac{\partial f}{\partial x_i}(\mathbf{a}) = 0 \quad \text{对于所有} \quad i = 1, 2, \dots, n.$$

这组方程构成一个非线性系统，其解给出了局部极小值、局部极大值或鞍点的候选点集。一阶偏导数为零确保了 $f$ 在 $\mathbf{a}$ 附近的线性（一阶）近似是平凡的，并且 $f$ 在 $\mathbf{a}$ 邻域内的任何非平凡变化都是高阶的。在许多情况下，这些临界点作为进一步定量分析的起点，因为一阶条件对于建立最优性是必要的，但不是充分的。

## 二阶分析与海森矩阵

为了确定临界点 $\mathbf{a}$（满足 $\nabla f(\mathbf{a}) = \mathbf{0}$）的性质，通常需要考察 $f$ 的二阶行为。假设 $f$ 在 $\mathbf{a}$ 的邻域内二阶连续可微，则 $f$ 在 $\mathbf{a}$ 处的泰勒展开式可写为

$$f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \frac{1}{2} \mathbf{h}^T H_f(\mathbf{a}) \mathbf{h} + o(\|\mathbf{h}\|^2),$$

其中 $\mathbf{h} \in \mathbb{R}^n$ 是任意扰动，$H_f(\mathbf{a})$ 表示 $\mathbf{a}$ 处的*海森矩阵*，其定义为

$$H_f(\mathbf{a}) = \left( \frac{\partial^2 f}{\partial x_i \partial x_j}(\mathbf{a}) \right)_{1 \le i, j \le n}.$$

由于在临界点处一阶项消失，二次型

$$Q(\mathbf{h}) = \mathbf{h}^T H_f(\mathbf{a}) \mathbf{h}$$

成为 $f$ 局部展开中的主导项。对于非零 $\mathbf{h}$，$Q(\mathbf{h})$ 的符号决定了 $f$ 的局部行为。具体而言：

- 若 $H_f(\mathbf{a})$ 是*正定*的，即对所有非零 $\mathbf{h}$ 有 $Q(\mathbf{h}) > 0$，则函数 $f$ 在 $\mathbf{a}$ 处取得局部极小值。
- 若 $H_f(\mathbf{a})$ 是*负定*的，即对所有非零 $\mathbf{h}$ 有 $Q(\mathbf{h}) < 0$，则函数 $f$ 在 $\mathbf{a}$ 处取得局部极大值。
- 若 $H_f(\mathbf{a})$ 是*不定*的，即当 $\mathbf{h}$ 在 $\mathbb{R}^n$ 中变化时 $Q(\mathbf{h})$ 可取正值和负值，则 $\mathbf{a}$ 是一个鞍点。

确定正定性通常通过检查 $H_f(\mathbf{a})$ 的特征值或使用西尔维斯特准则（涉及检查海森矩阵的顺序主子式）等技术进行。在 $H_f(\mathbf{a})$ 仅为半正定或半负定的情况下，二次近似可能无法得出结论，需要进一步分析（可能涉及高阶导数）来确定临界点的性质。

梯度消失与海森矩阵所编码的曲率之间的精妙相互作用，体现了多变量函数优化的基本原理。通过对偏导数的精确计算和对二阶行为的严格研究，可以完整刻画局部极值和鞍点，从而深入理解函数 $f$ 在其定义域内的几何特性。

## Python 代码片段

```python
import sympy as sp

def main():
    # Define the symbols for variables (here, for a function of two variables)
    x, y = sp.symbols('x y', real=True)

    # Define the function f(x, y)
    # This example function demonstrates a non-linear function with multiple critical points:
    # f(x, y) = x^3 + y^3 - 3*x*y
    f = x**3 + y**3 - 3*x*y
    print("Function f(x, y):")
    sp.pretty_print(f)

    # Compute the gradient vector of f (first partial derivatives)
    grad_f = [sp.diff(f, var) for var in (x, y)]
    print("\nGradient of f:")
    sp.pretty_print(grad_f)

    # Solve for the critical points by setting the gradient equal to zero
    crit_points = sp.solve(grad_f, (x, y), dict=True)
    print("\nCritical Points (solutions of grad f = 0):")
    for cp in crit_points:
        sp.pretty_print(cp)

    # Compute the Hessian matrix of f (matrix of second partial derivatives)
    H = sp.hessian(f, (x, y))
    print("\nHessian Matrix of f:")
    sp.pretty_print(H)

    # Function to classify a critical point using the eigenvalues of its Hessian matrix
    def classify_critical_point(H_at_cp):
        # Compute eigenvalues of the Hessian matrix at the critical point
        eigen_dict = H_at_cp.eigenvals()
        eigenvalues = list(eigen_dict.keys())
        print("Eigenvalues of the Hessian:")
        sp.pretty_print(eigenvalues)

        # Determine definiteness based on the signs of the eigenvalues
        # Convert eigenvalues to a numerical float for robust comparison if needed.
        eigenvalues_numeric = [sp.N(ev) for ev in eigenvalues]
        if all(ev > 0 for ev in eigenvalues_numeric):
            return "Local Minimum"
        elif all(ev < 0 for ev in eigenvalues_numeric):
            return "Local Maximum"
        elif any(ev == 0 for ev in eigenvalues_numeric):
            return "Inconclusive (further analysis needed)"
        else:
            return "Saddle Point"

    # Analyze and classify each critical point
    print("\nClassification of Critical Points:")
    for cp in crit_points:
        print("\nAt Critical Point:")
        sp.pretty_print(cp)
        # Substitute the critical point coordinates into the Hessian matrix
        H_cp = H.subs(cp)
        print("Hessian at this point:")
        sp.pretty_print(H_cp)
        # Classify the critical point based on the Hessian eigenvalues
        classification = classify_critical_point(H_cp)
        print("Conclusion:", classification)

if __name__ == "__main__":
    main()
```

## 第63章

## 约束优化的拉格朗日乘数法

### 约束问题的表述

考虑优化一个实值函数的问题

$f: \mathbb{R}^n \to \mathbb{R}$，

受一个或多个等式约束

$g_i(\mathbf{x}) = 0, \quad i = 1, 2, \ldots, m$，

其中 $\mathbf{x} = (x_1, x_2, \ldots, x_n)$，且每个 $g_i: \mathbb{R}^n \to \mathbb{R}$ 在包含可行集

$\mathcal{M} = \{\mathbf{x} \in \mathbb{R}^n \mid g_i(\mathbf{x}) = 0, \; i = 1, 2, \ldots, m\}$

的开区域上连续可微。

目标是在 $\mathcal{M}$ 中找到使函数 $f$ 取得局部极大值或极小值的点。集合 $\mathcal{M}$ 定义了一个流形，其在任何正则点处的切空间由约束函数的梯度决定。拉格朗日乘数法提供了点 $\mathbf{x}_0 \in \mathcal{M}$ 成为极值候选点所必须满足的必要条件。

### 拉格朗日乘数条件的推导

假设 $f$ 以及约束函数 $g_1, g_2, \dots, g_m$ 在点 $\mathbf{x}_0 \in \mathcal{M}$ 的邻域内连续可微，并假设 $\mathbf{x}_0$ 是 $f$ 限制在 $\mathcal{M}$ 上的极值点。令 $T_{\mathbf{x}_0}\mathcal{M}$ 表示流形 $\mathcal{M}$ 在 $\mathbf{x}_0$ 处的切空间。对于容许扰动 $\mathbf{h} \in T_{\mathbf{x}_0}\mathcal{M}$，$f$ 沿 $\mathbf{h}$ 的一阶变分必须为零，即

$$Df(\mathbf{x}_0) \cdot \mathbf{h} = 0,$$

对于每个满足

$$Dg_i(\mathbf{x}_0) \cdot \mathbf{h} = 0, \quad i = 1, 2, \dots, m$$

的 $\mathbf{h}$ 成立。

由于切空间 $T_{\mathbf{x}_0}\mathcal{M}$ 是由梯度 $\nabla g_1(\mathbf{x}_0), \nabla g_2(\mathbf{x}_0), \dots, \nabla g_m(\mathbf{x}_0)$ 张成的空间的正交补（假设这些梯度线性无关），根据线性代数的一个基本结果，存在标量 $\lambda_1, \lambda_2, \dots, \lambda_m$（称为拉格朗日乘数），使得

$$\nabla f(\mathbf{x}_0) = \lambda_1 \nabla g_1(\mathbf{x}_0) + \lambda_2 \nabla g_2(\mathbf{x}_0) + \cdots + \lambda_m \nabla g_m(\mathbf{x}_0).$$

因此，$\mathbf{x}_0$ 成为给定约束下局部极值候选点的必要条件被封装在以下方程组中：

$$\begin{cases} \nabla f(\mathbf{x}_0) - \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}_0) = \mathbf{0}, \\ g_i(\mathbf{x}_0) = 0, \quad i = 1, 2, \dots, m. \end{cases}$$

这组方程建立了约束流形的几何特性与目标函数行为之间的相互作用。

### 正则性条件与约束规范

拉格朗日乘数法的有效性取决于关于约束的某些正则性假设。特别是，要求梯度

$$\nabla g_1(\mathbf{x}_0), \nabla g_2(\mathbf{x}_0), \dots, \nabla g_m(\mathbf{x}_0)$$在点 $\mathbf{x}_0$ 处是线性无关的。这个条件通常被称为约束规范，它确保了流形 $\mathcal{M}$ 在 $\mathbf{x}_0$ 处是光滑的，并且其切空间是良定义的。如果缺少这个条件，梯度的张成空间可能不具备适当的维度，从而导致切空间的隐式表征出现问题。因此，拉格朗日乘子条件的推导可能会失败，或者必须调用额外的技术来处理退化情况。约束梯度的线性无关性也保证了在正则点邻域内乘子在缩放意义下的唯一性。

## 拉格朗日乘子方程的解释

方程

$$\nabla f(\mathbf{x}_0) = \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}_0)$$

具有一个引人注目的几何解释。它断言，在约束极值点 $\mathbf{x}_0$ 处，梯度 $\nabla f(\mathbf{x}_0)$（它指示了 $f$ 最陡上升的方向）被限制在由约束曲面的法线所张成的子空间中。实际上，沿着约束流形的切空间的任何无穷小位移都不会导致 $f$ 值的一阶变化。乘子 $\lambda_i$ 用于平衡各个约束的贡献，并且在进一步的理论审视下，它们可以被解释为 $f$ 的极值对约束方程扰动的敏感度度量。这种敏感度分析在各种应用中具有相当大的意义，因为它量化了目标函数与遵守约束之间的权衡。

## 求解拉格朗日乘子方程组

通过拉格朗日乘子法实际求解约束优化问题，需要从非线性方程组中计算出候选点 $\mathbf{x}$ 和相应的乘子 $\lambda_1, \lambda_2, \ldots, \lambda_m$：

$$\nabla f(\mathbf{x}) - \sum_{i=1}^{m} \lambda_i \nabla g_i(\mathbf{x}) = \mathbf{0},$$

$$g_i(\mathbf{x}) = 0, \quad i = 1, 2, \ldots, m.$$

该方程组通常通过非线性分析、代数消元或数值近似的方法求解，具体取决于 $f$ 和约束函数 $g_i$ 的结构。在许多情况下，该方程组有多个解，每个解对应一个候选平衡点。随后的分析（可能涉及二阶条件，例如检查加边海森矩阵）被用来分类约束临界点的性质。通过拉格朗日乘子框架将原始约束问题转化为方程组，提供了一种系统而优雅的方法来调和目标函数与约束所施加的限制条件的影响。

## Python 代码片段

```python
# Python code demonstrating the Lagrange multiplier method for a constrained optimization problem.
#
# Example Problem:
#   Minimize f(x, y) = x**2 + y**2
#   Subject to the constraint: g(x, y) = x + y - 1 = 0
#
# The necessary conditions for a constrained extremum are:
#   f(x, y) - g(x, y) = [0, 0]
#   g(x, y) = 0
#
# This code uses both a symbolic approach (with sympy) and a numerical approach (with scipy.optimize.fsolve)
# to solve the system of equations defined by the Lagrange multiplier method.
#
# Additionally, the code generates a contour plot of the objective function f(x, y) and visualizes the constraint.

import sympy as sp
import numpy as np
from scipy.optimize import fsolve
import matplotlib.pyplot as plt

# -------------------------
# Symbolic Computation using sympy

# Define the symbols for the decision variables and the Lagrange
# multiplier
x, y, lam = sp.symbols('x y lam', real=True)

# Define the objective function f(x, y) and the constraint g(x, y)
f = x**2 + y**2
g = x + y - 1

# Compute the gradients of f and g with respect to x and y
grad_f = [sp.diff(f, var) for var in (x, y)]   # [2*x, 2*y]
grad_g = [sp.diff(g, var) for var in (x, y)]       # [1, 1]

# Form the system of equations for the Lagrange multiplier method:
# 1) f/x - lam * g/x = 0  ->  2*x - lam = 0
# 2) f/y - lam * g/y = 0  ->  2*y - lam = 0
# 3) The constraint: x + y - 1 = 0
eq1 = sp.Eq(grad_f[0] - lam * grad_g[0], 0)
eq2 = sp.Eq(grad_f[1] - lam * grad_g[1], 0)
eq3 = sp.Eq(g, 0)

# Solve the system of equations symbolically
symbolic_solution = sp.solve((eq1, eq2, eq3), (x, y, lam),
                            dict=True)

# Display the symbolic solution(s)
print("Symbolic Solution for the constrained optimization problem:")
for sol in symbolic_solution:
    print(sol)

# -------------------------
# Numerical Solution using scipy.optimize.fsolve

# Define the system of equations as functions to be solved
# numerically.
def equations(vars):
    x_val, y_val, lam_val = vars
    eq1_val = 2 * x_val - lam_val           # Equation from derivative
    # with respect to x
    eq2_val = 2 * y_val - lam_val           # Equation from derivative
    # with respect to y
    eq3_val = x_val + y_val - 1             # The constraint: x + y -
    # 1 = 0
    return [eq1_val, eq2_val, eq3_val]

# Provide an initial guess for [x, y, lam]
initial_guess = [0.0, 0.0, 0.0]

# Solve the system numerically using fsolve
numerical_solution = fsolve(equations, initial_guess)

# Display the numerical solution
print("\nNumerical Solution using fsolve:")
print("x =", numerical_solution[0], ", y =", numerical_solution[1],
      ", lambda =", numerical_solution[2])

# -----------------------------
# Visualization: Plotting the Objective Function and the Constraint

# Generate a grid of x and y values
x_vals = np.linspace(-1, 2, 400)
y_vals = np.linspace(-1, 2, 400)
X, Y = np.meshgrid(x_vals, y_vals)

# Compute the values of the objective function on the grid
Z = X**2 + Y**2

# Create the plot
plt.figure(figsize=(8, 6))
# Plot contour lines representing level sets of f(x,y)
contours = plt.contour(X, Y, Z, levels=20, cmap='viridis')
plt.clabel(contours, inline=True, fontsize=8)

# Plot the constraint line: x + y - 1 = 0, i.e., y = 1 - x
plt.plot(x_vals, 1 - x_vals, 'r-', linewidth=2, label='Constraint: x
      + y = 1')

# Mark the optimal point obtained from the Lagrange multiplier
# method
plt.plot(numerical_solution[0], numerical_solution[1], 'ko',
      markersize=8, label='Optimal Point')

plt.xlabel('x')
plt.ylabel('y')
plt.title('Optimization of f(x,y) = x^2 + y^2 with Constraint x + y
      = 1')
plt.legend()
plt.grid(True)
plt.show()
```

## 第 64 章

## 重积分：二重积分及其应用

### 基本概念与定义

设 $R \subset \mathbb{R}^2$ 表示平面中的一个有界区域，并设 $f: R \to \mathbb{R}$ 是定义在 $R$ 上的函数。$f$ 在 $R$ 上的二重积分被引入为二重黎曼和的极限。更精确地说，如果区域 $R$ 被分解为有限个互不重叠的子区域 $\{R_{ij}\}$，其面积为 $\Delta A_{ij}$，并且 $(x_{ij}^*, y_{ij}^*)$ 是每个子区域 $R_{ij}$ 中的任意一点，那么二重积分由极限给出：

$$\iint_R f(x, y) \, dA = \lim_{\max \Delta A_{ij} \to 0} \sum_{i,j} f(x_{ij}^*, y_{ij}^*) \Delta A_{ij}.$$

当 $f$ 在 $R$ 上连续时，该极限的存在性得到保证。符号 $dA$ 表示 $xy$ 平面上的一个无穷小面积元素。

区域 $R$ 通常被描述为 I 型或 II 型。如果一个区域可以写成以下形式，则称为 I 型：

$$R = \{(x, y) \in \mathbb{R}^2 \mid a \le x \le b, \, c(x) \le y \le d(x)\},$$

如果它可以描述为以下形式，则称为 II 型：

$$R = \{(x, y) \in \mathbb{R}^2 \mid c \le y \le d, \, a(y) \le x \le b(y)\}.$$

这些分类有助于将二重积分转换为累次积分，这是其计算的核心。

### 累次积分与富比尼定理

在函数 $f$ 在矩形区域上连续或更一般地黎曼可积的假设下，富比尼定理提供了允许将二重积分计算为累次积分的基础结果。也就是说，如果 $R = [a, b] \times [c, d]$，那么有

$$\iint_R f(x, y) \, dA = \int_a^b \left( \int_c^d f(x, y) \, dy \right) dx = \int_c^d \left( \int_a^b f(x, y) \, dx \right) dy.$$

对于更一般的 I 型或 II 型区域，累次积分通过用描述区域边界的函数替换常数积分限来相应地定义。将二重积分重写为累次积分的过程允许人们利用单变量微积分的技术进行计算，确保一次只对一个变量进行积分。

### 在面积和体积中的应用

二重积分与几何量有着深刻的联系。例如，平面中区域 $R$ 的面积通过设定以下公式计算：

$$\text{Area}(R) = \iint_R 1 \, dA.$$

这种表述直接源于黎曼积分的定义，并提供了平面区域的精确度量。此外，当一个曲面由定义在区域 $R$ 上的高度函数 $z = f(x, y)$ 描述时，二重积分

$$V = \iint_R f(x, y) \, dA$$

表示由 $xy$ 平面上的 $R$ 作为下边界、曲面 $z = f(x, y)$ 作为上边界所围成的立体的体积，假设 $f(x, y)$ 在 $R$ 上非负。这种表述提供了单变量积分用于捕捉三维几何特性。

在许多实际情况下，区域 $R$ 可能具有复杂或曲线边界。在这种情况下，将 $R$ 划分为更简单的子区域或执行适当的变量替换可以简化积分的计算。当区域的几何形状显示出对称性或其他可利用的特征时，转换到替代坐标系也可能被证明是有利的。

## 附加应用与计算

除了计算面积和体积，二重积分还便于计算定义在平面区域上的各种量。例如，如果函数 $\delta(x, y)$ 表示区域 $R$ 上的密度分布，那么该区域的总质量 $M$ 由下式确定

$$M = \iint_R \delta(x, y) \, dA.$$

类似地，薄板的矩和质心可以通过在积分中加入权重因子来计算。关于 $x$ 轴和 $y$ 轴的一阶矩由下式给出

$$M_x = \iint_R y\delta(x, y) \, dA \quad \text{and} \quad M_y = \iint_R x\delta(x, y) \, dA,$$

而质心的坐标则通过比值 $x_{\text{cm}} = M_y/M$ 和 $y_{\text{cm}} = M_x/M$ 求得。

其他物理量，例如关于指定轴的转动惯量，同样可以用二重积分表示。这些积分的表述强调了二重积分在解决物理学和工程学中广泛问题时的多功能性和强大能力，其中将区域的几何形状与适当的被积函数相结合，可以对各种物理性质在平面上的分布产生重要见解。

通过累次积分法和富比尼定理的应用，二重积分的精确执行为分析定义在二维区域上的几何和物理现象创建了一个强大的框架。

## Python 代码片段

```python
import numpy as np
from scipy.integrate import dblquad
import matplotlib.pyplot as plt

# Define the function f(x, y) whose double integral we wish to compute.
def f(x, y):
    return x**2 + y**2

# Define the integration limits for the region R.
# In this example, R is the unit square: [0, 1] x [0, 1].
a, b = 0, 1  # x-limits
c, d = 0, 1  # y-limits

# Approximate the double integral using a Riemann sum.
def double_integral_riemann(func, a, b, c, d, N):
    """
    Approximate the double integral of func over the rectangular
    region R = [a,b] x [c,d]
    using an N x N grid (i.e. a double Riemann sum).
    """
    x = np.linspace(a, b, N)
    y = np.linspace(c, d, N)
    dx = (b - a) / (N - 1)
    dy = (d - c) / (N - 1)
    X, Y = np.meshgrid(x, y)
    # Evaluate the function on the grid.
    f_vals = func(X, Y)
    # Sum over all subregions weighted by the area element dx*dy.
    integral_approx = np.sum(f_vals) * dx * dy
    return integral_approx

# Number of subdivisions for the Riemann sum approximation.
N = 100
integral_riemann = double_integral_riemann(f, a, b, c, d, N)

# Compute the double integral using iterated integration via SciPy's dblquad.
# Note that dblquad integrates with respect to y first (inner) then x (outer).
integral_dblquad, error = dblquad(lambda y, x: f(x, y), a, b,
                                  lambda x: c, lambda x: d)

# Compute the area of region R by integrating 1 over R.
area, _ = dblquad(lambda y, x: 1, a, b, lambda x: c, lambda x: d)

# Compute additional physical quantities: total mass and centroid for a uniform density.
density = lambda x, y: 1  # uniform density function
mass, _ = dblquad(lambda y, x: density(x, y), a, b, lambda x: c,
                  lambda x: d)
# First moments about the y-axis and x-axis respectively.
moment_y, _ = dblquad(lambda y, x: x * density(x, y), a, b, lambda
                       x: c, lambda x: d)
moment_x, _ = dblquad(lambda y, x: y * density(x, y), a, b, lambda
                       x: c, lambda x: d)
centroid_x = moment_y / mass
centroid_y = moment_x / mass

# Print the computed results.
print("Double Integral of f(x, y) = x^2 + y^2 over R (Riemann sum
      approximation):", integral_riemann)
print("Double Integral of f(x, y) = x^2 + y^2 over R (using
      dblquad):", integral_dblquad)
print("Estimated error from dblquad:", error)
print("Area of region R:", area)
print("Mass of region R (with uniform density):", mass)
print("Centroid of region R: (", centroid_x, ",", centroid_y, ")")

# Visualize the function f(x, y) over the region R using a contour
# plot.
x_plot = np.linspace(a, b, 100)
y_plot = np.linspace(c, d, 100)
X_plot, Y_plot = np.meshgrid(x_plot, y_plot)
Z = f(X_plot, Y_plot)

plt.figure(figsize=(8, 6))
contour = plt.contourf(X_plot, Y_plot, Z, cmap='viridis')
plt.colorbar(contour)
plt.title('Contour Plot of f(x, y) = x^2 + y^2')
plt.xlabel('x')
plt.ylabel('y')
plt.show()
```

## 第 65 章

## 多重积分：直角坐标系中的三重积分

### 预备知识与符号

令 $R$ 表示三维欧几里得空间中的一个矩形平行六面体，即，

$$R = \{(x, y, z) \in \mathbb{R}^3 \mid a \le x \le b, \ c \le y \le d, \ e \le z \le f\}.$$

定义在此区域上的函数 $f: R \to \mathbb{R}$ 通过首先将 $R$ 划分为有限个子矩形盒来积分。每个盒子的形式为

$$\Delta R_{ijk} = [x_{i-1}, x_i] \times [y_{j-1}, y_j] \times [z_{k-1}, z_k],$$

其对应的体积为

$$\Delta V_{ijk} = \Delta x \, \Delta y \, \Delta z,$$

其中 $\Delta x = x_i - x_{i-1}$，$\Delta y = y_j - y_{j-1}$，且 $\Delta z = z_k - z_{k-1}$。划分 $P$ 的范数 $\|P\|$ 定义为这些子矩形对角线的最大长度。目标是考虑当 $\|P\|$ 趋于零时，与划分相关的离散和的极限。

### 三重积分的定义

对于定义在区域 $R$ 上的函数 $f$，三重积分定义为三重黎曼和的极限。更精确地说，如果 $(x_{ijk}^*, y_{ijk}^*, z_{ijk}^*)$ 是 $\Delta R_{ijk}$ 中的任意样本点，那么三重积分由下式给出

$$ \iiint_R f(x, y, z) \, dV = \lim_{\|P\| \to 0} \sum_{i,j,k} f(x_{ijk}^*, y_{ijk}^*, z_{ijk}^*) \, \Delta V_{ijk}, $$

前提是该极限存在。在此上下文中，微分体积元素 $dV$ 由 $dx \, dy \, dz$ 表示。当 $f$ 在紧致区域 $R$ 上连续时，黎曼积分的标准理论确保了三重积分的存在性。

### 累次积分与富比尼定理

假设函数 $f$ 在 $R$ 上可积，富比尼定理允许将三重积分作为累次积分进行计算。对于矩形区域，以下表示成立：

$$ \iiint_R f(x, y, z) \, dV = \int_a^b \int_c^d \int_e^f f(x, y, z) \, dz \, dy \, dx. $$

该定理保证，在适当的连续性或可测性条件下，积分的顺序可以互换而不影响最终值。这个迭代过程将三重积分简化为一系列单变量积分，每个积分都可以用初等微积分的技术来处理。不同积分顺序的等价性为简化复杂积分的计算提供了一个强大的工具，特别是当被积函数或积分区域表现出某些对称性时。

### 计算技术

在矩形区域上计算三重积分通常首先计算最内层的积分。假设被积函数使得关于某个变量（例如 $z$）的最内层积分可以解析地执行，从而得到关于剩余变量 $x$ 和 $y$ 的函数。然后执行关于 $y$ 的后续外层积分，最后执行关于 $x$ 的最后一个积分。符号上，写作

$$\iiint_R f(x, y, z) \, dV = \int_{x=a}^{b} \left( \int_{y=c}^{d} \left( \int_{z=e}^{f} f(x, y, z) \, dz \right) \, dy \right) \, dx.$$

在许多问题中，被积函数可以分解为各个变量的函数的乘积，在这种情况下，变量分离变得适用。即使变量并非完全可分离，逐次积分法通常也能通过将三维问题简化为一系列一维积分来显著简化计算。在迭代过程的每个阶段，都会使用诸如代换和应用标准反导数公式等技术。

### 在体积和几何度量中的应用

直角坐标系中三重积分的一个常见应用是确定三维空间中区域的体积。当被积函数恒等于 1 时，三重积分给出区域 $R$ 的体积，即，

$$\iiint_R 1 \, dV = (b - a)(d - c)(f - e).$$

除了体积计算，三重积分在计算其他几何和物理量方面也起着重要作用。例如，当在区域上定义了密度函数 $\rho: R \to \mathbb{R}$ 时，总质量由下式给出

$$M = \iiint_R \rho(x, y, z) \, dV.$$

类似地，关于坐标平面的矩、质心和转动惯量都可以用包含适当权重因子的三重积分来表示。在被积函数反映空间变化特性的问题中，三重积分过程同时考虑了沿 $x$、$y$ 和 $z$ 轴的变化，从而提供了对整个区域上所研究量的综合度量。

这些应用中的每一个都阐明了被积函数的解析性质与积分区域的几何特征之间的深刻联系。因此，由直角坐标系下的三重积分所提供的框架，成为了对三维空间进行定量分析的基本工具。

## Python 代码片段

```python
import numpy as np
from scipy.integrate import tplquad

def integrand(x, y, z):
    """
    Define the integrand function f(x,y,z) for the triple integral.

    For demonstration purposes, we use:
        f(x, y, z) = x * y + z
    This function can represent a density or any physical quantity whose
    total is computed over a three-dimensional region.
    """
    return x * y + z

def triple_integral_scipy(a, b, c, d, e, f_val):
    """
    Compute the triple integral over a rectangular region R defined by:
        R = { (x,y,z) | a <= x <= b, c <= y <= d, e <= z <= f_val }

    The triple integral is given by:
        [x=a to b] [y=c to d] [z=e to f_val] f(x, y, z) dz dy dx

    This function utilizes scipy.integrate.tplquad to perform the integration.
    """
    # For a rectangular region the y- and z-limits are constant functions.
    integral_value, error = tplquad(
        integrand,
        a, b,                          # x-limits
        lambda x: c, lambda x: d,      # y-limits (independent of x)
        lambda x, y: e, lambda x, y: f_val  # z-limits (independent of x and y)
    )
    return integral_value, error

def triple_integral_riemann(a, b, c, d, e, f_val, Nx, Ny, Nz):
    """
    Approximate the triple integral using a Riemann sum over a
    uniformly partitioned grid on the rectangular region R.

    Steps involved:
        1. Partition the intervals [a,b], [c,d], and [e,f_val] into
           Nx, Ny, Nz subintervals, respectively.
        2. Compute the midpoints of these subintervals.
        3. Sum f(x_mid, y_mid, z_mid) multiplied by the differential
           volume element dV = dx * dy * dz.

    Returns:
        Approximate value of the triple integral.
    """
    # Create partition points for each variable.
    x = np.linspace(a, b, Nx + 1)
    y = np.linspace(c, d, Ny + 1)
    z = np.linspace(e, f_val, Nz + 1)

    # Compute the lengths of the subintervals.
    dx = (b - a) / Nx
    dy = (d - c) / Ny
    dz = (f_val - e) / Nz

    # Calculate midpoints for improved Riemann sum accuracy.
    x_mid = (x[:-1] + x[1:]) / 2
    y_mid = (y[:-1] + y[1:]) / 2
    z_mid = (z[:-1] + z[1:]) / 2

    total_sum = 0.0
    # Compute the Riemann sum over the 3D grid.
    for xi in x_mid:
        for yj in y_mid:
            for zk in z_mid:
                total_sum += integrand(xi, yj, zk)

    volume_element = dx * dy * dz
    return total_sum * volume_element

def volume_of_region(a, b, c, d, e, f_val):
    """
    Compute the volume of a rectangular region R.

    When the integrand is identically 1:
        [R] 1 dV = (b - a) * (d - c) * (f_val - e)

    This function returns the volume of the region.
    """
    return (b - a) * (d - c) * (f_val - e)

if __name__ == "__main__":
    # Define the limits of integration for the rectangular region R.
    a, b = 0, 1         # x-limits
    c, d = 0, 2         # y-limits
    e, f_val = 0, 3     # z-limits

    # Compute the triple integral using SciPy's built-in function.
    integral_value, error = triple_integral_scipy(a, b, c, d, e, f_val)
    print("Triple integral using scipy.integrate.tplquad:")
    print("Integral value =", integral_value)
    print("Estimated error =", error)

    # Compute the triple integral using a Riemann sum approximation.
    # Increase Nx, Ny, Nz to improve the approximation accuracy.
    Nx, Ny, Nz = 50, 50, 50
    integral_approx = triple_integral_riemann(a, b, c, d, e, f_val, Nx, Ny, Nz)
    print("\nTriple integral using Riemann sum approximation:")
    print("Approximate integral value =", integral_approx)

    # Compute the volume of the region R.
    volume = volume_of_region(a, b, c, d, e, f_val)
    print("\nVolume of the rectangular region R:")
    print("Volume =", volume)
```

## 第66章

## 多重积分中的变量替换

### 坐标变换的一般框架

考虑 $n$ 维欧几里得空间中的一个区域，其中积分是关于坐标 $(x_1, x_2, \ldots, x_n)$ 进行的。通过一个连续可微的双射

$$T : U \subset \mathbb{R}^n \rightarrow V \subset \mathbb{R}^n,$$

建立到新坐标系 $(u_1, u_2, \ldots, u_n)$ 的变换，并假设在整个相关区域内雅可比行列式不为零。在此变换下，微分元素按照以下方式变换：

$$dx_1 dx_2 \cdots dx_n = \left| \frac{\partial(x_1, x_2, \ldots, x_n)}{\partial(u_1, u_2, \ldots, u_n)} \right| du_1 du_2 \cdots du_n,$$

其中雅可比行列式

$$J(u_1, \ldots, u_n) = \frac{\partial(x_1, \ldots, x_n)}{\partial(u_1, \ldots, u_n)}$$

量化了坐标变换引起的局部缩放。这个基本关系允许在新坐标系中重新表达多重积分，从而通常能显著简化被积函数和积分区域。

### 1 二维极坐标

在二维积分的特殊情况下，从笛卡尔坐标 $(x, y)$ 到极坐标 $(r, \theta)$ 的变换定义为

$$x = r \cos \theta, \quad y = r \sin \theta,$$

其中约束条件为 $r \ge 0$ 且 $\theta \in [0, 2\pi)$。此变换的雅可比矩阵计算如下：

$$\begin{pmatrix} \frac{\partial x}{\partial r} & \frac{\partial x}{\partial \theta} \\ \frac{\partial y}{\partial r} & \frac{\partial y}{\partial \theta} \end{pmatrix} = \begin{pmatrix} \cos \theta & -r \sin \theta \\ \sin \theta & r \cos \theta \end{pmatrix},$$

因此其行列式的绝对值为

$$J(r, \theta) = |\cos \theta \cdot r \cos \theta - (-r \sin \theta) \cdot \sin \theta| = r(\cos^2 \theta + \sin^2 \theta) = r.$$

相应地，微分面积元素变换为

$$dx \, dy = r \, dr \, d\theta.$$

当积分区域或被积函数呈现圆形或径向对称性时，这种表述特别有效。

### 2 三维柱坐标

在处理三维空间中的积分时，柱坐标为极坐标系提供了一个自然的扩展，以包含一个垂直分量。从笛卡尔坐标 $(x, y, z)$ 到柱坐标 $(r, \theta, z)$ 的变换由下式给出：

$$x = r \cos \theta, \quad y = r \sin \theta, \quad z = z.$$

由于 $z$ 坐标保持不变，雅可比行列式通过考虑 $xy$ 平面中的变换推导得出：

$$J(r, \theta, z) = \left| \frac{\partial(x, y, z)}{\partial(r, \theta, z)} \right| = r.$$

因此，该坐标系中的微分体积元素变为

$$dx \, dy \, dz = r \, dr \, d\theta \, dz.$$

这种变换简化了对具有轴对称性的区域上的积分的计算，特别是在涉及旋转不变性的情况下。

### 3 三维球坐标

球坐标为处理定义在具有球对称性的区域上的积分提供了一种有效方法。从笛卡尔坐标 $(x, y, z)$ 到球坐标 $(\rho, \phi, \theta)$ 的变换由下式描述：

$$x = \rho \sin \phi \cos \theta, \quad y = \rho \sin \phi \sin \theta, \quad z = \rho \cos \phi,$$

其中 $\rho \ge 0$，$\phi \in [0, \pi]$ 是从正 $z$ 轴测量的极角，$\theta \in [0, 2\pi)$ 是 $xy$ 平面中的方位角。此变换的雅可比行列式通过计算 $(x, y, z)$ 关于 $(\rho, \phi, \theta)$ 的偏导数矩阵的行列式得到：

$$J(\rho, \phi, \theta) = \rho^2 \sin \phi.$$

因此，球坐标中的体积元素表示为

$$dx \, dy \, dz = \rho^2 \sin \phi \, d\rho \, d\phi \, d\theta.$$

当被积函数或空间区域具有固有的球对称性时，这种坐标系尤其有利，通过使坐标线与问题的几何形状对齐，从而简化积分过程。

## Python 代码片段

```python
# Python Code for Coordinate Transformations and Jacobian
# Determinants

import sympy as sp

# Initialize pretty printing for LaTeX output
sp.init_printing(use_latex='mathjax')

# ========================
# Polar Coordinates in Two Dimensions
# ========================
# Define symbols for polar coordinates
r, theta = sp.symbols('r theta')

# Define the transformation equations:
# x = r*cos(theta) and y = r*sin(theta)
x_polar = r * sp.cos(theta)
y_polar = r * sp.sin(theta)
```

# 为变换和原始坐标创建向量
X_polar = [x_polar, y_polar]
U_polar = [r, theta]

# 计算极坐标变换的雅可比矩阵
jacobian_polar = sp.Matrix(X_polar).jacobian(U_polar)
# 计算雅可比矩阵的行列式
det_jacobian_polar = sp.simplify(jacobian_polar.det())

print("极坐标变换：")
print("x =", x_polar)
print("y =", y_polar)
print("雅可比矩阵：")
sp.pprint(jacobian_polar)
print("雅可比行列式（应为 r）：")
sp.pprint(det_jacobian_polar)

# ==============================
# 三维空间中的柱坐标
# ==============================
# 定义符号：重用 r 和 theta，添加 z 坐标
r, theta, z = sp.symbols('r theta z')

# 定义变换方程：
# x = r*cos(theta), y = r*sin(theta), 且 z = z
x_cyl = r * sp.cos(theta)
y_cyl = r * sp.sin(theta)
z_cyl = z

X_cyl = [x_cyl, y_cyl, z_cyl]
U_cyl = [r, theta, z]

# 计算柱坐标变换的雅可比矩阵
jacobian_cyl = sp.Matrix(X_cyl).jacobian(U_cyl)
# 计算雅可比矩阵的行列式
det_jacobian_cyl = sp.simplify(jacobian_cyl.det())

print("\n柱坐标变换：")
print("x =", x_cyl)
print("y =", y_cyl)
print("z =", z_cyl)
print("雅可比矩阵：")
sp.pprint(jacobian_cyl)
print("雅可比行列式（应为 r）：")
sp.pprint(det_jacobian_cyl)

# ==============================
# 三维空间中的球坐标
# ==============================
# 定义球坐标的符号
rho, phi, theta = sp.symbols('rho phi theta')

# 定义变换方程：
# x = rho*sin(phi)*cos(theta),
# y = rho*sin(phi)*sin(theta),
# z = rho*cos(phi)
x_sph = rho * sp.sin(phi) * sp.cos(theta)
y_sph = rho * sp.sin(phi) * sp.sin(theta)
z_sph = rho * sp.cos(phi)

X_sph = [x_sph, y_sph, z_sph]
U_sph = [rho, phi, theta]

# 计算球坐标变换的雅可比矩阵
jacobian_sph = sp.Matrix(X_sph).jacobian(U_sph)
# 计算雅可比矩阵的行列式
det_jacobian_sph = sp.simplify(jacobian_sph.det())

print("\n球坐标变换：")
print("x =", x_sph)
print("y =", y_sph)
print("z =", z_sph)
print("雅可比矩阵：")
sp.pprint(jacobian_sph)
print("雅可比行列式（应为 rho^2*sin(phi)）：")
sp.pprint(det_jacobian_sph)

# ==============================
# 通用雅可比函数
# ==============================
def compute_jacobian(transformations, variables):
    """
    计算给定变换的雅可比矩阵及其行列式。

    参数：
    transformations (list): 表示变换后坐标的 sympy 表达式列表。
    variables (list): 表示原始坐标变量的 sympy 符号列表。

    返回：
    tuple: 包含雅可比矩阵及其行列式的元组。
    """
    matrix_j = sp.Matrix(transformations).jacobian(variables)
    det_j = sp.simplify(matrix_j.det())
    return matrix_j, det_j

# 使用通用雅可比函数计算极坐标的示例
print("\n极坐标的通用雅可比计算：")
J_polar, det_J_polar = compute_jacobian([x_polar, y_polar], [r, theta])
sp.pprint(J_polar)
print("行列式：")
sp.pprint(det_J_polar)