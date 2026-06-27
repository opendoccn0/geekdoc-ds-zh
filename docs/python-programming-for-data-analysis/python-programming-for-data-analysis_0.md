# 数据分析 Python 编程指南

*献给 Irene、Nicholas 和 Daniella，感谢他们所有的耐心支持。*

## 前言

本书源于我在加州大学圣地亚哥分校教授的 `ECE143` 数据分析编程课程的讲义，该课程是机器学习和数据科学研究生和本科学位的必修课。假定读者具备一些基本的编程知识和使用其他语言（如 `Matlab` 或 `Java`）的经验。我们在此讨论的 Python 惯用法和方法侧重于数据分析，尽管 Python 在许多其他主题中也有应用。具体来说，由于原始数据通常很混乱，需要大量工作来准备，因此本书侧重于特定的 Python 语言特性以促进此类清理工作，而不仅仅是关注用于此目的的特定 Python 模块。

与 `ECE143` 一样，我们在此讨论 Python 中事物为何如此，而不仅仅是它们如此。我发现提供这种背景信息有助于学生在代码中做出更好的工程设计选择，这对于 Python 和数据分析的新手尤其有帮助。文中穿插了一些行业小技巧，以便更容易创建可读且可维护的代码，适用于生产和开发环境。

本书侧重于有效使用 Python 语言本身，然后转向关键的第三方模块。这种方法提高了在不同环境中的有效性，这些环境可能无法访问此类第三方模块。`Numpy` 数值数组模块被深入介绍，因为它是 Python 中所有数据科学和机器学习的基础。我们详细讨论了 `Numpy` 数组数据结构，特别是其内存方面。接下来，我们转向 `Pandas`，并开发其许多功能以实现高效流畅的数据处理。由于数据可视化是数据科学和机器学习的关键，因此深入介绍了 `Matplotlib` 等第三方模块，以及基于 Web 的模块，如 `Bokeh`、`Holoviews`、`Plotly` 和 `Altair`。

另一方面，我*不*会向完全没有编程经验的人推荐这本书，但如果你已经会一点 Python，并希望通过理解 Python 的工作方式和原因来提高，那么这本书对你来说是一个不错的选择。

为了充分利用本书，请打开 Python 解释器，并跟随众多代码示例一起输入。我努力确保所有给定的代码示例都能按预期工作。

## 致谢

我要感谢 Brian Granger 和 Fernando Perez，Jupyter Notebook 的两位创始人，感谢他们的出色工作，以及整个 Python 社区，感谢他们的贡献使本书成为可能。Hans Petter Langtangen 是用于编写本文的 Doconce [1] 文档准备系统的作者。感谢 Geoffrey Poore [2] 在 `PythonTeX` 和 `LATEX` 方面的工作，这两项都是制作本书的关键技术。

## 参考文献

1.  H.P. Langtangen, DocOnce 标记语言。[`github.com/hplgit/doconce`](https://github.com/hplgit/doconce)
2.  G.M. Poore, Pythontex：使用 latex、python 等的可重复文档。Comput. Sci. Discov. **8**(1), 014010 (2015)

José Unpingco
美国加利福尼亚州圣地亚哥
2020 年 2 月


# 1. 基础编程

José Unpingco^(1)
(1) 美国加利福尼亚州圣地亚哥，加州大学
关键词：`Python`、`列表`、`字典`、`函数`、`Asyncio`、`异步`、`装饰器`、`生成器`

## 1.1 基础语言

在深入细节之前，最好先对 Python 有一个高层次的了解。这将改善你后续为自己的项目进行软件开发时的决策，尤其是当这些项目变得更大更复杂时。Python 源自一种名为 `ABC` 的语言，该语言于 1980 年代在荷兰开发，作为 `BASIC` 的替代品，旨在让科学家使用当时还很新的微型计算机。重要的推动力是让非专业科学家能够高效地使用这些新计算机。事实上，这种务实的方法一直延续到今天，Python 是 `ABC` 语言的直系后代。

Python 界有句名言——*因语言而来，因社区而留*。Python 是一个社区驱动的开源项目，因此没有企业实体为该语言做出自上而下的决策。这种方法似乎会导致混乱，但 Python 多年来受益于该语言创始人 Guido van Rossum 耐心而务实的领导。如今，自 Guido 退休后，一个独立的治理委员会接过了这一角色。语言的开放设计和源代码的质量使得 Python 多年来能够获得世界各地才华横溢的开发者的众多贡献，这体现在标准库的丰富性上。Python 还以拥有对新手友好的社区而闻名，因此很容易在网上找到关于 Python 入门的帮助。

该语言的务实性和社区的慷慨长期以来使 Python 成为开发 Web 应用程序的绝佳方式。在数据科学和机器学习出现之前，Python 社区中高达 80% 是 Web 开发人员。在过去的五年（截至本文撰写时），Web 开发人员和数据科学家的比例几乎持平。这就是为什么你在标准库中会发现很多 Web 协议和技术。



Python 是一种解释型语言，与 C 或 FORTRAN 等编译型语言相对。虽然两者都从源代码文件开始，但编译器会从头到尾检查源代码，并生成一个与系统特定库文件链接的可执行文件。一旦可执行文件创建完成，就不再需要编译器了。你可以直接在系统上运行该可执行文件。另一方面，像 Python 这样的解释型语言，你必须始终有一个正在运行的 Python 进程来执行代码。这是因为 Python 进程是其运行平台上的一个抽象，因此必须解释源代码中的指令才能在平台上执行它们。作为源代码与平台之间的中介，Python 解释器负责处理平台特定的问题。这样做的好处是，只要每个平台上都有一个可用的 Python 解释器，源代码就可以在不同的平台上运行。这使得 Python 源代码具有跨平台的可移植性，因为平台特定的细节由各自的 Python 解释器处理。跨平台的可移植性是 Python 的一个关键优势，尤其是在早期。回到编译型语言，由于平台特定的细节被嵌入到可执行文件中，可执行文件就与特定平台以及已链接到该可执行文件的特定库绑定在一起。这使得这些代码的可移植性不如 Python，但由于编译器能够链接到特定平台，它可以选择利用平台特定的优化和库。此外，编译器可以研究源代码文件并应用编译器级别的优化，从而加速生成的可执行文件。概括来说，这些就是解释型语言和编译型语言之间的主要区别。我们稍后会看到，在这两种极端之间，有许多折衷方案用于加速 Python 代码。

有时人们说 Python 与编译型语言相比*很慢*，根据我们上面讨论的差异，这可能是意料之中的，但这实际上取决于计时从哪里开始。如果你开始计时时考虑的是开发人员的时间，而不仅仅是代码运行时间，那么 Python 显然更快，仅仅因为开发迭代周期不需要繁琐的编译和链接步骤。此外，Python 比编译型语言更容易使用，因为许多棘手的元素（如内存管理）都是自动处理的。Python 快速的周转时间是产品开发的一个主要优势，因为产品开发需要快速迭代。另一方面，计算密集型且必须在专用硬件上运行的代码不是 Python 的良好用例。这些包括求解并行微分方程组、模拟大规模流体力学或其他大规模物理计算。请注意，Python *确实*用于此类场景，但主要用于调度这些计算或处理生成的数据。

### 1.1.1 入门

你与 Python 解释器的主要接口是命令行。你可以在终端中输入 `python`，你应该会看到类似以下的内容，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figa_HTML.png](img/463775_1_En_1_Figa_HTML.png)

其中包含许多有用的信息，包括 Python 的版本及其来源。这很重要，因为有时 Python 解释器被编译为允许快速访问某些首选模块（即 `math` 模块）。我们将在讨论 Python 模块时进一步探讨这一点。

### 1.1.2 保留关键字

尽管 Python 不会阻止你，但不要将这些用作变量或函数名。![../images/463775_1_En_1_Chapter/463775_1_En_1_Figb_HTML.png](img/463775_1_En_1_Figb_HTML.png)这些也不行![../images/463775_1_En_1_Chapter/463775_1_En_1_Figc_HTML.png](img/463775_1_En_1_Figc_HTML.png)

例如，一个常见的错误是赋值 `sum=10`，而没有意识到现在 Python 的 `sum()` 函数不再可用。

### 1.1.3 数字

Python 具有常识性的数字处理能力。注释字符是井号（`#`）符号。![../images/463775_1_En_1_Chapter/463775_1_En_1_Figd_HTML.png](img/463775_1_En_1_Figd_HTML.png)请注意，Python 2 中的除法是整数除法，而在 Python 3 中是浮点除法，`//` 符号提供整数除法。Python 是*动态*类型的，因此我们可以在不声明 `width` 和 `height` 类型的情况下进行以下赋值。![../images/463775_1_En_1_Chapter/463775_1_En_1_Fige_HTML.png](img/463775_1_En_1_Fige_HTML.png)最好将赋值视为在内存中标记值。因此，`width` 是数字 20 的一个标签。这在后面会更有意义。^(¹)自 Python 3.8 起，*海象*赋值运算符允许赋值本身具有被赋值的值，如下所示，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figf_HTML.png](img/463775_1_En_1_Figf_HTML.png)该运算符还有许多其他微妙的用途，引入它是为了在某些情况下提高可读性。你也可以以常识性的方式在数值类型之间进行转换：![../images/463775_1_En_1_Chapter/463775_1_En_1_Figg_HTML.png](img/463775_1_En_1_Figg_HTML.png)

重要的是，Python 整数具有任意长度，可以处理极大的整数。这是因为它们在内部存储为数字列表。这意味着，与具有固定位长的 Numpy 整数相比，它们的处理速度较慢，前提是整数可以放入分配的内存中。

**编程提示：IPython**

默认的 Python 解释器很有用，你应该熟悉它，但 IPython 解释器^(²)是一个有用的扩展，它提供了诸如复杂的制表符补全和许多其他便利功能，使得在终端中使用 Python 更容易。

### 1.1.4 复数

Python 对复数有基本的支持。![../images/463775_1_En_1_Chapter/463775_1_En_1_Figh_HTML.png](img/463775_1_En_1_Figh_HTML.png)

不过，我们通常使用 Numpy 来处理复数。

### 1.1.5 字符串



# Python 字符串处理与基本数据结构

## 字符串处理

Python 中的字符串处理非常成熟且高度优化。我们在此只介绍要点。首先，单引号或双引号定义字符串，单引号和双引号之间没有优先级关系。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figi_HTML.png](img/463775_1_En_1_Figi_HTML.png)

Python 字符串具有 C 风格的转义字符，用于表示换行、制表符等。以这种方式定义的字符串字面量默认使用 UTF-8 编码，而不是像 Python 2 那样使用 ASCII。三单引号（`'`）或三双引号（`"`）表示一个包含嵌入换行符或其他引号的块。这对于我们将要讨论的函数文档字符串（docstrings）尤为重要。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figj_HTML.png](img/463775_1_En_1_Figj_HTML.png)

字符串可以通过单引号或双引号前的字符进行控制。例如，请参见下面每个步骤的注释（`#`）：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figk_HTML.png](img/463775_1_En_1_Figk_HTML.png)

请注意，f-string 会求值（即*插值*）当前作用域中的 Python 变量。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figl_HTML.png](img/463775_1_En_1_Figl_HTML.png)

注意，f-string 在运行时才会解析，因为它必须解析嵌入的变量。这意味着你*不能*将 f-string 用作文档字符串。重要的是，Python 字符串是*不可变的*，这意味着一旦创建了字符串，就*不能*就地更改它。例如：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figm_HTML.png](img/463775_1_En_1_Figm_HTML.png)

这意味着你必须创建新字符串来进行此类更改。

## 字符串与字节

在 Python 3 中，字符串字面量的默认编码是 UTF-8。需要记住的主要一点是，字节和字符串现在是不同的对象，这与 Python 2 中两者都派生自 `basestring` 不同。例如，给定以下 unicode 字符串：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fign_HTML.png](img/463775_1_En_1_Fign_HTML.png)

请注意字节和字符串之间的区别。我们可以使用 `decode` 将字节转换为字符串：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figo_HTML.png](img/463775_1_En_1_Figo_HTML.png)

一个重要的结果是，你不能像下面这样追加字符串和字节：`u"hello"+b"goodbye"`。这在 Python 2 中可以正常工作，因为字节会自动使用 ASCII 解码，但这在 Python 3 中不再有效。要获得此行为，你必须显式解码/编码。例如：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figp_HTML.png](img/463775_1_En_1_Figp_HTML.png)

## 字符串切片

Python 是一种从零开始索引的语言（类似于 C）。冒号（`:`）字符表示切片。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figq_HTML.png](img/463775_1_En_1_Figq_HTML.png)

## 字符串操作

一些基本的数值运算也适用于字符串。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figr_HTML.png](img/463775_1_En_1_Figr_HTML.png)

Python 有一个内置且功能强大的正则表达式模块（`re`）用于字符串操作。字符串替换会创建新字符串。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figs_HTML.png](img/463775_1_En_1_Figs_HTML.png)

## 字符串格式化

在 Python 中格式化字符串的方法*非常*多，但这里是最简单的一种，它遵循 C 语言的 `sprintf` 约定，并结合使用取模运算符 `%`。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figt_HTML.png](img/463775_1_En_1_Figt_HTML.png)

或者，你可以直接使用 `+` 连接它们：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figu_HTML.png](img/463775_1_En_1_Figu_HTML.png)

你可以使用字典进行格式化，如下所示：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figv_HTML.png](img/463775_1_En_1_Figv_HTML.png)

你可以使用字符串的 `format` 方法：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figw_HTML.png](img/463775_1_En_1_Figw_HTML.png)

`format` 的优点是你可以重用占位符，如下所示：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figx_HTML.png](img/463775_1_En_1_Figx_HTML.png)

以及我们上面讨论的 f-string 方法。

**编程提示：Python 2 字符串**

在 Python 2 中，默认字符串编码是 7 位 ASCII。字节和字符串之间没有区别。例如，你可以从二进制编码的 JPG 文件中读取，如下所示：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figy_HTML.png](img/463775_1_En_1_Figy_HTML.png)

这在 Python 2 中可以正常工作，但在 Python 3 中会抛出 `UnicodeDecodeError` 错误。要在 Python 3 中修复此问题，你必须使用 `rb` 二进制模式读取，而不是仅使用 `r` 文件模式。

## 基本数据结构

Python 提供了许多强大的数据结构。最强大和最基本的两个是列表和字典。数据结构和算法相辅相成。如果你不理解数据结构，那么你就无法有效地编写算法，反之亦然。从根本上说，数据结构为程序员提供了保证，如果按照约定的方式使用数据结构，这些保证将会得到满足。这些保证被称为数据结构的*不变量*。

### 列表

列表是一个保持顺序的通用容器，它实现了*序列*数据结构。列表的不变量是，索引一个非空列表将始终按*顺序*给你下一个有效元素。确实，列表是 Python 的主要有序数据结构。这意味着，如果你有一个顺序很重要的问题，那么你应该考虑列表数据结构。这将在以下示例中变得有意义。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figz_HTML.png](img/463775_1_En_1_Figz_HTML.png)

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaa_HTML.png](img/463775_1_En_1_Figaa_HTML.png)

**编程提示：列表排序**

内置函数 `sorted` 对列表进行排序：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figab_HTML.png](img/463775_1_En_1_Figab_HTML.png)

列表也可以使用 `sort()` 列表方法进行就地排序：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figac_HTML.png](img/463775_1_En_1_Figac_HTML.png)

两者都使用强大的 Timsort 算法。稍后，我们将看到这些排序函数的更多变体和用途。

现在我们已经了解了如何索引和使用列表，让我们谈谈它提供的不变量：只要你索引列表在其边界内，它就会提供列表的下一个有序元素。例如：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figad_HTML.png](img/463775_1_En_1_Figad_HTML.png)

请注意，列表数据结构在删除 10 后填补了空缺。这是列表数据结构为你做的额外工作，而无需显式编程。此外，列表元素可通过整数索引访问，整数具有自然顺序，因此列表也具有自然顺序。然而，维护不变量的工作并非没有代价。考虑以下情况：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figae_HTML.png](img/463775_1_En_1_Figae_HTML.png)



看起来无害？当然，对于小列表来说是的，但对于大列表则不然。这是因为为了维持不变性，列表必须将剩余元素向右移动（即内存复制），以容纳在开头添加的新元素。对于一个包含数百万个元素的大列表，并且在循环中操作，这可能会耗费大量时间。这就是为什么默认的 `append()` 和 `pop()` 列表方法在列表尾部操作，因为那里无需将元素向右移动。

## 元组

元组是 Python 中另一种通用的顺序容器，与列表非常相似，但它们是*不可变的*。元组由逗号分隔（括号是分组符号）。以下是一些示例，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaf_HTML.png](img/463775_1_En_1_Figaf_HTML.png)

拥有行为上（就索引而言）与列表相似的元组似乎有些冗余，但关键区别在于元组是不可变的，如上最后一行所示。不可变性的主要优势在于它为 Python 内存管理带来了更少的开销。从这个意义上说，它们更轻量级，并为传递元组的代码提供了稳定性。稍后，我们将在函数签名中看到这一点，这也是元组主要优势的体现。

### 编程提示：理解列表内存

Python 的 `id` 函数显示一个与给定变量内部引用对应的整数。早些时候，我们建议将变量赋值视为贴标签，因为在内部 Python 使用变量的 `id`，而不是其变量名/标签。![../images/463775_1_En_1_Chapter/463775_1_En_1_Figag_HTML.png](img/463775_1_En_1_Figag_HTML.png)这对于像列表这样的可变数据结构更为重要。考虑以下情况，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figah_HTML.png](img/463775_1_En_1_Figah_HTML.png)因为 `x` 和 `y` 只是同一个底层列表的两个标签，对其中一个标签的更改会影响*两个*列表。Python 在分配新内存方面天生吝啬，所以如果你想拥有两个内容相同但不同的列表，你可以强制复制，如下所示，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figai_HTML.png](img/463775_1_En_1_Figai_HTML.png)

### 元组解包

元组按顺序解包赋值，如下所示：,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaj_HTML.png](img/463775_1_En_1_Figaj_HTML.png)Python 3 可以使用 `*` 运算符分块解包元组，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figak_HTML.png](img/463775_1_En_1_Figak_HTML.png)注意变量 `z` 如何收集赋值中的剩余项。你也可以改变分块的顺序，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figal_HTML.png](img/463775_1_En_1_Figal_HTML.png)

这种解包有时被称为*解构*，或*splat*，以防你在其他地方看到这个术语。

## 字典

Python 字典是 Python 的核心，因为许多其他元素（例如，函数、类）都是围绕它们构建的。有效地编程 Python *意味着*有效地使用字典。字典是实现*映射*数据结构的通用容器，有时也称为哈希表或关联数组。字典需要一个键/值对，将键映射到值。![../images/463775_1_En_1_Chapter/463775_1_En_1_Figam_HTML.png](img/463775_1_En_1_Figam_HTML.png)花括号和冒号构成了字典。要从 `x` 字典中检索值，你必须用键索引它，如图所示，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figan_HTML.png](img/463775_1_En_1_Figan_HTML.png)让我们从一些基本语法开始。![../images/463775_1_En_1_Chapter/463775_1_En_1_Figao_HTML.png](img/463775_1_En_1_Figao_HTML.png)字典也可以使用 `dict` 内置函数创建，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figap_HTML.png](img/463775_1_En_1_Figap_HTML.png)

作为通用容器，字典可以包含其他字典、列表或其他 Python 类型。

### 编程提示：字典的并集

如果你想在一行中创建字典的并集怎么办？![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaq_HTML.png](img/463775_1_En_1_Figaq_HTML.png)

非常巧妙。

字典提供的不变性是，只要你提供一个有效的键，它就总是会检索到相应的值；或者，在赋值的情况下，可靠地存储值。回想一下，列表是*有序的*数据结构，这意味着当元素被索引时，可以通过前一个元素的相对偏移量找到下一个元素。这意味着这些元素在内存中是连续布局的。字典*没有*这个特性，因为它们会将值放在任何可以找到内存的地方，无论是否连续。这是因为字典不依赖相对偏移量进行索引，而是依赖哈希函数。考虑以下情况，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figar_HTML.png](img/463775_1_En_1_Figar_HTML.png)索引两个变量在两种情况下符号看起来相同，但过程不同。当给定一个键时，字典计算一个哈希函数，然后根据哈希函数将值存储在内存位置。什么是哈希函数？哈希函数接受一个输入，并被设计为以极高的概率返回一个对该键唯一的值。特别是，这意味着两个键不能有相同的哈希，或者等价地，不能在同一个内存位置存储不同的值。这里有两个几乎相同的键，但哈希值却非常不同。![../images/463775_1_En_1_Chapter/463775_1_En_1_Figas_HTML.png](img/463775_1_En_1_Figas_HTML.png)

然而，所有这些都是基于概率的。因为内存是有限的，哈希函数可能产生相同的值。这被称为*哈希冲突*，Python 实现了回退算法来处理这种情况。尽管如此，随着内存变得稀缺，特别是在小型平台上，如果你的代码使用许多大型字典，寻找合适的内存块可能会变得明显。

正如我们之前讨论的，从列表中间插入/删除元素会导致额外的内存移动，因为列表需要维持其不变性，但这*不会*发生在字典中。这意味着可以添加或删除元素，而无需任何额外的内存开销，除了计算哈希函数的成本（即，常数时间查找）。因此，字典是*不需要*排序的代码的理想选择。请注意，自 Python 3.6+ 起，字典是*有序的*，指的是项目插入字典的顺序。在 Python 2.7 中，这被称为 `collections.OrderedDict`，但在 Python 3.6+ 中已成为默认行为。

现在我们对字典的工作原理有了很好的了解，考虑哈希函数的输入：键。我们主要使用整数和字符串作为键，但任何不可变类型也可以使用，例如元组，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figat_HTML.png](img/463775_1_En_1_Figat_HTML.png)然而，如果你尝试使用可变类型作为键，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figau_HTML.png](img/463775_1_En_1_Figau_HTML.png)



让我们思考一下为什么会发生这种情况。请记住，哈希函数保证当给定一个键时，它总能检索到对应的值。假设在字典中使用可变键是*可能*的。在上面的代码中，我们可能会有 `hash(a) -> 132334`，例如，并假设值 10 被插入到该内存槽中。在代码的后面，我们可能会改变 `a` 的内容，比如 `a[0] = 3`。现在，由于哈希函数保证对不同的输入产生不同的输出，哈希函数的输出将*不同于* 132334，因此字典将无法检索到相应的值，这将违反其不变性。因此，我们得出了一个矛盾，解释了为什么字典键必须是不可变的。

## 集合

Python 通过 `set()` 数据结构提供了数学集合及相应的操作，它们基本上是没有值的字典。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figav_HTML.png](img/463775_1_En_1_Figav_HTML.png)

请注意，从 Python 3.6+ 开始，键可以用作集合对象，如下所示，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaw_HTML.png](img/463775_1_En_1_Figaw_HTML.png)

如果值是可哈希的，这也适用于字典项，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figax_HTML.png](img/463775_1_En_1_Figax_HTML.png)

一旦你创建了一个集合，你可以按照以下方式添加或删除单个元素：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figay_HTML.png](img/463775_1_En_1_Figay_HTML.png)

请记住，集合是无序的，你不能直接索引任何组成元素。此外，`subset()` 方法用于*真*子集，而不是部分子集。例如，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaz_HTML.png](img/463775_1_En_1_Figaz_HTML.png)

`issuperset` 也是类似的。集合在 Python 中非常适合快速查找，如下所示，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figba_HTML.png](img/463775_1_En_1_Figba_HTML.png)

即使对于大型集合，其工作速度也*非常*快。

### 1.1.6 循环和条件语句

Python 中有两种主要的循环结构：`for` 循环和 `while` 循环。`for` 循环的语法很直接：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbb_HTML.png](img/463775_1_En_1_Figbb_HTML.png)

注意末尾的冒号字符。这是提示你下一行应该缩进。在 Python 中，代码块通过空白缩进（推荐使用四个空格）来表示，这无论如何都使代码更具可读性。`for` 循环遍历迭代器提供的项目，在上面的例子中，迭代器是 `range(3)` 列表。Python 将可迭代的概念从循环结构中抽象出来，因此一些 Python 对象本身就是可迭代的，它们只是在等待像 `for` 或 `while` 循环这样的迭代提供者来启动它们。有趣的是，Python 有一个 `else` 子句，用于确定循环是否因 `break`^(³) 而退出。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbc_HTML.png](img/463775_1_En_1_Figbc_HTML.png)

`else` 块仅在循环未中断终止时执行。

`while` 循环具有类似的直接结构：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbd_HTML.png](img/463775_1_En_1_Figbd_HTML.png)

它也有一个相应的可选 `else` 块。同样，请注意冒号字符的存在提示要缩进下一行。`while` 循环将持续，直到布尔表达式（即 `i < 10`）求值为 `False`。让我们考虑 Python 中的布尔值和成员关系。

### 逻辑和成员关系

Python 是一种*真值*语言，意思是除了以下情况外，其他都是真的：

*   `None`

*   `False`

*   任何数字类型的零，例如，`0`、`0L`、`0.0`、`0j`。

*   任何空序列，例如，`''`、`()`、`[]`。

*   任何空映射，例如，`{}`。

*   用户定义类的实例，如果该类定义了 `__nonzero__()` 或 `__len__()` 方法，并且该方法返回整数零或 `bool` 值 `False`。

让我们尝试一些例子，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbe_HTML.png](img/463775_1_En_1_Figbe_HTML.png)

Python 在数值区间方面语法很简洁！

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbf_HTML.png](img/463775_1_En_1_Figbf_HTML.png)

你也可以使用析取（`or`）、否定（`not`）和合取（`and`）。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbg_HTML.png](img/463775_1_En_1_Figbg_HTML.png)

使用分组括号以提高可读性。你可以在可迭代对象上使用逻辑，如下所示：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbh_HTML.png](img/463775_1_En_1_Figbh_HTML.png)

不要对 Python 字符串使用相对比较（即 `'a' < 'b'`），这很难读。请改用字符串匹配操作（即 `==`）。成员测试使用 `in` 关键字。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbi_HTML.png](img/463775_1_En_1_Figbi_HTML.png)

如果你在数百万个元素上测试成员关系，使用 `set()` 比使用 `list()` *快得多*。例如，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbj_HTML.png](img/463775_1_En_1_Figbj_HTML.png)

`is` 关键字比相等性更强，因为它检查两个对象是否是*同一个*。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbk_HTML.png](img/463775_1_En_1_Figbk_HTML.png)

然而，`is` 检查每个项目的 `id`：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbl_HTML.png](img/463775_1_En_1_Figbl_HTML.png)

因此，以下惯用法很常见：`x is True`、`x is None`。请注意，`None` 是 Python 的单例。

### 条件语句

既然我们理解了布尔表达式，我们就可以使用 `if` 来构建条件语句。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbm_HTML.png](img/463775_1_En_1_Figbm_HTML.png)

有 `else` 和 `elif`，但没有 `switch` 语句。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbn_HTML.png](img/463775_1_En_1_Figbn_HTML.png)

有一个罕见的单行条件语句

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbo_HTML.png](img/463775_1_En_1_Figbo_HTML.png)

### 列表推导式

通过循环收集项目非常常见，以至于它在 Python 中形成了自己的惯用法。也就是说，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbp_HTML.png](img/463775_1_En_1_Figbp_HTML.png)

这可以缩写为列表推导式。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbq_HTML.png](img/463775_1_En_1_Figbq_HTML.png)

条件元素可以嵌入到列表推导式中。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbr_HTML.png](img/463775_1_En_1_Figbr_HTML.png)

这等同于以下内容，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbs_HTML.png](img/463775_1_En_1_Figbs_HTML.png)

这些推导式也适用于字典和集合。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbt_HTML.png](img/463775_1_En_1_Figbt_HTML.png)

### 1.1.7 函数



定义函数有两种常见方式。你可以使用`def`关键字，如下所示：
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbu_HTML.png](img/463775_1_En_1_Figbu_HTML.png)

请注意，你需要一个`return`语句和末尾的括号来调用函数。如果没有`return`语句，函数将返回`None`单例对象。函数是一等对象。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbv_HTML.png](img/463775_1_En_1_Figbv_HTML.png)

在 Python 的早期，这是一个关键特性，因为否则只能传递函数指针，而这些指针需要特殊处理。实际上，一等对象可以像任何其他 Python 对象一样被操作——它们可以被放入容器中并传递，无需任何特殊处理。

当然，我们想为函数提供参数。函数参数有两种类型：*位置*参数和*关键字*参数。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbw_HTML.png](img/463775_1_En_1_Figbw_HTML.png)

位置参数可以通过它们的名称来指定，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbx_HTML.png](img/463775_1_En_1_Figbx_HTML.png)

变量`x`和`y`可以按如下方式通过它们的位置来指定：
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figby_HTML.png](img/463775_1_En_1_Figby_HTML.png)

也可以使用名称而不是位置来指定，如下所示：
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbz_HTML.png](img/463775_1_En_1_Figbz_HTML.png)

关键字参数允许你指定默认值。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figca_HTML.png](img/463775_1_En_1_Figca_HTML.png)

你可以有多个指定的默认值，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcb_HTML.png](img/463775_1_En_1_Figcb_HTML.png)

### 编程提示：编写函数文档

尽可能为你的函数提供有意义的变量名、默认值以及文档字符串。这使得你的代码易于导航、理解和使用。

Python 使得使用*文档字符串*为函数包含文档变得容易。这使得`help`函数对函数更有用。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcc_HTML.png](img/463775_1_En_1_Figcc_HTML.png)

因此，通过使用有意义的参数和函数名，并在文档字符串中包含基本文档，你可以*极大地*提高 Python 函数的可用性。此外，建议将函数名设置为动词形式（例如，`get_this`、`compute_field`）。

除了使用`def`语句，你还可以使用`lambda`创建单行函数。这些有时被称为*匿名*函数。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcd_HTML.png](img/463775_1_En_1_Figcd_HTML.png)

作为一等对象，函数可以像任何其他 Python 对象一样被放入列表中，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figce_HTML.png](img/463775_1_En_1_Figce_HTML.png)

到目前为止，我们还没有很好地利用元组，但当与函数一起使用时，这些数据结构变得非常强大。这是因为它们允许你将函数参数与函数本身分离。这意味着你可以传递它们，构建函数参数，然后稍后用一个或多个函数执行它们。考虑以下函数，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcf_HTML.png](img/463775_1_En_1_Figcf_HTML.png)

元组前面的星号表示法将元组解包到函数签名中。我们已经见过这种元组的解包赋值。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcg_HTML.png](img/463775_1_En_1_Figcg_HTML.png)

这与解包到函数签名的行为相同。双星号表示法对关键字参数进行相应的解包，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figch_HTML.png](img/463775_1_En_1_Figch_HTML.png)

你可以同时使用两者：
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figci_HTML.png](img/463775_1_En_1_Figci_HTML.png)

### 函数变量作用域

函数或子函数内的变量对于各自的作用域是局部的。如果要在函数体内更改全局变量，则需要特殊处理。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcj_HTML.png](img/463775_1_En_1_Figcj_HTML.png)

### 函数关键字过滤

在末尾使用`**kwds`允许函数忽略未使用的关键字，同时过滤出它*确实*使用的关键字输入（使用函数签名）。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figck_HTML.png](img/463775_1_En_1_Figck_HTML.png)

这意味着你可以用未指定的关键字调用其中任何一个，例如
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcl_HTML.png](img/463775_1_En_1_Figcl_HTML.png)

而`zeta_variable`将因为没有函数使用它而被未使用地传递过去。因此，你可以在调用序列中注入另一个*确实*使用此变量的函数，而无需更改任何其他函数的调用签名。在使用 Python 包装其他代码时，以这种方式使用关键字参数非常常见。

因为这是一个如此棒且有用的 Python 特性，这里还有另一个例子，我们可以追踪每个函数签名是如何被满足的，以及其余的关键字参数是如何被传递过去的。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcm_HTML.png](img/463775_1_En_1_Figcm_HTML.png)

然后，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcn_HTML.png](img/463775_1_En_1_Figcn_HTML.png)

请注意每个函数的函数签名是如何被满足的，以及其余的关键字参数是如何被传递过去的。

Python 3 能够通过在函数签名中使用`*`符号来强制用户提供关键字参数，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figco_HTML.png](img/463775_1_En_1_Figco_HTML.png)

然后，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcp_HTML.png](img/463775_1_En_1_Figcp_HTML.png)

使用`*args`和`**kwargs`为函数参数提供了一个通用接口，但这些与集成的代码开发工具*配合不佳*，因为变量内省对这些函数签名不起作用。例如，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcq_HTML.png](img/463775_1_En_1_Figcq_HTML.png)

这使得函数需要自行处理参数，从而导致函数签名不清晰。你应该尽可能*避免*这种情况。



# 函数式编程惯用法

虽然不像 Haskell 那样是*真正的*函数式编程语言，但 Python 拥有实用的函数式编程惯用法。这些惯用法在 PySpark 等并行计算框架中变得尤为重要。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcr_HTML.png](img/463775_1_En_1_Figcr_HTML.png)

这会将给定的（lambda）函数应用于`range(10)`中的每个可迭代对象，但你必须将其转换为列表才能获得输出。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcs_HTML.png](img/463775_1_En_1_Figcs_HTML.png)

这与相应的列表推导式产生相同的输出，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figct_HTML.png](img/463775_1_En_1_Figct_HTML.png)

还有一个`reduce`函数，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcu_HTML.png](img/463775_1_En_1_Figcu_HTML.png)

请注意`functools.reduce`解决的递归问题，因为`functools.reduce`在 Python 中速度极快。例如，最小公倍数算法可以使用`functools.reduce`有效实现，如下所示：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcv_HTML.png](img/463775_1_En_1_Figcv_HTML.png)

## 编程提示：注意函数中的默认容器

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcw_HTML.png](img/463775_1_En_1_Figcw_HTML.png)

未指定的参数通常在函数签名中使用`None`处理，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcx_HTML.png](img/463775_1_En_1_Figcx_HTML.png)

代码的逻辑会解析缺失的项。

# 函数深入剖析

让我们通过一个例子来看看 Python 如何构建函数对象：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcy_HTML.png](img/463775_1_En_1_Figcy_HTML.png)

`foo`函数的`__code__`属性包含函数的内部信息。例如，`foo.__code__.co_argcount`显示`foo`函数的参数数量。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcz_HTML.png](img/463775_1_En_1_Figcz_HTML.png)

`co_varnames`属性以字符串元组的形式给出参数的名称，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figda_HTML.png](img/463775_1_En_1_Figda_HTML.png)

局部变量也包含在函数对象中。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdb_HTML.png](img/463775_1_En_1_Figdb_HTML.png)

回想一下，函数也可以使用`*args`来处理在函数定义时未指定的任意输入。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdc_HTML.png](img/463775_1_En_1_Figdc_HTML.png)

参数计数没有增加，因为`*args`是通过函数对象的`co_flags`属性处理的。这是一个位掩码，指示函数对象的其他方面。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdd_HTML.png](img/463775_1_En_1_Figdd_HTML.png)

请注意，第三位（即 2² 系数）为 1，这表示函数签名包含一个`*args`条目。在十六进制中，`0x01`掩码对应`co_optimized`（使用快速局部变量），`0x02`对应`co_newlocals`（为代码块创建新字典），`0x04`对应`co_varags`（具有`*args`），`0x08`对应`co_varkeywords`（函数签名中具有`**kwds`），`0x10`对应`co_nested`（嵌套函数作用域），最后`0x20`对应`co_generator`（函数是生成器）。

`dis`模块可以帮助解包函数对象。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figde_HTML.png](img/463775_1_En_1_Figde_HTML.png)

请注意，常量*不会*被编译成字节码，而是存储在函数对象中，然后在字节码中稍后引用。例如，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdf_HTML.png](img/463775_1_En_1_Figdf_HTML.png)

其中`None`单例在这里始终可用，以供函数使用。现在，我们可以使用`dis.dis`更详细地检查`co_code`属性中的字节码

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdg_HTML.png](img/463775_1_En_1_Figdg_HTML.png)

其中`LOAD_CONST`获取之前存储在函数中的常量，`LOAD_FAST`表示使用局部变量，其余部分不言自明。函数将默认值存储在`__defaults__`元组中。例如，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdh_HTML.png](img/463775_1_En_1_Figdh_HTML.png)

函数的作用域规则遵循局部（Local）、闭包（Enclosing）、全局（Global）、内置（Built-ins）的顺序（LEGB）。在函数体中，当 Python 遇到一个变量时，它首先检查它是否是局部变量（`co_varnames`），如果不是，则检查其余部分。这里有一个有趣的例子，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdi_HTML.png](img/463775_1_En_1_Figdi_HTML.png)

为什么会这样？让我们看看函数内部：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdj_HTML.png](img/463775_1_En_1_Figdj_HTML.png)

当 Python 尝试解析`x`时，它会检查它是否是局部变量，而它确实是，因为它出现在`co_varnames`中，但尚未对其赋值，因此会生成`UnboundLocalError`。

## 用于函数作用域的闭包

用于函数作用域的闭包更为复杂。考虑以下代码，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdk_HTML.png](img/463775_1_En_1_Figdk_HTML.png)

我们之前看到了这个错误。让我们检查函数对象，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdl_HTML.png](img/463775_1_En_1_Figdl_HTML.png)

这意味着内部函数认为这些变量是它自己的局部变量，而实际上它们存在于外部函数的作用域中。我们可以使用`nonlocal`关键字来修复这个问题。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdm_HTML.png](img/463775_1_En_1_Figdm_HTML.png)

如果你回去检查`co_varnames`属性，你会发现它是空的。内部函数中的`co_freevars`包含非局部变量的信息，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdn_HTML.png](img/463775_1_En_1_Figdn_HTML.png)

这样内部函数就知道这些变量在外部作用域中是什么。外部函数也通过`co_cellvars`属性知道哪些变量在嵌套函数中被使用。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdo_HTML.png](img/463775_1_En_1_Figdo_HTML.png)

因此，这种闭包关系是双向的。

# 函数栈帧

嵌套的 Python 函数被放入栈中。例如，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdp_HTML.png](img/463775_1_En_1_Figdp_HTML.png)

因此，当调用`goo`时，它会调用`foo`，使得`foo`在栈中位于`goo`之上。*栈帧*是维护程序作用域和执行状态信息的数据结构。因此，在这个例子中，每个函数有两个帧，`foo`位于栈的最顶层。

我们可以通过栈帧使用以下方式检查内部执行状态，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdq_HTML.png](img/463775_1_En_1_Figdq_HTML.png)



其中，`depth` 是调用栈顶以下的调用深度，0 对应当前帧。帧对象包含当前作用域中的局部变量（`frame.f_locals`）和当前模块中的全局变量（`frame.f_globals`）。请注意，局部变量和全局变量也可以通过内置函数 `locals()` 和 `globals()` 访问。帧对象还具有 `f_lineno`（当前行号）、`f_trace`（跟踪函数）和 `f_back`（对前一帧的引用）属性。在未处理的异常期间，Python 会使用 `f_back` 向后导航以显示栈帧。重要的是要删除帧对象，否则存在创建引用循环的风险。

栈帧还包含 `frame.f_code`，即可执行的字节码。这与函数对象不同，因为它不包含对全局执行环境的相同引用。例如，可以使用内置函数 `compile` 创建一个代码对象。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdr_HTML.png](img/463775_1_En_1_Figdr_HTML.png)

请注意，`eval` 会计算代码对象的表达式。代码对象包含 `co_filename`（创建时的文件名）、`co_name`（函数/模块名称）、`co_varnames`（变量名）和 `co_code`（编译后的字节码）属性。

## 编程提示：函数中的断言

编写清晰且可重用的函数是高效 Python 编程的基础。大幅提升函数可靠性和可重用性的最简单方法是在代码中加入 `assert` 语句。如果条件为假，这些语句会引发 `AssertionError`，并提供了一种确保函数按预期运行的好方法。请看以下示例，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figds_HTML.png](img/463775_1_En_1_Figds_HTML.png)
如果函数的意图是处理数值输入，那么 `foo('x')` 就会悄然通过，但它仍然是有效的 Python 代码。这被称为 *fail-through*，是动态类型最隐蔽的副作用。一个快速的修复方法是像下面这样断言输入，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdt_HTML.png](img/463775_1_En_1_Figdt_HTML.png)

现在，该函数被限制为只能处理整数输入，否则将引发 `AssertionError`。除了检查类型，`assert` 语句还可以通过检查中间计算结果是否始终为正、总和为一或其他条件，来确保函数的业务逻辑。此外，`python` 命令行有一个开关，可以在需要时关闭 `assert` 语句；但你的 `assert` 语句不应过于复杂，而应为意外用法提供一个后备方案。将 `assert` 语句视为预置的调试器断点，以备后用。

清晰且富有表达力的函数是扎实 Python 编程的标志。使用清晰的变量和函数名，并附上相应的详细文档字符串，意味着你的函数用户（包括未来的你自己）会感谢你。一个好的经验法则是，你的文档字符串应该比函数体*更长*。如果不是，那么将你的函数分解成更小的部分。有关优秀 Python 代码的示例，请查看 networkx ^(⁴) 项目。

## 惰性求值与函数签名

考虑以下函数，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdu_HTML.png](img/463775_1_En_1_Figdu_HTML.png)
请注意，当你定义这个函数时，解释器不会报错，即使变量 `a` 未定义。它只会在你尝试运行函数时才报错。这是因为 Python 函数是惰性求值的，这意味着函数体只在被调用时才被处理。因此，函数在尝试在命名空间中查找变量 `a` 之前，并不知道缺少该变量。尽管函数体是惰性求值的，但函数签名是立即求值的。考虑以下实验，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdv_HTML.png](img/463775_1_En_1_Figdv_HTML.png)

请注意，`foo` 没有被调用，但 `report()` 被调用了，因为它出现在 `foo` 的函数签名中。

### 1.1.8 文件输入/输出

使用 Python 读写文件非常直接。相同的模式也适用于写入其他对象，如套接字。以下是 Python 中获取文件 I/O 的传统方式。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdw_HTML.png](img/463775_1_En_1_Figdw_HTML.png)
一旦你有了文件句柄，就可以使用 `seek()` 等方法在文件中移动指针。`with` 语句会自动处理关闭文件，而无需显式调用，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdx_HTML.png](img/463775_1_En_1_Figdx_HTML.png)

主要优点是文件会在代码块结束时自动关闭，这意味着你不必稍后记得使用 `f.close` 来关闭它。简而言之，当进入 `with` 块时，Python 运行 `f.__enter__` 方法来打开文件，然后在块结束时运行 `f.__exit__` 方法。`with` 语句也适用于其他遵循此协议的兼容对象和上下文管理器。^(⁵)

请注意，对于写入非文本文件，你应该使用上述的 `rb`（读取二进制）和 `wb`（写入二进制）等效模式。你也可以使用 `open` 函数指定文件编码。

## 编程提示：其他 I/O 模块

Python 有许多工具用于处理不同粒度级别的文件 I/O。`struct` 模块适用于纯粹的二进制读写。`mmap` 模块对于绕过文件系统并使用虚拟内存进行快速文件访问很有用。`StringIO` 模块允许将字符串作为文件进行读写。

## 序列化：保存复杂对象

序列化意味着打包 Python 对象，以便在独立的 Python 进程或独立的计算机之间传输，例如通过网络套接字。Python 的多平台特性意味着无法保证 Python 对象的底层属性（例如，在平台类型或 Python 版本之间）保持一致。

在绝大多数情况下，以下方法将有效。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdy_HTML.png](img/463775_1_En_1_Figdy_HTML.png)

## 编程提示：通过套接字进行序列化

你也可以序列化字符串，并通过创建中间文件、使用套接字或其他协议来传输它们。

## 对函数进行 Pickling

函数的内部状态及其与创建它的 Python 进程的连接方式使得对函数进行 pickling 变得棘手。与 Python 中的一切一样，根据你的用例，有办法解决这个问题。一个想法是使用 `marshal` 模块将函数对象转储为二进制格式，将其写入文件，然后使用 `types.FunctionType` 在另一端重建它。这种技术的缺点是它可能不兼容不同的主要 Python 版本，即使它们都是 CPython 实现。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdz_HTML.png](img/463775_1_En_1_Figdz_HTML.png)
然后在远程进程中（传输 `code_string` 之后）：
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figea_HTML.png](img/463775_1_En_1_Figea_HTML.png)

## 编程提示：Dill Pickles



`dill` 模块可以序列化函数并处理所有这些复杂情况。然而，`import dill` 会从那一刻起劫持*所有*序列化操作。若想在不发生劫持的情况下，使用 `dill` 进行更细粒度的序列化控制，请在导入 `dill` 后执行 `dill.extend(False)`。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeb_HTML.png](img/463775_1_En_1_Figeb_HTML.png)

### 1.1.9 处理错误

这正是 Python 真正大放异彩的地方。其核心理念是“请求原谅，而非许可”。以下是基本模板。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figec_HTML.png](img/463775_1_En_1_Figec_HTML.png)

上述 `except` 代码块将捕获并处理 `try` 代码块中抛出的任何类型的异常。Python 提供了大量内置异常供你捕获，并且在需要时，你也可以创建自己的异常。除了捕获异常，你还可以使用 `raise` 语句抛出自己的异常。还有一个 `assert` 语句，如果断言时某些语句不为 `True`，它也可以抛出异常（稍后详述）。

以下是一些展示 Python 异常处理能力的示例。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figed_HTML.png](img/463775_1_En_1_Figed_HTML.png)

异常可以非常具体，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figee_HTML.png](img/463775_1_En_1_Figee_HTML.png)

捕获的异常会改变代码的执行流程，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figef_HTML.png](img/463775_1_En_1_Figef_HTML.png)

`try` 代码块中异常的顺序很重要，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeg_HTML.png](img/463775_1_En_1_Figeg_HTML.png)

代码块可以嵌套，但如果嵌套超过两层，通常意味着代码整体结构不佳。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeh_HTML.png](img/463775_1_En_1_Figeh_HTML.png)

`finally` 子句总会执行。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figei_HTML.png](img/463775_1_En_1_Figei_HTML.png)

异常可以分组在元组中，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figej_HTML.png](img/463775_1_En_1_Figej_HTML.png)

虽然你可以用一个不带限定条件的 `except` 行捕获*任何*异常，但这不会告诉你具体抛出了什么异常，不过你可以使用 `Exception` 来揭示它。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figek_HTML.png](img/463775_1_En_1_Figek_HTML.png)

**编程技巧：使用异常控制函数递归**

如前所述，嵌套的函数调用会导致更多的栈帧，最终会达到递归限制。例如，以下递归函数在 `n` 足够大时最终会失败。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figel_HTML.png](img/463775_1_En_1_Figel_HTML.png)

Python 异常可用于阻止更多帧堆积在栈上。以下 `Recurse` 是 `Exception` 的一个子类，除了保存参数外几乎没做其他事情。`recurse` 函数的关键在于它抛出了 `Recurse` 异常，这会在被调用时停止栈的增长。这两个定义的目的是创建一个 `tail_recursive` 装饰器，真正的递归工作在其中发生。该装饰器返回一个函数，该函数内嵌一个无限的 `while` 循环，只有当被装饰的函数在不触发额外递归步骤的情况下终止时，循环才能退出。否则，被装饰函数的输入参数会被传递下去，而这些输入参数实际上保存了递归计算的中间值。这种技术绕过了 Python 内置的递归限制，并且可以作为*任何*使用输入参数存储中间值的递归函数的装饰器。^⁶

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figem_HTML.png](img/463775_1_En_1_Figem_HTML.png)

### 1.1.10 需要掌握的 Python 强大特性

使用这些 Python 内置功能表明你的 Python 编码技巧已臻成熟。

#### `zip` 函数

Python 有一个内置的 `zip` 函数，可以成对地组合可迭代对象。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figen_HTML.png](img/463775_1_En_1_Figen_HTML.png)

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeo_HTML.png](img/463775_1_En_1_Figeo_HTML.png)

更巧妙的是使用 `*` 操作来反转此操作，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figep_HTML.png](img/463775_1_En_1_Figep_HTML.png)

与 `dict` 结合使用时，`zip` 提供了一种构建 Python 字典的强大方法，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeq_HTML.png](img/463775_1_En_1_Figeq_HTML.png)

#### `max` 函数

`max` 函数返回序列中的最大值。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figer_HTML.png](img/463775_1_En_1_Figer_HTML.png)

如果序列中的元素是元组，则使用元组中的*第一个*元素进行排序。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figes_HTML.png](img/463775_1_En_1_Figes_HTML.png)

此函数接受一个 `key` 参数，用于控制序列中元素的评估方式。例如，我们可以基于元组中的第二个元素进行排序，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figet_HTML.png](img/463775_1_En_1_Figet_HTML.png)

`key` 参数同样适用于 `min` 和 `sorted` 函数。



# with 语句

为后续代码设置上下文！

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeu_HTML.png](img/463775_1_En_1_Figeu_HTML.png)

最常见的是，`with` 语句与文件一起使用：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figev_HTML.png](img/463775_1_En_1_Figev_HTML.png)

这是打开和关闭文件的更好方式，它使得在完成操作后更不容易忘记关闭文件。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figew_HTML.png](img/463775_1_En_1_Figew_HTML.png)

## 用于快速构建上下文的 contextlib

`contextlib` 模块使得快速创建上下文管理器变得非常容易。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figex_HTML.png](img/463775_1_En_1_Figex_HTML.png)

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figey_HTML.png](img/463775_1_En_1_Figey_HTML.png)

## Python 内存管理

之前，我们使用了 `id` 函数来获取每个 Python 对象的唯一标识符。在 CPython 实现中，这实际上是对象的内存地址。Python 中的任何对象都有一个*引用计数器*，用于跟踪指向它的标签。我们在之前讨论具有不同标签（即变量名）的列表时已经看到了这一点。当没有更多标签指向给定对象时，该对象的内存就会被释放。这对于可以生成循环引用的容器对象来说效果不佳。例如，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figez_HTML.png](img/463775_1_En_1_Figez_HTML.png)

在这种情况下，引用计数器永远不会递减到零并被释放。为了应对这种情况，Python 实现了一个垃圾回收器，它会定期停止主线程的执行，以查找并移除任何此类引用。以下代码使用了强大的 `ctypes` 模块来直接访问 CPython 中 `object.h` 的 C 结构体中的引用计数器字段。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfa_HTML.png](img/463775_1_En_1_Figfa_HTML.png)

让我们回到我们的例子，看看指向标记为 `x` 的列表的引用数量。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfb_HTML.png](img/463775_1_En_1_Figfb_HTML.png)

现在，在我们创建了循环引用之后，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfc_HTML.png](img/463775_1_En_1_Figfc_HTML.png)

即使删除 `x` 也无济于事，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfd_HTML.png](img/463775_1_En_1_Figfd_HTML.png)

我们可以使用以下方法强制垃圾回收器工作，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfe_HTML.png](img/463775_1_En_1_Figfe_HTML.png)

这样我们最终就可以摆脱那个 `x` 列表。重要的是，你*不应该*需要手动触发垃圾回收器，因为 Python 会决定何时高效地执行此操作。这些算法的一个关键方面是容器是否可变。因此，从垃圾回收的角度来看，使用元组比使用列表更好，因为元组不需要像普通列表那样被垃圾回收器监管。

### 1.1.11 生成器

生成器提供了即时、内存高效的容器。

*   生成按需提供的值流

*   仅在 `next()` 时执行

*   `yield()` 函数产生一个值，但会保存函数的状态以供后续使用

*   只能使用一次（即，第一次使用后不可重用）

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figff_HTML.png](img/463775_1_En_1_Figff_HTML.png)

清空生成器会引发 `StopIteration` 异常。下一个代码块中发生了什么？

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfg_HTML.png](img/463775_1_En_1_Figfg_HTML.png)

问题在于生成器没有被保存到一个变量中，以便存储生成器的当前状态。因此，上面的代码在每一行都创建了一个*新的*生成器，这使得每一行的迭代都从头开始。你也可以直接迭代这些生成器：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfh_HTML.png](img/463775_1_En_1_Figfh_HTML.png)

生成器维护一个内部状态，可以在 `yield` 之后返回到该状态。这意味着生成器可以从它们停止的地方继续执行。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfi_HTML.png](img/463775_1_En_1_Figfi_HTML.png)

生成器可以实现具有无限循环的算法。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfj_HTML.png](img/463775_1_En_1_Figfj_HTML.png)

你也可以通过将 `yield` 放在等号的右侧，向现有的生成器发送 `send()` 数据，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfk_HTML.png](img/463775_1_En_1_Figfk_HTML.png)

这些也可以链接在一起：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfl_HTML.png](img/463775_1_En_1_Figfl_HTML.png)

生成器也可以通过将方括号表示法更改为圆括号来创建为列表推导式。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfm_HTML.png](img/463775_1_En_1_Figfm_HTML.png)

现在，`x` 是一个生成器。`itertools` 模块对于有效使用生成器至关重要。例如，我们可以克隆生成器，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfn_HTML.png](img/463775_1_En_1_Figfn_HTML.png)

这种延迟执行方法在处理大型数据集时变得特别有用。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfo_HTML.png](img/463775_1_En_1_Figfo_HTML.png)

请注意，`y` 也是一个生成器，并且尚未进行任何计算。你也可以使用 `it.starmap` 将函数映射到序列上。

## 从生成器中 yield

以下惯用法常用于迭代生成器，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfp_HTML.png](img/463775_1_En_1_Figfp_HTML.png)

然后你可以将生成器 `x` 传入 `foo`，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfq_HTML.png](img/463775_1_En_1_Figfq_HTML.png)

使用 `yield from`，这可以在一行内完成

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfr_HTML.png](img/463775_1_En_1_Figfr_HTML.png)

然后，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfs_HTML.png](img/463775_1_En_1_Figfs_HTML.png)

然而，`yield from` 还能做更多事情。假设我们有一个接收数据的生成器/协程。



让我们看看这是如何工作的。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figft_HTML.png](img/463775_1_En_1_Figft_HTML.png)

如果你有一个函数组合，并且你想将发送的值传递到嵌入的协程中，该怎么办？

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfu_HTML.png](img/463775_1_En_1_Figfu_HTML.png)

那么，我们可以这样做，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfv_HTML.png](img/463775_1_En_1_Figfv_HTML.png)

注意发送的值是如何直接传递到嵌入的协程中的。为了好玩，我们可以将其包装两次，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfw_HTML.png](img/463775_1_En_1_Figfw_HTML.png)

既然我们知道它是如何工作的，包装器可以缩写为以下形式

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfx_HTML.png](img/463775_1_En_1_Figfx_HTML.png)

并且一切都会以相同的方式工作（试试看！）。此外，这会以同样的透明度自动处理嵌入的错误。一个有用的例子是你想要展平一个嵌入容器列表的情况，比如

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfy_HTML.png](img/463775_1_En_1_Figfy_HTML.png)

还有另一种用于生成器的语法，它使得同时发送/接收成为可能。我们之前的 `accumulate` 函数有一个明显的问题，就是你无法接收到累加的值。这可以通过更改之前代码中的一行来解决，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfz_HTML.png](img/463775_1_En_1_Figfz_HTML.png)

然后，我们可以这样做，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figga_HTML.png](img/463775_1_En_1_Figga_HTML.png)

注意它返回了零。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgb_HTML.png](img/463775_1_En_1_Figgb_HTML.png)

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgc_HTML.png](img/463775_1_En_1_Figgc_HTML.png)

### 1.1.12 装饰器

装饰器是将函数转换为函数的函数。这听起来有些冗余，但事实证明它对于组合不同的概念非常有用。在下面的代码中，注意 `my_decorator` 的输入是一个函数。因为我们不知道该函数的输入参数，所以我们必须使用 `args` 和 `kwargs` 将它们传递到函数体中定义的 `new_function` 中。然后，在 `new_function` 内部，我们显式调用输入函数 `fn` 并传入这些参数。最重要的一行是最后一行，我们返回在 `my_decorator` 函数体内定义的函数。因为该函数包含了对 `fn` 的显式调用，所以它复制了 `fn` 的功能，但我们可以在 `new_function` 的函数体内自由地执行其他任务。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgd_HTML.png](img/463775_1_En_1_Figgd_HTML.png)

在上面的输出中，注意 `goo` 忠实地再现了 `goo`，但带有我们放入 `new_function` 函数体中的额外输出。重要的思想是，无论我们在装饰器中构建了什么新功能，它都应该与输入函数的业务逻辑*正交*。否则，输入函数的特性会混入装饰器中，这会使调试和理解变得困难。以下 `log_arguments` 装饰器是这一原则的一个好例子。假设我们想监控一个函数的输入参数。`log_arguments` 装饰器会额外打印出输入函数的输入参数，但*不会*干扰该底层函数的业务逻辑。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figge_HTML.png](img/463775_1_En_1_Figge_HTML.png)

你可以使用 `@` 语法将装饰器堆叠在函数定义之上。其优点是你可以保留原始函数名，这意味着下游用户不必跟踪函数的另一个装饰版本。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgf_HTML.png](img/463775_1_En_1_Figgf_HTML.png)

装饰器对于缓存非常有用，可以避免重新计算昂贵的函数值，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgg_HTML.png](img/463775_1_En_1_Figgg_HTML.png)

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgh_HTML.png](img/463775_1_En_1_Figgh_HTML.png)

`simple_cache` 装饰器运行输入函数，但随后将每个输出存储在 `cache` 字典中，键对应于函数输入。然后，如果使用相同的输入再次调用该函数，则相应的函数值*不会*重新计算，而是从缓存中检索，如果输入函数计算时间很长，这可以非常高效。这种模式非常常见，现在已包含在 Python 标准库的 `functools.lru_cache` 中。

**编程提示：装饰器模块**

一些 Python 模块以装饰器的形式分发（例如，用于创建命令行界面的 `click` 模块），以便在不更改源代码的情况下轻松添加新功能。其思想是，无论装饰器提供什么新功能，它都应该与被装饰函数的业务逻辑不同。这*分离了*装饰器和被装饰函数之间的关注点。

装饰器对于在线程中执行某些函数也很有用。回想一下，线程是一组 CPU 可以与父进程分开运行的指令。以下装饰器将一个函数包装为在单独的线程中运行。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgi_HTML.png](img/463775_1_En_1_Figgi_HTML.png)

`functools` 模块中的 `wrap` 函数可以固定函数签名。当你有一个小的副任务（如通知）想要在主线程之外运行时，这个装饰器很有用。让我们编写一个简单的函数来执行一些假的*工作*。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgj_HTML.png](img/463775_1_En_1_Figgj_HTML.png)

考虑以下代码块：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgk_HTML.png](img/463775_1_En_1_Figgk_HTML.png)

使用装饰器，我们可以创建该函数的异步版本：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgl_HTML.png](img/463775_1_En_1_Figgl_HTML.png)

使用上面相同的语句块，我们得到以下打印输出序列：

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgm_HTML.png](img/463775_1_En_1_Figgm_HTML.png)

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgn_HTML.png](img/463775_1_En_1_Figgn_HTML.png)

注意，代码块中的最后一个打印语句实际上在各个函数完成*之前*就执行了。这是因为主线程处理这些打印语句，而单独的线程则休眠不同的时间。换句话说，在第一个例子中，最后一条语句被前面的语句*阻塞*，必须等待它们完成才能执行最后的打印。在第二种情况下，没有阻塞，所以它可以立即执行到最后一条语句，而其他工作则在单独的线程中继续进行。

装饰器的另一个常见用途是创建*闭包*。例如，

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgo_HTML.png](img/463775_1_En_1_Figgo_HTML.png)



在这种情况下，请注意嵌入的 `goo` 函数需要一个在其函数签名中未定义的参数 `a`。因此，`foo` 函数会如图所示制造出嵌入式 `goo` 函数的不同版本。例如，假设你有许多用户，他们拥有不同的证书来访问通过 `goo` 可访问的数据。那么 `foo` 可以将这些证书闭包在 `goo` 中，这样每个用户实际上都拥有自己版本的 `goo` 函数，其中包含了相应的嵌入证书。这简化了代码，因为 `goo` 的业务逻辑和函数签名无需改变，并且当 `goo` 超出作用域时，证书会自动消失。

**编程提示：Python 线程**

Python 中的线程主要用于使应用程序保持响应。例如，如果你有一个包含大量按钮的图形用户界面（GUI），并且希望应用程序在点击每个按钮时都能做出反应，即使应用程序本身正忙于渲染显示，那么线程就是合适的工具。再举一个例子，假设你正在从多个网站下载文件，那么为每个网站使用单独的线程是合理的，因为每个网站上内容的可用性会有所不同。这是你无法提前预知的。

线程和进程之间的主要区别在于，进程拥有自己独立的资源。C 语言实现的 Python（即 CPython）实现了一个全局解释器锁（GIL），以防止线程争夺内部数据结构。因此，GIL 采用了一种粗粒度的锁定机制，即在任何时刻只有一个线程可以访问资源。GIL 从而简化了线程编程，因为同时运行多个线程需要复杂的簿记工作。GIL 的缺点是你无法同时运行多个线程来加速计算密集型任务。请注意，某些 Python 的替代实现（如 IronPython）使用的是更细粒度的线程设计，而不是 GIL 方法。

最后一点，在具有多个核心的现代系统上，多个线程实际上可能会使事情变慢，因为操作系统可能不得不在不同的核心之间切换线程。这在线程切换机制中产生了额外的开销，最终导致速度变慢。CPython 在字节码级别实现了 GIL，这意味着不同线程的字节码指令被禁止同时执行。

### 1.1.13 迭代与可迭代对象

迭代器允许对循环结构进行更精细的控制。![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgp_HTML.png](img/463775_1_En_1_Figgp_HTML.png)上面的 `hasattr` 检查是检查给定对象是否可迭代的传统方法。以下是现代方法，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgq_HTML.png](img/463775_1_En_1_Figgq_HTML.png)你也可以将 `iter( )` 与函数一起使用来创建哨兵值，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgr_HTML.png](img/463775_1_En_1_Figgr_HTML.png)

你可以将其与文件对象 `f` 一起使用，例如 `iter( f.readline,’’)`，它将从文件中读取行直到文件末尾。

**枚举**
标准库有一个 `enum` 模块来支持枚举。枚举意味着将符号名称绑定到唯一的常量值。例如，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgs_HTML.png](img/463775_1_En_1_Figgs_HTML.png)一旦定义了这些，尝试更改它们将引发 `AttributeError`。可以提取名称和值，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgt_HTML.png](img/463775_1_En_1_Figgt_HTML.png)枚举可以被迭代，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgu_HTML.png](img/463775_1_En_1_Figgu_HTML.png)枚举可以直接使用合理的默认值创建，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgv_HTML.png](img/463775_1_En_1_Figgv_HTML.png)你可以查找与某个值对应的名称，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgw_HTML.png](img/463775_1_En_1_Figgw_HTML.png)你可以使用 `unique` 装饰器来确保没有重复的值，![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgx_HTML.png](img/463775_1_En_1_Figgx_HTML.png)这将引发一个 `ValueError`![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgy_HTML.png](img/463775_1_En_1_Figgy_HTML.png)

**类型注解**
Python 3 启用了类型注解，这是一种为函数提供变量类型信息的方式，以便其他工具（如 `mypy`）可以分析大型代码库以检查类型冲突。这*不会*影响 Python 的动态类型特性。这意味着，除了创建单元测试之外，类型注解还提供了一种补充方式，通过发现与单元测试所揭示的缺陷*不同*的缺陷来提高代码质量。![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgz_HTML.png](img/463775_1_En_1_Figgz_HTML.png)在终端命令行上通过执行以下命令运行 `mypy`![../images/463775_1_En_1_Chapter/463775_1_En_1_Figha_HTML.png](img/463775_1_En_1_Figha_HTML.png)将产生以下错误：![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighb_HTML.png](img/463775_1_En_1_Fighb_HTML.png)未注解（即动态类型）的函数允许与已注解的函数存在于同一模块中。`mypy` 可能会尝试指出这些动态类型函数的类型错误，但这种行为被认为是不稳定的。你可以同时提供类型注解和默认值，如下所示：![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighc_HTML.png](img/463775_1_En_1_Fighc_HTML.png)类型*不会*从默认值的类型中推断出来。内置的 `typing` 模块有可用于类型提示的定义，![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighd_HTML.png](img/463775_1_En_1_Fighd_HTML.png)上面的声明表示输入是一个字符串的可迭代对象（例如列表），函数返回一个字符串作为输出。从 Python 3.6 开始，你也可以对变量使用类型注解，如下所示，![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighe_HTML.png](img/463775_1_En_1_Fighe_HTML.png)请记住，这些添加在解释器中会被忽略，并由 `mypy` 单独处理。类型注解也适用于类，如下所示，![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighf_HTML.png](img/463775_1_En_1_Fighf_HTML.png)

因为类型提示可能会变得非常复杂，特别是对于复杂的对象模式，类型注解可以被分离到 `.pyi` 文件中。然而，就目前而言，我的感觉是我们已经进入了一个收益递减的阶段，因为复杂性的负担可能会超过维护此类类型检查的好处。对于作为独立函数维护、主要使用内置 Python 类型的关键代码，这种额外的负担可能是合理的，但除此之外，至少在帮助开发和维护类型注解的工具进一步成熟之前，最好还是将其搁置一旁。



# Pathlib

Python 3 引入了一个新的 `pathlib` 模块，使得处理文件系统变得更加容易。在 `pathlib` 出现之前，你必须使用 `os.walk` 或其他目录搜索工具的组合来处理目录和路径。首先，我们从该模块导入 `Path`。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighg_HTML.png](img/463775_1_En_1_Fighg_HTML.png)

`Path` 对象本身提供了有用的信息。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighh_HTML.png](img/463775_1_En_1_Fighh_HTML.png)

你可以为对象指定一个起始路径。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighi_HTML.png](img/463775_1_En_1_Fighi_HTML.png)

然后，你可以使用其方法搜索目录路径。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighj_HTML.png](img/463775_1_En_1_Fighj_HTML.png)

这将返回一个生成器，你可以遍历它以获取指定目录中的所有日志文件。迭代返回的每个元素都是一个 `PosixPath` 对象，它有自己的方法。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighk_HTML.png](img/463775_1_En_1_Fighk_HTML.png)

例如，`stat` 方法提供了文件元数据。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighl_HTML.png](img/463775_1_En_1_Fighl_HTML.png)

`pathlib` 模块可以做更多事情，例如创建文件或处理单个路径的元素。

# Asyncio

我们已经看到，只要我们手动驱动这个过程，生成器/协程就可以交换数据并对其执行操作。确实，思考协程的一种方式是将其视为需要外部管理才能工作的对象。对于生成器，代码的业务逻辑通常管理流程，但 `async` 简化了这项工作，并隐藏了在大规模实现时的复杂细节。

考虑以下使用 `async` 关键字定义的函数。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighm_HTML.png](img/463775_1_En_1_Fighm_HTML.png)

我们可以像启动普通生成器一样启动它。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighn_HTML.png](img/463775_1_En_1_Fighn_HTML.png)

现在，我们获取一个事件循环来驱动它。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figho_HTML.png](img/463775_1_En_1_Figho_HTML.png)

现在循环可以驱动协程了。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighp_HTML.png](img/463775_1_En_1_Fighp_HTML.png)

让我们把它放在一个同步的*阻塞*循环中。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighq_HTML.png](img/463775_1_En_1_Fighq_HTML.png)

什么也没发生！如果我们想在其他代码中使用 `sleepy` 函数，我们需要 `await` 关键字。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighr_HTML.png](img/463775_1_En_1_Fighr_HTML.png)

粗略地说，`await` 关键字意味着调用函数应该被挂起，直到 `await` 的目标完成，并且在此期间控制权应交还给事件循环。接下来，我们像之前一样用事件循环驱动它。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighs_HTML.png](img/463775_1_En_1_Fighs_HTML.png)

没有 `await` 关键字，`naptime` 函数只会返回 `sleepy` 对象，而不是这些对象的输出。函数体*必须*包含异步代码，否则它们会阻塞。Python 模块正在开发中，可以与此框架配合使用，但目前仍在进行中（例如，用于异步网络访问的 `aiohttp`）。

让我们考虑另一个例子，它展示了事件循环如何为每个异步函数传递控制权。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fight_HTML.png](img/463775_1_En_1_Fight_HTML.png)

所有设置完成后，我们必须用事件循环来启动它。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighu_HTML.png](img/463775_1_En_1_Fighu_HTML.png)

`await asyncio.sleep(0)` 语句告诉事件循环将控制权传递给下一个项目（即 future 或协程），因为当前项目将要忙等待，所以事件循环不妨在此期间执行其他操作。这意味着任务完成的顺序可能不同，具体取决于事件循环回到它们时它们需要多长时间。下一个代码块演示了这一点。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighv_HTML.png](img/463775_1_En_1_Fighv_HTML.png)

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighw_HTML.png](img/463775_1_En_1_Fighw_HTML.png)

这一切在 `asyncio` 生态系统内部都很好，但对于*现有*的、未如此配置的代码该怎么办呢？我们可以使用 `concurrent.futures` 来提供我们可以整合到框架中的 futures。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighx_HTML.png](img/463775_1_En_1_Fighx_HTML.png)

我们可以装饰 `sleepy` 的一个*阻塞*版本，如下所示，并使用 `asyncio.wrap_future` 将线程整合到 `asyncio` 框架中。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighy_HTML.png](img/463775_1_En_1_Fighy_HTML.png)

输出如下。请注意结果的非顺序性。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighz_HTML.png](img/463775_1_En_1_Fighz_HTML.png)

# 调试和记录 Python

调试 Python 最简单的方法是在命令行上。

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figia_HTML.png](img/463775_1_En_1_Figia_HTML.png)

你将自动进入调试器。否则，你可以在想要设置断点的源文件中放入 `import pdb; pdb.set_trace()`。使用分号将所有内容放在一行上的优点是，以后在编辑器中更容易找到和删除那一行。



一个很酷的技巧，可以在代码中的任何地方提供一个完全交互式的 Python shell，方法如下：
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figib_HTML.png](img/463775_1_En_1_Figib_HTML.png)

自 Python 3.7 起，我们有了`breakpoint`函数，它本质上与上面的`import pdb; pdb.set_trace()`行相同，但允许使用`PYTHONBREAKPOINT`环境变量来关闭或开启断点，例如
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figic_HTML.png](img/463775_1_En_1_Figic_HTML.png)

在这种情况下，因为环境变量被设置为零，`foo.py`源代码中的断点行将被忽略。将环境变量设置为一则会执行相反的操作。你也可以使用环境变量来选择调试器。例如，如果你更喜欢`ipdb` IPython 调试器，那么你可以这样做，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figid_HTML.png](img/463775_1_En_1_Figid_HTML.png)

使用这个环境变量，你还可以让`breakpoint`在调用时运行自定义代码。给定以下函数，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figie_HTML.png](img/463775_1_En_1_Figie_HTML.png)

那么，假设我们在`foo.py`文件中设置了`breakpoint`，我们可以这样做，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figif_HTML.png](img/463775_1_En_1_Figif_HTML.png)

然后代码将会运行。请注意，因为这段代码没有调用调试器，执行不会在断点处停止。`breakpoint`函数也可以接受参数，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figig_HTML.png](img/463775_1_En_1_Figig_HTML.png)

在你的源代码中，然后调用函数将处理这些输入，如下所示，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figih_HTML.png](img/463775_1_En_1_Figih_HTML.png)

然后，这些变量在运行时的值将被打印出来。请注意，你也可以通过包含通常的`import pdb; pdb.set_trace()`从自定义断点函数中显式调用调试器，这将使用内置调试器停止代码。

### 1.1.14 使用 Python 断言进行预调试

断言是为你的代码提供健全性检查的好方法。使用这些是提高代码*可靠性*最快、最简单的方法！请注意，你可以通过在命令行上使用`-O`选项运行`python`来关闭这些断言。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figii_HTML.png](img/463775_1_En_1_Figii_HTML.png)

考虑以下代码，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figij_HTML.png](img/463775_1_En_1_Figij_HTML.png)

任何理解乘法运算符的输入`x`都会通过。例如，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figik_HTML.png](img/463775_1_En_1_Figik_HTML.png)

这可能不是你想要的。为了保护`foo`免受此影响并强制输入数字，你可以这样做：
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figil_HTML.png](img/463775_1_En_1_Figil_HTML.png)

或者，更好的是，使用抽象数据类型，
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figim_HTML.png](img/463775_1_En_1_Figim_HTML.png)

关于在这种情况下使用`assert`存在一个哲学上的争论，因为 Python 的鸭子类型本应调和这一点，但有时等待回溯来抱怨对你的应用程序来说并不可行。断言所做的远不止输入类型检查。例如，假设你有一个问题，其中中间列表中所有项目的总和应该加起来为一。你可以在代码中使用`assert`来验证这是真的，然后如果这不是真的，`assert`将自动引发`AssertionError`。

### 1.1.15 使用`sys.settrace`进行堆栈跟踪

虽然`pdb`调试器对于通用工作非常出色，但有时逐步调试一个冗长复杂的程序来查找错误太费力了。Python 有一个强大的跟踪函数，可以报告 Python 执行的每一行代码，并且还可以过滤这些行。将以下代码保存到一个文件中并运行它。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figin_HTML.png](img/463775_1_En_1_Figin_HTML.png)

关键步骤是将跟踪器函数输入到`sys.settrace`中，这将在堆栈帧上运行跟踪器函数并报告指定的元素。你也可以使用内置的跟踪器，比如
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figio_HTML.png](img/463775_1_En_1_Figio_HTML.png)

这将输出*大量*的材料，所以你可能想使用其他标志进行过滤。

**编程提示：Pysnooper**

上面的跟踪代码很有帮助，是一个很好的起点，但 Pypi 上可用的`pynsooper`模块使得跟踪*极其*容易实现和监控，强烈推荐！

### 1.1.16 使用 IPython 进行调试

你也可以从命令行使用 IPython，比如
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figip_HTML.png](img/463775_1_En_1_Figip_HTML.png)

如果你想使用 IPython 调试器而不是默认的，你也可以在源代码中这样做。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figiq_HTML.png](img/463775_1_En_1_Figiq_HTML.png)

这提供了通常的 IPython 动态内省。这被划分到 PyPI 的`ipdb`包中。你也可以通过这样做来调用嵌入式 IPython shell：
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figir_HTML.png](img/463775_1_En_1_Figir_HTML.png)

当在 GUI 中嵌入 Python 时，这很方便。否则，你的体验可能有所不同，但在紧要关头这是一个好技巧！

### 1.1.17 从 Python 进行日志记录

有一个强大的内置日志包，比在代码中到处放 print 语句要好，但它需要一些设置。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figis_HTML.png](img/463775_1_En_1_Figis_HTML.png)

请注意，级别的数值定义为
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figit_HTML.png](img/463775_1_En_1_Figit_HTML.png)

因此，当日志级别设置为`INFO`时，只会报告`INFO`及以上的消息。你也可以使用格式化器来格式化输出。
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figiu_HTML.png](img/463775_1_En_1_Figiu_HTML.png)

到目前为止，我们一直在使用*根*记录器，但你可以根据记录器的名称拥有多层有组织的日志记录。尝试在控制台中运行`demo_log1.py`，看看会发生什么
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figiv_HTML.png](img/463775_1_En_1_Figiv_HTML.png)
![../images/463775_1_En_1_Chapter/463775_1_En_1_Figiw_HTML.png](img/463775_1_En_1_Figiw_HTML.png)

现在，尝试更改`demo_log1.py`中主记录器的名称，看看会发生什么。`demo_log2.py`中的日志记录*不会*记录，除非它从属于主记录器。你可以看到，将此嵌入到你的代码中，可以轻松开启各种级别的代码诊断。你还可以为不同的日志级别设置多个处理程序。


# 2. 面向对象编程




José Unpingco^(1  )(1)加州大学圣地亚哥分校，美国加利福尼亚州，圣地亚哥关键词方法继承类变量类函数静态方法哈希超类猴子补丁抽象基类描述符设计模式

Python 是一门面向对象的语言。面向对象编程有助于封装变量和函数，并分离程序的各种关注点。这提高了可靠性，因为通用功能可以集中在同一段代码中。与 C++ 或 Java 不同，你不必编写自定义类就能与 Python 的内置功能交互，因为面向对象编程并非 Python 支持的唯一编程风格。事实上，我认为你应该将 Python 已经提供的内置对象和类组合起来使用，而不是从头开始编写自己的类。在本节中，我们将构建背景知识，以便你在需要时能够编写自己的自定义类。

## 2.1 属性

对象封装的变量称为*属性*。Python 中的一切都是对象。例如，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figa_HTML.png](img/463775_1_En_2_Figa_HTML.png)我们刚刚在函数对象上挂载了一个属性。如果需要，我们甚至可以在函数内部引用它。![../images/463775_1_En_2_Chapter/463775_1_En_2_Figb_HTML.png](img/463775_1_En_2_Figb_HTML.png)出于安全原因，某些内置对象（参见 `__slots__`）不允许任意附加属性，但你已经理解了这个概念。你可以使用 `class` 关键字创建自己的对象。以下是最简单的自定义对象，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figc_HTML.png](img/463775_1_En_2_Figc_HTML.png)我们可以通过像调用函数一样使用括号来实例化我们的 `Foo` 对象，如下所示，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figd_HTML.png](img/463775_1_En_2_Figd_HTML.png)请注意，我们可以像之前对内置函数对象所做的那样，逐个附加属性，但我们可以使用 `__init__` 方法为该类的所有实例完成此操作。![../images/463775_1_En_2_Chapter/463775_1_En_2_Fige_HTML.png](img/463775_1_En_2_Fige_HTML.png)`self` 关键字引用了如此创建的实例。我们可以在下面实例化这个对象，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figf_HTML.png](img/463775_1_En_2_Figf_HTML.png)`__init__` 构造函数将属性构建到所有如此创建的对象中，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figg_HTML.png](img/463775_1_En_2_Figg_HTML.png)你可以向 `__init__` 函数提供参数，这些参数在实例化时被调用，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figh_HTML.png](img/463775_1_En_2_Figh_HTML.png)

请记住，`__init__` 函数只是另一个 Python 函数，并遵循相同的语法。周围的双下划线表示该函数具有特殊的底层地位。

**编程提示：私有与公共属性**

与许多面向对象语言不同，Python *不必*将私有与公共属性作为语言的一部分来实现。相反，这些是通过约定来管理的。例如，以单个下划线字符开头的属性（仅通过约定）被认为是*私有*的，尽管语言中没有任何内容赋予它们特殊地位。

## 2.2 方法

方法是附加到对象并可以访问内部对象属性的函数。它们在类定义的主体内定义，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figi_HTML.png](img/463775_1_En_2_Figi_HTML.png)

请注意，你可以通过 `self` 变量从 `foo` 的函数体中访问在 `self.x` 中附加的变量。Python 编码中的一个常见做法是将所有不变的变量打包在 `__init__` 函数的属性中，然后设置方法，使得频繁变化的变量成为函数变量，由用户在调用时提供。此外，`self` 可以在方法调用之间维护状态，从而使对象能够维护内部历史记录并改变对象方法的相应行为。

重要的是，方法总是至少有一个参数（即 `self`）。例如，参见以下错误，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figj_HTML.png](img/463775_1_En_2_Figj_HTML.png)

看起来该方法在第一行确实接受一个参数，但为什么错误消息说该方法接受两个参数？原因是 Python 将 `f.foo(10)` 视为 `Foo.foo(f, 10)`，因此第一个参数是实例 `f`，我们在方法定义中将其引用为 `self`。因此，从 Python 的角度来看，有两个参数。第一次看到时可能会感到困惑。

**编程提示：函数与方法**访问对象属性是方法与函数的区别。例如，我们可以创建一个函数并将其附加到现有对象上，如下所示，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figk_HTML.png](img/463775_1_En_2_Figk_HTML.png)

这是一个合法的函数，可以像方法 `f.func(10)` 一样调用，但该函数*无法*访问 `f` 的任何内部属性，必须从调用中获取所有参数。

不足为奇的是，只要使用 `self` 前缀引用，方法就可以调用同一对象中的其他方法。像加号（`+` 运算符）这样的操作可以指定为方法。![../images/463775_1_En_2_Chapter/463775_1_En_2_Figl_HTML.png](img/463775_1_En_2_Figl_HTML.png)

`operators` 模块有一个已实现运算符的列表。

**编程提示：将对象作为函数调用**函数在 Python 中是对象，你可以通过向类添加 `__call__` 方法使你的类像函数一样可调用。例如，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figm_HTML.png](img/463775_1_En_2_Figm_HTML.png)现在我们可以这样做，![../images/463775_1_En_2_Chapter/463775_1_En_2_Fign_HTML.png](img/463775_1_En_2_Fign_HTML.png)

这种技术的优点是，现在你可以在 `__init__` 函数中提供额外的变量，然后像使用任何其他函数一样使用该对象。

## 2.3 继承

继承促进了代码重用。考虑以下内容，![../images/463775_1_En_2_Chapter/463775_1_En_2_Figo_HTML.png](img/463775_1_En_2_Figo_HTML.png)现在，假设 `Foo` 运行良好，但我们要为一个新类更改 `compute_this` 的工作方式。我们不必重写该类，我们可以直接继承它并更改（即覆盖）我们不喜欢的部分。![../images/46375_1_En_2_Chapter/463775_1_En_2_Figp_HTML.png](img/463775_1_En_2_Figp_HTML.png)现在，这给了我们 `Foo` 中的所有内容，除了更新后的 `compute_this` 函数。![../images/463775_1_En_2_Chapter/463775_1_En_2_Figq_HTML.png](img/463775_1_En_2_Figq_HTML.png)

其思想是通过继承重用你自己的代码（或者更好的是，重用别人的代码）。Python 还支持多重继承和委托（通过 `super` 关键字）。




例如，考虑从内置列表对象继承，我们希望实现一个特殊的 `__repr__` 函数。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figr_HTML.png](img/463775_1_En_2_Figr_HTML.png)

## 编程技巧：良好 `__repr__` 的优势

内置函数 `repr` 会触发 `__repr__` 方法，这是对象以字符串形式表示的方式。严格来说，`repr` 应该返回一个字符串，当使用内置的 `eval()` 函数对其求值时，应返回给定对象的一个实例。实际上，`repr` 返回对象的字符串表示，这是一个绝佳的机会，可以为你的对象添加有用的、在心理上具有优势的标记，这使得你的对象在交互式解释器或调试器中更容易推理。这里有一个表示实数线上区间的对象示例，该区间可以是开区间或闭区间。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figs_HTML.png](img/463775_1_En_2_Figs_HTML.png)

现在，通过外层的圆括号或方括号，可以直观地看出给定区间是开区间还是闭区间。为自己提供这种心理提示，将使你更容易推理这些对象。

一旦你能编写自己的类，你就可以复现其他 Python 对象的行为，例如可迭代对象，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figt_HTML.png](img/463775_1_En_2_Figt_HTML.png)

## 2.4 类变量

到目前为止，我们一直在讨论作为实例的对象的属性和方法。你可以使用*类变量*来指定绑定到类而不是实例的变量。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figu_HTML.png](img/463775_1_En_2_Figu_HTML.png)

这也适用于函数，而不仅仅是变量，但仅限于使用 `@classmethod` 装饰器。请注意，类变量的存在并不会自动使它们对类定义的其余部分可见。例如，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figv_HTML.png](img/463775_1_En_2_Figv_HTML.png)

将导致以下错误：`NameError: global name ’x’ is not defined`。这可以通过向 `x` 提供完整的类引用来修复，如下所示，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figw_HTML.png](img/463775_1_En_2_Figw_HTML.png)

尽管如此，最好避免将类名硬编码到代码中，因为这会使下游的继承变得脆弱。

## 2.5 类函数

函数也可以通过使用 `classmethod` 装饰器附加到类上。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figx_HTML.png](img/463775_1_En_2_Figx_HTML.png)

如果你想在构造后向所有类实例传递一个参数，这会很有用。例如，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figy_HTML.png](img/463775_1_En_2_Figy_HTML.png)

这可能很难跟踪，因为类本身持有类变量。例如：

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figz_HTML.png](img/463775_1_En_2_Figz_HTML.png)

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaa_HTML.png](img/463775_1_En_2_Figaa_HTML.png)

注意新对象 `g` 如何获得了我们通过 `f` 实例对类变量所做的更改。现在，如果我们执行以下操作：

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figab_HTML.png](img/463775_1_En_2_Figab_HTML.png)

请注意，类变量是附加到类定义上的，因此删除类实例*不会*影响它。当你以这种方式设置类变量时，请确保这是你期望的行为！

类变量和方法*不是*惰性求值的。当我们讨论数据类时，这一点将变得明显。例如，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figac_HTML.png](img/463775_1_En_2_Figac_HTML.png)

请注意，我们*不必*实例化该类的实例即可执行 print 语句。这对于面向对象设计具有重要的细微差别。有时，特定于平台的参数会作为类变量插入，以便在类的任何实例被实例化时设置它们。例如，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figad_HTML.png](img/463775_1_En_2_Figad_HTML.png)

## 2.6 静态方法

与类方法相反，`staticmethod` 附加到类定义上，但不需要访问内部变量。考虑以下内容：

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figae_HTML.png](img/463775_1_En_2_Figae_HTML.png)

`staticmethod` 无法访问常规方法实例或 `classmethod` 分别具有的内部 `self` 或 `cls`。它只是将函数附加到类的一种方式。因此，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaf_HTML.png](img/463775_1_En_2_Figaf_HTML.png)

有时你会在混入对象中发现这些，这些对象被设计为不接触任何内部的 `self` 或 `cls` 变量。

## 2.7 哈希隐藏父类变量

按照惯例，以单个下划线字符开头的方法和属性被认为是*私有的*，但以双下划线开头的则在内部与类名一起*哈希*，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figag_HTML.png](img/463775_1_En_2_Figag_HTML.png)

请注意，`count` 函数使用了双下划线变量 `self.__x`。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figah_HTML.png](img/463775_1_En_2_Figah_HTML.png)

这意味着 `Foo` 声明中的 `__x` 变量附加到了 `Foo` 类上。这是为了防止潜在的子类使用 `Foo.count()` 函数与子类的变量（例如，没有双下划线的 `self._x`）。

## 2.8 委托函数

在下面的内容中，试着思考一下在下面的继承链中 `abs` 函数源自何处。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figai_HTML.png](img/463775_1_En_2_Figai_HTML.png)

当 Python 看到 `m.abs()` 时，它首先检查 `Moo` 类是否实现了 `abs()` 函数。然后，因为它没有实现，所以它从左到右读取继承关系并找到了 `Goo`。因为 `Goo` *确实*实现了 `abs()` 函数，所以它使用这个函数，但它需要 `self.x`，而 `Goo` 从其父类 `Foo` 获取 `self.x` 以完成计算。`Goo` 中的 `abs()` 函数依赖于内置的 Python `abs()` 函数。

## 2.9 使用 super 进行委托

Python 的 `super` 方法是一种沿着类的 MRO（方法解析顺序）运行函数的方式。`super` 的一个更好的名字应该是 MRO 中的下一个方法。在下面的内容中，类 `A` 和 `B` 都继承自 `Base`，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaj_HTML.png](img/463775_1_En_2_Figaj_HTML.png)

所有这些都设置好之后，让我们创建一个同时继承自 `A` 和 `B` 的新类，其继承树如图 2.1 所示，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Fig1_HTML.png](img/463775_1_En_2_Fig1_HTML.png)

图 2.1

方法解析顺序

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figak_HTML.png](img/463775_1_En_2_Figak_HTML.png)



发生了什么？如图 2.1 所示，方法解析会在类 `C` 中查找 `abs` 函数，找到后，会按照继承顺序（类 `A`）继续查找下一个方法。在那里找到一个 `abs` 函数并执行它，然后继续在 MRO（方法解析顺序）中查找下一个类（类 `B`），在那里也找到一个 `abs` 函数并随后执行它。因此，`super` 基本上将函数链接在一起。

现在让我们看看当我们从类 `A` 开始改变方法解析顺序时会发生什么，如下所示：
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figal_HTML.png](img/463775_1_En_2_Figal_HTML.png)
注意，它在类 `A` 之后继续方法解析（见图 2.2）。我们可以改变继承顺序，看看这如何影响 `super` 的解析顺序。
![../images/463775_1_En_2_Chapter/463775_1_En_2_Fig2_HTML.png](img/463775_1_En_2_Fig2_HTML.png)

图 2.2

方法解析顺序

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figam_HTML.png](img/463775_1_En_2_Figam_HTML.png)

总而言之，`super` 允许你混合和匹配对象，根据特定方法的解析方式来产生不同的用法。这为你的代码增加了另一层自由度，但也增加了一层复杂性。

## 2.10 元编程：猴子补丁

猴子补丁意味着在正式的类定义之外向类或实例添加方法。这使得调试变得非常困难，因为你不知道函数具体在哪里被劫持了。虽然强烈不建议这样做，但你也可以对类方法进行猴子补丁：
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figan_HTML.png](img/463775_1_En_2_Figan_HTML.png)
这对于最后时刻的调试可能有用
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figao_HTML.png](img/463775_1_En_2_Figao_HTML.png)
**编程提示：保持简单**

在 Python 类中玩花样很容易，但最好在概念上能简化和统一代码、避免代码冗余并保持组织结构简单的地方使用类和面向对象编程。要了解 Python 面向对象设计的完美应用，请研究 Networkx [2] 图模块。

## 2.11 抽象基类

`collections` 模块包含抽象基类，它们有两个主要功能。首先，它们提供了一种使用 `isinstance` 或 `issubclass` 检查给定自定义对象是否具有所需接口的方法。其次，它们为新对象提供了一组最低要求，以满足特定的软件模式。让我们考虑一个函数，比如 `g = lambda x:x**2`。假设我们想测试 `g` 是否是*可调用的*。一种检查方法是使用 `callable` 函数，如下所示：
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figap_HTML.png](img/463775_1_En_2_Figap_HTML.png)
或者，使用抽象基类，我们可以进行相同的测试，如下所示：
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaq_HTML.png](img/463775_1_En_2_Figaq_HTML.png)
抽象基类将此功能扩展到主 Python 文档中描述的给定接口。例如，要检查自定义对象是否可迭代，我们可以执行以下操作：
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figar_HTML.png](img/463775_1_En_2_Figar_HTML.png)

除了这种接口检查，抽象基类还允许对象设计者指定一组最低方法，并获取表征特定抽象基类的其余方法。例如，如果我们想编写一个类似字典的对象，我们可以从 `MutableMapping` 抽象基类继承，然后编写 `__getitem__`、`__setitem__`、`__delitem__`、`__iter__`、`__len__` 方法。然后，我们就可以免费获得其他 `MutableMapping` 方法，如 `clear()`、`update()` 等，作为继承的一部分。

### ABCMeta 编程

实现上述元类的机制也可以通过 `abc` 模块直接使用。抽象基类也可以通过使用 `abc.abstractmethod` 装饰器来强制子类方法。例如，
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figas_HTML.png](img/463775_1_En_2_Figas_HTML.png)
这意味着 `Dog` 的所有子类都必须实现一个 `bark` 方法，否则将抛出 `TypeError`。该装饰器将方法标记为*抽象*。
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figat_HTML.png](img/463775_1_En_2_Figat_HTML.png)
因此，你必须在子类中实现 `bark` 方法，
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figau_HTML.png](img/463775_1_En_2_Figau_HTML.png)
然后，
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figav_HTML.png](img/463775_1_En_2_Figav_HTML.png)
除了从基类继承，你还可以使用 `register` 方法将另一个类作为子类，前提是它实现了所需的抽象方法，如下所示：
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaw_HTML.png](img/463775_1_En_2_Figaw_HTML.png)
然后，即使 `Bulldog` 没有被编写为 `Dog` 的子类，它仍然会表现得像子类：
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figax_HTML.png](img/463775_1_En_2_Figax_HTML.png)

请注意，如果没有 `bark` 方法，如果我们尝试实例化 `Bulldog` 类，我们将*不会*得到错误。

尽管抽象方法的具体实现是子类编写者的责任，但你仍然可以使用 `super` 来运行父类中的主要定义。例如，
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figay_HTML.png](img/463775_1_En_2_Figay_HTML.png)
然后，
![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaz_HTML.png](img/463775_1_En_2_Figaz_HTML.png)

## 2.12 描述符



描述符将 Python 对象创建技术内部的抽象暴露出来，以便更广泛地使用。入门描述符最简单的方法是将输入验证隐藏在对象中，使其对用户不可见。例如：

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figba_HTML.png](img/463775_1_En_2_Figba_HTML.png)

这个对象有一个名为 `x` 的简单属性。没有任何东西能阻止用户执行以下操作：

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbb_HTML.png](img/463775_1_En_2_Figbb_HTML.png)

换句话说，没有任何东西能阻止属性 `x` 被赋值为所有这些不同的类型。这可能不是你想要的。例如，如果你想确保这个属性只被赋值为整数，你需要一种方法来强制执行这一点。这就是描述符的用武之地。以下是具体方法：

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbc_HTML.png](img/463775_1_En_2_Figbc_HTML.png)

有趣的部分发生在 `property` 装饰器上。在这里，我们显式地改变了 Python 处理 `x` 属性的方式。从现在开始，当我们尝试设置这个属性的值时，它不会直接访问 `Foo.__dict__`（即保存 `Foo` 对象所有属性的对象字典），而是会调用 `x.setter` 函数，并在那里处理赋值。类似地，这同样适用于获取属性的值，如下所示的 `x.getter` 装饰器：

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbd_HTML.png](img/463775_1_En_2_Figbd_HTML.png)

这种 `@getter` 技术的优势在于，现在我们可以在每次访问属性时返回一个计算后的值。例如，我们可以做类似以下的事情：

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbe_HTML.png](img/463775_1_En_2_Figbe_HTML.png)

所以现在，在用户不知情的情况下，该属性是动态计算的。现在，关键点来了：整个描述符机制可以从类定义中抽象出来。当同一组描述符需要在同一个类定义中多次重用，并且为每个属性逐一重写它们既容易出错又繁琐时，这非常有用。例如，假设我们有一个用于 `FloatDescriptor` 的类，然后另一个类描述了一个 `Car`。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbf_HTML.png](img/463775_1_En_2_Figbf_HTML.png)

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbg_HTML.png](img/463775_1_En_2_Figbg_HTML.png)

请注意，`FloatDescriptor` 在 `Car` 的类定义中作为类变量出现。这将在后面产生重要的影响，但现在让我们看看这是如何工作的。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbh_HTML.png](img/463775_1_En_2_Figbh_HTML.png)

这是因为描述符要求浮点参数。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbi_HTML.png](img/463775_1_En_2_Figbi_HTML.png)

现在我们已经使用 `FloatDescriptor` 抽象了 `Car` 类属性的管理和验证，然后我们可以在其他类中重用 `FloatDescriptor`。然而，这里有一个很大的注意事项，因为我们必须在类级别使用 `FloatDescriptor` 才能让描述符正确挂钩。这意味着我们必须确保实例属性的赋值被放置在正确的实例上。这就是为什么 `self.data` 在 `FloatDescriptor` 构造函数中是一个字典。我们使用实例本身作为这个字典的键，以确保属性被放置在正确的实例上，如下所示：`self.data[instance] = value`。对于不可哈希的类，这可能会失败，因此它们不能用作字典键。`__get__` 有一个 `owner` 参数的原因是，这些问题可以使用元类来解决，但这远远超出了我们的讨论范围。

总而言之，描述符是 Python 类在内部用于管理方法和属性的底层机制。它们还提供了一种将类属性的管理抽象到单独的描述符类中的方法，这些描述符类可以在类之间共享。对于不可哈希的类，描述符可能会变得棘手，并且在将此模式扩展到我们在此讨论的内容之外时，还存在其他问题。《*Python Essential Reference*》[1] 是一本关于高级 Python 的优秀参考书。

## 2.13 具名元组和数据类

具名元组允许更轻松、更可读地访问元组。例如，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbj_HTML.png](img/463775_1_En_2_Figbj_HTML.png)

我们刚刚创建了一个名为 `Produce` 的新类，它具有 `color`、`shape` 和 `weight` 属性。请注意，属性规范中不能有 Python 关键字或重复的名称。要使用这个新类，我们只需像实例化任何其他类一样实例化它，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbk_HTML.png](img/463775_1_En_2_Figbk_HTML.png)

请注意，我们可以使用通常的索引来获取元组的元素，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbl_HTML.png](img/463775_1_En_2_Figbl_HTML.png)

我们也可以使用命名属性来获取相同的内容，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbm_HTML.png](img/463775_1_En_2_Figbm_HTML.png)

元组解包的工作方式与常规元组相同，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbn_HTML.png](img/463775_1_En_2_Figbn_HTML.png)

你也可以获取属性的名称，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbo_HTML.png](img/463775_1_En_2_Figbo_HTML.png)

我们可以通过使用 `_replace` 方法替换现有属性的值来创建新的 `namedtuple` 对象，如下所示，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbp_HTML.png](img/463775_1_En_2_Figbp_HTML.png)

在底层，`namedtuple` 自动生成代码以实现相应的类（本例中为 `Produce`）。这种自动生成代码以实现特定类的思想在 Python 3.7^+ 中通过 `dataclasses` 得到了扩展。



# 数据类

在 Python 3.7 及更高版本中，`dataclasses` 将代码生成的思想从 `namedtuple` 扩展到了更通用的类数据对象。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbq_HTML.png](img/463775_1_En_2_Figbq_HTML.png)

不要误以为给定的类型会被强制执行。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbr_HTML.png](img/463775_1_En_2_Figbr_HTML.png)

使用 `dataclass` 装饰器，我们可以免费获得许多额外的方法。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbs_HTML.png](img/463775_1_En_2_Figbs_HTML.png)

`__hash__()` 和 `__eq__()` 方法对于允许这些对象用作字典的键特别有用，但你必须使用 `frozen=True` 关键字参数，如示例所示。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbt_HTML.png](img/463775_1_En_2_Figbt_HTML.png)

如果你希望类基于输入元组进行排序，也可以使用 `order=True`。默认值可以按以下方式分配。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbu_HTML.png](img/463775_1_En_2_Figbu_HTML.png)

与 `namedtuple` 不同，你可以拥有自定义方法。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbv_HTML.png](img/463775_1_En_2_Figbv_HTML.png)

与 `namedtuple` 不同，`dataclass` 不是可迭代的。可以使用辅助函数。`field` 函数允许你指定某些声明的属性默认如何创建。下面的示例使用列表工厂来避免该类的所有实例共享同一个作为类变量的列表。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbw_HTML.png](img/463775_1_En_2_Figbw_HTML.png)

因此，`Produce` 的两个不同实例拥有不同的可变跟踪列表。这避免了在初始化器中使用可变对象的问题。`dataclass` 的其他参数允许你自动为对象定义顺序或使其不可变，如下所示。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbx_HTML.png](img/463775_1_En_2_Figbx_HTML.png)

`asdict` 函数可以轻松地将你的数据类转换为常规的 Python 字典，这对于序列化很有用。请注意，这只会转换实例的*属性*。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figby_HTML.png](img/463775_1_En_2_Figby_HTML.png)

如果你有依赖于其他已初始化变量的变量，但你不想在每个新实例中自动创建它们，那么你可以使用 `field` 函数，如下所示。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbz_HTML.png](img/463775_1_En_2_Figbz_HTML.png)

这有点繁琐，这就是 `__post_init__` 方法存在的原因。请记住，`__init__` 方法是由 `dataclass` 自动生成的。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figca_HTML.png](img/463775_1_En_2_Figca_HTML.png)

总而言之，数据类是新特性，它们最终将如何融入常见工作流还有待观察。这些数据类的灵感来源于第三方 `attrs` 模块，因此请阅读该模块以了解其用例是否适用于你的问题。

## 2.14 泛型函数

泛型函数是那些根据输入类型改变其实现的函数。例如，你可以通过在函数开头使用以下条件语句来完成相同的事情，如下所示。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcb_HTML.png](img/463775_1_En_2_Figcb_HTML.png)

使用方式如下。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcc_HTML.png](img/463775_1_En_2_Figcc_HTML.png)

在这种情况下，你可以将 `foo` 视为一个*泛型*函数。为了给这种模式增加更多可靠性，自 Python 3.3 起，我们有了 `functools.singledispatch`。首先，我们需要定义顶层函数，该函数将根据*第一个*参数的类型来模板化各个实现。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcd_HTML.png](img/463775_1_En_2_Figcd_HTML.png)

对应的输出如下。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figce_HTML.png](img/463775_1_En_2_Figce_HTML.png)

要使分派工作，我们必须使用输入类型作为装饰器的参数，将新的实现注册到 `foo`。我们可以将函数命名为 `_`，因为我们不需要为它单独命名。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcf_HTML.png](img/463775_1_En_2_Figcf_HTML.png)

现在，让我们再次尝试输出，并注意新的 `int` 版本的函数已被执行。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcg_HTML.png](img/463775_1_En_2_Figcg_HTML.png)

我们可以通过再次使用 `register` 并传入不同的类型参数来添加更多基于类型的实现。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figch_HTML.png](img/463775_1_En_2_Figch_HTML.png)

对应的输出如下。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figci_HTML.png](img/463775_1_En_2_Figci_HTML.png)

可以使用装饰器的函数形式附加现有函数。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcj_HTML.png](img/463775_1_En_2_Figcj_HTML.png)

对应的输出如下。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figck_HTML.png](img/463775_1_En_2_Figck_HTML.png)

你可以使用 `foo.registry.keys()` 查看已实现的分派，如下所示。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcl_HTML.png](img/463775_1_En_2_Figcl_HTML.png)

你可以通过访问分派来获取各个函数，如下所示。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcm_HTML.png](img/463775_1_En_2_Figcm_HTML.png)

这些 `register` 装饰器也可以堆叠使用，并与抽象基类一起使用。

## 编程技巧：使用 Slots 减少内存

以下类定义允许任意添加属性。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcn_HTML.png](img/463775_1_En_2_Figcn_HTML.png)

这是因为 `Foo` 内部有一个字典，这会产生内存开销，特别是对于许多这样的对象（参见之前关于垃圾回收的讨论）。可以通过添加 `__slots__` 来消除这种开销，如下所示。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figco_HTML.png](img/463775_1_En_2_Figco_HTML.png)

这会引发 `AttributeError`，因为 `__slots__` 阻止 Python 为 `Foo` 的每个实例创建内部字典。

## 2.15 设计模式

设计模式在 Python 中不如在 Java 或 C++ 中流行，因为 Python 拥有如此广泛且有用的标准库。设计模式代表了常见问题的规范解决方案。该术语源自建筑学。例如，假设你有一所房子，你的问题是如何在携带一袋杂货的同时进入房子。这个问题的解决方案是*门模式*，但这并未指定门的形状或大小、颜色，或者是否有锁等。这些被称为*实现细节*。主要思想是存在针对常见问题的规范解决方案。

### 2.15.1 模板



模板方法是一种行为设计模式，它在基类中定义算法的骨架，但允许子类重写算法的特定步骤而不改变其结构。其动机是将算法分解为一系列步骤，每个步骤都有一个抽象实现。具体来说，这意味着算法的实现细节留给子类，而基类则协调算法的各个步骤。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcp_HTML.png](img/463775_1_En_2_Figcp_HTML.png)

如果你尝试直接实例化这个对象，Python 会抛出一个 `TypeError`。要使用这个类，我们必须像下面这样创建一个子类，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcq_HTML.png](img/463775_1_En_2_Figcq_HTML.png)

模板模式的优势在于，它清晰地表明了基类协调由子类实现的细节。这清晰地分离了关注点，并使得在不同情况下部署相同的算法变得灵活。

### 2.15.2 单例模式

单例是一种创建型设计模式，用于保证一个类只有一个实例。例如，可以有许多打印机，但只有*一个*打印队列管理器。以下代码将单一实例隐藏在类变量中，并使用 `__new__` 方法在调用 `__init__` 之前自定义对象创建。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcr_HTML.png](img/463775_1_En_2_Figcr_HTML.png)

请注意，在 Python 中实现这种模式有很多种方法，但这是最简单的方法之一。

### 2.15.3 观察者模式

观察者是一种行为设计模式，它定义了对象之间的通信方式，使得当一个对象（即发布者）状态改变时，它的所有订阅者都会被自动通知并更新。`traitlets` 模块实现了这种设计模式。

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcs_HTML.png](img/463775_1_En_2_Figcs_HTML.png)

所有这些设置完成后，我们可以有多个订阅者来订阅发布的属性，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figct_HTML.png](img/463775_1_En_2_Figct_HTML.png)

此外，`traitlets` 模块会对对象属性进行类型检查，如果向属性设置了错误的类型，它会引发异常，从而实现了描述符模式。`traitlets` 模块是 Jupyter ipywidgets 生态系统交互式 Web 功能的基础。

### 2.15.4 适配器模式

适配器模式通过使用类来模拟相关接口，从而促进现有代码的重用。这允许原本由于接口不兼容而无法互操作的类进行协作。考虑以下接受一个列表的类，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcu_HTML.png](img/463775_1_En_2_Figcu_HTML.png)

它只返回偶数项，如下所示，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcv_HTML.png](img/463775_1_En_2_Figcv_HTML.png)

但现在我们想在输入 `seq` 是生成器而不是列表的情况下使用同一个类。我们可以通过以下 `GeneratorAdapter` 类来实现，

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcw_HTML.png](img/463775_1_En_2_Figcw_HTML.png)

现在我们可以回过头来，像下面这样与 `EvenFilter` 一起使用它：

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcx_HTML.png](img/463775_1_En_2_Figcx_HTML.png)

适配器模式的主要思想是隔离相关接口，并用适配器类来模拟它们。


# 3. 使用模块

José Unpingco^(1  )(1)University of California, San Diego, CA, USA 关键词模块 PipCondaImportMambaVirtualenv 模块允许代码重用和可移植性。通常，使用广泛使用和经过充分测试的代码比从头开始编写自己的代码要好。`import` 语句是将模块加载到当前命名空间的方式。在幕后，导入是一个复杂的过程。考虑以下导入语句：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figa_HTML.png](img/463775_1_En_3_Figa_HTML.png)

要导入此模块，Python 将按照 `sys.path` 目录列表中条目的顺序搜索有效的 Python 模块。`PYTHONPATH` 环境变量中的项目会添加到此搜索路径中。Python 的编译方式会影响导入过程。一般来说，Python 会搜索文件系统以查找模块，但某些模块可能直接编译到 Python 中，这意味着它知道从哪里加载它们而无需搜索文件系统。当在共享文件系统上启动数千个 Python 进程时，这可能会产生巨大的性能影响，因为文件系统在搜索过程中可能会因大量访问而导致显著的启动延迟。

## 3.1 标准库

Python 是一种*自带电池*的语言，这意味着基础语言中已经包含了许多优秀的模块。由于其作为 Web 编程语言的历史，大多数标准库都涉及网络协议和其他对 Web 开发重要的主题。标准库模块在 Python 主站点上有文档记录。让我们看看内置的 `math` 模块，

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figb_HTML.png](img/463775_1_En_3_Figb_HTML.png)

一旦模块被导入，它就会包含在 `sys.modules` 字典中。导入的第一步是检查此字典中是否存在所需的模块，并且不再重新导入它。这意味着在解释器中多次执行 `import somemodule` *不会*重新加载模块。这是因为导入解析协议的第一步是查看所需模块是否已在 `sys.modules` 字典中，如果已存在，则*不*导入它。

有时你只需要从给定模块中获取特定函数。`from <module>import <name>` 语法处理这种情况，

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figc_HTML.png](img/463775_1_En_3_Figc_HTML.png)

请注意，你必须使用 `importlib.reload` 函数将模块重新导入到工作区。重要的是，`importlib.reload` 不能与上面使用的 `from` 语法一起使用。因此，如果你正在开发代码并不断重新加载它，最好保留顶级模块名称，以便你可以使用 `importlib.reload` 持续重新加载它。

有许多地方可以劫持导入过程。这些使得创建虚拟环境和自定义执行成为可能，但对于这些情况，最好坚持使用成熟的解决方案（参见下面的 conda）。

## 3.2 编写和使用你自己的模块



除了使用功能异常强大的标准库，你可能还想与同事分享你的代码。最简单的方法是将代码放入一个文件中，然后发送给他们。当以交互方式开发需要这样分发的代码时，你必须理解你的模块在活动解释器中是如何更新（或不更新）的。例如，将以下代码放入一个名为 `mystuff.py` 的单独文件中：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figd_HTML.png](img/463775_1_En_3_Figd_HTML.png)

然后返回到交互式会话：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Fige_HTML.png](img/463775_1_En_3_Fige_HTML.png)

现在，将以下函数添加到你的 `mystuff.py` 文件中：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figf_HTML.png](img/463775_1_En_3_Figf_HTML.png)

并更改文件中之前的函数：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figg_HTML.png](img/463775_1_En_3_Figg_HTML.png)

然后返回到交互式会话：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figh_HTML.png](img/463775_1_En_3_Figh_HTML.png)

你得到预期的结果了吗？

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figi_HTML.png](img/463775_1_En_3_Figi_HTML.png)

你必须使用 `importlib.reload` 才能将文件中的新更改加载到解释器中。一个名为 `__pycache__` 的目录会自动出现在与 `mystuff.py` 相同的目录中。这是 Python 存储模块编译字节码的地方，这样 Python 就不必每次导入 `mystuff.py` 时都从头开始重新编译。每次你对 `mystuff.py` 进行更改时，此目录都会自动刷新。*永远*不要将 `__pycache__` 目录包含在你的 Git 仓库中，这一点很重要，因为当其他人克隆你的仓库时，如果文件系统的时间戳出错，可能会导致 `__pycache__` 与源代码不同步。这是一个令人头疼的 bug，因为其他人可能会对 `mystuff.py` 文件进行更改，而这些更改在导入 `mystuff` 模块时不会生效，因为 Python 仍在使用 `__pycache__` 中的版本。如果你使用的是 Python 2.x，那么编译后的 Python 字节码会以 `.pyc` 文件的形式存储在同一目录中，而没有 `__pycache__` 目录。出于同样的原因，这些文件也不应包含在你的 Git 仓库中。

**编程提示：IPython 自动重载**

IPython 通过 `% autoreload` 魔法命令提供了一些自动重载功能，但它有很多注意事项。最好显式使用 `importlib.reload`。

### 3.2.1 将目录用作模块

除了将所有 Python 代码放入单个文件外，你还可以使用目录将代码组织到单独的文件中。诀窍是在要导入的目录的顶层放置一个 `__init__.py` 文件。该文件可以为空。例如：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figj_HTML.png](img/463775_1_En_3_Figj_HTML.png)

因此，如果 `package` 在你的路径中，你可以执行 `import package`。如果 `__init__.py` 为空，那么这不会执行任何操作。要获取 `moduleA.py` 中的任何代码，你必须显式导入它，如 `import package.moduleA`，然后你就可以获取该模块的内容。例如：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figk_HTML.png](img/463775_1_En_3_Figk_HTML.png)

运行 `moduleA.py` 文件中的 `foo` 函数。如果你想在导入 `package` 时使 `foo` 可用，那么你必须在 `__init__.py` 文件中放入 `from .moduleA import foo`。在 Python 3 中需要使用相对导入符号。然后，你可以执行 `import package`，然后像 `package.foo( )` 一样运行该函数。你也可以执行 `from package import foo` 来直接获取 `foo`。在开发自己的模块时，你可以使用相对导入来精细控制导入哪些包。

## 3.3 动态导入

如果你事先不知道需要导入的模块名称，`__import__` 函数可以从指定的模块名称列表中加载模块。

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figl_HTML.png](img/463775_1_En_3_Figl_HTML.png)

**编程提示：使用 `__main__`**

命名空间区分了导入和运行 Python 脚本。

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figm_HTML.png](img/463775_1_En_3_Figm_HTML.png)

还有一个 `__file__`，它是导入文件的文件名。除了 `__init__.py` 文件之外，如果你想使用命令行上的 `-m` 开关调用模块，还可以在模块目录的顶层放置一个 `__main__.py` 文件。这样做意味着 `__init__.py` 函数也会运行。

## 3.4 从网络获取模块

Python 打包在过去几年中确实有了很大改进。这一直是一个痛点，但现在部署和维护依赖于跨多个平台链接库的 Python 代码变得*容易*多了。主要 Python 包索引中的 Python 包支持 `pip`。

![../images/463775_1_En_3_Chapter/463775_1_En_3_Fign_HTML.png](img/463775_1_En_3_Fign_HTML.png)

这会找出所有依赖项并安装它们。有许多标志可以控制包的安装方式和位置。你不需要 root 权限来使用此功能。有关非 root 访问，请参阅 `---user` 标志。现代 Python 打包依赖于所谓的 wheel 文件，其中包含模块所依赖的编译库的片段。这通常有效，但如果你在 Windows 平台上遇到问题，Christoph Gohlke 在 UCI 的实验室有一个宝库，其中包含以 wheel 文件形式提供的 Windows 模块。^(⁷)

## 3.5 Conda 包管理

你应该尽可能使用 `conda`。它能缓解许多包管理方面的头痛问题，并且你不需要管理员/root 权限就能有效使用它。*anaconda* 工具集是由 Anaconda 公司支持的精选科学软件包列表。它几乎包含了你想要的所有科学软件包。在此支持之外，社区还支持一个更长的科学软件包列表，称为 `conda-forge`。你可以使用以下命令将 `conda-forge` 添加到你常用的仓库列表中：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figo_HTML.png](img/463775_1_En_3_Figo_HTML.png)

然后你可以像下面这样安装新模块：

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figp_HTML.png](img/463775_1_En_3_Figp_HTML.png)

此外，`conda` 还便于创建独立的子环境，这是安全地试验代码甚至不同 Python 版本的好方法。这对于在云计算环境中自动配置虚拟机至关重要。例如，以下命令将创建一个名为 `my_test_env` 的环境，其 Python 版本为 3.7。

![../images/463775_1_En_3_Chapter/463775_1_En_3_Figq_HTML.png](img/463775_1_En_3_Figq_HTML.png)




`pip`和`conda`的区别在于，`pip`会使用所需包的依赖项来确保安装所有缺失的模块。`conda`包管理器也会做同样的事情，但它还会额外检查所需包及其依赖项的版本与现有安装是否存在冲突，并提前提供警告。这避免了为满足新安装而覆盖已有包依赖项的问题。最佳实践是，在处理包含许多关联库的科学代码时优先使用`conda`，然后对纯 Python 代码依赖`pip`。有时需要同时使用两者，因为某些所需的 Python 模块可能尚未被`conda`支持。当`conda`不知道如何整合新安装的`pip`包以进行内部管理时，这可能会成为一个问题。`conda`文档中有更多信息，并且请记住`conda`也在持续开发中。

另一种创建虚拟环境的方法是使用`venv`（或`virtualenv`），它随 Python 本身一起提供。同样，这对于`pip`安装的包，特别是纯 Python 代码来说是个好主意，但对于科学程序，`conda`是更好的选择。尽管如此，使用`venv`或`virtualenv`创建的虚拟环境对于隔离那些可能具有奇怪依赖项的命令行程序特别有用，这些依赖项你不想随身携带或干扰其他安装。

**编程提示：Mamba 包管理器**

`mamba`包管理器比`conda`快数倍，因为它具有更高效的可满足性求解器，是`conda`的绝佳替代品。

以下书籍在参考文献中被列为学习更多 Python 知识的优秀书籍：[1–4, 4–13, 13–15].


# 4. Numpy

José Unpingco^(1  )(1)加州大学圣地亚哥分校，加利福尼亚州，美国关键词切片数组与内存重叠数组内存步幅通用函数线性代数广播掩码数组数据类型 Numpy 为 Python 中的数值数组提供了一种统一的管理方式。它整合了许多先前 Python 数值数组方法的最佳思想。它是许多其他科学计算 Python 模块的基石。要理解和有效使用科学计算与 Python，扎实掌握 Numpy 至关重要！！![../images/463775_1_En_4_Chapter/463775_1_En_4_Figa_HTML.png](img/463775_1_En_4_Figa_HTML.png)

## 4.1 数据类型

尽管 Python 是动态类型的，但 Numpy 允许使用`dtypes`对数字类型进行细粒度指定，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figb_HTML.png](img/463775_1_En_4_Figb_HTML.png)数值数组遵循相同的模式，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figc_HTML.png](img/463775_1_En_4_Figc_HTML.png)请注意，你*不能*在创建后向 Numpy 数组追加额外元素，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figd_HTML.png](img/463775_1_En_4_Figd_HTML.png)这是因为内存块已经划定，Numpy 不会在没有明确指令的情况下分配新内存并复制数据。此外，一旦你用特定的`dtype`创建了数组，对该数组的赋值将转换为该类型。例如，![../images/463775_1_En_4_Chapter/463775_1_En_4_Fige_HTML.png](img/463775_1_En_4_Fige_HTML.png)

这与 Matlab 等系统不同，因为数组的复制/视图语义有根本性的差异。

## 4.2 多维数组

多维数组遵循相同的模式，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figf_HTML.png](img/463775_1_En_4_Figf_HTML.png)维度的最大数量限制取决于 Numpy 构建时的配置（通常是三十二）。Numpy 提供了多种自动构建数组的方法，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figg_HTML.png](img/463775_1_En_4_Figg_HTML.png)你也可以使用函数创建 Numpy 数组，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figh_HTML.png](img/463775_1_En_4_Figh_HTML.png)Numpy 数组也可以有字段名，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figi_HTML.png](img/463775_1_En_4_Figi_HTML.png)Numpy 数组也可以通过`recarray`使用其属性进行访问，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figj_HTML.png](img/46375_1_En_4_Figj_HTML.png)

## 4.3 重塑和堆叠 Numpy 数组

数组可以水平和垂直堆叠，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figk_HTML.png](img/463775_1_En_4_Figk_HTML.png)如果你想在第三个*深度*维度上堆叠，还有一个`dstack`方法。Numpy 的`np.concatenate`处理一般的任意维度情况。在一些代码（例如`scikit-learn`）中，你可能会发现简洁的`np.c_`和`np.r_`用于按列和按行堆叠数组：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figl_HTML.png](img/463775_1_En_4_Figl_HTML.png)

## 4.4 复制 Numpy 数组

Numpy 有一个`repeat`函数用于复制元素，还有一个更通用的版本`tile`，它按指定形状布局一个块矩阵，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figm_HTML.png](img/463775_1_En_4_Figm_HTML.png)你也可以在数组中使用非数字类型，如字符串作为元素![../images/463775_1_En_4_Chapter/463775_1_En_4_Fign_HTML.png](img/463775_1_En_4_Fign_HTML.png)

请注意，'U4'指的是长度为 4 的字符串，这是序列中最长的字符串。

重塑 Numpy 数组 Numpy 数组可以在创建后重塑，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figo_HTML.png](img/463775_1_En_4_Figo_HTML.png)对于真正懒惰的人，你可以将上面的一个维度替换为负一（即`reshape(-1, 5)`），Numpy 会计算出符合的另一个维度。数组转置方法操作与`.T`属性相同，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figp_HTML.png](img/463775_1_En_4_Figp_HTML.png)

共轭转置（即埃尔米特转置）是`.H`属性。

## 4.5 切片、逻辑数组操作

Numpy 数组遵循与 Python 列表和字符串相同的从零开始的切片逻辑：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figq_HTML.png](img/463775_1_En_4_Figq_HTML.png)冒号字符表示沿指定维度取所有元素![../images/463775_1_En_4_Chapter/463775_1_En_4_Figr_HTML.png](img/463775_1_En_4_Figr_HTML.png)Numpy 的`where`函数可以根据特定逻辑条件查找数组元素。请注意，`np.where`返回一个 Numpy 索引的元组，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figs_HTML.png](img/463775_1_En_4_Figs_HTML.png)此外，Numpy 数组可以通过逻辑 Numpy 数组进行索引，其中只选择对应的`True`条目，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figt_HTML.png](img/463775_1_En_4_Figt_HTML.png)

## 4.6 Numpy 数组与内存




# Numpy 内存与视图

Numpy 使用引用传递语义，因此切片操作是数组的*视图*，无需隐式复制，这与 Python 的语义一致。这对于已经占用大量可用内存的大型数组特别有帮助。在 Numpy 术语中，*切片*创建视图（无复制），而高级索引创建副本。让我们从高级索引开始。

如果索引对象（即方括号之间的项）是非元组序列对象、另一个 Numpy 数组（整数或布尔类型），或至少包含一个序列对象或 Numpy 数组的元组，则索引会创建副本。对于上面的例子，要在 Numpy 中扩展并复制现有数组，您必须执行类似以下的操作：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figu_HTML.png](img/463775_1_En_4_Figu_HTML.png)
由于高级索引，变量 `y` 拥有自己的内存，因为 `x` 的相关部分被复制了。为了证明这一点，我们给 `x` 赋一个新元素，然后看到 `y` 没有被更新：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figv_HTML.png](img/463775_1_En_4_Figv_HTML.png)
然而，如果我们重新开始并通过切片（这使其成为视图）来构造 `y`，如下所示，那么我们所做的更改*确实*会影响 `y`，因为视图只是同一内存的一个窗口：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figw_HTML.png](img/463775_1_En_4_Figw_HTML.png)
请注意，如果您想在不使用任何索引技巧的情况下显式强制复制，可以执行 `y = x.copy()`。下面的代码通过另一个高级索引与切片的例子进行了演示：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figx_HTML.png](img/463775_1_En_4_Figx_HTML.png)

在这个例子中，`y` 是一个副本，而不是视图，因为它是使用高级索引创建的，而 `z` 是使用切片创建的。因此，即使 `y` 和 `z` 具有相同的条目，只有 `z` 会受到对 `x` 的更改的影响。请注意，Numpy 数组的 `flags.ownsdata` 属性可以帮助您理清这一点，直到您习惯为止。

## 重叠的 Numpy 数组

使用视图操作内存对于需要重叠内存片段的信号和图像处理算法特别强大。以下是如何使用高级 Numpy 创建实际上不消耗额外内存的重叠块的示例：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figy_HTML.png](img/463775_1_En_4_Figy_HTML.png)
上面的代码创建了一个整数范围，然后重叠条目以创建一个 7x4 的 Numpy 数组。`as_strided` 函数的最后一个参数是步幅，它们是分别在行和列维度中移动的字节步长。因此，生成的数组在列维度中移动四个字节，在行维度中移动八个字节。由于 Numpy 数组中的整数元素是四个字节，这相当于在列维度中移动一个元素，在行维度中移动两个元素。Numpy 数组的第二行从第一个条目（即 `2`）的八个字节（两个元素）处开始，然后在列维度中以四个字节（一个元素）的步长进行（即 `2,3,4,5`）。重要的是，内存被重用于生成的 7x4 Numpy 数组中。下面的代码通过重新分配原始 `x` 数组中的元素来演示这一点。更改会显示在 `y` 数组中，因为它们指向相同的已分配内存：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figz_HTML.png](img/463775_1_En_4_Figz_HTML.png)
请记住，`as_strided` *不会*检查您是否停留在内存块边界内。因此，如果目标矩阵的大小没有被可用数据填满，剩余元素将来自该内存位置的任何字节。换句话说，没有默认的零填充或其他防御内存块边界的策略。一种防御方法是显式控制维度，如以下代码所示：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaa_HTML.png](img/463775_1_En_4_Figaa_HTML.png)

## 4.7 Numpy 内存数据结构

让我们检查 Numpy 源代码中的以下数据结构 `typedef`：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figab_HTML.png](img/463775_1_En_4_Figab_HTML.png)
让我们创建一个 16 位整数的 Numpy 数组并探索它：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figac_HTML.png](img/463775_1_En_4_Figac_HTML.png)
我们可以使用 `x.data` 属性查看原始数据：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figad_HTML.png](img/463775_1_En_4_Figad_HTML.png)
注意字节的顺序。现在，将 `dtype` 更改为无符号的两字节大端整数：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figae_HTML.png](img/463775_1_En_4_Figae_HTML.png)
再次注意字节的顺序。这就是内存中数据的小端/大端的含义。我们可以使用 `frombuffer` 直接从字节创建 Numpy 数组，如下所示。注意使用不同 `dtype` 的效果：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaf_HTML.png](img/463775_1_En_4_Figaf_HTML.png)
一旦创建了 `ndarray`，您就可以将其重新转换为不同的 `dtype` 或更改视图的 `dtype`。粗略地说，转换会复制数据。例如：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figag_HTML.png](img/463775_1_En_4_Figag_HTML.png)
或者，我们可以使用视图重新解释数据：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figah_HTML.png](img/463775_1_En_4_Figah_HTML.png)

请注意，`y` 不是新内存，它只是引用现有内存并使用不同的 `dtype` 重新解释它。

## Numpy 内存步幅

上面 `typedef` 中的步幅涉及 Numpy 如何在数组之间和数组内部移动。*步幅*是到达下一个连续数组元素所需的字节数。每个维度有一个步幅。考虑以下 Numpy 数组：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figai_HTML.png](img/463775_1_En_4_Figai_HTML.png)
因此，如果我们想索引 `x[1,2]`，我们必须使用以下偏移量：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaj_HTML.png](img/463775_1_En_4_Figaj_HTML.png)
Numpy 支持 C 顺序（即按列）和 Fortran 顺序（即按行）。例如：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figak_HTML.png](img/463775_1_En_4_Figak_HTML.png)
注意两种顺序的步幅之间的差异。对于 C 顺序，在行之间移动需要 3 个字节，在列之间移动需要 1 个字节，而对于 Fortran 顺序，在行之间移动需要 1 个字节，但在列之间移动需要 2 个字节。这种模式在更高维度中继续：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figal_HTML.png](img/463775_1_En_4_Figal_HTML.png)
要使用字节偏移量获取 `[1,2,3]` 元素，我们可以执行以下操作：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figam_HTML.png](img/463775_1_En_4_Figam_HTML.png)
再次强调，通过切片创建视图只是改变了步幅！
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figan_HTML.png](img/463775_1_En_4_Figan_HTML.png)
转置也只是交换步幅：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figao_HTML.png](img/463775_1_En_4_Figao_HTML.png)



通常，重塑（reshape）操作*不仅*会改变步长（stride），有时还会复制数据。内存布局（即步长）会影响性能，因为 CPU 缓存的存在。CPU 会从主内存中按块拉取数据，因此如果在一个块中能连续操作许多元素，就能减少从主内存传输数据的次数，从而加快计算速度。

## 4.8 数组逐元素操作

在 Numpy 中，常见的成对算术运算是逐元素进行的：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figap_HTML.png](img/463775_1_En_4_Figap_HTML.png)

**编程提示：注意 Numpy 的就地操作**

对于 Numpy 数组，就地操作（如`x -= x.T`）很容易出错，因此通常应避免使用，否则可能导致后续难以发现的错误。

## 4.9 通用函数

既然我们已经知道如何创建和操作 Numpy 数组，接下来考虑如何使用 Numpy 的其他特性进行计算。通用函数（*ufuncs*）是经过优化的 Numpy 函数，能在 C 语言层面（即 Python 解释器之外）高效计算 Numpy 数组。让我们计算三角函数正弦值：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaq_HTML.png](img/463775_1_En_4_Figaq_HTML.png)

请注意，Python 有一个内置的`math`模块，其中包含自己的正弦函数：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figar_HTML.png](img/463775_1_En_4_Figar_HTML.png)

输出是一个列表，而不是 Numpy 数组。为了处理`a`的所有元素，我们必须使用列表推导式来计算正弦值。这是因为 Python 的`math`函数一次只能处理数组中的一个元素。Numpy 的正弦函数不需要这些额外的语义，因为计算是在 Numpy 的 C 代码中运行的，*位于*Python 解释器之外。这就是 Numpy 相比纯 Python 代码能实现 200-300 倍加速的原因。因此，执行以下操作：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figas_HTML.png](img/463775_1_En_4_Figas_HTML.png)

完全违背了使用 Numpy 的初衷。请尽可能始终使用 Numpy 的通用函数！![../images/463775_1_En_4_Chapter/463775_1_En_4_Figat_HTML.png](img/463775_1_En_4_Figat_HTML.png)

## 4.10 Numpy 数据输入/输出

Numpy 使得数据的文件读写变得简单：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figau_HTML.png](img/463775_1_En_4_Figau_HTML.png)

Numpy 数组可以使用相应的`np.savetxt`函数保存。

## 4.11 线性代数

Numpy 可以直接调用经过验证的 LAPACK/BLAS 线性代数代码。Numpy 中线性代数函数的主要入口是`linalg`子模块，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figav_HTML.png](img/463775_1_En_4_Figav_HTML.png)

要计算矩阵的行-列乘积，可以使用矩阵对象，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaw_HTML.png](img/463775_1_En_4_Figaw_HTML.png)

更一般地，可以使用 Numpy 的点积，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figax_HTML.png](img/463775_1_En_4_Figax_HTML.png)

`dot`的优势在于它适用于任意维度。这对于类似张量的收缩操作非常方便（更多信息请参阅 Numpy 的`tensordot`）。自 Python 3.6 起，Numpy 矩阵乘法也支持`@`符号![../images/463775_1_En_4_Chapter/463775_1_En_4_Figay_HTML.png](img/463775_1_En_4_Figay_HTML.png)

## 4.12 广播

广播功能极其强大，但需要时间来理解。引用 Travis Oliphant 的《*NumPy 指南*》[[1](https://doi.org/10.1007/978-3-030-68952-0)]：

1.  所有`ndim`小于最大`ndim`输入数组的输入数组，其形状前会补 1。
2.  输出形状中每个维度的大小是所有输入形状在该维度上的最大值。
3.  如果一个输入在特定维度上的形状与输出形状匹配，或者其值恰好为 1，则该输入可用于计算。
4.  如果一个输入的形状在某个维度上的大小为 1，则该维度的第一个数据条目将用于沿该维度的所有计算。换句话说，通用函数的步进机制在需要时将不会沿该维度步进（该维度的步长将为 0）。

理解这些规则的一个更简单的方法如下：

1.  如果数组形状的长度不同，则在较小形状的左侧用 1 填充。
2.  如果任何对应的维度不匹配，则沿大小为 1 的维度进行复制。
3.  如果任何对应的维度中没有 1，则引发错误。

一些例子会有所帮助。考虑这两个数组：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaz_HTML.png](img/463775_1_En_4_Figaz_HTML.png)

你想计算它们的逐元素乘积。问题是，对于不同形状的数组，此操作未定义。我们可以用以下循环来定义这种情况下逐元素乘积的含义，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figba_HTML.png](img/463775_1_En_4_Figba_HTML.png)

但现在我们丢失了`x`和`y`的输入维度。我们可以通过如下重塑输出来保留这些维度：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbb_HTML.png](img/463775_1_En_4_Figbb_HTML.png)

另一种理解我们刚刚计算结果的方式是将其视为矩阵外积，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbc_HTML.png](img/463775_1_En_4_Figbc_HTML.png)

但如何将其推广到处理多维情况呢？让我们考虑给`y`添加一个*单例*维度，如![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbd_HTML.png](img/463775_1_En_4_Figbd_HTML.png)

为了可读性，我们可以使用`np.newaxis`代替`None`。现在，如果我们直接尝试，广播将通过沿单例维度复制来处理不兼容的维度：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbe_HTML.png](img/463775_1_En_4_Figbe_HTML.png)

并且这适用于更复杂的表达式：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbf_HTML.png](img/463775_1_En_4_Figbf_HTML.png)

但如果你不喜欢结果数组的形状怎么办？![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbg_HTML.png](img/463775_1_En_4_Figbg_HTML.png)

现在，让我们考虑一个更大的例子![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbh_HTML.png](img/463775_1_En_4_Figbh_HTML.png)

你想将这两个数组逐元素相乘。结果将是一个 2 x 4 x 3 x 5 的多维矩阵：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbi_HTML.png](img/463775_1_En_4_Figbi_HTML.png)

让我们逐个展开，看看广播在每次乘法中做了什么，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbj_HTML.png](img/463775_1_En_4_Figbj_HTML.png)

我们可以使用`axis`关键字参数沿任何维度对元素求和，![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbk_HTML.png](img/463775_1_En_4_Figbk_HTML.png)

**用广播简化循环**

使用广播，计算将一个 25 美分硬币（即 25 美分）拆分成 1 美分、5 美分和 10 美分硬币的方式数量：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbl_HTML.png](img/463775_1_En_4_Figbl_HTML.png)

这可以用广播在*一行*内完成：![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbm_HTML.png](img/463775_1_En_4_Figbm_HTML.png)



这意味着上面的嵌套 for 循环等同于 Numpy 的广播机制，因此每当看到这种嵌套循环模式时，都可能是一个使用广播的机会。

## 4.13 掩码数组

Numpy 还允许对数组的特定部分进行掩码操作。这在图像处理中非常流行：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbn_HTML.png](img/463775_1_En_4_Figbn_HTML.png)

### 从自定义对象创建 Numpy 数组

要使自定义对象与 Numpy 数组兼容，我们必须定义 `__array__` 方法：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbo_HTML.png](img/463775_1_En_4_Figbo_HTML.png)

## 4.14 浮点数

在内存有限的计算机上表示浮点数时存在精度限制。例如，下面展示了在两个简单数字相加时出现的这些限制，
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbp_HTML.png](img/463775_1_En_4_Figbp_HTML.png)

为什么输出不是 0.3？问题在于这两个数字的浮点表示以及执行加法的算法。要在二进制中表示一个整数，我们只需用 2 的幂次方将其写出。例如，230 = (11100110)[2]。Python 可以使用字符串格式化进行此转换，
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbq_HTML.png](img/463775_1_En_4_Figbq_HTML.png)

要将整数相加，我们只需将对应的位相加，并将其放入允许的位数中。除非发生溢出（结果无法用该位数表示），否则没有问题。表示浮点数更为棘手，因为我们必须将这些数字表示为二进制分数。IEEE 754 标准要求浮点数表示为 ± *C* × 2^(*E*)，其中 C 是有效数字（*尾数*），E 是指数。

要将常规十进制小数表示为二进制小数，我们需要计算该小数在以下形式中的展开：*a* [1]∕2 + *a* [2]∕2² + *a* [3]∕2³... 换句话说，我们需要找到 *a* [*i*] 系数。我们可以使用与处理十进制小数相同的过程来完成此操作：只需不断除以 1∕2 的分数幂，并跟踪整数部分和小数部分。Python 的 `divmod` 函数可以完成大部分工作。例如，要将 0.125 表示为二进制小数，
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbr_HTML.png](img/463775_1_En_4_Figbr_HTML.png)

元组中的第一个元素是商，另一个是余数。如果商大于 1，则对应的 *a* [*i*] 项为 1，否则为 0。对于此示例，我们有 *a* [1] = 0。要获得展开式中的下一项，我们只需不断乘以 2，这会将我们沿着展开式向右移动到 *a* [*i*+1]，依此类推。然后，
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbs_HTML.png](img/463775_1_En_4_Figbs_HTML.png)

当余数项为零时，算法停止。因此，我们得到 0.125 = (0.001)[2]。规范要求展开式中的首项为 1。因此，我们有 0.125 = (1.000) × 2^(−3)。这意味着有效数字是 1，指数是 -3。

现在，让我们回到我们的主要问题 0.1+0.2，通过编写上述各个步骤来推导 0.1 的表示：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbt_HTML.png](img/463775_1_En_4_Figbt_HTML.png)

请注意，该表示具有无限循环的模式。这意味着我们有 $$(1.\overline {1001})_2 \times 2^{-4}$$。IEEE 标准没有表示无限循环序列的方法。尽管如此，我们可以计算这个：
![ $$\displaystyle \begin{aligned}\sum_{n=1}^\infty \frac{1}{2^{4 n-3}} +\frac{1}{2^{4 n}} = \frac{3}{5} \end{aligned}$$ ](img/463775_1_En_4_Chapter_TeX_Equa.png)

因此，0.1 ≈ 1.6 × 2^(−4)。根据 IEEE 754 标准，对于 float 类型，我们有 24 位用于有效数字，23 位用于小数部分。由于我们无法表示无限循环序列，我们必须在 23 位处进行舍入，即 10011001100110011001101。因此，虽然有效数字的表示曾经是 1.6，但经过此舍入后，现在变为
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbu_HTML.png](img/463775_1_En_4_Figbu_HTML.png)

因此，我们现在有 0.1 ≈ 1.600000023841858 × 2^(−4) = 0.10000000149011612。对于 0.2 的展开，我们有相同的循环序列但指数不同，因此我们有 0.2 ≈ 1.600000023841858 × 2^(−3) = 0.20000000298023224。要在二进制中将 0.1+0.2 相加，我们必须调整指数直到它们与两者中较大的那个匹配。因此，
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbv_HTML.png](img/463775_1_En_4_Figbv_HTML.png)

现在，总和必须缩放回以适应有效数字的可用位数，因此结果是 1.00110011001100110011010，指数为 -2。如下所示以通常方式计算此值，得到结果：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbw_HTML.png](img/463775_1_En_4_Figbw_HTML.png)

这与我们使用 numpy 得到的结果一致
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbx_HTML.png](img/463775_1_En_4_Figbx_HTML.png)

对于 64 位浮点数，整个过程是相同的。Python 有 `fractions` 和 `decimal` 模块，允许更精确的数字表示。`decimal` 模块对于某些金融计算尤为重要。

### 舍入误差

让我们考虑在 32 位浮点数中将 100,000,000 和 10 相加的例子。

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figby_HTML.png](img/463775_1_En_4_Figby_HTML.png)

这意味着 100, 000, 000 = (1.01111101011110000100000000)[2] × 2²⁶。同样，10 = (1.010)[2] × 2³。要将它们相加，我们必须使指数匹配，如下所示：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbz_HTML.png](img/463775_1_En_4_Figbz_HTML.png)

现在，我们必须进行舍入，因为我们只有小数点后 23 位，得到 1.0111110101111000010000，从而丢失了末尾的 10 位。这实际上使我们开始时的十进制数 10 = (1010)[2] 变成了 8 = (1000)[2]。因此，再次使用 Numpy，
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figca_HTML.png](img/463775_1_En_4_Figca_HTML.png)

这里的问题是两个数字的数量级差异如此之大，以至于在较小的数字右移时导致了有效数字位的损失。在对这类数字求和时，Kahan 求和算法（参见 `math.fsum()`）可以有效地管理这些舍入误差：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcb_HTML.png](img/463775_1_En_4_Figcb_HTML.png)

### 抵消误差

当两个几乎相等的浮点数相减时，会产生抵消误差（有效数字损失）。让我们考虑减去 0.1111112 和 0.1111111。作为二进制小数，我们有以下内容：

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcc_HTML.png](img/463775_1_En_4_Figcc_HTML.png)

作为二进制小数，这是 1.11，指数为 -23，或 (1.75)[10] × 2^(−23) ≈ 0.00000010430812836。在 Numpy 中，这种精度损失如下所示：
![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcd_HTML.png](img/463775_1_En_4_Figcd_HTML.png)



总而言之，在使用浮点数时，必须使用类似 `Numpy.allclose` 的方法来检查近似相等性，而不是使用常规的 Python 相等性（即 `==`）运算符。这强制执行误差界限，而非严格相等。只要可行，就使用固定比例尺来采用整数值，而不是小数。双精度 64 位浮点数比单精度好得多，虽然不能完全消除这些问题，但对于除最严格精度要求之外的所有情况，都能有效地将问题推迟。Kahan 算法对于在非常大的数据集上对浮点数求和而不累积舍入误差非常有效。为了最小化抵消误差，请重新调整计算以避免减去两个几乎相等的数字。

**编程提示：** `decimal` 模块

Python 有一个内置的 `decimal` 模块，它使用不同的方法来管理浮点数，特别适用于金融计算。缺点是 `decimal` 比这里描述的 IEEE 浮点标准慢得多。

## 4.15 高级 Numpy 数据类型

Numpy 数据类型也有助于读取二进制数据文件的结构化部分。例如，WAV 文件有一个 44 字节的头格式：

| 项目 | 描述 |
|---|---|
| chunk_id | "RIFF" |
| chunk_size | 4 字节无符号小端整数 |
| format | "WAVE" |
| fmt_id | "fmt" |
| fmt_size | 4 字节无符号小端整数 |
| audio_fmt | 2 字节无符号小端整数 |
| num_channels | 2 字节无符号小端整数 |
| sample_rate | 4 字节无符号小端整数 |
| byte_rate | 4 字节无符号小端整数 |
| block_align | 2 字节无符号小端整数 |
| bits_per_sample | 2 字节无符号小端整数 |
| data_id | "data" |
| data_size | 4 字节无符号小端整数 |

你可以使用以下代码从网上打开这个测试样本文件，以获取 `chunk_id` 的前四个字节：

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figce_HTML.png](img/463775_1_En_4_Figce_HTML.png)

读取接下来的四个小端字节得到 `chunk_size`：

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcf_HTML.png](img/463775_1_En_4_Figcf_HTML.png)

请注意，返回的字节存在字节序问题。我们可以如下获取接下来的四个字节：

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcg_HTML.png](img/463775_1_En_4_Figcg_HTML.png)

像这样继续下去，我们可以获取头的其余部分，但最好使用以下自定义数据类型：

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figch_HTML.png](img/463775_1_En_4_Figch_HTML.png)

然后，我们重新开始并执行以下操作，但使用 `urlretrieve`，它会写入 Numpy 所需的临时文件：

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figci_HTML.png](img/463775_1_En_4_Figci_HTML.png)

请注意，输出整齐地封装了各个字节及其对应的字节序问题。现在我们有了头信息，它告诉我们数据中有多少字节，我们可以读取其余数据并使用其他头字段正确处理它。

### 格式化 Numpy 数组

有时 Numpy 数组在查看时可能非常密集。`np.set_printoptions` 函数可以通过为不同的 Numpy 数据类型提供自定义格式化选项来帮助减少视觉混乱。请记住，这是一个格式化问题，底层数据没有被更改。例如，要将浮点 Numpy 数组的表示更改为 `% 3.2f`，我们可以执行以下操作：

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcj_HTML.png](img/463775_1_En_4_Figcj_HTML.png)


# 5. Pandas

José Unpingco^(1)
(1) University of California, San Diego, CA, USA

关键词：Series, DataFrame, Reindexing, Indexing, Broadcasting, Categoricals, Merge, Memory usage, Displaying DataFrames, MultiIndex, Pipes, Databases, Customizing, Rolling and filling

Pandas 是一个强大的模块，它在 Numpy 之上进行了优化，并提供了一套特别适合时间序列和电子表格风格数据分析的数据结构（想想 Excel 中的数据透视表）。如果你熟悉 R 统计包，那么你可以将 Pandas 视为为 Python 提供了一个由 Numpy 驱动的 DataFrame。Pandas 提供了一个 DataFrame 对象（以及其他对象），它建立在 Numpy 平台上，以简化数据操作（特别是时间序列）用于统计处理。Pandas 在量化金融中特别受欢迎。Pandas 的主要特点包括快速的数据操作和对齐、在不同格式和 SQL 数据库之间交换数据的工具、处理缺失数据以及清理混乱数据。

## 5.1 使用 Series

理解 Pandas Series 对象最简单的方法是将其视为两个 Numpy 数组的容器，一个用于索引，另一个用于数据。回想一下，Numpy 数组已经像常规 Python 列表一样具有整数索引。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figa_HTML.png](img/463775_1_En_5_Figa_HTML.png)

这个对象可以用普通的 Numpy 风格进行索引，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figb_HTML.png](img/463775_1_En_5_Figb_HTML.png)

我们也可以直接获取 Numpy 数组，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figc_HTML.png](img/463775_1_En_5_Figc_HTML.png)

与 Numpy 数组不同，你可以拥有混合类型，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figd_HTML.png](img/463775_1_En_5_Figd_HTML.png)

请注意，单列中的混合类型可能导致下游效率低下和其他问题。`pd.Series` 中的索引超越了整数索引。例如，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Fige_HTML.png](img/463775_1_En_5_Fige_HTML.png)

由于其作为金融数据（即股票价格）处理工具的历史，Pandas *非常*擅长管理时间序列

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figf_HTML.png](img/463775_1_En_5_Figf_HTML.png)

你可以立即对数据（不是索引！）进行一些基本的描述性统计

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figg_HTML.png](img/463775_1_En_5_Figg_HTML.png)

你也可以使用其方法绘制 Series（参见图 5.1）：

![../images/463775_1_En_5_Chapter/463775_1_En_5_Fig1_HTML.png](img/463775_1_En_5_Fig1_HTML.png)

图 5.1 Series 对象的快速绘图



![../images/463775_1_En_5_Chapter/463775_1_En_5_Figh_HTML.png](img/463775_1_En_5_Figh_HTML.png)数据可以通过索引进行汇总。例如，要统计我们拥有数据的各个星期几：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figi_HTML.png](img/463775_1_En_5_Figi_HTML.png)
请注意，约定 0 代表星期一，1 代表星期二，依此类推。因此，数据集中只有一个星期日（第 6 天）。`groupby`方法根据通过`by`关键字参数给出的谓词，将数据划分为不相交的组。考虑以下 Series，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figj_HTML.png](img/463775_1_En_5_Figj_HTML.png)
让我们根据值中的元素是偶数还是奇数，使用取模（`%`）运算符对其进行分组，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figk_HTML.png](img/463775_1_En_5_Figk_HTML.png)
第一行根据索引是偶数还是奇数对`Series`对象的元素进行分组。lambda 函数根据相应的索引是偶数还是奇数分别返回 0 或 1。下一行显示 0（即偶数）组，再下一行显示 1（奇数）组。现在我们有了独立的组，我们可以对每个组执行各种汇总操作，将其简化为单个值。例如，在下面的例子中，我们获取每个组的最大值：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figl_HTML.png](img/463775_1_En_5_Figl_HTML.png)

请注意，上述操作返回另一个`Series`对象，其索引对应于`[0,1]`元素。组的数量将与`by`函数的唯一输出数量相同。

## 5.2 使用 DataFrame

虽然`Series`对象可以看作封装了两个 Numpy 数组（索引和值），但 Pandas 的`DataFrame`是共享*单一*索引的`Series`对象组的封装。我们可以使用字典创建`DataFrame`，如下所示：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figm_HTML.png](img/463775_1_En_5_Figm_HTML.png)
请注意，输入字典中的键现在是`DataFrame`的列标题（标签），每个对应的列与字典中相应的值列表匹配。与`Series`对象一样，`DataFrame`也有一个索引，即最左侧的`[0,1,2,3]`列。我们可以使用`iloc`从每列中提取元素，它忽略给定的索引并返回传统的 Numpy 切片，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Fign_HTML.png](img/463775_1_En_5_Fign_HTML.png)
或者通过直接切片或使用*点*表示法，如下所示：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figo_HTML.png](img/463775_1_En_5_Figo_HTML.png)

**编程提示：列名中的空格**

只要`DataFrame`中的列名*不*包含空格或其他可求值的语法（如连字符），你就可以使用点表示法以属性风格访问列值。你可以使用`df.columns`报告列名。

对`DataFrame`的后续操作会保留其按列的结构，如下所示：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figp_HTML.png](img/463775_1_En_5_Figp_HTML.png)
其中每列都被求和。使用`DataFrame`进行分组和聚合比使用`Series`更加强大。让我们构建以下`DataFrame`，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figq_HTML.png](img/463775_1_En_5_Figq_HTML.png)
在上面的`DataFrame`中，请注意`col1`列只有两个*不同的*条目。我们可以使用此列对数据进行分组，如下所示：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figr_HTML.png](img/463775_1_En_5_Figr_HTML.png)
请注意，每个组对应于`col1`为其两个值之一的条目。现在我们已经按`col1`进行了分组，与`Series`对象一样，我们也可以对每个组进行函数式汇总，如下所示：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figs_HTML.png](img/463775_1_En_5_Figs_HTML.png)

其中求和操作应用于每个组中存在的每个数据框。请注意，上述输出的索引是原始`col1`中的每个值。

`DataFrame`可以使用`eval`方法基于现有列计算新列，如下所示：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figt_HTML.png](img/463775_1_En_5_Figt_HTML.png)
请注意，你可以将输出分配给`DataFrame`的新列，如图所示。我们可以按多列分组，如下所示：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figu_HTML.png](img/463775_1_En_5_Figu_HTML.png)
对每个组执行求和操作得到以下结果：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figv_HTML.png](img/463775_1_En_5_Figv_HTML.png)
此输出比我们目前看到的任何内容都要复杂得多，因此让我们仔细分析一下。在标题下方，第一行`2 1 1`表示对于`sum_col=2`和`col1`的所有值（即仅为值 1），`col2`的值为 1。对于下一行，相同的模式适用，除了对于`sum_col=3`，现在`col1`有两个值，即 0 和 1，它们各自在`col2`的求和操作中有对应的两个值。这种分层显示是查看结果的一种方式。请注意，上面的层次并不均匀。或者，我们可以取消堆叠此结果，以获得先前结果的以下表格视图：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figw_HTML.png](img/463775_1_En_5_Figw_HTML.png)

`NaN`值表示表中没有条目的位置。例如，对于`(sum_col=2,col2=0)`这对值，在`DataFrame`中没有对应的值，你可以通过查看倒数第二个代码块来验证。也没有对应于`(sum_col=4,col2=1)`这对值的条目。因此，这表明倒数第二个代码块中的原始表示与此处相同，只是没有上述由`NaN`指示的缺失条目。

让我们继续索引数据框。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figx_HTML.png](img/463775_1_En_5_Figx_HTML.png)
现在，你可以按名称访问每一列，如下所示：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figy_HTML.png](img/463775_1_En_5_Figy_HTML.png)
或者，使用更快的属性风格表示法
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figz_HTML.png](img/463775_1_En_5_Figz_HTML.png)
现在，我们可以进行一些基本的计算和索引。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaa_HTML.png](img/463775_1_En_5_Figaa_HTML.png)

## 5.3 重新索引



`DataFrame`或`Series`拥有一个索引，可以通过重新索引来对齐数据。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figab_HTML.png](img/463775_1_En_5_Figab_HTML.png)

注意新创建的`Series`对象如何拥有一个新索引，并用`NaN`填充缺失项。你可以通过在`reindex`中使用`fill_value`关键字参数来用其他值填充。在处理有序数据时，也可以进行后向填充和前向填充（`ffill`），如下所示：

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figac_HTML.png](img/463775_1_En_5_Figac_HTML.png)

更复杂的插值方法是可能的，但不能直接使用`reindex`。重新索引也适用于`DataFrame`，但可以应用于两个维度中的一个或两个。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figad_HTML.png](img/463775_1_En_5_Figad_HTML.png)

现在，我们可以按如下方式通过索引重新索引：

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figae_HTML.png](img/463775_1_En_5_Figae_HTML.png)

注意缺失的`z`元素是如何被填充的，就像之前的`Series`对象一样。相同的行为也适用于重新索引列，如下所示：

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaf_HTML.png](img/463775_1_En_5_Figaf_HTML.png)

同样，我们有相同的填充行为，现在只是应用于列。相同的后向填充和前向填充适用于有序的列/索引，就像之前一样。

## 5.4 删除项目

回到我们之前的`Series`对象，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figag_HTML.png](img/463775_1_En_5_Figag_HTML.png)

要删除索引为`'a'`的数据，我们可以使用`drop`方法，它将返回一个移除了指定数据的新`Series`对象，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figah_HTML.png](img/463775_1_En_5_Figah_HTML.png)

请记住，除非我们使用`inplace`关键字参数或显式使用`del`，否则这是一个*新的*`Series`对象，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figai_HTML.png](img/463775_1_En_5_Figai_HTML.png)

相同的模式适用于`DataFrame`。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaj_HTML.png](img/463775_1_En_5_Figaj_HTML.png)

或者，沿着列维度，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figak_HTML.png](img/463775_1_En_5_Figak_HTML.png)

同样，关于使用`del`和`inplace`的相同说明也适用于`DataFrame`。

## 5.5 高级索引

Pandas 提供了非常强大和快速的切片，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figal_HTML.png](img/463775_1_En_5_Figal_HTML.png)

请注意，与常规 Python 索引不同，使用标签切片时*两个*端点都包含在内。这也可以用于赋值，如下所示：

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figam_HTML.png](img/463775_1_En_5_Figam_HTML.png)

类似的行为适用于`DataFrame`。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figan_HTML.png](img/463775_1_En_5_Figan_HTML.png)

你可以不使用冒号（`:`）来选取单个列。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figao_HTML.png](img/463775_1_En_5_Figao_HTML.png)

使用`loc`可以将基于标签的切片与类似 Numpy 的冒号切片混合使用，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figap_HTML.png](img/463775_1_En_5_Figap_HTML.png)

其思想是`loc`的第一个参数索引行，第二个参数索引列。启发式方法允许进行类似 Numpy 的索引，而无需担心标签。你可以使用`iloc`回到普通的 Numpy 索引。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaq_HTML.png](img/463775_1_En_5_Figaq_HTML.png)

## 5.6 广播和数据对齐

在对一个或多个`Series`或`DataFrame`对象进行操作时，需要记住的主要一点是索引总是对齐计算。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figar_HTML.png](img/463775_1_En_5_Figar_HTML.png)

请注意，`y`缺少`x`中的一个索引，所以当我们相加它们时，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figas_HTML.png](img/463775_1_En_5_Figas_HTML.png)

请注意，因为`y`缺少一个索引，所以它被填充为`NaN`。这种行为也适用于`DataFrame`，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figat_HTML.png](img/463775_1_En_5_Figat_HTML.png)

请注意，不重叠的元素被填充为`NaN`。对于简单操作，你可以使用命名操作来指定填充值。例如，在最后一种情况下，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figau_HTML.png](img/463775_1_En_5_Figau_HTML.png)

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figav_HTML.png](img/463775_1_En_5_Figav_HTML.png)

当我们将这个`Series`对象与完整的`DataFrame`相加时，我们得到以下结果：

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaw_HTML.png](img/463775_1_En_5_Figaw_HTML.png)

将其与原始`DataFrame`进行比较，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figax_HTML.png](img/463775_1_En_5_Figax_HTML.png)

这表明`Series`对象被广播到各行，与`DataFrame`中的列对齐。这是一个不同的`Series`对象的示例，它缺少`DataFrame`中的一些列，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figay_HTML.png](img/463775_1_En_5_Figay_HTML.png)

请注意，广播仍然沿着行进行，与列对齐，但用`NaN`填充了缺失的条目。

这是一个快速的 Python 测试，使用正则表达式来测试相对较小的质数，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaz_HTML.png](img/463775_1_En_5_Figaz_HTML.png)

现在，我们可以找出哪个列标签包含最多的质数

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figba_HTML.png](img/463775_1_En_5_Figba_HTML.png)

布尔值在下面的求和中被自动转换：

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbb_HTML.png](img/463775_1_En_5_Figbb_HTML.png)

这仅仅是使用 Pandas 几乎可以自动完成的流畅数据分析类型的冰山一角。

**编程技巧：Pandas 性能**

Pandas 的`groupby`、`apply`和`applymap`灵活而强大，但 Pandas 必须在 Python 解释器中评估它们，*而不是*在优化的 Pandas 代码中，这会导致显著的减速。因此，最好始终使用 Pandas 本身内置的函数，而不是定义纯 Python 函数来输入到这些方法中。

## 5.7 分类与合并



Pandas 支持一些关系代数操作，例如表连接。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbc_HTML.png](img/463775_1_En_5_Figbc_HTML.png)

表连接是通过 `merge` 函数实现的。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbd_HTML.png](img/463775_1_En_5_Figbd_HTML.png)

`on` 关键字参数表示在 `A` 列中具有匹配对应条目的两个 DataFrame 进行合并。请注意，合并后索引并未保留。为了让事情更有趣，我们通过删除其中一行来使 `ef` DataFrame 变得不同，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbe_HTML.png](img/463775_1_En_5_Figbe_HTML.png)

现在，让我们再次尝试合并。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbf_HTML.png](img/463775_1_En_5_Figbf_HTML.png)

请注意，只有同时匹配两个 DataFrame 的 `A` 元素（即两个 DataFrame 的交集）才会被保留。我们可以通过使用 `how` 关键字参数来改变这一点。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbg_HTML.png](img/463775_1_En_5_Figbg_HTML.png)

`how=left` 关键字参数告诉连接操作保留左侧 DataFrame（本例中为 `df`）的所有键，并在右侧 DataFrame（`ef`）中缺失的地方用 `NaN` 填充。如果 `ef` 中有 `A` 方向的元素在 `df` 中不存在，那么这些元素将会消失，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbh_HTML.png](img/463775_1_En_5_Figbh_HTML.png)

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbi_HTML.png](img/463775_1_En_5_Figbi_HTML.png)

同样，我们可以使用 `how=right` 来使用右侧 DataFrame 的键，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbj_HTML.png](img/463775_1_En_5_Figbj_HTML.png)

我们可以使用 `how=outer` 来获取键的并集，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbk_HTML.png](img/463775_1_En_5_Figbk_HTML.png)

另一个常见任务是将连续数据分割成离散的区间。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbl_HTML.png](img/463775_1_En_5_Figbl_HTML.png)

`pd.cut` 函数接受数组中的数据，并将它们放入分类变量 `cats` 中。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbm_HTML.png](img/463775_1_En_5_Figbm_HTML.png)

半开区间表示每个类别的边界。你可以通过传递 `right=False` 关键字参数来改变区间的奇偶性。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbn_HTML.png](img/463775_1_En_5_Figbn_HTML.png)

上面的 `-1` 表示 `0` 不包含在两个类别中的任何一个，因为区间在左侧是开放的。你可以计算每个类别中的元素数量，如下所示，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbo_HTML.png](img/463775_1_En_5_Figbo_HTML.png)

可以使用 `labels` 关键字参数为每个类别传递描述性名称。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbp_HTML.png](img/463775_1_En_5_Figbp_HTML.png)

请注意，如果你为 `bins` 传递一个整数参数，它将自动分割成大小相等的类别。`qcut` 函数非常相似，只是它按四分位数进行分割。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbq_HTML.png](img/463775_1_En_5_Figbq_HTML.png)

## 5.8 内存使用和数据类型

你会发现自己使用 Pandas 处理*大量*数据。以下是一些高效处理的技巧。首先，我们需要来自 Seaborn 的企鹅数据集，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbr_HTML.png](img/463775_1_En_5_Figbr_HTML.png)

这不是一个特别大的数据集，但足以说明问题。让我们检查一下 DataFrame 的 `dtypes`，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbs_HTML.png](img/463775_1_En_5_Figbs_HTML.png)

注意其中一些被标记为 `object`。这通常意味着效率低下，因为这种通用数据类型可能会消耗过多的内存。Pandas 提供了一种简单的方法来评估 DataFrame 的内存消耗，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbt_HTML.png](img/463775_1_En_5_Figbt_HTML.png)

现在，我们对这个 DataFrame 的内存消耗有了概念，我们可以通过更改 `dtypes` 来改进它。我们之前讨论的 `categorical` 类型可以指定为 `sex` 列的新数据类型，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbu_HTML.png](img/463775_1_En_5_Figbu_HTML.png)

这导致该列的内存减少了近 40 倍，如果 DataFrame 有数千行，这可能很重要。这之所以有效，是因为 `sex` 列中的行数远多于不同值的数量。让我们继续使用 `category` 作为 `species` 和 `island` 列的数据类型。

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbv_HTML.png](img/463775_1_En_5_Figbv_HTML.png)

为了比较，我们可以将它们并排放入一个新的 DataFrame，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbw_HTML.png](img/463775_1_En_5_Figbw_HTML.png)

这显示了我们更改为分类数据类型的列具有小得多的内存占用。如果我们不需要那么高的精度，我们也可以将数值类型从默认的 `float64` 更改。例如，`flipper_length_mm` 列以毫米为单位测量，任何测量都没有小数部分。因此，我们可以将该列更改为以下数据类型，并节省四倍的内存，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbx_HTML.png](img/463775_1_En_5_Figbx_HTML.png)

以下是摘要，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figby_HTML.png](img/463775_1_En_5_Figby_HTML.png)

因此，通过将默认的 `object` 数据类型更改为其他更小的数据类型，可以显著节省内存，并可能加速 DataFrame 的后续处理。当使用 `pd.read_html` 直接从网页抓取数据到 DataFrame 时，尤其如此，即使数据在网页上看起来是数值型的，通常也会导致不必要的沉重 `object` 数据类型。

## 5.9 常见操作

一个常见问题是如何将字符串列分割成组件。例如，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbz_HTML.png](img/463775_1_En_5_Figbz_HTML.png)

关键步骤是 `expand` 关键字参数，它将结果转换为 DataFrame。可以使用以下方式将结果分配到同一个 DataFrame 中，

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figca_HTML.png](img/463775_1_En_5_Figca_HTML.png)

请注意，不使用 `expand` 关键字参数会导致输出列表而不是 DataFrame

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcb_HTML.png](img/463775_1_En_5_Figcb_HTML.png)

这可以通过对输出使用 `apply` 来从列表转换为 `Series` 对象来修复，如下所示，^(⁹)

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcc_HTML.png](img/463775_1_En_5_Figcc_HTML.png)



`apply` 方法是 DataFrame 中最强大、最通用的方法之一。它作用于 DataFrame 的各个列（即 `pd.Series`）对象。与保持 DataFrame 形状不变的 `applymap` 方法不同，`apply` 方法可以返回不同形状的对象。例如，在一个包含数值行的 DataFrame 上执行类似 `df.apply(lambda i:i[i>3])` 的操作，将返回一个较小的、被截断并填充了 NaN 的 DataFrame。此外，`df.apply(raw=True)` 关键字参数通过直接操作 DataFrame 列中的底层 Numpy 数组来加速该方法。这意味着 `apply` 方法直接处理 Numpy 数组，而不是通常的 `pd.Series` 对象。

`transform` 方法与 `apply` 密切相关，但必须生成一个维度相同的输出 DataFrame。例如，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcd_HTML.png](img/463775_1_En_5_Figcd_HTML.png)
我们可以按 `A` 分组并使用常规聚合进行归约，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figce_HTML.png](img/463775_1_En_5_Figce_HTML.png)
但通过使用 `.transform()`，我们可以将结果广播回原始 DataFrame 中各自的位置。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcf_HTML.png](img/463775_1_En_5_Figcf_HTML.png)
`describe` DataFrame 方法对于汇总给定的 DataFrame 非常有用，如下所示，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcg_HTML.png](img/463775_1_En_5_Figcg_HTML.png)
通常，去除意外的重复条目很有用。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figch_HTML.png](img/463775_1_En_5_Figch_HTML.png)

`keep` 关键字参数决定了保留哪个重复条目。

## 5.10 显示 DataFrame

Pandas 提供了 `set_option` 方法来更改 DataFrame 的视觉显示，而*不会*改变相应的数据元素。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figci_HTML.png](img/463775_1_En_5_Figci_HTML.png)
请注意，该参数是一个可调用对象，用于生成格式化的字符串。这些自定义设置可以通过 `reset_option` 撤销，例如
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcj_HTML.png](img/463775_1_En_5_Figcj_HTML.png)
`chop` 选项对于修剪过多的显示精度非常方便，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figck_HTML.png](img/463775_1_En_5_Figck_HTML.png)
在 Jupyter Notebook 中，格式化可以利用 HTML 元素和 `style.format` DataFrame 方法。例如，如图 5.2 所示，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Fig2_HTML.png](img/463775_1_En_5_Fig2_HTML.png)

**图 5.2**
DataFrame 中的 HTML 高亮项

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcl_HTML.png](img/463775_1_En_5_Figcl_HTML.png)
将结果表格格式化，其中最低收盘价以红色高亮显示，最高收盘价以绿色高亮显示。提供这类快速的视觉提示对于挑选关键数据元素至关重要。请注意，上面的括号是为了使用换行符来分隔点方法，这是一种从 R DataFrame 继承的风格。关键步骤是通过 `format()` 暴露样式格式化，然后在 Jupyter Notebook 中使用其方法为生成的 HTML 表格设置样式。以下代码更改了 Volume 列的颜色视觉渐变，如图 5.3 所示。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Fig3_HTML.png](img/463775_1_En_5_Fig3_HTML.png)

**图 5.3**
用于 HTML DataFrame 渲染的自定义颜色渐变

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcm_HTML.png](img/463775_1_En_5_Figcm_HTML.png)
背景条形图也可以嵌入到 Jupyter Notebook 的表格表示中，如下所示（参见图 5.4），
![../images/463775_1_En_5_Chapter/463775_1_En_5_Fig4_HTML.png](img/463775_1_En_5_Fig4_HTML.png)

**图 5.4**
用于 DataFrame 的自定义背景条形图

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcn_HTML.png](img/463775_1_En_5_Figcn_HTML.png)

## 5.11 多级索引

我们在使用 `groupby` 处理多列时遇到了 Pandas 的 `MultiIndex`，但这些也可以单独创建：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figco_HTML.png](img/463775_1_En_5_Figco_HTML.png)
这比下面的方式更紧凑，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcp_HTML.png](img/463775_1_En_5_Figcp_HTML.png)
但请记住，我们在创建索引时没有给它命名，这解释了那些信息不足的标题 `level_0` 和 `level_1`。我们可以交换 DataFrame 中索引的两个级别，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcq_HTML.png](img/463775_1_En_5_Figcq_HTML.png)
`pd.IndexSlice` 使得使用 `loc` 访问器对 DataFrame 进行索引变得容易得多，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcr_HTML.png](img/463775_1_En_5_Figcr_HTML.png)
请注意，多级索引可以有更多级别。这些也可以出现在列索引中，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcs_HTML.png](img/463775_1_En_5_Figcs_HTML.png)
你可以对列和行都使用 `pd.IndexSlice`，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figct_HTML.png](img/463775_1_En_5_Figct_HTML.png)
为索引的级别添加名称会很有帮助，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcu_HTML.png](img/463775_1_En_5_Figcu_HTML.png)
即使在行/列上有这些复杂的多级索引，`groupby` 方法仍然有效，但需要完整指定特定列，例如 `('B',2)`，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcv_HTML.png](img/463775_1_En_5_Figcv_HTML.png)
要理解其工作原理，请获取列切片并检查其唯一元素。这解释了输出结果行索引中的值。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcw_HTML.png](img/463775_1_En_5_Figcw_HTML.png)
现在，我们必须检查 DataFrame 中由每个这些值创建的分区，例如：
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcx_HTML.png](img/463775_1_En_5_Figcx_HTML.png)
然后对这些组求和即可得到最终输出。你也可以对组使用 `apply` 函数来计算非标量输出。例如，要减去组中每个元素的最小值，我们可以执行以下操作，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcy_HTML.png](img/463775_1_En_5_Figcy_HTML.png)

## 5.12 管道

Pandas 通过 `pipe` 函数实现了方法链。尽管这不符合 Python 风格，但它比组合函数来端到端操作 DataFrame 更容易。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcz_HTML.png](img/463775_1_En_5_Figcz_HTML.png)
假设我们需要找出列之和为奇数的那些情况。我们可以使用 `assign` 创建一个中间临时变量 `t`，然后提取 DataFrame 的相应部分，如下所示，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figda_HTML.png](img/463775_1_En_5_Figda_HTML.png)



`assign` 方法接受一个参数为 `DataFrame` 本身的函数，或者一个命名的 `DataFrame`。`query` 方法随后根据 `t` 的奇偶性过滤中间结果，最后一步是移除输出中不再需要的 `t` 变量。

## 5.13 数据文件与数据库

Pandas 拥有强大的 I/O 工具，用于处理 Excel 和 CSV 电子表格。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdb_HTML.png](img/463775_1_En_5_Figdb_HTML.png)

你会发现给定的电子表格中的日期是按照 Excel 的内部日期表示格式化的。

如果你安装了 PyTables，你可以写入 `HDFStore`。你也可以直接从 PyTables 操作 HDF5。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdc_HTML.png](img/463775_1_En_5_Figdc_HTML.png)
你可以稍后使用以下方式读取它
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdd_HTML.png](img/463775_1_En_5_Figdd_HTML.png)
来取回你的数据。你可以立即创建一个 SQLite 数据库，因为 SQLite 本身已包含在 Python 中。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figde_HTML.png](img/463775_1_En_5_Figde_HTML.png)
现在，我们可以使用通常的关系代数从数据库重新加载数据
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdf_HTML.png](img/463775_1_En_5_Figdf_HTML.png)

## 5.14 自定义 Pandas

自 Pandas 0.23 起，我们有了 `extensions.register_dataframe_accessor`，它允许在不创建子类的情况下轻松扩展 Pandas DataFrames/Series。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdg_HTML.png](img/463775_1_En_5_Figdg_HTML.png)
以下代码定义了一个自定义访问器，其行为就像一个原生的 `DataFrame` 方法。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdh_HTML.png](img/463775_1_En_5_Figdh_HTML.png)
现在，有了这个设置，我们可以使用以自定义命名空间为前缀的新方法，如下所示，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdi_HTML.png](img/463775_1_En_5_Figdi_HTML.png)

重要的是，除了 `custom`，你可以使用任何你想要的词。你只需在装饰器中指定它即可。类似的 `register_series_accessor` 对 `Series` 对象执行相同操作，而 `register_index_accessor` 则用于 `Index` 对象。^(¹⁰)

## 5.15 滚动与填充操作

由于 Pandas 在量化金融领域的渊源，许多滚动时间序列计算都很容易实现。让我们加载一些股票价格数据。
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdj_HTML.png](img/463775_1_En_5_Figdj_HTML.png)
我们可以计算后三个元素的平均值，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdk_HTML.png](img/463775_1_En_5_Figdk_HTML.png)
请注意，我们只在完全填充的后向窗口中获得有效输出。窗口端点是否用于计算由 `closed` 关键字参数决定。除了默认的矩形窗口，还有其他窗口可用，例如 Blackman 和 Hamming。`df.rolling( )` 函数生成一个 `Rolling` 对象，具有 `apply`、`aggregate` 等方法。与滚动类似，指数加权窗口计算可以通过 `ewm( )` 方法完成，
![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdl_HTML.png](img/463775_1_En_5_Figdl_HTML.png)

我们仅仅触及了 Pandas 能力的皮毛，并且完全忽略了其管理日期和时间的强大功能。还有更多内容需要学习，Pandas 主站上的在线文档和教程是深入学习的绝佳资源。


# 6. 数据可视化

José Unpingco^(1  )(1)美国加利福尼亚州圣地亚哥，加州大学关键词 BokehAltairHoloviewsPlotlySeabornMatplotlib

以下章节讨论使用关键 Python 模块进行数据可视化，但在我们开始之前，掌握数据可视化的特定原则很重要，因为这些模块可以处理绘图的 *方式*，但无法决定 *内容*。

在构建数据可视化之前，最重要的是设身处地为观众着想。这部分很容易出错，因为你（作为作者）通常比观众拥有更丰富的视觉词汇，并且结合你对数据的熟悉程度，使你容易从观众的角度忽略许多困惑点。

更糟糕的是，人类感知主要是想象的产物，旨在补偿我们物理视觉硬件的局限性。这意味着不仅美在观察者的眼中，你的数据可视化也是如此！优秀的数据科学力求传达客观事实，但我们对视觉的情感反应是前认知的，这意味着我们在有意识地意识到之前就已经对呈现做出了反应。观众事后会为他们对呈现的最初情感印象进行辩解，而不是认真地得出合理的结论。因此，可视化作者必须时刻警惕此类问题。

我们在这里讨论的没有任何内容是 *新的*，定量信息的视觉呈现是一个成熟的领域，值得单独研究。至少，你应该熟悉数据图形的感知属性，将其视为沟通准确性的层级。最顶层（即最准确）是使用位置来表示数据（即散点图），因为我们人类的视觉认知非常擅长在远处识别点的集群。因此，只要可能，就努力使用位置来传达你视觉中最重要的方面。其次是长度（即条形图），因为我们可以轻松区分长度的差异，前提是图形中的其他一切都对齐。长度之后是角度，这解释了为什么飞机驾驶舱中的仪表都指向同一方向，使飞行员能够通过指针的角度偏转立即检测到仪表异常。接下来是面积，然后是体积，然后是密度。我们很难判断两个圆是否具有相同的面积，除非其中一个明显大于另一个。体积是最差的，因为它受形状影响很大。如果你曾经尝试将一壶水倒入方形平底锅，你就知道这有多难判断。颜色也很困难，因为颜色带有强烈的情感包袱，可能会分散注意力，尽管存在色盲问题。

因此，协议是弄清楚数据可视化的主要信息是什么，然后尽可能使用图形层级通过位置来编码该信息。次要信息则被降级到层级中更靠后的项目，如角度或颜色。然后，从可视化中移除所有不有助于传达你信息的内容，包括默认颜色、线条、轴、文本或任何其他妨碍的东西。请记住，Python 可视化模块有其自己的默认设置，这可能不利于你 *特定* 的预期信息。

## 6.1 Matplotlib



Matplotlib 是 Python 中用于科学绘图的主要可视化工具。像所有伟大的开源项目一样，它最初是为了满足个人需求而诞生的。在 Matplotlib 诞生之初，John Hunter 主要使用 Matlab 进行科学可视化，但当他开始使用 Python 整合来自不同来源的数据时，他意识到需要一个 Python 的可视化解决方案，于是他编写了 Matplotlib 的初始版本。从那时起，Matplotlib 已经取代了其他用于二维科学可视化的竞争方法，如今它是一个维护非常活跃的项目，即使在 John Hunter 于 2012 年不幸去世之后也是如此。此外，像 seaborn 这样的其他项目也利用 Matplotlib 的基本元素进行专门的绘图。通过这种方式，Matplotlib 已经渗透到科学 Python 社区的可视化基础设施中。Matplotlib 的关键且持久的优势在于其完整性——几乎任何你能想到的二维科学图表，都可以使用 Matplotlib 以完全出版级的质量生成，正如 *John Hunter 绘图卓越奖* 所展示的那样。

Matplotlib 有两个主要的概念组成部分：画布和艺术家。画布可以被视为可视化的目标，而艺术家则在画布上*绘制*。要在 Matplotlib 中创建画布，你可以使用下面所示的 `plt.figure` 函数。然后，`plt.plot` 函数将 `Line2D` 艺术家放置到画布上，绘制出图 6.1，并作为 Python 列表中的输出返回。稍后，我们将操作这些返回的艺术家。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig1_HTML.png](img/463775_1_En_6_Fig1_HTML.png)

图 6.1

基本的 Matplotlib 绘图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figa_HTML.png](img/463775_1_En_6_Figa_HTML.png)

请注意，如果你在普通的 Python 解释器中执行上述代码，程序将在最后一行冻结（或*阻塞*）。这是因为 Matplotlib 正忙于渲染 GUI 窗口，这是生成图形的最终目标。`plt.show` 函数触发艺术家在画布上进行渲染。之所以将其放在最后，是为了让艺术家能够一次性集合起来进行渲染。

虽然使用这些函数是使用 Matplotlib 的传统方式，但面向对象的接口更加有条理和紧凑。以下使用面向对象风格重新实现了上述内容：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figb_HTML.png](img/463775_1_En_6_Figb_HTML.png)

请注意，关键步骤是使用 `subplots` 函数生成图形窗口和坐标轴的对象。然后，绘图命令就附加到相应的 `ax` 对象上。这使得跟踪叠加在同一 `ax` 上的多个可视化变得更加容易。

### 6.1.1 设置默认值

你可以使用 `rcParams` 字典设置绘图的默认值

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figc_HTML.png](img/463775_1_En_6_Figc_HTML.png)

或者，你也可以使用关键字参数逐条设置线宽，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figd_HTML.png](img/463775_1_En_6_Figd_HTML.png)

### 6.1.2 图例

图例用于标识图中的线条（见图 6.2），`loc` 表示图例的位置。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig2_HTML.png](img/463775_1_En_6_Fig2_HTML.png)

图 6.2

同一坐标轴上的多条线及图例

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fige_HTML.png](img/463775_1_En_6_Fige_HTML.png)

### 6.1.3 子图

同一个 `subplots` 函数允许多个子图（见图 6.3），每个坐标轴像 Numpy 数组一样被索引，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig3_HTML.png](img/463775_1_En_6_Fig3_HTML.png)

图 6.3

同一图形中的多个子图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figf_HTML.png](img/463775_1_En_6_Figf_HTML.png)

### 6.1.4 脊柱

包含绘图的矩形有四个所谓的*脊柱*。这些由 `spines` 对象管理。在下面的示例中，请注意 `axs` 包含一个可切片的独立坐标轴对象数组（见图 6.4）。左上角的子图对应于 `axs[0,0]`。对于这个子图，右侧的脊柱通过将其颜色设置为 'none' 而变得不可见。请注意，对于 Matplotlib，字符串 'none' 的处理方式与通常的 Python `None` 不同。底部的脊柱使用 `set_position` 移动到中心，刻度的位置使用 `set_ticks_position` 分配。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig4_HTML.png](img/463775_1_En_6_Fig4_HTML.png)

图 6.4

脊柱指的是框架边缘，可以在图形内移动

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figg_HTML.png](img/463775_1_En_6_Figg_HTML.png)

左下角的下一个子图 `axes[1,0]` 将底部脊柱移动到数据的 '零' 位置。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figh_HTML.png](img/463775_1_En_6_Figh_HTML.png)

右上角的下一个子图 `axes[0,1]` 将底部脊柱移动到坐标轴坐标系的 0.1 位置，左侧脊柱位于坐标轴坐标系的 0.6 位置（稍后会详细介绍坐标系）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figi_HTML.png](img/463775_1_En_6_Figi_HTML.png)

### 6.1.5 共享坐标轴

`subplots` 函数还允许使用 `sharex` 和 `sharey` 在绘图之间共享单个坐标轴（见图 6.5），这对于对齐时间序列图特别有用。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig5_HTML.png](img/463775_1_En_6_Fig5_HTML.png)

图 6.5

多个子图可以共享单个 *x* 轴

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figj_HTML.png](img/463775_1_En_6_Figj_HTML.png)

### 6.1.6 三维曲面

Matplotlib 主要是一个二维绘图包，但它具有一些有限的三维功能，主要基于投影机制。其主要机制位于 `mplot3d` 子模块中。以下代码绘制了图 6.6。`Axes3D` 对象具有用于绘制三维图形的 `plot_surface` 方法，而 `cm` 模块则包含颜色映射。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig6_HTML.png](img/463775_1_En_6_Fig6_HTML.png)

图 6.6

三维曲面图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figk_HTML.png](img/463775_1_En_6_Figk_HTML.png)

### 6.1.7 使用图块基本元素

你可以使用 `matplotlib.patches` 模块中可用的基本元素来绘制圆形、多边形等（见图 6.7）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig7_HTML.png](img/463775_1_En_6_Fig7_HTML.png)

图 6.7

Matplotlib *图块* 将图形基本元素绘制到画布上

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figl_HTML.png](img/463775_1_En_6_Figl_HTML.png)

你也可以使用交叉阴影线代替颜色（见图 6.8）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig8_HTML.png](img/463775_1_En_6_Fig8_HTML.png)

图 6.8

使用交叉阴影线代替颜色

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figm_HTML.png](img/463775_1_En_6_Figm_HTML.png)

### 6.1.8 三维中的图块



你也可以向三维坐标轴添加补丁。三维坐标轴是通过传递`subplot_kw`关键字参数为`{'projection':'3d'}`字典来创建的。`Circle`补丁以通常的方式创建，然后添加到此坐标轴。`art3d`模块中的`pathpatch_2d_to_3d`方法将每个补丁的观察者视角沿指定方向改变。这就是产生三维效果的原因（见图 6.9）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig9_HTML.png](img/463775_1_En_6_Fig9_HTML.png)

图 6.9

Matplotlib 补丁图元也可以在三维中绘制

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fign_HTML.png](img/463775_1_En_6_Fign_HTML.png)

二维图形也可以堆叠在三维中（见图 6.10）。使用`get_paths`提取各个封闭多边形的路径，然后用于创建`PathPatch`对象并添加到坐标轴。与之前一样，最后一步是使用`pathpatch_2d_to_3d`设置每个补丁的透视视图。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig10_HTML.png](img/463775_1_En_6_Fig10_HTML.png)

图 6.10

自定义补丁图元可以从其他 Matplotlib 渲染中创建

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figo_HTML.png](img/463775_1_En_6_Figo_HTML.png)

### 6.1.9 使用变换

Matplotlib 一个未被充分重视的优势是它在创建数据可视化时如何管理多个坐标系。这些坐标系提供了数据与渲染可视化空间之间的比例映射。数据坐标系是数据点的坐标系，而显示坐标系是显示图形的系统。`ax.transData`方法将数据坐标（5, 5）转换为显示坐标系中的坐标（见图 6.11）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig11_HTML.png](img/463775_1_En_6_Fig11_HTML.png)

图 6.11

不同坐标系中的图形元素出现在同一图形上

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figp_HTML.png](img/463775_1_En_6_Figp_HTML.png)

如果我们使用`figsize`关键字参数创建不同大小的坐标轴，那么`transData`方法会为每个坐标轴返回不同的坐标，即使它们指的是数据坐标中的同一点。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figq_HTML.png](img/463775_1_En_6_Figq_HTML.png)

此外，如果你在 GUI 窗口中绘制此图（而不是在 Jupyter notebook 中）并使用鼠标调整图形大小，然后再次执行此操作，你也会根据窗口调整大小的方式得到不同的坐标。实际上，你很少在显示坐标中工作。你可以使用`ax.transData.inverted( ) .transform`返回到数据坐标。

坐标轴坐标系是包含坐标轴的单位框。`transAxes`方法映射到此坐标系。例如，见图 6.12，其中`transAxes`方法用于`transform`关键字参数，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig12_HTML.png](img/463775_1_En_6_Fig12_HTML.png)

图 6.12

使用坐标轴坐标系，元素可以固定在图形中的位置，而与数据坐标无关

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figr_HTML.png](img/463775_1_En_6_Figr_HTML.png)

这对于无论数据如何都能一致地注释图形非常有用。你可以将其与补丁结合使用，在图形中创建数据坐标和坐标轴坐标项目的混合，如图 6.13 所示，来自以下代码：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig13_HTML.png](img/463775_1_En_6_Fig13_HTML.png)

图 6.13

Matplotlib 补丁图元可用于不同的坐标系

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figs_HTML.png](img/463775_1_En_6_Figs_HTML.png)

### 6.1.10 用文本注释图形

Matplotlib 实现了一个统一的文本类，这意味着你可以以相同的方式操作文本，无论它出现在可视化中的何处。使用`ax.text`添加文本非常简单（见图 6.14）：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig14_HTML.png](img/463775_1_En_6_Fig14_HTML.png)

图 6.14

可以在图形中添加文本

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figt_HTML.png](img/463775_1_En_6_Figt_HTML.png)

我们也可以使用边界框来包围文本，如图 6.15 所示，通过使用`bbox`关键字参数，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig15_HTML.png](img/463775_1_En_6_Fig15_HTML.png)

图 6.15

可以为文本添加边界框

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figu_HTML.png](img/463775_1_En_6_Figu_HTML.png)

### 6.1.11 用箭头注释图形

可以使用`ax.annotate`用箭头注释图形，如下所示（图 6.16）：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig16_HTML.png](img/463775_1_En_6_Fig16_HTML.png)

图 6.16

箭头引起对图形上点的注意

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figv_HTML.png](img/463775_1_En_6_Figv_HTML.png)

我们也可以使用`textcoords`系统指定文本坐标，正如我们之前讨论的（见图 6.17），其中坐标系由字符串`’axes fraction’`指定，而不是使用`ax.transAxes`。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig17_HTML.png](img/463775_1_En_6_Fig17_HTML.png)

图 6.17

箭头的表示可以精心细化

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figw_HTML.png](img/463775_1_En_6_Figw_HTML.png)

有时，你只想要箭头而*不*想要文本，如图 6.18 所示，其中`xytext`坐标是箭头的尾部，`connectionstyle`指定弧线的曲线。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig18_HTML.png](img/463775_1_En_6_Fig18_HTML.png)

图 6.18

没有文本的箭头

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figx_HTML.png](img/463775_1_En_6_Figx_HTML.png)

由于箭头对于指向图形元素或表示复杂的矢量场（例如，风速和风向）很重要，Matplotlib 提供了许多自定义选项。

### 6.1.12 嵌入可缩放和不可缩放的子图

嵌入的子图可以缩放，也可以不随其余绘制数据缩放。图 6.19 中的以下嵌入圆圈即使通过`AnchoredDrawingArea`在同一图形中绘制其他数据也不会改变。请注意，当艺术家添加到锚定绘图区域时，它们的尺寸是以像素为单位的坐标，即使为艺术家设置了`transform`关键字参数。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig19_HTML.png](img/463775_1_En_6_Fig19_HTML.png)

图 6.19

嵌入的子图可以独立于同一图形中的缩放数据



![../images/463775_1_En_6_Chapter/463775_1_En_6_Figy_HTML.png](img/463775_1_En_6_Figy_HTML.png) 这与 `AnchoredAuxTransformBox` 不同，后者将便于在图 6.20 中使用数据坐标进行缩放，其中嵌入的椭圆会随 `ax` 缩放，![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig20_HTML.png](img/463775_1_En_6_Fig20_HTML.png)

图 6.20

与图 6.19 相反，此子图*会*随本图中其他数据图形的缩放而改变

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figz_HTML.png](img/463775_1_En_6_Figz_HTML.png)

向此图添加绘图*会*使圆圈保持不变。

### 6.1.13 动画

Matplotlib 提供了灵活的动画功能，可利用所有其他图形图元。创建动画的一种方法是在可迭代对象中生成一系列图形元素，然后对其进行动画处理（参见图 6.21）。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig21_HTML.png](img/463775_1_En_6_Fig21_HTML.png)

图 6.21

Matplotlib 动画利用其他图形图元

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaa_HTML.png](img/463775_1_En_6_Figaa_HTML.png) 这对于相对较少的帧数效果很好，但你也可以动态地即时创建帧（参见图 6.22）：![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig22_HTML.png](img/463775_1_En_6_Fig22_HTML.png)

图 6.22

动画可以通过函数动态生成

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figab_HTML.png](img/463775_1_En_6_Figab_HTML.png) 要在 Jupyter notebook 中播放这些动画，你必须使用 `to_jshtml` 将它们转换为相应的 JavaScript 动画。例如，在一个单元格中，执行以下操作（参见图 6.23）：![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig23_HTML.png](img/463775_1_En_6_Fig23_HTML.png)

图 6.23

Jupyter notebook 中的动画可以使用 `to_jshtml` 在浏览器中播放

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figac_HTML.png](img/463775_1_En_6_Figac_HTML.png) 并在下一个单元格中，执行以下操作：![../images/463775_1_En_6_Chapter/463775_1_En_6_Figad_HTML.png](img/463775_1_En_6_Figad_HTML.png)

### 6.1.14 直接使用路径

通过使用路径，可以在 Matplotlib 中进行更底层的绘图访问，你可以将其视为编程一个在画布上绘制的笔。例如，图形补丁由路径构成。路径具有顶点和相应的绘制命令。例如，对于图 6.24，这会在两点之间绘制一条线 ![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig24_HTML.png](img/463775_1_En_6_Fig24_HTML.png)

图 6.24

路径使用特定的笔式指令在画布上绘制

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figae_HTML.png](img/463775_1_En_6_Figae_HTML.png) 路径也可以使用二次和三次贝塞尔曲线来连接点，如图 6.25 所示，![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig25_HTML.png](img/463775_1_En_6_Fig25_HTML.png)

图 6.25

路径可以包含贝塞尔曲线

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaf_HTML.png](img/463775_1_En_6_Figaf_HTML.png) 箭头和绘图可以组合成一个图形，以显示曲线上点的方向导数（参见图 6.26），![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig26_HTML.png](img/463775_1_En_6_Fig26_HTML.png)

图 6.26

与曲线相切的箭头

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figag_HTML.png](img/463775_1_En_6_Figag_HTML.png)

### 6.1.15 使用滑块与绘图交互

Matplotlib GUI 小部件（Qt 或其他后端）可以具有回调函数来响应键盘或鼠标移动。这使得在 GUI 窗口中添加基本的交互式绘图变得容易。这些功能也可以在 Jupyter notebook 中通过 `matplotlib.widgets` 使用。小部件使用 `on_changed` 或 `on_clicked` 附加到回调更新函数，对特定小部件的更改会触发回调（参见图 6.27），其中 `Slider`、`RadioButtons` 和 `Button` 小部件已附加到回调。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig27_HTML.png](img/463775_1_En_6_Fig27_HTML.png)

图 6.27

交互式小部件可以附加到 Matplotlib GUI 后端

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figah_HTML.png](img/463775_1_En_6_Figah_HTML.png)

### 6.1.16 颜色映射

Matplotlib 提供了许多有用的颜色映射。`imshow` 函数接受一个输入数组，并使用与每个条目值对应的颜色绘制该数组中的单元格（参见图 6.28）。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig28_HTML.png](img/463775_1_En_6_Fig28_HTML.png)

图 6.28

Matplotlib `imshow` 将矩阵元素显示为颜色

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figai_HTML.png](img/463775_1_En_6_Figai_HTML.png) Matplotlib 颜色组织在 `matplotlib.colors` 子模块中，`matplotlib.pylab.cm` 模块在一个接口中提供了颜色映射。对于 `cm` 中的每个命名颜色映射，都有一个反转的颜色映射。例如，`cm.Blues` 和 `cm.Blues_r`。我们可以像图 6.28 中那样使用 `imshow` 的 `cmap` 关键字参数来创建图 6.29。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig29_HTML.png](img/463775_1_En_6_Fig29_HTML.png)

图 6.29

与图 6.28 相同，但使用了 `cm.Blues` 颜色映射

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaj_HTML.png](img/463775_1_En_6_Figaj_HTML.png)

因为颜色对视觉理解数据有很强的感知影响，Matplotlib 的颜色映射按循环、顺序、发散或定性组织，每种都针对特定类型的数值、分类或名义数据量身定制。

### 6.1.17 使用 `setp` 和 `getp` 进行底层控制

由于 Matplotlib 元素众多且对应的属性也很多，`getp` 和 `setp` 函数使得发现和更改任何特定元素的属性变得更加容易（参见图 6.30）。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig30_HTML.png](img/463775_1_En_6_Fig30_HTML.png)

图 6.30

可以使用 `getp` 和 `setp` 发现和更改 Matplotlib 元素的属性

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figak_HTML.png](img/463775_1_En_6_Figak_HTML.png)

### 6.1.18 与 Matplotlib 图形交互

Matplotlib 提供了几种底层回调机制，以扩展使用 Qt 或其他 GUI 后端对图形窗口的交互式使用。这些功能通过 `ipympl` 模块和 `%matplotlib widget` 单元格魔法在 Jupyter notebook 中工作。

### 6.1.19 键盘事件



Matplotlib 的图形用户界面（GUI）图形窗口能够在获得焦点时监听并响应键盘事件（即按键输入）。`mpl_connect` 和 `mpl_disconnect` 函数将监听器附加到 GUI 窗口中的事件上，并在检测到变化时触发相应的回调。请注意使用 `sys.stdout.flush()` 来刷新标准输出。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figal_HTML.png](img/463775_1_En_6_Figal_HTML.png)

现在，你应该能够在图形窗口中按键，并在终端中看到一些输出。我们可以通过引用图形窗口中的艺术家（artists）来使回调与它们交互，如下例所示：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figam_HTML.png](img/463775_1_En_6_Figam_HTML.png)

你也可以通过添加另一个回调来使用相同的技术增加标记大小，如下例所示：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figan_HTML.png](img/463775_1_En_6_Figan_HTML.png)

你还可以使用修饰键，如 `alt`、`ctrl`、`shift`。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figao_HTML.png](img/463775_1_En_6_Figao_HTML.png)

现在，你可以在按键中使用给定的数字、字母和修饰键来修改嵌入的线条。请注意，如果你想捕获多个字母或处理键盘噪声，还有一个 `on_key_press_release` 事件。

### 6.1.20 鼠标事件

你也可以使用类似的机制来捕获图形窗口中的鼠标移动和点击。这些事件可以响应图形/数据坐标以及被按下按钮（即左/中/右键）的整数 ID。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figap_HTML.png](img/463775_1_En_6_Figap_HTML.png)

这是另一个版本，它在每个点击点处放置点。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaq_HTML.png](img/463775_1_En_6_Figaq_HTML.png)

除了点击，你还可以将鼠标悬停在画布上的一个艺术家上并点击它来访问该艺术家。这被称为拾取事件（pick event）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figar_HTML.png](img/463775_1_En_6_Figar_HTML.png)

通过点击图中的圆圈，你可以随机更改它们对应的颜色。请注意，你必须在实例化艺术家时设置 `picker=True` 关键字参数。你也可以使用 `help(plt.connect)` 来了解其他事件。

## 6.2 Seaborn

Seaborn 便于创建专业图表，使你可以快速轻松地从视觉上评估数据的统计方面。因为 Seaborn 是建立在 Matplotlib 之上的，所以它可以输出 Matplotlib 支持的任何格式。Seaborn 编写得非常出色，拥有极佳的文档和易于阅读的源代码。我们可以像往常一样导入 Seaborn，同时注意我们也想加载传统的 Matplotlib `plt` 接口。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figas_HTML.png](img/463775_1_En_6_Figas_HTML.png)

Seaborn 附带了许多有趣的数据集，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figat_HTML.png](img/463775_1_En_6_Figat_HTML.png)

我们可以使用 `sns.relplot()` 轻松地研究变量对之间的关系，如图 6.31 所示，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig31_HTML.png](img/463775_1_En_6_Fig31_HTML.png)

**图 6.31**

小费数据集的散点图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figau_HTML.png](img/463775_1_En_6_Figau_HTML.png)

虽然我们可以很容易地在纯 Matplotlib 中使用 `scatter` 重新创建这个图，但 Seaborn 的做法是传入 Pandas 数据框 `tips`，并使用 `x` 和 `y` 关键字参数引用要绘制的列。然后，可以将其他数据框列分配给渲染中的其他图形*角色*，从而允许将多层图形概念叠加到单个图形上。此外，背景和边框在风格上与 Matplotlib 默认值不同。重要的是，返回的对象是一个 `seaborn.axisgrid.FacetGrid` 实例，因此如果我们想获取原生的 Matplotlib 元素，我们必须从 `FacetGrid` 中提取它们作为属性，例如 `fig` 和 `ax`。

通过将 `hue` 角色分配给数据框的 `smoker` 列，生成的图与之前相同，只是各个圆圈根据数据框的 `smoker` 分类列着色，如图 6.32 所示，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig32_HTML.png](img/463775_1_En_6_Fig32_HTML.png)

**图 6.32**

使用分类列 `smoker` 为各个数据点着色

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figav_HTML.png](img/463775_1_En_6_Figav_HTML.png)

我们不是为每个 `smoker` 类别更改颜色，而是可以将 `smoker` 列分配给 `style` 角色，这会更改图 6.33 中标记的形状，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig33_HTML.png](img/463775_1_En_6_Fig33_HTML.png)

**图 6.33**

可以使用不同的标记代替颜色，与分类 `smoker` 列对应

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaw_HTML.png](img/463775_1_En_6_Figaw_HTML.png)

你也可以通过指定 `markers` 关键字参数，为 `smoker` 列的两个分类值中的每一个指定任何有效的 Matplotlib 标记类型，如图 6.34 所示，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig34_HTML.png](img/463775_1_En_6_Fig34_HTML.png)

**图 6.34**

可以使用分类 `smoker` 列为各个数据点指定自定义标记

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figax_HTML.png](img/463775_1_En_6_Figax_HTML.png)

输入数据框的 `size` 列可用于缩放图 6.35 中的每个标记，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig35_HTML.png](img/463775_1_En_6_Fig35_HTML.png)

**图 6.35**

`tips` 数据集中的 `size` 分类列可以缩放各个点

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figay_HTML.png](img/463775_1_En_6_Figay_HTML.png)

这是离散的，因为该列在数据框中具有唯一值，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaz_HTML.png](img/463775_1_En_6_Figaz_HTML.png)

这些大小可以在 `sizes` 关键字参数指定的范围内缩放，例如 `sizes=(5, 10)`。请注意，如果为 `size` 关键字参数提供像 `total_bill` 这样的连续数值列，它会自动对该列进行分箱，而不是允许连续范围的标记大小。每个点的透明度值由 `alpha` 关键字参数指定，该参数传递给 Matplotlib 进行渲染。这意味着 Seaborn 不会使用它来过滤传递给 Matplotlib `scatter` 的选项，如图 6.36 所示。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig36_HTML.png](img/463775_1_En_6_Fig36_HTML.png)

**图 6.36**

Seaborn 未使用的选项（如透明度，即 `alpha` 值）可以作为关键字参数传递给 Matplotlib 渲染器

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figba_HTML.png](img/463775_1_En_6_Figba_HTML.png)



此外，由于 Seaborn 会处理 `size` 关键字参数，因此无法将散点大小关键字参数直接传递给最终的 Matplotlib 渲染。因此，权衡之处在于，Seaborn 会对生成图形的外观进行特定的编辑性更改，这些更改可能很难在 Seaborn 语义之外进行调整。散点图是 `relplot()` 的默认类型，但也可以使用 `kind='line'` 关键字参数改用折线图。

### 6.2.1 自动聚合

如果一个数据集具有多个具有不同 y 值的 x 值，那么 Seaborn 将聚合这些值以生成包含结果线的包络线。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbb_HTML.png](img/463775_1_En_6_Figbb_HTML.png)

每个时间点值都有五十六个信号值，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbc_HTML.png](img/463775_1_En_6_Figbc_HTML.png)

以下是 `timepoint=0` 组的一些统计数据，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbd_HTML.png](img/463775_1_En_6_Figbd_HTML.png)

由于这种多重性，Seaborn 将绘制每个点的均值，如图所示，使用 `marker='o'`，并在上方和下方显示置信区间，指定均值估计的 95% 置信区间，如图 6.37 所示，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig37_HTML.png](img/463775_1_En_6_Fig37_HTML.png)

图 6.37

包含多个具有不同 *y* 值的 *x* 值的数据可以通过自举估计置信区间进行自动聚合

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbe_HTML.png](img/463775_1_En_6_Figbe_HTML.png)

缺点是估计是使用自举法计算的，对于大型数据集可能很慢，可以使用 `ci=None` 关键字参数关闭，或者替换为 `ci='sd'`，后者将使用更容易计算的标准差。`estimator=None` 关键字参数将完全停止此操作。与 `kind='scatter'` 一样，可以利用额外的 dataframe 列来区分生成的图形。以下使用 `hue='event'` 为 `fmri.event` 的每个类别绘制不同的折线图，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbf_HTML.png](img/463775_1_En_6_Figbf_HTML.png)

现在，我们为每个 `fmri.event` 类别绘制了不同的折线图，如图 6.38 所示，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig38_HTML.png](img/463775_1_En_6_Fig38_HTML.png)

图 6.38

分类事件列可以为每个数据集着以不同的颜色

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbg_HTML.png](img/463775_1_En_6_Figbg_HTML.png)

如果色调列是数值型而非分类型，则颜色将在连续区间上缩放。考虑以下数据集和相应的图 6.39：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig39_HTML.png](img/463775_1_En_6_Fig39_HTML.png)

图 6.39

当列是数值型而非分类型时，颜色可以沿连续范围缩放

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbh_HTML.png](img/463775_1_En_6_Figbh_HTML.png)

有两种不同的线型，因为 `choice` 列中有两个不同的唯一值。线条根据数值型 `coherence` 列着色。Seaborn 在调色板方面特别强大。以下生成一个跨越 `n_colors` 的颜色映射：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbi_HTML.png](img/463775_1_En_6_Figbi_HTML.png)

然后，重新绘制图 6.40 中的相同图表，使得单独着色的线条更加明显，特别是使用稍粗的线宽时，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig40_HTML.png](img/463775_1_En_6_Fig40_HTML.png)

图 6.40

与图 6.39 相同，但颜色不同

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbj_HTML.png](img/463775_1_En_6_Figbj_HTML.png)

### 6.2.2 多个绘图

因为 `relplot` 返回一个 `FacetGrid` 对象，所以通过指定 `row` 和 `col` 关键字参数可以轻松创建多个子图。以下图 6.41 将两个子图并排堆叠在两列中，因为 dataframe 中的 `time` 列有两个唯一值。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig41_HTML.png](img/463775_1_En_6_Fig41_HTML.png)

图 6.41

Matplotlib 子图在 Seaborn 中称为 *facets*

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbk_HTML.png](img/463775_1_En_6_Figbk_HTML.png)

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbl_HTML.png](img/463775_1_En_6_Figbl_HTML.png)

可以沿多个行和列生成多个网格化绘图。`col_wrap` 关键字参数防止以下图 6.42 填充非常宽的图形，而是将每个子图放入单独的行中，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig42_HTML.png](img/463775_1_En_6_Fig42_HTML.png)

图 6.42

Facets 支持复杂的平铺

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbm_HTML.png](img/463775_1_En_6_Figbm_HTML.png)

### 6.2.3 分布图

可视化数据分布对于任何统计分析以及诊断机器学习模型的问题都至关重要。Seaborn 在提供深思熟虑的数据分布可视化选项方面特别强大。最简单的单变量数据分布可视化技术是直方图，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbn_HTML.png](img/463775_1_En_6_Figbn_HTML.png)

Seaborn 的 `displot` 在图 6.43 中绘制了一个快速直方图，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig43_HTML.png](img/463775_1_En_6_Fig43_HTML.png)

图 6.43

Seaborn 支持直方图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbo_HTML.png](img/463775_1_En_6_Figbo_HTML.png)

直方图中分箱的宽度可以通过 `binwidth` 关键字参数选择，分箱的数量可以通过 `bins` 关键字参数选择。对于具有少量不同值的分类数据，`bins` 可以选择为不同值的序列，如 `bins=[1,3,5,8]`。或者，Seaborn 可以使用 `discrete=True` 关键字参数自动处理此问题。

其他列可用于创建重叠的半透明直方图，如下图 6.44 所示：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig44_HTML.png](img/463775_1_En_6_Fig44_HTML.png)

图 6.44

可以使用颜色和透明度叠加多个直方图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbp_HTML.png](img/463775_1_En_6_Figbp_HTML.png)

Seaborn 智能地选择分箱以匹配每个相应的直方图，这在使用 Matplotlib 的默认 `hist()` 函数时很难做到。

有时直方图的垂直线可能会分散注意力。可以在图 6.45 中使用 `element='step'` 关键字参数移除这些线，

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig45_HTML.png](img/463775_1_En_6_Fig45_HTML.png)

图 6.45

与图 6.44 相同，但没有分散注意力的垂直线



![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbq_HTML.png](img/463775_1_En_6_Figbq_HTML.png)除了使用透明度进行分层外，直方图也可以相互堆叠（见图 6.46），但这在直方图数量较多且存在少数*主导性*直方图时可能难以协调，因为这些主导直方图可能会压倒或遮蔽其他直方图。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig46_HTML.png](img/463775_1_En_6_Fig46_HTML.png)

图 6.46

多个直方图可以堆叠显示

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbr_HTML.png](img/463775_1_En_6_Figbr_HTML.png)

或者，如果直方图数量较少，可以通过使用`multiple='dodge'`关键字参数将条形图缩窄到足以并排放置。要使直方图用作合法概率密度函数的估计，必须对其进行适当的缩放，这可以通过`stat='probability'`关键字参数来实现。

直方图使用矩形函数近似单变量概率密度函数，但可以通过使用`kind`关键字参数，利用高斯函数创建更平滑的核密度估计（KDE），从而得到图 6.47 中相同概率密度函数的估计。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig47_HTML.png](img/463775_1_En_6_Fig47_HTML.png)

图 6.47

Seaborn 也支持核密度估计（KDE）

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbs_HTML.png](img/463775_1_En_6_Figbs_HTML.png)

生成图的平滑度由 KDE 带宽参数决定，该参数可通过`bw_adjust`关键字参数进行调整。请记住，尽管平滑度在视觉上可能令人愉悦，但它可能会错误地表示数据中的不连续性，或抑制数据中可能重要的特征。

除了单变量概率密度函数，Seaborn 还为双变量概率密度函数提供了强大的可视化工具（见图 6.48）。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig48_HTML.png](img/463775_1_En_6_Fig48_HTML.png)

图 6.48

双变量直方图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbt_HTML.png](img/463775_1_En_6_Figbt_HTML.png)图 6.48 显示了二维网格，该网格统计了每个网格中的数据点数量，并使用相应的颜色比例尺表示这些计数。使用`kind='kde'`关键字参数同样适用于双变量分布。如果双变量分布之间没有大量重叠，则可以使用`hue`关键字参数以不同颜色绘制它们（见图 6.49）。可以使用`binwidth`关键字参数为每个坐标维度选择不同的分箱宽度，但需要使用一个元组来定义每个坐标维度的分箱宽度。`cbar`关键字参数绘制相应的颜色比例尺，但当与`hue`关键字参数结合使用时，它会绘制多个颜色比例尺（每个由 hue 编码的类别一个），这使得生成的图 6.49 显得非常拥挤。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig49_HTML.png](img/463775_1_En_6_Fig49_HTML.png)

图 6.49

多个双变量直方图可以使用不同颜色一起绘制

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbu_HTML.png](img/463775_1_En_6_Figbu_HTML.png)绘制双变量分布的边际分布非常有帮助，Seaborn 通过`jointplot`使得这变得容易，如图 6.50 所示。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig50_HTML.png](img/463775_1_En_6_Fig50_HTML.png)

图 6.50

与双变量分布对应的边际分布可以沿水平/垂直轴绘制

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbv_HTML.png](img/463775_1_En_6_Figbv_HTML.png)`jointplot`返回一个`JointGrid`对象，该对象允许使用`plot_marginals()`方法单独绘制边际分布，如图 6.51 所示，![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig51_HTML.png](img/463775_1_En_6_Fig51_HTML.png)

图 6.51

也可以绘制自定义的边际分布

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbw_HTML.png](img/463775_1_En_6_Figbw_HTML.png)

请注意，边际分布现在是 KDE 图而不是箱线图。`plot_marginals()`中未使用的关键字参数会传递给函数参数（在本例中为`sns.kdeplot`的`fill=True`）。除了`jointplot`，Seaborn 还提供了`pairplot`，它将为输入数据框中的所有列对生成一个`jointplot`。

Seaborn 为可视化分类图提供了许多选项。虽然我们主要使用类别来提供不同的颜色或叠加图，但 Seaborn 也提供了专门针对分类数据的可视化。例如，图 6.52 中的抖动图显示了基于星期几的`total_bill`的散点分布。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig52_HTML.png](img/463775_1_En_6_Fig52_HTML.png)

图 6.52

沿分类变量的离散分布

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbx_HTML.png](img/463775_1_En_6_Figbx_HTML.png)

重要的是，各个点在水平方向上随机散布，以避免重叠和遮蔽点。这可以通过使用`jitter=False`关键字参数来关闭。

一个有趣的方法是使用`swarmplot`来避免遮蔽数据，而不是使用抖动，这可以通过在图 6.53 中使用`kind='swarm'`关键字参数来实现，![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig53_HTML.png](img/463775_1_En_6_Fig53_HTML.png)

图 6.53

与图 6.52 相同，但使用*蜂群*图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figby_HTML.png](img/463775_1_En_6_Figby_HTML.png)图 6.53 中延伸的圣诞树状臂的范围取代了因抖动而产生的随机定位。这种图的一个迷人之处在于它产生的聚类效应，这会自动将你的注意力吸引到某些事先难以确定的特征上。例如，图 6.53 似乎显示，男性在周六的`total_bill`大于女性，特别是大约在`total_bill=20`左右。使用 Seaborn 的`displot`，我们可以通过以下代码快速验证这一点，如图 6.54 所示：![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig54_HTML.png](img/463775_1_En_6_Fig54_HTML.png)

图 6.54

直方图显示了蜂群图的细节

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbz_HTML.png](img/463775_1_En_6_Figbz_HTML.png)



Seaborn 图形的颜色、线条和整体呈现方式可以通过 `sns.set_theme()` 在全局层面进行控制，或者通过使用上下文管理器（例如 `with sns.axes_style("white")`）在特定图形层面进行控制。更精细的字体和其他细节控制可以通过 `set()` 函数实现。Seaborn 强烈支持离散数据的颜色序列或连续数据清晰可区分的颜色，正如我们之前通过 `color_palette` 所见。人类感知系统对颜色反应强烈，Seaborn 在管理数据颜色的方法中已经协调了许多常见的陷阱。

## 6.3 Bokeh

基于 Web 的可视化技术与 Python 的结合，为使用现代 Javascript 框架进行基于 Web 的交互式可视化开辟了广泛的可能性。这使得通过现代 Web 浏览器（如 Google Chrome 或 Mozilla Firefox，而非 Internet Explorer！）与用户交互来部署 Python 数据可视化成为可能。Bokeh 是一个开源 Python 模块，它使得开发和部署此类交互式 Web 可视化变得更加容易，因为它提供了可以绕过编写底层 Javascript 的原语。

### 6.3.1 使用 Bokeh 原语

这是一个快速示例，生成图 6.55：
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig55_HTML.png](img/463775_1_En_6_Fig55_HTML.png)

图 6.55

基本的 Bokeh 绘图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figca_HTML.png](img/463775_1_En_6_Figca_HTML.png)

Bokeh 在将图形元素分层放置在画布上的理念与 Matplotlib 相同。因为 Bokeh 可以渲染到多个端点（包括 Jupyter notebooks），我们选择使用 `output_file` 函数将输出端点设置为一个 html 文件。一旦确定，主要步骤是使用 `figure` 函数创建一个图形画布，并提供图形的参数，如 `x_axis_label` 和 `width`。然后，我们在图形对象上使用 `line` 方法添加线条，包括 `line_width` 等线条参数。最后，`show` 函数将 HTML 写入 `output_file` 指定的文件。因此，Bokeh 的关键优势在于它允许在 Python 中准备交互式可视化，同时将必要的 Javascript 渲染到 HTML 输出文件中。

在图形的右侧边距，我们有图形的默认工具。顶部的平移工具可以拖动线条和图形框架。缩放工具就在其下方。这些工具作为 Javascript 函数嵌入在 HTML 中，由浏览器运行。这意味着 Bokeh 同时创建了静态 HTML *和* 嵌入的 Javascript。绘图的数据也同样嵌入在渲染后的 HTML 文档中。与 Matplotlib 类似，Bokeh 提供了对画布上渲染的每个元素的底层控制。同时，这意味着你可以使用工具包中的原语创建强大而引人注目的图形，但代价是需要对图形中的每个元素进行编程。与 Matplotlib 类似，Bokeh 也支持一个包含详细示例图形的画廊^(¹¹)，你可以将其作为自己可视化的起点。

你可以在将图形元素（即字形）添加到画布时指定其各个属性。下一行添加了指定半径的红色圆圈来标记每个数据点（图 6.56）：
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig56_HTML.png](img/463775_1_En_6_Fig56_HTML.png)

图 6.56

为每个数据点定制标记的绘图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcb_HTML.png](img/463775_1_En_6_Figcb_HTML.png)

你也可以在事后通过将单个对象保存为以下形式来添加属性：
![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcc_HTML.png](img/463775_1_En_6_Figcc_HTML.png)

要向图形添加多个字形，请使用图形对象方法（例如 `p.circle()`、`p.line()`、`p.square()`）。主要文档 [[1](https://doi.org/10.1007/978-3-030-68952-0)] 提供了可用原语的全面列表。这只是一个学习可用字形的词汇并为其分配属性的问题。

### 6.3.2 Bokeh 布局

类似于 Matplotlib 中的 `subplots` 函数，Bokeh 有 `row` 和 `column` 函数，用于将单个图形排列在同一画布上。下一个示例使用 `row` 函数将两个图形并排放置（图 6.57）。
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig57_HTML.png](img/463775_1_En_6_Fig57_HTML.png)

图 6.57

Bokeh 行绘图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcd_HTML.png](img/463775_1_En_6_Figcd_HTML.png)

在这个例子中，我们创建了单个图形对象，然后在 `row()` 函数上使用 `show()` 方法来创建两个图形 `f1` 和 `f2` 的并排布局。这可以与 `column` 函数结合使用来创建网格布局，如下所示（图 6.58）：
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig58_HTML.png](img/463775_1_En_6_Fig58_HTML.png)

图 6.58

Bokeh 行-列绘图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figce_HTML.png](img/463775_1_En_6_Figce_HTML.png)

请注意，由于单个图形是分开处理的，它们各自拥有自己的工具集。这可以通过使用 `bokeh.layouts.gridplot` 或更通用的 `bokeh.layouts.layout` 函数来缓解。

### 6.3.3 Bokeh 小部件

交互式小部件允许用户与 Bokeh 可视化进行交互和探索。主站点提供了可用小部件的清单。这些主要基于 Bootstrap JavaScript 库。所有小部件都遵循相同的两步实现模式。第一步是创建小部件，它将被布局在画布上。第二步是创建回调，当用户与小部件交互时将触发该回调。

这里事情变得棘手。考虑到回调指定了基于小部件的某种操作，该操作将在哪里发生？如果输出是由浏览器渲染的 HTML 文件，那么该操作必须通过 Javascript 处理并在浏览器中运行。当该交互由 Python 工作区中的对象驱动或依赖于这些对象时，复杂性就开始了。请记住，在 HTML 文件创建之后，就不再有 Python 了。如果你想使用 Python 进程的回调，你必须使用 `bokeh serve` 来托管该应用程序（图 6.59）。
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig59_HTML.png](img/463775_1_En_6_Fig59_HTML.png)

图 6.59

按钮小部件的 JavaScript 回调

让我们从在静态 HTML 输出中由 Javascript 处理的回调开始，如下所示：
![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcf_HTML.png](img/463775_1_En_6_Figcf_HTML.png)

这里的关键步骤是 `CustomJS` 函数，它接受有效的 Javascript 嵌入字符串并将其打包用于静态 HTML 文件。按钮小部件没有任何参数，因此 `args` 变量只是一个空字典。下一个重要的部分是 `js_on_event` 函数，它指定了事件（即 `ButtonClick`）和分配给处理该事件的回调。现在，当输出 HTML 文件被创建，你在浏览器中渲染页面，然后点击名为 *Hit me!* 的按钮时，你会从浏览器获得一个弹出窗口，其中包含文本 *ouch*。



遵循此结构，我们可以尝试更复杂的内容，如下所示（图 6.60）：
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig60_HTML.png](img/463775_1_En_6_Fig60_HTML.png)

图 6.60

下拉控件的 JavaScript 回调

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcg_HTML.png](img/463775_1_En_6_Figcg_HTML.png)

在此示例中，我们使用 `DropDown` 控件，并用菜单中的项目填充它。元组的第一个元素是将在下拉菜单中显示的字符串，第二个元素是与之关联的 JavaScript 变量。回调与之前的警报相同，只是现在使用了 `cb_obj` 变量。这是在激活时自动传递给 JavaScript 函数的回调对象。在这种情况下，我们通过 `callback` 关键字参数指定了回调，而不是像以前那样依赖事件类型。现在，页面在浏览器中渲染后，如果你点击并下拉菜单中的某个元素，你应该会看到弹出窗口。

以下示例结合了下拉菜单和我们之前创建的折线图。这里唯一的新元素是通过 `args` 关键字参数将线条对象传递给 `CustomJS` 函数。一旦进入 JavaScript 代码，我们就可以根据下拉菜单中通过 `cb_obj.value` 变量选择的值，更改线条图元的嵌入式 `line_color`。这允许我们使用一个控件来控制线条的颜色属性。使用相同的方法，只要我们通过 `args` 关键字参数将它们传递给 `CustomJS` 函数，我们就可以更改其他对象的其他属性（图 6.61）。
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig61_HTML.png](img/463775_1_En_6_Fig61_HTML.png)

图 6.61

Javascript 回调更新线条颜色

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figch_HTML.png](img/463775_1_En_6_Figch_HTML.png)

最后一个示例展示了如何使用浏览器执行的回调来操作线条属性。Bokeh 可以更进一步，通过更改数据本身，然后让嵌入的图形对这些更改做出反应。下一个示例与上一个示例非常相似，只是这里我们使用 `ColumnDataSource` 对象将数据从 Python 传输到浏览器。然后，在嵌入的 Javascript 代码中，我们解包数据，并根据下拉菜单中的操作更改数据数组。关键部分是使用 `source.change.emit()` 函数触发数据更新和绘制（图 6.62）。
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig62_HTML.png](img/463775_1_En_6_Fig62_HTML.png)

图 6.62

Javascript 回调更新图形正弦波频率

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figci_HTML.png](img/463775_1_En_6_Figci_HTML.png)

这种方法的优点是它创建了一个独立的 HTML 文件，不再需要 Python。另一方面，回调可能需要活跃的 Python 计算，而这对于浏览器中的 JavaScript 来说是不可能的。在这种情况下，我们可以使用 bokeh 服务器，如下所示
![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcj_HTML.png](img/46375_1_En_6_Figcj_HTML.png)
它将运行一个小型服务器，并打开一个指向本地页面的网页。该网页包含的内容基本上与上一个示例相同，尽管你可能会注意到页面的响应速度不如上一个示例。这是因为交互必须往返于服务器进程，然后再返回到浏览器，而不是在浏览器本身中更新。`bokeh_ColumnDataSource_server` 的内容如下所示
![../images/463775_1_En_6_Chapter/463775_1_En_6_Figck_HTML.png](img/463775_1_En_6_Figck_HTML.png)

请注意，`Select` 元素取代了 `DropDown` 菜单。`freq_select.on_change('value', cb)` 是下拉选择如何与 Python 服务器进程通信的方式。重要的是，`options` 关键字参数接受一个字符串序列 `['1', '5', '10']`，即使我们必须在回调中将字符串转换回浮点数。
![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcl_HTML.png](img/463775_1_En_6_Figcl_HTML.png)

最后的关键步骤是包含 `curdoc().add_root(column(freq_select, p))`，它创建一个附加到文档的有向列，该列将响应回调。请注意，部署 bokeh 服务器有许多配置选项，包括使用 Tornado 作为后端和运行多个线程（详见主文档）。Bokeh 还与 Jupyter notebook 有许多集成选项。

Bokeh 正在积极开发中，其整体设计和架构经过深思熟虑。通过 Web 浏览器提供的 JavaScript 和 Python 可视化的结合是开源社区中一个增长惊人的主题。Bokeh 代表了这种联合策略的众多实现之一（可以说是最好的）。请继续关注 Bokeh 团队的进一步开发和功能，但请记住，与 Matplotlib 相比，Bokeh 的成熟度较低。

## 6.4 Altair

基于 Web 的科学可视化领域的另一个项目是 Altair，它是一个*声明式*可视化模块。声明式意味着数据元素被赋予一个 Altair 实现的视觉角色；与 Matplotlib 相比，后者必须指定构建的所有细节（即命令式可视化）。Altair 实现了用于可视化的 Vega-Lite JSON 图形语法。这意味着底层渲染图形实际上是通过 Vega 用 JavaScript 实现的。使用 Altair 的最佳方式是通过 Jupyter notebooks，因为创建独立的可视化需要许多额外的步骤，详细信息请参阅主文档网站。使用 Jupyter Notebook 时，你可能需要启用 Altair 渲染器，
![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcm_HTML.png](img/463775_1_En_6_Figcm_HTML.png)

主要的 Altair 对象是 `Chart` 对象。
![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcn_HTML.png](img/463775_1_En_6_Figcn_HTML.png)

重要的是，输入到 `Chart` 的数据应该是 Pandas dataframe、`altair.Data` 对象或引用 CSV 或 JSON 文件的 URL，采用所谓的 *tidy* 格式，这基本上意味着列是变量，dataframe 的行是这些变量的观测值。要创建 Altair 可视化，你必须为数据值选择一个标记（即图元）。执行 `chart.mark_point()` 只会在 Jupyter notebook 中绘制一个圆圈。要绘制图表，你必须为 dataframe 的其他元素指定*通道*，如下所示，对应于图 6.63：
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig63_HTML.png](img/463775_1_En_6_Fig63_HTML.png)

图 6.63

一维 Altair 图表

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figco_HTML.png](img/463775_1_En_6_Figco_HTML.png)

它使用输入 dataframe 的 `Displacement` 列创建一个一维散点图。从概念上讲，编码意味着在数据及其视觉表示之间创建映射。使用此模式，要创建二维 X-Y 图，我们需要为 y 数据指定一个额外的通道，如下所示（见图 6.64）：
![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig64_HTML.png](img/463775_1_En_6_Fig64_HTML.png)

图 6.64

二维 Altair 图表



![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcp_HTML.png](img/463775_1_En_6_Figcp_HTML.png)

这将创建一个加速度与位移的二维图。请注意，图表对象可以访问输入数据框中的列名，因此我们可以通过字符串名称作为 `encode` 方法的关键字参数来访问它们。由于每一行都有一个对应的分类名称，我们可以使用它作为在所创建的 X-Y 图中的颜色维度，使用 `color` 关键字参数，如下图 6.65 所示：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig65_HTML.png](img/463775_1_En_6_Fig65_HTML.png)

图 6.65

每个标记的颜色由输入数据框中的 `Origin` 列决定

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcq_HTML.png](img/463775_1_En_6_Figcq_HTML.png)

使用 Altair 的关键在于认识到它是一个利用 Vega-Lite JavaScript 可视化库的薄层。因此，你可以在 Altair 中构建任何类型的 Vega-Lite 可视化，并将其连接到 Pandas 数据框或其他 Python 构造，而无需自己编写 JavaScript。如果你想更改图形的单个颜色或线宽，那么你必须使用 Vega 编辑器，然后将 Vega-Lite 规范拉回 Altair，这并不困难，但涉及多个步骤。关键在于，这种自定义并不是 Altair 所擅长的。作为一个声明式可视化模块，其理念是将这些细节留给 Altair，而专注于将数据映射到视觉元素。

### 6.4.1 详解 Altair

在 Altair 中控制可视化呈现的各个元素，可以使用一系列 `configure_` 顶层函数来完成，如图 6.66 所示。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig66_HTML.png](img/463775_1_En_6_Fig66_HTML.png)

图 6.66

标题字体系列和大小可以通过 `configure_axis` 设置

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcr_HTML.png](img/463775_1_En_6_Figcr_HTML.png)

请注意，每个轴上标题的 `titleFontSize` 已增加，并且相应的字体系列已更新。我们可以使用 `alt.X( )` 和 `alt.Y( )` 对象来自定义这些标题标签，而不是使用默认的列名，如下图 6.67 所示：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig67_HTML.png](img/463775_1_En_6_Fig67_HTML.png)

图 6.67

使用 `alt.X` 和 `alt.Y`，可以更改每个轴上的标签

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcs_HTML.png](img/463775_1_En_6_Figcs_HTML.png)

请注意，每个标签都带有单位。如果我们想控制垂直轴，可以指定 `configure_axisLeft`，这样只有该轴会受到这些更改的影响。还有 `configure_axisTop`、`configure_axisRight`、`configure_axisX` 和 `configure_axisY`。轴上刻度线的标签通过 `labelFontSize` 和其他相关参数来控制。

柱状图的生成遵循相同的模式，只是使用 `mark_bar`，如下图 6.68 所示：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig68_HTML.png](img/463775_1_En_6_Fig68_HTML.png)

图 6.68

柱状图通过在数据框中命名的 x 和 y 列上使用 `mark_bar` 生成

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figct_HTML.png](img/463775_1_En_6_Figct_HTML.png)

同样，面积图使用 `mark_area` 生成，依此类推。你可以在调用末尾添加 `interactive()` 以使图表可通过鼠标滚轮缩放。图表可以自动保存为 PNG 和 SVG 格式，但这需要额外的浏览器自动化工具或 `altair_saver`。图表也可以保存为 HTML 文件，并包含必要的 JavaScript 嵌入。

### 6.4.2 聚合与转换

Altair 可以对数据框中的数据元素执行某些聚合操作。这省去了你必须将聚合添加到另一个单独的数据框中，然后将其作为输入传递的麻烦（参见图 6.69）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig69_HTML.png](img/463775_1_En_6_Fig69_HTML.png)

图 6.69

诸如求平均值之类的聚合可以通过 Altair 实现

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcu_HTML.png](img/463775_1_En_6_Figcu_HTML.png)

字符串中的文本 `mean` 表示将使用 `Horsepower` 的平均值作为 y 值（参见图 6.69）。后缀 `:T` 表示数据框中的 `Year` 列应被视为 *时间戳*。`mark_point` 函数的参数控制点标记的大小和填充属性。

在之前的图 6.69 中，我们计算了 `Horsepower` 的平均值，但包含了所有车辆产地。如果我们只想包含美国制造的车辆，那么我们可以使用 `transform_filter` 方法，如下图 6.70 所示：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig70_HTML.png](img/463775_1_En_6_Fig70_HTML.png)

图 6.70

过滤器可以与 `transform_filter` 一起用于聚合

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcv_HTML.png](img/463775_1_En_6_Figcv_HTML.png)

过滤器转换确保只有美国车辆被包含在平均值计算中。单词 `datum` 是 Vega-Lite 引用其数据元素的方式。除了表达式，Altair 还提供了谓词对象，可以执行高级过滤操作。例如，使用 `FieldRangePredicate`，我们可以从连续变量中选择一个值范围，如下图 6.71 所示：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig71_HTML.png](img/463775_1_En_6_Fig71_HTML.png)

图 6.71

`alt.FieldRangePredicate` 过滤一个值范围

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcw_HTML.png](img/463775_1_En_6_Figcw_HTML.png)

这意味着在计算中将只考虑 `Horsepower` 值在 75 到 100 之间的数据，以及由此产生的 Altair 图表（图 6.72）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig72_HTML.png](img/463775_1_En_6_Fig72_HTML.png)

图 6.72

轴限制可以使用 `alt.Scale` 调整

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcx_HTML.png](img/463775_1_En_6_Figcx_HTML.png)

请注意，结果图的刻度限制已使用带有 `domain` 关键字的 `alt.Scale` 进行了调整。谓词可以使用逻辑运算符（如 `LogicalNotPredicate` 等）进行组合。

`transform_calculate` 方法允许将基本表达式应用于数据元素。例如，要计算马力的平方，我们可以执行以下操作，如图 6.73 所示：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig73_HTML.png](img/463775_1_En_6_Fig73_HTML.png)

图 6.73

嵌入式计算通过 `transform_calculate` 实现

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcy_HTML.png](img/463775_1_En_6_Figcy_HTML.png)

请注意，结果计算的类型必须使用 `:Q`（表示 *定量*）来指定。



我们也可以使用 `transform_aggregate` 方法，利用前一个 `transform_calculate` 方法得到的 `sqh` 变量来计算平方的均值，如下所示，同时按 `Year` 进行分组，如图 6.74 所示，![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig74_HTML.png](img/463775_1_En_6_Fig74_HTML.png)

图 6.74

在 Altair 可视化中，变换和聚合计算中间项

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcz_HTML.png](img/463775_1_En_6_Figcz_HTML.png)这两个图表可以使用 `+` 运算符进行叠加（图 6.75），![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig75_HTML.png](img/463775_1_En_6_Fig75_HTML.png)

图 6.75

图表可以使用加号运算符进行叠加

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figda_HTML.png](img/463775_1_En_6_Figda_HTML.png)

`transform_*` 系列中还有其他函数，包括 `transform_lookup`、`transform_window` 和 `transform_bin`。主要文档站点有详细说明。

### 6.4.3 交互式 Altair

Altair 具有从 Vega-lite 继承的交互功能。这些功能表现为可以轻松分配给 Altair 可视化的工具。交互的核心组件是 `selection` 对象。例如，以下代码创建了一个 `selection_interval()` 对象（见图 6.76），![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig76_HTML.png](img/463775_1_En_6_Fig76_HTML.png)

图 6.76

可以使用 `alt.selection_interval` 启用交互式选择

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdb_HTML.png](img/463775_1_En_6_Figdb_HTML.png)现在，我们可以将刷选器附加到 Altair 图表上（图 6.76）。![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdc_HTML.png](img/463775_1_En_6_Figdc_HTML.png)在网页浏览器中，你可以在图表中拖动鼠标，会看到一个矩形选择框出现，但不会有任何变化，因为我们还没有将刷选选择器附加到图表的 `action` 上。要更改图表中被选中对象的颜色，我们可以在 `encode` 方法中使用 `alt.condition` 方法（图 6.77），![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig77_HTML.png](img/463775_1_En_6_Fig77_HTML.png)

图 6.77

在图表中选择元素会触发 `alt.Condition`，从而改变元素的渲染方式

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdd_HTML.png](img/463775_1_En_6_Figdd_HTML.png)

这个条件意味着，如果刷选中的项目为 `True`，则点根据其 `Origin` 值着色，否则使用 `alt.value` 设置为 `lightgray`，该值用于设置编码的值。

选择器可以在图表之间共享，如下所示（图 6.78）：![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig78_HTML.png](img/463775_1_En_6_Fig78_HTML.png)

图 6.78

交互式选择器可以在 Altair 图表之间共享

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figde_HTML.png](img/463775_1_En_6_Figde_HTML.png)

这里发生了一些微妙的事情。首先，注意 `chart` 变量只定义了 `x` 坐标，并且 `cars` 数据是嵌入的。垂直的 `&` 符号将两者垂直堆叠。只有在最后一行才为每个图表选择了 `y` 坐标。选择器用于两个图表，因此在其中任何一个图表中使用鼠标进行选择都会导致选择（通过 `alt.condition`）在两个图表上都高亮显示。这是一个复杂的交互，但只用了很少的代码行！

其他选择对象如 `alt.selection_multi` 和 `alt.selection_single` 允许使用鼠标点击或鼠标悬停操作（例如，`alt.selection_single(on='mouseover')`）选择单个项目。`alt.selection_multi` 的选择需要按住 shift 键并单击鼠标。

Altair 是对快速变化的可视化领域的一种新颖而巧妙的处理方式。通过借助 Vega-lite，该模块确保了它能够跟上那项重要的工作。Altair 将标准 Matplotlib 或 Bokeh 词汇表中没有的新可视化引入了 Python。尽管如此，Altair 的成熟度远不及 Matplotlib 或 Bokeh。Vega-lite 本身是一个复杂的包，有自己的 JavaScript 依赖项。当出现问题时，很难修复，因为问题可能太深且分散在 JavaScript 堆栈中，Python 程序员难以触及（甚至难以识别！）。

## 6.5 Holoviews

Holoviews 提供了一种注释数据的方法，以便使用 Bokeh、Plotly 或 Matplotlib 进行下游可视化。关键概念是为数据元素提供语义，从而能够构建数据可视化。这是一种类似于 Altair 的声明式方法，但它对下游可视化构建是无关的，而 Altair 有一个固定的下游目标 Vega-Lite。![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdf_HTML.png](img/463775_1_En_6_Figdf_HTML.png)`hv.extension` 部分声明应使用 Bokeh 作为下游可视化构造器。让我们创建一些数据，![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdg_HTML.png](img/463775_1_En_6_Figdg_HTML.png)要使用 Holoviews 可视化此数据框，我们必须决定要渲染什么以及如何渲染。一种方法是使用 Holoviews `Curve`（见图 6.79）。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig79_HTML.png](img/463775_1_En_6_Fig79_HTML.png)

图 6.79

使用 Holoviews `Curve` 绘制数据

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdh_HTML.png](img/463775_1_En_6_Figdh_HTML.png)Holoviews `Curve` 对象声明数据来自一个连续函数，该函数将数据框中的 `x` 列映射到 `y` 列。要渲染此图，我们使用内置的 Jupyter 显示，![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdi_HTML.png](img/463775_1_En_6_Figdi_HTML.png)注意 Bokeh 小部件已经包含在图中。`Curve` 对象仍然保留嵌入的数据框，可以通过 `data` 属性进行操作。注意，我们也可以提供 Numpy 数组、Python 列表或 Python 字典来代替 Pandas 数据框。![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdj_HTML.png](img/463775_1_En_6_Figdj_HTML.png)如果我们想*不*填充数据点之间的线段，可以选择 Holoviews `Scatter` 而不是 `Curve`（见图 6.80），![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig80_HTML.png](img/463775_1_En_6_Fig80_HTML.png)

图 6.80

使用 Holoviews `Scatter` 绘图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdk_HTML.png](img/463775_1_En_6_Figdk_HTML.png)我们可以使用重载的 `+` 运算符将这两个图并排组合在图 6.81 中，![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig81_HTML.png](img/463775_1_En_6_Fig81_HTML.png)

图 6.81

通过加法运算符实现并排布局



![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdl_HTML.png](img/463775_1_En_6_Figdl_HTML.png)这些可以通过重载的 `*` 运算符进行叠加（图 6.82），![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig82_HTML.png](img/463775_1_En_6_Fig82_HTML.png)

图 6.82

使用乘法运算符叠加的绘图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdm_HTML.png](img/463775_1_En_6_Figdm_HTML.png)图形上的 `width` 和 `height` 等选项可以直接传递，如图 6.83 所示，![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig83_HTML.png](img/463775_1_En_6_Fig83_HTML.png)

图 6.83

可视化尺寸可以通过 `options` 方法中的 `width` 和 `height` 来设置

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdn_HTML.png](img/463775_1_En_6_Figdn_HTML.png)你也可以在 Jupyter notebook 中使用 `%opts` 魔法命令来管理这些选项。虽然这是一种组织得非常好的方法，但它只在 Jupyter notebook 中有效。要重置标题，如图 6.84 所示，我们使用 `relabel` 方法。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig84_HTML.png](img/463775_1_En_6_Fig84_HTML.png)

图 6.84

可视化标题通过在 Holoviews 对象上使用 `relabel` 来设置

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdo_HTML.png](img/463775_1_En_6_Figdo_HTML.png)绘图还有许多其他选项，如参考图库所示。图 6.85 是一个使用 `Bars` 的示例。注意使用 `to` 方法从 `Scatter` 对象创建 `Bars` 对象。`xrotation` 改变了 *x* 轴刻度标签的方向。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig85_HTML.png](img/463775_1_En_6_Fig85_HTML.png)

图 6.85

Holoviews 中提供了条形图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdp_HTML.png](img/463775_1_En_6_Figdp_HTML.png)数据可以从 Holoviews 对象中*切片*，其中索引基于 x 坐标，`None` 表示直到 x 数据的末尾。回想一下，加号运算符将绘图组合成图 6.86，![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig86_HTML.png](img/463775_1_En_6_Fig86_HTML.png)

图 6.86

Holoviews 图中的底层数据可以被切片并自动渲染

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdq_HTML.png](img/463775_1_En_6_Figdq_HTML.png)Holoviews 引用*键*维度为 `kdims`，*值*维度为 `vdims`。这些分类了在绘图中哪些元素应被视为自变量或因变量（分别）。![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdr_HTML.png](img/463775_1_En_6_Figdr_HTML.png)

### 6.5.1 数据集

Holoviews 的 `Dataset` *不是*内置的元数据来启用可视化。相反，`Dataset` 是一种创建一组维度的方法，这些维度随后将被从 `Dataset` 创建的下游可视化所继承。在下面，只需要指定键维度。其他列被推断为值维度（`vdims`），这些维度稍后可以使用 `groupby` 进行分组。![../images/463775_1_En_6_Chapter/463775_1_En_6_Figds_HTML.png](img/463775_1_En_6_Figds_HTML.png)请注意，`groupby` 输出显示了对应于任何其他值维度（因变量）的自变量（即键维度）`year` 或 `country`。在图 6.87 中，`to` 方法为 `country` 创建了一个相应的下拉小部件。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig87_HTML.png](img/463775_1_En_6_Fig87_HTML.png)

图 6.87

Holoviews 可以一步完成数据分组和绘图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdt_HTML.png](img/463775_1_En_6_Figdt_HTML.png)我们也可以按另一个键维度进行 `groupby`，并为 `year` 提供相应的滑块，如图 6.88 所示。请注意，小部件的类型是从键维度的类型推断出来的（即，连续 `year` 使用滑块，离散 `country` 使用下拉菜单）。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig88_HTML.png](img/463775_1_En_6_Fig88_HTML.png)

图 6.88

Holoviews 根据剩余维度中的数据类型自动选择滑块小部件

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdu_HTML.png](img/463775_1_En_6_Figdu_HTML.png)在图 6.89 中，我们没有使用任何声明的键维度，因此它们*都*进入了相应的小部件。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig89_HTML.png](img/463775_1_En_6_Fig89_HTML.png)

图 6.89

Holoviews 根据键维度选择小部件

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdv_HTML.png](img/463775_1_En_6_Figdv_HTML.png)

### 6.5.2 图像数据

Holoviews 元素可以处理二维表格或基于网格的数据，例如图像（见图 6.90）。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig90_HTML.png](img/463775_1_En_6_Fig90_HTML.png)

图 6.90

Holoviews 创建热图图像

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdw_HTML.png](img/463775_1_En_6_Figdw_HTML.png)![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdx_HTML.png](img/463775_1_En_6_Figdx_HTML.png)我们可以使用 `hist` 方法获得图像颜色的有用直方图，如图 6.91 所示。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig91_HTML.png](img/463775_1_En_6_Fig91_HTML.png)

图 6.91

添加到图像的直方图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdy_HTML.png](img/463775_1_En_6_Figdy_HTML.png)

### 6.5.3 表格数据

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdz_HTML.png](img/463775_1_En_6_Figdz_HTML.png)可以通过将 `vdims` 指定为列名列表，并为 Holoviews 对象提供 `color_index` 列名以及来自可用调色板（`hv.Palette.colormaps.keys()`）的颜色来对元素进行分组。请注意，指定悬停工具意味着当鼠标悬停在元素上时会显示每个元素的数据（见图 6.92）。请注意，除非图形足够高以容纳所有图例项，否则它们不会全部显示。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig92_HTML.png](img/463775_1_En_6_Fig92_HTML.png)

图 6.92

holoviews014

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figea_HTML.png](img/463775_1_En_6_Figea_HTML.png)使用 `Dataset` 也适用于二维可视化，如热图。将鼠标悬停在图 6.93 上会显示每个单元格的相应数据。![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig93_HTML.png](img/463775_1_En_6_Fig93_HTML.png)

图 6.93

Holoviews `Dataset` 支持二维可视化

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeb_HTML.png](img/463775_1_En_6_Figeb_HTML.png)

### 6.5.4 自定义交互性



DynamicMap 为 Holoviews 可视化添加了交互性。角度关键维度由滑块小部件提供。命名函数是惰性求值的（图 6.94）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig94_HTML.png](img/463775_1_En_6_Fig94_HTML.png)

图 6.94

Holoviews 为指定的关键维度自动构建小部件

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figec_HTML.png](img/463775_1_En_6_Figec_HTML.png)

图 6.95 是使用相应滑块小部件的另一个示例。请注意，通过将滑块小部件变量范围声明为浮点数，我们获得了函数滑块移动的更高分辨率。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig95_HTML.png](img/463775_1_En_6_Fig95_HTML.png)

图 6.95

自动创建的 Holoviews 小部件派生自绘图维度的类型

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figed_HTML.png](img/463775_1_En_6_Figed_HTML.png)

### 6.5.5 流

Holoviews 使用流将数据馈送到容器或元素中，而不是（例如）使用滑块作为输入。一旦定义了流，`hv.DynamicMap` 就可以在图 6.96 中绘制它们。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig96_HTML.png](img/463775_1_En_6_Fig96_HTML.png)

图 6.96

Holoviews DynamicMap 处理流

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figee_HTML.png](img/463775_1_En_6_Figee_HTML.png)

流式传输通过发送事件来触发。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figef_HTML.png](img/463775_1_En_6_Figef_HTML.png)

我们也可以使用非阻塞的 `.periodic()` 方法。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeg_HTML.png](img/463775_1_En_6_Figeg_HTML.png)

### 6.5.6 Pandas 与 hvplot 的集成

Holoviews 可以与 Pandas 数据帧集成，通过在 Pandas DataFrame 对象上添加额外的绘图选项来加速常见的绘图场景。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeh_HTML.png](img/463775_1_En_6_Figeh_HTML.png)

回顾以下数据帧。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figei_HTML.png](img/463775_1_En_6_Figei_HTML.png)

可以直接从数据帧的 `hvplot()` 方法生成图表（见图 6.97）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig97_HTML.png](img/463775_1_En_6_Fig97_HTML.png)

图 6.97

使用 hvplot 直接从 Pandas 数据帧生成的 Holoviews 图表

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figej_HTML.png](img/463775_1_En_6_Figej_HTML.png)

这是一个使用 Pandas 创建并用 Holoviews 绘制的分组。请注意，图表上没有 y 轴标签。这是因为分组创建的中间对象是一个没有标签列的 Series 对象。水平条形图（`barh()`）如图 6.98 所示。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig98_HTML.png](img/463775_1_En_6_Fig98_HTML.png)

图 6.98

使用 groupby 的 Holoviews 条形图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figej_HTML.png](img/463775_1_En_6_Figej_HTML.png)

请注意中间输出的类型。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figel_HTML.png](img/463775_1_En_6_Figel_HTML.png)

修复缺失的 y 轴标签的一种方法是使用 `to_frame()` 将中间的 Series 对象转换为数据帧，并为求和添加一个带标签的列（见图 6.99）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig99_HTML.png](img/463775_1_En_6_Fig99_HTML.png)

图 6.99

Pandas 数据帧的列名设置了可视化中的标签

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figem_HTML.png](img/463775_1_En_6_Figem_HTML.png)

我们还可以使用 Pandas 的 `sort_values()` 方法按值对条形进行排序，如图 6.100 所示。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig100_HTML.png](img/463775_1_En_6_Fig100_HTML.png)

图 6.100

条形图可以使用 Pandas 的 `sort_values()` 方法进行排序

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figen_HTML.png](img/463775_1_En_6_Figen_HTML.png)

展开分组得到图 6.101。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig101_HTML.png](img/463775_1_En_6_Fig101_HTML.png)

图 6.101

holoviews025

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeo_HTML.png](img/463775_1_En_6_Figeo_HTML.png)

条形图缺少每个国家的颜色。请注意，我们必须提供 `hv.Dimension` 来修复 y 轴标签缩放，但标签并未显示。我们还使用了 `rot` 关键字参数来更改刻度标签的方向。图例也太高了（见图 6.102）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig102_HTML.png](img/463775_1_En_6_Fig102_HTML.png)

图 6.102

对轴和标签的更多控制来自 `hv.Dimension`

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figep_HTML.png](img/463775_1_En_6_Figep_HTML.png)

这些可以在图 6.103 中使用单元格魔术修复，将 Variable 作为 `color_index`，因为数据帧没有为数据帧单元格中的值提供相应的名称。y 轴标签仍然无法访问，但使用 `relabel`，我们至少可以在 *y* 轴附近获得一个标题。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig103_HTML.png](img/463775_1_En_6_Fig103_HTML.png)

图 6.103

Holoviews 可以用几行代码绘制堆叠条形图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeq_HTML.png](img/463775_1_En_6_Figeq_HTML.png)

条形的 x 范围可以通过对生成的 holoviews 对象进行切片来选择，如下所示，仅显示 1980 年以后的年份（图 6.104）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig104_HTML.png](img/463775_1_En_6_Fig104_HTML.png)

图 6.104

Holoviews 可视化可以像 Numpy 数组一样进行切片

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figer_HTML.png](img/463775_1_En_6_Figer_HTML.png)

使用 `hvplot` 进行标签设置的主要问题是 `groupby` 中的 reduce 操作没有 holoviews 可以获取的名称，这使得应用标签变得困难。下一个代码块将数据重新整形为 holoviews 偏好的格式（见图 6.105）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig105_HTML.png](img/463775_1_En_6_Fig105_HTML.png)

图 6.105

Holoviews 使用 Pandas 列和索引的名称作为标签

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figes_HTML.png](img/463775_1_En_6_Figes_HTML.png)

### 6.5.7 网络图



Holoviews 提供了绘制网络图的工具，并能与 networkx 很好地集成。以下是一些便捷的默认设置：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figet_HTML.png](img/463775_1_En_6_Figet_HTML.png)

我们可以使用 networkx 来创建图 6.106。请注意，将鼠标悬停在圆圈上，可以获取嵌入在图中的节点信息。同时请注意，悬停时也会显示节点的索引。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig106_HTML.png](img/463775_1_En_6_Fig106_HTML.png)

**图 6.106** Holoviews 支持绘制网络图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeu_HTML.png](img/463775_1_En_6_Figeu_HTML.png)

让我们单独创建 Holoviews 图，以便进行检查。请注意，节点和边路径是 Holoviews 内部表示图的方式。节点在方括号中显示图中的自变量，在圆括号中显示因变量。在这种情况下，这意味着 `club` 是图的一个节点属性。边路径是由 `nx.layout.circular_layout` 调用确定的各个节点的位置。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figev_HTML.png](img/463775_1_En_6_Figev_HTML.png)

让我们为 networkx 图添加一些边权重，然后在图 6.107 中重建相应的 Holoviews 图：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig107_HTML.png](img/463775_1_En_6_Fig107_HTML.png)

**图 6.107** 为 Holoviews 网络图添加了边权重

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figew_HTML.png](img/463775_1_En_6_Figew_HTML.png)

请注意，现在将鼠标悬停在边上会显示边权重，但你无法再像之前的渲染那样检查节点本身。同时请注意，悬停时边会高亮显示。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figex_HTML.png](img/463775_1_En_6_Figex_HTML.png)

你至少可以根据边的权重值为边着色，并选择颜色映射表。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figey_HTML.png](img/463775_1_En_6_Figey_HTML.png)

虽然不够优雅，但你可以使用乘法运算符叠加两个具有不同检查策略的图，以获取节点*和*边的悬停信息（图 6.108 和 6.109）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig108_HTML.png](img/463775_1_En_6_Fig108_HTML.png)

**图 6.108** Holoviews 检查策略控制鼠标悬停显示的内容

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig109_HTML.png](img/463775_1_En_6_Fig109_HTML.png)

**图 6.109** Holoviews 网络图可以具有不同的边粗细

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figez_HTML.png](img/463775_1_En_6_Figez_HTML.png)

你可以使用 `hv.dim` 进一步改变边的粗细。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfa_HTML.png](img/463775_1_En_6_Figfa_HTML.png)

你可以使用 Set1 颜色映射表，根据图中的 *club* 值为节点着色。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfb_HTML.png](img/463775_1_En_6_Figfb_HTML.png)

我们可以利用目前所学的关于 Holoviews 图的知识，在图 6.110 中检查该图的最小生成树。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig110_HTML.png](img/463775_1_En_6_Fig110_HTML.png)

**图 6.110** Holoviews 网络图可以具有彩色节点

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfc_HTML.png](img/463775_1_En_6_Figfc_HTML.png)

### 保存 Holoviews 对象

Holoviews 提供了 `hv.save()` 方法，用于将渲染后的图形保存为 HTML 文件。只要没有依赖于服务器的回调，生成的 HTML 就是一个易于分发的静态文件（图 6.111）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig111_HTML.png](img/463775_1_En_6_Fig111_HTML.png)

**图 6.111** Holoviews 网络图显示最小生成树

### 6.5.8 用于仪表板的 Holoviews Panel

Panel 可以创建带有动态更新元素的仪表板。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfd_HTML.png](img/463775_1_En_6_Figfd_HTML.png)

与 ipywidgets 类似，Panel 有一个 `interact` 函数，用于将 Python 回调附加到小部件。以下示例展示了如何根据滑块报告一个值（参见图 6.112）：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig112_HTML.png](img/463775_1_En_6_Fig112_HTML.png)

**图 6.112** Panel interact 将回调连接到小部件

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfe_HTML.png](img/463775_1_En_6_Figfe_HTML.png)

`pn.interact` 返回的对象是可索引的，并且可以重新定向。请注意，文本出现在左侧而不是底部（如图 6.113 所示）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig113_HTML.png](img/463775_1_En_6_Fig113_HTML.png)

**图 6.113** Holoviews panel 支持 markdown 文本

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figff_HTML.png](img/463775_1_En_6_Figff_HTML.png)

### Panel 组件类型

Panel 中有三种主要的组件类型：

*   **Pane**：Pane 包装了外部对象（文本、图像、绘图等）的视图。
*   **Panel**：Panel 将多个组件按行、列或网格布局。
*   **Widget**：Widget 提供输入控件，为你的 Panel 添加交互功能。

以下展示了一个 `pn.panel` 对象渲染 markdown（不包括 MathJaX）：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfg_HTML.png](img/463775_1_En_6_Figfg_HTML.png)

你也可以将原始 HTML 作为 Panel 元素：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfh_HTML.png](img/463775_1_En_6_Figfh_HTML.png)

Pane 的主要布局机制是 `pn.Row` 和 `pn.Column`。对于更复杂的布局，还有 `pn.Tabs` 和 `pn.GridSpec`。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfi_HTML.png](img/463775_1_En_6_Figfi_HTML.png)

我们可以使用一个小部件并将其连接到 pane。一种方法是使用 `@pn.depends` 装饰器，它将输入框的输入字符串连接到 `title_text` 回调函数（图 6.114）。请注意，你必须按回车键才能更新文本。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig114_HTML.png](img/463775_1_En_6_Fig114_HTML.png)

**图 6.114** panel depends 装饰器将回调连接到小部件

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfj_HTML.png](img/463775_1_En_6_Figfj_HTML.png)

这是一个简洁的自动补全小部件。请注意，你必须输入至少两个字符（图 6.115 和 6.116）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig115_HTML.png](img/463775_1_En_6_Fig115_HTML.png)

**图 6.115** Panel 自动补全小部件

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig116_HTML.png](img/463775_1_En_6_Fig116_HTML.png)

**图 6.116** Panel 支持嵌入了 Holoviews 可视化的仪表板

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfk_HTML.png](img/463775_1_En_6_Figfk_HTML.png)



一旦你对你的应用感到满意，就可以用 `servable()` 对其进行注解。在 Jupyter notebook 中，这个注解没有效果，但使用 `panel serve` 命令运行该 Jupyter notebook（或纯 Python 文件）将创建一个带有已注解仪表板的本地 Web 服务器。

我们可以使用这些元素为我们的 `economic_data` 创建一个快速仪表板。注意 `barchart` 函数上的装饰器参数。你可以设置 `IntRangeSlider` 的极值，然后通过拖动指定控件的中间部分来移动区间。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfl_HTML.png](img/463775_1_En_6_Figfl_HTML.png)

请注意，回调是 Python 代码，因此它需要一个后端 Python 服务器来更新绘图。

## 6.6 Plotly

Plotly 是一个基于 Web 的可视化库，与 `plotly_express` 一起使用最为方便。`plotly_express` 相对于普通 `plotly` 的主要优势在于，创建常见图表要省力得多。让我们考虑以下数据框：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfm_HTML.png](img/463775_1_En_6_Figfm_HTML.png)

`scatter` 函数绘制了图 6.117 中的图表。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig117_HTML.png](img/463775_1_En_6_Fig117_HTML.png)

图 6.117

基本的 Plotly 散点图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfn_HTML.png](img/463775_1_En_6_Figfn_HTML.png)

要绘制的数据框列是通过 `x` 和 `y` 关键字参数选择的。`width` 和 `height` 关键字指定了绘图的大小。`fig` 对象是一个 Plotly 指令包，它被传递给浏览器，使用 Plotly Javascript 函数进行渲染，这些函数包括一个交互式工具栏，提供缩放等常用图形功能。

与 Altair 类似，你可以将数据框列分配给图形属性。下面的图 6.118 将分类的 `continent` 列分配给图中的 `color`。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig118_HTML.png](img/463775_1_En_6_Fig118_HTML.png)

图 6.118

与图 6.117 相同的散点图，但现在各个国家被分别着色

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfo_HTML.png](img/463775_1_En_6_Figfo_HTML.png)

图 6.119 将 `pop` 数据框列分配给图中标记的 `size`，并使用 `width` 和 `height` 关键字参数指定了图形的大小。`size` 和 `size_max` 确保标记大小能整齐地适应绘图窗口。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig119_HTML.png](img/463775_1_En_6_Fig119_HTML.png)

图 6.119

与图 6.118 相同，但人口值缩放了标记大小

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfp_HTML.png](img/463775_1_En_6_Figfp_HTML.png)

在浏览器中，将鼠标悬停在数据标记上将触发一个弹出注释，其中包含图 6.120 中的国家名称。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig120_HTML.png](img/463775_1_En_6_Fig120_HTML.png)

图 6.120

与图 6.119 相同，但标记上有悬停工具提示，并且绘图尺寸有变化

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfq_HTML.png](img/463775_1_En_6_Figfq_HTML.png)

Matplotlib 中的子图在 Plotly 中被称为 *分面*。通过指定 `facet_col`，散点图可以被分割成这些分面，如图 6.121 所示，其中 `log_x` 将水平刻度更改为对数刻度。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig121_HTML.png](img/463775_1_En_6_Fig121_HTML.png)

图 6.121

Plotly 分面大致等同于 Matplotlib 子图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfr_HTML.png](img/463775_1_En_6_Figfr_HTML.png)

Plotly 也可以构建动画。`animation_frame` 参数表示动画应按数据框中的 `year` 列递增。`animation_group` 参数触发给定的组在每个动画帧重新渲染。构建动画时，保持坐标轴固定非常重要，这样动画的运动才不会令人困惑。`range_x` 和 `range_y` 参数确保了坐标轴（图 6.122）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig122_HTML.png](img/463775_1_En_6_Fig122_HTML.png)

图 6.122

Plotly 可以使用 `animation_frame` 关键字参数为复杂图表制作动画

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfs_HTML.png](img/463775_1_En_6_Figfs_HTML.png)

使用 `plotly_express` 可以轻松绘制常见的统计图表。考虑以下数据：

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figft_HTML.png](img/463775_1_En_6_Figft_HTML.png)

按吸烟者状态划分的小费总和的直方图如图 6.123 所示。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig123_HTML.png](img/463775_1_En_6_Fig123_HTML.png)

图 6.123

按吸烟者状态分类的 Plotly 直方图

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfu_HTML.png](img/463775_1_En_6_Figfu_HTML.png)

Plotly 在浏览器中渲染图形所需的一切都包含在 `fig` 对象中；因此，要更改绘图中的任何内容，你必须更改此对象中的相应项。例如，要更改图 6.123 中其中一个直方图的颜色，我们访问并更新 `fig.data[0].marker.color` 对象属性。结果如图 6.124 所示。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig124_HTML.png](img/463775_1_En_6_Fig124_HTML.png)

图 6.124

与图 6.123 相同，但颜色已更改

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfv_HTML.png](img/463775_1_En_6_Figfv_HTML.png)

Plotly 可以绘制其他统计图表，如图 6.125 所示的缺口箱线图。`orientation` 关键字参数将箱线图水平布局。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig125_HTML.png](img/463775_1_En_6_Fig125_HTML.png)

图 6.125

箱线图可以是水平或垂直方向的

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfw_HTML.png](img/463775_1_En_6_Figfw_HTML.png)

小提琴图是显示一维分布的另一种方式（参见图 6.126）。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig126_HTML.png](img/463775_1_En_6_Fig126_HTML.png)

图 6.126

Plotly 支持小提琴图，用于一维概率密度函数可视化

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfx_HTML.png](img/463775_1_En_6_Figfx_HTML.png)

边际图可以使用 `marginal_x` 和 `marginal_y` 关键字参数包含，如图 6.127 所示。`trendline` 关键字参数表示应使用普通最小二乘拟合在中间子图中绘制趋势线。

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig127_HTML.png](img/463775_1_En_6_Fig127_HTML.png)

图 6.127

使用 `marginal_x` 和 `marginal_y` 关键字参数可以在中心图形的边缘绘制图表



![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfy_HTML.png](img/463775_1_En_6_Figfy_HTML.png)

本小节仅触及了 Plotly 功能的皮毛。主要文档站点是了解新兴图表类型的首要资源。Plotly express 使得生成由 Plotly Javascript 库渲染的复杂 Plotly 规范变得容易得多，但 Plotly 的全部功能都可以通过基础的 `plotly` 命名空间来使用。

## 脚注

1.  注意 [`​www.​pythontutor.​com`](http://www.pythontutor.com) 是一个探索 Python 中变量如何赋值的绝佳资源。↩︎
2.  请参阅 [`​github.​com/​ipython/​ipython`](http://github.com/ipython/ipython) 以获取关于如何开始使用 IPython 的最新信息。↩︎
3.  还有一个 `continue` 语句，它将跳转到 `for` 或 `while` 循环的顶部。↩︎
4.  请参阅 [`​networkx.​org/​`](https://networkx.org/)。↩︎
5.  请参阅 `contextlib` 内置模块。↩︎
6.  请参阅 [`​chrispenner.​ca/​posts/​python-tail-recursion`](https://chrispenner.ca/posts/python-tail-recursion) 以深入了解此技术。↩︎
7.  请参阅 [`​www.​l.​uci.​edu/​~gohlke/​pythonlibs.​`](https://www.l.uci.edu/~gohlke/pythonlibs.)。↩︎
8.  为了解决冲突，`conda` 实现了一个可满足性求解器（SAT），这是一个经典的组合问题。↩︎
9.  在 `.str` 子模块中还有许多其他 Python 字符串方法，例如 `rstrip`、`upper` 和 `title`。↩︎
10. 第三方数据清洗模块 `pyjanitor` 广泛使用了这种方法。↩︎
11. [`​docs.​bokeh.​org/​en/​latest/​docs/​gallery.​html`](https://docs.bokeh.org/en/latest/docs/gallery.html)。↩︎
