

# 物理科学计算入门指南：Python™ 交互式计算与可视化


### 前言

本书介绍物理科学中问题的计算与建模，重点在于交互式即时计算、数据分析和有效可视化。计算建模长期以来一直是科学和工程领域成熟的实践，被视为与实验和理论并列的第三大支柱。它在广泛的行业领域中也正变得日益密不可分和不可或缺。在教育领域，计算思维——广义上被理解为使用计算方法（包括建模、抽象、符号和算法表示以及数值处理）解决问题的思维模式和技能集——正被各级教育接纳为标准组成部分，甚至是必需品。¹

来自物理教育工作者和物理教育研究的经验和证据表明，计算及其与物理学的整合有许多积极益处，包括提高学生参与度、主动学习以及改善学习成果和理解。然而，关于有效实施的教学考量和实际限制，也有充分记录的挑战。我们编写本书的目标是降低这些障碍。在内容覆盖方面，我们精心挑选了一系列主题，这些主题源自物理教育界的经验和最佳实践，既具有教学意义，也反映了学术界和工业界的当前趋势。在计算资源获取方面，我们采用了COD（按需计算）和JIT-C（即时计算）模型，几乎所有程序都是基于云的，无需安装任何软件，即可在任何机器（尤其是移动设备）上的网络浏览器中轻松访问或运行它们。运行或共享一个模拟，只需点击一下即可。我们将大多数程序设计为最小工作程序（MWP），作为有意搭建的脚手架的一部分，以帮助初学者培养计算问题解决和思维技能。MWP在教学计算建模方面是有效的。它们可以作为基础模板，用于修改、扩展或组合，以在项目和练习中进行进一步探索。

> ¹ 参见 J. M. Wing, 计算思维, *Communications of the ACM*, **49**, 33–35 (2006).

本书大致分为两部分。第一部分包括第1至4章，描述基本编程和工具，包括编程环境、Python教程、交互式计算和基础算法。第二部分包括第5至9章，重点介绍物理和数据科学基础领域中选定问题的计算建模应用，包括经典力学、现代物理、热学和复杂系统，以及当代主题，如量子计算、神经网络和机器学习，以及全球变暖和能量平衡。

材料安排如下。在第1章中，我们介绍编程和开发环境，包括Jupyter notebook——推荐的环境、其基于云的对应物Binder、一个密切的变体Colab、原生Python IDLE——集成开发和学习环境、Spyder，以及易于分享的GlowScript和Trinket。我们还描述了在线程序仓库、如何在云端访问和运行程序，以及可选的本地软件安装。第2章提供了一个交互式Python教程，涵盖基本编程元素，包括错误处理、调试和故障排除的重要方面。接下来，第3章重点介绍使用Python widgets和VPython动画库进行交互式计算和可视化的方法。还描述了关键的科学计算库，并提供了交互式示例，包括使用Sympy、Numpy、Scipy进行符号和数值计算，以及使用Numba进行优化。作为第一部分的收尾，我们在第4章介绍了常见的基础算法，如有限差分、数值积分（包括微分方程的积分）、求根和求极值，以及曲线拟合。

我们以第5章关于力和运动的内容开始第二部分，我们从教学角度介绍运动学概念，并讨论有无空气阻力的抛体运动、谐振、行星运动以及电磁场中的运动。在第6章中，我们讨论经典的耦合振荡和波传播，介绍线性系统和基本模式，为第7章中现代和量子物理中的物质波模拟做铺垫，其中我们考虑时空相对论、衍射和双缝干涉、离散量子态的形成及其可视化。我们还通过交互式量子模拟器和逐步讲解一个非平凡的实际例子——量子搜索（Grover算法）来介绍量子信息处理和量子计算。我们在第8章考虑随机过程和热物理学，如核衰变、布朗运动、热能分布和自旋系统的蒙特卡洛模拟。我们以讨论温室效应、能量平衡和全球变暖来结束本章。最后，我们在第9章讨论复杂系统，包括元胞自动机、交通建模以及非线性动力学和混沌。我们以神经网络和机器学习的介绍作为结尾，并详细描述了一个关于生命游戏的训练和预测的实例。

在背景和准备方面，没有先前编程经验的读者应从第一部分开始，重点关注交互式教程（第2章），然后学习Python库（第3章）和基础算法（第4章）。为了充分利用第二部分，读者应具备微积分基础，即使尚未学习微积分，也应已修读预备微积分课程。我们力求在解释特定模拟所需的物理概念时，使本书尽可能自成体系。即便如此，具备入门级物理学的基本理解仍大有裨益，例如熟悉运动基本概念和牛顿第二定律。我们建议在学习第6章之前，先涵盖第5章内容（不必完整学习）。其他各章节之间耦合度较低，可作为独立模块单独使用和学习。

本书核心内容的重要组成部分是每章末尾附有大量精心设计和测试的习题。大多数习题与正文中讨论的MWP（基于模型的探究式问题）紧密相关，可用于对特定问题的深入探索、项目作业或自主学习。习题的深度和难度各异，其中较具挑战性的题目以星号标记。

我们感谢施普林格·自然出版社执行编辑Susanne Filler及其团队在本项目中提供的协助和及时指导。JW感谢他在马萨诸塞大学达特茅斯分校的同事以及PICUP社区（将计算融入本科物理教学合作组织，http://gopicup.org）成员的支持与启发；也感谢无数参与研究项目或通过课程学习并以各种方式提供反馈的学生：你们对本项目的影响力远超你们的想象。最后，我们很幸运拥有家人Huihua、Kathy和Greg始终如一的鼓励、理解与耐心。谢谢你们。

美国达特茅斯
美国纳什维尔

Jay Wang
Adam Wang


# 编程环境

计算硬件已从 1950 年代的真空管计算机，发展到 1980 年代的共享大型机，再到如今计算能力远超 1990 年代超级计算机的便携式设备，发生了翻天覆地的变化。相应地，计算环境也从早期的集中式计算演变为分布式计算，从基于文本的终端界面发展到如今的图形化、基于 Web 或云的开发环境。我们简要介绍几种编程环境，并对比审视 Jupyter notebook、Colab、Spyder 等。每种环境都有其优缺点，选择往往取决于个人偏好、熟悉程度或工作流程。我们推荐使用 Jupyter notebook 环境，因为它是一个全能型环境：界面友好、易于使用、支持选择性执行代码单元格、可结合代码、图形和 LaTeX 风格文本实现自文档化，并且非常适合用于项目报告。有关程序类型和适用环境的快速概览，请参见表 1.1。

## 1.1 Jupyter Notebook 环境

我们首先介绍基于浏览器的编程环境，用于开发和运行以 .ipynb 为文件扩展名的 Jupyter notebook 程序。

### 1.1.1 Jupyter Notebook

Jupyter notebook（或简称 Jupyter）是一个基于浏览器的图形化编程开发环境（最新版本称为 JupyterLab）。它包含在一体化

表 1.1 程序类型与开发环境

| 程序类型 | 环境 | URL |
| :--- | :--- | :--- |
| Notebook (.ipynb) | Jupyter/JupyterHub | https://jupyter.org/try, https://jupyter.org/hub |
| | Binder | https://github.com/com-py/intro, https://mybinder.org |
| | Colab | https://colab.research.google.com |
| Standard (.py) | IDLE, Spyder, terminal | 在终端模式下，使用（例如 notepad++）编辑并使用命令 `python prog.py` 运行程序 https://notepad-plus-plus.org/ |
| GlowScript | GlowScript, Trinket | https://www.glowscript.org, https://trinket.io |

![](img/f1671fe7c516baaaeeac46d2008a280d_15_0.png)

诸如 Anaconda¹ 之类的软件包，或者可以自定义安装。也可以在网页上试用（见表 1.1）。还可以使用 Jupyter-Hub 远程运行 Jupyter notebook 程序（见本节末尾）。Jupyter notebook 支持多种编程语言，尽管我们将重点关注 Python。

图 1.1 展示了 Jupyter notebook 的基本布局。主屏幕有两个选项卡，分别列出文件和文件夹（来自启动 Jupyter 时指定的主目录）以及当前正在运行的程序。² 点击文件夹会打开该文件夹，点击程序会在一个单独的选项卡中启动该程序。选择一个项目会启动一组操作按钮，用于重命名、复制或删除该项目。在文件夹和文件的上方右侧，有两个标记为 `Upload` 和 `New` 的按钮。我们可以使用 `Upload` 按钮上传本地机器上的程序（或文件）。如果你想运行在其他地方找到的程序，例如本书中的程序，这会很有用。你下载它，然后上传到 Jupyter 运行。`New` 按钮会打开一个菜单，我们可以在其中创建新的程序或文件夹，或者打开一个终端窗口。我们可以使用 `Quit` 按钮关闭 Jupyter 并退出。

要从主屏幕启动程序，请点击 `tutorial`。浏览器将切换到一个新的选项卡，即程序屏幕（图 1.1，右）。下方有多个标准菜单项和图标，用于执行各种任务（将鼠标悬停在每个图标上可查看弹出描述）。`help` 菜单非常方便，它会带我们到外部链接以了解更多关于某个主题的信息。

下方的主要工作区显示代码或 markdown 单元格。当前选中的单元格可以通过点击 `run` 图标或按 shift-enter（按住 shift 键的同时按回车键）来执行。输出（如果有）显示在下方，并且下一个单元格被选中（高亮显示）。图形输出将自动保存。

单元格类型可以从下拉框中更改（只有代码或 markdown 会是我们感兴趣的）。`markdown` 单元格类型允许任何文本或文档，包括 LATEX 格式的数学表达式、嵌入式图形或网站链接。通过从 `help` 菜单中选择 `markdown` 来了解更多相关信息。

我们应该记住，Jupyter notebook 会记住执行时所有变量及其当前值。有时这种记忆会产生意想不到的后果（遗留或未正确初始化的变量）。要清除 Jupyter 的内存影响，请从 `Kernel` 菜单中选择并重启内核。如果程序似乎没有响应（有时 VPython 图形会出现这种情况），或者程序输出似乎不正确，请尝试通过重启内核来修复。

### JupyterHub

如果希望最终用户无需安装软件即可运行 Jupyter notebook 程序，有两种可能性。第一个选项是在你自己的服务器或其他托管服务上安装 JupyterHub（见表 1.1）。用户可以远程访问 Jupyter notebook 并在网页浏览器中运行程序。JupyterHub 设置在许多机构中是一个流行的选择。第二个选项是使用像 Colab 这样的云服务（见第 1.1.2 节）。

### Binder

本书中的大多数 Jupyter notebook 程序都可以从 Binder 运行，这是一个按需将 Github 仓库转换为交互式笔记本的平台。无需安装任何东西。只需前往 Github³ 上的书籍仓库（另见表 1.1），点击一个程序，然后按照说明和链接操作。

![](img/f1671fe7c516baaaeeac46d2008a280d_17_0.png)

### 1.1.2 Colaboratory

Colaboratory（或简称 Colab）是 Google 提供的一个重新包装的 Jupyter 平台（见表 1.1），它在网页浏览器中运行 Python notebook 程序。⁴ 基本服务是免费的，无需安装软件。

Colab 模仿了 Jupyter 用户界面（图 1.2），但在布局和功能上有重大改变。优点是访问简单，只需要一个 Google 帐户，无需任何软件安装或配置。可以通过共享链接打开笔记本程序，或者点击存储在 Google Drive 上的程序。后者将在浏览器中启动 Colab。团队成员可以协作并留下评论。

缺点是 Colab 可能会运行缓慢，因为免费服务不保证资源。改变的用户界面和功能对于熟悉标准 Jupyter 操作的人来说可能是一个障碍。Colab 过去和现在都不支持 VPython 程序。此外，数据隐私和托管位置可能是一些用户关心的问题。

对一些用户来说，最大的缺点可能是 Colab 超出用户控制的限制（和反复无常）。其中一个限制是缺乏对某些库的支持。例如，VPython 是一个在教育和研究中流行的 3D 图形和动画库，在 Colab 中无法工作，尽管它在 Jupyter 中运行良好。如果希望在云端运行 Jupyter notebook 程序，请考虑 JupyterHub 或 Binder 选项（见第 1.1.1 节）。

## 1.2 集成开发环境

我们描述两个用于开发和运行标准 Python 程序（扩展名为 .py）的集成开发环境。两者都包含一个程序编辑器和一个集成调试器。

![](img/f1671fe7c516baaaeeac46d2008a280d_18_0.png)

图 1.3 IDLE 编程环境。左：shell 窗口；右：编辑器窗口

### 1.2.1 IDLE

IDLE（集成开发和学习环境）是一个基本的编程环境，由 Python 或像 Anaconda 这样的一体化软件包提供并自动安装。它包括一个交互式 shell、一个程序编辑器和一个调试器（图 1.3）。

启动 IDLE 时，shell 窗口会启动（图 1.3，左）。我们可以在提示符 >>> 处键入 Python 语句，并按回车键执行。这将是学习或使用 Python 作为计算器的理想场所（见第 2.1 节）。文本输出写在 shell 中的提示符之后。图形输出（如 Matplotlib）显示在单独的弹出窗口中，或者对于 VPython 输出显示在浏览器选项卡中（见第 3.2.2 节）。

可以使用程序编辑器打开现有程序（.py 类型）或开始一个新程序（图 1.3，右）。准备好后（保存更改后），我们可以从菜单运行程序。文本输出将出现在 shell 窗口中，图形输出照常出现在外部窗口中。

要使用调试器，请从 shell 窗口菜单中将其打开。将出现一个单独的调试器窗口。现在，如果从编辑器运行程序，调试器允许逐行执行程序、设置断点或检查变量（Spyder 有一个更高级的调试器，见下一节第 1.2.2 节）。对于我们在这里处理的大多数短程序来说，更实用的错误修复方法是在关键位置放置 print 函数以查看变量的内容，并将其作为线索来推断潜在问题（更多关于错误修复的内容见第 2.11.4 节）。

### 1.2.2 Spyder

与 IDLE 类似，Spyder 是一个 Python 集成开发环境。但其界面高度可定制。其核心包括一个程序编辑器、启动器和一个调试器。图 1.4 显示了一个特定的布局，包括程序编辑器、输出窗口和文件窗口。它预装在 Anaconda 中，也可以单独安装。

标准菜单位于界面顶部。紧随其后的是几组图标，用于执行任务，包括在编辑器中打开或保存文件、启动程序、调试等。

与 IDLE 一样，Spyder 只能运行标准 Python 程序（.py，而不是 Jupyter notebook .ipynb），并且它不会像 Jupyter 那样像计算器一样输出结果。

---
¹ https://www.anaconda.com.
² 集群选项卡将显示并行处理信息，这不适用于我们的讨论。
³ https://github.com/com-py/intro.
⁴ 微软有一个类似的服务叫做 Azure Notebooks，现在更名为 Azure ML Studio。参见 https://studio.azureml.net.

## 1.3 GlowScript 与 Trinket

### GlowScript

GlowScript（现已更名为 Web VPython）是一个用于创建三维动画的编程环境。它是一项免费的云服务，调用了同样可在标准本地 Python 安装中运行的 VPython 图形库（参见第 3.2.2 节）。

任何设备，无论是笔记本电脑还是智能手机，都可以运行 GlowScript 程序，因为它们在标准网页浏览器中运行（示例参见程序 A.7.1）。GlowScript 程序可以通过共享链接访问，也可以在设置免费账户后在网页浏览器中创建。

GlowScript 的界面很简单。它有两种模式：编辑模式和执行模式（输出）。只需单击即可在两者之间切换。只有程序的所有者才能进行更改或创建可共享的链接。非所有者可以运行程序、下载程序，或对副本进行修改。

### Trinket

Trinket 是另一个云端编程环境，可以原封不动地运行 GlowScript 程序（以及 Python 和其他几种编程语言的程序）。与 GlowScript 类似，它在网页浏览器中运行，界面简洁（图 1.5）。

图 1.5 展示了 Trinket 中的一个 GlowScript 程序（即稍后在第 3.2.2 节讨论的同一个模拟振荡小球的程序）。Trinket 有几个独特的功能。其一，它在浏览器中并排显示代码和输出，便于比较代码更改和结果差异。其二，即使用户不是原始共享程序的所有者且没有 Trinket 账户，Trinket 也可以保存对程序的更改并创建新的可共享链接。这使得分享变得非常容易（当然，建议创建账户以跟踪程序和所做的更改）。

GlowScript 和 Trinket 最大的优势在于，它们都使非专业用户能够轻松地将三维动画融入模拟中，并且同样易于分享。然而，缺点是我们在这些环境中无法使用标准的 Python 库。⁵ 对于分享简短的模拟或演示来说，这个限制并不那么严重。

### 总结

我们简要介绍了几种编程环境。表 1.1 列出了程序类型和适用的开发环境。

每个环境相对于其他环境都有其优缺点。如前所述，请根据您的工作流程，按照个人偏好、熟悉程度和效率来选择。更可能的情况是，您会发现结合使用几种环境会很有用。

⁵ 对于非 GlowScript 的标准 Python 程序，Trinket 支持导入有限的库，例如 Matplotlib、Numpy 等，但不支持许多其他库，如 Scipy 或 Sympy。

## 1.4 程序访问与安装

### 访问和运行程序

后续章节中将讨论的大多数 Python 程序都提供了标准 Python 格式（扩展名 .py）和 Jupyter notebook 格式（扩展名 .ipynb）两种版本。这两种格式在核心计算（即方法和结果）方面功能相同，但由于环境不同，在外观和呈现方式上有所不同。这些程序可以通过几种不同的方式访问。

- 程序清单：附录 A
  标准 Python 格式（.py）的程序列在附录 A 中，便于参考和学习辅助。我们在正文中利用 Jupyter notebook 的单元格结构对代码片段或简短但完整的程序进行讨论和解释。
- 在线仓库：https://github.com/com-py/intro
  正文中讨论的所有程序都可以通过在线仓库访问。建议使用在线访问方式，因为它会根据需要进行积极更新。此外，在适当的情况下，还会提供程序的 VPython 版本，以实现模拟中的三维动画（参见第 3.2.2 节）。因此，一些程序有四个功能等效的版本：标准格式和 notebook 格式，每种格式又分为启用和未启用 VPython 的版本。
  用户可以在在线仓库中即时运行 Jupyter notebook 程序，因为它们与 Binder 相关联（表 1.1）。只需单击一下，无需下载或安装任何软件。
  要在本地运行程序，请按照仓库中的说明下载并保存程序，然后从您的机器上运行它。对于 notebook 程序，请将其上传到 Jupyter 进行检查和运行（第 1.1.1 节）。

为了便于演示和轻松分享，一些程序也以补充的 GlowScript 和 Trinket 格式提供。它们可在线获取。

- GlowScript 集合：https://www.glowscript.org/#/user/jaywang/folder/intro/
  该链接包含一组与对应程序（如程序 A.3.4 和程序 A.7.1）密切相关的程序。该集合会持续更新。任何人都可以查看、运行、分享或下载 GlowScript 程序。下载的程序是标准的 VPython 程序，可以在本地运行。
- Trinket 集合：在线仓库
  一组 Trinket 程序可以在前面讨论的在线仓库中找到。与 GlowScript 程序一样，可以自由运行和分享它们。

### 安装

如前所述，本书介绍的程序可以从在线仓库访问和运行，无需安装任何软件。尽管如此，在许多情况下，本地安装是首选或必需的。

最简单的方法是安装前面提到的一体化 Python 发行版 Anaconda。⁶ 从该 URL（第 1.1.1 节）下载安装程序并运行。Anaconda 安装包含了我们需要的一切（以及更多），但不幸的是有一个显著的例外：它默认不包含 VPython。要稍后安装 VPython，请打开 Anaconda 终端（不同于 Windows 上的 DOS 终端），使用以下命令之一

```
pip install vpython
```

或

```
conda install -c vpython vpython
```

现在，这将完成安装，包含我们所需的一切。

下一个最简单的方法是手动安装 Python 及相关库。首先，安装基础 Python。⁷ 先前，从在线仓库下载文件 `requirements.txt`。然后打开系统终端并发出命令

```
pip install -r requirements.txt
```

这将完成针对我们每个需求的自定义 Python 安装。如果出现 `pip is not found` 之类的错误，请在 `pip` 前加上基础 Python 安装路径的正确路径。例如，在 Windows 上，这可能是

```
C:\Python3\Scripts\pip install -r requirements.txt
```

现在我们一切准备就绪，可以开始模拟了。如果您是 Python 新手或需要复习，请从第 2 章的交互式教程开始。然而，就像开车一样，最有效的学习方法就是直接动手。选择一个模板程序（例如，程序 2.1）或代码片段，进行小的、一次一行的更改，运行，然后看看结果。如果出现错误，不要气馁，请遵循第 2.11 节中的调试提示。否则，随意前后跳转。

⁶ 作为替代方案，可以尝试更可定制的一体化包 WinPython，https://winpython.github.io/。
⁷ https://www.python.org。

# Python 教程

本章介绍 Python 语言的基本概念，并将教你阅读和编写 Python 代码。后续章节将在此基础上展开。

为了帮助你学习，我们建议亲自尝试示例，并测试你感兴趣的任何修改。你可以使用第 1 章中提到的任何 IDE。如果你更喜欢从一个无需安装任何东西的网页浏览器环境开始，可以尝试在线 Jupyter Notebook：https://jupyter.org/try。

## 2.1 Python 作为计算器

### 2.1.1 算术运算符

Python 使用熟悉的运算符 +、-、* 和 / 进行算术运算。表达式可以用括号 ( ) 分组以改变运算顺序。例如，

```
In [1]: 1 + 2*3
Out[1]: 7
In [2]: (1 + 2)*3
Out[2]: 9
```

幂运算使用 ** 计算。以下表达式计算 $2^3 \times 3^2 = 8 \times 9 = 72$。

```
In [3]: 2**3 * 3**2
Out[3]: 72
```

请注意，在运算顺序中 ** 优先于 *。可能不太熟悉的是地板除和取模运算符 // 和 %，它们构成了完整的算术运算符集。地板除丢弃除法后的余数，而取模只保留余数。

```
In [4]: 9 / 4
Out[4]: 2.25
In [5]: 9 // 4
Out[5]: 2
In [6]: 9 % 4
Out[6]: 1
```

关于运算顺序：** 具有最高优先级；*、/、//、% 具有相同的第二优先级；+、- 具有相同的最低优先级。具有相同优先级的运算符从左到右求值。括号可以覆盖这些默认值，在复杂的表达式中使用括号可以避免错误，即使并非必要。例如，(5 * 2**3)/2 + (1/2 + 3) 比 5*2**3/2+1/2+3 更具可读性。

### 2.1.2 数字类型

Python 对整数（即整数）和浮点数（即带小数点的数字）的处理方式不同。它们分别由 `int` 和 `float` 数据类型表示。要检查任何值的类型，请使用 `type()` 函数：

```
In [7]: type(1)
Out[7]: int
In [8]: type(2/3)
Out[8]: float
```

值的类型影响它在内存中的存储方式以及可以对其进行的操作。¹

撇开技术细节不谈，精度是一个主要区别。虽然整数运算是精确的，并且有其用例，但物理系统是连续的，浮点数是必要的。然而，我们必须意识到它们的局限性，如简单示例 1 + 2/3 = 5/3 所示。在 Python 中，

```
In [9]: 1 + 2/3
Out[9]: 1.6666666666666665
In [10]: 5/3
Out[10]: 1.6666666666666667
```

结果并不相等！

¹ 例如，将两个数字相乘是完全有效的，但将两个单词相乘意味着什么？

Python 支持不同类型数字之间的混合算术。包含整数和浮点数的表达式结果为浮点数，正如我们在 `Out[9]` 中看到的。除法总是产生浮点数，即使在 `2/1` 这样的情况下也是如此。

复数有自己的 `complex` 类型。它们使用后缀 `j` 创建，表示虚部，例如

```
In [11]: type(1 + 1j)
Out[11]: complex
```

算术运算符照常适用，并且可以与 `int` 和 `float` 类型结合使用。

```
In [12]: (1+2j)*(1-2j) + .5j
Out[12]: (5+0.5j)
```

## 2.2 变量

将计算结果存储在变量中以备将来使用是有帮助的。变量名还提供了对其所代表值的洞察，这在复杂的计算中特别有用。

### 2.2.1 变量赋值

在 Python 中，等号 `=` 将值赋给变量。

```
In [13]: var1 = 1
```

变量 `var1` 现在的值为 1。请注意，赋值变量时不显示任何输出。默认情况下，如果 Jupyter Notebook 单元格的最后一行是一个值，则会显示该值。因此，如果需要输出，我们可以编写额外的代码行，例如

```
In [14]: var2 = 2
       var2
Out[14]: 2
```

代码按顺序逐行执行。或者，我们可以使用 `print()` 函数。

```
In [15]: var3 = 3/1
       print(var3)
3.0
```

一旦变量被赋值，它就可以在表达式中与其他变量和值一起使用。变量也可以被覆盖。如果我们从严格的数学角度思考，以下变量赋值可能看起来很奇怪：

```
In [16]: var1 = var1 + var2**var3 + 1
        var1
Out[16]: 10.0
```

Python 首先计算右侧的表达式，此时 `var1` 的值为 1，然后覆盖 `var1`，将其赋值为 10.0。单个等号不测试两个表达式是否相等；我们将在第 2.6.1 节学习逻辑运算符。

### 2.2.2 变量名

变量名只能包含字母、数字和下划线，但不能以数字开头。变量名区分大小写，例如 `var` 与 `VAR` 不同。名称应有意义，以便代码更具可读性。例如，如果一个变量表示物体的质量，将其命名为 `mass` 或 `m` 是合理的。长变量名不应 `looklikethis`，而应 `lookLikeThis` 或 `look_like_this`；本书将采用第二种约定。

Python 有某些内置的特殊词，如 `print`；它们在 IDE 中通常会着色。变量名不应与这些词匹配，否则会出现以下错误。

```
In [17]: print = 5
        print(1)

TypeError Traceback (most recent call last)
<ipython-input-17-5747096be880> in <module>
      1 print = 5
----> 2 print(1)

TypeError: 'int' object is not callable
```

第二行导致 `TypeError`，因为 `print` 不再是一个函数（它现在具有 `int` 类型），因此我们不能像通常的函数那样用括号调用它。我们将在第 2.11 节了解更多关于错误和故障排除的信息。可以使用 `del` 删除变量来恢复默认行为。

```
In [18]: del print
        print(1)

1
```

## 2.3 注释

虽然计算机可以毫无困难地读取和执行 Python 代码，但人类可能不容易理解；这可以通过编写注释来弥补。注释是与代码混合的文本，Python 会忽略它们。井号 `#` 表示注释的开始。从 `#` 开始的行的其余部分不会作为 Python 代码执行。例如，

```
In [19]: # Compute force, assuming constant mass and acceleration.
        m = 5    # mass in kg
        a = 2    # acceleration in m/s^2
        F = m*a  # Force in N
        print(F)

        10
```

在这个例子中，注释不是必需的，因为它很简单，而且我们选择了有意义的变量名。然而，随着程序变得越来越复杂，添加注释以使代码更易于理解和调试变得很重要。

## 2.4 文本字符串

文本字符串，或简称字符串，被频繁使用。一些例子包括加载/保存文件、标记图形和显示消息。本节涵盖字符串操作的基础知识。

### 2.4.1 语法

字符串用单引号 ('a string') 或双引号 ("a string") 括起来；行为相同，但不能混合使用 ('not a valid string')。

```
In [20]: 'This is string #1 with numbers and symbols. 1 + 2 = 3.'
Out[20]: 'This is string #1 with numbers and symbols. 1 + 2 = 3.'
In [21]: "This is string #2. Double quotes work _just_ as well."
Out[21]: "This is string #2. Double quotes work _just_ as well."
```

要在字符串中使用引号，必须在它们前面加上 \。例如，

```
In [22]: ""Here\'s a backslash ", they said."
Out[22]: '"Here\'s a backslash ", they said.'
```

输出可能让你惊讶；外部引号显示为单引号，内部双引号的前缀 \ 不显示。`print()` 函数解析字符串并产生更具可读性的输出。

```
In [23]: print(""Here\'s a backslash ", they said.")

        'Here\'s a backslash ", they said.
```

有时需要打印多行。这可以通过字符串中的 \n 实现：

```
In [24]: print('Line 1.\nLine 2.')

Line 1.
Line 2.
```

或者，我们可以使用三引号（单引号或双引号），它们支持多行字符串。

```
In [25]: """Line 1
Line 2
Line 3"""

Out[25]: 'Line 1\nLine 2\nLine 3'
```

还有其他一些字符，其含义通过 \ 前缀改变。我们不会使用它们，但你可以通过使用原始字符串（以 r 为前缀）来避免这种行为。它对于引用目录特别有用，例如

```
In [26]: print(r'C:\some\directory\name')

C:\some\directory\name
```

如果没有 r 会怎样？

### 2.4.2 字符串操作和索引

两个字符串可以用 + 运算符组合，单个字符串可以通过乘以整数来重复。

```
In [27]: lower_letters = 'abc'
upper_letters = 'ABC'
lower_letters + upper_letters

Out[27]: 'abcABC'

In [28]: lower_letters*3 + 2*upper_letters

Out[28]: 'abcabcabcABCABC'
```

字符串中的单个字符可以用方括号 [ ] 访问。第一个字符的索引为 0，第二个字符的索引为 1，依此类推。

```
In [29]: lower_letters[0]  # First character.

Out[29]: 'a'

In [30]: lower_letters[2]  # Third character.

Out[30]: 'c'
```

负索引反向解析字符串，索引 −1 是最后一个字符。

```
In [31]: lower_letters[-1]  # Last character.

Out[31]: 'c'

In [32]: lower_letters[-2]  # Second to last character.

Out[32]: 'b'
```

子字符串可以通过从两个索引进行切片来获得，但不包括第二个索引。

```python
In [33]: phrase = 'Hello, world!'
         phrase[0:5]  # 从第一个字符到，但不包括第六个字符。
Out[33]: 'Hello'
In [34]: phrase[1:-1]  # 从第二个字符到，但不包括最后一个字符。
Out[34]: 'ello, world'
```

省略第一个索引表示从开头切片，而省略第二个索引表示切片到末尾。因此，对于任何 `i`，`phrase[:i]` + `phrase[i:]` 都会返回整个短语，这等同于同时省略两个索引，即 `phrase[:]`。切片时索引可以超出范围，但引用单个元素时则不行。

```python
In [35]: phrase[-100:100]
Out[35]: 'Hello, world!'
In [36]: phrase[100]
IndexError                                Traceback (most recent call last)
<ipython-input-36-c9fd83362889> in <module>
----> 1 phrase[100]
IndexError: string index out of range
```

## 2.5 函数

我们经常会重复相同的计算，只是参数不同。与其多次输入相同代码的微小变体，我们可以在 Python 中定义一个函数来为我们完成这项工作。函数还有额外的好处，即通过恰当的命名使代码更具可读性，并且更容易调试。一个好的函数名描述了它所执行操作的本质。我们已经遇到过两个内置函数：`type()` 和 `print()`。本节我们将学习如何定义和使用我们自己的函数。

### 2.5.1 定义自定义函数

Python 函数可以类似于数学函数，比如 $f(x) = x^2$。它接受一个参数 $x$ 并返回其平方，所以 $f(3) = 9$。这样的函数定义如下。

```python
In [37]: def f(x):
             square = x**2
             return square

         f(3)  # 尝试我们的函数。
Out[37]: 9
```

术语 `def` 是一个 Python 关键字，表示正在定义一个函数，这里命名为 `f`，有一个参数 `x`。<sup>2</sup> 冒号表示函数定义完成。其余代码构成函数体，必须缩进。参数的平方存储在变量 `square` 中，然后使用 `return` 关键字返回 `square`。恢复到正常缩进表示开始的代码不再是函数的一部分。

通常，在 `return` 语句之后，Python 会退出函数并不执行剩余的代码；这在带有条件语句的复杂函数中很有用，我们将在第 2.6 节中看到。

为了方便，我们也可以定义一个称为 `lambda` 函数的单行函数，

```python
In [38]: h = lambda x: x**2
         h(3)

Out[38]: 9
```

它在功能上等同于 `f()`，但更简单。参数放在关键字 `lambda` 和冒号之间（如果有多个参数，则用逗号分隔），返回值在冒号之后。`lambda` 函数没有 `return` 语句。

函数名遵循与变量名相同的规则：它们只能包含字母、数字和下划线，但不能以数字开头。函数可以通过用逗号分隔参数来拥有多个参数，也可以没有参数。

```python
In [39]: def complete_right_triangle(a, b):
             return (a**2 + b**2)**.5
             print('This line is never executed.')

         complete_right_triangle(3, 4)

Out[39]: 5.0
```

```python
In [40]: def greet():
             print("Hello, there. Welcome to the world of Python!")

         greet()

         Hello, there. Welcome to the world of Python!
```

请注意，`greet()` 没有显式的返回值。默认情况下，返回关键字 `None`，表示没有值；它只能使用 `print()` 显示。

```python
In [41]: value = greet()
         value

         Hello, there. Welcome to the world of Python!

In [42]: type(value)

Out[42]: NoneType
```

函数可以有可变数量的参数；`print()` 函数就是一个例子。

> <sup>2</sup> 由于函数总是与一对括号一起使用，为了区分函数，我们将像 `f()` 这样引用它们，而不仅仅是名称 `f`。

```python
In [43]: print('Hello,', 'there.')    # 2 个参数。
         print()                    # 没有参数（空行）。
         print(1, 2, 3, 'a', 'b', 'c')  # 6 个参数。

hello world

1 2 3 a b c
```

这可以使用 *变量打包* 和 *解包* 来完成，语法如 `*args` 或 `**kwargs`。虽然我们不会大量依赖这种语法，但在第 3.2.1 节中会使用一个基本示例。

### 2.5.2 变量作用域

在函数内部定义的变量只能在该函数内部使用；它们被称为局部变量。在函数外部定义的变量可以在任何地方使用，包括在函数内部；它们被称为全局变量。考虑自由落体来说明这种区别，垂直位置 $y(t) = -\frac{1}{2}gt^2 + v_0t + y_0$，其中 $g \approx 9.8\,\text{m/s}^2$，$v_0, y_0$ 是初始速度和高度。

```python
In [44]: g = 9.8  # 自由落体加速度。全局变量。

         def get_freefall_ypos(t, y0, v0):
             y = -(g/2)*f(t) + v0*t + y0  # 局部变量。回想 f(t) = t**2。
             return y

         print(get_freefall_ypos(2, 1, 0))
         print(y)

-18.6

NameError                                 Traceback (most recent call last)
<ipython-input-44-b344a94dcf5f> in <module>
      6 
      7 print(get_freefall_ypos(2, 1, 0))
----> 8 print(y)

NameError: name 'y' is not defined
```

`g` 是一个全局变量，而 `y` 是 `get_freefall_ypos()` 内的一个局部变量。该函数按预期工作，使用 `g` 没有问题，但第 8 行在作用域外使用 `y` 导致了错误。还要注意，我们在 `get_freefall_ypos()` 内使用了先前定义的函数 `f()`。`f()` 中使用的任何变量在 `f()` 内都有自己的局部作用域，不能在其他任何地方使用。

### 2.5.3 默认参数值和关键字参数

通常函数包含许多参数，但只有少数几个经常改变。例如，如果最常见的初始条件是 $y_0 = 1$ m 和 $v_0 = 0$ m/s，那么我们可以通过定义将这些指定为默认值

```python
In [45]: def get_freefall_ypos(t, y0=1, v0=0):  # 默认参数值。
             y = -(g/2)*f(t) + v0*t + y0
             return y
```

新的 `get_freefall_ypos()` 可以只用一个必需参数调用。如果需要，可以指定一个或多个默认参数。

```python
In [46]: get_freefall_ypos(0)
Out[46]: 1.0
```

```python
In [47]: get_freefall_ypos(2, 0)  # 覆盖一个默认参数，y0。
Out[47]: -19.6
```

与其在调用函数时跟踪每个参数的位置，我们可以通过名称引用关键字参数，例如

```python
In [48]: get_freefall_ypos(t=2, y0=0, v0=0)  # 关键字参数。
Out[48]: -19.6
```

关键字参数必须跟在位置参数之后，但除此之外可以按任何顺序指定。此外，任何参数都不能被赋予多个值。

```python
In [49]: #get_freefall_ypos(t=2, 0, 0)  # 无效；位置参数跟在关键字参数之后。
         #get_freefall_ypos(2, 1, y0=1)  # 无效；y0 被赋予了两个值。
         get_freefall_ypos(y0=1, t=2, v0=0)  # 有效。
         get_freefall_ypos(2, v0=0, y0=1)  # 有效。
Out[49]: -18.6
```

## 2.6 条件语句

到目前为止，我们编写的所有代码都是按顺序逐行执行的。通常，这不足以编写一个有用的程序。例如，如果我们需要计算 $x$ 的绝对值，我们知道数学上

$$|x| = \begin{cases} x & \text{if } x \ge 0 \\ -x & \text{otherwise} \end{cases}$$

也就是说，返回的值取决于 $x$ 本身的值。在 Python 中，这样的函数依赖于 `if` 条件语句，可以编码如下。

```python
In [50]: def abs_val(x):
    if x >= 0:
        return x
    else:
        return -x
```

如果 $x < 0$，那么 `return x` 这一行将被完全跳过。

### 2.6.1 比较和逻辑运算符

计算结果为真或假的条件，在 Python 中表示为关键字 `True` 和 `False`（类型为 `bool`），被称为布尔表达式。这些条件可以由六个比较运算符组成，如下所示。

```python
In [51]: 1 == 2  # 1 等于 2 吗？假。
1 != 2  # 1 不等于 2 吗？真。
1 > 2   # 1 大于 2 吗？假。
1 < 2   # 1 小于 2 吗？真。
1 >= 2  # 1 大于或等于 2 吗？假。
1 <= 2  # 1 小于或等于 2 吗？真。
Out[51]: True
```

运算符 `>`、`<`、`>=` 和 `<=` 仅适用于 `int` 或 `float` 类型的值，而 `==` 和 `!=` 适用于任何类型。注意相等运算符 `==` 有一个额外的等号，以区别于赋值运算符 `=`。这可能会令人困惑，记住这一点以避免错误很重要。

布尔表达式可以使用逻辑运算符 `and` 和 `or` 链接在一起以形成更复杂的条件。第三个逻辑运算符 `not` 返回布尔表达式的相反值。以下示例展示了这些，使用括号对布尔表达式进行分组。

```python
In [52]: (1.2 > 0) and (1.2 < 1)  # 假。
(1.2 > 0) or (1.2 < 1)   # 真。
not (1.2 > 0)            # 假。
Out[52]: False
```

从最高到最低优先级，我们有：(1) 算术运算符 (2) 比较运算符 (3) `not` (4) `and` 和 (5) `or`。在实践中，使用括号以避免错误是一个好主意。

### 2.6.2 if 语句

要根据布尔表达式执行代码，请使用 `if` 语句。例如，以下函数在 `x` 为正时返回 `True`。

```python
In [53]: def is_positive(x):
    if x > 0:
        return True
```

`if` 关键字用于开始一个 `if` 语句。其后跟一个布尔条件，并且需要一个结尾的冒号。`if` 语句的主体，即当条件为 `True` 时要执行的代码，必须像函数中一样进行缩进。Python 使用空格来区分代码块；为了可读性，建议每个代码块缩进 4 个空格。

`is_positive()` 函数在 $x \le 0$ 时有一个局限性，因为它返回 `None`。如果我们想，例如，在布尔表达式中使用 `is_positive()` 的结果，那么返回一个布尔值会更好。为了涵盖 $x$ 不为正数的所有情况，我们可以使用 `else` 部分：

```python
In [54]: def is_positive(x):
            if x > 0:
                return True
            else:  # x is not positive, i.e. x <= 0.
                return False
```

`is_positive()` 的主体实际上可以用一行代码编写，而无需 `if` 语句：`return x > 0`。然而，这只适用于只有两种可能条件的函数。我们经常会遇到无法这样划分的函数，例如符号函数

$$\text{sign}(x) = \begin{cases} 1 & \text{if } x > 0 \\ 0 & \text{if } x = 0 \\ -1 & \text{if } x < 0 \end{cases}$$

要编写 `sign(x)`，我们可以使用 `elif` 部分，这是 else if 的缩写。

```python
In [55]: def sign(x):
            if x > 0:
                return 1
            elif x == 0:
                return 0
            elif x < 0:
                return -1
```

每个条件按顺序检查，直到遇到一个 `True` 条件。只有 `True` 条件的代码会被执行；剩余的条件不会被检查。因此，如果条件不是互斥的，`elif` 部分的顺序就很重要。可以使用任意数量的 `elif` 部分，并且 `else` 部分是可选的。如果没有 `else` 部分，则 `if` 语句中的任何内容都可能不会被执行。

`if` 语句可以嵌套。

```python
In [56]: def is_positive_even(x):
            if is_positive(x):
                if (x % 2) == 0:  # x is even.
                    return True
                else:
                    return False
            else:
                return False
```

如果存在更简单的替代方案，应避免使用许多嵌套的 `if` 语句以提高可读性。上述代码可以简化如下。

```python
In [57]: def is_positive_even(x):
            return (x % 2 == 0) and (x > 0)
```

## 2.7 循环

本节介绍 `while` 和 `for` 循环，用于重复执行代码，以及如何在需要时提前跳出循环。

### 2.7.1 while 循环

与仅在条件为 `True` 时执行一次代码的 `if` 语句不同，`while` 循环在条件为 `True` 时反复执行代码。它们的语法相似，如下所示的函数计算整数 $n$ 的阶乘：

$$n! = \begin{cases} 1 & \text{if } n = 0 \\ n \times (n-1) \times \cdots \times 1 & \text{if } n > 0 \end{cases}$$

```python
In [58]: def factorial(n):
            if n == 0:
                return 1

            prod = 1
            while n > 0:
                prod = prod * n
                n = n - 1
            return prod
```

熟悉的 `if` 语句单独处理 $n = 0$ 的情况。`while` 循环只要 $n > 0$ 就执行，并且最终会终止，因为在每次迭代中，$n$ 都会减一。要小心，因为如果检查的条件永远不会为假，就有可能进入无限循环。

### 2.7.2 for 循环

遍历一个已知序列通常很有用。`range()` 函数在 `for` 循环中特别有用，用于遍历整数序列。一个遍历 $i = 0, 1, 2$ 的简单 `for` 循环如下所示。

```python
In [59]: for i in range(0, 3):
            print(i)

Out[59]: 0
         1
         2
```

其语法读起来类似于其英文含义。`for` 和 `in` 是 Python 关键字，`i` 是一个变量，代表序列 `range(0, 3)` 中的一个元素。在 `for` 循环的第一次迭代中，`i` 被赋值为序列的第一个元素。下一次迭代将 `i` 赋值为序列的下一个元素，依此类推，直到遍历完序列的所有元素。上面的例子只是打印每个元素。

`range()` 函数的参数行为类似于字符串切片。`range(a, b)` 表示从 `a` 开始到 `b`（不包括 `b`）的整数序列。省略一个参数，例如 `range(n)`，则假设序列从零开始到 `n`（不包括 `n`）。

字符串可以看作是字母的序列，因此也可以在 `for` 循环中使用。

```python
In [60]: for letter in 'xyz':
            print(letter)

Out[60]: x
         y
         z
```

我们使用了一个相关的变量名 `letter`，尽管任何变量名都可以。我们将在第 2.7.3 节和第 2.9 节中学习其他可以遍历的序列，例如列表。

### 2.7.3 break 和 continue 语句

可以使用 `break` 语句提前终止循环。可以使用 `continue` 语句强制进入循环的下一次迭代，而不执行剩余的代码。以下代码检查短语中的逗号，并在找到逗号后退出循环。

```python
In [61]: for char in 'Hello, world!':
            if char == ',':
                print('No commas allowed!')
                break  # Break out of loop.
            else:
                continue  # Immediately continue next iteration of loop.
                print('This line is never executed.')

No commas allowed!
```

`break` 语句会跳出当前循环。这在嵌套循环中是一个重要的区别：

```python
In [62]: for vowel in 'aeiou':
            for char in 'Hello, world!':
                if char == vowel:
                    break  # Break out of (current) loop.
            print(vowel)  # This line is always executed.

a
e
i
o
u
```

如果我们想跳出所有循环，应该将循环放入一个函数中，并使用 `return` 从函数中返回。

## 2.8 列表

到目前为止，我们已经遇到了两种类型的序列：用于数字序列的 `range()` 函数和字符串。列表是用于将值分组在一起的常用序列。

### 2.8.1 语法

列表用方括号表示，元素之间用逗号分隔。

```python
In [63]: nums = [1, 2, 3]           # nums is a list of numbers.
         letts = ['a', 'b', 'c']  # letts is a list of letters.
         nums_and_letts = [1, 'a', 2, 'b']
         nums_and_letts
Out[63]: [1, 'a', 2, 'b']
```

列表元素可以是任何数据类型，包括嵌套列表。`len()` 函数返回元素的数量。一个列表可以包含零个元素。

```python
In [64]: empty_list = []
         diverse_list = [[1, 2, 3], 4, '5', 'xyz']
         len(diverse_list)
Out[64]: 4
```

### 2.8.2 列表操作和索引

列表操作类似于字符串；它们可以用 `+` 组合，并通过整数乘法进行复制。

```python
In [65]: nums + letts
Out[65]: [1, 2, 3, 'a', 'b', 'c']
In [66]: diverse_list*2
Out[66]: [[1, 2, 3], 4, '5', 'xyz', [1, 2, 3], 4, '5', 'xyz']
```

索引和切片返回子列表，语法与字符串中相同。

```python
In [67]: diverse_list[0][-1]  # Last element of diverse_list's first element.
Out[67]: 3
In [68]: diverse_list[1:-1]  # Second element to, but not including, last element.
Out[68]: [4, '5']
In [69]: diverse_list[2:]  # Third element to the end.
Out[69]: ['5', 'xyz']
```

列表的元素，甚至切片，都可以使用赋值运算符进行更新。

```python
In [70]: nums[-1] = 4  # Reassign last element.
         nums
Out[70]: [1, 2, 4]
```

```python
In [71]: nums[1:3] = [3, 9]  # Reassign second and third element.
         nums
Out[71]: [1, 3, 9]
```

列表是可变数据类型，意味着它们的内容可以更改。相比之下，字符串是不可变数据类型，不支持重新赋值元素。

```python
In [72]: 'abc'[0] = 'A'  # Try reassigning first element of a string.
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-72-94a5227817b6> in <module>
----> 1 'abc'[0] = 'A'  # Try reassigning first element of a string.

TypeError: 'str' object does not support item assignment
```

要检查特定值是否在列表中，我们可以使用 `in` 运算符。

```python
In [73]: 9 in nums
Out[73]: True
```

```python
In [74]: 3 not in nums
Out[74]: False
```

### 2.8.3 列表方法

方法类似于函数，只是它属于一个特定的对象，并使用点语法调用。列表方法属于数据类型为 `list` 的对象。例如，`append()` 方法将一个新元素添加到列表的末尾，可以如下使用。

```python
In [75]: nums = [1, 2, 3]
         nums.append(4)  # Append 4 to the end of the list nums.
         nums
Out[75]: [1, 2, 3, 4]
```

结合 `for` 循环，可以轻松生成一个整数列表。

```python
In [76]: ints = []
         for i in range(100):
             ints.append(i)
```

`append()` 方法在许多计算中对于存储结果非常有用。例如，使用我们计算自由落体位置的函数，我们可以将 $0 \le t < 1$ 的轨迹 $y(t)$ 存储在一个列表中。

```python
In [77]: y = []
         t = 0
         while t < 1:
             y.append(get_freefall_ypos(t, y0=0, v0=0))
             t = t + .01
```

要在特定位置插入一个元素，请使用 `insert()` 方法。

```
In [78]: i = 2
        x = 5
        nums.insert(i, x)  # 在 nums 的第 i 个索引前插入 x。
        nums
Out[78]: [1, 2, 5, 3, 4]
```

与追加元素相反，`pop()` 方法会移除列表中的一个元素并返回其值。一个可选参数用于指定要移除并返回的元素的索引；默认情况下，是最后一个元素。

```
In [79]: nums.pop()  # 移除并返回 nums 的最后一个元素。
Out[79]: 4
In [80]: nums
Out[80]: [1, 2, 5, 3]
```

要移除一个特定的值（而不是按索引移除），应使用 `remove()` 方法。它只会移除参数值的第一个实例。如果没有找到该值，则会发生错误。

```
In [81]: nums.remove(2)  # 移除第一个值为 2 的元素。
        nums
Out[81]: [1, 5, 3]
```

要返回值的索引，请使用 `index()` 方法。
列表可以使用 `sort()` 方法按升序或降序排序。

```
In [82]: nums.sort()  # 将 nums 从小到大排序。
        nums
Out[82]: [1, 3, 5]
In [83]: nums.sort(reverse=True)  # 将 nums 从大到小排序。
        nums
Out[83]: [5, 3, 1]
```

除了 `pop()` 之外，上述方法都没有返回值。因此，像 `nums = nums.sort()` 这样的代码可能无法达到预期效果。列表被排序了，但没有返回任何值；因此重新赋值后，`nums` 的值将是 `None`。

## 2.9 元组、集合和字典

到目前为止，我们已经遇到了以下内置数据类型：整数、浮点数、复数、字符串、布尔值、range 和列表。还有三种我们将要使用的类型，都将在本节介绍。

### 2.9.1 元组

元组与列表类似。它们用圆括号表示，元素之间用逗号分隔。

```
In [84]: tup = (1, 'a', [2, 'b'], (3, 'c'))
        len(tup)
Out[84]: 4
```

长度为一的元组必须有一个逗号，如 `t = (1,)`，以区别于算术表达式。索引的工作方式与列表相同。

与列表不同，元组是不可变的。它们的元素不能被重新赋值，尽管它们可以包含可变元素，这些可变元素的子元素可以被重新赋值，例如

```
In [85]: tup[2][0] = 222
        tup
Out[85]: (1, 'a', [222, 'b'], (3, 'c'))
```

元组可用于多重赋值。以下代码将 `a = 3`、`b = 4` 和 `c = 5` 赋值，就像每行进行一次赋值一样。

```
In [86]: (a, b, c) = (3, 4, 5)  # 多重赋值。
        a**2 + b**2 == c**2
Out[86]: True
```

这在技术上被称为序列打包和解包，要求两边的元素数量相等。定义元组时，圆括号是可选的（空元组除外），因此有时你会看到如下代码。

```
In [87]: a, b = b, a  # 交换 a 和 b 的值。
```

### 2.9.2 集合

到目前为止遇到的序列都是有序的。Python 集合是无序的，就像数学集合一样，例如，表示抛硬币结果的集合 $S = \{H, T\} = \{T, H\}$。因为集合是无序的，所以它们的元素不能被索引。但是，`for` 循环可以遍历其所有元素。集合用花括号表示。

```
In [88]: {'H', 'T'} == {'T', 'H'}  # 这些集合相等吗？
Out[88]: True
In [89]: ['H', 'T'] == ['T', 'H']  # 这些列表相等吗？
Out[89]: False
```

集合没有重复元素，并支持并集和交集等集合操作。

```
In [90]: s1 = {8, 1, 3, 3, 5, 3}
        s1
Out[90]: {1, 3, 5, 8}
```

```
In [91]: s2 = {2, 3, 4, 5}
        s1 & s2  # 集合交集。
Out[91]: {3, 5}
```

```
In [92]: s1 | s2  # 集合并集。
Out[92]: {1, 2, 3, 4, 5, 8}
```

从序列中移除重复项的一个简单方法是使用 `set()` 函数将其转换为集合。

```
In [93]: nums = [1, 1, 2, 3, 4, 4]
        unique_nums = set(nums)  # 将 nums 转换为集合。
        unique_nums
Out[93]: {1, 2, 3, 4}
```

类似地，`list()` 和 `tuple()` 分别将序列转换为列表和元组。这些不带参数的函数返回空序列。特别是，`set()` 是创建空集合的唯一方法；一对花括号返回的是一个空字典。

### 2.9.3 字典

Python 字典存储键值对，类似于单词词典。例如，一个模拟简单单词词典的 Python 字典如下所示。

```
In [94]: word_dict = {
            'programming': '编写计算机程序的行为或过程。',
            'Python': '一种高级通用编程语言。'
        }

        word_dict['Python']  # 返回与键 'Python' 关联的值。
Out[94]: '一种高级通用编程语言。'
```

这个字典的键是单词，每个键关联的值是定义。要使用字典，我们可以通过键来引用以返回关联的值。这个字典定义还引入了跨多行但作为单行执行的代码；我们在多行字符串（In [25]）中见过类似的语法。Python 优雅地处理了在圆括号 ()、方括号 [] 和花括号 {} 内的所谓续行；我们添加了可选的缩进以使续行更清晰。³

一般来说，Python 字典的语法是花括号内由逗号分隔的键:值对。键必须是不可变的且应该是唯一的，而值是灵活的。可以在字典 `d` 声明后使用语法 `d[key] = value` 添加元素。

³ 对于表达式、条件或许多参数函数会导致行过长的情况，可以使用带缩进的外层圆括号进行续行。

再举一个例子，假设我们进行一个模拟，我们抛两枚硬币并多次记录结果。样本空间是集合 {HH, HT, TH, TT}。字典是记录每个结果频率的自然数据类型。

```
results = {'HH': 24, 'HT': 19, 'TH': 26, 'TT': 31}
```

`for` 循环可以使用字典的 `items()` 方法遍历键值对。

```
for key, val in results.items():
    print(key, ':', val)
```

```
HH : 24
HT : 19
TH : 26
TT : 31
```

键和值分别从 `keys()` 和 `values()` 方法获取，这些方法可以使用 `list()`、`tuple()` 和 `set()` 函数转换为其他序列。

## 2.10 模块和包

我们经常在编写的程序中使用相同的代码，例如通用函数。我们可以导入一个模块，而不是复制粘贴到每个程序中。将模块想象成一个包含多个定义的单个程序。例如，我们将经常使用 `math` 模块，它位于 Python 自带的标准库模块中。要访问其函数和数学常数，如 π = 3.14159... 和 e = 2.71828...，我们必须先导入模块，然后使用点语法。例如，以下代码计算 cos(π)。

```
import math  # 导入 math 模块。
math.cos(math.pi)  # 计算 cos(π)。
```

（我们在注释中使用 LaTeX 排版数学公式，而不是像 cos(pi) = -1 这样的形式。在编写 Python 代码时，只有后者是可能的。）`math` 模块包含 `cos()` 和 `pi` 的定义。注意 `math.pi` 不是函数，因此没有括号，而 `math.cos()` 是。

我们将使用 `random` 模块（也在标准库中）来处理所有与随机数生成相关的事情。以下代码生成一个包含十个 1 到 5 之间随机整数的列表。

```
import random

random_ints = []
for i in range(10):
    random_ints.append(random.randint(1, 5))
```

我们还将经常使用不在标准库中的模块（和包，见下文和第 3 章）。这些需要额外安装；示例见第 3.2.2 节。

模块通常将一组类似的定义组合在一起。随着它们变得越来越复杂，将一组模块组织成一个包会很方便。包的子模块使用点语法访问。我们将经常使用 `pyplot` 模块进行绘图，它位于 `matplotlib` 包中。要导入它（假设已安装），请输入

```
import matplotlib.pyplot
```

为了避免与变量、函数或其他模块的名称冲突，我们可以将模块导入为特定名称。这对于嵌套模块或长模块名也很方便。例如，通常使用以下方式导入 `pyplot`

```
import matplotlib.pyplot as plt
```

现在，我们不必每次都输入 `matplotlib.pyplot.function()` 来使用 `function()`，而是可以输入 `plt.function()`。一个基本的绘图如下创建。

```
%matplotlib inline
plt.plot(random_ints)
plt.xlabel('trial')
plt.ylabel('random integer')
```

![](img/f1671fe7c516baaaeeac46d2008a280d_43_0.png)

第一行在 Jupyter Notebook 中是必要的，以便在单元格后直接输出图形。如果你将程序作为脚本运行，可能需要在末尾添加 `plt.show()` 来显示图形。我们将在第 3.2.1 节学习更多关于绘图和可视化的知识。

## 2.11 错误处理和故障排除

阻止程序执行的错误在初学者和经验丰富的程序员中都很常见，通常被称为 bug。本节将讨论一些常见错误，如何解释错误消息并使用它们来修复代码，以及如何编写能够处理错误而不会因小 bug 导致程序崩溃的代码。

### 2.11.1 语法错误

当代码无法被计算机理解，从而无法执行时，就会发生语法错误。这类错误很常见，但由于会产生错误信息，通常排查起来比较直接。调试过程，即追踪和修复错误，是重要的，不必害怕，从新手到专家的每个程序员都会犯错。

例如，从数学角度看，表达式 $5x + 2$ 是有效的，但在 Python 中

```
In [102]: x = 5
        5x + 2

      File "<ipython-input-102-53ff5f61ab1a>", line 2
        5x + 2
        ^
SyntaxError: invalid syntax
```

会导致语法错误。错误信息会告诉我们检测到语法错误的行和字符。表达式 $5x$ 是无效的，可以通过添加显式的乘法运算符 $5*x$ 来修复。一个更微妙的错误如下所示。

```
In [103]: if x > 5
            print(x)

      File "<ipython-input-103-b44ee23f11de>", line 1
        if x > 5
           ^
SyntaxError: invalid syntax
```

每个 `if` 语句都需要一个冒号来结束条件判断；这里没有找到冒号，因此这段代码无法执行。

如果存在多个语法错误，错误信息中会定位到第一个检测到的错误。

```
In [104]: if 5x > 5   # Errors: 5x is invalid, missing colon.
            print(5*x larger than 5)  # Error: Space separated expressions.

      File "<ipython-input-104-68cae071cbe3>", line 1
        if 5x > 5   # Errors: 5x is invalid, missing colon.
           ^
SyntaxError: invalid syntax
```

### 2.11.2 异常

与语法无关的错误被称为异常。它们可能更难排查，因为代码乍一看是正确的。异常有很多种，每种都有不同的错误信息。例如，

```
In [105]: x = 5
        1/(x-5)

ZeroDivisionError                         Traceback (most recent call last)
<ipython-input-105-7dff629e6398> in <module>
      1 x = 5
----> 2 1/(x-5)

ZeroDivisionError: division by zero
```

表示在第 2 行检测到除以零的错误。更复杂的错误会有更长的回溯信息，这些信息会传播错误，使其更容易排查。举个例子，回想一下我们计算绝对值的 `abs_val()` 函数。假设我们有一个值列表，并尝试用以下方式计算它们的绝对值：

```
In [106]: abs_val([-1, 0, 1])

TypeError                                 Traceback (most recent call last)
<ipython-input-106-68ac0f640e22> in <module>
----> 1 abs_val([-1, 0, 1])

<ipython-input-50-ecc5f98eaf28> in abs_val(x)
      1 def abs_val(x):
----> 2     if x >= 0:
      3         return x
      4     else:
      5         return -x

TypeError: '>=' not supported between instances of 'list' and 'int'
```

最近的调用导致了 `TypeError`，因为在列表和整数之间使用比较运算符 `>=` 是没有意义的。错误被追溯到之前错误地将列表作为参数传递给 `abs_val()` 的函数调用。

另外两种常见的异常是 `IndexError`，源于访问序列中不存在的索引（例如 `In [36]`），以及 `NameError`，源于调用不存在的变量（例如 `In [44]`）。随着代码变得越来越复杂，错误的数量会增加，回溯信息也会变长。因此，在编程时测试小的代码片段是一个好主意。

### 2.11.3 处理异常

假设我们想将像 `'123'` 这样的字符串转换为整数；这可以使用 `int()` 函数来完成。然而，如果字符串不像整数，例如 `'abc'`，就会发生 `ValueError`。为了平滑地处理这种异常，我们可以使用 `try` 和 `except` 语句，其语法类似于 `if`（和 `elif`）语句。

```
In [107]: string = 'not an integer'
try:
    x = int(string)
except ValueError:  # In case string is not integer-like.
    x = None
except TypeError:  # In case string is not actually a string.
    x = None

print(x)

None
```

首先，代码尝试将 `x` 赋值为 `int(string)`。如果成功，则忽略 `except` 语句。如果发生 `ValueError` 或 `TypeError`，则将 `x` 赋值为 `None`，而不是使程序崩溃。

当需要多次重复类似的计算时，例如作为某些参数的函数，`try` 和 `except` 语句特别有用。也许某些（未知的）参数值存在收敛问题，或者除以非常小的数字导致错误。与其重新启动模拟并对参数施加额外约束，我们可以平滑地处理异常，并将有问题的参数存储在列表中以供后续检查。

### 2.11.4 没有错误信息的错误

有时代码执行正常，但结果似乎有些不对劲。原因可能各不相同，从忘记负号、严重的逻辑错误，甚至根本没有错误！这些是最难排查的错误，尤其是当你不确定结果应该是什么时。我们如何确保程序没有错误，并且结果是有效的？不幸的是，我们无法保证，但有一些工具和策略可以让我们对代码充满信心。

我们再次强调，要分小块进行调试，这些小块要足够简单以便于测试，例如，有目的地编写的函数。函数还有一个额外的好处，即一旦经过广泛测试，就不太可能成为程序中的错误来源。例如，回想一下我们在 `In [50]` 中定义的计算绝对值的函数。一个简单的测试验证它对负数、正数和零都有效，如下所示。

```
In [108]: for x in [-1, 0, 1, -math.pi]:
    print(abs(x))

1
0
1
3.141592653589793
```

如果我们的程序只使用它来计算实数的绝对值，那么我们已经证明它是稳健的。它仍然可能对其他数据类型失败；参见练习 2.14 了解一般化情况。

即使所有代码片段都按预期工作，它们也可能以意想不到的方式交互。调试整个程序更加困难，但可以通过在关键位置插入 `print()` 语句形式的探针来管理。这些探针可以在执行某些条件语句或调用函数时，提供重要变量值的快照。更好的是，许多 IDE（例如 Spyder，参见第 1.2 节）都有集成的调试器，允许用户设置断点。然后，用户可以逐步执行程序，在每个断点处停止以检查变量和程序流程。

## 2.12 一个完整的程序

本节将把教程中的元素组合成一个独立的程序，以解决以下问题：

> 一个球从高度 $y_0 = 1$ 米处以速度 $v_0 = 3$ 米/秒抛出。在没有空气阻力的情况下，应该以什么角度抛出才能使它落地前（$y = 0$ 米）的水平距离最大化？

虽然这个问题可以通过解析方法解决，但在更现实的有空气阻力的情况下则无法解决。同时，程序化方法很容易修改，我们将在第 5.4 节中看到。

### 2.12.1 程序化解决方案

我们可以构建一个仅依赖于位置、速度和加速度之间关系的粗糙算法。现在考虑一维情况：在时间间隔 $\Delta t$ 内，平均速度和加速度分别为 $\bar{v} = \Delta y/\Delta t$ 和 $\bar{a} = \Delta v/\Delta t$。使用 $\Delta y = y(t + \Delta t) - y(t)$，第一个关系可以重新排列为

$$y(t + \Delta t) = y(t) + \bar{v}\Delta t \qquad (2.1)$$

这表示在某个时间 $\Delta t$ 之后，位置将增加 $\bar{v}\Delta t$。然而，给定初始条件 $y_0$ 和 $v_0$，我们只知道时间 $t$ 的速度，而不知道时间间隔 $[t, t + \Delta t]$ 内的平均速度。我们可以做一个粗糙的假设，即对于小的时间间隔，平均速度近似等于区间开始时的速度 $v(t)$。那么我们有更新规则

$$y(t + \Delta t) \approx y(t) + v(t)\Delta t. \qquad (2.2)$$

同样的论证将速度更新为

$$v(t + \Delta t) \approx v(t) + a(t)\Delta t. \qquad (2.3)$$

这个算法被称为欧拉方法，仅在底层系统呈线性行为时才是精确的。更精确的方法将在第 5.5.3 节中讨论。

作为说明这些规则的示例，我们将重新审视 In [45] 中的 `get_freefall_ypos()` 函数，并使用欧拉方法来实现它。

```
In [109]: def euler_freefall_ypos(tf, dt=.01, y0=0, v0=0):
    t, y, v = 0, y0, v0
    while t < tf:
        t = t + dt
        y = y + v*dt    # Eq.(2.2)
        v = v + (-g)*dt  # Eq.(2.3)
    return y

euler_freefall_ypos(2, dt=.01)
```

Out[109]: -19.502000000000027
注意与（二次）解析解 -19.6 的偏差。可以通过减小时间步长来降低误差，但代价是更长的模拟时间。

```
In [110]: euler_freefall_ypos(2, dt=.001)
```

Out[110]: -19.609800000000014
现在我们准备好实现一个程序化的解决方案。在程序 2.1 中，我们使用欧拉方法计算二维抛体运动轨迹，并将水平射程记录为抛射角的函数。程序 2.1 分为五个标记部分，并以打印使射程最大化的角度结束。

### 程序 2.1 计算使射程最大化的抛射角的完整程序。

```
1  ### 1) 以导入语句开始程序。
2  import math
3  
4  ### 2) 定义函数。
5  def projectile_range(x0, y0, v0, theta, dt=.01):
6      """计算从 (x0, y0) 以速度 v0 和相对于水平面的角度 theta（弧度）发射的抛体的射程。"""
7      t, x, y = 0, x0, y0
8      vx, vy = v0*math.cos(theta), v0*math.sin(theta)
9      while y >= 0:
10         # 使用欧拉方法更新。（没有水平加速度。）
11         t = t + dt
12         x = x + dt*vx
13         y = y + dt*vy
14         vy = vy - dt*g
15     return x - x0
16 
17 def deg_to_rad(angle):
18     """将角度从度转换为弧度。"""
19     return angle * (math.pi/180)
20 
21 ### 3) 定义并初始化参数。
22 g = 9.8                # 自由落体加速度。
23 x0, y0, v0 = 0, 1, 3  # 初始位置（米）和速度（米/秒）。
24 dtheta = .1            # 角度分辨率（度）。
25 angles, ranges = [], [] # 存储角度和对应射程的列表。
26 for i in range(int(90/dtheta)):
27     angles.append(i*dtheta)  # 追加 0, dtheta, 2*dtheta, ..., 直到 90 度。
28 
29 ### 4) 运行模拟。
30 for angle in angles:
31     theta = deg_to_rad(angle)
32     r = projectile_range(x0, y0, v0, theta)
33     ranges.append(r)
```

```
#### 5) 模拟分析。
max_index = ranges.index(max(ranges))
max_angle = angles[max_index]
print(max_angle)  # 29.0
```

### 2.12.2 解析解

运动学方程为

$$x(t) = v_{0x}t + x_0$$
$$y(t) = -\frac{1}{2}gt^2 + v_{0y}t + y_0$$

其中速度分量与抛射角 $\theta$ 的关系为 $v_{0x} = v_0 \cos \theta$, $v_{0y} = v_0 \sin \theta$。抛体在时间$^4$到达地面

$$t_* = \frac{1}{g} \left( v_{0y} + \sqrt{v_{0y}^2 + 2gy_0} \right),$$

对应的射程为

$$R(\theta) = x(t_*) - x(0) = \frac{v_{0x}}{g} \left( v_{0y} + \sqrt{v_{0y}^2 + 2gy_0} \right).$$

令 $dR/d\theta = 0$ 并进行一些代数运算，得到使射程最大化的角度

$$\theta_* = \cos^{-1} \sqrt{\frac{2gy_0 + v_0^2}{2gy_0 + 2v_0^2}}.$$

正如我们所预期的，$0^\circ \le \theta_* \le 90^\circ$。在有限速度下，只有当 $y_0 = 0$ 时，最优角度才是 $45^\circ$。对于 $y_0 > 0$，$\theta_* < 45^\circ$，而对于 $y_0 < 0$，$\theta_* > 45^\circ$。当 $y_0 = 1$ 米且 $v_0 = 3$ 米/秒时，$\theta_* \approx 29^\circ$。

考虑空气阻力时，方程 (2.2) 和 (2.3) 背后的逻辑保持不变。通常，更新规则的形式为

$$y(t) \approx y(t) + f(y, v, t)\Delta t$$
$$v(t) \approx v(t) + g(y, v, t)\Delta t$$
$$(2.4)$$

其中 $f(\cdot)$ 和 $g(\cdot)$ 可以是更复杂的函数。另一方面，解析解则变得复杂得多。

$^4$ 当 $y_0 < -v_{0y}^2/2g$ 时，初始高度相对于速度过低，即使以垂直角度 $\theta = 90^\circ$ 抛出，也无法达到高度 $y = 0$。

## 2.13 类

有时，将数据和函数显式地捆绑在一起是有用的。当你编写更复杂的程序，并注意到你有一组函数反复使用相同的参数（例如，相同的初始条件或参数集）时，将它们捆绑在一个 Python `class` 中会很有用。这种范式被称为*面向对象编程*。我们用一个基本的例子来说明——一个更复杂的例子推迟到第 9.1.2 节。

假设我们有一个足球，并希望在我们向前踢它时跟踪它的位置。一种方法是定义初始条件，根据给定的发射参数计算踢球的射程，更新条件，然后用新的条件再踢一次：

```
In [111]: x = 0
         x = x + projectile_range(x, y0=0, v0=1, theta=.5)
         x = x + projectile_range(x, y0=0, v0=2, theta=.5)
```

假设我们接下来想扔球，我们必须继续传递并更新相同的 `x` 参数：

```
In [112]: height = 1
         x = x + projectile_range(x2, y0=height, v0=1, theta=.4)
         x
```

Out[112]: 0.9256492548033407

面向对象的方法使用 Python 关键字 `class` 定义一个 `Ball` 对象：

```
In [113]: class Ball:
             def __init__(self, x=0, height=1):
                 self.x, self.height = x, height

             def kick(self, v0, theta, dt=.01):
                 self.x += projectile_range(self.x, 0, v0, theta, dt)

             def throw(self, v0, theta, dt=.01):
                 self.x += projectile_range(self.x, self.height, v0, theta, dt)
```

`Ball` 类有三个*方法*，可以看作是属于 `Ball` 类的函数。`__init__()` 方法很特殊——每当创建一个 `Ball` 对象时，就会调用这个方法，并将 `x` 和 `height` 属性赋给对象本身。位置参数 `self` 可以在 `Ball` 类内的任何地方访问，这意味着每个其他方法都可以访问球的位置和抛出高度。这正是功能和数据捆绑在一起的方式。

我们可以使用类似函数的语法创建 `Ball` 对象的实例：

```
In [114]: ball = Ball()
         ball.x, ball.height
```

Out[114]: (0, 1)

我们看到它的初始位置和高度已被正确初始化。接下来，我们可以调用 `kick()` 和 `throw()` 方法，它们也有 `self` 参数。这允许它们访问位置，无论球被踢或扔了多少次，并计算出结果位置。

```
In [115]: ball.kick(v0=1, theta=.5)
ball.kick(v0=2, theta=.5)
ball.throw(v0=1, theta=.4)
ball.x
```

Out[115]: 0.9256492548033407

每次踢球和扔球后，球的 $x$ 位置都会被更新并记住，以便下一次踢球或扔球使用。随着程序变得越来越复杂，这使我们能够将功能组合在一起，而无需在多个不同的地方传递相同的参数。

最后一点，`Ball` 类并不是我们遇到的第一个类。实际上，Python 列表本身就是类！

```
In [116]: x = []
print(type(x))
```

Out[116]: <class 'list'>

它们的功能与 `append()` 等方法相关联，这些方法使用相同的点语法调用。我们将使用许多模块和包，其中大部分功能都实现为类。这允许方便的使用，因为我们可以通过简单的点语法访问所有相关函数。

## 2.14 练习

2.1. 广义绝对值函数。我们在第 2.6 节实现了一个作用于标量数 $x$ 的基本版本 $f(x) = |x|$。扩展该函数，使其也能对数字列表进行操作，并返回绝对值列表作为输出。打印无法计算绝对值的元素及其索引，并将它们从最终输出中移除。预期行为如下：

```
In [117]: abs_val(-2)
```

Out[117]: 2

```
In [118]: abs_val([-1, 'not_a_number', -3])
```

Out[118]: Warning: Dropping input index 1, cannot calculate abs of 'not_a_number' [1, 3]

2.2. 随机 Python 练习。

- (a) 生成一个包含 100 个 1 到 100 之间随机整数的列表。计算该列表的平均值、中位数和众数。
- (b) 将每个整数出现的次数存储在一个字典中。
- (c) 将每个整数分配到十个组之一，代表等宽的区间 [1, 10]、[11, 20]、...、[91, 100]。继续生成随机整数，直到至少两个组包含相同数量的整数。

### 2.3. 调试实践。

让我们仔细看看程序 2.1。虽然程序能够运行并似乎给出了合理的输出，但仔细检查会发现，它与解析结果并不完全匹配（在指定精度范围内）。

- (a) 解释为什么你期望程序 2.1 中的最大射程角度能精确到小数点后一位。
- (b) 使用与文本相同的初始条件，$y_0 = 1$ m 和 $v_0 = 3$ m/s，利用解析解（第 2.12.2 节）计算精确的最大射程角度，精确到小数点后一位。
- (c) 前两部分的角度很接近，但并不完全匹配。修改程序 2.1 以绘制射程随角度变化的函数图，并描述该图有何异常之处。研究单个射程计算以确定问题所在。将时间步长减小到 dt = .001 有帮助吗？通过图形和与解析解的比较来验证。
- (d) 实现一种解决方案以提高射程计算的精度。

### 2.4. 关于素数的一切。

- (a) 编写一个函数来判断 $n$ 是否为素数。你可以假设 $n$ 是一个正整数。9,521,928,547 是素数吗？
- (b) 第 $10^4$ 个素数是多少？
- (c) 小于 $10^7$ 的数中有多少个是素数？
- (d) 绘制 $2 < n < 10^3$ 范围内 $n_{prime}/n$ 的比值图，其中 $n_{prime}$ 是 $\le n$ 的素数个数。描述你的结果。当 $n$ 继续增大时，你预期会怎样？

### 2.5. 考拉兹序列。

从一个正整数 $a_0$ 开始，考虑通过迭代应用以下规则生成的考拉兹序列：

$$a_{i+1} = \begin{cases} a_i/2 & \text{如果 } a_i \text{ 是偶数} \\ 3a_i + 1 & \text{如果 } a_i \text{ 是奇数} \end{cases}, \quad i = 0, 1, 2, \ldots$$

据推测，所有序列最终都会达到 1。例如，从 $a_0 = 10$ 开始，得到序列 [10, 5, 16, 8, 4, 2, 1]，长度 $L = 7$，即它包含 7 个元素直到达到 1。在这个问题中，我们将考虑所有从 $a_0 = 2, 3, \ldots, 10^6$ 开始的序列。

- (a) 哪个 $a_0$ 产生最长的序列？它的长度是多少？
- (b) 绘制 $L$ 作为 $a_0$ 的函数图以及 $L$ 的分布图。将 $L(a_0)$ 图限制在 $a_0 < 10^4$。
- (c) 由于每个奇数在一次迭代后都会变成偶数，而一半的偶数仍然是偶数，因此序列中奇数项的数量 $n_{\text{odd}} \le n_{\text{even}}$（除了 $a_0 = 1$）。绘制每个 $a_0$ 的比值 $r = n_{\text{odd}}/n_{\text{even}}$ 以及比值的分布图，将 $r(a_0)$ 图限制在 $2 < a_0 < 10^4$。证明对于 $a_0 > 2$，$r$ 以 $\log 2 / \log 3$ 为界。

### 2.6. 循环小数。

两个整数相除得到一个有理数 $n/m$，其十进制表示要么循环（例如 $1/11 = 0.\overline{09}$），要么终止（例如 $1/2 = 0.5$）。编写一个函数来计算 $n/m$ 的循环节长度，定义终止小数的循环节长度为 $L = 0$。绘制形式为 $1/d, d = 2, 3, \dots, 10^3$ 的分数的 $L(d)$ 图以及长度的分布图。评论你观察到的任何模式。

# 交互式计算与可视化

正如第 1 章前面所讨论的，计算环境已经从早期的集中式计算发展到分布式计算，从基于文本的终端界面发展到目前的图形化和基于 Web 的开发环境。后者提供了新的、更有趣的可能性。在本章中，我们将讨论两种这样的可能性：交互式计算和可视化。交互式计算的优势是多方面的：一个程序可以由更简单的代码块组成，每个代码块单独控制，执行后立即显示输出；模型可以自由调整，参数可以自由更改，以即时查看结果，测试假设场景，就像在虚拟实验中转动旋钮一样。有效的可视化一直是计算机建模的一个重要方面，但传统上被视为与计算分开的过程。这也可以在基于 Web 的计算环境中无缝集成，包括现场数据可视化和实时动画。在接下来的章节中，我们将描述交互元素，如小部件、可视化和动画技术，以及用于我们目的的有用库。

## 3.1 使用 Python 小部件进行交互式计算

我们可以在标准 Python 中通过 `matplotlib` 或在 Jupyter 中通过 `ipywidgets` 使用小部件进行交互式计算。典型的小部件包括滑块、按钮和菜单。用户操作与函数关联的小部件，根据小部件的状态执行计算任务。

### 3.1.1 Jupyter Notebook 中的小部件

我们首先讨论 `ipywidgets`，因为它更容易以最小的延迟构建功能性的用户界面。按照程序 A.1.1 操作接下来讨论的小部件。

要使用 `ipywidgets`，我们首先导入它并重命名为 `wgt`

```
In [1]: import ipywidgets as wgt
```

接下来，让我们创建一个按钮对象并赋值给变量 `b`

```
In [2]: b = wgt.Button(description='a button')
b
```

我们应该看到一个灰色的按钮，如图 3.1 所示。按钮对象只接受一个描述名称。当按钮绑定到一个函数以执行有用的操作时，它就变得功能化了，

```
In [3]: def hello(dummy):
        print('hello world')

b.on_click(hello)
```

这里我们定义了一个函数 `hello`，当被调用时只打印 "hello world"。我们通过 `on_click()` 方法将其绑定到按钮，将名称 `hello` 传递给它。现在，如果我们点击按钮，我们应该会在按钮下方看到打印的 `hello world`。dummy 参数需要存在，因为一个按钮对象被传递给 `hello`，而 `hello` 只是忽略了它。

要从菜单中选择一个项目，我们有 select 小部件，

```
In [4]: menu = wgt.Select(options=['a', 'b', 'c'], description='select menu')
menu
```

`Select` 菜单从 `options` 获取其项目列表，从 description 获取其名称。选中的项目可以通过 `value` 属性获取，

```
In [5]: menu.value
```

```
Out[5]: 'a'
```

选择菜单中的所有项目都如图 3.1 所示一次性显示。下拉菜单功能相同，只是它只显示选中的项目

![](img/f1671fe7c516baaaeeac46d2008a280d_55_0.png)

```
In [6]: drop = wgt.Dropdown(options=['a', 'b', 'c'], description='dropdown')
drop
```

同样，菜单项可以从 value 属性读取。另一种菜单选择方法是使用单选按钮，

```
In [7]: rb = wgt.RadioButtons(options=['a', 'b', 'c'], description='radio')
rb
```

与选择菜单相比，单选按钮更紧凑（见图 3.1）。对于二元选择，可以使用复选框小部件，

```
In [8]: chk = wgt.Checkbox(description='yes')
chk
```

它的值将返回 true 或 false

```
In [9]: chk.value
```

Out[9]: False

切换按钮做同样的事情，

```
In [10]: tb = wgt.ToggleButton(description='boolean')
tb
```

按钮在点击之间改变其色调。对于连续值，滑块小部件很有用，

```
In [11]: slider = wgt.FloatSlider(min=0, max=1, step=0.01, value=0.5)
slider
```

FloatSlider 的输入参数不言自明。也可以指定初始值。像菜单小部件一样，它的值从 value 属性读取

```
In [12]: slider.value
```

Out[12]: 0.5

存在一个等效的整数小部件，

```
In [13]: intslider = wgt.IntSlider(min=0, max=10, step=1, value=5)
intslider
```

### 3.1.2 交互式计算

现在我们可以组合一些小部件来做一些有意义的事情。Jupyter notebook 通过 interactive 函数使这变得容易，该函数自动构建适当的小部件。这是一个交互式绘图的例子，

```
import matplotlib.pyplot as plt
import numpy as np
def plotf(k, func, refresh):
    if (func == 'sin'):
        f = np.sin(k*np.pi*x)
    else:
        f = np.cos(k*np.pi*x)
    if refresh:
        plt.plot(x, f)

x = np.linspace(-1,1,101)
wgt.interactive(plotf, k=(0,2,.1), func=['sin', 'cos'], refresh=(True))
```

在上面的例子中，我们定义了一个函数 `plotf`，根据参数 `func` 绘制 $\sin(k\pi x)$ 或 $\cos(k\pi x)$。`plotf` 函数与参数一起传递给 `interactive`。根据参数的类型，`interactive` 函数将构建适当的小部件来获取其值，见图 3.2。这里，第一个参数 $k$ 被推断为实数值，因为它以 $k = (\text{min}, \text{max}, \text{step})$ 的形式传递，所以选择了一个浮点滑块。第二个参数 `func` 是一个列表，所以 `interactive` 绘制了一个包含两个项目的选择菜单。第三个参数 `refresh` 是一个布尔值，使用复选框。所有这些都是自动为我们完成的。

`interactive` 函数有效地将 `plotf` 函数绑定到小部件。当任何小部件值改变时，用户定义的函数就会被调用。在这种情况下，根据 $k$ 和函数选择的值绘制正弦或余弦函数。布尔参数 `refresh` 控制是否进行实际绘图。这在复杂计算中可以避免延迟，因为当滑块被拖动到新值时，中间的每个值都会触发新的计算和绘图。如果 `refresh` 设置为 false，我们可以修改 $k$ 和其他参数的值，而不必每次都重绘曲线。

我们也可以使用手动开关 `interactive` 来实现类似的目标。在程序 A.1.1 中，在 `plotf` 之后插入 `'manual':True` 作为 `interactive` 的第二个参数，如下所示

![](img/f1671fe7c516baaaeeac46d2008a280d_57_0.png)

### 3.1.3 Python 小部件

标准 Python 中的 `matplotlib` 也提供了交互式小部件。除了菜单之外，它们与 IPywidgets 的对应组件（如滑块和按钮）类似。与 IPywidgets 不同，`matplotlib` 库没有交互功能来自动在参数上下文中构建小部件。用户必须将小部件放置在绘图区域上。将所有内容安排到正确位置需要时间，但一旦有了模板，时间就可以最小化。其优点在于交互响应更快、延迟更少，并且用户拥有更多控制权。

程序 A.1.2 在功能上与程序 A.1.1 完成相同的工作。例如，构建单选按钮时使用以下代码：

```python
In [16]:
    fs = ['sin', 'cos']           # radio buttons
    rbox = fig.add_axes([.15, .02, .15, .15])  # list = [x, y, dx, dy]
    func = RadioButtons(rbox, fs, 0)    # active = sin (0)
```

与之前一样，函数选项包含在变量 `fs` 中。变量 `rbox` 在角落 $(x, y) = (0.15, 0.02)$ 处绘制一个单选按钮框，并延伸到另一个角落 $dx = dy = 0.15$。这里的坐标指的是绘图区域，其原点在 $(0, 0)$，并在 $x$ 和 $y$ 方向上延伸到 $(1, 1)$。实际的按钮由下一条使用 `RadioButtons` 的语句绘制。布局与图 8.10 非常相似。事实上，程序 A.1.2 使用程序 A.6.6 作为模板。通常，按钮 `func` 会绑定到一个在点击时调用的函数（参见程序 A.1.2）。

## 3.2 交互式可视化与动画

在科学计算中，可视化的力量不容小觑。当仿真和数据伴随动画时，它们会变得生动起来，因为动画在视觉上吸引参与者，并有助于理解潜在的物理过程，有时甚至包括算法。交互式可视化加深了参与度和理解。我们简要介绍两种贯穿全文使用的可视化方法：Matplotlib 动画和 vpython。

### 3.2.1 Matplotlib 动画

如前所述（第 2.10 节），Matplotlib 是 Python 中一个易于使用且功能强大的绘图包。它同样能够制作动画。基本过程是逐步更改绘图的数据，或者一次性生成所有数据集并按顺序显示。我们对前者使用 `FuncAnimation`，对后者使用 `ArtistAnimation`。两者是等效的，我们的程序两者都使用（参见第 9.1.1 节）。

具体来说，我们将通过一个示例（程序 A.1.3）讨论 `FuncAnimation`。假设我们希望实时显示一个谐波，$u(x, t) = \sin(x) \sin(\omega t)$。首先我们需要几个库，特别是 Matplotlib 的 `animation` 模块，别名为 `am`，

```python
In [17]: import matplotlib.pyplot as plt, numpy as np
import matplotlib.animation as am
%matplotlib notebook
```

魔法函数 `%matplotlib notebook` 是必要的，以便动画在 Jupyter notebook 中工作。在常规 Python 代码中不需要它。接下来我们定义一个函数来更新图形数据，

```python
In [18]: def updatefig(*args):          # args[0] = frame = t
    t = 0.1*args[0]
    u = np.sin(x) * np.sin(w*t)
    plot.set_data(x, u)          # update data
```

这个函数将被输入到 `FuncAnimation` 并由其调用，稍后会看到。进入 `updatefig` 时，第一个参数 `args[0]` 将是一个计数器，记录对该函数的调用次数，因此我们将其用作某种缩放的时间。计算数据 $u$，最后将其设置到绘图中。

使用 `FuncAnimation` 刷新绘图，

```python
In [19]: w = 1.0
x = np.linspace(0, 2*np.pi, 101)
fig = plt.figure()
plot = plt.plot(x, 0*x)[0]      # create plot object
ani = am.FuncAnimation(fig, updatefig, interval=5, blit=True)  # animate
plt.ylim(-1.2,1.2);
```

设置 $\omega$ 和 $x$ 网格后，我们创建图形并启动分配给变量 `plot` 的绘图对象。^1 我们将图形 `fig` 和最重要的更新器 `updatefig` 传递给 `FuncAnimation`，它会定期刷新绘图。我们应该看到一个脉动的正弦波。`blit` 参数使用硬件加速，如果引起问题可以省略。使用 `ArtistAnimation` 制作动画可以类似地完成。有关更多 Matplotlib 动画，请参见附录 A 中的程序 A.6.2、程序 A.7.1 等。

^1 Matplotlib 对象返回一个子对象元组，我们只需要第一个，因此使用了 [0] 索引。

### 3.2.2 VPython，3D 可视化

VPython 是一个使 3D 动画变得简单的图形库。² 它是物理和数学教育社区中流行的工具，将计算整合到课程中。我们在接下来的章节中使用它，但让我们直接通过示例程序 A.1.4 来深入了解。我们接下来讨论在本地运行 VPython，但它也可以在云端使用 GlowScript 运行（参见第 1.3 节）。

我们像导入任何其他库一样导入 `vpython`，

```python
In [20]: import vpython as vp
```

如果它生成错误消息，很可能是因为 `vpython` 尚未成为标准 Python 发行版（如 `Anaconda`）的一部分，因此我们需要先安装它。假设你的基础安装是 `Anaconda`，打开 `Anaconda` 提示符（终端）并输入
`conda install -c vpython vpython`
如果你有自定义的 Python 安装，请使用以下命令安装 `vpython`
`pip install vpython`

接下来我们创建一个包含几个 3D 对象的场景，一个 `sphere` 和一个 `box`，

```python
In [21]: scene = vp.canvas(title=('right drag to change camera,' +
                                'double drag to zoom'))
        ball = vp.sphere()
        box = vp.box(pos=vp.vector(0,0,-1.1), length=10, height=5, width=.2,
                     color=vp.color.cyan)
```

图形输出通过网页渲染，因此我们应该看到一个窗口出现在你的默认网络浏览器中。我们显式使用 `canvas` 来创建场景并为窗口添加标题，但这不是必需的，因为默认情况下会创建一个场景。

绘制的第一个对象是一个 `sphere`，具有默认属性并分配给变量 `ball`，以便稍后可以操作。第二个对象是一个 `box`，具有一些特定于 box 对象的属性。一个 `vpython` 对象可以具有许多属性，包括位置、大小、颜色等。一些属性（如位置）指的是场景的坐标系。默认情况下，我们可以将计算机屏幕视为 $x - y$ 平面，$x$ 方向向右，$y$ 方向向上，$z$ 方向从屏幕中出来。`ball`（球体中心）的默认位置在原点，因此球体位于作为背景的薄盒子前面。`vpython` 中还有其他可用的对象，如图 3.3 所示。

我们可以与场景进行交互，正如窗口标题所建议的那样：按住鼠标右键摆动相机，或按住两个按钮放大或缩小。

要使对象移动，我们只需更改位置。同样，让我们假设球体作为谐波振荡器运动，以下代码将使其正弦运动：

> ² https://www.vpython.org。

![](img/f1671fe7c516baaaeeac46d2008a280d_61_0.png)

图 3.3 选择的 vpython 对象。从左上角顺时针方向，它们分别使用 `cylinder`、`arrow`、`ring`、`pyramid`、`cone` 和 `helix` 创建。中心是 `sphere`。对象使用 POV-Ray 进行后处理以包含光线追踪效果

```python
In [22]: t = 0
while t<10:
    vp.rate(10)
    ball.pos = vp.vector(2*vp.sin(2*t),0,0)
    t += 0.1
```

我们更新 `ball.pos` 属性作为时间的函数，场景通过 `vp.rate` 进行动画。后者还控制动画速度（此处为每秒 10 帧）。在动画播放时也可以更改相机角度和缩放。

我们的许多程序要么集成了 `vpython`，要么可以轻松地集成。有关更多 `vpython` 示例，请参见附录 A 中的程序 A.3.4 等。

### GlowScript 和 Trinket 动画

GlowScript 是一种语言和平台，其行为类似于 VPython，但直接在网页浏览器中运行（参见第 1.3 节）。通常我们需要对 `vpython` 程序进行轻微修改才能在 GlowScript 中运行，例如将 `vector` 替换为 `vec`。但优点在于我们不需要安装 Python 即可运行，并且仿真可以通过简单的网络链接共享。请参见以下位置提供的精选 GlowScript 程序：

- https://www.glowscript.org/#/user/jaywang/folder/intro/

另请参见附录 A 中的示例。

Trinket 是另一个与 GlowScript 类似的平台，但修改和分享 Trinket 程序更为便捷。用户还可以将 Trinket 程序嵌入网页中。拥有 Trinket 链接的用户可以运行和修改程序，为修改后的版本创建新链接，并与他人分享。示例请参见附录 A 中的链接。

## 3.3 Sympy

科学计算依赖于成熟、通用的库。在 Python 中，这些库包括最知名的 Sympy、Numpy 和 Scipy。此外，Numba 可以帮助进行优化，以极少的额外工作加速计算。每个库都附有详尽的文档。我们首先从 Sympy 开始，对每个库进行简要讨论。

Sympy 是一个用于符号和变量代数计算的 Python 符号库。³ 它帮助我们专注于问题解决部分，避免被繁琐或费力的推导或积分等细节（其他人可能称之为数学苦差事）所困扰。它还能帮助找到手动计算可能不明显的解。与 Mathematica 或 Maple 等软件包相比，Sympy 是开源的，并且可以在 Python 中原生、无缝地工作。下面我们通过示例介绍 Sympy 的部分功能，所有这些示例都包含在程序 A.1.5 中。

### 3.3.1 数学模块

Sympy 包含数学模块和应用模块。我们首先介绍前者。

### 常量

在开始之前，我们像导入其他任何包一样导入 Sympy，

```
In [23]: from sympy import *
init_printing() # pretty print math symbols
```

`init_printing` 可在 Jupyter notebook 中启用 LATEX 格式的数学输出。Sympy 包含预定义的数学和物理常量。常见的常量有 `pi`、`E`、`I` 和 `oo`（两个字母 o），

```
In [24]: pi, E, I, oo
Out[24]: (π, e, i, ∞)
```

我们不应重新定义或覆盖这些常量。如前所述（第 2.1.2 节），虚数单位 $i$ 在 Python 中也定义为 `1j`。在 `sympy` 中使用 `I` 更为清晰，因为其代数性质得以保留。

#### 基本符号代数与微积分

为了能够操作符号和变量，我们首先需要将它们声明为代数类型，这与标准 Python 变量通过赋值获取类型不同，

```
In [25]: x, a, b, c = symbols('x a b c')
        y = a*x*x + b*x + c
        y

Out[25]: ax² + bx + c
```

`symbols` 模块返回变量 $x$、$a$、$b$、$c$，它们由引号中的字符串符号 $x$、$a$、$b$、$c$ 表示。字符串符号可以使用希腊字母，例如用 `'omega'` 表示 $\omega$（见下文）。⁴ 接下来，一个二次表达式被赋值给变量 $y$，作为标准赋值。注意，我们不能省略乘号，例如 `b*x` 产生 $bx$，而不是 `b x`，因为空格在编程语言中只是分隔符。

我们可以像操作任何代数表达式一样操作表达式 $y$。例如，我们可以对 $x$ 求导 $dy/dx$，

```
In [26]: dydx = Derivative(y,x)
        dydx

Out[26]: ∂/∂x (ax² + bx + c)
```

`Derivative` 输出符号导数运算，但不是实际的导数。要显式获得它，我们使用 `doit()` 方法，

```
In [27]: dydx.doit(), y.diff(x)

Out[27]: (2ax + b, 2ax + b)
```

`y.diff(x)` 表示对 $y$ 求导，当然给出相同的结果。不过，`Derivative` 函数有时对于显示符号运算很有用。

微分的逆运算是积分，可通过以下方式获得，

```
In [28]: integrate(y, x)

Out[28]: ax³/3 + bx²/2 + cx
```

使用 `integrate()` 方法也可以得到相同的结果，

```
In [29]: y.integrate(x)
```

以及使用

```
In [30]: Integral(y, x).doit()
```

与其对应函数类似，`Integral` 表示符号积分，但不实际执行运算，因此我们使用 `doit()` 方法。这些不定积分中省略了积分常数。

#### 代数求解器

很多时候我们需要求解方程的根。Sympy 有几个用于此任务的函数。最简单的是 `solve`，⁵

```
In [31]: solve(y,x)
Out[31]: [(-b + sqrt(-4*a*c + b**2))/(2*a), (-b - sqrt(-4*a*c + b**2))/(2*a)]
```

它接受要解的方程和要求解的变量作为输入。表达式被隐式假定为等于零，即 $y(x) = 0$。我们得到了二次方程的著名根。

另一个例子涉及 $x^3 - 1 = 0$ 的根，

```
In [32]: solve(x**3-1,x)
Out[32]: [1, -1/2 - sqrt(3)*I/2, -1/2 + sqrt(3)*I/2]
```

我们得到了复平面单位圆上的三个根，$\exp(i 2n\pi/3)$，$n = 0, 1, 2$。我们可以通过展开来验证其中一个根，

```
In [33]: expand(E**(4*pi*I/3), complex=True)
Out[33]: -1/2 - sqrt(3)*I/2
```

我们利用了 `sympy` 中的预定义常量。参数 `complex=True` 告诉 `expand` 将结果输出为实部加虚部的形式。

### 微分方程求解器

Sympy 还有一个基本的微分方程求解器。要使用它，我们需要一个函数变量类型，

```
In [34]: f = Function('f')
k = symbols('k')
dsolve(diff(f(x),x)-k*f(x),f(x)) # diff(f(x),x)==f(x).diff(x)
Out[34]: f(x) = C1*exp(k*x)
```

`Function` 模块类似于 `symbols`，但它返回一个函数类型，可以接受像 `f(x)` 这样的符号参数。与 `solve` 类似，`dsolve` 接受两个输入：微分方程 $df(x)/dx - kf(x) = 0$，以及要求解的函数 $f(x)$。

如果将 `diff` 替换为 `Derivative`，可以得到相同的结果，

```
In [35]: dsolve(Derivative(f(x),x)-k*f(x),f(x))
```

二阶微分方程 $d^2 f/dx^2 = -k^2 f$ 可以类似地求解，

```
In [36]: dsolve(diff(f(x),x,x)+k*k*f(x),f(x))
```

Out[36]: $f(x) = C_1 e^{-ikx} + C_2 e^{ikx}$

注意二阶导数通过 `diff(f(x),x,x)` 指定，其中有两个连续的 `x` 变量。

### 定积分

定积分的计算也是科学计算中最常见的任务之一，例如在量子力学中。它通过在不定积分中指定积分限来完成，

```
In [37]: integrate(sin(x)**2/x**2, (x,-oo,oo))
```

Out[37]: $\pi$

变量 `oo` 是 `sympy` 表示无穷大的方式。Sympy 可以优雅地处理 $\int_{-\infty}^{\infty} \sin^2(x)/x^2 dx$ 中的准奇点。它也可以毫无问题地处理像 $\int dx/\sqrt{x}$ 这样简单的可积奇点。

```
In [38]: integrate(1/sqrt(x), (x,0,1))
```

Out[38]: 2

然而，`sympy` 中一些看似简单的积分却一点也不简单，例如这个洛伦兹函数的积分（见练习 3.6），

```
In [39]: res = integrate(1/(x*x+a*a)**2, (x,-oo,oo))
        simplify(res)
```

Out[39]: $\begin{cases} \frac{\pi}{2a^3} & \text{for } \left| \text{periodic\_argument} \left( \frac{1}{\text{polar\_lift}^2(a)}, \infty \right) \right| < \pi \\ \int_{-\infty}^{\infty} \frac{1}{(a^2+x^2)^2} dx & \text{otherwise} \end{cases}$

函数 `simplify` 在将结果简化为简单项方面非常有帮助，但在此情况下失败了（另见第 6.1.2 节）。这里的困难在于 `sympy` 在做假设时非常谨慎。被积函数 $1/(x^2 + a^2)^2$ 中的常量 $a$ 本意是实数且为正，但 `sympy` 并不这样假设。因此，如果我们希望结果尽可能简单，就需要给它一点帮助。

方法是显式声明符号 $a$，如下所示，

```
In [40]: a = symbols('a', positive=True)  # specify conditions to help simplify
        integrate(1/(x*x+a*a)**2, (x,-oo,oo))
```

Out[40]: $\frac{\pi}{2a^3}$

通过指定 `positive=True`，它知道 $a$ 是实数且为正，因此 `sympy` 无需对 $a$ 的参数（如果它是复数）进行假设。

---
³ https://www.sympy.org。可以在 https://live.sympy.org 无需安装直接运行 Sympy。

⁴ 也可以通过 `from sympy.abc import *` 导入所有字母和希腊符号。优点是我们无需单独定义符号。缺点是它可能会覆盖前面提到的默认变量，例如数学常量，除非它是作为第一行在其他任何内容之前导入的。即便如此，变量通过赋值被覆盖为其他内容的情况也很常见，因此如果我们希望用它表示其他内容，就必须通过 `symbols` 再次声明。因此，务必使用 `abc` 模块以节省输入，但要小心变量覆盖。这又是那句格言：能力越大，责任越大。

⁵ Sympy 还有另一个强大的求解器 `solveset`，见第 9.2 节。

通常，在热力学中我们需要计算如下形式的积分，

```python
In [41]: p=0.5
res = Integral(x**p/(exp(x)-1), (x,0,oo))
res
```

Out[41]: $\int_{0}^{\infty} \frac{x^{0.5}}{e^{x}-1} dx$

这类积分在黑体辐射或玻色-爱因斯坦凝聚中经常出现。它们无法解析地化简为更方便的形式，因此通常需要代入数值计算，

```python
In [42]: N(res), res.n(10)
```

Out[42]: (2.31515737339412, 2.315157373)

`N` 函数和 `n( )` 方法给出相同的结果。后者的优点在于可以指定有效数字的位数，本例中为 10 位。

高斯积分也很常见，可以通过以下方式计算，

```python
In [43]: n = symbols('n', integer=True, positive=True)
res = integrate(exp(-x*x) *x**n, (x,0,oo))
res
```

Out[43]: $\frac{1}{2}\Gamma(\frac{n}{2} + \frac{1}{2})$

结果用特殊的 $\Gamma$ 函数（见后文）表示。为了得到 $n$ 的具体值，我们使用 `subs` 方法。以下代码给出了 $n = 2$ 时的值，

```python
In [44]: res.subs(n,2), N(res.subs(n,2))
```

Out[44]: $(\frac{\sqrt{\pi}}{4}, 0.443113462726379)$

请注意非数值格式和数值格式的区别。

#### 展开系数

在量子力学中，计算展开系数通常是必要的。SymPy 可以大大简化这些任务。

假设我们希望将无限深势阱（见第 7.3.1 节）中的初始波函数 $\psi(x) = x(a-x)$ 展开为

$\psi(x) = \sum_{n} c_{n}\psi_{n}(x), \quad c_{n} = \int_{0}^{a} \psi(x)\psi_{n}^{*}(x) dx. \qquad (3.1)$

在 SymPy 中，结果为，

```python
In [45]: psi = lambda x: x*(a-x)
psin = lambda n, x: sqrt(2/a)*sin(n*pi*x/a)
a = symbols('a', positive=True)
A = Integral(psi(x)**2, (x,0,a))  # norm
cn = Integral(psi(x)*psin(n, x), (x,0,a))/sqrt(A)
cn
```

Out[45]: $\frac{1}{\sqrt{\int_{0}^{a} x^{2}(a-x)^{2} dx}} \int_{0}^{a} \frac{\sqrt{2x}}{\sqrt{a}} (a-x)\sin(\frac{\pi a}{a}n) dx$

```python
In [46]: cn = cn.doit()
cn
Out[46]: \frac{\sqrt{30}}{a^{\frac{5}{2}}} \left( -\frac{2(-1)^n \sqrt{2n^3}}{\pi^3 n^3} + \frac{2\sqrt{2n^3}}{\pi^3 n^3} \right)
```

由于波函数 $\psi(x)$ 未归一化，需要计算归一化常数 $A$。化简后，我们得到

```python
In [47]: simplify(cn)
Out[47]: \frac{4\sqrt{15}}{\pi^3 n^3} ((-1)^n + 1)
```

注意，像 $a$ 这样的有量纲参数会消去，因为系数 $c_n$ 是无量纲的。结果表明，只有当 $n$ 为奇数时，系数才非零。这是由于初始波函数的对称性所致。关于非对称波函数，请参见练习 3.5。

系数的一个性质是 $c_n^2$ 表示找到状态 $\psi_n(x)$ 的概率，因此所有概率之和应为 1，即 $\sum_n c_n^2 = 1$。让我们来验证一下，

```python
In [48]: res = Sum(cn**2, (n,1,oo))
res
Out[48]: \sum_{n=1}^{\infty} \frac{240}{\pi^6 n^6} ((-1)^n + 1)^2
```

这只是一个未求值的求和式。为了求值，我们使用 `doit` 方法，

```python
In [49]: res.doit()
Out[49]: -\frac{480}{\pi^6} \text{Li}_6(e^{i\pi}) + \frac{32}{63}
```

结果用一个称为对数积分的特殊函数表示，我们在此不深入讨论。对结果使用 `simplify` 也效果不大，所以我们直接进行数值计算，

```python
In [50]: res.doit().n()
Out[50]: 1.0
```

这是预期的结果。

### 特殊函数

历史上，特殊函数（见 Boas 2006）主要通过解析方法发展而来，但即使在数字计算时代，它们仍然发挥着重要作用。我们之前已经见过 $\Gamma$ 函数。SymPy 拥有丰富的特殊函数库。以下是一些例子，

```python
In [51]: erf(x), gamma(x), airyai(x), jn(n,x)
Out[51]: (erf(x), \Gamma(x), Ai(x), j_n(x))
```

> $^6$ 那些仍然保留着求和与积分表（见 Abramowitz and Stegun 1970, Gradshteyn and Ryzhik 1980）的人可能会记得 $\sum_{n=1,3,5...} 1/n^2 = \pi^2/8$，$\sum_{n=1,3,5...} 1/n^4 = \pi^4/96$，$\sum_{n=1,3,5...} 1/n^6 = \pi^6/960$。最后一个求和式直接适用于我们的情况。

![](img/f1671fe7c516baaaeeac46d2008a280d_68_0.png)

它们分别是误差函数 erf(x)、伽马函数 Γ(x)、艾里函数 Ai(x) 和球贝塞尔函数 j_n(x)。

我们接下来会遇到一些。为了直观感受它们的形状，我们可以用 `plot` 函数绘制它们，

```python
In [52]: plot(airyai(x)) # 可能需要运行两次
```

艾里函数 Ai(x) 如图 3.4（左）所示。默认情况下，绘图使用自适应采样来输出平滑曲线。`plot` 函数便于绘制任何代数表达式。

一些特殊函数用积分形式表示，

```python
In [53]: integrate(exp(-x*x), (x, 0, a)) # 误差函数
Out[53]: √π/2 erf(a)
```

SymPy 甚至有狄拉克函数 δ(x − a)，

```python
In [54]: integrate(f(x)*DiracDelta(x-a), (x, -oo, oo))
Out[54]: f(a)
```

另一个曾被遗忘但最近在许多应用中重新兴起的特殊函数是朗伯 W 函数，它定义为方程 We^W − x = 0 的解，

```python
In [55]: W = symbols('W')
        solve(W*exp(W)-x, W)
Out[55]: [LambertW(x)]
```

SymPy 将此函数命名为 LambertW。

例如，黑体辐射中的维恩位移定律可以用 W 函数求解。该解曾被认为只有数值形式。最近发现它可以用 W 函数求解。频率 $\nu$ 的黑体辐射谱由 $f(x) = x^3/(\exp(x) - 1)$ 给出，其中 $x = h\nu/kT$。峰值频率出现在 $df/dx_m = 0$ 处，这给出了关系式 $\nu = CT$，$C = kx_m/h$。

```python
In [56]: eqn = Derivative(x**3/(exp(x)-1),x)
        res = solve(eqn.doit(),x)  # 频率，x=hv/kT
        res
Out[56]: [LambertW(-3/e^3)+3]
```

我们使用 `doit()` 方法进行微分，并求解得到的超越方程 $(x - 3)\exp(x) + 3 = 0$，该方程可用 $W$ 函数求解。注意解以包含一个元素的列表形式给出。

数值上，

```python
In [57]: N(res[0])
Out[57]: 2.82143937212208
```

我们使用 `res[0]`，因为它在一个列表中，即使只有一个解。因此，我们得到了频率形式的维恩定律 $\nu = 5.88 \times 10^{10} T$ Hz/K。可以用类似的方法得到其波长形式（见练习 3.4）。

#### 线性方程与特征值

大多数矩阵和线性方程组都是通过数值方法处理的。但用代数方法处理低维系统的问题仍然是有启发性的，甚至是可取的，这有助于理解某些变量如何缩放（见第 6.1 节）或过程如何展开。

让我们看一个两个方程的问题。现在我们引入一些带下标的变量，

```python
In [58]: x, y = symbols('x y')
        a1, a2 = symbols('a1 a2')
        b1, b2 = symbols('b1 b2')
        c1, c2 = symbols('c1 c2')
        eqns = [a1*x + a2*y-c1,
                b1*x + b2*y-c2]
        eqns
Out[58]: [a1*x + a2*y - c1, b1*x + b2*y - c2]
```

变量字符串后的数字会作为下标打印。表达式 `eqns` 包含两个关于未知数 $x$ 和 $y$ 的线性方程。它们的解为

```python
In [59]: res = solve(eqns, x, y)
        res
Out[59]: {x: (-a2*c1+b2*c1)/(a1*b2-a2*b1), y: (a1*c2-b1*c1)/(a1*b2-a2*b1)}
```

我们向 `solve` 指定了两个未知数，而不是一个。

更熟悉的方式是使用矩阵表示法

```python
In [60]: A = Matrix([[a1,a2],[b1,b2]])
A
```

```
Out[60]: [a1 a2]
        [b1 b2]
```

`Matrix` 以行（列表的列表）作为输入，并将它们堆叠形成矩阵。如果给定单个列表，则将其解释为列矩阵。为了求解形式为 $Ax = c$ 的线性系统，其中 $x$ 和 $c$ 是列矩阵，我们有以下代码。

```python
In [61]: solve(A*Matrix([x, y])-Matrix([c1, c2]), Matrix([x, y]))
```

```
Out[61]: {x: (-a2*c1+b1*c1)/(a1*b2-a2*b1), y: (a1*c1-b1*c1)/(a1*b2-a2*b1)}
```

为了演示特征值问题，我们从一个对称矩阵（厄米矩阵）开始，

```python
In [62]: B = A.subs([[b1,a2], [b2,a1]])  # 对称矩阵
B
```

```
Out[62]: [a1 a2]
        [a2 a1]
```

其中替换包含在一对列表中，因此 $b_1 \rightarrow a_2$ 且 $b_2 \rightarrow a_1$。

特征值和特征向量通过 `eigenvects` 方法获得，

```python
In [63]: B.eigenvects()
```

```
Out[63]: [(a1 - a2, 1, [[-1], [1]]), (a1 + a2, 1, [[1], [1]])]
```

结果以元组列表的形式给出，每个元组包含特征值、简并度（重数）和未归一化的特征向量。

### 3.3.2 应用模块：物理学

SymPy 还有几个用于特定物理系统的模块。我们现在讨论一些旨在以符号方式探索系统的精选模块。

#### 量子简谐振子

量子简谐振子是量子力学中最重要的、最优雅的问题。可以在 `sympy` 中有意义地探索它，而无需过多涉及数学细节。

我们从导入特定模块和一些定义开始，

```python
In [64]: from sympy.physics.qho_1d import E_n, psi_n, hbar
        n = symbols('n', integer=True, positive=True)
        m, omega = symbols('m omega', positive=True)
        x, a = symbols('x a')
        E_n(n, omega), psi_n(0,x,m,omega)
```

#### 氢原子

氢原子是量子力学在解释实际物理系统实验观测性质方面取得的首个成功，它验证了量子力学是一个根本上正确的理论。

氢原子的能量和波函数可在 `hydrogen` 模块中找到。

```
In [68] : from sympy.physics.hydrogen import E_nl, R_nl
    n, l = symbols('n l', integer=True, positive=True)
    Z, r = symbols('Z r', positive=True)
    E_nl(n,Z)
```

Out [68] : $-\frac{Z^{2}}{2 n^{2}}$

能量 $E_n$ 以原子单位（见第 7.3.3 节）给出，且仅依赖于量子数 $n$，不依赖于 $l$，这是一个例外而非普遍规律。波函数则同时依赖于 $n$ 和 $l$，例如：

```
In [69]: R_nl(2,0,r)
Out[69]: \frac{\sqrt{2}}{4} (-r + 2) e^{-\frac{r}{2}}
```

半径 $r$ 同样以原子单位（玻尔半径）给出。我们可以绘制径向概率密度图：

```
In [70]: plot((r*R_nl(2,0,r))**2, (r,0,10))  # 可能需要重新运行该单元格
```

输出结果如图 3.4 所示。
我们也可以计算给定态下半径的期望值 $\langle r \rangle = \int R_{nl}^2(r) r r^2 dr$：

```
In [71]: res = Integral(R_nl(2,0,r)**2*r**3, (r,0,oo))  # <r>
       res
Out[71]: \int_{0}^{\infty} \frac{r^3}{8} (-r + 2)^2 e^{-r} dr
```

```
In [72]: res.doit()
Out[72]: 6
```

半径倒数的期望值 $\langle 1/r \rangle$ 为：

```
In [73]: res = Integral(R_nl(2,0,r)**2*r, (r,0,oo))  # <1/r>
       res.doit()
Out[73]: \frac{1}{4}
```

态 $n, l = n, n-1$ 是一个特殊态，其概率集中在一个薄球壳内，称为圆轨道态。$\langle r \rangle$ 和 $\langle 1/r \rangle$ 的期望值为：

```
In [74]: integrate(R_nl(n,n-1,r)**2*r**3, (r,0,oo)), integrate(R_nl(n,n-1,r)**2*r, (r,0,oo))
Out[74]: \left( \frac{2^{2n-2} n^{-2n+2} \left(\frac{2}{n}\right)^{-2n-1} \Gamma(2n+2)}{n^2 (2n-1)!}, \frac{2^{2n-2} n^{-2n+2} \left(\frac{2}{n}\right)^{-2n+1} \Gamma(2n+1)}{n^2 (2n-1)!} \right)
```

简化结果得到：

```
In [75]: simplify(_)
Out[75]: \left( n^2 + \frac{n}{2}, \frac{1}{n^2} \right)
```

`simplify(_)` 中的下划线参数表示简化上一个结果。对于大的 $n$，值 $\langle r \rangle \sim n^2$，表明圆轨道态的尺寸按 $n^2$ 缩放。实际上，这是对处于 $n$ 态原子尺寸的一个良好估计。另一方面，值 $\langle 1/r \rangle = 1/n^2$ 是精确的，与量子数 $l$ 无关。

## 3.4 Numpy 库

Numpy 库可以说是 Python 数值计算的支柱。它提供了高级的数组功能，并具有编译代码的速度。它在后续章节中被广泛使用。本节我们将描述几个常见特性，并在程序 A.1.6 中提供工作模板。

### 常量

Numpy 包通常命名为 `np`：

```
In [76]: import numpy as np
```

它还定义了常用的基本数学常数：π、e、∞ 和 nan：

```
In [77]: np.pi, np.e, np.inf, np.nan
```

```
Out[77]: (3.141592653589793, 2.718281828459045, inf, nan)
```

类型 `nan` 表示“非数字”，通常是未定义操作（如除以零或溢出）的结果。如果在计算后意外出现它，很可能意味着出了问题，应找出并修复原因。

### 数组创建

```
In [78]: np.zeros(3), np.ones(3)
```

```
Out[78]: (array([0., 0., 0.]), array([1., 1., 1.]))
```

模块 `zeros` 和 `ones` 分别返回初始化为零和一的数组。数据类型默认为双精度浮点数，或简称浮点数，尽管 numpy 数组可以有其他常见数据类型，如整数、布尔值、文本等（第 2 章）。实际上，`arange()` 默认创建整数数组：

```
In [79]: np.arange(3)
```

```
Out[79]: array([0, 1, 2])
```

它类似于列表的 `range`，但行为像 numpy 数组。另一个有用的数组是用 `linspace` 创建的：

```
In [80]: np.linspace(-1,1,5,retstep=True)
```

```
Out[80]: (array([-1. , -0.5,  0. ,  0.5,  1. ]), 0.5)
```

此示例创建一个包含五个等间距点的数组，范围在 [-1, 1] 之间（包含端点）。可选地，通过 `retstep=True` 可以返回间距。

我们也可以从现有的类数组数据创建 numpy 数组：

```
In [81]: a = np.array([1., 2., 3.])
a
Out[81]: array([1., 2., 3.])
```

将一个列表传递给 `array`，现在 `a` 是一个三元素数组，而不是列表。

### 数组索引和切片

与列表（第 2 章）类似，numpy 数组可以通过整数索引访问：

```
In [82]: a[0], a[1], a[-1], a[-2]
Out[82]: (1.0, 2.0, 3.0, 2.0)
```

我们应始终明确：数组索引从 0 开始，负索引从后向前计数，最后一个元素是 `a[-1]`。

数组切片可用于选择一系列元素（见第 2.4.2 节，以及第 4.5 节的高级索引）：

```
In [83]: a[1:2]
Out[83]: array([2.])
```

`a[m:n]` 表示法包含 `m` 但不包含 `n`，因此我们上面只得到一个元素的数组。如果省略第一个索引，选择从数组开头开始。如果省略第二个索引，则默认为数组末尾。

```
In [84]: a[:2], a[2:]
Out[84]: (array([1., 2.]), array([3.]))
```

### 逐元素算术

numpy 数组一个非常有用的功能是逐元素操作。

```
In [85]: b = np.array([2,2,2])
a + b, a-b
Out[85]: (array([3., 4., 5.]), array([-1., 0., 1.]))
```

这里，整数数组 `b` 被加到或从 `a` 中减去，操作是逐元素进行的。此类操作称为逐元素操作或向量操作。注意 `b` 是一个整数数组。在数值计算中，浮点数比整数更高级（如前所述，第 2.1.2 节），因此在这些操作中整数被转换为浮点数，结果也是浮点数。

同样的向量操作适用于乘法和除法：

```
In [86]: a * b, a/b
Out[86]: (array([2., 4., 6.]), array([0.5, 1., 1.5]))
```

向量操作避免了显式循环，并且可以比显式循环更快，因此是首选。⁸

### 数组广播

我们甚至可以在数字（标量）和数组（向量）之间进行向量操作。考虑以下代码：

```
In [87]: 2 + a, np.array([2,2,2]) + a
Out[87]: (array([3., 4., 5.]), array([3., 4., 5.]))
```

在第一种情况下，我们将一个整数加到数组上；在第二种情况下，我们将一个整数数组加到数组上。结果是相同的。第一种情况发生的是，标量数字被有效地（但不是实际上）转换为相同长度的整数数组，并通过向量操作加到浮点数数组上。这种转换称为广播。从概念上讲，标量被视为一个在每个维度上具有相同分量的向量。

广播不适用于不同长度的向量。以下将产生错误：

```
In [88]: np.array([2,2]) + a
ValueError: operands could not be broadcast together with shapes (2,) (3,)
```

乘法和除法的广播方式相同：

```
In [89]: 2*a, np.array([2,2,2])*a
Out[89]: (array([2., 4., 6.]), array([2., 4., 6.]))
```

### 数组操作

Numpy 提供了几个方便的数组操作模块。以下代码对两个数组的乘积求和：

```
In [90]: a = np.arange(3)
        b = np.array([2,2,2])
        np.sum(a * b)
Out[90]: 6
```

> ⁸ 偶尔会听到诸如“代码是 Pythonic 的”这样的说法。什么是 Pythonic 的是主观且难以量化的，但在可能的情况下使用向量操作被认为是 Pythonic 的。如果我们定义 Pythonic，我们会说代码是 Pythonic 的，如果它是 RARE：可读且合理高效。只要它能完成任务，风格是次要的。

结果类似于两个向量的标量积。确实，有一个专门用于此目的的函数，

```
In [91]: np.dot(a, b)
Out[91]: 6
```

当涉及多维数组时，两个函数的区别就显现出来了。`dot` 的行为类似于矩阵乘法。

如果数组表示向量的三个分量，我们可以计算向量积，

```
In [92]: np.cross(a, b)
Out[92]: array([-2,  4, -2])
```

实际上，我们在计算交叉电磁场中的力时使用了这个函数（参见程序 A.3.5）。

有时我们需要反转数组元素的顺序。我们可以这样做：

```
In [93]: np.flip([1,2,3])
Out[93]: array([3, 2, 1])
```

要向数组中插入一个元素，我们使用 `insert` 函数，

```
In [94]: np.insert(a, 1, -1)
Out[94]: array([ 0, -1,  1,  2])
```

调用 `insert(a, index, value)` 会在数组 `a` 的 `index` 位置之前插入一个值。这与列表的工作方式相同（第 2.7.3 节）。原始数组不会被修改，只会返回一个副本。也可以进行多次插入。例如，

```
In [95]: np.insert(a, [1,3], [-1,-2])
Out[95]: array([ 0, -1,  1,  2, -2])
```

在上面的例子中，第一个列表包含索引 [1,3]，第二个列表中的值 [-1, -2] 将被插入到这些索引之前。由于原始数组 `a` 只有三个元素，第二个索引 3 被解释为在最后一个位置之后进行插入。因此，它被插入到末尾（实际上是追加）。

### 二维数组

上面描述的数组创建例程可用于创建 $n$ 维数组。例如，要初始化一个 $3 \times 3$ 的二维数组，

```
In [96]: np.zeros((3,3))
Out[96]: array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.]])
```

对于矩阵计算，需要特殊的二维数组。以下创建一个对角二维数组，

```
In [97]: A = np.diag([1., 2., 3.], k=0)
A
Out[97]: array([[1., 0., 0.],
       [0., 2., 0.],
       [0., 0., 3.]])
```

参数 k 表示偏离对角线的距离。如果为零，可以省略。
对于非零的 k，将创建一个偏离对角线的矩阵，

```
In [98]: B = np.diag([1., -1.], k=1)
B
Out[98]: array([[ 0.,  1.,  0.],
       [ 0.,  0., -1.],
       [ 0.,  0.,  0.]])
```

距离 1 指的是紧邻主对角线上方的那条对角线，它需要列表中给出的两个值。类似地，可以创建紧邻主对角线下方的对角线：

```
In [99]: C = np.diag([1., -1.], k=-1)
C
Out[99]: array([[ 0.,  0.,  0.],
       [ 1.,  0.,  0.],
       [ 0., -1.,  0.]])
```

顺便说一下，我们可以使用转置来获得相同的结果，

```
In [100]: np.transpose(B)
```

组合这三个数组，我们得到一个所谓的三对角数组，

```
In [101]: A*B*C
Out[101]: array([[ 1.,  1.,  0.],
       [ 1.,  2., -1.],
       [ 0., -1.,  3.]])
```

逐元素操作在二维数组中也很明显。

### 函数

Numpy 提供了大多数基本函数。这些函数支持标量输入和数组输入的向量操作。例如，以下代码给出绝对值，

```
In [102]: x = np.linspace(-1,1,5)
np.abs(x)
Out[102]: array([1. , 0.5, 0. , 0.5, 1. ])
```

该函数既适用于标量值，也适用于数组的逐元素操作。这类函数称为 u 函数，或通用函数。
用户定义的函数也可以是 u 函数。我们定义一个二次函数如下，

```
In [103]: def f(x):
    return x*x

f(x)

Out[103]: array([1. , 0.25, 0. , 0.25, 1. ])
```

该函数在数组和单个值上都能按预期工作。这是因为两个数组的乘法是向量操作，如前所述。

然而，如果存在不能自然地逐元素执行的操作，将数组传递给函数可能会失败。下面是一个阶跃函数，根据输入的符号返回 1 或 0。它适用于标量输入，但由于 if 语句，对数组输入会失败。为了修复它，我们使用 vectorize 模块，

```
In [104]: def g(x):
    if x>0: return 1
    else:   return 0

gvec = np.vectorize(g)
gvec(x)

Out[104]: array([0, 0, 0, 1, 1])
```

向量化后的函数 gvec 现在可以同时处理标量和向量输入。

最后，如第 2 章和第 8 章所述，numpy 有随机数生成器，可以返回单个值或 [0, 1) 之间的随机值数组。

```
In [105]: np.random.random(), np.random.random(3)

Out[105]: (0.8887652855521309, array([0.98739968, 0.20369024, 0.84627868]))
```

我们也可以用以下方式生成随机整数：

```
In [106]: np.random.randint(low=0, high=10), np.random.randint(0,10,3)

Out[106]: (7, array([0, 5, 1]))
```

我们将在下一节中使用随机数数组。

## 3.5 Scipy 库

Scipy 之于数值计算，就如同 Sympy 之于符号计算。这两个库加上 Numpy 是 Python 中科学计算的强大互补工具箱。接下来，我们从程序 A.1.7 中介绍 scipy 的部分功能。

### 定积分

正如稍后将讨论的（第 4.2 节），数值积分是科学计算中的一项常见任务。虽然 sympy 可以执行解析积分（第 3.3 节），但实践中遇到的许多积分过于复杂，无法得到解析解，数值积分是唯一的方法。

Scipy 有一个强大的数值积分例程 `quad`，

```
import numpy as np
from scipy.integrate import quad
```

它要求我们提供被积函数和积分限，

```
f = lambda x: 1/np.sqrt(x)
quad(f, 0, 1)
```

Out[108]: (2.0000000000000004, 5.10702591327572e-15)

在这个例子中，被积函数 $1/\sqrt{x}$ 在 `lambda` 函数 `f()` 中定义（第 2.5 节），积分限是 [0, 1]。结果以一对值的形式返回：积分值和估计的绝对误差。这里，结果 2 实际上是精确的，误差处于双精度极限。注意 $x = 0$ 是被积函数中的一个奇点，但它是一个可积奇点。显然 `quad` 很好地处理了这个可积奇点。

Scipy 也能处理具有开放区间的积分。以下洛伦兹积分是在 $[0, \infty)$ 范围上的，

```
a = 1.0
f = lambda x: 1/(x*x+a*a)**2
quad(f, 0, np.inf)
```

Out[109]: (0.7853981633974483, 1.9448610022155054e-09)

回顾第 3.3 节，精确结果应为 $\pi/4$。实际结果与之吻合到 16 位数字，因此在这种情况下估计误差相当保守。这是因为被积函数随着 $x$ 增大而迅速衰减，所以积分收敛很快。

我们并不总是那么幸运能遇到快速收敛的积分。例如，

```
f = lambda x: np.sin(x)**2/x**2
quad(f, 0, np.inf)
```

Out[110]: (1.5708678849453774, 0.0015587759422626135)

这个积分从 `scipy` 生成了一条警告消息（未显示），关于收敛缓慢。确实，与精确结果 $\pi/2$（第 3.3 节）相比，我们现在只有四位数字的精度。这是因为这个积分像 $1/a$ 一样缓慢收敛（对于大的 $a$），比洛伦兹积分慢得多。因此，`quad` 在精度方面遇到了困难。如果需要更高的精度，则需要手动干预（参见练习 3.3）。

### 展开系数再探

早些时候，我们用 `sympy` 得到了无限深势阱中粒子的展开系数公式 (3.1)。我们几乎可以直接复制粘贴相同的代码，用 `scipy` 进行相同的数值计算，如下所示。

```
In [111]: psi = lambda x: x*(a-x)
         psi2 = lambda x: psi(x)**2
         psin = lambda n, x: np.sqrt(2/a)*np.sin(n*pi*x/a)
         f = lambda x: psi(x)*psin(n,x)
         pi = np.pi
         a = 1
         A = quad(psi2, 0, a)[0]   # 范数
         for n in range(1,5):
             print(n, quad(f, 0, a)[0]/np.sqrt(A))
```

Out[111]: 1 0.9992772459953339
          2 5.870202015831392e-17
          3 0.03701026837019757
          4 -6.221452546292864e-17

唯一的改变是将正弦和平方根函数替换为 Numpy 版本$^{10}$，并将两个函数 $\psi$ 和 $\psi_n$ 的乘积合并到一个 $\lambda$ 函数中，因为与符号计算不同，`quad` 例程不解析代数表达式，需要标准函数作为输入。结果表明，系数 $c_2 = c_4 \simeq 0$（达到双精度），正如预期的那样，对于所有偶数 $n$ 也是如此。第一项 $c_1$ 占主导地位，从概率角度看更是如此，因为 $c_1^2 = 0.99855$，而下一项仅为 $c_3^2 = 0.00136$。有了这些数字，我们就可以将注意力转向理解原因（练习 3.5），而不会过于忙于手动计算。我们留给感兴趣的读者去证明概率之和趋近于 1，这是一个用 Sympy 代数证明的结果（第 3.3 节）。

### 微分方程求解器

数值求解常微分方程（ODE）是科学计算中一项非常重要的任务。事实上，我们将在第 5 章讨论用 ODE 表示的物理问题的解。我们也可以用 `scipy` 积分器求解 ODE。通用积分器称为 `odeint`。为了演示这个过程，假设我们希望找到一个粒子在粘性力方程 (8.2)（或线性阻力方程 (5.12)）下的速度随时间变化的函数，$dv/dt = -bv$。由于其简单性并且有解析解方程 (8.3)，数值求解它并与精确解进行比较是有启发性的。

`odeint` 模块需要关于 ODE 的信息，这些信息通过用户定义的函数提供。该函数将被 `odeint` 调用以执行积分。在我们的例子中，它看起来像这样，

```
In [112]: from scipy.integrate import odeint
         def drag(v, t):
             b = 1.0
             return -b*v
```

`drag` 函数只返回 ODE 的右侧，即导数 $dv/dt$，在这种情况下它只依赖于 $v$ 本身。通常它也可能依赖于时间。

$^{10}$ 实际上我们也可以使用 Sympy 函数，但使用完全数值化的 Numpy 版本更快。

尽管在这个简单示例中并非如此。由于这种可能性，当 `odeint` 调用该函数时，它会将时间 $t$ 作为第二个参数传递。

接下来，我们将函数名称、初始条件以及期望获得解的时间点列表提供给 `odeint`，

```
In [113]: t = np.linspace(0,1,5)  # time grid
         v = 1.0                # initial velocity
         odeint(drag, v, t)

Out[113]: array([[1.        ],
                [0.7788008 ],
                [0.60653067],
                [0.47236657],
                [0.36787947]])
```

在内部，`odeint` 模块多次调用 `drag` 函数，并利用其返回的信息来计算指定时刻的解（参见第 5 章）。与精确速度相比，对于这个简单问题，数值解非常精确。要解决不同的问题，我们只需更改函数本身以返回正确的导数（即方程右端项）。

从公式 (8.2) 可以看出，$dx/dt = v$ 和 $dv/dt = -bv$ 是两个耦合的常微分方程，也就是说，位置 $x$ 依赖于速度 $v$。我们现在有了速度。能否同时获得位置？事实上，常微分方程求解器 `odeint` 对于耦合的常微分方程也能完美工作。需要做的是通过用户定义的函数提供右端的所有项。对于这两个常微分方程，其定义如下：

```
In [114]: def drag2(y, t):
             b = 1.0
             v = y[1]
             return [v, -b*v]
         y = [0., 1.]          # y=[x, v], initial pos and velocity
         odeint(drag2, y, t)

Out[114]: array([[0.        , 1.        ],
                [0.22119922, 0.77880078],
                [0.39346933, 0.60653067],
                [0.52763344, 0.47236656],
                [0.63212055, 0.36787945]])
```

新函数 `drag2` 看起来与旧函数类似，但由 `odeint` 传递的第一个参数 `y` 是一个包含位置和速度值 $[x, v]$ 的列表，而不仅仅是 $v$。这是因为初始条件必须包含位置和速度两个值，因此 `odeint` 推断这是一个包含两个常微分方程的系统。它也期望从 `drag2` 获得两个导数，该函数在列表 $[v, -bv]$ 中正确地返回了它们。现在输出数组有两列，第一列包含位置，第二列包含速度，这与单个常微分方程的情况当然是一样的。行数等于时间点的数量。

### 特殊函数

`scipy` 库拥有与 `sympy` 一样全面的特殊函数。它包含常用的函数，例如：

```
In [115]: from scipy.special import erf, gamma, lambertw, spherical_jn
        x = 0.5
        erf(x), gamma(x), lambertw(x)

Out[115]: (0.5204998778130465, 1.7724538509055159, (0.35173371124919584+0j))
```

注意 Lambert W 函数被命名为 `lambertw`，没有像 `sympy` 中那样使用大写字母。尽管特殊函数非常有用且必不可少，我们将在接下来的讨论中简要介绍其中的两个。

### 方程求解器

`scipy` 中有几个求根函数，包括 `fsolve` 和 `bisect`。考虑之前提到的维恩位移定律（第 3.3 节）。数值上，定义方程的解如下所示：

```
In [116]: from scipy.optimize import fsolve, bisect
        f = lambda x: (x-3)*np.exp(x)+3  # freq, x = hv/kT
        fsolve(f, [1., 3.])

Out[116]: array([2.27881059e-12, 2.82143937e+00])
```

待求解的方程由 `lambda` 函数给出，并作为第一个参数输入到 `fsolve`。第二个参数是根的初始猜测值列表。它们不必精确，但应尽可能接近真实根。`fsolve` 返回相同数量的根。在两个猜测值中，一个收敛到了平凡根零，另一个收敛到了实际根。为了更好地控制结果，二分法更好，我们稍后讨论。

如第 3.3 节所述，在 Lambert W 函数被重新发现之前，上述数值解被认为是解决该问题的唯一方法。有了用 W 表示的解，我们可以进行解析求值：

```
In [117]: lambertw(-3/np.e**3)+3  # analytic solution

Out[117]: (2.8214393721220787+0j)
```

虚部为零是因为 W 函数有两个实分支和许多复分支，其值通常是复数。

对于某些方程，初始猜测可能导致根发散（如果存在的话），或者根本找不到根。要确定在某个范围内已知存在的根，一个可靠的方法是使用二分法（第 4.4 节）。在 `scipy` 中，它通过以下方式调用：

```
In [118]: bisect(f, 1., 5.)  # [1]=bracket

Out[118]: 2.821439372122768
```

`bisect` 例程使用相同的用户定义函数。我们将区间设置为 [1, 5]。在这个特定情况下，根据物理学我们知道在 [epsilon, infinity) 之间必然存在一个根，其中 epsilon 是一个无穷小的正数。如果我们设置的区间内没有根，`bisect` 会告诉我们并退出。

二分法的鲁棒性在其他情况下也非常有用。例如，要确定球贝塞尔函数的零点，^{11} 应该使用二分法，因为可能存在发散的根：

```
In [119]: f = lambda x: spherical_jn(n,x)
         n = 1
         bisect(f, 1., 5.), bisect(f, 5., 10.)

Out[119]: (4.493409457909365, 7.725251836938014)
```

这里我们看到了 $j_1(x)$ 的前两个非零根。二分法很有用，因为它们与 $j_0(x)$ 的根（出现在 $\pi$ 的整数倍处）交错排列。

### 线性方程组与特征值

Scipy 拥有完整的线性系统和特征值求解器。要解方程组 $\mathbf{Ax} = \mathbf{c}$，我们使用 `solve`：

```
In [120]: from scipy.linalg import solve, eigh
         A = np.random.random(9).reshape(3,3)
         A = A + np.transpose(A)    # form a symmetric matrix
         A

Out[120]: array([[1.71865176, 0.78440106, 1.0647321 ],
               [0.78440106, 0.70674838, 1.21531498],
               [1.0647321 , 1.21531498, 1.15157901]])
```

我们通过生成 9 个随机数并将其重塑为 $3 \times 3$ 矩阵来构建矩阵 $\mathbf{A}$。然后我们加上它的转置，使结果成为一个对称矩阵。后者对于后续获得实特征值是必要的。

列矩阵 $\mathbf{c}$ 以相同方式准备：

```
In [121]: c = np.random.random(3)
         c

Out[121]: array([0.50965419, 0.95224918, 0.47953584])
```

解可以直接通过以下方式获得：

```
In [122]: x = solve(A, c)
         x

Out[122]: array([-0.21045712, -0.65083933,  1.29786239])
```

为了验证解，我们将其代回线性方程组：

```
In [123]: np.dot(A, x)

Out[123]: array([0.50965419, 0.95224918, 0.47953584])
```

如第 3.3.2 节所述，点积运算对于二维数组的作用类似于矩阵乘法。我们看到结果等于 $\mathbf{c}$。

特征值和特征向量（参见第 6.2.3 节）可以通过以下方式获得：

```
In [124]: vals, vecs = eigh(A)
         vals, vecs

Out[124]: (array([-0.31107143,  0.60686089,  3.28118968]),
         array([[-0.05962799,  0.76124704, -0.64571468],
                [-0.7460073 , -0.46379005, -0.47788271],
                [ 0.66326285, -0.45321268, -0.59555072]]))
```

我们有三个特征值和三个特征向量。后者按列存储，例如：

```
In [125]: vecs[:,0]

Out[125]: array([-0.05962799, -0.7460073 ,  0.66326285])
```

这是第一个特征向量。它是归一化的：

```
In [126]: np.sum(vecs[:,0]**2)

Out[126]: 0.9999999999999997
```

它也与其他特征向量正交：

```
In [127]: np.dot(vecs[:,0], vecs[:,1])

Out[127]: -2.220446049250313e-16
```

它实际上为零（尽管在数学上不是），但这是之前看到的双精度极限。

## 3.6 使用 Numba 加速

每个程序员在某个时候都会遇到这样的情况：我们为一个问题选择了一个稳健的算法，并开发了一个在各方面都运行良好的代码，但它就是太慢了。怎么办？当然是代码优化。Python 有一种不应有的慢速印象。它可能慢，但不一定慢。例如，显式的、嵌套的循环会很慢。所以我们应该尽可能避免这种情况，例如用 Numpy 的隐式循环（第 3.3.2 节）来替代显式循环。如果仅此一点不能解决速度问题，我们还可以通过其他方式进行优化。

这就是 Numba 的用武之地。Numba$^{12}$ 可以通过即时编译来优化函数，以加速执行。在使用 Numba 之前，我们需要知道速度瓶颈在哪里。测试你认为导致速度变慢的代码部分。例如，嵌套循环是一个明显的目标，但也可能是其他原因。隔离该部分，并使用系统计时器（参见程序 A.1.8）计时其执行。一旦我们确定了，就将该部分放入一个函数中，并使用 Numba 的 `@jit` 命令即时编译该函数。

让我们用一个关于波传播（第 6.2 节）的例子来说明。一个简化的波动模型可以写成（参见公式 (6.21)）：

$u_n^{l_2} = u_{n-1}^{l_1} + u_{n+1}^{l_1} - u_n^{l_0}$, (3.2)

$^{12}$ https://numba.pydata.org.

其中 $u_n^t$ 表示网格 $n$ 在时间 $t$ 的波幅。方程 (3.2) 将振幅从较早时间 $t_1$ 和 $t_0$ 推进到较晚时间 $t_2$。这可以通过显式循环轻松编码：

```python
def calc(u0, u1):
    u2 = - u0
    for n in range(1, N-1):
        u2[n] += u1[n-1] + u1[n+1]    # left, right
    return u2
```

在像程序 A.1.8 这样的简单程序中，函数 `calc` 是瓶颈。对于许多网格点或时间步长，显式循环可能需要大量时间。
现在，我们只需在 `calc` 正上方放置 `@jit`，如下所示：

```python
@jit
def calc(u0, u1):
    ... same ...
```

从技术上讲，函数 `calc` 被称为在运行时被装饰和编译，所有这些都无需我们做任何事情。通过这个简单、近乎神奇的技巧，我们平均获得了 12 到 15 倍的加速。如果你有一个能运行但很慢的程序，首先尝试 Numba 优化。这可能就是你所需要的。

## 3.7 练习

**3.1. 自由落体运动的交互式绘图。** 考虑自由落体运动，其位置和速度由 $y = v_0t - \frac{1}{2}gt^2$ 和 $v = v_0 - gt$ 给出（见第 2.5.2 节）。

- (a) 修改程序 A.1.1，使用 IPywidgets 和 `interactive` 交互式绘制位置 $y$ 或速度 $v$ 作为时间 $t$ 的函数。现在滑块 $k$ 应重命名为 $v0$，返回范围在 $[-5, 5]$ m/s 的初始速度 $v_0$，选择菜单 `func` 应选择位置或速度。时间范围应为 $[0, 1]$ s。
- (b) 做同样的事情，但使用程序 A.1.2 中的 Python widgets。

**3.2. VPython 动画。** 程序 A.1.4 显示一个球体围绕原点振荡，位置为 $x = 2\sin(2t)$。让我们添加一个箭头来指示其速度。

- (a) 在程序 A.1.4 的方框之后创建一个表示速度向量的箭头，如下所示：

```python
velvec = vp.arrow(axis=vp.vector(2,0,0))  # axis = arrow direction
```

在循环中，更新箭头的位置以匹配球体的位置：

```python
velvec.pos = ball.pos
```

你现在应该看到速度向量随着球体移动。

- (b) 当球体加速或改变方向时，你会注意到速度向量保持不变。速度由 $v = dx/dt = 4 \cos(2t)$ 给出。为了使箭头与速度成比例，你需要相应地更新其轴：

```python
velvec.axis = vp.vector(2*vp.cos(2*t), 0, 0)
```

我们使用振幅 2，这样箭头不会太大。描述你观察到的现象。

- (c) 可以进一步改进可视化。你可能会注意到，当球体减速时，箭头变得不可见，隐藏在球体内部。为了补救这种情况，你可以将箭头的最小长度设为球体的半径，或者将其放在球体前面。实现这些策略并评论结果。

**3.3. 手动改进数值计算。**

有时，即使是最复杂的数值计算也需要一点人工帮助。一个典型的例子是之前遇到的积分 $I = \int_0^\infty dx \sin^2(x)/x^2 = \pi/2$（第 3.5 节）。该积分收敛足够慢，以至于直接数值积分会产生低精度。这里的问题是由于被积函数衰减缓慢和积分上限为无穷大，而数值上的无穷大可能难以处理。我们将通过手动干预来解决这个问题。

- (a) 首先研究收敛性。将积分区间分成大小为 $a$ 的更小部分，并将贡献相加。令 $f(x) = \sin^2(x)/x^2$，$I_n = \int_{na}^{na+a} f(x) dx$，其中 $n = 0$ 到 $m$，因此 $I \simeq \sum I_n$。使用 `quad` 计算 $I_n$（见第 3.5 节，程序 A.1.7），选择 $a = 100$ 和 $m = 4$。比较数值结果和精确结果。获得了多少位精度？将 $m$ 增加到 10、20，并描述结果 $I$ 收敛的快慢。
- (b) 为了提高收敛性，首先将积分分成两部分，$I = \int_0^a f(x) dx + \int_a^\infty f(x) dx = I_0 + I_r$。证明余项可以写成 $I_r = 1/2a - \frac{1}{2} \int_a^\infty dx \cos(2x)/x^2$。将后一个积分像上面第 3.3a 部分一样分成大小为 $a$ 的子区间，并对 $m = 4$ 的贡献求和。将 $I_r$ 和 $I_0$ 相加得到完整的积分 $I$。描述收敛性与第 3.3a 部分的比较。也尝试几个不同的 $m$ 值，例如 10、20 进行比较。在相同的上限下，它收敛得更快吗？解释或推测原因。

**3.4. 维恩位移定律。**

我们在第 3.3 节解析地求解了频率域中的维恩位移定律，并在第 3.5 节数值地再次求解。让我们在波长域中表示它，其中辐射谱为 $f(x) = x^{-5}/(\exp(x) - 1)$，$x = hc/\lambda kT$。

- (a) 使用 Sympy 以 Lambert $W$ 函数的形式求解最大值 $x_m$。将结果表示为 $\lambda T = C$ 的形式，并证明 $C = 2.9 \times 10^{-3}$ m·K。
- (b) 在 Scipy 中使用 `fsolve` 做同样的事情。你可以使用上面用 Sympy 得到的定义方程。
- (c) 可选地，使用 Scipy 中的二分法 `bisect` 求解定义方程。描述你如何选择根区间。

**3.5. 展开系数的计算。**

设无限深势阱中的波函数为 $\psi(x) = Ax^2(a - x)$，$0 \le x \le a$。使用 Sympy 进行以下计算。

- (a) 找到归一化常数 $A$，使得 $\int_0^a |\psi(x)|^2 dx = 1$。
- (b) 预测你是否期望展开系数 $c_n$ 对于偶数 $n$ 为零，就像第 3.3 节（见方程 (3.1)）和第 7.3.1 节）讨论的情况一样。写下你的预测。
- (c) 计算 $c_n$ 和和 $\sum_n c_n^2$（见程序 A.1.5）。解释结果并与你的预测进行比较。
- (d) 对于 $1 \le n \le 10$，使用 Scipy（见程序 A.1.7）重复上述操作。主导项是什么，为什么？首先使用 Numpy 的正弦和平方根函数，然后用 Sympy 的替换它们（当然要导入后者）。可选地计算前 10 项的 $\sum_n c_n^2$。讨论你的观察。

**3.6. 傅里叶变换。**

- (a) 给定 $\psi(x) = A \exp(-a|x|)$，$a > 0$，计算其傅里叶变换，定义为 $\phi(k) = (2\pi)^{-1/2} \int_{-\infty}^{\infty} \psi(x) \exp(-ikx) dx$。通过特定假设（如 $a$ 为正且 $k$ 为实数）来帮助 Sympy。结果 $\phi(k)$ 被称为洛伦兹型。绘制 $\phi(k)$ 的图形。
- (b) 如果 $\psi(x)$ 表示位置空间中的波函数，那么 $\phi(k)$ 是动量空间中的波函数，也可以被视为像练习 3.5 中的 $c_n$ 一样的展开系数，但变量 $k$ 是连续的。证明如果 $\psi(x)$ 是归一化的，那么 $\phi(k)$ 也是归一化的，即 $\int_{-\infty}^{\infty} \phi^2(k) dk = 1$。

**3.7. 禁区中的简谐振子。** 计算简谐振子在第一激发态 $n = 1$ 在经典禁区中的概率。该概率比基态（第 3.3.2 节）大还是小？解释。

## 参考文献

M. Abramowitz and I. A. Stegun. *Handbook of mathematical functions: with formulas, graphs, and mathematical tables*. (Dover, New York), 1970.
M. L. Boas. *Mathematical methods in the physical sciences*. (Wiley, New York), 3rd edition, 2006.
I. S. Gradshteyn and I. M. Ryzhik. *Table of integrals, series, and products*. (Academic Press, New York), 1980. Translated and edited by A. Jeffrey.

# 基本算法

上一章讨论的符号计算是科学计算的重要组成部分，其中数值方法也是必不可少的。我们讨论一些基本的算法，这些算法是科学计算中常用的基本构建模块。我们主要为了快速参考而简要介绍每个算法。适当的应用和更详细的讨论可以在接下来的章节中找到，这些章节专注于特定问题。

## 4.1 有限差分

有限差分的基本思想是在数值计算中用有限大小的块替换微积分中的无穷小量。假设我们有一个函数 $f(x_n)$，在离散点 $x_n, n = 0, 1, 2, ...$ 处已知，其中 $n$ 是整数。除非另有说明，否则点 $x_n$ 被假定为等间距的，但通常不必如此。区间通常用 $\Delta x$ 表示，则 $x_{n+1} = x_n + \Delta x$，并且通常用 $f_n \equiv f(x_n)$ 表示很有用。

### 数值微分

### 一阶导数

我们将一阶导数与函数在单点处的斜率联系起来。然而，由于斜率表示趋势，如果函数仅在*单点*处已知，我们无法获得一阶导数。在没有连续变量函数的情况下，数值一阶导数至少需要*两个点*。

给定 $f(x_n)$ 和 $f(x_n + \Delta x)$，斜率由两点之间的直线近似，一阶导数为

### 改进的一阶和二阶导数

$$f' = \frac{f(x_n + \Delta x) - f(x_n)}{\Delta x} = \frac{f_{n+1} - f_n}{\Delta x}.$$

这是一个一阶结果。例如，如果 $x = x(t)$ 是粒子位置关于 $t$（自变量）的函数，那么速度由一阶导数给出，$v = dx/dt \simeq \Delta x/\Delta t$，其中 $\Delta x = x_{n+1} - x_n$（参见公式 (5.1)）。

我们通常将 $f'$ 视为在 $x_n$ 处的一阶导数，但它同样可以是在 $x_{n+1}$ 处的导数。仅凭两个点无法解决这种模糊性，事实上，我们可以利用这一点在下一步获得更好的近似。

为了获得改进的一阶导数以及带有局部误差估计的二阶或更高阶导数，让我们从 $x$ 附近的三阶泰勒级数开始，

$$f(x \pm \Delta x) = f(x) \pm f'\Delta x + \frac{1}{2}f''(\Delta x)^2 \pm \frac{1}{3!}f'''(\Delta x)^3 + O((\Delta x)^4).$$

现在我们可以通过一个消去技巧来求 $f'$，即同时减去公式 (4.2) 的两边，

$$f(x + \Delta x) - f(x - \Delta x) = 2f'\Delta x + O((\Delta x)^3),$$

这样偶数项被消去，局部误差为 $O((\Delta x)^3)$ 量级。两边除以 $2\Delta x$，我们得到

$$f'(x) = \frac{f(x + \Delta x) - f(x - \Delta x)}{2\Delta x} + O((\Delta x)^2), \quad \text{或} \quad f'_n = \frac{f_{n+1} - f_{n-1}}{2\Delta x}.$$

相对于公式 (4.1)，这个结果是二阶精确的，并且没有关于它指代哪个点的模糊性。这个三点公式正是公式 (4.1) 中 $f'(x_{n+1})$ 和 $f'(x_{n-1})$ 的平均值，因此恰当地被称为中点近似。

对于二阶导数，我们将公式 (4.2) 的两边相加以消去奇数项来求 $f''$，

$$f''(x) = \frac{f(x - \Delta x) - 2f(x) + f(x + \Delta x)}{(\Delta x)^2} + O((\Delta x)^2), \quad \text{或} \quad f''_n = \frac{f_{n-1} - 2f_n + f_{n+1}}{(\Delta x)^2}.$$

上述结果同样是二阶精确的。

再次，给定位置作为时间的函数 $x(t)$，其二阶导数是加速度，$a = d^2x/dt^2 \simeq (x_{n-1} - 2x_n + x_{n+1})/(\Delta t)^2$。实际上，这正是波动方程（公式 (6.16)、(6.19a) 和 (6.19b)）中使用的公式。可以继续这个过程以获得更高阶导数，参见 Abramowitz 和 Stegun (1970)。

## 4.2 数值积分

数值积分，作为数值微分的逆运算，在科学计算中经常是必要的。给定一个函数 $f(x)$，数值积分的目标是求积分，

$$I = \int_a^b f(x) \, dx. \tag{4.5}$$

当然，我们假设该积分通常没有解析解，除非出于其他目的（例如测试）。通过积分表（参见 Gradshteyn 和 Ryzhik 1980）或代数软件包（如 Sympy，第 3.3 节）来检查是否存在解析解是一个好主意。

被积函数 $f(x)$ 可能是连续的，但也可能以一组数据点的形式存在。无论哪种情况，我们都希望高效且准确地找到曲线下的近似面积。梯形法是一个简单但具有说明性的过程。

假设区间 $[a, b]$ 被分成 $N$ 个等距子区间，因此 $\Delta x = (b - a)/N$。如果我们用直线连接相邻点 $f_n$，每个子区间就是一个梯形，其面积由 $(f_n + f_{n+1}) \times \Delta x/2$ 给出。如果我们把所有 $N$ 个子区间加起来，就得到总积分

$$I = \left( \frac{f_0}{2} + f_1 + f_2 + \cdots + f_{N-1} + \frac{f_N}{2} \right) \times \Delta x. \quad (\text{梯形法则}) \tag{4.6}$$

因为在求和中内部点被计算了两次，所以 $f_1$ 到 $f_{N-1}$ 前面的系数（权重）是 1。

梯形法可以很容易地改进。不是用直线连接两个相邻点，而是选择一条抛物线来拟合一对相邻子区间上的三个点。$x_{n-1}$ 和 $x_{n+1}$ 之间抛物线下的面积是 $(f_{n-1} + 4f_n + f_{n+1}) \times \Delta x/3$。这就是辛普森法。现在将所有点对相加，并将每对的端点计算两次，内部点的权重将在 4/3 和 2/3 之间交替，得到总积分为

$$I = (f_0 + 4f_1 + 2f_2 + \cdots + 2f_{N-2} + 4f_{N-1} + f_N) \times \frac{\Delta x}{3}. \quad (\text{辛普森法则}) \tag{4.7}$$

对于辛普森法，子区间数 $N$ 应为偶数，因为它成对工作。

在实践中，对于光滑的被积函数，只要 $N$ 足够大，辛普森法是高效且准确的。它对于仅分段连续的函数，或者对于来自模拟或测量的离散数据点等情况尤其有用。

可以调整 $N$ 来控制辛普森法的精度。对于振荡函数和更好的精度控制，更高效的积分方案会更受青睐。Scipy（第 3.5 节）提供了一个通用的积分例程，称为 `quad`（quadrature，数值积分的数学术语）。当然，它也有一个标准的 `simps` 例程。要使用 `quad`，需要提供一个用户定义的函数和积分限。

```python
In [1]: import numpy as np
from scipy.integrate import quad, simps

def psi(x):
    return x*(a-x)

a = 1.0
quad(psi, 0, a)[0]  # [0] 包含积分值

Out[1]: 0.16666666666666669
```

因为 `quad` 在一个列表中返回两个值：积分值和误差估计，所以我们只选择第一个元素，即积分值。

辛普森法对于各种临时任务非常方便。要使用 `simpson`，只需提供 $x$ 和 $f$ 数据。例如，在量子力学中，我们经常需要根据波函数 $\psi(x)$ 计算归一化和期望值，例如 $\langle x \rangle = \int |\psi|^2 x \, dx$，$\langle x^2 \rangle = \int |\psi|^2 x^2 \, dx$ 等。我们可以如下使用辛普森法。

```python
In [2]: x = np.linspace(0, a, 21)
wf = psi(x)
norm = simps(wf**2, x)
simps(wf**2*x, x)/norm, simps((wf*x)**2, x)/norm

Out[2]: (0.5000000000000001, 0.28573191920201996)
```

波函数 $\psi(x) = x(a - x)$ 假定在 $[0, a]$ 内（无限深势阱，参见第 7.3.1 节）。我们使用了 20 个子区间，网格大小为 0.05，从结果与精确值 $\langle x \rangle = a/2$ 和 $\langle x^2 \rangle = 2a^2/7$（参见习题 4.6）的接近程度来看，这似乎精度足够。因为它没有归一化，我们需要将平均值除以归一化常数 `norm`。注意 $\langle x^2 \rangle > \langle x \rangle^2$，所以定义为 $\Delta x = \sqrt{\langle x^2 \rangle - \langle x \rangle^2}$ 的不确定性是非零的。这个过程只需要我们提供波函数。后续操作仅处理数据点，不需要定义新的函数。

## 4.3 常微分方程求解器

常微分方程（ODEs）在科学和工程问题中很常见。例如，为了描述粒子的运动（第 5 章），我们需要一对关于位置 $x(t)$ 和速度 $v(t)$ 的 ODEs，如公式 (5.7)，

$$\frac{dx}{dt} = v, \quad \frac{dv}{dt} = a. \tag{4.8}$$

公式 (4.8) 是一个典型的耦合 ODEs 系统，因为位置和速度的变化是相互依赖的。如果我们知道作用在粒子上的合力，我们就会知道加速度 $a$。一旦给定初始位置和速度，轨迹（解）就可以从公式 (4.8) 确定。求解 ODEs 的数值方法将在第 5 章结合具体问题进行讨论。这里，我们只概述一般思路以供快速参考。

### 4.3.1 欧拉法

一组耦合 ODEs 的解基本上是一个初值问题。直观地理解，一个直接的方法是从初始条件开始，一次向前推进一步。公式 (4.1) 暗示了一个直接的时间步进方案。例如，将公式 (4.1) 应用于公式 (4.8) 中的 $dx/dt = v$，并进行适当的替换（$f \rightarrow x$，$x \rightarrow t$，$f' \rightarrow v$），我们得到位置步进，$v = (x_{n+1} - x_n)/\Delta t$。类似地，我们可以找到速度步进为 $a = (v_{n+1} - v_n)/\Delta t$。用步进开始时的值表示步进结束时的值，得到

$x_{n+1} = x_n + v_n \Delta t$，$v_{n+1} = v_n + a_n \Delta t$。（欧拉法）(4.9)

公式 (4.9) 是欧拉法，是向前推进一步的最简单方法。如果 $a$ 非零，速度将在步进之间发生变化。这就是为什么我们在公式 (4.9) 的位置步进中使用 $v_n$ 而不仅仅是 $v$，以保持与向前时间步进一致。类似地，如果加速度随时间变化，我们需要使用 $a_n = a(t_n)$。通过结合位置和速度步进方法，我们可以求解任何由于任意加速度而导致速度变化的运动（参见公式 (5.6)，第 5.2 节）。

### 4.3.2 欧拉-克罗默法

有时加速度可能不显式依赖于时间，而是通过位置隐式依赖。简谐振子（第 5.5.1 节）就是这种情况，其中加速度是位置的函数 $a(x)$，因为弹簧力依赖于位置。那么，一致性似乎表明我们应该在公式 (4.9) 中使用 $a(x_n)$。但事实证明这是错误的。实际结果表明，正确的方法是使用 $a(x_{n+1})$，

$x_{n+1} = x_n + v_n \Delta t$，$v_{n+1} = v_n + a(x_{n+1})\Delta t$。（欧拉-克罗默法）(4.10)

这种修改被称为欧拉-克罗默法，它有效地使用了计算加速度时可用的最新位置。正如后面第 5.5.1 节的讨论所示，这种方法保留了重要的物理性质，包括能量守恒。欧拉-克罗默法与标准欧拉法一样易于使用，并且应用于数值求解保守系统。

### 4.3.3 蛙跳法

欧拉-克罗默法易于使用，并且在后续讨论的大多数问题（第5章）中表现良好。然而，它只具有一阶精度。如果我们想提高精度，就需要减小步长 $\Delta t$，这会导致该方法效率降低。

幸运的是，存在一种简单的方法，只需稍作调整，就能使其更精确且几乎同样高效。这就是蛙跳法（见第5.5.3节）。顾名思义，位置和速度的更新在不同时间进行，彼此交错进行。

从方程 (4.10) 开始，我们首先将位置更新半步到中点 $x_m$，然后利用它将速度推进一个完整步长，同时使用 $x_m$ 来计算中点的加速度。最后再进行半步更新以获得位置。一个完整的循环如下所示：

$$x_m = x_0 + v_0 \times \frac{\Delta t}{2},$$
$$v_1 = v_0 + a(x_m) \times \Delta t,$$
$$x_1 = x_m + v_1 \times \frac{\Delta t}{2}. \quad (\text{蛙跳法}) \qquad (4.11)$$

在每个阶段，该方法都使用最新的可用位置和速度。它具有二阶精度，明显优于欧拉-克罗默法。这种精度的提高是由于在 $x_m$ 处计算了加速度，这实际上是初始位置和最终位置的平均值，这与改进的导数方程 (4.3) 更精确的原因完全相同。

蛙跳法几乎同样高效，因为尽管方程 (4.11) 包含三个步骤，而方程 (4.10) 只有两个步骤，但通常计算加速度是最耗时的步骤，而这在两种方法中是相同的。为了获得可比精度的结果，蛙跳法要快得多，性能比较见表5.1。

蛙跳法中将位置计算分开的思想可能在其他情况下对我们有利。一个例子涉及交叉电磁场中的运动，其中电场力和洛伦兹力同时作用于物体（第5.5.3节）。为了正确模拟运动，有必要像处理位置一样，将电场力的效应分两个半步来计算（见方程 (5.24)）。

### 高阶方法

存在其他高阶常微分方程求解器。其中最著名的是龙格-库塔方法族。事实上，欧拉方法方程 (4.9) 是龙格-库塔方法族的第一个成员。龙格-库塔方法族的其他成员具有二阶、四阶及更高阶精度。可以通过 Scipy 函数 `odeint` 使用这些高阶方法，这是一个具有误差控制的通用常微分方程求解器。

## 4.4 求根方法

给定一个函数 $f(x)$，有时需要找到使函数值为零 $f(x) = 0$ 的 $x$ 值。这样的值称为根。求根方法通常分为两类：需要区间的方法和只需要一个种子值的方法。

二分法需要一个已知存在根的区间 $[a, b]$。如果条件 $f(a) \times f(b) < 0$ 成立，则根被括在区间内。其基本思想是：将区间一分为二，找到包含根的那一半，然后重复此过程，直到区间足够小以精确定位根。二分法的优点是，如果初始区间有效，它总能找到根。缺点是它通常不是最快的求根方法。

另一方面，牛顿法通常是最快的求根方法之一。它需要一个种子值来启动。然后它试图在切线与 $x$ 轴的交点处投射一个近似根。重复此过程直到收敛到一个根。牛顿法的成功取决于函数的行为和初始种子。当它有效时，速度可以非常快。但与二分法不同，牛顿法可能无法找到根。因此，除非速度非常重要，否则几乎总是应该使用二分法。

Scipy 有几个我们可以使用的求根函数，`bisect` 和 `fsolve`。前者就是刚才讨论的二分法。后者是一种类似牛顿法的方法，需要一个初始种子来启动。种子是一个猜测值，不必接近实际根，尽管越接近越好。这里我们使用这两个求根函数来寻找量子力学中方势阱中的允许能量。

```python
import numpy as np
from scipy.optimize import bisect, fsolve

def f(E):  # 方势阱中的允许能量
    s = np.sqrt(E + V0)
    return s*np.tan(np.sqrt(2)*s*a) - np.sqrt(-E)

a = 2.0  # 宽度
V0 = 1.0  # 深度

bisect(f, -.99*V0, -.7*V0), fsolve(f, -.9*V0)
```

Out[3]: (-0.8342557172898887, [-0.83425572])

该势阱通常支持偶态和奇态，分别指其关于中心对称或反对称的波函数。函数 $f$ 定义了满足特征方程 $\sqrt{E + V_0} \tan(\sqrt{2(E + V_0)}a) - \sqrt{-E} = 0$ 的偶态能量 $E$，其中 $V_0, a$ 分别是方势阱的深度和宽度。它以原子单位书写，其中能量单位为27.2 eV，长度单位为0.529 Å（见第7.3.3节）。二分法的区间设置为 $[-0.99V_0, -0.7V_0]$，因为根必须在势阱底部和顶部之间。通用求根函数 `fsolve` 的初始猜测值为 $-0.9V_0$。两个结果彼此一致。对于这组参数，只有一个偶态（基态）。然而，存在一个奇态（见练习4.6）。注意 `fsolve` 以数组形式返回根。它还允许在输入数组中包含多个种子，输出数组的长度将与之相等。然而，根可能不是唯一的，因为不同的种子可能收敛到同一个根。

## 4.5 曲线拟合

在分析来自测量或模拟的数据集时，有时我们希望将数据点拟合到一个已知模型，以提取参数，或确定其趋势并识别可能的标度行为。曲线拟合在这方面很有用，因为它可以计算最佳拟合参数，并有助于定量地区分不同的模型。

为了拟合给定的模型 $f(x, a, b, \cdots)$，我们比较实际数据点 $d_n$ 与模型预测值 $f_n = f(x_n, a, b, \cdots)$ 的接近程度。接近程度通常用最小二乘误差来衡量，定义为 $\Sigma = \sum (d_n - f_n)^2$，为简单起见，所有数据点权重相等。现在我们最小化 $\Sigma$ 以获得最佳拟合参数。

Scipy 有一个 `curve_fit` 函数，可以为我们完成所有繁琐的工作。图4.1展示了使用它的一个例子。数据点显示了由程序 A.2.1 生成的自由落体中位置随时间变化的函数。为了“迷惑”拟合程序，数据中添加了随机噪声。

使用了两个模型进行拟合测试，一个是线性的，另一个是二次的。正如预期的那样，二次模型比线性模型拟合得更好。我们还可以从二次拟合中获得相关参数，如初始位置、速度和重力加速度 $g$。在当前噪声水平下，最佳拟合给出 $g = 9.3 \text{ m/s}^2$。

![](img/f1671fe7c516baaaeeac46d2008a280d_96_0.png)

### 寻找极小值和极大值

在数据分析中，我们经常需要找到数据中的局部最小值或最大值，或者通常所说的极值。设 $y$ 是一系列数据点。如果点 $y_i$ 小于或大于其最近的（左右）邻居，则它是一个局部极值。我们可以编写一个函数来测试这些条件，如下所示（取自程序 A.2.2）。

```python
In [4]: def minmax(y):    # 返回极小值和极大值的索引
    mini = (y[1:-1]<=y[:-2])*(y[1:-1]<=y[2:])  # 极小值数组
    maxi = (y[1:-1]>=y[:-2])*(y[1:-1]>=y[2:])  # 极大值数组
    mini = 1 + np.where(mini)[0]                # 极小值的索引
    maxi = 1 + np.where(maxi)[0]                # 极大值的索引
    return mini, maxi
```

函数 `minmax` 接受一个一维输入数组，并分别以数组形式在 `mini` 和 `maxi` 中返回极小值和极大值的索引（使用示例见程序 A.2.2）。它只检查内部点，因为端点只有一侧有邻居，根据定义它们不能是极值。

索引切片非常适合这个问题（见第2.4.2节和第3.3.2节）。局部最小值的条件 $y_i \le y_{i-1}$ 和 $y_i \le y_{i+1}$ 通过 `y[1:-1]<=y[:-2]` 和 `y[1:-1]<=y[2:]` 的乘积来检查，其中 `y[1:-1]` 包含从第二个到倒数第二个元素，`y[:-2]` 包含从第一个到倒数第三个元素，`y[2:]` 包含从第三个到最后一个元素。它们都是布尔数组，并且长度相同，比原始数组少两个元素。两个布尔数组之间允许相乘，这等价于逻辑 `与`。两个布尔数组之间也允许相加，这等价于逻辑 `或`（减法和除法也有定义，但在当前上下文中没有意义）。$^1$ 局部最大值的条件 $y_i \ge y_{i-1}$ 和 $y_i \ge y_{i+1}$ 可以类似地检查。

函数 `np.where(mini)` 返回布尔数组为 `True` 的索引。（`np.nonzero` 也可以工作，因为 `True` 和 `False` 在内部表示为1和0。）因为数组 `mini` 相对于数据数组 $y$ 从第二个元素开始，所以我们将其向上移动1以获得正确的极小值索引。极大值的处理过程类似。

程序 A.2.2 展示了自动定位极小值和极大值的过程。测试数据由衰减正弦函数 $y = \exp(-x/2) \sin(2\pi x)$ 生成。结果如图4.2所示。该方法稳健且高效。更多应用将在后面找到（见练习7.5）。

$^1$ 条件布尔数组索引被称为高级索引，是 Numpy 的一个强大功能。基本上，像 `a < 0` 这样的条件返回一个布尔数组，其中满足条件的元素设置为 `True`，否则设置为 `False`。其效果是 `b[a < 0]` 仅选择布尔数组为 `True` 的位置处的 `b` 的元素。

## 4.6 练习

### 4.1. 期望值的计算。

- (a) 验证第4.2节中引用的精确值：若波函数为 $\psi = x(a - x)$，则 $\langle x \rangle = a/2$ 且 $\langle x^2 \rangle = 2a^2/7$。
- (b) 使用与练习3.5相同的波函数，用辛普森法计算期望值 $\langle x \rangle$ 和 $\langle x^2 \rangle$。求不确定度 $\Delta x$。如果你已经完成了练习3.5，可以重用归一化常数 $A$。否则，请确保考虑归一化。
- (c) 使用 `quad` 函数重复上述计算。结果与辛普森法的结果相比如何？网格大小是否足够？
- (d) 计算 $x$ 的负幂次的期望值，即 $\langle 1/x \rangle$ 和 $\langle 1/x^2 \rangle$。与4.1b部分进行比较，并简要评论为什么 $\langle 1/x^n \rangle \neq 1/\langle x^n \rangle$。

### 4.2. 方势阱中的离散态。

- (a) 在第4.4节中，给出了一个在方势阱中寻找偶态能量的例子。存在另一组奇态，其能量 $E$ 满足定义方程（在本练习中使用的原子单位下），$g(E) = \sqrt{E + V_0} \cot [\sqrt{2(E + V_0)}a] + \sqrt{-E} = 0$。对于相同的参数 $a = 2$ 和 $V_0 = 1$，求一个奇态的能量。这应该是唯一的奇态。
- (b) 保持 $V_0 = 1$ 固定但增加 $a$，设计一种方法来找到最小的 $a$，使得第二个奇态开始出现。
- (c) 现在，保持 $a = 2$ 固定但增加 $V_0$，找到最小的 $V_0$，使得第二个奇态勉强存在。按比例来说，增加 $a$ 还是 $V_0$ 对于第二个奇态的出现更有效？

### 4.3. 能量守恒积分器。

欧拉法和欧拉-克罗默法都是一阶微分方程积分器（第4.3节）。但它们之间有一个很大的区别，即：如果一个系统的能量是守恒的，欧拉-克罗默法能保持能量恒定（当然，在其一阶精度范围内），而欧拉法则不能。我们接下来将研究这一点。一维经典简谐振子（SHO）可以用微分方程描述（类似于三维情况，公式(5.14)），

$$\frac{dx}{dt} = v, \quad \frac{dv}{dt} = -\omega^2 x. \qquad (4.12)$$

- (a) 用欧拉法公式(4.9)求解公式(4.12)。初始化 $\Delta t$、$\omega$、$x_0$ 和 $v_0$（例如，分别为0.1、1、1、0），然后进入主循环，向前推进时间，

```
In [7]: while t<20:
        x = x0 + v0 * dt
        v = v0 - x0 * dt
        ...
        x0, v0 = x, v
        t = t + dt
```

在循环内记录位置和速度。绘制 $x - t$ 和 $v - t$ 曲线。描述 $x$ 和 $v$ 的振幅随时间的变化。

- (b) 在循环中添加一条语句，记录能量为 $E = \frac{1}{2}m\omega^2 x^2 + \frac{1}{2}mv^2$（假设 $m = 1$）。绘制 $E$ 随时间变化的函数图像。描述其变化。
- (c) 接下来使用欧拉-克罗默法公式(4.10)。唯一的改变是在更新速度时，

```
In [8]: while t<20:
        x = x0 + v0 * dt
        v = v0 - x * dt
        ......
```

再次绘制 $x - t$ 和 $v - t$ 曲线。$x$ 和 $v$ 的振幅如何随时间变化？与欧拉法进行比较。
- (d) 最后，绘制能量随时间变化的函数图像。能量是否保持有界？你可能会注意到在初始能量附近有小的振荡。我们如何减少它们？

## 参考文献

M. Abramowitz and I. A. Stegun. *Handbook of mathematical functions: with formulas, graphs, and mathematical tables*. (Dover, New York), 1970.

I. S. Gradshteyn and I. M. Ryzhik. *Table of integrals, series, and products*. (Academic Press, New York), 1980. Translated and edited by A. Jeffrey.

# 力与运动

到目前为止，在讨论的第一部分中，我们介绍了编程的基本要素和科学计算的工具箱。我们的目标不是计算本身，尽管它是一个重要且必要的组成部分。相反，我们的目标是用计算方法解决物理和工程问题。从本章开始的第二部分，我们将考虑计算技术在特定问题背景下的应用，这些问题范围从经典到量子力学，从简单到复杂系统。

### 5.1 匀速运动

我们的物理世界处于不断运动中，对运动的研究称为运动学。我们从牛顿第一定律描述的最简单运动开始：在没有净外力的情况下，物体保持匀速直线运动。

### 5.1.1 运动学概念

我们可以将物体视为一个质点，在时间 $t$ 具有明确的位置 $x$（明确位置的假设在量子力学中受到挑战，见第7章）。根据牛顿第一定律，粒子必然沿直线运动，我们将其视为 $x$ 轴。为了跟踪运动，我们可以在 $x$ 轴上标记粒子的位置，形成位置-时间对，即 $t_0$ 时刻的 $x_0$，$t_1$ 时刻的 $x_1$，依此类推，按照通常的惯例，初始条件从 $x_0$ 和 $t_0$ 开始。

从这些数据点可以提出什么问题并发展出什么概念？我们可能提出的最直接的问题是：粒子从一个位置移动到另一个位置，比如从 $x_0$ 到 $x_1$，速度有多快？答案取决于两个因素：位置之间的距离 $\Delta x = x_1 - x_0$（距离，或更准确地说，位移），以及时间间隔的长度 $\Delta t = t_1 - t_0$。在给定的时间间隔内，位移越大，运动越快；在给定的位移内，时间间隔越小，运动越快。这促使我们发展一个“快慢”的概念 $v$，将其作为比率来衡量

$$v = \frac{\Delta x}{\Delta t} \quad (5.1)$$

我们认识到，这样定义的“快慢”正是我们在运动学中首次遇到的速度概念。较大的 $\Delta x$ 或较小的 $\Delta t$ 都会产生较大的 $v$，意味着通常感知到的更快运动。然而，请注意，速度 $v$ 可以是正或负，其符号与 $\Delta x$ 相同。如果我们去掉符号信息，就得到速率 $|v|$。这个虽然简单但细致的练习表明，这样的概念是为了描述运动而有意构建的，并不像物体那样简单地存在于自然界中。我们接下来遇到的其他概念，如加速度（第5.2节），也是类似地构建的。

### 5.1.2 有限时间步长的运动

让我们回到牛顿第一定律描述的匀速运动。给定公式(5.1)中的速度 $v$，我们可以预测在时间间隔 $\Delta t$ 后位置的变化 $\Delta x$ 为

$$\Delta x = v \times \Delta t \quad (5.2)$$

虽然公式(5.2)等价于公式(5.1)，但它暗示了一个重要的时间步进概念，即，给定 $t_0$ 时刻的位置 $x_0$，我们可以得到 $t_1$ 时刻的位置 $x_1$ 为 $x_1 = x_0 + v \times \Delta t$。后续位置 $x_n$ 可以通过从上一个位置向前步进计算，每次一步，假设时间间隔相等：

$$x_1 = x_0 + v \times \Delta t,$$
$$x_2 = x_1 + v \times \Delta t,$$
$$\cdots$$
$$x_n = x_{n-1} + v \times \Delta t \quad (5.3)$$

前向步进方法公式(5.3)在数值计算中也称为欧拉法，是求解常微分方程的最简单方法。这里的讨论为第2.12.1节首次描述的时间步进提供了背景。

### 5.1 匀速运动

我们如何在计算上跟踪运动？诚然，对于如此简单的匀速运动，调用计算是大大复杂化了问题。然而，这之所以有用，正是因为简化的问题让我们能够清晰地理解方法（算法），根据已知结果进行测试，并扩展到非平凡的情况，我们很快就会看到。从简单的物理模型开始，然后将它们扩展到更复杂的情况，这是一种经过验证的成功实践。

现在是建模时间步进过程的好时机。首先，让我们使用 Jupyter notebook 作为计算器，向前步进一次，如下所示。

```
In [1]: x0 = 0.0
        v = 2.0
        dt = 0.1
        x1 = x0 + v*dt
        print(x1)
```

代码引入了三个变量 $v$、$x_0$ 和 $\Delta t$，并赋予任意值（除非另有说明，否则假定为国际单位制）。然后根据公式(5.3)计算 $x_1$，并打印结果。确保结果符合预期。如果发生错误，请检查变量名和其他问题，如语句对齐。有关查找和修复错误，请参见第2.11节。

通常我们对一系列数据点感兴趣。假设我们希望移动 $n$ 步，实现该目标的代码逻辑上是通过一个循环。

```
In [2]: x0 = 0.0
        v = 2.0
        dt = 0.1
        for i in range(10):
            x1 = x0 + v*dt
            print(x1)
            x0 = x1
```

初始赋值与之前相同。我们添加了一个 `for` 循环，迭代 $n = 10$ 步。在每一步中，我们以与单步代码相同的方式计算位置，打印值，最重要的是，用新的 x1 重新设置旧值 x0，为下一步做准备。循环块在最后一个语句之后结束，具有相同的缩进。

再次，确保检查结果是否符合预期。你会注意到，扫描大量数字并不是发现趋势或模式的最佳方式。这就是图形和可视化重要的地方。

现在让我们绘制结果。为此，我们扩展代码如下。

### 程序 5.1 匀速直线运动。

```python
import matplotlib.pyplot as plt
x0 = 0.0
v = 2.0
dt = 0.1
t = 0.0
tlist = []
xlist = []
for i in range(10):
    tlist.append(t)
    xlist.append(x0)
    x0 = x0 + v*dt
    t = t + dt

plt.plot(tlist, xlist)
plt.xlabel('time (s)')
plt.ylabel('x (m)')
plt.show()
```

我们首先导入标准绘图库 `matplotlib`，并为其指定常用别名 `plt` 以便后续引用（参见第 2.10 节）。我们引入一个新变量 `t` 来跟踪时间，并创建两个列表，一个用于存储时间，一个用于存储位置，以便存储绘图所需的结果。在循环中，使用 Python 内置的 `append` 方法将当前时间和位置分别添加到对应的列表中。接下来，我们更新位置和时间。注意，我们不再使用之前定义的 `x1`。之所以可以这样做，是因为编程中的赋值运算符 `=` 并非数学意义上的等式。该语句获取 `x0` 的值，加上 `v*dt`，然后将结果赋回 `x0`，使得变量 `x0` 在语句执行后其值发生了改变。这样我们就避免了像之前那样重新设定 `x0` 的初始值。当然，我们之前也可以这样做，但为了清晰起见，我们选择同时使用两种方式。

循环结束后，我们根据列表中存储的值绘制位置 `x` 随时间 `t` 变化的曲线，并添加规范图表应有的坐标轴标签和单位。最后一行 `plt.show()` 显示内存中组合好的图形（参见第 2.10 节）。根据你的运行环境，这行代码可能并非必需（例如，在 Jupyter notebooks 中就不需要）。

现在我们已经构建了一个功能完整、包含可视化功能的程序。我们应该能看到一条直线，显示位置随时间线性增加。接下来，我们将把程序扩展到匀加速运动。不过，我们可以用不同的初始条件来模拟“假设”场景。例如，如果我们改变初始位置，预期会有什么效果？改变速度呢？预测一下如果速度为负会发生什么；草绘出预测的 `x` 随 `t` 变化的曲线；用负速度（例如 -2.0）运行程序，并将结果与你的预测进行比较（另见练习 5.1）。

## 5.2 建模速度变化的运动

匀速运动是牛顿第一定律的一个特例。通常，我们预期粒子会随着速度的变化而加速或减速。我们如何描述速度的变化呢？类似于前面讨论的位置变化，我们可以通过建立一个速度轴来记录速度的变化，标记其在 $t_0$ 时的值 $v_0$，在 $t_1$ 时的值 $v_1$，依此类推。正如我们之前询问粒子从一点到另一点有多快一样，我们也可以询问速度在*速度*轴上从一个值变化到另一个值有多快。同样，相同的推理引导我们考虑 $\Delta v = v_1 - v_0$ 和 $\Delta t = t_1 - t_0$：对于给定的 $\Delta t$，$\Delta v$ 越大，或者对于给定的 $\Delta v$，$\Delta t$ 越小，变化就越快。因此，我们发展出一个概念来衡量这个比率 $a$

$$a = \frac{\Delta v}{\Delta t}.$$

方程 (5.4) 告诉我们速度的变化率，即加速度。与速度类似，加速度也有符号，其符号与 $\Delta v$ 相同，并且它衡量的是速度的变化，而不是速率的变化。因此，一个粒子在正加速度下既可能加速也可能减速。例如，在某个 $\Delta t$ 内，速度从 0 变为 10 m/s 或从 $-10$ m/s 变为 0，都会产生相同的正加速度，但在一种情况下运动是加速的，而在另一种情况下是减速的。

牛顿第二定律直接支配着速度如何随 $a = F/m$ 变化，其中 $F$ 是作用在质量为 $m$ 的粒子上的合外力。知道了 $a$，我们就能以与位置变化类似的方式追踪速度的变化，

$$\Delta v = a \times \Delta t.$$

### 5.2.1 运动的动力学方程

方程 (5.2) 和 (5.5) 各自独立成立，但它们结合在一起却能产生单个方程无法实现的强大效果：这种结合使我们能够将运动从匀速运动扩展到速度变化的任意运动。我们已经知道如何在给定 $v$ 的情况下更新位置，现在我们也可以在给定 $a$ 的情况下以同样的方式更新速度。这样，位置和速度就可以同时更新，当这两个方程耦合时，我们就能描述任何动态运动。

扩展的方案类似于方程 (5.3)：

$$x_1 = x_0 + v_0 \times \Delta t, \quad v_1 = v_0 + a \times \Delta t,$$
$$x_2 = x_1 + v_1 \times \Delta t, \quad v_2 = v_1 + a \times \Delta t,$$
$$\cdots\cdots$$
$$x_n = x_{n-1} + v_{n-1} \times \Delta t, \quad v_n = v_{n-1} + a \times \Delta t.$$

现在我们手头有了一个强大的方法，即方程 (5.6)，让我们来试用一下。再次考虑最简单的速度变化运动：具有恒定非零加速度 $a$ 的运动，例如自由落体。速度将以恒定速率变化。我们的目标是将程序 5.1 扩展到这种情况，如下所示。

### 程序 5.2 匀加速直线运动。

```python
import matplotlib.pyplot as plt
a = 1.0
v = 2.0
x = 0.0
dt = 0.1
t = 0.0
tlist = []
xlist = []
vlist = []
for i in range(20):
    tlist.append(t)
    xlist.append(x)
    vlist.append(v)
    x = x + v*dt
    v = v + a*dt
    t = t + dt

plt.plot(tlist, xlist)
plt.xlabel('time (s)')
plt.ylabel('x (m)')
plt.figure()
plt.plot(tlist, vlist)
plt.xlabel('time (s)')
plt.ylabel('v (m/s)')
plt.show()
```

这个程序与之前匀速运动的程序非常相似，但增加了几项内容：恒定加速度 `a`、一个用于存储速度的列表、循环内的速度更新，以及一个额外的图形来绘制速度-时间曲线。注意，现在位置更新需要当前的速度值，而速度在每次迭代中都会变化。虽然我们这里假设加速度恒定，但在许多情况下，力取决于位置，因此加速度，进而速度更新，需要当前的位置值。这两个变量是相互依赖的，或者说耦合的。

我们经常用常微分方程（ODEs）来描述物理和工程中的问题。在无穷小变化 $\lim \Delta t \rightarrow dt$ 的极限下，我们可以将方程 (5.1) 和 (5.4) 重写为一组 ODEs，

$$\frac{dx}{dt} = v, \quad \frac{dv}{dt} = a. \tag{5.7}$$

我们称这两个 ODEs 为耦合方程。方程 (5.6) 的算法是求解这些 ODEs 的欧拉方法，它在程序 5.2 中得到了实现。

图 5.1 显示了程序 5.2 的结果。位置-时间线现在是弯曲的而不是直线的，这是速度随时间变化的结果。如果我们选择一个时间窗口（时间间隔 Δt）并在时间轴上来回滑动它，正如预期的那样，相同窗口内的位置变化量将会不同。我们还预期变化量（Δx）会根据曲线的弯曲程度（即曲率）而变化。根据方程 (5.1)，速度是位置-时间曲线的斜率（上升量除以水平距离）。在这种情况下，x − t 曲线的斜率变得越来越陡，因此速度必然在增加。确实，我们看到速度随时间线性增加，这与我们的预期一致。根据方程 (5.4) 的相同推理，我们得出结论：加速度是速度-时间曲线的斜率。这里的 v − t 曲线是一条直线，意味着斜率恒定，加速度恒定，这正是我们假设的。精确地说，方程 (5.1) 和 (5.4) 给出的是平均速度和平均加速度，而方程 (5.7) 给出的是瞬时速度和瞬时加速度（见练习 5.1）。

同样，可以用不同的初始条件运行程序来观察效果。例如，如果初始速度是负的会怎样？如果加速度是负的会怎样？在每种情况下，预测位置-时间和速度-时间曲线的形状，草绘它们，然后运行程序来验证你的预测（见练习 5.1）。

从对结果的讨论来看，程序似乎按预期工作。事实上，我们应该在可能的情况下，用解析解进一步验证程序。对于匀加速运动，解析解可以从基础物理学中获得，

$$x = x_0 + v_0t + \frac{1}{2}at^2, \quad v = v_0 + at. \tag{5.8}$$

位置 x 随时间二次变化（抛物线），速度随时间线性变化。为了确认，我们应该将解析结果与数值结果一起绘图。我们将此任务留作练习（练习 5.1）。

既然我们已经逐步构建并验证了一个用于一维运动的欧拉方法程序，我们能否将其扩展到二维或三维运动，以及非恒定加速度的情况呢？接下来我们将讨论这些扩展。

## 5.3 抛体运动

可以说，抛体运动是物理学中最广为人知的问题。它在日常生活中随处可见，也是入门物理学中最早接触的实际例子之一。一方面，尽管抛体运动是多维的，但如果忽略空气阻力，它是很容易求解的。另一方面，真实的抛体运动要求我们考虑空气阻力或阻力。由于包含阻力使得问题无法解析求解，我们必须依赖计算来解决它。抛体运动是研究计算技术的理想例子，因为它相对简单、直观，并且其基本特征我们已经熟悉。结合二维解析解，我们可以在空气阻力较小、解析解是良好近似的极限情况下，轻松地测试和验证这些技术。

在理想的抛体运动中，粒子在垂直向下的重力作用下运动。假设 $x$ 和 $y$ 分别为水平和垂直方向，运动方程（公式 5.7）为

$$\frac{d\mathbf{r}}{dt} = \mathbf{v}, \quad \frac{d\mathbf{v}}{dt} = -g\hat{j}. \tag{5.9}$$

这些方程是公式 (5.7) 的直接推广，其中 $x$、$v$ 和 $a$ 被替换为相应的向量等价物：$\mathbf{r} = x\hat{i} + y\hat{j}$，$\mathbf{v} = v_x\hat{i} + v_y\hat{j}$，以及 $\mathbf{a} = -g\hat{j}$，其中 $\hat{i}$ 和 $\hat{j}$ 是常用的单位向量，$g = 9.8 \text{ m/s}^2$ 是恒定的重力加速度。

相应地，时间步进方法采用向量形式 $\Delta\mathbf{r} = \mathbf{v} \times \Delta t$ 和 $\Delta\mathbf{v} = \mathbf{a} \times \Delta t = -g \times \Delta t\hat{j}$，我们可以将公式 (5.6) 的向量版本表示为

$$\mathbf{r}_n = \mathbf{r}_{n-1} + \mathbf{v}_{n-1} \times \Delta t, \quad \mathbf{v}_n = \mathbf{v}_{n-1} - g \times \Delta t\hat{j}. \tag{5.10}$$

类似地，之前的程序只需要通过向量运算进行扩展。幸运的是，这可以通过强大的 `numpy` 对向量数组运算的支持简单地实现。完整的程序在其他地方给出（程序 A.3.1）。在结构上，它与程序 5.2 基本相同，但我们将加速度、速度和位置初始化为二维 numpy 数组，而不是标量：

```
In [3]: a = np.array([0.0, -g])
        r = np.array([0.0, 0.0])
        v = np.array([4.0, 9.0])
```

如前所述（第 2 章），与列表不同，这些数组支持向量运算。以这一行为例，

```
In [4]: r = r + v*dt
```

速度的每个元素乘以时间步长，然后逐元素地加到位置上。它的行为实际上就像 $\mathbf{r}' = \mathbf{r} + \mathbf{v} \times \Delta t$ 中的真实向量运算：

$$\mathbf{r}' = (x + v_x \times \Delta t)\hat{i} + (y + v_y \times \Delta t)\hat{j}. \tag{5.11}$$

计算之后，我们将列表转换为 `numpy` 数组：

```
In [5]: rlist = np.array(rlist)
```

我们这样做是为了可以通过数组切片获取分量。$x-$ 和 $y-$ 分量分别存储在第一列和第二列，即 `rlist[:, 0]` 和 `rlist[:, 1]`。例如，以下代码绘制位置的 $x-$ 和 $y-$ 分量随时间的变化图：

```
In [6]: plt.plot(tlist, rlist[:,0], tlist, rlist[:,1])
```

速度可以用同样的方式绘制，完整的结果（此处未显示，参见程序输出）对于任何在入门物理学中学习过抛体运动的人来说都应该非常熟悉。水平位置-时间曲线是一条直线，因为重力加速度在垂直方向，所以水平速度是恒定的。

因此，相应的垂直位置-时间曲线是一条向下的抛物线，垂直速度线性减小，其斜率等于 $-g$。注意，在轨迹的顶部，即最大 $y-$ 位置处，$v_y$ 为零，但 $a_y$ 仍然是 $-g$，而不是有时被误解的零。这是因为我们无法通过观察位置的单个数据点来判断速度，我们至少需要两个点来确定位置的变化，并根据公式 (5.1) 获得速度。同样，我们无法通过速度的单个数据点来确定加速度，我们必须观察至少两个点之间速度的趋势。在这种情况下，$v_y - t$ 显然处处显示恒定的斜率，因此处处加速度恒定，包括在顶部。

尽管程序按预期工作，我们仍然应该将结果与众所周知的解析解进行比较。例如，我们可以测试轨迹和能量守恒的准确性，并确定哪些因素影响准确性（参见练习 5.2）。我们还可以尝试虚拟打靶练习（练习 5.3）。这种验证很重要，因为正如我们接下来将要讨论的，涉及阻力的真实抛体运动没有已知的解析解。

## 5.4 有空气阻力的抛体运动

早些时候我们讨论了仅在重力作用下的理想抛体运动。从日常生活中我们知道，空气阻力或阻力会影响空气中的运动，观察羽毛上下飘动的人可以确认这一点。我们可以有效地将空气阻力的经验模型建模为与速度相关的力（参见 Taylor (2005)），

$$\mathbf{F}_d = -b_1 \mathbf{v} - b_2 v \mathbf{v}. \tag{5.12}$$

在公式 (5.12) 中，v 是抛体相对于空气的速度，$v = |\mathbf{v}| = \sqrt{v_x^2 + v_y^2}$ 是速率，$b_1$ 和 $b_2$ 是线性阻力和二次阻力的常数。注意项前的符号为负，表示阻力方向与速度方向相反。显然，如果 $\mathbf{v} = 0$，则没有阻力。

公式 (5.12) 中的线性项是粘性力（粘性空气分子），在低速气流平滑（层流）时很重要。公式 (5.12) 中二次力的来源是运动物体位移并加速前方的空气质量（湍流）。实际上，除了最低速度外，它在所有速度下都占主导地位。系数 $b_1$ 和 $b_2$ 取决于物体的形状和表面特性。虽然两者都可以通过实验测量或理论建模（Frohlich (1984)），但为了说明目的，我们将假设名义值。

由阻力公式 (5.12) 引起的加速度为 $\mathbf{a}_d = \mathbf{F}_d/m = -c_1\mathbf{v} - c_2v\mathbf{v}$，其中 $c_{1,2} = b_{1,2}/m$，假设质量为 $m$。运动方程可以从公式 (5.9) 修改以包含此加速度：

$$\frac{d\mathbf{r}}{dt} = \mathbf{v}, \quad \frac{d\mathbf{v}}{dt} = -g\hat{j} - c_1\mathbf{v} - c_2v\mathbf{v}. \qquad (5.13)$$

由于二次阻力，这些方程不再有封闭形式的解析解，因此我们必须数值求解它们。但基于程序 A.3.1，这并不构成特别的障碍。我们只需要根据公式 (5.13) 包含 $\mathbf{a}_d$。修改后的程序 A.3.2 在结构上与程序 A.3.1 相似。主要区别在于：

```
In [7]: speed = np.sqrt(v[0]**2 + v[1]**2)
        a = ag - c1*v - c2*speed*v
```

加速度现在包括线性和二次阻力。速度数组的向量特性使得加速度的计算变得直接。注意主循环也改为 while 循环，一旦 $y$ 位置变为负值就终止，而不是固定步数。我们可以将结束时的 $x$ 位置视为射程。

程序 A.3.2 的结果如图 5.2 所示。我们立即看到与理想抛体运动的关键区别。$x$ 位置是弯曲的，而不是直线。它向下弯曲，反映了 $v_x$ 正在减小的事实，因为阻力引起了负的水平加速度以及垂直加速度，导致 $v_x$ 减小，这可以从相应的 $v_x$ 线看出。

$y$ 位置看起来大致像抛物线，但仔细观察会发现它不再前后对称，即顶部之前的上升速率与顶部之后的下降速率不同。这种不对称性在轨迹（$y$ 对 $x$，未显示，练习 5.4）中也可以观察到。当然，由于 $x$ 位置曲线向下弯曲，射程也变短了。两条速度曲线都显示出非恒定的斜率，因为阻力随速度变化。它们随时间趋于平缓，如果允许继续足够长的时间，将达到一个恒定值，即终端速度。此外，阻力是一种耗散力，![](img/f1671fe7c516baaaeeac46d2008a280d_111_0.png)

图 5.2 分别展示了在有阻力的抛体运动中，位置和速度随时间变化的曲线。这里仅考虑二次阻力，具体参数为 $c_1 = 0$ 和 $c_2 = 0.2$。蓝色和橙色分别对应 $x-$ 和 $y-$ 分量。

机械能将不像理想情况下那样守恒。如果增大阻力系数，所有这些效应都会增强，这显示了阻力相对于重力的重要性。这将在练习 5.4 中进一步探讨。

## 5.5 周期性运动

在将时间步进法应用于抛体运动并进行测试后，我们现在可以使用相同的技术来研究一种特殊的运动——周期性运动，它在我们周围随处可见。例子包括单摆、行星绕太阳运动、心跳等等。在本节中，我们将讨论两个截然不同但又密切相关的基础系统：简谐振子和引力作用下的行星运动，这是已知仅有的两个支持闭合轨道的系统。

### 5.5.1 简谐振子

最简单的周期性运动是简谐振子（SHO），可以说也是物理学中最重要的模型。简谐振子由一个质量为 $m$ 的粒子连接到一个劲度系数为 $k$ 的弹簧组成。其受力由胡克定律描述，$\mathbf{F} = -k\mathbf{r}$，其中 $\mathbf{r}$ 是偏离平衡位置的位移。这种力是许多原子电磁相互作用产生的经验力，而非自然界的基本力。

我们可以像之前那样写下简谐振子的运动方程，

$$\frac{d\mathbf{r}}{dt} = \mathbf{v}, \quad \frac{d\mathbf{v}}{dt} = \mathbf{a}, \quad \mathbf{a} = -\omega^2\mathbf{r}, \qquad (5.14)$$

其中 $\omega = \sqrt{k/m}$ 是固有振荡频率。简谐振子的解是周期性的且广为人知，但对其进行数值模拟仍然对我们有益。

![](img/f1671fe7c516baaaeeac46d2008a280d_112_0.png)

像之前类似情况一样，将欧拉法应用于方程 (5.14)，我们可以编写一个如程序 A.3.3 所示的简谐振子程序（另见附录 A 中的 GlowScript 版本）。总体而言，它与本章中开发的其他程序类似。输出结果如图 5.3 所示。

图 5.3 确实如预期那样显示了位置-时间曲线中的正弦振荡。振荡频率为 ω，周期为 T = 2π/ω。事实上，将方程 (5.14) 的一阶常微分方程改写为紧凑的二阶常微分方程是有帮助的，

$$\frac{d^2\mathbf{r}}{dt^2} = -\omega^2\mathbf{r}, \qquad (5.15)$$

这就是著名的谐振子方程，其解为正弦形式

$$r_i = A_i \sin(\omega t + \phi_i), \quad (i = x, y), \qquad (5.16)$$

其中 $A_i$ 和 $\phi_i$ 分别是振幅和相位，这是二阶常微分方程的两个常数，需要由初始条件确定。我们将从图 5.3 或程序 A.3.3 中提取这些参数留作练习（练习 5.5）。

轨迹是闭合的，这意味着粒子在每个周期后会重复相同的轨道。事实上，该轨道是一个以原点为中心并绕原点旋转的椭圆。椭圆的形状（即离心率）和方向取决于初始条件。有趣的是，周期与轨道的形状或初始条件无关，这与接下来在 5.5.2 节中讨论的引力作用下的行星运动形成鲜明对比。

程序的核心在于这段代码，

```python
r = r + v*dt
a = - omega**2 * r
v = v + a*dt
```

我们首先更新位置向量，然后使用最新位置计算加速度，最后更新速度。这是有意为之的。

看起来我们应该先使用步骤开始时的位置值（在位置更新之前）来计算加速度。然而，如果我们那样做了，位置将不再是精确的正弦曲线，轨迹也不会是一个闭合的椭圆。相反，振荡振幅会随时间增加，轨迹会向外螺旋。因此，顺序很重要。我们将验证这一点留作练习（练习 5.5）供读者完成。

原因是欧拉法并不精确，一个小误差会在每一步中增长，在振荡运动中通常呈指数增长。幸运的是，可以证明，通过使用最新位置计算加速度并随后更新速度，可以约束误差。这种欧拉法中的顺序改变被称为欧拉-克罗默法，即方程 (4.10)。后者应尽可能应用于物理系统，但在周期性运动和保守系统中应用至关重要。

欧拉-克罗默法之所以如此有效，可以定性理解如下：想象一个连接到弹簧的粒子正在远离平衡位置并减速。假设 $x_n$ 是到达转折点（最大伸长量）的前一步。预测的下一个位置 $x_{n+1}$ 应该是速度为零的转折点。但如果我们使用 $a(x_n)$ 来预测下一个速度，它会接近零但不为零，导致过冲。非物理的过剩能量会积累起来。相反，使用 $a(x_{n+1})$ 可以防止过冲，从而守恒能量。

顺便提一下，欧拉-克罗默法是所谓的辛方法家族的一员。它们保留了重要的物理性质，包括能量、闭合路径和时间反演。这些方法具有很高的物理保真度，应优先于那些可能阶数更高但保真度较低的方法。

类似于方程 (5.6)，我们可以将欧拉-克罗默法用向量形式表示如下，

$$\mathbf{r}_1 = \mathbf{r}_0 + \mathbf{v}_0 \times \Delta t,$$
$$\mathbf{v}_1 = \mathbf{v}_0 + \mathbf{a}(\mathbf{r}_1) \times \Delta t. \quad (\text{Euler-Cromer}) \tag{5.17}$$

这种方法简单但功能强大，足以解决许多问题，正如下一个相关示例所示。

### 5.5.2 行星运动

在天体物理和行星系统中，运动受牛顿万有引力定律支配，

$$\mathbf{F} = -GMm \frac{\mathbf{r}}{r^3}. \tag{5.18}$$

这里，$\mathbf{F}$ 是质量分别为 $M$ 和 $m$、相距 $r$ 的两个天体之间的引力，$G$ 是引力常数。负号表示力是相互吸引的。如果我们取从 $M$ 指向 $m$ 的位置向量，那么方程 (5.18) 就是作用在质量 $m$ 上的力。为简单起见，我们假设 $m$ 远小于 $M$，即 $m \ll M$，这样 $M$ 在空间中保持固定，而 $m$ 绕 $M$ 运动。与简谐振子中的弹簧力不同，引力是自然界的基本力。

给定由方程 (5.18) 描述的引力，运动方程变为

$$\frac{d\mathbf{r}}{dt} = \mathbf{v}, \quad \frac{d\mathbf{v}}{dt} = \mathbf{a}, \quad \mathbf{a} = -GM \frac{\mathbf{r}}{r^3}. \tag{5.19}$$

注意，在加速度 $\mathbf{a} = \mathbf{F}/m$ 中消去后，较小的质量 $m$ 被约掉了。除了加速度的具体形式外，这些方程与简谐振子的方程 (5.14) 相同，因此我们预期模拟程序也会类似。

但在深入之前，有一个重要因素需要考虑：尺度。天体物理系统尺度很大，因此在数值计算中使用国际单位制（SI）会很笨拙且不自然。此外，这些国际单位制的值在数量级上如此之大，以至于结果在直观上往往意义不大。最好使用所考虑系统的自然单位进行计算。

为了说明这一点，让我们考虑一个质量为 $m$ 的测试体在半径为 $a$ 的圆轨道上绕质量更大的天体 $M$ 运动。引力加速度等于向心加速度，根据方程 (5.19)，我们有 $GMm/r^2 = mv^2/r$，或 $GM = rv^2$。长度的自然单位是半径 $a$，由于运动是周期性的，时间的自然单位是周期 $T$。此外，如果速度单位选择为 $v_0 = a/T$，则圆周运动的速度为 $2\pi v_0$。因此，在这些单位下，我们有

$$GM = 4\pi^2, \quad \text{单位：} av_0^2 = a^3/T^2. \tag{5.20}$$

由于 $GM$ 总是作为一个整体出现，因此无需单独定义 $G$ 和 $M$ 的单位。

例如，对于地日系统，我们有 $a = 1$ AU（天文单位），$T = 1$ 年，$GM = 4\pi^2$ AU$^3$/年。为方便起见，我们可以称这些为太阳单位制。注意，这些自然单位可以推广到其他系统。例如，对于地月系统，长度单位将是地月距离，时间单位大约是一个月（27.3天），在缩放单位下 $GM$ 仍然是 $4\pi^2$，其中 $M$ 现在指的是地球的质量。我们可以称这些为月球单位制。

使用太阳单位制，我们可以通过稍微修改程序 A.3.3 来考虑引力加速度方程 (5.19)，从而模拟任何行星绕太阳的运动。改动很小，完整程序 A.3.4 的最关键部分如下所示，

```python
In [9]: rmag = np.sqrt(r[0]**2 + r[1]**2)
       a = - GM * r/rmag**3
```

上述代码只是计算引力加速度，而不是弹簧力。执行程序 A.3.4 将产生比最初看起来有趣得多的结果。例如，该程序将显示一个闭合的椭圆轨道（未显示），类似于图 5.3 中简谐振子所见的轨道。同样值得注意的是，胡克定律和引力是已知仅有的两种支持闭合轨道的力（参见 Goldstein 等人，2002）。

然而，两者存在几个关键区别。首先，在简谐运动（SHO）中，重心（太阳）是椭圆的焦点而非中心。尽管如此，开普勒第二定律——径向矢量在相等时间内扫过相等面积——仍然适用于行星运动和简谐运动。这是因为两种力都是中心力，因此角动量守恒。其次，行星运动的周期取决于形状和初始条件，而在简谐运动中则与两者无关。第三，也是最重要的一点，行星可以通过足够能量逃离引力场，而简谐运动无论能量多大都保持束缚状态。引力按 $1/r^2$ 递减，当能量为正时，行星会偏转至无穷远，这也称为散射。著名的卢瑟福散射导致了原子核的发现，因为原子核之间的库仑力也按 $1/r^2$ 递减。在简谐运动中不可能发生散射，因为胡克力随 $r$ 线性增加，这是一种经验力，如前所述，它并非自然界的基本力，与引力不同。

程序 A.3.4 是通用的，适用于任何受引力束缚的双星系统，包括地日或地月系统（参见 VPython 版本以查看动画行星运动）。那么，我们可能会问，如何确定正在模拟的是哪颗行星？答案在于初始条件的设置。例如，如果我们感兴趣的是地球，可以在太阳单位制中设置初始条件为 $\mathbf{r}_0 = [1, 0]$ 和 $\mathbf{v}_0 = [0, 2\pi]$，这对应于将地球置于单位圆右侧，并以地球的轨道速度垂直向上运动。在练习 5.7 中探索其他初始条件。

### 5.5.3 精度与高阶方法

我们已经看到欧拉和欧拉-克雷默方法能产生相当准确的结果。精度主要由步长 $\Delta t$ 控制，但我们尚未讨论如何选择特定值，除了它应该很小。但相对于什么来说很小？

在每个系统中，都有一个典型（特征）时间尺度。例如，自由落体的小球可能持续几秒钟，而地球绕太阳运行则需要一年。我们可以将这个特征时间估计为 $\tau_c \sim L_c/v_c$，其中 $L_c$ 是问题的特征尺寸，$v_c$ 是典型速度。为了准确，我们应该选择 $\Delta t/\tau_c \ll 1$（例如 0.01）。但还应考虑其他因素，包括高度振荡行为或奇点，这可能需要更小的比例。

通常，较小的步长会导致更高的精度。但在精度和速度之间存在权衡。完成模拟所需的步数按 $N \sim 1/\Delta t$ 缩放，因此 $\Delta t$ 越小，模拟时间越长。但减小步长并不是提高精度的唯一方法。通常可以通过高阶方法实现相同的目标。

欧拉方法及其变体欧拉-克雷默方法是一阶方法，这意味着它在 $\Delta t$ 上是一阶精度的，局部误差为 $O_1 \sim (\Delta t)^2$。有实现更高精度的方案，包括著名的龙格-库塔系列（参见 Press 等人 (2007)），其中欧拉方法是第一个成员。

类似地，可以构造一个辛系列，其中欧拉-克雷默方法是第一个成员。下一个成员是所谓的蛙跳法（参见公式 (4.11)），它以蛙跳方式推进公式 (5.7)，

$$\mathbf{r}_m = \mathbf{r}_0 + \mathbf{v}_0 \times \frac{\Delta t}{2},$$
$$\mathbf{v}_1 = \mathbf{v}_0 + \mathbf{a}(\mathbf{r}_m) \times \Delta t,$$
$$\mathbf{r}_1 = \mathbf{r}_m + \mathbf{v}_1 \times \frac{\Delta t}{2}. \quad (\text{蛙跳法}) \qquad (5.21)$$

蛙跳法（也称为 Verlet 法）有三个阶段。首先，迈出半步以获得中点处的中间位置 $\mathbf{r}_m$。其次，迈出整步，使用在中点 $\mathbf{a}(\mathbf{r}_m)$ 处计算的加速度来找到新速度 $v_1$。第三，再迈出半步，使用新速度获得新位置 $\mathbf{r}_1$。每个阶段都使用前一阶段可用的最新值。

蛙跳法比欧拉-克雷默方法多一个阶段，但它是二阶精度的，即局部误差为 $O_2 \sim (\Delta t)^3$。蛙跳法相对于欧拉-克雷默方法的优势是显著的。为了理解原因，令 $h_1 = (\Delta t)_1$ 和 $h_2 = (\Delta t)_2$ 分别为欧拉-克雷默和蛙跳法的步长。如果我们希望在可比的误差水平 $O_1 \sim O_2$ 下获得数值解，我们预期步长之间的关系为 $h_2^3 \propto h_1^2$，或 $h_2 \sim \alpha h_1^{2/3}$，其中 $\alpha$ 是一个数量级为 1 的因子。速度增益由 $N_1/N_2 \sim h_2/h_1$ 给出。下表显示了步长与速度增益的关系。

表 5.1 显示，随着 $h_1$ 每降低一个数量级，速度增益增加约 $\sim 2.1$ 倍。即使对于中等小的 $h_1$，这也是相当可观的。蛙跳法仅比欧拉-克雷默方法多一个阶段，具有相同的保真度，但提供了显著的速度增益。它稳健、准确，应该是相对简单系统模拟的首选方法（参见练习 5.6）。

**表 5.1** 在可比误差水平下，蛙跳法相对于欧拉-克雷默方法的步长和速度增益

| 欧拉-克雷默 | | 蛙跳法 | | 速度增益 |
| :--- | :--- | :--- | :--- | :--- |
| $h_1$ | $N_1$ | $h_2$ | $N_2$ | $N_1/N_2$ |
| 0.100 | 10.0 | 0.215 | 4.64 | 2.15 |
| 0.010 | 100 | 0.046 | 21.5 | 4.64 |
| 0.001 | 1000 | 0.010 | 100 | 10.0 |

## 5.6 交叉电磁场中的运动

电磁力是另一种基本力，类似于引力。然而，前者要强得多，因此在电磁力驱动的运动中，我们通常可以忽略引力。一类重要的运动涉及交叉电磁场。我们接下来讨论这种情况。

电磁场对带电粒子施加两种力：由电场 **E** 产生的电力，以及由磁场 **B** 产生的洛伦兹力（参见 Taylor 2005）。力和加速度为

$$\mathbf{F} = q(\mathbf{E} + \mathbf{v} \times \mathbf{B}), \quad \mathbf{a} = \frac{q}{m}(\mathbf{E} + \mathbf{v} \times \mathbf{B}), \qquad (5.22)$$

其中 $q$ 是粒子的电荷，$m$ 是质量，$\mathbf{v}$ 是其速度。

注意，荷质比 $q/m$ 作为单个参数出现在加速度中。这个比值可以通过在交叉电磁场中的运动来测量，其中电场和磁场通常被设置为彼此垂直。

与到目前为止讨论的先前模拟不同，洛伦兹力需要仔细检查。像阻力公式 (5.12) 一样，它依赖于速度，但与阻力不同，由于叉积，洛伦兹力始终垂直于速度。因此，它可以改变粒子的速度，但不能改变其速率或动能，因为它不做功。

在有限步长的数值积分中，由于洛伦兹力引起的速度变化为 $\Delta \mathbf{v} = \frac{q}{m} \mathbf{v} \times \mathbf{B} \Delta t$。因为 $\Delta \mathbf{v}$ 垂直于 $\mathbf{v}$，所以合成速率为 $|\mathbf{v}'| = \sqrt{|\mathbf{v}|^2 + |\Delta \mathbf{v}|^2} > |\mathbf{v}|$。除非我们考虑这个问题，否则能量会人为增加，导致结果不准确，或者更糟，导致不稳定。

我们从两个方面处理这个问题。首先，正如我们在前面的第 5.5.3 节中看到的，蛙跳法易于使用且更准确。我们选择蛙跳法而不是一阶方法，如欧拉或欧拉-克雷默方法，因此可以获得整体更高的精度。

其次，我们分别处理电力和洛伦兹力。由于电力的计算可以照常进行。但在计算洛伦兹力时，只有垂直于磁场 **B** 的分量 $\mathbf{v}_{\perp}$ 受到影响，这同样是由于叉积。因此，我们有 $\mathbf{v}'_{\perp} = \mathbf{v}_{\perp} + \Delta \mathbf{v}$。我们通过此缩放强制速率保持不变

$$\mathbf{v}'_{\perp} \frac{|\mathbf{v}_{\perp}|}{|\mathbf{v}'_{\perp}|} \Rightarrow \mathbf{v}'_{\perp}. \qquad (5.23)$$

现在速度的新大小等于旧大小 $|\mathbf{v}'_{\perp}| = |\mathbf{v}_{\perp}|$，并且具有正确的方向。为了获得垂直速度，我们首先找到平行速度 $\mathbf{v}_{\parallel} = (\mathbf{v} \cdot \hat{\mathbf{B}}) \hat{\mathbf{B}}$，然后从 $\mathbf{v}$ 中减去它，因此 $\mathbf{v}_{\perp} = \mathbf{v} - \mathbf{v}_{\parallel}$。实际实现参见程序 A.3.5。

我们在程序 A.3.5 中实现了上述策略（运行 VPython 版本以查看动画运动）。结果如图 5.4 所示。电场和磁场是垂直的

## 5.7 练习

**5.1. 通过拟合获取运动学参数。** 将运动数据拟合以获取速度和加速度等运动学参数是一种有效且有时必要的方法。我们在本练习中探讨数据拟合。

- (a) 在第5.2节中，程序5.2使用欧拉方法对匀加速运动进行了建模，结果如图5.1所示。在程序5.2中选择你自己的初始值。例如，将加速度设置为负值，预测位置-时间和速度-时间曲线会是什么样子，并绘制草图。运行程序以验证你的预测。

- (b) 既然我们熟悉了程序5.2，修改它以将位置-时间数据拟合到二次关系，从而使用第4.5节讨论的曲线拟合技术提取初始位置、速度和加速度。将最佳拟合值与程序5.2中假设的初始值进行比较。叠加解析结果公式(5.8)。根据比较结果讨论模拟（欧拉方法）的准确性。

- (c) 将速度-时间数据拟合到线性关系以获得初始速度和加速度。这些值与位置-时间拟合结果一致吗？解释任何差异。

**5.2. 验证抛体运动。** 将理想抛体运动的解析位置-和速度-时间结果与程序A.3.1中的数值结果一起绘图。可选地，在循环内添加一条语句来计算和记录机械能（动能加势能，假设质量 $m = 1$ kg）。绘制能量随时间变化的图。它是否如预期那样守恒？

**5.3. 投篮弧线。** 通过图形方法确定篮球投篮所需的角度。假设发射速度 $v_0 = 7$ m/s，并尝试命中距离释放点 $R = 3$ m 远、$h = 1.5$ m 高的位置。忽略空气阻力，球的轨迹为

$$y(x) = \tan \theta \, x - \frac{1}{2} g \frac{x^2}{v_0^2 \cos^2 \theta}.$$

主要绘图函数应接受角度 $\theta$ 作为输入参数。一个可能的伪代码如下：

```
def ploty(theta):
    convert theta to radians
    compute y on the x-grid
    plot y vs x
    mark the height h (at x=R) with an arrow
    set ylim to [0, 2] for easy visual

initialize v0, g set up x grid over [0, R]
interactive(ploty, ...)
```

使用IPywidget（第3.1.2节）的 `interactive` 函数。拖动 $\theta$ 的滑块以找到 $y(R) = h$ 的角度。角度应精确到 $0.2^\circ$ 以内。

注意，只有在离散的角度下，轨迹才能正确弯曲以命中正确的位置。角度的离散性是否让你惊讶？解释原因。

改变其他参数，如初始速度或目标位置，并重复。可以称之为角度的“量子化”。我们将在量子力学中再次看到类似的东西，以能量量子化的形式出现（第7.3节）。

**5.4. 空气阻力的影响。** 我们扩展对现实抛体运动中阻力效应的研究（第5.4节）。

- (a) 使用现有参数，用程序A.3.2绘制 $y$ 对 $x$ 的曲线。解释前后不对称性。在水平和垂直阻力中，就引起不对称性而言，哪一个更重要？我们如何测试它？

- (b) 计算并绘制能量 $E$（动能加势能）随时间的函数（安全地假设单位质量 $m$，或者将其视为 $E/m$，单位质量的能量）。

- (c) 能量损失是由于阻力做功 $W_d$。累积功 $W_d$ 可以在循环中计算（同样是单位质量的功）$W_d/m = \sum_i w_i$，其中 $w_i = \mathbf{a}_d \cdot \Delta \mathbf{r}$ 是在时间间隔 $\Delta t$ 内做的功。$\mathbf{a}_d$ 和 $\mathbf{r}$ 在循环中都是可用的。伪代码如下：

```
ad = - c1*v - c2*speed*v
dW = np.dot(ad, dr)
add dW to W and append W
```

计算 $W_d$ 并将其与上面的 $E$ 一起绘图。同时绘制差值 $E - W_d$。解释结果。

- (d) 在程序A.3.2中，我们假设了一个 $c_2$ 值而没有说明理由。它大致由 $c_2 \sim \rho A/m$ 给出，其中 $\rho$ 是空气密度（$1.2 \text{ kg/m}^3$），$A$ 是物体的横截面积。估算一个半径为 $0.11 \text{ m}$、质量为 $0.4 \text{ kg}$ 的足球的 $c_2$ 值。求出以 $30 \text{ m/s}$ 速度、$40^\circ$ 角踢出的足球的射程和高度。

- (e) 想象一个足球从高悬崖顶部发射并落入深峡谷。当阻力和重力平衡时，它最终应达到终端速度。修改程序A.3.2以找到终端速度。积分运动直到速度达到平台期。数值上，如果两个步骤之间的速度变化 $\Delta v$ 小于某个容差 $\epsilon$，即 $\Delta v/v \le \epsilon$，我们可以说它已达到平台期。用 $\epsilon = 10^{-3}$ 或 $10^{-4}$ 测试收敛性。

**5.5. 简谐振子轨道。**

- (a) 不使用程序A.3.3中的欧拉-克罗默方法来模拟简谐振子（SHO），将其改为欧拉方法。为此，只需在主循环中交换位置和加速度语句的顺序，以便先计算加速度。其余部分保持不变。运行程序并绘制类似于图5.3的结果。轨道是闭合的吗？结果在物理上正确吗？解释（另见练习4.3）。

- (b) 根据公式(5.16)拟合位置 $x$ 和 $y$ 以获得振幅 $A_{x,y}$ 和相位 $\phi_{x,y}$。可选地，在同一图上绘制拟合曲线与实际曲线。什么初始条件会导致相同的振幅 $A_x = A_y$？测试它。是否也可能有相同的相位 $\phi_x = \phi_y$？

**5.6. 蛙跳积分器。**

在SHO模拟程序A.3.3中实现蛙跳方法公式(5.21)。检查它是否正常工作并产生与图5.3所示相同的结果。在主循环中计算能量 $E$，并绘制差值 $E - E_0$（其中 $E_0$ 是初始能量）随时间的变化，分别使用欧拉-克罗默方法和蛙跳方法。回顾SHO的单位质量能量为 $E/m = \frac{1}{2}(\omega^2 r^2 + v^2)$。建议的伪代码如下：

![](img/f1671fe7c516baaaeeac46d2008a280d_118_0.png)

**图5.4** 交叉电磁场中带正电粒子的轨迹。电场、磁场和初始速度由相应的箭头表示。磁场和初始速度在三种情况下相同。实线和虚线曲线分别对应于零电场和中等电场。点划线曲线对应于一个电场，该电场完全抵消了洛伦兹力，如箭头所示。粒子以水平初始速度（$v_z = 0$）进入交叉场。

显示了三种不同电场下的三种情况的结果。在零电场的情况下，唯一的力是洛伦兹力（重力可忽略不计），运动是典型的螺旋（螺旋线），在 $y - z$ 平面内做圆周运动，沿 $x$ 方向做平移运动。如果我们知道圆周运动的半径，可以利用这一特性来测量电荷质量比 $q/m$。

当电场增加到中等水平时，螺旋运动持续，但在 $y - z$ 平面内不再是圆形。相反，它在 $z$ 方向被拉长，像一个椭圆。由于额外的电场力，还有一个向上和向右的偏移。当电场进一步增加，使其从一开始就完全抵消洛伦兹力时，运动是一条直线。这个条件有许多应用。例如，它可以用作速度选择器。除非进入电场的粒子具有正确的速度，即 $v_y = E/B$，否则它将被向上或向下偏转。只有速度匹配的粒子才能不受影响地通过。

仔细观察（见练习5.9），我们发现在零电场的情况下，投影到 $y - z$ 平面上的圆是闭合的，并且速度在很大程度上保持恒定。这表明我们在程序A.3.5中实现的策略运行良好。与标准蛙跳算法公式(5.21)相比，关键的修改发生在速度的计算中。令 $\mathbf{a}_E = \frac{q}{m} \mathbf{E}$ 和 $\mathbf{a}_B = \frac{q}{m} \mathbf{v} \times \mathbf{B}$，修改后的步骤为：

$$\mathbf{v}_m = \mathbf{v}_0 + \mathbf{a}_E \times \frac{\Delta t}{2}$$
$$\mathbf{v}'_m = \mathbf{v}_m + \mathbf{a}_B \times \Delta t$$
$$\mathbf{v}_1 = \mathbf{v}'_m + \mathbf{a}_E \times \frac{\Delta t}{2}$$

我们将电场的计算分成两个半步。我们首先迈出半步，计算仅由电场引起的中间速度 $\mathbf{v}_m$。接下来迈出一个全步，获得仅由磁场引起的更新后的中间速度 $\mathbf{v}'_m$。这里还应应用速度缩放公式(5.23)，以便在洛伦兹力弯曲后速度保持恒定（见程序A.3.5）。最后，我们用 $\mathbf{a}_E$ 再迈出半步，以找到最终的速度 $\mathbf{v}_1$。通过将电场的计算分开，它相当于在 $\mathbf{a}_B$ 的计算中有效地使用了由 $\mathbf{a}_E$ 引起的平均速度变化。这导致了更高的精度。程序A.3.5可以作为一个模板，用于进一步探索电磁场中的运动，包括验证能量守恒（练习5.9）以及在非均匀甚至随时间变化的场中的运动。

def energy(r, v):
    r2 = np.dot(r, r)  # r的平方
    v2 = np.dot(v, v)  # v的平方
    return 0.5 * (omega**2 * r2 + v2)
......
E0 = energy(r, v)
while t < 10.0:
    ......
    E = energy(r, v)
    将E添加到E列表中
    ......

将E列表转换为Earray = np.array(E列表)
绘制 Earray - E0 随时间变化的图

比较小振荡情况，评论两种方法的准确性。

### 5.7. 行星的进动。
使用程序A.3.4探索行星运动。默认的初始条件导致近似圆形的轨道。现在，将初始位置更改为 **r** = [1.0, 0.5]，运行模拟。观察轨道形状。接下来，将其更改为 **r** = [0.6, 0.0] 并重复。你应该会看到轨道在旋转，这被称为进动。虽然轨道进动在非二体运动中可能是真实的，但这里的明显进动是由于积分器的低阶不准确性造成的，也就是说，这是一个数值伪影。可选地，通过减小步长Δt或使用更精确的积分器（练习5.8）来进一步研究这种人为进动。

### 5.8. 行星运动。
- (a) 为行星模拟程序A.3.4（参见程序A.1.8）中的主循环计时。增加最终时间（例如到 t < 10000.0），使得使用欧拉-克罗默方法完成大约需要10秒。同时注意轨迹“带”的环状扩散（宽度）。
接下来，在程序A.3.4中实现蛙跳法。再次为主循环计时，并比较结果。特别评论带的宽度。
- (b) 使用上述两种方法计算行星运动中的能量，以及可选的角动量。将它们绘制为时间的函数。从准确性的角度讨论结果。
- *(c) 你可能已经注意到，蛙跳法在5.7节中多花了大约50%的时间，但准确性要高得多。根据表5.1，对于相同的准确性，蛙跳法应该比欧拉-克罗默方法更快。
使用表中列出的相同预期准确性的相应步长，再次运行程序。将步长减小到0.001并重复。你应该记录并绘制更少的点以减少延迟，例如当Δt如此小时，每1000个点记录一个。从速度和准确性的角度描述两种方法的结果。

### 5.9. 磁场中的圆周运动。
带电粒子在纯磁场中的运动是圆周运动（图5.4）。接下来我们将详细研究这种运动。

- (a) 运行程序A.3.5，使用相同的参数，但将电场设置为零。作用在粒子上的唯一力是洛伦兹力。粒子的能量守恒吗？
在程序A.3.5的主循环中添加一条语句，计算并记录动能 $K_i$ 随时间的变化。假设单位质量。绘制动能图，以及相对于初始动能的相对误差 $|K_i - K_0|/K_0$。评论结果。能量守恒得有多好？
- (b) 再次运行电场为零的程序A.3.5。通过仅绘制 $z$ 对 $y$ 的图，将轨迹投影到 $y - z$ 平面。你还应该设置相等的纵横比（参见程序A.3.4）。它看起来是圆形的吗？路径是闭合的吗？使用交互式缩放工具查看更精细的细节。描述你的观察。
从图中读出圆心和半径。将它们记录下来。
- (c) 思考速度和磁场强度对半径的影响。预测如果以下任一项加倍，半径会改变多少：(i) 仅磁场，(ii) 仅速度，以及 (iii) 两者同时加倍。如果可能，与你的搭档或导师讨论。写下你的预测。
重复5.9b部分，测试你的预测，并描述你的发现。
- *(d) 精确获取圆的参数。有三个参数决定一个圆 $(y - a)^2 + (z - b)^2 - r^2 = 0$，圆心为 $(a, b)$，半径为 $r$。我们可以选择三个任意点 $(y_i, z_i)$ 来唯一确定这些参数。
从程序A.3.5主循环后的位置数据中，选择三个相隔一定步数的点，例如从开始算起 $s = 50$ 步。建立如下方程，
$$eqns = [(y_i - a)^2 + (z_i - b)^2 - r^2 = 0, \quad i = 0, s, 2s]$$
使用Sympy求解eqns（第3.3节）

```
In [10]: eqns = [(y[i*s]-a)**2 + (z[i*s]-b)**2 - r*r for i in range(0,3)]
        solve(eqns, a, b, r)
```

将数值 $a, b, r$ 与5.9b部分的图形读数进行比较。可选地，改变三点集 $(y_i, z_i)$ 以检查数值的方差，并与半径的理论预期结果 $r = m|\mathbf{v}_\perp|/qB$ 进行比较。

## 参考文献
C. Frohlich. Aerodynamic drag crisis and its possible effect on the flight of baseballs. *Am. J. Phys.*, **52**: 325–334, (1984).
H. Goldstein, C. Poole, and J. Safko. *Classical mechanics*. (Addison Wesley, New York), 2002.
W. H. Press, S. A. Teukolsky, W. T. Vetterling, and B. P. Flannery. *Numerical recipes: the art of scientific computing*. (Cambridge University Press, Cambridge), 3rd edition, 2007.
J. R. Taylor. *Classical mechanics*. (University Science Books, New York), 2005.

# 振荡与波
振荡和波不仅在自然界中常见，而且密不可分。当拨动一根弦时，附近的原子会开始晃动，推动或拉动邻近的原子进入类似的晃动运动。这会产生一个沿弦传播的波。本质上，机械波是许多粒子集体振荡的结果，在传播过程中携带能量。

在第5章中，我们讨论了单个简谐振子的周期性振荡。现在我们首先将注意力转向少体系统的振荡，也称为耦合振子。我们将研究耦合振子的特性，包括简正模式和频率。随后，我们将讨论弦中波的模拟，我们将看到一些相同的特性。

## 6.1 耦合振子
我们在第5.5.1节中已经看到了单个简谐振子（SHO）的模拟，现在希望将其扩展到包括一个或多个相互耦合的简谐振子。

### 6.1.1 两体振荡
让我们首先考虑一个由质量分别为 $m_1$ 和 $m_2$ 的粒子组成的两体系统，它们由一个劲度系数为 $k$ 的无质量弹簧连接。为简单起见，我们将运动限制在一维，如图6.1a所示。与第5.5.1节中考虑的二维运动不同，弹簧现在连接到两个运动的粒子，而不是一端固定在原点。现在两个粒子相互耦合，成为耦合振子。

![](img/f1671fe7c516baaaeeac46d2008a280d_126_0.png)

**图6.1** 耦合振子。(a) 两体系统；(b) 三体系统

耦合振子的运动方程是什么？从简谐振子的方程(5.14)可以看出，我们需要两对位置和速度变量。对于位置，我们可以使用粒子相对于原点的绝对位置。实际上，使用粒子相对于平衡位置的相对位置更方便，因为要计算弹簧力，我们现在不需要未拉伸弹簧的长度来确定弹簧的拉伸或压缩量，少了一个需要携带的非必要参数。

令 $u_1$ 和 $u_2$ 分别表示 $m_1$ 和 $m_2$ 相对于其平衡点的位置（位移）。从图6.1a可以看出，差值 $u_2 - u_1$ 衡量了弹簧的净拉伸（如果为负则是压缩）。$m_2$ 对 $m_1$ 的力是 $F_{12} = k(u_2 - u_1)$，根据牛顿第三定律，$m_1$ 对 $m_2$ 的力是 $F_{21} = -F_{12} = k(u_1 - u_2)$。虽然力现在涉及两个变量，但它们仍然是恢复力，就像作用在单个粒子上的标准弹簧力一样。以 $F_{21}$ 为例，对于给定的 $u_1$，当 $u_2$ 变得更正时，它变得更负，更用力地将 $m_2$ 拉向平衡位置，反之亦然。

我们有足够的信息开始模拟两体振荡器。然而，我们在这里采取不同的方法，先看一些解析性质，因为这对未来的进展很有启发性。这是在解析方法和计算方法之间建立必要联系以充分理解模型和结果的一个重要例子。

让我们从类似于方程(5.15)的二阶谐振方程开始，

$$\frac{d^2u_1}{dt^2} = -\frac{k}{m_1}(u_1 - u_2), \quad \frac{d^2u_2}{dt^2} = -\frac{k}{m_2}(u_2 - u_1). \tag{6.1}$$

右边只是各自力产生的加速度。

考虑到力的恢复性质，可以合理地预期两体系统中也会有谐振荡。因此，让我们使用方程(5.16)作为试探解，$u_i = A_i \sin(\omega t + \phi_i)$，$i = 1, 2$，其中 $\omega$ 待定。使用 $d^2u_i/dt^2 = -\lambda u_i$，其中 $\lambda = \omega^2$，将试探解代入方程(6.1)，经过一些整理，我们得到，

$$\frac{k}{m_1}u_1 - \frac{k}{m_1}u_2 = \lambda u_1, \tag{6.2a}$$
$$-\frac{k}{m_2}u_1 + \frac{k}{m_2}u_2 = \lambda u_2. \tag{6.2b}$$

这里我们有两个线性方程需要求解。假设我们这样进行：从方程(6.2a)中用 $u_1$ 表示 $u_2$，并将其代入方程(6.2b)以得到 $u_1$，我们有

### 6.1.2 正常模式

$$\left[\left(\frac{k}{m_1}-\lambda\right)\left(\frac{k}{m_2}-\lambda\right)-\frac{k^2}{m_1 m_2}\right] \times u_1=0. \tag{6.3}$$

这个关系很有趣，因为我们试图求解 $u_1$，但最终得到的是两个项的乘积等于零，因此要么 $[\cdots]=0$，要么 $u_1=0$。后者是零解，在物理上不可接受。前者则对 $\lambda$（或 $\omega$）施加了限制，只有离散的、特定的值才可能。显然，关系式 (6.3) 和这些离散值在数学上分别被称为特征方程（或本征方程）和特征值。

求解方程 (6.3) 中的二次方程 $[\cdots]=0$，得到两个特征值，

$$\lambda_{1,2}=\left[0, \frac{k}{\mu_{12}}\right], \quad \mu_{12}=\frac{m_1 m_2}{m_1+m_2}. \tag{6.4}$$

我们认识到 $\mu_{12}$ 是 $m_1$ 和 $m_2$ 之间的约化质量。特征频率 $\omega=\sqrt{\lambda}=[0, \sqrt{k / \mu_{12}}]$ 被称为本征频率（或固有频率）。

在讨论这一切的物理意义之前，让我们稍作偏离，从线性代数的角度简要回顾一下特征值问题，方程 (6.2a) 和 (6.2b) 只是其中的一个示例。将这些方程改写为矩阵形式是标准做法，

$$\mathbf{A u}=\lambda \mathbf{u}, \quad \mathbf{A}=\left[\begin{array}{cc}\frac{k}{m_1} & -\frac{k}{m_1} \\ -\frac{k}{m_2} & \frac{k}{m_2}\end{array}\right], \quad \mathbf{u}=\left[\begin{array}{l}u_1 \\ u_2\end{array}\right]. \tag{6.5}$$

矩阵 $\mathbf{A}$ 是方阵，被称为系统矩阵（或刚度矩阵）。包含解的列矩阵 $\mathbf{u}$ 被称为状态向量或特征向量。方程 (6.5) 是一个特殊的线性系统，因为 $\mathbf{A}$ 作用于 $\mathbf{u}$ 的效果必须产生相同的状态向量，最多相差一个整体缩放因子 $\lambda$。显然，并非任何 $\lambda$ 值都能满足要求，只有特定的值可以，即

$$\operatorname{det}|\mathbf{A}-\lambda \mathbf{I}|=0. \tag{6.6}$$

原则上，方程 (6.6) 的行列式会产生一个 $N$ 次多项式，其中 $N$ 等于 $\mathbf{A}$ 的维数，从而得到 $N$ 个根，方程 (6.3) 是 $N=2$ 的一个特例。当 $N$ 较小时，例如当前情况下的方程 (6.4)，直接求解多项式方程是一种选择。但对于稍大的 $N$，这就不切实际了。正如我们接下来将看到的，成熟的计算方案非常适合这项任务。

一旦获得特征值，无论通过何种方式，我们都可以将它们代入方程 (6.5)，以找到与给定特征值对应的特征向量，最多相差一个整体常数。这个常数可以通过称为归一化的程序来确定。在我们的情况下，将特征值方程 (6.4) 代入方程 (6.2a) 和 (6.2b) 得到以下结果，

$$\lambda_1=0: \mathbf{u}_1=\left[\begin{array}{l}1 \\ 1\end{array}\right] ; \quad \lambda_2=\frac{k}{\mu_{12}}: \mathbf{u}_2=\left[\begin{array}{c}-\frac{m_2}{m_1} \\ 1\end{array}\right]. \tag{6.7}$$

本征频率和特征向量方程 (6.7) 合称为正常模式（或本征模式），它们是基本模式（参见 Fowles and Cassiday (2004)）。这些正常模式代表什么样的运动？特征向量给出了位置 $u_1$ 和 $u_2$ 的相对比例。在方程 (6.7) 的第一正常模式中，$\omega_1 = 0$，运动根本不是振荡的。因为 $u_1 = u_2$ 始终成立，该模式代表两个粒子做匀速平动，要么静止，要么以恒定速度运动，即

$$\omega_1 = 0 : \quad \mathbf{u}_1(t) = \begin{bmatrix} 1 \\ 1 \end{bmatrix} \times (u_{cm} + v_{cm}t). \tag{6.8}$$

我们可以将其归因于质心的运动，因为没有净外力。正如之前第 5.1 节所见，如果加速度为零，位移将是线性的。因此，两个常数 $u_{cm}$ 和 $v_{cm}$ 分别代表质心的位移和速度。

在方程 (6.7) 的第二正常模式中，$\omega_2 \neq 0$，完整解必须包含先前假设的正弦时间依赖性，

$$\omega_2 = \sqrt{\frac{k}{\mu_{12}}} : \quad \mathbf{u}_2(t) = \begin{bmatrix} -\frac{m_2}{m_1} \\ 1 \end{bmatrix} \times A \sin(\omega_2 t + \phi). \tag{6.9}$$

该模式代表两个粒子以 $u_1/u_2 = -m_2/m_1$ 的比例反向振荡。负号表示 $u_1$ 和 $u_2$ 彼此相位相差 $180^\circ$，位于质心的两侧。速度 $\dot{u}_1$ 和 $\dot{u}_2$ 也是如此。我们将其归因于绕质心的振荡，因为 $m_1 u_1 + m_2 u_2 = 0$ 始终成立。常数 $A$ 和 $\phi$ 分别是振幅和相位。

这两种正常模式可以完全描述两体系统的运动。换句话说，任何运动都可以分解为这两种基本模式的线性组合，

$$\mathbf{u}(t) = \mathbf{u}_1(t) + \mathbf{u}_2(t) = \begin{bmatrix} u_1(t) \\ u_2(t) \end{bmatrix}, \tag{6.10}$$

其中方程 (6.8) 和 (6.9) 中的常数由初始条件 $u_1(0)$、$u_2(0)$、$\dot{u}_1(0)$ 和 $\dot{u}_2(0)$ 确定，如下所示（练习 6.1）：

$$u_{cm} = \frac{m_1 u_1(0) + m_2 u_2(0)}{m_1 + m_2}, \quad v_{cm} = \frac{m_1 \dot{u}_1(0) + m_2 \dot{u}_2(0)}{m_1 + m_2},$$
$$\phi = \arctan \left( \omega_2 \frac{u_1(0) - u_2(0)}{\dot{u}_1(0) - \dot{u}_2(0)} \right), \quad A = \frac{m_1 [u_2(0) - u_1(0)]}{(m_1 + m_2) \sin \phi}. \tag{6.11}$$

![图 6.2 两体耦合振子的位移随时间变化图，分别为 $u_1$（左）和 $u_2$（右）。在每种情况下，实线是总位移，点划线是正常模式 $\mathbf{u}_1$（质心运动），虚线是正常模式 $\mathbf{u}_2$（绕质心振荡）。使用的参数为 $m_1 = 1$ kg，$m_2 = 2$ kg，$k = 1$ N/m。初始条件为 $u_1(0) = 0.1$ m，$u_2(0) = 0.5$ m，$\dot{u}_1(0) = 0.2$ m/s，$\dot{u}_2(0) = 0](img/f1671fe7c516baaaeeac46d2008a280d_129_0.png)

为了说明这些正常模式，我们在图 6.2 中展示了从程序 A.4.2（见练习 6.2）获得的模拟结果。每个粒子的位移 $u_1$ 和 $u_2$ 分别显示在单独的图中。在每个图中，总位移显示为在稳定增长的趋势线上叠加了一个振荡分量。确实，趋势线是由于质心运动方程 (6.8) 引起的第一正常模式 $\mathbf{u}_1(t)$，而振荡是第二正常模式 $\mathbf{u}_2(t)$ 方程 (6.9)。当根据初始条件方程 (6.11) 确定的两个正常模式相加时，它们重现了总位移。

这些结果和分析说明了一个普遍规律：任何两体问题都可以在质心参考系中简化为一个有效的一体问题。因此，真正的多体效应必须涉及至少三个物体。

#### 符号计算

在详细讨论了两体系统之后，我们现在可以将其扩展到三个或更多物体。在此之前，这是一个回顾第 3.3 节关于使用 SymPy 进行符号计算的好时机，因为如前所述，当 $N$ 稍大时，特征值问题的难度将显著增加，手动计算很快变得难以处理。

通常，数值计算可以通过符号计算得到显著增强，特别是使用 SymPy，这是一个用于 Python 符号代数的通用库（第 3.3 节）。这里我们演示其在特征值问题中的应用，但其范围和能力远不止于此（见第 7 章）。以下代码来自程序 A.4.1。

```python
In [1]: from sympy import *    # import symbolic lib sympy
       init_printing()          # pretty output
```

```python
In [2]: # declare variables
       m1, m2, m3, m, M = symbols("m_1 m_2 m_3 m M", real=True, positive=True)
       k, k1, k2 = symbols("k k1 k2", real=True, positive=True)
```

在上面的第一个单元格中，我们导入 `sympy` 并设置“漂亮”打印，以便输出可以显示常见的数学符号，包括希腊字母和下标或上标。接下来，我们使用 `symbols` 声明变量，以便它们可以在代数表达式中使用。与变量相关的其他属性可以通过参数指定，例如所示的 `real` 和 `positive` 属性。

下面我们根据方程 (6.5) 构建系统矩阵 $A$，并简单地调用内置的 `eigenvals` 和 `eigenvects` 方法来获取特征值和特征向量。

```python
In [3]: A = Matrix([[k/m1,-k/m1],[-k/m2,k/m2]])    # 2 x 2 system matrix
       A
```

```
Out[3]: $\begin{bmatrix} \frac{k}{m_{1}} & -\frac{k}{m_{1}} \\ -\frac{k}{m_{2}} & \frac{k}{m_{2}} \end{bmatrix}$
```

```python
In [4]: vals = A.eigenvals()    # eigenvalues only
       vals
```

```
Out[4]: $\{0 : 1, \quad \frac{k(m_{1}+m_{2})}{m_{1}m_{2}} : 1\}$
```

```python
In [5]: vecs = A.eigenvects()    # eigenvectors
       vecs
```

```
Out[5]: $\left[\left(0, 1, \left[\begin{bmatrix} 1 \\ 1 \end{bmatrix}\right]\right), \quad \left(\frac{k(m_{1}+m_{2})}{m_{1}m_{2}}, 1, \left[\begin{bmatrix} \frac{m_{2}}{k} \left(\frac{k}{m_{2}} - \frac{k(m_{1}+m_{2})}{m_{1}m_{2}}\right) \\ 1 \end{bmatrix}\right]\right)\right]$
```

特征值输出单元格显示了两项组，每个特征值对应一组。组中的第一项是特征值，第二项是重数，即相同特征值出现的次数。在我们的情况下，每个特征值只出现一次，因此重数为 1。重数大于 1 的情况是可能的，此时系统被称为简并的。两体系统是非简并的。这两个特征值与我们手动计算的方程 (6.4) 一致。

特征向量输出以三项组给出：特征值、重数和特征向量。属于特征值零的第一个特征向量与之前方程 (6.8) 完全相同，但第二个没有简化形式，尽管它应该与方程 (6.9) 相同。

尽管符号计算功能强大，`sympy` 通常需要帮助来简化结果，有时需要手动操作。有内置的简化方法，包括 `simplify`、`factor` 和 `combsimp`，但成功的程度取决于被简化的表达式。在我们的情况下，因式分解似乎给出了最好的结果，因为结果被简化为方程 (6.9) 的最简形式。

In [6]: factor(vecs)    # 简化结果，也可尝试 simplify()、combsimp()
Out[6]: [(0, 1, [[1], [1]]), (k(m1+m2)/(m1*m2), 1, [[-m2/m1], [1]])]

简正模分析帮助我们理解双体模拟结果（图 6.2）中固有的基本运动。对于双体系统进行符号计算或许有些奢侈，但对于 $N$ 体系统（包括 $N \geq 3$）则不可或缺。接下来我们研究三体振子。

### 6.1.3 三体振动

如前所述，双体系统本质上是具有约化质量的单体问题。非平凡的多体效应至少需要三个物体，这正是本节要讨论的内容。我们将首先借助符号计算来研究简正模，然后模拟三体运动，并根据简正模分析结果。

#### 简正模

在双体系统（图 6.1b）中加入第三个质量 $m_3$ 及其对应的位移 $u_3$，我们现在得到一个包含两个弹簧的三体系统。假设弹簧常数分别为 $k_1$ 和 $k_2$，那么除了 $m_1$ 和 $m_2$ 之间的力 $F_{12} = k_1(u_2 - u_1)$ 外，$m_2$ 和 $m_3$ 之间还会存在另一对作用力与反作用力 $F_{23} = k_2(u_3 - u_2)$。

根据力可以知道各自的加速度，我们可以将运动方程从式 (6.1) 推广，并建立类似于式 (6.2a)、(6.2b) 和 (6.5) 的特征值问题。使用 `sympy` 求解并经过手动简化后，特征值为（参见习题 6.3）：

$$\lambda = \left[0, \frac{1}{2}\left(\frac{k_1}{\mu_{12}} + \frac{k_2}{\mu_{23}} \mp \sqrt{\left(\frac{k_1}{\mu_{12}} - \frac{k_2}{\mu_{23}}\right)^2 + \frac{4k_1k_2}{m_2^2}}\right)\right]; \quad \mu_{ij} = \frac{m_im_j}{m_i+m_j} \qquad (6.12)$$

正如预期，有三个特征值，包括零值。同样，零特征值表示质心的匀速平动。其他非零特征值涉及通常无法简化为双体运动的集体三体运动，显示出所有三个物体的耦合以及真正的多体效应。

如果我们限制式 (6.12) 中的参数，可以得到一些有趣的特例。其中一些情况列于此处。

| $\lambda$ | 条件 |
| :--- | :--- |
| $\left[0, \frac{k_1}{\mu_{12}}\right]$ | $k_2 = 0$ |
| $\left[0, \frac{k_{12}}{\mu_{13}}\right]$ | $m_2 = 0, k_{12} = \frac{k_1 k_2}{k_1 + k_2}$ |
| $\left[0, \frac{k_1}{m_1}, \frac{k_2}{m_3}\right]$ | $m_2 = \infty$ |
| $\left[0, \frac{k}{m}, \frac{3k}{m}\right]$ | $k_1 = k_2 = k, m_1 = m_2 = m_3 = m$ |
| $\left[0, \frac{k}{m}, \frac{\tilde{k}}{\tilde{\mu}}\right]$ | $k_1 = k_2 = k, m_1 = m_3 = m, m_2 = M, \tilde{k} = 2k, \tilde{\mu} = \frac{2m \times M}{2m + M}$ |

在式 (6.13a) 中，由于 $k_2 = 0$，$m_2$ 和 $m_3$ 之间的弹簧被切断，因此结果与双体系统式 (6.4) 相同。类似地，在极限 $m_2 \rightarrow 0$ 下（式 (6.13b)），中间质量被移除，我们再次得到一个具有类似结果的双体系统。

然而请注意，对于式 (6.13b) 中相同的弹簧 $k_1 = k_2 = k$，$m_1$ 和 $m_3$ 之间的有效弹簧长度将加倍，有效弹簧常数将减半 $k_{12} = k/2$。两个弹簧串联会形成一个更长的弹簧，更容易拉伸，因此更弱。相反，将弹簧切成两半会使其更强，弹簧常数加倍。因此，如果我们从一卷均匀弹簧上切下长度为 $L$ 的一段，我们预期 $kL = T$，其中 $k$ 是该段弹簧的常数，$T$ 是一个具有力纲的常数，取决于材料类型。（这个常数实际上是杨氏模量。这一点与第 6.2 节将要讨论的波动方程式 (6.18) 相关。）

在相反的极限 $m_2 \rightarrow \infty$ 下（式 (6.13c)），中间质量不动，$m_1$ 和 $m_3$ 的行为就像两个独立的、无耦合的简谐振子，这在第 5.5.1 节中讨论过。最后，式 (6.13d) 代表相同的弹簧和质量，式 (6.13e) 代表相同的弹簧但不同的中间质量。顺便提一下，后者是研究对称三原子分子（如 $\text{CO}_2$）振动的良好模型。

一般来说，除了质心运动（零频率）外，我们需要分析特征向量来弄清楚每个简正模所代表的振荡。例如，由程序 A.4.1 得到的特例式 (6.13e) 对应的简正模为：

$\lambda_1 = 0 : \mathbf{u}_1 = \begin{bmatrix} 1 \ 1 \ 1 \end{bmatrix} ; \quad \lambda_2 = \frac{k}{m} : \mathbf{u}_2 = \begin{bmatrix} -1 \ 0 \ 1 \end{bmatrix} ; \quad \lambda_3 = \frac{\tilde{k}}{\tilde{\mu}} : \mathbf{u}_3 = \begin{bmatrix} 1 \ -\frac{2m}{M} \ 1 \end{bmatrix} . \quad (6.14)$

简正模 $\mathbf{u}_2$ 表明，外侧质量对称地向相反方向拉伸，而中间质量保持静止。在第三个简正模 $\mathbf{u}_3$ 中，外侧质量同向运动，中间质量反向运动。一个弹簧被压缩，另一个同时被拉伸。我们注意到，这些经典振动的简正模对应于量子力学描述中（第 7.3.3 节）分子（如 CO₂）的振动状态，并且是通过激发振动状态导致温室效应的原因（见第 8.5 节）。为了动态地观察简正模，接下来我们讨论数值模拟。

#### 数值模拟

根据式 (6.1)，我们需要加入第三个质量，并将二阶方程转换为一阶方程以便于数值积分。用 $v_{1,2,3}$ 分别表示 $m_{1,2,3}$ 的速度，得到的三体系统（图 6.1b）运动方程为：

$$\frac{du_1}{dt} = v_1, \quad \frac{dv_1}{dt} = -\frac{k_1}{m_1}(u_1 - u_2),$$
$$\frac{du_2}{dt} = v_2, \quad \frac{dv_2}{dt} = -\frac{k_1}{m_2}(u_2 - u_1) - \frac{k_2}{m_2}(u_2 - u_3), \quad (6.15)$$
$$\frac{du_3}{dt} = v_3, \quad \frac{dv_3}{dt} = -\frac{k}{m_3}(u_3 - u_2).$$

与式 (5.14) 相比，方程数量增加了两倍，变量不再是向量。中间质量的加速度由于额外的力 $F_{23}$ 而有两项。但重要的是，变量是耦合的，即它们相互依赖，因为一个粒子会以非平凡的方式影响另一个粒子的运动。

然而，如果我们把这三个变量视为伪向量的分量，即 $\mathbf{u} = [u_1, u_2, u_3]$，$\mathbf{v}$ 和 $\mathbf{a}$ 类似，我们就可以直接复制程序 A.3.3 的模板来获得三体振子的程序。如完整程序 A.4.2 所示，两个程序在结构上几乎相同，一个显著的区别在于时间步进方法——蛙跳法：

```
In [7]: u = u + 0.5*v*dt          # 蛙跳法
    f12 = -k1*(u[0]-u[1])
    f23 = -k2*(u[1]-u[2])
    a = np.array([f12/m1, -f12/m2 + f23/m2, -f23/m3])
    v = v + a*dt
    u = u + 0.5*v*dt
```

为了处理三体系统潜在的高度振荡行为，我们使用蛙跳法式 (5.21)，因为它比欧拉-克罗默法更精确，但只需要多一行代码。位移 u 首先计算半个时间步；根据最新位移计算的力和加速度用于更新整个时间步的速度；最后，使用最新的速度再次更新位移半个时间步。

![](img/f1671fe7c516baaaeeac46d2008a280d_134_0.png)

**图 6.3** 不同初始条件下三体耦合振子的位移随时间变化。所有初始速度均为零，但初始位移为 $u_1, u_2, u_3 = [1, 0, 1]$ m（左）和 $u_1, u_2, u_3 = [1, 0, 0.5]$ m（右）。在每种情况下，实线对应 $u_1$，点划线对应 $u_2$，虚线对应 $u_3$。由于初始条件，左图中 $u_1$ 和 $u_3$ 曲线重叠。使用的参数为：$k_1 = k_2 = 1$ N/m，$m_1, m_2, m_3 = [1, 3, 1]$ kg。

程序 A.3.3 和 A.4.2 之间的相似性并非偶然。因为 $\mathbf{u}$、$\mathbf{v}$、$\mathbf{a}$ 都是遵循向量运算的 numpy 数组，程序 A.4.2 实际上模拟了一个 $N$ 维振子，本例中 $N=3$。

程序 A.4.2 对应于特例式 (6.13e) 的结果如图 6.3 所示，不同的初始条件决定了哪些简正模被激活及其混合。由于所有初始速度均为零，质心静止，因此没有平动，只预期有式 (6.14) 中的振荡简正模 $\mathbf{u}_2$ 和 $\mathbf{u}_3$。简正频率分别为 $\omega_2, \omega_3 = 1, \sqrt{5/3}$ rad/s。

在第一组初始条件下（图 6.3 左），两个外侧质量 $m_1$ 和 $m_3$ 以相等的位移开始，根据式 (6.14)，这仅激活了简正模 $\mathbf{u}_3$。位移 $u_1$ 和 $u_3$ 随时间保持相等（曲线重叠），并以 $\omega_2$ 振荡。中间质量也以相同频率振荡，但其 ($u_2$) 振幅不同，且相位相差 $180^\circ$。从 $t=0$ 开始，外侧质量向左运动，中间质量向右运动；当 $m_1$ 和 $m_3$ 到达最左端位置时，$m_2$ 正好在最右端位置。然后，三个质量同时反向运动，循环重复。这就是不对称伸缩。通过可视化可以更清楚地看到不对称伸缩（参见附录 A 中的程序）。

请注意，虽然没有平动，但质心不在原点。因此，振荡偏离原点，最大值和最小值关于水平轴不对称。

现在，第二组初始条件的结果（如图 6.3 右所示）解释起来不那么直接。中间质量显示出良好的纯谐波振荡。然而，外侧质量的振荡既不是谐波的，甚至也不是周期性的。要理解这一点，我们注意到式 (6.14) 对于中间质量只支持两个简正模 $\mathbf{u}_1$ 和 $\mathbf{u}_3$，因为它在简正模 $\mathbf{u}_2$ 中的位移为零。因此，无论初始条件如何，中间质量只能以频率 $\omega_3$ 振荡。

相比之下，两种振荡法向模式都对外部质量开放。初始条件不符合任何纯法向模式，因此两者都以 $c_2 \sin(\omega_2 t) + c_3 \sin(\omega_3 t)$ 的混合形式被激活。尽管每个正弦项都是周期性的，但混合后的结果不一定如此，除非频率彼此可公度，即它们的比值为有理数，$\omega_3/\omega_2 = n : l$，其中 $n$ 和 $l$ 为整数。所用参数的实际比值为 $\omega_3/\omega_2 = \sqrt{5}/3 : 1$。因此，在这种情况下频率不可公度，导致 $u_1$ 和 $u_3$ 不是周期性的。$^1$ 也可以通过绘制 $u_1$ 对 $u_3$ 的图并观察路径是否闭合来验证这一点。此类图被称为李萨如图形（参见习题 6.4）。

我们仅讨论了式 (6.13e) 这一特例，但它已经展示了集体运动的一些有趣且非平凡的特征。自然，我们可以预期随着质量数量的增加，复杂性也会增加。当 $N$ 很大时会发生什么？在 $N \gg 1$ 的极限下，振荡在连续介质中传播，我们需要将问题作为波传播来处理。接下来我们讨论波。

### 6.2 波的传播

机械波，如蜂鸟翅膀拍打产生的声波或弦上的振动，在连续介质中传播。这涉及许多原子的集体振荡，波的普遍描述应属于连续介质力学的范畴。幸运的是，上一节中建立的少体振荡器模型足以作为基础，只需极少修改即可用于模拟大 $N$ 极限下的波。然而，我们确实期望在某个时刻将体材料的性质引入模型。

### 6.2.1 波动方程

正如牛顿第二定律是描述点状粒子运动所必需的，这里也需要一个控制许多粒子集体波动的波动方程，可以说，这是质量的牛顿定律形式。

我们通过构建一个近似弦的 $N$ 体振荡器模型来逼近连续波极限，如图 6.4 所示。让我们想象将一根弹性弦分成长度为 $\Delta x$ 的等长段，并在弦上嵌入 $N$ 个相同质量 $m$，每段一个。进一步假设 $m$ 等于一段弦的质量，因此弦可视为无质量。实际上，我们有 $N$ 个质量通过长度为 $\Delta x$、弹簧常数为 $k$ 的无质量迷你弹簧相互连接。

> $^1$ 尽管是非周期性的，但如果对 $u_1$（或 $u_3$）进行离散傅里叶变换（DFT），仍然会在频谱中只发现两个频率。DFT 或相关 FFT 的讨论超出了我们的范围（参见 Cooley 和 Tukey (1965) 的参考文献）。

![](img/f1671fe7c516baaaeeac46d2008a280d_136_0.png)

我们现在考虑弦上位于 $x_n$ 处质量的位移 $u_n$。$^2$ 它是与相邻质量 $x_{n\pm 1}$ 构成的三体振荡器的一部分（图 6.4），因此我们已经从式 (6.15) 知道了运动方程。只需稍微改变符号，并将其重写为二阶方程，我们得到

$$m \frac{d^2 u_n}{dt^2} = k(u_{n-1} - 2u_n + u_{n+1}). \tag{6.16}$$

我们认识到右边括号中的项是二阶导数式 (4.4) 的一部分，或者更准确地说，$u_{n-1} - 2u_n + u_{n+1} = (\Delta x)^2 u''$。代入式 (6.16) 并两边除以 $\Delta x$，我们得到

$$\frac{m}{\Delta x} \frac{d^2 u_n}{dt^2} = k \Delta x \, u''. \tag{6.17}$$

式 (6.17) 几乎就是标准的波动方程，但首先我们需要将参数与体性质联系起来。比值 $m/\Delta x$ 表示线质量密度，因此我们设 $\rho = m/\Delta x$。

从式 (6.13b) 特例之后的讨论中，我们看到将弹簧切成两半会使弹簧常数加倍。这里同样适用：每次将弦分段，段长变短，但有效弹簧常数增加，使得乘积 $k \Delta x$ 保持恒定且有限，即 $k \Delta x = T$（$T$ 表示张力）。

单独的分析使我们能够将 $T$ 与弦的体性质联系起来。$^3$ 将分析应用于弦的每一段（$L = \Delta x$），我们有 $k = YA/\Delta x$，因此 $k \Delta x = YA = T$，$T$ 即前面提到的弦中张力。这就是我们需要的关系。

因为 $u_n = u(x, t)$ 是位置和时间独立变量的函数，我们应该用偏导数代替常导数，$u'' = \partial^2 u/\partial x^2$ 和 $d^2 u/dt^2 = \partial^2 u/\partial t^2$。最后，我们重新整理式 (6.17) 得到波动方程，

> $^2$ 这是纵波，其中振荡方向与波传播方向一致。如果振荡方向垂直，则称为横波。讨论假设是前者，但最终结果式 (6.18) 对后者同样有效。

> $^3$ 考虑一根由许多从一端到另一端的细线组成的弦，每根细线就像一根细弹簧。细线越多，弦越强。但如上所述并从式 (6.13b) 可见，细线越长，细线（因此弦）越弱。因此，弦的“弹簧”常数 $k$ 应与细线数量成正比，而细线数量又与弦的横截面积 $A$ 成正比，与其长度 $L$ 成反比，即 $k = YA/L$，其中 $Y$ 是常数。要将弦拉伸 $\Delta L$，根据胡克定律，力为 $F = k \Delta L = YA \Delta L/L$，或 $Y = \frac{F}{A} / \frac{\Delta L}{L}$，这正是杨氏模量。常数 $Y$ 是材料的体性质。

$$\frac{\partial^2 u(x, t)}{\partial x^2} = \frac{1}{v^2} \frac{\partial^2 u(x, t)}{\partial t^2}, \quad v = \sqrt{T/\rho} \quad (\text{波动方程}). \tag{6.18}$$

波速 $v$ 取决于张力和质量密度。波在更刚性或更轻的弦上传播得更快。式 (6.18) 是一个涉及两个独立变量的偏微分方程（PDE），需要特殊的数值求解技术，稍后讨论。

在欣赏式 (6.18) 的简洁性和数学美感的同时，我们也应体会该过程揭示的物理洞察。一方面，位于 $x$ 处段的加速度为 $a = \partial^2 u/\partial t^2$。另一方面，从左侧（$F_L$）或右侧（$F_R$）邻居拉动该段的力与各自的位移差成正比（式 (6.1)、(4.1)）：$F_L \propto [u(x) - u(x - \Delta x)] \propto u'(x)$ 和 $F_R \propto [u(x + \Delta x) - u(x)] \propto u'(x + \Delta x)$。*合力*由差值 $F_R - F_L = F_{net}$ 给出，结果为 $F_{net} \propto [u'(x + \Delta x) - u'(x)] \propto u''(x)$（本质上，差分的差分是二阶导数；另见第 4.1 节）。因此，式 (6.18) 简单地意味着 $F_{net} \propto a$，即伪装的牛顿第二定律。顺便说一句，遵循同样的推理，可以证明尽管式 (6.18) 是在假设纵波的情况下得到的，但它同样适用于横波（参见 Wang (2016)）。

### 6.2.2 弦上的波

为了模拟弦上的波，我们需要波动方程 (6.18) 的数值解。与我们迄今遇到的运动常微分方程（例如式 (6.15)）不同，波动方程 (6.18) 是一个 PDE。它标志着与 ODE 的质的不同，因为 PDE 至少有两个独立变量，而 ODE 只有一个。ODE 的标准步进方法不再适用于 PDE，至少需要重大重新表述。另一个区别是边界条件影响 PDE 的解。例如，当一端固定或开放时，弦上的波表现不同。这意味着数值求解方法需要考虑 PDE 的类型以及边界条件。

#### 有限差分法

鉴于有限时间步进在时域中表现良好，完全有理由问空间域中的有限差分是否可用于求解像式 (6.18) 这样的 PDE。有限差分法（FDM）正是基于这一思想：它利用空间和时间的离散化，对于某些问题（包括弦上的波）可以很好地工作。

在 FDM 中，在空间（$\Delta x$）和时间（$\Delta t$）上建立规则网格，并在各自的网格上评估 $\partial^2 u/\partial x^2$ 和 $\partial^2 u/\partial t^2$ 等微分运算。我们已经在式 (4.4) 中看到了空间的情况，如果我们对时间做同样的处理，我们有

### 6.2 波的传播

$$\frac{\partial^2 u(x, t)}{\partial x^2} = \frac{u(x - \Delta x, t) - 2u(x, t) + u(x + \Delta x, t)}{(\Delta x)^2}, \quad (6.19\text{a})$$
$$\frac{\partial^2 u(x, t)}{\partial t^2} = \frac{u(x, t - \Delta t) - 2u(x, t) + u(x, t + \Delta t)}{(\Delta t)^2}. \quad (6.19\text{b})$$

你可能注意到，有限差分法的离散化过程本质上是推导公式 (6.18) 的逆过程。

为了简化符号，我们按照图 6.4 的方式，用索引 $n$ 标记空间网格，$x_n = n\Delta x$；用 $m$（不是质量）标记时间网格，$t_m = m\Delta t$，其中 $n, m = 0, 1, 2, \dots$。令 $u_n^m \equiv u(x_n, t_m)$ 表示在点 $x_n$ 和时间 $t_m$ 的位移。利用这些符号以及公式 (6.19a) 和 (6.19b)，在 $x = x_n$ 和 $t = t_m$ 处的波动方程 (6.18) 在有限差分法中变为

$$\frac{u_{n-1}^m - 2u_n^m + u_{n+1}^m}{(\Delta x)^2} = \frac{1}{v^2} \frac{u_n^{m-1} - 2u_n^m + u_n^{m+1}}{(\Delta t)^2}. \quad (6.20)$$

我们已将波动方程简化为有限差分法中的差分方程。

让我们重新整理公式 (6.20)，使时间索引 $m$ 从左到右递减，

$$u_n^{m+1} = 2(1 - \beta^2)u_n^m + \beta^2(u_{n-1}^m + u_{n+1}^m) - u_n^{m-1}, \quad \beta = \frac{v}{\Delta x / \Delta t}. \quad (6.21)$$

这是一个三项递推公式。它的解释很直接：下一时刻 $t_{m+1}$ 的位移（在所有空间网格上）可以从当前时刻 $t_m$ 和前一时刻 $t_{m-1}$ 的位移得到。这正是我们熟悉的时步推进方法，但它发生在所有空间网格上。

为了启动这个过程，我们需要两个时间步的种子值：所有空间网格 $x_n$ 在 $t_0$ 时刻的 $u_n^0$ 和在 $t_1$ 时刻的 $u_n^1$。因为波动方程在时间上是二阶的，我们需要两个初始条件来唯一确定解。

最后，我们得到了构建像程序 A.4.3 这样的有限差分法代码来模拟弦上波所需的重要部分。执行它，我们应该能看到一个充满活力的波像蝴蝶一样翻飞。图 6.5 显示了在几个等时间间隔下的波的快照。

波被设置在单位长度的弦上。弦的一部分影响其邻居，同时也被邻居影响，就像前面提到的原子抖动运动一样。结果是对波运动的真实描绘。

#### 边界和初始条件

弦上的每个点都在振荡，除了端点。这引出了边界条件的问题：在弦的端点该怎么做？我们可以从公式 (6.21) 看到问题：当 $n = 0$ 在左端点时，需要 $u_{-1}^m$ 但未定义，右端点同样如此。

事实上，边界条件的选择有自由度。最简单的是固定端点，即 $u_0^m = u_N^m = 0$（或其他非零值，甚至是时间相关的值，如受驱振子），我们不需要更新端点。这是我们在程序 A.4.3 中做出的默认选择。其他常见的选择包括自由端和周期性边界条件（练习 6.7）。

确定了边界条件后，初始条件应一致地选择。在程序 A.4.3 中，我们选择 $t_0$ 时刻的初始条件为 $u^0 = \sin^2(\pi x)$，这与固定端边界条件一致，因为它在单位长度弦的端点处为零，即 $u(0, 0) = u(1, 0) = 0$。任何其他满足此条件的初始条件都是可接受的。对于紧接着的下一步 $t_1$，我们选择 $u^1 = c u^0$。缩放因子 $c$ 应接近 1，因为我们假设时间步长很小，对于真实的波，变化也应该很小。当然，其他与边界条件一致的选择也是允许的。然而，这可能导致不真实甚至非物理的波。

主要计算在以下模块中完成，该模块将解推进到下一个时间步。

```
In [8]: def waves(u0, u1):
    u2 = 2*(1-b)*u1 - u0    # unshifted terms
    for i in range(1, len(u0)-1):
        u2[i] += b*( u1[i-1] + u1[i+1] )    # left, right
    return u2
```

很自然地，将给定时间的波存储在长度等于空间网格数的数组中。在输入时，该模块假设有两个数组 u0 和 u1，分别保存时间 $t_{m-1}$ 和 $t_m$ 的波。然后它根据公式 (6.21) 计算时间 $t_{m+1}$ 的波 u2：首先通过向量数组操作包含空间网格 $x_n$（但在不同时间）的项，然后遍历内部空间网格，添加其左右邻居的贡献。端点网格 $x_0$ 和 $x_{N-1}$ 保持不变，并根据我们选择的边界条件保持为零。

程序 A.4.3 利用 Matplotlib 的动画功能进行波的可视化，该功能自动调用用户提供的函数（在我们的例子中是 `updatefig()`）来更新要显示的图形数据。它调用 `waves()` 来获取 u2，然后通过 u0, u1 = u1, u2 交换数组，为下一次迭代准备种子，最后通过 `set_data()` 方法更新绘图数据。

程序 A.4.3 的主体设置适当的参数、空间网格、初始化种子和绘图区域，并将控制权交给连续运行的 matplotlib 动画模块。

#### 稳定性和优化

与迄今为止使用的时间步进方法不同，我们到目前为止还没有在程序 A.4.3 中指定步长 $\Delta t$，程序在没有它的情况下运行良好。实际上，步长被编织在公式 (6.21) 中的单个无量纲参数 $\beta$ 中。这个参数对有限差分法的稳定性非常重要。

原因是公式 (6.21) 是一个三项递推公式。众所周知，递推在数值上要么是稳定的，要么是不稳定的。如果稳定，递推关系是强大且高效的，因为误差在每次迭代中都会减小，不会引起问题。然而，如果不稳定，递推关系在数值上无法使用，因为一个小误差（如不可避免的舍入误差）会指数增长，通常在几步内就会破坏真实解。

为了检查递推关系的稳定性，通常进行冯·诺依曼稳定性分析，这超出了我们的范围（见 Wang (2016)）。我们陈述结果：如果 $\beta \le 1$，公式 (6.21) 是稳定的。此外，当 $\beta = 1$ 时，解最精确，这正是程序 A.4.3 中使用的精确值。⁴

保持 $\beta \le 1$ 等效于隐式地设置一个足够小的 $\Delta t$，以使有限差分法保持稳定。无需显式设置它。

如前所述，模块 `waves()` 负责将解向前推进一步。它被重复调用。它有一个显式循环遍历内部空间网格。如前所述（第 3.3.2 节），Python 中的显式循环很慢，会显著降低速度。如果速度很重要，我们通常可以用 Numpy 的隐式循环（第 3.3.2 节）替换显式循环，或以其他方式进行优化。缺点是前者虽然高效，但有时会使代码更难理解，而后者并不总是能带来显著的速度提升。

尽管如此，拥有一个可能较慢但能工作的程序，总比拥有一个可能无法工作的快速程序要好。在程序 A.4.3 中，我们选择了后者，并使用了 Numba 优化（第 3.6 节）。我们只需用 `@jit` 命令装饰该模块。速度测试（练习 6.6）表明，Numpy 的隐式循环和 Numba 优化都比显式循环快约 12 倍。考虑到易用性，Numba 优化在这里是明确的选择。

⁴ 这与更广泛的现象（包括不确定性原理，见第 7.2 节）有一个有趣的联系。

### 6.2.3 基本模式

就像少体振荡（第 6.1.1 节）中有特征频率（简正模）一样，我们期望弦上的波也存在类似的基本频率（谐波）。

为了找到它们，让我们求助于求解偏微分方程最有用的方法：分离变量法。我们提出一个试探解，由空间和时间变量的乘积组成，

$u(x, t) = X(x)Y(t)$。 (6.22)

如果我们能将波动方程 (6.18) 简化为独立的方程，每个方程只涉及一个变量 $x$ 或 $t$，那么该方法就是成功的。

为此，我们将试探解代入公式 (6.18) 并重新整理，使得 $x$ 和 $t$ 分别单独出现在等式两边，

$\frac{1}{X} \frac{d^2 X}{dx^2} = \frac{1}{v^2} \frac{1}{Y} \frac{d^2 Y}{dt^2}$。 (6.23)

因为 $x$ 和 $t$ 可以独立变化，公式 (6.23) 成立当且仅当对于所有 $x$ 和 $t$，每一侧都是一个常数，即，

$\frac{1}{X} \frac{d^2 X}{dx^2} = -k^2 = \frac{1}{v^2} \frac{1}{Y} \frac{d^2 Y}{dt^2}$，或 $\frac{d^2 X}{dx^2} = -k^2 X$，$\frac{d^2 Y}{dt^2} = -k^2 v^2 Y$， (6.24)

其中我们为了方便将分离常数设为 $-k^2$。现在我们只需要处理两个常微分方程。

尽管我们从之前的讨论（公式 (5.16)）知道公式 (6.24) 的解析解是正弦形式的，但我们希望在这里对其进行数值研究。将空间网格上的二阶导数表示为有限差分法的形式（如前面的公式 (6.20)），并令 $X_n \equiv X(x_n)$，我们有

$\frac{X_{n-1} - 2X_n + X_{n+1}}{(\Delta x)^2} = -k^2 X_n$，$n = 0, 1, 2, \dots, N-1$。 (6.25)

这是 $N$ 个线性方程。

现在使用固定端边界条件 $X_0 = X_{N-1} = 0$，我们将公式 (6.25) 隐含的剩余 $N-2$ 个内部方程表示为矩阵形式（练习 6.5），

### 6.2 基本模式

$$\mathbf{AX} = k^2\mathbf{X}, \quad \mathbf{A} = \frac{1}{(\Delta x)^2} \begin{bmatrix} 2 & -1 & & & \\ -1 & 2 & -1 & & \\ & \ddots & \ddots & \ddots & \\ & & -1 & 2 & -1 \\ & & & -1 & 2 \end{bmatrix}, \quad \mathbf{X} = \begin{bmatrix} X_1 \\ X_2 \\ \vdots \\ X_{N-1} \\ X_{N-2} \end{bmatrix} \quad (6.26)$$

这与之前看到的特征方程（式 (6.5)）类似。系统矩阵 $\mathbf{A}$ 是一个 $(N-2, N-2)$ 的方阵，且是三对角矩阵，非零元素仅出现在主对角线及其紧邻的上下两条对角线上。

我们期望式 (6.26) 能像式 (6.5) 一样给出特征值和特征向量。由于即使对于中等规模的 $N$，符号计算也不切实际，我们旨在用数值方法求解，而这使用 Scipy 库（参见第 3.5 节）同样简单。具体实现见程序 A.4.4。

主要任务是准备系统矩阵 $\mathbf{A}$：

```
In [9]:
A = np.diag([2.]*(N-2))                    # 对角线
A += np.diag([-1.]*(N-3),1) + np.diag([-1.]*(N-3),-1)  # 副对角线
A = A/(x[1]-x[0])**2                       # delta x = x_1 - x_0
lamb, X = eigh(A)                          # 求解特征值和特征向量
```

借助 Numpy 的 `diag(values, offset)` 函数（第 3.3.2 节），这项任务变得简单，该函数用 `values`（数组）填充一条对角线。`offset` 参数（默认为 0）表示距离主对角线的偏移量，因此 $\pm 1$ 正是三对角矩阵 $\mathbf{A}$ 所需的。一旦构建好 $\mathbf{A}$，就可以通过 Scipy 的 `eigh()` 模块获得特征值和特征向量（基本模式）。

图 6.6 展示了由程序 A.4.4 得到的前四个基本模式。它们是驻波，因为节点始终保持为零。每个模式看起来像正弦波的一部分，并且在边界处都为零。

![](img/f1671fe7c516baaaeeac46d2008a280d_142_0.png)

考虑一个相位，正弦波可以写成

$$X = a \sin(kx + \phi).$$

图 6.6 表明 $X(0) = X(1) = 0$，即

$$\sin(\phi) = \sin(k + \phi) = 0.$$

式 (6.28) 的第一项要求 $\phi = 0$，这将第二项简化为 $\sin(k) = 0$。因此我们必须有 $k = m\pi$，且 $m = 1, 2, \dots$，也就是说，只允许某些离散的 $k_m$ 值。反过来，波长是 $x$ 方向上的周期，满足 $k_m \lambda_m = 2\pi$，所以

$$\lambda_m = \frac{2}{m}, \quad m = 1, 2, 3 \dots \quad (\text{单位长度弦上的波长})$$

这些就是基本波长。式 (6.29) 和图 6.6 都表明，只有半波的整数倍才能容纳（另见第 7.3.1 节）。基本频率也是离散的，并与波长相关：$f_m = v/\lambda_m = mv/2$。顺便提一下，量 $k_m = 2\pi/\lambda_m$ 也称为波矢，与波长成反比。

计算出的 $k$ 值等于程序 A.4.4 中特征值的平方根。最低的四个是 $k/\pi = [0.99995888, 1.99967103, 2.99888979, 3.99736862]$。当 $N = 101$ 个网格点时，这些数值在误差小于 0.01% 的范围内精确到各自的精确整数值。随着 $N$ 的增大，精度会提高。

最后，我们关于基本模式指出两点。首先，基本模式是波的基本构建模块。任何波，如之前所示的（图 6.5），都可以写成这些模式的叠加。其次，基本模式由于边界条件而是离散的。我们稍后在量子力学问题中看到的离散特征值（允许的能量），正是由于相同的要求。

## 6.3 练习

**6.1. 初始条件。** 给定两个粒子的初始位置和速度，推导式 (6.11) 中所示的常数。考虑建立方程并使用 Sympy（第 3.3 节）求解。

**6.2. 双体振子。** 双体振动可以分解为基本模式（式 (6.8) 和 (6.9)）。以下活动说明了这一过程。

- (a) 根据图 6.2 给出的初始条件确定式 (6.11) 中的常数。现在我们有了基本模式（式 (6.8) 和 (6.9)）以及位移 $u_1(t)$ 和 $u_2(t)$（分别是式 (6.10) 的第一行和第二行）。例如，$u_1(t) = u_{cm} + v_{cm}t - \frac{m_2}{m_1} A \sin(\omega_2 t + \phi)$。
- (b) 接下来，使用程序 A.4.2 用相同的初始条件进行模拟，并绘制位移图，其中我们设置 $k_2 = 0$，因为我们需要一个双体振子。同时绘制 6.2a 部分得到的基本模式。你应该得到一个类似于图 6.2 的图形。这两个结果有多接近？
- (c) 重复 6.2b 部分，但针对速度进行。讨论与位移结果相比的异同。

**6.3. 耦合三体振子。**

- (a) 写出三体耦合振子（图 6.1 (b)）的运动方程，类似于式 (6.2a) 和 (6.2b)。建立系统矩阵 $\mathbf{A}$，并使用 Sympy 符号求解特征值，得到式 (6.12)。你需要使用约化质量 $\mu_{ij}$ 进一步手动简化结果，因为 Sympy 在没有我们帮助的情况下无法识别这些。
- (b) 从上述一般表达式，验证式 (6.13a) 到 (6.13e) 的特殊情况。对于特殊情况式 (6.13e)，求出特征向量（式 (6.14)），并草绘出正则模式 $\mathbf{u}_2$ 和 $\mathbf{u}_3$ 所代表的运动。

**6.4. 李萨如图形。**

绘制对应于图 6.3（右）初始条件的位移 $u_1$ 对 $u_3$ 的图。使用程序 A.4.2 作为模板，并增加循环的结束时间以便绘制多次扫描。路径是闭合的吗？评论原因。
接下来，选择不同的初始条件并重复。最后，找到一个质量比 $m_1/m_3$，使得你预期看到可公度频率，并生成新的李萨如图形。路径是闭合的吗？

**6.5. 基本模式。**

- (a) 验证式 (6.26) 中的系统矩阵 $\mathbf{A}$。明确写出式 (6.25) 的第二行、第三行和倒数第二行（分别为 $n = 1, 2, N - 2$）以观察其规律。
- (b) 将基本模式 $X_m$（式 (6.27)，其中 $\lambda_m$ 来自式 (6.29)）与程序 A.4.4 得到的数值结果叠加在同一张图上。在峰值处对它们进行归一化。评论匹配情况。
- (c) 基本模式的一个重要性质是它们彼此“正交”，即重叠积分 $\int_0^1 X_i X_j \, dx = \delta_{ij}$，其中 $\delta_{i=j} = 1$ 且 $\delta_{i \neq j} = 0$，也称为克罗内克 delta 函数。
计算图 6.6 所示最低模式的重叠积分。使用辛普森法则（第 4.2 节），因为程序 A.4.4 的特征向量位于规则网格上。评论结果。注意，对于 $i = j$，积分不一定为 1，因为特征向量未归一化。

**6.6. 速度优化。**

在较大的计算中，速度可能是一个问题。例如，在波传播模拟（程序 A.4.3）中，较大的网格尺寸或较长的传播时间可能导致速度缓慢。让我们检查代码执行时间并进行优化。

- (a) 通过保留或注释掉 `@jit` 装饰器，分别计时程序 A.4.3 中主模块 `waves` 在有和没有 Numba 优化时的执行时间。执行波更新函数 `waves` 一个较大的次数（例如 $10^5$ 次）以获得准确的计时（参见第 3.6 节和程序 A.1.8）。计算加速比。
- (b) 用 Numpy 数组的隐式循环（第 3.3.2 节）替换 `waves` 中的显式循环。注意，左右网格点（式 (6.21) 中的中间项）可以通过索引切片获得。再次计时代码并计算加速比。与上述结果进行比较。

**6.7. 波传播。**

我们在此更深入地探讨波传播的几个方面，包括驻波和行波、边界条件以及波中的能量。本练习的模板代码是程序 A.4.3。

- (a) 驻波具有固定的节点，位移在所有时间都保持为零。要生成驻波，将初始条件更改为 $u(0) = \sin(2\pi x)$ 和 $u(\Delta t) = cu(0)$（$c$ 应接近 1，例如 0.98）。运行模拟并描述结果。
如果我们想要一个有两个节点（不包括端点）的驻波，你如何设置初始条件？写下你的假设。运行代码并测试假设。
- (b) 接下来，生成一个行进的正弦波。行进波是指波形（波的形状）沿传播方向移动并保持相同（或几乎相同）的形状（平移运动）。根据你之前制作驻波的理解，描述你将如何改变 $u(\Delta t)$ 以制作行进波。再次写下你的计划。实施计划并进行测试。生成几个波的快照。
你的计划成功了吗？如果是，请解释你的推理。如果不是，请修改你的计划并再次尝试。
- (c) 除了固定的端点，还有其他常见的选择，如自由端和周期性边界条件（PBC）。后者更容易实现，所以让我们研究一下。在周期性边界条件中，我们假设弦是无限长的，而我们只观察其中一段。这意味着在我们所观察的这段弦的左右两侧，都存在完全相同的网格副本。如果我们位于左端点 $u_0$，那么紧邻其左侧的点 $u_{-1}$ 将等同于右端点 $u_N$。反之，如果我们位于右端点，那么紧邻其右侧的点 $u_{N+1}$ 将等于左端点 $u_0$。综合起来，对于周期性边界条件，我们有：

$$u_{-1} = u_N, \quad u_{N+1} = u_0. \tag{6.30}$$

修改程序 A.4.3 以使用周期性边界条件。描述波的行为差异。

*(d) 波携带能量。能量包括每个点因振动而产生的动能，以及因弦（弹簧）弹性而产生的势能。动能可以直接计算如下。考虑网格点 $n$ 处一个宽度为 $\Delta x$、位移速度为 $v_n$ 的小段。总动能是所有小段动能之和，$K = \sum_n \frac{1}{2} \rho \Delta x v_n^2$，其中 $\rho$ 是弦的质量密度。时间 $t_m$ 时的速度 $v_n$ 可以使用位移变化和中点近似公式 (4.3) 计算为 $v_n = (u_n^{m+1} - u_n^{m-1})/2\Delta t$（见公式 (6.20)）。也可以使用两点公式 (4.1)，至少在最初只有两个时间点时可以使用。将 $v_n$ 代入 $K$，证明最终结果为：

$$K = C \sum_n \left(u_n^{m+1} - u_n^{m-1}\right)^2, \quad C = \frac{1}{2} \frac{\rho^3}{\beta^2 \Delta x}, \tag{6.31}$$

其中 $\beta$ 由公式 (6.21) 给出。验证 $K$ 具有能量的量纲。注意 $\Delta t$ 已包含在 $\beta$ 中。

*(e) 现在计算并绘制动能公式 (6.31) 的图像。如果我们只关心动能如何变化，或者等价地，只关心比值 $\kappa = K/C$，那么我们无需关注常数 $C$。通过修改程序 A.4.3 来计算 $\kappa$。首先，编写一个函数，根据 $t_{m-1}$ 和 $t_{m+1}$ 时的位移计算动能。其次，引入一个循环来传播波，并记录一段时间内的动能。最后，在循环结束后，将结果作为时间（迭代次数 $m$）的函数绘制出来。你可以移除或注释掉主函数中的动画部分以加快速度。以下是伪代码。

```
### t 时刻的动能
def KE(u0, u2):    # u0, u2 = t-dt 和 t+dt 时刻的位移
    for every grid point n:
        cumulate sum (u2[n+1]-u0[n-1])**2
    return sum

while t < tend:    # 或使用时间索引 m
    update u2 from u0 and u1
    call KE
    append t and KE
    increment t
    reseed u0, u1

comment out animation
plot KE list vs t list
```

讨论结果和特征。注意曲线中的小振荡。它们是真实的还是数值伪影？你如何检查？
平均而言，势能等于动能，因此后者让我们对波中的总能量有所了解。

## 参考文献

J. W. Cooley and J. W. Tukey. An algorithm for the machine calculation of complex Fourier series. *Math. Comp.*, **19**: 297–301, 1965.
G. R. Fowles and G. L. Cassidy. *Analytical mechanics*. (Thomson Brooks/Cole, Belmont, CA), 7th edition, 2004.
J. Wang. *Computational modeling and visualization of physical systems with Python*. (Wiley, New York), 2016.

# 现代物理学与量子力学

在十九世纪末和二十世纪初，物理学正处于剧烈变革的边缘。在此之前，人们普遍认为物理学已经成熟、完备且体系稳固，像力学、电磁学和热力学这样我们现在称之为经典物理学的广泛学科，已经涵盖了理解自然所需的所有重要思想。仿佛剩下的工作只是完善物理学的一些细节。

随后，人们发现了一些与经典物理学不相容且无法轻易解释的奇怪现象，物理学完备的观念被打破。人们提出了各种零散的想法，就像拼图一样，试图解决经典物理学的各种缺陷，包括尝试解释光速恒定、紫外灾难、原子离散光谱等等。但这些零散的理论没有一个能对新发现给出连贯、完整或令人满意的解释。更重要的是，它们无法做出新的、可检验的预测。从这些混乱中诞生了两个主要理论：相对论和量子力学，我们现在称之为现代物理学。现代物理学彻底改变了我们对时空和微观层面物理定律的理解。接下来我们将讨论现代物理学中一些选定主题的模拟。

## 7.1 空间与时间的相对性

在物理学中，常常存在某些我们视为理所当然、不言自明且正确的隐含假设。经典物理学中的空间和时间概念就是一个典型的例子。牛顿物理学假设空间和时间在不同参考系和观察者之间是绝对的。¹ 这个假设看起来自然且极其合理，更重要的是，它在牛顿物理学的框架内运作良好。然而，二十世纪末越来越多的实验证据使人们认识到，空间和时间是相对的。

### 7.1.1 爱因斯坦的公设

对光速的思考是相对论理论的核心。作为一种波，光的传播由麦克斯韦电磁波方程描述，类似于弦上的波动方程 (6.18)，只是位移 $u$ 被电场矢量 $\mathbf{E}$ 替代，即 $\partial^2\mathbf{E}/\partial x^2 = c^{-2}\partial^2\mathbf{E}/\partial t^2$，其中 $c$ 是光速（类似于公式 (6.18) 中的 $v$）。与依赖于张力和密度的机械波速不同，$c$ 等于 $c = 1/\sqrt{\mu_0\epsilon_0}$，其中 $\mu_0$ 和 $\epsilon_0$ 分别是真空的磁导率和介电常数。这意味着对于自由空间中的每个观察者，$c$ 都是相同的。

让我们通过一个思想实验来考虑其含义，实验中有两位观察者：站在静止平台上的斯泰西（Stacy）和坐在以速度 $v$ 沿正 $x$ 方向行驶的火车上的莫（Moe）。假设在莫经过斯泰西的那一刻，斯泰西以速度 $u$ 沿火车运动方向投出一个快速球。球在时间间隔 $\Delta t$ 后击中距离斯泰西 $d$ 处的柱子，因此 $d = u\Delta t$。从火车上莫的角度看，他看到球运动的距离更短，因为火车已经移动了距离 $v\Delta t$，所以 $d' = d - v\Delta t$。然后莫计算球相对于他的速度为 $u' = d'/\Delta t = u - v$，这与牛顿力学的预期完全一致。²

现在，如果不是球，而是斯泰西发射一束激光呢？情况似乎类似：斯泰西会看到光速为 $c$，而莫会看到 $c' = c - v$（另见练习 7.2）。但这里有个问题：光速对不同的观察者来说会不同，这与光速对每个人都相同的结论相矛盾。为了解释这个明显的矛盾，*以太*假说获得了相当大的支持。它假设存在一种称为以太的特殊介质。在以太静止的参考系中，光速将是 $c$。在任何其他参考系中，都会存在以太风，使光速减慢。人们进行了精心设计的实验，以著名的迈克尔逊-莫雷实验装置为例，来寻找以太。所有实验都得到了零结果，从未发现以太。

我们之所以遇到这个明显矛盾，一个原因是我们隐含地假设时间间隔 $\Delta t$ 在两个参考系中是相同的。爱因斯坦的相对论公设从根本上改变了经典物理学的时空概念。简单来说，

¹ 有人可能会半开玩笑地（但只是稍微）提出，应该有一条额外的牛顿第零定律，明确指出空间和时间是绝对的，粒子的位置和速度是同时明确定义的，因此轨迹的概念是有效的。
² 这种关系也被称为伽利略变换。

- 所有初始参考系（非加速）中的观察者彼此等效。
- 光速在所有惯性参考系中恒定不变。

第一假设指出，没有任何观察者可以声称自己是特殊的，而第二假设则陈述了一个实验事实。每个陈述本身都极其合理，但它们共同导致了深刻的结果。接下来我们将模拟其中一个结果。

### 7.1.2 时间膨胀与长度收缩

基于爱因斯坦的假设，我们现在讨论并随后模拟一个与之前描述的略有不同的思想实验。现在，莫伊在火车地板上固定了一个激光器，指向天花板上方高度为 $h$ 的位置。他还在天花板上安装了一个朝下的镜子，正对着激光器上方。

当莫伊经过斯泰西的那一刻，他打开了垂直向上射向天花板的激光器。激光到达镜子后被反射回下方，最终返回地板。对莫伊来说，激光往返的时间为 $\Delta t' = 2h/c$。

让我们从站台上斯泰西的视角考虑相同的事件。由于火车在移动，斯泰西首先会看到激光路径在上升阶段斜向上移动，然后在下降阶段斜向下移动。该过程在程序 A.5.1 中进行了动画演示，结果如图 7.1 所示。

在站台上经过的时间 $\Delta t$ 内，火车将移动距离 $v\Delta t$。激光的总路径长度为 $d = 2\sqrt{h^2 + (v\Delta t/2)^2}$。由于光速也是 $c$

![](img/f1671fe7c516baaaeeac46d2008a280d_150_0.png)

**图 7.1** 在静止站台上观察到的思想实验中的光束路径（见正文）。在站台上和在不同速度的火车上测量的时间间隔分别显示在顶部和底部，单位为 $h/c$，其中 $h$ 是火车车厢的高度。底部方框的长度定性地表示了在斯泰西的参考系（站台）中观察者看到的火车车厢长度，她将得出她的时间间隔为 $\Delta t = d/c = 2\sqrt{h^2/c^2 + (v\Delta t/2c)^2}$。

斯泰西和莫伊测量了事件之间不同的时间间隔。它们的关系为

$$\Delta t = \frac{\Delta t'}{\sqrt{1 - \beta^2}}, \quad \beta = \frac{v}{c}. \qquad (7.1)$$

当他们比较记录的时间时，他们会很容易地同意时间确实不同，并且每个人都应用了相同的物理定律，即相同的时间定义进行了测量。他们得出结论，这种差异是由于时间在参考系之间是相对的而非绝对的。

公式 (7.1) 要求 $v \le c$ 才能使两个时间都是实数，因此 $c$ 是宇宙的速度极限。由于公式 (7.1) 中的分母小于 1，因此 $\Delta t > \Delta t'$，即移动的时钟（莫伊的）比静止的时钟（斯泰西的）运行得慢。这被称为*时间膨胀*。

我们可以用程序 A.5.1 来模拟光路和时间膨胀效应。时间以 $h/c$ 为单位测量，因此在莫伊的参考系中往返时间始终为 $\Delta t' = 2$。随着 $\beta$ 的增加，在斯泰西的参考系中，路径长度和时间膨胀都会增加。然而，通过滑块改变 $\beta$，只有当 $\beta \gtrsim 0.1$ 或 $v \gtrsim 3 \times 10^7$ m/s（$\beta \sim 0.15$ 会产生 1% 的差异）时，时间膨胀才变得明显。这是一个非常大的速度，在经典物理学中很少遇到，大约是空气中声速的 100,000 倍。在日常生活中，牛顿力学非常有效，可以被视为相对论力学的零阶近似，相对论效应并不显著。然而，在高速情况下，例如在速度可以接近 $c$ 的基本粒子运动中，它们就变得重要了。

如果运动和时间是相对的，莫伊难道不能声称斯泰西的测量也存在时间膨胀吗？为避免混淆，这种情况并不对称。从莫伊的角度来看，事件（激光脉冲的出发和到达）发生在相同的 $x'$ 位置（原点）。在斯泰西的参考系中，它们发生在不同的位置，$x = 0$ 和 $v\Delta t$。发生在同一位置的时间间隔被称为*固有时*。只有莫伊可以声称测量了固有时。其他观察者将测量到膨胀的时间（见练习 7.1）。

让我们看看空间的相对性。如果斯泰西在激光脉冲开始和结束之间在站台上溅上油漆标记，距离将是前面提到的 $L = v\Delta t$。莫伊会看到站台向相反方向移动距离 $L' = v\Delta t'$。使用公式 (7.1)，两个距离的关系为

$$L' = \sqrt{1 - \beta^2} L. \qquad (7.2)$$

莫伊发现长度变短了，这种效应称为*长度收缩*。注意，斯泰西对 $L$ 的测量是在站台静止的情况下进行的。静止物体的长度称为*固有长度*。像莫伊这样的其他观察者将测量到收缩的长度，即运动的物体更短（见练习 7.2）。

现在从斯泰西的角度来看。火车车厢的长度（固有长度）对她来说会显得收缩了。图 7.1 显示了随着火车速度增加，收缩量也增加。

## 7.2 衍射与双缝干涉

干涉是波动现象的标志，可以在日常生活中观察到。例如，我们在肥皂泡或油水面上看到的彩色条纹，是由于从薄层顶部和底部反射的光之间的干涉造成的，而不均匀的层厚度导致不同颜色在不同位置发生相长干涉。

要发生干涉，需要两个或多个相干光源。经典的杨氏双缝装置有两个相距 $d$ 的狭缝，将入射波分成两个这样的相干发射体，然后它们发生相长或相消干涉，在狭缝后面的屏幕上形成亮暗图案。双缝干涉在理解现代物理学中粒子的波动性方面尤为重要。

当入射波前到达狭缝时，每个单缝就像一个次级光源系统，发射出射球面波（图 7.2）。在概念上，想象将狭缝沿宽度分成 $N$ 个次级源是有帮助的。然后我们可以将第 $j$ 个源的球面波建模为

$$\psi_j = \frac{e^{ikr_j}}{r_j}, \quad r_j = (r^2 + x_j^2 - 2rx_j \sin \theta)^{\frac{1}{2}}, \quad k = \frac{2\pi}{\lambda}. \qquad (7.3)$$

在公式 (7.3) 中，$x_j$ 是第 $j$ 个次级源相对于原点（或单缝情况下的中心）的（水平）位置，$x$ 是屏幕上的位置（图 7.2）。波矢 $k$ 与波长 $\lambda$ 成反比，如常（第 6.2.3 节）。

球面波的优点是它们保持通量。虽然平面波（没有 $1/r_j$）在分析上更简单，但球面波在数值计算上同样容易。

![](img/f1671fe7c516baaaeeac46d2008a280d_152_0.png)

我们注意到，由于单缝宽度通常远小于屏幕距离 $w \ll h$，两种波产生相似的结果。

为了找到干涉图案，我们将每个狭缝的所有次级波相加，例如，来自狭缝 1 的 $\Psi_1 = \sum_j \psi_j$，类似地来自狭缝 2 的 $\Psi_2$（考虑间距 $d$）。总的双缝干涉图案 $I$（强度）由下式给出

$$I = |\Psi|^2 = |\Psi_1 + \Psi_2|^2. \tag{7.4}$$

根据公式 (7.4) 计算干涉图案的程序只是将所有球面波公式 (7.3) 相加，编写起来很直接。我们的实现在程序 A.5.2 中给出。除了执行求和这个相对简单的任务外，程序的大部分内容涉及使用 Matplotlib 小部件（如滑块）来更改参数和动画化干涉图案。代表性结果如图 7.3 所示。

我们看到关于屏幕中心的对称图案，显示了来自完全相长干涉的峰值和来自完全相消干涉的谷值。到达屏幕上给定位置的波的路径差引起的相位差是造成这些图案的原因。当相位差为零或 $2\pi$ 的整数倍时，波同相并发生相长干涉（亮斑）。相反，当相位差为 $\pi$ 的奇数倍时，波反相并发生相消干涉（暗斑）。中心峰值两侧的第一个暗斑出现在 $\sin \theta_1 = \lambda / w$ 处。使用图 7.3 中的参数，这对应于屏幕上 $x \sim \pm 0.06\text{m}$ 的位置（练习 7.3）。

图 7.3 还显示干涉峰值受到单缝衍射包络的调制。我们可以通过将狭缝间距滑块拖动到零来观察后者。现在我们实际上得到了一个单缝，产生与双缝干涉轮廓匹配的宽衍射包络。当间距有限时，狭缝充当两个次级源。当来自这些源的波到达屏幕并随后干涉时，单缝强度分布的包络仍然存在。此外，随着狭缝间距的增加，路径差随角度 $\theta$ 增加（图 7.2），峰值数量增加并且也出现得更密集（见练习 7.4）。

**图 7.3** 双缝干涉图案（实线）。虚线显示了当狭缝间距为零时的图案（衍射）。使用以下参数：波长 $\lambda = 600\text{ nm}$，狭缝宽度 $w = 10\text{ \mu m}$，狭缝间距 $d = 50\text{ \mu m}$

![](img/f1671fe7c516baaaeeac46d2008a280d_153_0.png)

双缝干涉是一种被充分理解的波现象，因此当观察到电子等基本粒子产生类似的干涉图样时，就成了一个相当令人费解的问题。不可避免的结论是，这些粒子表现得像波。但在经典观念中，我们通常将质量、动量和能量等属性与粒子联系起来，而不是像波长这样的波动特性。

另一方面，光电效应表明，光波也表现得像粒子，或者说光子，其能量为 $E = hf$，其中 $h$ 是普朗克常数，$f$ 是频率。因此，通过光子来关联粒子性和波动性是很有启发性的。爱因斯坦的能量-动量关系式为 $E = \sqrt{m^2c^4 + p^2c^2}$。光子没有静止质量（$m = 0$），因为不存在静止的光子。于是得到 $E = pc = hf$，再结合 $f = c/\lambda$，对于光子，我们有：

$$\lambda = \frac{h}{p}$$ （德布罗意波长） (7.5)

事实证明，公式 (7.5) 对于具有非零质量的粒子同样有效。它被称为德布罗意波长，可以与任何粒子的波动特性相关联。有时我们使用“物质波”一词来描述表现出波动行为的粒子。

根据公式 (7.5)，通过选择粒子（例如电子）的波长，即赋予其适当的能量（从而具有适当的动量），可以产生与光完全类似的衍射和双缝干涉效应。由于可观测到的电子是完整的，而非分数的，干涉图样由电子的密度分布构成。对粒子衍射和干涉的考量引出了接下来讨论的几个重要结论。

### 不确定性原理

让我们假设用电子等粒子产生了如图 7.3（轮廓）所示的衍射图样。大部分分布集中在中央主峰内，因此衍射粒子的角度不确定性大致位于主峰两侧第一个极小值之间。

角度不确定性是粒子通过狭缝的直接结果。在入射到狭缝之前，粒子具有明确的动量（垂直方向，见图 7.2），但位置不确定。当我们把粒子限制在狭缝内时，我们就知道了其位置，不确定度为 $\Delta x = w$。然而，这样做之后，我们不再拥有明确的动量，因为衍射粒子现在在水平方向上的动量存在不确定度 $\Delta p_x = p \sin \theta$。位置和动量不确定度的乘积为（参见练习 7.5）：

$$\Delta x \Delta p_x \simeq 4\pi \hbar \geq \frac{\hbar}{2}, \quad \hbar = h/2\pi.$$ (7.6)

海森堡不确定性原理是量子力学的一个基本定理，它指出 $\Delta x \Delta p_x \geq h/2$。对于量子力学的初学者来说，它可能显得神秘莫测。衍射现象清晰地满足了不确定性原理，同时也向我们展示了它是如何产生的。就粒子表现得像波而言，任何试图测量其位置的尝试都会导致动量的不确定，反之亦然。测量需要某种探测粒子的方式，而这一行为会引起扰动，从而改变其状态。衍射就是一个说明性的例子。让我们看看双缝干涉中的测量问题。

### 测量问题

同样，让我们假设双缝干涉是由电子产生的。如果干涉图样是由单个粒子累积而成的，人们可能会想，每个电子是如何选择其最终位置的呢？电子是否以某种预定的方式相互关联？为了帮助回答这个问题，我们可以尝试一次只让一个电子通过狭缝。一件奇怪的事情发生了：干涉图样可能需要更长时间才能形成，但它仍然是相同的。这表明一个电子与自身发生干涉，也就是说，就好像一个电子可以同时出现在两个地方（两个狭缝）。

假设我们坚持要知道电子是从哪个狭缝穿过的。在不阻挡任何狭缝的情况下，我们可以在其中一个狭缝后面紧贴着放置一个探测器，这样如果探测到一个电子，我们就能知道它的来源。但更奇怪的事情发生了：这样的探测方案将完全看不到干涉图样。换句话说，测量电子从哪里来似乎极大地改变了电子的状态，以至于完全破坏了干涉。测量行为引发了所谓的波函数坍缩。在测量之前，电子波是来自两个狭缝的相干叠加（叠加态，公式 (7.4)）。测量之后，它就不再是叠加态了。这种测量相当于将波幅的相干叠加公式 (7.4) 转换为没有相位信息的强度的非相干叠加 $|\Psi_1|^2 + |\Psi_2|^2$，因此自然不会期望发生干涉。实际上，为了进行预测，没有必要知道电子从哪里来，因此这个问题似乎提得不恰当。然而，这个所谓的量子测量问题至今仍未得到令人满意的解释。这是量子力学在数学上严谨但在概念上依然神秘的主要原因。关于测量的更多讨论将在后面（第 7.4 节）进行。

## 7.3 可视化量子化状态

前面的讨论仅仅触及了量子力学概念复杂性的皮毛，这是一个迷人的学科，尽管已有一个多世纪的历史，但仍笼罩着一层神秘的面纱。在量子力学初学者面临的众多令人困惑的方面中，只有离散的能量状态（而非连续的能量）是被允许的，这是最令人不安的概念之一。这似乎是一个外来的、有些武断的概念，人们必须接受它才能在量子力学中有所进展。部分原因无疑与掩盖了大局的数学细节有关，也与一些初学者不熟悉边界条件及其应用方式有关。

### 7.3.1 盒子中的量子粒子

这里我们采用一种可视化的方法来理解离散或量子化状态的概念。其思想是观察量子化能量如何从解的合理要求中图形化且自然地产生，这些要求与在经典力学中获得波（如弦上的波）的要求相同。

我们选择最简单的模型系统，称为“盒子中的粒子”。想象一个粒子被限制在两个相距 $a$ 的刚性壁之间。粒子可以在壁之间沿直线自由移动（无势能，$V(0 < x < a) = 0$），但它不能逃出硬壁之外（对于 $x < 0$ 或 $x > a$，$V = \infty$）。经典图像是一个在壁之间来回弹跳的粒子。

在量子力学中，粒子的状态由薛定谔方程（参见 Griffiths 和 Schroeter (2018)）支配：

$$\frac{d^2\psi(x)}{dx^2} = \frac{2m(V - E)}{\hbar^2}\psi(x) = -k^2\psi(x), \quad k = \sqrt{2mE}/\hbar, \quad (0 \le x \le a, \ V(x) = 0)$$

其中 $\psi(x)$ 是描述粒子状态的波函数，$E$ 是粒子的能量（正值），$m$ 是粒子的质量，$\hbar = h/2\pi$，其中 $h$ 是如公式 (7.5) 之前的普朗克常数。在公式 (7.7) 中，我们假设一个壁在原点，另一个在 $x = a$。

波函数 $\psi(x)$ 非常重要，因为系统的每个属性和可观测量都可以从中确定。矛盾的是，$\psi(x)$ 本身不能直接测量，只能测量 $|\psi(x)|^2$，即找到粒子的概率密度。这类似于前面在干涉中讨论的波的强度公式 (7.4)。一个合理且物理上可接受的波函数必须在整个空间连续。否则，我们会发现，根据探测器放置在空间中某点的左侧还是右侧，探测到粒子的概率会不同，这是一个非物理的结果。

我们可以验证 $\sin(kx)$ 和 $\cos(kx)$ 是势能 $V = 0$ 时公式 (7.7) 的解，它们的线性组合也是解：

$$\psi(x) = A\sin(kx) + B\cos(kx), \quad (0 \le x \le a)$$

其中 $A$ 和 $B$ 是常数。我们取 $\psi$ 为通解，它应该在整个空间连续。

由于粒子被限制在壁内，波函数在壁外必须恒为零，即对于 $x < 0$ 或 $x > a$，$\psi(x) = 0$。刚刚讨论的连续性要求意味着内部波函数应在壁处与外部波函数连续连接，

$$\psi(0) = \psi(a) = 0. \quad (\text{连续性}) \quad (7.9)$$

连续性条件也称为边界条件。

### 7.3.2 将波函数拟合到盒子中

我们知道解方程 (7.8) 满足薛定谔方程 (7.7)，但不一定满足连续性条件 (7.9)。为了说明这一点，我们在图 7.4a 中绘制了 $\psi(x)$，使用了一组任意常数 $A$、$B$ 和参数 $k$，其中我们将 $k$ 重写为 $k = n\pi/a$，原因稍后会变得清晰。波函数是连续且光滑的，但在 $x = 0$ 和 $a$ 处不为零，因此它不是满足方程 (7.9) 的可接受波函数。

我们可以选择通过数学方法确定常数和参数以满足连续性条件（见下文）。然而，我们选择直接使用程序 A.5.3 来完成，该程序允许我们通过滑块交互式调整参数，并直观地检查波函数的变化。结果如图 7.4 所示，展示了代表性参数集。

对于任意参数值，波函数不满足连续性条件，无论是在左端 $\psi(0) \neq 0$，还是右端 $\psi(a) \neq 0$。现在，如果我们改变 $A$ 而保持 $B$ 和 $n$ 固定，主要改变的是波函数的振幅，而不是端点值。因此 $A$ 起着比例因子的作用，但它对满足连续性条件无济于事。

接下来，让我们看看在保持其他参数不变的情况下改变 $B$ 的效果。我们看到左端点移动最多，随着 $B$ 的增加或减少而上升或下降。当 $B = 0$ 时，它导致 $\psi(0) = 0$，满足了连续性条件的一半。

最后，只剩下 $n$ 可以调整。保持 $B = 0$ 和 $A$ 固定，增加 $n$ 值会增加振荡次数，因为更多的波从右壁出现。然而，每当 $n$ 恰好是整数时，波函数在右壁处消失 $\psi(a) = 0$。这正是所需的连续性条件的另一半。我们看到了离散态的形成。

通过这些探索，我们发现只有当 $B = 0$ 且 $n = \text{整数}$ 时，才能实现满足连续性条件 (7.9) 的物理允许波函数。那么波函数的形式为

$$\psi(x) = A \sin(n\pi x/a), \quad n = 1, 2, 3 \dots \qquad (7.10)$$

从方程 (7.7) 中，我们得到能量为 $E_n = \hbar^2 \pi^2 n^2 / 2ma^2$，也是离散的。显然，连续性条件或边界条件同时导致了允许的波函数和允许的能量（练习 7.6）。允许的能量及其相关的波函数被称为本征值和本征函数（或本征向量）。它们共同构成本征态（参见第 6.1 节和第 6.2.3 节）。

那么 $A$ 呢？正如我们所看到的，它只控制波函数的振幅。它可以通过要求找到粒子的总概率为 1 来确定，即 $\int |\psi|^2 dx = 1$。常数 $A$ 被称为归一化常数。我们还从方程 (7.10) 中看到，如果 $n$ 是整数，则 $\psi(a) = A \sin(n\pi) = 0$。这就是为什么在这种情况下将 $k = n\pi/a$ 重写更方便。

我们注意到量子力学中的离散本征态是对波函数良好行为的合理要求的结果。事实上，离散性并不新鲜或奇怪。我们在练习 5.3 中看到过，为了完成投篮需要离散的角度。类似的要求导致了弦乐器中的离散频率或基频。那里的边界条件是弦的两端固定，只允许离散的基频。薛定谔方程毕竟是一个波动方程，因此预期能量是量子化的，这是自然的。接下来我们更一般地讨论量子态。

### 7.3.3 可视化量子态

在上一节中，我们看到为了将已知的一般解拟合到壁之间，只有某些离散能量才能满足盒子边界条件 (7.9)。该模型的简单性清楚地表明，除了波函数在域内连续之外，没有任何额外的假设，它是如何自然发生的。

像盒子中的粒子这样简单可解的模型很少且相距甚远。事实上，唯一其他可以用初等函数解析求解的模型是狄拉克δ势和简谐振子（SHO）。大多数现实问题没有闭式解，边界可以延伸到无穷远。即便如此，通过盒子边界条件展示的基本思想将帮助我们理解一般势中的离散量子态，尽管是通过计算。

离散能级存在于束缚态中，其中粒子的波函数局域在势 $V(x)$ 中。一般的边界条件是 $\psi(-\infty) = \psi(\infty) = 0$，这是盒子边界条件 (7.9) 的直接扩展。波函数的一个假设但未说明的性质是其光滑性，或一阶导数的连续性。对于良态势，薛定谔方程 (7.7) 确保了明确定义的二阶导数，数学上要求一阶导数连续。物理上，粒子流的连续性也需要同样的要求。无论如何，这一事实将在接下来的数值计算中证明非常有用。

为了求解一般势的方程 (7.7)，我们将其离散化到空间网格上，与波动方程的求解方式相同（第 6.2.2 节）。类似于方程 (4.4) 和 (6.19a)，二阶导数写为 $d^2\psi/dx^2 = (\psi(x - \Delta x) - 2\psi(x) + \psi(x + \Delta x))/(\Delta x)^2$。将其代入方程 (7.7) 并重新排列以方便起见，我们得到

$$\psi(x + \Delta x) = \left( 2 + \frac{2m(V(x) - E)}{\hbar^2}(\Delta x)^2 \right) \psi(x) - \psi(x - \Delta x). \quad (7.11)$$

方程 (7.11) 是另一个空间中的三项递推关系，就像时间中的方程 (6.21) 一样。同样，我们需要两个种子值来启动它，正如二阶微分方程所预期的那样。在边界条件 $\psi(\pm\infty) = 0$ 的指导下，我们将域设置在 $[-R, R]$ 范围内，假设 $R$ 足够大，使得波函数在外部可以忽略不计，即 $\psi(\pm R) \sim 0$。范围 $R$ 取决于势的特征长度。

为了确保满足边界条件，我们的策略是从左端 $x = -R$ 开始，设置 $\psi(-R) = 0$ 和 $\psi(-R + \Delta x) = c_1$，然后向上迭代。类似地，我们设置 $\psi(R) = 0$ 和 $\psi(R - \Delta x) = c_2$，然后向下迭代。非零常数 $c_{1,2}$ 是任意的，因为它们只影响整体归一化，可以设置为 1。

现在我们选择一个试探能量 $E$，从两端向内迭代方程 (7.11) 到某个预定的匹配点 $x_m$。当向上和向下的波函数在 $x_m$ 处匹配时，它们要么平滑地连接，要么不连接。如果它们连接，我们就找到了正确的能量，因为波函数满足边界条件并且在 $x_m$ 处是光滑的。如果不连接，我们就调整能量并重复这个过程。这个试错过程是

### 7.3 打靶法

这种方法被称为打靶法。正如我们之前所见，波函数的振荡方式取决于能量，并非每个能量值都能使波函数平滑连接。因此，允许的能量将是离散的。一旦找到能量，波函数也随之确定，从而完成本征态的求解。

为了定量判断平滑性，我们可以监测向上迭代（$\psi'_u(x_m)$）和向下迭代（$\psi'_d(x_m)$）的导数，如果 $|\psi'_u(x_m) - \psi'_d(x_m)|$ 足够小，则接受该解。

在实际计算之前，我们需要选择一个合理的单位制，因为国际单位制（SI）对于量子力学计算来说会显得笨拙且不自然。一个合适的选择是原子单位制（a.u.），其中长度、质量和角动量分别以玻尔半径（0.529 Å）、电子质量和 $\hbar$ 为单位。在这些单位中，能量的单位是 27.2 eV。

如果我们假设粒子是电子，原子单位制的实际优势在于我们可以在方程 (7.11) 中设 $m = \hbar = 1$，因此递推关系现在简化为

$$\psi_{n+1} = 2\left(1 + (V_n - E)(\Delta x)^2\right)\psi_n - \psi_{n-1}, \qquad (7.12)$$

其中 $\psi_n \equiv \psi(x_n)$ 和 $V_n \equiv V(x_n)$ 分别是 $x_n$ 处的网格值，与通常一样。

在数值上，方程 (7.12) 可以直接应用于任何一般势场，无论其形状如何。作为第一个例子，我们计算简谐振子（SHO）的量子态，其势能为 $V(x) = \frac{1}{2}x^2$（原子单位制）。简谐振子的精确本征能量（第 3.3 节）为 $E_n = (n + \frac{1}{2})\hbar\omega$，其中 $\omega = \sqrt{k/m}$。这里，弹簧常数 $k = 1$，质量 $m = 1$（原子单位制），所以 $E_n = n + \frac{1}{2}$ a.u.。简谐振子是一个重要的非平凡问题，具有已知的解析解，是理想的测试案例。

计算由程序 A.5.4 执行，示例结果如图 7.5 所示。能量通过滑块选择。在每个能量值下，向上迭代 $\psi_u$ 和向下迭代 $\psi_d$ 的波函数被分别交互式可视化，以便更清楚地看到在匹配点处的连接情况。两部分一阶导数的相对差异计算为 $\varepsilon = (\psi'_d - \psi'_u) / \max(|\psi'_d|, |\psi'_u|)$，在 $x_m$ 处。这本质上是一个带有符号信息的相对误差。为了获得更好的精度，导数 $\psi'_d(x_m)$ 和 $\psi'_u(x_m)$ 使用三点公式方程 (4.4) 计算。导数几乎是打靶法的副产品，很容易从波函数中获得。

当两部分在匹配点处平滑连接时，该能量被允许。实际上，由于数值误差，误差 $\varepsilon$ 不太可能精确为零，因此如果误差在某个容差范围内（本例中为 $|\varepsilon| < 0.05$），我们就接受该能量。随着试探能量从 $E = 1.1$ 增加到 1.5，波函数的两部分都开始变得更平缓，连接点向下移动，最终在 $E = 1.2$ 和 1.3 之间穿过坐标轴（这主要是由于向上迭代的振荡行为增加所致。运行程序以观察有趣的动态变化，以及波函数的虚线部分如何由于匹配而从正翻转为负）。连接处的连接变得更平滑，伴随着误差逐渐减小。在 $E = 1.5$ 时，误差 $|\varepsilon| = 0.002$ 最小，该能量被接受。这个简谐振子的精确能量是 $E_n = n + \frac{1}{2}$，所以我们刚刚找到了 $n = 1$ 的能量，即简谐振子的第一激发态。确实，波函数中的单个节点（穿过零点）也证实了这一点。

随着试探能量继续增加，连接点向相反方向弯曲，误差 $\varepsilon$ 增大。在最后两个能量之间，波函数的虚线部分再次由于匹配而翻转，形成另一个节点。它正朝着 $E = 2.5$（$n = 2$，两个节点）的第二激发态发展。虽然这些观察结果有助于理解为什么存在离散的量子态，但自然（或薛定谔方程）并不关心这一点。在给定能量下，一个态要么存在，要么不存在。

程序 A.5.4 在其他情况下也表现良好。事实上，它可以作为一个稳健的通用薛定谔方程求解器。我们只需要替换势函数并根据需要调整其他参数。我们将其留给感兴趣的读者去探索其他情况，包括前面已经讨论过的有限方势阱、箱中粒子，甚至一些三维问题，如氢原子（参见练习 7.7）。

## 7.4 量子计算

从衍射到双缝干涉，叠加原理是量子力学的核心。叠加是量子力学定律在计算中天然支持的并行处理形式。这里我们介绍量子计算的最基本要素，包括基态、叠加、量子比特和量子门。我们将所有内容整合在一起，通过自旋测量的量子模拟和量子搜索算法的讨论来阐述。

### 7.4.1 基态与叠加原理

如上所述，许多系统可以用离散的、定态来表征。给定一个系统，这种态的数量可能是有限的或无限的，但为了我们的目的，我们假设态的数量是有限的。这些态被称为基态，它们构成所谓的基组。我们可以将基态视为等同于笛卡尔坐标系中的单位向量，只不过它们代表的是可以通过测量选择的物理态。

例如，电子具有自旋，自旋存在于两种状态（方向）：向上或向下。自旋态可以通过让电子通过磁场选择器（斯特恩-盖拉赫装置，图 7.6a）来选择，向上和向下的态可以被分离（参见 McIntyre (2012)）。

量子力学的一个重要性质是，系统可以存在于基态的任何线性组合所构成的态中。这就是叠加原理，我们在第 7.2 节的双缝干涉中已经见过这种现象。以自旋为例，让我们将向上和向下态分别表示为 $| \uparrow \rangle$ 和 $| \downarrow \rangle$（在其他地方常用 $|0\rangle$ 和 $|1\rangle$（参见 Abhijith et al. (2022)）。竖线和括号是狄拉克符号表示法的一部分，便于代数运算。我们在此遵循惯例使用它们，但为了我们的目的，它们可以很容易地用 $\uparrow$ 或 $\downarrow$ 代替，而不需要竖线和括号）。那么电子自旋的一个可能态 $|\psi\rangle$ 由下式给出

$|\psi\rangle = c_1|\uparrow\rangle + c_2|\downarrow\rangle \quad (\text{量子比特}) \quad (7.13)$

其中 $c_1$ 和 $c_2$ 是常数（通常是复数；也称为振幅），满足 $|c_1|^2 + |c_2|^2 = 1$。使用向量类比，我们可以将叠加视为等同于一个由沿单位向量的不同分量组成的向量。

系统可以被制备在态 $|\psi\rangle$ 中，并且在没有外部干扰的情况下会保持（演化）得很好。然而，如果我们希望测量自旋，我们将得到 $|\uparrow\rangle$ 或 $|\downarrow\rangle$ 中的一个，而不是同时得到两个（在著名的薛定谔猫游戏中，我们会看到要么是

### 7.4.2 量子比特操控

为了获取有用信息，我们需要能够操控量子比特。这通过在不同基组或表示之间转换状态来实现。以自旋态为例。如果我们将上态和下态视为垂直方向（$z$轴）的自旋取向，我们同样可以定义水平方向（$x$轴）自旋取向的右态和左态。物理上，这可以通过将参考方向（例如磁场）沿$x$轴来实现。

#### 备选基态

让我们用$|+\rangle$和$|-\rangle$分别表示右态和左态。从量子力学角度看，如果我们从$|+\rangle$（或$|-\rangle$）态开始，让它通过一个沿$z$方向的磁场选择器，它将被转换为

$$|+\rangle = \frac{1}{\sqrt{2}}(|\uparrow\rangle + |\downarrow\rangle) = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 \\ 1 \end{pmatrix}, \quad |-\rangle = \frac{1}{\sqrt{2}}(|\uparrow\rangle - |\downarrow\rangle) = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 \\ -1 \end{pmatrix}. \tag{7.16}$$

反之，如果我们交换右/左态和上/下态，可以得到类似的关系。例如，$|\uparrow\rangle = \frac{1}{\sqrt{2}}(|+\rangle + |-\rangle)$。右/左态构成一个备选基组，因为$|\uparrow\rangle$和$|\downarrow\rangle$态可以在$|+\rangle$和$|-\rangle$态中展开。

公式 (7.16) 表明，右/左态实际上是上/下态的叠加。其含义很有趣：如果我们知道自旋在水平方向处于右态$|+\rangle$，随后在$z$方向（垂直方向）测量它，我们将随机得到自旋上态（$|\uparrow\rangle$）或下态（$|\downarrow\rangle$），且概率相等。类似地，如果自旋处于上态（或下态），让它通过沿$x$方向的选择器后，我们将得到自旋右态或左态，如图 7.6b 所示。这在经典物理中没有类似物。经典地，一个指向上的矢量（$z$轴）没有$x$分量，反之亦然。量子力学中，由于不确定性原理（公式 (7.6)），我们无法同时知道$z$和$x$分量，因此这种“奇怪”的特性是可能的（技术上我们说$x$和$z$分量不对易）。

#### 量子门

对应于公式 (7.16) 的数学运算称为哈达玛门，表示为一个方阵

$$H = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}. \tag{7.17}$$

哈达玛矩阵$H$也是其自身的逆矩阵，因此$H^2 = 1$。

利用公式 (7.14) 和 (7.16)，我们可以用矩阵乘法规则验证

$$H|\uparrow\rangle = |+\rangle, \quad H|\downarrow\rangle = |-\rangle, \quad H|+\rangle = |\uparrow\rangle, \quad H|-\rangle = |\downarrow\rangle. \tag{7.18}$$

物理上，哈达玛门就像一个状态转换器，将一个状态转换为另一个状态。由于它是自身的逆矩阵，对一个状态作用两次会将其恢复到原始状态，前提是中间没有进行测量。

另一个有用的门是翻转门$X$，定义为

$$X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. \tag{7.19}$$

当应用于量子比特公式 (7.15) 时，它翻转行

$$X\begin{pmatrix} c_1 \\ c_2 \end{pmatrix} = \begin{pmatrix} c_2 \\ c_1 \end{pmatrix}. \tag{7.20}$$

我们注意到特殊情况，$X|\uparrow\rangle = |\downarrow\rangle, X|\downarrow\rangle = |\uparrow\rangle$。物理上，它对应于一个选择器反转其磁场方向。这个操作在数字电路中有等价物，即非门。

当然，还有许多其他门，感兴趣的读者应参考其他资料（见练习 7.8 和 Abhijith 等人 (2022)）。

#### 测量

现在，让我们讨论自旋或量子比特的测量以确定其状态。物理上，我们只需在选择器后面放置一个探测器（图 7.6）来确定检测到的是自旋上态还是下态。数学上，我们通过一个称为投影的运算来实现，这个术语再次借鉴自普通矢量运算。

假设我们想从公式 (7.15) 中提取振幅$c_1$或$c_2$。我们可以通过矩阵乘法来实现

$$(1\ 0)\begin{pmatrix} c_1 \\ c_2 \end{pmatrix} = c_1, \quad (0\ 1)\begin{pmatrix} c_1 \\ c_2 \end{pmatrix} = c_2. \tag{7.21}$$

注意，每个项中的第一个矩阵是行矩阵，分别与上态和下态的矩阵表示公式 (7.14) 相同，但被转置了（转置）。在狄拉克符号中，转置操作通过交换竖线和括号来表示，因此$\langle \uparrow | = (1\ 0)$，使得$c_1 = \langle \uparrow | \psi \rangle$，$c_2 = \langle \downarrow | \psi \rangle$，依此类推。这样的操作称为投影，类似于在笛卡尔坐标系中提取矢量分量。

### 7.4.3 量子计算机模拟器

我们现在有了探索量子计算中量子比特若干操作的基本要素。在真正的量子计算机普及到每个人手中之前，我们不得不在数字计算机上模拟这些操作。然而，模拟器仍然清晰地展示了核心思想（见程序 A.5.5）。$^3$

我们的目标是开发一个简单的量子模拟器来操控量子比特并进行一些简单的测量。关于使用现成的`sympy`量子比特操控库，请参见第 7.4.4 节。首先，我们需要能够创建一个量子比特。我们不必从真实的量子计算机获取它，而是可以用矩阵$\begin{pmatrix} 1 \\ 0 \end{pmatrix}$来模拟，如公式 (7.14) 所示。

接下来，如果我们对这个量子比特进行测量，我们将总是得到 1（自旋上态）。为了让它更有趣一点，让我们对它应用哈达玛门。这将涉及如公式 (7.18) 所示的矩阵乘法。

第三，我们可以根据公式 (7.21) 通过投影模拟读出测量。将这些结合起来，我们有以下代码来实现这些功能。

$^3$还有其他资源可以学习量子计算和编程的基础知识。例如，量子卡塔（见 Microsoft (2022)）包含一系列使用 Q-sharp (Q#) 编程语言的教程和练习。

### 7.4.4 量子搜索：Grover 算法

我们现在讨论一个非平凡但实用的任务，量子计算在此任务上表现出色：搜索。问题描述如下：给定一个包含 $N \gg 1$ 个项目的无序列表，例如数字、名称等，尽可能高效地找到目标项目的位置。经典方法是遍历列表，将每个项目与目标进行比较。最佳情况是目标项目位于列表开头，最坏情况是位于末尾，因此平均需要 $N/2$ 次操作，即数量级为 $N$。事实证明，量子计算仅需约 $\sqrt{N}$ 次操作即可找到该项目，实现了二次加速。这可以通过接下来讨论的 Grover 搜索算法实现。

#### 7.4.4.1 使用 Sympy 进行量子比特操作

在本部分讨论中，使用 sympy 中现成的量子比特操作库（参见第 3.3 节）会很方便。由于我们在第 7.4 节已经建立了基本理解，现在可以专注于算法本身，而无需担心创建量子比特、量子门和其他基本操作。不过，让我们先熟悉一下 sympy 的量子比特操作，从单量子比特操作开始。运行程序 A.5.6 以交互方式跟随这些操作。

首先导入必要的库函数：

```python
from sympy import *
from sympy.physics.quantum.qubit import Qubit, IntQubit, measure_partial
from sympy.physics.quantum.qubit import measure_partial_oneshot
from sympy.physics.quantum.gate import H
from sympy.physics.quantum.qapply import qapply
init_printing()
```

`Qubit` 和 `IntQubit` 都用于创建量子比特，前者接受由 0 和 1 组成的字符串作为输入，后者接受整数。例如，要创建一个单量子比特，我们执行以下操作：

```python
q = Qubit(0)
q
```

注意输出是 |0⟩ 而不是我们通常使用的 |↑⟩。对于单量子比特，以下符号是等价的：|0⟩ ≡ |↑⟩，|1⟩ ≡ |↓⟩。

可以使用以下命令对量子比特进行潜在测量：

```python
measure_partial(q, (0))
```

`measure_partial` 返回对处于 |0⟩ 状态的量子比特进行潜在测量的结果，概率为 1，因为这是量子比特初始化时的状态。它仅预测如果进行测量会得到的结果概率，而不会实际执行测量，因为测量会使量子比特坍缩。要实际进行测量，我们使用 `measure_partial_oneshot`，它将揭示结果，而不是结果的概率：

```python
measure_partial_oneshot(q, [0])
```

这里只有一种可能的结果。在实际测量中，量子比特会被销毁。

为了增加一些变化，我们可以对量子比特应用 Hadamard 门来创建 |+⟩ 状态（公式 7.18）：

```python
hq = qapply(H(0)*q)
hq
```

输出[7]：1/√2 (|0⟩ + |1⟩)

这里，`H(0) *q` 表示对量子比特的第 0 个量子比特应用 Hadamard 门。结果仅在调用 `qapply` 后生成。根据公式 (7.16) 和 (7.17)，这是一个 |+⟩ 状态。

对 |+⟩ 状态进行潜在测量得到：

```python
In [8]: measure_partial(hq, (0))
Out[8]: ((|0⟩, 1/2), (|1⟩, 1/2))
```

我们以相等的概率得到 |0⟩ 和 |1⟩。如果我们进行实际测量，我们将得到一个单一结果：

```python
In [9]: measure_partial_oneshot(hq, [0])
Out[9]: |1⟩
```

我们得到了 |1⟩，但同样可能以相等的概率得到 |0⟩。为了确认，让我们重复测量 10 次：

```python
In [10]: res = []
for i in range(10):
    res.append(measure_partial_oneshot(hq, [0]))
res
Out[10]: [|0⟩, |1⟩, |1⟩, |1⟩, |0⟩, |1⟩, |0⟩, |1⟩, |0⟩, |1⟩]
```

在 10 次结果中，我们得到了 4 次 |0⟩。如果我们再重复 10 次，将会得到不同的结果。然而，在重复测量中，我们必须使用另一个处于相同状态的量子比特进行测量，因为一旦进行测量，该状态就会被销毁。在这种情况下，我们将在一组相同初始化的状态集合上重复测量。多个量子比特可以类似地处理，接下来将结合搜索方法进行讨论。

#### 7.4.4.2 Grover 算法

我们需要多个量子比特来处理两个以上的基态。使用 n 个量子比特，此类状态的数量为 N = 2^n。在一个双量子比特系统中（我们将用它来说明列表搜索），可能的状态是 |00⟩、|01⟩、|10⟩、|11⟩。为方便起见，我们将状态依次标记为 |0⟩、|1⟩、|2⟩、|3⟩。它们也被称为 4 维向量空间中的右矢态。对于每个右矢态，都有一个左矢态，记为 ⟨0|、⟨1| 等。

任何其他状态（状态向量）都可以写成右矢态的叠加。对于我们目的特别有用的一个状态是均匀加权状态：

|ψ₀⟩ = 1/2 [|0⟩ + |1⟩ + |2⟩ + |3⟩]。 (7.22)

类似于公式 (7.13)，所有四个系数（振幅）相等，c₁ = c₂ = c₃ = c₄ = 1/2，确保 |ψ₀⟩ 是归一化的，即 Σ_s c_s² = 1。公式 (7.22) 中右矢态的顺序在量子力学上并不重要，但如果它们代表列表中的项目，则可能很重要。例如，假设四个右矢态依次代表字母 ABCD。列表可以被打乱为 BADC，这是一个字母位置改变的不同列表，但它仍然是同一个列表。

### 真随机数与薛定谔的猫

使用数字随机数生成器是模拟中最不现实的部分，因为它只是伪随机数，这是由于数字计算机上生成随机数的方式（参见第 8.1 节）。伪随机数序列在统计上非常接近随机性，但它是可重复的，因此不是真正的随机。事实上，只有量子计算机才能生成真正的随机数，这是由于量子测量的概率性质。为此，我们可以将自旋向上和向下的量子读数分别与二进制位 1 和 0 关联起来。由于 Hadamard 变换后的状态以相等概率包含这两种状态，结果将以相等的可能性为 1 或 0。我们现在有了一个随机位。要获得更大的随机数，我们可以根据需要生成任意多位。

正如上面的模拟所示，对 Hadamard 变换后的状态进行测量会产生自旋向上或向下，而不是两者兼有。重复测量将告诉我们获得一种状态或另一种状态的概率（在这种情况下概率相等）。然而，我们无法在测量前知道将得到哪种状态：这确实是一个随机事件。如果我们把这两种状态分别看作猫的存活和死亡状态，那么我们拥有一个系统，它处于猫同时处于存活*和*死亡状态的叠加态，至少在测量之前是这样。如果我们希望通过测量来了解，它将揭示猫要么存活*要么*死亡。这说明了著名的薛定谔的猫问题：测量以某种方式不可逆转地改变了叠加态（相干态）：如果你得到一只活猫，它将保持为活猫，死猫也是如此。两者都不会自行变成存活*和*死亡的叠加态。测量行为是如何做到这一点的？在测量前一刻，猫是活的还是死的？

不幸的是，这个问题无法在量子力学本身内部得到令人满意的解答，因为量子力学，或者更准确地说薛定谔方程，只描述了叠加态如何随时间演化。它没有说明任何关于测量或特定结果的内容，只说明了结果的概率。这就是量子测量问题的精髓。已经提出了相互竞争的解释测量的思想（和方案）。一个普遍接受的观点是哥本哈根诠释：这个问题无关紧要，当进行测量时，系统不再是相干叠加态，而是坍缩到一个状态或另一个状态。换句话说，测量破坏了系统。尽管这个答案对于系统如何停止处于状态叠加态并不令人满意，但它仍然是一个答案。它不影响预测或测量的实际结果，只影响解释。如前所述，正是量子力学同时跟踪许多状态的这一独特特性，一种自然的并行处理，使得量子计算成为解决合适问题的强大工具。下一节将讨论这样一个问题。

```python
In [1]: def Qubit():       # 返回自旋向上 [1,0]
        return np.array([1, 0])

    def H(qubit):       # Hadamard 门
        hg = np.array([[1,1], [1,-1]])/np.sqrt(2.0)
        return np.dot(hg, qubit)

    def M(qubit):       # 测量
        return np.dot([1, 0], qubit)
```

这里 `Qubit()` 返回一个作为 2 × 1 数组的量子比特。函数 `H()` 创建由 2 × 2 数组表示的 Hadamard 矩阵。Hadamard 操作通过 `np.dot()` 执行，它返回 Hadamard 矩阵与输入量子比特之间的矩阵乘法结果。最后 `M()` 执行输入量子比特在自旋向上状态上的投影。

我们现在可以模拟一些计算。让我们计算 Hadamard 门后自旋向上状态的比例。程序 A.5.5 中实现的过程如下：首先，根据公式 (7.14) 准备一个纯量子比特 | ↑⟩；然后对其应用 Hadamard 门。接下来，执行“测量”以采样我们得到自旋向上还是向下。该过程重复多次，以便可以从自旋向上计数与总采样次数的比率中计算出有意义的比例或概率。执行此操作的代码段如下：

```python
In [2]: q = Qubit()
    hq = H(q)
    c1 = M(hq)       # 振幅
    r = random()
    if (r < c1**2): # 自旋向上
        s = s + 1.0
```

由于我们没有量子门可以直接读出自旋状态，因此“测量”是通过将变换后的状态 |+⟩ 投影到 | ↑⟩ 上以提取振幅 c1，然后将获得自旋向上的概率 c1² 与随机数进行比较来模拟的。经过重复采样后，可以确定统计上正确的比例。程序 A.5.5 的一个样本输出在 1000 次采样后给出了 0.502 的结果。不同的运行通常会在统计波动范围内产生不同的结果，但随着采样次数的增加，它应该接近精确值 0.5。

相同的量子态。接下来讨论的搜索方法，只要字母与右矢态编号相关联，仍然能够找到给定字母的正确位置。

### 量子搜索：一个实例

假设我们希望找到字母 B（称为目标）在公式 (7.22) 中与 $|1\rangle$ 关联的位置。Grover 搜索方法旨在提升目标态的振幅 $c_t$，同时抑制其他态的振幅。当 $c_t$ 足够占主导地位，使其概率 $c_t^2$ 接近 1 时，进行测量以揭示右矢态和目标位置。

现在，让我们通过一个实例来了解 Grover 搜索方法的实际运作，然后讨论一般方法。另见图 7.7 的图形概览。我们从均匀初始态公式 (7.22) 开始。涉及两个步骤。

**第一步。** 目标态的振幅被翻转，而其他态的振幅保持不变。在公式 (7.22) 中，我们设 $c_t \equiv c_2 \rightarrow -c_2$，

$$|\psi_1\rangle = \frac{1}{2} [|0\rangle - |1\rangle + |2\rangle + |3\rangle].$$ (7.23)

$|\psi_1\rangle$ 的归一化保持为 1 不变。

**第二步。** 所有振幅变为 $2\bar{c} - c_s$，其中 $\bar{c} = \sum_s c_s/4$ 是平均振幅。当 $\bar{c} = [(1 - 1 + 1 + 1)/2]/4 = 1/4$ 时，我们有

$$|\psi_2\rangle = 0 \times |0\rangle + 1 \times |1\rangle + 0 \times |2\rangle + 0 \times |3\rangle.$$ (7.24)

其效果是目标态振幅（幅度）被提升至 $c_t = c_2 = 1$，而所有其他态的振幅都降至零（$c_1 = c_3 = c_4 = 0$）。一次测量（投影）将只揭示态 $|1\rangle$，即 B 在第二个位置。Grover 搜索成功。

让我们强调三点。首先，$|\psi_{1,2}\rangle$ 的归一化在整个过程中保持不变，这是量子力学中态到态变换所要求的。其次，在操作 $2\bar{c} - c_s$ 之后，振幅实际上是围绕平均振幅 $\bar{c}$ 进行翻转。为了理解这一点，将 $2\bar{c} - c_s$ 重写为 $\bar{c} - d$，其中 $d = c_s - \bar{c}$ 是 $c_s$ 与 $\bar{c}$ 的差值。如果 $d$ 为正（$c_s$ 高于 $\bar{c}$），则结果 $\bar{c} - d$ 将 $d$ 从 $\bar{c}$ 向下翻转；否则，它将 $|d|$ 向上翻转。第三，目标态 $|1\rangle$ 在公式 (7.22) 的开始可能位于任何其他位置，例如第一个位置，唯一的区别将是最终的 $c_t = c_1$。这些要点在接下来讨论的一般方法中同样有效。

### Grover 方法：一般方法

在一般的量子搜索问题中，我们事先不知道目标态（记为 $|q_t\rangle$）在叠加态中的位置；我们只知道它的身份（量子比特模式，$q_t$）。但这足以构建一个变换，在第一步中翻转目标态。这个魔法比人们想象的更容易实现，至少在概念上是这样。

在一个简化的概念层面上，我们寻求一个变换 $\hat{O}$ 作为对角矩阵。对于 2 量子比特问题，它看起来像

$$\hat{O} = \begin{bmatrix} (-1)^f & & & \\ & (-1)^f & 0 & \\ & 0 & (-1)^f & \\ & & & (-1)^f \end{bmatrix}.$$ (7.25)

除其他外，这种形式的矩阵保持归一化（即它是幺正的）。对于 $n$ 个量子比特，$\hat{O}$ 矩阵的维度将是 $2^n \times 2^n$。

函数 $f = f(q, q_t)$ 是一个布尔函数，用于比较输入量子比特 $q$ 与目标量子比特 $q_t$，

$$f(q, q_t) = \begin{cases} 1 & \text{if } q = q_t \\ 0 & \text{otherwise} \end{cases}.$$ (7.26)

我们注意到，函数 $f$ 中的量子比特实际上并未以经典意义进行测量比较，因为任何测量都会过早地使态坍缩。它是硬件层面量子门逻辑的一部分。

现在想象我们遍历公式 (7.22) 中的右矢态来构建 $\hat{O}$，假设第二个态 $|1\rangle$ 是目标，那么除了第二个对角线外，$f$ 都将是 0，我们将得到

$$\hat{O} = \begin{bmatrix} 1 & & & \\ & -1 & 0 & \\ & 0 & 1 & \\ & & & 1 \end{bmatrix}.$$ (7.27)

只有第二个对角线将是 $-1$。我们可以通过矩阵乘法验证，给定一个一般态 $|\psi\rangle = [c_1, c_2, c_3, c_4]^T$，$\hat{O}|\psi\rangle$ 的结果是

$$|\psi'\rangle = \hat{O}|\psi\rangle = \begin{bmatrix} 1 & & & \\ & -1 & 0 & \\ & 0 & 1 & \\ & & & 1 \end{bmatrix} \begin{bmatrix} c_1 \\ c_2 \\ c_3 \\ c_4 \end{bmatrix} = \begin{bmatrix} c_1 \\ -c_2 \\ c_3 \\ c_4 \end{bmatrix},$$ (7.28)

其中只有目标振幅被翻转。

变换 $\hat{O}$ 将始终翻转与目标态位置相对应的正确振幅。矩阵 $\hat{O}$ 公式 (7.25) 也被称为预言机门。一旦它被确定，Grover 方法的第一步就解决了，结果是一个新态 $|\psi'\rangle = [c'_1, c'_2, c'_3, c'_4]^T$，可以被视为在二维笛卡尔空间中的一个反射。$^4$

在第二步中，振幅提升操作执行如下

$$|\psi''\rangle = \hat{W}|\psi'\rangle = \begin{bmatrix} 2\bar{c} - c'_1 \\ 2\bar{c} - c'_2 \\ 2\bar{c} - c'_3 \\ 2\bar{c} - c'_4 \end{bmatrix}, \quad \hat{W} = (2\bar{c} - 1)\mathbf{1}, \quad \bar{c} = \frac{1}{N} \sum_s c'_s.$$ (7.29)

因为这个操作放大了目标振幅并减弱了其他振幅，所以它被称为赢家门，或 $\hat{W}$ 门。有趣的是，它也有一个几何解释，即关于初始态的反射。$^5$

与 $\hat{O}$ 变换一起，$\hat{W}$ 变换将增加目标态的振幅，并减少其他态的振幅（见图 7.7）。最后，以下是 Grover 算法：

1.  初始化均匀态 $|\psi_0\rangle$，公式 (7.22)，并构建预言机门 $\hat{O}$，公式 (7.25)。
2.  用 $|\psi'\rangle = \hat{O}|\psi_0\rangle$ 翻转目标振幅。
3.  用 $|\psi''\rangle = W|\psi'\rangle$ 提升目标振幅。
4.  用 $|\psi''\rangle$ 替换 $|\psi_0\rangle$ 并重复步骤 2。

如脚注所述，迭代可以被视为一系列连续的反射，有效地将初始态旋转到目标态。可以证明，

$^4$ $\hat{O}$ 门有一个有用的几何解释。为了理解这一点，让我们将目标态 $|\mathbf{t}\rangle$ 与其他态分开，$|\psi'\rangle = \hat{O}|\psi\rangle = \sum_{s \neq t} c_s|\mathbf{s}\rangle - c_t|\mathbf{t}\rangle = |\psi_\perp\rangle - c_t|\mathbf{t}\rangle$，其中 $|\psi_\perp\rangle = \sum_{s \neq t} c_s|\mathbf{s}\rangle$ 是原始态减去目标态。顺便说一句，$|\psi_\perp\rangle$ 与目标态垂直，因为 $\langle\psi_\perp|\mathbf{t}\rangle = \sum_{s \neq t} c_s\langle\mathbf{s}|\mathbf{t}\rangle = 0$，这是由于基态彼此正交。因此，我们可以将 $|\psi_\perp\rangle$ 和 $|\mathbf{t}\rangle$ 分别视为二维笛卡尔坐标中的 $\hat{x}$ 和 $\hat{y}$ 方向。在变换之前，我们可以将态 $|\psi\rangle$ 可视化为一个略高于 $\hat{x}$ 轴的向量。因为该变换翻转了 $|\psi\rangle$ 的 $\hat{y}$ 分量，而保持 $\hat{x}$ 分量 $|\psi_\perp\rangle$ 不变，所以变换后的态 $|\psi'\rangle$ 可以被可视化为 $|\psi\rangle$ 关于 $\hat{x}$ 轴的反射，因此它对称地位于轴下方。此外，在第二步（$W$ 门，见公式 (7.29) 之后的讨论）的后续变换中，$|\psi_\perp\rangle$ 的方向保持不变，因此 $|\psi'_\perp\rangle$ 始终指向固定的 $\hat{x}$ 方向。然而，它的幅度会逐渐减小。

$^5$ $\hat{W}$ 门等价地定义为 $\hat{W} = 2|\psi_0\rangle\langle\psi_0| - 1$，其中 $|\psi_0\rangle = [1, 1, \dots]^T/\sqrt{N}$ 是均匀态公式 (7.22)。由此可得 $\langle\psi_0|\psi\rangle = \sum_s c_s/\sqrt{N} = \bar{c}\sqrt{N}$，并且 $\hat{W}|\psi\rangle = 2\bar{c}[1, 1, \dots]^T - |\psi\rangle$，与公式 (7.29) 相同。与第一步中的 $\hat{O}$ 门类似，$W$ 门是幺正的，也有一个几何解释。令 $|\psi'\rangle = \hat{W}|\psi\rangle$。该操作是幺正的，因为 $\langle\psi'|\psi'\rangle = \langle\psi|\psi\rangle$。在 $|\psi_0\rangle$ 上的投影保持不变，$\langle\psi_0|\psi'\rangle = 2\langle\psi_0|\psi_0\rangle\langle\psi_0|\psi\rangle - \langle\psi_0|\psi\rangle = \langle\psi_0|\psi\rangle$，所以平行分量保持不变。如果在操作之前存在一个垂直分量，比如 $|\psi_p\rangle$，那么之后，$|\psi'_p\rangle = W|\psi_p\rangle = 2|\psi_0\rangle\langle\psi_0|\psi_p\rangle - |\psi_p\rangle = -|\psi_p\rangle$，因为根据定义 $\langle\psi_0|\psi_p\rangle = 0$。所以垂直分量被反转了。因此，$\hat{W}$ 门是关于均匀态向量 $|\psi_0\rangle$ 的反射。总之，$\hat{O}$ 和 $\hat{W}$ 变换是关于 $\hat{x}$ 轴的反射，后跟关于初始态 $|\psi_0\rangle$ 的另一次反射。

目标振幅会增长，直到达到 $\pi \sqrt{N}/4$ 次迭代。对于较大的 $N$，目标振幅 $c_t$ 将非常接近 1（仅在 2 量子比特系统中才精确为 1），之后它会开始衰减。这是进行测量以找出目标状态（列表中的位置）的最佳时机。

要在数字计算机上模拟这个过程，我们预计计算成本约为 $N\sqrt{N}$，因为 $\hat{O}$ 和 $\hat{W}$ 门在每次迭代中都需要 $N$ 次操作，所以 Grover 方法在数字计算机上没有优势，这并不奇怪（参见练习 7.11）。但量子计算机并行跟踪所有量子比特，并同时激活门，因此计算成本与 $\sqrt{N}$ 成正比。加速效果可能相当显著。假设某个搜索在数字计算机和量子计算机上都需要一秒钟。如果列表大 100 倍，数字计算机需要 100 秒，而量子计算机只需 10 秒。

### 使用 Sympy 进行 Grover 搜索

虽然最小的两量子比特系统的 Grover 迭代很容易手动计算，但三个或更多量子比特就不那么容易了。然而，`sympy`（第 3.3 节）提供了一个便捷的平台，我们可以像在实际量子计算机上编程一样，测试运行一个 Grover 搜索引擎。为了清晰起见，我们在这里用三个量子比特来说明该方法，但也可以使用更多量子比特。我们建议读者交互式地运行程序 A.5.6，并参考图 7.7 了解该过程的图形化表示。

首先，我们从 `sympy` 导入必要的 Grover 模块，

```
In [11]: from sympy.physics.quantum.grover import OracleGate, WGate
        from sympy.physics.quantum.grover import grover_iteration, apply_grover
```

`OracleGate` 和 `WGate` 模块分别对应于我们的变换 $\hat{O}$（公式 7.25）和 $\hat{W}$（公式 7.29）。`grover_iteration` 完成一次 Grover 迭代（第一步和第二步），而 `apply_grover` 则完整地解决问题，稍后会看到。

接下来，我们设置量子比特数量并构建 $\hat{O}$ 和 $\hat{W}$ 变换，

```
In [12]: n = 3  # 量子比特数量
        f = lambda basis: basis == IntQubit(Qubit('001'))
        O = OracleGate(n, f)  # Oracle 算子
        W = WGate(n)
```

如前所述，构建 $\hat{O}$ 需要一个真值函数 $f$（公式 7.26）。我们选择目标状态为 '001'，即第二个右矢状态 $|\mathbf{1}\rangle$。我们使用 `Qubit('001')` 来确保它是一个三量子比特系统，并用 `IntQubit` 将其转换为整数量子比特，因为仅使用后者会因量子比特数量不明确而产生歧义。该函数将输入（基态）与目标状态进行比较，如果匹配则返回真（1），否则返回假（0）。函数 $f$ 与量子比特数量 $n$ 一起传递给 `OracleGate`。`WGate` 函数只需要量子比特数量。

接下来，我们初始化均匀状态 $|\psi_0\rangle$（公式 7.22），

```
In [13]: c = sqrt(2)/4  # 消去因子
        qs = IntQubit(Qubit('000'))
        psi0 = H(2)*H(1)*H(0)*qs
        psi0 = qapply(psi0)
        simplify(psi0/c)

Out[13]: |0> + |1> + |2> + |3> + |4> + |5> + |6> + |7>
```

从三个量子比特 '000'（$|\uparrow\uparrow\uparrow\rangle$）开始，对每个量子比特分别应用三个连续的 Hadamard 变换（公式 7.18）。因为单个 Hadamard 操作 $H(\hat{i})$ 将量子比特 $i$ 转换为两个状态（上和下）的等幅叠加（公式 7.16），连续三个操作会产生八个右矢状态的叠加，振幅相等（图 7.7, 1a），类似于公式 7.22，但有八项（也称为外积）。操作被排队并通过 `qapply` 执行。振幅按整体归一化因子 $1/\sqrt{8}$ 缩放，以使输出整洁（当然，实际计算使用未修改的振幅）。

我们可以逐步窥视 Grover 方法。第一步，我们应用 $\hat{O}$ 变换来翻转目标状态，

```
In [14]: psi1 = qapply(O*psi0)  # 第一步，翻转目标振幅
        simplify(psi1/c)
Out[14]: |0⟩ − |1⟩ + |2⟩ + |3⟩ + |4⟩ + |5⟩ + |6⟩ + |7⟩
```

目标状态 |1⟩ 的振幅改变符号，其余保持不变（图 7.7, 1b）。

第二步，我们应用 $\hat{W}$ 变换来增强目标状态的振幅并抑制其他状态，

```
In [15]: psi2 = qapply(W*psi1)  # 第二步，应用 W 门
        simplify(psi2/c)
Out[15]: 1/2(|0⟩ + 5|1⟩ + |2⟩ + |3⟩ + |4⟩ + |5⟩ + |6⟩ + |7⟩)
```

目标状态相对于其他状态被放大了五倍（图 7.7, 1c）。其他状态具有相同的振幅。该操作等效于关于平均振幅翻转振幅。以上两步完成了第一次 Grover 迭代。

第一次迭代的最后状态（图 7.7, 1c）作为第二次 Grover 迭代的初始状态，此时振幅不均匀。重复这两个步骤，我们得到

```
In [16]: psi1 = qapply(O*psi2)  # 重复第一步
        simplify(psi1/c)
Out[16]: 1/2(|0⟩ − 5|1⟩ + |2⟩ + |3⟩ + |4⟩ + |5⟩ + |6⟩ + |7⟩)
```

```
In [17]: psi2 = qapply(W*psi1)  # 重复第二步，应用 W 门
        simplify(psi2/c)
Out[17]: 1/4(−|0⟩ + 11|1⟩ − |2⟩ − |3⟩ − |4⟩ − |5⟩ − |6⟩ − |7⟩)
```

中间状态再次显示了目标状态的符号变化（图 7.7, 2b）。目标状态的振幅也增加了（图 7.7, 2c）。

对于三量子比特搜索，目标状态的振幅在迭代次数 $[\pi \sqrt{2^n}] = 8/4 = 2$ 时达到最大值，因此我们应该停止迭代。目标状态和非目标状态的振幅分别为 $11/8\sqrt{2}$ 和 $-1/8\sqrt{2}$，在第二次迭代后得到的比率为 $r = -11/1$。概率比为 $r^2 = 121/1$。这个相对概率很大，但并非压倒性的。如果进行测量，它将以约 0.945 的概率揭示目标状态（练习 7.10）。回想一下，对于两量子比特搜索，这个概率是 1，这恰好是偶然的。

如果我们再迭代一次，我们会看到（图 7.7, 3a–3c）目标振幅实际上减小了，如果我们继续下去，它将达到均匀状态，然后循环重复。

我们可以将迭代的两个步骤结合起来，跳过中间结果，

```
In [18]: psi1 = qapply(grover_iteration(psi0, 0))  # 一次迭代
        simplify(psi1/c)
Out[18]: 1/2(|0⟩ + 5|1⟩ + |2⟩ + |3⟩ + |4⟩ + |5⟩ + |6⟩ + |7⟩)
```

```
In [19]: psi2 = qapply(grover_iteration(psi1, 0))  # 另一次迭代
        simplify(psi2/c)
Out[19]: 1/4(−|0⟩ + 11|1⟩ − |2⟩ − |3⟩ − |4⟩ − |5⟩ − |6⟩ − |7⟩)
```

结果符合预期。

最后，我们甚至可以将所有必要的迭代结合起来，使用 `apply_grover` 自动解决问题。

```
In [20]: sol = qapply(apply_grover(f, n))  # 完全自动化
        simplify(sol/c)
Out[20]: 1/4(−|0⟩ + 11|1⟩ − |2⟩ − |3⟩ − |4⟩ − |5⟩ − |6⟩ − |7⟩)
```

这使我们免于手动构建变换。我们只需要通过 $f$ 函数告诉求解器目标状态是什么。它会在最佳迭代次数处停止并给出最终结果。

最后，让我们研究一下 Grover 方法的收敛速度与量子比特数 $n$ 的关系。如前所述，Grover 方法在每次迭代中都会变得更好，在达到最佳迭代次数之前达到最高概率 $p_n$，之后则变差。这与大多数其他方法（迭代次数越多越精确）形成对比。有趣的是，概率以非单调方式趋近于 1。例如，4 到 6 量子比特搜索的最佳概率分别为：4: 0.96131，5: 0.99918，6: 0.99658。

当然，量子搜索的实际收益仅在 $n$ 较大时才显著。设 $\epsilon_n$ 为概率 $p_n$ 与 1 的误差，即 $\epsilon_n = 1 - p_n$。对于较大的 $n$，误差大致按 $\epsilon_n \simeq 2^{-n}$ 缩放。因此，平均每增加 3.3 个量子比特，我们就能获得额外一位的精度。只是为了好玩，使用 40 个量子比特（列表大小 1,099,511,627,776），最佳收敛迭代次数为 823,549，概率精确到 15 位有效数字（双精度极限）为 0.9999999999999592，误差为 $\epsilon_{40} \sim 10^{-13}$（参见练习 7.11）。找到目标状态的概率实际上几乎是确定的。换个角度来看，想象一下我们一直在观看两支势均力敌的篮球队的比赛，他们从现代人类早期（30 万年前，日夜不停，真是些运动员！）就一直在持续比赛，我们每秒钟对篮球场拍一张快照。$10^{-13}$ 的概率相当于看到除了*一张*快照外，所有快照都显示球在球场的同一半。这确实是一个极不可能发生的事件。

## 7.5 练习

**7.1. 相对视角。** 相对论就是从不同的视角观察和关联事件，但使用相同的定律和定义。在第 7.1.2 节中，我们从 Stacy 的视角讨论了时间和空间（图 7.1）。这里，我们从 Moe 的视角来探讨它。

### 7.2. 一个思想实验：激光标记。

由于在正常情况下，相对论效应变得显著所需的高速难以达到，我们常常依赖思想实验来考察相对论情景。我们考虑这样一个情景，涉及第7.1.1节中提到的站台上的Stacy和以速度$v$运动的火车上的Moe。

(a) 假设在$t = 0$时，Stacy向距离$d$外的一个柱子发射一个激光脉冲。（出射的）激光脉冲在$t_1 = d/c$后击中柱子，并在$t_2 = d/c$后反射回她。因此，自然的总往返时间是$t = t_1 + t_2 = 2d/c$。从Moe的角度计算出相应的时间$t'_1$和$t'_2$。请记住：(i) 光速是相同的；(ii) 在出射行程中，柱子以$-v$的速度向脉冲运动，而在返回行程中，Stacy以$-v$的速度远离脉冲；(iii) 在Moe的参考系中，柱子的位置发生了长度收缩。比较Moe的带撇时间与Stacy的不带撇时间。哪两个构成了一对时间膨胀？

*(b) 在给定的$\beta$值下，在Moe的参考系中绘制激光脉冲、Stacy和柱子的位置随时间变化的函数图。距离和时间分别用$d$和$d/c$为单位表示。解释这三条曲线。一旦图形正确，制作一个带有滑块选择$\beta$值的交互式绘图。评论小$\beta < 0.1$和大$\beta > 0.9$时的图形。

### 7.3. 单缝衍射。

(a) 使用程序A.5.2研究单缝衍射。确保单选按钮选在单缝上。观察当你改变波长$\lambda$或缝宽$w$而保持另一个不变时，衍射图样如何变化。描述你的观察结果。对于给定的$w$，选择一个波长$\lambda$，使得在中心峰的两侧至少能观察到两个亮斑和两个暗斑（分别是最大和最小强度）。通过将鼠标指针移动到正确位置并从绘图的左下角读取数值来目视记录$x$位置，或者使用自动搜索（参见第4.5节和程序A.2.2）更准确地记录。接下来，对选定的缝宽$w$做同样的操作。

(b) 亮斑和暗斑由以下公式给出，

$$\sin \theta_{min} = m \frac{\lambda}{w}, \quad \sin \theta_{max} = (m + \frac{1}{2}) \frac{\lambda}{w}, \quad m = 1, 2, 3, \ldots \qquad (7.30)$$

将之前从7.3a部分记录的位置数据转换为角度，已知屏幕距离$h$（1米，但请检查程序以确保）。将它们与公式(7.30)中的理论值进行比较，并讨论任何差异。可选地，推导公式(7.30)中最小强度的关系。

### 7.4. 双缝干涉。

(a) 设$n$为双缝干涉中的峰数。预测如果你：(i) 增加缝间距$d$而保持波长$\lambda$和缝宽$w$不变；以及(ii) 减小$w$而保持$\lambda$和$d$不变，$n$将如何变化。使用程序A.5.2测试你的预测。解释结果。同时解释当$w$变得越来越小时，强度如何变化。

(b) 将双缝干涉中的峰数$n$量化为缝间距$d$的函数。改变$d$并计算中心衍射轮廓内的峰数。你应该修改程序A.5.2，使用程序A.2.2的方法进行自动峰计数。一旦你有五个或更多数据点，绘制$n$与$d$的关系图。趋势是线性的吗？解释。

(c) 找出双缝干涉中最小和最大强度的条件（类似于练习7.3中的公式(7.30)），用$\lambda$、$d$和$\theta$（图7.2）表示。检查它们是否与上述数据一致。

*(d) 当光源是相干的（相同波长和相同相位差）时发生干涉。模拟当涉及非相干光源时会发生什么。为此，假设波长相同，但为来自第二个缝的波添加一个随机相位。对$N$次试验的强度求和并取平均值。伪代码如下，

```
calc psi1 and psi2 from slit 1,2
set N trials
intensity = 0
for each trial:
    set random phase = 2*pi*random()
    add phase to psi2, eg e^(i phase)*psi2
    add |psi1 + psi2|^2 to intensity

avg. intensity = intensity/N
```

将代码集成到程序A.5.2的`updatefig`中。尝试不同的$N$值，如$N = 10, 20, 100$等。干涉还显著吗？解释结果。

### 7.5. 不确定性原理。

假设单缝衍射中的入射波是由具有垂直动量$p$的粒子组成的物质波。首先，计算衍射到第一最小角度（公式(7.30)）的水平动量$p_x$。动量的不确定性是其两倍，$\Delta p_x = 2|p_x|$。接下来，使用公式(7.5)，证明$\Delta x \Delta p_x$的乘积与公式(7.6)一致，其中$\Delta x = w$。

### 7.6. 盒子边界条件。

(a) 解析地将盒子边界条件公式(7.9)应用于通解公式(7.8)，并得到解公式(7.10)。

(b) 在第7.3.1节中，我们将原点选在左墙。因为坐标系的选择不应影响物理，我们现在将原点设在势阱的中心，因此范围是$-\frac{1}{2}a \le x \le \frac{1}{2}a$。新的边界条件是什么，而不是公式(7.9)？相应地修改程序A.5.3以可视化量子态。确定允许的能量和波函数。解释与旧坐标系的区别。

### 7.7. 可视化量子本征态。

直观且直接地研究不同复杂度势的量子本征态。模板程序是程序A.5.4。全程使用原子单位。

(a) 我们从文中讨论的简谐振子开始。如果弹簧常数加倍，$k = 2$，预期的本征能量是多少？现在用势$V = x^2$运行程序A.5.4。找到至少三个允许的能量，并与预期值进行比较。

(b) 让我们重新审视另一个精确已知的系统，无限深势阱。处理从$-a/2$延伸到$a/2$的对称势阱更容易，因此将$x$限制在$-\frac{1}{2}a \le x \le \frac{1}{2}a$，其中$V = 0$。设$a = 2$，所以$R = a/2 = 1$，并设置$E_{max} = 12$。运行程序以找到允许的能量。确保能量搜索范围调整正确。你找到了多少个态？将它们的值与精确结果进行比较。如果你将$a$加倍到$a = 4$，在相同的能量范围内你预测有多少个态？测试你的预测。

(c) 找出有限方势阱中的本征能量。使用与第4.4节相同的参数，并将那里用根求解器方法找到的结果与这里用波函数匹配方法找到的结果进行比较。对练习4.2中讨论的奇态做同样的操作。比较并评论两种方法的优缺点。

*(d) 现在，让我们考虑莫尔斯势，

$$V = V_0 e^{\alpha(1-x)} (e^{\alpha(1-x)} - 2).$$

$x$的范围是$x > 0$，我们可以认为$V(x \le 0) = \infty$，即原点处有一堵硬墙。莫尔斯势可用于建模分子中原子在径向方向上的相互作用。对于本练习，选择参数为$V_0 = 1$，$\alpha = \sqrt{2}$。首先，手绘莫尔斯势的草图，然后在计算机上绘制它。从势的形状来看，你期望在什么能量搜索范围内找到束缚态？接下来，扩展程序A.5.4以考虑非对称范围和相应的边界条件，$\psi(0) = \psi(\infty) = 0$。尽可能多地找到本征能量，并按比例绘制能级图。描述结果。现在更仔细地检查低激发态（最低的4或5个态）。这些态之间的能量间隔看起来是否类似于某个系统？解释。

*(e) 最后，计算具有库仑势$V = -1/x$，$x \ge 0$的氢原子的能级。如果已经开发了，使用7.7d部分的扩展代码。注意处理势在$x = 0$处的奇点（当你知道$\psi(0) = 0$时，实际上不需要$V(0)$）。此外，这个势衰减缓慢，因此使用比正常更大的上范围$R$。相应地增加网格点数以保持精度。再次，尽可能多地找到允许的态。以这种方式计算的能量实际上应该是所谓的氢原子$s$态的能量。将你的结果与氢原子的精确$s$态能量$E_n = -\frac{1}{2n^2}$进行比较。$^7$ 可选地，如果你的修改程序运行良好，尝试势的变体，例如$V = -1/x^{1+\delta}$或$V = -\exp(-\delta x)/x$，其中$\delta \ll 1$。将你的结果与$\delta = 0$的情况进行对比评论。

### 7.8. 量子比特和门。

(a) 验证公式(7.16)的左右量子比特态是归一化的并且彼此正交。

(b) 相位门定义为，

$$R(\phi) = \begin{pmatrix} 1 & 0 \\ 0 & e^{i\phi} \end{pmatrix}.$$

它可以用来给下态添加一个相位。证明(i) $R$是幺正的；以及(ii) 当应用于公式(7.15)时，我们得到一个相位，

$$R \begin{pmatrix} c_1 \\ c_2 \end{pmatrix} = \begin{pmatrix} c_1 \\ e^{i\phi} c_2 \end{pmatrix}.$$

特别注意，$R|\uparrow\rangle = |\uparrow\rangle$，且$R|\downarrow\rangle = e^{i\phi}|\downarrow\rangle$。

(c) 像许多其他门一样，哈达玛门$H$公式(7.17)可以用几何操作来解释，如旋转、反射等。假设$|\uparrow\rangle$和

$^7$ 由于三维库仑势的一个特性，由于角动量的简并，$s$态的能量与非$s$态的能量相同。

### 7.9. 量子计算机模拟。

在本练习中，我们将模拟自旋测量和随机比特的生成。

(a) 使用模拟器程序 A.5.5 计算平均自旋。运行几次，记录数值。如果需要，可以调整 N。
现在，编写一段代码，使用 sympy 模拟器（第 7.4.4.1 节）更真实地计算它。代码应与程序 A.5.5 非常相似，主循环的伪代码如下：

```
for each trial:
    create a qubit q
    apply Hadamard gate qapply(H(0)*q)
    measure the transformed qubit with measure_partial_oneshot
    add spin to sum if the outcome is the up state |0>

avg. spin = sum/N
```

(b) 平均自旋计算过程生成了一系列单量子比特的随机序列。使用 sympy 开发一段代码，生成一系列双量子比特的随机序列，例如 |00⟩、|10⟩ 等。你可以创建两个单量子比特并独立操作和测量每个，或者创建一个双量子比特并对每个连续应用哈达玛门（形成外积，参见第 7.4.4.2 节）。得到两个下旋，即 |11⟩ 的概率是多少？将你的计算与理论值进行比较。

### 7.10. 量子搜索。

量子力学的本质在于几乎所有事物都以概率的形式表述。量子搜索也不例外。接下来，我们将研究 Grover 搜索中的振幅和概率。

(a) 在 3 量子比特的 Grover 搜索中，最优迭代次数为 2（图 7.7 (2c)）。手动再执行一次迭代，找到图 7.7 (3c) 所示的振幅。检查以确保状态保持归一化。

(b) 在 Grover 搜索中，如果量子比特数量较少，找到非目标状态（即假阳性）的概率不可忽略。为了降低假阳性的可能性，我们可以再次重复搜索。参考 3 量子比特 Grover 搜索中的振幅（图 7.7 (2c)），计算在两次连续搜索中找到以下情况的概率：两次都找到目标状态；一次找到目标状态，一次找到非目标状态；两次都找到非目标状态。另一种降低假阳性可能性的方法是填充搜索列表以人为增加量子比特数量。见下一部分。

(c) 考虑一个 n = 4 量子比特的 Grover 搜索。可以处理多少个项目？预期的最优迭代次数是多少？执行一次 Grover 搜索。给出目标状态与非目标状态振幅的最终比率，以及概率。对 5 和 6 量子比特重复此过程，并验证文中给出的概率。根据你的计算机速度，将搜索推到 8 量子比特或尽可能高，因为对于较大的 n，模拟会变得非常慢（参见练习 7.11）。计算最终概率与 1 的误差。讨论它如何接近 2^{-n} 的缩放关系。

### *7.11. Grover 搜索的收敛速度。*

如文中所述，在数字计算机上模拟 Grover 搜索没有速度优势。Sympy 也不例外，因为随着量子比特数量 n > 10，它会变得越来越慢。但如果我们只对振幅和概率感兴趣，而不实际执行搜索（不费心构建和应用 Ô 和 Ŵ 变换），那么可以简单直接地完成。

Grover 算法的基本步骤仍然适用，但方式大大简化。以下是可能的伪代码，假设目标状态和非目标状态的振幅分别为 a 和 b。

```
def groveramp(n):
    let N = 2**n
    let m = int(pi*sqrt(N)/4), optimal iteration number
    initialize uniform amplitudes a=b=1/sqrt(N)
    for iterations up to m:
        flip a
        calculate avg amplitude: avg = (a + b*(N-1))/N
        boost a: a = 2*avg - a, b = 2*avg - b
    return a, b
```

编写一个程序，计算量子比特 n = 10 到 40 的振幅 a、b 和概率 a^2。检查每个 n 的归一化是否保持。

绘制概率误差 ε_n（与 1 的差值）作为 n 的函数的图。从斜率中，找出每提高一位精度所需的平均量子比特数。

## 参考文献

J. Abhijith, A. Adedoyin, J. Ambrosiano, P. Anisimov, W. Casper, 等。初学者的量子算法实现。*ACM 量子计算汇刊*，第 1–95 页，2022。URL [https://doi.org/10.1145/3517340](https://doi.org/10.1145/3517340)。

D. J. Griffiths 和 D. F. Schroeter。*量子力学导论*。（剑桥大学出版社，剑桥），第 3 版，2018。

D. McIntyre。*量子力学：范式方法*。（Pearson，Upper Saddle River, NJ），2012。

Microsoft。Quantum Katas。*Microsoft Quantum Katas 项目*，2022。URL [https://github.com/Microsoft/QuantumKatas](https://github.com/Microsoft/QuantumKatas)。

# 统计与热过程

许多过程本质上是随机的，而非确定性的，例如掷骰子或空气中尘埃粒子的运动。即便如此，随机性中常常会出现规则或统计特性。热过程是这种现象的主要来源。看似随机的原子和分子碰撞产生净热流只是众多例子中的一个。在本章中，我们讨论几个问题，包括布朗运动和热分布。

## 8.1 随机数与核衰变

模拟随机过程的第一步是需要一个随机数生成器。因为数字计算依赖于精确的数字逻辑，我们只能生成模拟真随机数某些特性的伪随机数（不同于量子计算，参见第 7 章）。
伪随机数生成的细节无需我们关心，只需知道它涉及大整数的乘法以导致溢出，而溢出的位看起来相当随机，它们被用来形成伪随机数。
基本的随机数生成器输出一个在 0 和 1 之间均匀分布的数。Python 有一个随机数模块，但 Numpy 有一个更通用和方便的随机数库。具体来说，`random()` 生成一个随机数，`random(N)` 生成一个包含 N 个随机数的数组。有时我们想要整数随机数。函数 `randint(m, n, N)` 将输出一个包含 N 个整数的数组，这些整数在 m（包含）和 n（不包含）之间。如果省略 N，它将只输出一个在 m 和 n 之间的数。

### 核衰变

让我们模拟核衰变问题，即不稳定粒子的衰变。这个问题将帮助我们熟悉随机数的使用。

核衰变从根本上由量子物理（第 7 章）支配，是一个真正的随机过程。令 N(t) 表示在时间 t 剩余的原子核数量，N(t + Δt) 表示在稍后时间 t + Δt 的数量。在时间间隔 Δt 内，一些原子核会衰变，因此剩余原子核的变化为 dN = N(t + Δt) - N(t)。因为原子核数量会减少，所以 dN 的值将是负数，即 dN < 0。

dN 取决于什么？我们预期它与两个因素成正比：N(t) 和 Δt，因为现有的原子核越多，衰变的就越多，而更大的时间间隔也意味着更大的衰变机会。因此，我们可以写出以下关系，假设 λ 为比例常数，

$$dN = -\lambda N \Delta t. \tag{8.1}$$

公式 (8.1) 中的负号确保了原子核的变化是负数。从另一个角度看这个关系，我们可以将其重写为

$$\frac{-dN}{N} = p, \quad p = \lambda \Delta t.$$

这里 p 是在该时间间隔内衰变的原子核的比例，因此我们可以将 p 解释为原子核在时间间隔 Δt 内衰变的概率。

基于这种解释，我们可以这样构建核衰变的模拟：在一个时间间隔内，对于每个剩余的原子核，我们将概率 p 与一个随机数 x 进行比较。如果 x < p，则原子核衰变，否则它存活。因为 x 在 0 和 1 之间均匀分布，从统计上看，衰变的原子核比例将等于 p。以下代码说明了核心思想，取自程序 A.6.1。

```python
In [1]: dN = 0
        for _ in range(N):
            if random() < p:
                dN = dN - 1
        N = N + dN
```

图 8.1 显示了来自程序 A.6.1 的核衰变模拟结果。线性刻度显示 N 随时间减少。虽然根据公式 (8.1) 预期是指数衰减，但在完全线性刻度上并不明显。为了验证，我们在半对数刻度上绘制数据（图 8.1，右）。它在大部分区域显示为一条直线，证实了它确实是指数衰减。

数据中存在散点，这是由于统计涨落造成的。在半对数刻度上，散点在接近末端时更大，正如预期的那样，因为较小的 N 意味着较大的相对涨落。在线性刻度上，由于大数占主导，接近末端的散点几乎难以察觉。只有在对数刻度上，小数和大数都

## 8.2 布朗运动

你可能见过一滴食用色素在水中扩散，或者少量细粉末在鱼缸中快速散开的情景。实际上，肉眼错过了许多重要细节。如果我们能通过显微镜以慢动作观察这一过程，就会看到粒子随机运动，并频繁地执行急促、突然的加速，仿佛被一股无形的力量踢了一脚。液体中微小宏观粒子的运动被称为布朗运动，这在生物物理系统中经常被观察到。布朗运动的重要性远不止于物理学或生物学，它在数学、金融以及相关的随机模型中都有应用。这里我们的目标是通过模拟（无需昂贵设备）来理解布朗运动。

### 8.2.1 随机踢力模型

让我们从作用在粒子上的力开始，建立一个布朗运动模型。浸没在水中的粒子与大量水分子相互作用（假设重力与浮力平衡），因此逐一处理每个粒子-分子相互作用实际上是不可能的。相反，我们应该考虑集体或统计效应。

第一个效应是粘性力，$F_d = -b_1 \mathbf{v}$，类似于线性阻力方程 (5.12)。由于布朗运动中速度很小，二次阻力可以安全地忽略。

第二个效应是随机快速运动的水分子带来的突然踢力。对这些突然踢力建模并非易事。在任何模型中，我们都希望它尽可能简单，只要它包含使模型有用的基本物理要素。本着这种精神，我们将假设踢力周期性发生。此外，每次踢力传递一定的冲量，使得速度发生突然变化 $\Delta \mathbf{v}$。

在这样的模型下，粒子将在踢力之间在粘性力作用下运动。运动方程为：

$$\frac{d\mathbf{x}}{dt} = \mathbf{v}, \quad \frac{d\mathbf{v}}{dt} = -b\mathbf{v}, \quad (\text{踢力之间}) \tag{8.2}$$

其中 $b = b_1/m$。根据初始位置和速度 $\mathbf{r}_0$ 和 $\mathbf{v}_0$，解为：

$$\mathbf{v} = \mathbf{v}_0 \exp(-bt), \quad \mathbf{r} = \mathbf{r}_0 + \frac{\mathbf{v}_0}{b}[1 - \exp(-bt)]. \tag{8.3}$$

如果 $\Delta t$ 是踢力之间的时间间隔，速度将在间隔内指数衰减至 $\mathbf{v}_0 \exp(-b\Delta t)$，然后在下一个间隔开始时因踢力而改变 $\Delta \mathbf{v}$。因此，我们可以将运动视为如下离散映射。令 $\mathbf{r}_n$ 和 $\mathbf{v}_n$ 分别表示当前间隔开始时的位置和速度，它们在下一个间隔开始时（踢力之后）的值为：

$$\mathbf{r}_{n+1} = \mathbf{r}_n + \frac{\mathbf{v}_n}{b}[1 - \exp(-b\Delta t)] \quad \mathbf{v}_{n+1} = \mathbf{v}_n \exp(-b\Delta t) + \Delta \mathbf{v}. \tag{8.4}$$

我们可以使用方程 (8.4) 一次一个间隔地向前推进，每一对 $(\mathbf{r}_{n+1}, \mathbf{v}_{n+1})$ 作为下一个间隔的初始条件，依此类推。

### 8.2.2 空间和时间演化

既然我们已经建立了一个布朗运动模型，考虑到它的简单性，它是如何工作的呢？模拟程序 A.6.2 在二维中实现了方程 (8.4) 的方法，结果如图 8.2 所示。所有试验粒子都从原点静止释放。它们向外扩散，并在不同时间形成不同大小的簇。

为了保持简单，假设冲量 $\Delta \mathbf{v}$ 的大小恒定但方向随机。这是通过随机选择一个角度 $\varphi$（在 $[0, 2\pi]$ 之间），并计算冲量为 $\Delta \mathbf{v} = |\Delta \mathbf{v}|(\cos \varphi \hat{i} + \sin \varphi \hat{j})$ 来实现的。模拟向前运行一步，施加一个随机冲量，然后重复。基于这种随机抽样的过程称为蒙特卡洛方法或模拟。蒙特卡洛方法通过将问题分解为简单、基本的规则来处理问题；然后通过适当的抽样重复应用这些规则，以统计方式构建可能结果的解决方案。这种方法是科学计算中的宝贵工具，尤其是在解决其他方法难以处理的复杂问题时。它的方法也反映了复杂系统如何从简单规则构建（第 9 章）。

**图 8.2** 不同时间的布朗粒子簇：接近开始时（左，50 步）、中间时间（中，250 步）和较长时间（右，500 步）。试验粒子数量为 500

图 8.2 显示粒子几乎均匀地向各个方向扩散。除了涨落外，由于随机运动，粒子的平均位置预期为零。然而，扩散速率（簇大小的增长）在开始时要快得多，在较长时间后显著减慢。从观看程序 A.6.2 的动画可以更清楚地看到这一点。

扩散速率与簇大小的增长率有关。我们如何表征大小？由于平均位置为零，我们需要考虑下一个矩，即位置平方的平均值，也就是平均距离平方，作为簇大小的度量。我们也可以从程序 A.6.2 获得此信息。我们将计算留作练习（见练习 8.1），并在图 8.3 中显示结果。

平均位置平方 $\langle \mathbf{r}^2 \rangle$ 显示在对数-对数坐标图上（图 8.3，左）。大致有三个区域。第一个区域从零开始，在开始时迅速增加。

**图 8.3** 平均距离平方（左）和平均速度平方（右）随时间的变化。试验粒子数量为 500。点划线和虚线用于显示各自区域的近似斜率

然后在中间时间 $t \sim 5 \times 10^1$ 附近有一个弯曲的膝部结构，我们称之为过渡区域。在膝部之后的较长时间，增加速率变慢。

绘制在第一个和最后一个区域上的直线显示了各自区域的近似斜率，因为对数-对数图可以揭示数据中的幂律标度（如果 $y = cx^k$，那么 $\log y = \log c + k \log x$，其中 $k$ 是对数-对数图上的斜率）。在第一个区域，时间在 $[10^0, 10^1]$ 之间增加一个数量级，对应于 $\langle \mathbf{r}^2 \rangle$ 增加两个数量级，因此斜率为 2。这意味着

$$\langle \mathbf{r}^2 \rangle \propto t^2, \quad \text{或} \quad r_{rms} = \sqrt{\langle \mathbf{r}^2 \rangle} \propto t. \quad (\text{过渡前}) \tag{8.5}$$

这表明簇大小 $r_{rms}$ 最初随时间线性增长。

在过渡区域之后，增加速率再次显示出幂律。现在时间在 $[10^2, 10^3]$ 之间增加一个数量级，导致 $\langle \mathbf{r}^2 \rangle$ 增加一个数量级，这是一种比例关系，如：

$$\langle \mathbf{r}^2 \rangle \propto t, \quad \text{或} \quad r_{rms} = \sqrt{\langle \mathbf{r}^2 \rangle} \propto \sqrt{t}. \quad (\text{过渡后}) \tag{8.6}$$

比较方程 (8.5) 和 (8.6)，我们发现初始速率远大于最终速率。要使 $r_{rms}$ 大小加倍，在过渡前时间间隔也需要加倍，但在过渡后必须是 4 倍长。后者是随机扩展（包括扩散）中普遍存在的长时间行为。

我们现在将讨论转向平均速度平方 $\langle \mathbf{v}^2 \rangle$（图 8.3，右）。它也有三个区域：一个初始快速上升区域、一个相对急剧的过渡和一个平坦的过渡后区域。与 $\langle \mathbf{r}^2 \rangle$ 类似，过渡前区域遵循幂律，但幂次接近 1，所以 $\langle \mathbf{v}^2 \rangle \propto t$。我们可以从接收到的冲量角度来理解这个标度律。最初速度非常小，因此我们可以忽略粘性力，只关注踢力。经过 $n$ 次踢力后，速度是所有踢力的总和 $\mathbf{v} = \sum_i \Delta \mathbf{v}_i$。速度平方由下式给出：

$$v^2 = \mathbf{v} \cdot \mathbf{v} = \sum_{i,j} \Delta \mathbf{v}_i \cdot \Delta \mathbf{v}_j = \sum_i \Delta \mathbf{v}_i^2 + \sum_{i \neq j} \Delta \mathbf{v}_i \cdot \Delta \mathbf{v}_j. \tag{8.7}$$

因为在我们的模型中假设每次冲量的大小相同，$|\Delta \mathbf{v}_i| = |\Delta \mathbf{v}|$，平方项的总和为 $|\Delta \mathbf{v}|^2 \times n$。交叉项的总和平均为零，因为冲量方向是随机的。因此，在初始区域我们有 $\langle \mathbf{v}^2 \rangle \propto n \propto t$。

在过渡后区域，速度增加到粘性力方程 (8.2) 不能忽略的程度。踢力带来的增益与粘性造成的损失在平均上平衡，因此平均速度平方保持平坦，除了统计涨落（练习 8.1）。

总的来说，尽管模型简单有限，但它在再现布朗运动的物理特性方面效果惊人地好，更重要的是，帮助我们获得对该现象的洞察和更深入的理解。

## 8.3 热平衡

在上一节中，我们将布朗粒子与液体（体相）中的原子分开处理。但在大多数热系统中，正是原子或分子之间的相互作用决定了体材料的热学性质。本节我们将讨论在一个简化模型中，热能交换、热平衡以及平衡分布的模拟。我们将探讨这些微观相互作用如何影响宏观性质。

### 8.3.1 一个热相互作用模型

将一个通用的热系统想象成由同种原子（或分子）构成会很有帮助。我们可以设想这些原子相互作用，在发生相互作用（例如碰撞或振动）时交换能量。为了简化，我们可以将原子想象成滚动的小球，携带整数单位的能量。当它们相互接触时，要么获得一个单位的能量，要么失去一个单位的能量（离散的能级，这是量子力学的结果，见第7章）。

作为一个热模型，考虑一个由 $N$ 个原子组成的热孤立系统，每个原子携带离散的能量，但总能量是恒定的。原子能拥有的最低能量为零，没有上限。系统中的任何一对原子都可以相互作用。当相互作用发生时，一个原子可以从另一个原子获得一个单位的能量，或者失去一个单位的能量给另一个原子。获得或失去能量的概率是相等的。这被称为统计假设原理。它指出，系统所有与其外部性质一致的内部构型都是等概率可及的。在这个模型中，构型是指能量在原子间分配的可能方式，而外部性质是总能量。如此描述的模型是一个完全平等、能量均分的模型。它也被称为爱因斯坦固体。

如果所有原子开始时具有相同的能量，并且相互作用的规则是平等的，不偏袒任何特定的原子，我们预期会得到什么结果？经过一些相互作用后，每个原子最终会拥有大致相等的能量，还是其他情况？（另见练习8.2。）现在是我们暂停一下，思考这个问题并做出预测（并写下来）的好时机。让我们接下来找出答案。

### 8.3.2 热能分布

我们现在考虑对爱因斯坦固体进行蒙特卡洛模拟。我们假设该固体有 $N$ 个原子，并且是热孤立的。相互作用仅发生在系统内的原子之间，其总能量守恒。我们可以用一个大小为 $N$ 的列表（数组）来表示这些原子。列表中第 $n$ 个元素的（整数）值给出了原子 $n$ 的能量。我们可以初始化该列表，然后随机遍历元素对 $(i, j)$，通过将元素 $i$ 加1、元素 $j$ 减1来交换一个单位的能量。该模型在程序 A.6.3 中实现。

通过仅跟踪 $N$ 个粒子来计算任何系统的热学性质，这似乎不太现实，因为无论数字计算机上允许的 $N$ 是多少，与实际拥有庞大数量粒子的热系统相比，它都微不足道。事实上，正是由于这个原因，我们在处理布朗运动（第8.2节）中体相背景（液体）的影响时，特意避免了处理每一个粒子-分子的相互作用。相反，我们只考虑了液体的统计效应，即粘度。正如我们将看到的，如果我们以具有统计意义的方式谨慎地进行模拟，这种方法是可行的。

现在，我们准备从相互作用次数（即时间）的角度来观察能量分布。图8.4展示了模拟程序 A.6.3 的结果。原子（$N = 256$）被排列成一个方格晶格以便于可视化，每个晶格点代表一个原子，其颜色表示它所拥有的能量。

所有原子被初始化为相同的能量。在早期阶段（图8.4，左），发生的相互作用还不多，能量的变化可见但不显著。大多数晶格点处于低能量状态，呈蓝色。在中间阶段（图8.4，中），情况发生了很大变化，我们看到能量变化很大，一些高能量的明亮晶格点开始出现，同时也有中等能量的晶格点。仍然有许多低能量的较暗晶格点。

在最后阶段（图8.4，右），经过更多相互作用后，高能量晶格点比早期多了，但它们的数量被中低能量晶格点所掩盖。事实上，后者仍然主导着晶格。画面是，有少数原子拥有大量能量（256个中的6或7个），但绝大多数原子现在的能量比开始时要少。因此，基于能量均分规则，创造了一个“有产者”与“无产者”的阶级分化。（你的预测是什么？）

![图 8.4](img/f1671fe7c516baaaeeac46d2008a280d_191_0.png)

**图 8.4** 固体（$N = 16 \times 16$）在不同时间的蒙特卡洛模拟能量分布：接近开始时（左），中间时间（中），以及长时间后（右）。最初所有原子具有相同的10个单位能量。

继续进行更多的相互作用和能量交换并不会显著改变最后阶段的分布。高能量的原子可能不同（明亮晶格点的位置会改变），低能量的原子可能获得更多能量，但它们的相对数量没有显著变化。我们说系统已达到平衡。

#### 玻尔兹曼分布

在定性讨论了能量分布之后，我们现在希望对其进行定量描述。具体来说，具有特定能量的原子数量与总粒子数 $N$ 的确切比率或概率是多少？

设 $c_n$ 为能量为 $E_n$ 的原子计数，则 $P_n \equiv P(E_n) = c_n/N$ 等于找到一个能量为 $E_n$ 的原子的概率。可以对模拟程序 A.6.3 进行轻微修改，以统计具有特定能量的原子数量（见练习8.3或程序 A.6.4）。经过多次相互作用后，系统大概处于平衡状态，计算出的概率如图8.5所示。

在能量范围 [0, 10] 内，概率变化了3个数量级，因此出于与图8.1之后讨论的类似原因，结果绘制在半对数坐标上。除了末端的散点外，大多数数据点整齐地落在一条直线上，表明是指数分布，

$$P(E_n) = \exp(-\beta E_n) \quad \text{(玻尔兹曼分布)} \qquad (8.8)$$

方程 (8.8) 是著名的玻尔兹曼分布，是统计力学的基础。它可以使用统计假设原理严格推导出来，其中 $\beta = 1/kT$，$k$ 是玻尔兹曼常数，$T$ 是绝对温度。值得注意的是，我们这个微小的模型能够如此精确地展示玻尔兹曼分布。这部分是因为原子是以具有统计意义的方式采样的，也因为玻尔兹曼分布纯粹是基于统计假设的概率陈述，与相互作用的性质无关。

![图 8.5](img/f1671fe7c516baaaeeac46d2008a280d_192_0.png)

**图 8.5** 平衡状态下固体中原子能量的概率函数，对应于图8.4的长时间极限。它被归一化为在 $n = 0$ 时为1。直线代表指数分布 $\exp(-\beta n)$，其中 $\beta = \ln 2$。

图8.5中的斜率由参数 $\beta$ 决定。图8.5中使用方程 (8.8) 绘制了一条直线，我们发现 $\beta = \ln 2$ 最能拟合数据。在我们的固体模型中，$kT$ 取决于原子的平均能量，在模拟中被设定为1。在其他地方可以证明，这导致 $kT = 1/\ln 2$ 能量单位，因此 $\beta = 1/kT = \ln 2$ 给出了最佳拟合（练习8.3）。

#### 通向平衡的驱动力：熵

上述模拟和结果表明，固体从初始的均匀能量分布演变为以玻尔兹曼分布为特征的非常不均匀的平衡分布。所谓平衡，我们是指固体已达到一种状态，在该状态下，玻尔兹曼分布在统计涨落内保持不变。

我们可以问一个问题：反过来可能吗？也就是说，系统是否会自发地在某个时刻回到其初始的均匀构型？根据前面陈述的统计假设原理，每一个可及的状态都是等概率的，而均匀构型是一个可及的状态。所以从这个意义上说，这是可能的。但这可能吗？不太可能。即使对于我们这个非常小的固体，考虑到众多的可能构型，其概率也会小到实际上不可能发生。宇宙中没有足够的时间让逆转发生。我们稍后会回到这一点。

现在，如果热过程是不可逆的（没有外部干扰），是什么驱使系统走向平衡？我们如何确定平衡已经建立？线索在于熵，这是统计力学中一个物理上可测量的量（见练习8.6）。熵可以通过不同但等效的方式计算，其中一种由以下表达式给出（见 Blundell and Blundell (2010)），

$$S = -k \sum P_n \ln P_n, \quad (\text{熵}) \qquad (8.9)$$

其中 $P_n$ 是系统处于状态 $n$ 的概率（另一种定义见练习8.4）。

对于我们这个固体模型，概率可以从玻尔兹曼分布方程 (8.8) 中获取，方程 (8.9) 将便于从模拟中计算熵。顺便提一下，缩放熵 $s = S/k$ 在统计力学之外被定义为信息熵。像初始状态那样的均匀分布意味着零熵，因为一个状态具有单位概率，而所有其他状态的概率为零。

图8.6显示了从程序 A.6.4 获得的原子熵随迭代次数（即时间）的变化。它绘制在半对数水平坐标上，因为熵在开始时变化很快，但在结束时变化非常缓慢。半对数坐标同样强调了两端。

熵从零开始，因为 $P_0 = 1$ 且 $P_{n \neq 0} = 0$，所以如前所述，初始状态不传达任何信息。一旦相互作用开始发生，熵就迅速上升。之后，它在接近结束时缓慢趋于平缓，达到一个平台值，并且不

### 8.4 伊辛模型

在布朗运动（第8.2节）和刚刚讨论的固体模型中，原子彼此独立。它们各自获得或失去能量，与其他原子的状态无关。然而，存在一些系统，其中的粒子相互依赖（或耦合），一个粒子的状态会影响其他粒子。例如，在磁体中，邻近铁原子的磁偶极子会自发地沿相同方向排列，即使在没有外部磁场的情况下，也会产生非零磁化强度，称为铁磁性。我们将讨论这种称为伊辛模型的耦合系统的模拟，并探索其热行为和性质。

### 8.4.1 自旋链

当原子像在晶格中那样彼此相邻放置时，电子云（量子波函数，见第7章）可以相互重叠。通常，这种重叠会导致能量差异，具体取决于原子的取向：如果它们平行或反平行排列，则电子能量会更高或更低，反之亦然（导致净排斥或吸引，称为交换能）。这种相互作用的细节可能相当复杂，我们无需深究。

出于我们的目的，我们可以将原子视为排列在一维链中的自旋（如电子、质子等粒子的基本属性，见图8.7）。令 $s_i$ 表示第 $i$ 个原子的自旋。为简化起见，我们假设每个自旋只能指向上或下，因此 $s_i = 1$（上）或 $s_i = -1$（下）。任意两个自旋之间依赖于取向的相互作用能可以写为

$$E_{i,j} = -\epsilon s_i s_j, \quad (8.10)$$

其中 $\epsilon$ 是成对能量（耦合）。如果 $\epsilon > 0$，相互作用有利于平行自旋（铁磁性）。在我们的讨论中，我们假设 $\epsilon > 0$，并将其视为能量的基本单位。可以理解，能量和温度 $kT$ 均以此单位表示。负的 $\epsilon < 0$ 也是可能的，此时反平行自旋更受青睐（反铁磁性，练习8.7）。

尽管所有自旋对都可以相互作用，但伊辛模型假设只有最近邻相互作用，忽略了微弱的长程相互作用。我们可以将一维伊辛模型的总能量表示为相邻自旋对之和

$$E = \sum_i E_{i,i+1} = -\sum_{i=1}^N s_i s_{i+1}. \quad (\text{以 } \epsilon \text{ 为单位}) \quad (8.11)$$

我们遇到一个问题，因为 $s_{N+1}$ 不存在。与其直接忽略这一项，更好的方法是使用所谓的周期性边界条件，

$$s_{N+1} = s_1. \quad (\text{自旋环}) \quad (8.12)$$

我们可以将公式 (8.12) 想象成一条弯曲成环的自旋链，因此没有起点或终点，也没有未配对的自旋。在这种情况下，周期性边界条件可以最小化有限尺寸效应，但它们在其他模拟（如波动，见练习6.7）中也很有用。

总能量 $E$ 的变化范围可以从 $-N$（完全对齐）到零（随机对齐）。如果所有自旋同时反转 $s_i = -s_i$，总能量将不会改变。这是因为在没有外场的情况下，没有优先的方向。

### 8.4.2 蒙特卡洛模拟

内部相互作用不会改变自旋链的宏观性质，如能量或磁化强度。要产生这种变化，它必须与外部环境进行热接触。假设环境很大（通常称为热浴），因此在与伊辛系统交换能量时，其温度保持不变。

让我们想象一个自旋链与温度为 $T$ 的热浴进行热接触。能量可以通过碰撞或振动交换，但正如在固体模型中所见，具体机制并不重要。就像固体模型中的原子（第8.3.1节）一样，自旋会翻转以反映吸收或释放的能量，从而驱动伊辛系统趋向平衡。

直观上，我们预期如果系统的能量（公式 (8.11)）太低，它倾向于从热浴吸收能量，导致自旋反平行排列以存储增加的能量。然而，如果能量太高，它将倾向于向热浴释放能量，导致自旋翻转为平行排列。这些自旋翻转将持续进行，直到系统在足够时间后达到平衡。之后，随机翻转仍可能发生，但平均而言，平行和反平行翻转会相互抵消。最终，系统预计会遵循玻尔兹曼分布（公式 (8.8)），能量和磁化强度围绕平衡值波动。

我们面临的问题是：我们如何在模拟中实现这一过程？回顾固体模型（第8.3.1节），原子随机地相互交换能量，玻尔兹曼分布自然产生。我们可以尝试在这里做同样的事情，但由于伊辛链是与热浴交换能量，而不是与另一条伊辛链交换，因此这个过程不能完全随机。如果是随机的，系统将以相等的概率获得或失去能量，因为热浴对吸收或释放的能量是无动于衷的。伊辛链将永远无法达到我们直观预期的平衡。需要施加适当的偏置。

事实证明，一种称为梅特罗波利斯算法（见 Metropolis 等人 (1953)）的方法正是这里所需要的。它施加适当的偏置，有效地推动系统趋向平衡。以伊辛模型为例，偏置按以下方式应用（见 Gould 和 Tobochnik (2021)）。从给定的构型开始，随机选择一个自旋进行试翻转。令 $\Delta E$ 为翻转引起的能量差。如果翻转导致能量降低，即 $\Delta E < 0$，则接受试翻转。然而，如果试翻转导致能量升高，$\Delta E > 0$，则不会直接拒绝。相反，它根据公式 (8.8) 以概率 $\exp(-\Delta E / kT)$ 被接受。

完全接受 $\Delta E < 0$ 的试翻转的原因是，低能态在玻尔兹曼分布中占主导地位（图8.5）。另一方面，高于平均值的能量在热力学上仍然是可能的，尽管概率大大降低，因此接受一些 $\Delta E > 0$ 的试翻转与玻尔兹曼分布一致。这也将确保热涨落能够发生。

梅特罗波利斯方法在程序 A.6.5 中使用，并在图8.7中显示了几个温度点的选择构型。模拟的核心是由于试翻转而高效计算能量差 $\Delta E$ 的方法。因为单次翻转只影响与最近邻的能量，所以可以高效地找到 $\Delta E$，而无需对公式 (8.11) 中的所有自旋对求和。

假设自旋 $s_n$ 要进行试翻转。翻转前，其左右邻居的残余能量为 $-s_{n-1}s_n - s_n s_{n+1}$。试翻转 $s_n \rightarrow -s_n$ 后，残余能量恰好是其相反数，因此净能量变化是后者的两倍，

### 8.4 伊辛模型

![](img/f1671fe7c516baaaeeac46d2008a280d_197_0.png)

图 8.7 伊辛链（$N = 32$）在从低温到高温的选定点处的状态。每个构型都显示了总能量。如果所有自旋同时反转，能量将保持不变，因为没有优先方向。这里理解为能量 $E$ 和温度 $kT$ 均以表征成对相互作用能的基本（任意）单位 $\epsilon$ 表示。

$$\Delta E = 2s_n(s_{n-1} + s_{n+1}).$$ (8.13)

如果最近邻是反平行的，则没有能量变化。当尝试翻转使自旋与最近邻平行时，发生最负的变化（$\Delta E = -4$）。相反的情况导致最正的变化（$\Delta E = 4$）。

根据公式 (8.13)，Metropolis 方法可总结如下：随机选择一个自旋 $n$ 并计算 $\Delta E$；如果 $\Delta E \le 0$，则接受翻转，否则以概率 $\exp(-\Delta E/kT)$ 接受翻转。一旦接受，就更新自旋状态。以下是取自程序 A.6.5 的部分代码。

```python
accept = False
if (dE <= 0.0): accept = True   # flip if dE<0
else:
    p = np.exp(-dE/kT)          # else flip with exp(-dE/kT)
    if (random() < p): accept = True
if accept:                      # actual flip
    E = E + dE
    spin[n] = -spin[n]
```

将伊辛链表示为列表（数组）`spin` 并对其进行操作是很方便的。每个元素的可能值为 $\pm 1$。变量 `kT` 和 `E` 分别是当前状态的温度和能量。第一个 if 块根据 Metropolis 算法决定是否接受尝试翻转，第二个 if 块在接受时执行翻转。

请注意，在程序 A.6.5 中，使用 $kT$ 而不是 $T$ 本身更为方便，因为它具有能量的量纲，可以用能量单位 $\epsilon$（公式 (8.10)）表示，因此它是一个纯数字，就像 $E$ 一样。另一个原因是，在热模拟中，总是可以将能量和温度配对为 $E/kT$（或 $\epsilon/kT$）的比值。在给定的物理系统中，能量和温度尺度本质上是相互关联的。

图 8.7 中的结果是每个温度下平衡后的快照，该温度由模拟中的滑块控制。重要的是在温度变化后进行多次迭代后再对系统进行采样，以确保达到平衡。即便如此，考虑到系统大小（本例中使用 1000）和热涨落，平均值（如能量）应在足够多的采样次数上计算。快照显示了从低温（$kT = 0.5$）下的完美自旋排列到高温（$kT = 8$）下完全随机排列（上下自旋相等）的转变。中间温度（$kT = 2$ 和 4）的两个构型具有相似的上下自旋比例，但畴尺寸不同，导致畴边界处有更多的反平行自旋，并且随着温度升高，能量差异很大。

运行模拟，我们可以观察到，一旦在低温下达到完美排列，它就非常稳定。自旋从该构型翻转出去的概率非常低，因为根据公式 (8.13)，能量代价很高。例如，如果一个自旋在 $kT = 0.5$ 时翻转，能量差将是 $\Delta E = 4$，接受概率为 $\exp(-\Delta E/kT) \sim 3 \times 10^{-4}$，非常罕见。

似乎在低温下由于完美排列，完全磁化（平均自旋为 1）是可能的。但这是误导性的。如果我们升高温度，完美排列将被破坏。如果我们随后再次降低温度，完美排列会发生，但不能确定方向会像图 8.7 所示那样向下。从统计上看，它向上或向下的机会相等，因此一维伊辛模型的净磁化强度实际上为零。$^1$ 事实证明，由于没有外场，这在任何温度下都成立（见练习 8.5）。

图 8.8 显示了在更大温度范围内的平均能量。结果来自程序 A.6.5 的修改版，该版本计算了如前所述的足够采样次数上的平衡平均值（见练习 8.5）。此外，为了减少涨落，使用了更大的伊辛链（$N = 400$）。

与前面讨论的零磁化强度相反，平均能量在三个温度区间表现出不同的行为。由于这些区间覆盖了很大的温度范围，图 8.8 绘制在半对数温度标度上。在低温区间，它是平坦的，并且每个自旋接近 $-1$，这是由于之前看到的所有自旋完美排列（图 8.7）。在中间温度有一个转变区间，平均能量随着温度升高而迅速上升，对应于具有反平行自旋的较小畴的形成（图 8.7）。在最后的高温区间，能量非常缓慢地增加趋向于零。

我们注意到几个相关的要点以供进一步探索。首先，一个我们尚未讨论的重要性质是热容，定义为能量变化与温度变化的比值。简单地说，它是能量作为温度函数的斜率，是衡量将系统温度升高一定量所需能量的指标。从图 8.8 我们可以看出，热容在低温和高温下都为零，并在中间区间的某处达到峰值。我们将其探索留给练习 8.5。第二个有趣的点是伊辛模型的熵。我们不是从公式计算它，而是在练习 8.6 中讨论一种从进入系统的热能“测量”熵的方法。最后，我们之前提到了反铁磁性，这是由于当成对耦合为负 $\epsilon < 0$ 时自旋的反平行排列。在这种情况下，所谓的交错磁化强度是衡量有序性的有用指标。其他有趣的性质可以在练习 8.7 中进一步研究。

> $^1$ 一维伊辛模型的简单性使其成为研究非平凡热性质的理想系统。但它的局限性在于该模型不表现出相变，即在临界温度以下发生完全磁化的突发现象。然而，二维伊辛模型确实表现出相变（见 Schroeder (2021)）。

## 8.5 能量平衡与全球变暖

我们已经讨论了几个与称为热浴的大环境交换能量的热模型。其中最大的热浴是地球，它是包括人类在内的所有生物的母亲。地球在白天被太阳加热，多余的热量主要在夜间辐射回太空。需要一种微妙的平衡来维持一个适宜居住的环境。

然而，自工业革命以来，这种平衡一直并且仍在被打破。大气中温室气体（主要是 CO₂）的含量急剧增加，阻碍了多余热量辐射回太空。这导致地球表面温度上升，即全球变暖，导致冰盖融化、极端天气和海平面上升，对人类构成生存威胁。截至本文撰写时，据报道，2022 年 3 月下旬，南极和北极的温度分别达到了前所未有的极端值，比正常水平高出 40 °C 和 30 °C，并且是同时发生的。

科学证据表明，相对于数万年发生的自然周期，人为造成的全球变暖速度惊人。从图 8.9 所示的温度变化数据可以明显看出这一点。比较的基准是 1850 年。1850 年之前的数据来自科学建模和重建的组合。1850 年之后的数据来自观测数据和记录。在过去的 2000 年里，温度在零附近波动，直到大约 1920 年，当时开始了当前持续的急剧上升，并且仍在继续。图 8.9 中的对数和线性时间标度都突显了这种突然的上升。目前，相对于工业化前时代，温度上升了 1.1 °C。唯恐有人认为这在抽象意义上是一个小的升温，它代表了地球表面能量的巨大增加（见下文），足以影响甚至改变已确立的全球环流模式，导致更频繁的极端天气事件，并引发灾难性的气候变化，除非立即采取全球协调行动。过去一个世纪的急剧上升伴随着大气中二氧化碳（CO₂）浓度的同样急剧上升（此处未显示；最新测量数据见 NASA (2022)），并且无法用科学已知的自然发生的现象来解释。

上升发生的时间很短，在人类历史上只是短暂的一瞬，在地球历史上更是如此。事实上，最近的一项研究表明（见 Miller (2022)）“在过去的 24000 年中，地球从未像今天这样温暖，也从未像今天这样变暖得如此之快。”由于人为活动排放的温室气体，更多的热量被截留，大大加速了变暖的速度。

### 能量平衡

地球表面能量平衡的物理原理被广泛理解，尽管一些精确细节仍在科学研究中。到达地球的太阳光能以许多不同的形式传递，包括：直接反射回太空、加热表面（主要是海洋）、水的蒸发、通过激发或吸收

![](img/f1671fe7c516baaaeeac46d2008a280d_199_0.png)

![](img/f1671fe7c516baaaeeac46d2008a280d_200_0.png)

图 8.9 IPCC 关于地球表面温度随时间变化的数据，相对于 1850 年的温度。在上图中，时间轴是对数标度。下图中的虚线和点划线分别表示 1850 年和 2016 年（数据可用的最后一年）。1850 年至 2016 年之间的红色曲线是为了强调。当前的急剧上升实际上始于大约 1920 年，仅仅一个世纪前，距离 1850 年的参考点（虚线）70 年。箭头标记了 1760 年，工业革命的开始。相对于工业化前时代，当前的温度上升了 1.1 °C。来源：IPCC 数据集，参考文献 Gillett et al. (2021)

大气分子、光合作用、热辐射、温室效应捕获等等（参见 Trenberth 等人 (2009)）。所有这些机制有效地达到了热平衡，使地球表面温度维持在 $T$。

在热物理学中，温度为 $T$ 的物体会辐射热能，这被称为黑体辐射，它由连续的电磁波组成，其峰值频率与温度 $T$ 成正比，由维恩位移定律给出（参见第 3.3 节、练习 3.4，另见 Gould 和 Tobochnik (2021)）。太阳就是这样一种黑体源，在可见光光谱中辐射热能，尽管还有其他来源，包括红外发射体（将手靠近脸部或一杯热饮就能证明这一事实）。

如果没有 $\text{CO}_2$ 等温室气体的存在，地球的黑体辐射本会不受阻碍地逃逸到太空。$\text{CO}_2$ 是一种吸热温室气体，这一点在物理上已被充分理解。通常，气体分子可以通过平动运动（动能）和振动运动来储存能量。$^2$ 后者对于理解温室效应至关重要。我们已经看到了像 $\text{CO}_2$ 这样的三原子分子的经典振动（参见第 6.1.3 节和公式 (6.13e)）。在分子层面，分子通过激发量子振动态（如简谐振子）来吸收能量（第 7.3.3 节）。由于其分子结构，$\text{CO}_2$ 的振动激发能对应于光学光谱红外区域中 2-15 微米（$10^{-6}$ 米）范围内的波长。这是理解温室热捕获及其在能量平衡中作用的关键。

地球在名义室温（$T \sim 300$ K）下发射的黑体辐射峰值波长约为 $\sim 10$ 微米，与 $\text{CO}_2$ 的振动激发能非常接近（参见练习 8.8）。当黑体辐射通量向外穿过大气层时，其中一部分会直接逃逸到太空。其余部分将遇到空气分子，如氧气（$\text{O}_2$）、氮气（$\text{N}_2$）、二氧化碳（$\text{CO}_2$）等。然而，$\text{O}_2$ 和 $\text{N}_2$ 的振动态处于红外区域之外，无法被激发，因此它们对来自地球的黑体辐射表现为透明。这是因为只有当光子能量与激发能匹配时才会发生量子跃迁，否则根本不会发生相互作用。

对于 $\text{CO}_2$ 和其他能够吸收红外光子的类似温室气体，情况则不同（参见 Fecht (2021)）。在吸收光子并被激发到更高的振动态后，$\text{CO}_2$ 分子会通过发射相同能量的光子衰变回较低的能级。现在，这些重新发射的光子会随机向各个方向分布，大约一半返回地球，一半射向太空。辐射重新发射回地球就是热捕获，即温室效应。没有温室效应，地球会太冷，因此存在一定量的 $\text{CO}_2$ 等温室气体对地球维持其适宜的温度是有益且必要的。

然而，当大气中温室气体浓度越来越高时，被捕获的热量增加，导致地表温度上升。

$^2$ 转动运动也可以储存能量，但它只在高得多的温度下才开启，此处不适用。

尽管热捕获估计仅占总能量交换的百分之几（参见 Trenberth 等人 (2009)），但它仍然代表了大量的多余热能，可能会破坏地球微妙的能量平衡。

### 一个说明性例子

显然，气候科学极其复杂且具有多学科性，但理解能量不平衡的基本思想和影响非常重要。我们通过一个过度简化的例子，进行一个非常粗略的描述来阐明这一思想。

海洋是地球表面最大的热汇。这是因为地球上大部分水都包含在海洋中，地球大部分被海洋覆盖，而且——最重要的是——水的热容是最大的之一。海洋表面温度的微小变化意味着大量热能的释放或吸收。因此，在我们粗略的例子中，我们假设地球表面完全被海洋覆盖。此外，我们假设海洋深度和温度均匀。任何多余的能量都假设用于加热这片水体。这些假设肯定不好，但还不至于模糊能量平衡的核心思想。

我们知道赤道处来自太阳的能量通量 $I$ 为 $I = 1300 \text{ W/m}^2$。如果我们假设阳光大致覆盖地球的横截面积 $A = \pi R^2$，其中 $R$ 是地球半径，那么在时间间隔 $\Delta t$ 内来自太阳的热量为

$$Q = I A \Delta t. \tag{8.14}$$

覆盖地球面积（$4A$）深度为 $H$ 的水的质量由下式给出

$$M = 4 A H \rho, \tag{8.15}$$

其中 $\rho = 1000 \text{ kg/m}^3$ 是水的密度。

设 $\eta$ 为被捕获热量的比例，因此多余热量为 $\eta Q$。我们称 $\eta$ 为多余系数。已知水的热容为 $C = 4182 \text{ J/kg}^\circ\text{C}$，结合公式 (8.14) 和 (8.15)，由于多余热量引起的水温变化为

$$\Delta T = \frac{\eta Q}{M C} = \frac{\eta I \Delta t}{4 H \rho C}. \tag{8.16}$$

注意面积 $A$ 被消去了。这是该例子的最终结果。

我们例子的结果公式 (8.16) 告诉我们，除非多余系数 $\eta$ 为零，否则温度将随时间线性增加。图 8.10 显示了使用可调 $\eta$ 的程序 A.6.6 的结果。假设海洋深度为 $H = 1000 \text{ m}$。当 $\eta = 0.01$ 时，即百分之一的太阳入射热量被捕获，100 年内的温度上升为 $1.2 ^\circ\text{C}$。

即使在我们例子中不切实际的假设下，温度线性上升也是不太可能的。我们知道随着全球变暖，冰盖会缩小或完全消失。

![](img/f1671fe7c516baaaeeac46d2008a280d_203_0.png)

**图 8.10** 在过度简化的例子中，被水覆盖的地球表面温度随时间的变化（见正文）。假设水深为 $H = 1000$ m。可调的多余系数为 $\eta = 0.01$，意味着百分之一的入射太阳能被捕获

这将导致次生效应，即捕获加剧，因为反射回太空的阳光减少。预计还会从裸露和变暖的地面上释放甲烷。还有其他次生效应。海洋不仅是热汇，也是重要的 $\text{CO}_2$ 汇。随着海水温度升高，更多的 $\text{CO}_2$ 将被释放到大气中，增加多余热量的捕获。由极端天气和野火引起的森林破坏（另一个碳汇）再次增加了温室气体。这些次生效应将导致非线性的，甚至是失控的温度变化。

我们在程序 A.6.6 中模拟了最低阶的非线性效应，通过一个任意因子在一个世纪内二次增长（在图 8.10 中选择为 $2 + c\eta$，其中某个因子 $c \sim [0, 10]$）。它在模拟中是可选的。与线性增长相比，二次效应在一个世纪内会使数值翻倍，或者在 $\eta = 0.01$ 时达到 $2.5 ^\circ\text{C}$。

鉴于我们例子的粗略和过度简化方面，定量数字不应被过于认真对待（另见练习 8.9）。然而，这一趋势确实说明了能量平衡的基本思想和影响。只要存在多余热量，即使 $\eta$ 很小，全球变暖也肯定会继续。即使我们能够神奇地在今天停止多余热量，海洋也需要几十年的时间才能慢慢释放其热量。然而，“亡羊补牢，为时未晚”这句格言仍然是正确的。

## 8.6 练习

**8.1. 表征布朗运动。** 我们研究布朗运动中位置和速度平方在不同时间尺度上的特征行为。

(a) 计算平均位置和速度平方，$\langle \mathbf{r}^2 \rangle$ 和 $\langle \mathbf{v}^2 \rangle$ 作为时间的函数。位置和速度已经存储在程序 A.6.2 的 Numpy 数组中，因此，它们的平方可以使用 Numpy 的向量运算高效地完成，如下所示：

```
for each iteration:
    call move()
    r_squared = np.sum(r*r)
    v_squared = np.sum(v*v)
    store both
```

实际上，每条语句都计算了所有 $N$ 个粒子的向量分量平方和。例如，位置平方是 $\langle \mathbf{r}^2 \rangle = \sum_i (x_i^2 + y_i^2)$，$\langle \mathbf{v}^2 \rangle$ 也类似。我们也可以将这些除以 $N$ 以获得每个粒子的平均值，但这并非必要，因为它只是一个恒定的比例因子，而我们这里使用的是任意单位。

将结果绘制在双对数坐标图上，如图 8.3 所示。如果我们使用每个粒子的平均值（而不是所有粒子的总和），图形会如何变化？

观察 $\langle \mathbf{r}^2 \rangle$ 曲线，你如何区分小、中、大时间区域？评论这些区域内的趋势。

*(b) 在小时间区域和大时间区域分别拟合 $\langle \mathbf{r}^2 \rangle$ 和 $\langle \mathbf{v}^2 \rangle$。线性拟合看起来合理吗？如果是，假设关系式 $y = a + bx$，其中 $y = \log\langle \mathbf{r}^2 \rangle$，$x = \log t$，并在每个区域找到最佳拟合的 $b$（参见第 4.5 节和程序 A.2.1）。将拟合线绘制在模拟结果之上。它们在视觉上匹配得如何？对 $\langle \mathbf{v}^2 \rangle$ 进行同样的操作。

(c) 假设阻力系数 $b$ 和冲量 $|\Delta \mathbf{v}|$ 将如何影响 $\langle \mathbf{r}^2 \rangle$ 和 $\langle \mathbf{v}^2 \rangle$ 的总体形状，包括斜率和整体偏移。运行模拟，分别将 $b$ 和 $|\Delta \mathbf{v}|$ 增加两倍、四倍等。将结果与你的假设进行比较，并讨论观察到的结果变化。增加 $b$ 或 $|\Delta \mathbf{v}|$ 的主要影响是什么？解释一下。

### 8.2. 一个机会游戏。

让我们玩一个机会游戏（换换口味）。游戏规则很简单。每个人开始时拥有相同数量的钱，比如 20 便士。在每一轮中，掷两次骰子随机选择两名玩家。被选中的第一名玩家要给第二名玩家一个便士。如果前者已经没钱了，则跳过这一轮，开始新的一轮。重复进行多轮。

经过多轮后，预测最可能的结果是什么：

- (a) 每个人的钱都差不多一样多
- (b) 少数玩家最终会变得富有，而大多数人会变得贫穷
- (c) 大约一半的玩家钱会变多，另一半会变少
- (d) 不确定

这个游戏让你联想到什么热力学模型？你能模拟这个游戏来找出正确答案吗？（谁能想到物理可以这么有趣！）

### 8.3. 玻尔兹曼分布。

计算玻尔兹曼分布并进行拟合，以获得爱因斯坦固体的温度。

(a) 修改程序 A.6.4 以计算玻尔兹曼分布。当固体处于平衡状态时，调用熵函数可以很容易地返回概率。为确保达到平衡，让固体单元平均至少相互作用 10 次，例如：

```
exchange(10*N)
s, pn = entropy()
```

在半对数坐标图上绘制概率分布 $P_n$，如图 8.5 所示。为了减少散点，尝试对多次采样的概率取平均值，并在采样之间允许一些相互作用。此外，如果增加固体的大小，例如 $N = 1000$ 或 $2000$，但保持平均能量相同（每个单元的初始能量），可能会获得更好的统计结果。

*(b) 将上述概率分布拟合到公式 (8.8)。最好在半对数坐标图上进行线性拟合，类似于练习 8.1b，即 $y = a - \beta n$，其中 $y = \log P_n$。将拟合的 $\beta$ 与理论值 $\ln 2$ 进行比较。绘制拟合曲线与实际分布图，并在 $n = 0$ 处对两者进行归一化。

如果系统的平均能量增加，预测玻尔兹曼分布将如何变化。$\beta$ 会变大还是变小？通过在固体初始化时将平均能量加倍来测试：

```
solid = [2]*N
```

生成玻尔兹曼分布，并重复拟合 $\beta$。将其与预期值 $\ln(3/2)$ 进行比较。

### 8.4. 时间之箭。

孤立系统中的熵倾向于增加，这可以看作是时间之箭。但是设计一台时间机器回到过去能有多难？让我们从熵的变化来估算一下。熵的另一个等价定义是路德维希·玻尔兹曼本人最初提出的，并刻在维也纳他的墓碑上：$S = k \log W$，其中 $W$（现代符号为 $\Omega$）是一个状态的可及构型数（也称为多重度）。我们可以用熵来表示 $\Omega$，即 $\Omega = \exp(S/k)$。

比值 $\Omega_f / \Omega_i = \exp(\Delta S/k)$，其中 $\Delta S = S_f - S_i$，给出了发现状态 $f$ 相对于状态 $i$ 的相对概率。
从图 8.6 所示的爱因斯坦固体的熵中，找出最终平衡态与初始均匀态之间的 $\Delta S$。确保将其乘以原子数 $N$。相对概率是多少？回到初始状态的可能性有多大？

### 8.5. 伊辛模型。

研究伊辛模型的某些性质，包括能量和磁化强度随温度的变化。以蒙特卡洛模拟程序 A.6.5 为模板。

- (a) 使用默认设置运行程序 A.6.5。通过滑块选择低温、中温和高温下的温度 $kT$。在每个点上，给予足够的时间等待自旋翻转和能量波动，使系统达到平衡。描述自旋排列及其与总能量的关系。为什么能量保持为负值？注意除最低温度外，所有温度下的能量波动。
- (b) 绘制能量随温度变化的函数图。上面看到的波动是由于自旋链非常小（$N = 32$）。为了减少波动，将链大小增加到 $N = 400$（或更高），并对多次蒙特卡洛采样 $M_c$ 取平均值。通常，$M_c$ 应满足 $M_c \ge f N$，使得每个自旋平均有 $f \gg 1$ 次机会翻转以确保平衡条件。这在低温下尤其重要，因为系统变化缓慢。该方法可以总结为：

```
def energy(E, Mc):
    sum = 0
    for iterations < Mc:    # sample energy
        E = flip(E)
        sum = sum + E
    Eavg = sum/Mc           # energy per spin
    return Eavg

kT = 0.1
N = 400
f = 40
Mc = f*N
while kT < 100:
    for iterations < Mc:    # wait for equilibrium
        E = flip(E)
    Eavg = energy(E, Mc)
    append kT and Eavg
    kT = 1.3*kT
```

在伪代码中，温度按恒定因子增加，而不是恒定增量。这样，我们可以有效地在半对数坐标图上间隔开温度。

在温度半对数坐标图上绘制能量与温度的关系图。与图 8.8 所示的结果进行比较。哪个温度范围散点最多？为什么？

- (c) 计算并绘制磁化强度（平均自旋），定义为 $M = \sum_i s_i / N = s / N$。尽管我们可以每次都执行求和，但这效率低下。相反，以与更新能量相同的方式增量更新 $M$。如果当前净自旋为 $s$，自旋翻转 $s_i \rightarrow -s_i$ 意味着 $s \rightarrow s - 2s_i$。修改 `flip` 函数如下：

```
def flip(E, s):
    ......
    if flip accepted:
        s = s - 2*spin[n]
    ......
    return E, s
```

现在以与能量相同的方式采样 $s$（和 $M$）（练习 8.5b 的一部分），对于 $kT = [0.1, 100]$。在温度半对数坐标图上绘制 $M$ 与 $kT$ 的关系图。讨论磁化强度在大温度和小温度下的行为。为什么从低温到中温波动更剧烈？尝试策略来减少它们。

- *(d) 热容定义为 $C = \Delta E / \Delta T$，即升高单位温度所需的能量。它也是 $E$ 与 $T$ 曲线的斜率。基于此定义并检查练习 8.5b 中能量-温度曲线的形状，草绘你预期的 $C$ 与 $T$ 曲线。*
看起来我们可以通过使用生成的数据对 $E$ 关于 $T$ 进行数值微分来计算热容。但由于热系统蒙特卡洛数据固有的波动，这行不通，使得数值微分毫无用处。
相反，我们使用伊辛模型的理论热容，由 $C = Nk(\epsilon/kT)^2 / \cosh^2(\epsilon/kT)$ 给出。绘制此结果并与你的预测进行比较。解释为什么 $C$ 在小温度和大温度下都趋近于零。

### 8.6. 测量熵。

我们可以从公式 (8.9) 和练习 8.4 中的两个等价定义来计算熵。作为一个物理可观测量，即使我们无法计算系统的熵，也有办法测量它。熵的变化可以通过 $\Delta S = Q/T$ 来测量，其中 $Q$ 是系统在恒定温度 $T$ 下吸收的热能。$^4$ 如果温度在过程中发生变化，则将其分成更小的区间，使得 $\Delta S = \sum_i Q_i/T_i$，其中 $T_i$ 近似恒定。

$^4$ 热能不是热物理学中的状态变量，不像系统的能量。因此，通常简单地写为 $Q$，而不是 $\Delta Q$ 或 $dQ$。

在区间 $i$ 内。如果我们从 $T \rightarrow 0$ 开始，系统通常非常有序，熵为零（或非常小），我们可以将 $\Delta S$ 视为有限温度 $T$ 下的熵。我们采用这种策略来“测量”伊辛模型的熵。我们假设伊辛模型内能的变化是由于热量进入系统所致。该过程类似于练习 8.5b 中的步骤。

```
初始化自旋链，E，kT
设置 Eold=E，kTold=kT
S = 0
while kT < 100:
    让系统达到平衡
    采样平均能量，Eavg
    dE = Eavg–Eold
    Tavg = (kT + kTold)/2
    dS = dE/Tavg
    S = S + dS
    重新设置 Eold，kTold
    kT = 1.3*kT
```

我们使用平均温度以获得更好的精度。在半对数 $kT$ 尺度上绘制熵随温度变化的函数图。讨论曲线的形状与爱因斯坦固体（图 8.6）的关系。
可选地，查找伊辛模型的精确熵（参见 Schroeder (2021)），并将其绘制在你的结果之上以评估准确性。

### *8.7. 反铁磁伊辛模型。*

反铁磁性是指自旋（磁偶极子）倾向于彼此反平行排列的倾向，因为这在能量上是有利的。为了模拟反铁磁系统，我们可以将成对耦合能设置为负值，$\epsilon < 0$，因此反铁磁伊辛模型（AIM）的能量（公式 (8.11)）为 $E = |\epsilon| \sum_i s_i s_{i+1}$。接下来我们研究这个模型。

- (a) 假设有 $N$ 个自旋，AIM 的最低能量及其对应的构型是什么？最高能量及其构型又是什么？
找出如果翻转自旋 $i$ 时的能量变化 $\Delta E$。对程序 A.6.5 进行适当的修改以模拟 AIM。通过滑块改变温度，观察低温和高温下的能量和构型。解释结果，特别是高温下的结果。能量是否曾达到上述预测的最高能量？为什么？
- (b) 计算并绘制能量随温度变化的函数图，类似于练习 8.5b。评论铁磁和反铁磁模型之间的异同。
可选地，计算熵并比较两个模型的结果。
- (c) 以标准方式计算磁化强度 $M$，并以交错方式定义为 $M_{st} = \sum_i (-1)^i s_i / N$。后者是所谓的交错磁化强度（借鉴自二维伊辛模型，其中它扮演更重要的角色）。
将结果绘制为温度的函数。比较 $M$ 和 $M_{st}$，并讨论在 $M_{st}$ 中包含 $(-1)^i$ 因子的影响。

### 8.8. 地球的峰值辐射。

使用维恩位移定律（练习 3.4）计算地球黑体辐射的峰值波长，假设表面温度为 $T = 290$ K。有时，使用波数（定义为波长的倒数 $1/\lambda$）比使用波长更方便。将结果转换为以 $\mathrm{m}^{-1}$ 和 $\mathrm{cm}^{-1}$ 为单位的波数。

### 8.9. 全球变暖。

估算全球变暖示例（第 8.5 节）中各种情景的热过剩系数 $\eta$。

- (a) 计算地球赤道处的太阳能量通量 $I$。在热物理学中，斯特藩定律将黑体的能量通量（单位面积的功率）与其温度 $T$ 关联为 $F = \sigma T^4$，其中 $\sigma = 5.7 \times 10^{-8} \mathrm{W/m^2/K^4}$。
找出必要的参数 $T$、太阳半径和到地球的距离。就我们的目的而言，$T$ 是太阳的表面温度。验证通量为 $I = 1300 \mathrm{W/m^2}$。
- (b) IPCC 目前呼吁将全球气温上升限制在比工业化前水平高 $1.5^\circ\mathrm{C}$ 以下。使用程序 A.6.6 估算如果温度从现在到本世纪中叶（即 30 年内）上升该幅度所需的 $\eta$。给出线性和非线性情况下的 $\eta$ 值。
- (c) 在我们的示例中，我们假设地球完全被海洋覆盖，而实际上覆盖率约为 70%。这将如何影响温度的变化？
修改示例并在程序 A.6.6 中引入一个变量来考虑这种部分覆盖。在线性和非线性情况下，结果变化有多大？
海洋深度是另一个我们可以调整的参数。分别将其减半和加倍。评论结果。

## 参考文献

S. J. Blundell and K. M. Blundell. *Concepts in thermal physics*. (Oxford University Press, New York), 2010.

S. Fecht. How exactly does carbon dioxide cause global warming? *Columbia Climate School: State of the Planet*, 2021. URL [https://news.climate.columbia.edu/2021/02/25/carbon-dioxide-cause-global-warming](https://news.climate.columbia.edu/2021/02/25/carbon-dioxide-cause-global-warming).

N. P. Gillett, E. Malinina, D. Kaufman, and R. Neukom. IPCC Sixth Assessment Report Data for Figure SPM.1. *IPCC Dataset*, 2021. URL [http://dx.doi.org/10.5285/76cad0b4f6f141ada1c44a4ce9e7d4bd](http://dx.doi.org/10.5285/76cad0b4f6f141ada1c44a4ce9e7d4bd).

H. Gould and J. Tobochnik. *Statistical and thermal physics with computer applications*. (Princeton University Press, Princeton, NJ), 2nd edition, 2021.

N. Metropolis, A. W. Rosenbluth, M. N. Rosenbluth, A. H. Teller, and E. Teller. Equation of state calculations by fast computing machines. *J. Chem. Phys.*, **21**:1087–1092, 1953.

J. Miller. 24,000 years of climate change, mapped. *Physics Today*, **75**:14–16, January 2022.

NASA. Carbon dioxide latest measurement. *NASA Global Climate Change: Vital Signs of the Planet*, 2022. URL [https://climate.nasa.gov/vital-signs/carbon-dioxide](https://climate.nasa.gov/vital-signs/carbon-dioxide).

D. V. Schroeder. *An introduction to thermal physics*. (Oxford University Press, Oxford), 2021.

K. E. Trenberth, J. T. Fasullo, and J. Kiehl. Earth’s global energy budget. *Bull. Am. Meteor. Soc.*, **90**:311–324, March 2009. URL [https://doi.org/10.1175/2008BAMS2634.1](https://doi.org/10.1175/2008BAMS2634.1).

# 复杂系统

*复杂系统*是相互作用的组件的集合，这些组件表现出集体行为和特性，这些行为和特性无法通过检查单个组件来显现。例子包括萤火虫的同步闪烁、人脑和全球天气模式。虽然没有对“复杂”行为的普遍定义，但复杂系统通常对初始条件非常敏感。*蝴蝶效应*——蝴蝶翅膀的扰动可能影响未来龙卷风的隐喻性概念——就是这种敏感性的体现。

在本章中，我们将看到看似简单的组件控制规则如何导致涌现的全局属性。我们将看到，混沌的、看似不可预测的系统可以是完全确定性的。我们还将使用机器学习，通过观察系统行为来推断简单的底层规则。计算和可视化是研究这些系统的理想工具，因为解析解和见解通常很难提取。

### 9.1 元胞自动机

*元胞自动机*（CA）是一个离散系统，由一个单元格网格组成，每个单元格存在于一个有限的状态集中。时间也是离散化的。从时间 $t_0$ 开始的 CA 完全由每个单元格的状态和一个规定单元格状态如何变化的更新规则指定。该规则通常基于单元格的最近邻，并同时应用于所有单元格，从而在时间 $t_0 + 1$ 产生新的构型。元胞自动机可以从一组简单的规则产生广泛的复杂行为。

### 9.1.1 康威生命游戏

康威的*生命游戏*以数学家约翰·康威命名，是一个二维二元元胞自动机，其中每个单元格要么是活的，要么是死的。单元格通常位于矩形网格中，并与其 8 个边界邻居（包括对角相邻的邻居）相互作用。更新规则大致代表了一个种群增长模型。在下一个时间步：

1. 任何有超过 3 个活邻居的活细胞死亡（过度拥挤）。
2. 任何有少于 2 个活邻居的活细胞死亡（种群不足）。
3. 任何有 2 或 3 个活邻居的活细胞保持存活（平衡）。
4. 任何有 3 个活邻居的死细胞变为活细胞（繁殖）。

尽管简单，但出现了许多复杂的模式。即使对于一个从 3 个活细胞开始的小网格，略微不同的初始条件也会产生不同的模式类型，如图 9.1 所示。第一行在 $t = 1$ 时达到*静态生命*——一种不会改变的构型。这可以通过将规则应用于每个细胞来验证：每个活细胞有 3 个活邻居（平衡），并且没有死细胞有 3 个活邻居（没有繁殖）。第二行有一个略微不同的初始构型，导致在 $t = 2$ 时网格全部变为死细胞。第三行显示了另一个初始构型，导致一个周期为 2 的*振荡器*——一种在状态之间不断振荡的构型。

对于具有随机初始条件的较大网格，演化通常以初始的混沌瞬态阶段开始，然后出现静态生命和振荡器。快照如图 9.2 所示。虽然瞬态在更新规则没有随机性的意义上是完全确定的，但 $t = 0$ 时的状态对其在 $t = 105$ 时的最终稳定构型没有任何直觉。事实上，改变一个单元格可以显著改变其时间演化（练习 9.2）。然而，大多数网格最终确实会稳定下来。练习 9.4 研究了随机网格的宏观属性和长期行为。

*飞船*是另一种常见的模式类型，它们在网格上平移自身。*滑翔机*就是一个例子，如图 9.3 所示。细胞在每个时间步稍微重新排列。4 个时间步后，初始滑翔机的每个活细胞都向右平移一个单元格，向下平移一个单元格。如果不受干扰，滑翔机将无限传播。它也可以与远处的细胞碰撞，例如静态生命，有效地引入非局部相互作用，进一步扩展甚至创造新的混沌瞬态。

![](img/f1671fe7c516baaaeeac46d2008a280d_212_0.png)

### 9.1 元胞自动机

为了实现生命游戏，我们将网格表示为一个numpy数组，其值为1（存活）或0（死亡）。理论上，生命游戏可以在无限网格上进行，并使用动态更新的网格甚至非网格表示来实现，但我们将施加边界条件。图9.2是使用恒定边界条件生成的，该条件将边界上的所有单元格约束为恒定值0，即始终死亡。它们是最容易实现的，但在边界处会产生人为行为。为了消除这些边缘效应，可以改用周期性边界条件。使用周期性边界时，游戏在环面表面上进行。我们将讨论使用恒定边界的实现；周期性边界是练习9.3中探讨的直接扩展。

我们需要的主要函数接受一个初始网格，应用生命游戏规则，并返回更新后的网格。最简单的方法是遍历所有单元格（恒定边界单元格除外），并将更新后的值存储在下一个网格中。

```python
In [1]: import numpy as np

def update_grid(grid):
    n_row, n_col = grid.shape
    next_grid = np.zeros(grid.shape, dtype=int)
    for i in range(1, n_row-1):
        for j in range(1, n_col-1):
            cell = grid[i, j]
            neighborhood = grid[i-1:i+2, j-1:j+2]
            n_alive_neighbors = np.sum(neighborhood) - cell
            next_grid[i, j] = update_cell(cell, n_alive_neighbors)
    return next_grid
```

更新规则编码在`update_cell()`中，可以简洁地表示为

```python
In [2]: def update_cell(cell, n_alive_neighbors):
            if cell:
                return int(2 <= n_alive_neighbors <= 3)
            else:
                return int(n_alive_neighbors == 3)
```

给定一个初始网格，我们可以顺序应用`update_grid()`来确定其时间演化。一个随机的20 × 20网格可以初始化为

```python
In [3]: grid = np.random.randint(low=0, high=2, size=(20, 20))
        grid = np.pad(grid, pad_width=1, mode='constant', constant_values=0)
```

填充添加了恒定边界。剩下的就是一种可视化网格及其时间演化的方法。我们使用`matplotlib`，特别是其`animation`子模块来实现。

```python
In [4]: import matplotlib.pyplot as plt
        import matplotlib.animation as animation
        from matplotlib import colors

        def play(grid, T=100, show=True):
            fig, ax = plt.subplots(figsize=(5, 5))
            ax.set(xticks=[], yticks=[], aspect='equal')
            ims = []
            for _ in range(T + 1):
                im = ax.pcolormesh(grid, edgecolor='k', linewidth=.01, animated=True,
                                   cmap=colors.ListedColormap(['white', 'green']))
                ims.append([im])
                grid = update_grid(grid)
            anim = animation.ArtistAnimation(fig, ims, interval=100, blit=True)
            plt.show() if show else plt.close()
            return anim
```

主要计算发生在`for`循环中。在每个时间步，使用`pcolormesh()`存储一个图像`im`，它生成一个黑色网格，将存活单元格着色为绿色，死亡单元格着色为白色。图像存储在列表`ims`中，该列表必须是一个列表的列表，因此附加了`[im]`。然后使用`ArtistAnimation()`将图像拼接在一起，并在对象`anim`中返回。默认情况下，使用命令行界面时会播放动画。当交互式使用Python时，例如在Jupyter Notebook中，我们必须使用`anim`的内置方法之一来转换动画。可以通过运行以下命令交互式查看图9.2的完整序列

```python
In [5]: np.random.seed(1)
        grid = np.random.randint(low=0, high=2, size=(20, 20))
        grid = np.pad(grid, pad_width=1, mode='constant', constant_values=0)
        anim = play(grid, T=110, show=False)

        from IPython.display import HTML
        HTML(anim.to_jshtml())
```

动画也可以使用`anim`的`save()`方法保存，例如`anim.save('life.mp4')`。

### 9.1.2 交通流

元胞自动机可用于模拟复杂行为，从而帮助从简单的规则集中理解它。一个例子是用于交通的Nagel–Schreckenberg模型（见Nagel和Schreckenberg 1992）。它是一个用于单车道道路的一维CA，可以重现交通拥堵。我们将使用周期性边界条件，对应于环形道路。开放边界产生类似的定性结果，但需要更多的建模步骤（练习9.7）。道路由一个单元格数组表示，这些单元格可以是空的，也可以被一辆具有整数速度$v$的汽车占据，$v$的范围从0到某个速度限制$v_{\text{max}}$。汽车同时并行更新。它们随后的位置和速度根据以下有序规则进行更新：

1. 如果$v < v_{\text{max}}$，则增加$v \rightarrow v + 1$（加速至速度限制）。
2. 如果下一辆车前只有$d < v$个空单元格，则减少$v \rightarrow d$（避免碰撞）。
3. 如果$v > 0$，则以概率$p_{\text{slow}}$随机减少$v \rightarrow v - 1$（随机减速）。
4. 将汽车位置增加$v$（运动）。

尽管该模型是一维的，但它在两个方面比生命游戏更复杂。首先，每个单元格有$v_{\text{max}} + 2$种可能的状态。其次，更重要的是，该模型具有随机分量。随机分量模拟人类行为，并且对于交通拥堵至关重要。没有它，汽车很快会达到重复的稳态配置（练习9.6）。由于道路的状态不能仅由一个数组表示，我们将实现一个Road类来存储相关数据。

```python
class Road:
    def __init__(self, length, density, p_slow=.1, v_max=5):
        n_car = int(np.round(length * density))
        xs = sorted(np.random.choice(length, size=n_car, replace=False))
        vs = np.zeros(n_car, dtype=int)
        self.cars = [(xs[i], vs[i]) for i in range(n_car)]
        self.n_car, self.length, self.density = n_car, length, density
        self.p_slow, self.v_max = p_slow, v_max

    def update(self):
        updated_cars = []
        for i in range(self.n_car):
            x, v = self.cars[i]
            front_x, front_v = self.cars[(i+1) % self.n_car]
            dist = (front_x - 1 - x) % self.length
            if v < self.v_max: v += 1
            if dist < v: v = dist
            if v > 0 and np.random.rand() < self.p_slow: v -= 1
            updated_cars.append(((x + v) % self.length, v))
        self.cars = updated_cars
```

所有Road实例都需要两个必需参数：道路的长度（以单元格为单位）和占据它的汽车密度。对于可选参数，默认值对应于现实情况$p_{\text{slow}} = 0.1$和$v_{\text{max}} = 5$。在此速度限制下，每个时间步的时间尺度为$\mathcal{O}(1\text{ s})$，与人类驾驶员的反应时间相当。

`__init__()`方法在每个`Road`实例上调用，并在`cars`属性中初始化一个汽车位置-速度对列表，以及在其他属性中初始化道路特定的常量。汽车随机放置在静止状态。由于在一维中汽车不能超车，给定的汽车总是检查其前方的同一辆汽车以进行碰撞检测。按位置对汽车进行排序可以保留所有未来更新的顺序。注意，我们使用了*列表推导式*，它只是以下内容的简写符号

```python
self.cars = []
for i in range(n_car):
    self.cars.append((xs[i], vs[i]))
```

`update()`方法实现了上述四个规则。更新后的位置-速度对存储在一个新列表中，以便汽车同时并行更新。`%`运算符通过自动环绕到另一侧，无需逐个`if`语句，方便地实现了周期性边界。以下代码创建一个`Road`实例并更新汽车一次：

```python
In [7]: road = Road(length=100, density=.05)
        road.update()
```

道路的时间演化最好用*时空图*来说明；图9.4显示了两个不同密度的示例。在每个时间点绘制道路的状态。被汽车占据的单元格被着色，其中较浅的着色对应于较快的速度。空单元格为白色。

**图9.4** 从静止开始、速度限制为$v_{\text{max}} = 5$的稀疏和密集汽车道路的时空图。着色单元格代表每个时间点的汽车位置；着色越浅，汽车速度越快。稀疏道路以接近速度限制的速度流动，而密集道路则产生交通拥堵

考虑稀疏道路，$\rho = 0.05$。在 $t = 0$ 时，有五个黑色方块代表静止启动的汽车。在 $t = 1$ 时，最左侧汽车的速度变为 1，因此其位置增加 1。类似地，在 $t = 2$ 时，其速度变为 2，位置增加 2。这种情况持续到 $t = 5$ 时达到 $v_{\text{max}} = 5$。最左侧汽车的时间演化很简单，因为其前方没有近距离的汽车，也没有初始的随机减速。其他四辆汽车最终会形成相似的轨迹，呈现为斜率约为 $1/v_{\text{max}}$ 的近似平行线。这是因为在如此低的密度下，汽车能够以限速自由行驶。在每次时间更新时，每辆汽车在空间上大约移动 5 个单元格。$^1$

相比之下，在密集道路 $\rho = 0.2$ 中，我们观察到一条由静止汽车组成的深色带，占据了近一半的汽车，即交通堵塞。交通堵塞在空间上向后传播。这是因为堵塞前，车流实际上相当高，而堵塞前方的汽车必须缓慢加速。仔细观察 $t = 30$ 附近的堵塞，发现它是由少数几辆汽车的随机减速引起的。尽管 $p_{\text{slow}}$ 很小，但其影响会传播到其后邻近的所有汽车。当汽车密度较小时，影响不那么显著，不会出现交通堵塞。

交通堵塞的出现可以视为由道路密度调节的相变。为了确定区分自由流和堵塞的临界密度 $\rho_*$，我们可以测量通过给定点的平均车流量。我们预期在 $\rho_*$ 处会出现急剧转变。流量可以通过在道路上某个平衡点放置检测器来测量，该检测器统计在 $T$ 个时间步内通过的汽车数量 $N$。时间平均流量为 $N/T$。

图 9.5 绘制了两种不同 $p_{\text{slow}}$ 值下流量随密度变化的函数。两个图在定性上相似，并显示了三个区域。首先，在低密度下，汽车处于自由流状态，因此平均流量随密度线性增加——有足够的空间让每辆汽车安全加速到 $v_{\text{max}}$。其次，在 $p_{\text{slow}} = 0.1$ 和 $p_{\text{slow}} = 0.5$ 时，分别在 $\rho_* = 0.17$ 和 $\rho_* = 0.11$ 处出现急剧转变。这个区域标志着交通堵塞的开始，流量急剧下降。对于 $p_{\text{slow}} = 0.5$，急剧转变更为明显。这个区域非常短暂，由于离散性质，我们无法提高密度分辨率。最后，一旦出现交通堵塞，进一步增加密度会因拥堵加剧而降低流量，但不如第二个区域那样剧烈。尽管短暂，但第二个区域流量的急剧下降是交通堵塞开始的关键证据。实际上，在确定性情况 $p_{\text{slow}} = 0$ 下（此时不会出现交通堵塞，见练习 9.6），这种现象并不存在。

Nagel–Schreckenberg 模型可以通过添加换道规则扩展到多车道交通。然而，由于更简单的单车道模型已经捕捉到了交通堵塞的基本特征，我们不会追求这些及其他推广。

$^1$ 近似是因为随机减速。

## 9.2 混沌

我们倾向于将日常意义上的混沌与无序、不规则和随机性联系起来。然而，在数学意义上，混沌是完全确定性的。定义上的明显矛盾通过混沌的一个定义特征——对初始条件的极端敏感性——得以解决。这种敏感性赋予了混沌系统随机性的表象，因为即使是一个小的舍入误差，随着时间的推移也可能导致截然不同的结果。天气系统是混沌的一个典型例子。它们由许多以非线性方式相互作用的组成部分构成，即使微小的扰动也可能随时间导致剧烈变化。这就是为什么超过一周的长期天气预报很困难，尽管逐日预报是可靠的。

只要存在非线性，混沌就可以出现在简单系统中。我们将考虑两个表现出混沌行为的一维系统，以及所有混沌系统共有的特征。我们还将介绍理解和分析混沌的解析与计算工具。关于更复杂系统（如天气）的模型，请参见 Strogatz (1994) 和 Wang (2016)。

### 9.2.1 Logistic 映射

*Logistic 映射*是表现出混沌行为的最简单系统之一。它在时间 $t$ 取值 $x_t \in [0, 1]$，并在下一个时间步将其映射为值

$$x_{t+1} = 4rx_t(1 - x_t), \quad r \in [0, 1], \quad x_t \in [0, 1]. \qquad (\text{Logistic 映射定义}) \qquad (9.1)$$

为了避免混淆系统取值和将 $x_t$ 映射到 $x_{t+1}$ 的函数，引入*映射函数* $f(x) = 4rx(1 - x)$ 是有用的，这样方程 (9.1) 等价于 $x_{t+1} = f(x_t)$。$r$ 的受限定义域确保了对所有 $t$，$x_t \in [0, 1]$。时间是离散化的，就像元胞自动机一样，但现在 $x_t$ 是连续的。Logistic 映射可以解释为一个简单的种群模型。映射函数是一个抛物线，在 $x = \frac{1}{2}$ 处取得最大值。对于 $x < \frac{1}{2}$ 的种群，$f(x)$ 是 $x$ 的增函数，捕捉了繁殖率的增加。相反，对于 $x > \frac{1}{2}$，$f(x)$ 是 $x$ 的减函数，捕捉了过度拥挤和饥饿率的增加。确切的比率由参数 $r$ 控制。我们将不关注模型解释，而是关注模型行为。

Logistic 映射实现起来很简单。映射函数是

```
def logistic_map(x, r):
    return 4*r * x * (1-x)
```

我们可以通过多次应用映射来了解时间行为，从初始值 $x_0$ 开始，并绘制 $x_t$ 随时间的变化。*蛛网图*是一种替代表示，它明确地可视化了映射的作用，并允许推断不同初始条件下的演化。图 9.6 显示了 $(x_0, r) = (0.1, 0.7)$ 的两种示例。左图显示了 $x_t$ 随时间的轨迹。从 $t = 0$ 时的 $x_0 = 0.1$ 开始，方程 (9.1) 将 $x_0$ 映射到 $t = 1$ 时的 $x_1 = 4 \times 0.7 \times 0.1 \times 0.9 = 0.252$。这个过程继续，我们看到 $x_t$ 增长直到 $t = 5$，之后 $x_t$ 似乎趋近于一个平衡点（也称为不动点），并且随时间推移，上下波动减少。右边的蛛网图讲述了类似的故事；它的构建如下：

1.  绘制映射函数 $f(x_t)$ 和直线 $x_{t+1} = x_t$。从坐标 $(x_0, 0)$ 开始。
2.  垂直移动到 $f(x_t)$，这给出了任何 $t$ 时更新值 $x_{t+1}$ 的坐标。
3.  水平移动到直线 $x_{t+1} = x_t$。这将 $x_{t+1}$ 投影到 $x_t$ 上，并允许重复前一步的迭代。
4.  重复步骤 2 和 3 共 $T$ 个时间步，并标记终点。

蛛网表示使我们能够快速得出结论：存在两个平衡点。平衡点就像静物画——一旦达到，系统将永远停留在那里。数学上，这意味着 $f(x_t) = x_t$。几何上，这是蛛网图中映射与直线的交点，发生在两个（平衡）点：$x_* = 0$ 和 $x_* = \frac{9}{14}$。平衡点的确切值可以通过求解 $f(x_t) = x_t$ 或等价地 $f(x_t) - x_t = 0$ 来找到。后一种形式便于使用 sympy 求解：

```
In [9]: import sympy as sp
x, r = sp.symbols('x r')
sp.solveset(logistic_map(x, r) - x, x)

Out [9]: {0, (4*r - 1)/(4*r)}
```

注意，对于 $r < \frac{1}{4}$，第二个平衡点是负的，这意味着 $x_* = 0$ 是那里唯一的平衡点。几何上，抛物线映射在蛛网图中从未超过直线。将 $r$ 增加到超过 $\frac{1}{4}$ 允许它超过，并创建第二个平衡点。

### 9.2.2 平衡点的稳定性

知道 $x_*$ 的确切值并不一定告诉我们系统的行为。例如，在图 9.6 中，距离初始值 $x_0$ 较远的平衡点最终被达到。实际上，为任何接近 $x_* = 0$ 的 $x_0$ 绘制蛛网都会导致远离它。我们将这样的平衡点归类为*不稳定*——除非 $x_0$ 恰好为 0，否则系统永远不会达到它。相反，任何接近 $x_* = (4r - 1)/(4r)$ 的蛛网都会螺旋式地趋向它；它是*稳定*的。稳定性不是永久属性。进一步增加 $r$ 会创建一个具有两个不稳定平衡点的系统，如图 9.7 所示。此外，不再有任何结构，因为系统以看似随机的方式剧烈波动，这是混沌的标志。由于图 9.6 和图 9.7 只是广泛可能性中的两个快照，最好在交互式笔记本中运行以下代码以生成你自己的图形：

在 [10]: import ipywidgets

def cobweb_coords(x0, r, T=20):
    x1 = logistic_map(x0, r)
    coords = [(x0, 0), (x0, x1)]
    for _ in range(T):
        x0, x1 = x1, logistic_map(x1, r)
        coords.extend([(x0, x0), (x0, x1)])
    return coords

ipywidgets.interact(x0=ipywidgets.FloatSlider(min=0, max=1, step=.01),
                    r=ipywidgets.FloatSlider(min=0, max=1, step=.01))
def evolution_plots(x0, r):
    web_xs, web_ys = list(zip(*cobweb_coords(x0, r)))
    traj = [x for i, x in enumerate(web_xs) if i % 2 == 0]
    xs = np.arange(0, 1, .01)

    fig, axs = plt.subplots(nrows=1, ncols=2, figsize=(7, 3), sharey=True)
    axs[0].plot(traj, linestyle='-', marker='.')
    axs[0].set(xlabel='$t$', ylabel='$x_t$', ylim=[0, 1])
    axs[1].plot([0, 1], [0, 1], color='C0')
    axs[1].plot(xs, logistic_map(xs, r), color='C0')
    axs[1].plot(web_xs, web_ys, color='C1')
    axs[1].plot(web_xs[-1], web_ys[-1], color='black', marker='o')
    axs[1].set(xlabel='$x_t$', ylabel='$x_{t+1}$', xlim=[0, 1])

给定初始值 $x_0$ 和参数 $r$，`cobweb_coords()` 函数返回 $T$ 个时间步长的蛛网图坐标列表。`ipywidgets.interact()` 装饰器在绘图函数运行后立即启用交互式滑块。`evolution_plots()` 函数将坐标对列表解压为单独的 $x$ 和 $y$ 坐标列表，提取 $x_t$ 轨迹，并绘制轨迹图和蛛网图。选择任意 $x_0$ 值，将 $r$ 从 0 缓慢增加到 1，并观察平衡点稳定性的变化。

我们可以通过考虑平衡点周围的小扰动来分析其稳定性。假设在时间 $t$，系统处于平衡点 $x_*$ 邻域内的 $x_t$ 处，距离为

> $|\epsilon_t| \equiv |x_t - x_*|$

在下一个时间步长，稳定的平衡点必须满足

> $|\epsilon_{t+1}| < |\epsilon_t|$，

即系统趋近于平衡点。我们可以用映射函数关联这两个距离：

> $|\epsilon_{t+1}| = |x_{t+1} - x_*| = |f(x_t) - x_*| = |f(x_* + \epsilon_t) - x_*|$。

对于小的 $\epsilon_t$，展开到主导阶就足够了：$f(x_* + \epsilon_t) = f(x_*) + f'(x_*)\epsilon_t + \mathcal{O}(\epsilon_t^2)$。由于根据平衡点的定义 $f(x_*) = x_*$，代入公式 (9.4) 得到

> $|\epsilon_{t+1}| = |f'(x_*)\epsilon_t| = |f'(x_*)||\epsilon_t|$。

由公式 (9.3) 可知，稳定的平衡条件是

$|f'(x_*)| < 1$。 (稳定平衡) (9.6)

类似地，不稳定的平衡条件是 $|f'(x_*)| > 1$。临界情况 $|f'(x_*)| = 1$ 需要分析高阶项。我们可以再次使用 sympy 来评估逻辑斯蒂映射平衡点的稳定性条件，显示为平衡点和稳定性条件对的字典：

```
In [11]: sp.init_printing(use_latex='mathjax')  # For pretty printing
solset = sp.solveset(logistic_map(x, r) - x, x)
for sol in solset:
    display({sol: logistic_map(x, r).diff(x).subs(x, sol).simplify()})
```

```
Out[11]: {0: 4r}
{\frac{4r - 1}{4r}: 2 - 4r}
```

这告诉我们，当 $r > \frac{1}{4}$ 时，$x_* = 0$ 变得不稳定；当 $r > \frac{3}{4}$ 时，$x_* = (4r - 1)/(4r)$ 变得不稳定，你可以使用交互式图表进行验证。

### 9.2.3 混沌的出现

仅失去稳定性并不能保证图 9.7 中看到的混沌行为。例如，轨迹可能是周期性的。为了研究向混沌的过渡，将长期行为可视化为 $r$ 的函数是有用的。我们可以通过将映射应用 1,000 次，然后在 $r$ 的小增量（例如 $dr = 0.001$）下记录接下来的 100 个 $x$ 值来实现这一点。图 9.8（左）包含由此产生的*分岔图*，由以下代码生成

```
In [12]: def bifurcation_plot(rs=np.arange(0, 1, .001), n_toss=1000, n_keep=100):
    fig, ax = plt.subplots()
    ax.set(xlabel='$r$', ylabel='$x$')
    for r in rs:
        x, xs_keep = 0.5, []
        for _ in range(n_toss): x = logistic_map(x, r)
        for _ in range(n_keep):
            x = logistic_map(x, r)
            xs_keep.append(x)
        ax.plot([r]*n_keep, xs_keep, 'C0,')
```

为了效率，我们分批绘图。为简单起见，我们始终使用 $x_0 = \frac{1}{2}$，但结果对不同的初始起点是稳健的。$^2$ 这是因为在存在稳定平衡点的情况下，我们期望轨迹收敛到该点；而在存在混沌的情况下，我们无论如何都期望没有规律性。事实上，我们观察到的正是如此。对于 $r < \frac{1}{4}$，所有轨迹都收敛到平衡点 $x_* = 0$。该点变得不稳定，并在 $r = \frac{1}{4}$ 时创建了一个新的平衡点。分岔图证实了我们的稳定性分析，因为我们看到该平衡点仅在 $r \in (\frac{1}{4}, \frac{3}{4})$ 时稳定。

有趣的动力学发生在 $r > \frac{3}{4}$ 时，此时我们观察到分岔，稳定的平衡点分叉成两个分支，在图 9.8（右）中放大显示。这对应于

$^2$ 如果你愿意，可以使用固定种子的随机起点以确保可重复性。

![](img/f1671fe7c516baaaeeac46d2008a280d_223_0.png)

**图 9.8** 逻辑斯蒂映射的分岔图，显示了长期行为作为 $r$ 的函数。右图放大了倍周期和混沌区域

周期为 2 的轨迹，即在两个稳定点之间振荡的轨迹。在放大视图中，我们看到每个分支在 $r_4 = 0.862$ 附近再次分叉成两个，在 $r_8 = 0.886$ 附近再次分叉，其中下标表示分叉后的周期。可以计算找到周期为 16、32、... 的轨迹（练习 9.8），并且分叉之间的距离迅速缩小，正如我们已经看到的：$[0.862 - 0.75, 0.886 - 0.862, ...] = [0.112, 0.024, ...]$。虽然证明超出了本书的范围，但距离的比率，例如 $0.112/0.024 \approx 4.67$，趋近于一个常数值 $\delta = 4.669...$，称为*费根鲍姆常数*。这意味着在很短的窗口内发生了*无限*次倍周期，因为几何级数 $0.75 + 0.112 \sum_{i=0}^{\infty} \delta^{-i} < 0.9$，混沌随之出现。

混沌区域始于 $r = 0.9$ 之前，在分岔图（图 9.8）中可以看到为密集的点带，因为它代表了无限个点的集合。我们之前提到混沌系统对初始条件极其敏感。为了证明这在逻辑斯蒂映射中确实如此，图 9.9（左）绘制了两条初始相差 $\Delta x_0 = 0.0001$ 的轨迹。仅仅 20 个时间步长后，轨迹就完全发散了。右图中轨迹的绝对差异显示它们呈指数级快速发散，这由

![](img/f1671fe7c516baaaeeac46d2008a280d_223_1.png)

**图 9.9** 两条轨迹，尽管初始仅相差 $\Delta x_0 = 0.0001$，但迅速发散，显示了逻辑斯蒂映射混沌区域对初始条件的敏感性

半对数尺度上的线性关系表示。斜率代表了混沌性的定量度量，称为李雅普诺夫指数（参见 Strogatz 1994）。正的李雅普诺夫指数表示混沌行为，而负的则表示规则行为。末尾的陡峭下降只是有限系统大小的伪影：最大可能差异是 $\Delta x = 1$。

人们可能期望进一步增加 $r$ 只会产生更混沌的系统，但事实并非如此。事实上，秩序可以出现，这在分岔图中 $r = 0.96$ 附近的一个窗口中得到证实，该窗口对应于周期为 3 的轨迹。周期 3 值得注意，因为它不是由原始的倍周期级联进入混沌而产生的。值得注意的是，放大这三个分支中的任何一个，都会得到一个几乎看起来一模一样的分岔图（练习 9.9）。这种自相似性存在于其他区域，也是混沌系统的一般特征。倍周期级联到混沌也并非逻辑斯蒂映射所独有；练习 9.10 探索了更多例子。

## 9.3 神经网络

近年来，随着计算能力的发展，神经网络在许多任务中表现出色。这些任务包括图像识别、语音检测和语言翻译、在国际象棋或星际争霸等游戏中的竞赛，以及许多其他任务，包括物理学和工程学中的任务。在本节中，我们将研究神经网络的基础结构以及它们如何从数据中学习。然后，我们将训练一个神经网络，通过观察网格如何演化来学习生命游戏的规则。

### 9.3.1 一个简单的网络

考虑一个仅由三个神经元组成的网络，如图 9.10 所示。该网络由两个输入神经元组成，它们取值 $x_1$ 和 $x_2$。然后输出神经元使用输入值（由 $w_1$ 和 $w_2$ 加权）来输出值 $y$。用于输出 $y$ 的确切函数取决于网络模型，但通常基于线性组合 $w_1x_1 + w_2x_2 = \mathbf{w} \cdot \mathbf{x}$。

作为进一步的简化，假设神经元仅取二进制值 1 或 0，分别表示神经元是活跃还是不活跃，但权重可以是任何实数。那么给定输入 $\mathbf{x} = [x_1, x_2]$ 和权重 $\mathbf{w} = [w_1, w_2]$，一个简单的模型可以输出

![](img/f1671fe7c516baaaeeac46d2008a280d_224_0.png)

$$y = f(\mathbf{w} \cdot \mathbf{x} + b) = \begin{cases} 1 & \text{if } \mathbf{w} \cdot \mathbf{x} + b > 0, \\ 0 & \text{if } \mathbf{w} \cdot \mathbf{x} + b \le 0, \end{cases}$$ (9.7)

其中，$b$ 是一个常数*偏置*，它设定了输出神经元激活的基准倾向。$f(\cdot)$ 被称为*激活函数*，因为它根据网络的参数 $\mathbf{w}$ 和 $b$ 以及其输入 $\mathbf{x}$ 来决定一个神经元是否激活。例如，一个具有 $b = -2.5$ 和权重 $\mathbf{w} = [1, 2]$ 的网络倾向于不激活，但正权重会在输入激活时推动输出激活。在这种情况下，$y = 1$ 仅当两个输入都激活时成立，即它执行了逻辑 `与` 操作 `x1` 和 `x2`。负权重会抑制激活（当输入激活时）。权重的大小决定了连接的相对重要性——权重为零意味着输入神经元对输出的激活没有影响。这个简单的网络可以用 Python 实现如下：

```
In [13]: class SimpleNetwork:
            def __init__(self, w1, w2, b):
                self.w1, self.w2, self.b = w1, w2, b

            def predict(self, x1, x2):
                return int(self.w1*x1 + self.w2*x2 + self.b > 0)

net = SimpleNetwork(w1=1, w2=2, b=-2.5)
net.predict(x1=1, x2=1)

Out[13]: 1
```

令人欣慰的是，简化的二元情况可以产生逻辑运算符，但真正的效用来自于神经网络从数据中学习的能力。在这方面，二元模型由于多种原因并不令人满意，其中一个主要原因是数据通常是连续的。例如，假设我们感兴趣的是判断一张图像是否包含猫。输出是二元的，但图像输入数据是像素强度。将图像中的每个像素简化为仅 1 或 0 是浪费且不准确的。放宽二元输入要求会有所帮助，例如让 $x_i \in [0, 1]$。然而，从学习的角度来看，公式 (9.7) 中的阶跃激活函数仍然过于突兀。要理解这一点，可以想象一个学习算法被要求寻找最优参数。在此上下文中，最优意味着网络的输出与实际数据的输出最匹配，例如网络正确分类了最多的猫图像。该算法希望根据网络输出和数据的连续反馈来精细调整权重 $w_i$ 和偏置 $b$。使用阶跃激活函数时，只有在 $\mathbf{w} \cdot \mathbf{x} + b$ 穿越零点的单一位置才有反馈，因此无法对参数进行精细调整。

一个更好的激活函数平滑了阶跃函数，通常是具有特征性“S”形曲线的 *sigmoid 函数*。我们将使用 *logistic 函数*³ 进行分类，同样基于线性组合 $z \equiv \mathbf{w} \cdot \mathbf{x} + b$：

$$f(z) = 1/(1 + e^{-z}).$$ (9.8)

³ 该名称源于它是连续版本 logistic 映射的解。

它在图 9.11 中与阶跃函数进行了比较绘制。Logistic 函数从 0 平滑过渡到 1，允许通过连续反馈来获得最优参数。此外，如果底层数据确实具有阶跃式过渡，神经网络可以通过按常数因子增加权重和偏置来捕捉这一点。尽管 $y$ 现在是连续的，但可以通过阈值处理实现二元分类，例如，如果 $y > 0.5$ 则分类为猫。这提供了更大的灵活性，因为我们可以根据应用改变阈值。例如，将阈值提高到 $y > 0.9$ 会产生一个更保守的分类器，具有更少的假阳性。

### 9.3.2 扩展网络

三神经元网络最直接和实际的扩展是添加更多的输入神经元。例如，一张具有 $p$ 个像素的图像可以表示为一个 $p$ 维输入向量。添加更多的输出神经元也很有用，这样我们就可以对具有 $q$ 个类别的图像进行分类。假设我们感兴趣的是标记猫和狗，我们有 $q = 2$，由两个输出 $y_1$ 和 $y_2$ 表示。我们使用 $y_1$ 来确定图像是否包含猫，使用 $y_2$ 来确定图像是否包含狗。注意，这些类别不需要是互斥的。

我们将考虑*全连接网络*，其中每个输入神经元都连接到每个输出神经元，总共有 $p \times q$ 个权重和 $q$ 个偏置，如图 9.12（左）所示。为了简化符号，我们将偏置表示为来自值为 $x_0 = 1$ 的输入神经元的普通权重 $w_{0l}$。每个输出都有一组不同的权重和偏置，因此有 $q$ 个输出方程：

$$y_l = f(z_l), \quad l = 1, 2, \ldots, q. \tag{9.9}$$

与往常一样，$f(z_l)$ 是基于线性组合 $z_l = \mathbf{w}_l \cdot \mathbf{x}$ 的激活函数，其中偏置已包含在权重 $\mathbf{w}_l = [w_0, w_1, w_2, \ldots, w_p]$ 和输入数据 $\mathbf{x} = [1, x_1, x_2, \ldots, x_p]$ 中。

虽然线性通常是一个很好的近似，但它限制了神经网络可以学习的模式范围（练习 9.11）。为了克服这个限制，我们可以在网络中添加中间层，如图 9.12（右）所示。中间层中的 $r$ 个神经元使用 $\mathbf{x}$ 作为输入，并具有（偏置和）权重 $\mathbf{w}_k = [w_{0k}, w_{1k}, w_{2k}, \ldots, w_{pk}]$ 来确定它们的输出 $h_k$。

**图 9.12** 全连接神经网络的图形表示

$k = 1, 2, \ldots, r$。在附加一个神经元 $h_0 = 1$ 以纳入新的偏置后，它们作为输入被馈送到输出层，并带有另一组（偏置和）权重 $\mathbf{v}_l = [v_{0l}, v_{1l}, v_{2l}, \ldots, v_{rl}]$。由于 $h_k$ 不是我们直接关注的，它们被称为*隐藏神经元*。然后输出通过以下方式计算：

$$h_k = g(\mathbf{w}_k \cdot \mathbf{x}), \quad k = 1, 2, \ldots, r,$$
$$y_l = f(\mathbf{v}_l \cdot \mathbf{h}), \quad l = 1, 2, \ldots, q, \tag{9.10}$$

其中 $g(\cdot)$ 和 $f(\cdot)$ 可能是不同的激活函数。只要 $g(\cdot)$ 是输入的非线性函数，那么最终输出 $y_l$ 也是非线性的。通常，可以有多个隐藏层，每个额外的层都增加了网络可以学习的模式的复杂性。然而，更多的复杂性并不总是更好，因为我们不想学习数据集中的随机噪声，这会导致对新数据的泛化能力差。一个隐藏层是一个很好的起点，尽管通常需要对层数和每层神经元数量进行一些实验。

除了平滑性，非线性是隐藏层中激活函数的主要要求。非线性的程度并不关键，因为可以添加更多的隐藏神经元以增加复杂性。实际上，简单的 *ramp* 激活函数

$$g(z) = \max(0, z) = \begin{cases} z & \text{if } z > 0, \\ 0 & \text{otherwise.} \end{cases} \tag{9.11}$$

很流行，部分原因是其简单性从而计算效率高。尽管在 $z = 0$ 处导数未定义，但在实践中我们只需将其选择为 0 或 1，对最终模型影响很小。具有 ramp 激活的神经元被称为*修正线性单元* (ReLU)。ReLU 的线性组合可以紧密近似非线性函数，如图 9.13 所示。仅使用 $r = 2$ 个单元，二次近似是粗糙的，但随着我们添加单元（隐藏神经元）会迅速改善。存在许多 ReLU 的变体，例如平滑不连续导数的修改。隐藏层使用 sigmoid 激活也很常见，但 ReLU 对于我们的目的来说已经足够好。

最终输出层 $f(\cdot)$ 中激活函数的选择取决于神经网络的应用。对于分类，logistic 函数效果很好，因为它植根于统计理论。实际上，其输出可以解释为概率。我们之前的阈值规则 $y > 0.9$ 可以解释为“如果预测为猫的概率大于 0.9，则分类为猫”。当类别互斥时，应使用 *softmax* 函数：

$$\text{softmax}(z)_l = \frac{e^{z_l}}{\sum_{l=1}^q e^{z_l}}. \qquad (9.12)$$

分母是一个归一化常数，类似于热力学配分函数。当神经网络用于近似未知函数时，$f(\cdot)$ 通常是恒等函数，因此网络输出（当 $q=1$ 时）就是线性组合 $y = \mathbf{v} \cdot \mathbf{h}$。输出是无界的，非线性被编码在隐藏层中，因此可以学习一大类函数（练习 9.12）。

### 9.3.3 从数据中学习

为了让网络学习，我们必须使用数据来*训练*它。假设我们有一个包含 $N$ 个观测值的数据集，每个观测值由一个输入向量 $\mathbf{x}_i = [1, x_{i1}, x_{i2}, \dots, x_{ip}]$ 和一个输出向量 $\mathbf{y}_i = [y_{i1}, y_{i2}, \dots, y_{ir}]$ 组成，$i = 1, 2, \dots, N$。对于具有一个隐藏层的网络，如图 9.12（右）所示，训练相当于找到最优的权重集合，我们将其表示为矩阵 $\mathbf{W}$ 和 $\mathbf{V}$，其元素为 $w_{jk}$，$j = 0, 1, \dots, p$ 和 $k = 1, 2, \dots, r$，以及 $v_{kl}$，$k = 0, 1, \dots, r$ 和 $l = 1, 2, \dots, q$。$\mathbf{W}$ 的第 $k$ 列是公式 (9.10) 中的 $\mathbf{w}_k$，类似地，$\mathbf{V}$ 的第 $l$ 列是 $\mathbf{v}_l$。注意 $k$ 值的范围根据它是第一个还是第二个索引而略有不同；这是因为没有连接指向偏置神经元，或者等价地 $w_{j0} = 0$。

将网络的预测输出表示为 $\hat{\mathbf{y}}_i$，它是 $\mathbf{W}$ 和 $\mathbf{V}$ 的函数。理想情况下，我们希望 $\hat{\mathbf{y}}_i$ 与数据 $\mathbf{y}_i$ 紧密匹配，因此直观上，基于误差 $\mathbf{y}_i - \hat{\mathbf{y}}_i$ 来衡量网络的性能是合理的。由于正误差和负误差应该为了平等对待每个数据点，我们使用平方误差 $(\mathbf{y}_i - \widehat{\mathbf{y}}_i) \cdot (\mathbf{y}_i - \widehat{\mathbf{y}}_i) \equiv (y_i - \widehat{y}_i)^2$。此外，为了平等对待每个数据观测值，我们的目标是最小化*损失函数*<sup>4</sup>

$$L(\mathbf{W}, \mathbf{V}) = \frac{1}{N} \sum_{i=1}^N (\mathbf{y}_i - \widehat{\mathbf{y}}_i)^2, \qquad (9.13)$$

有时也称为*均方误差*（另见第4.5节）。使用平方误差的*均值*而非*总和*并非严格必要，但在实践中对训练很有用，我们稍后会看到。

原则上，任务很简单。我们只需使用我们喜欢的优化算法，最小化损失函数（公式9.13）关于权重的值。然而，由于权重和观测值的数量很容易达到数千，大多数算法在实践中都太慢了。这排除了需要二阶导数矩阵的二阶方法，如牛顿法。即使是梯度下降（GD），它只计算一阶导数，并在第 $(t + 1)$ 次迭代中通过以下方式更新权重

$$w_{jk}^{t+1} = w_{jk}^t - \eta \frac{\partial L}{\partial w_{jk}^t}, \qquad v_{kl}^{t+1} = v_{kl}^t - \eta \frac{\partial L}{\partial v_{kl}^t}, \qquad (9.14)$$

其中 $\eta$ 是*学习率*，也可能太慢。本节的剩余部分将讨论如何修改GD以加速训练过程。

我们首先解决观测值数量庞大的问题。由于损失函数是 $N$ 个观测值的总和，要更新单个权重，我们必须计算 $N$ 个导数。如果 $N = 1,000$ 且有1,000个权重，那么我们只需要更新一次权重就需要计算一百万个导数。然后我们需要重复这个过程足够多次，以便收敛到一个合适的局部最小值。

一种快得多的方法是使用具有代表性的小批量（大小为 $n < N$）来近似真实梯度，从而更新权重。也就是说，我们近似

$$\nabla L(\mathbf{W}, \mathbf{V}) = \frac{1}{N} \sum_{i=1}^N \nabla(\mathbf{y}_i - \widehat{\mathbf{y}}_i)^2 \approx \frac{1}{n} \sum_{i'=1}^n \nabla(\mathbf{y}_{i'} - \widehat{\mathbf{y}}_{i'})^2 \qquad (9.15)$$

其中 $i'$ 是随机选择的。这使我们只需计算 $n$ 个导数就可以更新权重。接下来，我们从剩余的观测值中抽取另一个小批量，确保数据集中的所有观测值被平等使用，并再次更新权重。我们对 $N/n$ 个批次重复此过程，之后我们就完成了一个使用所有数据一次的*训练周期*。<sup>5</sup> 然后我们可以完成更多的训练周期，每次随机化 $N/n$ 个批次，直到达到合适的收敛。虽然我们不会每次都沿着“最佳”方向下降，但平均而言，我们会更频繁地朝着好的方向前进。这个过程被称为*随机梯度下降*（SGD）。均方误差对SGD很有用，因为它将学习率 $\eta$ 与批量大小解耦了。如果我们使用平方和，对于固定的 $\eta$，较大的批量学习得更快。

图9.14说明了SGD和普通GD之间的区别，这是一个只有两个权重的简单网络，因此 $L = L(w_0, w_1)$。GD垂直于等高线演化，而SGD则蜿蜒前行，尽管在相同次数的更新后，它们都接近相似的较小 $L$ 值。图中未显示的是与SGD相关的显著加速，因为在每个训练周期中进行了多次更新。

<sup>4</sup> 这有时也称为*代价函数*。

<sup>5</sup> 如果 $N/n$ 不是整数，则有 $\lceil N/n \rceil$ 个批次，最后一个批次小于 $n$。

![](img/f1671fe7c516baaaeeac46d2008a280d_230_0.png)

图9.14 梯度下降与其随机变体之间的比较。左图绘制了损失函数的等高线和更新的权重路径，初始时在零附近随机设置。右图显示了每次更新后的损失。

### 9.3.4 学习生命游戏规则

我们现在将演示如何使用Keras库构建和使用神经网络。在第9.1.1节中，我们展示了在生命游戏中，复杂的全局模式如何从简单的局部规则中涌现。假设我们不知道这些规则，我们能否根据网格快照（例如，如图9.2所示的一系列快照）来推断它们？尽管我们知道规则最终很简单，但仅从一系列快照来看并不那么明显。可以想象一个修改过的生命游戏，其中单个细胞可以与更大半径内的细胞相互作用。我们将尝试使用神经网络来解决这个问题。

首先，我们必须定义输入和输出。给定生命游戏中一个 $n \times m$ 的细胞网格，一个成功学习了规则的神经网络将能够完美预测在下一个时间步哪些细胞存活和死亡。输入数据由一个 $n \times m$ 的二进制元素数组组成，表示细胞是死亡还是存活。为简单起见，我们将使用恒定边界条件更新网格，但仅使用内部细胞进行训练，因为外部细胞被外部强制为死亡，即规则在边界处被修改。以下代码生成1,000个训练样本输入到Keras：

```
In [14]: from tensorflow import keras

def add_grid_padding(grid):
    return np.pad(grid, pad_width=1, mode='constant', constant_values=0)

def remove_grid_padding(grid):
    return grid[1:-1, 1:-1]

def generate_data(n_sample, n_row, n_col):
    X, Y = [], []
    for _ in range(n_sample):
        grid = add_grid_padding(
            np.random.randint(low=0, high=2, size=(n_row, n_col)))
        updated_grid = update_grid(grid)
        X.append(remove_grid_padding(grid))
        Y.append(remove_grid_padding(updated_grid))
    return np.expand_dims(X, -1), np.expand_dims(Y, -1)

keras.utils.set_random_seed(1)
n_row, n_col = 20, 20
X_train, Y_train = generate_data(n_sample=1000, n_row=n_row, n_col=n_col)
X_train.shape
```

Out[14]: (1000, 20, 20, 1)

注意，我们已将1,000个网格中的每一个扩展为形状 (20, 20, 1) 以适应Keras。最后一个维度对应于输入具有的通道数。在我们的例子中，我们的网格可以被视为一个单通道的灰度“图像”。

我们现在准备使用第9.3.2节图9.12描述的全连接架构来训练神经网络。我们使用 keras.Sequential() 模型指定3层架构：

```
In [15]: input_shape = (n_row, n_col, 1)
model = keras.Sequential([
    keras.Input(shape=input_shape),
    keras.layers.Dense(units=100, activation='relu'),
    keras.layers.Dense(units=1, activation='sigmoid')
])
```

我们首先指定输入数据的形状，添加一个使用ReLU激活函数、包含100个神经元的隐藏层，最后添加一个使用sigmoid激活函数的输出层，用于两个不同的类别。<sup>6</sup>

给定一个实例化的模型，我们现在可以配置训练方法。我们将使用均方误差作为损失函数，通过随机梯度下降进行优化，并使用准确率作为性能指标。然后，我们将在10个训练周期中迭代处理全部1,000个样本，每次迭代使用大小为10的批量。

```
In [16]: SGD = keras.optimizers.SGD(learning_rate=1)
model.compile(loss='mse', optimizer=SGD, metrics=['accuracy'])
model.fit(X_train, Y_train, epochs=10, batch_size=10, verbose=1)
```

<sup>6</sup> 二元分类只需要一个单元，因为给定 P(X = 0)，我们就知道 P(X = 1)。通常，k类分类需要 k − 1 个单元。

```
Out[16]: Epoch 1/10
100/100 [==============================] - 1s 6ms/step - loss: 0.2104 - accuracy: 0.6888
Epoch 2/10
100/100 [==============================] - 1s 7ms/step - loss: 0.2084 - accuracy: 0.6896
...
Epoch 10/10
100/100 [==============================] - 1s 7ms/step - loss: 0.2084 - accuracy: 0.6896
```

经过10个训练周期后，网络在训练数据上的预测准确率优于随机猜测，但远非完美，表明它尚未学习到生命游戏的规则。我们可以尝试增加训练周期的数量，但从第二个到第十个训练周期，网络最小化的损失函数几乎没有变化。也许学习率太快，跳过了感兴趣的极小值，也许批量大小太小，或者也许损失函数不适合衡量二元响应。在我们进行这些以及无数其他潜在调整之前，尝试理解网络学到了什么是有启发性的。通常，由于估计的参数数量庞大，这极其困难。然而，在这个例子中，观察调用 `predict()` 方法所做的预测是有用的。由于我们使用的是sigmoid激活函数，网络的输出是细胞存活的概率。结果表明，对全部1,000个训练样本的预测只产生了两个唯一的概率：

```
In [17]: np.unique(model.predict(X_train))
```

```
Out[17]: array([0.22743931, 0.36943513], dtype=float32)
```

使用对称阈值规则（如果 $p > 0.5$ 则存活，否则死亡），该模型预测生命游戏中的每个细胞在下一次迭代中都会死亡。换句话说，一个简单地预测每个细胞都死亡的模型与神经网络具有相同的准确率。我们可以通过计算下一次迭代训练数据中死亡细胞的数量来验证这一点：

```
In [18]: np.mean(Y_train == 0)
```

```
Out[18]: 0.6896
```

虽然效果不佳，但网络学到了两个特征：它学到了死亡细胞比存活细胞多，并且从相对较大的概率0.37来看，存活细胞更可能保持存活。但它显然未能达到我们学习生命游戏规则的目标。

哪里出了问题？训练后的网络得到的解只是一个远离真正有信息量的极小值的宽局部极小值。事实证明，生命游戏对神经网络来说很难，但并非不可能学习（参见 Springer and Kenyon 2021）。问题之一是我们的*全连接*架构。我们知道在生命游戏中，一个细胞的邻居也决定了它的未来状态。然而，从网络输出的两个唯一概率来看，我们看到它只使用了单个细胞的信息来确定其未来。如果我们使用一种将相邻细胞聚集在一起的架构，它将有助于学习更大的模式。全连接架构的一种变体，称为*卷积神经网络*（CNN），正是这样做的。我们首先通过一个例子来演示：

## 9.4 练习

### 9.1. 探索生命游戏。

(a) 从俄罗斯方块形状的4格初始配置开始玩生命游戏。确保有足够的填充空间以避免边界效应。按照图9.1的方式描述结果。
(b) 考虑一个只有2个滑翔机朝相反方向移动的网格。定义碰撞为滑翔机在相互经过时发生改变的事件。大约有多少种不同的碰撞？碰撞最常见的结果是什么？
(c) 在无限网格上确定图9.15中初始配置的时间演化。假设所有其他细胞初始为死亡状态。系统是否会稳定？

### 9.2. 生命游戏对初始条件的敏感性。

从图9.2中$t = 0$时的网格开始，该网格由以下代码生成：

```python
np.random.seed(1)
grid = np.pad(np.random.randint(low=0, high=2, size=(20, 20)), 1)
```

它在$t = 105$时最终稳定。如果在$t = 0$时翻转1个细胞，是否会达到相同的稳定配置？考虑所有与`grid`仅相差1个细胞的$20 \times 20$个独特初始条件。其中有多少个初始条件在$t = 105$时会导致相同的稳定配置？更一般地，对于每个初始条件，计算在$t = 105$时与`grid`最终$t = 105$稳定配置不同的细胞数量，并绘制差异分布图。是什么区分了最终产生大差异与小但非零差异的初始条件？

### 9.3. 具有周期性边界条件的生命游戏。

修改文本中的生命游戏实现以使用周期性边界条件。具体来说，网格是环绕的，因此右边界上的任何细胞都有左边界上的邻居，顶部边界上的任何细胞都有底部边界上的邻居。因此，所有角细胞都是相连的。通过可视化单个滑翔机的行为来测试你的代码。使用与图9.2相同的初始配置（不包括死亡细胞填充），比较最终稳定的网格。

### *9.4. 随机网格的宏观特性和长期行为。*

随机网格可以形式化为一个网格，其中每个细胞以概率$p$独立于其他细胞初始存活。图9.2中的随机网格设置$p = 0.5$。在本问题中，你将使用周期性边界条件（练习9.3）研究随机网格的特性作为$p$的函数。

- (a) 编写一个函数，以任意起始概率$p \in [0, 1]$初始化一个随机网格。
- (b) 对于给定的网格，编写一个函数来确定达到稳定所需的时间步数，即消亡或由静止生命、振荡器和/或行为可预测重复的飞船组成。由于某些网格可能需要很长时间才能稳定，因此设置最大时间步数参数$T_{\text{max}}$。为随机$20 \times 20$网格校准此参数。它是否强烈依赖于$p$？将未来部分的分析限制在$T_{\text{max}}$内稳定的随机$20 \times 20$网格。
- (c) 使用蒙特卡洛模拟，绘制消亡网格、稳定为静止生命集合的网格以及至少包含一个振荡器或飞船的稳定网格的比例作为$p$的函数。运行足够多的模拟，使标准误差在2%以内。
- (d) 绘制网格首次稳定时存活细胞与总细胞的平均比例作为$p$的函数。这些是细胞渐近密度的估计值。运行足够多的模拟，使标准误差在0.1%以内。
- (e) 快速稳定的网格与需要很长时间才能稳定的网格有何不同？当$p$固定时，例如$p = \frac{1}{2}$，情况如何？
- (f) 研究细胞密度的时间行为。绘制具有不同渐近行为的各种$p$的平均密度随时间的变化。描述你的结果。它们是否符合你的预期？

### 9.5. 六边形网格上的生命游戏。

通过改变规则和/或几何形状，生命游戏有许多变体。在这里，你将在六边形网格上实现2种不同的规则集。

- (a) 表示六边形网格的一种方法是使用二维数组，其中每隔一行偏移。一个$3 \times 3$数组对应于图9.16中的六边形网格，其中每个六边形细胞由相应的数组索引标记。相应地修改`update_grid()`，使用相同的细胞更新规则，但现在每个细胞有6个而不是8个邻居。
- (b) 修改`play()`以像图9.16那样可视化六边形网格。没有`pcolormesh()`的六边形网格等效函数，因此一种方法是将每个六边形单独绘制为补丁。补丁列表构成一帧，然后可以附加到`ims`。例如，要在`Axes` `ax`上绘制位于$(x, y)$、半径为$r$的单个六边形补丁，请使用

```python
from matplotlib.patches import RegularPolygon
hexagon = RegularPolygon((x, y), numVertices=6, radius=r)
ax.add_patch(hexagon)
```

通过播放图9.16中的$t = 0$配置来测试你的代码。它应该在$t = 7$时收敛到静止生命。网格可以用以下代码初始化：

```python
np.random.seed(1)
grid = np.pad(np.random.randint(low=0, high=2, size=(8, 8)), 1)
```

- (c) 描述一些常见的静止生命。你遇到或能想到的最大的静止生命是什么？你能找到一个振荡器吗？
- (d) 根据你的喜好修改更新规则。例如，有人可能反对原始生命游戏的更新，因为现在邻居少了2个。描述出现的常见模式。

### 9.6. 纳格尔-施雷肯伯格模型中的参数变化。

(a) 考虑确定性极限$p_{\text{slow}} = 0$，长度为100，$v_{\text{max}} = 5$。绘制时间平均流量作为密度的函数。发生了什么样的转变，在什么临界密度$\rho_\star$？对于$\rho > \rho_\star$，在初始瞬态之后，为什么在时空图中每辆车似乎每个时间步向后移动1个细胞？对于$\rho < \rho_\star$有什么不同？

(b) 将速度限制修改为两个极端：$v_{\text{max}} = 1$和$v_{\text{max}} = 25$。模型的解释如何变化？你在时空图和平均流量与密度图中观察到什么差异（如果有的话）？

### 9.7. 具有开放边界的Nagel–Schreckenberg模型。

将长度为 $L$ 的道路单元标记为 $x = 0, 1, \dots, L - 1$。开放边界条件更为复杂，因为对于最接近 $x = L - 1$ 的车辆，没有明确定义的交互作用。例如，在 $x = L$ 处可能有一辆我们看不见的车，它应该让当前车辆减速。此外，随着车辆驶出道路，我们观察到的车辆数量（因此密度）会发生变化。每当一辆车驶出时就在 $x = 0$ 处添加一辆车是有问题的，因为那里可能已经有一辆车了。引入概率性的进入和离开率是一种补救措施，你将在此处进行探索。

- (a) 按如下方式修改文本中的 `Road.update()` 方法以处理开放边界。在进行任何更新之前，如果 $x = 0$ 处没有车，则以概率 $p_{\text{ent}}$ 添加一辆速度为 $v = v_{\text{max}}$ 的车。像往常一样更新除最接近 $x = L$ 的车辆之外的所有车辆。对于边界车辆，假设其路径上没有车。然后，如果其更新后的位置 $x' \ge L$，则以概率 $p_{\text{exit}}$ 将其移除，并设置 $x' = L - 1$，速度 $v' = 0$。
- (b) 制作一对类似于图9.4的时空图，其中 $v_{\text{max}} = 5$ 且 $p_{\text{slow}} = 0.1$，选择参数 $p_{\text{ent}}$ 和 $p_{\text{exit}}$ 使得密度具有可比性。评论你的结果。
- (c) 由于密度不再是道路的固定属性，一个有用的替代度量是时间平均密度——在 $T$ 个时间步内占据固定单元的平均车辆数。这个定义类似于时间平均流量。绘制平均流量作为平均密度的函数。识别从自由流到交通拥堵的临界（时间平均）密度 $\bar{\rho}_*$。$\bar{\rho}_*$ 是否取决于你测量哪个单元？

### 9.8. 研究倍周期分岔。

我们已经看到，逻辑斯蒂映射中的倍周期级联会导致混沌。在这个练习中，你将找到倍周期分岔发生的位置，并证明它们在其他周期窗口中也会导致混沌。

- (a) 编写一个算法，用于确定由逻辑斯蒂映射生成的值序列 $[x_0, x_1, \dots, x_T]$ 是否存在周期轨道及其周期。请记住，某些轨道可能收敛非常缓慢，因此请在你的算法中建立一个合理的小精度水平。
- (b) 在第一次倍周期分岔发生之前测试你的算法，例如 $r = 0.749$（接近 $r = \frac{3}{4}$）。你的算法是否正确检测到周期为1？如果没有，为什么，以及如何修复它？*提示：* 绘制 $x_t$ 随时间变化的图可能会有所帮助。相隔1个和2个时间步的值之间有什么区别，它们与你的精度水平相比如何？
- (c) 修改你的算法以准确确定倍周期分岔点 $r_p$ 的位置，其中 $p$ 是分岔后轨道的关联周期。哪些参数控制你能获得的 $r_p$ 值的精度？计算得到 $r_2 = \frac{3}{4}$ 是一个很好的基准。提示：一个简单但高效的实现可以基于二分算法。
- (d) 获得 $r_2, r_4, r_8, \dots, r_{64}$ 至少4位数字的精度。然后计算连续 $r_p$ 点之间距离的比率以估计费根鲍姆常数，例如 $(r_{32} - r_{16})/(r_{64} - r_{32})$。你得到的值与 $\delta = 4.669...$ 有多接近？使用你的估计值，预测 $r_{256}$ 的位置，并尝试用你的算法找到它。估计 $r_\infty$（即混沌）开始的位置。
- (e) 对从 $r = 0.96$ 附近开始的周期3窗口重复(d)，找到 $r_3, r_6, \dots, r_{96}$ 以及 $\delta$ 的估计值。使用你的数据，预测窗口结束的位置，并与仅从分岔图做出的估计进行比较。

### 9.9. 逻辑斯蒂映射中的自相似性。

- (b) 修改 `bifurcation_plot()`，以便你可以在任何放大区域 $[x_{\min}, x_{\max}] \times [r_{\min}, r_{\max}]$ 上生成分岔图。确保在放大区域中绘制了 `n_keep` 个点。使用你的修改来放大 $r = 0.96$ 附近周期3窗口的任何分支，这是混沌出现后最大的周期窗口。在结果最大的窗口中添加另一级放大。将你的图与图9.8（右）进行比较。
- (b) 自相似性并非周期3窗口所独有。在 $r = 0.92043$ 附近有一个周期11窗口。找到它，然后放大11个分支中的任何一个。

### 9.10. 一维中的其他混沌映射。

对于每个映射，计算周期1的平衡点并表征其稳定性，创建一个交互式演化小部件，并绘制分岔图。将你的结果与逻辑斯蒂映射进行比较和对比。

- (a) 探索正弦映射：
    $$x_{t+1} = r \sin(\pi x_t), \quad r \in [0, 1], x_t \in [0, 1].$$
    视为在 $\pi/2$ 处的泰勒展开，正弦映射包含所有偶数次幂的非线性，而不仅仅是二次项。
- (b) 探索帐篷映射：
    $$x_{t+1} = r \times \begin{cases} x_t/s & \text{if } x_t < s, \\ (1 - x_t)/s & \text{if } x_t > 1 - s, \\ 1 & \text{otherwise}, \end{cases}$$
    这是一个双参数映射，$r \in [0, 1]$ 且 $s \in (0, \frac{1}{2}]$，定义域为 $x_t \in [0, 1]$。其名称来源于 $s = \frac{1}{2}$ 时的形状。参数 $s$ 的作用是什么？分别考虑 $s = \frac{1}{2}$ 和 $s = 0.49$ 的情况。为什么当 $s = \frac{1}{2}$ 时，混沌出现后没有周期窗口？

### 9.11. XOR问题。

考虑图9.10中的简单神经网络。我们已经证明，对于二进制输入 $x_1$ 和 $x_2$ 以及适当选择的参数 $w_1$、$w_2$ 和 $b$，该网络有效地充当逻辑与运算符，即当 $x_1 = x_2 = 1$ 时 $y = 1$，否则 $y = 0$。证明这种简单的网络架构无法复制异或运算符（exclusive or）的行为，即

$$y = \begin{cases} 1 & \text{if } (x_1, x_2) \in \{(1, 1), (0, 0)\}, \\ 0 & \text{if } (x_1, x_2) \in \{(0, 1), (1, 0)\}. \end{cases}$$

引入一个带有ReLU激活函数的隐藏层，并指定一个具有示例参数值的架构来复制异或运算符。

### 9.12. 神经网络作为函数逼近器。

- (a) 根据以下方式生成 $n$ 个训练数据样本：
    $$x \sim \mathcal{N}(0, 1),$$
    $$y = x + \mathcal{N}(0, 1),$$
    其中 $\mathcal{N}(\mu, \sigma^2)$ 表示来自均值为 $\mu$、方差为 $\sigma^2$ 的正态分布的随机值，例如 `x = np.random.randn(n)`。我们本质上生成的是符合直线 $y = x$ 的数据，但带有随机波动。使用你选择的 $n$ 训练一个全连接神经网络。绘制原始数据并叠加两条曲线：理论解 $y = x$ 和你训练好的网络的预测。现在对各种 $n$ 重复此操作。神经网络通常能表示真实直线的（近似）最小样本量 $n$ 是多少？
- (b) 重复(a)，但针对更复杂的高斯函数：
    $$x \sim \mathcal{N}(0, 1),$$
    $$y = e^{-x^2} + \mathcal{N}(0, 1),$$
- (c) 现在扩展到二维，即 `x = np.random.randn(n, n)`，并在两种复杂度之间变化：一个平面和一个二维高斯函数。最小样本量大约需要大多少？
- (d) 进一步扩展到十维。由于我们无法可视化十维高斯函数的拟合程度，你需要确定一个度量标准来衡量神经网络的性能。随着维度的增加，（近似的）最小样本量如何缩放？

### 9.13. 图像识别。

像识别手写数字这样的视觉任务对人类来说很简单，但对基于逻辑的程序来说却非常困难。神经网络绕过了创建大量规则集的需要，这些规则有许多例外以适应不同的风格，但有一个重要的注意事项——它们需要大量高质量的训练数据。

- (a) 我们从使用MNIST手写数字图像数据集的经典示例开始。使用以下代码加载数据：
    ```python
    In [27]: (X_train, y_train), (X_test, y_test) = (
        keras.datasets.mnist.load_data())
    y_train = keras.utils.to_categorical(y_train)
    y_test = keras.utils.to_categorical(y_test)
    ```
    熟悉数据并可视化一些图像。`to_categorical()` 工具函数的作用是什么，为什么在训练神经网络之前需要它？
- (b) 训练一个具有单个隐藏层的前馈神经网络来识别图像中的数字。评估其在测试数据上的准确性。一旦你有一个比随机猜测更好的网络，花一些时间优化网络以提高准确性。建议包括调整参数、更改架构或尝试卷积神经网络。解释为什么你的更改产生了它们的效果。一旦你有一个运行良好的网络，可视化一些其预测不正确的图像，并评论你的发现。
- (c) 让我们从不同的角度重新审视我们的生命游戏示例。假设我们想回答一个更普遍的问题：给定游戏当前状态的图像，分类棋盘是否会在100个时间步内稳定下来。你认为这比学习游戏规则更难还是更容易？证明你的答案。
- (d) 实现(c)中描述的分类器。有关生成数据的更多详细信息，请参见练习9.4。

## 参考文献

K. Nagel and M. Schreckenberg. A cellular automaton model for freeway traffic. *Journal de Physique I*, 2(12):2221–2229, 1992.

J. M. Springer and G. T. Kenyon. It is hard for neural networks to learn the game of life. In *2021 International Joint Conference on Neural Networks (IJCNN)*, pages 1–8. IEEE, 2021.

S. H. Strogatz. *Nonlinear dynamics and chaos*. (Westview Press, Cambridge, MA), 1994.

J. Wang. *Computational modeling and visualization of physical systems with Python*. (Wiley, New York), 2016.

# 程序清单

本附录列出了文中讨论的大多数完整的Python（.py）程序。所有程序，包括Jupyter notebook（.ipynb）格式的程序，均可在线获取：

- https://github.com/com-py/intro

此外，部分GlowScript和Trinket程序也可在以下地址获取：

- GlowScript: https://www.glowscript.org/#/user/jaywang/folder/intro/
- Trinket: https://github.com/com-py/intro

## A.1 第3章程序

**程序 A.1.1** 使用IPywidgets进行交互式计算。

```
### 参见下方在线程序链接
```

参见第3章程序 p1-ipywidgets，在线地址：https://github.com/com-py/intro。

**程序 A.1.2** 使用Matplotlib小部件进行交互式计算。

```python
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider, RadioButtons, CheckButtons
import numpy as np

x = np.linspace(-1, 1, 101)    # 网格

def updatefig(*args):           # 更新图形数据
    k = slider.val
    if func.value_selected == fs[0]:    # sin
       f = np.sin(k*np.pi*x)
    else:
        f = np.cos(k*np.pi*x)
    if refresh.get_status()[0]:    # 复选框0的值
        plot.set_ydata(f)
        ax.set_ylim(min(f), max(f))
    fig.canvas.draw_idle()

fig = plt.figure()
fig.canvas.set_window_title('交互式绘图')
fig.subplots_adjust(left=0.15, bottom=0.35, top=.95)
ax = fig.add_subplot(111)
plot = ax.plot(x, [0]*len(x))[0]

axes = fig.add_axes([.15, .20, .75, .03])    # k滑块
slider = Slider(axes, '$k$', 0, 2, 1)        # 范围，初始值
slider.on_changed(updatefig)

fs = ['sin', 'cos']                          # 单选按钮
rbox = fig.add_axes([.15, .02, .15, .15])
func = RadioButtons(rbox, fs, 0)             # 活动项 = sin (0)

cbox = fig.add_axes([.4, .02, .15, .15])     # 复选框，实时+额外
refresh = CheckButtons(cbox, ['refresh', 'extra'], [1,0])
func.on_clicked(updatefig)
refresh.on_clicked(updatefig)

updatefig(None)
plt.show()
```

#### 程序 A.1.3 使用Matplotlib进行动画。

```
### 参见下方在线程序链接
```

参见第3章程序 p3-matplotam.ipynb，在线地址：https://github.com/com-py/intro。

#### 程序 A.1.4 使用VPython进行3D可视化。也可在GlowScript中使用。

```python
import vpython as vp

scene = vp.canvas(title=('右键拖动改变视角，' +
                     '双击拖动缩放'))
ball = vp.sphere()
box = vp.box(pos=vp.vector(0,0,-1.1), length=10, height=5, width=.2,
             color=vp.color.cyan)

t = 0
while t<10:
    vp.rate(10)
    ball.pos = vp.vector(2*vp.sin(2*t),0,0)
    t = t + 0.1
```

#### 程序 A.1.5 使用Sympy进行符号计算。

```
### 参见下方在线程序链接
```

参见第3章程序 p5-sympy.ipynb，在线地址：https://github.com/com-py/intro。

#### 程序 A.1.6 Numpy库。

```
### 参见下方在线程序链接
```

参见第3章程序 p6-numpy.ipynb，在线地址：https://github.com/com-py/intro。

#### 程序 A.1.7 使用Scipy进行科学计算。

```
### 参见下方在线程序链接
```

参见第3章程序 p7-scipy.ipynb，在线地址：https://github.com/com-py/intro。

#### 程序 A.1.8 Numba优化。

```python
import numpy as np, time
from numba import jit

@jit                     # 优化
def calc(u0, u1):
    u2 = - u0
    for n in range(1, N-1):
        u2[n] += u1[n-1] + u1[n+1]    # 左，右
    return u2

N = 5000
u0 = np.random.random(N)
u1 = 0.9*u0

tc = time.perf_counter()
for i in range(2000):
    u2 = calc(u0, u1)
    u0, u1 = u1, u2

tc = time.perf_counter() - tc
print(tc)
```

## A.2 第4章程序

### 程序 A.2.1 曲线拟合。

```python
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt
from numpy.random import random
import numpy as np

def lin(t, a, b):
    return a + b*t

def quad(t, a, b, c):
    return a + b*t + c*t*t

N = 101
t = np.linspace(0, 0.5, N)
x = 5*t - 4.9*t*t + 0.2*random(N)

cl = curve_fit(lin, t, x)[0]
cq = curve_fit(quad, t, x)[0]
print(cl, cq)

plt.plot(t, x, 'o')
plt.plot(t, lin(t, cl[0], cl[1]), 'k--')
plt.plot(t, quad(t, cq[0], cq[1], cq[2]), 'r-')
plt.xlabel('t (s)'), plt.ylabel('f (m)')
plt.show()
```

### 程序 A.2.2 定位最小值和最大值。

```python
import numpy as np
import matplotlib.pyplot as plt

def minmax(y):    # 返回最小值和最大值的索引
    mini = (y[1:-1]<=y[:-2])*(y[1:-1]<=y[2:])    # 最小值数组
    maxi = (y[1:-1]>=y[:-2])*(y[1:-1]>=y[2:])    # 最大值数组
    mini = 1 + np.where(mini)[0]                  # 最小值索引
    maxi = 1 + np.where(maxi)[0]                  # 最大值索引
    return mini, maxi

x = np.linspace(0, 5, 100)
y = np.exp(-x/2)*np.sin(2*np.pi*x)
mini, maxi = minmax(y)

plt.plot(x, y, '-o', mfc='none')                  # 空心圆标记
plt.plot(x[mini], y[mini], 'kv', label='最小值')
plt.plot(x[maxi], y[maxi], 'r^', label='最大值')
plt.legend()
plt.xlabel('x')
plt.ylabel('y')
plt.show()
```

## A.3 第5章程序

### 程序 A.3.1 理想抛体运动。

```python
import matplotlib.pyplot as plt
import numpy as np

g = 9.8
a = np.array([0.0, -g])
r = np.array([0.0, 0.0])
v = np.array([4.0, 9.0])
dt = 0.1
t = 0.0
tlist = []
rlist = []
vlist = []
for i in range(20):
    tlist.append(t)
    rlist.append(r)
    vlist.append(v)
    r = r + v*dt
    v = v + a*dt
    t = t + dt

rlist = np.array(rlist)
vlist = np.array(vlist)

plt.plot(tlist, rlist[:,0], tlist, rlist[:,1])
plt.xlabel('时间 (s)')
plt.ylabel('x, y (m)')
plt.figure()
plt.plot(tlist, vlist[:,0], tlist, vlist[:,1])
plt.xlabel('时间 (s)')
plt.ylabel('vx, vy (m/s)')
plt.show()
```

### 程序 A.3.2 考虑阻力的现实抛体运动。也可在GlowScript中使用。

```python
import matplotlib.pyplot as plt
import numpy as np
c1 = 0.0
c2 = 0.2
g = 9.8
ag = np.array([0.0, -g])
r = np.array([0.0, 0.0])
v = np.array([4.0, 9.0])
dt = 0.1
t = 0.0
tlist = []
rlist = []
vlist = []
while r[1] >= 0.0:    # y位置高于0
    tlist.append(t)
    rlist.append(r)
    vlist.append(v)
    speed = np.sqrt(v[0]**2 + v[1]**2)
    a = ag - c1*v - c2*speed*v
    r = r + v*dt
    v = v + a*dt
    t = t + dt

rlist = np.array(rlist)
vlist = np.array(vlist)

plt.plot(tlist, rlist[:,0], tlist, rlist[:,1])
plt.xlabel('时间 (s)')
plt.ylabel('x, y (m)')
plt.figure()
plt.plot(tlist, vlist[:,0], tlist, vlist[:,1])
plt.xlabel('时间 (s)')
plt.ylabel('vx, vy (m/s)')
plt.show()
```

### 程序 A.3.3 二维简谐振子。也可在GlowScript中使用。

```python
import matplotlib.pyplot as plt
import numpy as np
omega = 1.0
r = np.array([1.0, 1.5])
v = np.array([1.0, 0.0])
dt = 0.1
t = 0.0
tlist = []
rlist = []
while t < 10.0:
    tlist.append(t)
    rlist.append(r)
    r = r + v*dt
    a = - omega**2 * r
    v = v + a*dt
    t = t + dt

rlist = np.array(rlist)

plt.plot(tlist, rlist[:,0], tlist, rlist[:,1])
plt.xlabel('时间 (s)')
plt.ylabel('x, y (m)')
plt.figure()
plt.plot(rlist[:,0], rlist[:,1])
plt.xlabel('x (m)')
plt.ylabel('y (m)')
plt.show()
```

### 程序 A.3.4 行星运动。也可在GlowScript中使用。

```python
import matplotlib.pyplot as plt
import numpy as np
import vpython as vp

GM = 4*np.pi**2
r = np.array([1.0, 0.0])
v = np.array([0.0, 2*np.pi])
dt = 0.01
rlist = []
t = 0.0
scene = vp.canvas(background=vp.vector(.0, .20, 1))
star = vp.sphere(radius=0.1, color=vp.color.yellow)
planet = vp.sphere(radius=0.1, texture=vp.textures.earth)
trail = vp.curve(radius=0.005)

while t < 2.0:
    vp.rate(20)
    planet.pos=vp.vector(r[0], r[1], 0.)
    trail.append(planet.pos)
    rlist.append(r)
    r = r + v*dt
    rmag = np.sqrt(r[0]**2 + r[1]**2)
    a = - GM * r/rmag**3
    v = v + a*dt
    t = t + dt
```

### 程序 A.3.5 电磁场中的运动。

```python
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
import numpy as np

def paraperp(v, B):     # project para // and perp _|_ velocities
    vpara = np.dot(v,B) * B/np.dot(B, B)
    vperp = v - vpara
    mperp = np.sqrt(np.dot(vperp, vperp))
    return vpara, vperp, mperp

E = np.array([0, 0.0, 1.e4])
B = np.array([1.0, 0.0, 0.0])
qm = 1.0            # q/m
dt = 0.01
t = 0.0
r = np.array([0., 0., 0.])
v = np.array([2.e4, 1.e5, 0.])
rlist = []
while t < 20.0:
    rlist.append(r)
    r = r + v*dt/2            # half step r at midpoint

    v = v + qm*E*dt/2         # half step by E field
    vpara, vperp, mperp0 = paraperp(v, B)

    a = qm*np.cross(v, B)    # full step by B field
    v = v + a*dt
    vpara, vperp, mperp = paraperp(v, B)
    vperp = vperp*mperp0/mperp      # correct magnitude
    v = vpara + vperp

    v = v + qm*E*dt/2         # 2nd half step by E field
    r = r + v*dt/2            # 2nd half step r
    t = t + dt

rlist = np.array(rlist)/np.max(np.abs(rlist))    # scale r
ax = plt.subplot(111, projection='3d')
ax.plot(rlist[:,0], rlist[:,1], rlist[:,2])
ax.set_xlabel('x (arb)'), ax.set_ylabel('y (arb)')
ax.set_zlabel('z (arb)'), ax.set_zlim(-.5 ,0)
plt.show()
```

## A.4 第6章的程序

### 程序 A.4.1 正常模式的符号确定。

```python
### See links to online programs below
```

参见第6章程序 p1-normalmodes.ipynb，可在线访问 https://github.com/com-py/intro。

### 程序 A.4.2 耦合三体振荡器。

```python
import matplotlib.pyplot as plt
import numpy as np

k1, k2 = 1.0, 1.0
m1, m2, m3 = 1.0, 3.0, 1.0
u = np.array([1.0, 0.0, 0.5])
v = np.array([0.0, 0.0, 0.0])

t, dt = 0.0, 0.1
tlist, ulist = [], []
while t < 20.0:
    tlist.append(t)
    ulist.append(u)

    u = u + 0.5*v*dt          # leapfrog
    f12 = -k1*(u[0]-u[1])
    f23 = -k2*(u[1]-u[2])
    a = np.array([f12/m1, -f12/m2 + f23/m2, -f23/m3])
    v = v + a*dt
    u = u + 0.5*v*dt
    t = t + dt

ulist = np.array(ulist)
plt.plot(tlist, ulist[:,0], tlist, ulist[:,1], '-.', tlist, ulist[:,2], '--')
plt.xlabel('time (s)')
plt.ylabel('$u_{1,2,3}$ (m)')
plt.show()
```

### 程序 A.4.3 弦上的波。

```python
import matplotlib.pyplot as plt, numpy as np
import matplotlib.animation as am
from numba import jit

@jit                              # optimization
def waves(u0, u1):
    u2 = 2*(1-b)*u1 - u0          # unshifted terms
    for i in range(1, len(u0)-1):
        u2[i] += b*( u1[i-1] + u1[i+1] )  # left, right
    return u2

def updatefig(*args):              # args[0] = frame
    global u0, u1
    u2 = waves(u0, u1)
    u0, u1 = u1, u2
    plot.set_data(x, u0)  # update data

N, b = 100, 1.0  # number of points, beta^2
x = np.linspace(0., 1., N)
u0 = np.sin(np.pi*x)**2  # initial cond
u1 = 0.98*u0

fig = plt.figure()
plot = plt.plot(x, u0)[0]  # create plot object
ani = am.FuncAnimation(fig, updatefig, interval=5)  # animate
plt.axis('off')  # don't need axes
plt.ylim(-1.2,1.2)
plt.show()
```

## 附录 A：程序列表

### 程序 A.4.4 弦上的驻波。

```python
from scipy.linalg import eigh  # eigenvalue solver
import numpy as np, matplotlib.pyplot as plt

N = 101  # number of grids
x = np.linspace(0., 1., N)  # grids

A = np.diag([2.]*(N-2))  # diagonal
A += np.diag([-1.]*(N-3),1) + np.diag([-1.]*(N-3),-1)  # off diags
A = A/(x[1]-x[0])**2  # delta x = x_1 - x_0

lamb, X = eigh(A)  # solve for eigenvals and eigenvecs

sty = ['-','--','-.',':']
print (np.sqrt(lamb[:len(sty)])/np.pi)  # wave vector k/pi

for i in range(len(sty)):  # plot a few standing waves
    Xi = np.insert(X[:,i], [0, N-2], [0., 0.])  # insert end points
    plt.plot(x, Xi, sty[i], label=repr(i+1))

plt.xlabel('$x$'), plt.ylabel('$X$')
plt.legend(loc='lower right'), plt.show()
```

## A.5 第7章的程序

### 程序 A.5.1 时间膨胀。

```python
import numpy as np, matplotlib.pyplot as plt
import matplotlib.animation as am
from matplotlib.widgets import Slider

def updatefig(*args):  # args[0] = time counter
    n = args[0]
    if n < len(x):
        xn = x[n-1]
        w = 0.1/gamma  # contracted width
        boxx = [xn - w, xn - w, xn + w, xn + w]  # car
        boxy = [0, .1, .1, 0]
        plot[0].set_data(x[:n], y[:n])                # lab
        plot[1].set_data([xn, xn], [y[n-10],y[n-1]])  # light beam
        plot[2].set_data(boxx, boxy)
        labtxt.set_position((.9*L, .8))               # time update
        labtxt.set_text(r'$\beta$='+repr(slider.val)[:4]    # 4 digits
                        + '\n' + repr(tlab[n])[:4])
        cartxt.set_position((xn-0.2*w, .12))
        cartxt.set_text(repr(tcar[n])[:4])

def animate(dummy):
    global x, y, tlab, tcar, L, gamma, labtxt, ani

    beta = slider.val
    gamma = 1./np.sqrt((1-beta)*(1+beta))
    y = 1 - np.abs(np.linspace(-1,1,201))    # up/down parts
    L = beta*gamma                           # half way point
    x = np.linspace(0, 2*L, len(y))          # grid
    tcar = np.linspace(0, 2, len(y))         # proper time (train)
    tlab = gamma*tcar                        # time dilation (lab)
    ax.set_xlim(-.05, max(.2,2.1*L)), ax.set_ylim(0,1)
    labtxt = ax.text(.9*L,.8, '', color='blue')     # lab time, new each run
    ani = am.FuncAnimation(fig, updatefig, interval=1)

fig = plt.figure()
fig.canvas.set_window_title('Time dilation')
fig.subplots_adjust(left=0.15, bottom=0.35, top=.95)    # setup for slider
ax, z = fig.add_subplot(111), [0]
plot = ax.plot(z, z, '-', z, z, '-or', z, z, '-r')      # 3 curves
ax.set_xlabel('$x$ (arb)'), ax.set_ylabel('$y$ (arb)')
cartxt = ax.text(.2, .2, '', color='red')                # train time

axes = fig.add_axes([.15, .20, .75, .03])               # beta slider
slider = Slider(axes, r'$\beta$', 0, .99, .5)           # range, init val
slider.on_changed(animate)       # link slider to animate
animate(None)
plt.show()
```

### 程序 A.5.2 双缝干涉。

```python
import numpy as np, matplotlib.pyplot as plt
from matplotlib.widgets import Slider, RadioButtons

def singleslit(lamda, x0, w, h, N=10):
    k = 2*np.pi*1.e9/lamda        # wave vector (conv from nm)
    theta = np.arctan(x/h)
    r = np.sqrt(h*h + x*x)
    d = np.linspace(-w/2, w/2, N)   # divisions
    psi = 0.0
    for s in d - x0:    # offset origin
        r1 = np.sqrt(r*r +s*s - 2*r*s*np.sin(theta))
        psi += np.exp(1j*k*r1)/r1
    return psi/N        # normalize

def updatefig(dummy):      # called when paras are changed
    lamda, w, d = sliders[0].val, sliders[1].val, sliders[2].val
    psi = singleslit(lamda, -1.e-6*d/2, 1.e-6*w, h)    # slit 1
    if button.value_selected == items[1]:   # slit 2
        psi = (psi + singleslit(lamda, 1.e-6*d/2, 1.e-6*w, h))/2
    intensity = np.abs(psi)**2
    plot.set_ydata(intensity)
    ax.set_ylim(0, max(intensity))
    fig.canvas.draw_idle()

h = 1.0     # dist to screen (m)
x = np.linspace(-.1*h, .1*h, 1000)       # grids on screen
vars = [r'$\lambda$, nm', 'w, $\mu$m', 'd, $\mu$m']     # lamda (nm), w, d (micron)
vals = [[400, 800, 600], [0, 20, 10], [0, 100, 50]]     # min, max, start

fig = plt.figure()
fig.canvas.set_window_title('Double slit interference')
ax = fig.add_subplot(111)
fig.subplots_adjust(left=0.15, bottom=0.35, top=.95)
plot = ax.plot(x, 0*x, '-r', lw=2)[0]   # initiate plot
plt.xlabel('$x$ (m)'), plt.ylabel('Intensity (arb.)')

sliders = []                       # draw sliders at bottom
xw, yw, offset, dx, dy = .15, .20, .05, .5, .03     # widgets pos.
for i in range(len(vars)):
    axes = fig.add_axes([xw, yw-i*offset, dx, dy])
    sliders.append(Slider(axes, vars[i], vals[i][0], vals[i][1], vals[i][2]))
    sliders[i].on_changed(updatefig)

items = ['single slit', 'double slit']  # add buttons
baxes =fig.add_axes([.75, .1, .15, .15])
button = RadioButtons(baxes, items, 1)  # active = double slit (1)
button.on_clicked(updatefig)

updatefig(0)
plt.show()
```

### 程序 A.5.3 拟合箱中的波函数。

```python
import numpy as np, matplotlib.pyplot as plt
from matplotlib.widgets import Slider

def updatefig(dummy):       # called when paras are changed
    A, B, n = sliders[0].val, sliders[1].val, sliders[2].val
    psi = A*np.sin(n*np.pi*x) + B*np.cos(n*np.pi*x)
    plot.set_ydata(psi)
    ax.set_ylim(-1.2,1.2)
    ax.set_xlim(0, 1)
    fig.canvas.draw_idle()       # necessary?

x = np.linspace(0, 1, 100)       # x grids
vars = ['A', 'B', 'n']           # A sin(kx) + B cos(kx)
vals = [[0, 1, 0.5], [0, 1, 0.5], [0, 10, 5.2]]     # min, max, start

fig = plt.figure()
fig.canvas.set_window_title('Square well potential')
ax = fig.add_subplot(111)
fig.subplots_adjust(left=0.15, bottom=0.35, top=.95)
plot = ax.plot(x, 0*x, '-r', lw=2)[0]     # initiate plot
plt.axhline(0, ls='--')           # y=0 axes
plt.text(.2, .8, '$A\, \sin(n\pi x) + B\, \cos(n \pi x)$')
```

### 程序 A.5.4 可视化量子态。

```python
import numpy as np, matplotlib.pyplot as plt
from matplotlib.widgets import Slider
from numba import jit

def pot(x):  # change to your own
    return 0.5*x*x  # make sure to adjust Emin/Emax below

Emin, Emax = 0., 5.  # adjust according to pot(x)
R = 5.  # large enough so wf(+/- R) small
N = 200
m = N//2 + 5  # off-center matching point, must be > N/2
x, dx = np.linspace(-R, R, N+1, retstep=True)
V = np.vectorize(pot)(x)  # vectorize pot just in case

@jit
def compute(E):  # integrate Sch. eqn.
    wfu = np.zeros(m+1)  # init nonzeros
    wfd = np.zeros(m+1)
    wfu[1], wfd[1] = 1., 1.
    pfac = 2*(1 + dx*dx*(V-E))
    for i in range(1, m):
        wfu[i+1] = pfac[i]*wfu[i] - wfu[i-1]  # upward march
        wfd[i+1] = pfac[N-i]*wfd[i] - wfd[i-1]  # downward
    wfd = wfd*wfu[m]/wfd[N-m]  # normalize at match pt
    dfu = (wfu[m] - wfu[m-2])  # df/dx at m-1
    dfd = (wfd[N-m] - wfd[N-m+2])
    wfd = wfd[:N-m+1]  # from the matching pt up
    return wfu, np.flip(wfd), dfu, dfd

def updatefig(dummy):  # called when paras are changed
    E = slider.val
    wfu, wfd, dfu, dfd = compute(E)
    err = (dfd-dfu)/max(abs(dfu),abs(dfd))
    scale = max(max(abs(wfu)), max(abs(wfd)))
    plot1.set_ydata(wfu/scale)
    plot2.set_ydata(wfd/scale)
    etxt.set_text('E=' + repr(E)[:5])
    dtxt.set_text('$\Psi$ err%=' + repr(err*100)[:4])
    if abs(err) < 0.05:  # good state 5% level
        num = float(repr(E)[:5])
        if min(abs(1-np.array(good)/num)) > 0.05:  # a likely distinct state
            good.append(num)
    allowed.set_text('Allowed E:' + str(good[1:]))
fig = plt.figure()
fig.canvas.set_window_title('Visualizing quantum states')
ax = fig.add_subplot(111)
fig.subplots_adjust(left=0.15, bottom=0.35, top=.95)
ax.plot(x, V/max(abs(V)+1.e-9), 'k-')   # add small num if V=0
plot1 = ax.plot(x[:m+1], 0*x[:m+1], 'b-', lw=2)[0]  # initiate plots
plot2 = ax.plot(x[m:], 0*x[m:], 'r-', lw=2)[0]
plt.axvline(x[m], ls=':')              # match pt
etxt = ax.text(-R, -.5, '')
dtxt = ax.text(x[m+10], .95, '')
good = [1.e10]
allowed = ax.text(-R, -.9, '')
plt.xlabel('$x$ (a.u.)'), plt.ylabel('$\Psi$ (arb.)')
plt.ylim(-1.1,1.1)
axes = fig.add_axes([.1, .20, .8, .03])           # energy slider
slider = Slider(axes, 'E', Emin, Emax, Emin)     # range, init val
slider.on_changed(updatefig)
updatefig(slider.val)

plt.show()
```

## 附录 A：程序清单

### 程序 A.5.5 量子计算机模拟器。

```python
import numpy as np
from numpy.random import random

def Qubit():        # returns spin up [1,0]
    return np.array([1, 0])

def H(qubit):        # Hadamard gate
    hg = np.array([[1,1], [1,-1]])/np.sqrt(2.0)
    return np.dot(hg, qubit)

def M(qubit):        # Measurement
    return np.dot([1, 0], qubit)

s = 0.0     # spin count
N = 1000   # samplings
for i in range(N):
    q = Qubit()
    hq = H(q)
    c1 = M(hq)       # amplitude
    r = random()
    if (r < c1**2): # spin up
        s = s + 1.0
print('Probability of spin up:', s/N)
```

### 程序 A.5.6 格罗弗搜索方法。

```python
### See links to online programs below
```

参见第 7 章程序 p6-grover.ipynb，可在线访问 https://github.com/com-py/intro。

## A.6 第 8 章的程序

### 程序 A.6.1 核衰变。

```python
from numpy.random import random
import matplotlib.pyplot as plt

p = 0.05
N = 1000
Nlist = []

while N>10:
    Nlist.append(N)
    dN = 0
    for _ in range(N):
        if random() < p:
            dN = dN - 1
    N = N + dN

plt.plot(range(len(Nlist)), Nlist, '.')
plt.xlabel('time (arb.)')
plt.ylabel('$N$')
plt.show()
```

### 程序 A.6.2 布朗运动。

```python
import numpy as np
from numpy.random import random
import matplotlib.pyplot as plt
import matplotlib.animation as am

def move():
    for i in range(N):
        fac = np.exp(-b*dt)
        r[i] += v[i]*(1-fac)/b
        v[i] = v[i]*fac
        phi = random()*2*np.pi          # apply kick
        v[i] += [dv*np.cos(phi), dv*np.sin(phi)]

def updatefig(*args):                 # update figure data
    move()
    plot.set_data(r[:,0], r[:,1])      # update positions
    return [plot]                      # return plot object

N = 500
r = np.zeros((N, 2))
v = np.zeros((N, 2))
b = 0.1
dt = 0.1
dv = 0.002 # impulse

fig = plt.figure()
plt.subplot(111, aspect='equal')
plot = plt.plot(r[:,0], r[:,1], '.')[0] # create plot object
ani = am.FuncAnimation(fig, updatefig, interval=10, blit=True) # animate
plt.xlim(-.75, .75)
plt.ylim(-.75, .75)
plt.show()
```

### 程序 A.6.3 固体中的能量共享。

```python
from numpy.random import random, randint
import matplotlib.pyplot as plt, numpy as np
import matplotlib.animation as am

def exchange(L=20): # iterate L times
    for _ in range(L):
        donor = randint(0, N) # random pair
        getor = randint(0, N)
        while solid[donor] == 0: # find a nonzero donor
            donor = randint(0, N)
        solid[donor] -= 1 # exchange energy
        solid[getor] += 1

def updateimg(*args): # args[0] = frame
    L = 20 if args[0]<400 else 200 # slower init rate
    exchange(L)
    plot.set_data(np.reshape(solid, (K,K))) # update image
    return [plot] # return line object in a list

K = 16 # grid dimension
N = K*K
solid = [10]*N # 10 units of energy/cell
fig = plt.figure()
img = np.reshape(solid, (K,K)) # shape to KxK image
plot = plt.imshow(img, interpolation='none', vmin=0, vmax=50)
plt.colorbar(plot)
plt.axis('off')
anim = am.FuncAnimation(fig, updateimg, interval=1, blit=True) # animate
plt.show()
```

### 程序 A.6.4 原子的熵。

```python
from numpy.random import random, randint
import matplotlib.pyplot as plt, numpy as np

def exchange(L=20): # iterate L times
    for _ in range(L):
        donor = randint(0, N) # random pair
        getor = randint(0, N)
        while solid[donor] == 0: # find a nonzero donor
            donor = randint(0, N)
        solid[donor] -= 1 # exchange energy
        solid[getor] += 1

def entropy():                    # entropy of Einstein solid
    Et, E, n, s = sum(solid), 0, 0, 0.  # Et = tot units of energy
    pn = []
    while E < Et:                 # until all units are counted
        cn  = solid.count(n)       # num. of cells with En
        E = E + cn*n               # cumul. count
        p = cn/float(N)            # probability
        if (cn != 0): s -= p*np.log(p)  # entropy/k,
        pn.append(p)               # record p
        n = n + 1                  # next energy to sample
    return s, pn

N = 400
solid = [1]*N                      # initialize solid
t, s = [], []
step = 1
for i in range(11):
    si, pn = entropy()
    s.append(si)
    t.append(step)
    step = 2*step                  # double steps each time
    exchange(step)

plt.plot(t, s, '-o')
plt.semilogx()
plt.xlabel('Iteration')
plt.ylabel('Scaled entropy')
plt.show()
```

### 程序 A.6.5 伊辛模型。

```python
import numpy as np
from numpy.random import random, randint
import matplotlib.pyplot as plt
import matplotlib.animation as am
from matplotlib.widgets import Slider

def flip(E):
    kT = slider.val                 # kT from slider
    n = randint(0, N)               # pick one to flip
    dE = 2*spin[n]*(spin[n-1] + spin[(n+1)%N])  # periodic bc
    accept = False
    if (dE <= 0.0): accept = True   # flip if dE<0
    else:
        p = np.exp(-dE/kT)          # else flip with exp(-dE/kT)
        if (random() < p): accept = True
    if accept:                      # actual flip
        E = E + dE
        spin[n] = -spin[n]
        xy[n,1] += dy[n]*3.7        # offset y-pos for level arrows
        dy[n] = -dy[n]
    return E

def updatefig(*args):               # update figure data
```

## 附录 A：程序清单

249

```python
24      global E, m
25      E = flip(E)                    # trial flip
26      plot.set_offsets(xy)           # update pos/dir
27      plot.set_UVC(dx, dy)
28      Eavg[m%mc] = E                 # last mc points
29      m = m+1
30      etxt.set_text('E='+repr(sum(Eavg)/mc)[:5])  # 5 digits
31      return [plot]
32
33  N = 32
34  spin = [1]*N                       # initial spins all up
35  E = -N
36  mc = 1000                          # running average length
37  Eavg = [E]*mc
38  m = 0
39
40  xy = np.zeros((N,2))              # (x,y) pos of arrows
41  xy[:,0] = np.linspace(0,1,N)      # x-pos of arrows
42  dx = np.zeros(N)                  # x offset
43  dy = 0.02*np.ones(N)              # length of arrow=0.02
44
45  fig = plt.figure()
46  plot = plt.quiver(xy[:,0], xy[:,1], dx, dy)
47  ani = am.FuncAnimation(fig, updatefig, interval=1)  # animate
48  etxt = plt.text(0, -.1, '', color='black')           # energy
49  plt.axis('off')
50  plt.ylim(-.5,.5)
51
52  fig.canvas.set_window_title('Ising model')
53  axes = fig.add_axes([.15, .20, .75, .03])           # kT slider
54  slider = Slider(axes, 'kT', 0.01, 8, 4)             # range, init val
55  plt.show()
```

### 程序 A.6.6 全球变暖示例。

```python
1  import matplotlib.pyplot as plt
2  from matplotlib.widgets import Slider, RadioButtons
3  import numpy as np
4
5  sunflux = 1300.
6  ocean_depth = 1000.
7  specific_heat = 4182.
8  water_density = 1000.
9  mass = 4*ocean_depth*water_density
10
11  secs = 365*24*3600/2               # seconds in a year, sunny half the time
12  time = np.linspace(0, 100, 101)    # in years
13
14  def updatefig(*args):              # update figure data
15      eta = slider.val
16      heat = sunflux*time*secs*(eta/100)
17      if button.value_selected == items[1]:  # nonlinear
18          nonl = np.linspace(1, np.sqrt(2*eta/10), 101)**2  # nonlinear effects
19          heat = heat*nonl
20      deltaT = heat/(specific_heat*mass)
21      plot.set_ydata(deltaT)
22      ax.set_ylim(min(deltaT), max(deltaT))
23      etat.set_text('$\eta=$'+repr(eta)[:4]+'%')       # 4 digits
24      fig.canvas.draw_idle()
25
26      fig = plt.figure()
27      fig.canvas.set_window_title('Earth warming')
28      fig.subplots_adjust(left=0.15, bottom=0.35, top=.95)
29      ax = fig.add_subplot(111)
30      plot = ax.plot(time, [0]*len(time))[0]
31      plt.xlabel('Time (years)')
32      plt.ylabel('Temperature change ($^\circ$C)')
33      etat = plt.text(45, .01, '', color='black')       # eta text
34
35      axes = fig.add_axes([.15, .20, .75, .03])        # trap slider
36      slider = Slider(axes, '$\eta$ %', -5, 10, 1)     # range, init val
37      slider.on_changed(updatefig)
38
39      items = ['linear', 'nonlinear']                   # add buttons
40      baxes = fig.add_axes([.75, .4, .15, .15])
41      button = RadioButtons(baxes, items, 1)  # active = nonlinear (1)
42      button.on_clicked(updatefig)
43
44      updatefig(None)
45      plt.show()
```

## A.7 第 9 章程序

**程序 A.7.1** 生命游戏。也可在 GlowScript 中使用。

```python
1   # See links to online programs below
```

参见第 9 章程序 ch09.ipynb，可在线访问 https://github.com/com-py/intro。

### 索引

A
空气阻力, 99, 110
Anaconda, 2
动画, 43
- 布朗运动, 179
- 双缝干涉, 144
- 爱因斯坦固体, 182
- 生命游戏, 206
- 全球变暖, 193
- 伊辛模型, 189
- Matplotlib, 48
- 电磁场中的运动, 107
- 行星运动, 105
- 量子波函数, 149, 151
- 狭义相对论, 141
- VPython, 49
- 波, 130
反铁磁性, 199
原子单位, 151

B
装订器, 3
二分法, 71, 85
黑体辐射, 192
玻尔兹曼分布, 183
边界条件
- 固定端, 129
- 周期性, 135
- 波, 128
布朗运动, 177

C
二氧化碳, 191
元胞自动机, 203
- 生命游戏, 203
- Nagel–Schreckenberg 交通模型, 207
混沌, 210
- 分岔图, 214
- 逻辑斯蒂映射, 210
- 倍周期, 215
特征方程, 85, 117
特征时间, 105
类，*参见* 面向对象编程
- 粒子, 38
- 道路, 207
气候变化, 191, *另见* 全球变暖
Colab, 4
复杂系统, 203
库仑势, 171
叉积, 65
曲线拟合, 86
- 运动学, 109

D
德布罗意波长, 145
调试, 4, 5, 32, 35
微分方程积分, 82
- 欧拉法, 83
- 欧拉-克罗默法, 83
- 蛙跳法, 84
衍射, 143

© 编辑（如适用）和作者，根据 Springer Nature Switzerland AG 2023 的独家许可
J. Wang 和 A. Wang，《物理科学计算导论》，计算与分析综合讲座，https://doi.org/10.1007/978-3-031-17646-3

251

单缝, 144
离散态, 147, 149, *另见*
- 无限深势阱中的粒子, 149
点积, 65
阻力, 99

Grover 搜索, 158, *另见* 量子计算
- 收敛速率, 173

## E

本征方程，*参见* 特征方程
本征值和本征向量, 59, 72, 120
电磁场, 107
能量
- 平衡, 190
- 经典振子, 111
- 守恒, 99, 110, 113
- 离散能级, 150
- 耗散, 101
- 伊辛模型, 186, 197
- 动能, 107
- 机械能, 110
- 无限深势阱中的粒子, 149
- 量子振子, 152
- 相对论性, 145
- 太阳辐射通量, 193
- 热能, 181
- 波, 136
熵, 184
- 爱因斯坦固体, 184
- 伊辛模型, 199
错误修复, 5, 31, *另见* 调试
欧拉法, 83, 92
欧拉-克罗默法, 83, 103, 106

## H

Hadamard 门, 155
热容, 189
- 伊辛模型, 198
胡克定律, 101
氢原子, 60

## I

IDLE, 5
索引, 16, *另见* 列表, Numpy
红外线, 192
安装, 9, *另见* 程序
集成开发环境，*参见*
- 编程环境
交互式计算, 43
- 动画, 48
- IPywidgets, 44
- 绘图, 45
- 可视化, 47
- Widgets, 47
干涉, 143
- 双缝, 144, 146
伊辛模型, 185

## F

铁磁性, 185
自由落体, 96
基模, 131

## J

Jupyter notebook, 1
JupyterHub, 3

## G

生命游戏, 203, *另见* 元胞自动机,
- 神经网络
github, 3
全球变暖, 190
- 温度变化, 190
GlowScript, 6, 50
重力, 103
温室效应, 192

## K

开普勒第二定律, 105
Keras, 222, *另见* 神经网络
运动学, 91
- 曲线拟合, 109
动能
- 洛伦兹力作用下, 107
- 抛体运动中, 110
- 波中, 136

## L

Lambert W 函数，*参见* 特殊函数
蛙跳法, 84, 105–107
最小二乘拟合, 86

长度收缩, 142

线性系统, 58, 72

李萨如图形, 125

列表, 25, *另见* Numpy
- 索引, 25, *另见* 索引
- 切片, 25, *另见* 切片

逻辑斯蒂映射, 210, *另见* 混沌
- 蛛网图, 211
- 平衡点, 212
- 稳定性, 213, 214
- 费根鲍姆常数, 215

洛伦兹力, 107
- 动能, 107

李雅普诺夫指数, 215, 216, *另见* 逻辑斯蒂映射

## M

机器学习, 203, *另见* 神经网络

磁化强度, 185, 198

均方误差，*参见* 神经网络

Metropolis 方法, 188

极小值和极大值, 87

蒙特卡洛方法, 178

莫尔斯势, 170

运动
- 布朗运动, 179
- 匀加速运动, 96
- 自由落体, 96
- 电磁场中的运动, 107
- 行星运动, 103
- 抛体运动, 98
- 时间步进, 92

## N

神经网络, 216
- 激活函数, 217
- 卷积神经网络, 224
- 代价函数，*参见* 神经网络，损失函数
- 生命游戏, 222
- 梯度下降, 221
- 隐藏层, 219
- Keras, 222
- 损失函数, 221
- 均方误差, 221
- 随机梯度下降, 222
- 训练, 220, 223
- 轮次, 221
- 权重, 216, 221

牛顿法, 85

简正模, 118

归一化，*参见* 波函数

核衰变, 176

numba, 73, 130

数值积分, 81
- 辛普森法, 81
- 梯形法, 81

Numpy, 62, *另见* 列表
- 数组广播, 64
- 数组创建, 62
- 数组索引, 63
- 数组切片, 63, 87
- 常数, 62
- 叉积, 65
- 对角矩阵, 65
- 点积, 65
- 翻转, 65
- 插入, 65
- 定位极小值和极大值, 87
- 随机数, 67
- True 元素, 87
- 真值数组, 87
- 通用函数, 66
- 向量运算, 63
- 向量化, 67

## O

面向对象编程, 38
- 方法, 38
- 交通流, 207

优化算法
- 随机梯度下降, 222

常微分方程, 69
- 耦合, 97
- 欧拉法, 92

振子
- 二体, 116
- 经典, 101
- 耦合三体, 121
- 简正模, 118, 121
- 量子, 59
- 轨迹, 102

### 索引

#### P

- 偏微分方程
    - 波，127
- 光子，145
    - 红外，192
- 行星运动，103
- 叠加原理，146，153
- 程序
    - 清单，8
    - 在线仓库，8
    - 要求，9
- 编程环境，1
    - binder，3
    - Colab，4
    - GlowScript，6
    - IDLE，5
    - Jupyter notebook，1
    - JupyterHub，3
    - Spyder，5
    - Trinket，6
- 抛体运动，98
- Python
    - 动画，48
    - 作为计算器，11
    - 条件语句，21
    - 调试，5，32
    - 字典，29
    - 错误，31
    - 异常，32
    - 函数，17
    - 集成开发环境，4
    - 交互式计算，43
    - Jupyter notebook，1
    - 库
        - Numba，73
        - Numpy，62
        - Scipy，67
        - Sympy，51
        - VPython，49
    - 列表，25
    - 定位最小值和最大值，87
    - 循环，23
    - 字符串，15
    - 元组，28
    - 教程，11
    - 变量作用域，19
    - 变量，13
    - 可视化，47
    - 小部件，44，47

#### Q

- 量子化
    - 角度，110
    - 箱中粒子，149
    - 量子振荡器，152
- 量子计算，152
    - Grover搜索，158
        - 收敛，167
    - 量子预言机门，162
    - 胜者门，163
- 量子门
    - 翻转门，155
    - Hadamard门，155
    - 相位门，171
- 量子测量问题，146
- 量子比特，154

#### R

- 随机数，30，67，175
- 相对论，*参见* 狭义相对论
- 求根器，85
    - 量子方势阱，85
- 龙格-库塔方法，84，106

#### S

- 薛定谔的猫，153
- Scipy，67
    - 二分法，71，85
    - 曲线拟合，86
    - 特征值，72
    - 方程求解器，71，85
    - 线性系统求解器，72
    - 数值积分，68，82
        - 微分方程，69，85
    - 特殊函数，70
- 辛普森法，81
- 切片，17，*另见* 列表，Numpy
- 太阳单位，104
- 特殊函数，56，70
    - Airy函数，57
    - 误差函数，57
    - Lambert W函数，57
    - 球贝塞尔函数，57
- 狭义相对论，139
    - 尺缩效应，142
    - 基本假设，140
    - 钟慢效应，142
- 速度优化，73，130，135
    - 隐式循环，135
    - numba，73，130，135
- 自旋，153
- Spyder，5
- 稳定性，130
- 字符串，16
    - 索引，16，*另见* Numpy
    - 切片，17
- Sympy，51，81，119
    - 定积分，54
    - 导数，52
    - 特征值，59
    - 方程求解器，53，212
    - Grover搜索，164
    - 氢原子，60
    - 积分，52
    - LambertW函数，57
    - 线性系统求解器，58
    - 数学模块，51
    - 物理模块，59
    - 量子力学，55
    - 量子振荡器，59
    - 量子比特，159
    - 特殊函数，56
    - 符号，52

#### T

- tensorflow，*参见* Keras
- 热模型
    - 爱因斯坦固体，181
    - 伊辛模型，185
- 热过程，175
    - 布朗运动，177
    - 能量，181
    - 熵，184
    - 平衡，181
- 三体振荡器，121
- 钟慢效应，142
- 交通流，207
- 超越方程，58
- 三原子分子，122
- Trinket，6，50

#### U

- 不确定性原理，145，155
    - 在衍射中，145
- 酉，162，163

#### V

- Verlet方法，*参见* 蛙跳法
- 可视化
    - 量子态，149，150
- VPython，49
    - GlowScript，50
    - 对象，49
    - Trinket，50

#### W

- W门，*参见* 量子计算
- 波函数，146
    - 坍缩，146
    - 连续性，147
    - 匹配，151，152
    - 归一化，149，160
    - 箱中粒子，149
    - 简谐振荡器，151
- 波，125
    - 弦上的波，127
    - 驻波，135
    - 行波，135
- 维恩位移定律，57，76，192
- WinPython，9

#### X

- X门，*参见* 量子门

#### Y

- 杨氏双缝干涉，143
- 杨氏模量，122，126

#### Z

- 除零错误，33