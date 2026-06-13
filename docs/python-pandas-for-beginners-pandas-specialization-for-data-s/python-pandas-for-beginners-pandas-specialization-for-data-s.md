

# Python Pandas 入门指南

数据科学家的 Pandas 专项课程

我们的书籍旨在为初学者教授数据科学与人工智能

# PYTHON PANDAS 入门指南

数据科学家的
PANDAS 专项课程

AI 出版社

© 版权所有 2021 AI 出版社
保留所有权利。
首次印刷，2021

由 AI 出版社编辑
电子书转换与封面设计：AI 出版工作室
由 AI 出版有限责任公司出版

ISBN-13: 978-1-956591-10-1

未经作者直接书面许可，不得复制、转载、翻印或传播本书内容。在任何情况下，出版商均不对因本书所含信息直接或间接造成的任何赔偿、损害或金钱损失承担任何法律责任或指责。

**法律声明：**
未经作者明确同意，您不得修改、使用、分发、销售、引用或转述本书内容的任何部分。

**免责声明：**
请注意，本文档所含信息仅供教育和娱乐用途。不提供任何明示或暗示的保证。读者应理解作者不提供任何法律、专业、财务或医疗建议。在尝试本书解释的任何技术之前，请咨询持证专业人士。

阅读本文档即表示读者同意，在任何情况下，作者均不对因使用本文档所含信息而产生的任何直接或间接损失负责，包括但不限于错误、遗漏或不准确之处。

## 如何联系我们

如果您有任何反馈，请通过电子邮件 [contact@aipublishing.io](mailto:contact@aipublishing.io) 告知我们。

我们非常重视您的反馈，并期待收到您的来信。
这将有助于我们提升书籍质量。

如需获取本书中使用的 Python 代码和材料，请点击以下链接：
[www.aipublishing.io/book-pandas-python](http://www.aipublishing.io/book-pandas-python)
需要订单编号。

# 关于出版商

在 AI 出版公司，我们建立了一个国际学习平台，专门面向年轻学生、初学者、小型企业、初创公司以及数据科学和人工智能领域的新手管理者。

通过我们互动、连贯且实用的书籍和课程，我们帮助初学者学习对开发 AI 和数据科学项目至关重要的技能。

我们的课程和书籍涵盖从基础的语言编程和数据科学入门课程，到使用 Python、R 等编程语言以及一些数据科学和 AI 软件的机器学习、深度学习、计算机视觉、大数据等高级课程。

AI 出版社的核心重点是让我们的学习者能够通过最大限度地利用 AI 和数据科学的力量，为数字问题创建和尝试主动解决方案。

此外，我们通过免费在线内容和电子书提供专业协助，提供有关 AI 实践和数据科学主题的最新且有用的见解，同时消除对 AI 和编程的疑虑和误解。

我们的专家精心开发了在线课程，并保持其简洁、简短且全面，以便您能够清晰有效地理解所有内容，并立即开始实践应用。

我们还为企业提供 AI 和数据科学方面的咨询和企业培训，以便其员工能够高效地完成工作流程。

通过 AI 出版社，您可以始终更接近 AI 和数据科学的创新世界。

如果您渴望学习 AI 和数据科学的方方面面，但不知从何入手，AI 出版社是最佳选择。

请通过电子邮件 [contact@aipublishing.io](mailto:contact@aipublishing.io) 联系我们。

# AI 出版社正在寻找像您这样的作者

有兴趣成为 AI 出版社的作者吗？请通过 [author@aipublishing.io](mailto:author@aipublishing.io) 联系我们。

我们正在与像您一样的开发者和 AI 技术专业人士合作，帮助他们与全球 AI 和数据科学爱好者分享他们的见解。您可以分享您关于 AI 和数据科学热门话题的所有知识。

# 目录

- [如何联系我们](#)
- [关于出版商](#)
- [AI 出版社正在寻找像您这样的作者](#)

## 前言

- [书籍方法](#)
- [本书适合谁？](#)
- [如何使用本书？](#)

## 关于作者

## 与我们取得联系

## 下载 PDF 版本

## 警告

## 第 1 章：简介

- 1.1. 什么是 Pandas？
- 1.2. 环境设置与安装
  - 1.2.1. Windows 设置
  - 1.2.2. Mac 设置
  - 1.2.3. Linux 设置
  - 1.2.4. 使用 Google Colab 云环境
  - 1.2.5. 编写您的第一个程序
- 1.3. Python 速成课程
  - 1.3.1. Python 语法
  - 1.3.2. Python 变量和数据类型
  - 1.3.3. Python 运算符
  - 1.3.4. 条件语句
  - 1.3.5. 迭代语句
  - 1.3.6. 函数
  - 1.3.7. 对象和类
- 练习 1.1
- 练习 1.2

# 第 2 章：Pandas 基础

- 2.1. Pandas Series
  - 2.1.1. 创建 Pandas Series
  - 2.1.2. Pandas Series 的常用操作
- 2.2. Pandas DataFrame
  - 2.2.1. 创建 Pandas DataFrame
  - 2.2.2. Pandas DataFrame 的基本操作
- 2.3. 在 Pandas 中导入数据
  - 2.3.1. 导入 CSV 文件
  - 2.3.2. 导入 TSV 文件
  - 2.3.3. 从数据库导入数据
- 2.4. 处理 Pandas 中的缺失值
  - 2.4.1. 处理缺失的数值
  - 2.4.2. 处理缺失的分类值
- 练习 2.1
- 练习 2.2

# 第 3 章：操作 Pandas DataFrame

- 3.1. 使用索引和切片选择数据
  - 3.1.1. 使用方括号 [] 选择数据
  - 3.1.2. 使用 loc 函数进行索引和切片
  - 3.1.3. 使用 iloc 函数进行索引和切片
- 3.2. 使用 drop() 方法删除行和列
  - 3.2.1. 删除行
  - 3.2.2. 删除列
- 3.3. 使用 Filter 方法筛选行和列
  - 3.3.1. 筛选行
  - 3.3.2. 筛选列
- 3.4. 对 DataFrame 进行排序
- 3.5. Pandas 的 Unique 和 Count 函数
- 练习 3.1
- 练习 3.2

# 第 4 章：使用 Pandas 进行数据分组、聚合与合并

- 4.1. 使用 GroupBy 对数据进行分组
- 4.2. 连接和合并数据
  - 4.2.1. 连接数据
  - 4.2.2. 合并数据
- 4.3. 移除重复项
  - 4.3.1. 移除重复行
  - 4.3.2. 移除重复列
- 4.4. 透视表和交叉表
- 4.5. 离散化和分箱
- 练习 4.1
- 练习 4.2

# 第 5 章：使用 Pandas 进行数据可视化

- 5.1. 简介
- 5.2. 使用 Pandas 加载数据集
- 5.3. 使用 Pandas 绘制直方图
- 5.4. Pandas 折线图
- 5.5. Pandas 散点图
- 5.6. Pandas 条形图
- 5.7. Pandas 箱线图
- 5.8. Pandas 六边形图
- 5.9. Pandas 核密度图
- 5.10. Pandas 饼图
- 练习 5.1
- 练习 5.2

# 第 6 章：使用 Pandas 处理时间序列数据

- 6.1. Pandas 中的时间序列简介
- 6.2. 时间重采样和移位
  - 6.2.1. 使用 Pandas 进行时间采样
  - 6.2.2. 使用 Pandas 进行时间移位
- 6.3. 滚动窗口函数
- 练习 6.1
- 练习 6.2

# 附录：使用 Jupyter Notebook

## 练习解答

- 练习 2.1
- 练习 2.2
- 练习 3.1
- 练习 3.2
- 练习 4.1

## 来自同一出版商

## 前言

随着数据科学和高性能计算硬件的兴起，编程语言也得到了发展。各种编程语言中已经开发出多种库，为复杂的数据科学任务提供了一层抽象。Python编程语言在这方面处于领先地位。超过50%的数据科学相关项目都是使用Python编程开发的。

如果你问一位数据科学专家，哪两个最常用且广泛使用的Python数据科学库是什么，答案几乎总是NumPy库和Pandas库。而这正是本书的重点。它通过不同的用例和示例向你介绍NumPy和Pandas库。

感谢你决定购买本书。我可以向你保证，你不会后悔这个决定。

## 本书方法

本书采用非常简单的方法。第1章是介绍性的，提供了关于设置安装环境的信息。第1章还包含一个简短的Python速成课程，如果你已经熟悉Python，可以跳过。

第2章简要介绍了Pandas。第3章解释了如何操作Pandas数据框，而第4章则重点介绍使用Pandas进行分组、聚合和合并数据。最后，第5章和第6章分别侧重于使用Pandas进行数据可视化和时间序列处理。

每章都从理论上解释概念，然后提供实际示例。每章还包含练习，学生可以用来评估他们对本章所解释概念的理解。每章的Python笔记本都包含在随书附带的*代码文件夹*中。建议你不要从书中复制代码，而是自己编写代码，如果出现错误，将你的代码与相应的Python笔记本进行比较，找出并纠正错误。本书中使用的数据集要么在运行时下载，要么在*资源*文件夹中可用。

不要从PDF笔记本中复制粘贴代码，因为你可能会遇到缩进问题。但是，如果必须复制一些代码，请从Python笔记本中复制。

## 本书适合谁？

本书理想地面向数据科学领域的绝对初学者，以及Python编程领域的初学者。如果你是初学者级别的数据科学家，可以将本书作为NumPy和数据框的入门介绍。如果你已经熟悉Python和数据科学，也可以将本书作为使用NumPy和Pandas执行常见任务的通用参考。

由于本书面向绝对初学者，因此有效使用本书的唯一先决条件是拥有一台可以上网的计算机和基本的编程知识。所有代码和数据集都已提供。但是，你需要互联网来下载数据准备库。

## 如何使用本书？

在每一章中，尝试先理解特定概念的用法，然后执行示例代码。我再次强调，与其复制粘贴代码，不如尝试自己编写代码。然后，如果出现任何错误，你可以将你的代码与书中以及*资源*文件夹中的Python笔记本中提供的源代码进行比较。

最后，回答每章末尾练习中提出的问题。练习的答案在书的末尾给出。

为了方便阅读过程，本书偶尔会以不同颜色呈现三种类型的框标签：**要求**、**进一步阅读**和**动手实践**。这些框的示例如下所示。

> **要求**
此框列出了在进入下一个主题之前需要完成的所有要求。通常，它作为一个检查清单，用于在教程开始前检查一切是否就绪。

> **进一步阅读**
在这里，你将被指向一些外部参考或来源，这些内容将作为正在学习的特定**主题**的补充内容。通常，它包括包、文档和速查表。

> **动手实践**
在这里，你将被指向一个外部文件，以训练和测试关于已学习的**工具**的所有知识。通常，这些文件是Jupyter笔记本（.ipynb）、Python（.py）文件或文档（.pdf）。

框标签**要求**列出了读者在阅读一个或多个主题后需要执行的步骤。**进一步阅读**为特定主题提供相关参考，以了解主题的额外内容。**动手实践**指向实用工具，以开始处理指定主题。请遵循框标签中给出的说明，以更好地理解本书中呈现的主题。

## 关于作者

![](img/12531b42ea362c143703930c04710d53_17_0.png)

M. Usman Malik拥有法国诺曼底大学计算机科学博士学位，主要研究领域是人工智能和机器学习。Muhammad Usman Malik在数据科学领域拥有超过五年的行业经验，曾在私营和公共部门组织工作。他喜欢在空闲时间听音乐和打斯诺克。

你可以关注他的Twitter账号：@usman_malikk。

## 与我们联系

我们欢迎读者的反馈。

有关一般反馈，请通过[contact@aipublishing.io](mailto:contact@aipublishing.io)给我们发送电子邮件，并在主题行中提及书名。

尽管我们已采取非凡措施确保内容的准确性，但错误仍会发生。如果你在本书中发现错误，我们将非常感激你能尽快向我们报告。

如果你有兴趣成为AI Publishing的作者，并且你对某个主题有专长，并且有兴趣撰写或参与一本书，请通过[author@aipublishing.io](mailto:author@aipublishing.io)给我们发送电子邮件。

## 下载PDF版本

我们请求你在此处下载包含本书中使用的截图/图表彩色图像的PDF文件：

[www.aipublishing.io/book-pandas-python](http://www.aipublishing.io/book-pandas-python)
需要订单号。

## 警告

在Python中，缩进非常重要。Python缩进是一种告诉Python解释器一组语句属于特定代码块的方式。在每个循环或if条件之后，务必密切关注缩进。

## 示例

```
# Python program showing
# indentation

site = 'aisciences'

if site == 'aisciences':
    print('Logging to www.aisciences.io...')
else:
    print('retype the URL.')
print('All set !')
```

为避免执行过程中的问题，我们建议你通过以下链接请求访问权限来下载Github上可用的代码。请准备好你的订单号以获取访问权限：

[www.aipublishing.io/book-pandas-python](http://www.aipublishing.io/book-pandas-python)

# 1

## 介绍

在本章中，你将简要了解NumPy和Pandas库是什么以及它们的优势。你还将设置运行本书中NumPy和Pandas脚本所需的环境。本章最后是一个可选的Python编程语言速成课程。

## 1.1. 什么是Pandas？

Pandas库（https://pandas.pydata.org/）是一个开源的、BSD许可的Python库，为多功能的Python编程语言提供高性能、易于使用的数据结构和数据分析工具。

Pandas库提供将数据存储在称为系列和数据框的表格数据结构中的数据结构。使用这些数据结构，你可以执行基于不同标准过滤、合并和操作数据等任务。

在Pandas中，你可以从各种来源导入数据，例如平面文件（CSV、Excel等）、数据库，甚至在线链接。Pandas还提供数据可视化功能。使用Pandas，你可以用一行代码绘制不同类型的静态图。

以下是Python中Pandas库的一些主要优势：

- Pandas提供内置功能，以快速且内存优化的方式处理非常大的数据集。
- Pandas库附带了大量用于数据科学和机器学习任务的默认功能。
- Pandas库可以处理各种输入数据源。
- Pandas使用带标签的索引来记录数据，这对于分割和子集化大型数据集来说是一个极其直观的功能。

本书的第二部分（第7章到第11章）专门介绍Pandas库，你将详细学习Pandas的各种组件和用例。

你可以通过以下pip命令在命令终端中将Pandas包安装到你的Python安装中。

```
$ pip install pandas
```

如果你安装了Python的Anaconda发行版（[https://bit.ly/3koKSwb](https://bit.ly/3koKSwb)），正如本章将要介绍的，Pandas库会默认安装。

## 1.2. 环境设置与安装

### 1.2.1. Windows 设置

现在是时候使用IDE在Windows上安装Python了。本书将全程使用Anaconda，从安装Python到编写多线程代码。现在，让我们开始安装吧。

本节将介绍如何在Windows上下载和安装Anaconda。

请按照以下步骤下载并安装Anaconda。

1. 在浏览器中打开以下网址。
   [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual)
2. 浏览器将带你到以下网页。根据你的操作系统，选择适用于Windows的64位或32位图形安装程序文件。文件将在2-3分钟内下载完成，具体时间取决于你的网络速度。

![](img/12531b42ea362c143703930c04710d53_24_0.png)

3. 下载完成后运行可执行文件。你很可能在下载文件夹中找到下载的文件。运行文件后，安装向导将打开，如下图所示。点击 *下一步* 按钮。

![](img/12531b42ea362c143703930c04710d53_25_0.png)

4. 现在，在 **许可协议** 对话框中点击 *我同意*，如下图所示。

![](img/12531b42ea362c143703930c04710d53_26_0.png)

5. 在 **选择安装类型** 对话框中勾选 *仅我* 单选按钮。然后，点击 *下一步* 按钮继续。

![](img/12531b42ea362c143703930c04710d53_27_0.png)

6. 现在，将显示 **选择安装位置** 对话框。如果需要，可以更改目录，但建议使用默认设置。安装文件夹应至少有3 GB的可用空间用于Anaconda。点击 *下一步* 按钮。

![](img/12531b42ea362c143703930c04710d53_28_0.png)

7. 在 **高级安装选项** 对话框中，选择第二个选项，*将Anaconda注册为我的默认Python 3.8*。点击 *安装* 按钮开始安装，这可能需要一些时间才能完成。

![](img/12531b42ea362c143703930c04710d53_29_0.png)

8. 安装完成后，点击 *下一步*。

![](img/12531b42ea362c143703930c04710d53_30_0.png)

9. 在 **Microsoft Visual Studio Code 安装** 对话框中点击 *跳过*。

![](img/12531b42ea362c143703930c04710d53_31_0.png)

10. 你已成功在Windows上安装了Anaconda。干得漂亮。下一步是取消勾选对话框上的两个复选框。现在，点击 *完成* 按钮。

![](img/12531b42ea362c143703930c04710d53_32_0.png)

### 1.2.2. Mac 设置

Anaconda在Mac上的安装过程几乎相同。图形界面可能有所不同，但你将遵循与Windows相同的步骤。唯一的区别是你必须下载与Mac操作系统兼容的可执行文件。

本节将介绍如何在Mac上下载和安装Anaconda。

请按照以下步骤下载并安装Anaconda。

1. 在浏览器中打开以下网址。
   [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual)
2. 浏览器将带你到以下网页。根据你的操作系统，选择适用于macOS的64位或32位图形安装程序文件。文件将在2-3分钟内下载完成，具体时间取决于你的网络速度。

![](img/12531b42ea362c143703930c04710d53_33_0.png)

3. 下载完成后运行可执行文件。你很可能在下载文件夹中找到下载的文件。文件名应类似于“Anaconda3-5.1.0-Windows-x86_64”。运行文件后，安装向导将打开，如下图所示。点击 *继续* 按钮。

![](img/12531b42ea362c143703930c04710d53_33_1.png)

4. 现在，在 **欢迎使用 Anaconda 3 安装程序** 窗口中点击 *继续*，如下图所示。

![](img/12531b42ea362c143703930c04710d53_34_0.png)

5. **重要信息** 对话框将弹出。只需点击 *继续* 即可使用默认版本，即Anaconda 3。

![](img/12531b42ea362c143703930c04710d53_35_0.png)

6. 在 **软件许可协议** 对话框中点击 *继续*。

![](img/12531b42ea362c143703930c04710d53_36_0.png)

7. 你必须阅读许可协议并点击 *同意* 按钮，然后才能再次点击 *继续* 按钮。

![](img/12531b42ea362c143703930c04710d53_37_0.png)

8. 在出现的下一个窗口中，只需点击 *安装*。

![](img/12531b42ea362c143703930c04710d53_38_0.png)

系统将提示你输入密码。使用你登录Mac电脑时使用的相同密码。现在，点击 *安装软件*。

![](img/12531b42ea362c143703930c04710d53_39_0.png)

9. 在下一个窗口中点击 *继续*。此时你也可以选择安装 **Microsoft VSCode**。

![](img/12531b42ea362c143703930c04710d53_40_0.png)

下一个屏幕将显示安装已成功完成的消息。点击 *关闭* 按钮关闭安装程序。

![](img/12531b42ea362c143703930c04710d53_41_0.png)

就是这样。你已成功在Mac电脑上安装了Anaconda。现在，你可以在Jupyter和Spyder中编写Python代码，方式与在Windows中相同。

### 1.2.3. Linux 设置

我们在Windows和Mac上使用了Python的图形安装程序进行安装。但是，我们将在Ubuntu或Linux上使用命令行安装Python。Linux也更节省资源，软件安装也特别容易。

请按照以下步骤在Linux（Ubuntu发行版）上安装Anaconda。

1. 访问以下链接，从最新可用版本中复制安装程序bash脚本。
   [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual)

![](img/12531b42ea362c143703930c04710d53_42_0.png)

2. 第二步是下载安装程序bash脚本。登录你的Linux计算机并打开终端。现在，转到/tmp目录，并使用curl下载你从Anaconda主页下载的bash脚本。

```
$ cd /tmp

$ curl -o https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
```

3. 你还应该使用SHA-256校验和进行加密哈希验证，以验证安装程序的完整性。

```
$ sha256sum Anaconda3-5.2.0-Linux-x86_64.sh
```

你将获得以下输出。

```
09f53738b0cd3bb96f5b1bac488e5528df9906be2480fe61df40e0e0d19e3d48
Anaconda3-5.2.0-Linux-x86_64.sh
```

4. 第四步是运行Anaconda脚本，如下图所示。

```
$ bash Anaconda3-5.2.0-Linux-x86_64.sh
```

命令行将产生以下输出。你将被要求查看许可协议。持续按 *Enter* 键直到到达末尾。

```
Output

Welcome to Anaconda3 5.2.0

In order to continue the installation process, please review the license agreement.
Please press Enter to continue
>>>
...
Do you approve the license terms? [yes|No]
```

当到达许可协议底部时，输入 *Yes*。

5. 在你同意许可协议后，安装程序将要求你选择安装位置。只需按 *Enter* 键选择默认位置。如果需要，你也可以指定其他位置。

```
Output

Anaconda3 will now be installed on the following location:
    /home/tola/anaconda3

- To confirm the location, press ENTER
- To abort the installation, press CTRL-C
- Otherwise, specify a different location below

[/home/tola/anaconda3] >>>
```

一旦你按 *Enter* 键，安装将继续。再次强调，你需要耐心等待，因为安装过程需要一些时间才能完成。

6. 安装完成后，你将收到以下结果。如果你希望使用conda命令，请输入Yes。

```
Output
```

安装完成。
您是否希望安装程序将 Anaconda3 的安装路径添加到您的 `/home/tola/.bashrc` 文件中的某个路径前？[yes|no]
[no]>>>

此时，您还可以选择下载 Visual Studio Code。请输入 *yes* 或 *no* 以分别表示安装或拒绝。

7. 使用以下命令激活您全新安装的 Anaconda3。

```bash
$ source ~/.bashrc
```

8. 您也可以使用 `conda` 命令来测试安装。

```bash
$ conda list
```

恭喜。您已成功在您的 Linux 系统上安装了 Anaconda。

## 1.2.4. 使用 Google Colab 云环境

除了像 Anaconda 这样的本地 Python 环境外，您也可以在 Google Colab 上运行深度学习应用程序，这是 Google 提供的具有 GPU 支持的深度学习平台。本书中的所有代码都已使用 Google Colab 运行。因此，我也建议您使用 Google Colab。

要通过 Google Colab 运行深度学习应用程序，您只需要一个 Google/Gmail 帐户。一旦您有了 Google/Gmail 帐户，您只需访问：

[https://colab.research.google.com/](https://colab.research.google.com/)

接下来，点击 文件 -> 新建笔记本，如下图所示。

![](img/12531b42ea362c143703930c04710d53_45_0.png)

接下来，要使用 GPU 运行您的代码，请从顶部菜单中选择 运行时 -> 更改运行时类型，如下图所示：

![](img/12531b42ea362c143703930c04710d53_45_1.png)

您应该会看到以下窗口。在此处，从下拉列表中选择 GPU，然后点击保存按钮。

![](img/12531b42ea362c143703930c04710d53_46_0.png)

为确保您运行的是最新版本的 TensorFlow，请在 Google Colab 笔记本单元格中执行以下脚本。以下脚本将更新您的 TensorFlow 版本。

```bash
pip install --upgrade tensorflow
```

要检查您是否确实在运行 TensorFlow 版本 > 2.0，请执行以下脚本。

```python
import tensorflow as tf
print(tf.__version__)
```

使用 Google Cloud，您可以从 Google Drive 导入数据集。执行以下脚本。然后点击出现的链接，如下所示：

```python
from google.colab import drive
drive.mount('/gdrive')
```

在浏览器中访问此 URL：https://accounts.google.com/o/oauth2/auth

输入您的授权码：

系统将提示您允许 Google Colab 访问您的 Google Drive。点击 *允许* 按钮，如下所示：

![](img/12531b42ea362c143703930c04710d53_47_0.png)

您将看到一个链接出现，如下图所示（此处链接已隐藏）。

![](img/12531b42ea362c143703930c04710d53_48_0.png)

复制该链接并将其粘贴到 Google Colab 单元格中的空白字段中，如下所示：

```python
from google.colab import drive
drive.mount('/gdrive')

Go to this URL in a browser: https://accounts.google.com/o/oauth2/auth

Enter your authorization code:
________________________
```

这样，您就可以将数据集从 Google Drive 导入到您的 Google Colab 环境中。

## 1.2.5. 编写您的第一个程序

您现在已经在计算机上安装了 Python，并以 Anaconda 的形式建立了一个独特的环境。现在是时候编写您的第一个程序了，即 Hello World！

首先启动 Anaconda Navigator。首先，在您的 Windows 搜索框中输入“Anaconda Navigator”。接下来，如下图所示，点击 Anaconda Navigator 应用程序图标。

![](img/12531b42ea362c143703930c04710d53_49_0.png)

点击应用程序后，Anaconda 的仪表板将打开。仪表板为您提供了各种工具来编写代码。我们将使用这些工具中最受欢迎的 Jupyter Notebook 来编写和解释本书中的代码。

![](img/12531b42ea362c143703930c04710d53_50_0.png)

Jupyter Notebook 位于仪表板顶部的第二个位置。Jupyter Notebook 的主要特点是，即使您没有互联网访问权限，也可以使用它，因为它直接在您的默认浏览器中运行。另一种打开 Jupyter Notebook 的方法是在 Windows 搜索栏中输入 Jupyter Notebook。随后，点击 Jupyter Notebook 应用程序。该应用程序将在您的浏览器中打开一个新标签页。

![](img/12531b42ea362c143703930c04710d53_51_0.png)

Jupyter Notebook 自身仪表板的右上角有一个 **新建** 按钮，您必须点击它才能打开一个新文档。将出现一个包含多个选项的下拉菜单。点击 *Python 3*。

![](img/12531b42ea362c143703930c04710d53_52_0.png)

一个新的 Python 笔记本将出现供您编写程序。它看起来如下所示。

![](img/12531b42ea362c143703930c04710d53_52_1.png)

从上图可以看出，Jupyter Notebook 由单元格组成，这使得其布局非常简单明了。您将在这些单元格中编写代码。让我们在 Jupyter Notebook 中编写我们的第一个 Python 程序。

![](img/12531b42ea362c143703930c04710d53_53_0.png)

上面的脚本使用 **print()** 方法在输出中打印一个字符串值。**print()** 方法用于在控制台上打印传递给它的任何字符串。如果您看到以下输出，则表示您已成功运行了您的第一个 Python 程序。

## 输出：

欢迎使用 Python 数据可视化

## 1.3. Python 速成课程

在本节中，您将看到对各种 Python 概念的非常简要的介绍。如果您已经精通基本的 Python 概念，可以跳过本节。但如果您是 Python 新手，本节可以作为 Python 的基础入门。

**注意：** Python 是一门功能庞大的语言，拥有无数特性。本节并非您完整的 Python 指南，而仅仅是帮助您初步接触 Python。要了解更多关于 Python 的信息，您可以查看其官方文档，链接将在本节末尾给出。

### 1.3.1. Python 语法

语言的语法是开发人员或编写代码的人必须遵循的一套规则，以确保代码成功执行。就像英语等自然语言有语法和拼写规则一样，编程语言也有自己的规则。

让我们看一些基本的 Python 语法规则。

## 关键字

每种编程语言都有一组特定的单词，它们执行特定的功能，不能用作变量或标识符。Python 有以下一组关键字：

| False | class | finally | is | return |
| None | continue | for | lambda | try |
| True | def | from | nonlocal | while |
| and | del | global | not | with |
| as | elif | if | or | yield |
| assert | else | import | pass | |
| break | except | in | raise | |

例如，关键字 *class* 用于在 Python 中创建一个新类（我们将在后面的章节中详细讨论类）。此外，*if* 关键字创建一个 if 条件。如果您尝试将这些关键字中的任何一个用作变量，您将看到错误。

## Python 语句

Python 中的语句是可执行代码的最小单位。当您为一个标识符赋值时，您基本上就是在编写一条语句。例如，`age = 10` 是一条 Python 语句。当 Python 执行此语句时，它会将值 10 赋给 `age` 标识符。

```python
age = 10
print(age)
```

上面的脚本有两条语句。第一条语句将值 10 赋给 `age` 标识符。第二条语句打印 `age` 标识符。

如果您的语句太长，可以通过将它们括在圆括号、花括号或方括号中来跨行书写，如下所示：

```python
message = ("This is a message "
"it spans multiple lines")

print(message)
```

## 输出：

This is a message it spans multiple lines

在多行上编写语句的另一种方法是在第一行末尾添加一个反斜杠（\）。看下面的脚本：

```python
message = "This is a message " \
"it spans multiple lines"

print(message)
```

输出与前一个脚本相同。

## 缩进

缩进是区分 Python 与其他高级编程语言（如 C++、Java 和 C#）的特性之一。在其他编程语言中，通常使用花括号（{}）来定义代码块。

在 Python 中，缩进用于定义一个新的代码块。Python 中的代码块是一组一起执行的 Python 语句。当你学习循环和条件语句时，你会看到代码块的实际应用。

要定义一个新的代码块，你需要将 Python 代码从左边缩进一个制表符（或四个空格）。

```
age = 8
if age < 10:
    print("Age is less than 10")
    print("You do not qualify")
else:
    print("Age is greater than or equal to 10")
    print("You do qualify")
```

输出：

```
Age is less than 10
You do not qualify
```

在上面的代码中，我们定义了一个标识符 **age**，其值为 8。然后我们使用 *if* 语句检查年龄是否小于 10。如果年龄小于 10，则执行第一个代码块，该代码块在控制台上打印两条语句。你可以看到代码块已经被缩进了。

## 注释

注释用于为程序添加说明。注释不会被执行，你也不必以语句的形式声明它们。注释用于解释代码，这样即使你很久之后再看代码，也能理解你做了什么。

注释可以分为两种类型：单行注释和多行注释。要添加单行注释，你只需添加 #，如下所示：

```
# The following statement adds two numbers

num = 10 + 20  # the result is 30
```

要添加多行注释，你只需在每一行的开头添加一个 #，如下所示：

```
#This is comment 1
#This is comment 2
#This is comment 3
```

### 1.3.2. Python 变量和数据类型

编程语言中的数据类型指的是该语言能够处理的数据类型。以下是 Python 支持的主要数据类型：

- a. 字符串
- b. 整数
- c. 浮点数
- d. 布尔值
- e. 列表
- f. 元组
- g. 字典

变量是存储实际数据的内存地址的别名。可以通过变量名访问和更新存储在内存地址中的数据或值。与 C++、Java 和 C# 等其他编程语言不同，Python 是动态类型的，这意味着在创建变量时不必定义数据类型。相反，数据类型是在运行时确定的。

下面的示例演示了如何创建不同的数据类型以及如何将它们存储在相应的变量中。该脚本还通过 **type()** 函数打印变量的类型。

脚本 1：

```
# A string Variable
first_name = "Joseph"
print(type(first_name))

# An Integer Variable
age = 20
print(type(age))

# A floating point variable
weight = 70.35
print(type(weight))

# A Boolean variable
married = False
print(type(married))

#List
cars = ["Honda", "Toyota", "Suzuki"]
print(type(cars))

#Tuples
days = ("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday",
"Friday", "Saturday")
print(type(days))

#Dictionaries
days2 = {1:"Sunday", 2:"Monday", 3:"Tuesday", 4:"Wednesday",
5:"Thursday", 6:"Friday", 7:"Saturday"}
print(type(days2))
```

输出：

```
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
<class 'list'>
<class 'tuple'>
<class 'dict'>
```

### 1.3.3. Python 运算符

Python 编程语言包含以下类型的运算符：

- a. 算术运算符
- b. 逻辑运算符
- c. 比较运算符
- d. 赋值运算符
- e. 成员运算符

让我们简要回顾一下每种类型的运算符。

## 算术运算符

算术运算符用于在 Python 中执行算术运算。下表总结了 Python 支持的算术运算符。假设 X = 20，Y = 10。

| 运算符名称 | 符号 | 功能 | 示例 |
|---|---|---|---|
| 加法 | + | 将两侧的操作数相加 | X + Y = 30 |
| 减法 | - | 将左侧操作数减去右侧操作数 | X - Y = 10 |
| 乘法 | * | 将两侧的操作数相乘 | X * Y = 200 |
| 除法 | / | 将左侧操作数除以右侧操作数 | X / Y = 2.0 |
| 取模 | % | 将左侧操作数除以右侧操作数并返回余数 | X % Y = 0 |
| 幂运算 | ** | 将左侧操作数取右侧操作数的幂 | X ** Y = 10240000000000 |

以下是算术运算符的示例及输出：

脚本 2：

```
X = 20
Y = 10
print(X + Y)
print(X - Y)
print(X * Y)
print(X / Y)
print(X ** Y)
```

输出：

```
30
10
200
2.0
10240000000000
```

## 逻辑运算符

逻辑运算符用于在 Python 中执行逻辑与、或和非运算。下表总结了逻辑运算符。这里，X 为 True，Y 为 False。

| 运算符 | 符号 | 功能 | 示例 |
| :--- | :--- | :--- | :--- |
| 逻辑与 | and | 如果两个操作数都为真，则条件为真。 | (X and Y) = False |
| 逻辑或 | or | 如果两个操作数中有一个为真，则条件为真。 | (X or Y) = True |
| 逻辑非 | not | 用于反转其操作数的逻辑状态。 | not(X and Y) = True |

以下是解释 Python 逻辑运算符用法的示例。

脚本 3：

```
X = True
Y = False
print(X and Y)
print(X or Y)
print(not(X and Y))
```

输出：

```
False
True
True
```

## 比较运算符

顾名思义，比较运算符用于比较两个或多个操作数。根据操作数之间的关系，比较运算符返回布尔值。下表总结了 Python 中的比较运算符。这里，X 为 20，Y 为 35。

| 运算符 | 符号 | 描述 | 示例 |
| :--- | :--- | :--- | :--- |
| 等于 | == | 如果两个操作数的值相等，则返回 true | (X == Y) = false |
| 不等于 | != | 如果两个操作数的值不相等，则返回 true | (X != Y) = true |
| 大于 | > | 如果左侧操作数的值大于右侧操作数，则返回 true | (X > Y) = False |
| 小于 | < | 如果左侧操作数的值小于右侧操作数，则返回 true | (X < Y) = True |
| 大于或等于 | >= | 如果左侧操作数的值大于或等于右侧操作数，则返回 true | (X >= Y) = False |
| 小于或等于 | <= | 如果左侧操作数的值小于或等于右侧操作数，则返回 true | (X <= Y) = True |

以下示例演示了比较运算符的实际应用：

脚本 4：

```
X = 20
Y = 35

print(X == Y)
print(X != Y)
print(X > Y)
print(X < Y)
print(X >= Y)
print(X <= Y)
```

输出：

```
False
True
False
True
False
True
```

## 赋值运算符

赋值运算符用于为变量赋值。下表总结了赋值运算符。这里，X 为 20，Y 为 10。

| 运算符 | 符号 | 描述 | 示例 |
| :--- | :--- | :--- | :--- |
| 赋值 | = | 用于将右侧操作数的值赋给左侧操作数 | R = X + Y 将 30 赋给 R |
| 加并赋值 | += | 将两侧的操作数相加，并将结果赋给左侧操作数 | X += Y 将 30 赋给 X |
| 减并赋值 | -= | 用左侧操作数减去右侧操作数，并将结果赋给左侧操作数 | X -= Y 将 10 赋给 X |
| 乘并赋值 | *= | 将两侧的操作数相乘，并将结果赋给左侧操作数 | X *= Y 将 200 赋给 X |
| 除并赋值 | /= | 将左侧操作数除以右侧操作数，并将结果赋给左侧操作数 | X /= Y 将 2 赋给 X |
| 取模并赋值 | %= | 将左侧操作数除以右侧操作数，并将余数赋给左侧操作数 | X %= Y 将 0 赋给 X |
| 取幂并赋值 | **= | 将左侧操作数取右侧操作数的幂，并将结果赋给左侧操作数 | X **= Y 将 10240000000000 赋给 X |

## 脚本 5：

```
X = 20; Y = 10
R = X + Y
print(R)

X = 20;
Y = 10
X += Y
print(X)

X = 20;
Y = 10
X -= Y
print(X)

X = 20;
Y = 10
X *= Y
print(X)

X = 20;
Y = 10
X /= Y
print(X)

X = 20;
Y = 10
X %= Y
print(X)

X = 20;
Y = 10
X **= Y
print(X)
```

## 输出：

```
30
30
10
200
2.0
0
10240000000000
```

## 成员运算符

成员运算符用于查找某个项是否是项集合的成员。有两种类型的成员运算符：**in** 运算符和 **not in** 运算符。以下脚本展示了 **in** 运算符的实际应用。

## 脚本 6：

```
days = ("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday",
        "Saturday")
print('Sunday' in days)
```

## 输出：

True

以下是 **not in** 运算符的示例。

## 脚本 7：

```
days = ("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday",
        "Saturday")
print('Xunday' not in days)
```

## 输出：

True

## 1.3.4. 条件语句

Python 中的条件语句用于实现条件逻辑。条件语句帮助你决定是否执行某个代码块。Python 中有三种主要的条件语句：

- a. If 语句
- b. If-else 语句
- c. If-elif 语句

## IF 语句

如果你只需要检查一个条件，而不关心备选条件，可以使用 **if** 语句。例如，如果你想检查 10 是否大于 5，并基于此打印一条语句，你可以使用 if 语句。**if** 语句评估的条件返回一个布尔值。如果 **if** 语句评估的条件为真，则执行其后的代码块。需要提及的是，在 Python 中，一个新的代码块从新行开始，与外部块相比，从左侧缩进一个制表符。

在以下示例中，评估了条件 10 > 5，返回 true。因此，执行 **if** 语句后的代码块，并在控制台打印一条消息。

## 脚本 8：

```
# if 语句

if 10 > 5:
    print("Ten is greater than 10")
```

## 输出：

Ten is greater than 10

## IF-Else 语句

当 *if* 语句的条件返回 false 时，你想执行另一段代码，**If-else** 语句就派上用场了。例如，在以下示例中，条件 5 < 10 将返回 false。因此，执行 **else** 语句后的代码块。

## 脚本 9：

```
# if-else 语句

if 5 > 10:
    print("5 is greater than 10")
else:
    print("10 is greater than 5")
```

## 输出：

```
10 is greater than 5
```

## IF-Elif 语句

当你需要评估多个条件时，**if-elif** 语句就很有用。例如，在以下示例中，我们首先检查 5 > 10，评估结果为 false。接下来，**elif** 语句评估条件 8 < 4，也返回 false。因此，执行最后一个 **else** 语句后的代码块。

## 脚本 10：

```
#if-elif 和 else

if 5 > 10:
    print("5 is greater than 10")
elif 8 < 4:
    print("8 is smaller than 4")
else:
    print("5 is not greater than 10 and 8 is not smaller than 4")
```

## 输出：

```
5 is not greater than 10 and 8 is not smaller than 4
```

## 1.3.5. 迭代语句

迭代语句，也称为循环，用于迭代执行某段代码。Python 中有两种主要的迭代语句。

- a. For 循环
- b. While 循环

## For 循环

**for 循环** 用于迭代执行某段代码一定次数。当你确切知道想要运行代码的迭代或重复次数时，应该使用 **for 循环**。**for 循环** 遍历一个项的集合。在以下示例中，我们使用 **range()** 方法创建了一个包含五个整数的集合。接下来，**for 循环** 迭代五次并打印集合中的每个整数。

## 脚本 11：

```
items = range(5)
    for item in items:
        print(item)
```

## 输出：

- 0
- 1
- 2
- 3
- 4

## While 循环

**while 循环** 会持续执行某段代码，直到评估条件变为 false。例如，以下脚本中的 **while 循环** 会持续执行，直到变量 c 大于 10。

## 脚本 12：

```
c = 0
    while c < 10:
        print(c)
        c = c +1
```

## 输出：

```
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
```

## 1.3.6. 函数

在任何编程语言中，函数都用于实现一段需要在代码中不同位置多次执行的代码。在这种情况下，你可以简单地定义一个包含该段代码的函数，然后在代码中任何需要的地方调用该函数，而不是一遍又一遍地编写冗长的代码。

要在 Python 中创建一个函数，使用 *def* 关键字，后跟函数名和一对圆括号。

一旦定义了函数，你必须调用它来执行函数体内的代码。要调用一个函数，你只需指定函数名，后跟一对圆括号。在以下脚本中，我们创建了一个名为 **myfunc** 的函数，它使用 **print()** 方法在控制台打印一条简单的语句。

## 脚本 13：

```
def myfunc():
    print("This is a simple function")

### 函数调用
myfunc()
```

## 输出：

```
This is a simple function
```

你也可以向函数传递值。这些值在函数调用的圆括号内传递。但是，你也必须在函数定义中指定参数名。在以下脚本中，我们定义了一个名为 **myfuncparam()** 的函数。该函数接受一个参数，即 **num**。在函数调用的圆括号中传递的值将存储在此 **num** 变量中，并由 **myfuncparam()** 方法内的 **print()** 方法打印。

## 脚本 14：

```
def myreturnfunc():
    return "This function returns a value"

val = myreturnfunc()
print(val)
```

## 输出：

> This function returns a value

## 1.3.7. 对象和类

Python 支持面向对象编程（OOP）。在 OOP 中，任何能够执行某些功能并具有某些属性的实体都以对象的形式实现。

例如，一辆汽车可以被实现为一个对象，因为汽车具有一些属性，如价格、颜色、型号，并且可以执行一些功能，如驾驶汽车、换挡、停车等。

同样，一个水果也可以被实现为一个对象，因为水果有价格、名称，你可以吃水果、种植水果，并对水果执行操作。

要创建一个对象，你首先必须定义一个类。例如，在以下示例中，定义了一个类 **Fruit**。该类有两个属性 **name** 和 **price**，以及一个方法 **eat_fruit()**。接下来，我们创建一个 Fruit 类的对象 **f**，然后从 **f** 对象调用 **eat_fruit()** 方法。我们还访问 **f** 对象的 **name** 和 **price** 属性，并在控制台打印它们。

## 脚本 16：

```python
class Fruit:
    name = "apple"
    price = 10

    def eat_fruit(self):
        print("Fruit has been eaten")

f = Fruit()
f.eat_fruit()
print(f.name)
print(f.price)
```

## 输出：

```
Fruit has been eaten
apple
10
```

Python 中的类可以有一个特殊的方法，称为*构造函数*。Python 中构造函数方法的名称是 **__init__()**。每当创建一个类的对象时，就会调用构造函数。请看下面的示例，了解构造函数的实际应用。

## 脚本 17：

```python
class Fruit:
    name = "apple"
    price = 10

    def __init__(self, fruit_name, fruit_price):
        Fruit.name = fruit_name
        Fruit.price = fruit_price

    def eat_fruit(self):
        print("Fruit has been eaten")

f = Fruit("Orange", 15)
f.eat_fruit()
print(f.name)
print(f.price)
```

## 输出：

```
Fruit has been eaten
Orange
15
```

# 延伸阅读 - Python [1]

要了解更多关于 Python 的知识，请查阅 [Python 3 官方文档](https://bit.ly/3rfaLke)。请习惯于搜索和阅读这份文档。它是一个宝贵的知识资源。

# 动手实践 - 练习

现在，轮到你了。请按照**以下练习**中的说明，检验你对 Python 基本概念的理解。这些问题的答案在本书末尾给出。

# 练习 1.1

## 问题 1

当你想重复执行一段代码特定次数时，应该使用哪种迭代方式？

- A. For 循环
- B. While 循环
- C. A 和 B 都可以
- D. 以上都不对

## 问题 2

在 Python 中，一个函数最多可以返回多少个值？

- A. 单个值
- B. 两个值
- C. 超过两个值
- D. 无

### 问题 3

Python 支持以下哪些成员运算符？

- A. In
- B. Out
- C. Not In
- D. A 和 C 都支持

# 练习 1.2

使用 while 循环打印整数 9 的乘法表。

# 2. Pandas 基础

在本章中，你将简要了解 Pandas 的 Series 和 DataFrame，它们是 Pandas 中用于存储数据的两种基本数据结构。接下来，你将学习如何创建这些数据结构以及可以使用 Pandas 执行的一些基本操作。然后，你将学习如何使用各种输入源将数据集导入到 Pandas DataFrame 中。最后，本章将以解释处理 Pandas DataFrame 中缺失数据的技术作为结束。

Pandas 随默认的 Python 安装一起提供。你也可以通过以下 PIP 命令安装 Pandas：

```bash
pip install pandas
```

## 2.1. Pandas Series

Pandas Series 是一种以列的形式存储数据的数据结构。Series 通常用于存储数据集中特定属性的信息。让我们看看如何在 Pandas 中创建一个 Series。

### 2.1.1. 创建 Pandas Series

有多种方法可以使用 Pandas 创建 Series。以下脚本导入 Pandas 模块，然后调用 Series() 类构造函数来创建一个空的 Series。具体操作如下：

# 脚本 1：

```python
# 空 Series

import pandas as pd

my_series = pd.Series()
print(my_series)
```

你也可以使用 NumPy 数组来创建 Series。但是，首先你需要将数组传递给 Series() 类构造函数，如下脚本所示。

## 脚本 2：

```python
# 使用 NumPy 数组创建 Series
import pandas as pd
import numpy as np

my_array = np.array([10, 20, 30, 40, 50])

my_series = pd.Series(my_array)
print(my_series)
```

## 输出：

```
0    10
1    20
2    30
3    40
4    50
dtype: int32
```

在上面的输出中，你可以看到 Series 的索引从 0 开始，到 Series 中项目数量减 1 结束。你也可以为你的 Series 定义自定义索引。为此，你需要将你的索引列表传递给 Series 类的 index 属性，如下脚本所示：

## 脚本 3：

```python
# 带有自定义索引的 Series
import pandas as pd
import numpy as np

my_array = np.array([10, 20, 30, 40, 50])

my_series = pd.Series(my_array, index = ["num1", "num2", "num3", "num4", "num5"])
print(my_series)
```

## 输出：

```
num1    10
num2    20
num3    30
num4    40
num5    50
dtype: int32
```

你也可以通过直接将 Python 列表传递给 Series() 类构造函数来创建 Series。

## 脚本 4：

```python
# 使用列表创建 Series
import pandas as pd
import numpy as np

my_series = pd.Series([10, 20, 30, 40, 50], index = ["num1", "num2",
    "num3", "num4", "num5"])
print(my_series)
```

## 输出：

```
num1    10
num2    20
num3    30
num4    40
num5    50
dtype: int64
```

最后，也可以使用标量值来定义 Series。如果你传递了一个索引列表，标量值将重复与索引列表中项目数量相同的次数。下面是一个例子：

## 脚本 5：

```python
# 使用标量值创建 Series

import pandas as pd
import numpy as np

my_series = pd.Series(25, index = ["num1", "num2", "num3", "num4",
    "num5"])
print(my_series)
```

## 输出：

```
num1    25
num2    25
num3    25
num4    25
num5    25
dtype: int64
```

最后，你也可以使用字典来创建 Series。在这种情况下，字典的键将成为 Series 的索引，而字典的值则作为 Series 的项目插入。下面是一个例子：

## 脚本 6：

```python
# 使用字典创建 Series

my_dict = {'num1' :6,
'num2' :7,
'num3' :8}

my_series = pd.Series(my_dict)
print(my_series)
```

## 输出：

```
num1    6
num2    7
num3    8
dtype: int64
```

## 7.1.2. Pandas Series 的有用操作

让我们看看你可以使用 Pandas Series 执行的一些有用操作。

你可以使用方括号以及索引标签来访问 Series 项目，如下脚本所示：

## 脚本 7：

```python
## 访问项目

import pandas as pd
my_series = pd.Series([10, 20, 30, 40, 50], index = ["num1", "num2",
    "num3", "num4", "num5"])
print(my_series[0])
print(my_series['num3'])
```

## 输出：

```
10
30
```

使用 NumPy 模块中的 min() 和 max() 函数，你可以分别找到 Series 中的最大值和最小值。请参考以下脚本。

## 脚本 8：

```python
## 查找最大值和最小值

import pandas as pd
import numpy as np

my_series = pd.Series([5, 8, 2, 11, 9])

print(np.min(my_series))
print(np.max(my_series))
```

## 输出：

```
2
11
```

同样，NumPy 模块中的 mean() 方法可以找到 Pandas Series 的平均值，如下脚本所示。

## 脚本 9：

```python
## 查找平均值

import pandas as pd
import numpy as np

my_series = pd.Series([5, 8, 2, 11, 9])

print(my_series.mean())
```

## 输出：

```
7.0
```

以下脚本查找 Pandas Series 的中位数。

## 脚本 10：

```python
## 查找中位数

import pandas as pd
import numpy as np

my_series = pd.Series([5, 8, 2, 11, 9])

print(my_series.median())
```

## 输出：

```
8.0
```

你也可以使用 dtype 属性查找 Pandas Series 的数据类型。下面是一个例子：

## 脚本 11：

```python
## 查找数据类型

import pandas as pd
import numpy as np

my_series = pd.Series([5, 8, 2, 11, 9])

print(my_series.dtype)
```

## 输出：

```
int64
```

Pandas Series 也可以使用 tolist() 方法转换为 Python 列表，如下脚本所示：

## 脚本 12：

```python
## 转换为列表

import pandas as pd
import numpy as np

my_series = pd.Series([5, 8, 2, 11, 9])

print(my_series.tolist())
```

## 输出：

```
[5, 8, 2, 11, 9]
```

## 2.2. Pandas DataFrame

Pandas DataFrame 是一种以行和列的形式存储数据的表格数据结构。作为标准，行对应于记录，而列则指代属性。简单来说，Pandas DataFrame 是 Series 的集合。

### 2.2.1. 创建 Pandas DataFrame

与 Series 类似，有多种方法可以创建 Pandas DataFrame。

要创建一个空的 DataFrame，你可以使用 Pandas 模块中的 DataFrame 类，如下所示：

## 脚本 13：

```python
# 空的 pandas dataframe
import pandas as pd
my_df = pd.DataFrame()
print(my_df)
```

## 输出：

```
EmptyDataFrame
Columns: []
Index: []
```

你可以使用列表的列表来创建一个 Pandas dataframe。外部列表中的每个子列表对应于 dataframe 中的一行。子列表中的每个项目成为一个属性值。

要指定列标题，你需要将一个值列表传递给 DataFrame 类的 columns 属性。

下面是一个如何使用列表创建 Pandas dataframe 的示例。

## 脚本 14：

```python
# 使用列表的列表创建 dataframe
import pandas as pd

scores = [['Mathematics', 85], ['English', 91], ['History', 95]]

my_df = pd.DataFrame(scores, columns = ['Subject', 'Score'])
my_df
```

## 输出：

| Subject | Score |
|---|---|
| Mathematics | 85 |
| English | 91 |
| History | 95 |

类似地，你可以使用字典来创建一个 Pandas dataframe。其中一种方法是创建一个字典，其中键对应于列标题。相反，对应的字典值是一个列表，该列表对应于 Pandas dataframe 中的列值。

以下是一个供你参考的示例：

## 脚本 15：

```python
# 使用字典创建 dataframe
import pandas as pd

scores = {'Subject':["Mathematics", "History", "English", "Science",
    "Arts"],
    'Score':[98, 75, 68, 82, 99]
    }

my_df = pd.DataFrame(scores)
my_df
```

## 输出：

| | Subject | Score |
|---|---|---|
| 0 | Mathematics | 98 |
| 1 | History | 75 |
| 2 | English | 68 |
| 3 | Science | 82 |
| 4 | Arts | 99 |

创建 Pandas dataframe 的另一种方法是使用字典列表。每个字典对应于一行。以下是如何操作的示例。

## 脚本 16：

```python
# 使用字典列表创建 dataframe
import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85},
    {'Subject':'History', 'Score':98},
    {'Subject':'English', 'Score':76},
    {'Subject':'Science', 'Score':72},
    {'Subject':'Arts', 'Score':95},
    ]

my_df = pd.DataFrame(scores)
my_df
```

## 输出：

| | Subject | Score |
|---|---|---|
| 0 | Mathematics | 85 |
| 1 | History | 98 |
| 2 | English | 76 |
| 3 | Science | 72 |
| 4 | Arts | 95 |

用于创建 Pandas dataframe 的列表中的字典不必具有相同的大小。

例如，在下面的脚本中，列表中的第四个字典只包含一个项目，而列表中的其他字典则不是这样。相应的 dataframe 将在第二个项目的位置包含一个空值，如下方脚本的输出所示：

## 脚本 17：

```python
# 使用字典列表创建 dataframe
# 包含空值项目

import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85},
    {'Subject':'History', 'Score':98},
    {'Subject':'English', 'Score':76},
    {'Score':72},
    {'Subject':'Arts', 'Score':95},
]

my_df = pd.DataFrame(scores)
my_df
```

## 输出：

| | Subject | Score |
|---|---|---|
| 0 | Mathematics | 85 |
| 1 | History | 98 |
| 2 | English | 76 |
| 3 | NaN | 72 |
| 4 | Arts | 95 |

## 2.2.2. Pandas DataFrame 的基本操作

现在让我们看看你可以对 Pandas dataframe 执行的一些基本操作。

要查看 dataframe 的前 N 行，你可以调用 `head()` 方法，如下方脚本所示：

## 脚本 18：

```python
# 查看头部
import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85},
    {'Subject':'History', 'Score':98},
    {'Subject':'English', 'Score':76},
    {'Subject':'Science', 'Score':72},
    {'Subject':'Arts', 'Score':95},
    ]

my_df = pd.DataFrame(scores)
my_df.head(2)
```

## 输出：

| Subject | Score |
|---|---|
| Mathematics | 85 |
| History | 98 |

要查看最后 N 行，你可以使用 `tail()` 方法。以下是一个示例：

## 脚本 19：

```python
# 查看尾部
my_df = pd.DataFrame(scores)
my_df.tail(2)
```

## 输出：

| | Subject | Score |
|---|---|---|
| 3 | Science | 72 |
| 4 | Arts | 95 |

你也可以使用 `info()` 方法获取 Pandas dataframe 的摘要信息。

# 脚本 20：

```python
# 获取 dataframe 信息

my_df = pd.DataFrame(scores)

my_df.info()
```

在下面的输出中，你可以看到你的 Pandas dataframe 中的条目数量、列数及其列类型等信息。

## 输出：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 5 entries, 0 to 4
Data columns (total 2 columns):
 #   Column      Non-Null Count  Dtype 
---  ------      --------------  ----- 
 0   Subject     5 non-null      object
 1   Score       5 non-null      int64
dtypes: int64(1), object(1)
memory usage: 208.0+ bytes
```

最后，要获取 Pandas dataframe 中数值列的均值、最小值、最大值、标准差等信息，你可以使用 `describe()` 方法，如下方脚本所示：

# 脚本 21：

```python
# 获取数值列的信息
my_df = pd.DataFrame(scores)
my_df.describe()
```

## 输出：

| | Score |
|---|---|
| count | 5.000000 |
| mean | 85.200000 |
| std | 11.388591 |
| min | 72.000000 |
| 25% | 76.000000 |
| 50% | 85.000000 |
| 75% | 95.000000 |
| max | 98.000000 |

## 2.3. 在 Pandas 中导入数据

你可以将各种来源的数据导入到你的 Pandas dataframe 中。本节将讨论其中一些来源。

### 2.3.1. 导入 CSV 文件

CSV 文件是一种文件类型，其中每一行包含一条记录，所有列之间用逗号分隔。

你可以使用 Pandas dataframe 的 **read_csv()** 函数来读取 CSV 文件，如下所示。“iris_data.csv”文件位于本书资源的 *Data* 文件夹中。

## 脚本 22：

```python
import pandas as pd
titanic_data = pd.read_csv(r"D:\Datasets\iris_data.csv")
titanic_data.head()
```

如果你打印 dataframe 的头部，你应该会看到头部包含五列，其中包含关于鸢尾花植物的不同信息。

## 输出：

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

在某些情况下，CSV 文件不包含任何标题。在这种情况下，`read_csv()` 方法会将 CSV 文件的第一行视为 dataframe 的标题。

要为你的 CSV 文件指定自定义标题，你需要将标题列表传递给 `read_csv()` 方法的 `names` 属性，如下方脚本所示。你可以在本书资源的 *Data* 文件夹中找到 “pima-indians-diabetes.csv” 文件。

## 脚本 23：

```python
headers = ["Preg", "Glucose", "BP", "skinThick", "Insulin", "BMI", "DPF",
          "Age", "Class"]

patient_data = pd.read_csv(r"D:\Datasets\pima-indians-diabetes.csv",
                           names = headers)

patient_data.head()
```

在下面的输出中，你可以看到你传递给 `read_csv()` 方法 `name` 属性的列表中的自定义标题。

## 输出：

| | Preg | Glucose | BP | skinThick | Insulin | BMI | DPF | Age | Class |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 6 | 148 | 72 | 35 | 0 | 33.6 | 0.627 | 50 | 1 |
| 1 | 1 | 85 | 66 | 29 | 0 | 26.6 | 0.351 | 31 | 0 |
| 2 | 8 | 183 | 64 | 0 | 0 | 23.3 | 0.672 | 32 | 1 |
| 3 | 1 | 89 | 66 | 23 | 94 | 28.1 | 0.167 | 21 | 0 |
| 4 | 0 | 137 | 40 | 35 | 168 | 43.1 | 2.288 | 33 | 1 |

### 2.3.2. 导入 TSV 文件

TSV 文件与 CSV 文件类似。但在 TSV 文件中，用于分隔列的定界符是单个制表符。**read_csv()** 函数可用于读取 TSV 文件。但是，你必须将 “\t” 作为 “sep” 属性的值传递，如下所示。

**注意：** 你可以在本书资源的 *Data* 文件夹中找到 “iris_data.tsv” 文件。

## 脚本 24：

```python
import pandas as pd
patients_csv = pd.read_csv(r"D:\Datasets\iris_data.tsv", sep='\t')
patients_csv.head()
```

## 2.3.3. 从数据库导入数据

通常，你需要将不同数据库中的数据导入到你的 Pandas 数据框中。本节将介绍如何将各种数据库中的数据导入到 Python 应用程序中。

### 从 SQL Server 导入数据

要从 Microsoft 的 SQL Server 数据库导入数据，你需要先为 Python 安装 “pyodbc” 模块。为此，请在命令终端执行以下命令。

```
$ pip install pyodbc
```

接下来，你需要创建与 SQL Server 数据库的连接。可以使用 “pyodbc” 模块的 **connect()** 方法来创建连接。你需要将驱动程序名称、服务器名称和数据库名称传递给 connect() 方法，如下所示。

**注意：** 要运行以下脚本，你需要创建一个名为 *Titanic* 的数据库，其中包含一个名为 *records* 的表。如何创建数据库和表超出了本书的范围。你可以在下面的链接中找到更多详细信息。

### 延伸阅读 – 使用 SQL Server 进行 CRUD 操作

要了解如何使用 SQL Server 创建数据库和表，请查看此链接：[https://bit.ly/2XwEgAV](https://bit.ly/2XwEgAV)

在以下脚本中，我们连接到 Titanic 数据库。

## 脚本 25：

```python
import pandas as pd
import pyodbc

sql_conn = pyodbc.connect('DRIVER={ODBC Driver 17 for SQL Server}; SERVER=HOARE\SQLEXPRESS; DATABASE=Titanic; Trusted_Connection=yes')
```

一旦连接建立，你需要编写一个 SQL SELECT 查询来获取所需的记录。以下 SQL select 查询从 *records* 表中获取所有记录。

在 Pandas 数据框中，查询和连接对象被传递给 **pd.read_sql()** 函数，以存储查询返回的记录。

最后，打印数据框头部以显示导入表的前五行。

## 脚本 26：

```python
query = "SELECT * FROM records;"
titanic_data = pd.read_sql(query, sql_conn)
titanic_data.head()
```

| | PassengerId | Survived | Pclass | Name | Sex | Age | SibSp | Parch | Ticket | Fare | Cabin | Embarked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | False | 3 | Braund, Mr. Owen Harris | male | 22.0 | 1 | 0 | A/5 21171 | 7.250000 | None | S |
| 1 | 2 | True | 1 | Cumings, Mrs. John Bradley (Florence Briggs Th... | female | 38.0 | 1 | 0 | PC 17599 | 71.283302 | C85 | C |
| 2 | 3 | True | 3 | Heikkinen, Miss. Laina | female | 26.0 | 0 | 0 | STON/O2. 3101282 | 7.925000 | None | S |
| 3 | 4 | True | 1 | Futrelle, Mrs. Jacques Heath (Lily May Peel) | female | 35.0 | 1 | 0 | 113803 | 53.099998 | C123 | S |
| 4 | 5 | False | 3 | Allen, Mr. William Henry | male | 35.0 | 0 | 0 | 373450 | 8.050000 | None | S |

### 从 PostgreSQL 导入数据

要从 PostgreSQL 导入数据，你需要下载 *SQLAlchemy* 模块。执行以下 pip 语句来完成此操作。

```
$ pip install SQLAlchemy
```

接下来，你需要创建一个引擎，它作为 PostgreSQL 服务器和 Python 应用程序之间的连接。以下脚本展示了如何创建连接引擎。你需要在以下脚本中替换你的服务器和数据库名称。

## 脚本 27：

```python
from sqlalchemy import create_engine
engine = create_engine('postgresql://postgres:abc123@
    localhost:5432/Titanic')
```

要将查询返回的记录存储在 Pandas 数据框中，查询和连接对象被传递给 Pandas 数据框的 **pd.read_sql()** 函数。最后，打印数据框头部以显示导入表的前五行。

## 脚本 28：

```python
import pandas as pd
titanic_data = pd.read_sql_query('select * from "records"', con=engine)
titanic_data.head()
```

| PassengerId | Survived | Pclass | Name | Sex | Age | SibSp | Parch | Ticket | Fare | Cabin | Embarked |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | False | 3 | Braund, Mr. Owen Harris | male | 22.0 | 1 | 0 | A/5 21171 | 7.250000 | None | S |
| 1 | 2 | True | 1 | Cumings, Mrs. John Bradley (Florence Briggs Th... | female | 38.0 | 1 | 0 | PC 17599 | 71.283302 | C85 | C |
| 2 | 3 | True | 3 | Heikkinen, Miss. Laina | female | 26.0 | 0 | 0 | STON/O2. 3101282 | 7.925000 | None | S |
| 3 | 4 | True | 1 | Futrelle, Mrs. Jacques Heath (Lily May Peel) | female | 35.0 | 1 | 0 | 113803 | 53.099998 | C123 | S |
| 4 | 5 | False | 3 | Allen, Mr. William Henry | male | 35.0 | 0 | 0 | 373450 | 8.050000 | None | S |

> 延伸阅读 – 使用 PostgreSQL 进行 CRUD 操作
要了解如何使用 PostgreSQL 创建数据库和表，请查看此链接：https://bit.ly/2XyJr3f

### 从 SQLite 导入数据

要从 SQLite 数据库导入数据，你不需要任何外部模块。你可以使用默认的 *sqlite3* 模块。

第一步是连接到 SQLite 数据库。为此，你可以使用 sqlite3 模块的 **connect()** 方法，如下所示。

## 脚本 29：

```python
import sqlite3
import pandas as pd
# Create your connection.
cnx = sqlite3.connect('E:/Titanic.db')
```

接下来，你可以调用 Pandas 数据框的 pd.read_sql() 函数，并将其传递给 SELECT 查询和数据库连接。最后，打印数据框头部以显示导入表的前五行。

## 脚本 30：

```python
titanic_data = pd.read_sql_query("SELECT * FROM records", cnx)
titanic_data.head()
```

| PassengerId | Survived | Pclass | Name | Sex | Age | SibSp | Parch | Ticket | Fare | Cabin | Embarked |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | False | 3 | Braund, Mr. Owen Harris | male | 22.0 | 1 | 0 | A/5 21171 | 7.250000 | None | S |
| 1 | 2 | True | 1 | Cumings, Mrs. John Bradley (Florence Briggs Th... | female | 38.0 | 1 | 0 | PC 17599 | 71.283302 | C85 | C |
| 2 | 3 | True | 3 | Heikkinen, Miss. Laina | female | 26.0 | 0 | 0 | STON/O2. 3101282 | 7.925000 | None | S |
| 3 | 4 | True | 1 | Futrelle, Mrs. Jacques Heath (Lily May Peel) | female | 35.0 | 1 | 0 | 113803 | 53.100000 | C123 | S |
| 4 | 5 | False | 3 | Allen, Mr. William Henry | male | 35.0 | 0 | 0 | 373450 | 8.050000 | None | S |

延伸阅读 – 使用 SQLite 进行 CRUD 操作

要了解如何使用 SQLite 创建数据库和表，请查看此链接：[https://bit.ly/2BAXZXL](https://bit.ly/2BAXZXL)

## 2.4. 处理 Pandas 中的缺失值

缺失值，顾名思义，是数据集中不包含任何值的观测值。缺失值会改变数据模式，因此，理解为什么数据集中会出现缺失值以及如何处理它们至关重要。

本节将通过示例介绍处理 Pandas 数据框中缺失值的不同技术。

### 2.4.1. 处理缺失的数值数据

要处理缺失的数值数据，我们可以使用统计技术。使用统计技术或算法用统计生成的值替换缺失值称为插补。

本节将介绍如何进行中位数和均值插补。均值或中位数插补是处理缺失数值数据最常用的插补技术之一。

在均值或中位数插补中，列中的缺失值被该特定列中所有剩余值的均值或中位数替换。

例如，如果你有一个包含以下数据的列：

| Age |
|---|
| 15 |
| NA |
| 20 |
| 25 |
| 40 |

在上面的 Age 列中，第二个值缺失。因此，通过均值和中位数插补，你可以用该列中所有其他值的均值或中位数替换第二个值。例如，以下列包含所有剩余值的均值，即第二行的 25。如果你愿意，也可以用中位数替换此值。

| Age |
|---|
| 15 |
| **25** |
| 20 |
| 25 |
| 40 |

让我们看一个均值和中位数插补的实际例子。首先，我们将导入 Titanic 数据集并找到包含缺失值的列。然后，我们将对包含缺失值的列应用均值和中位数插补。最后，我们将看到对缺失值应用均值和中位数插补的效果。

你无需下载泰坦尼克号数据集。如果你导入Seaborn库，泰坦尼克号数据会随之下载。以下脚本导入泰坦尼克号数据集并显示其前五行。

## 脚本 31：

```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.rcParams["figure.figsize"] = [8, 6]
sns.set_style("darkgrid")

titanic_data = sns.load_dataset('titanic')

titanic_data.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 3 | male | 22.0 | 1 | 0 | 7.2500 | S | Third | man | True | NaN | Southampton | no | False |
| 1 | 1 | female | 38.0 | 1 | 0 | 71.2833 | C | First | woman | False | C | Cherbourg | yes | False |
| 1 | 3 | female | 26.0 | 0 | 0 | 7.9250 | S | Third | woman | False | NaN | Southampton | yes | True |
| 1 | 1 | female | 35.0 | 1 | 0 | 53.1000 | S | First | woman | False | C | Southampton | yes | False |
| 0 | 3 | male | 35.0 | 0 | 0 | 8.0500 | S | Third | man | True | NaN | Southampton | no | True |

让我们从数据集中筛选一些数值列，看看它们是否包含任何缺失值。

## 脚本 32：

```python
titanic_data = titanic_data[["survived", "pclass", "age", "fare"]]
titanic_data.head()
```

## 输出：

| | survived | pclass | age | fare |
|---|---|---|---|---|
| 0 | 0 | 3 | 22.0 | 7.2500 |
| 1 | 1 | 1 | 38.0 | 71.2833 |
| 2 | 1 | 3 | 26.0 | 7.9250 |
| 3 | 1 | 1 | 35.0 | 53.1000 |
| 4 | 0 | 3 | 35.0 | 8.0500 |

要找出上述列中的缺失值，你需要首先在**titanic_data**数据框上调用**isnull()**方法，然后调用**mean()**方法，如下所示。

## 脚本 33：

```python
titanic_data.isnull().mean()
```

## 输出：

```
survived    0.000000
pclass      0.000000
age         0.198653
fare        0.000000
dtype: float64
```

上述输出显示，只有*age*列包含缺失值。缺失值的比例约为19.86%。

现在让我们找出*age*列中所有非缺失值的中位数和平均值。

## 脚本 34：

```python
median = titanic_data.age.median()
print(median)

mean = titanic_data.age.mean()
print(mean)
```

## 输出：

```
28.0
29.69911764705882
```

age列的中位数为28，平均值为29.6991。

为了绘制实际年龄、中位数年龄和平均年龄的核密度图，我们将在Pandas数据框中添加列。

## 脚本 35：

```python
import numpy as np

titanic_data['Median_Age'] = titanic_data.age.fillna(median)

titanic_data['Mean_Age'] = titanic_data.age.fillna(mean)

titanic_data['Mean_Age'] = np.round(titanic_data['Mean_Age'], 1)

titanic_data.head(20)
```

上述脚本向**titanic_data**数据框添加了**Median_Age**和**Mean_Age**列，并打印了前20条记录。以下是上述脚本的输出：

## 输出：

| | survived | pclass | age | fare | Median_Age | Mean_Age |
|---|---|---|---|---|---|---|
| 0 | 0 | 3 | 22.0 | 7.2500 | 22.0 | 22.0 |
| 1 | 1 | 1 | 38.0 | 71.2833 | 38.0 | 38.0 |
| 2 | 1 | 3 | 26.0 | 7.9250 | 26.0 | 26.0 |
| 3 | 1 | 1 | 35.0 | 53.1000 | 35.0 | 35.0 |
| 4 | 0 | 3 | 35.0 | 8.0500 | 35.0 | 35.0 |
| 5 | 0 | 3 | NaN | 8.4583 | 28.0 | 29.7 |
| 6 | 0 | 1 | 54.0 | 51.8625 | 54.0 | 54.0 |
| 7 | 0 | 3 | 2.0 | 21.0750 | 2.0 | 2.0 |
| 8 | 1 | 3 | 27.0 | 11.1333 | 27.0 | 27.0 |
| 9 | 1 | 2 | 14.0 | 30.0708 | 14.0 | 14.0 |
| 10 | 1 | 3 | 4.0 | 16.7000 | 4.0 | 4.0 |
| 11 | 1 | 1 | 58.0 | 26.5500 | 58.0 | 58.0 |
| 12 | 0 | 3 | 20.0 | 8.0500 | 20.0 | 20.0 |
| 13 | 0 | 3 | 39.0 | 31.2750 | 39.0 | 39.0 |
| 14 | 0 | 3 | 14.0 | 7.8542 | 14.0 | 14.0 |
| 15 | 1 | 2 | 55.0 | 16.0000 | 55.0 | 55.0 |
| 16 | 0 | 3 | 2.0 | 29.1250 | 2.0 | 2.0 |
| 17 | 1 | 2 | NaN | 13.0000 | 28.0 | 29.7 |
| 18 | 0 | 3 | 31.0 | 18.0000 | 31.0 | 31.0 |
| 19 | 1 | 3 | NaN | 7.2250 | 28.0 | 29.7 |

上述输出中高亮显示的行表明，**age**列中的NaN（即空值）已被**Median_Age**列中的中位数值和**Mean_Age**列中的平均值所替换。

均值和中位数插补可能会影响包含缺失值的列的数据分布。具体来说，由于更多值被添加到分布的中心，该列的方差现在因均值和中位数插补而减小。以下脚本绘制了**age**、**Median_Age**和**Mean_Age**列的数据分布。

## 脚本 36：

```python
fig = plt.figure()
ax = fig.add_subplot(111)

titanic_data['age'] .plot(kind='kde', ax=ax)

titanic_data['Median_Age'] .plot(kind='kde', ax=ax, color='red')

titanic_data['Mean_Age'] .plot(kind='kde', ax=ax, color='green')

lines, labels = ax.get_legend_handles_labels()
ax.legend(lines, labels, loc='best')
```

以下是上述脚本的输出：

## 输出：

```
<matplotlib.legend.Legend at 0x1b1414a3c70>
```

![](img/12531b42ea362c143703930c04710d53_187_0.png)

你可以看到，*age*列中的默认值已被均值和中位数插补扭曲，数据集的整体方差也降低了。

## 建议

如果数据是随机缺失的，可以使用均值和中位数插补来处理缺失的数值数据。如果数据是正态分布的，均值插补更好；否则，在分布偏斜的情况下，中位数插补是首选。

## 2.4.2. 处理缺失的分类值

### 频率类别插补

处理分类列中缺失值的最常见方法之一是用最频繁出现的值（即该列的众数）替换缺失值。正因如此，频率类别插补也被称为众数插补。让我们来看一个频率类别插补的实际例子。

我们将再次使用泰坦尼克号数据集。我们将首先尝试找出*age*、*fare*和*embark_town*列中缺失值的百分比。

## 脚本 37：

```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.rcParams["figure.figsize"] = [8, 6]
sns.set_style("darkgrid")

titanic_data = sns.load_dataset('titanic')

titanic_data = titanic_data[["embark_town", "age", "fare"]]
titanic_data.head()
titanic_data.isnull().mean()
```

## 输出：

```
embark_town    0.002245
age             0.198653
fare            0.000000
dtype: float64
```

输出显示*embark_town*和*age*列有缺失值。*embark_town*列的缺失值比例非常小。

让我们绘制一个条形图，显示*embark_town*列中的每个类别与乘客数量的关系。

## 脚本 38：

```python
titanic_data.embark_town.value_counts().sort_values(ascending=False).plot.
plt.xlabel('Embark Town')
plt.ylabel('Number of Passengers')
```

下面的输出清楚地表明，大多数乘客从南安普顿登船。

## 输出：

```
Text(0, 0.5, 'Number of Passengers')
```

![](img/12531b42ea362c143703930c04710d53_193_0.png)

让我们确认*Southampton*是否是*embark_town*列的众数值。

## 脚本 39：

```python
titanic_data.embark_town.mode()
```

## 输出：

```
0 Southampton
dtype:object
```

接下来，我们可以简单地用*Southampton*替换*embark_town*列中的缺失值。

## 脚本 40：

```python
titanic_data.embark_town.fillna('Southampton', inplace=True)
```

现在让我们找出*age*列的众数，并用它来替换*age*列中的缺失值。

## 脚本 41：

```python
titanic_data.age.mode()
```

## 输出：

```
0 24.0
dtype: float64
```

输出显示*age*列的众数是24。因此，我们可以使用这个值来替换*age*列中的缺失值。

## 脚本 42：

```python
import numpy as np

titanic_data['age_mode'] = titanic_data.age.fillna(24)

titanic_data.head(20)
```

## 输出：

| embark_town | age | fare | age_mode |
|---|---|---|---|
| 0 | Southampton | 22.0 | 7.2500 | 22.0 |
| 1 | Cherbourg | 38.0 | 71.2833 | 38.0 |
| 2 | Southampton | 26.0 | 7.9250 | 26.0 |
| 3 | Southampton | 35.0 | 53.1000 | 35.0 |
| 4 | Southampton | 35.0 | 8.0500 | 35.0 |
| 5 | Queenstown | NaN | 8.4583 | 24.0 |
| 6 | Southampton | 54.0 | 51.8625 | 54.0 |
| 7 | Southampton | 2.0 | 21.0750 | 2.0 |
| 8 | Southampton | 27.0 | 11.1333 | 27.0 |
| 9 | Cherbourg | 14.0 | 30.0708 | 14.0 |
| 10 | Southampton | 4.0 | 16.7000 | 4.0 |
| 11 | Southampton | 58.0 | 26.5500 | 58.0 |
| 12 | Southampton | 20.0 | 8.0500 | 20.0 |
| 13 | Southampton | 39.0 | 31.2750 | 39.0 |
| 14 | Southampton | 14.0 | 7.8542 | 14.0 |
| 15 | Southampton | 55.0 | 16.0000 | 55.0 |
| 16 | Queenstown | 2.0 | 29.1250 | 2.0 |
| 17 | Southampton | NaN | 13.0000 | 24.0 |
| 18 | Southampton | 31.0 | 18.0000 | 31.0 |
| 19 | Cherbourg | NaN | 7.2250 | 24.0 |

最后，让我们为原始的 *age* 列和用众数值替代缺失值的 *age* 列绘制核密度估计图。

## 脚本 43：

```python
plt.rcParams["figure.figsize"] = [8,6]

fig = plt.figure()
ax = fig.add_subplot(111)

titanic_data['age'].plot(kind='kde', ax=ax)

titanic_data['age_mode'].plot(kind='kde', ax=ax, color='red')

lines, labels = ax.get_legend_handles_labels()
ax.legend(lines, labels, loc='best')
```

## 输出：

```
<matplotlib.legend.Legend at 0x1b1416139a0>
```

![](img/12531b42ea362c143703930c04710d53_204_0.png)

# 缺失类别填充

缺失值填充会添加一个任意类别，例如 *missing*，来替代缺失值。来看一个缺失值填充的例子。

让我们加载泰坦尼克号数据集，看看是否有任何分类列包含缺失值。

## 脚本 44：

```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.rcParams["figure.figsize"] = [8,6]
sns.set_style("darkgrid")

titanic_data = sns.load_dataset('titanic')
titanic_data = titanic_data[["embark_town", "age", "fare"]]
titanic_data.head()
titanic_data.isnull().mean()
```

## 输出：

```
embark_town    0.002245
age            0.198653
fare           0.000000
dtype: float64
```

输出显示 *embark_town* 列是一个分类列，也包含一些缺失值。我们将对这一列应用缺失值填充。

## 脚本 45：

```python
titanic_data.embark_town.fillna('Missing', inplace=True)
```

应用缺失值填充后，为 *embark_town* 列绘制条形图。你可以看到，*missing* 类别的条形图非常小，几乎可以忽略不计。

## 脚本 46：

```python
titanic_data.embark_town.value_counts().sort_values(ascending=False).plot(kind='bar')
plt.xlabel('Embark Town')
plt.ylabel('Number of Passengers')
```

## 输出：

```
Text(0, 0.5, 'Number of Passengers')
```

![](img/12531b42ea362c143703930c04710d53_210_0.png)

# 延伸阅读 – Pandas 基础

- 1. 查看[官方文档](https://bit.ly/3mQnfOE)以了解更多关于 Pandas 基础的知识。
- 2. 你可以通过此链接 ([https://matplotlib.org/](https://matplotlib.org/)) 学习更多关于 Matplotlib 数据绘图的知识。

## 动手实践 – 练习

现在，轮到你了。请按照**以下练习**中的说明，检查你对本章所学 Pandas 基础知识的理解。这些问题的答案在本书末尾给出。

## 练习 2.1

**问题 1：**

均值和中位数填充的主要缺点是什么？

- A. 扭曲数据分布
- B. 扭曲数据方差
- C. 扭曲数据协方差
- D. 以上所有

**问题 2：**

如何显示名为 “my_df” 的 Pandas 数据框的最后三行？

- A. my_df.end(3)
- B. my_df.bottom(3)
- C. my_df.top(-3)
- D. my_df.tail(3)

**问题 3：**

你可以使用以下哪种方式创建一个 Pandas 序列：

- A. NumPy 数组
- B. 列表
- C. 字典
- D. 以上所有

## 练习 2.2

用泰坦尼克号数据集中 “deck” 列出现频率最高的类别替换该列中的缺失值。为更新后的 “deck” 列绘制条形图。泰坦尼克号数据集可以使用以下 Seaborn 命令下载：

```python
import seaborn as sns

sns.load_dataset('titanic')
```

## 3. 操作 Pandas 数据框

一旦你将数据加载到 Pandas 数据框中，你可能需要进一步操作数据并执行各种功能，例如筛选特定列、删除其他列、选择行或子集、对数据排序、查找唯一值等等。你将在本章中学习所有这些功能。

你将首先了解如何通过索引和切片选择数据，然后学习如何从数据中删除不需要的行或列。接着，你将研究如何筛选所需的行和列。本章最后将解释如何对 Pandas 数据框进行排序和查找唯一值。

### 3.1. 使用索引和切片选择数据

索引是指使用 Pandas 数据框的索引或列信息来获取数据。而切片则是指使用索引技术对 Pandas 数据框进行切片。

在本节中，你将看到索引和切片 Pandas 数据框的不同技术。

你将在本节中使用泰坦尼克号数据集，你可以通过 Seaborn 库的 load_dataset() 方法导入它，如下所示。

# 脚本 1：

```python
import matplotlib.pyplot as plt
import seaborn as sns

# sets the default style for plotting
sns.set_style("darkgrid")

titanic_data = sns.load_dataset('titanic')
titanic_data.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 3 | male | 22.0 | 1 | 0 | 7.2500 | S | Third | man | True | NaN | Southampton | no | False |
| 1 | 1 | female | 38.0 | 1 | 0 | 71.2833 | C | First | woman | False | C | Cherbourg | yes | False |
| 1 | 3 | female | 26.0 | 0 | 0 | 7.9250 | S | Third | woman | False | NaN | Southampton | yes | True |
| 1 | 1 | female | 35.0 | 1 | 0 | 53.1000 | S | First | woman | False | C | Southampton | yes | False |
| 0 | 3 | male | 35.0 | 0 | 0 | 8.0500 | S | Third | man | True | NaN | Southampton | no | True |

### 3.1.1. 使用方括号 [] 选择数据

从不同列中选择数据最简单的方法之一是使用方括号。要从 Pandas 数据框中以序列的形式获取列数据，你需要在 Pandas 数据框名称后的方括号内传递列名。

以下脚本从泰坦尼克号数据集的 class 列中选择记录。

## 脚本 2：

```python
print(titanic_data["class"])
type(titanic_data["class"])
```

## 输出：

```
0      Third
1      First
2      Third
3      First
4      Third
...
886    Second
887     First
888     Third
889     First
890     Third
Name: class, Length: 891, dtype: category
Categories (3, object): ['First', 'Second', 'Third']
Out[2]:
pandas.core.series.Series
```

你可以通过在方括号内传递一个包含列名的字符串列表来选择多个列。然后你将得到一个包含指定列的 Pandas 数据框，如下所示。

## 脚本 3：

```python
print(type(titanic_data[["class", "sex", "age"]]))
titanic_data[["class", "sex", "age"]]
```

## 输出：

| | class | sex | age |
|---|---|---|---|
| 0 | Third | male | 22.0 |
| 1 | First | female | 38.0 |
| 2 | Third | female | 26.0 |
| 3 | First | female | 35.0 |
| 4 | Third | male | 35.0 |
| ... | ... | ... | ... |
| 886 | Second | male | 27.0 |
| 887 | First | female | 19.0 |
| 888 | Third | female | NaN |
| 889 | First | male | 26.0 |
| 890 | Third | male | 32.0 |

你也可以根据某些列的值来筛选行。为此，你需要将条件传递给方括号内的筛选器。例如，下面的脚本返回泰坦尼克号数据集中 sex 列包含值 “male” 的所有记录。

## 脚本 4：

```python
my_df = titanic_data[titanic_data["sex"] == "male"]
my_df.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 3 | male | 22.0 | 1 | 0 | 7.2500 | S | Third | man | True | NaN | Southampton | no | False |
| 4 | 3 | male | 35.0 | 0 | 0 | 8.0500 | S | Third | man | True | NaN | Southampton | no | True |
| 5 | 3 | male | NaN | 0 | 0 | 8.4583 | Q | Third | man | True | NaN | Queenstown | no | True |
| 6 | 1 | male | 54.0 | 0 | 0 | 51.8625 | S | First | man | True | E | Southampton | no | True |
| 7 | 3 | male | 2.0 | 3 | 1 | 21.0750 | S | Third | child | False | NaN | Southampton | no | False |

你可以在方括号内指定多个条件。以下脚本返回那些 sex 列包含字符串 "male"，同时 class 列包含字符串 "First" 的记录。

## 脚本 5：

```python
my_df = titanic_data[(titanic_data["sex"] == "male") &
    (titanic_data["class"] == "First")]
my_df.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 6 | 0 | 1 | male | 54.0 | 0 | 0 | 51.8625 | S | First | man | True | E | Southampton | no | True |
| 23 | 1 | 1 | male | 28.0 | 0 | 0 | 35.5000 | S | First | man | True | A | Southampton | yes | True |
| 27 | 0 | 1 | male | 19.0 | 3 | 2 | 263.0000 | S | First | man | True | C | Southampton | no | False |
| 30 | 0 | 1 | male | 40.0 | 0 | 0 | 27.7208 | C | First | man | True | NaN | Cherbourg | no | True |
| 34 | 0 | 1 | male | 28.0 | 1 | 0 | 82.1708 | C | First | man | True | NaN | Cherbourg | no | False |

你也可以使用 `isin()` 函数来指定一组值以筛选记录。例如，下面的脚本筛选出 age 列包含值 20、21 或 22 的所有记录。

## 脚本 6：

```python
ages = [20,21,22]
age_dataset = titanic_data[titanic_data["age"].isin(ages)]
age_dataset.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 3 | male | 22.0 | 1 | 0 | 7.25 | S | Third | man | True | NaN | Southampton | no | False |
| 12 | 3 | male | 20.0 | 0 | 0 | 8.05 | S | Third | man | True | NaN | Southampton | no | True |
| 37 | 3 | male | 21.0 | 0 | 0 | 8.05 | S | Third | man | True | NaN | Southampton | no | True |
| 51 | 3 | male | 21.0 | 0 | 0 | 7.80 | S | Third | man | True | NaN | Southampton | no | True |
| 56 | 2 | female | 21.0 | 0 | 0 | 10.50 | S | Second | woman | False | NaN | Southampton | yes | True |

## 3.1.2. 使用 loc 函数进行索引和切片

Pandas dataframe 中的 `loc` 函数也可用于筛选 dataframe 中的记录。

要创建本节示例中使用的虚拟 dataframe，请运行以下脚本：

## 脚本 7：

```python
import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85, 'Grade': 'B', 'Remarks': 'Good',
    },
    {'Subject':'History', 'Score':98, 'Grade': 'A','Remarks':
    'Excellent'},
    {'Subject':'English', 'Score':76, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Science', 'Score':72, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Arts', 'Score':95, 'Grade': 'A','Remarks': 'Excellent'},
    ]

my_df = pd.DataFrame(scores)
my_df.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 1 | History | 98 | A | Excellent |
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |
| 4 | Arts | 95 | A | Excellent |

现在让我们看看如何筛选记录。要筛选 `my_df` dataframe 中索引为 2 的行，你需要在 `loc` 函数后的方括号内传入 2。这里有一个例子：

## 脚本 8：

```python
print(my_df.loc[2])
type(my_df.loc[2])
```

在下面的输出中，你可以看到索引为 2 的行（第 3 行）的数据以序列的形式呈现。

## 输出：

```
Subject English
Score 76
Grade C
Remarks Fair
Name: 2, dtype: object
Out[7]:
pandas.core.series.Series
```

你也可以使用 `loc` 函数指定索引范围来筛选记录。例如，以下脚本筛选索引从 2 到 4 的记录。

## 脚本 9：

```python
my_df.loc[2:4]
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |
| 4 | Arts | 95 | A | Excellent |

除了筛选行，你还可以使用 `loc` 函数指定要筛选的列。

以下脚本筛选索引从 2 到 4 的行中 Grade 和 Score 列的值。

## 脚本 10：

```python
my_df.loc[2:4, ["Grade", "Score"]]
```

## 输出：

| Grade | Score |
|---|---|
| 2 C | 76 |
| 3 C | 72 |
| 4 A | 95 |

除了传递默认的整数索引，你还可以向 `loc` 函数传递命名或带标签的索引。

让我们创建一个带有命名索引的 dataframe。运行以下脚本来实现：

## 脚本 11：

```python
import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85, 'Grade': 'B', 'Remarks': 'Good',
    },
    {'Subject':'History', 'Score':98, 'Grade': 'A','Remarks':
    'Excellent'},
    {'Subject':'English', 'Score':76, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Science', 'Score':72, 'Grade': 'C', 'Remarks': 'Fair'},
    {'Subject':'Arts', 'Score':95, 'Grade': 'A', 'Remarks': 'Excellent'},
    ]

my_df = pd.DataFrame(scores, index = ["Student1", "Student2", "Student3",
    "Student4", "Student5"])
my_df
```

从下面的输出中，你可以看到 `my_df` dataframe 现在包含了命名索引，例如 Student1、Student2 等。

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| **Student1** | Mathematics | 85 | B | Good |
| **Student2** | History | 98 | A | Excellent |
| **Student3** | English | 76 | C | Fair |
| **Student4** | Science | 72 | C | Fair |
| **Student5** | Arts | 95 | A | Excellent |

现在让我们使用 Student1 作为 `loc` 函数中的索引值来筛选一条记录。

## 脚本 12：

```python
my_df.loc["Student1"]
```

## 输出：

```
Subject Mathematics
Score       85
Grade        B
Remarks     Good
Name: Student1, dtype: object
```

如下所示，你可以向 `loc` 方法传递一个包含多个命名索引的列表。以下脚本筛选索引为 *Student1* 和 *Student2* 的记录。

## 脚本 13：

```python
index_list = ["Student1", "Student2"]
my_df.loc[index_list]
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| **Student1** | Mathematics | 85 | B | Good |
| **Student2** | History | 98 | A | Excellent |

你也可以在使用命名索引筛选记录时，获取特定列的值。

以下脚本返回命名索引为 *Student1* 的记录中 Grade 列的值。

## 脚本 14：

```python
my_df.loc["Student1", "Grade"]
```

## 输出：

'B'

就像处理默认整数索引一样，你可以在 `loc` 函数中使用命名索引来指定记录范围。

以下函数返回索引从 Student1 到 Student2 的 Grade 列的值。

## 脚本 15：

```python
my_df.loc["Student1":"Student2", "Grade"]
```

## 输出：

```
Student1 B
Student2 A
Name: Grade, dtype: object
```

让我们看另一个例子。

以下函数返回索引从 Student1 到 Student4 的 Grade 列的值。

## 脚本 16：

```python
my_df.loc["Student1":"Student4", "Grade"]
```

## 输出：

```
Student1 B
Student2 A
Student3 C
Student4 C
Name: Grade, dtype: object
```

你也可以指定一个与索引对应的布尔值列表，以使用 `loc` 方法进行选择。

例如，以下脚本只返回第四条记录，因为传递给 `loc` 函数的列表中，除了第四个索引处的值为真外，其余所有值均为假。

## 脚本 17：

```
my_df.loc[[False, False, False, True, False]]
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| Student4 | Science | 72 | C | Fair |

你也可以在 `loc` 方法内部传递数据框条件。一个条件会返回一个布尔值，该值可用于索引 `loc` 函数，正如你在前面的脚本中已经看到的那样。

在了解 `loc` 函数如何使用条件之前，让我们先看看 Pandas 数据框中一个基本条件的结果。下面的脚本会返回索引名称以及 True 或 False 值，具体取决于 Score 列是否包含大于 80 的值。

## 脚本 18：

```
my_df["Score"]>80
```

你可以在输出中看到布尔值。你可以看到索引 Student1、Student2 和 Student5 包含 True。

## 输出：

```
Student1 True
Student2 True
Student3 False
Student4 False
Student5 True
Name: Score, dtype: bool
```

现在，让我们将条件 “my_df[“Score”]>80” 传递给 `loc` 函数。

## 脚本 19：

```
my_df.loc[my_df["Score"]>80]
```

在输出中，你可以看到索引为 Student1、Student2 和 Student5 的记录。

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| **Student1** | Mathematics | 85 | B | Good |
| **Student2** | History | 98 | A | Excellent |
| **Student5** | Arts | 95 | A | Excellent |

你可以向 `loc` 函数传递多个条件。例如，下面的脚本返回 Score 列包含大于 80 的值，并且 Remarks 列包含字符串 *Excellent* 的行。

# 脚本 20：

```
my_df.loc[(my_df["Score"]>80) & (my_df["Remarks"] == "Excellent")]
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| **Student2** | History | 98 | A | Excellent |
| **Student5** | Arts | 95 | A | Excellent |

最后，你也可以指定要从中获取值的列名，以及一个条件。

例如，下面的脚本返回 Score 和 Grade 列的值，其中 Score 列包含大于 80 的值。

# 脚本 21：

```
my_df.loc[my_df["Score"]>80, ["Score","Grade"]]
```

## 输出：

| | Score | Grade |
|---|---|---|
| **Student1** | 85 | B |
| **Student2** | 98 | A |
| **Student5** | 95 | A |

最后，你可以使用 `loc` 函数为一行中的所有列设置值。例如，以下脚本将索引为 *Student4* 的记录的所有列的值设置为 90。

## 脚本 22：

```
my_df.loc["Student4"] = 90
my_df
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| **Student1** | Mathematics | 85 | B | Good |
| **Student2** | History | 98 | A | Excellent |
| **Student3** | English | 76 | C | Fair |
| **Student4** | 90 | 90 | 90 | 90 |
| **Student5** | Arts | 95 | A | Excellent |

### 3.1.3. 使用 iloc 函数进行索引和切片

你也可以使用 `iloc` 函数通过索引值来选择和切片记录。然而，与 `loc` 函数不同（你可以传递字符串索引和整数索引），你只能向 `iloc` 函数传递整数索引值。

以下脚本为本节创建一个虚拟数据框。

## 脚本 23：

```
import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85, 'Grade': 'B', 'Remarks': 'Good',
    },
    {'Subject':'History', 'Score':98, 'Grade': 'A','Remarks':
    'Excellent'},
    {'Subject':'English', 'Score':76, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Science', 'Score':72, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Arts', 'Score':95, 'Grade': 'A','Remarks': 'Excellent'},
    ]
my_df = pd.DataFrame(scores)
my_df.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 1 | History | 98 | A | Excellent |
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |
| 4 | Arts | 95 | A | Excellent |

让我们筛选索引为 3（第 4 行）的记录。

## 脚本 24：

```
my_df.iloc[3]
```

下面的脚本返回一个 Series。

## 输出：

```
Subject Science
Score    72
Grade    C
Remarks  Fair
Name: 3, dtype: object
```

如果你想将单列的记录选择为数据框，你需要在方括号内指定索引，然后在 `iloc` 函数后面的方括号内再使用方括号，如下所示。

## 脚本 25：

```
my_df.iloc[[3]]
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 3 | Science | 72 | C | Fair |

你可以向 `iloc` 函数传递多个索引来选择多条记录。这里有一个例子：

## 脚本 26：

```
my_df.iloc[[2,3]]
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |

你也可以传递一个索引范围。在这种情况下，将选择从下限到上限减 1 的记录。

例如，下面的脚本返回从索引 2 到索引 3（4 减 1）的记录。

## 脚本 27：

```
my_df.iloc[2:4]
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |

除了指定索引外，你还可以向 `iloc` 方法传递列号（从 0 开始）。

以下脚本返回索引为 2 和 3 的记录的第 0 和第 1 列的值。

## 脚本 28：

```
my_df.iloc[[2,3], [0,1]]
```

## 输出：

| | Subject | Score |
|---|---|---|
| 2 | English | 76 |
| 3 | Science | 72 |

你也可以传递一个索引和列的范围进行选择。下面的脚本选择第 1 和第 2 列，以及第 2 和第 3 行。

## 脚本 29：

```
my_df.iloc[2:4, 0:2]
```

## 输出：

| | Subject | Score |
|---|---|---|
| 2 | English | 76 |
| 3 | Science | 72 |

### 3.2. 使用 drop() 方法删除行和列

除了使用 `loc` 和 `iloc` 函数选择列之外，你还可以使用 `drop()` 方法从数据框中删除不需要的行和列，同时保留其余的行和列。

#### 3.2.1. 删除行

以下脚本创建一个虚拟数据框，你将在本节中使用它。

## 脚本 30：

```
import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85, 'Grade': 'B', 'Remarks': 'Good',
    },
    {'Subject':'History', 'Score':98, 'Grade': 'A','Remarks':
    'Excellent'},
    {'Subject':'English', 'Score':76, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Science', 'Score':72, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Arts', 'Score':95, 'Grade': 'A','Remarks': 'Excellent'},
    ]

my_df = pd.DataFrame(scores)
my_df.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 1 | History | 98 | A | Excellent |
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |
| 4 | Arts | 95 | A | Excellent |

以下脚本删除索引为 1 和 4 的记录。

## 脚本 31：

```
my_df2 = my_df.drop([1,4])
my_df2.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |

从上面的输出中，你可以看到索引不是连续的，因为你已经删除了索引 1 和 4。

你可以使用 `reset_index()` 将数据框索引从 0 开始重置。

让我们在 `my_df2` 数据框上调用 `reset_index()` 方法。这里，`inplace` 参数的值 `True` 指定你希望就地删除记录，而不将结果分配给任何新变量。

## 脚本 32：

```
my_df2.reset_index(inplace=True)
my_df2.head()
```

## 输出：

| index | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | 0 | Mathematics | 85 | B | Good |
| 1 | 2 | English | 76 | C | Fair |
| 2 | 3 | Science | 72 | C | Fair |

上面的输出显示索引已被重置。此外，你可以看到添加了一个名为 *index* 的新列，其中包含原始索引。如果你只想重置新索引而不创建名为 *index* 的新列，你可以通过向 `reset_index` 方法的 `drop` 参数传递 `True` 作为值来实现。

让我们再次删除一些行，并使用 `reset_index()` 方法通过向 `drop` 属性传递 `True` 作为值来重置索引。请参阅以下两个脚本：

## 脚本 33：

```python
my_df2 = my_df.drop([1,4])
my_df2.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |

## 脚本 34：

```python
my_df2.reset_index(inplace=True, drop = True)
my_df2.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 1 | English | 76 | C | Fair |
| 2 | Science | 72 | C | Fair |

默认情况下，`drop` 方法不会就地删除行。相反，你必须将 `drop()` 方法的结果赋值给另一个变量，该变量包含删除后的记录。

例如，如果你使用以下脚本删除索引为 1、3 和 4 的记录，然后打印数据框头部，你会看到这些行并未从原始数据框中移除。

## 脚本 35：

```python
my_df.drop([1,3,4])
my_df.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 1 | History | 98 | A | Excellent |
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |
| 4 | Arts | 95 | A | Excellent |

如果你想就地删除行，需要将 `inplace` 属性的值设置为 `True`，如下所示：

## 脚本 36：

```python
my_df.drop([1,3,4], inplace = True)
my_df.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 2 | English | 76 | C | Fair |

### 3.2.1. 删除列

你也可以使用 `drop()` 方法删除列。

以下脚本为本节创建一个示例数据框。

## 脚本 37：

```python
import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85, 'Grade': 'B', 'Remarks': 'Good',
    },
    {'Subject':'History', 'Score':98, 'Grade': 'A','Remarks':
    'Excellent'},
    {'Subject':'English', 'Score':76, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Science', 'Score':72, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Arts', 'Score':95, 'Grade': 'A','Remarks': 'Excellent'},
    ]

my_df = pd.DataFrame(scores)
my_df.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 1 | History | 98 | A | Excellent |
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |
| 4 | Arts | 95 | A | Excellent |

要通过 `drop()` 方法删除列，你需要将列名列表传递给 `drop()` 方法，并将 `axis` 参数的值设置为 1。

以下脚本从我们的示例数据框中删除 `Subject` 和 `Grade` 列。

## 脚本 38：

```python
my_df2 = my_df.drop(["Subject", "Grade"], axis = 1)
my_df2.head()
```

## 输出：

| | Score | Remarks |
|---|---|---|
| 0 | 85 | Good |
| 1 | 98 | Excellent |
| 2 | 76 | Fair |
| 3 | 72 | Fair |
| 4 | 95 | Excellent |

你也可以使用 `inplace = True` 参数值就地从数据框中删除列，如下所示：

## 脚本 39：

```python
my_df.drop(["Subject", "Grade"], axis = 1, inplace = True)
my_df.head()
```

## 输出：

| | Score | Remarks |
|---|---|---|
| 0 | 85 | Good |
| 1 | 98 | Excellent |
| 2 | 76 | Fair |
| 3 | 72 | Fair |
| 4 | 95 | Excellent |

## 3.3. 使用 Filter 方法筛选行和列

`drop()` 方法删除不需要的记录，而 `filter()` 方法执行相反的任务。它从 Pandas 数据框的一组记录中保留所需的记录。

### 3.3.1. 筛选行

运行以下脚本为本节创建一个示例数据框。

## 脚本 40：

```python
import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85, 'Grade': 'B', 'Remarks': 'Good',
    },
    {'Subject':'History', 'Score':98, 'Grade': 'A','Remarks':
    'Excellent'},
    {'Subject':'English', 'Score':76, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Science', 'Score':72, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Arts', 'Score':95, 'Grade': 'A','Remarks': 'Excellent'},
    ]

my_df = pd.DataFrame(scores)
my_df.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 1 | History | 98 | A | Excellent |
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |
| 4 | Arts | 95 | A | Excellent |

要使用 `filter()` 方法筛选行，你需要将要筛选的行索引列表传递给 Pandas 数据框的 `filter()` 方法。同时，你需要将 `axis` 属性的值设置为 0。下面是一个例子。以下脚本从 Pandas 数据框中筛选索引为 1、3 和 4 的行。

## 脚本 41：

```python
my_df2 = my_df.filter([1,3,4], axis = 0)
my_df2.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 1 | History | 98 | A | Excellent |
| 3 | Science | 72 | C | Fair |
| 4 | Arts | 95 | A | Excellent |

你也可以在筛选数据后使用 `reset_index()` 方法重置索引，如下所示：

## 脚本 42：

```python
my_df2 = my_df2.reset_index(drop=True)
my_df2.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | History | 98 | A | Excellent |
| 1 | Science | 72 | C | Fair |
| 2 | Arts | 95 | A | Excellent |

### 3.3.2. 筛选列

本节的示例数据框使用以下脚本创建：

## 脚本 43：

```python
import pandas as pd

scores = [
    {'Subject':'Mathematics', 'Score':85, 'Grade': 'B', 'Remarks': 'Good',
    },
    {'Subject':'History', 'Score':98, 'Grade': 'A','Remarks':
    'Excellent'},
    {'Subject':'English', 'Score':76, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Science', 'Score':72, 'Grade': 'C','Remarks': 'Fair'},
    {'Subject':'Arts', 'Score':95, 'Grade': 'A','Remarks': 'Excellent'},
    ]

my_df = pd.DataFrame(scores)
my_df.head()
```

## 输出：

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 1 | History | 98 | A | Excellent |
| 2 | English | 76 | C | Fair |
| 3 | Science | 72 | C | Fair |
| 4 | Arts | 95 | A | Excellent |

要使用 `filter()` 方法筛选列，你需要将列名列表传递给 filter 方法。此外，你需要将 `axis` 属性的值设置为 1。

以下脚本从你的示例数据框中筛选 `Score` 和 `Grade` 列。

## 脚本 44：

```python
my_df2 = my_df.filter(["Score","Grade"], axis = 1)
my_df2.head()
```

## 输出：

| | Score | Grade |
|---|---|---|
| 0 | 85 | B |
| 1 | 98 | A |
| 2 | 76 | C |
| 3 | 72 | C |
| 4 | 95 | A |

## 3.4. 数据框排序

你也可以根据特定列中的值对 Pandas 数据框中的记录进行排序。让我们看看如何做到这一点。

在本节中，你将使用泰坦尼克号数据集，你可以使用以下脚本通过 Seaborn 库导入它：

## 脚本 45：

```python
import matplotlib.pyplot as plt
import seaborn as sns

# sets the default style for plotting
sns.set_style("darkgrid")

titanic_data = sns.load_dataset('titanic')
titanic_data.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 3 | male | 22.0 | 1 | 0 | 7.2500 | S | Third | man | True | NaN | Southampton | no | False |
| 1 | 1 | female | 38.0 | 1 | 0 | 71.2833 | C | First | woman | False | C | Cherbourg | yes | False |
| 1 | 3 | female | 26.0 | 0 | 0 | 7.9250 | S | Third | woman | False | NaN | Southampton | yes | True |
| 1 | 1 | female | 35.0 | 1 | 0 | 53.1000 | S | First | woman | False | C | Southampton | yes | False |
| 0 | 3 | male | 35.0 | 0 | 0 | 8.0500 | S | Third | man | True | NaN | Southampton | no | True |

要对 Pandas 数据框进行排序，你可以使用 Pandas 数据框的 **sort_values()** 函数。用于排序的列列表需要传递给 **sort_values()** 方法的 **by** 属性。

以下脚本按乘客年龄升序对泰坦尼克号数据集进行排序。

## 脚本 46：

```
age_sorted_data = titanic_data.sort_values(by=['age'])
age_sorted_data.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 803 | 1 | 3 | male | 0.42 | 0 | 1 | 8.5167 | C | Third | child | False | NaN | Cherbourg | yes | False |
| 755 | 1 | 2 | male | 0.67 | 1 | 1 | 14.5000 | S | Second | child | False | NaN | Southampton | yes | False |
| 644 | 1 | 3 | female | 0.75 | 2 | 1 | 19.2583 | C | Third | child | False | NaN | Cherbourg | yes | False |
| 469 | 1 | 3 | female | 0.75 | 2 | 1 | 19.2583 | C | Third | child | False | NaN | Cherbourg | yes | False |
| 78 | 1 | 2 | male | 0.83 | 0 | 2 | 29.0000 | S | Second | child | False | NaN | Southampton | yes | False |

要按降序排序，你需要将 **ascending** 属性的值设置为 **False**，并传递给 **sort_values()** 函数。

以下脚本按年龄降序对数据集进行排序。

## 脚本 47：

```
age_sorted_data = titanic_data.sort_values(by=['age'], ascending = False)
age_sorted_data.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 630 | 1 | 1 | male | 80.0 | 0 | 0 | 30.0000 | S | First | man | True | A | Southampton | yes | True |
| 851 | 0 | 3 | male | 74.0 | 0 | 0 | 7.7750 | S | Third | man | True | NaN | Southampton | no | True |
| 493 | 0 | 1 | male | 71.0 | 0 | 0 | 49.5042 | C | First | man | True | NaN | Cherbourg | no | True |
| 96 | 0 | 1 | male | 71.0 | 0 | 0 | 34.6542 | C | First | man | True | A | Cherbourg | no | True |
| 116 | 0 | 3 | male | 70.5 | 0 | 0 | 7.7500 | Q | Third | man | True | NaN | Queenstown | no | True |

你也可以将多个列传递给 **sort_values()** 函数的 **by** 属性。在这种情况下，数据集将首先按第一列排序，如果两条或多条记录的值相等，则按第二列排序，依此类推。

以下脚本首先按年龄降序排序，然后按票价降序排序。

## 脚本 48：

```
age_sorted_data = titanic_data.sort_values(by=['age','fare'], ascending = False)
age_sorted_data.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 630 | 1 | 1 | male | 80.0 | 0 | 0 | 30.0000 | S | First | man | True | A | Southampton | yes | True |
| 851 | 0 | 3 | male | 74.0 | 0 | 0 | 7.7750 | S | Third | man | True | NaN | Southampton | no | True |
| 493 | 0 | 1 | male | 71.0 | 0 | 0 | 49.5042 | C | First | man | True | NaN | Cherbourg | no | True |
| 96 | 0 | 1 | male | 71.0 | 0 | 0 | 34.6542 | C | First | man | True | A | Cherbourg | no | True |
| 116 | 0 | 3 | male | 70.5 | 0 | 0 | 7.7500 | Q | Third | man | True | NaN | Queenstown | no | True |

## 3.5. Pandas 唯一值与计数函数

在本节中，你将学习如何从 Pandas 数据框的某一列中获取唯一值列表、所有唯一值的数量以及每个唯一值的记录数。

你将再次使用泰坦尼克号数据集，可以通过以下脚本下载。

## 脚本 49：

```
import matplotlib.pyplot as plt
import seaborn as sns

# sets the default style for plotting
sns.set_style("darkgrid")

titanic_data = sns.load_dataset('titanic')
titanic_data.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 3 | male | 22.0 | 1 | 0 | 7.2500 | S | Third | man | True | NaN | Southampton | no | False |
| 1 | 1 | female | 38.0 | 1 | 0 | 71.2833 | C | First | woman | False | C | Cherbourg | yes | False |
| 2 | 3 | female | 26.0 | 0 | 0 | 7.9250 | S | Third | woman | False | NaN | Southampton | yes | True |
| 3 | 1 | female | 35.0 | 1 | 0 | 53.1000 | S | First | woman | False | C | Southampton | yes | False |
| 4 | 3 | male | 35.0 | 0 | 0 | 8.0500 | S | Third | man | True | NaN | Southampton | no | True |

要查找某一列中所有唯一值的数量，可以使用 `unique()` 函数。下面的脚本返回泰坦尼克号数据集中 `class` 列的所有唯一值。

## 脚本 50：

```
titanic_data["class"].unique()
```

## 输出：

```
['Third', 'First', 'Second']
Categories (3, object): ['Third', 'First', 'Second']
```

要获取唯一值的数量，可以使用 `nunique()` 方法，如下所示。

## 脚本 51：

```
titanic_data["class"].nunique()
```

## 输出：

3

要获取数据集中所有列的非空值数量，可以在 Pandas 数据框上调用 `count()` 方法。以下脚本打印泰坦尼克号数据集中所有列的非空值总数。

## 脚本 52：

```
titanic_data.count()
```

## 输出：

```
survived    891
pclass      891
sex         891
age         714
sibsp       891
parch       891
fare        891
embarked    889
class       891
who         891
adult_male  891
deck        203
embark_town 889
alive       891
alone       891
dtype: int64
```

最后，如果你想查找数据框某一列中所有唯一值的记录数，可以使用 `value_counts()` 函数。

以下脚本返回 `class` 列中所有唯一值的记录计数。

## 脚本 53：

```
titanic_data["class"].value_counts()
```

## 输出：

```
Third   491
First   216
Second  184
Name: class, dtype: int64
```

## 延伸阅读 – Pandas 数据框操作

查看[官方文档](https://bit.ly/3kguKgb)以了解更多关于 Pandas 数据框操作函数的信息。

## 动手实践 – 练习

现在，轮到你了。按照**以下练习**中的说明操作，以检验你对本章所学的 Pandas 数据框操作技术的理解。这些问题的答案在本书末尾给出。

## 练习 3.1

**问题 1：**

哪个函数用于按列值对 Pandas 数据框进行排序？

- A. sort_dataframe()
- B. sort_rows()
- C. sort_values()
- D. sort_records()

**问题 2：**

要从 Pandas 数据框中筛选列，你需要将列名列表传递给以下哪个方法：

- A. filter()
- B. filter_columns()
- C. apply_filter()
- D. 以上都不是

**问题 3：**

要从名为 `my_df` 的 Pandas 数据框中删除第二行和第四行，你可以使用以下脚本：

- A. my_df.drop([2,4])
- B. my_df.drop([1,3])
- C. my_df.delete([2,4])
- D. my_df.delete([1,3])

## 练习 3.2

从泰坦尼克号数据集中，筛选出票价大于 20 且乘客独自旅行的所有记录。你可以使用以下 Seaborn 命令访问泰坦尼克号数据集：

```
import seaborn as sns

titanic_data = sns.load_dataset('titanic')
```

# 4

## 使用 Pandas 进行数据分组、聚合与合并

通常，你需要根据特定的列值对数据进行分组。以你在前面章节中看到的泰坦尼克号数据集为例。如果你想找出男性和女性乘客支付的最高票价是多少？或者，你想找出哪个登船城镇的乘客年龄最大？在这种情况下，你需要根据列值创建记录组。然后，你可以在该组内查找最大值、最小值、平均值或其他信息。

此外，如果你的数据集分布在多个文件中，你可能需要合并或连接数据框。最后，你可能需要更改数据框的方向并对某些列进行离散化。

在本章中，你将看到所有这些问题的答案。你将学习如何对数据框进行分组、连接和合并。你还将看到如何更改数据框的方向。本章最后简要介绍了使用 Pandas 数据框进行分箱和离散化。

## 4.1. 使用 GroupBy 对数据进行分组

本节将使用泰坦尼克号数据集来演示各种 GroupBy 功能。请使用以下脚本导入泰坦尼克号数据集：

# 脚本 1：

```python
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

# sets the default style for plotting
sns.set_style("darkgrid")

titanic_data = sns.load_dataset('titanic')
titanic_data.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | class | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 3 | male | 22.0 | 1 | 0 | 7.2500 | S | Third | man | True | NaN | Southampton | no | False |
| 1 | 1 | female | 38.0 | 1 | 0 | 71.2833 | C | First | woman | False | C | Cherbourg | yes | False |
| 1 | 3 | female | 26.0 | 0 | 0 | 7.9250 | S | Third | woman | False | NaN | Southampton | yes | True |
| 1 | 1 | female | 35.0 | 1 | 0 | 53.1000 | S | First | woman | False | C | Southampton | yes | False |
| 0 | 3 | male | 35.0 | 0 | 0 | 8.0500 | S | Third | man | True | NaN | Southampton | no | True |

要按列值对数据进行分组，可以使用 Pandas 数据框的 `groupby()` 函数。你需要将列名作为参数值传递给 `groupby()` 函数。

下面的脚本按 `class` 列对泰坦尼克号数据集中的数据进行分组。接着，脚本还打印了 `groupby()` 函数返回的对象类型。

## 脚本 2：

```python
titanic_gbclass = titanic_data.groupby("class")
type(titanic_gbclass)
```

## 输出：

```
pandas.core.groupby.generic.DataFrameGroupBy
```

上述输出表明 `groupby()` 函数返回的是 `DataFrameGroupBy` 对象。你可以使用该对象的各种属性和函数来获取关于不同分组的各种信息。

例如，要查看分组的数量，可以使用 `ngroups` 属性，它返回分组的数量（唯一值）。由于 `class` 列的分组数量是 3，因此在脚本的输出中你会看到打印出 3。

## 脚本 3：

```python
titanic_gbclass.ngroups
```

## 输出：

```
3
```

你可以使用 `size()` 函数来获取每个分组中的记录数。这与你在上一章看到的 `value_counts()` 函数类似。

## 脚本 4：

```python
titanic_gbclass.size()
```

## 输出：

```
class
First  216
Second  184
Third  491
dtype: int64
```

最后，你还可以获取特定分组中记录的行索引。下面的脚本返回 `class` 列包含 "First" 的行的行索引。

## 脚本 5：

```python
titanic_gbclass.groups["First"]
```

## 输出：

```
Int64Index([1, 3, 6, 11, 23, 27, 30, 31, 34, 35,
           ...
           853, 856, 857, 862, 867, 871, 872, 879, 887, 889],
          dtype='int64', length=216)
```

你还可以使用 `first()` 和 `last()` 函数分别获取每个分组的第一条或最后一条记录。

例如，以下脚本返回 `class` 列中每个分组的最后一条记录。

## 脚本 6：

```python
titanic_gbclass.last()
```

## 输出：

| class | survived | pclass | sex | age | sibsp | parch | fare | embarked | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| First | 1 | 1 | male | 26.0 | 0 | 0 | 30.00 | C | man | True | C | Cherbourg | yes | True |
| Second | 0 | 2 | male | 27.0 | 0 | 0 | 13.00 | S | man | True | E | Southampton | no | True |
| Third | 0 | 3 | male | 32.0 | 0 | 0 | 7.75 | Q | man | True | E | Queenstown | no | True |

你还可以使用 `get_group()` 函数获取包含属于特定子分组记录的数据框。以下脚本返回 `class` 列中名为 "Second" 的分组的所有记录。

## 脚本 7：

```python
titanic_second_class = titanic_gbclass.get_group("Second")
titanic_second_class.head()
```

## 输出：

| survived | pclass | sex | age | sibsp | parch | fare | embarked | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9 | 1 | 2 | female | 14.0 | 1 | 0 | 30.0708 | C | child | False | NaN | Cherbourg | yes | False |
| 15 | 1 | 2 | female | 55.0 | 0 | 0 | 16.0000 | S | woman | False | NaN | Southampton | yes | True |
| 17 | 1 | 2 | male | NaN | 0 | 0 | 13.0000 | S | man | True | NaN | Southampton | yes | True |
| 20 | 0 | 2 | male | 35.0 | 0 | 0 | 26.0000 | S | man | True | NaN | Southampton | no | True |
| 21 | 1 | 2 | male | 34.0 | 0 | 0 | 13.0000 | S | man | True | D | Southampton | yes | True |

`DataFrameByGroup` 对象也可用于执行聚合函数。例如，你可以使用 `max()` 函数获取 `class` 列中所有分组的最大年龄，如下所示。

## 脚本 8：

```python
titanic_gbclass.age.max()
```

## 输出：

```
class
First    80.0
Second   70.0
Third    74.0
Name: age, dtype: float64
```

类似地，你也可以通过将函数列表传递给 `agg()` 方法来获取基于各种聚合函数的信息。

例如，以下脚本返回 `class` 列中不同分组的年龄值的最大值、最小值、中位数、平均值和计数。

## 脚本 9：

```python
titanic_gbclass.fare.agg(['max', 'min', 'count', 'median', 'mean'])
```

## 输出：

| class | max | min | count | median | mean |
|---|---|---|---|---|---|
| First | 512.3292 | 0.0 | 216 | 60.2875 | 84.154687 |
| Second | 73.5000 | 0.0 | 184 | 14.2500 | 20.662183 |
| Third | 69.5500 | 0.0 | 491 | 8.0500 | 13.675550 |

## 4.2. 连接与合并数据

### 4.2.1. 连接数据

与之前一样，本节也将使用泰坦尼克号数据集。运行以下脚本导入泰坦尼克号数据集。

## 脚本 10：

```python
import matplotlib.pyplot as plt
import seaborn as sns

titanic_data = sns.load_dataset('titanic')
```

### 连接行

通常，你需要水平或垂直地连接或合并多个 Pandas 数据框。因此，让我们首先看看如何垂直或按行顺序连接或合并 Pandas 数据框。

使用泰坦尼克号数据，我们将创建两个 Pandas 数据框。第一个数据框包含乘客等级为 *First* 的行，而第二个数据框包含乘客等级为 *Second* 的行。

## 脚本 11：

```python
titanic_pclass1_data = titanic_data[titanic_data["class"] == "First"]
print(titanic_pclass1_data.shape)

titanic_pclass2_data = titanic_data[titanic_data["class"] == "Second"]
print(titanic_pclass2_data.shape)
```

## 输出：

```
(216, 15)
(184, 15)
```

输出显示两个新创建的数据框都有 15 列。需要指出的是，在垂直连接数据时，两个数据框应具有相同数量的列。

有两种水平连接数据集的方法。你可以通过第一个数据框调用 **append()** 方法，并将第二个数据框作为参数传递给 **append()** 方法。请看以下脚本：

## 脚本 12：

```python
final_data = titanic_pclass1_data.append(titanic_pclass2_data,
ignore_index=True)
print(final_data.shape)
```

输出现在显示总行数为 400，这是我们连接的两个数据框行数的总和。

## 输出：

```
(400, 15)
```

连接两个数据框的另一种方法是将两个数据框作为参数传递给 Pandas 模块的 **concat()** 方法。以下脚本展示了如何操作。

## 脚本 13：

```python
final_data = pd.concat([titanic_pclass1_data, titanic_pclass2_data])
print(final_data.shape)
```

## 输出：

```
(400, 15)
```

### 连接列

要水平连接数据框，请确保数据框具有相同数量的行。你也可以使用 **concat()** 方法水平连接数据框。但是，你需要将 1 作为 **axis** 属性的值传递。此外，要重置数据集索引，你需要将 True 作为 **ignore_index** 属性的值传递。

## 4.2.2. 合并数据

你可以基于两个数据框任意列之间的共同值来合并多个数据框。

让我们创建两个数据框：scores1 和 scores2。

```python
import pandas as pd

scores1 = [
    {'Subject':'Mathematics', 'Score':85, 'Grade': 'B', 'Remarks': 'Good'},
    {'Subject':'History', 'Score':98, 'Grade': 'A', 'Remarks': 'Excellent'},
    {'Subject':'English', 'Score':76, 'Grade': 'C', 'Remarks': 'Fair'},
    {'Subject':'Chemistry', 'Score':72, 'Grade': 'C', 'Remarks': 'Fair'},
]

scores2 = [
    {'Subject':'Arts', 'Score':70, 'Grade': 'C', 'Remarks': 'Fair'},
    {'Subject':'Physics', 'Score':75, 'Grade': 'C', 'Remarks': 'Fair'},
    {'Subject':'English', 'Score':92, 'Grade': 'A', 'Remarks': 'Excellent'},
    {'Subject':'Chemistry', 'Score':91, 'Grade': 'A', 'Remarks': 'Excellent'},
]

scores1_df = pd.DataFrame(scores1)
scores2_df = pd.DataFrame(scores2)
```

以下脚本打印 scores1 数据框的头部。

```python
scores1_df.head()
```

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good |
| 1 | History | 98 | A | Excellent |
| 2 | English | 76 | C | Fair |
| 3 | Chemistry | 72 | C | Fair |

```python
scores2_df.head()
```

以下脚本打印 scores2 数据框的头部。

| | Subject | Score | Grade | Remarks |
|---|---|---|---|---|
| 0 | Arts | 70 | C | Fair |
| 1 | Physics | 75 | C | Fair |
| 2 | English | 92 | A | Excellent |
| 3 | Chemistry | 91 | A | Excellent |

你可以看到，两个数据框 scores1 和 scores2 具有相同的列。你可以在任何列上合并或连接两个数据框。在本节中，你将基于 Subject 列合并两个数据框。

Pandas 中的 `merge()` 函数可用于基于两个数据框列之间的共同值来合并两个数据框。`merge()` 类似于 SQL 的 JOIN 操作。

### 使用内连接合并

下面的脚本使用 INNER JOIN 策略合并 scores1 和 scores2 数据框。

要合并两个数据框，你需要在希望位于连接操作左侧的数据框上调用 `merge()` 函数。要合并到右侧的数据框作为第一个参数传递。接下来，你希望应用合并操作的列名传递给 `on` 属性。最后，合并策略传递给 `how` 属性，如下脚本所示。

使用 INNER JOIN，仅返回两个数据框中在用于合并数据框的列上具有共同值的记录。

例如，在 scores1 和 scores2 数据框中，English 和 Chemistry 是两个在两个数据框的 Subject 列中都存在的科目。

因此，在下面脚本的输出中，你可以看到合并后的数据框仅包含这两条记录。由于 Score、Grade 和 Remarks 这些列名在两个数据框中是相似的，左侧数据集（在下面的脚本中是 scores1）的列名被附加了“_x”。而右侧数据框的列名被附加了“_y”。

如果合并操作中的两个数据框包含不同的列名，你将在合并后的数据框中看到原始列名。

```python
join_inner_df = scores1_df.merge(scores2_df, on='Subject', how='inner')
join_inner_df.head()
```

| | Subject | Score_x | Grade_x | Remarks_x | Score_y | Grade_y | Remarks_y |
|---|---|---|---|---|---|---|---|
| 0 | English | 76 | C | Fair | 92 | A | Excellent |
| 1 | Chemistry | 72 | C | Fair | 91 | A | Excellent |

### 使用左连接合并

当你使用 LEFT join 合并两个 Pandas 数据框时，会返回 `merge()` 函数左侧数据框的所有记录，而对于右侧数据框，仅返回在合并列上找到共同值的记录。

```python
join_inner_df = scores1_df.merge(scores2_df, on='Subject', how='left')
join_inner_df.head()
```

在下面的输出中，你可以看到左侧数据框中 Mathematics 和 History 科目的记录。但由于这些记录在右侧数据框中不存在，你会看到 Score_y、Grade_y 和 Remarks_y 列的值为空。只有那些在两个数据框的 Subject 列中具有共同值的记录才会在右侧数据框中显示。

| | Subject | Score_x | Grade_x | Remarks_x | Score_y | Grade_y | Remarks_y |
|---|---|---|---|---|---|---|---|
| 0 | Mathematics | 85 | B | Good | NaN | NaN | NaN |
| 1 | History | 98 | A | Excellent | NaN | NaN | NaN |
| 2 | English | 76 | C | Fair | 92.0 | A | Excellent |
| 3 | Chemistry | 72 | C | Fair | 91.0 | A | Excellent |

### 使用右连接合并

在右连接合并中，输出包含右侧数据框的所有记录，而仅返回左侧数据框中在合并列上具有共同值的记录。

这是一个例子：

```python
join_inner_df = scores1_df.merge(scores2_df, on='Subject', how='right')
join_inner_df.head()
```

| | Subject | Score_x | Grade_x | Remarks_x | Score_y | Grade_y | Remarks_y |
|---|---|---|---|---|---|---|---|
| 0 | Arts | NaN | NaN | NaN | 70 | C | Fair |
| 1 | Physics | NaN | NaN | NaN | 75 | C | Fair |
| 2 | English | 76.0 | C | Fair | 92 | A | Excellent |
| 3 | Chemistry | 72.0 | C | Fair | 91 | A | Excellent |

### 使用外连接合并

使用外连接，会返回左右两个数据框的所有记录。这是一个例子：

```python
join_inner_df = scores1_df.merge(scores2_df, on='Subject', how='outer')
join_inner_df.head()
```

| | Subject | Score_x | Grade_x | Remarks_x | Score_y | Grade_y | Remarks_y |
|---|---|---|---|---|---|---|---|
| 0 | Mathematics | 85.0 | B | Good | NaN | NaN | NaN |
| 1 | History | 98.0 | A | Excellent | NaN | NaN | NaN |
| 2 | English | 76.0 | C | Fair | 92.0 | A | Excellent |
| 3 | Chemistry | 72.0 | C | Fair | 91.0 | A | Excellent |
| 4 | Arts | NaN | NaN | NaN | 70.0 | C | Fair |

## 4.3. 删除重复项

你的数据集通常会包含重复值，并且你经常需要删除这些重复值。在本节中，你将看到如何从 Pandas 数据框中删除重复值。

以下脚本为本节创建了一个虚拟数据框。

```python
import pandas as pd

scores = [['Mathematics', 85, 'Science'],
          ['English', 91, 'Arts'],
          ['History', 95, 'Chemistry'],
          ['History', 95, 'Chemistry'],
          ['English', 95, 'Chemistry'],
          ]

my_df = pd.DataFrame(scores, columns = ['Subject', 'Score', 'Subject'])
my_df.head()
```

| | Subject | Score | Subject |
|---|---|---|---|
| 0 | Mathematics | 85 | Science |
| 1 | English | 91 | Arts |
| 2 | History | 95 | Chemistry |
| 3 | History | 95 | Chemistry |
| 4 | English | 95 | Chemistry |

从上面的输出中，你可以看到我们的数据集中有一些重复的行（索引 2,3），以及重复的列（Subject）。

### 4.3.1. 删除重复行

要删除重复行，你可以调用 `drop_duplicates()` 方法，该方法保留第一个实例并删除所有重复行。

这是一个例子，它从我们的虚拟数据框中删除了索引为 3 的行，该行是索引为 2 的行的重复项。

```python
result = my_df.drop_duplicates()
result.head()
```

| | Subject | Score | Subject |
|---|---|---|---|
| 0 | Mathematics | 85 | Science |
| 1 | English | 91 | Arts |
| 2 | History | 95 | Chemistry |
| 4 | English | 95 | Chemistry |

如果你想保留最后一个实例并删除其余的重复项，你需要将字符串“last”作为 `drop_duplicates()` 方法的 `keep` 属性的值传递。

这是一个例子：

## 脚本 24：

```python
result = my_df.drop_duplicates(keep='last')
result.head()
```

## 输出：

| | Subject | Score | Subject |
|---|---|---|---|
| 0 | Mathematics | 85 | Science |
| 1 | English | 91 | Arts |
| 3 | History | 95 | Chemistry |
| 4 | English | 95 | Chemistry |

最后，如果你想从 Pandas 数据框中移除所有重复行而不保留任何实例，你可以将布尔值 `False` 作为 `keep` 属性的值传递，如下例所示。

## 脚本 25：

```python
result = my_df.drop_duplicates(keep=False)
result.head()
```

## 输出：

| | Subject | Score | Subject |
|---|---|---|---|
| 0 | Mathematics | 85 | Science |
| 1 | English | 91 | Arts |
| 4 | English | 95 | Chemistry |

默认情况下，`drop_duplicates()` 方法仅移除所有列都包含重复值的重复行。如果你想根据列子集中的重复值来移除行，你需要将列列表传递给 `subset` 属性。

例如，下面的脚本移除了 `Score` 列中包含重复值的所有行。

## 脚本 26：

```python
result = my_df.drop_duplicates(subset=['Score'])
result.head()
```

## 输出：

| | Subject | Score | Subject |
|---|---|---|---|
| 0 | Mathematics | 85 | Science |
| 1 | English | 91 | Arts |
| 2 | History | 95 | Chemistry |

### 4.3.2. 移除重复列

在 Pandas 中移除重复列主要有两种方法。你可以移除两个具有重复名称的列，或者你可以移除两个在所有行中都包含重复值的列。

让我们创建一个虚拟数据集，该数据集包含重复的列名以及不同列在所有行中的重复值。

## 脚本 27：

```python
import pandas as pd

scores = [['Mathematics', 85, 'Science', 85],
          ['English', 91, 'Arts', 91],
          ['History', 95, 'Chemistry', 95],
          ['History', 95, 'Chemistry', 95],
          ['English', 95, 'Chemistry', 95],
          ]

my_df = pd.DataFrame(scores, columns = ['Subject', 'Score', 'Subject', 'Percentage'])
my_df.head()
```

## 输出：

| | Subject | Score | Subject | Percentage |
|---|---|---|---|---|
| 0 | Mathematics | 85 | Science | 85 |
| 1 | English | 91 | Arts | 91 |
| 2 | History | 95 | Chemistry | 95 |
| 3 | History | 95 | Chemistry | 95 |
| 4 | English | 95 | Chemistry | 95 |

你可以看到，上面的数据框包含两个名为 *Subject* 的列。此外，`Score` 和 `Percentage` 列在所有行中都有重复的值。

让我们首先移除具有重复名称的列。以下是使用 `duplicated()` 方法执行此操作的方法。

## 脚本 28：

```python
result = my_df.loc[:,~my_df.columns.duplicated()]
result.head()
```

## 输出：

| | Subject | Score | Percentage |
|---|---|---|---|
| 0 | Mathematics | 85 | 85 |
| 1 | English | 91 | 91 |
| 2 | History | 95 | 95 |
| 3 | History | 95 | 95 |
| 4 | English | 95 | 95 |

要移除具有相同值的列，你可以使用 "T" 属性将列转换为行，然后在转置后的数据框上调用 `drop_duplicates()`。最后，你可以再次转置结果数据框，这将移除重复的列。以下是一个示例脚本，展示如何操作。

## 脚本 29：

```python
result = my_df.T.drop_duplicates().T
result.head()
```

## 输出：

| | Subject | Score | Subject |
|---|---|---|---|
| 0 | Mathematics | 85 | Science |
| 1 | English | 91 | Arts |
| 2 | History | 95 | Chemistry |
| 3 | History | 95 | Chemistry |
| 4 | English | 95 | Chemistry |

### 4.4. 透视表和交叉表

你可以使用特定的列或行来透视 Pandas 数据框。通过透视，你可以将列中的值设置为索引值，以及列标题。

以下脚本从 seaborn 库中导入 *Flights* 数据集。

## 脚本 30：

```python
import matplotlib.pyplot as plt
import seaborn as sns

flights_data = sns.load_dataset('flights')

flights_data.head()
```

## 输出：

| year | month | passengers |
|---|---|---|
| 1949 | Jan | 112 |
| 1949 | Feb | 118 |
| 1949 | Mar | 132 |
| 1949 | Apr | 129 |
| 1949 | May | 121 |

你将对上面的数据框进行透视。要透视数据框，你可以使用 `pivot_table()` 函数。

例如，以下脚本中的 `pivot_table()` 函数返回一个数据框，其中行代表月份，列代表从 1949 年到 1960 年的年份，每个单元格包含特定年份特定月份的乘客数量。

## 脚本 31：

```python
flights_data_pivot = flights_data.pivot_table(index='month',
    columns='year', values='passengers')
flights_data_pivot.head()
```

## 输出：

| year | 1949 | 1950 | 1951 | 1952 | 1953 | 1954 | 1955 | 1956 | 1957 | 1958 | 1959 | 1960 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| month | | | | | | | | | | | | |
| Jan | 112 | 115 | 145 | 171 | 196 | 204 | 242 | 284 | 315 | 340 | 360 | 417 |
| Feb | 118 | 126 | 150 | 180 | 196 | 188 | 233 | 277 | 301 | 318 | 342 | 391 |
| Mar | 132 | 141 | 178 | 193 | 236 | 235 | 267 | 317 | 356 | 362 | 406 | 419 |
| Apr | 129 | 135 | 163 | 181 | 235 | 227 | 269 | 313 | 348 | 348 | 396 | 461 |
| May | 121 | 125 | 172 | 183 | 229 | 234 | 270 | 318 | 355 | 363 | 420 | 472 |

`crosstab()` 函数用于绘制两列之间的交叉制表。让我们从 Seaborn 库中导入 Titanic 数据集，并绘制乘客等级和年龄列之间的交叉制表矩阵。

查看以下两个脚本，了解如何操作：

## 脚本 32：

```python
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

# sets the default style for plotting
sns.set_style("darkgrid")

titanic_data = sns.load_dataset('titanic')
```

## 脚本 33：

```python
pd.crosstab(titanic_data["class"], titanic_data["age"], margins=True)
```

## 输出：

| class | age | 0.42 | 0.67 | 0.75 | 0.83 | 0.92 | 1.0 | 2.0 | 3.0 | 4.0 | 5.0 | ... | 63.0 | 64.0 | 65.0 | 66.0 | 70.0 | 70.5 | 71.0 | 74.0 | 80.0 | All |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| First | | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | ... | 1 | 2 | 2 | 0 | 1 | 0 | 2 | 0 | 1 | 186 |
| Second | | 0 | 1 | 0 | 2 | 0 | 2 | 2 | 3 | 2 | 1 | ... | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 173 |
| Third | | 1 | 0 | 2 | 0 | 0 | 5 | 7 | 3 | 7 | 3 | ... | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 355 |
| All | | 1 | 1 | 2 | 2 | 1 | 7 | 10 | 6 | 10 | 4 | ... | 2 | 2 | 3 | 1 | 2 | 1 | 2 | 1 | 1 | 714 |

4 行 × 89 列

### 4.5. 离散化和分箱

离散化或分箱是指使用数值数据创建类别或箱。例如，根据年龄，你可能希望为 Titanic 数据集中的乘客分配诸如幼儿、青年、成人和老年等类别。你可以使用分箱来完成此操作。

让我们看一个例子。以下脚本导入 Titanic 数据集。

## 脚本 34：

```python
import matplotlib.pyplot as plt
import seaborn as sns

titanic_data = sns.load_dataset('titanic')
```

你可以使用 Pandas 数据框中的 `cut` 方法来执行分箱。首先，将列名传递给 "x" 属性。接下来，将包含箱值范围的列表传递给 "bins" 属性，同时将箱或类别名称传递给 "labels" 参数。

以下脚本将类别 *toddler* 分配给年龄在 0-5 岁之间的乘客，*young* 分配给年龄在 5-20 岁之间的乘客，*adult* 分配给年龄在 20-60 岁之间的乘客，*senior* 分配给年龄在 60-100 岁之间的乘客。

## 脚本 35：

```python
titanic_data['age_group']=pd.cut(x = titanic_data['age'], bins = [0,5,20,60,100], labels = ["toddler", "young", "adult","senior"])

titanic_data['age_group'].value_counts()
```

## 输出：

```
adult    513
young    135
toddler   44
senior    22
Name: age_group, dtype: int64
```

## 延伸阅读 – Pandas 分组与聚合

- 1. 查看[官方文档](https://bit.ly/3qnp87l)以了解更多关于合并和连接数据框的信息。
- 2. 要了解更多关于 Pandas 中 GroupBy 语句的信息，请查看此[官方文档链接](https://bit.ly/31zNGzU)。

## 动手实践 – 练习

现在，轮到你了。按照**以下练习**中的说明操作，以检查你对本章所学 Pandas 技术的理解。这些问题的答案在本书末尾给出。

## 练习 4.1

### 问题 1：

要水平连接两个 Pandas (pd) 数据框 A 和 B，可以使用以下函数：

- A. pd.concat([A, B], ignore_index = True)
- B. pd.concat([A, B], axis = 1, ignore_index = True)
- C. pd.append([A, B] ignore_index = True)
- D. pd.join([A, B], axis = 1, ignore_index = True)

### 问题 2：

要找出 Pandas 数据框 df 中 X 列的唯一值数量，可以使用 groupby 子句，如下所示：

- A. df.groupby(«X»).nunique
- B. df.groupby(«X»).unique
- C. df.groupby(«X»).ngroups
- D. df.groupby(«X»).nvalues

### 问题 3：

要从 Pandas 数据框 df 中移除所有重复行，可以使用以下函数：

- A. df.drop_duplicates(keep=False)
- B. df.drop_duplicates(keep='None')
- C. df.drop_duplicates(keep='last')
- D. df.drop_duplicates()

## 练习 4.2

从泰坦尼克号数据集中，找出不同性别乘客的年龄和支付票价的最小值、最大值、中位数和平均值。你可以使用以下 Seaborn 命令访问泰坦尼克号数据集：

```
import seaborn as sns

titanic_data = sns.load_dataset('titanic')
```

# 5

## 用于数据可视化的 Pandas

### 5.1. 简介

在前面的章节中，你已经了解了如何使用 Pandas 库执行不同类型的数据操作和分析任务。数据可视化是另一项极其重要的数据分析任务。幸运的是，Pandas 库也以各种图表的形式提供了数据可视化功能。

在本章中，你将了解如何使用 Pandas 库绘制不同类型的可视化图表。正如你将在本章中看到的，Pandas 库可能是最简单的数据绘图库。

### 5.2. 使用 Pandas 加载数据集

在使用 Pandas 库绘制任何可视化图表之前，你需要将数据读入 Pandas 数据框。最好的方法是通过 `read_csv()` 方法。以下脚本展示了如何将泰坦尼克号数据集读入名为 `titanic_data` 的数据框。你可以为数据框指定任何名称。

**注意：** 在前面的章节中，你一直直接从 Seaborn 库导入泰坦尼克号数据集。但是，为了练习，在本章中，泰坦尼克号数据集是通过 `titanic_data.csv` 文件导入的，你可以在本书资源的 *Data* 文件夹中找到该文件。

# 脚本 1：

```
import pandas as pd
titanic_data = pd.read_csv(r"D:\Datasets\titanic_data.csv")
titanic_data.head()
```

## 输出：

| PassengerId | Survived | Pclass | Name | Sex | Age | SibSp | Parch | Ticket | Fare | Cabin | Embarked |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 0 | 3 | Braund, Mr. Owen Harris | male | 22.0 | 1 | 0 | A/5 21171 | 7.2500 | NaN | S |
| 1 | 2 | 1 | 1 | Cumings, Mrs. John Bradley (Florence Briggs Th... | female | 38.0 | 1 | 0 | PC 17599 | 71.2833 | C85 | C |
| 2 | 3 | 1 | 3 | Heikkinen, Miss. Laina | female | 26.0 | 0 | 0 | STON/O2. 3101282 | 7.9250 | NaN | S |
| 3 | 4 | 1 | 1 | Futrelle, Mrs. Jacques Heath (Lily May Peel) | female | 35.0 | 1 | 0 | 113803 | 53.1000 | C123 | S |
| 4 | 5 | 0 | 3 | Allen, Mr. William Henry | male | 35.0 | 0 | 0 | 373450 | 8.0500 | NaN | S |

### 5.3. 使用 Pandas 绘制直方图

现在让我们看看如何使用 Pandas 数据框绘制不同类型的图表。我们要绘制的第一种图表是直方图。

在 Pandas 中绘制图表有多种方法。第一种方法是通过在数据框名称后跟方括号并指定列名来选择数据框列，然后通过点运算符附加绘图名称。

以下脚本使用 `hist()` 函数为泰坦尼克号数据集的 Age 列绘制直方图。需要提及的是，在底层，Pandas 库使用了 Matplotlib 的绘图函数。因此，在绘制 Pandas 可视化图表之前，你需要导入 Matplotlib 的 pyplot 模块。

## 脚本 2：

```
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_style("darkgrid")
titanic_data['Age'].hist()
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_415_0.png)

通过 Pandas 绘制图表的另一种方法是使用 `plot()` 函数。你想要绘制的图表类型会传递给 `plot()` 函数的 `kind` 属性。以下脚本使用 `plot()` 函数为泰坦尼克号数据集的 Age 列绘制直方图。

## 脚本 3：

```
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_style("darkgrid")
titanic_data['Age'].plot(kind='hist')
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_417_0.png)

默认情况下，Pandas 直方图将数据分为 10 个区间。你可以通过向 `bins` 参数传递一个整数值来增加或减少区间数量。以下脚本为泰坦尼克号数据集的 Age 列绘制了具有 20 个区间的直方图。

## 脚本 4：

```
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_style('darkgrid')
titanic_data['Age'].hist(bins = 20)
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_419_0.png)

最后，你可以通过向 `color` 属性指定颜色名称来更改直方图的颜色，如下所示。

## 脚本 5：

```
titanic_data['Age'].hist(bins = 20, color = 'orange')
```

## 输出：

```
<AxesSubplot:>
```

![](img/12531b42ea362c143703930c04710d53_421_0.png)

### 5.4. Pandas 折线图

要通过 Pandas 数据框绘制折线图，我们将使用 *Flights* 数据集。以下脚本从内置的 Seaborn 库导入 Flights 数据集。

## 脚本 6：

```
flights_data = sns.load_dataset('flights')
flights_data.head()
```

## 输出：

| | year | month | passengers |
|---|---|---|---|
| 0 | 1949 | January | 112 |
| 1 | 1949 | February | 118 |
| 2 | 1949 | March | 132 |
| 3 | 1949 | April | 129 |
| 4 | 1949 | May | 121 |

默认情况下，索引用作 x 轴。在上面的脚本中，最左边的列（即包含 0,1,2 ... 的列）是索引列。要绘制折线图，你必须指定 x 轴和 y 轴的列名。如果你只指定 y 轴的列值，则索引将用作 x 轴。以下脚本为 Flights 数据的 passengers 列绘制折线图。

## 脚本 7：

```
flights_data.plot.line(y='passengers', figsize=(8,6))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_426_0.png)

同样，你可以通过 `color` 属性更改折线图的颜色，如下所示。

## 脚本 8：

```
flights_data.plot.line( y='passengers', figsize=(8,6), color = 'orange')
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_428_0.png)

在前面的示例中，我们没有传递 x 轴的列名。那么让我们看看当我们指定 year 作为 x 轴的列名时会发生什么。

## 脚本 9：

```
flights_data.plot.line(x ='year', y='passengers', figsize=(8,6), color = 'orange')
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_430_0.png)

输出显示，对于每一年，我们都有多个值。这是因为每年有 12 个月。然而，总体趋势保持不变，随着岁月的流逝，乘飞机旅行的乘客数量在增加。

### 5.5. Pandas 散点图

要使用 Pandas 绘制散点图，使用 `scatter()` 函数。以下脚本绘制了一个散点图，其中 x 轴为年份，y 轴为乘客数量。

## 脚本 10：

```
flights_data.plot.scatter(x='year', y='passengers', figsize=(8,6))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_433_0.png)

与折线图和直方图一样，你也可以通过将颜色名称作为 `color` 属性的值来更改散点图的颜色。查看以下脚本。

## 脚本 11：

```
flights_data.plot.scatter(x='year', y='passengers', color='red', figsize=(8,6))
```

## 5.6. Pandas 条形图

要使用 Pandas 绘制条形图，你需要一个类别列表和一个数值列表。这两个列表的长度必须相同。让我们绘制一个条形图，展示男性和女性乘客的平均年龄。

首先，我们需要计算不幸的泰坦尼克号上男性和女性乘客的平均年龄。Pandas 数据框的 `groupby()` 方法可用于对分类列应用聚合函数。以下脚本返回 *Titanic* 上男性和女性乘客年龄的平均值。

## 脚本 12：

```
titanic_data = pd.read_csv(r"D:\Datasets\titanic_data.csv")
titanic_data.head()
sex_mean = titanic_data.groupby("Sex")["Age"].mean()

print(sex_mean)
print(type(sex_mean.tolist()))
```

## 输出：

```
Sex
female 27.915709
male   30.726645
Name:  Age, dtype: float64
<class 'list'>
```

接下来，我们需要创建一个新的 Pandas 数据框，包含两列：Gender 和 Age。然后，我们可以简单地使用 `bar()` 方法绘制一个条形图，展示 *Titanic* 上男性和女性乘客的平均年龄。

## 脚本 13：

```
df = pd.DataFrame({'Gender':['Female', 'Male'], 'Age':sex_mean.tolist()})
ax = df.plot.bar(x='Gender', y='Age', figsize=(8,6))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_440_0.png)

你也可以通过 Pandas 库绘制水平条形图。为此，你需要调用 `barh()` 函数，如下例所示。

## 脚本 14：

```
df = pd.DataFrame({'Gender':['Female', 'Male'], 'Age':sex_mean.tolist()})
ax = df.plot.barh(x='Gender', y='Age', figsize=(8,6))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_442_0.png)

最后，像所有其他 Pandas 图表一样，你可以通过向相应函数的 `color` 属性传递颜色名称来更改垂直和水平条形图的颜色。

## 脚本 15：

```
df = pd.DataFrame({'Gender':['Female', 'Male'], 'Age':sex_mean.tolist()})
ax = df.plot.barh(x='Gender', y='Age', figsize=(8,6), color = 'orange')
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_444_0.png)

## 5.7. Pandas 箱线图

要通过 Pandas 库绘制箱线图，你需要调用 `box()` 函数。以下脚本为 Titanic 数据集中的所有数值列绘制箱线图。

## 脚本 16：

```
titanic_data = pd.read_csv(r"D:\Datasets\titanic_data.csv")
titanic_data.plot.box(figsize=(10,8))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_447_0.png)

## 5.8. Pandas 六边形图

六边形图用于绘制特定列中数值出现的密度。我们将借助 *Tips* 数据集来解释六边形图。以下脚本从 Seaborn 库加载 Tips 数据集，然后绘制一个六边形图，其中 x 轴显示 `total_bill` 列的值，y 轴显示 `tip` 列的值。

## 脚本 17：

```
tips_data = sns.load_dataset('tips')

tips_data.plot.hexbin(x='total_bill', y='tip', gridsize=20, figsize=(8,6))
```

输出显示，大多数情况下，小费在两到四美元之间。

## 输出：

![](img/12531b42ea362c143703930c04710d53_450_0.png)

像往常一样，你可以通过为 `color` 属性指定颜色名称来更改六边形图的颜色，如下所示。

## 脚本 18：

```
tips_data.plot.hexbin(x='total_bill', y='tip', gridsize=20,
figsize=(8,6), color = 'blue')
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_452_0.png)

## 5.9. Pandas 核密度估计图

你也可以借助 Pandas 的 `kde()` 函数绘制核密度估计图。以下脚本为 Tips 数据集的 `tip` 列绘制一个 KDE 图。

## 脚本 19：

```
tips_data.plot.kde( y='tip', figsize=(8,6), color = 'blue')
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_455_0.png)

要更改 KDE 图的颜色，你只需将颜色名称传递给 `kde()` 函数的 `color` 属性，如下所示。

# 脚本 20：

```
tips_data.plot.kde( y='total_bill', figsize=(8,6), color = 'red')
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_457_0.png)

## 5.10. Pandas 饼图

你也可以使用 Pandas 绘制饼图。为此，你需要将 "pie" 作为 `plot()` 函数的 `kind` 属性的值传递。`plot()` 函数需要通过一个包含类别和每个类别项目数量的对象来调用。

例如，下面的脚本绘制一个饼图，显示属于不同等级的乘客分布。

# 脚本 21：

```
import seaborn as sns
import pandas as pd

sns.set_style("darkgrid")
sns.set_context("poster")

titanic_data = pd.read_csv(r"D:\Datasets\titanic_data.csv")
titanic_data.head()

titanic_data.groupby('Pclass').size().plot(kind='pie',
    y = "PClass",
    label = "Class",
    autopct='%1.1f%%',
    figsize=(10,8))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_460_0.png)

> **延伸阅读 – Pandas 数据可视化**

查看[官方文档](https://bit.ly/3EQWwI2)以了解更多关于使用 Pandas 进行数据可视化的信息。

> **动手实践 – 练习**

现在，轮到你了。请按照**以下练习**中的说明操作，以检验你对本章所学的 Pandas 数据可视化技术的理解。这些问题的答案在本书末尾给出。

## 练习 5.1

**问题 1：**

哪个属性用于更改 Pandas 图表的颜色？

- A. set_color()
- B. define_color()
- C. color()
- D. 以上都不是

**问题 2：**

哪个 Pandas 函数用于绘制水平条形图？

- A. horz_bar()
- B. barh()
- C. bar_horizontal()
- D. horizontal_bar()

**问题 3：**

哪个属性用于定义 Pandas 直方图中的分箱数量？

- A. n_bins
- B. bins
- C. number_bins
- D. 以上都不是

## 练习 5.2

使用 Titanic 数据集显示一个条形图，展示幸存乘客与未幸存乘客的平均年龄。

你可以在本书资源的 Data 文件夹中找到 "titanic_data.csv" 文件。

## # 使用 Pandas 处理时间序列数据

时间序列数据是一种依赖于时间并随时间变化的数据类型。例如，特定地点的每小时温度每小时都会变化，并且依赖于时间。同样，特定公司的股票价格也会随着每一天的过去而变化。

在本章中，你将了解 Pandas 如何处理时间序列数据。你将首先在 Pandas 中创建 TimeStamp 数据类型。接下来，你将看到 Pandas 如何允许你对时间序列数据执行时间采样和时间移位。最后，你将学习使用 Pandas 在时间序列数据上应用滚动窗口函数。在此过程中，你还将学习如何使用 Pandas 绘制时间序列数据。

## 6.1. Pandas 中的时间序列简介

Pandas 中的 TimeStamp 数据类型是存储时间步数据的最基本单元。让我们通过一个例子来看看这一点。

以下脚本使用 `date_range()` 函数创建一个包含时间戳形式日期的集合。

# 脚本 1：

```
import pandas as pd
import numpy as np

from datetime import datetime

dates = pd.date_range(start='1/1/2021', end='6/30/2021')
print(len(dates))
print(dates)
```

## 输出：

```
181
DatetimeIndex(['2021-01-01', '2021-01-02', '2021-01-03', '2021-01-04',
               '2021-01-05', '2021-01-06', '2021-01-07', '2021-01-08',
               '2021-01-09', '2021-01-10',
               ...
               '2021-06-21', '2021-06-22', '2021-06-23', '2021-06-24',
               '2021-06-25', '2021-06-26', '2021-06-27', '2021-06-28',
               '2021-06-29', '2021-06-30'],
              dtype='datetime64[ns]', length=181, freq='D')
```

让我们检查日期范围中第一个项目的数据类型。

## 脚本 2：

```
type(dates[0])
```

你可以看到，日期范围集合以时间戳数据类型的形式存储数据。

## 输出：

```
pandas._libs.tslibs.timestamps.Timestamp
```

现在，让我们创建一个数据框，其中包含我们刚刚创建的日期范围和一些0到50之间的随机值。日期范围列命名为 *Date*，随机值列命名为 *Temperature*。

## 脚本 3：

```
date_df = pd.DataFrame(dates, columns=['Date'])
date_df['Temperature'] = np.random.randint(0,50,size=(len(dates)))
date_df.head()
```

## 输出：

| | Date | Temperature |
|---|---|---|
| 0 | 2021-01-01 | 32 |
| 1 | 2021-01-02 | 13 |
| 2 | 2021-01-03 | 8 |
| 3 | 2021-01-04 | 1 |
| 4 | 2021-01-05 | 2 |

大多数情况下，你需要将时间戳转换为日期，然后将转换后的（日期类型列）设置为索引列。以下是如何操作。

## 脚本 4：

```
date_df['Date'] = pd.to_datetime(date_df['Date'])
date_df = date_df.set_index('Date')

date_df.head()
```

在下面的输出中，你可以看到你的Date列已被设置为索引列。

## 输出：

| Date | Temperature |
|---|---|
| 2021-01-01 | 32 |
| 2021-01-02 | 13 |
| 2021-01-03 | 8 |
| 2021-01-04 | 1 |
| 2021-01-05 | 2 |

最后，你可以使用上一章学过的Pandas绘图函数之一来绘制时间序列数据（关于某个时间单位的值）。

例如，下面的脚本绘制了一个折线图，显示了温度与Date列中日期值的关系。

## 脚本 5：

```
import seaborn as sns
sns.set_style("darkgrid")
date_df.plot.line( y='Temperature', figsize=(12,8))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_474_0.png)

## 6.2. 时间重采样与移位

在本节中，你将学习如何使用Pandas对时间序列数据进行重采样和移位。

你将使用2015年1月6日至2020年1月7日的谷歌股票价格数据。该数据集位于书籍资源的 *Data* 文件夹中，文件名为google_data.csv。以下脚本将数据读入Pandas数据框。

## 脚本 6：

```
import seaborn as sns
import pandas as pd

sns.set_style("darkgrid")

google_stock = pd.read_csv(r"D:\Datasets\google_data.csv")
google_stock.head()
```

## 输出：

| | Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|---|
| 0 | 2015-01-06 | 513.589966 | 514.761719 | 499.678131 | 500.585632 | 500.585632 | 2899900 |
| 1 | 2015-01-07 | 505.611847 | 505.855164 | 498.281952 | 499.727997 | 499.727997 | 2065000 |
| 2 | 2015-01-08 | 496.626526 | 502.101471 | 489.655640 | 501.303680 | 501.303680 | 3353500 |
| 3 | 2015-01-09 | 503.377991 | 503.537537 | 493.435272 | 494.811493 | 494.811493 | 2071300 |
| 4 | 2015-01-12 | 493.584869 | 494.618011 | 486.225067 | 491.201416 | 491.201416 | 2326700 |

如果你查看数据集头部，默认的索引列是最左边的列。x轴将使用索引列来绘制折线图。

然而，我们希望根据日期绘制股票价格。为此，我们首先需要将日期设置为索引列。日期列当前包含字符串格式的日期。

我们首先需要将日期列中的值转换为日期格式。我们可以使用 `pd.to_datetime()` 函数来实现。接下来，要将Date列设置为索引列，我们可以使用 `set_index()` 函数，如下所示。然后，我们只需使用 `line()` 函数并将列名传递给y参数进行可视化。

以下脚本打印了谷歌股票五年间的开盘价。

## 脚本 7：

```
google_stock['Date'] = google_stock['Date'].apply(pd.to_datetime)
google_stock.set_index('Date', inplace=True)
google_stock.plot.line( y='Open', figsize=(12,8))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_479_0.png)

现在让我们看看如何对时间序列数据进行时间采样和时间移位。

### 6.2.1. 使用Pandas进行时间采样

时间采样是指使用聚合函数（如min、max、count、mean等）将数据按一定时间段进行分组。

要进行重采样，你必须使用 `resample()` 函数。时间范围传递给 `resample()` 函数的 `rule` 属性。最后，你必须在 `resample()` 函数末尾附加聚合函数。

以下脚本显示了按年分组的谷歌股票数据所有列的平均值。在输出中，你可以看到五行，因为我们的数据集包含五年的谷歌股票价格。这里，我们将 `A` 作为 `rule` 属性的值传递，它指的是年度数据。

## 脚本 8：

```
google_stock.resample(rule='A').mean()
```

## 输出：

| Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|
| 2015-12-31 | 602.676217 | 608.091468 | 596.722047 | 602.678382 | 602.678382 | 2.071960e+06 |
| 2016-12-31 | 743.732459 | 749.421629 | 737.597905 | 743.486707 | 743.486707 | 1.832266e+06 |
| 2017-12-31 | 921.121193 | 926.898963 | 915.331412 | 921.780837 | 921.780837 | 1.476514e+06 |
| 2018-12-31 | 1113.554101 | 1125.777606 | 1101.001658 | 1113.225134 | 1113.225134 | 1.741965e+06 |
| 2019-12-31 | 1187.009821 | 1196.787599 | 1178.523734 | 1188.393057 | 1188.393057 | 1.414085e+06 |
| 2020-12-31 | 1346.470011 | 1379.046672 | 1345.697998 | 1374.079997 | 1374.079997 | 1.441767e+06 |

类似地，要绘制谷歌股票数据集中所有列的月度平均值，你需要将 **M** 作为 **rule** 属性的值传递，如下所示。

## 脚本 9：

```
google_stock.resample(rule='M').mean()
```

## 输出：

| Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|
| 2015-01-31 | 510.388728 | 515.352041 | 503.988300 | 510.248006 | 510.248006 | 2.595550e+06 |
| 2015-02-28 | 534.448454 | 540.111910 | 530.943141 | 536.519088 | 536.519088 | 1.715495e+06 |
| 2015-03-31 | 558.825290 | 562.627577 | 554.057018 | 558.183871 | 558.183871 | 1.756709e+06 |
| 2015-04-30 | 539.966811 | 543.839108 | 535.114912 | 539.304467 | 539.304467 | 2.017938e+06 |
| 2015-05-31 | 535.470502 | 539.167248 | 530.856650 | 535.238998 | 535.238998 | 1.593295e+06 |
| ... | ... | ... | ... | ... | ... | ... |
| 2019-09-30 | 1217.599005 | 1228.892249 | 1209.628491 | 1220.839520 | 1220.839520 | 1.344970e+06 |
| 2019-10-31 | 1230.809995 | 1242.260774 | 1223.923043 | 1232.711744 | 1232.711744 | 1.250361e+06 |
| 2019-11-30 | 1302.348492 | 1311.498956 | 1296.424707 | 1304.278992 | 1304.278992 | 1.246170e+06 |
| 2019-12-31 | 1340.861415 | 1348.178531 | 1334.039190 | 1340.867635 | 1340.867635 | 1.302719e+06 |
| 2020-01-31 | 1346.470011 | 1379.046672 | 1345.697998 | 1374.079997 | 1374.079997 | 1.441767e+06 |

61 行 × 6 列

除了所有列的聚合值外，你还可以对单列进行重采样。例如，以下脚本打印了谷歌股票五年间开盘价的年度平均值。

## 脚本 10：

```
google_stock['Open'].resample('A').mean()
```

## 输出：

```
Date
2015-12-31    602.676217
2016-12-31    743.732459
2017-12-31    921.121193
2018-12-31   1113.554101
2019-12-31   1187.009821
2020-12-31   1346.470011
Freq: A-DEC, Name: Open, dtype: float64
```

`rule` 属性的可能值列表如下：

| 规则 | 描述 |
|---|---|
| B | 工作日频率 |
| C | 自定义工作日频率（实验性） |
| D | 日历日频率 |
| W | 周频率 |
| M | 月末频率 |
| SM | 半月结束频率（15日和月末） |
| BM | 工作月结束频率 |
| CBM | 自定义工作月结束频率 |
| MS | 月初频率 |
| SMS | 半月开始频率（1日和15日） |
| BMS | 工作月开始频率 |
| CBMS | 自定义工作月开始频率 |
| Q | 季度末频率 |
| BQ | 工作季度末频率 |
| QS | 季度初频率 |
| BQS | 工作季度初频率 |

| A - 年度频率 |
| BA - 业务年度频率 |
| AS - 年初频率 |
| BAS - 业务年初频率 |
| BH - 工作小时频率 |
| H - 小时频率 |
| T - 分钟频率 |
| S - 秒频率 |
| L - 毫秒 |
| U - 微秒 |
| N - 纳秒 |

你还可以将绘图函数与 **resample()** 函数结合使用，以基于聚合值绘制不同类型的图表。例如，以下脚本绘制了谷歌股票五年开盘价的柱状图。

## 脚本 11：

```
google_stock['Open'].resample('A').mean().plot(kind='bar', figsize=(8,6))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_488_0.png)

类似地，这是谷歌股票五年年度平均开盘价的折线图。

## 脚本 12：

```
google_stock['Open'].resample('A').mean().plot(kind='line', figsize=(8,6))
```

## 输出：

![](img/12531b42ea362c143703930c04710d53_490_0.png)

## 6.2.2. 使用 Pandas 进行时间移位

时间移位是指将行向前或向后移动。要向前移动行，你可以使用 **shift()** 函数并传递一个正值。例如，以下脚本将行向前移动三行，并打印数据集的前几行。

## 脚本 13：

```
google_stock.shift(3).head()
```

## 输出：

| Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|
| 2015-01-06 | NaN | NaN | NaN | NaN | NaN | NaN |
| 2015-01-07 | NaN | NaN | NaN | NaN | NaN | NaN |
| 2015-01-08 | NaN | NaN | NaN | NaN | NaN | NaN |
| 2015-01-09 | 513.589966 | 514.761719 | 499.678131 | 500.585632 | 500.585632 | 2899900.0 |
| 2015-01-12 | 505.611847 | 505.855164 | 498.281952 | 499.727997 | 499.727997 | 2065000.0 |

你可以看到，前三行现在包含空值，而之前的第一条记录现在被移到了第4行。

同样，你可以向后移动行。为此，你需要向 shift 函数传递一个负值。

## 脚本 14：

```
google_stock.shift(-3).tail()
```

## 输出：

| Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|
| 2019-12-30 | 1347.859985 | 1372.5 | 1345.543945 | 1360.660034 | 1360.660034 | 1186400.0 |
| 2019-12-31 | 1350.000000 | 1396.5 | 1350.000000 | 1394.209961 | 1394.209961 | 1732300.0 |
| 2020-01-02 | NaN | NaN | NaN | NaN | NaN | NaN |
| 2020-01-03 | NaN | NaN | NaN | NaN | NaN | NaN |
| 2020-01-06 | NaN | NaN | NaN | NaN | NaN | NaN |

## 6.3. 滚动窗口函数

滚动窗口函数是应用于特定数量记录集的聚合函数，该记录集称为窗口函数的窗口。例如，使用滚动窗口函数，你可以计算前两行特定列中值的平均值。

让我们看一些 Pandas 中滚动窗口函数的示例。在本节中，你将再次使用“google_data.csv”，你可以在本书资源的 Data 文件夹中找到它。以下脚本导入此文件：

## 脚本 15：

```
google_stock = pd.read_csv(r"D:\Datasets\google_data.csv")

google_stock['Date'] = google_stock['Date'].apply(pd.to_datetime)
google_stock.set_index('Date', inplace=True)

google_stock.head()
```

## 输出：

| Date | Open | High | Low | Close | Adj Close | Volume |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2015-01-06 | 513.589966 | 514.761719 | 499.678131 | 500.585632 | 500.585632 | 2899900 |
| 2015-01-07 | 505.611847 | 505.855164 | 498.281952 | 499.727997 | 499.727997 | 2065000 |
| 2015-01-08 | 496.626526 | 502.101471 | 489.655640 | 501.303680 | 501.303680 | 3353500 |
| 2015-01-09 | 503.377991 | 503.537537 | 493.435272 | 494.811493 | 494.811493 | 2071300 |
| 2015-01-12 | 493.584869 | 494.618011 | 486.225067 | 491.201416 | 491.201416 | 2326700 |

要在 Pandas 中应用滚动窗口函数，你可以使用 rolling()。你需要将窗口大小作为参数值传递给该函数。最后，你需要将需要执行的操作类型（例如 mean()、median()、min()、max() 等）与 rolling() 函数连接起来。

例如，下面的脚本计算我们谷歌股票价格数据框中 *Volume* 列前两条记录的滚动平均值（均值）。然后，将滚动值添加到名为 *Roll. Volume Avg* 的新列中。

## 脚本 16：

```
google_stock['Roll. Volume Avg'] = \
    google_stock['Volume'].rolling(2).mean()
google_stock.head()
```

## 输出：

| Date | Open | High | Low | Close | Adj Close | Volume | Roll. Volume Avg |
|---|---|---|---|---|---|---|---|
| 2015-01-06 | 513.589966 | 514.761719 | 499.678131 | 500.585632 | 500.585632 | 2899900 | NaN |
| 2015-01-07 | 505.611847 | 505.855164 | 498.281952 | 499.727997 | 499.727997 | 2065000 | 2482450.0 |
| 2015-01-08 | 496.626526 | 502.101471 | 489.655640 | 501.303680 | 501.303680 | 3353500 | 2709250.0 |
| 2015-01-09 | 503.377991 | 503.537537 | 493.435272 | 494.811493 | 494.811493 | 2071300 | 2712400.0 |
| 2015-01-12 | 493.584869 | 494.618011 | 486.225067 | 491.201416 | 491.201416 | 2326700 | 2199000.0 |

从上面的输出中，你可以看到 *Roll. Volume Avg* 列包含了 *Volume* 列前两条记录值的滚动平均值（均值）。例如，值 2899900 和 2065000 的平均值是 2482450。

类似地，你可以使用 sum() 函数与 rolling(2) 函数来计算前两条记录的滚动总和，如下脚本所示。

## 脚本 17：

```
google_stock['Roll. Sum Avg'] = google_stock['Volume'].rolling(2).sum()
google_stock.head()
```

## 输出：

| Date | Open | High | Low | Close | Adj Close | Volume | Roll. Volume Avg | Roll. Sum Avg |
|---|---|---|---|---|---|---|---|---|
| 2015-01-06 | 513.589966 | 514.761719 | 499.678131 | 500.585632 | 500.585632 | 2899900 | NaN | NaN |
| 2015-01-07 | 505.611847 | 505.855164 | 498.281952 | 499.727997 | 499.727997 | 2065000 | 2482450.0 | 4964900.0 |
| 2015-01-08 | 496.626526 | 502.101471 | 489.655640 | 501.303680 | 501.303680 | 3353500 | 2709250.0 | 5418500.0 |
| 2015-01-09 | 503.377991 | 503.537537 | 493.435272 | 494.811493 | 494.811493 | 2071300 | 2712400.0 | 5424800.0 |
| 2015-01-12 | 493.584869 | 494.618011 | 486.225067 | 491.201416 | 491.201416 | 2326700 | 2199000.0 | 4398000.0 |

min() 函数可以与 rolling() 函数链接使用，以查找一系列值的滚动最小值，如下脚本所示。

## 脚本 18：

```
google_stock['Roll. Min Avg'] = google_stock['Volume'].rolling(3).min()
google_stock.head()
```

## 输出：

| Date | Open | High | Low | Close | Adj Close | Volume | Roll. Volume Avg | Roll. Sum Avg | Roll. Min Avg |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2015-01-06 | 513.589966 | 514.761719 | 499.678131 | 500.585632 | 500.585632 | 2899900 | NaN | NaN | NaN |
| 2015-01-07 | 505.611847 | 505.855164 | 498.281952 | 499.727997 | 499.727997 | 2065000 | 2482450.0 | 4964900.0 | NaN |
| 2015-01-08 | 496.626526 | 502.101471 | 489.655640 | 501.303680 | 501.303680 | 3353500 | 2709250.0 | 5418500.0 | 2065000.0 |
| 2015-01-09 | 503.377991 | 503.537537 | 493.435272 | 494.811493 | 494.811493 | 2071300 | 2712400.0 | 5424800.0 | 2065000.0 |
| 2015-01-12 | 493.584869 | 494.618011 | 486.225067 | 491.201416 | 491.201416 | 2326700 | 2199000.0 | 4398000.0 | 2071300.0 |

最后，你可以通过以下脚本计算滚动标准差。

## 脚本 19：

```
google_stock['Roll. std Avg'] = google_stock['Volume'].rolling(3).std()
google_stock.head()
```

## 输出：

| Date | Open | High | Low | Close | Adj Close | Volume | Roll. Volume Avg | Roll. Sum Avg | Roll. Min Avg | Roll. std Avg |
|---|---|---|---|---|---|---|---|---|---|---|
| 2015-01-06 | 513.589966 | 514.761719 | 499.678131 | 500.585632 | 500.585632 | 2899900 | NaN | NaN | NaN | NaN |
| 2015-01-07 | 505.611847 | 505.855164 | 498.281952 | 499.727997 | 499.727997 | 2065000 | 2482450.0 | 4964900.0 | NaN | NaN |
| 2015-01-08 | 496.626526 | 502.101471 | 489.655640 | 501.303680 | 501.303680 | 3353500 | 2709250.0 | 5418500.0 | 2065000.0 | 653585.396104 |
| 2015-01-09 | 503.377991 | 503.537537 | 493.435272 | 494.811493 | 494.811493 | 2071300 | 2712400.0 | 5424800.0 | 2065000.0 | 742103.853918 |
| 2015-01-12 | 493.584869 | 494.618011 | 486.225067 | 491.201416 | 491.201416 | 2326700 | 2199000.0 | 4398000.0 | 2071300.0 | 678673.244893 |

## 延伸阅读 – 使用 Pandas 处理时间序列数据

- 1. 查看[官方文档](https://bit.ly/3C2d8us)以了解更多关于使用 Pandas 处理时间序列数据的信息。
- 2. 要了解更多关于用于时间序列数据分析的 Pandas 时间移位函数，请查看 [Pandas 关于 shift() 函数的官方文档](https://bit.ly/3riI8mq)。

## 动手实践 – 练习

现在，轮到你了。按照**以下练习**中的说明操作，以检查你对本章所学的 Pandas 时间序列处理技术的理解。这些问题的答案在本书末尾给出。

## 练习 6.1

### 问题 1：

在 Pandas 数据框 `df` 中，如何添加一个列 “B”，该列包含列 “C” 前三行的滚动求和？

- A. `df[“B”] = df[“C”].roll(3).sum()`
- B. `df[“B”] = df[“C”].rolling(3).add()`
- C. `df[“B”] = df[“C”].rolling(3).sum()`
- D. `df[“C”] = df[“B”].rolling(3).sum()`

### 问题 2：

要按年重采样时间序列数据，必须在 `resample()` 函数中使用以下规则：

- A. “Year”
- B. “Years”
- C. “A”
- D. “Annual”

### 问题 3

如何将 Pandas 数据框向后时间平移五行？

- A. `shift_back(5)`
- B. `shift(5)`
- C. `shift_behind(-5)`
- D. `shift(-5)`

## 练习 6.2

使用 Pandas 数据框，从数据文件夹中读取 “titanic_data.csv” 文件。将 “date” 列转换为日期类型列，然后将此列设置为索引列。

在数据框中添加一列，显示 “Open” 列过去 5 天的最大值。

## 附录：
使用 Jupyter Notebook

本书中的所有脚本都通过 Anaconda 附带的 Jupyter Notebook 或通过 Colab 环境执行，后者包含其自己的类 Jupyter Notebook 界面。因此，有必要简要概述一下 Jupyter Notebook。

在第 1 章中，你已经了解了如何使用 Anaconda 的 Jupyter Notebook 运行一个非常基本的脚本。在本节中，你将看到 Jupyter Notebook 的一些其他常见功能。

## 创建新笔记本

创建新的 Python Jupyter 笔记本主要有两种方式。

1.  从 Jupyter Notebook 的主页，点击右上角的 **New** 按钮，然后选择 *Python 3*，如下图所示。

![](img/12531b42ea362c143703930c04710d53_509_0.png)

2.  如果你已经打开了一个 Jupyter Notebook，并且想要创建一个新的 Jupyter Notebook，请从顶部菜单中选择 “File -> New Notebook”。以下是操作截图。

jupyter Test Notebook Last Checkpoint: a minute ago (unsaved changes)

- File
- Edit
- View
- Insert
- Cell
- Kernel
- Widgets
- Help

- New Notebook
- Open...
- Make a Copy...
- Save as...
- Rename...
- Save and Checkpoint (Ctrl-S)
- Revert to Checkpoint
- Print Preview
- Download as
- Trusted Notebook
- Close and Halt

- Run
- Stop
- Restart
- Fast Forward

Code

## 重命名笔记本

要重命名新的 Jupyter Notebook，请点击笔记本左上角的 Jupyter Notebook 名称。将出现一个对话框，其中包含你的 Jupyter Notebook 的旧名称，如下所示（Jupyter Notebook 的默认名称将是 “Untitled”）。在这里，你可以为你的 Jupyter Notebook 输入一个新名称。

![](img/12531b42ea362c143703930c04710d53_511_0.png)

## 在单元格中运行脚本

要在单元格内运行脚本，请选择该单元格，然后按键盘上的 “CTRL + Enter”。你的脚本将执行。但是，当前单元格执行后不会自动创建新单元格。

![](img/12531b42ea362c143703930c04710d53_512_0.png)

如果你想在执行单元格时自动创建一个新单元格，可以选择一个单元格并使用 “SHIFT + ENTER” 或 “ALT + ENTER” 执行它。你会看到当前单元格被执行，并且自动创建了一个新单元格，如下所示：

![](img/12531b42ea362c143703930c04710d53_512_1.png)

你也可以通过选择一个单元格，然后点击顶部菜单中的 **Run** 选项来运行单元格，如下所示。

![](img/12531b42ea362c143703930c04710d53_513_0.png)

## 添加新单元格

顶部菜单中的加号 “+” 符号允许你在当前选定的单元格下方添加一个新单元格。这里有一个例子。

![](img/12531b42ea362c143703930c04710d53_514_0.png)

你也可以通过顶部菜单 *Insert* 选项中的 *Insert Cell Above* 和 *Insert Cell Below* 命令，在任何选定单元格的上方或下方插入单元格，如下所示：

![](img/12531b42ea362c143703930c04710d53_514_1.png)

## 删除新单元格

要删除单元格，只需选择该单元格，然后点击 Jupyter Notebook 顶部菜单中的剪刀图标，如下图所示。

![](img/12531b42ea362c143703930c04710d53_515_0.png)

## 上下移动单元格

要向下移动单元格，请选择一个单元格，然后点击向下箭头。这里有一个例子。这里，单元格 2 被向下移动了一个位置。

![](img/12531b42ea362c143703930c04710d53_516_0.png)

在输出中，你可以看到单元格 2 现在位于单元格 3 的下方。

![](img/12531b42ea362c143703930c04710d53_516_1.png)

同样，你可以点击向上箭头来向上移动单元格。

## 杂项内核选项

要查看杂项内核选项，请点击顶部菜单中的 *Kernel* 按钮。将出现一个下拉列表，你可以在其中看到与中断、重启、重新连接和关闭用于运行脚本的内核相关的选项。点击 “Restart & Run” 将重新启动内核并再次运行所有单元格。

![](img/12531b42ea362c143703930c04710d53_518_0.png)

## 杂项单元格选项

点击顶部菜单中的 Cell 按钮，会显示与在 Jupyter Notebook 中运行特定单元格相关的选项位置。请参考以下截图。

![](img/12531b42ea362c143703930c04710d53_519_0.png)

## 在 Jupyter Notebook 中编写 Markdown

除了编写 Python 脚本，你还可以在 Jupyter Notebook 中编写 markdown 内容。为此，你必须首先选择要添加 markdown 内容的单元格，然后从下拉列表中选择 *Markdown* 选项，如下图所示。

![](img/12531b42ea362c143703930c04710d53_520_0.png)

接下来，你需要在 markdown 单元格中输入 markdown 内容。例如，在下面的截图中，markdown 内容 h2 级标题被添加到第三个单元格。

![](img/12531b42ea362c143703930c04710d53_521_0.png)

当你运行上面脚本中的第 3 个单元格时，你将看到编译后的 markdown 内容，如下所示：

![](img/12531b42ea362c143703930c04710d53_521_1.png)

## 下载 Jupyter Notebooks

要下载 Jupyter Notebook，请点击顶部菜单中的 “File -> Download as” 选项。你可以以多种格式下载 Jupyter Notebook，例如 HTML、PDF、Python Notebook (ipynb) 等。

![](img/12531b42ea362c143703930c04710d53_522_0.png)

## 上传现有笔记本

同样，你可以将现有的笔记本上传到 Anaconda Jupyter。为此，你需要点击主 Jupyter 仪表板上的 *Upload* 按钮。请参考下面的截图。

![](img/12531b42ea362c143703930c04710d53_523_0.png)

## 练习解答

## 练习 2.1

**问题 1：**

均值和中位数插补的主要缺点是什么？

- A. 扭曲数据分布
- B. 扭曲数据方差
- C. 扭曲数据协方差
- D. 以上所有

**答案：D**

**问题 2：**

如何显示名为 “my_df” 的 Pandas 数据框的最后三行？

- A. `my_df.end(3)`
- B. `my_df.bottom(3)`
- C. `my_df.top(-3)`
- D. `my_df.tail(3)`

**答案：D**

**问题 3：**

你可以使用以下哪项创建 Pandas 序列：

- A. NumPy 数组
- B. 列表
- C. 字典
- D. 以上所有

**答案：C**

## 练习 2.2

用 Titanic 数据集 “deck” 列中最常出现的类别替换该列中的缺失值。为更新后的 “deck” 列绘制条形图。可以使用以下 Seaborn 命令下载 Titanic 数据集：

```
import seaborn as sns

sns.load_dataset('titanic')
```

## 解答：

```
import matplotlib.pyplot as plt
import seaborn as sns

plt.rcParams["figure.figsize"] = [8,6]
sns.set_style("darkgrid")

titanic_data = sns.load_dataset('titanic')

titanic_data = titanic_data[["deck"]]
titanic_data.head()
titanic_data.isnull().mean()

titanic_data.deck.value_counts().sort_values(ascending=False).plot.bar()

plt.xlabel('deck')
plt.ylabel('Number of Passengers')

titanic_data.deck.mode()

titanic_data.deck.fillna('C', inplace=True)

titanic_data.deck.value_counts().sort_values(ascending=False).plot.bar()
plt.xlabel('deck')
plt.ylabel('Number of Passengers')
```

## 练习 3.1

**问题 1：**

哪个函数用于按列值对 Pandas 数据框进行排序？

- A. sort_dataframe()
- B. sort_rows()
- C. sort_values()
- D. sort_records()

**答案：C**

**问题 2：**

要从 Pandas 数据框中筛选列，必须将列名列表传递给以下哪个方法：

- A. filter()
- B. filter_columns()
- C. apply_filter()
- D. 以上都不是()

**答案：A**

**问题 3：**

要从名为 my_df 的 Pandas 数据框中删除第二行和第四行，可以使用以下脚本：

- A. my_df.drop([2,4])
- B. my_df.drop([1,3])
- C. my_df.delete([2,4])
- D. my_df.delete([1,3])

**答案：B**

## 练习 3.2

从泰坦尼克号数据集中，筛选出票价大于 20 且乘客独自旅行的所有记录。你可以使用以下 Seaborn 命令访问泰坦尼克号数据集：

```
import seaborn as sns

titanic_data = sns.load_dataset('titanic')
```

## 解答：

```
import seaborn as sns

titanic_data = sns.load_dataset('titanic')

my_df = titanic_data[(titanic_data["fare"] > 50) & (titanic_data["alone"] == True)]
my_df.head()
```

## 练习 4.1

**问题 1：**

要水平连接两个 Pandas (pd) 数据框 A 和 B，可以使用以下函数：

- A. pd.concat([A, B], ignore_index = True)
- B. pd.concat([A, B], axis = 1, ignore_index = True)
- C. pd.append([A, B] ignore_index = True)
- D. pd.join([A, B], axis = 1, ignore_index = True)

**答案：B**

**问题 2：**

要找出 Pandas 数据框 df 中列 X 的唯一值数量，可以使用 groupby 子句，如下所示：

- A. df.groupby(«X»).nunique
- B. df.groupby(«X»).unique
- C. df.groupby(“X”).ngroups
- D. df.groupby(“X”).nvalues

**答案：C**

**问题 3：**

要从 Pandas 数据框 df 中删除所有重复行，可以使用以下函数：

- A. df.drop_duplicates(keep=False)
- B. df.drop_duplicates(keep=’None’)
- C. df.drop_duplicates(keep=’last’)
- D. df.drop_duplicates()

**答案：A**

## 练习 4.2

从泰坦尼克号数据集中，找出不同性别乘客的年龄和票价的最小值、最大值、中位数和平均值。你可以使用以下 Seaborn 命令访问泰坦尼克号数据集：

```
import seaborn as sns

titanic_data = sns.load_dataset('titanic')
```

## 解答：

找出“sex”列的最大值、最小值、计数、中位数和平均值。

```
titanic_gbsex= titanic_data.groupby("sex")
titanic_gbsex.age.agg(['max', 'min', 'count', 'median', 'mean'])
```

找出“fare”列的最大值、最小值、计数、中位数和平均值。

```
titanic_gbsex.fare.agg(['max', 'min', 'count', 'median', 'mean'])
```

## 练习 5.1

**问题 1：**

哪个属性用于更改 Pandas 图表的颜色？

- A. set_color()
- B. define_color()
- C. color()
- D. 以上都不是

**答案：C**

**问题 2：**

哪个 Pandas 函数用于绘制水平条形图？

- A. horz_bar()
- B. barh()
- C. bar_horizontal()
- D. horizontal_bar()

**答案：B**

**问题 3：**

哪个属性用于定义 Pandas 直方图中的分箱数量？

- A. n_bins
- B. bins
- C. number_bins
- D. 以上都不是

**答案：B**

## 练习 5.2

使用泰坦尼克号数据集显示一个条形图，展示幸存乘客与未幸存乘客的平均年龄。

```
import seaborn as sns
import pandas as pd

sns.set_style("darkgrid")
sns.set_context("poster")

titanic_data = pd.read_csv(r"D:\Datasets\titanic_data.csv")
titanic_data.head()
surv_mean = titanic_data.groupby("Survived")["Age"].mean()

df = pd.DataFrame({'Survived':['No', 'Yes'], 'Age':surv_mean.tolist()})
ax = df.plot.bar(x='Survived', y='Age', figsize=(8,6))
```

## 练习 6.1

**问题 1：**

在 Pandas 数据框 df 中，如何添加一个列“B”，该列包含列“C”前三行的滚动总和？

- A. df[“B”] = df[“C”].roll(3).sum()
- B. df[“B”] = df[“C”].rolling(3).add()
- C. df[“B”] = df[“C”].rolling(3).sum()
- D. df[“C”] = df[“B”].rolling(3).sum()

**答案：C**

**问题 2：**

要按年重采样时间序列数据，必须在 resample() 函数中使用以下规则：

- A. “Year”
- B. “Years”
- C. “A”
- D. “Annual”

**答案：C**

**问题 3：**

如何将 Pandas 数据框向后时间移动五行？

- A. shift_back(5)
- B. shift(5)
- C. shift_behind(-5)
- D. shift(-5)

**答案：D**

## 练习 6.2

使用 Pandas 数据框，从数据文件夹中读取“titanic_data.csv”文件。将“date”列转换为日期类型列，然后将此列设置为索引列。

在数据框中添加一列，显示“Open”列过去 5 天的最大值。

## 解答：

```
google_stock = pd.read_csv(r"D:\Datasets\google_data.csv")
google_stock['Date'] = google_stock['Date'].apply(pd.to_datetime)
google_stock.set_index('Date', inplace=True)

google_stock['Roll. Max Avg'] = google_stock['Open'].rolling(5).max()
google_stock.head(15)
```

## 来自同一出版商

### Python 机器学习

https://bit.ly/3gcb2iG

![](img/12531b42ea362c143703930c04710d53_542_0.png)

### Python 深度学习

https://bit.ly/3qci9Ys

![](img/12531b42ea362c143703930c04710d53_542_1.png)

### Python 数据可视化

https://bit.ly/3wXqDJI

![](img/12531b42ea362c143703930c04710d53_543_0.png)

### Python 数据分析

https://bit.ly/3wPYEM2

![](img/12531b42ea362c143703930c04710d53_543_1.png)

### Python 数据预处理

https://bit.ly/3fLV3ci

![](img/12531b42ea362c143703930c04710d53_544_0.png)

### Python 自然语言处理

https://bit.ly/3chITqm

![](img/12531b42ea362c143703930c04710d53_544_1.png)

### 从零开始讲解的 10 个机器学习项目

https://bit.ly/34KFsDk

![](img/12531b42ea362c143703930c04710d53_545_0.png)

### Python Scikit-Learn 入门

https://bit.ly/3fPbtRf

![](img/12531b42ea362c143703930c04710d53_545_1.png)

### Python 数据科学

https://bit.ly/3wVQ5iN

![](img/12531b42ea362c143703930c04710d53_546_0.png)

### Python 统计学

https://bit.ly/3z27KHt

![](img/12531b42ea362c143703930c04710d53_546_1.png)

## 如何联系我们

如果您有任何反馈，请通过发送电子邮件至 contact@aipublishing.io 告知我们。

我们非常重视您的反馈，并期待您的来信。这将有助于我们提高书籍的质量。