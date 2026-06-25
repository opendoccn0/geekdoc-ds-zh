# 数据科学基础 Python（Addison-Wesley 数据与分析系列）





![](img/86f551ae9cff57859ba8112f9079d7ba_0_0.png)


# 关于本电子书

ePUB是一种开放的、行业标准的电子书格式。然而，不同阅读设备和应用程序对ePUB及其众多功能的支持程度各不相同。请使用您的设备或应用程序设置来自定义显示效果。通常可以自定义的设置包括字体、字号、单栏或双栏、横屏或竖屏模式，以及可点击或轻触放大的图片。有关阅读设备或应用程序设置和功能的更多信息，请访问设备制造商的网站。

许多书名包含编程代码或配置示例。为了优化这些元素的显示效果，请以单栏、横屏模式查看电子书，并将字号调整到最小设置。除了以可重排文本格式呈现代码和配置外，我们还包含了模拟印刷书籍呈现效果的代码图片；因此，在可重排格式可能影响代码清单显示的地方，您会看到一个“点击此处查看代码图片”链接。点击该链接可查看与印刷品保真度一致的代码图片。要返回到之前查看的页面，请点击设备或应用程序上的返回按钮。



























# 主编

马克·陶布

**策划编辑**
马洛比卡·查克拉博蒂

**开发编辑**
马克·伦弗罗

**执行编辑**
桑德拉·施罗德

**高级项目编辑**
洛里·莱昂斯

**文字编辑**
基蒂·威尔逊

**制作经理**
阿斯维尼·库马尔/codeMantra

**索引编制**
蒂莫西·赖特

**校对**
阿比盖尔·曼海姆

**排版**
codeMantra

本书献给塔蒂亚娜、伊塔和梅普尔，它可能还在床底下。
































- 创建DataFrame
- 与DataFrame数据交互

- 访问数据

- `matplotlib`

- 常用机器学习库

- NLTK 示例文本


- 函数式编程简介

- 状态与函数的分组

- 排序





## 前言

Python 语言已经存在了很长时间，并扮演了多种角色。其最初的实现由 Guido van Rossum 于 1989 年开始，作为系统管理的工具，是 Bash 脚本和 C 程序的替代品。¹ 自 1991 年公开发布以来，它已经发展并应用于无数行业。这些行业包括从网络开发、电影、政府、科学到商业等各个领域。²

我最初接触 Python 是在电影行业工作时，我们用它来自动化跨部门和地点的数据管理。在过去的十年里，Python 已成为数据科学领域的主导工具。

这种主导地位的发展源于两个方面：Jupyter notebook 和强大的第三方库。2001 年，Fernando Perez 启动了 IPython 项目，这是一个受 Maple 和 Mathematica notebooks 启发的交互式 Python 环境。³ 到 2014 年，该项目中与 notebook 相关的部分被分离出来，成为 Jupyter 项目。这些 notebooks 在科学和统计工作环境中表现出色。与此发展并行的是，为 Python 开发了用于科学和统计计算的第三方库。由于应用如此广泛，Python 程序员可用的功能得到了极大的扩展。从打开网络套接字到处理自然语言文本，各种专用包应有尽有，其丰富程度远超初学者所需。

这个项目是 Noah Gift 的创意。⁴ 在他作为教育者的工作中，他发现数据科学专业的学生没有专门学习他们所需 Python 部分的资源。有许多通用的 Python 书籍和关于数据科学的书籍，但没有专门学习数据科学入门所需 Python 的资源。这正是我们试图在这里提供的。本书不会教授建立网页或执行系统管理所需的 Python。它也不旨在教你数据科学，而是教你学习数据科学所需的 Python。

我希望你会发现这本指南是你在增长数据科学知识道路上的好伙伴。

## 示例代码

本书示例中展示的大部分代码可以在 GitHub 上找到：https://github.com/kbehrman/foundational-python-for-data-science。

1. https://docs.python.org/3/faq/general.html#why-was-python-created-in-the-first-place
2. https://www.python.org/success-stories/
3. http://blog.fperez.org/2012/01/ipython-notebook-historical.html
4. https://noahgift.com

## 图片来源

| 图片 | 来源归属 |
| :--- | :--- |
| 封面 | Boris Znaev/Shutterstock |
| 封面 | Mark.G/Shutterstock |
| 图 1-01 | Colab 对话框截图 © 2021 Google |
| 图 1-02 | 重命名 Notebook 截图 © 2021 Google |
| 图 1-03 | Google Drive 截图 © 2021 Google |
| 图 1-04 | 编辑文本单元格截图 © 2021 Google |
| 图 1-05 | 格式化文本截图 © 2021 Google |
| 图 1-06 | 列表截图 © 2021 Google |
| 图 1-07 | 标题截图 © 2021 Google |
| 图 1-08 | 目录截图 © 2021 Google |
| 图 1-09 | 隐藏单元格截图 © 2021 Google |
| 图 1-10 | LaTeX 示例截图 © 2021 Google |
| 图 1-11 | 文件截图 © 2021 Google |
| 图 1-12 | 上传文件截图 © 2021 Google |
| 图 1-13 | 挂载 Google Drive 截图 © 2021 Google |
| 图 1-14 | 代码片段截图 © 2021 Google |

## 注册您的书籍

在 InformIT 网站上注册您的 *Foundational Python for Data Science* 副本，以便在更新和/或更正发布时方便地获取。要开始注册过程，请访问 [informit.com/register](http://informit.com/register) 并登录或创建一个帐户。输入产品 ISBN **9780136624356** 并点击提交。在“已注册产品”选项卡上查找此产品旁边的“访问额外内容”链接，并按照该链接访问任何可用的额外材料。如果您希望收到有关新版本和更新的独家优惠通知，请勾选框以接收我们的电子邮件。

## 致谢

本书的想法最初来自 Noah Gift。正是他真正认识到需要为数据科学专业的学生提供专门的 Python 入门介绍。谢谢你，Noah。还要感谢 Colin Erdman，他作为技术编辑，对细节的关注令人感激和需要。我还要感谢 Pearson 团队，包括 Malobika Chakraborty，她指导我完成了整个过程；Mark Renfrow，他加入并帮助完成了项目；以及 Laura Lewin，她帮助启动了项目。

## 关于作者

**Kennedy Behrman** 是一位资深软件工程师。他最初使用 Python 来管理视觉特效行业的数字资产，并从此广泛使用它。他撰写了多本关于 Python 教育的书籍和培训项目。他目前在 Envestnet 担任高级数据工程师。

# 第一部分

## 在 Notebook 环境中学习 Python

## 1
## Notebook 简介

> > 所有动物一律平等，但有些动物比其他动物更平等。
>
> — 乔治·奥威尔

## 本章内容
- 运行 Python 语句
- Jupyter notebook 简介
- Google Colab 托管 notebook 简介
- 文本和代码单元格
- 将文件上传到 Colab 环境
- 使用系统别名运行 shell 命令
- 魔术函数

本章介绍 Google Colab 的 Jupyter notebook 环境，这是初学者开始科学 Python 开发的绝佳方式。本章首先介绍运行 Python 代码的传统方式。

## 运行 Python 语句

历史上，Python 要么在交互式 Python shell 中调用，要么通过向解释器提供文本来调用。如果您的系统上安装了 Python，您可以通过在命令行：

点击此处查看代码图片

```
python
Python 3.9.1 (default, Mar  7 2021, 09:53:19)
[Clang 12.0.0 (clang-1200.0.32.29)] on darwin
Type "help", "copyright", "credits" or "license" for more
information.
```

> **注意**
> 对于本书中的代码，我们使用**粗体文本**表示用户输入（你将要输入的代码），而 `非粗体文本` 表示产生的任何输出。

然后你可以输入 Python 语句并按 Enter 键运行它们：

```
print("Hello")
Hello
```

如图所示，你会看到每条语句的结果直接显示在该语句所在行的下方。

当 Python 命令存储在扩展名为 .py 的文本文件中时，你可以通过在命令行输入 `python` 后跟文件名来运行它们。例如，如果你有一个名为 hello.py 的文件，其中包含语句 `print("Hello")`，你可以按如下方式在命令行调用此文件，并在下一行看到其输出：

```
python hello.py
Hello
```

对于传统的 Python 软件项目，交互式 shell 作为弄清语法或进行简单实验的场所是足够的。基于文件的代码才是进行真正开发和编写软件的地方。这些文件可以分发到任何需要运行代码的环境。对于科学计算，这两种解决方案都不理想。科学家们希望既能与数据进行交互，又能以基于文档的格式进行持久化和共享。基于 Notebook 的开发应运而生，填补了这一空白。

## Jupyter Notebooks

IPython 项目是 Python 交互式 shell 的一个功能更丰富的版本。Jupyter 项目源于 IPython 项目。Jupyter notebooks 结合了 Python shell 的交互性和基于文档格式的持久性。一个 notebook 是一个可执行文档，它将可执行代码与格式化文本结合在一起。一个 notebook 由 *单元格* 组成，这些单元格包含代码或文本。当一个代码单元格被执行时，任何输出都会直接显示在该单元格下方。代码单元格执行的任何状态更改都会被后续执行的任何单元格共享。这意味着你可以逐个单元格地构建代码，而无需在做出更改时重新运行整个文档。这在你探索和试验数据时尤其有用。

Jupyter notebooks 已被广泛用于数据科学工作。你可以从你的本地机器或从 AWS、Kaggle、Databricks 或 Google 等提供的托管服务运行这些 notebooks。

## Google Colab

Colab（Colaboratory 的简称）是 Google 的托管 notebook 服务。使用 Colab 是开始学习 Python 的一种好方法，因为你无需安装任何东西或处理库依赖或环境管理。本书的所有示例都使用 Colab notebooks。要使用 Colab，你必须登录 Google 帐户并访问 [https://colab.research.google.com](https://colab.research.google.com)（参见图 1.1）。从这里你可以创建新的 notebooks 或打开现有的 notebooks。现有的 notebooks 可以包括 Google 提供的示例、你之前创建的 notebooks 或你复制到 Google Drive 的 notebooks。

![](img/86f551ae9cff57859ba8112f9079d7ba_30_0.png)

图 1.1 初始 Google Colab 对话框

当你选择创建一个新的 notebook 时，它会在一个新的浏览器标签页中打开。你创建的第一个 notebook 具有默认标题 Untitled0.ipynb。要更改其名称，请双击标题并输入新名称（参见 [图 1.2](#)）。

![](img/86f551ae9cff57859ba8112f9079d7ba_31_0.png)

图 1.2 在 Google Colab 中重命名 Notebook

Colab 会自动将你的 notebooks 保存到你的 Google Drive，你可以通过访问 [Drive.Google.com](https://drive.google.com) 来访问它们。默认位置是一个名为 Colab Notebooks 的目录（参见 [图 1.3](#)）。

![](img/86f551ae9cff57859ba8112f9079d7ba_32_0.png)

图 1.3 Google Drive 中的 Colab Notebooks 文件夹

## Colab 文本单元格

一个新的 Google Colab notebook 有一个代码单元格。一个单元格可以是两种类型之一：文本或代码。你可以通过使用 notebook 界面左上角的 + Code 和 + Text 按钮来添加新的单元格。

文本单元格使用一种称为 Markdown 的语言进行格式化。（有关 Markdown 的更多信息，请参见 [https://colab.research.google.com/notebooks/markdown_guide.ipynb](https://colab.research.google.com/notebooks/markdown_guide.ipynb)。）要编辑一个单元格，请双击它，Markdown 将出现在右侧，其输出预览出现在左侧（参见 [图 1.4](#figure-1-4)）。

![](img/86f551ae9cff57859ba8112f9079d7ba_33_0.png)

图 1.4 在 Google Colab Notebook 中编辑文本单元格

如图 1.5 所示，你可以修改 notebook 中的文本，使其变为粗体、斜体、删除线和等宽字体。

![](img/86f551ae9cff57859ba8112f9079d7ba_33_1.png)

图 1.5 在 Google Colab Notebook 中格式化文本

如图 1.6 所示，你可以通过在项目前加上数字来创建编号列表，也可以通过在项目前加上星号来创建项目符号列表。

![](img/86f551ae9cff57859ba8112f9079d7ba_34_0.png)

图 1.6 在 Google Colab Notebook 中创建列表

如图 1.7 所示，你可以通过在文本前加上井号来创建标题。单个井号创建顶级标题，两个井号创建一级标题，依此类推。

![](img/86f551ae9cff57859ba8112f9079d7ba_34_1.png)

图 1.7 在 Google Colab Notebook 中创建标题

位于单元格顶部的标题决定了该单元格在文档中的层次结构。你可以通过打开目录来查看此层次结构，方法是点击 notebook 界面左上角的菜单按钮，如 [图 1.8](#) 所示。

![](img/86f551ae9cff57859ba8112f9079d7ba_35_0.png)

图 1.8 Google Colab Notebook 中的目录

你可以通过点击显示的标题来使用目录导航文档。具有子单元格的标题单元格在标题文本旁边有一个三角形。你可以点击此三角形来隐藏或查看子单元格（参见 [图 1.9](#)）。

![](img/86f551ae9cff57859ba8112f9079d7ba_36_0.png)

图 1.9 在 Google Colab Notebook 中隐藏单元格

## LaTeX

LaTeX 语言（参见 [https://www.latex-project.org/about/](https://www.latex-project.org/about/)）旨在准备技术文档，在呈现数学文本方面表现出色。LaTeX 使用基于代码的方法，旨在让你专注于内容而非布局。你可以通过将 LaTeX 代码用美元符号括起来，将其插入 Colab notebook 文本单元格。[图 1.10](Figure 1.10) 显示了嵌入在 Colab notebook 文本单元格中的 LaTeX 文档示例。

![](img/86f551ae9cff57859ba8112f9079d7ba_37_0.png)

图 1.10 嵌入在 Google Colab Notebook 中的 LaTeX

## Colab 代码单元格

在 Google Colab notebooks 中，你使用代码单元格来编写和执行 Python 代码。要执行一条 Python 语句，请将其输入到代码单元格中，然后点击单元格左侧的播放按钮或按 Shift+Enter。按 Shift+Enter 会将你带到下一个单元格，如果没有后续单元格，则会创建一个新单元格。你执行的代码的任何输出都会显示在单元格下方，如下例所示：

```
print("Hello")
hello
```

本书的后续章节仅使用代码单元格进行 Colab notebooks。

## Colab 文件

要查看 Colab 中可用的文件和文件夹，请点击界面左侧的文件按钮（参见 [图 1.11](#)）。默认情况下，你可以访问 Google 提供的 sample_data 文件夹。

![](img/86f551ae9cff57859ba8112f9079d7ba_38_0.png)

图 1.11 在 Google Colab 中查看文件

你也可以点击上传按钮将文件上传到会话（参见 [图 1.12](#)）。

![](img/86f551ae9cff57859ba8112f9079d7ba_39_0.png)

图 1.12 在 Google Colab 中上传文件

你上传的文件仅在当前文档会话中可用。如果你稍后返回同一文档，则需要再次上传它们。Colab 中所有可用文件的路径根目录为 /content/，因此如果你上传一个名为 heights.over.time.csv 的文件，其路径为 /content/heights.over.time.csv。

你可以通过点击挂载云端硬盘按钮来挂载你的 Google Drive（参见 [图 1.13](#Figure%201.13)）。你的云端硬盘内容的根路径为 /content/drive。

## 管理 Colab 文档

默认情况下，笔记本会保存到你的 Google 云端硬盘。在“文件”菜单中，你可以看到保存笔记本的其他选项。你可以将它们保存到 GitHub，可以是代码片段（gists）或受跟踪的文件。你也可以下载它们，格式可以是 Jupyter 笔记本格式（扩展名为 `.ipynb`）或 Python 文件（扩展名为 `.py`）。你还可以通过点击笔记本界面右上角的“共享”按钮来共享笔记本。

## Colab 代码片段

Colab 左侧导航栏中的“代码片段”部分允许你搜索和选择代码片段（参见图 1.14）。你可以通过点击“插入”按钮来插入选定的片段。使用代码片段是了解 Colab 中可实现功能示例的好方法，包括制作交互式表单、下载数据以及使用各种可视化选项。

图 1.14 在 Google Colab 中使用代码片段

## 现有集合

你可以使用 Google Colab 笔记本来解释和演示技术、概念和工作流程。数据科学工作成果在许多网络上可用的笔记本集合中共享。Kaggle（参见 [https://www.kaggle.com/code](https://www.kaggle.com/code)）有大量共享的笔记本，Google Seedbank（参见 [https://research.google.com/seedbank/](https://research.google.com/seedbank/)）也是如此。

## 系统别名

你可以通过在命令前加上感叹号，在 Colab 笔记本代码单元格中运行 shell 命令。例如，以下示例打印当前工作目录：

```
!pwd
/content
```

你可以将任何 shell 命令的输出捕获到一个 Python 变量中，如下所示，并在后续代码中使用它：

```
var = !ls sample_data
print(var)
```

> **注意**
> 现在不用担心变量。你将在第 2 章“Python 基础”中学习它们。

## 魔法函数

魔法函数是改变代码单元格运行方式的函数。例如，你可以使用魔法函数 `%timeit()` 来计时一条 Python 语句，如下所示：

```
import time
%timeit(time.sleep(1))
```

另一个例子是，你可以使用魔法函数 `%%html` 让一个单元格运行 HTML 代码：

```
%%html
<marquee style='width: 30%; color: blue;'><b>Whee!</b></marquee>
```

> **注意**
> 你可以在 Jupyter 文档中的 Cell Magics 示例笔记本中找到更多关于魔法函数的信息，地址为 [https://nbviewer.jupyter.org/github/ipython/ipython/blob/1.x/examples/notebooks/Cell%20Magics.ipynb](https://nbviewer.jupyter.org/github/ipython/ipython/blob/1.x/examples/notebooks/Cell%20Magics.ipynb)。

## 总结

Jupyter 笔记本是将格式化文本与可执行代码结合在一起的文档。它们已成为科学工作中非常流行的格式，网络上有很多可用的示例。Google Colab 提供托管笔记本，并包含许多数据科学中常用的流行库。一个笔记本由文本单元格（使用 Markdown 格式化）和代码单元格（可以执行 Python 代码）组成。接下来的章节将展示许多 Colab 笔记本的示例。

## 问题

1.  Google Colab 中托管的是哪种类型的笔记本？
2.  Google Colab 中有哪些可用的单元格类型？
3.  如何在 Colab 中挂载你的 Google 云端硬盘？
4.  Google Colab 代码单元格中运行的是什么语言？

# 2 Python 基础

> 所有模型都是错的，但有些是有用的。
>
> George E.P. Box

## 本章内容

- Python 内置类型
- 语句简介
- 表达式语句
- 断言语句
- 赋值语句和变量
- 导入语句
- 打印
- 基本数学运算
- 点表示法

本章介绍了一些可用于创建 Python 程序的基本构建块。它介绍了基本的内置数据类型，如整数和字符串。它还介绍了可用于指导计算机操作的各种简单语句。本章涵盖了将值赋给变量的语句，以及确保代码按预期求值的语句。它还讨论了如何导入模块以扩展代码中可用的功能。在本章结束时，你将拥有足够的知识来编写一个对存储值执行简单数学运算的程序。

## Python 中的基本类型

生物学家发现将生物组织成从域和界到属和种的层次结构很有用。在这个层次结构中越往下，共享一个群体的生命形式就越相似。在数据科学中也存在类似的层次结构。

*解析器*是一个程序，它将你的代码作为输入，并将其翻译成计算机的指令。Python 解析器将你的代码分解成标记（tokens），这些标记在 Python 语言中具有特定的含义。根据共享的行为和属性对这些标记进行分组是很有用的，就像生物学家对自然界中的生物所做的那样。Python 中的这些组被称为*集合*和*类型*。有些类型是语言本身内置的，有些类型是由语言核心之外的开发者定义的。从高层次来看，Python 文档（参见 [https://docs.python.org/3/library/stdtypes.html](https://docs.python.org/3/library/stdtypes.html)）将主要的内置类型定义为数值类型、序列（参见第 3 章“序列”）、映射（参见第 4 章“其他数据结构”）、类（参见第 14 章“面向对象编程”）、实例（参见第 14 章）和异常。从低层次来看，最基本的内置类型如下：

- **数值类型：** 布尔值、整数、浮点数和虚数
- **序列：** 字符串和二进制字符串

最简单的，整数（或 ints）在代码中表示为普通数字。浮点数（称为 floats）表示为一组包含点分隔符的数字。你可以使用 `type` 函数来查看整数和浮点数的类型：

```
type(13)
int

type(4.1)
float
```

如果你想让一个数字是浮点数，你必须确保它有一个点和一个右边的数字，即使那个数字是零：

```
type(1.0)
float
```

布尔值由两个常量 `True` 和 `False` 表示，它们都求值为类型 `bool`，在底层，它是 `int` 的一种特殊形式：

```
type(True)
bool
```

```
type(False)
bool
```

字符串是用引号括起来的字符。你可以使用字符串来表示各种文本，用途广泛。以下是一个例子：

```
type("Hello")
str
```

> **注意**
> 你将在第 4 章中了解更多关于字符串和二进制字符串的知识。

一个特殊的类型 `NoneType` 只有一个值 `None`。它用于表示没有值的东西：

```
type(None)
NoneType
```

## 高级语言与低级语言

编写软件，本质上就是给计算机指令。诀窍在于将人类可理解形式的动作翻译成计算机可以理解的指令。当今的编程语言范围从非常接近计算机理解逻辑的方式到更接近人类语言的方式。更接近计算机指令的语言被称为*低级语言*。机器码和汇编语言是低级语言的例子。使用这些语言，你可以对计算机处理器的具体操作进行终极控制，但用它们编写代码既乏味又耗时。

高级语言将指令组抽象成功能更大的块。这个范围内的不同语言具有独特的优势。例如，处于高级语言低端的 C 语言，使你能够直接管理程序的内存使用，并编写嵌入式系统所需的高度优化的软件。相比之下，Python 处于高级语言的高端。它不允许你直接指定使用多少内存来保存数据或在完成后释放该内存。Python 的语法更接近人类语言中定义的逻辑，通常比低级语言更容易理解和编写。将人类语言中的动作翻译成 Python 通常是一个快速且直观的过程。

## 语句

Python 程序由语句构成。每条语句都可以看作是计算机应该执行的一个动作。如果你把软件程序看作类似于食谱中的一道菜，那么语句就是一条指令，比如“将蛋黄搅拌至变白”或“烘烤 15 分钟”。

最简单的，Python 语句是一行代码，行尾表示语句的结束。一个简单的语句可以调用单个函数，例如这个表达式语句：

```
print("hello")
```

语句也可以更复杂，比如这个语句，它评估条件并根据评估结果给变量赋值：

```
x, y = 5, 6
bar = x**2 if (x < y) and (y or z) else x//2
```

Python 允许简单和复杂的语句。简单的 Python

## 多语句

虽然使用单条语句足以定义一个程序，但大多数有用的程序都由多条语句组成。一条语句的结果可以被后续语句使用，通过组合操作来构建功能。例如，你可以使用以下语句将整数除法的结果赋值给一个变量，使用该结果计算另一个变量的值，然后在第三条语句中将这两个变量作为输入传递给 `print` 语句：

```python
x = 23//3
y = x**2
print(f"x is {x}, y is {y}")
x is 7, y is 49
```

## 表达式语句

Python 表达式是一段计算后会产生一个值（或 `None`）的代码。这个值可以是数学表达式、函数或方法调用等。表达式语句就是仅包含一个表达式，但不捕获其输出以供进一步使用的语句。表达式语句通常仅在交互式环境（如 IPython shell）中有用。在此类环境中，表达式运行后，其结果会显示给用户。这意味着，如果你在 shell 中想知道一个函数返回什么，或者 12344 除以 12 是多少，你可以直接看到输出，而无需编写显示它的代码。你也可以使用表达式语句来查看变量的值（如下例所示），或者只是回显任何类型的显示值。以下是一些简单的表达式语句及其各自的输出：

```python
23 * 42
966

"Hello"
'Hello'

import os
os.getcwd()
'/content'
```

你将在本书中看到许多用于演示 Python 功能的表达式语句。在每种情况下，你都会先看到表达式，其结果在下一行。

## 断言语句

断言语句接受一个表达式作为参数，并确保其计算结果为 `True`。返回 `False`、`None`、零、空容器和空字符串的表达式计算结果为 `False`；所有其他值计算结果为 `True`。（容器在第 3 章“序列”和第 4 章“其他数据结构”中讨论。）如果表达式计算结果为 `False`，断言语句会抛出一个错误，如下例所示：

```python
assert(False)
---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
<ipython-input-5-8808c4021c9c> in <module>()
----> 1 assert(False)
```

否则，断言语句会调用该表达式并继续执行下一条语句，如下例所示：

```python
assert(True)
```

你可以在调试时使用断言语句，以确保你假设为真的某些条件确实如此。不过，这些语句确实会影响性能，因此如果你在开发时大量使用它们，可能需要在生产环境中运行代码时禁用它们。如果你从命令行运行代码，可以添加 `-o`（优化）标志来禁用它们：

```bash
python -o my_script.py
```

## 赋值语句

变量是指向某个数据的名称。重要的是要理解，在赋值语句中，变量指向数据，而不是数据本身。同一个变量可以指向不同的项——甚至是不同类型的项。此外，你可以更改变量指向的数据，而不更改变量本身。与本章前面的示例一样，变量使用赋值运算符（单个等号）赋值。变量名出现在运算符左侧，值出现在右侧。以下示例展示了如何将值 12 赋给变量 x，将文本 'Hello' 赋给变量 y：

```python
x = 12
y = 'Hello'
```

一旦变量被赋值，你就可以在需要值的地方使用变量名。因此，你可以使用 x 变量进行数学运算，或者使用 y 变量构建更大的文本，如下例所示：

```python
answer = x - 3
print(f"{y} Jeff, the answer is {answer}")
Hello Jeff, the answer is 9
```

你可以看到，x 和 y 的值被用在了插入变量的地方。你可以在一条语句中为多个变量赋多个值，方法是用逗号分隔变量名和值：

```python
x, y, z = 1, 'a', 3.0
```

这里 x 被赋值为 1，y 被赋值为 'a'，z 被赋值为 3.0。

最佳实践是给你的变量起有意义的名称，以帮助解释其用途。例如，使用 x 表示图表 x 轴上的值是可以的，但使用 x 来存储客户的名字会令人困惑；first_name 作为客户名字的变量名会清晰得多。

## Pass 语句

Pass 语句是占位符。它们本身不执行任何操作，但当代码需要一条语句才能在语法上正确时，可以使用 pass 语句。Pass 语句由关键字 `pass` 组成，没有其他内容。Pass 语句通常用于在规划代码设计时（即只放入名称而没有功能）为函数和类创建桩代码。你将在第 6 章“函数”中了解更多关于函数的内容，在第 14 章中了解更多关于类的内容。

## Delete 语句

Delete 语句从运行中的程序中删除某些内容。它由 `del` 关键字后跟要删除的项（放在括号中）组成。一旦项被删除，除非重新定义，否则无法再次引用。以下示例展示了将一个值赋给变量，然后将其删除：

```python
polly = 'parrot'
del(polly)
print(polly)
----------------------------------------
NameError                Traceback (most recent call last)
<ipython-input-6-c0525896ade9> in <module>()
      1 polly = 'parrot'
      2 del(polly)
----> 3 print(polly)

NameError: name 'polly' is not defined
```

在此示例中，当你尝试使用 `print` 函数访问该变量时，会引发错误。

> **注意**
> Python 有自己的垃圾回收系统，通常你不需要删除对象来释放内存，但有时你可能仍然希望删除它们。

## Return 语句

Return 语句定义函数的返回值。你将在第 6 章中了解如何编写函数，包括使用 return 语句。

## Yield 语句

Yield 语句用于编写生成器函数，生成器函数提供了一种优化性能和内存使用的强大方式。我们将在第 13 章“函数式编程”中介绍生成器。

## Raise 语句

到目前为止，本章中的一些示例演示了会导致错误的代码。在程序运行期间发生的此类错误（与阻止程序运行的语法错误相对）称为*异常*。异常会中断程序的正常执行，除非被处理，否则会导致程序退出。Raise 语句既用于重新引发已捕获的异常，也用于引发内置异常或你为程序专门设计的异常。Python 有许多内置异常，涵盖许多不同的用例（参见 https://docs.python.org/3/library/exceptions.html#bltin-exceptions）。如果你想引发其中一个内置异常，可以使用 raise 语句，它由 `raise` 关键字后跟异常组成。例如，`NotImplementedError` 是类层次结构中用于指示子类应实现某个方法的错误（参见第 14 章）。以下示例使用 `raise` 语句引发此错误：

```python
raise NotImplementedError
------------------------------------------------------------
NotImplementedError          Traceback (most recent call last)
<ipython-input-1-91639a24e592> in <module>()
----> 1 raise NotImplementedError
```

## Break 语句

你使用 break 语句在循环的正常循环条件满足之前结束循环。

已满足。循环和中断语句在[第5章](Chapter 5)中介绍。

## Continue 语句

使用 continue 语句可以跳过循环的单次迭代。这些语句也在[第5章](Chapter 5)中介绍。

## Import 语句

编写软件最强大的功能之一是能够在不同上下文中重用代码片段。Python 代码可以保存在文件中（扩展名为 .py）；如果这些文件是为重用而设计的，则称为*模块*。当你运行 Python 时，无论是交互式会话还是独立程序，某些功能作为核心语言功能可用，这意味着你可以直接使用它们，无需额外设置。安装 Python 时，这些核心功能会随之安装，Python 标准库也会一同安装。该库是一系列模块，你可以将它们引入 Python 会话以扩展功能。要在代码中访问其中一个模块，你需要使用 import 语句，该语句由关键字 `import` 和要导入的模块名称组成。以下示例展示了如何导入用于与操作系统交互的 `os` 模块：

```
import os
```

一旦导入 `os`，你就可以像使用内置功能一样使用该模块的功能。`os` 模块有一个 `listdir` 函数，用于列出当前目录的内容：

```
os.listdir()
['.config', 'sample_data']
```

当模块或模块组为更广泛的分发而准备时，它们被称为*包*。Python 的一个吸引人的方面，尤其是在数据科学领域，是庞大的第三方包生态系统。这些包可以是你或你的组织本地的，但大多数公共包托管在 Python 包索引 [pypi.org](pypi.org) 中。要使用其中一个包，你必须先安装它，通常使用 Python 的标准包管理器 `pip`。例如，要为你本地使用安装著名的、非常有用的 Pandas 库，你需要在命令行运行以下命令：

```
pip install pandas
```

然后将其导入代码：

```
import pandas
```

你也可以在导入时为模块指定别名。例如，将 Pandas 导入为 `pd` 是一种常见约定：

```
import pandas as pd
```

然后你可以使用别名而不是模块名称来引用模块，如本例所示：

```
pd.read_excel('/some_excel_file.xls')
```

你还可以使用 `from` 关键字与 `import` 一起导入模块的特定部分：

```
from os import path
path
<module 'posixpath' from '/usr/lib/python3.6/posixpath.py'>
```

此示例从模块 `os` 导入子模块 path。你现在可以在程序中使用 `path`，就像它是由你自己的代码定义的一样。

## Future 语句

Future 语句允许你使用某些属于未来版本的模块。本书不介绍它们，因为它们在数据科学中很少使用。

## Global 语句

程序中的*作用域*指的是共享名称和值定义的环境。之前你看到，当你在赋值语句中定义一个变量时，该变量会保留其名称和值供后续语句使用。这些语句被称为共享*作用域*。当你开始编写函数（在[第6章](https://example.com)）和类（在[第14章](https://example.com)）时，你会遇到不共享的作用域。使用 global 语句是在作用域之间共享变量的一种方式。（你将在[第13章](https://example.com)中了解更多关于 global 语句的内容。）

## Nonlocal 语句

使用 nonlocal 语句是在作用域之间共享变量的另一种方式。全局变量在整个模块中共享，而 nonlocal 语句则限定在当前作用域内。Nonlocal 语句仅在多个嵌套作用域中有价值，在非常特殊的情况之外你不需要它们，因此本书不介绍它们。

## Print 语句

当你在交互式环境中工作时，例如 Python shell、IPython，或者扩展来说，Colab 笔记本，你可以使用表达式语句来查看任何 Python 表达式的值。（*表达式*是计算出一个值的代码片段。）在某些情况下，你可能需要以其他方式输出文本，例如在命令行或云函数中运行程序时。在这种情况下显示输出的最基本方式是使用 print 语句。默认情况下，`print` 函数将文本输出到标准输出流。你可以传递任何内置类型或大多数其他对象作为要打印的参数。考虑以下示例：

```
print(1)
1

print('a')
a
```

你也可以传递多个参数，它们会打印在同一行：

```
print(1, 'b')
1 b
```

你可以使用可选参数来定义提供多个参数时项目之间的分隔符：

```
print(1, 'b', sep='->')
1->b
```

你甚至可以打印 `print` 函数本身：

```
print(print)
<built-in function print>
```

## 执行基本数学运算

你可以将 Python 用作计算器。基本数学运算内置于核心功能中。你可以在交互式 shell 中进行数学运算，也可以在程序中使用计算结果。以下是 Python 中加法、减法、乘法、除法和幂运算的示例：

```
2 + 3
5

5 - 6
-1

3*4
12

9/3
3.0

2**3
8
```

请注意，即使使用整数，除法也会返回浮点数。如果你想将除法结果限制为整数，可以使用双斜杠，如本例所示：

```
5//2
```

另一个方便的运算符是取模，它返回除法的余数。要执行取模运算，使用百分号：

```
5%2
1
```

取模在确定一个数是否是另一个数的因子时很有用（此时结果为零）。本例使用 `is` 关键字测试取模结果是否为零：

```
14 % 7 is 0
True
```

我们将在第二部分“数据科学库”中介绍更多数学运算。

## 使用点表示法访问类和对象

在[第14章](Chapter 14)中，你将学习定义自己的类和对象。目前，你可以将对象视为功能与数据的捆绑。Python 中的大多数事物都有属性或方法附加其上。要访问对象的属性或方法（即附加到对象的函数），你需要使用点语法。要访问属性，只需在对象名称后使用点，后跟属性名称。

以下示例展示了如何访问整数的 `numerator` 属性：

```
a_number = 2
a_number.numerator
```

访问对象方法的方式类似，但后面需要加括号。以下示例使用同一整数的 `to_bytes()` 方法：

```
a_number.to_bytes(8, 'little')
b'\x02\x00\x00\x00\x00\x00\x00\x00'
```

## 总结

编程语言提供了一种将人类指令转换为计算机指令的方式。Python 使用不同类型的语句向计算机发出指令，每条语句描述一个动作。你可以将语句组合在一起创建软件。动作所操作的数据在 Python 中由多种类型表示，包括内置类型以及开发者和第三方定义的类型。这些类型具有各自的特征、属性，并且在许多情况下，还有可以使用点语法访问的方法。

## 问题

1.  使用 Python，`type(12)` 的输出是什么？
2.  使用 Python 时，使用 `assert(True)` 对其后的语句有什么影响？
3.  你将如何使用 Python 触发异常 `LastParamError`？
4.  你将如何使用 Python 打印字符串 `"Hello"`？
5.  你如何使用 Python 计算 2 的 3 次方？

## 3
## 序列

> 使用不充分数据所犯的错误，远少于完全不使用数据所犯的错误。
>
> —— 查尔斯·巴贝奇

## 本章内容

-   共享序列操作
-   列表和元组
-   字符串和字符串方法
-   范围

在第2章“Python基础”中，你学习了各种类型的集合。本章将介绍一组称为*序列*的内置类型。序列是一个有序的、有限的集合。你可以把序列想象成图书馆里的一个书架，书架上的每本书都有一个位置，如果你知道它的位置，就可以轻松地找到它。这些书是有序的，每本书（两端的书除外）前后都有其他书。你可以向书架上添加书，也可以移除书，书架也可能是空的。构成序列的内置类型包括列表、元组、字符串、二进制字符串和范围。本章将涵盖这些类型的共同特征和具体细节。

## 共享操作

序列家族共享相当多的功能。具体来说，有一些使用序列的方法适用于大多数成员。这些操作涉及序列具有有限长度、访问序列中的项目以及基于序列内容创建新序列。

### 测试成员资格

你可以使用 `in` 操作来测试一个项目是否是序列的成员。如果序列包含一个与被测试项目相等的项目，此操作返回 `True`，否则返回 `False`。以下是使用 `in` 与不同序列类型的示例：

[点击此处查看代码图片](http://example.com)

```
'first' in ['first', 'second', 'third']
True

23 in (23,)
True

'b' in 'cat'
False

b'a' in b'ieojjza'
True
```

你可以将关键字 `not` 与 `in` 结合使用，以检查某物是否不在序列中：

```
'b' not in 'cat'
True
```

你最有可能使用 `in` 和 `not in` 的两个地方是在交互式会话中探索数据，以及作为 `if` 语句的一部分（参见[第5章“执行控制”](http://example.com)）。

# 索引

因为序列是一个有序的项目系列，你可以通过使用其位置或*索引*来访问序列中的项目。索引从零开始，最大值比项目数量少一。例如，在一个包含八个项目序列中，第一个项目的索引为零，最后一个项目的索引为七。

要通过索引访问项目，你需要在索引数字周围使用方括号。以下示例定义了一个字符串，并使用其索引数字访问其第一个和最后一个子字符串：

[点击此处查看代码图片](http://example.com)

```
name = "Ignatius"
name[0]
'I'

name[4]
't'
```

你也可以使用负索引数字从序列末尾开始索引：

```
name[-1]
's'

name[-2]
'u'
```

### 切片

你可以使用索引来创建表示原始序列子序列的新序列。在方括号中，提供子序列的起始和结束索引数字，用冒号分隔，然后返回一个新序列：

[点击此处查看代码图片](http://example.com)

```
name = "Ignatius"
name[2:5]
'nat'
```

返回的子序列包含从第一个索引开始，直到但不包括结束索引的项目。如果你省略起始索引，子序列从父序列的开头开始；如果你省略结束索引，子序列将延伸到序列的末尾：

```
name[:5]
'Ignat'

name[4:]
'tius'
```

你可以使用负索引数字来创建从序列末尾开始的切片。此示例展示了如何获取字符串的最后三个字母：

```
name[-3:]
'ius'
```

如果你想让切片跳过项目，可以提供第三个参数来指示计步值。因此，如果你有一个整数列表序列，如前所述，你可以只使用起始和结束索引数字来创建切片：

[点击此处查看代码图片](http://example.com)

```
scores = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15,
16, 17, 18]
scores[3:15]
[3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
```

但你也可以指定步长，例如按三计数：

```
scores[3:15:3]
[3, 6, 9, 12]
```

要反向计数，你可以使用负步长：

```
scores[18:0:-4]
[18, 14, 10, 6, 2]
```

### 查询

你可以对序列执行共享操作以收集有关它们的信息。因为序列是有限的，它有一个长度，你可以使用 `len` 函数来找到它：

```
name = "Ignatius"
len(name)
8
```

你可以使用 `min` 和 `max` 函数分别找到最小和最大项目：

[点击此处查看代码图片](http://example.com)

```
scores = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
min(scores)
0
max(name)
'u'
```

这些方法假设序列的内容可以以一种暗示顺序的方式进行比较。对于允许混合项目类型的序列类型，如果内容无法比较，则会发生错误：

[点击此处查看代码图片](http://example.com)

```
max(['Free', 2, 'b'])
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-15-d8babe38f9d9> in <module>()
----> 1 max(['Free', 2, 'b'])
TypeError: '>' not supported between instances of 'int' and 'str'
```

你可以使用 `count` 方法来找出一个项目在序列中出现的次数：

```
name.count('a')
1
```

你可以使用 `index` 方法来获取序列中一个项目的索引：

```
name.index('s')
7
```

你可以使用 `index` 方法的结果来创建一个到某个项目（例如字符串中的一个字母）为止的切片：

[点击此处查看代码图片](http://example.com)

```
name[:name.index('u')]
'Ignati'
```

### 数学运算

你可以对相同类型的序列执行加法和乘法。当你这样做时，你是在对序列本身执行这些操作，而不是对其内容。因此，例如，将列表 [1] 加到列表 [2] 将产生列表 [1,2]，而不是 [3]。以下是使用加号 (+) 运算符从三个独立字符串创建新字符串的示例：

[点击此处查看代码图片](http://example.com)

```
"prefix" + "-" + "postfix"
'prefix-postfix'
```

乘法 (*) 运算符通过对整个序列执行多次加法来工作，而不是对其内容：

```
[0,2] * 4
[0, 2, 0, 2, 0, 2, 0, 2]
```

这是设置具有默认值的序列的一种有用方法。例如，假设你想在列表中跟踪固定数量参与者的分数。你可以通过使用乘法来初始化该列表，使其具有每个参与者的初始分数：

[点击此处查看代码图片](http://example.com)

```
num_participants = 10
scores = [0] * num_participants
scores
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

## 列表和元组

列表和元组是可以容纳任何类型对象的序列。它们的内容可以是混合类型，因此你可以在同一个列表中拥有字符串、整数、实例、浮点数以及其他任何东西。列表和元组中的项目用逗号分隔。列表中的项目包含在方括号中，元组中的项目包含在圆括号中。列表和元组的主要区别在于列表是可变的，而元组是不可变的。这意味着你可以更改列表的内容，但一旦元组被创建，它就不能被更改。如果你想更改元组的内容，你需要基于当前元组的内容创建一个新的元组。由于可变性的差异，列表比元组具有更多的功能——它们也使用更多的内存。

### 创建列表和元组

你可以使用列表构造函数 `list()` 或直接使用方括号语法来创建列表。例如，要创建一个具有初始值的列表，只需在方括号中提供值：

```
some_list = [1,2,3]
some_list
[1, 2, 3]
```

你可以使用元组构造函数 `tuple()` 或使用圆括号来创建元组。如果你想创建一个包含单个项目的元组，你必须在该项目后面加上一个逗号，否则Python会将圆括号解释为表示逻辑分组，而不是表示元组。你也可以通过在项目后放置一个逗号来创建不带圆括号的元组。[清单3.1](#)提供了元组创建的示例。

**清单3.1 创建元组**

```
tup = (1,2)
tup
(1, 2)
```

## 添加和移除列表项

你可以向列表中添加项目，也可以从列表中移除项目。为了理解其工作原理，可以将列表想象成一叠书。向列表中添加项目最有效的方法是使用 `append` 方法，它将一个项目添加到列表末尾，就像你可以轻松地将一本书放到书堆顶部一样。要向列表中的不同位置添加项目，可以使用 `insert` 方法，并将你希望放置新项目的索引号作为参数。这比使用 `append` 方法效率低，因为列表中的其他项目可能需要移动以腾出空间；然而，这通常只在非常大的列表中才会成为问题。清单 3.2 展示了追加和插入的示例。

### 清单 3.2 追加和插入列表项

```python
flavours = ['Chocolate', 'Vanilla']
flavours
['Chocolate', 'Vanilla']

flavours.append('SuperFudgeNutPretzelTwist')
flavours
['Chocolate', 'Vanilla', 'SuperFudgeNutPretzelTwist']

flavours.insert(0, "sourMash")
flavours
['sourMash', 'Chocolate', 'Vanilla', 'SuperFudgeNutPretzelTwist']
```

要从列表中移除一个项目，可以使用 `pop` 方法。不带参数时，此方法移除最后一个项目。通过使用可选的索引参数，你可以指定一个特定的项目。无论哪种情况，该项目都会从列表中移除并返回。

以下示例从列表中弹出最后一个项目，然后弹出索引为 0 的项目。你可以看到，当项目被弹出时，它们都被返回，然后从列表中消失了：

```python
flavours.pop()
'SuperFudgeNutPretzelTwist'

flavours.pop(0)
'sourMash'

flavours
['Chocolate', 'Vanilla']
```

要将一个列表的内容添加到另一个列表，可以使用 `extend` 方法：

```python
desserts = ['Cookies', 'Water Melon']
desserts
['Cookies', 'Water Melon']

desserts.extend(flavours)
desserts
['Cookies', 'Water Melon', 'Chocolate', 'Vanilla']
```

此方法会修改第一个列表，使其现在包含第二个列表的内容。

## 嵌套列表初始化

有一个棘手的错误会困扰 Python 初学者。它涉及列表的可变性与序列乘法的特性相结合。如果你想初始化一个包含四个子列表的列表，你可能会尝试像这样乘以一个列表中的单个列表：

```python
lists = [[]] * 4
lists
[[], [], [], []]
```

这看起来似乎成功了，直到你修改其中一个子列表：

```python
lists[-1].append(4)
lists
[[4], [4], [4], [4]]
```

所有的子列表都被修改了！这是因为乘法只初始化了一个列表并引用了四次。这些引用看起来是独立的，直到你尝试修改其中一个。解决这个问题的方法是使用列表推导式（在第 13 章“函数式编程”中进一步讨论）：

```python
lists = [[] for _ in range(4)]
lists[-1].append(4)
lists
[[], [], [], [4]]
```

## 解包

你可以从一行代码中将列表或元组的值分配给多个变量：

```python
a, b, c = (1, 3, 4)
a
1

b
3

c
4
```

或者，如果你想将多个值分配给一个变量，同时将单个值分配给其他变量，可以在将接收多个值的变量旁边使用 `*`。然后该变量将吸收所有未分配给其他变量的项目：

```python
*first, middle, last = ['horse', 'carrot', 'swan', 'burrito', 'fly']
first
['horse', 'carrot', 'swan']

last
'fly'

middle
'burrito'
```

## 列表排序

对于列表，你可以使用内置的 `sort` 和 `reverse` 方法来改变内容的顺序。与序列函数 `min` 和 `max` 类似，这些方法仅在内容可比较时才有效，如以下示例所示：

```python
name = "Ignatius"
letters = list(name)
letters
['I', 'g', 'n', 'a', 't', 'i', 'u', 's']

letters.sort()
letters
['I', 'a', 'g', 'i', 'n', 's', 't', 'u']

letters.reverse()
letters
['u', 't', 's', 'n', 'i', 'g', 'a', 'I']
```

## 字符串

字符串是字符的序列。在 Python 中，字符串默认是 Unicode，任何 Unicode 字符都可以成为字符串的一部分。字符串表示为用引号括起来的字符。单引号或双引号都可以，用它们创建的字符串是相等的：

```python
'Here is a string'
'Here is a string'

"Here is a string" == 'Here is a string'
True
```

如果你想在字符串中的单词或短语周围包含引号，你需要使用一种类型的引号——单引号或双引号——来括住该单词或短语，并使用另一种类型的引号来括住整个字符串。以下示例显示单词 *is* 用双引号括起来，整个字符串用单引号括起来：

```python
'Here "is" a string'
'Here "is" a string'
```

你可以用三组双引号括起多行字符串，如下例所示：

```python
a_very_large_phrase = """
Wikipedia is hosted by the Wikimedia Foundation,
a non-profit organization that also hosts a range of other
projects.
"""
```

使用 Python 字符串时，你可以使用特殊字符，每个特殊字符前都有一个反斜杠。特殊字符包括 `\t` 表示制表符，`\r` 表示回车符，`\n` 表示换行符。这些字符在打印时会被解释为特殊含义。虽然这些字符通常很有用，但如果你要表示 Windows 路径，它们可能会带来不便：

```python
windows_path = "c:\row\the\boat\now"
print(windows_path)
ow heoat
    ow
```

对于这种情况，你可以使用 Python 的原始字符串类型，它按字面意思解释所有字符。通过在字符串前加上 `r` 来表示原始字符串类型：

```python
windows_path = r"c:\row\the\boat\now"
print(windows_path)
c:\row\the\boat\now
```

如清单 3.3 所示，有许多字符串辅助函数可以帮助你处理不同的大小写。

### 清单 3.3 字符串辅助函数

```python
captain = "Patrick Tayluer"
captain
'Patrick Tayluer'

captain.capitalize()
'Patrick tayluer'

captain.lower()
'patrick tayluer'

captain.upper()
'PATRICK TAYLUER'

captain.swapcase()
'pATRICK tAYLUER'

captain = 'patrick tayluer'
captain.title()
'Patrick Tayluer'
```

Python 3.6 引入了格式化字符串，或称 f-字符串。你可以通过使用替换字段在运行时将值插入 f-字符串中，替换字段由花括号分隔。你可以将任何表达式（包括变量）插入替换字段中。f-字符串以 `F` 或 `f` 为前缀，如下例所示：

```python
strings_count = 5
frets_count = 24
f"Noam Pikelny's banjo has {strings_count} strings and {frets_count} frets"
'Noam Pikelny's banjo has 5 strings and 24 frets'
```

此示例展示了如何将数学表达式插入替换字段：

```python
a = 12
b = 32
f"{a} times {b} equals {a*b}"
'12 times 32 equals 384'
```

此示例展示了如何将列表中的项目插入替换字段：

[点击此处查看代码图片](Click here to view code image)

```
players = ["Tony Trischka", "Bill Evans", "Alan Munde"]
f"Performances will be held by {players[1]}, {players[0]}, and {players[2]}"
'Performances will be held by Bill Evans, Tony Trischka, and Alan Munde'
```

## 范围

使用范围对象是表示一系列按值排序的数字的高效方式。它们主要用于指定循环应运行的次数。[第5章](Chapter 5)介绍了循环。范围对象可以接受起始值（可选）、结束值和步长（可选）参数。与切片非常相似，起始值包含在范围内，而结束值不包含。同样与切片类似，你可以使用负步长进行倒数计数。范围对象在需要时才计算数字，因此对于大范围不需要存储更多内存。[清单3.4](Listing 3.4)演示了如何创建带可选参数和不带可选参数的范围。此清单将范围转换为列表，以便你可以看到范围将提供的完整内容。

清单3.4 **创建范围**

[点击此处查看代码图片](Click here to view code image)

```
range(10)
range(0, 10)

list(range(1, 10))
[1, 2, 3, 4, 5, 6, 7, 8, 9]

list(range(0,10,2))
[0, 2, 4, 6, 8]

list(range(10, 0, -2))
[10, 8, 6, 4, 2]
```

## 总结

本章涵盖了称为序列的导入组类型。序列是项目的有序、有限集合。列表和元组可以包含混合类型。列表在创建后可以修改，但元组不能。字符串是文本序列。范围对象用于描述数字范围。列表、字符串和范围是Python中最常用的类型之一。

## 问题

- 1. 你将如何测试 `a` 是否在列表 `my_list` 中？
- 2. 你将如何找出 `b` 在名为 `my_string` 的字符串中出现了多少次？
- 3. 你将如何将 `a` 添加到列表 `my_list` 的末尾？
- 4. 字符串 `'superior'` 和 `"superior"` 相等吗？
- 5. 你将如何创建一个从3到13的范围？

# 4 其他数据结构

> 统计思维终将像读写能力一样，成为高效公民的必备技能。
>
> 塞缪尔·S·威尔克斯

## 本章内容

- 创建字典
- 访问和更新字典内容
- 创建集合
- 集合操作

基于顺序的数据表示很强大，但其他数据表示方式也是可能的。字典和集合是不依赖于数据顺序的数据结构。两者都是强大的模型，是Python工具箱不可或缺的一部分。

## 字典

假设你正在进行一项研究，以确定学生身高与平均绩点（GPA）之间是否存在相关性。你需要一个数据结构来表示单个学生的数据，包括该人的姓名、身高和GPA。你可以将信息存储在列表或元组中。不过，你必须跟踪哪个索引代表哪条数据。更好的表示方式是给数据贴上标签，这样你就不需要跟踪从索引到属性的转换。你可以使用字典将数据存储为键/值对。字典中的每个项目或值都使用键来访问。这种查找非常高效，比搜索长序列快得多。

对于键/值对，键和值用冒号分隔。你可以提供多个键/值对，用逗号分隔并包含在花括号中。因此，一个学生记录的字典可能如下所示：

点击此处查看代码图片

```
{ 'name': 'Betty', 'height': 62, 'gpa': 3.6 }
```

此字典的键是字符串 `name`、`height` 和 `gpa`。每个键指向一条数据：`name` 指向字符串 `Betty`，`height` 指向整数62，`gpa` 指向浮点数3.6。值可以是任何类型，尽管对键类型有一些限制，本章稍后将讨论。

### 创建字典

你可以创建带初始数据或不带初始数据的字典。你可以使用 `dict()` 构造函数方法或直接使用花括号创建一个空字典：

点击此处查看代码图片

```
dictionary = dict()
dictionary
{}

dictionary = {}
dictionary
{}
```

第一个示例使用 `dict()` 构造函数方法创建一个空字典，并将该字典分配给名为 `dictionary` 的变量。第二个示例使用花括号创建一个空字典，也分配给同一个变量。每个示例都生成一个空字典，用空花括号表示。

你也可以创建用数据初始化的字典。一种方法是将键和值作为命名参数传入，如本例所示：

点击此处查看代码图片

```
subject_1 = dict(name='Paula', height=64, gpa=3.8, ranking=1)
```

另一种方法是将键/值对作为列表或元组的列表或元组传递给构造函数，每个子列表是一个键/值对：

点击此处查看代码图片

```
subject_2 = dict([['name','Paula'],['height',64],['gpa',3.8]],
['ranking',1])
```

第三种方法是使用花括号创建字典，键和值用冒号配对，用逗号分隔：

点击此处查看代码图片

```
subject_3 = {'name':'Paula', 'height':64, 'gpa':3.8, 'ranking':1}
```

只要使用相同的键和值，这三种方法创建的字典求值结果相同：

点击此处查看代码图片

```
subject_1 == subject_2 == subject_3
True
```

### 使用键访问、添加和更新

字典键提供了访问和更改数据的方法。你通常通过方括号中的相关键访问数据，这与访问序列中的索引非常相似：

点击此处查看代码图片

```
student_record = {'name':'Paula', 'height':64, 'gpa':3.8}
student_record['name']
'Paula'
student_record['height']
64

student_record['gpa']
3.8
```

如果你想向现有字典添加新的键/值对，可以使用相同的语法将值分配给该槽位：

点击此处查看代码图片

```
student_record['applied'] = '2019-10-31'
student_record
{'name':'Paula',
 'height':64,
 'gpa':3.8,
 'applied': '2019-10-31'}
```

新的键/值对现在包含在原始字典中。

如果你想更新现有键的值，也可以使用方括号语法：

点击此处查看代码图片

```
student_record['gpa'] = 3.0
student_record['gpa']
3.0
```

一种方便的增加数值数据的方法是使用 `+=` 运算符，这是通过加法更新值的快捷方式：

点击此处查看代码图片

```
student_record['gpa'] += 1.0
student_record['gpa']
4.0
```

### 从字典中删除项目

有时你需要删除数据，例如当字典包含个人身份信息（PII）时。假设你的数据包含学生的ID，但此ID与特定研究无关。为了保护学生的隐私，你可以将ID的值更新为None：

点击此处查看代码图片

```
student_record = {'advisor': 'Pickerson',
                  'first': 'Julia',
                  'gpa': 4.0,
                  'last': 'Brown',
                  'major': 'Data Science',
                  'minor': 'Math'}
student_record['id'] = None
student_record
{'advisor': 'Pickerson',
 'first': 'Julia',
 'gpa': 4.0,
 'id': None,
 'last': 'Brown',
 'major': 'Data Science',
 'minor': 'Math'}
```

这将阻止任何人使用该ID。

另一种选择是使用 `del()` 函数完全删除键/值对。此函数接受字典和方括号中的键作为参数，并删除相应的键/值对：

点击此处查看代码图片

```
del(student_record['id'])
student_record
{'advisor': 'Pickerson',
 'first': 'Julia',
 'gpa': 4.0,
 'last': 'Brown',
 'major': 'Data Science',
 'minor': 'Math'}
```

> **注意**
> 当然，要真正保护研究对象的身份，你需要删除该人的姓名以及任何其他个人身份信息。

## 字典视图

字典视图是提供字典洞察力的对象。共有三种视图：`dict_keys`、`dict_values` 和 `dict_items`。每种视图类型都允许你从不同的角度查看字典。

字典有一个 `keys()` 方法，它返回一个 `dict_keys` 对象。这个对象让你能够访问字典的当前键：

```python
keys = subject_1.keys()
keys
dict_keys(['name', 'height', 'gpa', 'ranking'])
```

`values()` 方法返回一个 `dict_values` 对象，它让你能够访问存储在字典中的值：

```python
values = subject_1.values()
values
dict_values(['Paula', 64, 4.0, 1])
```

`items()` 方法返回一个 `dict_items` 对象，它表示字典中的键/值对：

```python
items = subject_1.items()
items
dict_items([('name', 'Paula'), ('height', 64), ('gpa', 4.0), ('ranking', 1)])
```

你可以使用 `in` 运算符来测试是否存在于任何这些视图中。此示例展示了如何检查键 `'ranking'` 是否在此字典中使用：

```python
'ranking' in keys
True
```

此示例展示了如何检查整数 1 是否是字典中的值之一：

```python
1 in values
True
```

此示例展示了如何检查键/值对映射 'ranking' 是否为 1：

```python
('ranking', 1) in items
True
```

从 Python 3.8 开始，字典视图是动态的。这意味着如果你在获取视图后更改了字典，视图会反映新的更改。例如，假设你想从上面访问了视图的字典中删除一个键/值对，如下所示：

```python
del(subject_1['ranking'])
subject_1
{'name': 'Paula', 'height': 64, 'gpa': 4.0}
```

该键/值对也会从视图对象中删除：

```python
'ranking' in keys
False

1 in values
False

('ranking', 1) in items
False
```

每种字典视图类型都有一个长度，你可以使用与序列相同的 `len` 函数来访问它：

```python
len(keys)
3

len(values)
3

len(items)
3
```

从 Python 3.8 开始，你可以对 `dict_key` 视图使用 `reversed` 函数来获取反向顺序的视图：

```python
keys
dict_keys(['name', 'height', 'gpa'])

list(reversed(keys))
['gpa', 'height', 'name']
```

`dict_key` 视图是类似集合的对象，这意味着许多集合操作可以在它们上面进行。此示例展示了如何创建两个字典：

```python
admission_record = {'first': 'Julia',
                    'last': 'Brown',
                    'id': 'ax012E4',
                    'admitted': '2020-03-14'}
student_record = {'first': 'Julia',
                  'last': 'Brown',
                  'id': 'ax012E4',
                  'gpa': 3.8,
                  'major': 'Data Science',
                  'minor': 'Math',
                  'advisor': 'Pickerson'}
```

然后你可以测试键的相等性：

```python
admission_record.keys() == student_record.keys()
False
```

你也可以查找对称差集：

```python
admission_record.keys() ^ student_record.keys()
{'admitted', 'advisor', 'gpa', 'major', 'minor'}
```

以下是查找交集的方法：

```python
admission_record.keys() & student_record.keys()
{'first', 'id', 'last'}
```

以下是查找差集的方法：

```python
admission_record.keys() - student_record.keys()
{'admitted'}
```

以下是查找并集的方法：

```python
admission_record.keys() | student_record.keys()
{'admitted', 'advisor', 'first', 'gpa', 'id', 'last', 'major', 'minor'}
```

> 注意
> 你将在下一节中学习更多关于集合和集合操作的知识。

`key_item` 视图最常见的用途是遍历字典并对每个键/值对执行操作。以下示例使用 `for` 循环（参见 [第 5 章，“执行控制”](#)）来打印每一对：

```python
for k, v in student_record.items():
    print(f"{k} => {v}")
first => Julia
last => Brown
gpa => 4.0
major => Data Science
minor => Math
advisor => Pickerson
```

你可以根据需要使用 `dict_keys` 或 `dict_values` 进行类似的循环。

## 检查字典是否包含某个键

你可以使用 `dict_key` 和 `in` 运算符来检查某个键是否在字典中使用：

```python
'last' in student_record.keys()
True
```

作为快捷方式，你也可以在不显式调用 `dict_key` 视图的情况下测试键。相反，你只需直接对字典使用 `in`：

```python
'last' in student_record
True
```

如果你想遍历字典的键，这也适用。你不需要直接访问 `dict_key` 视图：

```python
for key in student_record:
    print(f"key: {key}")
key: first
key: last
key: gpa
key: major
key: minor
key: advisor
```

## `get` 方法

尝试使用方括号语法访问不在字典中的键会导致错误：

```python
student_record['name']
```

```
---------------------------------------------------------------------------
KeyError                                 Traceback (most recent call last)
<ipython-input-18-962c04650d3e> in <module>()
----> 1 student_record['name']

KeyError: 'name'
```

这种类型的错误会停止在笔记本外部运行的程序的执行。避免这些错误的一种方法是在访问键之前测试该键是否在字典中：

```python
if 'name' in student_record:
    student_record['name']
```

此示例使用 `if` 语句，仅当键 'name' 在字典中时才访问它。（有关 `if` 语句的更多信息，请参见 [第 5 章](Chapter 5)。）

为了方便，字典有一个方法 `get()`，旨在安全地访问缺失的键。默认情况下，如果键缺失，此方法返回 `None` 常量：

```python
print(student_record.get('name'))
None
```

你也可以提供第二个参数，这是在键缺失时要返回的值：

```python
student_record.get('name', 'no-name')
'no-name'
```

你还可以链接多个 `get` 语句：

```python
student_record.get('name', admission_record.get('first', 'no-name'))
'Julia'
```

此示例尝试从字典 student_record 中获取键 'name' 的值，如果缺失，则尝试从字典 admission_record 中获取键 'first' 的值，如果该键也缺失，则返回默认值 'no-name'。

## 有效的键类型

你可以更改某些对象的值，但其他对象具有静态值。其值可以更改的对象被称为*可变的*。正如你已经看到的，列表是可变对象；其他值可以更改的对象也是可变的。另一方面，你不能更改不可变对象的值。不可变对象包括整数、字符串、range 对象、二进制字符串和元组。

不可变对象（某些元组除外）可以用作字典中的键：

```python
{ 1          : 'an integer',
  'string'   : 'a string',
  ('item',)  : 'a tuple',
  range(12)  : 'a range',
  b'binary'  : 'a binary string' }
```

可变对象（如列表）不是字典的有效键。如果你尝试使用列表作为键，会遇到错误：

```python
{('item',): 'a tuple',
1: 'an integer',
b'binary': 'a binary string',
range(0, 12): 'a range',
'string': 'a string',
['a', 'list'] : 'a list key' }
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-31-1b0e555de2b5> in <module>()
```

## 哈希方法

你可以将字典想象成一个存储在索引列表式结构中的值，它有一个方法可以快速且可靠地将键对象映射到相应的索引号。这种方法被称为哈希函数，在不可变的 Python 对象上体现为 `__hash__()` 方法。它被设计为在后台使用，但也可以直接调用：

```python
a_string = 'a string'
a_string.__hash__()
4815474858255585337
```

```python
a_tuple = 'a', 'b',
a_tuple.__hash__()
7273358294597481374

a_number = 13
a_number.__hash__()
13
```

这个 `hash` 函数使用对象的值来产生一致的输出。因此，对于可变对象，无法产生一致的哈希值。你无法获取像列表这样的可变对象的哈希值：

```python
a_list = ['a', 'b']
a_list.__hash__()
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-40-c4f99d4ea902> in <module>
----> 1 a_list = ['a', 'b']
      2 a_list.__hash__()

TypeError: 'NoneType' object is not callable
```

字典和列表是 Python 中最常用的数据结构。它们为你提供了构建数据以进行有意义、快速查找的好方法。

> **注意**
> 尽管键/值查找机制不依赖于数据的顺序，但从 Python 3.7 开始，键的顺序反映了它们被插入的顺序。

## 集合

Python 的集合数据结构是你可能在数学中熟悉的集合的一种实现。`set` 是一个无序的唯一项集合。你可以将集合想象成一个不允许重复对象的魔法袋。集合中的项可以是任何可哈希类型。

集合在 Python 中表示为用花括号括起来的逗号分隔项列表：

```python
{ 1, 'a', 4.0 }
```

你可以通过使用 `set()` 构造函数或直接使用花括号来创建集合。但是，当你使用空花括号时，你创建的是一个空字典，而不是一个空集合。如果你想创建一个空集合，必须使用 `set()` 构造函数：

```python
empty_set = set()
empty_set
set()
```

```python
empty_set = {}
empty_set
{}
```

你可以使用构造函数或花括号来创建带有初始值的集合。

你可以提供任何类型的序列作为参数，集合将根据序列中的唯一项返回：

```python
letters = 'a', 'a', 'a', 'b', 'c'
unique_letters = set(letters)
unique_letters
{'a', 'b', 'c'}
```

```python
unique_chars = set('mississippi')
unique_chars
{'i', 'm', 'p', 's'}
```

```python
unique_num = {1, 1, 2, 3, 4, 5, 5}
unique_num
{1, 2, 3, 4, 5}
```

与字典键非常相似，集合对其内容进行哈希以确定唯一性。因此，集合的内容必须是可哈希的，因此也是不可变的。列表不能成为集合的成员：

```python
bad_set = { ['a','b'], 'c' }
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-12-1179bc4af8b8> in <module>()
----> 1 bad_set = { ['a','b'], 'c' }
TypeError: unhashable type: 'list'
```

你可以使用 `add()` 方法向集合中添加项：

```python
unique_num.add(6)
unique_num
{1, 2, 3, 4, 5, 6}
```

你可以使用 `in` 运算符来测试集合中的成员资格：

```python
3 in unique_num
True

3 not in unique_num
False
```

你可以使用 `len()` 函数来查看集合包含多少项：

```python
len(unique_num)
6
```

与列表一样，你可以使用 `pop()` 方法从集合中移除并返回一个项：

```python
unique_num.pop()
unique_num
{2, 3, 4, 5, 6}
```

与列表不同，你不能依赖 `pop()` 以任何特定顺序移除集合的项。如果你想从集合中移除特定项，可以使用 `remove()` 方法：

```python
students = {'Karl', 'Max', 'Tik'}
students.remove('Karl')
students
{'Max', 'Tik'}
```

此方法不返回被移除的项。如果你尝试移除集合中不存在的项，会得到一个错误：

```python
students.remove('Barb')
---------------------------------------------------------------------------
KeyError                                 Traceback (most recent call last)
<ipython-input-3-a36a5744ac05> in <module>()
----> 1 students.remove('Barb')
KeyError: 'Barb'
```

你可以编写代码在移除项之前测试该项是否在集合中，但有一个便捷函数 `discard()`，在尝试移除缺失项时不会抛出错误：

```python
students.discard('Barb')
students.discard('Tik')
students
{'Max'}
```

你可以使用 `clear()` 方法移除集合的所有内容：

```python
students.clear()
students
set()
```

请记住，由于集合是无序的，它们不支持索引：

```python
unique_num[3]
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-16-fecab0cd5f95> in <module>()
----> 1 unique_num[3]
TypeError: 'set' object does not support indexing
```

你可以使用等于 `==` 和不等于 `!=` 运算符（在第 5 章讨论）来测试相等性。由于集合是无序的，从具有相同项但顺序不同的序列创建的集合是相等的：

```python
first = {'a', 'b', 'c', 'd'}
second = {'d', 'c', 'b', 'a'}
first == second
True

first != second
False
```

## 集合操作

你可以对集合执行多种操作。许多集合操作既作为集合对象上的方法提供，也作为单独的运算符（`<`、`<=`、`>`、`>=`、`&`、`|` 和 `^`）提供。集合方法可用于在集合和其他集合之间执行操作，也可用于集合和其他可迭代对象（即可迭代的数据类型）之间。集合运算符仅适用于集合和其他集合（或冻结集合）之间。

## 不相交

如果两个集合没有共同的项，则它们是不相交的。使用 Python 集合，你可以使用 `disjoint()` 方法来测试这一点。如果你测试一个偶数集合和一个奇数集合，它们没有共享的数字，因此 `disjoint()` 的结果是 `True`：

```python
even = set(range(0,10,2))
even
{0, 2, 4, 6, 8}

odd = set(range(1,11,2))
odd
{1, 3, 5, 7, 9}

even.isdisjoint(odd)
True
```

## 子集

如果集合 B 中的所有项都可以在另一个集合 A 中找到，则集合 B 是集合 A 的子集。`subset()` 方法测试当前集合是否是另一个集合的子集。以下示例测试小于 21 的 3 的正倍数集合是否是小于 21 的正整数集合的子集：

```python
nums = set(range(21))
nums
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20}

threes = set(range(3,21,3))
threes
{3, 6, 9, 12, 15, 18}

threes.issubset(nums)
True
```

你可以使用 `<=` 运算符来测试左侧的集合是否是右侧集合的子集：

```python
threes <= nums
True
```

正如本章前面提到的，此运算符的方法版本适用于非集合参数。以下示例测试一组3的倍数是否在0到20的范围内：

```python
threes.issubset(range(21))
True
```

该运算符不适用于非集合对象：

```python
threes <= range(21)
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-30-dbd51effe302> in <module>()
----> 1 threes <= range(21)
TypeError: '<=' not supported between instances of 'set' and 'range'
```

## 真子集

如果一个集合的所有元素都包含在第二个集合中，但第二个集合中的元素并非全部都在第一个集合中，那么第一个集合就是第二个集合的真子集。这等同于说第一个集合是第二个集合的子集，并且它们不相等。你可以使用 `<` 运算符来测试真子集：

```python
threes < nums
True

threes < {'3', '6', '9', '12', '15', '18'}
False
```

## 超集和真超集

超集是子集的反向概念：如果一个集合包含另一个集合的所有元素，那么它就是第二个集合的超集。类似地，如果一个集合是另一个集合的超集，并且它们不相等，那么它就是真超集。Python集合有一个 `issuperset()` 方法，它接受另一个集合或任何其他可迭代对象作为参数：

```python
nums.issuperset(threes)
True

nums.issuperset([1,2,3,4])
True
```

你可以使用大于或等于运算符 `>=` 来测试超集，使用大于运算符 `>` 来测试真超集：

```python
nums >= threes
True

nums > threes
True

nums >= nums
True

nums > nums
False
```

## 并集

两个集合的并集会产生一个包含两个集合中所有元素的集合。对于Python集合，你可以使用 `union()` 方法（适用于集合和其他可迭代对象），以及独立的竖线运算符 `|`（返回两个集合的并集）：

```python
odds = set(range(0,12,2))
odds
{0, 2, 4, 6, 8, 10}

evens = set(range(1,13,2))
evens
{1, 3, 5, 7, 9, 11}

odds.union(evens)
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}

odds.union(range(0,12))
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}

odds | evens
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

## 交集

两个集合的交集是一个包含两个集合共有元素的集合。你可以使用 `intersection()` 方法或与运算符 `&` 来执行交集操作：

```python
under_ten = set(range(10))
odds = set(range(1,21,2))
under_ten.intersection(odds)
{1, 3, 5, 7, 9}

under_ten & odds
{1, 3, 5, 7, 9}
```

## 差集

两个集合的差集是第一个集合中所有不在第二个集合中的元素。你可以使用 `difference()` 方法或减号运算符 `-` 来执行集合差集操作：

```python
odds.difference(under_ten)
{11, 13, 15, 17, 19}

odds - under_ten
{11, 13, 15, 17, 19}
```

## 对称差集

两个集合的对称差集是一个包含仅存在于其中一个原始集合中的所有元素的集合。Python集合有一个 `symmetric_difference()` 方法，以及用于计算对称差集的脱字符运算符 `^`：

```python
under_ten = set(range(10))
over_five = set(range(5, 15))
under_ten.symmetric_difference(over_five)
{0, 1, 2, 3, 4, 10, 11, 12, 13, 14}

under_ten ^ over_five
{0, 1, 2, 3, 4, 10, 11, 12, 13, 14}
```

## 更新集合

Python集合提供了多种就地更新集合内容的方法。除了使用 `update()` 来添加内容到集合外，你还可以使用基于各种集合操作的变体进行更新。

以下示例展示了如何从另一个集合进行更新：

```python
unique_num = {0, 1, 2}
unique_num.update( {3, 4, 5, 7} )
unique_num
{0, 1, 2, 3, 4, 5, 7}
```

以下示例展示了如何从列表进行更新：

```python
unique_num.update( [8, 9, 10] )
unique_num
{0, 1, 2, 3, 4, 5, 7, 8, 9, 10}
```

以下示例展示了如何从一个范围更新差集：

```python
unique_num.difference_update( range(0,12,2) )
unique_num
{1, 3, 5, 7, 9}
```

以下示例展示了如何更新交集：

```python
unique_num.intersection_update( { 2, 3, 4, 5 } )
unique_num
{3, 5}
```

以下示例展示了如何更新对称差集：

```python
unique_num.symmetric_difference_update( {5, 6, 7 } )
unique_num
{3, 6, 7}
```

以下示例展示了如何使用并集运算符进行更新：

```python
unique_letters = set("mississippi")
unique_letters
{'i', 'm', 'p', 's'}

unique_letters |= set("Arkansas")
unique_letters
{'A', 'a', 'i', 'k', 'm', 'n', 'p', 'r', 's'}
```

以下示例展示了如何使用差集运算符进行更新：

```python
unique_letters -= set('Arkansas')
unique_letters
{'i', 'm', 'p'}
```

以下示例展示了如何使用交集运算符进行更新：

```python
unique_letters &= set('permanent')
unique_letters
{'m', 'p'}

unique_letters ^= set('mud')
unique_letters
{'d', 'p', 'u'}
```

## 冻结集合

因为集合是可变的，所以它们不能用作字典的键，甚至不能作为集合中的元素。在Python中，冻结集合是类似集合但不可变的对象。你可以在任何不改变其内容的操作中使用冻结集合来代替集合，如以下示例所示：

```python
froze = frozenset(range(10))
froze
frozenset({0, 1, 2, 3, 4, 5, 6, 7, 8, 9})

froze < set(range(21))
True

froze & set(range(5, 15))
frozenset({5, 6, 7, 8, 9})

froze ^ set(range(5, 15))
frozenset({0, 1, 2, 3, 4, 10, 11, 12, 13, 14})

froze | set(range(5,15))
frozenset({0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14})
```

## 总结

Python的内置数据结构提供了多种表示和组织数据的方式。字典和集合都是序列类型的补充。字典以高效的方式将键映射到值。集合将数学集合操作实现为数据结构。在顺序不是最佳操作原则的情况下，字典和集合都是很好的选择。

## 问题

- 1. 用以下键/值对创建字典的三种方法是什么：

```python
{'name': 'Smuah', 'height': 62}
```

- 2. 你将如何更新字典 `student` 中与键 `gpa` 关联的值为 '4.0'？
- 3. 给定字典 `data`，如果键 `settings` 可能缺失，你将如何安全地访问该键的值？
- 4. 可变对象和不可变对象有什么区别？
- 5. 你将如何从字符串 "lost and lost again" 创建一个集合？

# 5 执行控制

> 对正确问题的近似答案，比对近似问题的精确答案更有价值。
>
> — 约翰·图基

## 本章内容

- 复合语句简介
- 相等操作
- 比较操作
- 布尔操作
- `if` 语句
- `while` 循环
- `for` 循环

到目前为止，在本书中，你看到的语句都是作为独立单元，逐行顺序执行的。当你能够将语句组合在一起，使它们作为一个单元执行时，编程会变得更加强大和有趣。连接在一起的简单语句可以执行更复杂的行为。

## 复合语句

第2章“Python基础”介绍了简单语句，每条

## 复合语句结构

复合语句由一个或多个控制语句以及一组受其控制执行的语句组成。控制语句以一个指示复合语句类型的关键字开始，后跟该语句类型特有的表达式，然后是一个冒号：

```
<keyword> <expression>:
```

受控语句可以通过两种方式之一进行分组。第一种，也是更常见的方式，是将它们分组为一个*代码块*，即一组一起运行的语句。在 Python 中，代码块是通过缩进来定义的。具有相同缩进的一组语句被分组到同一个代码块中。当遇到一个缩进程度不如其他语句的语句时，该组结束。最后的这个语句不属于代码块，并且无论控制语句如何都会执行。代码块的结构如下所示：

```
<control statement>:
    <controlled statement 1>
    <controlled statement 2>
    <controlled statement 3>
< statement ending block>
```

使用缩进来定义代码块是 Python 区别于大多数其他流行语言的特性之一，其他语言通常使用其他机制（如花括号）来分组代码。

另一种分组受控语句的方式是将它们直接列在控制语句之后，并用分号分隔受控语句：

```
<control statement>:<controlled statement 1>;<controlled statement 2>;
```

只有当受控语句非常少，并且你认为将复合语句限制在一行内会增强（而不是降低）程序的可读性时，才应使用这第二种风格。

## 求值为真或假

`if` 语句、`while` 循环和 `for` 循环都是复合语句，它们依赖于一个必须求值为 `True` 或 `False` 的控制表达式。幸运的是，在 Python 中，几乎所有东西都可以求值为这两个值之一。用作复合语句控制的四种最常用的内置表达式是：相等操作、比较操作、布尔操作和对象求值。

## 相等操作

Python 提供了相等运算符 `==`、不等运算符 `!=` 和同一性运算符 `is`。相等和不等运算符都比较两个对象的值，并返回常量 `True` 或 `False` 之一。清单 5.1 将两个变量赋值为整数 1，另一个赋值为 2。然后使用相等运算符显示前两个变量相等，而第三个不相等。对不等运算符也做了同样的操作，其结果与相等运算符在相同输入下的结果相反。

清单 5.1 相等操作

```
## 为变量赋值
a, b, c = 1, 1, 2
## 检查值是否相等
a == b
True

a == c
False

a != b
False

a != c
True
```

你可以使用相等/不等运算符比较不同类型的对象。对于数值类型（如浮点数和整数），比较的是值。例如，如果你将整数 1 与浮点数 1.0 进行比较，它们求值为相等：

```
1 == 1.0
True
```

大多数其他跨类型比较无论值如何都返回 `False`。将字符串与整数进行比较将始终返回 `False`，无论值是多少：

```
'1' == 1
False
```

Web 表单通常将所有用户输入报告为字符串。当尝试将来自 Web 表单的、表示数字但类型为字符串的用户输入与实际数字进行比较时，会出现一个常见问题。字符串输入在与数字进行比较时总是求值为 `False`，即使输入是相同值的字符串版本。

## 比较操作

你使用比较运算符来比较对象的“顺序”。“顺序”的含义取决于被比较对象的类型。对于数字，比较的是数轴上的顺序；对于字符串，则使用字符的 Unicode 值。比较运算符包括小于 (`<`)、小于等于 (`<=`)、大于 (`>`) 和大于等于 (`>=`)。清单 5.2 演示了各种比较运算符的行为。

清单 5.2 比较操作

```
a, b, c = 1, 1, 2
a < b
False

a < c
True

a <= b
True

a > b
False

a >= b
True
```

在某些情况下，你可以对不同类型的对象使用比较运算符，例如数值类型，但大多数跨类型比较是不允许的。如果你对不可比较的类型（如字符串和列表）使用比较运算符，会发生错误。

## 布尔操作

布尔运算符基于布尔代数，你可能在数学或哲学课程中学过。这些操作最早由数学家乔治·布尔在 19 世纪形式化。在 Python 中，布尔运算符是 `and`、`or` 和 `not`。`and` 和 `or` 运算符各接受两个参数；`not` 运算符只接受一个。

`and` 运算符在其两个参数都求值为 `True` 时求值为 `True`；否则，它求值为 `False`。`or` 运算符在其任一参数求值为 `True` 时求值为 `True`；否则，它求值为 `False`。`not` 运算符在其参数求值为 `False` 时返回 `True`；否则，它求值为 `False`。清单 5.3 演示了这些行为。

清单 5.3 布尔操作

```
True and True
True

True and False
False

True or False
True

False or False
False

not False
True

not True
False
```

`and` 和 `or` 运算符都是短路运算符。这意味着它们只会对其输入表达式进行足以确定输出的求值。例如，假设你有两个方法 `returns_false()` 和 `returns_true()`，并将它们用作 `and` 运算符的输入，如下所示：

```
returns_false() and returns_true()
```

如果 `returns_false()` 返回 `False`，则不会调用 `returns_true()`，因为 `and` 操作的结果已经确定。类似地，假设你将它们用作 `or` 操作的参数，如下所示：

```
returns_true() or returns_false()
```

在这种情况下，如果第一个方法返回 `True`，则不会调用第二个方法。
`not` 运算符总是返回布尔常量 `True` 或 `False` 之一。另外两个布尔运算符返回最后求值的表达式的结果。这在对象求值中非常有用。

## 对象求值

Python 中的所有对象都求值为 `True` 或 `False`。这意味着你可以将对象用作布尔操作的参数。求值为 `False` 的对象是常量 `None` 和 `False`、任何值为零的数值，或任何长度为零的对象。这包括空序列，例如空字符串 (`""`) 或空列表 (`[]`)。几乎所有其他对象都求值为 `True`。

因为 `or` 运算符返回它最后求值的表达式，所以你可以用它在变量求值为 `False` 时创建一个默认值：

```
a = ''
b = a or 'default value'
b
'default value'
```

因为此示例将第一个变量赋值为空字符串（其长度为零），所以该变量求值为 `False`。`or` 运算符对此进行求值，然后求值并返回第二个表达式。

## if 语句

`if` 语句是一个复合语句。`if` 语句允许你根据当前状态分支代码的行为。你可以使用 `if` 语句仅在满足所选条件时采取行动，或者使用更复杂的语句根据多个条件在多个操作中进行选择。控制语句以关键字 `if` 开始，后跟一个表达式（求值为 `True` 或 `False`），然后是一个冒号。受控语句可以跟在同一行上，用分号分隔：

```
if True:message="It's True!";print(message)
It's True!
```

或者作为缩进的代码块，用换行符分隔：

```
if True:
    message="It's True"
```

print(message)
It's True

在这两个示例中，控制表达式仅仅是保留常量 `True`，它始终求值为 `True`。受控语句有两个：第一个将字符串赋值给变量 message，第二个打印该变量的值。通常使用块语法更具可读性，如第二个示例所示。

如果控制表达式求值为 `False`，程序将继续执行并跳过受控语句：

[点击此处查看代码图像](http://example.com)

```
if False:
    message="It's True"
    print(message)
```

## 海象运算符

当你将值赋给变量时，Python 不会返回一个值。常见的情况是进行变量赋值，然后检查变量的值。例如，你可能将函数返回的值赋给一个变量，如果该值不是 `None`，你就可以使用返回的对象。Python `re` 模块的 search 方法（在[第 15 章“其他主题”](http://example.com)中介绍）如果在字符串中找到匹配项，则返回一个 `match` 对象，否则返回 `None`，因此如果你想使用 `match` 对象，你需要先确保它不是 `None`：

[点击此处查看代码图像](http://example.com)

```
import re
s = '2020-12-14'
match = re.search(r'(\d\d\d\d)-(\d\d)-(\d\d)', s)
if match:
    print(f"Matched items: {match.groups(1)}")
else:
    print(f"No match found in {s}")
```

Python 3.8 引入了一个新运算符，赋值运算符 (`:=`)。由于其形状类似海象的头部，它被称为 *海象运算符*。此运算符将值赋给变量并返回该值。你可以使用它来重写 `match` 示例：

[点击此处查看代码图像](Click here to view code image)

```
import re
s = '2020-12-14'
if match := re.search(r'(\d\d\d\d)-(\d\d)-(\d\d)', s):
    print(f"Matched items: {match.groups(1)}")
else:
    print(f"No match found in {s}")
```

此运算符创建了更简洁、更易读的代码。

这是一个使用成员测试作为控制表达式的示例：

[点击此处查看代码图像](Click here to view code image)

```
snack = 'apple'
fruit = {'orange', 'apple', 'pear'}
if snack in fruit:
    print(f"Yeah, {snack} is good!")
Yeah, apple is good!
```

此示例检查变量 `snack` 的值是否在集合 `fruit` 中。如果是，则打印一条鼓励信息。

如果你想在控制表达式为 `False` 时运行另一段代码，可以使用 `else` 语句。`else` 语句由关键字 `else` 后跟冒号组成，然后是一个代码块，该代码块仅在前面的控制表达式求值为 `False` 时执行。这让你可以在代码中分支逻辑。可以将其视为根据当前状态选择要采取的操作。[清单 5.4](Listing 5.4) 展示了在与零食相关的 `if` 语句中添加的 `else` 语句。第二个 print 语句仅在控制表达式 `snack in fruit` 为 `False` 时执行。

### 清单 5.4 `else` 语句

[点击此处查看代码图像](Click here to view code image)

```
snack = 'cake'
fruit = {'orange', 'apple', 'pear'}
if snack in fruit:
    print(f"Yeah, {snack} is good!")
else:
    print(f"{snack}!? You should have some fruit")
cake!? You should have some fruit
```

如果你想在代码中有多个分支，可以嵌套 `if` 和 `else` 语句，如[清单 5.5](#) 所示。在这种情况下，有三个选择：一个在余额为正时，一个在余额为负时，还有一个在余额为负时。

### 清单 5.5 **嵌套 else 语句**

[点击此处查看代码图像](#)

```
balance = 2000.32
account_status = None

if balance > 0:
    account_status = 'Positive'
else:
    if balance == 0:
        account_status = 'Empty'
    else:
        account_status = 'Overdrawn'

print(account_status)
Positive
```

虽然这段代码是合法的，并且会按预期工作，但它有点难以阅读。为了以更简洁的方式执行相同的分支逻辑，你可以使用 `elif` 语句。这种类型的语句添加在初始 `if` 语句之后。它有自己的控制表达式，仅在前面的语句的表达式求值为 `False` 时才会被求值。[清单 5.6](#) 执行与[清单 5.5](#) 相同的逻辑，但将嵌套的 `else` 和 `if` 语句替换为 `elif`。

### 清单 5.6 **elif 语句**

[点击此处查看代码图像](#)

```
balance = 2000.32
account_status = None

if balance > 0:
    account_status = 'Positive'
elif balance == 0:
    account_status = 'Empty'
else:
    account_status = 'Overdrawn'

print(account_status)
Positive
```

通过将多个 `elif` 语句与 `if` 语句链接起来，如[清单 5.7](Listing 5.7) 所示，你可以执行复杂的选择。通常在末尾添加一个 `else` 语句，以捕获所有控制表达式都为 `False` 的情况。

### 清单 5.7 **链接 `elif` 语句**

[点击此处查看代码图像](Click here to view code image)

```
fav_num = 13

if fav_num in (3,7):
    print(f"{fav_num} is lucky")
elif fav_num == 0:
    print(f"{fav_num} is evocative")
elif fav_num > 20:
    print(f"{fav_num} is large")
elif fav_num == 13:
    print(f"{fav_num} is my favorite number too")
else:
    print(f"I have no opinion about {fav_num}")
is my favorite number too
```

## while **循环**

`while` 循环由关键字 `while` 后跟一个控制表达式、一个冒号和一个受控代码块组成。`while` 循环中的受控语句仅在控制语句求值为 `True` 时执行；从这个意义上说，它类似于 `if` 语句。然而，与 `if` 语句不同的是，`while` 循环只要其控制语句保持为 `True`，就会重复执行受控块。这是一个只要变量 counter 低于五就执行的 `while` 循环：

[点击此处查看代码图像](Click here to view code image)

```
counter = 0
while counter < 5:
    print(f"I've counted {counter} so far, I hope there aren't more")
    counter += 1
```

注意变量在每次迭代中都会递增。这保证了循环会退出。以下是运行此循环的输出：

[点击此处查看代码图像](Click here to view code image)

```
I've counted 0 so far, I hope there aren't more
I've counted 1 so far, I hope there aren't more
I've counted 2 so far, I hope there aren't more
I've counted 3 so far, I hope there aren't more
I've counted 4 so far, I hope there aren't more
```

你可以看到循环运行了五次，每次递增变量。

> **注意**
提供退出条件很重要，否则你的循环将无限重复。

## **for 循环**

`for` 循环用于遍历一组对象。这组对象可以是序列、生成器、函数或任何其他可迭代对象。可迭代对象是任何一次返回一系列项目的对象。`for` 循环通常用于执行固定次数的代码块或对序列的每个成员执行操作。`for` 循环的控制语句由关键字 `for`、一个变量、关键字 `in` 和可迭代对象后跟冒号组成：

```
for <variable> in <iterable>:
```

变量被赋值为可迭代对象的第一个值，受控块使用该值执行，然后变量被赋值为下一个值。只要可迭代对象有值要返回，这个过程就会继续。

运行固定次数代码块的一种常见方法是使用 `for` 循环，其中 `range` 对象作为可迭代对象：

[点击此处查看代码图像](Click here to view code image)

```
for i in range(6):
    j = i + 1
    print(j)
1
2
3
4
5
6
```

此示例将值 0、1、2、3、4 和 5 赋值给变量 `i`，并为每个值运行一个代码块。

这是一个使用列表作为可迭代对象的示例：

[点击此处查看代码图像](Click here to view code image)

```
colors = ["Green", "Red", "Blue"]
for color in colors:
    print(f"My favorite color is {color}")
    print("No, wait...")
My favorite color is Green
No, wait...
My favorite color is Red
No, wait...
My favorite color is Blue
No, wait...
```

列表中的每个项目都在代码块中使用，当没有剩余项目时，循环退出。

## break 和 continue 语句

`break` 语句让你可以提前退出 `while` 或 `for` 循环。当该语句被求值时，当前代码块停止执行，循环结束。这通常与嵌套的 `if` 语句结合使用。清单 5.8 展示了一个控制表达式始终为 `True` 的循环。当嵌套的 `if` 语句条件满足时，它会调用 `break`，从而在该点结束循环。

## 清单 5.8 `break` 语句

```python
fish = ['mackerel', 'salmon', 'pike']
beasts = ['salmon', 'pike', 'bear', 'mackerel']
i = 0

while True:
    beast = beasts[i]
    if beast not in fish:
        print(f"Oh no! It's not a fish, it's a {beast}")
        break
    print(f"I caught a {beast} with my fishing net")
    i += 1

I caught a salmon with my fishing net
I caught a pike with my fishing net
Oh no! It's not a fish, it's a bear
```

`continue` 语句在被调用时会跳过循环的单次迭代。它也通常与嵌套的 `if` 语句结合使用。清单 5.9 演示了如何使用 `continue` 语句来跳过打印不以字母 *b* 开头的名称。

## 清单 5.9 `continue` 语句

```python
for name in ['bob', 'billy', 'bonzo', 'fred', 'baxter']:
    if not name.startswith('b'):
        continue
    print(f"Fine fellow that {name}")

Fine fellow that bob
Fine fellow that billy
Fine fellow that bonzo
Fine fellow that baxter
```

## 总结

像 `if` 语句、`while` 循环和 `for` 循环这样的复合语句，是超越简单脚本的代码的基本组成部分。通过能够分支和重复你的代码，你可以形成描述复杂行为的动作块。你现在拥有了构建更复杂软件的工具。

## 问题

1.  如果变量 `a` 被设置为空列表，以下代码会打印什么？

```python
if a:
    print(f"Hiya {a}")
else:
    print(f"Biya {a}")
```

2.  如果变量 `a` 被设置为字符串 "Henry"，上述代码会打印什么？

3.  编写一个 `for` 循环，打印从 0 到 9 的数字，跳过 3、5 和 7。

# 6
## 函数

> 在我们对测量的渴望中，我们经常测量我们能够测量的东西，而不是我们希望测量的东西……并且忘记了两者之间存在差异。
>
> — 乔治·尤德尼·尤尔

## 本章内容

- 定义函数
- 文档字符串
- 位置参数和关键字参数
- 通配符参数
- 返回语句
- 作用域
- 装饰器
- 匿名函数

我们讨论的最后一个，或许也是最强大的复合语句是函数。函数为你提供了一种将代码块包装为对象并命名的方式。然后，该代码可以通过该名称被调用，允许相同的代码在多个地方被多次调用。

## 定义函数

函数定义定义了一个函数对象，该对象包装了可执行的代码块。定义不会运行代码块，而只是定义函数。定义描述了如何调用该函数、它的名称是什么、可以传递哪些参数给它，以及调用时将执行什么。函数的构建块是控制语句、可选的文档字符串、受控的代码块和返回语句。

### 控制语句

函数定义的第一行是控制语句，其形式如下：

```python
def <Function Name> (<Parameters>):
```

`def` 关键字表示函数定义，`<Function Name>` 是定义用于调用该函数的名称的地方，`<Parameters>` 是定义可以传递给函数的任何参数的地方。例如，以下函数被定义为名称 `do_nothing` 和一个名为 `not_used` 的单个参数：

```python
def do_nothing(not_used):
    pass
```

在这种情况下，代码块由单个 `pass` 语句组成，它不执行任何操作。Python 风格指南 PEP8 对函数命名有约定（参见 [https://www.python.org/dev/peps/pep-0008/#function-and-variable-names](https://www.python.org/dev/peps/pep-0008/#function-and-variable-names)）。

### 文档字符串

函数定义的下一部分是文档字符串，或 *docstring*，其中包含函数的文档。它可以省略，Python 编译器不会反对。然而，强烈建议为所有非最明显的方法提供文档字符串。文档字符串以书面形式传达你编写函数的意图、函数的功能以及应如何调用它。PEP8 提供了关于文档字符串内容的指导（参见 https://www.python.org/dev/peps/pep-0008/#documentation-strings）。文档字符串由单行字符串或多行字符串组成，多行字符串用三对双引号括起来，紧跟在控制语句之后：

```python
def do_nothing(not_used):
    """This function does nothing."""
    pass
```

对于单行文档字符串，引号与文本在同一行。对于多行文档字符串，引号通常位于文本的上方和下方，如清单 6.1 所示。

## 清单 6.1 多行文档字符串

```python
def do_nothing(not_used):
    """
    This function does nothing.
    This function uses a pass statement to
    avoid doing anything.
    Parameters:
        not_used - a parameter of any type,
                   which is not used.
    """
    pass
```

文档字符串的第一行应该是一个总结函数功能的语句。如果有更详细的解释，则在第一句之后留一个空行。文档字符串第一行之后包含的内容有许多不同的可能约定，但通常你需要提供函数功能的解释、它接受的参数以及预期返回的内容。文档字符串对于阅读你代码的人以及读取和显示第一行或整个文档字符串的各种工具都很有用。例如，如果你对函数 `do_nothing()` 调用 `help()` 函数，文档字符串将如清单 6.2 所示显示。

## 清单 6.2 来自 help 的文档字符串

```python
help(do_nothing)
Help on function do_nothing in module __main__:
do_nothing(not_used)

This function does nothing.

This function uses a pass statement to avoid doing anything.

Parameters:
    not_used - a parameter of any type,
               which is not used.
```

### 参数

参数允许你将值传递到函数中，这些值可以在函数的代码块中使用。参数就像在调用函数时赋予函数的一个变量，每次调用函数时参数可以不同。函数不必接受任何参数。对于不应接受参数的函数，你将函数名后的括号留空：

```python
def no_params():
    print("I don't listen to nobody")
```

当你调用函数时，你在函数名后的括号内传递参数的值。参数值可以根据它们传递的位置或基于关键字来设置。函数可以被定义为要求其参数以这些方式之一或组合方式传递。传递给函数的值被附加到在函数定义中定义的变量名上。清单 6.3 定义了三个参数：`first`、`second` 和 `third`。然后这些变量可用于后面的代码块，该代码块打印出每个参数的值。

## 清单 6.3 按位置或关键字传递参数

```python
def does_order(first, second, third):
    '''Prints parameters.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')
```

```python
does_order(1, 2, 3)
First:  1
Second: 2
Third:  3
```

```python
does_order(first=1, second=2, third=3)
First:  1
Second: 2
Third:  3
```

```python
does_order(1, third=3, second=2)
First:  1
Second: 2
Third:  3
```

清单 6.3 定义了函数 `does_order()`，然后调用了它三次。第一次，它使用参数的位置 `(1, 2, 3)` 来分配变量值。它将第一个值分配给第一个参数 `first`，第二个值分配给第二个参数 `second`，第三个值分配给第三个参数 `third`。

清单第二次调用函数 `does_order()` 时，它使用关键字赋值，使用参数名显式分配值 `(first=1, second=2, third=3)`。在第三次调用中，第一个参数按位置分配，另外两个使用关键字赋值分配。注意在所有三种情况下，参数都被分配了相同的值。

关键字赋值不依赖于关键字的位置。例如，你可以在 `second=2` 之前的位置分配 `third=3` 而不会有问题。但是，你不能在位置赋值的左侧使用关键字赋值：

```python
does_order(second=2, 1, 3)
```

## 清单 6.4 **需要关键字的参数**

```python
def does_keyword(first, second, *, third):
    '''打印参数。'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

does_keyword(1, 2, third=3)
First: 1
Second: 2
Third: 3
```

如果你尝试使用位置语法调用一个必需的关键字参数，会得到一个错误：

```python
does_keyword(1, 2, 3)
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-15-88b97f8a6c32> in <module>
----> 1 does_keyword(1, 2, 3)

TypeError: does_keyword() takes 2 positional arguments but 3 were given
```

你可以通过在函数定义中为参数分配一个默认值，使其变为可选参数。如果在函数调用期间未提供该参数的值，则将使用此值。清单 6.5 定义了一个函数 `does_defaults()`，其第三个参数的默认值为 3。然后该函数被调用两次：第一次对所有三个参数使用位置赋值，第二次对第三个参数使用默认值。

## 清单 6.5 **带默认值的参数**

```python
def does_defaults(first, second, third=3):
    '''打印参数。'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_defaults(1, 2, 3)
First:  1
Second: 2
Third:  3

does_defaults(1, 2)
First:  1
Second: 2
Third:  3
```

就像函数调用期间关键字和位置参数的顺序限制一样，你不能定义一个函数，使其默认值参数位于非默认值参数的左侧：

```python
def does_defaults(first=1, second, third=3):
    '''打印参数。'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')
File "<ipython-input-19-a015eaeb01be>", line 1
    def does_defaults(first=1, second, third=3):
            ^
SyntaxError: non-default argument follows default argument
```

默认值是在函数定义中定义的，而不是在函数调用中定义的。这意味着，如果你使用一个可变对象（如列表或字典）作为默认值，它将为该函数创建一次。每次你使用该默认值调用该函数时，都将使用同一个列表或字典对象。如果这不是预期的，可能会导致微妙的问题。清单 6.6 定义了一个以列表作为默认参数的函数。代码块向列表追加 1。请注意，每次调用该函数时，列表都会保留之前调用的值。

## 清单 6.6 **可变默认值**

```python
def does_list_default(my_list=[]):
    '''使用列表作为默认值。'''
    my_list.append(1)
    print(my_list)

does_list_default()
[1]

does_list_default()
[1, 1]

does_list_default()
[1, 1, 1]
```

通常，避免使用可变对象作为默认参数是一个好习惯，以避免难以追踪的错误和混淆。清单 6.7 演示了一种处理可变参数类型默认值的常见模式。函数定义中的默认值设置为 `None`。代码块测试参数是否已分配值。如果没有，则创建一个新列表并分配给该变量。因为列表是在代码块中创建的，所以每次调用函数而未提供参数值时，都会创建一个新列表。

## 清单 6.7 **代码块中的默认模式**

```python
def does_list_param(my_list=None):
    '''在代码中分配默认值以避免混淆。'''
    my_list = my_list or []
    my_list.append(1)
    print(my_list)

does_list_param()
[1]

does_list_param()
[1]

does_list_param()
[1]
```

从 Python 3.8 开始，你可以将参数限制为仅位置赋值。函数定义中正斜杠 (`/`) 左侧的参数被限制为仅位置赋值。清单 6.8 定义了函数 `does_positional`，使其第一个参数 `first` 仅为位置参数。

## 清单 6.8 **仅位置参数（Python 3.8 及更高版本）**

```python
def does_positional(first, /, second, third):
    '''演示位置参数。'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

does_positional(1, 2, 3)
First:  1
Second: 2
Third:  3
```

如果你尝试通过使用关键字赋值来调用 `does_positional` 的 `first` 参数，会得到一个错误：

```python
does_positional(first=1, second=2, third=3)
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-24-7b1f45f64358> in <module>
----> 1 does_positional(first=1, second=2, third=3)

TypeError: does_positional() got some positional-only arguments passed as keyword arguments: 'first'
```

清单 6.9 修改了 `does_positional` 以使用仅位置和仅关键字参数。参数 `first` 仅为位置参数，参数 `second` 可以使用位置或关键字赋值设置，而最后一个参数 `third` 仅为关键字参数。

## 清单 6.9 **仅位置和仅关键字参数**

```python
def does_positional(first, /, second, *, third):
    '''演示位置和关键字参数。'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

does_positional(1, 2, third=3)
First:  1
Second: 2
Third:  3
```

你可以在函数定义中使用通配符来接受未定义数量的位置或关键字参数。当函数调用外部 API 的函数时，通常这样做。该函数可以传递参数，而无需定义外部 API 的所有参数。

要使用位置参数的通配符，你使用 `*` 字符。清单 6.10 演示了定义一个带有位置通配符参数 `*args` 的函数。代码块将函数调用中给出的任何位置参数作为名为 `args` 的列表中的项接收。该函数遍历列表并打印每个项。然后使用参数 `'Donkey'`、`3` 和 `['a']` 调用该函数，每个参数都从列表中访问并打印。

## 清单 6.10 **位置通配符参数**

```python
def does_wildcard_positions(*args):
    '''演示位置参数的通配符。'''
    for item in args:
        print(item)

does_wildcard_positions('Donkey', 3, ['a'])
Donkey
3
['a']
```

要定义带有关键字通配符参数的函数，你定义一个以 `**` 开头的参数。例如，清单 6.11 定义了函数 `does_wildcard_keywords`，其参数为 `**kwargs`。在代码块中，关键字参数作为字典 `kwargs` 中的键和值可用。

## 清单 6.11 **关键字通配符参数**

```python
def does_wildcard_keywords(**kwargs):
    '''演示关键字参数的通配符。'''
    for key, value in kwargs.items():
        print(f'{key} : {value}')

does_wildcard_keywords(one=1, name='Martha')
one : 1
name : Martha
```

你可以在同一个函数中同时使用位置和关键字通配符参数：只需先定义位置参数，然后定义关键字参数。清单 6.12 演示了一个同时使用位置和关键字参数的函数。

## 清单 6.12 **位置和关键字通配符参数**

```python
def does_wildcards(*args, **kwargs):
    '''演示通配符参数。'''
    print(f'Positional: {args}')
    print(f'Keyword: {kwargs}')

does_wildcards(1, 2, a='a', b=3)
Positional: (1, 2)
Keyword: {'a': 'a', 'b': 3}
```

## 返回语句

返回语句定义了函数被调用时求值的结果。

`return`语句由关键字`return`后跟一个表达式组成。该表达式可以是一个简单的值、一个更复杂的计算，或者对另一个函数的调用。[清单 6.13](#)定义了一个函数，该函数接受一个数字作为参数，并返回该数字加1的结果。

## 清单 6.13 **返回值**

[点击此处查看代码图片](#)

```python
def adds_one(some_number):
    '''演示return语句。'''
    return some_number + 1

adds_one(1)
2
```

每个Python函数都有一个返回值。如果你没有显式定义`return`语句，函数将返回特殊值`None`：

[点击此处查看代码图片](#)

```python
def returns_none():
    '''演示默认返回值。'''
    pass

returns_none() == None
True
```

此示例省略了`return`语句，然后测试返回的值是否等于`None`。

## 函数中的作用域

*作用域*指的是代码中定义的对象的可用性。在全局作用域中定义的变量在整个代码中都可用，而在局部作用域中定义的变量仅在该作用域内可用。[清单 6.14](#)定义了一个变量`outer`和一个变量`inner`。这两个变量在函数`shows_scope`的代码块中都可用，你在其中打印了它们。

## 清单 6.14 **局部和全局作用域**

[点击此处查看代码图片](#)

```python
outer = 'Global scope'

def shows_scope():
    '''演示局部变量。'''
    inner = 'Local scope'
    print(outer)
    print(inner)

shows_scope()
Global scope
Local scope
```

变量`inner`是函数的局部变量，因为它是在函数的代码块中定义的。如果你尝试从函数外部调用`inner`，它将是未定义的：

[点击此处查看代码图片](Click here to view code image)

```python
print(inner)
---------------------------------------------------------------------------
NameError                                Traceback (most recent call last)
<ipython-input-39-9504624e1153> in <module>
----> 1 print(inner)

NameError: name 'inner' is not defined
```

理解作用域在使用装饰器时很有用，如下一节所述。

## 装饰器

装饰器使你能够设计修改其他函数的函数。装饰器通常用于使用一套约定或通过第三方库来设置日志记录。虽然你可能不需要编写自己的装饰器，但理解它们的工作原理很有用。本节将介绍相关概念。

在Python中，一切都是对象，包括函数。这意味着你可以将一个变量指向一个函数。[清单 6.15](Listing 6.15)定义了函数`add_one(n)`，它接受一个数字并将其加1。接下来，它创建了变量`my_func`，其值为函数`add_one()`。

> **注意**
当你不调用函数时，在变量赋值中不使用括号。通过省略括号，你指的是函数对象而不是返回值。你可以在清单 6.15 打印`my_func`的地方看到这一点，它确实是一个函数对象。然后你可以通过向`my_func`添加括号和参数来调用该函数，它返回参数加1的结果。

## 清单 6.15 **作为变量值的函数**

点击此处查看代码图片

```python
def add_one(n):
    '''给数字加一。'''
    return n + 1

my_func = add_one
print(my_func)
<function add_one at 0x1075953a0>

my_func(2)
3
```

因为函数是对象，所以你可以将它们与字典或列表等数据结构一起使用。清单 6.16 定义了两个函数，并将它们放入由变量`my_functions`指向的列表中。然后它遍历该列表，在迭代过程中将每个函数赋值给变量`my_func`，并在`for`循环的代码块中调用该函数。

## 清单 6.16 **调用函数列表**

点击此处查看代码图片

```python
def add_one(n):
    '''给数字加一。'''
    return n + 1

def add_two(n):
    '''给数字加二。'''
    return n + 2

my_functions = [add_one, add_two]

for my_func in my_functions:
    print(my_func(1))
2
3
```

Python允许你将一个函数定义为另一个函数代码块的一部分。以这种方式定义的函数称为*嵌套函数*。[清单 6.17](#)在函数`called_nested()`的代码块中定义了函数`nested()`。然后这个嵌套函数被用作外部函数的返回值。

## 清单 6.17 **嵌套函数**

[点击此处查看代码图片](#)

```python
def call_nested():
    '''调用嵌套函数。'''
    print('outer')

    def nested():
        '''打印一条消息。'''
        print('nested')

    return nested

my_func = call_nested()
outer
my_func()
nested
```

你也可以用一个函数包装另一个函数，在之前或之后添加功能。[清单 6.18](#)用函数`wrapper(number)`包装了函数`add_one(number)`。包装函数接受一个参数`number`，然后将其传递给被包装的函数。它在调用`add_one(number)`之前和之后都有语句。当你调用`wrapper(1)`并看到它返回了`add_one`的预期值：1和2时，你可以看到打印语句的顺序。

## 清单 6.18 **包装函数**

[点击此处查看代码图片](#)

```python
def add_one(number):
    '''给数字加一。'''
    print('Adding 1')
    return number + 1

def wrapper(number):
    '''包装另一个函数。'''
    print('Before calling function')
    retval = add_one(number)
    print('After calling function')
    return retval

wrapper(1)
Before calling function
Adding 1
After calling function
2
```

更进一步，也可以将函数用作参数。你可以将一个函数作为值传递给另一个函数，该函数有一个嵌套函数定义，用于包装传递的函数。例如，[清单 6.19](#)首先像之前一样定义了函数`add_one(number)`。但现在它在函数`do_wrapping(some_func)`的代码块中定义了嵌套函数`wrapper(number)`。这个新函数接受一个函数作为参数，然后在`wrapper(number)`的定义中使用该函数。然后它返回新定义的`wrapper(number)`版本。通过将此结果赋值给一个变量并调用它，你可以看到包装后的结果。

## 清单 6.19 嵌套包装函数

[点击此处查看代码图片](#)

```python
def add_one(number):
    '''给数字加一。'''
    print('Adding 1')
    return number + 1

def do_wrapping(some_func):
    '''返回一个包装后的函数。'''
    print('wrapping function')

    def wrapper(number):
        '''包装另一个函数。'''
        print('Before calling function')
        retval = some_func(number)
        print('After calling function')
        return retval

    return wrapper

my_func = do_wrapping(add_one)
wrapping function

my_func(1)
Before calling function
Adding 1
After calling function
2
```

你可以使用`do_wrapping(some_func)`来包装任何你喜欢的函数。例如，如果你有函数`add_two(number)`，你可以像传递`add_one(number)`一样将其作为参数传递：[点击此处查看代码图片](image_placeholder)

```python
my_func = do_wrapping(add_two)
my_func(1)
wrapping function
Before calling function
Adding 2
After calling function
3
```

装饰器提供了可以简化此类函数包装的语法。你不必调用`do_wrapping(some_func)`，将其赋值给一个变量，然后从该变量调用函数，而是可以简单地将`@do_wrapping`放在函数定义的顶部。然后函数`add_one(number)`可以直接调用，包装在幕后发生。

你可以在[清单 6.20](link_placeholder)中看到，`add_one(number)`的包装方式与[清单 6.18](link_placeholder)类似，但使用了更简单的装饰器语法。

## 清单 6.20 **装饰器语法**

[点击此处查看代码图片](image_placeholder)

```python
def do_wrapping(some_func):
    '''返回一个包装后的函数。'''
    print('wrapping function')

    def wrapper(number):
        '''包装另一个函数。'''
        print('Before calling function')
        retval = some_func(number)
        print('After calling function')
        return retval

    return wrapper

@do_wrapping
def add_one(number):
    '''给一个数字加一。'''
    print('Adding 1')
    return number + 1

wrapping function

add_one(1)
Before calling function
Adding 1
After calling function
2
```

## 匿名函数

在绝大多数情况下，你定义函数时都会使用具名函数的语法。这是你目前所见到的。然而，还有一种替代方式：无名的匿名函数。在 Python 中，匿名函数被称为 lambda 函数，其语法如下：

```python
lambda <参数>: <语句>
```

其中 `lambda` 是指定 lambda 函数的关键字，`<参数>` 是输入参数，`<Statement>` 是使用该参数执行的语句。`<语句>` 的结果就是返回值。这就是你定义一个将输入值加一的 lambda 函数的方式：

```python
lambda x: x + 1
```

一般来说，如果你避免使用 lambda 函数，你的代码会更容易阅读、使用和调试。但它们有一个有用的场景，就是当一个简单的函数作为参数传递给另一个函数时。清单 6.21 定义了函数 `apply_to_list(data, my_func)`，它接受一个列表和一个函数作为参数。当你调用此函数，意图将列表中的每个成员加 1 时，lambda 函数就是一个优雅的解决方案。

## 清单 6.21 Lambda 函数

点击此处查看代码图片

```python
def apply_to_list(data, my_func):
    '''将函数应用于列表中的项。'''
    for item in data:
        print(f'{my_func(item)}')

apply_to_list([1, 2, 3], lambda x: x + 1)
2
3
4
```

## 总结

函数是构建复杂程序的重要构件，是可重用的具名代码块。函数通过文档字符串进行记录。函数可以通过多种方式接受参数。函数使用 `return` 语句在执行结束时传递一个值。装饰器是包装其他函数的特殊函数。匿名函数，或称 lambda 函数，是无名的。

## 问题

对于问题 1–3，请参考清单 6.22。

## 清单 6.22 用于问题 1–3 的函数

点击此处查看代码图片

```python
def add_prefix(word, prefix='before-'):
    '''在单词前添加前缀。'''
    return f'{prefix}{word}'
```

```python
def return_one():
    return 1
```

```python
def wrapper():
    print('a')
    retval = return_one()
    print('b')
    print(retval)
```

1.  以下调用的输出会是什么：
    `add_prefix('nighttime', 'after-')`
2.  以下调用的输出会是什么：
    `add_prefix('nighttime')`
3.  以下调用的输出会是什么：
    `add_prefix()`
4.  你应该在哪一行上方放置什么来用函数 `standard_logging` 装饰它？

点击此处查看代码图片

```
*standard_logging
**standard_logging
@standard_logging
[standard_logging]
```

5.  以下调用会打印什么：
    `wrapper()`

# 第二部分
数据科学库

# 7
NumPy

> 万物应力求简单，但不可过于简单。
>
> 罗杰·塞申斯（诠释爱因斯坦）

## 本章内容

-   介绍第三方库
-   创建 NumPy 数组
-   数组的索引与切片
-   过滤数组数据
-   数组方法
-   广播

这是本书关于数据科学库的第一章。本书到目前为止探讨的 Python 功能使其成为一门强大的通用语言。本书这部分涵盖的库使 Python 在数据科学领域占据主导地位。我们将要研究的第一个库 NumPy，是许多其他数据科学库的支柱。在本章中，你将了解 NumPy 数组，这是一种高效的多维数据结构。

### 第三方库

Python 代码被组织成库。你在本书中看到的所有功能都包含在 Python 标准库中，它是任何 Python 安装的一部分。第三方库为你提供了远超于此的能力。它们由维护 Python 本身的组织之外的团队开发和维护。这些团队和库的存在创造了一个充满活力的生态系统，使 Python 在编程世界中一直保持主导地位。其中许多库在 Colab 环境中可用，你可以轻松地将它们导入到文件中。如果你在 Colab 之外工作，你可能需要安装它们，这通常使用 Python 包管理器 `pip` 来完成。

## 安装和导入 NumPy

NumPy 在 Colab 环境中是预装的，你只需要导入它。如果你在 Colab 之外工作，有几种不同的安装方法（在 [https://scipy.org/install.html](https://scipy.org/install.html) 中列举），但最常见的是使用 `pip`：

```
pip install numpy
```

一旦安装了 NumPy，你就可以导入它。当你导入任何库时，你可以使用关键字 `as` 来更改它在你的环境中的名称。NumPy 在导入时通常被重命名为 `np`：

```python
import numpy as np
```

当你安装并导入了库之后，你就可以通过 `np` 对象访问 NumPy 的任何功能。

## 创建数组

NumPy 数组是一种旨在高效处理大数据集操作的数据结构。这些数据集可以是不同维度的，并且可以包含多种数据类型——尽管不能在同一个对象中。NumPy 数组被用作许多其他库的输入和输出，并作为对数据科学重要的其他数据结构的基础，例如 Pandas 和 SciPy 中的数据结构。

你可以从其他数据结构创建数组，或者用设定的值初始化数组。清单 7.1 展示了创建一维数组的不同方法。你可以看到数组对象显示为具有一个内部列表作为其数据。数据实际上并不存储在列表中，但这种表示使得数组易于阅读。

## 清单 7.1 创建数组

点击此处查看代码图片

```python
np.array([1, 2, 3])          # 从列表创建数组
array([1, 2, 3])

np.zeros(3)                # 全零数组
array([0., 0., 0.])

np.ones(3)                 # 全一数组
array([1., 1., 1.])

np.empty(3)                # 包含任意数据的数组
array([1., 1., 1.])

np.arange(3)               # 从数字范围创建数组
array([0, 1, 2])

np.arange(0, 12, 3)        # 从数字范围创建数组
array([0, 3, 6, 9])

np.linspace(0, 21, 7)      # 在区间上均匀分布的数组
array([ 0. , 3.5, 7. , 10.5, 14. , 17.5, 21. ])
```

数组具有维度。一维数组只有一个维度，即元素的数量。对于 `np.array` 方法，维度与用作输入的列表的维度匹配。对于 `np.zeros`、`np.ones` 和 `np.empty` 方法，维度作为显式参数给出。

`np.arange` 方法以类似于 `range` 序列的方式生成数组。生成的维度和值与使用 `range` 产生的结果匹配。你可以指定起始值、结束值和步长值。

`np.linspace` 方法在区间上生成均匀间隔的数字。前两个参数定义区间，第三个参数定义项目数量。

`np.empty` 方法对于高效生成大型数组很有用。请记住，由于数据是任意的，你应该只在替换所有原始数据的情况下使用它。

清单 7.2 展示了数组的一些属性。

## 清单 7.2 数组的特性

点击此处查看代码图片

```python
oned = np.arange(21)
oned
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10,
       11, 12, 13, 14, 15, 16, 17, 18, 19, 20 ])

oned.dtype    # 数据类型
dtype('int64')

oned.size     # 元素数量
21

oned.nbytes   # 数组元素消耗的字节（内存）
168

oned.shape    # 每个维度的元素数量
(21,)

oned.ndim     # 维度数量
1
```

如果你检查数组的数据类型，你会看到它是 `np.ndarray`：

```python
type(oned)
numpy.ndarray
```

> **注意**
> `ndarray` 是 *n-dimensional array*（n 维数组）的缩写。

如前所述，你可以创建多维数组。二维数组被用作矩阵。清单 7.3 从一个包含三个三元素列表的列表创建了一个二维数组。你可以看到生成的数组具有 3×3 的形状和两个维度。

## 清单 7.3 从列表创建矩阵

[点击此处查看代码图像](Click here to view code image)

```python
list_o_lists = [[1,2,3],
                [4,5,6],
                [7,8,9]]

twod = np.array(list_o_lists)
twod
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])

twod.shape
(3, 3)

twod.ndim
2
```

你可以使用 `reshape` 方法生成具有相同元素但不同维度的数组。该方法将新的形状作为参数。[清单 7.4](Listing 7.4) 演示了如何使用一维数组生成二维数组，然后从二维数组生成一维和三维数组。

## 清单 7.4 使用 reshape

[点击此处查看代码图像](Click here to view code image)

```python
oned = np.arange(12)
oned
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])

twod = oned.reshape(3,4)
twod
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])

twod.reshape(12)
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])

twod.reshape(2,2,3)
array([[[ 0,  1,  2],
        [ 3,  4,  5]],
       [[ 6,  7,  8],
        [ 9, 10, 11]]])
```

你为数组提供的形状必须与其元素数量一致。例如，如果你取一个包含 12 个元素的数组 `twod`，并尝试用一个不包含 12 个元素的形状来设置其维度，你会得到一个错误：

[点击此处查看代码图像](http://example.com)

```python
twod.reshape(2,3)
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-295-0b0517f762ed> in <module>
----> 1 twod.reshape(2,3)

ValueError: cannot reshape array of size 12 into shape (2,3)
```

重塑通常与 `np.zeros`、`np.ones` 和 `np.empty` 方法一起使用，以生成具有默认值的多维数组。例如，你可以这样创建一个三维的全 1 数组：

[点击此处查看代码图像](http://example.com)

```python
np.ones(12).reshape(2,3,2)
array([[[1., 1.],
        [1., 1.],
        [1., 1.]],
       [[1., 1.],
        [1., 1.],
        [1., 1.]]])
```

## 索引和切片

你可以通过索引和切片来访问数组中的数据。在[清单 7.5](http://example.com) 中，你可以看到对一维数组进行索引和切片与对列表的操作相同。你可以通过提供索引号来索引数组开头或结尾的单个元素，或者使用切片来索引多个元素。

## 清单 7.5 对一维数组进行索引和切片

[点击此处查看代码图像](Click here to view code image)

```python
oned = np.arange(21)
oned
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10,
       11, 12, 13, 14, 15, 16, 17, 18, 19, 20])

oned[3]
3

oned[-1]
20

oned[3:9]
array([3, 4, 5, 6, 7, 8])
```

对于多维数组，你可以为每个维度提供一个参数。如果你省略某个维度的参数，它默认为该维度的所有元素。因此，如果你为一个二维数组提供一个数字作为参数，该数字将指示要返回哪一行。如果你为所有维度都提供单个数字参数，则返回单个元素。你也可以为任何维度提供一个切片。作为回报，你会得到一个元素子数组，其维度由切片的长度决定。清单 7.6 演示了对二维数组进行索引和切片的各种选项。

## 清单 7.6 对二维数组进行索引和切片

[点击此处查看代码图像](Click here to view code image)

```python
twod = np.arange(21).reshape(3,7)
twod
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])

twod[2]            # 访问第 2 行
array([14, 15, 16, 17, 18, 19, 20])

twod[2, 3]         # 访问第 2 行、第 3 列的元素

twod[0:2]          # 访问第 0 行和第 1 行
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13]])

twod[:, 3]          # 访问所有行的第 3 列
array([ 3, 10, 17])

twod[0:2, -3:]      # 访问第 0 行和第 1 行的最后三列
array([[ 4,  5,  6],
       [11, 12, 13]])
```

你可以通过使用索引和切片为现有数组分配新值，就像对列表操作一样。如果你将一个值分配给一个切片，整个切片都会用新值更新。清单 7.7 演示了如何更新二维数组的单个元素和切片。

## 清单 7.7 更改数组中的值

[点击此处查看代码图像](Click here to view code image)

```python
twod = np.arange(21).reshape(3,7)
twod
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])

twod[0,0] = 33
twod
array([[33,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])

twod[1:,:3] = 0
array([[33,  1,  2,  3,  4,  5,  6],
       [ 0,  0,  0, 10, 11, 12, 13],
       [ 0,  0,  0, 17, 18, 19, 20]])
```

## 逐元素操作

数组不是序列。数组确实与列表共享一些特征，并且在某种程度上，很容易将数组中的数据视为列表的列表。然而，数组和序列之间存在许多差异。其中一个差异领域是在两个数组或两个序列的项之间执行操作时。

请记住，当你对序列执行乘法等操作时，操作是针对序列本身执行的，而不是针对其内容。因此，如果你将一个列表乘以零，结果是一个长度为零的列表：

```python
[1, 2, 3]*0
[]
```

你不能将两个列表相乘，即使它们长度相同：

[点击此处查看代码图像](Click here to view code image)

```python
[1, 2, 3]*[4, 5, 6]
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-325-f525a1e96937> in <module>
----> 1 [1, 2, 3]*[4, 5, 6]

TypeError: can't multiply sequence by non-int of type 'list'
```

你可以编写代码来执行列表元素之间的操作。例如，清单 7.8 演示了如何循环遍历两个列表，以创建第三个列表，其中包含多对元素的结果。`zip()` 函数用于将两个列表组合成一个元组列表，每个元组包含来自每个原始列表的元素。

## 清单 7.8 使用列表进行逐元素操作

[点击此处查看代码图像](Click here to view code image)

```python
L1 = list(range(10))
L2 = list(range(10, 0, -1))
L1
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

L2
[10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

L3 = []
for i, j in zip(L1, L2):
    L3.append(i*j)
L3
[0, 9, 16, 21, 24, 25, 24, 21, 16, 9]
```

虽然可以使用循环对列表执行逐元素操作，但使用 NumPy 数组进行此类操作要简单得多。数组默认执行逐元素操作。[清单 7.9](Listing 7.9) 演示了两个数组之间的乘法、加法和除法操作。请注意，每种情况下的操作都是在数组的元素之间进行的。

## 清单 7.9 使用数组进行逐元素操作

[点击此处查看代码图像](Click here to view code image)

```python
array1 = np.array(L1)
array2 = np.array(L2)
array1*array2
array([ 0,  9, 16, 21, 24, 25, 24, 21, 16,  9])

array1 + array2
array([10, 10, 10, 10, 10, 10, 10, 10, 10, 10])

array1 / array2
array([0.        , 0.11111111, 0.25      , 0.42857143, 0.66666667,
       1.        , 1.5       , 2.33333333, 4.        , 9.        ])
```

## 过滤值

NumPy 数组及其上构建的数据结构最常用的方面之一是能够根据你选择的条件过滤值。通过这种方式，你可以使用数组来回答关于数据的问题。

[清单 7.10](Listing 7.10) 显示了一个名为 `twod` 的整数二维数组。第二个数组 `mask` 与 `twod` 具有相同的维度，但它包含布尔值。`mask` 指定了要从 `twod` 返回哪些元素。生成的数组包含 `twod` 中那些在 `mask` 对应位置值为 `True` 的元素。

## 清单 7.10 使用布尔值进行过滤

点击此处查看代码图像

```python
twod = np.arange(21).reshape(3,7)
twod
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])

mask = np.array([[ True, False,  True,  True, False,  True, False],
                 [ True, False,  True,  True, False,  True, False],
                 [ True, False,  True,  True, False,  True, False]])
twod[mask]
array([ 0,  2,  3,  5,  7,  9, 10, 12, 14, 16, 17, 19])
```

你之前见过的返回单个布尔值的比较运算符，在与数组一起使用时会返回数组。因此，如果你对数组 `twod` 使用小于运算符 (<)，如下所示，结果将是一个数组，其中每个小于五的项对应 `True`，其余项对应 `False`：

```python
twod < 5
```

你可以将此结果用作掩码，以获取比较结果为 `True` 的值。例如，清单 7.11 创建了一个掩码，然后仅返回 `twod` 中小于 5 的值。

## 清单 7.11 使用比较进行过滤

点击此处查看代码图像

```python
mask = twod < 5
mask
array([[ True,  True,  True,  True],
       [ True, False, False, False],
       [False, False, False, False]])

twod[mask]
array([0, 1, 2, 3, 4])
```

如你所见，你可以使用比较和排序运算符轻松地从数据中提取信息。你也可以组合这些比较来创建更复杂的掩码。清单 7.12 使用 & 连接两个条件，创建一个仅对满足两个条件的项求值为 `True` 的掩码。

## 清单 7.12 使用多个比较进行过滤

点击此处查看代码图像

```python
mask = (twod < 5) & (twod%2 == 0)
mask
array([[ True, False,  True, False],
       [ True, False, False, False],
       [False, False, False, False]])

twod[mask]
array([0, 2, 4])
```

> **注意**
> 使用掩码进行过滤是你将反复使用的过程，尤其是在基于 NumPy 数组构建的 Pandas DataFrame 中。你将在[第 9 章](http://example.com)“Pandas”中学习 DataFrame。

## 视图与副本

NumPy 数组旨在高效处理大型数据集。实现这一点的方法之一是使用视图。当你对数组进行切片或过滤时，返回的数组在可能的情况下是一个视图，而不是副本。视图允许你以不同的方式查看相同的数据。重要的是要理解，每次切片或过滤时，都不会使用内存和处理能力来制作数据的副本。如果你更改视图中的值，你也会更改原始数组以及表示该项的任何其他视图中的该值。例如，[清单 7.13](http://example.com) 从数组 `data1` 中获取一个切片并将其命名为 `data2`。然后，它将 `data2` 中的值 `11` 替换为 `-1`。当你回到 `data1` 时，你可以看到原来值为 `11` 的项现在被设置为 `-1`。

## 清单 7.13 在视图中更改值

点击此处查看代码图像

```python
data1 = np.arange(24).reshape(4,6)
data1
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])

data2 = data1[:2,3:]
data2
array([[ 3,  4,  5],
       [ 9, 10, 11]])

data2[1,2] = -1
data2
array([[ 3,  4,  5],
       [ 9, 10, -1]])

data1
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, -1],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

这种行为可能导致错误和计算失误，但如果你理解它，你可以在处理大型数据集时获得一些重要的好处。如果你想更改切片或过滤操作中的数据，而不更改原始数组中的数据，你可以制作一个副本。例如，在清单 7.14 中，请注意，当副本中的项被更改时，原始数组保持不变。

## 清单 7.14 在副本中更改值

点击此处查看代码图像

```python
data1 = np.arange(24).reshape(4,6)
data1
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])

data2 = data1[:2,3:].copy()
data2
array([[ 3,  4,  5],
       [ 9, 10, 11]])

data2[1,2] = -1
data2
array([[ 3,  4,  5],
       [ 9, 10, -1]])

data1
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

## 一些数组方法

NumPy 数组具有内置方法，既可以获取统计摘要数据，也可以执行矩阵运算。[清单 7.15](Listing 7.15) 展示了生成摘要统计信息的方法。有获取最大值、最小值、总和、平均值和标准差的方法。除非指定轴，否则所有这些方法都在整个数组上产生结果。如果指定轴值为 1，则会生成一个包含每行结果的数组。如果轴值为 0，则会生成一个包含每列结果的数组。

## 清单 7.15 自省

点击此处查看代码图像

```python
data = np.arange(12).reshape(3,4)
data
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])

data.max()          # 最大值
11

data.min()          # 最小值
0

data.sum()          # 所有值的总和
66

data.mean()           # 值的平均值
5.5

data.std()             # 标准差
3.452052529534663

data.sum(axis=1)       # 每行的总和
array([ 6, 22, 38])

data.sum(axis=0)       # 每列的总和
array([12, 15, 18, 21])

data.std(axis=0)       # 每行的标准差
array([3.26598632, 3.26598632, 3.26598632, 3.26598632])

data.std(axis=1)       # 每列的标准差
array([1.11803399, 1.11803399, 1.11803399])
```

清单 7.16 演示了数组可用的一些矩阵运算。这些包括返回转置、返回矩阵乘积和返回对角线。请记住，你可以使用数组之间的乘法运算符 (*) 执行逐元素乘法。如果你想计算两个矩阵的点积，你需要使用 @ 运算符或 .dot() 方法。

## 清单 7.16 矩阵运算

点击此处查看代码图像

```python
A1 = np.arange(9).reshape(3,3)
A1
array([[0, 1, 2],
       [3, 4, 5],
       [6, 7, 8]])

A1.T                    # 转置
array([[0, 3, 6],
       [1, 4, 7],
       [2, 5, 8]])

A2 = np.ones(9).reshape(3,3)
array([[1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])

A1 @ A2          # 矩阵乘积
array([[ 3.,  3.,  3.],
       [12., 12., 12.],
       [21., 21., 21.]])

A1.dot(A2)       # 点积
array([[ 3.,  3.,  3.],
       [12., 12., 12.],
       [21., 21., 21.]])

A1.diagonal()    # 对角线
array([0, 4, 8])
```

与许多序列类型不同，数组只能包含一种数据类型。你不能有一个同时包含字符串和整数的数组。如果你不指定数据类型，NumPy 会根据数据猜测类型。清单 7.17 显示，当你从整数开始时，NumPy 将数据类型设置为 int64。你还可以通过检查 nbytes 属性看到，该数组的数据占用 800 字节的内存。

## 清单 7.17 自动设置类型

点击此处查看代码图像

```python
darray = np.arange(100)
darray
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14,
       15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30,
       31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46,
       47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62,
       63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78,
       79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94,
       95, 96, 97, 98, 99])

darray.dtype
dtype('int64')

darray.nbytes
800
```

对于较大的数据集，你可以通过显式设置数据类型来控制使用的内存量。`int8` 数据类型可以表示从 –128 到 127 的数字，因此对于 1–99 的数据集来说是足够的。你可以在创建数组时使用 `dtype` 参数设置其数据类型。清单 7.18 这样做，将数据大小减少到 100 字节。

## 清单 7.18 显式设置类型

点击此处查看代码图像

```python
darray = np.arange(100, dtype=np.int8)
darray
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14,
       15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31,
       32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48,
       49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65,
       66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82,
       83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99],
      dtype=int8)

darray.nbytes
100
```

> **注意**
> 你可以在 https://numpy.org/devdocs/user/basics.types.html 查看许多可用的 NumPy 数据类型。

因为数组只能存储一种数据类型，所以你不能插入无法转换为该数据类型的数据。例如，如果你尝试向 `int8` 数组添加一个字符串，你会得到一个错误：

点击此处查看代码图像

```python
darray[14] = 'a'
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-10-123456789012> in <module>
----> 1 darray[14] = 'a'

ValueError: invalid literal for int() with base 10: 'a'
```

## NumPy 数组类型与广播

一个微妙的错误发生在向数组添加比其数据类型更细粒度的数据时；这可能导致数据丢失。例如，假设你将浮点数 0.5 添加到 int8 数组：

```
darray[14] = 0.5
```

浮点数 0.5 被转换为整数，结果为 0：

```
darray[14]
0
```

如你所见，在决定最佳数据类型时，理解你的数据非常重要。

## 广播

你可以对不同维度的数组执行操作。当维度相同，或者至少一个数组的维度为 1 时，可以进行操作。清单 7.19 以三种不同方式将 1 添加到数组 A1 的每个元素：首先使用一个维度相同 (3, 3) 的全 1 数组，然后使用一个维度为 (1, 3) 的数组，最后直接使用整数 1。

### 清单 7.19 **广播**

[点击此处查看代码图片](http://example.com)

```
A1 = np.array([[1,2,3],
               [4,5,6],
               [7,8,9]])

A2 = np.array([[1,1,1],
               [1,1,1],
               [1,1,1]])
```

```
A1 + A2
array([[ 2,  3,  4],
       [ 5,  6,  7],
       [ 8,  9, 10]])
```

```
A2 = np.array([1,1,1])
A1 + A2
array([[ 2,  3,  4],
       [ 5,  6,  7],
       [ 8,  9, 10]])
```

```
A1 + 1
array([[ 2,  3,  4],
       [ 5,  6,  7],
       [ 8,  9, 10]])
```

在所有三种情况下，结果都是相同的：一个维度为 (3, 3) 的数组。这被称为*广播*，因为维度为 1 的维度会被扩展以适应更高的维度。因此，如果你对维度为 (1, 3, 4, 4) 和 (5, 3, 4, 1) 的数组执行操作，结果数组的维度将是 (5, 3, 4, 4)。广播不适用于维度不同且不为 1 的情况。

清单 7.20 对维度为 (2, 1, 5) 和 (2, 7, 1) 的数组执行操作。结果数组的维度为 (2, 7, 5)。

### 清单 7.20 **扩展维度**

点击此处查看代码图片

```
A4 = np.arange(10).reshape(2,1,5)
A4
array([[[0, 1, 2, 3, 4]],
       [[5, 6, 7, 8, 9]]])
```

```
A5 = np.arange(14).reshape(2,7,1)
A5
array([[[ 0],
        [ 1],
        [ 2],
        [ 3],
        [ 4],
        [ 5],
        [ 6]],
       [[ 7],
        [ 8],
        [ 9],
        [10],
        [11],
        [12],
        [13]]])
```

```
A6 = A4 - A5
A6
array([[[ 0,  1,  2,  3,  4],
        [-1,  0,  1,  2,  3],
        [-2, -1,  0,  1,  2],
        [-3, -2, -1,  0,  1],
        [-4, -3, -2, -1,  0],
        [-5, -4, -3, -2, -1],
        [-6, -5, -4, -3, -2]],
       [[-2, -1,  0,  1,  2],
        [-3, -2, -1,  0,  1],
        [-4, -3, -2, -1,  0],
        [-5, -4, -3, -2, -1],
        [-6, -5, -4, -3, -2],
        [-7, -6, -5, -4, -3],
        [-8, -7, -6, -5, -4]]])
A6.shape
(2, 7, 5)
```

## NumPy 数学

除了 NumPy 数组，NumPy 库还提供了许多数学函数，包括三角函数、对数函数和算术函数。这些函数旨在与 NumPy 数组一起使用，并且经常与其他库中的数据类型结合使用。本节将快速介绍 NumPy 多项式。

NumPy 提供了 `poly1d` 类来建模一维多项式。要使用这个类，你需要从 NumPy 中导入它：

```
from numpy import poly1d
```

然后创建一个多项式对象，将系数作为参数传入：

```
poly1d((4,5))
poly1d([4, 5])
```

如果你打印一个 `poly1d` 对象，它会显示多项式的表示形式：

点击此处查看代码图片

```
c = poly1d([4,3,2,1])
print(c)
      3     2
4 x + 3 x + 2 x + 1
```

如果第二个参数传入 `True`，则第一个参数被解释为根而不是系数。以下示例建模了由计算 (x - 4)(x - 3)(x - 2)(x - 1) 得到的多项式：

点击此处查看代码图片

```
r = poly1d([4,3,2,1], True)
print(r)
      4       3       2
1 x - 10 x + 35 x - 50 x + 24
```

你可以通过将 x 值作为参数传递给对象本身来求值多项式。例如，你可以对 x 等于 5 的值求值前面的多项式：

```
r(5)
24.0
```

`poly1d` 类允许你在多项式之间执行操作，例如加法和乘法。它还通过特殊的类方法提供多项式功能。清单 7.21 演示了在多项式中使用这个类。

### 清单 7.21 **多项式**

点击此处查看代码图片

```
p1 = poly1d((2,3))
print(p1)
2 x + 3

p2 = poly1d((1,2,3))
print(p2)
2
1 x + 2 x + 3

print(p2*p1)       # 乘法多项式
3       2
2 x + 7 x + 12 x + 9

print(p2.deriv())  # 求导
2 x + 2

print(p2.integ())  # 返回反导数
3       2
0.3333 x + 1 x + 3 x
```

`poly1d` 类只是 NumPy 工具包中提供的众多专业数学工具之一。这些工具与你将在后续章节中学到的许多其他专业工具结合使用。

## 总结

第三方库 NumPy 是在 Python 中进行数据科学工作的主力。即使你不直接使用 NumPy 数组，你也会遇到它们，因为它们是许多其他库的构建块。像 SciPy 和 Pandas 这样的库直接建立在 NumPy 数组之上。NumPy 数组可以有多种维度和数据类型。你可以通过控制它们的数据类型来调整它们以控制内存消耗。它们旨在高效处理大型数据集。

## 问题

1.  列出 NumPy 数组和 Python 列表之间的三个区别。
2.  给定以下代码，你期望 d2 的最终值是什么？

点击此处查看代码图片

```
d1 = np.array([[0, 1, 3],
               [4, 2, 9]])
d2 = d1[:, 1:]
```

3.  给定以下代码，你期望 d1[0,2] 的最终值是什么？

点击此处查看代码图片

```
d1 = np.array([[0, 1, 3],
               [4, 2, 9]])
d2 = d1[:, 1:]
d2[0,1] = 0
```

4.  如果你添加两个维度为 (1, 2, 3) 和 (5, 2, 1) 的数组，结果数组的维度将是什么？
5.  使用 poly1d 类建模以下多项式：

```
4       3       2
6 x + 2 x + 5 x + x - 10
```

# 8 SciPy

> > 大多数人使用统计就像醉汉使用灯柱；更多是为了支撑而非照明。
>
> — 安德鲁·朗

## 本章内容

- NumPy 数学
- SciPy 简介
- `scipy.misc` 子模块
- `scipy.special` 子模块
- `scipy.stats` 子模块

第 7 章“NumPy”涵盖了 NumPy 数组，它们是许多与数据科学相关的库的基础构建块。本章介绍 SciPy 库，这是一个用于数学、科学和工程的库。

## SciPy 概述

SciPy 库是一个建立在 NumPy 之上的包集合，为科学计算提供工具。它包括处理优化、傅里叶变换、信号处理、线性代数、图像处理和统计等的子模块。本章涉及三个子模块：`scipy.misc` 子模块、`scipy.special` 子模块和 `scipy.stats`，后者对数据科学最有用。

本章还使用 `matplotlib` 库进行一些示例。它具有用于多种图表类型以及图像的可视化功能。导入其绘图库的惯例是将其导入为 `plt`：

```
import matplotlib.pyplot as plt
```

## `scipy.misc` 子模块

`scipy.misc` 子模块包含在其他地方没有归属的函数。这个模块中一个有趣的函数是 `scipy.misc.face()`，可以通过以下代码运行：

点击此处查看代码图片

```
from scipy import misc
import matplotlib.pyplot as plt
face = misc.face()
plt.imshow(face)
plt.show()
```

你可以自己尝试生成输出。

`ascent` 函数返回一个可供使用和演示的灰度图像。如果你调用 `ascent()`，结果是一个二维 NumPy 数组：

点击此处查看代码图片

```
a = misc.ascent()
print(a)
[[ 83  83  83 ... 117 117 117]
 [ 82  82  83 ... 117 117 117]
 [ 80  81  83 ... 117 117 117]
 ...
 [178 178 178 ...  57  59  57]
 [178 178 178 ...  56  57  57]
 [178 178 178 ...  57  57  58]]
```

如果你将这个数组传递给 `matplotlib` 绘图对象，你会看到图 8.1 中显示的图像：

```
plt.imshow(a)
plt.show()
```

## `scipy.special` 子模块

`scipy.special` 子模块包含用于数学物理的实用工具。它包括艾里函数、椭圆函数、贝塞尔函数、斯特鲁夫函数等等。这些函数大多支持广播机制，并与 NumPy 数组兼容。要使用这些函数，你只需从 SciPy 中导入 `scipy.special` 并直接调用函数。例如，你可以使用 `special.factorial()` 函数计算一个数的阶乘：

```python
from scipy import special
special.factorial(3)
6.0
```

你可以按如下方式计算组合数或排列数：

```python
special.comb(10, 2)
45.0

special.perm(10, 2)
90.0
```

此示例展示了从10个项目中每次选择2个的情况。

> **注意**
>
> `scipy.special` 有一个 `scipy.stats` 子模块，但它并非设计用于直接使用。相反，你应该使用 `scipy.stats` 子模块来满足你的统计需求。接下来将讨论这个子模块。

## `scipy.stats` 子模块

`scipy.stats` 子模块提供了概率分布和统计函数。以下部分将介绍该子模块中提供的几种分布。

### 离散分布

SciPy 提供了一些共享一些通用方法的离散分布。清单 8.2 使用二项分布演示了这些通用方法。二项分布涉及一定数量的试验，每次试验都有成功或失败的结果。

#### 清单 8.2 **二项分布**

[点击此处查看代码图像](http://example.com)

```python
from scipy import stats
B = stats.binom(20, 0.3) # 定义一个由20次试验和30%成功概率组成的二项分布

B.pmf(2) # 概率质量函数（样本等于2的概率）
0.02784587252426866

B.cdf(4) # 累积分布函数（样本小于4的概率）
0.2375077788776017

B.mean # 分布的均值
6.0

B.var()# 分布的方差
4.199999999999999

B.std()# 分布的标准差
2.0493901531919194

B.rvs()# 从分布中获取一个随机样本
5

B.rvs(15) # 获取15个随机样本
array([ 2, 8, 6, 3, 5, 5, 10, 7, 5, 10, 5, 5, 5, 2, 6])
```

如果你取一个足够大的随机样本：

[点击此处查看代码图像](http://example.com)

```python
rvs = B.rvs(size=100000)
rvs
array([11, 4, 4, ..., 7, 6, 8])
```

你可以使用 `matplotlib` 来绘制它，以了解其形状（参见[图 8.2](#figure-8-2-binomial-distribution)）：

[点击此处查看代码图像](#)

```python
import matplotlib.pyplot as plt
plt.hist(rvs)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_165_0.png)

图 8.2 二项分布

[图 8.2](#figure-8-2-binomial-distribution) 中分布底部的数字代表每次20次试验实验中的成功次数。你可以看到，20次中成功6次是最常见的结果，这与30%的成功率相符。

`scipy.stats` 子模块中建模的另一种分布是泊松分布。该分布模拟在某个时间范围内发生一定数量的独立事件的概率。分布的形状由其均值控制，你可以使用 mu 关键字来设置。例如，较低的均值（如3）会使分布向左偏斜，如图 8.3 所示：

[点击此处查看代码图像](#)

```python
P = stats.poisson(mu=3)
rvs = P.rvs(size=10000)
rvs
array([4, 4, 2, ..., 1, 0, 2])

plt.hist(rvs)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_166_0.png)

图 8.3 向左偏斜的泊松分布

较高的均值（如15）会将分布推向右侧，如图 8.4 所示：

[点击此处查看代码图像](#)

```python
P = stats.poisson(mu=15)
rvs = P.rvs(size=100000)
plt.hist(rvs)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_167_0.png)

图 8.4 向右偏斜的泊松分布

`scipy.stats` 子模块中建模的其他离散分布包括贝塔-二项分布、玻尔兹曼（截断普朗克）分布、普朗克（离散指数）分布、几何分布、超几何分布、对数分布和尤尔-西蒙分布等。在撰写本文时，`scipy.stats` 子模块中共有14种分布。

### 连续分布

`scipy.stats` 子模块包含的连续分布远多于离散分布；截至撰写本文时，它有87种连续分布。这些分布都接受位置（`loc`）和尺度（`scale`）参数。它们默认位置为0，尺度为1.0。

一种建模的连续分布是正态分布，你可能熟悉它被称为钟形曲线。在这个对称分布中，一半的数据位于均值左侧，一半位于右侧。以下是如何使用默认位置和尺度创建正态分布：

[点击此处查看代码图像](http://example.com)

```python
N = stats.norm()
rvs = N.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

图 8.5 显示了绘制的此分布。

![](img/86f551ae9cff57859ba8112f9079d7ba_169_0.png)

图 8.5 钟形曲线

你可以看到分布以0为中心，大致范围在-4到4之间。图 8.6 显示了创建第二个正态分布的效果——这次将位置设置为30，尺度设置为50：

[点击此处查看代码图像](http://example.com)

```python
N1 = stats.norm(loc=30, scale=50)
rvs = N1.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_170_0.png)

图 8.6 偏移的钟形曲线

请注意，分布现在以30为中心，并且涵盖了更宽的数字范围。连续分布共享一些通用函数，这些函数在清单 8.3 中建模。请注意，此清单使用了第二个具有偏移位置和更大标准差的正态分布。

#### 清单 8.3 **正态分布**

[点击此处查看代码图像](link)

```python
N1 = stats.norm(loc=30, scale=50)
N1.mean() # 分布的均值，与 loc 值匹配
30.0

N1.pdf(4) # 概率密度函数
0.006969850255179491

N1.cdf(2) # 累积分布函数
0.28773971884902705

N1.rvs() # 一个随机样本
171.55168607574785

N1.var() # 方差
2500.0

N1.median()# 中位数
30.0

N1.std() # 标准差
50.0
```

> **注意**
>
> 如果你尝试此处显示的示例，由于随机数生成，你的某些值可能有所不同。

以下连续分布是指数分布，其特点是指数变化的曲线，向上或向下（参见图 8.7）：

[点击此处查看代码图像](http://example.com)

```python
E = stats.expon()
rvs = E.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_172_0.png)

图 8.7 指数变化分布

你可以看到[图 8.7](#) 显示了一条你期望从指数函数中看到的曲线。以下是均匀分布，它具有恒定的概率，也称为矩形分布：

[点击此处查看代码图像](#)

```python
U = stats.uniform()
rvs = U.rvs(size=10000)
rvs

array([8.24645026e-01, 5.02358065e-01, 4.95390940e-01, ...,
       8.63031657e-01, 1.05270200e-04, 1.03627699e-01])

plt.hist(rvs, bins=1000)
plt.show()
```

此分布在一个设定的范围内提供均匀的概率。其图表如[图 8.8](#) 所示。

![](img/86f551ae9cff57859ba8112f9079d7ba_173_0.png)

图 8.8 均匀分布

## 总结

NumPy 和 SciPy 库都提供了解决复杂数学问题的实用工具。这两个库涵盖了非常广泛和深入的资源，已有专门的书籍致力于它们的应用。你只看到了众多功能中的一小部分。当你着手解决或建模复杂数学问题时，这些库应该是你首先查阅的地方。

## 问题

1.  使用 `scipy.stats` 子模块来建模一个均值为15的正态分布。
2.  从问题1中建模的分布中生成25个随机样本。
3.  哪个 scipy 子模块包含为数学物理设计的工具？
4.  离散分布提供了什么方法来计算其标准差？

# 9 Pandas

> 澄清一下，是*添加*数据。
>
> 爱德华·R·塔夫特

## 本章内容

- Pandas DataFrame 简介
- 创建 DataFrame
- DataFrame 检查
- 访问数据
- 操作 DataFrame
- 操作 DataFrame 数据

Pandas DataFrame 构建在 NumPy 数组之上，可能是最常用的数据结构。DataFrame 就像是代码中功能增强的电子表格。它们是数据科学中使用的主要工具之一。本章将介绍创建 DataFrame、操作 DataFrame、访问 DataFrame 中的数据以及操作这些数据。

## 关于 DataFrame

Pandas DataFrame 与电子表格类似，由列和行组成。每一列都是一个 `pandas.Series` 对象。DataFrame 在某些方面类似于带有列标签和索引的二维 NumPy 数组。然而，与 NumPy 数组不同的是，DataFrame 可以包含不同的数据类型。你可以将 `pandas.Series` 对象视为带有标签的一维 NumPy 数组。`pandas.Series` 对象与 NumPy 数组一样，只能包含一种数据类型。`pandas.Series` 对象可以使用许多你在数组中见过的相同方法，例如 `min()`、`max()`、`mean()` 和 `median()`。

通常的惯例是导入 Pandas 包并使用别名 `pd`：

```python
import pandas as pd
```

## 创建 DataFrame

你可以从多种来源的数据创建 DataFrame，包括字典和列表，更常见的是通过读取文件。你可以使用 `DataFrame` 构造函数创建一个空的 DataFrame：

```python
df = pd.DataFrame()
print(df)
```

```
Empty DataFrame
Columns: []
Index: []
```

不过，作为最佳实践，DataFrame 应该用数据进行初始化。

### 从字典创建 DataFrame

你可以从字典列表或字典创建 DataFrame，其中每个键是一个列标签，该键的值保存该列的数据。清单 9.1 展示了如何通过为每一列创建数据列表，然后创建一个以列名为键、这些列表为值的字典来创建 DataFrame。该清单展示了如何将此字典传递给 `DataFrame` 构造函数来构建 DataFrame。

**清单 9.1 从字典创建 DataFrame**

```python
first_names = ['shanda', 'rolly', 'molly', 'frank',
              'rip', 'steven', 'gwen', 'arthur']

last_names = ['smith', 'brocker', 'stein', 'bach',
              'spencer', 'de wilde', 'mason', 'davis']

ages = [43, 23, 78, 56, 26, 14, 46, 92]
data = {'first':first_names,
        'last':last_names,
        'ages':ages}

participants = pd.DataFrame(data)
```

生成的 DataFrame `participants` 在 Colab 或 Jupyter notebook 中如下所示：

| | first | last | ages |
|---|---|---|---|
| 0 | shanda | smith | 43 |
| 1 | rolly | brocker | 23 |
| 2 | molly | stein | 78 |
| 3 | frank | bach | 56 |
| 4 | rip | spencer | 26 |
| 5 | steven | de wilde | 14 |
| 6 | gwen | mason | 46 |
| 7 | arthur | davis | 92 |

> **注意**
> 在本章中，代码示例生成的 DataFrame 表格将在代码之后以表格形式呈现。

你可以看到顶部的列标签、每一行中的数据以及左侧的索引标签。

### 从列表的列表创建 DataFrame

你可以创建一个列表的列表，其中每个子列表包含一行的数据，按列的顺序排列：

```python
data = [["shanda", "smith", 43],
        ["rolly", "brocker", 23],
        ["molly", "stein", 78],
        ["frank", "bach", 56],
        ["rip", "spencer", 26],
        ["steven", "de wilde", 14],
        ["gwen", "mason", 46],
        ["arthur", "davis", 92]]
```

然后你可以将其用作 data 参数：

```python
participants = pd.DataFrame(data)
participants
```

你会得到与从字典创建 DataFrame 相同的结果：

| | 0 | 1 | 2 |
|---|---|---|---|
| 0 | shanda | smith | 43 |
| 1 | rolly | brocker | 23 |
| 2 | molly | stein | 78 |
| 3 | frank | bach | 56 |
| 4 | rip | spencer | 26 |
| 5 | steven | de wilde | 14 |
| 6 | gwen | mason | 46 |
| 7 | arthur | davis | 92 |

请注意，生成的 DataFrame 是用整数列名创建的。这是在未提供列名时的默认行为。你可以显式地提供一个字符串列表作为列名：

```python
column_names = ['first', 'last', 'ages']
```

类似地，你可以提供一个列表作为索引标签：

```python
index_labels = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
```

然后在初始化时使用 `columns` 和 `index` 参数来使用这些标签：

```python
participants = pd.DataFrame(data,
                           columns=column_names,
                           index=index_labels)
```

| | first | last | ages |
|---|---|---|---|
| a | shanda | smith | 43 |
| b | rolly | brocker | 23 |
| c | molly | stein | 78 |
| d | frank | bach | 56 |
| e | rip | spencer | 26 |
| f | steven | de wilde | 14 |
| g | gwen | mason | 46 |
| h | arthur | davis | 92 |

### 从文件创建 DataFrame

虽然从字典和列表创建 DataFrame 是可行的，但绝大多数情况下，你会从现有数据源创建 DataFrame。文件是这些数据源中最常见的。Pandas 提供了从多种常见文件类型创建 DataFrame 的函数，包括 CSV、Excel、HTML、JSON 和 SQL 数据库连接。

假设你想从 FiveThirtyEight 网站 [https://data.fivethirtyeight.com](https://data.fivethirtyeight.com) 下载一个 CSV 文件，位于数据集 `college_majors` 下。解压并将 CSV 文件上传到 Colab 后，你只需将其路径提供给 Pandas 的 `read_csv` 函数即可打开它：

```python
college_majors = pd.read_csv('/content/all-ages.csv')
college_majors
```

| Major | Major_category | Total | Unemployment_rate |
|---|---|---|---|
| 0 GENERAL AGRICULTURE | Agriculture & Natural Resources | 128148 | 0.026147 |
| 1 AGRICULTURE PRODUCTION AND MANAGEMENT | Agriculture & Natural Resources | 95326 | 0.028636 |
| 2 AGRICULTURAL ECONOMICS | Agriculture & Natural Resources | 33955 | 0.030248 |
| ... | ... | ... | ... |
| 170 MISCELLANEOUS BUSINESS & MEDICAL ADMINISTRATION | Business | 102753 | 0.052679 |
| 171 HISTORY | Humanities & Liberal Arts | 712509 | 0.065851 |
| 172 UNITED STATES HISTORY | Humanities & Liberal Arts | 17746 | 0.073500 |

Pandas 使用 CSV 文件中的数据来确定列标签和列类型。

## 与 DataFrame 数据交互

一旦你将数据加载到 DataFrame 中，你就应该查看一下它。Pandas 提供了多种访问 DataFrame 中数据的方法。你可以按行、列、单个单元格或这些的某种组合来查看数据。你也可以根据其值提取数据。

> **注意**
> 当我第一次加载不熟悉的数据时，我首先会查看前几行，并检查数据的摘要统计信息。查看 DataFrame 的前几行让我对新数据的样子有个概念，并让我确认数据是否符合预期。

### 头部和尾部

要查看 DataFrame 的前几行，你可以使用 `head` 方法，它返回前五行：

```python
college_majors.head()
```

| Major | Major_category | Total | Unemployment_rate |
|---|---|---|---|
| 0 GENERAL AGRICULTURE | Agriculture & Natural Resources | 128148 | 0.026147 |
| 1 AGRICULTURE PRODUCTION AND MANAGEMENT | Agriculture & Natural Resources | 95326 | 0.028636 |

| 专业 | 专业类别 | 总人数 | 失业率 |
|---|---|---|---|
| 农业经济学 | 农业与自然资源 | 33955 | 0.030248 |
| 动物科学 | 农业与自然资源 | 103549 | 0.042679 |
| 食品科学 | 农业与自然资源 | 24280 | 0.049188 |

`head` 方法接受一个可选参数，用于指定要返回的行数。你可以这样指定返回前三行：

```
college_majors.head(3)
```

| 专业 | 专业类别 | 总人数 | 失业率 |
|---|---|---|---|
| 普通农业学 | 农业与自然资源 | 128148 | 0.026147 |
| 农业生产与管理 | 农业与自然资源 | 95326 | 0.028636 |
| 农业经济学 | 农业与自然资源 | 33955 | 0.030248 |

`tail` 方法的工作方式与 `head` 类似，但返回的是底部的行。它也接受一个可选参数来指定要返回的行数：

```
college_majors.tail()
```

| 专业 | 专业类别 | 总人数 | 失业率 |
|---|---|---|---|
| 酒店管理 | 商学 | 200854 | 0.051447 |

| | 专业 | 专业类别 | 总人数 | 失业率 |
|---|---|---|---|---|
| 169 | 管理信息系统与统计学 | 商学 | 156673 | 0.043977 |
| 170 | 杂项商业与医疗管理 | 商学 | 102753 | 0.052679 |
| 171 | 历史学 | 人文与文科 | 712509 | 0.065851 |
| 172 | 美国历史 | 人文与文科 | 17746 | 0.073500 |

## 描述性统计

在使用 `head` 或 `tail` 初步查看了数据框的一些行，并使用 `describe` 了解了数据的大致形态后，你可以开始查看数据以及各个列、行或单元格。

这是本章前面提到的 `participants` 数据框：

```
participants
```

| | 名 | 姓 | 年龄 |
|---|---|---|---|
| **a** | shanda | smith | 43 |
| **b** | rolly | brocker | 23 |
| **c** | molly | stein | 78 |
| **d** | frank | bach | 56 |
| **e** | rip | spencer | 26 |
| **f** | steven | de wilde | 14 |
| **g** | gwen | mason | 46 |
| **h** | arthur | davis | 92 |

## 方括号语法

要在 Pandas 数据框中访问列或行，你需要使用方括号语法。这种语法非常适合在交互式会话中探索和操作数据，使用它是一种最佳实践。

要访问单个列，你需要在方括号中提供列名作为参数，就像使用字典键一样：

点击此处查看代码图片

```
participants['first']
a    shanda
b    rolly
c    molly
d    frank
e    rip
f    steven
g    gwen
h    arthur
Name: first, dtype: object
```

你可以看到，这会返回该列的数据及其索引、标签和数据类型。如果列名不包含破折号或特殊字符，并且列名与数据框的现有属性不同，你可以将列作为属性来访问。

例如，访问 `ages` 列的方法如下：

点击此处查看代码图片

```
participants.ages
a    43
b    23
c    78
d    56
e    26
f    14
g    46
h    92
Name: ages, dtype: int64
```

对于 `first` 或 `last` 这样的列，这种方法将不起作用，因为它们已经是数据框的属性。

要访问多个列，你需要将列标签指定为一个列表：

点击此处查看代码图片

```
participants[['last', 'first']]
```

| | 姓 | 名 |
|---|---|---|
| **a** | smith | shanda |
| **b** | brocker | rolly |
| **c** | stein | molly |
| **d** | bach | frank |
| **e** | spencer | rip |
| **f** | de wilde | steven |
| **g** | mason | gwen |

这会返回一个只包含所请求列的数据框。

方括号语法是重载的，允许你同时获取行和列。要指定行，你需要使用切片作为参数。如果切片使用整数，那么这些整数代表要返回的行号。例如，要返回数据框 `participants` 的第 3、4 和 5 行，你可以使用切片 `3:6`：

```
participants[3:6]
```

| | **名** | **姓** | **年龄** |
|---|---|---|---|
| **d** | frank | bach | 56 |
| **e** | rip | spencer | 26 |
| **f** | steven | de wilde | 14 |

你也可以使用索引标签进行切片。当你使用标签切片时，最后一个值会被包含在内。因此，要获取 a、b 和 c 行，你可以使用 `a:c` 进行切片：

```
participants['a':'c']
```

| | **名** | **姓** | **年龄** |
|---|---|---|---|
| **a** | shanda | smith | 43 |
| **b** | rolly | brocker | 23 |
| **c** | molly | stein | 78 |

## 通过标签进行优化访问

使用 `loc` 索引器，你可以提供一个标签，系统将返回该行的值。例如，要获取标签为 `c` 的行的值，你只需将 `c` 作为参数提供：

```
participants.loc['c']
first     molly
last      stein
ages         78
Name: c, dtype: object
```

你可以提供一个标签切片，并且同样，最后一个标签会被包含在内：

```
participants.loc['c':'f']
```

| | first | last | ages |
|---|---|---|---|
| **c** | molly | stein | 78 |
| **d** | frank | bach | 56 |
| **e** | rip | spencer | 26 |
| **f** | steven | de wilde | 14 |

或者，你可以提供一个布尔值序列：

```
mask = [False, True, True, False, False, True, False, False]
participants.loc[mask]
```

| | first | last | ages |
|---|---|---|---|
| **b** | rolly | brocker | 23 |
| **c** | molly | stein | 78 |
| **f** | steven | de wilde | 14 |

一个可选的第二个参数可以指定要返回哪些列。例如，如果你想返回 `first` 列的所有行，你可以用一个切片指定所有行，一个逗号，以及列标签：

```
participants.loc[:, 'first']
a    shanda
b      rolly
c       molly
d       frank
e         rip
f     steven
g        gwen
h      arthur
Name: first, dtype: object
```

你可以提供一个列标签列表：

```
participants.loc[:'c', ['ages', 'last']]
```

| | ages | last |
|---|---|---|
| **a** | 43 | smith |
| **b** | 23 | brocker |
| **c** | 78 | stein |

或者，你可以提供一个布尔值列表：

```
participants.loc[:'c', [False, True, True]]
```

| | last | ages |
|---|---|---|
| **a** | smith | 43 |
| **b** | brocker | 23 |
| **c** | stein | 78 |

## 通过索引位置进行优化访问

`iloc` 索引器使你能够使用索引位置来选择行和列。正如你之前在方括号中看到的，你可以使用单个值来指定单行：

```
participants.iloc[3]
first       frank
last         bach
ages          56

Name: d, dtype: object
```

或者，你可以使用切片来指定多行：

```
participants.iloc[1:4]
```

| | first | last | ages |
|---|---|---|---|
| **b** | rolly | brocker | 23 |
| **c** | molly | stein | 78 |
| **d** | frank | bach | 56 |

你可以选择性地使用第二个切片来指定要返回的列：

```
participants.iloc[1:4, :2]
```

| | first | last |
|---|---|---|
| **b** | rolly | brocker |
| **c** | molly | stein |
| **d** | frank | bach |

## 掩码与过滤

DataFrame 的一个强大功能是能够基于值来选择数据。你可以将比较运算符与列一起使用，以查看哪些值满足某些条件。例如，如果你想查看 `college_majors` DataFrame 中哪些行的 `Major_category` 列的值为 `Humanities & Liberal Arts`，你可以使用相等运算符 (`==`)：

```
college_majors.Major_category == 'Humanities & Liberal Arts'
0        False
1        False
2        False
3        False
        ...
169      False
170      False
171       True
172       True
Name: Major_category, Length: 173, dtype: bool
```

这会产生一个 `pandas.Series` 对象，其中对于每个匹配条件的行都包含 `True`。一系列布尔值本身意义有限，但真正的威力在于你将其与索引器结合以过滤结果。请记住，`loc` 会返回输入序列中每个 `True` 值对应的行。你可以基于比较运算符和行来创建一个条件，例如，这里展示了大于运算符和 `Total` 行：

```
total_mask = college_majors.loc[:, 'Total'] > 1200000
```

你可以将结果用作掩码，仅选择满足此条件的行：

```
top_majors = college_majors.loc[total_mask]
top_majors
```

| Major | Major_category | Total | Unemployment_rate |
|---|---|---|---|
| 2 GENERAL EDUCATION | Education | 1438867 | 0.043904 |
| 2 ELEMENTARY EDUCATION | Education | 1446701 | 0.038359 |
| 1 PSYCHOLOGY | Psychology & Social Work | 1484075 | 0.069667 |
| 1 NURSING | Health | 1769892 | 0.026797 |
| 1 GENERAL BUSINESS | Business | 2148712 | 0.051378 |
| 1 ACCOUNTING | Business | 1779219 | 0.053415 |
| 1 BUSINESS MANAGEMENT AND ADMINISTRATION | Business | 3123510 | 0.058865 |

你可以使用 `min()` 方法来检查生成的 DataFrame 是否满足条件：

```
top_majors.Total.min()
1438867
```

现在，假设你想查看哪些专业类别的失业率最低。你可以在单个列上使用 `describe`，也可以在整个 DataFrame 上使用。例如，如果你在 `Unemployment_rate` 列上使用 `describe`，你可以看到最低百分位数的最高值为 0.046261：

```
college_majors.Unemployment_rate.describe()
count    173.000000
mean       0.057355
std        0.019177
min         0.000000
25%         0.046261
50%         0.054719
75%         0.069043
max         0.156147
Name: Unemployment_rate, dtype: float64
```

你可以为所有失业率小于或等于此值的行创建一个掩码：

```
employ_rate_mask = college_majors.loc[:, 'Unemployment_rate'] <= 0.046261
```

然后你可以使用此掩码来生成仅包含这些行的 DataFrame：

```
employ_rate_majors = college_majors.loc[employ_rate_mask]
```

接着，你可以使用 `pandas.Series` 对象的 `unique` 方法来查看生成的 DataFrame 中包含哪些专业类别：

```
employ_rate_majors.Major_category.unique()
array(['Agriculture & Natural Resources', 'Education',
       'Engineering',
       'Biology & Life Science', 'Computers & Mathematics',
       'Humanities & Liberal Arts', 'Physical Sciences',
       'Health',
       'Business'], dtype=object)
```

所有这些类别都至少有一行的就业率满足条件。

## Pandas 布尔运算符

你可以将三个布尔运算符 AND (&)、OR (|) 和 NOT (~) 与你的条件结果一起使用。你可以使用 & 或 | 来组合条件并创建更复杂的条件。你可以使用 ~ 来创建一个与你的条件相反的掩码。

例如，你可以使用 AND 基于之前的掩码创建一个新的掩码，以查看最受欢迎的专业中哪些专业类别的失业率较低。为此，你在现有的掩码之间使用 & 运算符来生成一个新的掩码：

```
total_rate_mask = employ_rate_mask & total_mask
total_rate_mask
0        False
1        False
2        False
3        False
4        False
...
168      False
169      False
170      False
171      False
172      False
Length: 173, dtype: bool
```

通过查看生成的 DataFrame，你可以看到最受欢迎的专业中哪些专业的失业率最低：

```
college_majors.loc[total_rate_mask]
```

| Major | Major_category | Total | Unemployment_rate |
| :--- | :--- | :--- | :--- |
| 25 GENERAL EDUCATION | Education | 1438867 | 0.043904 |
| 28 ELEMENTARY EDUCATION | Education | 1446701 | 0.038359 |
| 15 NURSING | Health | 1769892 | 0.026797 |

你可以将 `~` 运算符与就业率掩码结合使用，创建一个所有行就业率都高于最低百分位数的 DataFrame：

```python
lower_rate_mask = ~employ_rate_mask
lower_rate_majors = college_majors.loc[lower_rate_mask]
```

你可以通过使用 `Unemployment_rate` 列的 `min` 方法来验证此操作，查看其是否高于最低百分位数的最高比率：

```python
lower_rate_majors.Unemployment_rate.min()
0.046261360999999994
```

要选择所有符合热门专业条件或就业率条件的行，你可以使用 `|` 运算符：

```python
college_majors.loc[total_mask | employ_rate_mask]
```

生成的 DataFrame 包含所有符合任一条件的行。

## 操作 DataFrame

一旦你将所需数据放入 DataFrame，你可能想要修改它。你可以重命名列或索引，添加新的列和行，以及删除列和行。

使用 DataFrame 的 `rename` 方法可以轻松更改列的标签。以下是如何使用 DataFrame 的 `columns` 属性查看当前列名：

```python
participants.columns
Index(['first', 'last', 'ages'], dtype='object')
```

然后，你可以通过提供一个将每个旧列名映射到新列名的字典来重命名你选择的列。例如，以下是如何将列 `ages` 的标签更改为 `Age`：

```python
participants.rename(columns={'ages': 'Age'})
```

| | first | last | Age |
|---|---|---|---|
| **a** | shanda | smith | 43 |
| **b** | rolly | brocker | 23 |
| **c** | molly | stein | 78 |
| **d** | frank | bach | 56 |
| **e** | rip | spencer | 26 |
| **f** | steven | de wilde | 14 |
| **g** | gwen | mason | 46 |
| **h** | arthur | davis | 92 |

默认情况下，`rename` 方法返回一个使用新列标签的新 DataFrame。因此，如果你再次检查原始 DataFrame 的列名，你会看到旧的列名：

```python
participants.columns
Index(['first', 'last', 'ages'], dtype='object')
```

许多 DataFrame 方法都是这样工作的（保留原始状态）。其中许多方法提供了一个可选的 `inplace` 参数，如果设置为 `True`，则会更改原始 DataFrame：

```python
participants.rename(columns={'ages':'Age'}, inplace=True)
```

```python
participants.columns
Index(['first', 'last', 'Age'], dtype='object')
```

你可以使用索引器语法创建新列。为此，你只需像访问已存在的列一样使用索引器和引用的值来访问该列：

```python
participants['Zip Code'] = [94702, 97402, 94223, 94705,
                            97503, 94705, 94111, 95333]
participants
```

| | first | last | Age | Zip Code |
|---|---|---|---|---|
| **a** | shanda | smith | 43 | 94702 |
| **b** | rolly | brocker | 23 | 97402 |
| **c** | molly | stein | 78 | 94223 |
| **d** | frank | bach | 99 | 94705 |
| **e** | rip | spencer | 26 | 97503 |
| **f** | steven | de wilde | 14 | 94705 |
| **g** | gwen | mason | 46 | 94111 |
| **h** | arthur | davis | 92 | 95333 |

你可以使用列之间的操作（如字符串加法）来为新列创建值。如果你决定要添加一个包含参与者全名的列，你可以从现有的名字和姓氏列中构建这些值：

```python
participants['Full Name'] = ( participants.loc[:, 'first'] +
                            participants.loc[:, 'last'] )
participants
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| **a** | shanda | smith | 43 | 94702 | shandasmith |
| **b** | rolly | brocker | 23 | 97402 | rollybrocker |
| **c** | molly | stein | 78 | 94223 | mollystein |
| **d** | frank | bach | 99 | 94705 | frankbach |
| **e** | rip | spencer | 26 | 97503 | ripspencer |
| **f** | steven | de wilde | 14 | 94705 | stevende wilde |
| **g** | gwen | mason | 46 | 94111 | gwenmason |
| **h** | arthur | davis | 92 | 95333 | arthurdavis |

你可以使用相同的语法更新列。例如，如果你决定全名列中的值应该在名字之间有一个空格，你只需使用相同的列名分配新值即可：

```python
participants['Full Name'] = ( participants.loc[:, 'first'] +
' ' +
participants.loc[:, 'last'] )
participants
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| **a** | shanda | smith | 43 | 94702 | shanda smith |
| **b** | rolly | brocker | 23 | 97402 | rolly brocker |
| **c** | molly | stein | 78 | 94223 | molly stein |
| **d** | frank | bach | 99 | 94705 | frank bach |
| **e** | rip | spencer | 26 | 97503 | rip spencer |
| **f** | steven | de wilde | 14 | 94705 | steven de wilde |
| **g** | gwen | mason | 46 | 94111 | gwen mason |
| **h** | arthur | davis | 92 | 95333 | arthur davis |

## 操作数据

Pandas 提供了多种更改 DataFrame 中数据的方法。你可以使用之前用过的相同索引器来设置值。你可以对整个 DataFrame 或单个列进行操作。你还可以应用函数来更改列中的元素或从多行或多列创建新值。

要使用索引器更改数据，你可以像选择查看数据一样选择希望新数据所在的位置，然后分配一个新值。例如，要将 `h` 行 `first` 列中的 `arthur` 更改为 `Paul`，你可以使用 `loc`：

```python
participants.loc['h', 'first'] = 'Paul'
participants
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| **a** | shanda | smith | 43 | 94702 | shanda smith |
| **b** | rolly | brocker | 23 | 97402 | rolly brocker |
| **c** | molly | stein | 78 | 94223 | molly stein |
| **d** | frank | bach | 99 | 94705 | frank bach |
| **e** | rip | spencer | 26 | 97503 | rip spencer |
| **f** | steven | de wilde | 14 | 94705 | steven de wilde |
| **g** | gwen | mason | 46 | 94111 | gwen mason |
| **h** | paul | davis | 92 | 95333 | arthur davis |

或者，你可以使用 `iloc` 将 c 行 Molly 的年龄设置为 99：

```python
participants.iloc[3, 2] = 99
participants
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| **a** | shanda | smith | 43 | 94702 | shanda smith |
| **b** | rolly | brocker | 23 | 97402 | rolly brocker |
| **c** | molly | stein | 78 | 94223 | molly stein |
| **d** | frank | bach | 99 | 94705 | frank bach |
| **e** | rip | spencer | 26 | 97503 | rip spencer |
| **f** | steven | de wilde | 14 | 94705 | steven de wilde |
| **g** | gwen | mason | 46 | 94111 | gwen mason |
| **h** | paul | davis | 92 | 95333 | arthur davis |

如果你将其视为对列表和字典中使用的索引赋值的一种变体，这应该相当直观。

在本章前面，你使用了列之间的操作来构建新列的值。你也可以使用就地运算符（如 `+=`、`-=` 和 `/=`）来更改列中的值。例如，要将每个参与者的年龄减去 1，你可以使用 `-=` 运算符：

```python
participants.Age -= 1
participants
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| **a** | shanda | smith | 42 | 94702 | shanda smith |
| **b** | rolly | brocker | 22 | 97402 | rolly brocker |
| **c** | molly | stein | 77 | 94223 | molly stein |
| **d** | frank | bach | 98 | 94705 | frank bach |
| **e** | rip | spencer | 25 | 97503 | rip spencer |
| **f** | steven | de wilde | 13 | 94705 | steven de wilde |
| **g** | gwen | mason | 45 | 94111 | gwen mason |
| **h** | paul | davis | 91 | 95333 | arthur davis |

## `replace` 方法

`replace` 方法在 DataFrame 中查找并替换值。例如，你可以使用它将名字 `rolly` 替换为 `Smiley`：

```python
participants.replace('rolly', 'Smiley')
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| **a** | shanda | smith | 42 | 94702 | shanda smith |
| **b** | smiley | brocker | 22 | 97402 | rolly brocker |
| **c** | molly | stein | 77 | 94223 | molly stein |
| **d** | frank | bach | 98 | 94705 | frank bach |
| **e** | rip | spencer | 25 | 97503 | rip spencer |
| **f** | steven | de wilde | 13 | 94705 | steven de wilde |

此方法同样适用于正则表达式。以下是构建一个匹配以字母s开头的单词，并将s替换为S的正则表达式的方法：

```python
participants.replace(r'(s)([a-z]+)', r'S\2', regex=True)
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| a | shanda | smith | 42 | 94702 | Shanda Smith |
| b | rolly | brocker | 22 | 97402 | rolly brocker |
| c | molly | stein | 77 | 94223 | molly Stein |
| d | frank | bach | 98 | 94705 | frank bach |
| e | rip | spencer | 25 | 97503 | rip Spencer |
| f | steven | de wilde | 13 | 94705 | Steven de wilde |
| g | gwen | mason | 45 | 94111 | gwen mason |
| h | paul | davis | 91 | 95333 | arthur davis |

DataFrame和`pandas.Series`对象都有一个`apply()`方法，可以对值调用函数。对于`pandas.Series`对象，`apply()`方法会单独对`pandas.Series`对象中的每个值调用你选择的函数。

假设你定义了一个将传入的任何字符串首字母大写的函数：

```python
def cap_word(w):
    return w.capitalize()
```

然后，如果你将其作为参数传递给`first`列的`apply()`，它会将每个名字的首字母大写：

```python
participants.loc[:, 'first'].apply(cap_word)
a    Shanda
b      Rolly
c      Molly
d      Frank
e        Rip
f    Steven
g      Gwen
h      Paul
Name: first, dtype: object
```

对于DataFrame，`apply`以一行作为参数，使你能够从该行的列中生成新值。假设你定义了一个使用`first`和`Age`列值的函数：

```python
def say_hello(row):
    return f'{row["first"]} is {row["Age"]} years old.'
```

然后，你可以将该函数应用于整个DataFrame：

```python
participants.apply(say_hello, axis=1)
a    shanda is 42 years old.
b    rolly is 22 years old.
c    molly is 77 years old.
d    frank is 98 years old.
e    rip is 25 years old.
f    steven is 13 years old.
g    gwen is 45 years old.
h    paul is 91 years old.
dtype: object
```

你可以使用此方法跨行或跨列调用函数。你使用`axis`参数来指示你的函数应该期望接收一行还是一列。

## 交互式显示

如果你在Colab中使用DataFrame，你应该尝试运行此代码片段：

```python
%load_ext google.colab.data_table
```

这将使你的DataFrame输出变为交互式，并允许你进行交互式筛选和选择。

## 总结

Pandas DataFrame是在类似电子表格的环境中处理数据的强大工具。你可以从多种来源创建DataFrame，但从文件创建DataFrame是最常见的。你可以通过添加新的列和行来扩展DataFrame。你可以使用强大的索引器访问数据本身，也可以使用它们来设置数据。DataFrame提供了一种探索和操作数据的绝佳方式。

## 问题

使用此表回答以下问题：

| Sample Size (mg) | %P | %Q |
|---|---|---|
| 0.24 | 40 | 60 |
| 2.34 | 34 | 66 |
| 0.0234 | 12 | 88 |

1.  创建一个表示此表的DataFrame。
2.  添加一个名为Total Q的新列，其中包含每个样本中Q的量（以mg为单位）。
3.  将列%P和%Q除以100。

# 10 可视化库

> 图片的最大价值在于它迫使我们注意到从未预料到的东西。
>
> 约翰·图基

## 本章内容

-   使用`matplotlib`创建和设置图表样式
-   使用Seaborn和Seaborn主题绘图
-   使用Plotly和Bokeh绘图

数据可视化对于探索和展示数据至关重要。“一图胜千言”这句话在理解数据时尤其适用。你通常可以从可视化中获得从摘要统计中不明显的见解。统计学家弗朗西斯·安斯库姆（Francis Anscombe）曾创建了四个数据集，它们的摘要统计几乎相同，但绘制出来后差异很大。

当你有视觉辅助时，解释数据通常也更容易。想想图表和图形在演示中是多么有效。幸运的是，Python中有相当多的库是为可视化设计的。

### matplotlib

`matplotlib`是创建可发布图表的基础工具。它本身被广泛使用，也是其他绘图库的基础。它是SciPy生态系统的一部分，与NumPy和Pandas一起。它是一个功能非常广泛的大型项目，但正因为如此，使用起来可能比较复杂。

使用`matplotlib`有多种接口。如果你在网上搜索，尤其是在较旧的示例中，可能会看到`pylab`接口，通常这样导入：

```python
from matplotlib.pylab import *
```

虽然这些较旧的示例可能有些用处，但现在不鼓励使用`pylab`。它最初旨在模拟类似于MATPLOT的环境，MATPLOT是一个非Python的数学绘图工具。但导入模块的所有内容——`import *`所做的——在Python中通常被视为不良实践。推荐的做法是只显式导入你将要使用的部分。

`matplotlib`推荐的接口是`pyplot`，按照惯例别名为`plt`：

```python
import matplotlib.pyplot as plt
```

`matplotlib`中的两个主要概念是图形（figures）和坐标轴（axes）。*图形*用于绘制数据。*坐标轴*是可以使用坐标指定点的区域。坐标轴通过图形进行可视化。一个图形可以有多个坐标轴，但一个坐标轴只能附加到一个图形。

`matplotlib`提供了两种创建图形和坐标轴的方法：显式创建或隐式创建。以下示例展示了隐式方法。

有一些绘图方法，如`plt.plot`和`plt.hist`，会绘制到当前的坐标轴和图形。如果当前坐标轴和图形不存在，这些方法会创建它们。

`plt.plot`方法根据x和y值创建折线图，如图10.1所示：

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y)
```

![图10.1 基于x和y值的折线图](img/86f551ae9cff57859ba8112f9079d7ba_210_0.png)

## 设置图表样式

你可以通过两种不同的机制控制图表的样式。一种是使用`matplotlib.Line2D`类的任何属性。这些属性控制图表中使用的标记、线条样式和颜色。你可以在`matplotlib`文档中找到`matplotlib.Line2D`属性的完整列表（参见[https://matplotlib.org/3.3.3/api/_as_gen/matplotlib.lines.Line2D.html](https://matplotlib.org/3.3.3/api/_as_gen/matplotlib.lines.Line2D.html)）。

你可以将这些属性用作`plt.plot`的关键字参数。本节演示了`marker`、`linestyle`和`color`属性的使用。

可用的标记类型如下：

-   `·` 点标记
-   `,` 像素标记
-   `o` 圆形标记
-   `v` 三角形向下标记
-   `^` 三角形向上标记
-   `<` 三角形向左标记
-   `>` 三角形向右标记
-   `1` 三叉向下标记
-   `2` 三叉向上标记
-   `3` 三叉向左标记
-   `4` 三叉向右标记
-   `s` 正方形标记
-   `p` 五边形标记
-   `*` 星形标记
-   `h` 六边形1标记
-   `H` 六边形2标记
-   `+` 加号标记
-   `x` 叉号标记
-   `D` 菱形标记
-   `d` 细菱形标记
-   `|` 竖线标记
-   `_` 横线标记

你可以使用关键字`marker`指定标记类型。此示例将标记设置为正方形（见图10.2）：

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s')
```

![图10.2 标记为正方形的图表](img/86f551ae9cff57859ba8112f9079d7ba_212_0.png)

以下是可用的线条样式：

-   实线样式
-   虚线样式
-   点划线样式

## 线条样式

你可以使用关键字 `linestyle` 来设置线条样式（参见图 10.3）：

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s', linestyle=':')
```

![](img/86f551ae9cff57859ba8112f9079d7ba_213_0.png)

图 10.3 使用关键字 `linestyle` 设置参数

以下是可用的颜色：

- b：蓝色
- g：绿色
- r：红色
- c：青色
- m：品红色
- y：黄色
- k：黑色
- w：白色

你可以使用 `color` 关键字来设置颜色。如果你尝试这个示例，你将看到与图 10.3 相同的图表，但带有颜色：

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s', linestyle=':', color='m')
```

设置样式的另一种方法是使用 `fmt` 参数。这是一个位置参数，出现在 Y 参数的右侧。它由一个格式字符串组成，该字符串使用标记、线条样式和颜色设置的简写。格式字符串的形式为 `[marker][line][color]`，所有部分都是可选的。例如，对于图 10.4 中的图表，你可以使用格式字符串 `s-.r` 将标记设置为正方形，线条样式设置为虚线，颜色设置为红色：

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'
plt.plot(X, Y, fmt)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_215_0.png)

图 10.4 使用格式字符串 `s-.r` 的折线图

你可以同时使用格式字符串和关键字参数。例如，图 10.5 中的图表将格式字符串 's-.r' 与关键字 `linewidth` 结合使用：

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'
plt.plot(X, Y, fmt, linewidth=4.3)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_216_0.png)

图 10.5 使用关键字 `linewidth` 格式化的折线图

## 标签数据

`matplotlib` 的绘图函数可以使用带标签的数据，包括 Pandas DataFrame、字典以及几乎所有使用方括号语法访问数据的数据结构。你无需提供 x 和 y 的值序列，而是提供相应的标签。

以下是如何根据美国疾病控制与预防中心的数据（参见 [https://www.cdc.gov/nchs/data/nhsr/nhsr122-508.pdf](https://www.cdc.gov/nchs/data/nhsr/nhsr122-508.pdf)）创建一个包含 16 年间美国男性和女性平均身高的 DataFrame：

```python
import pandas as pd
data = {"Years": ["2000", "2002", "2004", "2006", "2008",
                "2010", "2012", "2014", "2016"],
        "Men": [189.1, 191.8, 193.5, 196.0, 194.7,
                196.3, 194.4, 197.0, 197.8],
        "Women": [175.7, 176.4, 176.5, 176.2, 175.9,
                  175.9, 175.7, 175.8, 175.3]}
heights_df = pd.DataFrame(data)
```

你可以通过指定用于 x 和 y 的列标签以及从中提取数据的 DataFrame 来创建女性身高的折线图（参见图 10.6）：

```python
plt.plot('Years', 'Women', data=heights_df)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_217_0.png)

图 10.6 指定 x 和 y 标签的折线图

## 绘制多组数据

在同一图表上绘制多组数据有三种方法。第一种是多次调用绘图函数：

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'

X1 = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y2 = [90, 89, 87, 82, 72, 60, 45, 28, 10, 0]
fmt2 = '^k:'
plt.plot(X, Y, fmt)
plt.plot(X1, Y2, fmt2)
```

请记住，`plt.plot` 使用当前的坐标轴和图形。这意味着多次调用将继续共享同一个图形和图表。你可以在图 10.7 中看到同一图形上的多个图表。

![](img/86f551ae9cff57859ba8112f9079d7ba_219_0.png)

图 10.7 同一图形上的多个图表

在同一图表上绘制多组数据的第二种方法是直接将多组数据传递给绘图函数：

```python
plt.plot(X, Y, fmt, X1, Y2, fmt2)
```

对于带标签的数据，你可以传递多个标签，每一列都将被添加到图表中（参见图 10.8）：

```python
plt.plot('Years', 'Women', 'Men', data=heights_df)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_220_0.png)

图 10.8 包含多组数据的折线图

`matplotlib` 提供了便捷函数来添加标签、标题和图例。你可以按照以下方式创建图 10.8 中图表的带标签版本（参见图 10.9）：

```python
plt.plot('Years', 'Women', 'Men', data=heights_df)
plt.xlabel('Year')
plt.ylabel('Height (Inches)')
plt.title("Heights over time")
plt.legend(['Women', 'Men'])
```

![](img/86f551ae9cff57859ba8112f9079d7ba_221_0.png)

图 10.9 为图表添加多个标签

## 面向对象风格

到目前为止，你在本章中看到的处理图形和坐标轴的隐式方法是探索数据的一种便捷方式，尤其是在交互式环境中。`matplotlib` 还允许你直接处理图形和坐标轴，这为你提供了更多的控制权。`plt.subplots()` 函数返回一个图形和你指定数量的坐标轴。然后，你可以像使用隐式绘图时一样在坐标轴上进行绘图：

```python
fig, ax = plt.subplots()
ax.plot('Years', 'Women', 'Men', data=heights_df)
ax.set_xlabel('Year')
ax.set_ylabel('Height (Inches)')
ax.set_title("Heights over time")
ax.legend(['Women', 'Men'])
```

结果将与图 10.9 中使用相同数据绘制的图表一致。

如果你想在同一图形上创建多个图表，可以指定多个坐标轴，如清单 10.1 所示。第一个参数指定行数，第二个参数指定列数。图 10.10 展示了在图形上创建两个坐标轴的示例。

### 清单 10.1 创建多个坐标轴

```python
fig, (ax1, ax2) = plt.subplots(1, 2) # 创建一个图形和两个坐标轴

ax1.plot('Years', 'Women', data=heights_df) # 在第一个坐标轴上绘制女性按年份的数据
ax1.set_xlabel('Year') # 设置第一个坐标轴的 x 轴标签
ax1.set_ylabel('Height (Inches)') # 设置第一个坐标轴的 y 轴标签
ax1.set_title("Women") # 设置第一个坐标轴的标题
ax1.legend(['Women']) # 设置第一个坐标轴的图例

ax2.plot('Years', 'Men', data=heights_df) # 在第二个坐标轴上绘图
ax2.set_xlabel('Year') # 设置第二个坐标轴的 x 轴标签
ax2.set_title("Men") # 设置第二个坐标轴的标题
ax2.legend(['Men']) # 设置第二个坐标轴的图例

fig.autofmt_xdate(rotation=65) # 旋转日期标签
```

![](img/86f551ae9cff57859ba8112f9079d7ba_223_0.png)

图 10.10 在图形上绘制两个坐标轴

隐式绘图风格非常适合在交互模式下探索数据。显式风格为你提供了更多的控制权，通常建议在生产代码中使用。

## Seaborn

Seaborn 是一个建立在 `matplotlib` 之上的统计绘图库。它旨在轻松创建美观的统计图形，并以其默认样式通常比其他库提供的更好看而闻名。

按照惯例，Seaborn 作为 `sns` 导入：

```python
import seaborn as sns
```

Seaborn 包含一系列示例数据集，这些数据集在提供的文档和教程中使用。这些数据集在探索 Seaborn 功能时也提供了方便的数据来源。你使用 `sns.load_dataset()` 函数将数据集加载为 Pandas DataFrame，参数为数据集的名称。可用的数据集列在 [https://github.com/mwaskom/seaborn-data](https://github.com/mwaskom/seaborn-data)。

此示例展示了如何加载一个汽车碰撞数据集，然后选择要使用的列：

```python
car_crashes = sns.load_dataset('car_crashes')
car_crashes = car_crashes[['total', 'not_distracted', 'alcohol']]
```

此示例使用 Seaborn 的 `sns.relplot()` 函数绘制两列之间的关系（参见图 10.11）：

```python
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

## Seaborn 主题

使用 Seaborn 主题是控制图表外观的简便方法。要使用 Seaborn 的默认主题，你可以使用以下函数：

```
sns.set_theme()
```

你可以重新绘制数据以查看图 10.12 所示的新外观：

```
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

当你设置一个 Seaborn 主题时，它会应用于任何后续的绘图，即使是那些直接使用 `matplotlib` 制作的绘图。Seaborn 将 `matplotlib` 参数分为两组：一组处理绘图的美学样式，另一组处理比例元素。

有五种预设的 Seaborn 样式主题可用：`darkgrid`、`whitegrid`、`dark`、`white` 和 `ticks`。你可以使用 `sns.set_style()` 函数来设置样式。例如，你可以如下设置 `dark` 样式（见图 10.13）：

```
sns.set_style('dark')
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

可用于设置图表元素比例的主题基于目标演示场景。它们是 `paper`、`notebook`、`talk` 和 `poster`。

你可以使用 `sns.set_context` 函数来设置主题：

```
sns.set_context('talk')
```

如果你重新绘制数据，比例会被调整，如图 10.14 所示：

```
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

Seaborn 提供了多种绘图类型。对于在数据中寻找相关性最有用的类型之一是 `sns.pairplot()`，它创建一个坐标轴网格，绘制 DataFrame 所有列之间的关系。你可以使用鸢尾花数据集创建一个配对图，如下所示（见图 10.15）：

```
df = sns.load_dataset('iris')
sns.pairplot(df, hue='species')
```

## Plotly

`matplotlib` 和 Seaborn 是创建可发布静态图表的优秀工具。两者都可以扩展以创建交互式数据演示。然而，Plotly 和 Bokeh 这两个库专门设计用于创建高质量的交互式图表。Plotly 提供了多种图表类型，但其突出优势之一是它使得构建 3D 图表变得容易。图 10.16 展示了一个动态图表的静态版本。如果你在笔记本中运行此代码，你将能够旋转和缩放该图表：

```
import plotly.express as px
iris = px.data.iris()
fig = px.scatter_3d(iris,
                    x='sepal_length',
                    y='petal_width',
                    z='petal_length',
                    color='species')
fig.show()
```

## Bokeh

Bokeh 是 Plotly 的一个替代方案，用于轻松创建交互式图形。Bokeh 的一个突出特点是其使用特殊的数据对象 `ColumnDataSource`。该对象提供了改进的性能，并允许（除其他外）在不重新加载状态的情况下更新或追加数据。数据源也可以在多个图表之间共享，以便与一个图表中的数据交互会修改另一个图表中的数据。清单 10.2 设置了多个共享数据对象的图表，图 10.17 展示了结果。

> **注意**
> 请注意，Bokeh 在 Colab 中需要额外的设置。此示例让你了解 Bokeh 的功能，但并未展示如何在 Colab 中使其绘图。

**清单 10.2 Bokeh 共享数据**

```
from bokeh.io import output_notebook
from bokeh.plotting import figure, show
from bokeh.models import ColumnDataSource
from bokeh.layouts import gridplot

Y = [x for x in range(0,200, 2)]
Y1 = [x**2 for x in Y]
X = [x for x in range(100)]
data={'x':X,
      'y':Y,
      'y1':Y1}

TOOLS = "box_select"                     # 选择交互工具
source = ColumnDataSource(data=data)      # 创建 ColumnDataSource
left = figure(tools=TOOLS,                # 使用选定的工具
              title='Brushing')           # 创建图表

left.circle('x',
            'y',
            source=source)                # 在第一个图表上
                                         # 创建圆形图

right = figure(tools=TOOLS,               # 使用选定的工具
               title='Brushing')          # 创建图表
right.circle('x',
             'y1',
             source=source)               # 在第二个图表上
                                         # 创建圆形图

p = gridplot([[left, right]])             # 将图表放在网格上
show(p)                                   # 显示网格
```

输出的图表允许进行跨轴选择，如所选工具定义的那样。这意味着如果你选择一个图表的一部分，第二个图表的相应点也会被选中。

## 其他可视化库

除了本章到目前为止描述的库之外，还有许多其他优秀的可视化库。以下是一些你可能想要探索的库：

- `geoplotlib`：支持地图和地理数据的可视化
- `ggplot`：基于 R 语言包 ggplot2
- `pygal`：允许你轻松创建简单的图表
- `folium`：允许你创建交互式地图
- `missingno`：支持缺失数据的可视化

## 总结

可视化是数据探索中极其有用的一部分，也是数据呈现的重要组成部分。有许多库可用于可视化数据，它们都有不同的专长和侧重点。`matplotlib` 是许多其他库的基础。它提供了广泛的功能，但学习曲线陡峭。Seaborn 是一个基于 `matplotlib` 的统计可视化库，它使得改善图表外观和为不同目标媒体创建图表变得容易。Plotly 和 Bokeh 都是为创建交互式图表和仪表板而设计的。

## 问题

使用此示例回答以下问题：

```
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

data = {'X' : [x for x in range(50)],
        'Y' : [y for y in range(50, 0, -1)],
        'Y1' : [y**2 for y in range(25, 75)]}

df = pd.DataFrame(data)
```

1. 使用 `matplotlib` 绘制列 `X` 和 `Y` 之间的关系。
2. 使用 `matplotlib` 将列 `X` 和 `Y1` 之间的关系添加到同一绘图中。
3. 使用 `matplotlib` 将问题 1 和 2 中的关系绘制在同一图表的不同坐标轴上。
4. 使用 Seaborn 将主题更改为 `darkgrid`，然后重复问题 3 中的绘图。

# 11 机器学习库

> 在实验结束后才请统计学家，可能无异于请他进行尸检：他或许能说出实验的死因。
>
> — 罗纳德·费舍尔

## 本章内容

- 流行机器学习库概述
- Scikit-learn 简介
- 机器学习过程概述

*机器学习* 包括让计算机使用数据找到解决问题的方法。相比之下，在传统编程中，程序员在代码中定义寻找解决方案的方法，而不是解决方案本身。本章简要概述了一些用于机器学习的流行库。这些库实现了用于创建和训练机器学习模型的算法。这些模型根据问题类型有各种用途。例如，一些模型可用于预测未来值，而另一些则可用于将数据分类为组或类别。

## 流行的机器学习库

四种最受欢迎的机器学习库是 TensorFlow、Keras、PyTorch 和 Scikit-learn：

## TensorFlow

谷歌开发了这个功能强大的库，最初用于内部使用。它用于通过深度学习解决问题。这涉及定义转换数据的层，并在解决方案拟合数据时进行调整。

## Keras

这个开源库是为与TensorFlow配合使用而设计的，现在已包含在TensorFlow库中（参见 [https://www.tensorflow.org/guide](https://www.tensorflow.org/guide)）。

## PyTorch

这是Facebook对生产级机器学习库的贡献。它基于Torch库，该库利用GPU来解决深度学习问题（参见 [https://pytorch.org/docs/stable/index.html](https://pytorch.org/docs/stable/index.html)）。

## Scikit-learn

这个流行的入门机器学习库建立在NumPy和SciPy之上。它包含了大多数传统算法的类。你将在下一节中了解更多关于Scikit-learn的内容。

## 机器学习的工作原理

机器学习算法可以分为两种类型：无监督学习和监督学习。无监督学习涉及在没有预先存在的结果可供测试的情况下，发现数据的见解。这通常意味着根据数据的特征识别模式，而无需数据科学家的任何输入。监督学习涉及使用已知数据来训练和测试模型。通常，训练监督模型的步骤如下：

1.  转换数据。
2.  分离出测试数据。
3.  训练模型。
4.  测试准确性。

Scikit-learn提供了简化每个步骤的工具，如下所述。

## 数据转换

对于某些算法，在训练模型之前转换数据是有利的。例如，你可能希望将连续变量（如年龄）转换为离散类别（如年龄范围）。Scikit-learn包含多种类型的转换器，包括用于清洗、特征提取、降维和扩展的转换器。这些被表示为类，通常使用`.fit()`方法来确定转换，并使用`.transform()`方法使用该转换来修改数据。清单11.1使用了`MinMaxScaler`转换器，它将值缩放到适合定义的范围内——默认在0和1之间。

### 清单11.1 使用MinMaxScaler进行转换

[点击此处查看代码图像](http://)

```
import numpy as np
from sklearn.preprocessing import MinMaxScaler

data = np.array([[100, 34, 4],
                 [90,  2,  0],
                 [78, -12, 16],
                 [23,  45, 4]]) # 数据范围从-12到100的数组

data
array([[100,  34,   4],
       [ 90,   2,   0],
       [ 78, -12,  16],
       [ 23,  45,   4]])

minMax = MinMaxScaler()           # 创建转换器对象
scaler = minMax.fit(data)         # 将转换器拟合到数据

scaler.transform(data)            # 缩放到0和1之间的范围
array([[1.        , 0.80701754, 0.25      ],
       [0.87012987, 0.24561404, 0.        ],
       [0.71428571, 0.        , 1.        ],
       [0.        , 1.        , 0.25      ]])
```

有时你可能希望在拟合转换器之前分离数据。当你这样做时，转换器的设置将不会受到测试数据的影响。拟合和转换需要单独的方法；很容易拟合训练数据并使用它来转换测试数据。

## 分离测试和训练数据

训练模型时要避免的一个重要陷阱是过拟合，当模型完美预测用于训练它的数据，但对新数据几乎没有预测能力时，就会发生这种情况。从最简单的意义上说，避免过拟合的方法是不使用训练模型的数据来测试模型。Scikit-learn提供了辅助方法，使数据分离变得容易。

在查看数据分离的示例之前，你可以加载一个简单的示例。与许多其他数据科学库一样，Scikit-learn附带了一些示例数据集。清单11.2加载了`iris`数据集。注意，`.load_iris()`函数加载了两个NumPy数组：第一个是源数据（将用于进行预测的特征），第二个是要预测的目标特征。在`iris`数据集的情况下，源数据有150个样本，每个样本有4个特征，以及150个代表`iris`类型的目标。

### 清单11.2 加载示例数据集

[点击此处查看代码图像](http://www.it-ebooks.info)

```
from sklearn import datasets # 加载示例数据集
source, target = datasets.load_iris(return_X_y=True) # 加载源数据和目标

print(type(source))
<class 'numpy.ndarray'>
print(source.shape)
(150, 4)

print(type(target))
<class 'numpy.ndarray'>
print(target.shape)
(150,)
```

清单11.3使用Scikit-learn函数`train_test_split()`将库中提供的`iris`数据集分离为训练和测试数据集。你可以看到样本被分离，其中112个在训练集中，38个在测试集中。

### 清单11.3 分离数据集

[点击此处查看代码图像](http://)

```
from sklearn.model_selection import train_test_split

train_s, test_s, train_t, test_t = train_test_split(source, target)
train_s.shape
(112, 4)

train_t.shape
(112,)

test_s.shape
(38, 4)

test_t.shape
(38,)
```

## 训练和测试

Scikit-learn提供了许多代表各种机器学习算法的类。这些类被称为*估计器*。许多估计器可以在实例化时使用参数进行调整。每个估计器都有一个`.fit()`方法，用于训练模型。大多数`.fit()`方法接受两个参数。第一个是某种训练数据，称为*样本*。第二个是这些样本的结果或目标。两个参数都应该是类似数组的对象，例如NumPy数组。训练完成后，模型可以使用其`.predict()`方法预测结果。可以使用该方法模块中的函数检查此预测的准确性。

清单11.4展示了一个使用`KNeighborsClassifier`估计器的简单示例。K近邻是一种基于特征之间的距离对样本进行分组的算法。它通过将新样本与其最近的现有样本进行比较来进行预测。你可以通过选择与新样本比较多少个邻居来调整算法。当模型训练完成后，你可以使用测试数据进行预测，并检查这些预测的准确性。

### 清单11.4 训练模型

[点击此处查看代码图像](http://)

```
from sklearn.neighbors import KNeighborsClassifier  # 导入估计器类
from sklearn import metrics  # 导入metrics模块以测试准确性
knn = KNeighborsClassifier(n_neighbors=3)  # 创建3个邻居的估计器
knn.fit(train_s, train_t)  # 使用训练数据训练模型
test_prediction = knn.predict(test_s)  # 根据源数据进行预测

metrics.accuracy_score(test_t, test_prediction)  # 针对测试数据的准确性
0.8947368421052632
```

## 了解更多关于Scikit-learn的信息

本章仅触及了Scikit-learn功能的皮毛。其他重要功能包括用于交叉验证的工具（其中数据集被多次分离以避免在测试数据上过拟合）和管道（将转换器、估计器和交叉验证包装在一起）。如果你想了解更多关于Scikit-learn的信息，可以在 https://scikit-learn.org/stable/ 找到很棒的教程。

## 总结

许多用于创建机器学习模型的算法都在主要的Python机器学习库中有所体现。TensorFlow是谷歌创建的深度学习库。PyTorch是Facebook基于Torch构建的库。Scikit-learn是入门机器学习的流行库。它拥有执行创建和分析模型所涉及步骤的模块和函数。

## 问题

1.  在训练监督估计器的哪个步骤中，Scikit-learn转换器会很有用？
2.  为什么在机器学习中分离训练数据和测试数据很重要？
3.  在你转换了数据并训练了模型之后，下一步应该做什么？

## 12
### 自然语言工具包

> 入门统计学教科书最先教授的内容之一，就是相关性不等于因果关系。这也是人们最先遗忘的内容之一。
>
> — 托马斯·索维尔

## 本章内容

- NLTK 包简介
- 访问和加载示例文本
- 使用频率分布
- 文本对象
- 文本分类

利用计算机从文本中获取洞见极其有用。数据科学中专注于从文本中获取洞见的分支被称为*自然语言处理*。自然语言工具包（NLTK）是一个用于所有语言处理任务的 Python 包。本章将快速介绍这个强大的包。

## NLTK 示例文本

NLTK 包提供了来自多种来源的示例文本，你可以下载它们并用于探索语言处理。古登堡计划是一个将书籍副本在线化的项目（参见 http://www.gutenberg.org）。它主要由公共领域的书籍组成。该集合的一个子集可供下载，用于 NLTK。你可以使用 `nltk.download()` 函数将数据下载到你主目录下的 nltk_data/corpora 目录中：

点击此处查看代码图片

```python
import nltk
nltk.download('gutenberg')
[nltk_data] Downloading package gutenberg to
[nltk_data]    /Users/kbehrman/nltk_data...
[nltk_data]    Unzipping corpora/gutenberg.zip.
True
```

然后，你可以将数据作为语料库读取器对象导入到你的 Python 会话中：

> **注意**
> 每个语料库读取器都设计用于读取 NLTK 提供的特定文本集合。

点击此处查看代码图片

```python
from nltk.corpus import gutenberg
gutenberg
<PlaintextCorpusReader in
'/Users/kbehrman/nltk_data/corpora/gutenberg'>
```

针对不同类型的文本源，有不同的语料库读取器。此示例使用 `PlaintextCorpusReader`，它专为纯文本设计。你可以使用 `fileids()` 方法列出各个文本，该方法列出可用于加载文本的文件名：

点击此处查看代码图片

```python
gutenberg.fileids()
['austen-emma.txt',
 'austen-persuasion.txt',
 'austen-sense.txt',
 'bible-kjv.txt',
 'blake-poems.txt',
 'bryant-stories.txt',
 'burgess-busterbrown.txt',
 'carroll-alice.txt',
 'chesterton-ball.txt',
 'chesterton-brown.txt',
 'chesterton-thursday.txt',
 'edgeworth-parents.txt',
 'melville-moby_dick.txt',
 'milton-paradise.txt',
 'shakespeare-caesar.txt',
 'shakespeare-hamlet.txt',
 'shakespeare-macbeth.txt',
 'whitman-leaves.txt']
```

语料库读取器有不同的方法来读取文本。你可以将文本加载为单个单词、句子或段落的列表。清单 12.1 以所有三种格式加载了威廉·莎士比亚的《尤利乌斯·凯撒》。

### 清单 12.1 加载文本

点击此处查看代码图片

```python
caesar_w = gutenberg.words('shakespeare-caesar.txt') # 单词列表
caesar_w
['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', ...]

nltk.download('punkt') # 下载用于定义句子结尾的分词器
[nltk_data] Downloading package punkt to /Users/kbehrman/nltk_data...
[nltk_data]   Unzipping tokenizers/punkt.zip.
True

caesar_s = gutenberg.sents('shakespeare-caesar.txt') # 句子列表
caesar_s
[['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', 'by', 'William', 'Shakespeare', '1599', ']'], ['Actus', 'Primus', '.'], ...]

caesar_p = gutenberg.paras('shakespeare-caesar.txt') # 段落列表
caesar_p
[[['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', 'by', 'William', 'Shakespeare', '1599', ']']], [['Actus', 'Primus', '.'], ['Scoena', 'Prima', '.']], ...]
```

请注意，在将文本解析为句子之前，你需要下载 Punkt 分词器。*分词器*用于将一段文本分割或分词。Punkt 分词器用于将文本分割成句子。它被设计用于处理多种语言的文本。

清单 12.2 展示了如何使用 shell 命令 `ls`（列出对象和目录）来查看你主目录下的 NLTK 子目录。你可以看到有用于语料库和分词器的目录。在语料库目录中，你可以看到下载的集合。在分词器目录中，你可以看到下载的分词器。punkt 子目录包含所涵盖每种语言的文件。

### 清单 12.2 数据目录

点击此处查看代码图片

```bash
!ls /root/nltk_data
corpora     tokenizers

!ls /root/nltk_data/corpora
gutenberg   gutenberg.zip

!ls /root/nltk_data/tokenizers
punkt      punkt.zip

!ls /root/nltk_data/tokenizers/punkt
PY3                 english.pickle     greek.pickle        russian.pickle
README              estonian.pickle    italian.pickle      slovene.pickle
czech.pickle        finnish.pickle     norwegian.pickle    spanish.pickle
danish.pickle       french.pickle      polish.pickle       swedish.pickle
dutch.pickle        german.pickle      portuguese.pickle   turkish.pickle
```

## 频率分布

你可以使用 `nltk.FreqDist` 类来计算文本中每个单词的出现次数。该类的方法让你可以看到哪些单词出现最频繁，以及文本包含多少个不同的单词。（在此上下文中，术语*单词*指的是任何非空白的文本片段。）

`FreqDist` 将标点符号与其他文本分开，视为单独的单词。以下示例使用 `FreqDist` 来查找文本中最常见的单词：

点击此处查看代码图片

```python
caesar_dist = nltk.FreqDist(caesar_w)
caesar_dist.most_common(15)
[(',', 2204),
 ('.', 1296),
 ('I', 531),
 ('the', 502),
 (':', 499),
 ('and', 409),
 ('"', 384),
 ('to', 370),
 ('you', 342),
 ('of', 336),
 ('?', 296),
 ('not', 249),
 ('a', 240),
 ('is', 230),
 ('And', 218)]
```

如果你想查看不包括标点符号的最常见单词，可以过滤掉标点符号。Python 标准库的 `string` 模块有一个 `punctuation` 属性，你可以利用它来实现此目的。清单 12.3 遍历文本的原始单词。它检查每个项目是否为标点符号，如果不是，则将其添加到变量 `caesar_r` 的新列表中。此清单还比较了原始文件和过滤后文件的长度，并发现文本中有 4,960 个标点符号。然后，该清单创建一个新的频率分布，以显示最常见的非标点符号单词。

### 清单 12.3 移除标点符号

点击此处查看代码图片

```python
import string
string.punctuation
string
'!"#$%&\'()*+,-./:;<=>?@[\]^_`{|}~'

caesar_r = []
for word in caesar_w:
    if word not in string.punctuation:
        caesar_r.append(word)    # 添加非标点符号单词

len(caesar_w) - len(caesar_r)  # 获取标点符号单词的数量
4960

caesar_dist = nltk.FreqDist(caesar_r)
caesar_dist.most_common(15)
[('I', 531),
 ('the', 502),
 ('and', 409),
 ('to', 370),
 ('you', 342),
 ('of', 336),
 ('not', 249),
 ('a', 240),
 ('is', 230),
 ('And', 218),
 ('d', 215),
 ('in', 204),
 ('that', 200),
 ('Caesar', 189),
 ('my', 188)]
```

你可以在清单 12.3 中看到，"Caesar" 在文本中出现了 189 次。其他常见单词并未提供太多关于文本的洞见。你可能想要过滤掉像 "the" 和 "is" 这样的常见词；为此，你可以使用名为 `stopwords` 的 NLTK 语料库。清单 12.4 展示了如何下载此语料库并在创建新的频率分布之前过滤掉这些词。

### 清单 12.4 过滤停用词

点击此处查看代码图片

```python
nltk.download('stopwords')  # 下载停用词语料库
from nltk.corpus import stopwords
[nltk_data] Downloading package stopwords to
[nltk_data]    /Users/kbehrman/nltk_data...
[nltk_data]    Unzipping corpora/stopwords.zip.

english_stopwords = stopwords.words('english')  # 加载英文停用词
english_stopwords[:10]
['i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you', "you're"]
```

## 清单 12.5 FreqDist 类

点击此处查看代码图像

```
caesar_dist.max()                  # 获取出现次数最多的单词
'Caesar'

caesar_dist['Cassi']        # 获取特定单词的计数
107

caesar_dist.freq('Cassi') # 单词计数除以总计数
0.009616248764267098

caesar_dist.N() # 获取单词总数
11127

caesar_dist.tabulate(10) # 显示前10个单词的计数
Caesar  Brutus  Bru  haue  shall  Cassi  thou  Cassius  Antony  know
189     161     153  128   107    107    100   85       75      66
```

FreqDist 还内置了一个绘图方法。以下示例绘制了出现频率最高的10个单词（见图12.1）：

```
caesar_dist.plot(10)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_252_0.png)

图 12.1 出现频率最高的十个单词

## 文本对象

NLTK 库提供了一个 `Text` 类，它在你开始探索新文本时提供了有用的功能。`Text` 类在初始化时接受一个单词列表作为参数：

点击此处查看代码图像

```
from nltk.text import Text
caesar_t = Text(caesar_w)
type(caesar_t)
nltk.text.Text
```

`Text.concordance()` 方法显示给定单词周围的上下文。在此示例中，它显示了 Antony 在上下文中的五个例子：

点击此处查看代码图像

```
caesar_t.concordance('Antony', lines=5)
Displaying 5 of 75 matches:
efulnesse . Exeunt . Enter Caesar , Antony for the Course ,
Calphurnia , Porti
 Of that quicke Spirit that is in Antony : Let me not hinder
Cassius your de
 He loues no Playes , As thou dost Antony : he heares no Musicke ;
Seldome he
r ' d him the Crowne ? Cask . Why Antony Bru . Tell vs the manner
of it , ge
I did not marke it . I sawe Marke Antony offer him a Crowne , yet
' twas not
```

`Text.collocations()` 方法显示最常一起出现的单词：

点击此处查看代码图像

```
caesar_t.collocations(num=4)
Mark Antony; Marke Antony; Good morrow; Caius Ligarius
```

`Text.similar()` 方法查找出现在与给定单词相似上下文中的单词：

点击此处查看代码图像

```
caesar_t.similar('Caesar')
me it brutus you he rome that cassius this if men worke him vs
feare world thee
```

`Text.findall()` 方法打印与用于搜索文本的正则表达式匹配的文本。你可以使用 < 和 > 定义单词边界，并使用 .* 作为匹配任何内容的通配符来定义正则表达式匹配模式。以下模式匹配所有以 o 开头的单词后跟任何以 c 开头的单词的出现：

点击此处查看代码图像

```
caesar_t.findall(r'<o><c.*>')
O Cicero; O Cassius; O Conspiracie; O Caesar; O Caesar; O Caesar; O
Constancie; O Caesar; O Caesar; O Caesar; O Cassius; O Cassius; O
Cassius; O Coward; O Cassius; O Clitus
```

`Text.dispersion_plot()` 方法让你可以比较给定单词在文本中出现的位置（见图12.2）：

点击此处查看代码图像

```
caesar_t.dispersion_plot(['Caesar', 'Antony', 'Brutus', 'Cassi'])
```

## 词汇分散图

![](img/86f551ae9cff57859ba8112f9079d7ba_255_0.png)

图 12.2 `Text.dispersion_plot()` 方法的结果

## 文本分类

NLTK 拥有实现不同算法的分类器类，用于处理文本数据的标注。通常，要创建一个用于文本分类的模型，你需要准备一组与类别或标签配对的特征。本节将通过一个使用 NLTK 提供的 Brown 语料库（参见 http://korpora.uib.no/icame/brown/bcm.html）的简单示例进行讲解。该语料库包含预先分类的文本。

假设你相信可以根据某些单词的出现，将这些文本中的一个段落标记为社论或小说，这些单词由变量 `tell_words` 指出：

点击此处查看代码图像

```
tell_words = ['american', 'city', 'congress', 'country',
'county',
'editor', 'fact', 'government', 'national',
'nuclear',
'party', 'peace', 'political', 'power',
'president',
'public', 'state', 'states', 'united', 'war',
'washington', 'world', 'big', 'church', 'every',
'eyes',
'face', 'felt', 'found', 'god', 'hand', 'head',
'home',
'house', 'knew', 'moment', 'night', 'room',
'seemed',
'stood', 'think', 'though', 'thought', 'told',
'voice']
```

## 清单 12.6 下载语料库

点击此处查看代码图像

```
nltk.download('brown') # 下载 Brown 语料库
[nltk_data] Downloading package brown to /Users/kbehrman/nltk_data...
[nltk_data] Unzipping corpora/brown.zip.

from nltk.corpus import brown
nltk.download('stopwords')
from nltk.corpus import stopwords
english_stopwords = stopwords.words('english')

ed_p = brown.paras(categories='editorial') # 仅加载社论段落

fic_p = brown.paras(categories='fiction') # 仅加载小说段落

print(len(ed_p))
1003

print(len(fic_p))
1043
```

提供的段落格式是列表的列表，其中子列表代表句子。出于本练习的目的，假设你想要每个段落的一组单词。清单 12.7 定义了一个展平方法，然后展平每个数据集中的段落。

## 清单 12.7 展平嵌套列表

点击此处查看代码图像

```
def flatten(paragraph):
    output = set([])                    # 使用集合，因为你只关心单词的
    单次出现
    for item in paragraph:
        if isinstance(item, (list, tuple)):  # 如果 item 是列表或元组
            output.update(item)
        else:
            output.add(item)            # 添加 item
    return output

ed_flat = []
for paragraph in ed_p:
    ed_flat.append(flatten(paragraph))  # 展平社论段落
fic_flat = []
for paragraph in fic_p:
    fic_flat.append(flatten(paragraph))  # 展平小说段落
```

接下来，你需要根据每个段落的来源类别将其与标签配对。清单 12.8 对社论和小说文本都执行此操作，然后使用 `random` 模块中的 `shuffle` 方法打乱顺序，以确保顺序不会影响分类器。

## 清单 12.8 标注数据

点击此处查看代码图像

```
labeled_data = []
for paragraph in ed_flat:
    labeled_data.append((paragraph, 'editorial'))

for paragraph in fic_flat:
    labeled_data.append((paragraph, 'fiction'))

from random import shuffle
shuffle(labeled_data)
```

分类器不使用原始段落，而是期望一个特征集。此特征集将以字典的形式出现，将特征映射到值。清单 12.9 定义了一个函数来创建特征字典，如果在段落中找到提示词，则其值设置为 `True`，否则设置为 `False`。然后，它使用此函数列出配对的特征和标签。它将此信息拆分为训练和测试数据，以便你可以训练分类器。

## 清单 12.9 定义特征

点击此处查看代码图像

```
def define_features(paragraph):
    features = {}
    for tell_word in tell_words:
        features[tell_word] = tell_word in paragraph
    return features

feature_data = []
for labeled_paragraph in labeled_data:
    paragraph, label = labeled_paragraph
    feature_data.append((define_features(paragraph), label,))

train_data = feature_data[:1400]
test_data = feature_data[1400:]
```

清单 12.10 展示了如何使用 `nltk.NaiveBayesClassifier` 类训练模型，使用训练好的模型对单个特征集进行分类，检查哪些提示词对训练影响最大，然后使用测试数据检查准确性。

## 清单 12.10 训练和测试模型

点击此处查看代码图像

```
bayes = nltk.NaiveBayesClassifier.train(train_data) # 训练模型
bayes.classify(train_data[0][0]) # 对训练集中的一个段落进行分类
'fictio'
```

bayes.show_most_informative_features()
最具信息量的特征
              knew = True           fictio : editor =     22.3 : 1.0
           editor = True           editor : fictio =     16.6 : 1.0
            stood = True           fictio : editor =     16.0 : 1.0
         political = True           editor : fictio =     14.5 : 1.0
           nuclear = True           editor : fictio =     12.4 : 1.0
        government = True           editor : fictio =     10.8 : 1.0
           thought = True           fictio : editor =     10.2 : 1.0
           seemed = True           fictio : editor =      7.0 : 1.0
          national = True           editor : fictio =      6.6 : 1.0
           public = True           editor : fictio =      6.5 : 1.0

nltk.classify.accuracy(bayes, test_data) # 检查准确率
0.6842105263157895

你可以看到，该模型在预测测试数据标签时的准确率约为66%；这比抛硬币猜对的概率要高。

这个示例应该让你对使用NLTK分类器有了初步了解。NLTK的功能远不止本章所学的内容。如果你想进一步了解如何使用NLTK进行自然语言处理，请查阅由该库创建者编写的书籍*《Python自然语言处理》*（参见 http://www.nltk.org/book）。

## 总结

NLTK库包含用于处理文本的工具，并附带了可供下载和使用的示例文本。`FreqDist`类让你能够洞察不同单词出现的频率。`Text`类提供了一种便捷的方式来探索新文本。NLTK内置了分类器类，可用于基于训练数据对文本进行分类。

## 练习

- 1. 将简·奥斯汀的小说*《爱玛》*加载为单词、句子和段落。
- 2. 统计刘易斯·卡罗尔的*《爱丽丝梦游仙境》*中单词"Alice"的出现次数。
- 3. 使用`tabulate`查看*《爱丽丝梦游仙境》*中排名前10的单词（不包括标点符号和停用词）。
- 4. 在*《爱丽丝梦游仙境》*中找出与"rabbit"相似的单词。
- 5. 使用语料库`names`找出*《哈姆雷特》*中出现频率最高的10个名字。

# 第三部分

## 中级Python

# 13 函数式编程

> 控制复杂性是计算机编程的本质。
>
> —— 布莱恩·柯林汉

## 本章内容

- 函数式编程简介
- 作用域与状态
- 函数式函数
- 列表推导式
- 生成器

正如你在本书中所见，一个Python程序最基本是由一系列语句组成的，这些语句可以是简单的，也可以是复合的。你组织这些语句的方式会对性能、可读性和易修改性产生影响。一些被广泛采用的方法包括过程式编程、函数式编程和面向对象编程。本章介绍函数式编程的一些概念，包括推导式和生成器，这两者都借鉴自纯函数式语言。

## 函数式编程简介

函数式编程基于函数的数学定义。从这个意义上说，函数将输入映射到输出。对于任何输入，只能有一个输出；换句话说，对于不同的输入，输出总是相同的。一些编程语言，如Haskell和Erlang，严格遵守这一限制。Python足够灵活，可以在没有严格限制的情况下采用一些函数式概念。Python中的函数式编程有时被称为*轻量级函数式编程*。

## 作用域与状态

程序的*状态*包括在该程序某个时刻存在的名称、定义和值，包括函数定义、导入的模块以及分配给变量的值。状态具有所谓的*作用域*——状态在程序中有效的区域。作用域是分层的。当你缩进一段代码时，这段代码就有一个嵌套的作用域。它从周围的非缩进代码继承作用域，但不会直接改变外部作用域。

清单13.1在外部作用域中为变量`a`和`b`设置了值。然后函数的代码块将`a`设置为不同的值并打印两个变量。你可以看到，当函数被调用时，它使用自己定义的变量`a`，但从外部作用域继承了`b`的定义。在外部作用域中，函数赋给`a`的值被忽略，因为它超出了作用域。

清单13.1 **继承作用域**

[点击此处查看代码图片](http://example.com)

```python
a = 'a outer'
b = 'b outer'

def scoped_function():
    a = 'a inner'
    print(a)
    print(b)

scoped_function()
a inner
b outer

print(a)
a outer

print(b)
b outer
```

## 依赖全局状态

到目前为止，本书中的代码大多以过程式方法呈现。在这种方法中，当前状态由当前行之前运行的语句定义。这种状态在程序中共享并在整个过程中被修改。这意味着一个使用状态来确定其输出的函数，对于相同的输入可能会有不同的输出。让我们看一些对比过程式方法和函数式方法的例子。

清单13.2创建了一个函数`describe_the_wind()`，它使用外部作用域中定义的变量`wind`返回一个句子。你可以看到，这个函数的输出将根据这个变量的不同而不同。

清单13.2 **依赖外部作用域**

[点击此处查看代码图片](#)

```python
wind = 'Southeast'

def describe_the_wind():
    return f'The wind blows from the {wind}'

describe_the_wind()
'The wind blows from the Southeast'

wind = 'North'
describe_the_wind()
'The wind blows from the North'
```

一种更函数式的方法是将变量作为参数传递。这样，无论外部状态如何，函数对于传递给它的值都会返回相同的值：

[点击此处查看代码图片](#)

```python
def describe_the_wind(wind):
    return f'The wind blows from the {wind}'

describe_the_wind('Northeast')
'The wind blows from the Northeast'
```

## 改变状态

除了不依赖外部状态外，函数式函数不应直接改变外部状态。清单13.3展示了一个在函数`change_wind()`内部改变外部状态变量`WIND`的程序。注意关键字`global`的使用，它表示要改变一个外部状态变量，而不是在内部状态中定义一个新变量。

清单13.3 **修改外部作用域**

[点击此处查看代码图片](#)

```python
WINDS = ['Northeast', 'Northwest', 'Southeast', 'Southwest']
WIND = WINDS[0]

def change_wind():
    global WIND
    WIND = WINDS[(WINDS.index(WIND) + 1) % 3]

WIND
'Northeast'

change_wind()
WIND
'Northwest'

for _ in WINDS:
    print(WIND)
    change_wind()
Northwest
Southeast
Northeast
Northwest
```

一种更函数式的方法来获得相同的输出是将`winds`变量移入内部状态，并让函数`change_wind()`接受一个参数来确定输出，如清单13.4所示。

清单13.4 **不修改外部作用域**

[点击此处查看代码图片](#)

```python
def change_wind(wind_index):
    winds = ['Northeast', 'Northwest', 'Southeast', 'Southwest']
    return winds[wind_index]

print( change_wind(0) )
Northeast

print( change_wind(1) )
Northwest

print( change_wind(2) )
Southeast

print( change_wind(3) )
Southwest
```

## 改变可变数据

改变外部状态的一种更微妙的方式是通过传递可变对象。记住，可变对象是其内容可以更改的对象，如列表和字典。如果你在外部状态中设置一个变量，将其作为参数传递给一个函数，然后在函数的内部状态中更改其值，那么外部状态版本的变量将保留其原始值。这里有一个例子：

[点击此处查看代码图片](#)

```python
b = 1

def foo(a):
    a = 2

foo(b)
print(b)
1
```

然而，如果你将一个可变对象（例如字典）作为参数传递给函数，那么在函数内部对该对象所做的任何更改都会反映到外部状态中。以下示例定义了一个函数，该函数接受一个字典作为参数并更改其值之一：

[点击此处查看代码图片](https://example.com/code1.png)

```
d = {"vehicle": "ship", "owner": "Joseph Bruce Ismay"}

def change_mutable_data(data):
    '''一个更改可变数据的函数。'''
    data['owner'] = 'White Star Line'

change_mutable_data(d)
print(d)
{'vehicle': 'ship', 'owner': 'White Star Line'}
```

你可以看到，字典 `d` 在传递给此函数后，其值在外部状态中被更改了。

以这种方式更改可变对象的外部作用域可能会导致微妙的错误。避免这种情况的一种方法是（如果数据结构不是太大），在内部作用域中创建一个副本，然后操作该副本：

[点击此处查看代码图片](https://example.com/code2.png)

```
d = {"vehicle": "ship", "owner": "Joseph Bruce Ismay"}

def change_owner(data):
    new_data = data.copy()
    new_data['owner'] = 'White Star Line'
    return new_data

changed = change_owner(d)
changed
{'owner': 'White Star Line', 'vehicle': 'ship'}
```

通过操作副本，更容易看清值是在哪里被更改的。

## 函数式编程函数

来自函数式编程世界的三个内置 Python 函数是 `map()`、`filter()` 和 `reduce()`。

`map()` 函数应用于一个值序列并返回一个 `map` 对象。输入序列可以是任何可迭代类型——即任何可以迭代的对象，例如 Python 序列。返回的 `map` 对象也是可迭代的，因此你可以遍历它或将其转换为列表以查看结果：

[点击此处查看代码图片](https://example.com/code3.png)

```
def grow_flowers(d):
    return d * "🌸"

gardens = map(grow_flowers, [0,1,2,3,4,5])

type(gardens)
map

list(gardens)
['', '🌸', '🌸🌸', '🌸🌸🌸', '🌸🌸🌸🌸', '🌸🌸🌸🌸🌸']
```

你可以为 `map()` 提供一个接受多个参数的函数，并提供多个输入值序列：

[点击此处查看代码图片](https://example.com/code4.png)

```
l1 = [0,1,2,3,4]
l2 = [11,10,9,8,7,6]

def multi(d1, d2):
    return d1 * d2

result = map(multi, l1, l2)
print( list(result) )
[0, 10, 18, 24, 28]
```

请注意，在此示例中，其中一个输入序列比另一个长。`map()` 函数在到达最短输入序列的末尾时停止。

`reduce()` 函数也接受一个函数和一个可迭代对象作为参数。然后它使用该函数根据输入返回一个单一值。例如，如果你想从账户余额中减去一个金额，你可以使用 `for` 循环来完成，如下所示：

[点击此处查看代码图片](https://example.com/code5.png)

```
initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

balance = initial_balance

for debit in debits:
    balance -= debit

balance
6405
```

你可以通过使用 `reduce()` 函数来实现相同的结果，如下所示：

[点击此处查看代码图片](https://example.com/code6.png)

```
from functools import reduce

initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

def minus(a, b):
    return a - b

balance = reduce(minus, debits, initial_balance)
balance
6405
```

`operator` 模块将所有标准运算符作为函数提供，包括用于标准数学运算的函数。你可以使用 `operator.sub()` 函数作为 `reduce()` 的参数，以替代 `minus()` 函数：

[点击此处查看代码图片](https://example.com/code7.png)

```
from functools import reduce
import operator

initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

reduce(operator.sub, debits, initial_balance)
6405
```

`filter()` 函数接受一个函数和一个可迭代对象作为参数。该函数应根据每个项目返回 `True` 或 `False`。结果是一个可迭代对象，仅包含导致函数返回 `True` 的输入值。例如，要仅从字符串中获取大写字母，你可以定义一个函数来测试字符是否大写，并将其和字符串传递给 `filter()`：

[点击此处查看代码图片](https://example.com/code8.png)

```
charles = 'ChArlesTheBald'

def is_cap(a):
    return a.isupper()

retval = filter(is_cap, charles)
list(retval)
['C', 'A', 'T', 'B']
```

我真正推荐使用 lambda 函数的少数情况之一是当你使用 `map()`、`filter()` 和 `reduce()` 函数时。当你进行简单的比较时——例如对于所有小于 10 且大于 3 的数字——你可以使用 lambda 函数和 `range()`，以一种简洁易读的方式实现：

[点击此处查看代码图片](https://example.com/code9.png)

```
nums = filter(lambda x: x > 3, range(10))
list(nums)
[4, 5, 6, 7, 8, 9]
```

## 列表推导式

列表推导式是从函数式编程语言 Haskell 借用的语法（参见 [https://docs.python.org/3/howto/functional.html](https://docs.python.org/3/howto/functional.html)）。Haskell 是一种完全的函数式编程语言，其语法设计本身就适合纯粹的函数式方法。你可以将列表推导式视为一个返回列表的单行 `for` 循环。尽管列表推导式源于函数式编程，但其用法已成为所有 Python 方法中的标准。

### 列表推导式基本语法

列表推导式的基本语法如下：

[点击此处查看代码图片](https://example.com/code10.png)

```
[ <返回的项> for <源项> in <可迭代对象> ]
```

例如，给定一个名称列表，你想将名称更改为标题大写格式（即首字母大写），你可以使用 `x.title()` 作为返回的项，每个名称作为源项：

[点击此处查看代码图片](https://example.com/code11.png)

```
names = ['tim', 'tiger', 'tabassum', 'theodora', 'tanya']
capd = [x.title() for x in names]
capd
['Tim', 'Tiger', 'Tabassum', 'Theodora', 'Tanya']
```

这等同于使用 `for` 循环的过程：

[点击此处查看代码图片](https://example.com/code12.png)

```
names = ['tim', 'tiger', 'tabassum', 'theodora', 'tanya']
capd = []

for name in names:
    capd.append(name.title())

capd
['Tim', 'Tiger', 'Tabassum', 'Theodora', 'Tanya']
```

### 替换 `map` 和 `filter`

你可以使用列表推导式来替代 `map()` 和 `filter()` 函数。例如，以下代码使用一个函数将数字 0 到 5 映射到字符串中：

[点击此处查看代码图片](https://example.com/code13.png)

```
def count_flower_petals(d):
    return f"{d} petals counted so far"

counts = map(count_flower_petals, range(6))

list(counts)
['0 petals counted so far',
 '1 petals counted so far',
 '2 petals counted so far',
 '3 petals counted so far',
 '4 petals counted so far',
 '5 petals counted so far']
```

你可以用以下更简单的列表推导式替换此代码：

[点击此处查看代码图片](https://example.com/code14.png)

```
[f"{x} petals counted so far" for x in range(6)]
['0 petals counted so far',
 '1 petals counted so far',
 '2 petals counted so far',
 '3 petals counted so far',
 '4 petals counted so far',
 '5 petals counted so far']
```

你还可以使用以下语法向列表推导式添加条件：

[点击此处查看代码图片](https://example.com/code15.png)

```
[ <返回的项> for <源项> in <可迭代对象> if <条件> ]
```

通过使用条件，你可以轻松复制 `filter()` 函数的功能。例如，以下 `filter()` 示例仅返回大写字母：

[点击此处查看代码图片](https://example.com/code16.png)

```
characters = ['C', 'b', 'c', 'A', 'b', 'P', 'g', 'S']
def cap(a):
    return a.isupper()

retval = filter(cap, characters)
list(retval)
['C', 'A', 'P', 'S']
```

你可以用以下使用条件的列表推导式替换此函数：

[点击此处查看代码图片](https://example.com/code17.png)

```
characters = ['C', 'b', 'c', 'A', 'b', 'P', 'g', 'S']
[x for x in characters if x.isupper()]
['C', 'A', 'P', 'S']
```

### 多个变量

如果源可迭代对象中的项是序列，你可以使用多个变量来解包它们：

[点击此处查看代码图片](https://example.com/code18.png)

```
points = [(12, 3), (-1, 33), (12, 0)]
[ f'x: {x} y: {y}' for x, y in points ]
['x: 12 y: 3', 'x: -1 y: 33', 'x: 12 y: 0']
```

你可以在同一个列表推导式中使用多个 `for` 语句来执行等效于嵌套 `for` 循环的操作：

[点击此处查看代码图片](https://example.com/code19.png)

```
list_of_lists = [[1,2,3], [4,5,6], [7,8,9]]
[x for y in list_of_lists for x in y]
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### 字典推导式

字典推导式使用与列表推导式类似的语法。

然而，与向`list`追加单个值不同，你需要向字典添加一个键/值对。此示例使用两个`list`中的值来构建一个字典：

```python
names = ['James', 'Jokubus', 'Shaemus']
scores = [12, 33, 23]

{name: score for name in names for score in scores}
{'James': 23, 'Jokubas': 23, 'Shaemus': 23}
```

## 生成器

在处理大型数值范围时，使用`range`对象而非`list`的一个主要优势是，`range`对象会在你请求时才计算结果。这意味着它的内存占用始终很小。生成器允许你使用自己的计算按需创建值，其工作方式与`range`对象类似。

### 生成器表达式

创建生成器的一种方式是通过生成器表达式，它使用与列表推导式相同的语法，只是将外层的方括号替换为圆括号。此示例展示了如何基于相同的计算创建一个`list`和一个生成器，并打印它们：

```python
l_ten = [x**3 for x in range(10)]
g_ten = (x**3 for x in range(10))

print(f"l_ten is a {type(l_ten)}")
l_ten is a <class 'list'>

print(f"l_ten prints as: {l_ten}")
l_ten prints as: [0, 1, 8, 27, 64, 125, 216, 343, 512, 729]

print(f"g_ten is a {type(g_ten)}")
g_ten is a <class 'generator'>

print(f"g_ten prints as: {g_ten}")
g_ten prints as: <generator object <genexpr> at 0x7f3704d52f68>
```

当你打印`list`时，你可以看到其内容；生成器则不然。要从生成器获取一个值，你必须请求下一个值，这可以通过使用`next()`函数来实现：

```python
next(g_ten)
0
```

或者，更常见的是，你可以在`for`循环中遍历生成器：

```python
for x in g_ten:
    print(x)
1
8
27
64
125
216
343
512
729
```

因为生成器只按需生成值，所以无法对它们进行索引或切片：

```python
g_ten[3]
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-6-e7b8f961aa33> in <module>()
      1 
----> 2 g_ten[3]

TypeError: 'generator' object is not subscriptable
```

生成器相对于`list`的一个重要优势是其内存占用。以下示例使用`sys.getsizeof()`函数来比较列表和生成器的大小：

```python
import sys
x = 100000000
l_big = [x for x in range(x)]
g_big = (x for x in range(x))

print(f"l_big is {sys.getsizeof(l_big)} bytes")
l_big is 859724472 bytes

print(f"g_big is {sys.getsizeof(g_big)} bytes")
g_big is 88 bytes
```

## 生成器函数

你可以使用生成器函数来创建复杂的生成器。生成器函数看起来像普通函数，但将`return`语句替换为`yield`语句。生成器保持自己的内部状态，按请求返回值：

```python
def square_them(numbers):
    for number in numbers:
        yield number * number

s = square_them(range(10000))

print(next(s))
0

print(next(s))
1

print(next(s))
4

print(next(s))
9
```

生成器相对于`list`的另一个优势是能够创建无限生成器——即一个没有终点的生成器。无限生成器会返回尽可能多的值。例如，你可以创建一个生成器，按你想要的次数递增一个数字：

```python
def counter(d):
    while True:
        d += 1
        yield d

c = counter(10)

print(next(c))
11

print(next(c))
12

print(next(c))
13
```

清单13.5将四个生成器链接在一起。这是一种有用的方式，可以在保持每个生成器易于理解的同时，仍然利用生成器的即时计算能力。

### 清单13.5 生成器管道

```python
evens = (x*2 for x in range(5000000))
three_factors = (x//3 for x in evens if x%3 == 0)
titles = (f"this number is {x}" for x in three_factors)
capped = (x.title() for x in titles)

print(f"The first call to capped: {next(capped)}")
The first call to capped: This Number Is 0

print(f"The second call to capped: {next(capped)}")
The second call to capped: This Number Is 2

print(f"The third call to capped: {next(capped)}")
The third call to capped: This Number Is 4
```

使用生成器是提高代码性能的好方法。当你遍历大量计算值或不知道需要多少值时，应该考虑使用它们。

## 总结

函数式编程是一种组织程序的方法，对于设计可以并发运行的软件很有用。它基于这样一个理念：函数的内部状态应该被调用它的代码的外部状态改变，或者应该改变调用它的代码的外部状态。对于给定的输入，函数应始终返回相同的值。来自函数式编程世界的三个内置Python函数是`map()`、`filter()`和`reduce()`。使用列表推导式和生成器都是非常Pythonic的创建值序列的方式。当你遍历大量值或不知道需要多少值时，推荐使用生成器。

## 问题

1.  以下代码会打印什么？

```python
a = 1
b = 2

def do_something(c):
    c = 3
    a = 4
    print(a)
    return c

b = do_something(b)
print(a + b)
```

2.  使用`map()`函数，将字符串'omni'转换为列表['oo', 'mm', 'nn', 'ii']。

3.  使用`sum()`函数（用于对序列内容求和）与列表推导式，找出100以下所有正偶数的和。

4.  编写一个生成器表达式，返回不超过1,000的立方数。

5.  斐波那契数列以0和1开始，之后的每个数字都是前两个数字的和。编写一个生成器函数来计算斐波那契数列。

# 14 面向对象编程

> 任何傻瓜都能写出计算机能理解的代码。优秀的程序员写出人类能理解的代码。
>
> — 马丁·福勒

## 本章内容

- 关联状态与功能
- 类与对象
- 特殊函数
- 类继承

面向对象编程是最流行的方法之一。它是一种试图通过组合功能和数据来对对象及其关系进行建模的方法。如果你考虑在代码中对一辆汽车建模，面向对象的方法是将执行加速或刹车等操作的方法以及油箱中的油量等数据附加到同一个对象上。其他方法则会将数据（在这种情况下是油量）与函数定义分开，可能将数据作为参数传递给函数。面向对象方法的一个巨大优势是能够对复杂系统进行人类可理解的表示。

## 组合状态与功能

与函数式方法不同，面向对象编程将数据和功能捆绑在一起，形成称为*对象*的包。可以说Python中的一切都是对象；即使是基本类型也有方法和数据。例如，一个`int`对象不仅保存一个值；它还有方法。其中一个方法是`to_bytes()`方法，它将值转换为其字节表示：

```python
my_num = 13
my_num.to_bytes(8, 'little')
b'\r\x00\x00\x00\x00\x00\x00\x00'
```

更复杂的数据类型，如列表、字符串、字典和Pandas DataFrame，都结合了数据和功能。在Python中，附加到对象上的函数称为*方法*。Python面向对象能力的强大之处在于，你可以使用来自提供库的对象，也可以设计自己的对象。

## 类与实例

对象由类定义。将类视为对象的模板。当你实例化一个类时，你会得到该类类型的一个对象。创建基本类定义的语法如下：

```python
class <class name>():
    <statement>
```

你可以使用`pass`语句来定义一个什么都不做的简单类：

```python
class DoNothing():
    pass
```

实例化类的语法如下：

```python
<class name>()
```

因此，要从`DoNothing`类创建一个名为`do_nothing`的实例，你需要你会这样实例化对象：

```python
do_nothing = DoNothing()
```

如果你检查这个对象的类型：

```python
type(do_nothing)
__main__.DoNothing
```

你会看到它是一个新类型，由 `DoNothing` 类定义。你可以使用内置的 `isinstance()` 函数来确认这一点，该函数测试一个对象是否是特定类的实例：

```python
isinstance(do_nothing, DoNothing)
True
```

定义附加到类的方法的最常见方式是将函数定义缩进到类的内部作用域，使用以下语法：

```python
class <CLASS NAME>():
    def <FUNCTION NAME>():
        <STATEMENT>
```

函数的第一个参数是调用它的实例。按照惯例，这个参数被命名为 `self`。以下示例定义了一个类 `DoSomething`，其中包含一个方法 `return_self()`，该方法返回 `self`，然后创建一个实例并演示 `return_self()` 的返回值实际上是实例本身：

```python
class DoSomething():
    def return_self(self):
        return self

do_something = DoSomething()
```

```python
do_something == do_something.return_self()
True
```

> **注意**
> 尽管在方法定义中需要将 `self` 作为参数，但在调用方法时，你不需要指定 `self`，因为它会在幕后自动传递。

除了 `self` 参数之外，你可以像定义其他函数一样定义方法。你也可以使用 `self` 对象在类定义中创建和访问对象变量，使用以下语法：

```python
self.<VARIABLE NAME>
```

类似地，方法和属性将附加到从类实例化的对象：

```python
class AddAttribute():
    def add_score(self):
        self.score = 14

add_attribute = AddAttribute()
add_attribute.add_score()

add_attribute.score
14
```

要在同一类中从一个方法调用另一个方法，使用以下语法：

```python
self.<METHOD NAME>
```

清单 14.1 演示了如何在同一类中从一个方法调用另一个方法。

## 清单 14.1 **内部调用方法**

```python
class InternalMethodCaller():
    def method_one(self):
        print('Calling method one')

    def method_two(self, n):
        print(f'Method two calling method one {n} times')
        for _ in range(n):
            self.method_one()

internal_method_caller = InternalMethodCaller()
internal_method_caller.method_one()
Calling method one

internal_method_caller.method_two(2)
Method two calling method one  2 times
Calling method one
Calling method one
```

## 私有方法和变量

对象的方法和变量对任何有权访问该对象的人都是可访问的。到目前为止，你看到的方法和变量被称为 *公共* 的，因为它们代表旨在直接使用的数据和功能。有时在定义类的过程中，你需要定义不希望被直接使用的变量或方法。这些被称为 *私有* 属性，它们的实现细节可能会随着类的演变而改变。私有属性由公共方法在内部使用。Python 没有机制来防止访问私有属性，但私有属性的名称通常以下划线开头，如以下示例所示：

```python
class PrivatePublic():
    def _private_method(self):
        print('private')

    def public_method(self):
        # Call private
        self._private_method()
        # ... Do something else
```

## 类变量

你使用语法 `self.<VARIABLE NAME>` 定义的变量被称为 *实例变量*。这些变量绑定到类的各个实例。每个实例可以为其实例变量拥有不同的值。你也可以将变量绑定到类。这些 *类变量* 由该类的所有实例共享。清单 14.2 演示了一个同时具有类变量和实例变量的类。该类的两个实例共享类变量的数据，但实例变量具有唯一的值。请注意，类变量没有附加到实例对象 `self`。

### 清单 14.2 **类变量和实例变量**

```python
class ClassyVariables():
    class_variable = 'Yellow'

    def __init__(self, color):
        self.instance_variable = color

red = ClassyVariables('Red')
blue = ClassyVariables('Blue')

red.instance_variable
'Red'

red.class_variable
'Yellow'

blue.class_variable
'Yellow'

blue.instance_variable
'Blue'
```

## 特殊方法

在 Python 中，一些特殊的方法名称保留用于特定功能。这些包括用于运算符和容器功能以及对象初始化的方法。这些方法中最常用的是 `__init__()` 方法，它在每次实例化对象时被调用。它通常用于为对象设置初始属性值。清单 14.3 定义了一个类 `Initialized`，其中包含一个 `__init__()` 方法，该方法接受一个额外的参数 `n`。当你实例化该类的实例时，必须为该参数提供一个值，然后将其分配给变量 `count`。然后，该变量可以被类中的其他方法作为 `self.count` 访问，或者从实例化的对象作为 `<object>.<attribute>` 访问。

### 清单 14.3 **`__init__` 方法**

```python
class Initialized():
    def __init__(self, n):
        self.count = n

    def increment_count(self):
        self.count += 1

initialized = Initialized(2)
initialized.count
2

initialized.increment_count()
initialized.count
3
```

## 表示方法

方法 `__repr__()` 和 `__str__()` 用于控制对象的表示方式。`__repr__()` 方法旨在提供对象的描述。理想情况下，此描述包括重新创建对象所需的信息。这是当你将对象用作语句时看到的表示。`__str__()` 方法旨在定义一个不那么严格但更人性化的表示。这是当你将对象转换为字符串时的输出，就像 `print()` 函数自动完成的那样。清单 14.4 展示了 `__repr__()` 和 `__str__()` 的使用。

### 清单 14.4 **`__repr__` 和 `__str__`**

```python
class Represented():
    def __init__(self, n):
        self.n = n

    def __repr__(self):
        return f'Represented({self.n})'

    def __str__(self):
        return 'Object demonstrating __str__ and __repr__'

represented = Represented(13)

represented
Represented(13)

r = eval(represented.__repr__())
type(r)
__main__.Represented

r.n
13

str(represented)
'Object demonstrating __str__ and __repr__'

print(represented)
Object demonstrating __str__ and __repr__
```

## 富比较方法

富比较方法用于定义对象在使用 Python 内置运算符时的行为。清单 14.5 展示了如何为各种比较运算符定义方法。`CompareMe` 类使用变量 `score` 来确定比较，仅在必要时回退到变量 `time`。

### 清单 14.5 **比较方法**

```python
class CompareMe():
    def __init__(self, score, time):
        self.score = score
        self.time = time

    def __lt__(self, O):
        """Less than"""
        print('called __lt__')
        if self.score == O.score:
            return self.time > O.time
        return self.score < O.score

    def __le__(self, O):
        """Less than or equal"""
        print('called __le__')
        return self.score <= O.score

    def __eq__(self, O):
        """Equal"""
        print('called __eq__')
        return (self.score, self.time) == (O.score, O.time)

    def __ne__(self, O):
        """Not Equal"""
        print('called __ne__')
        return (self.score, self.time) != (O.score, O.time)

    def __gt__(self, O):
        """Greater Than"""
        print('called __gt__')
        if self.score == O.score:
            return self.time < O.time
        return self.score > O.score

    def __ge__(self, O):
        """Greater Than or Equal"""
        print('called __ge__')
        return self.score >= O.score
```

清单 14.6 使用一些不同的值实例化 `CompareMe` 类，然后测试一些比较运算符。

### 清单 14.6 尝试运算符

可以定义将属性与对象进行比较的比较方法。清单14.7创建了一个类，该类直接将其`score`属性与另一个对象进行比较。这允许你将一个对象与任何可与`int`类型比较的类型进行比较。（为简洁起见，此清单仅实现了小于和等于方法。）

## 清单14.7 与对象进行比较

```python
class ScoreMatters():
    def __init__(self, score):
        self.score = score

    def __lt__(self, O):
        return self.score < O

    def __eq__(self, O):
        return self.score == O
```

```python
my_score = ScoreMatters(14)
my_score == 14.0
True
```

```python
my_score < 15
True
```

在Python代码中定义令人困惑或不合逻辑的比较非常重要。在这些定义中，你需要考虑到最终用户。例如，清单14.8定义了一个类，该类总是比它比较的任何东西都大——甚至比它自己还大。这可能会让该类的最终用户感到困惑。

## 清单14.8 一个令人困惑的大类

```python
class ImAllwaysBigger():
    def __gt__(self, O):
        return True

    def __ge__(self, O):
        return True
```

```python
i_am_bigger = ImAllwaysBigger()
no_i_am_bigger = ImAllwaysBigger()
```

```python
i_am_bigger > "Anything"
True
```

```python
i_am_bigger > no_i_am_bigger
True
```

```python
no_i_am_bigger > i_am_bigger
True
```

```python
i_am_bigger > i_am_bigger
True
```

## 数学运算符方法

Python有用于数学运算的特殊方法。清单14.9定义了一个类，该类实现了`+`、`-`和`*`运算符的方法。该类根据其`.value`变量返回新对象。

**清单14.9 选定的数学运算**

```python
class MathMe():
    def __init__(self, value):
        self.value = value

    def __add__(self, O):
        return MathMe(self.value + O.value)

    def __sub__(self, O):
        return MathMe(self.value - O.value)

    def __mul__(self, O):
        return MathMe(self.value * O.value)

m1 = MathMe(3)
m2 = MathMe(4)
m3 = m1 + m2
m3.value
7

m4 = m1 - m3
m4.value
-4

m5 = m1 * m3
m5.value
21
```

还有更多特殊方法，包括用于位运算和定义支持切片的类容器对象的方法。有关特殊方法的完整列表，请参阅[https://docs.python.org/3/reference/datamodel.html#special-method-names](https://docs.python.org/3/reference/datamodel.html#special-method-names)。

## 继承

面向对象编程中最重要的概念之一就是继承。通过继承，一个类可以将另一个或多个类声明为父类。子类可以使用其父类的方法和变量，就像它们是在子类定义中声明的一样。清单14.10定义了一个类`Person`，然后将其用作另一个类`Student`的父类。

**清单14.10 基本继承**

```python
class Person():
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

class Student(Person):
    def introduce_yourself(self):
        print(f'Hello, my name is {self.first_name}')

barb = Student('Barb', 'Shilala')
barb.first_name
'Barb'

barb.introduce_yourself()
Hello, my name is Barb
```

请注意，方法`Student.introduce_yourself()`使用了变量`Person.first_name`，就像它是在`Student`类中声明的一部分一样。如果你检查实例的类型，你会发现它是`Student`：

```python
type(barb)
__main__.Student
```

重要的是，如果你使用`isinstance()`函数，你可以看到该实例既是`Student`类的实例：

```python
isinstance(barb, Student)
True
```

也是`Person`类的实例：

```python
isinstance(barb, Person)
True
```

当你编写期望跨类具有某些共享行为的代码时，继承非常有用。例如，如果你正在实现一个作业编排系统，你可能期望每种类型的作业都有一个`run()`方法。你可以定义一个带有`run()`方法的父类，而不是测试每种可能的作业类型。任何继承自该父类（因此也是其子类）的作业都将定义`run()`方法，如清单14.11所示。

## 清单14.11 测试基类

```python
class Job():
    def run(self):
        print("I'm running")

class ExtractJob(Job):
    def extract(self, data):
        print('Extracting')

class TransformJob(Job):
    def transform(self, data):
        print('Transforming')

job_1 = ExtractJob()
job_2 = TransformJob()
for job in [job_1, job_2]:
    if isinstance(job, Job):
        job.run()
I'm running
I'm running
```

如果子类定义了一个与其父类中同名的变量或方法，子类的实例将使用子类的定义。例如，假设你定义了一个带有`run()`方法的父类：

```python
class Parent():
    def run(self):
        print('I am a parent running carefully')
```

再假设你定义了一个重新定义该方法的子类：

```python
class Child(Parent):
    def run(self):
        print('I am a child running wild')
```

那么子类的实例将使用子类的定义：

```python
chile = Child()
chile.run()
I am a child running wild
```

有时显式调用父类的方法很有用。例如，从子类的`__init__()`方法中调用父类的`__init__()`方法并不罕见。`super()`函数用于访问父类及其属性。以下示例使用`super()`从子类`Student`中调用`Person.__init__()`：

```python
class person():
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

class student(person):
    def __init__(self, school_name, first_name, last_name):
        self.school_name = school_name
        super().__init__(first_name, last_name)

lydia = student('boxford', 'lydia', 'smith')
lydia.last_name
'smith'
```

继承不限于一个父类或一个层级。一个类可以从另一个类继承，而后者本身又从另一个类继承：

```python
class A():
    pass

class B(A):
    pass

class C(B):
    pass

c = C()
isinstance(c, B)
True

isinstance(c, A)
True
```

一个类也可以从多个父类继承：

```python
class A():
    def a_method(self):
        print(A's method)

class B():
    def b_method(self):
        print(B's method)

class C(A, B):
    pass

c = C()
c.a_method()
A's method

c.b_method()
B's method
```

> 注意
通常，我建议尽可能避免构建过于复杂的继承树。复杂的继承在追踪通过树定义的变量和方法之间的交互时，可能会变得非常难以调试。

> **注意**
关于面向对象设计有很多著述。我建议在开始一个大型面向对象项目之前，进一步研究它，以避免不必要的陷阱。

## 总结

面向对象编程涉及将数据和功能分组到由类定义的对象中。特殊方法允许你定义能够与Python运算符和类协同工作的类，这些类实现了容器行为。类可以从其他类继承定义。

## 问题

1.  在类定义中，变量`self`代表什么？
2.  `__init__()`特殊方法何时被调用？
3.  给定以下类定义：
    ```python
    class Confuzed():
        def __init__(self, n):
            self.n = n
        def __add__(self, O):
            return self.n - O
    ```
    你期望以下代码的结果是什么？
    ```python
    c = Confuzed(12)
    c + 12
    ```
4.  以下代码的输出将是什么？

## 15
## 其他主题

> 程序最重要的特性是它是否实现了用户的意图。
>
> — C.A.R. Hoare

## 本章内容

-   列表排序
-   读写文件
-   `datetime` 对象
-   正则表达式

本章介绍一些 Python 标准库组件，它们是数据科学和通用 Python 编程的强大工具。首先介绍数据排序的各种方法，然后讲解如何使用上下文管理器读写文件。接下来，本章探讨如何使用 `datetime` 对象表示时间。最后，本章介绍如何使用强大的正则表达式库搜索文本。对这些主题至少有一个高层次的理解非常重要，因为它们在生产编程中都被广泛使用。本章将让你对这些主题有足够的熟悉度，以便在需要时能够理解它们。

## 排序

一些 Python 数据结构，如列表、NumPy 数组和 Pandas DataFrame，具有内置的排序功能。你可以直接使用这些数据结构，也可以使用自定义排序函数对其进行定制。

### 列表

对于 Python 列表，你可以使用内置的 `sort()` 方法，该方法会原地排序列表。例如，假设你定义了一个表示鲸鱼的字符串列表：

```python
whales = [ 'Blue', 'Killer', 'Sperm', 'Humpback', 'Beluga', 'Bowhead' ]
```

如果你现在按如下方式使用该列表的 `sort()` 方法：

```python
whales.sort()
```

你会看到列表现在按字母顺序排序了：

```python
whales
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

此方法不返回列表的副本。如果你捕获返回值，会发现它是 `None`：

```python
return_value = whales.sort()
print(return_value)
None
```

如果你想创建一个排序后的列表副本，可以使用 Python 内置的 `sorted()` 函数，它返回一个排序后的列表：

```python
sorted(whales)
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

你可以在任何可迭代对象上使用 `sorted()`，包括列表、字符串、集合、元组和字典。无论可迭代对象的类型如何，此函数都返回一个排序后的列表。如果你在字符串上调用它，它会返回一个排序后的字符列表：

```python
sorted("Moby Dick")
[' ', 'D', 'M', 'b', 'c', 'i', 'k', 'o', 'y']
```

`list.sort()` 方法和 `sorted()` 函数都接受一个可选的 `reverse` 参数，其默认值为 `False`：

```python
sorted(whales, reverse=True)
['Blue', 'Sperm', 'Beluga', 'Killer', 'Bowhead', 'Humpback']
```

`list.sort()` 和 `sorted()` 还接受一个可选的 `key` 参数，用于定义排序方式。例如，要按字符串长度对鲸鱼列表排序，你可以定义一个返回字符串长度的 lambda 函数，并将其作为 key 传递：

```python
sorted(whales, key=lambda x: len(x))
['Blue', 'Sperm', 'Beluga', 'Killer', 'Bowhead', 'Humpback']
```

你也可以定义更复杂的 `key` 函数。以下示例展示了如何定义一个函数，该函数返回字符串的长度，除非该字符串是 'Beluga'，在这种情况下返回 1。这意味着只要其他字符串的长度大于 1，`key` 函数就会按字符串长度排序列表，除了 'Beluga' 会被放在第一位：

```python
def beluga_first(item):
    if item == 'Beluga':
        return 1
    return len(item)

sorted(whales, key=beluga_first)
['Beluga', 'Blue', 'Sperm', 'Killer', 'Bowhead', 'Humpback']
```

你也可以将 `sorted()` 与你定义的类一起使用。清单 15.1 定义了 `Food` 类并实例化了四个实例。然后，它使用 `rating` 属性作为排序键对实例进行排序。

### 清单 15.1 使用 Lambda 对对象进行排序

```python
class Food():
    def __init__(self, rating, name):
        self.rating = rating
        self.name = name

    def __repr__(self):
        return f'Food({self.rating}, {self.name})'

foods = [Food(3, 'Bannana'),
         Food(9, 'Orange'),
         Food(2, 'Tomato'),
         Food(1, 'Olive')]

foods
[Food(3, Bannana), Food(9, Orange), Food(2, Tomato), Food(1, Olive)]

sorted(foods, key=lambda x: x.rating)
[Food(1, Olive), Food(2, Tomato), Food(3, Bannana), Food(9, Orange)]
```

如果你在字典上调用 `sorted()`，它将返回字典键名的排序列表。从 Python 3.7 开始（参见 [https://docs.python.org/3/whatsnew/3.7.html](https://docs.python.org/3/whatsnew/3.7.html)），字典键按其插入字典的顺序出现。清单 15.2 基于 [https://www.whalefacts.org/how-big-are-whales/](https://www.whalefacts.org/how-big-are-whales/) 的数据创建了一个鲸鱼重量的字典。它打印字典键以演示它们保留了插入顺序。然后，你使用 `sorted()` 获取按字母数字排序的键名列表，并按顺序打印鲸鱼名称和重量。

### 清单 15.2 对字典键进行排序

```python
weights = {'Blue': 300000,
           'Killer': 12000,
           'Sperm': 100000,
           'Humpback': 78000,
           'Beluga': 3500,
           'Bowhead': 200000 }

for key in weights:
    print(key)
```

```
Blue
Killer
Sperm
Humpback
Beluga
Bowhead
```

```python
sorted(weights)
```

```
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

```python
for key in sorted(weights):
    print(f'{key} {weights[key]}')
```

```
Beluga 3500
Blue 300000
Bowhead 200000
Humpback 78000
Killer 12000
Sperm 100000
```

Pandas DataFrame 有一个排序方法 `.sort_values()`，它接受一个可以排序的列名列表（参见清单 15.3）。

### 清单 15.3 对 Pandas DataFrame 进行排序

```python
import pandas as pd
data = {'first': ['Dan', 'Barb', 'Bob'],
        'last': ['Huerando', 'Pousin', 'Smith'],
        'score': [0, 143, 99]}

df = pd.DataFrame(data)
df
```

| | first | last | score |
|---|---|---|---|
| 0 | Dan | Huerando | 0 |
| 1 | Bob | Pousin | 143 |
| 2 | Bob | Smith | 99 |

```python
df.sort_values(by=['last','first'])
```

| | first | last | score |
|---|---|---|---|
| 0 | Bob | Pousin | 143 |
| 1 | Bob | Smith | 99 |
| 2 | Dan | Huerando | 0 |

### 读写文件

你已经看到 Pandas 可以直接将各种文件读入 DataFrame。有时，你会希望在不使用 Pandas 的情况下读写文件数据。Python 有一个内置函数 `open()`，给定一个路径，它将返回一个打开的文件对象。以下示例展示了我如何从主目录打开一个配置文件（尽管你可以使用任何文件路径）：

```python
read_me = open('/Users/kbehrman/.vimrc')
read_me
<_io.TextIOWrapper name='/Users/kbehrman/.vimrc' mode='r' encoding='UTF-8'>
```

你可以使用 `.readline()` 方法从文件对象读取一行：

```python
read_me.readline()
'set nocompatible\n'
```

文件对象会跟踪你在文件中的位置。每次后续调用 `.readline()` 时，下一行将作为字符串返回：

```python
read_me.readline()
'filetype off\n'
```

完成操作后关闭文件连接非常重要，否则可能会干扰再次打开文件的能力。你可以使用 `close()` 函数来完成此操作：

```python
read_me.close()
```

### 上下文管理器

使用上下文管理器复合语句是自动关闭文件的一种方式。这种类型的语句以关键字 `with` 开头，并在退出其本地状态时关闭文件。以下示例使用上下文管理器打开文件，并使用 `readlines()` 方法读取它：

```python
with open('/Users/kbehrman/.vimrc') as open_file:
    data = open_file.readlines()
```

```python
data[0]
'set nocompatible\n'
```

文件内容作为字符串列表读取并分配给名为 data 的变量，然后退出上下文，文件对象自动关闭。

打开文件时，文件对象默认准备以文本形式读取。你可以指定其他状态，例如读取二进制（`'rb'`）、写入（`'w'`）和写入二进制（`'wb'`）。以下示例使用 `'w'` 参数写入新文件：

```python
text = 'My intriguing story'

with open('/Users/kbehrman/my_new_file.txt', 'w') as open_file:
    open_file.write(text)
```

以下是如何检查文件是否确实已创建的方法：

```python
!ls /Users/kbehrman
```

```
Applications     Downloads        Movies           Public
Desktop          Google Drive     Music            my_new_file.txt
```

文档库 图片 sample.json

JSON是一种用于传输和存储数据的常见格式。Python标准库包含一个用于JSON转换的模块。该模块可以在JSON字符串和Python类型之间进行转换。本示例展示了如何打开并读取JSON文件：

点击此处查看代码图片

```python
import json

with open('/Users/kbehrman/sample.json') as open_file:
    data = json.load(open_file)
```

## datetime 对象

对随时间变化的值进行建模的数据，称为*时间序列数据*，在解决数据科学问题时经常使用。为了使用这类数据，你需要一种表示时间的方法。一种常见的方式是使用字符串。如果你需要更多功能，例如能够轻松地进行加减运算，或者方便地提取年、月、日的值，你就需要更复杂的工具。Datetime库提供了多种建模时间的方式，以及用于时间值操作的实用功能。`datetime.datetime()`类表示一个精确到微秒的时间点。清单15.4演示了如何创建一个`datetime`对象并访问其部分值。

### 清单15.4 datetime 属性

点击此处查看代码图片

```python
from datetime import datetime

dt = datetime(2022, 10, 1, 13, 59, 33, 10000)
dt
datetime.datetime(2022, 10, 1, 13, 59, 33, 10000)

dt.year
2022

dt.month
10

dt.day
1

dt.hour
13

dt.minute
59

dt.second
33

dt.microsecond
10000
```

你可以使用`datetime.now()`函数获取当前时间的对象：

点击此处查看代码图片

```python
datetime.now()
datetime.datetime(2021, 3, 7, 13, 25, 22, 984991)
```

你可以使用`datetime.strptime()`和`datetime.strftime()`函数在字符串和`datetime`对象之间进行转换。这两个函数都依赖于定义字符串处理方式的格式代码。这些格式代码在Python文档中有定义，地址为 [https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior](https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior)。

清单15.5使用格式代码`%Y`表示四位数年份，`%m`表示两位数月份，`%d`表示两位数日期，从字符串创建一个`datetime`对象。然后，你可以使用表示两位数年份的`%y`来创建一个新的字符串版本。

### 清单15.5 `datetime` 对象与字符串的相互转换

点击此处查看代码图片

```python
dt = datetime.strptime('1968-06-20', '%Y-%m-%d')
dt
datetime.datetime(1968, 6, 20, 0, 0)

dt.strftime('%m/%d/%y')
'06/20/68'
```

你可以使用`datetime.timedelta`类创建一个相对于现有`datetime`对象的新`datetime`对象：

点击此处查看代码图片

```python
from datetime import timedelta
delta = timedelta(days=3)

dt - delta
datetime.datetime(1968, 6, 17, 0, 0)
```

Python 3.9引入了一个名为`zoneinfo`的新包，用于设置时区。使用这个包，可以轻松地设置`datetime`对象的时区：

点击此处查看代码图片

```python
from zoneinfo import ZoneInfo

dt = datetime(2032, 10, 14, 23, tzinfo=ZoneInfo("America/Jujuy"))
dt.tzname()
'-03'
```

> **注意**
> 截至本书撰写时，Colab仍在运行Python 3.7，因此你可能还无法使用`zoneinfo`。

`datetime`库还包含一个`datetime.date`类：

点击此处查看代码图片

```python
from datetime import date

date.today()
datetime.date(2021, 3, 7)
```

这个类与`datetime.datetime`类似，但它只跟踪日期，不跟踪一天中的时间。

## 正则表达式

本章介绍的最后一个包是正则表达式库`re`。正则表达式（regex）提供了一种用于在文本中搜索的复杂语言。你可以将搜索模式定义为一个字符串，然后用它来搜索目标文本。在最简单的层面上，搜索模式可以就是你要匹配的文本。以下示例定义了包含船长及其电子邮件地址的文本。然后使用`re.match()`函数搜索此文本，该函数返回一个`match`对象：

点击此处查看代码图片

```python
captains = '''Ahab: ahab@pequod.com
    Peleg: peleg@pequod.com
    Ishmael: ishmael@pequod.com
    Herman: herman@acushnet.io
    Pollard: pollard@essex.me'''

import re
re.match("Ahab:", captains )
<re.Match object; span=(0, 5), match='Ahab:'>
```

你可以将此匹配结果与`if`语句一起使用，其代码块仅在文本匹配时执行。

点击此处查看代码图片

```python
if re.match("Ahab:", captains ):
    print("We found Ahab")
We found Ahab
```

`re.match()`函数从字符串的开头进行匹配。如果你尝试匹配源字符串中靠后的子字符串，它将不会匹配：

点击此处查看代码图片

```python
if re.match("Peleg", captains):
    print("We found Peleg")
else:
    print("No Peleg found!")
No Peleg found!
```

如果你想匹配文本中包含的任何子字符串，请使用`re.search()`函数：

点击此处查看代码图片

```python
re.search("Peleg", captains)
<re.Match object; span=(22, 27), match='Peleg'>
```

### 字符集

字符集提供了定义更通用匹配的语法。字符集的语法是用方括号括起来的一组字符。要搜索0或1的首次出现，你可以使用这个字符集：

```
"[01]"
```

要搜索一个元音字母后跟一个标点符号的首次出现，你可以使用这个字符集：

```
"[aeiou][!,.?;]"
```

你可以在字符集中使用连字符表示一个字符范围。对于任何数字，你可以使用语法`[0-9]`，对于任何大写字母，使用`[A-Z]`，对于任何小写字母，使用`[a-z]`。你可以在字符集后跟一个`+`来匹配一个或多个实例。你可以在字符集后跟一个花括号中的数字来匹配连续出现的确切次数。清单15.6演示了字符集的使用。

### 清单15.6 字符集

点击此处查看代码图片

```python
re.search("[A-Z][a-z]", captains)
<re.Match object; span=(0, 2), match='Ah'>

re.search("[A-Za-z]+", captains)
<re.Match object; span=(0, 4), match='Ahab'>

re.search("[A-Za-z]{7}", captains)
<re.Match object; span=(46, 53), match='Ishmael'>

re.search("[a-z]+\@[a-z]+\.[a-z]+", captains)
<re.Match object; span=(6, 21), match='ahab@pequod.com'>
```

### 字符类

字符类是预定义的字符组，用于更方便的匹配。你可以在re文档中查看完整的字符类列表（参见 https://docs.python.org/3/library/re.html）。一些常用的字符类包括：`\d`表示数字字符，`\s`表示空白字符，`\w`表示单词字符。单词字符通常匹配单词中常用的所有字符，以及数字和下划线。

要搜索一个被单词字符包围的数字的首次出现，你可以使用"\w\d\w"：

点击此处查看代码图片

```python
re.search("\w\d\w", "His panic over Y2K was overwhelming.")
<re.Match object; span=(15, 18), match='Y2K'>
```

你可以使用`+`或花括号来表示字符类的多次连续出现，其方式与字符集相同：

点击此处查看代码图片

```python
re.search("\w+\@\w+\.\w+", captains)
<re.Match object; span=(6, 21), match='ahab@pequod.com'>
```

### 分组

如果你将正则表达式模式的部分用括号括起来，它们就变成了一个组。你可以通过match对象的group()方法访问这些组。组是按编号的，其中组0是整个匹配：

点击此处查看代码图片

```python
m = re.search("(\w+)\@(\w+)\.(\w+)", captains)

print(f'Group 0 is {m.group(0)}')
Group 0 is ahab@pequod.com

print(f'Group 1 is {m.group(1)}')
Group 1 is ahab

print(f'Group 2 is {m.group(2)}')
Group 2 is pequod

print(f'Group 3 is {m.group(3)}')
Group 3 is com
```

### 命名分组

通常，按名称引用分组比使用数字更有用。定义命名分组的语法如下：

```
(?P<GROUP_NAME>PATTERN)
```

然后，你可以使用组名而不是编号来获取组：

点击此处查看代码图片

```python
m = re.search("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)", captains)

print(f'''
Email address: {m.group()}
Name: {m.group("name")}
Secondary level domain: {m.group("SLD")}
Top level Domain: {m.group("TLD")}''')
Email address: ahab@pequod.com
Name: ahab
Secondary level domain: pequod
Top level Domain: com
```

### 查找所有匹配

到目前为止，你只能找到第一个匹配项。你可以使用`re.findall()`函数来匹配所有出现的项。函数将每个匹配项作为字符串返回：

```
re.findall("\w+\@\w+\.\w+", captains)
['ahab@pequod.com',
 'peleg@pequod.com',
 'ishmael@pequod.com',
 'herman@acushnet.io',
 'pollard@essex.me']
```

如果你定义了分组，`re.findall()` 会将每个匹配项作为字符串元组返回，其中每个字符串对应一个分组的匹配内容：

```
re.findall("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)", captains)
[('ahab', 'pequod', 'com'),
 ('peleg', 'pequod', 'com'),
 ('ishmael', 'pequod', 'com'),
 ('herman', 'acushnet', 'io'),
 ('pollard', 'essex', 'me')]
```

## 查找迭代器

如果你需要在大型文本中搜索所有匹配项，可以使用 `re.finditer()`。该函数返回一个迭代器，每次迭代都会返回下一个匹配项：

```
iterator = re.finditer("\w+\@\w+\.\w+", captains)

print(f"An {type(iterator)} object is returned by finditer" )
An <class 'callable_iterator'> object is returned by finditer

m = next(iterator)
f"""The first match, {m.group()} is processed
without processing the rest of the text"""
'The first match, ahab@pequod.com is processed
without processing the rest of the text'
```

## 替换

你不仅可以使用正则表达式进行匹配，还可以用于替换。`re.sub()` 函数接受匹配模式、替换字符串和源文本：

```
re.sub("\d", "#", "Your secret pin is 12345")
'Your secret pin is #####'
```

## 使用命名分组进行替换

你可以使用以下语法在替换字符串中引用命名分组：

```
\g<GROUP_NAME>
```

要反转 captains 文本中的电子邮件地址，可以使用如下替换：

```
new_text = re.sub("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)",
                  "\g<TLD>.\g<SLD>.\g<name>", captains)

print(new_text)
Ahab: com.pequod.ahab
Peleg: com.pequod.peleg
Ishmael: com.pequod.ishmael
Herman: io.acushnet.herman
Pollard: me.essex.pollard
```

## 编译正则表达式

编译正则表达式模式有一定的开销。如果你多次使用同一个正则表达式，编译一次会更高效。你可以使用 `re.compile()` 函数来实现，该函数根据匹配模式返回一个编译后的正则表达式对象：

```
regex = re.compile("\w+: (?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)")
regex
re.compile(r'\w+: (?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)',
re.UNICODE)
```

该对象具有与许多 `re` 函数对应的方法，例如 `match()`、`search()`、`findall()`、`finditer()` 和 `sub()`，如 [清单 15.7](Listing 15.7) 所示。

### 清单 15.7 编译后的正则表达式

```
regex.match(captains)
<re.Match object; span=(0, 21), match='Ahab: ahab@pequod.com'>

regex.search(captains)
<re.Match object; span=(0, 21), match='Ahab: ahab@pequod.com'>

regex.findall(captains)
[('ahab', 'pequod', 'com'),
 ('peleg', 'pequod', 'com'),
 ('ishmael', 'pequod', 'com'),
 ('herman', 'acushnet', 'io'),
 ('pollard', 'essex', 'me')]

new_text = regex.sub("Ahoy \g<name>!", captains)
print(new_text)
Ahoy ahab!
Ahoy peleg!
Ahoy ishmael!
Ahoy herman!
Ahoy pollard!
```

## 总结

本章介绍了数据排序、文件对象、`Datetime` 库和 `re` 库。对于任何 Python 开发者来说，对这些主题有基本的了解都很重要。你可以使用 `sorted()` 函数或对象的 `sort()` 方法（例如列表对象附带的方法）进行排序。你可以使用 `open()` 函数打开文件，并且在文件打开期间，可以从中读取或写入数据。`Datetime` 库对时间进行建模，在处理时间序列数据时特别有用。最后，你可以使用 `re` 库来定义复杂的文本搜索。

## 问题

- 1. 在以下示例中，`sorted_names` 的最终值是什么？

```python
names = ['Rolly', 'Polly', 'Molly']
sorted_names = names.sort()
```

- 2. 你将如何对列表 `nums = [0, 4, 3, 2, 5]` 进行降序排序？

- 3. 上下文管理器处理了哪些特定于文件对象的清理工作？

- 4. 你将如何从以下变量创建一个 `datetime` 对象：

```python
year = 2022
month = 10
day = 14
hour = 12
minute = 59
second = 11
microsecond = 100
```

- 5. 在正则表达式模式中，`\d` 代表什么？

# 章末问题答案

这里列出了每章末尾问题的答案。

## 第 1 章

- 1. Jupyter notebooks。
- 2. 文本和代码。
- 3. 使用左侧导航栏“文件”部分中的“挂载云端硬盘”按钮。
- 4. Google Colab 中的 Python。

## 第 2 章

- 1. `int`
- 2. 它们将正常执行。
- 3. `raise LastParamError`
- 4. `print("Hello")`
- 5. `2**3`

## 第 3 章

- 1. `'a' in my_list`
- 2. `my_string.count('b')`
- 3. `my_list.append('a')`
- 4. 是
- 5. range(3, 14)

## 第 4 章

- 1. dict(name='Smuah', height=62)

或

{'name':'Smuah', 'height':62}

或

```python
dict([['name','Smuah'],['height',62]])
```

- 2. student['gpa'] = 4.0
- 3. data.get('settings')
- 4. 可变对象的数据可以更改；不可变对象的数据在创建后无法更改。
- 5. set("lost and lost again")

## 第 5 章

- 1. Biya []
- 2. Hiya Henry
- 3. for x in range(9):
        if x not in (3, 5, 7):
            print(x)

## 第 6 章

- 1. 'after-nighttime'
- 2. 'before-nighttime'
- 3. 一个错误。
- 4. @standard_logging
- 5. a
   b
   1

## 第 7 章

- 1. NumPy 数组只包含一种数据类型。
   NumPy 数组执行逐元素操作。
   NumPy 数组具有矩阵数学方法。
- 2. array([[1, 3],
         [2, 9]])
- 3. array([[0, 1, 0],
         [4, 2, 9]])
- 4. 5, 2, 3
- 5. poly1d((6,2,5,1,-10))

## 第 8 章

- 1. stats.norm(loc=15)
- 2. nrm.rvs(25)
- 3. scipy.special
- 4. std()

## 第 9 章

- 1.

```python
df = pd.DataFrame({'Sample Size(mg)': [ 0.24, 2.34, 0.0234 ],
                  '%P': [40, 34, 12 ],
                  '%Q': [60, 66, 88 ]})
```

或

```python
df = pd.DataFrame([[ 0.24, 40, 60 ],
                  [ 2.34, 34, 66],
                  [0.0234, 12, 88 ]],
                  columns=[ 'Sample Size(mg) ', '%P', '%Q'
])
```

- 2.

```python
df['Total Q'] = df['%Q']/df['Sample Size(mg)']
```

或

```python
df['Total Q'] = df.loc[:,'%Q']/df.loc[:,'Sample Size(mg)']
```

或

```python
df['Total Q'] = df.iloc[:,2]/df.iloc[:,0]
```

- 3. df.loc[:, ['%P', '%Q']] / 100

## 第 10 章

- 1. plt.plot(data['X'], data['Y']

- 2. plt.plot(data['X'], data['Y'])

- 3.

```python
fig, (ax1, ax2) = plt.subplots(1, 2)
ax1.plot(data['X'], data['Y'])
ax2.plot(data['X'], data['Y1'])
fig.show()
```

或

```python
fig, (ax1, ax2) = plt.subplots(1, 2)
ax1.plot('X','Y', data=data)
ax2.plot('X','Y1', data=data)
fig.show()
```

## 第 11 章

- 1. 转换数据。
- 2. 为了避免过拟合。
- 3. 测试模型的准确性。

## 第 12 章

- 1.

```python
gutenberg.words('austen-emma.txt')
gutenberg.sents('austen-emma.txt')
gutenberg.paras('austen-emma.txt')
```

- 2.

```python
alice = gutenberg.words('carroll-alice.txt')
alice['Alice']
```

- 3.

```python
alice = gutenberg.words('carroll-alice.txt')
alice_r = []
for word in alice_w:
    if word not in string.punctuation:
        if word.lower() not in english_stopwords:
            alice_r.append(word)
alice_dist = nltk.FreqDist(alice_r)
alice_dist.tabulate(10)
```

- 4.

```python
alice = Text(gutenberg.words('carroll-alice.txt'))
alice.similar('rabbit')
```

- 5.

```python
nltk.download('names')
names = nltk.corpus.names
all_names = names.words('male.txt')
all_names.extend( names.words('female.txt') )
hamlet_w = gutenberg.words('shakespeare-hamlet.txt')
hamlet_names = []
for word in hamlet_w:
    if word in all_names:
        hamlet_names.append(word)

hamlet_dist = nltk.FreqDist(hamlet_names)
hamlet_dist.most_common(5)
```

## 第 13 章

- 1. 4
   4

- 2.

```python
list(map(lambda x: f'{x}'*2, 'omni'))
```

## 第14章

1.  类的当前实例。
2.  当对象被实例化时。
3.  0
4.  Hello from A
   Goodbye from B

## 第15章

1.  None
2.  nums.sort(reverse=True)
3.  关闭文件对象。
4.  datetime(year, month, day, hour, minute, second, microsecond)
5.  一个数字。

# 索引

## A

-   匿名函数, 80
-   Anscombe, F., 135
-   apply() 方法, 132–133
-   参数, 30
-   数组
    -   广播, 98–99
        -   扩展维度, 99–100
    -   更改值, 91
    -   副本，更改值, 95
    -   创建, 86–88
        -   一维, 87
        -   二维, 88
        -   使用 reshape 方法, 88–89
    -   逐元素操作, 91–92
    -   过滤值, 92–94
    -   索引, 89–90
    -   矩阵操作, 96–97
    -   方法, 95–96
    -   一维, 87
    -   序列和, 91
    -   自动设置类型, 97
    -   显式设置类型, 97–98
    -   切片, 89–90
    -   二维, 88
        -   索引和切片, 90
    -   视图, 94
        -   更改值, 94
-   assert 语句, 16–17
-   赋值语句, 17
-   属性, 22
-   轴, 136, 143–144

## B

-   二项分布, 105–107
-   Bokeh, 149–150
-   布尔运算符, 14, 58–59, 125
    -   DataFrame 和, 126–127
-   括号语法, 121–122
-   break 语句, 64
-   break 语句, 19
-   广播, 98–99
    -   扩展维度, 99–100
-   内置类型, 14

## C

-   单元格, 4–5
-   字符类, 209
-   字符集, 208–209
-   类, 22, 188–189
    -   datetime.date, 207
    -   继承, 196–199
    -   变量, 190–191
-   分类器类, 166
-   代码块, 56, 63–64
-   collocations() 方法, 165
-   列
    -   创建, 128
    -   更新, 129
-   比较运算符, 57–58, 93–94
-   编译正则表达式, 211–212
-   复合语句, 55
    -   if, 59–62
    -   结构, 56
-   concordance() 方法, 165
-   构造函数
    -   dict(), 38
    -   list(), 29
    -   tuple(), 29
-   上下文管理器, 205
-   continue 语句, 19
-   连续分布, 108
    -   指数分布, 110
    -   正态分布, 108–110
    -   均匀分布, 110–111
-   控制语句, 56, 68
-   副本，更改值, 95
-   语料库读取器, 160
    -   加载文本, 160–161
    -   分词器, 161
-   语料库，下载, 166–167

## 创建

-   数组, 86–88
    -   一维, 87
    -   二维, 88
    -   使用 reshape 方法, 88–89
-   列, 128
-   DataFrame, 114
    -   从字典, 114–115
    -   从文件, 116
    -   从列表的列表, 115–116
-   datetime 对象, 206
-   字典, 38
-   列表, 29–30
-   元组, 29–30

## D

-   DataFrame, 113
    -   访问数据, 120–121
    -   apply() 方法, 132–133
    -   布尔运算符, 126–127
    -   括号语法, 121–122
    -   列
        -   创建, 128
        -   更新, 129
    -   创建, 114
        -   从字典, 114–115
        -   从文件, 116
        -   从列表的列表, 115–116
    -   数据操作, 129–131
    -   describe 方法, 118
        -   exclude 参数, 120
        -   include 关键字, 119–120
        -   percentiles 参数, 118–119
    -   head 方法, 117
    -   交互, 117
    -   交互式显示, 133
    -   操作, 127–128, 129
    -   掩码和过滤, 125–126
    -   方法, 128
    -   优化访问
        -   按索引, 124
        -   按标签, 123–124
    -   replace 方法, 131–132
    -   排序, 204
    -   tail 方法, 118
-   datetime 对象, 207
    -   创建, 206
    -   设置时区, 207
    -   将字符串转换为, 207
-   装饰器, 76–77, 79
    -   语法, 79–80
-   del() 函数, 40
-   delete 语句, 18
-   describe 方法, 118
    -   exclude 参数, 120
    -   include 关键字, 119–120
    -   percentiles 参数, 118–119
-   dict() 构造函数, 38
-   dict_key 视图, 41–42
-   字典, 37–39
    -   检查键, 43
    -   创建, 38
    -   从字典创建 DataFrame, 114–115
    -   get 方法, 43–44
    -   hash() 方法, 45
    -   键/值对
        -   添加, 39
        -   更新, 39
    -   移除项, 39–40
    -   有效的键类型, 44–45
-   字典推导式, 181
-   字典视图, 40–42
    -   dict_key, 41–42
    -   key_item, 42
-   difference() 方法, 51
-   离散分布, 105
    -   二项分布, 105–107
    -   泊松分布, 107–108
-   不相交集合, 48
-   dispersion_plot() 方法, 165–166
-   文档字符串, 68–69
-   点表示法, 22
-   下载，语料库, 166–167

## E

-   elif 语句, 62
-   else 语句, 61
-   相等运算符, 56–57, 125
-   估计器, 156
-   异常, 18–19
-   指数分布, 110
-   表达式, 16
    -   生成器, 182–183
-   extend 方法, 31

## F

-   图形, 136
-   fileids() 方法, 160
-   文件
    -   从文件创建 DataFrame, 116
    -   Google Colab, 9–10
    -   打开, 205
    -   读写, 204–205
-   filter() 函数, 179
    -   用列表推导式替换, 180
-   过滤，DataFrame, 125–126
-   find 迭代器, 211
-   findall() 方法, 165
-   展平嵌套列表, 167
-   for 循环, 63–64
-   FreqDist 类
    -   内置 plot 方法, 164
    -   方法, 164
-   频率分布, 161–162
    -   过滤停用词, 163–164
    -   移除标点符号, 162–163
-   frozensets, 53
-   f-字符串, 34
-   函数式编程, 173, 174–175
    -   更改可变数据, 176–177
    -   字典推导式, 181
    -   filter() 函数, 179
    -   生成器, 182
        -   表达式, 182–183
        -   函数, 183–184
    -   lambda 函数, 179
    -   列表推导式, 179
        -   条件语句和, 181
        -   多个变量, 181
        -   用列表推导式替换 map() 和 filter(), 180
        -   语法, 179–180
    -   map() 函数, 177–178
    -   operator 模块, 179
    -   reduce() 函数, 178, 179
    -   作用域, 173–174
        -   继承, 174
        -   外部, 175–176
        -   状态, 174
-   函数, 15, 67
    -   匿名, 80
    -   控制语句, 68
    -   datetime.now(), 206
    -   装饰器, 76–77, 79
        -   语法, 79–80
    -   del(), 40
    -   文档字符串, 68–69
    -   生成器, 183–184
    -   辅助, 33–34
    -   lambda, 179
    -   len, 27
    -   max, 28
    -   min, 28
    -   嵌套, 77
    -   嵌套包装, 78–79
    -   open(), 204–205
    -   作为参数, 78
    -   参数, 69–70
        -   默认值, 71–72
        -   关键字赋值, 70–71
        -   关键字通配符, 74–75
        -   可变默认值, 72–73
        -   位置通配符, 74
        -   仅位置, 73
    -   re.compile(), 211
    -   re.findall(), 210
    -   re.finditer(), 211
    -   re.match(), 207–208
    -   re.search(), 208
    -   return 语句, 75
    -   reversed, 41
    -   作用域, 75–76
    -   sorted(), 202–204
    -   包装, 77–78
-   future 语句, 20

## G

-   生成器, 182
    -   表达式, 182–183
    -   函数, 183–184
-   get 方法, 43–44
-   global 语句, 20
-   Google Colab, 5–6
    -   代码单元格, 9
    -   代码片段, 11
    -   现有集合和, 11
    -   文件, 9–10
    -   标题, 7–8
    -   LaTeX, 8–9
    -   笔记本，管理, 10
    -   shell 命令, 11–12
    -   系统别名, 11–12
    -   文本单元格, 6–8
-   组, 209–210
    -   命名, 210

## H

-   hash() 方法, 45
-   head 方法, 117
-   辅助函数, 33–34
-   高级编程语言, 15

## I

-   if 语句, 59–62
-   不可变对象, 44–45
-   import 语句, 19–20
-   index 方法, 28
-   索引, 26
    -   数组, 89–90
    -   DataFrame 和, 124
-   不等运算符, 56–57
-   继承, 196–199
-   继承作用域, 174
-   安装，NumPy, 86
-   实例, 188
-   与 DataFrame 数据交互, 117
-   查询, 27–28
-   交集, 51
-   ints, 14
    -   numerator 属性, 22
-   issuperset() 方法, 50
-   items() 方法, 40

## J-K

-   JSON 文件，打开和读取, 205
-   Jupyter 笔记本, 4–5
-   Keras, 153
-   key_item 视图, 42
-   keys() 方法, 40
-   键/值对, 37
    -   添加, 39
    -   更新, 39

## L

-   标签，DataFrame 访问和, 123–124
-   lambda 函数, 80, 179
-   LaTeX, 8–9
-   len 函数, 27
-   库。*另见* NumPy; SciPy
    -   机器学习, 153–154
    -   SciPy, 103
    -   第三方, 85
    -   可视化，matplotlib, 135–136
-   列表推导式, 179
    -   条件语句和, 181

## M

**机器学习，153。*另见* Scikit-learn**

- 过拟合，155
- 划分测试与训练数据，155–156
- 监督学习与无监督学习，154
- 转换，154–155

**魔法函数，12**

**操作DataFrame，127–128，129**

**map()函数，177–178**

- 用列表推导式替换，180

**Markdown，6**

**数学运算，21–22**

**数学运算符方法，195–196**

**matplotlib，135–136**

- 颜色，139
- 创建多个坐标轴，143–144
- 标签数据，140–141
- 线型，138
- 标记类型，137–138
- 面向对象风格，143
- 绘制多组数据，141–143
- 设置绘图样式，137，139–140

**矩阵运算，96–97**

**max函数，28**

**方法，188–190**

- to_bytes()，187–188
- apply()，132–133
- 数组与，95–96
- collocations()，165
- concordance()，165
- count，28
- DataFrame，128
- describe，118
    - exclude参数，120
    - include关键字，119–120
    - percentiles参数，118–119
- difference()，51
- disjoint()，48
- dispersion_plot()，165–166
- extend，31
- fileids()，160
- findall()，165
- get，43–44
- hash()，45
- head，117
- index，28
- 继承，196–199
- intersection()，51
- issuperset()，50
- items()，40
- keys()，40
- 数学运算符，195–196
- min()，125
- pop，30
- 私有，190
- 公有，190
- replace，131–132
- 表示，192
- reverse，32
- 富比较，192–195
- similar()，165
- sort，32
- sort()，201–202
- 特殊，191
- subset()，49
- symmetric difference()，51
- tail，118
- union()，50
- values()，40

**min函数，28**

**min()方法，125**

**MinMaxScaler转换器，154–155**

**多条语句，16**

**可变对象，44，176–177**

## N

**命名组，210**

- 替换与，211

**自然语言处理，159**

*《Python自然语言处理》*，169

**嵌套函数，77**

**嵌套列表，31**

**嵌套包装函数，78–79**

**NLTK（自然语言工具包），159**

- 分类器类，166
    - 定义特征，168
    - 下载语料库，166–167
    - 展平嵌套列表，167
    - 标注数据，167
    - 训练与测试，168–169
- 语料库读取器，160
    - 加载文本，160–161
    - 分词器，161
- fileids()方法，160
- FreqDist类
    - 内置绘图方法，164
    - 方法，164
- 频率分布，161–162
    - 过滤停用词，163–164
    - 移除标点符号，162–163
- 示例文本，159–160
- Text类，165
    - collocations()方法，165
    - concordance()方法，165
    - dispersion_plot()方法，165–166
    - findall()方法，165
    - similar()方法，165

**NoneType，15**

**nonlocal语句，20**

**正态分布，108–110**

**笔记本，4–5**

- Google Colab，5–6
- Jupyter，4–5
- 管理，10

**数值类型，14**

**NumPy。*另见* 数组；SciPy**

- 创建数组，86–87
- 安装与导入，86
- 多项式，100–101

## O

**面向对象编程，187**

- 类，188–189
    - 变量，190–191
- 继承，196–199
- 实例，188
- 方法，188–190
    - 数学运算符，195–196
    - 表示，192
    - 富比较，192–195
    - 特殊，191
- 对象，187–188
- 私有方法，190

**对象，22，187–188**

- datetime，创建，206
- 求值，59
- 不可变，44–45
- 可变，44，176–177
- range，34–35

**一维数组，87**

**open()函数，204–205**

**in运算符，26，40**

**or运算符，59**

**运算符，21–22**

- 布尔，58–59
- 布尔运算符，126–127
- 比较，57–58，93–94
- 相等/不等，56–57，125
- in，40
- 数学，28–29
- or，59
- 海象，60

**过拟合，155**

## P

**包，zoneinfo，207**

**Pandas DataFrame。** *见* **DataFrame**

**参数**

- 默认值，71–72
- 函数作为，78
- 关键字赋值，70–71
- 关键字通配符，74–75
- 可变默认值，72–73
- 位置通配符，74
- 仅限位置，73

**解析器，14**

**pass语句，18**

**Plotly，148–149**

**泊松分布，107–108**

**多项式，100–101**

**pop方法，30**

**print语句，20–21**

**私有方法，190**

**过程式编程，174**

- 编程语言，高级与低级，15
- 真子集，49
- 公有方法，190
- Punkt分词器，161
- Python，类型，14–15
- PyTorch，154

## Q-R

- 引号，字符串与，33
- raise语句，18–19
- 范围，34–35
- 原始字符串，33
- 读取文件，204–205
- re.compile()函数，211
- reduce()函数，178，179
- re.findall()函数，210
- re.finditer()函数，211
- 正则表达式，207–208
    - 编译，211–212
    - 组，209–210
    - 命名组，210
    - 替换，211
        - 使用命名组，211
- re.match()函数，207–208
- 移除，字典中的项，39–40
- replace方法，131–132
- 表示方法，192
- re.search()函数，208
- return语句，18，75
- reverse方法，32
- 富比较方法，192–195
- 运行语句，4

## S

**Scikit-learn，154**

- 估计器，156
- MinMaxScaler转换器，154–155
- 划分测试与训练数据，155–156
- 训练模型，156
- 训练与测试，156
- 教程，157

**SciPy，103**

- 连续分布，108
    - 指数分布，110
    - 正态分布，108–110
    - 均匀分布，110–111
- 离散分布，105
    - 二项分布，105–107
    - 泊松分布，107–108

**scipy.misc子模块，104–105**

**scipy.special子模块，105**

**scipy.stats子模块，105**

**作用域，20，75–76，173–174**

- 继承，174

**Seaborn，144–145**

- 绘图类型，148
- 主题，145–147

**序列，14，25**

- 数组与，91
- frozenset与，53
- 索引，26
- 查询，27–28
- 交集，51
- 列表，29
    - 添加与移除项，30–31
    - 嵌套，31
    - 排序，32
    - 解包，31–32
- 数学运算，28–29
- 切片，27
- 测试成员资格，26
- 元组，29
    - 解包，31–32

**集合，46–48**

- 差集，51
- 不相交，48
- 真子集，49
- 子集与，49
- 超集与，50
- 对称差集，51
- 并集，50
- 更新，51–52

- 共享操作，25
- similar()方法，165
- 切片，27
    - 数组，89–90
    - DataFrame，122
- sort()方法，201–202
- sort方法，32
- sorted()函数，202–204
- 排序，列表，32，201–204
- 特殊字符，33
- 语句，15–16
    - assert，16–17
    - 赋值，17
    - break，19，64
    - 代码块，56，63–64
    - continue，19，64–65
    - 删除，18
    - elif，62
    - else，61
    - 表达式，16
    - future，20
    - global，20
    - if，59–62
    - import，19–20
    - 多条，16
    - nonlocal，20
    - pass，18
    - print，20–21
    - raise，18–19
    - return，18，75
    - 运行，4
    - yield，18

**停用词，163–164**

**字符串，14，32–33**

- f-，34
- 辅助函数，33–34
- 引号与，33
- 原始，33
- 特殊字符，33
- 转换为datetime对象，207

**子模块**

- scipy.misc，104–105
- scipy.special，105
- scipy.stats，105

**subset()方法，49**

**替换，211**

**超集，50**

**symmetric difference()方法，51**

**语法**

- 括号，121–122
- 装饰器，79–80
- 列表推导式，179–180

## T

**tail方法，118**

## T

TensorFlow，153
文本单元格，6–8
Text 类，165
- collocations() 方法，165
- concordance() 方法，165
- dispersion_plot() 方法，165–166
- findall() 方法，165
- similar() 方法，165
第三方库，85
时间序列数据，206
时区，为 datetime 对象设置，207
to_bytes() 方法，187–188
分词器，161
转换，154–155
tuple() 构造函数，29
元组，29
- 创建，29–30
- 解包，31–32
二维数组，88
- 索引和切片，90
类型，14–15。另见序列

## U

均匀分布，110–111
union() 方法，50
更新
- 列，129
- 集合，51–52

## V

**values() 方法**，40

**变量**，190–191

**视图**，94
- 更改其中的值，94

**可视化库**，151
- Bokeh，149–150
- matplotlib，135–136
  - 颜色，139
  - 创建多个坐标轴，143–144
  - 带标签的数据，140–141
  - 线型，138
  - 标记类型，137–138
  - 面向对象风格，143
  - 绘制多组数据，141–143
  - 设置绘图样式，137，139–140
- Plotly，148–149
- Seaborn，144–145
  - 绘图类型，148
  - 主题，145–147

## W

**海象运算符**，60

**while 循环**，62–63

**包装函数**，77–78
- 写入文件数据，204–205

## X-Y-Z

yield 语句，18
zoneinfo 包，207

# 数据科学
书籍、电子书与视频

无论你的角色或职位描述如何，如今几乎每个人都被期望具备一些数据科学技能，包括数据收集、数据分析、构建 AI 算法、使用 R 编程等。我们为各个经验水平的学习者都准备了学习资源。

- 机器学习与人工智能
- 分析
- Hadoop 与 Spark
- R 编程
- Python 编程语言
- 可视化

访问 [informit.com/dataresources](http://informit.com/dataresources) 阅读示例章节、购物，并观看精选产品的视频课程。

Addison-Wesley · Adobe Press · Cisco Press · Microsoft Press · Pearson IT Certification · Que · Sams · Peachpit Press

# 在 informit.com/register 注册您的产品

获取额外福利，并在下次购买时**节省 35%**

- 自动获得一张下次购买可享 35% 折扣的优惠券，有效期为 30 天。请在您的 InformIT 购物车或账户页面的“管理代码”部分查找您的优惠码。
- 下载可用的产品更新。
- 访问额外的赠品材料（如果可用）。*
- 勾选方框以接收我们的消息，并获取新版本和相关产品的独家优惠。

*注册福利因产品而异。福利将列在您账户页面的“已注册产品”下。

# InformIT.com——值得信赖的技术学习资源

InformIT 是 Pearson 旗下信息技术品牌的在线家园，Pearson 是全球领先的教育公司。在 InformIT.com，您可以：

- 购买我们的书籍、电子书、软件和视频培训
- 利用我们的特别优惠和促销活动 (informit.com/promotions)
- 注册特别优惠和内容通讯 (informit.com/newsletters)
- 访问数千个免费章节和视频课程

# 与 InformIT 建立联系——访问 informit.com/community

Addison-Wesley • Adobe Press • Cisco Press • Microsoft Press • Pearson IT Certification • Que • Sams • Peachpit Press

# 代码片段

许多书籍包含编程代码或配置示例。为了优化这些元素的呈现，请以单栏、横向模式查看电子书，并将字体大小调整为最小设置。除了以可重排文本格式呈现代码和配置外，我们还包含了模拟印刷书籍呈现方式的代码图像；因此，在可重排格式可能影响代码清单呈现的地方，您会看到一个“点击此处查看代码图像”链接。点击该链接可查看印刷保真度的代码图像。要返回到之前查看的页面，请点击您设备或应用程序上的“返回”按钮。

```python
Python 3.9.1 (default, Mar  7 2021, 09:53:19) 
[Clang 12.0.0 (clang-1200.0.32.29)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
```

```python
import time
%timeit(time.sleep(1))
```

```html
%%html
<marquee style='width: 30%; color: blue;'><b>Whee!</b></marquee>
```

```python
x,y = 5,6
bar = x**2 if (x < y) and (y or z) else x//2
```

```python
x = 23//3
y = x**2
print(f"x is {x}, y is {y}")
x is 7, y is 49
```

```python
23 * 42
966
```

```python
"Hello"
'Hello'
```

```python
import os
os.getcwd()
'/content'
```

■ ▼ ▼ ■ ■ ▼ ▼ ■ ■ ▼

```python
assert(False)
```

```
---------------------------------------------------------------------------
```

```
AssertionError                           Traceback (most recent call last)
<ipython-input-5-8808c4021c9c> in <module>()
----> 1 assert(False)
```

```python
answer = x - 3
print(f"{y} Jeff, the answer is {answer}")
Hello Jeff, the answer is 9
```

```python
polly = 'parrot'
del(polly)
print(polly)
```

```
NameError                                Traceback (most recent call last)
<ipython-input-6-c0525896ade9> in <module>()
      1 polly = 'parrot'
      2 del(polly)
----> 3 print(polly)

NameError: name 'polly' is not defined
```

```python
raise NotImplementedError
```

```
---------------------------------------------------------------------------
NotImplementedError                       Traceback (most recent call last)
<ipython-input-1-91639a24e592> in <module>()
----> 1 raise NotImplementedError
```

```python
os.listdir()
['.config', 'sample_data']
```

```python
pd.read_excel('/some_excel_file.xls')
```

```python
import os from path
path
<module 'posixpath' from '/usr/lib/python3.6/posixpath.py'>
```

```python
print(print)
<built-in function print>
```

```python
a_number.to_bytes(8, 'little')
b'\x02\x00\x00\x00\x00\x00\x00\x00'
```

```python
'first' in ['first', 'second', 'third']
True
```

```python
23 in (23,)
True
```

```python
'b' in 'cat'
False
```

```python
b'a' in b'ieojjza'
True
```

```python
name = "Ignatius"
name[0]
'I'

name[4]
't'
```

```python
name = "Ignatius"
name[2:5]
'nat'
```

```python
scores = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
scores[3:15]
[3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
```

```python
scores = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
min(scores)
0

max(name)
'u'
```

```python
max(['Free', 2, 'b'])
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-15-d8babe38f9d9> in <module>()
----> 1 max(['Free', 2, 'b'])

TypeError: '>' not supported between instances of 'int' and 'str'
```

```python
name[:name.index('u')]
'Ignati'
```

```python
"prefix" + "-" + "postfix"
'prefix-postfix'
```

```python
num_participants = 10
scores = [0] * num_participants
scores
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

```python
some_list = [1,2,3]
some_list
[1, 2, 3]
```

```python
tup = (1, 2)
tup
(1, 2)
```

```python
tup = (1,)
tup
(1,)
```

```python
tup = 1, 2,
tup
(1, 2)
```

```python
name = "Ignatius"
letters = list(name)
letters
['I', 'g', 'n', 'a', 't', 'i', 'u', 's']
```

```python
flavours = ['Chocolate', 'Vanilla']
flavours
['Chocolate', 'Vanilla']

flavours.append('SuperFudgeNutPretzelTwist')
flavours
['Chocolate', 'Vanilla', 'SuperFudgeNutPretzelTwist']

flavours.insert(0, "sourMash")
flavours
['sourMash', 'Chocolate', 'Vanilla', 'SuperFudgeNutPretzelTwist']
```

```python
flavours.pop()
'SuperFudgeNutPretzelTwist'

flavours.pop(0)
'sourMash'

flavours
['Chocolate', 'Vanilla']
```

deserts = ['Cookies', 'Water Melon']
desserts
['Cookies', 'Water Melon']

desserts.extend(flavours)
desserts
['Cookies', 'Water Melon', 'Chocolate', 'Vanilla']

lists = [[]] * 4
lists
[[], [], [], []]

lists[-1].append(4)
lists
[[4], [4], [4], [4]]

lists = [[] for _ in range(4)]
lists[-1].append(4)
lists
[[], [], [], [4]]

*first, middle, last = ['horse', 'carrot', 'swan', 'burrito', 'fly']
first
['horse', 'carrot', 'swan']

last
'fly'

middle
'burrito'

name = "Ignatius"
letters = list(name)
letters
['I', 'g', 'n', 'a', 't', 'i', 'u', 's']

letters.sort()
letters
['I', 'a', 'g', 'i', 'n', 's', 't', 'u']

letters.reverse()
letters
['u', 't', 's', 'n', 'i', 'g', 'a', 'I']

'Here is a string'
'Here is a string'

"Here is a string" == 'Here is a string'
True

'Here "is" a string'
'Here "is" a string'

a_very_large_phrase = """
Wikipedia is hosted by the Wikimedia Foundation,
a non-profit organization that also hosts a range of other projects.
"""

windows_path = "c:\row\the\boat\now"
print(windows_path)
ow heoat
    ow

windows_path = r"c:\row\the\boat\now"
print(windows_path)
c:\row\the\boat\now

captain = "Patrick Tayluer"
captain
'Patrick Tayluer'

captain.capitalize()
'Patrick tayluer'

captain.lower()
'patrick tayluer'

captain.upper()
'PATRICK TAYLUER'

captain.swapcase()
pATRICK tAYLUER'

captain = 'patrick tayluer'
captain.title()
'Patrick Tavluer'

这是一个测试文档。

strings_count = 5
frets_count = 24
f"Noam Pikelny's banjo has {strings_count} strings and {frets_count} frets"
'Noam Pikelny's banjo has 5 strings and 24 frets'

a = 12
b = 32
f"{a} times {b} equals {a*b}"
'12 times 32 equals 384'

players = ["Tony Trischka", "Bill Evans", "Alan Munde"]
f"Performances will be held by {players[1]}, {players[0]}, and {players[2]}"
'Performances will be held by Bill Evans, Tony Trischka, and Alan Munde'

range(10)
range(0, 10)

list(range(1, 10))
[1, 2, 3, 4, 5, 6, 7, 8, 9]

list(range(0,10,2))
[0, 2, 4, 6, 8]

list(range(10, 0, -2))
[10, 8, 6, 4, 2]

{ 'name': 'Betty', 'height': 62, 'gpa': 3.6 }

dictionary = dict()
dictionary
{}

dictionary = {}
dictionary
{}

subject_1 = dict(name='Paula', height=64, gpa=3.8, ranking=1)

subject_2 = dict([['name','Paula'],['height',64],['gpa',3.8]],['ranking',1])

subject_3 = {'name':'Paula', 'height':64, 'gpa':3.8, 'ranking':1}

subject_1 == subject_2 == subject_3
True

student_record = {'name':'Paula', 'height':64, 'gpa':3.8}
student_record['name']
'Paula'

student_record['height']
64

student_record['gpa']
3.8

student_record['applied'] = '2019-10-31'
student_record
{'name':'Paula',
 'height':64,
 'gpa':3.8,
 'applied': '2019-10-31'}

student_record['gpa'] = 3.0
student_record['gpa']
3.0

student_record['gpa'] += 1.0
student_record['gpa']
4.0

student_record = {'advisor': 'Pickerson',
                  'first': 'Julia',
                  'gpa': 4.0,
                  'last': 'Brown',
                  'major': 'Data Science',
                  'minor': 'Math'}
student_record['id'] = None
student_record
{'advisor': 'Pickerson',
 'first': 'Julia',
 'gpa': 4.0,
 'id': None,
 'last': 'Brown',
 'major': 'Data Science',
 'minor': 'Math'}

del(student_record['id'])
student_record
{'advisor': 'Pickerson',
 'first': 'Julia',
 'gpa': 4.0,
 'last': 'Brown',
 'major': 'Data Science',
 'minor': 'Math'}

keys = subject_1.keys()
keys
dict_keys(['name', 'height', 'gpa', 'ranking'])

values = subject_1.values()
values
dict_values(['Paula', 64, 4.0, 1])

items = subject_1.items()
items
dict_items([('name', 'Paula'), ('height', 64), ('gpa', 4.0), ('ranking', 1)])

del(subject_1['ranking'])
subject_1
{'name': 'Paula', 'height': 64, 'gpa': 4.0}

'ranking' in keys
False

1 in values
False

('ranking', 1) in items
False

len(keys)
3

len(values)
3

len(items)
3

keys
dict_keys(['name', 'height', 'gpa'])

list(reversed(keys))
['gpa', 'height', 'name']

admission_record = {'first':'Julia',
                   'last':'Brown',
                   'id': 'ax012E4',
                   'admitted': '2020-03-14'}

student_record = {'first':'Julia',
                  'last':'Brown',
                  'id': 'ax012E4',
                  'gpa':3.8,
                  'major':'Data Science',
                  'minor': 'Math',
                  'advisor':'Pickerson'}

admission_record.keys() == student_record.keys()
False

admission_record.keys() ^ student_record.keys()
{'admitted', 'advisor', 'gpa', 'major', 'minor'}

admission_record.keys() & student_record.keys()
{'first', 'id', 'last'}

admission_record.keys() - student_record.keys()
{'admitted'}

admission_record.keys() | student_record.keys()
{'admitted', 'advisor', 'first', 'gpa', 'id', 'last', 'major', 'minor'}

for k,v in student_record.items():
    print(f"{k} => {v}")
first => Julia
last => Brown
gpa => 4.0
major => Data Science
minor => Math
advisor => Pickerson

'last' in student_record.keys()
True

for key in student_record:
    print(f"key: {key}")
key: first
key: last
key: gpa
key: major
key: minor
key: advisor

student_record['name']
---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)
<ipython-input-18-962c04650d3e> in <module>()
----> 1 student_record['name']

KeyError: 'name'

if 'name' in student_record:
    student_record['name']

print( student_record.get('name') )
None

student_record.get('name', 'no-name')
'no-name'

student_record.get('name', admission_record.get('first', 'no-name'))
'Julia'

{ 1            : 'an integer',
  'string'     : 'a string',
  ('item',)    : 'a tuple',
  range(12)    : 'a range',
  b'binary'    : 'a binary string' }

{('item',): 'a tuple',
1: 'an integer',
b'binary': 'a binary string',
range(0, 12): 'a range',
'string': 'a string',
['a', 'list'] : 'a list key' }
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-31-1b0e555de2b5> in <module>()
----> 1 { ['a', 'list'] : 'a list key' }

TypeError: unhashable type: 'list'

tuple_key = (1, 'one', 1.0, ('uno',))
{ tuple_key: 'some value' }
{(1, 'one', 1.0, ('uno',)): 'some value'}

bad_tuple = ([1, 2], 3)
{ bad_tuple: 'some value' }
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-28-b2cddffda91e> in <module>()
      1 bad_tuple = ([1, 2], 3)
----> 2 { bad_tuple: 'some value' }

TypeError: unhashable type: 'list'

a_string = 'a string'
a_string.__hash__()
4815474858255585337

a_tuple = 'a', 'b',
a_tuple.__hash__()
7273358294597481374

a_number = 13
a_number.__hash__()
13

a_list = ['a','b']
a_list.__hash__()
---------------------------------------------------------------------------
TypeError Traceback (most recent call last) <ipython-input-40-c4f99d4ea902> in
<module>()
      1 a_list = ['a','b']
----> 2 a_list.__hash__()

TypeError: 'NoneType' object is not callable

## 集合的创建与基本操作

```python
empty_set = set()
empty_set
set()
```

```python
empty_set = {}
empty_set
{}
```

```python
letters = 'a', 'a', 'a', 'b', 'c'
unique_letters = set(letters)
unique_letters
{'a', 'b', 'c'}
```

```python
unique_chars = set('mississippi')
unique_chars
{'i', 'm', 'p', 's'}
```

```python
unique_num = {1, 1, 2, 3, 4, 5, 5}
unique_num
{1, 2, 3, 4, 5}
```

```python
bad_set = { ['a','b'], 'c' }
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-12-1179bc4af8b8> in <module>()
----> 1 bad_set = { ['a','b'], 'c' }

TypeError: unhashable type: 'list'
```

## 集合的方法

```python
unique_num.add(6)
unique_num
{1, 2, 3, 4, 5, 6}
```

```python
3 in unique_num
True
```

```python
3 not in unique_num
False
```

```python
unique_num.pop()
unique_num
{2, 3, 4, 5, 6}
```

```python
students = {'Karl', 'Max', 'Tik'}
students.remove('Karl')
students
{'Max', 'Tik'}
```

```python
students.remove('Barb')
```

```
---------------------------------------------------------------------------
KeyError                                 Traceback (most recent call last)
<ipython-input-3-a36a5744ac05> in <module>()
----> 1 students.remove('Barb')
KeyError: 'Barb'
```

```python
students.discard('Barb')
students.discard('Tik')
students
{'Max'}
```

```python
students.clear()
students
set()
```

```python
unique_num[3]
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-16-fecab0cd5f95> in <module>()
----> 1 unique_num[3]

TypeError: 'set' object does not support indexing
```

## 集合的比较

```python
first = {'a', 'b', 'c', 'd'}
second = {'d', 'c', 'b', 'a'}
first == second
True

first != second
False
```

```python
even = set(range(0,10,2))
even
{0, 2, 4, 6, 8}

odd = set(range(1,11,2))
odd
{1, 3, 5, 7, 9}

even.isdisjoint(odd)
True
```

```python
nums = set(range(21))
nums
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20}

threes = set(range(3,21,3))
threes
{3, 6, 9, 12, 15, 18}

threes.issubset(nums)
True
```

```python
threes.issubset(range(21))
True
```

```python
threes <= range(21)
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-30-dbd51effe302> in <module>()
----> 1 threes <= range(21)

TypeError: '<=' not supported between instances of 'set' and 'range'
```

```python
threes < nums
True
```

```python
threes < {'3', '6', '9', '12', '15', '18'}
False
```

```python
nums.issuperset(threes)
True
```

```python
nums.issuperset([1,2,3,4])
True
```

```python
nums >= threes
True
```

```python
nums > threes
True
```

```python
nums >= nums
True
```

```python
nums > nums
False
```

■ □ □ ■ □ □ □

## 集合的运算

```python
odds = set(range(0,12,2))
odds
{0, 2, 4, 6, 8, 10}
```

```python
evens = set(range(1,13,2))
evens
{1, 3, 5, 7, 9, 11}
```

```python
odds.union(evens)
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

```python
odds.union(range(0,12))
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

```python
odds | evens
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

```python
under_ten = set(range(10))
odds = set(range(1,21,2))
under_ten.intersection(odds)
{1, 3, 5, 7, 9}

under_ten & odds
{1, 3, 5, 7, 9}
```

```python
odds.difference(under_ten)
{11, 13, 15, 17, 19}

odds - under_ten
{11, 13, 15, 17, 19}
```

```python
under_ten = set(range(10))
over_five = set(range(5, 15))
under_ten.symmetric_difference(over_five)
{0, 1, 2, 3, 4, 10, 11, 12, 13, 14}

under_ten ^ over_five
{0, 1, 2, 3, 4, 10, 11, 12, 13, 14}
```

## 集合的更新方法

```python
unique_num = {0, 1, 2}
unique_num.update( {3, 4, 5, 7} )
unique_num
{0, 1, 2, 3, 4, 5, 7}
```

```python
unique_num.update( [8, 9, 10] )
unique_num
{0, 1, 2, 3, 4, 5, 7, 8, 9, 10}
```

```python
unique_num.difference_update( range(0,12,2) )
unique_num
{1, 3, 5, 7, 9}
```

```python
unique_num.intersection_update( { 2, 3, 4, 5 } )
unique_num
{3, 5}
```

```python
unique_num.symmetric_difference_update( {5, 6, 7 } )
unique_num
{3, 6, 7}
```

```python
unique_letters = set("mississippi")
unique_letters
{'i', 'm', 'p', 's'}
```

```python
unique_letters |= set("Arkansas")
unique_letters
{'A', 'a', 'i', 'k', 'm', 'n', 'p', 'r', 's'}
```

```python
unique_letters -= set('Arkansas')
unique_letters
{'i', 'm', 'p'}
```

```python
unique_letters &= set('permanent')
unique_letters
{'m', 'p'}

unique_letters ^= set('mud')
unique_letters
{'d', 'p', 'u'}
```

## 冻结集合

```python
froze = frozenset(range(10))
froze
frozenset({0, 1, 2, 3, 4, 5, 6, 7, 8, 9})
```

```python
froze < set(range(21))
True
```

```python
froze & set(range(5, 15))
frozenset({5, 6, 7, 8, 9})
```

```python
froze ^ set(range(5, 15))
frozenset({0, 1, 2, 3, 4, 10, 11, 12, 13, 14})
```

```python
froze | set(range(5,15))
frozenset({0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14})
```

## 控制流语句结构

```
<控制语句>:
    <受控语句 1>
    <受控语句 2>
    <受控语句 3>
<语句结束块>
```

```
<控制语句>:<受控语句 1>;<受控语句 2>;
```

## 比较运算符

```python
## 为变量赋值
a, b, c = 1, 1, 2
## 检查值是否相等
a == b
True

a == c
False

a != b
False

a != c
True
```

```python
a, b, c = 1, 1, 2
a < b
False
```

```python
a < c
True
```

```python
a <= b
True
```

```python
a > b
False
```

```python
a >= b
True
```

11 05

## 逻辑运算符

True and True
True

True and False
False

True or False
True

False or False
False

not False
True

not True
False

■ □ ■ □ □

returns_false() and returns_true()

returns_true() or returns_false()

```python
a = ''
b = a or 'default value'
b
'default value'
```

## 条件语句

```python
if True:message="It's True!";print(message)
It's True!
```

```python
if True:
    message="It's True"
    print(message)
It's True
```

```python
if False:
    message="It's True"
    print(message)
```

```python
import re
s = '2020-12-14'
match = re.search(r'(\d\d\d\d)-(\d\d)-(\d\d)', s)
if match:
    print(f"Matched items: {match.groups(1)}")
else:
    print(f"No match found in {s}")
```

```python
import re
s = '2020-12-14'
if match := re.search(r'(\d\d\d\d)-(\d\d)-(\d\d)', s):
    print(f"Matched items: {match.groups(1)}")
else:
    print(f"No match found in {s}")
```

```python
snack = 'apple'
fruit = {'orange', 'apple', 'pear'}
if snack in fruit:
    print(f"Yeah, {snack} is good!")
Yeah, apple is good!
```

```python
snack = 'cake'
fruit = {'orange', 'apple', 'pear'}
if snack in fruit:
    print(f"Yeah, {snack} is good!")
else:
    print(f"{snack}!? You should have some fruit")

cake!? You should have some fruit
```

```python
balance = 2000.32
account_status = None

if balance > 0:
    account_status = 'Positive'
else:
    if balance == 0:
        account_status = 'Empty'
    else:
        account_status = 'Overdrawn'

print(account_status)
Positive
```

```python
balance = 2000.32
account_status = None

if balance > 0:
    account_status = 'Positive'
elif balance == 0:
    account_status = 'Empty'
else:
    account_status = 'Overdrawn'

print(account_status)
Positive
```

```python
fav_num = 13

if fav_num in (3,7):
    print(f"{fav_num} is lucky")
elif fav_num == 0:
    print(f"{fav_num} is evocative")
elif fav_num > 20:
    print(f"{fav_num} is large")
elif fav_num == 13:
    print(f"{fav_num} is my favorite number too")
else:
    print(f"I have no opinion about {fav_num}")
```

13 is my favorite number too

## 循环语句

```python
counter = 0
while counter < 5:
    print(f"I've counted {counter} so far, I hope there aren't more")
    counter += 1
```

I've counted 0 so far, I hope there aren't more
I've counted 1 so far, I hope there aren't more
I've counted 2 so far, I hope there aren't more
I've counted 3 so far, I hope there aren't more
I've counted 4 so far, I hope there aren't more

for i in range(6):
    j = i + 1
    print(j)

1
2
3
4
5
6

colors = ["Green", "Red", "Blue"]
for color in colors:
    print(f"My favorite color is {color}")
    print("No, wait...")

My favorite color is Green
No, wait...
My favorite color is Red
No, wait...
My favorite color is Blue
No, wait...

fish = ['mackerel', 'salmon', 'pike']
beasts = ['salmon', 'pike', 'bear', 'mackerel']
i = 0

while True:
    beast = beasts[i]
    if beast not in fish:
        print(f"Oh no! It's not a fish, it's a {beast}")
        break
    print(f"I caught a {beast} with my fishing net")
    i += 1

I caught a salmon with my fishing net
I caught a pike with my fishing net
Oh no! It's not a fish, it's a bear

for name in ['bob', 'billy', 'bonzo', 'fred', 'baxter']:
    if not name.startswith('b'):
        continue
    print(f"Fine fellow that {name}")

Fine fellow that bob
Fine fellow that billy
Fine fellow that bonzo
Fine fellow that baxter

if a:
    print(f"Hiya {a}")
else:
    print(f"Biya {a}")

def <Function Name> (<Parameters>):

def do_nothing(not_used):
    """This function does nothing."""
    pass

def do_nothing(not_used):
    """
    This function does nothing.
    This function uses a pass statement to
    avoid doing anything.
    Parameters:
        not_used - a parameter of any type,
                   which is not used.
    """
    pass

help(do_nothing)
Help on function do_nothing in module __main__:
do_nothing(not_used)

This function does nothing.

This function uses a pass statement to avoid doing anything.

Parameters:
    not_used - a parameter of any type,
               which is not used.

def no_params():
    print("I don't listen to nobody")

def does_keyword(first, second, *, third):
    '''Prints parameters.'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

does_order(1, 2, 3)
First: 1
Second: 2
Third: 3

does_order(first=1, second=2, third=3)
First: 1
Second: 2
Third: 3

does_order(1, third=3, second=2)
First: 1
Second: 2
Third: 3

does_order(second=2, 1, 3)
File "<ipython-input-9-eed80203e699>", line 1
    does_order(second=2, 1, 3)
          ^
SyntaxError: positional argument follows keyword argument

def does_keyword(first, second, *, third):
    '''Prints parameters.'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

does_keyword(1, 2, third=3)
First: 1
Second: 2
Third: 3

does_keyword(1, 2, 3)
---------------------------------------------------------------------------
TypeError Traceback (most recent call last)
<ipython-input-15-88b97f8a6c32> in <module>
----> 1 does_keyword(1, 2, 3)

TypeError: does_keyword() takes 2 positional arguments but 3 were given

def does_defaults(first, second, third=3):
    '''Prints parameters.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_defaults(1, 2, 3)
First:  1
Second: 2
Third:  3

does_defaults(1, 2)
First:  1
Second: 2
Third:  3

def does_defaults(first=1, second, third=3):
    '''Prints parameters.'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

File "<ipython-input-19-a015eaeb01be>", line 1
    def does_defaults(first=1, second, third=3):
           ^
SyntaxError: non-default argument follows default argument

def does_list_default(my_list=[]):
    '''Uses list as default.'''
    my_list.append(1)
    print(my_list)

does_list_default()
[1]

does_list_default()
[1, 1]

does_list_default()
[1, 1, 1]

does_list_param()
[1]

does_list_param()
[1]

def does_list_param(my_list=None):
    '''Assigns default in code to avoid confusion.'''
    my_list = my_list or []
    my_list.append(1)
    print(my_list)

does_list_param()
[1]

does_list_param()
[1]

does_list_param()
[1]

def does_positional(first, /, second, third):
    '''Demonstrates a positional parameter.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_positional(1, 2, 3)
First:  1
Second: 2
Third:  3

does_positional(first=1, second=2, third=3)
---------------------------------------------------------------------------
TypeError Traceback (most recent call last)
<ipython-input-24-7b1f45f64358> in <module>
----> 1 does_positional(first=1, second=2, third=3)

TypeError: does_positional() got some positional-only arguments passed as keyword arguments: 'first'

def does_positional(first, /, second, *, third):
    '''Demonstrates a positional and keyword parameters.'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

does_positional(1, 2, third=3)
First: 1
Second: 2
Third: 3

def does_wildcard_positions(*args):
    '''Demonstrates wildcard for positional parameters.'''
    for item in args:
        print(item)

does_wildcard_positions('Donkey', 3, ['a'])
Donkey
3
['a']

def does_wildcard_keywords(**kwargs):
    '''Demonstrates wildcard for keyword parameters.'''
    for key, value in kwargs.items():
        print(f'{key} : {value}')

does_wildcard_keywords(one=1, name='Martha')
one : 1
name : Martha

def does_wildcards(*args, **kwargs):
    '''Demonstrates wildcard parameters.'''
    print(f'Positional: {args}')
    print(f'Keyword: {kwargs}')

does_wildcards(1, 2, a='a', b=3)
Positional: (1, 2)
Keyword: {'a': 'a', 'b': 3}

def adds_one(some_number):
    '''Demonstrates return statement.'''
    return some_number + 1

adds_one(1)
2

def returns_none():
    '''Demonstrates default return value.'''
    pass

returns_none() == None
True

outer = 'Global scope'

def shows_scope():
    '''Demonstrates local variable.'''
    inner = 'Local scope'
    print(outer)
    print(inner)

shows_scope()
Global scope
Local scope

print(inner)
---------------------------------------------------------------------------
NameError                                Traceback (most recent call last)
<ipython-input-39-9504624e1153> in <module>
----> 1 print(inner)

NameError: name 'inner' is not defined

def add_one(n):
    '''Adds one to a number.'''
    return n + 1

my_func = add_one
print(my_func)
<function add_one at 0x1075953a0>

my_func(2)
3

def add_one(n):
    '''Adds one to a number.'''
    return n + 1

def add_two(n):
    '''Adds two to a number.'''
    return n + 2

my_functions = [add_one, add_two]

for my_func in my_functions:
    print(my_func(1))
2
3

def call_nested():
    '''Calls a nested function.'''
    print('outer')

    def nested():
        '''Prints a message.'''
        print('nested')

    return nested

my_func = call_nested()
outer
my_func()
nested

def add_one(number):
    '''Adds to a number.'''
    print('Adding 1')
    return number + 1

def wrapper(number):
    '''Wraps another function.'''
    print('Before calling function')
    retval = add_one(number)
    print('After calling function')
    return retval

wrapper(1)
Before calling function
Adding 1
After calling function
2

def add_one(number):
    '''Adds to a number.'''
    print('Adding 1')
    return number + 1

def do_wrapping(some_func):
    '''Returns a wrapped function.'''
    print('wrapping function')

    def wrapper(number):
        '''Wraps another function.'''
        print('Before calling function')
        retval = some_func(number)

        print('After calling function')
        return retval

    return wrapper

my_func = do_wrapping(add_one)
wrapping function

my_func(1)
Before calling function
Adding 1
After calling function
2

## 装饰器示例

```python
my_func = do_wrapping(add_two)
my_func(1)
```

输出：
```
wrapping function
Before calling function
Adding 2
After calling function
3
```

```python
def do_wrapping(some_func):
    '''Returns a wrapped function.'''
    print('wrapping function')

    def wrapper(number):
        '''Wraps another function.'''
        print('Before calling function')
        retval = some_func(number)
        print('After calling function')
        return retval

    return wrapper

@do_wrapping
def add_one(number):
    '''Adds to a number.'''
    print('Adding 1')
    return number + 1
```

输出：
```
wrapping function
```

```python
add_one(1)
```

输出：
```
Before calling function
Adding 1
After calling function
2
```

## 函数应用示例

```python
def apply_to_list(data, my_func):
    '''Applies a function to items in a list.'''
    for item in data:
        print(f'{my_func(item)}')

apply_to_list([1, 2, 3], lambda x: x + 1)
```

输出：
```
2
3
4
```

```python
def add_prefix(word, prefix='before-'):
    '''Prepend a word.'''
    return f'{prefix}{word}'
```

```python
def return_one():
    return 1
```

```python
def wrapper():
    print('a')
    retval = return_one()
    print('b')
    print(retval)
```

## 标准日志装饰器示例

```
*standard_logging
**standard_logging
@standard_logging
[standard_logging]
```

## NumPy 数组创建

```python
np.array([1,2,3])    # Array from list
```

输出：
```
array([1, 2, 3])
```

```python
np.zeros(3)          # Array of zeros
```

输出：
```
array([0., 0., 0.])
```

```python
np.ones(3)           # Array of ones
```

输出：
```
array([1., 1., 1.])
```

```python
np.empty(3)          # Array of arbitrary data
```

输出：
```
array([1., 1., 1.])
```

```python
np.arange(3)         # Array from range of numbers
```

输出：
```
array([0, 1, 2])
```

```python
np.arange(0, 12, 3)  # Array from range of numbers
```

输出：
```
array([0, 3, 6, 9])
```

```python
np.linspace(0, 21, 7) # Array over an interval
```

输出：
```
array([ 0. , 3.5, 7. , 10.5, 14. , 17.5, 21. ])
```

## 数组属性

```python
oned = np.arange(21)
oned
```

输出：
```
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10,
       11, 12, 13, 14, 15, 16, 17, 18, 19, 20 ])
```

```python
oned.dtype    # Data type
```

输出：
```
dtype('int64')
```

```python
oned.size     # Number of elements
```

输出：
```
21
```

```python
oned.nbytes   # Bytes(memory) consumed by elements of the array
```

输出：
```
168
```

```python
oned.shape    # Number of elements in each dimension
```

输出：
```
(21,)
```

```python
oned.ndim     # Number of dimensions
```

输出：
```
1
```

## 二维数组

```python
list_o_lists = [[1,2,3],
                [4,5,6],
                [7,8,9]]
```

```python
twod = np.array(list_o_lists)
twod
```

输出：
```
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])
```

```python
twod.shape
```

输出：
```
(3, 3)
```

```python
twod.ndim
```

输出：
```
2
```

## 数组重塑

```python
oned = np.arange(12)
oned
```

输出：
```
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])
```

```python
twod = oned.reshape(3,4)
twod
```

输出：
```
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])
```

```python
twod.reshape(12)
```

输出：
```
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])
```

```python
twod.reshape(2,2,3)
```

输出：
```
array([[[ 0,  1,  2],
        [ 3,  4,  5]],
       [[ 6,  7,  8],
        [ 9, 10, 11]]])
```

```python
twod.reshape(2,3)
```

输出：
```
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-295-0b0517f762ed> in <module>
----> 1 twod.reshape(2,3)

ValueError: cannot reshape array of size 12 into shape (2,3)
```

```python
np.ones(12).reshape(2,3,2)
```

输出：
```
array([[[1., 1.],
        [1., 1.],
        [1., 1.]],
       [[1., 1.],
        [1., 1.],
        [1., 1.]]])
```

## 数组索引与切片

```python
oned = np.arange(21)
oned
```

输出：
```
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10,
       11, 12, 13, 14, 15, 16, 17, 18, 19, 20])
```

```python
oned[3]
```

输出：
```
3
```

```python
oned[-1]
```

输出：
```
20
```

```python
oned[3:9]
```

输出：
```
array([3, 4, 5, 6, 7, 8])
```

```python
twod = np.arange(21).reshape(3,7)
twod
```

输出：
```
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])
```

```python
twod[2]           # Accessing row 2
```

输出：
```
array([14, 15, 16, 17, 18, 19, 20])
```

```python
twod[2, 3]        # Accessing item at row 2, column 3
```

输出：
```
17
```

```python
twod[0:2]         # Accessing rows 0 and 1
```

输出：
```
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13]])
```

```python
twod[:, 3]        # Accessing column 3 of all rows
```

输出：
```
array([ 3, 10, 17])
```

```python
twod[0:2, -3:]    # Accessing the last three columns of rows 0 and 1
```

输出：
```
array([[ 4,  5,  6],
       [11, 12, 13]])
```

## 数组赋值

```python
twod = np.arange(21).reshape(3,7)
twod
```

输出：
```
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])
```

```python
twod[0,0] = 33
twod
```

输出：
```
array([[33,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])
```

```python
twod[1:,:3] = 0
```

输出：
```
array([[33,  1,  2,  3,  4,  5,  6],
       [ 0,  0,  0, 10, 11, 12, 13],
       [ 0,  0,  0, 17, 18, 19, 20]])
```

## 列表与数组运算

```python
[1, 2, 3]*[4, 5, 6]
```

输出：
```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-325-f525a1e96937> in <module>
----> 1 [1, 2, 3]*[4, 5, 6]

TypeError: can't multiply sequence by non-int of type 'list'
```

```python
L1 = list(range(10))
L2 = list(range(10, 0, -1))
L1
```

输出：
```
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

```python
L2
```

输出：
```
[10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
```

```python
L3 = []
for i, j in zip(L1, L2):
    L3.append(i*j)
L3
```

输出：
```
[0, 9, 16, 21, 24, 25, 24, 21, 16, 9]
```

```python
array1 = np.array(L1)
array2 = np.array(L2)
array1*array2
```

输出：
```
array([ 0,  9, 16, 21, 24, 25, 24, 21, 16,  9])
```

```python
array1 + array2
```

输出：
```
array([10, 10, 10, 10, 10, 10, 10, 10, 10, 10])
```

```python
array1 / array2
```

输出：
```
array([0.        , 0.11111111, 0.25      , 0.42857143, 0.66666667,
       1.        , 1.5       , 2.33333333, 4.        , 9.        ])
```

## 布尔索引

```python
twod = np.arange(21).reshape(3,7)
twod
```

输出：
```
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])
```

```python
mask = np.array([[ True, False,  True,  True, False,  True, False],
       [ True, False,  True,  True, False,  True, False],
       [ True, False,  True,  True, False,  True, False]])
```

```python
twod[mask]
```

输出：
```
array([ 0,  2,  3,  5,  7,  9, 10, 12, 14, 16, 17, 19])
```

```python
mask = twod < 5
mask
```

输出：
```
array([[ True,  True,  True,  True],
       [ True, False, False, False],
       [False, False, False, False]])
```

```python
twod[mask]
```

输出：
```
array([0, 1, 2, 3, 4])
```

```python
mask = (twod < 5) & (twod%2 == 0)
mask
```

输出：
```
array([[ True, False,  True, False],
       [ True, False, False, False],
       [False, False, False, False]])
```

```python
twod[mask]
```

输出：
```
array([0, 2, 4])
```

## 数组视图与副本

```python
data1 = np.arange(24).reshape(4,6)
data1
```

输出：
```
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

```python
data2 = data1[:2,3:]
data2
```

输出：
```
array([[ 3,  4,  5],
       [ 9, 10, 11]])
```

```python
data2[1,2] = -1
data2
```

输出：
```
array([[ 3,  4,  5],
       [ 9, 10, -1]])
```

```python
data1
```

输出：
```
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, -1],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

```python
data1 = np.arange(24).reshape(4,6)
data1
```

输出：
```
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

```python
data2 = data1[:2,3:].copy()
data2
```

输出：
```
array([[ 3,  4,  5],
       [ 9, 10, 11]])
```

```python
data2[1,2] = -1
data2
```

输出：
```
array([[ 3,  4,  5],
       [ 9, 10, -1]])
```

```python
data1
```

输出：
```
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

## 数组统计方法

```python
data = np.arange(12).reshape(3,4)
data
```

输出：
```
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])
```

```python
data.max()           # Maximum value
```

输出：
```
11
```

```python
data.min()           # Minimum value
```

输出：
```
0
```

```python
data.sum()           # Sum of all values
```

输出：
```
66
```

```python
data.mean()          # Mean of values
```

输出：
```
5.5
```

```python
data.std()           # Standard deviation
```

输出：
```
3.452052529534663
```

```python
data.sum(axis=1)     # Sum of each row
```

输出：
```
array([ 6, 22, 38])
```

```python
data.sum(axis=0)     # Sum of each column
```

输出：
```
array([12, 15, 18, 21])
```

```python
data.std(axis=0)     # Standard deviation of each row
```

输出：
```
array([3.26598632, 3.26598632, 3.26598632, 3.26598632])
```

```python
data.std(axis=1)     # Standard deviation of each column
```

输出：
```
array([1.11803399, 1.11803399, 1.11803399])
```

```
array([1.1100555, 1.1100555, 1.1100555])
```

```
A1 = np.arange(9).reshape(3,3)
A1
array([[0, 1, 2],
       [3, 4, 5],
       [6, 7, 8]])
```

```
A1.T                # 转置
array([[0, 3, 6],
       [1, 4, 7],
       [2, 5, 8]])
```

```
A2 = np.ones(9).reshape(3,3)
array([[1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

```
A1 @ A2             # 矩阵乘积
array([[ 3.,  3.,  3.],
       [12., 12., 12.],
       [21., 21., 21.]])
```

```
A1.dot(A2)          # 点积
array([[ 3.,  3.,  3.],
       [12., 12., 12.],
       [21., 21., 21.]])
```

```
A1.diagonal()       # 对角线
array([0, 4, 8])
```

```
array([0, 4, 0])
```

```
darray = np.arange(100)
darray
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16,
       17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33,
       34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50,
       51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67,
       68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84,
       85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99])
```

```
darray.dtype
dtype('int64')
```

```
darray.nbytes
800
```

```
darray = np.arange(100, dtype=np.int8)
darray
```

```
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16,
       17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33,
       34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50,
       51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67,
       68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84,
       85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99],
      dtype=int8)
```

```
darray.nbytes
```

```
100
```

```
darray[14] = 'a'
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-335-17df5782f85b> in <module>
----> 1 darray[14] = 'a'

ValueError: invalid literal for int() with base 10: 'a'
```

```
A1 = np.array([[1,2,3],
               [4,5,6],
               [7,8,9]])
```

```
A2 = np.array([[1,1,1],
               [1,1,1],
               [1,1,1]])
```

```
A1 + A2
array([[ 2,  3,  4],
       [ 5,  6,  7],
       [ 8,  9, 10]])
```

```
A2 = np.array([1,1,1])
A1 + A2
array([[ 2,  3,  4],
       [ 5,  6,  7],
       [ 8,  9, 10]])
```

```
A1 + 1
array([[ 2,  3,  4],
       [ 5,  6,  7],
       [ 8,  9, 10]])
```

10.3.1011)

```
A4 = np.arange(10).reshape(2,1,5)
A4
array([[[0, 1, 2, 3, 4]],
       [[5, 6, 7, 8, 9]]])
```

```
A5 = np.arange(14).reshape(2,7,1)
A5
array([[[ 0],
        [ 1],
        [ 2],
        [ 3],
        [ 4],
        [ 5],
        [ 6]],
       [[ 7],
        [ 8],
        [ 9],
        [10],
        [11],
        [12],
        [13]]])
```

```
A6 = A4 - A5
A6
array([[[ 0,  1,  2,  3,  4],
        [-1,  0,  1,  2,  3],
        [-2, -1,  0,  1,  2],
        [-3, -2, -1,  0,  1],
        [-4, -3, -2, -1,  0],
        [-5, -4, -3, -2, -1],
        [-6, -5, -4, -3, -2]],
       [[-2, -1,  0,  1,  2],
        [-3, -2, -1,  0,  1],
        [-4, -3, -2, -1,  0],
        [-5, -4, -3, -2, -1],
        [-6, -5, -4, -3, -2],
        [-7, -6, -5, -4, -3],
        [-8, -7, -6, -5, -4]]])
```

```
A6.shape
```

(2, 1, 5)

```
c = poly1d([4,3,2,1])
print(c)
```

4 x^3 + 3 x^2 + 2 x + 1

```
r = poly1d([4,3,2,1], True)
print(r)
    4         3         2
1 x - 10 x + 35 x - 50 x + 24
```

```
p1 = poly1d((2,3))
print(p1)
2 x + 3
```

```
p2 = poly1d((1,2,3))
print(p2)
    2
1 x + 2 x + 3
```

```
print(p2*p1)        # 多项式乘法
    3     2
2 x + 7 x + 12 x + 9
```

```
print(p2.deriv())   # 求导
2 x + 2
```

```
print(p2.integ())   # 返回反导数（不定积分）
        3     2
0.3333 x + 1 x + 3 x
```

```
d1 = np.array([[0, 1, 3],
               [4, 2, 9]])
d2 = d1[:, 1:]
```

```
d1 = np.array([[0, 1, 3],
               [4, 2, 9]])
d2 = d1[:, 1:]
d2[0,1] = 0
```

```
from scipy import misc
import matplotlib.pyplot as plt
face = misc.face()
plt.imshow(face)
plt.show()
```

```
a = misc.ascent()
print(a)
[[ 83  83  83 ... 117 117 117]
 [ 82  82  83 ... 117 117 117]
 [ 80  81  83 ... 117 117 117]
 ...
 [178 178 178 ...  57  59  57]
 [178 178 178 ...  56  57  57]
 [178 178 178 ...  57  57  58]]
```

```
from scipy import special
special.factorial(3)
6.0
```

```
special.comb(10, 2)
45.0
```

```
special.perm(10, 2)
90.0
```

```
from scipy import stats
B = stats.binom(20, 0.3) # 定义一个二项分布，包含
## 20次试验和30%的成功概率

B.pmf(2) # 概率质量函数（样本等于2的概率）
0.02784587252426866

B.cdf(4) # 累积分布函数（样本小于
## 4的概率）
0.2375077788776017

B.mean # 分布的均值
6.0

B.var()# 分布的方差
4.199999999999999

B.std()# 分布的标准差
2.0493901531919194

B.rvs()# 从分布中获取一个随机样本
5

B.rvs(15) # 获取15个随机样本
array([ 2, 8, 6, 3, 5, 5, 10, 7, 5, 10, 5, 5, 5, 2, 6])
```

```
rvs = B.rvs(size=100000)
rvs
array([11, 4, 4, ..., 7, 6, 8])
```

```
import matplotlib.pyplot as plt
plt.hist(rvs)
plt.show()
```

```
P = stats.poisson(mu=3)
rvs = P.rvs(size=10000)
rvs
array([4, 4, 2, ..., 1, 0, 2])

plt.hist(rvs)
plt.show()
```

```
P = stats.poisson(mu=15)
rvs = P.rvs(size=100000)
plt.hist(rvs)
plt.show()
```

```
N = stats.norm()
rvs = N.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

```
N1 = stats.norm(loc=30,scale=50)
rvs = N1.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

```
N1 = stats.norm(loc=30, scale=50)
N1.mean() # 分布的均值，与loc值匹配
30.0

N1.pdf(4) # 概率密度函数
0.006969850255179491

N1.cdf(2) # 累积分布函数
0.28773971884902705

N1.rvs() # 一个随机样本
171.55168607574785
N1.var() # 方差
2500.0

N1.median()# 中位数
30.0

N1.std() # 标准差
50.0
```

```
E = stats.expon()
rvs = E.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

```
U = stats.uniform()
rvs = U.rvs(size=10000)
rvs

array([8.24645026e-01, 5.02358065e-01, 4.95390940e-01, ...,
       8.63031657e-01, 1.05270200e-04, 1.03627699e-01])

plt.hist(rvs, bins=1000)
plt.show()
```

```
df = pd.DataFrame()
print(df)
Empty DataFrame
Columns: []
Index: []
```

```
first_names = ['shanda', 'rolly', 'molly', 'frank',
               'rip', 'steven', 'gwen', 'arthur']

last_names = ['smith', 'brocker', 'stein', 'bach',
              'spencer', 'de wilde', 'mason', 'davis']

ages = [43, 23, 78, 56, 26, 14, 46, 92]
data = {'first':first_names,
        'last':last_names,
        'ages':ages}

participants = pd.DataFrame(data)
```

```
data = [["shanda", "smith", 43],
        ["rolly", "brocker", 23],
        ["molly", "stein", 78],
        ["frank", "bach", 56],
        ["rip", "spencer", 26],
        ["steven", "de wilde", 14],
        ["gwen", "mason", 46],
        ["arthur", "davis", 92]]
```

```
participants = pd.DataFrame(data)
participants
```

```
column_names = ['first', 'last', 'ages']
```

```
index_labels = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
```

```
participants = pd.DataFrame(data,
                        columns=column_names,
                        index=index_labels)
```

```
college_majors = pd.read_csv('/content/all-ages.csv')
college_majors
```

```
college_majors.describe(percentiles=[0.1, 0.9])
```

```
import numpy as np
college_majors.describe(include=[np.object])
```

```
college_majors.describe(include=['object'])
```

college_majors.describe(include='all')

college_majors.describe(exclude=['int'])

participants['first']
a    shanda
b      rolly
c      molly
d      frank
e        rip
f    steven
g      gwen
h    arthur
Name: first, dtype: object

participants.ages
a    43
b    23
c    78
d    56
e    26
f    14
g    46
h    92
Name: ages, dtype: int64

participants[['last', 'first']]

mask = [False, True, True, False, False, True, False, False]
participants[mask]

participants.loc['c']
first       molly
last        stein
ages          78
Name: c, dtype: object

mask = [False, True, True, False, False, True, False, False]
participants.loc[mask]

participants.loc[:, 'first']
a    shanda
b      rolly
c      molly
d      frank
e        rip
f     steven
g       gwen
h      arthur
Name: first, dtype: object

participants.loc[:'c', ['ages', 'last']]

participants.loc[:'c', [False, True, True]]

participants.iloc[3]
first       frank
last         bach
ages          56
Name: d, dtype: object

college_majors.Major_category == 'Humanities & Liberal Arts'
0       False
1       False
2       False
3       False
        ...
169     False
170     False
171      True
172      True
Name: Major_category, Length: 173, dtype: bool

total_mask = college_majors.loc[:, 'Total'] > 1200000

top_majors = college_majors.loc[total_mask]
top_majors

college_majors.Unemployment_rate.describe()
count    173.000000
mean       0.057355
std        0.019177
min        0.000000
25%        0.046261
50%        0.054719
75%        0.069043
max        0.156147
Name: Unemployment_rate, dtype: float64

employ_rate_mask = college_majors.loc[:, 'Unemployment_rate'] <= 0.046261

employ_rate_majors = college_majors.loc[employ_rate_mask]

employ_rate_majors.Major_category.unique()
array(['Agriculture & Natural Resources', 'Education', 'Engineering',
       'Biology & Life Science', 'Computers & Mathematics',
       'Humanities & Liberal Arts', 'Physical Sciences', 'Health',
       'Business'], dtype=object)

total_rate_mask = employ_rate_mask & total_mask
total_rate_mask
0       False
1       False
2       False
3       False
4       False
...
168     False
169     False
170     False
171     False
172     False
Length: 173, dtype: bool

college_majors.loc[total_rate_mask]

lower_rate_mask = ~employ_rate_mask
lower_rate_majors = college_majors.loc[lower_rate_mask]

lower_rate_majors.Unemployment_rate.min()
0.046261360999999994

college_majors.loc[total_mask | employ_rate_mask]

participants.columns
Index(['first', 'last', 'ages'], dtype='object')

participants.rename(columns={'ages': 'Age'})

participants.columns
Index(['first', 'last', 'ages'], dtype='object')

participants.rename(columns={'ages':'Age'}, inplace=True)
participants.columns
Index(['first', 'last', 'Age'], dtype='object')

participants['Zip Code'] = [94702, 97402, 94223, 94705,
                        97503, 94705, 94111, 95333]
participants

participants['Full Name'] = ( participants.loc[:, 'first'] +
                            participants.loc[:, 'last'] )

participants

participants['Full Name'] = ( participants.loc[:, 'first'] +
                          ' ' +
                          participants.loc[:, 'last'] )
participants

participants.loc['h', 'first'] = 'Paul'
participants

participants.iloc[3, 2] = 99
participants

participants.Age -= 1
participants

participants.replace('rolly', 'Smiley')

participants.replace(r'(s)([a-z]+)', r'S\2', regex=True)

def cap_word(w):
    return w.capitalize()

participants.loc[:, 'first'].apply(cap_word)
a    Shanda
b      Rolly
c      Molly
d      Frank
e        Rip
f    Steven
g      Gwen
h      Paul
Name: first, dtype: object

def say_hello(row):
    return f'{row["first"]} is {row["Age"]} years old.'

participants.apply(say_hello, axis=1)
a    shanda is 42 years old.
b     rolly is 22 years old.
c     molly is 77 years old.
d     frank is 98 years old.
e       rip is 25 years old.
f    steven is 13 years old.
g      gwen is 45 years old.
h      paul is 91 years old.
dtype: object

%load_ext google.colab.data_table

X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y)

X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s')

X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s', linestyle=':')

X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s', linestyle=':', color='m')

X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'
plt.plot(X, Y, fmt)

X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'
plt.plot(X, Y, fmt, linewidth=4.3)

import pandas as pd

data = {"Years": ["2000", "2002", "2004", "2006", "2008",
                  "2010", "2012", "2014", "2016"],
        "Men": [189.1, 191.8, 193.5, 196.0, 194.7,
                196.3, 194.4, 197.0, 197.8],
        "Women": [175.7, 176.4, 176.5, 176.2, 175.9,
                  175.9, 175.7, 175.8, 175.3]}

heights_df = pd.DataFrame(data)

plt.plot('Years', 'Women', data=heights_df)

X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'

X1 = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y2 = [90, 89, 87, 82, 72, 60, 45, 28, 10, 0]
fmt2 = '^k:'
plt.plot(X, Y, fmt)
plt.plot(X1, Y2, fmt2)

plt.plot('Years', 'Women', 'Men', data=heights_df)

plt.plot('Years', 'Women', 'Men', data=heights_df)
plt.xlabel('Year')
plt.ylabel('Height (Inches)')
plt.title("Heights over time")
plt.legend(['Women', 'Men'])

fig, ax = plt.subplots()
ax.plot('Years', 'Women', 'Men', data=heights_df)
ax.set_xlabel('Year')
ax.set_ylabel('Height (Inches)')
ax.set_title("Heights over time")
ax.legend(['Women', 'Men'])

fig, (ax1, ax2) = plt.subplots(1, 2)       # 创建一个图形和两个坐标轴

ax1.plot('Years', 'Women', data=heights_df) # 在第一个坐标轴上绘制女性身高随年份变化的图
ax1.set_xlabel('Year')                      # 设置第一个坐标轴的x轴标签
ax1.set_ylabel('Height (Inches)')           # 设置第一个坐标轴的y轴标签
ax1.set_title("Women")                      # 设置第一个坐标轴的标题
ax1.legend(['Women'])                       # 设置第一个坐标轴的图例

ax2.plot('Years', 'Men', data=heights_df )  # 绘制第二个坐标轴
ax2.set_xlabel('Year')                      # 设置第二个坐标轴的x轴标签
ax2.set_title("Men")                        # 设置第二个坐标轴的标题
ax2.legend(['Men'])                         # 设置第二个坐标轴的图例

fig.autofmt_xdate(rotation=65)              # 旋转日期标签

car_crashes = sns.load_dataset('car_crashes')
car_crashes = car_crashes[['total', 'not_distracted', 'alcohol']]

sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')

sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')

sns.set_style('dark')
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')

## 数据可视化与机器学习代码示例

```python
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

```python
df = sns.load_dataset('iris')
sns.pairplot(df, hue='species')
```

```python
import plotly.express as px
iris = px.data.iris()
fig = px.scatter_3d(iris,
                    x='sepal_length',
                    y='petal_width',
                    z='petal_length',
                    color='species')
fig.show()
```

```python
from bokeh.io import output_notebook
from bokeh.plotting import figure, show
from bokeh.models import ColumnDataSource
from bokeh.layouts import gridplot

Y = [x for x in range(0, 200, 2)]
Y1 = [x**2 for x in Y]
X = [x for x in range(100)]
data = {'x': X,
        'y': Y,
        'y1': Y1}

TOOLS = "box_select"                     # 选择交互工具
source = ColumnDataSource(data=data)      # 创建 ColumnDataSource
left = figure(tools=TOOLS,
              title='Brushing')           # 使用选定工具创建图形

left.circle('x',
            'y',
            source=source)                # 在第一个图形上创建圆形图

right = figure(tools=TOOLS,
               title='Brushing')          # 使用选定工具创建图形
right.circle('x',
             'y1',
             source=source)               # 在第二个图形上创建圆形图

p = gridplot([[left, right]])             # 将图形放置在网格上
show(p)                                   # 显示网格
```

```python
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

data = {'X': [x for x in range(50)],
        'Y': [y for y in range(50, 0, -1)],
        'Y1': [y**2 for y in range(25, 75)]}

df = pd.DataFrame(data)
```

```python
import numpy as np
from sklearn.preprocessing import MinMaxScaler

data = np.array([[100, 34, 4],
                  [90, 2, 0],
                  [78, -12, 16],
                  [23, 45, 4]]) # 数据范围从 -12 到 100 的数组

data
array([[100, 34, 4],
       [90, 2, 0],
       [78, -12, 16],
       [23, 45, 4]])

minMax = MinMaxScaler()       # 创建转换器对象
scaler = minMax.fit(data)     # 将转换器拟合到数据

scaler.transform(data)        # 缩放到 0 到 1 之间的范围
array([[1., 0.80701754, 0.25],
       [0.87012987, 0.24561404, 0.],
       [0.71428571, 0., 1.],
       [0., 1., 0.25]])
```

```python
from sklearn import datasets # 加载示例数据集
source, target = datasets.load_iris(return_X_y=True) # 加载特征和目标

print(type(source))
<class 'numpy.ndarray'>
print(source.shape)
(150, 4)

print(type(target))
<class 'numpy.ndarray'>
print(target.shape)
(150,)
```

```python
from sklearn.model_selection import train_test_split

train_s, test_s, train_t, test_t = train_test_split(source, target)
train_s.shape
(112, 4)

train_t.shape
(112,)

test_s.shape
(38, 4)

test_t.shape
(38,)
```

```python
from sklearn.neighbors import KNeighborsClassifier  # 导入估计器类
from sklearn import metrics  # 导入度量模块以测试准确性
knn = KNeighborsClassifier(n_neighbors=3)  # 创建 3-邻居估计器
knn.fit(train_s, train_t)  # 使用训练数据训练模型
test_prediction = knn.predict(test_s)  # 根据源数据进行预测

metrics.accuracy_score(test_t, test_prediction)  # 针对测试数据的准确性
0.8947368421052632
```

```python
import nltk
nltk.download('gutenberg')
[nltk_data] Downloading package gutenberg to
[nltk_data]     /Users/kbehrman/nltk_data...
[nltk_data]   Unzipping corpora/gutenberg.zip.
True
```

```python
from nltk.corpus import gutenberg
gutenberg
<PlaintextCorpusReader in '/Users/kbehrman/nltk_data/corpora/gutenberg'>
```

```python
gutenberg.fileids()
['austen-emma.txt',
 'austen-persuasion.txt',
 'austen-sense.txt',
 'bible-kjv.txt',
 'blake-poems.txt',
 'bryant-stories.txt',
 'burgess-busterbrown.txt',
 'carroll-alice.txt',
 'chesterton-ball.txt',
 'chesterton-brown.txt',
 'chesterton-thursday.txt',
 'edgeworth-parents.txt',
 'melville-moby_dick.txt',
 'milton-paradise.txt',
 'shakespeare-caesar.txt',
 'shakespeare-hamlet.txt',
 'shakespeare-macbeth.txt',
 'whitman-leaves.txt']
```

## 代码示例：使用NLTK分析莎士比亚的《尤利乌斯·凯撒》

```python
caesar_w = gutenberg.words('shakespeare-caesar.txt')  # 单词列表
caesar_w
['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', ...]
```

```python
nltk.download('punkt')  # 下载用于定义句子结尾的分词器
[nltk_data] Downloading package punkt to /Users/kbehrman/nltk_data...
[nltk_data]   Unzipping tokenizers/punkt.zip.
True
```

```python
caesar_s = gutenberg.sents('shakespeare-caesar.txt')  # 句子列表
caesar_s
[['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', 'by', 'William', 'Shakespeare', '1599', ']'], ['Actus', 'Primus', '.'], ...]
```

```python
caesar_p = gutenberg.paras('shakespeare-caesar.txt')  # 段落列表
caesar_p
[[['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', 'by', 'William', 'Shakespeare', '1599', ']']], [['Actus', 'Primus', '.'], ['Scoena', 'Prima', '.']], ...]
```

```python
!ls /root/nltk_data
corpora    tokenizers
```

```python
!ls /root/nltk_data/corpora
gutenberg    gutenberg.zip
```

```python
!ls /root/nltk_data/tokenizers
punkt    punkt.zip
```

```python
!ls /root/nltk_data/tokenizers/punkt
PY3                english.pickle    greek.pickle      russian.pickle
README             estonian.pickle   italian.pickle    slovene.pickle
czech.pickle       finnish.pickle    norwegian.pickle  spanish.pickle
danish.pickle      french.pickle     polish.pickle     swedish.pickle
dutch.pickle       german.pickle     portuguese.pickle turkish.pickle
```

```python
caesar_dist = nltk.FreqDist(caesar_w)
caesar_dist.most_common(15)
[('.', 2204),
 ('.', 1296),
 ('I', 531),
 ('the', 502),
 (':', 499),
 ('and', 409),
 ('""', 384),
 ('to', 370),
 ('you', 342),
 ('of', 336),
 ('?', 296),
 ('not', 249),
 ('a', 240),
 ('is', 230),
 ('And', 218)]
```

```python
import string
string.punctuation
'!"#$%&\'()*+,-./:;<=>?@[\]^_`{|}~'

caesar_r = []
for word in caesar_w:
    if word not in string.punctuation:
        caesar_r.append(word)

len(caesar_w) - len(caesar_r)
4960

caesar_dist = nltk.FreqDist(caesar_r)
caesar_dist.most_common(15)
[('I', 531),
 ('the', 502),
 ('and', 409),
 ('to', 370),
 ('you', 342),
 ('of', 336),
 ('not', 249),
 ('a', 240),
 ('is', 230),
 ('And', 218),
 ('d', 215),
 ('in', 204),
 ('that', 200),
 ('Caesar', 189),
 ('my', 188)]
```

```python
nltk.download('stopwords')  # 下载停用词语料库
from nltk.corpus import stopwords
[nltk_data] Downloading package stopwords to
[nltk_data]    /Users/kbehrman/nltk_data...
[nltk_data]   Unzipping corpora/stopwords.zip.

english_stopwords = stopwords.words('english')  # 加载英文停用词
english_stopwords[:10]
['i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you', "you're"]

caesar_r = []
for word in caesar_w:
    if word not in string.punctuation:
        if word.lower() not in english_stopwords:
            caesar_r.append(word)  # 非标点且非停用词

len(caesar_w) - len(caesar_r)
14706

caesar_dist = nltk.FreqDist(caesar_r)
caesar_dist.most_common(15)
[('Caesar', 189),
 ('Brutus', 161),
 ('Bru', 153),
 ('haue', 128),
 ('shall', 107),
 ('Cassi', 107),
 ('thou', 100),
 ('Cassius', 85),
 ('Antony', 75),
 ('know', 66),
 ('Enter', 63),
 ('men', 62),
 ('vs', 62),
 ('man', 58),
 ('thee', 55)]
```

```python
caesar_dist.max()
## 获取出现次数最多的单词
'Caesar'

caesar_dist['Cassi']
## 获取特定单词的计数
107

caesar_dist.freq('Cassi')
## 单词计数除以总计数
0.009616248764267098

caesar_dist.N()
## 获取单词总数
11127

caesar_dist.tabulate(10)
## 显示前10个单词的计数
Caesar  Brutus  Bru  have  shall  Cassi  thou  Cassius  Antony  know
189     161     153  128   107    107    100   85       75      66
```

```python
from nltk.text import Text
caesar_t = Text(caesar_w)
type(caesar_t)
nltk.text.Text
```

```python
caesar_t.concordance('Antony', lines=5)
Displaying  5 of 75 matches:
efulnesse . Exeunt . Enter Caesar , Antony for the Course , Calphurnia , Porti
Of that quicke Spirit that is in Antony : Let me not hinder Cassius your de
He loues no Playes , As thou dost Antony : he heares no Musicke ; Seldome he
r ' d him the Crowne ? Cask . Why Antony Bru . Tell vs the manner of it , ge
I did not marke it . I sawe Marke Antony offer him a Crowne , yet ' twas not
```

```python
caesar_t.collocations(num=4)
Mark Antony; Marke Antony; Good morrow; Caius Ligarius
```

```python
caesar_t.similar('Caesar')
me it brutus you he rome that cassius this if men worke him vs feare world thee
```

```python
caesar_t.findall(r'<0><C.*>')
0 Cicero; 0 Cassius; 0 Conspiracie; 0 Caesar; 0 Caesar; 0 Caesar; 0
Constancie; 0 Caesar; 0 Caesar; 0 Caesar; 0 Cassius; 0 Cassius; 0
Cassius; 0 Coward; 0 Cassius; 0 Clitus
```

```python
caesar_t.dispersion_plot(['Caesar', 'Antony', 'Brutus', 'Cassi'])
```

```python
tell_words = ['american', 'city', 'congress', 'country', 'county',
              'editor', 'fact', 'government', 'national', 'nuclear',
              'party', 'peace', 'political', 'power', 'president',
              'public', 'state', 'states', 'united', 'war',
              'washington', 'world', 'big', 'church', 'every', 'eyes',
              'face', 'felt', 'found', 'god', 'hand', 'head', 'home',
              'house', 'knew', 'moment', 'night', 'room', 'seemed',
              'stood', 'think', 'though', 'thought', 'told', 'voice']
```

```python
nltk.download('brown')  # 下载Brown语料库
[nltk_data] Downloading package brown to /Users/kbehrman/nltk_data...
[nltk_data] Unzipping corpora/brown.zip.

from nltk.corpus import brown
nltk.download('stopwords')
from nltk.corpus import stopwords
english_stopwords = stopwords.words('english')
ed_p = brown.paras(categories='editorial')  # 仅加载社论段落

fic_p = brown.paras(categories='fiction')  # 仅加载小说段落

print(len(ed_p))
1003

print(len(fic_p))
1043
```

```python
def flatten(paragraph):
    output = set([])  # 使用集合，因为只关心单词的单次出现
    for item in paragraph:
        if isinstance(item, (list, tuple)):  # 如果item是列表或元组
            output.update(item)
        else:
            output.add(item)  # 添加item
    return output

ed_flat = []
for paragraph in ed_p:
    ed_flat.append(flatten(paragraph))  # 展平社论段落
fic_flat = []
for paragraph in fic_p:
    fic_flat.append(flatten(paragraph))  # 展平小说段落
```

```python
labeled_data = []
for paragraph in ed_flat:
    labeled_data.append((paragraph, 'editorial'))

for paragraph in fic_flat:
    labeled_data.append((paragraph, 'fiction'))

from random import shuffle
shuffle(labeled_data)
```

```python
def define_features(paragraph):
    features = {}
    for tell_word in tell_words:
        features[tell_word] = tell_word in paragraph
    return features

feature_data = []
for labeled_paragraph in labeled_data:
    paragraph, label = labeled_paragraph
    feature_data.append((define_features(paragraph), label,))

train_data = feature_data[:1400]
test_data = feature_data[1400:]
```

```python
bayes = nltk.NaiveBayesClassifier.train(train_data)  # 训练模型
bayes.classify(train_data[0][0])  # 对训练集中的一个段落进行分类
'fictio'

bayes.show_most_informative_features()
Most Informative Features
              knew = True           fictio : editor =    22.3 : 1.0
             editor = True          editor : fictio =    16.6 : 1.0
              stood = True           fictio : editor =    16.0 : 1.0
          political = True          editor : fictio =    14.5 : 1.0
            nuclear = True          editor : fictio =    12.4 : 1.0
         government = True          editor : fictio =    10.8 : 1.0
            thought = True           fictio : editor =    10.2 : 1.0
            seemed = True            fictio : editor =     7.0 : 1.0
           national = True          editor : fictio =     6.6 : 1.0
             public = True          editor : fictio =     6.5 : 1.0

nltk.classify.accuracy(bayes, test_data)  # 检查准确率
0.6842105263157895
```

## 作用域与命名空间

```python
a = 'a outer'
b = 'b outer'

def scoped_function():
    a = 'a inner'
    print(a)
    print(b)

scoped_function()
## a inner
## b outer

print(a)
## a outer

print(b)
## b outer
```

v 0.0.1

```python
wind = 'Southeast'

def describe_the_wind():
    return f'The wind blows from the {wind}'

describe_the_wind()
## 'The wind blows from the Southeast'

wind = 'North'
describe_the_wind()
## 'The wind blows from the North'
```

```python
def describe_the_wind(wind):
    return f'The wind blows from the {wind}'

describe_the_wind('Northeast')
## 'The wind blows from the Northeast'
```

```python
WINDS = ['Northeast', 'Northwest', 'Southeast', 'Southwest']
WIND = WINDS[0]

def change_wind():
    global WIND
    WIND = WINDS[(WINDS.index(WIND) + 1)%3]

WIND
## 'Northeast'

change_wind()
WIND
## 'Northwest'

for _ in WINDS:
    print(WIND)
    change_wind()
## Northwest
## Southeast
## Northeast
## Northwest
```

```python
def change_wind(wind_index):
    winds = ['Northeast', 'Northwest', 'Southeast', 'Southwest']
    return winds[wind_index]
```

```python
print( change_wind(0) )
## Northeast
```

```python
print( change_wind(1) )
## Northwest
```

```python
print( change_wind(2) )
## Southeast
```

```python
print( change_wind(3) )
## Southwest
```

## 可变与不可变数据

```python
b = 1

def foo(a):
    a = 2

foo(b)
print(b)
## 1
```

```python
d = {"vehicle": "ship", "owner": "Joseph Bruce Ismay"}

def change_mutable_data(data):
    '''A function which changes mutable data.'''
    data['owner'] = 'White Star Line'

change_mutable_data(d)
print(d)
## {'vehicle': 'ship', 'owner': 'White Star Line'}
```

```python
d = {"vehicle": "ship", "owner": "Joseph Bruce Ismay"}

def change_owner(data):
    new_data = data.copy()
    new_data['owner'] = 'White Star Line'
    return new_data

changed = change_owner(d)
changed
## {'owner': 'White Star Line', 'vehicle': 'ship'}
```

## 高阶函数

## map

```python
def grow_flowers(d):
    return d * "🌸"

gardens = map(grow_flowers, [0,1,2,3,4,5])
type(gardens)
## map

list(gardens)
## ['', '🌸', '🌸🌸', '🌸🌸🌸', '🌸🌸🌸🌸', '🌸🌸🌸🌸🌸']
```

```python
l1 = [0,1,2,3,4]
l2 = [11,10,9,8,7,6]

def multi(d1, d2):
    return d1 * d2

result = map(multi, l1, l2)
print( list(result) )
## [0, 10, 18, 24, 28]
```

### reduce

```python
initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

balance = initial_balance

for debit in debits:
    balance -= debit

balance
## 6405
```

```python
from functools import reduce

initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

def minus(a, b):
    return a - b

balance = reduce(minus, debits, initial_balance)
balance
## 6405
```

```python
from functools import reduce
import operator

initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

reduce(operator.sub, debits, initial_balance)
## 6405
```

### filter

```python
charles = 'ChArlesTheBald'

def is_cap(a):
    return a.isupper()

retval = filter(is_cap, charles)
list(retval)
## ['C', 'A', 'T', 'B']
```

```python
nums = filter(lambda x: x > 3, range(10))
list(nums)
## [4, 5, 6, 7, 8, 9]
```

## 列表推导式

```python
[ <item returned> for <source item> in <iterable> ]
```

```python
names = ['tim', 'tiger', 'tabassum', 'theodora', 'tanya']
capd = [x.title() for x in names]
capd
## ['Tim', 'Tiger', 'Tabassum', 'Theodora', 'Tanya']
```

```python
names = ['tim', 'tiger', 'tabassum', 'theodora', 'tanya']
capd = []

for name in names:
    capd.append(name.title())

capd
## ['Tim', 'Tiger', 'Tabassum', 'Theodora', 'Tanya']
```

```python
def count_flower_petals(d):
    return f"{d} petals counted so far"

counts = map(count_flower_petals, range(6))

list(counts)
## ['0 petals counted so far',
## '1 petals counted so far',
## '2 petals counted so far',
## '3 petals counted so far',
## '4 petals counted so far',
## '5 petals counted so far']
```

```python
[f"{x} petals counted so far" for x in range(6)]
## ['0 petals counted so far',
## '1 petals counted so far',
## '2 petals counted so far',
## '3 petals counted so far',
## '4 petals counted so far',
## '5 petals counted so far']
```

### 带条件的列表推导式

```python
[ <item returned> for <source item> in <iterable> if <condition> ]
```

```python
characters = ['C', 'b', 'c', 'A', 'b', 'P', 'g', 'S']
def cap(a):
    return a.isupper()

retval = filter(cap, characters)

list(retval)
## ['C', 'A', 'P', 'S']
```

```python
characters = ['C', 'b', 'c', 'A', 'b', 'P', 'g', 'S']
[x for x in characters if x.isupper()]
## ['C', 'A', 'P', 'S']
```

```python
points = [(12, 3), (-1, 33), (12, 0)]

[ f'x: {x} y: {y}' for x, y in points ]
## ['x: 12 y: 3', 'x: -1 y: 33', 'x: 12 y: 0']
```

### 嵌套列表推导式

```python
list_of_lists = [[1,2,3], [4,5,6], [7,8,9]]
```

```python
[x for y in list_of_lists for x in y]
## [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### 字典推导式

```python
names = ['James', 'Jokubus', 'Shaemus']
scores = [12, 33, 23]

{ name:score for name in names for score in scores}
## {'James': 23, 'Jokubus': 23, 'Shaemus': 23}
```

### 生成器表达式

```python
l_ten = [x**3 for x in range(10)]
g_ten = (x**3 for x in range(10))
```

```python
print(f"l_ten is a {type(l_ten)}")
## l_ten is a <class 'list'>
```

```python
print(f"l_ten prints as: {l_ten}")
## l_ten prints as: [0, 1, 8, 27, 64, 125, 216, 343, 512, 729]
```

```python
print(f"g_ten is a {type(g_ten)}")
## g_ten is a <class 'generator'>
```

```python
print(f"g_ten prints as: {g_ten}")
## g_ten prints as: <generator object <genexpr> at 0x7f3704d52f68>
```

```python
for x in g_ten:
    print(x)
```

```
1
8
27
64
125
216
343
512
729
```

## 生成器与迭代器

```python
g_ten[3]
```

```
TypeError                                 Traceback (most recent call last)
<ipython-input-6-e7b8f961aa33> in <module>()
      1 
----> 2 g_ten[3]

TypeError: 'generator' object is not subscriptable
```

```python
import sys
x = 100000000
l_big = [x for x in range(x)]
g_big = (x for x in range(x))

print(f"l_big is {sys.getsizeof(l_big)} bytes")
```

```
l_big is 859724472 bytes
```

```python
print(f"g_big is {sys.getsizeof(g_big)} bytes")
```

```
g_big is 88 bytes
```

```python
def square_them(numbers):
    for number in numbers:
        yield number * number

s = square_them(range(10000))

print(next(s))
```

```
0
```

```python
print(next(s))
```

```
1
```

```python
print(next(s))
```

```
4
```

```python
print(next(s))
```

```
9
```

```python
def counter(d):
    while True:
        d += 1
        yield d

c = counter(10)

print(next(c))
```

```
11
```

```python
print(next(c))
```

```
12
```

```python
print(next(c))
```

```
13
```

```python
evens = (x*2 for x in range(5000000))
three_factors = (x//3 for x in evens if x%3 == 0)
titles = (f"this number is {x}" for x in three_factors)
capped = (x.title() for x in titles)
```

```python
print(f"The first call to capped: {next(capped)}")
```

```
The first call to capped: This Number Is 0
```

```python
print(f"The second call to capped: {next(capped)}")
```

```
The second call to capped: This Number Is 2
```

```python
print(f"The third call to capped: {next(capped)}")
```

```
The third call to capped: This Number Is 4
```

```python
a = 1
b = 2

def do_something(c):
    c = 3
    a = 4
    print(a)
    return c

b = do_something(b)
print(a + b)
```

```python
my_num = 13
my_num.to_bytes(8, 'little')
```

```
b'\r\x00\x00\x00\x00\x00\x00\x00'
```

## 类

```python
class <class name>():
    <statement>
```

```python
type(do_nothing)
```

```
__main__.DoNothing
```

```python
isinstance(do_nothing, DoNothing)
```

```
True
```

```python
class <CLASS NAME>():
    def <FUNCTION NAME>():
        <STATEMENT>
```

```python
class DoSomething():
    def return_self(self):
        return self

do_something = DoSomething()

do_something == do_something.return_self()
```

```
True
```

```python
class AddAttribute():
    def add_score(self):
        self.score = 14

add_attribute = AddAttribute()
add_attribute.add_score()

add_attribute.score
```

```
14
```

```python
class InternalMethodCaller():
    def method_one(self):
        print('Calling method one')

    def method_two(self, n):
        print(f'Method two calling method one {n} times')
        for _ in range(n):
            self.method_one()

internal_method_caller = InternalMethodCaller()
internal_method_caller.method_one()
```

```
Calling method one
```

```python
internal_method_caller.method_two(2)
```

```
Method two calling method one  2 times
Calling method one
Calling method one
```

```python
class PrivatePublic():
    def _private_method(self):
        print('private')

    def public_method(self):
        # Call private
        self._private_method()
        # ... Do something else
```

```python
class ClassyVariables():
    class_variable = 'Yellow'

    def __init__(self, color):
        self.instance_variable = color

red = ClassyVariables('Red')
blue = ClassyVariables('Blue')

red.instance_variable
```

```
'Red'
```

```python
red.class_variable
```

```
'Yellow'
```

```python
blue.class_variable
```

```
'Yellow'
```

```python
blue.instance_variable
```

```
'Blue'
```

```python
class Initialized():
    def __init__(self, n):
        self.count = n

    def increment_count(self):
        self.count += 1

initialized = Initialized(2)
initialized.count
```

```
2
```

```python
initialized.increment_count()
initialized.count
```

```
3
```

```python
class Represented():
    def __init__(self, n):
        self.n = n

    def __repr__(self):
        return f'Represented({self.n})'

    def __str__(self):
        return 'Object demonstrating __str__ and __repr__'

represented = Represented(13)

represented
```

```
Represented(13)
```

```python
r = eval(represented.__repr__())
type(r)
```

```
__main__.Represented
```

```python
r.n
```

```
13
```

```python
str(represented)
```

```
'Object demonstrating __str__ and __repr__'
```

```python
print(represented)
```

```
Object demonstrating __str__ and __repr__
```

```python
class CompareMe():
    def __init__(self, score, time):
        self.score = score
        self.time = time

    def __lt__(self, other):
        """ Less than"""
        print('called __lt__')
        if self.score == other.score:
            return self.time > other.time
        return self.score < other.score

    def __le__(self, other):
        """Less than or equal"""
        print('called __le__')
        return self.score <= other.score

    def __eq__(self, other):
        """Equal"""
        print('called __eq__')
        return (self.score, self.time) == (other.score, other.time)

    def __ne__(self, other):
        """Not Equal"""
        print('called __ne__')
        return (self.score, self.time) != (other.score, other.time)

    def __gt__(self, other):
        """Greater Than"""
        print('called __gt__')
        if self.score == other.score:
            return self.time < other.time
        return self.score > other.score

    def __ge__(self, other):
        """Greater Than or Equal"""
        print('called __ge__')
        return self.score >= other.score
```

```python
high_score   = CompareMe(100, 100)
mid_score    = CompareMe(50, 50)
mid_score_1  = CompareMe(50, 50)
low_time     = CompareMe(100, 25)
```

```python
high_score > mid_score
```

```
called __gt__
True
```

```python
high_score >= mid_score_1
```

```
called __ge__
True
```

```python
high_score == low_time
```

```
called __eq__
False
```

```python
mid_score == mid_score_1
```

```
called __eq__
True
```

```python
low_time > high_score
```

```
called __gt__
True
```

11 us

```python
class ScoreMatters():
    def __init__(self, score):
        self.score = score

    def __lt__(self, other):
        return self.score < other

    def __eq__(self, other):
        return self.score == other

my_score = ScoreMatters(14)
my_score == 14.0
```

```
True
```

```python
my_score < 15
```

```
True
```

```python
class ImAllwaysBigger():
    def __gt__(self, other):
        return True

    def __ge__(self, other):
        return True

i_am_bigger = ImAllwaysBigger()
no_i_am_bigger = ImAllwaysBigger()

i_am_bigger > "Anything"
```

```
True
```

```python
i_am_bigger > no_i_am_bigger
```

```
True
```

```python
no_i_am_bigger > i_am_bigger
```

```
True
```

```python
i_am_bigger > i_am_bigger
```

```
True
```

an 11

```python
class MathMe():
    def __init__(self, value):
        self.value = value

    def __add__(self, other):
        return MathMe(self.value + other.value)

    def __sub__(self, other):
        return MathMe(self.value - other.value)

    def __mul__(self, other):
        return MathMe(self.value * other.value)

m1 = MathMe(3)
m2 = MathMe(4)
m3 = m1 + m2
m3.value
```

```
7
```

```python
m4 = m1 - m3
m4.value
```

```
-4
```

```python
m5 = m1 * m3
m5.value
```

```
21
```

∠1

## 继承

```python
class Person():
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

class Student(Person):
    def introduce_yourself(self):
        print(f'Hello, my name is {self.first_name}')
```

```python
barb = Student('Barb', 'Shilala')
barb.first_name
```

```
'Barb'
```

```python
barb.introduce_yourself()
```

```
Hello, my name is Barb
```

```python
class Job():
    def run(self):
        print("I'm running")

class ExtractJob(Job):
    def extract(self, data):
        print('Extracting')

class TransformJob(Job):
    def transform(self, data):
        print('Transforming')

job_1 = ExtractJob()
job_2 = TransformJob()
for job in [job_1, job_2]:
    if isinstance(job, Job):
        job.run()
```

```
I'm running
I'm running
```

一、……：……

```python
class Parent():
    def run(self):
        print('I am a parent running carefully')
```

```python
class Child(Parent):
    def run(self):
        print('I am a child running wild')
```

```python
chile = Child()
chile.run()
```

```
I am a child running wild
```

```python
class person():
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

class student(person):
    def __init__(self, school_name, first_name, last_name):
        self.school_name = school_name
        super().__init__(first_name, last_name)

lydia = student('boxford', 'lydia', 'smith')
lydia.last_name
```

```
'smith'
```

## 类与继承

```python
class A():
    pass

class B(A):
    pass

class C(B):
    pass

c = C()
isinstance(c, B)
True

isinstance(c, A)
True
```

## 多重继承

```python
class A():
    def a_method(self):
        print(A's method)

class B():
    def b_method(self):
        print(B's method)

class C(A, B):
    pass

c = C()
c.a_method()
A's method

c.b_method()
B's method
```

## 鲸鱼

['白鲸', '蓝鲸', '弓头鲸', '座头鲸', '虎鲸', '抹香鲸']

```python
class Confuzed():
    def __init__(self, n):
        self.n = n
    def __add__(self, 0):
        return self.n - 0
```

```python
class A():
    def say_hello(self):
        print('Hello from A')

    def say_goodbye(self):
        print('Goodbye from A')

class B(A):
    def say_goodbye(self):
        print('Goodbye from B')

b = B()
b.say_hello()
b.say_goodbye()
```

```python
whales = [ 'Blue', 'Killer', 'Sperm', 'Humpback', 'Beluga', 'Bowhead' ]
```

```python
return_value = whales.sort()
print(return_value)
None
```

```python
sorted(whales)
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

```python
sorted("Moby Dick")
[' ', 'D', 'M', 'b', 'c', 'i', 'k', 'o', 'y']
```

```python
sorted(whales, reverse=True)
['Blue', 'Sperm', 'Beluga', 'Killer', 'Bowhead', 'Humpback']
```

```python
sorted(whales, key=lambda x: len(x))
['Blue', 'Sperm', 'Beluga', 'Killer', 'Bowhead', 'Humpback']
```

```python
def beluga_first(item):
    if item == 'Beluga':
        return 1
    return len(item)

sorted(whales, key=beluga_first)
['Beluga', 'Blue', 'Sperm', 'Killer', 'Bowhead', 'Humpback']
```

```python
class Food():
    def __init__(self, rating, name):
        self.rating = rating
        self.name = name

    def __repr__(self):
        return f'Food({self.rating}, {self.name})'

foods = [Food(3, 'Bannana'),
         Food(9, 'Orange'),
         Food(2, 'Tomato'),
         Food(1, 'Olive')]

foods
[Food(3, Bannana), Food(9, Orange), Food(2, Tomato), Food(1, Olive)]

sorted(foods, key=lambda x: x.rating)
[Food(1, Olive), Food(2, Tomato), Food(3, Bannana), Food(9, Orange)]
```

```python
weights = {'Blue': 300000,
           'Killer': 12000,
           'Sperm': 100000,
           'Humpback': 78000,
           'Beluga': 3500,
           'Bowhead': 200000 }
```

```python
for key in weights:
    print(key)
```

Blue
Killer
Sperm
Humpback
Beluga
Bowhead

```python
sorted(weights)
```

['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']

```python
for key in sorted(weights):
    print(f'{key} {weights[key]}')
```

Beluga 3500
Blue 300000
Bowhead 200000
Humpback 78000
Killer 12000
Sperm 100000

```python
import pandas as pd
data = {'first': ['Dan', 'Barb', 'Bob'],
        'last': ['Huerando', 'Pousin', 'Smith'],
        'score': [0, 143, 99]}

df = pd.DataFrame(data)
df
```

| | first | last | score |
|---|---|---|---|
| 0 | Dan | Huerando | 0 |
| 1 | Bob | Pousin | 143 |
| 2 | Bob | Smith | 99 |

```python
df.sort_values(by=['last','first'])
```

| | first | last | score |
|---|---|---|---|
| 0 | Bob | Pousin | 143 |
| 1 | Bob | Smith | 99 |
| 2 | Dan | Huerando | 0 |

```python
read_me = open('/Users/kbehrman/.vimrc')
read_me
<_io.TextIOWrapper name='/Users/kbehrman/.vimrc' mode='r' encoding='UTF-8'>
```

```python
read_me.readline()
'set nocompatible\n'
```

```python
read_me.readline()
'filetype off\n'
```

```python
with open('/Users/kbehrman/.vimrc') as open_file:
    data = open_file.readlines()

data[0]
'set nocompatible\n'
```

```python
python
text = 'My intriguing story'

with open('/Users/kbehrman/my_new_file.txt', 'w') as open_file:
    open_file.write(text)
```

```python
!ls /Users/kbehrman
Applications     Downloads        Movies           Public
Desktop          Google Drive     Music            my_new_file.txt
Documents        Library          Pictures         sample.json
```

```python
import json

with open('/Users/kbehrman/sample.json') as open_file:
    data = json.load(open_file)
```

```python
from datetime import datetime
```

```python
dt = datetime(2022, 10, 1, 13, 59, 33, 10000)
dt
datetime.datetime(2022, 10, 1, 13, 59, 33, 10000)
```

```python
dt.year
2022
```

```python
dt.month
10
```

```python
dt.day
1
```

```python
dt.hour
13
```

```python
dt.minute
59
```

```python
dt.second
33
```

```python
dt.microsecond
10000
```

```python
datetime.now()
datetime.datetime(2021, 3, 7, 13, 25, 22, 984991)
```

```python
dt = datetime.strptime('1968-06-20', '%Y-%m-%d')
dt
datetime.datetime(1968, 6, 20, 0, 0)

dt.strftime('%m/%d/%y')
'06/20/68'
```

```python
from datetime import timedelta
delta = timedelta(days=3)

dt - delta
datetime.datetime(1968, 6, 17, 0, 0)
```

```python
from zoneinfo import ZoneInfo

dt = datetime(2032, 10, 14, 23, tzinfo=ZoneInfo("America/Jujuy"))
dt.tzname()
'-03'
```

```python
from datetime import date

date.today()
datetime.date(2021, 3, 7)
```

```python
captains = '''Ahab: ahab@pequod.com
        Peleg: peleg@pequod.com
        Ishmael: ishmael@pequod.com
        Herman: herman@acushnet.io
        Pollard: pollard@essex.me'''
```

```python
import re
re.match("Ahab:", captains )
<re.Match object; span=(0, 5), match='Ahab:'>
```

```python
if re.match("Ahab:", captains ):
    print("We found Ahab")
We found Ahab
```

```python
if re.match("Peleg", captains):
    print("We found Peleg")
else:
    print("No Peleg found!")
No Peleg found!
```

```python
re.search("Peleg", captains)
<re.Match object; span=(22, 27), match='Peleg'>
```

```python
re.search("[A-Z][a-z]", captains)
<re.Match object; span=(0, 2), match='Ah'>
```

```python
re.search("[A-Za-z]+", captains)
<re.Match object; span=(0, 4), match='Ahab'>
```

```python
re.search("[A-Za-z]{7}", captains)
<re.Match object; span=(46, 53), match='Ishmael'>
```

```python
re.search("[a-z]+\@[a-z]+\.[a-z]+", captains)
<re.Match object; span=(6, 21), match='ahab@pequod.com'>
```

```python
re.search("\w\d\w", "His panic over Y2K was overwhelming.")
<re.Match object; span=(15, 18), match='Y2K'>
```

```python
re.search("\w+\@\w+\.\w+", captains)
<re.Match object; span=(6, 21), match='ahab@pequod.com'>
```

```python
m = re.search("(\w+)\@(\w+)\.(\w+)", captains)

print(f'Group 0 is {m.group(0)}')
Group 0 is ahab@pequod.com

print(f'Group 1 is {m.group(1)}')
Group 1 is ahab

print(f'Group 2 is {m.group(2)}')
Group 2 is pequod

print(f'Group 3 is {m.group(3)}')
Group 3 is com
```

```python
m = re.search("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)", captains)

print(f'''
Email address: {m.group()}
Name: {m.group("name")}
Secondary level domain: {m.group("SLD")}
Top level Domain: {m.group("TLD")}''')
Email address: ahab@pequod.com
Name: ahab
Secondary level domain: pequod
Top level Domain: com
```

```python
re.findall("\w+\@\w+\.\w+", captains)
['ahab@pequod.com',
 'peleg@pequod.com',
 'ishmael@pequod.com',
 'herman@acushnet.io',
 'pollard@essex.me']
```

```python
re.findall("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)", captains)
[('ahab', 'pequod', 'com'),
 ('peleg', 'pequod', 'com'),
 ('ishmael', 'pequod', 'com'),
 ('herman', 'acushnet', 'io'),
 ('pollard', 'essex', 'me')]
```

```python
iterator = re.finditer("\w+\@\w+\.\w+", captains)

print(f"An {type(iterator)} object is returned by finditer" )
An <class 'callable_iterator'> object is returned by finditer

m = next(iterator)
f"""The first match, {m.group()} is processed
without processing the rest of the text"""
'The first match, ahab@pequod.com is processed
without processing the rest of the text'
```

```python
re.sub("\d", "#", "Your secret pin is 12345")
'Your secret pin is #####'
```

```python
new_text = re.sub("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)",
                  "\g<TLD>.\g<SLD>.\g<name>", captains)

print(new_text)
Ahab: com.pequod.ahab
Peleg: com.pequod.peleg
Ishmael: com.pequod.ishmael
Herman: io.acushnet.herman
Pollard: me.essex.pollard
```

```python
regex = re.compile("\w+: (?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)")
regex
re.compile(r'\w+: (?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)', re.UNICODE)
```

```python
regex.match(captains)
<re.Match object; span=(0, 21), match='Ahab: ahab@pequod.com'>
```

```python
regex.search(captains)
<re.Match object; span=(0, 21), match='Ahab: ahab@pequod.com'>
```

```python
regex.findall(captains)
[('ahab', 'pequod', 'com'),
 ('peleg', 'pequod', 'com'),
 ('ishmael', 'pequod', 'com'),
 ('herman', 'acushnet', 'io'),
 ('pollard', 'essex', 'me')]
```

```python
new_text = regex.sub("Ahoy \g<name>!", captains)
print(new_text)
Ahoy ahab!
Ahoy peleg!
Ahoy ishmael!
Ahoy herman!
Ahoy pollard!
```

names = ['Rolly', 'Polly', 'Molly']
sorted_names = names.sort()

year = 2022
month = 10
day = 14
hour = 12
minute = 59
second = 11
microsecond = 100

dict([['name', 'Smuah'], ['height', 62]])

df = pd.DataFrame({'Sample Size(mg)': [ 0.24, 2.34, 0.0234 ],
                  '%P':             [40, 34, 12 ],
                  '%Q':             [60, 66, 88 ]})

df = pd.DataFrame([[ 0.24, 40, 60 ],
                   [ 2.34, 34, 66],
                   [0.0234, 12, 88 ]],
                  columns=[ 'Sample Size(mg) ', '%P', '%Q' ])

df['Total Q'] = df['%Q']/df['Sample Size(mg)']

df['Total Q'] = df.loc[:, '%Q']/df.loc[:, 'Sample Size(mg)']

df['Total Q'] = df.iloc[:,2]/df.iloc[:,0]

fig, (ax1, ax2) = plt.subplots(1, 2)
ax1.plot(data['X'], data['Y'])
ax2.plot(data['X'], data['Y1'])
fig.show()

fig, (ax1, ax2) = plt.subplots(1, 2)
ax1.plot('X', 'Y', data=data)
ax2.plot('X', 'Y1', data=data)
fig.show()

gutenberg.words('austen-emma.txt')
gutenberg.sents('austen-emma.txt')
gutenberg.paras('austen-emma.txt')

alice = gutenberg.words('carroll-alice.txt')
alice['Alice']

alice = gutenberg.words('carroll-alice.txt')
alice_r = []
for word in alice_w:
    if word not in string.punctuation:
        if word.lower() not in english_stopwords:
            alice_r.append(word)
alice_dist = nltk.FreqDist(alice_r)
alice_dist.tabulate(10)

alice = Text(gutenberg.words('carroll-alice.txt'))
alice.similar('rabbit')

nltk.download('names')
names = nltk.corpus.names
all_names = names.words('male.txt')
all_names.extend( names.words('female.txt') )
hamlet_w = gutenberg.words('shakespeare-hamlet.txt')
hamlet_names = []
for word in hamlet_w:
    if word in all_names:
        hamlet_names.append(word)

hamlet_dist = nltk.FreqDist(hamlet_names)
hamlet_dist.most_common(5)

list(map(lambda x: f'{x}'*2, 'omni'))

list(map(lambda x: f'{x}{x}', 'omni'))

def fib():
    f0 = 0
    f1 = 1
    while True:
        yield f0
        f0, f1 = f1, f0 + f1