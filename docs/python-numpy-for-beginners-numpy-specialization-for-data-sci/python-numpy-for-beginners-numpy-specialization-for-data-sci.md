

# Python NumPy 初学者指南

面向数据科学家的 NumPy 专项课程

我们的书籍旨在为初学者教授数据科学与人工智能

# PYTHON NUMPY 初学者指南

面向数据科学家的 NUMPY 专项课程

AI 出版社

© 版权所有 2021 AI 出版社
保留所有权利。
首次印刷，2021

由 AI 出版社编辑
电子书转换与封面设计由 AI 出版工作室完成
由 AI 出版有限责任公司出版

ISBN-13: 978-1-956591-09-5

未经作者直接书面许可，不得复制、转载、翻印或传播本书内容。在任何情况下，出版商均不对因本书所含信息直接或间接造成的任何赔偿、损害或金钱损失承担任何法律责任或指责。

**法律声明：**
未经作者明确同意，您不得修改、使用、分发、销售、引用或转述本书内容的任何部分。

**免责声明：**
请注意，本文档所含信息仅供教育和娱乐目的。不提供任何明示或暗示的保证。读者应理解作者不提供任何法律、专业、财务或医疗建议。在尝试本书解释的任何技术之前，请咨询持证专业人士。

阅读本文档即表示读者同意，在任何情况下，作者均不对因使用本文档所含信息而产生的任何直接或间接损失负责，包括但不限于错误、遗漏或不准确之处。

## 如何联系我们

如果您有任何反馈，请通过电子邮件 [contact@aipublishing.io](mailto:contact@aipublishing.io) 告知我们。

我们非常重视您的反馈，并期待收到您的来信。这将有助于我们提升书籍质量。

如需获取本书中使用的 Python 代码和材料，请点击以下链接：
[www.aipublishing.io/book-Numpy-python](http://www.aipublishing.io/book-Numpy-python)

需要提供订单号。

# 关于出版商

在 AI 出版公司，我们建立了一个国际学习平台，专门面向年轻学生、初学者、小型企业、初创公司以及对数据科学和人工智能不熟悉的管理者。

通过我们互动、连贯且实用的书籍和课程，我们帮助初学者学习对开发 AI 和数据科学项目至关重要的技能。

我们的课程和书籍涵盖从基础的编程语言和数据科学入门课程，到使用 Python、R 等编程语言以及一些数据科学和 AI 软件的机器学习、深度学习、计算机视觉、大数据等高级课程。

AI 出版社的核心重点是让我们的学习者能够通过最大限度地利用 AI 和数据科学的力量，为数字问题创建和尝试主动解决方案。

此外，我们还通过免费在线内容和电子书提供专业协助，提供有关 AI 实践和数据科学主题的最新且有用的见解，同时消除对 AI 和编程的疑虑和误解。

我们的专家精心开发了在线课程，并保持其简洁、简短且全面，以便您能够清晰有效地理解所有内容，并立即开始实践应用。

我们还为企业提供 AI 和数据科学方面的咨询和企业培训，以便其员工能够高效地完成工作流程。

通过 AI 出版社，您可以始终更接近 AI 和数据科学的创新世界。

如果您渴望学习 AI 和数据科学的方方面面，但不知从何入手，AI 出版社是最佳选择。

请通过电子邮件 [contact@aipublishing.io](mailto:contact@aipublishing.io) 联系我们。

# AI 出版社正在寻找像您这样的作者

有兴趣成为 AI 出版社的作者吗？请通过 [author@aipublishing.io](mailto:author@aipublishing.io) 联系我们。

我们正在与像您一样的开发者和 AI 技术专业人士合作，帮助他们与全球 AI 和数据科学爱好者分享他们的见解。您可以分享您关于 AI 和数据科学热门话题的所有知识。

# 目录

[如何联系我们](#)

[关于出版商](#)

[AI 出版社正在寻找像您这样的作者](#)

**前言**

- [本书方法](#)
- [本书适合谁？](#)
- [如何使用本书？](#)

**关于作者**

[与我们联系](#)

[下载 PDF 版本](#)

**警告**

**第 1 章：简介**

1.1. [什么是 NumPy？](#)
1.2. [环境设置与安装](#)
    1.2.1. [Windows 设置](#)
    1.2.2. [Mac 设置](#)
    1.2.3. [Linux 设置](#)
    1.2.4. [使用 Google Colab 云环境](#)
    1.2.5. [编写您的第一个程序](#)
1.3. [Python 速成课程](#)
    1.3.1. [Python 语法](#)
    1.3.2. Python 变量和数据类型
    1.3.3. Python 运算符
    1.3.4. 条件语句
    1.3.5. 迭代语句
    1.3.6. 函数
    1.3.7. 对象和类

- 练习 1.1
- 练习 1.2

# 第 2 章：NumPy 基础

2.1. NumPy 数组简介
2.2. NumPy 数据类型
2.3. 创建 NumPy 数组
    2.3.1. 使用 Array 方法
    2.3.2. 使用 Arrange 方法
    2.3.3. 使用 Ones 方法
    2.3.4. 使用 Zeros 方法
    2.3.5. 使用 Eyes 方法
    2.3.6. 使用 Random 方法
2.4. 打印 NumPy 数组
2.5. 在 NumPy 数组中添加项目
2.6. 从 NumPy 数组中移除项目

- 练习 2.1
- 练习 2.2

# 第 3 章：NumPy 数组操作

3.1. 对 NumPy 数组进行排序
    3.1.1. 对数值数组进行排序
    3.1.2. 对文本数组进行排序
    3.1.3. 对布尔数组进行排序
    3.1.4. 对二维数组进行排序
    3.1.5. 按降序排序
3.2. 重塑 NumPy 数组
    3.2.1. 从低维重塑到高维
    3.2.2. 从高维重塑到低维
3.3. NumPy 数组的索引和切片
3.4. NumPy 数组的广播
3.5. 复制 NumPy 数组
3.6. NumPy I/O 操作
    3.6.1. 保存 NumPy 数组
    3.6.2. 加载 NumPy 数组

- 练习 3.1
- 练习 3.2

# 第 4 章：NumPy 技巧与窍门

4.1. 使用 NumPy 进行统计操作
    4.1.1. 求平均值
    4.1.2. 求中位数
    4.1.3. 求最大值和最小值
    4.1.4. 求标准差
    4.1.5. 求相关性
4.2. 获取唯一项和计数
4.3. 反转 NumPy 数组
4.4. 导入和导出 CSV 文件
    4.4.1. 将 NumPy 文件保存为 CSV
    4.4.2. 将 CSV 文件加载到 NumPy 数组
4.5. 使用 Matplotlib 绘制 NumPy 数组

- 练习 4.1
- 练习 4.2

# 第 5 章：NumPy 算术和线性代数运算

5.1. NumPy 算术运算
    5.1.1. 求平方根
    5.1.2. 求对数
    5.1.3. 求指数
    5.1.4. 求正弦和余弦
5.2. 用于线性代数运算的 NumPy
    5.2.1. 求矩阵点积
    5.2.2. 逐元素矩阵乘法
    5.2.3. 求矩阵逆
    5.2.4. 求矩阵行列式
    5.2.5. 求矩阵迹
    5.2.6. 使用 Python 求解线性方程组

- 练习 5.1
- 练习 5.2

# 第 6 章：使用 NumPy 实现深度神经网络

6.1. 单输出神经网络
    6.1.1. 前向传播
    6.1.2. 反向传播
    6.1.3. 使用 NumPy 库实现
6.2. 多输出神经网络
    6.2.1. 前向传播
    6.2.2. 反向传播
    6.2.3. 使用 NumPy 库实现

- 练习 6.1
- 练习 6.2

# 附录：使用 Jupyter Notebook

# 练习解答

- 练习 1.1
- 练习 1.2
- 练习 2.1
- 练习 2.2
- 练习 3.1
- 练习 3.2
- 练习 4.1
- 练习 4.2
- 练习 5.1
- 练习 5.2
- 练习 6.1
- 练习 6.2

# 来自同一出版商

# 前言

随着数据科学和高性能计算硬件的兴起，编程语言也在不断演进。各种编程语言中开发了众多库，为复杂的数据科学任务提供了一层抽象。Python编程语言在这方面处于领先地位。超过50%的数据科学相关项目都是使用Python编程开发的。

如果你问一位数据科学专家，哪两个最常用且应用最广泛的Python数据科学库是什么，答案几乎无一例外是NumPy库和Pandas库。而这正是本书的重点。本书将通过不同的用例和示例，向你介绍NumPy和Pandas库。

感谢你决定购买本书。我向你保证，你不会后悔这个决定。

## 本书方法

本书采用非常简单的方法。第1章是介绍性的，提供了关于设置安装环境的信息。第1章还包含一个简短的Python速成课程，如果你已经熟悉Python，可以跳过。

本书其余部分包含五章。第2章简要介绍了NumPy数组。你将学习如何创建NumPy数组，以及在NumPy数组中添加、删除和打印项目。第3章重点介绍NumPy数组操作概念，如排序、重塑和索引。第4章提供了NumPy库的各种技巧和窍门。第5章解释了如何使用NumPy执行数学运算，而第6章则解释了如何从零开始使用NumPy创建人工神经网络。

每章都从理论上解释概念，然后提供实际示例。每章还包含练习题，学生可以用来评估自己对本章所解释概念的理解。每章的Python笔记本都包含在随书附带的*代码文件夹*中。建议你不要从书中复制代码，而是自己编写代码，如果出现错误，将你的代码与相应的Python笔记本进行比对，找出并纠正错误。本书中使用的数据集要么在运行时下载，要么在*资源*文件夹中可用。

不要从PDF笔记本或Kindle版本中复制粘贴代码，因为你可能会遇到缩进问题。但是，如果必须复制一些代码，请从Python笔记本中复制。

## 本书适合谁？

本书主要面向数据科学领域的绝对初学者，以及Python编程领域的初学者。如果你是初学者级别的数据科学家，可以将本书作为NumPy的入门介绍。如果你已经熟悉Python和数据科学，也可以将本书作为使用NumPy执行常见任务的通用参考。

由于本书面向绝对初学者，高效使用本书的唯一先决条件是拥有一台可以上网的计算机和基本的编程知识。所有代码和数据集都已提供。但是，你需要互联网来下载数据准备库。

## 如何使用本书？

在每一章中，尝试先理解特定概念的用法，然后执行示例代码。我再次强调，与其复制粘贴代码，不如尝试自己编写代码。然后，如果出现任何错误，你可以将你的代码与书中以及*资源*文件夹中的Python笔记本中提供的源代码进行比对。

最后，回答每章末尾练习题中提出的问题。练习题的答案在书末给出。

为了方便阅读过程，本书偶尔会以不同颜色呈现三种类型的框标签：**要求**、**延伸阅读**和**动手实践**。这些框的示例如下所示。

> **要求**

此框列出了在进入下一个主题之前需要完成的所有要求。通常，它作为一个检查清单，用于在教程开始前检查一切是否就绪。

> **延伸阅读**

在这里，你将被指向一些外部参考或来源，这些内容将作为正在学习的特定**主题**的补充内容。通常，它包括软件包、文档和速查表。

> **动手实践**

在这里，你将被指向一个外部文件，以训练和测试关于已学习的**工具**所获得的所有知识。通常，这些文件是Jupyter笔记本（.ipynb）、Python（.py）文件或文档（.pdf）。

框标签**要求**列出了读者在阅读一个或多个主题后需要执行的步骤。**延伸阅读**为特定主题提供相关参考，以了解主题的额外内容。**动手实践**指向实用工具，以开始处理指定主题。请遵循框标签中给出的说明，以更好地理解本书中呈现的主题。

## 关于作者

![](img/d515858b333b77a8a1f85849ae4f6b06_17_0.png)

M. Usman Malik拥有法国诺曼底大学计算机科学博士学位，主要研究领域是人工智能和机器学习。Muhammad Usman Malik在数据科学领域拥有超过五年的行业经验，曾在私营和公共部门组织工作。他喜欢在空闲时间听音乐和打斯诺克。

你可以关注他的Twitter账号：@usman_malikk。

## 与我们联系

我们欢迎读者的反馈。

有关一般反馈，请发送电子邮件至 [contact@aipublishing.io](mailto:contact@aipublishing.io)，并在主题行中注明书名。

尽管我们已采取非凡措施确保内容的准确性，但错误仍会发生。如果你在本书中发现错误，我们将不胜感激，如果你能尽快向我们报告。

如果你有兴趣成为AI Publishing的作者，并且你对某个主题有专长，并且有兴趣撰写或参与一本书，请发送电子邮件至 [author@aipublishing.io](mailto:author@aipublishing.io)。

## 下载PDF版本

我们请求你在此处下载包含本书中使用的截图/图表彩色图像的PDF文件：

[www.aipublishing.io/book-Numpy-python](http://www.aipublishing.io/book-Numpy-python)

需要订单号。

## 警告

在Python中，缩进非常重要。Python缩进是告诉Python解释器一组语句属于特定代码块的一种方式。在每个循环或if条件之后，请务必密切关注缩进。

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

为避免执行过程中的问题，我们建议你通过以下链接请求访问权限，下载Github上可用的代码。请准备好你的订单号以获取访问权限：

[www.aipublishing.io/book-Numpy-python](http://www.aipublishing.io/book-Numpy-python)

# 1

## 介绍

在本章中，你将简要了解NumPy和Pandas库是什么及其优势。你还将设置运行本书中NumPy和Pandas脚本所需的环境。本章最后是一个可选的Python编程语言速成课程。

### 1.1. 什么是NumPy？

NumPy (https://numpy.org/) 是最常用的数值和科学计算库之一。NumPy这个词是两个词的合成词：Numerical（数值）和Python。NumPy速度极快，并支持多个数学领域，如线性代数、几何等。因此，如果你计划在数据科学和数据准备领域发展职业生涯，学习NumPy极其重要。

NumPy库以NumPy数组的形式存储数据，这提供了极快且内存高效的数据存储。许多高级数据科学和机器学习库要求数据以NumPy数组的形式存在才能进行处理。

NumPy数组比常规Python列表有许多优势。其中一些如下所列：

- NumPy数组在数据的插入、删除、更新和读取方面要快得多。
- 与常规Python数组相比，NumPy数组包含高级广播功能。
- NumPy数组附带许多支持高级算术和线性代数选项的方法。
- NumPy提供高级多维数组切片功能。

在本书的第一部分（第2章到第6章），你将详细研究NumPy库的各种组件和用例。

你可以通过以下pip命令在你的Python安装中安装NumPy包。

```
$ pip install numpy
```

如果你安装了Python的[Anaconda发行版](https://bit.ly/3koKSwb)，正如本章将要介绍的，NumPy库将被默认安装。

## 1.2. 环境设置与安装

### 1.2.1. Windows 设置

现在是时候使用IDE在Windows上安装Python了。本书将全程使用Anaconda，从安装Python到编写多线程代码。现在，让我们开始安装吧。

本节将介绍如何在Windows上下载和安装Anaconda。

请按照以下步骤下载并安装Anaconda。

1.  在浏览器中打开以下网址。
    https://www.anaconda.com/products/individual
2.  浏览器将带你到以下网页。根据你的操作系统，选择适用于Windows的64位或32位图形安装程序文件。文件将在2-3分钟内下载完成，具体时间取决于你的网络速度。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_24_0.png)

3.  下载完成后运行可执行文件。你很可能在下载文件夹中找到下载的文件。运行文件后，安装向导将打开，如下图所示。点击“下一步”按钮。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_25_0.png)

4.  现在，在**许可协议**对话框中点击*我同意*，如下图所示。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_25_1.png)

5.  在**选择安装类型**对话框中勾选*仅我*单选按钮。然后，点击*下一步*按钮继续。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_26_0.png)

6.  现在，将显示**选择安装位置**对话框。如果需要，可以更改目录，但建议使用默认设置。安装文件夹应至少有3 GB的可用空间用于Anaconda。点击*下一步*按钮。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_27_0.png)

7.  在**高级安装选项**对话框中，选择第二个选项，*将Anaconda注册为我的默认Python 3.8*。点击*安装*按钮开始安装，这可能需要一些时间才能完成。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_28_0.png)

8.  安装完成后，点击*下一步*。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_29_0.png)

9.  在**Microsoft Visual Studio Code安装**对话框中点击*跳过*。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_30_0.png)

10. 你已成功在Windows上安装了Anaconda。干得漂亮。下一步是取消勾选对话框上的两个复选框。现在，点击*完成*按钮。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_31_0.png)

### 1.2.2. Mac 设置

Anaconda在Mac上的安装过程几乎相同。图形界面可能有所不同，但你将遵循与Windows相同的步骤。唯一的区别是你必须下载与Mac操作系统兼容的可执行文件。

本节将介绍如何在Mac上下载和安装Anaconda。

请按照以下步骤下载并安装Anaconda。

1.  在浏览器中打开以下网址。
    [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual)
2.  浏览器将带你到以下网页。根据你的操作系统，选择适用于macOS的64位或32位图形安装程序文件。文件将在2-3分钟内下载完成，具体时间取决于你的网络速度。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_32_0.png)

3.  下载完成后运行可执行文件。你很可能在下载文件夹中找到下载的文件。文件名应类似于“Anaconda3-5.1.0-Windows-x86_64”。运行文件后，安装向导将打开，如下图所示。点击*继续*按钮。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_32_1.png)

4.  现在，在**欢迎使用Anaconda 3安装程序**窗口中点击*继续*，如下图所示。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_33_0.png)

5.  **重要信息**对话框将弹出。只需点击*继续*即可使用默认版本，即Anaconda 3。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_34_0.png)

6.  在**软件许可协议**对话框中点击*继续*。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_34_1.png)

7.  你必须阅读许可协议并点击*同意*按钮，然后才能再次点击*继续*按钮。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_35_0.png)

8.  在出现的下一个窗口中，只需点击*安装*。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_36_0.png)

    系统将提示你输入密码。使用你登录Mac电脑时使用的相同密码。现在，点击*安装软件*。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_37_0.png)

9.  在下一个窗口中点击*继续*。此时你也可以选择安装**Microsoft VSCode**。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_38_0.png)

    下一个屏幕将显示安装已成功完成的消息。点击*关闭*按钮关闭安装程序。

    ![](img/d515858b333b77a8a1f85849ae4f6b06_39_0.png)

就是这样。你已成功在Mac电脑上安装了Anaconda。现在，你可以在Jupyter和Spyder中编写Python代码，方式与在Windows中相同。

### 1.2.3. Linux 设置

我们在Windows和Mac上使用了Python的图形安装程序进行安装。然而，我们将在Ubuntu或Linux上使用命令行来安装Python。Linux也更节省资源，软件安装也特别容易。

请按照以下步骤在Linux（Ubuntu发行版）上安装Anaconda。

1.  前往以下链接，从最新可用版本中复制安装程序bash脚本。
    [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual)

    ![](img/d515858b333b77a8a1f85849ae4f6b06_40_0.png)

2.  第二步是下载安装程序bash脚本。登录你的Linux电脑并打开终端。现在，进入/tmp目录，并使用curl下载你从Anaconda主页下载的bash脚本。

    ```
    $ cd /tmp
    $ curl –o https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
    ```

3.  你还应该使用SHA-256校验和进行加密哈希验证，以验证安装程序的完整性。

    ```
    $ sha256sum Anaconda3-5.2.0-Linux-x86_64.sh
    ```

    你将得到以下输出。

    ```
    09f53738b0cd3bb96f5b1bac488e5528df9906be2480fe61df40e0e0d19e3d48 Anaconda3-5.2.0-Linux-x86_64.sh
    ```

4.  第四步是运行Anaconda脚本，如下图所示。

    ```
    $ bash Anaconda3-5.2.0-Linux-x86_64.sh
    ```

    命令行将产生以下输出。你将被要求查看许可协议。持续按*Enter*键直到到达末尾。

    ```
    Output

    Welcome to Anaconda3 5.2.0

    In order to continue the installation process, please review the license agreement.
    Please press Enter to continue
    >>>
    ...
    Do you approve the license terms? [yes|No]
    ```

    当你到达许可协议底部时，输入*Yes*。

5.  在你同意许可协议后，安装程序将要求你选择安装位置。只需按*Enter*键选择默认位置。你也可以指定一个不同的位置。

    ```
    Output

    Anaconda3 will now be installed on the following location: /home/tola/anaconda3

    - To confirm the location, press ENTER
    - To abort the installation, press CTRL-C
    - Otherwise, specify a different location below

    [/home/tola/anaconda3] >>>
    ```

    按*Enter*键后，安装将继续。再次强调，你需要耐心等待，因为安装过程需要一些时间才能完成。

6.  安装完成后，你将收到以下结果。如果你希望使用conda命令，请输入*Yes*。

    ```
    Output
    ...
    Installation finished.
    Do you wish the installer to prepend the Anaconda3 install location to a path in your /home/tola/.bashrc? [yes|no]
    [no]>>>
    ```

    此时你也可以选择下载Visual Studio Code。分别输入*yes*或*no*以安装或拒绝。

## 1.2.4. 使用 Google Colab 云环境

除了 Anaconda 等本地 Python 环境，你也可以在 Google Colab 上运行深度学习应用，这是 Google 提供的、支持 GPU 的深度学习平台。本书中的所有代码都已使用 Google Colab 运行。因此，我也建议你使用 Google Colab。

要通过 Google Colab 运行深度学习应用，你只需要一个 Google/Gmail 账户。一旦你有了 Google/Gmail 账户，只需访问：

https://colab.research.google.com/

接下来，点击 文件 -> 新建笔记本，如下图所示。

![](img/d515858b333b77a8a1f85849ae4f6b06_43_0.png)

接下来，要使用 GPU 运行你的代码，请从顶部菜单中选择 运行时 -> 更改运行时类型，如下图所示：

运行时 工具 帮助 上次编辑于 M

- 全部运行 Ctrl+F9
- 运行上方 Ctrl+F8
- 运行当前单元格 Ctrl+Enter
- 运行选中部分 Ctrl+Shift+Enter
- 运行下方 Ctrl+F10
- 中断执行 Ctrl+M I
- 重启运行时... Ctrl+M .
- 重启并全部运行...
- 恢复出厂设置运行时
- 更改运行时类型
- 管理会话
- 查看运行时日志

你应该会看到以下窗口。在此处，从下拉列表中选择 GPU，然后点击 *保存* 按钮。

# 笔记本设置

![](img/d515858b333b77a8a1f85849ae4f6b06_45_0.png)

为确保你运行的是最新版本的 TensorFlow，请在 Google Colab 笔记本单元格中执行以下脚本。以下脚本将更新你的 TensorFlow 版本。

```
pip install --upgrade tensorflow
```

要检查你是否确实在运行 TensorFlow 版本 > 2.0，请执行以下脚本。

```
import tensorflow as tf
print(tf.__version__)
```

使用 Google Cloud，你可以从 Google Drive 导入数据集。执行以下脚本。然后点击出现的链接，如下所示：

```
from google.colab import drive
drive.mount('/gdrive')
```

在浏览器中访问此 URL：https://accounts.google.com/o/oauth2/auth

输入你的授权码：

系统会提示你允许 Google Colab 访问你的 Google Drive。点击 *允许* 按钮，如下所示：

![](img/d515858b333b77a8a1f85849ae4f6b06_46_0.png)

你会看到一个链接出现，如下图所示（此处链接已隐藏）。

![](img/d515858b333b77a8a1f85849ae4f6b06_47_0.png)

复制该链接并将其粘贴到 Google Colab 单元格中的空白字段中，如下所示：

```
from google.colab import drive
drive.mount('/gdrive')

Go to this URL in a browser: https://accounts.google.com/o/oauth2/auth

Enter your authorization code:
```

这样，你就可以将数据集从 Google Drive 导入到你的 Google Colab 环境中。

## 1.2.5. 编写你的第一个程序

你现在已经将 Python 安装在计算机上，并以 Anaconda 的形式建立了一个独特的环境。现在是时候编写你的第一个程序了，即 Hello World！

首先启动 Anaconda Navigator。首先，在你的 Windows 搜索框中输入“Anaconda Navigator”。接下来，如下图所示，点击 Anaconda Navigator 应用程序图标。

![](img/d515858b333b77a8a1f85849ae4f6b06_48_0.png)

点击应用程序后，Anaconda 的仪表板将会打开。仪表板为你提供了各种工具来编写代码。我们将使用 Jupyter Notebook，这是这些工具中最流行的一种，在本书中用于编写和解释代码。

![](img/d515858b333b77a8a1f85849ae4f6b06_48_1.png)

Jupyter Notebook 位于仪表板顶部的第二个位置。Jupyter Notebook 的主要特点是，即使没有互联网访问，你也可以使用它，因为它直接在你的默认浏览器中运行。另一种打开 Jupyter Notebook 的方法是在 Windows 搜索栏中输入 Jupyter Notebook。随后，点击 Jupyter Notebook 应用程序。该应用程序将在你的浏览器的新标签页中打开。

![](img/d515858b333b77a8a1f85849ae4f6b06_49_0.png)

Jupyter Notebook 自身仪表板的右上角有一个 **新建** 按钮，你需要点击它来打开一个新文档。将出现一个包含多个选项的下拉菜单。点击 *Python 3*。

![](img/d515858b333b77a8a1f85849ae4f6b06_50_0.png)

一个新的 Python 笔记本将出现，供你编写程序。它看起来如下所示。

![](img/d515858b333b77a8a1f85849ae4f6b06_50_1.png)

Jupyter Notebook 由单元格组成，如上图所示，使其布局非常简单明了。你将在这些单元格内编写代码。让我们在 Jupyter Notebook 中编写我们的第一个 Python 程序。

![](img/d515858b333b77a8a1f85849ae4f6b06_51_0.png)

上面的脚本使用 **print()** 方法在输出中打印一个字符串值。**print()** 方法用于在控制台上打印传递给它的任何字符串。如果你看到以下输出，说明你已成功运行了你的第一个 Python 程序。

# 输出：

Welcome to Data Visualization with Python

## 1.3. Python 速成课程

在本节中，你将看到对各种 Python 概念的非常简要的介绍。如果你已经精通基本的 Python 概念，可以跳过本节。但如果你是 Python 新手，本节可以作为 Python 的基础入门。

**注意：** Python 是一门功能繁多、特性丰富的庞大语言。本节并非你的完整 Python 指南，而仅仅是帮助你初步接触 Python。要了解更多关于 Python 的信息，你可以查阅其官方文档，链接将在本节末尾给出。

### 1.3.1. Python 语法

语言的语法是开发者或编写代码的人必须遵循的一套规则，以确保代码成功执行。就像英语等自然语言有语法和拼写规则一样，编程语言也有自己的规则。

让我们看一些基本的 Python 语法规则。

### 关键字

每种编程语言都有一组特定的单词，它们执行特定功能，不能用作变量或标识符。Python 有以下关键字集：

| False | class | finally | is | return |
| None | continue | for | lambda | try |
| True | def | from | nonlocal | while |
| and | del | global | not | with |
| as | elif | if | or | yield |
| assert | else | import | pass | |
| break | except | in | raise | |

例如，关键字 *class* 用于在 Python 中创建一个新类（我们将在后面的章节中详细讨论类）。

此外，*if* 关键字创建一个 if 条件。如果你尝试将这些关键字中的任何一个用作变量，你会看到错误。

### Python 语句

Python 中的语句是可执行代码的最小单元。当你给一个标识符赋值时，你基本上就是在编写一条语句。例如，age = 10 是一条 Python 语句。当 Python 执行这条语句时，它会将值 10 赋给 age 标识符。

```
age = 10
print(age)
```

上面的脚本有两条语句。第一条语句将值 10 赋给 age 标识符。第二条语句打印 age 标识符。

如果你的语句太长，可以通过将它们括在圆括号、花括号或方括号中来跨行书写，如下所示：

```
message = ("This is a message "
"it spans multiple lines")

print(message)
```

# 输出：

This is a message it spans multiple lines

另一种在多行上编写语句的方法是在第一行末尾添加一个反斜杠 (\)。看下面的脚本：

```
message = "This is a message " \
"it spans multiple lines"

print(message)
```

输出与前一个脚本相同。

### 缩进

缩进是 Python 区别于 C++、Java 和 C# 等其他高级编程语言的特性之一。在其他编程语言中，通常使用花括号 ({}) 来定义代码块。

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

# 输出：

```
年龄小于10
你不符合条件
```

在上面的代码中，我们定义了一个标识符 **age**，其值为8。然后我们使用 *if* 语句来检查年龄是否小于某个值。如果年龄小于10，则执行第一个代码块，该代码块会在控制台打印两条语句。你可以看到代码块已经进行了缩进。

## 注释

注释用于为程序添加说明。注释不会被执行，你也不必以语句的形式来声明它们。注释用于解释代码，这样即使你长时间后再看代码，也能明白你做了什么。

注释可以分为两种类型：单行注释和多行注释。要添加单行注释，你只需添加 `#`，如下所示：

```
# 以下语句将两个数字相加
num = 10 + 20# 结果是30
```

要添加多行注释，你只需在每一行的开头添加一个 `#`，如下所示：

```
#这是注释1
#这是注释2
#这是注释3
```

## 1.3.2. Python 变量和数据类型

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

# 脚本 1：

```
# 一个字符串变量
first_name = "Joseph"
print(type(first_name))

# 一个整数变量
age = 20
print(type(age))

# 一个浮点数变量
weight = 70.35
print(type(weight))

# 一个布尔变量
married = False
print(type(married))

#列表
cars = ["Honda", "Toyota", "Suzuki"]
print(type(cars))

#元组
days = ("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday")
print(type(days))

#字典
days2 = {1:"Sunday", 2:"Monday", 3:"Tuesday", 4:"Wednesday", 5:"Thursday", 6:"Friday", 7:"Saturday"}
print(type(days2))
```

# 输出：

```
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
<class 'list'>
<class 'tuple'>
<class 'dict'>
```

## 1.3.3. Python 运算符

Python 编程语言包含以下类型的运算符：

- a. 算术运算符
- b. 逻辑运算符
- c. 比较运算符
- d. 赋值运算符
- e. 成员运算符

让我们简要回顾一下每种类型的运算符。

### 算术运算符

算术运算符用于在 Python 中执行算术运算。下表总结了 Python 支持的算术运算符。假设 X = 20，Y = 10。

| 运算符名称 | 符号 | 功能 | 示例 |
|---|---|---|---|
| 加法 | + | 将两侧的操作数相加 | X + Y = 30 |
| 减法 | - | 将两侧的操作数相减 | X - Y = 10 |
| 乘法 | * | 将两侧的操作数相乘 | X * Y = 200 |
| 除法 | / | 将左侧操作数除以右侧操作数 | X / Y = 2.0 |
| 取模 | % | 将左侧操作数除以右侧操作数并返回余数 | X % Y = 0 |
| 幂运算 | ** | 将左侧操作数取右侧操作数的幂 | X ** Y = 10240000000000 |

以下是算术运算符及其输出的示例：

# 脚本 2：

```
X = 20
Y = 10
print(X + Y)
print(X - Y)
print(X * Y)
print(X / Y)
print(X ** Y)
```

# 输出：

```
30
10
200
2.0
10240000000000
```

### 逻辑运算符

逻辑运算符用于在 Python 中执行逻辑与、或和非操作。下表总结了逻辑运算符。这里，X 为 True，Y 为 False。

| 运算符 | 符号 | 功能 | 示例 |
| :--- | :--- | :--- | :--- |
| 逻辑与 | and | 如果两个操作数都为真，则条件为真。 | (X and Y) = False |
| 逻辑或 | or | 如果两个操作数中有一个为真，则条件为真。 | (X or Y) = True |
| 逻辑非 | not | 用于反转其操作数的逻辑状态。 | not(X and Y) = True |

以下示例说明了 Python 逻辑运算符的用法。

# 脚本 3：

```
X = True
Y = False
print(X and Y)
print(X or Y)
print(not(X and Y))
```

# 输出：

```
False
True
True
```

### 比较运算符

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

# 脚本 4：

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

# 输出：

```
False
True
False
True
False
True
```

### 赋值运算符

赋值运算符用于为变量赋值。下表总结了赋值运算符。这里，X 为 20，Y 为 10。

| 运算符 | 符号 | 描述 | 示例 |
| :--- | :--- | :--- | :--- |
| 赋值 | = | 用于将右侧操作数的值赋给左侧操作数。 | R = X + Y 将 30 赋给 R |
| 加并赋值 | += | 将两侧的操作数相加，并将结果赋给左侧操作数 | X += Y 将 30 赋给 X |
| 减并赋值 | -= | 将两侧的操作数相减，并将结果赋给左侧操作数 | X -= Y 将 10 赋给 X |
| 乘并赋值 | *= | 将两侧的操作数相乘，并将结果赋给左侧操作数 | X *= Y 将 200 赋给 X |
| 除并赋值 | /= | 将左侧操作数除以右侧操作数，并将结果赋给左侧操作数 | X /= Y 将 2 赋给 X |
| 取模并赋值 | %= | 将左侧操作数除以右侧操作数，并将余数赋给左侧操作数 | X %= Y 将 0 赋给 X |
| 取幂并赋值 | **= | 将左侧操作数取右侧操作数的幂，并将结果赋给左侧操作数 | X **= Y 将 10240000000000 赋给 X |

查看下面的脚本，了解 Python 赋值运算符的实际应用。

# 脚本 5：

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

# 输出：

```
30
30
10
200
2.0
0
10240000000000
```

### 成员运算符

成员运算符用于查找某个项是否是项集合的成员。有两种类型的成员运算符：**in** 运算符和 **not in** 运算符。以下脚本展示了 **in** 运算符的实际应用。

# 脚本 6：

```
days = ("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday")
print('Sunday' in days)
```

# 输出：

True

下面是一个 **not in** 运算符的示例。

# 脚本 7：

```
days = ("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday")
print('Xunday' not in days)
```

# 输出：

True

## 1.3.4. 条件语句

Python 中的条件语句用于实现条件逻辑。条件语句帮助你决定是否执行某个代码块。Python 中有三种主要的条件语句：

- a. If 语句
- b. If-else 语句
- c. If-elif 语句

## IF 语句

如果你只需要检查一个条件，而不关心备选条件，可以使用 **if** 语句。例如，如果你想检查 10 是否大于 5，并基于此打印一条语句，你可以使用 if 语句。**if** 语句评估的条件会返回一个布尔值。如果 **if** 语句评估的条件为真，则执行其后的代码块。需要特别指出的是，在 Python 中，一个新的代码块从新的一行开始，并且与外部代码块相比，需要从左边缩进一个制表符。

在下面的示例中，评估了条件 10 > 5，返回 true。因此，执行 **if** 语句后的代码块，并在控制台打印一条消息。

# 脚本 8：

```
# if 语句

if 10 > 5:
    print("Ten is greater than 10")
```

# 输出：

Ten is greater than 10

## IF-Else 语句

当你想在 *if* 语句的条件返回 false 时执行另一段代码时，**If-else** 语句就派上用场了。例如，在下面的示例中，条件 5 < 10 将返回 false。因此，执行 **else** 语句后的代码块。

# 脚本 9：

```
# if-else 语句

if 5 > 10:
    print("5 is greater than 10")
else:
    print("10 is greater than 5")
```

# 输出：

10 is greater than 5

## IF-Elif 语句

当你需要评估多个条件时，**if-elif** 语句就非常有用。例如，在下面的示例中，我们首先检查 5 > 10，评估结果为 false。接下来，一个 **elif** 语句评估条件 8 < 4，这也返回 false。因此，执行最后一个 **else** 语句后的代码块。

# 脚本 10：

```
#if-elif 和 else

if 5 > 10:
    print("5 is greater than 10")
elif 8 < 4:
    print("8 is smaller than 4")
else:
    print("5 is not greater than 10 and 8 is not smaller than 4")
```

# 输出：

5 is not greater than 10 and 8 is not smaller than 4

## 1.3.5. 迭代语句

迭代语句，也称为循环，用于迭代执行某段代码。Python 中有两种主要的迭代语句。

- a. For 循环
- b. While 循环

## For 循环

**for 循环** 用于将一段代码迭代执行特定次数。当你确切知道想要运行代码的迭代或重复次数时，应该使用 **for 循环**。**for 循环** 遍历一个项目集合。在下面的示例中，我们使用 **range()** 方法创建了一个包含五个整数的集合。接下来，一个 **for 循环** 迭代五次，并打印集合中的每个整数。

# 脚本 11：

```
items = range(5)
for item in items:
    print(item)
```

# 输出：

- 0
- 1
- 2
- 3
- 4

## While 循环

**while 循环** 会持续执行某段代码，直到评估条件变为 false。例如，下面脚本中的 **while 循环** 会持续执行，直到变量 c 大于 10。

# 脚本 12：

```
c = 0
while c < 10:
    print(c)
    c = c + 1
```

# 输出：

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

在任何编程语言中，函数都用于实现一段需要在代码中不同位置多次执行的代码。在这种情况下，与其一遍又一遍地编写冗长的代码，你可以简单地定义一个包含该段代码的函数，然后在代码中任何需要的地方调用该函数。

要在 Python 中创建一个函数，使用 *def* 关键字，后跟函数名以及一对圆括号。

一旦定义了函数，你就必须调用它来执行函数体内的代码。要调用一个函数，你只需指定函数名，后跟一对圆括号。在下面的脚本中，我们创建了一个名为 **myfunc** 的函数，它使用 **print()** 方法在控制台打印一条简单的语句。

# 脚本 13：

```
def myfunc():
    print("This is a simple function")

### 函数调用
myfunc()
```

# 输出：

This is a simple function

你也可以向函数传递值。这些值在函数调用的圆括号内传递。但是，你也必须在函数定义中指定参数名。在下面的脚本中，我们定义了一个名为 **myfuncparam()** 的函数。该函数接受一个参数，即 **num**。在函数调用的圆括号中传递的值将存储在这个 **num** 变量中，并由 **myfuncparam()** 方法内的 **print()** 方法打印。

# 脚本 14：

```
def myfuncparam(num):
    print("This is a function with parameter value: "+num)

### 函数调用
myfuncparam("Parameter 1")
```

# 输出：

This is a function with parameter value: Parameter 1

最后，函数也可以向函数调用返回值。为此，你只需使用 return 关键字，后跟你想要返回的值。在下面的脚本中，**myreturnfunc()** 函数向调用函数返回一个字符串值。

# 脚本 15：

```
def myreturnfunc():
    return "This function returns a value"

val = myreturnfunc()
print(val)
```

# 输出：

This function returns a value

## 1.3.7. 对象和类

Python 支持面向对象编程（OOP）。在 OOP 中，任何能够执行某些功能并具有某些属性的实体都以对象的形式实现。

例如，一辆汽车可以被实现为一个对象，因为汽车具有一些属性，如价格、颜色、型号，并且可以执行一些功能，如驾驶汽车、换挡、停车等。

同样，一个水果也可以被实现为一个对象，因为水果有价格、名称，你可以吃水果、种植水果，并对水果执行操作。

要创建一个对象，你首先必须定义一个类。例如，在下面的示例中，定义了一个类 **Fruit**。该类有两个属性 **name** 和 **price**，以及一个方法 **eat_fruit()**。接下来，我们创建一个 Fruit 类的对象 **f**，然后从 **f** 对象调用 **eat_fruit()** 方法。我们还访问 **f** 对象的 **name** 和 **price** 属性，并在控制台打印它们。

# 脚本 16：

```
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

# 输出：

```
Fruit has been eaten
apple
10
```

Python 中的类可以有一个特殊的方法，称为 *构造函数*。Python 中构造函数方法的名称是 **__init__()**。每当创建一个类的对象时，就会调用构造函数。查看下面的示例以了解构造函数的实际应用。

# 脚本 17：

```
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

水果已被吃掉
橙子
15

## 进一步阅读 - Python [1]

要深入学习 Python，请查阅 [Python 3 官方文档](https://bit.ly/3rfaLke)。请养成搜索和阅读此文档的习惯。这是一个宝贵的知识资源。

# 动手实践 – 练习

现在，轮到你了。请按照**以下练习**中的说明，检验你对 Python 基本概念的理解。这些问题的答案在本书末尾给出。

# 练习 1.1

**问题 1：**

当你想将一段代码重复执行特定次数时，应该使用哪种迭代方式？

- A. For 循环
- B. While 循环
- C. A 和 B 都可以
- D. 以上都不对

**问题 2：**

在 Python 中，一个函数最多可以返回多少个值？

- A. 单个值
- B. 两个值
- C. 超过两个值
- D. 无

**问题 3：**

Python 支持以下哪些成员运算符？

- A. In
- B. Out
- C. Not In
- D. A 和 C 都支持

# 练习 1.2

使用 while 循环打印整数 9 的乘法表。

## 2. NumPy 基础

### 2.1. NumPy 数组简介

NumPy 库中的主要数据结构是 NumPy 数组，它是一种极其快速且内存高效的数据结构。NumPy 数组比常见的 Python 列表快得多，并提供向量化的矩阵运算。

在本章中，你将了解可以存储在 NumPy 数组中的不同数据类型、创建 NumPy 数组的不同方法、如何访问 NumPy 数组中的元素，以及如何向 NumPy 数组添加或删除元素。

### 2.2. NumPy 数据类型

NumPy 库支持所有默认的 Python 数据类型，以及一些其内置的数据类型。这意味着默认的 Python 数据类型，例如字符串、整数、浮点数、布尔值和复数类型，都可以存储在 NumPy 数组中。

你可以使用 `dtype` 属性检查 NumPy 数组中的数据类型。我们将在下一节详细展示创建 NumPy 数组的不同方法。

这里，我们将向你展示 `array()` 函数，然后使用 `dtype` 属性打印 NumPy 数组的类型。以下是一个示例：

**脚本 1：**

```python
import numpy as np

my_array = np.array([10,12,14,16,20,25])

print(my_array)
print(my_array.dtype)
print(my_array.dtype.itemsize)
```

上面的脚本定义了一个包含六个整数的 NumPy 数组。接下来，通过 `dtype` 属性显示数组类型。最后，通过 `itemsize` 属性显示数组中每个元素的大小（以字节为单位）。

下面的输出打印了数组以及数组中元素的类型，即 `int32`（整数类型），随后是数组中每个元素的大小，为 4 字节（32 位）。

**输出：**

```
[10 12 14 16 20 25]
int32
4
```

Python NumPy 库支持以下数据类型，包括默认的 Python 类型。

- i – 整数
- b – 布尔值
- u – 无符号整数
- f – 浮点数
- c – 复数浮点数
- m – 时间增量
- M – 日期时间
- o – 对象
- S – 字符串
- U – Unicode 字符串
- V – 用于其他类型的固定内存块（void）

让我们再看一个 Python 如何存储文本的示例。以下脚本创建了一个包含三个文本项的 NumPy 数组，并显示每个项的数据类型和大小。

**脚本 2：**

```python
import numpy as np

my_array = np.array(["Red", "Green", "Orange"])

print(my_array)
print(my_array.dtype)
print(my_array.dtype.itemsize)
```

下面的输出显示 NumPy 以 Unicode 字符串数据类型（用 `U` 表示）的形式存储文本。这里，数字 `6` 代表字符数最多的项。

**输出：**

```
['Red' 'Green' 'Orange']
<U6
24
```

尽管 NumPy 数组足够智能，可以猜测其存储项的数据类型，但情况并非总是如此。例如，在以下脚本中，你将一些日期存储在 NumPy 数组中。由于日期以文本形式存储（用双引号括起来），默认情况下，NumPy 数组将日期视为文本。因此，如果你打印存储项的数据类型，你会看到它是一个 Unicode 字符串（`U10`）。

**脚本 3：**

```python
import numpy as np

my_array = np.array(["1990-10-04", "1989-05-06", "1990-11-04"])

print(my_array)
print(my_array.dtype)
print(my_array.dtype.itemsize)
```

**输出：**

```
['1990-10-04' '1989-05-06' '1990-11-04']
<U10
40
```

你可以通过 `astype()` 方法将 NumPy 数组中的数据类型转换为其他数据类型。但首先，你需要在 `astype()` 方法中指定目标数据类型。

例如，以下脚本将你在上一个脚本中创建的数组转换为日期时间数据类型。你可以看到 `"M"` 作为参数值传递给 `astype()` 函数。如前所述，`"M"` 代表日期时间数据类型。

**脚本 4：**

```python
my_array3 = my_array.astype("M")

print(my_array3.dtype)
print(my_array3.dtype.itemsize)
```

**输出：**

```
datetime64[D]
8
```

除了将数组从一种类型转换为另一种类型外，你还可以在定义 NumPy 数组时通过 `dtype` 参数指定数据类型。

例如，在以下脚本中，你将 `"M"` 指定为 `dtype` 参数的值，这告诉 Python 解释器必须将这些项存储为日期时间值。

**脚本 5：**

```python
import numpy as np

my_array = np.array(["1990-10-04", "1989-05-06", "1990-11-04"], dtype = "M")

print(my_array)
print(my_array.dtype)
print(my_array.dtype.itemsize)
```

**输出：**

```
['1990-10-04' '1989-05-06' '1990-11-04']
datetime64[D]
8
```

### 2.3. 创建 NumPy 数组

根据你需要在 NumPy 数组中存储的数据类型，可以使用不同的方法来创建 NumPy 数组。

#### 2.3.1. 使用 Array 方法

要创建 NumPy 数组，你可以将一个列表传递给 NumPy 模块的 **`array()`** 方法，如下所示：

**脚本 6：**

```python
import numpy as np
nums_list = [10,12,14,16,20]
nums_array = np.array(nums_list)
type(nums_array)
```

**输出：**

```
numpy.ndarray
```

你也可以创建多维 NumPy 数组。为此，你需要创建一个列表的列表，其中每个内部列表对应于二维数组中的一行。以下是如何使用 **`array()`** 方法创建二维数组的示例。

**脚本 7：**

```python
row1 = [10,12,13]
row2 = [45,32,16]
row3 = [45,32,16]

nums_2d = np.array([row1, row2, row3])
nums_2d.shape
```

**输出：**

```
(3, 3)
```

#### 2.3.2. 使用 Arrange 方法

使用 **`arrange()`** 方法，你可以创建一个包含一系列整数的 NumPy 数组。`arrange` 方法的第一个参数是下界，第二个参数是上界。下界包含在数组中，但上界不包含。以下脚本创建了一个包含整数 5 到 10 的 NumPy 数组。

**脚本 8：**

```python
nums_arr = np.arange(5,11)
print(nums_arr)
```

**输出：**

```
[5 6 7 8 9 10]
```

你还可以在 **`arrange()`** 函数中指定步长作为第三个参数。步长定义了数组中两个连续点之间的距离。以下脚本创建了一个从 5 到 11、步长为 2 的 NumPy 数组。

**脚本 9：**

```python
nums_arr = np.arange(5,12,2)
print(nums_arr)
```

**输出：**

```
[5 7 9 11]
```

#### 2.3.3. 使用 Ones 方法

**`ones()`** 方法可用于创建一个全为 1 的 NumPy 数组。以下是一个示例。

**脚本 10：**

```python
ones_array = np.ones(6)
print(ones_array)
```

**输出：**

```
[1. 1. 1. 1. 1. 1.]
```

你可以通过将行数和列数作为 **`ones()`** 方法的第一个和第二个参数传递，来创建一个全为 1 的二维数组，如下所示：

**脚本 11：**

```python
ones_array = np.ones((6,4))
print(ones_array)
```

**输出：**

```
[[1. 1. 1. 1.]
 [1. 1. 1. 1.]
 [1. 1. 1. 1.]
 [1. 1. 1. 1.]
 [1. 1. 1. 1.]
 [1. 1. 1. 1.]]
```

#### 2.3.4. 使用 Zeros 方法

**`zeros()`** 方法可用于创建一个全为 0 的 NumPy 数组。以下是一个示例。

# 脚本 12：

```python
zeros_array = np.zeros(6)
print(zeros_array)
```

# 输出：

```
[0. 0. 0. 0. 0. 0.]
```

你可以通过将行数和列数作为 **zeros()** 方法的第一个和第二个参数来创建一个全为零的二维数组，如下所示：

# 脚本 13：

```python
zeros_array = np.zeros((6,4))
print(zeros_array)
```

# 输出：

```
[[0. 0. 0. 0.]
 [0. 0. 0. 0.]
 [0. 0. 0. 0.]
 [0. 0. 0. 0.]
 [0. 0. 0. 0.]
 [0. 0. 0. 0.]]
```

### 2.3.5. 使用 Eye 方法

**eye()** 方法用于创建一个二维 NumPy 数组形式的单位矩阵。单位矩阵的对角线上是 1，而数组中的其余元素都是 0。

# 脚本 14：

```python
eyes_array = np.eye(5)
print(eyes_array)
```

# 输出：

```
[[1. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0.]
 [0. 0. 0. 1. 0.]
 [0. 0. 0. 0. 1.]]
```

### 2.3.6. 使用随机方法

NumPy 模块中的 **random.rand()** 函数可用于创建一个具有均匀分布的 NumPy 数组。

# 脚本 15：

```python
uniform_random = np.random.rand(4, 5)
print(uniform_random)
```

# 输出：

```
[[0.36728531 0.25376281 0.05039624 0.96432236 0.08579293]
 [0.29194804 0.93016399 0.88781312 0.50209692 0.63069239]
 [0.99952044 0.44384871 0.46041845 0.10246553 0.53461098]
 [0.75817916 0.36505441 0.01683344 0.9887365  0.21490949]]
```

NumPy 模块中的 **random.randn()** 函数可用于创建一个具有正态分布的 NumPy 数组，如下例所示。

# 脚本 16：

```python
normal_random = np.random.randn(4, 5)
print(normal_random)
```

# 输出：

```
[[ 0.36728531  0.25376281  0.05039624  0.96432236  0.08579293]
 [ 0.29194804  0.93016399  0.88781312  0.50209692  0.63069239]
 [ 0.99952044  0.44384871  0.46041845  0.10246553  0.53461098]
 [ 0.75817916  0.36505441  0.01683344  0.9887365   0.21490949]]
```

最后，NumPy 模块中的 **random.randint()** 函数可用于创建一个包含特定范围内随机整数的 NumPy 数组。**randint()** 函数的第一个参数指定下界，第二个参数指定上界，最后一个参数指定在范围内生成的随机整数数量。以下示例生成五个介于 5 和 50 之间的随机整数。

# 脚本 17：

```python
integer_random = np.random.randint(10, 50, 5)
print(integer_random)
```

# 输出：

```
[25 49 21 35 17]
```

### 2.4. 打印 NumPy 数组

根据维度的不同，有多种显示 NumPy 数组的方法。

打印 NumPy 数组最简单的方法是将数组传递给 print 方法，正如你在前面章节中已经看到的那样。下面给出一个示例：

# 脚本 18：

```python
import numpy as np

my_array = np.array([10, 12, 14, 16, 20, 25])
print(my_array)
```

# 输出：

```
[10 12 14 16 20 25]
```

你也可以使用循环来显示 NumPy 数组中的项目。在将数组打印到控制台之前，了解 NumPy 数组的维度是一个好主意。要查看 NumPy 数组的维度，你可以使用 ndim 属性，它会打印 NumPy 数组的维度数。要查看 NumPy 数组的形状，你可以使用 shape 属性。

## 脚本 19：

```python
print(my_array.ndim)
print(my_array.shape)
```

该脚本显示我们的数组是一维的。形状是 (6,)，这意味着我们的数组是一个包含 6 个项目的向量。

# 输出：

```
1
(6,)
```

要打印一维 NumPy 数组中的项目，你可以使用单个 foreach 循环，如下所示：

## 脚本 20：

```python
for i in my_array:
    print(i)
```

# 输出：

```
10
12
14
16
20
25
```

现在，让我们看另一个示例，了解如何使用 foreach 循环打印二维 NumPy 数组中的项目。

以下脚本创建一个具有四行五列的二维 NumPy 数组。该数组包含介于 1 和 10 之间的随机整数。然后将数组打印到控制台。

## 脚本 21：

```python
integer_random = np.random.randint(1,11, size=(4, 5))
print(integer_random)
```

在下面的输出中，你可以看到新创建的数组。

# 输出：

```
[[ 7 7 10 9 8]
 [ 6 10 2 5 9]
 [ 2 9 2 10 2]
 [ 9 6 3 2 1]]
```

现在让我们尝试查看 NumPy 数组的维度和形状。

## 脚本 22：

```python
print(integer_random.ndim)
print(integer_random.shape)
```

下面的输出显示我们的数组有两个维度，数组的形状是 (4,5)，指的是四行五列。

# 输出：

```
2
(4, 5)
```

要遍历二维 NumPy 数组中的项目，你需要两个 foreach 循环：一个用于每一行，另一个用于行中的每一列。

让我们首先使用一个 for 循环来打印二维 NumPy 数组中的项目。

## 脚本 23：

```python
for i in integer_random:
    print(i)
```

输出显示了二维 NumPy 数组中的所有行。

# 输出：

```
[7 7 10 9 8]
[6 10 2 5 9]
[2 9 2 10 2]
[9 6 3 2 1]
```

要遍历二维数组中的所有项目，你可以使用嵌套的 foreach 循环，如下所示：

# 脚本 24：

```python
for rows in integer_random:
    for column in rows:
        print(column)
```

# 输出：

```
7
7
10
9
8
6
10
2
5
9
2
9
2
10
2
9
6
3
2
1
```

在下一节中，你将了解如何在 NumPy 数组中添加、删除和排序元素。

### 2.5. 在 NumPy 数组中添加项目

要将项目添加到 NumPy 数组中，你可以使用 NumPy 模块中的 append() 方法。首先，你需要将原始数组和要追加到数组的项目传递给 append() 方法。append() 方法返回一个新数组，其中包含追加到原始数组末尾的新添加项目。

以下脚本将一个文本项目 "Yellow" 添加到一个包含三个项目的现有数组中。

# 脚本 25：

```python
import numpy as np

my_array = np.array(["Red", "Green", "Orange"])
print(my_array)

extended = np.append(my_array, "Yellow")
print(extended)
```

# 输出：

```
['Red' 'Green' 'Orange']
['Red' 'Green' 'Orange' 'Yellow']
```

除了每次添加一个项目外，你还可以将一个项目数组追加到现有数组中。方法与追加单个项目类似。你只需将现有数组和新数组传递给 append() 方法，该方法返回一个连接后的数组，其中新数组中的项目被追加到原始数组的末尾。

# 脚本 26：

```python
import numpy as np

my_array = np.array(["Red", "Green", "Orange"])
print(my_array)

extended = np.append(my_array, ["Yellow", "Pink"])
print(extended)
```

# 输出：

```
['Red' 'Green' 'Orange']
['Red' 'Green' 'Orange' 'Yellow' 'Pink']
```

要在二维 NumPy 数组中添加项目，你必须指定是将新项目作为行还是列添加。为此，你可以借助 append 方法的 axis 属性。

让我们首先创建一个 3 x 3 的全零数组。

# 脚本 27：

```python
zeros_array = np.zeros((3,3))
print(zeros_array)
```

输出显示了二维 NumPy 数组中的所有行。

# 输出：

```
[[0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]]
```

要在上面的 3 x 3 数组中添加新行，你需要将原始数组以行向量的形式传递给新数组，并将 axis 属性传递给 append() 方法。要以行的形式添加新数组，你需要将 axis 属性的值设置为 0。

这是一个示例脚本。

# 脚本 28：

```python
zeros_array = np.zeros((3,3))
print(zeros_array)
print("Extended Array")
extended = np.append(zeros_array, [[1, 2, 3]], axis = 0)
print(extended)
```

在下面的输出中，你可以看到一个新行已被追加到我们原始的 3 x 3 全零数组中。

# 输出：

```
[[0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]]
Extended Array
[[0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]
 [1. 2. 3.]]
```

要将新数组作为列追加到现有的二维数组中，你需要将 axis 属性的值设置为 1。

# 脚本 29：

```python
zeros_array = np.zeros((3,3))
print(zeros_array)
print("Extended Array")
extended = np.append(zeros_array, [[1],[2],[3]], axis = 1)
print(extended)
```

# 输出：

```
[[0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]]
Extended Array
[[0. 0. 0. 1.]
 [0. 0. 0. 2.]
 [0. 0. 0. 3.]]
```

## 2.6. 从 NumPy 数组中删除元素

要从数组中删除一个元素，你可以使用 `delete()` 方法。你需要将现有数组和要删除元素的索引传递给 `delete()` 方法。以下脚本从 `my_array` 数组中删除索引为 1（第二个元素）的元素。

## 脚本 30：

```python
import numpy as np

my_array = np.array(["Red", "Green", "Orange"])
print(my_array)

print("After deletion")
updated_array = np.delete(my_array, 1)
print(updated_array)
```

输出显示索引为 1 的元素，即 "Green"，已被删除。

# 输出：

```
['Red' 'Green' 'Orange']
After deletion
['Red' 'Orange']
```

如果你想从数组中删除多个元素，可以将元素索引以列表形式传递给 `delete()` 方法。例如，以下脚本从名为 `my_array` 的 NumPy 数组中删除索引为 1 和 2 的元素。

## 脚本 31：

```python
import numpy as np

my_array = np.array(["Red", "Green", "Orange"])
print(my_array)

print("After deletion")
updated_array = np.delete(my_array, [1,2])
print(updated_array)
```

# 输出：

```
['Red' 'Green' 'Orange']
After deletion
['Red']
```

你可以使用 `delete` 方法从二维数组中删除一行或一列。然而，就像你在使用 `append()` 方法添加元素时一样，你需要使用 `axis` 属性指定是要删除行还是列。

以下脚本创建一个包含四行五列的整数数组。接下来，使用 `delete()` 方法删除索引为 1（第二行）的行。注意，这里要删除数组的行，`axis` 属性的值设置为 0。

## 脚本 32：

```python
integer_random = np.random.randint(1,11, size=(4, 5))
print(integer_random)

print("After deletion")
updated_array = np.delete(integer_random, 1, axis = 0)
print(updated_array)
```

输出显示输入二维数组的第二行已被删除。

# 输出：

```
[[ 2 3 3 3 4]
 [ 1 7 6 7 10]
 [ 7 1 6 6 8]
 [ 3 7 8 10 7]]
After deletion
[[ 2 3 3 3 4]
 [ 7 1 6 6 8]
 [ 3 7 8 10 7]]
```

最后，要删除一列，你可以将 `axis` 属性的值设置为 1，如下所示：

## 脚本 33：

```python
integer_random = np.random.randint(1,11, size=(4, 5))
print(integer_random)

print("After deletion")
updated_array = np.delete(integer_random, 1, axis = 1)
print(updated_array)
```

输出显示了我们二维 NumPy 数组的所有行。

# 输出：

```
[[ 9 10 10 5 5]
 [ 5 1 2 4 2]
 [ 5 1 3 7 8]
 [ 5 1 8 2 5]]
After deletion
[[ 9 10 5 5]
 [ 5 2 4 2]
 [ 5 3 7 8]
 [ 5 8 2 5]]
```

## 延伸阅读 - NumPy 基础

查看[官方文档](https://bit.ly/3oJRxE3)以了解更多关于 NumPy 的信息。

# 动手实践 – 练习

现在，轮到你了。按照**以下练习**中的说明操作，以检查你对基本 NumPy 操作的理解。这些问题的答案在本书末尾给出。

# 练习 2.1

**问题 1：**

要生成一个四行四列的单位矩阵，可以使用以下哪个函数？

- A. np.identity(4,4)
- B. np.id(4,4)
- C. np.eye(4,4)
- D. 以上所有

**问题 2：**

要从二维 NumPy 数组中删除一列，`delete` 方法的 `axis` 属性值应设置为：

- A. 0
- B. 1
- C. column_number
- D. 以上所有

**问题 3：**

如何使用 NumPy 创建数字 4,7,10,13,16 的数组？

- A. np.arange(3, 16, 3)
- B. np.arange(4, 16, 3)
- C. np.arange(4, 15,3)
- D. 以上都不是

# 练习 2.2

创建一个五行四列的随机 NumPy 数组。

## NumPy 数组操作

在本章中，你将学习 NumPy 中一些最常见的数组操作函数。那么，我们闲话少说，直接开始吧。

## 3.1. 对 NumPy 数组进行排序

你可以对各种类型的 NumPy 数组进行排序。数值数组默认按数字升序排序。另一方面，文本数组按字母顺序排序。

### 3.1.1. 对数值数组排序

要在 NumPy 中对数组排序，你可以调用 `np.sort()` 函数并将其传递给你的 NumPy 数组。以下脚本展示了如何对一个包含 10 个 1 到 20 之间随机整数的 NumPy 数组进行排序。

# 脚本 1：

```python
import numpy as np

print("unsorted array")
my_array = np.random.randint(1,20,10)
print(my_array)

print("\nsorted array")
sorted_array = np.sort(my_array)
print(sorted_array)
```

# 输出：

```
unsorted array
[17 9 5 2 12 16 8 12 12 7]

sorted array
[ 2 5 7 8 9 12 12 12 16 17]
```

### 3.1.2. 对文本数组排序

如前所述，文本数组按字母顺序排序。以下是如何使用 NumPy `sort()` 方法对文本数组进行排序的示例。

# 脚本 2：

```python
import numpy as np

print("unsorted array")
my_array = np.array(["Red", "Green", "Blue", "Yello"])
print(my_array)

print("\nsorted array")
sorted_array = np.sort(my_array)
print(sorted_array)
```

# 输出：

```
unsorted array
['Red' 'Green' 'Blue' 'Yello']

sorted array
['Blue' 'Green' 'Red' 'Yello']
```

### 3.1.3. 对布尔数组排序

最后，布尔数组的排序方式是所有 `False` 值首先出现在数组中。以下是如何对 NumPy 中的布尔数组进行排序的示例。

# 脚本 3：

```python
import numpy as np

print("unsorted array")
my_array = np.array([False, True, True, False, False, True, False, True])
print(my_array)

print("\nSorted array")
sorted_array = np.sort(my_array)
print(sorted_array)
```

# 输出：

```
unsorted array
[False True True False False True False True]

Sorted array
[False False False False True True True True]
```

### 3.1.4. 对二维数组排序

NumPy 还允许你对二维数组进行排序。在二维数组中，每个元素本身就是一个数组。`sort()` 函数对二维数组中每个单独数组内的元素进行排序。

下面的脚本创建一个形状为 (4,6) 的二维数组，其中包含 1 到 20 之间的随机整数。然后通过 `np.sort()` 方法对该数组进行排序。

# 脚本 4：

```python
import numpy as np

print("unsorted array")
my_array = np.random.randint(1,20, size = (4,6))
print(my_array)

print("\nSorted array")
sorted_array = np.sort(my_array)
print(sorted_array)
```

# 输出：

```
unsorted array
[[12 2 8 5 1 14]
 [ 6 17 7 13 6 4]
 [ 5 6 6 2 6 19]
 [ 2 12 14 12 4 9]]
Sorted array
[[ 1 2 5 8 12 14]
 [ 4 6 6 7 13 17]
 [ 2 5 6 6 6 19]
 [ 2 4 9 12 12 14]]
```

### 3.1.5. 按降序排序

你也可以按降序对数组进行排序。为此，你可以先通过 `sort()` 方法按升序对数组排序。接下来，你可以将排序后的数组传递给 `flipud()` 方法，该方法会反转排序后的数组并返回按降序排序的数组。以下是如何按降序对数组进行排序的示例。

# 脚本 5：

```python
import numpy as np

print("unsorted array")
my_array = np.random.randint(1,20,10)
print(my_array)

print("\nsorted array")
sorted_array = np.sort(my_array)
reverse_sorted = np.flipud(sorted_array)
print(reverse_sorted)
```

# 输出：

```
unsorted array
[15 18 16 3 2 1 4 16 2 3]

sorted array
[18 16 16 15 4 3 3 2 2 1]
```

## 3.2. 重塑 NumPy 数组

你还可以修改 NumPy 数组的形状。为此，你可以使用 `reshape()` 方法并将其传递给你的 NumPy 数组的新形状。

在本节中，你将看到如何将 NumPy 数组从低维重塑为高维，反之亦然。

### 3.2.1. 从低维重塑到高维

以下脚本定义了一个包含 10 个 1 到 20 之间随机整数的一维数组。`reshape()` 函数将数组重塑为形状 (2,5)。

# 脚本 6：

```python
import numpy as np

print("one-dimensional array")
one_d_array = np.random.randint(1, 20, 10)
print(one_d_array)

print("\ntwo-dimensional array")
two_d_array = one_d_array.reshape(2, 5)
print(two_d_array)
```

# 输出：

```
one-dimensional array
[ 4 14 12 17 18 17 2 19 18 11]

two-dimensional array
[[4 14 12 17 18]
 [17 2 19 18 11]]
```

需要强调的是，原始数组的行数与列数的乘积必须等于重塑后数组的行数与列数的乘积。例如，上一个脚本中原始数组的形状是 (10,)，其乘积为 10。重塑后数组的行数与列数的乘积也是 10 (2 x 5)。

你也可以直接从 NumPy 模块调用 `reshape()` 函数，并将要重塑的数组作为第一个参数，形状元组作为第二个参数传递给它。下面是一个将形状为 (10,) 的数组转换为 (2,5) 的示例。

# 脚本 7：

```python
import numpy as np

print("one-dimensional array")
one_d_array = np.random.randint(1, 20, 10)
print(one_d_array)

print("\ntwo-dimensional array")
two_d_array = np.reshape(one_d_array, (2, 5))
print(two_d_array)
```

# 输出：

```
one-dimensional array
[ 9 17 19 16 8 15 6 6 13 17]

two-dimensional array
[[ 9 17 19 16 8]
 [15 6 6 13 17]]
```

让我们再看一个将 NumPy 数组从低维重塑为高维的例子。

以下脚本定义了一个形状为 (4,6) 的 NumPy 数组。然后，该原始数组被重塑为一个形状为 (3, 4, 2) 的三维数组。这里再次注意，原始数组的维度乘积 (4 x 6) 和重塑后数组的维度乘积 (3 x 4 x 2) 是相同的，即 24。

# 脚本 8：

```python
import numpy as np

print("two-dimensional array")
two_d_array = np.random.randint(1, 20, size=(4, 6))
print(two_d_array)

print("\nthree-dimensional array")
three_d_array = np.reshape(two_d_array, (3, 4, 2))
print(three_d_array)
```

# 输出：

```
two-dimensional array
[[ 9 17 19 16 8 15]
 [ 6 6 13 17 14 12]
 [17 17 3 11 9 5]
 [ 6 18 7 5 14 7]]

three-dimensional array
[[[ 9 17]
  [19 16]
  [ 8 15]
  [ 6 6]]

 [[13 17]
  [14 12]
  [17 17]
  [ 3 11]]

 [[ 9  5]
  [ 6 18]
  [ 7  5]
  [14  7]]]
```

让我们尝试以维度乘积不匹配的方式重塑一个 NumPy 数组。

在下面的脚本中，原始数组的形状是 (4,6)。接下来，你尝试将此数组重塑为形状 (1,4,2)。在这种情况下，由于原始数组和重塑后数组的维度乘积不匹配，你将在输出中看到一个错误。

# 脚本 9：

```python
import numpy as np

print("two-dimensional array")
two_d_array = np.random.randint(1, 20, size=(4, 6))
print(two_d_array)

print("\nthree-dimensional array")
three_d_array = np.reshape(two_d_array, (1, 4, 2))
print(three_d_array)
```

# 输出：

```
ValueError: cannot reshape array of size 24 into shape (1,4,2)
```

## 3.2.2. 从高维重塑为低维

现在让我们看几个将 NumPy 数组从高维重塑为低维的例子。

在下面的脚本中，原始数组的形状是 (4,6)，而新数组的形状是 (24)。在这种情况下，重塑将会成功，因为原始数组和重塑后数组的维度乘积是相同的。

# 脚本 10：

```python
import numpy as np

print("two-dimensional array")
two_d_array = np.random.randint(1, 20, size=(4, 6))
print(two_d_array)

print("\nnone-dimensional array")
one_d_array = two_d_array.reshape(24)
print(one_d_array)
```

# 输出：

```
two-dimensional array
[[ 6 6 15 3 11 14]
 [14 4 8 17 10 6]
 [ 5 14 3 5 15 14]
 [12 3 15 15 5 16]]

one-dimensional array
[ 6 6 15 3 11 14 14 4 8 17 10 6 5 14 3 5 15 14 12 3 15 15 5 16]
```

最后，要将任何维度的数组转换为扁平的一维数组，你需要将 -1 作为重塑函数的参数传递，如下所示，该脚本将一个二维数组转换为一维数组。

# 脚本 11：

```python
import numpy as np

print("two-dimensional array")
two_d_array = np.random.randint(1, 20, size=(4, 6))
print(two_d_array)

print("\nnone-dimensional array")
one_d_array = two_d_array.reshape(-1)
print(one_d_array)
```

# 输出：

```
two-dimensional array
[[5 10 10 11 18 12]
 [12 3 4 7 5 2]
 [ 5 11 3 6 19 9]
 [16 2 7 6 4 4]]

one-dimensional array
[ 5 10 10 11 18 12 12 3 4 7 5 2 5 11 3 6 19 9 16 2 7 6 4 4]
```

类似地，以下脚本将一个三维数组转换为一维数组。

# 脚本 12：

```python
import numpy as np

print("three-dimensional array")
three_d_array = np.random.randint(1, 20, size=(4, 2, 6))
print(three_d_array)

print("\none-dimensional array")
one_d_array = three_d_array.reshape(-1)
print(one_d_array)
```

# 输出：

```
three-dimensional array
[[[14 2 2 18 19 4]
  [16 3 14 6 5 15]]

 [[3 16 10 14 14 8]
  [12 15 1 5 16 11]]

 [[9 5 1 12 13 8]
  [5 11 18 10 19 5]]

 [[13 18 6 19 3 1]
  [19 1 6 15 12 3]]]

one-dimensional array
[14 2 2 18 19 4 16 3 14 6 5 15 3 16 10 14 14 8 12 15 1 5 16 11 9 5 1 12 13 8 5 11 18 10 19 5 13 18 6 19 3 1 19 1 6 15 12 3]
```

## 3.3. NumPy 数组的索引和切片

NumPy 数组可以进行索引和切片。切片数组意味着将数组分成多个部分。

NumPy 数组的索引方式与普通列表相同。NumPy 数组中的索引从 0 开始，这意味着 NumPy 数组的第一个元素存储在索引 0 处。

以下脚本创建一个包含前 10 个正整数的简单 NumPy 数组。

# 脚本 13：

```python
import numpy as np
s = np.arange(1, 11)
print(s)
```

# 输出：

```
[ 1 2 3 4 5 6 7 8 9 10]
```

索引为 1 的元素可以按如下方式访问：

# 脚本 14：

```python
print(s[1])
```

# 输出：

```
2
```

要切片数组，你需要传递下界索引，后跟一个冒号和上界索引。从下界索引（包含）到上界索引（不包含）的元素将被筛选出来。以下脚本将数组 "s" 从索引 1 切片到索引 9。输出中打印了索引 1 到 8 的元素。

# 脚本 15：

```python
print(s[1:9])
```

# 输出：

```
[2 3 4 5 6 7 8 9]
```

如果你只指定上界，则返回从第一个索引到上界的所有元素。类似地，如果你只指定下界，则返回从下界到数组最后一个元素的所有元素。

# 脚本 16：

```python
print(s[:5])
print(s[5:])
```

# 输出：

```
[1 2 3 4 5]
[6 7 8 9 10]
```

数组切片也可以应用于二维数组。为此，你需要分别对行和列应用切片。行和列的切片用逗号分隔。

在下面的脚本中，返回了索引为 0 和 1 的行，同时返回了所有列。你可以在输出中看到前两个完整的行。

# 脚本 17：

```python
row1 = [10, 12, 13]
row2 = [45, 32, 16]
row3 = [45, 32, 16]

nums_2d = np.array([row1, row2, row3])
print(nums_2d[:2, :])
```

# 输出：

```
[[10 12 13]
 [45 32 16]]
```

类似地，以下脚本返回所有行，但只返回前两列。

# 脚本 18：

```python
row1 = [10, 12, 13]
row2 = [45, 32, 16]
row3 = [45, 32, 16]

nums_2d = np.array([row1, row2, row3])

print(nums_2d[:, ::2])
```

# 输出：

```
[[10 12]
 [45 32]
 [45 32]]
```

让我们再看一个切片的例子。这里，我们将切片从第一行到最后一行，以及从第一列到最后一列。（记住，行和列的编号从 0 开始。）在输出中，你将看到最后两行和最后两列。

## 脚本 19：

```python
row1 = [10, 12, 13]
row2 = [45, 32, 16]
row3 = [45, 32, 16]

nums_2d = np.array([row1, row2, row3])
print(nums_2d[1:, 1:])
```

# 输出：

```
[[32 16]
 [32 16]]
```

## 3.4. NumPy 数组的广播

广播允许你在不同形状的 NumPy 数组之间执行各种操作。这最好通过一个例子来解释。

在下面的脚本中，你定义了两个数组：一个包含三个元素的一维数组和另一个只包含一个元素的标量数组。接下来，将这两个数组相加。最后，在输出中，你会看到标量值（即 10）被加到了包含三个元素的数组中的所有元素上。这是一种惊人的能力，在许多场景中都非常有用，例如机器学习和人工神经网络。

## 脚本 20：

```python
import numpy as np

array1 = np.array([14, 25, 31])
array2 = np.array([10])
result = array1 + array2
print(result)
```

# 输出：

```
[24 35 41]
```

让我们来看另一个广播的例子。在下面的脚本中，你将一个具有三行四列的二维数组与一个包含一个元素的标量数组相加。在输出中，你会看到标量值，即10，将被加到第一个数组（包含三行四列）的所有12个元素上。

## 脚本 21：

```python
array1 = np.random.randint(1, 20, size=(3, 4))
print(array1)

array2 = np.array([10])

print("after broadcasting")
result = array1 + array2
print(result)
```

# 输出：

```
[[ 2 11 16 19]
 [14 15 13 19]
 [ 9  6 18  4]]
after broadcasting
[[12 21 26 29]
 [24 25 23 29]
 [19 16 28 14]]
```

你也可以使用广播在二维数组和一维数组之间执行操作。

例如，以下脚本创建两个数组：一个具有三行四列的二维数组和一个具有一行四列的一维数组。如果你在这两个数组之间执行加法，你会看到一维数组中的值将被加到二维数组所有行中对应列的值上。

例如，二维数组的第一行包含值4、6、1和2。当你将值为5、10、20和25的一维数组加到它上面时，二维数组的第一行变为9、16、21和27。

## 脚本 22：

```python
array1 = np.random.randint(1, 20, size=(3, 4))
print(array1)

array2 = np.array([5, 10, 20, 25])

print("after broadcasting")
result = array1 + array2
print(result)
```

# 输出：

```
[[ 4  6  1  2]
 [19  2 16  7]
 [19  7 19  6]]
after broadcasting
[[ 9 16 21 27]
 [24 12 36 32]
 [24 17 39 31]]
```

最后，让我们看一个例子，其中将一个具有三行一列的数组与另一个具有三行四列的数组相加。因为在这种情况下，行的值匹配，所以在输出中，对于二维数组中的每一列，一维数组的值按行添加。例如，二维数组的第一列包含值10、19和11。当你将一维数组（5、10、20）加到它上面时，新的列值变为15、29和31。

## 脚本 23：

```python
array1 = np.random.randint(1, 20, size=(3, 4))
print(array1)

array2 = np.array([[5], [10], [20]])

print("after broadcasting")
result = array1 + array2
print(result)
```

# 输出：

```
[[10 17  7  3]
 [19  9 14 17]
 [11 15 11 10]]
after broadcasting
[[15 22 12  8]
 [29 19 24 27]
 [31 35 31 30]]
```

## 3.5. 复制 NumPy 数组

在 NumPy 中复制数组有两种主要方式。你可以复制原始数组的内容，或者你可以将原始数组的引用复制到另一个数组中。

要将原始数组的内容复制到新数组中，你可以在原始数组上调用 `copy()` 函数。现在，如果你修改新数组的内容，原始数组的内容不会被修改。

例如，在下面的脚本中，在复制的 `array2` 中，索引1处的元素被更新了。然而，当你打印原始数组时，你会看到原始数组的索引1没有被修改。

# 脚本 24：

```python
import numpy as np
array1 = np.array([10, 12, 14, 16, 18, 20])

array2 = array1.copy()
array2[1] = 20

print(array1)
print(array2)
```

# 输出：

```
[10 12 14 16 18 20]
[10 20 14 16 18 20]
```

在 Python 中复制数组的另一种方法是通过 `view()` 方法。然而，使用视图方法，如果新数组的内容被修改，原始数组也会被修改。这里有一个例子：

# 脚本 25：

```python
array1 = np.array([10, 12, 14, 16, 18, 20])

array2 = array1.view()
array2[1] = 20

print(array1)
print(array2)
```

# 输出：

```
[10 20 14 16 18 20]
[10 20 14 16 18 20]
```

## 3.6. NumPy I/O 操作

你可以将 NumPy 数组保存到本地驱动器，也可以从本地驱动器加载 NumPy 数组。

### 3.6.1. 保存 NumPy 数组

要保存 NumPy 数组，你需要从 NumPy 模块调用 `save()` 方法，并将 NumPy 数组的文件名作为第一个参数传递，将数组对象本身作为第二个参数传递。这里有一个例子：

# 脚本 26：

```python
import numpy as np
array1 = np.array([10, 12, 14, 16, 18, 20])

np.save("D:\Datasets\my_array", array1)
```

`save()` 方法以 "NPY" 文件格式保存 NumPy 数组。你也可以将 NumPy 数组以文本文件的形式保存，如下所示：

# 脚本 27：

```python
import numpy as np
array1 = np.array([10, 12, 14, 16, 18, 20])

np.savetxt("D:\Datasets\my_array.txt", array1)
```

### 3.6.2. 加载 NumPy 数组

要加载 "NPY" 格式的 NumPy 数组，你可以使用 `load()` 方法，如下例所示。

# 脚本 28：

```python
import numpy as np
loaded_array = np.load("D:\Datasets\my_array.npy")
print(loaded_array)
```

# 输出：

```
[10 12 14 16 18 20]
```

另一方面，如果你的 NumPy 数组是以文本形式存储的，你可以使用 `loadtxt()` 方法来加载这样的 NumPy 数组。

# 脚本 29：

```python
import numpy as np
loaded_array = np.loadtxt("D:\Datasets\my_array.txt")
print(loaded_array)
```

# 输出：

```
[10. 12. 14. 16. 18. 20.]
```

# 延伸阅读 – NumPy 基础

查看[官方文档](https://bit.ly/3oJRx E3)以了解更多关于 NumPy 的信息。

# 动手实践 – 练习

现在，轮到你了。按照**以下练习**中的说明操作，以检查你对 NumPy 数组操作基础知识的理解。这些问题的答案在本书末尾给出。

# 练习 3.1

问题 1：

哪个函数用于将多维 NumPy 数组转换为一维扁平数组？

- A. `np.reshape(0)`
- B. `np.reshape(-1)`
- C. `np.reshape(1)`
- D. 以上都不是

问题 2：

哪个函数用于以文本格式保存 NumPy 数组？

- A. `np.savetxt()`
- B. `np.saveText()`
- C. `np.saveTxt()`
- D. `np.savetxt()`

问题 3：

要对 NumPy 数组进行降序排序，你可以使用以下函数：

- A. `np.flipud(np.sort(my_array))`
- B. `np.sort(np.flip(my_array))`
- C. `np.sort()`
- D. `np.flip()`

# 练习 3.2

创建一个具有4行5列的随机 NumPy 数组。然后，使用数组索引和切片，显示从第3行到末尾、从第2列到末尾的元素。

# 4

## NumPy 技巧与窍门

在上一章中，你看到了一些最常见的操作 NumPy 数组的方法。在本章中，你将了解一些常见的技巧和窍门，这些在操作 NumPy 数组时会派上用场。

## 4.1. NumPy 的统计操作

NumPy 数组包含各种功能，用于执行统计操作，例如查找 NumPy 数组中元素的均值、中位数和标准差。

### 4.1.1. 查找均值

要查找 NumPy 数组中所有元素的均值或平均值，你需要将数组传递给 NumPy 模块的 `mean()` 方法。这里有一个例子：

# 脚本 1：

```python
import numpy as np

my_array = np.array([2, 4, 8, 10, 12])
print(my_array)
print("mean:")
print(np.mean(my_array))
```

# 输出：

```
[ 2  4  8 10 12]
mean:
7.2
```

你也可以在二维 NumPy 数组中按行和列查找均值。要按列查找均值，你需要将1作为 `mean` 方法的 `axis` 参数的值传递。类似地，要按行查找均值，你需要将0作为参数值传递。

以下脚本查找一个包含两行三列的二维数组按行和列的均值。

# 脚本 2：

```python
import numpy as np

my_array = np.random.randint(1, 20, size=(2, 3))
print(my_array)
print("mean:")
print(np.mean(my_array, axis=1))
print(np.mean(my_array, axis=0))
```

# 输出：

```
[[10 13 18]
 [19 18  1]]
mean:
[13.66666667 12.66666667]
[14.5 15.5  9.5]
```

### 4.1.2. 查找中位数

NumPy 模块中的 `median()` 方法用于查找 NumPy 数组中的中位数值。这里有一个例子。

# 脚本 3：

```python
import numpy as np

my_array = np.array([2,4,8,10,12])
print(my_array)
print("median:")
print(np.median(my_array))
```

# 输出：

```
[2 4 8 10 12]
median:
8.0
```

类似地，要在二维数组中查找跨列和跨行的中位数，你需要分别将 `1` 和 `0` 作为 `median` 方法的 `axis` 属性值传递。

以下脚本查找一个具有三行五列的二维数组的跨行和跨列中位数。

# 脚本 4：

```python
import numpy as np

my_array = np.random.randint(1,20, size = (3,5))
print(my_array)
print("median:")
print(np.median(my_array, axis = 1))
print(np.median(my_array, axis = 0))
```

# 输出：

```
[[18 15 8 15 17]
 [8 8 5 4 9]
 [11 12 14 2 6]]
median:
[15. 8. 11.]
[11. 12. 8. 4. 9.]
```

## 4.1.3. 查找最大值和最小值

`max()` 函数返回数组中的最大值，而 `min()` 函数返回最小值。

以下脚本使用 `min()` 方法返回 NumPy 数组中的最小值。

# 脚本 5：

```python
import numpy as np

my_array = np.array([2,4,8,10,12])
print(my_array)
print("min value:")
print(np.amin(my_array))
```

# 输出：

```
[2 4 8 10 12]
min value:
2
```

你可以通过将 `0` 或 `1` 作为 `min()` 方法的 `axis` 属性值传递，来获取二维 NumPy 数组中所有行或列的最小值。`axis` 属性值为 `1` 时返回跨所有列的最小值，而值为 `0` 时返回跨所有行的最小值。

# 脚本 6：

```python
import numpy as np

my_array = np.random.randint(1, 20, size = (3, 4))
print(my_array)
print("min:")
print(np.amin(my_array, axis = 1))
print(np.amin(my_array, axis = 0))
```

# 输出：

```
[[15 7 18 6]
 [13 15 19 13]
 [1 11 17 2]]
min:
[6 13 1]
[1 7 17 2]
```

要从 NumPy 数组中获取最大值，你可以使用 `max()` 方法，如下脚本所示：

# 脚本 7：

```python
import numpy as np

my_array = np.array([2,4,8,10,12])
print(my_array)
print("max value:")
print(np.amax(my_array))
```

# 输出：

```
[ 2 4 8 10 12]
max value:
12
```

与返回最小值的 `min()` 方法类似，你可以通过将 `0` 或 `1` 作为 `max()` 方法的 `axis` 属性值传递，来获取二维 NumPy 数组中所有行或列的最大值。`axis` 属性值为 `1` 时返回跨所有列的最大值，而值为 `0` 时返回跨所有行的最大值。

# 脚本 8：

```python
import numpy as np

my_array = np.random.randint(1, 20, size = (3, 4))
print(my_array)
print("max:")
print(np.amax(my_array, axis = 1))
print(np.amax(my_array, axis = 0))
```

# 输出：

```
[[17 14 9 7]
 [9 11 18 2]
 [18 12 14 16]]
max:
[17 18 18]
[18 14 18 16]
```

## 4.1.4. 查找标准差

NumPy 数组的标准差可以通过 `std()` 方法找到。

以下是一个示例：

# 脚本 9：

```python
import numpy as np

my_array = np.array([2,4,8,10,12])
print(my_array)
print("std value:")
print(np.std(my_array))
```

# 输出：

```
[2 4 8 10 12]
std value:
3.7094473981982814
```

要在二维 NumPy 数组中查找跨行和跨列的标准差，你需要调用 `std()` 方法。`axis` 属性值为 `1` 时返回跨所有列的标准差，而值为 `0` 时返回跨所有行的标准差。

# 脚本 10：

```python
import numpy as np

my_array = np.random.randint(1,20, size = (3,4))
print(my_array)
print("std-dev:")
print(np.std(my_array, axis = 1))
print(np.std(my_array, axis = 0))
```

# 输出：

```
[[16 13 16 8]
 [5 12 2 6]
 [14 12 4 11]]
std-dev:
[3.26917421 3.63145976 3.76662979]
[4.78423336 0.47140452 6.18241233 2.05480467]
```

## 4.1.5. 查找相关性

最后，要查找相关性，你可以使用 `correlation()` 方法，并将你想要查找相关性的两个 NumPy 数组传递给它。

# 脚本 11：

```python
import numpy as np

a1 = np.array([1, 3, 0, 0.9, 1.2])
a2 = np.array([-1, 0.5, 0.2, 0.6, 5])

print(a1)
print(a2)
print("correlation value:")
print(np.correlate(a1, a2))
```

# 输出：

```
[1. 3. 0. 0.9 1.2]
[-1. 0.5 0.2 0.6 5.]
correlation value:
[7.04]
```

## 4.2. 获取唯一项和计数

通常，你需要查找 NumPy 数组中的唯一值，并查找 NumPy 数组中每个唯一值的计数。

要查找 NumPy 数组中的唯一值，你需要将数组传递给 NumPy 模块的 `unique()` 方法。以下是一个示例：

# 脚本 12：

```python
import numpy as np

my_array = np.array([5,8,7,5,9,3,7,7,1,1,8,4,6,9,7,3])
unique_items = np.unique(my_array)

print(unique_items)
```

# 输出：

```
[1 3 4 5 6 7 8 9]
```

要查找 NumPy 数组中每个唯一项的计数，你需要将数组传递给 `unique()` 方法，并将 `True` 作为 `return_counts` 属性的值传递。在这种情况下，`unique()` 方法返回一个元组，其中包含所有唯一项的列表和每个唯一项对应的计数列表。以下是一个示例：

# 脚本 13：

```python
import numpy as np

my_array = np.array([5,8,7,5,9,3,7,7,1,1,8,4,6,9,7,3])
unique_items, counts = np.unique(my_array, return_counts=True)

print(unique_items)
print(counts)
```

# 输出：

```
[1 3 4 5 6 7 8 9]
[2 2 1 2 1 4 2 2]
```

获取每个唯一项计数值的一种方法是创建一个数组的数组，其中第一项是唯一项的列表，第二项是计数的列表，如下脚本所示：

# 脚本 14：

```python
frequencies = np.asarray((unique_items, counts))
print(frequencies)
```

# 输出：

```
[[1 3 4 5 6 7 8 9]
 [2 2 1 2 1 4 2 2]]
```

接下来，你可以转置包含唯一项列表及其计数的数组。在输出中，你将得到一个数组，其中每个项都是一个列表。列表中的第一项是唯一项本身，而第二项是该项的计数。例如，在下面脚本的输出中，你可以看到项 `1` 在输入数组中出现了两次，项 `3` 也出现了两次，依此类推。

# 脚本 15：

```python
frequencies = np.asarray((unique_items, counts)).T
print(frequencies)
```

# 输出：

```
[[1 2]
 [3 2]
 [4 1]
 [5 2]
 [6 1]
 [7 4]
 [8 2]
 [9 2]]
```

## 4.3. 反转 NumPy 数组

反转 NumPy 数组有两种主要方法：`flipud()` 和 `fliplr()`。`flipud()` 方法用于反转一维 NumPy 数组，如下脚本所示：

# 脚本 16：

```python
import numpy as np

print("original")
my_array = np.random.randint(1,20,10)
print(my_array)

print("reversed")
reversed_array = np.flipud(my_array)
print(reversed_array)
```

# 输出：

```
original
[2 12 7 1 6 7 18 14 2 1]
reversed
[1 2 14 18 7 6 1 7 12 2]
```

另一方面，要反转二维 NumPy 数组，你可以使用 `fliplr()` 方法，如下所示：

# 脚本 17：

```python
import numpy as np

print("original")
my_array = np.random.randint(1,20, size = (3,4))
print(my_array)

print("reversed")
reversed_array = np.fliplr(my_array)
print(reversed_array)
```

# 输出：

```
original
[[10 3 4 3]
 [14 13 18 19]
 [2 5 11 1]]
reversed
[[3 4 3 10]
 [19 18 13 14]
 [1 11 5 2]]
```

## 4.4. 导入和导出 CSV 文件

CSV 文件是重要的数据来源。NumPy 库包含允许你将 NumPy 数组以 CSV 文件形式存储的函数。NumPy 模块还允许你将 CSV 文件加载到 NumPy 数组中。

## 4.4.1. 将 NumPy 文件保存为 CSV

要将 NumPy 数组以 CSV 文件形式保存，你可以使用 `tofile()` 方法，并将你的 NumPy 数组传递给它。

以下脚本将一个三行四列的二维数组存储到 CSV 文件中。你可以看到你需要将逗号 `,` 作为 `sep` 参数的值传递。

# 脚本 18：

```python
import numpy as np

my_array = np.random.randint(1, 20, size=(3, 4))
print(my_array)
my_array.tofile('D:\Datasets\my_array.csv', sep=',')
```

以下 NumPy 数组将以 CSV 文件的形式存储。

# 输出：

```
[[ 4 17 8 14]
 [ 9 18 4 4]
 [ 8 6 7 2]]
```

如果你打开这个 CSV 文件，你将看到以下数据：

![](img/d515858b333b77a8a1f85849ae4f6b06_286_0.png)

从上面的输出可以看出，尽管你存储的 NumPy 数组是二维的，但它被展平并作为单行存储在你的 CSV 文件中。这是 `tofile()` 函数的默认行为。

要将二维 NumPy 数组以多行形式存储在 CSV 文件中，你可以使用 NumPy 模块中的 `savetxt()` 方法，如下所示。

## 脚本 19：

```python
import numpy as np

my_array = np.random.randint(1, 20, size=(3, 4))
print(my_array)

np.savetxt('D:\Datasets\my_array2.csv', my_array, delimiter=',')
```

# 输出：

```
[[ 5 2 5 4]
 [16 3 3 16]
 [19 10 15 1]]
```

如果你现在打开新创建的 CSV 文件，你应该会看到以下信息：

| A | B | C | D |
|---|---|---|---|
| 5.00E+00 | 2.00E+00 | 5.00E+00 | 4.00E+00 |
| 1.60E+01 | 3.00E+00 | 3.00E+00 | 1.60E+01 |
| 1.90E+01 | 1.00E+01 | 1.50E+01 | 1.00E+00 |

## 4.4.2. 将 CSV 文件加载到 NumPy 数组中

要将 CSV 文件加载到 NumPy 数组中，你可以使用 `genfromtxt()` 方法，并将 CSV 文件以及逗号“,”作为 `genfromtxt()` 方法的 `delimiter` 属性的值传递给它。以下是一个示例：

## 脚本 20：

```python
import numpy as np

loaded_array = np.genfromtxt('D:\Datasets\my_array2.csv', delimiter=',')
print(loaded_array)
```

# 输出：

```
[[ 5.  2.  5.  4.]
 [16.  3.  3. 16.]
 [19. 10. 15.  1.]]
```

## 4.5. 使用 Matplotlib 绘制 NumPy 数组

你可以将 NumPy 数组与 Matplotlib 的绘图功能结合使用，来绘制各种类型的图表。你将在本节中看到一些示例。

以下脚本创建了两个 NumPy 数组。第一个数组包含 0 到 20 之间的 20 个等距数字，第二个数组包含这些值的平方。接下来，使用 Matplotlib 库的 pyplot 模块中的 `plot()` 方法，使用这两个输入数组绘制折线图。

## 脚本 21：

```python
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline

import matplotlib.pyplot as plt
import numpy as np
import math

x_vals = np.linspace(0, 20, 20)
print(x_vals)
y_vals = [math.sqrt(i) for i in x_vals]
plt.plot(x_vals, y_vals)
```

# 输出：

```
[ 0.          1.05263158  2.10526316  3.15789474  4.21052632
  5.26315789  6.31578947  7.36842105  8.42105263  9.47368421
 10.52631579 11.57894737 12.63157895 13.68421053
 14.73684211 15.78947368 16.84210526 17.89473684
 18.94736842 20.        ]
```

```
[<matplotlib.lines.Line2D at 0x1be2a784550>]
```

![](img/d515858b333b77a8a1f85849ae4f6b06_293_0.png)

类似地，你可以使用多个 NumPy 数组来绘制图表。以下脚本绘制了一个折线图，显示了 0 到 20 之间 20 个等距数字的平方和立方。

## 脚本 22：

```python
import matplotlib.pyplot as plt
import numpy as np
import math

x_vals = np.linspace(0, 20, 20)
y_vals = [math.sqrt(i) for i in x_vals]
y2_vals = x_vals ** 3
plt.xlabel('X Values')
plt.ylabel('Y Values')
plt.title('Square Roots')
plt.plot(x_vals, y_vals, 'r', label='square Root')
plt.plot(x_vals, y2_vals, 'b', label='Cube')
plt.legend(loc='upper center')
```

# 输出：

```
<matplotlib.legend.Legend at 0x1be2c83ee50>
```

![](img/d515858b333b77a8a1f85849ae4f6b06_295_0.png)

最后，你还可以通过将二维 NumPy 数组传递给 Matplotlib 库的 pyplot 模块的 `imshow()` 方法来绘制热力图。

## 脚本 23：

```python
import numpy as np
import matplotlib.pyplot as plt

my_array = np.random.randint(1, 20, size=(4, 4))
print(my_array)

plt.imshow(my_array)
plt.show()
```

# 输出：

```
[[ 7 19 12  1]
 [ 8  2  2 14]
 [ 4  6  7 15]
 [15  3 17 17]]
```

![](img/d515858b333b77a8a1f85849ae4f6b06_297_0.png)

# 延伸阅读 – NumPy 基础

- 1. 查看[官方文档](https://bit.ly/3oJRx E3)以了解更多关于 NumPy 的信息。
- 2. 你可以在[此链接](https://matplotlib.org/)了解更多关于 Matplotlib 的信息。

# 动手实践 – 练习

现在，轮到你了。按照**以下练习**中的说明操作，以检查你对本章所学的 Python 技巧和窍门的理解。这些问题的答案在本书末尾给出。

# 练习 4.1

**问题 1：**

哪个函数用于计算二维 NumPy 数组中各列的平均值？

- A. `np.mean(my_array, axis=0)`
- B. `np.mean(my_array, axis=1)`
- C. `np.mean(my_array, axis='col')`
- D. `np.mean(my_array, axis='c')`

**问题 2：**

哪个函数用于查找 NumPy 数组中每个唯一项的频率？

- A. `np.unique(my_array, return_counts=1)`
- B. `np.unique(my_array, return_freq=1)`
- C. `np.unique(my_array, return_counts=True)`
- D. `np.unique(my_array, return_freq=True)`

**问题 3：**

以下哪个函数可用于将 CSV 文件加载到 NumPy 数组中？

- A. `genfromtxt()`
- B. `loadtxt()`
- C. `loadcsv()`
- D. `genfromcsv()`

# 练习 4.2

生成一个形状为 5 x 7 的 NumPy 数组，包含 1 到 50 之间的随机整数。计算各列和各行的平均值、中位数以及最小值和最大值。

# 5. NumPy 的算术和线性代数运算

## 5.1. NumPy 的算术运算

NumPy 数组提供了多种执行算术运算的函数。本节将解释其中一些函数。

### 5.1.1. 求平方根

**sqrt()** 函数用于计算列表中所有元素的平方根，如下所示：

# 脚本 1：

```python
import numpy as np

nums = [10, 20, 30, 40, 50]
np_sqr = np.sqrt(nums)
print(np_sqr)
```

# 输出：

```
[3.16227766 4.47213595 5.47722558 6.32455532 7.07106781]
```

### 5.1.2. 求对数

**log()** 函数用于计算列表中所有元素的对数，如下所示：

# 脚本 2：

```python
import numpy as np

nums = [10, 20, 30, 40, 50]
np_log = np.log(nums)
print(np_log)
```

# 输出：

```
[2.30258509 2.99573227 3.40119738 3.68887945 3.91202301]
```

### 5.1.3. 求指数

**exp()** 函数计算列表中所有元素的指数，如下所示：

# 脚本 3：

```python
import numpy as np

nums = [10, 20, 30, 40, 50]
np_exp = np.exp(nums)
print(np_exp)
```

# 输出：

```
[2.20264658e+04 4.85165195e+08 1.06864746e+13 2.35385267e+17 5.18470553e+21]
```

### 5.1.4. 求正弦和余弦

你可以使用正弦和余弦函数分别计算列表中各项的正弦值和余弦值，如下所示。

# 脚本 4：

```python
import numpy as np

nums = [10, 20, 30, 40, 50]
np_sine = np.sin(nums)
print(np_sine)

nums = [10, 20, 30, 40, 50]
np_cos = np.cos(nums)
print(np_cos)
```

# 输出：

```
[-0.54402111  0.91294525 -0.98803162  0.74511316 -0.26237485]
[-0.83907153  0.40808206  0.15425145 -0.66693806  0.96496603]
```

## 5.2. 用于线性代数运算的 NumPy

数据科学广泛使用线性代数。NumPy 能够快速高效地执行高级线性代数函数，这使其成为数据科学中最常用的库之一。在本节中，你将使用 NumPy 执行一些最常见的线性代数运算。

### 5.2.1. 计算矩阵点积

要计算矩阵点积，你可以使用 **dot()** 函数。要计算点积，第一个矩阵的列数必须与第二个矩阵的行数匹配。以下是一个示例。

# 脚本 5：

```python
import numpy as np

A = np.random.randn(4, 5)
B = np.random.randn(5, 4)

Z = np.dot(A, B)
print(Z)
```

## 5.2.2. 逐元素矩阵乘法

除了计算两个矩阵的点积，你还可以对两个矩阵进行逐元素乘法。为此，你可以使用 **multiply()** 函数。但是，两个矩阵的维度必须匹配。

# 脚本 6：

```python
import numpy as np

row1 = [10,12,13]
row2 = [45,32,16]
row3 = [45,32,16]

nums_2d = np.array([row1, row2, row3])
multiply = np.multiply(nums_2d, nums_2d)
print(multiply)
```

# 输出：

```
[[100 144 169]
 [2025 1024 256]
 [2025 1024 256]]
```

## 5.2.3. 求矩阵的逆

你可以通过 **linalg.inv()** 函数来求矩阵的逆，如下所示：

# 脚本 7：

```python
import numpy as np

row1 = [1,2,3]
row2 = [5,2,8]
row3 = [9,1,10]

nums_2d = np.array([row1, row2, row3])

inverse = np.linalg.inv(nums_2d)
print(inverse)
```

# 输出：

```
[[0.70588235 -1. 0.58823529]
[1.29411765 -1. 0.41176471]
[-0.76470588 1. -0.47058824]]
```

## 5.2.4. 求矩阵的行列式

类似地，可以使用 **linalg.det()** 函数来求矩阵的行列式，如下所示：

# 脚本 8：

```python
import numpy as np

row1 = [1,2,3]
row2 = [5,2,8]
row3 = [9,1,10]

nums_2d = np.array([row1, row2, row3])

determinant = np.linalg.det(nums_2d)
print(determinant)
```

# 输出：

17.0

## 5.2.5. 求矩阵的迹

矩阵的迹是指矩阵对角线上所有元素的和。要计算矩阵的迹，你可以使用 **trace()** 函数，如下所示：

# 脚本 9：

```python
import numpy as np

row1 = [1,2,3]
row2 = [4,5,6]
row3 = [7,8,9]

nums_2d = np.array([row1, row2, row3])

trace = np.trace(nums_2d)
print(trace)
```

# 输出：

15

## 5.2.6. 使用 Python 求解线性方程组

既然你已经知道如何使用 NumPy 库执行各种线性代数函数，让我们尝试求解一个线性方程组，这是线性代数中最基本的问题之一。

线性方程组是指包含一些未知变量的方程集合。求解线性方程组是指找出方程中未知变量的值。求解线性方程组的方法之一是通过矩阵。让我们看看如何做到这一点。

让我们尝试求解以下线性方程组：

```
6x + 3y = 42
2x + 4y = 32
```

你需要将上述方程转换为矩阵和向量形式。我们将矩阵命名为 A，向量命名为 B。

矩阵 A 的行数将等于方程的数量，列数将等于变量的数量。在我们的例子中，矩阵 A 将由两行两列组成。因此，矩阵 A 中的值将是上述方程中等号左侧的常数项，如下所示：

![](img/d515858b333b77a8a1f85849ae4f6b06_321_0.png)

向量 B 将是一个大小为 N 的向量，其中 N 是线性方程组中方程的数量。向量 B 中的值将是线性方程组中等号右侧的值。向量 B 将如下所示：

$$B = \begin{bmatrix} 42 \\ 32 \end{bmatrix}$$

最后，你需要创建另一个包含未知变量值的向量。我们将其命名为向量 X，如下所示：

$$X = \begin{bmatrix} x \\ y \end{bmatrix}$$

线性方程组现在可以写成：

$$AX = B$$

为了找到未知变量的值，你可以使用以下方程：

$$X = (A^{-1}) \text{ dot } (B)$$

上述方程表明，当你取矩阵 A 的逆，然后与矩阵 B 进行点积运算时，得到的矩阵 X 将包含未知变量的值。

让我们看看如何使用 NumPy 数组来实现这一点。

以下脚本分别为我们的矩阵 A 和 B 创建 NumPy 数组 A 和 B。

# 脚本 10：

```python
import numpy as np

A = np.array([[6, 3],
              [2, 4]])

B = np.array([42, 32])
```

接下来，下面的脚本使用 NumPy 模块中 linalg 子模块的 inv() 方法来求矩阵 A 的逆。

# 脚本 11：

```python
A_inv = np.linalg.inv(A)
print(A_inv)
```

# 输出：

```
[[0.22222222 -0.16666667]
 [-0.11111111  0.33333333]]
```

最后，下面的脚本计算矩阵 A 的逆与矩阵 B（在我们的例子中是一个向量）的点积。

# 脚本 12：

```python
X = np.dot(A_inv, B)
print(X)
```

# 输出：

[4. 6.]

输出显示，在我们的线性方程组中，未知变量 x 和 y 的值分别为 4 和 6。你可以将这些值代入上述方程，看看是否得到正确的答案。

# 延伸阅读 – NumPy 基础

1.  查看[官方文档](https://bit.ly/3oJRx E3)以了解更多关于 NumPy 的信息。
2.  要了解更多关于 linalg 子模块的信息，[请查看此链接](https://bit.ly/3GsIIF1)。

# 动手实践 – 练习

现在，轮到你了。按照**以下练习**中的说明操作，以检查你对 NumPy 算术和线性代数功能的理解。这些问题的答案在本书末尾给出。

# 练习 5.1

**问题 1：**

如何找到两个 numpy 数组 A 和 B 之间的点积？

- A. numpy.dot(A,B)
- B. A.dot(B)
- C. A 和 B 都可以
- D. 以上都不对

**问题 2：**

如何找到矩阵 A 的行列式？

- A. numpy.linalg.det(A)
- B. numpy.det(A)
- C. linalg.det(A)
- D. 以上都可以

**问题 3：**

如何找到 NumPy 数组中某个元素的正弦值？

- A. numpy.sine()
- B. numpy.sin()
- C. numpy.linalg.sin()
- D. 以上都不对

# 练习 5.2

求解以下三个线性方程组，并找出变量 x、y 和 z 的值：

```
3x + 4y + 2z = 17
5x + 2y + 3z = 23
4x + 3y + 2z = 19
```

# 6

## 使用 NumPy 实现深度神经网络

在本章中，你将简要学习不同类型神经网络背后的理论。你将学习一个简单的全连接神经网络（DNN）、一个卷积神经网络（CNN）、一个循环神经网络（RNN）和 LSTM（一种循环神经网络）。

在第 9、10 和 11 章中，你将看到深度神经网络在自然语言处理中的实际应用。

## 6.1. 单输出神经网络

在本节中，你将从头开始实现一个具有单个输出的全连接神经网络。此外，你将学习如何找到一个非线性边界来分隔两个类别。

让我们首先定义我们的数据集：

# 脚本 1：

```python
from sklearn import datasets
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline

np.random.seed(0)
X, y = datasets.make_moons(100, noise=0.10)
x1 = X[:,0]
x2 = X[:,1]

plt.figure(figsize=(10,7))
plt.scatter(x1, x2, c=y, cmap=plt.cm.coolwarm)
```

# 输出：

![](img/d515858b333b77a8a1f85849ae4f6b06_333_0.png)

我们的数据集有 100 条记录，包含两个特征和一个输出。你需要重塑输出，使其具有与输入特征相同的结构。

# 脚本 2：

```python
y = y.reshape(y.shape[0],1)
```

我们现在可以检查输入特征和输出标签的形状。

# 脚本 3：

```python
print(X.shape)
print(y.shape)
```

# 输出：

(100, 2)
(100, 1)

在继续之前，让我们定义神经网络的结构。我们的神经网络将如下所示：

![](img/d511858b333b77a8a1f85849ae4f6b06_336_0.png)

在一个神经网络中，我们有一个输入层、一个或多个隐藏层和一个输出层。在我们的神经网络中，输入层有两个节点（因为输入有两个特征），一个隐藏层有四个节点，一个输出层有一个节点，因为我们正在进行二分类。隐藏层的数量和每个隐藏层的神经元数量取决于你。

在上面的神经网络中，x1 和 x2 是输入特征，ao 是网络的输出。这里，我们唯一能控制的是权重 w1, w2, w3, ... w12。其思想是找到权重的值，使得预测输出（本例中为 ao）与实际输出（标签）之间的差异是最小的。

神经网络的工作分为两个步骤：

1.  前向传播
2.  反向传播

我将结合我们的神经网络来解释这两个步骤。

## 6.1.1. 前向传播

在前向传播步骤中，会生成神经网络的最终输出。那么，让我们尝试找出我们神经网络的最终输出。

在我们的神经网络中，我们将首先找到 zh1 的值，其计算方式如下：

```
zh1 = x1w1 + x2w2 + b ---------- (1)
```

使用 zh1，我们可以找到 ah1 的值，即：

```
ah1 = sigmoid(zh1) ---------- (2)
```

同样地，你可以找到 ah2、ah3 和 ah4 的值。

要找到 zo 的值，你可以使用以下公式：

```
zo = ah1w9 + ah2w10 + ah3w11 + ah4w12 ---------- (3)
```

最后，要找到神经网络的输出 ao，请使用以下公式：

```
ao = sigmoid(zo) ---------- (4)
```

## 6.1.2. 反向传播

反向传播的目的是通过找到权重的最佳值来最小化总体损失。本节我们将使用的损失函数是均方误差，在我们的例子中表示为：

$$J = \frac{1}{m} \sum_{i=1}^{m} (ao_i - y_i)^2$$

这里，ao 是我们神经网络的预测输出，y 是实际输出。

我们的权重分为两部分。我们有连接输入特征到隐藏层的权重，以及连接隐藏层到输出节点的权重。我们将连接输入到隐藏层的权重统称为 wh（w1, w2, w3 ... w8），将连接隐藏层到输出的权重称为 wo（w9, w10, w11, w12）。

反向传播将包含两个阶段。在第一阶段，我们将找到 dcost_dwo（它指的是总代价相对于 wo（输出层权重）的导数）。根据链式法则，dcost_dwo 可以表示为 dcost_dao * dao_dzo * dzo_dwo 的乘积。（这里的 d 指的是导数。）数学上表示为：

```
dcost_dwo = dcost_dao * dao_dzo * dzo_dwo ------ (5)
dcost_dao = 1/m (ao – y) ------- (6)
dao_dzo = sigmoid(zo) * (1 – sigmoid(zo)) ------- (7)
dzo_dwo = ah.T ------ 8
```

同样地，你可以找到代价相对于输出层偏置的导数，即 dcost_dbo，其表示为：

```
dcost_dbo = dcost_dao * dao_dzo
```

将方程 6、7 和 8 代入方程 5，我们可以得到代价相对于输出权重的导数。

下一步是找到代价相对于隐藏层权重 wh 和偏置 bh 的导数。让我们首先找到代价相对于隐藏层权重的导数：

```
dcost_dwh = dcost_dah * dah_dzh * dzh_dwh ..... (9)
dcost_dah = dcost_dao * dao_dzo * dzo_dah ....... (10)
```

dcost_dao 和 dao_dzo 的值可以分别从方程 6 和 7 计算得出。dzo_dah 的值表示为：

```
dzo_dah = wo.T ...... (11)
```

将方程 6、7 和 11 的值代入方程 11，你可以得到方程 10 的值。

接下来，让我们找到 dah_dzh 的值：

```
dah_dzh = sigmoid(zh)*(1-sigmoid(zh) ..... (12)
并且，
dzh_dwh = X.T (13)
```

在方程 9 中使用方程 10、12 和 13，你可以找到 dcost_dwh 的值。

最后，你可以更新输出层和隐藏层的权重，如下所示：

```
wo = wo – (lr * dcost_dwo)
wh = wh – (lr * dcost_dwh)
```

在上面的方程中，*wo* 指的是输出层中的所有权重，而 *wh* 指的是隐藏层中的权重。

## 6.1.3. 使用 NumPy 库实现

在本节中，你将从零开始用 Python 实现我们之前看到的神经网络。让我们定义一个函数来定义参数：

# 脚本 4：

```
def define_parameters(weights):
    weight_list = []
    bias_list = []
    for i in range(len(weights) - 1):
        w = np.random.randn(weights[i], weights[i+1])
        b = np.random.randn()
        weight_list.append(w)
        bias_list.append(b)
    return weight_list, bias_list
```

现在，由于我们有多组权重，定义的参数函数将返回连接输入和隐藏层以及隐藏和输出层的权重列表。

接下来，我们定义 sigmoid 函数及其导数：

# 脚本 5：

```
def sigmoid(x):
    return 1/(1+np.exp(-x))
```

# 脚本 6：

```
def sigmoid_der(x):
    return sigmoid(x)*(1-sigmoid(x))
```

算法的前向传播部分由 **prediction()** 方法实现，如下所示：

# 脚本 7：

```
def predictions(w, b, X):
    zh = np.dot(X, w[0]) + b[0]
    ah = sigmoid(zh)

    zo = np.dot(ah, w[1]) + b[1]
    ao = sigmoid(zo)
    return ao
```

以下脚本定义了代价函数：

# 脚本 8：

```
def find_cost(ao,y):
    m = y.shape[0]
    total_cost = (1/m) * np.sum(np.square(ao - y))
    return total_cost
```

最后，为了实现反向传播，我们定义一个 **find_derivatives()** 函数，如下所示：

# 脚本 9：

```
def find_derivatives(w, b, X):
    zh = np.dot(X,w[0]) + b[0]
    ah = sigmoid(zh)

    zo = np.dot(ah, w[1]) + b[1]
    ao = sigmoid(zo)

    # 反向传播阶段 1
    m = y.shape[0]
    dcost_dao = (1/m)*(ao-y)
    dao_dzo = sigmoid_der(zo)
    dzo_dwo = ah.T

    dwo = np.dot(dzo_dwo, dcost_dao * dao_dzo)
    dbo = np.sum(dcost_dao * dao_dzo)
    # 反向传播阶段 2

    # dcost_wh = dcost_dah * dah_dzh * dzh_dwh
    # dcost_dah = dcost_dzo * dzo_dah

    dcost_dzo = dcost_dao * dao_dzo
    dzo_dah = w[1].T

    dcost_dah = np.dot(dcost_dzo, dzo_dah)

    dah_dzh = sigmoid_der(zh)
    dzh_dwh = X.T
    dwh = np.dot(dzh_dwh, dah_dzh * dcost_dah)
    dbh = np.sum(dah_dzh * dcost_dah)

    return dwh, dbh, dwo, dbo
```

为了通过减去梯度来更新权重，我们定义了 **update_weights()** 函数。

# 脚本 10：

```
def update_weights(w,b,dwh, dbh, dwo, dbo, lr):
    w[0] = w[0] - lr * dwh
    w[1] = w[1] - lr * dwo

    b[0] = b[0] - lr * dbh
    b[1] = b[1] - lr * dbo

    return w, b
```

以下是 **my_neural_network** 类，它通过实现前向传播和反向传播步骤来训练神经网络。

# 脚本 11：

```
def my_neural_network(X, y, lr, epochs):
    error_list = []
    input_len = X.shape[1]
    output_len = y.shape[1]
    w,b = define_parameters([input_len, 4, output_len])

    for i in range(epochs):
        ao = predictions(w, b, X)
        cost = find_cost(ao, y)
        error_list.append(cost)
        dwh, dbh, dwo, dbo = find_derivatives (w, b, X)
        w, b = update_weights(w, b, dwh, dbh, dwo, dbo, lr)
        if i % 50 == 0 :
            print(cost)

    return w, b, error_list
```

现在让我们训练我们的神经网络，看看误差是如何减小的：

# 脚本 12：

```
lr = 0.5
epochs = 2000
w, b, error_list = my_neural_network(X,y,lr,epochs)
```

# 输出：

```
0.1980211046202944
0.14097327813016874
0.1199356196746553
0.10996149384567079
0.1046354602995857
0.10125014770369335
0.09877988582294377
0.09681954900387213
0.09519153134310644
0.09380667924462933
0.09261322597192048
0.09157694024355723
0.09067287831113126
0.0898816633148205
0.08918762513676567
0.08857775866745798

0.0880410781190082
0.08756818639880107
0.08715097414153263
0.08678240229725143
0.08645634002244419
0.08616743928189777
0.08591103380363199
0.08568305442008338
0.0854799559120146
0.08529865252129894
0.08513646055443663
0.08499104719247362
0.08486038495701591
0.08474271141085092
0.08463649370001301
0.08454039753494193
0.08445326019470517
0.08437406713419247
0.08430193178325884
0.08423607814745766
0.0841758258488823
0.08412057727921075
0.08406980657236514
0.08402305013908634
```

在输出中，你可以看到误差在减小。让我们在图上绘制误差值：

# 脚本 13：

```
plt.plot(error_list)
```

# 输出：

![](img/d515858b333b77a8a1f85849ae4f6b06_352_0.png)

你可以看到误差随着每个 epoch 的增加而减小。

从零开始用 Python 实现一个具有单个输出的神经网络的过程与逻辑回归非常相似。然而，在这种情况下，我们必须更新两组权重，一组在隐藏层，一组在输出层。

## 6.2. 多输出神经网络

在上一节中，你进行了二元分类，预测一个点是红色还是蓝色。然而，在大多数现实世界的应用中，你需要在两个以上的对象之间进行分类。例如，你可能会得到一张图像，你必须猜测图像中的单个数字。在这种情况下，可能的输出数量将是0–9 = 10。具有两个以上可能输出的问题类型被称为多类分类问题。

要实现多类分类问题，你必须在具有单个输出的神经网络中进行三项更改。更改如下：

- 1. 输出层中的节点数量应等于可能的输出数量。
- 2. 最终输出层应使用Softmax激活函数。
- 3. 为了减少成本，应使用负对数似然函数作为损失函数。

我们不会在本章中详细介绍Softmax和负对数似然函数。这里有一篇非常好的博客来理解Softmax函数：[https://bit.ly/3dXPWSY](https://bit.ly/3dXPWSY)

这里还有一篇非常好的博客来理解负对数似然：[https://bit.ly/2BYlOc7](https://bit.ly/2BYlOc7)

在本节中，我们将开发一个具有三个可能输出的神经网络。让我们首先为此创建数据集。

执行以下脚本：

# 脚本 14：

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

cat1 = np.random.randn(800, 2) + np.array([0, -3])
cat2 = np.random.randn(800, 2) + np.array([3, 3])
cat3 = np.random.randn(800, 2) + np.array([-3, 3])

X = np.vstack([cat1, cat2, cat3])

labels = np.array([0]*800 + [1]*800 + [2]*800)

y = np.zeros((2400, 3))

for i in range(2400):
    y[i, labels[i]] = 1
```

让我们检查一下数据集的形状。

# 脚本 15：

```python
print(X.shape)
print(y.shape)
```

# 输出：

```
(2400, 2)
(2400, 3)
```

输出显示我们的数据集中有2,400条记录。输入包含两个特征，输出包含三个可能的标签。（输出中的每一行包含三列，每列对应一个标签。）

接下来，我们将绘制数据集以查看这三个类别：

# 脚本 16：

```python
x1 = X[:,0]
x2 = X[:,1]

plt.figure(figsize=(10,7))
plt.scatter(x1, x2, c= y, cmap=plt.cm.coolwarm)
```

# 输出：

```
<matplotlib.collections.PathCollection at 0x7f289391fe48>
```

![](img/d515858b333b77a8a1f85849ae4f6b06_358_0.png)

从输出中，你可以看到我们的数据集记录可以用红色、绿色或蓝色点表示，这意味着我们在输出中有三个可能的标签。此外，这些标签不能用一条直线分开。因此，我们将使用具有多个输出的神经网络。神经网络的架构将如下所示：

![](img/d515858b333b77a8a1f85849ae4f6b06_359_0.png)

你可以看到这个神经网络与我们之前看到的神经网络非常相似。只是现在我们在输出中有三个节点，因此输出层中有更多的权重。让我们看看上述神经网络的前向传播过程：

## 6.2.1. 前向传播

让我们简要回顾一下具有多个步骤的神经网络的前向传播步骤。为了计算zh1的值，使用以下方程：

```
zh1 = x1w1 + x2w2 + b ---------- (14)
```

使用zh1，我们可以找到ah1的值，即：

```
ah1 = sigmoid(zh1) ---------- (15)
```

同样，你可以找到ah2、ah3和ah4的值。

要找到zo的值，你可以使用以下公式：

```
zo1 = ah1w9 + ah2w10 + ah3w11 + ah4w12 --------- (16)
```

同样，你可以计算zo2和zo3的值。输出将是一个[3,1]形式的向量。这个向量将被传递给Softmax函数，该函数也返回一个[3,1]的向量，这将是我们的最终输出ao。因此，

```
ao = softmax(vector [zo]) ---------- (17)
```

## 6.2.2. 反向传播

在反向传播步骤中，你必须找到代价函数相对于不同层中权重的导数。让我们首先找到dcost_dwo：

```
dcost_dwo = dcost_dzo * dzo_dwo ------ (18)
```

负对数似然函数相对于zo向量中值的导数是：

```
dcost_dzo = ao – y --------- (19)
```

在方程19中，y是实际输出。类似地，我们可以找到dzo_dwo，如下所示：

```
dzo_dwo = ah.T ----- (20)
```

将方程19和20代入方程18，你可以得到代价相对于输出层权重wo的导数。

类似地，dcost_dbo等于：

```
dcost_dbo = dcost_dzo ---- (21)
```

接下来，我们需要找到dcost_dwh，其给出为：

```
dcost_dwh = dcost_dah* dah_dzh * dzh_dwh ------ (22)

dcost_dah = dcost_dzo * dzo_dah ---- (23)

dzo_dah = wo.T -------- (24)
```

将方程19和24的值代入方程23，你可以得到dcost_dah的值。

接下来，

```
dah_dzh = sigmoid(zh) * (1- sigmoid(zh) ------- (25)

dzh_dwh = ah.T ------------ (26)
```

将方程23、25和26的值代入方程22，你可以找到dcost_dwh的值。

最后，如前所述，你可以更新输出层和隐藏层的权重，如下所示：

```
wo = wo – (lr * dcost_dwo)

wh = wh – (lr * dcost_dwh)
```

在上述方程中，wo指的是输出层中的所有权重，而wh指的是隐藏层中的权重。

## 6.2.3. 使用NumPy库实现

现在让我们看看使用NumPy库实现具有多个输出的神经网络：

# 脚本 17：

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

cat1 = np.random.randn(800, 2) + np.array([0, -3])
cat2 = np.random.randn(800, 2) + np.array([3, 3])
cat3 = np.random.randn(800, 2) + np.array([-3, 3])

X = np.vstack([cat1, cat2, cat3])

labels = np.array([0]*800 + [1]*800 + [2]*800)

y = np.zeros((2400, 3))

for i in range(2400):
    y[i, labels[i]] = 1

def define_parameters(weights):
    weight_list = []
    bias_list = []
    for i in range(len(weights) - 1):
        w = np.random.randn(weights[i], weights[i+1])
        b = np.random.randn()
        weight_list.append(w)
        bias_list.append(b)
    return weight_list, bias_list

def softmax(X):
    expX = np.exp(X)
    return expX / expX.sum(axis=1, keepdims=True)

def sigmoid(x):
    return 1/(1+np.exp(-x))
def sigmoid_der(x):
    return sigmoid(x)*(1-sigmoid(x))

def predictions(w, b, X):
    zh = np.dot(X,w[0]) + b[0]
    ah = sigmoid(zh)
    zo = np.dot(ah, w[1]) + b[1]
    ao = softmax(zo)
    return ao

def find_cost(ao,y):
    total_cost = np.sum(-y * np.log(ao))
    return total_cost

def find_derivatives(w, b, X):
    zh = np.dot(X,w[0]) + b[0]
    ah = sigmoid(zh)
    zo = np.dot(ah, w[1]) + b[1]
    ao = softmax(zo)

    # 反向传播阶段 1
    dcost_dzo = (ao-y)
    dzo_dwo = ah.T
    dwo= np.dot(dzo_dwo, dcost_dzo)
    dbo = np.sum(dcost_dzo)

    # 反向传播阶段 2
    # dcost_wh = dcost_dah * dah_dzh * dzh_dwh
    # dcost_dah = dcost_dzo * dzo_dah
    dzo_dah = w[1].T
    dcost_dah = np.dot(dcost_dzo, dzo_dah)
    dah_dzh = sigmoid_der(zh)
    dzh_dwh = X.T
    dwh = np.dot(dzh_dwh, dah_dzh * dcost_dah)
    dbh = np.sum(dah_dzh * dcost_dah)

    return dwh, dbh, dwo, dbo

def update_weights(w,b,dwh, dbh, dwo, dbo, lr):
    w[0] = w[0] - lr * dwh
    w[1] = w[1] - lr * dwo
    b[0] = b[0] - lr * dbh
    b[1] = b[1] - lr * dbo
    return w, b

def my_multiout_neural_network(X, y, lr, epochs):
    error_list = []
    input_len = X.shape[1]
    output_len = y.shape[1]
    w,b = define_parameters([input_len, 4, output_len])

    for i in range(epochs):
        ao = predictions(w, b, X)
        cost = find_cost(ao, y)
        error_list.append(cost)
        dwh, dbh, dwo, dbo = find_derivatives (w, b, X)
        w, b = update_weights(w, b, dwh, dbh, dwo, dbo, lr)
        if i % 50 == 0 :
            print(cost)

    return w, b, error_list

lr = 0.0005
epochs = 1000
w, b, error_list = my_multiout_neural_network(X,y,lr,epochs)
```

# 输出：

```
4921.784443712775
115.05275654791413
60.7093977747567
43.422649664931626
34.88864651152795
29.785198170132094
26.38081266811703
23.942717399078127
22.107134982438154
20.67281284937415
19.519299319106253
18.570055076513714
17.774096074967886
17.09614091195548
16.51099321192574
16.000176100360964
15.549830828069574
15.149357906344129
14.790511529599819
14.466780088357714
```

输出显示误差正在减小。由于权重是随机初始化的，你可能会得到略有不同的误差值。让我们绘制误差随训练轮次变化的曲线：

# 脚本 18：

```
plt.plot(error_list)
```

# 输出：

```
[<matplotlib.lines.Line2D at 0x7f2893892908>]
```

![](img/d515858b333b77a8a1f85849ae4f6b06_367_0.png)

你可以看到误差最初下降很快，然后变得非常缓慢。

在本章中，你了解了如何使用 NumPy 库从零开始实现一个**人工神经网络**，这是各种高级人工智能应用的基础。从下一章开始，你将接触 Pandas，这是一个在数据操作、可视化和分析方面极其有用的库。

# 延伸阅读 – NumPy 基础

- 1. 查看官方文档 ([https://bit.ly/3oJRxE3](https://bit.ly/3oJRxE3)) 以了解更多关于 NumPy 的信息。
- 2. 你可以在[此链接](https://bit.ly/2SMpztU)了解更多关于神经网络和深度学习的内容。

# 动手实践 – 练习

现在，轮到你了。请按照**以下练习**中的说明，检查你对使用 NumPy 实现神经网络的理解。这些问题的答案在本书末尾给出。

# 练习 6.1

## 问题 1：

在一个具有三个输入特征、一个包含五个节点的隐藏层和一个具有三个可能值的输出层的神经网络中，连接输入层到隐藏层的权重维度是多少？请记住，输入数据的维度是 (m,3)，其中 m 是记录的数量。

- A. [5,3]
- B. [3,5]
- C. [4,5]
- D. [5,4]

## 问题 2：

在多分类问题中，你在输出层使用哪种激活函数？

- A. Sigmoid
- B. 负对数似然
- C. Relu
- D. Softmax

## 问题 3：

具有隐藏层的神经网络能够找到：

- A. 线性边界
- B. 非线性边界
- C. 以上所有
- D. 以上都不是

# 练习 6.2

尝试使用 Python 中的 NumPy 库，从零开始实现一个多分类神经网络，对以下具有三个类别的数据集进行分类：

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

cat1 = np.random.randn(800, 2) + np.array([0, -2])
cat2 = np.random.randn(800, 2) + np.array([2, 2])
cat3 = np.random.randn(800, 2) + np.array([-3, -3])

X = np.vstack([cat1, cat2, cat3])

labels = np.array([0]*800 + [1]*800 + [2]*800)

y = np.zeros((2400, 3))

for i in range(2400):
    y[i, labels[i]] = 1

x1 = X[:, 0]
x2 = X[:, 1]

plt.figure(figsize=(10, 7))
plt.scatter(x1, x2, c=y, cmap=plt.cm.coolwarm)
```

![](img/d515858b333b77a8a1f85849ae4f6b06_371_0.png)

# 附录：使用 Jupyter Notebook

本书中的所有脚本都通过 Anaconda 附带的 Jupyter Notebook 或通过 Colab 环境执行，后者包含其自己的类 Jupyter Notebook 界面。因此，简要概述一下 Jupyter Notebook 是有意义的。

在第 1 章中，你已经了解了如何使用 Anaconda 中的 Jupyter Notebook 运行一个非常基本的脚本。在本节中，你将看到 Jupyter Notebook 的一些其他常见功能。

# 创建新笔记本

创建新的 Python Jupyter 笔记本有两种主要方式。

- 1. 从 Jupyter 笔记本的主页，点击右上角的 **New** 按钮，然后选择 *Python 3*，如下图所示。

![](img/d515858b333b77a8a1f85849ae4f6b06_373_0.png)

- 2. 如果你已经打开了一个 Jupyter 笔记本，并且想创建一个新的 Jupyter 笔记本，请从顶部菜单中选择 "File - > New Notebook"。以下是操作截图。

# 测试笔记本

上次检查点：一分钟前（未保存的更改）

- 文件
- 编辑
- 查看
- 插入
- 单元格
- 内核
- 小部件
- 帮助

- 新建笔记本
- 打开...
- 创建副本...
- 另存为...
- 重命名...
- 保存并检查点 (Ctrl-S)
- 恢复到检查点
- 打印预览
- 下载为
- 受信任的笔记本
- 关闭并停止

# 重命名笔记本

要重命名新的 Jupyter 笔记本，请点击笔记本左上角的 Jupyter 笔记本名称。将出现一个对话框，其中包含你的 Jupyter 笔记本的旧名称，如下所示（Jupyter 笔记本的默认名称将是“Untitled”）。在这里，你可以为你的 Jupyter 笔记本输入一个新名称。

![](img/d515858b333b77a8a1f85849ae4f6b06_375_0.png)

# 在单元格中运行脚本

要在单元格内运行脚本，请选择该单元格，然后按键盘上的“CTRL + Enter”。你的脚本将执行。但是，当前单元格执行后不会自动创建新单元格。

![](img/d515858b333b77a8a1f85849ae4f6b06_376_0.png)

如果你想在执行单元格时自动创建一个新单元格，可以选择一个单元格并使用“SHIFT + ENTER”或“ALT + ENTER”执行它。你会看到当前单元格被执行，并且自动创建了一个新单元格，如下所示：

![](img/d515858b333b77a8a1f85849ae4f6b06_376_1.png)

你也可以通过选择一个单元格，然后点击顶部菜单中的 **Run** 选项来运行单元格，如下所示。

![](img/d515858b333b77a8a1f85849ae4f6b06_377_0.png)

# 添加新单元格

顶部菜单中的加号“+”符号允许你在当前选定的单元格下方添加一个新单元格。这里有一个例子。

![](img/d515858b333b77a8a1f85849ae4f6b06_378_0.png)

你也可以通过顶部菜单 *Insert* 选项中的 *Insert Cell Above* 和 *Insert Cell Below* 命令，在任何选定单元格的上方或下方插入单元格，如下所示：

![](img/d515858b333b77a8a1f85849ae4f6b06_378_1.png)

# 删除单元格

要删除单元格，只需选择该单元格，然后点击 Jupyter 笔记本顶部菜单中的剪刀图标，如下图所示。

![](img/d515858b333b77a8a1f85849ae4f6b06_379_0.png)

# 上下移动单元格

要向下移动单元格，请选择一个单元格，然后点击向下箭头。这里有一个例子。这里，单元格 2 被向下移动了一个位置。

![](img/d515858b333b77a8a1f85849ae4f6b06_380_0.png)

在输出中，你可以看到单元格 2 现在位于单元格 3 的下方。

![](img/d515858b333b77a8a1f85849ae4f6b06_380_1.png)

同样，你可以点击向上箭头来向上移动单元格。

# 杂项内核选项

要查看杂项内核选项，请点击顶部菜单中的 *Kernel* 按钮。将出现一个下拉列表，你可以在其中看到与中断、重启、重新连接和关闭用于运行脚本的内核相关的选项。点击“Restart & Run”将重启内核并再次运行所有单元格。

![](img/d515858b333b77a8a1f85849ae4f6b06_381_0.png)

# 杂项单元格选项

点击顶部菜单中的 Cell 按钮，会显示与在 Jupyter 笔记本中运行特定单元格相关的选项位置。请参考以下截图。

![](img/d515858b333b77a8a1f85849ae4f6b06_382_0.png)

# 在 Jupyter Notebook 中编写 Markdown

除了编写 Python 脚本，你还可以在 Jupyter 笔记本中编写 markdown 内容。为此，你必须首先选择要添加 markdown 内容的单元格，然后从下拉列表中选择 *Markdown* 选项，如下图所示。

![](img/d515858b333b77a8a1f85849ae4f6b06_383_0.png)

接下来，你需要在 markdown 单元格中输入 markdown 内容。例如，在以下截图中，将 markdown 内容 h2 级标题添加到了第三个单元格。

# 这是一个二级标题

当你运行上述脚本中的第3个单元格时，你将看到编译后的Markdown内容，如下所示：

```
In [3]: print("This is another cell")
This is another cell

In [4]: print("hello from ai-sciences. Good job.")
hello from ai-sciences. Good job.
```

# 这是一个二级标题

```
In [ ]: |
```

# 下载 Jupyter Notebooks

要下载 Jupyter notebook，请从顶部菜单中点击“File -> Download as”选项。你可以将 Jupyter notebooks 下载为多种格式，例如 HTML、PDF、Python Notebook (ipynb) 等。

![](img/d515858b333b77a8a1f85849ae4f6b06_385_0.png)

# 上传现有笔记本

同样，你可以将现有的笔记本上传到 Anaconda Jupyter。为此，你需要点击 Jupyter 主仪表板上的 *Upload* 按钮。请参考下面的截图。

![](img/d515858b333b77a8a1f85849ae4f6b06_386_0.png)

# 练习解答

# 练习 1.1

**问题 1**

当你想重复执行一段代码特定次数时，应该使用哪种迭代方式？

- A. For 循环
- B. While 循环
- C. A 和 B 都可以
- D. 以上都不是

**答案：A**

**问题 2**

在 Python 中，一个函数最多可以返回多少个值？

- A. 单个值
- B. 两个值
- C. 超过两个值
- D. 无

**答案：C**

**问题 3**

Python 支持以下哪些成员运算符？

- A. In
- B. Out
- C. Not In
- D. A 和 C 都支持

**答案：D**

# 练习 1.2

使用 while 循环打印整数 9 的乘法表：

```
j=1
while j< 11:
    print("9 x "+str(j)+ " = "+ str(9*j))
    j=j+1
```

# 练习 2.1

**问题 1：**

要生成一个 4 行 4 列的单位矩阵，可以使用以下哪个函数？

- A. np.identity(4,4)
- B. np.id(4,4)
- C. np.eye(4,4)
- D. 以上所有

**答案：C**

**问题 2：**

要从二维 NumPy 数组中删除一列，delete 方法的 axis 属性值应设置为：

- A. 0
- B. 1
- C. column_number
- D. 以上所有

**答案：B**

**问题 3：**

如何使用 NumPy 创建数字 4,7,10,13,16 的数组？

- A. np.arange(3, 16, 3)
- B. np.arange(4, 16, 3)
- C. np.arange(4, 15,3)
- D. 以上都不是

**答案：D**

# 练习 2.2

创建一个 5 行 4 列的随机 NumPy 数组。

# 解答：

```
import numpy as np
uniform_random = np.random.rand(4, 5)
print(uniform_random)
```

# 练习 3.1

**问题 1：**

哪个函数用于将多维 NumPy 数组转换为一维扁平数组？

- A. np.reshape(0)
- B. np.reshape(-1)
- C. np.reshape(1)
- D. 以上都不是

**答案：B**

**问题 2：**

哪个函数用于将 NumPy 数组保存为文本格式？

- A. np.savetxt()
- B. np.saveText()
- C. np.saveTxt()
- D. np.savetxt()

**答案：D**

**问题 3：**

要对 NumPy 数组进行降序排序，可以使用以下哪个函数？

- A. np.flipud(np.sort(my_array))
- B. np.sort(np.flip(my_array))
- C. np.sort()
- D. np.flip()

**答案：A**

# 练习 3.2

创建一个 4 行 5 列的随机 NumPy 数组。然后，使用数组索引和切片，显示从第 3 行到末尾、第 2 列到末尾的元素。

# 解答：

```
uniform_random = np.random.rand(4, 5)
print(uniform_random)
print("Result")
print(uniform_random[2:,1:])
```

# 练习 4.1

**问题 1：**

哪个函数用于计算二维 NumPy 数组各列的平均值？

- A. np.mean(my_array, axis = 0)
- B. np.mean(my_array, axis = 1)
- C. np.mean(my_array, axis = 'col')
- D. np.mean(my_array, axis = 'c')

**答案：B**

**问题 2：**

哪个函数用于查找 NumPy 数组中每个唯一项的频率？

- A. np.unique(my_array, return_counts=1)
- B. np.unique(my_array, return_freq=1)
- C. np.unique(my_array, return_counts=True)
- D. np.unique(my_array, return_freq=True)

**答案：C**

**问题 3：**

以下哪个函数可用于将 CSV 文件加载到 NumPy 数组中？

- A. genfromtxt()
- B. loadtxt()
- C. loadtxt()
- D. genfromcsv()

**答案：A**

# 练习 4.2

生成一个形状为 5 x 7 的 NumPy 数组，包含 1 到 50 之间的随机整数。计算各列和各行的平均值、中位数、最小值和最大值。

# 解答：

```
import numpy as np
my_array = np.random.randint(1,50, size = (5,7))

print("Original")
print(my_array)

print("mean:")
print(np.mean(my_array, axis = 1))
print(np.mean(my_array, axis = 0))

print("median:")
print(np.median(my_array, axis = 1))
print(np.median(my_array, axis = 0))

print("min:")
print(np.amin(my_array, axis = 1))
print(np.amin(my_array, axis = 0))

print("max:")
print(np.amax(my_array, axis = 1))
print(np.amax(my_array, axis = 0))
```

# 练习 5.1

**问题 1：**

如何计算两个 numpy 数组 A 和 B 之间的点积？

- A. numpy.dot(A,B)
- B. A.dot(B)
- C. A 和 B 都可以
- D. 以上都不是

**答案：C**

**问题 2：**

如何计算矩阵 A 的行列式？

- A. numpy.linalg.det(A)
- B. numpy.det(A)
- C. linalg.det(A)
- D. 以上所有

**答案：A**

**问题 3：**

如何计算 NumPy 数组中某个元素的正弦值？

- A. numpy.sine()
- B. numpy.sin()
- C. numpy.linalg.sin()
- D. 以上都不是

**答案：B**

# 练习 5.2

求解以下三个线性方程组，并找出变量 x、y 和 z 的值：

```
3x + 4y + 2z = 17
5x + 2y + 3z = 23
4x + 3y + 2z = 19
```

# 解答：

```
import numpy as np

A = np.array([[3, 4, 2],
              [5, 2, 3],
              [4, 3, 2]])

B = np.array([17, 23, 19])

X = np.linalg.inv(A).dot(B)
print(X)
```

# 练习 6.1

**问题 1：**

在一个具有三个输入特征、一个包含五个节点的隐藏层和一个具有三个可能值的输出层的神经网络中，连接输入到隐藏层的权重维度是多少？请记住，输入数据的维度是 (m,3)，其中 m 是记录数。

- A. [5,3]
- B. [3,5]
- C. [4,5]
- D. [5,4]

**答案：B**

**问题 2：**

在多类分类问题中，你在输出层使用哪种激活函数？

- A. Sigmoid
- B. 负对数似然
- C. Relu
- D. Softmax

**答案：D**

**问题 3：**

具有隐藏层的神经网络能够找到：

- A. 线性边界
- B. 非线性边界
- C. 以上所有
- D. 以上都不是

**答案：C**

# 练习 6.2

尝试使用 Python 中的 NumPy 库，从头实现一个多类分类神经网络，对以下具有三个类别的数据集进行分类：

```
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

cat1 = np.random.randn(800, 2) + np.array([0, -2])
cat2 = np.random.randn(800, 2) + np.array([2, 2])
cat3 = np.random.randn(800, 2) + np.array([-3, -3])

X = np.vstack([cat1, cat2, cat3])

labels = np.array([0]*800 + [1]*800 + [2]*800)

y = np.zeros((2400, 3))

for i in range(2400):
    y[i, labels[i]] = 1

x1 = X[:,0]
x2 = X[:,1]

plt.figure(figsize=(10,7))
plt.scatter(x1, x2, c= y, cmap=plt.cm.coolwarm)
```

![](img/d515858b333b77a8a1f85849ae4f6b06_408_0.png)

# 解答：

```
def define_parameters(weights):
    weight_list = []
    bias_list = []
    for i in range(len(weights) - 1):
        w = np.random.randn(weights[i], weights[i+1])
        b = np.random.randn()
        weight_list.append(w)
        bias_list.append(b)
    return weight_list, bias_list

def softmax(X):
    expX = np.exp(X)
    return expX / expX.sum(axis=1, keepdims=True)

def sigmoid(x):
    return 1/(1+np.exp(-x))

def sigmoid_der(x):
    return sigmoid(x)*(1-sigmoid(x))

def predictions(w, b, X):
    zh = np.dot(X,w[0]) + b[0]
    ah = sigmoid(zh)
    zo = np.dot(ah, w[1]) + b[1]
    ao = softmax(zo)
    return ao

def find_cost(ao,y):
    total_cost = np.sum(-y * np.log(ao))
    return total_cost

def find_derivatives(w, b, X):
    zh = np.dot(X,w[0]) + b[0]
    ah = sigmoid(zh)
    zo = np.dot(ah, w[1]) + b[1]
    ao = softmax(zo)
    # Backpropagation phase 1
    dcost_dzo = (ao-y)
```

```python
dzo_dwo = ah.T

dwo = np.dot(dzo_dwo, dcost_dzo)
dbo = np.sum(dcost_dzo)

# 反向传播阶段 2

# dcost_wh = dcost_dah * dah_dzh * dzh_dwh
# dcost_dah = dcost_dzo * dzo_dah

dzo_dah = w[1].T

dcost_dah = np.dot(dcost_dzo, dzo_dah)

dah_dzh = sigmoid_der(zh)
dzh_dwh = X.T
dwh = np.dot(dzh_dwh, dah_dzh * dcost_dah)
dbh = np.sum(dah_dzh * dcost_dah)

return dwh, dbh, dwo, dbo

def update_weights(w, b, dwh, dbh, dwo, dbo, lr):
    w[0] = w[0] - lr * dwh
    w[1] = w[1] - lr * dwo
    b[0] = b[0] - lr * dbh
    b[1] = b[1] - lr * dbo

    return w, b

def my_multiout_neural_network(X, y, lr, epochs):
    error_list = []
    input_len = X.shape[1]
    output_len = y.shape[1]
    w, b = define_parameters([input_len, 10, output_len])

    for i in range(epochs):
        ao = predictions(w, b, X)
        cost = find_cost(ao, y)
        error_list.append(cost)
        dwh, dbh, dwo, dbo = find_derivatives(w, b, X)
        w, b = update_weights(w, b, dwh, dbh, dwo, dbo, lr)
        if i % 50 == 0:
            print(cost)

    return w, b, error_list

lr = 0.005
epochs = 1000
w, b, error_list = my_multiout_neural_network(X, y, lr, epochs)
```

## 同系列图书

## Python 机器学习

https://bit.ly/3gcb2iG

![](img/d515858b333b77a8a1f85849ae4f6b06_411_0.png)

## Python 深度学习

https://bit.ly/3gci9Ys

![](img/d515858b333b77a8a1f85849ae4f6b06_411_1.png)

## Python 数据可视化

https://bit.ly/3wXqDJI

![](img/d515858b333b77a8a1f85849ae4f6b06_412_0.png)

## Python 数据分析

https://bit.ly/3wPYEM2

![](img/d515858b333b77a8a1f85849ae4f6b06_412_1.png)

## Python 数据预处理

https://bit.ly/3fLV3ci

![](img/d515858b333b77a8a1f85849ae4f6b06_413_0.png)

## Python 自然语言处理

https://bit.ly/3chITqm

![](img/d515858b333b77a8a1f85849ae4f6b06_413_1.png)

## 从零开始讲解 10 个机器学习项目

https://bit.ly/34KFsDk

![](img/d515858b333b77a8a1f85849ae4f6b06_414_0.png)

## Python Scikit-Learn 入门

https://bit.ly/3fPbtRf

![](img/d515858b333b77a8a1f85849ae4f6b06_414_1.png)

## Python 数据科学

https://bit.ly/3wVQ5iN

![](img/d515858b333b77a8a1f85849ae4f6b06_415_0.png)

## Python 统计学

https://bit.ly/3z27KHt

![](img/d515858b333b77a8a1f85849ae4f6b06_415_1.png)

## 如何联系我们

如果您有任何反馈，请通过发送电子邮件至 contact@aipublishing.io 告知我们。

我们非常重视您的反馈，并期待您的来信。这将有助于我们提升图书的质量。