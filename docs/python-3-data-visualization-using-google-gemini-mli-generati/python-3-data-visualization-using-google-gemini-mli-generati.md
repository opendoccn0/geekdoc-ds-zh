

#### 使用 Google Gemini 进行 Python 3 数据可视化

O. CAMPESATO

MLI 生成式 AI 系列

# 许可证、免责声明和有限保证

购买或使用本书及随附文件（即“作品”），即表示您同意本许可证授予使用其中包含内容的许可，包括光盘，但不赋予您对书中/光盘中任何文本内容的所有权，或对其中包含的任何信息或产品的所有权。*未经出版商书面同意，本许可证不允许将作品上传到互联网或任何类型的网络上。* 对其中包含的任何文本、代码、模拟、图像等的复制或传播，仅限于并受制于相应产品的许可条款，必须从出版商或内容所有者等处获得许可，才能以任何媒体复制或网络传播作品中包含的任何部分文本材料。

MERCURY LEARNING AND INFORMATION（“MLI”或“出版商”）以及任何参与随附光盘、附带算法、代码或计算机程序（“软件”）以及作品的任何附带网站或软件的创建、编写或制作的人，不能也不保证使用作品内容可能获得的性能或结果。作者、开发者和出版商已尽最大努力确保本包中包含的文本材料和/或程序的准确性和功能性；但是，我们不对这些内容或程序的性能做出任何明示或暗示的保证。作品按“原样”出售，不附带任何保证（制造本书所用材料的缺陷或工艺问题除外）。

作者、开发者、任何随附内容的出版商以及任何参与本作品的编写、制作和制造的人，对于因使用（或无法使用）本出版物中包含的算法、源代码、计算机程序或文本材料而引起的任何损害，不承担任何责任。这包括但不限于因使用本作品而产生的收入或利润损失，或其他附带的、物理的或后果性损害。

对于任何类型的索赔，唯一的补救措施明确限于更换书籍和/或光盘，且仅由出版商自行决定。“暗示保证”和某些“排除条款”的使用因州而异，可能不适用于本产品的购买者。

*本书的随附文件可通过写信至 info@merclearning.com 联系出版商获取。*

#### 使用 Google Gemini 进行 Python 3 数据可视化

Oswald Campesato

MERCURY LEARNING AND INFORMATION
波士顿，马萨诸塞州

版权所有 ©2024 MERCURY LEARNING AND INFORMATION。
DeGruyter Inc. 旗下品牌。保留所有权利。

未经出版商事先书面许可，不得以任何方式复制本出版物、其部分内容或任何附带软件，不得将其存储在任何类型的检索系统中，也不得以任何方式、媒体、电子显示或机械显示进行传输，包括但不限于影印、录音、互联网发布或扫描。

出版商：David Pallai
MERCURY LEARNING AND INFORMATION
121 High Street, 3rd Floor
Boston, MA 02110
info@merclearning.com
www.merclearning.com
800-232-0223

O. Campesato. *Python 3 Data Visualization Using Google Gemini.*
ISBN: 978-1-50152-280-2

出版商承认并尊重公司、制造商和开发者使用的所有标识，作为区分其产品的一种方式。本书中提到的所有品牌名称和产品名称均为其各自公司的商标或服务标志。任何遗漏或误用（任何形式的）服务标志或商标等，均非意图侵犯他人财产。

美国国会图书馆控制号：2024932122
242526321 本书在美国印刷于无酸纸上。

我们的书名可供机构、公司等采用、许可或批量购买。如需更多信息，请联系客户服务部，电话：800-232-0223（免费）。

我们所有的书名均可在 academiccourseware.com 和其他数字供应商处以数字格式获取。*本书的随附文件（图表和代码清单）可通过联系 info@merclearning.com 获取。* MERCURY LEARNING AND INFORMATION 对购买者的唯一义务是更换文件，基于材料缺陷或工艺问题，而非基于产品的操作或功能。

> 我谨将此书献给我的父母
> – 愿此书为他们的生活带来欢乐与幸福。

# 目录

前言 xiii

## 第 1 章：Python 简介 1

- Python 工具
    - easy_install 和 pip
    - virtualenv
    - IPython
- Python 安装
- 设置 PATH 环境变量（仅限 Windows）
- 在您的机器上启动 Python
    - Python 交互式解释器
- Python 标识符
- 行、缩进和多行注释
- Python 中的引号和注释
- 将代码保存在模块中
- Python 中的一些标准模块
- help() 和 dir() 函数
- 编译时和运行时代码检查
- 简单数据类型
- 处理数字
    - 处理其他进制
    - chr() 函数
    - round() 函数
    - 数字格式化
- 处理分数
- Unicode 和 UTF-8
- 处理 Unicode
- 处理字符串
    - 比较字符串
    - 格式化字符串
- 字符串切片和拼接
    - 测试数字和字母字符
- 在其他字符串中搜索和替换字符串 19
- 移除前导和尾随字符 20
- 打印不带换行符的文本 21
- 文本对齐 22
- 处理日期 22
- 将字符串转换为日期 23
- Python 中的异常处理 24
- 处理用户输入 25
- 命令行参数 27
- 总结 28

## 第 2 章：NumPy 简介 29

- 什么是 NumPy？ 29
- 有用的 NumPy 特性 30
- 什么是 NumPy 数组？ 30
- 使用循环 31
- 向数组追加元素 (1) 32
- 向数组追加元素 (2) 32
- 列表和数组相乘 33
- 列表元素加倍 34
- 列表和指数 34
- 数组和指数 35
- 数学运算和数组 35
- 使用向量的“-1”子范围 36
- 使用数组的“-1”子范围 36
- 其他有用的 NumPy 方法 37
- 数组和向量运算 38
- NumPy 和点积 (1) 38
- NumPy 和点积 (2) 39
- NumPy 和向量长度 40
- NumPy 和其他操作 41
- NumPy 和 reshape() 方法 41
- 计算均值和标准差 42
- 均值和标准差的代码示例 43
- 截尾均值和加权均值 44
- 处理平面中的直线（可选） 45
- 使用 NumPy 和 Matplotlib 绘制随机点 48
- 使用 NumPy 和 Matplotlib 绘制二次曲线 49
- 什么是线性回归？ 50
- 什么是多元分析？ 50
- 非线性数据集怎么办？ 51
- MSE（均方误差）公式 52
- 其他误差类型 52
- 非线性最小二乘 53
- 手动计算 MSE 53
- 在 NumPy 中找到最佳拟合线 54
- 通过逐次逼近计算 MSE (1) 55
- 通过逐次逼近计算 MSE (2) 58
- Google Colaboratory 60
- 在 Google Colaboratory 中上传 CSV 文件 61
- 总结 62

## 第 3 章：Matplotlib 和可视化 63

- 什么是数据可视化？ 64
- 数据可视化的类型 65
- 什么是 Matplotlib？ 65
- Matplotlib 样式 66
- 显示属性值 67
- Matplotlib 中的颜色值 68
- Matplotlib 中的立方数 69
- Matplotlib 中的水平线 69
- Matplotlib 中的斜线 70
- Matplotlib 中的平行斜线 71
- Matplotlib 中的点网格 72
- Matplotlib 中的虚线网格 73
- Matplotlib 中的两条线和图例 74
- 在 Matplotlib 中加载图像 75
- Matplotlib 中的棋盘格 76
- Matplotlib 中的随机数据点 77
- Matplotlib 中的一组线段 78
- 在 Matplotlib 中绘制多条线 79
- Matplotlib 中的三角函数 80
- Matplotlib 中的直方图 80
- 使用 sqlite3 表数据的直方图 81
- 在 Matplotlib 中绘制条形图 83
- 在 Matplotlib 中绘制饼图 84
- Matplotlib 中的热图 85
- 将绘图保存为 PNG 文件 86
- 使用 SweetViz 87
- 使用 Skimpy 88
- Matplotlib 中的 3D 图表 89
- 使用 Mplfinance 绘制金融数据 90
- 使用 Sqlite3 数据的图表和图形 91
- 总结 93

## 第 4 章：用于数据可视化的 Seaborn 95

- 使用 Seaborn 95
- Seaborn 的特性 96
- Seaborn 数据集名称 96
- Seaborn 内置数据集 97
- Seaborn 中的鸢尾花数据集 98
- Seaborn 中的泰坦尼克号数据集 99

# 目录

- 在Seaborn中从泰坦尼克数据集提取数据（1） 99
- 在Seaborn中从泰坦尼克数据集提取数据（2） 102
- 在Seaborn中可视化Pandas数据集 104
- Seaborn热力图 105
- Seaborn配对图 107
- 什么是Bokeh？ 109
- Scikit-Learn简介 111
- Scikit-learn中的数字数据集 112
- Scikit-Learn中的鸢尾花数据集 115
    - Scikit-Learn、Pandas与鸢尾花数据集 117
- Seaborn高级主题 119
- 总结 121

## 第5章：生成式AI、Bard与Gemini 123

- 什么是生成式AI？ 123
    - 生成式AI的关键特征 123
    - 生成式AI中的流行技术 124
    - 生成式AI的独特之处 124
- 对话式AI与生成式AI 125
    - 主要目标 125
    - 应用场景 125
    - 使用的技术 126
    - 训练与交互 126
    - 评估 126
    - 数据要求 126
- Gemini是生成式AI的一部分吗？ 126
- DeepMind 127
    - DeepMind与游戏 127
    - 游戏玩家（PoG） 128
- OpenAI 128
- Cohere 129
- Hugging Face 129
    - Hugging Face库 129
    - Hugging Face模型中心 130
- AI21 130
- InflectionAI 130
- Anthropic 130
- 什么是提示工程？ 131
    - 提示与补全 132
    - 提示类型 132
    - 指令提示 132
    - 反向提示 133
    - 系统提示与代理提示 133
    - 提示模板 134
    - 表述不当的提示 134
- 什么是Gemini？
    - Gemini Ultra与GPT-4对比
    - Gemini的优势
    - Gemini的劣势
    - 移动设备上的Gemini Nano
- 什么是Bard？
    - Bard的查询与响应示例
    - Bard的替代方案
        - YouChat
        - Inflection的Pi
        - CoPilot（OpenAI/Microsoft）
        - Codex（OpenAI）
        - Apple GPT
        - Claude 2
- 总结

## 第6章：Bard与数据可视化

- 处理图表与图形
    - 条形图
    - 饼图
    - 折线图
    - 热力图
    - 直方图
    - 箱线图
    - 帕累托图
    - 雷达图
    - 树状图
    - 瀑布图
- 使用Matplotlib绘制折线图
- 使用Matplotlib绘制饼图
- 使用Matplotlib绘制箱线图与须线图
- 使用Matplotlib绘制堆叠条形图
- 使用Matplotlib绘制环形图
- 使用Matplotlib绘制3D曲面图
- Matplotlib的等高线图
- 用于矢量场的流线图
- 极坐标图
- 条形图
- 带回归线的散点图
- 使用Seaborn绘制相关矩阵热力图
- 使用Seaborn绘制直方图
- 使用Seaborn绘制小提琴图
- 总结

索引

## 前言

### 本书的主要价值主张是什么？

本书提供了一份全面的指南，教你如何利用基于Python的数据可视化技术与Google Gemini的创新功能。本书专为精通Python并希望提升可视化技能的读者量身打造，深入探讨了Pandas、Matplotlib和Seaborn等核心库，并介绍了创新的Gemini平台。本书注重实用性和高效性，快速而全面地探索数据可视化方法论，并辅以富有洞察力的Bard生成的代码示例。

### 内容亮点

第一章快速介绍了Python 3的基础知识，随后一章带你认识NumPy。第三章和第四章分别介绍了如何使用Matplotlib进行数据可视化，以及如何利用Seaborn创建图形效果。第五章介绍了Google Gemini，其中也包含了对GPT-4的讨论。第六章（也是最后一章）包含了由Gemini生成的Python代码示例，用于执行各种编程任务。

### 为什么代码示例主要使用Python？

大多数代码示例都很简短（通常不超过一页，有时甚至不到半页），如有需要，你可以轻松快速地将代码复制粘贴到新的Jupyter笔记本中。对于引用CSV文件的Python代码示例，你无需在相应的Jupyter笔记本中添加任何额外代码来访问该CSV文件。

此外，代码示例执行速度快，因此你无需使用Google Colaboratory提供的免费GPU。如果你确实决定使用Google Colaboratory，可以轻松地将`Python`代码复制粘贴到笔记本中，也可以使用上传功能上传现有的Jupyter笔记本。请记住以下要点：如果`Python`代码引用了`CSV`文件，请确保在Google Colaboratory中相应的Jupyter笔记本中包含适当的代码片段（详情可在线获取）以访问该`CSV`文件。

### 为什么本书包含Sklearn材料？

首先，请记住本书中的Sklearn材料是极简的，因为本书并非关于机器学习。其次，Sklearn材料位于第4章，在那里你将了解到一些Sklearn内置数据集。如果你决定研究机器学习，你将已经接触过Sklearn的某些方面。

### 阅读本书需要哪些知识？

掌握当前的`Python 3.x`知识是最有帮助的技能。了解其他编程语言（如Java）也可能有所帮助，因为这有助于理解编程概念和结构。你的技术知识越少，就需要付出更多的努力来理解本书涵盖的各种主题。至于非技术技能，重要的是要有强烈的学习数据可视化愿望，以及阅读和理解代码示例的动力和自律性。

### 本书是否包含生产级代码示例？

本书中代码示例的主要目的是向你展示基于`Python`的数据可视化库。清晰性优先于编写更紧凑但更难理解（且更容易出错）的代码。如果你决定在生产网站上使用本书中的任何代码，你应该像对待代码库的其他部分一样，对该代码进行同样严格的分析。

### 如何设置命令行？

如果你是Mac用户，有三种方法可以做到。第一种方法是使用`Finder`导航到`应用程序 > 实用工具`，然后双击`实用工具`应用程序。接下来，如果你已经有一个可用的命令行，可以通过输入以下命令启动一个新的命令行：

```
open /Applications/Utilities/Terminal.app
```

Mac用户的第二种方法是在已经打开的命令行中，只需点击`command+n`，你的Mac就会启动另一个命令行。

如果你是PC用户，可以安装模拟bash命令的Cygwin（开源 https://cygwin.com/）或使用其他工具包，如MKS（商业产品）。请阅读描述下载和安装过程的在线文档。请注意，如果自定义别名定义在主启动文件（如.bash_login）之外的文件中，则不会自动设置。

### 配套文件

本书中的所有代码示例和图表均可通过向出版商发送邮件至info@merclearning.com获取。

O. Campesato
2024年2月

## 第1章

### Python简介

本章包含Python的简介，涵盖安装模块的有用工具、基本构造以及如何处理某些数据类型。本章第一部分介绍如何安装Python、一些环境变量以及如何使用解释器。你将看到代码示例，以及如何将代码保存在文本文件中，然后从命令行启动。本章第二部分向你展示如何处理简单数据类型，如数字、分数和字符串。本章最后一部分讨论异常及其在脚本中的使用。

> 注意：本书中的Python文件适用于Python 3.x。

### Python工具

适用于Windows、Linux和Mac的Anaconda Python发行版可从http://continuum.io/downloads下载。Anaconda非常适合numpy和scipy等模块，如果你是Windows用户，Anaconda似乎是更好的选择。

### easy_install和pip

当你需要安装Python模块时，easy_install和pip都易于使用。每当你需要安装一个模块（本书中有很多），请使用easy_install或pip，语法如下：

```
easy_install <module-name>
pip install <module-name>
```

> 注意：基于Python的模块更容易安装，而用C编写的模块通常更快，但安装起来更困难。

### virtualenv

`virtualenv`工具使你能够创建隔离的Python环境，其主页位于 http://www.virtualenv.org/en/latest/virtualenv.html。`virtualenv`解决了为不同应用程序保留正确的依赖关系和版本（以及间接地，权限）的问题。如果你是Python新手，你现在可能不需要`virtualenv`，但请记住这个工具。

### IPython

另一个非常好的工具是IPython（它获得了Jolt奖），其主页位于 http://ipython.org/install.html。IPython有两个非常好的特性：制表符扩展和“?”（文本帮助）。这里展示了一个制表符扩展的例子：

```
$ python
Python 3.9.1 (v3.9.1:1e5d33e9b9, Dec  7 2020, 12:44:01)
[Clang 12.0.0 (clang-1200.0.32.27)] on darwin
Type "help", "copyright", "credits" or "license" for more information.

IPython 0.13.2 -- An enhanced Interactive Python.
?         -> Introduction and overview of IPython's features.
%quickref -> Quick reference.
help      -> Python's own help system.
object?   -> Details about 'object', use 'object??' for extra details.

In [1]: di
%dirs   dict    dir     divmod
```

在前面的会话中，如果你输入字符`di`，IPython会响应以下行，其中包含所有以字母`di`开头的函数：

```
%dirs   dict    dir     divmod
```

如果你输入一个问号（“?”），IPython会提供文本帮助，其第一部分如下：

```
IPython -- An enhanced Interactive Python
=========================================

IPython offers a combination of convenient shell features,
special commands and a history mechanism for both input
(command history) and output (results caching, similar
to Mathematica). It is intended to be a fully compatible
replacement for the standard Python interpreter, while
offering vastly improved functionality and flexibility.
```

### PYTHON安装

在下载任何东西之前，请检查你的机器上是否已经安装了Python（如果你使用的是MacBook或Linux机器，这很有可能），方法是在命令shell中输入以下命令：

```
python -V
```

本书中使用的MacBook的输出如下：

```
Python 3.9.1
```

> 注意：在你的机器上安装Python 3.9（或尽可能接近此版本），这样你将拥有与本书中用于测试Python文件的相同版本的Python。

如果你需要在你的机器上安装Python，请导航到Python主页并选择下载链接，或直接导航到此网站：

```
http://www.python.org/download/
```

此外，PythonWin可用于Windows，其主页在此：

```
http://www.cgl.ucsf.edu/Outreach/pc204/pythonwin.html
```

使用任何可以创建、编辑和保存Python脚本的文本编辑器，并将它们保存为纯文本文件（不要使用Microsoft Word）。在你的机器上安装并配置好Python后，你就可以开始使用本书中的Python脚本了。

### 设置PATH环境变量（仅限Windows）

PATH环境变量指定一个目录列表，每当你在命令行中指定可执行程序时，都会搜索这些目录。以下URL提供了一个有用的指南，用于设置你的环境，以便Python可执行文件在每个命令shell中都可用：

```
http://www.blog.pythonlibrary.org/2011/11/24/python-101-setting-up-python-on-windows/
```

### 在你的机器上启动Python

有三种不同的方式启动Python：

- 使用Python交互式解释器。
- 从命令行启动Python脚本。
- 使用IDE。

下一节将向你展示如何从命令行启动Python解释器，本章后面你将学习如何从命令行启动脚本以及关于IDE的知识。

> 注意：本书的重点是从命令行启动Python脚本或在Python解释器中输入代码。

### Python交互式解释器

通过打开命令shell并输入以下命令，从命令行启动交互式解释器：

```
python
```

你将看到以下提示符（或类似的内容）：

```
Python 3.9.1 (v3.9.1:1e5d33e9b9, Dec 7 2020, 12:44:01)
[Clang 12.0.0 (clang-1200.0.32.27)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

现在在提示符处输入表达式2 + 7：

```
>>> 2 + 7
```

Python显示以下结果：

```
9
>>>
```

输入`quit()`退出Python shell。
你可以通过在命令行中以“python”一词开头来启动任何Python脚本。例如，如果你有一个包含命令的脚本`myscript.py`，请按如下方式启动脚本：

```
python myscript.py
```

作为一个简单的说明，假设脚本`myscript.py`包含以下代码：

```
print('Hello World from Python')
print('2 + 7 = ', 2+7)
```

当你启动前面的脚本时，你将看到以下输出：

```
Hello World from Python
2 + 7 = 9
```

### PYTHON标识符

*标识符*是变量、函数、类、模块或其他Python对象的名称，有效的标识符符合以下规则：

- 以字母A到Z或a到z或下划线（_）开头
- 零个或多个字母、下划线和数字（0到9）

> **注意** *Python标识符不能包含诸如@、$和%之类的字符。*

Python是一种区分大小写的语言，因此`Abc`和`abc`在Python中是不同的标识符。此外，Python有以下命名约定：

- 类名以大写字母开头，所有其他标识符以小写字母开头
- 初始下划线用于私有标识符。
- 两个初始下划线用于强私有标识符。

具有两个初始下划线和两个尾随下划线字符的Python标识符表示语言定义的特殊名称。

### 行、缩进和多行注释

与其他编程语言（如Java或Objective-C）不同，Python使用缩进而不是花括号来表示代码块。代码块中的缩进必须一致，如下所示：

```
if True:
    print("ABC")
    print("DEF")
else:
    print("ABC")
    print("DEF")
```

Python中的多行语句可以以换行符或反斜杠（“\”）字符结束，如下所示：

```
total = x1 + \
        x2 + \
        x3
```

显然，你可以将x1、x2和x3放在同一行，因此没有理由使用三行分开；但是，此功能在你需要添加一组不适合单行的变量时可用。
你可以通过使用分号（“;”）分隔每个语句来在一行中指定多个语句，如下所示：

```
a=10; b=5; print(a); print(a+b)
```

前面代码片段的输出如下：

```
10
15
```

> **注意** *在Python中不鼓励使用分号和续行符。*

### PYTHON中的引号和注释

Python允许单引号（'）、双引号（"）和三引号（'''或"""）用于字符串字面量，只要它们在字符串的开头和结尾匹配。你可以使用三引号表示跨越多行的字符串。以下示例是合法的Python字符串：

```
word = 'word'
line = "This is a sentence."
para = """This is a paragraph. This paragraph contains
more than one sentence."""
```

以字母“r”（表示“原始”）开头的字符串字面量将所有内容视为字面字符，并“转义”元字符的含义，如下所示：

```
a1 = r'\n'
a2 = r'\r'
a3 = r'\t'
print('a1:',a1,'a2:',a2,'a3:',a3)
```

前面代码块的输出如下：

```
a1: \n a2: \r a3: \t
```

你可以在一对双引号中嵌入单引号（反之亦然）以显示单引号或双引号。实现相同结果的另一种方法是在单引号或双引号前加上反斜杠（“\”）字符。以下代码块说明了这些技术：

```
b1 = '"'
b2 = "'"
b3 = '\''
b4 = '"'
print('b1:',b1,'b2:',b2)
print('b3:',b3,'b4:',b4)
```

前面代码块的输出如下：

```
b1: ' b2: "
b3: ' b4: "
```

不在字符串字面量中的井号（#）是表示注释开始的字符。此外，#之后直到物理行末尾的所有字符都是注释的一部分（并被Python解释器忽略）。考虑以下代码块：

```
#!/usr/bin/python
# First comment
print("Hello, Python!")  # second comment
```

这将产生以下结果：

```
Hello, Python!
```

注释可以跟在语句或表达式之后，位于同一行：

```
name = "Tom Jones" # 这也是注释
```

你可以按如下方式注释多行：

```
# 这是注释一
# 这是注释二
# 这是注释三
```

Python 中的空行是指仅包含空白字符、注释或两者兼有的行。

### 将代码保存在模块中

之前你已经了解了如何从命令行启动 Python 解释器，然后输入命令。然而，你在 Python 解释器中输入的所有内容仅对当前会话有效：如果你退出解释器，然后再次启动解释器，你之前的定义将不再有效。幸运的是，Python 允许你将代码存储在文本文件中，这将在下一节中讨论。

Python 中的*模块*是一个包含 Python 语句的文本文件。在上一节中，你已经了解了解释器如何让你测试代码片段，这些片段的定义仅对当前会话有效。如果你想保留这些代码片段和其他定义，请将它们放在一个文本文件中，这样你就可以在解释器之外执行这些代码。

当模块首次被导入时，Python 程序中最外层的语句将从上到下执行，这将设置其变量和函数。

Python 模块可以直接从命令行运行，如下所示：

```
python first.py
```

作为示例，将以下两条语句放入一个名为 first.py 的文本文件中：

```
x = 3
print(x)
```

现在输入以下命令：

```
python first.py
```

上述命令的输出是 3，这与从解释器执行上述代码的结果相同。

当模块被直接运行时，特殊变量 `__name__` 会被设置为 `__main__`。你经常会看到模块中出现以下类型的代码：

```
if __name__ == '__main__':
    # 在这里做一些事情
    print('直接运行')
```

上述代码片段使 Python 能够确定模块是从命令行启动的，还是被导入到另一个模块中。

### Python 中的一些标准模块

Python 标准库提供了许多可以简化你自己的脚本的模块。标准库模块列表位于 http://www.python.org/doc/。

一些最重要的模块包括 `cgi`、`math`、`os`、`pickle`、`random`、`re`、`socket`、`sys`、`time` 和 `urllib`。

本书中的代码示例使用了 `math`、`os`、`random`、`re`、`socket`、`sys`、`time` 和 `urllib` 模块。你需要导入这些模块才能在代码中使用它们。例如，以下代码块展示了如何导入 4 个标准 Python 模块：

```
import datetime
import re
import sys
import time
```

本书中的代码示例会导入上述一个或多个模块，以及其他 Python 模块。

### help() 和 dir() 函数

在互联网上搜索与 Python 相关的主题通常会返回许多包含有用信息的链接。或者，你可以查看官方 Python 文档网站：docs.python.org。

此外，Python 提供了 `help()` 和 `dir()` 函数，可以从解释器中访问。`help()` 函数显示文档字符串，而 `dir()` 函数显示已定义的符号。

例如，如果你输入 `help(sys)`，你将看到 `sys` 模块的文档，而 `dir(sys)` 则显示已定义符号的列表。

在解释器中输入以下命令以显示 Python 中与字符串相关的方法：

```
>>> dir(str)
```

上述命令生成以下输出：

```
['__add__', '__class__', '__contains__', '__delattr__',
'__doc__', '__eq__', '__format__', '__ge__', '__
getattribute__', '__getitem__', '__getnewargs__', '__
getslice__', '__gt__', '__hash__', '__init__', '__le__',
'__len__', '__lt__', '__mod__', '__mul__', '__ne__',
'__new__', '__reduce__', '__reduce_ex__', '__repr__',
'__rmod__', '__rmul__', '__setattr__', '__sizeof__',
'__str__', '__subclasshook__', '_formatter_field_name_
split', '_formatter_parser', 'capitalize', 'center',
'count', 'decode', 'encode', 'endswith', 'expandtabs',
'find', 'format', 'index', 'isalnum', 'isalpha', 'isdigit',
'islower', 'isspace', 'istitle', 'isupper', 'join',
'ljust', 'lower', 'lstrip', 'partition', 'replace',
'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit',
'rstrip', 'split', 'splitlines', 'startswith', 'strip',
'swapcase', 'title', 'translate', 'upper', 'zfill']
```

上述列表为你提供了一个内置函数的汇总“转储”（包括本章后面讨论的一些函数）。虽然 `max()` 函数显然返回其参数的最大值，但其他函数如 `filter()` 或 `map()` 的目的并不立即显现（除非你在其他编程语言中使用过它们）。上述列表为你提供了一个起点，可以进一步了解本章未讨论的各种 Python 内置函数。

请注意，虽然 `dir()` 不列出内置函数和变量的名称，但你可以从标准模块 `__builtin__` 中获取此信息，该模块会自动以 `__builtins__` 的名称导入：

```
>>> dir(__builtins__)
```

以下命令展示了如何获取有关某个函数的更多信息：

```
help(str.lower)
```

上述命令的输出如下：

```
Help on method_descriptor:

lower(...)
    S.lower() -> string

    返回字符串 S 的小写副本。
(END)
```

当你需要有关特定函数或模块的更多信息时，请查阅在线文档，并尝试使用 `help()` 和 `dir()`。

### 编译时和运行时代码检查

Python 执行一些编译时检查，但大多数检查（包括类型、名称等）是*延迟*到代码执行时才进行的。因此，如果你的 Python 代码引用了一个不存在的用户定义函数，代码将成功编译。事实上，*只有*当代码执行路径引用了不存在的函数时，代码才会因异常而失败。

一个简单的例子是考虑以下函数 `myFunc`，它引用了一个名为 `DoesNotExist` 的不存在的函数：

```
def myFunc(x):
    if x == 3:
        print(DoesNotExist(x))
    else:
        print('x: ', x)
```

当使用值 3 调用 `myFunc()` 时，“if”条件为真，此时 `print()` 语句将失败，因为 `DoesNotExist()` 不存在。

在第 2 章中，你将学习如何定义和调用用户定义函数，以及 Python 中局部变量与全局变量之间区别的解释。

既然你已经理解了一些基本概念（例如如何使用 Python 解释器）以及如何启动你的自定义模块，下一节将讨论基本数据类型。

### 简单数据类型

Python 支持基本数据类型，例如数字（整数、浮点数和指数）、字符串和日期。Python 还支持更复杂的数据类型，例如列表（或数组）、元组和字典，所有这些都将在第 3 章中讨论。接下来的几节将讨论一些 Python 基本数据类型，以及展示如何对这些数据类型执行各种操作的代码片段。

### 处理数字

Python 提供了算术运算来以类似于其他编程语言的直接方式操作数字。以下示例涉及整数的算术运算：

```
>>> 2+2
4
>>> 4/3
1
>>> 3*8
24
```

以下示例将数字赋给两个变量并计算它们的乘积：

```
>>> x = 4
>>> y = 7
>>> x * y
28
```

以下示例演示了涉及整数的算术运算：

```
>>> 2+2
4
>>> 4/3
1
>>> 3*8
24
```

请注意，两个整数的除法（"/"）实际上是截断，只保留整数结果。以下示例将浮点数转换为指数形式：

```
>>> fnum = 0.00012345689000007
>>> "%.14e"%fnum
'1.234568900000070e-04'
```

你可以使用 `int()` 函数和 `float()` 函数将字符串转换为数字：

```
word1 = "123"
word2 = "456.78"
var1 = int(word1)
var2 = float(word2)
print("var1: ",var1," var2: ",var2)
```

上述代码块的输出如下：

```
var1:  123  var2:  456.78
```

或者，你可以使用 `eval()` 函数：

```
word1 = "123"
word2 = "456.78"
var1 = eval(word1)
var2 = eval(word2)
print("var1: ",var1," var2: ",var2)
```

如果你尝试转换一个不是有效整数或浮点数的字符串，Python 会引发异常，因此建议将你的代码放在 `try/except` 块中。

#### 处理其他进制

Python 中的数字默认是十进制（基数为 10），但你可以轻松地将数字转换为其他进制。例如，以下代码块将变量 x 初始化为值 1234，然后以二进制、八进制和十六进制显示该数字：

```
>>> x = 1234
>>> bin(x)
'0b10011010010'
>>> oct(x)
'0o2322'
>>> hex(x)
'0x4d2'
```

如果想抑制 `0b`、`0o` 或 `0x` 前缀，可以使用 `format()` 函数，如下所示：

```
>>> format(x, 'b')
'10011010010'
>>> format(x, 'o')
'2322'
>>> format(x, 'x')
'4d2'
```

负整数会显示负号：

```
>>> x = -1234
>>> format(x, 'b')
'-10011010010'
>>> format(x, 'x')
'-4d2'
```

#### chr() 函数

`chr()` 函数接受一个正整数作为参数，并将其转换为对应的字母值（如果存在）。字母 A 到 Z 的十进制表示为 65 到 91（对应十六进制 41 到 5b），小写字母 a 到 z 的十进制表示为 97 到 122（十六进制 61 到 7b）。

以下是使用 `chr()` 函数打印大写字母 A 的示例：

```
>>> x = chr(65)
>>> x
'A'
```

以下代码块打印一系列整数的 ASCII 值：

```
result = ""
for x in range(65, 90):
    print(x, chr(x))
    result = result + chr(x) + ' '
print("result: ", result)
```

> 注意 Python 2 使用 ASCII 字符串，而 Python 3 使用 Unicode。

你可以用以下代码行表示一个字符范围：

```
for x in range(65, 90):
```

然而，以下等效的代码片段更直观：

```
for x in range(ord('A'), ord('Z')):
```

如果想显示小写字母的结果，请将前面的范围从 (65, 91) 改为以下任一语句：

```
for x in range(97, 123):
for x in range(ord('a'), ord('z')):
```

#### round() 函数

```
>>> round(1.23, 1)
1.2
>>> round(-3.42, 1)
-3.4
```

#### 数字格式化

Python 允许你在打印十进制数字时指定精度的小数位数，如下所示：

```
>>> x = 1.23456
>>> format(x, '0.2f')
'1.23'
>>> format(x, '0.3f')
'1.235'
>>> 'value is {:0.3f}'.format(x)
'value is 1.235'
>>> from decimal import Decimal
>>> a = Decimal('4.2')
>>> b = Decimal('2.1')
>>> a + b
Decimal('6.3')
>>> print(a + b)
6.3
>>> (a + b) == Decimal('6.3')
True
>>> x = 1234.56789
>>> # 两位小数精度
>>> format(x, '0.2f')
'1234.57'
>>> # 右对齐，宽度10，一位小数精度
>>> format(x, '>10.1f')
'    1234.6'
>>> # 左对齐
>>> format(x, '<10.1f')
'1234.6     '
>>> # 居中对齐
>>> format(x, '^10.1f')
'  1234.6   '
>>> # 包含千位分隔符
>>> format(x, ',')
'1,234.56789'
>>> format(x, '0,.1f')
'1,234.6'
```

#### 处理分数

Python 支持 `Fraction()` 函数（定义在 `fractions` 模块中），它接受两个整数作为参数，分别表示分数的分子和分母（分母不能为零）。以下是一些定义和操作分数的示例：

```
>>> from fractions import Fraction
>>> a = Fraction(5, 4)
>>> b = Fraction(7, 16)
>>> print(a + b)
27/16
>>> print(a * b)
35/64
>>> # 获取分子/分母
>>> c = a * b
>>> c.numerator
35
>>> c.denominator
64
>>> # 转换为浮点数
>>> float(c)
0.546875
>>> # 限制分母的值
>>> print(c.limit_denominator(8))
4
>>> # 将浮点数转换为分数
>>> x = 3.75
>>> y = Fraction(*x.as_integer_ratio())
>>> y
Fraction(15, 4)
```

在深入探讨处理字符串的代码示例之前，下一节将简要讨论 Unicode 和 UTF-8，两者都是字符编码。

#### UNICODE 和 UTF-8

Unicode 字符串由一系列介于 0 到 0x10ffff 之间的数字组成，每个数字代表一组字节。*编码*是将 Unicode 字符串转换为字节序列的方式。在各种编码中，UTF-8（“Unicode 转换格式”）可能是最常见的，也是许多系统的默认编码。UTF-8 中的数字 8 表示编码使用 8 位数字，而 UTF-16 使用 16 位数字（但这种编码不太常见）。

ASCII 字符集是 UTF-8 的子集，因此有效的 ASCII 字符串可以作为 UTF-8 字符串读取，无需重新编码。此外，Unicode 字符串可以转换为 UTF-8 字符串。

#### 处理 UNICODE

Python 支持 Unicode，这意味着你可以渲染不同语言的字符。Unicode 数据可以像字符串一样存储和操作。通过在字符串前加上字母 u 来创建 Unicode 字符串，如下所示：

```
>>> u'Hello from Python!'
u'Hello from Python!'
```

可以通过指定 Unicode 值将特殊字符包含在字符串中。例如，以下 Unicode 字符串在字符串中嵌入了一个空格（其 Unicode 值为 0x0020）：

```
>>> u'Hello\u0020from Python!'
u'Hello from Python!'
```

清单 1.1 显示了 `unicode1.py` 的内容，该文件演示了如何显示日语字符串和中文（普通话）字符串。

##### 清单 1.1：unicode1.py

```
chinese1 = u'\u5c07\u63a2\u8a0e HTML5 \u53ca\u5176\u4ed6'
hiragana = u'D3 \u306F \u304B\u3063\u3053\u3043 \u3043 \u3067\u3059!'

print('Chinese:', chinese1)
print('Hiragana:', hiragana)
```

清单 1.1 的输出如下：

```
Chinese: 將探討 HTML5 及其他
Hiragana: D3 は かっこいい です!
```

本章的下一部分将向你展示如何使用内置的 Python 函数“切片和拼接”文本字符串。

### 处理字符串

你可以使用“+”运算符连接两个字符串。以下示例打印一个字符串，然后连接两个单字母字符串：

```
>>> 'abc'
'abc'
>>> 'a' + 'b'
'ab'
```

你可以使用“+”或“*”来连接相同的字符串，如下所示：

```
>>> 'a' + 'a' + 'a'
'aaa'
>>> 'a' * 3
'aaa'
```

你可以将字符串赋值给变量，并使用 `print()` 命令打印它们：

```
>>> print('abc')
abc
>>> x = 'abc'
>>> print(x)
abc
>>> y = 'def'
>>> print(x + y)
abcdef
```

你可以“解包”字符串的字母并将它们赋值给变量，如下所示：

```
>>> str = "World"
>>> x1, x2, x3, x4, x5 = str
>>> x1
'W'
>>> x2
'o'
>>> x3
'r'
>>> x4
'l'
>>> x5
'd'
```

前面的代码片段向你展示了提取文本字符串中的字母是多么容易，在第 3 章中，你将学习如何“解包”其他数据结构。

你可以提取字符串的子字符串，如下例所示：

```
>>> x = "abcdef"
>>> x[0]
'a'
>>> x[-1]
'f'
>>> x[1:3]
'bc'
>>> x[0:2] + x[5:]
'abf'
```

但是，如果你尝试“减去”两个字符串，将会导致错误：

```
>>> 'a' - 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for -: 'str' and 'str'
```

`try/except` 结构使你能够优雅地处理上述类型的异常。

#### 比较字符串

你可以使用 `lower()` 和 `upper()` 方法分别将字符串转换为小写和大写，如下所示：

```
>>> 'Python'.lower()
'python'
>>> 'Python'.upper()
'PYTHON'
```

`lower()` 和 `upper()` 方法对于执行两个 ASCII 字符串的不区分大小写的比较很有用。清单 1.2 显示了 `compare.py` 的内容，该文件使用 `lower()` 函数比较两个 ASCII 字符串。

##### 清单 1.2：compare.py

```
x = 'Abc'
y = 'abc'

if(x == y):
    print('x and y: identical')
elif (x.lower() == y.lower()):
    print('x and y: case insensitive match')
else:
    print('x and y: different')
```

由于 x 包含混合大小写字母，而 y 包含小写字母，清单 1.2 显示以下输出：

```
x and y: different
```

#### 格式化字符串

Python 提供了 `string.ljust()`、`string.rjust()` 和 `string.center()` 函数，分别用于将文本字符串左对齐、右对齐和居中对齐。正如你在前面一节中看到的，Python 还提供了 `format()` 方法，用于高级插值功能。

现在在解释器中输入以下命令：

```
import string

str1 = 'this is a string'
print(string.ljust(str1, 10))
print(string.rjust(str1, 40))
print(string.center(str1, 40))
```

输出如下：

```
this is a string
                    this is a string
            this is a string
```

本章的下一部分将向你展示如何使用内置函数“切片和拼接”文本字符串。

#### 切片和拼接字符串

Python 允许你使用数组表示法提取字符串的子字符串（称为“切片”）。切片表示法是 `start:stop:step`，其中 start、stop 和 step 值是整数，分别指定起始值、结束值和增量值。Python 中切片的有趣之处在于，你可以使用值 -1，它从字符串的右侧而不是左侧开始操作。

以下是一些字符串切片的示例：

```python
text1 = "this is a string"
print('First 7 characters:', text1[0:7])
print('Characters 2-4:', text1[2:4])
print('Right-most character:', text1[-1])
print('Right-most 2 characters:', text1[-3:-1])
```

上述代码块的输出如下：

```
First 7 characters: this is
Characters 2-4: is
Right-most character: g
Right-most 2 characters: in
```

本章稍后，你将看到如何将一个字符串插入到另一个字符串的中间。

#### 测试数字和字母字符

Python 允许你检查字符串中的每个字符，然后测试该字符是真正的数字还是字母字符。本节为第4章讨论的正则表达式提供了预备知识。

清单1.3展示了 `char_types.py` 的内容，该文件说明了如何确定字符串是否包含数字或字符。如果你不熟悉清单1.3中的条件“if”语句，可以在第2章找到更详细的信息。

##### 清单 1.3: char_types.py

```python
str1 = "4"
str2 = "4234"
str3 = "b"
str4 = "abc"
str5 = "a1b2c3"

if(str1.isdigit()):
    print("this is a digit:", str1)

if(str2.isdigit()):
    print("this is a digit:", str2)

if(str3.isalpha()):
    print("this is alphabetic:", str3)

if(str4.isalpha()):
    print("this is alphabetic:", str4)

if(not str5.isalpha()):
    print("this is not pure alphabetic:", str5)

print("capitalized first letter:", str5.title())
```

清单1.3初始化了一些变量，接着是两个条件测试，使用 `isdigit()` 函数检查 `str1` 和 `str2` 是否为数字。清单1.3的下一部分使用 `isalpha()` 函数检查 `str3`、`str4` 和 `str5` 是否为字母字符串。清单1.3的输出如下：

```
this is a digit: 4
this is a digit: 4234
this is alphabetic: b
this is alphabetic: abc
this is not pure alphabetic: a1b2c3
capitalized first letter: A1B2C3
```

#### 在其他字符串中搜索和替换字符串

Python 提供了在第二个文本字符串中搜索和替换字符串的方法。清单1.4展示了 `find_pos1.py` 的内容，向你展示如何使用 `find` 函数在一个字符串中搜索另一个字符串的出现位置。

##### 清单 1.4: find_pos1.py

```python
item1 = 'abc'
item2 = 'Abc'
text = 'This is a text string with abc'

pos1 = text.find(item1)
pos2 = text.find(item2)

print('pos1=', pos1)
print('pos2=', pos2)
```

清单1.4初始化了变量 `item1`、`item2` 和 `text`，然后在字符串 `text` 中搜索 `item1` 和 `item2` 内容的索引。`find()` 函数返回第一个成功匹配发生的列号；否则，如果匹配不成功，`find()` 函数返回 -1。

运行清单1.4的输出如下：

```
pos1= 27
pos2= -1
```

除了 `find()` 方法，当你想测试一个元素是否存在时，可以使用 `in` 运算符，如下所示：

```python
>>> lst = [1,2,3]
>>> 1 in lst
True
```

清单1.5展示了 `replace1.py` 的内容，向你展示如何用另一个字符串替换一个字符串。

##### 清单 1.5: replace1.py

```python
text = 'This is a text string with abc'
print('text:', text)
text = text.replace('is a', 'was a')
print('text:', text)
```

清单1.5首先初始化变量 `text`，然后打印其内容。清单1.5的下一部分在字符串 `text` 中将“is a”的出现替换为“was a”，然后打印修改后的字符串。运行清单1.5的输出如下：

```
text: This is a text string with abc
text: This was a text string with abc
```

#### 移除前导和尾随字符

Python 提供了 `strip()`、`lstrip()` 和 `rstrip()` 函数来移除文本字符串中的字符。清单1.6展示了 `remove1.py` 的内容，向你展示如何搜索一个字符串。

##### 清单 1.6: remove1.py

```python
text = '   leading and trailing white space   '
print('text1:', 'x', text, 'y')

text = text.lstrip()
print('text2:', 'x', text, 'y')

text = text.rstrip()
print('text3:', 'x', text, 'y')
```

清单1.6首先将字母 x 与变量 `text` 的内容连接起来，然后打印结果。清单1.6的第二部分移除字符串 `text` 中的前导空格，然后将结果附加到字母 x。清单1.6的第三部分移除字符串 `text` 中的尾随空格（注意前导空格已被移除），然后将结果附加到字母 x。

运行清单1.6的输出如下：

```
text1: x   leading and trailing white space   y
text2: x leading and trailing white space   y
text3: x leading and trailing white space y
```

如果你想移除文本字符串内部的多余空格，请使用 `replace()` 函数，如前一节所述。以下示例说明了如何实现这一点，其中还包含了 `re` 模块，作为你将在第4章学习内容的“预览”：

```python
import re
text = 'a    b'
a = text.replace(' ', '')
b = re.sub('\s+', ' ', text)

print(a)
print(b)
```

结果如下：

```
ab
a b
```

第2章将向你展示如何使用 `join()` 函数移除文本字符串中的多余空格。

#### 打印不带换行符的文本

如果你需要在多个 `print()` 语句输出的对象之间抑制空格和换行符，可以使用连接或 `write()` 函数。

第一种技术是在打印结果之前，使用 `str()` 函数连接每个对象的字符串表示。例如，在 Python 中运行以下语句：

```python
x = str(9)+str(0xff)+str(-3.1)
print('x: ', x)
```

输出如下：

```
x:  9255-3.1
```

上一行包含了数字 9 和 255（即十六进制数 `0xff` 的十进制值）以及 -3.1 的连接。

顺便说一下，你可以将 `str()` 函数与模块和用户定义的类一起使用。一个涉及 Python 内置模块 `sys` 的例子如下：

```python
>>> import sys
>>> print(str(sys))
<module 'sys' (built-in)>
```

以下代码片段说明了如何使用 `write()` 函数显示字符串：

```python
import sys
write = sys.stdout.write
write('123')
write('123456789')
```

输出如下：

```
123123456789
```

#### 文本对齐

Python 提供了 `ljust()`、`rjust()` 和 `center()` 方法用于对齐文本。`ljust()` 和 `rjust()` 函数分别对文本字符串进行左对齐和右对齐，而 `center()` 函数将字符串居中。以下代码块中显示了一个示例：

```python
text = 'Hello World'
text.ljust(20)
'Hello World       '
>>> text.rjust(20)
'       Hello World'
>>> text.center(20)
'    Hello World    '
```

你可以使用 `format()` 函数来对齐文本。使用 `<`、`>` 或 `^` 字符，以及所需的宽度，分别用于右对齐、左对齐和居中文本。以下示例说明了如何指定文本对齐方式：

```python
>>> format(text, '>20')
'         Hello World'
>>>
>>> format(text, '<20')
'Hello World         '
>>>
>>> format(text, '^20')
'    Hello World     '
>>>
```

### 处理日期

Python 提供了丰富的日期相关函数。清单1.7展示了脚本 `date_time2.py` 的内容，该脚本显示了各种日期相关的值，例如当前日期和时间；星期几、月份和年份；以及自纪元以来的秒数。

#### 清单 1.7: date_time2.py

```python
import time
import datetime

print("Time in seconds since the epoch: %s" %time.time())
print("Current date and time: " , datetime.datetime.now())
print("Or like this: " ,datetime.datetime.now().strftime("%y-%m-%d-%H-%M"))

print("Current year: ", datetime.date.today().strftime("%Y"))
print("Month of year: ", datetime.date.today().strftime("%B"))
print("Week number of the year: ", datetime.date.today().strftime("%W"))
print("Weekday of the week: ", datetime.date.today().strftime("%w"))
print("Day of year: ", datetime.date.today().strftime("%j"))
print("Day of the month : ", datetime.date.today().strftime("%d"))
print("Day of week: ", datetime.date.today().strftime("%A"))
```

清单1.8展示了运行清单1.7中代码生成的输出。

#### 清单 1.8 datetime2.out

```
Time in seconds since the epoch: 1375144195.66
Current date and time: 2013-07-29 17:29:55.664164
Or like this: 13-07-29-17-29
Current year: 2013
Month of year: July
Week number of the year: 30
Weekday of the week: 1
Day of year: 210
Day of the month : 29
Day of week: Monday
```

Python 允许你对日期相关的值执行算术计算，如以下代码块所示：

```python
>>> from datetime import timedelta
>>> a = timedelta(days=2, hours=6)
>>> b = timedelta(hours=4.5)
>>> c = a + b
>>> c.days
2
>>> c.seconds
37800
>>> c.seconds / 3600
10.5
>>> c.total_seconds() / 3600
58.5
```

#### 将字符串转换为日期

清单1.9展示了 `string2date.py` 的内容，该文件说明了如何将字符串转换为日期，以及如何计算两个日期之间的差值。

##### 清单 1.9: string2date.py

```python
from datetime import datetime

text = '2024-08-13'
y = datetime.strptime(text, '%Y-%m-%d')
```

z = datetime.now()
diff = z - y
print('Date difference:', diff)

清单 1.9 的输出如下所示：

```
Date difference: -210 days, 18:58:40.197130
```

### PYTHON 中的异常处理

与 JavaScript 不同，在 Python 中你不能将一个数字和一个字符串相加。然而，你可以使用 Python 中的 `try/except` 结构来检测非法操作，这类似于 JavaScript 和 Java 等语言中的 `try/catch` 结构。

一个 `try/except` 代码块的示例如下：

```
try:
    x = 4
    y = 'abc'
    z = x + y
except:
    print('cannot add incompatible types:', x, y)
```

当你运行前面的代码时，`except` 代码块中的 `print()` 语句会被执行，因为变量 `x` 和 `y` 的类型不兼容。

在本章前面，你也看到了两个字符串相减会抛出异常：

```
>>> 'a' - 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for -: 'str' and 'str'
```

处理这种情况的一个简单方法是使用 `try/except` 代码块：

```
>>> try:
...     print('a' - 'b')
... except TypeError:
...     print('TypeError exception while trying to subtract two strings')
... except:
...     print('Exception while trying to subtract two strings')
...
```

前面代码块的输出如下：

```
TypeError exception while trying to subtract two strings
```

如你所见，前面的代码块指定了更细粒度的异常类型 `TypeError`，随后是一个通用的 `except` 代码块，用于处理 Python 代码执行过程中可能发生的其他所有异常。这种风格类似于 Java 代码中的异常处理。清单 1.10 展示了 `exception1.py` 的内容，说明了如何处理各种类型的异常。

#### 清单 1.10：exception1.py

```
import sys

try:
    f = open('myfile.txt')
    s = f.readline()
    i = int(s.strip())
except IOError as err:
    print("I/O error: {0}".format(err))
except ValueError:
    print("Could not convert data to an integer.")
except:
    print("Unexpected error:", sys.exc_info()[0])
    raise
```

清单 1.10 包含一个 `try` 代码块，后面跟着三个 `except` 语句。如果 `try` 代码块中发生错误，第一个 `except` 语句会与发生的异常类型进行比较。如果匹配，则执行后续的 `print()` 语句，然后程序终止。如果不匹配，则对第二个 `except` 语句执行类似的测试。如果两个 `except` 语句都不匹配该异常，则第三个 `except` 语句处理该异常，这包括打印一条消息，然后“引发”一个异常。请注意，你也可以在单个语句中指定多个异常类型，如下所示：

```
except (NameError, RuntimeError, TypeError):
    print('One of three error types occurred')
```

前面的代码块更紧凑，但你不知道发生了三种错误类型中的哪一种。Python 允许你定义自定义异常，但这个主题超出了本书的范围。

### 处理用户输入

Python 允许你通过 `input()` 函数或 `raw_input()` 函数从命令行读取用户输入。通常，你将用户输入赋值给一个变量，该变量将包含用户从键盘输入的所有字符。当用户按下 `<return>` 键时，用户输入终止（该键包含在输入字符中）。清单 1.11 展示了 `user_input1.py` 的内容，该脚本提示用户输入姓名，然后使用插值显示响应。

#### 清单 1.11：user_input1.py

```
userInput = input("Enter your name: ")
print ("Hello %s, my name is Python" % userInput)
```

清单 1.11 的输出如下（假设用户输入了单词 Dave）：

```
Hello Dave, my name is Python
```

清单 1.11 中的 `print()` 语句使用了通过 `%s` 进行的字符串插值，它将 `%` 符号后面的变量的值替换进去。当你想要指定在运行时确定的内容时，这个功能显然很有用。

用户输入可能导致异常（取决于你的代码执行的操作），因此包含异常处理代码非常重要。

清单 1.12 展示了 `user_input2.py` 的内容，该脚本提示用户输入一个字符串，并尝试在 `try/except` 代码块中将该字符串转换为数字。

#### 清单 1.12：user_input2.py

```
userInput = input("Enter something: ")

try:
    x = 0 + eval(userInput)
    print('you entered the number:', userInput)
except:
    print(userInput, 'is a string')
```

清单 1.12 将数字 `0` 与用户输入转换为数字的结果相加。如果转换成功，则显示包含用户输入的消息。如果转换失败，`except` 代码块包含一个 `print()` 语句，显示一条消息。

> 注意：此代码示例使用了 `eval()` 函数，应避免使用，以确保你的代码不会执行任意（且可能具有破坏性的）命令。

清单 1.13 展示了 `user_input3.py` 的内容，该脚本提示用户输入两个数字，并尝试在一对 `try/except` 代码块中计算它们的和。

#### 清单 1.13：user_input3.py

```
sum = 0

msg = 'Enter a number:'
val1 = input(msg)

try:
    sum = sum + eval(val1)
except:
    print(val1, 'is a string')

msg = 'Enter a number:'
val2 = input(msg)

try:
    sum = sum + eval(val2)
except:
    print(val2, 'is a string')

print('The sum of', val1, 'and', val2, 'is', sum)
```

清单 1.13 包含两个 `try` 代码块，每个代码块后面都跟着一个 `except` 语句。第一个 `try` 代码块尝试将用户提供的第一个数字加到变量 `sum` 上，第二个 `try` 代码块尝试将用户提供的第二个数字加到先前输入的数字上。如果任一输入字符串不是有效的数字，则会出现错误消息；如果两者都是有效的数字，则显示一条包含输入数字及其和的消息。请务必阅读本章前面提到的关于 `eval()` 函数的注意事项。

### 命令行参数

Python 提供了一个 `getopt` 模块来解析命令行选项和参数，而 `sys` 模块通过 `sys.argv` 提供对任何命令行参数的访问。这有两个目的：

- `sys.argv` 是命令行参数的列表。
- `len(sys.argv)` 是命令行参数的数量。

这里，`sys.argv[0]` 是程序名称，因此如果程序名为 `test.py`，它与 `sys.argv[0]` 的值匹配。
现在你可以在命令行上为 Python 程序提供输入值，而不是通过提示用户输入来提供输入值。
例如，考虑下面显示的脚本 `test.py`：

```
#!/usr/bin/python
import sys
print('Number of arguments:', len(sys.argv), 'arguments')
print('Argument List:', str(sys.argv))
```

现在按如下方式运行上述脚本：

```
python test.py arg1 arg2 arg3
```

这将产生以下结果：

```
Number of arguments: 4 arguments.
Argument List: ['test.py', 'arg1', 'arg2', 'arg3']
```

从命令行指定输入值的能力提供了有用的功能。例如，假设你有一个自定义的 Python 类，其中包含 `add` 和 `subtract` 方法，用于对一对数字进行加法和减法。你可以使用命令行参数来指定在一对数字上执行哪个方法，如下所示：

```
python MyClass add 3 5
python MyClass subtract 3 5
```

此功能非常有用，因为你可以以编程方式执行 Python 类中的不同方法，这意味着你也可以为你的代码编写单元测试。阅读第 8 章以了解如何创建自定义类。清单 1.14 展示了 `hello.py` 的内容，向你展示如何使用 `sys.argv` 来检查命令行参数的数量。

#### 清单 1.14：hello.py

```
import sys

def main():
    if len(sys.argv) >= 2:
        name = sys.argv[1]
    else:
        name = 'World'
    print('Hello', name)

# Standard boilerplate to invoke the main() function
if __name__ == '__main__':
    main()
```

清单 1.14 定义了 `main()` 函数，该函数检查命令行参数的数量：如果该值至少为 2，则将变量 `name` 赋值为第二个参数的值（第一个参数是 `hello.py`），否则将 `name` 赋值为 `Hello`。然后 `print()` 语句打印变量 `name` 的值。清单 1.14 的最后部分使用条件逻辑来确定是否执行 `main()` 函数。

### 总结

本章向你展示了如何处理数字并对数字执行算术运算，然后你学习了如何处理字符串和使用字符串操作。你还学习了如何使用 `try/except` 结构来处理 Python 代码中可能发生的异常。下一章将向你介绍 NumPy，以及展示 NumPy 各种功能的代码示例。

## 第2章

### NUMPY 简介

本章将快速介绍 Python 的 NumPy 库，它不仅为“常规”Python 脚本，也为基于 Python 的 TensorFlow 脚本提供了非常实用的功能。例如，你将看到包含循环、数组和列表的 NumPy 代码示例。你还将学习点积、`reshape()` 方法（非常有用！）、如何使用 Matplotlib 绘图（第4章将详细讨论）以及线性回归的示例。

本章第一部分简要讨论了 NumPy 及其一些有用的功能。第二部分包含 NumPy 中数组操作的示例，并对比了列表和数组的一些相同 API。此外，你将看到计算数组元素的指数相关值（平方、立方等）是多么容易。

本章第二部分介绍了子范围，这在机器学习任务中提取数据集的部分数据时非常有用（且经常使用）。特别是，你将看到处理向量和数组的负（-1）子范围的代码示例，因为它们对向量和数组的解释方式不同。

本章第三部分深入探讨了其他 NumPy 方法，包括 `reshape()` 方法，这在处理图像文件时非常有用（且非常常见）：一些 TensorFlow API 需要将 (R, G, B) 值的二维数组转换为相应的一维向量。

本章第四部分深入探讨了线性回归、均方误差（MSE）以及如何使用 NumPy 的 `linspace()` API 计算 MSE。

#### 什么是 NUMPY？

NumPy 是一个 Python 库，提供了许多便捷的方法并提升了代码性能。NumPy 包含一个用于 Python 科学计算的核心库，具有高性能的多维数组和向量化数学函数，以及对线性代数和随机数的支持。
NumPy 以 MatLab 为模型，支持列表、数组等。NumPy 比 MatLab 更易于使用，并且在 TensorFlow 代码和 Python 代码中都非常常见。

##### 有用的 NUMPY 功能

NumPy 库包含 `ndarray` 对象，它封装了*多维*同质数据类型的数组。许多 `ndarray` 操作在编译代码中执行以提高性能。
NumPy 数组和标准 Python 序列之间存在重要差异。首先，NumPy 数组具有固定大小，而 Python 列表可以动态扩展。其次，NumPy 数组是同质的，这意味着 NumPy 数组中的元素必须具有相同的数据类型。第三，NumPy 数组支持对大量数据执行各种类型操作的更高效执行（并且需要更少的代码）。
既然你对 NumPy 有了大致的了解，让我们深入探讨一些示例，说明如何使用 NumPy 数组，这是下一节的主题。

#### 什么是 NUMPY 数组？

*数组*是一组连续的内存位置，用于存储数据。数组中的每个项目称为一个*元素*。数组中的元素数量称为数组的*维度*。一个典型的数组声明如下所示：
`arr1 = np.array([1,2,3,4,5])`
前面的代码片段将 `arr1` 声明为一个包含五个元素的数组，你可以通过 `arr1[0]` 到 `arr1[4]` 来访问它们。请注意，第一个元素的索引值为 0，第二个元素的索引值为 1，依此类推。因此，如果你声明一个包含 100 个元素的数组，那么第 100 个元素的索引值为 99。

> **注意** *NumPy 数组中的第一个位置的索引是 "0"。*

NumPy 将数组视为向量。数学运算是逐元素执行的。请记住以下区别：“加倍”一个数组会将每个元素*乘以* 2，而“加倍”一个列表会将列表*附加*到自身。
清单 2.1 显示了 `nparray1.py` 的内容，该文件演示了 NumPy 数组上的一些操作。

##### 清单 2.1：nparray1.py

```
import numpy as np

list1 = [1,2,3,4,5]
print(list1)

arr1 = np.array([1,2,3,4,5])
print(arr1)

list2 = [(1,2,3),(4,5,6)]
print(list2)

arr2 = np.array([(1,2,3),(4,5,6)])
print(arr2)
```

清单 2.1 定义了变量 `list1` 和 `list2`（它们是 Python 列表），以及变量 `arr1` 和 `arr2`（它们是数组），并打印它们的值。启动清单 2.1 的输出如下：

```
[1, 2, 3, 4, 5]
[1 2 3 4 5]
[(1, 2, 3), (4, 5, 6)]
[[1 2 3]
 [4 5 6]]
```

如你所见，Python 列表和 NumPy 数组都很容易定义。现在，我们准备看看列表和数组的一些循环操作。

#### 使用循环

清单 2.2 显示了 `loop1.py` 的内容，该文件演示了如何遍历 NumPy 数组和 Python 列表的元素。

##### 清单 2.2：loop1.py

```
import numpy as np

list = [1,2,3]
arr1 = np.array([1,2,3])

for e in list:
    print(e)

for e in arr1:
    print(e)
```

清单 2.2 初始化了变量 `list`（一个 Python 列表）和变量 `arr1`（一个 NumPy 数组）。清单 2.2 的下一部分包含两个循环，每个循环都遍历 `list` 和 `arr1` 中的元素。如你所见，两个循环的语法是相同的。启动清单 2.2 的输出如下：

```
1
2
3
1
2
3
```

#### 向数组追加元素 (1)

清单 2.3 显示了 `append1.py` 的内容，该文件演示了如何向 NumPy 数组和 Python 列表追加元素。

##### 清单 2.3：append1.py

```
import numpy as np

arr1 = np.array([1,2,3])

# these do not work:
#arr1.append(4)
#arr1 = arr1 + [5]

arr1 = np.append(arr1,4)
arr1 = np.append(arr1,[5])

for e in arr1:
    print(e)

arr2 = arr1 + arr1

for e in arr2:
    print(e)
```

清单 2.3 初始化了变量 `arr1`（一个 NumPy 数组），并初始化了 `arr2`（另一个 NumPy 数组）。启动清单 2.3 的输出如下：

```
1
2
3
4
5
2
4
6
8
10
```

#### 向数组追加元素 (2)

清单 2.4 显示了 `append2.py` 的内容，该文件演示了如何向 NumPy 数组和 Python 列表追加元素。

##### 清单 2.4：append2.py

```
for e in arr1:
    print(e)

arr1 = np.array([1,2,3])
arr1 = np.append(arr1,4)

arr2 = arr1 + arr1

for e in arr2:
    print(e)
```

清单 2.4 初始化了变量 `arr1`（一个 NumPy 数组）。请注意，NumPy 数组没有“append”方法：此方法通过 NumPy 本身提供。Python 列表和 NumPy 数组之间的另一个重要区别是，“+”运算符*连接* Python 列表，而此运算符*加倍* NumPy 数组中的元素。启动清单 2.4 的输出如下：

```
1
2
3
4
2
4
6
8
```

#### 乘法列表和数组

清单 2.5 显示了 `multiply1.py` 的内容，该文件演示了如何乘以 Python 列表和 NumPy 数组中的元素。

##### 清单 2.5：multiply1.py

```
import numpy as np

list1 = [1,2,3]
arr1  = np.array([1,2,3])
print('list:  ',list1)
print('arr1:  ',arr1)
print('2*list:',2*list)
print('2*arr1:',2*arr1)
```

清单 2.5 包含一个名为 `list` 的 Python 列表和一个名为 `arr1` 的 NumPy 数组。`print()` 语句显示 `list1` 和 `arr1` 的内容，以及 `list1` 和 `arr1` 加倍的结果。回想一下，“加倍” Python 列表与加倍 Python 数组是不同的，你可以在启动清单 2.5 的输出中看到这一点：

```
('list:  ', [1, 2, 3])
('arr1:  ', array([1, 2, 3]))
('2*list:', [1, 2, 3, 1, 2, 3])
('2*arr1:', array([2, 4, 6]))
```

#### 加倍列表中的元素

清单 2.6 显示了 `double_list1.py` 的内容，该文件演示了如何加倍 Python 列表中的元素。

##### 清单 2.6：double_list1.py

```
import numpy as np

list1 = [1,2,3]
list2 = []

for e in list1:
    list2.append(2*e)

print('list1:',list1)
print('list2:',list2)
```

清单 2.6 包含一个名为 `list1` 的 Python 列表和一个空的 Python 列表 `list2`。接下来的代码片段遍历 `list1` 的元素，并将它们附加到变量 `list2`。一对 `print()` 语句显示 `list1` 和 `list2` 的内容，以向你展示它们是相同的。启动清单 2.6 的输出如下：

```
('list: ', [1, 2, 3])
('list2:', [2, 4, 6])
```

#### 列表和指数

清单 2.7 显示了 `exponent_list1.py` 的内容，该文件演示了如何计算 Python 列表中元素的指数值。

##### 清单 2.7：exponent_list1.py

```
import numpy as np

list1 = [1,2,3]
list2 = []

for e in list1:
    list2.append(e*e) # e*e = squared

print('list1:',list1)
print('list2:',list2)
```

清单 2.7 包含一个名为 `list1` 的 Python 列表和一个空的 Python 列表 `list2`。接下来的代码片段遍历 `list1` 的元素，并将每个元素的平方附加到变量 `list2`。一对 `print()` 语句显示 `list1` 和 `list2` 的内容。启动清单 2.7 的输出如下：

```
('list1:', [1, 2, 3])
('list2:', [1, 4, 9])
```

#### 数组与指数

清单 2.8 展示了 `exponent_array1.py` 的内容，该示例演示了如何计算 NumPy 数组中元素的指数。

**清单 2.8：exponent_array1.py**

```python
import numpy as np

arr1 = np.array([1,2,3])
arr2 = arr1**2
arr3 = arr1**3

print('arr1:',arr1)
print('arr2:',arr2)
print('arr3:',arr3)
```

清单 2.8 包含一个名为 `arr1` 的 NumPy 数组，随后是两个名为 `arr2` 和 `arr3` 的 NumPy 数组。请注意 NumPy 数组 `arr2` 的初始化方式非常简洁，它直接使用了 `arr1` 中元素的平方，接着 NumPy 数组 `arr3` 使用了 `arr1` 中元素的立方进行初始化。三个 `print()` 语句分别显示了 `arr1`、`arr2` 和 `arr3` 的内容。运行清单 2.8 的输出如下：

```
('arr1:', array([1, 2, 3]))
('arr2:', array([1, 4, 9]))
('arr3:', array([ 1, 8, 27]))
```

#### 数学运算与数组

清单 2.9 展示了 `mathops_array1.py` 的内容，该示例演示了如何计算 NumPy 数组中元素的指数。

**清单 2.9：mathops_array1.py**

```python
import numpy as np

arr1 = np.array([1,2,3])
sqrt = np.sqrt(arr1)
log1 = np.log(arr1)
exp1 = np.exp(arr1)

print('sqrt:',sqrt)
print('log1:',log1)
print('exp1:',exp1)
```

清单 2.9 包含一个名为 `arr1` 的 NumPy 数组，随后是三个名为 `sqrt`、`log1` 和 `exp1` 的 NumPy 数组，它们分别使用 `arr1` 中元素的平方根、对数和指数值进行初始化。三个 `print()` 语句分别显示了 `sqrt`、`log1` 和 `exp1` 的内容。运行清单 2.9 的输出如下：

```
('sqrt:', array([1.        , 1.41421356, 1.73205081]))
('log1:', array([0.        , 0.69314718, 1.09861229]))
('exp1:', array([2.71828183, 7.3890561 , 20.08553692]))
```

#### 使用向量中的“-1”子范围

清单 2.10 展示了 `npsubarray2.py` 的内容，该示例演示了如何计算 NumPy 数组中元素的指数。

**清单 2.10：npsubarray2.py**

```python
import numpy as np

# -1 => "除最后一个元素外的所有元素"（行或列）

arr1 = np.array([1,2,3,4,5])
print('arr1:',arr1)
print('arr1[0:-1]:',arr1[0:-1])
print('arr1[1:-1]:',arr1[1:-1])
print('arr1[::-1]:', arr1[::-1]) # 反转！
```

清单 2.10 包含一个名为 `arr1` 的 NumPy 数组，随后是四个 `print()` 语句，每个语句显示 `arr1` 中不同的值子范围。运行清单 2.10 的输出如下：

```
('arr1:', array([1, 2, 3, 4, 5]))
('arr1[0:-1]:', array([1, 2, 3, 4]))
('arr1[1:-1]:', array([2, 3, 4]))
('arr1[::-1]:', array([5, 4, 3, 2, 1]))
```

#### 使用数组中的“-1”子范围

清单 2.11 展示了 `np2darray2.py` 的内容，该示例演示了如何计算 NumPy 数组中元素的指数。

**清单 2.11：np2darray2.py**

```python
import numpy as np

# -1 => "最后一个元素"（行或列）

arr1 = np.array([(1,2,3),(4,5,6),(7,8,9),(10,11,12)])
print('arr1:', arr1)
print('arr1[-1,:]:', arr1[-1,:])
print('arr1[:,-1]:', arr1[:,-1])
print('arr1[-1:,-1]:',arr1[-1:,-1])
```

清单 2.11 包含一个名为 `arr1` 的 NumPy 数组，随后是四个 `print()` 语句，每个语句显示 `arr1` 中不同的值子范围。运行清单 2.11 的输出如下：

```
('arr1:', array([[ 1,  2,  3],
               [ 4,  5,  6],
               [ 7,  8,  9],
               [10, 11, 12]]))
('arr1[-1,:]:', array([10, 11, 12]))
('arr1[:,-1]:', array([ 3,  6,  9, 12]))
('arr1[-1:,-1]:', array([12]))
```

#### 其他有用的 NumPy 方法

除了你在本节之前的代码示例中看到的 NumPy 方法外，以下 NumPy 方法也很有用。

-   方法 `np.zeros()` 用 0 值初始化一个数组。
-   方法 `np.ones()` 用 1 值初始化一个数组。
-   方法 `np.empty()` 用 0 值初始化一个数组。
-   方法 `np.arange()` 提供一个数字范围。
-   方法 `np.shape()` 显示对象的形状。
-   方法 `np.reshape()` <= 非常有用！
-   方法 `np.linspace()` <= 在回归中很有用
-   方法 `np.mean()` 计算一组数字的平均值。
-   方法 `np.std()` 计算一组数字的标准差。

虽然 `np.zeros()` 和 `np.empty()` 都用 0 初始化一个二维数组，但 `np.zeros()` 所需的执行时间更少。你也可以使用 `np.full(size, 0)`，但这种方法是这三种方法中最慢的。

`reshape()` 方法和 `linspace()` 方法分别对于改变数组的维度和生成数值列表非常有用。`reshape()` 方法经常出现在 TensorFlow 代码中，而 `linspace()` 方法对于在线性回归中生成一组数字很有用。关于 `np.reshape()` 和 `np.linspace()` 方法的更多细节将在本章后面提供。

`mean()` 和 `std()` 方法分别对于计算一组数字的平均值和标准差很有用。例如，你可以使用这两个方法来调整高斯分布中的值，使其平均值为 0，标准差为 1。这个过程称为*标准化*高斯分布。

#### 数组与向量运算

清单 2.12 展示了 `array_vector.py` 的内容，该示例演示了如何对 NumPy 数组中的元素执行向量运算。

**清单 2.12：array_vector.py**

```python
import numpy as np

a = np.array([[1,2], [3, 4]])
b = np.array([[5,6], [7,8]])

print('a:        ', a)
print('b:        ', b)
print('a + b:    ', a+b)
print('a - b:    ', a-b)
print('a * b:    ', a*b)
print('a / b:    ', a/b)
print('b / a:    ', b/a)
print('a.dot(b):',a.dot(b))
```

清单 2.12 包含两个名为 `a` 和 `b` 的 NumPy 数组，随后是八个 `print()` 语句，每个语句显示对 NumPy 数组 `a` 和 `b` “应用”不同算术运算的结果。运行清单 2.12 的输出如下：

```
('a       :  ', array([[1, 2], [3, 4]]))
('b       :  ', array([[5, 6], [7, 8]]))
('a + b:    ', array([[ 6,  8], [10, 12]]))
('a - b:    ', array([[-4, -4], [-4, -4]]))
('a * b:    ', array([[ 5, 12], [21, 32]]))
('a / b:    ', array([[0, 0], [0, 0]]))
('b / a:    ', array([[5, 3], [2, 2]]))
('a.dot(b):', array([[19, 22], [43, 50]]))
```

#### NumPy 与点积 (1)

清单 2.13 展示了 `dotproduct1.py` 的内容，该示例演示了如何对 NumPy 数组中的元素执行点积运算。

**清单 2.13：dotproduct1.py**

```python
import numpy as np

a = np.array([1,2])
b = np.array([2,3])

dot2 = 0
for e,f in zip(a,b):
    dot2 += e*f

print('a:    ',a)
print('b:    ',b)
print('a*b:  ',a*b)
print('dot1:',a.dot(b))
print('dot2:',dot2)
```

清单 2.13 包含两个名为 `a` 和 `b` 的 NumPy 数组，随后是一个简单的循环，用于计算 `a` 和 `b` 的点积。接下来的部分包含五个 `print()` 语句，显示 `a` 和 `b` 的内容，以及以三种不同方式计算的它们的内积。运行清单 2.13 的输出如下：

```
('a:    ', array([1, 2]))
('b:    ', array([2, 3]))
('a*b:  ', array([2, 6]))
('dot1:', 8)
('dot2:', 8)
```

#### NumPy 与点积 (2)

NumPy 提供了一个 "dot" 方法来计算数字数组的内积，它使用与计算一对向量的内积相同的公式。清单 2.14 展示了 `dotproduct2.py` 的内容，该示例演示了如何计算两个 NumPy 数组的点积。

**清单 2.14：dotproduct2.py**

```python
import numpy as np

a = np.array([1,2])
b = np.array([2,3])

print('a:            ',a)
print('b:            ',b)
print('a.dot(b):     ',a.dot(b))
print('b.dot(a):     ',b.dot(a))
print('np.dot(a,b):',np.dot(a,b))
print('np.dot(b,a):',np.dot(b,a))
```

清单 2.14 包含两个名为 `a` 和 `b` 的 NumPy 数组，随后是六个 `print()` 语句，显示 `a` 和 `b` 的内容，以及以三种不同方式计算的它们的内积。运行清单 2.14 的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([2, 3]))
('a.dot(b):     ', 8)
('b.dot(a):     ', 8)
('np.dot(a,b):', 8)
('np.dot(b,a):', 8)
```

#### NUMPY与向量的长度

向量（或数字数组）的范数就是向量的长度，它是向量与自身的点积的平方根。NumPy还提供了“sum”和“square”方法，你可以用它们来计算向量的范数。

清单2.15展示了`array_norm.py`的内容，该文件演示了如何计算NumPy数字数组的大小（“范数”）。

##### 清单 2.15: array_norm.py

```python
import numpy as np

a = np.array([2,3])
asquare = np.square(a)
asqsum  = np.sum(np.square(a))
anorm1  = np.sqrt(np.sum(a*a))
anorm2  = np.sqrt(np.sum(np.square(a)))
anorm3  = np.linalg.norm(a)

print('a:       ',a)
print('asquare:',asquare)
print('asqsum: ',asqsum)
print('anorm1: ',anorm1)
print('anorm2: ',anorm2)
print('anorm3: ',anorm3)
```

清单2.15包含一个名为`a`的初始NumPy数组，随后是NumPy数组`asquare`以及数值`asqsum`、`anorm1`、`anorm2`和`anorm3`。NumPy数组`asquare`包含NumPy数组`a`中元素的平方，而数值`asqsum`包含NumPy数组`asquare`中元素的总和。

接下来，数值`anorm1`等于`a`中元素平方和的平方根。数值`anorm2`与`anorm1`相同，只是计算方式略有不同。最后，数值`anorm3`等于`anorm2`，但如你所见，`anorm3`是通过单个NumPy方法计算的，而`anorm2`则需要一系列NumPy方法。

清单2.15的最后一部分包含六个`print()`语句，每个语句都显示计算出的值。启动清单2.15的输出如下：

```
('a:       ', array([2, 3]))
('asquare:', array([4, 9]))
('asqsum: ', 13)
('anorm1: ', 3.605551275463989)
('anorm2: ', 3.605551275463989)
('anorm3: ', 3.605551275463989)
```

#### NUMPY与其他操作

NumPy提供了“*”运算符，用于将两个向量的分量相乘，生成第三个向量，其分量是初始两个向量对应分量的乘积。这个操作称为*哈达玛积*，以一位著名数学家的名字命名。如果你将第三个向量的分量相加，其和等于初始两个向量的内积。

清单2.16展示了`otherops.py`的内容，该文件演示了如何对NumPy数组执行其他操作。

##### 清单 2.16: otherops.py

```python
import numpy as np

a = np.array([1,2])
b = np.array([3,4])

print('a:            ',a)
print('b:            ',b)
print('a*b:          ',a*b)
print('np.sum(a*b):  ',np.sum(a*b))
print('(a*b.sum()):  ',(a*b).sum())
```

清单2.16包含两个名为`a`和`b`的NumPy数组，随后是五个`print()`语句，显示`a`和`b`的内容、它们的哈达玛积，以及以两种不同方式计算的内积。启动清单2.16的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([3, 4]))
('a*b:          ', array([3, 8]))
('np.sum(a*b):  ', 11)
('(a*b.sum()):  ', 11)
```

#### NUMPY与reshape()方法

NumPy数组支持`reshape()`方法，该方法允许你重新构建数字数组的维度。通常，如果一个NumPy数组包含`m`个元素（其中`m`是正整数），那么该数组可以被重构为一个`m1 x m2`的NumPy数组，其中`m1`和`m2`是满足`m1*m2 = m`的正整数。

清单2.17展示了`numpy_reshape.py`的内容，该文件演示了如何在NumPy数组上使用`reshape()`方法。

##### 清单 2.17: numpy_reshape.py

```python
import numpy as np

x = np.array([[2, 3], [4, 5], [6, 7]])
print(x.shape) # (3, 2)

x = x.reshape((2, 3))
print(x.shape) # (2, 3)
print('x1:',x)

x = x.reshape((-1))
print(x.shape) # (6,)
print('x2:',x)

x = x.reshape((6, -1))
print(x.shape) # (6, 1)
print('x3:',x)

x = x.reshape((-1, 6))
print(x.shape) # (1, 6)
print('x4:',x)
```

清单2.17包含一个名为`x`的NumPy数组，其维度为3x2，随后是一系列`reshape()`方法的调用，这些调用重新塑造了`x`的内容。第一次调用`reshape()`方法将`x`的形状从3x2更改为2x3。第二次调用将`x`的形状从2x3更改为6x1。第三次调用将`x`的形状从1x6更改为6x1。最后一次调用再次将`x`的形状从6x1更改为1x6。

每次调用`reshape()`方法后都跟着一个`print()`语句，以便你可以看到调用的效果。启动清单2.17的输出如下：

```
(3, 2)
(2, 3)
('x1:', array([[2, 3, 4],
       [5, 6, 7]]))
(6,)
('x2:', array([2, 3, 4, 5, 6, 7]))
(6, 1)
('x3:', array([[2],
       [3],
       [4],
       [5],
       [6],
       [7]]))
(1, 6)
```

#### 计算均值和标准差

如果你需要复习统计学中的这些概念（可能还包括均值、中位数和众数），请阅读相应的在线教程。

NumPy提供了各种内置方法来执行统计计算，例如以下方法列表：

```
np.linspace() <= 适用于回归分析
np.mean()
np.std()
```

`np.linspace()`方法生成一组介于下限和上限之间的等间距数字。`np.mean()`和`np.std()`方法分别计算一组数字的均值和标准差。清单2.18展示了`sample_mean_std.py`的内容，该文件演示了如何从NumPy数组计算统计值。

##### 清单 2.18: sample_mean_std.py

```python
import numpy as np

x2 = np.arange(8)
print('mean = ', x2.mean())
print('std  = ', x2.std())

x3 = (x2 - x2.mean())/x2.std()
print('x3 mean = ', x3.mean())
print('x3 std  = ', x3.std())
```

清单2.18包含一个NumPy数组`x2`，它由前八个整数组成。接下来，调用与`x2`“关联”的`mean()`和`std()`方法，分别计算`x2`元素的均值和标准差。启动清单2.18的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([3, 4]))
```

#### 包含均值和标准差的代码示例

本节中的代码示例在上一节的基础上扩展了额外的统计值，清单2.19中的代码可用于任何数据分布。请记住，该代码示例使用随机数仅用于说明目的：启动代码示例后，请将这些数字替换为来自CSV文件或其他包含有意义值的数据集的值。

此外，本节未提供关于四分位数含义的详细信息，但你可以在 https://en.wikipedia.org/wiki/Quartile 了解四分位数。

清单2.19展示了`stat_values.py`的内容，该文件演示了如何显示来自随机数NumPy数组的各种统计值。

##### 清单 2.19: stat_values.py

```python
import numpy as np

from numpy import percentile
from numpy.random import rand

# generate data sample
data = np.random.rand(1000)

# calculate quartiles, min, and max
quartiles = percentile(data, [25, 50, 75])
data_min, data_max = data.min(), data.max()

# print summary information
print('Minimum:  %.3f' % data_min)
print('Q1 value: %.3f' % quartiles[0])
print('Median:   %.3f' % quartiles[1])
print('Mean Val: %.3f' % data.mean())
print('Std Dev:  %.3f' % data.std())
print('Q3 value: %.3f' % quartiles[2])
print('Maximum:  %.3f' % data_max)
```

清单2.19中的数据样本（以粗体显示）来自0到1之间的均匀分布。NumPy的`percentile()`函数计算观测值之间的线性插值（平均值），这对于计算具有偶数个值的样本的中位数是必需的。正如你所推测的，NumPy函数`min()`和`max()`计算数据样本中的最小值和最大值。启动清单2.19的输出如下：

```
Minimum:  0.000
Q1 value: 0.237
Median:   0.500
Mean Val: 0.495
Std Dev:  0.295
Q3 value: 0.747
Maximum:  0.999
```

#### 截尾均值和加权均值

除了算术平均值，还有称为截尾均值（也称为“截断均值”）和加权均值的变体。

*截尾均值*是一种稳健的估计量（即对异常值不敏感的度量）。作为截尾均值的一个简单例子，假设你有五个产品评估分数：只需去掉最高分和最低分，然后计算剩余三个分数的平均值。如果你有多组五个分数，重复上述过程，然后计算截尾均值值的平均值。

*加权均值*在样本数据不能代表数据集中不同群体时非常有用。为代表性不足的群体分配更大的权重，可以得到一个更能准确代表各种群体的加权均值。

数据集中的分组。然而，请记住，异常值会影响均值以及加权均值。

加权均值与期望值相同。如果你不熟悉期望值的概念，假设集合 P = {p1, p2, . . . , pn} 是一个概率分布，这意味着集合 P 中的数值必须是非负的，并且总和等于 1。此外，假设 V = {v1, v2, . . . , vn} 是一组分配给产品 M 的 n 个特征的数值分数。例如，集合 V 中的值可以是某个范围内的正整数（例如，介于 1 和 10 之间），代表“奖励”。

那么该产品的*期望值* E 计算如下：

```
E = p1*v1 + p2*v2 + . . . + pn*vn
```

接下来几节中的 Python 代码示例包含一些来自 Matplotlib 的基础 API。代码示例从简单的线段示例开始，然后介绍线性回归。

#### 在平面中处理直线（可选）

本节包含欧几里得平面中直线的简要回顾，因此如果你熟悉这个主题，可以跳过本节。一个经常被忽视的小细节是，欧几里得平面中的直线具有无限长度。如果你选择一条直线上的两个不同点，那么这两个选定点之间的所有点构成一条*线段*。*射线*是一条“半无限”直线：当你选择一个点作为端点时，直线一侧的所有点构成一条射线。

例如，平面中 y 坐标为 0 的点形成一条沿 x 轴的直线，而 x 轴上 (0,0) 和 (1,0) 之间的点形成一条线段。此外，x 轴上位于 (0,0) 右侧的点形成一条射线，x 轴上位于 (0,0) 左侧的点也形成一条射线。

为了简单和方便，在本书中，我们将交替使用“直线”和“线段”这两个术语。现在，让我们深入探讨欧几里得平面中直线的细节。以下是欧几里得平面中一条（非垂直）直线的方程：

```
y = m*x + b
```

m 的值是直线的斜率，b 的值是 y 轴截距（即非垂直直线与 y 轴相交的位置）。以下平面中直线的形式是一个包含垂直线的通用方程：

```
a*x + b*y + c = 0
```

然而，我们不会处理垂直线，因此我们将继续使用第一个公式。图 2.1 显示了三条水平线，其方程（从上到下）分别为 y = 3、y = 0 和 y = -3。

![](img/594e550e178200545cb8e31ade2a3a07_62_0.png)

图 2.1 三条水平线段的图形

图 2.2 显示了两条斜线，其方程分别为 y = x 和 y = -x。

![](img/594e550e178200545cb8e31ade2a3a07_62_1.png)

图 2.2 两条对角线段的图形

图 2.3 显示了两条斜平行线，其方程分别为 y = 2*x 和 y = 2*x+3。

![](img/594e550e178200545cb8e31ade2a3a07_63_0.png)

**图 2.3** 两条斜平行线段的图形

图 2.4 显示了一个由连接线段组成的分段线性图形。

![](img/594e550e178200545cb8e31ade2a3a07_63_1.png)

**图 2.4** 线段的分段线性图形

既然你已经看到了欧几里得平面中直线的一些基本示例，让我们来看一些使用 NumPy 和 Matplotlib 显示平面中点散点图的代码示例。

#### 使用 NumPy 和 Matplotlib 绘制随机点

上一节包含线段的简单示例，但代码推迟到第 3 章。本节和下一节包含使用 Matplotlib API 的代码示例，这些 API 尚未讨论；然而，代码很直接，因此你可以推断其目的。此外，你可以在第 7 章（专注于数据可视化）中了解更多关于 Matplotlib 的信息，或阅读简短的在线教程以获取更多细节。

清单 2.20 显示了 `np_plot.py` 的内容，该文件演示了如何在平面中的直线上绘制多个点。

**清单 2.20: np_plot.py**

```
import numpy as np
import matplotlib.pyplot as plt

x = np.random.randn(15,1)
y = 2.5*x + 5 + 0.2*np.random.randn(15,1)

plt.scatter(x,y)
plt.show()
```

清单 2.20 以两个 `import` 语句开始，然后通过 NumPy 的 `randn()` API 将 x 初始化为一组随机值。接下来，y 被赋予一系列值，这些值由两部分组成：一个使用 x 值作为输入的线性方程，与一个随机化因子相结合。图 2.5 显示了清单 2.20 中代码生成的输出。

![](img/594e550e178200545cb8e31ade2a3a07_64_0.png)

**图 2.5** 具有潜在线性回归的数据集

#### 使用 NumPy 和 Matplotlib 绘制二次函数

清单 2.21 显示了 `np_plot_quadratic.py` 的内容，该文件演示了如何在平面中绘制二次函数。

**清单 2.21: np_plot_quadratic.py**

```
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-5,5,num=100)[:,None]
y = -0.5 + 2.2*x +0.3*x**3+ 2*np.random.randn(100,1)

plt.plot(x,y)
plt.show()
```

清单 2.21 以两个 `import` 语句开始，然后通过 NumPy 的 `linspace()` API 将 `x` 初始化为一系列值。接下来，`y` 被赋予一系列符合二次方程的值，这些值基于变量 `x` 的值。图 2.6 显示了清单 2.21 中代码生成的输出。

![](img/594e550e178200545cb8e31ade2a3a07_65_0.png)

**图 2.6** 具有潜在线性回归的数据集，显示了清单 2.21 中代码生成的输出

既然你已经看到了各种折线图和散点图，让我们深入探讨线性回归，这是下一节的主题。

#### 什么是线性回归？

线性回归创建于 1805 年，是统计分析和机器学习中的一个重要算法。任何像样的统计软件包都支持线性回归，并且总是支持多项式回归。线性回归涉及直线，即一次多项式，而多项式回归涉及将次数大于一的多项式拟合到数据集。

一般来说，线性回归找到最佳拟合超平面的方程来近似数据集，其中超平面的次数比数据集的维度少一。特别是，如果数据集在欧几里得平面中，超平面就是一条直线；如果数据集在三维空间中，超平面就是一个“常规”平面。

当数据集中的点分布方式使得它们可以合理地被超平面近似时，线性回归是合适的。如果不是这样，那么你可以尝试将其他类型的多元多项式曲面拟合到数据集中的点。

请记住另外两个细节。首先，最佳拟合超平面不一定与数据集中的所有（甚至大多数）点相交。事实上，最佳拟合超平面可能与数据集中的*任何*点都不相交。最佳拟合超平面的目的是尽可能紧密地*近似*数据集中的点。其次，线性回归*不*同于曲线拟合，曲线拟试图找到通过一组点的多项式。

关于曲线拟拟的一些细节如下。给定平面中的 n 个点（其中没有两个点具有相同的 x 值），存在一个次数小于或等于 n-1 的多项式通过这些点。因此，一条直线（次数为 1）将通过平面中任何一对非垂直点。对于平面中的任何三个点，存在一个二次方程或一条直线通过这些点。

在某些情况下，存在次数较低的多项式。例如，考虑一组 100 个点，其中 x 值等于 y 值：显然，直线 y = x（一个一次多项式）通过所有这些点。

然而，一条直线“代表”平面中一组点的程度取决于这些点可以被直线近似的紧密程度。

#### 什么是多元分析？

多元分析将欧几里得平面中直线的方程推广，其形式如下：

```
y = w1*x1 + w2*x2 + . . . + wn*xn + b
```

前面的方程包含变量 x1, x2, . . ., xn 的线性组合。在本书中，我们通常处理涉及欧几里得平面中直线的数据集。

#### 那么非线性数据集怎么办？

简单线性回归能找到最适合数据集的直线，但如果数据集无法用平面内的一条直线来拟合呢？这是一个很好的问题！在这种情况下，我们会寻找其他曲线来近似数据集，例如二次、三次或更高次多项式。然而，这些替代方案涉及权衡取舍，我们稍后会讨论。

另一种可能性是使用连续分段线性函数，它由一组线段组成，其中相邻线段是相连的。如果一对或多对相邻线段不相连，那么它就是一个分段线性函数（即函数是不连续的）。无论哪种情况，线段都是一次的，这比高阶多项式涉及更低的计算复杂度。

因此，给定平面中的一组点，在解决以下问题后，尝试找到最适合这些点的直线：

1.  我们如何知道一条直线“拟合”了数据？
2.  如果不同类型的曲线拟合得更好怎么办？
3.  “最佳拟合”意味着什么？

检查一条直线是否很好地拟合数据的一种方法是通过简单的视觉检查：在图表中显示数据，如果数据相当好地符合直线的形状，那么直线可能是一个好的拟合。然而，这是一个主观的决定，图 2.7 显示了一个不适合直线的样本数据集。图 2.7 显示了一个包含四个不适合直线的点的数据集。

![](img/594e550e178200545cb8e31ade2a3a07_67_0.png)

然而，如果一条直线似乎不是数据的良好拟合，那么二次或三次（甚至更高次）多项式可能有潜力成为更好的拟合。让我们先搁置非线性场景，并假设直线将是数据的良好拟合。对于这样的数据集，有一种众所周知的技术来寻找最佳拟合直线：均方误差（MSE）。

#### MSE（均方误差）公式

图 2.8 显示了 MSE 的公式。MSE 是*实际 y* 值与*预测 y* 值之差的平方和，除以点的数量。请注意，预测的 *y* 值是如果每个数据点实际上位于最佳拟合直线上时该数据点将具有的 *y* 值。

一般来说，目标是最小化误差，这在回归的情况下决定了最佳拟合直线。然而，当任何进一步减少误差的时间和/或成本被认为过高时，你可能会满足于一个“足够好”的值，这意味着这个决定不是一个纯粹的程序化决定。

图 2.8 显示了计算平面中一组点的最佳拟合直线的 MSE 公式。

![](img/594e550e178200545cb8e31ade2a3a07_68_0.png)

*图 2.8* MSE 公式

#### 其他误差类型

尽管本书中我们只讨论了线性回归的 MSE，但还有其他类型的误差公式可用于线性回归，其中一些列举如下：

- MAE
- RMSE
- RMSProp
- MAE

MSE 是上述误差类型的基础。例如，RMSE 是均方根误差，它是 MSE 的平方根。

MAE 是平均绝对误差，它是 *y* 项差值的绝对值之和（而不是 *y* 项差值的平方）。

RMSProp 优化器利用近期梯度的大小来规范化梯度。维护 RMS（均方根，即 MSE 的平方根）梯度的移动平均值，然后将该项除以当前梯度。

尽管计算 MSE 的导数更容易（因为它是一个可微函数），但 MSE 也确实比 MAE 更容易受到异常值的影响。原因很简单：一个平方项可能比加上一个项的绝对值大得多。例如，如果一个差值项是 10，那么平方项 100 被加到 MSE 中，而 MAE 中只加 10。类似地，如果一个差值项是 -20，那么平方项 400 被加到 MSE 中，而 MAE 中只加 20（即 -20 的绝对值）。

#### 非线性最小二乘法

在预测房价时，数据集包含广泛的值，线性回归或随机森林等技术可能会导致模型“过拟合”具有最高值的样本，以减少诸如平均绝对误差之类的量。

在这种情况下，你可能希望使用一种误差度量，例如相对误差，它降低了拟合最大值样本的重要性。这种技术称为*非线性最小二乘法*，它可能使用基于对数的标签和预测值转换。

#### 手动计算 MSE

让我们看两个简单的图表，每个图表都包含一条近似散点图中一组点的直线。请注意，两组点的线段是相同的，但数据集略有不同。我们将手动计算两个数据集的 MSE，并确定哪个 MSE 值更小。

图 2.9 显示了一组点和一条作为数据最佳拟合直线潜在候选者的直线。

![](img/594e550e178200545cb8e31ade2a3a07_69_0.png)

**图 2.9** 近似散点图点的折线图

图 2.9 中直线的 MSE 计算如下：

```
MSE = 1*1 + (-1)*(-1) + (-1)*(-1) + 1*1 = 4
```

现在看图 2.10，它也显示了一组点和一条作为数据最佳拟合直线潜在候选者的直线。

![](img/594e550e178200545cb8e31ade2a3a07_70_0.png)

图 2.10 中直线的 MSE 计算如下：

```
MSE = (-2)*(-2) + 2*2 = 8
```

因此，图 2.10 中的直线比图 2.9 中的直线具有更小的 MSE，这可能让你感到惊讶（或者你猜对了吗？）

在这两个图中，我们轻松快速地计算了 MSE，但通常情况下，这要困难得多。例如，如果我们在欧几里得平面上绘制 10 个不紧密拟合直线的点，且各项涉及非整数值，我们可能需要一个计算器。更好的解决方案涉及 NumPy 函数，如下一节所述。

#### 在 NumPy 中找到最佳拟合直线

在本章前面，你看到了平面中直线的例子，包括水平线、斜线和平行线。这些直线大多具有正斜率和非零的 y 截距。尽管存在散点图，其中最佳拟合直线具有负斜率，但本书中的例子涉及散点图，其最佳拟合直线具有正斜率。

清单 2.22 显示了 `find_best_fit.py` 的内容，该文件说明了如何确定欧几里得平面中一组点的最佳拟合直线。该解决方案基于统计学中可用的“闭式”公式。

##### 清单 2.22：find_best_fit.py

```python
import numpy as np

xs = np.array([1,2,3,4,5], dtype=np.float64)
ys = np.array([1,2,3,4,5], dtype=np.float64)

def best_fit_slope(xs,ys):
    m = (((np.mean(xs)*np.mean(ys))-np.mean(xs*ys)) /
         ((np.mean(xs)**2) - np.mean(xs**2)))
    b = np.mean(ys) - m * np.mean(xs)

    return m, b

m,b = best_fit_slope(xs,ys)
print('m:',m,'b:',b)
```

清单 2.22 以两个 NumPy 数组 `xs` 和 `ys` 开始，它们用前五个正整数初始化。Python 函数 `best_fit_slope()` 计算一组数字的 `m`（斜率）和 `b`（y 截距）的最优值。清单 2.22 的输出如下：

```
m: 1.0 b: 0.0
```

请注意，NumPy 数组 `xs` 和 `ys` 是相同的，这意味着这些点位于斜率为 1 的恒等函数上。通过简单的外推，点 (0,0) 也是同一条直线上的一个点。因此，这条直线的 y 截距必须等于 0。

如果你感兴趣，可以在线搜索找到 `m` 和 `b` 值的推导过程。在本章中，我们将跳过推导，继续进行计算 MSE 的示例。第一个示例涉及手动计算 MSE，随后是一个使用 NumPy 公式执行计算的示例。

#### 通过逐次逼近计算 MSE (1)

本节包含一个代码示例，该示例使用一种简单的技术来逐次确定最佳拟合直线的斜率和 y 截距的更好近似值。回想一下，导数的近似值是“delta y”除以“delta x”的比率。“delta”值分别计算函数上两个附近点 (x1, y1) 和 (x2, y2) 的 y 值之差和 x 值之差。因此，基于 delta 的近似比率为 (y2-y1) / (x2-x1)。

本节中的技术涉及对“delta”值的简化近似：我们假设分母等于 1。因此，我们只需要计算“delta”值的分子：在本代码示例中，这些分子是变量 `dw` 和 `db`。

清单 2.23 显示了 `plain_linreg1.py` 的内容，该文件说明了如何使用模拟数据计算 MSE。

##### 代码清单 2.23：plain_linreg1.py

```python
import numpy as np
import matplotlib.pyplot as plt

X = [0, 0.12, 0.25, 0.27, 0.38, 0.42, 0.44, 0.55, 0.92, 1.0]
Y = [0, 0.15, 0.54, 0.51, 0.34, 0.1, 0.19, 0.53, 1.0, 0.58]

losses = []
# 步骤 1：参数初始化
W = 0.45  # 初始斜率
b = 0.75  # 初始 y 轴截距

for i in range(1, 100):
    # 步骤 2：计算损失
    Y_pred = np.multiply(W, X) + b
    loss_error = 0.5 * (Y_pred - Y)**2
    loss = np.sum(loss_error) / 10

    # 步骤 3：计算 dw 和 db
    db = np.sum((Y_pred - Y))
    dw = np.dot((Y_pred - Y), X)
    losses.append(loss)

    # 步骤 4：更新参数：
    W = W - 0.01 * dw
    b = b - 0.01 * db

    if i % 10 == 0:
        print("Loss at", i, "iteration = ", loss)

# 步骤 5：通过一个执行 1000 次的 for 循环重复

# 绘制损失与迭代次数的关系图
print("W = ", W, "& b = ", b)
plt.plot(losses)
plt.ylabel('loss')
plt.xlabel('iterations (per tens)')
plt.show()
```

代码清单 2.23 定义了变量 X 和 Y，它们是简单的数字数组（这就是我们的数据集）。接下来，将 losses 数组初始化为空数组，我们将把连续的损失近似值追加到这个数组中。变量 W 和 b 分别对应斜率和 y 轴截距，它们分别用值 0.45 和 0.75 初始化（你可以随意尝试这些值）。

代码清单 2.23 的下一部分是一个执行 100 次的 for 循环。在每次迭代中，计算变量 Y_pred、loss_error 和 loss，它们分别对应预测值、误差和损失（记住：我们正在执行线性回归）。然后，将 loss 的值（即当前迭代的误差）追加到 losses 数组中。

接下来，计算变量 dw 和 db：它们分别对应我们将用于更新 w 和 b 值的“delta w”和“delta b”。代码如下所示：

```python
# 步骤 4：更新参数：
w = w - 0.01 * dw
b = b - 0.01 * db
```

注意 dw 和 db 都乘以了值 0.01，这是我们的“学习率”（也请尝试这个值）。

下一个代码片段显示当前的代价，这在循环的每第十次迭代时执行。当循环执行完毕后，显示 w 和 b 的值，并显示一个图表，其中垂直轴显示代价值，水平轴显示循环迭代次数。代码清单 2.23 的输出如下：

```
Loss at 10 iteration = 0.04114630674619491
Loss at 20 iteration = 0.026706242729839395
Loss at 30 iteration = 0.024738889446900423
Loss at 40 iteration = 0.023850565034634254
Loss at 50 iteration = 0.0231499048706651
Loss at 60 iteration = 0.02255361434242207
Loss at 70 iteration = 0.0220425055291673
Loss at 80 iteration = 0.021604128492245713
Loss at 90 iteration = 0.021228111750568435
w = 0.47256473531193927 & b = 0.19578262688662174
```

图 2.11 显示了代码清单 2.23 的代价与迭代次数关系图。

![img/594e550e178200545cb8e31ade2a3a07_73_0.png](img/594e550e178200545cb8e31ade2a3a07_73_0.png)

**图 2.11** 代价与迭代次数关系图

#### 通过连续近似计算 MSE (2)

在上一节中，你看到了如何计算“delta”近似值来确定二维平面中一组点的最佳拟合线方程。本节中的示例通过添加一个表示 epoch 数量的外部循环，对上一节的代码进行了泛化。epoch 数量指定了内部循环执行的次数。代码清单 2.24 显示了 `plain_linreg2.py` 的内容，该文件演示了如何使用模拟数据计算 MSE。

##### 代码清单 2.24：plain_linreg2.py

```python
import numpy as np
import matplotlib.pyplot as plt

# %matplotlib inline
X = [0, 0.12, 0.25, 0.27, 0.38, 0.42, 0.44, 0.55, 0.92, 1.0]
Y = [0, 0.15, 0.54, 0.51, 0.34, 0.1, 0.19, 0.53, 1.0, 0.58]

# 取消注释以查看 X 与 Y 值的关系图
# plt.plot(X,Y)
# plt.show()

losses = []
# 步骤 1：参数初始化
W = 0.45
b = 0.75

epochs = 100
lr = 0.001

for j in range(1, epochs):
    for i in range(1, 100):
        # 步骤 2：计算损失
        Y_pred = np.multiply(W, X) + b
        Loss_error = 0.5 * (Y_pred - Y)**2
        loss = np.sum(Loss_error) / 10

        # 步骤 3：计算 dW 和 db
        db = np.sum((Y_pred - Y))
        dw = np.dot((Y_pred - Y), X)
        losses.append(loss)

        # 步骤 4：更新参数：
        W = W - lr * dw
        b = b - lr * db

        if i % 50 == 0:
            print("Loss at epoch", j, "= ", loss)

# 绘制损失与迭代次数的关系图
print("W = ", W, "& b = ", b)
plt.plot(losses)
plt.ylabel('loss')
plt.xlabel('iterations (per tens)')
plt.show()
```

将代码清单 2.24 的新内容（以粗体显示）与代码清单 2.23 的内容进行比较：变化很小，主要区别在于外部循环的每次迭代都执行内部循环 100 次，而外部循环本身也执行 100 次。代码清单 2.24 的输出如下：

```
('Loss at epoch', 1, '= ', 0.07161762489862147)
('Loss at epoch', 2, '= ', 0.030073922512586938)
('Loss at epoch', 3, '= ', 0.025415528992988472)
('Loss at epoch', 4, '= ', 0.024227826373677794)
('Loss at epoch', 5, '= ', 0.02346241967071181)
('Loss at epoch', 6, '= ', 0.022827707922883803)
('Loss at epoch', 7, '= ', 0.022284262669854064)
('Loss at epoch', 8, '= ', 0.02181735173716673)
('Loss at epoch', 9, '= ', 0.021416050179776294)
('Loss at epoch', 10, '= ', 0.02107112540934384)
// 为简洁起见，省略了详细信息
('Loss at epoch', 90, '= ', 0.018960749188638278)
('Loss at epoch', 91, '= ', 0.01896074755776306)
('Loss at epoch', 92, '= ', 0.018960746155994725)
('Loss at epoch', 93, '= ', 0.018960744951148113)
('Loss at epoch', 94, '= ', 0.018960743915559485)
('Loss at epoch', 95, '= ', 0.018960743025451313)
('Loss at epoch', 96, '= ', 0.018960742260386375)
('Loss at epoch', 97, '= ', 0.018960741602798474)
('Loss at epoch', 98, '= ', 0.018960741037589136)
('Loss at epoch', 99, '= ', 0.018960740551780944)
('W = ', 0.6764145874436108, '& b = ', 0.09976839618922698)
```

图 2.12 显示了代码清单 2.24 的损失与迭代次数关系图。

![img/594e550e178200545cb8e31ade2a3a07_75_0.png](img/594e550e178200545cb8e31ade2a3a07_75_0.png)

**图 2.12** 损失与迭代次数关系图

请注意，图 2.12 的水平轴上有 10,000 次迭代，而图 2.11 的水平轴上只有 100 次迭代。

#### GOOGLE COLABORATORY

根据硬件不同，基于 GPU 的 TF 2 代码通常比基于 CPU 的 TF 2 代码快至少 15 倍。然而，一块好的 GPU 的成本可能是一个重要因素。虽然 NVIDIA 提供 GPU，但那些消费级 GPU 并未针对多 GPU 支持进行优化（而 TF 2 *支持*多 GPU）。

幸运的是，Google Colaboratory 是一个经济实惠的替代方案，它提供免费的 GPU 支持，并且作为 Jupyter notebook 环境运行。此外，Google Colaboratory 在云端执行你的代码，无需任何配置，可通过 https://colab.research.google.com/notebooks/welcome.ipynb 访问。

Jupyter notebook 适合训练简单模型和快速测试想法。Google Colaboratory 使得上传本地文件、在 Jupyter notebook 中安装软件，甚至将 Google Colaboratory 连接到本地机器上的 Jupyter 运行时变得轻而易举。

Colaboratory 支持的一些功能包括使用 GPU 执行 TF 2、使用 Matplotlib 进行可视化，以及能够通过使用 `File > Save a copy to Github` 将你的 Google Colaboratory notebook 副本保存到 Github。

此外，你只需将路径添加到 URL `colab.research.google.com/github/`，即可加载 GitHub 上的任何 `.ipynb` 文件（详情请参阅 Colaboratory 网站）。

Google Colaboratory 还支持其他技术，例如 HTML 和 SVG，使你能够在 Google Colaboratory 中的 notebook 中渲染基于 SVG 的图形。请记住，你在 Google Colaboratory notebook 中安装的任何软件仅在当前会话中可用：如果你注销后再次登录，你需要执行与之前 Google Colaboratory 会话中相同的安装步骤。

Google Colaboratory 还有一个*非常*好的功能：你可以每天免费在 GPU 上执行代码长达十二小时。这种免费的 GPU 支持对于本地机器上没有合适 GPU 的人（这可能是大多数用户）来说极其有用。现在，他们可以在不到 20 或 30 分钟内启动 TF 2 代码来训练神经网络，而这个过程原本需要数小时的基于 CPU 的执行时间。

你可以使用以下命令在 Google Colaboratory notebook 中启动 Tensorboard（将指定目录替换为你自己的位置）：

```
%tensorboard --logdir /logs/images
```

请记住以下关于 Google Colaboratory 的细节。首先，每当你连接到 Google Colaboratory 中的服务器时，你都会启动一个*会话*。

你可以在一个会话中使用 CPU（默认）、GPU 或 TPU（免费提供）来执行代码，并且你的会话执行代码没有时间限制。但是，如果你为会话选择了 GPU 选项，*只有前 12 小时的 GPU 执行时间是免费的*。在同一会话中任何额外的 GPU 时间都会产生少量费用（详情请参阅网站）。

另一点需要记住的是，你在给定会话中安装在 Jupyter notebook 中的任何软件，在你退出该会话时*不会*被保存。例如，以下代码片段在 Jupyter notebook 中安装 `TFLearn`：

```
!pip install tflearn
```

当你退出当前会话并稍后启动新会话时，你需要再次安装 `TFLearn`，以及你在任何先前会话中安装的任何其他软件（例如 Github 仓库）。

顺便提一下，你也可以在 Google Colaboratory 中运行 TF 2 代码和 TensorBoard。请访问此 URL 获取更多信息：

https://www.tensorflow.org/tensorboard/r2/tensorboard_in_notebooks

#### 在 Google Colaboratory 中上传 CSV 文件

清单 2.25 展示了 `upload_csv_file.ipynb` 的内容，该清单说明了如何在 Google Colaboratory notebook 中上传 CSV 文件。

**清单 2.25：upload_csv_file.ipynb**

```
import pandas as pd

from google.colab import files
uploaded = files.upload()

df = pd.read_csv("weather_data.csv")
print("dataframe df:")
df
```

清单 2.25 上传了 CSV 文件 `weather_data.csv`，其内容未显示，因为对于本示例来说并不重要。以粗体显示的代码是上传 CSV 文件所需的 Colaboratory 特定代码。当你运行此代码时，你会看到一个标有“Browse”的小按钮，你必须点击它，然后选择代码片段中列出的 CSV 文件。完成此操作后，其余代码将执行，你将在浏览器会话中看到 CSV 文件的内容。

> **注意** 如果你想在 Google Colaboratory 中成功运行此 Jupyter notebook，必须提供 CSV 文件 `weather_data.csv`。

### 总结

本章向你介绍了 Python 的 NumPy 库。你学习了如何编写包含循环、数组和列表的 Python 脚本。你还了解了如何处理点积、`reshape()` 方法、使用 Matplotlib 绘图（在第 6 章中详细讨论）以及线性回归的示例。

然后你学习了如何处理数组的子范围，以及向量和数组的负子范围，这两者对于在机器学习任务中提取数据集的部分数据都非常有用。你还看到了各种其他 NumPy 操作，例如 `reshape()` 方法，这在处理图像文件时很有用。

接下来，你学习了如何使用 NumPy 进行线性回归、均方误差（MSE），以及如何使用 NumPy 的 `linspace()` 方法计算 MSE。最后，你初步了解了 Google Colaboratory，在那里你可以在启动 Jupyter notebook 时利用免费的 GPU 时间。

## 第 3 章

### MATPLOTLIB 和可视化

本章介绍数据可视化，以及一系列使用 Matplotlib 渲染图表和图形的基于 Python 的代码示例。此外，本章还包含结合了 Pandas 和 Matplotlib 的可视化代码示例。

本章第一部分简要讨论了数据可视化，列出了一些数据可视化工具，以及各种类型的可视化（条形图、饼图等）。一些入门信息可以在网上找到：

> https://medium.datadriveninvestor.com/dont-beat-the-bush-use-chatgpt-to-visualize-your-data-94cee442cc29

> https://medium.datadriveninvestor.com/stop-wasting-times-to-learn-machine-learning-read-this-instead-5abfab230279

本章第一部分包含对 Matplotlib 的简要介绍，随后是显示 Matplotlib 中可用颜色的代码示例。

本章第二部分包含各种 Python 代码示例，用于渲染水平线、斜线和平行线。本节还包含一组代码示例，向你展示如何以多种方式渲染点网格。

本章第三部分向你展示如何在 Matplotlib 中加载图像、显示棋盘格图案以及绘制三角函数。第四部分包含在 Matplotlib 中渲染图表和图形的示例，包括直方图、条形图、饼图和热力图。

最后一部分包含用于渲染 3D 图表、金融数据和来自 sqlite3 数据库数据的代码示例。

#### 什么是数据可视化？

*数据可视化*是指以图形方式呈现数据，例如条形图、折线图和热力图。正如你可能知道的，大数据包含海量数据，它利用数据可视化工具来辅助做出更好的决策。

数据可视化是数据分析的一个关键方面，它提供了对底层模式和关系的直观理解。借助 Matplotlib 和 Seaborn 等工具，Python 已成为制作引人注目视觉效果的高效平台。一如既往，关键在于实践和探索。

数据的视觉呈现使观众能够快速掌握复杂的数据洞察。Python 拥有丰富的可视化库生态系统，提供了以有意义的方式呈现数据的工具。本章重点介绍使用 Matplotlib 和 Seaborn 等库进行各种可视化任务。

Python 是一种通用且强大的编程语言，可用于从 Web 开发到数据分析的各种应用。在本章中，我们将探索使用 Python 解决常见编程任务的解决方案。每个任务都会有详细的解释和解决方案。

高级可视化技术提供了更深入的洞察和更全面的数据叙述。Matplotlib 和 Seaborn 等工具使这些任务更容易实现。虽然这些视觉效果很强大，但确保清晰度和避免误报至关重要。继续实验和完善你的可视化技能，以讲述更引人入胜的数据故事。

在数据可视化领域，从新手到专家的旅程标志着采用先进技术，这些技术能够从数据中提取和描绘更深入的洞察。在本章中，我们将探讨其中一些高级可视化技术，并了解它们如何应用于各种数据场景。

有效的数据可视化是以直观的方式传达复杂的数据叙述。随着我们继续探索，本章将展开更多高级可视化技术，使我们能够以多种富有洞察力的方式呈现数据。

良好的数据可视化讲述一个有意义的故事，专注于存在于可能包含许多数据点（即数十亿行数据）的数据集中的有用信息。数据可视化的另一个方面是其有效性：它在多大程度上传达了数据集中可能存在的趋势？

有许多开源数据可视化工具可用，其中一些列在这里（还有许多其他可用）：

- Matplotlib
- Seaborn
- Bokeh
- YellowBrick
- Tableau
- D3.js（JavaScript 和 SVG）

如果你还没有这样做，建议在你的计算机上安装以下 Python 库（使用 `pip3`），以便你可以运行本章中的代码示例：

```
pip3 install matplotlib
pip3 install seaborn
pip3 install bokeh
```

#### 数据可视化的类型

条形图、折线图和饼图是呈现数据的常见方式，但还有许多其他类型，其中一些列在这里：

- 2D/3D 面积图
- 条形图
- 甘特图
- 热力图
- 直方图
- 极坐标面积图
- 散点图（2D 或 3D）
- 时间线

接下来几节中的 Python 代码示例说明了如何通过 Matplotlib 的基本 API 进行可视化。

#### 什么是 MATPLOTLIB？

Matplotlib 是一个绘图库，支持 NumPy、SciPy 和工具包，如 wxPython（以及其他）。Matplotlib 仅支持 Python 3 版本：对 Python 2 版本的支持仅持续到 2020 年。Matplotlib 是一个基于 NumPy 数组构建的多平台库。

本章中与绘图相关的代码示例使用 pyplot，它是 Matplotlib 的一个模块，提供类似 MATLAB 的接口。以下是使用 pyplot 基于欧拉常数 e 的负幂绘制平滑曲线的示例：

```
import matplotlib.pyplot as plt
import numpy as np

a = np.linspace(0, 10, 100)
b = np.exp(-a)
plt.plot(a, b)
plt.show()
```

请记住，绘制线段的代码示例假设你熟悉平面中（非垂直）直线的方程：y = m*x + b，其中 m 是斜率，b 是 y 轴截距。

此外，一些代码示例使用了 NumPy API，例如 `np.linspace()`、`np.array()`、`np.random.rand()` 和 `np.ones()`，这些将在第 3 章中讨论，因此你可以借此回顾这些 API。

#### MATPLOTLIB 样式

清单 3.1 展示了 `mpl_styles.py` 的内容，该文件演示了如何在 Matplotlib 中绘制饼图。

##### 清单 3.1：mpl_styles.py

```python
import matplotlib.pyplot as plt

print("plt.style.available:")
styles = plt.style.available

for style in styles:
    print("style:", style)
```

清单 3.1 包含一个 `import` 语句，随后是变量 `styles`，它被初始化为 Matplotlib 中可用的样式集合。清单 3.1 的最后部分包含一个循环，遍历 `styles` 变量中的值。运行清单 3.1 中的代码，你将看到以下输出：

```
plt.style.available:
style: Solarize_Light2
style: _classic_test_patch
style: bmh
style: classic
style: dark_background
style: fast
style: fivethirtyeight
style: ggplot
style: grayscale
style: seaborn
style: seaborn-bright
style: seaborn-colorblind
style: seaborn-dark
style: seaborn-dark-palette
style: seaborn-darkgrid
style: seaborn-deep
style: seaborn-muted
style: seaborn-notebook
style: seaborn-paper
style: seaborn-pastel
style: seaborn-poster
style: seaborn-talk
style: seaborn-ticks
style: seaborn-white
style: seaborn-whitegrid
style: tableau-colorblind10
```

#### 显示属性值

清单 3.2 展示了 `mat_attrib_values.py` 的内容，该文件显示了 Matplotlib 中对象的属性值（子图将在本章后面讨论）。

##### 清单 3.2：`mat_attrib_values.py`

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()

print("=> attribute values:")
print(plt.getp(fig))
```

清单 3.2 包含一个 `import` 语句，随后是变量 `fig` 和 `ax`，它们通过调用 `plt` 类的 `subplots()` 方法进行初始化。下一块代码通过调用 `plt.getp()` 方法打印 `fig` 中的属性值。运行清单 3.2 中的代码，你将看到以下输出：

```
=> attribute values:
    agg_filter = None
    alpha = None
    animated = False
    axes = [<AxesSubplot:>]
    children = [<matplotlib.patches.Rectangle object at 0x11c34f0...]
    clip_box = None
    clip_on = True
    clip_path = None
    constrained_layout = False
    constrained_layout_pads = (0.04167, 0.04167, 0.02, 0.02)
    contains = None
    default_bbox_extra_artists = [<AxesSubplot:>, <matplotlib.spines.Spine object a...]
    dpi = 100.0
    edgecolor = (1.0, 1.0, 1.0, 1.0)
    facecolor = (1.0, 1.0, 1.0, 1.0)
    figheight = 4.8
    figure = None
    figwidth = 6.4
    frameon = True
    gid = None
    in_layout = True
    label = 
    path_effects = []
    picker = None
    rasterized = None
    size_inches = [6.4 4.8]
    sketch_params = None
    snap = None
    tight_layout = False
    transform = IdentityTransform()
    transformed_clip_path_and_affine = (None, None)
    url = None
    visible = True
    window_extent = TransformedBbox( Bbox(x0=0.0, y0=0.0, x1=6.4, ...
    zorder = 0
    None
```

#### MATPLOTLIB 中的颜色值

清单 3.3 展示了 `mat_colors.py` 的内容，该文件显示了 Matplotlib 中可用的颜色。

##### 清单 3.3：heatmap1.py

```python
import matplotlib
import matplotlib.pyplot as plt

colors = plt.colormaps()

col_count=5
idx=0
for color in colors:
    if(color.endswith("_r") == False):
        print(color," ",end="")
        idx += 1
        if(idx % col_count == 0):
            print()
print()
print("=> color count:",idx)
```

清单 3.3 包含两个 `import` 语句，之后变量 `colors` 被初始化为可用颜色的列表。清单 3.3 的下一部分包含一个循环，遍历 `colors` 变量，并打印每种颜色的值，前提是其名称中没有后缀“_r”。每打印五种颜色后，会打印一个新行。运行清单 3.3 中的代码，你将看到以下输出：

```
Accent  Blues  BrBG  BuGn  BuPu
CMRmap  Dark2  GnBu  Greens  Greys
OrRd  Oranges  PRGn  Paired  Pastel1
Pastel2  PiYG  PuBu  PuBuGn  PuOr
PuRd  Purples  RdBu  RdGy  RdPu
RdYlBu  RdYlGn  Reds  Set1  Set2
Set3  Spectral  Wistia  YlGn  YlGnBu
YlOrBr  YlOrRd  afmhot  autumn  binary
bone  brg  bwr  cividis  cool
coolwarm  copper  cubehelix  flag  gist_earth
gist_gray  gist_heat  gist_ncar  gist_rainbow  gist_stern
gist_yarg  gnuplot  gnuplot2  gray  hot
hsv  inferno  jet  magma  nipy_spectral
ocean  pink  plasma  prism  rainbow
seismic  spring  summer  tab10  tab20
tab20b  tab20c  terrain  turbo  twilight
twilight_shifted  viridis  winter
=> color count: 83
```

现在让我们继续下一节，其中包含一系列快速的基础代码示例，用于显示各种类型的线段。

#### MATPLOTLIB 中的立方数

清单 3.4 展示了 `cubed_numbers.py` 的内容，该文件演示了如何使用 Matplotlib 绘制一组点。

##### 清单 3.4：cubed_numbers.py

```python
import matplotlib.pyplot as plt

plt.plot([1, 2, 3, 4], [1, 8, 27, 64])
plt.axis([0, 5, 0, 70])
plt.xlabel("Integers (1-4)")
plt.ylabel("Cubed Integers")
plt.show()
```

清单 3.4 绘制了一组整数值点，其 x 坐标在 1 到 4 之间（包含端点），y 坐标是相应 x 坐标的立方。该代码示例还为水平轴和垂直轴添加了标签。图 3.1 显示了清单 3.4 中的这些点。

![](img/594e550e178200545cb8e31ade2a3a07_85_0.png)

*图 3.1* 立方数的图形

#### MATPLOTLIB 中的水平线

清单 3.5 展示了 `hlines1.py` 的内容，该文件演示了如何使用 Matplotlib 绘制水平线。回顾一下，二维平面中非垂直线的方程为 y = m*x + b，其中 m 是直线的斜率，b 是直线的 y 截距。

##### 清单 3.5：hlines1.py

```python
import numpy as np
import matplotlib.pyplot as plt

# top line
x1 = np.linspace(-5,5,num=200)
y1 = 4 + 0*x1

# middle line
x2 = np.linspace(-5,5,num=200)
y2 = 0 + 0*x2

# bottom line
x3 = np.linspace(-5,5,num=200)
y3 = -3 + 0*x3

plt.axis([-5, 5, -5, 5])
plt.plot(x1,y1)
plt.plot(x2,y2)
plt.plot(x3,y3)
plt.show()
```

清单 3.5 使用 `np.linspace()` API 为水平轴生成一个包含 200 个等间距数字的列表，所有数字都在 -5 和 5 之间。通过变量 `y1`、`y2` 和 `y3` 定义的三条线，分别由变量 `x1`、`x2` 和 `x3` 定义。

图 3.2 显示了三条水平线段，其方程包含在清单 3.5 中。

![](img/594e550e178200545cb8e31ade2a3a07_86_0.png)

*图 3.2* 三条水平线段的图形

#### MATPLOTLIB 中的斜线

清单 3.6 展示了 `diagonallines.py` 的内容，该文件演示了如何绘制斜线。

##### 清单 3.6：diagonalines.py

```python
import matplotlib.pyplot as plt
import numpy as np

x1 = np.linspace(-5,5,num=200)
y1 = x1

x2 = np.linspace(-5,5,num=200)
y2 = -x2

plt.axis([-5, 5, -5, 5])
plt.plot(x1,y1)
plt.plot(x2,y2)
plt.show()
```

清单 3.6 使用你在清单 3.5 中看到的技术定义了两条线，不同之处在于这两条线定义为 y1 = x1 和 y2 = -x2，从而产生斜线而不是水平线。
图 3.3 显示了两条斜线段，其方程在清单 3.6 中定义。

![](img/594e550e178200545cb8e31ade2a3a07_87_0.png)

*图 3.3* 两条斜线段的图形

#### MATPLOTLIB 中的平行斜线

如果欧几里得平面中的两条线具有相同的斜率，则它们是平行的。清单 3.7 展示了 parallellines1.py 的内容，该文件演示了如何绘制平行斜线。

##### 清单 3.7：parallellines1.py

```python
import matplotlib.pyplot as plt
import numpy as np

# lower line
x1 = np.linspace(-5,5,num=200)
y1 = 2*x1

# upper line
x2 = np.linspace(-5,5,num=200)
y2 = 2*x2 + 3

# horizontal axis
x3 = np.linspace(-5,5,num=200)
y3 = 0*x3 + 0

# vertical axis
plt.axvline(x=0.0)

plt.axis([-5, 5, -10, 10])
plt.plot(x1,y1)
plt.plot(x2,y2)
plt.plot(x3,y3)
plt.show()
```

清单 3.7 使用你在清单 3.6 中看到的技术定义了三条线，其中两条线是斜线且平行，第三条线是水平线。运行清单 3.7 中的代码，你将看到图 3.4 中显示的结果。

![](img/594e550e178200545cb8e31ade2a3a07_88_0.png)

#### MATPLOTLIB 中的点网格

清单 3.8 展示了 `plotgrid.py` 的内容，该文件演示了如何绘制一个简单的网格。

##### 清单 3.8：multi_lines.py

```python
import matplotlib.pyplot as plt

x_coord = [ 50, 300, 175, 50]
y_coord = [ 50, 50, 150, 50]
plt.plot(x_coord,y_coord)
plt.scatter(x_coord,y_coord)
```

for x,y in zip(x_coord,y_coord):
    plt.text(x,y,'Coord ({x},{y})'.format(x=x,y=y))

x_coord = [ 175, 300,  50, 175]
y_coord = [  50, 150, 150, 50]
plt.plot(x_coord,y_coord)
plt.scatter(x_coord,y_coord)

for x,y in zip(x_coord,y_coord):
    plt.text(x,y,'Coord ({x},{y})'.format(x=x,y=y))
plt.show()
```

清单 3.8 定义了 NumPy 变量 `points`，该变量定义了一个包含三行四列的二维点列表。Pyplot API `plot()` 使用 `points` 变量来显示一个网格状图案。图 3.5 展示了清单 3.8 中定义的点网格。

![](img/594e550e178200545cb8e31ade2a3a07_89_0.png)

**图 3.5** 由清单 3.8 中的代码生成的点网格

#### MATPLOTLIB 中的点状网格

清单 3.9 展示了 `plotdottedgrid1.py` 的内容，该文件演示了如何绘制“点状”网格图案。

**清单 3.9: plotdottedgrid1.py**

```
import numpy as np
import pylab
from itertools import product
import matplotlib.pyplot as plt

fig = pylab.figure()
ax = fig.add_subplot(1,1,1)

ax.grid(which='major', axis='both', linestyle='--')

[line.set_zorder(3) for line in ax.lines]
fig.show() # to update

plt.gca().xaxis.grid(True)
plt.show()
```

清单 3.9 与清单 3.8 中的代码类似，因为两者都绘制了网格状图案；然而，前者渲染的是“点状”网格图案，而后者通过为 linestyle 参数指定值 '--' 来渲染“点状”网格图案。

清单 3.9 的下一部分调用了 `set_zorder()` 方法，该方法控制哪些项目显示在其他项目之上，例如点显示在线条之上，反之亦然。清单 3.9 的最后部分调用了 `gca().xaxis.grid(True)` 链式方法来显示垂直网格线。

你也可以使用 `plt.style` 指令为图形指定样式。以下代码片段指定了 Matplotlib 的经典样式：

```
plt.style.use('classic')
```

图 3.6 展示了基于清单 3.9 代码的“虚线”网格图案。

![](img/594e550e178200545cb8e31ade2a3a07_90_0.png)

#### MATPLOTLIB 中的两条线和图例

清单 3.10 展示了 `plotgrid2.py` 的内容，该文件演示了如何显示彩色网格。

**清单 3.10: two_lines_legend.py**

```
import matplotlib.pyplot as plt

# FIRST PLOT:
vals_x = [91,93,95,96,97,98,99,99,104,115]
vals_y = [1500,2000,3000,2500,1200,1500,2900,3200,5200,6500]
plt.plot(vals_x, vals_y) # alternate style
#plt.plot(vals_x, vals_y, label='First List')

# SECOND PLOT:
vals_x2 = [91,93,95,96,97,98,99,99,104,115]
vals_y2 = [1005,1006,1007,1008,1009,2031,3100,2033,3034,4035]
plt.plot(vals_x2, vals_y2)
#plt.plot(vals_x2, vals_y2, label='Second List') # alternate style

# generate line plot:
plt.plot(vals_x, vals_y)
plt.title("Random Pairs of Numbers")
plt.xlabel("Random X Values")
plt.ylabel("Random Y Values")
plt.legend(['First List','Second List'])
#plt.legend() # alternate style
plt.show()
```

清单 3.10 定义了 NumPy 变量 `data`，该变量定义了一个包含十行十列的二维点集。Pyplot API `plot()` 使用 `data` 变量来显示两条折线图，如图 3.7 所示。

![](img/594e550e178200545cb8e31ade2a3a07_91_0.png)

**图 3.7** 一对线段

#### MATPLOTLIB 中的图像加载

清单 3.11 展示了 `load_images2.py` 的内容，该文件演示了如何显示图像。

**清单 3.11: load_images2.py**

```
from sklearn.datasets import load_digits
from matplotlib import pyplot as plt

digits = load_digits()
#set interpolation='none'

fig = plt.figure(figsize=(3, 3))
plt.imshow(digits['images'][66], cmap="gray",
interpolation='none')
plt.show()
```

清单 3.11 以两条 `import` 语句开始，然后使用 `digits` 数据集的内容初始化 `digits` 变量。清单 3.11 的下一部分显示了 `digits` 数据集中其中一张图像的内容。运行清单 3.11 中的代码，你将看到图 3.8 中的图像。

![](img/594e550e178200545cb8e31ade2a3a07_92_0.png)

**图 3.8** 在 Matplotlib 中加载图像

#### MATPLOTLIB 中的棋盘格

清单 3.12 展示了 `checkerboard1.py` 的内容，该文件演示了如何显示棋盘格。

**清单 3.12: checkerboard1.py**

```
import matplotlib.pyplot as plt
from matplotlib import colors
import numpy as np

data = np.random.rand(10, 10) * 20

# create discrete colormap
cmap = colors.ListedColormap(['red', 'blue'])
bounds = [0,10,20]
norm = colors.BoundaryNorm(bounds, cmap.N)

fig, ax = plt.subplots()
ax.imshow(data, cmap=cmap, norm=norm)

# draw gridlines
ax.grid(which='major', axis='both', linestyle='-',
        color='k', linewidth=2)
ax.set_xticks(np.arange(-.5, 10, 1));
ax.set_yticks(np.arange(-.5, 10, 1));

plt.show()
```

清单 3.12 定义了 NumPy 变量 `data`，该变量定义了一个包含十行十列的二维点集。Pyplot API `plot()` 使用 `data` 变量来显示彩色网格状图案。图 3.9 展示了一个彩色网格，其方程式包含在清单 3.12 中。

![](img/594e550e178200545cb8e31ade2a3a07_93_0.png)

**图 3.9** 由 Matplotlib 生成的棋盘格

#### MATPLOTLIB 中的随机数据点

清单 3.13 展示了 `lin_reg_plot.py` 的内容，该文件演示了如何绘制随机点图。

**清单 3.13: lin_plot_reg.py**

```
import numpy as np
import matplotlib.pyplot as plt

trX = np.linspace(-1, 1, 101) # Linear space of 101 and [-1,1]

#Create the y function based on the x axis
trY = 2*trX + np.random.randn(*trX.shape)*0.4+0.2

#create figure and scatter plot of the random points
plt.figure()
plt.scatter(trX,trY)

# Draw one line with the line function
plt.plot(trX, .2 + 2 * trX)
plt.show()
```

清单 3.13 定义了 NumPy 变量 `trX`，它包含 101 个介于 -1 和 1 之间（包含端点）的等间距数字。变量 `trY` 分两部分定义：第一部分是 `2*trX`，第二部分是一个随机值，该值部分基于一维数组 `trX` 的长度。变量 `trY` 是这两个“部分”的总和，这创建了一条“模糊”的线段。

清单 3.13 的下一部分基于 `trX` 和 `trY` 中的值创建散点图，随后是 Pyplot API `plot()`，它渲染一条线段。图 3.10 展示了基于清单 3.13 代码的一组随机点。

![](img/594e550e178200545cb8e31ade2a3a07_94_0.png)

**图 3.10** 基于清单 3.13 代码的一组随机点

#### MATPLOTLIB 中的一组线段

清单 3.14 展示了 `line_segments.py` 的内容，该文件演示了如何在 Matplotlib 中绘制一组相连的线段。

**清单 3.14: line_segments.py**

```
import numpy as np
import matplotlib.pyplot as plt

x = [7,11,13,15,17,19,23,29,31,37]

plt.plot(x) # OR: plt.plot(x, 'ro-') or bo
plt.ylabel('Height')
plt.xlabel('Weight')
plt.show()
```

清单 3.14 定义了数组 `x`，其中包含一组硬编码的值。Pyplot API `plot()` 使用变量 `x` 来显示一组相连的线段。图 3.11 展示了运行清单 3.14 中代码的结果。

![](img/594e550e178200545cb8e31ade2a3a07_95_0.png)

**图 3.11** 一组相连的线段

#### MATPLOTLIB 中绘制多条线

清单 3.15 展示了 `plt_array2.py` 的内容，该文件演示了在 Matplotlib 中绘制多条线是多么容易。

**清单 3.15: plt_array2.py**

```
import matplotlib.pyplot as plt

x = [7,11,13,15,17,19,23,29,31,37]
data = [[8, 4, 1], [5, 3, 3], [6, 0, 2], [1, 7, 9]]
plt.plot(data, 'd-')
plt.show()
```

清单 3.15 定义了数组 `data`，其中包含一组硬编码的值。Pyplot API `plot()` 使用变量 `data` 来显示线段。图 3.12 展示了基于清单 3.15 代码的多条线。

![](img/594e550e178200545cb8e31ade2a3a07_95_1.png)

**图 3.12** Matplotlib 中的多条线

#### MATPLOTLIB 中的三角函数

你可以像使用 Matplotlib 绘制“常规”图形一样轻松地显示三角函数的图形。清单 3.16 展示了 `sincos.py` 的内容，该示例说明了如何在 Matplotlib 中绘制正弦函数和余弦函数。

**清单 3.16：sincos.py**

```python
import numpy as np
import math

x = np.linspace(0, 2*math.pi, 101)
s = np.sin(x)
c = np.cos(x)

import matplotlib.pyplot as plt
plt.plot(s)
plt.plot(c)
plt.show()
```

清单 3.16 使用 NumPy API `linspace()`、`sin()` 和 `cos()` 分别定义了 NumPy 变量 x、s 和 c。接下来，Pyplot API `plot()` 使用这些变量来显示正弦函数和余弦函数。图 3.13 展示了基于清单 3.16 代码绘制的两个三角函数图形。

![](img/594e550e178200545cb8e31ade2a3a07_96_0.png)

**图 3.13** 正弦和余弦三角函数

现在让我们来看一个由离散数据点组成的简单数据集，这是下一节的主题。

#### MATPLOTLIB 中的直方图

清单 3.17 展示了 `histogram1.py` 的内容，该示例说明了如何使用 Matplotlib 绘制直方图。

**清单 3.17：histogram1.py**

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5, 6, 7, 4]

plt.hist(x, bins = [1, 2, 3, 4, 5, 6, 7])
plt.title("Histogram")
plt.legend(["bar"])
plt.show()
```

清单 3.17 很直接：变量 x 被初始化为一组数字，随后是一段基于变量 x 中的数据渲染直方图的代码。运行清单 3.17 中的代码，你将看到图 3.14 所示的直方图。

![](img/594e550e178200545cb8e31ade2a3a07_97_0.png)

**图 3.14** 基于随机值的直方图

#### 基于 SQLITE3 表数据的直方图

清单 3.18 展示了 `rainfall_hist2.py` 的内容，该示例向你展示如何定义一个简单的 SQL 查询，以基于降雨量表中的数据创建直方图。

**清单 3.18：rainfall_hist3.py**

```python
import sqlite3
import pandas as pd
import matplotlib.pyplot as plt

sql = """
    SELECT
    cast(centimeters/5.00 as int)*5 as cent_floor,
    count(*) as count
FROM rainfall
GROUP by 1
ORDER by 1;
"""

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query(sql, con)
con.close()

print("=> Histogram of Rainfall:")
print(df)

#df.hist(column='count', bins=7, grid=False, rwidth=1.0,
#        color='red')
df.hist(column='count', bins=14, grid=False, rwidth=.8,
        color='red')
plt.show()
```

清单 3.18 以几个 `import` 语句开始，然后用一条从 `rainfall` 表中选择数据的 SQL 语句初始化变量 `sql`。清单 3.18 的下一部分初始化了用于访问 `mytools.db` 数据库的变量 `con`，然后使用执行变量 `sql` 中包含的 SQL 语句的结果来填充 Pandas 数据框 `df`。现在运行清单 3.18 中的代码，你将看到以下输出：

```
=> Histogram of Rainfall:
   bucket_floor    bucket_name  count
0             0   FROM 0 TO 10     27
1            10  FROM 10 TO 20     14
2            20  FROM 20 TO 30      9
3            30  FROM 30 TO 40      9
4            40  FROM 40 TO 50      3
5            50  FROM 50 TO 60      2
6            60  FROM 60 TO 70      1
```

图 3.15 所示的直方图就是根据这些数据创建的。

![](img/594e550e178200545cb8e31ade2a3a07_98_0.png)

**图 3.15** 基于降雨数据的直方图

#### 在 MATPLOTLIB 中绘制条形图

清单 3.19 展示了 `barchart1.py` 的内容，该示例说明了如何在 Matplotlib 中绘制条形图。

**清单 3.19：barchart1.py**

```python
import matplotlib.pyplot as plt

x = [3, 1, 3, 12, 2, 4, 4]
y = [3, 2, 1, 4, 5, 6, 7]

plt.bar(x, y)

plt.title("Bar Chart")
plt.legend(["bar"])
plt.show()
```

清单 3.19 包含一个 `import` 语句，随后是初始化为数字列表的变量 `x` 和 `y`。接下来，通过调用 `plt` 类的 `bar()` 方法生成条形图。最后的代码块为条形图设置标题和图例，然后显示条形图。运行清单 3.19 中的代码，你将看到图 3.16 所示的饼图。

![](img/594e550e178200545cb8e31ade2a3a07_99_0.png)

**图 3.16** 使用 Matplotlib 绘制的条形图

清单 3.20 展示了 `barchart2.py` 的内容，该示例说明了如何在 Matplotlib 中绘制条形图。

**清单 3.20：barchart2.py**

```python
import matplotlib.pyplot as plt

plt.bar([0.25,1.25,2.25,3.25,4.25],
        [50,40,70,80,20],
        label="GDP1",width=.5)
plt.bar([.75,1.75,2.75,3.75,4.75],
        [80,20,20,50,60],
        label="GDP2", color='r',width=.5)

plt.legend()
plt.xlabel('Months')
plt.ylabel('GDP (Billion Euros)')
plt.title('Bar Chart Comparison')
```

清单 3.20 包含一个 `import` 语句，随后是两个并排显示的条形图的定义。请注意，每个条形图的定义都涉及指定 `x` 和 `y`（即使它们没有被显式包含），然后是 `label` 和 `width` 参数的值。最后的代码块为水平轴和垂直轴设置图例和标签。运行清单 3.20 中的代码，你将看到图 3.17 所示的条形图。

![](img/594e550e178200545cb8e31ade2a3a07_100_0.png)

**图 3.17** 由清单 3.20 中的代码生成的两个条形图

#### 在 MATPLOTLIB 中绘制饼图

清单 3.21 展示了 `piechart1.py` 的内容，该示例说明了如何在 Matplotlib 中绘制饼图。

**清单 3.21：piechart1.py**

```python
import numpy as np

# data to display on plots
x = [1, 2, 3, 4]

# explode the first wedge:
e =(0.1, 0, 0, 0)
plt.pie(x, explode = e)
plt.title("Pie chart")
plt.show()
```

清单 3.21 包含一个 `import` 语句，随后是初始化为数字列表的变量 `x` 和 `e`。`x` 的值用于计算饼图每个“扇区”的相对大小，而变量 `e` 的值表示第一个饼图扇区被轻微“分离”（由 `e` 中的值 0.1 表示）。运行清单 3.21 中的代码，你将看到图 3.18 所示的饼图。

![](img/594e550e178200545cb8e31ade2a3a07_101_0.png)

**图 3.18** 由清单 3.21 中的代码生成的饼图

#### MATPLOTLIB 中的热力图

清单 3.22 展示了 `heatmap1.py` 的内容，该示例说明了如何在 Matplotlib 中渲染热力图。

**清单 3.22：heatmap1.py**

```python
import numpy as np

data = np.random.random((16, 16))
plt.imshow(data, cmap='tab20_r', interpolation='nearest')
plt.show()
```

清单 3.22 包含一个 `import` 语句，随后是初始化为 16x16 随机值矩阵的变量 `data`。下一个代码片段渲染热力图，最后的代码片段显示热力图。运行清单 3.22 中的代码，你将看到图 3.19 所示的图像。

![](img/594e550e178200545cb8e31ade2a3a07_102_0.png)

**图 3.19** 由清单 3.22 中的代码生成的热力图

#### 将绘图保存为 PNG 文件

清单 3.23 展示了 `matplot2png.py` 的内容，该示例向你展示如何将图形图像保存为 PNG 文件。

**清单 3.23：matplot2png.py**

```python
import matplotlib.pyplot as plt
import numpy as np

outfile="graph1.png"

plt.figure()
plt.plot(range(6))

fig, ax = plt.subplots()

ax.plot([2, 3, 4, 5, 5, 6, 6],
        [5, 7, 1, 3, 4, 6 ,8])

ax.plot([1, 2, 3, 4, 5],
        [2, 3, 4, 5, 6])

x = np.linspace(0, 12, 100)
plt.plot(np.sin(x))
plt.plot(np.linspace(-4,4,50))

plt.savefig(outfile, dpi=300)
```

清单 3.23 包含 `import` 语句，随后是变量 `outfile`，它被初始化为将保存到文件系统的 PNG 文件名。PNG 文件的内容包括一个正弦波和一组线段。运行清单 3.23 中的代码，你将看到图 3.20 所示的图像。

#### 使用 SWEETVIZ

SweetViz 是一个开源的 Python 模块，它能基于五行 Python 代码生成以 HTML 网页形式呈现的、极其详细的可视化图表。

作为简单示例，清单 3.24 展示了 `sweetviz1.py` 的内容，该文件生成了 Scikit-learn 中可用的 `Iris` 数据集各方面的可视化图表。

**清单 3.24：sweetviz1.py**

```python
import sweetviz as sv
import seaborn as sns

df = sns.load_dataset('iris')
report = sv.analyze(df)
report.show_html()
```

清单 3.24 以两条 `import` 语句开头，随后是用 `Iris` 数据集的内容初始化变量 `df`。接下来的代码片段将变量 `report` 初始化为调用 SweetViz 中 `analyze()` 方法的结果，然后是一个生成包含分析结果的 HTML 网页的代码片段。

从命令行启动代码，你将在同一目录下看到一个名为 `SWEETVIZ_REPORT.html` 的新 HTML 网页。图 3.21 展示了网页 `SWEETVIZ_REPORT.html` 的内容。

**图 3.21** Iris 数据集分析

#### 使用 SKIMPY

Skimpy 是一个开源的 Python 模块，它可以直接从命令行生成数据集的分析结果：无需 Python 代码。使用以下命令安装 Skimpy：

```
pip3 install skimpy
```

启动以下命令来分析 Titanic 数据集（或你选择的其他数据集），并将输出重定向到一个文本文件（后者是可选的）：

```
skimpy titanic.csv >titanic_out.txt
```

图 3.22 展示了上述命令生成的输出内容。

| dataframe | 值 | 列类型 | 计数 |
|---|---|---|---|
| 行数 | 891 | object | 7 |
| 列数 | 15 | int64 | 4 |
| | | float64 | 2 |
| | | float64 | 2 |

| | 缺失值 | 完整率 | 均值 | 标准差 | p0 | p25 | p75 | p100 | 直方图 |
|---|---|---|---|---|---|---|---|---|---|
| survived | 0 | 1.0 | 0.38 | 0.49 | 0.0 | 0.0 | 1.0 | 1.0 | ▌ |
| pclass | 0 | 1.0 | 2.31 | 0.84 | 1.0 | 2.0 | 3.0 | 3.0 | ▌ |
| age | 177 | 0.80 | 29.7 | 14.53 | 0.42 | 20.12 | 38.0 | 80.0 | ▌ |
| sibsp | 0 | 1.0 | 0.52 | 1.1 | 0.0 | 0.0 | 1.0 | 8.0 | ▌ |
| parch | 0 | 1.0 | 0.38 | 0.81 | 0.0 | 0.0 | 0.0 | 6.0 | ▌ |
| fare | 0 | 1.0 | 32.2 | 49.69 | 0.0 | 7.91 | 31.0 | 512.33 | ▌ |

**图 3.22** Titanic 数据集分析

#### MATPLOTLIB 中的 3D 图表

清单 3.25 展示了 `matplot_3d.py` 的内容，该文件演示了如何在 Matplotlib 中渲染 3D 图形。

**清单 3.25：`matplot_3d.py`**

```python
import matplotlib.pyplot as plt
import numpy as np

zline = np.linspace(0,40,1000)
xline = 2*np.sin(2*zline)
yline = 3*np.cos(3*zline)

ax = plt.axes(projection="3d")
ax.plot3D(xline,yline,zline, 'red', linewidth=4)
plt.show()
```

清单 3.25 包含 `import` 语句，随后是通过 NumPy 的 `linspace()`、`sin()` 和 `cos()` 方法分别初始化的变量 `zline`、`xline` 和 `yline`。清单 3.25 的下一部分初始化变量 `ax` 以显示 3D 图形，该图形由最后的代码片段渲染。启动清单 3.25 中的代码，你将看到图 3.23 所示的图像。

**图 3.23** 3D 图形

#### 使用 MPLFINANCE 绘制金融数据

本节包含一个基于 Python 的代码示例，向你展示如何绘制给定股票的金融数据。首先，确保你已安装必要的 Python 库，如下所示：

```
pip3 install mplfinance
```

清单 3.26 展示了 `financial_mpl.py` 的内容，该文件演示了如何在 Matplotlib 中绘制金融数据。

**清单 3.26：financial_mpl.py**

```python
#optional:
import sys
sys.path.append('/usr/local/lib/python3.9/site-packages')

import matplotlib.pyplot as plt
import pandas as pd

csvfile="aapl.csv"
daily = pd.read_csv(csvfile,index_col=0,parse_dates=True)
daily.index.name = 'Date'

print("daily.head():")
print(daily.head())
print()

print("daily.tail():")
print(daily.tail())

import mplfinance as mpf
mpf.plot(daily)

#Plot types: ohlc, candle, line, renko, and pnf
```

清单 3.26 包含 `import` 语句，随后是包含 2017 和 2018 年 AAPL 数据的变量 `csvfile`。接下来，变量 `daily` 用 `aapl.csv` 的内容初始化，然后是一段打印 `aapl.csv` 中前 5 行和最后 5 行数据的代码块。

最后的代码片段调用 `mpf` 类（从 `mplfinance` 导入）的 `plot()` 方法来渲染图表。启动清单 3.26 中的代码，你将看到以下输出：

```
daily.head():
            Open        High  ...    Adj Close    Volume
Date                ...                 
2017-01-03  115.800003  116.330002  ...  114.311760  28781900
2017-01-04  115.849998  116.510002  ...  114.183815  21118100
2017-01-05  115.919998  116.860001  ...  114.764473  22193600
2017-01-06  116.779999  118.160004  ...  116.043915  31751900
2017-01-09  117.949997  119.430000  ...  117.106812  33561900

[5 rows x 6 columns]
```

```
daily.tail():

            Open        High  ...    Adj Close    Volume
Date                                              ...          
2018-01-12  176.179993  177.360001  ...   177.089996  25418100
2018-01-16  177.899994  179.389999  ...   176.190002  29565900
2018-01-17  176.149994  179.250000  ...   179.100006  34386800
2018-01-18  179.369995  180.100006  ...   179.259995  31193400
2018-01-19  178.610001  179.580002  ...   178.460007  31269600

[5 rows x 6 columns]
```

图 3.24 展示了基于清单 3.26 中代码的金融数据图表。

**图 3.24** 2017 和 2018 年金融数据图表

#### 使用 SQLITE3 数据绘制图表和图形

清单 3.27 展示了 `rainfall_multiple.py` 的内容，该文件向你展示如何从 sqlite3 数据库中提取的数据生成多个图表和图形。

**清单 3.27：rainfall_multiple.py**

```python
import sqlite3
import pandas as pd
import matplotlib.pyplot as plt

sql = """
    SELECT
    cast(centimeters/5.00 as int)*5 as cent_floor,
    count(*) as count
FROM rainfall
GROUP by 1
ORDER by 1;
"""

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query(sql, con)
con.close()

###############################################
# generate 7 types of charts/graphs
# and save them as PNG or TIFF files
###############################################
df.hist(column='count', bins=14, grid=False, rwidth=.8,
        color='red')
plt.savefig("rainfall_histogram.tiff")

df.plot.pie(y='count',figsize=(8,6))
plt.savefig("rainfall_pie.png")

df.plot.line(y='count',figsize=(8,6))
plt.savefig("rainfall_line.png")

df.plot.scatter(y='count',x='cent_floor',figsize=(8,6))
plt.savefig("rainfall_scatter.png")

df.plot.box(figsize=(8,6))
plt.savefig("rainfall_box.png")

df.plot.hexbin(x='count', y='cent_floor',gridsize=30,
               figsize=(8,6))
plt.savefig("rainfall_hexbin.png")
df["cent_floor"].plot.kde()
plt.savefig("rainfall_kde.png")

df["count"].hist()
df.plot.line(x='count', y='cent_floor', figsize=(8,6))
df.plot.scatter(x='count', y='cent_floor', figsize=(8,6))
df.plot.box(figsize=(8,6))
df.plot.hexbin(x='count', y='cent_floor',gridsize=30,
               figsize=(8,6))
df.plot.pie(y='cost', figsize=(8, 6))
df["cent_floor"].plot.kde()
```

清单 3.27 包含几条 `import` 语句，然后用一条从 `rainfall` 表中选择数据的 SQL 语句初始化变量 `sql`。清单 3.27 的下一部分初始化变量 `con` 以访问 `mytools.db` 数据库，然后用执行变量 `sql` 中包含的 SQL 语句的结果填充 Pandas 数据框 `df`。

清单 3.27 的下一部分包含用于渲染各种类型图表和图形（直方图、饼图、折线图、散点图、箱线图、六边形分箱图和核密度估计图）的代码片段对。启动清单 3.27 中的代码，你将看到以下输出：

```
=> 降雨量直方图：
   cent_floor  count
```

0 0 14
1 5 13
2 10 4
3 15 10
4 20 3
5 25 6
6 30 3
7 35 6
8 40 2
9 45 1
10 50 1
11 55 1
12 60 1

除了前面的输出，你还会在启动代码的同一目录下看到以下文件（如代码清单3.27所示）：

```
rainfall_histogram.tiff
rainfall_pie.png
rainfall_line.png
rainfall_scatter.png
rainfall_box.png
rainfall_hexbin.png
rainfall_kde.png
```

### 总结

本章首先对Matplotlib进行了非常简短的介绍，并附有显示Matplotlib中可用颜色的代码示例。
然后你学习了如何渲染水平线、斜线、平行线和点阵。此外，你还学习了如何加载图像、显示棋盘格图案以及绘制三角函数。你还看到了如何渲染直方图、条形图、饼图和热力图。
接下来，你看到了如何创建3D图，以及如何渲染金融数据和来自sqlite3数据库的数据图表。

## 第4章

### 用于数据可视化的SEABORN

本章介绍了几种数据可视化工具，包括Seaborn和Bokeh。本章还对Scikit-learn（通常导入为sklearn）进行了简要介绍。
本章的第一部分向你介绍了用于数据可视化的Seaborn，它是Matplotlib之上的一个层。虽然Seaborn没有Matplotlib的所有功能，但它提供了一套更简单的API来渲染图表和图形。
本章的第二部分对Bokeh进行了非常简短的介绍，并附有一个代码示例，展示了如何在Bokeh中相对轻松地创建更具艺术感的图形效果。
本章的第三部分向你介绍了Scikit-learn，这是一个非常强大的Python库，支持许多机器学习算法，也支持可视化。如果你是机器学习新手，请不要担心：本节不需要机器学习背景就能理解Python代码示例。

#### 使用SEABORN

Seaborn是一个用于数据可视化的Python库，它也提供了Matplotlib的高级接口。Seaborn比Matplotlib更容易使用，并且实际上扩展了Matplotlib，但请记住，Seaborn不如Matplotlib强大。
Seaborn解决了Matplotlib的两个挑战。第一个涉及Matplotlib的默认参数。Seaborn使用不同的参数，这比Matplotlib绘图的默认渲染提供了更大的灵活性。Seaborn解决了Matplotlib默认值在颜色、上下轴刻度线和样式（以及其他方面）等方面的限制。
此外，Seaborn使得绘制整个数据帧（有点像Pandas）比在Matplotlib中更容易。然而，由于Seaborn扩展了Matplotlib，了解后者是有利的，并将简化你的学习曲线。

##### SEABORN的特性

Seaborn提供了一套很好的特性和有用的方法来控制数据的显示，其中一些列在这里：

- 缩放Seaborn图
- 设置绘图样式
- 设置图形大小
- 旋转标签文本
- 设置xlim或ylim
- 设置对数刻度
- 添加标题

一些有用的Seaborn方法列在这里：

- plt.xlabel()
- plt.ylabel()
- plt.annotate()
- plt.legend()
- plt.ylim()
- plt.savefig()

Seaborn支持各种内置数据集，就像NumPy和Pandas一样，包括鸢尾花数据集和泰坦尼克号数据集，你都将在后续章节中看到。作为起点，下一节包含显示Seaborn中所有可用内置数据集的代码。

#### SEABORN数据集名称

代码清单4.1显示了dataset_names.py的内容，该文件显示了Seaborn内置数据集，我们将在后续章节中使用其中一个来在Seaborn中渲染热力图。

**代码清单4.1：dataset_names.py**

```
import seaborn as sns

names = sns.get_dataset_names()
for name in names:
    print("name:", name)
```

代码清单4.1包含一个`import`语句，然后是变量`names`，它用`Seaborn`中内置数据集名称的集合初始化。下一部分包含一个循环，遍历变量`names`中的数据集名称并显示它们的值。启动代码清单4.1中的代码，你将看到以下输出：

```
name: anagrams
name: anscombe
name: attention
name: brain_networks
name: car_crashes
name: diamonds
name: dots
name: exercise
name: flights
name: fmri
name: gammas
name: geyser
name: iris
name: mpg
name: penguins
name: planets
name: taxis
name: tips
name: titanic
```

下一节中的三行代码示例向你展示了如何显示内置“tips”数据集中的行。

#### SEABORN内置数据集

代码清单4.2显示了`seaborn_tips.py`的内容，该文件说明了如何将`tips`数据集读入数据帧并显示数据集的前五行。

**代码清单4.2：seaborn_tips.py**

```
import seaborn as sns

df = sns.load_dataset("tips")
print(df.head())
```

代码清单4.2非常简单：导入`seaborn`后，变量`df`用内置数据集`tips`中的数据初始化，`print()`语句显示`df`的前五行。请注意，`load_dataset()` API搜索在线或内置数据集。代码清单4.2的输出如下：

| total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | Female | No | Sun | Dinner | 2 |
| 1 | 10.34 | 1.66 | Male | No | Sun | Dinner | 3 |
| 2 | 21.01 | 3.50 | Male | No | Sun | Dinner | 3 |
| 3 | 23.68 | 3.31 | Male | No | Sun | Dinner | 2 |
| 4 | 24.59 | 3.61 | Female | No | Sun | Dinner | 4 |

#### SEABORN中的鸢尾花数据集

代码清单4.3显示了`seaborn_iris.py`的内容，该文件说明了如何绘制鸢尾花数据集。

**代码清单4.3：seaborn_iris.py**

```
import seaborn as sns
import matplotlib.pyplot as plt

# Load iris data
iris = sns.load_dataset("iris")

# Construct iris plot
sns.swarmplot(x="species", y="petal_length", data=iris)

# Show plot
plt.show()
```

代码清单4.3导入了Seaborn和matplotlib.pyplot，然后用内置鸢尾花数据集的内容初始化变量iris。接下来，`swarmplot()` API显示一个图表，其水平轴标记为species，垂直轴标记为petal_length，显示的点来自鸢尾花数据集。

图4.1根据代码清单4.3中的代码显示了鸢尾花数据集中的图像。

![](img/594e550e178200545cb8e31ade2a3a07_114_0.png)

**图4.1** 鸢尾花数据集。

#### SEABORN中的泰坦尼克号数据集

代码清单4.4显示了`seaborn_titanic_plot.py`的内容，该文件说明了如何绘制泰坦尼克号数据集。

**代码清单4.4：seaborn_titanic_plot.py**

```
import matplotlib.pyplot as plt
import seaborn as sns

titanic = sns.load_dataset("titanic")
g = sns.factorplot("class", "survived", "sex",
    data=titanic, kind="bar", palette="muted", legend=False)

plt.show()
```

代码清单4.4包含与代码清单4.3相同的`import`语句，然后用内置泰坦尼克号数据集的内容初始化变量`titanic`。接下来，`factorplot()` API显示一个图表，其数据集属性在API调用中列出。图4.2根据代码清单4.4中的代码显示了泰坦尼克号数据集中数据的图表。

![](img/594e550e178200545cb8e31ade2a3a07_115_0.png)

**图4.2** 泰坦尼克号数据集的直方图。

#### 从SEABORN中的泰坦尼克号数据集提取数据（1）

代码清单4.5显示了`seaborn_titanic.py`的内容，该文件说明了如何从泰坦尼克号数据集中提取数据子集。

**代码清单4.5：seaborn_titanic.py**

```
import matplotlib.pyplot as plt
import seaborn as sns

titanic = sns.load_dataset("titanic")
print("titanic info:")
titanic.info()

print("first five rows of titanic:")
print(titanic.head())

print("first four ages:")
print(titanic.loc[0:3,'age'])

print("fifth passenger:")
print(titanic.iloc[4])

#print("first five ages:")
#print(titanic['age'].head())

#print("first five ages and gender:")
#print(titanic[['age','sex']].head())

#print("descending ages:")
#print(titanic.sort_values('age', ascending = False).head())

#print("older than 50:")
#print(titanic[titanic['age'] > 50])

#print("embarked (unique):")
#print(titanic['embarked'].unique())

#print("survivor counts:")
#print(titanic['survived'].value_counts())

#print("counts per class:")
#print(titanic['pclass'].value_counts())

#print("max/min/mean/median ages:")
#print(titanic['age'].max())
#print(titanic['age'].min())
#print(titanic['age'].mean())
#print(titanic['age'].median())
```

代码清单4.5包含与代码清单4.4相同的`import`语句，然后用内置`Titanic`数据集的内容初始化变量`titanic`。代码清单4.5的下一部分显示了`Titanic`数据集的各个方面，例如其结构、前五行、前四个年龄以及第五位乘客的详细信息。

如你所见，有一大块“注释掉”的代码，你可以取消注释以查看相关输出，例如年龄、性别、50岁以上的人、唯一行等等。代码清单4.5的输出如下：

```python
print(titanic['age'].mean())
```

泰坦尼克号数据集信息：
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 891 entries, 0 to 890
Data columns (total 15 columns):
 #   Column       Non-Null Count  Dtype   
---  ------       --------------  -----   
 0   survived     891 non-null    int64   
 1   pclass       891 non-null    int64   
 2   sex          891 non-null    object  
 3   age          714 non-null    float64 
 4   sibsp        891 non-null    int64   
 5   parch        891 non-null    int64   
 6   fare         891 non-null    float64 
 7   embarked     889 non-null    object  
 8   class        891 non-null    category
 9   who          891 non-null    object  
 10  adult_male   891 non-null    bool    
 11  deck         203 non-null    category
 12  embark_town  889 non-null    object  
 13  alive        891 non-null    object  
 14  alone        891 non-null    bool    
dtypes: bool(2), category(2), float64(2), int64(4), object(5)
memory usage: 80.6+ KB

泰坦尼克号数据集前五行：
   survived  pclass     sex   age  sibsp  parch     fare embarked  class    who  adult_male deck  embark_town alive  alone
0         0       3    male  22.0      1      0   7.2500        S  Third    man        True  NaN  Southampton    no  False
1         1       1  female  38.0      1      0  71.2833        C  First  woman       False    C    Cherbourg   yes  False
2         1       3  female  26.0      0      0   7.9250        S  Third  woman       False  NaN  Southampton   yes   True
3         1       1  female  35.0      1      0  53.1000        S  First  woman       False    C  Southampton   yes  False
4         0       3    male  35.0      0      0   8.0500        S  Third    man        True  NaN  Southampton    no   True

前四个年龄：
0    22.0
1    38.0
2    26.0
3    35.0
Name: age, dtype: float64

第五位乘客信息：
survived                  0
pclass                    3
sex                    male
age                      35
sibsp                     0
parch                     0
fare                   8.05
embarked                  S
class                 Third
who                     man
adult_male             True
deck                    NaN
embark_town      Southampton
alive                     no
alone                   True
Name: 4, dtype: object

各等级乘客数量：
3    491
1    216
2    184
Name: pclass, dtype: int64

年龄最大值/最小值/平均值/中位数：
80.0
0.42
29.69911764705882
28.0

#### 在SEABORN中从泰坦尼克号数据集提取数据（2）

清单4.6展示了`seaborn_titanic2.py`的内容，该文件演示了如何从泰坦尼克号数据集中提取数据子集。

##### 清单4.6：seaborn_titanic2.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

titanic = sns.load_dataset("titanic")

# 返回一个标量值
# titanic.ix[4, 'age']
print("age:",titanic.at[4, 'age'])

# 返回一个名为'age'的Series，包含与索引标签4和5关联的年龄值
# titanic.ix[[4, 5], 'age']
print("series:",titanic.loc[[4, 5], 'age'])

# 返回一个名为'4'的Series，包含与该行关联的年龄和票价值
# titanic.ix[4, ['age', 'fare']]
print("series:",titanic.loc[4, ['age', 'fare']])

# 返回一个包含第4行和第5行，以及'age'和'fare'列的DataFrame
# titanic.ix[[4, 5], ['age', 'fare']]
print("data frame:",titanic.loc[[4, 5], ['age', 'fare']])

query = titanic[
    (titanic.sex == 'female')
    & (titanic['class'].isin(['First', 'Third']))
    & (titanic.age > 30)
    & (titanic.survived == 0)
]
print("query:",query)
```

清单4.6包含与清单4.5相同的`import`语句，然后使用内置的`Titanic`数据集内容初始化变量`titanic`。接下来的代码片段显示了数据集中索引为4的乘客的年龄（等于35）。

以下代码片段显示了数据集中索引值为4和5的乘客的年龄：

```python
print("series:",titanic.loc[[4, 5], 'age'])
```

下一个代码片段显示了数据集中索引为4的乘客的年龄和票价，随后另一个代码片段显示了数据集中索引为4和5的乘客的年龄和票价。

清单4.6的最后一部分是最有趣的部分：它定义了一个变量`query`，如下所示：

```python
query = titanic[
    (titanic.sex == 'female')
    & (titanic['class'].isin(['First', 'Third']))
    & (titanic.age > 30)
    & (titanic.survived == 0)
]
```

前面的代码块将检索那些在头等舱或三等舱、年龄超过30岁且在事故中未能幸存的女性乘客。清单4.6的完整输出如下：

```
age: 35.0
series: 4    35.0
5    NaN
Name: age, dtype: float64
series: age    35
fare    8.05
Name: 4, dtype: object
data frame:    age    fare
4  35.0  8.0500
5  NaN  8.4583
query:    survived pclass    sex    age sibsp parch    fare embarked  class
18        0       3  female  31.00      1     0  18.0000        S  Third
40        0       3  female  40.00      1     0   9.4750        S  Third
132       0       3  female  47.00      1     0  14.5000        S  Third
167       0       3  female  45.00      1     4  27.9000        S  Third
177       0       1  female  50.00      0     0  28.7125        C  First
254       0       3  female  41.00      0     2  20.2125        S  Third
276       0       3  female  45.00      0     0   7.7500        S  Third
362       0       3  female  45.00      0     1  14.4542        C  Third
396       0       3  female  31.00      0     0   7.8542        S  Third
503       0       3  female  37.00      0     0   9.5875        S  Third
610       0       3  female  39.00      1     5  31.2750        S  Third
638       0       3  female  41.00      0     5  39.6875        S  Third
657       0       3  female  32.00      1     1  15.5000        Q  Third
678       0       3  female  43.00      1     6  46.9000        S  Third
736       0       3  female  48.00      1     3  34.3750        S  Third
767       0       3  female  30.50      0     0   7.7500        Q  Third
885       0       3  female  39.00      0     5  29.1250        Q  Third
```

#### 在SEABORN中可视化PANDAS数据集

清单4.7展示了`pandas_seaborn.py`的内容，该文件演示了如何在Seaborn中显示Pandas数据集。

##### 清单4.7：pandas_seaborn.py

```python
import pandas as pd
import random
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.DataFrame()

df['x'] = random.sample(range(1, 100), 25)
df['y'] = random.sample(range(1, 100), 25)

print("top five elements:")
print(df.head())

# 显示密度图
#sns.kdeplot(df.y)

# 显示密度图
#sns.kdeplot(df.y, df.x)

#sns.distplot(df.x)

# 显示直方图
#plt.hist(df.x, alpha=.3)
#sns.rugplot(df.x)

# 显示箱线图
#sns.boxplot([df.y, df.x])

# 显示小提琴图
#sns.violinplot([df.y, df.x])

# 显示热力图
#sns.heatmap([df.y, df.x], annot=True, fmt="d")

# 显示聚类图
#sns.clustermap(df)

# 显示数据点的散点图
sns.lmplot('x', 'y', data=df, fit_reg=False)
plt.show()
```

清单4.7包含几个熟悉的`import`语句，随后将Pandas变量`df`初始化为一个Pandas DataFrame。接下来的两个代码片段初始化了数据框的列和行，`print()`语句显示了前五行。

为了方便起见，清单4.7包含了一系列“被注释掉的”代码片段，这些片段使用Seaborn来渲染密度图、直方图、箱线图、小提琴图、热力图和聚类图。取消注释您感兴趣的部分以查看相关的图表。清单4.7的输出如下：

```
top five elements:
   x   y
0  52  34
1  31  47
2  23  18
3  34  70
4  71   1
```

图4.3展示了基于清单4.7代码的泰坦尼克号数据集中数据的图表。

![](img/594e550e178200545cb8e31ade2a3a07_121_0.png)

**图4.3** 通过Seaborn显示的Pandas DataFrame。

#### SEABORN热力图

清单4.8展示了`heatmap1.py`的内容，该文件显示了来自Seaborn内置数据集的热力图。

##### 清单4.8：heatmap1.py

```python
import seaborn as sns
import matplotlib.pyplot as plt

data = sns.load_dataset("flights")
data = data.pivot("month", "year", "passengers")

print("data.head():")
print(data.head())

sns.heatmap(data)
plt.show()
```

清单4.8包含两个`import`语句，随后变量`data`使用名为`flights`的Seaborn内置数据集内容进行初始化。接下来的代码片段调用`pivot()`方法，从数据集中选择`month`、`year`和`passengers`属性。下一部分代码显示了数据集的前五行，随后是一个渲染热力图的代码块，您将看到以下输出：

```
data.head():
year  1949  1950  1951  1952  1953  1954  1955  1956  1957  1958  1959  1960
month                                                                      
Jan   112   115   145   171   196   204   242   284   315   340   360   417
Feb   118   126   150   180   196   188   233   277   301   318   342   391
Mar   132   141   178   193   236   235   267   317   356   362   406   419
Apr   129   135   163   181   235   227   269   313   348   348   396   461
May   121   125   172   183   229   234   270   318   355   363   420   472
```

图4.4展示了基于清单4.8代码的`flights`数据集中数据的热力图。

![](img/594e550e178200545cb8e31ade2a3a07_122_0.png)

**图4.4** 作为Seaborn热力图显示的Pandas DataFrame。

#### SEABORN 散点图矩阵

本节包含多个基于 Python 的代码示例，向您展示如何使用 `Seaborn pair_plot()` 方法来绘制散点图矩阵。清单 4.9 展示了 `seaborn_pairplot1.py` 的内容，该文件使用 `Iris` 数据集绘制了一个散点图矩阵。

##### 清单 4.9：`seaborn_pairplot1.py`

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt

# load iris data
iris = sns.load_dataset("iris")

df = pd.DataFrame(iris)

# construct and display iris plot
g = sns.pairplot(df, height=2, aspect=1.0)
plt.show()
```

清单 4.9 以 `import` 语句开头，随后是变量 `iris`，它使用 `Seaborn` 内置的名为 `iris` 的数据集内容进行初始化。接下来的代码片段使用数据集内容初始化变量 `df`。最后的代码块基于变量 `df` 的内容生成散点图矩阵，然后显示该图。图 4.5 展示了基于清单 4.9 中代码的 `iris` 数据集数据的绘图。

![](img/594e550e178200545cb8e31ade2a3a07_123_0.png)

清单 4.10 展示了 `seaborn_pairplot2.py` 的内容，该文件使用 Iris 数据集渲染散点图矩阵。

##### 清单 4.10：`seaborn_pairplot2.py`

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt

# load iris data
iris = sns.load_dataset("iris")

df = pd.DataFrame(iris)

# IRIS columns:
# sepal_length,sepal_width,petal_length,petal_width,species

# plot a subset of columns:
plot_columns = ['sepal_length', 'sepal_width']
sns.pairplot(df[plot_columns])
plt.show()

# specify KDE for the diagonal:
sns.pairplot(df[plot_columns], diag_kind='kde')
plt.show()
```

清单 4.10 以与清单 4.9 相同的代码开头，随后是变量 `plot_columns`，其中包含 iris 数据集中与花萼相关的属性。接下来的代码块生成散点图矩阵并显示其内容，然后是一个代码片段，该片段生成一个散点图矩阵，其参数 `diag_kind` 等于 kde。
图 4.6 展示了基于清单 4.10 中代码的 iris 数据集数据的散点图矩阵。

![](img/594e550e178200545cb8e31ade2a3a07_124_0.png)

图 4.6 Iris 数据的 Seaborn 散点图矩阵。

图 4.7 展示了基于清单 4.10 中代码的 `iris` 数据集数据的散点图矩阵，其中 `kde` 属性值被指定。

![](img/594e550e178200545cb8e31ade2a3a07_125_0.png)

#### 什么是 BOKEH？

Bokeh 是一个开源项目，它依赖于 `Matplotlib` 以及 `Scikit-learn`。正如您将在后续代码示例中看到的，Bokeh 生成一个基于 `Python` 代码的 HTML 网页，然后在浏览器中启动该网页。Bokeh 和 `D3.js`（一个基于 SVG 的 JavaScript 抽象层）都提供了优雅的可视化效果，支持动画效果和用户交互。

Bokeh 能够快速创建统计可视化，并且可以与 `Python` Flask 和 Django 等其他工具配合使用。除了 `Python`，Bokeh 还支持 Julia、Lua 和 R（生成的是 JSON 文件而不是 HTML 网页）。

清单 4.11 展示了 `bokeh_trig.py` 的内容，该文件说明了如何使用各种 Bokeh API 创建图形效果。

##### 清单 4.11：`bokeh_trig.py`

```python
# pip3 install bokeh
from bokeh.plotting import figure, output_file, show
from bokeh.layouts import column
import bokeh.colors as colors
import numpy as np
import math

deltaY = 0.01
maxCount = 150
width = 800
height = 400
band_width = maxCount/3

x = np.arange(0, math.pi*3, 0.05)
y1 = np.sin(x)
y2 = np.cos(x)

white = colors.RGB(255,255,255)

fig1 = figure(plot_width = width, plot_height = height)

for i in range(0,maxCount):
    rgb1 = colors.RGB(i*255/maxCount, 0, 0)
    rgb2 = colors.RGB(i*255/maxCount, i*255/maxCount, 0)
    fig1.line(x, y1-i*deltaY,line_width = 2, line_color = rgb1)
    fig1.line(x, y2-i*deltaY,line_width = 2, line_color = rgb2)

for i in range(0,maxCount):
    rgb1 = colors.RGB(0, 0, i*255/maxCount)
    rgb2 = colors.RGB(0, i*255/maxCount, 0)
    fig1.line(x, y1+i*deltaY,line_width = 2, line_color = rgb1)
    fig1.line(x, y2+i*deltaY,line_width = 2, line_color = rgb2)
    if (i % band_width == 0):
        fig1.line(x, y1+i*deltaY,line_width = 5, line_color = white)

show(fig1)
```

清单 4.11 以一个被注释掉的 `pip3` 代码片段开头，您可以从命令行启动它来安装 `Bokeh`（以防您尚未安装）。

接下来的代码块包含几个与 `Bokeh` 相关的语句，以及 `NumPy` 和 `Math`。

请注意，变量 `white` 被定义为一个整数三元组 (R,G,B)，它代表颜色的红、绿、蓝分量。特别是，(255,255,255) 代表白色（如果您不熟悉 RGB，请在线查阅）。清单 4.11 的下一部分初始化了一些标量变量，这些变量用于清单 4.11 后半部分的两个 `for` 循环中。

接下来，`NumPy` 变量 `x` 是一个从 0 到 `math.PI`/3 的值范围，连续值之间的增量为 0.05。然后，`NumPy` 变量 `y1` 和 `y2` 分别定义为 `x` 中值的正弦和余弦值。下一个代码片段初始化变量 `fig1`，它代表一个将渲染图形效果的上下文。这完成了两个 `for` 循环中使用的变量的初始化。

清单 4.11 的下一部分包含第一个 `for` 循环，该循环通过定义 (R,G,B) 三元组来创建类似渐变的效果，这些三元组的值部分基于循环变量 `i` 的值。例如，变量 `rgb1` 以线性方式从 `(0,0,0)` 变化到 `(255,0,0)`，分别代表黑色和红色。变量 `rgb2` 以线性方式从 `(0,0,0)` 变化到 `(255,255,0)`，分别代表黑色和黄色。`for` 循环的下一部分包含对 `fig1.line()` API 的两次调用，该 API 在上下文变量 `fig1` 中渲染正弦波和余弦波。

第二个 `for` 循环与第一个类似：主要区别在于变量 `rgb1` 从黑色变化到蓝色，变量 `rgb2` 从黑色变化到绿色。清单 4.11 中的最后一个代码片段调用 `show()` 方法，该方法生成一个 HTML 网页（与 Python 文件具有相同的前缀），然后在浏览器中启动该网页。

图 4.8 展示了基于清单 4.11 中代码的图形效果。如果此图像显示为黑白，请从命令行启动代码，您将看到图像中的渐变效果。

![](img/594e550e178200545cb8e31ade2a3a07_127_0.png)

下一节将向您介绍 `Scikit-learn`，这是一个强大的基于 Python 的库，支持许多机器学习算法。在您阅读了简短的介绍之后，后续章节将包含结合 `Pandas`、`Matplotlib` 和 `Scikit-learn` 内置数据集的 Python 代码示例。

#### SCIKIT-LEARN 简介

由于本书是关于数据可视化的，您可能想知道为什么本章包含 `Scikit-learn`（也称为 `Sklearn`）的介绍。原因很简单：无需更正式的学习过程，就可以轻松介绍一些 `Scikit-learn` 的功能。此外，如果您决定深入研究机器学习，这些知识将大有裨益（也许本节将为此提供额外的动力）。

然而，彻底理解 Scikit-learn 需要投入更多的时间和精力，特别是如果您计划学习 Scikit-learn 机器学习算法的细节。另一方面，如果您目前对学习 Scikit-learn 不感兴趣，您可以跳过本节，也许在您有兴趣学习这些材料时再回来。

Scikit-learn 是 Python 首屈一指的通用机器学习库，其主页在这里：

https://scikit-learn.org/stable/

在我们讨论任何代码示例之前，请记住 Scikit-learn 是一个非常有用的 Python 库，支持大量的机器学习算法。特别是，Scikit-learn 支持许多分类算法，如逻辑回归、朴素贝叶斯、决策树、随机森林和支持向量机（SVM）。尽管有专门介绍 Scikit-learn 的书籍，但本章仅包含几页 Scikit-learn 材料。

如果您决定要获得关于 Scikit-learn 的深层次知识，请导航到包含 Scikit-learn 非常详细文档的网页。此外，如果您有关于 Scikit-learn 的“如何做”问题，您几乎总能在 stack overflow（https://stackoverflow.com/）上找到合适的答案。

Scikit-learn 非常适合机器学习中的分类任务以及回归和聚类任务。Scikit-learn 支持大量的 ML 算法，包括线性回归、逻辑回归、kNN（“K 近邻”）、kMeans、决策树、随机森林、MLP（多层感知机）和 SVM（支持向量机）。

此外，Scikit-learn 支持降维技术，如 PCA（主成分分析）、“超参数”调整、数据缩放方法，并且适用于数据预处理、交叉验证等。

机器学习代码示例通常包含 Scikit-learn、NumPy、Pandas 和 Matplotlib 的组合。此外，Scikit-learn 提供了各种内置数据集，我们可以对其进行可视化显示。其中一个数据集是 Digits 数据集，这是下一节的主题。

本章的下一节提供了几个 Python 代码示例，其中包含 Pandas、Matplotlib 和 Scikit-learn 内置 Digits 数据集的组合。

#### SCIKIT-LEARN 中的 DIGITS 数据集

Scikit-learn 中的 Digits 数据集包含 1797 张 8x8 的小图像：每张图像都是一个手写数字，MNIST 数据集也是如此。清单 4.12 展示了 `load_digits1.py` 的内容，该文件说明了如何绘制 Digits 数据集中的一个数字。

##### 代码清单 4.12：load_digits1.py

```python
from scikit-learn import datasets

# Load in the 'digits' data
digits = datasets.load_digits()

# Print the 'digits' data
print(digits)
```

代码清单 4.12 非常直观：在导入 `datasets` 模块后，变量 `digits` 被初始化为数字数据集的内容。`print()` 语句显示 `digits` 变量的内容，其显示如下：

```
{'images': array(
    [[[0.,  0.,  5., ...,  1.,  0.,  0.],
      [0.,  0., 13., ..., 15.,  5.,  0.],
      [0.,  3., 15., ..., 11.,  8.,  0.],
      ...,
      [0.,  4., 11., ..., 12.,  7.,  0.],
      [0.,  2., 14., ..., 12.,  0.,  0.],
      [0.,  0.,  4., ...,  0.,  0.,  0.]]]),
'target': array([0, 1, 2, ..., 8, 9, 8]), 'frame': None,
'feature_names': ['pixel_0_0', 'pixel_0_1', 'pixel_0_2', 'pixel_0_3',
'pixel_0_4', 'pixel_0_5', 'pixel_0_6', 'pixel_0_7', 'pixel_1_0',
'pixel_1_1', 'pixel_1_2', 'pixel_1_3', 'pixel_1_4', 'pixel_1_5',
'pixel_1_6', 'pixel_1_7', 'pixel_2_0', 'pixel_2_1', 'pixel_2_2',
'pixel_2_3', 'pixel_2_4', 'pixel_2_5', 'pixel_2_6', 'pixel_2_7',
'pixel_3_0', 'pixel_3_1', 'pixel_3_2', 'pixel_3_3', 'pixel_3_4',
'pixel_3_5', 'pixel_3_6', 'pixel_3_7', 'pixel_4_0', 'pixel_4_1',
'pixel_4_2', 'pixel_4_3', 'pixel_4_4', 'pixel_4_5', 'pixel_4_6',
'pixel_4_7', 'pixel_5_0', 'pixel_5_1', 'pixel_5_2', 'pixel_5_3',
'pixel_5_4', 'pixel_5_5', 'pixel_5_6', 'pixel_5_7', 'pixel_6_0',
'pixel_6_1', 'pixel_6_2', 'pixel_6_3', 'pixel_6_4', 'pixel_6_5',
'pixel_6_6', 'pixel_6_7', 'pixel_7_0', 'pixel_7_1', 'pixel_7_2',
'pixel_7_3', 'pixel_7_4', 'pixel_7_5', 'pixel_7_6', 'pixel_7_7'],
'target_names': array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]), 'images':
array([[[ 0.,  0.,  5., ...,  1.,  0.,  0.],
       [ 0.,  0., 13., ..., 15.,  5.,  0.],
       [ 0.,  3., 15., ..., 11.,  8.,  0.],
// data omitted for brevity
]])}
```

代码清单 4.13 展示了 `load_digits2.py` 的内容，该代码演示了如何绘制数字数据集中的一个数字（你可以更改它以显示不同的数字）。

##### 代码清单 4.13：load_digits2.py

```python
from sklearn.datasets import load_digits
from matplotlib import pyplot as plt

digits = load_digits()
#set interpolation='none'
fig = plt.figure(figsize=(3, 3))
plt.imshow(digits['images'][66], cmap="gray",
          interpolation='none')
plt.show()
```

代码清单 4.13 从 Scikit-learn 导入 `load_digits` 类，以便用 Scikit-learn 中可用的数字数据集的内容初始化变量 `digits`。代码清单 4.13 的下一部分初始化变量 `fig` 并调用 `plt` 类的 `imshow()` 方法，以显示数字数据集中的一个数字。

图 4.9 基于代码清单 4.13 中的代码，显示了数字数据集中一个数字的绘图。

![](img/594e550e178200545cb8e31ade2a3a07_130_0.png)

##### 代码清单 4.14：load_digits3.py

```python
from sklearn import datasets

digits = datasets.load_digits()
print("digits shape:", digits.images.shape)
print("data   shape:", digits.data.shape)

n_samples, n_features = digits.data.shape
print("(samples, features):", (n_samples, n_features))

import matplotlib.pyplot as plt
#plt.imshow(digits.images[-1], cmap=plt.cm.gray_r)
#plt.show()
plt.imshow(digits.images[0], cmap=plt.cm.binary,
          interpolation='nearest')
plt.show()
```

代码清单 4.14 以一个 `import` 语句开始，然后是包含 `Digits` 数据集的变量 `digits`。代码清单 4.14 的输出如下：

```
digits shape: (1797, 8, 8)
data      shape: (1797, 64)
(samples, features): (1797, 64)
```

图 4.10 基于代码清单 4.14 中的代码，显示了 `Digits` 数据集中的一个图像。

![](img/594e550e178200545cb8e31ade2a3a07_131_0.png)

**图 4.10** 数字数据集中的数字。

#### SCIKIT-LEARN 中的鸢尾花数据集

代码清单 4.15 展示了 `sklearn_iris.py` 的内容，该代码演示了如何在 `Scikit-learn` 中访问 `Iris` 数据集。
除了支持机器学习算法外，`Scikit-learn` 还提供了各种内置数据集，你只需一行代码即可访问它们。事实上，代码清单 4.15 展示了 `sklearn_iris1.py` 的内容，该代码演示了如何轻松地将 `Iris` 数据集加载到 `Pandas` `DataFrame` 中。

##### 代码清单 4.15：sklearn_iris.py

```python
import numpy as np
import pandas as pd
from scikit-learn.datasets import load_iris

iris = load_iris()

print("=> iris keys:")
for key in iris.keys():
    print(key)
print()

#print("iris dimensions:")
#print(iris.shape)
#print()

print("=> iris feature names:")
for feature in iris.feature_names:
    print(feature)
print()

X = iris.data[:, [2, 3]]
y = iris.target
print('=> Class labels:', np.unique(y))
print()

x_min, x_max = X[:, 0].min() - .5, X[:, 0].max() + .5
y_min, y_max = X[:, 1].min() - .5, X[:, 1].max() + .5

print("=> target:")
print(iris.target)
print()

print("=> all data:")
print(iris.data)
```

代码清单 4.15 包含几个导入语句，然后用鸢尾花数据集初始化变量 iris。接下来，一个 for 循环显示数据集中的键，然后是另一个 for 循环显示特征名称。
代码清单 4.15 的下一部分用第 2 和第 3 列的特征值初始化变量 x，然后用目标列的值初始化变量 y。
变量 x_min 被初始化为第 0 列的最小值，然后从 x_min 中减去额外的 0.5。类似地，变量 x_max 被初始化为第 0 列的最大值，然后向 x_max 添加额外的 0.5。变量 y_min 和 y_max 是 x_min 和 x_max 的对应物，应用于第 1 列而不是第 0 列。
运行代码清单 4.15 中的代码，你将看到以下输出（为节省空间已截断）：

```
Pandas df1:

=> iris keys:
data
target
target_names
DESCR
feature_names
filename

=> iris feature names:
sepal length (cm)
sepal width (cm)
petal length (cm)
petal width (cm)

=> Class labels: [0 1 2]

=> x_min: 0.5 x_max: 7.4
=> y_min: -0.4 y_max: 3.0

=> target:
[0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
 2 2]

=> all data:
[[5.1 3.5 1.4 0.2]
 [4.9 3.  1.4 0.2]
 [4.7 3.2 1.3 0.2]
 // details omitted for brevity
 [6.5 3.  5.2 2. ]
 [6.2 3.4 5.4 2.3]
 [5.9 3.  5.1 1.8]]
```

#### Scikit-Learn、Pandas 和鸢尾花数据集

代码清单 4.16 展示了 `pandas_iris.py` 的内容，该代码演示了如何将鸢尾花数据集（来自 Scikit-learn）的内容加载到 Pandas DataFrame 中。

##### 代码清单 4.16：pandas_iris.py

```python
import numpy as np
import pandas as pd
from sklearn.datasets import load_iris

iris = load_iris()

print("=> IRIS feature names:")
for feature in iris.feature_names:
    print(feature)
print()

# Create a data frame with the feature variables
df = pd.DataFrame(iris.data, columns=iris.feature_names)

print("=> number of rows:")
print(len(df))
print()

print("=> number of columns:")
print(len(df.columns))
print()

print("=> number of rows and columns:")
print(df.shape)
print()

print("=> number of elements:")
print(df.size)
print()

print("=> IRIS details:")
print(df.info())
print()

print("=> top five rows:")
print(df.head())
print()

X = iris.data[:, [2, 3]]
y = iris.target
print('=> Class labels:', np.unique(y))
```

代码清单 4.16 包含几个 `import` 语句，然后用鸢尾花数据集初始化变量 `iris`。接下来，一个 `for` 循环显示特征名称。下一段代码将变量 `df` 初始化为一个包含鸢尾花数据集数据的 Pandas DataFrame。

下一块代码调用 Pandas DataFrame 的一些属性和方法，以显示数据框中的行数、列数和元素数，以及鸢尾花数据集的详细信息、前五行和鸢尾花数据集中的唯一标签。运行代码清单 4.16 中的代码，你将看到以下输出：

```
=> IRIS feature names:
sepal length (cm)
sepal width (cm)
petal length (cm)
petal width (cm)

=> number of rows:
150

=> number of columns:
4

=> number of rows and columns:
(150, 4)
=> number of elements:
```

#### SEABORN 高级主题

清单 4.17 展示了 `sns_kde_plot1.py` 的内容，该文件用于显示一个核密度估计图。

##### 清单 4.17：sns_kde_plot1.py

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

np.random.seed(1)
numerical_1 = np.random.randn(400)

np.random.seed(2)
numerical_2 = np.random.randn(400)

fig, ax = plt.subplots(figsize=(6,6))

sns.kdeplot(x=numerical_1,
            y=numerical_2,
            ax=ax,
            shade=True,
            color="blue",
            bw=1)
plt.show()
```

清单 4.17 包含几条导入语句，然后用一组 400 个随机生成的数字初始化变量 `numerical_1` 和 `numerical_2`。接下来的代码片段初始化了与图形相关的变量 `fig` 和 `ax`。

下一个代码片段调用了 Seaborn 的 `kdeplot()` 方法，并使用 `numerical_1` 和 `numerical_2` 中的值分别作为水平轴和垂直轴的值。最后的代码片段显示了由 `kdeplot()` 方法生成的图表。现在运行清单 4.17 中的代码，你将看到生成的图表。

图 4.11 展示了基于清单 4.17 中代码的泰坦尼克号数据集数据的绘图。

![](img/594e550e178200545cb8e31ade2a3a07_136_0.png)

清单 4.18 展示了 `sns_line_barchart1.py` 的内容，该文件用于显示一个折线图和一个条形图。

##### 清单 4.18：sns_line_barchart1.py

```python
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

sns.set(style="white", rc={"lines.linewidth": 3})
fig, ax1 = plt.subplots(figsize=(4,4))
ax2 = ax1.twinx()
sns.barplot(x=['A','B','C','D'],
            y=[100,200,135,98],
            color='#004488',
            ax=ax1)

sns.lineplot(x=['A','B','C','D'],
            y=[4,2,5,3],
            color='r',
            marker="o",
            ax=ax2)

plt.show()
```

清单 4.18 包含几条 `import` 语句，然后初始化了与图形相关的变量 `fig` 和 `ax`，接着通过调用 `ax1` 的 `twinx()` 方法初始化了变量 `ax2`。

接下来的两个代码块分别使用硬编码的 x 和 y 值生成了一个条形图和一个折线图。下一个代码片段显示了生成的条形图和折线图。图 4.12 展示了清单 4.18 中数据的条形图和折线图。

![](img/594e550e178200545cb8e31ade2a3a07_137_0.png)

### 总结

本章从 `Seaborn` 的一些基本特性开始，它是 `Matplotlib` 的一个扩展。你看到了绘制线条和直方图的示例，以及如何使用 `Seaborn` 绘制 `Pandas` DataFrame。

接下来，你学习了 `Bokeh`，以及一个在 `Bokeh` 中渲染图形的示例。此外，你还学习了 `SVG` 以及如何渲染各种二维形状，例如线段、矩形、圆形、贝塞尔曲线和条形图。

你还学习了 `Scikit-learn`，包括处理 `Digits` 和 `Iris` 数据集的示例，以及如何处理图像。最后，你学习了如何在 `Scikit-learn` 中渲染条形图和折线图。

## 第 5 章

### 生成式 AI、BARD 和 GEMINI

本章包含关于 Bard 主要功能及其一些竞争对手的信息（部分内容由 AI 生成）。请注意，在本书付印时，Bard 已更名为 Gemini Pro。

本章的第一部分首先介绍了关于生成式 AI 的本质以及对话式 AI 与生成式 AI 区别的信息（由 Bard 生成）。根据 Bard 的说法，Bard 本身确实属于生成式 AI。

本章的第二部分概述了 Gemini，然后介绍了 Bard 及其一些功能，以及 Bard 的一些替代方案。

#### 什么是生成式 AI？

生成式 AI 指的是人工智能模型和技术的一个子集，旨在生成与给定输入数据集性质相似的新数据样本。其目标是产生不属于原始训练集但连贯、上下文相关且风格或结构相同的内容或数据。

可以说，生成式 AI 的独特之处在于其能够创造和创新信息，而不仅仅是分析或分类信息。该领域的进步在创意领域和实际应用中取得了突破，使其成为人工智能研究与开发的前沿领域。

##### 生成式 AI 的关键特性

以下列表包含生成式 AI 的关键特性，每项后面附有简要说明：

- 数据生成
- 合成
- 学习分布

*数据生成* 指的是创建不属于训练数据但与之相似的新数据点的能力。这可以包括文本、图像、音乐、视频或任何其他形式的数据。

*合成* 意味着生成模型可以融合各种输入，以生成融合了每个输入特征的输出，例如合并两张图像的风格。

*学习分布* 意味着生成式 AI 模型学习训练数据的概率分布，以便能够从该分布中生成新的样本。

##### 生成式 AI 中的流行技术

生成对抗网络（GANs）：GANs 由两个网络组成，一个生成器和一个判别器，它们同时进行训练。生成器试图生成假数据，而判别器试图区分真实数据和假数据。随着时间的推移，生成器在生成逼真数据方面变得更好。

变分自编码器（VAEs）：VAEs 是概率模型，它们学习以一种方式编码和解码数据，使得编码表示可用于生成新的数据样本。

循环神经网络（RNNs）：主要用于序列生成，例如文本或音乐。

##### 生成式 AI 的独特之处

创造 vs. 分类：虽然大多数传统 AI 模型旨在将输入数据分类到预定义的类别中，但生成模型旨在创造新的数据。

无监督学习：许多生成模型，特别是 GANs 和 VAEs，以无监督方式运行，这意味着它们不需要标记数据进行训练。

多样化输出：生成模型可以基于学习到的分布产生各种各样的输出，使其非常适合艺术生成、风格迁移等任务。

挑战：生成式 AI 带来了独特的挑战，例如 GANs 中的模式崩溃或确保生成内容的连贯性。

此外，有许多领域涉及生成式 AI 应用，其中一些列在以下列表中：

- 艺术和音乐创作
- 数据增强
- 风格迁移
- 文本生成
- 图像合成
- 药物发现

*数据增强* 涉及为训练模型创建额外的数据，尤其是在原始数据集有限的情况下。

*风格迁移* 指的是将一张图像的风格应用到另一张图像的内容上。

*文本生成* 是生成式 AI 的一个流行应用，涉及创建连贯且上下文相关的文本。

*图像合成* 是生成式 AI 的另一个热门领域，它涉及生成逼真的图像、人脸，甚至为视频游戏创建场景。

*药物发现* 是生成式 AI 的一个重要方面，涉及为新的潜在药物生成分子结构。

#### 对话式 AI 与生成式 AI

对话式 AI 和生成式 AI 都是人工智能广泛领域内的重要子领域。然而，这些子领域在主要目标、使用的技术和应用方面有不同的侧重点。请阅读以下文章了解更多信息：
https://medium.com/@social_65128/differences-between-conversational-ai-and-generative-ai-e3adca2a8e9a

这两个子领域之间的主要区别体现在以下几点：

- 主要目标
- 应用
- 使用的技术
- 训练与交互
- 评估
- 数据需求

##### 主要目标

对话式 AI 的主要目标是促进机器与人类之间类似人类的交互。这包括聊天机器人、虚拟助手以及其他与用户进行对话的系统。

生成式 AI 的主要目标是创造训练集中没有的新内容或数据，但这些内容或数据在结构和风格上不一定与原始数据相似。这可以包括生成图像、音乐和文本，到更复杂的任务如视频合成。

##### 应用

对话式 AI 的常见应用包括客户支持聊天机器人、语音操作的虚拟助手（如 Siri 或 Alexa）以及交互式语音应答（IVR）系统。

生成式 AI 的应用范围广泛，例如创作艺术或音乐、生成逼真的视频游戏环境、合成语音以及制作逼真的图像甚至深度伪造。

##### 使用的技术

对话式AI通常依赖自然语言处理（NLP）技术来理解和生成人类语言。这包括意图识别、实体抽取和对话管理。
生成式AI通常利用生成对抗网络（GANs）、变分自编码器（VAEs）以及其他生成模型来产生新内容。

##### 训练与交互

虽然训练可以是监督式、半监督式或无监督式的，但对话式AI的主要交互模式是通过来回对话或交谈。
生成式AI的训练过程，尤其是使用GANs等模型时，涉及一个迭代过程，模型通过尝试欺骗判别器使其相信生成的数据是真实的，从而学习生成数据。

##### 评估

对话式AI的评估指标通常围绕理解与响应准确性、用户满意度以及生成响应的流畅度。
生成式AI（如GANs模型）的评估指标可能具有挑战性，可能需要结合使用定量指标和人工判断来评估生成内容的质量。

##### 数据要求

对话式AI的数据要求通常涉及来自人与人之间或人与机器人之间对话的对话数据。
生成式AI的数据要求涉及它应生成的内容类型的大型数据集，例如图像、文本或音乐。
尽管对话式AI和生成式AI都涉及生成输出，但它们的主要目标、应用和方法论可能存在显著差异。对话式AI用于与用户进行交互式通信，而生成式AI则专注于产生新的、原创的内容。

#### GEMINI是生成式AI的一部分吗？

Gemini是一个大型语言模型（LLM），被认为是生成式AI的一个例子。Bard属于一类称为“Transformer”的模型，这类模型特别擅长处理数据序列，例如与文本相关的任务。
以下列表提供了Gemini被认为是生成式的各种原因，随后是每项的简要描述：

- 文本生成
- 学习分布
- 广泛的应用
- 无监督学习

文本生成：这些模型可以根据给定的提示生成连贯、上下文相关且通常高度复杂的文本序列。它们生成的响应并非明确存在于其训练数据中，而是基于训练期间学习到的模式和结构构建的。

学习分布：Gemini（以及GPT-3、GPT-4和类似模型）学习其训练数据的概率分布。在生成文本时，它们本质上是从这个学习到的分布中进行采样，以产生基于其训练的可能序列。

广泛的应用：除了基于文本的聊天或对话之外，这些模型还可用于各种生成任务，如故事写作、代码生成、诗歌，甚至以特定风格或模仿某些作者创作内容，展示了其生成能力。

无监督学习：虽然它们可以用特定数据集进行微调，但像GPT-3这样的模型主要是在大量文本上以无监督方式训练的，学习生成内容而无需为每个可能的响应提供明确的标记数据。

本质上，Google Gemini是自然语言处理和生成领域中生成式AI的典型例子。

接下来的几个小节将简要介绍一些在市场上具有强大影响力的AI公司。

#### DEEPMIND

DeepMind对AI做出了重大贡献，包括创建了各种AI系统。DeepMind成立于2010年，并于2014年成为Google的子公司，其主页位于 https://deepmind.com/。

DeepMind创建了280 GB的语言模型Gopher，其性能显著优于竞争对手，包括GPT-3、J1-Jumbo和MT-NLG。DeepMind还开发了AlphaFold，该模型仅用30分钟就解决了一个困扰研究人员十年的蛋白质折叠任务。此外，DeepMind于2021年7月免费向所有人开放了AlphaFold。DeepMind在AI游戏系统的开发方面做出了重大贡献，其中一些将在下一节讨论。

##### DeepMind与游戏

DeepMind为AI系统AlphaStar（玩《星际争霸》）和AlphaGo（在围棋中击败了最优秀的人类玩家，该游戏比国际象棋难得多）提供支持。这些游戏提供“完全信息”，而具有“不完全信息”的游戏（如扑克）对机器学习模型构成了挑战。

AlphaGo Zero（AlphaGo的后续版本）通过自我对弈掌握该游戏，所用时间和计算能力都少于AlphaGo。AlphaGo Zero以100比0击败AlphaGo，展现了非凡的性能。另一个强大的系统是AlphaZero，它使用自我对弈技术学习下围棋、国际象棋和将棋，并同样达到了最先进的性能水平。

相比之下，使用树搜索的机器学习模型非常适合具有完全信息的游戏。具有不完全信息的游戏（如扑克）涉及隐藏信息，这些信息可以被利用来制定反制策略以对抗对手的策略。特别是，AlphaStar能够与《星际争霸II》的顶尖玩家对战，并成为第一个在需要高度策略性方法的游戏中取得最先进成果的AI。

##### 游戏玩家（PoG）

Google的DeepMind团队设计了通用的PoG（游戏玩家）算法，该算法基于以下技术：

- CFR（反事实遗憾最小化）
- CVPN（反事实价值与策略网络）
- GT-CFT（增长树CFR）
- CVPN

反事实价值与策略网络（CVPN）是一种神经网络，用于计算游戏中每个状态信念的反事实。这对于在任何给定时间评估游戏的不同变体非常重要。
增长树CFR（GT-CFR）是CFR的一种变体，针对随时间增长的游戏树进行了优化。GT-CFR基于两个基本阶段，更详细的讨论请参见在线内容：

> https://medium.com/syncedreview/deepminds-pog-excels-in-perfect-and-imperfect-information-games-advancing-research-on-general-9dbad5c04221

#### OPENAI

OpenAI是一家AI研究公司，对AI做出了重大贡献，包括DALL-E和Bard，其主页位于 https://openai.com/api/。
OpenAI由Elon Musk和Sam Altman（以及其他人士）在旧金山创立，其宣称的目标之一是开发造福人类的AI。鉴于微软对该组织的巨额投资和深度联盟，OpenAI可能被视为微软的一个分支。OpenAI是GPT-x系列大型语言模型（LLMs）以及Bard的创造者，Bard于2022年11月30日发布。
此外，OpenAI开发了DALL-E，它可以从文本生成图像。OpenAI最初不允许用户上传包含逼真人脸的图像。后来（在2022年第四季度），OpenAI更改了其政策，允许用户将人脸上传到其在线系统。更多详情请查看OpenAI网页。
OpenAI还发布了Embeddings的公开测试版，这是一种适用于各种机器学习任务的数据格式，描述如下：

> https://beta.openai.com/docs/guides/embeddings

OpenAI是Codex的创造者，它提供了一组使用NLP训练的模型。Codex的初始版本是私有测试版，更多信息可访问 https://beta.openai.com/docs/engines/instruct-series-beta。

OpenAI提供了四个统称为其“Instruct”模型的模型，这些模型支持GPT-3生成自然语言的能力。这些模型将在2024年1月初被弃用，并由更新版本的GPT-3、Bard和GPT-4取代。

如果你想了解更多关于OpenAI提供的功能和服务，请访问以下网站：https://platform.openai.com/overview。

#### COHERE

Cohere是一家初创公司，也是OpenAI的竞争对手，其主页位于 https://cohere.ai/。

Cohere开发尖端的NLP技术，可供多个行业商业使用。Cohere专注于执行文本分析的模型，而不是文本生成模型（如基于GPT的模型）。Cohere的创始团队令人印象深刻：CEO Aidan Gomez是Transformer架构的共同发明者之一，CTO Nick Frost是Geoff Hinton的门生。

#### HUGGING FACE

Hugging Face是一个受欢迎的基于社区的开源NLP技术仓库，其主页位于 https://github.com/huggingface。

与OpenAI或Cohere不同，Hugging Face不构建自己的NLP模型。相反，Hugging Face是一个管理大量开源NLP模型的平台，客户可以微调这些模型，然后部署这些微调后的模型。事实上，Hugging Face已成为人们协作开发NLP模型的著名场所，因为它向用户提供了大量的大型语言模型。

##### Hugging Face库

Hugging Face提供三个重要的库：datasets、tokenizers和transformers。Accelerate库支持PyTorch模型。datasets库为NLP提供了一系列库。tokenizers库使您能够将文本数据转换为数值。

也许最令人印象深刻的库是transformers库，它提供了一套庞大的预训练BERT模型，可以执行各种NLP任务。Github仓库可在 https://github.com/huggingface/transformers 获取。

##### Hugging Face 模型中心

Hugging Face 提供了一个模型中心，其中包含大量可在线访问的模型。此外，该网站支持其模型的在线测试，包括以下任务：

- 使用 BERT 进行掩码词补全
- 使用 Electra 进行命名实体识别
- 使用 RoBERTa 进行自然语言推理
- 使用 DistilBERT 进行问答
- 使用 BART 进行文本摘要
- 使用 GPT-2 进行文本生成
- 使用 T5 进行翻译

请访问以下网站并遵循指南，以查看“使用 Transformer 写作”的文本生成能力：https://transformer.huggingface.co。

在后续章节中，你将看到 Python 代码示例，展示如何列出所有可用的 Hugging Face 数据集以及如何加载特定数据集。

#### AI21

AI21 是一家通过 API 提供专有大型语言模型以支持其客户应用的公司。AI21 当前最先进的模型名为 Jurassic-1（规模与 GPT-3 大致相同），并且 AI21 也在 Jurassic-1 和其他模型之上创建了自己的应用。AI21 当前的应用套件包括能够增强阅读和写作的工具。

Primer 是该领域较早的竞争者，成立于 Transformer 发明前两年。该公司主要服务于政府和国防领域的客户。

#### INFLECTIONAI

一家较新的 AI 公司是 InflectionAI，其令人印象深刻的创始团队包括：

- Reid Hoffman（LinkedIn）
- DeepMind 联合创始人 Mustafa Suleyman
- DeepMind 研究员 Karen Simonyan

InflectionAI 致力于一项具有挑战性的任务：使人类能够以与人类彼此交流大致相同的方式与计算机进行交互。

#### ANTHROPIC

Anthropic 由 OpenAI 的前员工于 2021 年创立，其主页位于 https://www.anthropic.com/。

Anthropic 获得了包括 Google 和 Salesforce 在内的一系列公司的重大财务支持。在本书付印之际，Anthropic 发布了 Claude 2 作为 Bard 的竞争对手。

Claude 2 能够总结多达 75,000 字的基于文本的内容，而 Bard 目前的限制是 3,000 字。此外，Claude 2 在律师资格考试的部分内容中获得了 76.5% 的分数，在 Python 编码测试中获得了 71% 的分数。Claude 2 在为用户提供“干净”响应方面的比率也高于 Bard。

本章关于在 AI 领域做出重要贡献的 AI 公司的部分到此结束。下一节将对 LLM（大型语言模型）进行高层次的介绍。

#### 什么是提示工程？

*提示工程*是指设计基于文本的提示，以使基于 AI 的系统能够改进生成的输出，这意味着输出更接近用户希望从 AI 系统中产生的任何内容。打个比方，可以将提示视为类似于教练的角色：它们提供建议和意见，以帮助人们在给定任务中表现得更好。

由于提示基于词语，挑战在于学习不同的词语如何影响生成的输出。此外，很难预测系统如何响应给定的提示。例如，如果你想生成一幅风景画，黑暗风景与明亮风景之间的区别是直观的。然而，如果你想要一幅美丽的风景，AI 系统将如何生成相应的图像？正如你可以推测的那样，对于从文本生成图像的 AI 系统来说，具体的词语比抽象或主观的词语更容易处理。为了给前面的例子增加更多细节，你将如何可视化以下图像？

- 一幅美丽的风景
- 一首优美的歌曲
- 一部精彩的电影

尽管提示工程始于文本到图像的生成，但还有其他类型的提示工程，例如基于音频的提示，它解释语音中检测到的强调文本和情感，以及基于草图的提示，它从绘图生成图像。最近的关注焦点涉及用于生成视频的基于文本的提示，这为艺术家和设计师提供了令人兴奋的机会。图像到图像处理的一个示例可在以下网站在线访问：

https://huggingface.co/spaces/fffiloni/stable-diffusion-color-sketch

#### 提示与补全

*提示*是用户向 LLM 提供的文本字符串，而*补全*是用户从 LLM 接收的文本。提示帮助 LLM 完成请求（任务），它们的长度可以不同。虽然提示可以是任何文本字符串，包括随机字符串，但提示的质量和结构会影响补全的质量。

可以将提示视为向 LLM 提供“指导”的机制，甚至可以视为一种“引导” LLM 提供所需答案的方式。请记住，提示中的令牌数量加上补全中的令牌数量最多为 2,048 个令牌。

#### 提示的类型

以下列表包含 LLM 的知名提示类型：

- 零样本提示
- 单样本提示
- 少样本提示
- 指令提示

*零样本提示*包含任务的描述，而*单样本提示*由完成任务的单个示例组成。正如你可能推测的那样，*少样本提示*由多个示例组成（通常在 10 到 100 个之间）。在所有情况下，都建议对任务或任务进行清晰的描述：更多的任务为 GPT-3 提供更多信息，这反过来可以导致更准确的补全。

T0（代表“零样本”）是一个有趣的 LLM：尽管 T0 比 GPT-3（175 GB）小 16 倍（11 GB），但 T0 在语言相关任务上的表现优于 GPT-3。T0 可以在未见过的 NLP 任务（即对 T0 来说是新的任务）上表现良好，因为它是在包含多个任务的数据集上训练的。

以下链接分别提供了 T0 的 Github 仓库、一个可直接在浏览器中训练 T0 的网页，以及 T0 的 3 GB 版本：

https://github.com/bigscience-workshop/t-zero

正如你可能推测的那样，T0++ 基于 T0，并且它是在 T0 训练的任务集之外的额外任务上训练的。

这里还有一个需要记住的细节：前面列表中的前三个提示也称为*零样本学习*、*单样本学习*和*少样本学习*。

##### 指令提示

*指令提示*用于微调 LLM，它们指定了 LLM 预期在其响应中遵循的格式（由你决定）。你可以准备自己的指令提示，也可以访问包含不同任务和不同数据集的不同模板的提示模板库。各种提示指令模板是公开可用的，例如以下提供 Llama 提示模板的链接：

https://github.com/devbrones/llama-prompts

https://pub.towardsai.net/llama-gpt4all-simplified-local-Bard-ab7d28d34923

##### 反向提示

另一种技术使用相反的顺序：输入提示是答案，而响应是与答案相关的问题（类似于一个流行的电视游戏节目）。例如，给定一个法语句子，你可能会问模型：“什么英文文本可能导致了这个法语翻译？”

##### 系统提示与代理提示

系统提示和代理提示之间的区别通常出现在对话式 AI 系统和聊天机器人设计的上下文中。

*系统提示*通常是系统给出的初始消息或提示，用于指导用户他们可以做什么或设定对交互的期望。它通常作为介绍或引导用户如何进行的一种方式。以下是一些系统提示的示例：

- “欢迎使用 ChatBotX！你可以问我关于天气、新闻或体育的问题。今天我能为你提供什么帮助？”
- “你好！要查看账户详情，请按 1。要获取技术支持，请按 2。”
- “你好！输入‘订单’以跟踪你的包裹，或输入‘帮助’以获取协助。”

相比之下，*代理提示*是 AI 模型或代理在交互过程中响应用户输入而生成的消息。它是对话中来回交流的一部分。代理提示引导用户提供更多信息、澄清模糊之处或推动用户采取特定行动。以下是一些代理提示的示例：

- 用户：“我在找鞋子。”
  代理提示：“好的！你在找男鞋还是女鞋？”
- 用户：“我无法登录。”
  代理提示：“很抱歉听到这个消息。你能具体说明是密码还是用户名有问题吗？”
- 用户：“给我讲个笑话。”
  代理提示：“为什么鸡要加入乐队？因为它有鼓槌！”

两者之间的根本区别在于它们的目的和在交互中的位置。系统提示通常出现在交互的开头，为对话设定场景。代理提示则出现在对话过程中，根据用户输入引导对话的方向。

这两种提示对于为用户创造流畅直观的对话体验都至关重要。它们引导用户，并帮助确保系统能够有效理解并满足用户的需求。

##### 提示模板

提示模板是预定义的格式或结构，用于指导模型或系统执行特定任务。它们是生成提示的基础，模板的某些部分可以被填充或定制，以产生各种特定的提示。打个比方，提示模板类似于某些文本编辑器中可以定义的宏。

提示模板在使用语言模型时尤其有用，因为它们提供了一种一致的方式来跨多个任务或数据点查询模型。具体来说，提示模板可以更容易地：

-   确保多次查询模型时的一致性
-   促进批处理或自动化
-   减少向模型提问时的错误和差异

举个例子，假设你正在使用一个LLM，并且想将英语句子翻译成法语。一个相关的提示模板可以是：

"将以下英语句子翻译成法语：{sentence}"

注意，{sentence}是一个占位符，你可以用任何英语句子替换它。

你可以使用前面的提示模板来生成具体的提示：

-   "将以下英语句子翻译成法语：'你好，你好吗？'"
-   "将以下英语句子翻译成法语：'我喜欢冰淇淋。'"

如你所见，提示模板使你能够轻松地为不同的句子生成各种提示，而无需每次都重写整个指令。事实上，这个概念可以扩展到更复杂的任务，并且可以根据应用需求包含多个占位符或更复杂的结构。

##### 表述不清的提示

在制作提示时，尽可能清晰和具体至关重要，以引导响应朝期望的方向发展。模糊或含糊的提示可能导致各种各样的响应，其中许多可能对用户实际意图没有用处或不相关。

此外，表述不清的提示通常模糊、含糊或过于宽泛，它们可能导致AI模型产生困惑、误解或非特定的响应。以下是表述不清的提示示例列表：

-   "告诉我关于那件事。"
    问题：太模糊。指的是哪件"事"？
-   "为什么会发生？"
    问题：没有上下文。讨论的是什么事件或情况？
-   "解释一下东西。"
    问题：太宽泛。应该解释什么具体的"东西"？
-   "做需要做的事。"
    问题：含糊。需要什么具体行动？
-   "我想要信息。"
    问题：不具体。想要什么类型的信息？
-   "你能从那个地方给我拿那个东西吗？"
    问题："东西"和"地方"都不清楚。
-   "你能告诉我关于某某人的书吗？"
    问题：指代不清。"他"是谁？
-   "你怎么做这个过程？"
    问题：指的是哪个"过程"？
-   "描述这个主题的重要性。"
    问题：没有指定"主题"。
-   "为什么它好或坏？"
    问题：没有上下文。"它"是什么？
-   "帮忙解决这个问题。"
    问题：模糊。面临什么具体问题？
-   "做这个任务需要考虑的事情。"
    问题：含糊。讨论的是什么"任务"？
-   "这个怎么工作？"
    问题：缺乏具体性。"这个"是什么？

#### 什么是 GEMINI？

Gemini 是 Google 最先进的 LLM，也是 Bard 的基础。Google 计划将 Gemini 集成到其其他一些产品中，例如 YouTube 和 Google Search。

Gemini 有三种尺寸：用于移动设备（如 Pixel 8）的 *Nano*，用于 Bard 的 *Pro*，以及三者中最复杂的 *Ultra*（于 2024 年 2 月发布）。

Gemini 是一个多模态 LLM，可以处理各种类型的输入，包括文本、代码、音频、图像和视频。Gemini 生成了第 3 章和第 4 章中的一些 Python 代码示例，以及第 6 章中所有的 Python 代码示例。然而，Gemini 的一些多模态功能将在稍后时间推出。Gemini 有时也会出现所谓的“幻觉”，这在 LLM 中很常见。

#### Gemini Ultra 与 GPT-4

Google 对 Gemini Ultra 和 OpenAI 的 GPT-4 进行了比较，Ultra 在八项基于文本的测试中有七项优于 GPT-4。此外，Ultra 在十项多模态测试中有十项优于 GPT-4。在许多情况下，Ultra 仅以相当小的优势胜过 GPT-4，这意味着这两种 LLM 在功能上具有竞争力。请注意，到目前为止，Google 尚未提供 Gemini Pro 或 Gemini Nano 与 GPT-4 的比较。

#### Gemini 的优势

正如你可能预料的那样，Gemini 有其优势和劣势，就像任何其他 LLM 一样。本节简要描述 Gemini 的主要优势。

1.  *准确性和事实性*：Bard 在包含来自 Google Search 的事实信息的海量文本和代码数据集上进行了训练。这使其能够为事实性问题提供准确可靠的答案。
2.  *全面性*：Bard 提供比其他大型语言模型更全面、更详细的答案。它从其数据库中检索相关信息，并以清晰简洁的方式呈现。
3.  *用户友好的界面*：Bard 拥有用户友好的界面，易于导航和使用。它允许用户编辑问题、对响应进行点赞和点踩，以及在网络上搜索信息。
4.  *多种响应格式*：Bard 可以生成各种格式的文本，包括诗歌、代码、脚本、音乐作品、电子邮件和信件。这使其具有多功能性，能够适应不同的任务。
5.  *免费使用*：Bard 目前免费使用，这使其可以被广大用户访问。

#### Gemini 的劣势

上一节讨论了 Gemini 的优势，而本节简要描述 Gemini 的主要劣势。

1.  *创造力*：虽然 Bard 可以生成创造性的文本格式，但它有时缺乏原创性，并且可能重复。它在需要高度想象力和跳出框框思考的任务上表现不佳。
2.  *对话流畅性*：Bard 在对话中可能显得不自然。其响应可能并不总是流畅或遵循对话的上下文。
3.  *技术知识*：尽管在海量数据集上进行了训练，但 Bard 在处理技术问题或需要特定领域专业知识的任务时可能会遇到困难。
4.  *有限的集成*：与 ChatGPT 相比，Bard 与其他应用和服务的集成较少。这限制了其功能和灵活性。
5.  *有限的可定制性*：用户目前定制 Bard 行为或偏好的选项有限。

#### 移动设备上的 Gemini Nano

Gemini Nano 具有语法纠正、校对和文本摘要等功能。此外，Android Pixel 8 Pro 的软件更新已可用，以在移动设备上提供对 Gemini Nano 的访问。其他功能将在未来几个月内支持移动设备。

Google 还创建了 Android AICore，这是一个系统服务，可在 Android 设备上提供对 Nano 的访问。该服务支持改进的安全性和模型管理，使你更容易将 AI 集成到 Android 设备中。

#### 什么是 BARD？

Bard 是 Google 的一个聊天机器人，已使用 Gemini Pro 进行了更新，Gemini Pro 是 Google 提供的三种 Gemini LLM 之一。导航到以下 URL 访问 Bard：

`https://bard.google.com/chat/2d66dfbbf91ab734`

目前，Bard 不是多模态的：它只支持文本提示。此外，Bard 目前仅提供英语版本，将在稍后扩展。

Gemini Pro 现已可用于基于云的服务，例如 Google AI Studio 以及 Google Cloud Vertex AI：导航到各自的主页以获取更多详情。Google 表示其目标是在 2024 年将 Gemini Ultra 添加到 Bard。它将能够处理不同的模态类型，从图像到音频，并且在回答棘手问题时会“更仔细地思考”。这个版本将被称为 Bard Advanced。

谷歌Bard中的Gemini Pro是免费的，无需任何付费或信用系统即可使用。同样，Gemini Nano也通过免费更新来到了Pixel 8 Pro智能手机。

鉴于Gemini Ultra更强大的功能，谷歌可能会对其收费，类似于OpenAI每月收取20美元以访问ChatGPT Plus的方式。到目前为止，谷歌尚未就此发表官方声明：请定期在线查看谷歌的任何更新。

在功能方面，Bard可以执行多种任务，其中一些列举如下：

-   写诗
-   写文章
-   写代码
-   角色扮演
-   拒绝不当请求

Bard还提供“提示回复”，即你可以向Bard提问的示例。

#### BARD的示例查询和回复

以下部分包含五个提交给Bard的各种查询示例，以及Bard的详细回复。

##### 示例 1

用户：许多人认为人工智能是危险的。你怎么看？
Bard：人工智能是否危险是一个复杂的问题，没有简单的答案。辩论双方都有合理的论点。

**人工智能的潜在危险：**

-   **工作替代：** 随着人工智能变得更加复杂，它有可能自动化目前由人类执行的许多任务，导致大规模失业。这可能产生重大的社会和经济后果。
-   **偏见和歧视：** 人工智能系统可能继承并放大其训练数据中存在的偏见。这可能导致歧视性结果，特别是在执法、信用评分和招聘等领域。
-   **自主武器：** 开发可以在无人干预的情况下运行的自主武器系统引发了伦理和安全担忧。这些武器可能被用于恶意目的或发生故障，造成毁灭性后果。
-   **失控：** 随着人工智能系统变得越来越复杂和强大，我们有可能失去对它们的控制。这可能导致意外后果，甚至是灾难性结果。

**人工智能的益处和向善潜力：**

-   **解决全球挑战：** 人工智能可用于应对世界上一些最紧迫的挑战，如气候变化、贫困和疾病。通过自动化任务和分析大型数据集，人工智能可以帮助我们找到更高效、更有效的解决方案。
-   **改善医疗保健：** 人工智能有潜力通过提供更准确的诊断、个性化的治疗和改善的患者护理来彻底改变医疗保健。人工智能也可用于开发新药和疗法。
-   **增强人类能力：** 人工智能可用于在教育、研究和创造性工作等多个领域增强人类的智能和能力。这可以带来没有人工智能就不可能实现的突破和创新。
-   **经济繁荣：** 人工智能可以推动经济增长，创造新的产业和就业机会。通过自动化任务和提高效率，人工智能可以帮助企业提高生产力和竞争力。

最终，人工智能是危险还是有益，取决于它如何被开发和使用。确保人工智能以负责任和合乎道德的方式发展，并采取保障措施以减轻潜在风险，这一点很重要。我们还必须关注人工智能的潜在益处，并努力确保它用于造福人类。

考虑关于这个问题的各种观点，并就人工智能的未来进行开放和知情的讨论，这一点很重要。通过共同努力，我们可以确保人工智能用于行善而非作恶。

##### 示例 2

以下是另一个提交给Bard的查询示例及其详细回复：

> 用户：有哪些方法可以提高你对查询回复的准确性？
Bard：有几种方法可以提高我对查询回复的准确性：

###### 数据：

-   **更大更多样化的数据集：** 在更大更多样化的数据集上进行训练，使我接触到更广泛的语言和信息，提高了我泛化和生成准确回复的能力。
-   **更高质量的数据：** 专注于准确、一致且与特定任务相关的数据，可以显著提升我的性能。
-   **特定领域的数据：** 在与特定领域相关的数据集上对我的训练进行微调，使我能够成为这些领域的专家，并提供更准确和相关的回复。

###### 模型架构：

-   **更复杂的模型：** 利用具有更大深度和容量的更复杂的神经网络架构，可以使我学习更复杂的关系并生成更准确的输出。
-   **集成模型：** 结合多个模型的预测有助于减少偏差并提高整体准确性。
-   **模型正则化技术：** 像dropout和权重衰减这样的技术可以防止过拟合并提高模型的泛化能力。

###### 训练和优化：

-   **迁移学习：** 利用在大型数据集上预训练模型获得的知识，可以显著加速我的学习过程，并提高在新任务上的性能。
-   **多任务学习：** 同时在多个相关任务上训练我，可以帮助我学习更具泛化性的表示，并提高所有任务的性能。
-   **主动学习：** 专注于从信息量最大的示例中学习，可以显著提高训练过程的效率和准确性。

###### 评估和反馈：

-   **人类评估：** 通过人类反馈定期评估我的回复，使我能够识别需要改进的领域，并优先开发新功能。
-   **错误分析：** 分析我常犯的错误有助于我理解这些错误的原因，并制定未来避免这些错误的策略。
-   **可解释性和可理解性：** 开发解释我的推理和回复背后原理的技术，可以帮助我建立信任并获得用户对我准确性的信心。

通过不断整合这些策略以及人工智能和语言建模领域的进步，我努力为您提供越来越准确和信息丰富的回复。

##### 示例 3

用户：你能举一个奇完全数的例子吗？
Bard：很遗憾，目前尚不清楚奇完全数是否存在。虽然存在无限多个偶完全数，但奇完全数的存在仍然是一个没有确认解决方案的数学问题。

尽管进行了广泛的研究，但尚未发现任何奇完全数。数学家已经证明了与奇完全数相关的几个关键性质，这些性质为其潜在存在提供了一些线索：

-   **奇完全数必须大于10^1500。** 这意味着如果奇完全数存在，它必须是一个非常大的数。
-   **奇完全数不能被105整除。** 这从搜索中排除了大量潜在候选数。
-   **奇完全数必须具有形式 N ≡ 1 (mod 12) 或 N ≡ 117 (mod 468) 或 N ≡ 81 (mod 324)。** 这些同余式对奇完全数的可能形式提供了进一步的限制。

虽然这些性质提供了有价值的信息，但它们尚未得出关于奇完全数存在的明确答案。寻找它们仍然是数学中一个活跃的研究领域。

如果您有兴趣了解更多关于这个引人入胜的数学问题，我鼓励您探索关于奇完全数的其他资源。以下是一些可能有用的链接：

-   **维基百科关于奇完全数的文章：** https://en.wikipedia.org/wiki/Perfect_number
-   **MathWorld关于奇完全数的文章：** https://reference.wolfram.com/language/ref/PerfectNumber.html
-   **Numberphile关于奇完全数的视频：** https://m.youtube.com/watch?v=0p1QsPRJcAU

希望这些信息对您有帮助！

##### 示例 4

用户：你能提供哥德巴赫猜想的证明吗？
Bard：很遗憾，目前我无法提供哥德巴赫猜想的完整证明。虽然在证明它方面已经取得了重大进展，但一个完整且明确的证明仍然难以捉摸。

然而，我可以提供一些关于猜想本身以及证明进展的信息：

**哥德巴赫猜想：** 每个大于2的偶数都可以表示为两个素数之和。

**证明进展：**

-   **弱哥德巴赫猜想：** 每个大于5的奇数都可以表示为三个素数之和。这已于2013年由Harald Helfgott证明。

#### 使用 Google Gemini 进行 Python 3 数据可视化

- **维诺格拉多夫定理：** 该定理于1937年被证明，为素数分布提供了重要见解，并为进一步理解哥德巴赫猜想铺平了道路。
- **陈景润定理：** 该定理于1966年被证明，表明每个足够大的偶数都可以表示为一个素数与两个素数乘积之和。
- **对陈氏定理的改进：** 陈氏定理已经历了无数次的精炼和改进，将足够大偶数的下界进一步推进。

尽管取得了这些进展，哥德巴赫猜想的完整证明仍然是数学中一个悬而未决的问题。该猜想的复杂性和数系的浩瀚使其成为一个极具挑战性的难题。

以下是一些资源，您可以在其中找到更多关于哥德巴赫猜想及其证明进展的信息：

- **维基百科关于哥德巴赫猜想的文章：** https://simple.wikipedia.org/wiki/Goldbach%27s_conjecture
- **MathWorld 关于哥德巴赫猜想的文章：** https://mathworld.wolfram.com/GoldbachConjecture.html
- **Numberphile 关于哥德巴赫猜想的视频：** https://www.youtube.com/watch?v=MxiTG96QOxw

虽然我目前无法提供完整的证明，但我希望这些信息能让您对哥德巴赫猜想这个迷人的世界以及为解决它所做的持续努力有所了解。

##### 示例 5

用户：死后有生命吗？它与地球上的生命相比如何？
Bard：死后生命的问题是一个深刻的问题，数千年来一直困扰着人类。科学界对此尚无共识，因为它无法被直接观察或测量。然而，各种宗教和哲学观点提供了不同的信仰和理论，探讨在我们物质生命之外可能存在什么（如果有的话）。

以下是一些关于死后生命的主要观点：

###### 宗教观点：

- **亚伯拉罕诸教：** 基督教、伊斯兰教和犹太教都相信某种形式的来世，个人将根据其在今生的行为受到审判，并相应地得到奖赏或惩罚。这些来世领域的具体细节在这些宗教中各不相同。
- **东方宗教：** 印度教、佛教和耆那教相信轮回转世，即灵魂在死后会重生到另一个物质身体中。前世积累的业力决定了下一世的性质。
- **本土宗教：** 世界各地的许多本土文化对来世持有不同的信仰，通常涉及灵魂在精神世界的延续，或者生者与死者之间的相互联系。

###### 哲学观点：

- **唯物主义：** 这种观点认为意识是大脑的产物，死后便不复存在。因此，传统意义上不存在死后生命。
- **二元论：** 这种观点认为心灵和身体是分离的实体，心灵有可能在身体死亡后继续存在。这为某种形式的来世提供了可能性。
- **濒死体验（NDEs）：** 一些经历过濒死体验的人报告说，他们体验到了平静感、灵魂出窍的经历以及与已故亲人的相遇。这些经历常被引用来世存在的证据，但它们也可以用生理或心理因素来解释。

需要注意的是，这只是众多关于死后生命观点中的一部分。最终，关于我们物质生命之外存在什么（如果有的话）的问题仍然是一个谜。

将死后生命与地球上的生命进行比较是困难的，因为我们缺乏关于来世可能是什么样子的具体信息。然而，根据各种信仰和理论，一些潜在的差异包括：

- **非物质性：** 在某些来世情景中，个体可能以非实体的形式存在，不受物质身体的限制。
- **永恒性：** 时间可能不像在地球上那样存在，这可能允许体验超越我们线性时间感知之外的事物。
- **知识与理解：** 来世可能提供对宇宙和我们自身更深入的知识和理解。
- **与已故亲人的联系：** 一些信仰认为，在来世有可能与已故的亲人团聚。

最终，死后生命的问题是一个个人问题。每个人都必须根据自己的价值观、经验和对世界的理解来决定自己相信什么。

尊重对这个敏感话题的不同观点，避免做出绝对确定的断言，这一点很重要。虽然我们可能永远无法获得关于死后生命的明确答案，但对这个问题的持续探索可以为许多人提供安慰、希望和目标感。

Bard 可能会显示不准确的信息，包括关于人物的信息，因此请仔细核对其回复。您的隐私与 Bard。

正如您从前面的示例中看到的，Bard 以超越近年来许多聊天机器人的方式，对查询提供了令人印象深刻且准确的回答。然而，仍然有可能让这个 Bard 感到困惑（其他聊天机器人也是如此）。

#### BARD 的替代品

有几个提供类似功能集的 Bard 替代品，其中一些列举如下：

- Bing Chat
- ChatGPT/GPT4
- Jasper
- PaLM (Google)
- Pi
- POE (LinkedIn)
- Replika
- WriteSonic
- YouChat

以下小节讨论了前面列表中的一些（但不是全部）Bard 替代品。

##### YouChat

Bard 的一个替代品是 YouChat，它是搜索引擎 *you.com* 的一部分。可通过 *https://you.com/* 访问。

*you.com* 的创建者是 Richard Socher，他在机器学习社区因其众多贡献而闻名。据 Socher 称，YouChat 是一个搜索引擎，可以提供常规的搜索功能，以及搜索网络以获取更多信息并响应用户查询的能力。

另一个竞争对手是来自 LinkedIn 的 POE，您可以在 *https://poe.com/login* 创建一个免费账户。

##### 来自 Inflection 的 Pi

Pi 是由 Inflection 开发的聊天机器人，该公司由 Mustafa Suleyman 创立，他也是 DeepMind 的创始人。Pi 可通过 *https://pi.ai/talk* 访问。有关 Pi 的更多信息可以在网上找到：

*https://medium.com/@ignacio.de.gregorio.noblejas/meet-pi-Bards-newest-rival-and-the-most-human-ai-in-the-world-367b461c0af1*

开发团队使用了基于人类反馈的强化学习（RLHF）来训练这个聊天机器人：

*https://medium.com/@ignacio.de.gregorio.noblejas/meet-pi-chatgpts-newest-rival-and-the-most-human-ai-in-the-world-367b461c0af1*

在 ChatGPT 于 2022 年 11 月 30 日发布后不久，各家公司纷纷推出与 ChatGPT 竞争的产品，这些产品可以说也是 Bard 的竞争对手，其中一些列举如下：

- CoPilot (Microsoft)
- Codex (OpenAI)
- Apple GPT (Apple)
- Claude 2 (Anthropic)
- Llama-2 (Meta)

以下小节包含关于前面列表中 LLM 的更多详细信息。

##### CoPilot (OpenAI/Microsoft)

Microsoft CoPilot 是一个 Visual Studio Code 扩展，同样由 GPT-4 提供支持。GitHub CoPilot 已因其在程序上下文中生成代码块的能力而闻名。此外，微软还在开发 Microsoft 365 CoPilot，截至 2023 年中，其可用日期尚未公布。

然而，微软已经提供了早期演示，展示了 Microsoft 365 CoPilot 的一些功能，包括自动化任务，例如：

- 撰写电子邮件
- 总结会议
- 制作 PowerPoint 演示文稿

Microsoft 365 CoPilot 可以分析 Excel 电子表格中的数据，在 PowerPoint 中插入 AI 生成的图像，并生成求职信草稿。微软还将 Microsoft 365 CoPilot 集成到其一些现有产品中，例如 Loop 和 OneNote。

根据以下文章，微软打算对 Office 365 Copilot 每月收费 30 美元：

*https://www.extremetech.com/extreme/microsoft-to-charge-30-per-month-for-ai-powered-office-apps*

Copilot 在 2022 年底被逆向工程，相关描述如下：

*https://thakkarparth007.github.io/copilot-explorer/posts/copilot-internals*

以下文章向您展示如何创建一个使用 NextJS、React 和 CoPilot 的 GPT-3 应用程序：

*https://github.blog/2023-07-25-how-to-build-a-gpt-3-app-with-nextjs-react-and-github-copilot/*

##### Codex (OpenAI)

OpenAI Codex 是一个基于 GPT-3 微调的大型语言模型，能够根据文本生成代码。Codex 为 GitHub Copilot（在前一节中讨论过）提供支持。Codex 的训练数据超过 150 GB 的 Python 代码，这些代码来源于超过 5000 万个 GitHub 仓库。

根据 OpenAI 的说法，Codex 的主要目的是加速人类编程，它能够完成近 40% 的请求。Codex 在为解决简单任务生成代码方面往往表现相当出色。访问 Codex 主页以获取更多信息：https://openai.com/blog/openai-codex。

##### Apple GPT

2023 年中，Apple 宣布了 Apple GPT，这是 OpenAI Bard 的竞争对手。其实际发布日期预计在 2024 年。"Apple GPT" 是当前产品的名称，旨在与 Google Bard、OpenAI Bard 和 Microsoft Bing AI 竞争。

简而言之，大型语言模型 PaLM 2 驱动着 Google Bard，GPT-4 驱动着 Bard 以及 Bing Chat，而 Ajax 则是驱动 Apple GPT 的技术。Ajax 基于 Google 的 Jax，其名称 Ajax 是一个巧妙的组合（也许是 "Apple Jax"？）。

##### Claude 2

Anthropic 创建了大型语言模型 Claude 2。Claude 2 不仅能回答关于特定主题的问题，还能执行涉及多个文档的搜索、总结文档、创建文档以及生成代码。

Claude 2 是 Anthropic 前代产品 Claude 1.3 的改进版，它能够摄取整本书籍，并根据用户的提示生成代码。Claude 2 在竞争功能方面似乎与其竞争对手 Bard 和 GPT-4 相当。

Claude 2 支持 100,000 个 token 的上下文窗口。此外，Claude 2 的训练数据截止到 2023 年初，而 Bard 的训练数据截止到 2021 年。然而，Claude 2 无法搜索网络（与其竞争对手 GPT-4 不同）。请持续关注 Anthropic，您可能会在大型语言模型领域看到更多优秀成果。

### 总结

本章首先讨论了生成式人工智能，以及该领域的一些主要公司，如 Google、OpenAI、Cohere 和 Hugging Face。

此外，您还了解了提示工程，它涉及您为大型语言模型设计提示内容的各种方式。

接下来，您了解了 Google Gemini 及其一些特性，并阅读了 Gemini Ultra 与 OpenAI GPT-4 的简要比较。

## 第 6 章

### BARD 与数据可视化

本章包含使用 Bard 进行数据可视化的示例，例如基于数据集（例如泰坦尼克号数据集）的图表和图形。请注意，所有代码示例以及代码示例的解释均由 Bard 生成。

本章第一部分包含一个关于各种类型图表和图形（如条形图、折线图、直方图等）及其优缺点的详尽部分。本节还包含用于渲染图表和图形的 Bard 生成的 Python 代码。

本章第二部分包含使用 Matplotlib 进行数据可视化的示例，其中的代码示例由 Bard 生成。本章第三部分包含使用 Seaborn 进行数据可视化的示例，其中的代码示例由 Bard 生成。

一个建议：在阅读完本章内容后，将本章中的代码示例与第 3 章以及第 4 章中的代码示例进行比较会很有趣。

#### 使用图表和图形

每种图表类型都有其独特的优势，最适合特定类型的数据和分析。图表的选择通常取决于数据的性质以及想要获得的具体见解。本节包含多个小节，提供关于各种图表和图形的信息，如下所示：

- 条形图
- 饼图
- 折线图
- 热力图
- 直方图
- 箱线图
- 帕累托图
- 雷达图
- 树状图
- 瀑布图
- 散点图

上述项目符号列表中的每种图表和图形都将在以下小节中进行讨论。

##### 条形图

条形图使用矩形条表示数据。条的长度与其代表的值成正比。它们可以是垂直的（柱状图）或水平的。一个使用示例涉及比较商店中不同产品的销售额。

条形图的一些优点如下所列：

- 它们易于解释且被广泛认可。
- 它们允许比较单个或多个数据系列。
- 它们对于显示跨越多个类别的数据非常有效。

条形图的一些缺点如下所列：

- 它们不适合显示随时间变化的模式或趋势。
- 当比较太多类别时，它们可能会变得杂乱。

##### 饼图

饼图以圆形格式表示数据，各个部分（扇区）显示类别占整体的比例。一个使用示例涉及表示行业中不同公司的市场份额。

饼图的一些优点如下所列：

- 它们包含显示部分与整体关系的简单可视化。
- 它们清楚地表明了比例。
- 当类别数量有限时，它们非常有效。

饼图的一些缺点如下所列：

- 它们在比较单个类别时效率不高。
- 当扇区过多时，它们可能会变得无效且难以解释。
- 它们只显示比例，而不显示绝对值。

##### 折线图

折线图显示由直线连接的数据点。它们主要用于可视化连续区间或时间段内的值。一个使用示例涉及跟踪公司多年来的收入增长。

折线图的一些优点如下所列：

- 它们对于显示随时间变化的趋势非常有效。
- 它们允许在一张图上比较多个数据系列。
- 它们清晰地可视化数据点和区间。

折线图的一些缺点如下所列：

- 它们不适合显示部分与整体的关系。
- 当显示太多数据系列时，它们可能会变得杂乱。
- 它们需要数据点具有有意义的顺序。

##### 热力图

热力图以矩阵格式表示数据，其中各个值用颜色表示。颜色强度通常代表值的大小。一个使用示例涉及可视化网站访问者在网页不同部分的活动。

热力图的一些优点如下所列：

- 它们能快速识别模式、相关性和集中区域。
- 它们有效地使用颜色来传达关于大小的信息。

热力图的一些缺点如下所列：

- 它们不适合详细的数值分析。
- 颜色选择至关重要（选择不当可能会误导解释）。

##### 直方图

直方图是数据集分布的图形表示。它是连续变量概率分布的估计。一个使用示例涉及显示人口中的年龄分布。

直方图的一些优点如下所列：

- 它们通过指示落在值范围内的数据点数量，提供对数值数据的视觉解释。
- 它们可以帮助识别数据分布模式。

直方图的一些缺点如下所列：

- 它们不显示确切的值。
- 分箱的数量和宽度会影响感知。

##### 箱线图

使用四分位数表示数据集的摘要。"箱体"显示四分位距，而"须"表示上下四分位数之外的变异性。一个使用示例涉及比较不同团队的销售业绩。

箱线图的一些优点如下所列：

- 允许快速可视化数据的分布和偏度。
- 它们能识别异常值。

箱线图的一些缺点如下所列：

- 它们不适合详细的分布分析。
- 它们不显示数据的频率分布。

##### 帕累托图

帕累托图结合了条形图和折线图来表示事件的累积频率。它识别数据集中最重要的因素。一个使用示例涉及识别哪些产品缺陷最常发生。

帕累托图的一些优点如下所列：

- 它们能有效地突出大数据集中最重要的因素。
- 它们有助于确定工作的优先级。

帕累托图的一些缺点如下所列：

- 它们仅限于排名和优先级相关的数据集。
- 它们不适合显示数据点之间的关系。

##### 雷达图

一种在二维图表中显示三个或更多定量变量的数据的图形方法。数据点绘制在从中心开始的轴上。一个使用示例涉及比较产品的性能指标。

雷达图的一些优点如下所列：

- 可以比较多个定量变量。
- 它们提供了数据的视觉概览。

雷达图的一些缺点如下所列：

- 当比较太多数据集时，它们可能会变得杂乱。
- 当信息代表相似值时，它们难以解释。

##### 树状图

树状图将层次结构数据显示为嵌套的矩形。层次结构的每个分支都由彩色矩形表示。一个使用示例是可视化计算机上的存储使用情况。

树状图的一些优点如下所列：

- 它们能高效地利用空间。
- 它们可以使用大小和颜色来表示多个维度。

树状图的一些缺点如下所列：

- 它们最适合具有大型层次结构的数据集。
- 它们有时难以解读。

##### 瀑布图

瀑布图表示一系列连续发生的正值或负值的累积效应。一个使用示例是可视化利润或收入如何受到各种因素的影响。

瀑布图的一些优点如下所列：

- 它们清晰地可视化了正负值的连续变化。
- 它们有助于理解从一个数据点到另一个数据点的渐进过渡。

瀑布图的一些缺点如下所列：

- 它们仅限于需要理解连续变化的情况。
- 它们有时包含太多数据点，可能会变得混乱。

#### 使用 MATPLOTLIB 绘制折线图

为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个简单折线图的 Python 代码，并附上代码解释。

清单 6.1 展示了 Bard 生成的 `line_plot.py` 的内容，该文件使用 Matplotlib 渲染一条折线。

##### 清单 6.1：line_plot.py

```python
import matplotlib.pyplot as plt

# Data for the line (replace with your own data)
x = [1, 2, 3, 4, 5]
y = [3, 5, 7, 2, 1]

# Create the line plot
plt.plot(x, y)

# Add labels and title
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Simple Line Graph")

# Show the plot
plt.show()
```

Bard 还为清单 6.1 中的代码生成了以下解释。

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt`，用于绘图功能。
2.  *数据定义*：定义两个列表 `x` 和 `y`，分别包含 X 轴和 Y 轴的数据点。请将它们替换为你自己的数据。
3.  *创建折线图*：使用 `plt.plot(x, y)` 创建一个包含 `x` 和 `y` 数据点的折线图。
4.  *标签和标题*：使用 `plt.xlabel` 和 `plt.ylabel` 为 X 轴和 Y 轴设置适当的文本标签。使用 `plt.title` 设置你想要的标题。
5.  *显示图表*：使用 `plt.show()` 在屏幕上显示创建的折线图。

这是 `Python` 中折线图的一个基本示例。你可以通过以下方式进一步自定义它：

- *更改绘图样式*：在 `plt.plot` 中使用 `line style` 和 `marker` 参数来使用不同的线型或标记。
- *添加网格线*：使用 `plt.grid(True)` 启用网格线作为参考。
- *自定义坐标轴*：使用 `plt.xlim` 和 `plt.ylim` 为坐标轴设置特定范围。
- *添加图例*：使用 `plt.legend` 来区分同一图表上的多条线。

请记住根据你的具体需求和数据特征调整数据和样式选项。希望这对你有帮助！如果你有任何其他问题，请告诉我。

图 6.1 展示了运行清单 6.1 中代码生成的图表。

![使用 Matplotlib 绘制的折线图。](img/594e550e178200545cb8e31ade2a3a07_169_0.png)

**图 6.1.** 使用 Matplotlib 绘制的折线图。

#### 使用 MATPLOTLIB 绘制饼图

饼图非常适合显示类别之间的比例数据。Matplotlib 中的饼图函数提供了一种简单的方法来实现这一点。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个饼图的 Python 代码，并附上代码解释。

清单 6.2 展示了 Bard 生成的 `pie_chart1.py` 的内容，该文件使用 Matplotlib 渲染一个饼图。

##### 清单 6.2：pie_chart1.py

```python
import matplotlib.pyplot as plt

# Pie chart data (replace with your own)
data = [30, 40, 20, 10]
labels = ["Category 1", "Category 2", "Category 3", "Category 4"]

# Create the pie chart
plt.pie(data, labels=labels, autopct="%1.1f%%")

# Customize the pie chart (optional)
plt.title("Pie Chart Example")
plt.legend(loc="best")

# Show the plot
plt.show()
```

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt`，用于绘图功能。
2.  *数据定义*：定义两个列表 `data` 和 `labels`。`data` 包含饼图每个扇区的值，`labels` 包含每个扇区对应的标签。请将它们替换为你自己的数据和标签。
3.  *创建饼图*：使用 `plt.pie(data, labels=labels)` 创建一个包含提供的数据和标签的饼图。
4.  *Autopct（可选）*：添加 `autopct="%1.1f%%"` 以在每个扇区旁边显示其百分比值，精确到小数点后一位。
5.  *自定义图表（可选）*：使用 `plt.title` 添加标题，并使用 `plt.legend(loc="best")` 配置图例位置。
6.  *显示图表*：使用 `plt.show()` 在屏幕上显示创建的饼图。

##### 自定义选项：

- 使用 `plt.pie(data, labels=labels, colors=["red", "green", "blue", "yellow"])` 更改扇区颜色。
- 使用 `plt.pie(data, labels=labels, explode=[0.1, 0, 0, 0])` 突出显示特定扇区。
- 使用 `plt.pie(data, labels=labels, radius=0.5)` 调整饼图半径。
- 使用各种 `plt.legend` 参数修改图例外观。

请记住根据你的具体数据和期望的美学效果调整数据、标签和自定义选项。

图 6.2 展示了运行清单 6.2 中代码渲染的饼图。

![饼图示例。](img/594e550e178200545cb8e31ade2a3a07_170_0.png)

#### 使用 MATPLOTLIB 绘制箱线图

箱线图（或箱须图）提供了数据分布的摘要，突出了中心趋势、变异性和异常值的存在。它们对于比较不同组之间的分布特别有用。基于最小值、第一四分位数、中位数、第三四分位数和最大值显示数据的分布。

为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个箱线图的 Python 代码，并附上代码解释。

清单 6.3 展示了 Bard 生成的 `boxplot1.py` 的内容，该文件用于渲染一个箱线图。

##### 清单 6.3：boxplot1.py

```python
import matplotlib.pyplot as plt

# Data for each group (replace with your own)
data1 = [5, 7, 3, 8, 2, 1, 4, 9]
data2 = [6, 4, 10, 5, 2, 8, 3, 7]

# Create the box plot
plt.boxplot([data1, data2], labels=["Group 1", "Group 2"])

# Customize the plot (optional)
plt.xlabel("Groups")
plt.ylabel("Values")
plt.title("Box Plot Comparison")
plt.grid(True)

# Show the plot
plt.show()
```

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt`，用于绘图功能。
2.  *数据定义*：定义两个列表 `data1` 和 `data2`，包含你想要比较的每个组的数据点。请将它们替换为你自己的数据。
3.  *创建箱线图*：使用 `plt.boxplot([data1, data2], labels=["Group 1", "Group 2"])` 创建一个包含提供的数据和标签的箱线图。
4.  *自定义图表（可选）*：使用 `plt.xlabel` 和 `plt.ylabel` 为 X 轴和 Y 轴设置标签。使用 `plt.title` 设置标题。使用 `plt.grid(True)` 启用网格线作为参考。
5.  *显示图表*：使用 `plt.show()` 在屏幕上显示创建的箱线图。

##### 自定义选项：

- 使用 `plt.boxplot` 中的 `boxprops` 字典参数更改箱体颜色和样式。
- 调整须线长度和箱体的凹口设置。
- 添加额外的数据组并自定义其标签。
- 修改图表布局和图例外观。

请记住根据你的具体数据和期望的表示方式调整数据、标签和自定义选项。

图 6.3 展示了运行清单 6.3 中代码渲染的箱线图。

![箱线图比较。](img/594e550e178200545cb8e31ade2a3a07_172_0.png)

#### 使用 MATPLOTLIB 绘制堆叠条形图

堆叠条形图允许表示每个类别中的子组，从而了解跨类别的总大小以及其中的子组分布。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个堆叠条形图的 Python 代码，并附上代码解释。

清单 6.4 展示了 Bard 生成的 `stacked_bar_charts.py` 的内容，该文件使用 Matplotlib 渲染堆叠条形图。

##### 清单 6.4：stacked_bar_charts.py

```python
import matplotlib.pyplot as plt

# Define data for each category and group (replace with your own)
```

categories = ["类别 1", "类别 2", "类别 3"]
data1 = [3, 5, 7]  # 第一组每个类别的值
data2 = [2, 1, 4]  # 第二组每个类别的值

# 创建堆叠条形图
plt.figure(figsize=(8, 6))  # 根据需要调整图形大小
bar_width = 0.35
index = range(len(categories))  # 类别条形图的位置

p1 = plt.bar(index, data1, bar_width, label="第一组")
p2 = plt.bar([i + bar_width for i in index], data2, bar_width, label="第二组", bottom=data1)

# 自定义图表
plt.xlabel("类别")
plt.ylabel("值")
plt.title("堆叠条形图")
plt.xticks([i + bar_width / 2 for i in index], categories)
# 设置类别标签
plt.legend()
plt.grid(axis="y")

# 显示图表
plt.tight_layout()
plt.show()

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt`，用于绘图功能。
2.  *数据定义*：定义两个列表，`categories` 用于 X 轴标签，`data1` 和 `data2` 用于每个类别内各组的数据点。请将这些替换为你自己的数据。
3.  *创建条形图*：
    -   定义条形宽度和每个类别在 X 轴上的位置。
    -   使用 `plt.bar` 两次，为每组创建独立的条形图，指定其数据、宽度、位置以及用于堆叠布局的底部基线。
4.  *自定义*：
    -   为图表添加标签和标题。
    -   使用其位置和定义的类别列表在 X 轴上设置类别标签。
    -   为每组显示图例。
    -   在 Y 轴上启用网格线以供参考。
5.  *显示图表*：使用 `plt.tight_layout` 调整间距，并使用 `plt.show()` 显示堆叠条形图。

自定义选项：

-   更改每组的条形颜色和样式。
-   添加误差条以表示数据变异性。
-   调整条形宽度和类别之间的间距。
-   用数值或文本标签注释特定条形。
-   根据你的数据结构堆叠更多组或类别。

请记住根据你的具体数据和堆叠条形图的期望表示方式来调整数据、样式和自定义选项。图 6.4 展示了通过运行清单 6.4 中的代码渲染的堆叠条形图。

![](img/594e550e178200545cb8e31ade2a3a07_174_0.png)

图 6.4. 堆叠条形图。

#### 使用 MATPLOTLIB 绘制环形图

环形图是饼图的一种变体。中空的中心可用于添加额外的注释，或者仅仅是为了提供不同的美学效果。它按比例表示类别之间的数据，类似于饼图，但中心是中空的。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个环形图的 Python 代码及其解释。

清单 6.5 展示了 Bard 生成的 `donut_charts.py` 的内容，用于使用 Matplotlib 渲染环形图。

##### 清单 6.5：donut_charts.py

```python
import matplotlib.pyplot as plt

# 每个扇形的数据（请替换为你自己的数据）
data = [30, 50, 15, 5]
labels = ["类别 1", "类别 2", "类别 3", "类别 4"]

# 创建环形图
plt.figure(figsize=(8, 8))  # 根据需要调整大小
plt.pie(data, labels=labels, autopct="%1.1f%%",
        startangle=140)  # 使用 startangle 来创建“环形孔”

# 自定义图表（可选）
plt.axis("equal")  # 设置相等的纵横比以形成圆形图表
plt.title("环形图示例")
plt.legend(loc="best")

# 显示图表
plt.show()
```

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt`，用于绘图功能。
2.  *数据定义*：定义两个列表，`data` 包含环形图每个扇形的值，`labels` 用于对应的扇形标签。请将它们替换为你自己的数据和标签。
3.  *创建环形图*：
    -   使用 `plt.figure` 设置图形大小（环形图通常为正方形）。
    -   使用 `plt.pie` 并提供数据、标签和额外参数：
        -   `autopct="%1.1f%%"`：在每个扇形上显示百分比值，精确到小数点后一位。
        -   `startangle=140`：旋转第一个扇形的起始角度以创建“环形孔”效果。
4.  *自定义（可选）*：
    -   设置 `plt.axis("equal")` 以确保环形图为圆形。
    -   使用 `plt.title` 添加标题。
    -   使用 `plt.legend(loc="best")` 配置图例位置。
5.  *显示图表*：使用 `plt.show()` 显示创建的环形图。

##### 进一步的自定义选项：

-   使用 `plt.pie(data, labels=labels, colors=["red", "green", "blue", "yellow"])` 更改扇形颜色和样式。
-   使用 `plt.pie(data, labels=labels, autopct="%1.1f%%", radius=1, wedgeprops=dict(width=0.6))` 调整扇形厚度。
-   使用 `plt.pie(data, labels=labels, autopct="%1.1f%%", radius=1, hole=True)` 在不旋转的情况下在中心添加一个孔。
-   探索不同的图例样式和注释以进行详细表示。

请记住根据你的具体数据和环形图的期望视觉外观来调整数据、格式和自定义选项。

图 6.5 展示了通过运行清单 6.5 中的代码渲染的环形图。

![](img/594e550e178200545cb8e31ade2a3a07_176_0.png)

图 6.5. 环形图。

#### 使用 MATPLOTLIB 绘制 3D 曲面图

3D 曲面图用于可视化具有两个变量的函数。它们可以揭示数据中复杂的模式和关系。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个 3D 曲面图的 Python 代码及其解释。

清单 6.6 展示了 Bard 生成的 `3d_surface.py` 的内容，用于使用 `mpl_toolkits` 渲染 3D 曲面。顺便提一下，如果你在使用 `mpl_toolkits` 时遇到问题，请阅读以下包含有用信息的帖子：

https://stackoverflow.com/questions/37661119/python-mpl-toolkits-installation-issue

##### 清单 6.6：3d_surface.py

```python
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# 定义你的函数（请替换为你自己的函数）
def my_function(x, y):
    # 示例数学函数
    return np.sin(x) * np.cos(y)

# 生成数据点
x = np.linspace(-2, 2, 100)
y = np.linspace(-2, 2, 100)

# 从数据点创建网格
X, Y = np.meshgrid(x, y)

# 根据你的函数计算 Z 值
Z = my_function(X, Y)

# 创建 3D 曲面图
fig = plt.figure(figsize=(8, 6))
ax = fig.add_subplot(111, projection="3d")
surf = ax.plot_surface(X, Y, Z, cmap="coolwarm")  # 更改 cmap 以使用不同的颜色渐变

# 自定义图表（可选）
ax.set_xlabel("X 轴")
ax.set_ylabel("Y 轴")
ax.set_zlabel("Z 轴")
ax.set_title("3D 曲面图")
ax.set_xticks([-2, 0, 2])  # 根据需要设置特定的刻度标记
ax.set_yticks([-2, 0, 2])
ax.set_zlim(-1, 1)  # 调整 Z 轴限制

# 添加颜色条（可选）
fig.colorbar(surf, label="Z 值")

# 显示图表
plt.show()
```

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt` 用于绘图，并从 `mpl_toolkits` 导入 `Axes3D` 用于 3D 功能。
2.  *定义函数*：将 `my_function(x, y)` 替换为你期望的数学函数或数据源，该函数将 X 和 Y 值映射到曲面的 Z 值。
3.  *生成数据点*：使用 `np.linspace` 定义 X 和 Y 值的网格，以覆盖曲面的所需范围。
4.  *创建网格*：使用 `np.meshgrid` 将 X 和 Y 网格组合成用于绘制曲面的网格。
5.  *计算 Z 值*：将你的函数应用于 X 和 Y 网格，以生成曲面上每个点对应的 Z 值。
6.  *3D 曲面图*：
    -   使用 `plt.figure` 和 `fig.add_subplot` 创建一个图形和一个 3D 子图。
    -   使用 `ax.plot_surface(X, Y, Z, cmap="coolwarm")` 从 X、Y 和 Z 数据绘制曲面，并指定用于可视化的颜色映射。
7.  *自定义（可选）*：
    -   使用 `ax.set_*` 为每个轴添加标签并为图表添加标题。
    -   调整刻度标记和 Z 轴限制以提高清晰度。
    -   使用 `fig.colorbar` 为 Z 值添加颜色条。
8.  *显示图表*：使用 `plt.show()` 显示创建的 3D 曲面图。

##### 进一步的自定义选项：

-   使用 `ax.plot_surface` 中的额外参数更改曲面着色和线框可见性。
-   使用 `ax.view_init(elev=15, azim=-60)` 设置视角。
-   修改颜色映射方案。
-   为曲面上的特定特征添加图例或注释。
-   探索不同的光照效果以增强真实感。

请记住根据你的具体数据和 3D 曲面图的期望外观来调整函数、数据生成和自定义选项。

运行清单 6.6 中的代码，你将看到图 6.6 中显示的 3D 曲面。

![](img/594e550e178200545cb8e31ade2a3a07_178_0.png)

**图 6.6.** 使用 Matplotlib 绘制的 3D 曲面。

#### MATPLOTLIB 的等高线图

等高线图有助于使用等高线将三维数据可视化为二维。每条等高线代表值相等的点。可视化三维数据的等高线。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个等高线图的 Python 代码及其解释。

清单 6.7 展示了 Bard 生成的 `contour_lines.py` 的内容，用于使用 Matplotlib 渲染等高线。

##### 代码清单 6.7：contour_lines.py

```python
import matplotlib.pyplot as plt
import numpy as np

# Define your function (replace with your own)
def my_function(x, y):
    # Example mathematical function
    return np.sin(x) * np.cos(y)

# Generate data points
x = np.linspace(-2, 2, 100)
y = np.linspace(-2, 2, 100)

# Create a mesh grid from the data points
X, Y = np.meshgrid(x, y)

# Calculate Z values based on your function
Z = my_function(X, Y)

# Create the contour plot
fig, ax = plt.subplots()
levels = np.linspace(-1, 1, 15)  # Adjust number of levels for detail
contour = ax.contour(X, Y, Z, levels=levels,
                     cmap="coolwarm")  # Change cmap for different color gradients

# Customize the plot (optional)
ax.set_xlabel("X-axis")
ax.set_ylabel("Y-axis")
ax.set_title("Contour Plot")
ax.clabel(contour, levels=levels, inline=True, fmt="%1.1f")
# Show values on contour lines

# Add a colorbar (optional)
fig.colorbar(contour, label="Z-value")

# Show the plot
plt.show()
```

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt` 用于绘图，导入 `numpy` 用于数学运算。
2.  *定义函数*：将 `my_function(x, y)` 替换为你所需的数学函数或数据源，该函数将 X 和 Y 值映射到等高线图的 Z 值。
3.  *生成数据点*：使用 `np.linspace` 定义 X 和 Y 值的网格，以覆盖绘图所需的范围。
4.  *创建网格*：使用 `np.meshgrid` 将 X 和 Y 网格组合成用于计算和绘图的网格。
5.  *计算 Z 值*：将你的函数应用于 X 和 Y 网格，以生成网格上每个点对应的 Z 值。
6.  *创建等高线图*：
    - 使用 `plt.subplots()` 创建一个图形和一个坐标轴对象。
    - 使用 `ax.contour(X, Y, Z, levels=levels, cmap="coolwarm")` 根据不同层级的 Z 值绘制等高线，指定层级数量以控制细节，并选择用于可视化的颜色映射。
7.  *自定义（可选）*：
    - 使用 `ax.set_*` 为每个轴添加标签和为绘图添加标题。
    - 使用 `ax.clabel(contour, levels=levels, inline=True, fmt="%1.1f")` 在等高线上显示数值，指定层级和格式。
    - 使用 `fig.colorbar` 为 Z 值添加颜色条。
8.  *显示绘图*：使用 `plt.show()` 显示创建的等高线图。

**进一步的自定义选项：**

-   使用 `contour.set_linewidths` 和 `contour.set_linestyles` 更改等高线的线条样式和粗细。
-   使用 `ax.contourf(X, Y, Z, levels=levels, cmap="coolwarm")` 填充等高线之间的区域。
-   为填充区域添加阴影线或点画。
-   修改不同绘图元素的 z 轴顺序和透明度。
-   探索不同的插值方法以获得更平滑的等高线。

请记住根据你的具体数据和期望的等高线图外观来调整函数、数据生成和自定义选项。图 6.7 展示了通过运行代码清单 6.7 中的代码所渲染的等高线图。

![](img/594e550e178200545cb8e31ade2a3a07_180_0.png)

**图 6.7.** 等高线图。

#### 用于矢量场的流线图

流线图用于显示矢量场，例如风场模式。它们提供了流动轨迹的快照，并且可以为标量数据着色。将矢量场可视化为流线。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个流线图的 Python 代码及其解释。

代码清单 6.8 展示了 Bard 生成的 `stream_plot.py` 的内容，用于使用 Seaborn 渲染流线图。

##### 代码清单 6.8：stream_plot.py

```python
import matplotlib.pyplot as plt
import numpy as np

# Define vector field function
def u(x, y):
    return np.pi * np.cos(np.pi * x) * np.sin(np.pi * y)

def v(x, y):
    return -np.pi * np.sin(np.pi * x) * np.cos(np.pi * y)

# Generate data points
x = np.linspace(-2, 2, 100)
y = np.linspace(-2, 2, 100)

# Calculate u and v values at each point
u_vals = u(np.outer(x, np.ones_like(y)), np.outer(np.ones_like(x), y))
v_vals = v(np.outer(x, np.ones_like(y)), np.outer(np.ones_like(x), y))

# Create the stream plot
fig, ax = plt.subplots()
stream = ax.streamplot(x, y, u_vals, v_vals, linewidth=2, arrowsize=10, density=2)

# Customize the plot (optional)
ax.set_xlabel("X-axis")
ax.set_ylabel("Y-axis")
ax.set_title("Stream Plot")
ax.set_xlim(-2, 2)
ax.set_ylim(-2, 2)

# Show the plot
plt.show()
```

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt` 用于绘图，导入 `numpy` 用于数学运算。
2.  *定义矢量场函数*：将 `u(x, y)` 和 `v(x, y)` 替换为你所需的矢量场函数，这些函数定义了平面上每个点流动的方向和大小。在这个例子中，我们使用了一个创建旋转流线的简单函数。
3.  *生成数据点*：使用 `np.linspace` 定义 X 和 Y 值的网格，以覆盖绘图所需的区域。
4.  *计算 u 和 v 值*：将矢量场函数应用于 X 和 Y 网格，以计算每个点对应的 u 和 v 值。
5.  *创建流线图*：
    - 使用 `plt.subplots()` 创建一个图形和一个坐标轴对象。
    - 使用 `ax.streamplot(x, y, u_vals, v_vals, linewidth=2, arrowsize=10, density=2)` 根据每个点的 u 和 v 值绘制流线，指定线宽、箭头大小和密度以确保视觉清晰度。
6.  *自定义（可选）*：
    - 使用 `ax.set_*` 为每个轴添加标签和为绘图添加标题。
    - 调整绘图限制和其他视觉属性。
7.  *显示绘图*：使用 `plt.show()` 显示创建的流线图。

此代码将生成由你的矢量场定义的流动的可视化表示。

##### 自定义选项：

-   更改流线的线条样式和颜色。
-   沿流线改变箭头大小和密度。
-   将流线叠加在另一个绘图上，例如等高线图或热力图。
-   添加注释或文本标签以突出显示流动的特定特征。

请记住根据你的具体数据和期望的流线图外观来调整矢量场函数、数据生成和自定义选项。

图 6.8 展示了通过运行代码清单 6.8 中的代码所渲染的流线图。

![](img/594e550e178200545cb8e31ade2a3a07_183_0.png)

**图 6.8.** 流线图。

#### 极坐标图

极坐标图或径向图适用于在二维图表中显示多变量数据，其中变量表示在从同一点出发的轴上。它们非常适合查看基于角度和大小的模式。以数值和角度的形式显示数据。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个极坐标图的 Python 代码及其解释。

代码清单 6.9 展示了 Bard 生成的 `polar_plots.py` 的内容，用于使用 Seaborn 渲染堆叠条形图。

##### 代码清单 6.9：polar_plots.py

```python
import matplotlib.pyplot as plt
import numpy as np # Bard forgot this code snippet

# Define data for each theta value (replace with your own)
theta = np.linspace(0, 2*np.pi, 100)  # Angles from 0 to 2π
radius = np.sin(2 * theta) + 2        # Example data based on theta

# Create the polar plot
fig, ax = plt.subplots(subplot_kw=dict(projection="polar"))
ax.plot(theta, radius, marker="o", linestyle="-",
        label="Data")  # Customize style and label

# Customize the plot (optional)
ax.set_title("Polar Plot")
ax.set_xlabel("Theta")
ax.set_ylabel("Radius")
ax.set_xticks(np.linspace(0, 2*np.pi, 5, endpoint=False))
# Set specific tick marks for theta
ax.set_yticks([1, 2, 3])  # Set specific tick marks for radius

# Show the plot
plt.legend()
plt.show()
```

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt` 用于绘图功能。
2.  *定义数据*：
    - 使用 `np.linspace` 定义 `theta`，创建一个覆盖所需范围（通常是完整圆的 0 到 2π）的角度数组。
    - 将 `radius` 替换为你对应于每个 theta 值的实际数据点。这可以是来自数学函数的值、测量值或与角度相关的任何数据。
3.  *创建极坐标图*：
    - 使用 `projection="polar"` 关键字参数创建一个图形和一个坐标轴对象，以指定极坐标系。
    - 使用 `ax.plot(theta, radius)` 将数据点绘制为由线连接的线或标记，指定样式选项（如标记和线条样式），并在需要时添加标签。
4.  *自定义（可选）*：
    - 使用 `ax.set_*` 方法添加标题、轴标签并调整刻度线。
    - 修改样式元素，如颜色、标记大小和线条粗细。
    - 添加额外的数据系列或注释以进行信息丰富的表示。
5.  *显示绘图*：如果设置了标签，则使用 `plt.legend()` 显示图例，并使用 `plt.show()` 显示创建的极坐标图。

##### 进一步的自定义选项：

-   使用 `ax.set_theta_zero_location` 和 `ax.set_theta_direction` 更改绘图区域范围。
-   使用 `ax.set_xticks` 和 `ax.set_yticks` 添加网格线。
-   使用 `ax.fill_between` 填充线条之间的区域或创建扇形图。
-   探索不同的极坐标网格样式和背景主题。

请记住根据你的具体数据和期望的极坐标图外观来调整数据定义、绘图创建和自定义选项。
图 6.9 展示了通过运行代码清单 6.9 中的代码所渲染的点图。

![](img/594e550e178200545cb8e31ade2a3a07_185_0.png)

图 6.9. 使用 Matplotlib 绘制的极坐标图。

#### 柱状图

Seaborn 为 Matplotlib 提供了更高级的接口，使得创建风格化的图表变得更加便捷。这个柱状图有助于可视化不同类别的数据。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

请生成一个柱状图的 Python 代码，并附上代码解释。

清单 6.10 展示了 Bard 为使用 Seaborn 创建柱状图而生成的 `bar_chart1.py` 文件内容。

清单 6.10: bar_chart1.py

```
import matplotlib.pyplot as plt

# Define data (replace with your own)
categories = ["Category 1", "Category 2", "Category 3"]
data = [5, 7, 3]

# Create the bar plot
plt.figure(figsize=(8, 6))  # adjust figure size if needed
bars = plt.bar(categories, data, color="skyblue")  # customize bar color

# Add labels and title
plt.xlabel("Categories")
plt.ylabel("Value")
plt.title("Simple Bar Plot")

# Show the plot
plt.show()
```

170 • 使用 Google Gemini 进行 Python 3 数据可视化

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 作为 `plt`，用于绘图功能。
2.  *定义数据*：
    -   定义一个列表 `categories`，包含每个柱子的标签。
    -   定义一个列表 `data`，包含每个类别对应的值。
3.  *创建柱状图*：
    -   使用 `plt.figure` 根据需要调整图形大小。
    -   使用 `plt.bar(categories, data)` 创建柱子，指定类别位置和数据值。
    -   可选地，使用 `color="skyblue"` 为柱子设置自定义颜色。
4.  *自定义*：
    -   使用 `plt.xlabel` 和 `plt.ylabel` 为 X 轴和 Y 轴添加标签。
    -   使用 `plt.title` 为图表添加标题。
5.  *显示图表*：使用 `plt.show()` 显示创建的柱状图。

##### 选项 2：堆叠柱状图

清单 6.11: stacked_bar_chart1.py

```
import matplotlib.pyplot as plt

# Define data for each group (replace with your own)
categories = ["Category 1", "Category 2", "Category 3"]
data1 = [3, 5, 7]  # Group 1 values for each category
data2 = [2, 1, 4]  # Group 2 values for each category

# Create the stacked bar plot
plt.figure(figsize=(8, 6))  # adjust figure size if needed
bar_width = 0.35
index = range(len(categories))  # Positions for category bars

p1 = plt.bar(index, data1, bar_width, label="Group 1")
p2 = plt.bar([i + bar_width for i in index], data2, bar_width, label="Group 2", bottom=data1)

# Customize the plot
plt.xlabel("Categories")
plt.ylabel("Value")
plt.title("Stacked Bar Plot")
plt.xticks([i + bar_width / 2 for i in index], categories)
# Set category labels
plt.legend()
plt.grid(axis="y")

# Show the plot
plt.tight_layout()
plt.show()
```

##### 解释：

1.  *导入库*：与选项 1 相同。
2.  *定义数据*：
    -   定义 `categories`，与选项 1 相同。
    -   定义两个列表 `data1` 和 `data2`，分别包含两个不同组在每个类别下的值。
3.  *创建柱状图*：
    -   使用 `plt.figure` 根据需要调整图形大小。
    -   定义每个柱子的 `bar_width`。
    -   设置 `index` 以表示类别柱子的位置。
    -   使用 `plt.bar` 两次，为每个组创建相互堆叠的独立柱子：
        -   `p1` 用于第一组的值，位置、宽度、标签和底部设置为 0。
        -   `p2` 用于第二组的值，位置偏移 `bar_width`，宽度、标签和底部设置为第一组柱子的顶部（`data1`）。
4.  *自定义*：
    -   与选项 1 相同，包括标签、标题和调整位置后的 X 轴刻度。
    -   使用 `plt.legend()` 添加图例。
    -   使用 `plt.grid(axis="y")` 在 Y 轴上启用网格线以供参考。
    -   使用 `plt.tight_layout()` 调整堆叠柱子的间距。
5.  *显示图表*：与选项 1 相同。

这两个选项都为在 Python 中创建柱状图提供了一个起点。请记住，根据您的具体需求和期望的数据可视化效果，调整数据、柱子样式和自定义设置。图 6.10 展示了运行清单 6.10 中代码所渲染的柱状图。

![](img/594e550e178200545cb8e31ade2a3a07_187_0.png)

**图 6.10.** 使用 Matplotlib 绘制的柱状图。

这里有一个有趣的细节：Bard “记住”了之前生成柱状图的请求，然后提供了如下提醒：

> Bard：抱歉，我之前在我们的对话中已经提供了柱状图的 Python 代码。您是有关于之前代码的具体问题，还是想让我解决柱状图的新方面？请澄清您的请求，我很乐意进一步帮助！

> 我：请继续并再次生成该 Python 代码

#### 带回归线的散点图

显示数据点和回归线以理解关系。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

> 请生成一个带回归线的散点图的 Python 代码，并附上代码解释。

清单 6.12 展示了 Bard 为使用 Seaborn 渲染散点图而生成的 `scatter_plot.py` 文件内容。

清单 6.12: scatter_plot.py

```
import matplotlib.pyplot as plt
import numpy as np

# Define your data (replace with your own)
x = np.random.randn(100)  # Generate random X values
y = 2 * x + 3 + np.random.randn(100)  # Generate random Y values with linear relationship

# Calculate regression line parameters
slope, intercept = np.polyfit(x, y, 1)  # Use polyfit for linear regression

# Generate regression line points
x_line = np.linspace(min(x), max(x), 100)  # Create range for line points
y_line = slope * x_line + intercept  # Calculate Y values for line

# Create the plot
plt.figure(figsize=(8, 6))  # Customize figure size if needed
plt.scatter(x, y, s=20, c="blue", alpha=0.7, label="Data Points")  # Plot data points with size, color, and label
plt.plot(x_line, y_line, color="red", linewidth=2, label="Regression Line")  # Plot regression line with color and linewidth

# Add labels and title
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Scatter Plot with Regression Line")

# Show the plot
plt.legend()
plt.grid(True)  # Optional grid lines for reference
plt.show()
```

##### 解释：

1.  *导入库*：我们导入 `matplotlib.pyplot` 用于绘图，导入 `numpy` 用于计算。
2.  *定义数据*：将 `x` 和 `y` 替换为您的实际数据列表或数组。
3.  *回归线参数*：使用 `np.polyfit(x, y, 1)` 计算数据的最佳拟合线的斜率和截距。
4.  *回归线点*：为直线生成一系列 X 值，并使用斜率和截距计算相应的 Y 值。
5.  *创建图表*：
    -   使用 `plt.figure` 设置图形大小。
    -   使用 `plt.scatter` 绘制数据点，可设置所需的大小、颜色和 alpha 透明度。
    -   使用 `plt.plot` 绘制回归线，可设置颜色和线宽。
6.  *自定义*：
    -   使用 `plt.xlabel`、`plt.ylabel` 和 `plt.title` 为坐标轴和标题添加标签。
    -   使用 `plt.legend()` 显示图例。
    -   可选地，使用 `plt.grid(True)` 启用网格线。
    -   根据需要自定义颜色、标记、线条样式和其他视觉元素。
7.  *显示图表*：使用 `plt.show()` 显示创建的带回归线的散点图。

此代码提供了一个生成带回归线的散点图的基本示例。您可以修改数据、计算和图表配置，以匹配您的具体数据和期望的可视化效果。

散点图非常适合可视化两个变量之间的关系。`Seaborn` 有一个 `regplot()` 函数，它不仅可以绘制数据点，还可以拟合一条回归线。

图 6.11 展示了运行清单 6.12 中代码所渲染的散点图。

![](img/594e550e178200545cb8e31ade2a3a07_190_0.png)

图 6.11. 使用 Matplotlib 绘制的散点图。

#### 使用 Seaborn 绘制相关矩阵热力图

热力图是表示数据矩阵的强大工具，颜色表示数值大小。一个常见的用例是可视化相关矩阵，这有助于理解不同变量之间的关系。可视化多个变量之间的相关性。为了生成本节的 Python 代码，向 Bard 提交了以下提示：

请生成一个热力图的 Python 代码，并附上代码解释。

Bard 生成了以下文本，要求提供更多信息：

> 当然！为了提供最相关的代码，您能告诉我更多关于您想在热力图中可视化的数据信息吗？了解数据类型（例如，数值矩阵、图像、地理数据）、期望的颜色映射以及任何特定的自定义设置，将有助于我生成最有用的代码。您分享的细节越多，我就能越好地根据您的需求定制代码。

清单 6.13 展示了 Bard 为使用 Matplotlib 渲染线条而生成的 `heatmap1.py` 文件内容。

清单 6.13: heatmap1.py

```
import numpy as np  # For numerical operations and array creation
import seaborn as sns  # For creating heatmaps
import matplotlib.pyplot as plt  # For displaying the heatmap
```

## 1. 创建示例数据（你将用实际数据替换此部分）
data = np.random.randint(low=1, high=100, size=(10, 10))  # 10x10的随机数矩阵

## 2. 使用Seaborn创建热力图
sns.heatmap(data,  # 要可视化的数据
            cmap="coolwarm",  # 颜色映射（可根据需要调整）
            annot=True,  # 在单元格中标注数值
            fmt=".1f",  # 标注的格式
            linewidths=0.5,  # 单元格边框的线宽
            cbar=True  # 显示颜色条
            )

## 3. 自定义并显示热力图
plt.title("示例热力图")  # 添加标题
plt.show()  # 显示热力图

##### 解释：

导入库：
    numpy：提供数值运算和数组操作的工具。
    seaborn：基于Matplotlib构建，提供高级函数来创建信息丰富的统计图形，包括热力图。
    matplotlib.pyplot：提供绘图和可视化的基础。

创建数据：
    在此示例中，我们使用np.random.randint创建了一个10x10的随机整数矩阵。请用你的实际数据替换它。

创建热力图：
    sns.heatmap(data, ...): 使用提供的数据生成热力图。
    关键参数：
        cmap：指定要使用的颜色映射。"coolwarm"是热力图的常用选择，但你可以探索其他选项（例如，"viridis"、"plasma"、"inferno"）。
        annot：如果为True，则在每个单元格内显示实际的数据值。
        fmt：当annot=True时，格式化标注。
        linewidths：调整分隔单元格的线条宽度。
        cbar：如果为True，则包含一个颜色条来解释颜色映射。

自定义和显示：
    plt.title(...): 为绘图添加标题。
    plt.show(): 渲染热力图以供查看。

记住：
用你的实际数据替换示例数据，以可视化你的特定信息。
探索不同的颜色映射、标注和格式化选项，以创建能有效传达你见解的热力图。

图6.12展示了通过运行清单6.13中的代码渲染的热力图。

![](img/594e550e178200545cb8e31ade2a3a07_192_0.png)

**图6.12.** 使用Matplotlib创建的热力图。

#### 使用SEABORN绘制直方图

直方图是可视化数据分布的强大工具。Seaborn的`histplot()`函数提供了一种简便的方法来生成直方图，并附带核密度估计等额外功能。为了生成本节的Python代码，向Bard提交了以下提示：

> 请生成一个直方图的Python代码及其解释。

清单6.14展示了Bard生成的`histogram1.py`文件内容，用于渲染直方图。

**清单6.14: histogram1.py**

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_histogram(data, column, bins=10):
    sns.histplot(data[column], bins=bins)
    plt.show()

##### 使用方法
data = sns.load_dataset("iris")
plot_histogram(data, "sepal_length")
```

清单6.14以两个`import`语句和渲染直方图的`plot_histogram()`函数开始。清单6.14的后半部分使用Seaborn内置数据集`iris`的内容初始化了Pandas DataFrame `data`，然后使用变量`data`调用了`plot_histogram()`。图6.13展示了通过运行清单6.14中的代码渲染的Iris数据集的直方图。

![](img/594e550e178200545cb8e31ade2a3a07_193_0.png)

**图6.13.** 使用Matplotlib创建的直方图。

#### 使用SEABORN绘制小提琴图

小提琴图提供了对数据分布更深入的理解。它们结合了箱线图和直方图的特征，显示了数据在不同值处的概率密度。为了生成本节的Python代码，向Bard提交了以下提示：

> 请生成一个小提琴图的Python代码及其解释。

结合箱线图和直方图的特点，提供对数据分布更丰富的描述。清单6.15展示了Bard生成的`violin_plots.py`文件内容，用于使用Seaborn渲染小提琴图。

**清单6.15: violin_plots.py**

```python
import matplotlib.pyplot as plt
import seaborn as sns

# 定义你的数据（替换为你自己的数据）
data = [
    # 列表的列表，每个子列表代表一个组的数据
    [3, 4, 5, 1, 2],
    [7, 8, 10, 9, 6],
    [12, 11, 13, 15, 14],
]

groups = ["组1", "组2", "组3"]  # 每个数据列表的组标签

# 创建小提琴图
sns.violinplot(x=groups, y=data, showmedians=True,
               inner="quart")  # 自定义选项

# 显示绘图
plt.show()
TypeError: Neither the `x` nor `y` variable appears to be numeric.
```

##### 解释：

1. *导入库*：我们导入`matplotlib.pyplot`作为`plt`用于基本绘图，导入`seaborn`以获得增强的小提琴图功能。
2. *定义数据*：用你的实际数据替换`data`。主列表中的每个子列表代表单个组的数据。确保所有子列表长度相同。
3. *组标签*：定义`groups`，其标签对应于`data`中的每个数据子列表。
4. *创建小提琴图*：
    - 使用`sns.violinplot(x=groups, y=data)`来指定X轴位置（组）和Y轴数据（子列表）。
    - 可选地，设置`showmedians=True`以在每个小提琴内显示中位数线。
    - 你可以使用各种关键字参数修改可视化，例如`inner="box"`在小提琴内显示箱线图，`linewidth`用于小提琴轮廓，`color`用于特定组的颜色。
5. *显示绘图*：使用`plt.show()`显示创建的小提琴图。

##### 进一步的自定义选项：

- 使用`violin_scale`和`box_aspect`调整小提琴和箱体的宽度。
- 使用`showmeans=True`和`draw_markers=True`添加四分位数和缺口。
- 使用`bw`修改小提琴形状的核密度平滑。
- 使用`stat_func`和`linewidth`添加组间的统计比较。
- 探索`seaborn`提供的不同颜色映射和样式。

请记住调整数据结构、组标签和自定义选项，以匹配你的特定数据和期望的小提琴图视觉外观。

我：你为小提琴图生成的Python代码包含以下错误：
TypeError: Neither the 'x' nor 'y' variable appears to be numeric. 你能修复这个错误吗？

清单6.16展示了Bard修正后的Python代码，用于显示小提琴图。

**清单6.16: violin_plots.py**

```python
import matplotlib.pyplot as plt
import seaborn as sns

# 定义你的数据（替换为你自己的数据）
data = [
    # 列表的列表，每个子列表代表一个组的数据
    [3, 4, 5, 1, 2],
    [7, 8, 10, 9, 6],
    [12, 11, 13, 15, 14],
]

groups = ["组1", "组2", "组3"]  # 每个数据列表的组标签

# 转置数据，使组成为列
data = list(zip(*data))  # 使用zip进行转置

# 创建小提琴图
sns.violinplot(data=data, showmedians=True, inner="quart")
# 自定义选项

# 设置x轴标签为组名
plt.xticks(ticks=range(len(groups)), labels=groups)

# 显示绘图
plt.show()
```

##### 更改解释：

转置数据：错误发生是因为`sns.violinplot()`期望列中的数据是数值型的，但你的数据是按行组织的。`zip(*data)`函数转置了数据，创建了预期的格式。

移除不必要的x参数：由于数据现在格式正确，你不需要在`sns.violinplot()`中使用`x=groups`参数。该函数会自动从列名推断x轴标签。

设置X轴标签：`plt.xticks()`行确保x轴标签设置为你期望的组名（`groups`）。

通过这些调整，代码现在应该能正确生成小提琴图。
图6.14展示了通过运行清单6.16中的代码渲染的小提琴图。

![](img/594e550e178200545cb8e31ade2a3a07_196_0.png)

### 总结

本章包含了由Bard生成的针对各种任务的基于Python的解决方案。你了解了各种类型的图表和图形，以及何时使用它们，还有每种图表和图形的优缺点。
你了解了使用一个流行的基于Python的开源库Matplotlib进行数据可视化，它可以渲染多种类型的图表和图形。
你还学习了如何渲染条形图、直方图、散点图和小提琴图。通过掌握这些技术，可以从数据中构建引人入胜的叙述，辅助决策制定和洞察生成。请记住，一个精心制作的可视化胜过千行原始数据。

## 索引

### A
- AI21, 130
- Anthropic, 130–131
- Apple GPT, 146

### B
- Bard, 137–138
- 替代方案, 144–146
- Matplotlib
    - 箱线图, 155–156
    - 等高线图, 162–164
    - 甜甜圈图, 158–160
    - 3D曲面图, 160–162
    - 折线图, 151–153
    - 饼图, 153–154
    - 堆叠条形图, 156–158
- 查询与响应, 138–144
- Seaborn
    - 条形图, 169–172
    - 热力图, 174–176
    - histplot()函数, 176–177
    - 极坐标图, 167–169
    - 散点图, 172–174
    - 流线图, 165–167
    - 小提琴图, 177–180
- Bokeh, 109–111

### C
- 图表与图形
    - 条形图, 148
    - 箱线图, 150
    - 热力图, 149
    - 直方图, 149
    - 折线图, 148–149
    - 帕累托图, 150
    - 饼图, 148
    - 雷达图, 150
    - 树状图, 151
    - 瀑布图, 151
- Claude 2, 131, 146
- Cohere, 129
- 命令行参数, 27–28
- 编译时检查, 9–10
- 对话式AI与生成式AI
    - 常见应用, 125
    - 数据需求, 126
    - 评估指标, 126
    - 主要目标, 125
    - 使用的技术, 126
    - 训练与交互, 126
- 反事实遗憾最小化 (CFR), 128
- 反事实价值与策略网络 (CVPN), 128

### D
- 数据可视化
    - Seaborn, 95–104 (另见 Seaborn)
    - 工具, 64
    - 类型, 65
- DeepMind, 127–128

### E
- `easy_install` 和 pip, 1
- 异常处理, 24–25

### F
- `Fraction()`函数, 13–14

### G
- Gemini
    - 移动设备上的Nano版本, 137
    - 优势, 136
    - Ultra与GPT-4对比, 136
    - 劣势, 137
- 生成对抗网络 (GANs), 124
- 生成式AI
    - 艺术与音乐创作, 124
    - 挑战, 124
    - 与对话式AI对比
        - 常见应用, 125
        - 数据需求, 126
        - 评估指标, 126
        - 主要目标, 125
        - 使用的技术, 126
        - 训练与交互, 126
    - 创作与分类, 124
    - 数据增强, 125
    - 多样化输出, 124
    - 药物发现, 125
    - 特性, 123–124
    - GANs, 124
    - Gemini, 126–127
    - 图像合成, 125
    - RNNs, 124
    - 风格迁移, 125
    - 文本生成, 125
    - 无监督学习, 124
    - VAEs, 124
- Google Colaboratory
    - 特性, 60
    - 启动 Tensorboard, 60
    - 上传 CSV 文件, 61
- 生长树CFR (GT-CFR), 128

### H
- 哈达玛积, 41
- `help()` 和 `dir()` 函数, 8–9
- Hugging Face
    - 库, 129
    - 模型中心, 130

### I
- 标识符, 4–5
- InflectionAI, 130
- IPython, 2

### L
- 线性回归, 50

### M
- Matplotlib, 65–66
    - 属性值, 67–68
    - Bard
        - 箱线图, 155–156
        - 等高线图, 162–164
        - 甜甜圈图, 158–160
        - 3D曲面图, 160–162
        - 折线图, 151–153
        - 饼图, 153–154
        - 堆叠条形图, 156–158
    - 棋盘格, 76–77
    - 颜色值, 68–69
    - 立方数, 69
    - 3D图表, 89
    - 虚线网格图案, 73–74
    - 点网格, 72–73
    - 热力图, 85–86
    - 直方图, 80–82
    - 水平线, 69–70
    - 加载图像, 75–76
    - NumPy
        - 绘制二次函数, 49
        - 绘制多个点, 48
    - 平行斜线, 71–72
    - 绘制条形图, 83–84
    - 绘制金融数据, 90–91
    - 绘制多条线, 79
    - 绘制饼图, 84–85
    - 随机数据点, 77–78
    - 保存为PNG文件, 86–87
    - 连接线段集, 78–79
    - 斜线, 70–71
    - `sqlite3`数据库, 图表与图形, 91–93
    - 样式, 66
    - 三角函数, 80
    - 两条线与图例, 74–75
- 均方误差 (MSE) 公式, 52
    - 误差类型, 52–53
    - 手动计算, 53–54
    - 非线性最小二乘法, 53
    - 逐次逼近, 55–60
- Microsoft CoPilot, 145
- 多变量分析, 50

### N
- 非线性数据集, 51–52
- 非线性最小二乘法, 53
- NumPy
    - 数组, 30–31
        - 追加元素, 32–33
        - 元素点积, 38–39
        - 与指数, 35
        - 数学运算, 35–36
        - 元素相乘, 33
        - 向量运算, 38
    - 最佳拟合线, 54–55
    - 特性, 30
    - 哈达玛积, 41
    - 向量长度, 40
    - 欧几里得平面中的线, 45–47
    - 列表
        - 元素加倍, 34
        - 与指数, 34
    - 循环, 31
    - Matplotlib
        - 绘制二次函数, 49
        - 绘制多个点, 48
    - 方法, 37
    - `np.mean()` 和 `np.std()` 方法, 42–43
    - `reshape()` 方法, 41–42
    - 截尾均值与加权均值, 44–45
    - 使用“-1”子范围
        - 与数组, 36–37
        - 与向量, 36

### O
- OpenAI, 128–129, 146

### P
- Pi, 144–145
- 基本数据类型
    - 日期相关函数, 22–24
    - 数字
        - `chr()`函数, 12
        - 数字格式化, 13
        - 其他进制, 11–12
        - `round()`函数, 12–13
    - 字符串
        - 连接, 15
        - `format()`方法, 17
        - `lower()` 和 `upper()` 方法, 16–17
        - 搜索与替换, 19–20
        - 切片与拼接, 17–19
        - `strip()`, `lstrip()`, 和 `rstrip()`, 20–21
        - 文本对齐, 22
        - `write()`函数, 21
- 提示工程
    - 挑战, 131
    - 补全, 132
    - 少样本提示, 132
    - 指令提示, 132–133
    - 单样本提示, 132
    - 表述不清的提示, 134–135
    - 提示模板, 134
    - 反向提示, 133
    - 系统提示与代理提示, 133–134
    - 类型, 131
    - 零样本提示, 132
- Python
    - 命令行参数, 27–28
    - 编译时检查, 9–10
    - 异常处理, 24–25
    - `Fraction()`函数, 13–14
    - 处理用户输入, 25–27
    - `help()` 和 `dir()` 函数, 8–9
    - 标识符, 4–5
    - 安装, 3
    - 启动Python, 3–4
    - 行、缩进与多行注释, 5
    - 模块, 7–8
    - NumPy
        - 数组, 30–31
        - 特性, 30
        - 循环, 31
    - `PATH`环境变量, 3
    - 基本数据类型
        - 日期相关函数, 22–24
        - 数字, 10–13
        - 字符串, 15–20
    - 引号与注释, 6–7
    - 运行时代码检查, 9–10
    - 工具
        - `easy_install` 和 `pip`, 1
        - IPython, 2
        - `virtualenv`, 2
    - Unicode, 14–15
    - UTF-8, 14

### Q
- 引号与注释, 6–7

### R
- 循环神经网络 (RNNs), 124
- 运行时代码检查, 9–10

### S
- Scikit-learn, 111–112
    - 数字数据集, 112–115
    - 鸢尾花数据集, 115–117
- Seaborn
    - Bard
        - 条形图, 169–172
        - 热力图, 174–176
        - histplot()函数, 176–177
        - 极坐标图, 167–169
        - 散点图, 172–174
        - 流线图, 165–167
        - 小提琴图, 177–180
    - 内置数据集, 97–98
    - Matplotlib的挑战, 95
    - 数据集名称, 96–97
    - 特性, 96
    - 热力图, 105–106
    - 鸢尾花数据集, 98
    - kdeplot()方法, 119–121
    - Matplotlib的局限性, 95
    - pair_plot()方法, 107–109
    - Pandas数据集, 104–105
    - 泰坦尼克号数据集, 99–104
- SweetViz, 87–88, 88–89

### U
- Unicode, 14–15
- UTF-8, 14

### V
- 变分自编码器 (VAEs), 124
- virtualenv, 2

### Y
- YouChat, 144